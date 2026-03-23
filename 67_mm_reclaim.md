# Linux 内核内存回收（Memory Reclaim）与 kswapd 机制深度分析

> 基于 Linux 内核源码（master 分支，截至 commit 8a30aeb0d）
> 主要分析文件：
> - `mm/vmscan.c`（回收核心，约 7910 行）
> - `include/linux/mmzone.h`（zone/LRU 数据结构）
> - `mm/workingset.c`（工作集检测）
> - `mm/shrinker.c`（slab shrinker）
> - `mm/page_alloc.c`（水位初始化）
> - `include/linux/mm_inline.h`（LRU 内联操作）
> - `include/linux/swap.h`（swap 接口）
> - `mm/oom_kill.c`（OOM Killer，约 1273 行）
> - `mm/memcontrol.c`（cgroup 内存控制器，约 5679 行）
> - `mm/page-writeback.c`（写回控制，约 3093 行）
> - `include/trace/events/vmscan.h`（回收 tracepoint）

---

## 目录

1. [整体架构概览](#1-整体架构概览)
2. [内存水位机制](#2-内存水位机制)
3. [kswapd：后台回收守护进程](#3-kswapd后台回收守护进程)
4. [直接回收路径](#4-直接回收路径)
5. [LRU 链表体系](#5-lru-链表体系)
6. [二次机会算法（Second Chance）](#6-二次机会算法second-chance)
7. [多代 LRU（MGLRU）](#7-多代-lrumglru)
8. [文件页回收：与 page cache 的解绑](#8-文件页回收与-page-cache-的解绑)
9. [匿名页回收：swapout 路径](#9-匿名页回收swapout-路径)
10. [shrink_slab：slab 收缩器](#10-shrink_slabslab-收缩器)
11. [工作集保护：workingset_refault 与影子条目](#11-工作集保护workingset_refault-与影子条目)
12. [scan_control：回收上下文](#12-scan_control回收上下文)
13. [关键调优参数](#13-关键调优参数)
14. [总结与调优建议](#14-总结与调优建议)
15. [回收触发机制深度分析：直接回收 vs kswapd](#15-回收触发机制深度分析直接回收-vs-kswapd)
16. [shrink_folio_list：页面级回收决策引擎](#16-shrink_folio_list页面级回收决策引擎)
17. [get_scan_count：扫描权重计算](#17-get_scan_count扫描权重计算)
18. [页面写回机制：writeback 与 wbc](#18-页面写回机制writeback-与-wbc)
19. [Refault Distance 算法深度解析](#19-refault-distance-算法深度解析)
20. [Slab 回收：shrinker 机制详解](#20-slab-回收shrinker-机制详解)
21. [OOM Killer 深度分析](#21-oom-killer-深度分析)
22. [cgroup v2 内存控制器与回收](#22-cgroup-v2-内存控制器与回收)
23. [回收限速机制：reclaim_throttle](#23-回收限速机制reclaim_throttle)
24. [回收相关的 tracepoint 与调试方法](#24-回收相关的-tracepoint-与调试方法)
25. [内存回收全链路数据流图](#25-内存回收全链路数据流图)

---

## 1. 整体架构概览

Linux 内存回收子系统的目标是在物理内存不足时，通过将页面换出（swap）或丢弃（页面缓存），将内存归还给系统可用池。整个机制分为两个层次：

```
  用户进程申请内存
        |
        v
  __alloc_pages()
        |
  尝试 fastpath 分配（get_page_from_freelist）
        |
  [失败] free pages < WMARK_LOW?
        |            |
        |         唤醒 kswapd（异步回收）
        v
  __alloc_pages_slowpath()
        |
        +----> 唤醒 kswapd + 直接回收（try_to_free_pages）
        |
        v
  OOM Killer（最后手段）


  kswapd 主循环（每个 NUMA 节点一个线程）
  +------------------------------------------+
  |  kswapd()                                |
  |    |                                     |
  |    +---> kswapd_try_to_sleep()           |
  |    |       等待 wakeup_kswapd() 唤醒     |
  |    |                                     |
  |    +---> balance_pgdat()                 |
  |            |                             |
  |            +---> shrink_node()           |
  |            |       |                     |
  |            |       +-> shrink_lruvec()   |
  |            |       |     (LRU 链表回收)  |
  |            |       +-> shrink_slab()     |
  |            |             (slab 收缩器)   |
  |            |                             |
  |            +---> 循环至节点平衡          |
  +------------------------------------------+
```

核心数据流：

```
folio（物理页）
  |
  +-- 文件页（file-backed）: mapping->i_pages (XArray)
  |     回收 = 从 XArray 解绑 + 释放物理页
  |     若脏页 = 写回磁盘后再释放
  |
  +-- 匿名页（anon）: 无文件映射，只有进程 PTEs
        回收 = 写入 swap 分区 + 解绑 PTEs + 释放物理页
```

---

## 2. 内存水位机制

### 2.1 水位定义

水位（watermark）定义在 `include/linux/mmzone.h`，每个 zone 独立维护：

```c
// include/linux/mmzone.h:708-714
enum zone_watermarks {
    WMARK_MIN,    // 最低水位：紧急储备，只允许 PF_MEMALLOC 使用
    WMARK_LOW,    // 低水位：kswapd 被唤醒的阈值
    WMARK_HIGH,   // 高水位：kswapd 停止回收的阈值
    WMARK_PROMO,  // 晋升水位（用于 NUMA 内存晋升）
    NR_WMARK
};
```

每个 zone 的水位存储在 `struct zone` 中：

```c
// include/linux/mmzone.h:882-884
struct zone {
    unsigned long _watermark[NR_WMARK];  // 原始水位值
    unsigned long watermark_boost;        // 提升量（碎片化时激活）
    ...
};
```

访问水位的内联函数（`include/linux/mmzone.h:1077-1096`）：

```c
static inline unsigned long wmark_pages(const struct zone *z, enum zone_watermarks w)
{
    return z->_watermark[w] + z->watermark_boost;  // 实际水位 = 原始值 + boost
}

static inline unsigned long min_wmark_pages(const struct zone *z)  { return wmark_pages(z, WMARK_MIN); }
static inline unsigned long low_wmark_pages(const struct zone *z)  { return wmark_pages(z, WMARK_LOW);  }
static inline unsigned long high_wmark_pages(const struct zone *z) { return wmark_pages(z, WMARK_HIGH); }
```

### 2.2 watermark_boost 机制

当系统检测到内存碎片化严重（高阶内存分配失败），会临时提升水位（`watermark_boost`），迫使 kswapd 更积极地回收，以减少碎片。对应标志位：

```c
// include/linux/mmzone.h:1070-1074
enum zone_flags {
    ZONE_BOOSTED_WATERMARK,  // zone 水位已被提升，kswapd 被唤醒时清除
    ZONE_RECLAIM_ACTIVE,     // kswapd 正在扫描此 zone
    ZONE_BELOW_HIGH,         // zone 低于高水位
};
```

在 `balance_pgdat()` 中（`mm/vmscan.c:6977-6982`），kswapd 统计所有提升量：

```c
nr_boost_reclaim = 0;
for_each_managed_zone_pgdat(zone, pgdat, i, highest_zoneidx) {
    nr_boost_reclaim += zone->watermark_boost;
    zone_boosts[i] = zone->watermark_boost;
}
boosted = nr_boost_reclaim;
```

### 2.3 水位初始化：min_free_kbytes

初始化入口在 `mm/page_alloc.c:6561`：

```c
int __meminit init_per_zone_wmark_min(void)
{
    calculate_min_free_kbytes();  // 计算基准值
    setup_per_zone_wmarks();      // 分配到各 zone
    refresh_zone_stat_thresholds();
    setup_per_zone_lowmem_reserve();
    ...
}
postcore_initcall(init_per_zone_wmark_min)  // 启动阶段自动调用
```

`min_free_kbytes` 的计算公式（`mm/page_alloc.c:6528-6554`）：

```
min_free_kbytes = sqrt(lowmem_kbytes * 16)
```

对照表（内核注释）：

| 低端内存 | min_free_kbytes |
|---------|-----------------|
| 16 MB   | 512 KB          |
| 256 MB  | 2048 KB         |
| 1024 MB | 4096 KB         |
| 4096 MB | 8192 KB         |
| 16384 MB| 16384 KB        |

上下界：`clamp(new_min_free_kbytes, 128, 262144)`，即最低 128 KB，最高 256 MB。

各 zone 的水位分配（`mm/page_alloc.c:6433-6491`）：

```c
static void __setup_per_zone_wmarks(void)
{
    unsigned long pages_min = min_free_kbytes >> (PAGE_SHIFT - 10);
    // ...
    for_each_zone(zone) {
        // WMARK_MIN 按 zone 大小比例分配
        zone->_watermark[WMARK_MIN] = tmp;  // proportional to managed_pages

        // WMARK_LOW  = WMARK_MIN + (min/4 or watermark_scale_factor/10000 * managed)
        zone->_watermark[WMARK_LOW]  = min_wmark_pages(zone) + tmp;
        // WMARK_HIGH = WMARK_LOW + tmp
        zone->_watermark[WMARK_HIGH] = low_wmark_pages(zone) + tmp;
        // WMARK_PROMO = WMARK_HIGH + tmp (用于 NUMA 晋升)
        zone->_watermark[WMARK_PROMO] = high_wmark_pages(zone) + tmp;
    }
}
```

### 2.4 水位触发逻辑图

```
  free_pages
      |
      |  WMARK_HIGH  -------- kswapd 停止，系统正常
      |
      |  WMARK_LOW   -------- kswapd 被唤醒（wakeup_kswapd）
      |                       分配器继续尝试
      |
      |  WMARK_MIN   -------- 进入直接回收（__alloc_pages_slowpath）
      |                       PF_MEMALLOC 任务仍可分配
      |
      0              -------- OOM Killer
```

---

## 3. kswapd：后台回收守护进程

### 3.1 kswapd 的创建

每个 NUMA 节点有一个 kswapd 线程，在 `mm/vmscan.c:7474` 创建：

```c
void __meminit kswapd_run(int nid)
{
    pg_data_t *pgdat = NODE_DATA(nid);

    pgdat_kswapd_lock(pgdat);
    if (!pgdat->kswapd) {
        pgdat->kswapd = kthread_create_on_node(kswapd, pgdat, nid,
                                               "kswapd%d", nid);
        if (IS_ERR(pgdat->kswapd)) {
            pr_err("Failed to start kswapd on node %d, ret=%pe\n",
                       nid, pgdat->kswapd);
            BUG_ON(system_state < SYSTEM_RUNNING);
            pgdat->kswapd = NULL;
        } else {
            wake_up_process(pgdat->kswapd);
        }
    }
    pgdat_kswapd_unlock(pgdat);
}
```

系统初始化时（`mm/vmscan.c:7534-7541`）：

```c
static int __init kswapd_init(void)
{
    int nid;
    swap_setup();
    for_each_node_state(nid, N_MEMORY)
        kswapd_run(nid);
    return 0;
}
```

kswapd 线程设置特殊标志（`mm/vmscan.c:7299`）：

```c
tsk->flags |= PF_MEMALLOC | PF_KSWAPD;
```

- `PF_MEMALLOC`：允许使用 WMARK_MIN 以下的内存，防止 kswapd 自身陷入死锁
- `PF_KSWAPD`：标识当前是 kswapd 线程，用于 `current_is_kswapd()` 判断（`include/linux/swap.h:36-39`）

### 3.2 kswapd 主循环

`mm/vmscan.c:7280`，简化后的核心逻辑：

```c
static int kswapd(void *p)
{
    pg_data_t *pgdat = (pg_data_t *)p;
    // ...
    tsk->flags |= PF_MEMALLOC | PF_KSWAPD;

    for ( ; ; ) {
        alloc_order = READ_ONCE(pgdat->kswapd_order);
        highest_zoneidx = kswapd_highest_zoneidx(pgdat, highest_zoneidx);

kswapd_try_sleep:
        // 尝试睡眠，等待唤醒
        kswapd_try_to_sleep(pgdat, alloc_order, reclaim_order, highest_zoneidx);

        // 被唤醒后重新读取参数
        alloc_order = READ_ONCE(pgdat->kswapd_order);
        // ...

        // 核心：执行节点平衡
        reclaim_order = balance_pgdat(pgdat, alloc_order, highest_zoneidx);

        if (reclaim_order < alloc_order)
            goto kswapd_try_sleep;
    }
    // ...
}
```

### 3.3 balance_pgdat：节点级平衡循环

`balance_pgdat()` 是 kswapd 的核心工作函数（`mm/vmscan.c:6950`）：

```
balance_pgdat(pgdat, order, highest_zoneidx)
  |
  +-- 统计 watermark_boost 总量（nr_boost_reclaim）
  |
  +-- restart 标签
  |
  +-- do { ... } while (--sc.priority >= 0)  // 优先级从 DEF_PRIORITY(12) 递减到 0
  |     |
  |     +-- 检查节点是否已平衡（pgdat_balanced）
  |     |     若已平衡 + 无 boost 需求，goto out
  |     |
  |     +-- kswapd_shrink_node(pgdat, &sc)
  |     |     |
  |     |     +-- shrink_node(pgdat, sc)
  |     |           |
  |     |           +-- shrink_node_memcgs()  // 遍历所有 memcg
  |     |           |     +-- shrink_lruvec() // 回收 LRU 链表
  |     |           |     +-- shrink_slab()   // 回收 slab
  |     |           |
  |     |           +-- lru_gen_shrink_node() // MGLRU 路径
  |     |
  |     +-- raise_priority = (sc.nr_scanned >= sc.nr_to_reclaim * 2)
  |           若无进展则降低 priority（增大扫描范围）
  |
  +-- out: 清零 watermark_boost，唤醒 kcompactd
```

优先级控制扫描深度（`mm/vmscan.c:154-156`）：

```c
/* Scan (total_size >> priority) pages at once */
s8 priority;
```

`DEF_PRIORITY = 12` 表示每次扫描 `total_lru_size >> 12`（约 1/4096）的页面，当 priority 降到 0 时扫描所有页面。

---

## 4. 直接回收路径

### 4.1 触发入口

直接回收从 `mm/page_alloc.c:4710` 的 `__alloc_pages_slowpath()` 开始：

```
__alloc_pages_slowpath()
  |
  +-- wake_all_kswapds()         // 先唤醒 kswapd
  |
  +-- get_page_from_freelist()   // 再次尝试分配
  |
  +-- [仍失败] __alloc_pages_direct_reclaim()
        |
        +-- __perform_reclaim()
              |
              +-- try_to_free_pages()    // mm/vmscan.c:6566
```

### 4.2 try_to_free_pages

`mm/vmscan.c:6566`：

```c
unsigned long try_to_free_pages(struct zonelist *zonelist, int order,
                                gfp_t gfp_mask, nodemask_t *nodemask)
{
    struct scan_control sc = {
        .nr_to_reclaim = SWAP_CLUSTER_MAX,  // 默认目标：32 页
        .gfp_mask = current_gfp_context(gfp_mask),
        .reclaim_idx = gfp_zone(gfp_mask),
        .order = order,
        .nodemask = nodemask,
        .priority = DEF_PRIORITY,
        .may_writepage = 1,
        .may_unmap = 1,
        .may_swap = 1,
    };
    // ...
    if (throttle_direct_reclaim(sc.gfp_mask, zonelist, nodemask))
        return 1;  // 被限速时直接返回（等 kswapd）

    nr_reclaimed = do_try_to_free_pages(zonelist, &sc);
    return nr_reclaimed;
}
```

### 4.3 do_try_to_free_pages：优先级循环

`mm/vmscan.c:6344`，核心逻辑：

```c
static unsigned long do_try_to_free_pages(struct zonelist *zonelist,
                                          struct scan_control *sc)
{
    int initial_priority = sc->priority;
retry:
    do {
        vmpressure_prio(sc->gfp_mask, sc->target_mem_cgroup, sc->priority);
        sc->nr_scanned = 0;
        shrink_zones(zonelist, sc);          // 遍历 zonelist 中的 zone

        if (sc->nr_reclaimed >= sc->nr_to_reclaim)
            break;
        if (sc->compaction_ready)
            break;
    } while (--sc->priority >= 0);           // 优先级递减，扫描更多页面

    // 快照 refault 统计（用于工作集保护）
    snapshot_refaults(sc->target_mem_cgroup, zone->zone_pgdat);

    if (sc->nr_reclaimed)
        return sc->nr_reclaimed;

    // 未能回收时的重试机制
    if (!sc->memcg_full_walk) {
        sc->priority = initial_priority;
        sc->memcg_full_walk = 1;
        goto retry;                          // 全量遍历 cgroup 树后重试
    }
    // ...
}
```

### 4.4 直接回收与 kswapd 的协作

```
  分配失败
      |
      +-- 唤醒 kswapd（异步）
      |
      +-- throttle_direct_reclaim()
      |     若 free_pages > WMARK_MIN 则直接等 kswapd
      |
      +-- 直接回收（同步，阻塞分配者进程）
            |
            +-- 若仍失败，retry 多次
            +-- 最终触发 OOM
```

区别：kswapd 可以写脏页（`may_writepage=1`），直接回收进程也有此权限，但在直接回收中写脏页的代价更高（会导致分配延迟）。

---

## 5. LRU 链表体系

### 5.1 链表枚举定义

`include/linux/mmzone.h:312-323`：

```c
#define LRU_BASE    0
#define LRU_ACTIVE  1
#define LRU_FILE    2

enum lru_list {
    LRU_INACTIVE_ANON = LRU_BASE,                    // 0: 匿名非活跃
    LRU_ACTIVE_ANON   = LRU_BASE + LRU_ACTIVE,       // 1: 匿名活跃
    LRU_INACTIVE_FILE = LRU_BASE + LRU_FILE,          // 2: 文件非活跃
    LRU_ACTIVE_FILE   = LRU_BASE + LRU_FILE + LRU_ACTIVE, // 3: 文件活跃
    LRU_UNEVICTABLE,                                  // 4: 不可驱逐（mlock等）
    NR_LRU_LISTS                                      // 5
};
```

### 5.2 lruvec：LRU 向量

每个 NUMA 节点（和 memcg）有一组 `struct lruvec`，包含上述 5 条链表：

```c
// include/linux/mmzone.h（lruvec 包含在 pglist_data/mem_cgroup 中）
struct lruvec {
    struct list_head    lists[NR_LRU_LISTS]; // 5 条 LRU 链表
    // ...
    struct lru_gen_folio lrugen;  // MGLRU 结构
    // ...
    atomic_long_t nonresident_age; // 用于 workingset 检测
};
```

### 5.3 folio_lru_list：确定 folio 所在链表

`include/linux/mm_inline.h:87-101`：

```c
static __always_inline enum lru_list folio_lru_list(const struct folio *folio)
{
    enum lru_list lru;

    VM_BUG_ON_FOLIO(folio_test_active(folio) && folio_test_unevictable(folio), folio);

    if (folio_test_unevictable(folio))
        return LRU_UNEVICTABLE;

    // 文件页 => LRU_INACTIVE_FILE, 匿名页 => LRU_INACTIVE_ANON
    lru = folio_is_file_lru(folio) ? LRU_INACTIVE_FILE : LRU_INACTIVE_ANON;
    if (folio_test_active(folio))
        lru += LRU_ACTIVE;  // active 标志将 lru 值 +1，指向活跃链表

    return lru;
}
```

### 5.4 LRU 链表操作统计

zone 级别统计（`include/linux/mmzone.h:163-168`）：

```c
enum zone_stat_item {
    NR_ZONE_INACTIVE_ANON = NR_ZONE_LRU_BASE,
    NR_ZONE_ACTIVE_ANON,
    NR_ZONE_INACTIVE_FILE,
    NR_ZONE_ACTIVE_FILE,
    NR_ZONE_UNEVICTABLE,
    ...
};
```

节点级别统计（`include/linux/mmzone.h:182-187`）：

```c
enum node_stat_item {
    NR_INACTIVE_ANON = NR_LRU_BASE,
    NR_ACTIVE_ANON,
    NR_INACTIVE_FILE,
    NR_ACTIVE_FILE,
    NR_UNEVICTABLE,
    ...
};
```

### 5.5 shrink_lruvec：LRU 扫描调度

`mm/vmscan.c:5772`，传统 LRU 路径核心调度：

```c
static void shrink_lruvec(struct lruvec *lruvec, struct scan_control *sc)
{
    unsigned long nr[NR_LRU_LISTS];

    // 1. 计算各链表需要扫描的页数
    get_scan_count(lruvec, sc, nr);

    // 2. 循环扫描，每批 SWAP_CLUSTER_MAX（32）页
    while (nr[LRU_INACTIVE_ANON] || nr[LRU_ACTIVE_FILE] ||
           nr[LRU_INACTIVE_FILE]) {
        for_each_evictable_lru(lru) {
            if (nr[lru]) {
                nr_to_scan = min(nr[lru], SWAP_CLUSTER_MAX);
                nr[lru] -= nr_to_scan;
                nr_reclaimed += shrink_list(lru, nr_to_scan, lruvec, sc);
            }
        }
        // ...
    }
}
```

`get_scan_count()` 根据 anon/file 页的比例和 `vm_swappiness` 决定各链表的扫描权重，以 `anon_cost` / `file_cost` 来动态调整。

---

## 6. 二次机会算法（Second Chance）

### 6.1 基本原理

Linux 的 LRU 实现基于改良的时钟算法（Clock Algorithm），利用两个页面标志位实现"二次机会"：

- `PG_referenced`（`folio->flags` 中的一个比特）：表示页面最近被访问过
- `PG_active`：表示页面在活跃链表（active list）上

### 6.2 folio_mark_accessed（mark_page_accessed）

当页面被访问时调用（`mm/folio-compat.c:32`，最终调用 `folio_mark_accessed`）：

```
folio_mark_accessed(folio):
  case 1: folio 在 inactive 链表，PG_referenced 未设
     => 设置 PG_referenced（第一次访问）

  case 2: folio 在 inactive 链表，PG_referenced 已设
     => 晋升到 active 链表（folio_activate）

  case 3: folio 在 active 链表
     => 刷新位置（移到链表头）

  case 4: folio 是新分配的（不在 LRU 上）
     => 设置 PG_active，直接进入 active 链表
```

### 6.3 回收时的 PG_referenced 检查

在 `shrink_folio_list()`（`mm/vmscan.c` 约 1100 行附近）中，回收扫描 inactive 链表时：

```
page_check_references(folio):
  PG_referenced 已设 + 最近被 pte 访问（young bit）
    => PAGEREF_ACTIVATE（晋升到 active 链表，给二次机会）

  PG_referenced 已设，但无近期 pte 访问
    => PAGEREF_KEEP（保留在 inactive，清除 PG_referenced）

  PG_referenced 未设
    => PAGEREF_RECLAIM（允许回收）
```

### 6.4 active 链表的降级

当 active 链表过大时，`shrink_active_list()` 将 active 链表尾部的页面降级到 inactive 链表：

```
shrink_active_list():
  从 active 链表尾部取出一批页面
  对每个 folio：
    若 folio_test_referenced(folio) 且 folio_referenced() 返回非零
      => 清除 PG_referenced，放回 active 头部（二次机会）
    否则
      => 清除 PG_active，移到 inactive 链表头部
```

### 6.5 总结：二次机会状态机

```
  [新建/读取]
       |
       v
  inactive list (PG_referenced=0)
       |
  第一次访问
       |
       v
  inactive list (PG_referenced=1)  <----+
       |                                |
  第二次访问                            | 从 active 降级
       |                                |
       v                                |
  active list  -------------------------+
  (PG_active=1)
       |
  回收压力大时降级（清除 PG_active）
       |
       v
  inactive list（回收候选）
       |
  shrink_folio_list()
       |
       v
  回收（释放内存）
```

---

## 7. 多代 LRU（MGLRU）

### 7.1 设计动机

传统双链表 LRU 存在两个主要问题：
1. active/inactive 比例固定，无法适应访问模式的变化
2. 页表扫描（检查 pte young 位）成本高，且不能区分访问频率

MGLRU（Multi-Gen LRU，`CONFIG_LRU_GEN`）引入多代（generation）概念，将页面按时间戳分组。

### 7.2 核心数据结构

`struct lru_gen_folio`（`include/linux/mmzone.h:490-518`）：

```c
struct lru_gen_folio {
    unsigned long max_seq;                     // 最新代号（aging 递增）
    unsigned long min_seq[ANON_AND_FILE];      // 最旧代号（eviction 递增，anon/file 分别维护）
    unsigned long timestamps[MAX_NR_GENS];     // 每代的出生时间（jiffies）
    struct list_head folios[MAX_NR_GENS][ANON_AND_FILE][MAX_NR_ZONES]; // 二维 LRU 链表
    long nr_pages[MAX_NR_GENS][ANON_AND_FILE][MAX_NR_ZONES];   // 各代页数
    unsigned long avg_refaulted[ANON_AND_FILE][MAX_NR_TIERS];  // refault 指数移动平均
    unsigned long avg_total[ANON_AND_FILE][MAX_NR_TIERS];      // 驱逐+保护 指数移动平均
    atomic_long_t evicted[NR_HIST_GENS][ANON_AND_FILE][MAX_NR_TIERS];   // 驱逐统计
    atomic_long_t refaulted[NR_HIST_GENS][ANON_AND_FILE][MAX_NR_TIERS]; // refault 统计
    bool enabled;                              // 是否启用 MGLRU
    u8 gen;                                    // 所属 memcg 代
    u8 seg;                                    // 链表段（head/tail/default）
    struct hlist_nulls_node list;              // 全局回收链表节点
};
```

关键常量（`include/linux/mmzone.h:398-421`）：

```c
#define MIN_NR_GENS    2U    // 最少 2 代（保证二次机会）
#define MAX_NR_GENS    4U    // 最多 4 代
#define MAX_NR_TIERS   4U    // 每代内按访问频率分 4 层
```

### 7.3 代（Generation）的语义

```
  min_seq[FILE]  min_seq[ANON]      max_seq
       |               |               |
       v               v               v
  [oldest gen] ... [mid gens] ... [youngest gen]
       |                               |
    eviction                         aging
    (回收)                    （新页面加入/已有页面晋升）

  注：最新两代（max_seq-1, max_seq）视为 active
      其余代视为 inactive（与 /proc/vmstat 兼容）
```

如 `include/linux/mm_inline.h:164-172`：

```c
static inline bool lru_gen_is_active(const struct lruvec *lruvec, int gen)
{
    unsigned long max_seq = lruvec->lrugen.max_seq;
    // 最新两代是 active，其余是 inactive
    return gen == lru_gen_from_seq(max_seq) ||
           gen == lru_gen_from_seq(max_seq - 1);
}
```

### 7.4 Tier（访问层级）

每代内部按 fd（文件描述符）访问次数分 `MAX_NR_TIERS=4` 层：

- Tier 0：通过 page table（缺页中断）访问 0-1 次
- Tier 1：通过 fd 访问 1 次（设置 `PG_referenced`）
- Tier 2-3：通过 fd 访问 2-4 次（使用 `LRU_REFS_WIDTH` 位）
- Tier 3（最高）：设置了 `PG_workingset`

```c
// include/linux/mm_inline.h:136-142
static inline int lru_tier_from_refs(int refs, bool workingset)
{
    // workingset 页面直接进最高层
    return workingset ? MAX_NR_TIERS - 1 : order_base_2(refs);
}
```

### 7.5 folio->flags 中的代信息

`include/linux/mmzone.h:425-426`：

```c
#define LRU_GEN_MASK   ((BIT(LRU_GEN_WIDTH) - 1) << LRU_GEN_PGOFF)
#define LRU_REFS_MASK  ((BIT(LRU_REFS_WIDTH) - 1) << LRU_REFS_PGOFF)
```

在 `folio->flags` 中，代号（gen+1）存储在 `LRU_GEN_PGOFF` 位置（0 表示不在 MGLRU 链表上）：

```c
// include/linux/mm_inline.h:157-162
static inline int folio_lru_gen(const struct folio *folio)
{
    unsigned long flags = READ_ONCE(folio->flags.f);
    return ((flags & LRU_GEN_MASK) >> LRU_GEN_PGOFF) - 1;
}
```

### 7.6 MGLRU 的 Aging 与 Eviction

**Aging（老化）**：扫描所有进程的页表，将近期访问过（young bit）的页面晋升到 `max_seq` 代，然后递增 `max_seq`。这类似于 `folio_mark_accessed`，但通过扫描页表批量完成。

**Eviction（驱逐/回收）**：从 `min_seq[type]` 代开始扫描链表，决定是否可以回收：
1. 若 folio 在最低代且访问量高（tier > 0），则检查是否应保护（根据 refault 统计）
2. 若 folio 无 pte 映射（file 页）或 swap 可用（anon 页），则回收
3. 否则给一次机会，晋升到次新代

`lru_gen_shrink_node()`（`mm/vmscan.c` 约 5700 行）协调这两个操作。

### 7.7 MGLRU 的 mm_walk（页表遍历优化）

MGLRU 使用 Bloom filter 避免重复扫描不含 young 页的中间页表目录，极大减少 aging 阶段的开销。`struct lru_gen_mm_state`（`include/linux/mmzone.h:531-542`）维护遍历状态和双缓冲 Bloom filter：

```c
struct lru_gen_mm_state {
    unsigned long seq;                      // 与 max_seq 同步
    struct list_head *head;                 // 当前迭代位置
    struct list_head *tail;                 // 上次迭代结束位置
    unsigned long *filters[NR_BLOOM_FILTERS]; // 双缓冲 Bloom filter
    unsigned long stats[NR_HIST_GENS][NR_MM_STATS]; // 调试统计
};
```

---

## 8. 文件页回收：与 page cache 的解绑

### 8.1 文件页的数据结构

每个文件的 page cache 通过 `struct address_space` 管理：

```c
struct address_space {
    struct inode       *host;         // 归属 inode
    struct xarray       i_pages;      // XArray：page offset -> folio/shadow
    // ...
};
```

XArray（`mapping->i_pages`）以文件偏移量为键，值为：
- 正常情况：指向 `struct folio` 的指针
- 页面被驱逐后：影子条目（shadow entry，标记 eviction 时间戳）

### 8.2 文件页回收流程

```
shrink_folio_list()
  对每个 file folio：
    |
    +-- 检查 PageDirty
    |     是：加入写回队列（pageout）或跳过（若 may_writepage=0）
    |
    +-- 检查 PageWriteback
    |     是：等待写回完成，或跳过（防止回收阻塞）
    |
    +-- 若 folio 被多个进程映射（folio_mapped）
    |     调用 try_to_unmap() 解除所有 PTE 映射
    |
    +-- 解除与 address_space 的关联
    |     delete_from_page_cache(folio)
    |     内部调用：xa_erase(&mapping->i_pages, index)
    |
    +-- 释放物理页帧
          __free_pages(folio)
```

### 8.3 脏页处理

脏文件页不能直接丢弃，必须先写回：

```c
// mm/vmscan.c 中 shrink_folio_list 逻辑
if (folio_is_dirty(folio)) {
    if (sc->may_writepage) {
        // 提交异步写回
        folio_writepage(folio, WB_SYNC_NONE);
        // 将页面放回 inactive 尾部等待写回完成
        goto keep_locked;
    } else {
        // 不允许写页（如 GFP_ATOMIC），跳过此页
        goto keep_locked;
    }
}
```

写回子系统（`mm/writeback.c`）负责将脏页写入磁盘，完成后 kswapd/直接回收会在下次扫描时看到干净页并回收。

### 8.4 inode 与 page cache 的联动

当一个文件的所有 page cache 都被回收后，inode 本身也可能被回收（通过 `inode_shrinker`）。但反过来，若 inode 仍在内存中（引用计数 > 0），其 page cache 不会被强制回收。

`shrink_slab()` 中调用的 `super_cache_scan()` 负责协调 inode + page cache 的共同回收。

---

## 9. 匿名页回收：swapout 路径

### 9.1 匿名页的特殊性

匿名页（anonymous pages）没有对应的磁盘文件，回收时必须写入 swap 分区。swap 是内核虚拟文件系统，将 swap 分区/文件抽象为一个特殊的 address_space。

### 9.2 swap 基础结构

`include/linux/swap.h:36-39`，判断当前是否为 kswapd：

```c
static inline int current_is_kswapd(void)
{
    return current->flags & PF_KSWAPD;
}
```

`include/linux/swap.h:153-160`，回收状态：

```c
struct reclaim_state {
    unsigned long reclaimed;              // 在 LRU 之外回收的页数
#ifdef CONFIG_LRU_GEN
    struct lru_gen_mm_walk *mm_walk;      // MGLRU 页表遍历数据
#endif
};
```

### 9.3 匿名页 swapout 流程

```
shrink_folio_list()
  对每个 anon folio：
    |
    +-- can_reclaim_anon_pages()：检查 swap 空间是否可用
    |
    +-- folio_alloc_swap(folio)                   // mm/vmscan.c:1306
    |     分配 swap slot（swap_info_struct + offset）
    |     将 swap entry 写入 folio->mapping（用 swap cache 管理）
    |
    +-- folio_mark_dirty(folio)                   // 确保 dirty 位设置
    |
    +-- try_to_unmap(folio, TTU_BATCH_FLUSH)      // mm/vmscan.c:1375
    |     遍历所有进程的 PTEs，将 PTE 替换为 swap entry
    |     PTEs 从：物理地址 -> swap_entry_t（类型+偏移）
    |
    +-- folio_mapped(folio) 检查：若仍有映射，激活回 LRU
    |
    +-- pageout(folio)：触发实际的 swap 写 I/O
    |     调用 swap_writepage() -> 底层块设备
    |
    +-- 等待写 I/O 完成
    |
    +-- 从 swap cache 解绑（delete_from_swap_cache）
    +-- 释放物理页帧
```

### 9.4 swap 的 address_space

swap 使用一个特殊的全局 `swapper_spaces[]`（每个 swap 设备一个），其 `i_pages` XArray 充当 swap cache，映射：swap entry -> folio（正在 swap out 但还未释放的页面）。

当进程缺页访问 swap entry 时，`do_swap_page()` 会：
1. 先检查 swap cache（`swapper_spaces[type].i_pages`）是否有 folio
2. 若有则直接映射（页面还在内存，只是 PTE 被替换了）
3. 若无则从磁盘读取（`swap_readpage()`）

### 9.5 swappiness 控制

`vm_swappiness`（默认 60，`mm/vmscan.c:201`）控制匿名页和文件页的回收比例。`get_scan_count()` 使用此值计算各 LRU 链表的扫描权重：

- `swappiness = 0`：尽可能不回收匿名页（除非文件页耗尽）
- `swappiness = 200`：最大化匿名页回收倾向
- `swappiness = 60`（默认）：平衡

---

## 10. shrink_slab：slab 收缩器

### 10.1 shrinker 机制概述

内核中许多子系统（dcache、icache、inode cache 等）维护自己的对象缓存，这些缓存通过注册 `struct shrinker` 与内存回收子系统对接。

### 10.2 shrink_slab 入口

`mm/shrinker.c:614`：

```c
unsigned long shrink_slab(gfp_t gfp_mask, int nid, struct mem_cgroup *memcg,
                          int priority)
{
    unsigned long ret, freed = 0;
    struct shrinker *shrinker;

    if (!mem_cgroup_disabled() && !mem_cgroup_is_root(memcg))
        return shrink_slab_memcg(gfp_mask, nid, memcg, priority);

    // 全局 shrinker 路径：遍历 shrinker_list
    rcu_read_lock();
    list_for_each_entry_rcu(shrinker, &shrinker_list, list) {
        struct shrink_control sc = {
            .gfp_mask = gfp_mask,
            .nid = nid,
            .memcg = memcg,
        };
        if (!shrinker_try_get(shrinker))
            continue;
        rcu_read_unlock();

        ret = do_shrink_slab(&sc, shrinker, priority);
        freed += ret;

        rcu_read_lock();
        shrinker_put(shrinker);
    }
    rcu_read_unlock();
    return freed;
}
```

### 10.3 shrinker 回调接口

每个 shrinker 实现两个回调：

```c
struct shrinker {
    unsigned long (*count_objects)(struct shrinker *, struct shrink_control *);
    unsigned long (*scan_objects)(struct shrinker *, struct shrink_control *);
    int seeks;              // 回收成本权重
    unsigned int flags;
    // ...
};
```

- `count_objects()`：返回可回收对象数量（不执行实际回收）
- `scan_objects()`：执行实际回收，返回已回收数量

### 10.4 do_shrink_slab：扫描目标计算

`do_shrink_slab()` 根据优先级和 `seeks` 计算扫描目标：

```
scan_target = total_objects * (2^priority) / seeks
```

`priority` 越低（kswapd 扫描失败后降低），扫描目标越大。

### 10.5 常见 shrinker

| shrinker | 注册位置 | 回收对象 |
|----------|---------|---------|
| `inode_shrinker` | `fs/inode.c` | 无引用的 inode（含 dcache） |
| `dentry_shrinker` | `fs/dcache.c` | 无引用的 dentry 缓存 |
| `xfs_buf_shrinker` | `fs/xfs/` | XFS buffer cache |
| `zswap_shrinker` | `mm/zswap.c` | zswap 压缩页 |

### 10.6 shrink_slab 的调用时机

在 `shrink_node()` 中（`mm/vmscan.c:6022`）与 LRU 回收协同调用：

```c
shrink_lruvec(lruvec, sc);     // 先回收 LRU 页
shrink_slab(sc->gfp_mask, pgdat->node_id, memcg, sc->priority);  // 再回收 slab
```

在 MGLRU 路径（`mm/vmscan.c:4928`）中每个 lruvec 独立调用。

---

## 11. 工作集保护：workingset_refault 与影子条目

### 11.1 问题背景

如 `mm/workingset.c:40-55` 注释所述，当工作集（活跃使用的页面集合）在 inactive 链表上不断被驱逐，每次驱逐后很快又发生 page fault 重新读入（称为"thrashing"），系统陷入抖动。

工作集保护机制的目标：检测到 refault 时，将 refaulting 的页面直接激活到 active 链表，同时向 active 链表施压，推出实际不活跃的页面。

### 11.2 影子条目（Shadow Entry）

页面被驱逐时，在 `mapping->i_pages` XArray 中原来的位置存储一个影子条目，记录驱逐时刻的信息。

**存储**（`mm/workingset.c:199-207`）：

```c
static void *pack_shadow(int memcgid, pg_data_t *pgdat, unsigned long eviction,
                         bool workingset)
{
    eviction &= EVICTION_MASK;
    eviction = (eviction << MEM_CGROUP_ID_SHIFT) | memcgid;
    eviction = (eviction << NODES_SHIFT) | pgdat->node_id;
    eviction = (eviction << WORKINGSET_SHIFT) | workingset;
    return xa_mk_value(eviction);  // 打包为 XArray 值（最低位=1）
}
```

影子条目编码的信息：
- memcg ID（标识驱逐发生在哪个 cgroup）
- NUMA 节点 ID
- 驱逐时刻的 `nonresident_age` 计数器（截断到 EVICTION_MASK 位）
- `workingset` 标志（此页面驱逐前是否在 active 链表）

### 11.3 refault 距离计算

`mm/workingset.c:100-128` 给出了核心数学：

```
refault_distance = R - E
  R = refault 时的 nonresident_age
  E = eviction 时的 nonresident_age（存于影子条目）

workingset_size = NR_active_file + NR_inactive_anon + NR_active_anon
  （文件页场景）

激活条件：refault_distance <= workingset_size
```

直觉：refault 距离代表"此页面不在缓存期间，系统共处理了多少次缺页/激活"。若此距离小于工作集大小，说明如果缓存大一点，这个页面本来可以留下来。

### 11.4 workingset_eviction：驱逐时记录

`mm/workingset.c:381`：

```c
void *workingset_eviction(struct folio *folio, struct mem_cgroup *target_memcg)
{
    if (lru_gen_enabled())
        return lru_gen_eviction(folio);  // MGLRU 路径

    lruvec = mem_cgroup_lruvec(target_memcg, pgdat);
    memcgid = mem_cgroup_private_id(lruvec_memcg(lruvec));
    eviction = atomic_long_read(&lruvec->nonresident_age);
    // 将 eviction 时间戳打包为影子条目
    return pack_shadow(memcgid, pgdat, eviction, folio_test_workingset(folio));
}
```

### 11.5 workingset_refault：refault 时激活

`mm/workingset.c:534`：

```c
void workingset_refault(struct folio *folio, void *shadow)
{
    if (lru_gen_enabled()) {
        lru_gen_refault(folio, shadow);   // MGLRU 路径
        return;
    }

    mod_lruvec_state(lruvec, WORKINGSET_REFAULT_BASE + file, nr);

    // 判断是否满足激活条件
    if (!workingset_test_recent(shadow, file, &workingset, true))
        return;

    folio_set_active(folio);              // 直接激活到 active 链表
    workingset_age_nonresident(lruvec, nr);
    mod_lruvec_state(lruvec, WORKINGSET_ACTIVATE_BASE + file, nr);

    // 若驱逐前也是 workingset 页面（曾在 active 链表），则设置 PG_workingset
    if (workingset) {
        folio_set_workingset(folio);      // 标记为已知活跃工作集
        lru_note_cost_refault(folio);
        mod_lruvec_state(lruvec, WORKINGSET_RESTORE_BASE + file, nr);
    }
}
```

### 11.6 nonresident_age：时钟计数器

`workingset_age_nonresident()`（`mm/workingset.c:355`）在每次页面从 inactive 链表驱逐或被激活时递增：

```c
void workingset_age_nonresident(struct lruvec *lruvec, unsigned long nr_pages)
{
    // 向所有父 cgroup 传播，保证层次一致性
    do {
        atomic_long_add(nr_pages, &lruvec->nonresident_age);
    } while ((lruvec = parent_lruvec(lruvec)));
}
```

该计数器作为"虚拟时钟"，使驱逐时刻和 refault 时刻的差值（refault 距离）具有可比性。

### 11.7 影子条目的内存管理

影子条目占据 XArray 节点空间。若大量文件被驱逐后长期不被访问，影子条目会积累。内核通过 `shadow_nodes` 链表追踪只含影子条目的 XArray 节点，并在内存紧张时通过 `workingset_update_node()` 清理（`mm/workingset.c:611-638`）。

---

## 12. scan_control：回收上下文

整个回收过程通过 `struct scan_control` 传递上下文（`mm/vmscan.c:74-182`）：

```c
struct scan_control {
    unsigned long nr_to_reclaim;     // 目标回收页数
    nodemask_t   *nodemask;          // 允许的节点掩码
    struct mem_cgroup *target_mem_cgroup; // 目标 memcg

    unsigned long anon_cost;         // anon 回收的代价估算
    unsigned long file_cost;         // file 回收的代价估算

    // 控制标志
    unsigned int may_deactivate:2;   // 是否允许将 active 页降级
    unsigned int may_writepage:1;    // 是否允许写脏页
    unsigned int may_unmap:1;        // 是否允许解除页面映射
    unsigned int may_swap:1;         // 是否允许 swap 匿名页

    unsigned int proactive:1;        // 主动回收（用户触发）
    unsigned int memcg_low_reclaim:1; // 正在强制回收受保护 memcg
    unsigned int cache_trim_mode:1;  // 优先清理冷文件缓存

    s8 order;          // 分配请求的阶数
    s8 priority;       // 当前回收优先级（0-12，越低扫描越多）
    s8 reclaim_idx;    // 最高 zone 索引

    gfp_t gfp_mask;    // 分配标志（影响可做的操作）

    unsigned long nr_scanned;        // 已扫描页数
    unsigned long nr_reclaimed;      // 已回收页数
};
```

`scan_control` 贯穿从 `try_to_free_pages()` 到 `shrink_folio_list()` 的整条调用链，确保各层函数在同一个策略上下文中工作。

---

## 13. 关键调优参数

### 13.1 /proc/sys/vm/ 参数一览

| 参数 | 默认值 | 含义 | 相关代码 |
|------|--------|------|---------|
| `min_free_kbytes` | 计算得出 | WMARK_MIN 基准值（KB） | `mm/page_alloc.c:302` |
| `vm.swappiness` | 60 | 匿名页/文件页回收倾向（0-200） | `mm/vmscan.c:201` |
| `watermark_scale_factor` | 10 | WMARK_LOW/HIGH 与 MIN 的间距（1/10000） | `mm/page_alloc.c:6480` |
| `vm.dirty_ratio` | 20 | 触发同步写回的脏页比例 | `mm/page-writeback.c` |
| `vm.dirty_background_ratio` | 10 | 触发后台写回的脏页比例 | `mm/page-writeback.c` |
| `vm.vfs_cache_pressure` | 100 | dcache/icache 回收相对压力 | `fs/dcache.c` |
| `vm.zone_reclaim_mode` | 0 | NUMA zone 本地回收模式 | `mm/vmscan.c:7524` |

### 13.2 MGLRU 参数

```bash
# 启用/禁用 MGLRU
/sys/kernel/mm/lru_gen/enabled

# 查看各代统计
/sys/kernel/debug/lru_gen
```

### 13.3 常用观测指令

```bash
# 查看 LRU 链表大小
cat /proc/meminfo | grep -E 'Active|Inactive'

# 查看 kswapd 工作统计
grep -E 'pgsteal|pgscan|kswapd' /proc/vmstat

# 查看 workingset 统计
grep workingset /proc/vmstat

# 查看每个 zone 的水位
cat /proc/zoneinfo | grep -A5 'Node.*zone'
```

---

## 14. 总结与调优建议

### 14.1 回收优先级层次

```
  内存充足（free > WMARK_HIGH）
    |  不触发任何回收
    v
  内存适中（WMARK_LOW < free < WMARK_HIGH）
    |  kswapd 可能在 boost 模式下运行
    v
  内存紧张（WMARK_MIN < free < WMARK_LOW）
    |  kswapd 积极回收
    |  新分配者尝试分配（kswapd 会帮忙）
    v
  内存极度不足（free < WMARK_MIN）
    |  直接回收（分配进程阻塞执行回收）
    |  kswapd 全速运行
    v
  所有回收手段失败
    |  OOM Killer
```

### 14.2 关键函数调用链总结

```
kswapd（后台）
  kswapd() [mm/vmscan.c:7280]
    +-- balance_pgdat() [mm/vmscan.c:6950]
          +-- shrink_node() [mm/vmscan.c:~6050]
                +-- shrink_node_memcgs() [mm/vmscan.c:5960]
                |     +-- shrink_lruvec() [mm/vmscan.c:5772]
                |           +-- get_scan_count()
                |           +-- shrink_list()
                |                 +-- shrink_active_list()  (active->inactive)
                |                 +-- shrink_inactive_list()
                |                       +-- shrink_folio_list()
                |                             +-- try_to_unmap()
                |                             +-- folio_alloc_swap()  (anon)
                |                             +-- pageout()           (dirty)
                |                             +-- __remove_mapping()  (解绑)
                +-- shrink_slab() [mm/shrinker.c:614]
                      +-- do_shrink_slab()
                            +-- shrinker->scan_objects()

直接回收（前台）
  __alloc_pages_slowpath() [mm/page_alloc.c:4710]
    +-- __alloc_pages_direct_reclaim() [mm/page_alloc.c:4436]
          +-- __perform_reclaim() [mm/page_alloc.c:4410]
                +-- try_to_free_pages() [mm/vmscan.c:6566]
                      +-- do_try_to_free_pages() [mm/vmscan.c:6344]
                            +-- shrink_zones()
                                  +-- (同 kswapd 路径)
```

### 14.3 性能调优建议

1. **内存抖动（thrashing）**：检查 `workingset_refault_file/anon` 的增速。若快速增长，说明工作集超过可用内存，需增加 RAM 或减少工作集。

2. **swap 性能**：`vm.swappiness=0` 可阻止匿名页 swap，但可能导致 OOM 更快触发。SSD 上可适当提高 swappiness。

3. **文件缓存与 slab 的比例**：若 `vfs_cache_pressure` 设置过低（如 50），dcache/icache 过于"粘性"，可能挤压文件页缓存。

4. **MGLRU**：对于有明显工作集分层（频繁访问的热数据 + 大量冷数据）的场景，MGLRU 相比传统双链表 LRU 有显著优势，建议内核 6.1+ 启用。

5. **水位调整**：若有实时性要求，可适当提高 `min_free_kbytes`（保留更多紧急内存储备），但会降低缓存命中率。

---

## 15. 回收触发机制深度分析：直接回收 vs kswapd

### 15.1 两种回收路径的本质差异

直接回收（Direct Reclaim）和 kswapd 后台回收在内核实现上共享大量代码（均调用 `shrink_node()` → `shrink_lruvec()` → `shrink_folio_list()`），但在触发时机、执行上下文和限制条件上存在根本区别：

```
                   kswapd（异步）              直接回收（同步）
触发时机         : free_pages < WMARK_LOW     free_pages < WMARK_MIN
执行上下文       : 内核线程（kswapd%d）        分配失败的进程上下文
任务标志         : PF_MEMALLOC | PF_KSWAPD    (原始进程标志)
可使用储备内存   : 是（PF_MEMALLOC）           否（受 WMARK_MIN 约束）
会阻塞进程       : 否（异步）                  是（同步阻塞分配者）
I/O 写回         : 可以（长时间等待无妨）      有代价（延迟分配响应）
优先级（初始）   : DEF_PRIORITY (12)           DEF_PRIORITY (12)
```

### 15.2 wakeup_kswapd：唤醒路径

唤醒 kswapd 的入口函数在 `mm/vmscan.c` 中定义，当分配器检测到 zone 低于 WMARK_LOW 时调用：

```c
// mm/vmscan.c:7440
void wakeup_kswapd(struct zone *zone, gfp_t gfp_flags, int order,
                   enum zone_type highest_zoneidx)
{
    pg_data_t *pgdat;

    if (!managed_zone(zone))
        return;

    if (!cpuset_zone_allowed(zone, gfp_flags))
        return;

    pgdat = zone->zone_pgdat;

    // 记录最高优先级的分配请求
    if (READ_ONCE(pgdat->kswapd_highest_zoneidx) < highest_zoneidx)
        WRITE_ONCE(pgdat->kswapd_highest_zoneidx, highest_zoneidx);

    if (READ_ONCE(pgdat->kswapd_order) < order)
        WRITE_ONCE(pgdat->kswapd_order, order);

    if (!waitqueue_active(&pgdat->kswapd_wait))
        return;

    // 实际唤醒
    if (kswapd_run_and_stop(pgdat))
        return;

    trace_mm_vmscan_wakeup_kswapd(pgdat->node_id, zone_idx(zone),
                                   order, gfp_flags);
    wake_up_interruptible(&pgdat->kswapd_wait);
}
```

### 15.3 throttle_direct_reclaim：直接回收的节流

`mm/vmscan.c:6486` 中的 `throttle_direct_reclaim()` 在直接回收前检查是否应该让进程等待 kswapd，而不是自己回收：

```c
static bool throttle_direct_reclaim(gfp_t gfp_mask, struct zonelist *zonelist,
                                    nodemask_t *nodemask)
{
    // 内核线程不节流（防止死锁）
    if (current->flags & PF_KTHREAD)
        goto out;

    // 有 SIGKILL 挂起的进程不节流（让它尽快退出）
    if (fatal_signal_pending(current))
        goto out;

    // 遍历 zonelist，找到第一个 ZONE_NORMAL 或更低的节点
    for_each_zone_zonelist_nodemask(zone, z, zonelist,
                                    gfp_zone(gfp_mask), nodemask) {
        if (zone_idx(zone) > ZONE_NORMAL)
            continue;
        pgdat = zone->zone_pgdat;
        if (allow_direct_reclaim(pgdat))
            goto out;  // 内存够用，不需要节流
        break;
    }

    // 进入节流等待队列
    count_vm_event(PGSCAN_DIRECT_THROTTLE);
    // 等待 kswapd 将内存回收到 WMARK_MIN 以上
    wait_event_killable(pgdat->pfmemalloc_wait,
                        allow_direct_reclaim(pgdat));
    return true;  // 已节流，分配器重试
out:
    return false; // 不需节流，执行直接回收
}
```

`allow_direct_reclaim()` 的判断条件：节点的所有 zone 的 free_pages 均高于 WMARK_MIN（即 kswapd 已经工作得足够好了）。

### 15.4 直接回收的多次重试机制

`__alloc_pages_slowpath()` 中的重试逻辑（`mm/page_alloc.c` 约 4710 行）构成一个多轮循环：

```
第 1 轮：
  wake_all_kswapds()         # 唤醒所有相关 kswapd
  get_page_from_freelist()   # 在更宽松条件下尝试
    |
    +-- 若成功 → 返回

第 2 轮（direct reclaim）：
  __alloc_pages_direct_compact()  # 尝试内存压缩
  __alloc_pages_direct_reclaim()  # 直接回收
    +-- try_to_free_pages()
    |     priority: DEF_PRIORITY → 0（逐步加深）
    +-- get_page_from_freelist()
    |
    +-- 若成功 → 返回

第 3 轮（desperate）：
  # 降低分配条件（如忽略水位、允许更多 zone）
  get_page_from_freelist(ALLOC_NO_WATERMARKS)
    |
    +-- 若成功 → 返回

最终：
  out_of_memory()            # OOM Killer
```

### 15.5 kswapd_try_to_sleep：后台休眠与唤醒

`kswapd_try_to_sleep()`（`mm/vmscan.c:7195`）决定 kswapd 何时可以休眠：

```c
static void kswapd_try_to_sleep(pg_data_t *pgdat, int alloc_order,
                                int reclaim_order, unsigned int highest_zoneidx)
{
    // 如果节点已平衡（所有 zone 均在 WMARK_HIGH 以上），尝试休眠
    if (prepare_kswapd_sleep(pgdat, reclaim_order, highest_zoneidx)) {
        // 设置 TASK_INTERRUPTIBLE，等待唤醒
        // 在休眠前再做最后一次检查（避免竞争）
        if (prepare_kswapd_sleep(pgdat, reclaim_order, highest_zoneidx)) {
            trace_mm_vmscan_kswapd_sleep(pgdat->node_id);
            schedule();  // 真正进入休眠
        }
    }
    // ...
}
```

### 15.6 shrink_inactive_list 的完整工作流

`mm/vmscan.c:1977`，这是 LRU 回收的核心循环：

```
shrink_inactive_list(nr_to_scan, lruvec, sc, lru)
  |
  +-- too_many_isolated()  检查：当前有太多页面被隔离（正在回收中）
  |     若过多：reclaim_throttle(VMSCAN_THROTTLE_ISOLATED)
  |
  +-- lru_add_drain()      刷新 per-CPU lru 缓存
  |
  +-- spin_lock(lruvec->lru_lock)
  |
  +-- isolate_lru_folios() 从 inactive 链表尾部隔离一批页面
  |     到临时 folio_list（脱离 LRU 管理）
  |
  +-- spin_unlock
  |
  +-- shrink_folio_list()  对每个隔离的 folio 做回收决策（核心！）
  |     返回实际回收的页数
  |
  +-- spin_lock
  +-- move_folios_to_lru()  将未被回收的 folio 归还 LRU
  |
  +-- 更新统计（PGSCAN_*, PGSTEAL_*）
  |
  +-- lru_note_cost_unlock_irq()  更新回收代价估算
  |     用于 get_scan_count() 的下一次决策
  |
  +-- 检查 stat.nr_unqueued_dirty：若过多，唤醒 flusher 线程
  |
  +-- trace_mm_vmscan_lru_shrink_inactive()
  +-- 返回 nr_reclaimed
```

### 15.7 shrink_active_list 的降级策略

`mm/vmscan.c:2098`，active 链表降级到 inactive 链表时对可执行文件页（VM_EXEC）的特殊保护：

```c
// 若页面最近被访问（folio_referenced 非零）
if (folio_referenced(folio, 0, sc->target_mem_cgroup, &vm_flags) != 0) {
    // 对于可执行文件页（如 .text 段），给一次额外保护机会
    // 因为可执行代码具有重要性，且不太可能被 streaming I/O 抢占
    if ((vm_flags & VM_EXEC) && folio_is_file_lru(folio)) {
        nr_rotated += folio_nr_pages(folio);
        list_add(&folio->lru, &l_active);  // 放回 active
        continue;
    }
}
// 其他情况：降级到 inactive
folio_clear_active(folio);
folio_set_workingset(folio);  // 标记为工作集，用于 refault 检测
list_add(&folio->lru, &l_inactive);
```

注意 `folio_set_workingset(folio)` 的设置：当一个 active 页面被降级时，内核会设置 `PG_workingset` 标志，表明该页面曾经是工作集的一部分。这个标志在后续 `workingset_eviction()` 中会被编码进影子条目，影响 `workingset_refault()` 的激活决策。

---

## 16. shrink_folio_list：页面级回收决策引擎

### 16.1 函数签名与初始化

`mm/vmscan.c:1083`：

```c
static unsigned int shrink_folio_list(struct list_head *folio_list,
        struct pglist_data *pgdat, struct scan_control *sc,
        struct reclaim_stat *stat, bool ignore_references,
        struct mem_cgroup *memcg)
```

`reclaim_stat` 结构记录本次回收的详细统计，用于后续调整扫描策略：

```c
struct reclaim_stat {
    unsigned nr_dirty;          // 脏页数
    unsigned nr_unqueued_dirty; // 未提交写回的脏页数
    unsigned nr_congested;      // 正在 writeback 且已循环一圈的页数
    unsigned nr_writeback;      // 正在 writeback 的页数
    unsigned nr_immediate;      // 需要立即回收的 writeback 页数
    unsigned nr_pageout;        // 触发写回的页数
    unsigned nr_ref_keep;       // 因引用被保留的页数
    unsigned nr_unmap_fail;     // unmap 失败的页数
    unsigned nr_demoted;        // 迁移到慢速 NUMA 节点的页数
};
```

### 16.2 folio_check_references：引用状态判断

`mm/vmscan.c:883` 是回收决策的第一道关卡，对每个待回收的 folio 判断引用状态：

```c
static enum folio_references folio_check_references(struct folio *folio,
                                                    struct scan_control *sc)
{
    int referenced_ptes, referenced_folio;
    vm_flags_t vm_flags;

    // 检查所有进程的 PTE young 位
    referenced_ptes = folio_referenced(folio, 1, sc->target_mem_cgroup, &vm_flags);

    // VM_LOCKED 页面：移到 unevictable 链表
    if (vm_flags & VM_LOCKED)
        return FOLIOREF_ACTIVATE;

    // rmap 锁竞争或进程退出中：跳过
    if (referenced_ptes == -1)
        return FOLIOREF_KEEP;

    // MGLRU 路径：简化处理
    if (lru_gen_enabled()) {
        if (!referenced_ptes)
            return FOLIOREF_RECLAIM;
        return lru_gen_set_refs(folio) ? FOLIOREF_ACTIVATE : FOLIOREF_KEEP;
    }

    // 传统 LRU 路径
    referenced_folio = folio_test_clear_referenced(folio);

    if (referenced_ptes) {
        folio_set_referenced(folio);  // 给一次机会

        if (referenced_folio || referenced_ptes > 1)
            return FOLIOREF_ACTIVATE;

        // 可执行文件页额外保护
        if ((vm_flags & VM_EXEC) && folio_is_file_lru(folio))
            return FOLIOREF_ACTIVATE;

        return FOLIOREF_KEEP;
    }

    // 有 folio 级 referenced 但无 pte 引用（fd 访问的文件页）
    if (referenced_folio && folio_is_file_lru(folio))
        return FOLIOREF_RECLAIM_CLEAN;

    return FOLIOREF_RECLAIM;
}
```

四种返回值的语义：

| 返回值 | 含义 | 处理动作 |
|--------|------|---------|
| `FOLIOREF_ACTIVATE` | 近期频繁访问 | 晋升到 active 链表 |
| `FOLIOREF_KEEP` | 有访问但不频繁 | 保留在 inactive，跳过本次 |
| `FOLIOREF_RECLAIM` | 无近期访问 | 允许回收 |
| `FOLIOREF_RECLAIM_CLEAN` | 有 fd 引用但可回收 | 若干净则回收 |

### 16.3 writeback 状态处理（三种情况）

在 `shrink_folio_list()`（`mm/vmscan.c:1212-1254`）中，对正在 writeback 的页面分三种情况处理：

```
情况 1：kswapd + folio 已设 PG_reclaim + 节点处于 PGDAT_WRITEBACK 状态
  => nr_immediate++，激活回 LRU（等写完再来）

情况 2：writeback_throttling_sane() 或未设 PG_reclaim
  => 设置 PG_reclaim 标记，激活回 LRU
  => 下次扫描到时（PG_reclaim 已设），等待完成

情况 3：legacy memcg + 已设 PG_reclaim
  => folio_wait_writeback()，同步等待写回完成
  => 继续回收此页面（防止 memcg OOM）
```

### 16.4 匿名页处理路径（大 folio 拆分）

`mm/vmscan.c:1286-1300` 对大 folio（THP）的特殊处理：

```c
if (folio_test_anon(folio) && folio_test_swapbacked(folio) &&
        !folio_test_swapcache(folio)) {
    if (!(sc->gfp_mask & __GFP_IO))
        goto keep_locked;
    if (folio_maybe_dma_pinned(folio))
        goto keep_locked;
    if (folio_test_large(folio)) {
        // 若引用计数与期望不符（部分映射），无法安全分配 swap slot
        if (folio_expected_ref_count(folio) != folio_ref_count(folio) - 1)
            goto activate_locked;
        // 部分映射的大 folio：拆分后继续
        if (!folio_entire_mapcount(folio))
            split_folio_to_list(folio, folio_list);
    }
    // 分配 swap slot
    if (!folio_alloc_swap(folio)) {
        if (folio_test_large(folio))
            goto activate_locked;
        goto keep_locked;
    }
}
```

### 16.5 NUMA Demotion（内存降级）

在 NUMA 系统中，当慢速节点（slow tier）内存不足时，可以将页面"降级"（demote）到更慢的 NUMA 节点，而不是直接回收。这比 swap 快，且保留了数据的可访问性：

```c
// mm/vmscan.c:1274-1279
if (do_demote_pass &&
    (thp_migration_supported() || !folio_test_large(folio))) {
    list_add(&folio->lru, &demote_folios);
    folio_unlock(folio);
    continue;  // 稍后批量处理 demote_folios
}
```

`do_demote_pass = can_demote(pgdat->node_id, sc, memcg)` 检查是否有可用的慢速 NUMA 节点。统计计数器 `PGDEMOTE_KSWAPD`/`PGDEMOTE_DIRECT` 记录降级次数（`include/linux/mmzone.h:254-257`）。

### 16.6 回收决策完整流程图

```
shrink_folio_list() 对每个 folio：

  [尝试加锁 folio_trylock]
          |
          | 失败 → keep（不阻塞）
          |
  [检查 HW poison]
          |
  [sc->nr_scanned++]
          |
  [检查 unevictable] → activate（移到不可驱逐链表）
          |
  [检查 may_unmap && folio_mapped] → keep_locked
          |
  [folio_check_dirty_writeback：更新脏页统计]
          |
  [处理 writeback 状态（三种情况）]
          |
  [folio_check_references]
          +-- FOLIOREF_ACTIVATE  → activate_locked
          +-- FOLIOREF_KEEP      → keep_locked
          +-- FOLIOREF_RECLAIM   → 继续
          |
  [NUMA demote 检查] → 加入 demote_folios 列表
          |
  [anon folio: folio_alloc_swap] → 分配 swap slot
          |
  [try_to_unmap: 解除所有 PTE 映射]
          |
          | 失败（仍有映射） → activate_locked
          |
  [folio_is_dirty]
          +-- 是 → pageout（写回）→ keep_locked
          |
  [workingset_eviction: 存储影子条目]
          |
  [__remove_mapping: 从 address_space 解绑]
          |
  [加入 free_folios 批量释放列表]
          |
  [free_unref_folios: 释放物理页帧]

  最终统计：
  - activate_locked → 加回 active LRU
  - keep_locked     → 加回 inactive LRU 头部
```

---

## 17. get_scan_count：扫描权重计算

### 17.1 scan_balance 枚举

`mm/vmscan.c:2527` 的 `get_scan_count()` 首先确定扫描策略（`scan_balance`）：

```c
enum scan_balance {
    SCAN_EQUAL,   // anon 和 file 按大小比例等比扫描
    SCAN_FRACT,   // 按 swappiness 和回收效率加权
    SCAN_ANON,    // 只扫描 anon
    SCAN_FILE,    // 只扫描 file
};
```

### 17.2 扫描策略选择逻辑

```
get_scan_count():

  条件1：无 swap 空间 或 不允许 swap
    → SCAN_FILE（只扫文件页）

  条件2：cgroup 回收 且 swappiness=0
    → SCAN_FILE

  条件3：swappiness=SWAPPINESS_ANON_ONLY（主动回收匿名页）
    → SCAN_ANON

  条件4：priority=0（最低优先级，近 OOM）且 swappiness>0
    → SCAN_EQUAL（紧急情况两类一起扫）

  条件5：sc->file_is_tiny（文件页极少）
    → SCAN_ANON（强制扫匿名页）

  条件6：sc->cache_trim_mode（有足够 inactive file 页）
    → SCAN_FILE（优先清文件缓存，避免 swap）

  默认：SCAN_FRACT
    → calculate_pressure_balance() 计算权重
```

### 17.3 calculate_pressure_balance：动态权重

在 `SCAN_FRACT` 路径下，内核根据 anon/file 的回收效率动态调整权重（`mm/vmscan.c` 约 2450 行）：

```
fraction[ANON] = swappiness * (file_cost + 1)
fraction[FILE] = (200 - swappiness) * (anon_cost + 1)
denominator = fraction[ANON] + fraction[FILE]

scan[anon_lru] = total_anon_pages * fraction[ANON] / denominator >> priority
scan[file_lru] = total_file_pages * fraction[FILE] / denominator >> priority
```

- `anon_cost` 和 `file_cost` 在 `lru_note_cost()` 中更新，反映实际回收代价
- 如果 anon 页扫描效率低（代价高），`anon_cost` 增大，`fraction[ANON]` 减小，减少 anon 扫描

### 17.4 proportional_protection（内存保护）

`apply_proportional_protection()` 实现 `memory.min` 和 `memory.low` 的保护：

```c
// mm/vmscan.c 约 2600 行
scan = apply_proportional_protection(memcg, sc, lruvec_size);
```

对于设置了 `memory.min` 的 memcg，其 LRU 链表的扫描量会按比例减少，以保证最小内存保障。

### 17.5 priority 对扫描量的影响

```
priority  扫描比例（近似）    触发条件
   12         1/4096        kswapd 初始，内存轻度紧张
   11         1/2048        内存进一步紧张
   10         1/1024
    9         1/512
    ...
    1         1/4            严重紧张
    0         全量扫描        接近 OOM
```

`scan >>= sc->priority` 这一行（`mm/vmscan.c:2602`）是 priority 影响扫描量的核心操作。

---

## 18. 页面写回机制：writeback 与 wbc

### 18.1 writeback_control（wbc）结构

`include/linux/writeback.h:43-91` 定义了写回控制结构：

```c
struct writeback_control {
    /* 调用者设置的公共字段 */
    long nr_to_write;           // 需要写出的页数（每写出一页减 1）
    long pages_skipped;         // 跳过的页数

    loff_t range_start;         // 字节范围起始（文件内偏移）
    loff_t range_end;           // 字节范围结束（包含）

    enum writeback_sync_modes sync_mode;  // WB_SYNC_NONE 或 WB_SYNC_ALL

    unsigned for_kupdate:1;      // 来自 kupdate 定期写回
    unsigned for_background:1;   // 后台写回（低优先级）
    unsigned tagged_writepages:1; // 标记-写出模式（防止活锁）
    unsigned range_cyclic:1;     // 循环范围（从 writeback_index 开始）
    unsigned for_sync:1;         // sync(2) 系统调用触发

    /* 实现内部字段 */
    struct folio_batch fbatch;   // 批处理 folio 缓存
    pgoff_t index;               // 当前处理位置

#ifdef CONFIG_CGROUP_WRITEBACK
    struct bdi_writeback *wb;    // 归属的 writeback（cgroup 感知）
    struct inode *inode;         // 正在写出的 inode
    int wb_id;                   // 当前 wb id（外部 inode 检测）
    int wb_lcand_id;
    int wb_tcand_id;
    size_t wb_bytes;
    size_t wb_lcand_bytes;
    size_t wb_tcand_bytes;
#endif
};
```

### 18.2 写回触发路径全景

```
脏页产生
  |
  +-- balance_dirty_pages_ratelimited()   [mm/page-writeback.c]
  |     每写 ratelimit_pages 页触发一次检查
  |
  +-- 检查脏页比例：
        dirty > dirty_background_ratio * total_mem
          → wakeup_flusher_threads(WB_REASON_BACKGROUND)
              唤醒 bdi 的 flusher 线程（后台写回）
        |
        dirty > dirty_ratio * total_mem
          → balance_dirty_pages()
              同步等待，限速写入进程

写回执行
  wb_writeback() [fs/fs-writeback.c]
    |
    +-- writeback_sb_inodes()
    |     遍历超级块的脏 inode 列表
    |
    +-- writeback_single_inode()
          |
          +-- do_writepages(mapping, wbc)   [mm/page-writeback.c:2543]
                |
                +-- mapping->a_ops->writepages()
                      // 文件系统实现（如 ext4_writepages）
                      // 调用 mpage_writepages 或类似函数
```

### 18.3 do_writepages：提交写 I/O

`mm/page-writeback.c:2543`：

```c
int do_writepages(struct address_space *mapping, struct writeback_control *wbc)
{
    int ret;

    if (wbc->nr_to_write <= 0)
        return 0;

    while (1) {
        if (mapping->a_ops->writepages)
            ret = mapping->a_ops->writepages(mapping, wbc);
        else
            ret = generic_writepages(mapping, wbc);

        if ((ret != -ENOMEM) || (wbc->sync_mode == WB_SYNC_ALL))
            break;
        // 内存不足时短暂等待再重试
        cond_resched();
        congestion_wait(BLK_RW_ASYNC, HZ/50);
    }
    return ret;
}
```

### 18.4 写回与回收的协调

当 kswapd 在 `shrink_inactive_list()` 中扫描到大量"未提交写回的脏页"（`stat.nr_unqueued_dirty == nr_taken`）时，说明 flusher 线程跟不上，kswapd 会主动唤醒它们（`mm/vmscan.c:2052-2064`）：

```c
if (stat.nr_unqueued_dirty == nr_taken) {
    wakeup_flusher_threads(WB_REASON_VMSCAN);
    // 若不支持 writeback throttling（如 cgroupv1），进入节流等待
    if (!writeback_throttling_sane(sc))
        reclaim_throttle(pgdat, VMSCAN_THROTTLE_WRITEBACK);
}
```

### 18.5 脏页节流（balance_dirty_pages）

`mm/page-writeback.c` 中的脏页限速机制（`balance_dirty_pages`）维护一个带宽模型：

```
写入带宽（bw）= 过去一段时间内写入的字节数 / 时间
脏页限制（dirty_limit）= min(dirty_bytes, dirty_ratio * mem)

若 dirty_pages > dirty_limit:
  pause_time = f(overshoot, bw)
  // 指数退避，最大 MAX_PAUSE = HZ/5 (200ms)
  schedule_timeout(pause_time)
```

### 18.6 wbc 的 cgroup writeback 支持

在 cgroupv2 中，每个 memcg 关联一个 `bdi_writeback`（`struct bdi_writeback`），使得回写可以按 cgroup 进行限速和统计。`wbc->wb` 字段记录当前写回属于哪个 wb，`wbc_attach_and_unlock_inode()` 负责在写回开始时绑定 wb。

---

## 19. Refault Distance 算法深度解析

### 19.1 问题的数学建模

`mm/workingset.c:40-100` 中有详细的注释推导，核心思想是：

设系统在时刻 E 驱逐了页面 P，在时刻 R 发生了对 P 的 refault。

定义"非居民时长"（nonresident time）= R - E（以 `nonresident_age` 的增量表示）。

若在 [E, R] 时间段内，系统的"有效缓存大小"始终大于 refault 距离，则 P 本应留在内存中——说明发生了不必要的驱逐，系统在"thrashing"。

### 19.2 nonresident_age 的递增触发点

`nonresident_age` 计数器在以下情况递增（`mm/workingset.c:355`）：

```
workingset_age_nonresident(lruvec, nr_pages) 被调用：
  - 每次页面从 inactive 链表被驱逐时（eviction）
  - 每次 refault 导致页面被激活时（activation）

这保证了 R - E 的差值反映"在 P 缺席期间，缓存翻转了多少次"
```

### 19.3 shadow entry 的精度限制

影子条目的空间有限，只能存储部分 `nonresident_age` 值（由 `EVICTION_MASK` 截断）。当 `nonresident_age` 溢出这个掩码范围时，refault 距离可能被低估，导致误判。内核通过以下方式缓解：

```
// mm/workingset.c:480-490（pack/unpack_shadow）
EVICTION_MASK 的位数 = BITS_PER_LONG - MEM_CGROUP_ID_SHIFT
                      - NODES_SHIFT - WORKINGSET_SHIFT

// 实践中通常有 40+ 位，对应数十亿次驱逐
// 如果 refault 距离超出精度，则不激活（保守策略）
```

### 19.4 MGLRU 中的 Refault 处理

MGLRU 的 refault 机制与传统 LRU 有所不同，在 `lru_gen_eviction()` 和 `lru_gen_refault()` 中实现（`mm/vmscan.c` 约 3800 行）：

```
MGLRU 影子条目编码：
  - 使用 lruvec->lrugen.evicted[hist][type][tier] 计数器
  - 而非绝对的 nonresident_age
  - 按 tier（访问层级）分别统计，允许更精细的保护决策

MGLRU refault 激活条件：
  refaulted_avg[tier] / total_avg[tier] > threshold
  即：某层级的 refault 比率超过阈值时，保护该层级的页面不被驱逐
```

### 19.5 影子条目与工作集大小的关系

```
传统 LRU 的激活条件（mm/workingset.c:128）：
  refault_distance = R - E
  workingset_size  = NR_active_file + NR_inactive_anon + NR_active_anon
                     （或 anon 场景下的对应值）

  激活 iff: refault_distance <= workingset_size

直觉解释：
  refault_distance 页面在缓存中的一个"替代名额"就能防止 refault
  若工作集大小 >= refault_distance，说明增大缓存就能消除 thrashing
  → 将此页激活，向 active 链表施压，迫使真正冷的页面离开
```

### 19.6 workingset_restore 统计的含义

`WORKINGSET_RESTORE_FILE/ANON`（`include/linux/mmzone.h:200-201`）统计"被直接恢复为 workingset 成员的 refault 页面数"：

```c
// mm/workingset.c:1130-1133
if (workingset) {
    folio_set_workingset(folio);
    lru_note_cost_refault(folio);
    mod_lruvec_state(lruvec, WORKINGSET_RESTORE_BASE + file, nr);
}
```

这类页面的 refault 特别昂贵（因为它曾经是 active 页面），`lru_note_cost_refault()` 会增加 anon/file 的回收代价估算（`anon_cost`/`file_cost`），反馈到 `get_scan_count()` 调整下次扫描权重。

---

## 20. Slab 回收：shrinker 机制详解

### 20.1 shrinker 注册与管理

shrinker 通过 `register_shrinker()` / `unregister_shrinker()` 注册/注销（`mm/shrinker.c`）：

```c
// 注册示例（fs/dcache.c）
static struct shrinker *dentry_shrinker;

dentry_shrinker = shrinker_alloc(SHRINKER_NUMA_AWARE | SHRINKER_MEMCG_AWARE, "dentry-cache");
dentry_shrinker->count_objects = dentry_count;
dentry_shrinker->scan_objects  = dentry_scan;
dentry_shrinker->seeks = DEFAULT_SEEKS;
register_shrinker(dentry_shrinker, "dentry-cache");
```

`SHRINKER_NUMA_AWARE`：该 shrinker 按 NUMA 节点独立统计可回收对象数。
`SHRINKER_MEMCG_AWARE`：该 shrinker 支持 memcg 级别的精确统计，避免跨 cgroup 回收。

### 20.2 do_shrink_slab 详解

`mm/shrinker.c`（`do_shrink_slab` 函数）的核心逻辑：

```c
static unsigned long do_shrink_slab(struct shrink_control *shrinkctl,
                                    struct shrinker *shrinker, int priority)
{
    unsigned long freed = 0;
    unsigned long long delta;
    long total_scan;
    long freeable;
    long nr;
    long new_nr;

    // 1. 查询可回收对象总数
    freeable = shrinker->count_objects(shrinker, shrinkctl);
    if (freeable == 0 || freeable == SHRINK_EMPTY)
        return freeable;

    // 2. 计算本次扫描目标
    //    nr 是上次剩余的"债务"（batch 机制）
    nr = shrinker_count_deferred(shrinker, shrinkctl->nid);

    // delta = freeable >> priority（类似 LRU 的 priority 控制）
    delta = freeable >> priority;
    delta *= 4;  // 轻微放大，因为 shrinker 的扫描比 LRU 代价更大
    total_scan = nr + delta;

    // 3. 施加上下界
    if (total_scan < freeable / 2)
        total_scan = freeable / 2;
    // 防止单次扫描过多
    max_pass = max(freeable / 2, (long)SHRINK_BATCH);
    total_scan = min(total_scan, max_pass);

    // 4. 执行回收
    while (total_scan >= SHRINK_BATCH) {
        unsigned long ret;
        unsigned long nr_to_scan = min(SHRINK_BATCH, total_scan);
        shrinkctl->nr_to_scan = nr_to_scan;
        shrinkctl->nr_scanned = nr_to_scan;

        ret = shrinker->scan_objects(shrinker, shrinkctl);
        if (ret == SHRINK_STOP)
            break;

        freed += ret;
        total_scan -= shrinkctl->nr_scanned;
    }

    // 5. 更新"债务"，未扫描部分留到下次
    new_nr = total_scan;
    shrinker_update_deferred(shrinker, shrinkctl->nid, new_nr);

    return freed;
}
```

批量机制（"债务"）：若本次 priority 较高（扫描目标很小），可能小于 `SHRINK_BATCH`（64），这个未扫描量会作为"债务"累积到下次，避免对象一直不被回收。

### 20.3 内核中重要 shrinker 的回收对象

**dentry_shrinker（fs/dcache.c）**：

```
dentry_count()  → 返回 LRU 链表上无引用的 dentry 数量
dentry_scan()   → 从 dentry_lru 上取出一批 dentry：
                    d_delete(dentry)      # 从哈希表移除
                    dput(dentry)          # 释放引用计数
```

**inode_shrinker（fs/inode.c）**：

```
count_inode_pages()    → 统计 inode_lru 上的无引用 inode
scan_inode_pages()     → 对每个无引用 inode：
                           evict_inode(inode)
                             → truncate_inode_pages_final()  # 清空 page cache
                             → inode->i_fop->release()       # 文件系统清理
```

**super_cache_scan（fs/super.c）**：

```
// 协调 inode + dentry 的联合回收
// 按比例从 inode_cache 和 dentry_cache 各取一批
total_objects = nr_inodes + nr_dentries
scan_inodes = nr_inodes * nr_to_scan / total_objects
scan_dentries = nr_dentries * nr_to_scan / total_objects
```

### 20.4 memcg 感知的 shrinker

对于 `SHRINKER_MEMCG_AWARE` 的 shrinker，在 `shrink_slab_memcg()` 中（`mm/shrinker.c` 约 500 行）：

```c
static unsigned long shrink_slab_memcg(gfp_t gfp_mask, int nid,
                                        struct mem_cgroup *memcg, int priority)
{
    // 遍历 memcg shrinker map（位图）中已注册的 shrinker
    // 只调用在此 memcg 中有对象的 shrinker
    // 避免为空 memcg 的 shrinker 浪费时间
    unsigned long *map = shrinker_map->map;
    for_each_set_bit(i, map, shrinker_nr_max) {
        struct shrinker *shrinker = idr_find(&shrinker_idr, i);
        // ...
        freed += do_shrink_slab(&sc, shrinker, priority);
    }
}
```

每个 memcg 维护一个位图（`shrinker_map`），标记哪些 shrinker 在该 memcg 中有可回收对象，避免遍历所有 shrinker。

### 20.5 vfs_cache_pressure 的实现

`vfs_cache_pressure`（默认 100）影响 dcache/icache 相对于文件页的回收比率：

```c
// fs/super.c 的 super_cache_count()
unsigned long ret = list_lru_shrink_count(&sb->s_dentry_lru, sc);
ret += list_lru_shrink_count(&sb->s_inode_lru, sc);
return ret / (long)sysctl_vfs_cache_pressure * 100;
```

- `vfs_cache_pressure = 0`：dcache/icache 几乎不回收（永久缓存）
- `vfs_cache_pressure = 100`：与文件页等比回收
- `vfs_cache_pressure = 200`：倍速回收 dcache/icache

---

## 21. OOM Killer 深度分析

### 21.1 OOM Killer 触发条件

OOM Killer 是内存回收的最后手段，在 `mm/page_alloc.c` 的分配失败路径上，经过多轮回收重试后仍无法满足分配时触发：

```c
// mm/page_alloc.c（__alloc_pages_may_oom 调用路径）
bool out_of_memory(struct oom_control *oc)
{
    // mm/oom_kill.c:1119
    unsigned long freed = 0;

    if (oom_killer_disabled)
        return false;

    // 1. 通知链：给驱动/子系统最后一次释放内存的机会
    if (!is_memcg_oom(oc)) {
        blocking_notifier_call_chain(&oom_notify_list, 0, &freed);
        if (freed > 0 && !is_sysrq_oom(oc))
            return true;  // 有人释放了内存，不需要 kill
    }

    // 2. 若分配者进程本身正在退出，直接标记并让它退出
    if (task_will_free_mem(current)) {
        mark_oom_victim(current);
        queue_oom_reaper(current);
        return true;
    }

    // 3. 确定分配约束（全局/cpuset/mempolicy/memcg）
    oc->constraint = constrained_alloc(oc);

    // 4. 检查 panic_on_oom
    check_panic_on_oom(oc);

    // 5. 若设置了 oom_kill_allocating_task，直接 kill 分配者
    if (!is_memcg_oom(oc) && sysctl_oom_kill_allocating_task &&
        current->mm && !oom_unkillable_task(current) &&
        current->signal->oom_score_adj != OOM_SCORE_ADJ_MIN) {
        oc->chosen = current;
        oom_kill_process(oc, "Out of memory (oom_kill_allocating_task)");
        return true;
    }

    // 6. 选择最"坏"的进程
    select_bad_process(oc);

    if (!oc->chosen) {
        pr_warn("Out of memory and no killable processes...\n");
        if (!is_sysrq_oom(oc) && !is_memcg_oom(oc))
            panic("System is deadlocked on memory\n");
    }

    // 7. 执行 kill
    if (oc->chosen && oc->chosen != (void *)-1UL)
        oom_kill_process(oc, !is_memcg_oom(oc) ?
                         "Out of memory" : "Memory cgroup out of memory");
    return !!oc->chosen;
}
```

### 21.2 oom_badness：评分算法

`mm/oom_kill.c:202`，这是 OOM 受害者选择的核心评分函数：

```c
long oom_badness(struct task_struct *p, unsigned long totalpages)
{
    long points;
    long adj;

    if (oom_unkillable_task(p))
        return LONG_MIN;  // 不可杀（init, kthread等）

    p = find_lock_task_mm(p);
    if (!p)
        return LONG_MIN;

    adj = (long)p->signal->oom_score_adj;
    // oom_score_adj = OOM_SCORE_ADJ_MIN(-1000) 表示完全不可杀
    if (adj == OOM_SCORE_ADJ_MIN || mm_flags_test(MMF_OOM_SKIP, p->mm) ||
            in_vfork(p)) {
        task_unlock(p);
        return LONG_MIN;
    }

    // 基础分 = RSS + swap + 页表
    points = get_mm_rss_sum(p->mm)
           + get_mm_counter_sum(p->mm, MM_SWAPENTS)
           + mm_pgtables_bytes(p->mm) / PAGE_SIZE;
    task_unlock(p);

    // oom_score_adj 修正
    // adj 范围：-1000 到 +1000
    // adj * totalpages / 1000 = adj 占总内存的比例（单位：页）
    adj *= totalpages / 1000;
    points += adj;

    return points;
}
```

**评分公式解析：**

```
oom_score = (RSS + swap + pagetables) + oom_score_adj * totalmem / 1000

其中：
  RSS        = 物理内存占用（匿名 + 文件 + 共享内存）
  swap       = 正在 swap 中的页面数
  pagetables = 页表本身占用的内存

oom_score_adj 的作用：
  +1000 → 额外 +totalmem（相当于最坏，优先被 kill）
  -1000 → 额外 -totalmem（相当于最好，不会被 kill）
  0     → 纯粹按内存使用量判断
```

### 21.3 oom_score_adj 的用户空间接口

每个进程可以通过 `/proc/<pid>/oom_score_adj` 调整其 OOM 优先级：

```bash
# 将进程设为不可被 OOM kill（需要 CAP_SYS_RESOURCE）
echo -1000 > /proc/<pid>/oom_score_adj

# 让进程优先被 OOM kill
echo 1000 > /proc/<pid>/oom_score_adj

# 查看当前进程的 OOM 分数
cat /proc/<pid>/oom_score          # 当前分数（0-1000）
cat /proc/<pid>/oom_score_adj      # 调整值（-1000 到 +1000）
```

内核在 `mm/oom_kill.c:70` 定义了保护锁：

```c
DEFINE_MUTEX(oom_adj_mutex);  // 序列化 oom_score_adj 和 oom_score_adj_min 更新
```

### 21.4 select_bad_process：遍历所有进程

`mm/oom_kill.c:365`：

```c
static void select_bad_process(struct oom_control *oc)
{
    oc->chosen_points = LONG_MIN;

    if (is_memcg_oom(oc))
        // memcg OOM：只在 memcg 内部选择
        mem_cgroup_scan_tasks(oc->memcg, oom_evaluate_task, oc);
    else {
        // 全局 OOM：遍历所有进程
        struct task_struct *p;
        rcu_read_lock();
        for_each_process(p)
            if (oom_evaluate_task(p, oc))  // 返回非零表示终止遍历
                break;
        rcu_read_unlock();
    }
}
```

`oom_evaluate_task()` 对每个进程：
1. 过滤不可杀进程（`oom_unkillable_task`）
2. NUMA 场景下检查 cpuset 资格（`oom_cpuset_eligible`）
3. 若进程已是 OOM 受害者且未设 `MMF_OOM_SKIP`，终止遍历（避免重复 kill）
4. 若进程设置了 `oom_task_origin`（分配大量内存的进程），优先选择
5. 调用 `oom_badness()` 计分，选分数最高的

### 21.5 __oom_kill_process：执行 kill

`mm/oom_kill.c:928`：

```c
static void __oom_kill_process(struct task_struct *victim, const char *message)
{
    // 1. 增加 OOM_KILL 计数器
    count_vm_event(OOM_KILL);
    memcg_memory_event_mm(mm, MEMCG_OOM_KILL);

    // 2. 先发 SIGKILL（在授予内存储备访问权之前！）
    //    防止受害者在收到信号前继续分配内存
    do_send_sig_info(SIGKILL, SEND_SIG_PRIV, victim, PIDTYPE_TGID);

    // 3. 标记为 OOM 受害者（授予使用内存储备的权限）
    mark_oom_victim(victim);

    // 4. 打印日志
    pr_err("Killed process %d (%s) total-vm:%lukB, anon-rss:%lukB, "
           "file-rss:%lukB, shmem-rss:%lukB, UID:%u "
           "pgtables:%lukB oom_score_adj:%d\n", ...);

    // 5. 对共享同一 mm 的所有其他线程也发 SIGKILL
    rcu_read_lock();
    for_each_process(p) {
        if (!process_shares_mm(p, mm))
            continue;
        if (same_thread_group(p, victim))
            continue;
        if (is_global_init(p)) {
            can_oom_reap = false;  // init 共享 mm，无法 reap
            continue;
        }
        do_send_sig_info(SIGKILL, SEND_SIG_PRIV, p, PIDTYPE_TGID);
    }
    rcu_read_unlock();

    // 6. 启动 OOM reaper 协助快速释放内存
    if (can_oom_reap)
        queue_oom_reaper(victim);
}
```

### 21.6 OOM Reaper：异步内存快速释放

OOM Reaper 是 Linux 3.19 引入的机制，它在专用内核线程中直接解除 OOM 受害者的匿名内存映射，不必等待进程正常退出：

```c
// mm/oom_kill.c:650
static int oom_reaper(void *unused)
{
    while (true) {
        // 等待 reap 请求
        wait_event_freezable(oom_reaper_wait, oom_reaper_list != NULL);

        spin_lock_irq(&oom_reaper_lock);
        tsk = oom_reaper_list;
        oom_reaper_list = tsk->oom_reaper_list;
        spin_unlock_irq(&oom_reaper_lock);

        oom_reap_task(tsk);
    }
}
```

`__oom_reap_task_mm()` 的核心操作（`mm/oom_kill.c:516`）：

```c
// 设置 MMF_UNSTABLE，告知所有用户 mm 内容不再稳定
mm_flags_set(MMF_UNSTABLE, mm);

// 从地址空间末尾开始倒序遍历所有 VMA（减少与退出中进程的竞争）
mas_for_each_rev(&mas, vma, 0) {
    if (vma->vm_flags & (VM_HUGETLB|VM_PFNMAP))
        continue;
    // 只处理匿名页和私有映射（文件页已被回收，无需处理）
    if (vma_is_anonymous(vma) || !(vma->vm_flags & VM_SHARED)) {
        // 解除 VMA 范围内所有 PTE 映射
        unmap_page_range(&tlb, vma, range.start, range.end, NULL);
    }
}
```

### 21.7 cgroup OOM 与全局 OOM 的区别

```
全局 OOM：
  触发：物理内存 + swap 耗尽
  范围：选择整个系统中分数最高的进程
  约束：CONSTRAINT_NONE / CPUSET / MEMORY_POLICY

cgroup OOM（memcg）：
  触发：memcg 的 memory.max 限制被超过且回收失败
  范围：只在对应的 memcg 树中选择
  额外：若设置了 memory.oom.group=1，则 kill 整个 cgroup 中所有进程
```

cgroup OOM kill 整组（`mm/oom_kill.c:1063-1069`）：

```c
oom_group = mem_cgroup_get_oom_group(victim, oc->memcg);
__oom_kill_process(victim, message);

if (oom_group) {
    memcg_memory_event(oom_group, MEMCG_OOM_GROUP_KILL);
    mem_cgroup_scan_tasks(oom_group, oom_kill_memcg_member, message);
    mem_cgroup_put(oom_group);
}
```

### 21.8 process_mrelease：用户空间协助 OOM 清理

Linux 5.14 引入 `process_mrelease(2)` 系统调用（`mm/oom_kill.c:1211`），允许用户空间的 OOM 管理器（如 systemd 的 `oomd`）在进程退出前主动解除其内存映射，比等待进程自然退出更快地回收内存：

```bash
# 用法示例（systemd-oomd 内部）
int fd = pidfd_open(victim_pid, 0);
syscall(SYS_process_mrelease, fd, 0);
```

---

## 22. cgroup v2 内存控制器与回收

### 22.1 memory.min / memory.low / memory.high / memory.max 的语义

cgroupv2 的内存控制器提供四个限制参数，形成分层保护和限制体系：

```
memory.min  ：硬保护（绝对保证）
              只要系统有内存，此 cgroup 的内存不会被回收
              即使父 cgroup 也不能从子 cgroup 超过 min 的部分回收

memory.low  ：软保护（尽力保证）
              系统在全局回收时尽量不回收此 cgroup
              若系统非常紧张，仍可能被回收（区别于 min）

memory.high ：软限制（减速）
              使用量超过此值时，内核触发回收并对分配者加延迟
              可以短暂超过，但会被惩罚

memory.max  ：硬限制（OOM）
              使用量达到此值后，触发 memcg 内的 OOM killer
              不可超过（除非 PF_MEMALLOC 等特殊情况）
```

### 22.2 memory.high 的节流实现

`mm/memcontrol.c:2088` 中的 `reclaim_high()`：

```c
static unsigned long reclaim_high(struct mem_cgroup *memcg,
                                  unsigned int nr_pages, gfp_t gfp_mask)
{
    unsigned long nr_reclaimed = 0;
    do {
        // 检查使用量是否超过 high 限制
        if (page_counter_read(&memcg->memory) <= READ_ONCE(memcg->memory.high))
            continue;

        memcg_memory_event(memcg, MEMCG_HIGH);  // 触发事件通知

        psi_memstall_enter(&pflags);
        // 触发 memcg 级别的回收
        nr_reclaimed += try_to_free_mem_cgroup_pages(memcg, nr_pages,
                                                     gfp_mask,
                                                     MEMCG_RECLAIM_MAY_SWAP,
                                                     NULL);
        psi_memstall_leave(&pflags);
        // 向父 cgroup 传播检查
    } while ((memcg = parent_mem_cgroup(memcg)) && !mem_cgroup_is_root(memcg));

    return nr_reclaimed;
}
```

### 22.3 memory.high 的指数延迟惩罚

当 memcg 超过 `memory.high` 后，内核对分配者施加指数增长的延迟（`mm/memcontrol.c:2173-2174`）：

```c
#define MEMCG_DELAY_PRECISION_SHIFT 20
#define MEMCG_DELAY_SCALING_SHIFT   14

// 超量 = (usage - high) / high（精度放大后）
// 延迟 = (超量^2) >> MEMCG_DELAY_SCALING_SHIFT
```

来自内核注释的延迟表（high = 100 MB 时）：

```
usage | 每次分配延迟
------+-------------
100M  |    0 ms
101M  |    6 ms
102M  |   25 ms
103M  |   57 ms
104M  |  102 ms
105M  |  159 ms
106M  |  230 ms
...
118M  | 2000 ms（上限）
```

这种指数惩罚机制比硬限制更温和，给进程时间来减少使用量，同时防止突发 burst。

### 22.4 try_charge_memcg：内存计费与回收重试

`mm/memcontrol.c:2355`，每次分配内存时的 memcg 计费函数：

```c
static int try_charge_memcg(struct mem_cgroup *memcg, gfp_t gfp_mask,
                             unsigned int nr_pages)
{
    int nr_retries = MAX_RECLAIM_RETRIES;  // 最多重试次数
    struct mem_cgroup *mem_over_limit;

retry:
    // 快速路径：使用 per-CPU stock（批量计费）
    if (consume_stock(memcg, nr_pages))
        return 0;

    // 慢速路径：直接计费
    if (!page_counter_try_charge(&memcg->memory, batch, &counter))
        goto over_limit;
    return 0;

over_limit:
    mem_over_limit = mem_cgroup_from_counter(counter, memory);

    // 防止递归（回收操作本身可能需要分配内存）
    if (unlikely(current->flags & PF_MEMALLOC))
        goto force;

    // 触发 memcg 级别的回收
    __memcg_memory_event(mem_over_limit, MEMCG_MAX, allow_spinning);
    nr_reclaimed = try_to_free_mem_cgroup_pages(mem_over_limit, nr_pages,
                                                gfp_mask, reclaim_options, NULL);

    // 回收成功后重试
    if (mem_cgroup_margin(mem_over_limit) >= nr_pages)
        goto retry;

    // 排尽 per-CPU stock 后重试
    if (!drained) {
        drain_all_stock(mem_over_limit);
        drained = true;
        goto retry;
    }

    // 重试次数耗尽，触发 memcg OOM
    if (nr_retries--)
        goto retry;

    // 触发 memcg OOM Killer
    if (mem_cgroup_oom(mem_over_limit, gfp_mask,
                       get_order(nr_pages * PAGE_SIZE))) {
        passed_oom = true;
        goto retry;
    }

nomem:
    return -ENOMEM;
}
```

### 22.5 memory.min / memory.low 在 shrink_lruvec 中的保护

`apply_proportional_protection()` 在计算扫描量时，根据 `memory.min` 和 `memory.low` 对 lruvec 的扫描量进行比例削减：

```
若 memcg 使用量 < memory.min：
  scan = 0（完全不扫描）

若 memory.min <= 使用量 < memory.low：
  scan = scan * (usage - min) / (low - min)
  （按超出 min 的比例缩减扫描量）

若 使用量 >= memory.low：
  scan 不受保护影响
```

这保证了设置了 `memory.min` 的 cgroup 在全局回收压力下得到真正的内存保护。

### 22.6 cgroup 层次化回收

cgroup v2 的 `memory.high` 检查是层次化的（`mm/memcontrol.c:2226`）：

```c
// 向上遍历 cgroup 树，找到超量最大的祖先
static u64 mem_find_max_overage(struct mem_cgroup *memcg)
{
    u64 overage, max_overage = 0;
    do {
        overage = calculate_overage(page_counter_read(&memcg->memory),
                                    READ_ONCE(memcg->memory.high));
        max_overage = max(overage, max_overage);
    } while ((memcg = parent_mem_cgroup(memcg)) && !mem_cgroup_is_root(memcg));
    return max_overage;
}
```

即使子 cgroup 本身没超过 `memory.high`，如果其父 cgroup 超过了，子 cgroup 的分配也会被延迟。

### 22.7 PSI（Pressure Stall Information）与内存压力监控

cgroupv2 的 PSI 接口（`/sys/fs/cgroup/<cgroup>/memory.pressure`）提供细粒度的内存压力数据：

```bash
# 查看内存压力
cat /sys/fs/cgroup/myapp/memory.pressure
# 输出格式：
# some avg10=0.00 avg60=0.00 avg300=0.00 total=0
# full avg10=0.00 avg60=0.00 avg300=0.00 total=0

# some：至少有一个任务因内存等待而停顿的时间占比
# full：所有任务因内存等待而停顿的时间占比
```

PSI 在 `reclaim_high()` 和 `try_charge_memcg()` 中通过 `psi_memstall_enter()` / `psi_memstall_leave()` 追踪回收造成的停顿时间。

---

## 23. 回收限速机制：reclaim_throttle

### 23.1 四种节流原因

`mm/vmscan.c:530` 的 `reclaim_throttle()` 函数处理四种不同的回收瓶颈：

```c
enum vmscan_throttle_state {
    VMSCAN_THROTTLE_WRITEBACK,  // 等待脏页写回
    VMSCAN_THROTTLE_ISOLATED,   // 太多页面被并发隔离
    VMSCAN_THROTTLE_NOPROGRESS, // 无法取得回收进展
    VMSCAN_THROTTLE_CONGESTED,  // 设备 I/O 拥塞
};
```

对应的等待时间（`mm/vmscan.c:557-584`）：

```
VMSCAN_THROTTLE_WRITEBACK:  HZ/10 (100ms)
VMSCAN_THROTTLE_CONGESTED:  1 jiffie (很短)
VMSCAN_THROTTLE_NOPROGRESS: 1 jiffie (很短，防止 CPU 空转)
VMSCAN_THROTTLE_ISOLATED:   HZ/50 (20ms)
```

### 23.2 各节流的触发场景

**VMSCAN_THROTTLE_WRITEBACK** 在以下情况触发：

```
场景 A（shrink_inactive_list）：
  stat.nr_unqueued_dirty == nr_taken  且
  !writeback_throttling_sane(sc)      （cgroupv1 场景）
  → 回收遇到全是未写回的脏页，等待 flusher

场景 B（shrink_node，mm/vmscan.c:6104）：
  节点处于 PGDAT_WRITEBACK 状态（太多 writeback 页面）
  且回收无法取得有效进展
  → 等待 writeback 完成
```

**VMSCAN_THROTTLE_NOPROGRESS** 在 `consider_reclaim_throttle()` 中触发（`mm/vmscan.c:6183`）：

```c
static void consider_reclaim_throttle(pg_data_t *pgdat, struct scan_control *sc)
{
    // 若当前节点无进展，且有其他线程在等待
    if (pgdat->nr_reclaim_start != reclaim_count &&
        !pgdat_balanced(pgdat, sc->order, sc->reclaim_idx)) {
        reclaim_throttle(pgdat, VMSCAN_THROTTLE_NOPROGRESS);
    }
}
```

### 23.3 writeback 节流的退出机制

写回节流通过 `__acct_reclaim_writeback()` 退出（`mm/vmscan.c:604`）：

```c
void __acct_reclaim_writeback(pg_data_t *pgdat, struct folio *folio,
                               int nr_throttled)
{
    node_stat_add_folio(folio, NR_THROTTLED_WRITTEN);
    unsigned long nr_written = node_page_state(pgdat, NR_THROTTLED_WRITTEN)
                             - READ_ONCE(pgdat->nr_reclaim_start);

    // 当已写回的页数超过等待中的线程数 * 2 时，唤醒所有等待者
    if (nr_written > SWAP_CLUSTER_MAX * nr_throttled)
        wake_up(&pgdat->reclaim_wait[VMSCAN_THROTTLE_WRITEBACK]);
}
```

这确保了等待写回的回收者不会无限期阻塞：每次 writeback 完成都有机会唤醒等待者。

### 23.4 throttle_direct_reclaim 的等待逻辑

`mm/vmscan.c:6486`，直接回收的全局节流：

```c
// 若内存高于 WMARK_MIN，不节流
if (allow_direct_reclaim(pgdat))
    goto out;

// 统计节流事件
count_vm_event(PGSCAN_DIRECT_THROTTLE);

// 等待：直到 kswapd 使内存恢复到 WMARK_MIN 以上
// 或进程收到致命信号
wait_event_killable(pgdat->pfmemalloc_wait,
                    allow_direct_reclaim(pgdat));
```

`pfmemalloc_wait` 由 kswapd 在成功回收后唤醒（`mm/vmscan.c:6834`）：

```c
// balance_pgdat 成功后
wake_up_all(&pgdat->pfmemalloc_wait);
```

---

## 24. 回收相关的 tracepoint 与调试方法

### 24.1 vmscan tracepoint 完整列表

`include/trace/events/vmscan.h` 定义了全套回收 tracepoint：

| tracepoint | 触发时机 | 关键字段 |
|-----------|---------|---------|
| `mm_vmscan_kswapd_sleep` | kswapd 进入睡眠 | nid |
| `mm_vmscan_kswapd_wake` | kswapd 被唤醒 | nid, zid, order |
| `mm_vmscan_wakeup_kswapd` | wakeup_kswapd() 调用 | nid, zid, order, gfp_flags |
| `mm_vmscan_direct_reclaim_begin` | 直接回收开始 | order, gfp_flags |
| `mm_vmscan_direct_reclaim_end` | 直接回收结束 | nr_reclaimed |
| `mm_vmscan_memcg_reclaim_begin` | memcg 回收开始 | - |
| `mm_vmscan_memcg_reclaim_end` | memcg 回收结束 | nr_reclaimed |
| `mm_vmscan_lru_isolate` | 从 LRU 隔离页面 | nr_requested, nr_taken, lru |
| `mm_vmscan_write_folio` | 触发 folio 写回 | pfn, reclaim_flags |
| `mm_vmscan_lru_shrink_inactive` | shrink_inactive_list 完成 | node, nr_scanned, nr_reclaimed, stat |
| `mm_vmscan_lru_shrink_active` | shrink_active_list 完成 | node, nr_scanned, nr_deactivated |
| `mm_vmscan_node_reclaim_begin` | 节点本地回收开始 | nid |
| `mm_vmscan_throttled` | 回收被节流 | nid, usecs_timeout, usecs_delayed, reason |

### 24.2 使用 perf 跟踪回收事件

```bash
# 跟踪所有 vmscan tracepoint（综合视图）
perf record -e 'mm:mm_vmscan_*' -a sleep 10
perf script

# 只关注 kswapd 唤醒和直接回收
perf stat -e mm:mm_vmscan_kswapd_wake,mm:mm_vmscan_direct_reclaim_begin \
          -a sleep 30

# 统计各类回收发生次数
perf stat -e mm:mm_vmscan_lru_shrink_inactive,\
             mm:mm_vmscan_lru_shrink_active,\
             mm:mm_vmscan_throttled \
          -a -- workload
```

### 24.3 ftrace 动态跟踪回收函数

```bash
# 使用 ftrace 跟踪 shrink_folio_list 的调用栈
echo function_graph > /sys/kernel/debug/tracing/current_tracer
echo shrink_folio_list > /sys/kernel/debug/tracing/set_graph_function
echo 1 > /sys/kernel/debug/tracing/tracing_on
# ... 运行负载 ...
cat /sys/kernel/debug/tracing/trace | head -200
echo 0 > /sys/kernel/debug/tracing/tracing_on

# 跟踪 balance_pgdat 的完整子调用图
echo balance_pgdat > /sys/kernel/debug/tracing/set_graph_function
```

### 24.4 /proc/vmstat 关键字段解读

`/proc/vmstat` 是内存回收监控的核心数据源，关键字段：

```bash
# 扫描相关
pgscan_kswapd      # kswapd 扫描的页面总数
pgscan_direct      # 直接回收扫描的页面总数
pgscan_direct_throttle  # 直接回收被节流的次数

# 回收相关
pgsteal_kswapd     # kswapd 实际回收的页面数
pgsteal_direct     # 直接回收实际回收的页面数
pgsteal_anon       # 回收的匿名页数（含两种路径）
pgsteal_file       # 回收的文件页数

# 活跃度
pgrefill           # 从 active 降级到 inactive 的页面数
pgactivate         # 从 inactive 晋升到 active 的页面数

# 工作集检测
workingset_refault_anon   # 匿名页 refault 次数
workingset_refault_file   # 文件页 refault 次数
workingset_activate_anon  # 因 refault 被激活的匿名页数
workingset_activate_file  # 因 refault 被激活的文件页数
workingset_restore_anon   # 直接恢复 workingset 成员的匿名页数
workingset_restore_file   # 直接恢复 workingset 成员的文件页数
workingset_nodereclaim    # 节点级别的 workingset 回收次数

# Slab 回收
pginodesteal       # 通过 inode 回收获得的页面数
kswapd_inodesteal  # kswapd 通过 inode 回收获得的页面数
slabs_scanned      # shrinker 扫描的 slab 对象数

# OOM
oom_kill           # OOM kill 次数

# NUMA
pgdemote_kswapd    # kswapd 降级的页面数（NUMA tiering）
pgdemote_direct    # 直接回收降级的页面数
```

### 24.5 /proc/meminfo 关键字段

```bash
cat /proc/meminfo

MemTotal:       内核可用总物理内存
MemFree:        完全空闲的页面
MemAvailable:   估计可用于分配的内存（含可回收缓存，比 MemFree 更准确）
Buffers:        块设备 buffer cache（文件元数据等）
Cached:         页面缓存（文件数据）
SwapCached:     在 swap 中但已读回内存的页面
Active:         近期使用过的页面（active LRU）
Inactive:       近期未使用的页面（inactive LRU）
Active(anon):   活跃匿名页
Inactive(anon): 非活跃匿名页
Active(file):   活跃文件页
Inactive(file): 非活跃文件页
Unevictable:    不可驱逐页面（mlock 等）
Mlocked:        mlock 锁定的内存
SwapTotal:      swap 总容量
SwapFree:       swap 剩余容量
Dirty:          脏页（待写回）
Writeback:      正在写回的页面
AnonPages:      匿名页总量
Mapped:         已映射到进程地址空间的文件页
Shmem:          共享内存页面
KReclaimable:   内核中可回收的内存（slab 等）
Slab:           slab 分配器使用的总内存
SReclaimable:   可回收 slab 内存（dcache、icache 等）
SUnreclaim:     不可回收 slab 内存（内核运行时数据结构）
```

### 24.6 debugfs 调试接口

```bash
# 查看各 LRU 链表的详细统计
cat /sys/kernel/debug/lru_gen          # MGLRU 各代详情（若启用）

# 查看 shrinker 信息
cat /sys/kernel/debug/shrinker_info   # 各 shrinker 对象数统计

# 查看 memcg 内存使用（cgroupv2）
cat /sys/fs/cgroup/myapp/memory.current      # 当前使用量
cat /sys/fs/cgroup/myapp/memory.stat         # 详细统计
cat /sys/fs/cgroup/myapp/memory.events       # 事件计数（oom, high等）
cat /sys/fs/cgroup/myapp/memory.pressure     # PSI 压力数据
```

### 24.7 bpftrace 动态分析脚本

```bash
# 统计每个进程触发直接回收的次数
bpftrace -e '
kprobe:try_to_free_pages {
    @reclaim[comm] = count();
}
interval:s:5 {
    print(@reclaim);
    clear(@reclaim);
}
'

# 分析 OOM 选择过程
bpftrace -e '
kprobe:oom_badness {
    printf("pid=%d comm=%s\n", args->p->pid, args->p->comm);
}
'

# 追踪 kswapd 的睡眠/唤醒周期
bpftrace -e '
tracepoint:vmscan:mm_vmscan_kswapd_sleep { printf("kswapd sleep nid=%d\n", args->nid); }
tracepoint:vmscan:mm_vmscan_kswapd_wake  { printf("kswapd wake  nid=%d order=%d\n", args->nid, args->order); }
'

# 监控 workingset refault 率
bpftrace -e '
tracepoint:filemap:mm_filemap_add_to_page_cache {
    @fault_total = count();
}
interval:s:1 {
    printf("faults: %d\n", @fault_total);
    @fault_total = 0;
}
'
```

### 24.8 内存压力模拟与测试工具

```bash
# 使用 stress-ng 施加内存压力
stress-ng --vm 4 --vm-bytes 80% --timeout 60s

# 使用 cgroup 限制内存，观察回收行为
mkdir /sys/fs/cgroup/test
echo "512M" > /sys/fs/cgroup/test/memory.max
echo "256M" > /sys/fs/cgroup/test/memory.high
echo $$ > /sys/fs/cgroup/test/cgroup.procs
# 现在在此 shell 中运行工作负载

# 触发 /proc/sys/vm/drop_caches 观察效果
sync
echo 1 > /proc/sys/vm/drop_caches  # 清除 page cache
echo 2 > /proc/sys/vm/drop_caches  # 清除 slab
echo 3 > /proc/sys/vm/drop_caches  # 清除 page cache + slab
```

---

## 25. 内存回收全链路数据流图

### 25.1 完整调用链总览

```
                         内存分配请求
                               |
                    __alloc_pages() [mm/page_alloc.c]
                               |
                   +-- fastpath: get_page_from_freelist()
                   |           (free >= WMARK_LOW)
                   |
                   +-- slowpath: __alloc_pages_slowpath()
                               |
             +------------------+-------------------+
             |                  |                   |
      wake_all_kswapds()  direct compact    direct reclaim
             |                                      |
         kswapd唤醒                    throttle_direct_reclaim()
             |                                      |
    [异步后台回收]                        [同步阻塞回收]
             |                                      |
    balance_pgdat()                      try_to_free_pages()
             |                                      |
    kswapd_shrink_node()              do_try_to_free_pages()
             |                                      |
             +------------------+-------------------+
                                |
                         shrink_zones()
                                |
                  for each zone in zonelist:
                         shrink_node()
                                |
                  +-------------+-------------+
                  |                           |
         shrink_node_memcgs()          lru_gen_shrink_node()
          (传统 LRU 路径)                  (MGLRU 路径)
                  |
         for each memcg:
                  |
          +-------+-------+
          |               |
   shrink_lruvec()   shrink_slab()
          |               |
   get_scan_count()  do_shrink_slab()
          |               |
   shrink_list()    shrinker->scan_objects()
     |       |
active  inactive
 list    list
     |       |
shrink_  shrink_
active_  inactive_
list()   list()
              |
     isolate_lru_folios()
              |
     shrink_folio_list()  <-- 核心回收决策
              |
    +---------+---------+
    |         |         |
 reclaim   keep/    activate
  页面     skip      页面
    |
  +-+-------------------+
  |                     |
file页面            anon页面
  |                     |
delete_from_        folio_alloc_swap()
page_cache()        try_to_unmap()
  |                 pageout()
workingset_         delete_from_
eviction()          swap_cache()
  |                     |
  +----------+----------+
             |
     __free_pages()
     归还 buddy allocator
```

### 25.2 LRU 状态转换全图

```
                        新建页面
                           |
                    folio_add_lru()
                           |
             +-------------+-------------+
             |                           |
           匿名页                      文件页
             |                           |
    INACTIVE_ANON                 INACTIVE_FILE
         [tail]                       [tail]
             |                           |
             | folio_mark_accessed()     | folio_mark_accessed()
             | (第一次访问)              | (第一次访问)
             v                           v
    [PG_referenced=1]             [PG_referenced=1]
             |                           |
             | folio_mark_accessed()     | folio_mark_accessed()
             | (第二次访问)              | (第二次访问)
             v                           v
      ACTIVE_ANON                  ACTIVE_FILE
         [head]                       [head]
             |                           |
             | shrink_active_list()      | shrink_active_list()
             | (回收压力)               | (回收压力)
             v                           v
    INACTIVE_ANON                 INACTIVE_FILE
         [head]                       [head]
             |                           |
             | shrink_inactive_list()    | shrink_inactive_list()
             | folio_check_references()  | folio_check_references()
             |                           |
    +--------+--------+        +--------+--------+
    |        |        |        |        |        |
 ACTIVATE  KEEP   RECLAIM   ACTIVATE  KEEP   RECLAIM
    |               |           |               |
  回到             swap       回到           从 XArray
 ACTIVE           写回        ACTIVE         解绑释放
                    |
              buddy allocator
```

### 25.3 OOM Killer 决策树

```
out_of_memory()
      |
      +-- oom_killer_disabled? → return false
      |
      +-- 通知链 oom_notify_list → 有释放? → return true
      |
      +-- task_will_free_mem(current)? → 标记+reap → return true
      |
      +-- constrained_alloc() → 确定约束类型
      |     CONSTRAINT_NONE     : totalpages = RAM + swap
      |     CONSTRAINT_CPUSET   : 只计 cpuset 允许的节点
      |     CONSTRAINT_MEMCG    : totalpages = memcg.max
      |
      +-- check_panic_on_oom()
      |     panic_on_oom=1 + CONSTRAINT_NONE → panic
      |     panic_on_oom=2 → 无条件 panic
      |
      +-- sysctl_oom_kill_allocating_task?
      |     直接 kill current（若可 kill）
      |
      +-- select_bad_process()
      |     for_each_process():
      |       oom_evaluate_task()
      |         oom_badness() = RSS + swap + pgtable + adj*total/1000
      |         选分数最高者
      |
      +-- oom_kill_process()
            |
            +-- task_will_free_mem(victim)? → mark + reap
            |
            +-- dump_header() + dump_oom_victim()  打印诊断信息
            |
            +-- mem_cgroup_get_oom_group()  检查是否需要 kill 整个 cgroup
            |
            +-- __oom_kill_process()
            |     SIGKILL → mark_oom_victim → 打印日志 → kill 共享 mm 的其他进程
            |     queue_oom_reaper() → 异步解除内存映射
            |
            +-- 若 oom_group: 对 cgroup 内所有进程 oom_kill_memcg_member()
```

### 25.4 cgroup 内存控制流程

```
进程分配内存
      |
      v
mem_cgroup_charge() → try_charge_memcg()
      |
      +-- consume_stock()      [快速路径：per-CPU 批量计费]
      |         |
      |       成功 → return 0
      |
      +-- page_counter_try_charge(memcg->memory)
      |         |
      |       成功 → done_restock → 补充 stock → return 0
      |         |
      |       失败（超过 memory.max）
      |               |
      |               +-- PF_MEMALLOC → force（绕过限制）
      |               |
      |               +-- task_in_memcg_oom → nomem
      |               |
      |               +-- try_to_free_mem_cgroup_pages()
      |               |     → shrink_lruvec (memcg LRU)
      |               |     → shrink_slab (memcg shrinker)
      |               |
      |               +-- 回收成功 → retry
      |               |
      |               +-- drain_all_stock() → retry
      |               |
      |               +-- nr_retries-- > 0 → retry
      |               |
      |               +-- mem_cgroup_oom() → OOM kill → retry
      |               |
      |               +-- return -ENOMEM

分配完成后：
  page_counter_read() > memory.high?
      |
      +-- 当前任务标记 needs_high_work
      |
      +-- __mem_cgroup_handle_over_high()
            |
            +-- reclaim_high()
            |     try_to_free_mem_cgroup_pages()
            |
            +-- 若仍超量：calculate_high_delay() → schedule_timeout(delay)
                  指数惩罚延迟（最大 2 秒）
```

---

## 关键数据结构关系图

```
pg_data_t (NUMA 节点)
  |
  +-- kswapd (kthread)
  |     PF_MEMALLOC | PF_KSWAPD
  |
  +-- kswapd_wait (wait_queue)
  |
  +-- pfmemalloc_wait (wait_queue)
  |
  +-- reclaim_wait[4] (wait_queues，对应 4 种节流原因)
  |
  +-- struct zone[MAX_NR_ZONES]
  |     |
  |     +-- _watermark[NR_WMARK]
  |     +-- watermark_boost
  |     +-- flags (ZONE_BOOSTED_WATERMARK 等)
  |
  +-- struct lruvec (节点级 lruvec，memcg disabled 时使用)
        |
        +-- lists[NR_LRU_LISTS]  ← 5 条 LRU 链表
        +-- lrugen               ← MGLRU 数据
        +-- nonresident_age      ← workingset 时钟

mem_cgroup
  |
  +-- struct page_counter memory (含 min/low/high/max)
  +-- struct page_counter memsw
  +-- struct page_counter swap
  |
  +-- struct lruvec (memcg 级 lruvec)
  |     +-- lists[NR_LRU_LISTS]
  |     +-- lrugen
  |     +-- nonresident_age
  |
  +-- high_work (work_struct，处理 memory.high 超量)
  |
  +-- struct shrinker_map (memcg 感知 shrinker 位图)

struct folio
  |
  +-- flags
  |     PG_active     : 在 active LRU
  |     PG_referenced : 最近被访问
  |     PG_dirty      : 内容已修改，待写回
  |     PG_writeback  : 正在被写回
  |     PG_reclaim    : 标记为即将回收
  |     PG_workingset : 曾是工作集成员
  |     LRU_GEN_MASK  : MGLRU 代号 (bits)
  |     LRU_REFS_MASK : MGLRU 访问引用计数 (bits)
  |
  +-- mapping → struct address_space
  |     i_pages (XArray)
  |       正常值: folio 指针
  |       驱逐后: shadow entry (workingset 信息)
  |
  +-- _refcount (引用计数)
  +-- _mapcount (映射到进程数)
```

---

## 总结

Linux 内存回收子系统是内核中最复杂的子系统之一，涉及：

1. **触发层**：水位机制控制 kswapd 唤醒时机，直接回收作为补充
2. **策略层**：`scan_control` 统一传递回收策略，`get_scan_count()` 动态计算扫描权重
3. **执行层**：`shrink_folio_list()` 对每个页面做精细的回收决策
4. **写回层**：`writeback_control` 协调脏页写回，防止回收阻塞
5. **保护层**：workingset refault 检测防止工作集抖动，cgroup memory.min/low 提供层次化保护
6. **Slab 层**：shrinker 机制将内核对象缓存纳入回收体系
7. **最终手段**：OOM Killer 通过评分算法选择牺牲进程，OOM Reaper 快速释放内存
8. **可观测性**：丰富的 tracepoint、/proc/vmstat、cgroup PSI 提供全方位监控

核心设计原则：
- **渐进回收**：优先级递减机制使回收从温和到激进，避免过度回收
- **公平性**：`get_scan_count()` 的代价反馈机制使回收在 anon/file 之间保持平衡
- **保护工作集**：refault distance 算法保护频繁使用的页面，防止"无辜驱逐"
- **层次化控制**：cgroup v2 的 min/low/high/max 提供从软保护到硬限制的全套工具

---

*由 Claude Code 分析生成*

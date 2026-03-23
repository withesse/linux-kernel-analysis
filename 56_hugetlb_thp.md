# Linux 内核大页机制深度分析：HugeTLB 与透明大页（THP）

## 概述

现代处理器通过 TLB（Translation Lookaside Buffer）缓存虚拟地址到物理地址的映射。标准 4KB 页面在大内存应用下会导致 TLB 频繁缺失（TLB miss），降低系统性能。Linux 内核提供两种大页机制来解决这一问题：

- **HugeTLB**（静态大页）：用户程序通过 `mmap(MAP_HUGETLB)` / `shmget(SHM_HUGETLB)` 显式请求预先分配好的大页池，大小由架构决定（x86_64 上为 2MB 或 1GB）。
- **透明大页（THP，Transparent HugePage）**：内核在后台透明地将连续的 4KB 页面合并为 PMD 级别（2MB）的大页，应用无需感知。

两种机制的共同目标是减少 TLB 压力、提高内存访问效率，但设计哲学、适用场景和实现复杂度截然不同。

```
TLB 覆盖范围对比：
+--------------------------------------------------------------+
|  4KB 页   1 个 TLB 条目覆盖 4KB                               |
|  2MB 大页 1 个 TLB 条目覆盖 2MB  = 512 × 4KB                  |
|  1GB 大页 1 个 TLB 条目覆盖 1GB  = 512 × 512 × 4KB            |
+--------------------------------------------------------------+
  访问 1GB 工作集需要的 TLB 条目：
    4KB 页:   262144 条目
    2MB 大页:    512 条目
    1GB 大页:      1 条目
```

本文深度剖析两种机制的内核实现，基于 Linux 内核主线代码，引用真实源码位置与函数。

---

## 第一部分：HugeTLB 静态大页

HugeTLB 是 Linux 最早（2.6.16 时代）引入的大页机制。管理员在系统启动时（或运行时通过 sysctl）预先分配大页池，应用程序显式使用。

### 1.1 核心数据结构

#### `struct hstate` — 大页池描述符

每种大页尺寸对应一个 `hstate` 实例。内核在 `mm/hugetlb.c` 第 57 行定义全局数组：

```c
// mm/hugetlb.c:57
struct hstate hstates[HUGE_MAX_HSTATE];
```

`struct hstate` 的完整定义位于 `include/linux/hugetlb.h:666`：

```c
// include/linux/hugetlb.h:666-687
#define HSTATE_NAME_LEN 32
struct hstate {
    struct mutex resize_lock;           /* 保护 resize 操作 */
    struct lock_class_key resize_key;
    int next_nid_to_alloc;              /* 下次分配优先的 NUMA 节点（轮询） */
    int next_nid_to_free;               /* 下次释放优先的 NUMA 节点（轮询） */
    unsigned int order;                 /* 大页的 page order（2MB = order 9，1GB = order 18） */
    unsigned int demote_order;          /* 降级（demote）时的目标 order */
    unsigned long mask;                 /* 地址对齐掩码 */
    unsigned long max_huge_pages;       /* 全局最大大页数 */
    unsigned long nr_huge_pages;        /* 当前已分配到池中的总大页数 */
    unsigned long free_huge_pages;      /* 空闲可用的大页数 */
    unsigned long resv_huge_pages;      /* 已预留（reserved）但尚未实际使用的大页数 */
    unsigned long surplus_huge_pages;   /* 超额（surplus）大页数 */
    unsigned long nr_overcommit_huge_pages; /* 允许超额的最大数量 */
    struct list_head hugepage_activelist;   /* 活跃大页链表 */
    struct list_head hugepage_freelists[MAX_NUMNODES]; /* per-NUMA-node 空闲链表 */
    unsigned int max_huge_pages_node[MAX_NUMNODES];    /* per-node 最大数 */
    unsigned int nr_huge_pages_node[MAX_NUMNODES];     /* per-node 总数 */
    unsigned int free_huge_pages_node[MAX_NUMNODES];   /* per-node 空闲数 */
    unsigned int surplus_huge_pages_node[MAX_NUMNODES];/* per-node 超额数 */
    char name[HSTATE_NAME_LEN]; /* 名称，如 "hugepages-2048kB" 或 "hugepages-1048576kB" */
};
```

hstate 计数体系的精确含义：

```
+----------------------------------------------------------+
|                   hstate 计数体系                          |
+----------------------------------------------------------+
| nr_huge_pages       已进入池中的总大页数（不含 surplus）     |
|   = free_huge_pages     可直接分配的空闲大页               |
|   + resv_huge_pages     已预留但尚未建立物理映射的大页       |
|   + (已被进程占用，正在使用中的大页)                         |
+----------------------------------------------------------+
| surplus_huge_pages  超出 max_huge_pages 限制的大页         |
|   (从 buddy 系统临时借用，释放时立即归还，不进 freelists)    |
+----------------------------------------------------------+
```

`hstate` 通过 `for_each_hstate(h)` 宏（`include/linux/hugetlb.h:114`）遍历所有已注册的大页尺寸：

```c
// include/linux/hugetlb.h:114-115
#define for_each_hstate(h) \
    for ((h) = hstates; (h) < &hstates[hugetlb_max_hstate]; (h)++)
```

在 x86_64 架构上，通常有两个 `hstate` 实例：一个对应 2MB（order=9），一个对应 1GB（order=18，如果硬件支持）。

#### `struct hugepage_subpool` — 子池控制器

hugetlbfs 挂载点可以关联一个子池，限制该挂载点能使用的大页数量上限和下限，独立于全局大页池：

```c
// include/linux/hugetlb.h:37-47
struct hugepage_subpool {
    spinlock_t lock;
    long count;          /* 引用计数，挂载时为 1 */
    long max_hpages;     /* 最大大页数；-1 表示无上限 */
    long used_hpages;    /* 当前已用（含预留）大页数，针对 max_hpages 计数 */
    struct hstate *hstate;
    long min_hpages;     /* 最小大页数；-1 表示无下限保证 */
    long rsv_hpages;     /* 为满足 min_hpages 而从全局池预留的页数 */
};
```

子池的分配与释放逻辑（`mm/hugetlb.c` 第 194 行附近）：

- **`hugepage_subpool_get_pages()`**：分配时首先检查 `max_hpages` 上限，若存在 `min_hpages` 预留则优先消耗 `rsv_hpages`（不消耗全局池），不足时再向全局池申请。
- **`hugepage_subpool_put_pages()`**：释放时若 `used_hpages < min_hpages`，则将页面归还给 `rsv_hpages` 而非全局池，以维持最小池大小保证。

```
子池 / 全局池 关系图：

  mount -t hugetlbfs -o min_size=256M,max_size=512M none /mnt/huge
         |
         v
  hugepage_new_subpool(h, max=256, min=128)
         |
         +--> 从全局池预留 min_hpages=128 个大页
         |    (全局 resv_huge_pages += 128)
         |
  进程 mmap() /mnt/huge/file
         |
         +--> hugepage_subpool_get_pages()
              先消耗 rsv_hpages，再请求全局池
```

#### `struct hugetlb_vma_lock` — VMA 级保护锁

HugeTLB 共享映射面临 PMD 共享（pmd sharing）的并发问题，引入了 per-VMA 读写信号量：

```c
// include/linux/hugetlb.h:103-107
struct hugetlb_vma_lock {
    struct kref refs;            /* 引用计数 */
    struct rw_semaphore rw_sema; /* 读写信号量 */
    struct vm_area_struct *vma;  /* 指向关联的 VMA */
};
```

相关 API（`include/linux/hugetlb.h:266-279`）：

```c
// include/linux/hugetlb.h:266-279
void hugetlb_vma_lock_read(struct vm_area_struct *vma);
void hugetlb_vma_unlock_read(struct vm_area_struct *vma);
void hugetlb_vma_lock_write(struct vm_area_struct *vma);
void hugetlb_vma_unlock_write(struct vm_area_struct *vma);
int  hugetlb_vma_trylock_write(struct vm_area_struct *vma);
void hugetlb_vma_assert_locked(struct vm_area_struct *vma);
void hugetlb_vma_lock_release(struct kref *kref);
long hugetlb_change_protection(...);
void hugetlb_unshare_all_pmds(struct vm_area_struct *vma);
```

VMA 锁在 `hugetlb_vma_lock_alloc()` 中分配（`include/linux/hugetlb.h:279`），在 VMA 创建时（`mmap()` 成功后的 `hugetlb_file_mmap_prepare_success()` 钩子）调用。

#### `struct resv_map` — 预留映射

```c
// include/linux/hugetlb.h:49-67
struct resv_map {
    struct kref refs;
    spinlock_t lock;
    struct list_head regions;       /* file_region 链表（已预留的页索引区间） */
    long adds_in_progress;
    struct list_head region_cache;
    long region_cache_count;
    struct rw_semaphore rw_sema;
#ifdef CONFIG_CGROUP_HUGETLB
    struct page_counter *reservation_counter;
    unsigned long pages_per_hpage;
    struct cgroup_subsys_state *css;
#endif
};
```

`resv_map` 通过 `file_region` 链表（`include/linux/hugetlb.h:88-101`）追踪哪些 `[from, to)` 大页索引范围已被预留，保证缺页时一定能分配到大页，避免 OOM 情况下进程映射了但无法获得大页导致 SIGBUS。

```c
// include/linux/hugetlb.h:88-101
struct file_region {
    struct list_head link;
    long from;    /* 起始大页索引（含） */
    long to;      /* 结束大页索引（不含），区间表示 [from, to) */
#ifdef CONFIG_CGROUP_HUGETLB
    struct page_counter *reservation_counter;
    struct cgroup_subsys_state *css;
#endif
};
```

#### `enum hugetlb_page_flags` — 大页专用标志

`include/linux/hugetlb.h:593-601` 定义大页专用状态标志：

```c
// include/linux/hugetlb.h:593-601
enum hugetlb_page_flags {
    HPG_restore_reserve = 0,   /* 出错时需要恢复预留 */
    HPG_migratable,            /* 大页可以被迁移 */
    HPG_temporary,             /* 临时页，释放时直接还给 buddy */
    HPG_freed,                 /* 在空闲链表中 */
    HPG_vmemmap_optimized,     /* vmemmap 页面已被优化释放 */
    HPG_raw_hwp_unreliable,    /* 硬件毒化子页不可靠 */
    HPG_cma,                   /* 来自 CMA 分配器（用于 gigantic 大页） */
    __NR_HPAGEFLAGS,
};
```

这些标志通过 `HPAGEFLAG()` 宏（第 646 行）自动生成 `folio_test_hugetlb_*` / `folio_set_hugetlb_*` / `folio_clear_hugetlb_*` 函数族，存储在 `folio->private` 的位字段中。

---

### 1.2 大页预分配与池管理

#### 命令行参数解析机制

Linux 内核通过延迟解析机制处理 `hugepages=` 和 `hugepagesz=` 参数，以解决初始化顺序依赖问题（`mm/hugetlb.c:63-100`）：

```c
// mm/hugetlb.c:75-76
/* one (hugepagesz=,hugepages=) pair per hstate, one default_hugepagesz */
#define HUGE_MAX_CMDLINE_ARGS (2 * HUGE_MAX_HSTATE + 1)

// mm/hugetlb.c:96-100
#define hugetlb_early_param(str, func) \
static __init int func##args(char *s) \
{ \
    return hugetlb_add_param(s, func); \
} \
early_param(str, func##args)
```

实际的 `hugepages_setup()` 函数在 `hugetlb_parse_params()` 被调用时才真正执行，确保 `hugepagesz=` 已处理完毕并建立了对应的 `hstate`。

支持的命令行格式：

```bash
# 默认尺寸分配 1024 个大页
hugepages=1024

# 指定 2MB 大页分配 512 个
hugepagesz=2M hugepages=512

# NUMA 感知：node 0 分配 256 个，node 1 分配 256 个
hugepages=0:256,1:256

# 1GB 大页（需要硬件支持）
hugepagesz=1G hugepages=4
```

#### 运行时预分配（`/proc/sys/vm/nr_hugepages`）

写入 `/proc/sys/vm/nr_hugepages` 时，内核调用 `set_max_huge_pages()`（`mm/hugetlb.c` 第 3312 行），该函数持有 `resize_lock` 互斥锁，安全地增减大页池大小。

增加大页池时，内核尝试从 buddy 系统分配连续物理页：

```
set_max_huge_pages(h, count, nid, nodes_allowed)
    |
    +-- [count > nr_huge_pages] 增加大页
    |       +-- alloc_pool_huge_folio(h, nodes_allowed, nodes_allowed)
    |               +-- alloc_buddy_hugetlb_folio(h, gfp_mask, nid, nmask)
    |                       +-- __alloc_pages(gfp_mask, huge_page_order(h), ...)
    |                               （从 buddy 分配 order-9 或 order-18 页块）
    |
    +-- [count < nr_huge_pages] 减少大页
            +-- free_pool_huge_folio(h, nodes_allowed, ...)
                    +-- 从 hugepage_freelists[nid] 取页
                    +-- update_and_free_hugetlb_folio()
                            +-- 归还给 buddy 系统
```

减少大页池大小时，只能释放当前空闲的大页（`free_huge_pages` 中的页），不能强制回收已被映射的大页。

#### NUMA 感知的 per-node 大页池

`hstate` 的 `hugepage_freelists[MAX_NUMNODES]` 数组（`include/linux/hugetlb.h:681`）为每个 NUMA 节点维护独立的空闲链表：

```
hstate (2MB hugepages)
+------------------------------------------+
| max_huge_pages          = 1024           |
| nr_huge_pages           = 1024           |
| free_huge_pages         =  800           |
| resv_huge_pages         =  100           |
| surplus_huge_pages      =    0           |
| nr_overcommit_huge_pages=  256           |
+------------------------------------------+
| hugepage_freelists[0]                    |  <-- NUMA node 0
|   folio0 <-> folio1 <-> folio2 <-> ...  |
| hugepage_freelists[1]                    |  <-- NUMA node 1
|   folio_a <-> folio_b <-> ...           |
+------------------------------------------+
| nr_huge_pages_node[0]   = 600           |
| nr_huge_pages_node[1]   = 424           |
| free_huge_pages_node[0] = 500           |
| free_huge_pages_node[1] = 300           |
| surplus_huge_pages_node[0] = 0          |
| surplus_huge_pages_node[1] = 0          |
+------------------------------------------+
```

`/proc/sys/vm/nr_hugepages_mempolicy` 允许按照当前进程的 NUMA 内存策略分配大页，用于精确控制 NUMA 节点上的大页数量。

全局自旋锁 `hugetlb_lock` 保护所有 `hstate` 的链表和计数字段：

```c
// mm/hugetlb.c:107（通过 grep 确认位置）
// include/linux/hugetlb.h:112
extern spinlock_t hugetlb_lock;
```

#### 1GB 大页（Gigantic Page）的特殊处理

1GB 大页（order=18，超出 `MAX_PAGE_ORDER`，通常为 order=10）无法通过普通 buddy 系统分配，需要 CMA（连续内存分配器）或 `alloc_contig_pages()` 分配连续物理内存：

```c
// mm/hugetlb.c:1412-1435
#if defined(CONFIG_ARCH_HAS_GIGANTIC_PAGE) && defined(CONFIG_CONTIG_ALLOC)
static struct folio *alloc_gigantic_frozen_folio(int order, gfp_t gfp_mask,
        int nid, nodemask_t *nodemask)
{
    struct folio *folio;

    /* 优先尝试 CMA 分配（预留的连续内存区域） */
    folio = hugetlb_cma_alloc_frozen_folio(order, gfp_mask, nid, nodemask);
    if (folio)
        return folio;

    if (hugetlb_cma_exclusive_alloc())
        return NULL;

    /* 回退：通过 alloc_contig_pages() 在整个内存中寻找连续范围 */
    folio = (struct folio *)alloc_contig_frozen_pages(1 << order, gfp_mask,
                                                       nid, nodemask);
    return folio;
}
#else
static struct folio *alloc_gigantic_frozen_folio(...) { return NULL; }
#endif
```

1GB 大页的关键约束（`mm/hugetlb.c:1454`）：

- **不参与 surplus 机制**：`hstate_is_gigantic_no_runtime(h)` 为真时，`remove_hugetlb_folio()` 直接返回，不修改 free/surplus 计数。
- **仅启动时分配**（默认）：运行时分配 gigantic 大页需要大量连续物理内存，高度依赖内存碎片程度。
- **`movable_gigantic_pages` 开关**（`include/linux/hugetlb.h:172`）：控制 gigantic 大页是否可以被迁移，默认关闭。
- **引导时分配**：内核通过 `alloc_bootmem_huge_page()` 在内存管理初始化之前从 memblock 分配 gigantic 大页，记录在 `huge_boot_pages[nid]` 链表（`mm/hugetlb.c:60`）中。

```
Gigantic Page 分配路径：

  启动时：
  alloc_bootmem_huge_page(h, nid)
      +--> __alloc_bootmem_huge_page(h, nid)
               +--> memblock_alloc_try_nid(size, align, ...)
               +--> 加入 huge_boot_pages[nid] 链表

  运行时（alloc_fresh_huge_folio）：
  mm/hugetlb.c:1899
      if (order_is_gigantic(order))
          folio = alloc_gigantic_frozen_folio(...)
      else
          folio = alloc_buddy_hugetlb_folio(...)
```

---

### 1.3 大页分配流程

#### `alloc_hugetlb_folio()` — 主分配入口

`alloc_hugetlb_folio()`（`include/linux/hugetlb.h:707`）是缺页处理时大页分配的核心入口：

```c
// include/linux/hugetlb.h:707-708
struct folio *alloc_hugetlb_folio(struct vm_area_struct *vma,
                                  unsigned long addr, bool cow_from_owner);
```

完整分配流程：

```
alloc_hugetlb_folio(vma, addr, cow_from_owner)
    |
    +-- vma_needs_reservation(h, vma, addr)
    |       检查 resv_map 是否已有预留
    |       返回 MAP_CHG_REUSE  (已有预留，不额外消耗全局池)
    |    或 MAP_CHG_NEEDED (无预留，需向全局池申请 1 页)
    |
    +-- hugepage_subpool_get_pages(spool, gbl_chg)
    |       检查子池配额 (max_hpages)
    |       优先消耗子池 rsv_hpages
    |
    +-- hugetlb_cgroup_charge_cgroup_rsvd() 或 charge_cgroup()
    |       cgroup 大页配额计费
    |
    +-- spin_lock(&hugetlb_lock)
    |
    +-- dequeue_hugetlb_folio_vma(h, vma, addr, gbl_chg)
    |       |
    |       +-- [gbl_chg && !available_huge_pages(h)] 无可用页 --> 失败
    |       |
    |       +-- huge_node(vma, addr, gfp_mask, &mpol, &nodemask)
    |       |       根据进程 mempolicy 确定优先 NUMA 节点
    |       |
    |       +-- [mpol_is_preferred_many] 先尝试优先节点
    |       |       dequeue_hugetlb_folio_nodemask(h, gfp, nid, nodemask)
    |       |
    |       +-- [失败或无偏好策略] 全节点重试
    |               dequeue_hugetlb_folio_nodemask(h, gfp, nid, NULL)
    |
    +-- [空闲链表为空] alloc_buddy_hugetlb_folio_with_mpol()
    |       从 buddy 系统分配 surplus 大页
    |       (仅当 nr_huge_pages < max_huge_pages + nr_overcommit_huge_pages)
    |
    +-- spin_unlock(&hugetlb_lock)
    |
    +-- vma_commit_reservation() 或 vma_end_reservation()
            更新 resv_map 的预留状态
```

#### `dequeue_hugetlb_folio_node_exact()` — 链表出队核心

```c
// mm/hugetlb.c:1300 附近（函数通过 grep 确认存在于此范围）
static struct folio *dequeue_hugetlb_folio_node_exact(struct hstate *h, int nid)
{
    struct folio *folio;
    bool pin = !!(current->flags & PF_MEMALLOC_PIN);

    lockdep_assert_held(&hugetlb_lock);
    list_for_each_entry(folio, &h->hugepage_freelists[nid], lru) {
        if (pin && !folio_is_longterm_pinnable(folio))
            continue;
        if (folio_test_hwpoison(folio))        /* 跳过硬件毒化页 */
            continue;
        if (is_migrate_isolate_page(&folio->page))
            continue;

        list_move(&folio->lru, &h->hugepage_activelist);
        folio_ref_unfreeze(folio, 1);          /* 激活引用计数 */
        folio_clear_hugetlb_freed(folio);      /* 清除 HPG_freed 标志 */
        h->free_huge_pages--;
        h->free_huge_pages_node[nid]--;
        return folio;
    }
    return NULL;
}
```

#### Surplus 大页机制

当空闲链表为空但允许超额时，内核从 buddy 系统临时借用大页（surplus）：

```
条件：nr_huge_pages + surplus_huge_pages < max_huge_pages + nr_overcommit_huge_pages
操作：alloc_buddy_hugetlb_folio_with_mpol()
      --> folio 带 HPG_temporary 标志
      --> surplus_huge_pages++
      --> surplus_huge_pages_node[nid]++

释放时：
  free_huge_folio()
      --> [surplus > 0] 不入 freelists，直接归还 buddy
          surplus_huge_pages--
```

---

### 1.4 hugetlbfs 文件系统

#### 挂载参数与上下文

hugetlbfs 通过标准 VFS 挂载，参数定义在 `fs/hugetlbfs/inode.c:52-64`：

```c
// fs/hugetlbfs/inode.c:52-64
struct hugetlbfs_fs_context {
    struct hstate        *hstate;       /* 关联的大页池（决定大页尺寸） */
    unsigned long long    max_size_opt; /* 最大大小（字节） */
    unsigned long long    min_size_opt; /* 最小大小（字节） */
    long                  max_hpages;   /* 最大大页数 */
    long                  nr_inodes;    /* 最大 inode 数 */
    long                  min_hpages;   /* 最小大页数 */
    enum hugetlbfs_size_type max_val_type;
    enum hugetlbfs_size_type min_val_type;
    kuid_t uid;
    kgid_t gid;
    umode_t mode;
};
```

挂载选项（`fs/hugetlbfs/inode.c:78-87`）：

```c
// fs/hugetlbfs/inode.c:78-87
static const struct fs_parameter_spec hugetlb_fs_parameters[] = {
    fsparam_gid   ("gid",       Opt_gid),
    fsparam_string("min_size",  Opt_min_size),
    fsparam_u32oct("mode",      Opt_mode),
    fsparam_string("nr_inodes", Opt_nr_inodes),
    fsparam_string("pagesize",  Opt_pagesize),  /* 指定大页尺寸，如 pagesize=1G */
    fsparam_string("size",      Opt_size),
    fsparam_uid   ("uid",       Opt_uid),
    {}
};
```

#### `hugetlbfs_inode_info` — inode 专用信息

```c
// fs/hugetlbfs/inode.c:45-63 关联，inode_info 在 include/linux/hugetlb.h 附近
// 文件系统相关的操作表（fs/hugetlbfs/inode.c:45-48）
static const struct address_space_operations hugetlbfs_aops;
static const struct file_operations hugetlbfs_file_operations;
static const struct inode_operations hugetlbfs_dir_inode_operations;
static const struct inode_operations hugetlbfs_inode_operations;
```

hugetlbfs 的 inode 通过 `HUGETLBFS_I(inode)` 宏获取专用信息，其中包含 `seals` 字段（用于 `memfd` 密封机制）。

#### `mmap()` 映射到大页

`hugetlbfs_file_mmap_prepare()`（`fs/hugetlbfs/inode.c:99` 附近）是大页 mmap 的核心入口：

```
hugetlbfs_file_mmap_prepare(desc)
    |
    +-- hstate_file(file) 从文件获取 hstate（大页尺寸）
    |
    +-- 对齐检查：pgoff 必须对齐到大页边界
    |   if (desc->pgoff & (~huge_page_mask(h) >> PAGE_SHIFT))
    |       return -EINVAL;
    |
    +-- 设置 VMA 标志：VM_HUGETLB | VM_DONTEXPAND
    |   desc->vm_ops = &hugetlb_vm_ops;
    |
    +-- [非 SHM_HUGETLB 私有映射] 预留大页
    |   hugetlb_reserve_pages(inode, from, to, desc, vma_flags)
    |       |
    |       +-- resv_map_alloc() 分配 resv_map
    |       +-- hugepage_subpool_get_pages() 消耗子池配额
    |       +-- region_add(resv_map, from, to) 登记预留区间
    |
    +-- desc->action.success_hook = hugetlb_file_mmap_prepare_success
    |   (成功后分配 hugetlb_vma_lock)
    +-- desc->action.hide_from_rmap_until_complete = true
```

关键设计：`hugetlb_reserve_pages()` 在 mmap 时就检查并预留大页配额，后续缺页时一定能分配到大页，避免 OOM 导致 SIGBUS。

#### `fallocate()` 预分配

`hugetlbfs_fallocate()`（`fs/hugetlbfs/inode.c` 中实现）支持在不建立映射的情况下预分配大页：

```
hugetlbfs_fallocate(file, mode, offset, len)
    |
    +-- [FALLOC_FL_PUNCH_HOLE] 释放指定范围的大页
    |
    +-- [默认] 为 [start, end) 范围分配大页并加入 pagecache
            +-- alloc_hugetlb_folio_nodemask(h, nid, nmask, htlb_alloc_mask(h), false)
            +-- hugetlb_add_to_page_cache(folio, mapping, idx)
```

---

### 1.5 缺页处理

#### `hugetlb_fault()` — 大页缺页主函数

```c
// include/linux/hugetlb.h:140-141
vm_fault_t hugetlb_fault(struct mm_struct *mm, struct vm_area_struct *vma,
                          unsigned long address, unsigned int flags);
```

`hugetlb_fault()` 在 `mm/hugetlb.c:5972` 附近实现，是大页缺页的顶层分发函数：

```
do_page_fault()
    └── handle_mm_fault()
        └── (is_vm_hugetlb_page) hugetlb_fault(mm, vma, address, flags)
                |
                +-- 对齐：vmf.address = address & huge_page_mask(h)
                |
                +-- 获取哈希互斥锁（防止并发缺页同一地址）
                |   hash = hugetlb_fault_mutex_hash(mapping, vmf.pgoff)
                |   mutex_lock(&hugetlb_fault_mutex_table[hash])
                |
                +-- 获取 VMA 读锁（防止 huge_pmd_unshare 并发）
                |   hugetlb_vma_lock_read(vma)
                |
                +-- huge_pte_alloc(mm, vma, address, huge_page_size(h))
                |   （分配/找到 PTE 条目，可能涉及 PMD 共享 pmd_sharing）
                |
                +-- huge_ptep_get() 读取当前 PTE 值
                |
                +-- [pte_none] hugetlb_no_page()    --> 页面不存在，分配新页
                +-- [pte_migration] 处理迁移条目
                +-- [pte_hwpoison] 处理硬件内存错误
                +-- [FAULT_FLAG_WRITE && pte_write=0] hugetlb_wp() --> COW
                |
                +-- 释放 VMA 读锁
                +-- 释放哈希互斥锁
```

`hugetlb_fault_mutex_table` 是一个哈希互斥锁数组（`mm/hugetlb.c:161`），防止两个 CPU 同时为同一大页地址触发缺页，产生重复分配。

#### `hugetlb_no_page()` — 页面不存在时的处理

`hugetlb_no_page()`（`mm/hugetlb.c:5722`）处理大页 PTE 为空的情况：

```c
// mm/hugetlb.c:5722-5724
static vm_fault_t hugetlb_no_page(struct address_space *mapping,
                                   struct vm_fault *vmf)
{
    // 检查 HPAGE_RESV_UNMAPPED：COW 失败后的特殊状态
    if (is_vma_resv_set(vma, HPAGE_RESV_UNMAPPED)) {
        pr_warn_ratelimited("PID %d killed due to inadequate hugepage pool\n", ...);
        goto out;  /* 返回 VM_FAULT_SIGBUS */
    }

    // 在 pagecache 中查找已有页面
    folio = filemap_lock_hugetlb_folio(h, mapping, vmf->pgoff);
    if (IS_ERR(folio)) {
        /* pagecache 中无此页 */

        // 检查 userfaultfd 缺页通知
        if (userfaultfd_missing(vma))
            return hugetlb_handle_userfault(vmf, mapping, VM_UFFD_MISSING);

        // 匿名映射：确保 anon_vma 已初始化
        if (!(vma->vm_flags & VM_MAYSHARE))
            __vmf_anon_prepare(vmf);

        // 分配新大页
        folio = alloc_hugetlb_folio(vma, vmf->address, false);
        if (IS_ERR(folio))
            return vmf_error(PTR_ERR(folio));  /* SIGBUS */

        // 将新大页加入 pagecache
        hugetlb_add_to_page_cache(folio, mapping, vmf->pgoff);
        new_folio = true;
    }

    // 建立 PTE 映射
    new_pte = make_huge_pte(vma, &folio->page, ...);
    set_huge_pte_at(mm, vmf->address, vmf->pte, new_pte, ...);

    /* 更新 rmap，TLB 刷新 */
    hugetlb_add_to_page_cache_rmap(folio, mapping, vmf->pgoff, vma, vmf->address);
}
```

#### COW（写时拷贝）大页

HugeTLB 的 COW 通过写保护触发，处理函数为 `hugetlb_wp()`（`mm/hugetlb.c` 中调用）。其完整流程：

```
写操作 --> pte_write=0 --> hugetlb_fault() 检测到 FAULT_FLAG_WRITE
    |
    +-- hugetlb_wp()
            |
            +-- [私有映射 + 单一映射者] 直接升级 PTE 为可写
            |   （仅修改 PTE，无需拷贝数据）
            |
            +-- [私有映射 + 多个映射者] 真正 COW
            |       +-- alloc_hugetlb_folio(vma, address, cow_from_owner=true)
            |       +-- copy_user_huge_page()  拷贝 2MB 数据
            |       +-- 更新 PTE 指向新物理页
            |       +-- 旧页引用计数减少（若降为 0 则归还池）
            |
            +-- [共享映射] 直接升级为可写（共享映射本身支持写入）
```

COW 大页后，若父进程已 `unmap` 了原始大页（HPAGE_RESV_UNMAPPED），子进程缺页时会触发 SIGBUS（`mm/hugetlb.c:5742`）。

#### Gigantic Page 的特殊缺页处理

1GB gigantic 大页的缺页处理与 2MB 大页基本相同，但有以下区别：

1. **PTE 层级更高**：x86_64 上使用 PUD（Page Upper Directory）级别的大页映射，而非 PMD。
2. **`huge_pte_alloc()` 走不同路径**：gigantic 大页在 `huge_pte_alloc()` 中通过 PUD 层级分配页表。
3. **不支持 PMD 共享**：gigantic 大页映射不参与 `huge_pmd_share()` 机制。

---

### 1.6 HugeTLB 与 NUMA 的交互

#### hugetlb_mempolicy

大页分配遵循进程的 NUMA 内存策略（`struct mempolicy`）。`huge_node()` 函数（`mm/hugetlb.c` 中调用）根据 mempolicy 类型确定优先节点：

```
内存策略类型对大页分配的影响：

MPOL_DEFAULT       --> 使用进程当前运行的 CPU 所在节点
MPOL_BIND          --> 仅在指定节点集合中分配
MPOL_INTERLEAVE    --> 在节点集合中轮询分配（next_nid_to_alloc++）
MPOL_PREFERRED     --> 优先在指定节点分配，失败则回退
MPOL_PREFERRED_MANY --> 在首选节点集中分配，失败则在剩余节点重试
```

#### `mbind()` 策略对大页的影响

对已映射的大页区域调用 `mbind()` 不会立即迁移已分配的大页（不同于普通页面）。大页的 NUMA 迁移需要：

1. `folio_isolate_hugetlb()` 隔离大页（`include/linux/hugetlb.h:154`）
2. 通过 `move_hugetlb_state()` 将大页状态转移到新节点（`include/linux/hugetlb.h:159`）
3. 更新 per-node 的 `nr_huge_pages_node[]` 和 `free_huge_pages_node[]` 计数

```c
// include/linux/hugetlb.h:154-159
bool folio_isolate_hugetlb(struct folio *folio, struct list_head *list);
int get_hwpoison_hugetlb_folio(struct folio *folio, bool *hugetlb, bool unpoison);
int get_huge_page_for_hwpoison(unsigned long pfn, int flags, bool *migratable_cleared);
void folio_putback_hugetlb(struct folio *folio);
void move_hugetlb_state(struct folio *old_folio, struct folio *new_folio, int reason);
```

#### per-node 大页池独立配置

```bash
# 在 node 0 上配置 2MB 大页
echo 512 > /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages

# 查看 node 1 上的 1GB 大页空闲数
cat /sys/devices/system/node/node1/hugepages/hugepages-1048576kB/free_hugepages
```

每个 node 的 sysfs 接口对应 `hstate` 的 `nr_huge_pages_node[nid]` 和 `free_huge_pages_node[nid]` 字段。

---

### 1.7 VMA 锁与并发控制

HugeTLB 并发控制的核心挑战是 PMD 共享（pmd sharing）：多个进程的 VMA 可能共享同一个 PMD 页表页，节省内存。这在 `huge_pmd_share()`（`include/linux/hugetlb.h:164`）中实现：

```c
// include/linux/hugetlb.h:164-165
pte_t *huge_pmd_share(struct mm_struct *mm, struct vm_area_struct *vma,
                       unsigned long addr, pud_t *pud);
```

PMD 共享带来的并发问题（`include/linux/hugetlb.h:202-237` 注释详述）：

```
共享映射的锁策略：

选项 (2.1): 持有 hugetlb_vma_lock 读锁或写锁
    -> 确保 pmd_unshare 不会在此期间发生
    -> PTE 读取结果稳定可靠

选项 (2.2): 持有 i_mmap_rwsem 读锁或写锁
    -> 不阻止 pmd_unshare，但确保后续的 unmap 操作等待
    -> 可能读到已被 unshare 的 PTE

                      共享映射                   私有映射
  并发保护:    hugetlb_vma_lock.rw_sema    resv_map.rw_sema
  保护对象:    PMD 共享/取消共享操作        预留映射的一致性
  锁类型:      读写信号量（可并发读）         读写信号量
```

`hugetlb_zap_begin()` / `hugetlb_zap_end()`（`include/linux/hugetlb.h:252-264`）在 `zap_page_range()` 时调整 VMA 范围并保持锁正确：

```c
// include/linux/hugetlb.h:252-264
static inline void hugetlb_zap_begin(struct vm_area_struct *vma,
                                     unsigned long *start, unsigned long *end)
{
    if (is_vm_hugetlb_page(vma))
        __hugetlb_zap_begin(vma, start, end);
}
static inline void hugetlb_zap_end(struct vm_area_struct *vma,
                                   struct zap_details *details)
{
    if (is_vm_hugetlb_page(vma))
        __hugetlb_zap_end(vma, details);
}
```

---

### 1.8 大页释放与 surplus 管理

`free_huge_folio()`（`include/linux/hugetlb.h:22`）是大页释放的统一入口：

```
free_huge_folio(folio)
    |
    +-- [HPG_temporary 标志] 临时大页，直接归还 buddy 系统
    |
    +-- spin_lock(&hugetlb_lock)
    |
    +-- [surplus_huge_pages > 0] 超额大页，归还 buddy
    |       update_and_free_hugetlb_folio(h, folio, true)
    |       surplus_huge_pages--
    |       surplus_huge_pages_node[nid]--
    |
    +-- [surplus == 0] 正常大页，归还空闲链表
    |       list_add(&folio->lru, &h->hugepage_freelists[nid])
    |       free_huge_pages++
    |       free_huge_pages_node[nid]++
    |       folio_set_hugetlb_freed(folio)  /* 设置 HPG_freed */
    |
    +-- spin_unlock(&hugetlb_lock)
    |
    +-- [resv_map 有预留待恢复] restore_reserve_on_error()
```

---

## 第二部分：透明大页（THP）

THP 由 Andrea Arcangeli 于 2.6.38 引入，是一种完全对应用透明的大页机制。内核在缺页时尝试分配 PMD 级别的大页（2MB），并通过 `khugepaged` 守护线程异步折叠现有的小页。

### 2.1 THP 策略与配置

#### `transparent_hugepage_flags` 全局标志

THP 通过位字段控制全局行为，定义在 `mm/huge_memory.c:59-68`：

```c
// mm/huge_memory.c:59-68
unsigned long transparent_hugepage_flags __read_mostly =
#ifdef CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS
    (1<<TRANSPARENT_HUGEPAGE_FLAG)|
#endif
#ifdef CONFIG_TRANSPARENT_HUGEPAGE_MADVISE
    (1<<TRANSPARENT_HUGEPAGE_REQ_MADV_FLAG)|
#endif
    (1<<TRANSPARENT_HUGEPAGE_DEFRAG_REQ_MADV_FLAG)|
    (1<<TRANSPARENT_HUGEPAGE_DEFRAG_KHUGEPAGED_FLAG)|
    (1<<TRANSPARENT_HUGEPAGE_USE_ZERO_PAGE_FLAG);
```

编译时通过 `CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS` 或 `CONFIG_TRANSPARENT_HUGEPAGE_MADVISE` 选择默认策略。

#### THP 策略枚举

```
/sys/kernel/mm/transparent_hugepage/enabled 写入值：

  "always"   --> 设置 TRANSPARENT_HUGEPAGE_FLAG
                 所有符合条件的匿名映射都尝试使用 THP
                 优点：TLB 效率最高  缺点：内存碎片，分配延迟增加

  "madvise"  --> 设置 TRANSPARENT_HUGEPAGE_REQ_MADV_FLAG
                 仅 MADV_HUGEPAGE 标记的 VMA 使用 THP
                 推荐：平衡性能与内存占用

  "never"    --> 两个标志都清除
                 完全禁用 THP（不影响已存在的大页映射）

  "defer"    --> 缺页时不同步压缩，交给 khugepaged 异步处理
  "defer+madvise" --> madvise 区域同步压缩，其他区域 defer
```

切换策略时，`enabled_store()` 还会调用 `start_stop_khugepaged()` 动态启停 khugepaged 线程。

#### `MADV_HUGEPAGE` / `MADV_NOHUGEPAGE` — VMA 级策略

应用程序通过 `madvise()` 系统调用为特定内存区域设置 THP 提示：

```c
// mm/khugepaged.c:343（通过 grep 确认函数位置）
int hugepage_madvise(struct vm_area_struct *vma,
                     vm_flags_t *vm_flags, int advice)
{
    switch (advice) {
    case MADV_HUGEPAGE:
        *vm_flags &= ~VM_NOHUGEPAGE;
        *vm_flags |= VM_HUGEPAGE;
        khugepaged_enter_vma(vma, *vm_flags);   /* 立即注册到扫描队列 */
        break;
    case MADV_NOHUGEPAGE:
        *vm_flags &= ~VM_HUGEPAGE;
        *vm_flags |= VM_NOHUGEPAGE;
        /* VM_NOHUGEPAGE 阻止 khugepaged 扫描该 VMA */
        break;
    }
    return 0;
}
```

`MADV_COLLAPSE`（Linux 6.1+）允许用户空间主动触发同步折叠，不通过 khugepaged。

#### 细粒度 Order 控制（Linux 6.x）

内核引入了 per-order 的 THP 控制，允许分别控制 order-2 到 order-9（PMD）等各级大页：

```c
// include/linux/huge_mm.h（通过代码确认）
// mm/huge_memory.c:80-83
unsigned long huge_anon_orders_always  __read_mostly;  /* 无条件使用的 order 掩码 */
unsigned long huge_anon_orders_madvise __read_mostly;  /* MADV_HUGEPAGE 时的 order 掩码 */
unsigned long huge_anon_orders_inherit __read_mostly;  /* 继承全局策略的 order 掩码 */
static bool anon_orders_configured __initdata;
```

匿名 THP 支持 order 2 到 `PMD_ORDER`（9），排除 order 0 和 1；文件 THP 支持更宽泛的范围。

#### 文件页 THP 的约束

`file_thp_enabled()`（`mm/huge_memory.c:85-101`）检查文件 VMA 是否可使用 THP：

```c
// mm/huge_memory.c:85-101
static inline bool file_thp_enabled(struct vm_area_struct *vma)
{
    struct inode *inode;

    if (!IS_ENABLED(CONFIG_READ_ONLY_THP_FOR_FS))
        return false;

    if (!vma->vm_file)
        return false;

    inode = file_inode(vma->vm_file);

    if (IS_ANON_FILE(inode))
        return false;

    /* 文件必须以只读方式打开，且必须是普通文件 */
    return !inode_is_open_for_write(inode) && S_ISREG(inode->i_mode);
}
```

只读约束的原因：若文件被写入，pagecache 中的 THP 可能需要被部分修改，必须先拆分，否则会导致数据不一致。

---

### 2.2 `__thp_vma_allowable_orders()` — THP 适用性检查

`__thp_vma_allowable_orders()`（`mm/huge_memory.c:103-199`）是 THP 分配前的关键过滤器：

```c
// mm/huge_memory.c:103-106
unsigned long __thp_vma_allowable_orders(struct vm_area_struct *vma,
                                          vm_flags_t vm_flags,
                                          enum tva_type type,
                                          unsigned long orders)
```

完整检查流程：

```
__thp_vma_allowable_orders(vma, vm_flags, type, orders)
    |
    +-- 确定 supported_orders（根据 VMA 类型）
    |       匿名映射: THP_ORDERS_ALL_ANON
    |       特殊映射（DAX/PFNMAP）: THP_ORDERS_ALL_SPECIAL
    |       普通文件映射: THP_ORDERS_ALL_FILE_DEFAULT
    |       orders &= supported_orders
    |
    +-- [!vma->vm_mm] --> return 0  (vDSO 映射，无 mm)
    |
    +-- [thp_disabled_by_hw() || vma_thp_disabled()] --> return 0
    |
    +-- [vma_is_dax(vma)] --> in_pf ? orders : 0
    |       khugepaged 不折叠 DAX vma，但缺页路径可以
    |
    +-- [!in_pf && !smaps && (vm_flags & VM_NO_KHUGEPAGED)] --> return 0
    |       hugetlb VMA 和特殊 VMA 不被 khugepaged 处理
    |
    +-- [!in_pf] 对齐和大小检查（缺页路径跳过）
    |       遍历所有请求的 order，过滤掉不符合对齐/大小的
    |
    +-- [shmem_file(vma->vm_file)] --> shmem_allowable_huge_orders()
    |       通过 shmem 挂载选项（huge=always/madvise/within_size/advise）决定
    |
    +-- [非匿名映射] 检查 hugepage_global_enabled() 和 VM_HUGEPAGE
    |
    +-- [匿名映射] 检查 anon_vma 是否已初始化
    |
    +-- [vma_is_temporary_stack(vma)] --> return 0  栈不使用 THP
```

`type` 参数（`enum tva_type`）区分调用场景，影响某些检查的跳过与执行：

| type | 场景 | 说明 |
|------|------|------|
| `TVA_SMAPS` | `/proc/smaps` 读取 | 报告 THPeligible 标志 |
| `TVA_PAGEFAULT` | 缺页中断路径 | 跳过对齐检查（fault handler 自己检查） |
| `TVA_KHUGEPAGED` | khugepaged 折叠 | 完整检查 |
| `TVA_FORCED_COLLAPSE` | `MADV_COLLAPSE` 强制折叠 | 放宽部分策略限制 |

---

### 2.3 缺页时的 THP 分配

#### THP 零页优化

THP 使用一个全局共享的大零页（2MB 全零），所有只读匿名 THP 缺页都映射到同一物理大页：

```c
// mm/huge_memory.c:77-79
static atomic_t huge_zero_refcount;
struct folio *huge_zero_folio __read_mostly;
unsigned long huge_zero_pfn __read_mostly = ~0UL;
```

零页通过 shrinker 机制在内存压力下释放（`shrink_huge_zero_folio_scan()`，`mm/huge_memory.c:286` 附近）。当零页被 shrinker 释放后，下一次只读 THP 缺页会重新分配它。

#### `do_huge_pmd_anonymous_page()` — THP 匿名缺页

```c
// mm/huge_memory.c:1461 附近
vm_fault_t do_huge_pmd_anonymous_page(struct vm_fault *vmf)
{
    struct vm_area_struct *vma = vmf->vma;
    unsigned long haddr = vmf->address & HPAGE_PMD_MASK;

    /* 检查地址对齐和 VMA 大小 */
    if (!thp_vma_suitable_order(vma, haddr, PMD_ORDER))
        return VM_FAULT_FALLBACK;   /* 回退到 4KB 路径 */

    ret = vmf_anon_prepare(vmf);    /* 确保 anon_vma 已初始化 */

    /* 注册到 khugepaged 扫描队列 */
    khugepaged_enter_vma(vma, vma->vm_flags);

    /* 只读缺页且允许零页：映射共享大零页 */
    if (!(vmf->flags & FAULT_FLAG_WRITE) &&
            !mm_forbids_zeropage(vma->vm_mm) &&
            transparent_hugepage_use_zero_page()) {
        zero_folio = mm_get_huge_zero_folio(vma->vm_mm);
        set_huge_zero_folio(pgtable, vma->vm_mm, vma, haddr, vmf->pmd, zero_folio);
        return 0;
    }

    return __do_huge_pmd_anonymous_page(vmf);
}
```

#### `__do_huge_pmd_anonymous_page()` — 实际分配路径

```c
// mm/huge_memory.c:1323 附近
static vm_fault_t __do_huge_pmd_anonymous_page(struct vm_fault *vmf)
{
    unsigned long haddr = vmf->address & HPAGE_PMD_MASK;

    /* 分配 PMD 级别的匿名 folio */
    folio = vma_alloc_anon_folio_pmd(vma, vmf->address);
    if (unlikely(!folio))
        return VM_FAULT_FALLBACK;   /* 分配失败，回退到 4KB 页 */

    /* 分配 PTE 页表页（存入 PMD，THP 必须）*/
    pgtable = pte_alloc_one(vma->vm_mm);

    vmf->ptl = pmd_lock(vma->vm_mm, vmf->pmd);   /* 锁定 PMD */

    if (unlikely(!pmd_none(*vmf->pmd)))
        goto unlock_release;    /* PMD 竞争失败，放弃本次分配 */

    if (userfaultfd_missing(vma)) {
        ret = handle_userfault(vmf, VM_UFFD_MISSING);
        return ret;
    }

    /* 将 PTE 页表页存入 PMD（用于未来可能的拆分）*/
    pgtable_trans_huge_deposit(vma->vm_mm, vmf->pmd, pgtable);
    /* 在 PMD 中建立大页映射 */
    map_anon_folio_pmd_pf(folio, vmf->pmd, vma, haddr);
    mm_inc_nr_ptes(vma->vm_mm);
    spin_unlock(vmf->ptl);
    return 0;
}
```

`pgtable_trans_huge_deposit()` 将一个普通 PTE 页表页"存入" PMD，这是 THP 的重要设计：拆分时可以直接取出（`pgtable_trans_huge_withdraw()`），避免再次分配。

缺页完整流程图：

```
handle_mm_fault()
    └── __handle_mm_fault()
        └── create_huge_pmd() / do_huge_pmd_anonymous_page()
                |
                +-- [只读 + 允许零页]
                |       mm_get_huge_zero_folio()  取全局大零页
                |       set_huge_zero_folio()     PMD 映射到零页
                |       [写操作触发] --> 大零页的 COW
                |
                +-- [读写缺页] __do_huge_pmd_anonymous_page()
                        |
                        +-- vma_alloc_anon_folio_pmd()
                        |       alloc_pages(GFP_TRANSHUGE, PMD_ORDER)
                        |       [内存不足] --> VM_FAULT_FALLBACK --> 4KB 路径
                        |
                        +-- pmd_lock()
                        +-- pgtable_trans_huge_deposit()  存入 PTE 页表页
                        +-- map_anon_folio_pmd_pf()       建立 PMD 大页映射
                        +-- spin_unlock()
```

#### GFP 标志与碎片整理策略

`vma_thp_gfp_mask()`（`mm/huge_memory.c:1422` 附近）根据 defrag 策略选择不同的内存分配标志：

```
defrag 策略 --> GFP 标志选择：

  always（同步压缩）:
      GFP_TRANSHUGE | (madvised ? 0 : __GFP_NORETRY)
      --> 等待内存压缩，可能阻塞较长时间

  defer（唤醒 kswapd）:
      GFP_TRANSHUGE_LIGHT | __GFP_KSWAPD_RECLAIM
      --> 立即失败，异步唤醒 kswapd 回收，下次缺页时再试

  defer+madvise（混合）:
      madvised 区域: GFP_TRANSHUGE_LIGHT | __GFP_DIRECT_RECLAIM
      其他区域: GFP_TRANSHUGE_LIGHT | __GFP_KSWAPD_RECLAIM

  madvise（仅 madvise 区域同步压缩）:
      madvised: GFP_TRANSHUGE_LIGHT | __GFP_DIRECT_RECLAIM
      其他: GFP_TRANSHUGE_LIGHT

  never（不压缩）:
      GFP_TRANSHUGE_LIGHT
```

`GFP_TRANSHUGE_LIGHT` = `GFP_HIGHUSER_MOVABLE | __GFP_COMP | __GFP_NOMEMALLOC | __GFP_NOWARN & ~__GFP_RECLAIM`，表示轻量级分配，失败时不等待。

---

### 2.4 khugepaged 守护线程

khugepaged 是 THP 的异步折叠引擎，作为一个内核线程持续扫描系统中的 mm，寻找可以折叠为大页的连续小页区域。

#### 核心数据结构

```c
// mm/khugepaged.c:31-63（scan_result 枚举）
enum scan_result {
    SCAN_FAIL,
    SCAN_SUCCEED,
    SCAN_NO_PTE_TABLE,
    SCAN_PMD_MAPPED,
    SCAN_EXCEED_NONE_PTE,       /* 空洞 PTE 过多 */
    SCAN_EXCEED_SWAP_PTE,       /* swap PTE 过多 */
    SCAN_EXCEED_SHARED_PTE,     /* 共享页过多 */
    SCAN_PTE_NON_PRESENT,
    SCAN_PTE_UFFD_WP,           /* userfaultfd 写保护 PTE */
    SCAN_PTE_MAPPED_HUGEPAGE,
    SCAN_LACK_REFERENCED_PAGE,  /* 无足够访问过的页（冷数据） */
    SCAN_PAGE_NULL,
    SCAN_SCAN_ABORT,
    SCAN_PAGE_COUNT,            /* 引用计数异常（GUP 持有？） */
    SCAN_PAGE_LRU,
    SCAN_PAGE_LOCK,             /* 页面被锁定 */
    SCAN_PAGE_ANON,
    SCAN_PAGE_COMPOUND,
    SCAN_ANY_PROCESS,
    SCAN_VMA_NULL,
    SCAN_VMA_CHECK,
    SCAN_ADDRESS_RANGE,
    SCAN_DEL_PAGE_LRU,
    SCAN_ALLOC_HUGE_PAGE_FAIL,  /* 大页分配失败 */
    SCAN_CGROUP_CHARGE_FAIL,    /* cgroup 计费失败 */
    SCAN_TRUNCATED,
    SCAN_PAGE_HAS_PRIVATE,
    SCAN_STORE_FAILED,
    SCAN_COPY_MC,               /* 复制时发生内存错误 */
    SCAN_PAGE_FILLED,
    SCAN_PAGE_DIRTY_OR_WRITEBACK,
};
```

扫描游标：

```c
// mm/khugepaged.c:115-123
struct khugepaged_scan {
    struct list_head mm_head;    /* 注册的 mm_struct 链表 */
    struct mm_slot *mm_slot;     /* 当前正在扫描的 mm */
    unsigned long address;       /* 当前扫描到的虚拟地址 */
};

static struct khugepaged_scan khugepaged_scan = {
    .mm_head = LIST_HEAD_INIT(khugepaged_scan.mm_head),
};
```

控制参数（`mm/khugepaged.c:72-90`）：

```c
// mm/khugepaged.c:72-90
static unsigned int khugepaged_pages_to_scan __read_mostly;    /* 默认 HPAGE_PMD_NR*8 */
static unsigned int khugepaged_pages_collapsed;                /* 已折叠页数（统计） */
static unsigned int khugepaged_full_scans;                     /* 完整扫描次数 */
static unsigned int khugepaged_scan_sleep_millisecs __read_mostly = 10000;  /* 扫描间隔 10 秒 */
static unsigned int khugepaged_alloc_sleep_millisecs __read_mostly = 60000; /* 分配失败后睡眠 1 分钟 */
unsigned int khugepaged_max_ptes_none __read_mostly;     /* 允许的最多空洞 PTE 数 */
static unsigned int khugepaged_max_ptes_swap __read_mostly;    /* 允许的最多 swap PTE 数 */
static unsigned int khugepaged_max_ptes_shared __read_mostly;  /* 允许的最多共享 PTE 数 */
```

#### `collapse_control` — 折叠控制块

```c
// mm/khugepaged.c:97-105
struct collapse_control {
    bool is_khugepaged;      /* true: 由 khugepaged 触发；false: 由 MADV_COLLAPSE 触发 */
    u32 node_load[MAX_NUMNODES];   /* 每个 NUMA 节点的扫描负载统计 */
    nodemask_t alloc_nmask;        /* 大页分配时的节点掩码 */
};
```

#### MM 注册与注销机制

当进程触发 THP 缺页或调用 `MADV_HUGEPAGE` 时，`mm_struct` 被注册到 khugepaged：

```c
// mm/khugepaged.c:425 附近
void __khugepaged_enter(struct mm_struct *mm)
{
    /* 防重复注册：通过 MMF_VM_HUGEPAGE 标志 */
    if (unlikely(mm_flags_test_and_set(MMF_VM_HUGEPAGE, mm)))
        return;

    slot = mm_slot_alloc(mm_slot_cache);
    spin_lock(&khugepaged_mm_lock);
    mm_slot_insert(mm_slots_hash, mm, slot);
    /* 插入到扫描光标之后（给 VMA 稳定时间，避免刚创建就被扫描）*/
    list_add_tail(&slot->mm_node, &khugepaged_scan.mm_head);
    spin_unlock(&khugepaged_mm_lock);

    mmgrab(mm);   /* 增加引用，防止 mm 在扫描时被销毁 */
    if (wakeup)
        wake_up_interruptible(&khugepaged_wait);
}
```

MM 的注销发生在 `mm_struct` 被销毁时，通过 `__khugepaged_exit()` 清理。

#### khugepaged 主循环

```c
// mm/khugepaged.c:2612 附近
static int khugepaged(void *none)
{
    set_freezable();
    set_user_nice(current, MAX_NICE);   /* 最低 CPU 优先级，不抢占用户进程 */

    while (!kthread_should_stop()) {
        khugepaged_do_scan(&khugepaged_collapse_control);
        khugepaged_wait_work();   /* 默认睡眠 10 秒（scan_sleep_millisecs）*/
    }
    return 0;
}
```

完整扫描流程：

```
khugepaged_do_scan(cc)
    |
    +-- lru_add_drain_all()  确保 LRU 缓存刷新
    |
    +-- [循环：progress < pages_to_scan]
            |
            +-- khugepaged_scan_mm_slot(pages, &progress, cc)
                    |
                    +-- 从 mm_head 链表取 mm_slot
                    +-- mmap_read_lock(mm)
                    +-- 遍历 VMA（从 khugepaged_scan.address 继续）
                    |
                    +-- [文件 VMA] khugepaged_scan_file(mm, file, pgoff, cc, *progress)
                    |       +-- 扫描 HPAGE_PMD_NR 个页偏移
                    |       +-- 满足条件 --> collapse_file(mm, file, pgoff, cc)
                    |
                    +-- [匿名 VMA] khugepaged_scan_pmd(mm, vma, address, &mmap_locked, cc)
                            +-- 遍历 512 个 PTE
                            +-- 计算 referenced, unmapped 数量
                            +-- 满足条件 --> collapse_huge_page(mm, address, ...)
```

#### `collapse_huge_page()` — 匿名页原子折叠

`collapse_huge_page()`（`mm/khugepaged.c:1078`）是折叠操作的核心，执行严格的锁升级序列：

```c
// mm/khugepaged.c:1078-1079
static enum scan_result collapse_huge_page(struct mm_struct *mm, unsigned long address,
        int referenced, int unmapped, struct collapse_control *cc)
```

折叠步骤（`mm/khugepaged.c:1078-1230`）：

```
collapse_huge_page(mm, address, referenced, unmapped, cc)
    |
    +-- [step 1] mmap_read_unlock(mm)     释放读锁（分配大页可能很慢）
    |
    +-- [step 2] alloc_charge_folio(&folio, mm, cc)
    |               分配 order-9 的 THP folio（GFP_TRANSHUGE 标志）
    |               若失败 --> SCAN_ALLOC_HUGE_PAGE_FAIL
    |
    +-- [step 3] mmap_read_lock(mm)       重新获取读锁
    |
    +-- [step 4] hugepage_vma_revalidate(mm, address, true, &vma, cc)
    |               验证 VMA 仍然存在且仍满足 THP 条件
    |               （mmap_lock 释放期间 VMA 可能已被 munmap）
    |
    +-- [step 5] find_pmd_or_thp_or_none(mm, address, &pmd)
    |               找到 PMD 条目
    |
    +-- [step 6] [unmapped > 0] __collapse_huge_page_swapin()
    |               将 swap 中的页换回内存（最多 max_ptes_swap 个）
    |
    +-- [step 7] mmap_read_unlock(mm)
    |
    +-- [step 8] mmap_write_lock(mm)      升级为写锁（独占访问）
    |
    +-- [step 9] hugepage_vma_revalidate(mm, address, true, &vma, cc)
    |               双重检查（TOCTOU 防护）
    |
    +-- [step 10] vma_start_write(vma)    VMA 写锁
    |
    +-- [step 11] check_pmd_still_valid(mm, address, pmd)
    |               确认 PMD 未在 step 7-8 之间被修改
    |
    +-- [step 12] anon_vma_lock_write(vma->anon_vma)
    |
    +-- [step 13] mmu_notifier_invalidate_range_start(&range)
    |               通知 IOMMU、KVM 等 MMU 扩展
    |
    +-- [step 14] pmd_ptl = pmd_lock(mm, pmd)
    |             pmdp_collapse_flush(vma, address, pmd)
    |               清除 PMD 条目，无效化 TLB（包括 remote CPU）
    |             tlb_remove_table_sync_one()
    |               等待所有 CPU TLB 刷新完成
    |
    +-- [step 15] __collapse_huge_page_isolate(vma, address, pte, cc, &compound_pagelist)
    |               从 LRU 链表隔离 512 个小页
    |               返回 referenced（已访问页数）
    |
    +-- [step 16] __collapse_huge_page_copy(pte, folio, vma, address, ...)
    |               将 512 个小页的数据复制到新大页
    |               （可能使用 MCE-safe 复制，处理内存错误）
    |
    +-- [step 17] set_pmd_at(mm, address, pmd, mk_huge_pmd(&folio->page, vma->vm_page_prot))
    |               建立新的 PMD 大页映射
    |
    +-- [step 18] 释放旧的 512 个小页（给 buddy 系统或减少引用计数）
    |
    +-- [step 19] mmu_notifier_invalidate_range_end(&range)
    +-- [step 20] anon_vma_unlock_write()
    +-- [step 21] mmap_write_unlock(mm)
```

折叠条件检查（在 `khugepaged_scan_pmd()` 中，折叠前预检）：

```
扫描 PMD 对应的 512 个 PTE，统计：
  - none_pte_count:   空洞 PTE 数（页从未被访问）
  - swap_pte_count:   在 swap 中的 PTE 数
  - shared_pte_count: 被多个进程共享的页数

折叠条件（全部满足才折叠）：
  1. none_pte_count   <= khugepaged_max_ptes_none   （默认 HPAGE_PMD_NR-1 = 511）
  2. swap_pte_count   <= khugepaged_max_ptes_swap    （默认 HPAGE_PMD_NR/8 = 64）
  3. shared_pte_count <= khugepaged_max_ptes_shared  （默认 HPAGE_PMD_NR/2 = 256）
  4. referenced       >= 1（至少有一个页被访问过，非完全冷数据）
  5. VMA 仍然有效（未被 munmap、mprotect 改变属性等）
  6. 没有 VM_NOHUGEPAGE 标志
  7. PMD 地址对齐（addr & ~HPAGE_PMD_MASK == 0）
```

#### collapse_file() — 文件页折叠

`collapse_file()`（`mm/khugepaged.c:1849` 附近）处理 shmem 和只读文件的折叠：

```
collapse_file(mm, addr, file, start, cc)
    |
    +-- is_shmem = shmem_file(file)
    |
    +-- [step 1] alloc_charge_folio(&new_folio, mm, cc)  分配 THP folio
    |
    +-- [step 2] XA_STATE_ORDER(xas, &mapping->i_pages, start, HPAGE_PMD_ORDER)
    |               在 XArray（pagecache）中创建 HPAGE_PMD_NR 个槽位
    |
    +-- [step 3] xas_create_range(&xas)  预分配 XArray 节点
    |
    +-- [step 4] 扫描 [start, start+HPAGE_PMD_NR) 范围
    |       对于 shmem：swap 页先换入，空洞页允许（填零）
    |       对于只读文件：所有 HPAGE_PMD_NR 个页必须在 pagecache
    |
    +-- [step 5] 将旧小页数据复制到新 THP folio
    |
    +-- [step 6] XArray 中替换：用新 THP folio 替换 HPAGE_PMD_NR 个小 folio
    |
    +-- [step 7] 刷新相关 VMA 的 PMD 映射（使现有 PTE 失效）
    |
    +-- [step 8] 释放旧小页
```

---

### 2.5 THP 拆分（Split）

当某个操作无法在大页粒度上处理时（如 `munmap()` 部分区域、`mprotect()` 改变属性、内存回收等），需要将 THP 拆分为普通页。THP 拆分分两个层次：**PMD 级拆分**（映射拆分）和**物理页拆分**（folio 拆分）。

#### `__split_huge_pmd()` — PMD 映射拆分

将 PMD 大页映射拆分为 512 个 PTE 映射（不拆分物理页）：

```c
// mm/huge_memory.c:3277 附近
void __split_huge_pmd(struct vm_area_struct *vma, pmd_t *pmd,
                       unsigned long address, bool freeze)
{
    struct mmu_notifier_range range;
    mmu_notifier_range_init(&range, MMU_NOTIFY_CLEAR, 0, mm, address,
                             address + HPAGE_PMD_SIZE);
    mmu_notifier_invalidate_range_start(&range);
    split_huge_pmd_locked(vma, range.start, pmd, freeze);
    mmu_notifier_invalidate_range_end(&range);
}
```

`__split_huge_pmd_locked()` 的核心步骤（`mm/huge_memory.c:2988` 附近）：

```
拆分匿名 THP PMD 映射：

1. pmdp_huge_clear_flush(vma, haddr, pmd)
       清除 PMD 条目，刷新 TLB（远程 CPU 一并刷新）

2. pgtable_trans_huge_withdraw(mm, pmd)
       取出存入的 PTE 页表页（pgtable_trans_huge_deposit 存入的）

3. [freeze=true] 将每个子页 PTE 设置为迁移条目
   [freeze=false] 建立正常 PTE 映射
   for i in 0..512:
       pte[i] = mk_pte(page+i, vma->vm_page_prot)
       [写保护、访问位等按原 PMD 继承]

4. pmd_populate(mm, pmd, pgtable)
       将 PTE 页表页写入 PMD（恢复四级页表结构）
```

非匿名映射（文件页/shmem）的拆分（`mm/huge_memory.c:3010`）：

```c
// mm/huge_memory.c:3010-3037
if (!vma_is_anonymous(vma)) {
    old_pmd = pmdp_huge_clear_flush(vma, haddr, pmd);
    if (arch_needs_pgtable_deposit())
        zap_deposited_table(mm, pmd);
    /* 非特殊文件（shmem/文件页）：只需清除 PMD */
    if (!vma_is_dax(vma) && vma_is_special_huge(vma))
        return;
    /* 减少文件 folio 的 rmap 计数 */
    folio_remove_rmap_pmd(folio, page, vma);
    folio_put(folio);
    add_mm_counter(mm, mm_counter_file(folio), -HPAGE_PMD_NR);
    return;
}
```

#### 触发拆分的典型场景

```
触发场景                    拆分类型      函数路径
------------------------------------------------------
munmap 部分 THP 区域        PMD 映射      split_huge_pmd_address()
mprotect 跨越 THP 边界      PMD 映射      __split_huge_pmd()
ptrace write_mem            PMD 映射      __split_huge_pmd()
gup (get_user_pages)        物理页        split_huge_page_to_list()
内存回收 (reclaimable)      物理页        folio_split()
内存迁移                    物理页        split_huge_page_to_list()
KSM 扫描                    物理页        __split_huge_page()
硬件内存错误                物理页        soft_offline_huge_page()
```

#### `split_huge_page_to_list_to_order()` — 物理 folio 拆分

```c
// mm/huge_memory.c:4204-4211
int __split_huge_page_to_list_to_order(struct page *page,
                                        struct list_head *list, unsigned int new_order)
{
    struct folio *folio = page_folio(page);
    return __folio_split(folio, new_order, &folio->page, page, list,
                         SPLIT_TYPE_UNIFORM);
}
```

`folio_split()`（`mm/huge_memory.c:4237` 附近）支持**非均匀拆分**，可将 order-N 的大页拆分为不同 order 的子页组合（如将 order-9 拆成 [order-0, order-1, order-2, ..., order-8]），实现更灵活的内存回收。

物理 folio 拆分的核心流程：

```
__folio_split(folio, new_order, head, page, list, split_type)
    |
    +-- folio_lock(folio)         必须持有 folio 锁
    +-- folio_get(folio)          增加引用防止被释放
    |
    +-- 将 folio 从 LRU 链表移除
    +-- 拆分 compound 结构：
    |       设置各子 folio 的 page->compound_head 等字段
    |       folio_change_order() 降低 compound order
    |
    +-- 将各子 folio 加入 list（或直接释放到 LRU）
    |
    +-- folio_unlock(folio)
    +-- folio_put(folio)
```

#### 延迟拆分（Deferred Split）机制

```c
// mm/huge_memory.c:70-75
static struct shrinker *deferred_split_shrinker;
static unsigned long deferred_split_count(struct shrinker *shrink,
                                           struct shrink_control *sc);
static unsigned long deferred_split_scan(struct shrinker *shrink,
                                          struct shrink_control *sc);
static bool split_underused_thp = true;
```

延迟拆分的设计逻辑：当大页只有部分子页被使用时（如 fork 后 COW 只触发了少数页），立即拆分代价过高。内核将这类 folio 加入 per-memcg 的 `_deferred_list`，注册到内存压力 shrinker，在内存真正紧张时才执行拆分：

```
THP 部分 unmap / 部分 COW
    |
    +-- folio_add_deferred_split(folio)
    |       folio->_deferred_list 加入 memcg 的 deferred_split_queue
    |
内存压力事件（kswapd / direct reclaim）
    |
    +-- deferred_split_scan(shrinker, sc)
            +-- 遍历 deferred_split_queue
            +-- 筛选：folio_entire_mapcount(folio) == 0
            |           （大页已完全 unmap，可以安全拆分）
            +-- split_folio(folio)  --> 拆分为 order-0 页
            +-- 拆分后子页加入 LRU，可被正常回收
```

---

### 2.6 THP 的 COW（写时复制）

#### THP COW 触发条件

当进程 `fork()` 后，父子进程共享同一个 PMD 大页映射（写保护状态）。当任一进程发生写操作时，触发 COW。

```
fork()
    |
    +-- copy_pmd_range()  复制父进程的 PMD 条目
    |       父子进程的 PMD 都设置为写保护（读共享状态）
    |       folio->_mapcount++（增加映射计数）
    |
写操作 --> 缺页异常 --> handle_mm_fault()
    |
    +-- pmd_write=0 --> do_huge_pmd_wp_page()（mm/huge_memory.c 中）
            |
            +-- [仅 1 个进程映射 + 可升级] wp_huge_pmd_reuse()
            |       直接将 PMD 升级为可写（无需数据复制）
            |
            +-- [多个进程共享] wp_huge_pmd()  真正 COW
                    |
                    +-- alloc_anon_folio_pmd()    分配新的 2MB THP
                    +-- copy_user_huge_page()     复制 2MB 数据
                    +-- 建立新 PMD 映射（指向新页）
                    +-- 旧 folio 的 _mapcount-- （可能触发延迟拆分）
```

#### 大零页的 COW

当写操作触及映射了大零页的区域时，需要分配实际页面：

```
写入到大零页映射区域
    |
    +-- do_huge_pmd_wp_page()
            |
            +-- [orig_folio == huge_zero_folio] 大零页 COW
                    +-- alloc_anon_folio_pmd()  分配新 THP
                    +-- clear_huge_page()       填充为零（不复制，直接清零）
                    +-- 建立新 PMD 映射
                    +-- mm_put_huge_zero_folio()  释放大零页引用
```

#### 拆分后的 COW vs 直接大页 COW

```
情况一：大页 COW（直接复制 2MB，维持大页）
  条件：分配新大页成功（内存充足）
  优点：维持 TLB 效率，不产生 PMD 拆分开销
  缺点：一次性消耗 2MB 内存（即使只修改少量数据）

情况二：大页拆分后 COW（4KB 粒度复制）
  条件：新大页分配失败（VM_FAULT_FALLBACK）
    --> split_huge_pmd()  拆分 PMD 为 512 个 PTE
    --> 仅对被写入的 4KB 页执行普通 COW
  优点：内存节省，适合部分修改场景
  缺点：TLB 效率降低，后续 khugepaged 可能重新折叠
```

---

### 2.7 文件页 THP（Large Folio）

Linux 6.x 对文件系统的 THP 支持有重大扩展，引入了多阶 folio（large folio）机制。

#### `folio_order()` — 多阶 folio

内核通过 `folio_order(folio)` 获取 folio 的 compound order（0 表示普通 4KB 页）。大于 order-0 的 folio 称为 large folio，文件 THP 使用 large folio 在 pagecache 中存储连续的文件数据：

```
普通 4KB 页:
  folio->_folio_order = 0
  folio 大小 = PAGE_SIZE = 4KB

Large Folio (order-4 示例):
  folio->_folio_order = 4
  folio 大小 = 16 × PAGE_SIZE = 64KB
  pagecache 中占据连续 16 个 page-index 槽位（通过 XArray 多阶存储）

PMD 级 THP (order-9):
  folio->_folio_order = 9
  folio 大小 = 512 × PAGE_SIZE = 2MB
```

#### 文件系统 readahead 大 folio

文件系统 readahead 路径（`mm/readahead.c`）支持分配大 folio，由存储层根据 BIO 大小提示决定：

```
do_page_cache_ra() --> page_cache_ra_unbounded()
    |
    +-- ra_alloc_folio(rac, index, mark, order, gfp)
            |
            +-- folio_alloc(gfp, order)  分配指定 order 的 folio
            +-- filemap_add_folio(mapping, folio, index, gfp)
                    +-- xas_store(&xas, folio)  在 XArray 中存储（多阶）
```

#### XArray 多阶存储

XArray（pagecache 的底层数据结构）支持多阶存储：一个 large folio 在 XArray 中同时占据 `2^order` 个连续的索引槽位，使用 multi-index entry 机制。

```
XArray 存储示意（order-4 folio 位于 index 16）：

index: 0  1  2  3  4  5  6  7  8 ...  16  17  18  19  20  21  22  23 ...
       [4K][4K][4K][4K][4K][4K][4K][4K]   [         large folio (64K)         ]
                                            ^                                   ^
                                            index=16                            index=31
                                            (folio->index = 16)
```

`xas_load()` 在查询任意属于 large folio 的 index 时，都会返回该 folio（XArray 内部处理多阶映射）。

#### shmem 文件 THP

tmpfs（shmem）是文件 THP 最成熟的使用者。通过 `huge=` 挂载选项控制：

```bash
mount -t tmpfs -o huge=always,size=4G tmpfs /dev/shm
#   huge=always    所有分配都尝试使用大页
#   huge=madvise   仅 MADV_HUGEPAGE 区域
#   huge=within_size  仅当映射大小匹配时
#   huge=never     禁用
#   huge=advise    根据全局 THP 策略（默认）
```

`shmem_allowable_huge_orders()`（`mm/shmem.c` 中）根据挂载选项和 VMA 信息决定允许的 huge order。

---

### 2.8 THP 与 NUMA 均衡

#### `do_huge_pmd_numa_page()` — 大页 NUMA fault 处理

Linux NUMA 均衡（Automatic NUMA Balancing）通过定期将页面设置为 `PROT_NONE`，触发访问时的 NUMA fault 来追踪内存访问热点。THP 的 NUMA fault 由 `do_huge_pmd_numa_page()` 处理：

```c
// mm/huge_memory.c:2185-2186
vm_fault_t do_huge_pmd_numa_page(struct vm_fault *vmf)
{
    struct vm_area_struct *vma = vmf->vma;
    struct folio *folio;
    unsigned long haddr = vmf->address & HPAGE_PMD_MASK;
    int nid = NUMA_NO_NODE;
    int target_nid, last_cpupid;
    pmd_t pmd, old_pmd;
    bool writable = false;
```

NUMA fault 处理流程（`mm/huge_memory.c:2185-2260`）：

```
do_huge_pmd_numa_page(vmf)
    |
    +-- vmf->ptl = pmd_lock(vma->vm_mm, vmf->pmd)
    |
    +-- [PMD 已被修改] return 0  （竞争失败，重试）
    |
    +-- pmd = pmd_modify(old_pmd, vma->vm_page_prot)
    |
    +-- folio = vm_normal_folio_pmd(vma, haddr, pmd)
    |
    +-- nid = folio_nid(folio)   当前所在 NUMA 节点
    |
    +-- target_nid = numa_migrate_check(folio, vmf, haddr, &flags, writable, &last_cpupid)
    |       根据 CPU 亲和性和访问历史计算目标节点
    |       若 target_nid == NUMA_NO_NODE 则不迁移
    |
    +-- migrate_misplaced_folio_prepare(folio, vma, target_nid)
    |       隔离 folio（从 LRU 移出），准备迁移
    |
    +-- spin_unlock(vmf->ptl)    释放 PMD 锁
    |
    +-- migrate_misplaced_folio(folio, target_nid)
    |       执行实际迁移（分配新页 + 拷贝数据 + 更新映射）
    |
    +-- [迁移成功] task_numa_fault(last_cpupid, nid, HPAGE_PMD_NR, TNF_MIGRATED)
    |               更新 NUMA fault 统计，影响调度器 NUMA 均衡决策
    |
    +-- [迁移失败] 恢复 PMD 映射（去除 NUMA 标记）
```

#### 大页迁移的特殊性

THP 迁移与普通页迁移有一个重要区别：迁移 2MB THP 需要在目标节点找到连续的 2MB 物理内存，在内存碎片较多的情况下可能失败。失败时内核回退：

```
migrate_misplaced_folio() 失败
    |
    +-- [order > 0] 尝试拆分 THP 后逐页迁移？
    |       不一定——NUMA 迁移失败就是失败
    |       返回 -EAGAIN 或 -ENOMEM
    |
    +-- 更新 TNF_MIGRATE_FAIL 统计
    +-- 下次 NUMA fault 时重试
```

`task_numa_fault()` 统计记录 `HPAGE_PMD_NR`（512）而非 1，因为一次 THP 缺页代表 512 个普通页的访问。

---

### 2.9 内存统计与可观测性

#### `/proc/meminfo` 中的大页字段

```
/proc/meminfo 关键字段：

# HugeTLB 相关（2MB 默认大页）
HugePages_Total:    1024    # hstate.nr_huge_pages
HugePages_Free:      800    # hstate.free_huge_pages
HugePages_Rsvd:      100    # hstate.resv_huge_pages
HugePages_Surp:        0    # hstate.surplus_huge_pages
Hugepagesize:       2048 kB # hstate 对应的大页尺寸
Hugetlb:        2097152 kB  # 所有 hstate 总内存占用

# THP 相关
AnonHugePages:   524288 kB  # 当前匿名 THP 使用量（统计所有 mm）
ShmemHugePages:   65536 kB  # shmem THP 使用量
ShmemPmdMapped:   32768 kB  # shmem THP PMD 映射量
FileHugePages:    16384 kB  # 文件 THP 使用量
FilePmdMapped:     8192 kB  # 文件 THP PMD 映射量
```

`hugetlb_report_meminfo()`（`include/linux/hugetlb.h:136`）通过 seq_file 接口输出这些统计。

#### `/proc/vmstat` THP 统计

```bash
grep thp /proc/vmstat

thp_fault_alloc          2048  # 缺页时成功分配 THP 次数
thp_fault_fallback         12  # 缺页时 THP 分配失败，回退到 4KB 次数
thp_fault_fallback_charge   3  # cgroup 计费失败导致回退次数
thp_collapse_alloc        512  # khugepaged 折叠成功分配大页次数
thp_collapse_alloc_failed  24  # khugepaged 折叠分配失败次数
thp_split_page            128  # 物理 folio 拆分次数
thp_split_page_failed       8  # folio 拆分失败次数
thp_split_pmd             256  # PMD 级映射拆分次数
thp_split_pud               4  # PUD 级映射拆分次数（1GB THP）
thp_zero_page_alloc         1  # 大零页分配次数
thp_zero_page_alloc_failed  0  # 大零页分配失败次数
thp_deferred_split_page   320  # 延迟拆分队列中的页数
thp_swpout                 64  # THP 换出次数
thp_swpout_fallback         8  # THP 换出失败（拆分后换出）次数
```

#### `/sys/kernel/mm/transparent_hugepage/` 接口

```bash
# 全局 THP 策略
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never

# 内存碎片整理策略
cat /sys/kernel/mm/transparent_hugepage/defrag
# always defer defer+madvise [madvise] never

# 使用大零页
cat /sys/kernel/mm/transparent_hugepage/use_zero_page
# 1

# khugepaged 参数
cat /sys/kernel/mm/transparent_hugepage/khugepaged/scan_sleep_millisecs
# 10000

cat /sys/kernel/mm/transparent_hugepage/khugepaged/alloc_sleep_millisecs
# 60000

cat /sys/kernel/mm/transparent_hugepage/khugepaged/pages_to_scan
# 4096

cat /sys/kernel/mm/transparent_hugepage/khugepaged/pages_collapsed
# 8192

cat /sys/kernel/mm/transparent_hugepage/khugepaged/full_scans
# 42

cat /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_none
# 511

cat /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_swap
# 64

cat /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_shared
# 256
```

sysfs 属性的定义在 `mm/khugepaged.c:125-199`（`scan_sleep_millisecs_show/store` 等函数）。

#### per-CPU per-order THP 统计

内核使用 per-CPU 统计减少 cacheline bouncing（`include/linux/huge_mm.h:149-176` 附近）：

```c
struct mthp_stat {
    unsigned long stats[ilog2(MAX_PTRS_PER_PTE) + 1][__MTHP_STAT_COUNT];
};
DECLARE_PER_CPU(struct mthp_stat, mthp_stats);
```

`count_mthp_stat(order, item)` 按 order 分别统计各事件类型，通过 `/sys/kernel/mm/transparent_hugepage/` sysfs 接口以二维表格暴露（order × 事件类型）。

---

## 第三部分：HugeTLB 与 THP 全面对比

### 3.1 机制维度对比

| 维度 | HugeTLB | THP |
|------|---------|-----|
| 分配时机 | 系统启动时预分配（或运行时 sysctl）| 缺页时按需分配，khugepaged 异步折叠 |
| 对应用透明度 | 需显式使用 `mmap(MAP_HUGETLB)` / `shmget(SHM_HUGETLB)` | 完全透明，应用无感知 |
| 大页尺寸 | 架构固定（2MB、1GB，由 `hstate.order` 决定）| 主要 PMD 级 2MB；新内核支持多 order |
| 内存碎片 | 预分配避免运行时碎片，但预留内存不可被其他用途使用 | 依赖内存紧凑（compaction），分配可能失败并回退 |
| NUMA 控制 | 精细 per-node 控制（`hugepage_freelists[nid]`）| 通过 mempolicy / NUMA 均衡控制 |
| 适用场景 | 数据库（Oracle、PostgreSQL）、KVM Guest、DPDK | 通用匿名内存、共享库 `.text`、shmem |
| 内存预留保证 | `resv_map` 机制保证 mmap 成功 = 缺页一定成功 | 无保证，分配失败回退到 4KB |
| 进程接口 | `mmap(MAP_HUGETLB)` / `shmget(SHM_HUGETLB)` / `hugetlbfs` | 无需修改；可选 `MADV_HUGEPAGE` 提示 |
| 系统管理接口 | `/proc/sys/vm/nr_hugepages` | `/sys/kernel/mm/transparent_hugepage/` |
| fork COW 代价 | 必须复制整个大页（2MB），或拆分大页 | 同 HugeTLB 或回退到 4KB COW |
| vmemmap 优化 | 支持（`CONFIG_HUGETLB_VMEMMAP`，节省 struct page 元数据）| 不支持 |

### 3.2 内存访问延迟分析

```
场景：4GB 工作集，顺序访问

使用 4KB 页：
  页表项数量: 4GB / 4KB = 1,048,576 个 PTE
  TLB 需要: ~1K 个条目 (x86_64 L1 ITLB 64 条目，DTLB 64 条目)
  TLB 缺失率: 极高

使用 2MB THP：
  页表项数量: 4GB / 2MB = 2,048 个 PMD
  TLB 条目需求: ~32 个 (x86_64 有 32 个 2MB TLB 条目)
  TLB 缺失率: 极低

使用 1GB HugeTLB：
  页表项数量: 4GB / 1GB = 4 个 PUD
  TLB 条目需求: 4 个 (x86_64 有 4 个 1GB TLB 条目)
  TLB 缺失率: 接近 0
```

### 3.3 锁层次结构

HugeTLB 锁体系：

```
全局锁：
  hugetlb_lock (spinlock)              保护 hstate 链表/计数
    |
    +-- hugepage_subpool.lock           保护子池计数
    |
    +-- (释放 hugetlb_lock 后)
        hugetlb_fault_mutex_table[hash] 序列化同地址并发缺页
            |
            +-- hugetlb_vma_lock.rw_sema  per-VMA（共享映射 PMD 保护）
                    |
                    +-- resv_map.rw_sema   预留映射读写保护（私有映射）
```

THP 锁体系：

```
mmap_lock (rwsem)           保护 VMA 树结构
    |
    +-- PMD spinlock         保护 PMD 条目的原子性操作
    |       (pmd_lock / split_huge_pmd_lock)
    |
    +-- folio_lock           保护 folio 内容和状态
    |       (folio_lock / folio_trylock)
    |
    +-- anon_vma.rwsem       保护匿名页的 rmap 链表
    |
    +-- mmu_notifier         协调 IOMMU/KVM 等外部 MMU
```

---

## 第四部分：调试与可观测性

### 4.1 HugeTLB 监控

```bash
# 查看所有大页类型的统计
cat /proc/meminfo | grep -i huge

# per-node 大页统计（node 0，2MB 大页）
cat /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
cat /sys/devices/system/node/node0/hugepages/hugepages-2048kB/free_hugepages
cat /sys/devices/system/node/node0/hugepages/hugepages-2048kB/surplus_hugepages

# 动态调整全局大页数量
echo 1024 > /proc/sys/vm/nr_hugepages

# NUMA 感知调整（按当前进程的 mempolicy 分配）
echo 512 > /proc/sys/vm/nr_hugepages_mempolicy

# 动态调整超额允许量
echo 256 > /proc/sys/vm/nr_overcommit_hugepages

# 查看大页使用情况（/proc/PID/maps 中可见 MAP_HUGE_2MB 标志）
grep -i huge /proc/self/maps

# hugetlbfs 挂载
mount -t hugetlbfs -o pagesize=2M,min_size=256M,size=1G none /mnt/huge

# 1GB 大页配置
echo 4 > /proc/sys/vm/nr_hugepages  # 若已加载 hugepagesz=1G
cat /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages
```

### 4.2 THP 监控

```bash
# 全局 THP 统计（详细）
grep -i thp /proc/vmstat

# 进程级 THP 使用（/proc/PID/smaps_rollup）
grep -E "AnonHugePages|Private_Hugetlb|Shared_Hugetlb" /proc/self/smaps_rollup

# 单个 VMA 的 THP 使用（/proc/PID/smaps）
grep -A 20 "heap" /proc/self/smaps | grep AnonHugePages

# THP eligible 检查（THPeligible 字段）
cat /proc/self/smaps | grep -A 1 "THPeligible"

# khugepaged 统计
cat /sys/kernel/mm/transparent_hugepage/khugepaged/pages_collapsed
cat /sys/kernel/mm/transparent_hugepage/khugepaged/full_scans

# 调整 khugepaged 扫描频率（调优）
echo 2000 > /sys/kernel/mm/transparent_hugepage/khugepaged/scan_sleep_millisecs

# 强制同步折叠特定地址范围（MADV_COLLAPSE，Linux 6.1+）
# madvise(addr, len, MADV_COLLAPSE)  # 用户程序调用
```

### 4.3 ftrace 追踪大页事件

```bash
# 开启 THP 相关 tracepoint
echo 'huge_memory:mm_collapse_huge_page' >> /sys/kernel/tracing/set_event
echo 'huge_memory:mm_collapse_huge_page_isolate' >> /sys/kernel/tracing/set_event
echo 'huge_memory:mm_khugepaged_scan_pmd' >> /sys/kernel/tracing/set_event

# hugetlbfs 事件
echo 'hugetlbfs:*' >> /sys/kernel/tracing/set_event

# 查看事件
echo 1 > /sys/kernel/tracing/tracing_on
cat /sys/kernel/tracing/trace_pipe

# 过滤特定进程
echo $PID > /sys/kernel/tracing/set_pid

# THP 相关 tracepoint 定义
# include/trace/events/thp.h        -- THP 事件（fault, split, migrate）
# include/trace/events/huge_memory.h -- khugepaged 折叠事件
# include/trace/events/hugetlbfs.h  -- hugetlbfs 操作事件
```

### 4.4 perf 工具统计 TLB 缺失

```bash
# 统计 TLB 缺失率（对比 4KB vs THP）
perf stat -e dTLB-load-misses,dTLB-loads,iTLB-load-misses,iTLB-loads \
          ./your_application

# 监控大页相关事件
perf stat -e huge_memory:mm_collapse_huge_page \
          -e huge_memory:mm_khugepaged_scan_pmd \
          sleep 60

# 分析特定 NUMA 内存访问
perf stat -e node-loads,node-load-misses,node-stores ./your_app
```

### 4.5 内存碎片监控（影响 THP 分配成功率）

```bash
# 查看各节点各 order 的空闲内存（影响 THP 分配）
cat /proc/buddyinfo
# Node 0, zone  Normal   1234  567  89  45  23  12  6  3  1  0  0
#                        ^4KB  ^8KB ...                          ^4MB ^8MB(不可用)

# 更详细的碎片统计
cat /proc/pagetypeinfo

# 主动触发内存压缩（整理碎片）
echo 1 > /proc/sys/vm/compact_memory

# 统计压缩效果
grep compact /proc/vmstat
```

---

## 第五部分：高级主题

### 5.1 HugeTLB vmemmap 优化（HVO）

HugeTLB vmemmap 优化（`CONFIG_HUGETLB_VMEMMAP`）减少 HugeTLB 大页的 `struct page` 元数据内存占用：

```
传统方案：
  2MB 大页 = 512 个 4KB 物理页
  每个 4KB 页需要 64 字节 struct page
  总元数据: 512 × 64B = 32KB（占大页本身 1.5%）

HVO 优化后：
  只保留 head struct page + 部分 tail struct page
  其余 tail struct page 的 vmemmap 被释放（归还给 buddy）
  节省内存: ~30KB per 2MB 大页（约 1.4% 节省）

对于 1GB 大页，节省更显著：
  传统: 256KB struct page 元数据
  HVO 后: ~250KB 节省

相关文件: mm/hugetlb_vmemmap.c
          mm/hugetlb_vmemmap.h
```

### 5.2 HugeTLB CMA 支持

`CONFIG_CMA`（连续内存分配器）允许为 gigantic 大页（1GB）预留连续物理内存：

```bash
# 内核命令行：为 hugetlb 预留 2GB CMA 区域
hugetlb_cma=2G

# 或 per-node 预留
hugetlb_cma=0:1G,1:1G
```

CMA 区域在系统启动时通过 memblock 预留，普通进程可以使用（通过迁移），当 hugetlb 需要 gigantic 大页时，CMA 会迁移这些页面让出连续内存（`mm/hugetlb_cma.c`）。

### 5.3 KSM 与 THP 的交互

KSM（Kernel Samepage Merging）和 THP 存在明显的张力：

- KSM 以 4KB 粒度合并内容相同的页面，指向同一物理页
- THP 以 2MB 粒度分配连续的物理内存
- THP 页面因 `_mapcount` 不为 0（多进程共享），通常不满足 KSM 的"未共享"条件

内核在 `__thp_vma_allowable_orders()` 中通过检查 `VM_MERGEABLE` 标志（`madvise(MADV_MERGEABLE)`）避免 THP 与 KSM 同时应用于同一 VMA：

```
VM_HUGEPAGE + VM_MERGEABLE 冲突处理：
  khugepaged 会检查页面 _mapcount，过多共享会导致 SCAN_EXCEED_SHARED_PTE
  KSM 合并后的页面因引用计数异常，THP 不会尝试折叠含 KSM 页的区域
```

### 5.4 userfaultfd 与 HugeTLB

userfaultfd（`CONFIG_USERFAULTFD`）允许用户空间处理缺页事件，与 HugeTLB 集成（`include/linux/hugetlb.h:142-149`）：

```c
// include/linux/hugetlb.h:142-149
#ifdef CONFIG_USERFAULTFD
int hugetlb_mfill_atomic_pte(pte_t *dst_pte,
                              struct vm_area_struct *dst_vma,
                              unsigned long dst_addr,
                              unsigned long src_addr,
                              uffd_flags_t flags,
                              struct folio **foliop);
#endif
```

`UFFD_FEATURE_MISSING_HUGETLBFS` 允许监控 hugetlbfs 的缺页，用于虚拟机热迁移场景（将 Guest 内存分页传输到目标机器）。

### 5.5 透明大页与 swap

THP 换出（swap out）时，内核需要决定是整体换出还是先拆分再换出：

```
THP 换出路径：

尝试整体换出（swap_out_huge_pmd）：
  分配 HPAGE_PMD_NR 个连续 swap 槽位
  一次 I/O 写入 2MB 数据
  [失败：swap 槽位不连续] --> 回退到拆分换出

拆分换出（split_huge_page 后换出）：
  split_huge_pmd() 将 PMD 拆为 512 个 PTE
  每个 4KB 页按普通路径换出
  thp_swpout_fallback 计数++

换入路径：
  swap_in 时，若原是整体换出，尝试 swap_in_huge_pmd()
    -- 分配新 THP，读取 2MB 数据，重建 PMD 映射
```

---

## 第六部分：关键路径总结

### 6.1 HugeTLB 完整分配路径

```
用户调用 mmap(MAP_HUGETLB)
    |
    v
hugetlbfs_file_mmap_prepare()      [fs/hugetlbfs/inode.c:99+]
    |
    +-- 大小和对齐检查
    +-- hugetlb_reserve_pages()    [mm/hugetlb.c 中]
    |       +-- resv_map_alloc()
    |       +-- hugepage_subpool_get_pages()   子池检查
    |       +-- region_add()       登记 resv_map 区间
    +-- 设置 VM_HUGETLB 标志
    +-- 成功后 alloc hugetlb_vma_lock
    |
    v（mmap 成功，但物理内存尚未分配）
    |
    v（进程访问，触发缺页）
    |
handle_mm_fault() --> is_vm_hugetlb_page() --> hugetlb_fault()
    |                                              [mm/hugetlb.c:5972+]
    +-- hugetlb_fault_mutex_hash()   哈希锁（防并发）
    +-- hugetlb_vma_lock_read()      VMA 读锁
    +-- huge_pte_alloc()             分配/找 PTE
    +-- [pte_none] hugetlb_no_page()
            |
            +-- filemap_lock_hugetlb_folio()  查 pagecache
            |   [未命中] alloc_hugetlb_folio()
            |               +-- dequeue_hugetlb_folio_vma()
            |                       hugepage_freelists[nid] 出队
            +-- hugetlb_add_to_page_cache()
            +-- set_huge_pte_at()    建立 PTE 映射
    |
    v（大页已映射，后续访问直接 TLB 命中）
```

### 6.2 THP 完整分配路径

```
用户访问匿名内存（首次写）
    |
    v
handle_mm_fault() --> create_huge_pmd() --> do_huge_pmd_anonymous_page()
    |                                          [mm/huge_memory.c:1461+]
    +-- thp_vma_suitable_order()    对齐检查
    +-- vmf_anon_prepare()          初始化 anon_vma
    +-- khugepaged_enter_vma()      注册到 khugepaged
    |
    +-- [只读] huge_zero_folio       共享大零页
    |
    +-- [读写] __do_huge_pmd_anonymous_page()
                +-- vma_alloc_anon_folio_pmd()
                |       alloc_pages(GFP_TRANSHUGE, PMD_ORDER)
                |       [失败] --> VM_FAULT_FALLBACK --> 4KB 路径
                +-- pmd_lock()
                +-- pgtable_trans_huge_deposit()   存 PTE 表页
                +-- map_anon_folio_pmd_pf()        建立 PMD 映射
    |
    v（后台，khugepaged 周期扫描）
    |
khugepaged()
    +-- 扫描 mm_head 链表中的 mm
    +-- 找到满足折叠条件的 512 个连续匿名页
    +-- collapse_huge_page()           [mm/khugepaged.c:1078]
            +-- 分配新 THP
            +-- mmap_write_lock()       独占写锁
            +-- pmdp_collapse_flush()   清除旧映射，刷新 TLB
            +-- __collapse_huge_page_copy()  复制 512 页数据
            +-- set_pmd_at()            建立新 PMD 大页映射
            +-- 释放旧 512 个小页
```

### 6.3 THP 拆分路径

```
触发拆分的操作（munmap/mprotect/GUP/迁移/回收）
    |
    v
[PMD 级映射拆分]
    |
    +-- __split_huge_pmd()            [mm/huge_memory.c:3277+]
            +-- mmu_notifier_invalidate_range_start()
            +-- pmdp_huge_clear_flush()   清除 PMD，刷新 TLB
            +-- pgtable_trans_huge_withdraw()   取出 PTE 表页
            +-- [匿名] 建立 512 个 PTE 映射
            +-- [文件] 减少 folio rmap 计数
            +-- pmd_populate()           写入 PTE 表页到 PMD
            +-- mmu_notifier_invalidate_range_end()
    |
    v（可选：物理 folio 拆分）
    |
[物理 folio 拆分]
    |
    +-- split_huge_page_to_list_to_order()  [mm/huge_memory.c:4204+]
            +-- folio_lock()
            +-- 将 compound folio 拆分为多个子 folio
            +-- 各子 folio 加入 LRU 或指定 list
            +-- folio_unlock()
    |
    v（或延迟拆分）
    |
[延迟拆分]
    +-- folio_add_deferred_split()   加入 deferred_split_queue
    +-- [内存压力] deferred_split_scan()
            +-- split_folio() --> order-0 页
            +-- 加入 LRU，可被内存回收
```

### 6.4 锁依赖关系总览

```
HugeTLB 锁依赖（从外到内）：

  mmap_lock (读)          -- 保护 VMA 树，hugetlb_fault 入口
    hugetlb_fault_mutex   -- 序列化同地址缺页
      hugetlb_vma_lock (读)  -- 防止 PMD unshare 并发
        hugetlb_lock (自旋) -- 保护 hstate 链表/计数
          hugepage_subpool.lock -- 子池计数

THP 锁依赖（从外到内）：

  mmap_lock (读/写)        -- 保护 VMA
    pmd_lock (自旋)          -- 原子操作 PMD 条目
      folio_lock             -- folio 内容保护
        anon_vma.rwsem (写)  -- 修改 rmap 链表
          mmu_notifier       -- IOMMU/KVM 协调（无锁，但有调用顺序要求）
```

---

## 参考文件索引

| 文件 | 主要内容 | 关键函数/结构 |
|------|---------|-------------|
| `include/linux/hugetlb.h` | HugeTLB 数据结构与接口声明 | `struct hstate`, `struct hugepage_subpool`, `struct hugetlb_vma_lock`, `hugetlb_fault()` |
| `mm/hugetlb.c` | HugeTLB 核心实现 | `alloc_hugetlb_folio()`, `hugetlb_no_page()`, `free_huge_folio()`, `set_max_huge_pages()` |
| `mm/huge_memory.c` | THP 核心实现 | `do_huge_pmd_anonymous_page()`, `__split_huge_pmd()`, `do_huge_pmd_numa_page()`, `transparent_hugepage_flags` |
| `mm/khugepaged.c` | khugepaged 守护线程 | `collapse_huge_page()`, `collapse_file()`, `khugepaged_scan`, `scan_result` 枚举 |
| `fs/hugetlbfs/inode.c` | hugetlbfs 文件系统 | `hugetlbfs_fs_context`, `hugetlbfs_file_mmap_prepare()`, `hugetlbfs_fallocate()` |
| `include/linux/huge_mm.h` | THP 数据结构、策略枚举、order 掩码 | `transparent_hugepage_flag`, `THP_ORDERS_ALL_ANON`, `mthp_stat` |
| `mm/hugetlb_vmemmap.c` | HugeTLB vmemmap 优化（HVO）| `hugetlb_vmemmap_optimize()` |
| `mm/hugetlb_cma.c` | CMA 支持 gigantic 大页 | `hugetlb_cma_alloc_frozen_folio()` |
| `mm/shmem.c` | tmpfs 文件 THP | `shmem_allowable_huge_orders()` |
| `include/trace/events/thp.h` | THP tracepoint 定义 | `mm_collapse_huge_page`, `mm_khugepaged_scan_pmd` 等 |
| `include/trace/events/huge_memory.h` | khugepaged 事件 | fold/isolate/copy tracepoint |
| `include/trace/events/hugetlbfs.h` | hugetlbfs 操作事件 | alloc/free/mmap tracepoint |

---

*由 Claude Code 分析生成*

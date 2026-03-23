# Linux 内核内存热插拔（Memory Hotplug）子系统深度分析

## 目录

1. [概述](#概述)
2. [核心数据结构](#核心数据结构)
   - [memory_block](#memory_block)
   - [mem_section（SPARSEMEM）](#mem_section)
   - [memory_group](#memory_group)
   - [zone 结构与热插拔字段](#zone-结构与热插拔字段)
3. [三阶段热插拔模型](#三阶段热插拔模型)
4. [内存热添加流程：add_memory()](#内存热添加流程)
   - [add_memory() 入口](#add_memory-入口)
   - [add_memory_resource()：核心逻辑](#add_memory_resource-核心逻辑)
   - [__add_pages() 与 SPARSEMEM 初始化](#__add_pages-与-sparsemem-初始化)
5. [内存上线流程：online_pages()](#内存上线流程)
6. [内存下线流程：offline_pages()](#内存下线流程)
7. [页面迁移在内存下线中的关键作用](#页面迁移在内存下线中的关键作用)
   - [scan_movable_pages()：扫描可迁移页面](#scan_movable_pages)
   - [do_migrate_range()：执行迁移](#do_migrate_range)
   - [migrate_pages()：核心迁移引擎](#migrate_pages)
8. [内存热移除流程：remove_memory()](#内存热移除流程)
9. [SPARSEMEM 子系统](#sparsemem-子系统)
   - [内存模型设计](#内存模型设计)
   - [sparse_add_section() / sparse_remove_section()](#sparse_add_section--sparse_remove_section)
10. [NUMA 热插拔：节点的动态添加与移除](#numa-热插拔)
11. [ZONE_MOVABLE 与 movable_node 设计](#zone_movable-与-movable_node-设计)
    - [movable_node 启动参数](#movable_node-启动参数)
    - [auto-movable 在线策略](#auto-movable-在线策略)
12. [memmap_on_memory 优化](#memmap_on_memory-优化)
13. [sysfs 接口：/sys/devices/system/memory/](#sysfs-接口)
14. [热插拔通知链](#热插拔通知链)
15. [内存热插拔与 balloon driver 的关系](#内存热插拔与-balloon-driver-的关系)
    - [virtio-balloon：传统气球驱动](#virtio-balloon)
    - [virtio-mem：现代内存热插拔驱动](#virtio-mem)
16. [并发控制与锁机制](#并发控制与锁机制)
17. [ACPI 内存热插拔](#acpi-内存热插拔)
    - [ACPI 内存设备标识](#acpi-内存设备标识)
    - [_STA 与 _CRS 方法](#_sta-与-_crs-方法)
    - [ACPI 热插拔通知流程](#acpi-热插拔通知流程)
    - [_OSC 协议与 OS 控制权协商](#_osc-协议)
18. [稀疏内存子节（Subsection）热插拔](#稀疏内存子节热插拔)
    - [mem_section_usage 与子节位图](#mem_section_usage)
    - [子节粒度热插拔的意义](#子节粒度热插拔的意义)
19. [ZONE_MOVABLE 深度设计：kernelcore 与 movablecore](#zone_movable-深度设计)
    - [启动时的 ZONE_MOVABLE 划分](#启动时的-zone_movable-划分)
    - [movable_zone 全局变量](#movable_zone-全局变量)
20. [virtio-mem 深度分析：SBM 与 BBM 模式](#virtio-mem-深度分析)
    - [SBM（Sub-Block Mode）](#sbm-sub-block-mode)
    - [BBM（Big Block Mode）](#bbm-big-block-mode)
    - [virtio-mem 与 online_page 回调](#virtio-mem-与-online_page-回调)
    - [fake-offline 机制](#fake-offline-机制)
21. [内存下线失败场景与调试](#内存下线失败场景与调试)
    - [不可移动页面类型](#不可移动页面类型)
    - [下线失败的调试方法](#下线失败的调试方法)
22. [内存热插拔与内存故障（Memory Failure）](#内存热插拔与内存故障)
23. [offline_and_remove_memory() 完整实现分析](#offline_and_remove_memory-完整实现分析)
24. [vmemmap 虚拟内存映射的生命周期](#vmemmap-虚拟内存映射的生命周期)
    - [vmemmap_alloc_block_buf()：vmemmap 内存分配](#vmemmap-内存分配)
    - [altmap 替代分配器](#altmap-替代分配器)
25. [热插拔内存的 pageblock 管理](#热插拔内存的-pageblock-管理)
26. [主要源码文件索引](#主要源码文件索引)

---

## 概述

Linux 内核的内存热插拔（Memory Hotplug）子系统允许在系统运行期间动态地添加或移除物理内存，无需重启。该特性对于以下场景至关重要：

- **云计算虚拟机**：Hypervisor 向虚拟机动态分配内存（virtio-mem）
- **内存气球（Balloon）**：Hypervisor 回收不需要的内存（virtio-balloon）
- **物理服务器扩容**：插入新的 DIMM 内存条（ACPI 热插拔）
- **高可用性服务器**：在不停机的情况下更换故障内存

内存热插拔子系统在内核中由以下主要文件实现：

```
mm/memory_hotplug.c          - 核心实现
include/linux/memory_hotplug.h - 接口定义
include/linux/memory.h       - memory_block 数据结构
mm/migrate.c                 - 页面迁移引擎
mm/sparse.c                  - SPARSEMEM 内存模型
drivers/base/memory.c        - sysfs 接口
drivers/virtio/virtio_balloon.c - virtio 气球驱动
drivers/virtio/virtio_mem.c  - virtio-mem 内存热插拔驱动
```

---

## 核心数据结构

### memory_block

`struct memory_block` 是内核对一段连续物理内存的逻辑表示，定义在
`include/linux/memory.h`（第 77-96 行）：

```c
struct memory_block {
    unsigned long start_section_nr;      // 起始 mem_section 编号
    enum memory_block_state state;       // 当前状态（序列化由 dev->lock 保证）
    int online_type;                     // 上线时使用的区域类型
    int nid;                             // 所属 NUMA 节点 ID
    /*
     * 若该内存块所有 System RAM PFN 均属于同一 zone，
     * 则 zone 指向该 zone；否则为 NULL（跨 zone 情形）
     */
    struct zone *zone;
    struct device dev;
    struct vmem_altmap *altmap;          // memmap_on_memory 模式下的替代 vmemmap 分配器
    struct memory_group *group;          // 所属内存组（如 DIMM、virtio-mem 设备）
    struct list_head group_next;         // 内存组内的链表节点
#if defined(CONFIG_MEMORY_FAILURE) && defined(CONFIG_MEMORY_HOTPLUG)
    atomic_long_t nr_hwpoison;           // 硬件中毒页面计数
#endif
};
```

**状态机**（`enum memory_block_state`，`include/linux/memory.h`，第 67-75 行）：

```
MEM_OFFLINE -----> MEM_GOING_ONLINE -----> MEM_ONLINE
                                              |
MEM_GOING_OFFLINE <----- MEM_ONLINE ---------+
     |
     v
MEM_OFFLINE
```

暴露给用户态的状态字符串由 `drivers/base/memory.c` 第 32-37 行定义：

```c
static const char *const online_type_to_str[] = {
    [MMOP_OFFLINE]         = "offline",
    [MMOP_ONLINE]          = "online",
    [MMOP_ONLINE_KERNEL]   = "online_kernel",
    [MMOP_ONLINE_MOVABLE]  = "online_movable",
};
```

每个 `memory_block` 大小默认为 `MIN_MEMORY_BLOCK_SIZE`（`include/linux/memory.h`
第 23 行），等于 `1UL << SECTION_SIZE_BITS`，在 x86_64 上通常为 128 MiB。

### mem_section（SPARSEMEM）

`struct mem_section` 是 SPARSEMEM 内存模型的基本单元，定义在
`include/linux/mmzone.h`（第 1917-1945 行）：

```c
struct mem_section {
    /*
     * 逻辑上是指向 struct page 数组的指针，但用编码存储了
     * 额外标志位。早期启动期间还存放节点 ID 用于引导内存分配。
     * (see sparse.c::sparse_init_one_section())
     */
    unsigned long section_mem_map;

    struct mem_section_usage *usage;  // 子节位图（subsection bitmap）
#ifdef CONFIG_PAGE_EXTENSION
    struct page_ext *page_ext;
    unsigned long pad;
#endif
    /*
     * WARNING: mem_section must be a power-of-2 in size for the
     * calculation and use of SECTION_ROOT_MASK to make sense.
     */
};
```

`section_mem_map` 字段既存放 `struct page` 数组的编码指针，又在低位嵌入了
状态标志（如 `SECTION_MARKED_PRESENT`、`SECTION_IS_ONLINE`、
`SECTION_TAINT_ZONE_DEVICE` 等）。

**SPARSEMEM_EXTREME 模式**下（`mm/sparse.c`，第 26-32 行），
mem_section 以两级数组形式组织，节省稀疏物理地址空间下的内存：

```c
#ifdef CONFIG_SPARSEMEM_EXTREME
struct mem_section **mem_section;  // 二级指针，动态分配
#else
struct mem_section mem_section[NR_SECTION_ROOTS][SECTIONS_PER_ROOT]
    ____cacheline_internodealigned_in_smp;
#endif
```

`SECTIONS_PER_ROOT` 定义（`include/linux/mmzone.h`，第 1948 行）：

```c
#define SECTIONS_PER_ROOT  (PAGE_SIZE / sizeof(struct mem_section))
```

通过 `__nr_to_section()` 函数（`include/linux/mmzone.h`，第 1968-1980 行）
将 section 编号转换为指针：

```c
static inline struct mem_section *__nr_to_section(unsigned long nr)
{
    unsigned long root = SECTION_NR_TO_ROOT(nr);
    if (unlikely(root >= NR_SECTION_ROOTS))
        return NULL;
#ifdef CONFIG_SPARSEMEM_EXTREME
    if (!mem_section || !mem_section[root])
        return NULL;
#endif
    return &mem_section[root][nr & SECTION_ROOT_MASK];
}
```

### memory_group

`struct memory_group` 对多个 `memory_block` 进行逻辑分组，代表一个内存设备
（如一个 virtio-mem 设备或一根 DIMM），定义在 `include/linux/memory.h`
（第 51-65 行）：

```c
struct memory_group {
    int nid;                          // 所有内存块所属节点
    struct list_head memory_blocks;   // 属于该组的内存块链表
    unsigned long present_kernel_pages;  // ZONE_MOVABLE 以外的在线页面数
    unsigned long present_movable_pages; // ZONE_MOVABLE 中的在线页面数
    bool is_dynamic;                  // 静态组（DIMM）vs 动态组（virtio-mem）
    union {
        struct { unsigned long max_pages; } s;      // 静态组：最大页面数
        struct { unsigned long unit_pages; } d;     // 动态组：操作单元（页数）
    };
};
```

**静态内存组**对应固定大小的设备（如一根 DIMM）；**动态内存组**对应可以逐步
插入/拔出的设备（如 virtio-mem），其 `unit_pages` 字段指定每次插拔的粒度。

内存组通过 XArray 索引（`drivers/base/memory.c`，第 75 行）：

```c
static DEFINE_XARRAY_FLAGS(memory_groups, XA_FLAGS_ALLOC);
#define MEMORY_GROUP_MARK_DYNAMIC  XA_MARK_1
```

### zone 结构与热插拔字段

`struct zone` 中与热插拔直接相关的字段（`include/linux/mmzone.h`，第 970-991 行）：

```c
unsigned long  spanned_pages;       // zone 跨越的总页数（含空洞）
unsigned long  present_pages;       // 实际存在的物理页数
#if defined(CONFIG_MEMORY_HOTPLUG)
unsigned long  present_early_pages; // 启动时存在的页面数（不含热插拔内存）
#endif
seqlock_t      span_seqlock;        // 保护 zone_start_pfn 和 spanned_pages
```

`present_early_pages` 是 `auto-movable` 在线策略的基础：它只统计启动时的
内核区域内存，以便计算 MOVABLE:KERNEL 比率（见 `mm/memory_hotplug.c`，
第 914-962 行的详细注释）。

---

## 三阶段热插拔模型

内存热插拔分为三个逻辑阶段，在物理和逻辑两个维度上分别操作：

```
+-------------------+      +-------------------+      +-------------------+
|  Phase 1          |      |  Phase 2          |      |  Phase 3          |
|  Physical Hotplug |----->|  Logical Hotplug  |----->|  Online           |
|  (物理插入)       |      |  (逻辑注册)       |      |  (上线)           |
+-------------------+      +-------------------+      +-------------------+
        |                          |                          |
        v                          v                          v
  硬件通知内核              内核建立页表映射             将页面加入 buddy
  (ACPI/virtio)             创建 mem_section             调整水位线
  分配物理地址范围           注册 memory_block            启动 kswapd
                             sysfs 设备创建               更新 zonelists

-------------------------------------------------------------------

内存移除（逆方向）：

+-------------------+      +-------------------+      +-------------------+
|  Phase 3          |      |  Phase 2          |      |  Phase 1          |
|  Offline          |----->|  Logical Remove   |----->|  Physical Remove  |
|  (下线)           |      |  (逻辑注销)       |      |  (物理移除)       |
+-------------------+      +-------------------+      +-------------------+
        |                          |                          |
        v                          v                          v
  迁移/回收页面             删除 mem_section              释放物理地址范围
  从 buddy 移除             注销 memory_block             解除页表映射
  更新 zone 统计            sysfs 设备删除                通知硬件
```

**关键锁顺序**（`mm/memory_hotplug.c`，第 209 行及第 259-268 行）：

```c
// mem_hotplug_lock：保护内存热插拔操作
DEFINE_STATIC_PERCPU_RWSEM(mem_hotplug_lock);

void mem_hotplug_begin(void)
{
    cpus_read_lock();               // 防止 CPU 热插拔
    percpu_down_write(&mem_hotplug_lock);  // 排除并发读者
}

void mem_hotplug_done(void)
{
    percpu_up_write(&mem_hotplug_lock);
    cpus_read_unlock();
}
```

读者通过 `get_online_mems()` / `put_online_mems()` 保护，调用
`percpu_down_read()` / `percpu_up_read()`（第 211-218 行）。

---

## 内存热添加流程

### add_memory() 入口

`add_memory()` 是添加内存的主入口，位于 `mm/memory_hotplug.c`（第 1614-1624 行）：

```c
int add_memory(int nid, u64 start, u64 size, mhp_t mhp_flags)
{
    int rc;

    lock_device_hotplug();          // 全局设备热插拔锁
    rc = __add_memory(nid, start, size, mhp_flags);
    unlock_device_hotplug();

    return rc;
}
EXPORT_SYMBOL_GPL(add_memory);
```

`mhp_t` 标志位（`include/linux/memory_hotplug.h`，第 35-60 行）：

```c
#define MHP_NONE          ((__force mhp_t)0)
#define MHP_MERGE_RESOURCE ((__force mhp_t)BIT(0))  // 合并相邻 iomem 资源
#define MHP_MEMMAP_ON_MEMORY ((__force mhp_t)BIT(1)) // 从热插拔内存本身分配 vmemmap
#define MHP_NID_IS_MGID   ((__force mhp_t)BIT(2))   // nid 实为 mgid
```

`__add_memory()` 在内部（第 1599-1612 行）：
1. 调用 `register_memory_resource()` 向 iomem 资源树注册物理地址范围
2. 调用 `add_memory_resource()` 执行核心逻辑

对于驱动管理的内存（如 virtio-mem），使用 `add_memory_driver_managed()`
（第 1647-1674 行），资源名称格式必须为 `"System RAM ($DRIVER)"`。

### add_memory_resource()：核心逻辑

`add_memory_resource()` 是内存添加的真正核心（第 1491-1596 行）：

```
add_memory_resource(nid, res, mhp_flags)
    |
    +-- check_hotplug_memory_range()      // 验证对齐和范围
    |
    +-- [MHP_NID_IS_MGID] memory_group_find_by_id()  // 从 mgid 获取 nid
    |
    +-- mem_hotplug_begin()               // 获取写锁
    |
    +-- [CONFIG_ARCH_KEEP_MEMBLOCK]
    |    memblock_add_node()              // 更新 memblock 信息
    |
    +-- __try_online_node()               // 若节点首次使用则初始化
    |    hotadd_init_pgdat()              // 初始化 pglist_data
    |    free_area_init_core_hotplug()    // 初始化各 zone
    |    build_all_zonelists()            // 重建 zonelist
    |
    +-- [MHP_MEMMAP_ON_MEMORY]
    |    create_altmaps_and_memory_blocks()  // memmap_on_memory 路径
    |        arch_add_memory()              // 建立页表映射
    |        create_memory_block_devices()  // 创建 sysfs 设备
    |
    +-- [普通路径]
    |    arch_add_memory()                  // 建立物理内存到内核虚拟地址的映射
    |    create_memory_block_devices()      // 创建 memory_block sysfs 设备
    |
    +-- register_memory_blocks_under_node_hotplug()  // NUMA 节点注册
    |
    +-- firmware_map_add_hotplug()        // 更新固件内存映射
    |
    +-- mem_hotplug_done()                // 释放写锁
    |
    +-- [默认在线类型 != MMOP_OFFLINE]
         walk_memory_blocks()             // 对所有新增内存块执行
             online_memory_block()        //   device_online() -> online_pages()
```

### __add_pages() 与 SPARSEMEM 初始化

`__add_pages()` 负责以 section 为单位初始化 SPARSEMEM 结构（`mm/memory_hotplug.c`，
第 389-431 行）：

```c
int __add_pages(int nid, unsigned long pfn, unsigned long nr_pages,
        struct mhp_params *params)
{
    const unsigned long end_pfn = pfn + nr_pages;
    unsigned long cur_nr_pages;
    int err;

    // 验证 altmap 有效性
    // 验证 pfn 对齐（PAGES_PER_SUBSECTION 或 PAGES_PER_SECTION）

    for (; pfn < end_pfn; pfn += cur_nr_pages) {
        // 选取当前 section 边界内的最大范围
        cur_nr_pages = min(end_pfn - pfn,
                           SECTION_ALIGN_UP(pfn + 1) - pfn);
        err = sparse_add_section(nid, pfn, cur_nr_pages, altmap,
                                 params->pgmap);
        if (err)
            break;
        cond_resched();  // 允许调度，避免长时间持锁
    }
    vmemmap_populate_print_last();
    return err;
}
```

---

## 内存上线流程

`online_pages()` 将已在 SPARSEMEM 注册的内存块纳入 buddy 分配器管理
（`mm/memory_hotplug.c`，第 1144-1250 行）：

```
online_pages(pfn, nr_pages, zone, group)
    |
    +-- 验证 pfn 和 nr_pages 对齐（pageblock_aligned + PAGES_PER_SECTION）
    |
    +-- move_pfn_range_to_zone()           // 关联 PFN 范围与 zone
    |    init_currently_empty_zone()       //   若 zone 为空则初始化
    |    resize_zone_range()               //   更新 zone_start_pfn、spanned_pages
    |    resize_pgdat_range()              //   更新节点 PFN 范围
    |    memmap_init_range()               //   初始化 struct page（MIGRATE_MOVABLE）
    |
    +-- [节点首次获得内存]
    |    node_notify(NODE_ADDING_FIRST_MEMORY, ...)
    |
    +-- memory_notify(MEM_GOING_ONLINE, ...)  // 通知子系统（slab、cpuset 等）
    |
    +-- zone->nr_isolate_pageblock += nr_pages / pageblock_nr_pages
    |
    +-- [zone 原先为空] setup_zone_pageset()  // 分配 per-CPU pageset
    |
    +-- online_pages_range(pfn, nr_pages)    // 核心：将页面放入 buddy
    |    for each MAX_PAGE_ORDER aligned chunk:
    |        debug_pagealloc_map_pages()
    |        (*online_page_callback)(page, order)  // generic_online_page()
    |            __free_pages_core()               //   -> buddy allocator
    |        online_mem_sections()                 // 标记 section 为 online
    |
    +-- adjust_present_page_count()         // 更新 present_pages 统计
    |
    +-- [需要重建] build_all_zonelists()    // 重建内存分配 zonelist
    |
    +-- undo_isolate_page_range()           // 解除隔离，允许分配
    |
    +-- shuffle_zone()                      // 随机化 freelist（安全熵）
    |
    +-- init_per_zone_wmark_min()           // 重新计算水位线
    +-- kswapd_run(nid)                     // 启动 kswapd
    +-- kcompactd_run(nid)                  // 启动 kcompactd
    |
    +-- memory_notify(MEM_ONLINE, ...)      // 通知完成
```

`generic_online_page()` 回调（第 652-655 行）将页面以对齐的 order 批量
放入 buddy allocator：

```c
void generic_online_page(struct page *page, unsigned int order)
{
    __free_pages_core(page, order, MEMINIT_HOTPLUG);
}
```

从 sysfs 触发上线的调用路径（`drivers/base/memory.c`）：

```
state_store()                        // echo online > state
    device_online()
        memory_subsys_online()
            memory_block_change_state()
                memory_block_action()
                    memory_block_online()
                        zone_for_pfn_range()  // 确定目标 zone
                        mem_hotplug_begin()
                        online_pages()
                        mem_hotplug_done()
```

---

## 内存下线流程

`offline_pages()` 将内存块从 buddy 中移除（`mm/memory_hotplug.c`，
第 1894-2097 行）：

```
offline_pages(start_pfn, nr_pages, zone, group)
    |
    +-- 验证无内存空洞（walk_system_ram_range）
    +-- 验证单 zone 约束
    |
    +-- zone_pcp_disable(zone)           // 禁用 per-CPU 页面缓存
    +-- lru_cache_disable()              // 禁用 LRU 缓存（避免竞态）
    |
    +-- start_isolate_page_range()       // 将 pageblock 标记为 MIGRATE_ISOLATE
    |
    +-- [节点将失去所有内存]
    |    node_notify(NODE_REMOVING_LAST_MEMORY, ...)
    |
    +-- memory_notify(MEM_GOING_OFFLINE, ...)  // 通知订阅者（如 slab 收缩）
    |
    +-- [迁移循环]
    |    do {
    |        do {
    |            if (signal_pending) -> return -EINTR
    |            scan_movable_pages()    // 扫描 LRU/hugetlb/movable_ops 页面
    |            do_migrate_range()      // 迁移可移动页面
    |        } while (找到可移动页面);
    |
    |        dissolve_free_hugetlb_folios()  // 分解空闲巨页
    |        test_pages_isolated()           // 检查是否全部隔离完成
    |    } while (!全部隔离);
    |
    +-- __offline_isolated_pages()      // 标记 section 为 offline，从 buddy 回收
    |
    +-- zone->nr_isolate_pageblock -= ...
    +-- lru_cache_enable()
    +-- zone_pcp_enable()
    |
    +-- adjust_managed_page_count()     // 更新 managed_pages
    +-- adjust_present_page_count()     // 更新 present_pages（-nr_pages）
    |
    +-- init_per_zone_wmark_min()       // 重新计算水位线
    |
    +-- [节点失去所有内存]
    |    node_clear_state(N_MEMORY)
    |    kcompactd_stop() / kswapd_stop()
    |    node_notify(NODE_REMOVED_LAST_MEMORY, ...)
    |
    +-- memory_notify(MEM_OFFLINE, ...)
    +-- remove_pfn_range_from_zone()    // 收缩 zone span
```

下线失败时的清理路径（第 2082-2095 行）：

```c
failed_removal_isolated:
    undo_isolate_page_range(start_pfn, end_pfn);  // 恢复 pageblock 迁移类型
    memory_notify(MEM_CANCEL_OFFLINE, &mem_arg);
```

---

## 页面迁移在内存下线中的关键作用

页面迁移是内存下线的核心机制，其原始设计就是为内存热插拔而开发的
（`mm/migrate.c`，第 6-13 行注释：*"Page migration was first developed in
the context of the memory hotplug project."*）。

### scan_movable_pages()

`scan_movable_pages()` 扫描 PFN 范围，查找可迁移的页面
（`mm/memory_hotplug.c`，第 1743-1783 行）：

```c
static int scan_movable_pages(unsigned long start, unsigned long end,
                  unsigned long *movable_pfn)
{
    for_each_valid_pfn(pfn, start, end) {
        page = pfn_to_page(pfn);

        // LRU 页面或有 movable_ops 的页面（balloon 页面）
        if (PageLRU(page) || page_has_movable_ops(page))
            goto found;

        // PageOffline 且引用计数 > 0 的页面：不可移动
        if (PageOffline(page) && page_count(page))
            return -EBUSY;  // 导致下线失败

        // 可迁移的巨页
        if (PageHuge(page) && folio_test_hugetlb_migratable(folio))
            goto found;
    }
    return -ENOENT;  // 未找到可移动页面（全部隔离完成）
}
```

返回值语义：
- `0`：找到可移动页面，`*movable_pfn` 已更新
- `-ENOENT`：范围内无更多可移动页面（下线循环可以退出）
- `-EBUSY`：发现明确不可移动的页面（下线失败）

### do_migrate_range()

`do_migrate_range()` 收集并迁移一个范围内的所有可移动页面
（`mm/memory_hotplug.c`，第 1785-1873 行）：

```c
static void do_migrate_range(unsigned long start_pfn, unsigned long end_pfn)
{
    LIST_HEAD(source);

    // 收集阶段：将所有可迁移 folio 加入 source 链表
    for_each_valid_pfn(pfn, start_pfn, end_pfn) {
        folio = page_folio(pfn_to_page(pfn));
        if (!folio_try_get(folio))
            continue;
        // 处理 HW poison 页面
        // 调用 isolate_folio_to_list() 将 folio 从 LRU 隔离
    }

    if (!list_empty(&source)) {
        // 目标节点：优先选择其他节点，无其他节点时回退到本节点
        nodemask_t nmask = node_states[N_MEMORY];
        struct migration_target_control mtc = {
            .gfp_mask = GFP_KERNEL | __GFP_MOVABLE | __GFP_RETRY_MAYFAIL,
            .reason   = MR_MEMORY_HOTPLUG,
        };
        node_clear(mtc.nid, nmask);

        // 调用核心迁移函数（同步模式）
        ret = migrate_pages(&source, alloc_migration_target, NULL,
            (unsigned long)&mtc, MIGRATE_SYNC, MR_MEMORY_HOTPLUG, NULL);

        if (ret)
            putback_movable_pages(&source);  // 迁移失败则回滚
    }
}
```

### migrate_pages()

`migrate_pages()` 是页面迁移的核心引擎（`mm/migrate.c`，第 2072-2074 行）：

```c
int migrate_pages(struct list_head *from, new_folio_t get_new_folio,
        free_folio_t put_new_folio, unsigned long private,
        enum migrate_mode mode, int reason, unsigned int *ret_succeeded)
```

**参数说明**：
- `from`：待迁移的 folio 链表
- `get_new_folio`：目标页面分配回调（`alloc_migration_target`）
- `mode`：迁移模式（内存热插拔使用 `MIGRATE_SYNC`）
- `reason`：`MR_MEMORY_HOTPLUG`

内部批量迁移通过 `migrate_pages_batch()` 实现（第 1783 行），分为：
1. **unmap 阶段**：批量解除页面映射（TLB flush 合并减少开销）
2. **copy 阶段**：将数据从旧页复制到新页
3. **remap 阶段**：更新页表指向新页

**迁移与 balloon 页面的特殊路径**（`mm/migrate.c`，第 81-97 行）：

```c
static const struct movable_operations *page_movable_ops(struct page *page)
{
    if (PageOffline(page))
        // balloon 页面迁移通过 offline_movable_ops 实现
        // "Only balloon page migration sets PageOffline pages movable."
        return offline_movable_ops;
    if (PageZsmalloc(page))
        return zsmalloc_movable_ops;
    return NULL;
}
```

---

## 内存热移除流程

`remove_memory()` 是内存物理移除的入口（`mm/memory_hotplug.c`，第 2294-2305 行）：

```c
int remove_memory(u64 start, u64 size)
{
    int rc;
    lock_device_hotplug();
    rc = try_remove_memory(start, size);
    unlock_device_hotplug();
    return rc;
}
EXPORT_SYMBOL_GPL(remove_memory);
```

`try_remove_memory()` 内部流程（第 2217-2268 行）：

```
try_remove_memory(start, size)
    |
    +-- walk_memory_blocks()
    |    check_memblock_offlined_cb()   // 确认所有 memory_block 都已 offline
    |
    +-- firmware_map_remove()           // 删除 /sys/firmware/memmap 条目
    |
    +-- mem_hotplug_begin()
    |
    +-- [无 altmap]
    |    remove_memory_block_devices()  // 删除 sysfs 设备节点
    |    arch_remove_memory()           // 解除页表映射，释放 vmemmap
    |        __remove_pages()           // 逐 section 调用 sparse_remove_section()
    |
    +-- [有 altmap（memmap_on_memory 模式）]
    |    remove_memory_blocks_and_altmaps()  // 逐块处理，释放 altmap
    |
    +-- [CONFIG_ARCH_KEEP_MEMBLOCK]
    |    memblock_remove()              // 从 memblock 中删除
    |
    +-- release_mem_region_adjustable() // 释放 iomem 资源
    |
    +-- try_offline_node()              // 若节点无更多内存则下线节点
    |
    +-- mem_hotplug_done()
```

`offline_and_remove_memory()`（第 2359 行）是便捷函数，先下线再移除，
供驱动（如 virtio-mem）使用，内部会记录每个 memory_block 的原始 zone 类型，
下线失败时能准确回滚。

---

## SPARSEMEM 子系统

### 内存模型设计

Linux 支持三种内存模型：FLATMEM、DISCONTIGMEM（已废弃）和 SPARSEMEM。
内存热插拔**强制要求** SPARSEMEM（`mm/Kconfig` 中的约束），因为只有 SPARSEMEM
支持在运行期间动态添加和删除内存段。

```
物理地址空间（稀疏，可能有大量空洞）：
 0          512M       1G         2G         ...    2T
 |----------|          |----------|          ...    |----------|
 section 0              section 2                  section N
 (present)              (present)                  (present，热插拔)

mem_section 数组（SPARSEMEM_EXTREME 下的二级结构）：
 mem_section[0][0..N]    第 0 根（root），每根 = PAGE_SIZE / sizeof(mem_section) 个 section
 mem_section[1][0..N]    第 1 根
 ...

每个 mem_section：
 +---------------------------+
 | section_mem_map           |  编码的 struct page 数组指针 + 低位状态标志
 | usage (subsection bitmap) |  记录哪些子 section 有效（VMEMMAP 子 section 热插拔）
 +---------------------------+
```

**section 大小**（`SECTION_SIZE_BITS`）在 x86_64 上为 27 位，即每个 section
覆盖 128 MB 的物理地址范围，包含 32768 个页面（4KB 页面大小时）。

### sparse_add_section() / sparse_remove_section()

`sparse_add_section()`（`mm/sparse.c`，第 933-966 行）初始化一个新的
mem_section：

```c
int __meminit sparse_add_section(int nid, unsigned long start_pfn,
        unsigned long nr_pages, struct vmem_altmap *altmap,
        struct dev_pagemap *pgmap)
{
    unsigned long section_nr = pfn_to_section_nr(start_pfn);
    struct mem_section *ms;
    struct page *memmap;
    int ret;

    // 初始化 SPARSEMEM_EXTREME 下的二级索引（按需分配 section root）
    ret = sparse_index_init(section_nr, nid);
    if (ret < 0)
        return ret;

    // 分配 vmemmap（struct page 数组）
    // 若有 altmap，则从热插拔内存本身分配（memmap_on_memory 场景）
    memmap = section_activate(nid, start_pfn, nr_pages, altmap, pgmap);

    // 毒化未初始化的 struct page，捕获非法标志组合
    page_init_poison(memmap, sizeof(struct page) * nr_pages);

    ms = __nr_to_section(section_nr);
    set_section_nid(section_nr, nid);
    __section_mark_present(ms, section_nr);  // 设置 SECTION_MARKED_PRESENT 标志
                                             // 同时更新 __highest_present_section_nr
    sparse_init_one_section(ms, section_nr, memmap, ms->usage, 0);

    return 0;
}
```

`__section_mark_present()` 同时维护 `__highest_present_section_nr`
（`mm/sparse.c`，第 164-171 行），用于加速对全部 section 的遍历。

`sparse_remove_section()` 调用 `section_deactivate()` 解除 vmemmap 映射，
释放 `struct page` 数组占用的内存（第 968-977 行）：

```c
void sparse_remove_section(unsigned long pfn, unsigned long nr_pages,
               struct vmem_altmap *altmap)
{
    struct mem_section *ms = __pfn_to_section(pfn);
    if (WARN_ON_ONCE(!valid_section(ms)))
        return;
    section_deactivate(pfn, nr_pages, altmap);
}
```

---

## NUMA 热插拔

### 节点的动态添加

当向一个尚不存在（或已下线）的 NUMA 节点添加内存时，内核必须先初始化该节点：

```
add_memory_resource()
    |
    +-- __try_online_node(nid, false)
    |        if (node_online(nid))
    |            return 0;           // 节点已在线，直接返回
    |        pgdat = hotadd_init_pgdat(nid)
    |            // NODE_DATA(nid) 已预分配，只需初始化内部状态
    |            free_area_init_core_hotplug(pgdat)
    |            build_all_zonelists(pgdat)
    |
    +-- node_set_online(nid)
    +-- register_node(nid)           // 在 sysfs 注册 /sys/devices/system/node/nodeN/
```

`hotadd_init_pgdat()`（第 1253-1275 行）：

```c
static pg_data_t *hotadd_init_pgdat(int nid)
{
    struct pglist_data *pgdat = NODE_DATA(nid);

    /*
     * NODE_DATA is preallocated (free_area_init) but its internal
     * state is not allocated completely. Add missing pieces.
     * Completely offline nodes stay around and they just need
     * reinitialization.
     */
    free_area_init_core_hotplug(pgdat);
    build_all_zonelists(pgdat);

    return pgdat;
}
```

`__try_online_node()` 返回值语义（第 1288-1310 行）：
- `1`：新节点已分配并初始化
- `0`：节点已在线
- `-ENOMEM`：节点无法分配

### 节点的动态移除

`try_offline_node()` 在节点最后一块内存被下线后尝试下线节点
（第 2164-2194 行）：

```c
void try_offline_node(int nid)
{
    // 若节点仍 span 任何页面（尤其 ZONE_DEVICE），不下线
    if (node_spanned_pages(nid))
        return;

    // 若有离线状态的 memory_block 仍链接到该节点，不下线
    // （离线的 memory_block 上线后可以再次使用该节点）
    rc = for_each_memory_block(&nid, check_no_memblock_for_node_cb);
    if (rc)
        return;

    // 若节点仍有 CPU，不下线
    if (check_cpu_on_node(nid))
        return;

    // 所有 memory 和 CPU 都已移除，可以下线节点
    node_set_offline(nid);
    unregister_node(nid);  // 删除 sysfs 节点 /sys/devices/system/node/nodeN/
}
```

---

## ZONE_MOVABLE 与 movable_node 设计

### 设计思想

`ZONE_MOVABLE` 是一个虚拟内存区域（zone），其中只允许分配可移动（movable）
或可回收（reclaimable）的页面。该设计使得这些内存可以在下线时被迁移走，
从而使内存热移除成为可能。

```
物理内存布局（movable_node 场景）：
 +------------------+------------------+--------------------+
 | ZONE_DMA32       | ZONE_NORMAL      | ZONE_MOVABLE       |
 | (不可移除)       | (可能有不可迁移) | (可以完全热移除)    |
 +------------------+------------------+--------------------+
 ^                  ^                  ^
 node 0 早期内存    node 0 早期内存    热插拔内存
                                       （或 kernelcore= 分割）
```

### movable_node 启动参数

通过内核命令行参数 `movable_node` 启用（`mm/memory_hotplug.c`，第 1875-1880 行）：

```c
static int __init cmdline_parse_movable_node(char *p)
{
    movable_node_enabled = true;
    return 0;
}
early_param("movable_node", cmdline_parse_movable_node);
```

当 `movable_node_enabled = true` 时，`default_zone_for_pfn()` 会优先将
新上线的内存分配到 `ZONE_MOVABLE`（`mm/memory_hotplug.c`，第 1025-1047 行）：

```c
static inline struct zone *default_zone_for_pfn(int nid, unsigned long start_pfn,
        unsigned long nr_pages)
{
    // 若范围同时属于 kernel zone 和 movable zone，由 movable_node 决定
    return movable_node_enabled ? movable_zone : kernel_zone;
}
```

`movable_node_enabled` 变量在 `mm/memory_hotplug.c` 第 221 行声明：

```c
bool movable_node_enabled = false;
```

并在 `include/linux/memory_hotplug.h` 第 132-136 行暴露接口：

```c
extern bool movable_node_enabled;
static inline bool movable_node_is_enabled(void)
{
    return movable_node_enabled;
}
```

### auto-movable 在线策略

`auto-movable` 策略（默认未启用）根据 `MOVABLE:KERNEL_EARLY` 比率自动决定
新内存应上线到 `ZONE_MOVABLE` 还是内核 zone
（`mm/memory_hotplug.c`，第 964-1023 行）：

```c
static struct zone *auto_movable_zone_for_pfn(int nid,
                          struct memory_group *group,
                          unsigned long pfn,
                          unsigned long nr_pages)
{
    // auto_movable_ratio 默认为 301（即 MOVABLE 最多是 KERNEL 的 3.01 倍）
    if (!auto_movable_ratio)
        goto kernel_zone;

    // 动态内存组：基于组内当前比率决定
    // 全局检查：movable_pages <= (ratio * kernel_early_pages) / 100
    if (!auto_movable_can_online_movable(NUMA_NO_NODE, group, nr_pages))
        goto kernel_zone;

#ifdef CONFIG_NUMA
    if (auto_movable_numa_aware &&
        !auto_movable_can_online_movable(nid, group, nr_pages))
        goto kernel_zone;
#endif

    return &NODE_DATA(nid)->node_zones[ZONE_MOVABLE];
kernel_zone:
    return default_kernel_zone_for_pfn(nid, pfn, nr_pages);
}
```

相关模块参数（`mm/memory_hotplug.c`，第 165-196 行）：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `memory_hotplug.online_policy` | `contig-zones` | 在线策略 |
| `memory_hotplug.auto_movable_ratio` | `301` | MOVABLE:KERNEL 最大比率（百分比） |
| `memory_hotplug.auto_movable_numa_aware` | `true` | 是否考虑 NUMA 节点级别的比率 |

`zone_for_pfn_range()` 是 online 时选择 zone 的最终决策函数
（第 1049-1063 行）：

```c
struct zone *zone_for_pfn_range(int online_type, int nid,
        struct memory_group *group, unsigned long start_pfn,
        unsigned long nr_pages)
{
    if (online_type == MMOP_ONLINE_KERNEL)
        return default_kernel_zone_for_pfn(nid, start_pfn, nr_pages);

    if (online_type == MMOP_ONLINE_MOVABLE)
        return &NODE_DATA(nid)->node_zones[ZONE_MOVABLE];

    if (online_policy == ONLINE_POLICY_AUTO_MOVABLE)
        return auto_movable_zone_for_pfn(nid, group, start_pfn, nr_pages);

    return default_zone_for_pfn(nid, start_pfn, nr_pages);
}
```

---

## memmap_on_memory 优化

传统热插拔方式中，vmemmap（`struct page` 数组）从已有内存中分配，占用宝贵的
内核内存。`memmap_on_memory` 特性（`CONFIG_MHP_MEMMAP_ON_MEMORY`）改为从热插拔
内存本身的起始部分分配 vmemmap，实现"自托管"。

```
传统方式：
 热插拔内存 128 MiB  ->  全部可用于用户分配
 vmemmap（struct page 数组）从已有内存分配（消耗约 2 MiB）

memmap_on_memory 方式：
 热插拔内存 128 MiB：
 [vmemmap pages (2 MiB)] [剩余 126 MiB 可用]
 vmemmap 从热插拔内存本身的起始分配，不消耗已有内存
```

三种模式（`mm/memory_hotplug.c`，第 45-49 行）：

```c
enum {
    MEMMAP_ON_MEMORY_DISABLE = 0,  // 禁用（默认）
    MEMMAP_ON_MEMORY_ENABLE,       // 启用（需满足 PMD 对齐等约束）
    MEMMAP_ON_MEMORY_FORCE,        // 强制启用（可能浪费少量页面以满足对齐）
};
```

模块参数（第 116 行）：

```c
module_param_cb(memmap_on_memory, &memmap_mode_ops, &memmap_mode, 0444);
MODULE_PARM_DESC(memmap_on_memory, "Enable memmap on memory for memory hotplug\n"
         "With value \"force\" it could result in memory wastage due "
         "to memmap size limitations (Y/N/force)");
```

使能条件（`mhp_supports_memmap_on_memory()`，第 1356-1403 行）：
1. `mhp_memmap_on_memory()` 返回 true（即未禁用）
2. vmemmap 大小按页对齐
3. `memmap_pages` 按 `pageblock_nr_pages` 对齐（正确设置迁移类型）
4. `arch_supports_memmap_on_memory()`：vmemmap 跨越完整的 PMD（默认检查）

---

## sysfs 接口

### 目录结构

```
/sys/devices/system/memory/
    block_size_bytes         # 每个 memory_block 的大小（十六进制字节数）
    auto_online_blocks       # 新内存自动上线策略
                             #   offline/online/online_kernel/online_movable
    crash_hotplug            # 是否支持 crash hotplug（需 CONFIG_CRASH_HOTPLUG）
    probe                    # 写入物理地址以探测/添加内存（CONFIG_ARCH_MEMORY_PROBE）
    soft_offline_page        # 软下线一个页面（内存故障恢复，写入 PFN）
    hard_offline_page        # 强制下线一个页面（含进程终止，写入 PFN）
    memoryN/                 # 第 N 个内存块（N = block_id）
        phys_index           # 起始 section 号（十六进制，8位宽）
        state                # 当前状态，可写
                             #   读：offline/going-offline/online
                             #   写：offline/online/online_kernel/online_movable
        phys_device          # 物理设备号（s390x 专用）
        removable            # 是否可移除（CONFIG_MEMORY_HOTREMOVE 时为 1）
        valid_zones          # 可以上线到的 zone 列表（仅 offline 状态时多项）
```

### state 文件读写

**读取**（`drivers/base/memory.c`，第 179-204 行）：返回当前状态字符串。

**写入**（第 395-432 行）触发实际的上线/下线操作：

```c
static ssize_t state_store(struct device *dev, struct device_attribute *attr,
               const char *buf, size_t count)
{
    const int online_type = mhp_online_type_from_str(buf);
    // ...
    ret = lock_device_hotplug_sysfs();

    switch (online_type) {
    case MMOP_ONLINE_KERNEL:
    case MMOP_ONLINE_MOVABLE:
    case MMOP_ONLINE:
        mem->online_type = online_type;
        ret = device_online(&mem->dev);   // -> memory_subsys_online()
        break;
    case MMOP_OFFLINE:
        ret = device_offline(&mem->dev);  // -> memory_subsys_offline()
        break;
    }
    unlock_device_hotplug();
    return count;
}
```

**示例操作**（用户空间）：

```bash
# 查看内存块大小（128 MiB = 0x8000000）
cat /sys/devices/system/memory/block_size_bytes

# 查看特定内存块状态
cat /sys/devices/system/memory/memory128/state

# 下线内存块
echo offline > /sys/devices/system/memory/memory128/state

# 上线内存块到 ZONE_MOVABLE（热插拔内存推荐）
echo online_movable > /sys/devices/system/memory/memory128/state

# 查看内存块可上线的 zone（在 offline 状态下）
cat /sys/devices/system/memory/memory128/valid_zones

# 配置新热插拔内存自动上线到 ZONE_MOVABLE
echo online_movable > /sys/devices/system/memory/auto_online_blocks
```

### memory_block 的 sysfs 注册

每个 `memory_block` 设备通过 `__add_memory_block()` 注册
（`drivers/base/memory.c`，第 692-703 行）：

```c
static int __add_memory_block(struct memory_block *memory)
{
    memory->dev.bus     = &memory_subsys;  // 总线名 "memory"
    memory->dev.id      = memory->start_section_nr / sections_per_block;
    memory->dev.release = memory_block_release;
    memory->dev.groups  = memory_memblk_attr_groups;  // 属性组
    // device_register() -> 在 /sys/devices/system/memory/memoryN/ 创建目录
}
```

memory_block 使用 XArray 进行 O(1) 查找（`drivers/base/memory.c`，第 70 行）：

```c
static DEFINE_XARRAY(memory_blocks);  // 以 block_id 为键
```

---

## 热插拔通知链

内存热插拔事件通过 `BLOCKING_NOTIFIER_HEAD(memory_chain)` 广播
（`drivers/base/memory.c`，第 78 行），各子系统注册回调以处理状态变化：

```
事件                    接收者（示例）         典型动作
---                     ---------             ----
MEM_GOING_ONLINE    ->  slab, cpuset          准备接收新内存；更新 cpuset 掩码
MEM_ONLINE          ->  HMAT, KSM, memtier   注册新内存到 NUMA 热图；KSM 扫描
MEM_GOING_OFFLINE   ->  slab, vmscan         收缩 slab 缓存；暂停该区域扫描
MEM_OFFLINE         ->  HMAT, memtier        注销内存区域
MEM_CANCEL_ONLINE   ->  各订阅者             回滚 GOING_ONLINE 时的操作
MEM_CANCEL_OFFLINE  ->  各订阅者             回滚 GOING_OFFLINE 时的操作
```

注册方式（`include/linux/memory.h`）：

```c
int register_memory_notifier(struct notifier_block *nb);
void unregister_memory_notifier(struct notifier_block *nb);
```

回调优先级常量（`include/linux/memory.h`，第 114-120 行）：

```c
#define DEFAULT_CALLBACK_PRI  0
#define SLAB_CALLBACK_PRI     1
#define CXL_CALLBACK_PRI      5
#define HMAT_CALLBACK_PRI     6
#define MM_COMPUTE_BATCH_PRI  10
#define CPUSET_CALLBACK_PRI   10
#define MEMTIER_HOTPLUG_PRI   100
#define KSM_CALLBACK_PRI      100
```

优先级数值越高，回调越早被调用。

---

## 内存热插拔与 balloon driver 的关系

### virtio-balloon：传统气球驱动

virtio-balloon 是传统的内存气球机制，实现了 Hypervisor 和虚拟机之间动态内存
调节，但**不使用**内存热插拔子系统，而是直接从 buddy 分配并"隐藏"页面：

**核心结构**（`drivers/virtio/virtio_balloon.c`，第 55-127 行，精简）：

```c
struct virtio_balloon {
    struct virtio_device *vdev;
    struct virtqueue *inflate_vq, *deflate_vq;  // 充气/放气队列
    struct virtqueue *stats_vq, *free_page_vq;  // 统计/空闲页提示队列
    struct balloon_dev_info vb_dev_info;         // 气球页面管理（含页面链表）
    unsigned int num_pages;                      // 已告知 Host 的气球页数
    __virtio32 pfns[VIRTIO_BALLOON_ARRAY_PFNS_MAX]; // PFN 数组（批量传输）
    struct mutex balloon_lock;
    // ...
};
```

**充气（inflate）**：Hypervisor 要求虚拟机减少内存使用
（`fill_balloon()`，第 242-288 行）：

```c
static unsigned int fill_balloon(struct virtio_balloon *vb, size_t num)
{
    for (num_pfns = 0; num_pfns < num; num_pfns += VIRTIO_BALLOON_PAGES_PER_PAGE) {
        page = balloon_page_alloc();  // 从 buddy 分配页面
        balloon_page_enqueue(&vb->vb_dev_info, page);  // 加入气球
        set_page_pfns(vb, vb->pfns + vb->num_pfns, page);
    }
    tell_host(vb, vb->inflate_vq);  // 通知 Host 这些 PFN 可供 Host 使用
}
```

**放气（deflate）**：Hypervisor 归还内存给虚拟机
（`leak_balloon()`，第 301-336 行）：

```c
static unsigned int leak_balloon(struct virtio_balloon *vb, size_t num)
{
    page = balloon_page_dequeue(vb_dev_info);  // 从气球取出页面
    // 将页面归还给 buddy
    release_pages_balloon(vb, &pages);
    tell_host(vb, vb->deflate_vq);  // 通知 Host 释放这些 PFN
}
```

**气球页面与内存下线的关系**：气球中的页面标记为 `PageOffline`，
且通过 `movable_ops` 机制支持迁移（`mm/migrate.c`，第 90-92 行）：

```c
if (PageOffline(page))
    // "Only balloon page migration sets PageOffline pages movable."
    return offline_movable_ops;
```

这意味着在内存下线时，`scan_movable_pages()` 能识别气球页面为可迁移，
`do_migrate_range()` 会通过 `offline_movable_ops` 将其迁移，从而允许内存
下线成功。

### virtio-mem：现代内存热插拔驱动

virtio-mem 是一种更先进的内存热插拔驱动，它**直接使用**内存热插拔子系统
（`drivers/virtio/virtio_mem.c`），比 virtio-balloon 提供更精细的控制：

**核心结构**（第 102-167 行，精简）：

```c
struct virtio_mem {
    struct virtio_device *vdev;
    uint64_t addr;                // 内存区域起始物理地址
    uint64_t region_size;         // 最大区域大小
    uint64_t plugged_size;        // 已插入（hot-added）大小
    uint64_t requested_size;      // Host 请求的大小
    uint64_t device_block_size;   // 与 Host 通信的粒度
    int nid;                      // NUMA 节点 ID
    int mgid;                     // memory_group ID（用于 auto-movable 策略）
    bool in_sbm;                  // Sub-Block Mode（精细）vs Block Mode（粗粒度）
    // SBM：以子块粒度管理（可到 2KB 粒度）
    // BBM：以大块粒度管理（通常 >= memory_block_size_bytes）
};
```

**添加内存**（`virtio_mem_add_memory()`，第 656-667 行）：

```c
rc = add_memory_driver_managed(vm->mgid, addr, size, vm->resource_name,
                               MHP_MERGE_RESOURCE | MHP_NID_IS_MGID);
```

`MHP_NID_IS_MGID` 标志告知内核第一个参数是 memory_group ID 而非 node ID，
从而将 virtio-mem 的内存与特定内存组关联，支持 `auto-movable` 策略的
精确计算。

**virtio-mem 自定义上线回调**（第 280 行）：

```c
static void virtio_mem_online_page_cb(struct page *page, unsigned int order);
```

通过 `set_online_page_callback()` 注册自定义回调（`mm/memory_hotplug.c`，
第 613-630 行），在页面上线时执行特定初始化：

```c
int set_online_page_callback(online_page_callback_t callback)
{
    // 只允许在 generic_online_page 为当前回调时才能替换（单一注册）
    if (online_page_callback == generic_online_page) {
        online_page_callback = callback;
        rc = 0;
    }
}
EXPORT_SYMBOL_GPL(set_online_page_callback);
```

**virtio-balloon vs virtio-mem 对比**：

```
特性              virtio-balloon          virtio-mem
------            --------------          ----------
内核机制          直接操作 buddy          内存热插拔子系统
粒度              单个页面（4KB）          子块（2KB）到大块（MiB 级别）
性能              低（逐页操作）           高（批量热插拔，减少锁竞争）
NUMA 感知         有限                    完整支持（memory_group）
内存 cgroup 感知  否                      是（通过热插拔子系统）
迁移兼容性        依赖 movable_ops        原生支持（内存可标记为 ZONE_MOVABLE）
OOM 行为          放气可缓解 OOM           热插拔不直接影响 OOM
适用场景          简单弹性伸缩             生产级虚拟机内存热插拔
```

---

## 并发控制与锁机制

内存热插拔涉及多个锁，按获取顺序如下：

```
lock_device_hotplug()           // 全局设备热插拔互斥锁（序列化 sysfs 操作）
    |
    +-- mem_hotplug_begin()     // percpu rwsem（写者，排除所有读者）
    |    cpus_read_lock()       //   + CPU 热插拔读锁（防止 CPU 热插拔并发）
    |
    |   [执行热插拔操作]
    |   zone->span_seqlock      // seqlock，写端：修改 zone_start_pfn/spanned_pages
    |   pgdat->node_size_lock   // spinlock irqsave，修改 pgdat 大小字段
    |
    +-- mem_hotplug_done()
    |
unlock_device_hotplug()
```

**读端保护**：任何需要稳定访问在线内存列表的代码应使用：

```c
get_online_mems();     // percpu_down_read(&mem_hotplug_lock)
// ... 访问在线内存相关数据 ...
put_online_mems();     // percpu_up_read(&mem_hotplug_lock)
```

**online_page_callback_lock**（`mm/memory_hotplug.c`，第 207 行）：
互斥锁，序列化 `set_online_page_callback()` / `restore_online_page_callback()`。

**zone->lock**（spinlock）：保护 `free_area` 和 `nr_isolate_pageblock`，
在 `online_pages()` 和 `offline_pages()` 中更新隔离 pageblock 计数时持有。

---

## ACPI 内存热插拔

ACPI（Advanced Configuration and Power Interface）内存热插拔是物理服务器上
实现热插拔的标准机制，驱动位于 `drivers/acpi/acpi_memhotplug.c`。

### ACPI 内存设备标识

ACPI 内存热插拔设备由特定的 HID 标识（`drivers/acpi/acpi_memhotplug.c`，
第 21-24 行）：

```c
#define ACPI_MEMORY_DEVICE_CLASS    "memory"
#define ACPI_MEMORY_DEVICE_HID      "PNP0C80"        // ACPI 内存热插拔设备的标准 HID
#define ACPI_MEMORY_DEVICE_NAME     "Hotplug Mem Device"
```

`PNP0C80` 是 ACPI 规范中定义的内存模块设备 ID。固件通过 ACPI 命名空间中
具有该 HID 的设备对象来描述可热插拔内存，Linux ACPI 扫描子系统在启动时
和热插拔事件发生时识别这些设备。

ACPI 内存扫描处理器注册（第 36-43 行）：

```c
static struct acpi_scan_handler memory_device_handler = {
    .ids    = memory_device_ids,    // 匹配 PNP0C80
    .attach = acpi_memory_device_add,
    .detach = acpi_memory_device_remove,
    .hotplug = {
        .enabled = true,            // 支持运行时热插拔
    },
};
```

### _STA 与 _CRS 方法

ACPI 内存热插拔的两个关键方法：

**_STA（Status）**：返回设备当前状态（第 125-143 行）：

```c
static int acpi_memory_check_device(struct acpi_memory_device *mem_device)
{
    unsigned long long current_status;

    // 执行 _STA 控制方法，获取设备状态位掩码
    if (ACPI_FAILURE(acpi_evaluate_integer(mem_device->device->handle,
                                           METHOD_NAME__STA, NULL,
                                           &current_status)))
        return -ENODEV;

    // 检查三个关键位：Present + Enabled + Functioning
    if (!((current_status & ACPI_STA_DEVICE_PRESENT)
          && (current_status & ACPI_STA_DEVICE_ENABLED)
          && (current_status & ACPI_STA_DEVICE_FUNCTIONING)))
        return -ENODEV;

    return 0;
}
```

_STA 返回的位掩码含义：
```
Bit 0: Device is present
Bit 1: Device is enabled and decoding resources
Bit 2: Device should be shown in UI
Bit 3: Device is functioning properly
Bit 4: Battery present (for battery devices)
```

**_CRS（Current Resource Settings）**：返回内存设备的物理地址范围
（第 60-95 行）：

```c
static acpi_status
acpi_memory_get_resource(struct acpi_resource *resource, void *context)
{
    struct acpi_memory_device *mem_device = context;
    struct acpi_resource_address64 address64;

    // 将 ACPI 资源转换为 64 位地址格式
    status = acpi_resource_to_address64(resource, &address64);
    if (ACPI_FAILURE(status) ||
        (address64.resource_type != ACPI_MEMORY_RANGE))
        return AE_OK;

    // 合并相邻的内存范围（缓存属性和写保护属性相同时）
    list_for_each_entry(info, &mem_device->res_list, list) {
        if ((info->caching == address64.info.mem.caching) &&
            (info->write_protect == address64.info.mem.write_protect) &&
            (info->start_addr + info->length == address64.address.minimum)) {
            info->length += address64.address.address_length;
            return AE_OK;
        }
    }

    // 新建 acpi_memory_info 节点加入链表
    new->caching = address64.info.mem.caching;
    new->write_protect = address64.info.mem.write_protect;
    new->start_addr = address64.address.minimum;
    new->length = address64.address.address_length;
    // ...
}
```

`acpi_memory_info` 结构（第 45-52 行）：

```c
struct acpi_memory_info {
    struct list_head list;
    u64 start_addr;         // 内存范围起始物理地址
    u64 length;             // 内存范围长度
    unsigned short caching; // 缓存属性（回写/直写/不可缓存）
    unsigned short write_protect; // 读写属性
    unsigned int enabled:1; // 是否已通过 add_memory() 添加到内核
};
```

### ACPI 热插拔通知流程

当用户热插一根 DIMM 时，BIOS/固件通过 ACPI 通知机制告知操作系统：

```
[硬件事件：DIMM 插入]
        |
        v
BIOS/固件生成 ACPI 通知
        |
        v
acpi_bus_notify()              // drivers/acpi/bus.c:568
    ACPI_NOTIFY_BUS_CHECK      // 0x00：总线拓扑可能改变
    ACPI_NOTIFY_DEVICE_CHECK   // 0x01：设备状态改变
        |
        v
acpi_scan_bus_check()          // 重新扫描 ACPI 命名空间
        |
        v
acpi_memory_device_add()       // 内存设备驱动的 attach 回调
        |
        +-- acpi_memory_get_device_resources()  // 读取 _CRS，获取物理地址范围
        |
        +-- acpi_memory_check_device()          // 检查 _STA 状态
        |
        +-- acpi_memory_enable_device()
                |
                +-- memory_group_register_static(node, max_pages)
                |        // 为该 DIMM 创建静态 memory_group
                |
                +-- 对每个 acpi_memory_info：
                |    __add_memory(mgid, info->start_addr, info->length,
                |                 MHP_NID_IS_MGID | MHP_MEMMAP_ON_MEMORY)
                |
                +-- acpi_bind_memory_blocks()   // 绑定 ACPI 设备到 memory_block
```

内存添加完成后，`auto_online_blocks` sysfs 文件中配置的在线类型决定
内存是否自动上线以及上线到哪个 zone。

### _OSC 协议

`_OSC`（Operating System Capabilities）是 ACPI 中 OS 和固件就功能控制权进行
协商的机制，位于 `drivers/acpi/bus.c`：

```c
// _OSC 调用序列（drivers/acpi/bus.c, 第 189-282 行）：

// 1. 查询阶段：带 OSC_QUERY_ENABLE 调用
acpi_run_osc(handle, &context);
    // 发送 UUID + 修订号 + 能力位图
    // UUID 标识功能集（如 PCI hotplug = {33DB4D5B-1FF7-401C-9657-7441C03DD766}）

// 2. 请求阶段：不带 OSC_QUERY_ENABLE 调用
// 仅请求上一步返回中固件允许的功能
```

对内存热插拔而言，相关的 `_OSC` UUID 是平台级 UUID
（`{0811B06E-4A27-44F9-8D60-3CBBC22E7B48}`），OS 通过 `_OSC` 告知固件：
"我支持内存热插拔，请让我来控制"。固件返回实际授权的控制能力位掩码。

典型的 ACPI 内存热插拔配置流程（`drivers/acpi/bus.c`，第 345-406 行）：

```c
static acpi_status acpi_bus_osc_negotiate_platform_control(void)
{
    // First pass: query what the platform supports
    capbuf[OSC_QUERY_DWORD] = OSC_QUERY_ENABLE;
    acpi_run_osc(osc_sb_hw_signature_uuid.b, &context);

    // Second pass: request what we need (filtered by platform support)
    capbuf[OSC_QUERY_DWORD] = 0;  // No query bit
    acpi_evaluate_object(handle, "_OSC", &input, &output);
}
```

---

## 稀疏内存子节热插拔

### mem_section_usage 与子节位图

`mem_section_usage` 结构提供了比 section 更细粒度的管理能力
（`include/linux/mmzone.h`，第 1904-1913 行）：

```c
struct mem_section_usage {
#ifdef CONFIG_SPARSEMEM_VMEMMAP
    DECLARE_BITMAP(subsection_map, SUBSECTIONS_PER_SECTION);
#endif
    /* See declaration of similar field in struct zone */
    unsigned long pageblock_flags[0];
};
```

子节（subsection）的大小由 `PAGES_PER_SUBSECTION` 定义
（`include/linux/mmzone.h`，第 1892-1893 行）：

```c
#define PAGES_PER_SUBSECTION  (1UL << PFN_SUBSECTION_SHIFT)
#define PAGE_SUBSECTION_MASK  (~(PAGES_PER_SUBSECTION-1))
```

在 x86_64 上 `PFN_SUBSECTION_SHIFT = 21`，即每个子节覆盖 2MB 物理内存。
一个 section（128MB）包含 64 个子节（subsection）。

`subsection_map_index()` 将 PFN 转换为子节位图索引
（`include/linux/mmzone.h`，第 2119-2121 行）：

```c
static inline int subsection_map_index(unsigned long pfn)
{
    return (pfn & ~(PAGE_SECTION_MASK)) / PAGES_PER_SUBSECTION;
}
```

子节位图操作（`include/linux/mmzone.h`，第 2125-2150 行）：

```c
// 检查某 PFN 是否在有效的子节中
static inline int pfn_section_valid(struct mem_section *ms, unsigned long pfn)
{
    int idx = subsection_map_index(pfn);
    struct mem_section_usage *usage = READ_ONCE(ms->usage);
    return usage ? test_bit(idx, usage->subsection_map) : 0;
}

// 找到下一个有效的子节边界（用于 for_each_valid_pfn 迭代）
static inline int subsection_valid(struct mem_section *ms, unsigned long *pfn)
{
    struct mem_section_usage *usage = READ_ONCE(ms->usage);
    int idx = subsection_map_index(*pfn);
    // ...
    bit = find_next_bit(usage->subsection_map, SUBSECTIONS_PER_SECTION, idx);
    *pfn = (*pfn & PAGE_SECTION_MASK) + (bit * PAGES_PER_SUBSECTION);
}
```

### 子节粒度热插拔的意义

```
一个 section（128MB）中的子节布局示例：

subsection:  [0][1][2][3][4][5] ... [63]
             2MB 2MB 2MB ...

位图状态：
             [1][1][0][0][1][1]       1=有效，0=空洞或未分配

仅在 CONFIG_SPARSEMEM_VMEMMAP 下，内存热插拔可以以
PAGES_PER_SUBSECTION (2MB) 为粒度操作，而不需要整个 section。
这对 ZONE_DEVICE（设备内存）的精细管理尤为重要。
```

在 `__add_pages()` 中（`mm/memory_hotplug.c`，第 389-431 行），
当 pfn 不是 section 对齐时，允许以子节粒度操作：

```c
// pfn 不必是 PAGES_PER_SECTION 对齐，但必须是 PAGES_PER_SUBSECTION 对齐
if (IS_ALIGNED(pfn, PAGES_PER_SECTION) && IS_ALIGNED(nr_pages, PAGES_PER_SECTION))
    // 整 section 操作：直接调用 sparse_add_section()
else
    // 子节操作：通过 sparse_add_section() 的子节路径，只更新 subsection_map
```

`sparse_add_section()` 在子节热插拔模式下（`mm/sparse.c`，第 179-186 行）：

```c
void subsection_mask_set(unsigned long *map, unsigned long pfn,
        unsigned long nr_pages)
{
    int idx = subsection_map_index(pfn);
    int end = subsection_map_index(pfn + nr_pages - 1);
    bitmap_set(map, idx, end - idx + 1);
}
```

---

## ZONE_MOVABLE 深度设计

### 启动时的 ZONE_MOVABLE 划分

`ZONE_MOVABLE` 的物理地址范围在启动时由 `find_zone_movable_pfns_for_nodes()`
确定（`mm/mm_init.c`，第 357-400 行）。触发条件是内核命令行参数：

- `kernelcore=N`：保留 N 字节用于不可移动分配，其余分配给 ZONE_MOVABLE
- `movablecore=N`：指定 N 字节用于 ZONE_MOVABLE，其余给内核
- `kernelcore=mirror`：将镜像内存设置为内核区域，非镜像内存设置为 MOVABLE
- `movable_node`：整个 NUMA 节点可以成为 MOVABLE（热插拔专用节点）

`movable_zone` 全局变量记录 ZONE_MOVABLE 实际从哪个物理 zone 取页面
（`mm/mm_init.c`，第 335-349 行）：

```c
static void __init find_usable_zone_for_movable(void)
{
    int zone_index;
    // 找到最高的已填充 zone（x86 通常是 ZONE_NORMAL）
    for (zone_index = MAX_NR_ZONES - 1; zone_index >= 0; zone_index--) {
        if (zone_index == ZONE_MOVABLE)
            continue;
        if (arch_zone_highest_possible_pfn[zone_index] >
                arch_zone_lowest_possible_pfn[zone_index])
            break;
    }
    movable_zone = zone_index;  // 全局变量，供 default_zone_for_pfn() 使用
}
```

### movable_zone 全局变量

`movable_zone`（`include/linux/page-flags.h`，第 308 行）：

```c
/* movable_zone is the "real" zone pages in ZONE_MOVABLE are taken from */
extern int movable_zone;
```

该变量在以下场景使用：
1. `default_zone_for_pfn()`：确定热插拔内存对应的真实 zone
2. `pfn_zone_is_movable()`：判断 PFN 是否属于可移动区域
3. `zone_allows_reclaim()`：判断 zone 回收规则

**kernelcore 与 movablecore 命令行参数解析**（`mm/mm_init.c`，第 285-307 行）：

```c
static int __init cmdline_parse_kernelcore(char *p)
{
    if (parse_option_str(p, "mirror")) {
        mirrored_kernelcore = true;   // 镜像内存模式
        return 0;
    }
    return cmdline_parse_core(p, &required_kernelcore,
                              &required_kernelcore_percent);
}
early_param("kernelcore", cmdline_parse_kernelcore);

static int __init cmdline_parse_movablecore(char *p)
{
    return cmdline_parse_core(p, &required_movablecore,
                              &required_movablecore_percent);
}
early_param("movablecore", cmdline_parse_movablecore);
```

`mirrored_kernelcore` 模式（`mm/memblock.c`，第 1053 行）：将内存控制器
镜像（UEFI 标记为 AddressRangeReserved）的内存设置为内核区域，非镜像内存
设置为 ZONE_MOVABLE，提供基于硬件冗余的内存可靠性。

---

## virtio-mem 深度分析

### SBM（Sub-Block Mode）

SBM 是 virtio-mem 的精细管理模式，一个 Linux memory block 由多个子块（SB）
构成（`drivers/virtio/virtio_mem.c`，第 44-62 行注释）：

```
SBM 内存块布局（假设 128MB 块，4MB 子块）：

memory block（128MB）：
+-----+-----+-----+-----+-----+-----+ ... +-----+
| SB0 | SB1 | SB2 | SB3 | SB4 | SB5 |     | SB31|
| 4MB | 4MB | 4MB | 4MB | 4MB | 4MB | ... | 4MB |
+-----+-----+-----+-----+-----+-----+ ... +-----+
  [1]   [1]   [0]   [0]   [1]   [1]         [1]
  ^ plugged    ^ unplugged

[1] = plugged (bit set in sbm.sb_states bitmap)
[0] = unplugged
```

SBM 内存块状态机（`drivers/virtio/virtio_mem.c`，第 67-85 行）：

```c
enum virtio_mem_sbm_mb_state {
    VIRTIO_MEM_SBM_MB_UNUSED = 0,       // 未使用，未添加到 Linux
    VIRTIO_MEM_SBM_MB_PLUGGED,          // 部分插入，未添加（add_memory 失败）
    VIRTIO_MEM_SBM_MB_OFFLINE,          // 完全插入，已添加，offline 状态
    VIRTIO_MEM_SBM_MB_OFFLINE_PARTIAL,  // 部分插入，已添加，offline 状态
    VIRTIO_MEM_SBM_MB_KERNEL,           // 完全插入，已添加，online 到内核 zone
    VIRTIO_MEM_SBM_MB_KERNEL_PARTIAL,   // 部分插入，已添加，online 到内核 zone
    VIRTIO_MEM_SBM_MB_MOVABLE,          // 完全插入，已添加，online 到 ZONE_MOVABLE
    VIRTIO_MEM_SBM_MB_MOVABLE_PARTIAL,  // 部分插入，已添加，online 到 ZONE_MOVABLE
    VIRTIO_MEM_SBM_MB_COUNT
};
```

SBM 状态管理通过两个位图（`drivers/virtio/virtio_mem.c`，第 182-204 行）：
- `sbm.mb_states`：每字节记录一个 memory block 的状态（vmalloc 分配）
- `sbm.sb_states`：每位记录一个子块的 plugged/unplugged 状态（vmalloc 分配）

```
内存占用分析：
  128MiB 内存块大小时：
  - sbm.mb_states：512GiB 内存 = 4096 个 memory block，占 1 page（4KB）
  - sbm.sb_states（4MiB 子块）：128GiB 内存 = 32768 个子块，占 1 page（4KB）
```

### BBM（Big Block Mode）

BBM 适用于设备块大小大于或等于 memory block 大小的场景
（`drivers/virtio/virtio_mem.c`，第 87-100 行）：

```c
enum virtio_mem_bbm_bb_state {
    VIRTIO_MEM_BBM_BB_UNUSED = 0,       // 未使用
    VIRTIO_MEM_BBM_BB_PLUGGED,          // 已插入，未添加
    VIRTIO_MEM_BBM_BB_ADDED,            // 已插入并添加到 Linux
    VIRTIO_MEM_BBM_BB_FAKE_OFFLINE,     // 所有 online 部分已 fake-offline，准备移除
    VIRTIO_MEM_BBM_BB_COUNT
};
```

SBM vs BBM 的自动选择逻辑（`drivers/virtio/virtio_mem.c`，模块参数）：

```c
static bool force_bbm;               // 强制使用 BBM
module_param(force_bbm, bool, 0444);

static unsigned long bbm_block_size; // 手动指定 BBM 块大小
module_param(bbm_block_size, ulong, 0444);

// 自动选择：device_block_size >= memory_block_size_bytes() 时使用 BBM
// 否则使用 SBM（更精细的管理）
```

### virtio-mem 与 online_page 回调

virtio-mem 注册全局 `online_page_callback` 以控制页面上线行为
（`drivers/virtio/virtio_mem.c`，第 293-306 行）：

```c
static int register_virtio_mem_device(struct virtio_mem *vm)
{
    int rc = 0;
    mutex_lock(&virtio_mem_mutex);
    // 第一个 virtio-mem 设备注册全局回调
    if (list_empty(&virtio_mem_devices))
        rc = set_online_page_callback(&virtio_mem_online_page_cb);
    if (!rc)
        list_add_rcu(&vm->next, &virtio_mem_devices);
    mutex_unlock(&virtio_mem_mutex);
    return rc;
}
```

多个 virtio-mem 设备共享同一个回调，通过 RCU 链表迭代：

```c
static void virtio_mem_online_page_cb(struct page *page, unsigned int order)
{
    // RCU 读端保护：遍历所有 virtio-mem 设备
    rcu_read_lock();
    list_for_each_entry_rcu(vm, &virtio_mem_devices, next) {
        // 找到该页面所属的 virtio-mem 设备
        if (page_to_pfn(page) >= vm->addr >> PAGE_SHIFT &&
            page_to_pfn(page) < (vm->addr + vm->region_size) >> PAGE_SHIFT) {
            // 调用设备特定的上线处理
            // SBM 模式：只上线已 plugged 的子块，跳过 unplugged 子块
            break;
        }
    }
    rcu_read_unlock();
    // 将页面放入 buddy（仅针对 plugged 的子块）
    generic_online_page(page, order);
}
```

### fake-offline 机制

BBM 模式下的内存拔出需要一个特殊的 "fake-offline" 中间状态
（`drivers/virtio/virtio_mem.c`，第 281-285 行）：

```c
static void virtio_mem_fake_offline_going_offline(unsigned long pfn,
                                                  unsigned long nr_pages);
static void virtio_mem_fake_offline_cancel_offline(unsigned long pfn,
                                                   unsigned long nr_pages);
```

**fake-offline 流程**：

```
BBM 内存拔出流程：

1. virtio-mem 请求 Host 拔出某 big block
   |
2. [MEM_GOING_OFFLINE 通知]
   virtio_mem_memory_notifier()
       virtio_mem_fake_offline_going_offline(pfn, nr_pages)
           // 将该范围内的 online 页面标记为 PageOffline
           // 使 scan_movable_pages() 认为它们是气球页面（可迁移）
   |
3. offline_pages() 通过 do_migrate_range() 迁移这些 "fake offline" 页面
   |
4. 成功 offline 后，virtio-mem 调用 offline_and_remove_memory()
   |
5. [MEM_OFFLINE 通知] 或 [MEM_CANCEL_OFFLINE 通知（失败时）]
   virtio_mem_fake_offline_cancel_offline(pfn, nr_pages)
       // 失败时恢复 PageOffline 标记
```

这使得 BBM 模式下即使内存处于 ZONE_NORMAL（非 ZONE_MOVABLE）也能被迁移拔出，
因为 `scan_movable_pages()` 会识别 `PageOffline + page_count > 0` 的页面
为可处理（通过 movable_ops）。

---

## 内存下线失败场景与调试

### 不可移动页面类型

内存下线失败最常见的原因是存在不可移动页面。按可处理性分类：

```
可移动页面（下线可成功）：
+--------------------+-------------------------------------------+
| 页面类型           | 处理方式                                  |
+--------------------+-------------------------------------------+
| LRU 匿名页         | 迁移到其他内存                            |
| LRU 文件缓存页     | 迁移或者丢弃（若未修改）                  |
| balloon 页面       | 通过 movable_ops (offline_movable_ops) 迁移 |
| 可迁移 HugeTLB 页  | dissolve 分解为普通页后迁移               |
| ZONE_DEVICE 页     | 通过 pgmap->ops->migrate_to_ram() 迁移    |
+--------------------+-------------------------------------------+

不可移动页面（导致下线失败）：
+--------------------+-------------------------------------------+
| 页面类型           | 失败原因                                  |
+--------------------+-------------------------------------------+
| PageOffline 且引用 | PageOffline 但 refcount > 0，明确不可移动 |
| 内核静态映射页     | 内核代码/数据段，无法迁移                 |
| DMA 锁定页         | 设备 DMA 操作中，不能移动                 |
| 锁定巨页           | 通过 mlock() 锁定，拒绝迁移               |
| CMA 页面           | CMA 区域中的非迁移分配                    |
+--------------------+-------------------------------------------+
```

`scan_movable_pages()` 遇到 `PageOffline + refcount > 0` 时直接返回 `-EBUSY`，
导致下线循环立刻终止（`mm/memory_hotplug.c`，第 1758-1762 行）：

```c
if (PageOffline(page) && page_count(page))
    return -EBUSY;  // "unmovable page" - 下线失败
```

### 下线失败的调试方法

**方法 1：查看内核日志**

```bash
# 下线失败时内核会打印原因
dmesg | grep "memory offlining"
# 输出示例：
# memory offlining [mem 0x200000000-0x27fffffff] failed due to unmovable page
```

**方法 2：检查 removable 属性**

```bash
cat /sys/devices/system/memory/memory128/removable
# 0：当前不可移除（存在不可移动页面）
# 1：当前可以移除
```

`removable` 属性的实现（`drivers/base/memory.c`，第 234-262 行）通过
`has_unmovable_pages()` 扫描整个内存块，检查是否存在不可移动页面。

**方法 3：使用 mem_offline_kernfs_debug**（需要 debugfs）

```bash
# 挂载 debugfs
mount -t debugfs none /sys/kernel/debug

# 查看详细的下线失败信息（若内核支持）
cat /sys/kernel/debug/memory_hotplug/offline_failures
```

**方法 4：使用 compaction 辅助下线**

内存碎片化是下线失败的常见原因。通过触发内存压缩可以辅助下线：

```bash
# 先触发内存压缩
echo 1 > /proc/sys/vm/compact_memory

# 然后再次尝试下线
echo offline > /sys/devices/system/memory/memory128/state
```

---

## 内存热插拔与内存故障

当热插拔内存中存在硬件故障（ECC 错误、内存位翻转等）时，内存故障子系统
与热插拔子系统协同工作。

**硬件中毒计数**（`include/linux/memory.h`，第 88-91 行）：

```c
#if defined(CONFIG_MEMORY_FAILURE) && defined(CONFIG_MEMORY_HOTPLUG)
    atomic_long_t nr_hwpoison;   // 该 memory_block 中的 hwpoison 页面数
#endif
```

**带毒内存块的上线保护**（`drivers/base/memory.c`，第 232-233 行）：

```c
static int memory_block_online(struct memory_block *mem)
{
    // 若存在 hwpoison 页面，拒绝上线
    if (memblk_nr_poison(mem))
        return -EHWPOISON;
    // ...
}
```

**soft offline 与 hard offline**（通过 sysfs）：

```bash
# 软下线单个页面（允许迁移，不终止进程）
# 写入页面的 PFN（物理帧号）
echo 0x12345 > /sys/devices/system/memory/soft_offline_page

# 硬下线单个页面（可能终止使用该页面的进程）
echo 0x12345 > /sys/devices/system/memory/hard_offline_page
```

软下线通过 `soft_offline_page()` 实现（`mm/memory-failure.c`），将页面迁移
后标记为 `PageHWPoison`，防止被再次分配。硬下线通过 `memory_failure()` 实现，
可能终止使用该页面的进程（发送 SIGBUS）。

**内存故障与热插拔的交互**：

```
内存故障（ECC 报告不可纠正错误）
    |
    v
memory_failure()               // mm/memory-failure.c
    |
    +-- 标记 PageHWPoison
    +-- 迁移使用该页面的进程
    +-- 通知 memory_block.nr_hwpoison++
    |
    v
用户态检测 nr_hwpoison > 阈值
    |
    v
echo offline > state           // 下线包含故障页的 memory_block
    |
    v
memory_block_offline()
    offline_pages()
    // HWPoison 页面通过特殊路径处理（跳过迁移，直接标记 offline）
    |
    v
remove_memory()                // 物理移除有故障的内存
```

---

## offline_and_remove_memory() 完整实现分析

`offline_and_remove_memory()` 是 virtio-mem 等驱动使用的便捷函数，
实现了带有自动回滚的原子性下线+移除操作（`mm/memory_hotplug.c`，第 2359-2414 行）：

```c
int offline_and_remove_memory(u64 start, u64 size)
{
    const unsigned long mb_count = size / memory_block_size_bytes();
    uint8_t *online_types, *tmp;
    int rc;

    // 1. 分配记录每个 memory_block 原始 zone 类型的数组
    //    初始化为 MMOP_OFFLINE（表示原本就是离线状态）
    online_types = kmalloc_array(mb_count, sizeof(*online_types), GFP_KERNEL);
    memset(online_types, MMOP_OFFLINE, mb_count);

    lock_device_hotplug();

    // 2. 尝试逐块下线，记录每块下线前的 zone 类型
    tmp = online_types;
    rc = walk_memory_blocks(start, size, &tmp, try_offline_memory_block);
    //    try_offline_memory_block() 会根据页面所在 zone 设置 online_types[i]：
    //    - 若页面在 ZONE_MOVABLE，记录 MMOP_ONLINE_MOVABLE
    //    - 否则记录 MMOP_ONLINE_KERNEL

    // 3. 全部下线成功后，执行物理移除
    if (!rc) {
        rc = try_remove_memory(start, size);
    }

    // 4. 任何步骤失败：按记录的类型重新上线已下线的块（回滚）
    if (rc) {
        tmp = online_types;
        walk_memory_blocks(start, size, &tmp, try_reonline_memory_block);
        // try_reonline_memory_block() 会用记录的 online_type 重新上线
        // 跳过原本就是 MMOP_OFFLINE 的块
    }

    unlock_device_hotplug();
    kfree(online_types);
    return rc;
}
```

这种设计的关键是**记录原始 zone 类型**：若部分下线成功但后续失败，
回滚时能将已下线的块恢复到正确的 zone（而不是错误地全部上线到 ZONE_NORMAL）。

---

## vmemmap 虚拟内存映射的生命周期

### vmemmap 内存分配

`vmemmap_alloc_block_buf()` 是 vmemmap 页面分配的核心函数
（`mm/sparse-vmemmap.c`，第 87-99 行）：

```c
void * __meminit vmemmap_alloc_block_buf(unsigned long size, int node,
                                         struct vmem_altmap *altmap)
{
    void *ptr;

    // 优先使用 altmap（memmap_on_memory 场景）
    if (altmap)
        return altmap_alloc_block_buf(size, altmap);

    // 尝试从 sparse_buffer 分配（批量分配缓冲区，减少碎片）
    ptr = sparse_buffer_alloc(size);
    if (!ptr)
        // 回退到通用页面分配
        ptr = vmemmap_alloc_block(size, node);
    return ptr;
}
```

`vmemmap_alloc_block()` 在 slab 可用时使用页面分配器，启动阶段使用
`memblock` 分配（`mm/sparse-vmemmap.c`，第 59-81 行）：

```c
void * __meminit vmemmap_alloc_block(unsigned long size, int node)
{
    if (slab_is_available()) {
        // 运行时热插拔：从 buddy 分配
        gfp_t gfp_mask = GFP_KERNEL|__GFP_RETRY_MAYFAIL|__GFP_NOWARN;
        int order = get_order(size);
        struct page *page = alloc_pages_node(node, gfp_mask, order);
        if (page)
            return page_address(page);
        // 失败时打印 warn_alloc 但继续
    } else {
        // 启动时：从 memblock 分配
        return __earlyonly_bootmem_alloc(node, size, size, __pa(MAX_DMA_ADDRESS));
    }
}
```

### altmap 替代分配器

`struct vmem_altmap` 是 memmap_on_memory 功能的核心数据结构，代表从热插拔
内存本身分配的 vmemmap 备用空间（`include/linux/mmzone.h`）：

```c
struct vmem_altmap {
    unsigned long base_pfn;     // 热插拔内存块的起始 PFN
    const unsigned long end_pfn;// 热插拔内存块的结束 PFN
    unsigned long reserve;      // 从起始处保留的页面数（用于其他用途）
    unsigned long free;         // 可供 vmemmap 使用的剩余页面数
    unsigned long align;        // 对齐要求（页面数）
    unsigned long alloc;        // 已分配的页面数
};
```

altmap 的分配过程在 `altmap_alloc_block_buf()` 中：

```c
static void * __meminit altmap_alloc_block_buf(unsigned long size,
                                               struct vmem_altmap *altmap)
{
    unsigned long pfn, nr_pfns = PHYS_PFN(size);
    void *ptr;

    // 从 altmap->free 指向的位置分配 nr_pfns 个页面
    pfn = altmap->base_pfn + altmap->reserve + altmap->alloc;
    altmap->alloc += nr_pfns;

    // 减少可用空间计数
    if (altmap->alloc > altmap->free)
        return NULL;  // altmap 空间不足

    ptr = __va(PFN_PHYS(pfn));
    return ptr;
}
```

vmemmap 生命周期总结：

```
热插拔添加阶段：
  add_memory()
    arch_add_memory()
      __add_pages()
        sparse_add_section()
          section_activate()
            vmemmap_populate()          // 建立 vmemmap 虚拟映射
              vmemmap_alloc_block_buf() // 分配 struct page 数组空间
                [有 altmap] altmap_alloc_block_buf()  // 从热插拔内存本身分配
                [无 altmap] vmemmap_alloc_block()     // 从已有内存分配

热插拔移除阶段：
  arch_remove_memory()
    __remove_pages()
      sparse_remove_section()
        section_deactivate()
          vmemmap_free()               // 解除 vmemmap 映射
            vmemmap_remap_free()       // 释放 struct page 数组空间
              [有 altmap] 归还给 altmap
              [无 altmap] free_pages() // 归还给 buddy
```

---

## 热插拔内存的 pageblock 管理

`pageblock` 是 buddy 分配器管理页面迁移类型的基本单元，大小为
`pageblock_nr_pages`（通常等于 `HUGETLB_PAGE_ORDER` 对应的巨页大小）。

**pageblock 迁移类型与热插拔的关系**（`mm/memory_hotplug.c`，第 748-787 行）：

```c
void move_pfn_range_to_zone(struct zone *zone, unsigned long start_pfn,
                              unsigned long nr_pages,
                              struct vmem_altmap *altmap, int migratetype,
                              bool isolate_pageblock)
{
    // ...
    // 初始化 memmap，所有 pageblock 设置为指定的迁移类型
    // 热插拔路径：MIGRATE_MOVABLE（支持内存热移除）
    // memmap_on_memory vmemmap 路径：MIGRATE_UNMOVABLE
    memmap_init_range(nr_pages, nid, zone_idx(zone), start_pfn, 0,
                     MEMINIT_HOTPLUG, altmap, migratetype,
                     isolate_pageblock);
}
```

热插拔内存上线时，pageblock 的迁移类型设置为 `MIGRATE_MOVABLE`，
这是允许内存热移除的前提条件。

**隔离 pageblock 计数器**（`zone->nr_isolate_pageblock`）：

```
上线时：
  zone->nr_isolate_pageblock += nr_pages / pageblock_nr_pages
  // 所有 pageblock 初始为隔离状态，防止分配

上线完成后：
  undo_isolate_page_range()
  // 解除隔离，pageblock 恢复 MIGRATE_MOVABLE，可以被分配

下线时：
  start_isolate_page_range()  // 重新标记为 MIGRATE_ISOLATE
  // 触发碎片整理，迁移走 pageblock 中的页面

下线完成或失败：
  zone->nr_isolate_pageblock -= nr_pages / pageblock_nr_pages
  undo_isolate_page_range()  // 失败时恢复
```

这个计数器被 `__acct_reclaim_pvmw()` 等函数用于判断是否需要跳过
正在下线的内存区域，避免在下线过程中分配这些页面导致竞争。

---

## 主要源码文件索引

| 文件 | 功能 | 关键行号 |
|------|------|---------|
| `mm/memory_hotplug.c` | 核心实现：add/remove/online/offline | 全文约 2415 行 |
| `include/linux/memory_hotplug.h` | 接口定义：函数声明、`mhp_t` 标志 | 全文 322 行 |
| `include/linux/memory.h` | `memory_block`、`memory_group` 结构体 | 第 51-105 行 |
| `include/linux/mmzone.h` | `mem_section`、`zone`、`pglist_data` | 第 1892-2150 行 |
| `mm/sparse.c` | SPARSEMEM：section 初始化与销毁 | 第 933-977 行 |
| `mm/sparse-vmemmap.c` | vmemmap 虚拟内存映射管理 | 全文 607 行 |
| `mm/migrate.c` | 页面迁移引擎 `migrate_pages()` | 第 2047-2150 行 |
| `mm/mm_init.c` | kernelcore/movablecore/ZONE_MOVABLE 初始化 | 第 240-400 行 |
| `drivers/base/memory.c` | sysfs 接口：memory_block 设备驱动 | 全文约 900 行 |
| `drivers/acpi/acpi_memhotplug.c` | ACPI 内存热插拔驱动 | 全文 371 行 |
| `drivers/virtio/virtio_balloon.c` | virtio 气球驱动 | 第 55-340 行 |
| `drivers/virtio/virtio_mem.c` | virtio-mem 内存热插拔驱动 | 全文 3156 行 |

**关键函数速查**：

| 函数 | 文件 | 行号 | 说明 |
|------|------|------|------|
| `add_memory()` | `mm/memory_hotplug.c` | 1614 | 添加内存的公开入口 |
| `add_memory_resource()` | `mm/memory_hotplug.c` | 1491 | 内存添加核心逻辑 |
| `add_memory_driver_managed()` | `mm/memory_hotplug.c` | 1647 | 驱动管理内存的添加 |
| `__add_pages()` | `mm/memory_hotplug.c` | 389 | 初始化 SPARSEMEM section |
| `online_pages()` | `mm/memory_hotplug.c` | 1144 | 将内存加入 buddy allocator |
| `offline_pages()` | `mm/memory_hotplug.c` | 1894 | 从 buddy 移除内存 |
| `remove_memory()` | `mm/memory_hotplug.c` | 2294 | 物理移除内存的公开入口 |
| `offline_and_remove_memory()` | `mm/memory_hotplug.c` | 2359 | 下线并移除的便捷函数 |
| `try_offline_node()` | `mm/memory_hotplug.c` | 2164 | 下线空节点 |
| `do_migrate_range()` | `mm/memory_hotplug.c` | 1785 | 迁移内存下线范围内的页面 |
| `scan_movable_pages()` | `mm/memory_hotplug.c` | 1743 | 扫描可迁移页面 |
| `zone_for_pfn_range()` | `mm/memory_hotplug.c` | 1049 | 确定目标 zone |
| `move_pfn_range_to_zone()` | `mm/memory_hotplug.c` | 748 | 关联 PFN 范围与 zone，初始化 pageblock |
| `mhp_supports_memmap_on_memory()` | `mm/memory_hotplug.c` | 1356 | 检查是否支持 memmap_on_memory |
| `migrate_pages()` | `mm/migrate.c` | 2072 | 页面迁移核心引擎 |
| `sparse_add_section()` | `mm/sparse.c` | 933 | 添加 SPARSEMEM section |
| `sparse_remove_section()` | `mm/sparse.c` | 968 | 移除 SPARSEMEM section |
| `sparse_index_init()` | `mm/sparse.c` | 82 | 初始化 SPARSEMEM_EXTREME 二级索引 |
| `vmemmap_alloc_block_buf()` | `mm/sparse-vmemmap.c` | 87 | vmemmap 页面分配 |
| `memory_block_online()` | `drivers/base/memory.c` | 224 | sysfs 触发的上线入口 |
| `memory_block_offline()` | `drivers/base/memory.c` | 280 | sysfs 触发的下线入口 |
| `memory_notify()` | `drivers/base/memory.c` | 207 | 发送热插拔通知 |
| `acpi_memory_device_add()` | `drivers/acpi/acpi_memhotplug.c` | 284 | ACPI 内存设备驱动 attach |
| `acpi_memory_enable_device()` | `drivers/acpi/acpi_memhotplug.c` | 170 | ACPI 内存启用（调用 add_memory） |
| `virtio_mem_add_memory()` | `drivers/virtio/virtio_mem.c` | 636 | virtio-mem 添加内存 |
| `virtio_mem_offline_and_remove_memory()` | `drivers/virtio/virtio_mem.c` | 740 | virtio-mem 下线并移除内存 |
| `register_virtio_mem_device()` | `drivers/virtio/virtio_mem.c` | 293 | virtio-mem 注册 online_page 回调 |
| `find_zone_movable_pfns_for_nodes()` | `mm/mm_init.c` | 357 | 启动时计算 ZONE_MOVABLE 范围 |
| `find_usable_zone_for_movable()` | `mm/mm_init.c` | 335 | 确定 movable_zone 全局变量 |

---

*由 Claude Code 分析生成*

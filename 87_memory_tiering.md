# Linux 内核内存分层机制深度分析：DRAM / CXL / PMEM

> 内核版本参考：Linux mainline（基于 commit 8a30aeb0d 附近）
> 核心源文件：`mm/memory-tiers.c`、`mm/migrate.c`、`mm/vmscan.c`、`drivers/dax/kmem.c`、`drivers/cxl/core/region.c`

---

## 目录

1. [背景：为什么需要内存分层](#1-背景为什么需要内存分层)
2. [核心数据结构](#2-核心数据结构)
3. [抽象距离（Abstract Distance）模型](#3-抽象距离abstract-distance模型)
4. [分层注册流程](#4-分层注册流程)
5. [NUMA 节点与内存层级的绑定](#5-numa-节点与内存层级的绑定)
6. [热页迁移机制：demote 与 promote](#6-热页迁移机制demote-与-promote)
7. [demotion_enabled 与 migration_target_nodes 逻辑](#7-demotion_enabled-与-migration_target_nodes-逻辑)
8. [CXL 内存通过 DAX kmem 驱动接入分层](#8-cxl-内存通过-dax-kmem-驱动接入分层)
9. [与 AutoNUMA 的交互](#9-与-autonuma-的交互)
10. [与 Swap 的交互](#10-与-swap-的交互)
11. [sysfs 接口与可观测性](#11-sysfs-接口与可观测性)
12. [整体调用链汇总](#12-整体调用链汇总)
13. [NUMA 节点状态：N_MEMORY 与 N_NORMAL_MEMORY 的区别](#13-numa-节点状态n_memory-与-n_normal_memory-的区别)
14. [ACPI HMAT：硬件内存属性表与 adistance 的桥梁](#14-acpi-hmatacpi-hmat硬件内存属性表与-adistance-的桥梁)
15. [促进/降级的速率限制与热度阈值](#15-促进降级的速率限制与热度阈值)
16. [CXL Type 3 设备深度解析](#16-cxl-type-3-设备深度解析)
17. [内存分层与 MGLRU（Multi-Gen LRU）的协作](#17-内存分层与-mglrumulti-gen-lru的协作)
18. [内存策略（mempolicy）与分层感知](#18-内存策略mempolicy与分层感知)
19. [memcg cgroup 接口与内存层级控制](#19-memcg-cgroup-接口与内存层级控制)
20. [DAMON 与内存分层的协作](#20-damon-与内存分层的协作)
21. [MHP_MEMMAP_ON_MEMORY：慢速内存自托管 page 结构体](#21-mhp_memmap_on_memory慢速内存自托管-page-结构体)
22. [内存热插拔生命周期管理](#22-内存热插拔生命周期管理)
23. [实际部署案例与调优建议](#23-实际部署案例与调优建议)
24. [常见问题与陷阱分析](#24-常见问题与陷阱分析)
25. [内核配置选项速查](#25-内核配置选项速查)

---

## 1. 背景：为什么需要内存分层

### 1.1 现代服务器的存储层次演变

传统服务器的内存层次相对简单：CPU 高速缓存（L1/L2/L3）之下就是 DRAM，DRAM 之下是磁盘。但随着硬件技术的发展，在 DRAM 和磁盘之间出现了多种新型内存设备，形成了更复杂的层次结构：

```
+---------------------------+
|   CPU Cores               |
|  +------+ +------+        |
|  | L1/L2| | L1/L2|        |
|  +--+---+ +--+---+        |
|     |         |           |
|  +--+---------+--+        |
|  |     L3 Cache  |        |
|  +-------+-------+        |
+----------|-----------------+
           |
+----------v-----------------+    <-- Tier 0 (最快，可选)
|   HBM / On-package DRAM    |    带宽：1+ TB/s，延迟：~10ns
+----------|-----------------+
           |
+----------v-----------------+    <-- Tier 1 (标准 DRAM)
|   Local DRAM (DDR5/DDR4)   |    带宽：~50-100 GB/s，延迟：~70ns
+----------|-----------------+
           |
+----------v-----------------+    <-- Tier 2 (扩展内存)
|   CXL Memory / PMEM        |    带宽：~20-40 GB/s，延迟：~200-300ns
+----------|-----------------+
           |
+----------v-----------------+    <-- Tier 3 (持久化存储)
|   NVMe SSD / Optane        |    延迟：~10us+
+----------------------------+
```

### 1.2 三类新型内存设备

**DRAM（Dynamic Random-Access Memory）**
传统 DDR4/DDR5，连接在本地内存控制器上，访问延迟约 70-100ns，带宽约 50-100 GB/s。被内核视为"顶层（top-tier）"内存。

**CXL 内存（Compute Express Link Memory）**
CXL（Compute Express Link）是基于 PCIe 物理层的开放标准互连协议，支持 CPU 通过 CXL.mem 协议访问附加的内存扩展设备（Type-3 设备）。CXL 内存的典型延迟约为 200-300ns（相比本地 DRAM 高约 3-4 倍），带宽受 PCIe 总线限制约为 20-40 GB/s。CXL 内存对操作系统表现为一个独立的 NUMA 节点，无 CPU。

**PMEM（Persistent Memory，持久内存）**
以 Intel Optane DCPMM 为代表，挂在内存总线上，兼具持久化和字节寻址能力。在 App Direct 模式下作为 DAX 存储设备使用；在 MemMode / fsdax / devdax 模式下可作为内存扩展使用。延迟约 200-400ns，写延迟更高。

### 1.3 内核面临的挑战

在多层内存环境下，内核面临三个核心问题：

1. **如何识别各 NUMA 节点的内存性能等级**，从而在页面分配时优先选择"更快"的节点？
2. **如何将"热"页（频繁访问的页）保持在高速层**，将"冷"页（很少访问的页）降级（demote）到低速层？
3. **如何在内存压力下判断是 demote 到慢速层还是直接 swap 到磁盘**？

Linux 内核从 5.18 版本开始引入正式的内存分层（Memory Tiering）框架，系统性地解决上述问题。

---

## 2. 核心数据结构

### 2.1 `memory_tier` 结构体

`mm/memory-tiers.c:13`

```c
struct memory_tier {
    /* hierarchy of memory tiers */
    struct list_head list;
    /* list of all memory types part of this tier */
    struct list_head memory_types;
    /*
     * start value of abstract distance. memory tier maps
     * an abstract distance range,
     * adistance_start .. adistance_start + MEMTIER_CHUNK_SIZE
     */
    int adistance_start;
    struct device dev;
    /* All the nodes that are part of all the lower memory tiers. */
    nodemask_t lower_tier_mask;
};
```

`memory_tier` 是内存分层框架中的**层级容器**，关键字段解析：

- `list`：将所有 tier 串成一个全局链表 `memory_tiers`（`mm/memory-tiers.c:39`），**按 `adistance_start` 从小到大排列**（adistance 越小 = 速度越快 = 层级越高）。
- `memory_types`：该 tier 包含的所有 `memory_dev_type` 实例列表。
- `adistance_start`：该 tier 覆盖的抽象距离范围起点，范围为 `[adistance_start, adistance_start + MEMTIER_CHUNK_SIZE)`。
- `dev`：注册到 sysfs 下的设备对象，路径为 `/sys/bus/memory_tiering/devices/memory_tierN/`。
- `lower_tier_mask`：**所有比本层慢的 NUMA 节点的掩码**，用于 demotion 时的备选目标集合。

### 2.2 `memory_dev_type` 结构体

`include/linux/memory-tiers.h:24`

```c
struct memory_dev_type {
    /* list of memory types that are part of same tier as this type */
    struct list_head tier_sibling;
    /* list of memory types that are managed by one driver */
    struct list_head list;
    /* abstract distance for this specific memory type */
    int adistance;
    /* Nodes of same abstract distance */
    nodemask_t nodes;
    struct kref kref;
};
```

`memory_dev_type` 是**设备/驱动层与分层框架的接口层**：

- `tier_sibling`：挂入所属 `memory_tier->memory_types` 链表的节点。
- `list`：挂入驱动私有 `memory_types` 链表（如 `kmem_memory_types`）的节点。
- `adistance`：该内存类型的抽象距离值，决定其所在 tier。
- `nodes`：拥有此 `memory_dev_type` 的所有 NUMA 节点集合。
- `kref`：引用计数，通过 `alloc_memory_type` / `put_memory_type` 管理生命周期。

### 2.3 `demotion_nodes` 结构体

`mm/memory-tiers.c:29`

```c
struct demotion_nodes {
    nodemask_t preferred;
};
```

这是一个极简的结构体，每个 NUMA 节点对应一个 `demotion_nodes` 实例，`preferred` 字段存储该节点的**首选降级目标节点集合**（同等距离的目标节点可以有多个，降级时随机选择）。

全局数组 `node_demotion[MAX_NUMNODES]`（`mm/memory-tiers.c:131`）在 `CONFIG_MIGRATION` 启用时分配。

### 2.4 `node_memory_type_map` 与全局状态

`mm/memory-tiers.c:33`

```c
struct node_memory_type_map {
    struct memory_dev_type *memtype;
    int map_count;
};

static struct node_memory_type_map node_memory_types[MAX_NUMNODES];
```

`node_memory_types` 是每个 NUMA 节点到其 `memory_dev_type` 的映射表。`map_count` 记录有多少个设备实例绑定了此节点，实现引用计数语义——只有 `map_count` 降为 0 时才真正释放 `memtype`。

### 2.5 `pglist_data` 中的 `memtier` 字段

`include/linux/mmzone.h:1516`

```c
#ifdef CONFIG_NUMA
    struct memory_tier __rcu *memtier;
#endif
```

每个 NUMA 节点的 `pg_data_t`（即 `pglist_data`）都有一个 RCU 保护的指针指向其所属的 `memory_tier`。这是**快速路径查询节点所在层级的入口**，在页面回收和迁移的热路径中频繁使用。

### 2.6 `access_coordinate` 性能参数结构

`include/linux/node.h:29`

```c
struct access_coordinate {
    unsigned int read_bandwidth;   /* MB/s */
    unsigned int write_bandwidth;  /* MB/s */
    unsigned int read_latency;     /* ns */
    unsigned int write_latency;    /* ns */
};
```

用于描述内存节点的实测性能指标，是计算**抽象距离（adistance）**的基础数据，由 ACPI HMAT（Heterogeneous Memory Attribute Table）、CXL 固件或其他平台固件提供。

`include/linux/node.h:42` 中还定义了访问类型枚举：

```c
enum access_coordinate_class {
    ACCESS_COORDINATE_LOCAL,  /* 目标节点与最近 initiator 节点间的性能 */
    ACCESS_COORDINATE_CPU,    /* 目标节点与最近 CPU 节点间的性能 */
    ACCESS_COORDINATE_MAX
};
```

在计算 adistance 时使用 `ACCESS_COORDINATE_CPU`，因为内核关心的是 CPU 访问该内存的实际性能，而非最近 initiator 的访问性能。

### 2.7 `pglist_data` 中的 NUMA 均衡字段

`include/linux/mmzone.h:1479`

```c
#ifdef CONFIG_NUMA_BALANCING
    unsigned int nbp_rl_start;         /* promote 速率限制周期起始时间(ms) */
    unsigned long nbp_rl_nr_cand;      /* 周期起始时的候选 promote 页数 */
    unsigned int nbp_threshold;        /* 热度阈值(ms)，动态调整 */
    unsigned int nbp_th_start;         /* 阈值调整周期起始时间(ms) */
    unsigned long nbp_th_nr_cand;      /* 阈值调整周期起始时的候选页数 */
#endif
```

这些字段存储每个 NUMA 节点的 promote 速率限制状态，用于防止 promote 操作过于频繁影响应用延迟。

---

## 3. 抽象距离（Abstract Distance）模型

### 3.1 设计理念

内核并不直接使用延迟/带宽数值来比较内存节点的快慢，而是引入了**抽象距离（Abstract Distance，adistance）**这一中间层：

- adistance 值**越小**，表示该内存**越快**（层级越高）
- adistance 值**越大**，表示该内存**越慢**（层级越低）

这样设计的好处是：可以将异构的延迟/带宽指标归一化为一个可比较的标量，同时允许厂商通过注册算法来自定义计算逻辑。

### 3.2 DRAM 的基准 adistance

`include/linux/memory-tiers.h:13-21`

```c
#define MEMTIER_CHUNK_BITS    7
#define MEMTIER_CHUNK_SIZE    (1 << MEMTIER_CHUNK_BITS)   /* = 128 */
#define MEMTIER_ADISTANCE_DRAM    ((4L * MEMTIER_CHUNK_SIZE) + (MEMTIER_CHUNK_SIZE >> 1))
```

计算得 `MEMTIER_ADISTANCE_DRAM = 4 * 128 + 64 = 576`。

将基准值设为 576 而非 512（即 `4 * CHUNK_SIZE`）是刻意留出了半个 chunk 的余量（64），使得比标准 DRAM 略快的设备（如 HBM）可以落在同一个 tier chunk（[512, 640)）中，与 DRAM 归入同一层级。

```
adistance 示意图：

0     128    256    384    512    576    640    768   ...  2880(DRAM*5)
|------|------|------|------|------|------|------|----  ...  ------|
       Tier N  ...         |-- DRAM tier chunk [512,640) --|
              <HBM区域>         ^DRAM基准值(576)
```

### 3.3 adistance 计算公式

`mm/memory-tiers.c:815`

```c
*adist = MEMTIER_ADISTANCE_DRAM *
    (perf->read_latency + perf->write_latency) /
    (default_dram_perf.read_latency + default_dram_perf.write_latency) *
    (default_dram_perf.read_bandwidth + default_dram_perf.write_bandwidth) /
    (perf->read_bandwidth + perf->write_bandwidth);
```

公式含义：**adistance 与延迟成正比，与带宽成反比**。一个延迟是 DRAM 2 倍、带宽是 DRAM 1/2 的设备，其 adistance 将是 DRAM 的 4 倍（约 2304）。

这个函数 `mt_perf_to_adistance()` 在 `mm/memory-tiers.c:795` 实现，是 CXL 驱动和其他平台驱动将实测性能转换为层级信息的关键接口。

`mt_perf_to_adistance` 在以下条件下会返回错误，导致使用 fallback 的默认 adistance：

- `default_dram_perf_error == true`：默认 DRAM 节点性能不一致（误差超过 10%）
- `default_dram_perf_ref_nid == NUMA_NO_NODE`：尚未有任何节点设置 DRAM 基准
- 输入参数的延迟或带宽之和为 0

### 3.4 adistance 算法注册机制

内核使用 blocking notifier chain 允许多个算法提供者注册：

`mm/memory-tiers.c:134`

```c
static BLOCKING_NOTIFIER_HEAD(mt_adistance_algorithms);
```

算法提供者通过 `register_mt_adistance_algorithm(nb)`（`mm/memory-tiers.c:847`）注册回调，在 `mt_calc_adistance(node, adist)`（`mm/memory-tiers.c:875`）被调用时，按优先级顺序执行各算法：

```c
int mt_calc_adistance(int node, int *adist)
{
    return blocking_notifier_call_chain(&mt_adistance_algorithms, node, adist);
}
```

回调函数若能提供结果，返回 `NOTIFY_STOP`，阻止后续算法继续执行。这允许多个驱动（CXL、ACPI HMAT、自定义平台代码）并存，且高优先级算法可以覆盖低优先级算法的结果。

目前已注册的算法提供者及其优先级（数值越大越优先）：

| 提供者 | 优先级 | 注册位置 |
|--------|--------|---------|
| ACPI HMAT | 100 | `drivers/acpi/numa/hmat.c:1000` |
| CXL Region | 100 | `drivers/cxl/core/region.c:4221` |

两者优先级相同，但通常 CXL 驱动通过 `region_nid` 过滤，只为其管理的节点返回 `NOTIFY_STOP`，HMAT 驱动也类似，互不干扰。

### 3.5 DAX kmem 的默认 adistance

`drivers/dax/kmem.c:24`

```c
#define MEMTIER_DEFAULT_DAX_ADISTANCE    (MEMTIER_ADISTANCE_DRAM * 5)
```

`MEMTIER_DEFAULT_DAX_ADISTANCE = 576 * 5 = 2880`。这是当平台固件没有提供实测性能数据时的保守默认值，确保 DAX 设备（PMEM 或 CXL 内存）被放入比 DRAM 低得多的层级，不会意外被当作顶层内存。

### 3.6 默认 DRAM 性能一致性检查

`mm/memory-tiers.c:746`

内核在多个 DRAM 节点上线时，会校验它们的性能数据一致性：

```c
int mt_set_default_dram_perf(int nid, struct access_coordinate *perf,
                             const char *source)
{
    // ...
    if (abs(perf->read_latency - default_dram_perf.read_latency) * 10 >
        default_dram_perf.read_latency || ...)  {
        // 误差超过 10% 时，禁用基于性能的 adistance 算法
        default_dram_perf_error = true;
        return -EINVAL;
    }
    return 0;
}
```

这是一个重要的保护机制：NUMA 系统中如果本地 DRAM 和远端 DRAM 的延迟差异超过 10%，则整个基于 HMAT/CDAT 的 adistance 算法被禁用，所有节点退回默认 DRAM adistance（576）。这避免了在 NUMA 距离本身已经很大时，错误地将远端 DRAM 节点放入低速 tier。

---

## 4. 分层注册流程

### 4.1 子系统初始化

`mm/memory-tiers.c:906`

内核通过 `subsys_initcall(memory_tier_init)` 在启动早期初始化分层框架：

```c
static int __init memory_tier_init(void)
{
    ret = subsys_virtual_register(&memory_tier_subsys, NULL);   // 注册 sysfs 总线
    node_demotion = kzalloc_objs(struct demotion_nodes, nr_node_ids); // 分配 demotion 数组
    default_dram_type = mt_find_alloc_memory_type(MEMTIER_ADISTANCE_DRAM,
                                                  &default_memory_types); // 创建默认 DRAM 类型
    nodes_and(default_dram_nodes, node_states[N_MEMORY], node_states[N_CPU]); // 记录有 CPU 的内存节点
    hotplug_node_notifier(memtier_hotplug_callback, MEMTIER_HOTPLUG_PRI); // 注册热插拔回调
    return 0;
}
```

此时只是框架初始化，**还没有将任何 NUMA 节点绑定到具体层级**。

### 4.2 `alloc_memory_type`：创建内存类型描述符

`mm/memory-tiers.c:624`

```c
struct memory_dev_type *alloc_memory_type(int adistance)
{
    struct memory_dev_type *memtype;

    memtype = kmalloc_obj(*memtype);
    if (!memtype)
        return ERR_PTR(-ENOMEM);

    memtype->adistance = adistance;
    INIT_LIST_HEAD(&memtype->tier_sibling);
    memtype->nodes  = NODE_MASK_NONE;
    kref_init(&memtype->kref);
    return memtype;
}
EXPORT_SYMBOL_GPL(alloc_memory_type);
```

这是设备驱动调用的第一步：分配并初始化一个 `memory_dev_type`，此时它还没有关联任何 NUMA 节点，也没有挂入任何 tier。

### 4.3 `init_node_memory_type`：将节点与内存类型绑定

`mm/memory-tiers.c:646`

```c
void init_node_memory_type(int node, struct memory_dev_type *memtype)
{
    mutex_lock(&memory_tier_lock);
    __init_node_memory_type(node, memtype);
    mutex_unlock(&memory_tier_lock);
}
EXPORT_SYMBOL_GPL(init_node_memory_type);
```

内部实现 `__init_node_memory_type`（`mm/memory-tiers.c:524`）：

```c
static inline void __init_node_memory_type(int node, struct memory_dev_type *memtype)
{
    if (!node_memory_types[node].memtype)
        node_memory_types[node].memtype = memtype;

    if (node_memory_types[node].memtype == memtype) {
        if (!node_memory_types[node].map_count++)
            kref_get(&memtype->kref);  // 首次绑定时获取引用
    }
}
```

`map_count` 允许同一 NUMA 节点有多个设备实例（如多个 PMEM namespace）都绑定到同一 `memory_dev_type`，只要 adistance 相同。

### 4.4 `find_create_memory_tier`：查找或创建 tier

`mm/memory-tiers.c:197`

这是框架的核心函数。当一个 `memory_dev_type` 需要挂入 tier 时被调用：

```c
static struct memory_tier *find_create_memory_tier(struct memory_dev_type *memtype)
{
    int adistance = memtype->adistance;
    adistance = round_down(adistance, memtier_adistance_chunk_size); // 对齐到 CHUNK_SIZE

    // 1. 检查 memtype 是否已在某个 tier 中
    if (!list_empty(&memtype->tier_sibling)) { ... }

    // 2. 在现有 tier 链表中寻找 adistance 匹配的 tier
    list_for_each_entry(memtier, &memory_tiers, list) {
        if (adistance == memtier->adistance_start) {
            goto link_memtype;  // 找到了，直接挂入
        } else if (adistance < memtier->adistance_start) {
            found_slot = true;
            break;              // 找到插入位置
        }
    }

    // 3. 没有匹配的 tier，创建新的
    new_memtier = kzalloc_obj(struct memory_tier);
    new_memtier->adistance_start = adistance;
    // 按 adistance 从小到大插入链表
    if (found_slot)
        list_add_tail(&new_memtier->list, &memtier->list);
    else
        list_add_tail(&new_memtier->list, &memory_tiers);

    // 4. 注册到 sysfs
    new_memtier->dev.id = adistance >> MEMTIER_CHUNK_BITS;
    device_register(&new_memtier->dev);

link_memtype:
    list_add(&memtype->tier_sibling, &memtier->memory_types);
    return memtier;
}
```

关键点：`adistance` 在挂入 tier 前被 `round_down` 到 `MEMTIER_CHUNK_SIZE`（128）的整数倍。因此 adistance 在 `[512, 640)` 范围内的内存（包含 DRAM 基准值 576 和略快的 HBM）都会落入同一个 tier（`adistance_start = 512`）。

### 4.5 `memory_tier_late_init`：批量初始化所有节点

`mm/memory-tiers.c:707`

```c
static int __init memory_tier_late_init(void)
{
    get_online_mems();
    guard(mutex)(&memory_tier_lock);

    for_each_node_state(nid, N_MEMORY) {
        if (node_memory_types[nid].memtype)  // 已被驱动初始化，跳过
            continue;
        memtier = set_node_memory_tier(nid);  // 对未初始化的节点自动分配 tier
    }

    establish_demotion_targets();  // 计算所有节点的降级目标
    put_online_mems();
    return 0;
}
late_initcall(memory_tier_late_init);
```

使用 `late_initcall` 而非 `subsys_initcall` 的原因：需要等待固件驱动（ACPI HMAT、CXL 驱动等）注册完 adistance 算法后，才能正确计算各节点的 tier 归属。

### 4.6 完整注册流程图

```
系统启动流程：

subsys_initcall                late_initcall
     |                              |
memory_tier_init()          memory_tier_late_init()
     |                              |
register sysfs bus          for_each_node N_MEMORY
alloc node_demotion[]               |
create default_dram_type    set_node_memory_tier(nid)
register hotplug cb                 |
                            mt_calc_adistance(nid, &adist)
                                    |  (调用注册的算法回调)
                                    |
                            find/alloc memory_dev_type
                                    |
                            __init_node_memory_type(nid, mtype)
                                    |
                            find_create_memory_tier(mtype)
                                    |
                            rcu_assign_pointer(pgdat->memtier, tier)
                                    |
                            establish_demotion_targets()

设备驱动主动注册流程（以 CXL/PMEM 为例）：

driver_probe()
     |
alloc_memory_type(adistance)
     |
init_node_memory_type(node, mtype)
     |
(late_initcall 阶段结束前，节点已有 memtype，
 late_initcall 会跳过该节点，但会在
 establish_demotion_targets() 中考虑它)
```

---

## 5. NUMA 节点与内存层级的绑定

### 5.1 `set_node_memory_tier`：为节点分配 tier

`mm/memory-tiers.c:542`

```c
static struct memory_tier *set_node_memory_tier(int node)
{
    struct memory_tier *memtier;
    struct memory_dev_type *memtype = default_dram_type;
    int adist = MEMTIER_ADISTANCE_DRAM;
    pg_data_t *pgdat = NODE_DATA(node);

    if (!node_state(node, N_MEMORY))
        return ERR_PTR(-EINVAL);

    mt_calc_adistance(node, &adist);  // 调用算法链，可能修改 adist

    if (!node_memory_types[node].memtype) {
        // 没有驱动预先绑定，根据 adist 查找或创建 memory_dev_type
        memtype = mt_find_alloc_memory_type(adist, &default_memory_types);
        if (IS_ERR(memtype)) {
            memtype = default_dram_type;  // 降级回 DRAM 类型
        }
    }

    __init_node_memory_type(node, memtype);

    memtype = node_memory_types[node].memtype;
    node_set(node, memtype->nodes);             // 将节点加入 memtype 的节点集
    memtier = find_create_memory_tier(memtype); // 查找/创建对应 tier
    if (!IS_ERR(memtier))
        rcu_assign_pointer(pgdat->memtier, memtier); // RCU 安全地更新节点的 tier 指针
    return memtier;
}
```

### 5.2 热插拔支持

`mm/memory-tiers.c:881`

内核通过 `memtier_hotplug_callback` 处理 NUMA 节点的动态添加/删除：

```c
static int __meminit memtier_hotplug_callback(struct notifier_block *self,
                                              unsigned long action, void *_arg)
{
    switch (action) {
    case NODE_REMOVED_LAST_MEMORY:
        mutex_lock(&memory_tier_lock);
        if (clear_node_memory_tier(nn->nid))
            establish_demotion_targets(); // 重新计算降级目标
        mutex_unlock(&memory_tier_lock);
        break;
    case NODE_ADDED_FIRST_MEMORY:
        mutex_lock(&memory_tier_lock);
        memtier = set_node_memory_tier(nn->nid);
        if (!IS_ERR(memtier))
            establish_demotion_targets(); // 重新计算降级目标
        mutex_unlock(&memory_tier_lock);
        break;
    }
    return notifier_from_errno(0);
}
```

每次热插拔事件后都会重新运行 `establish_demotion_targets()`，确保 demotion 路径反映最新的拓扑。

### 5.3 `node_is_toptier`：判断节点是否为顶层内存

`mm/memory-tiers.c:277`

```c
bool node_is_toptier(int node)
{
    bool toptier;
    pg_data_t *pgdat;
    struct memory_tier *memtier;

    pgdat = NODE_DATA(node);
    rcu_read_lock();
    memtier = rcu_dereference(pgdat->memtier);
    if (!memtier) {
        toptier = true;  // 没有 tier 信息，保守地认为是 top tier
        goto out;
    }
    if (memtier->adistance_start <= top_tier_adistance)
        toptier = true;
    else
        toptier = false;
out:
    rcu_read_unlock();
    return toptier;
}
```

`top_tier_adistance` 在 `establish_demotion_targets()` 中动态计算（`mm/memory-tiers.c:494`）：**含有 CPU 的内存层级**被认定为顶层，其 adistance 上界（`adistance_start + MEMTIER_CHUNK_SIZE - 1`）即为 `top_tier_adistance`。

---

## 6. 热页迁移机制：demote 与 promote

### 6.1 整体设计哲学

内存分层框架的迁移机制遵循如下原则：

```
+------------------------+      内存压力      +------------------------+
|    Top Tier (DRAM)     | ---- demote ----> |  Lower Tier (CXL/PMEM) |
|   热页、活跃页          |                   |   冷页、不活跃页         |
|                        | <--- promote ---- |                        |
+------------------------+  NUMA fault 触发  +------------------------+
```

- **Demote（降级）**：在内存压力下，由 kswapd 或直接回收路径将冷页从高速层迁移到低速层，**避免直接 swap 到磁盘**。
- **Promote（升级）**：通过 AutoNUMA（NUMA Balancing）机制，检测到慢速层上的"热"页后，将其迁移回高速层。

### 6.2 Demote 路径：`shrink_folio_list` 中的 demotion

`mm/vmscan.c:1083`

页面回收的核心函数 `shrink_folio_list()` 在处理每个 folio 时，优先尝试 demotion 而非 swap：

```c
static unsigned int shrink_folio_list(...)
{
    LIST_HEAD(demote_folios);
    bool do_demote_pass;

    do_demote_pass = can_demote(pgdat->node_id, sc, memcg);  // 检查是否可以 demote

retry:
    while (!list_empty(folio_list)) {
        // ... folio 的 dirty/writeback 检查 ...

        if (do_demote_pass &&
            (thp_migration_supported() || !folio_test_large(folio))) {
            list_add(&folio->lru, &demote_folios);  // 加入待降级列表（vmscan.c:1276）
            folio_unlock(folio);
            continue;                               // 跳过 swap，先尝试 demote
        }
        // ... 走 swap 路径 ...
    }

    // 统一处理待降级的 folio
    nr_demoted = demote_folio_list(&demote_folios, pgdat, memcg); // vmscan.c:1576
    nr_reclaimed += nr_demoted;

    if (!list_empty(&demote_folios)) {
        // demote 失败的 folio 放回，在下一轮（do_demote_pass=false）走 swap
        list_splice_init(&demote_folios, folio_list);
        // ...
    }
}
```

注意 `mm/vmscan.c:1601` 处：当第一轮 demote 全部失败后，`do_demote_pass` 被置为 `false`，接下来的重试就会走 swap 路径。这体现了**"优先 demote，不得已才 swap"**的策略。

### 6.3 `demote_folio_list`：实际迁移

`mm/vmscan.c:1021`

```c
static unsigned int demote_folio_list(struct list_head *demote_folios,
                                      struct pglist_data *pgdat,
                                      struct mem_cgroup *memcg)
{
    struct migration_target_control mtc = {
        .gfp_mask = (GFP_HIGHUSER_MOVABLE & ~__GFP_RECLAIM) |
            __GFP_NOMEMALLOC | GFP_NOWAIT,  // 快速、非阻塞
        .nmask = &allowed_mask,
        .reason = MR_DEMOTION,
    };

    node_get_allowed_targets(pgdat, &allowed_mask);  // 获取允许的目标节点
    mem_cgroup_node_filter_allowed(memcg, &allowed_mask); // memcg 过滤

    target_nid = next_demotion_node(pgdat->node_id, &allowed_mask); // 选目标节点
    if (target_nid == NUMA_NO_NODE)
        return 0;

    mtc.nid = target_nid;
    migrate_pages(demote_folios, alloc_demote_folio, NULL,
                  (unsigned long)&mtc, MIGRATE_ASYNC, MR_DEMOTION, &nr_succeeded);

    return nr_succeeded;
}
```

注意 `GFP_NOWAIT`：demote 分配目标内存时不等待，若目标节点内存也紧张则 demote 失败，进而转入 swap 路径。

### 6.4 `alloc_demote_folio`：目标内存分配策略

`mm/vmscan.c:986`

```c
static struct folio *alloc_demote_folio(struct folio *src, unsigned long private)
{
    mtc->nmask = NULL;
    mtc->gfp_mask |= __GFP_THISNODE;  // 首先尝试只在目标节点分配
    dst = alloc_migration_target(src, (unsigned long)mtc);
    if (dst)
        return dst;

    // 目标节点内存不足，去掉 THISNODE 限制，允许更广的 nmask
    mtc->gfp_mask &= ~__GFP_THISNODE;
    mtc->nmask = allowed_mask;
    return alloc_migration_target(src, (unsigned long)mtc);
}
```

注释（`mm/vmscan.c:997-1003`）解释了这样设计的原因：先尝试 `__GFP_THISNODE` 迫使目标节点先回收自身冷页，避免绕过中间层直接落到更慢的层级，否则可能导致热页被放置到更低的层级而非合理的中间层。

### 6.5 Promote 路径：`migrate_misplaced_folio`

`mm/migrate.c:2722`

```c
int migrate_misplaced_folio(struct folio *folio, int node)
{
    nr_remaining = migrate_pages(&migratepages, alloc_misplaced_dst_folio,
                                 NULL, node, MIGRATE_ASYNC,
                                 MR_NUMA_MISPLACED, &nr_succeeded);
    if (nr_succeeded) {
        count_vm_numa_events(NUMA_PAGE_MIGRATE, nr_succeeded);
        if ((sysctl_numa_balancing_mode & NUMA_BALANCING_MEMORY_TIERING)
            && !node_is_toptier(folio_nid(folio))  // 来自慢速层
            && node_is_toptier(node))               // 迁往快速层
            mod_lruvec_state(lruvec, PGPROMOTE_SUCCESS, nr_succeeded); // 统计 promote 次数
    }
    return nr_remaining ? -EAGAIN : 0;
}
```

Promote 由 AutoNUMA 的 hint fault 机制触发，`PGPROMOTE_SUCCESS` 计数器可在 `/proc/vmstat` 中观测。

### 6.6 `establish_demotion_targets`：计算降级目标

`mm/memory-tiers.c:425`

这是整个 demotion 路径的配置核心，在每次 tier 拓扑变化后重新计算：

```c
static void establish_demotion_targets(void)
{
    disable_all_demotion_targets();  // 先清空所有现有目标

    for_each_node_state(node, N_MEMORY) {
        memtier = __node_get_memory_tier(node);
        if (!memtier || list_is_last(&memtier->list, &memory_tiers))
            continue;  // 已在最低层，无处可降

        // 找下一个更低的 tier
        memtier = list_next_entry(memtier, list);
        tier_nodes = get_memtier_nodemask(memtier);

        // 从该 tier 的节点中找距离当前节点最近的（NUMA distance 最小）
        do {
            target = find_next_best_node(node, &tier_nodes);
            distance = node_distance(node, target);
            if (distance == best_distance || best_distance == -1) {
                best_distance = distance;
                node_set(target, nd->preferred);  // 加入 preferred 集合
            } else break;
        } while (1);
    }

    // 计算 top_tier_adistance：含 CPU 的最低层的 adistance 上界
    list_for_each_entry_reverse(memtier, &memory_tiers, list) {
        tier_nodes = get_memtier_nodemask(memtier);
        if (nodes_and(tier_nodes, node_states[N_CPU], tier_nodes)) {
            top_tier_adistance = memtier->adistance_start + MEMTIER_CHUNK_SIZE - 1;
            break;
        }
    }

    // 构建每个 tier 的 lower_tier_mask（该 tier 以下所有节点）
    lower_tier = node_states[N_MEMORY];
    list_for_each_entry(memtier, &memory_tiers, list) {
        tier_nodes = get_memtier_nodemask(memtier);
        nodes_andnot(lower_tier, lower_tier, tier_nodes);
        memtier->lower_tier_mask = lower_tier;
    }
}
```

#### 内核文档中的三个典型示例（`mm/memory-tiers.c:75-130`）

**示例 1**：Node 0,1 为 CPU+DRAM，Node 2,3 为 PMEM

```
node distances:
node   0    1    2    3
   0  10   20   30   40
   1  20   10   40   30

memory_tiers: tier0=[0,1], tier1=[2,3]

node_demotion[0].preferred = {2}   (距离最近的下层节点)
node_demotion[1].preferred = {3}
node_demotion[2].preferred = {}    (已在最低层)
node_demotion[3].preferred = {}
```

**示例 2**：Node 0,1 为 CPU+DRAM，Node 2 为无 CPU 的 DRAM（相同 adistance）

```
memory_tiers: tier0=[0,1,2]   (同一 adistance，同一 tier)

node_demotion[*].preferred = {}   (同层节点间不降级)
```

**示例 3**：Node 0 为 CPU+DRAM，Node 1 为 HBM，Node 2 为 PMEM

```
adistance: Node1(HBM) < Node0(DRAM) < Node2(PMEM)
memory_tiers: tier0=[1], tier1=[0], tier2=[2]

node_demotion[0].preferred = {2}
node_demotion[1].preferred = {0}   (HBM 降到 DRAM)
node_demotion[2].preferred = {}
```

---

## 7. `demotion_enabled` 与 `migration_target_nodes` 逻辑

### 7.1 `numa_demotion_enabled` 全局开关

`mm/memory-tiers.c:939`

```c
bool numa_demotion_enabled = false;
```

默认**关闭**。通过 sysfs 接口 `/sys/kernel/mm/numa/demotion_enabled` 开启/关闭。

`mm/memory-tiers.c:943-972`：

```c
static ssize_t demotion_enabled_store(struct kobject *kobj, ...)
{
    bool before = numa_demotion_enabled;
    ret = kstrtobool(buf, &numa_demotion_enabled);

    // 从 false 切换到 true 时，清除 kswapd_failures 统计
    if (before == false && numa_demotion_enabled == true) {
        for_each_online_pgdat(pgdat)
            kswapd_clear_hopeless(pgdat, KSWAPD_CLEAR_HOPELESS_OTHER);
    }
    return count;
}
```

清除 `kswapd_failures` 是因为：启用 demotion 后，之前因"无法回收"而被标记为 hopeless 的节点可能现在可以通过 demote 来缓解内存压力，需要给 kswapd 重新尝试的机会。

### 7.2 `can_demote`：运行时 demote 可行性检查

`mm/vmscan.c:343`

```c
static bool can_demote(int nid, struct scan_control *sc, struct mem_cgroup *memcg)
{
    struct pglist_data *pgdat = NODE_DATA(nid);
    nodemask_t allowed_mask;

    if (!pgdat || !numa_demotion_enabled)    // 全局开关
        return false;
    if (sc && sc->no_demotion)              // 调用方明确禁止
        return false;

    node_get_allowed_targets(pgdat, &allowed_mask);  // 从 lower_tier_mask 获取目标
    if (nodes_empty(allowed_mask))                   // 无下层节点
        return false;

    mem_cgroup_node_filter_allowed(memcg, &allowed_mask); // memcg 限制
    return !nodes_empty(allowed_mask);
}
```

`can_demote` 还被 `can_reclaim_anon_pages`（`mm/vmscan.c:363`）调用：**当一个节点没有 swap 空间时，如果可以 demote，则仍然可以回收匿名页**（回收的方式是 demote 而非 swap）。

### 7.3 `node_get_allowed_targets`：获取 demotion 目标集

`mm/memory-tiers.c:302`

```c
void node_get_allowed_targets(pg_data_t *pgdat, nodemask_t *targets)
{
    rcu_read_lock();
    memtier = rcu_dereference(pgdat->memtier);
    if (memtier)
        *targets = memtier->lower_tier_mask;  // 该 tier 以下所有节点
    else
        *targets = NODE_MASK_NONE;
    rcu_read_unlock();
}
```

注意返回的是 `lower_tier_mask`（所有下层节点），而非 `node_demotion[node].preferred`（首选节点）。实际的首选节点在 `next_demotion_node()` 中通过 `nd->preferred` 与 `allowed_mask` 的交集获得，fallback 才用 `lower_tier_mask`。

### 7.4 `next_demotion_node`：选择具体 demotion 目标

`mm/memory-tiers.c:330`

```c
int next_demotion_node(int node, const nodemask_t *allowed_mask)
{
    nd = &node_demotion[node];
    rcu_read_lock();
    nodes_and(mask, nd->preferred, *allowed_mask);  // preferred 与 allowed 的交集
    rcu_read_unlock();

    if (!nodes_empty(mask))
        return node_random(&mask);  // 随机选择（多个等距目标时负载均衡）

    // preferred 节点不可用，从 allowed_mask 的补集中找最近节点
    nodes_complement(mask, *allowed_mask);
    return find_next_best_node(node, &mask);
}
```

多目标节点时使用 `node_random()` 随机选择，而非轮询，原因在代码注释中说明（`mm/memory-tiers.c:354-363`）：轮询需要额外状态，可能引起缓存抖动；随机已经足够公平。

---

## 8. CXL 内存通过 DAX kmem 驱动接入分层

### 8.1 CXL 内存的访问路径

CXL 内存（Type-3 设备）在 Linux 内核中的访问路径如下：

```
+------------------+
|  CXL 设备固件     |  提供 CDAT（Coherent Device Attribute Table）
|  ACPI HMAT       |  提供内存访问性能属性
+--------+---------+
         |
+--------v---------+
| drivers/cxl/     |  CXL 驱动层
| core/region.c    |  管理 CXL 内存区域（region）
+--------+---------+
         | register_mt_adistance_algorithm()
         | (cxl_region_calculate_adistance)
+--------v---------+
| mm/memory-tiers.c|  内存分层框架
|                  |  mt_calc_adistance() 调用 CXL 回调
+--------+---------+
         |
+--------v---------+
| drivers/dax/     |  DAX kmem 驱动
| kmem.c           |  将 CXL/PMEM 区域热插为 System RAM
+--------+---------+
         | add_memory_driver_managed()
         |
+--------v---------+
|   NUMA 节点 N    |  CXL 内存作为独立 NUMA 节点
|   (memory-only)  |  pgdat->memtier 指向其所属 tier
+------------------+
```

### 8.2 CXL 驱动注册 adistance 算法

`drivers/cxl/core/region.c:4220`

```c
cxlr->adist_notifier.notifier_call = cxl_region_calculate_adistance;
cxlr->adist_notifier.priority = 100;
register_mt_adistance_algorithm(&cxlr->adist_notifier);
```

回调实现（`drivers/cxl/core/region.c:2559`）：

```c
static int cxl_region_calculate_adistance(struct notifier_block *nb,
                                          unsigned long nid, void *data)
{
    struct cxl_region *cxlr = container_of(nb, struct cxl_region, adist_notifier);
    struct access_coordinate *perf;
    int *adist = data;
    int region_nid;

    region_nid = phys_to_target_node(cxlr->params.res->start);
    if (nid != region_nid)
        return NOTIFY_OK;  // 不是本 region 的节点，跳过

    perf = &cxlr->coord[ACCESS_COORDINATE_CPU];  // 使用 CPU 侧访问坐标

    if (mt_perf_to_adistance(perf, adist))
        return NOTIFY_OK;  // 转换失败（如无参考 DRAM 性能），跳过

    return NOTIFY_STOP;  // 成功，阻止后续算法
}
```

CXL 驱动同时注册了 `node_notifier`（`cxl_region_perf_attrs_callback`，优先级 `CXL_CALLBACK_PRI`）用于在节点在线时更新 NUMA 的性能属性（`drivers/cxl/core/region.c:4216`）。

### 8.3 DAX kmem 驱动：将物理内存热插为 NUMA 节点

`drivers/dax/kmem.c:68`

`dev_dax_kmem_probe()` 是 CXL/PMEM 内存上线的关键函数：

```c
static int dev_dax_kmem_probe(struct dev_dax *dev_dax)
{
    int adist = MEMTIER_DEFAULT_DAX_ADISTANCE;  // 默认值：DRAM * 5 = 2880

    numa_node = dev_dax->target_node;
    if (numa_node < 0) {
        dev_warn(dev, "rejecting DAX region with invalid node\n");
        return -EINVAL;
    }

    // 调用 adistance 算法链，CXL 驱动的回调会覆盖默认值
    mt_calc_adistance(numa_node, &adist);           // kmem.c:92
    mtype = kmem_find_alloc_memory_type(adist);     // kmem.c:93

    // 绑定 NUMA 节点与 memory_dev_type
    init_node_memory_type(numa_node, mtype);        // kmem.c:121

    // 注册内存组
    memory_group_register_static(numa_node, PFN_UP(total_len));  // kmem.c:132

    // 热插每个物理地址范围
    for (i = 0; i < dev_dax->nr_range; i++) {
        res->flags = IORESOURCE_SYSTEM_RAM;
        mhp_flags = MHP_NID_IS_MGID;
        if (dev_dax->memmap_on_memory)
            mhp_flags |= MHP_MEMMAP_ON_MEMORY;

        // 以 "driver managed" 方式添加内存（kexec 不会自动识别为 RAM）
        add_memory_driver_managed(data->mgid, range.start,
                range_len(&range), kmem_name, mhp_flags);  // kmem.c:177
    }
}
```

`MHP_MEMMAP_ON_MEMORY` 标志允许将 page 结构体本身也存储在 CXL/PMEM 上（而非 DRAM），减少 DRAM 开销，适用于大容量慢速内存。

### 8.4 完整的 CXL 内存接入时序

```
时序图：

系统启动
  |
  +-> drivers/cxl/ 驱动初始化
  |     - 解析 ACPI HMAT / CDAT 获取 access_coordinate
  |     - 创建 cxl_region
  |     - register_mt_adistance_algorithm(&cxlr->adist_notifier)
  |
  +-> drivers/dax/kmem.c: dax_kmem_init()
  |     - 注册 device_dax_kmem_driver
  |
  +-> [用户空间或 ndctl 触发] dax 设备绑定到 kmem 驱动
  |     - dev_dax_kmem_probe()
  |     - mt_calc_adistance() -> 触发 CXL 的 adist_notifier
  |     - 计算 adist（基于实测延迟/带宽）
  |     - init_node_memory_type(node, mtype)
  |     - add_memory_driver_managed() -> 节点上线
  |     - 触发 NODE_ADDED_FIRST_MEMORY hotplug 通知
  |
  +-> memtier_hotplug_callback(NODE_ADDED_FIRST_MEMORY)
  |     - set_node_memory_tier(nid)
  |     - find_create_memory_tier() -> 创建新 tier（如果 adist 对应的 tier 不存在）
  |     - pgdat->memtier = new_tier
  |     - establish_demotion_targets() -> 更新所有节点的 demotion 目标
  |
  +-> [系统运行中]
        kswapd/直接回收 -> shrink_folio_list
          -> can_demote(DRAM_node) = true
          -> demote_folio_list -> next_demotion_node -> CXL node
          -> migrate_pages(folio, MIGRATE_ASYNC, MR_DEMOTION)
```

---

## 9. 与 AutoNUMA 的交互

### 9.1 AutoNUMA 的两种工作模式

`include/linux/sched/sysctl.h:23-24`

```c
#define NUMA_BALANCING_NORMAL           0x1   // 传统 NUMA 均衡（同层节点间）
#define NUMA_BALANCING_MEMORY_TIERING   0x2   // 内存分层感知模式
```

两种模式可以同时开启（`sysctl_numa_balancing_mode = 0x3`）。`NUMA_BALANCING_MEMORY_TIERING` 模式专为跨层 promote 设计。

### 9.2 `folio_use_access_time`：复用 cpupid 字段记录访问时间

`mm/memory-tiers.c:65`

```c
bool folio_use_access_time(struct folio *folio)
{
    return (sysctl_numa_balancing_mode & NUMA_BALANCING_MEMORY_TIERING) &&
           !node_is_toptier(folio_nid(folio));
}
```

在内存分层模式下，**位于慢速层（非 top-tier）的 folio** 的 `_last_cpupid` 字段被"借用"来记录**页面最后访问时间**，而非 NUMA hint fault 的 CPU/PID 信息。

这是因为慢速内存上的页面有多热（多久没被访问）是决定是否 promote 的关键，而 CPU 亲和性信息在跨层 promote 场景下意义不大。

### 9.3 cpupid 在迁移时的重置

`mm/migrate.c:806`

```c
if (sysctl_numa_balancing_mode & NUMA_BALANCING_MEMORY_TIERING) {
    bool f_toptier = node_is_toptier(folio_nid(folio));
    bool t_toptier = node_is_toptier(folio_nid(newfolio));

    if (f_toptier != t_toptier)
        cpupid = -1;  // 跨层迁移时重置 cpupid
}
folio_xchg_last_cpupid(newfolio, cpupid);
```

跨层迁移（demote 或 promote）后，重置 cpupid 为 -1，相当于重新开始计时，防止用旧的访问时间信息做错误决策。

### 9.4 Promote 的热度判断

kswapd 在扫描慢速层时，通过 `folio_use_access_time` 判断哪些 folio 是热页需要 promote：

`mm/vmscan.c:4853`

```c
mark = sysctl_numa_balancing_mode & NUMA_BALANCING_MEMORY_TIERING ?
       LRU_GEN_PROMOTED : 0;
```

在 `NUMA_BALANCING_MEMORY_TIERING` 模式下，kswapd 会标记慢速层上的热页（通过访问时间判断），由 AutoNUMA 的 hint fault 机制触发 promote。

`mm/vmscan.c:6770`：在 kswapd 主循环中，若当前节点在内存分层 NUMA 均衡模式下，会额外启动 `numa_work` 扫描慢速层热页。

### 9.5 `migrate_misplaced_folio_prepare`：promote 前的平衡检查

`mm/migrate.c:2657`

```c
int migrate_misplaced_folio_prepare(struct folio *folio,
        struct vm_area_struct *vma, int node)
{
    // ...
    if (!migrate_balanced_pgdat(pgdat, nr_pages)) {
        if (!(sysctl_numa_balancing_mode & NUMA_BALANCING_MEMORY_TIERING))
            return -EAGAIN;
        // 内存分层模式下，目标节点内存紧张时唤醒 kswapd 而非直接放弃
        wakeup_kswapd(pgdat->node_zones + z, 0, folio_order(folio), ZONE_MOVABLE);
        return -EAGAIN;  // migrate.c:2703
    }
    // ...
}
```

在内存分层模式下，即使目标节点（DRAM）内存不足，也会尝试唤醒 kswapd 来腾出空间（kswapd 会反过来 demote DRAM 上的冷页），实现 promote 和 demote 的协调配合。

### 9.6 promote 成功的统计

`mm/migrate.c:2740`

```c
if ((sysctl_numa_balancing_mode & NUMA_BALANCING_MEMORY_TIERING)
    && !node_is_toptier(folio_nid(folio))
    && node_is_toptier(node))
    mod_lruvec_state(lruvec, PGPROMOTE_SUCCESS, nr_succeeded);
```

`PGPROMOTE_SUCCESS` 计数只在**从慢速层迁移到快速层**时递增，区别于同层的 NUMA 均衡迁移（`NUMA_PAGE_MIGRATE`），可通过 `/proc/vmstat` 的 `pgpromote_success` 字段监控。

---

## 10. 与 Swap 的交互

### 10.1 Demote 作为 Swap 的替代

`mm/vmscan.c:363`

```c
static inline bool can_reclaim_anon_pages(struct mem_cgroup *memcg,
                                          int nid, struct scan_control *sc)
{
    if (memcg == NULL) {
        if (get_nr_swap_pages() > 0)
            return true;   // 有 swap 空间
    } else {
        if (mem_cgroup_get_nr_swap_pages(memcg) > 0)
            return true;   // memcg 有 swap 配额
    }

    return can_demote(nid, sc, memcg);  // 无 swap 时，demote 也算"可回收"
}
```

**关键设计**：`can_reclaim_anon_pages` 在判断匿名页是否可回收时，`can_demote()` 与 swap 是**等价**的选项。这意味着：

- 有 swap 空间时，swap 和 demote 都是合法的回收手段，内核优先尝试 demote（通过 `do_demote_pass` 逻辑）；
- 无 swap 空间但有低速内存可 demote 时，匿名页仍然可以被"回收"（实际是 demote 到低速层）；
- 两者都不可用时，匿名页才被认为不可回收。

### 10.2 Demote 优先于 Swap 的原因

在 `shrink_folio_list()` 中（`mm/vmscan.c:1274`），demote 路径在 swap 路径之前执行：

```
folio 处理顺序（shrink_folio_list 主循环）：

1. 检查 dirty/writeback 状态
2. 检查引用计数（FOLIOREF_ACTIVATE / KEEP / RECLAIM）
3. 若 do_demote_pass=true：
      加入 demote_folios，continue（跳过后续 swap 逻辑）
4. 匿名页：尝试加入 swap cache
5. 文件页：reclaim

主循环结束后：
6. demote_folio_list(demote_folios) 统一处理降级
7. demote 失败的 folio 放回 folio_list
8. 若 do_demote_pass 改为 false，重走循环 -> 走 swap
```

demote 相比 swap 的优势：
- **性能更好**：demote 的慢速内存（CXL/PMEM）访问延迟仍比磁盘低 1000 倍以上；
- **无需序列化**：不需要经过 swap 文件 I/O；
- **数据保持内存态**：demote 后的页面仍可被内核直接访问，无需 page fault 触发 swap in。

### 10.3 swap 与 demote 的策略参数

通过调整以下参数可以影响 swap/demote 的平衡：

- `/sys/kernel/mm/numa/demotion_enabled`：全局 demote 开关（默认 false）。
- `vm.swappiness`：影响匿名页回收倾向；在有 demote 可用时，较低的 swappiness 会推迟 swap 而更早 demote。
- `/proc/sys/kernel/numa_balancing`：控制 AutoNUMA 模式（0=关闭，1=NORMAL，2=MEMORY_TIERING，3=全部）。

---

## 11. sysfs 接口与可观测性

### 11.1 内存分层拓扑

每个 tier 在 sysfs 中有独立的设备节点：

```
/sys/bus/memory_tiering/devices/
├── memory_tier4/          # adistance_start=512 (DRAM tier)
│   └── nodelist           # 属于此 tier 的 NUMA 节点列表，如 "0,1"
├── memory_tier22/         # adistance_start=2816 (CXL/PMEM tier)
│   └── nodelist           # 如 "2"
```

tier 的设备 ID 计算方式（`mm/memory-tiers.c:242`）：

```c
new_memtier->dev.id = adistance >> MEMTIER_CHUNK_BITS;
// adistance=512, CHUNK_BITS=7: id = 512 >> 7 = 4  -> memory_tier4
// adistance=2880, CHUNK_BITS=7: id = 2880 >> 7 = 22 -> memory_tier22
```

### 11.2 demotion 统计（`/proc/vmstat`）

相关计数器（`include/linux/mmzone.h:253-257`）：

```
pgdemote_kswapd      # kswapd 触发的 demote 页数
pgdemote_direct      # 直接回收触发的 demote 页数
pgdemote_khugepaged  # khugepaged 触发的 demote 页数
pgdemote_proactive   # 主动回收触发的 demote 页数
pgpromote_success    # promote 成功的页数
pgpromote_candidate  # promote 候选页数（受速率限制）
```

### 11.3 demotion 目标日志

`mm/memory-tiers.c:400`

每次 `establish_demotion_targets()` 运行后，会通过 `dump_demotion_targets()` 打印降级目标到内核日志：

```
Demotion targets for Node 0: preferred: 2, fallback: 2-3
Demotion targets for Node 1: preferred: 3, fallback: 2-3
Demotion targets for Node 2: null
Demotion targets for Node 3: null
```

---

## 12. 整体调用链汇总

### 12.1 数据结构关系图

```
全局状态:
  memory_tiers (list_head)
  node_memory_types[MAX_NUMNODES]
  node_demotion[MAX_NUMNODES]
  default_dram_type
  numa_demotion_enabled

  memory_tiers 链表（按 adistance_start 升序）:
  +------------------+      +------------------+      +------------------+
  | memory_tier      |----> | memory_tier      |----> | memory_tier      |
  | adistance=512    |      | adistance=2816   |      | ...              |
  | lower_tier_mask  |      | lower_tier_mask  |      |                  |
  |   ={2,3,...}     |      |   ={}            |      |                  |
  | memory_types -+  |      | memory_types -+  |      +------------------+
  +---------------|--+      +---------------|--+
                  |                         |
                  v                         v
         +------------------+    +------------------+
         | memory_dev_type  |    | memory_dev_type  |
         | adistance=576    |    | adistance=2880   |
         | nodes={0,1}      |    | nodes={2}        |
         | kref=1           |    | kref=1           |
         +------------------+    +------------------+
                  |                         |
                  v                         v
         node_memory_types[0,1]    node_memory_types[2]
                  |                         |
                  v                         v
         pgdat[0]->memtier ----+   pgdat[2]->memtier ----+
         pgdat[1]->memtier ----|                         |
                               |                         |
                      points to memory_tier(512)    points to memory_tier(2816)

  node_demotion[]:
  [0] preferred={2}   [1] preferred={2}   [2] preferred={}
```

### 12.2 关键函数调用链

```
【初始化链】
memory_tier_init()  [subsys_initcall, mm/memory-tiers.c:906]
  -> subsys_virtual_register()        注册 /sys/bus/memory_tiering
  -> alloc_memory_type(DRAM_ADIST)    创建 default_dram_type
  -> hotplug_node_notifier()          注册热插拔回调

memory_tier_late_init()  [late_initcall, mm/memory-tiers.c:707]
  -> for_each N_MEMORY: set_node_memory_tier(nid)  [mm/memory-tiers.c:542]
       -> mt_calc_adistance(nid, &adist)    调用算法链
       -> mt_find_alloc_memory_type(adist)
       -> __init_node_memory_type(nid, mtype)
       -> find_create_memory_tier(mtype)    [mm/memory-tiers.c:197]
            -> round_down(adist, CHUNK_SIZE)
            -> 查找/创建 memory_tier
            -> device_register()            注册 sysfs 设备
       -> rcu_assign_pointer(pgdat->memtier, tier)
  -> establish_demotion_targets()     [mm/memory-tiers.c:425]
       -> disable_all_demotion_targets()
       -> for_each N_MEMORY: 计算 preferred 降级目标
       -> 计算 top_tier_adistance
       -> 构建各 tier 的 lower_tier_mask

【驱动接入链 (CXL/PMEM)】
dax_kmem_init()  [module_init, drivers/dax/kmem.c:279]
  -> dax_driver_register(&device_dax_kmem_driver)

dev_dax_kmem_probe()  [驱动 probe, drivers/dax/kmem.c:68]
  -> mt_calc_adistance(numa_node, &adist)
       -> CXL: cxl_region_calculate_adistance()  [drivers/cxl/core/region.c:2559]
            -> mt_perf_to_adistance(perf, adist)  [mm/memory-tiers.c:795]
  -> kmem_find_alloc_memory_type(adist)
  -> init_node_memory_type(numa_node, mtype)
  -> add_memory_driver_managed()         节点上线
       -> memtier_hotplug_callback(NODE_ADDED_FIRST_MEMORY)
            -> set_node_memory_tier()
            -> establish_demotion_targets()

【页面回收/降级链】
kswapd / direct reclaim
  -> shrink_lru_list()
  -> shrink_folio_list()  [mm/vmscan.c:1083]
       -> can_demote(nid, sc, memcg)  [mm/vmscan.c:343]
            -> numa_demotion_enabled?
            -> node_get_allowed_targets() -> lower_tier_mask
       -> [folio loop, vmscan.c:1274]: 冷页加入 demote_folios
       -> demote_folio_list(demote_folios, pgdat, memcg)  [vmscan.c:1021]
            -> node_get_allowed_targets() -> allowed_mask
            -> next_demotion_node(pgdat->node_id, &allowed_mask)  [memory-tiers.c:330]
                 -> nd->preferred & allowed_mask
                 -> node_random() 随机选目标
            -> migrate_pages(demote_folios, alloc_demote_folio,
                             MIGRATE_ASYNC, MR_DEMOTION)  [vmscan.c:1057]
                 -> alloc_demote_folio()  [vmscan.c:986]
                      -> __GFP_THISNODE 优先从目标节点分配
                      -> 失败则用 nmask 范围分配

【AutoNUMA promote 链】
numa_hint_fault (页表扫描 + page fault)
  -> mm/memory.c:6095: migrate_misplaced_folio_prepare()  [migrate.c:2657]
       -> migrate_balanced_pgdat()  检查目标节点平衡
       -> folio_isolate_lru()
  -> mm/memory.c:6105: migrate_misplaced_folio()  [migrate.c:2722]
       -> migrate_pages(MR_NUMA_MISPLACED, MIGRATE_ASYNC)
       -> [成功 && 来自慢速层 -> 快速层]:
            mod_lruvec_state(PGPROMOTE_SUCCESS)  [migrate.c:2743]
```

### 12.3 内存分层的完整生命周期

```
内存分层感知的页面生命周期：

alloc_pages(GFP_HIGHUSER, node=DRAM)
         |
         v
   [DRAM 上的热页]  <-----------+
         |                      | promote (AutoNUMA hint fault)
         | (内存压力，页面变冷)   | MR_NUMA_MISPLACED
         v                      |
   kswapd 扫描 LRU              |
         |                      |
         | can_demote()=true    |
         v                      |
   demote_folio_list()          |
         |                      |
         | MR_DEMOTION          |
         | migrate_pages()      |
         v                      |
   [CXL/PMEM 上的冷页]          |
         |                      |
         | 访问频率上升           |
         | folio_use_access_time|
         | 记录访问时间(cpupid)  |
         |                      |
         | NUMA hint fault      |
         +----------------------+

若 can_demote()=false 且 swap 可用:
   demote_folio_list() 失败
         |
         v
   add_to_swap_cache()
         |
         v
   [Swap 磁盘]
```

---

## 13. NUMA 节点状态：N_MEMORY 与 N_NORMAL_MEMORY 的区别

### 13.1 完整的 node_states 枚举

`include/linux/nodemask.h:384`

```c
enum node_states {
    N_POSSIBLE,         /* 节点可能上线（配置上支持） */
    N_ONLINE,           /* 节点当前在线 */
    N_NORMAL_MEMORY,    /* 节点有 ZONE_NORMAL 或更低 zone 的内存 */
#ifdef CONFIG_HIGHMEM
    N_HIGH_MEMORY,      /* 节点有 ZONE_NORMAL 或 ZONE_HIGHMEM 内存 */
#else
    N_HIGH_MEMORY = N_NORMAL_MEMORY,
#endif
    N_MEMORY,           /* 节点有任何类型内存（包括 ZONE_MOVABLE） */
    N_CPU,              /* 节点有一个或多个 CPU */
    N_GENERIC_INITIATOR, /* 节点有一个或多个通用 Initiator（如 GPU） */
    NR_NODE_STATES
};
```

### 13.2 N_MEMORY 与 N_NORMAL_MEMORY 的核心区别

```
节点类型对照表：

节点类型               N_NORMAL_MEMORY   N_MEMORY   N_CPU
---------------------------------------------------------
CPU + DDR DRAM             YES            YES        YES
纯 DRAM (memory-only)      YES            YES        NO
CXL 内存 (ZONE_MOVABLE)    NO             YES        NO
纯 PMEM (devdax)           NO             NO         NO
PMEM (kmem, MOVABLE)       NO             YES        NO
```

**关键区别**：

- `N_NORMAL_MEMORY`：节点具有 `ZONE_DMA`、`ZONE_DMA32` 或 `ZONE_NORMAL` 中的内存。这些内存**可以被内核直接映射**，用于 DMA 操作、内核数据结构分配等。
- `N_MEMORY`：节点具有任何类型的内存，包括 `ZONE_MOVABLE`（专用于可迁移页面）。CXL/PMEM 通过 kmem 驱动上线的内存通常属于 `ZONE_MOVABLE`。

### 13.3 为什么内存分层使用 N_MEMORY

在内存分层框架中，`establish_demotion_targets()` 遍历 `N_MEMORY` 而非 `N_NORMAL_MEMORY`：

`mm/memory-tiers.c:440`

```c
for_each_node_state(node, N_MEMORY) {
    best_distance = -1;
    nd = &node_demotion[node];
    ...
}
```

这是因为 CXL 内存节点通常在 `ZONE_MOVABLE` 中，属于 `N_MEMORY` 但不属于 `N_NORMAL_MEMORY`。如果使用 `N_NORMAL_MEMORY`，会遗漏所有 CXL/PMEM 扩展内存节点，导致无法建立降级路径。

### 13.4 `default_dram_nodes` 的意义

`mm/memory-tiers.c:931`

```c
/* Record nodes with memory and CPU to set default DRAM performance. */
nodes_and(default_dram_nodes, node_states[N_MEMORY], node_states[N_CPU]);
```

`default_dram_nodes` 是**同时拥有内存和 CPU 的节点集合**，即传统的本地 DRAM 节点。这些节点的性能数据（由 ACPI HMAT 提供）被用作基准 DRAM 性能，所有其他内存节点的 adistance 都以此为参考计算。

### 13.5 N_GENERIC_INITIATOR 节点

`N_GENERIC_INITIATOR` 标志那些具有通用 Initiator 设备（如 GPU、DPU）的节点，这些设备可能也需要访问内存分层中的各层内存。内存分层框架通过 `ACCESS_COORDINATE_LOCAL`（本地访问坐标）和 `ACCESS_COORDINATE_CPU`（CPU 访问坐标）分别描述这些 Initiator 和 CPU 的访问性能。

---

## 14. ACPI HMAT：硬件内存属性表与 adistance 的桥梁

### 14.1 HMAT 的作用

ACPI HMAT（Heterogeneous Memory Attribute Table）是固件向操作系统传递内存节点性能信息的标准接口。内核通过解析 HMAT 获取：

- 内存访问延迟（ns）
- 内存读写带宽（MB/s）
- initiator-target 节点对应关系

`drivers/acpi/numa/hmat.c` 解析这些信息后，将其存入 `access_coordinate` 结构体，供 adistance 算法使用。

### 14.2 HMAT 设置基准 DRAM 性能

`drivers/acpi/numa/hmat.c:951`

```c
static int __init hmat_set_default_dram_perf(void)
{
    for_each_node_mask(nid, default_dram_nodes) {
        pxm = node_to_pxm(nid);
        target = find_mem_target(pxm);
        if (!target)
            continue;
        attrs = &target->coord[ACCESS_COORDINATE_CPU];
        rc = mt_set_default_dram_perf(nid, attrs, "ACPI HMAT");
        if (rc)
            return rc;
    }
    return 0;
}
```

`ACCESS_COORDINATE_CPU` 对应 HMAT 的 Access Class 1，即"CPU 节点到内存节点的访问性能"。这正是操作系统最关心的性能指标。

### 14.3 HMAT adistance 算法注册

`drivers/acpi/numa/hmat.c:1000`

```c
static int hmat_calculate_adistance(struct notifier_block *self,
                                    unsigned long nid, void *data)
{
    static DECLARE_BITMAP(p_nodes, MAX_NUMNODES);
    struct memory_target *target;
    struct access_coordinate *perf;
    int *adist = data;
    int pxm;

    pxm = node_to_pxm(nid);
    target = find_mem_target(pxm);
    if (!target)
        return NOTIFY_OK;

    mutex_lock(&target_lock);
    hmat_update_target_attrs(target, p_nodes, ACCESS_COORDINATE_CPU);
    mutex_unlock(&target_lock);

    perf = &target->coord[ACCESS_COORDINATE_CPU];

    if (mt_perf_to_adistance(perf, adist))
        return NOTIFY_OK;

    return NOTIFY_STOP;
}

static struct notifier_block hmat_adist_nb __meminitdata = {
    .notifier_call = hmat_calculate_adistance,
    .priority = 100,
};
```

HMAT 驱动在 `hmat_register_target_initiators()` 完成后，调用 `register_mt_adistance_algorithm(&hmat_adist_nb)` 注册算法。

### 14.4 HMAT 与 CXL 的协作关系

对于 CXL 内存，可能同时存在 HMAT 和 CXL CDAT（Coherent Device Attribute Table）两种性能数据来源：

```
                   优先级比较：
                   HMAT (priority=100) vs CXL Region (priority=100)

对于同一个 nid，先注册的会被后注册的覆盖（notifier_chain 是 LIFO 顺序）
但两者都通过 nid 过滤，只处理自己管理的节点，通常不会冲突。

最终使用的性能数据来源：
+----------------+          +-------------------+
| ACPI HMAT      |          | CXL CDAT          |
| (系统级属性表)  |          | (设备级属性表)     |
+-------+--------+          +--------+----------+
        |                            |
        v                            v
  ACCESS_COORDINATE_CPU         ACCESS_COORDINATE_CPU
  来自 ACPI 固件                 来自 CXL 设备固件
        |                            |
        +------------+---------------+
                     |
                     v
              mt_perf_to_adistance()
                     |
                     v
              memory_tier 分配
```

---

## 15. 促进/降级的速率限制与热度阈值

### 15.1 为什么需要速率限制

频繁的 demote/promote 迁移本身也会消耗 CPU 资源和内存带宽。如果系统处于"抖动"状态（同一批页面不断在 DRAM 和 CXL 之间来回迁移），实际上会降低整体性能。速率限制（rate limit）和热度阈值（hot threshold）机制用于避免这种情况。

### 15.2 热度阈值的工作原理

`kernel/sched/fair.c:1523`

```c
unsigned int sysctl_numa_balancing_hot_threshold = MSEC_PER_SEC;  // 默认 1000ms
```

热度阈值是一个时间值（毫秒），表示：**从慢速内存节点上线到下一次被访问产生 hint fault 的时间间隔**。

- 时间间隔**小于**阈值：页面被认为是"热"页，有资格 promote。
- 时间间隔**大于等于**阈值：页面被认为是"冷"页，不值得 promote。

`kernel/sched/fair.c:1919`

```c
static int numa_hint_fault_latency(struct folio *folio)
{
    int last_time, time;

    time = jiffies_to_msecs(jiffies);
    last_time = folio_xchg_access_time(folio, time);

    return (time - last_time) & PAGE_ACCESS_TIME_MASK;
}
```

`folio_xchg_access_time()` 在 `include/linux/mm.h:2077` 实现，通过 `_last_cpupid` 字段（在慢速层内存上被复用为时间戳）记录和交换访问时间。

### 15.3 `PAGE_ACCESS_TIME_MASK` 的位宽限制

`include/linux/mm.h:2002`

```c
#define PAGE_ACCESS_TIME_MIN_BITS    12
```

`_last_cpupid` 字段的位宽在不同架构上有所不同，通常为 12-24 位。为了在有限位宽内存储尽可能长的时间范围，内核使用了桶量化（buckets）：

```c
#define PAGE_ACCESS_TIME_BUCKETS    \
    (PAGE_ACCESS_TIME_MIN_BITS - LAST_CPUPID_SHIFT)  // 补充不足的位数
#define PAGE_ACCESS_TIME_MASK    \
    (LAST_CPUPID_MASK << PAGE_ACCESS_TIME_BUCKETS)   // 最终有效时间掩码
```

桶量化意味着时间精度有所损失，但对热/冷判断来说足够精确。

### 15.4 Promote 速率限制机制

`kernel/sched/fair.c:1931`

```c
static bool numa_promotion_rate_limit(struct pglist_data *pgdat,
                                      unsigned long rate_limit, int nr)
{
    unsigned long nr_cand;
    unsigned int now, start;

    now = jiffies_to_msecs(jiffies);
    mod_node_page_state(pgdat, PGPROMOTE_CANDIDATE, nr);
    nr_cand = node_page_state(pgdat, PGPROMOTE_CANDIDATE);
    start = pgdat->nbp_rl_start;
    if (now - start > MSEC_PER_SEC &&
        cmpxchg(&pgdat->nbp_rl_start, start, now) == start)
        pgdat->nbp_rl_nr_cand = nr_cand;
    if (nr_cand - pgdat->nbp_rl_nr_cand >= rate_limit)
        return true;  // 超过速率限制，拒绝 promote
    return false;
}
```

速率限制参数：

```
/proc/sys/kernel/numa_balancing_promote_rate_limit_MBps  (默认: 65536 MB/s)
```

每秒统计 promote 候选页数，若超过阈值则拒绝后续 promote 请求直到下一个统计周期。

### 15.5 热度阈值的动态自适应

`kernel/sched/fair.c:1951`

```c
static void numa_promotion_adjust_threshold(struct pglist_data *pgdat,
                                            unsigned long rate_limit,
                                            unsigned int ref_th)
{
    ...
    if (diff_cand > ref_cand * 11 / 10)
        th = max(th - unit_th, unit_th);     // 候选页太多，降低阈值（更难 promote）
    else if (diff_cand < ref_cand * 9 / 10)
        th = min(th + unit_th, ref_th * 2);  // 候选页太少，提高阈值（更容易 promote）
    ...
}
```

这是一个简单的 PI 控制器：
- 若候选页面数量超过速率限制的 110%，降低热度阈值（要求更高频访问才能 promote）
- 若候选页面数量不足速率限制的 90%，提高热度阈值（放宽 promote 条件）

目标是让实际 promote 量与速率限制保持接近。

### 15.6 Promote 无速率限制的快速路径

`kernel/sched/fair.c:2004`

```c
pgdat = NODE_DATA(dst_nid);
if (pgdat_free_space_enough(pgdat)) {
    /* workload changed, reset hot threshold */
    pgdat->nbp_threshold = 0;
    mod_node_page_state(pgdat, PGPROMOTE_CANDIDATE_NRL, nr);
    return true;
}
```

当目标 DRAM 节点有**足够空闲空间**时，跳过速率限制和热度检查，直接允许 promote。这是为了在内存充裕时快速回填 DRAM，而不必等待热度判断。`PGPROMOTE_CANDIDATE_NRL`（Not Rate-Limited）计数器专门统计这类绕过速率限制的 promote。

---

## 16. CXL Type 3 设备深度解析

### 16.1 CXL 内存类型概述

CXL（Compute Express Link）协议定义了三种设备类型：

```
CXL 设备类型：
+------------------+------------------+------------------+
|   Type 1         |   Type 2         |   Type 3         |
+------------------+------------------+------------------+
| CXL.io + CXL.cache | CXL.io + CXL.cache + CXL.mem |  CXL.io + CXL.mem |
| 设备：智能网卡、DPU | 设备：GPU、FPGA  | 设备：内存扩展卡 |
| 仅缓存一致性       | 缓存一致+内存   | 仅内存扩展       |
+------------------+------------------+------------------+
```

**Type 3 设备**是内存分层框架的主要目标，它通过 CXL.mem 协议提供内存访问能力，但不包含 CXL.cache（不参与缓存一致性协议）。

### 16.2 CXL.mem 协议工作方式

```
Host CPU
  |
  | PCIe + CXL.mem 协议
  |
+--v-------------------+
|  CXL Type 3 设备      |
|  +------------------+ |
|  | CXL.mem 控制器   | |
|  +--------+---------+ |
|           |           |
|  +--------v---------+ |
|  | DRAM / HBM 存储  | |
|  +------------------+ |
+------------------------+

内存访问路径：
CPU load/store -> PCIe TLP -> CXL.mem Flit -> CXL 控制器 -> 内存颗粒
                ^
                延迟：~200-300ns（本地 DRAM ~70ns）
```

### 16.3 CXL region 与 NUMA 节点的对应关系

`drivers/cxl/core/region.c` 管理 CXL 内存区域（region），每个 region 可以跨越多个 CXL 设备（interleave）：

```
单 CXL 设备（非交叉）：
  [CXL 设备 A] -> [region 0] -> [NUMA 节点 2]

多 CXL 设备（交叉/interleave）：
  [CXL 设备 A] ---\
                   +-> [region 0] -> [NUMA 节点 2]  (带宽 = A + B 之和)
  [CXL 设备 B] ---/
```

交叉配置可以提高带宽，但所有设备的性能数据需要综合计算 adistance。

### 16.4 CDAT（Coherent Device Attribute Table）

CXL Type 3 设备通过 CDAT 向驱动提供性能数据：

```c
// drivers/cxl/core/region.c 中计算 region 性能的关键
static void cxl_region_perf_data_calculate(struct cxl_region *cxlr,
                                           struct cxl_endpoint_decoder *cxled)
{
    // 综合所有 endpoint decoder 的 CDAT 数据
    // 计算 region 的 access_coordinate（延迟和带宽）
    // 存入 cxlr->coord[ACCESS_COORDINATE_CPU]
}
```

CDAT 包含：
- DSMAS（Device Scoped Memory Affinity Structure）：内存亲和性
- DSLBIS（Device Scoped Latency and Bandwidth Information Structure）：延迟/带宽
- DSEMTS（Device Scoped EFI Memory Type Structure）：EFI 内存类型

### 16.5 CXL 内存的 NUMA 拓扑呈现

从操作系统角度，CXL 内存节点具有以下特征：

```bash
# NUMA 距离（numactl --hardware 类似输出）
node distances:
node   0    1    2
   0  10   21  100   # 节点0(CPU+DRAM) 到 节点1(远端DRAM) = 21
   1  21   10  100   # 节点1(远端DRAM) 到 节点0 = 21
   2 100  100   10   # 节点2(CXL) 到自身 = 10，到 CPU 节点 = 100

# 内存层级（/sys/bus/memory_tiering/devices/）
memory_tier4: nodelist = 0,1  (adistance=512, DRAM tier)
memory_tier22: nodelist = 2   (adistance=2816, CXL tier)
```

节点 2 的 NUMA 距离设为 100（通常 CXL 的距离值），表示 CPU 访问 CXL 内存的物理延迟。此距离值同时影响 `establish_demotion_targets()` 中 preferred 目标的选择。

### 16.6 CXL 内存热移除

`drivers/dax/kmem.c:209`

```c
#ifdef CONFIG_MEMORY_HOTREMOVE
static void dev_dax_kmem_remove(struct dev_dax *dev_dax)
{
    for (i = 0; i < dev_dax->nr_range; i++) {
        rc = remove_memory(range.start, range_len(&range));
        if (rc == 0) {
            // 成功移除，释放资源
            success++;
            continue;
        }
        any_hotremove_failed = true;
        dev_err(dev, "mapping%d: cannot be hotremoved until next reboot\n", ...);
    }

    if (success >= dev_dax->nr_range) {
        memory_group_unregister(data->mgid);
        clear_node_memory_type(node, NULL);  // 清除内存类型关联
    }
}
```

CXL 内存热移除的前提条件：该内存范围上的所有内存块（memory block）必须先 offline（通过 `/sys/bus/memory/devices/memoryN/state` 接口）。如果有页面无法迁移（如被 pin 住的 DMA 页面），remove_memory 会失败，内存范围将永久保留直到重启。

---

## 17. 内存分层与 MGLRU（Multi-Gen LRU）的协作

### 17.1 MGLRU 基础

MGLRU（Multi-Generation LRU，多代 LRU）是 Linux 5.18 引入的新型 LRU 算法，通过维护多个"代"（generation）来更精确地区分页面的热度。与传统的双链表 LRU（active/inactive）相比，MGLRU 能更好地识别真正的冷热页面。

关键数据结构：

```c
// include/linux/mmzone.h 中的 lru_gen_folio
struct lru_gen_folio {
    unsigned long max_seq;               /* 最新的代号 */
    unsigned long min_seq[ANON_AND_FILE]; /* 每种类型最老的代号 */
    unsigned long nr_pages[MAX_NR_GENS][ANON_AND_FILE][MAX_NR_ZONES]; /* 各代页数 */
    // ...
};
```

### 17.2 MGLRU 在分层内存中的行为

在内存分层场景中，MGLRU 的 tier（内部 tier，与内存分层框架的 tier 不同）概念与内存分层框架协作：

`mm/vmscan.c:2655`（vmscan 使用 `can_demote` 的位置）：

```c
// 在 MGLRU 的 lru_gen_shrink_lruvec 中
return can_demote(lruvec_pgdat(lruvec)->node_id, sc,
                  mem_cgroup_lruvec_to_memcg(lruvec));
```

MGLRU 在决定是否回收某个 lruvec 时，会考虑当前节点是否可以 demote，从而将"可 demote"等同于"可回收"。

### 17.3 MGLRU 的代轮转与 demote 时机

MGLRU 维护多个代的页面列表（通常 4 代：`MAX_NR_GENS = 4`），最老的代中的页面优先被回收/demote：

```
MGLRU 代示意（同一节点内）：
  代 3 (最新)   - 刚被访问的页面
  代 2          - 近期访问的页面
  代 1          - 较少访问的页面
  代 0 (最旧)   - 很少访问的页面 <- 优先 demote/回收
```

当代 0 的页面需要回收时，在内存分层模式下优先选择 demote（将其迁移到 CXL/PMEM），而非直接 swap。

### 17.4 MGLRU 的 LRU_GEN_PROMOTED 标记

`mm/vmscan.c` 中（在使用 MGLRU 的路径），当慢速层的热页通过 AutoNUMA promote 到 DRAM 后，该页面会被放入 MGLRU 的最新代（而非插入 active 链表）：

```
promote 后的 folio 处理：
promote 成功 -> 新 folio 在 DRAM 节点的 MGLRU 中 -> 插入最新代（max_seq 代）
             -> 等同于"刚刚被访问"，避免立即被 demote 回慢速层
```

这防止了 promote-demote 的抖动：刚 promote 的页面不会被立即视为冷页再次 demote。

### 17.5 分层内存下的 LRU 扫描策略调整

在内存分层模式下，内核对不同层级节点的 LRU 扫描策略有所调整：

- **顶层（DRAM）节点**：正常的 LRU 扫描和回收，目标是将冷页 demote 到下层。
- **慢速层（CXL/PMEM）节点**：主要关注热页（通过访问时间判断），将其 promote 到 DRAM；对真正的冷页执行 swap。

`mm/vmscan.c:4657`（MGLRU 的 read_ctrl_pos）：

```c
read_ctrl_pos(lruvec, LRU_GEN_ANON, MAX_NR_TIERS, swappiness, &sp);
read_ctrl_pos(lruvec, LRU_GEN_FILE, MAX_NR_TIERS, MAX_SWAPPINESS - swappiness, &pv);
```

MGLRU 的 `tier`（注意：这是 MGLRU 内部的"访问频度层"，用 `MAX_NR_TIERS = 4` 表示，与内存分层框架的 tier 是不同的概念）控制扫描的激进程度。

---

## 18. 内存策略（mempolicy）与分层感知

### 18.1 mempolicy 在顶层节点上的特殊处理

`mm/mempolicy.c:855`

```c
/*
 * Skip scanning top tier node if normal numa balancing is disabled
 */
if (!(sysctl_numa_balancing_mode & NUMA_BALANCING_NORMAL) &&
    node_is_toptier(nid))
    return false;
```

这段代码位于 `should_numa_scan_memory()` 函数中（判断是否需要对某 VMA 进行 NUMA 扫描）。含义是：

- 如果禁用了传统 NUMA 均衡（`NUMA_BALANCING_NORMAL`），则跳过顶层节点的扫描，避免无谓的开销；
- 只扫描慢速层节点上的热页（这是 `NUMA_BALANCING_MEMORY_TIERING` 模式的核心）。

### 18.2 慢速层节点的访问时间记录

`mm/mempolicy.c:869`

```c
if (folio_use_access_time(folio))
    folio_xchg_access_time(folio, jiffies_to_msecs(jiffies));
```

在页表扫描（`change_prot_numa`）阶段，对慢速层上的 folio 记录当前时间戳。这是 hint fault latency 计算的起点：

```
时间轴：
  [扫描时刻]                    [hint fault 时刻]
       |                               |
       | folio_xchg_access_time(t0)   |
       |                               | numa_hint_fault_latency()
       |                               | latency = t1 - t0
       +-------------------------------+
              ^                     ^
              t0（扫描时间戳）       t1（fault 时间）

latency < hot_threshold => 页面是热的，可以 promote
latency >= hot_threshold => 页面是冷的，不 promote
```

### 18.3 分层感知的页面放置（mempolicy interleave 与 prefer）

当应用使用 `mbind()`/`set_mempolicy()` 指定内存策略时，内存分层框架会影响实际分配行为：

- `MPOL_BIND`：绑定到特定节点（如 CXL 节点），页面直接分配在该节点，不走 promote/demote 路径（除非手动开启）
- `MPOL_PREFERRED`：优先分配到指定节点，但可以 fallback 到其他节点
- `MPOL_INTERLEAVE`：在多个节点间交叉分配，在多 CXL 节点场景中可提高聚合带宽

对于内存分层感知的 `MPOL_PREFERRED_MANY`，内核会在偏好节点集合内优先选择顶层节点：

```c
// 分配时的节点选择倾向：
// DRAM 节点 > CXL 节点（在同一 MPOL_PREFERRED_MANY 的 nodemask 内）
```

---

## 19. memcg cgroup 接口与内存层级控制

### 19.1 memcg 对 demotion 目标的过滤

`mm/memcontrol.c:5651`

```c
void mem_cgroup_node_filter_allowed(struct mem_cgroup *memcg, nodemask_t *mask)
{
    nodemask_t allowed;

    if (!memcg)
        return;

    /*
     * Since this interface is intended for use by migration paths, and
     * reclaim and migration are subject to race conditions such as changes
     * in effective_mems and hot-unpluging of nodes, inaccurate allowed
     * mask is acceptable.
     */
    cpuset_nodes_allowed(memcg->css.cgroup, &allowed);
    nodes_and(*mask, *mask, allowed);
}
```

这个函数的作用是：将 demotion 目标节点集限制在 cgroup 的 cpuset 允许节点内。具体流程：

```
demote_folio_list()
  -> node_get_allowed_targets() -> lower_tier_mask（所有下层节点）
  -> mem_cgroup_node_filter_allowed() -> 与 cpuset 的 mems_allowed 取交集
  -> 最终 allowed_mask = 下层节点 ∩ cgroup 允许节点
```

### 19.2 cgroup 内存分层的隔离效果

如果一个 cgroup 的 cpuset 只绑定了 DRAM 节点（如 node 0,1），而没有包含 CXL 节点（如 node 2），则该 cgroup 内的内存**永远不会 demote 到 CXL 节点**，即使全局 demotion 是开启的。

```
场景：2 个 cgroup 的分层策略不同

cgroup A (cpuset.mems = 0,1,2):  允许 demote 到 CXL (node 2)
cgroup B (cpuset.mems = 0,1):    只使用 DRAM，不允许 demote 到 CXL

内存压力下的处理：
- cgroup A 的冷页 -> demote 到 CXL node 2
- cgroup B 的冷页 -> 只能 swap（因为 CXL 节点被 cpuset 过滤掉）
```

### 19.3 mem_cgroup_get_nr_swap_pages 与 demote

`mm/vmscan.c:363`

```c
static inline bool can_reclaim_anon_pages(struct mem_cgroup *memcg,
                                          int nid, struct scan_control *sc)
{
    if (memcg == NULL) {
        if (get_nr_swap_pages() > 0)
            return true;
    } else {
        if (mem_cgroup_get_nr_swap_pages(memcg) > 0)
            return true;
    }
    return can_demote(nid, sc, memcg);
}
```

对于 memcg 的 swap 配额管理：
- `mem_cgroup_get_nr_swap_pages()` 检查该 memcg 是否还有 swap 配额
- 如果 swap 配额耗尽但 demote 可用，匿名页通过 demote"回收"，不计入 swap 配额

这使得在有 CXL 内存的系统上，可以通过限制 memcg 的 swap 配额（甚至设为 0）来**强制匿名页使用 demote 路径**，完全绕开磁盘 swap，提高性能。

### 19.4 内存层级的 cgroup 控制示例

```bash
# 创建两个 cgroup，分别配置不同的内存层级策略

# 高性能 cgroup：仅使用 DRAM
mkdir /sys/fs/cgroup/high_perf
echo "0,1" > /sys/fs/cgroup/high_perf/cpuset.mems
echo "0" > /sys/fs/cgroup/high_perf/memory.swap_max  # 禁止 swap

# 扩展内存 cgroup：允许使用 CXL
mkdir /sys/fs/cgroup/extended
echo "0,1,2" > /sys/fs/cgroup/extended/cpuset.mems
echo "max" > /sys/fs/cgroup/extended/memory.swap_max

# 检查 demotion 是否开启
cat /sys/kernel/mm/numa/demotion_enabled
echo 1 > /sys/kernel/mm/numa/demotion_enabled
```

---

## 20. DAMON 与内存分层的协作

### 20.1 DAMON 简介

DAMON（Data Access Monitor）是 Linux 5.15 引入的数据访问监控框架，通过轻量级采样机制（不追踪每次访问，而是定期扫描）来识别热/冷内存区域，为内存管理决策提供访问模式信息。

DAMON 的核心文件：

- `mm/damon/core.c`：DAMON 核心框架，定义监控循环、区域管理
- `mm/damon/paddr.c`：物理地址空间操作接口（`DAMON_OPS_PADDR`）
- `mm/damon/vaddr.c`：虚拟地址空间操作接口（`DAMON_OPS_VADDR`）
- `mm/damon/reclaim.c`：基于 DAMON 的内存回收
- `mm/damon/lru_sort.c`：基于 DAMON 的 LRU 排序

### 20.2 DAMON-based Memory Tiering 工作流

DAMON 提供两种与内存分层协作的机制：

**1. DAMON Reclaim（`mm/damon/reclaim.c`）**

DAMON Reclaim 监控物理内存的访问频率，对"冷"区域执行页面回收。在有慢速内存（CXL/PMEM）且 demotion 开启的系统上，"回收"冷页时会优先 demote 而非 swap（因为 `shrink_folio_list` 的 demote-first 逻辑）。

**2. DAMON LRU Sort（`mm/damon/lru_sort.c`）**

DAMON LRU Sort 通过监控访问模式，主动将热页移到 active LRU 列表顶部，将冷页移到 inactive LRU 列表底部。这加速了内核 LRU 扫描识别冷热页的过程，使 demote/promote 决策更准确。

### 20.3 DAMON 的采样机制

DAMON 使用"采样区域（sampling region）"方法，定期清除页表 accessed 位，然后检查哪些区域再次被访问：

```
DAMON 监控周期（以 paddr 操作为例）：

第 1 步：标记期（aggr_interval）
  for_each_damon_region:
    清除 region 的 PTE/PMD/PUD accessed 位

第 2 步：采样期（sample_interval）
  for_each_damon_region:
    检查 accessed 位是否被置位
    更新 region->nr_accesses 计数

第 3 步：聚合期（aggr_interval）
  根据 nr_accesses 判断区域的热度
  触发 DAMOS（DAMON-based Operation Schemes）动作：
    - coldest region: reclaim / demote
    - hottest region: mark for promote / mlock
```

### 20.4 DAMON 与 AutoNUMA 的互补性

DAMON 和 AutoNUMA 在内存分层中扮演不同角色：

```
访问粒度对比：
+------------------+------------------+------------------+
| 机制             | 粒度             | 延迟             |
+------------------+------------------+------------------+
| AutoNUMA         | 单 page/folio    | hint fault 驱动  |
|                  | （PROT_NONE 陷阱）| （精确但有开销）  |
+------------------+------------------+------------------+
| DAMON            | region（可变大小）| 定期采样         |
|                  | （粗粒度但低开销）| （低开销但不精确）|
+------------------+------------------+------------------+

协作方式：
DAMON 识别大范围的冷区域 -> 触发 DAMOS 对整个 region 做 demote
AutoNUMA 识别慢速层热 page -> 触发 NUMA hint fault 做 promote
```

### 20.5 使用 DAMON 辅助内存分层的示例

```bash
# 使用 DAMON sysfs 接口配置内存分层助手

# 1. 创建 DAMON 上下文
mkdir /sys/kernel/mm/damon/admin/kdamonds/0/contexts/0

# 2. 配置 DAMON 操作为物理地址空间
echo paddr > /sys/kernel/mm/damon/admin/kdamonds/0/contexts/0/ops

# 3. 添加目标（整个物理内存）
mkdir /sys/kernel/mm/damon/admin/kdamonds/0/contexts/0/targets/0

# 4. 配置 DAMOS 方案：对 10 秒内无访问的页面执行 pageout（触发 demote-first 逻辑）
mkdir /sys/kernel/mm/damon/admin/kdamonds/0/contexts/0/schemes/0
echo 0 > .../schemes/0/access_pattern/nr_accesses/min
echo 0 > .../schemes/0/access_pattern/nr_accesses/max
echo 10000000 > .../schemes/0/age/min     # 最少保留 10 秒
echo max > .../schemes/0/age/max
echo pageout > .../schemes/0/action       # 触发回收（优先 demote）

# 5. 启动监控
echo on > /sys/kernel/mm/damon/admin/kdamonds/0/state
```

---

## 21. MHP_MEMMAP_ON_MEMORY：慢速内存自托管 page 结构体

### 21.1 问题背景

每 4KB 的物理内存页需要一个 64 字节的 `struct page`（在 64 位内核上）。这意味着：

- 1 TB 的 CXL 内存需要约 **16 GB** 的 `struct page` 数组
- 如果这 16 GB 的元数据全部放在 DRAM 中，会占用宝贵的 DRAM 空间

### 21.2 `MHP_MEMMAP_ON_MEMORY` 的原理

`include/linux/memory_hotplug.h:55`

```c
/*
 * We want memmap (struct page array) to be self contained.
 * To do so, we will use the beginning of the hot-added range to build
 * the page tables for the memmap array that describes the entire range.
 * Only selected architectures support it with SPARSE_VMEMMAP.
 * This is only a hint, the core kernel can decide to not do this based on
 * different alignment checks.
 */
#define MHP_MEMMAP_ON_MEMORY   ((__force mhp_t)BIT(1))
```

启用此标志后，内核将 CXL/PMEM 内存范围开头的部分空间用于存储该范围自身的 `struct page` 数组：

```
CXL 内存物理地址空间（1 TB）：
+------------------+------------------------------------------+
| struct page 数组 |      实际可用内存                         |
| （约 16 GB）      |      （约 984 GB）                        |
+------------------+------------------------------------------+
^
MHP_MEMMAP_ON_MEMORY 将此部分存储在 CXL 内存自身中
（原本这 16 GB 的元数据会占用 DRAM）
```

### 21.3 DAX kmem 中的使用

`drivers/dax/kmem.c:170`

```c
mhp_flags = MHP_NID_IS_MGID;
if (dev_dax->memmap_on_memory)
    mhp_flags |= MHP_MEMMAP_ON_MEMORY;

rc = add_memory_driver_managed(data->mgid, range.start,
        range_len(&range), kmem_name, mhp_flags);
```

`dev_dax->memmap_on_memory` 标志通过 sysfs 接口 `/sys/bus/dax/devices/daxN.M/memmap_on_memory` 控制。

### 21.4 性能影响分析

启用 `MHP_MEMMAP_ON_MEMORY` 的权衡：

**优点**：
- 节省约 1.5% 的 DRAM 空间（1 TB CXL 节省 ~16 GB DRAM）
- 使 CXL 内存更加"自给自足"

**缺点**：
- `struct page` 访问延迟增加（从 DRAM 的 70ns 变为 CXL 的 200-300ns）
- 影响的操作：`page_to_pfn`、`pfn_to_page`、页面引用计数、LRU 链表操作等

对于大多数工作负载，`struct page` 的访问频率不高，此性能影响可接受。但在 page_fault 密集型工作负载中，建议评估后再决定是否开启。

### 21.5 架构支持条件

`MHP_MEMMAP_ON_MEMORY` 仅在以下条件同时满足时有效：

- 架构支持 `SPARSE_VMEMMAP`（x86_64、arm64 均支持）
- 内存范围足够大（至少 `memory_block_size_bytes()` 的整数倍）
- 内存对齐正确

可通过 `mhp_supports_memmap_on_memory()` (`include/linux/memory_hotplug.h:76`) 检查当前系统是否支持。

---

## 22. 内存热插拔生命周期管理

### 22.1 内存块（memory block）与 NUMA 节点的关系

```
物理内存地址空间：
+-----+-----+-----+-----+
| blk0| blk1| blk2| blk3|  每个 memory block = 128 MB（默认）
+--+--+--+--+--+--+--+--+
   |     |     |     |
   v     v     v     v
  node0 node0 node2 node2   每个 block 属于一个 NUMA 节点
```

### 22.2 CXL 内存上线流程详解

```
用户层                    内核层

ndctl create-namespace    ->  dev_dax 设备创建
ndctl reconfigure-namespace \
  --mode devdax --human    ->  DAX 设备重配置

daxctl reconfigure-device \
  --mode system-ram        ->  dev_dax_kmem_probe()
  [或 modprobe kmem]            |
                                +-> mt_calc_adistance(nid, &adist)
                                |   (调用 HMAT/CXL 算法)
                                |
                                +-> init_node_memory_type(nid, mtype)
                                |
                                +-> add_memory_driver_managed()
                                |   for_each range:
                                |     online_pages()
                                |       -> NODE_ADDED_FIRST_MEMORY (首个 block)
                                |       -> memtier_hotplug_callback()
                                |          set_node_memory_tier(nid)
                                |          establish_demotion_targets()
                                |
                                v
                           CXL NUMA 节点上线完成
                           /sys/bus/memory_tiering/devices/memory_tier22/nodelist
                           包含新节点编号
```

### 22.3 内存离线与 demotion 目标更新

当 CXL 内存节点离线时，必须确保没有页面仍在 demotion 路径中指向该节点：

```
内存块离线（offline_pages）
  -> NODE_REMOVED_LAST_MEMORY（最后一个 block 离线）
  -> memtier_hotplug_callback(NODE_REMOVED_LAST_MEMORY)
       -> clear_node_memory_tier(nid)
            -> rcu_assign_pointer(pgdat->memtier, NULL)
            -> synchronize_rcu()  // 等待所有 RCU 读者完成
            -> 从 memory_dev_type->nodes 中移除该节点
       -> establish_demotion_targets()
            // 重新计算，不再包含已离线的节点
```

`synchronize_rcu()` 在 `clear_node_memory_tier()` 中的使用（`mm/memory-tiers.c:603`）是关键的安全措施，确保在清除节点的 memtier 指针后，没有正在进行的 demotion 会错误地向已离线节点分配页面。

### 22.4 memory_group 的作用

`drivers/dax/kmem.c:132`

```c
rc = memory_group_register_static(numa_node, PFN_UP(total_len));
data->mgid = rc;
```

memory group 是将多个物理地址范围聚合为一个逻辑内存组的机制。`MHP_NID_IS_MGID` 标志告知热插拔代码：`mgid`（memory group ID）指定了 NUMA 节点，而非直接使用 `nid`。

这对于 CXL 内存尤为重要：一个 CXL 设备可能提供多个不连续的物理地址范围，但它们都属于同一个 NUMA 节点（通过 memory_group 关联）。

---

## 23. 实际部署案例与调优建议

### 23.1 典型拓扑：2 CPU + 4 DRAM + 2 CXL

```
典型服务器内存拓扑：

+--------+          +--------+
| CPU 0  |----+-----|  CPU 1  |
| DRAM   |    |     |  DRAM  |
| Node 0 |    |     | Node 1 |
| 256 GB |    |     | 256 GB |
+--------+    |     +--------+
              |
              | PCIe/CXL 总线
              |
        +-----+-----+
        |           |
   +----+----+  +----+----+
   | CXL 卡 A|  | CXL 卡 B|
   | Node 2  |  | Node 3  |
   | 512 GB  |  | 512 GB  |
   +---------+  +---------+

NUMA 距离矩阵：
node  0    1    2    3
   0  10   21  100  100
   1  21   10  100  100
   2 100  100   10   40
   3 100  100   40   10

内存分层：
tier0 (DRAM): node 0,1  adistance=512
tier1 (CXL):  node 2,3  adistance=2816

demotion 目标：
node 0 -> preferred: node 2 (距离100)
node 1 -> preferred: node 3 (距离100)
```

### 23.2 基础配置步骤

```bash
# 1. 确认 CXL 内存已上线
numactl --hardware
cat /sys/bus/memory_tiering/devices/*/nodelist

# 2. 开启内存分层 demotion
echo 1 > /sys/kernel/mm/numa/demotion_enabled

# 3. 开启内存分层感知的 NUMA 均衡（promote 功能）
echo 3 > /proc/sys/kernel/numa_balancing
# 3 = NUMA_BALANCING_NORMAL(1) | NUMA_BALANCING_MEMORY_TIERING(2)

# 4. 调整热度阈值（单位：毫秒，默认 1000ms）
# 降低阈值：更激进的 promote（更多热页被提升）
# 提高阈值：更保守的 promote（只有非常热的页面才提升）
echo 500 > /proc/sys/kernel/numa_balancing_hot_threshold_ms

# 5. 调整 promote 速率限制（单位：MB/s，默认 65536）
echo 32768 > /proc/sys/kernel/numa_balancing_promote_rate_limit_MBps

# 6. 可选：配置 memmap_on_memory 节省 DRAM
echo 1 > /sys/bus/dax/devices/dax0.0/memmap_on_memory
# 需要在 kmem 绑定之前设置
```

### 23.3 监控内存分层效果

```bash
# 实时监控 promote/demote 统计
watch -n1 'grep -E "pgdemote|pgpromote|numa_page_migrate|numa_hint" /proc/vmstat'

# 典型输出：
pgdemote_kswapd              1234567   # kswapd 触发的降级页数
pgdemote_direct              89012     # 直接回收触发的降级页数
pgpromote_success            456789    # 成功升级的页数
pgpromote_candidate          500000    # 候选升级页数（含被速率限制拒绝的）
pgpromote_candidate_nrl      100000    # 无速率限制的快速路径 promote 数
NUMA_hint_faults            5000000   # NUMA hint fault 总次数

# 检查各 NUMA 节点内存使用
numastat -m

# 查看 demotion 目标配置（内核启动时打印，或重新触发）
dmesg | grep "Demotion targets"
```

### 23.4 工作负载类型与调优策略

**内存密集型批处理（如 Spark、Flink）**

```
特点：工作集大、访问模式相对固定
推荐配置：
- numa_demotion_enabled = 1
- numa_balancing = 2 (MEMORY_TIERING only，不开 NORMAL)
- hot_threshold = 2000ms（提高阈值，减少无意义 promote）
- promote_rate_limit = 16384 MB/s（降低速率限制，避免迁移影响作业）
```

**延迟敏感型服务（如数据库、缓存）**

```
特点：工作集小、访问模式随机热点
推荐配置：
- numa_demotion_enabled = 1
- numa_balancing = 3 (NORMAL + MEMORY_TIERING)
- hot_threshold = 200ms（降低阈值，快速提升热页）
- promote_rate_limit = 65536 MB/s（高速率，快速响应访问模式变化）
- 考虑使用 DAMON + DAMOS 对冷区域主动 demote
```

**混合工作负载（如云环境多租户）**

```
特点：不同 cgroup 工作特性差异大
推荐配置：
- 顶层 cgroup：cpuset.mems 包含 DRAM + CXL 节点，开启 demotion
- 高 SLA cgroup：cpuset.mems 只含 DRAM 节点，禁止 demote 到 CXL
- 通过 memory.swap_max = 0 对特定 cgroup 强制 demote 代替 swap
```

### 23.5 性能基准测试建议

测试内存分层效果时，推荐使用以下工具：

```bash
# 1. memhog：生成内存压力，观察 demote/promote 行为
memhog --node=0 200g &   # 在 DRAM 节点 0 分配 200G，触发 demote

# 2. numactl + stress-ng：绑定工作负载到特定 NUMA 节点
numactl --cpunodebind=0 --membind=2 stress-ng --vm 4 --vm-bytes 100G

# 3. 观察迁移统计
grep -E "pgdemote|pgpromote" /proc/vmstat

# 4. perf stat 观察 NUMA 相关事件
perf stat -e dTLB-load-misses,node-load-misses,node-store-misses \
           -- your_workload

# 5. vmstat 观察 si/so (swap in/out) 是否减少
vmstat 1 60 | tee vmstat_log.txt
```

---

## 24. 常见问题与陷阱分析

### 24.1 为什么开启 demotion 后 swap 减少了？

预期现象：`/proc/vmstat` 中 `pswpout` 减少，`pgdemote_kswapd` 增加。

原因：`can_reclaim_anon_pages()` 将 `can_demote()` 视为与 swap 等价的"可回收"条件。内存压力下，内核优先选择 demote（通过 `do_demote_pass` 逻辑），只有 demote 失败（CXL 内存也满了）才会转向 swap。

### 24.2 为什么 promote 统计很低？

可能原因：

1. **`numa_balancing` 未开启 MEMORY_TIERING 位**：检查 `/proc/sys/kernel/numa_balancing` 是否包含 bit 1（值 2 或 3）。

2. **工作集完全驻留在 DRAM**：如果未发生 demotion，CXL 层没有热页，自然没有 promote。

3. **热度阈值过高**：页面访问间隔大于 `hot_threshold`，被认定为冷页不 promote。

4. **速率限制触发**：`pgpromote_candidate` 远大于 `pgpromote_success`，说明速率限制在起作用，可适当调高 `promote_rate_limit`。

5. **目标 DRAM 节点内存不足**：`migrate_misplaced_folio_prepare()` 因 `migrate_balanced_pgdat()` 返回 false 而拒绝 promote。

### 24.3 DRAM 节点频繁 OOM 而 CXL 有空闲？

原因：demotion 默认关闭（`numa_demotion_enabled = false`），内核不会自动将冷页 demote 到 CXL，导致 DRAM 用尽触发 OOM。

解决方案：
```bash
echo 1 > /sys/kernel/mm/numa/demotion_enabled
```

注意：开启后可能有短暂的 kswapd 活跃期（触发之前积累的冷页 demote），属于正常现象。

### 24.4 adistance 计算错误导致 CXL 被当作 DRAM

症状：CXL 内存节点出现在 `memory_tier4`（DRAM tier）而非 `memory_tier22`（CXL tier）。

可能原因：

1. **`default_dram_perf_error = true`**：DRAM 节点间性能差异超过 10%，导致 adistance 算法被禁用，所有节点 fallback 到 DRAM 基准 adistance（576）。检查：
   ```bash
   dmesg | grep "memory-tiers: the performance of DRAM node"
   dmesg | grep "disable default DRAM node performance"
   ```

2. **HMAT/CDAT 未提供性能数据**：CXL 固件未实现 CDAT，导致 adistance 使用默认值 2880，而 HMAT 也未提供该节点的数据。通过检查 `dmesg | grep "acpi/hmat"` 和 CXL 设备属性确认。

3. **adistance 值恰好落在 DRAM chunk 范围**：如果计算出的 adistance 在 [512, 640) 范围内，会被归入 DRAM tier。这通常是 CXL 硬件延迟过低（接近 DRAM 延迟）的高性能 CXL 设备。

### 24.5 内存热移除失败（remove_memory 返回 -EBUSY）

原因：有页面无法迁移（被 pin 住、有 DMA 映射等）。

解决步骤：
```bash
# 1. 先将内存块标记为 offline（会尝试迁移上面的页面）
for memblock in /sys/bus/memory/devices/memory{N..M}; do
    echo offline > $memblock/state
done

# 2. 确认全部 offline 后，再解绑驱动
echo dax0.0 > /sys/bus/dax/drivers/device_dax/unbind

# 3. 如果某些块无法 offline，查看原因
echo offline > /sys/bus/memory/devices/memoryN/state
# 若失败，查看 /sys/bus/memory/devices/memoryN/valid_zones
# 确认 kernel page 是否在该 block（---> 无法在线迁移）
```

---

## 25. 内核配置选项速查

### 25.1 内存分层相关 Kconfig

| 配置项 | 说明 | 依赖 |
|--------|------|------|
| `CONFIG_NUMA` | NUMA 支持（内存分层的基础） | 架构相关 |
| `CONFIG_MIGRATION` | 页面迁移（demote/promote 的核心） | `CONFIG_NUMA` |
| `CONFIG_NUMA_BALANCING` | AutoNUMA 均衡（promote 触发机制） | `CONFIG_NUMA` |
| `CONFIG_MEMORY_HOTPLUG` | 内存热插拔（CXL/PMEM 动态上线） | 架构相关 |
| `CONFIG_MEMORY_HOTREMOVE` | 内存热移除 | `CONFIG_MEMORY_HOTPLUG` |
| `CONFIG_LRU_GEN` | MGLRU（与分层协作的新型 LRU） | 可选 |
| `CONFIG_DAMON` | DAMON 数据访问监控框架 | 可选 |
| `CONFIG_DAMON_PADDR` | DAMON 物理地址空间操作接口 | `CONFIG_DAMON` |
| `CONFIG_DEV_DAX_KMEM` | DAX kmem 驱动（CXL/PMEM 接入系统 RAM） | `CONFIG_DEV_DAX` |
| `CONFIG_CXL_BUS` | CXL 总线驱动 | 可选 |
| `CONFIG_ACPI_HMAT` | ACPI HMAT 解析（提供 adistance 数据） | `CONFIG_ACPI` |

### 25.2 重要的 sysctl 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `/sys/kernel/mm/numa/demotion_enabled` | `false` | 全局 demotion 开关 |
| `/proc/sys/kernel/numa_balancing` | `1` | AutoNUMA 模式（0/1/2/3） |
| `/proc/sys/kernel/numa_balancing_scan_period_min_ms` | `1000` | NUMA 扫描最小周期（ms） |
| `/proc/sys/kernel/numa_balancing_scan_period_max_ms` | `60000` | NUMA 扫描最大周期（ms） |
| `/proc/sys/kernel/numa_balancing_scan_size_mb` | `256` | 每次扫描大小（MB） |
| `/proc/sys/kernel/numa_balancing_hot_threshold_ms` | `1000` | 热度阈值（ms） |
| `/proc/sys/kernel/numa_balancing_promote_rate_limit_MBps` | `65536` | promote 速率上限（MB/s） |
| `/proc/sys/vm/swappiness` | `60` | swap 倾向（影响 swap vs demote 的平衡） |

---

## 附录：关键常量与符号速查

| 符号 | 值 | 含义 | 定义位置 |
|------|----|------|---------|
| `MEMTIER_CHUNK_BITS` | 7 | tier 大小的位数 | `include/linux/memory-tiers.h:13` |
| `MEMTIER_CHUNK_SIZE` | 128 | 每个 tier 覆盖的 adistance 范围 | `include/linux/memory-tiers.h:14` |
| `MEMTIER_ADISTANCE_DRAM` | 576 | 标准 DRAM 的 adistance 基准值 | `include/linux/memory-tiers.h:21` |
| `MEMTIER_DEFAULT_DAX_ADISTANCE` | 2880 | DAX 设备默认 adistance（DRAM×5） | `drivers/dax/kmem.c:24` |
| `numa_demotion_enabled` | false | demote 全局开关 | `mm/memory-tiers.c:939` |
| `NUMA_BALANCING_NORMAL` | 0x1 | 传统 NUMA 均衡模式 | `include/linux/sched/sysctl.h:23` |
| `NUMA_BALANCING_MEMORY_TIERING` | 0x2 | 内存分层 NUMA 均衡模式 | `include/linux/sched/sysctl.h:24` |
| `MR_DEMOTION` | 枚举值 | 迁移原因：降级 | `include/linux/migrate_mode.h:26` |
| `MR_NUMA_MISPLACED` | 枚举值 | 迁移原因：NUMA 错位（promote） | `include/linux/migrate_mode.h:23` |
| `PGDEMOTE_KSWAPD` | 统计项 | kswapd 触发的降级页数 | `include/linux/mmzone.h:254` |
| `PGPROMOTE_SUCCESS` | 统计项 | 升级成功页数 | `include/linux/mmzone.h:236` |
| `PGPROMOTE_CANDIDATE` | 统计项 | 升级候选页数 | `include/linux/mmzone.h:242` |
| `PGPROMOTE_CANDIDATE_NRL` | 统计项 | 无速率限制的升级候选页数 | `include/linux/mmzone.h:251` |
| `N_MEMORY` | 枚举值 | 节点有任何类型内存 | `include/linux/nodemask.h:393` |
| `N_NORMAL_MEMORY` | 枚举值 | 节点有 ZONE_NORMAL 内存 | `include/linux/nodemask.h:387` |
| `N_CPU` | 枚举值 | 节点有 CPU | `include/linux/nodemask.h:394` |
| `ACCESS_COORDINATE_CPU` | 枚举值 | CPU 侧访问坐标（HMAT Access Class 1） | `include/linux/node.h:44` |
| `MHP_MEMMAP_ON_MEMORY` | BIT(1) | page 结构体存于慢速内存自身 | `include/linux/memory_hotplug.h:55` |
| `sysctl_numa_balancing_hot_threshold` | 1000ms | 热度阈值（ms） | `kernel/sched/fair.c:1523` |

---

## 附录：参考源文件

- `mm/memory-tiers.c` — 内存分层框架核心实现
- `include/linux/memory-tiers.h` — 分层框架对外 API 声明
- `include/linux/nodemask.h` — `node_states` 枚举（N_MEMORY、N_NORMAL_MEMORY 等）
- `include/linux/node.h` — `access_coordinate` 结构体、`ACCESS_COORDINATE_*` 枚举
- `include/linux/memory_hotplug.h` — `MHP_MEMMAP_ON_MEMORY` 等热插拔标志
- `include/linux/mmzone.h` — `pglist_data`（含 `memtier`、NUMA 均衡字段）、VM 统计项枚举
- `mm/vmscan.c` — 页面回收，demote 触发点（`shrink_folio_list`、`demote_folio_list`、`can_demote`）
- `mm/migrate.c` — 页面迁移核心，`migrate_misplaced_folio`（promote）、`alloc_migration_target`
- `mm/mempolicy.c` — NUMA 内存策略，`should_numa_scan_memory` 与顶层节点处理
- `mm/memcontrol.c` — memcg 与 demotion 目标过滤，`mem_cgroup_node_filter_allowed`
- `drivers/dax/kmem.c` — DAX kmem 驱动，CXL/PMEM 接入系统 RAM
- `drivers/cxl/core/region.c` — CXL region 管理，adistance 算法注册
- `drivers/acpi/numa/hmat.c` — ACPI HMAT 解析，默认 DRAM 性能设置
- `kernel/sched/fair.c` — NUMA 均衡热度阈值、速率限制
- `mm/damon/core.c`、`mm/damon/reclaim.c`、`mm/damon/lru_sort.c` — DAMON 框架
- `include/linux/migrate_mode.h` — `migrate_reason` 枚举

*由 Claude Code 分析生成*

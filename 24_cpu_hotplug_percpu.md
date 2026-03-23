# Linux CPU 热插拔与 per-CPU 机制深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`kernel/cpu.c` | `mm/percpu.c` | `include/linux/percpu.h`

---

## 目录

1. [SMP 与 CPU 拓扑](#1-smp-与-cpu-拓扑)
2. [per-CPU 变量机制](#2-per-cpu-变量机制)
3. [CPU 热插拔框架](#3-cpu-热插拔框架)
4. [CPU offline 流程](#4-cpu-offline-流程)
5. [CPU 热插拔与调度器](#5-cpu-热插拔与调度器)
6. [NUMA 感知内存分配](#6-numa-感知内存分配)
7. [自动 NUMA 均衡](#7-自动-numa-均衡)
8. [CPU 频率与拓扑：schedutil](#8-cpu-频率与拓扑schedutil)
9. [CPU 隔离机制](#9-cpu-隔离机制)
10. [调试工具](#10-调试工具)
11. [关键文件目录索引](#11-关键文件目录索引)
12. [CPU 热插拔状态机深度剖析](#12-cpu-热插拔状态机深度剖析)
13. [cpu_up 与 cpu_down 完整调用链](#13-cpu_up-与-cpu_down-完整调用链)
14. [cpuhp_setup_state 回调注册机制](#14-cpuhp_setup_state-回调注册机制)
15. [Per-CPU 变量底层内存布局](#15-per-cpu-变量底层内存布局)
16. [动态 Per-CPU 分配器 pcpu_alloc 深度分析](#16-动态-per-cpu-分配器-pcpu_alloc-深度分析)
17. [静态 Per-CPU 与动态 Per-CPU 对比](#17-静态-per-cpu-与动态-per-cpu-对比)
18. [SMP 感知的 Per-CPU 操作](#18-smp-感知的-per-cpu-操作)
19. [CPU Offline 时的资源迁移](#19-cpu-offline-时的资源迁移)
20. [NUMA 节点热插与内存通知链](#20-numa-节点热插与内存通知链)
21. [Per-CPU 在调度器中的应用](#21-per-cpu-在调度器中的应用)
22. [Per-CPU 在网络栈中的应用](#22-per-cpu-在网络栈中的应用)
23. [Per-CPU 在内存分配器中的应用](#23-per-cpu-在内存分配器中的应用)
24. [CPU 掩码与 CPU 状态管理](#24-cpu-掩码与-cpu-状态管理)
25. [热插拔锁机制](#25-热插拔锁机制)
26. [Per-CPU 分配器的内存回收与平衡](#26-per-cpu-分配器的内存回收与平衡)
27. [x86 架构的 Per-CPU 实现细节](#27-x86-架构的-per-cpu-实现细节)
28. [热插拔调试与故障注入](#28-热插拔调试与故障注入)
29. [实际性能优化案例](#29-实际性能优化案例)
30. [综合数据流汇总](#30-综合数据流汇总)

---

## 1. SMP 与 CPU 拓扑

### 1.1 物理拓扑层次

现代多处理器系统呈现严格的层次化拓扑结构：

```
+----------------------------------------------------------+
|                     物理机器 (Machine)                    |
|  +--------------------+    +--------------------+        |
|  |  NUMA Node 0       |    |  NUMA Node 1       |        |
|  |  +-------------+   |    |  +-------------+   |        |
|  |  | Package/Die |   |    |  | Package/Die |   |        |
|  |  | +--------+  |   |    |  | +--------+  |   |        |
|  |  | | Core 0 |  |   |    |  | | Core 0 |  |   |        |
|  |  | | HT0 HT1|  |   |    |  | | HT0 HT1|  |   |        |
|  |  | +--------+  |   |    |  | +--------+  |   |        |
|  |  | | Core 1 |  |   |    |  | | Core 1 |  |   |        |
|  |  | | HT2 HT3|  |   |    |  | | HT2 HT3|  |   |        |
|  |  | +--------+  |   |    |  | +--------+  |   |        |
|  |  +-------------+   |    |  +-------------+   |        |
|  |  Local Memory      |    |  Local Memory      |        |
|  +--------------------+    +--------------------+        |
|         |                           |                    |
|         +----------- QPI/UPI -------+                    |
+----------------------------------------------------------+
```

内核通过以下宏访问拓扑信息（`include/linux/topology.h`）：

| 宏 / 函数 | 含义 |
|-----------|------|
| `topology_physical_package_id(cpu)` | 物理封装 ID（Socket ID） |
| `topology_core_id(cpu)` | 核心 ID |
| `topology_sibling_cpumask(cpu)` | 超线程兄弟 CPU 掩码（SMT） |
| `topology_core_cpumask(cpu)` | 同一物理核的 CPU 掩码 |
| `topology_die_cpumask(cpu)` | 同一 Die 的 CPU 掩码 |
| `cpu_to_node(cpu)` | CPU 所属 NUMA 节点 |
| `numa_node_id()` | 当前 CPU 的 NUMA 节点 |

`numa_node_id()` 的实现（`include/linux/topology.h:84`）：

```c
static inline int numa_node_id(void)
{
    return raw_cpu_read(numa_node);
}
```

通过 per-CPU 变量 `numa_node` 直接读取，无需任何锁或额外计算。

### 1.2 NUMA 节点距离

NUMA 节点间的访问代价通过"距离"量化，符合 ACPI 2.0 SLIT 规范（`include/linux/topology.h:45`）：

```c
#define LOCAL_DISTANCE      10   /* 本地节点访问 */
#define REMOTE_DISTANCE     20   /* 跨节点 1 hop */
#define RECLAIM_DISTANCE    30   /* 超过此距离，VM 不在远端节点回收内存 */
```

AMD EPYC 等多 Die 架构中，2-hop 距离可达 32，但实测证明允许跨节点负载均衡反而提升性能，因此可通过 `node_reclaim_distance` 调整阈值。

### 1.3 调度域层次

Linux 调度器将 CPU 拓扑映射到"调度域（sched_domain）"树，每个调度域对应一个层次的负载均衡范围（`kernel/sched/topology.c`）：

```
CPUHP_ONLINE
     |
     v
+--------------------------------------------+
|            调度域层次（示例：x86 双 Socket）  |
|                                             |
|  CPU0 --+-- SMT domain   (HT siblings)     |
|  CPU1 --+                                  |
|         |                                  |
|         +-- MC domain    (same core/L2)    |
|  CPU2 --+                                  |
|  CPU3 --+                                  |
|         |                                  |
|         +-- DIE domain   (same die/L3 LLC) |
|  CPU4..7--+                                |
|           |                                |
|           +-- NUMA domain (cross-socket)   |
+--------------------------------------------+
```

关键 per-CPU 调度域指针（`kernel/sched/topology.c:664`）：

```c
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_llc);         /* LLC 域 */
DEFINE_PER_CPU(struct sched_domain_shared __rcu *, sd_llc_shared);
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_numa);        /* NUMA 域 */
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_asym_packing);
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_asym_cpucapacity);
```

每次 CPU 热插拔后，`rebuild_sched_domains()` 重新构建调度域树（`kernel/sched/topology.c:262`）。

---

## 2. per-CPU 变量机制

### 2.1 为什么需要 per-CPU 变量

在 SMP 系统中，多个 CPU 频繁读写共享数据会导致严重的 **cacheline 争用（bounce）**：

```
没有 per-CPU 的情况：
+-------+          +-------+
| CPU0  |          | CPU1  |
| cache |          | cache |
+-------+          +-------+
    |   \          /   |
    |    \--> X <-/    |    X = 共享变量
    |     写 X -> 使    |    CPU0 写 X 后，CPU1 的
    |     CPU1 cacheline|    cacheline 失效，需要从
    |     失效           |    内存重新加载 -> 性能下降
    v                   v
+----------------------------+
|          Memory Bus        |
+----------------------------+

有 per-CPU 的情况：
+-------+          +-------+
| CPU0  |          | CPU1  |
| X@0   |          | X@1   |    每个 CPU 有自己的副本
+-------+          +-------+
  独立写              独立写     无 cacheline 争用
```

**典型使用场景**：
- 统计计数器（`vm_stat`、`sched_stat`）
- 内存分配器 freelist（`kmem_cache` per-CPU slab）
- 调度器 runqueue（每 CPU 一个 `struct rq`）
- 每 CPU 的调度域指针
- NUMA 节点 ID（`numa_node`）

### 2.2 静态声明与定义

源码：`include/linux/percpu-defs.h`

```c
/* 最基本的声明/定义 (percpu-defs.h:110,113) */
#define DECLARE_PER_CPU(type, name) \
    DECLARE_PER_CPU_SECTION(type, name, "")

#define DEFINE_PER_CPU(type, name) \
    DEFINE_PER_CPU_SECTION(type, name, "")
```

展开后，`DEFINE_PER_CPU_SECTION` 的核心是（`percpu-defs.h:102`）：

```c
#define DEFINE_PER_CPU_SECTION(type, name, sec) \
    __PCPU_ATTRS(sec) __typeof__(type) name
```

其中 `__PCPU_ATTRS` 将变量放入 `.data..percpu` 段：

```c
#define __PCPU_ATTRS(sec) \
    __percpu __attribute__((section(PER_CPU_BASE_SECTION sec))) \
    PER_CPU_ATTRIBUTES
```

**变体宏**：

| 宏 | Section 后缀 | 用途 |
|----|-------------|------|
| `DEFINE_PER_CPU` | `""` | 普通 per-CPU |
| `DEFINE_PER_CPU_SHARED_ALIGNED` | `"..shared_aligned"` | cacheline 对齐，跨 CPU 读取时减少伪共享 |
| `DEFINE_PER_CPU_ALIGNED` | `"..shared_aligned"` | cacheline 对齐 |
| `DEFINE_PER_CPU_PAGE_ALIGNED` | `"..page_aligned"` | 页对齐 |
| `DEFINE_PER_CPU_READ_MOSTLY` | `"..read_mostly"` | 极少写，多次读 |
| `DEFINE_PER_CPU_CACHE_HOT` | `"..hot..<name>"` | 高频访问，独占 cacheline |

### 2.3 访问操作

源码：`include/linux/percpu-defs.h:237`

**核心访问宏**：

```c
/* 获取指定 CPU 的 per-CPU 变量指针 */
#define per_cpu_ptr(ptr, cpu) \
    SHIFT_PERCPU_PTR((ptr), per_cpu_offset((cpu)))

/* 获取当前 CPU 的 per-CPU 变量指针（DEBUG 模式检查抢占） */
#define this_cpu_ptr(ptr) raw_cpu_ptr(ptr)

/* 读写访问（带隐式抢占保护） */
#define per_cpu(var, cpu)   (*per_cpu_ptr(&(var), cpu))
```

**操作层次（从安全到性能递减）**：

```
this_cpu_read/write(pcp)        <- 隐式抢占保护，最安全
      |
      v
__this_cpu_read/write(pcp)      <- 要求调用者已禁止抢占/中断
      |
      v
raw_cpu_read/write(pcp)         <- 无检查，适合不可抢占上下文
```

**get_cpu_var / put_cpu_var 模式**（`percpu-defs.h:279`）：

```c
#define get_cpu_var(var) \
(*({                            \
    preempt_disable();          \  /* 禁止抢占，防止迁移到其他 CPU */
    this_cpu_ptr(&var);         \
}))

#define put_cpu_var(var) \
do {                            \
    (void)&(var);               \
    preempt_enable();           \
} while (0)
```

**典型使用示例**：

```c
/* 定义全局 per-CPU 变量 */
DEFINE_PER_CPU(int, my_counter);

/* 从当前 CPU 读写（安全方式） */
int val = get_cpu_var(my_counter);
put_cpu_var(my_counter);

/* 原子操作（无需显式禁抢占） */
this_cpu_inc(my_counter);
this_cpu_add(my_counter, 5);

/* 访问其他 CPU 的变量 */
int cpu0_val = per_cpu(my_counter, 0);
```

**`__pcpu_size_call_return` 机制**（`percpu-defs.h:320`）：

`this_cpu_read()` 等操作通过 `sizeof` 在编译时分发到对应大小的底层实现：

```c
#define __pcpu_size_call_return(stem, variable) \
({                                              \
    switch(sizeof(variable)) {                  \
    case 1: pscr_ret__ = stem##1(variable); break;  \
    case 2: pscr_ret__ = stem##2(variable); break;  \
    case 4: pscr_ret__ = stem##4(variable); break;  \
    case 8: pscr_ret__ = stem##8(variable); break;  \
    }                                           \
    pscr_ret__;                                 \
})
```

架构可以为特定大小提供优化实现（如 x86 使用 `%gs` 段寄存器偏移）。

### 2.4 per-CPU 内存布局

#### 静态区域（.data..percpu section）

内核镜像包含一份 per-CPU 数据的"模板副本"，启动时为每个可能的 CPU 复制一份：

```
内核镜像 ELF 布局：
+---------------------+
| .text               |
| .data               |
| .data..percpu       |  <-- per-CPU 模板（__per_cpu_start .. __per_cpu_end）
|   [静态 per-CPU 变量] |
| .bss                |
+---------------------+

运行时内存布局（4 CPU 为例，embed 方式）：
                        pcpu_base_addr
                              |
+-----------------------------v-----------------------------+
| CPU0 unit  | CPU1 unit  | CPU2 unit  | CPU3 unit  | ...  |
| [per_cpu_0]| [per_cpu_1]| [per_cpu_2]| [per_cpu_3]|      |
+-----------------------------------------------------------+
      ^             ^             ^             ^
      |             |             |             |
pcpu_unit_offsets[0] [1]          [2]          [3]
```

访问原理（`mm/percpu.c:113`）：

```c
/* per-CPU 指针转换 */
#define __addr_to_pcpu_ptr(addr) \
    (void __percpu *)((unsigned long)(addr) -   \
              (unsigned long)pcpu_base_addr +   \
              (unsigned long)__per_cpu_start)

#define __pcpu_ptr_to_addr(ptr) \
    (void __force *)((unsigned long)(ptr) +     \
             (unsigned long)pcpu_base_addr -    \
             (unsigned long)__per_cpu_start)
```

#### 第一 Chunk 结构

```
pcpu_first_chunk 布局（mm/percpu.c:28）：

+----------------------------------+
|    Static Area                   |  <-- 内核静态 per-CPU 变量
|    (.data..percpu section copy)  |
+----------------------------------+
|    Reserved Area (可选)           |  <-- 模块使用（PERCPU_MODULE_RESERVE）
+----------------------------------+
|    Dynamic Area                  |  <-- alloc_percpu() 动态分配
+----------------------------------+
```

### 2.5 动态 per-CPU 分配器实现

源码：`mm/percpu.c`、`mm/percpu-internal.h`

#### Chunk / Unit 管理模型

```
Chunk 与 Unit 关系（mm/percpu.c:16）：

  c0 (chunk 0)               c1 (chunk 1)
  +-------------------+      +-------------------+
  | u0 | u1 | u2 | u3 |      | u0 | u1 | u2 | u3 |
  +-------------------+      +-------------------+
    ^    ^    ^    ^
    |    |    |    +--- CPU3 的 per-CPU 数据区
    |    |    +-------- CPU2 的 per-CPU 数据区
    |    +------------- CPU1 的 per-CPU 数据区
    +------------------ CPU0 的 per-CPU 数据区

同一 offset 在所有 unit 中对应同一个 per-CPU 变量：
  alloc at offset 6k -> c0:u0+6k, c0:u1+6k, c0:u2+6k, c0:u3+6k
```

**关键数据结构**（`mm/percpu-internal.h:48`）：

```c
struct pcpu_chunk {
    struct list_head  list;        /* 挂入 pcpu_chunk_lists 空闲链表 */
    int               free_bytes;  /* chunk 中空闲字节数 */
    struct pcpu_block_md  chunk_md; /* 整个 chunk 的空闲提示 */
    void             *base_addr;   /* chunk 基地址（cacheline 对齐） */
    unsigned long    *alloc_map;   /* 分配位图 */
    struct pcpu_block_md *md_blocks; /* 元数据块数组 */
    int               nr_pages;    /* 此 chunk 管理的页数 */
    int               nr_populated; /* 已填充页数 */
    unsigned long     populated[]; /* 填充位图 */
};
```

**位图元数据块**（`mm/percpu-internal.h:20`）：

```c
struct pcpu_block_md {
    int scan_hint;          /* 已知最大空闲连续区（scan 提示） */
    int scan_hint_start;    /* scan 提示起始位置 */
    int contig_hint;        /* 实际最大连续空闲 */
    int contig_hint_start;  /* contig 提示起始位置 */
    int left_free;          /* 块左侧空闲大小 */
    int right_free;         /* 块右侧空闲大小 */
    int first_free;         /* 第一个空闲位 */
    int nr_bits;            /* 负责的总位数 */
};
```

#### Slot 分级管理

```
pcpu_chunk_lists 按空闲大小分级（mm/percpu.c:105）：

slot 0:  0 bytes free        (满 chunk)
slot 1:  1-31 bytes free
slot 2:  32-63 bytes free
slot 3:  64-127 bytes free
...
slot N:  size == unit_size   (全空 chunk，pcpu_free_slot)

分配优先从最满的 chunk 开始，以提高内存利用率。
```

**核心参数**（`include/linux/percpu.h:24`）：

```c
#define PCPU_MIN_UNIT_SIZE      PFN_ALIGN(32 << 10)  /* 最小 unit 大小：32KB */
#define PCPU_MIN_ALLOC_SHIFT    2
#define PCPU_MIN_ALLOC_SIZE     (1 << PCPU_MIN_ALLOC_SHIFT)  /* 4 字节 */
#define PCPU_BITMAP_BLOCK_SIZE  PAGE_SIZE  /* 位图块大小等于页大小 */
```

**内存布局模式选择**（`include/linux/percpu.h:97`）：

```c
enum pcpu_fc {
    PCPU_FC_AUTO,   /* 自动选择（优先 embed） */
    PCPU_FC_EMBED,  /* 嵌入在大页中（常见于 x86_64） */
    PCPU_FC_PAGE,   /* 每个 unit 单独分页 */
};
```

**动态分配接口**（`include/linux/percpu.h:149`）：

```c
/* 分配 per-CPU 变量（type 大小，按 type 对齐） */
#define alloc_percpu(type) \
    (typeof(type) __percpu *)__alloc_percpu(sizeof(type), __alignof__(type))

/* 释放 */
void free_percpu(void __percpu *__pdata);
```

---

## 3. CPU 热插拔框架

### 3.1 CPU 状态机

源码：`include/linux/cpuhotplug.h:8`（注释中的状态图）

```
CPU Online 流程（BP = Boot/Control CPU，AP = Application/Target CPU）：

BP                              AP
|                               |
| OFFLINE                       | OFFLINE
|   |                           |   ^
|   v                           |   |
| BRINGUP_CPU --> AP_OFFLINE    | BRINGUP_CPU <- AP_IDLE_DEAD
|                |              |               AP_OFFLINE
|                v (IRQ off)    |  ,------------^
|              AP_ONLINE        |  | (stop_machine)
|                |              | TEARDOWN_CPU <- AP_ONLINE_IDLE
|                |              |                  ^
|                v              |                  |
|              AP_ACTIVE        |                AP_ACTIVE
|                |              |
|                v              |
|              CPUHP_ONLINE     |
```

### 3.2 cpuhp_state 枚举三大区段

源码：`include/linux/cpuhotplug.h:57`

```
enum cpuhp_state 布局（~150 个状态步骤）：

CPUHP_OFFLINE (0)
  |
  +--- [PREPARE 区段] 在控制 CPU 上执行，CPU 上线前 / 下线后
  |    CPUHP_CREATE_THREADS
  |    CPUHP_PERF_X86_PREPARE
  |    CPUHP_RCUTREE_PREP
  |    CPUHP_TIMERS_PREPARE
  |    CPUHP_BP_PREPARE_DYN        <- 动态分配区间 (+20 slots)
  |    CPUHP_BP_KICK_AP
  |    CPUHP_BRINGUP_CPU
  |
  +--- [STARTING 区段] 在目标 CPU 上执行，中断关闭，不可失败
  |    CPUHP_AP_IDLE_DEAD
  |    CPUHP_AP_OFFLINE
  |    CPUHP_AP_SCHED_STARTING     <- 调度器加入
  |    CPUHP_AP_RCUTREE_DYING
  |    CPUHP_AP_IRQ_GIC_STARTING   <- 中断控制器初始化
  |    CPUHP_AP_ARM_ARCH_TIMER_STARTING
  |    CPUHP_AP_ONLINE             <- 进入 ONLINE 区段的边界
  |    CPUHP_TEARDOWN_CPU
  |
  +--- [ONLINE 区段] 在目标 CPU 的 hotplug 线程中执行，可抢占
       CPUHP_AP_ONLINE_IDLE
       CPUHP_AP_SMPBOOT_THREADS
       CPUHP_AP_IRQ_AFFINITY_ONLINE
       CPUHP_AP_WORKQUEUE_ONLINE
       CPUHP_AP_RCUTREE_ONLINE
       CPUHP_AP_ONLINE_DYN          <- 动态分配区间 (+40 slots)
       CPUHP_AP_ACTIVE
       CPUHP_ONLINE
```

### 3.3 每 CPU 的状态存储

源码：`kernel/cpu.c:66`

```c
struct cpuhp_cpu_state {
    enum cpuhp_state    state;        /* 当前所处状态 */
    enum cpuhp_state    target;       /* 目标状态 */
    enum cpuhp_state    fail;         /* 注入失败的状态（调试用） */
    struct task_struct *thread;       /* hotplug 线程 */
    bool                should_run;   /* 线程是否应运行 */
    bool                rollback;     /* 是否执行回滚 */
    bool                bringup;      /* true=上线，false=下线 */
    atomic_t            ap_sync_state; /* AP 同步状态 */
    struct completion   done_up;      /* 上线完成信号 */
    struct completion   done_down;    /* 下线完成信号 */
};

static DEFINE_PER_CPU(struct cpuhp_cpu_state, cpuhp_state) = {
    .fail = CPUHP_INVALID,
};
```

### 3.4 每个状态步骤的描述符

源码：`kernel/cpu.c:125`

```c
struct cpuhp_step {
    const char *name;             /* 步骤名称（调试输出） */
    union {
        int (*single)(unsigned int cpu);                        /* 单实例 */
        int (*multi)(unsigned int cpu, struct hlist_node *node); /* 多实例 */
    } startup;
    union {
        int (*single)(unsigned int cpu);
        int (*multi)(unsigned int cpu, struct hlist_node *node);
    } teardown;
    struct hlist_head list;       /* 多实例链表 */
    bool cant_stop;               /* 此步骤不可中止 */
    bool multi_instance;          /* 是否为多实例模式 */
};
```

### 3.5 注册回调

源码：`include/linux/cpuhotplug.h:271`

```c
/* 注册 hotplug 回调（同时对已在线 CPU 调用 startup） */
static inline int cpuhp_setup_state(
    enum cpuhp_state state,          /* 在哪个状态点注册 */
    const char *name,                /* 回调名称 */
    int (*startup)(unsigned int cpu), /* CPU 上线时调用 */
    int (*teardown)(unsigned int cpu) /* CPU 下线时调用 */
);

/* 注册但不立即调用 startup（常用于 boot 阶段尚未初始化完的子系统） */
static inline int cpuhp_setup_state_nocalls(/* ... */);

/* 多实例模式：同一状态点可以有多个实例 */
static inline int cpuhp_setup_state_multi(/* ... */);
```

**典型使用模式**：

```c
/* 驱动注册 hotplug 回调示例 */
static int my_cpu_online(unsigned int cpu)
{
    /* CPU 上线后在该 CPU 上执行的初始化 */
    return 0;
}

static int my_cpu_offline(unsigned int cpu)
{
    /* CPU 下线前在该 CPU 上执行的清理 */
    return 0;
}

/* 使用动态状态槽 CPUHP_AP_ONLINE_DYN */
cpuhp_setup_state(CPUHP_AP_ONLINE_DYN, "mydriver:online",
                  my_cpu_online, my_cpu_offline);
```

### 3.6 cpu_up() 完整流程

源码：`kernel/cpu.c:1681`

```
cpu_up(cpu, CPUHP_ONLINE)
  |
  +-- 检查 cpu_possible(cpu)
  +-- try_online_node(cpu_to_node(cpu))   <- 确保 NUMA 节点在线
  +-- cpu_maps_update_begin()             <- 获取 cpu_add_remove_lock
  |
  +-> _cpu_up(cpu, 0, CPUHP_ONLINE)      (kernel/cpu.c:1616)
        |
        +-- cpus_write_lock()             <- 获取 cpu_hotplug_lock（写）
        +-- 获取 idle 线程 (idle_thread_get)
        +-- cpuhp_set_state(cpu, st, CPUHP_ONLINE)
        |
        +-- [PREPARE 区段] cpuhp_up_callbacks()
        |     在控制 CPU 上顺序执行 CPUHP_OFFLINE+1 .. CPUHP_BRINGUP_CPU
        |     的 startup 回调
        |
        +-- __cpu_up() -> arch_cpu_up()  <- 唤醒目标 CPU 硬件
        |
        +-- [目标 CPU 开始执行]
        |     cpuhp_ap_sync_alive()        <- 等待 AP 同步信号
        |     cpuhp_invoke_callback_range_nofail(STARTING 区段)
        |       CPUHP_AP_SCHED_STARTING    <- 加入调度器
        |       CPUHP_AP_IRQ_*_STARTING    <- 初始化中断
        |       CPUHP_AP_ONLINE_IDLE       <- 进入 ONLINE_IDLE 状态
        |
        +-- [控制 CPU] wait_for_ap_thread() <- 等待 AP 到达 ONLINE_IDLE
        |
        +-- cpuhp_kick_ap_work()           <- 唤醒 AP hotplug 线程
        |
        +-- [目标 CPU hotplug 线程] ONLINE 区段回调
        |     CPUHP_AP_SMPBOOT_THREADS
        |     CPUHP_AP_WORKQUEUE_ONLINE
        |     CPUHP_AP_RCUTREE_ONLINE
        |     CPUHP_AP_ONLINE_DYN (各子系统)
        |     CPUHP_AP_ACTIVE
        |     CPUHP_ONLINE
        |
        +-- cpus_write_unlock()
```

### 3.7 回调调用机制

源码：`kernel/cpu.c:169`

```c
static int cpuhp_invoke_callback(unsigned int cpu, enum cpuhp_state state,
                                 bool bringup, struct hlist_node *node,
                                 struct hlist_node **lastp)
{
    struct cpuhp_cpu_state *st = per_cpu_ptr(&cpuhp_state, cpu);
    struct cpuhp_step *step = cpuhp_get_step(state);

    /* 注入失败点（调试用） */
    if (st->fail == state) {
        st->fail = CPUHP_INVALID;
        return -EAGAIN;
    }
    /* 单实例直接调用，多实例遍历 hlist */
    cb = bringup ? step->startup.single : step->teardown.single;
    trace_cpuhp_enter(cpu, st->target, state, cb);
    ret = cb(cpu);
    trace_cpuhp_exit(cpu, st->state, state, ret);
    return ret;
}
```

**STARTING 区段的特殊要求**（`kernel/cpu.c:254`）：

```c
/* STARTING 区段在 IRQ 关闭状态下运行，不可失败 */
static bool cpuhp_is_atomic_state(enum cpuhp_state state)
{
    return CPUHP_AP_IDLE_DEAD <= state && state < CPUHP_AP_ONLINE;
}
```

---

## 4. CPU offline 流程

### 4.1 整体流程

源码：`kernel/cpu.c:1403`

```
cpu_down(cpu, CPUHP_OFFLINE)
  |
  +-> _cpu_down()
        |
        +-- cpus_write_lock()
        +-- cpuhp_set_state(cpu, st, CPUHP_OFFLINE)
        |
        +-- [ONLINE 区段逆序] cpuhp_down_callbacks()
        |     在 AP hotplug 线程上从当前状态逆序执行 teardown 回调
        |     CPUHP_AP_ACTIVE
        |     ...CPUHP_AP_SCHED_WAIT_EMPTY  <- 等待 runqueue 清空
        |     CPUHP_AP_ONLINE_IDLE
        |
        +-- takedown_cpu(cpu)              <- 核心下线操作
              |
              +-- kthread_park(st->thread) <- 停止 hotplug 线程
              +-- irq_lock_sparse()        <- 防止 IRQ 分配
              |
              +-- stop_machine_cpuslocked(take_cpu_down, ...)
              |     在目标 CPU 上通过 stop_machine 执行：
              |       __cpu_disable()      <- 禁用 CPU（从 online mask 移除，
              |                              迁移中断到其他 CPU）
              |       STARTING 区段逆序 teardown（不可失败）
              |         CPUHP_AP_SMPCFD_DYING
              |         CPUHP_AP_HRTIMERS_DYING
              |         CPUHP_AP_TICK_DYING
              |         ...
              |       stop_machine_park()  <- 停止 stopper 线程
              |
              +-- wait_for_ap_thread()     <- 等待 AP 报告 IDLE_DEAD
              +-- __cpu_die()              <- 架构相关，等待 CPU 停止
              +-- rcutree_migrate_callbacks() <- 迁移 RCU 回调
              |
        +-- [PREPARE 区段逆序] cpuhp_down_callbacks()
              在控制 CPU 上执行 teardown 回调
```

### 4.2 任务迁移

CPU 下线时，该 CPU 上的所有任务需要迁移到其他 CPU。这在 `CPUHP_AP_SCHED_STARTING` 的 teardown 回调中完成（`kernel/sched/core.c`）：

```
sched_cpu_dying(cpu)
  |
  +-- rq = cpu_rq(cpu)             <- 获取该 CPU 的 runqueue
  +-- rq_lock_irqsave(rq, &rf)
  +-- update_rq_clock(rq)
  +-- 检查 rq->nr_running == 1     <- 此时只应剩 idle 线程
  +-- sched_tick_stop(cpu)
  +-- calc_load_migrate(rq)        <- 折叠负载统计
  +-- sched_core_cpu_dying(cpu)
```

### 4.3 中断迁移

`__cpu_disable()`（`kernel/cpu.c:1282`）负责：
1. 将该 CPU 从 `cpu_online_mask` 移除
2. 调用 `irq_migrate_all_off_this_cpu()` 将所有 IRQ 迁移到其他 CPU
3. 调用 `fixup_irqs()` 修复中断亲和性

### 4.4 per-CPU 清理

在 PREPARE 区段的 teardown 回调中（如 `CPUHP_PERCPU_CNT_DEAD`），各子系统负责：
- 将该 CPU 的 per-CPU 计数器合并到全局计数器
- 清理 per-CPU 的 slab 缓存 freelist
- 释放 per-CPU 的定时器、任务队列等资源

---

## 5. CPU 热插拔与调度器

### 5.1 runqueue 迁移

每个 CPU 维护独立的 runqueue（`struct rq`），CPU 下线时需要处理其上的所有任务：

```
CPU offline 时 runqueue 迁移流程：

sched_cpu_dying(cpu)
  |
  +-- rq = cpu_rq(cpu)             <- 获取该 CPU 的 runqueue
  +-- raw_spin_rq_lock(rq)
  |
  +-- migrate_tasks(rq, &rf)
  |     for_each_class() {
  |       while ((p = pick_migrate_task(rq))) {
  |         dest_cpu = select_fallback_rq(cpu, p)  <- 选目标 CPU
  |         set_task_cpu(p, dest_cpu)               <- 迁移
  |       }
  |     }
  |
  +-- 更新 this_rq()->nr_running 等统计
```

### 5.2 调度域重建

每次 CPU 上线/下线后，必须重建调度域树（`kernel/sched/topology.c:262`）：

```c
void rebuild_sched_domains_energy(void)
{
    /* 重建包含能耗感知调度的调度域 */
    rebuild_sched_domains();
}
```

重建流程：
1. 遍历所有 online CPU
2. 根据当前拓扑（SMT / MC / NUMA）构建新的 `sched_domain` 树
3. 通过 RCU 将新树切换到 `sd_llc`、`sd_numa` 等 per-CPU 指针
4. 释放旧树（RCU 延迟释放）

### 5.3 负载均衡更新

CPU 上线时，新 CPU 加入调度域后，负载均衡器（`load_balance()`）会立即开始：
- 从过载 CPU 拉取任务（pull migration）
- 更新 `sg_status`（调度组状态）
- 更新 NUMA 均衡的节点负载统计

---

## 6. NUMA 感知内存分配

### 6.1 基本接口

```c
/* 在指定 NUMA 节点分配页面 */
struct page *alloc_pages_node(int nid, gfp_t gfp_mask, unsigned int order);

/* 获取当前 CPU 所在 NUMA 节点 */
int numa_node_id(void);          /* 通过 per-CPU 变量，极快 */
int cpu_to_node(int cpu);        /* 查询任意 CPU 的节点 */
int numa_mem_id(void);           /* 最近有内存的节点（避免 memoryless node） */
```

`numa_node_id()` 实现（`include/linux/topology.h:84`）利用 per-CPU 变量 `numa_node` 直接读取，避免任何总线访问：

```c
DECLARE_PER_CPU(int, numa_node);  /* topology.h:80 */

static inline int numa_node_id(void)
{
    return raw_cpu_read(numa_node);  /* 单指令，无 cacheline 争用 */
}
```

### 6.2 内存策略

源码：`mm/mempolicy.c`

Linux 支持六种 NUMA 内存策略，优先级：VMA 策略 > 进程策略 > 系统默认：

```
+------------------------------+-----------------------------------------------+
| 策略                         | 行为                                          |
+------------------------------+-----------------------------------------------+
| MPOL_DEFAULT                 | 本地节点优先，失败则任意节点（默认行为）      |
| MPOL_PREFERRED               | 优先指定节点，失败则回退到其他节点            |
| MPOL_PREFERRED_MANY          | 优先一组节点，失败则回退                     |
| MPOL_BIND                    | 严格限定在指定节点集合，不允许回退           |
| MPOL_INTERLEAVE              | 在节点集合间轮转分配（提高聚合带宽）         |
| MPOL_WEIGHTED_INTERLEAVE     | 按权重在节点集合间分配                       |
+------------------------------+-----------------------------------------------+
```

**`mmpolicy.c:575` 策略描述表**：

```c
[MPOL_INTERLEAVE]    = { .name = "interleave",    .... },
[MPOL_PREFERRED]     = { .name = "preferred",     ..... },
[MPOL_BIND]          = { .name = "bind",          ..... },
[MPOL_PREFERRED_MANY]= { .name = "preferred many", .... },
```

**接口**：
```c
/* 设置进程 NUMA 内存策略 */
long mbind(void *addr, unsigned long len, int mode,
           const unsigned long *nodemask, unsigned long maxnode, unsigned flags);
long set_mempolicy(int mode, const unsigned long *nodemask, unsigned long maxnode);
```

### 6.3 内存节点遍历

`include/linux/topology.h:307` 提供了按 NUMA 距离递增顺序遍历节点的宏：

```c
/* 从 node 出发，按距离递增遍历所有节点 */
#define for_each_node_numadist(node, unvisited) \
    for (int __start = (node), \
         (node) = nearest_node_nodemask((__start), &(unvisited)); \
         (node) < MAX_NUMNODES; \
         node_clear((node), (unvisited)), \
         (node) = nearest_node_nodemask((__start), &(unvisited)))

/* 按 NUMA hop 数遍历 CPU 掩码 */
#define for_each_numa_hop_mask(mask, node) ...
```

---

## 7. 自动 NUMA 均衡

### 7.1 机制概述

自动 NUMA 均衡（Automatic NUMA Balancing）通过以下机制让进程"发现"自己的内存访问模式，并自动将任务或内存迁移到最优节点：

```
NUMA Balancing 工作流程：

1. 扫描阶段（定期将进程的页表项设为 PROT_NONE）
   task_work_run()
   |
   +-> task_numa_work()
         |
         +-- 扫描 sysctl_numa_balancing_scan_size MB 的虚拟地址空间
         +-- 将页表项设为 PROT_NONE（触发 hint fault）
         +-- 更新 p->mm->numa_scan_seq

2. 故障收集阶段（访问被标记页面触发 page fault）
   do_page_fault()
     |
     +-> handle_pte_fault()
           |
           +-> do_numa_page()
                 |
                 +-- 记录 fault 来自哪个 NUMA 节点（p->numa_faults[]）
                 +-- 判断页面是否为 "hot"（访问时间 < hot_threshold）
                 +-- 尝试将页面迁移到 fault 发生的节点（migrate_misplaced_page）

3. 放置决策阶段
   scheduler_tick()
     |
     +-> task_tick_numa(p)
           |
           +-> task_numa_placement(p)   (fair.c:2951)
                 |
                 +-- 统计各节点的 fault 数量（NUMA_MEM / NUMA_CPU）
                 +-- 选择 fault 最多的节点作为 preferred_nid
                 +-- 调用 numa_migrate_preferred(p) 尝试迁移任务
```

### 7.2 NUMA hint fault 机制

**关键数据结构**（`kernel/sched/fair.c:1525`）：

```c
struct numa_group {
    spinlock_t  lock;
    int         nr_tasks;       /* 组内任务数 */
    pid_t       gid;            /* 组 ID */
    int         active_nodes;   /* 活跃节点数 */
    unsigned long total_faults; /* 总 fault 计数 */
    unsigned long max_faults_cpu;  /* CPU fault 最大值 */
    unsigned long faults[];     /* 各节点 fault 统计数组 */
};
```

任务的 fault 统计分为 4 种维度（`fair.c:1689`）：

```
p->numa_faults[] 数组布局：

  NUMA_MEM   - 内存访问 fault（直接反映内存亲和性）
  NUMA_MEMBUF - 缓冲区（当前扫描窗口的增量）
  NUMA_CPU   - CPU fault（反映 CPU 执行位置）
  NUMA_CPUBUF - CPU 缓冲区

每种维度按 (nid, private/shared) 二维索引。
```

### 7.3 任务迁移决策

`numa_migrate_preferred()`（`kernel/sched/fair.c:2697`）：

```c
static void numa_migrate_preferred(struct task_struct *p)
{
    unsigned long interval = HZ;

    /* 如果还没有 fault 统计，直接返回 */
    if (unlikely(p->numa_preferred_nid == NUMA_NO_NODE || !p->numa_faults))
        return;

    /* 周期性重试：最短间隔 = scan_period/16 */
    interval = min(interval, msecs_to_jiffies(p->numa_scan_period) / 16);
    p->numa_migrate_retry = jiffies + interval;

    /* 已在优选节点上则无需迁移 */
    if (task_node(p) == p->numa_preferred_nid)
        return;

    /* 否则尝试迁移到优选节点的 CPU */
    task_numa_migrate(p);
}
```

**扫描速率自适应调节**（`fair.c:2760`）：

```
扫描频率调节规则（NUMA_PERIOD_SLOTS = 10, NUMA_PERIOD_THRESHOLD = 7）：

local/(local+remote) >= 70% (threshold/slots)
  --> 减少扫描频率（内存已基本本地化，减少开销）

local/(local+remote) < 70%
  --> 增加扫描频率（内存分散，需要更积极地检测和迁移）

sysctl 参数（fair.c:1513）：
  numa_balancing_scan_period_min = 1000 ms  (最小扫描周期)
  numa_balancing_scan_period_max = 60000 ms (最大扫描周期)
  numa_balancing_scan_size = 256 MB         (每次扫描大小)
  numa_balancing_hot_threshold = 1000 ms    (热页阈值)
```

### 7.4 NUMA 均衡开关与调优

**开启/关闭**：

```bash
# 查看当前状态
cat /proc/sys/kernel/numa_balancing

# 开启（1）/ 关闭（0）
echo 1 > /proc/sys/kernel/numa_balancing

# 细粒度模式（Linux 5.12+）
# NUMA_BALANCING_NORMAL = 1
# NUMA_BALANCING_MEMORY_TIERING = 2 (内存分层，如 CXL 内存)
echo 3 > /proc/sys/kernel/numa_balancing
```

**调优参数**：

```bash
# 扫描周期（毫秒）
/proc/sys/kernel/numa_balancing_scan_period_min   # 默认 1000
/proc/sys/kernel/numa_balancing_scan_period_max   # 默认 60000

# 每次扫描大小（MB）
/proc/sys/kernel/numa_balancing_scan_size         # 默认 256

# 首次扫描延迟（毫秒）
/proc/sys/kernel/numa_balancing_scan_delay        # 默认 1000

# 页面迁移速率限制
/proc/sys/kernel/numa_balancing_promote_rate_limit_MBps  # 默认 65536 MB/s
```

---

## 8. CPU 频率与拓扑：schedutil

### 8.1 调度器与 cpufreq 的协作

schedutil 是内核内置的 cpufreq 调速器（governor），直接从调度器获取 CPU 利用率信息，实现频率与实际工作负载的紧密配合。

```
调度器 <--> schedutil <--> cpufreq 驱动

scheduler_tick()
  |
  +-> cpufreq_update_util(rq, flags)
        |
        +-> sugov_update_single/shared()   (cpufreq_schedutil.c)
              |
              +-- sugov_get_util()         <- 获取 CPU 利用率
              +-- get_next_freq()          <- 计算目标频率
              |     freq = (util/max) * max_freq * 1.25
              |
              +-- sugov_should_update_freq()  <- 检查更新间隔
              |
              +-- [fast switching 硬件]
              |     cpufreq_driver_fast_switch() <- 直接切频（无睡眠）
              |
              +-- [slow switching 硬件]
                    sugov_deferred_update()  <- 提交 irq_work，延迟切频
```

**per-CPU 数据结构**（`kernel/sched/cpufreq_schedutil.c:42`）：

```c
struct sugov_cpu {
    struct update_util_data  update_util;  /* 调度器回调 */
    struct sugov_policy     *sg_policy;    /* 指向 policy 对象 */
    unsigned int             cpu;
    /* 利用率跟踪 */
    unsigned long            util;         /* 当前利用率 */
    unsigned long            bw_min;       /* 最小带宽需求 */
    /* IO 等待提升 */
    bool                     iowait_boost_pending;
    unsigned int             iowait_boost;
    /* ... */
};

static DEFINE_PER_CPU(struct sugov_cpu, sugov_cpu);  /* cpufreq_schedutil.c:60 */
```

### 8.2 频率计算公式

```
target_freq = (util / cpu_capacity_orig) * max_freq * margin

其中 margin = 1.25（25% 余量，避免频率过低导致延迟）
由 sugov_effective_cpu_perf() 考虑 DL 任务的最低性能需求。
```

---

## 9. CPU 隔离机制

### 9.1 isolcpus

内核启动参数 `isolcpus=` 将指定 CPU 从通用调度器中隔离：

```bash
# 隔离 CPU 2,3（内核启动参数）
isolcpus=2,3

# 支持的子选项（kernel/sched/isolation.c:314）
isolcpus=domain,2,3      # 从调度域移除（最强隔离）
isolcpus=nohz,2,3        # 等价于 nohz_full
isolcpus=managed_irq,2,3 # 不分配 managed IRQ
```

**实现机制**（`kernel/sched/isolation.c`）：

```c
struct housekeeping {
    struct cpumask __rcu *cpumasks[HK_TYPE_MAX];
    unsigned long flags;
};

/* housekeeping CPU 类型 */
enum hk_type {
    HK_TYPE_DOMAIN,       /* 调度域隔离 */
    HK_TYPE_MANAGED_IRQ,  /* managed IRQ 分配 */
    HK_TYPE_KERNEL_NOISE, /* 内核噪声隔离 */
    /* ... */
};
```

被隔离的 CPU 只运行明确绑定到它的任务（通过 `taskset` 或 `sched_setaffinity()`）。

### 9.2 nohz_full

`nohz_full=` 在隔离 CPU 上进一步关闭调度时钟中断（tickless）：

```bash
# 开启 nohz_full（需同时配置 rcu_nocbs）
nohz_full=2,3 rcu_nocbs=2,3
```

**效果链**：

```
nohz_full CPU
  |
  +-- 仅有 1 个运行任务时关闭调度 tick（减少定时器中断）
  +-- RCU 回调卸载到其他 CPU（rcu_nocbs）
  +-- 减少 OS 噪声（jitter），适合 HPC / 实时计算
```

**检查某 CPU 是否为 nohz_full**：

```c
/* kernel/sched/fair.c:6730 */
if (!tick_nohz_full_cpu(cpu))
    return;  /* 普通 CPU，无需特殊处理 */
```

### 9.3 rcu_nocbs

将指定 CPU 的 RCU 回调卸载（offload）到专用 kthread：

```bash
rcu_nocbs=2,3     # CPU 2,3 的 RCU 回调由 rcuob/N kthread 处理
```

### 9.4 三者协同

```
完整的 CPU 隔离配置（以 CPU 2,3 为例）：

内核参数：isolcpus=domain,nohz,2,3 rcu_nocbs=2,3

效果：
  CPU 2,3 不加入调度域
     --> 不会被负载均衡器选为迁移目标
  CPU 2,3 关闭调度 tick
     --> 只有 1 个任务时无中断打扰
  CPU 2,3 的 RCU 回调卸载
     --> RCU grace period 不影响 CPU 2,3 上的任务

最终：CPU 2,3 可以专用于延迟敏感型应用（DPDK、实时控制等）
```

---

## 10. 调试工具

### 10.1 /sys/devices/system/cpu/

```bash
# 查看 CPU 拓扑
ls /sys/devices/system/cpu/cpu0/topology/
# core_id  core_siblings  core_siblings_list
# physical_package_id  thread_siblings  thread_siblings_list

# 在线/离线 CPU（需 CONFIG_HOTPLUG_CPU）
echo 0 > /sys/devices/system/cpu/cpu3/online   # 下线 CPU3
echo 1 > /sys/devices/system/cpu/cpu3/online   # 上线 CPU3

# 查看 CPU 热插拔状态
cat /sys/devices/system/cpu/cpu3/hotplug/state

# 查看所有 hotplug 状态步骤
ls /sys/devices/system/cpu/cpu0/hotplug/

# CPU 频率
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_cur_freq
```

### 10.2 numactl

```bash
# 查看 NUMA 拓扑
numactl --hardware

# 在指定节点运行程序
numactl --cpunodebind=0 --membind=0 ./my_program

# 绑定内存到本地节点
numactl --localalloc ./my_program

# 查看 NUMA 统计
numastat -p <pid>
numastat -m   # 内存使用统计
```

### 10.3 lstopo / hwloc

```bash
# 显示 CPU 拓扑图（ASCII）
lstopo --of ascii

# 显示 NUMA 节点和 CPU 对应关系
lstopo-no-graphics

# 导出为 XML
lstopo topology.xml
```

### 10.4 /proc 接口

```bash
# NUMA 均衡相关
cat /proc/sys/kernel/numa_balancing
cat /proc/sys/kernel/numa_balancing_scan_size

# 查看进程的 NUMA 统计
cat /proc/<pid>/numa_maps

# 查看各节点内存分布
cat /proc/<pid>/status | grep Vm

# per-CPU 统计
cat /proc/softirqs           # 各 CPU 软中断次数
cat /proc/stat               # 各 CPU 运行时间统计
```

### 10.5 调试 CPU 热插拔

```bash
# 注入热插拔失败（调试用）
# 将 state 编号写入 fail 文件，使该状态的 startup 回调返回 -EAGAIN
echo <state_num> > /sys/devices/system/cpu/cpu1/hotplug/fail

# 查看当前热插拔状态
cat /sys/devices/system/cpu/cpu1/hotplug/state
cat /sys/devices/system/cpu/cpu1/hotplug/target

# trace 热插拔事件
echo 1 > /sys/kernel/debug/tracing/events/cpuhp/enable
cat /sys/kernel/debug/tracing/trace
```

### 10.6 per-CPU 内存统计

```bash
# 查看 percpu 分配器统计（需 CONFIG_PERCPU_STATS）
cat /proc/percpu_alloc_stats

# 查看 per-CPU 内存使用
grep percpu /proc/meminfo
# Percpu: 2048 kB
```

---

## 11. 关键文件目录索引

| 文件路径 | 说明 |
|----------|------|
| `include/linux/percpu.h` | per-CPU 分配器接口、`pcpu_alloc_info`、`alloc_percpu()` |
| `include/linux/percpu-defs.h` | per-CPU 宏定义、`DEFINE_PER_CPU`、`this_cpu_*` 操作 |
| `mm/percpu.c` | per-CPU 分配器实现，chunk/unit/slot 管理 |
| `mm/percpu-internal.h` | `pcpu_chunk`、`pcpu_block_md` 内部数据结构 |
| `include/linux/cpuhotplug.h` | `cpuhp_state` 枚举、`cpuhp_setup_state()` 接口 |
| `kernel/cpu.c` | CPU 热插拔核心实现，`cpu_up()`/`cpu_down()`、状态机驱动 |
| `include/linux/topology.h` | CPU 拓扑接口、NUMA 距离定义、`numa_node_id()` |
| `kernel/sched/topology.c` | 调度域构建、`rebuild_sched_domains()`、per-CPU 域指针 |
| `kernel/sched/fair.c` | CFS 调度、NUMA balancing 核心逻辑 |
| `kernel/sched/cpufreq_schedutil.c` | schedutil governor、调度器驱动 cpufreq |
| `kernel/sched/isolation.c` | `isolcpus`/`nohz_full` 实现、housekeeping CPU 管理 |
| `mm/mempolicy.c` | NUMA 内存策略（MPOL_*）实现 |
| `kernel/sched/core.c` | `set_task_cpu()`、任务迁移 |

---

## 附录：核心数据流汇总

```
                     CPU Online/Offline 全景图

  用户空间                内核                        硬件

  echo 1 >          cpu_up()
  cpu/cpuX/online   _cpu_up()
                    |
                    +-- PREPARE 区段（控制CPU执行）
                    |     各子系统分配 per-CPU 资源
                    |
                    +-- arch_cpu_up()  ------------>  唤醒 CPU 核心
                    |                  <-----------  目标 CPU 开始执行
                    |
                    +-- STARTING 区段（目标CPU执行，IRQ关闭）
                    |     调度器加入 (CPUHP_AP_SCHED_STARTING)
                    |     中断控制器初始化
                    |     本地定时器启动
                    |
                    +-- ONLINE 区段（目标CPU hotplug线程执行）
                    |     工作队列、RCU、perf、watchdog...
                    |     CPUHP_AP_ONLINE_DYN（驱动自注册回调）
                    |
                    +-- rebuild_sched_domains()
                    |     重建调度域树（RCU 切换）
                    |
                    +-- NUMA balancing 周期扫描开始
                          |
                          v
                        fault -> task_numa_placement()
                               -> numa_migrate_preferred()
                               -> task_numa_migrate()
```

---

## 12. CPU 热插拔状态机深度剖析

### 12.1 完整的 CPUHP_* 枚举值清单

以下是 `include/linux/cpuhotplug.h` 中定义的全量状态列表，按三个区段分组展示：

```
PREPARE 区段（在 Boot CPU 上执行，cpuhp_state 值：0 ~ CPUHP_BRINGUP_CPU）：

  CPUHP_OFFLINE               = 0    /* 起始状态 */
  CPUHP_CREATE_THREADS               /* 创建 hotplug 辅助线程 */
  CPUHP_PERF_X86_PREPARE             /* x86 PMU 准备 */
  CPUHP_PERF_X86_AMD_UNCORE_PREP     /* AMD Uncore PMU 准备 */
  CPUHP_PERF_POWER                   /* PowerPC perf 准备 */
  CPUHP_X86_HPET_DEAD                /* HPET teardown（仅 offline） */
  CPUHP_X86_MCE_DEAD                 /* MCE teardown */
  CPUHP_VIRT_NET_DEAD                /* 虚拟网络设备 teardown */
  CPUHP_IBMVNIC_DEAD                 /* IBM vNIC teardown */
  CPUHP_SLUB_DEAD                    /* SLUB 分配器 teardown（offline 时刷新 CPU 缓存） */
  CPUHP_MM_WRITEBACK_DEAD            /* writeback teardown */
  CPUHP_MM_VMSTAT_DEAD               /* vmstat 计数器归并 */
  CPUHP_SOFTIRQ_DEAD                 /* softirq teardown */
  CPUHP_NET_MVNETA_DEAD              /* Marvell 网卡 teardown */
  CPUHP_CPUIDLE_DEAD                 /* cpuidle teardown */
  CPUHP_BLK_MQ_DEAD                  /* blk-mq teardown */
  CPUHP_MM_MEMCQ_DEAD                /* memcg 计数器归并 */
  CPUHP_PERCPU_CNT_DEAD              /* per-CPU 计数器归并到全局 */
  CPUHP_PAGE_ALLOC                   /* 页分配器 teardown/setup */
  CPUHP_NET_DEV_DEAD                 /* 网络设备 teardown */
  CPUHP_RCUTREE_PREP                 /* RCU tree 准备 */
  CPUHP_TIMERS_PREPARE               /* 定时器子系统准备 */
  CPUHP_TMIGR_PREPARE                /* timer migration 准备 */
  CPUHP_BP_PREPARE_DYN               /* 动态分配区间起点（+20 slots）*/
  CPUHP_BP_PREPARE_DYN_END
  CPUHP_BP_KICK_AP                   /* 通知 AP 可以开始 bringup */
  CPUHP_BRINGUP_CPU                  /* 实际唤醒 AP CPU 硬件 */

STARTING 区段（在 AP 上执行，IRQ 关闭，不可失败）：

  CPUHP_AP_IDLE_DEAD                 /* AP 从 idle 状态死亡点 */
  CPUHP_AP_OFFLINE                   /* AP 正式进入 offline */
  CPUHP_AP_CACHECTRL_STARTING        /* cache 控制器启动 */
  CPUHP_AP_SCHED_STARTING            /* 调度器 starting（sched_cpu_starting） */
  CPUHP_AP_RCUTREE_DYING             /* RCU tree dying（offline 路径） */
  CPUHP_AP_CPU_PM_STARTING           /* CPU PM 启动 */
  CPUHP_AP_IRQ_GIC_STARTING          /* ARM GIC 中断控制器初始化 */
  CPUHP_AP_IRQ_APPLE_AIC_STARTING    /* Apple AIC 初始化 */
  CPUHP_AP_PERF_X86_STARTING         /* x86 perf 启动 */
  CPUHP_AP_ARM_ARCH_TIMER_STARTING   /* ARM arch timer 启动 */
  CPUHP_AP_DUMMY_TIMER_STARTING      /* 最后一个 timer 回调 */
  CPUHP_AP_SMPCFD_DYING              /* SMP call function dying */
  CPUHP_AP_HRTIMERS_DYING            /* hrtimer dying */
  CPUHP_AP_TICK_DYING                /* tick dying */
  CPUHP_AP_ONLINE                    /* STARTING 区段结束边界 */
  CPUHP_TEARDOWN_CPU                 /* takedown_cpu() 调用点 */

ONLINE 区段（在 AP hotplug 线程上执行，可抢占）：

  CPUHP_AP_ONLINE_IDLE               /* AP 进入 online idle 状态 */
  CPUHP_AP_KVM_ONLINE                /* KVM 虚拟化层 online */
  CPUHP_AP_SCHED_WAIT_EMPTY          /* 等待 runqueue 清空（offline 路径） */
  CPUHP_AP_SMPBOOT_THREADS           /* SMP boot 线程启动 */
  CPUHP_AP_IRQ_AFFINITY_ONLINE       /* IRQ 亲和性恢复 */
  CPUHP_AP_BLK_MQ_ONLINE             /* blk-mq online */
  CPUHP_AP_WORKQUEUE_ONLINE          /* workqueue online */
  CPUHP_AP_RCUTREE_ONLINE            /* RCU tree online */
  CPUHP_AP_WATCHDOG_ONLINE           /* watchdog online */
  CPUHP_AP_TMIGR_ONLINE              /* timer migration online */
  CPUHP_AP_ONLINE_DYN                /* 动态分配区间起点（+40 slots）*/
  CPUHP_AP_ONLINE_DYN_END
  CPUHP_AP_X86_HPET_ONLINE           /* HPET online（x86 专用） */
  CPUHP_AP_ACTIVE                    /* CPU 对外可见、可迁移任务 */
  CPUHP_ONLINE                       /* 完全 online */
```

### 12.2 状态转换的并发安全性

```
两把关键锁的保护范围：

cpu_add_remove_lock（mutex）
  +-- 保护 cpu_maps_update_begin/done 之间的代码
  +-- 防止并发的 cpu_up/cpu_down 操作

cpu_hotplug_lock（percpu rwsem）
  +-- 读者：普通内核代码（cpus_read_lock/unlock）
  +-- 写者：cpu_up/cpu_down 执行期间（cpus_write_lock/unlock）
  +-- 读锁不阻塞彼此，只阻塞写者
  +-- 实现为 percpu 读写信号量，减少 readers 的 cacheline 争用

锁的获取顺序规则：
  cpu_add_remove_lock -> cpu_hotplug_lock（严格不可反向）
```

源码验证（`kernel/cpu.c:484`）：

```c
DEFINE_STATIC_PERCPU_RWSEM(cpu_hotplug_lock);

void cpus_read_lock(void)
{
    percpu_down_read(&cpu_hotplug_lock);
}
EXPORT_SYMBOL_GPL(cpus_read_lock);

void cpus_write_lock(void)
{
    percpu_down_write(&cpu_hotplug_lock);
}
```

### 12.3 AP 同步点

CPU bringup 过程中，BP（控制 CPU）与 AP（目标 CPU）通过以下原子变量同步（`kernel/cpu.c:863`）：

```
AP 同步状态机：

  AP 硬件唤醒
       |
       v
  AP_SYNC_HOLD_ACTIVE   <- AP 发送信号，BP 等待
       |
  cpuhp_bp_sync_alive() <- BP 收到信号，确认 AP 活跃
       |
       v
  AP_SYNC_HOLD_ONLINE   <- AP 完成 STARTING 区段，等待 BP 命令
       |
  bringup_wait_for_ap_online() <- BP 等待此点
       |
       v
  AP hotplug 线程开始执行 ONLINE 区段
```

---

## 13. cpu_up 与 cpu_down 完整调用链

### 13.1 cpu_up() 的详细实现

源码：`kernel/cpu.c:1681`

```c
static int cpu_up(unsigned int cpu, enum cpuhp_state target)
{
    int err = 0;

    /* 检查 CPU 是否在 possible 掩码中 */
    if (!cpu_possible(cpu)) {
        pr_err("can't online cpu %d ...\n", cpu);
        return -EINVAL;
    }

    /* 确保 NUMA 节点在线（若节点未初始化则初始化） */
    err = try_online_node(cpu_to_node(cpu));
    if (err)
        return err;

    /* 获取全局 CPU 映射更新锁 */
    cpu_maps_update_begin();

    /* 若系统正在 suspend，拒绝 hotplug */
    if (cpu_hotplug_disabled) {
        err = -EBUSY;
        goto out;
    }
    /* ... */
    err = _cpu_up(cpu, 0, target);
out:
    cpu_maps_update_done();
    return err;
}
```

### 13.2 _cpu_up() 核心逻辑

源码：`kernel/cpu.c:1616`

```c
static int _cpu_up(unsigned int cpu, int tasks_frozen,
                   enum cpuhp_state target)
{
    struct cpuhp_cpu_state *st = per_cpu_ptr(&cpuhp_state, cpu);
    struct task_struct *idle;
    int ret = 0;

    cpus_write_lock();  /* 持有写锁：阻塞所有 cpus_read_lock 的读者 */

    if (!cpu_present(cpu)) {
        ret = -EINVAL;
        goto out;
    }

    /* 竞争检查：另一个 cpu_up 可能已经到达目标状态 */
    if (st->state >= target)
        goto out;

    if (st->state == CPUHP_OFFLINE) {
        /* 获取/创建 idle 线程 */
        idle = idle_thread_get(cpu);
        if (IS_ERR(idle)) {
            ret = PTR_ERR(idle);
            goto out;
        }
        /* 重置上次 offline 留下的 stack shadow 状态 */
        scs_task_reset(idle);
        kasan_unpoison_task_stack(idle);
    }

    cpuhp_tasks_frozen = tasks_frozen;
    cpuhp_set_state(cpu, st, target);

    /*
     * 若当前状态已超过 CPUHP_BRINGUP_CPU，AP hotplug 线程
     * 可能正在运行，直接 kick 它继续推进到 target。
     */
    if (st->state > CPUHP_BRINGUP_CPU) {
        ret = cpuhp_kick_ap_work(cpu);
        if (ret)
            goto out;
    }

    /* BP 最多只推进到 CPUHP_BRINGUP_CPU，之后由 AP 线程负责 */
    target = min((int)target, CPUHP_BRINGUP_CPU);
    ret = cpuhp_up_callbacks(cpu, st, target);
out:
    cpus_write_unlock();
    arch_smt_update();  /* 更新 SMT 状态（如 x86 的 L1TF/MDS 缓解） */
    return ret;
}
```

### 13.3 bringup_cpu() — 实际唤醒 AP 硬件

源码：`kernel/cpu.c:863`

```c
static int bringup_cpu(unsigned int cpu)
{
    struct cpuhp_cpu_state *st = per_cpu_ptr(&cpuhp_state, cpu);
    struct task_struct *idle = idle_thread_get(cpu);
    int ret;

    /* 检查 CPU 是否支持 boot（用于固件/hypervisor 约束） */
    if (!cpuhp_can_boot_ap(cpu))
        return -EAGAIN;

    /*
     * 锁住 IRQ 描述符稀疏树，防止在 AP bringup 期间
     * 其他代码修改 IRQ vector 空间
     */
    irq_lock_sparse();

    /* 架构相关：发送 INIT-SIPI-SIPI（x86）或 SMP 启动 IPI */
    ret = __cpu_up(cpu, idle);
    if (ret)
        goto out_unlock;

    /* 等待 AP 发送存活信号（AP_SYNC_HOLD_ACTIVE） */
    ret = cpuhp_bp_sync_alive(cpu);
    if (ret)
        goto out_unlock;

    /* 等待 AP 完成 STARTING 区段，到达 AP_ONLINE_IDLE */
    ret = bringup_wait_for_ap_online(cpu);
    if (ret)
        goto out_unlock;

    irq_unlock_sparse();

    /* 若目标状态仅为 ONLINE_IDLE，不需要继续推进 */
    if (st->target <= CPUHP_AP_ONLINE_IDLE)
        return 0;

    /* Kick AP hotplug 线程推进到最终目标状态 */
    return cpuhp_kick_ap(cpu, st, st->target);

out_unlock:
    irq_unlock_sparse();
    return ret;
}
```

### 13.4 take_cpu_down() — stop_machine 中执行的下线操作

源码：`kernel/cpu.c:1275`

```c
static int take_cpu_down(void *_param)
{
    struct cpuhp_cpu_state *st = this_cpu_ptr(&cpuhp_state);
    enum cpuhp_state target = max((int)st->target, CPUHP_AP_OFFLINE);
    int err, cpu = smp_processor_id();

    /* 禁用该 CPU 处理中断（从 cpu_online_mask 移除，迁移 IRQ） */
    err = __cpu_disable();
    if (err < 0)
        return err;

    /* WARN: 应处于 TEARDOWN_CPU - 1 状态 */
    WARN_ON(st->state != (CPUHP_TEARDOWN_CPU - 1));

    /*
     * 在 IRQ 关闭状态下，逆序执行 STARTING 区段的 teardown 回调
     * 包括：CPUHP_AP_SMPCFD_DYING, CPUHP_AP_HRTIMERS_DYING,
     *       CPUHP_AP_TICK_DYING 等
     * 这些回调不可失败（nofail）。
     */
    cpuhp_invoke_callback_range_nofail(false, cpu, st, target);

    /* 停止 stopper 线程（之后 stop_machine 机制不再工作） */
    stop_machine_park(cpu);
    return 0;
}
```

### 13.5 takedown_cpu() — CPU 下线的主控函数

源码：`kernel/cpu.c:1302`

```c
static int takedown_cpu(unsigned int cpu)
{
    struct cpuhp_cpu_state *st = per_cpu_ptr(&cpuhp_state, cpu);
    int err;

    /* 停驻 hotplug 线程（让出 CPU，但不销毁） */
    kthread_park(st->thread);

    /* 锁住 IRQ 稀疏树，防止新的 IRQ 被分配到该 CPU */
    irq_lock_sparse();

    /*
     * 通过 stop_machine 在目标 CPU 上执行 take_cpu_down()
     * stop_machine 会停止所有其他 CPU 的用户态/内核态执行，
     * 确保此时目标 CPU 独占执行
     */
    err = stop_machine_cpuslocked(take_cpu_down, NULL, cpumask_of(cpu));
    if (err) {
        irq_unlock_sparse();
        kthread_unpark(st->thread);  /* 回滚：恢复 hotplug 线程 */
        return err;
    }
    BUG_ON(cpu_online(cpu));  /* 此时 CPU 必须已离线 */

    /* 等待 AP 进入 AP_IDLE_DEAD 状态（CPU 完全停止） */
    wait_for_ap_thread(st, false);
    BUG_ON(st->state != CPUHP_AP_IDLE_DEAD);

    /* 中断已迁移完毕，解除 IRQ 锁 */
    irq_unlock_sparse();

    /* 广播 tick pull，让其他 CPU 接管定时器工作 */
    hotplug_cpu__broadcast_tick_pull(cpu);

    /* 架构相关：等待 CPU 完全停止（如等待 halt 指令） */
    __cpu_die(cpu);

    /* 同步 BP，确认 AP 已死亡 */
    cpuhp_bp_sync_dead(cpu);

    /* 清理 lockdep 状态 */
    lockdep_cleanup_dead_cpu(cpu, idle_thread_get(cpu));

    /*
     * 立即将该 CPU 上的 RCU 回调迁移到当前 CPU
     * 必须在进一步 teardown 之前完成，否则 RCU 回调可能阻塞
     */
    rcutree_migrate_callbacks(cpu);

    return 0;
}
```

---

## 14. cpuhp_setup_state 回调注册机制

### 14.1 注册函数家族

`include/linux/cpuhotplug.h:260` 定义了一族用于注册回调的函数，底层都调用 `__cpuhp_setup_state`：

```
cpuhp_setup_state()
  +-- 立即对在线 CPU 调用 startup
  +-- 底层：__cpuhp_setup_state(invoke=true)

cpuhp_setup_state_nocalls()
  +-- 不调用 startup（仅注册回调）
  +-- 底层：__cpuhp_setup_state(invoke=false)
  +-- 适用场景：系统启动早期，相关子系统尚未就绪

cpuhp_setup_state_multi()
  +-- 注册多实例回调（multi_instance=true）
  +-- 同一状态点可通过 cpuhp_state_add_instance() 添加多个实例
  +-- 适用场景：驱动程序中每个设备实例各注册一个回调

cpuhp_setup_state_cpuslocked()
  +-- 调用者已持有 cpus_read_lock()
  +-- 避免重复获取锁
```

### 14.2 __cpuhp_setup_state_cpuslocked() 实现

源码：`kernel/cpu.c:2468`

```c
int __cpuhp_setup_state_cpuslocked(enum cpuhp_state state,
                                   const char *name, bool invoke,
                                   int (*startup)(unsigned int cpu),
                                   int (*teardown)(unsigned int cpu),
                                   bool multi_instance)
{
    int cpu, ret = 0;
    bool dynstate;

    lockdep_assert_cpus_held();  /* 断言：必须持有 cpus_read_lock */

    if (cpuhp_cb_check(state) || !name)
        return -EINVAL;

    mutex_lock(&cpuhp_state_mutex);  /* 序列化回调注册 */

    /* 将回调存入全局步骤表，若是动态状态则分配槽位 */
    ret = cpuhp_store_callbacks(state, name, startup, teardown,
                                multi_instance);

    /* 动态状态：返回分配的实际状态编号 */
    dynstate = state == CPUHP_AP_ONLINE_DYN || state == CPUHP_BP_PREPARE_DYN;
    if (ret > 0 && dynstate) {
        state = ret;
        ret = 0;
    }

    if (ret || !invoke || !startup)
        goto out;

    /*
     * 对所有已在线的 CPU 立即调用 startup 回调
     * 如果该 CPU 当前状态 >= 注册的 state，则调用
     */
    for_each_present_cpu(cpu) {
        struct cpuhp_cpu_state *st = per_cpu_ptr(&cpuhp_state, cpu);
        int cpustate = st->state;

        if (cpustate < state)
            continue;

        ret = cpuhp_issue_call(cpu, state, true, NULL);
        if (ret) {
            /* 失败则回滚已调用的所有 CPU */
            if (teardown)
                cpuhp_rollback_install(cpu, state, NULL);
            cpuhp_store_callbacks(state, NULL, NULL, NULL, false);
            goto out;
        }
    }
out:
    mutex_unlock(&cpuhp_state_mutex);
    /* 动态状态成功时，返回分配的状态编号供调用者保存 */
    if (!ret && dynstate)
        return state;
    return ret;
}
```

### 14.3 动态状态槽位分配

```
动态状态槽位分布（include/linux/cpuhotplug.h:123,243）：

PREPARE 区段动态槽：
  CPUHP_BP_PREPARE_DYN     (基准值)
  CPUHP_BP_PREPARE_DYN + 1
  ...
  CPUHP_BP_PREPARE_DYN + 19  (共 20 个槽位)
  CPUHP_BP_PREPARE_DYN_END

ONLINE 区段动态槽：
  CPUHP_AP_ONLINE_DYN      (基准值)
  CPUHP_AP_ONLINE_DYN + 1
  ...
  CPUHP_AP_ONLINE_DYN + 39  (共 40 个槽位)
  CPUHP_AP_ONLINE_DYN_END

使用方式：
  int state = cpuhp_setup_state(CPUHP_AP_ONLINE_DYN, "xxx:online",
                                startup_fn, teardown_fn);
  /* state 此时为实际分配的槽位编号（>= CPUHP_AP_ONLINE_DYN） */
  /* 后续 cpuhp_remove_state(state) 时需要使用这个返回值 */
```

### 14.4 多实例回调模式

```c
/* 驱动初始化时注册多实例回调 */
static int mydrv_setup_hotplug(void)
{
    /* 先注册多实例状态（不立即调用） */
    int state = cpuhp_setup_state_multi(CPUHP_AP_ONLINE_DYN,
                                        "mydrv:online",
                                        mydrv_cpu_online,
                                        mydrv_cpu_offline);
    if (state < 0)
        return state;

    /* 为每个设备实例单独添加 */
    list_for_each_entry(dev, &mydrv_devices, list) {
        dev->hotplug_state = state;
        cpuhp_state_add_instance(state, &dev->node);
        /* 此时会立即对已在线 CPU 调用 mydrv_cpu_online */
    }
    return 0;
}

/* CPU online 回调 */
static int mydrv_cpu_online(unsigned int cpu, struct hlist_node *node)
{
    /* 通过 hlist_node 获取设备实例 */
    struct mydrv_dev *dev = hlist_entry(node, struct mydrv_dev, node);
    /* 针对该 CPU 初始化该设备的 per-CPU 资源 */
    return 0;
}
```

---

## 15. Per-CPU 变量底层内存布局

### 15.1 启动时初始化流程

```
内核启动时 per-CPU 区域初始化（mm/percpu.c:2511）：

start_kernel()
  |
  +-> setup_per_cpu_areas()           <- 架构相关，如 x86:
  |     setup_per_cpu_areas()         <- arch/x86/kernel/setup_percpu.c
  |       |
  |       +-- pcpu_embed_first_chunk()   <- 嵌入方式（默认）
  |       |     或
  |       +-- pcpu_page_first_chunk()    <- 分页方式
  |       |
  |       +-- pcpu_setup_first_chunk(ai, base_addr)
  |             |
  |             +-- 为每个 CPU 复制 .data..percpu 模板
  |             +-- 设置 pcpu_unit_offsets[]
  |             +-- 设置 pcpu_base_addr
  |             +-- 初始化 pcpu_first_chunk
  |
  +-> per_cpu_ptr_init()              <- 设置 __per_cpu_offset[]
```

### 15.2 __per_cpu_offset 数组

```
__per_cpu_offset[] 是访问 per-CPU 变量的关键（include/linux/percpu.h:76）：

  extern const unsigned long *pcpu_unit_offsets;

  __per_cpu_offset[cpu] = pcpu_base_addr - __per_cpu_start
                         + pcpu_unit_offsets[cpu]

访问公式：
  per_cpu_ptr(ptr, cpu) = ptr + __per_cpu_offset[cpu]
  (其中 ptr 是 .data..percpu 段中的"模板"偏移地址)

图示（以 64-bit，4 CPU 为例）：

  .data..percpu 段（虚拟地址）：
  +----------+
  | var_a    |  <- &var_a = 0xffff_8000_1234_5000（模板地址）
  | var_b    |  <- &var_b = 0xffff_8000_1234_5008
  +----------+

  运行时 per-CPU 区（物理内存）：
  pcpu_base_addr = 0xffff_c000_0000_0000

  CPU0 unit offset = 0x00000
  CPU1 unit offset = 0x10000
  CPU2 unit offset = 0x20000
  CPU3 unit offset = 0x30000

  CPU0 的 var_a 地址 = 0xffff_c000_0000_0000 + 0x00000 + (模板偏移)
  CPU1 的 var_a 地址 = 0xffff_c000_0000_0000 + 0x10000 + (模板偏移)
```

### 15.3 x86 上的加速访问

x86_64 架构将 per-CPU 基地址存储在 `%gs` 段寄存器中，访问 per-CPU 变量时只需一条 `mov` 指令加 `%gs` 前缀：

```
x86_64 per-CPU 访问汇编示例：

/* this_cpu_read(my_counter) 编译为 */
mov %gs:my_counter(%rip), %eax

/* per_cpu(my_counter, cpu) 编译为 */
mov __per_cpu_offset(,%rdi,8), %rax   /* 加载 CPU 偏移 */
mov my_counter(%rax), %eax            /* 读取 per-CPU 变量 */

/* x86 通过 MSR_GS_BASE 寄存器存储当前 CPU 的 unit 基地址 */
/* wrmsrl(MSR_GS_BASE, (unsigned long)pcpu_unit_base); */
```

### 15.4 模块的 Per-CPU 变量

内核模块使用的 per-CPU 变量从 **Reserved Area** 分配（由 `PERCPU_MODULE_RESERVE` 控制大小，默认 8KB）：

```
模块 per-CPU 变量分配路径：

module_core_size 计算时包含 .data..percpu 节大小
  |
  +-> percpu_modalloc()      <- kernel/module/main.c
  |     调用 pcpu_alloc(size, align, reserved=true)
  |     从 pcpu_reserved_chunk 分配
  |
  +-> 模块加载后，per_cpu_ptr(mod->percpu, cpu) 可正常使用
  |
  +-> 模块卸载时 percpu_modfree() 归还
```

---

## 16. 动态 Per-CPU 分配器 pcpu_alloc 深度分析

### 16.1 pcpu_alloc_noprof() 完整流程

源码：`mm/percpu.c:1736`

```
pcpu_alloc_noprof(size, align, reserved, gfp)
  |
  +-- 参数校验与规整
  |     size = ALIGN(size, PCPU_MIN_ALLOC_SIZE)  /* 最小 4 字节对齐 */
  |     bits = size >> PCPU_MIN_ALLOC_SHIFT       /* 转换为位数 */
  |
  +-- [reserved 路径] 从 pcpu_reserved_chunk 分配
  |     适用于模块 per-CPU 变量
  |
  +-- [正常路径] 遍历 slot 链表查找合适 chunk
  |     for (slot = pcpu_size_to_slot(size); slot <= pcpu_free_slot; slot++)
  |       list_for_each_entry_safe(chunk, next, &pcpu_chunk_lists[slot])
  |         off = pcpu_find_block_fit(chunk, bits, bit_align, is_atomic)
  |         if (off >= 0)
  |           off = pcpu_alloc_area(chunk, bits, bit_align, off)
  |           if (off >= 0) goto area_found
  |
  +-- [无合适 chunk] 创建新 chunk
  |     pcpu_create_chunk(gfp)
  |       pcpu_alloc_chunk(gfp)   <- 分配 chunk 元数据
  |       pcpu_populate_chunk()   <- 分配实际物理页
  |       pcpu_chunk_relocate()   <- 插入 slot 链表
  |
  +-- area_found:
  |     pcpu_mem_zalloc() 清零分配区域
  |     对每个 CPU 的 unit 偏移执行清零
  |     pcpu_alloc_tag_alloc_hook() (cgroup 追踪)
  |
  +-- 返回 per-CPU 指针（偏移地址形式）
```

### 16.2 pcpu_alloc_chunk() — 分配 Chunk 元数据

源码：`mm/percpu.c:1431`

```c
static struct pcpu_chunk *pcpu_alloc_chunk(gfp_t gfp)
{
    struct pcpu_chunk *chunk;
    int region_bits;

    chunk = pcpu_mem_zalloc(pcpu_chunk_struct_size, gfp);
    if (!chunk)
        return NULL;

    INIT_LIST_HEAD(&chunk->list);
    chunk->nr_pages = pcpu_unit_pages;
    region_bits = pcpu_chunk_map_bits(chunk);

    /* 分配分配位图（alloc_map）：记录哪些槽已被分配 */
    chunk->alloc_map = pcpu_mem_zalloc(
        BITS_TO_LONGS(region_bits) * sizeof(chunk->alloc_map[0]), gfp);

    /* 分配边界位图（bound_map）：记录分配区域的边界 */
    chunk->bound_map = pcpu_mem_zalloc(
        BITS_TO_LONGS(region_bits + 1) * sizeof(chunk->bound_map[0]), gfp);

    /* 分配元数据块数组（md_blocks）：每页一个，加速查找 */
    chunk->md_blocks = pcpu_mem_zalloc(
        pcpu_chunk_nr_blocks(chunk) * sizeof(chunk->md_blocks[0]), gfp);

    pcpu_init_md_blocks(chunk);

    /* 初始时全部空闲 */
    chunk->free_bytes = chunk->nr_pages * PAGE_SIZE;

    return chunk;
}
```

### 16.3 pcpu_find_block_fit() — 快速查找空闲块

源码：`mm/percpu.c:1110`

该函数利用 `pcpu_block_md` 中的 `scan_hint` 和 `contig_hint` 加速查找：

```
查找策略（两阶段）：

阶段一：检查 chunk 级别的 contig_hint
  如果 chunk_md.contig_hint < alloc_bits，直接返回 -1（该 chunk 无法满足）

阶段二：逐块扫描 md_blocks[]
  从 chunk_md.scan_hint_start 开始（跳过已知不满足的块）
  对每个 block：
    如果 block.contig_hint >= alloc_bits：
      调用 pcpu_next_fit_region() 找到具体偏移
    否则：
      检查跨 block 边界的连续空间（right_free + left_free）

位图元数据加速原理：
  每个 pcpu_block_md 覆盖 PAGE_SIZE/PCPU_MIN_ALLOC_SIZE 个位（通常 1024 位）
  scan_hint：已知此块内最大连续空闲大小（可能过时，用于快速筛选）
  contig_hint：精确的最大连续空闲大小（始终准确）
  left_free/right_free：块边缘的空闲大小（用于跨块合并）
```

### 16.4 free_percpu() — 释放流程

源码：`mm/percpu.c:2232`

```
free_percpu(ptr)
  |
  +-- __pcpu_ptr_to_addr(ptr)     <- 转换为内核虚拟地址
  +-- pcpu_get_page_chunk(page)   <- 通过 page->private 找到 chunk
  +-- pcpu_free_area(chunk, off)  <- 在位图中标记释放
  |     更新 alloc_map、bound_map
  |     更新受影响的 md_blocks 的 contig_hint 等元数据
  |     pcpu_chunk_relocate(chunk, oslot)  <- 重新插入 slot 链表
  |
  +-- 检查是否需要触发内存归还（页释放）
  |     if (need_balance) pcpu_schedule_balance_work()
  |
  +-- 触发 pcpu_balance_workfn() 工作队列（异步执行）
        pcpu_balance_free()       <- 释放全空的 chunk
        pcpu_reclaim_populated()  <- 回收未使用的页面
        pcpu_balance_populated()  <- 补充不足的页面
```

### 16.5 Chunk 填充与页面管理

```
Chunk 填充状态位图（populated[]）：

  每个 bit 对应 chunk 中的一个页面
  0 = 未填充（虚拟地址已映射，但物理页尚未分配）
  1 = 已填充（物理页已分配并映射）

填充触发时机：
  pcpu_alloc_noprof() 发现目标区域某些页未填充
    +-> pcpu_populate_chunk(chunk, rs, re, gfp)
          for each page in [rs, re):
            alloc_pages_node(nid, gfp, 0)   <- 在对应 NUMA 节点分配
            map_kernel_range()               <- 建立内核页表映射
            set_bit(page_index, populated)

去填充触发时机：
  pcpu_balance_workfn() -> pcpu_reclaim_populated()
    对 pcpu_sidelined_slot 链表中空闲比例高的 chunk：
      unmap_kernel_range()    <- 解除页表映射
      __free_page()           <- 归还物理页
      clear_bit()             <- 清除 populated 位
```

---

## 17. 静态 Per-CPU 与动态 Per-CPU 对比

### 17.1 两种方式的本质区别

```
+------------------+----------------------------+---------------------------+
| 特性             | 静态 Per-CPU               | 动态 Per-CPU              |
+------------------+----------------------------+---------------------------+
| 声明方式         | DEFINE_PER_CPU(type, name) | alloc_percpu(type)        |
| 分配时机         | 编译时（链接脚本）          | 运行时（pcpu_alloc）       |
| 存储位置         | .data..percpu 节           | pcpu_first_chunk 动态区   |
| 生命周期         | 与内核镜像相同              | 手动 alloc/free           |
| 模块支持         | 模块内可用                  | 内核模块推荐使用           |
| 对齐保证         | 链接时按节属性对齐           | 按请求对齐                 |
| 访问效率         | 略优（直接偏移）             | 等同（相同的偏移机制）     |
| 典型用途         | 调度器 rq、NUMA node id 等 | 驱动动态创建的 per-CPU 对象|
+------------------+----------------------------+---------------------------+
```

### 17.2 何时选择静态 vs 动态

**使用静态 `DEFINE_PER_CPU` 的场景**：
- 内核核心数据结构（如 `struct rq`、`struct softnet_data`）
- 生命周期与内核镜像相同的全局变量
- 需要在 `__init` 之前使用的变量

**使用动态 `alloc_percpu` 的场景**：
- 驱动程序中的 per-CPU 统计计数器
- 需要运行时决定是否创建的 per-CPU 对象
- 内核模块（模块卸载时必须释放）
- 需要在不同子系统间传递所有权的 per-CPU 数据

### 17.3 静态 Per-CPU 内存开销计算

```
系统内存开销估算（以 256 CPU 系统为例）：

静态 per-CPU 区域大小：
  每个 CPU unit 大小：通常 32KB ~ 128KB（取决于内核配置）
  总占用：256 * 64KB = 16MB（典型值）

动态 per-CPU 分配：
  每次 alloc_percpu(size) 实际消耗：size * nr_cpu_ids 字节
  例：alloc_percpu(u64) -> 8 * 256 = 2048 字节
  实际 chunk 填充以页为单位，存在内部碎片

查看方式：
  cat /proc/meminfo | grep Percpu
  # Percpu:           16384 kB  (约等于 nr_cpus * unit_size)
```

---

## 18. SMP 感知的 Per-CPU 操作

### 18.1 操作安全性层次详解

源码：`include/linux/percpu-defs.h:403`

```
操作层次与使用场景：

1. this_cpu_read/write/add/inc/dec/or/and/xchg/cmpxchg()
   - 内部调用 __this_cpu_preempt_check()（DEBUG 模式）
   - 要求：当前代码段不会被迁移（通常需要禁止抢占）
   - 实际上：大多数体系结构将这些编译为原子指令（隐式禁止抢占）
   - 适用：一般内核代码中访问 per-CPU 变量

2. __this_cpu_read/write/add/...()
   - 不进行抢占检查（仅 DEBUG 警告）
   - 要求：调用者必须确保已禁止抢占或中断
   - 适用：中断处理程序、已在 preempt_disable() 区域内

3. raw_cpu_read/write/add/...()
   - 完全不检查，不警告
   - 适用：已知不可抢占的上下文（如 NMI 处理程序）
   - 也适用：不需要原子性保证的读-修改-写序列

4. per_cpu(var, cpu) / per_cpu_ptr(ptr, cpu)
   - 访问任意 CPU 的 per-CPU 变量
   - 无抢占约束（因为不依赖当前 CPU）
   - 读取其他 CPU 的变量时注意内存序（可能看到 stale 数据）
```

### 18.2 this_cpu 操作的原子性

在 x86 架构上，`this_cpu_add(pcp, val)` 被编译为单条 `add` 指令（通过 `%gs` 前缀访问），这在 x86 上天然是原子的（相对于 CPU 自身的迁移）——但注意这不是多 CPU 意义上的原子：

```c
/* include/linux/percpu-defs.h:412 */
#define raw_cpu_read(pcp)    __pcpu_size_call_return(raw_cpu_read_, pcp)
#define raw_cpu_write(pcp, val)  __pcpu_size_call(raw_cpu_write_, pcp, val)
#define raw_cpu_add(pcp, val)    __pcpu_size_call(raw_cpu_add_, pcp, val)

/* x86 实现（arch/x86/include/asm/percpu.h）：
 * raw_cpu_add_4(pcp, val) 展开为：
 *   asm("addl %[val], "__percpu_arg([var])
 *       : [var] "+m" (pcp)
 *       : [val] "ri" (val));
 * __percpu_arg 使用 %% 前缀（x86_64 下为 %gs）
 */
```

### 18.3 local_lock 与 Per-CPU 的结合

对于需要"保护 per-CPU 数据、同时允许 softirq 访问"的场景，内核提供了 `local_lock`（`include/linux/local_lock.h`）：

```c
/* 定义 per-CPU 本地锁 */
struct foo {
    local_lock_t    lock;
    int             data;
};
DEFINE_PER_CPU(struct foo, foo_data) = {
    .lock = INIT_LOCAL_LOCK(foo_data.lock),
};

/* 使用 local_lock 保护 per-CPU 数据 */
local_lock(&foo_data.lock);
__this_cpu_add(foo_data.data, 1);
local_unlock(&foo_data.lock);

/* local_lock 在 PREEMPT_RT 内核中转换为真正的 spinlock */
/* 在非 RT 内核中等价于 preempt_disable()/preempt_enable() */
```

### 18.4 Per-CPU 与 RCU 的交互

当 per-CPU 变量中存储 RCU 保护的指针时，需要特别注意：

```c
/* 典型模式：per-CPU RCU 指针 */
DEFINE_PER_CPU(struct my_obj __rcu *, my_percpu_ptr);

/* 读端（必须在 RCU 读锁内）：*/
rcu_read_lock();
obj = rcu_dereference(*this_cpu_ptr(&my_percpu_ptr));
/* 使用 obj */
rcu_read_unlock();

/* 写端（更新指针）：*/
new_obj = alloc_my_obj();
old_obj = rcu_replace_pointer(*per_cpu_ptr(&my_percpu_ptr, cpu),
                               new_obj, lockdep_is_held(&my_lock));
synchronize_rcu();
free_my_obj(old_obj);

/* 调度器中的实际例子：sd_llc per-CPU 指针 */
/* kernel/sched/topology.c: */
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_llc);
```

---

## 19. CPU Offline 时的资源迁移

### 19.1 中断迁移详解

源码：`kernel/irq/cpuhotplug.c:171`

```c
void irq_migrate_all_off_this_cpu(void)
{
    struct irq_desc *desc;
    unsigned int irq;

    /* 遍历系统中所有活跃的 IRQ */
    for_each_active_irq(irq) {
        bool affinity_broken;

        desc = irq_to_desc(irq);
        scoped_guard(raw_spinlock, &desc->lock) {
            /* 迁移单个 IRQ 的亲和性 */
            affinity_broken = migrate_one_irq(desc);
            if (affinity_broken && desc->affinity_notify)
                irq_affinity_schedule_notify_work(desc);
        }
        if (affinity_broken) {
            pr_debug_ratelimited("IRQ %u: no longer affine to CPU%u\n",
                                 irq, smp_processor_id());
        }
    }
}
```

中断迁移的决策逻辑（`kernel/irq/cpuhotplug.c:60 migrate_one_irq()`）：

```
migrate_one_irq(desc)
  |
  +-- 获取当前有效亲和性掩码
  +-- 检查是否绑定在当前（即将下线）CPU 上
  |
  +-- 若 affiniy 掩码只有下线 CPU：
  |     使用 irq_select_affinity_usr() 自动选择新 CPU
  |     或使用 cpumask_any_and(aff, cpu_online_mask) 选择在线 CPU
  |
  +-- irq_do_set_affinity(data, new_mask, false)
        -> chip->irq_set_affinity()    <- 通知硬件中断控制器
        -> cpumask_copy(affinity)      <- 更新内核记录的亲和性
```

### 19.2 RCU 回调迁移

源码：`kernel/rcu/tree.c:4447`

```c
void rcutree_migrate_callbacks(int cpu)
{
    unsigned long flags;
    struct rcu_data *my_rdp;
    struct rcu_node *my_rnp;
    /* 获取死亡 CPU 的 rcu_data（per-CPU 变量） */
    struct rcu_data *rdp = per_cpu_ptr(&rcu_data, cpu);
    bool needwake;

    /* 若该 CPU 的 RCU 回调已 offload（nocbs），不需要迁移 */
    if (rcu_rdp_is_offloaded(rdp))
        return;

    raw_spin_lock_irqsave(&rcu_state.barrier_lock, flags);
    if (rcu_segcblist_empty(&rdp->cblist)) {
        raw_spin_unlock_irqrestore(&rcu_state.barrier_lock, flags);
        return;  /* 无回调需迁移 */
    }

    WARN_ON_ONCE(rcu_rdp_cpu_online(rdp));  /* 该 CPU 必须已离线 */
    rcu_barrier_entrain(rdp);   /* 处理 rcu_barrier() 相关簿记 */

    /* 将回调合并到当前（控制）CPU 的 rcu_data */
    my_rdp = this_cpu_ptr(&rcu_data);
    my_rnp = my_rdp->mynode;
    rcu_nocb_lock(my_rdp);
    WARN_ON_ONCE(!rcu_nocb_flush_bypass(my_rdp, NULL, jiffies, false));
    raw_spin_lock_rcu_node(my_rnp);

    /* 合并回调链表，推进 GP 序号 */
    needwake = rcu_advance_cbs(my_rnp, rdp) ||
               rcu_advance_cbs(my_rnp, my_rdp);
    rcu_segcblist_merge(&my_rdp->cblist, &rdp->cblist);

    /* 禁用死亡 CPU 的回调链表 */
    rcu_segcblist_disable(&rdp->cblist);
    /* ... 唤醒 RCU kthread 处理新合并的回调 */
}
```

### 19.3 调度器任务迁移

`sched_cpu_dying()` 在 STARTING 区段 teardown 时调用（`kernel/sched/core.c:8516`）：

```c
int sched_cpu_dying(unsigned int cpu)
{
    struct rq *rq = cpu_rq(cpu);
    struct rq_flags rf;

    /* 停止调度 tick */
    sched_tick_stop(cpu);

    rq_lock_irqsave(rq, &rf);
    update_rq_clock(rq);

    /*
     * 验证：在 CPUHP_AP_SCHED_WAIT_EMPTY teardown 之后，
     * runqueue 上应只剩下 idle 线程（nr_running == 1）
     * 如果还有其他任务，说明某个 hotplug 回调未正确迁移任务
     */
    if (rq->nr_running != 1 || rq_has_pinned_tasks(rq)) {
        WARN(true, "Dying CPU not properly vacated!");
        dump_rq_tasks(rq, KERN_WARNING);
    }

    /* 停止 DL server（deadline 调度器组件） */
    dl_server_stop(&rq->fair_server);

    rq_unlock_irqrestore(rq, &rf);

    /* 折叠该 CPU 的负载贡献到全局计数 */
    calc_load_migrate(rq);
    update_max_interval();
    hrtick_clear(rq);
    sched_core_cpu_dying(cpu);
    return 0;
}
```

### 19.4 select_fallback_rq() — 任务迁移目标选择

源码：`kernel/sched/core.c:3447`

```c
static int select_fallback_rq(int cpu, struct task_struct *p)
{
    int nid = cpu_to_node(cpu);
    const struct cpumask *nodemask = NULL;
    enum { cpuset, possible, fail } state = cpuset;
    int dest_cpu;

    /*
     * 优先选择同 NUMA 节点的 CPU，减少跨节点开销
     * 若节点已下线（cpu_to_node 返回 -1），跳过节点内搜索
     */
    if (nid != -1) {
        nodemask = cpumask_of_node(nid);
        for_each_cpu(dest_cpu, nodemask) {
            if (is_cpu_allowed(p, dest_cpu))
                return dest_cpu;
        }
    }

    for (;;) {
        /* 在进程允许的 CPU 掩码（cpus_ptr）中找在线 CPU */
        for_each_cpu(dest_cpu, p->cpus_ptr) {
            if (!is_cpu_allowed(p, dest_cpu))
                continue;
            goto out;
        }

        /* 逐级放宽限制 */
        switch (state) {
        case cpuset:
            /* 先尝试放宽 cpuset 限制 */
            if (cpuset_cpus_allowed_fallback(p)) {
                state = possible;
                break;
            }
            fallthrough;
        case possible:
            /* 允许使用所有 possible CPU */
            set_cpus_allowed_force(p, task_cpu_fallback_mask(p));
            state = fail;
            break;
        case fail:
            BUG();  /* 不应到达此处 */
        }
    }
out:
    /* 若没找到合适 CPU，迁移到 CPU0 */
    if (dest_cpu >= nr_cpu_ids) {
        dest_cpu = cpumask_any(cpu_active_mask);
        /* 最坏情况：只要系统还有在线 CPU，就一定能找到 */
    }
    return dest_cpu;
}
```

### 19.5 SLUB 分配器的 Per-CPU Freelist 清理

当 CPU offline 时，SLUB 分配器需要将该 CPU 的 per-CPU freelist 归还给全局（`mm/slub.c:8410`）：

```c
/* SLUB 注册的 hotplug teardown 回调 */
cpuhp_setup_state_nocalls(CPUHP_SLUB_DEAD, "slub:dead",
                          NULL, slub_cpu_dead);

static int slub_cpu_dead(unsigned int cpu)
{
    struct kmem_cache *s;

    /* 遍历所有 slab cache，清理该 CPU 的 per-CPU slab */
    mutex_lock(&slab_mutex);
    list_for_each_entry(s, &slab_caches, list) {
        /*
         * 将 per-CPU slab（pcpu_slab）中的对象归还给 node slab
         * 防止内存泄漏
         */
        flush_cpu_slab(s, cpu);
    }
    mutex_unlock(&slab_mutex);
    return 0;
}
```

---

## 20. NUMA 节点热插与内存通知链

### 20.1 内存块状态机

源码：`include/linux/memory.h:67`

```
内存块（memory_block）状态转换：

  MEM_OFFLINE
       |
       | memory_notify(MEM_GOING_ONLINE, &arg)
       |   -> 各子系统准备（分配元数据等）
       v
  MEM_GOING_ONLINE
       |
       | online_pages()
       |   -> 将页面加入 buddy 系统
       |   -> 更新 zone 统计
       v
  MEM_ONLINE
       |
       | memory_notify(MEM_ONLINE, &arg)
       |   -> 通知各子系统内存已可用
       v
  [使用中]

  MEM_ONLINE
       |
       | memory_notify(MEM_GOING_OFFLINE, &arg)
       v
  MEM_GOING_OFFLINE
       |
       | offline_pages()
       |   -> 迁移页面到其他节点
       |   -> 从 buddy 系统移除
       v
  MEM_OFFLINE
```

### 20.2 memory_notify 通知优先级

`include/linux/memory.h:114` 定义了不同子系统的回调优先级（数值越高越先执行）：

```
#define DEFAULT_CALLBACK_PRI    0   /* 默认优先级 */
#define SLAB_CALLBACK_PRI       1   /* SLAB/SLUB 分配器 */
#define CXL_CALLBACK_PRI        5   /* CXL 内存设备 */
#define HMAT_CALLBACK_PRI       6   /* HMAT（异构内存属性表）*/
#define MM_COMPUTE_BATCH_PRI   10   /* 内存管理批量计算 */
#define CPUSET_CALLBACK_PRI    10   /* cpuset 子系统 */

优先级规则：
  MEM_GOING_ONLINE:  从高到低执行（准备阶段，高优先级先准备）
  MEM_ONLINE:        从高到低执行
  MEM_GOING_OFFLINE: 从低到高执行（撤销阶段，与准备相反）
  MEM_OFFLINE:       从低到高执行
```

### 20.3 NUMA 节点热插时的 CPU-NUMA 关联更新

当新 NUMA 节点上线时，内核需要更新 CPU 到节点的映射关系：

```
NUMA 节点热插流程（以 ARM / ACPI 平台为例）：

1. ACPI 热插通知
   |
   +-> acpi_memory_device_add()
   |     解析 ACPI _HID, _CRS
   |
   +-> add_memory_resource()       <- mm/memory_hotplug.c
         |
         +-- arch_add_memory()     <- 建立页表映射
         +-- memory_notify(MEM_GOING_ONLINE, ...)
         |     各子系统准备
         +-- online_pages()        <- 加入 buddy system
         +-- memory_notify(MEM_ONLINE, ...)

2. 若新内存属于新 NUMA 节点：
   |
   +-> node_set_online(nid)        <- 将节点加入 node_online_map
   +-> register_one_node(nid)      <- 创建 /sys/devices/system/node/nodeN
   +-> sched_init_node(nid)        <- 初始化调度器 NUMA 状态

3. 更新 CPU-NUMA 关联（若有新 CPU 也一起热插）：
   |
   +-> cpu_to_node[cpu] = nid      <- 更新映射
   +-> per_cpu(numa_node, cpu) = nid  <- 更新 per-CPU 变量
   +-> rebuild_sched_domains()     <- 重建包含新节点的调度域
```

### 20.4 memory_notify 注册示例

```c
/* 内核子系统注册内存热插通知 */
static int my_memory_notifier(struct notifier_block *nb,
                               unsigned long action, void *v)
{
    struct memory_notify *mn = v;

    switch (action) {
    case MEM_GOING_ONLINE:
        /* 新内存即将上线：提前分配元数据 */
        return my_alloc_metadata(mn->start_pfn, mn->nr_pages);

    case MEM_CANCEL_ONLINE:
        /* 上线失败：释放已分配的元数据 */
        my_free_metadata(mn->start_pfn, mn->nr_pages);
        break;

    case MEM_ONLINE:
        /* 内存已上线：执行必要的初始化 */
        my_init_memory_range(mn->start_pfn, mn->nr_pages);
        break;

    case MEM_GOING_OFFLINE:
        /* 内存即将下线：检查是否允许（返回 NOTIFY_BAD 可阻止） */
        if (my_memory_in_use(mn->start_pfn, mn->nr_pages))
            return NOTIFY_BAD;
        break;

    case MEM_OFFLINE:
        /* 内存已下线：清理元数据 */
        my_free_metadata(mn->start_pfn, mn->nr_pages);
        break;
    }
    return NOTIFY_OK;
}

static struct notifier_block my_nb = {
    .notifier_call = my_memory_notifier,
    .priority = DEFAULT_CALLBACK_PRI,
};

/* 注册 */
register_memory_notifier(&my_nb);
```

---

## 21. Per-CPU 在调度器中的应用

### 21.1 struct rq — 每 CPU 运行队列

源码：`kernel/sched/sched.h:1121`

`struct rq` 是调度器最核心的 per-CPU 数据结构，每个 CPU 一个：

```
struct rq 关键字段布局（kernel/sched/sched.h:1121）：

+----------------------------------------+  <- cacheline 0
| nr_running         /* 可运行任务数 */  |
| nr_numa_running    /* NUMA 均衡计数 */ |
| ttwu_pending       /* 待唤醒任务 */   |
| cpu_capacity       /* CPU 容量 */     |
| curr               /* 当前运行任务 */ |
| idle               /* idle 线程 */    |
+----------------------------------------+  <- cacheline 1（锁在独立 cacheline）
| nr_switches        /* 上下文切换次数 */|
| __lock             /* runqueue 自旋锁 */
| nohz_tick_stopped                      |
| nohz_flags                             |
| nohz_csd                               |
+----------------------------------------+  <- CFS/RT/DL 子队列
| cfs_rq             /* CFS 子队列 */   |
| rt_rq              /* RT 子队列 */    |
| dl_rq              /* DL 子队列 */    |
+----------------------------------------+  <- 负载统计
| avg_idle           /* 平均 idle 时间 */|
| max_idle_balance_cost                   |
| prev_steal_time                         |
+----------------------------------------+  <- NUMA 统计
| numa_migrate_on                         |
| nr_numa_running                         |
| nr_preferred_running                    |
+----------------------------------------+
```

关键访问宏（`kernel/sched/sched.h`）：

```c
/* 获取 CPU 对应的 runqueue */
#define cpu_rq(cpu)     (&per_cpu(runqueues, (cpu)))
/* 获取当前 CPU 的 runqueue */
#define this_rq()       this_cpu_ptr(&runqueues)
/* 获取任务所在 CPU 的 runqueue */
#define task_rq(p)      cpu_rq(task_cpu(p))

/* runqueues 是全局 per-CPU 变量 */
DEFINE_PER_CPU_SHARED_ALIGNED(struct rq, runqueues);
/* kernel/sched/core.c:126 */
```

### 21.2 调度统计 Per-CPU 变量

```c
/* kernel/sched/core.c:5430 */
DEFINE_PER_CPU(struct kernel_stat, kstat);
DEFINE_PER_CPU(struct kernel_cpustat, kernel_cpustat);

/* struct kernel_stat 包含：
 *   irqs_sum      - 中断次数统计
 *   softirqs[]    - 各类软中断次数
 * struct kernel_cpustat 包含：
 *   cpustat[CPUTIME_*] - user/nice/system/idle/iowait/irq/softirq 时间
 */

/* 访问方式 */
u64 user_time = kcpustat_cpu(cpu).cpustat[CPUTIME_USER];
/* kcpustat_cpu() 展开为 per_cpu(kernel_cpustat, cpu) */
```

### 21.3 调度域 Per-CPU 指针

```c
/* kernel/sched/topology.c */
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_llc);
DEFINE_PER_CPU(int, sd_llc_size);
DEFINE_PER_CPU(int, sd_llc_id);
DEFINE_PER_CPU(int, sd_share_id);
DEFINE_PER_CPU(struct sched_domain_shared __rcu *, sd_llc_shared);
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_numa);
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_asym_packing);
DEFINE_PER_CPU(struct sched_domain __rcu *, sd_asym_cpucapacity);

/* 判断两个 CPU 是否在同一 LLC 域 */
static inline bool cpus_share_cache(int this_cpu, int that_cpu)
{
    if (this_cpu == that_cpu)
        return true;
    return per_cpu(sd_llc_id, this_cpu) == per_cpu(sd_llc_id, that_cpu);
}
```

### 21.4 负载均衡中的 Per-CPU 操作

```
load_balance() 中的 per-CPU 数据流：

scheduler_tick()           <- 每个 tick 在各 CPU 上独立执行
  |
  +-> trigger_load_balance(rq)
  |     if (time_after_eq(jiffies, rq->next_balance))
  |       raise_softirq(SCHED_SOFTIRQ)
  |
  v
run_rebalance_domains()    <- SCHED_SOFTIRQ 处理函数
  |
  +-> rebalance_domains(this_rq(), idle)
  |     for_each_domain(cpu, sd) {   /* 从 LLC 域到 NUMA 域 */
  |       if (sd->flags & SD_LOAD_BALANCE)
  |         load_balance(cpu, rq, sd, idle, &continue_balancing)
  |     }
  |
  load_balance()
    |
    +-- find_busiest_group(sd, ...)
    |     遍历调度组，使用 per-CPU 的 sg_status 统计
    |     找到最忙的调度组
    |
    +-- find_busiest_queue(sd, group, ...)
    |     在最忙的调度组中找最忙的 CPU（runqueue）
    |
    +-- move_tasks(dst_rq, src_rq, ...)
          实际迁移任务
```

---

## 22. Per-CPU 在网络栈中的应用

### 22.1 softnet_data — 核心网络 Per-CPU 结构

源码：`include/linux/netdevice.h:3515`

```c
struct softnet_data {
    struct list_head    poll_list;       /* NAPI poll 队列 */
    struct sk_buff_head process_queue;   /* 待处理的数据包 */
    local_lock_t        process_queue_bh_lock;

    /* 统计计数（仅本 CPU 写，其他 CPU 可读） */
    unsigned int        processed;      /* 已处理数据包数 */
    unsigned int        time_squeeze;   /* budget 耗尽次数 */

    /* 发送相关 */
    struct Qdisc       *output_queue;   /* 待发送的队列规则 */
    struct Qdisc      **output_queue_tailp;
    struct sk_buff     *completion_queue; /* 待完成释放的 skb */

    /* 发送路径的 per-CPU 状态 */
    struct netdev_xmit  xmit;           /* 包含 recursion 计数 */

    /* RPS（Receive Packet Steering）相关 */
    unsigned int        input_queue_head ____cacheline_aligned_in_smp;
    call_single_data_t  csd ____cacheline_aligned_in_smp;
    struct softnet_data *rps_ipi_next;
    unsigned int        cpu;

    /* 接收队列 */
    struct sk_buff_head input_pkt_queue;
    struct napi_struct  backlog;        /* 非 NAPI 驱动的 backlog */

    /* NUMA 感知的丢包计数 */
    struct numa_drop_counters drop_counters;

    /* 延迟处理 */
    int                 defer_ipi_scheduled ____cacheline_aligned_in_smp;
    call_single_data_t  defer_csd;
};

DECLARE_PER_CPU_ALIGNED(struct softnet_data, softnet_data);
/* net/core/dev.c:462 */
```

`____cacheline_aligned_in_smp` 注解确保 `input_queue_head` 独占一个 cacheline，避免与写端（本 CPU）数据产生伪共享。

### 22.2 网络收包路径的 Per-CPU 操作

```
数据包接收路径（以 NAPI 驱动为例）：

硬件中断
  |
  +-> napi_schedule(&dev->napi)
  |     __napi_schedule(this_cpu_ptr(&softnet_data), n)
  |       list_add_tail(&n->poll_list, &sd->poll_list)
  |       raise_softirq_irqoff(NET_RX_SOFTIRQ)
  |
NET_RX_SOFTIRQ 处理函数 net_rx_action()：
  |
  +-- sd = this_cpu_ptr(&softnet_data)
  |
  +-- list_splice_init(&sd->poll_list, &list)
  |
  +-- while (!list_empty(&list)) {
  |     n = list_first_entry(&list, struct napi_struct, poll_list)
  |     work = n->poll(n, budget)        <- 调用驱动 poll 函数
  |     sd->processed += work
  |     if (work < budget) {
  |       napi_complete(n)               <- NAPI 处理完毕
  |     } else {
  |       sd->time_squeeze++             <- budget 耗尽
  |       list_move_tail(&n->poll_list, &repoll) <- 下次再试
  |     }
  |   }
```

### 22.3 发送路径的 Per-CPU 保护

```c
/* 发送递归检测（net/core/dev.c:3584）*/
static inline int get_xmit_recursion(void)
{
    return this_cpu_read(softnet_data.xmit.recursion);
}

static inline bool recursion_limit_reached(void)
{
    return unlikely(__this_cpu_read(softnet_data.xmit.recursion) >
                    XMIT_RECURSION_LIMIT);
}

static inline void net_xmit_recursion_inc(void)
{
    __this_cpu_inc(softnet_data.xmit.recursion);
}

/* 防止发送队列递归（如 skb_xmit -> nf_hook -> skb_xmit 死循环）*/
```

### 22.4 网络驱动的热插拔回调

```c
/* 网络子系统注册 CPU hotplug 回调（net/core/dev.c:13284）*/
cpuhp_setup_state_nocalls(CPUHP_NET_DEV_DEAD, "net/dev:dead",
                          NULL, dev_cpu_dead);

static int dev_cpu_dead(unsigned int oldcpu)
{
    struct softnet_data *sd, *oldsd;
    unsigned long flags;

    /*
     * CPU 下线时，将该 CPU 的 softnet_data 队列中
     * 尚未处理的数据包迁移到当前 CPU
     */
    local_irq_save(flags);
    oldsd = per_cpu_ptr(&softnet_data, oldcpu);

    /* 迁移 process_queue */
    skb_queue_splice_init(&oldsd->process_queue,
                          &sd->process_queue);

    /* 迁移 input_pkt_queue */
    skb_queue_splice_init(&oldsd->input_pkt_queue,
                          &sd->input_pkt_queue);

    /* 迁移 output_queue（待发送的 qdisc） */
    /* ... */

    local_irq_restore(flags);
    return 0;
}
```

### 22.5 page_pool 的 Per-CPU 缓存

Linux 6.x 引入了 `page_pool` 机制，为网络驱动提供高性能的 per-CPU 页面缓存：

```c
/* include/linux/netdevice.h */
struct page_pool_bh {
    struct page_pool *pool;
};

DEFINE_PER_CPU(struct page_pool_bh, system_page_pool);
/* net/core/dev.c:471 */

/* 使用场景：XDP 程序从 per-CPU page pool 分配页面 */
err = skb_cow_data_for_xdp(this_cpu_read(system_page_pool.pool),
                            pskb, prog);
/* net/core/dev.c:5512 */
```

---

## 23. Per-CPU 在内存分配器中的应用

### 23.1 SLUB 分配器的 Per-CPU Slab

SLUB 是现代 Linux 内核默认的 slab 分配器，大量使用 per-CPU 结构加速分配：

```
SLUB 分配路径（kmalloc/kmem_cache_alloc）：

kmem_cache_alloc(s, gfp)
  |
  +-- [快速路径] slab_alloc_node()
  |     pcs = this_cpu_ptr(s->cpu_sheaves)    <- 获取 per-CPU sheave
  |     local_lock(&pcs->lock)                <- 本地锁（软中断安全）
  |     object = get_freepointer(s, pcs->freelist)  <- 从 freelist 取对象
  |     if (object) {
  |       pcs->freelist = get_freepointer(s, object)
  |       pcs->tid = next_tid(pcs->tid)
  |       return object;
  |     }
  |
  +-- [慢速路径] __slab_alloc()
        从 node slab 补充 per-CPU freelist
```

### 23.2 vmstat Per-CPU 计数器

```c
/* include/linux/vmstat.h */
/* VM 统计计数器也是 per-CPU 的，通过 fold 机制聚合 */
DEFINE_PER_CPU(struct vm_event_state, vm_event_states);

/* 快速路径：仅更新 per-CPU 计数器 */
static inline void count_vm_event(enum vm_event_item item)
{
    this_cpu_inc(vm_event_states.event[item]);
}

/* 慢速路径（读取时）：聚合所有 CPU 的计数 */
void all_vm_events(unsigned long *ret)
{
    int cpu;
    memset(ret, 0, NR_VM_EVENT_ITEMS * sizeof(unsigned long));
    for_each_online_cpu(cpu) {
        int i;
        for (i = 0; i < NR_VM_EVENT_ITEMS; i++)
            ret[i] += per_cpu(vm_event_states.event[i], cpu);
    }
}

/* CPU 下线时（CPUHP_MM_VMSTAT_DEAD）：
 * vmstat_cpu_dead() 将该 CPU 的计数器值合并到全局原子变量 */
```

### 23.3 页分配器的 Per-CPU Pageset

```
Per-CPU Pageset（pcp）优化页分配：

struct per_cpu_pages {
    spinlock_t lock;         /* Protect pcp->lists */
    int count;               /* 当前持有的页数 */
    int high;                /* 高水位（超过则归还给 zone） */
    int batch;               /* 批量补充/归还大小 */
    short free_factor;       /* 动态调整批量大小的因子 */
    short expire;            /* 空闲页的到期计数 */
    struct list_head lists[NR_PCP_LISTS]; /* 不同 migratetype 的页链表 */
};

struct per_cpu_zonestat {
    s8 vm_stat_diff[NR_VM_ZONE_STAT_ITEMS]; /* per-CPU 统计差值 */
    s8 stat_threshold;                       /* 何时 fold 到全局 */
};

/* 每个 zone 的 per-CPU 页集 */
struct zone {
    /* ... */
    struct per_cpu_pages __percpu *per_cpu_pageset;
    struct per_cpu_zonestat __percpu *per_cpu_zonestats;
};
```

页分配快速路径（`mm/page_alloc.c`）：

```
alloc_pages(gfp, order)
  |
  +-- [order=0 且合适的 gfp] rmqueue_pcplist()
  |     struct per_cpu_pages *pcp = per_cpu_ptr(zone->per_cpu_pageset, cpu)
  |     local_lock(&pcp->lock)
  |     page = list_first_entry(list)    <- O(1) 从链表头取页
  |     pcp->count--
  |     return page
  |
  +-- [order>0 或 pcp 为空] __rmqueue()
        从 buddy allocator 获取，顺便补充 pcp
```

---

## 24. CPU 掩码与 CPU 状态管理

### 24.1 四种 CPU 掩码

内核维护四种 CPU 掩码，各有其语义（`include/linux/cpumask.h:84`）：

```
cpu_possible_mask
  - 系统中可能存在的所有 CPU（启动时固定）
  - 包括热插拔时将来可能出现的 CPU
  - 用途：为所有可能的 CPU 预分配 per-CPU 变量

cpu_present_mask
  - 当前已物理存在的 CPU
  - 热插拔时动态变化（CPU 插入时加入，移除时删除）
  - 用途：驱动需要准备每个已存在 CPU 的资源

cpu_online_mask
  - 当前已上线、可被调度器使用的 CPU
  - cpu_up() 时加入，cpu_down() 时移除
  - 用途：调度器、负载均衡、IRQ 分配的核心掩码

cpu_active_mask
  - 当前可用于任务迁移的 CPU
  - 比 cpu_online_mask 略滞后（避免迁移到即将下线的 CPU）
  - 用途：select_fallback_rq() 等任务迁移函数
```

```
掩码关系（通常情况下）：
  cpu_active_mask ⊆ cpu_online_mask ⊆ cpu_present_mask ⊆ cpu_possible_mask

CPU 状态转换时的掩码更新时序：

  CPU online：
    present：在固件/ACPI 通知 CPU 存在时设置
    online：在 CPUHP_AP_ONLINE 状态设置（__cpu_up 之后）
    active：在 CPUHP_AP_ACTIVE 状态设置（ONLINE 区段末尾）

  CPU offline：
    active：在 CPUHP_AP_ACTIVE teardown 时清除（最先清除）
    online：在 CPUHP_AP_OFFLINE / __cpu_disable() 时清除
    present：通常保留（热拔才清除）
```

### 24.2 CPU 掩码操作

```c
/* 常用遍历宏 */
for_each_possible_cpu(cpu) { /* 遍历 possible */ }
for_each_present_cpu(cpu)  { /* 遍历 present  */ }
for_each_online_cpu(cpu)   { /* 遍历 online   */ }

/* 原子测试（无锁）*/
bool online  = cpu_online(cpu);
bool present = cpu_present(cpu);
bool active  = cpu_active(cpu);

/* CPU 数量 */
int n = num_online_cpus();   /* 在线 CPU 数 */
int n = num_possible_cpus(); /* possible CPU 数（用于 per-CPU 分配大小估计）*/

/* 掩码集合操作 */
cpumask_and(dst, src1, src2);      /* 交集 */
cpumask_or(dst, src1, src2);       /* 并集 */
cpumask_andnot(dst, src1, src2);   /* 差集：src1 & ~src2 */
cpumask_copy(dst, src);
cpumask_test_cpu(cpu, mask);
```

---

## 25. 热插拔锁机制

### 25.1 两级锁的设计

```
cpu_add_remove_lock（mutex）    <- 外层锁
  用途：防止并发的 CPU add/remove 操作
  持有时间：整个 cpu_up/cpu_down 过程
  特点：mutex，可睡眠

  +---- 内层保护区间 ----+

cpu_hotplug_lock（percpu rwsem）  <- 内层读写锁
  读者（cpus_read_lock）：
    - 通用内核代码（注册/注销驱动、访问拓扑等）
    - 大量并发读者
    - per-CPU 读计数，几乎无争用
  写者（cpus_write_lock）：
    - cpu_up/cpu_down 执行期间
    - 排他访问，阻止所有读者
  特点：percpu rwsem，读者开销极低
```

### 25.2 cpus_read_lock() 的使用场景

```c
/* 示例：安全地访问 cpu_online_mask */
void my_function(void)
{
    cpus_read_lock();
    /* 在此区间内，cpu_online_mask 稳定（不会有 CPU 上线/下线） */
    for_each_online_cpu(cpu) {
        /* 安全访问每个在线 CPU 的 per-CPU 变量 */
        do_something(per_cpu_ptr(&my_var, cpu));
    }
    cpus_read_unlock();
}

/* 注意：在 cpus_read_lock() 区间内不能调用 cpu_up/cpu_down */
/* 否则会发生死锁（写者等待读者，读者不会释放锁）*/
```

### 25.3 CPU hotplug 状态机的序列化

```
多个并发 cpu_up/cpu_down 的序列化：

Thread A: cpu_up(cpu2)          Thread B: cpu_up(cpu3)
    |                               |
    +-- cpu_maps_update_begin()     +-- cpu_maps_update_begin()
    |   (获取 cpu_add_remove_lock)  |   (等待 Thread A 释放)
    |                               |
    +-- cpus_write_lock()           |
    |   (排他持有 hotplug_lock)      |
    |                               |
    +-- 执行 cpu2 的 bringup        |
    |                               |
    +-- cpus_write_unlock()         |
    |                               |
    +-- cpu_maps_update_done()      |
                                    |
                                    +-- cpu_maps_update_begin()
                                    |   (现在可以获取锁)
                                    |
                                    +-- 执行 cpu3 的 bringup
```

---

## 26. Per-CPU 分配器的内存回收与平衡

### 26.1 pcpu_balance_workfn() 工作原理

源码：`mm/percpu.c:2196`

per-CPU 分配器使用一个工作队列函数异步管理内存：

```c
static void pcpu_balance_workfn(struct work_struct *work)
{
    unsigned int flags = memalloc_noio_save();
    mutex_lock(&pcpu_alloc_mutex);
    spin_lock_irq(&pcpu_lock);

    /* 步骤1：释放全空的 chunk（先执行一次） */
    pcpu_balance_free(false);

    /* 步骤2：将部分填充的 chunk 中的空闲页回收 */
    pcpu_reclaim_populated();

    /* 步骤3：确保有足够的填充页供分配 */
    pcpu_balance_populated();

    /* 步骤4：再次释放（步骤2可能新产生了全空 chunk） */
    pcpu_balance_free(true);

    spin_unlock_irq(&pcpu_lock);
    mutex_unlock(&pcpu_alloc_mutex);
    memalloc_noio_restore(flags);
}
```

### 26.2 Chunk 的三种状态链表

```
pcpu_chunk_lists 的特殊 slot：

  pcpu_to_depopulate_slot  <- 待去填充（有空闲页可回收）
  pcpu_sidelined_slot      <- 已隔离（从正常分配流程退出）
  pcpu_free_slot           <- 全空（可整体释放）

  正常 slot[0..N]          <- 按 free_bytes 分级的正常 chunk

  状态转换：
    full chunk -> 随着 free 操作 -> slot 升高
    slot == pcpu_free_slot -> pcpu_balance_free() 可整体释放
    有空闲页的 chunk -> pcpu_isolate_chunk() -> sidelined slot
    sidelined chunk 的空闲页 -> pcpu_reclaim_populated() 回收
    回收完成 -> pcpu_reintegrate_chunk() 回到正常 slot
```

### 26.3 分配器的 NUMA 感知

per-CPU 分配器在创建新 chunk 时尽量在对应 NUMA 节点分配物理页：

```c
/* pcpu_populate_chunk() 中的 NUMA 感知分配 */
static int pcpu_populate_chunk(struct pcpu_chunk *chunk,
                                int page_start, int page_end, gfp_t gfp)
{
    for (page_idx = page_start; page_idx < page_end; page_idx++) {
        /* 根据 unit 所在 CPU 确定 NUMA 节点 */
        int nid = cpu_to_node(pcpu_unit_cpu(chunk, page_idx));
        struct page *page;

        /* 在该 NUMA 节点分配物理页 */
        page = alloc_pages_node(nid, gfp, 0);
        if (!page)
            goto err;

        /* 建立内核页表映射 */
        err = map_kernel_range(chunk_addr, PAGE_SIZE,
                               PAGE_KERNEL, &page);
        set_bit(page_idx, chunk->populated);
    }
}
```

---

## 27. x86 架构的 Per-CPU 实现细节

### 27.1 GS 段寄存器机制

x86_64 架构用 `%gs` 段寄存器保存当前 CPU 的 per-CPU 基地址：

```
x86_64 per-CPU 访问机制（arch/x86/include/asm/percpu.h）：

  CPU 启动时：
    wrmsrl(MSR_GS_BASE, pcpu_unit_base[cpu])
    /* GS_BASE = pcpu_base_addr + pcpu_unit_offsets[cpu] */

  访问 per-CPU 变量时（编译器生成）：
    %gs:symbol_offset(%rip)   <- 相对寻址
    或
    %gs:0x1234               <- 绝对偏移

  per-CPU 指针运算宏（asm/percpu.h）：
    #define __percpu_arg(x)   "%%"__stringify(__percpu_seg)":%P" #x
    /* x86_64 下 __percpu_seg = gs */
    /* i386 下 __percpu_seg = fs */

  这样 this_cpu_read(var) 编译为单条指令：
    movl %gs:var@GOTPCREL(%rip), %eax
```

### 27.2 x86 CPU bringup 路径

x86 上的 `__cpu_up()` 通过 INIT-SIPI-SIPI 序列唤醒 AP（`arch/x86/kernel/smpboot.c`）：

```
x86 CPU bringup 流程（arch/x86/kernel/smpboot.c）：

do_cpu_up()
  |
  +-> __cpu_up(cpu, idle)
       |
       +-> wakeup_cpu_via_init_sipi_sipi(cpu)
       |     发送 INIT IPI -> 等待 10ms
       |     发送 SIPI IPI（起始页 = trampoline_base）
       |     发送第二次 SIPI（x86 协议要求）
       |
       +-> wait_for_master_cpu_to_release() <- 等待 AP 进入 C 代码
       |
  AP 执行：
       trampoline_start (16-bit real mode)
         |
         +-> protected_mode_jump (切换到保护模式)
         +-> startup_64 (64-bit 模式入口)
         +-> secondary_startup_64_no_verify
               |
               +-> cpu_init()      <- 初始化 GDT/TSS/IDT
               +-> set_cpu_sibling_map()
               +-> gsbase = per_cpu_offset(cpu)
               +-> start_secondary()
                     |
                     +-- notify_cpu_starting(cpu) <- AP_SYNC_HOLD_ACTIVE
                     +-- cpuhp_online_idle()      <- STARTING 区段
```

---

## 28. 热插拔调试与故障注入

### 28.1 调试文件系统接口

```bash
# 完整的热插拔调试接口（需 CONFIG_HOTPLUG_CPU）：

# 查看 CPU 当前热插拔状态（数值对应 enum cpuhp_state）
cat /sys/devices/system/cpu/cpu1/hotplug/state
# 输出示例：272  （CPUHP_ONLINE）

# 查看目标状态
cat /sys/devices/system/cpu/cpu1/hotplug/target

# 注入失败：使指定状态的 startup/teardown 回调返回 -EAGAIN
echo 135 > /sys/devices/system/cpu/cpu1/hotplug/fail
# 然后尝试 echo 1 > /sys/devices/system/cpu/cpu1/online
# CPU 上线会在状态 135（CPUHP_AP_SCHED_STARTING）处失败

# 步进式热插拔（逐步推进到指定状态）
echo 200 > /sys/devices/system/cpu/cpu1/hotplug/target
# 使 CPU 推进到状态 200，而不是完全 online

# 查看所有已注册的热插拔步骤名称
ls /sys/devices/system/cpu/cpu0/hotplug/
# 每个步骤的状态目录
```

### 28.2 Tracepoint 追踪

```bash
# 启用 CPU 热插拔 tracepoints
echo 1 > /sys/kernel/debug/tracing/events/cpuhp/enable

# 查看可用的 cpuhp tracepoints
ls /sys/kernel/debug/tracing/events/cpuhp/
# cpuhp_enter  cpuhp_exit  cpuhp_multi_enter  cpuhp_multi_exit

# 追踪结果示例：
# cpu: 1 target: 272 step: 135 (sched:starting) cb: sched_cpu_starting

# 过滤特定 CPU 的事件
echo "cpu == 3" > /sys/kernel/debug/tracing/events/cpuhp/cpuhp_enter/filter

# 使用 perf 追踪热插拔事件
perf trace -e cpuhp:cpuhp_enter,cpuhp:cpuhp_exit -- sleep 5 &
echo 0 > /sys/devices/system/cpu/cpu3/online
echo 1 > /sys/devices/system/cpu/cpu3/online
```

### 28.3 per-CPU 分配器统计

```bash
# 需要 CONFIG_PERCPU_STATS=y

cat /proc/percpu_alloc_stats
# 输出包括：
#   chunk_count: 当前 chunk 数量
#   max_chunk_count: 历史最大 chunk 数
#   min_alloc_size: 最小分配大小
#   max_alloc_size: 最大分配大小
#   alloc_count: 总分配次数
#   free_count: 总释放次数
#   atomic_count: 原子分配次数
#   atomic_fail: 原子分配失败次数
#   nr_empty_pop_pages: 已填充但空闲的页数

# 通过 /proc/meminfo 快速查看 per-CPU 内存总量
grep Percpu /proc/meminfo
# Percpu:            8192 kB
```

### 28.4 内核 BUG 分析工具

```bash
# 若 CPU offline 后仍有任务残留，内核会触发 WARN 并打印信息：
# "Dying CPU not properly vacated!"
# 并输出 dump_rq_tasks() 的结果（所有任务 pid 和 comm）

# 分析 CPU 热插拔相关的 lockdep 警告
# 在 dmesg 中搜索：
dmesg | grep -E "cpuhp|hotplug|WARN.*cpu"

# KASAN 检测 per-CPU 变量的越界/UAF
# 启用 CONFIG_KASAN，per-CPU 变量区域也受 KASAN 保护
# kasan_unpoison_task_stack() 在 CPU 再次上线时清理 idle 栈的 shadow
```

---

## 29. 实际性能优化案例

### 29.1 案例一：高并发计数器

**问题**：全局原子计数器在高并发下成为瓶颈。

**解决方案**：使用 per-CPU 计数器 + 聚合读取。

```c
/* 反例：全局原子计数器（高并发下性能差）*/
atomic64_t global_counter;

static inline void inc_counter(void)
{
    atomic64_inc(&global_counter);  /* cacheline bounce！*/
}

static inline u64 read_counter(void)
{
    return atomic64_read(&global_counter);
}

/* 正例：per-CPU 计数器 */
DEFINE_PER_CPU(u64, percpu_counter);

static inline void inc_counter(void)
{
    this_cpu_inc(percpu_counter);  /* 仅写本地 cacheline */
}

static inline u64 read_counter(void)
{
    u64 sum = 0;
    int cpu;
    /* 读取时聚合（频率低，开销可接受）*/
    for_each_possible_cpu(cpu)
        sum += per_cpu(percpu_counter, cpu);
    return sum;
}

/* 内核提供了 percpu_counter 结构体封装此模式 */
/* include/linux/percpu_counter.h */
struct percpu_counter {
    raw_spinlock_t lock;
    s64 count;                    /* 全局折叠值 */
#ifdef CONFIG_HOTPLUG_CPU
    struct list_head list;        /* 用于 CPU 下线时折叠 */
#endif
    s32 __percpu *counters;       /* per-CPU 差值 */
};
```

### 29.2 案例二：网络设备发送锁优化

**问题**：多 CPU 同时发送时，网卡队列锁争用严重。

**解决方案**：多队列网卡 + per-CPU 队列绑定（XPS）。

```c
/* XPS（Transmit Packet Steering）：将 CPU 绑定到特定发送队列
 *
 * 配置方式：
 *   /sys/class/net/eth0/queues/tx-0/xps_cpus
 *   echo 01 > xps_cpus  # 将 CPU0 绑定到 tx 队列 0
 *   echo 02 > xps_cpus  # 将 CPU1 绑定到 tx 队列 1
 *
 * 内核实现（net/core/dev.c）：
 */
static u16 get_xps_queue(struct net_device *dev,
                          struct net_device *sb_dev,
                          struct sk_buff *skb)
{
    /* 根据当前 CPU 选择对应的发送队列 */
    int cpu = smp_processor_id();
    struct xps_dev_maps *dev_maps;
    /* 查找该 CPU 对应的队列集合 */
    dev_maps = rcu_dereference(dev->xps_maps[XPS_CPUS]);
    /* 返回最优队列 */
    return netdev_pick_tx(dev, skb, cpu);
}

/* 效果：每个 CPU 独占一个发送队列，完全消除锁争用 */
```

### 29.3 案例三：调度器 tick 优化（tickless）

```bash
# 问题：高性能计算任务被定期调度 tick 打断，产生抖动

# 解决方案：nohz_full + rcu_nocbs 完全隔离
# 内核参数（/etc/default/grub）：
GRUB_CMDLINE_LINUX="isolcpus=domain,nohz,2-7 rcu_nocbs=2-7"

# 验证效果（应用程序视角）：
# 在隔离 CPU 上运行程序，用 cyclictest 测量抖动
taskset -c 3 cyclictest -l100000 -m -n -p99 -t1 -q

# 期望结果（理想情况）：
# T: 0 (12345) P:99 I:1000 C:100000 Min:    3 Act:   4 Avg:    4 Max:   12
# Max 延迟从数百微秒降低到个位数微秒

# 内核层面的验证：
cat /sys/kernel/debug/tracing/events/timer/hrtimer_expire_entry/enable
# 在隔离 CPU 上，hrtimer 事件应该极少
```

### 29.4 案例四：NUMA 本地内存分配

```c
/* 问题：跨 NUMA 节点的内存分配导致高延迟 */

/* 反例：不考虑 NUMA 的分配 */
void *buf = kmalloc(size, GFP_KERNEL);
/* 可能在任意 NUMA 节点分配 */

/* 正例：NUMA 感知的分配 */
void *buf = kmalloc_node(size, GFP_KERNEL, numa_node_id());
/* 在当前 CPU 所在节点分配 */

/* 或者使用 NUMA 感知的 per-CPU 分配器 */
struct percpu_counter stats;
percpu_counter_init(&stats, 0, GFP_KERNEL);
/* percpu_counter_init 内部使用 alloc_percpu_gfp，
 * 为每个 CPU 在其所属 NUMA 节点分配内存 */

/* 验证 NUMA 本地率 */
numastat -p $(pgrep my_program)
# numa_miss 应接近 0
```

### 29.5 案例五：per-CPU 预取减少缓存缺失

```c
/* 问题：遍历所有 CPU 的 per-CPU 变量时 cacheline 缺失 */

/* 反例：顺序访问，每次都缺失 */
u64 sum = 0;
for_each_online_cpu(cpu) {
    sum += per_cpu(my_counter, cpu);
    /* 每次 per_cpu() 都可能触发 cacheline 加载 */
}

/* 正例：使用预取 */
u64 sum = 0;
for_each_online_cpu(cpu) {
    /* 预取下一个 CPU 的 cacheline */
    prefetch(per_cpu_ptr(&my_counter, cpumask_next(cpu, cpu_online_mask)));
    sum += per_cpu(my_counter, cpu);
}

/* 实际内核中的应用：update_sg_lb_stats() 使用了类似技术 */
/* kernel/sched/fair.c */
```

---

## 30. 综合数据流汇总

### 30.1 CPU Online/Offline 全景图

```
                     CPU Online/Offline 全景图

  用户空间                内核                        硬件

  echo 1 >          cpu_up()
  cpu/cpuX/online   _cpu_up()
                    |
                    +-- PREPARE 区段（控制CPU执行）
                    |     各子系统分配 per-CPU 资源
                    |
                    +-- arch_cpu_up()  ------------>  唤醒 CPU 核心
                    |                  <-----------  目标 CPU 开始执行
                    |
                    +-- STARTING 区段（目标CPU执行，IRQ关闭）
                    |     调度器加入 (CPUHP_AP_SCHED_STARTING)
                    |     中断控制器初始化
                    |     本地定时器启动
                    |
                    +-- ONLINE 区段（目标CPU hotplug线程执行）
                    |     工作队列、RCU、perf、watchdog...
                    |     CPUHP_AP_ONLINE_DYN（驱动自注册回调）
                    |
                    +-- rebuild_sched_domains()
                    |     重建调度域树（RCU 切换）
                    |
                    +-- NUMA balancing 周期扫描开始
                          |
                          v
                        fault -> task_numa_placement()
                               -> numa_migrate_preferred()
                               -> task_numa_migrate()
```

### 30.2 Per-CPU 变量访问全流程

```
per-CPU 变量访问的完整数据流（以 this_cpu_inc(counter) 为例）：

编译时：
  DEFINE_PER_CPU(int, counter)
      |
      链接器放入 .data..percpu 节
      获得一个"模板"地址：&counter = 0xffff8000_12345000

运行时（以 x86_64 为例）：
  this_cpu_inc(counter)
      |
      展开为 raw_cpu_inc(counter)
      |
      展开为 raw_cpu_add_4(counter, 1)
      |
      生成汇编：
        addl $1, %gs:counter@GOTPCREL(%rip)
      |
      CPU 执行时：
        1. 读取 GS_BASE（当前 CPU 的 per-CPU 区域基地址）
        2. 计算目标地址 = GS_BASE + (symbol_offset)
        3. 在本地 L1 cache 中执行 add
        4. 无需总线锁，无 cacheline 争用

地址映射：
  symbol_offset = &counter - __per_cpu_start
  物理地址 = pcpu_base_addr + pcpu_unit_offsets[cpu] + symbol_offset
```

### 30.3 CPU 热插拔与 Per-CPU 内存的全生命周期

```
per-CPU 内存的全生命周期：

系统启动
  |
  +-> setup_per_cpu_areas()
  |     为 cpu_possible_mask 中的每个 CPU 分配静态 per-CPU 区域
  |     包括将来可能热插的 CPU
  |
  +-> 内核初始化各子系统（各 CPUHP_* 回调）
  |
  [运行时]
  |
  CPU 热插（cpu_up）
  |
  +-- PREPARE 区段：子系统初始化该 CPU 的 per-CPU 资源
  |     如：创建 workqueue、初始化 RCU 结构等
  +-- STARTING 区段：CPU 开始使用其 per-CPU 变量
  +-- ONLINE 区段：CPU 完全加入，per-CPU 资源全部就绪
  |
  [正常运行]
  |     各子系统通过 this_cpu_*/per_cpu() 访问 per-CPU 数据
  |
  CPU 热拔（cpu_down）
  |
  +-- ONLINE 区段逆序：子系统清理动态分配的资源
  +-- STARTING 区段逆序：CPU 停止使用 per-CPU 变量
  +-- PREPARE 区段逆序：归并计数器，释放相关内存
  |
  +-- takedown_cpu()
  |     rcutree_migrate_callbacks(): 迁移 RCU 回调
  |     slub_cpu_dead(): 清空 SLUB per-CPU freelist
  |     dev_cpu_dead(): 迁移网络队列中的 skb
  |
  [静态 per-CPU 区域保留，等待 CPU 再次上线]

系统关机
  +-> 所有 per-CPU 资源随内核镜像释放
```

### 30.4 关键性能指标总结

```
per-CPU 机制的性能收益量化：

操作                    per-CPU 方案          全局原子操作
-------------------------------------------------------------------
读取计数器（本地）       ~1 ns（单条指令）      ~5-20 ns（原子读）
写入计数器（本地）       ~1 ns（单条指令）      ~50-200 ns（cacheline bounce）
获取 NUMA 节点 ID       ~1 ns（寄存器读）      ~5 ns（内存读）
获取 runqueue           ~2 ns（per-CPU 访问）  N/A（无全局 runqueue）
网络包处理              ~零竞争               ~高锁争用

cacheline 争用影响（以 64 核 NUMA 系统为例）：
  全局原子写：L3 miss -> 远端 NUMA 内存 -> ~100-300 ns
  per-CPU 写：L1 命中 -> ~0.5-1 ns
  性能差距：100x - 600x
```

---

## 附录 A：核心源码文件速查表

| 文件路径 | 关键函数/变量 | 说明 |
|----------|--------------|------|
| `kernel/cpu.c:66` | `cpuhp_cpu_state` | 每 CPU 热插拔状态结构 |
| `kernel/cpu.c:125` | `cpuhp_step` | 热插拔步骤描述符 |
| `kernel/cpu.c:458` | `cpu_add_remove_lock` | CPU 映射更新锁 |
| `kernel/cpu.c:484` | `cpu_hotplug_lock` | per-CPU 读写信号量 |
| `kernel/cpu.c:863` | `bringup_cpu()` | 实际唤醒 AP 硬件 |
| `kernel/cpu.c:1275` | `take_cpu_down()` | stop_machine 中执行下线 |
| `kernel/cpu.c:1302` | `takedown_cpu()` | CPU 下线主控函数 |
| `kernel/cpu.c:1616` | `_cpu_up()` | CPU 上线核心逻辑 |
| `kernel/cpu.c:1681` | `cpu_up()` | CPU 上线入口 |
| `kernel/cpu.c:2468` | `__cpuhp_setup_state_cpuslocked()` | 回调注册实现 |
| `include/linux/cpuhotplug.h:58` | `enum cpuhp_state` | 状态枚举 |
| `include/linux/cpuhotplug.h:271` | `cpuhp_setup_state()` | 回调注册接口 |
| `mm/percpu.c:133` | `pcpu_unit_size` | per-CPU unit 大小 |
| `mm/percpu.c:147` | `pcpu_base_addr` | per-CPU 区域基地址 |
| `mm/percpu.c:162` | `pcpu_first_chunk` | 第一个 chunk |
| `mm/percpu.c:1431` | `pcpu_alloc_chunk()` | 分配 chunk 元数据 |
| `mm/percpu.c:1736` | `pcpu_alloc_noprof()` | 动态 per-CPU 分配 |
| `mm/percpu.c:2196` | `pcpu_balance_workfn()` | 内存平衡工作函数 |
| `mm/percpu.c:2232` | `free_percpu()` | per-CPU 变量释放 |
| `mm/percpu-internal.h:20` | `pcpu_block_md` | 位图元数据块 |
| `mm/percpu-internal.h:48` | `pcpu_chunk` | chunk 结构体 |
| `include/linux/percpu.h:76` | `pcpu_unit_offsets` | 单元偏移数组 |
| `include/linux/percpu-defs.h:279` | `get_cpu_var/put_cpu_var` | 带抢占保护的访问 |
| `include/linux/percpu-defs.h:403` | `raw_cpu_*/this_cpu_*/__this_cpu_*` | 操作宏层次 |
| `kernel/sched/core.c:126` | `runqueues` | 调度器 per-CPU runqueue |
| `kernel/sched/core.c:3447` | `select_fallback_rq()` | 任务迁移目标选择 |
| `kernel/sched/core.c:8516` | `sched_cpu_dying()` | 调度器 CPU 下线回调 |
| `kernel/irq/cpuhotplug.c:171` | `irq_migrate_all_off_this_cpu()` | 中断迁移 |
| `kernel/rcu/tree.c:4447` | `rcutree_migrate_callbacks()` | RCU 回调迁移 |
| `net/core/dev.c:462` | `softnet_data` | 网络 per-CPU 结构 |
| `include/linux/netdevice.h:3515` | `struct softnet_data` | 软网络数据结构 |
| `include/linux/memory.h:67` | `enum memory_block_state` | 内存块状态枚举 |
| `include/linux/cpumask.h:84` | CPU 掩码语义 | 四种 CPU 掩码定义 |

---

## 附录 B：常用调试命令速查

```bash
# === CPU 热插拔 ===
# 下线/上线 CPU（需 root）
echo 0 > /sys/devices/system/cpu/cpuN/online
echo 1 > /sys/devices/system/cpu/cpuN/online

# 查看热插拔状态
cat /sys/devices/system/cpu/cpuN/hotplug/state
cat /sys/devices/system/cpu/cpuN/hotplug/target

# 故障注入（使特定状态失败）
echo STATE_NUM > /sys/devices/system/cpu/cpuN/hotplug/fail

# === per-CPU 变量 ===
# per-CPU 内存使用
grep Percpu /proc/meminfo

# per-CPU 分配统计（需 CONFIG_PERCPU_STATS）
cat /proc/percpu_alloc_stats

# === CPU 拓扑 ===
# 完整拓扑信息
cat /sys/devices/system/cpu/cpu0/topology/core_id
cat /sys/devices/system/cpu/cpu0/topology/physical_package_id
cat /sys/devices/system/cpu/cpu0/topology/thread_siblings_list

# === NUMA ===
# NUMA 拓扑
numactl --hardware
cat /sys/devices/system/node/node*/cpulist

# 进程 NUMA 统计
cat /proc/PID/numa_maps | head -20

# NUMA 均衡调优
cat /proc/sys/kernel/numa_balancing
echo 1 > /proc/sys/kernel/numa_balancing

# === 调度域 ===
# 查看调度域树（需 CONFIG_SCHED_DEBUG）
cat /proc/sys/kernel/sched_domain/cpuN/domainK/name
cat /proc/sys/kernel/sched_domain/cpuN/domainK/flags

# === 追踪 ===
# 热插拔事件追踪
echo 1 > /sys/kernel/debug/tracing/events/cpuhp/enable
cat /sys/kernel/debug/tracing/trace

# CPU 调度统计
cat /proc/schedstat
```

---

*由 Claude Code 分析生成*

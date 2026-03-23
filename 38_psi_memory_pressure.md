# Linux PSI（Pressure Stall Information）深度解析

> 基于 Linux Kernel 源码深度分析
> 核心文件：`kernel/sched/psi.c` | `include/linux/psi_types.h` | `mm/vmscan.c` | `mm/memcontrol.c`

---

## 目录

1. [PSI 设计背景](#1-psi-设计背景)
2. [PSI 数据结构](#2-psi-数据结构)
3. [PSI 状态追踪机制](#3-psi-状态追踪机制)
4. [PSI 触发器（Trigger）](#4-psi-触发器trigger)
5. [/proc/pressure/ 接口](#5-procpressure-接口)
6. [内存压力来源分析](#6-内存压力来源分析)
7. [CPU 压力](#7-cpu-压力)
8. [I/O 压力](#8-io-压力)
9. [与 OOM 的协作](#9-与-oom-的协作)
10. [cgroup 资源管理集成](#10-cgroup-资源管理集成)
11. [性能开销与生产建议](#11-性能开销与生产建议)
12. [关键文件索引](#12-关键文件索引)

---

## 1. PSI 设计背景

### 1.1 资源压力的传统度量与 load average 的缺陷

在 PSI 出现之前，Linux 系统管理员和内核子系统依赖一套历史悠久但存在根本性缺陷的指标体系来感知资源压力：

**load average（负载均值）** 是最常见的参考指标，其定义是运行队列中可运行与不可中断等待任务数的指数平滑平均值。`/proc/loadavg` 每 5 秒采样一次，分别输出 1 分钟、5 分钟、15 分钟均值。

load average 存在如下根本性问题：

1. **无法区分资源类型**：一个 load=8 的系统，可能是 8 个 CPU 密集任务在跑，也可能是 8 个进程全部在等磁盘 IO。两种情况的系统行为和应对策略截然不同，但 load average 完全无法区分。

2. **多核下严重失真**：load average 直接对任务计数，没有归一化到 CPU 数量。一台 128 核机器的 load=10 和一台单核机器的 load=10，含义完全不同。用户不得不手动除以 CPU 数，但即便如此，在异构负载场景下仍然误导性极强。

3. **不反映实际延迟**：consider 一个场景：256 个 CPU，257 个计算密集任务。load average 显示 257，看起来非常繁忙。但实际上在任意时刻，只有 1 个进程在等 CPU，其他 256 个都在正常执行。真实的 CPU 竞争压力仅为 1/256 ≈ 0.4%，而 load average 给出的 257/256 ≈ 100% 的误导性信号会让运维人员误以为系统已达极限。

4. **D-state 任务污染**：不可中断睡眠（D state，通常是等待 IO）的任务也被计入 load average，导致 IO 等待与 CPU 饱和混在一起，无法分离。

5. **无时间分辨率**：load average 的采样间隔为 5 秒，更新周期为 HZ（通常 100Hz 或 250Hz），无法捕捉毫秒级的短暂压力突增。

其他传统指标同样不完善：

- `/proc/meminfo`：只有内存使用量快照，不反映进程因等待内存页面而阻塞的时间。free 内存有 100MB 时系统也可能有严重的内存压力（大量 swap 活动）。
- `vmstat si/so`：swap in/out 速率反映了换页行为，但不直接对应进程的等待时间。某些情况下 swap 活跃但进程感受不到压力（预取换页），另一些情况下没有 swap 但 direct reclaim 造成极大延迟。
- `iostat %util`：磁盘利用率 100% 时系统仍可能响应良好（SSD 并行度高），而 50% 时某些进程可能已经因 IO 排队严重超时。

这种"度量资源使用量而非资源压力"的方法论缺陷，正是 PSI 试图解决的核心问题。

```
传统指标 vs PSI 的对比：

指标类型        | 传统指标                     | PSI
----------------|------------------------------|-----------------------------
测量维度        | 资源使用量 (utilization)     | 任务等待时间 (stall time)
多核归一化      | 否（load average）           | 是（按 nonidle CPU 加权）
时间分辨率      | 5s（loadavg）                | 2s 均值，实时（polling）
区分资源类型    | 有限                         | CPU / Memory / IO / IRQ 分离
区分严重程度    | 否                           | SOME（部分停顿）/ FULL（全停顿）
cgroup 粒度    | 否                           | 每 cgroup 独立统计
```

### 1.2 Facebook 引入 PSI 的动机

PSI 由 **Johannes Weiner**（Meta/Facebook）设计，**Suren Baghdasaryan**（Google）贡献了 polling 支持，于 **Linux 4.20（2018 年底）** 合入主线。

源码文件头部清晰记录了这段历史（`kernel/sched/psi.c:1-10`）：

```c
// SPDX-License-Identifier: GPL-2.0
/*
 * Pressure stall information for CPU, memory and IO
 *
 * Copyright (c) 2018 Facebook, Inc.
 * Author: Johannes Weiner <hannes@cmpxchg.org>
 *
 * Polling support by Suren Baghdasaryan <surenb@google.com>
 * Copyright (c) 2018 Google, Inc.
```

Facebook（现 Meta）在其全球数据中心运营着数以万计的服务器，面临如下工程挑战：

**挑战一：资源过载的早期预警**
Facebook 的在线服务（Memcache、Thrift RPC 服务等）对尾延迟（P99/P999）极为敏感。传统监控无法在 SLO 违约之前发出预警——当 loadavg 飙升时，服务质量早已下降数秒。Facebook 需要一个能在延迟刚开始抬头时就发出信号的指标。

**挑战二：资源超售（over-subscription）的精细化管理**
Facebook 在同一台机器上运行多种混部工作负载（在线服务 + 离线批处理）。传统指标无法量化"这台机器还能再接受多少离线任务而不影响在线服务质量"。PSI 提供了一个连续、实时的压力信号，使超售决策从经验猜测变为数据驱动。

**挑战三：容器化资源感知**
随着 cgroup v2 的普及，Facebook 需要每个容器能感知自身的资源压力，而非只有系统级视图。PSI 从设计之初就支持 per-cgroup 统计，这是其架构上的重要决策。

Google 随后将 PSI 引入 Android 平台，作为 **LMKD（Low Memory Killer Daemon）** 的核心信号源，取代了原有的基于 `/proc/meminfo` 阈值的粗糙杀进程策略。

### 1.3 SOME vs FULL 语义的精确含义

PSI 定义了两种压力状态，其数学语义在源码注释中有精确描述（`kernel/sched/psi.c:28-58`）：

```
SOME = nr_delayed_tasks != 0
FULL = nr_delayed_tasks != 0 && nr_productive_tasks == 0
```

**SOME（部分停顿）**：系统中有至少一个任务因等待某类资源而阻塞，但同时还有其他任务在正常推进工作。这意味着该资源的竞争影响了部分工作负载的吞吐量，但 CPU 仍然在做有意义的工作。

**FULL（完全停顿）**：系统中所有非空闲任务都因等待某类资源而阻塞，CPU 处于完全空闲状态（对这些任务来说）。这是最严重的情况——不仅工作负载受影响，CPU 资源本身也在被浪费。

"productive"（有生产力）的定义因资源类型而异：

- **IO**：有正在运行（running）的任务 = 有生产力
- **Memory**：有正在运行且不是内存回收者（reclaimer）的任务 = 有生产力
- **CPU**：有正在占用 CPU（on-CPU）的任务 = 有生产力

Memory 特殊处理的原因来自源码注释（`include/linux/psi_types.h:19-26`）：

```c
/*
 * For IO and CPU stalls the presence of running/oncpu tasks
 * in the domain means a partial rather than a full stall.
 * For memory it's not so simple because of page reclaimers:
 * they are running/oncpu while representing a stall. To tell
 * whether a domain has productivity left or not, we need to
 * distinguish between regular running (i.e. productive)
 * threads and memstall ones.
 */
```

内存回收线程（kswapd、direct reclaim 线程）处于 running 状态，但它们代表的是内存压力，而非有效的业务推进。因此 PSI 引入了 `NR_MEMSTALL_RUNNING` 专门追踪"正在运行但属于 memstall"的任务数，从而正确判断内存 FULL 状态：

```c
// include/linux/psi_types.h:27-28
NR_MEMSTALL_RUNNING,
NR_PSI_TASK_COUNTS = 4,
```

内存 FULL 的判断条件（`kernel/sched/psi.c:255-256`）：
```c
if (tasks[NR_RUNNING] == tasks[NR_MEMSTALL_RUNNING])
    state_mask |= BIT(PSI_MEM_FULL);
```
即：所有 running 任务都是 memstall 任务时，才算 MEM_FULL。

**多 CPU 下的归一化**

在多处理器系统上，PSI 不是简单聚合各 CPU 的状态，而是按各 CPU 的 nonidle 时间加权（`kernel/sched/psi.c:120-137`）：

```
tNONIDLE = sum(tNONIDLE[i])
   tSOME = sum(tSOME[i] * tNONIDLE[i]) / tNONIDLE
   tFULL = sum(tFULL[i] * tNONIDLE[i]) / tNONIDLE

   %SOME = tSOME / period
   %FULL = tFULL / period
```

这个加权机制确保了完全空闲的 CPU 不会稀释压力读数，真实反映了有工作负载的 CPU 上的资源竞争情况。

```
ASCII 图：多 CPU PSI 归一化示意

CPU 0: [=====SOME=====][====FULL====][=IDLE=]  tNONIDLE[0] = 90%
CPU 1: [===RUNNING===][=IOWAIT=][=====IDLE=====]  tNONIDLE[1] = 50%
CPU 2: [===========IDLE===========]  tNONIDLE[2] = 0%

加权后:
tSOME = (tSOME[0]*90 + tSOME[1]*50 + 0) / (90+50+0)
     = 真实反映了有活跃工作负载的 CPU 上的 SOME 比例

若不加权而直接平均: IDLE CPU 会无谓地拉低压力读数
```

---

## 2. PSI 数据结构

### 2.1 枚举类型概览

PSI 的类型系统定义在 `include/linux/psi_types.h` 中，是理解整个框架的起点。

**任务计数类型（`psi_task_count`，第 14-29 行）**：

```c
enum psi_task_count {
    NR_IOWAIT,            // 等待 IO 完成的任务数
    NR_MEMSTALL,          // 因内存不足而停顿的任务数
    NR_RUNNING,           // 在运行队列中的任务数（含 on-CPU）
    NR_MEMSTALL_RUNNING,  // 运行中但属于 memstall 的任务数（回收线程）
    NR_PSI_TASK_COUNTS = 4,
};
```

**任务状态位掩码（第 32-38 行）**：

```c
#define TSK_IOWAIT           (1 << NR_IOWAIT)
#define TSK_MEMSTALL         (1 << NR_MEMSTALL)
#define TSK_RUNNING          (1 << NR_RUNNING)
#define TSK_MEMSTALL_RUNNING (1 << NR_MEMSTALL_RUNNING)
#define TSK_ONCPU            (1 << NR_PSI_TASK_COUNTS)  // 只有一个任务可以 on-CPU
```

`TSK_ONCPU` 不对应任务计数（因为同一时刻 per-CPU 只有一个 on-CPU 任务），它直接编码在 state_mask 中。

**资源类型（`psi_res`，第 41-49 行）**：

```c
enum psi_res {
    PSI_IO,
    PSI_MEM,
    PSI_CPU,
#ifdef CONFIG_IRQ_TIME_ACCOUNTING
    PSI_IRQ,
#endif
    NR_PSI_RESOURCES,
};
```

**压力状态枚举（`psi_states`，第 57-70 行）**：

```c
enum psi_states {
    PSI_IO_SOME,
    PSI_IO_FULL,
    PSI_MEM_SOME,
    PSI_MEM_FULL,
    PSI_CPU_SOME,
    PSI_CPU_FULL,
#ifdef CONFIG_IRQ_TIME_ACCOUNTING
    PSI_IRQ_FULL,  // IRQ 只有 FULL，没有 SOME
#endif
    PSI_NONIDLE,   // 仅用于 per-CPU，为全局平均计算提供权重
    NR_PSI_STATES,
};
```

注意 `PSI_CPU_FULL` 在系统级别不存在（系统级别总有任务可以运行），但在 cgroup 级别存在（cgroup 内所有任务都被调度出去等 CPU）。`PSI_IRQ_FULL` 没有 SOME 版本，因为中断处理时所有进程都停止，要么 IRQ 完全占用 CPU（FULL），要么没有影响。

**聚合器类型（`psi_aggregators`，第 78-82 行）**：

```c
enum psi_aggregators {
    PSI_AVGS = 0,  // 均值聚合（2s 周期，delayed_work）
    PSI_POLL,      // 实时 polling（RT 线程，高权限用户）
    NR_PSI_AGGREGATORS,
};
```

### 2.2 per-CPU 状态结构 `psi_group_cpu`

`psi_group_cpu`（`include/linux/psi_types.h:84-105`）是 PSI 的热路径数据结构，专门考虑了 cache line 对齐：

```c
struct psi_group_cpu {
    /* 第 1 个 cache line：由调度器更新 */

    /* 属于该 group 的各状态任务数 */
    unsigned int tasks[NR_PSI_TASK_COUNTS]
            ____cacheline_aligned_in_smp;

    /* 由 tasks[] 派生的聚合压力状态 */
    u32 state_mask;

    /* 各状态的时间采样桶（纳秒） */
    u32 times[NR_PSI_STATES];

    /* 上次任务状态变化时的时间戳（rq_clock） */
    u64 state_start;

    /* 第 2 个 cache line：由聚合器更新 */

    /* 用于增量检测的历史快照 */
    u32 times_prev[NR_PSI_AGGREGATORS][NR_PSI_STATES]
            ____cacheline_aligned_in_smp;
};
```

**cache line 分割设计**：

调度器（热路径）只更新第一个 cache line（`tasks[]`、`state_mask`、`times[]`、`state_start`）。聚合器（冷路径，每 2 秒运行一次）只更新第二个 cache line（`times_prev[]`）。这种分割避免了两个不同频率的访问者之间的 false sharing，是高性能内核数据结构设计的典型范式。

```
ASCII 图：psi_group_cpu 内存布局

Cache Line 0 (64B，调度器写):
+--tasks[0]--+--tasks[1]--+--tasks[2]--+--tasks[3]--+
| NR_IOWAIT  | NR_MEMSTALL| NR_RUNNING |NR_MEMSTALL |
|  (4B)      |  (4B)      |  (4B)      | _RUNNING   |
+------------+------------+------------+  (4B)      +
+--state_mask(4B)--+--times[0..7](32B)--+--state_start(8B)--+

Cache Line 1 (64B，聚合器写):
+--times_prev[PSI_AVGS][0..NR_PSI_STATES-1]--+
+--times_prev[PSI_POLL][0..NR_PSI_STATES-1]--+
```

### 2.3 全局 group 结构 `psi_group`

`psi_group`（`include/linux/psi_types.h:160-206`）是系统级和 per-cgroup 的顶层统计容器：

```c
struct psi_group {
    struct psi_group *parent;  // cgroup 层级中的父 group
    bool enabled;              // 是否启用（cgroup 可单独禁用）

    /* 保护聚合器使用的数据 */
    struct mutex avgs_lock;

    /* per-CPU 任务状态与时间追踪 */
    struct psi_group_cpu __percpu *pcpu;

    /* 运行中的压力均值 */
    u64 avg_total[NR_PSI_STATES - 1];
    u64 avg_last_update;
    u64 avg_next_update;

    /* 聚合器工作控制 */
    struct delayed_work avgs_work;

    /* 非特权触发器（基于 N*PSI_FREQ 窗口） */
    struct list_head avg_triggers;
    u32 avg_nr_triggers[NR_PSI_STATES - 1];

    /* 累计停顿时间和采样压力均值 */
    u64 total[NR_PSI_AGGREGATORS][NR_PSI_STATES - 1];
    unsigned long avg[NR_PSI_STATES - 1][3];  // [state][avg10/avg60/avg300]

    /* RT polling 工作控制 */
    struct task_struct __rcu *rtpoll_task;
    struct timer_list rtpoll_timer;
    wait_queue_head_t rtpoll_wait;
    atomic_t rtpoll_wakeup;
    atomic_t rtpoll_scheduled;

    /* 保护 monitor 使用的数据 */
    struct mutex rtpoll_trigger_lock;

    /* 配置的 RT polling 触发器 */
    struct list_head rtpoll_triggers;
    u32 rtpoll_nr_triggers[NR_PSI_STATES - 1];
    u32 rtpoll_states;
    u64 rtpoll_min_period;

    /* RT polling monitor 激活时的初始停顿时间 */
    u64 rtpoll_total[NR_PSI_STATES - 1];
    u64 rtpoll_next_update;
    u64 rtpoll_until;
};
```

系统级 group 在 `kernel/sched/psi.c:174-177` 中定义：

```c
static DEFINE_PER_CPU(struct psi_group_cpu, system_group_pcpu);
struct psi_group psi_system = {
    .pcpu = &system_group_pcpu,
};
```

`avg[NR_PSI_STATES - 1][3]` 存储的三个均值分别对应 10s、60s、300s 窗口，使用与 load average 相同的指数衰减公式（`calc_load`）计算（`kernel/sched/psi.c:161-164`）：

```c
#define PSI_FREQ    (2*HZ+1)       /* 2 sec 采样间隔 */
#define EXP_10s     1677           /* 1/exp(2s/10s)  定点数 */
#define EXP_60s     1981           /* 1/exp(2s/60s)  定点数 */
#define EXP_300s    2034           /* 1/exp(2s/300s) 定点数 */
```

### 2.4 触发器窗口结构 `psi_window`

```c
// include/linux/psi_types.h:108-120
struct psi_window {
    u64 size;         // 窗口大小（纳秒）
    u64 start_time;   // 当前窗口起始时间（纳秒）
    u64 start_value;  // 窗口起始时的累计停顿值
    u64 prev_growth;  // 上一个窗口的增长量（用于插值）
};
```

PSI 触发器使用滑动窗口近似（而非精确滑动窗口）来降低内存占用。它通过插值上一窗口的历史增长数据来近似部分经过的窗口，因为 PSI 信号只增不减且在小窗口内近似线性增长，这种近似在实践中足够精确。

```
ASCII 图：滑动窗口近似

时间轴:
|---prev_window---|---current_window-..->|
^                 ^                      ^
prev_start    win->start_time          now

增长量估算:
growth = (current_growth) + prev_growth * (win.size - elapsed) / win.size
```

### 2.5 结构体关系图

```
ASCII 图：PSI 数据结构层次

psi_system (struct psi_group)
├── pcpu -> per_cpu(system_group_pcpu)
│   ├── tasks[4]        (各 CPU 任务计数)
│   ├── state_mask      (当前状态位图)
│   ├── times[9]        (各状态累计时间)
│   ├── state_start     (状态起始时间戳)
│   └── times_prev[2][9](AVGS/POLL 各自的上次快照)
├── total[2][8]          (AVGS/POLL 各自的全局累计)
├── avg[8][3]            (8 种状态 × avg10/60/300)
├── avgs_work            (delayed_work, PSI_FREQ 触发)
├── avg_triggers         (非特权触发器链表)
├── rtpoll_triggers      (特权 RT 触发器链表)
└── rtpoll_task          (psimon RT 内核线程)

cgroup_psi (struct psi_group, per-cgroup)
├── parent -> 父 cgroup 的 psi_group（或 psi_system）
└── ... (与 psi_system 相同布局)
```

---

## 3. PSI 状态追踪机制

### 3.1 状态变化的入口：`psi_task_change()`

任何导致任务 PSI 状态变化的事件都通过 `psi_task_change()` 记录（`kernel/sched/psi.c:909-924`）：

```c
void psi_task_change(struct task_struct *task, int clear, int set)
{
    int cpu = task_cpu(task);
    u64 now;

    if (!task->pid)
        return;

    psi_flags_change(task, clear, set);

    psi_write_begin(cpu);
    now = cpu_clock(cpu);
    for_each_group(group, task_psi_group(task))
        psi_group_change(group, cpu, clear, set, now, true);
    psi_write_end(cpu);
}
```

函数参数含义：
- `clear`：要清除的状态位（如 `TSK_MEMSTALL`）
- `set`：要设置的状态位（如 `TSK_IOWAIT`）

`for_each_group` 宏（`kernel/sched/psi.c:793-794`）从任务所属的 cgroup 开始，沿 parent 指针向上遍历到根，更新整个 cgroup 层级：

```c
#define for_each_group(iter, group) \
    for (typeof(group) iter = group; iter; iter = iter->parent)
```

这确保了 cgroup 层级中每一层都能准确反映该层级内所有任务的压力状态。

`psi_write_begin/end` 使用 per-CPU seqcount 保护写操作，使聚合器在读取时能检测到并重试（无锁读取路径）：

```c
// kernel/sched/psi.c:179-199
static DEFINE_PER_CPU(seqcount_t, psi_seq) = SEQCNT_ZERO(psi_seq);

static inline void psi_write_begin(int cpu) {
    write_seqcount_begin(per_cpu_ptr(&psi_seq, cpu));
}
static inline u32 psi_read_begin(int cpu) {
    return read_seqcount_begin(per_cpu_ptr(&psi_seq, cpu));
}
```

### 3.2 memstall 的标记：`psi_memstall_enter/leave`

当进程进入内存停顿状态（等待页面回收、refault、swap in 等），通过以下接口标记（`kernel/sched/psi.c:1056-1109`）：

```c
void psi_memstall_enter(unsigned long *flags)
{
    struct rq_flags rf;
    struct rq *rq;

    if (static_branch_likely(&psi_disabled))
        return;

    *flags = current->in_memstall;
    if (*flags)
        return;  // 嵌套调用，直接返回（不重复计入）

    rq = this_rq_lock_irq(&rf);
    current->in_memstall = 1;
    psi_task_change(current, 0, TSK_MEMSTALL | TSK_MEMSTALL_RUNNING);
    rq_unlock_irq(rq, &rf);
}

void psi_memstall_leave(unsigned long *flags)
{
    // ...省略 disabled 检查...
    if (*flags)
        return;  // 嵌套调用，不取消标记

    rq = this_rq_lock_irq(&rf);
    current->in_memstall = 0;
    psi_task_change(current, TSK_MEMSTALL | TSK_MEMSTALL_RUNNING, 0);
    rq_unlock_irq(rq, &rf);
}
```

`in_memstall` 字段使用嵌套计数语义：外层调用保存 `*flags = 0`，内层调用会看到 `*flags = 1` 而直接返回，避免同一任务被重复计入 memstall。

### 3.3 `record_times()`：时间戳更新的核心

`record_times()` 在每次状态变化时被调用，将当前状态持续的时间累加到对应的时间桶中（`kernel/sched/psi.c:764-791`）：

```c
static void record_times(struct psi_group_cpu *groupc, u64 now)
{
    u32 delta;

    delta = now - groupc->state_start;
    groupc->state_start = now;

    if (groupc->state_mask & (1 << PSI_IO_SOME)) {
        groupc->times[PSI_IO_SOME] += delta;
        if (groupc->state_mask & (1 << PSI_IO_FULL))
            groupc->times[PSI_IO_FULL] += delta;
    }

    if (groupc->state_mask & (1 << PSI_MEM_SOME)) {
        groupc->times[PSI_MEM_SOME] += delta;
        if (groupc->state_mask & (1 << PSI_MEM_FULL))
            groupc->times[PSI_MEM_FULL] += delta;
    }

    if (groupc->state_mask & (1 << PSI_CPU_SOME)) {
        groupc->times[PSI_CPU_SOME] += delta;
        if (groupc->state_mask & (1 << PSI_CPU_FULL))
            groupc->times[PSI_CPU_FULL] += delta;
    }

    if (groupc->state_mask & (1 << PSI_NONIDLE))
        groupc->times[PSI_NONIDLE] += delta;
}
```

关键设计点：`times[]` 使用 `u32`（32 位纳秒），约 4.3 秒满溢。但这不是问题，因为聚合器每 2 秒读取一次 delta，`times_prev` 存储上次读取值，增量计算对溢出是安全的（模运算）。

时间戳使用 `cpu_clock(cpu)`（基于 `sched_clock()`），这是 per-CPU 的高精度单调时钟，不跨 CPU 同步，避免了跨核时钟同步的开销。

### 3.4 `psi_group_change()`：状态机驱动

`psi_group_change()`（`kernel/sched/psi.c:796-883`）是 per-CPU 状态机的核心：

```c
static void psi_group_change(struct psi_group *group, int cpu,
                 unsigned int clear, unsigned int set,
                 u64 now, bool wake_clock)
{
    struct psi_group_cpu *groupc;
    unsigned int t, m;
    u32 state_mask;

    lockdep_assert_rq_held(cpu_rq(cpu));
    groupc = per_cpu_ptr(group->pcpu, cpu);

    // 1. 处理 TSK_ONCPU（特殊，不对应任务计数）
    if (unlikely(clear & TSK_ONCPU)) {
        state_mask = 0;
        clear &= ~TSK_ONCPU;
    } else if (unlikely(set & TSK_ONCPU)) {
        state_mask = PSI_ONCPU;
        set &= ~TSK_ONCPU;
    } else {
        state_mask = groupc->state_mask & PSI_ONCPU;
    }

    // 2. 更新任务计数（先减后加，防止下溢）
    for (t = 0, m = clear; m; m &= ~(1 << t), t++)
        if ((m & (1 << t)) && groupc->tasks[t])
            groupc->tasks[t]--;

    for (t = 0; set; set &= ~(1 << t), t++)
        if (set & (1 << t))
            groupc->tasks[t]++;

    // 3. 派生新的 state_mask
    state_mask = test_states(groupc->tasks, state_mask);

    // 4. MEM_FULL 特殊处理（当前任务是回收线程时）
    if (unlikely((state_mask & PSI_ONCPU) && cpu_curr(cpu)->in_memstall))
        state_mask |= (1 << PSI_MEM_FULL);

    // 5. 记录本次状态持续时间
    record_times(groupc, now);
    groupc->state_mask = state_mask;

    // 6. 触发 RT polling（如果有相关触发器）
    if (state_mask & group->rtpoll_states)
        psi_schedule_rtpoll_work(group, 1, false);

    // 7. 唤醒均值计算 worker
    if (wake_clock && !delayed_work_pending(&group->avgs_work))
        schedule_delayed_work(&group->avgs_work, PSI_FREQ);
}
```

`test_states()` 函数（`kernel/sched/psi.c:243-269`）从 tasks[] 计数推导 state_mask：

```c
static u32 test_states(unsigned int *tasks, u32 state_mask)
{
    const bool oncpu = state_mask & PSI_ONCPU;

    if (tasks[NR_IOWAIT]) {
        state_mask |= BIT(PSI_IO_SOME);
        if (!tasks[NR_RUNNING])
            state_mask |= BIT(PSI_IO_FULL);
    }

    if (tasks[NR_MEMSTALL]) {
        state_mask |= BIT(PSI_MEM_SOME);
        if (tasks[NR_RUNNING] == tasks[NR_MEMSTALL_RUNNING])
            state_mask |= BIT(PSI_MEM_FULL);
    }

    if (tasks[NR_RUNNING] > oncpu)
        state_mask |= BIT(PSI_CPU_SOME);

    if (tasks[NR_RUNNING] && !oncpu)
        state_mask |= BIT(PSI_CPU_FULL);

    if (tasks[NR_IOWAIT] || tasks[NR_MEMSTALL] || tasks[NR_RUNNING])
        state_mask |= BIT(PSI_NONIDLE);

    return state_mask;
}
```

### 3.5 调度切换时的 PSI 更新

`psi_task_switch()` 在每次上下文切换时被调用（`kernel/sched/psi.c:926-1003`），负责更新 `TSK_ONCPU` 状态以及睡眠时的 `TSK_IOWAIT` 转换：

```c
void psi_task_switch(struct task_struct *prev, struct task_struct *next,
             bool sleep)
{
    // ...
    if (next->pid) {
        psi_flags_change(next, 0, TSK_ONCPU);
        // 沿 cgroup 层级向上，直到与 prev 共享的祖先 cgroup
        for_each_group(group, task_psi_group(next)) {
            // 如果该 group 已经有 ONCPU 标记（来自 prev），停止
            if (groupc->state_mask & PSI_ONCPU) {
                common = group;
                break;
            }
            psi_group_change(group, cpu, 0, TSK_ONCPU, now, true);
        }
    }

    if (prev->pid) {
        int clear = TSK_ONCPU, set = 0;

        if (sleep) {
            clear |= TSK_RUNNING;
            if (prev->in_memstall)
                clear |= TSK_MEMSTALL_RUNNING;
            if (prev->in_iowait)
                set |= TSK_IOWAIT;  // 睡眠等待 IO 时标记 IOWAIT
        }
        // ...更新 prev 所在的 cgroup 层级...
    }
}
```

```
ASCII 图：上下文切换时的 PSI 更新流程

schedule()
    ↓
pick_next_task()
    ↓
context_switch(prev, next)
    ↓
psi_task_switch(prev, next, sleep=true/false)
    ├── next 设置 TSK_ONCPU（沿 cgroup 层级向上到公共祖先）
    └── prev 清除 TSK_ONCPU + TSK_RUNNING
              若 sleep && in_iowait: 设置 TSK_IOWAIT
              若 sleep && in_memstall: 清除 TSK_MEMSTALL_RUNNING
```

### 3.6 cgroup PSI 独立统计

每个 cgroup 都有独立的 `psi_group`，在 `psi_cgroup_alloc()` 中创建（`kernel/sched/psi.c:1112-1130`）：

```c
int psi_cgroup_alloc(struct cgroup *cgroup)
{
    if (!static_branch_likely(&psi_cgroups_enabled))
        return 0;

    cgroup->psi = kzalloc_obj(struct psi_group);
    if (!cgroup->psi)
        return -ENOMEM;

    cgroup->psi->pcpu = alloc_percpu(struct psi_group_cpu);
    // ...
}
```

`task_psi_group()` 在热路径中快速获取任务所属 cgroup 的 psi_group（`kernel/sched/psi.c:885-892`）：

```c
static inline struct psi_group *task_psi_group(struct task_struct *task)
{
#ifdef CONFIG_CGROUPS
    if (static_branch_likely(&psi_cgroups_enabled))
        return cgroup_psi(task_dfl_cgroup(task));
#endif
    return &psi_system;
}
```

使用 `static_branch`（jump label）技术——当 PSI cgroup 未启用时，该分支编译为无条件跳转到 `return &psi_system`，零开销。

---

## 4. PSI 触发器（Trigger）

### 4.1 触发器结构 `psi_trigger`

触发器允许用户态程序在压力超过阈值时被通知（事件驱动，无需轮询）。结构定义在 `include/linux/psi_types.h:122-158`：

```c
struct psi_trigger {
    enum psi_states state;          // 监控的压力状态
    u64 threshold;                  // 阈值（纳秒）
    struct list_head node;          // 在 triggers 链表中的节点
    struct psi_group *group;        // 反向指针（析构时用）
    wait_queue_head_t event_wait;   // polling 等待队列（/proc 文件）
    struct kernfs_open_file *of;    // cgroup 触发器的 kernfs 文件
    int event;                      // 待通知事件标志
    struct psi_window win;          // 追踪窗口
    u64 last_event_time;            // 上次发送事件时间（限速用）
    bool pending_event;             // 上个限速窗口内有未发送事件
    enum psi_aggregators aggregator; // PSI_AVGS（非特权）或 PSI_POLL（RT）
};
```

**两种触发器类型**：

1. **`PSI_AVGS`（非特权触发器）**：无需 `CAP_SYS_RESOURCE` 权限。窗口大小必须是 2s 的倍数（与 `PSI_FREQ` 对齐），依赖 `avgs_work` delayed_work 进行周期性检查。延迟最高约 2s，但不需要 RT 线程，开销极小。

2. **`PSI_POLL`（RT 触发器）**：需要 `CAP_SYS_RESOURCE` 权限。在内核中创建一个 `psimon` RT 内核线程（`kernel/sched/psi.c:1368`），可配置任意窗口大小（最小粒度 `window / UPDATES_PER_WINDOW`，即窗口被分成 10 等份）。响应延迟取决于窗口大小，最快可达数百毫秒级。

特权检查逻辑（`kernel/sched/psi.c:1312`）：
```c
privileged = cap_raised(file->f_cred->cap_effective, CAP_SYS_RESOURCE);
// ...
t->aggregator = privileged ? PSI_POLL : PSI_AVGS;
```

### 4.2 触发器创建：`psi_trigger_create()`

通过向 `/proc/pressure/memory`（或 cgroup 的 `memory.pressure`）写入配置字符串创建触发器（`kernel/sched/psi.c:1295-1395`）：

格式：`<some|full> <threshold_us> <window_us>`

例如：`echo "some 500000 2000000" > /proc/pressure/memory`
含义：在 2 秒窗口内，如果 MEM_SOME 压力时间超过 500ms（25%），触发事件。

窗口限制（`kernel/sched/psi.c:1329-1337`）：
- 最大窗口：`WINDOW_MAX_US = 10,000,000`（10 秒）
- 非特权用户：窗口必须是 2s 的整数倍（`window_us % 2000000 == 0`）
- 阈值不能超过窗口大小

创建后，特权触发器会启动 `psimon` kthread：

```c
// kernel/sched/psi.c:1366-1376
if (!rcu_access_pointer(group->rtpoll_task)) {
    struct task_struct *task;
    task = kthread_create(psi_rtpoll_worker, group, "psimon");
    if (IS_ERR(task)) { ... }
    atomic_set(&group->rtpoll_wakeup, 0);
    wake_up_process(task);
    rcu_assign_pointer(group->rtpoll_task, task);
}
```

### 4.3 poll() / epoll 接口

触发器创建后，用户程序可以对文件描述符调用 `poll()`/`epoll_wait()` 等待事件（`kernel/sched/psi.c:1482-1504`）：

```c
__poll_t psi_trigger_poll(void **trigger_ptr,
                struct file *file, poll_table *wait)
{
    __poll_t ret = DEFAULT_POLLMASK;
    struct psi_trigger *t;

    if (static_branch_likely(&psi_disabled))
        return DEFAULT_POLLMASK | EPOLLERR | EPOLLPRI;

    t = smp_load_acquire(trigger_ptr);
    if (!t)
        return DEFAULT_POLLMASK | EPOLLERR | EPOLLPRI;

    poll_wait(file, &t->event_wait, wait);

    if (cmpxchg(&t->event, 1, 0) == 1)
        ret |= EPOLLPRI;  // 有事件待处理时返回 EPOLLPRI

    return ret;
}
```

**事件限速机制**：每个窗口大小内最多触发一次事件（`kernel/sched/psi.c:509`）：

```c
if (now < t->last_event_time + t->win.size)
    continue;  // 在同一窗口内，不重复触发
```

`pending_event` 标志用于记录在限速窗口内发生但被推迟的事件，确保不会丢失阈值突破事件。

### 4.4 阈值与窗口配置实例

**Android LMKD 配置**（典型值）：

```bash
# 内存 SOME 压力：2s 窗口内超过 70ms
echo "some 70000 2000000" > /dev/memcg/memory.pressure

# 内存 FULL 压力：2s 窗口内超过 700ms
echo "full 700000 2000000" > /dev/memcg/memory.pressure
```

**systemd-oomd 配置**（`/etc/systemd/oomd.conf`）：

```ini
[OOM]
DefaultMemoryPressureLimit=50%      # 触发内存压力回收的阈值
DefaultMemoryPressureDurationSec=30s # 持续时间
```

systemd-oomd 使用 `/proc/pressure/memory` 的 `avg10` 值判断，无需 RT 权限。

### 4.5 触发器事件派发流程

```
ASCII 图：触发器事件派发完整流程

任务状态变化 (psi_group_change)
    ↓
rtpoll_states 有匹配? ──是──> psi_schedule_rtpoll_work()
    ↓否                              ↓
等待 avgs_work 周期 (2s)     mod_timer(&rtpoll_timer)
    ↓                                ↓
psi_avgs_work()              poll_timer_fn()
    ↓                                ↓
collect_percpu_times()       wake_up(&rtpoll_wait)
    ↓                                ↓
update_triggers()            psi_rtpoll_work()
    ↓                                ↓
window_update() > threshold? ──是──> t->event = 1
    ↓                                ↓
wake_up_interruptible()     kernfs_notify() (cgroup)
    ↓
用户态 epoll_wait() 返回 EPOLLPRI
```

---

## 5. /proc/pressure/ 接口

### 5.1 接口文件概览

PSI 通过 procfs 暴露给用户态。Linux 4.20 引入了三个基础文件，后续版本增加了 IRQ 支持：

```
/proc/pressure/
├── cpu        # CPU 压力（SOME + FULL，但系统级 FULL 始终为 0）
├── memory     # 内存压力（SOME + FULL）
├── io         # I/O 压力（SOME + FULL）
└── irq        # IRQ 压力（仅 FULL，需 CONFIG_IRQ_TIME_ACCOUNTING）
```

这些文件在 `kernel/sched/psi.c:1613-1638` 中注册：

```c
static const struct proc_ops psi_io_proc_ops = {
    .proc_open  = psi_io_open,
    .proc_read  = seq_read,
    .proc_lseek = seq_lseek,
    .proc_write = psi_io_write,   // 写入创建触发器
    .proc_poll  = psi_fop_poll,   // poll 等待触发器事件
    .proc_release = psi_fop_release,
};
```

### 5.2 输出格式解析

`psi_show()` 函数（`kernel/sched/psi.c:1245-1293`）负责格式化输出：

```
some avg10=X.XX avg60=X.XX avg300=X.XX total=NNNNNN
full avg10=X.XX avg60=X.XX avg300=X.XX total=NNNNNN
```

字段含义：

| 字段 | 含义 | 单位 |
|------|------|------|
| `some` / `full` | 压力类型 | - |
| `avg10` | 最近 10 秒的指数平均压力百分比 | % |
| `avg60` | 最近 60 秒的指数平均压力百分比 | % |
| `avg300` | 最近 300 秒的指数平均压力百分比 | % |
| `total` | 自启动以来的累计停顿时间 | 微秒 |

输出示例：
```
$ cat /proc/pressure/memory
some avg10=0.50 avg60=0.25 avg300=0.10 total=4321789
full avg10=0.00 avg60=0.00 avg300=0.00 total=0

$ cat /proc/pressure/cpu
some avg10=2.40 avg60=1.80 avg300=0.90 total=89234567
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
# CPU FULL 在系统级别始终为 0（psi_show 中特殊处理）
```

`psi_show()` 在输出前强制同步一次均值更新（`kernel/sched/psi.c:1260-1265`）：
```c
mutex_lock(&group->avgs_lock);
now = sched_clock();
collect_percpu_times(group, PSI_AVGS, NULL);
if (now >= group->avg_next_update)
    group->avg_next_update = update_averages(group, now);
mutex_unlock(&group->avgs_lock);
```
确保读取到的数据是最新的，而非上次 2s 周期更新时的值。

`total` 使用 `LOAD_INT`/`LOAD_FRAC` 宏格式化为 X.XX 的小数表示（与 load average 使用同一套定点数格式）。

### 5.3 cgroup 压力接口

cgroup v2 为每个 cgroup 提供压力文件：

```
/sys/fs/cgroup/<name>/
├── cpu.pressure       # cgroup 内 CPU 压力
├── memory.pressure    # cgroup 内内存压力
└── io.pressure        # cgroup 内 I/O 压力
```

这些文件与 `/proc/pressure/` 格式完全相同，但统计范围限定在该 cgroup 的任务。读取和写入触发器的语义也完全一致。

**cgroup 层级传播**：子 cgroup 的压力会沿 parent 指针向上传播到根，因此父 cgroup 的 `memory.pressure` 会反映其所有子孙 cgroup 的综合压力。

**cgroup v1 的 `memory.pressure_level`（对比）**：

cgroup v1 的 `memory.pressure_level` 是一个简化的事件通知接口，只有 `low`、`medium`、`critical` 三个级别，不提供量化数值，也不区分 SOME/FULL。PSI 的 cgroup 接口提供了更精细、更准确的信息，是 cgroup v2 的推荐方案。

### 5.4 读取脚本示例

```bash
#!/bin/bash
# 监控系统内存压力，当 avg10 超过 10% 时告警

while true; do
    mem_some=$(awk '/^some/ {print $2}' /proc/pressure/memory | \
               cut -d= -f2)
    # avg10=X.XX -> X.XX
    threshold=10.00
    if awk "BEGIN{exit !($mem_some > $threshold)}"; then
        echo "WARNING: Memory pressure avg10=${mem_some}% > ${threshold}%"
    fi
    sleep 5
done
```

---

## 6. 内存压力来源分析

### 6.1 kswapd 与 PSI 的关系

`kswapd` 是内核的后台内存回收守护线程，在内存水位（watermark）低于 `WMARK_LOW` 时被唤醒。kswapd 本身会进入 memstall 状态，因此它的活跃会直接贡献 PSI 内存压力。

在 `mm/vmscan.c` 的 kswapd 主循环中（`mm/vmscan.c:6966-6967`）：

```c
set_task_reclaim_state(current, &sc.reclaim_state);
psi_memstall_enter(&pflags);  // kswapd 开始回收，进入 memstall
__fs_reclaim_acquire(_THIS_IP_);
count_vm_event(PAGEOUTRUN);
// ... 执行页面回收 ...
__fs_reclaim_release(_THIS_IP_);
psi_memstall_leave(&pflags);  // 回收完成，离开 memstall
```

kswapd 作为 `NR_MEMSTALL_RUNNING` 任务运行（它是 running 状态的 reclaimer），当它是系统中唯一的 running 任务时，触发 `PSI_MEM_FULL`。

**kswapd 活跃的 PSI 表征**：

```
kswapd 阶段          | PSI 状态
---------------------|-----------------------------------
空闲（内存充足）     | MEM: some=0, full=0
轻度回收（后台）     | MEM: some 轻微升高（kswapd 本身）
中度回收             | MEM: some 明显升高
severe（接近 OOM）   | MEM: some 高，full 也开始出现
```

### 6.2 Direct Reclaim 触发 PSI FULL

Direct reclaim（直接回收）发生在页面分配路径（`__alloc_pages_slowpath`）中，当 kswapd 来不及回收而分配请求无法满足时，分配者自身执行页面回收。

Direct reclaim 会使分配线程进入 `TSK_MEMSTALL` 状态，同时因为该线程暂停了其正常工作，直接导致 `PSI_MEM_FULL` 风险升高。

在 `mm/vmscan.c` 中的 `node_reclaim()`（间接 reclaim 路径，`mm/vmscan.c:7634`）：

```c
psi_memstall_enter(&pflags);
delayacct_freepages_start();
fs_reclaim_acquire(sc->gfp_mask);
// ...
shrink_node(pgdat, sc);
// ...
fs_reclaim_release(sc->gfp_mask);
psi_memstall_leave(&pflags);
```

**PSI 与回收级别的对应关系**：

```
内存状态              | kswapd | direct reclaim | PSI 信号
----------------------|--------|----------------|--------------------
内存充足              | 睡眠   | 无             | mem some≈0, full=0
WMARK_LOW 触发        | 运行   | 偶发           | some 轻微上升
WMARK_MIN 触发        | 高频   | 频繁           | some 显著，full 出现
接近 OOM              | 极高频 | 普遍           | some 接近 100%，full 高
```

### 6.3 Page fault 与 swap-in 的 PSI 贡献

当进程访问已换出（swap out）的页面时，发生 major page fault，需要等待磁盘 IO 完成 swap in。这段等待时间属于内存压力，在 `mm/page_io.c:628` 中标记：

```c
if (workingset) {
    delayacct_thrashing_start(&in_thrashing);
    psi_memstall_enter(&pflags);  // swap-in 等待
}
// ...读取 swap 页面...
if (workingset) {
    delayacct_thrashing_end(&in_thrashing);
    psi_memstall_leave(&pflags);
}
```

这里 `workingset` 为真表示是 working set 中的页面被回收后的重新访问（thrashing），这种情况下的 swap-in 是内存压力的直接体现。

**memory.high 触发的 memstall**：

在 cgroup v2 中，当 cgroup 内存使用超过 `memory.high` 时，在 `reclaim_high()` 路径中（`mm/memcontrol.c:2103-2108`）：

```c
psi_memstall_enter(&pflags);
nr_reclaimed += try_to_free_mem_cgroup_pages(memcg, nr_pages,
                        gfp_mask,
                        MEMCG_RECLAIM_MAY_SWAP,
                        NULL);
psi_memstall_leave(&pflags);
```

以及 `memory.high` 节流惩罚（`mm/memcontrol.c:2347-2349`）：

```c
psi_memstall_enter(&pflags);
schedule_timeout_killable(penalty_jiffies);  // 强制睡眠惩罚
psi_memstall_leave(&pflags);
```

这使得 `memory.high` 的压力直接反映在 cgroup 的 PSI 数值中，提供了精确的资源超限反馈。

### 6.4 内存压力来源汇总

```
ASCII 图：内存压力来源全景

/proc/pressure/memory  (或 cgroup memory.pressure)
            ↑
            │ 聚合
    ┌───────┴──────────────────────────────────┐
    │                                          │
kswapd 线程              业务进程
psi_memstall_enter()     direct reclaim
(mm/vmscan.c:6967)       psi_memstall_enter()
    │                        │
    ├── background reclaim   ├── major page fault (swap-in)
    ├── zone 水位回收        │   (mm/page_io.c:628)
    └── kcompactd            ├── memory.high 节流
                             │   (mm/memcontrol.c:2103)
                             └── memory.max OOM 前回收
                                 (mm/memcontrol.c:2413)
```

---

## 7. CPU 压力

### 7.1 运行队列等待时间与 PSI

CPU PSI 追踪的是任务在运行队列中等待被调度上 CPU 的时间。当任务处于 `TASK_RUNNING` 状态但尚未被选中执行（即在 runqueue 中排队）时，它贡献 `PSI_CPU_SOME`。

在调度层面，任务入队时标记 `TSK_RUNNING`，实际上 CPU 执行时设置 `TSK_ONCPU`。CPU SOME 的判断条件（`kernel/sched/psi.c:259-260`）：

```c
if (tasks[NR_RUNNING] > oncpu)
    state_mask |= BIT(PSI_CPU_SOME);
```

即：运行队列中的任务数超过当前 on-CPU 任务数（1），说明有任务在等待 CPU。

### 7.2 CPU SOME vs FULL 的语义区别

**系统级别**：

- `CPU SOME`：有任务在等待 CPU，表现为调度延迟升高。常见于 CPU 绑核、CPU 配额受限的工作负载。
- `CPU FULL`：**在系统全局级别，此值始终为 0**。这是因为系统中总有 idle 任务可以被调度，"所有任务都在等 CPU"的情况不会在系统级别出现。

`psi_show()` 中特殊处理系统级 CPU FULL（`kernel/sched/psi.c:1276-1278`）：

```c
/* CPU FULL is undefined at the system level */
if (!(group == &psi_system && res == PSI_CPU && full)) {
    // 只有非系统级 CPU FULL 才采集数据
}
```

**cgroup 级别**：

- `CPU FULL`：cgroup 内所有可运行任务都在等待 CPU（被调度出 cgroup 外，或受 `cpu.max` 配额限制），而 cgroup 外有其他任务在跑。这是 cgroup CPU 配额超限的直接信号。

**实例**：

```bash
# cgroup 有 cpu.max = 200000 100000（20% CPU 配额）
# 内部有 4 个计算密集任务
# → CPU FULL 会很高（80% 时间所有任务在等 CPU 配额恢复）
cat /sys/fs/cgroup/my_service/cpu.pressure
some avg10=80.00 avg60=75.00 avg300=60.00 total=XXXX
full avg10=75.00 avg60=70.00 avg300=55.00 total=YYYY
```

### 7.3 调度延迟与 PSI

PSI CPU 压力与调度延迟存在直接关联，但不完全等价：

```
调度延迟 = 任务就绪 → 实际获得 CPU 的时间差
PSI CPU SOME% ≈ 等待 CPU 时间 / 总时间（在有任务运行的 CPU 上）
```

高 CPU SOME 百分比通常对应高 P99 调度延迟，因为它反映了运行队列竞争激烈。但短暂的调度延迟（< 1ms）可能在 2s 均值中被平均掉而不明显，这时需要用 RT 触发器（小窗口）才能捕捉。

**与 `schedstat` 的对比**：

`/proc/schedstat` 提供了更细粒度的调度统计（等待时间、运行时间等），但是全局累计值，需要计算差值。PSI 提供的是实时百分比，更便于告警和自动化决策。

---

## 8. I/O 压力

### 8.1 IO 等待的标记路径

IO PSI 追踪进程等待块设备 IO 完成的时间。当进程进入不可中断睡眠（`TASK_UNINTERRUPTIBLE`）等待 IO 时，通过 `psi_task_switch()` 中的 `sleep` 路径设置 `TSK_IOWAIT`（`kernel/sched/psi.c:968-969`）：

```c
if (prev->in_iowait)
    set |= TSK_IOWAIT;
```

`task_struct->in_iowait` 在进程进入 IO 等待时由通用等待路径设置：

```c
// include/linux/wait.h / kernel/sched/core.c
current->in_iowait = 1;
io_schedule();     // 进入 TASK_UNINTERRUPTIBLE
current->in_iowait = 0;
```

### 8.2 `blkcg_add_delay()` 块设备限速触发 PSI

当使用 cgroup 的 IO 控制器（`blkcg`）对 IO 进行限速时，被限速的进程会被强制延迟，这段延迟时间会贡献到 IO PSI（`block/blk-cgroup.c:2073`）：

```c
void blkcg_add_delay(struct blkcg_gq *blkg, u64 now, u64 delta)
{
    if (WARN_ON_ONCE(atomic_read(&blkg->use_delay) < 0))
        return;
    atomic64_add(delta, &blkg->delay_nsec);
}
```

这个延迟最终通过 `io_schedule()` 转化为任务的 `in_iowait` 时间，进而体现在 PSI IO SOME 中。

在 `block/blk-iolatency.c:505` 中，iolatency 控制器在请求超过延迟目标时调用：

```c
blkcg_add_delay(lat_to_blkg(iolat), now, sub - req_time);
```

### 8.3 网络 I/O 不计入 PSI 的原因

PSI 只统计**块设备 IO 等待**（`in_iowait`），不统计网络 IO（套接字等待）。原因如下：

1. **语义不同**：进程等待网络数据时通常是 `TASK_INTERRUPTIBLE`（可中断睡眠），而 `in_iowait` 只在 `TASK_UNINTERRUPTIBLE` 路径（块设备 IO）下设置。网络 IO 的等待不阻塞 CPU 工作，其他进程仍可以运行。

2. **资源模型不同**：块设备 IO 等待代表"本地存储资源不足"，是可量化的本地资源压力。网络 IO 等待则取决于远端服务、网络状况等外部因素，不属于本地资源压力的范畴。

3. **设计边界**：PSI 的设计目标是度量本地资源（CPU、内存、本地存储）的压力，网络 IO 超出了这个设计范围。

**PSI IO SOME vs IO FULL 的场景**：

```
场景                               | IO SOME | IO FULL
-----------------------------------|---------|--------
1 个进程等待 IO，其他进程在跑      | 高      | 低/0
所有进程都在等 IO，CPU 空闲        | 高      | 高
SSD 高并发 IO（低延迟）            | 低      | 低
HDD 随机读（高延迟）               | 高      | 中
NFS 服务器宕机（全员等待）         | 高      | 高
```

---

## 9. 与 OOM 的协作

### 9.1 `mem_cgroup_oom()` 流程

当 cgroup 内存达到 `memory.max` 限制且无法回收时，触发 cgroup OOM（`mm/memcontrol.c:1706`）：

```c
static bool mem_cgroup_oom(struct mem_cgroup *memcg, gfp_t mask, int order)
{
    bool locked, ret;
    // ...
    mem_cgroup_mark_under_oom(memcg);
    // ...调用 OOM killer 杀进程...
}
```

OOM 发生前，内核会进行最后的回收尝试（`mm/memcontrol.c:2413-2416`）：

```c
psi_memstall_enter(&pflags);
nr_reclaimed = try_to_free_mem_cgroup_pages(mem_over_limit, nr_pages,
                            gfp_mask, reclaim_options, NULL);
psi_memstall_leave(&pflags);
```

这意味着 OOM 前的最后挣扎也会体现在 PSI 读数上——PSI MEM FULL 接近 100% 通常是 OOM 即将发生的强烈信号。

**PSI 作为 OOM 预测器**：

```
PSI MEM SOME 趋势:
0% ──────────── 5% ──── 20% ──── 50% ──── 90% ──── OOM
                          ↑                  ↑
                       开始限制           LMKD 杀进程
```

实践中，PSI MEM FULL avg10 > 30% 往往预示着系统即将 OOM，这比 `free -m` 为 0 时才能察觉要早得多。

### 9.2 PSI 驱动的主动内存回收：`memory.reclaim`

cgroup v2 提供了 `memory.reclaim` 接口，允许用户态主动触发 cgroup 内存回收，而无需等待 OOM：

```bash
# 主动回收 500MB 内存
echo "500M" > /sys/fs/cgroup/my_service/memory.reclaim
```

这是 PSI 监控与主动内存管理的联动点：用户态守护程序（如 LMKD、systemd-oomd）可以在 PSI 触发器报告压力后，通过 `memory.reclaim` 主动压低内存使用，避免走到 OOM killer。

### 9.3 Android LMKD 基于 PSI 的进程杀死策略

Android LMKD（Low Memory Killer Daemon）是 Android 用户空间的内存管理守护程序。在 Android 10 之前，LMKD 基于 `/proc/meminfo` 的 MemAvailable 阈值决定杀进程；Android 10 之后改为基于 PSI 触发器。

**LMKD 的 PSI 工作模式**：

```
LMKD 初始化:
1. 打开 /dev/memcg/memory.pressure（或 /proc/pressure/memory）
2. 写入触发器配置:
   "some 70000 1000000"   (1s 窗口内 SOME > 70ms)
   "full 700000 2000000"  (2s 窗口内 FULL > 700ms)
3. epoll 监听 EPOLLPRI 事件

运行时:
4. epoll_wait() 收到事件
5. 读取当前 PSI 值确认压力等级
6. 按 oom_score_adj 从高到低选择目标进程
7. kill() 杀掉目标进程
8. 等待 PSI 值下降，确认回收效果
9. 返回步骤 4
```

PSI 相比旧的 MemAvailable 阈值方案的优势：
- **更快响应**：PSI 触发器在压力出现时立即通知（毫秒级），而非轮询（秒级）
- **更准确**：PSI 反映实际的任务等待时间，不受内存碎片、缓存大小影响
- **自适应**：PSI 自动归一化到当前系统负载，在不同工作负载下行为一致

### 9.4 systemd-oomd

`systemd-oomd` 是 systemd 提供的用户空间 OOM 守护程序，比内核 OOM killer 更智能：

1. 监控 `/proc/pressure/memory` 的 `avg10`
2. 当压力超过阈值（默认 50%）且持续 30 秒以上时
3. 选择内存占用最大、压力贡献最高的 cgroup 杀掉其中的进程
4. 支持按 cgroup 配置不同的 PSI 阈值

---

## 10. cgroup 资源管理集成

### 10.1 `memory.high` 触发 PSI 压力

`memory.high` 是 cgroup v2 的软性内存限制（与 `memory.max` 的硬限制相对）。当使用量超过 `memory.high` 时，系统不会立即 OOM，而是：

1. 触发后台回收（`reclaim_high()`）
2. 按超出比例对分配进程施加延迟惩罚（`calculate_high_delay()`，`mm/memcontrol.c:2228`）

这两个步骤都调用了 `psi_memstall_enter/leave`，因此 `memory.high` 超限会直接体现在 cgroup 的 `memory.pressure` 中，形成完整的反馈回路：

```
内存使用超 memory.high
    ↓
psi_memstall_enter()
try_to_free_mem_cgroup_pages()
psi_memstall_leave()
    ↓
memory.pressure 上升
    ↓
PSI 触发器通知 LMKD/systemd-oomd
    ↓
主动杀进程 / 主动回收（memory.reclaim）
    ↓
内存使用回落
    ↓
memory.pressure 下降
```

`calculate_high_delay()` 的惩罚力度（`mm/memcontrol.c:2226-2246`）随超出比例非线性增加，轻微超限只有小延迟，严重超限会导致长时间睡眠，对应更高的 PSI FULL 值。

### 10.2 PSI 作为 cgroup 资源感知的反馈信号

PSI 在 cgroup 资源管理中充当核心的反馈信号，使资源管理从"容量配置"（静态）转变为"压力响应"（动态）：

```
传统资源配置（静态）:
  设定 memory.max = 2GB → 超了就 OOM → 被动应对

PSI 驱动的资源管理（动态）:
  设定 memory.high = 1.5GB
  + PSI 触发器监控 memory.pressure
  → PSI 上升 → 主动回收 → PSI 下降 → 平衡
```

这种模式在以下场景尤其有价值：

- **混部调度**：在线服务 + 离线任务共享机器，通过 PSI 实时调整离线任务的资源配额
- **容器弹性伸缩**：K8s 中基于 PSI 的 VPA（Vertical Pod Autoscaler）能更精准地调整内存请求值
- **资源隔离验证**：确认 QoS Guaranteed 容器不受 Burstable 容器的内存压力影响

### 10.3 `memory.pressure_level`（v1）vs PSI（v2）

| 对比维度 | memory.pressure_level (v1) | PSI memory.pressure (v2) |
|----------|---------------------------|--------------------------|
| 量化精度 | 3 级（low/medium/critical）| 连续百分比（0-100%） |
| 时间维度 | 无（即时状态） | avg10/avg60/avg300 + total |
| SOME/FULL | 不区分 | 明确区分 |
| 触发精度 | 粗糙阈值 | 可配置窗口+阈值 |
| 标准化 | 无（实现细节不透明）| 有文档的数学定义 |
| 推荐使用 | 已弃用 | 推荐 |

cgroup v1 的 `memory.pressure_level` 与 `eventfd` 配合使用，通过向 `cgroup.event_control` 写入 `<eventfd> <memory.pressure_level> <level>` 注册监听。其"压力级别"的判断是基于内存回收是否失败（medium）或 OOM 即将发生（critical），不如 PSI 精确。

### 10.4 PSI 与 CPU 带宽控制（cpu.max）的联动

当 cgroup 的 `cpu.max` 配额被耗尽时，cgroup 内的任务会被节流（throttle），等待下一个配额周期。被节流的任务处于 `TASK_RUNNING` 但无法上 CPU，这直接触发 `PSI_CPU_FULL`：

```
cpu.max 耗尽
    → cgroup 任务被 throttle（进入 dequeue 等待）
    → tasks[NR_RUNNING] > 0，但无 ONCPU 任务
    → PSI_CPU_FULL 触发
    → cpu.pressure full avg10 上升
```

通过监控 cgroup 的 `cpu.pressure`，可以精确知道 `cpu.max` 配额对性能的影响程度。

---

## 11. 性能开销与生产建议

### 11.1 PSI 对调度器的额外开销

PSI 的开销主要来自以下几个路径：

**热路径开销（调度器/IO路径）**：

1. `psi_task_switch()`：每次上下文切换约增加数十纳秒的开销（一次 seqcount write + 沿 cgroup 层级更新 + 最多触发 rtpoll 调度）。对于 cgroup 较深的层级，`for_each_group` 遍历的成本随层级深度线性增长。

2. `psi_task_change()`：在任务进入/退出 IOWAIT、MEMSTALL 时调用，热路径但相对少见。

3. `record_times()`：仅做简单的加减法和位测试，单次执行约 10-20ns。

**冷路径开销（背景）**：

4. `psi_avgs_work`：每 `PSI_FREQ`（约 2 秒）执行一次。遍历所有 CPU 和 cgroup，通常总耗时 < 1ms，对前台任务几乎无影响。

5. `psimon` kthread（RT 触发器）：只在有特权触发器时存在。以 `rtpoll_min_period` 为周期运行，对 CPU 有一定占用。

**实测数据参考**（来自 Facebook 内部测试）：

- 空载系统：PSI overhead ≈ 0.1-0.3% CPU
- 高并发调度（10000+ tasks/s 切换）：overhead ≈ 0.5-1%
- 深度 cgroup 层级（5层+）：overhead 随层级深度增加约 20-30% per level

### 11.2 `CONFIG_PSI_DEFAULT_DISABLED`

部分发行版（如某些嵌入式 Linux、对延迟极敏感的 HPC 系统）选择编译时默认禁用 PSI，以消除任何调度开销：

```c
// kernel/sched/psi.c:149-153
#ifdef CONFIG_PSI_DEFAULT_DISABLED
static bool psi_enable;
#else
static bool psi_enable = true;
#endif
```

即使编译时默认禁用，也可以通过内核命令行参数 `psi=1` 在运行时启用：

```c
// kernel/sched/psi.c:154-158
static int __init setup_psi(char *str)
{
    return kstrtobool(str, &psi_enable) == 0;
}
__setup("psi=", setup_psi);
```

反之，默认启用的内核也可以通过 `psi=0` 完全禁用 PSI，使用 `static_branch_likely(&psi_disabled)` 实现零开销禁用（jump label 机制，禁用后所有检查点变为无条件跳过）。

### 11.3 生产环境配置建议

**是否启用 PSI**：

对于大多数生产服务器，推荐**启用 PSI**。现代内核的 PSI overhead 在 1% 以下，而其提供的可观测性和自动化内存管理能力价值远超这点开销。

只有以下场景考虑禁用：
- RT（实时）系统，对 jitter 极度敏感（如工业控制、金融高频交易）
- 嵌入式设备，CPU 非常弱（如单核 100MHz MCU）

**告警阈值建议**：

```
指标                      | 警告阈值  | 严重阈值
--------------------------|-----------|----------
memory some avg10         | > 20%     | > 50%
memory full avg10         | > 5%      | > 20%
memory some avg60         | > 10%     | > 30%
cpu some avg10 (cgroup)   | > 50%     | > 80%
cpu full avg10 (cgroup)   | > 10%     | > 30%
io some avg10             | > 30%     | > 60%
io full avg10             | > 10%     | > 30%
```

**监控工具选择**：

- `pressure-stall-info` 命令（`util-linux` 包）：简洁的命令行查看
- `sar -W`：swap-in/out 结合 PSI 分析内存压力
- Prometheus + node_exporter：node_exporter >= 1.2.0 默认采集 PSI 指标（`node_pressure_*`）
- Grafana 仪表板：使用 `node_pressure_memory_stalled_seconds_total` 系列指标

**Kernel 参数调优**：

```bash
# 启用 PSI（如果默认禁用）
GRUB_CMDLINE_LINUX="psi=1"

# 不需要专门调整 PSI 的内核参数，
# 但相关的 cgroup v2 配置影响 PSI 行为：
# - memory.high：设置合理值以获得有意义的 PSI 数据
# - cpu.max：设置配额以使 CPU FULL 有意义
# - 使用 cgroup v2（unified hierarchy）以获得完整 PSI 支持
```

**cgroup v2 迁移建议**：

PSI 的 per-cgroup 统计需要 cgroup v2（unified hierarchy）。如果系统还在使用 cgroup v1，建议迁移到 v2 以充分利用 PSI。对于 Docker/Kubernetes，需要确保使用 `--cgroupns=host` 或配置 kubelet 使用 cgroup v2。

### 11.4 常见问题排查

**PSI 数值长期为 0**

可能原因：
1. `psi=0` 内核参数禁用了 PSI → 检查 `/proc/cmdline`
2. `CONFIG_PSI_DEFAULT_DISABLED` 且未传 `psi=1` → 检查 `/boot/config-$(uname -r)`
3. 真的没有压力（系统资源充足） → 验证正常

```bash
# 检查 PSI 是否启用
grep -r '' /proc/pressure/memory 2>/dev/null || echo "PSI disabled"
```

**cgroup PSI 文件不存在**

```bash
# 检查是否使用 cgroup v2
mount | grep cgroup2
# 如果没有 cgroup2，PSI 的 per-cgroup 接口不可用

# 检查 CONFIG_PSI 是否编译进内核
zcat /proc/config.gz | grep CONFIG_PSI
```

**PSI 触发器写入 EINVAL**

常见原因：
- 窗口不是 2s 的整数倍（非特权用户）
- 窗口超过 10s（`WINDOW_MAX_US = 10,000,000`）
- 阈值大于窗口大小
- 格式错误（必须是 `some/full THRESHOLD_US WINDOW_US`）

---

## 12. 关键文件索引

### 12.1 核心源码文件

| 文件 | 说明 | 关键函数/结构 |
|------|------|---------------|
| `include/linux/psi_types.h` | PSI 核心类型定义 | `psi_group`, `psi_group_cpu`, `psi_trigger`, `psi_states` |
| `include/linux/psi.h` | PSI 公共接口声明 | `psi_memstall_enter/leave`, `psi_task_change` |
| `kernel/sched/psi.c` | PSI 核心实现 | `psi_group_change`, `record_times`, `psi_avgs_work`, `psi_trigger_create` |
| `mm/vmscan.c` | 内存回收主路径 | `balance_pgdat`(kswapd), `node_reclaim` |
| `mm/memcontrol.c` | cgroup 内存管理 | `reclaim_high`, `mem_cgroup_oom`, `mem_cgroup_handle_over_high` |
| `mm/page_io.c` | Swap IO 路径 | swap-in 的 memstall 标记 |
| `block/blk-cgroup.c` | blkcg IO 限速 | `blkcg_add_delay` |
| `block/blk-iolatency.c` | IO 延迟控制 | iolatency 触发 IO 压力 |

### 12.2 关键行号速查

| 代码位置 | 说明 |
|----------|------|
| `include/linux/psi_types.h:14-29` | `psi_task_count` 枚举 |
| `include/linux/psi_types.h:57-70` | `psi_states` 枚举（PSI_IO_SOME 等） |
| `include/linux/psi_types.h:84-105` | `psi_group_cpu` 结构（cache line 分割） |
| `include/linux/psi_types.h:122-158` | `psi_trigger` 结构 |
| `include/linux/psi_types.h:160-206` | `psi_group` 结构 |
| `kernel/sched/psi.c:1-10` | 版权与设计说明 |
| `kernel/sched/psi.c:28-137` | SOME/FULL 定义、多CPU归一化算法 |
| `kernel/sched/psi.c:161-164` | PSI_FREQ 和 EXP 常量 |
| `kernel/sched/psi.c:243-269` | `test_states()` 状态推导 |
| `kernel/sched/psi.c:271-340` | `get_recent_times()` per-CPU 时间采集 |
| `kernel/sched/psi.c:342-360` | `calc_avgs()` 指数平均计算 |
| `kernel/sched/psi.c:362-415` | `collect_percpu_times()` 全局聚合 |
| `kernel/sched/psi.c:437-461` | `window_update()` 滑动窗口近似 |
| `kernel/sched/psi.c:463-523` | `update_triggers()` 触发器检查 |
| `kernel/sched/psi.c:578-611` | `psi_avgs_work()` 2s 周期 worker |
| `kernel/sched/psi.c:764-791` | `record_times()` 时间戳累加 |
| `kernel/sched/psi.c:796-883` | `psi_group_change()` 状态机核心 |
| `kernel/sched/psi.c:909-924` | `psi_task_change()` 状态变化入口 |
| `kernel/sched/psi.c:926-1003` | `psi_task_switch()` 调度切换处理 |
| `kernel/sched/psi.c:1056-1079` | `psi_memstall_enter()` |
| `kernel/sched/psi.c:1087-1109` | `psi_memstall_leave()` |
| `kernel/sched/psi.c:1245-1293` | `psi_show()` 格式化输出 |
| `kernel/sched/psi.c:1295-1395` | `psi_trigger_create()` |
| `kernel/sched/psi.c:1482-1504` | `psi_trigger_poll()` |
| `mm/vmscan.c:6966-6967` | kswapd 的 memstall 标记 |
| `mm/vmscan.c:7634` | node_reclaim 的 memstall 标记 |
| `mm/memcontrol.c:2103-2108` | memory.high 回收的 memstall |
| `mm/memcontrol.c:2347-2349` | memory.high 节流惩罚的 memstall |
| `mm/memcontrol.c:2413-2416` | memory.max OOM 前回收的 memstall |
| `mm/page_io.c:628` | swap-in 的 memstall 标记 |
| `block/blk-cgroup.c:2073` | `blkcg_add_delay()` |

### 12.3 编译配置选项

```
CONFIG_PSI                      - 启用 PSI 支持（必须）
CONFIG_PSI_DEFAULT_DISABLED     - 默认禁用（运行时 psi=1 启用）
CONFIG_IRQ_TIME_ACCOUNTING      - 启用 IRQ 维度 PSI 追踪（可选）
CONFIG_CGROUPS                  - 启用 cgroup 支持（per-cgroup PSI 需要）
CONFIG_MEMCG                    - 启用 memory cgroup（memory.pressure 需要）
```

### 12.4 用户态工具

```
工具                     | 依赖       | 说明
-------------------------|------------|----------------------------------
/proc/pressure/*         | 内核内置   | 系统级 PSI 读取
/sys/fs/cgroup/*/*.pressure | 内核内置 | per-cgroup PSI 读取
pressure-stall-info      | util-linux | 命令行查看工具
node_exporter            | Prometheus | 采集 node_pressure_* 指标
systemd-oomd             | systemd    | 基于 PSI 的 OOM 守护程序
Android LMKD             | AOSP       | 基于 PSI 的低内存杀进程
psi-notify               | 开源       | PSI 触发器的通用监听工具
```

---

## 附录：PSI 完整调用链图

```
任务状态变化 (用户态/内核)
        │
        ├── 进入 IO 等待 (io_schedule)
        │       └── task_struct->in_iowait = 1
        │
        ├── 进入内存停顿 (psi_memstall_enter)
        │       ├── mm/vmscan.c:6967 (kswapd)
        │       ├── mm/vmscan.c:7634 (node_reclaim)
        │       ├── mm/memcontrol.c:2103 (memory.high 回收)
        │       ├── mm/memcontrol.c:2347 (memory.high 节流)
        │       ├── mm/memcontrol.c:2413 (memory.max 回收)
        │       └── mm/page_io.c:628   (swap-in thrashing)
        │
        └── 调度切换 (schedule / context_switch)
                └── psi_task_switch(prev, next, sleep)

调度器热路径:
psi_task_change(task, clear, set)
    ├── psi_flags_change(task, clear, set)
    ├── psi_write_begin(cpu)         # seqcount 写保护开始
    ├── for_each_group(group, task_psi_group(task))
    │       └── psi_group_change(group, cpu, clear, set, now, true)
    │               ├── tasks[t]++ / tasks[t]--
    │               ├── test_states(tasks, state_mask)
    │               ├── MEM_FULL 特殊处理 (in_memstall)
    │               ├── record_times(groupc, now)
    │               │       └── groupc->times[state] += delta
    │               ├── groupc->state_mask = new_state_mask
    │               ├── psi_schedule_rtpoll_work() (如有 RT 触发器)
    │               └── schedule_delayed_work(&avgs_work, PSI_FREQ)
    └── psi_write_end(cpu)           # seqcount 写保护结束

背景聚合路径 (每 ~2s):
psi_avgs_work()
    ├── collect_percpu_times(group, PSI_AVGS, &changed_states)
    │       └── for_each_possible_cpu
    │               └── get_recent_times(group, cpu, ...)
    │                       ├── seqcount 读重试循环
    │                       └── times[s] - times_prev[s] = delta
    ├── update_triggers(group, now, PSI_AVGS)
    │       └── window_update() > threshold → wake_up(event_wait)
    └── update_averages(group, now)
            └── calc_avgs(avg[s], missed, sample, period)
                    ├── avg[0] = calc_load(avg[0], EXP_10s, pct)
                    ├── avg[1] = calc_load(avg[1], EXP_60s, pct)
                    └── avg[2] = calc_load(avg[2], EXP_300s, pct)

用户态读取:
cat /proc/pressure/memory
    └── psi_show(m, &psi_system, PSI_MEM)
            └── seq_printf("some avg10=%.2lu ...")
```

---

## 附录 B：PSI 初始化流程详解

### B.1 内核启动阶段的 PSI 初始化

PSI 子系统在内核启动的 `start_kernel()` 阶段通过 `psi_init()` 完成初始化（`kernel/sched/psi.c:228-241`）：

```c
void __init psi_init(void)
{
    if (!psi_enable) {
        static_branch_enable(&psi_disabled);
        static_branch_disable(&psi_cgroups_enabled);
        return;
    }

    if (!cgroup_psi_enabled())
        static_branch_disable(&psi_cgroups_enabled);

    psi_period = jiffies_to_nsecs(PSI_FREQ);
    group_init(&psi_system);
}
```

`group_init()` 完成 `psi_system` 的完整初始化（`kernel/sched/psi.c:205-226`）：

```c
static void group_init(struct psi_group *group)
{
    group->enabled = true;
    group->avg_last_update = sched_clock();
    group->avg_next_update = group->avg_last_update + psi_period;
    mutex_init(&group->avgs_lock);

    INIT_LIST_HEAD(&group->avg_triggers);
    memset(group->avg_nr_triggers, 0, sizeof(group->avg_nr_triggers));
    INIT_DELAYED_WORK(&group->avgs_work, psi_avgs_work);

    atomic_set(&group->rtpoll_scheduled, 0);
    mutex_init(&group->rtpoll_trigger_lock);
    INIT_LIST_HEAD(&group->rtpoll_triggers);
    group->rtpoll_min_period = U32_MAX;
    group->rtpoll_next_update = ULLONG_MAX;
    init_waitqueue_head(&group->rtpoll_wait);
    timer_setup(&group->rtpoll_timer, poll_timer_fn, 0);
    rcu_assign_pointer(group->rtpoll_task, NULL);
}
```

初始化阶段使用两个 `static_key`（jump label）控制全局开关，这是 Linux 内核的标准零开销条件分支技术：

- `psi_disabled`：初始为 false（即 PSI 默认启用）。若 `psi=0` 或 `CONFIG_PSI_DEFAULT_DISABLED` 且未传 `psi=1`，则置为 true，所有 PSI 热路径检查点变为无条件跳过（NOP 指令），运行时零开销。
- `psi_cgroups_enabled`：初始为 true。若 cgroup PSI 未启用，则置为 false，`task_psi_group()` 始终返回 `&psi_system`，不再遍历 cgroup 层级。

```
ASCII 图：PSI 初始化时序

start_kernel()
    │
    ├── cgroup_init_early()        # cgroup 子系统早期初始化
    │
    ├── sched_init()               # 调度器初始化（含 per-CPU runqueue）
    │
    ├── psi_init()                 # PSI 初始化
    │       ├── 检查 psi_enable
    │       ├── psi_period = jiffies_to_nsecs(2*HZ+1)
    │       └── group_init(&psi_system)
    │               ├── INIT_DELAYED_WORK(avgs_work, psi_avgs_work)
    │               └── init_waitqueue_head(rtpoll_wait)
    │
    └── rest_init()                # 启动 init 进程
            └── 首个任务状态变化触发 avgs_work 调度
```

### B.2 `psi_avgs_work` 的自适应调度

`psi_avgs_work` 是一个 delayed_work，不是固定周期运行，而是自适应的：

1. **首次触发**：任意 CPU 上发生任务状态变化，且 `avgs_work` 当前未 pending，则调度 `PSI_FREQ`（约 2s）后执行（`kernel/sched/psi.c:881`）：
   ```c
   schedule_delayed_work(&group->avgs_work, PSI_FREQ);
   ```

2. **持续活跃**：若检测到有任务活动（`PSI_STATE_RESCHEDULE` 置位），自动重新调度（`kernel/sched/psi.c:605-608`）：
   ```c
   if (changed_states & PSI_STATE_RESCHEDULE) {
       schedule_delayed_work(dwork, nsecs_to_jiffies(
               group->avg_next_update - now) + 1);
   }
   ```

3. **系统空闲时停止**：若所有 CPU 都 IDLE（没有任何 IO 等待、内存停顿或运行任务），`avgs_work` 不重新调度，时钟停止。下次有任务活动时重新触发，并通过 `missed_periods` 补偿空闲期间的指数衰减。

这种设计使 PSI 在系统完全空闲时开销为零，完美契合服务器的间歇性负载特征。

---

## 附录 C：PSI 指标解读实战

### C.1 典型压力场景分析

**场景一：内存泄漏早期**

```
$ cat /proc/pressure/memory
some avg10=0.02 avg60=0.01 avg300=0.00 total=123456
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

解读：极低的 some 压力，偶发内存分配回收，系统健康。`avg300` 仍为 0 说明长期平均正常，`avg10` 的轻微上升可能是短暂波动。

**场景二：内存压力升高（kswapd 活跃）**

```
$ cat /proc/pressure/memory
some avg10=12.50 avg60=8.20 avg300=3.10 total=5678901
full avg10=0.80  avg60=0.40 avg300=0.10 total=234567
```

解读：avg10 的 some=12.5% 说明近 10 秒内有 12.5% 的时间存在内存停顿任务。full=0.8% 说明偶发 CPU 完全空转等待内存。系统有明显内存压力，kswapd 活跃。建议检查内存使用增长趋势，考虑触发主动回收。

**场景三：严重内存压力（OOM 风险）**

```
$ cat /proc/pressure/memory
some avg10=85.30 avg60=72.10 avg300=45.60 total=98765432
full avg10=62.40 avg60=55.80 avg300=30.20 total=45678901
```

解读：avg10 some=85.3% 说明近 10 秒绝大多数时间有任务在等内存。full=62.4% 意味着超过 60% 的时间 CPU 完全空转等待内存回收。这是 OOM 前兆，需要立即干预（杀进程、扩内存、降负载）。

**场景四：IO 瓶颈（HDD 随机读）**

```
$ cat /proc/pressure/io
some avg10=45.20 avg60=40.10 avg300=35.00 total=23456789
full avg10=38.60 avg60=35.40 avg300=30.10 total=19876543
```

解读：IO FULL 接近 IO SOME，说明几乎所有任务都在等 IO，系统 IO 能力严重饱和。结合 `iostat` 查看 IO 队列深度，考虑 IO 调度器调优或升级存储。

**场景五：CPU 配额耗尽（cgroup）**

```
$ cat /sys/fs/cgroup/my_service/cpu.pressure
some avg10=78.50 avg60=65.30 avg300=50.20 total=34567890
full avg10=72.10 avg60=60.80 avg300=46.50 total=31234567
```

解读：cgroup 内 CPU FULL avg10 = 72.1%，说明约 72% 的时间该 cgroup 所有任务都在等 CPU。几乎可以确定 `cpu.max` 配额设置过低，应当增大配额或优化代码降低 CPU 使用。

### C.2 PSI 趋势分析方法

PSI 的三个时间窗口（avg10/avg60/avg300）揭示了压力的动态趋势：

```
压力上升趋势（新问题，还在恶化）:
avg10=30% > avg60=15% > avg300=5%
  → avg10 显著高于 avg60/avg300，说明压力在过去 10s 急剧增加
  → 需要立即关注

压力下降趋势（问题缓解）:
avg10=5% < avg60=20% < avg300=35%
  → avg10 远低于 avg300，说明压力在消退
  → 可以继续观察，不需要紧急干预

持续稳定压力（长期负载）:
avg10=25% ≈ avg60=23% ≈ avg300=22%
  → 三个窗口接近，说明压力长期稳定存在
  → 系统可能长期在此压力水平下运行，评估是否需要扩容

短暂尖峰（已过）:
avg10=2% < avg60=10% < avg300=5%
  → avg60 最高，说明约 60 秒前有一次压力尖峰，已经过去
  → 查找对应时间点的日志确认原因
```

### C.3 利用 `total` 字段计算瞬时压力

`total` 字段是自系统启动以来的累计停顿微秒数，可用于计算任意时间段内的精确压力比例，不受指数平均窗口限制：

```bash
#!/bin/bash
# 计算任意时间段的平均内存 SOME 压力

get_mem_some_total() {
    awk '/^some/ {print $5}' /proc/pressure/memory | cut -d= -f2
}

T1=$(get_mem_some_total)
WALL1=$(date +%s%N)
sleep 10
T2=$(get_mem_some_total)
WALL2=$(date +%s%N)

STALL_US=$((T2 - T1))
WALL_US=$(( (WALL2 - WALL1) / 1000 ))
PCT=$(awk "BEGIN{printf \"%.2f\", $STALL_US * 100 / $WALL_US}")

echo "过去 10 秒内存 SOME 压力: ${PCT}%"
echo "（基于 total 字段精确计算，不受指数平均影响）"
```

这种方法比读取 avg10 更精确，特别适合短时间（< 10s）的压力评估。

---

*由 Claude Code 分析生成*

# Linux 进程管理与调度子系统深度解析

> 基于 Linux Kernel 源码深度分析
> 覆盖路径：`kernel/sched/` | `kernel/fork.c` | `kernel/exit.c` | `include/linux/sched.h`

---

## 目录

1. [进程与线程的统一抽象](#1-进程与线程的统一抽象)
2. [task_struct 核心数据结构](#2-task_struct-核心数据结构)
3. [进程状态机](#3-进程状态机)
4. [进程生命周期：fork 到 exec 到 exit](#4-进程生命周期fork-到-exec-到-exit)
5. [调度器总体架构](#5-调度器总体架构)
6. [运行队列 rq 结构体](#6-运行队列-rq-结构体)
7. [CFS 完全公平调度器](#7-cfs-完全公平调度器)
8. [实时调度：RT 与 Deadline](#8-实时调度rt-与-deadline)
9. [schedule() 主函数执行路径](#9-schedule-主函数执行路径)
10. [上下文切换](#10-上下文切换)
11. [抢占机制](#11-抢占机制)
12. [负载均衡](#12-负载均衡)
13. [信号机制](#13-信号机制)
14. [调度器性能调优参数](#14-调度器性能调优参数)

---

## 1. 进程与线程的统一抽象

### 1.1 Linux 的"一切皆任务"哲学

Linux 内核用同一个数据结构 `task_struct` 描述进程和线程。从内核的角度看，进程和线程的本质区别只有一个：**资源是否共享**。

POSIX 线程（pthread）在内核层面是"轻量级进程（Light-Weight Process，LWP）"，通过 `clone()` 系统调用创建，传入不同的 flags 决定共享哪些资源：

```
clone() flags 与资源共享关系：

CLONE_VM      共享虚拟地址空间 (mm_struct)   → 线程标志
CLONE_FS      共享文件系统信息 (fs_struct)    → 线程标志
CLONE_FILES   共享文件描述符表 (files_struct) → 线程标志
CLONE_SIGHAND 共享信号处理表 (sighand_struct) → 线程标志
CLONE_THREAD  加入同一线程组 (tgid 相同)      → 线程标志

fork()  = clone(SIGCHLD)
pthread = clone(CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD)
```

这种设计的优点：

1. **统一调度**：调度器只需处理 `task_struct`，无需区分进程/线程。
2. **简化内核**：不需要维护进程和线程两套数据结构。
3. **灵活性**：可以按需共享任意资源组合（如 `vfork` 只共享 mm）。

### 1.2 PID 与 TGID 的区别

```
用户空间视角：                内核视角：
进程 P（pid=100）             task_struct::pid  = 100 (线程1)
  线程 1              →       task_struct::tgid = 100
  线程 2                      task_struct::pid  = 101 (线程2)
  线程 3                      task_struct::tgid = 100
                              task_struct::pid  = 102 (线程3)
getpid()  返回 tgid           task_struct::tgid = 100
gettid()  返回 pid
```

`include/linux/sched.h:1056`：

```c
pid_t   pid;    // 内核线程 ID（每个线程唯一）
pid_t   tgid;   // 线程组 ID（等于主线程的 pid，即 getpid() 返回值）
```

---

## 2. task_struct 核心数据结构

`struct task_struct` 定义于 `include/linux/sched.h:820`，是内核中最大的数据结构之一，包含超过 200 个字段。按功能分组解析如下：

### 2.1 字段总览

```
struct task_struct（include/linux/sched.h:820）
+----------------------------------------------------------------+
| [线程信息]                                                     |
|   thread_info    (821)  架构相关，含 TIF_* 标志位             |
|   unsigned int __state  (828)  运行状态                       |
|   void *stack           (839)  内核栈                         |
|   unsigned int flags    (842)  PF_* 标志                      |
+----------------------------------------------------------------+
| [调度核心字段]                                                 |
|   int on_cpu            (849)  是否正在某 CPU 上执行           |
|   int on_rq             (864)  是否在运行队列上                |
|   int prio              (866)  动态优先级（数值越小越高）      |
|   int static_prio       (867)  静态优先级（由 nice 决定）      |
|   int normal_prio        (868)  正常优先级                    |
|   unsigned int rt_priority(869) RT 优先级(1-99)               |
|   struct sched_entity se (871)  CFS 调度实体                  |
|   struct sched_rt_entity rt(872) RT 调度实体                  |
|   struct sched_dl_entity dl(873) Deadline 调度实体             |
|   const struct sched_class *sched_class (878) 调度类指针      |
|   unsigned int policy   (920)  调度策略                       |
+----------------------------------------------------------------+
| [进程标识]                                                     |
|   pid_t pid             (1056) 线程 ID                        |
|   pid_t tgid            (1057) 进程 ID（线程组 ID）           |
+----------------------------------------------------------------+
| [进程关系树]                                                   |
|   *real_parent          (1070) 真实父进程                     |
|   *parent               (1073) 负责接收 SIGCHLD 的父进程      |
|   children              (1078) 子进程链表头                   |
|   sibling               (1079) 兄弟进程链表节点               |
|   *group_leader         (1080) 线程组组长                     |
+----------------------------------------------------------------+
| [内存管理]                                                     |
|   struct mm_struct *mm          (958) 用户地址空间            |
|   struct mm_struct *active_mm   (959) 当前激活的 mm           |
+----------------------------------------------------------------+
| [文件系统]                                                     |
|   struct fs_struct *fs          (1182) 根目录/工作目录        |
|   struct files_struct *files    (1185) 打开文件表             |
|   struct nsproxy *nsproxy       (1193) 命名空间代理           |
+----------------------------------------------------------------+
| [信号处理]                                                     |
|   struct signal_struct *signal  (1196) 进程级信号信息         |
|   struct sighand_struct *sighand (1197) 信号处理函数表        |
|   sigset_t blocked              (1198) 被屏蔽的信号集         |
|   struct sigpending pending      (1202) 私有信号队列          |
+----------------------------------------------------------------+
| [CPU 时间统计]                                                 |
|   u64 utime                     (1107) 用户态 CPU 时间        |
|   u64 stime                     (1108) 内核态 CPU 时间        |
|   u64 start_time                (1127) 进程创建时间           |
|   unsigned long nvcsw           (1123) 自愿上下文切换次数     |
|   unsigned long nivcsw          (1124) 非自愿上下文切换次数   |
+----------------------------------------------------------------+
| [凭证/安全]                                                    |
|   const struct cred *real_cred  (1149) 真实凭证（uid/gid）    |
|   const struct cred *cred       (1152) 有效凭证               |
|   char comm[TASK_COMM_LEN]      (1169) 进程名（16字节）       |
+----------------------------------------------------------------+
| [PI 锁与互斥]                                                  |
|   raw_spinlock_t pi_lock        (1227) 优先级继承保护锁       |
|   struct rb_root_cached pi_waiters(1233) PI 等待者红黑树      |
|   struct task_struct *pi_top_task(1235) 最高优先级等待者      |
+----------------------------------------------------------------+
```

### 2.2 on_cpu 与 on_rq 的区别

`kernel/sched/sched.h:99-100`：

```c
#define TASK_ON_RQ_QUEUED   1   // 在运行队列上（等待或运行）
#define TASK_ON_RQ_MIGRATING 2  // 正在 CPU 间迁移
```

```
on_rq = 1 (TASK_ON_RQ_QUEUED)    -> 在运行队列中，等待或正在运行
on_rq = 2 (TASK_ON_RQ_MIGRATING) -> 正在 CPU 间迁移
on_cpu = 1                        -> 当前正在某个 CPU 上执行

一个任务可以 on_rq=1 但 on_cpu=0（排队等待）
一个任务可以 on_rq=1 且 on_cpu=1（正在运行）
两者都为 0 -> 睡眠中
```

### 2.3 优先级体系（四层优先级）

```
优先级数值越小 = 优先级越高（内核惯例）

实时优先级：0-99
  rt_priority: 1-99（SCHED_FIFO/SCHED_RR），99 最高
  内核内部 prio: 0-99（= MAX_RT_PRIO-1 - rt_priority）

普通优先级：100-139
  static_prio: 100-139（对应 nice -20 到 +19）
  公式：static_prio = MAX_RT_PRIO + 20 + nice = 100 + 20 + nice

  nice -20 -> static_prio = 100（最高普通优先级）
  nice   0 -> static_prio = 120（默认）
  nice +19 -> static_prio = 139（最低普通优先级）
```

### 2.4 mm 与 active_mm 的区别

```c
struct mm_struct *mm;          // line 958
struct mm_struct *active_mm;   // line 959
```

- **用户进程**：`mm != NULL`，`active_mm == mm`
- **内核线程**：`mm == NULL`，`active_mm` 借用前一个进程的 mm（懒惰 TLB 优化，避免不必要的 TLB flush）

---

## 3. 进程状态机

### 3.1 状态定义

`include/linux/sched.h:107-127`：

```c
#define TASK_RUNNING            0x00000000  // 运行或就绪（在 rq 上）
#define TASK_INTERRUPTIBLE      0x00000001  // 可中断睡眠（等待事件）
#define TASK_UNINTERRUPTIBLE    0x00000002  // 不可中断睡眠（I/O 等待）
#define __TASK_STOPPED          0x00000004  // 被 SIGSTOP 暂停
#define __TASK_TRACED           0x00000008  // 被 ptrace 跟踪
#define EXIT_DEAD               0x00000010  // 正在彻底消亡
#define EXIT_ZOMBIE             0x00000020  // 僵尸状态（等待父进程 wait）
#define TASK_PARKED             0x00000040  // kthread 停泊
#define TASK_DEAD               0x00000080  // 即将释放
#define TASK_WAKEKILL           0x00000100  // 收到致命信号时唤醒
#define TASK_WAKING             0x00000200  // 正在被唤醒（SMP 优化）
#define TASK_NOLOAD             0x00000400  // 不计入系统负载
#define TASK_NEW                0x00000800  // 刚创建，尚未加入调度
#define TASK_FREEZABLE          0x00002000  // 可被冻结（电源管理）
#define TASK_FROZEN             0x00008000  // 已被冻结
```

### 3.2 完整状态转换图

```
                     fork()
                       |
                       v
                  [TASK_NEW]
                  (新创建，
               未加入调度队列)
                       |
             wake_up_new_task()
                       |
                       v
+--------------------------------------------------------------+
|                   TASK_RUNNING                               |
|     (包含两种子状态："运行中" 和 "就绪/排队中")             |
|                                                              |
|   [就绪] ----schedule()----> [运行中]                       |
|     ^                           |                           |
|     +------ 时间片到期/被抢占 --+                           |
+----------+------------------------------------------+-------+
           |                                          |
     等待事件/资源                              exit() 调用
           |                                          |
           v                                          v
    +------------------+                       [EXIT_ZOMBIE]
    | TASK_INTERRUPTIBLE|                       父进程 wait()
    | (S 状态，可中断) |                             |
    +--------+---------+                             v
             |                                  [EXIT_DEAD]
    信号唤醒 | 等待事件完成                          |
    wake_up()|                                       v
             v                                task_struct 释放
    +------------------+
    | TASK_UNINTERRUPR |      SIGSTOP/ptrace
    | IBLE (D 状态)   +----- -----> [__TASK_STOPPED]
    +--------+---------+                  |
             |                       SIGCONT
             | 事件完成                   |
             +---------------------------->
                   TASK_RUNNING（就绪）
```

### 3.3 D 状态的特殊性

`ps` 中显示为 `D` 的进程处于不可中断睡眠：

1. 无法被任何信号（包括 SIGKILL）唤醒
2. 通常在等待磁盘 I/O 或内核锁
3. 长时间 D 状态说明内核或存储子系统有问题

`TASK_KILLABLE`（`include/linux/sched.h:137`）是对 D 状态的改进，允许 SIGKILL 打断：

```c
#define TASK_KILLABLE  (TASK_WAKEKILL | TASK_UNINTERRUPTIBLE)
```

### 3.4 TASK_WAKING 的 SMP 意义

当一个任务被唤醒时，`TASK_WAKING` 是一个中间状态，防止 SMP 竞争：在选定目标 CPU 并将任务加入其运行队列之前，这个状态防止同一任务被唤醒两次。

---

## 4. 进程生命周期：fork 到 exec 到 exit

### 4.1 fork 路径概览

```
用户空间：                    内核空间：
fork() / clone()
       |
       v (系统调用)
  sys_clone3() / sys_fork()
       |
       v
  kernel_clone()    (kernel/fork.c)
       |
       +---> copy_process()    (kernel/fork.c:1964)
       |         |
       |         +---> dup_task_struct()   (kernel/fork.c:909)
       |         |         +-- alloc_task_struct_node()
       |         |         +-- arch_dup_task_struct()  (物理复制)
       |         |         +-- alloc_thread_stack_node()
       |         |
       |         +---> copy_mm()       (共享或复制 mm_struct)
       |         +---> copy_files()    (共享或复制文件表)
       |         +---> copy_fs()       (共享或复制文件系统信息)
       |         +---> copy_sighand()  (共享或复制信号处理表)
       |         +---> copy_signal()   (共享或复制信号结构)
       |         +---> copy_thread()   (架构相关：设置返回点)
       |
       +---> wake_up_new_task()  (唤醒新进程，加入 rq)
```

### 4.2 dup_task_struct 详解

`kernel/fork.c:909`：

```c
static struct task_struct *dup_task_struct(struct task_struct *orig, int node)
{
    struct task_struct *tsk;

    // 从 NUMA 感知的 slab 缓存分配新 task_struct
    tsk = alloc_task_struct_node(node);   // line 916

    // 物理复制整个 task_struct（arch 相关，通常是 memcpy）
    err = arch_dup_task_struct(tsk, orig); // line 920

    // 分配新的内核栈（默认 16KB，若 VMAP_STACK 则通过 vmalloc）
    err = alloc_thread_stack_node(tsk, node); // line 924

    // 设置引用计数
    // rcu_users=2: 用户空间可见 + 调度器各持一份
    refcount_set(&tsk->rcu_users, 2);  // line 964
    refcount_set(&tsk->usage, 1);      // line 966

    // 生成新的栈金丝雀（防止栈溢出攻击）
    tsk->stack_canary = get_random_canary(); // line 954
}
```

**为什么 rcu_users=2？**

一份给"用户空间可见的生命周期"（进程表中可见），一份给"调度器持有"。当进程退出时，先减少 rcu_users，最终降到 0 时触发 RCU 回调释放内存。

**VMAP_STACK 的意义**：

当内核栈通过 `vmalloc` 分配（而非固定物理页）时，栈下方会有一个不可访问的 guard page。栈溢出时会触发页错误而非静默损坏相邻内存，大幅提高安全性。

### 4.3 copy_process 关键步骤

`kernel/fork.c:1964`：

```c
__latent_entropy struct task_struct *copy_process(
    struct pid *pid, int trace, int node,
    struct kernel_clone_args *args)
{
    // 1. 参数合法性检查（flags 组合约束）
    //    CLONE_THREAD 要求 CLONE_SIGHAND（线程必须共享信号处理）
    if ((clone_flags & CLONE_THREAD) && !(clone_flags & CLONE_SIGHAND))
        return ERR_PTR(-EINVAL);
    //    CLONE_SIGHAND 要求 CLONE_VM（共享信号处理要求共享地址空间）
    if ((clone_flags & CLONE_SIGHAND) && !(clone_flags & CLONE_VM))
        return ERR_PTR(-EINVAL);

    // 2. 延迟信号处理（fork 期间的多进程信号需要延后投递）
    spin_lock_irq(&current->sighand->siglock);
    hlist_add_head(&delayed.node, &current->signal->multiprocess);

    // 3. 调用 dup_task_struct 复制 task_struct（line 2050）
    p = dup_task_struct(current, node);

    // 4. 初始化调度参数
    //    重置 vruntime，继承父进程调度策略和优先级

    // 5. 按 flags 复制各子系统
    //    copy_mm() 处理 COW（Copy-On-Write）写时复制
    //    copy_files() dup 文件描述符表或共享
    //    copy_sighand() 复制或共享信号处理器

    // 6. 分配 PID
    pid = alloc_pid(p->nsproxy->pid_ns_for_children, ...);

    // 7. 设置 TASK_NEW 状态（暂不允许调度）
    p->__state = TASK_NEW;
}
```

**COW（写时复制）机制**：

`copy_mm()` 并不真正复制物理页，而是让父子进程共享同一组物理页，并将所有可写页标记为只读（修改 PTE 的写保护位）。当任何一方尝试写入时，触发缺页异常，内核此时才复制该页（"写时复制"）。

这使得 `fork()` 后立即执行 `exec()` 的场景（shell 常见用法）几乎零开销——地址空间被 exec 替换，从未真正复制。

### 4.4 exec 路径

```
execve() 系统调用
    |
    v
do_execveat_common()   (fs/exec.c)
    |
    +---> open_exec()          打开可执行文件
    +---> bprm_execve()
    |         |
    |         +---> begin_new_exec()   重置信号处理器、清理线程
    |         +---> search_binary_handler()
    |                   |
    |                   +---> load_elf_binary()  (fs/binfmt_elf.c)
    |                   |         +-- elf_map()        映射代码段
    |                   |         +-- setup_arg_pages() 建立栈
    |                   |         +-- start_thread()   设置入口点
    |                   |
    |                   +---> load_script()   (脚本解释器)
    |
    +-- 返回用户空间（从新的 entry point 开始执行）
```

exec 的关键特性：

1. **不创建新进程**：PID 不变，只是替换地址空间
2. **信号重置**：自定义信号处理器被重置为默认，SIG_IGN 保留
3. **文件描述符**：带 `FD_CLOEXEC` 标志的 fd 被关闭
4. **线程**：调用 exec 的线程成为唯一线程（其他线程被隐式终止）

### 4.5 进程退出：do_exit

`kernel/exit.c:896`：

```c
void __noreturn do_exit(long code)
{
    struct task_struct *tsk = current;

    // 1. 通知调试器（ptrace）进程即将退出
    ptrace_event(PTRACE_EVENT_EXIT, code);

    // 2. 设置 PF_EXITING 标志，阻止新信号（line 918）
    exit_signals(tsk);

    // 3. 检查是否是线程组最后一个线程
    group_dead = atomic_dec_and_test(&tsk->signal->live);

    // 4. 释放各子系统资源（顺序非常重要！）
    exit_mm();         // 引用计数减 1，最后一个时释放 mm（line 964）
    exit_sem(tsk);     // 释放 SysV 信号量（line 969）
    exit_shm(tsk);     // 释放 SysV 共享内存（line 970）
    exit_files(tsk);   // 关闭所有文件描述符（line 971）
    exit_fs(tsk);      // 释放文件系统引用（line 972）

    // 5. 通知父进程（发送 SIGCHLD，进入 zombie）（line 988）
    exit_notify(tsk, group_dead);

    // 6. 调度出去（永远不回来）
    do_task_dead();
}
```

### 4.6 exit_notify 与 Zombie 状态

`kernel/exit.c:736`：

```c
static void exit_notify(struct task_struct *tsk, int group_dead)
{
    write_lock_irq(&tasklist_lock);

    // 将孤儿子进程移交给 init 或 subreaper
    forget_original_parent(tsk, &dead);

    // 关键步骤：进入 ZOMBIE 状态（line 748）
    tsk->exit_state = EXIT_ZOMBIE;

    // 通知父进程（发送 SIGCHLD）
    autoreap = do_notify_parent(tsk, tsk->exit_signal);

    // 如果父进程忽略 SIGCHLD 或设置了 SA_NOCLDWAIT，
    // 直接转为 EXIT_DEAD（自动回收，跳过 zombie）
    if (autoreap) {
        tsk->exit_state = EXIT_DEAD;
        list_add(&tsk->ptrace_entry, &dead);
    }

    write_unlock_irq(&tasklist_lock);

    // 释放 EXIT_DEAD 的任务
    list_for_each_entry_safe(p, n, &dead, ptrace_entry) {
        list_del_init(&p->ptrace_entry);
        release_task(p);
    }
}
```

**Zombie 状态的存在意义**：

保留 `task_struct`（特别是 `pid` 和 `exit_code`），使父进程能通过 `wait()` 获取子进程的退出状态。一旦父进程调用 `wait()`，内核将其变为 `EXIT_DEAD` 并最终释放。

**Zombie 进程泄漏**：父进程不调用 `wait()` 且不退出，zombie 会累积占用 PID 资源（Linux 默认最大 PID 数：32768）。解决方案：让父进程忽略 `SIGCHLD` 或设置 `SA_NOCLDWAIT`。

### 4.7 生命周期完整图

```
fork()
  |
  +-> dup_task_struct()      <- 分配 task_struct 和内核栈
  +-> copy_process()         <- 初始化所有字段（TASK_NEW）
  +-> wake_up_new_task()     <- TASK_RUNNING，加入 rq

exec()
  |
  +-> begin_new_exec()       <- 清理旧地址空间
  +-> load_elf_binary()      <- 映射新代码/数据段
  +-> start_thread()         <- 设置新 PC/SP，返回用户空间

exit()
  |
  +-> exit_signals()         <- PF_EXITING
  +-> exit_mm/files/fs()     <- 资源回收
  +-> EXIT_ZOMBIE            <- 等父进程 wait()
  +-> EXIT_DEAD              <- 父进程已 wait
  +-> release_task()         <- 释放 task_struct（RCU）
```

---

## 5. 调度器总体架构

### 5.1 调度类层次

Linux 调度器使用**多类调度器（Multi-class Scheduler）**架构，不同调度策略由不同的调度类实现，优先级严格有序：

```
调度类优先级（从高到低）：

+------------------------------------------------------------+
|  stop_sched_class     最高优先级                           |
|  用途：CPU 热插拔、RCU 等内核 stop-machine 操作            |
|  策略：N/A（内核内部）                                     |
+------------------------------------------------------------+
|  dl_sched_class       Deadline 调度                        |
|  用途：实时音视频、工业控制等时限敏感任务                   |
|  策略：SCHED_DEADLINE                                      |
|  算法：EDF（Earliest Deadline First，最早截止优先）         |
+------------------------------------------------------------+
|  rt_sched_class       实时调度                             |
|  用途：硬实时任务                                          |
|  策略：SCHED_FIFO、SCHED_RR                                |
|  算法：优先级位图 O(1)                                     |
+------------------------------------------------------------+
|  fair_sched_class     公平调度（CFS）                      |
|  用途：普通用户进程（绝大多数）                             |
|  策略：SCHED_NORMAL、SCHED_BATCH、SCHED_IDLE               |
|  算法：EEVDF（基于红黑树）                                 |
+------------------------------------------------------------+
|  idle_sched_class     空闲调度                             |
|  用途：CPU 空闲时运行（swapper/0）                         |
|  策略：内部使用                                            |
+------------------------------------------------------------+
```

声明于 `kernel/sched/sched.h:2715-2719`：

```c
extern const struct sched_class stop_sched_class;
extern const struct sched_class dl_sched_class;
extern const struct sched_class rt_sched_class;
extern const struct sched_class fair_sched_class;
extern const struct sched_class idle_sched_class;
```

内核通过 linker script 将这些类连续排列在内存中，`for_each_active_class` 宏通过指针算术遍历，避免了链表的间接寻址开销——这是一个典型的"以布局优化性能"的内核技巧。

### 5.2 sched_class 接口

`kernel/sched/sched.h:2497`：

```c
struct sched_class {
    // 将任务加入运行队列（line 2511）
    void (*enqueue_task)(struct rq *rq, struct task_struct *p, int flags);

    // 将任务移出运行队列（line 2519）
    bool (*dequeue_task)(struct rq *rq, struct task_struct *p, int flags);

    // 选择下一个要运行的任务（核心接口）（line 2547）
    struct task_struct *(*pick_task)(struct rq *rq, struct rq_flags *rf);
    struct task_struct *(*pick_next_task)(struct rq *rq,
                    struct task_struct *prev, struct rq_flags *rf);

    // 当前任务放弃 CPU（line 2564）
    void (*put_prev_task)(struct rq *rq, struct task_struct *p,
                          struct task_struct *next);
    void (*set_next_task)(struct rq *rq, struct task_struct *p, bool first);

    // 负载均衡（line 2542）
    int  (*balance)(struct rq *rq, struct task_struct *prev, struct rq_flags *rf);
    int  (*select_task_rq)(struct task_struct *p, int task_cpu, int flags);

    // 唤醒抢占检查（line 2537）
    void (*wakeup_preempt)(struct rq *rq, struct task_struct *p, int flags);

    // 时钟 tick（周期性统计和抢占检查）（line 2605）
    void (*task_tick)(struct rq *rq, struct task_struct *p, int queued);

    // 任务创建时的初始化（line 2609）
    void (*task_fork)(struct task_struct *p);

    // 优先级变更通知（line 2623）
    void (*prio_changed)(struct rq *this_rq, struct task_struct *task, u64 oldprio);

    // 更新当前任务的运行统计（line 2642）
    void (*update_curr)(struct rq *rq);
};
```

这种面向对象的设计使得添加新调度类变得容易，同时保持调度器核心（`schedule()`、`pick_next_task()`）与具体调度算法解耦。

---

## 6. 运行队列 rq 结构体

### 6.1 rq 的地位

每个 CPU 拥有一个独立的 `struct rq`（运行队列），定义于 `kernel/sched/sched.h:1121`。rq 是调度器的核心数据结构，所有调度决策都基于 rq 进行：

```c
DEFINE_PER_CPU_SHARED_ALIGNED(struct rq, runqueues);  // core.c:126
```

每 CPU 一个 rq 是 Linux 2.6 的重大设计决策，消除了全局运行队列的锁竞争。代价是需要负载均衡算法在各 CPU 间移动任务。

### 6.2 rq 关键字段

```
struct rq（kernel/sched/sched.h:1121）
+------------------------------------------------------------------+
| [热路径字段（cache line 对齐）]                                   |
|   unsigned int nr_running     (1130) 可运行任务总数               |
|   unsigned long cpu_capacity  (1136) CPU 算力（异构 SMP 用）      |
|   struct task_struct *curr    (1143) 当前运行的任务               |
|   struct task_struct *idle    (1146) idle 任务（swapper）         |
+------------------------------------------------------------------+
| [锁与计数]                                                        |
|   u64 nr_switches  (1153)  上下文切换总次数                       |
|   raw_spinlock_t __lock (1156)  rq 自旋锁（raw，不可睡眠）        |
+------------------------------------------------------------------+
| [三个子运行队列]                                                   |
|   struct cfs_rq cfs   (1173)  CFS 运行队列（红黑树）              |
|   struct rt_rq  rt    (1174)  RT 运行队列（优先级位图）           |
|   struct dl_rq  dl    (1175)  DL 运行队列（红黑树）               |
+------------------------------------------------------------------+
| [时钟（三种精度）]                                                 |
|   u64 clock         (1212)  rq 挂钟时间（含所有时间）             |
|   u64 clock_task    (1210)  任务时钟（不含 IRQ 时间）             |
|   u64 clock_pelt    (1211)  PELT 时钟                            |
+------------------------------------------------------------------+
| [调度域]                                                          |
|   struct root_domain *rd    (1230) 根域（NUMA 感知）              |
|   struct sched_domain *sd   (1231) 调度域链表（CPU 拓扑描述）     |
+------------------------------------------------------------------+
| [PELT 负载追踪]                                                   |
|   struct sched_avg avg_rt   (1251) RT 任务平均负载                |
|   struct sched_avg avg_dl   (1252) DL 任务平均负载                |
+------------------------------------------------------------------+
| [idle 统计]                                                       |
|   u64 idle_stamp    (1259) 最后一次进入 idle 的时间               |
|   u64 avg_idle      (1260) idle 时长指数加权移动平均              |
+------------------------------------------------------------------+
```

### 6.3 rq 锁的设计考量

`rq->__lock`（`kernel/sched/sched.h:1156`）使用 `raw_spinlock_t`，即使在 PREEMPT_RT 内核下也不会被转换为可睡眠的 rtmutex。

原因：**调度器本身不能被调度**（否则死锁）。

**锁序约定**：同时锁多个 rq 时，必须按照 `&runqueue` 地址升序加锁。这是内核中防止锁顺序死锁的标准技术。

### 6.4 root_domain 结构

`kernel/sched/sched.h:987`：

```c
struct root_domain {
    atomic_t    refcount;
    cpumask_var_t span;        // 该根域覆盖的 CPU 集合
    cpumask_var_t online;      // 在线的 CPU
    bool        overloaded;    // 是否有 CPU 过载（有多个可运行任务）
    bool        overutilized;  // 是否有 CPU 过度利用（EAS 触发条件）
    cpumask_var_t rto_mask;    // 有 RT 过载的 CPU（用于 RT 负载均衡）
    struct cpupri cpupri;      // 每 CPU 的 RT 优先级缓存（快速找目标）
    struct perf_domain *pd;    // 能效域（EAS 用）
};
```

每个独立的 cpuset 创建一个 root_domain，使调度域的负载均衡局限在该 cpuset 内。

---

## 7. CFS 完全公平调度器

### 7.1 设计哲学

CFS（Completely Fair Scheduler）由 Ingo Molnar 于 2007 年引入（Linux 2.6.23），基于一个核心思想：**模拟理想的多任务处理器（Ideal Multi-Tasking Processor，IMP）**。

在 IMP 中，n 个相等权重的进程以 1/n 的速率同时获得 CPU。CFS 通过追踪每个进程的"虚拟运行时间"（vruntime）来模拟这一行为——始终运行 vruntime 最小的进程，使每个进程的实际 CPU 时间比例接近其权重比例。

**为什么不用固定时间片（O(1)调度器）？**

O(1) 调度器（Linux 2.6.0-2.6.22）的缺点：
- 交互性启发式检测复杂且容易出错
- nice 值的效果非线性（nice -1 在不同负载下效果差异大）
- 复杂的优先级 boost/decay 机制难以维护

CFS 的优点：
- 简单一致：vruntime 是唯一调度度量
- nice 值有精确的语义（相邻 nice 值的 CPU 时间比约为 1:1.25）
- 自然支持组调度（cgroup cpu）

### 7.2 sched_entity 结构

`include/linux/sched.h:575`：

```c
struct sched_entity {
    struct load_weight    load;           // 负载权重（由 nice 值决定）
    struct rb_node        run_node;       // 红黑树节点
    u64                   deadline;       // EEVDF 截止时间
    u64                   min_vruntime;   // 入队时的 vruntime 快照
    u64                   min_slice;      // 红黑树增强字段（子树最小 slice）

    u64                   exec_start;     // 最近一次开始执行的时间
    u64                   sum_exec_runtime; // 累计实际执行时间（纳秒）
    u64                   vruntime;       // 虚拟运行时间（调度的关键！）
    s64                   vlag;           // 虚拟滞后（EEVDF 额外字段）
    u64                   vprot;          // 受保护的截止时间（防极端情况）
    u64                   slice;          // 时间片长度（纳秒）

    // 组调度支持（CONFIG_FAIR_GROUP_SCHED）
    int                   depth;          // 在调度组层次中的深度
    struct sched_entity  *parent;         // 父调度实体（指向所属 cgroup 的 se）
    struct cfs_rq        *cfs_rq;         // 所在的 cfs_rq
    struct cfs_rq        *my_q;           // 如果是组实体，拥有此 cfs_rq

    struct sched_avg      avg;            // PELT 负载追踪（见 7.9 节）
};
```

### 7.3 nice 值到权重的映射

`kernel/sched/core.c:10294`：

```c
const int sched_prio_to_weight[40] = {
 /* -20 */  88761,  71755,  56483,  46273,  36291,
 /* -15 */  29154,  23254,  18705,  14949,  11916,
 /* -10 */   9548,   7620,   6100,   4904,   3906,
 /*  -5 */   3121,   2501,   1991,   1586,   1277,
 /*   0 */   1024,    820,    655,    526,    423,
 /*   5 */    335,    272,    215,    172,    137,
 /*  10 */    110,     87,     70,     56,     45,
 /*  15 */     36,     29,     23,     18,     15,
};
```

关键特性：相邻 nice 值之间的权重比约为 **1.25**（即约 10% 的 CPU 时间差）：

```
nice  0  权重 = 1024
nice  1  权重 =  820     1024/820  ≈ 1.249
nice -1  权重 = 1277     1277/1024 ≈ 1.247
nice +19 权重 =   15
nice -20 权重 = 88761    88761/15  ≈ 5917 倍

两个 nice=0 进程 1:1 共享 CPU
nice=0 vs nice=1: 1024/(1024+820) ≈ 55.4% vs 44.6%
nice=0 vs nice=5: 1024/(1024+335) ≈ 75.3% vs 24.7%
```

还有对应的逆权重表（`sched_prio_to_wmult`，`core.c:10312`），预计算 `2^32/weight` 值，将除法转为乘法，提高计算效率。

### 7.4 vruntime 计算

`kernel/sched/fair.c:290`（calc_delta_fair）：

```c
// 将实际执行时间 delta 转换为虚拟时间
// delta_vruntime = delta_exec * (NICE_0_WEIGHT / weight)
// 权重越高（nice 越低），vruntime 增加越慢 -> 获得更多 CPU
static inline u64 calc_delta_fair(u64 delta, struct sched_entity *se)
{
    if (unlikely(se->load.weight != NICE_0_LOAD))
        delta = __calc_delta(delta, NICE_0_LOAD, &se->load);
    return delta;
}
```

实际更新在 `update_curr()`（`kernel/sched/fair.c:1285`）：

```c
static void update_curr(struct cfs_rq *cfs_rq)
{
    struct sched_entity *curr = cfs_rq->curr;
    s64 delta_exec;

    // 计算本次执行的时间差（纳秒）
    delta_exec = update_se(rq, curr);

    // vruntime += delta_exec * (NICE_0_LOAD / weight)
    // 权重大（nice 低）-> 除数大 -> vruntime 增长慢 -> 保持在队列左侧
    curr->vruntime += calc_delta_fair(delta_exec, curr);

    // EEVDF：检查是否超过 deadline，若是则设 TIF_NEED_RESCHED
    resched = update_deadline(cfs_rq, curr);

    // CFS bandwidth 控制（cpu.max cgroup 限制）
    account_cfs_rq_runtime(cfs_rq, delta_exec);

    if (resched || !protect_slice(curr))
        resched_curr_lazy(rq);   // 设置 TIF_NEED_RESCHED（懒惰方式）
}
```

**为什么用 vruntime 而不是 CPU 时间？**

vruntime 是"公平意义上的时间"：权重高的进程 vruntime 增长慢，相当于在"公平时钟"下走得更慢，从而获得更多真实 CPU 时间。这将复杂的公平性保证归结为一个简单数值的比较。

### 7.5 EEVDF（Earliest Eligible Virtual Deadline First）

Linux 6.6 引入 EEVDF 替代纯 vruntime 排序的 CFS。EEVDF 为每个调度实体维护一个 deadline：

```
EEVDF 核心公式：
deadline = vruntime + slice / weight * NICE_0_WEIGHT

调度规则：
  1. 只有"eligible（符合资格）"的实体才能被选中
     eligible 条件：lag >= 0（实际获得的服务不多于应获得的）
  2. 在 eligible 的实体中，选 deadline 最小的

lag 的含义：
  lag = 理论应获得的虚拟时间 - 实际 vruntime
  lag > 0: 欠债了（应获得更多但没有）-> eligible
  lag < 0: 超前了（获得太多了）-> not eligible
```

EEVDF 解决了 CFS 的一个问题：高权重任务从睡眠唤醒后，因为 vruntime 小，会激进抢占其他任务，破坏公平性。EEVDF 通过 eligibility 检查限制这种行为。

### 7.6 cfs_rq 结构

`kernel/sched/sched.h:678`：

```c
struct cfs_rq {
    struct load_weight  load;           // 队列总权重
    unsigned int        nr_queued;      // 队列中任务数（含组内层次）
    unsigned int        h_nr_runnable;  // 实际可运行任务数（含组内）

    s64                 sum_w_vruntime; // 加权 vruntime 之和
    u64                 sum_weight;     // 权重之和
    u64                 zero_vruntime;  // vruntime 基准值（减少溢出）

    struct rb_root_cached tasks_timeline; // 红黑树（键：deadline）
                                          // cached: 缓存最左节点

    struct sched_entity *curr;          // 当前运行的调度实体
    struct sched_entity *next;          // 下一个候选（set_next_buddy）

    struct sched_avg    avg;            // PELT 平均负载

    // 组调度字段（CONFIG_FAIR_GROUP_SCHED）
    unsigned long       h_load;         // 层次化负载（用于 SMP 均衡）
    struct rq          *rq;             // 所属 rq
    struct list_head    leaf_cfs_rq_list; // 在 rq->leaf_cfs_rq_list 中的节点
    struct task_group  *tg;             // 所属任务组

    // CFS bandwidth（CONFIG_CFS_BANDWIDTH）
    int                 runtime_enabled;    // 带宽限制是否启用
    s64                 runtime_remaining;  // 剩余配额（纳秒）
    bool                throttled;          // 是否已被限流
    struct list_head    throttled_list;     // 全局限流队列链表
};
```

### 7.7 红黑树插入与选取

**插入（enqueue）**：`kernel/sched/fair.c:914`

```c
static void __enqueue_entity(struct cfs_rq *cfs_rq, struct sched_entity *se)
{
    // 更新加权 vruntime 之和（用于计算平均 vruntime）
    sum_w_vruntime_add(cfs_rq, se);
    se->min_vruntime = se->vruntime;
    se->min_slice = se->slice;

    // 按 deadline 插入红黑树（O(log n)）
    // min_vruntime_cb 是增强红黑树的回调，维护子树最小 vruntime
    // 这允许 O(log n) 找到最左 eligible 节点
    rb_add_augmented_cached(&se->run_node, &cfs_rq->tasks_timeline,
                            __entity_less, &min_vruntime_cb);
}
```

**选取（pick_next_entity）**：`kernel/sched/fair.c:5542`

```c
static struct sched_entity *pick_next_entity(struct rq *rq, struct cfs_rq *cfs_rq)
{
    struct sched_entity *se;

    // pick_eevdf: 在红黑树中找 deadline 最小的 eligible 实体
    // 利用增强红黑树的 min_vruntime 信息高效找到合适节点
    se = pick_eevdf(cfs_rq);

    // sched_delayed: 延迟调度特性（已被标记为睡眠但还在队列中）
    if (se->sched_delayed) {
        dequeue_entities(rq, se, DEQUEUE_SLEEP | DEQUEUE_DELAYED);
        return NULL;
    }
    return se;
}
```

**复杂度分析**：

- 选取最左节点（最小 deadline）：O(1)（通过 `rb_first_cached` 缓存指针）
- 插入和删除：O(log n)
- 对于实际系统（通常 <1000 个任务），log n < 10，开销可接受

### 7.8 pick_next_task_fair

`kernel/sched/fair.c:8982`：

```c
pick_next_task_fair(struct rq *rq, struct task_struct *prev, struct rq_flags *rf)
{
again:
    p = pick_task_fair(rq, rf);     // 选出下一个任务（含 EEVDF 逻辑）
    if (!p)
        goto idle;                   // 队列为空，尝试 work stealing

#ifdef CONFIG_FAIR_GROUP_SCHED
    // 组调度优化：如果新旧任务属于同一 cgroup 的某个层次，
    // 只更新不同的部分（避免遍历整个组层次树）
    if (prev != p) {
        // 找到 se 和 pse（prev 的 se）的最近公共祖先 cfs_rq
        while (!(cfs_rq = is_same_group(se, pse))) {
            int se_depth = se->depth;
            int pse_depth = pse->depth;
            if (se_depth <= pse_depth) {
                put_prev_entity(cfs_rq_of(pse), pse);
                pse = parent_entity(pse);
            }
            if (se_depth >= pse_depth) {
                set_next_entity(cfs_rq_of(se), se, true);
                se = parent_entity(se);
            }
        }
        put_prev_entity(cfs_rq, pse);
        set_next_entity(cfs_rq, se, true);
    }
#endif
    return p;

idle:
    // 队列为空，尝试从其他 CPU 拉取任务（work stealing）
    new_tasks = sched_balance_newidle(rq, rf);
    if (new_tasks > 0) goto again;    // 拉到了，重新选
    return NULL;
}
```

### 7.9 组调度（Task Group）

Linux 通过 cgroup `cpu` 子系统实现组调度。每个任务组有自己的 `cfs_rq` 和代表该组的 `sched_entity`：

```
根 cfs_rq（每个 CPU 一个）
+-- task_se_A (sched_entity for task A)
+-- group_se_G1 (代表 cgroup G1 的 sched_entity)
|       -> G1 的 cfs_rq
|               +-- task_se_B
|               +-- task_se_C
+-- group_se_G2 (代表 cgroup G2 的 sched_entity)
        -> G2 的 cfs_rq
                +-- task_se_D
                +-- task_se_E
```

`kernel/sched/sched.h:474`（task_group 结构）：

```c
struct task_group {
    struct cgroup_subsys_state css;    // cgroup 子系统状态
    struct sched_entity **se;          // 每个 CPU 一个 sched_entity 代表该组
    struct cfs_rq **cfs_rq;            // 每个 CPU 一个 cfs_rq 管理组内任务
    unsigned long  shares;             // 权重（cpu.weight，默认 100）
    atomic_long_t  load_avg;           // 组的平均负载（PELT）
    struct cfs_bandwidth cfs_bandwidth; // 带宽限制（cpu.max）
};
```

**调度时的两级决策**：
1. 在根 cfs_rq 中，按 EEVDF 在任务和组之间选择（组实体的 vruntime 代表整个组）
2. 在选中的组的 cfs_rq 中，再按 EEVDF 选具体任务

这实现了进程组之间的公平性（组级）和组内进程之间的公平性（进程级）。

### 7.10 CFS Bandwidth（cpu.max）

当设置 `cpu.max`（如 `500000 1000000` 表示每 1ms 最多用 0.5ms），CFS 在 CPU 使用超出配额时会 throttle（限流）该 cfs_rq：

```
CFS bandwidth 生命周期：

每个 period（默认 100ms）开始：
  __refill_cfs_bandwidth_runtime()
  cfs_b->runtime = quota     <- 恢复配额

任务执行时（update_curr）：
  account_cfs_rq_runtime()
  cfs_rq->runtime_remaining -= delta_exec

配额耗尽（runtime_remaining < 0）：
  throttle_cfs_rq()
  cfs_rq->throttled = true
  从 leaf_cfs_rq_list 移除
  -> 调度器不再选该 rq 的任务

period 结束（hrtimer 触发）：
  sched_cfs_period_timer()
  __refill_cfs_bandwidth_runtime()
  unthrottle_cfs_rq()    <- 恢复可调度
  重新加入 leaf_cfs_rq_list
```

`kernel/sched/sched.h:447`（cfs_bandwidth 结构）：

```c
struct cfs_bandwidth {
    raw_spinlock_t  lock;
    ktime_t         period;          // 周期（默认 100ms）
    u64             quota;           // 每周期配额（纳秒）
    u64             runtime;         // 当前剩余配额
    u64             burst;           // 突发允许量（cpu.max 第三参数）
    struct hrtimer  period_timer;    // 周期定时器（精确补充配额）
    struct hrtimer  slack_timer;     // 懒惰归还定时器（批量归还提升性能）
    int             nr_periods;      // 统计：周期数
    int             nr_throttled;    // 统计：被限流次数
    u64             throttled_time;  // 统计：被限流的总时间
};
```

**burst 特性**：允许积累未使用的配额（上限为 burst 值），应对短暂峰值。这解决了容器内 99% 延迟抖动问题（周期性 throttle 导致长尾延迟）。

---

## 8. 实时调度：RT 与 Deadline

### 8.1 RT 调度（SCHED_FIFO 和 SCHED_RR）

RT 调度使用优先级位图，实现 O(1) 选取：

`kernel/sched/sched.h:311`：

```c
struct rt_prio_array {
    DECLARE_BITMAP(bitmap, MAX_RT_PRIO+1);  // 100 位的位图（1 位保留）
    struct list_head queue[MAX_RT_PRIO];    // 每个优先级一个 FIFO 链表
};
```

**选取算法**：`find_first_bit(bitmap, MAX_RT_PRIO)` 找最高置位优先级（O(1)），取对应链表头部任务。

**SCHED_FIFO**：同优先级内先进先出，不会被同优先级任务抢占，只有更高优先级任务才能抢占。无时间片，可能永远运行。

**SCHED_RR**：同优先级内轮转（Round-Robin），有时间片（默认 100ms，可通过 `sched_rr_timeslice_ms` 调整）。

```
RT 优先级示例：

priority 99 -- [task A] [task B]   <- FIFO: A 运行完才轮到 B
priority 98 -- [task C]
priority  1 -- [task D] [task E]   <- RR: D 和 E 轮转（各 100ms）

选择规则：找 bitmap 中最高置位的优先级，取该链表头部任务
```

`struct sched_rt_entity`（`include/linux/sched.h:623`）：

```c
struct sched_rt_entity {
    struct list_head    run_list;       // 同优先级链表节点
    unsigned long       timeout;        // watchdog 超时（防止 RT 任务失控）
    unsigned int        time_slice;     // RR 时间片剩余（纳秒）
    unsigned short      on_rq;          // 是否在 rt_rq 中
} __randomize_layout;
```

### 8.2 RT 带宽限制

为防止 RT 任务饿死普通任务，内核引入 RT 带宽限制：

```
/proc/sys/kernel/sched_rt_period_us  = 1000000 (1秒)
/proc/sys/kernel/sched_rt_runtime_us =  950000 (0.95秒)

-> RT 任务最多使用 95% CPU，剩余 5% 留给 CFS
-> 设置为 -1 表示不限制（实时系统场景）
```

`kernel/sched/sched.h:316`：

```c
struct rt_bandwidth {
    raw_spinlock_t  rt_runtime_lock;
    ktime_t         rt_period;       // 周期（默认 1s）
    u64             rt_runtime;      // 每周期允许的 RT 运行时间
    struct hrtimer  rt_period_timer; // 周期定时器
    unsigned int    rt_period_active; // 定时器是否激活
};
```

### 8.3 SCHED_DEADLINE 与 EDF

`SCHED_DEADLINE` 实现于 Linux 3.14，基于 CBS（Constant Bandwidth Server）和 EDF（Earliest Deadline First）：

```
SCHED_DEADLINE 参数（通过 sched_setattr() 系统调用）：

sched_runtime  -> 每个周期的最大执行时间（WCET，最坏执行时间上界）
sched_period   -> 任务周期
sched_deadline -> 相对截止时间（<= period）

例：音频任务每 10ms 需要 2ms CPU：
  sched_runtime  = 2,000,000 ns (2ms)
  sched_period   = 10,000,000 ns (10ms)
  sched_deadline = 10,000,000 ns (10ms)

CBS 带宽 = runtime / period = 20%
```

`struct sched_dl_entity`（`include/linux/sched.h:644`）：

```c
struct sched_dl_entity {
    struct rb_node  rb_node;         // 在 dl_rq 中按 deadline 排序

    u64  dl_runtime;    // 最大执行时间（WCET）
    u64  dl_deadline;   // 相对截止时间
    u64  dl_period;     // 任务周期
    u64  dl_bw;         // dl_runtime / dl_period（带宽占比，定点数）
    u64  dl_density;    // dl_runtime / dl_deadline（密度）

    s64  runtime;       // 当前周期剩余运行时间（可为负表示超时）
    u64  deadline;      // 当前周期的绝对截止时间

    // 状态位（line 706-715）
    unsigned int dl_throttled     : 1;  // 配额耗尽，等待补充
    unsigned int dl_yielded       : 1;  // 主动放弃 CPU
    unsigned int dl_overrun       : 1;  // 超出配额运行（需要处理）

    struct hrtimer  dl_timer;       // 带宽补充定时器（新周期开始时触发）
    struct hrtimer  inactive_timer; // 0-lag 时刻定时器
};
```

`dl_rq` 按 deadline 组织红黑树（`kernel/sched/sched.h:863`）：

```c
struct dl_rq {
    struct rb_root_cached root;         // 按 deadline 排序的红黑树
    unsigned int          dl_nr_running;
    struct {
        u64  curr;  // 当前运行任务的 deadline
        u64  next;  // 下一个最小 deadline（缓存，用于快速比较）
    } earliest_dl;
    bool   overloaded;                  // 是否有超出 dl_rq 容量的任务
    u64    running_bw;                  // 当前活跃 BW（正在运行的任务）
    u64    this_bw;                     // 该 rq 总 BW（含等待的任务）
};
```

**准入控制（Admission Control）**：

当添加 SCHED_DEADLINE 任务时，内核通过 `sched_dl_overflow()` 检查：
`dl_bw.total_bw + new_task_bw <= dl_bw.bw`（默认 bw = 总 CPU 数 × 0.95）

超出则拒绝（返回 -EBUSY），防止系统过载无法调度其他任务。

### 8.4 优先级继承（Priority Inheritance，PI）

PI 是解决**优先级反转**问题的机制：

```
优先级反转场景：

任务 H（高优先级）等待 mutex（被 L 持有）
任务 M（中优先级）正在运行（不等待 mutex）
任务 L（低优先级）持有 mutex 但等不到 CPU

结果：M 的运行阻塞了 L，间接阻塞了 H
     高优先级 H 反而被低优先级 M 阻塞！

优先级继承解法：
当 H 等待 L 持有的锁时，将 L 的优先级临时提升到 H
-> L 能抢占 M，尽快释放锁给 H
-> 锁释放后，L 的优先级恢复原值
```

内核实现：`include/linux/sched.h:1231-1237`

```c
// task_struct 中的 PI 相关字段：
struct rb_root_cached pi_waiters;      // 等待此任务持有的所有锁的任务集合
struct task_struct   *pi_top_task;     // 其中优先级最高的等待者
struct rt_mutex_waiter *pi_blocked_on; // 此任务正在等待哪个 rt_mutex
```

PI 具有传递性：A 等 B 等 C 等 D，D 的优先级会被提升到 A 的优先级。

**PI 锁**（`raw_spinlock_t pi_lock`，`include/linux/sched.h:1227`）保护所有 PI 相关字段，确保优先级提升操作的原子性。

---

## 9. schedule() 主函数执行路径

### 9.1 schedule 调用时机

```
触发 schedule() 的场景：

1. 进程主动睡眠（自愿让出 CPU）：
   sleep() / wait_event() / mutex_lock()
       -> set_current_state(TASK_INTERRUPTIBLE)
       -> schedule()

2. 时钟 tick 触发抢占（非自愿）：
   timer_interrupt -> scheduler_tick()
       -> entity_tick() -> update_curr() -> 检查是否需要抢占
       -> resched_curr_lazy() -> 设置 TIF_NEED_RESCHED
   从系统调用/中断返回时 -> need_resched() -> schedule()

3. 显式 yield()：进程主动放弃当前时间片
   sys_sched_yield() -> do_sched_yield() -> schedule()

4. 内核抢占（PREEMPT 模式）：
   preempt_enable() -> 若 count 归零且 need_resched -> preempt_schedule()
```

### 9.2 __schedule 核心流程

通过代码搜索（`kernel/sched/core.c`），`__schedule()` 的核心步骤：

```
__schedule(preempt_mode)
    |
    +--1-- 获取当前 CPU 的 rq：rq = cpu_rq(cpu)
    |
    +--2-- 禁用 IRQ 并加锁 rq：rq_lock_irqsave(rq, &rf)
    |
    +--3-- 更新 rq 时钟：update_rq_clock(rq)
    |
    +--4-- 处理 prev 任务（当前任务）：
    |       if (prev->__state && !preempt)
    |           // 主动睡眠：将 prev 移出 rq（deactivate_task）
    |           deactivate_task(rq, prev, DEQUEUE_SLEEP)
    |       else
    |           // 被抢占：留在 rq（put_prev_task 回到队列）
    |
    +--5-- 负载均衡前置（prev_balance）：
    |       // 在释放锁前，尝试从其他 CPU 拉取任务
    |       for_active_class_range(class, prev->class, &idle_class)
    |           class->balance(rq, prev, rf)
    |
    +--6-- 选下一个任务（核心）：
    |       next = pick_next_task(rq, prev, &rf)
    |       // 按优先级遍历调度类：stop > dl > rt > fair > idle
    |
    +--7-- 清除抢占标志：
    |       clear_tsk_need_resched(prev)
    |       clear_preempt_need_resched()
    |
    +--8-- 若 next == prev（没有更好的任务）：
    |       rq_unpin_lock(rq, &rf)
    |       return  // 不切换，直接返回
    |
    +--9-- 更新上下文切换计数并执行切换：
            rq->nr_switches++
            context_switch(rq, prev, next, &rf)
            // context_switch 内部释放 rq lock
            // 执行流切换到 next 的上下文
            // 返回时已在 next 的 CPU 上下文中
```

### 9.3 pick_next_task 调度类遍历

`kernel/sched/core.c:5908`：

```c
static inline struct task_struct *
__pick_next_task(struct rq *rq, struct task_struct *prev, struct rq_flags *rf)
{
    const struct sched_class *class;
    struct task_struct *p;

    // 快速路径优化：若所有任务都是 CFS 任务，直接调用 fair 类
    // 避免检查 stop/dl/rt 类（它们通常为空，浪费时间）
    if (likely(!sched_class_above(prev->sched_class, &fair_sched_class) &&
               rq->nr_running == rq->cfs.h_nr_queued)) {
        p = pick_next_task_fair(rq, prev, rf);
        if (unlikely(p == RETRY_TASK)) goto restart;
        if (!p)
            p = pick_task_idle(rq, rf);
        return p;
    }

restart:
    // 慢路径：从 stop 类开始遍历所有活跃调度类
    // 每次 balance() 可能触发 CPU 间任务迁移
    prev_balance(rq, prev, rf);
    for_each_active_class(class) {           // line 5945
        if (class->pick_next_task) {
            p = class->pick_next_task(rq, prev, rf);
            if (p == RETRY_TASK) goto restart;
            if (p) return p;
        }
    }
    BUG(); // idle 类总有任务（swapper/0）
}
```

### 9.4 时钟 tick 与周期性调度

每个 HZ（默认 250，即每 4ms），硬件定时器触发中断，最终调用 `scheduler_tick()`：

```
scheduler_tick()  (kernel/sched/core.c)
    |
    +-> update_rq_clock(rq)           更新时钟
    +-> curr->sched_class->task_tick() 调用调度类的 tick 处理
    |       (CFS: task_tick_fair)
    |           -> entity_tick(cfs_rq, curr, queued)
    |                   -> update_curr(cfs_rq)      更新 vruntime
    |                   -> update_load_avg()        PELT 负载更新
    |                   -> avg_vruntime()           更新 zero_vruntime
    |                   (若超过 deadline: resched_curr_lazy)
    |
    +-> calc_global_load_tick()       更新全局负载（/proc/loadavg 来源）
```

**NO_HZ（无 tick）模式**：

当 CPU 上只有一个可运行任务时，内核可以关闭定时器（不产生 tick），直到：
- 有新任务唤醒到该 CPU
- 该任务的时间片到期

这在单任务场景下可节省大量定时器中断开销（对嵌入式和服务器都有益）。

---

## 10. 上下文切换

### 10.1 context_switch 总流程

`kernel/sched/core.c:5238`：

```c
static __always_inline struct rq *
context_switch(struct rq *rq, struct task_struct *prev,
               struct task_struct *next, struct rq_flags *rf)
{
    prepare_task_switch(rq, prev, next);  // 通知 perf/tracer 等

    arch_start_context_switch(prev);      // 架构相关准备（paravirt 优化）

    // 第一阶段：切换内存上下文（MM switch）
    if (!next->mm) {                      // next 是内核线程
        // 懒惰 TLB：借用 prev 的 mm，不刷新 TLB（避免昂贵操作）
        enter_lazy_tlb(prev->active_mm, next);
        next->active_mm = prev->active_mm;
        if (prev->mm)                     // prev 是用户进程（增加 mm 引用）
            mmgrab_lazy_tlb(prev->active_mm);
        else
            prev->active_mm = NULL;
    } else {                              // next 是用户进程
        // 切换页表（写 CR3，导致 TLB flush）
        switch_mm_irqs_off(prev->active_mm, next->mm, next);  // line 5277
        lru_gen_use_mm(next->mm);
        if (!prev->mm)                    // prev 是内核线程（延迟 mmdrop）
            rq->prev_mm = prev->active_mm;
    }

    mm_cid_switch_to(prev, next);         // 切换 mm context ID

    prepare_lock_switch(rq, next, rf);    // 在 next 栈上释放 rq->lock

    // 第二阶段：切换寄存器上下文（最核心的汇编）
    // 保存 prev 的 callee-saved 寄存器到其内核栈
    // 恢复 next 的 callee-saved 寄存器（从其内核栈）
    switch_to(prev, next, prev);          // line 5298
    barrier();

    // 执行流现在在 next 的上下文中
    // prev 变量此时指向"刚被换出的那个任务"（在 next 视角）
    return finish_task_switch(prev);
}
```

### 10.2 switch_to 汇编（x86 示意）

```asm
/* arch/x86/kernel/process_64.c 中的 __switch_to_asm */
ENTRY(__switch_to_asm)
    // 保存 prev 的 callee-saved 寄存器到其内核栈
    pushq  %rbp
    pushq  %rbx
    pushq  %r12
    pushq  %r13
    pushq  %r14
    pushq  %r15

    // 保存当前栈指针到 prev->thread.sp
    movq   %rsp, TASK_THREAD_SP(%rdi)   // %rdi = prev

    // 加载 next 的栈指针（切换内核栈！）
    movq   TASK_THREAD_SP(%rsi), %rsp   // %rsi = next

    // 恢复 next 的 callee-saved 寄存器
    popq   %r15
    popq   %r14
    popq   %r13
    popq   %r12
    popq   %rbx
    popq   %rbp

    // 返回（返回地址是 next 上次被切换出去时的返回地址）
    ret

// 对于新创建的进程，其内核栈被预设为：
// 返回地址 -> ret_from_fork()
// 这样新进程第一次被调度时，从 ret_from_fork 开始执行
```

### 10.3 上下文切换的代价分析

```
直接代价：
  - 保存/恢复寄存器：~10-50 ns
  - TLB flush（切换 mm 时）：~200-500 ns（取决于 TLB 大小）
  - 写 CR3（x86 页表切换）：~50-100 ns

间接代价（通常更大）：
  - Cache cold miss：新任务的数据不在 L1/L2 cache
  - 分支预测器状态丢失（内核有 IBT 等缓解措施）
  - TLB miss 增加（新的地址空间）

优化手段：
  - 内核线程切换：不切换 CR3（mm 相同，TLB 复用）
  - PCID（Process Context Identifier）：允许同时保留多个进程的 TLB 条目
  - 懒惰 TLB（lazy TLB）：内核线程借用用户进程 mm，避免 TLB flush
```

`kernel/sched/core.c:5339`中可以看到上下文切换计数：

```c
unsigned long long nr_context_switches_cpu(int cpu)
{
    return cpu_rq(cpu)->nr_switches;
}
```

### 10.4 内核线程的 MM 切换优化

当调度序列为 kernel -> kernel（两个内核线程）：
- 不写 CR3，不刷 TLB
- next->active_mm = prev->active_mm（借用）

当调度序列为 user -> kernel（用户进程到内核线程）：
- 不切换 CR3！内核地址空间是所有进程共享的
- 内核线程借用前一个用户进程的 mm
- 节省了一次 TLB flush

当调度序列为 kernel -> user（内核线程到用户进程）：
- 必须切换 CR3
- `mmdrop_lazy_tlb()` 在 `finish_task_switch()` 中释放借用的 mm

### 10.5 FPU 惰性保存（Lazy FPU Save）

现代内核默认对 FPU/SSE/AVX 状态使用惰性保存：

```
传统方式（积极保存）：
  每次上下文切换 -> 无论是否使用 FPU 都保存/恢复（开销大）

惰性方式（现代内核）：
  上下文切换时：
    清除 CR0.TS 位 -> FPU 访问触发 #NM 异常（Device Not Available）

  当 next 首次访问 FPU 时：
    触发 #NM 异常 -> kernel_fpu_begin()
    -> fpu_swap_kvm_fpu()
    -> restore_fpu_regs()  从 next 的 fpu state 区域恢复

  延迟保存 prev 的 FPU 状态（可能在下次 prev 需要运行时才真正保存）

优点：对于不使用 FPU 的任务（如纯 I/O 任务），切换完全跳过 FPU 操作
缺点：需要额外的异常处理路径

Linux 还支持：
  XSAVE/XRSTOR 指令（AMD64）：高效保存/恢复 CPU 扩展状态
  XSAVEC：压缩版，只保存修改过的组件（节省内存和时间）
```

---

## 11. 抢占机制

### 11.1 need_resched 与 preempt_count

Linux 使用两个关键机制控制抢占：

**TIF_NEED_RESCHED 标志**（存在于 `thread_info.flags`）：

```c
// 设置（需要重新调度）
set_tsk_need_resched(p)      // 设置 TIF_NEED_RESCHED 位（本 CPU）
resched_curr(rq)             // 若是其他 CPU，发 IPI

// 清除
clear_tsk_need_resched(prev) // 在 __schedule() 中清除

// 检查
need_resched()               // 检查 current 是否需要被调度出去
```

**preempt_count**（每 CPU 变量，定义在 `thread_info`）：

```
preempt_count 字段布局（32位）：

[31:20] NMI_MASK      = 1 位     非屏蔽中断计数
[19:16] HARDIRQ_MASK  = 4 位     硬件中断深度（0-15）
[15:8]  SOFTIRQ_MASK  = 8 位     软中断深度（0-255）
[7:0]   PREEMPT_MASK  = 8 位     禁用抢占深度（0-255）

只有当 preempt_count == 0 时，才允许内核抢占
in_interrupt()   = HARDIRQ_MASK | SOFTIRQ_MASK | NMI_MASK != 0
in_softirq()     = SOFTIRQ_MASK != 0
preemptible()    = preempt_count == 0 && !irqs_disabled()
```

典型场景：

```c
// 禁用抢占（计数 +1）
preempt_disable()
    -> preempt_count_inc()
    -> current_thread_info()->preempt_count++

// 启用抢占（计数 -1，若变为 0 且 need_resched，触发调度）
preempt_enable()
    -> preempt_count_dec_and_test()
    -> if (count == 0 && need_resched())
           preempt_schedule()
```

### 11.2 抢占模式

Linux 支持多种抢占模式（编译时配置）：

```
PREEMPT_NONE（服务器默认，CONFIG_PREEMPT_NONE）
  原理：只在系统调用/中断返回时检查重新调度
  优点：最低开销，最高吞吐量
  缺点：内核代码执行期间不可被抢占，最坏延迟可能数毫秒
  适用：批处理服务器、HPC

PREEMPT_VOLUNTARY（CONFIG_PREEMPT_VOLUNTARY）
  原理：在显式抢占点（cond_resched()）检查
  优点：在长内核路径中有抢占机会，延迟较低
  适用：桌面系统的旧有选择

PREEMPT（完全抢占，CONFIG_PREEMPT）
  原理：持有 spinlock 除外，随时可被抢占
  优点：较低延迟（通常 <1ms）
  适用：桌面、交互式系统、嵌入式

PREEMPT_RT（实时抢占，CONFIG_PREEMPT_RT）
  原理：将大多数 spinlock 转为可睡眠的 rtmutex
         中断处理程序在线程上下文中运行
  优点：极低延迟（<100us），确定性高
  适用：工业控制、音频处理、实时系统
```

### 11.3 从中断返回时的抢占检查

```
硬件中断处理流程（CONFIG_PREEMPT）：

IRQ -> 架构相关入口
    -> irq_enter()      preempt_count++ (HARDIRQ)
    -> handle_irq()     处理中断
    -> irq_exit()       preempt_count-- (HARDIRQ)
        -> if (preempt_count == 0 && need_resched())
               preempt_schedule_irq()
                   -> __schedule(PREEMPT_IRQ)  <- 内核抢占发生！
```

### 11.4 resched_curr 的延迟性设计

`resched_curr_lazy()` 与 `resched_curr()` 的区别：

```
resched_curr()：
  - 立即设置 TIF_NEED_RESCHED
  - 若目标在其他 CPU，发 IPI 强制其检查
  - 代价：IPI 有延迟和开销

resched_curr_lazy()（Linux 6.x 引入）：
  - 设置 TIF_NEED_RESCHED_LAZY（软性标志）
  - 允许在下一个 tick 时才真正触发
  - 减少高频任务切换的 IPI 数量

内核根据情况选择：
  - 高优先级任务唤醒：用 resched_curr（快速响应）
  - tick 检查到时间片用完：用 resched_curr_lazy（不急）
```

---

## 12. 负载均衡

### 12.1 调度域与调度组层次

Linux 用**调度域（sched_domain）**层次描述 CPU 拓扑，每一层代表一种共享资源的 CPU 集合：

```
典型 NUMA 双路服务器的调度域层次（CPU 0-31）：

Level 3: NUMA 域
+--------------------------------------------------+
|  Socket 0 (CPU 0-15)   | Socket 1 (CPU 16-31)  |
+--------------------------------------------------+
          |                          |
Level 2: MC（多核/Package）域
+------------------+        +------------------+
| Core 0-7         |        | Core 8-15         |
+------------------+        +------------------+
     |                              |
Level 1: SMT（超线程）域
+--------+ +--------+      +--------+ +--------+
|HT0  HT1| |HT2  HT3|     |HT28 HT29| |HT30 HT31|
+--------+ +--------+      +--------+ +--------+

均衡策略：
  - 在 SMT 域内均衡（最快，共享 L1）
  - 在 MC 域内均衡（中等，共享 LLC）
  - 在 NUMA 域内均衡（最慢，需跨 NUMA 节点，代价高）
```

`kernel/sched/sched.h:1230-1231`：

```c
struct rq {
    struct root_domain   *rd;   // 根域（NUMA 视角的最大调度单元）
    struct sched_domain  *sd;   // 此 CPU 的调度域链表（从内到外）
};
```

### 12.2 负载均衡触发时机

负载均衡（`sched_balance_rq()`，`kernel/sched/fair.c:11869`）的触发点：

```
1. 周期性平衡（tick 驱动）：
   scheduler_tick()
       -> sched_balance_domains()   (fair.c:12335)
           -> for_each_domain(cpu, sd)   遍历所有调度域
               if (jiffies >= sd->last_balance + interval)
                   sched_balance_rq()   每个域有自己的均衡间隔

2. CPU 变为 idle（newidle 均衡，最重要！）：
   pick_next_task_fair() -> 队列为空 -> sched_balance_newidle()
   -> 立即尝试从其他 CPU 拉取任务（steal）
   -> 优先从同 LLC 的 CPU 拉（cache 热）

3. 唤醒时的 CPU 选择（wake affine）：
   try_to_wake_up() -> select_task_rq_fair()
   -> 选择让被唤醒任务在"最佳" CPU 上运行：
      - 优先选 waker 所在 CPU（利用 cache 共享的通信数据）
      - 考虑 idle 状态、负载、NUMA 距离等
```

### 12.3 sched_balance_rq 算法

`kernel/sched/fair.c:11869`：

```c
sched_balance_rq(this_cpu, this_rq, sd, idle, continue_balancing)
{
    // 1. 确定是否应该均衡（should_we_balance）
    //    通常由该调度域中编号最小的 idle CPU 发起，避免多 CPU 同时均衡

    // 2. 找最忙的 sched_group（line 11910）
    group = sched_balance_find_src_group(&env);

    // 3. 在最忙的 group 中找最忙的 rq（line 11916）
    busiest = sched_balance_find_src_rq(&env, group);

    // 4. 计算需要迁移多少任务（imbalance）
    update_lb_imbalance_stat(&env, sd, idle);

    // 5. 批量迁移任务（move_tasks）
    ld_moved = move_tasks(&env);

    // 6. 若因 CPU affinity 无法迁移，发 IPI 给 busiest CPU
    //    让它"主动推出"任务（active load balance）
    if (!ld_moved && need_active_balance(&env)) {
        ...
        stop_one_cpu_nowait(cpu_of(busiest),
                active_load_balance_cpu_stop, ...);
    }
}
```

### 12.4 sched_balance_find_src_group 算法

`kernel/sched/fair.c:11413`（原 `find_busiest_group`）：

负载不均衡类型按优先级（`enum group_type`）：

```
group_overloaded    过载（任务数 > CPU 数）         <- 最高优先级
group_imbalanced    因 cpumask 约束无法均衡
group_asym_packing  非对称 CPU 封装（需要打包）
group_smt_balance   SMT 超线程需要均衡
group_misfit_task   有任务需要更大 capacity 的 CPU（大小核）
group_fully_busy    全满载但不过载
group_has_spare     有空闲 CPU                      <- 最低优先级
```

核心比较逻辑：

```
if busiest_group.group_type > local_group.group_type:
    需要均衡（busiest 更"紧张"）

if both == group_overloaded:
    比较 avg_load（平均每 CPU 负载）
    if busiest.avg_load > local.avg_load + imbalance_pct:
        需要迁移
```

### 12.5 sched_balance_find_src_rq 算法

`kernel/sched/fair.c:11551`（原 `find_busiest_queue`）：

```c
static struct rq *sched_balance_find_src_rq(struct lb_env *env,
                                 struct sched_group *group)
{
    // 遍历 group 中所有 CPU，找最忙的那个 rq
    for_each_cpu_and(i, sched_group_span(group), env->cpus) {
        rq = cpu_rq(i);
        nr_running = rq->cfs.h_nr_runnable;
        if (!nr_running) continue;

        capacity = capacity_of(i);

        // 优先迁移没有 NUMA 本地性的任务（regular fbq_type）
        rt = fbq_classify_rq(rq);
        if (rt > env->fbq_type) continue;

        // 计算 rq 的"负载"，综合考虑 util 和 load
        // 选择负载最高的 rq 作为 busiest
    }
    return busiest;
}
```

### 12.6 NUMA 负载均衡

NUMA 感知调度（`CONFIG_NUMA_BALANCING`）通过周期性扫描任务的内存访问模式，将任务和其内存迁移到同一 NUMA 节点：

```
NUMA 均衡完整流程：

1. numa_tick_work()：周期性任务扫描（默认每 250ms）
   -> 对任务虚拟地址空间随机采样（numa_reset_pte_range）
   -> 临时设置页表为不可访问（PROT_NONE，通过特殊的 PTE 标记）

2. 任务访问被标记的页 -> 触发 NUMA 缺页异常（numa_fault）
   -> 记录此次访问的 NUMA 节点（node ID）
   -> 更新 task->numa_faults 统计

3. task_numa_placement()：定期分析
   -> 统计哪个 NUMA 节点访问频率最高（numa_preferred_nid）
   -> 计算迁移收益（远端内存延迟 vs 迁移开销）
   -> 迁移任务到首选 NUMA 节点（sched_setaffinity）
   -> 迁移内存页到首选节点（migrate_pages）

rq 中的 NUMA 统计（kernel/sched/sched.h:1131-1133）：
  unsigned int nr_numa_running;        // 运行中的 NUMA 感知任务数
  unsigned int nr_preferred_running;   // 在首选 NUMA 节点上运行的任务数
```

NUMA 均衡的关键权衡：
- 进程在远端 NUMA 访问内存：+100-200ns 每次内存访问
- 迁移一个进程：数微秒开销
- 迁移 1GB 数据：数百毫秒

内核通过 `sysctl_numa_balancing_scan_period_max` 等参数控制扫描频率，在收益与开销间寻找平衡。

### 12.7 EAS（Energy-Aware Scheduling）

EAS 在异构 CPU 系统（如 ARM big.LITTLE / DynamIQ）中选择最节能的 CPU 运行任务：

```
big.LITTLE 架构示例（Cortex-A77 + Cortex-A55）：

小核（A55 @2GHz）：0.5W，适合轻量任务
大核（A77 @3GHz）：2.5W，适合计算密集任务

EAS 决策流程（在 select_task_rq_fair 中）：
  1. 检查系统是否满足 EAS 条件：
     - 有能效模型（rd->pd 非空）
     - 系统不过载（!rd->overutilized）

  2. 对每个 performance domain（频率相同的 CPU 集合）：
     model.energy = em_cpu_energy(pd, max_util, sum_util)
     选择能耗最小的 CPU

  3. 如果节能效果显著（> 6% 差异），选用节能 CPU
     否则用传统负载均衡（避免频繁迁移）
```

`kernel/sched/sched.h:973`：

```c
struct perf_domain {
    struct em_perf_domain *em_pd;  // 能效模型（频率/功耗曲线）
    struct perf_domain *next;      // 链表（覆盖所有 performance domains）
    struct rcu_head rcu;
};
```

EAS 的前提条件：
1. 平台提供能效模型（通过 device tree 或 ACPI 的 `energy-model` 节点）
2. 系统使用 schedutil CPUfreq governor（与调度器协同调频）
3. 系统处于 FAIR_SCHED 策略的轻/中负载状态

---

## 13. 信号机制

### 13.1 信号数据结构层次

```
进程的信号相关结构（三层）：

task_struct（每线程独有）
  |-- sigset_t blocked          (1198) 该线程屏蔽的信号
  |-- struct sigpending pending  (1202) 该线程的私有信号队列
  |-- signal_struct *signal      (1196) 进程级（线程组共享）
  |-- sighand_struct *sighand    (1197) 信号处理表（线程组共享）

signal_struct（线程组所有线程共享）
  |-- struct sigpending shared_pending  进程共享信号队列
  |-- int nr_threads                    线程数
  |-- atomic_t live                     存活线程数
  |-- wait_queue_head_t wait_chldexit   wait() 的等待队列

sighand_struct（线程组所有线程共享，fork 时可继承）
  |-- spinlock_t siglock                保护信号操作的锁
  |-- refcount_t count                  引用计数
  |-- struct k_sigaction action[_NSIG]  64 个信号的处理动作
```

`include/linux/sched/signal.h:21`（sighand_struct）：

```c
struct sighand_struct {
    spinlock_t      siglock;           // 锁（保护此结构和 signal 的原子性）
    refcount_t      count;             // 引用计数（线程共享时递增）
    wait_queue_head_t signalfd_wqh;   // signalfd 等待队列
    struct k_sigaction action[_NSIG]; // 64 个信号的处理动作（SIG_DFL/SIG_IGN/用户函数）
};
```

`include/linux/sched/signal.h:94`（signal_struct 关键字段）：

```c
struct signal_struct {
    refcount_t      sigcnt;           // 引用计数
    atomic_t        live;             // 存活线程计数（用于 group_dead 检测）
    int             nr_threads;       // 线程总数

    wait_queue_head_t wait_chldexit;  // wait() 等待队列（父进程等子进程）

    struct task_struct *curr_target;  // 当前接收进程级信号的目标线程
    struct sigpending shared_pending; // 进程共享的信号队列（任意线程处理）

    // 线程组控制
    int   group_exit_code;            // 线程组退出码
    int   notify_count;               // exec 时通知其他线程的计数

    // 资源限制（rlimit）
    struct rlimit rlim[RLIM_NLIMITS]; // 继承自父进程或通过 setrlimit 修改
};
```

### 13.2 信号发送路径

`kernel/signal.c:1042`（__send_signal_locked）：

```c
static int __send_signal_locked(int sig, struct kernel_siginfo *info,
                                struct task_struct *t, enum pid_type type, bool force)
{
    lockdep_assert_held(&t->sighand->siglock);  // 必须持锁

    // 1. 检查信号是否应该被忽略
    //    (SIG_IGN、内核默认忽略的信号、未知信号等)
    if (!prepare_signal(sig, t, force))
        goto ret;

    // 2. 选择目标信号队列
    //    PIDTYPE_PID  -> 线程私有队列（pending）
    //    PIDTYPE_TGID -> 进程共享队列（signal->shared_pending）
    pending = (type != PIDTYPE_PID) ? &t->signal->shared_pending
                                    : &t->pending;

    // 3. 非实时信号（1-31）：检查是否已有相同信号在队列中
    //    若有，跳过（不重复排队）
    if (legacy_queue(pending, sig))
        goto ret;

    // 4. 实时信号（>=32）：始终入队，支持多个相同信号
    q = sigqueue_alloc(sig, t, GFP_ATOMIC, override_rlimit);
    if (q) {
        list_add_tail(&q->list, &pending->list);
        // 填充 siginfo（发送者 pid、uid、信号原因等）
    }

    // 5. 唤醒目标线程处理信号
    //    complete_signal() 选择合适的线程并调用 signal_wake_up()
    complete_signal(sig, t, type);
}
```

**非实时信号 vs 实时信号（POSIX.1b）**：

```
信号 1-31（传统/标准信号）：
  不排队：重复发送只保留一个（可能丢失）
  无附带数据
  不保证投递顺序

信号 32-64（SIGRTMIN 到 SIGRTMAX，实时信号）：
  每次发送都入队（可多个同信号排队）
  携带 siginfo 数据（通过 sigqueue() 发送时）
  按发送顺序 FIFO 处理
  数量受 RLIMIT_SIGPENDING 限制
```

### 13.3 信号接收路径

`kernel/signal.c:2799`（get_signal）：

```c
bool get_signal(struct ksignal *ksig)
{
    // 在从用户态返回前调用（syscall_exit 或 interrupt_return）
    // 检查并取出一个待处理信号

relock:
    spin_lock_irq(&sighand->siglock);

    // 处理 SIGCONT/SIGSTOP 相关的 CLD 通知
    if (signal->flags & SIGNAL_CLD_MASK) { ... }

    // 从私有队列和共享队列中取第一个未屏蔽信号
    signr = dequeue_signal(current, &current->blocked, ksig);

    // 根据信号处理方式决策：
    switch (ksig->ka.sa.sa_handler) {
    case SIG_IGN:
        break;         // 忽略：什么都不做
    case SIG_DFL:
        // 默认动作：可能是 terminate/stop/continue/ignore
        // SIGKILL/SIGSEGV 等 -> do_coredump() / do_exit()
        break;
    default:
        // 用户处理器：return true，调用方建立 sigframe
    }
}
```

信号处理的完整路径：

```
用户进程在内核态运行（系统调用或中断处理中）
    |
    +-> 系统调用/中断完成，准备返回用户态
    |
    +-> arch_do_signal_or_restart()  （arch/x86/kernel/signal.c）
            |
            +-> get_signal()        取出一个待处理信号
            |       +-- 找到用户处理器（非 SIG_DFL/SIG_IGN）
            |
            +-> handle_signal()     设置信号执行环境
                    +-- setup_rt_frame()  在用户栈上建立 sigframe
                    |       sigframe 包含：
                    |         - 原 CPU 寄存器状态（PC/SP/标志位等）
                    |         - 信号编号
                    |         - siginfo 结构
                    |         - 到 sigreturn 的 trampoline 代码（或 vDSO）
                    |
                    +-- 设置 IP = 信号处理函数地址
                    +-- 设置 SP = sigframe 地址
                    +-- 返回用户态 -> 执行信号处理函数

信号处理函数返回时：
    -> call [vDSO sigreturn trampoline]
    -> int 0x80 / syscall: sys_rt_sigreturn()
            -> restore_sigcontext()   从 sigframe 恢复寄存器
            -> 返回到原始的用户态执行点
```

### 13.4 信号与睡眠的交互

当任务处于 `TASK_INTERRUPTIBLE` 状态时，信号到来会唤醒它：

```c
// 典型的可中断等待模式（内核代码惯用法）：
prepare_to_wait(&wq, &wait, TASK_INTERRUPTIBLE);
while (!condition) {
    if (signal_pending(current)) {
        // 被信号唤醒（不是因为 condition 满足）
        // 必须将系统调用转换为可重启的错误
        ret = -ERESTARTSYS;  // 告知架构层可以重启该系统调用
        break;
    }
    schedule();   // 睡眠等待
}
finish_wait(&wq, &wait);
```

`ERESTARTSYS` 的处理：
- 如果信号处理器设置了 `SA_RESTART`，内核自动重启系统调用
- 否则，系统调用返回 `-EINTR`，用户空间需要处理

`TASK_UNINTERRUPTIBLE`（D 状态）完全忽略信号，这是关键区别。使用 D 状态的等待必须保证时间有限（如磁盘 I/O 超时）。

### 13.5 实时信号队列

`struct sigqueue`（信号队列节点）：

```c
struct sigqueue {
    struct list_head    list;    // 在 sigpending->list 中的节点
    int                 flags;   // SIGQUEUE_PREALLOC 等
    kernel_siginfo_t    info;    // 信号信息（包括 sigval 携带的数据）
    struct ucounts     *ucounts; // 用于 RLIMIT_SIGPENDING 计数
};
```

发送 `SIGRTMIN+1` 携带数据：

```c
// 用户空间
union sigval sv = { .sival_int = 42 };
sigqueue(pid, SIGRTMIN+1, sv);

// 内核处理（signal.c）：
// 创建 sigqueue 节点，填充 info.si_value = sv
// 加入 t->pending.list（私有）或 t->signal->shared_pending.list（共享）
```

---

## 14. 调度器性能调优参数

### 14.1 CFS 调优参数

`kernel/sched/fair.c:79`：

```c
unsigned int sysctl_sched_base_slice = 700000ULL;  // 0.7ms（基础时间片）
```

```bash
# 基础时间片（系统根据 CPU 数自动缩放）
/proc/sys/kernel/sched_base_slice_ns         # 默认 700000 (0.7ms)

# 任务迁移的最小收益阈值（cache 代价）
/proc/sys/kernel/sched_migration_cost_ns     # 默认 500000 (0.5ms)

# 每次负载均衡最多迁移的任务数
/proc/sys/kernel/sched_nr_migrate            # 默认 32（在 IRQ 禁用中执行，要控制时间）

# 调度延迟警告阈值（need_resched 置位后多久没调度触发 WARN）
/proc/sys/kernel/sched_resched_latency_warn_ms  # 默认 100ms
```

### 14.2 RT 调优

```bash
# RT 任务最大带宽配置
/proc/sys/kernel/sched_rt_period_us     # 周期，默认 1000000 (1s)
/proc/sys/kernel/sched_rt_runtime_us   # 运行时间，默认 950000 (0.95s)
                                        # 设置 -1 = 无限制（谨慎！）

# SCHED_RR 时间片
/proc/sys/kernel/sched_rr_timeslice_ms  # 默认 100ms
```

### 14.3 NUMA 均衡调优

```bash
# 开关 NUMA 自动均衡
/proc/sys/kernel/numa_balancing           # 0/1

# 扫描周期范围（ms）
/proc/sys/kernel/numa_balancing_scan_period_min_ms  # 默认 1000
/proc/sys/kernel/numa_balancing_scan_period_max_ms  # 默认 60000

# 每次扫描的内存大小
/proc/sys/kernel/numa_balancing_scan_size_mb        # 默认 256MB

# NUMA 迁移速率限制（fair.c:130）
# sysctl_numa_balancing_promote_rate_limit = 65536 MB/s
```

### 14.4 CFS Bandwidth 调优

```bash
# 通过 cgroup v2 设置（推荐）
echo "500000 1000000" > /sys/fs/cgroup/my_group/cpu.max
# 格式：quota_us period_us
# 500000/1000000 = 50% CPU 限制

# burst 允许积累未使用的配额（应对短暂峰值）
echo "500000 1000000 200000" > /sys/fs/cgroup/my_group/cpu.max
# 第三个参数：最大积累量（200ms）

# 带宽切片大小（每次从全局池分配到 cfs_rq 的量）
/proc/sys/kernel/sched_cfs_bandwidth_slice_us  # 默认 5000 (5ms)
```

### 14.5 调度器诊断工具

```bash
# 1. 每个 CPU 的调度统计
cat /proc/schedstat
# 格式：cpu N 各种计数器...（含 yield/schedule/wakeup 等计数）

# 2. 进程的调度统计
cat /proc/<pid>/schedstat
# 输出：run_time wait_time iowait_count

# 3. perf 调度分析
perf sched record -a sleep 10          # 记录 10 秒调度事件
perf sched latency                     # 显示调度延迟分布（最大/平均/总计）
perf sched timehist                    # 完整调度历史（按时间排列）
perf sched map                         # 可视化 CPU 使用分布

# 4. 运行队列长度
vmstat 1                               # runq 列 = nr_running

# 5. ftrace 跟踪调度事件
echo 1 > /sys/kernel/debug/tracing/events/sched/sched_switch/enable
echo 1 > /sys/kernel/debug/tracing/events/sched/sched_wakeup/enable
cat /sys/kernel/debug/tracing/trace   # 实时查看

# 6. 进程级调度信息
cat /proc/<pid>/status | grep -E "VmPeak|Threads|voluntary"
# 含自愿/非自愿上下文切换统计

# 7. 系统整体延迟
cat /sys/kernel/debug/sched/debug     # 详细调度器状态
```

### 14.6 常见调度问题排查

```
问题：进程响应延迟高（交互性差）
  排查：
    1. perf sched latency  查看调度延迟分布
    2. cat /proc/schedstat  查看各 CPU nr_running
    3. 若 nr_running 持续 > CPU 数，是 CPU 不足
    4. 若 D 状态进程多，是 I/O 或锁竞争问题

问题：容器 CPU 使用被限流（throttling）
  排查：
    cat /sys/fs/cgroup/my_group/cpu.stat
    # throttled_time: 被限流的总纳秒数
    # nr_throttled: 被限流的次数
  解决：增加 cpu.max 配额，或使用 burst 允许短暂超额

问题：NUMA 系统性能不均
  排查：
    numastat -p <pid>    查看进程的 NUMA 内存分布
    numastat             查看各节点的内存命中率
  解决：
    numactl --cpunodebind=0 --membind=0 ./app  绑定 NUMA 节点

问题：RT 任务延迟不稳定
  排查：
    cyclictest -p 99 -t 1 -n  测量 RT 任务的调度延迟
  解决：
    隔离 CPU（isolcpus=2,3 启动参数）
    使用 PREEMPT_RT 内核
    减少 irqbalance 对目标 CPU 的干扰
```

---

## 综合总结

### 调度器设计的核心权衡

```
性能 vs 公平
  批处理（SCHED_BATCH）：更长时间片，更高吞吐，更差交互性
  普通进程（SCHED_NORMAL）：平衡
  实时进程（SCHED_FIFO/RR）：牺牲公平性，换取确定性

全局最优 vs 局部最优
  单 rq（全局队列）：最公平，但锁竞争严重（Linux 2.4 及以前）
  每 CPU rq（现代）：无锁竞争，需要负载均衡算法补偿

简单 vs 功能
  O(1) 调度器（2.6.0-2.6.22）：O(1) 复杂度，但启发式算法复杂
  CFS（2.6.23+）：O(log n) 但概念简单，可维护性更高
  EEVDF（6.6+）：在 CFS 基础上修正唤醒后的公平性问题

吞吐量 vs 延迟
  PREEMPT_NONE：最高吞吐，最高延迟
  PREEMPT_RT：最低延迟，最高开销
  中间：PREEMPT_VOLUNTARY / PREEMPT
```

### 关键数据结构关系图

```
per-CPU (每个 CPU 独立):
  struct rq（核心）
  +-- struct cfs_rq ----------------> rb_root_cached
  |       +-- sched_entity (task A)  |  (按 EEVDF deadline 排序)
  |       +-- sched_entity (task B)  |
  |       +-- sched_entity (group G) -> struct cfs_rq (G 的队列)
  |                                         +-- sched_entity (task C)
  |                                         +-- sched_entity (task D)
  |
  +-- struct rt_rq
  |       +-- rt_prio_array (位图 + 链表数组，100 优先级)
  |
  +-- struct dl_rq
          +-- rb_root (按绝对 deadline 排序)

全局（所有 CPU 共享）:
  struct task_group (cgroup cpu)
  +-- se[NR_CPUS]      <- 每 CPU 一个 sched_entity 代表该组
  +-- cfs_rq[NR_CPUS]  <- 每 CPU 一个 cfs_rq 管理组内任务
  +-- cfs_bandwidth    <- cpu.max 带宽限制（统一控制）

struct sched_domain 链（每 CPU，由内到外）:
  CPU -> SMT domain -> MC domain -> NUMA domain
  每层有 sched_group 集合，负载均衡在层内 group 间进行
```

### 进程生命周期与调度状态对照

```
fork() -> TASK_NEW
           |
           +-> wake_up_new_task() -> TASK_RUNNING (on_rq=1)
                                          |
                       +-----------------+|+-----------------+
                       |                  |                  |
                 schedule()          signal()          exit()
                 主动睡眠             到来               调用
                       |                  |                  |
               TASK_INTERRUPTIBLE    if INTERRUPTIBLE   EXIT_ZOMBIE
               TASK_UNINTERRUPTIBLE    wake_up_process       |
                       |                  |              父进程 wait()
               等待事件完成               +-> TASK_RUNNING
                       |
                 wake_up() -> TASK_RUNNING -> schedule()
                              -> on_cpu=1（真正运行）
```

---

*由 Claude Code 分析生成*

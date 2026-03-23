# Linux 内核 futex 与 epoll 深度分析

## 目录

1. [概述](#概述)
2. [futex：快速用户态互斥锁](#futex快速用户态互斥锁)
   - 2.1 [设计哲学：无竞争时纯用户态](#设计哲学无竞争时纯用户态)
   - 2.2 [核心数据结构](#核心数据结构)
   - 2.3 [futex_key：标识共享资源](#futex_key标识共享资源)
   - 2.4 [futex_hash_bucket：哈希桶](#futex_hash_bucket哈希桶)
   - 2.5 [futex_q：等待队列条目](#futex_q等待队列条目)
   - 2.6 [futex_wait 实现](#futex_wait-实现)
   - 2.7 [futex_wake 实现](#futex_wake-实现)
   - 2.8 [内存屏障与序列化保证](#内存屏障与序列化保证)
   - 2.9 [PI（优先级继承）futex](#pi优先级继承-futex)
   - 2.10 [robust futex：崩溃安全](#robust-futex崩溃安全)
   - 2.11 [futex2：新接口](#futex2新接口)
   - 2.12 [NUMA 感知与私有哈希](#numa-感知与私有哈希)
3. [epoll：高效事件通知](#epoll高效事件通知)
   - 3.1 [设计背景：从 select/poll 到 epoll](#设计背景从-selectpoll-到-epoll)
   - 3.2 [核心数据结构](#核心数据结构-1)
   - 3.3 [epoll_create：创建实例](#epoll_create创建实例)
   - 3.4 [epoll_ctl：管理监听集合](#epoll_ctl管理监听集合)
   - 3.5 [ep_insert：注册 fd](#ep_insert注册-fd)
   - 3.6 [ep_poll_callback：事件回调路径](#ep_poll_callback事件回调路径)
   - 3.7 [epoll_wait：收集就绪事件](#epoll_wait收集就绪事件)
   - 3.8 [LT vs ET：触发模式差异](#lt-vs-et触发模式差异)
   - 3.9 [惊群问题与 EPOLLEXCLUSIVE](#惊群问题与-epollexclusive)
   - 3.10 [eventfd：内核→用户事件通知](#eventfd内核用户事件通知)
   - 3.11 [epoll 嵌套与循环检测](#epoll-嵌套与循环检测)
4. [锁机制对比分析](#锁机制对比分析)
5. [性能特性与使用场景](#性能特性与使用场景)
6. [深度专题：futex hash 机制全解析](#深度专题futex-hash-机制全解析)
7. [深度专题：futex wait/wake 竞态分析](#深度专题futex-waitwake-竞态分析)
8. [深度专题：futex2 多地址等待设计](#深度专题futex2-多地址等待设计)
9. [深度专题：PI futex 与 rt_mutex 集成](#深度专题pi-futex-与-rt_mutex-集成)
10. [深度专题：epoll 红黑树详细实现](#深度专题epoll-红黑树详细实现)
11. [深度专题：epoll 事件转移机制与 ovflist](#深度专题epoll-事件转移机制与-ovflist)
12. [深度专题：io_uring 与 epoll 对比和互补](#深度专题io_uring-与-epoll-对比和互补)
13. [深度专题：futex 与 epoll 在实际框架中的应用](#深度专题futex-与-epoll-在实际框架中的应用)
14. [附录：关键文件速查](#附录关键文件速查)

---

## 概述

futex（Fast Userspace Mutex，快速用户态互斥锁）与 epoll（Event Poll，事件轮询）是 Linux 内核中两个截然不同但同等重要的同步/通知机制。前者解决用户态线程同步问题，后者解决高并发 I/O 事件监听问题。两者共同的设计目标是：**尽可能减少系统调用开销，只在必要时进入内核**。

| 特性     | futex                     | epoll                         |
|--------|---------------------------|-------------------------------|
| 用途     | 线程间同步（互斥、条件变量）             | I/O 事件多路复用                    |
| 核心思想   | 无竞争时纯用户态，有竞争时才 syscall    | O(1) 事件就绪通知，不随监听 fd 数量线性增长   |
| 内核对象   | 哈希桶 + 等待队列                | 红黑树（注册集）+ 就绪链表               |
| 主要文件   | `kernel/futex/`           | `fs/eventpoll.c`              |
| 引入版本   | Linux 2.5.7 (2002)        | Linux 2.5.44 (2002)           |

---

## futex：快速用户态互斥锁

### 设计哲学：无竞争时纯用户态

futex 的核心洞察：**大多数锁在实际运行中并无竞争**。glibc 的 pthread_mutex_t 利用 futex 实现了这一思想：

```
用户态：
  lock:   atomic_cmpxchg(*futex, 0, 1)
            -> 成功（无竞争）：直接返回，零系统调用
            -> 失败（有竞争）：调用 futex(FUTEX_WAIT) 进入内核等待

  unlock: atomic_set(*futex, 0)
            -> 若无等待者：直接返回，零系统调用
            -> 若有等待者：调用 futex(FUTEX_WAKE) 唤醒
```

futex 系统调用在 `kernel/futex/syscalls.c:188` 中定义：

```c
SYSCALL_DEFINE6(futex, u32 __user *, uaddr, int, op, u32, val,
                const struct __kernel_timespec __user *, utime,
                u32 __user *, uaddr2, u32, val3)
```

`do_futex()`（`kernel/futex/syscalls.c:112`）根据 op 分发到各具体实现：
- `FUTEX_WAIT` / `FUTEX_WAIT_BITSET` → `futex_wait()`
- `FUTEX_WAKE` / `FUTEX_WAKE_BITSET` → `futex_wake()`
- `FUTEX_LOCK_PI` / `FUTEX_LOCK_PI2` → `futex_lock_pi()`
- `FUTEX_UNLOCK_PI` → `futex_unlock_pi()`
- `FUTEX_REQUEUE` / `FUTEX_CMP_REQUEUE` → `futex_requeue()`

命令操作数定义在 `include/uapi/linux/futex.h`：

```c
#define FUTEX_WAIT          0    // 等待 *uaddr == val
#define FUTEX_WAKE          1    // 唤醒最多 val 个等待者
#define FUTEX_LOCK_PI       6    // PI futex 加锁
#define FUTEX_UNLOCK_PI     7    // PI futex 解锁
#define FUTEX_LOCK_PI2      13   // 新版 PI 加锁（使用 CLOCK_MONOTONIC）
#define FUTEX_PRIVATE_FLAG  128  // 进程私有 futex
#define FUTEX_CLOCK_REALTIME 256 // 使用实时时钟
```

---

### 核心数据结构

futex 子系统的整体结构如下：

```
进程地址空间
  +-----------+
  | *uaddr    |  <- 用户态 u32 值（原子变量）
  +-----------+
       |
       | get_futex_key()  -- 计算 key
       v
  union futex_key
  +-----------------------+
  | shared.i_seq          |  共享映射：inode 序列号
  | shared.pgoff          |  页内偏移
  | --------------------- |
  | private.mm            |  私有映射：mm_struct 指针
  | private.address       |  虚拟地址
  | --------------------- |
  | both.node             |  NUMA 节点（用于哈希）
  +-----------------------+
       |
       | jhash2() + NUMA 路由
       v
  futex_hash_bucket   [全局哈希表，per-NUMA-node]
  +-------------------+
  | waiters (atomic)  |  等待者计数（用于快速 wake 跳过）
  | lock (spinlock)   |  保护 chain
  | chain (plist_head)|  按优先级排列的等待队列
  | priv              |-> futex_private_hash（per-mm 私有哈希）
  +-------------------+
       |
       | plist（优先级排序链表）
       v
  futex_q（每个等待线程一个实例）
  +-------------------+
  | list (plist_node) |  哈希桶链表节点（含优先级）
  | task              |  等待任务指针
  | lock_ptr          |  指向所在哈希桶的 spinlock
  | wake              |  唤醒函数指针（futex_wake_fn）
  | key               |  等待的 futex 键
  | pi_state          |-> futex_pi_state（PI futex 专用）
  | rt_waiter         |-> rt_mutex_waiter（requeue_pi 使用）
  | bitset            |  位掩码（BITSET 操作）
  +-------------------+
```

---

### futex_key：标识共享资源

`union futex_key` 定义在 `include/linux/futex.h:32`：

```c
union futex_key {
    struct {
        u64 i_seq;           // inode 的全局唯一序列号
        unsigned long pgoff; // 页内偏移
        unsigned int offset; // 低位标志：FUT_OFF_INODE=1
    } shared;

    struct {
        union {
            struct mm_struct *mm; // 进程内存空间指针
            u64 __tmp;
        };
        unsigned long address;   // 虚拟地址
        unsigned int offset;     // 低位标志：FUT_OFF_MMSHARED=2
    } private;

    struct {
        u64 ptr;
        unsigned long word;
        unsigned int offset;
        unsigned int node;       // NUMA 节点，不参与哈希
    } both;
};
```

关键设计：`offset` 字段的低 2 位编码了 key 的类型：
- `offset & 0` → 进程私有 futex（`PTHREAD_PROCESS_PRIVATE`）
- `offset & FUT_OFF_INODE (1)` → 共享 futex，基于 inode
- `offset & FUT_OFF_MMSHARED (2)` → 共享 futex，基于匿名共享映射

`get_futex_key()` 函数（`kernel/futex/core.c:548`）根据映射类型填充 key：

- **私有映射**：`key.private.mm = current->mm; key.private.address = address`（零开销，无页表操作）
- **共享文件映射**：调用 `get_user_pages_fast()` 获取页面，然后取 `inode->i_sequence`（通过 `get_inode_sequence_number()` 保证全局唯一）
- **匿名共享映射**：`key.both.offset |= FUT_OFF_MMSHARED`，以 mm + address 为标识

---

### futex_hash_bucket：哈希桶

定义在 `kernel/futex/futex.h:134`：

```c
struct futex_hash_bucket {
    atomic_t waiters;          // 等待者数量（SMP 下用于快速检测）
    spinlock_t lock;           // 保护 chain 链表
    struct plist_head chain;   // 优先级排序的等待队列
    struct futex_private_hash *priv; // 指向私有哈希（可选）
} ____cacheline_aligned_in_smp;   // 缓存行对齐，避免伪共享
```

全局哈希表在 `kernel/futex/core.c:56` 声明：

```c
static struct {
    unsigned long            hashmask;
    unsigned int             hashshift;
    struct futex_hash_bucket *queues[MAX_NUMNODES]; // 每 NUMA 节点一组桶
} __futex_data __read_mostly __aligned(2*sizeof(long));
```

哈希计算（`__futex_hash()`，`kernel/futex/core.c:414`）：

```c
hash = jhash2((u32 *)key,
              offsetof(typeof(*key), both.offset) / sizeof(u32),
              key->both.offset);

// 无 NUMA 感知时，用 hash 高位选 node，避免分配多张哈希表
node = (hash >> futex_hashshift) % nr_node_ids;
return &futex_queues[node][hash & futex_hashmask];
```

**私有哈希（`futex_private_hash`）**（`kernel/futex/core.c:66`）是 per-mm 的可选哈希表，用于减少进程私有 futex 对全局哈希的竞争。通过 `CONFIG_FUTEX_PRIVATE_HASH` 启用，可用 `prctl(PR_FUTEX_HASH)` 动态调整大小。

---

### futex_q：等待队列条目

定义在 `kernel/futex/futex.h:192`：

```c
struct futex_q {
    struct plist_node list;        // 优先级排序链表节点

    struct task_struct *task;      // 等待的任务
    spinlock_t *lock_ptr;          // 当前所在哈希桶的锁
    futex_wake_fn *wake;           // 唤醒函数（默认 futex_wake_mark）
    void *wake_data;               // 唤醒函数的附加数据

    union futex_key key;           // 等待的 futex 标识
    struct futex_pi_state *pi_state; // PI futex 状态（非 PI 时为 NULL）
    struct rt_mutex_waiter *rt_waiter; // requeue_pi 时使用
    union futex_key *requeue_pi_key;   // requeue_pi 目标 key
    u32 bitset;                    // 位掩码（BITSET 操作）
    atomic_t requeue_state;        // requeue 状态
    bool drop_hb_ref;              // 是否需要释放额外的哈希桶引用
} __randomize_layout;
```

`futex_q` 的唤醒状态由两个条件任一满足来标识：
1. `plist_node_empty(&q->list)` — 已从哈希桶移除
2. `q->lock_ptr == 0` — 哈希桶锁已置 NULL

`__futex_queue()` 函数（`kernel/futex/core.c:891`）将条目按优先级插入：

```c
// RT 线程使用真实优先级，普通线程使用 MAX_RT_PRIO
prio = min(current->normal_prio, MAX_RT_PRIO);
plist_node_init(&q->list, prio);
plist_add(&q->list, &hb->chain);
```

---

### futex_wait 实现

完整调用链：

```
sys_futex(FUTEX_WAIT, uaddr, val, timeout, ...)
    do_futex()
        futex_wait()
            __futex_wait()
                futex_wait_setup()   <- 关键：持哈希桶锁读取用户值
                futex_do_wait()      <- 进入调度
```

`futex_wait_setup()` 函数（`kernel/futex/waitwake.c:591`）实现了防止丢失唤醒的关键序列：

```c
int futex_wait_setup(u32 __user *uaddr, u32 val, unsigned int flags,
                     struct futex_q *q, ...)
{
retry:
    // 1. 计算 key
    ret = get_futex_key(uaddr, flags, &q->key, FUTEX_READ);

retry_private:
    // 2. 获取哈希桶锁（同时递增 waiters 计数）
    CLASS(hb, hb)(&q->key);
    futex_q_lock(q, hb);  // 递增 waiters，获取 spinlock

    // 3. 在持锁状态下读取用户态值（禁用页错误）
    ret = futex_get_value_locked(&uval, uaddr);

    // 4. 比较值
    if (uval != val) {
        futex_q_unlock(hb);
        return -EWOULDBLOCK;  // 值已变，无需等待
    }

    // 5. 设置任务状态为可中断睡眠（在 futex_queue 前）
    if (task == current)
        set_current_state(TASK_INTERRUPTIBLE|TASK_FREEZABLE);

    // 6. 将 futex_q 加入哈希桶并释放锁
    futex_queue(q, hb, task);   // __releases(&hb->lock)
}
```

`futex_do_wait()` 函数（`kernel/futex/waitwake.c:341`）：

```c
void futex_do_wait(struct futex_q *q, struct hrtimer_sleeper *timeout)
{
    if (timeout)
        hrtimer_sleeper_start_expires(timeout, HRTIMER_MODE_ABS);

    // 如果已被唤醒，跳过调度
    if (likely(!plist_node_empty(&q->list))) {
        if (!timeout || timeout->task)
            schedule();    // 交出 CPU
    }
    __set_current_state(TASK_RUNNING);
}
```

`__futex_wait()` 的完整流程（`kernel/futex/waitwake.c:666`）：

```c
int __futex_wait(u32 __user *uaddr, unsigned int flags, u32 val,
                 struct hrtimer_sleeper *to, u32 bitset)
{
    struct futex_q q = futex_q_init;
    q.bitset = bitset;
retry:
    ret = futex_wait_setup(uaddr, val, flags, &q, NULL, current);
    if (ret) return ret;

    futex_do_wait(&q, to);   // 睡眠，等待唤醒

    // 被唤醒后检查是否已出队（成功）
    if (!futex_unqueue(&q))
        return 0;

    if (to && !to->task)
        return -ETIMEDOUT;   // 超时
    // 其余情况：信号中断或虚假唤醒，重试
    ...
}
```

---

### futex_wake 实现

`futex_wake()` 函数（`kernel/futex/waitwake.c:155`）：

```c
int futex_wake(u32 __user *uaddr, unsigned int flags, int nr_wake, u32 bitset)
{
    union futex_key key = FUTEX_KEY_INIT;
    DEFINE_WAKE_Q(wake_q);  // 延迟唤醒队列

    ret = get_futex_key(uaddr, flags, &key, FUTEX_READ);

    // 快速路径：无等待者，直接返回（避免获取哈希桶锁）
    CLASS(hb, hb)(&key);
    if (!futex_hb_waiters_pending(hb))   // smp_mb() + atomic_read
        return ret;

    spin_lock(&hb->lock);

    // 遍历优先级链表（最高优先级的等待者在前）
    plist_for_each_entry_safe(this, next, &hb->chain, list) {
        if (futex_match(&this->key, &key)) {
            if (!(this->bitset & bitset))
                continue;           // 位掩码不匹配

            this->wake(&wake_q, this);  // 调用 futex_wake_mark()，加入延迟唤醒队列
            if (++ret >= nr_wake)
                break;
        }
    }

    spin_unlock(&hb->lock);
    wake_up_q(&wake_q);   // 持锁外批量唤醒，减少锁竞争
    return ret;
}
```

`futex_wake_mark()` 函数（`kernel/futex/waitwake.c:134`）：

```c
void futex_wake_mark(struct wake_q_head *wake_q, struct futex_q *q)
{
    struct task_struct *p = q->task;
    get_task_struct(p);

    __futex_unqueue(q);                    // 从哈希桶移除
    smp_store_release(&q->lock_ptr, NULL); // 内存屏障 + 清空 lock_ptr（唤醒信号）

    wake_q_add_safe(wake_q, p);            // 加入延迟唤醒队列
}
```

---

### 内存屏障与序列化保证

避免丢失唤醒的核心依赖于两个内存屏障对（`kernel/futex/waitwake.c:63-84` 注释详细说明）：

```
CPU 0（等待者）                      CPU 1（唤醒者）
val = *futex;
waiters++;                (a)
smp_mb();                 (A) <------ smp_mb();             (B)
lock(hash_bucket);                    *futex = newval;
uval = *futex;                        if (waiters)
if (uval == val)                        lock(hash_bucket);
  queue();                              wake_waiters();
  unlock(hash_bucket);                  unlock(hash_bucket);
  schedule();
```

- 屏障 A（在 `futex_hb_waiters_inc()` 的 `smp_mb__after_atomic()` 中）：保证 waiters 写入对 CPU 1 的 *futex 写入可见
- 屏障 B（在 `futex_hb_waiters_pending()` 的 `smp_mb()` 中）：保证 CPU 1 读取 waiters 能看到 CPU 0 的递增

这保证了「不可能既错过 futex 值变化，又错过入队」。

---

### PI（优先级继承）futex

PI futex 解决 **优先级反转** 问题：低优先级任务持锁，高优先级任务等待，中等优先级任务抢占低优先级任务，导致高优先级任务饥饿。

#### futex_pi_state 数据结构

定义在 `kernel/futex/futex.h:144`：

```c
struct futex_pi_state {
    struct list_head list;      // 挂入 task->pi_state_list（owner 死亡时清理）

    struct rt_mutex_base pi_mutex; // 内核 RT 互斥锁（实现 PI 语义）

    struct task_struct *owner;  // 当前 futex 持有者
    refcount_t refcount;        // 引用计数

    union futex_key key;        // 对应的 futex 键
} __randomize_layout;
```

#### PI futex 架构图

```
用户态 futex 字：
  +------------------+--------+--------+
  |   TID (30 bits)  |OWNER_D | WAITER |
  +------------------+--------+--------+
          |                    |
          |                    | 有等待者
          v                    v
  task_struct (owner)     futex_q.pi_state
  +----------------+     +-------------------+
  | pi_state_list  |<--->| list              |
  | pi_lock        |     | pi_mutex          |---> rt_mutex_base
  | prio           |<----| owner             |     (内核 PI 锁)
  +----------------+     | refcount          |
                         +-------------------+
                                  |
                                  | rt_mutex 等待队列
                                  v
                         rt_mutex_waiter（高优先级等待者）
                         -> 通过 rt_mutex 优先级提升链传播
```

#### PI 加锁流程

`futex_lock_pi()` 核心逻辑（`kernel/futex/pi.c`）：

1. 原子 CAS 尝试无竞争获取（用户态完成）
2. 失败时进入内核：调用 `futex_lock_pi_atomic()` 读取用户态 TID
3. 找到持锁任务，构建或附接 `futex_pi_state`
4. 调用 `rt_mutex_wait_proxy_lock()` 在 `pi_mutex` 上等待
5. rt_mutex 通过 `rt_mutex_setprio()` 将等待者的优先级传播给持锁者（链式传播）

`pi_state_update_owner()` 函数（`kernel/futex/pi.c:46`）在所有权转移时维护 `pi_state_list`：

```c
static void pi_state_update_owner(struct futex_pi_state *pi_state,
                                  struct task_struct *new_owner)
{
    struct task_struct *old_owner = pi_state->owner;

    if (old_owner) {
        raw_spin_lock(&old_owner->pi_lock);
        list_del_init(&pi_state->list);    // 从旧 owner 的 pi_state_list 移除
        raw_spin_unlock(&old_owner->pi_lock);
    }
    if (new_owner) {
        raw_spin_lock(&new_owner->pi_lock);
        list_add(&pi_state->list, &new_owner->pi_state_list); // 加入新 owner
        pi_state->owner = new_owner;
        raw_spin_unlock(&new_owner->pi_lock);
    }
}
```

#### PI futex 锁序

`kernel/futex/pi.c:190-196` 明确记录了锁获取顺序：

```
hb->lock
  pi_mutex->wait_lock
    p->pi_lock
```

违反此顺序会导致死锁，内核通过 lockdep 在调试版本中检测。

---

### robust futex：崩溃安全

robust futex 机制允许内核在线程意外退出时自动清理其持有的锁，防止其他等待者永久阻塞。

#### 用户态数据结构

定义在 `include/uapi/linux/futex.h:117`：

```c
struct robust_list {
    struct robust_list __user *next;  // 单链表（内核只需前向指针）
};

struct robust_list_head {
    struct robust_list list;            // 链表头（指向自身时为空）
    long futex_offset;                  // futex 字段相对 list 节点的偏移
    struct robust_list __user *list_op_pending; // 正在加锁时的待处理锁
};
```

`futex_offset` 使得用户态可以自由设计锁结构，无需内核了解具体布局。

#### 线程死亡时的清理

线程退出时，内核通过 `handle_futex_death()` 函数（`kernel/futex/core.c:1015`）处理每个 robust 锁：

```c
static int handle_futex_death(u32 __user *uaddr, struct task_struct *curr,
                               bool pi, bool pending_op)
{
retry:
    get_user(uval, uaddr);   // 读取用户态 futex 值

    owner = uval & FUTEX_TID_MASK;

    // 特殊情况：list_op_pending 指向正在加锁时崩溃的锁
    if (pending_op && !pi && !owner) {
        futex_wake(uaddr, FLAGS_SIZE_32 | FLAGS_SHARED, 1,
                   FUTEX_BITSET_MATCH_ANY);
        return 0;
    }

    // 验证是当前任务持有该锁
    if (owner != task_pid_vnr(curr))
        return 0;

    // 原子设置 FUTEX_OWNER_DIED 位
    mval = (uval & FUTEX_WAITERS) | FUTEX_OWNER_DIED;
    futex_cmpxchg_value_locked(&nval, uaddr, uval, mval);

    // 若有等待者，发送唤醒信号
    if (!pi && (uval & FUTEX_WAITERS)) {
        futex_wake(uaddr, FLAGS_SIZE_32 | FLAGS_SHARED, 1,
                   FUTEX_BITSET_MATCH_ANY);
    }
}
```

用户态位域含义（`include/uapi/linux/futex.h:159-172`）：
- `FUTEX_WAITERS (0x80000000)` — 有等待者
- `FUTEX_OWNER_DIED (0x40000000)` — 持锁者已死亡
- `FUTEX_TID_MASK (0x3fffffff)` — 低 30 位存储 TID

#### robust futex 完整流程图

```
线程加锁：
  1. 将锁节点加入 robust_list
  2. 在 futex 字中写入 TID | FUTEX_WAITERS（若有竞争）
  3. 清除 list_op_pending

线程正常解锁：
  1. 清除 futex 字的 TID
  2. 从 robust_list 移除节点
  3. 调用 FUTEX_WAKE 唤醒等待者

线程异常崩溃（do_exit）：
  1. futex_exit_release() 被调用
  2. 遍历 current->robust_list
  3. 对每个锁调用 handle_futex_death()：
     - 设置 FUTEX_OWNER_DIED 位
     - 若有等待者，发送 FUTEX_WAKE
  4. 等待者醒来后检测到 FUTEX_OWNER_DIED，
     执行锁恢复或返回 EOWNERDEAD
```

---

### futex2：新接口

futex2 是 Linux 5.16+ 引入的新系统调用系列，修复了原始 futex 接口的若干设计缺陷。

#### futex_waitv：多 futex 同时等待

`sys_futex_waitv`（`kernel/futex/syscalls.c:318`）：

```c
SYSCALL_DEFINE5(futex_waitv,
    struct futex_waitv __user *, waiters,  // futex 数组
    unsigned int, nr_futexes,              // 数组长度（最大 FUTEX_WAITV_MAX=128）
    unsigned int, flags,                   // 当前仅用于时钟选择
    struct __kernel_timespec __user *, timeout,
    clockid_t, clockid)
```

`struct futex_waitv`（`include/uapi/linux/futex.h:96`）：

```c
struct futex_waitv {
    __u64 val;          // 期望值
    __u64 uaddr;        // 用户态地址
    __u32 flags;        // FUTEX2_* 标志（大小、NUMA、私有等）
    __u32 __reserved;   // 必须为 0
};
```

等待多个 futex 的核心逻辑在 `futex_wait_multiple_setup()`（`kernel/futex/waitwake.c:402`）。关键挑战是需要原子地将多个 futex 入队：

```c
// 两阶段策略：
// 阶段 1：预先 pin 所有内存页，计算所有 key
for (i = 0; i < count; i++)
    get_futex_key(vs[i].w.uaddr, vs[i].w.flags, &vs[i].q.key, FUTEX_READ);

// 阶段 2：设置任务状态为可中断睡眠，然后逐个入队
set_current_state(TASK_INTERRUPTIBLE|TASK_FREEZABLE);
for (i = 0; i < count; i++) {
    CLASS(hb, hb)(&q->key);

    futex_q_lock(q, hb);
    futex_get_value_locked(&uval, uaddr);
    if (uval == val)
        futex_queue(q, hb, current);  // 入队并释放 hb 锁
    else {
        // 值不匹配：已唤醒，退出
        futex_q_unlock(hb);
        *woken = futex_unqueue_multiple(vs, i);
        return 1;
    }
}
```

返回值是被唤醒的 futex 在数组中的索引，调用者据此知道哪个 futex 触发了唤醒。

#### futex2 标志系统

`include/uapi/linux/futex.h:61-76`：

```c
#define FUTEX2_SIZE_U8      0x00  // 8 位 futex
#define FUTEX2_SIZE_U16     0x01  // 16 位 futex
#define FUTEX2_SIZE_U32     0x02  // 32 位（兼容原有）
#define FUTEX2_SIZE_U64     0x03  // 64 位 futex（64 位系统）
#define FUTEX2_NUMA         0x04  // NUMA 感知
#define FUTEX2_MPOL         0x08  // 内存策略感知
#define FUTEX2_PRIVATE      FUTEX_PRIVATE_FLAG  // = 128
```

`kernel/futex/futex.h` 中的 `futex2_to_flags()` 函数（第 61 行）将 futex2 标志转换为内部 `FLAGS_*` 标志。

---

### NUMA 感知与私有哈希

#### NUMA 哈希路由

当 `FLAGS_NUMA` 设置时，futex 字的高半部分存储节点号（`FUTEX_NO_NODE = -1` 表示无偏好）。

`get_futex_key()` 中的 NUMA 处理（`kernel/futex/core.c:581`）：

```c
if (flags & FLAGS_NUMA) {
    u32 __user *naddr = (void *)uaddr + size / 2;
    get_user_inline(node, naddr);   // 读取用户指定的 node
}
if (node == FUTEX_NO_NODE && (flags & FLAGS_MPOL)) {
    node = futex_mpol(mm, address); // 从 VMA 的内存策略推导节点
}
```

`__futex_hash()` 中无 NUMA 标志时的分散策略（`kernel/futex/core.c:438`）：

```c
// 利用 hash 高位选 node，避免所有 futex 集中在 node 0
node = (hash >> futex_hashshift) % nr_node_ids;
```

#### 私有哈希（per-mm）

`futex_private_hash` 结构（`kernel/futex/core.c:66`）：

```c
struct futex_private_hash {
    int   state;        // FR_PERCPU 或 FR_ATOMIC（引用计数策略）
    unsigned int hash_mask;
    struct rcu_head rcu;
    void *mm;           // 关联的 mm_struct
    bool custom;        // 是否用户自定义大小
    struct futex_hash_bucket queues[]; // 灵活数组
};
```

私有哈希仅对进程私有 futex 生效（`futex_key_is_private()` 检测），可显著减少多线程程序的哈希桶竞争。

---

## epoll：高效事件通知

### 设计背景：从 select/poll 到 epoll

| 机制     | 时间复杂度（唤醒）| 数据结构  | fd 上限  | 内核状态     |
|--------|------------|-------|--------|----------|
| select | O(n)       | 位图    | 1024   | 每次调用重新注册 |
| poll   | O(n)       | 数组    | 无限制   | 每次调用重新注册 |
| epoll  | O(1)       | 红黑树+链表| 受内存限制 | 状态持久化    |

epoll 的关键优势：
1. 感兴趣的 fd 集合（兴趣集）存储在内核，不需要每次调用重传
2. 内核通过回调机制维护就绪集合，`epoll_wait` 只需返回已就绪的事件
3. 支持边沿触发（ET）模式，减少重复通知

---

### 核心数据结构

#### struct eventpoll

定义在 `fs/eventpoll.c:179`：

```c
struct eventpoll {
    struct mutex mtx;           // 保护 rbr、epi 操作（可睡眠）
    wait_queue_head_t wq;       // sys_epoll_wait() 的等待队列
    wait_queue_head_t poll_wait;// epoll fd 被其他 poll() 监听时使用
    struct list_head rdllist;   // 就绪事件链表
    spinlock_t lock;            // 保护 rdllist 和 ovflist（不可睡眠）
    struct rb_root_cached rbr;  // 红黑树（注册的所有 fd）
    struct epitem *ovflist;     // 事件转移期间的溢出链表
    struct wakeup_source *ws;   // 电源管理唤醒源
    struct user_struct *user;   // 创建者用户（配额限制）
    struct file *file;          // epoll 自身的 file 指针
    u64 gen;                    // 循环检测世代号
    refcount_t refcount;        // 引用计数
};
```

#### struct epitem

定义在 `fs/eventpoll.c:131`：

```c
struct epitem {
    union {
        struct rb_node rbn;    // 红黑树节点（注册集中的位置）
        struct rcu_head rcu;   // 释放时的 RCU 回调
    };
    struct list_head rdllink;  // 就绪链表节点
    struct epitem *next;       // ovflist 单链表

    struct epoll_filefd ffd;   // (file*, fd) 作为红黑树键
    bool dying;                // 正在被删除

    struct eppoll_entry *pwqlist;  // 注册到目标 fd 的等待队列项列表
    struct eventpoll *ep;          // 所属 eventpoll

    struct hlist_node fllink;  // 挂入 file->f_ep（文件关闭时清理）
    struct wakeup_source __rcu *ws; // EPOLLWAKEUP 唤醒源
    struct epoll_event event;  // 用户注册的事件掩码+data
};
```

#### struct eppoll_entry

定义在 `fs/eventpoll.c:108`：

```c
struct eppoll_entry {
    struct eppoll_entry *next; // 链表（一个 epitem 可在多个等待队列上）
    struct epitem *base;       // 反向指针到 epitem
    wait_queue_entry_t wait;   // 挂入目标 fd 等待队列的节点
    wait_queue_head_t *whead;  // 目标 fd 的等待队列头
};
```

#### epoll 数据结构关系图

```
epoll_create1() 返回 fd
    |
    | file->private_data
    v
struct eventpoll
+------------------------------------------+
| mtx (mutex)                              |
| lock (spinlock)                          |
|                                          |
| rbr (rb_root_cached)                     |
|   +--[红黑树，键=(file*, fd)]--+          |
|   | epitem A  epitem B  ...  |          |
|   +--------------------------+          |
|                                          |
| rdllist (list_head) <-- 就绪事件链表     |
|   [ epitem X ] -> [ epitem Y ] -> ...   |
|                                          |
| ovflist <-- 事件转移期间的溢出链表        |
|                                          |
| wq (wait_queue_head_t)                   |
|   <- epoll_wait() 睡眠在这里             |
+------------------------------------------+

epitem (每个注册的 fd 一个)
+------------------------------------------+
| rbn               -- 红黑树节点          |
| rdllink           -- 就绪链表节点        |
| ffd (file*, fd)   -- 红黑树键            |
| event.events      -- 感兴趣的事件掩码    |
| event.data        -- 用户数据            |
| pwqlist           -- 等待队列项链表      |
|   -> eppoll_entry                        |
|        wait       -- 挂在目标 fd 的 wq  |
|        .func = ep_poll_callback         |
+------------------------------------------+
```

---

### epoll_create：创建实例

`do_epoll_create()` 函数（`fs/eventpoll.c:2167`）：

```c
static int do_epoll_create(int flags)
{
    struct eventpoll *ep;
    ep_alloc(&ep);          // 分配并初始化 eventpoll 结构

    // 创建匿名 inode 文件（无路径，但有 file 对象）
    FD_PREPARE(fdf, O_RDWR | (flags & O_CLOEXEC),
               anon_inode_getfile("[eventpoll]", &eventpoll_fops, ep, ...));

    ep->file = fd_prepare_file(fdf);
    return fd_publish(fdf);  // 返回 fd
}
```

`ep_alloc()` 函数初始化所有字段：

```c
static int ep_alloc(struct eventpoll **pep)
{
    ep = kzalloc_obj(*ep);
    mutex_init(&ep->mtx);
    spin_lock_init(&ep->lock);
    init_waitqueue_head(&ep->wq);
    init_waitqueue_head(&ep->poll_wait);
    INIT_LIST_HEAD(&ep->rdllist);
    ep->rbr = RB_ROOT_CACHED;
    ep->ovflist = EP_UNACTIVE_PTR;  // 标记：当前不在转移状态
    ep->user = get_current_user();
    refcount_set(&ep->refcount, 1);
}
```

---

### epoll_ctl：管理监听集合

`do_epoll_ctl()` 函数（`fs/eventpoll.c:2236`）处理三种操作：

```c
int do_epoll_ctl(int epfd, int op, int fd, struct epoll_event *epds, bool nonblock)
{
    // 获取 epoll fd 和目标 fd
    CLASS(fd, f)(epfd);
    CLASS(fd, tf)(fd);

    // 目标 fd 必须支持 poll（file_can_poll）
    if (!file_can_poll(fd_file(tf)))
        return -EPERM;

    ep = fd_file(f)->private_data;

    // ADD 时检测嵌套 epoll 的环路
    if (op == EPOLL_CTL_ADD) {
        if (is_file_epoll(fd_file(tf))) {
            mutex_lock(&epnested_mutex);
            if (ep_loop_check(ep, tep) != 0)  // 环路检测
                goto error;
        }
    }

    // 在红黑树中查找
    epi = ep_find(ep, fd_file(tf), fd);

    switch (op) {
    case EPOLL_CTL_ADD:
        if (!epi)
            error = ep_insert(ep, epds, fd_file(tf), fd, full_check);
        else
            error = -EEXIST;  // 已存在
        break;
    case EPOLL_CTL_DEL:
        if (epi)
            ep_remove_safe(ep, epi);
        break;
    case EPOLL_CTL_MOD:
        if (epi && !(epi->event.events & EPOLLEXCLUSIVE))
            error = ep_modify(ep, epi, epds);
        break;
    }
}
```

---

### ep_insert：注册 fd

`ep_insert()` 函数（`fs/eventpoll.c:1564`）是 EPOLL_CTL_ADD 的核心：

```c
static int ep_insert(struct eventpoll *ep, const struct epoll_event *event,
                     struct file *tfile, int fd, int full_check)
{
    // 1. 分配 epitem
    epi = kmem_cache_zalloc(epi_cache, GFP_KERNEL);
    INIT_LIST_HEAD(&epi->rdllink);
    epi->ep = ep;
    ep_set_ffd(&epi->ffd, tfile, fd);
    epi->event = *event;
    epi->next = EP_UNACTIVE_PTR;

    // 2. 将 epitem 加入目标文件的 f_ep 哈希链表（用于文件关闭时清理）
    attach_epitem(tfile, epi);

    // 3. 插入红黑树
    ep_rbtree_insert(ep, epi);

    // 4. 初始化 poll 回调并调用目标文件的 poll()
    //    ep_ptable_queue_proc 会将 eppoll_entry 注册到目标 fd 的等待队列
    epq.epi = epi;
    init_poll_funcptr(&epq.pt, ep_ptable_queue_proc);
    revents = ep_item_poll(epi, &epq.pt, 1);  // 调用 file->poll()

    // 5. 若目标 fd 已经就绪，立即加入就绪链表
    if (revents && !ep_is_linked(epi)) {
        list_add_tail(&epi->rdllink, &ep->rdllist);
        if (waitqueue_active(&ep->wq))
            wake_up(&ep->wq);  // 唤醒 epoll_wait 等待者
    }
}
```

`ep_ptable_queue_proc()` 函数（`fs/eventpoll.c:1358`）将 `ep_poll_callback` 注册到目标 fd 的等待队列：

```c
static void ep_ptable_queue_proc(struct file *file, wait_queue_head_t *whead,
                                 poll_table *pt)
{
    pwq = kmem_cache_alloc(pwq_cache, GFP_KERNEL);
    init_waitqueue_func_entry(&pwq->wait, ep_poll_callback);
    pwq->whead = whead;
    pwq->base = epi;

    if (epi->event.events & EPOLLEXCLUSIVE)
        add_wait_queue_exclusive(whead, &pwq->wait); // 排他等待
    else
        add_wait_queue(whead, &pwq->wait);           // 普通等待
}
```

---

### ep_poll_callback：事件回调路径

当目标 fd 上发生事件时（网络数据到达、管道可读等），设备驱动调用 `wake_up()` 触发等待队列唤醒，进而调用 `ep_poll_callback()` 函数（`fs/eventpoll.c:1247`）：

```c
static int ep_poll_callback(wait_queue_entry_t *wait, unsigned mode,
                             int sync, void *key)
{
    struct epitem *epi = ep_item_from_wait(wait);
    struct eventpoll *ep = epi->ep;
    __poll_t pollflags = key_to_poll(key);

    spin_lock_irqsave(&ep->lock, flags);

    // 若 epitem 已禁用（EPOLLONESHOT 触发后），跳过
    if (!(epi->event.events & ~EP_PRIVATE_BITS))
        goto out_unlock;

    // 事件类型过滤
    if (pollflags && !(pollflags & epi->event.events))
        goto out_unlock;

    // 若正在转移就绪事件（ep_send_events），加入溢出链表
    if (READ_ONCE(ep->ovflist) != EP_UNACTIVE_PTR) {
        if (epi->next == EP_UNACTIVE_PTR) {
            epi->next = READ_ONCE(ep->ovflist);
            WRITE_ONCE(ep->ovflist, epi);  // 头插到 ovflist
        }
    } else if (!ep_is_linked(epi)) {
        // 通常情况：直接加入就绪链表
        list_add_tail(&epi->rdllink, &ep->rdllist);
    }

    // 唤醒等待在 epoll_wait() 的线程
    if (waitqueue_active(&ep->wq)) {
        if ((epi->event.events & EPOLLEXCLUSIVE) && !(pollflags & POLLFREE)) {
            // EPOLLEXCLUSIVE：仅在事件与注册掩码匹配时设置 ewake=1
            switch (pollflags & EPOLLINOUT_BITS) {
            case EPOLLIN:  ewake = (epi->event.events & EPOLLIN);  break;
            case EPOLLOUT: ewake = (epi->event.events & EPOLLOUT); break;
            default:       ewake = 1;
            }
        }
        wake_up(&ep->wq);  // 唤醒 epoll_wait 等待者
    }

    // 若该 epoll fd 本身也被其他 epoll 监听，传播唤醒
    if (waitqueue_active(&ep->poll_wait))
        ep_poll_safewake(ep, epi, pollflags & EPOLL_URING_WAKE);

    spin_unlock_irqrestore(&ep->lock, flags);
    return ewake;  // 返回 1 表示已唤醒排他等待者（EPOLLEXCLUSIVE）
}
```

#### 事件传播路径（嵌套 epoll）

```
网络包到达
    |
    v
socket->sk_data_ready()
    |
    v
wake_up() 触发 socket 等待队列
    |
    v  (eppoll_entry.wait 在 socket 等待队列中)
ep_poll_callback(epi_socket)     <- efd1 注册的回调
    |
    | 将 epi_socket 加入 efd1->rdllist
    | 调用 wake_up(&efd1->wq)
    v
ep_poll_safewake(efd1, ...)
    |
    v  (efd1 本身是 efd2 的监听对象)
ep_poll_callback(epi_efd1)       <- efd2 注册的回调
    |
    | 将 epi_efd1 加入 efd2->rdllist
    | 调用 wake_up(&efd2->wq)
    v
epoll_wait(efd2) 唤醒            <- 应用线程
```

嵌套层数限制为 `EP_MAX_NESTS = 4`（`fs/eventpoll.c:94`）。

---

### epoll_wait：收集就绪事件

`ep_poll()` 函数（`fs/eventpoll.c:1936`）是 epoll_wait 的核心：

```c
static int ep_poll(struct eventpoll *ep, struct epoll_event __user *events,
                   int maxevents, struct timespec64 *timeout)
{
    eavail = ep_events_available(ep);  // 快速检查（无锁）

    while (1) {
        if (eavail) {
            // 尝试将就绪事件转移到用户空间
            res = ep_try_send_events(ep, events, maxevents);
            if (res) return res;
        }

        if (timed_out) return 0;

        // Busy poll（网络场景优化）
        eavail = ep_busy_loop(ep);
        if (eavail) continue;

        if (signal_pending(current)) return -EINTR;

        // 加入等待队列，准备睡眠
        init_wait(&wait);
        wait.func = ep_autoremove_wake_function;

        spin_lock_irq(&ep->lock);
        __set_current_state(TASK_INTERRUPTIBLE);

        // 再次检查（避免在加入等待队列前错过事件）
        eavail = ep_events_available(ep);
        if (!eavail)
            __add_wait_queue_exclusive(&ep->wq, &wait);

        spin_unlock_irq(&ep->lock);

        if (!eavail)
            timed_out = !schedule_hrtimeout_range(to, slack, HRTIMER_MODE_ABS);

        __set_current_state(TASK_RUNNING);
        eavail = 1;  // 醒来后尝试收集事件
    }
}
```

`ep_send_events()` 函数（`fs/eventpoll.c:1763`）将就绪事件发送到用户空间：

```c
static int ep_send_events(struct eventpoll *ep,
                           struct epoll_event __user *events, int maxevents)
{
    mutex_lock(&ep->mtx);
    ep_start_scan(ep, &txlist);  // "盗取" rdllist 到 txlist，开启 ovflist 收集

    list_for_each_entry_safe(epi, tmp, &txlist, rdllink) {
        if (res >= maxevents) break;

        list_del_init(&epi->rdllink);       // 从临时就绪列表移除
        revents = ep_item_poll(epi, &pt, 1); // 再次 poll() 确认事件仍有效
        if (!revents) continue;              // LT 模式：事件已消费，跳过

        // 写入用户空间
        events = epoll_put_uevent(revents, epi->event.data, events);
        res++;

        if (epi->event.events & EPOLLONESHOT)
            epi->event.events &= EP_PRIVATE_BITS;  // 禁用，等待 MOD
        else if (!(epi->event.events & EPOLLET)) {
            // LT 模式：重新加入 rdllist，下次 epoll_wait 仍会返回
            list_add_tail(&epi->rdllink, &ep->rdllist);
        }
        // ET 模式：不重新加入 rdllist，只有下次事件变化才会通知
    }

    ep_done_scan(ep, &txlist);  // 将 ovflist 中的新事件合并回 rdllist
    mutex_unlock(&ep->mtx);
}
```

---

### LT vs ET：触发模式差异

**LT（Level Triggered，水平触发）** 是默认模式，只要条件成立（缓冲区仍有数据）就持续通知。**ET（Edge Triggered，边沿触发）** 仅在状态从"未就绪"变为"就绪"时通知一次。

| 特性     | LT                          | ET                        |
|--------|-----------------------------|-----------------------------|
| 触发条件 | fd 就绪（缓冲区非空）         | fd 状态发生变化（低→高）      |
| 多次通知 | 是（直到数据被读完）           | 否（仅变化时一次）            |
| 实现位置 | `ep_send_events()` 中重新入队 | 不重新入队                   |
| 使用要求 | 宽松                         | 必须设置 O_NONBLOCK + 循环读取 |

#### LT 模式实现（`fs/eventpoll.c:1833`）

```c
// LT 模式：报告事件后将 epi 重新加入就绪链表
// 下次 epoll_wait 时 ep_item_poll() 会再次 poll() 检查
else if (!(epi->event.events & EPOLLET)) {
    list_add_tail(&epi->rdllink, &ep->rdllist);
}
```

#### ET 模式实现

ET 模式不执行上面的 `list_add_tail()`，因此 `epi` 被移出 rdllist 后不会自动回来。下次事件到来时，`ep_poll_callback()` 才会再次将其加入 rdllist。

#### 流程对比

```
LT 模式（socket 有 100 字节数据，read 了 50 字节）：
  epoll_wait() 返回 EPOLLIN
  read(50)
  epoll_wait() 再次返回 EPOLLIN  <- 因为缓冲区仍有 50 字节
  read(50)
  epoll_wait() 阻塞

ET 模式（socket 有 100 字节数据，read 了 50 字节）：
  epoll_wait() 返回 EPOLLIN     <- 状态变化（0→100）
  read(50)
  epoll_wait() 阻塞              <- 不再通知，因为状态未变化（仍有数据）
  (剩余 50 字节永远无法读取，除非新数据到来触发 ET)
```

**ET 模式的正确用法**：在收到通知后，必须循环调用 `read()`/`recv()` 直到返回 `EAGAIN`，确保读取所有数据。

---

### 惊群问题与 EPOLLEXCLUSIVE

**惊群问题（Thundering Herd）**：多个进程/线程同时监听同一个 epoll fd（或同一个监听 socket），当有新连接到来时，所有等待者同时被唤醒，但只有一个能成功 accept()，其余浪费 CPU。

#### 传统惊群场景

```
多线程服务器（每线程调用 epoll_wait(epfd)）：

线程 1 --> epoll_wait(epfd) --> 睡眠在 ep->wq
线程 2 --> epoll_wait(epfd) --> 睡眠在 ep->wq
线程 3 --> epoll_wait(epfd) --> 睡眠在 ep->wq

新连接到来：
  ep_poll_callback() --> wake_up(&ep->wq)
  --> 唤醒所有线程（全部惊醒）
  --> 只有一个成功 accept()，其余返回 EAGAIN 后重新等待
```

#### EPOLLEXCLUSIVE 解决方案

`EPOLLEXCLUSIVE`（Linux 4.5+）标志在注册时使用 `add_wait_queue_exclusive()`（`fs/eventpoll.c:1377`），实现排他唤醒：

```c
if (epi->event.events & EPOLLEXCLUSIVE)
    add_wait_queue_exclusive(whead, &pwq->wait); // WQ_FLAG_EXCLUSIVE
else
    add_wait_queue(whead, &pwq->wait);
```

在 `ep_poll_callback()` 中（`fs/eventpoll.c:1301`），`EPOLLEXCLUSIVE` 的唤醒返回值 `ewake` 控制是否继续唤醒排他队列中的下一个等待者：

```c
if ((epi->event.events & EPOLLEXCLUSIVE) && !(pollflags & POLLFREE)) {
    switch (pollflags & EPOLLINOUT_BITS) {
    case EPOLLIN:
        if (epi->event.events & EPOLLIN) ewake = 1;
        break;
    case EPOLLOUT:
        if (epi->event.events & EPOLLOUT) ewake = 1;
        break;
    case 0:
        ewake = 1;
        break;
    }
}
// ewake=1: 等待队列唤醒机制停止唤醒后续排他等待者
// ewake=0: 继续唤醒
```

`EPOLLEXCLUSIVE` 的限制（`fs/eventpoll.c:90`）：

```c
#define EPOLLEXCLUSIVE_OK_BITS (EPOLLINOUT_BITS | EPOLLERR | EPOLLHUP | \
                                 EPOLLWAKEUP | EPOLLET | EPOLLEXCLUSIVE)
```

- 不能用于 `EPOLL_CTL_MOD`（只能在 ADD 时设置）
- 不能用于 epoll fd 作为目标（嵌套 epoll）
- 只能与 `EPOLLINOUT_BITS` 等特定标志组合

---

### eventfd：内核→用户事件通知

eventfd 提供了一种通用的事件通知机制，常与 epoll 配合使用，实现内核驱动（如 io_uring）向用户态推送事件。

#### struct eventfd_ctx

定义在 `fs/eventfd.c:30`：

```c
struct eventfd_ctx {
    struct kref kref;           // 引用计数
    wait_queue_head_t wqh;      // 等待队列（供 epoll 注册）
    __u64 count;                // 事件计数器
    unsigned int flags;         // EFD_SEMAPHORE 等
    int id;                     // IDA 分配的 ID（/proc 显示用）
};
```

#### eventfd_signal_mask：内核发送事件

```c
void eventfd_signal_mask(struct eventfd_ctx *ctx, __poll_t mask)
{
    spin_lock_irqsave(&ctx->wqh.lock, flags);
    current->in_eventfd = 1;

    if (ctx->count < ULLONG_MAX)
        ctx->count++;               // 原子递增计数器

    if (waitqueue_active(&ctx->wqh))
        wake_up_locked_poll(&ctx->wqh, EPOLLIN | mask); // 触发等待队列

    current->in_eventfd = 0;
    spin_unlock_irqrestore(&ctx->wqh.lock, flags);
}
```

#### eventfd_poll：与 epoll 集成

```c
static __poll_t eventfd_poll(struct file *file, poll_table *wait)
{
    struct eventfd_ctx *ctx = file->private_data;
    __poll_t events = 0;

    // 注册到等待队列（ep_ptable_queue_proc 会在此安装 ep_poll_callback）
    poll_wait(file, &ctx->wqh, wait);

    count = READ_ONCE(ctx->count);
    if (count > 0)         events |= EPOLLIN;   // 可读
    if (count == ULLONG_MAX) events |= EPOLLERR; // 溢出
    if (ULLONG_MAX - 1 > count) events |= EPOLLOUT; // 可写（未饱和）

    return events;
}
```

#### eventfd + epoll 集成流程

```
io_uring 完成事件
    |
    v
eventfd_signal_mask(ctx, 0)
    |
    v
ctx->count++
wake_up_locked_poll(&ctx->wqh, EPOLLIN)
    |
    v  (eppoll_entry 注册在 ctx->wqh 上)
ep_poll_callback() 被调用
    |
    v
epi 加入 ep->rdllist
wake_up(&ep->wq)
    |
    v
应用层 epoll_wait() 返回 EPOLLIN 事件
    |
    v
read(eventfd_fd) 读取并清零计数器
```

---

### epoll 嵌套与循环检测

epoll fd 可以被另一个 epoll fd 监听（嵌套），但不允许形成循环（A 监听 B，B 监听 A）。

#### 循环检测

`ep_loop_check()` 函数（`fs/eventpoll.c:2133`）在 `EPOLL_CTL_ADD` 时检测：

```c
static int ep_loop_check(struct eventpoll *ep, struct eventpoll *to)
{
    int depth, upwards_depth;

    inserting_into = ep;
    // 检测从 to 出发，向下最多能到多深
    depth = ep_loop_check_proc(to, 0);
    if (depth > EP_MAX_NESTS)
        return -1;

    // 检测从 ep 出发，向上最多能到多高
    upwards_depth = ep_get_upwards_depth_proc(ep, 0);

    // 总深度不得超过 EP_MAX_NESTS(4)
    return (depth + 1 + upwards_depth > EP_MAX_NESTS) ? -1 : 0;
}
```

#### 三级锁序

`fs/eventpoll.c:44-83` 的注释详细描述了锁策略：

```
锁获取顺序（从 1 到 3）：
  1. epnested_mutex（全局互斥锁，处理嵌套 epoll 的插入）
  2. ep->mtx（每 epoll 互斥锁，保护 rbr 和 epi 操作）
  3. ep->lock（每 epoll 自旋锁，保护 rdllist 和 ovflist）

使用原因：
  - ep->lock 用于 poll 回调（可能在 IRQ 上下文），不可睡眠
  - ep->mtx 用于事件转移（需要访问用户内存，copy_to_user 可能睡眠）
  - epnested_mutex 用于嵌套 epoll 插入（极少发生，允许全局竞争）
```

---

## 锁机制对比分析

### futex 锁层次

```
用户态：
  atomic 操作（CAS/xchg）    <- 无竞争路径，零内核开销

内核态（有竞争时）：
  hb->lock (spinlock)         <- 保护哈希桶链表
    -> pi_mutex->wait_lock    <- 保护 PI 状态（PI futex）
       -> p->pi_lock          <- 保护 pi_state_list
  task->robust_list           <- 用户态双链表（线程私有）
```

### epoll 锁层次

```
epnested_mutex (mutex)        <- 全局，保护 epoll 嵌套插入
  ep->mtx (mutex)             <- 每 epoll，保护 rbr 和操作
    ep->lock (spinlock)       <- 每 epoll，保护 rdllist/ovflist
      file->f_lock (spinlock) <- 保护 file->f_ep 链表
```

### 内存屏障使用对比

| 机制   | 屏障使用                    | 目的                          |
|------|--------------------------|-----------------------------|
| futex wait | `smp_mb__after_atomic()` (A) | waiters 递增后，确保对唤醒者可见 |
| futex wake | `smp_mb()` (B)           | 读 waiters 前，确保 futex 写入对等待者可见 |
| futex 唤醒 | `smp_store_release(&q->lock_ptr, NULL)` | 唤醒前确保出队操作完成 |
| epoll 修改 | `smp_mb()` (ep_modify 第 1733 行) | epi->event.events 写入后，确保对 poll 回调可见 |
| ep_poll_callback | `spin_lock_irqsave` | 隐含屏障，保护 rdllist 操作 |

---

## 性能特性与使用场景

### futex 性能特性

```
无竞争路径：
  lock:   1 次 atomic CAS  (约 1-5 ns)
  unlock: 1 次 atomic store (约 1-5 ns)
  系统调用次数：0

有竞争路径：
  lock:   1 次 atomic CAS（失败）+ 1 次 futex(WAIT) syscall
  unlock: 1 次 atomic store + 1 次 futex(WAKE) syscall
  系统调用次数：2（wait + wake）

PI futex 额外开销：
  - rt_mutex 操作 + 优先级链式传播
  - 通常不超过 O(n) 的优先级提升链长度
```

### epoll 性能特性

```
epoll_ctl(ADD):  O(log n)  -- 红黑树插入
epoll_ctl(DEL):  O(log n)  -- 红黑树删除
epoll_ctl(MOD):  O(log n)  -- 红黑树查找 + 修改
epoll_wait:      O(1)      -- 直接读取就绪链表头部（与监听 fd 数量无关）

事件回调路径（ep_poll_callback）：
  - 持 ep->lock (spinlock)，O(1) 时间
  - 从 IRQ 上下文安全调用

内存使用：
  - 每个监听 fd：sizeof(epitem) + sizeof(eppoll_entry) = EP_ITEM_COST
  - /proc/sys/fs/epoll/max_user_watches 限制总监听数量
```

### 适用场景总结

```
futex 适用场景：
  - POSIX 线程库（pthread_mutex, pthread_cond）
  - C++ std::mutex, std::condition_variable
  - 需要精细控制优先级：PI futex（实时系统）
  - 需要崩溃安全：robust futex（关键节区）
  - 同时等待多个条件：futex_waitv（游戏引擎、复杂并发）

epoll 适用场景：
  - 高并发网络服务器（Nginx、Redis、Node.js 事件循环）
  - 监听大量 fd（数千至数十万）
  - 与 eventfd 结合：内核→用户态异步通知（io_uring 完成事件）
  - 多线程负载均衡：EPOLLEXCLUSIVE（避免惊群）
  - 边沿触发：高性能、低延迟场景（需要正确处理 EAGAIN）
```

### 两者协同工作

在现代 Linux 应用中，futex 与 epoll 往往协同工作：

```
                     +--------------+
   工作线程 1        |   epoll fd   |       内核
   +-----------+    |   (事件环)   |   +-----------+
   | mutex     |<---|              |<--| io_uring  |
   | (futex)   |    +--------------+   | eventfd   |
   +-----------+           |           +-----------+
                           |
   工作线程 2              | epoll_wait()
   +-----------+          |
   | condvar   |<---------+
   | (futex)   |
   +-----------+

线程池模式：
  - epoll 负责监听 I/O 就绪事件
  - futex/mutex 负责保护工作队列
  - eventfd 桥接内核完成事件到 epoll
```

---

## 深度专题：futex hash 机制全解析

### 哈希表初始化

futex 全局哈希表在内核初始化阶段通过 `futex_init()` 建立（`kernel/futex/core.c` 末尾，`__initcall` 注册）。桶的数量取决于系统内存大小，通常为 256 到 65536 不等，总是 2 的幂次。

哈希表大小计算（伪码）：

```c
// 内存越大，哈希桶越多，减少冲突
nslots = max(16, roundup_pow_of_two(num_possible_cpus() * 256));
futex_hashmask = nslots - 1;
futex_hashshift = ilog2(nslots);
```

### jhash2 算法分析

futex 采用 Jenkins Hash（`jhash2()`），将 futex_key 的关键字段混合为一个 32 位哈希值。关键特性：
- 对全部输入字节敏感，任意一位变化会影响整个输出
- 计算速度快（软件实现约 5-10 ns）
- 雪崩效应强，分布均匀

哈希的输入为 `union futex_key` 中 `both.offset` 字段之前的所有字节，以 4 字节为单位：

```c
hash = jhash2((u32 *)key,
              offsetof(typeof(*key), both.offset) / sizeof(u32),
              key->both.offset);   // offset 作为初始种子
```

对于私有 futex，key 由 `(mm_struct*, address)` 组成，64 位地址被分解为两个 32 位输入。

### 哈希冲突与 plist

同一哈希桶可能有多个 futex_key 映射进来（哈希冲突），`futex_match()` 函数（`kernel/futex/futex.h:249`）用于精确比较：

```c
static inline bool futex_match(union futex_key *key1, union futex_key *key2)
{
    return (key1->both.word == key2->both.word &&
            key1->both.ptr  == key2->both.ptr  &&
            key1->both.offset == key2->both.offset);
}
```

桶内的等待队列使用 `plist`（优先级链表）而非普通链表。plist 保证最高优先级任务始终在链表头部，使 PI futex 的 `futex_top_waiter()` 操作为 O(1)。

### futex_q_lock/unlock：waiters 计数的精妙之处

`futex_q_lock()` 函数（`kernel/futex/core.c:866`）在获取 spinlock **之前**先递增 `hb->waiters`：

```c
void futex_q_lock(struct futex_q *q, struct futex_hash_bucket *hb)
{
    futex_hb_waiters_inc(hb); /* implies smp_mb(); (A) */
    q->lock_ptr = &hb->lock;
    spin_lock(&hb->lock);
}
```

这里的顺序至关重要：如果在 spin_lock 之后再递增，那么 wake 路径中读取 `waiters == 0` 就可能跳过唤醒，而等待者已经在途中但还没入队。通过在加锁前递增，确保了 wake 端读到 `waiters > 0` 后必然会获取哈希桶锁，进而看到已入队的等待者。

### 哈希桶伪共享优化

`____cacheline_aligned_in_smp` 标记（`kernel/futex/futex.h:139`）确保每个 `futex_hash_bucket` 独占一条缓存行（通常 64 字节）。这样，并发访问不同哈希桶的线程之间不会有缓存行乒乓（false sharing），是高并发场景下的关键优化。

典型的 `futex_hash_bucket` 大小估算：
```
atomic_t waiters:   4 bytes
spinlock_t lock:    4 bytes (x86 spinlock = ticket or MCS)
plist_head chain:   16 bytes (head + tail pointer)
void *priv:         8 bytes
padding:            填充到 64 字节
Total:              64 bytes (1 cache line)
```

---

## 深度专题：futex wait/wake 竞态分析

### 四种可能的竞态场景

理解 futex 的正确性需要分析四种场景，以确保不丢失任何一个 wake：

```
场景 1：waiter 先 wait，waker 后 wake（正常情况）
  CPU0: get_futex_key -> lock hb -> check val==expected -> queue -> unlock -> schedule
  CPU1:                             modify val -> wake futex -> lock hb -> dequeue -> unlock -> wake_up_q

场景 2：waker 先修改值，waiter 后检查（waiter 直接返回）
  CPU1: modify val
  CPU0: get_futex_key -> lock hb -> check val!=expected -> unlock -> return -EWOULDBLOCK
  （waiter 看到新值，无需等待，正确）

场景 3：waker 先 wake，waiter 后 wait（waiter 可能永久等待，需要防止）
  CPU1: modify val -> lock hb -> find empty chain -> unlock
  CPU0: get_futex_key -> [smp_mb A] -> lock hb -> check val!=expected -> unlock -> return
  （只要 A/B 屏障对正确，waiter 必能看到 val 已变，正确）

场景 4：waker 调用 wake 时 waiter 正在入队（最微妙）
  CPU0: ... -> [waiters++] -> [smp_mb A] -> lock hb -> check -> queue -> unlock
  CPU1: modify val -> [smp_mb B] -> read waiters -> [waiters > 0] -> lock hb -> dequeue -> wake_up_q
  （屏障 A 保证 waiters++ 在 CPU1 的 read waiters 之前可见，正确）
```

### 虚假唤醒（Spurious Wakeup）处理

Linux 内核中 `schedule()` 返回并不总是意味着有 futex 事件。虚假唤醒可能由信号或其他因素触发。`__futex_wait()` 通过调用 `futex_unqueue()` 来判断是否真正被唤醒：

```
futex_unqueue() 返回 0：已出队（被 futex_wake 正常唤醒）
futex_unqueue() 返回 1：仍在队（需要重新调度或返回错误）
```

`futex_unqueue()` 的实现（`kernel/futex/core.c:912`）使用双重检查：先检查 `plist_node_empty`，再在持锁后再次确认，处理锁指针迁移的竞态。

### futex_wait_setup 的原子性保证

`futex_wait_setup()` 的核心约束：**必须在持哈希桶锁的状态下读取用户态 futex 值**。

原因：若先读取用户值、再获取哈希桶锁，可能出现以下时序：
```
waiter: uval = *futex;  // 读到旧值
waker:  *futex = newval; futex_wake();  // 修改并唤醒（无等待者，跳过）
waiter: lock(hb); queue(); schedule();  // 进入等待，永久阻塞
```

通过在持锁状态下读取（`futex_get_value_locked()`），保证：如果 waiter 看到旧值并入队，那么 waker 的 `futex_wake()` 必然会看到非零的 `waiters` 计数，从而执行唤醒操作。

`futex_get_value_locked()` 使用 `pagefault_disable()` + `__get_user()` 组合，在禁止页错误的情况下访问用户内存。若发生页错误（返回 -EFAULT），会释放哈希桶锁，触发页错误处理，然后重试。

---

## 深度专题：futex2 多地址等待设计

### 设计动机

原始 futex 接口的局限性：

1. 只能等待单个 futex 值
2. futex 大小固定为 32 位
3. 时钟仅支持 CLOCK_MONOTONIC 和 CLOCK_REALTIME（通过标志混合，易错）
4. 没有 NUMA 亲和性支持

futex2 通过全新的系统调用系列解决这些问题，同时保持 ABI 稳定性。

### sys_futex_waitv 完整流程

```
用户调用：futex_waitv(waiters[], nr, flags, timeout, clockid)
    |
    v
futex_parse_waitv()              <- 解析并验证用户空间的 futex_waitv 数组
    |                               (kernel/futex/syscalls.c:220)
    | 将用户空间数组转换为内核 futex_vector[]
    v
futex_wait_multiple()            <- 主循环 (kernel/futex/waitwake.c:536)
    |
    +-> futex_wait_multiple_setup()  <- 两阶段入队
    |       |
    |       | 阶段 1: get_futex_key for all
    |       | 阶段 2: set_current_state + queue each
    |       v
    |   returns 0 (all queued) or 1 (already woken)
    |
    +-> futex_sleep_multiple()    <- 检查是否应该睡眠
    |       |
    |       | 遍历所有 q.lock_ptr，若任意一个为 NULL，说明已被唤醒，跳过 schedule
    |       v
    |   schedule()
    |
    +-> futex_unqueue_multiple()  <- 清理所有未被唤醒的 futex_q
            |
            | 返回被唤醒的 futex 索引（-1 表示无）
            v
        返回索引给用户空间
```

### futex_vector 结构

```c
// kernel/futex/futex.h（内部结构）
struct futex_vector {
    struct futex_waitv w;    // 来自用户空间的参数
    struct futex_q q;        // 内核等待队列条目
};
```

多地址等待的关键挑战：多个 futex 可能位于不同的哈希桶，且入队必须是"原子的"（从等待者的角度看），同时还要避免在持锁期间调用可能睡眠的 `get_user_pages()`。

两阶段设计巧妙地解决了这个问题：第一阶段允许睡眠（页错误处理），第二阶段在设置 `TASK_INTERRUPTIBLE` 后逐步持锁入队，任何一步失败都会回滚前面已入队的条目。

### futex2 与游戏引擎的关联

Wine（Windows 兼容层）和 Proton（Steam 游戏运行时）大量使用了 `futex_waitv`，因为 Windows 的 `WaitForMultipleObjects` API 允许同时等待多个同步对象。`futex_waitv` 为这类场景提供了高效的内核原语支持，避免了用户态轮询的开销。

---

## 深度专题：PI futex 与 rt_mutex 集成

### 优先级反转问题的严重性

在实时系统中，优先级反转可能导致关键任务错过截止时间，甚至在某些安全关键系统中引发灾难性后果。著名的 Mars Pathfinder 任务曾因优先级反转导致系统频繁重置。

Linux 的 PI futex 通过与内核 `rt_mutex` 集成，提供了 POSIX 标准要求的优先级继承语义。

### PI futex 用户空间协议

用户空间 futex 字的格式（PI 模式特有）：

```
  31        30        29-0
  +----+-----+-----------------+
  |WAIT|ODIED|   TID (30 bits) |
  +----+-----+-----------------+

  FUTEX_WAITERS  (bit 31): 有等待者，解锁时必须进入内核
  FUTEX_OWNER_DIED (bit 30): 持锁者已死亡，需要锁恢复
  FUTEX_TID_MASK (bits 0-29): 持锁线程的 TID
```

加锁的用户态快速路径：

```c
// glibc 实现（简化）
static int __lll_lock(int *futex, int private)
{
    int val = 0;
    // 无竞争：CAS 0 -> TID
    if (__atomic_compare_exchange_n(futex, &val, gettid(), false,
                                    __ATOMIC_ACQUIRE, __ATOMIC_RELAXED))
        return 0;
    // 有竞争：进入内核
    return syscall(SYS_futex, futex, FUTEX_LOCK_PI2, 0, NULL, NULL, 0);
}
```

### futex_lock_pi_atomic 详解

`futex_lock_pi_atomic()` 函数（`kernel/futex/pi.c:515`）是 PI futex 的原子加锁核心，处理多种状态：

```
状态机（uval 的不同情况）：
                          [uval == 0]
                              |
                    [内核尝试 CAS: 0 -> TID]
                              |
                         CAS 成功 -> 返回 1（已持锁）

                    [uval == TID（自己）]
                              |
                    检测死锁 -> 返回 -EDEADLK

                    [uval 有 TID（他人）]
                              |
                    top_waiter = futex_top_waiter(hb, key)
                              |
               +--------------+--------------+
               |                             |
        [top_waiter 存在]             [无等待者]
               |                             |
        attach_to_pi_state()          attach_to_pi_owner()
               |                             |
        设置 FUTEX_WAITERS 位          创建新 pi_state
               |
         返回 0（需要等待）
```

### rt_mutex 优先级继承链

PI futex 的关键是将等待关系传播到 rt_mutex 层：

```
high_prio_task (prio=99) 等待 futex_A
    |
    v
pi_state->pi_mutex （rt_mutex）
    |
    | rt_mutex_adjust_prio_chain()
    v
low_prio_task (prio=10) 持有 futex_A，临时提升到 prio=99
    |
    | 若 low_prio_task 自身也在等待其他 rt_mutex
    v
    继续传播优先级提升（链式传播，最长链 RT_MUTEX_MAX_CHAINWALK=4）
```

优先级提升通过 `rt_mutex_setprio()` 实现，该函数修改任务的调度优先级，使低优先级持锁者能够抢占中等优先级任务，从而尽快完成临界区，释放锁。

### PI futex 状态验证矩阵

`kernel/futex/pi.c:113-196` 中包含详细的状态验证表格，描述了 10 种有效/无效的等待者与 pi_state 组合。内核在每次获取 pi_state 引用时都会执行这些检查，确保状态一致性。这对于防止恶意用户空间或 buggy 程序破坏内核 PI 状态链至关重要。

---

## 深度专题：epoll 红黑树详细实现

### ep_rbtree_insert 的键比较

`ep_rbtree_insert()` 函数（`fs/eventpoll.c:1385`）使用 `(file*, fd)` 二元组作为键：

```c
static void ep_rbtree_insert(struct eventpoll *ep, struct epitem *epi)
{
    int kcmp;
    struct rb_node **p = &ep->rbr.rb_root.rb_node, *parent = NULL;
    struct epitem *epic;
    bool leftmost = true;

    while (*p) {
        parent = *p;
        epic = rb_entry(parent, struct epitem, rbn);
        kcmp = ep_cmp_ffd(&epi->ffd, &epic->ffd);  // 比较 (file*, fd)
        if (kcmp > 0) {
            p = &parent->rb_right;
            leftmost = false;
        } else
            p = &parent->rb_left;
    }
    rb_link_node(&epi->rbn, parent, p);
    rb_insert_color_cached(&epi->rbn, &ep->rbr, leftmost);
}
```

`ep_cmp_ffd()` 比较规则（`fs/eventpoll.c`，inline 函数）：
1. 先比较 `file` 指针（数值大小）
2. 若相同，再比较 `fd` 数值

注意：使用 `rb_root_cached` 而非 `rb_root`，缓存了最左节点（最小键），使得快速查找最小元素为 O(1)，虽然 epoll 并未使用这一优化，但这是标准的 Linux 红黑树优化。

### 为什么用 (file*, fd) 而不仅仅用 fd？

一个 fd 可以通过 `dup()`、`dup2()` 或 `fork()` 被多个 fd 引用同一个 `file` 对象。epoll 使用 `(file*, fd)` 而不仅用 fd，是因为：
- 同一个文件可以被多个 fd 引用
- epoll 监听的是某个特定的 `(file, fd)` 对，而不是文件本身

这个设计有一个微妙的副作用：当 fd 被关闭并重新打开（新 `file` 对象），即使 fd 数值相同，epoll 也不会再触发回调，因为旧的 `eppoll_entry` 关联的是旧 `file` 的等待队列。

### rb_root_cached 和最左节点缓存

```c
struct rb_root_cached {
    struct rb_root rb_root;
    struct rb_node *rb_leftmost;  // 缓存最左节点
};
```

`rb_insert_color_cached()` 在插入后维护 `rb_leftmost`，若新节点成为最左节点（`leftmost=true`），则更新缓存。这在事件调度场景中有用，但 epoll 实际上不依赖最小键查找，此优化主要是复用标准 API 的规范写法。

### ep_find：红黑树查找

`ep_find()` 函数通过二分查找在红黑树中定位 `epitem`：

```
ep_find(ep, file, fd):
    node = ep->rbr.rb_root.rb_node
    while node:
        epic = rb_entry(node, epitem, rbn)
        cmp = ep_cmp_ffd((file, fd), epic->ffd)
        if cmp == 0: return epic   // 找到
        elif cmp < 0: node = node->rb_left
        else: node = node->rb_right
    return NULL
```

时间复杂度 O(log n)，n 为注册的 fd 数量。

---

## 深度专题：epoll 事件转移机制与 ovflist

### ep_start_scan / ep_done_scan

事件转移使用"双缓冲"技术，通过 `ovflist` 解决并发问题：

```
ep_start_scan(ep, txlist):
    spin_lock_irq(&ep->lock)
    list_splice_init(&ep->rdllist, txlist)  // 将 rdllist 挪到 txlist
    WRITE_ONCE(ep->ovflist, NULL)           // 开启 ovflist 收集（NULL != EP_UNACTIVE_PTR）
    spin_unlock_irq(&ep->lock)

    // 此时 rdllist 为空，ovflist 收集新事件

ep_done_scan(ep, txlist):
    spin_lock_irq(&ep->lock)
    // 将 ovflist 中的事件合并回 rdllist
    for epi in ovflist:
        list_add_tail(&epi->rdllink, &ep->rdllist)
    WRITE_ONCE(ep->ovflist, EP_UNACTIVE_PTR)  // 关闭 ovflist 收集
    // 将 txlist 中未被消费的事件放回 rdllist
    list_splice(txlist, &ep->rdllist)
    spin_unlock_irq(&ep->lock)
```

时序图：

```
时刻 1: epoll_wait 开始，rdllist = [A, B, C]

时刻 2: ep_start_scan: txlist=[A,B,C], rdllist=[], ovflist 开启

时刻 3: 处理 txlist 中的事件 A, B, C（可能 copy_to_user，此时释放锁）

时刻 4: 期间 ep_poll_callback 被调用，新事件 D 到达
        -> ovflist != EP_UNACTIVE_PTR，D 加入 ovflist

时刻 5: ep_done_scan: 将 ovflist 的 D 合并到 rdllist
        最终 rdllist = [D]（若 A,B,C 已发送给用户，LT 模式下 A,B,C 也会重新加入）
```

### ovflist 的线程安全设计

`ovflist` 是一个无锁单链表（使用 `READ_ONCE/WRITE_ONCE`），在事件转移期间由 `ep->lock` 和 `ep->mtx` 协同保护：

- `ep_poll_callback()` 在 `ep->lock` 内将 epi 加入 `ovflist`（头插法）
- `ep_done_scan()` 在 `ep->lock` 内将 `ovflist` 刷新到 `rdllist`
- 两个操作互斥，不存在并发写入 `ovflist` 的问题

`EP_UNACTIVE_PTR = (void*)-1L` 是一个特殊的哨兵值，用于区分"不在转移状态"（不应使用 ovflist）和"转移中但 ovflist 为空"（NULL）两种情况。

### EPOLLONESHOT 的禁用机制

`EPOLLONESHOT` 标志（类似 Nginx 使用）允许一次性事件：触发后自动禁用，需要通过 `EPOLL_CTL_MOD` 重新激活：

```c
// ep_send_events() 中（fs/eventpoll.c:1831）
if (epi->event.events & EPOLLONESHOT)
    epi->event.events &= EP_PRIVATE_BITS;  // 清除用户位，只保留内部标志
```

禁用后，`ep_poll_callback()` 在检查 `!(epi->event.events & ~EP_PRIVATE_BITS)` 时会直接跳过，不再将 epi 加入 rdllist 或 ovflist，直到用户调用 `epoll_ctl(MOD)` 重新设置事件掩码。

---

## 深度专题：io_uring 与 epoll 对比和互补

### io_uring 的核心设计

io_uring（Linux 5.1+，由 Jens Axboe 设计）是 Linux 最新的异步 I/O 框架，使用共享内存环形队列（SQ/CQ）实现用户态与内核的零拷贝通信：

```
用户空间                    内核空间
+------------------+       +------------------+
| SQ (提交队列)     |-----> | io_uring_enter() |
| sqe[0..n-1]      |       | 处理 SQE         |
+------------------+       +------------------+
                                    |
+------------------+       +------------------+
| CQ (完成队列)     |<----- | 完成通知          |
| cqe[0..n-1]      |       | 写入 CQE         |
+------------------+       +------------------+
         ^
         | 轮询或 eventfd 通知
         |
    应用程序读取 CQ
```

### io_uring 与 epoll 的功能对比

| 特性             | epoll                          | io_uring                        |
|--------------|-------------------------------|--------------------------------|
| 主要用途         | 就绪通知（被动等待）              | 异步 I/O 提交和完成（主动发起）       |
| 操作模型         | 就绪驱动（fd 就绪才 read/write）   | 完成驱动（提交 I/O 请求，等待完成）    |
| 系统调用次数       | 至少 2 次（epoll_wait + read）   | 理想情况 0 次（SQPOLL 模式）        |
| 支持的操作类型      | 仅文件就绪通知                   | read/write/fsync/accept/send/recv 等全部操作 |
| 内存拷贝         | 事件结构拷贝到用户空间             | SQE/CQE 共享内存，零拷贝           |
| 内核版本要求       | 2.5.44+                       | 5.1+（成熟功能需 5.6+）            |
| NUMA 支持       | 否                            | 可通过 IORING_SETUP_SQPOLL 绑定 CPU |

### io_uring 集成 epoll 操作

`io_uring/epoll.c` 提供了将 epoll 操作异步化的接口：

```c
// io_uring/epoll.c:29 - 异步 epoll_ctl
int io_epoll_ctl_prep(struct io_kiocb *req, const struct io_uring_sqe *sqe);
int io_epoll_ctl(struct io_kiocb *req, unsigned int issue_flags);

// io_uring/epoll.c:67 - 异步 epoll_wait
int io_epoll_wait_prep(struct io_kiocb *req, const struct io_uring_sqe *sqe);
int io_epoll_wait(struct io_kiocb *req, unsigned int issue_flags);
```

`io_epoll_ctl()` 直接调用 `do_epoll_ctl()`，并在需要时以非阻塞方式执行：

```c
int io_epoll_ctl(struct io_kiocb *req, unsigned int issue_flags)
{
    struct io_epoll *ie = io_kiocb_to_cmd(req, struct io_epoll);
    bool force_nonblock = issue_flags & IO_URING_F_NONBLOCK;

    ret = do_epoll_ctl(ie->epfd, ie->op, ie->fd, &ie->event, force_nonblock);
    if (force_nonblock && ret == -EAGAIN)
        return -EAGAIN;  // 通知 io_uring 需要异步重试
    ...
}
```

### EPOLL_URING_WAKE 标志

`fs/eventpoll.c:1330` 中的 `EPOLL_URING_WAKE` 是一个内部标志，用于标识唤醒来自 io_uring 上下文：

```c
if (waitqueue_active(&ep->poll_wait))
    ep_poll_safewake(ep, epi, pollflags & EPOLL_URING_WAKE);
```

io_uring 在唤醒 epoll 等待队列时使用 `EPOLL_URING_WAKE | EPOLLIN` 作为 key（`io_uring/io_uring.h:409`）：

```c
// io_uring 内部唤醒 epoll 的方式
__wake_up(wq, TASK_NORMAL, 0, poll_to_key(EPOLL_URING_WAKE | EPOLLIN));
```

`ep_poll_safewake()` 在传播唤醒时，若设置了 `EPOLL_URING_WAKE`，会使用不同的唤醒路径以避免潜在的锁序问题（io_uring 持有内部锁时调用 epoll 的唤醒机制）。

### 两者互补的最佳实践

epoll 和 io_uring 并非竞争关系，而是各自擅长不同场景，往往组合使用：

```
架构 1：高性能网络服务器（完全 io_uring）
  io_uring SQE: IORING_OP_ACCEPT -> 异步接受新连接
  io_uring SQE: IORING_OP_RECV   -> 异步接收数据
  io_uring SQE: IORING_OP_SEND   -> 异步发送数据
  io_uring SQE: IORING_OP_CLOSE  -> 异步关闭连接
  -> 极少或零系统调用，最高吞吐量

架构 2：混合模式（epoll 监听，io_uring 执行）
  epoll_wait() -> 发现 socket 就绪
  io_uring SQE: IORING_OP_RECV -> 异步读取数据
  -> 兼容现有 epoll 代码，逐步迁移

架构 3：纯 epoll（兼容性最好）
  epoll_wait() -> socket 就绪
  read()/write() -> 同步 I/O
  -> 适合中低并发，代码最简单

性能排序（高并发网络 I/O）：
  io_uring SQPOLL > io_uring + io_uring > epoll + io_uring > epoll + sync I/O
```

### io_uring eventfd 通知机制

io_uring 通过 eventfd 与 epoll 集成，实现完成事件的 epoll 监听：

```c
// io_uring/eventfd.c:46
eventfd_signal_mask(ev_fd->cq_ev_fd, EPOLL_URING_WAKE);
```

用户空间流程：

```c
// 1. 创建 io_uring 实例
io_uring_setup(ENTRIES, &params) -> ring_fd

// 2. 创建 eventfd
efd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC)

// 3. 将 eventfd 注册到 io_uring
io_uring_register(ring_fd, IORING_REGISTER_EVENTFD, &efd, 1)

// 4. 将 eventfd 注册到 epoll
epoll_ctl(epfd, EPOLL_CTL_ADD, efd, &ev)

// 5. epoll_wait 等待 io_uring 完成通知
epoll_wait(epfd, events, MAX_EVENTS, -1)
    -> 返回 efd 的 EPOLLIN 事件

// 6. 读取并处理 CQ
io_uring_peek_cqe(ring, &cqe)
read(efd, &cnt, 8)  // 清除 eventfd 计数
```

---

## 深度专题：futex 与 epoll 在实际框架中的应用

### glibc pthread_mutex_t 的 futex 实现

glibc 的 `pthread_mutex_lock()` 使用了三态 futex 协议（`nptl/pthread_mutex_lock.c`）：

```
futex 字状态：
  0 -> 未锁定
  1 -> 锁定，无等待者
  2 -> 锁定，有等待者

lock():
  CAS(0 -> 1)  -> 成功：无竞争加锁
  CAS(1 -> 2)  -> 失败（已有人持锁）：
  futex(WAIT, &futex, 2)  -> 等待直到 futex != 2

unlock():
  atomic_sub() -> 若结果为 1（之前无等待者），直接返回
  atomic_set(0) + futex(WAKE, 1)  -> 有等待者，唤醒一个
```

三态协议的优势：`unlock()` 时通过检查是否有等待者（futex==2），决定是否需要调用 `futex(WAKE)` 系统调用，进一步减少系统调用次数。

### Nginx 的 epoll 事件循环

Nginx 使用 epoll 作为其事件驱动模型（`src/event/modules/ngx_epoll_module.c`）：

```
ngx_epoll_process_events():
    events = epoll_wait(ep, event_list, nevents, timer)

    for each event in event_list:
        if event.events & (EPOLLERR | EPOLLHUP):
            c->read->ready = 1; c->write->ready = 1
        if event.events & EPOLLIN:
            rev->ready = 1
            rev->handler(rev)   // 调用读事件处理函数
        if event.events & EPOLLOUT:
            wev->ready = 1
            wev->handler(wev)   // 调用写事件处理函数
```

Nginx 多进程模型下的惊群问题解决方案演进：

```
Nginx < 1.9.1：  进程间通过 accept_mutex 互斥（glibc futex 实现）
                 -> 一次只有一个进程调用 accept()，避免惊群

Nginx 1.9.1+：   支持 SO_REUSEPORT（内核负载均衡）
                 -> 每个 worker 监听独立的 socket，无惊群

Nginx + Linux 4.5+：可使用 EPOLLEXCLUSIVE
                 -> 内核级别的排他唤醒，无需用户态互斥
```

### Redis 的单线程 epoll 模型

Redis 使用 `ae`（异步事件）库封装了 epoll，实现简洁高效的单线程事件循环：

```
aeMain():
    while !stop:
        aeProcessEvents()

aeProcessEvents():
    // 计算最近定时器超时时间
    tvp = aeSearchNearestTimer()

    // 等待 I/O 事件
    numevents = aeApiPoll(tvp)    // -> epoll_wait()

    // 处理时间事件（定时器）
    processTimeEvents()

    // 处理 I/O 事件
    for i in range(numevents):
        fe = eventLoop->events[fired[i].fd]
        if fired[i].mask & AE_READABLE:
            fe->rfileProc(fe)
        if fired[i].mask & AE_WRITABLE:
            fe->wfileProc(fe)
```

Redis 的高性能来自于：
1. 单线程避免了锁竞争（无 futex 开销）
2. epoll 的 O(1) 事件通知
3. 纯内存操作，I/O 主要是网络（适合 epoll 就绪模型）

### Go 运行时的网络轮询器（netpoller）

Go 的 goroutine 调度器在 Linux 上基于 epoll 实现网络 I/O 的异步化（`runtime/netpoll_epoll.go`）：

```
// Go 网络轮询器（简化）
netpoll(delay int64) gList:
    events = epoll_wait(epfd, events, 128, delay_ms)
    for ev in events:
        pd = (*pollDesc)(ev.data)
        // 检查读/写就绪
        if ev.events & (EPOLLIN | EPOLLRDHUP | EPOLLHUP | EPOLLERR):
            netpollready(pd, EPOLLIN)
        if ev.events & EPOLLOUT:
            netpollready(pd, EPOLLOUT)
        // 唤醒等待该 fd 的 goroutine
```

Go 运行时将阻塞的 goroutine（`net.Read()`、`net.Write()`）转换为：
1. 将 fd 注册到 epoll（ET 模式）
2. goroutine 让出 P（调度器线程）进入等待
3. `netpoller` 协程循环调用 `epoll_wait()`
4. fd 就绪时唤醒对应的 goroutine

这使 Go 的网络代码看起来是同步的，实际上是完全异步的——这正是 futex（用于 goroutine 调度同步）和 epoll（用于 I/O 就绪通知）协作的典型范例。

### libuv 与 Node.js 事件循环

Node.js 底层使用 libuv 实现事件循环，在 Linux 上基于 epoll：

```
uv_run(loop, mode):
    while alive:
        // 1. 处理待执行的微任务
        run_pending_callbacks()

        // 2. 处理 I/O 事件（epoll_wait）
        uv__io_poll(loop, timeout)
            epoll_wait(loop->backend_fd, events, ARRAY_SIZE(events), timeout)
            for ev in events:
                handle->cb(handle, ev.events, ...)

        // 3. 处理 check 阶段回调（setImmediate）
        run_check_callbacks()

        // 4. 处理 close 回调
        run_closing_callbacks()
```

Node.js 的单线程特性意味着所有同步代码都在一个线程运行，通过 libuv 的线程池处理 CPU 密集型或阻塞 I/O 操作，结果通过 `eventfd` + `epoll` 通知主线程。

---

## 附录：关键文件速查

| 文件路径 | 内容 |
|---------|------|
| `kernel/futex/core.c` | futex 哈希、get_futex_key、handle_futex_death、NUMA 路由、futex_q_lock/unlock |
| `kernel/futex/waitwake.c` | futex_wait_setup、futex_do_wait、futex_wake、futex_wait_multiple_setup、futex_sleep_multiple |
| `kernel/futex/pi.c` | futex_pi_state、pi_state_update_owner、attach_to_pi_state、futex_lock_pi_atomic |
| `kernel/futex/requeue.c` | futex_requeue、requeue_futex、Q_REQUEUE_PI_* 状态机 |
| `kernel/futex/syscalls.c` | sys_futex、sys_futex_waitv、futex_parse_waitv、robust list 系统调用 |
| `kernel/futex/futex.h` | futex_q、futex_hash_bucket、futex_pi_state、futex_match 定义 |
| `include/linux/futex.h` | union futex_key、futex_init_task |
| `include/uapi/linux/futex.h` | FUTEX_* 操作码、futex_waitv、robust_list_head、FUTEX2_* 标志 |
| `fs/eventpoll.c` | eventpoll、epitem、eppoll_entry、ep_insert、ep_poll_callback、ep_poll、ep_send_events、ep_loop_check |
| `fs/eventfd.c` | eventfd_ctx、eventfd_signal_mask、eventfd_poll |
| `io_uring/epoll.c` | io_epoll_ctl_prep、io_epoll_ctl、io_epoll_wait_prep、io_epoll_wait |
| `io_uring/eventfd.c` | io_uring 的 eventfd 信号机制，EPOLL_URING_WAKE 使用 |

---

## 附录：重要常量速查

| 常量 | 值 | 位置 | 含义 |
|------|-----|------|------|
| `EP_MAX_NESTS` | 4 | `fs/eventpoll.c:94` | epoll 最大嵌套深度 |
| `EP_UNACTIVE_PTR` | `(void*)-1L` | `fs/eventpoll.c:98` | ovflist 非激活哨兵 |
| `EP_PRIVATE_BITS` | `EPOLLWAKEUP\|ONESHOT\|ET\|EXCLUSIVE` | `fs/eventpoll.c:86` | epoll 内部保留位 |
| `FUTEX_WAITERS` | `0x80000000` | `include/uapi/linux/futex.h` | PI futex 有等待者标志 |
| `FUTEX_OWNER_DIED` | `0x40000000` | `include/uapi/linux/futex.h` | robust futex 持锁者已死 |
| `FUTEX_TID_MASK` | `0x3fffffff` | `include/uapi/linux/futex.h` | PI futex TID 掩码 |
| `FUTEX_BITSET_MATCH_ANY` | `0xffffffff` | `include/uapi/linux/futex.h` | 匹配所有位掩码 |
| `MAX_RT_PRIO` | 100 | `include/linux/sched/prio.h` | 非 RT 线程在 futex plist 中的优先级 |
| `FUTEX_WAITV_MAX` | 128 | `include/uapi/linux/futex.h` | futex_waitv 最大条目数 |

---

## 附录：调试与诊断

### futex 诊断

```bash
# 查看进程的 robust futex 列表
cat /proc/<pid>/status | grep -i futex

# 查看 futex 等待信息（需要 CONFIG_FUTEX_DEBUG）
cat /proc/locks

# perf 分析 futex 系统调用
perf stat -e syscalls:sys_enter_futex ./your_program

# strace 跟踪 futex 系统调用
strace -e futex ./your_program

# 查看 PI futex 的优先级提升
cat /proc/<pid>/sched | grep prio
```

### epoll 诊断

```bash
# 查看进程打开的 epoll fd
ls -la /proc/<pid>/fd/ | grep eventpoll

# 查看 epoll 监听的 fd 数量（通过 /proc/pid/fdinfo）
cat /proc/<pid>/fdinfo/<epoll_fd>

# 全局 epoll 监听数量统计
cat /proc/sys/fs/epoll/max_user_watches

# 查看当前用户已使用的 epoll watch 数量
# (需要 CONFIG_EPOLL_DEBUG 或通过 /proc 间接获取)

# perf 分析 epoll_wait
perf stat -e syscalls:sys_enter_epoll_wait ./your_server

# 统计 epoll 事件触发频率
perf record -e syscalls:sys_exit_epoll_wait -a sleep 5
perf report
```

---

*由 Claude Code 分析生成*

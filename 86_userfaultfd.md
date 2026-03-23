# Linux 内核 userfaultfd 机制深度分析

## 目录

1. [设计背景与目标](#1-设计背景与目标)
2. [整体架构](#2-整体架构)
3. [核心数据结构](#3-核心数据结构)
4. [系统调用与文件描述符创建](#4-系统调用与文件描述符创建)
5. [注册区域：UFFDIO_REGISTER](#5-注册区域uffdio_register)
6. [缺页处理流程：handle_userfault](#6-缺页处理流程handle_userfault)
7. [事件消息格式：uffd_msg](#7-事件消息格式uffd_msg)
8. [三种故障模式详解](#8-三种故障模式详解)
9. [用户态响应操作：ioctl 接口完整列表](#9-用户态响应操作ioctl-接口完整列表)
10. [写保护模式（WP）深度分析](#10-写保护模式wp深度分析)
11. [Minor Fault 模式](#11-minor-fault-模式)
12. [内存操作辅助层：mm/userfaultfd.c](#12-内存操作辅助层mmuserfaultfdc)
13. [非阻塞模式与 epoll 集成](#13-非阻塞模式与-epoll-集成)
14. [生命周期管理与非协作事件](#14-生命周期管理与非协作事件)
15. [QEMU 热迁移应用](#15-qemu-热迁移应用)
16. [UFFD 与 CRIU（Checkpoint/Restore）](#16-uffd-与-criucheckpointrestore)
17. [内核内部 userfaultfd 事件](#17-内核内部-userfaultfd-事件)
18. [安全限制与访问控制](#18-安全限制与访问控制)
19. [性能考量与优化](#19-性能考量与优化)
20. [UFFD 与 KSM 的交互](#20-uffd-与-ksm-的交互)
21. [调试与监控](#21-调试与监控)
22. [总结](#22-总结)

---

## 1. 设计背景与目标

### 1.1 传统缺页处理的局限

Linux 内核的缺页异常（page fault）处理传统上完全由内核控制：当进程访问一个尚未映射的虚拟地址，CPU 触发缺页异常，控制权转入内核的 `do_fault()`/`do_anonymous_page()` 等路径，由内核分配物理页并建立页表映射，随后恢复进程执行。这一机制对普通应用完全透明，但对于需要精细控制内存状态的系统而言，却存在根本性的不足。

**传统 SIGSEGV 信号的局限性**

在 userfaultfd 出现之前，用户态程序若想拦截内存访问，只能通过 `SIGSEGV` 信号或 `mprotect()` + 信号处理器的组合。这种方式有几个严重缺陷：

1. **信号处理器的限制**：信号处理器只能调用异步信号安全函数（async-signal-safe），无法使用 `malloc()`、锁等常用原语，极大地限制了处理逻辑的复杂度。

2. **无法区分原因**：`SIGSEGV` 信号无法区分"未映射"、"写保护"、"Minor fault"三种不同情形，需要额外分析 `/proc/self/maps` 等信息。

3. **单线程瓶颈**：信号是针对单个线程的，无法天然地把处理逻辑委托给另一个专用监控线程或外部进程。

4. **语义混淆**：`SIGSEGV` 既用于合法的页管理，也用于真正的非法访问（如空指针解引用），处理器需要自行区分，逻辑复杂且容易出错。

**具体使用场景中的痛点**

- **QEMU/KVM 热迁移（Live Migration）**：源主机需要边迁移内存边让虚拟机继续运行。若 Guest 访问了尚未迁移到目标主机的页面，需要即时从源端拉取。传统方式必须在内核驱动层（如 KVM 模块）完成，实现复杂且可移植性差。
- **用户态 checkpoint/restore（CRIU）**：恢复进程时需要按需填充内存页；若所有页面立即加载，恢复时间过长，影响应用的快速启动（特别是容器启动场景）。
- **用户态内存管理器**：研究性操作系统（如 Dune、gVisor）希望在用户空间实现自定义的页替换策略、透明大页管理，需要在用户态细粒度感知内存缺页事件。
- **懒加载（Lazy Loading）**：大型应用（数据库、科学计算）希望仅在真正访问时才从文件或网络加载数据，传统 `mmap` + `madvise(MADV_POPULATE_READ)` 无法满足细粒度需求。

### 1.2 userfaultfd 的解决方案

userfaultfd（以下简称 uffd）由 Andrea Arcangeli 主导设计，最早于 2015 年合入主线（Linux 4.3），核心思路是：

> **将缺页异常的处理权从内核转交给用户态进程，由用户态决定如何响应（填充数据、补零、继续映射等）。**

触发缺页的线程被挂起（睡眠在等待队列），内核通过 uffd 文件描述符将缺页事件通知给监控进程（可以是同一进程的另一个线程，也可以是独立的监控进程），监控进程读取事件、准备好数据，再通过 ioctl 命令指示内核完成页表安装并唤醒挂起线程。

userfaultfd 相比 SIGSEGV 方式的核心优势：
- 监控逻辑运行在独立线程/进程中，可使用任意系统调用和库函数
- 精确区分 MISSING / WP / MINOR 三种缺页原因
- 支持跨进程监控（一个进程监控另一个进程的内存）
- 支持 epoll/select 多路复用，可在一个 handler 中管理多个 uffd 实例
- 内核保证了正确的同步语义，用户态无需处理复杂的并发问题

**三种监控模式**（定义于 `include/uapi/linux/userfaultfd.h:26`）：

| 模式 | 标志位 | 触发条件 | 典型用途 |
|------|--------|----------|---------|
| MISSING | `UFFDIO_REGISTER_MODE_MISSING` | 访问尚无物理页的地址（PTE 为空） | 懒加载、post-copy 迁移 |
| WP（写保护）| `UFFDIO_REGISTER_MODE_WP` | 写入被标记为写保护的已存在页面 | 脏页追踪、pre-copy 迁移 |
| MINOR | `UFFDIO_REGISTER_MODE_MINOR` | 访问已有 page cache 但 PTE 尚未建立的 shmem/hugetlb 地址 | Guest 内存迁移、shmem 共享优化 |

---

## 2. 整体架构

### 2.1 系统组件图

```
用户空间 (User Space)
+------------------------------------------------------------------------+
|                                                                        |
|  监控线程 / 监控进程 (uffd handler)                                    |
|                                                                        |
|  +---------------+  read(uffd_fd)  +---------------------------+       |
|  |               | <-------------- | 阻塞/非阻塞读取 uffd_msg  |       |
|  |  uffd fd      |                 +---------------------------+       |
|  | (anon inode)  |                                                     |
|  |               |  ioctl(UFFDIO_COPY / UFFDIO_ZEROPAGE /             |
|  |               |         UFFDIO_CONTINUE / UFFDIO_WRITEPROTECT /    |
|  +---------------+         UFFDIO_MOVE / UFFDIO_POISON)               |
|        |                                                               |
|        v                                                               |
|  +---------------------+    +--------------------------------------+   |
|  | 被监控进程           |    | fault线程:                           |   |
|  | (目标进程)           |    |   1. 触发缺页异常                    |   |
|  | - 注册了 uffd 的     |    |   2. 内核挂起于 fault_pending_wqh   |   |
|  |   内存区域           |    |   3. 等待用户态处理完成后唤醒        |   |
|  +---------------------+    +--------------------------------------+   |
|                                                                        |
+------------------------------------------------------------------------+
         |                               |
         | userfaultfd(2) / ioctl        | 缺页陷入内核 (page fault)
         v                               v
+------------------------------------------------------------------------+
|  内核空间 (Kernel Space)                                               |
|                                                                        |
|  fs/userfaultfd.c                                                      |
|  +------------------------------+                                      |
|  | userfaultfd_ctx               |                                     |
|  |  fault_pending_wqh -----------+---> 待处理缺页等待队列              |
|  |  fault_wqh         -----------+---> 已读取（处理中）缺页等待队列    |
|  |  event_wqh         -----------+---> 非协作事件等待队列              |
|  |  fd_wqh            -----------+---> poll/read 等待队列              |
|  |  mm  --------------------------+---> struct mm_struct               |
|  |  features / flags              |                                     |
|  |  mmap_changing (atomic_t)      |                                     |
|  +------------------------------+                                      |
|                                                                        |
|  mm/fault.c                                                            |
|  handle_pte_fault()                                                    |
|    -> userfaultfd_missing() / userfaultfd_wp() / userfaultfd_minor()   |
|    -> handle_userfault(vmf, reason)   [fs/userfaultfd.c:381]           |
|         -> 构造 uffd_msg (userfault_msg)                               |
|         -> __add_wait_queue(&ctx->fault_pending_wqh, &uwq.wq)         |
|         -> wake_up_poll(&ctx->fd_wqh, EPOLLIN)                        |
|         -> schedule()  [挂起当前线程]                                  |
|         -> [唤醒后] userfaultfd_ctx_put(ctx)                           |
|                                                                        |
|  mm/userfaultfd.c                                                      |
|  mfill_atomic_copy / mfill_atomic_zeropage / mfill_atomic_continue    |
|  mwriteprotect_range / uffd_wp_range / mfill_atomic_poison            |
|                                                                        |
+------------------------------------------------------------------------+
```

### 2.2 数据流时序概览

```
fault线程          内核                    uffd handler
   |                 |                          |
   |--访问未映射地址->|                          |
   |                 |--构造uffd_msg----------->|
   |                 |--挂起fault线程           |
   |                 |  (fault_pending_wqh)     |
   |                 |                          |--read(uffd_fd)-->
   |                 |                          |  获取uffd_msg
   |                 |                          |
   |                 |                          |--准备数据/填充内存
   |                 |                          |
   |                 |<--ioctl(UFFDIO_COPY)-----|
   |                 |  安装PTE                 |
   |                 |--唤醒fault线程---------->|
   |<--继续执行-------|                          |
```

---

## 3. 核心数据结构

### 3.1 `userfaultfd_ctx` — 核心上下文

定义于 `include/linux/userfaultfd_k.h:49`：

```c
struct userfaultfd_ctx {
    /* waitqueue head for the pending (i.e. not read) userfaults */
    wait_queue_head_t fault_pending_wqh;
    /* waitqueue head for the userfaults */
    wait_queue_head_t fault_wqh;
    /* waitqueue head for the pseudo fd to wakeup poll/read */
    wait_queue_head_t fd_wqh;
    /* waitqueue head for events */
    wait_queue_head_t event_wqh;
    /* a refile sequence protected by fault_pending_wqh lock */
    seqcount_spinlock_t refile_seq;
    /* pseudo fd refcounting */
    refcount_t refcount;
    /* userfaultfd syscall flags */
    unsigned int flags;
    /* features requested from the userspace */
    unsigned int features;
    /* released */
    bool released;
    /* map_changing_lock: prevents fill/move/wp during non-cooperative events */
    struct rw_semaphore map_changing_lock;
    /* memory mappings are changing because of non-cooperative event */
    atomic_t mmap_changing;
    /* mm with one or more vmas attached to this userfaultfd_ctx */
    struct mm_struct *mm;
};
```

各字段的作用解析：

**等待队列体系（四个 wqh）**

`userfaultfd_ctx` 内部维护了四个等待队列头，形成严格的加锁顺序（`include/linux/userfaultfd_k.h:40`）：

```
加锁顺序（必须严格遵守以避免死锁）：
  fd_wqh.lock
    fault_pending_wqh.lock
      fault_wqh.lock
    event_wqh.lock
```

- `fault_pending_wqh`：存放尚未被用户态 `read()` 读走的缺页事件。每个等待中的 fault 线程以 `userfaultfd_wait_queue` 结构挂在此队列。
- `fault_wqh`：存放已被 `read()` 读走但尚未被 ioctl 处理完毕的缺页事件（即正在处理中）。
- `event_wqh`：存放非协作型事件（fork/remap/remove/unmap），与 fault 路径分离。
- `fd_wqh`：供 `poll()`/`epoll()` 使用，当 `fault_pending_wqh` 或 `event_wqh` 有新事件时通过此队列唤醒 handler。

**`refile_seq`**

一个 seqcount，保护从 `fault_pending_wqh` 到 `fault_wqh` 的"refile"（重归档）操作。当用户态调用 `read()` 读取一个缺页事件时，对应的 `uwq` 从 `fault_pending_wqh` 移动到 `fault_wqh`，期间需要保证 `wake_userfault()` 不会错过唤醒（`fs/userfaultfd.c:1201`）。

**`map_changing_lock` 与 `mmap_changing`**

当 `fork()`、`mremap()`、`munmap()` 等非协作事件发生时，内核需要先完成内存映射变更再通知 handler。这两个字段协作保证：在非协作事件进行期间（`mmap_changing > 0`），用户态发来的 `UFFDIO_COPY` 等 fill 操作会返回 `-EAGAIN`，避免填充一个正在变更的区域（`fs/userfaultfd.c:1616`）。

### 3.2 `userfaultfd_wait_queue` — 挂起线程的载体

定义于 `fs/userfaultfd.c:67`：

```c
struct userfaultfd_wait_queue {
    struct uffd_msg msg;           /* 缺页事件消息，包含地址/标志 */
    wait_queue_entry_t wq;         /* 标准等待队列条目 */
    struct userfaultfd_ctx *ctx;   /* 关联的 uffd 上下文 */
    bool waken;                    /* 是否已被唤醒 */
};
```

每当一个线程触发了受 uffd 监控的缺页，内核在该线程的栈上分配一个 `userfaultfd_wait_queue`（简称 `uwq`），将其挂入 `fault_pending_wqh`，然后调用 `schedule()` 睡眠。这个结构同时承担了"等待队列条目"和"消息容器"两个角色，非常紧凑。

**状态转换图**：

```
fault 线程触发缺页
       |
       v
  uwq 构造，挂入 fault_pending_wqh
  (TASK_UNINTERRUPTIBLE/KILLABLE)
       |
       v (handler read())
  uwq 从 fault_pending_wqh 移至 fault_wqh
  (仍然睡眠)
       |
       v (ioctl UFFDIO_COPY 等完成)
  wake_userfault() 触发
       |
       v
  uwq.waken = true，fault 线程唤醒
  uwq 从 fault_wqh 移除（自动）
       |
       v
  fault 线程恢复执行，重新进入 page fault 处理
  （此次 PTE 已存在，正常返回）
```

### 3.3 `uffd_msg` — 用户态接收的事件消息

定义于 `include/uapi/linux/userfaultfd.h:108`，大小固定为 32 字节（`fs/userfaultfd.c:183` 有 `BUILD_BUG_ON` 断言）：

```c
struct uffd_msg {
    __u8  event;       /* 事件类型：UFFD_EVENT_PAGEFAULT / FORK / REMAP / REMOVE / UNMAP */
    __u8  reserved1;
    __u16 reserved2;
    __u32 reserved3;

    union {
        struct {
            __u64 flags;    /* UFFD_PAGEFAULT_FLAG_WRITE / _WP / _MINOR */
            __u64 address;  /* 触发缺页的虚拟地址 */
            union {
                __u32 ptid; /* 触发缺页的线程 PID（需要 UFFD_FEATURE_THREAD_ID） */
            } feat;
        } pagefault;

        struct {
            __u32 ufd;      /* fork 产生的新 uffd 文件描述符 */
        } fork;

        struct {
            __u64 from;     /* mremap 的源地址 */
            __u64 to;       /* mremap 的目标地址 */
            __u64 len;      /* 区域长度 */
        } remap;

        struct {
            __u64 start;    /* munmap/madvise 的起始地址 */
            __u64 end;      /* 结束地址 */
        } remove;

        struct {
            __u64 reserved1;
            __u64 reserved2;
            __u64 reserved3;
        } reserved;
    } arg;
} __packed;
```

事件类型常量（`include/uapi/linux/userfaultfd.h:151`）：
- `UFFD_EVENT_PAGEFAULT` = `0x12`：缺页事件（最常见）
- `UFFD_EVENT_FORK` = `0x13`：fork 事件，产生新的 uffd
- `UFFD_EVENT_REMAP` = `0x14`：mremap 事件
- `UFFD_EVENT_REMOVE` = `0x15`：munmap 或 madvise(MADV_DONTNEED) 事件
- `UFFD_EVENT_UNMAP` = `0x16`：完全 unmap 事件

**起始值选择为 `0x12` 而非 `0`，是为了严格防范 bug**——若程序误将未初始化内存当作消息处理，不易匹配到有效事件类型（`include/uapi/linux/userfaultfd.h:149` 注释说明）。

### 3.4 `vm_userfaultfd_ctx` 与 `vm_area_struct`

每个 VMA 通过内嵌的 `vm_userfaultfd_ctx` 字段关联到 uffd 上下文，定义于 `include/linux/mm_types.h:720`：

```c
struct vm_userfaultfd_ctx {
    struct userfaultfd_ctx *ctx;
};
```

在 `struct vm_area_struct` 中（`include/linux/mm_types.h:1052`）：

```c
struct vm_userfaultfd_ctx vm_userfaultfd_ctx;
```

当某个 VMA 被 `UFFDIO_REGISTER` 注册后，其 `vm_userfaultfd_ctx.ctx` 指向对应的 `userfaultfd_ctx`。缺页路径通过以下方式获取上下文（`fs/userfaultfd.c:400`）：

```c
ctx = vma->vm_userfaultfd_ctx.ctx;
if (!ctx)
    goto out;
```

同时，VMA 的 `vm_flags` 中会设置相应标志位（`include/linux/mm.h:412`）：
- `VM_UFFD_MISSING`：启用 MISSING 模式监控
- `VM_UFFD_WP`：启用写保护模式监控
- `VM_UFFD_MINOR`：启用 MINOR 模式监控

### 3.5 辅助内部结构

**`userfaultfd_fork_ctx`**（`fs/userfaultfd.c:54`）：

```c
struct userfaultfd_fork_ctx {
    struct userfaultfd_ctx *orig;  /* 父进程的 uffd ctx */
    struct userfaultfd_ctx *new;   /* 子进程新分配的 uffd ctx */
    struct list_head list;
};
```

用于在 `fork()` 时追踪父子 uffd 上下文的关联，确保 `UFFD_EVENT_FORK` 通知能正确传递新的文件描述符给 handler。

**`userfaultfd_unmap_ctx`**（`fs/userfaultfd.c:60`）：

```c
struct userfaultfd_unmap_ctx {
    struct userfaultfd_ctx *ctx;
    unsigned long start;
    unsigned long end;
    struct list_head list;
};
```

用于延迟发送 `UFFD_EVENT_UNMAP` 通知——在 `munmap()` 路径中收集待通知的区域，等 VMA 被实际拆除后再统一通知 handler。

---

## 4. 系统调用与文件描述符创建

### 4.1 两种创建方式

**方式一：`userfaultfd(2)` 系统调用**

```c
int fd = userfaultfd(O_CLOEXEC | O_NONBLOCK);
// 或
int fd = userfaultfd(O_CLOEXEC | O_NONBLOCK | UFFD_USER_MODE_ONLY);
```

内核侧实现位于 `fs/userfaultfd.c:2131`（`new_userfaultfd` 函数）。

**方式二：`/dev/userfaultfd` 设备**（Linux 6.1+）

```c
int dev_fd = open("/dev/userfaultfd", O_RDWR | O_CLOEXEC);
int fd = ioctl(dev_fd, USERFAULTFD_IOC_NEW, O_CLOEXEC | O_NONBLOCK);
close(dev_fd);
```

这种方式允许通过文件系统权限控制 uffd 的访问，不依赖 sysctl，更适合容器化环境。

### 4.2 `new_userfaultfd()` 内部实现

`fs/userfaultfd.c:2131`：

```c
static int new_userfaultfd(int flags)
{
    struct userfaultfd_ctx *ctx = kmem_cache_alloc(userfaultfd_ctx_cachep, GFP_KERNEL);

    refcount_set(&ctx->refcount, 1);
    ctx->flags = flags;
    ctx->features = 0;          /* 初始未初始化，需要 UFFDIO_API 后才可用 */
    ctx->released = false;
    init_rwsem(&ctx->map_changing_lock);
    atomic_set(&ctx->mmap_changing, 0);
    ctx->mm = current->mm;

    /* 创建匿名 inode 文件，file_operations = userfaultfd_fops */
    /* anon_inode_create_getfile("[userfaultfd]", ...) */
    mmgrab(ctx->mm);             /* 防止 mm 被提前释放 */
    return fd_publish(fdf);
}
```

创建的文件使用 `userfaultfd_fops`（`fs/userfaultfd.c:2108`）：

```c
static const struct file_operations userfaultfd_fops = {
    .show_fdinfo    = userfaultfd_show_fdinfo,
    .release        = userfaultfd_release,
    .poll           = userfaultfd_poll,
    .read_iter      = userfaultfd_read_iter,
    .unlocked_ioctl = userfaultfd_ioctl,
    .compat_ioctl   = compat_ptr_ioctl,
    .llseek         = noop_llseek,
};
```

### 4.3 `UFFDIO_API` — API 版本协商

创建 fd 后，第一步必须调用 `UFFDIO_API` 完成握手，否则其他所有 ioctl 都会返回 `-EINVAL`（`fs/userfaultfd.c:2042`）：

```c
struct uffdio_api api = {
    .api      = UFFD_API,       /* 0xAA */
    .features = UFFD_FEATURE_EVENT_FORK |
                UFFD_FEATURE_PAGEFAULT_FLAG_WP |
                UFFD_FEATURE_THREAD_ID,
};
ioctl(fd, UFFDIO_API, &api);
/* 内核回写 api.features（实际支持的特性）和 api.ioctls（可用 ioctl 位掩码） */
```

协商完成后，内核在 `ctx->features` 中设置 `UFFD_FEATURE_INITIALIZED`（内部标志位，`fs/userfaultfd.c:80`）：

```c
#define UFFD_FEATURE_INITIALIZED    (1u << 31)
```

**所有可协商的 Feature 标志**（`include/uapi/linux/userfaultfd.h:234`）：

| Feature 标志 | 含义 |
|-------------|------|
| `UFFD_FEATURE_PAGEFAULT_FLAG_WP` | pagefault 消息携带 WP 标志 |
| `UFFD_FEATURE_EVENT_FORK` | 接收 fork 事件通知 |
| `UFFD_FEATURE_EVENT_REMAP` | 接收 mremap 事件通知 |
| `UFFD_FEATURE_EVENT_REMOVE` | 接收 munmap/madvise 事件通知 |
| `UFFD_FEATURE_EVENT_UNMAP` | 接收 unmap 事件通知 |
| `UFFD_FEATURE_MISSING_HUGETLBFS` | MISSING 模式支持 hugetlbfs |
| `UFFD_FEATURE_MISSING_SHMEM` | MISSING 模式支持 shmem |
| `UFFD_FEATURE_SIGBUS` | 不产生 pagefault 事件，改发 SIGBUS |
| `UFFD_FEATURE_THREAD_ID` | pagefault 消息携带线程 PID |
| `UFFD_FEATURE_MINOR_HUGETLBFS` | MINOR 模式支持 hugetlbfs |
| `UFFD_FEATURE_MINOR_SHMEM` | MINOR 模式支持 shmem |
| `UFFD_FEATURE_EXACT_ADDRESS` | 提供精确缺页地址（不掩码页内偏移） |
| `UFFD_FEATURE_WP_HUGETLBFS_SHMEM` | WP 模式支持 shmem 和 hugetlbfs |
| `UFFD_FEATURE_WP_UNPOPULATED` | WP 模式保护未填充（空 PTE）页面 |
| `UFFD_FEATURE_POISON` | 支持 UFFDIO_POISON |
| `UFFD_FEATURE_WP_ASYNC` | WP 模式异步自动解除 |
| `UFFD_FEATURE_MOVE` | 支持 UFFDIO_MOVE（Linux 6.8+） |

---

## 5. 注册区域：UFFDIO_REGISTER

### 5.1 注册流程

`UFFDIO_REGISTER` ioctl 将指定的内存区域与 uffd 关联，并设置监控模式：

```c
struct uffdio_register reg = {
    .range = { .start = addr, .len = len },
    .mode  = UFFDIO_REGISTER_MODE_MISSING,  /* 可以组合多种模式 */
};
ioctl(fd, UFFDIO_REGISTER, &reg);
/* 内核回写 reg.ioctls：该区域支持的 ioctl 位掩码 */
```

三种注册模式可以组合使用（`include/uapi/linux/userfaultfd.h:263`）：
- `UFFDIO_REGISTER_MODE_MISSING` (bit 0)
- `UFFDIO_REGISTER_MODE_WP` (bit 1)
- `UFFDIO_REGISTER_MODE_MINOR` (bit 2)

### 5.2 内核侧 `userfaultfd_register()` 实现

位于 `fs/userfaultfd.c:1261`，关键步骤：

1. 从用户态读取 `uffdio_register` 结构，校验模式标志合法性
2. 将模式标志转换为 `vm_flags`（`fs/userfaultfd.c:1289`）：
   ```c
   if (uffdio_register.mode & UFFDIO_REGISTER_MODE_MISSING)
       vm_flags |= VM_UFFD_MISSING;
   if (uffdio_register.mode & UFFDIO_REGISTER_MODE_WP)
       vm_flags |= VM_UFFD_WP;
   if (uffdio_register.mode & UFFDIO_REGISTER_MODE_MINOR)
       vm_flags |= VM_UFFD_MINOR;
   ```
3. 遍历 `[start, end)` 范围内的所有 VMA（使用 `vma_iterator`），对每个 VMA：
   - 设置 `vma->vm_userfaultfd_ctx.ctx = ctx`
   - 更新 `vma->vm_flags` 加入 uffd 标志位
   - 若模式包含 WP，需检查架构是否支持（`pgtable_supports_uffd_wp()`）
4. 向用户态回写 `ioctls` 字段，告知该区域支持哪些操作（`UFFD_API_RANGE_IOCTLS` 或 `UFFD_API_RANGE_IOCTLS_BASIC`）

### 5.3 不同内存类型的支持矩阵

```
+------------------+----------+----------+----------+
| 内存类型          | MISSING  |    WP    |  MINOR   |
+------------------+----------+----------+----------+
| 匿名内存 (anon)  |    是    |    是    |    否    |
| shmem / tmpfs    |    是*   |    是*   |    是*   |
| hugetlbfs        |    是*   |    是*   |    是*   |
| 文件映射 (mmap)  |    否    |    否    |    否    |
+------------------+----------+----------+----------+
* 需要对应的 Feature 标志（UFFD_FEATURE_MISSING_SHMEM 等）
```

---

## 6. 缺页处理流程：handle_userfault

### 6.1 触发路径

当 CPU 触发缺页异常，内核缺页处理代码（`mm/fault.c`）在 `handle_pte_fault()` 中通过以下内联函数判断是否需要走 uffd 路径：

```c
/* 检查 VMA 是否启用了 MISSING 模式（vm_flags 含 VM_UFFD_MISSING） */
static inline bool userfaultfd_missing(struct vm_area_struct *vma) {
    return vma->vm_flags & VM_UFFD_MISSING;
}

/* 检查 VMA 是否启用了 WP 模式 */
static inline bool userfaultfd_wp(struct vm_area_struct *vma) {
    return vma->vm_flags & VM_UFFD_WP;
}

/* 检查 VMA 是否启用了 MINOR 模式 */
static inline bool userfaultfd_minor(struct vm_area_struct *vma) {
    return vma->vm_flags & VM_UFFD_MINOR;
}
```

满足条件后，调用 `handle_userfault(vmf, reason)`，其中 `reason` 是以下互斥标志之一：
- `VM_UFFD_MISSING`：缺页原因是 PTE 不存在
- `VM_UFFD_WP`：缺页原因是写保护
- `VM_UFFD_MINOR`：缺页原因是 Minor fault

### 6.2 `handle_userfault()` 核心实现

位于 `fs/userfaultfd.c:381`，是整个 uffd 机制的内核侧核心：

```
handle_userfault(vmf, reason)
    |
    +-- 快速路径检查
    |   ├── 进程正在退出 (PF_EXITING) → goto out (SIGBUS)
    |   ├── 正在 coredump (PF_DUMPCORE) → goto out
    |   ├── ctx = vma->vm_userfaultfd_ctx.ctx，若为 NULL → goto out
    |   ├── UFFD_FEATURE_SIGBUS 开启 → goto out (发送 SIGBUS)
    |   └── UFFD_USER_MODE_ONLY 且非用户态访问 → goto out
    |
    +-- 构造 uffd_msg
    |   userfault_msg(address, real_address, flags, reason, features)
    |   → 根据 FAULT_FLAG_WRITE 设置 UFFD_PAGEFAULT_FLAG_WRITE
    |   → 根据 reason 设置 WP 或 MINOR 标志
    |   → 若 UFFD_FEATURE_THREAD_ID → 记录 task_pid_vnr(current)
    |
    +-- 挂入等待队列
    |   userfaultfd_ctx_get(ctx)          /* 获取引用，防止并发释放 */
    |   init_waitqueue_func_entry(&uwq.wq, userfaultfd_wake_function)
    |   uwq.wq.private = current          /* 唤醒目标 = 当前线程 */
    |   uwq.msg = 构造的 uffd_msg
    |   uwq.waken = false
    |
    |   spin_lock_irq(&ctx->fault_pending_wqh.lock)
    |   __add_wait_queue(&ctx->fault_pending_wqh, &uwq.wq)
    |   set_current_state(blocking_state)  /* TASK_UNINTERRUPTIBLE 或 KILLABLE */
    |   spin_unlock_irq(&ctx->fault_pending_wqh.lock)
    |
    +-- 检查是否真的需要等待 (userfaultfd_must_wait)
    |   → 遍历页表：pgd→p4d→pud→pmd→pte
    |   → 若 PTE 已存在（可能是并发填充），则不需要等待
    |
    +-- 释放 mmap_lock，唤醒 poll 等待者
    |   release_fault_lock(vmf)
    |   wake_up_poll(&ctx->fd_wqh, EPOLLIN)  /* 通知 handler */
    |
    +-- schedule()  [线程睡眠，等待 handler 处理]
    |
    +-- 醒来后清理
        __set_current_state(TASK_RUNNING)
        若 uwq 仍在队列（异常情况）→ 手动移除
        userfaultfd_ctx_put(ctx)
        return VM_FAULT_RETRY  /* 让缺页处理器重试 */
```

### 6.3 `userfaultfd_must_wait()` — 避免虚假等待

`fs/userfaultfd.c:283`。在挂入等待队列后、真正 `schedule()` 之前，还需要再次检查 PTE 状态——因为在两个操作之间，可能已经有另一个 handler 线程完成了 UFFDIO_COPY，PTE 已经建立好了。此时就不需要等待，直接返回 `VM_FAULT_RETRY` 让缺页路径重试即可：

```c
static inline bool userfaultfd_must_wait(struct userfaultfd_ctx *ctx,
                                         struct vm_fault *vmf,
                                         unsigned long reason)
{
    /* 遍历四级页表 */
    pgd = pgd_offset(mm, address);
    if (!pgd_present(*pgd)) return true;   /* 确实缺页 */
    /* ... p4d, pud, pmd ... */
    pte = pte_offset_map(pmd, address);
    ptent = ptep_get(pte);

    if (pte_none(ptent))           return true;  /* PTE 为空，需要等待 */
    if (pte_is_uffd_marker(ptent)) return true;  /* UFFD marker，需要等待 */
    if (!pte_write(ptent) && (reason & VM_UFFD_WP))
                                   return true;  /* WP 仍然有效 */
    return false;  /* PTE 已存在，无需等待 */
}
```

这是一种重要的优化：避免在 PTE 已经就绪的情况下无谓地睡眠，减少 handler 的平均处理延迟。

### 6.4 阻塞状态选择

`fs/userfaultfd.c:355`：

```c
static inline unsigned int userfaultfd_get_blocking_state(unsigned int flags)
{
    if (flags & FAULT_FLAG_INTERRUPTIBLE)
        return TASK_INTERRUPTIBLE;
    if (flags & FAULT_FLAG_KILLABLE)
        return TASK_KILLABLE;
    return TASK_UNINTERRUPTIBLE;
}
```

- 默认使用 `TASK_UNINTERRUPTIBLE`（不可被普通信号中断）
- 若缺页携带 `FAULT_FLAG_KILLABLE` 标志，则使用 `TASK_KILLABLE`（可被 SIGKILL 杀死）
- 某些路径使用 `TASK_INTERRUPTIBLE`（可被任意信号中断）

### 6.5 故障处理完整流程图

```
CPU 缺页异常
     |
     v
do_page_fault() [arch/x86/mm/fault.c]
     |
     v
handle_mm_fault() [mm/memory.c]
     |
     v
handle_pte_fault()
     |
     +-- 匿名页 (anon): do_anonymous_page()
     |     userfaultfd_missing(vma) == true?
     |         是 -> handle_userfault(vmf, VM_UFFD_MISSING)
     |
     +-- 写保护: do_wp_page()
     |     userfaultfd_wp(vma) == true?
     |         是 -> handle_userfault(vmf, VM_UFFD_WP)
     |
     +-- Minor (shmem/hugetlb): do_shared_fault() / hugetlb_fault()
           userfaultfd_minor(vma) == true?
               是 -> handle_userfault(vmf, VM_UFFD_MINOR)
```

---

## 7. 事件消息格式：uffd_msg

### 7.1 消息构造过程

`fs/userfaultfd.c:191`，`userfault_msg()` 函数构造缺页消息：

```c
static inline struct uffd_msg userfault_msg(unsigned long address,
                                            unsigned long real_address,
                                            unsigned int flags,
                                            unsigned long reason,
                                            unsigned int features)
{
    struct uffd_msg msg;
    msg_init(&msg);             /* memset 清零，防止泄露内核数据 */
    msg.event = UFFD_EVENT_PAGEFAULT;

    /* 根据 UFFD_FEATURE_EXACT_ADDRESS 决定提供精确地址还是页对齐地址 */
    msg.arg.pagefault.address = (features & UFFD_FEATURE_EXACT_ADDRESS) ?
                                real_address : address;

    if (flags & FAULT_FLAG_WRITE)
        msg.arg.pagefault.flags |= UFFD_PAGEFAULT_FLAG_WRITE;
    if (reason & VM_UFFD_WP)
        msg.arg.pagefault.flags |= UFFD_PAGEFAULT_FLAG_WP;
    if (reason & VM_UFFD_MINOR)
        msg.arg.pagefault.flags |= UFFD_PAGEFAULT_FLAG_MINOR;
    if (features & UFFD_FEATURE_THREAD_ID)
        msg.arg.pagefault.feat.ptid = task_pid_vnr(current);

    return msg;
}
```

### 7.2 缺页标志位含义

`include/uapi/linux/userfaultfd.h:157`：

| 标志 | 值 | 含义 |
|-----|-----|------|
| `UFFD_PAGEFAULT_FLAG_WRITE` | bit 0 | 这是一个写操作导致的缺页 |
| `UFFD_PAGEFAULT_FLAG_WP` | bit 1 | 触发原因是写保护（WP 模式） |
| `UFFD_PAGEFAULT_FLAG_MINOR` | bit 2 | 触发原因是 Minor fault |

注意：这三个标志中，WP 和 MINOR 互斥（表示触发原因），而 WRITE 表示访问类型（可以和 WP/MINOR 组合）。若三个都没有设置，说明这是纯 MISSING 类型的缺页。

### 7.3 用户态读取消息

handler 通过 `read(uffd_fd, &msg, sizeof(msg))` 读取事件。内核侧是 `userfaultfd_read_iter()`（`fs/userfaultfd.c`），其内部调用 `userfaultfd_ctx_read()` 从 `fault_pending_wqh` 取出第一个待处理事件，将 `uwq` 从 `fault_pending_wqh` 移至 `fault_wqh`（refile 操作，`fs/userfaultfd.c:1046`）：

```c
list_del(&uwq->wq.entry);                        /* 从 fault_pending_wqh 移除 */
add_wait_queue(&ctx->fault_wqh, &uwq->wq);       /* 加入 fault_wqh */
```

这个 refile 操作在 seqcount 保护下完成，避免 `wake_userfault()` 在两个队列都为空时漏掉唤醒。

---

## 8. 三种故障模式详解

### 8.1 MISSING 模式：访问未映射区域

**适用场景**：用于监控对尚无物理页映射的虚拟地址的访问。这是最基本也是最常用的模式。

**工作原理**：

当进程访问一个已经 `mmap(MAP_ANONYMOUS)` 但尚未实际分配物理页的地址时（Linux 的延迟分配机制），页表 walk 到叶子级会发现 PTE 为空（`pte_none(ptent) == true`）。若该 VMA 注册了 MISSING 模式，则 `do_anonymous_page()` 会调用 `handle_userfault(vmf, VM_UFFD_MISSING)` 而不是直接分配匿名页。

```
MISSING 模式工作流：

用户进程                    内核                        Handler 进程
    |                        |                               |
    |--mmap(MAP_ANON)------->|                               |
    |<--虚拟地址 [A, A+L)-----|                               |
    |                        |                               |
    |--ioctl(UFFDIO_REGISTER)|                               |
    |  mode=MISSING          |                               |
    |                        |                               |
    |--访问地址 A+offset----->|                               |
    |  (page fault)          |                               |
    |                        |--构造 msg (event=PAGEFAULT)-->|
    |  挂起等待              |  msg.arg.pagefault.address=A  |
    |                        |                               |--read(uffd_fd)
    |                        |                               |  获取 msg
    |                        |                               |
    |                        |                               |--准备数据
    |                        |                               |  (from file/network)
    |                        |                               |
    |                        |<--ioctl(UFFDIO_COPY)---------|
    |                        |  dst=A, src=data_buf, len=4K  |
    |                        |--安装 PTE                     |
    |                        |--唤醒挂起线程--------------->|
    |<--继续执行--------------|                               |
```

**典型用法**：Post-copy VM 迁移中，目标机上的 Guest 在内存尚未传输完毕时启动，访问未到达的页面时触发 MISSING 缺页，handler 实时从源机拉取对应页面。

### 8.2 WP 模式：写保护页面触发

**适用场景**：监控对已映射页面的写操作，主要用于脏页追踪（dirty page tracking）。

**工作原理**：

通过 `UFFDIO_WRITEPROTECT`（设置 WP 位）将某范围内的页面标记为写保护。随后当进程写入这些页面时，触发 write-protect 类型的 page fault，内核通知 handler（携带 `UFFD_PAGEFAULT_FLAG_WP` 标志）。Handler 处理完毕（通常是记录脏页后）调用 `UFFDIO_WRITEPROTECT`（清除 WP 位）解除保护并唤醒。

WP 模式有两个特殊的子特性：

- `UFFD_FEATURE_WP_UNPOPULATED`：对未填充（空 PTE）的匿名页也施加写保护。正常情况下 WP 只影响已存在的 PTE；启用此特性后，空 PTE 也会被 UFFD PTE marker 标记，写入时同样触发 WP 事件。
- `UFFD_FEATURE_WP_ASYNC`：写保护异步模式。写入发生时内核自动清除 WP 标志并继续执行，不暂停 fault 线程，而是异步通知 handler。适用于不需要严格同步的脏页统计场景。

**PTE marker 机制**：

在 WP 模式下，对于没有物理页的 PTE（空 PTE），内核使用一种特殊的"UFFD PTE marker"（`pte_is_uffd_marker()` 检测）来表示"此 PTE 由 uffd-WP 保护"。这是一种软件层面的标记，不指向真实物理页，但能在页表 walk 时被识别并触发正确的 uffd 路径。

### 8.3 MINOR 模式：页面存在但 PTE 未建立

**适用场景**：专用于 shmem（tmpfs）和 hugetlbfs 支持的内存区域。在这类内存中，page cache 中可能已经有对应的物理页，但进程的页表中尚未建立 PTE 映射（即 PTE 为空但 page cache 有内容）。

**工作原理**：

对于 shmem 支持的匿名共享内存，访问一个"已有 page cache 但无 PTE"的地址时，正常路径会直接建立 PTE 映射；但 MINOR 模式下，handler 先获得通知，可以在建立 PTE 之前修改 page cache 中的内容（例如，从迁移源端更新最新数据），然后调用 `UFFDIO_CONTINUE` 通知内核建立 PTE。

MINOR 模式与 MISSING 模式的关键区别：
- MISSING：物理页完全不存在，handler 需要提供新页（UFFDIO_COPY）
- MINOR：page cache 中已有页，handler 只是想在 PTE 建立前插手（UFFDIO_CONTINUE）

**需要的 Feature 标志**：
- shmem：`UFFD_FEATURE_MINOR_SHMEM`
- hugetlbfs：`UFFD_FEATURE_MINOR_HUGETLBFS`

---

## 9. 用户态响应操作：ioctl 接口完整列表

uffd 的 ioctl 接口通过统一的 `userfaultfd_ioctl()` 分发（`fs/userfaultfd.c:2036`）。

### 9.1 `UFFDIO_API` — API 版本协商

```c
#define UFFDIO_API    _IOWR(UFFDIO, _UFFDIO_API, struct uffdio_api)
```

- 方向：用户态写入 `api` 和 `features`，内核回写实际支持的 `features` 和 `ioctls`
- 必须在任何其他 ioctl 之前调用，否则返回 `-EINVAL`
- 调用后在内部设置 `UFFD_FEATURE_INITIALIZED`

### 9.2 `UFFDIO_REGISTER` — 注册 VMA 区域和监控模式

```c
#define UFFDIO_REGISTER  _IOWR(UFFDIO, _UFFDIO_REGISTER, struct uffdio_register)

struct uffdio_register {
    struct uffdio_range range;  /* 要注册的地址范围 */
    __u64 mode;                 /* MISSING | WP | MINOR 的组合 */
    __u64 ioctls;               /* [out] 该范围支持的 ioctl 位掩码 */
};
```

### 9.3 `UFFDIO_UNREGISTER` — 取消注册

```c
#define UFFDIO_UNREGISTER  _IOR(UFFDIO, _UFFDIO_UNREGISTER, struct uffdio_range)
```

取消指定范围的 uffd 监控，清除 VMA 的 `vm_userfaultfd_ctx` 和 `vm_flags` 中的 uffd 标志。已挂起的 fault 线程会被唤醒并返回 `VM_FAULT_RETRY`（重试后因 VMA 不再有 uffd，正常走内核分配路径）。

### 9.4 `UFFDIO_COPY` — 填充页面（用户数据）

```c
#define UFFDIO_COPY  _IOWR(UFFDIO, _UFFDIO_COPY, struct uffdio_copy)

struct uffdio_copy {
    __u64 dst;   /* 目标虚拟地址（页对齐）*/
    __u64 src;   /* 源虚拟地址（可不对齐，但长度要对齐）*/
    __u64 len;   /* 长度（页对齐）*/
    __u64 mode;  /* UFFDIO_COPY_MODE_DONTWAKE | UFFDIO_COPY_MODE_WP */
    __s64 copy;  /* [out] 实际复制的字节数（负值表示错误码）*/
};
```

内核侧调用 `mfill_atomic_copy()`，将 `src` 处的内容复制到 `dst` 处的物理页并安装 PTE。`copy` 字段由内核回写（`fs/userfaultfd.c:1648`）。

**`UFFDIO_COPY_MODE_DONTWAKE`**：完成后不自动唤醒等待线程，允许 handler 批量处理多个缺页后再统一调用 `UFFDIO_WAKE` 唤醒。

**`UFFDIO_COPY_MODE_WP`**：将新填充的页面立即设置为写保护状态，常用于 pre-copy 迁移的扫描阶段。

### 9.5 `UFFDIO_ZEROPAGE` — 填充零页

```c
#define UFFDIO_ZEROPAGE  _IOWR(UFFDIO, _UFFDIO_ZEROPAGE, struct uffdio_zeropage)

struct uffdio_zeropage {
    struct uffdio_range range;   /* 目标地址范围 */
    __u64 mode;                  /* UFFDIO_ZEROPAGE_MODE_DONTWAKE */
    __s64 zeropage;              /* [out] 实际填充的字节数 */
};
```

与 UFFDIO_COPY 类似，但填充全零内容，无需提供源地址。内核侧调用 `mfill_atomic_zeropage()`（`fs/userfaultfd.c:1696`）。

### 9.6 `UFFDIO_CONTINUE` — MINOR 模式恢复

```c
#define UFFDIO_CONTINUE  _IOWR(UFFDIO, _UFFDIO_CONTINUE, struct uffdio_continue)

struct uffdio_continue {
    struct uffdio_range range;
    __u64 mode;     /* UFFDIO_CONTINUE_MODE_DONTWAKE | UFFDIO_CONTINUE_MODE_WP */
    __s64 mapped;   /* [out] 实际映射的字节数 */
};
```

专用于 MINOR 模式的响应操作。handler 调用此 ioctl 通知内核：page cache 中的页面已就绪（handler 可能已更新了其内容），可以建立 PTE 映射了。内核侧调用 `mfill_atomic_continue()`，注意其中包含一个 `smp_wmb()` 内存屏障（`mm/userfaultfd.c:894`），确保 handler 对页面的写入对后续通过新建 PTE 访问该页面的 fault 线程可见。

### 9.7 `UFFDIO_WRITEPROTECT` — 写保护/解保护

```c
#define UFFDIO_WRITEPROTECT  _IOWR(UFFDIO, _UFFDIO_WRITEPROTECT, struct uffdio_writeprotect)

struct uffdio_writeprotect {
    struct uffdio_range range;
    __u64 mode;  /* UFFDIO_WRITEPROTECT_MODE_WP | UFFDIO_WRITEPROTECT_MODE_DONTWAKE */
};
```

- 设置 WP（`mode |= UFFDIO_WRITEPROTECT_MODE_WP`）：对范围内页面施加写保护，此后写入触发 WP 缺页事件
- 清除 WP（`mode &= ~UFFDIO_WRITEPROTECT_MODE_WP`）：解除写保护并唤醒等待线程

注意：WP=1（施加保护）时 `DONTWAKE` 标志无意义（不涉及唤醒）；WP=0（解除保护）时若设置 `DONTWAKE`，则不自动唤醒等待线程（`include/uapi/linux/userfaultfd.h:322` 注释）。

内核侧调用 `mwriteprotect_range()`（`mm/userfaultfd.c:936`），进而调用 `uffd_wp_range()`（`mm/userfaultfd.c:907`），通过 `change_protection()` 修改 PTE 的写保护位。

### 9.8 `UFFDIO_MOVE` — 页面移动（Linux 6.8+）

```c
#define UFFDIO_MOVE  _IOWR(UFFDIO, _UFFDIO_MOVE, struct uffdio_move)

struct uffdio_move {
    __u64 dst;
    __u64 src;
    __u64 len;
    __u64 mode;   /* UFFDIO_MOVE_MODE_DONTWAKE | UFFDIO_MOVE_MODE_ALLOW_SRC_HOLES */
    __s64 move;   /* [out] 实际移动的字节数 */
};
```

`UFFDIO_MOVE` 将物理页（已有 PTE 映射的页面）从 `src` 地址移动到 `dst` 地址，这是一个原子操作：先拆除 `src` 的 PTE，再在 `dst` 建立 PTE，物理页本身不发生复制，只是改变映射关系。

`UFFDIO_MOVE_MODE_ALLOW_SRC_HOLES`：允许 `src` 范围内存在空洞（没有物理页的地址），否则遇到空洞返回 `-ENOENT`。

需要在 `UFFDIO_API` 时请求 `UFFD_FEATURE_MOVE`。

### 9.9 `UFFDIO_POISON` — 毒化页面

```c
#define UFFDIO_POISON  _IOWR(UFFDIO, _UFFDIO_POISON, struct uffdio_poison)

struct uffdio_poison {
    struct uffdio_range range;
    __u64 mode;     /* UFFDIO_POISON_MODE_DONTWAKE */
    __s64 updated;  /* [out] 实际毒化的字节数 */
};
```

将指定范围内的页面标记为"毒化"状态：后续任何对这些地址的访问都会收到 `SIGBUS` 信号（硬件内存错误语义）。用于模拟内存硬件错误、测试 ECC 错误处理逻辑等场景。

需要 `UFFD_FEATURE_POISON`。

### 9.10 `UFFDIO_WAKE` — 手动唤醒

```c
#define UFFDIO_WAKE  _IOR(UFFDIO, _UFFDIO_WAKE, struct uffdio_range)
```

手动唤醒等待于指定地址范围的所有 fault 线程，无论 PTE 是否已安装。通常与 `DONTWAKE` 模式配合，在批量填充多个页面后统一唤醒，减少 `wake_up` 的调用次数，提升批处理性能。

---

## 10. 写保护模式（WP）深度分析

### 10.1 PTE 写保护机制

WP 模式在页表层面通过两种机制实现：

**对于已有物理页的 PTE**：通过 `change_protection()` → `change_pte_range()` 清除 PTE 的写权限位（`_PAGE_RW` in x86），使其变为只读。写入时 CPU 产生 `#PF`，内核识别出是 uffd-WP 触发的缺页（通过 `pte_is_uffd_marker()` 或 `!pte_write()` 检查），转入 `handle_userfault(vmf, VM_UFFD_WP)`。

**对于空 PTE**（需要 `UFFD_FEATURE_WP_UNPOPULATED`）：无法直接在空 PTE 上设置写权限，改用"UFFD PTE marker"——一种特殊的软件 PTE 值，编码了 uffd-WP 标志但不指向真实物理页。当访问这些地址时，页表 walk 发现 marker，内核同样触发 uffd 路径。

```
PTE 状态转换（WP 模式）：

    正常 PTE (可读写)
         |
         | UFFDIO_WRITEPROTECT (WP=1)
         v
    只读 PTE (uffd-wp 保护)
         |
         | 写操作触发 #PF
         v
    handle_userfault(VM_UFFD_WP)
    handler 记录脏页
         |
         | UFFDIO_WRITEPROTECT (WP=0)
         v
    正常 PTE (可读写)
    fault 线程唤醒继续执行
```

### 10.2 WP 异步模式（`UFFD_FEATURE_WP_ASYNC`）

`fs/userfaultfd.c:87`：

```c
static bool userfaultfd_wp_async_ctx(struct userfaultfd_ctx *ctx)
{
    return ctx && (ctx->features & UFFD_FEATURE_WP_ASYNC);
}
```

在异步 WP 模式下，写保护被触发时内核**不挂起 fault 线程**，而是直接自动清除写保护（允许写入），并异步地将脏页通知放入队列供 handler 读取。这消除了用户态 round-trip 的延迟，适用于不需要严格拦截写操作的脏页追踪场景（如在线 GC 的修改追踪）。

### 10.3 WP 与脏页追踪的应用

WP 模式是实现细粒度脏页追踪（dirty page tracking）的理想工具，广泛用于：

1. **VM 热迁移 pre-copy 阶段**：开始迁移前，对 Guest 的全部内存设置写保护。每当 Guest 修改内存，触发 WP 事件，迁移进程记录该页为脏页，再传输最新内容，并解除写保护。如此反复，直到脏页速率低于网络带宽，进入 stop-and-copy 阶段。

2. **增量快照**：定期对内存做快照，两次快照之间用 WP 追踪修改的页面，只需保存增量变更。

3. **写时复制语义实现**：用户态运行时可以实现比 `fork()` + `mprotect()` 更灵活的 COW 策略。

---

## 11. Minor Fault 模式

### 11.1 背景与必要性

shmem（共享内存）和 hugetlbfs 是内核的"文件系统"型匿名内存。与普通匿名内存不同，它们的物理页由 page cache 管理，多个进程可以通过不同的 VMA 映射到同一组 page cache 页。

在 VM 热迁移场景中，源机和目标机的 Guest 共享同一 shmem 区域。当迁移开始时，page cache 中已有数据（来自迁移前的状态），但目标机 Guest 的页表中尚未建立 PTE（因为目标机是新建立的）。访问这些地址时，内核会直接用 page cache 中的旧数据建立 PTE，而不会等待迁移进程更新数据。

MINOR 模式解决了这个问题：拦截"PTE 不存在但 page cache 有内容"这种情形，允许 handler 在 PTE 建立之前修改 page cache 中的内容（注入迁移来的最新数据），然后通过 `UFFDIO_CONTINUE` 告知内核完成 PTE 建立。

### 11.2 MINOR 故障检测

内核在 shmem/hugetlb 缺页路径中检测 MINOR 模式（以 shmem 为例）：

```
shmem_fault()
    |
    +-- 查找 page cache
    |       找到了（page 存在）？
    |           是 -> 正常路径：建立 PTE...
    |                  但如果 userfaultfd_minor(vma) == true：
    |                      return handle_userfault(vmf, VM_UFFD_MINOR)
    |           否 -> 正常路径：分配新页...
    |                  如果 userfaultfd_missing(vma) == true：
    |                      return handle_userfault(vmf, VM_UFFD_MISSING)
```

发送给 handler 的消息携带 `UFFD_PAGEFAULT_FLAG_MINOR` 标志，handler 知道 page cache 已有内容，可以选择：
1. 直接调用 `UFFDIO_CONTINUE`（接受现有内容）
2. 先修改 page cache 中的内容，再调用 `UFFDIO_CONTINUE`（更新为最新数据）

### 11.3 `smp_wmb()` 语义保证

`mm/userfaultfd.c:894`，`mfill_atomic_continue()` 在调用 `mfill_atomic()` 之前插入了一个写内存屏障：

```c
smp_wmb();
return mfill_atomic(ctx, start, 0, len,
                    uffd_flags_set_mode(flags, MFILL_ATOMIC_CONTINUE));
```

这个屏障保证：handler 对 page cache 内容的所有写入，在 `UFFDIO_CONTINUE` 所建立的 PTE 对 fault 线程可见之前，都已经提交到内存。若没有这个屏障，fault 线程可能通过新建的 PTE 读到 handler 尚未完成写入的旧数据（内存乱序问题）。

---

## 12. 内存操作辅助层：mm/userfaultfd.c

`mm/userfaultfd.c` 是 uffd 机制的"内存操作后端"，实现了所有 ioctl 命令涉及的低层内存操作。

### 12.1 `validate_dst_vma()` — VMA 合法性检查

`mm/userfaultfd.c:24`：

```c
static __always_inline
bool validate_dst_vma(struct vm_area_struct *dst_vma, unsigned long dst_end)
{
    /* 检查目标范围完全在 VMA 内 */
    if (dst_end > dst_vma->vm_end)
        return false;
    /* 检查 VMA 已注册了 uffd 上下文（保证 VM_MAYWRITE 检查已完成） */
    if (!dst_vma->vm_userfaultfd_ctx.ctx)
        return false;
    return true;
}
```

这个检查确保 ioctl 填充操作只能操作已经被注册的 VMA，防止 handler 填充不应管控的内存区域。

### 12.2 `mfill_atomic_pte_copy()` — 拷贝页面实现

`mm/userfaultfd.c:241`，这是 `UFFDIO_COPY` 的核心实现：

1. 分配一个新的物理 folio（`vma_alloc_folio(GFP_HIGHUSER_MOVABLE, ...)`）
2. 用 `copy_from_user()` 从 handler 提供的 `src` 地址拷贝数据（注意：拷贝期间需要 `pagefault_disable()` 防止死锁）
3. 调用 `__folio_mark_uptodate()` 标记页面内容有效（包含 `smp_wmb()`）
4. 通过 `mem_cgroup_charge()` 计入内存控制组统计
5. 调用 `mfill_atomic_install_pte()` 安装 PTE

### 12.3 `mfill_atomic_install_pte()` — PTE 安装

`mm/userfaultfd.c:168`，这是所有 fill 操作的最终落脚点：

```c
int mfill_atomic_install_pte(pmd_t *dst_pmd,
                              struct vm_area_struct *dst_vma,
                              unsigned long dst_addr, struct page *page,
                              bool newly_allocated, uffd_flags_t flags)
{
    _dst_pte = mk_pte(page, dst_vma->vm_page_prot);
    _dst_pte = pte_mkdirty(_dst_pte);
    if (writable)
        _dst_pte = pte_mkwrite(_dst_pte, dst_vma);
    if (flags & MFILL_ATOMIC_WP)
        _dst_pte = pte_mkuffd_wp(_dst_pte);     /* WP 模式：标记为写保护 */

    dst_pte = pte_offset_map_lock(dst_mm, dst_pmd, dst_addr, &ptl);

    /* 只允许覆盖空 PTE 或 UFFD PTE marker */
    if (!pte_none(dst_ptep) && !pte_is_uffd_marker(dst_ptep))
        goto out_unlock;  /* -EEXIST：并发 fill，正常情况 */

    /* 建立 rmap 反向映射 */
    folio_add_new_anon_rmap(folio, dst_vma, dst_addr, RMAP_EXCLUSIVE);
    folio_add_lru_vma(folio, dst_vma);

    inc_mm_counter(dst_mm, mm_counter(folio));
    set_pte_at(dst_mm, dst_addr, dst_pte, _dst_pte);
    update_mmu_cache(dst_vma, dst_addr, dst_pte);
}
```

### 12.4 PER_VMA_LOCK 优化

`mm/userfaultfd.c:58`，当内核配置了 `CONFIG_PER_VMA_LOCK` 时，fill 操作尝试先通过 per-VMA 读锁（`lock_vma_under_rcu()`）访问 VMA，而不是直接获取整个 `mmap_lock`。这大大减少了多线程并发 fill 时的锁竞争，提高了吞吐量：

```c
static struct vm_area_struct *uffd_lock_vma(struct mm_struct *mm,
                                            unsigned long address)
{
    vma = lock_vma_under_rcu(mm, address);      /* 轻量路径：per-VMA RCU 锁 */
    if (vma) {
        if (!(vma->vm_flags & VM_SHARED) && unlikely(!vma->anon_vma))
            vma_end_read(vma);
        else
            return vma;
    }
    /* 降级：获取 mmap_read_lock */
    mmap_read_lock(mm);
    ...
}
```

### 12.5 `uffd_wp_range()` — 写保护范围操作

`mm/userfaultfd.c:907`：

```c
long uffd_wp_range(struct vm_area_struct *dst_vma,
                   unsigned long start, unsigned long len, bool enable_wp)
{
    if (enable_wp)
        mm_cp_flags = MM_CP_UFFD_WP;
    else
        mm_cp_flags = MM_CP_UFFD_WP_RESOLVE;

    if (!enable_wp && vma_wants_manual_pte_write_upgrade(dst_vma))
        mm_cp_flags |= MM_CP_TRY_CHANGE_WRITABLE;  /* 解除 WP 时尝试恢复写权限 */

    tlb_gather_mmu(&tlb, dst_vma->vm_mm);
    ret = change_protection(&tlb, dst_vma, start, start + len, mm_cp_flags);
    tlb_finish_mmu(&tlb);
    return ret;
}
```

通过 `change_protection()` 批量修改 PTE 的写保护位，最后通过 `tlb_finish_mmu()` 刷新 TLB，确保处理器缓存的页表项状态与内存一致。

---

## 13. 非阻塞模式与 epoll 集成

### 13.1 O_NONBLOCK 与 epoll

uffd 完整支持 Linux 的 I/O 多路复用机制。handler 可以在创建 uffd 时传入 `O_NONBLOCK` 标志，然后通过 `epoll` 或 `select`/`poll` 监控多个 uffd fd：

```c
/* 创建非阻塞 uffd */
int uffd = userfaultfd(O_CLOEXEC | O_NONBLOCK);

/* 将 uffd 加入 epoll */
int epfd = epoll_create1(0);
struct epoll_event ev = { .events = EPOLLIN, .data.fd = uffd };
epoll_ctl(epfd, EPOLL_CTL_ADD, uffd, &ev);

/* 事件循环 */
while (1) {
    epoll_wait(epfd, events, MAX_EVENTS, -1);
    for (int i = 0; i < n; i++) {
        if (events[i].events & EPOLLIN) {
            struct uffd_msg msg;
            read(events[i].data.fd, &msg, sizeof(msg));
            /* 处理 msg */
        }
    }
}
```

内核侧，`userfaultfd_poll()`（`fs/userfaultfd.c:938`）在 `fault_pending_wqh` 或 `event_wqh` 有条目时返回 `EPOLLIN`：

```c
smp_mb();  /* 确保 waitqueue_active 不被 CPU 重排到 poll_wait 之前 */
if (waitqueue_active(&ctx->fault_pending_wqh))
    ret = EPOLLIN;
else if (waitqueue_active(&ctx->event_wqh))
    ret = EPOLLIN;
```

注意：`userfaultfd_poll()` 要求 fd 必须以 `O_NONBLOCK` 打开，否则直接返回 `EPOLLERR`（`fs/userfaultfd.c:952`）。这是为了防止混淆——`poll()` 不保证 `read()` 不会阻塞，所以 uffd 要求这两者必须一致。

### 13.2 `UFFD_USER_MODE_ONLY` 标志

```c
#define UFFD_USER_MODE_ONLY 1  /* include/uapi/linux/userfaultfd.h:384 */
```

这个标志创建的 uffd 只能处理用户态触发的缺页，拒绝处理内核态触发的缺页（如 `get_user_pages()`）。判断逻辑（`fs/userfaultfd.c:413`）：

```c
if (!(vmf->flags & FAULT_FLAG_USER) && (ctx->flags & UFFD_USER_MODE_ONLY))
    goto out;   /* 内核触发的缺页，跳过 uffd 处理 */
```

普通用户（无 `CAP_SYS_PTRACE`，`sysctl_unprivileged_userfaultfd == 0`）只能创建带 `UFFD_USER_MODE_ONLY` 的 uffd（`fs/userfaultfd.c:2169`）：

```c
static inline bool userfaultfd_syscall_allowed(int flags)
{
    if (flags & UFFD_USER_MODE_ONLY)
        return true;                        /* 用户模式始终允许 */
    if (capable(CAP_SYS_PTRACE))
        return true;                        /* 特权用户始终允许 */
    return sysctl_unprivileged_userfaultfd; /* 取决于 sysctl */
}
```

### 13.3 多 uffd 实例的并发处理

一个 handler 进程可以同时管理多个 uffd 实例（例如，每个 VM 实例一个 uffd，handler 统一处理）：

```
handler 进程
    |
    +--epoll 监控 uffd_1（VM-A 的内存）
    +--epoll 监控 uffd_2（VM-B 的内存）
    +--epoll 监控 uffd_3（VM-C 的内存）
    |
    +-- 事件循环：
          epoll_wait() 返回有事件的 fd
          根据 fd 路由到对应 VM 的处理逻辑
          UFFDIO_COPY 填充页面
          唤醒对应 VM 的 fault 线程
```

---

## 14. 生命周期管理与非协作事件

### 14.1 非协作事件的挑战

uffd 的设计区分了两类场景：

- **协作型（cooperative）**：handler 主动控制被监控进程的内存布局，被监控进程配合 handler 的节奏（典型：CRIU 恢复阶段）。
- **非协作型（non-cooperative）**：被监控进程可以自由调用 `fork()`、`mremap()`、`munmap()` 等系统调用，这些操作会改变受 uffd 监控的内存布局，内核需要通知 handler。

### 14.2 Fork 事件（`UFFD_FEATURE_EVENT_FORK`）

当被监控进程调用 `fork()` 时：

1. 内核在 `dup_userfaultfd()`（`fs/userfaultfd.c:635`）中为子进程的每个 uffd-registered VMA 创建新的 `userfaultfd_ctx`
2. 新的 ctx 与父进程的 ctx 关联（通过 `userfaultfd_fork_ctx`）
3. 通过 `dup_userfaultfd_complete()` 发送 `UFFD_EVENT_FORK` 事件给 handler
4. 事件消息中包含子进程新 uffd 的文件描述符（`msg.arg.fork.ufd`）
5. Handler 读取此事件后获得子进程的 uffd fd，可以继续监控子进程

若 handler 不处理 `UFFD_EVENT_FORK`（或未协商此 feature），则 `dup_userfaultfd()` 会直接清除子进程 VMA 的 uffd 上下文（`fs/userfaultfd.c:645`）：

```c
if (!(octx->features & UFFD_FEATURE_EVENT_FORK)) {
    userfaultfd_reset_ctx(vma);
    return 0;
}
```

### 14.3 Remap 事件（`UFFD_FEATURE_EVENT_REMAP`）

被监控进程调用 `mremap()` 时，内核在 `mremap_userfaultfd_prep()` 和 `mremap_userfaultfd_complete()` 中（`fs/userfaultfd.c:740`）：

1. Prep 阶段：获取 ctx 引用，递增 `mmap_changing` 计数，阻止并发 fill 操作
2. Complete 阶段：发送包含 `from/to/len` 的 `UFFD_EVENT_REMAP` 事件
3. Handler 收到事件后更新自己内部维护的地址映射表

### 14.4 Remove/Unmap 事件

`userfaultfd_remove()`（`fs/userfaultfd.c:792`）在 `munmap()` 或 `madvise(MADV_DONTNEED/MADV_FREE)` 时触发，发送 `UFFD_EVENT_REMOVE` 事件。

`userfaultfd_unmap_complete()`（`fs/userfaultfd.c:859`）在 VMA 完全被拆除时发送 `UFFD_EVENT_UNMAP` 事件：

```c
ewq.msg.event = UFFD_EVENT_UNMAP;
ewq.msg.arg.remove.start = ctx->start;
ewq.msg.arg.remove.end = ctx->end;
userfaultfd_event_wait_completion(ctx->ctx, &ewq);
```

### 14.5 `mmap_changing` 与并发保护

`atomic_t mmap_changing` 是一个引用计数器，在任何非协作事件进行期间大于零。`userfaultfd_copy()`（`fs/userfaultfd.c:1616`）在开始 fill 操作前检查此计数：

```c
if (unlikely(atomic_read(&ctx->mmap_changing))) {
    if (unlikely(put_user(ret, &user_uffdio_copy->copy)))
        return -EFAULT;
    goto out;   /* 返回 -EAGAIN */
}
```

Handler 收到 `-EAGAIN` 后应该等待事件处理完成再重试 fill 操作。

### 14.6 uffd 释放

`userfaultfd_release()`（`fs/userfaultfd.c:878`）在 fd 关闭时执行：

1. 设置 `ctx->released = true`（原子写，使所有检查到此标志的代码知道 ctx 即将销毁）
2. 调用 `userfaultfd_release_all()` 清除所有关联 VMA 的 uffd 上下文
3. 唤醒所有挂起的 fault 线程（带 `range.len = 0` 的 `wake_all`），让它们以 `VM_FAULT_RETRY` 返回
4. 唤醒所有 event 等待者
5. 通过 `wake_up_poll(&ctx->fd_wqh, EPOLLHUP)` 通知 epoll fd 已关闭

被唤醒的 fault 线程会检查 `READ_ONCE(ctx->released)`（`fs/userfaultfd.c:451`），发现已释放后返回 `VM_FAULT_RETRY`，让缺页处理重试（此时 VMA 已无 uffd 上下文，走正常内核分配路径）。

---

## 15. QEMU 热迁移应用

### 15.1 VM 热迁移概述

VM 热迁移（Live Migration）是虚拟化技术的核心功能：在不中断虚拟机运行的情况下，将 Guest 的状态（CPU、内存、设备）从源主机迁移到目标主机。内存迁移是其中最复杂的部分，因为内存大（通常数十 GB），且 Guest 在迁移过程中持续修改内存。

### 15.2 Pre-Copy 迁移（预拷贝）

传统的预拷贝策略：

```
阶段 1（传输阶段）：
  源机 QEMU 将 Guest 内存分批传输到目标机
  同时用 WP 追踪新产生的脏页
  目标机 QEMU 接收并缓存

阶段 2（迭代脏页同步）：
  针对上一轮的脏页再次传输
  直到脏页速率 < 网络带宽阈值

阶段 3（最终切换）：
  暂停 Guest（stop-and-copy）
  传输最后一批脏页
  在目标机上恢复 Guest（down-time 通常 < 100ms）
```

QEMU 使用 uffd-WP 实现脏页追踪（代替传统的 `/proc/PID/pagemap` 或 `soft-dirty` 位）的优势：
- 精确到页（4K 粒度），而 `soft-dirty` 只在 TLB flush 边界清除
- 可以细粒度控制哪些区域受保护
- 无需 root 权限（配合 `UFFD_USER_MODE_ONLY`）

```
QEMU Pre-Copy 使用 uffd-WP：

QEMU（源机）                              QEMU（目标机）
     |                                         |
     |--创建 uffd fd                           |
     |--UFFDIO_REGISTER(mode=WP)               |
     |  注册 Guest 内存区域                    |
     |                                         |
     |  迭代迁移循环：                         |
     |    for each dirty page:                 |
     |      ioctl(UFFDIO_COPY,                 |
     |            src=page_data,               |
     |            dst=remote_addr)             |--接收页面数据
     |      ioctl(UFFDIO_WRITEPROTECT, WP=1)   |
     |           对该页重新加写保护             |
     |                                         |
     |  WP fault 事件循环（另一线程）：         |
     |    read(uffd_fd) -> msg                 |
     |    记录 dirty_pages.add(msg.address)    |
     |    UFFDIO_WRITEPROTECT(WP=0, DONTWAKE)  |
     |                                         |
     +-- 脏页速率 < 阈值 -> 进入 stop-and-copy|
```

### 15.3 Post-Copy 迁移（后拷贝）

后拷贝策略：先迁移 CPU 状态，立即在目标机上启动 Guest，内存按需从源机拉取。这大幅降低了停机时间（down-time），代价是迁移期间的性能抖动（按需拉取有延迟）。

userfaultfd MISSING 模式天然适合实现 post-copy：

```
Post-Copy 迁移流程（完整时序图）：

源机 QEMU         网络             目标机 QEMU         目标机 Guest
     |               |                   |                    |
     |--传输CPU状态-->|----------------->|                    |
     |               |                   |--在目标恢复 Guest->|
     |               |                   |--创建 uffd fd      |
     |               |                   |--mmap Guest 内存   |
     |               |                   |--UFFDIO_REGISTER   |
     |               |                   |  mode=MISSING      |
     |               |                   |                    |
     |               |                   |                    |--访问地址 A
     |               |                   |                    |  (page fault)
     |               |                   |<--read(uffd_fd)----|
     |               |                   |   msg.address = A  |
     |               |                   |  fault 线程挂起    |
     |               |                   |                    |
     |<--请求页面 A---|                   |                    |
     |--发送页面 A--->|----------------->|                    |
     |               |                   |--ioctl(UFFDIO_COPY)|
     |               |                   |  dst=A, src=data   |
     |               |                   |--唤醒 fault 线程-->|
     |               |                   |                    |--继续执行
     |               |                   |                    |
     |  (并行传输其余 |                   |                    |
     |   未访问的页面)|                   |                    |
     |               |                   |                    |
     +-- 传输完所有页面 -> 迁移完成 ------+--------------------+
```

### 15.4 QEMU 实现要点

QEMU 在使用 uffd 时的关键实现细节：

1. **多线程 handler**：QEMU 通常使用专用的 uffd handler 线程（通常 1-4 个），通过 epoll 处理缺页事件，避免阻塞主线程（vCPU 线程）。

2. **批量处理**：利用 `UFFDIO_COPY_MODE_DONTWAKE` 批量填充多个相邻页面，减少上下文切换次数，最后统一调用 `UFFDIO_WAKE`。

3. **预取（prefetch）**：当收到地址 A 的缺页事件时，handler 可以主动填充 [A, A+32K) 范围内的页面，利用空间局部性减少后续缺页次数。

4. **降级处理**：若源机响应超时，handler 可以用 `UFFDIO_ZEROPAGE` 先填充零页，让 Guest 继续运行，后台再纠错。

---

## 16. UFFD 与 CRIU（Checkpoint/Restore）

### 16.1 CRIU 简介

CRIU（Checkpoint/Restore In Userspace）是 Linux 上的进程级检查点/恢复工具，能够将运行中的进程（包括整个容器）保存到磁盘，并在稍后（或不同机器上）恢复。

内存恢复是 CRIU 的性能瓶颈：传统方式需要将所有内存页预先全部从快照文件加载到内存，才能启动进程。对于内存密集型应用（如数据库），这导致极长的恢复时间。

### 16.2 CRIU 懒恢复（Lazy Restore）

CRIU 利用 uffd MISSING 模式实现内存的懒恢复（lazy restore）：

```
CRIU 懒恢复流程：

CRIU（恢复端）                          被恢复进程
     |                                       |
     |--创建 uffd fd                         |
     |--mmap 所有内存区域（不实际加载）       |
     |--UFFDIO_REGISTER(mode=MISSING)         |
     |--恢复进程状态（CPU寄存器、文件描述符等）|
     |--放行进程开始执行------------------->|
     |                                       |--访问内存地址 P
     |                                       |  (page fault)
     |<--read(uffd_fd)                       |
     |   msg.address = P                     |  挂起等待
     |                                       |
     |--从快照文件读取地址 P 对应的内容        |
     |--ioctl(UFFDIO_COPY, dst=P, src=data)  |
     |--唤醒进程---------------------------->|
     |                                       |--继续执行（从快照恢复后的状态）
     |                                       |
     |  (仅在实际访问时才加载内存，           |
     |   大量未访问的页面永远不需要加载)       |
```

**优势**：进程"启动时间"大幅缩短，只需恢复 CPU 状态和少量立即需要的内存页，其余按需加载。对于许多应用，实际访问的内存只占全部内存的小部分。

### 16.3 CRIU 与 shmem（`UFFD_FEATURE_MINOR_SHMEM`）

当被恢复的进程使用了 shmem（System V 共享内存、匿名共享 mmap 等）时，CRIU 需要 `UFFD_FEATURE_MINOR_SHMEM` 来正确处理 MINOR 类型的缺页（page cache 中已有内容但 PTE 未建立）：

```c
/* CRIU 协商 shmem MINOR 支持 */
struct uffdio_api api = {
    .api      = UFFD_API,
    .features = UFFD_FEATURE_MISSING_SHMEM |
                UFFD_FEATURE_MINOR_SHMEM,
};
ioctl(uffd_fd, UFFDIO_API, &api);

/* 注册 shmem 区域 */
struct uffdio_register reg = {
    .range = { .start = shmem_addr, .len = shmem_len },
    .mode  = UFFDIO_REGISTER_MODE_MISSING |
             UFFDIO_REGISTER_MODE_MINOR,
};
ioctl(uffd_fd, UFFDIO_REGISTER, &reg);
```

### 16.4 hugetlbfs 支持

对于使用大页的应用（如使用 1G 大页的数据库），CRIU 需要：
- `UFFD_FEATURE_MISSING_HUGETLBFS`：处理 hugetlbfs MISSING 缺页
- `UFFD_FEATURE_MINOR_HUGETLBFS`：处理 hugetlbfs MINOR 缺页

大页的 uffd 处理路径与普通页基本一致，但使用 `userfaultfd_huge_must_wait()`（`fs/userfaultfd.c:230`）代替 `userfaultfd_must_wait()`，因为大页的页表 walk 路径不同（使用 `hugetlb_walk()`）。

### 16.5 容器迁移场景

在容器（Docker/Kubernetes）级别的热迁移中，uffd 的使用方式：

```
容器迁移流程：

源节点 containerd              目标节点 containerd
     |                               |
     |--暂停容器中所有进程            |
     |--CRIU checkpoint              |
     |  生成快照（pages.img 等）      |
     |--传输快照到目标节点---------->|
     |                               |--CRIU restore（懒恢复模式）
     |                               |  uffd MISSING + shmem MINOR
     |                               |--解冻容器进程
     |                               |
     |                               |  按需从快照加载内存
     |                               |  或从源节点按需拉取（网络 restore）
```

---

## 17. 内核内部 userfaultfd 事件

### 17.1 非协作事件完整列表

除了缺页事件（PAGEFAULT），uffd 还支持以下内核内部事件通知，统称"非协作事件"（non-cooperative events）：

| 事件 | Feature 标志 | 触发时机 | 消息格式 |
|-----|------------|----------|---------|
| `UFFD_EVENT_FORK` | `UFFD_FEATURE_EVENT_FORK` | `fork()` 完成后 | `msg.arg.fork.ufd`（新 fd） |
| `UFFD_EVENT_REMAP` | `UFFD_FEATURE_EVENT_REMAP` | `mremap()` 完成后 | `msg.arg.remap.from/to/len` |
| `UFFD_EVENT_REMOVE` | `UFFD_FEATURE_EVENT_REMOVE` | `munmap()` 或 `madvise(DONTNEED)` | `msg.arg.remove.start/end` |
| `UFFD_EVENT_UNMAP` | `UFFD_FEATURE_EVENT_UNMAP` | VMA 完全解除映射 | `msg.arg.remove.start/end` |

这些事件使 handler 能够跟踪被监控进程的内存布局变化，维护自己的"影子地址空间"（shadow address space），这对于 CRIU、QEMU 等需要精确追踪内存布局的工具至关重要。

### 17.2 UFFD_EVENT_FORK 详细流程

`dup_userfaultfd()` → `dup_userfaultfd_complete()` 流程（`fs/userfaultfd.c:635,701`）：

```
fork() 在内核中调用 copy_mm()
     |
     v
dup_userfaultfd(vma, &fcs)   [对每个 uffd-registered VMA]
     |
     +-- 若父 ctx 未启用 EVENT_FORK：清除子进程 VMA 的 uffd ctx，return
     |
     +-- 分配 userfaultfd_fork_ctx (fctx)
     +-- 为子进程分配新的 userfaultfd_ctx (ctx_new)
     |   ctx_new 复制父 ctx 的 flags 和 features
     +-- 递增父 ctx 的 mmap_changing（阻止并发 fill）
     +-- 将 fctx 加入 fcs 列表
     v

fork() 完成后：
dup_userfaultfd_complete(&fcs)
     |
     +-- 对每个 fctx：
         dup_fctx(fctx)
             |
             +-- 构造 UFFD_EVENT_FORK 消息
             |   msg.arg.reserved.reserved1 = (unsigned long)ctx_new
             |
             +-- userfaultfd_event_wait_completion(父 ctx, &ewq)
             |   将 ewq 挂入 event_wqh，等待 handler 处理
             |
             v (handler read() 获取 UFFD_EVENT_FORK 消息)

handler 侧：
     |
     +-- read() 获取 UFFD_EVENT_FORK 事件
     +-- resolve_userfault_fork()：为 ctx_new 创建新的 fd
     |   msg.arg.fork.ufd = 新 fd
     +-- 将 UFFD_EVENT_FORK 消息回写给用户态
     +-- 用户态 handler 获取新 fd，开始监控子进程
```

### 17.3 `userfaultfd_event_wait_completion()`

`fs/userfaultfd.c:560`，非协作事件使用 `event_wqh` 而非 `fault_pending_wqh`，其等待模式为 `TASK_KILLABLE`（可被 SIGKILL 中断）：

```c
void userfaultfd_event_wait_completion(struct userfaultfd_ctx *ctx,
                                       struct userfaultfd_wait_queue *ewq)
{
    spin_lock_irq(&ctx->event_wqh.lock);
    __add_wait_queue(&ctx->event_wqh, &ewq->wq);
    for (;;) {
        set_current_state(TASK_KILLABLE);
        if (ewq->msg.event == 0)   /* 事件已被 handler 处理 */
            break;
        if (READ_ONCE(ctx->released) || fatal_signal_pending(current))
            break;  /* ctx 已释放或被 SIGKILL */

        wake_up_poll(&ctx->fd_wqh, EPOLLIN);  /* 通知 handler */
        schedule();
    }
    atomic_dec(&ctx->mmap_changing);
}
```

---

## 18. 安全限制与访问控制

### 18.1 `unprivileged_userfaultfd` sysctl

`fs/userfaultfd.c:36`：

```c
static int sysctl_unprivileged_userfaultfd __read_mostly;
```

sysctl 路径：`/proc/sys/vm/unprivileged_userfaultfd`

默认值为 `0`（禁止非特权用户使用全功能 uffd）。

这个控制的历史背景：userfaultfd 在最初设计时允许非特权用户创建可处理内核态缺页（`get_user_pages()` 触发）的 uffd。然而，这被发现可以用来制造条件竞争（race condition），延长内核访问用户内存的时间窗口，辅助其他漏洞利用。因此在 Linux 5.11（2021年）中默认关闭了非特权访问。

相关 CVE 参考：Jann Horn 在 2018 年发现 uffd 可以辅助 double-fetch 类型的内核漏洞利用（如 CVE-2016-6187）。

### 18.2 `UFFD_USER_MODE_ONLY` 限制

无论 sysctl 如何设置，任何用户都可以创建 `UFFD_USER_MODE_ONLY` 的 uffd：

```c
/* fs/userfaultfd.c:2169 */
static inline bool userfaultfd_syscall_allowed(int flags)
{
    if (flags & UFFD_USER_MODE_ONLY)
        return true;   /* 始终允许 user-mode-only */
    if (capable(CAP_SYS_PTRACE))
        return true;   /* root / CAP_SYS_PTRACE 始终允许 */
    return sysctl_unprivileged_userfaultfd;  /* 由 sysctl 决定 */
}
```

`UFFD_USER_MODE_ONLY` 的安全性来自于：它只能拦截用户态主动触发的缺页（`vmf->flags & FAULT_FLAG_USER`），无法延长内核态访问用户内存的时间，因此不存在辅助内核漏洞利用的风险。

### 18.3 `CAP_SYS_PTRACE` 要求

全功能 uffd（无 `UFFD_USER_MODE_ONLY`，可处理内核 gup 触发的缺页）需要 `CAP_SYS_PTRACE` 能力，这与 `ptrace()` 系统调用的权限要求一致——两者都允许一个进程"控制"另一个进程的内存状态，安全级别相当。

### 18.4 sysctl 的配置建议

```bash
# 查看当前值
cat /proc/sys/vm/unprivileged_userfaultfd

# 允许非特权用户使用（不推荐，除非有明确需求）
echo 1 > /proc/sys/vm/unprivileged_userfaultfd

# 在容器化环境中，建议通过 /dev/userfaultfd 设备控制权限
# 而不是全局开启 sysctl
```

### 18.5 内存安全：`msg_init()` 清零

`fs/userfaultfd.c:181`：

```c
static inline void msg_init(struct uffd_msg *msg)
{
    BUILD_BUG_ON(sizeof(struct uffd_msg) != 32);
    memset(msg, 0, sizeof(struct uffd_msg));  /* 防止内核数据泄露 */
}
```

`uffd_msg` 结构中有多个 `reserved` 字段（填充对齐用），若不清零直接发送给用户态，可能泄露内核栈上的旧数据。`msg_init()` 通过 `memset` 确保所有字段（包括填充）都是零，这是内核"信息泄露"防护的标准做法。

---

## 19. 性能考量与优化

### 19.1 用户态 Round-Trip 延迟

uffd 的根本性能开销来自于用户态 round-trip：每次缺页需要：
1. Fault 线程陷入内核（syscall overhead）
2. 内核构造消息、唤醒 handler（context switch）
3. Handler 读取消息（read syscall）
4. Handler 准备数据、调用 ioctl（ioctl syscall）
5. 内核安装 PTE、唤醒 fault 线程（context switch）
6. Fault 线程恢复执行（context switch）

典型延迟：10-100 微秒/缺页（取决于数据来源）。相比之下，内核直接处理匿名缺页通常在 1-5 微秒。

这意味着 uffd 不适合高频缺页场景（如实时计算密集型程序），而适合处理频率低、每次处理代价高的场景（如网络数据拉取）。

### 19.2 批量处理优化

**`DONTWAKE` 模式 + `UFFDIO_WAKE`**：

最重要的批量优化是延迟唤醒：

```c
/* 批量填充 N 个页面，只在最后唤醒 */
for (i = 0; i < N; i++) {
    struct uffdio_copy copy = {
        .dst  = base_addr + i * PAGE_SIZE,
        .src  = data_buf + i * PAGE_SIZE,
        .len  = PAGE_SIZE,
        .mode = UFFDIO_COPY_MODE_DONTWAKE,  /* 不逐个唤醒 */
    };
    ioctl(uffd_fd, UFFDIO_COPY, &copy);
}

/* 统一唤醒 */
struct uffdio_range wake_range = {
    .start = base_addr,
    .len   = N * PAGE_SIZE,
};
ioctl(uffd_fd, UFFDIO_WAKE, &wake_range);
```

这将 N 次 context switch 减少到 1 次（最后的 WAKE），大幅提升批量填充场景的吞吐量。

**多线程 handler**：

单个 uffd fd 可以被多个 handler 线程同时 `read()`，内核通过 `fault_pending_wqh` 的锁保证每个缺页只被一个线程读到（FIFO 语义，从队列尾取）：

```c
/* fs/userfaultfd.c:919 */
/* walk in reverse to provide FIFO behavior to read userfaults */
wq = list_last_entry(&wqh->head, typeof(*wq), entry);
```

多线程 handler 可以并行处理多个缺页，但需要注意数据依赖（不同缺页之间的顺序）。

### 19.3 地址预取策略

收到缺页事件时，handler 不必只填充触发缺页的那一个页面，可以主动预取相邻页面：

```
缺页地址 P 触发事件
     |
     v
handler 分析：P 附近的页面很可能也会被访问
     |
     v
填充 [P - 32K, P + 32K) 的所有页面（共 16 个，使用 DONTWAKE）
     |
     v
唤醒 fault 线程
     |
     v
后续 15 个页面的缺页不再触发 uffd（PTE 已存在）
```

预取的有效性取决于应用的访问模式：
- 顺序访问（如文件 I/O）：预取效果极好，接近零延迟
- 随机访问（如哈希表查找）：预取收益有限，可能浪费内存

### 19.4 非阻塞异步模式

通过 `O_NONBLOCK` + epoll 实现完全异步的 handler：

```
handler 事件循环（无阻塞）：

 epoll_wait() ──等待新事件──────┐
       ↑                        │
       │    ┌───读取 uffd_msg   │
       │    │   准备数据        │
       │    │   ioctl COPY      │
       │    │   唤醒 fault 线程 │
       └────┘                   │
              完成一个缺页事件  │
              继续处理其他 fd ──┘
```

这种方式使一个 handler 线程能够同时管理数百个 uffd 实例（对应数百个 VM 或容器），适合云平台的规模化部署。

### 19.5 `userfaultfd_must_wait()` 优化

如前所述（第 6.3 节），在挂入等待队列后调用 `userfaultfd_must_wait()` 检查 PTE 状态，避免了"并发填充导致不必要的等待"这种情况。这是一种无锁（lockless）的乐观检查，在高并发场景下（多个 fault 线程、多个 fill 线程）显著减少了平均等待时间。

---

## 20. UFFD 与 KSM 的交互

### 20.1 KSM 简介

KSM（Kernel Samepage Merging，内核同页合并）是内存去重机制：KSM 扫描内存中内容相同的匿名页，将它们合并为一个物理页（写时复制共享），节省内存。KSM 只扫描被 `madvise(MADV_MERGEABLE)` 标记的区域。

### 20.2 UFFD 与 KSM 的冲突

当同一内存区域既被 KSM 管理又被 uffd 监控时，存在语义上的张力：

**场景 1：uffd-MISSING + KSM**

KSM 可能会主动填充 uffd 监控区域中的空白页（为了扫描内容做合并），这会绕过 uffd 的 MISSING 通知机制。内核通过 `vm_flags` 检查阻止 KSM 操作已注册 uffd MISSING 的 VMA。

**场景 2：uffd-WP + KSM**

KSM 合并后的页面是写保护的（COW 语义），若再叠加 uffd-WP，写操作会同时触发 KSM 的 COW 和 uffd-WP 事件。内核需要正确区分：
- KSM 的写保护（用于 COW 分裂）
- uffd 的写保护（用于脏页追踪）

这两种写保护使用不同的 PTE 标志位来区分，内核在 `do_wp_page()` 中按顺序处理：先检查 KSM COW，再检查 uffd-WP。

**场景 3：uffd-MINOR + KSM**

MINOR 模式需要 page cache 中已有内容，而 KSM 合并的是匿名页（无 page cache），因此两者通常不会冲突。MINOR 模式主要用于 shmem/hugetlbfs，而 KSM 不操作 shmem（默认情况下）。

### 20.3 实践建议

在 VM 热迁移场景中：
- **源机**：Guest 内存区域通常设置 `MADV_MERGEABLE`（通过 KSM 节省内存）
- **目标机**：迁移期间应避免对接收区域使用 KSM，因为区域内容在迁移过程中频繁变化，KSM 扫描收益低且增加 CPU 开销
- **迁移完成后**：可以重新开启 KSM

```c
/* 迁移期间临时关闭目标区域的 KSM */
madvise(guest_mem, guest_mem_len, MADV_UNMERGEABLE);

/* 注册 uffd */
ioctl(uffd_fd, UFFDIO_REGISTER, &reg);

/* ... 迁移过程 ... */

/* 迁移完成后恢复 KSM */
ioctl(uffd_fd, UFFDIO_UNREGISTER, &range);
madvise(guest_mem, guest_mem_len, MADV_MERGEABLE);
```

---

## 21. 调试与监控

### 21.1 `/proc/PID/fd` 查看 uffd 状态

每个 uffd fd 在 `/proc/PID/fdinfo/` 中有对应条目，通过 `userfaultfd_show_fdinfo()`（`fs/userfaultfd.c:2081`）输出：

```
$ cat /proc/PID/fdinfo/N
pos:    0
flags:  02
mnt_id: 12
ino:    XYZ
pending:    3      <- 待处理（未 read）的缺页数
total:      5      <- 总挂起缺页数（pending + 处理中）
API:    aa:xxxx:yyyy  <- UFFD_API:features:ioctls
```

这对于调试 handler 是否及时处理缺页事件非常有用。

### 21.2 ftrace 追踪

内核提供了 tracepoint 追踪 uffd 关键路径：

```bash
# 追踪 handle_userfault 调用
echo 1 > /sys/kernel/debug/tracing/events/exceptions/handle_userfault/enable

# 追踪 mfill_atomic 操作
echo 1 > /sys/kernel/debug/tracing/events/mm/userfaultfd/enable
```

### 21.3 常见错误码

| 错误码 | 原因 | 解决方案 |
|-------|------|---------|
| `-EINVAL` | UFFDIO_API 未调用，或 ioctl 参数非法 | 确保先调用 UFFDIO_API；检查地址对齐 |
| `-EAGAIN` | `mmap_changing > 0`（非协作事件进行中） | 等待事件处理完成后重试 |
| `-EEXIST` | 目标 PTE 已存在（并发 fill） | 正常情况，忽略此错误 |
| `-ENOENT` | VMA 未注册 uffd 或地址不在范围内 | 检查 UFFDIO_REGISTER 是否正确 |
| `-ESRCH` | mm 已被释放（进程退出） | 停止 fill 操作，清理资源 |
| `-EFAULT` | 用户态指针非法 | 检查传入的地址参数 |

---

## 22. 总结

### 22.1 userfaultfd 的设计精华

userfaultfd 是 Linux 内核中"内核/用户协作"设计的典范。它解决了一个根本性的问题：如何让内核将本来完全由内核控制的操作（缺页处理）安全地委托给用户态，同时保证：

1. **正确性**：挂起线程、填充页面、唤醒线程的全过程是原子且一致的，无数据竞争
2. **安全性**：通过 capability 检查和 `UFFD_USER_MODE_ONLY` 防止权限提升
3. **性能**：`userfaultfd_must_wait()` 的乐观检查、`DONTWAKE` 批处理、per-VMA 锁优化
4. **灵活性**：三种故障模式、完整的事件通知体系、epoll 集成

### 22.2 架构层次回顾

```
应用层：  QEMU / CRIU / 用户态文件系统 / 自定义内存管理器
         |
接口层：  userfaultfd(2) 系统调用 / /dev/userfaultfd 设备
         ioctl (UFFDIO_API/REGISTER/COPY/ZEROPAGE/CONTINUE/
                WRITEPROTECT/MOVE/POISON/WAKE/UNREGISTER)
         read() 读取 uffd_msg
         |
控制层：  fs/userfaultfd.c
         userfaultfd_ctx（等待队列体系、feature/flag 管理）
         handle_userfault()（挂起 fault 线程、通知 handler）
         userfaultfd_ioctl()（分发 fill/wp 操作）
         |
操作层：  mm/userfaultfd.c
         mfill_atomic_copy/zeropage/continue/poison
         mwriteprotect_range / uffd_wp_range
         mfill_atomic_install_pte（PTE 安装）
         |
硬件层：  CPU 缺页异常（#PF）
         页表（pgd/p4d/pud/pmd/pte）
         TLB flush
```

### 22.3 版本演进

| Linux 版本 | 新增特性 |
|-----------|---------|
| 4.3 | userfaultfd 首次合入，支持匿名内存 MISSING 模式 |
| 4.11 | WP 模式（写保护追踪） |
| 5.7 | MINOR 模式（shmem/hugetlb 按需填充） |
| 5.11 | `unprivileged_userfaultfd` 默认改为 0（安全加固） |
| 5.13 | `UFFD_FEATURE_WP_UNPOPULATED` |
| 5.14 | `UFFD_FEATURE_EXACT_ADDRESS`；`UFFD_USER_MODE_ONLY` |
| 6.1 | `/dev/userfaultfd` 设备节点 |
| 6.3 | `UFFD_FEATURE_WP_ASYNC`（异步 WP） |
| 6.6 | `UFFD_FEATURE_POISON`（UFFDIO_POISON） |
| 6.8 | `UFFD_FEATURE_MOVE`（UFFDIO_MOVE） |

### 22.4 关键文件速查

| 文件 | 内容 |
|-----|------|
| `include/uapi/linux/userfaultfd.h` | UAPI：ioctl 命令、数据结构、常量定义 |
| `include/linux/userfaultfd_k.h` | 内核内部：`userfaultfd_ctx` 结构、内联函数 |
| `include/linux/mm_types.h:1052` | `vm_area_struct` 中的 `vm_userfaultfd_ctx` 字段 |
| `fs/userfaultfd.c` | uffd 核心逻辑：fd 创建、ioctl 分发、handle_userfault、事件通知 |
| `mm/userfaultfd.c` | 内存操作后端：mfill_atomic_*、mwriteprotect_range、uffd_wp_range |
| `mm/fault.c` | 缺页处理主路径：调用 handle_userfault |

---

*由 Claude Code 分析生成*

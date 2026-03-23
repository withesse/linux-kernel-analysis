# Linux io_uring 基础架构深度解析

> 基于 Linux Kernel 源码深度分析
> 主要路径：`io_uring/`、`include/uapi/linux/io_uring.h`、`include/linux/io_uring_types.h`
> 内核版本：基于 6.x mainline

---

## 目录

1. [设计背景：从 AIO 的缺陷说起](#1-设计背景从-aio-的缺陷说起)
2. [三大创新与整体架构](#2-三大创新与整体架构)
3. [SQ/CQ 环形队列深度解析](#3-sqcq-环形队列深度解析)
4. [io_uring_sqe：提交队列条目完整解析](#4-io_uring_sqe提交队列条目完整解析)
5. [io_uring_cqe：完成队列条目解析](#5-io_uring_cqe完成队列条目解析)
6. [生产者-消费者内存序](#6-生产者-消费者内存序)
7. [io_kiocb：请求核心数据结构](#7-io_kiocb请求核心数据结构)
8. [请求状态机与引用计数](#8-请求状态机与引用计数)
9. [提交路径：从系统调用到操作执行](#9-提交路径从系统调用到操作执行)
10. [完成路径：从操作完成到 CQE 写入](#10-完成路径从操作完成到-cqe-写入)
11. [SQPOLL 模式：内核线程驱动提交](#11-sqpoll-模式内核线程驱动提交)
12. [IOPOLL 模式：轮询完成队列](#12-iopoll-模式轮询完成队列)
13. [io-wq 工作队列](#13-io-wq-工作队列)
14. [操作类型完整列表](#14-操作类型完整列表)
15. [内存映射管理](#15-内存映射管理)
16. [链式请求与高级调度](#16-链式请求与高级调度)
17. [io_ring_ctx：环上下文结构](#17-io_ring_ctx环上下文结构)
18. [性能关键设计决策](#18-性能关键设计决策)

---

## 1. 设计背景：从 AIO 的缺陷说起

### 1.1 Linux AIO 的根本缺陷

在 io_uring 出现之前（内核 5.1，2019年），Linux 的异步 I/O 格局一片混乱，每种方案都有无法回避的缺陷。

**POSIX AIO（glibc 实现）**

POSIX 标准规定了 `aio_read()` / `aio_write()` 等接口，但 glibc 的实现本质上是用户态线程池模拟。每个异步请求都在一个后台 pthread 中同步执行，然后通过信号（`SIGEV_SIGNAL`）或线程回调通知应用。这意味着：
- 实际上没有绕过阻塞，只是把阻塞转移到另一个线程
- 线程创建/销毁开销巨大
- 信号通知机制本身就是 per-signal 全局串行的

**内核原生 AIO（`io_submit` / `io_getevents`）**

内核 AIO 是真正的异步路径，但有两个无法绕开的硬限制：

第一，只支持以 `O_DIRECT` 打开的文件。所有缓存文件 I/O 都会同步阻塞在 `io_submit()` 调用内部，表现为"虚假的"提交阻塞。根本原因是页缓存路径下的锁竞争（如 `i_rwsem`）在异步路径中很难正确处理。

第二，完成必须通过 `io_getevents()` 轮询。没有高效的等待机制，应用要么忙轮询（高 CPU），要么设置超时睡眠（高延迟）。

第三，提交和收割各需一次系统调用，在高 IOPS 场景下系统调用本身的开销不可忽视。

```
内核 AIO 的调用序列（每个 I/O 请求）：
┌──────────┐      ┌──────────┐      ┌──────────┐
│io_submit │      │  内核驱  │      │io_getevent│
│(syscall) │─────>│  动层    │─────>│ (syscall)│
└──────────┘      └──────────┘      └──────────┘
  1次syscall        实际I/O           1次syscall
  每请求开销        只支持O_DIRECT   需要轮询或等待
```

**epoll + 非阻塞 I/O**

epoll 擅长事件通知，但其本质仍是同步执行 I/O。收到 `EPOLLIN` 后必须调用 `read()`，每次数据到来至少产生两次系统调用（`epoll_wait` + `read`），在高频小包场景下开销显著。

**splice / sendfile**

这两者虽然实现了零拷贝，但接口单一，无法构成通用异步框架，且仅限于特定文件类型之间的数据传输。

### 1.2 AIO 设计层面的问题总结

从设计层面看，内核 AIO 存在以下根本性问题：

```
【问题一】共享状态需要系统调用边界
  用户态 ---(syscall)---> 内核态
  每次提交/收割都需要穿越用户-内核边界
  在高 IOPS 场景（数百万 IOPS）下，这是主要瓶颈

【问题二】不支持统一异步模型
  文件 I/O：部分支持（仅 O_DIRECT）
  网络 I/O：不支持
  定时器、信号：不支持
  → 应用不得不为不同 I/O 类型维护不同的异步框架

【问题三】完成通知效率低
  内核写入完成结果 → 应用必须调用 io_getevents 才能看到
  无法"顺路"感知完成，必须主动轮询
```

io_uring 的出现正是为了从根本上解决上述问题。

---

## 2. 三大创新与整体架构

### 2.1 创新一：共享内存环（Shared Memory Rings）

io_uring 最核心的创新是在用户空间和内核之间建立两个共享内存环形队列：

- **SQ Ring（Submission Queue Ring）**：用户写入，内核读取
- **CQ Ring（Completion Queue Ring）**：内核写入，用户读取

这两个环通过 `mmap()` 映射到用户空间，用户和内核操作同一块物理内存，完全消除了数据拷贝。在零系统调用的理想情况下（配合 SQPOLL），整个 I/O 提交和完成通知都不需要陷入内核。

```
用户空间                         内核空间
┌─────────────────────────────────────────────────┐
│                  共享物理内存                    │
│  ┌──────────────┐      ┌──────────────────────┐ │
│  │  SQ Ring     │      │   SQE Array          │ │
│  │  [head][tail]│      │  [sqe0][sqe1]...     │ │
│  └──────────────┘      └──────────────────────┘ │
│  ┌──────────────┐                               │
│  │  CQ Ring     │                               │
│  │  [head][tail]│                               │
│  │  cqes[]      │                               │
│  └──────────────┘                               │
└─────────────────────────────────────────────────┘
   用户写 sq.tail          用户读 cq.head
   内核读 sq.head          内核写 cq.tail
```

### 2.2 创新二：可选内核线程（SQPOLL）

设置 `IORING_SETUP_SQPOLL` 标志后，内核会创建一个专用内核线程 `iou-sqp-<pid>`。该线程持续轮询 SQ Ring，无需用户态发起任何系统调用即可完成 I/O 提交。

对于高 IOPS 应用（如 NVMe SSD、网络 I/O 密集服务），SQPOLL 可以将系统调用开销降至接近零。

### 2.3 创新三：统一异步模型

io_uring 提供统一的操作接口（`io_uring_sqe.opcode`），覆盖：
- 文件 I/O（read/write/fsync/fallocate）
- 网络 I/O（send/recv/accept/connect）
- 文件系统操作（openat/stat/rename/unlink）
- 定时器、信号、futex
- 跨 ring 消息传递

应用只需一个 io_uring 实例即可处理所有类型的异步操作，不再需要维护多套异步框架。

### 2.4 整体架构图

```
应用程序
│
│  ① 填写 SQE（直接写共享内存，无 syscall）
│  ② io_uring_enter(fd, nr, ...) ← 可选，SQPOLL 模式下可省略
│  ③ 等待 CQE（io_uring_enter with GETEVENTS 或忙轮询）
│
▼
┌─────────────────────────────────────────────────────────────┐
│                    io_uring 核心层                           │
│                                                             │
│  SQ Ring ──────> io_submit_sqes()                          │
│                        │                                   │
│                        ▼                                   │
│              io_submit_sqe() ──> io_issue_sqe()            │
│                        │              │                    │
│                  [可直接完成]   [需要异步]                  │
│                        │              │                    │
│                        │         io-wq 工作队列            │
│                        │         (io_wq_submit_work)       │
│                        │              │                    │
│                        └──────────────┘                    │
│                                 │                          │
│                         写入 CQ Ring                       │
│                    (io_req_complete_post)                   │
└─────────────────────────────────────────────────────────────┘
│
▼
应用读取 CQE（读共享内存，无 syscall）
```

---

## 3. SQ/CQ 环形队列深度解析

### 3.1 io_rings 结构体

`io_rings` 是内核和用户空间共享的核心数据结构，定义于 `include/linux/io_uring_types.h:151`：

```c
/* include/linux/io_uring_types.h:139 */
struct io_uring {
    u32 head;
    u32 tail;
};

/* include/linux/io_uring_types.h:151 */
struct io_rings {
    struct io_uring     sq, cq;          /* SQ/CQ 头尾指针对 */
    u32                 sq_ring_mask;    /* sq_entries - 1，用于取模 */
    u32                 cq_ring_mask;    /* cq_entries - 1，用于取模 */
    u32                 sq_ring_entries; /* SQ 大小（2的幂次） */
    u32                 cq_ring_entries; /* CQ 大小（2的幂次） */
    u32                 sq_dropped;      /* 因无效索引被丢弃的 SQE 数 */
    atomic_t            sq_flags;        /* IORING_SQ_* 运行时标志 */
    u32                 cq_flags;        /* IORING_CQ_* 标志 */
    u32                 cq_overflow;     /* CQ 溢出计数 */
    struct io_uring_cqe cqes[] ____cacheline_aligned_in_smp;
};
```

关键设计点：
1. `sq_ring_mask` 和 `cq_ring_mask` 都等于 `entries - 1`，利用 `head & mask` 进行高效环形索引，避免取模运算
2. `sq_flags` 使用 `atomic_t`（内核写、用户读），`cq_flags` 反过来（用户写、内核读）
3. `cqes[]` 数组紧跟在结构体末尾，在 SMP 下对齐缓存行，减少伪共享
4. `sq` 的 `head` 由内核控制（消费 SQE 后推进），`tail` 由用户控制（添加 SQE 后推进）
5. `cq` 的 `tail` 由内核控制（生产 CQE 后推进），`head` 由用户控制（消费 CQE 后推进）

```
SQ Ring 布局：
┌─────────┬─────────┬─────────┬───────────────────┐
│ sq.head │ sq.tail │sq_ring_ │  SQ Index Array   │
│(kernel) │ (user)  │ mask    │ [i0][i1][i2]...   │
└─────────┴─────────┴─────────┴───────────────────┘
                                     │
                                     ▼ 索引到 SQE 数组
┌─────────────────────────────────────────────────┐
│            SQE Array（独立 mmap）                │
│  [sqe0][sqe1][sqe2]...[sqeN-1]                 │
└─────────────────────────────────────────────────┘

CQ Ring 布局：
┌─────────┬─────────┬─────────┬───────────────────┐
│ cq.head │ cq.tail │cq_ring_ │   cqes[]数组       │
│  (user) │(kernel) │ mask    │ [cqe0][cqe1]...   │
└─────────┴─────────┴─────────┴───────────────────┘
```

### 3.2 sq_flags 运行时标志

`include/uapi/linux/io_uring.h:569`：

```c
#define IORING_SQ_NEED_WAKEUP  (1U << 0)  /* SQPOLL 线程需要唤醒 */
#define IORING_SQ_CQ_OVERFLOW  (1U << 1)  /* CQ 环已溢出 */
#define IORING_SQ_TASKRUN      (1U << 2)  /* 任务应进入内核处理 task_work */
```

`IORING_SQ_NEED_WAKEUP` 是 SQPOLL 模式下的关键标志。当 SQPOLL 线程因空闲超时准备睡眠时，它会在睡眠前设置此标志（`io_uring/sqpoll.c:379`）。应用在写入新 SQE 后必须检查此标志，如果已设置则调用 `io_uring_enter()` 唤醒内核线程，否则 SQE 将永远不会被处理。

### 3.3 SQ 填充完整流程图

```
应用程序视角：

1. 获取可用 SQE 位置
   sq_head = atomic_load_acquire(sq.head)
   sq_tail = sq.tail (本地缓存)
   空闲槽位 = sq_entries - (sq_tail - sq_head)
   SQE 索引 = sq_tail & sq_ring_mask

2. 填充 SQE
   sqes[index].opcode = IORING_OP_READ
   sqes[index].fd = fd
   sqes[index].addr = buf
   sqes[index].len = nbytes
   sqes[index].user_data = cookie
   sq_array[sq_tail & sq_ring_mask] = index  ← SQ Index Array

3. 更新 SQ tail（smp_store_release 保证 SQE 写入对内核可见）
   smp_store_release(&sq.tail, sq_tail + 1)

4. （非 SQPOLL）调用 io_uring_enter()
   io_uring_enter(ring_fd, 1, 0, 0, NULL, 0)

内核视角（io_get_sqe，io_uring/io_uring.c:1976）：

1. 读取 SQ tail（内核端使用 smp_load_acquire）
   tail = smp_load_acquire(rings->sq.tail)
   entries = tail - cached_sq_head

2. 取出 SQE 索引
   head = cached_sq_head++ & mask
   head = sq_array[head]  ← 间接索引

3. 指向对应 SQE
   *sqe = &ctx->sq_sqes[head]

4. 处理完所有 SQE 后，更新 SQ head（通知用户可复用）
   smp_store_release(&rings->sq.head, cached_sq_head)
   （io_commit_sqring, io_uring/io_uring.c:1964）
```

### 3.4 CQ 消费完整流程图

```
内核写入 CQE（io_fill_cqe_aux，io_uring/io_uring.c:763）：

1. 获取 CQE 写入位置
   off = cached_cq_tail & (cq_entries - 1)
   cqe = &rings->cqes[off]

2. 写入 CQE 字段（使用 WRITE_ONCE 防止编译器重排）
   WRITE_ONCE(cqe->user_data, user_data)
   WRITE_ONCE(cqe->res, res)
   WRITE_ONCE(cqe->flags, cflags)
   cached_cq_tail++

3. 发布 CQ tail（smp_store_release 保证 CQE 数据先于 tail 对用户可见）
   smp_store_release(&rings->cq.tail, cached_cq_tail)
   （io_commit_cqring, io_uring/io_uring.h:399）

应用消费 CQE：

1. 读取 CQ tail（必须用 smp_load_acquire 配对内核的 smp_store_release）
   cq_tail = smp_load_acquire(cq.tail)
   cq_head = cq.head (本地缓存)
   available = cq_tail - cq_head

2. 读取 CQE
   cqe = &cqes[cq_head & cq_ring_mask]
   result = cqe->res
   cookie = cqe->user_data

3. 更新 CQ head（通知内核可以复用 CQE 槽位）
   smp_store_release(&cq.head, cq_head + 1)
```

---

## 4. io_uring_sqe：提交队列条目完整解析

`io_uring_sqe` 是用户向内核描述一个 I/O 操作的核心结构，定义于 `include/uapi/linux/io_uring.h:30`。标准 SQE 大小为 64 字节；设置 `IORING_SETUP_SQE128` 后扩展为 128 字节。

### 4.1 结构体字段完整解析

```c
/* include/uapi/linux/io_uring.h:30 */
struct io_uring_sqe {
    __u8    opcode;       /* 操作类型，见 enum io_uring_op */
    __u8    flags;        /* IOSQE_* 标志位 */
    __u16   ioprio;       /* I/O 优先级（也被 send/recv 复用为操作标志） */
    __s32   fd;           /* 目标文件描述符（或固定文件表索引） */

    /* 偏移/地址2 联合体 */
    union {
        __u64   off;      /* 文件偏移（read/write/fallocate 等） */
        __u64   addr2;    /* 部分操作的第二地址 */
        struct {
            __u32 cmd_op; /* uring_cmd 的命令操作码 */
            __u32 __pad1;
        };
    };

    /* 主地址联合体 */
    union {
        __u64   addr;            /* 缓冲区地址或 iovec 数组地址 */
        __u64   splice_off_in;   /* splice 输入偏移 */
        struct {
            __u32 level;         /* setsockopt level */
            __u32 optname;       /* setsockopt optname */
        };
    };

    __u32   len;          /* 缓冲区大小或 iovec 数量 */

    /* 操作特定标志联合体（32位） */
    union {
        __u32   rw_flags;          /* preadv2/pwritev2 标志 */
        __u32   fsync_flags;       /* IORING_FSYNC_DATASYNC */
        __u16   poll_events;       /* poll 事件掩码（兼容旧版） */
        __u32   poll32_events;     /* poll 事件掩码（大端兼容） */
        __u32   sync_range_flags;  /* sync_file_range 标志 */
        __u32   msg_flags;         /* sendmsg/recvmsg 标志 */
        __u32   timeout_flags;     /* IORING_TIMEOUT_* 标志 */
        __u32   accept_flags;      /* accept4 标志 */
        __u32   cancel_flags;      /* IORING_ASYNC_CANCEL_* 标志 */
        __u32   open_flags;        /* openat/openat2 标志 */
        __u32   statx_flags;       /* statx 标志 */
        __u32   fadvise_advice;    /* fadvise advice 值 */
        __u32   splice_flags;      /* splice 标志 */
        __u32   rename_flags;      /* renameat2 标志 */
        __u32   unlink_flags;      /* unlinkat 标志 */
        __u32   hardlink_flags;    /* linkat 标志 */
        __u32   xattr_flags;       /* setxattr/getxattr 标志 */
        __u32   msg_ring_flags;    /* MSG_RING 操作标志 */
        __u32   uring_cmd_flags;   /* uring_cmd 标志 */
        __u32   waitid_flags;      /* waitid 标志 */
        __u32   futex_flags;       /* futex 标志 */
        __u32   install_fd_flags;  /* FIXED_FD_INSTALL 标志 */
        __u32   nop_flags;         /* NOP 操作标志 */
        __u32   pipe_flags;        /* PIPE 操作标志 */
    };

    __u64   user_data;    /* 完成时透传回应用的标识符（cookie） */

    union {
        __u16   buf_index;  /* 固定缓冲区索引 */
        __u16   buf_group;  /* 提供缓冲区组 ID */
    } __attribute__((packed));

    __u16   personality;  /* 使用的安全凭证 ID */

    union {
        __s32   splice_fd_in;     /* splice 输入 fd */
        __u32   file_index;       /* 固定文件表索引（openat 等直接安装） */
        __u32   zcrx_ifq_idx;     /* zerocopy 接收队列索引 */
        __u32   optlen;           /* setsockopt 选项长度 */
        struct {
            __u16 addr_len;       /* 地址长度（accept/connect） */
            __u16 __pad3[1];
        };
        struct {
            __u8  write_stream;   /* 写流标识 */
            __u8  __pad4[3];
        };
    };

    union {
        struct {
            __u64 addr3;          /* 第三地址（部分操作使用） */
            __u64 __pad2[1];
        };
        struct {
            __u64 attr_ptr;       /* 指向 io_uring_attr_pi 的指针 */
            __u64 attr_type_mask; /* 属性位掩码 */
        };
        __u64   optval;           /* setsockopt 选项值 */
        __u8    cmd[0];           /* SQE128 模式下的 80 字节命令数据 */
    };
};
```

### 4.2 flags 字段详解

`sqe->flags` 控制请求的调度和执行行为，定义于 `include/uapi/linux/io_uring.h:155`：

```
IOSQE_FIXED_FILE      (bit 0) 使用固定文件表（fd 字段为固定表索引）
                              避免每次操作的 fdget/fdput 开销
IOSQE_IO_DRAIN        (bit 1) 等待所有已提交请求完成后再执行此请求
                              实现严格顺序保证
IOSQE_IO_LINK         (bit 2) 本请求与下一个请求形成软链
                              前驱失败则后继直接取消
IOSQE_IO_HARDLINK     (bit 3) 本请求与下一个请求形成硬链
                              无论前驱成功或失败，后继都会执行
IOSQE_ASYNC           (bit 4) 强制异步执行（直接发送到 io-wq，不尝试同步）
IOSQE_BUFFER_SELECT   (bit 5) 从 buf_group 指定的提供缓冲区组中动态选择缓冲区
IOSQE_CQE_SKIP_SUCCESS(bit 6) 请求成功时不投递 CQE（减少 CQE 压力）
```

### 4.3 user_data 的重要性

`user_data` 是一个 64 位不透明标识符，内核完全不解释其内容，只是在完成时原样写入对应 CQE 的 `user_data` 字段。这是应用关联请求上下文和完成事件的唯一手段。liburing 通常将其设置为请求对象的指针。

### 4.4 SQE 布局：标准 64B 与扩展 128B

```
标准 SQE（64 字节）：
┌──────────────────────────────────────────────┐
│ opcode(1) │ flags(1) │ ioprio(2) │ fd(4)     │  字节 0-7
├──────────────────────────────────────────────┤
│ off / addr2 (8 字节联合)                     │  字节 8-15
├──────────────────────────────────────────────┤
│ addr / splice_off_in (8 字节联合)            │  字节 16-23
├──────────────────────────────────────────────┤
│ len(4) │ 操作特定flags(4字节联合)             │  字节 24-31
├──────────────────────────────────────────────┤
│ user_data (8 字节)                            │  字节 32-39
├──────────────────────────────────────────────┤
│ buf_index(2) │ personality(2) │ splice_fd(4) │  字节 40-47
├──────────────────────────────────────────────┤
│ addr3 / attr_ptr / optval (8 字节联合)       │  字节 48-55
├──────────────────────────────────────────────┤
│ __pad2 / attr_type_mask (8 字节)             │  字节 56-63
└──────────────────────────────────────────────┘

扩展 SQE（128 字节，IORING_SETUP_SQE128）：
前 64 字节同上，后 80 字节为 cmd[] 命令数据（uring_cmd 使用）
```

---

## 5. io_uring_cqe：完成队列条目解析

`io_uring_cqe` 是内核通知应用一个 I/O 操作完成的结构，定义于 `include/uapi/linux/io_uring.h:493`：

```c
/* include/uapi/linux/io_uring.h:493 */
struct io_uring_cqe {
    __u64   user_data;  /* 对应 SQE 的 user_data 原样返回 */
    __s32   res;        /* 操作结果码（成功为正数或0，失败为负 errno） */
    __u32   flags;      /* IORING_CQE_F_* 标志 */
    __u64   big_cqe[]; /* IORING_SETUP_CQE32 模式下额外的 16 字节 */
};
```

### 5.1 res 字段语义

`res` 的语义与对应系统调用的返回值完全一致：
- `read`/`write`：实际传输的字节数（成功），或 `-errno`（失败）
- `accept`：新连接的文件描述符（成功），或 `-errno`
- `connect`：`0`（成功），或 `-errno`
- 通用错误：`-ECANCELED`（请求被取消）、`-EAGAIN`（需要重试，不应出现在最终 CQE 中）

### 5.2 flags 字段详解

`include/uapi/linux/io_uring.h:531`：

```c
IORING_CQE_F_BUFFER    (bit 0)  高 16 位包含选中的缓冲区 ID
                                 用于 IOSQE_BUFFER_SELECT 模式
IORING_CQE_F_MORE      (bit 1)  父 SQE 将产生更多 CQE
                                 用于多播操作（multishot accept/recv/poll）
IORING_CQE_F_SOCK_NONEMPTY (bit 2) socket recv 后还有更多数据可读
IORING_CQE_F_NOTIF     (bit 3)  这是一个发送完成通知 CQE（zerocopy 相关）
IORING_CQE_F_BUF_MORE  (bit 4)  增量缓冲区环中的缓冲区将有更多完成
IORING_CQE_F_SKIP      (bit 5)  填充 CQE，应用应忽略（用于大 CQE 对齐）
IORING_CQE_F_32        (bit 15) 这是一个 32 字节大 CQE
```

`IORING_CQE_F_MORE` 对于多播（multishot）操作至关重要。当它被设置时，说明应用**不应**释放或复用该 SQE 槽位，因为同一个 SQE 会继续产生后续 CQE（例如 multishot accept 每接受一个连接就产生一个 CQE）。

### 5.3 缓冲区 ID 编码

当 `IORING_CQE_F_BUFFER` 被设置时，`cqe->flags` 的高 16 位（从 `IORING_CQE_BUFFER_SHIFT = 16` 位开始）存储了内核选择的缓冲区 ID：

```c
buf_id = cqe->flags >> IORING_CQE_BUFFER_SHIFT;
```

应用可以通过此 ID 知道内核将数据写入了哪个预注册缓冲区。

---

## 6. 生产者-消费者内存序

io_uring 的内存序设计是其正确性的基础。内核和用户空间在不同 CPU 上并发操作共享内存，必须有精确的内存屏障来保证可见性和顺序性。

### 6.1 总体原则

io_uring 使用 Linux 内核的标准工具：
- `smp_store_release(ptr, val)`：保证所有先前的写操作对后续读取 `*ptr` 的观察者可见
- `smp_load_acquire(ptr)`：保证所有后续的读写操作不会被重排到此加载之前
- `READ_ONCE(x)` / `WRITE_ONCE(x)`：防止编译器将共享变量的访问优化掉

这些机制对应 C11 标准中的 `memory_order_release` / `memory_order_acquire`，形成严格的 happens-before 关系。

### 6.2 SQ Ring 的内存序

```
用户（生产者）               内核（消费者）

// 1. 写 SQE 字段
sqe->opcode = ...
sqe->addr = ...
sqe->len = ...

// 2. 写 SQ 尾（release）    // 3. 读 SQ 尾（acquire）
smp_store_release(          entries = smp_load_acquire(
  &rings->sq.tail,            &rings->sq.tail
  new_tail)                 ) - cached_sq_head;

// 保证：步骤1的写操作
// 在步骤3的读操作之前对内核可见
```

实际内核代码（`io_uring/io_uring.h:454`）：
```c
static inline unsigned int io_sqring_entries(struct io_ring_ctx *ctx)
{
    struct io_rings *rings = ctx->rings;
    unsigned int entries;

    /* make sure SQ entry isn't read before tail */
    entries = smp_load_acquire(&rings->sq.tail) - ctx->cached_sq_head;
    return min(entries, ctx->sq_entries);
}
```

### 6.3 CQ Ring 的内存序

```
内核（生产者）               用户（消费者）

// 1. 写 CQE 字段
WRITE_ONCE(cqe->user_data,
  user_data)
WRITE_ONCE(cqe->res, res)

// 2. 写 CQ 尾（release）    // 3. 读 CQ 尾（acquire）
smp_store_release(          cq_tail = smp_load_acquire(
  &rings->cq.tail,            &rings->cq.tail)
  cached_cq_tail)
                             // 4. 读 CQE 字段
                             result = cqe->res
                             cookie = cqe->user_data

// 保证：步骤1的写操作
// 在步骤4的读操作之前对用户可见
```

实际内核代码（`io_uring/io_uring.h:399`）：
```c
static inline void io_commit_cqring(struct io_ring_ctx *ctx)
{
    /* order cqe stores with ring update */
    smp_store_release(&ctx->rings->cq.tail, ctx->cached_cq_tail);
}
```

SQ head 的更新（`io_uring/io_uring.c:1964`）：
```c
static void io_commit_sqring(struct io_ring_ctx *ctx)
{
    /* Ensure any loads from the SQEs are done at this point */
    smp_store_release(&rings->sq.head, ctx->cached_sq_head);
}
```

### 6.4 SQPOLL 模式的额外屏障

在 SQPOLL 模式下，用户在更新 SQ tail 后、检查 `IORING_SQ_NEED_WAKEUP` 之前，必须插入一个完整的内存屏障（`smp_mb()`）。内核文件头注释（`io_uring/io_uring.c:26`）明确说明了这一要求：

```
当使用 SQ poll thread (IORING_SETUP_SQPOLL) 时，应用
需要在更新 SQ tail 之后，检查 IORING_SQ_NEED_WAKEUP 之前
插入 smp_mb()。
```

原因：`IORING_SQ_NEED_WAKEUP` 的 store 和 SQ tail 的 load 在 SQPOLL 线程中的顺序必须与用户端的 SQ tail store 和 NEED_WAKEUP load 的顺序互相配合，否则存在丢失唤醒的竞争。

### 6.5 SQPOLL 睡眠时的屏障

在 `io_sq_thread()` 中，睡眠前设置 `IORING_SQ_NEED_WAKEUP` 后立即使用 `smp_mb__after_atomic()`（`io_uring/sqpoll.c:391`），确保对 SQ tail 的后续读取不会被重排到设置唤醒标志之前：

```c
atomic_or(IORING_SQ_NEED_WAKEUP, &ctx->rings->sq_flags);
/* 保证：NEED_WAKEUP 的写操作不被重排到后续 SQ tail 读之后 */
smp_mb__after_atomic();
```

---

## 7. io_kiocb：请求核心数据结构

`io_kiocb` 是 io_uring 内部表示每个在途 I/O 请求的核心对象，定义于 `include/linux/io_uring_types.h:685`。其名称来自 `kiocb`（内核 I/O 控制块），但 io_uring 对其进行了大幅扩展。

### 7.1 结构体字段完整解析

```c
/* include/linux/io_uring_types.h:685 */
struct io_kiocb {
    union {
        struct file        *file;    /* 目标文件指针（最常用路径） */
        struct io_cmd_data  cmd;     /* 嵌入式命令数据（56字节） */
    };

    u8              opcode;          /* 操作码（来自 SQE） */
    u8              iopoll_completed; /* IOPOLL 模式：操作是否完成 */
    u16             buf_index;       /* 选中的缓冲区索引 */

    unsigned        nr_tw;           /* task_work 调用次数（防无限循环） */

    io_req_flags_t  flags;           /* REQ_F_* 内部请求标志（64位） */

    struct io_cqe   cqe;             /* 待写入 CQE 的 user_data/res/flags */

    struct io_ring_ctx      *ctx;    /* 所属 io_uring 上下文 */
    struct io_uring_task    *tctx;   /* 所属任务的 io_uring 任务上下文 */

    union {
        struct io_buffer    *kbuf;   /* 已选择的提供缓冲区（传统方式） */
        struct io_rsrc_node *buf_node; /* 缓冲区资源节点 */
    };

    union {
        struct io_wq_work_node  comp_list;  /* 批量完成链表节点 */
        __poll_t                apoll_events; /* async poll 事件缓存 */
    };

    struct io_rsrc_node     *file_node;  /* 固定文件资源节点 */

    atomic_t        refs;            /* 引用计数（在有链接超时时使用） */
    bool            cancel_seq_set;  /* 是否设置了取消序列号 */

    union {
        struct io_task_work  io_task_work; /* task_work 节点和回调函数 */
        u64                  iopoll_start; /* IOPOLL 混合轮询的开始时间 */
    };

    union {
        struct hlist_node   hash_node;    /* poll 哈希链表节点 */
        struct list_head    iopoll_node;  /* IOPOLL 完成链表节点 */
        struct rcu_head     rcu_head;     /* RCU 释放 */
    };

    struct async_poll       *apoll;      /* 内部快速 poll 状态 */
    void                    *async_data; /* 异步执行所需的额外数据 */

    atomic_t        poll_refs;           /* poll 引用计数 */
    struct io_kiocb *link;               /* 链式请求的下一个请求 */
    const struct cred *creds;            /* 执行凭证（REQ_F_CREDS 设置时有效） */

    struct io_wq_work   work;            /* io-wq 工作项（包含 flags 和 cancel_seq） */

    struct io_big_cqe {
        u64 extra1;
        u64 extra2;
    } big_cqe;                           /* 32字节 CQE 的额外数据 */
};
```

### 7.2 io_kiocb 的内存布局优化

`io_kiocb` 的设计有几处精妙的优化：

**嵌入式命令数据**：`io_cmd_data` 结构体的第一个字段就是 `file *`，这意味着无论通过 `req->file` 还是 `req->cmd.file` 访问文件指针，都指向同一个内存位置，避免了额外间接寻址。

**comp_list 复用**：`comp_list`（`io_wq_work_node`）在完成时用作批量完成链表节点，而 `apoll_events` 在 poll 阶段复用同一 8 字节，避免了字段浪费。

**work 字段内嵌**：`io_wq_work` 直接内嵌在 `io_kiocb` 中，io-wq 通过 `container_of(work, struct io_kiocb, work)` 还原请求指针，避免额外的 `work` 对象分配。

**REQ_F_* 标志的双重来源**：`io_req_flags_t` 的低 8 位与 `io_uring_sqe->flags` 的 `IOSQE_*` 位一一对应，可以直接从 SQE flags 赋值而无需转换。

### 7.3 io_task_work 机制

`io_task_work` 是 io_uring 实现"线程安全异步完成"的关键：

```c
/* include/linux/io_uring_types.h:646 */
struct io_task_work {
    struct llist_node       node;   /* 无锁链表节点 */
    io_req_tw_func_t        func;   /* 完成回调函数 */
};
```

当 io-wq 工作线程（或其他内核上下文）完成一个请求时，它不能直接写入 CQ Ring，因为 CQ Ring 可能需要 `uring_lock`（DEFER_TASKRUN 模式）。正确做法是：

1. 设置 `req->io_task_work.func = io_req_task_complete`
2. 调用 `io_req_task_work_add(req)` 将请求加入提交者任务的 `task_list`（无锁链表）
3. 提交者任务在下次返回用户空间前（或下次调用 `io_uring_enter` 时）会处理这个 task_work

这个机制保证了 CQE 的写入始终在正确的上下文中进行。

---

## 8. 请求状态机与引用计数

### 8.1 请求生命周期状态机

```
                    ┌─────────────┐
                    │  已分配    │  kmem_cache_alloc(req_cachep)
                    │ (ALLOCATED) │
                    └──────┬──────┘
                           │ io_submit_sqe() → io_init_req()
                           ▼
                    ┌─────────────┐
                    │  准备阶段  │  def->prep(req, sqe)
                    │   (PREP)   │  读取 SQE 字段，填充 req 字段
                    └──────┬──────┘
                           │ io_issue_sqe()
                    ┌──────┴──────────────┐
                    │                     │
                    ▼                     ▼
             ┌─────────────┐      ┌─────────────┐
             │ 直接完成    │      │  异步挂起  │
             │  (INLINE)   │      │  (ASYNC)   │
             │ ret==0      │      │ ret==-EAGAIN│
             └──────┬──────┘      └──────┬──────┘
                    │                    │
                    │              ┌─────┴──────────────┐
                    │              │                     │
                    │         io-wq 执行           poll 等待
                    │      (io_wq_submit_work)    (io_arm_poll_handler)
                    │              │                     │
                    │              └──────┬──────────────┘
                    │                    │
                    └────────────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────┐
                    │      完成写 CQE         │
                    │  (io_req_complete_post  │
                    │   或 io_req_complete_   │
                    │   defer)                │
                    └──────────────┬──────────┘
                                   │ io_free_req()
                                   ▼
                    ┌─────────────────────────┐
                    │     请求回收到缓存      │
                    │ (wq_stack_add_head to   │
                    │  ctx->submit_state.     │
                    │  free_list)             │
                    └─────────────────────────┘
```

### 8.2 REQ_F_* 内部标志详解

io_kiocb 的 `flags` 字段（`io_req_flags_t`，64位）编码了请求的完整运行时状态：

```
低 8 位（与 IOSQE_* 对应）：
  REQ_F_FIXED_FILE    使用固定文件表，fd 已被解析为 file*
  REQ_F_IO_DRAIN      在所有先前请求完成后才执行
  REQ_F_LINK          有软链后继请求
  REQ_F_HARDLINK      有硬链后继请求
  REQ_F_FORCE_ASYNC   强制走异步路径（IOSQE_ASYNC）
  REQ_F_BUFFER_SELECT 从提供缓冲区组选择缓冲区
  REQ_F_CQE_SKIP      成功时不发出 CQE

高位内部标志：
  REQ_F_FAIL          请求失败，需要级联取消链中的后续请求
  REQ_F_INFLIGHT      请求在处理中，取消操作需要等待它
  REQ_F_CUR_POS       使用文件当前位置（off=-1）
  REQ_F_NOWAIT        不能阻塞等待（必须立即返回 -EAGAIN）
  REQ_F_LINK_TIMEOUT  有关联的链接超时请求
  REQ_F_NEED_CLEANUP  完成时需要调用 opcode 的 cleanup 回调
  REQ_F_POLLED        已通过 poll 机制处理过
  REQ_F_BUFFER_SELECTED 已从提供缓冲区组中选出一个缓冲区
  REQ_F_BUFFER_RING   使用环形提供缓冲区（需要 commit）
  REQ_F_REISSUE       需要重新发出（通常因为资源暂时不可用）
  REQ_F_CREDS         有自定义凭证（need put_cred on done）
  REQ_F_REFCOUNT      引用计数是否启用
  REQ_F_ARM_LTIMEOUT  需要在适当时机武装链接超时
  REQ_F_ASYNC_DATA    async_data 指针有效（已分配）
  REQ_F_MULTISHOT     多播模式（产生多个 CQE）
  REQ_F_ISREG         文件是常规文件（影响哈希序列化策略）
  REQ_F_SUPPORT_NOWAIT 文件/操作支持非阻塞模式
  REQ_F_SQE_COPIED    SQE 数据已被复制到内核（用于异步路径）
```

### 8.3 引用计数策略

`io_kiocb` 的引用计数并非总是开启。正常（快速）路径下，请求使用 `req_ref_get/put` 操作内嵌计数。只有在以下情况下才启用真正的引用计数（设置 `REQ_F_REFCOUNT`）：

1. 请求有链接超时（`__io_req_set_refcount(req, 2)`）
2. io-wq 执行时（`io_wq_submit_work` 会额外持有一个引用）

在 `io_wq_submit_work` 中（`io_uring/io_uring.c:1469`）：
```c
/* one will be dropped by io_wq_free_work() after returning to io-wq */
if (!(req->flags & REQ_F_REFCOUNT))
    __io_req_set_refcount(req, 2);
else
    req_ref_get(req);
```

io-wq 自身持有一个引用，确保在工作函数执行期间请求不会被释放；另一个引用由 `io_wq_free_work()` 在操作结束后释放。

---

## 9. 提交路径：从系统调用到操作执行

### 9.1 io_uring_enter 系统调用

`io_uring_enter` 是 io_uring 的核心系统调用，定义于 `io_uring/io_uring.c:2539`：

```c
SYSCALL_DEFINE6(io_uring_enter, unsigned int, fd, u32, to_submit,
                u32, min_complete, u32, flags, const void __user *, argp,
                size_t, argsz)
```

参数语义：
- `fd`：io_uring 文件描述符（或注册环索引，配合 `IORING_ENTER_REGISTERED_RING`）
- `to_submit`：要处理的 SQE 数量
- `min_complete`：等待至少多少个 CQE 完成（`IORING_ENTER_GETEVENTS` 时有效）
- `flags`：`IORING_ENTER_*` 标志

关键代码路径（`io_uring/io_uring.c:2578`）：
```c
/* 检查 R_DISABLED 状态（使用 smp_load_acquire 保证内存序） */
if (unlikely(smp_load_acquire(&ctx->flags) & IORING_SETUP_R_DISABLED))
    goto out;

/* SQPOLL 模式：只需唤醒内核线程，不直接提交 */
if (ctx->flags & IORING_SETUP_SQPOLL) {
    if (flags & IORING_ENTER_SQ_WAKEUP)
        wake_up(&ctx->sq_data->wait);
    ret = to_submit;
} else if (to_submit) {
    mutex_lock(&ctx->uring_lock);
    ret = io_submit_sqes(ctx, to_submit);
    mutex_unlock(&ctx->uring_lock);
}
```

`IORING_ENTER_REGISTERED_RING` 标志允许应用使用已注册的环 fd 索引（`IORING_REGISTER_RING_FDS`），直接在 `current->io_uring->registered_rings[]` 中查找，避免 `fget/fput` 的引用计数开销。

### 9.2 io_submit_sqes 函数

`io_submit_sqes` 批量处理 SQE，定义于 `io_uring/io_uring.c:2008`：

```c
int io_submit_sqes(struct io_ring_ctx *ctx, unsigned int nr)
    __must_hold(&ctx->uring_lock)
{
    /* ... */
    entries = io_sqring_entries(ctx);  /* 读取可用 SQE 数（smp_load_acquire） */
    entries = min(nr, entries);

    io_get_task_refs(left);            /* 预取任务引用计数 */
    io_submit_state_start(&ctx->submit_state, left);

    do {
        const struct io_uring_sqe *sqe;
        struct io_kiocb *req;

        if (unlikely(!io_alloc_req(ctx, &req)))
            break;
        if (unlikely(!io_get_sqe(ctx, &sqe))) {
            io_req_add_to_cache(req, ctx);
            break;
        }
        if (unlikely(io_submit_sqe(ctx, req, sqe, &left)) &&
            !(ctx->flags & IORING_SETUP_SUBMIT_ALL)) {
            left--;
            break;
        }
    } while (--left);

    io_submit_state_end(ctx);
    io_commit_sqring(ctx);  /* 更新 SQ head（smp_store_release） */
    return ret;
}
```

批处理优化：`io_submit_state_start` 初始化了一个 `blk_plug`，用于将多个块 I/O 请求合并后一次性提交，减少块层的请求处理开销。

### 9.3 io_submit_sqe 与 io_issue_sqe

`io_submit_sqe` 负责从 SQE 初始化请求并决定执行路径；`io_issue_sqe` 负责实际发起操作。

`io_issue_sqe` 定义于 `io_uring/io_uring.c:1399`：

```c
static int io_issue_sqe(struct io_kiocb *req, unsigned int issue_flags)
{
    const struct io_issue_def *def = &io_issue_defs[req->opcode];
    int ret;

    if (unlikely(!io_assign_file(req, def, issue_flags)))
        return -EBADF;

    ret = __io_issue_sqe(req, issue_flags, def);

    if (ret == IOU_COMPLETE) {
        /* 直接内联完成 */
        if (issue_flags & IO_URING_F_COMPLETE_DEFER)
            io_req_complete_defer(req);   /* 延迟到 flush 阶段 */
        else
            io_req_complete_post(req, issue_flags);
        return 0;
    }

    if (ret == IOU_ISSUE_SKIP_COMPLETE) {
        /* 操作已提交但未完成（如 IOPOLL 模式） */
        if ((req->ctx->flags & IORING_SETUP_IOPOLL) && def->iopoll_queue)
            io_iopoll_req_issued(req, issue_flags);
    }
    return ret;
}
```

`__io_issue_sqe`（`io_uring/io_uring.c:1366`）是最终调用操作定义函数的位置：
```c
ret = def->issue(req, issue_flags);
```

其中 `def` 是 `io_issue_defs[req->opcode]`，每种 opcode 对应一个函数指针集合（定义于 `io_uring/opdef.c`）。

### 9.4 直接执行 vs 异步队列

```
io_issue_sqe() 返回值决定执行路径：

IOU_COMPLETE (0)         → 内联同步完成，直接写 CQE
IOU_ISSUE_SKIP_COMPLETE  → 操作已提交（到块层或网络），等待回调
(-EIOCBQUEUED)
IOU_RETRY (-EAGAIN)      → 需要重试（资源暂时不可用）
                           → 挂起等待 poll 事件，或转发到 io-wq
IOU_REQUEUE (-3072)      → 重新排队处理 task_work
```

当操作返回 `-EAGAIN` 时，io_uring 会根据操作的 poll 支持情况决定：
- 如果文件可被 poll（`io_file_can_poll`），则通过 `io_arm_poll_handler` 等待可读/可写事件，事件触发后在 task_work 中重试
- 否则将请求发送到 io-wq：`io_queue_iowq(req)` → `io_wq_enqueue(tctx->io_wq, &req->work)`

### 9.5 issue_flags 的语义

```
IO_URING_F_NONBLOCK        非阻塞模式，不能阻塞等待（返回 -EAGAIN）
IO_URING_F_COMPLETE_DEFER  完成时延迟到批量 flush（不立即写 CQE）
IO_URING_F_MULTISHOT       多播模式执行
IO_URING_F_IOWQ            从 io-wq 执行（可以阻塞）
IO_URING_F_INLINE          从系统调用内联执行
IO_URING_F_UNLOCKED        执行时不持有 uring_lock
```

### 9.6 提交路径完整调用栈

```
io_uring_enter()
  └─> io_submit_sqes()
        └─> 循环处理每个 SQE:
              io_alloc_req()          从 kmem_cache 或本地 free_list 分配
              io_get_sqe()            读取 SQE（READ_ONCE 所有字段）
              io_submit_sqe()
                └─> io_init_req()    初始化 req 基本字段
                └─> def->prep()     操作特定准备（验证参数，保存到 req）
                └─> io_queue_sqe()
                      └─> io_issue_sqe()    尝试内联执行
                            └─> def->issue()  操作实现（如 io_read）
                                  ├─ 成功: io_req_complete_post/defer
                                  └─ -EAGAIN:
                                        ├─ 可 poll: io_arm_poll_handler
                                        └─ 不可 poll: io_queue_iowq
        └─> io_submit_state_end()    flush 延迟完成的请求
        └─> io_commit_sqring()       更新 SQ head
```

---

## 10. 完成路径：从操作完成到 CQE 写入

### 10.1 完成的两条主路径

**路径一：内联完成（io_req_complete_defer）**

当请求在提交者任务上下文（持有 `uring_lock`）中同步完成时，使用延迟完成：

```c
/* io_uring/io_uring.h:463 */
static inline void io_req_complete_defer(struct io_kiocb *req)
    __must_hold(&req->ctx->uring_lock)
{
    struct io_submit_state *state = &req->ctx->submit_state;
    wq_list_add_tail(&req->comp_list, &state->compl_reqs);
}
```

请求被加入 `submit_state.compl_reqs` 链表，在 `io_submit_state_end()` 时由 `__io_submit_flush_completions()` 统一批量写入 CQE，然后调用 `io_commit_cqring()` 一次性更新 CQ tail。这是最高效的完成路径，一次 `smp_store_release` 可以提交多个 CQE。

**路径二：io-wq 完成（io_req_complete_post）**

从 io-wq 线程（`IO_URING_F_IOWQ` 标志）完成时，定义于 `io_uring/io_uring.c:900`：

```c
static void io_req_complete_post(struct io_kiocb *req, unsigned issue_flags)
{
    struct io_ring_ctx *ctx = req->ctx;

    /* lockless_cq 模式或需要重发：转发给 task_work */
    if (ctx->lockless_cq || (req->flags & REQ_F_REISSUE)) {
        req->io_task_work.func = io_req_task_complete;
        io_req_task_work_add(req);
        return;
    }

    /* 加锁写入 CQE */
    io_cq_lock(ctx);
    if (!(req->flags & REQ_F_CQE_SKIP))
        completed = io_fill_cqe_req(ctx, req);
    io_cq_unlock_post(ctx);
    /* io_cq_unlock_post 内部调用 io_commit_cqring + 唤醒等待者 */
}
```

### 10.2 task_work 机制详解

task_work 是解决跨上下文完成问题的关键机制。当 io-wq 线程、网络栈软中断、块层中断处理等完成 I/O 时，它们不能直接写 CQ Ring（可能缺少锁或在错误的上下文），因此通过 task_work 延迟到提交者任务执行：

```
io-wq 完成请求
    │
    ▼
io_req_task_work_add(req)
    │
    ▼
llist_add(&req->io_task_work.node, &tctx->task_list)
    │
    ▼
task_work_add(tctx->task, &tctx->task_work, TWA_RESUME)
    │ （通知目标任务有待处理工作）
    ▼
提交者任务下次：
  - 返回用户空间前
  - 或调用 io_uring_enter 时
      │
      ▼
io_uring_task_work_run()
    │
    ▼
遍历 tctx->task_list，执行每个请求的 io_task_work.func
    │
    ▼
io_req_task_complete(req, tw)
    │
    ▼
写入 CQE + 唤醒等待者
```

### 10.3 overflow CQ 处理

当 CQ Ring 满时（应用消费不及），内核不能丢弃 CQE，而是将其存入 overflow 链表：

```c
/* io_uring/io_uring.c:628 */
static __cold bool io_cqring_add_overflow(struct io_ring_ctx *ctx,
                                          struct io_overflow_cqe *ocqe)
{
    if (list_empty(&ctx->cq_overflow_list)) {
        set_bit(IO_CHECK_CQ_OVERFLOW_BIT, &ctx->check_cq);
        atomic_or(IORING_SQ_CQ_OVERFLOW, &ctx->rings->sq_flags);
        /* 设置 IORING_SQ_CQ_OVERFLOW 通知应用 CQ 已溢出 */
    }
    list_add_tail(&ocqe->list, &ctx->cq_overflow_list);
    return true;
}
```

`IORING_SQ_CQ_OVERFLOW` 标志被设置在 `sq_flags` 中（虽然名义上是 SQ 标志），用户读取到此标志后知道有溢出 CQE 待处理。

溢出 CQE 的刷新发生在 `__io_cqring_overflow_flush()` 中（`io_uring/io_uring.c:522`），当 CQ Ring 有空闲空间时，将 overflow 链表中的 CQE 逐一写入环。

### 10.4 io_commit_cqring 与 io_cqring_wake

```
完成提交流程：

io_commit_cqring(ctx)
  smp_store_release(&ctx->rings->cq.tail, ctx->cached_cq_tail)
  │ 将所有待提交的 CQE 一次性对用户可见
  │
  ▼
io_cqring_wake(ctx)
  __wake_up(&ctx->cq_wait, TASK_NORMAL, 0,
            poll_to_key(EPOLL_URING_WAKE | EPOLLIN))
  │ 唤醒所有在 io_uring_enter(GETEVENTS) 中阻塞等待的任务
  │
  ▼
应用从 io_uring_enter 返回，读取 CQE
```

---

## 11. SQPOLL 模式：内核线程驱动提交

### 11.1 SQPOLL 概述

设置 `IORING_SETUP_SQPOLL` 标志后，内核创建一个专用线程 `io_sq_thread()`，持续轮询 SQ Ring。用户态无需调用 `io_uring_enter()` 即可完成 I/O 提交，理论上可以实现零系统调用的 I/O 路径。

### 11.2 io_sq_data 结构体

```c
/* io_uring/sqpoll.h（由 io_uring_types.h 间接包含） */
struct io_sq_data {
    refcount_t      refs;            /* 引用计数，多个环可共享一个 SQPOLL 线程 */
    atomic_t        park_pending;    /* 待挂起计数 */
    struct mutex    lock;            /* 保护线程状态修改 */
    struct list_head ctx_list;       /* 共享此 sqd 的环上下文链表 */
    struct task_struct *thread;      /* SQPOLL 内核线程（RCU 保护） */
    struct wait_queue_head wait;     /* 线程睡眠/唤醒等待队列 */
    unsigned        sq_thread_idle;  /* 空闲超时（毫秒），超时后线程休眠 */
    int             sq_cpu;          /* 绑定的 CPU（-1 表示不绑定） */
    pid_t           task_pid;        /* 线程 PID */
    pid_t           task_tgid;       /* 线程所属进程 TGID */
    u64             work_time;       /* 累计工作时间（微秒） */
    unsigned long   state;           /* IO_SQ_THREAD_SHOULD_STOP/PARK */
    struct completion exited;        /* 线程退出通知 */
};
```

多个 io_uring 实例可以通过 `IORING_SETUP_ATTACH_WQ` 共享同一个 SQPOLL 线程，减少内核线程数量。

### 11.3 io_sq_thread 主循环解析

`io_sq_thread` 定义于 `io_uring/sqpoll.c:293`，是 SQPOLL 内核线程的主函数：

```c
static int io_sq_thread(void *data)
{
    /* CPU 亲和性设置 */
    if (sqd->sq_cpu != -1)
        set_cpus_allowed_ptr(current, cpumask_of(sqd->sq_cpu));  /* 绑定 CPU */
    else
        set_cpus_allowed_ptr(current, cpu_online_mask);           /* 浮动 */

    mutex_lock(&sqd->lock);
    while (1) {
        bool sqt_spin = false;

        /* 处理挂起/停止信号 */
        if (io_sqd_events_pending(sqd) || signal_pending(current)) {
            if (io_sqd_handle_event(sqd))
                break;  /* 收到 STOP 信号，退出 */
            timeout = jiffies + sqd->sq_thread_idle;
        }

        /* 遍历所有共享此 sqd 的 ring，处理 SQE */
        cap_entries = !list_is_singular(&sqd->ctx_list);
        list_for_each_entry(ctx, &sqd->ctx_list, sqd_list) {
            int ret = __io_sq_thread(ctx, sqd, cap_entries, &ist);
            if (!sqt_spin && (ret > 0 || !list_empty(&ctx->iopoll_list)))
                sqt_spin = true;
        }

        /* 处理 task_work（完成通知等） */
        if (io_sq_tw(&retry_list, IORING_TW_CAP_ENTRIES_VALUE))
            sqt_spin = true;

        /* NAPI busy poll（网络相关） */
        list_for_each_entry(ctx, &sqd->ctx_list, sqd_list) {
            if (io_napi(ctx))
                io_napi_sqpoll_busy_poll(ctx);
        }

        if (sqt_spin || !time_after(jiffies, timeout)) {
            if (sqt_spin)
                timeout = jiffies + sqd->sq_thread_idle;
            cond_resched();  /* 让出 CPU 但不睡眠 */
            continue;
        }

        /* 超时，准备睡眠 */
        prepare_to_wait(&sqd->wait, &wait, TASK_INTERRUPTIBLE);
        if (!io_sqd_events_pending(sqd) && !io_sq_tw_pending(retry_list)) {
            /* 设置 NEED_WAKEUP 标志，通知用户唤醒线程 */
            atomic_or(IORING_SQ_NEED_WAKEUP, &ctx->rings->sq_flags);
            smp_mb__after_atomic();  /* 屏障：确保 NEED_WAKEUP 对用户可见 */

            /* 最终检查 SQ 是否有新条目 */
            if (io_sqring_entries(ctx))
                continue;  /* 有新 SQE，取消睡眠 */
        }
        schedule();  /* 真正进入睡眠 */
        /* ... 唤醒后清除 NEED_WAKEUP 标志 ... */
    }
}
```

### 11.4 __io_sq_thread 的实现

`__io_sq_thread`（`io_uring/sqpoll.c:204`）是每个 ring 的轮询处理函数：

```c
static int __io_sq_thread(struct io_ring_ctx *ctx, struct io_sq_data *sqd,
                          bool cap_entries, struct io_sq_time *ist)
{
    unsigned int to_submit;
    int ret = 0;

    to_submit = io_sqring_entries(ctx);
    /* 多 ring 共享时，限制每轮处理数量（公平调度） */
    if (cap_entries && to_submit > IORING_SQPOLL_CAP_ENTRIES_VALUE)
        to_submit = IORING_SQPOLL_CAP_ENTRIES_VALUE;  /* 限制为 8 个 */

    if (to_submit || !list_empty(&ctx->iopoll_list)) {
        /* 如需切换凭证（sq_creds） */
        if (ctx->sq_creds != current_cred())
            creds = override_creds(ctx->sq_creds);

        mutex_lock(&ctx->uring_lock);
        if (!list_empty(&ctx->iopoll_list))
            io_do_iopoll(ctx, true);  /* IOPOLL 完成收割 */

        if (to_submit && !(ctx->flags & IORING_SETUP_R_DISABLED))
            ret = io_submit_sqes(ctx, to_submit);  /* 提交 SQE */
        mutex_unlock(&ctx->uring_lock);
    }
    return ret;
}
```

### 11.5 SQPOLL 睡眠与唤醒时序图

```
用户线程                          SQPOLL 内核线程
   │                                    │
   │ 写入 SQE                           │ 轮询 SQ Ring
   │ sq.tail++                          │
   │ smp_store_release                  │
   │                                    │ 空闲超时
   │                                    │ 设置 IORING_SQ_NEED_WAKEUP
   │                                    │ smp_mb__after_atomic()
   │                                    │ 检查 SQ 是否有新 SQE
   │                                    │ 没有 → schedule()（睡眠）
   │                                    │
   │ 检查 IORING_SQ_NEED_WAKEUP        │
   │ smp_mb()                           │
   │ 读取到 NEED_WAKEUP=1               │
   │ io_uring_enter(IORING_ENTER_SQ_WAKEUP)
   │─────────────────────────────────>  │
   │                      wake_up(&sqd->wait)
   │                                    │ 唤醒
   │                                    │ 清除 IORING_SQ_NEED_WAKEUP
   │                                    │ 处理新 SQE
   │                                    │
```

### 11.6 CPU 亲和性与延迟

SQPOLL 内核线程支持两种 CPU 配置：

**绑定模式**（`IORING_SETUP_SQ_AFF`）：
```c
if (sqd->sq_cpu != -1)
    set_cpus_allowed_ptr(current, cpumask_of(sqd->sq_cpu));
```
将线程绑定到特定 CPU，适合对延迟敏感的场景。线程与对应 CPU 上的用户线程共享 L1/L2 缓存，减少 SQE/CQE 的缓存未命中。

**浮动模式**：
```c
set_cpus_allowed_ptr(current, cpu_online_mask);
sqd->sq_cpu = raw_smp_processor_id();
```
线程可在任意 CPU 上运行，调度器决定放置，适合轻负载场景。

---

## 12. IOPOLL 模式：轮询完成队列

### 12.1 IOPOLL 概述

`IORING_SETUP_IOPOLL` 模式针对支持轮询的块设备（如 NVMe 高速 SSD），不使用中断通知而是主动轮询设备完成队列。这消除了中断处理的延迟和抖动，代价是 CPU 开销增加。

适用场景：
- 极低延迟 NVMe（10-50µs 级别）
- 延迟敏感应用（如数据库存储引擎）
- 高 IOPS 负载（中断合并导致的批量延迟不可接受）

限制：
- 只支持 `O_DIRECT` 文件（IOPOLL 需要绕过页缓存直达块层）
- 操作必须是 read/write 类型（不支持网络 I/O）
- `IORING_SETUP_IOPOLL` 和 `IORING_SETUP_SQPOLL` 可以组合使用

### 12.2 io_do_iopoll 实现分析

`io_do_iopoll` 定义于 `io_uring/rw.c:1325`，是 IOPOLL 的核心：

```c
int io_do_iopoll(struct io_ring_ctx *ctx, bool force_nonspin)
{
    unsigned int poll_flags = 0;
    DEFINE_IO_COMP_BATCH(iob);
    struct io_kiocb *req, *tmp;
    int nr_events = 0;

    /* 多设备队列：强制非自旋轮询，避免饥饿 */
    if (ctx->poll_multi_queue || force_nonspin)
        poll_flags |= BLK_POLL_ONESHOT;

    /* 遍历 iopoll_list 中的未完成请求 */
    list_for_each_entry(req, &ctx->iopoll_list, iopoll_node) {
        int ret;

        /* iopoll_completed 由驱动在 DMA 完成时设置（smp_store_release） */
        if (READ_ONCE(req->iopoll_completed))
            break;  /* 遇到已完成的，break 后统一处理 */

        if (ctx->flags & IORING_SETUP_HYBRID_IOPOLL)
            ret = io_uring_hybrid_poll(req, &iob, poll_flags);
        else
            ret = io_uring_classic_poll(req, &iob, poll_flags);  /* 轮询块设备 */
    }

    /* 触发批量完成回调 */
    if (!rq_list_empty(&iob.req_list))
        iob.complete(&iob);

    /* 收集已完成的请求，写入 CQE */
    list_for_each_entry_safe(req, tmp, &ctx->iopoll_list, iopoll_node) {
        /* smp_load_acquire 配对驱动的 smp_store_release */
        if (!smp_load_acquire(&req->iopoll_completed))
            continue;
        list_del(&req->iopoll_node);
        wq_list_add_tail(&req->comp_list, &ctx->submit_state.compl_reqs);
        nr_events++;
    }

    if (nr_events)
        __io_submit_flush_completions(ctx);  /* 批量写 CQE */
    return nr_events;
}
```

### 12.3 IOPOLL 完成的内存序

IOPOLL 中的关键内存序出现在驱动完成回调和 io_uring 轮询之间：

驱动完成时（`io_uring/rw.c:615`）：
```c
smp_store_release(&req->iopoll_completed, 1);
```

io_uring 轮询时（`io_uring/rw.c:1377`）：
```c
if (!smp_load_acquire(&req->iopoll_completed))
    continue;
```

这对 release/acquire 保证：驱动写入 `->result`（DMA 实际传输字节数）的操作，在 io_uring 读取 `iopoll_completed` 看到 1 之前，对 io_uring 侧完全可见。

### 12.4 混合轮询（Hybrid IOPOLL）

`IORING_SETUP_HYBRID_IOPOLL` 引入了自适应轮询：

```
请求提交
    │
    ▼
先设置一个短暂的自旋截止时间（hybrid_poll_time）
    │
    ▼
自旋轮询：READ_ONCE(req->iopoll_completed)
    │
    ├─ 在截止时间内完成 → 直接返回（低延迟路径）
    │
    └─ 超过截止时间 → 转为阻塞等待
          （通过 BLK_POLL_ONESHOT 降低轮询压力）
```

混合轮询在低负载时保持低延迟，在高负载时自动降低 CPU 消耗，兼顾延迟和 CPU 效率。

---

## 13. io-wq 工作队列

### 13.1 io-wq 设计目标

io-wq 是 io_uring 的专用异步工作队列，替代了通用的 `workqueue`。其设计目标：

1. **与提交者共享 mm_struct**：工作线程继承提交者的内存上下文，可以直接访问用户空间缓冲区（避免 `copy_from_user`）
2. **有界/无界分离**：正则文件操作使用有界队列（限制并发度防止饥饿），其他操作使用无界队列
3. **哈希序列化**：对同一文件的多个缓冲写操作按 inode 哈希序列化，防止并发写入损坏文件系统

### 13.2 io_wq 结构体解析

定义于 `io_uring/io-wq.c:116`：

```c
struct io_wq {
    unsigned long   state;           /* IO_WQ_BIT_EXIT / IO_WQ_BIT_EXIT_ON_IDLE */
    struct io_wq_hash *hash;         /* 哈希序列化状态 */
    atomic_t        worker_refs;     /* 活跃工作线程计数 */
    struct completion worker_done;   /* 所有工作线程退出通知 */
    struct hlist_node cpuhp_node;    /* CPU 热插拔通知节点 */
    struct task_struct *task;        /* 所属任务（提交者） */
    struct io_wq_acct acct[IO_WQ_ACCT_NR]; /* 有界/无界账户 */
    struct wait_queue_entry wait;    /* 工作到来时的等待入口 */
    struct io_wq_work *hash_tail[IO_WQ_NR_HASH_BUCKETS]; /* 哈希串行化尾部 */
    cpumask_var_t   cpu_mask;        /* 工作线程允许运行的 CPU 集合 */
};
```

### 13.3 io_wq_acct：有界/无界账户

```c
/* io_uring/io-wq.c:80 */
struct io_wq_acct {
    raw_spinlock_t  workers_lock;   /* 保护工作线程链表 */
    unsigned        nr_workers;     /* 当前工作线程数 */
    unsigned        max_workers;    /* 最大工作线程数 */
    atomic_t        nr_running;     /* 正在运行的线程数 */
    struct hlist_nulls_head free_list;  /* 空闲线程链表（nulls 链表） */
    struct list_head all_list;      /* 所有线程链表 */
    raw_spinlock_t  lock;           /* 保护 work_list */
    struct io_wq_work_list work_list; /* 待处理工作队列 */
    unsigned long   flags;          /* IO_ACCT_STALLED_BIT 等标志 */
};
```

`IO_WQ_ACCT_BOUND`（有界）：用于常规文件 I/O，`max_workers` 限制为 `RLIMIT_NPROC`（用户进程数限制），防止 I/O 密集任务创建过多线程耗尽系统资源。

`IO_WQ_ACCT_UNBOUND`（无界）：用于网络、管道、特殊文件等操作，可以有更多工作线程，因为这类操作通常等待 I/O 而非 CPU 密集。

### 13.4 io_worker 结构体

```c
/* io_uring/io-wq.c:48 */
struct io_worker {
    refcount_t  ref;
    unsigned long flags;              /* IO_WORKER_F_UP/F_RUNNING/F_FREE */
    struct hlist_nulls_node nulls_node;  /* 在 free_list 中的节点 */
    struct list_head all_list;        /* 在 all_list 中的节点 */
    struct task_struct *task;
    struct io_wq *wq;
    struct io_wq_acct *acct;
    struct io_wq_work *cur_work;      /* 正在处理的工作项 */
    raw_spinlock_t lock;              /* 保护 cur_work */
    struct completion ref_done;       /* 引用计数归零通知 */
    unsigned long create_state;       /* 工作线程创建状态 */
    struct callback_head create_work; /* 工作线程创建 task_work */
    int init_retries;                 /* 初始化失败重试次数 */
    union {
        struct rcu_head rcu;
        struct delayed_work work;     /* 延迟创建的 work_struct */
    };
};
```

### 13.5 工作线程生命周期

```
需要工作线程时：
io_wq_create_worker()
    │
    ├─ 检查 nr_workers < max_workers
    │   └─ 超过上限：不创建，等待现有线程
    │
    └─ create_io_worker()
           │
           ├─ kthread_create() 创建内核线程
           │   线程名：io_wq-<uid>
           │
           └─ io_wq_worker() [线程主函数]
                  │
                  ├─ 进入事件循环
                  │   ├─ io_acct_run_queue() 从 work_list 取工作
                  │   ├─ io_wq_submit_work() 执行工作
                  │   └─ 无工作时：加入 free_list，等待唤醒
                  │
                  └─ 空闲 WORKER_IDLE_TIMEOUT（5秒）后退出
                     io_worker_exit()
                         kfree_rcu(worker, rcu)
                         do_exit(0)
```

工作线程通过 `task_work` 机制创建（`create_worker_cb`），而非直接 `kthread_create()`，这样创建请求可以和提交者的任务上下文关联，继承正确的 `mm_struct` 和凭证。

### 13.6 哈希序列化

对于常规文件的缓冲写（需要持有 `i_rwsem` 独占锁），并发执行会导致严重的锁竞争。io-wq 通过哈希序列化解决这个问题：

```c
/* io_uring/io_uring.c:381 */
static void io_prep_async_work(struct io_kiocb *req)
{
    if (req->file && (req->flags & REQ_F_ISREG)) {
        bool should_hash = def->hash_reg_file;

        if (should_hash && (req->file->f_flags & O_DIRECT) &&
            (req->file->f_op->fop_flags & FOP_DIO_PARALLEL_WRITE))
            should_hash = false;  /* 支持并发 DIO 写，不需要序列化 */

        if (should_hash || (ctx->flags & IORING_SETUP_IOPOLL))
            io_wq_hash_work(&req->work, file_inode(req->file));
            /* 按 inode 地址哈希，相同文件的写操作串行执行 */
    } else if (def->unbound_nonreg_file) {
        atomic_or(IO_WQ_WORK_UNBOUND, &req->work.flags);
        /* 非常规文件：走无界队列 */
    }
}
```

哈希桶大小：
- 64位系统：`IO_WQ_NR_HASH_BUCKETS = 64`（`IO_WQ_HASH_ORDER = 6`）
- 32位系统：`IO_WQ_NR_HASH_BUCKETS = 32`（`IO_WQ_HASH_ORDER = 5`）

`hash_tail[bucket]` 记录每个哈希桶中最后一个工作项，后续相同哈希的工作项链接在其后，保证同一文件的 I/O 请求按 FIFO 顺序执行。

### 13.7 io_wq 与 io_uring_task 的关系

每个使用 io_uring 的任务都有一个 `io_uring_task`（`tctx`），其中包含 `io_wq *io_wq`：

```c
/* include/linux/io_uring_types.h:111 */
struct io_uring_task {
    int               cached_refs;
    const struct io_ring_ctx *last;
    struct task_struct *task;
    struct io_wq      *io_wq;         /* 此任务的 io-wq 实例 */
    struct file       *registered_rings[IO_RINGFD_REG_MAX];
    struct xarray     xa;
    struct wait_queue_head wait;
    atomic_t          in_cancel;
    atomic_t          inflight_tracked;
    struct percpu_counter inflight;

    struct {
        struct llist_head  task_list;   /* task_work 无锁链表 */
        struct callback_head task_work; /* task_work 回调头 */
    } ____cacheline_aligned_in_smp;
};
```

注意：`io_wq` 是每个任务（`task_struct`）共有的，而不是每个 `io_ring_ctx` 独有。一个任务的所有 io_uring 实例共享同一个 io-wq，节省了工作线程数量。可以通过 `IORING_SETUP_ATTACH_WQ` 进一步共享不同任务之间的 io-wq（通过引用另一个环的 fd）。

---

## 14. 操作类型完整列表

### 14.1 完整操作码枚举

`enum io_uring_op` 定义于 `include/uapi/linux/io_uring.h:253`，包含所有支持的操作类型：

```
文件 I/O 操作：
  IORING_OP_NOP          空操作（用于测试或产生 CQE）
  IORING_OP_READV        向量读（iovec 数组）
  IORING_OP_WRITEV       向量写（iovec 数组）
  IORING_OP_READ         简单读（兼容接口）
  IORING_OP_WRITE        简单写（兼容接口）
  IORING_OP_READ_FIXED   从固定缓冲区读
  IORING_OP_WRITE_FIXED  写入固定缓冲区
  IORING_OP_READV_FIXED  向量读到固定缓冲区
  IORING_OP_WRITEV_FIXED 向量写到固定缓冲区
  IORING_OP_FSYNC        文件同步（可选 IORING_FSYNC_DATASYNC）
  IORING_OP_SYNC_FILE_RANGE  sync_file_range
  IORING_OP_FALLOCATE    预分配文件空间
  IORING_OP_FADVISE      文件访问建议
  IORING_OP_MADVISE      内存访问建议
  IORING_OP_SPLICE       数据在内核中移动（pipe/socket）
  IORING_OP_TEE          pipe 数据复制
  IORING_OP_FTRUNCATE    文件截断

文件系统操作：
  IORING_OP_OPENAT       打开文件（相对路径）
  IORING_OP_OPENAT2      打开文件（openat2，支持 resolve 标志）
  IORING_OP_CLOSE        关闭文件描述符
  IORING_OP_STATX        获取文件状态（statx）
  IORING_OP_RENAMEAT     重命名文件
  IORING_OP_UNLINKAT     删除文件
  IORING_OP_MKDIRAT      创建目录
  IORING_OP_SYMLINKAT    创建符号链接
  IORING_OP_LINKAT       创建硬链接
  IORING_OP_FSETXATTR    设置扩展属性（fd）
  IORING_OP_SETXATTR     设置扩展属性（路径）
  IORING_OP_FGETXATTR    获取扩展属性（fd）
  IORING_OP_GETXATTR     获取扩展属性（路径）
  IORING_OP_FILES_UPDATE 批量更新固定文件表
  IORING_OP_FIXED_FD_INSTALL  将固定文件描述符安装到进程 fd 表

网络操作：
  IORING_OP_ACCEPT       接受新连接（类 accept4）
  IORING_OP_CONNECT      发起连接
  IORING_OP_SEND         发送数据（类 send）
  IORING_OP_RECV         接收数据（类 recv）
  IORING_OP_SENDMSG      发送消息（类 sendmsg）
  IORING_OP_RECVMSG      接收消息（类 recvmsg）
  IORING_OP_SEND_ZC      零拷贝发送
  IORING_OP_SENDMSG_ZC   零拷贝发送消息
  IORING_OP_RECV_ZC      零拷贝接收
  IORING_OP_SHUTDOWN     关闭 socket
  IORING_OP_SOCKET       创建 socket
  IORING_OP_BIND         绑定地址
  IORING_OP_LISTEN       监听连接
  IORING_OP_EPOLL_CTL    epoll 控制操作
  IORING_OP_EPOLL_WAIT   epoll 等待

事件/定时/同步：
  IORING_OP_POLL_ADD     添加 poll 监听
  IORING_OP_POLL_REMOVE  移除 poll 监听
  IORING_OP_TIMEOUT      定时器
  IORING_OP_TIMEOUT_REMOVE  取消定时器
  IORING_OP_LINK_TIMEOUT    链接超时（用于链式请求）
  IORING_OP_ASYNC_CANCEL    异步取消
  IORING_OP_WAITID       waitid（等待子进程）
  IORING_OP_FUTEX_WAIT   futex 等待
  IORING_OP_FUTEX_WAKE   futex 唤醒
  IORING_OP_FUTEX_WAITV  futex 向量等待
  IORING_OP_READ_MULTISHOT  多播读（连续产生 CQE）

提供缓冲区管理：
  IORING_OP_PROVIDE_BUFFERS  注册提供缓冲区
  IORING_OP_REMOVE_BUFFERS   移除提供缓冲区

跨 ring 通信：
  IORING_OP_MSG_RING     向另一个 io_uring 发送消息

扩展命令：
  IORING_OP_URING_CMD    通用设备命令（NVMe passthrough 等）
  IORING_OP_PIPE         创建管道

128字节 SQE 操作：
  IORING_OP_NOP128       NOP（128字节 SQE）
  IORING_OP_URING_CMD128 uring_cmd（128字节 SQE）
```

### 14.2 网络操作详解

**ACCEPT（单播/多播）**

```c
/* 单次 accept */
sqe->opcode = IORING_OP_ACCEPT;
sqe->fd = server_fd;
sqe->addr = (uint64_t)&client_addr;
sqe->addr2 = (uint64_t)&addr_len;
sqe->accept_flags = SOCK_NONBLOCK | SOCK_CLOEXEC;

/* 多播 accept（一次提交，持续接受连接） */
sqe->ioprio = IORING_ACCEPT_MULTISHOT;
/* 每接受一个连接产生一个 CQE，直到显式取消 */
```

多播 accept 收到的每个 CQE 都有 `IORING_CQE_F_MORE` 标志（只要 SQE 还在活跃），`cqe->res` 是新连接的 fd（或固定文件表索引，若设置了 `file_index`）。

**SEND/RECV（多种变体）**

```
IORING_OP_SEND      等价 send()，支持 MSG_WAITALL 等 msg_flags
IORING_OP_RECV      等价 recv()，支持 IORING_RECV_MULTISHOT 连续接收
IORING_OP_SENDMSG   等价 sendmsg()，addr 指向 msghdr
IORING_OP_RECVMSG   等价 recvmsg()，addr 指向 msghdr

ioprio 标志（sendmsg/recvmsg 额外标志）：
  IORING_RECVSEND_POLL_FIRST    先等待可读/可写再尝试操作（减少 EAGAIN）
  IORING_RECV_MULTISHOT         持续接收（产生多个 CQE）
  IORING_RECVSEND_FIXED_BUF    使用固定缓冲区
  IORING_RECVSEND_BUNDLE       批量发送/接收（从缓冲区组取多个缓冲区）
  IORING_SEND_VECTORIZED       向量化发送（addr 指向 io_vec）
```

### 14.3 文件操作详解

**READ/WRITE 路径**

```
io_read / io_write 的执行流程：

1. io_prep_rw()       [prep 阶段]
   - 解析 sqe->off（文件偏移）
   - 解析 sqe->addr（用户缓冲区）
   - 解析 sqe->len（传输长度）
   - 检查 O_NONBLOCK、O_DIRECT 等标志

2. io_read() / io_write()  [issue 阶段]
   - 尝试非阻塞模式（IO_URING_F_NONBLOCK）
   - 调用 vfs_iocb_iter_read/write
   - 成功：返回 IOU_COMPLETE，传输字节数存入 cqe.res
   - EAGAIN：保存状态到 req->async_data，转异步

3. 异步模式（io-wq 执行）
   - io_rw_should_reissue() 检查是否可以 reissue
   - 否则等待 kiocb.ki_complete 回调
```

**OPENAT/OPENAT2**

```c
sqe->opcode  = IORING_OP_OPENAT;
sqe->fd      = AT_FDCWD;   /* 或目录 fd */
sqe->addr    = (uint64_t)"./path/to/file";
sqe->open_flags = O_RDONLY | O_CLOEXEC;
sqe->file_index = IORING_FILE_INDEX_ALLOC;  /* 自动分配固定文件表槽位 */
/* cqe->res = 固定文件表索引（IORING_FILE_INDEX_ALLOC时） */
```

`IORING_FILE_INDEX_ALLOC`（`~0U`）让内核自动选择空闲的固定文件表槽位，避免应用手动管理槽位索引。

### 14.4 链式请求（IOSQE_IO_LINK / HARDLINK）

链式请求允许将多个 SQE 序列化执行，是 io_uring 实现事务性操作的关键机制。

**软链（IOSQE_IO_LINK）**：

```
SQE1 (IOSQE_IO_LINK) ──> SQE2 (IOSQE_IO_LINK) ──> SQE3

执行规则：
  ① SQE2 等待 SQE1 完成后执行
  ② 若 SQE1 失败（res < 0），SQE2 被取消（res = -ECANCELED）
  ③ 若 SQE2 被取消，SQE3 也被取消（级联取消）
  ④ 链中最后一个 SQE 不设置 IOSQE_IO_LINK

用例：write + fsync（write 成功才 fsync）
```

**硬链（IOSQE_IO_HARDLINK）**：

```
SQE1 (IOSQE_IO_HARDLINK) ──> SQE2

执行规则：
  ① SQE2 等待 SQE1 完成后执行
  ② 无论 SQE1 成功或失败，SQE2 都会执行
  ③ SQE2 执行时可以读取 SQE1 的结果（通过 user_data 关联）

用例：read + 无论是否成功都需要 close fd
```

**链超时（IORING_OP_LINK_TIMEOUT）**：

```
SQE1 (IOSQE_IO_LINK) ──> LINK_TIMEOUT_SQE (无 IO_LINK)

规则：
  ① LINK_TIMEOUT 与 SQE1 "赛跑"
  ② SQE1 先完成：取消 LINK_TIMEOUT，LINK_TIMEOUT CQE.res = -ECANCELED
  ③ 超时先到：取消 SQE1，SQE1 CQE.res = -ECANCELED
```

链的内核实现：

```c
/* io_uring/io_uring.h:244 */
struct io_submit_link {
    struct io_kiocb *head;   /* 链头 SQE */
    struct io_kiocb *last;   /* 链尾 SQE（当前正在处理的） */
};
```

`io_kiocb->link` 指针将链中的请求连接成单向链表，`REQ_F_LINK` / `REQ_F_HARDLINK` 标志区分软链和硬链。

---

## 15. 内存映射管理

### 15.1 三个独立 mmap 区域

io_uring 使用三个独立的 `mmap()` 调用将内核内存映射到用户空间：

```c
/* include/uapi/linux/io_uring.h:544 */
#define IORING_OFF_SQ_RING     0ULL          /* SQ Ring（含 CQ Ring）基地址 */
#define IORING_OFF_CQ_RING     0x8000000ULL  /* CQ Ring（某些情况下独立） */
#define IORING_OFF_SQES        0x10000000ULL /* SQE 数组 */
#define IORING_OFF_PBUF_RING   0x80000000ULL /* 提供缓冲区环 */
```

**IORING_FEAT_SINGLE_MMAP**：当此特性标志被设置时，SQ Ring 和 CQ Ring 共享同一物理内存页，只需一次 `mmap(IORING_OFF_SQ_RING)` 即可同时映射两者，简化了用户态的初始化代码。

### 15.2 mmap 偏移解析

io_uring 文件的 `mmap()` 操作由 `io_uring_mmap()`（`io_uring/memmap.c`）处理。offset 参数被解释为上述预定义偏移之一，而非文件偏移。

```
mmap 调用示例：

/* 映射 SQ Ring */
sq_ptr = mmap(NULL, params.sq_off.array + params.sq_entries * sizeof(uint32_t),
              PROT_READ | PROT_WRITE, MAP_SHARED | MAP_POPULATE,
              ring_fd, IORING_OFF_SQ_RING);

/* 映射 SQE 数组 */
sqes = mmap(NULL, params.sq_entries * sizeof(struct io_uring_sqe),
            PROT_READ | PROT_WRITE, MAP_SHARED | MAP_POPULATE,
            ring_fd, IORING_OFF_SQES);

/* 映射 CQ Ring（SINGLE_MMAP 时可与 SQ Ring 共用） */
cq_ptr = mmap(NULL, params.cq_off.cqes + params.cq_entries * sizeof(struct io_uring_cqe),
              PROT_READ | PROT_WRITE, MAP_SHARED | MAP_POPULATE,
              ring_fd, IORING_OFF_CQ_RING);
```

### 15.3 IORING_SETUP_NO_MMAP

`IORING_SETUP_NO_MMAP` 标志（位 14）允许应用自己提供内存，内核将这块内存映射为共享环。配合 `io_sqring_offsets.user_addr` 和 `io_cqring_offsets.user_addr` 字段指定用户提供的内存地址。

这在以下场景有用：
- 应用已有 hugepage 分配的大块内存
- 需要将多个 io_uring 实例的环放在同一 hugepage 内
- DPDK / SPDK 类型的应用，内存由应用层管理

### 15.4 io_sqring_offsets 与字段偏移

`io_uring_setup()` 返回 `io_uring_params`，其中包含 `io_sqring_offsets` 和 `io_cqring_offsets`，描述各字段相对于 mmap 起始地址的偏移：

```c
/* include/uapi/linux/io_uring.h:554 */
struct io_sqring_offsets {
    __u32 head;          /* sq.head 字段的偏移 */
    __u32 tail;          /* sq.tail 字段的偏移 */
    __u32 ring_mask;     /* sq_ring_mask 字段的偏移 */
    __u32 ring_entries;  /* sq_ring_entries 字段的偏移 */
    __u32 flags;         /* sq_flags 字段的偏移 */
    __u32 dropped;       /* sq_dropped 字段的偏移 */
    __u32 array;         /* SQ Index Array 的偏移 */
    __u32 resv1;
    __u64 user_addr;     /* NO_MMAP 模式下用户提供的地址 */
};
```

liburing 使用这些偏移构建指向各字段的指针，而不是硬编码结构体布局，保证了用户空间与内核版本的前向兼容性。

### 15.5 内存访问安全

`io_get_sqe()` 中有一个关键的安全注释（`io_uring/io_uring.c:1969`）：

```c
/*
 * Fetch an sqe, if one is available. Note this returns a pointer to memory
 * that is mapped by userspace. This means that care needs to be taken to
 * ensure that reads are stable, as we cannot rely on userspace always
 * being a good citizen. If members of the sqe are validated and then later
 * used, it's important that those reads are done through READ_ONCE() to
 * prevent a re-load down the line.
 */
```

内核通过以下措施防止恶意用户空间攻击：

1. **READ_ONCE 读取所有 SQE 字段**：防止编译器对共享内存的重复读取产生 TOCTOU 竞争
2. **`array_index_nospec`（Spectre 缓解）**：对 SQE 数组索引进行推测执行安全检查
3. **`access_ok` 验证**：对用户提供的缓冲区地址进行范围检查
4. **`copy_from_user`**：在需要复制用户数据时，使用安全的内核函数而非直接解引用

---

## 16. 链式请求与高级调度

### 16.1 IOSQE_IO_DRAIN：全局屏障

`IOSQE_IO_DRAIN` 与链式请求不同，它是一个全局屏障：设置了此标志的请求必须等到**所有**先前提交的请求完成后才能开始执行。

```c
/* io_uring/io_uring.c:455 */
static __cold noinline void io_queue_deferred(struct io_ring_ctx *ctx)
{
    while (!list_empty(&ctx->defer_list)) {
        struct io_defer_entry *de = ...;

        drain_seen |= de->req->flags & REQ_F_IO_DRAIN;
        if ((drain_seen || first) && ctx->nr_req_allocated != ctx->nr_drained)
            return;  /* 还有未完成请求，继续等待 */

        list_del_init(&de->list);
        io_req_task_queue(de->req);  /* 条件满足，解锁请求 */
    }
}
```

使用场景：数据库写 WAL 日志后需要确保 WAL 已刷盘，才能提交其他操作。

### 16.2 IOSQE_CQE_SKIP_SUCCESS：减少 CQE 压力

```c
#define IOSQE_CQE_SKIP_SUCCESS (1U << IOSQE_CQE_SKIP_SUCCESS_BIT)
```

设置此标志后，如果请求成功（`res >= 0`），不产生 CQE。只有失败时才产生 CQE，从而大幅减少高吞吐链式场景下的 CQE 数量。

典型用例：
```
链：write(data) [IOSQE_IO_LINK | IOSQE_CQE_SKIP_SUCCESS]
  → fsync [IOSQE_IO_LINK | IOSQE_CQE_SKIP_SUCCESS]
  → close [（最后一个，不跳过）]

结果：只有一个 CQE（来自 close），而不是三个。
若中间步骤失败，才会产生额外的失败 CQE。
```

### 16.3 IOSQE_ASYNC：强制异步

设置 `IOSQE_ASYNC` 强制请求走异步路径（直接发送到 io-wq），绕过内联同步尝试。适用于：
- 已知操作会阻塞（避免内联阻塞浪费时间）
- 需要并发执行多个操作

### 16.4 多播操作（Multishot）

多播操作是 io_uring 的重要特性，允许一个 SQE 产生多个 CQE：

```
IORING_OP_ACCEPT + IORING_ACCEPT_MULTISHOT
  → 每接受一个连接产生一个 CQE（IORING_CQE_F_MORE 标志）
  → 直到应用取消或错误发生

IORING_OP_RECV + IORING_RECV_MULTISHOT + IOSQE_BUFFER_SELECT
  → 每次数据到来产生一个 CQE，自动从提供缓冲区组选择接收缓冲区
  → 适合处理未知长度的流数据

IORING_OP_POLL_ADD + IORING_POLL_ADD_MULTI
  → 持续监听文件描述符事件，不需要重新添加 poll

IORING_OP_TIMEOUT + IORING_TIMEOUT_MULTISHOT
  → 周期性定时器，每次到期产生一个 CQE
```

### 16.5 IORING_SETUP_DEFER_TASKRUN

`IORING_SETUP_DEFER_TASKRUN` 是优化 task_work 执行时机的标志，与 `IORING_SETUP_SINGLE_ISSUER` 配合使用：

```
普通模式：
  task_work 在任何内核返回路径上执行
  → 可能在不期望的时间点触发完成

DEFER_TASKRUN 模式：
  task_work 只在 io_uring_enter(GETEVENTS) 时执行
  → 应用完全控制完成事件的处理时机
  → 减少不必要的内核-用户空间切换

标志联动：
  IORING_SQ_TASKRUN → 通知应用有待处理的 task_work
  IORING_SETUP_TASKRUN_FLAG → 启用 SQ_TASKRUN 标志通知
```

---

## 17. io_ring_ctx：环上下文结构

### 17.1 结构体概览（分 cacheline 布局）

`io_ring_ctx` 是每个 io_uring 实例的核心上下文，定义于 `include/linux/io_uring_types.h:271`。内核将其字段按访问模式分组，并对齐到不同的缓存行，减少多核场景下的伪共享：

```
Cacheline 1（只读/热路径，共享访问）：
  flags            环配置标志
  drain_next       下一请求需要等待排水
  task_complete    CQE 只能由提交者任务写入
  lockless_cq      无锁 CQ 模式
  submitter_task   提交者任务指针
  *rings           指向共享内存 io_rings 的指针
  refs             percpu_ref（引用计数）

Cacheline 2（提交侧，uring_lock 保护）：
  uring_lock       提交侧互斥锁
  *sq_array        SQ Index Array 指针
  *sq_sqes         SQE 数组指针
  cached_sq_head   内核端缓存的 SQ head（不每次写回共享内存）
  sq_entries       SQ 大小
  iopoll_list      IOPOLL 模式下待轮询的请求链表
  file_table       固定文件表
  submit_state     提交状态（blk_plug、延迟完成链表等）

Cacheline 3（完成侧缓存）：
  cqe_cached       当前可写入 CQE 的起始指针
  cqe_sentinel     CQE 写入范围的末尾指针
  cached_cq_tail   内核端缓存的 CQ tail

Cacheline 4（task_work 和异步通知）：
  rings_rcu        rings 的 RCU 保护版本
  work_llist       task_work 无锁链表
  retry_llist      retry task_work 链表
  check_cq         CQ 状态检查位图
  cq_wait_nr       等待中的 CQ waiter 数量
  cq_timeouts      CQ 超时计数
  cq_wait          等待 CQE 的等待队列

Cacheline 5（定时器）：
  timeout_lock     定时器链表保护锁
  timeout_list     活跃定时器链表
  ltimeout_list    链接超时链表
```

### 17.2 req_cachep：请求对象缓存

`io_kiocb` 对象通过内核 slab 缓存分配（`io_uring/io_uring.c:124`）：
```c
struct kmem_cache *req_cachep;
```

在 `io_ring_ctx` 中还维护了一个本地 free_list（`submit_state.free_list`），用 `io_wq_work_node` 链接已完成但未释放的 `io_kiocb`，在下次分配时优先从本地缓存取用，避免频繁调用 slab 分配器。

### 17.3 取消表（cancel_table）

```c
struct io_hash_table cancel_table;
```

当应用提交 `IORING_OP_ASYNC_CANCEL` 时，内核在 `cancel_table` 中查找匹配的在途请求。取消支持多种匹配策略（`cancel_flags`）：
- `IORING_ASYNC_CANCEL_ALL`：取消所有匹配的请求
- `IORING_ASYNC_CANCEL_FD`：按文件描述符匹配
- `IORING_ASYNC_CANCEL_ANY`：取消任意一个请求
- `IORING_ASYNC_CANCEL_OP`：按 opcode 匹配

---

## 18. 性能关键设计决策

### 18.1 批量提交与批量完成

io_uring 的批量处理贯穿始终：

```
批量提交：
  io_submit_sqes() 一次处理多个 SQE（blk_plug 合并块 I/O）

批量完成：
  io_req_complete_defer() 将完成项加入 compl_reqs 链表
  io_submit_state_end() 一次性 flush 所有延迟完成
  io_commit_cqring() 一次 smp_store_release 提交所有 CQE

这意味着：N 个请求完成 → 最多 2 次原子操作
  （1次 spin_lock for completion_lock + 1次 smp_store_release for CQ tail）
```

### 18.2 slab 缓存与本地 free_list

```
请求分配路径（快速路径）：
  io_alloc_req() → 从 submit_state.free_list 取 → O(1)

请求分配路径（慢速路径）：
  io_alloc_req() → io_alloc_req_refill() → kmem_cache_alloc_bulk()
  批量分配 IO_REQ_ALLOC_BATCH (8) 个请求，减少 slab 交互次数

请求释放路径：
  io_req_add_to_cache() → 加入 free_list → O(1)
  不立即返还 slab，留待下次批量分配
```

### 18.3 alloc_cache：无分配路径

`io_ring_ctx` 为常见的动态分配对象维护了专用缓存（`io_alloc_cache`）：

```c
/* io_uring/io_uring.c:254 */
io_alloc_cache_init(&ctx->apoll_cache,   ...);  /* async_poll 对象 */
io_alloc_cache_init(&ctx->netmsg_cache,  ...);  /* io_async_msghdr 对象 */
io_alloc_cache_init(&ctx->rw_cache,      ...);  /* io_async_rw 对象 */
io_alloc_cache_init(&ctx->cmd_cache,     ...);  /* io_async_cmd 对象 */
```

这些缓存避免了高频路径上的 `kmalloc/kfree`，典型热路径（网络 sendmsg/recvmsg）可以完全避免动态内存分配。

### 18.4 percpu_ref 与 cached_refs

任务级引用计数（`io_uring_task->inflight`）使用 `percpu_counter`，而本地计数使用 `cached_refs`：

```c
static inline void io_get_task_refs(int nr)
{
    struct io_uring_task *tctx = current->io_uring;
    tctx->cached_refs -= nr;
    if (unlikely(tctx->cached_refs < 0))
        io_task_refs_refill(tctx);  /* 慢速路径：批量补充引用计数 */
}
```

批量补充（`IO_TCTX_REFS_CACHE_NR = 1024`）大幅减少了 `percpu_counter` 的访问频率。

### 18.5 lockless_cq 与 task_complete

```
条件：ctx->task_complete = true（DEFER_TASKRUN 或 SINGLE_ISSUER）
  → ctx->lockless_cq = true（CQE 只从提交者任务上下文写入）
  → io_fill_cqe_aux 不需要 spin_lock(&ctx->completion_lock)
  → 进一步减少 CQE 写入的同步开销
```

### 18.6 性能影响量化（典型场景）

```
syscall 开销对比（4KB 随机读，NVMe SSD）：
  传统 read()：    1次 syscall/IO，~1-2µs syscall 开销
  内核 AIO：       2次 syscall/IO（submit + getevents）
  io_uring 正常：  1次 syscall/批次（可批量提交多个 IO）
  io_uring SQPOLL: 0次 syscall（IO 完全在内核线程处理）

CQE 处理开销：
  内核 AIO：       1次 syscall（io_getevents）/批次
  io_uring：       0次 syscall（直接读共享内存）

内存复制：
  传统：           2次复制（用户→内核→设备，设备→内核→用户）
  O_DIRECT/IOPOLL: 1次复制（绕过页缓存）
  io_uring 固定缓冲区：0次用户-内核复制（预注册缓冲区）
```

---

## 附录 A：关键数据结构关系图

```
io_uring_task (per task)
├── io_wq *               ← 工作队列，多个 ring 共享
│     ├── io_wq_acct[BOUND]    有界工作线程池
│     │     └── io_worker*[] 工作线程
│     └── io_wq_acct[UNBOUND]  无界工作线程池
│           └── io_worker*[] 工作线程
├── registered_rings[]    ← 已注册的 ring fd 数组
└── task_list             ← task_work 无锁链表

io_ring_ctx (per io_uring instance)
├── io_rings* rings       ← 共享内存（SQ/CQ 头尾 + CQE 数组）
├── io_uring_sqe* sq_sqes ← SQE 数组（独立 mmap）
├── io_sq_data* sq_data   ← SQPOLL 线程数据（可多 ring 共享）
├── io_submit_state       ← 提交状态（free_list、compl_reqs、blk_plug）
├── io_hash_table cancel_table ← 取消请求哈希表
├── list_head iopoll_list ← IOPOLL 模式的待轮询请求链表
├── list_head cq_overflow_list ← CQ 溢出条目
├── list_head defer_list  ← DRAIN 屏障等待的请求
└── io_restriction restrictions ← 操作限制（BPF 过滤器等）

io_kiocb (per in-flight request)
├── file* / io_cmd_data   ← 目标文件或命令数据
├── io_cqe cqe            ← 待写入的完成事件
├── io_ring_ctx* ctx      ← 所属 ring
├── io_uring_task* tctx   ← 所属任务
├── io_task_work          ← task_work 节点
├── io_wq_work work       ← io-wq 工作项
├── io_kiocb* link        ← 链式请求的下一项
└── async_poll* apoll     ← 快速 poll 状态
```

---

## 附录 B：setup 标志完整列表

```c
/* include/uapi/linux/io_uring.h */
IORING_SETUP_IOPOLL       (1<<0)   /* 轮询模式完成 */
IORING_SETUP_SQPOLL       (1<<1)   /* 内核线程轮询 SQ */
IORING_SETUP_SQ_AFF       (1<<2)   /* SQPOLL 绑定 CPU */
IORING_SETUP_CQSIZE       (1<<3)   /* 自定义 CQ 大小 */
IORING_SETUP_CLAMP        (1<<4)   /* 钳制 SQ/CQ 大小到最大值 */
IORING_SETUP_ATTACH_WQ    (1<<5)   /* 附加到已有 wq_fd 的工作队列 */
IORING_SETUP_R_DISABLED   (1<<6)   /* 初始禁用（需要显式启用） */
IORING_SETUP_SUBMIT_ALL   (1<<7)   /* 遇到错误时继续提交剩余 SQE */
IORING_SETUP_COOP_TASKRUN (1<<8)   /* 协作式 task_work 执行 */
IORING_SETUP_TASKRUN_FLAG (1<<9)   /* 启用 IORING_SQ_TASKRUN 标志 */
IORING_SETUP_SQE128       (1<<10)  /* 128字节 SQE */
IORING_SETUP_CQE32        (1<<11)  /* 32字节 CQE */
IORING_SETUP_SINGLE_ISSUER (1<<12) /* 只允许单一提交者任务 */
IORING_SETUP_DEFER_TASKRUN (1<<13) /* 延迟 task_work 到 GETEVENTS */
IORING_SETUP_NO_MMAP      (1<<14)  /* 用户提供环内存 */
IORING_SETUP_REGISTERED_FD_ONLY (1<<15) /* 返回注册 fd 索引 */
IORING_SETUP_NO_SQARRAY   (1<<16)  /* 消除 SQ 间接索引数组 */
IORING_SETUP_HYBRID_IOPOLL (1<<17) /* 混合轮询（自旋+阻塞） */
IORING_SETUP_CQE_MIXED    (1<<18)  /* 允许 16B 和 32B CQE 混合 */
IORING_SETUP_SQE_MIXED    (1<<19)  /* 允许 64B 和 128B SQE 混合 */
IORING_SETUP_SQ_REWIND    (1<<20)  /* 每轮从索引 0 重新读取 SQE */
```

---

## 附录 C：io_uring/ 目录关键文件索引

```
io_uring/
├── io_uring.c       核心实现：setup、enter、submit、complete、ring 管理
├── io_uring.h       内部 API 声明、关键 inline 函数（commit_cqring 等）
├── io-wq.c          io-wq 工作队列实现
├── io-wq.h          io-wq 接口声明
├── sqpoll.c         SQPOLL 内核线程（io_sq_thread）
├── opdef.c          操作定义表（io_issue_defs / io_cold_defs）
├── rw.c             read/write 操作 + io_do_iopoll
├── net.c            网络操作（accept/connect/send/recv）
├── poll.c           poll 操作 + 快速 poll（async_poll）
├── timeout.c        定时器操作
├── cancel.c         取消操作（io_async_cancel）
├── refs.h           请求引用计数 inline 函数
├── tctx.c           io_uring_task 管理
├── kbuf.c           提供缓冲区（provided buffers）管理
├── rsrc.c           固定文件/缓冲区资源管理
├── memmap.c         mmap 处理
├── register.c       io_uring_register 实现
├── msg_ring.c       MSG_RING 跨 ring 消息
├── futex.c          futex 操作
├── waitid.c         waitid 操作
├── napi.c           NAPI busy poll 支持
├── alloc_cache.h    对象缓存（apoll/netmsg/rw/cmd）
└── tw.h             task_work 相关 inline 函数
```

---

## 参考资料

1. **内核源码**：`io_uring/io_uring.c`、`include/uapi/linux/io_uring.h`、`include/linux/io_uring_types.h`
2. **原始论文**：Jens Axboe, "Efficient IO with io_uring" (2019), https://kernel.dk/io_uring.pdf
3. **liburing**：https://github.com/axboe/liburing —— io_uring 官方用户态库
4. **LWN 系列**：https://lwn.net/Kernel/Index/#io_uring
5. **内核文档**：`Documentation/block/null_blk.rst`（IOPOLL 测试参考）

---

*由 Claude Code 分析生成*

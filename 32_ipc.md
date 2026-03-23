# Linux IPC 机制深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`ipc/` | `fs/pipe.c` | `net/unix/` | `mm/memfd.c` | `fs/eventfd.c`

---

## 目录

1. [IPC 机制全景](#1-ipc-机制全景)
2. [Pipe（匿名管道）](#2-pipe匿名管道)
3. [UNIX Domain Socket](#3-unix-domain-socket)
4. [System V IPC](#4-system-v-ipc)
5. [POSIX IPC](#5-posix-ipc)
6. [memfd（内存文件描述符）](#6-memfd内存文件描述符)
7. [eventfd](#7-eventfd)
8. [signalfd 与 timerfd](#8-signalfd-与-timerfd)
9. [IPC 命名空间](#9-ipc-命名空间)
10. [各机制性能对比](#10-各机制性能对比)
11. [关键文件索引](#11-关键文件索引)

---

## 1. IPC 机制全景

Linux 提供了极为丰富的进程间通信机制，历经 40 余年演化形成多个层次。按照历史脉络与设计哲学，可分为四大类：

```
+----------------------------------------------------------------------+
|                      Linux IPC 机制全景                               |
+--------------------+------------------+---------------+--------------+
|   经典 UNIX         |  System V IPC    |  POSIX IPC    |  现代 fd 扩展 |
+--------------------+------------------+---------------+--------------+
| pipe  (匿名管道)    | semget  (信号量)  | sem_open      | eventfd      |
| FIFO  (命名管道)    | shmget  (共享内存)| shm_open      | signalfd     |
| UNIX socket STREAM  | msgget  (消息队列)| mq_open       | timerfd      |
| UNIX socket DGRAM   |                  |               | memfd_create |
| UNIX socket SEQPKT  |                  |               |              |
+--------------------+------------------+---------------+--------------+
```

### 1.1 全局架构视角

```
用户空间
  |
  |  pipe(2) / open(FIFO)
  |  socket(AF_UNIX)
  |  semget/shmget/msgget
  |  mq_open / sem_open / shm_open
  |  memfd_create / eventfd / signalfd / timerfd
  v
系统调用层 (kernel/sys.c, ipc/*, net/unix/*)
  |
  +--- 管道子系统 --- pipe_inode_info (环形 page 缓冲区)
  |
  +--- UNIX socket -- unix_sock / skb 队列 / SCM 辅助数据
  |
  +--- SysV IPC ----- kern_ipc_perm (公共头)
  |                         +-- sem_array  (信号量数组)
  |                         +-- shmid_kernel (共享内存)
  |                         +-- msg_queue  (消息队列)
  |
  +--- POSIX IPC ---- mqueue_inode_info (优先级红黑树)
  |                         +-- shmem/hugetlb (POSIX shm)
  |
  +--- fd-based ----- eventfd_ctx / signalfd_ctx / timerfd_ctx
                            +-- memfd (shmem inode + 密封)
```

### 1.2 各机制横向对比

| 机制             | 方向性   | 持久性       | 内核拷贝次数       | 消息边界 | 跨主机 | API 复杂度 |
|------------------|----------|--------------|-------------------|---------|--------|-----------|
| 匿名 pipe        | 单向     | 进程生命周期 | 2 次              | 无      | 否     | 低        |
| 命名 FIFO        | 单向     | 文件系统     | 2 次              | 无      | 否     | 低        |
| UNIX STREAM      | 双向     | 进程生命周期 | 2 次 (splice 0次) | 无      | 否     | 中        |
| UNIX DGRAM       | 单向     | 进程生命周期 | 2 次              | 有      | 否     | 中        |
| System V 信号量  | 同步原语 | 内核持久     | 0                 | -       | 否     | 高        |
| System V shm     | 双向     | 内核持久     | 0 (mmap)          | 无      | 否     | 中        |
| System V msgq    | 单向     | 内核持久     | 2 次              | 有      | 否     | 高        |
| POSIX 信号量     | 同步原语 | 有名持久     | 0                 | -       | 否     | 中        |
| POSIX mqueue     | 单向     | 文件系统     | 2 次              | 有      | 否     | 中        |
| memfd + mmap     | 双向     | 匿名文件     | 0 (mmap)          | 无      | 否     | 低        |
| eventfd          | 单向计数 | 进程生命周期 | 0                 | -       | 否     | 低        |

---

## 2. Pipe（匿名管道）

### 2.1 pipe_inode_info 结构体

管道的核心数据结构定义在 `include/linux/pipe_fs_i.h:84`：

```c
struct pipe_inode_info {
    struct mutex mutex;
    wait_queue_head_t rd_wait, wr_wait;

    union pipe_index;          // head + tail 两个索引

    unsigned int max_usage;    // 最大可用 slot 数
    unsigned int ring_size;    // 环形缓冲区总大小（2 的幂）
    unsigned int nr_accounted; // 该 pipe 在用户配额中记账的量
    unsigned int readers;      // 当前读端数量
    unsigned int writers;      // 当前写端数量
    unsigned int files;        // 指向该管道的 struct file 数
    unsigned int r_counter;    // 读计数器
    unsigned int w_counter;    // 写计数器
    bool poll_usage;           // 是否被 epoll 使用
    struct page *tmp_page[2];  // 缓存的释放页（避免频繁申请）
    struct fasync_struct *fasync_readers;
    struct fasync_struct *fasync_writers;
    struct pipe_buffer *bufs;  // 环形缓冲区数组
    struct user_struct *user;  // 创建者用户（用于配额）
};
```

`union pipe_index` 定义于 `include/linux/pipe_fs_i.h:53`：

```c
union pipe_index {
    unsigned long head_tail;   // 原子读取 head+tail 整体
    struct {
        pipe_index_t head;     // 生产者写入点
        pipe_index_t tail;     // 消费者读取点
    };
};
```

每个槽位由 `struct pipe_buffer` 描述（`include/linux/pipe_fs_i.h:26`）：

```c
struct pipe_buffer {
    struct page *page;                      // 持有数据的物理页
    unsigned int offset, len;               // 页内偏移和有效数据长度
    const struct pipe_buf_operations *ops;  // 操作函数表
    unsigned int flags;                     // PIPE_BUF_FLAG_* 标志
    unsigned long private;                  // ops 私有数据
};
```

`pipe_buf_operations` 定义于 `include/linux/pipe_fs_i.h:122`，包含四个回调：

```c
struct pipe_buf_operations {
    int  (*confirm)(struct pipe_inode_info *, struct pipe_buffer *);
    void (*release)(struct pipe_inode_info *, struct pipe_buffer *);
    bool (*try_steal)(struct pipe_inode_info *, struct pipe_buffer *);
    bool (*get)(struct pipe_inode_info *, struct pipe_buffer *);
};
```

- `confirm`：验证数据就绪（splice 场景需要等待 I/O 完成）
- `release`：释放 page 引用（anon pipe 版本使用 `tmp_page` 缓存）
- `try_steal`：尝试"偷走" page 所有权（splice 零拷贝核心）
- `get`：增加 page 引用计数（`tee()` 系统调用使用）

### 2.2 16 个 page 的环形缓冲区设计

```
pipe->bufs[]  (默认 ring_size = PIPE_DEF_BUFFERS = 16)

  tail                                head
   |                                   |
   v                                   v
  [0][1][2][3][4][5][6][7][8][9][10][11][12][13][14][15]
   ^^^^^^^^^^^^^^已写入可读^^^^^^^^^^^^^  ^^^^空闲可写^^^^

  pipe_buf(pipe, slot) = &pipe->bufs[slot & (ring_size - 1)]
                                     ~~~~~~~~~~~~~~~~~~~
                                     利用 2^n 取模优化为位与

  head 始终指向下一个可写 slot
  tail 始终指向下一个可读 slot
  占用量 = (pipe_index_t)(head - tail)
```

`PIPE_DEF_BUFFERS` 定义于 `include/linux/pipe_fs_i.h:5`，值为 16。每个 buffer 对应一个 4KB 物理页，默认管道容量 = 16 × 4096 = 65536 字节（64 KB）。

环形缓冲区的关键特性：

**无死区设计**：head 和 tail 使用无掩码自增，允许自然 wrap-around。判断满/空时通过无符号减法（`fs/pipe.c:63-77`）：

```c
// include/linux/pipe_fs_i.h:175
static inline unsigned int pipe_occupancy(unsigned int head, unsigned int tail) {
    return (pipe_index_t)(head - tail);  // 利用无符号整数自然溢出
}

// include/linux/pipe_fs_i.h:196
static inline bool pipe_full(unsigned int head, unsigned int tail,
                              unsigned int limit) {
    return pipe_occupancy(head, tail) >= limit;
}
```

**幂次大小约束**：`ring_size` 必须是 2 的幂，实现取模为位与（`include/linux/pipe_fs_i.h:237`）：

```c
static inline struct pipe_buffer *pipe_buf(const struct pipe_inode_info *pipe,
                                            unsigned int slot) {
    return &pipe->bufs[slot & (pipe->ring_size - 1)];
}
```

**动态调整**：通过 `F_SETPIPE_SZ` / `fcntl()` 在 `/proc/sys/fs/pipe-max-size`（默认 1MB）范围内调整（`include/linux/pipe_fs_i.h:332`，`pipe_fcntl()`）。

**page 缓存**：释放 page 时，若 `page_count == 1`（独占），缓存到 `pipe->tmp_page[0/1]`，下次写入优先从缓存取（`fs/pipe.c:127`）。

**用户配额**：`pipe->nr_accounted` 记录该管道占用的 page 数量，对非特权用户受 `/proc/sys/fs/pipe-user-pages-soft` 和 `pipe-user-pages-hard` 限制（`fs/pipe.c:61`）。

### 2.3 pipe_write() 实现路径

写入核心在 `fs/pipe.c`，通过 `anon_pipe_write()` 或通用写入路径实现：

```
pipe_write() 完整调用链：

  用户 write(fd, buf, count)
    -> vfs_write()
      -> file->f_op->write_iter()   [= pipe_write]
        -> mutex_lock(&pipe->mutex)
        -> 检查 pipe->readers == 0 ? 发送 SIGPIPE / 返回 -EPIPE
        -> [合并优化] 若 head buf 有剩余且 CAN_MERGE：
             copy_page_from_iter() 直接写入现有 buf（不分配新页）
        -> [新页分配] anon_pipe_get_page(pipe)：
             优先 pipe->tmp_page[i]（缓存）
             否则 alloc_page(GFP_HIGHUSER | __GFP_ACCOUNT)
        -> copy_page_from_iter(page, 0, bytes, from)  ← 从用户空间拷贝
        -> 设置 buf->ops = &anon_pipe_buf_ops
        -> smp_store_release(&pipe->head, head + 1)   ← 发布（memory barrier）
        -> 唤醒等待读者：
             wake_up_interruptible_sync_poll(&pipe->rd_wait, EPOLLIN|EPOLLRDNORM)
        -> mutex_unlock(&pipe->mutex)
```

**PIPE_BUF 原子写入保证**：写入不超过 `PIPE_BUF`（通常 4096 字节）的数据时，由管道 mutex 保证原子性，不会与其他写入者的数据交错。超过 `PIPE_BUF` 的写入可能被拆分（多次写入），在多个写入者竞争时可能发生数据混合。

**慢速路径（管道满）**：

```
if (pipe_full(head, tail, pipe->max_usage)) {
    if (O_NONBLOCK)  return -EAGAIN;
    // 在 wr_wait 上等待读者消费数据
    pipe_wait_writable(pipe);
    // 睡眠期间释放 mutex，读者唤醒后重新获取 mutex 继续写入
}
```

### 2.4 pipe_read() 实现路径

读取路径核心在 `fs/pipe.c:268`（`anon_pipe_read`）：

```
anon_pipe_read() 核心循环（fs/pipe.c:268）：

  mutex_lock(&pipe->mutex)
  for (;;) {
      head = smp_load_acquire(&pipe->head)  // acquire barrier 与 write 的 store_release 配对
      tail = pipe->tail

      if (!pipe_empty(head, tail)) {
          buf = pipe_buf(pipe, tail)         // 取 tail 处的 buffer
          chars = min(buf->len, total_len)

          pipe_buf_confirm(pipe, buf)        // 等待 I/O 完成（splice 场景）

          written = copy_page_to_iter(buf->page, buf->offset, chars, to)
          // ^ 从内核 page 拷贝到用户 iov_iter

          buf->offset += chars
          buf->len    -= chars

          if (buf->flags & PIPE_BUF_FLAG_PACKET) {
              // packet 模式：一次 read 只取一整包
              buf->len = 0;
          }

          if (!buf->len) {
              // 该 buf 已完全消费
              wake_writer |= pipe_full(head, tail, pipe->max_usage)
              tail = pipe_update_tail(pipe, buf, tail)
              // pipe_update_tail: buf->ops->release() + tail++
          }
      } else {
          if (!pipe->writers)  break;        // 写端关闭 -> EOF
          if (ret)             break;        // 已有数据 -> 返回
          pipe_wait_readable(pipe)           // 在 rd_wait 上睡眠
      }
  }
  if (wake_writer)
      wake_up_interruptible_sync_poll(&pipe->wr_wait, EPOLLOUT|EPOLLWRNORM)
  mutex_unlock(&pipe->mutex)
```

**`smp_load_acquire` / `smp_store_release` 配对**：写入者用 `smp_store_release` 发布 `head`（`fs/pipe.c`），读取者用 `smp_load_acquire` 读取 `head`，构成跨处理器的内存顺序保证，确保读取者看到写入者已完成的数据拷贝。

### 2.5 Pipe Splice 零拷贝

`splice(2)` 系统调用允许在两个文件描述符之间零拷贝传输数据，以管道为中转：

```
传统 read/write 路径（需要 2 次数据拷贝）：
  磁盘 -> 内核 page cache -> 用户缓冲区 -> 内核 socket 缓冲区 -> 网卡

splice 路径（0 次用户空间拷贝）：
  磁盘 -> 内核 page cache -> pipe_buffer (page 引用) -> socket 缓冲区 -> 网卡
                             ~~~~~~~~~~~~~~~~~~~~~~~~~~~
                             仅转移 page 指针，不复制数据

tee 路径（在两个管道间复制，0 次拷贝）：
  pipe A -> pipe B（调用 pipe_buf_get 增加 page 引用计数）
  两个管道共享同一个物理页
```

核心机制（`fs/splice.c`）：

1. `splice_from_pipe_feed()` 调用 `pipe_buf_try_steal()` 尝试"偷走"管道 page 所有权
2. 匿名管道 page（`anon_pipe_buf_try_steal`，`fs/pipe.c:150`）：若 `page_count == 1`，锁定 page 并转移所有权给目标
3. 文件页缓存（`page_cache_pipe_buf_try_steal`，`fs/splice.c:64`）：需要从 address_space 中移除 page 才能转移
4. `tee()` 使用 `generic_pipe_buf_get()`（`fs/pipe.c:202`）增加引用计数，实现两个管道共享同一 page

```
splice 中的 page 生命周期示例（文件->管道->socket）：

  文件 page cache        pipe_buffer            socket sk_buff
  +---------------+      +----------+           +----------+
  | struct page   |--+-->| *page    |--steal--> | *page    |
  | (refcount=2)  |  |   | offset=0 |           |          |
  +---------------+  |   | len=4096 |           +----------+
  address_space       |   +----------+
  (file mapping)      |
                      +-- splice: try_steal() 后 refcount=1
                          page 从文件 mapping 中移出，归 socket 所有
```

`pipe_buf_operations` 针对不同来源的 page 有不同实现：

| ops 类型 | 来源 | try_steal 行为 |
|----------|------|----------------|
| `anon_pipe_buf_ops` | 匿名 pipe write | 若 refcount==1 则直接 steal |
| `page_cache_pipe_buf_ops` | splice from file | 从 address_space 移除后 steal |
| `nosteal_pipe_buf_ops` | 不可 steal 的 buf | 始终返回 false |

### 2.6 Named Pipe（FIFO）

命名管道（FIFO）与匿名管道共享同一套内核实现（`struct pipe_inode_info`），差异仅在于创建与打开方式：

```
匿名管道：
  pipe(pipefd)
    -> create_pipe_files()
    -> alloc_pipe_info()  <-- 直接分配 pipe_inode_info
    返回两个 fd，共享同一 pipe_inode_info
    仅限有亲缘关系（fork）的进程间通信

命名管道（FIFO）：
  mkfifo("/tmp/myfifo", 0644)
    -> mknod()
    -> 在文件系统中创建 S_IFIFO 特殊 inode
    -> inode->i_pipe = NULL（尚未分配，延迟到 open 时）

  open("/tmp/myfifo", O_RDONLY)  +  open("/tmp/myfifo", O_WRONLY)
    -> fifo_open()  (fs/fifo.c)
    -> 若 inode->i_pipe == NULL: alloc_pipe_info()
    -> 两个独立进程共享同一 inode->i_pipe
```

FIFO 打开时的阻塞语义（`fs/fifo.c`）：

```
O_RDONLY 打开（无 O_NONBLOCK）：
  阻塞，直到另一个进程以 O_WRONLY 打开该 FIFO
  理由：若无写端，读端立即读到 EOF，无实际意义

O_WRONLY 打开（无 O_NONBLOCK）：
  阻塞，直到另一个进程以 O_RDONLY 打开该 FIFO

O_WRONLY 打开（有 O_NONBLOCK，无读端）：
  返回 -ENXIO

O_RDONLY 打开（有 O_NONBLOCK）：
  立即返回，即使无写端（此时 writers==0，读立即得 EOF）
```

FIFO 与 pipe 共享的行为：
- 数据字节顺序（FIFO 语义）
- `PIPE_BUF` 原子写入
- `splice()` 零拷贝
- `fasync`（SIGIO）通知
- `poll`/`epoll` 支持

---

## 3. UNIX Domain Socket

### 3.1 unix_sock 结构体

AF_UNIX socket 的核心结构定义于 `include/net/af_unix.h:36`：

```c
struct unix_sock {
    /* WARNING: sk has to be the first member */
    struct sock       sk;          // 通用 socket（必须在最前，container_of 优化）
    struct unix_address *addr;     // 绑定地址（路径名或抽象名）
    struct path        path;       // 文件系统路径（有名 socket）
    struct mutex       iolock, bindlock; // I/O 锁和 bind 锁
    struct sock       *peer;       // STREAM 模式下的对端 socket
    struct sock       *listener;   // 正在 accept 的监听 socket
    struct unix_vertex *vertex;    // 用于垃圾回收（检测循环 fd 传递）
    spinlock_t         lock;       // 状态保护锁
    struct socket_wq   peer_wq;   // 对端等待队列
    wait_queue_entry_t peer_wake;  // 对端唤醒项
    struct scm_stat    scm_stat;   // SCM 统计（nr_fds, nr_unix_fds）
    int                inq_len;    // 入队数据长度
    bool               recvmsg_inq; // 返回 inq 长度给用户
};
```

`unix_address` 结构体（`include/net/af_unix.h:24`）：

```c
struct unix_address {
    refcount_t refcnt;
    int        len;
    struct sockaddr_un name[];  // 灵活数组，存储 sockaddr_un
};
```

`scm_stat` 用于跟踪挂起的 SCM 辅助数据（`include/net/af_unix.h:30`）：

```c
struct scm_stat {
    atomic_t nr_fds;            // 队列中挂起的 fd 总数
    unsigned long nr_unix_fds;  // 其中 AF_UNIX socket fd 数（GC 需要）
};
```

### 3.2 三种套接字类型对比

```
SOCK_STREAM（面向流）：
  +----------+                     +----------+
  | client   |<--- 双向字节流 ----->| server   |
  | unix_sock|    无消息边界        | unix_sock|
  +----------+    有连接           +----------+
  peer -> server_sk                peer -> client_sk
  
  特性：保证顺序，面向连接，无边界（字节流）
  用途：类似 TCP 的本地 IPC，数据库连接，日志守护进程

SOCK_DGRAM（数据报）：
  +----------+    sendmsg          +----------+
  | sender   |---无连接消息------->| receiver |
  | unix_sock|    有消息边界        | unix_sock|
  +----------+                     +----------+
  
  特性：无连接，保留消息边界，可能丢失（接收缓冲区满时）
  用途：syslog，监控数据上报，广播通知

SOCK_SEQPACKET（有序数据包）：
  +----------+                     +----------+
  | client   |<--- 有序可靠 ------->| server   |
  | unix_sock|    有消息边界        | unix_sock|
  +----------+    有连接           +----------+
  
  特性：STREAM 的连接可靠性 + DGRAM 的消息边界
  用途：systemd socket activation，Android Binder 的底层通信
```

### 3.3 sendmsg() 路径

AF_UNIX STREAM 的发送路径（`net/unix/af_unix.c`）：

```
用户 sendmsg(fd, msg, flags)
  -> sock_sendmsg()
    -> unix_stream_sendmsg()  [SOCK_STREAM]
         |
         +-- scm_send(sock, msg, &scm, false)
         |     解析 msg->msg_control（辅助数据）：
         |       SCM_RIGHTS      -> scm_fp_copy()（复制 fd 列表）
         |       SCM_CREDENTIALS -> scm_check_creds()（验证凭证）
         |
         +-- alloc_skb_with_frags()  分配 skb
         |     skb 结构：
         |       skb->data: 实际数据负载
         |       UNIXCB(skb).fp: 指向 scm_fp_list（若有 SCM_RIGHTS）
         |       UNIXCB(skb).creds: 凭证（若有 SCM_CREDENTIALS）
         |
         +-- copy_from_iter_full()  从用户空间拷贝数据到 skb
         |
         +-- skb_queue_tail(&other->sk_receive_queue, skb)
         |     将 skb 压入接收方的 sk_receive_queue
         |
         +-- other->sk_data_ready(other)  <- 唤醒接收方
               unix_write_space() 或 sock_def_readable()
```

### 3.4 recvmsg() 路径

```
用户 recvmsg(fd, msg, flags)
  -> sock_recvmsg()
    -> unix_stream_recvmsg()  [SOCK_STREAM]
         |
         +-- skb_recv_datagram()
         |     若 sk_receive_queue 为空：
         |       sk_wait_data() 睡眠，等待 sk_data_ready 唤醒
         |     否则：
         |       skb_dequeue(&sk->sk_receive_queue) 取出 skb
         |
         +-- skb_copy_datagram_iter()
         |     从 skb->data 拷贝数据到用户空间 iov_iter
         |
         +-- scm_recv(sock, msg, &scm, flags)
               将 skb 中的辅助数据写入 msg->msg_control：
               SCM_RIGHTS:      将接收到的 file* 安装到接收方 fd 表
               SCM_CREDENTIALS: 将凭证写入 msg_control 缓冲区
```

### 3.5 fd 传递（SCM_RIGHTS）重点机制

SCM_RIGHTS 是 AF_UNIX 最强大的特性之一，允许进程间传递打开的文件描述符。

#### 发送端：scm_fp_copy()

`net/core/scm.c:69`：

```c
static int scm_fp_copy(struct cmsghdr *cmsg, struct scm_fp_list **fplp) {
    int *fdp = (int*)CMSG_DATA(cmsg);  // 从 cmsghdr 提取 fd 数组
    int num = (cmsg->cmsg_len - sizeof(struct cmsghdr)) / sizeof(int);

    if (num > SCM_MAX_FD)   return -EINVAL;  // 最多 253 个 fd

    // 分配 scm_fp_list（如果还没有）
    fpl = kmalloc_obj(struct scm_fp_list, GFP_KERNEL_ACCOUNT);
    fpl->count = 0; fpl->count_unix = 0; fpl->max = SCM_MAX_FD;

    for (i = 0; i < num; i++) {
        file = fget_raw(fd);            // 增加 file 引用计数
        if (io_is_uring_fops(file))     // 禁止传递 io_uring fd
            return -EINVAL;
        if (unix_get_socket(file))
            fpl->count_unix++;          // 统计 AF_UNIX fd（GC 需要）
        fpl->fp[fpl->count++] = file;
    }
    fpl->user = get_uid(current_user()); // 记录用户（用于配额）
}
```

`__scm_send()` 的控制消息处理（`net/core/scm.c:166`）：

```c
int __scm_send(struct socket *sock, struct msghdr *msg, struct scm_cookie *p) {
    for_each_cmsghdr(cmsg, msg) {
        switch (cmsg->cmsg_type) {
        case SCM_RIGHTS:
            // 只有 AF_UNIX socket 才允许传递 fd
            if (ops->family != PF_UNIX)  goto error;
            err = scm_fp_copy(cmsg, &p->fp);
            break;
        case SCM_CREDENTIALS:
            // 验证进程只能声称自己合法的 PID/UID/GID
            err = scm_check_creds(&creds);
            break;
        }
    }
}
```

#### 内核中的 fd 传递原理

```
fd 传递本质：传递的是 struct file 指针，而非整数 fd

发送进程 A                           接收进程 B
  fd=5 -> struct file*                 fd=7 -> 同一 struct file*
  (f_count 由 fget_raw 增加)            (fd_install 安装，f_count 不变)

                  struct file (共享)
                  +---------------+
                  | f_count = 2   |  <- A 发送后仍持有
                  | f_inode = ... |
                  | f_mode = ...  |
                  +---------------+
                        ^
                        |
              scm_fp_list.fp[0] 暂时持有引用
              随 skb UNIX_CB(skb).fp 一起在接收队列中等待
```

#### 接收端：scm_detach_fds()

接收方 `scm_recv()` 调用 `scm_detach_fds()` 将文件安装到接收方进程：

```
scm_detach_fds(msg, &scm) 逻辑：
  for i in 0..fpl->count:
      new_fd = get_unused_fd_flags(O_CLOEXEC ? : 0)
      fd_install(new_fd, fpl->fp[i])  // 安装到接收方 fd 表
      // fpl->fp[i] 的引用计数转移给接收方 fd 表
      // 发送方 fd 已经没有额外引用，接收方独自持有

  // 将 new_fd 数组写入 msg_control（SCM_RIGHTS cmsg）
  put_cmsg(msg, SOL_SOCKET, SCM_RIGHTS, sizeof(int)*n, fds)
```

#### SCM_RIGHTS 垃圾回收（循环引用问题）

AF_UNIX 存在著名的引用循环：

```
问题场景：
  1. 创建 socket 对 (S1, S2)
  2. 进程 A 通过 S1 向 S2 发送 S1 的 fd（自我传递）
  3. 进程 A 关闭自己持有的 S1 fd

  结果：
    S1 被 S2 的接收队列中的 skb 所持有（scm_fp_list.fp[0] = S1）
    S2 的 sk_receive_queue 有待读取的 skb
    进程没有任何人持有 S1/S2 的 fd
    -> 但 S1 和 S2 互相（间接）持有对方的引用
    -> 正常引用计数无法回收 -> 内存泄漏

解决方案：unix_gc()（net/unix/garbage.c）
  定期运行的标记-清除 GC：
  1. 标记阶段：
     遍历所有 AF_UNIX socket（unix_all_sockets）
     对每个 socket 的接收队列中 skb 携带的 fp_list，
     递减对应 socket 的"外部引用计数"
  2. 清除阶段：
     若某个 socket 的外部引用计数降为 0，说明只被循环持有
     -> 强制关闭该 socket，释放 skb，触发连锁清理

  unix_sock.vertex 和 scm_fp_list.edges 构成引用图
  (include/net/af_unix.h:44 引用 struct unix_vertex)
```

### 3.6 凭证传递（SCM_CREDENTIALS）

SCM_CREDENTIALS 允许进程向对方证明自己的 PID/UID/GID，内核验证保证不可伪造：

`net/core/scm.c:49`，`scm_check_creds()`：

```c
static __inline__ int scm_check_creds(struct ucred *creds) {
    const struct cred *cred = current_cred();
    // 进程只能声称自己的 TGID（PID）
    if (creds->pid != task_tgid_vnr(current) && !CAP_SYS_ADMIN)
        return -EPERM;
    // 只能声称自己的 real/effective/saved UID
    if (!uid 是 real/euid/suid 之一 && !CAP_SETUID)
        return -EPERM;
    // 同理 GID
    return 0;
}
```

应用场景：
- **systemd socket 激活**：服务通过 `SO_PEERCRED` 或 `SCM_CREDENTIALS` 向 systemd 证明身份
- **D-Bus 总线**：验证客户端进程身份，实施访问控制策略
- **polkit**：特权分离，验证请求方的用户身份

### 3.7 Abstract Namespace（抽象命名空间）

Linux 扩展 UNIX socket 地址空间，支持不绑定文件系统的"抽象地址"：

```
普通路径名（filesystem-based）：
  struct sockaddr_un { .sun_path = "/var/run/app.sock" }
  -> 在文件系统中创建 socket inode（需要 unlink 清理）
  -> 受文件系统权限控制
  -> 若进程崩溃，socket 文件残留

抽象地址（abstract namespace）：
  struct sockaddr_un { .sun_path[0] = '\0', "app.sock" }
  -> sun_path[0] = '\0'，后续字节为实际名称
  -> 不在文件系统中，进程退出后自动消失
  -> 不受文件权限限制（任意进程均可 connect）
  -> 必须通过 SCM_CREDENTIALS 等方式自行验证对端身份

内核实现区别（net/unix/af_unix.c）：
  有名 socket 地址哈希：
    hash = d_backing_inode(path.dentry)->i_ino ^ dev
    存入 unix_socket_table（基于 inode）
  抽象地址哈希：
    hash = hash_bytes(sun_path+1, len-1, 0)
    存入 bsd_socket_buckets[hash % (UNIX_HASH_SIZE/2)]（独立哈希表）
```

---

## 4. System V IPC

### 4.1 公共权限头：kern_ipc_perm

所有 System V IPC 对象共享同一个权限头，定义于 `include/linux/ipc.h:12`：

```c
struct kern_ipc_perm {
    spinlock_t  lock;       // 保护本对象的自旋锁
    bool        deleted;    // 标记为已删除（IPC_RMID 后设置，RCU 安全删除）
    int         id;         // 内核内部 ID（idr 分配的整数索引）
    key_t       key;        // 用户可见的 IPC key（IPC_PRIVATE 或 ftok 生成）
    kuid_t      uid;        // 当前所有者 UID（可通过 IPC_SET 修改）
    kgid_t      gid;        // 当前所有者 GID
    kuid_t      cuid;       // 创建时的 UID（不可修改）
    kgid_t      cgid;       // 创建时的 GID（不可修改）
    umode_t     mode;       // 访问权限（9位 rwx，无执行位含义）
    unsigned long seq;      // 序号（防止 ID 回绕导致的旧 ID 混淆新对象）
    void        *security;  // LSM 安全标签（SELinux/AppArmor）
    struct rhash_head khtnode; // rhashtable 节点（按 key 快速查找）
    struct rcu_head rcu;    // RCU 释放头（ipc_rcu_free）
    refcount_t  refcount;   // 引用计数
} ____cacheline_aligned_in_smp __randomize_layout;
```

`kern_ipc_perm` 必须是所有 SysV IPC 对象的第一个字段，通过 `container_of` 模式由通用代码访问具体子类型：

```c
// ipc/sem.c
struct sem_array {
    struct kern_ipc_perm sem_perm;   // <- 必须在最前
    // ...
};
// 通过通用代码找到 sem_array：
struct kern_ipc_perm *ipcp = ipc_obtain_object_idr(&sem_ids(ns), semid);
struct sem_array *sma = container_of(ipcp, struct sem_array, sem_perm);
```

### 4.2 ipc_ids 的双重查找结构

`include/linux/ipc_namespace.h:18`，`ipc_ids` 同时维护两种查找结构：

```
                     ipc_ids
                  +------------------+
                  | in_use = 5       |
                  | seq = 42         |
                  | rwsem            |  <- 保护以下两个数据结构
                  |                  |
                  | ipcs_idr         |  IDR 基数树
                  |  0 -> sem_array_A|  O(log n)，按整数 ID 查找
                  |  1 -> sem_array_B|  用途：semop(semid) 中的 semid 查找
                  |  ...             |
                  |                  |
                  | key_ht           |  rhashtable
                  |  0x1234 -> A     |  O(1) 平均，按 key_t 查找
                  |  0xABCD -> B     |  用途：semget(key) 中判断是否已存在
                  +------------------+
```

### 4.3 信号量（Semaphore）

#### 核心数据结构层次

```
ipc_namespace
  └── sem_ids (ipc_ids)
        └── sem_array  (一次 semget 创建的整个信号量集合)
              ├── kern_ipc_perm sem_perm   (权限/锁/key/ID)
              ├── pending_alter            (等待修改的队列)
              ├── pending_const            (等待零值测试的队列)
              ├── sem_nsems                (集合中信号量数量)
              └── sems[]                   (实际信号量数组)
                    └── struct sem         (单个信号量)
                          ├── semval       (当前值，P/V 操作的对象)
                          ├── sempid       (最后修改者 PID)
                          ├── lock         (细粒度自旋锁)
                          ├── pending_alter (等待修改该信号量的 sem_queue)
                          └── pending_const (等待零值测试的 sem_queue)
```

`ipc/sem.c:94`，单个信号量：

```c
struct sem {
    int  semval;
    struct pid *sempid;
    spinlock_t  lock;
    struct list_head pending_alter;
    struct list_head pending_const;
    time64_t sem_otime;
} ____cacheline_aligned_in_smp;
```

`ipc/sem.c:113`，信号量数组：

```c
struct sem_array {
    struct kern_ipc_perm sem_perm;
    time64_t             sem_ctime;
    struct list_head     pending_alter;
    struct list_head     pending_const;
    struct list_head     list_id;        // 所有 undo 请求
    int                  sem_nsems;
    int                  complex_count;  // 待处理的复合操作数量
    unsigned int         use_global_lock; // >0: 需要全局锁
    struct sem           sems[];          // 灵活数组：实际信号量
} __randomize_layout;
```

#### P/V 操作：semop() 完整流程

```
semop(semid, sops, nsops) 完整调用链：

  SYSCALL_DEFINE3(semop)
    -> do_semtimedop(semid, tsops, nsops, NULL)
          |
          +-- ipc_obtain_object_check()  <- RCU 保护，通过 semid 找 sem_array
          |
          +-- 简单操作判断（单个操作，非 IPC_NOWAIT）：
          |     if (nsops == 1 && !dupsop && !sma->complex_count)
          |         使用 sem->lock（细粒度锁，仅锁单个 sem）
          |     else
          |         使用 sma->sem_perm.lock（全局数组锁）
          |
          +-- perform_atomic_semop() 尝试原子执行所有操作：
          |     for each op in sops[]:
          |         new_val = sems[op.sem_num].semval + op.sem_op
          |         if new_val < 0:   return -EAGAIN  (P 操作，值不足)
          |         if new_val > SEMVMX: return -ERANGE
          |         if new_val == 0 && 有等待零值者: 标记需唤醒
          |     所有 op 可执行 -> 一次性提交所有修改
          |
          +-- 若 perform_atomic_semop 成功：
          |     update_queue(sma, op.sem_num)  <- 检查是否满足等待者
          |     wake_up_sem_queue_prepare()    <- 收集需唤醒的任务
          |     释放锁
          |     wake_up_q()                   <- 在锁外执行唤醒（减少持锁时间）
          |
          +-- 若 perform_atomic_semop 失败（需阻塞）：
                sem_queue 入列（pending_alter 或 pending_const）
                schedule()  睡眠
                唤醒后检查 queue.status（由 update_queue 设置）
```

**锁优化策略**（`ipc/sem.c` 注释 `sem.c:44`）：

```
简单操作（nsops==1，非复合）：
  使用 sem->lock（每个信号量独立的自旋锁）
  好处：不同 sem_num 的操作可并发执行，实现 SMP 扩展性

复杂操作（多个 sem_num 同时操作，或有 complex_count > 0）：
  升级为全局 sem_array 锁（sem_perm.lock）
  use_global_lock 变量记录当前是否需要全局锁
  使用 hysteresis（USE_GLOBAL_LOCK_HYSTERESIS=10）避免频繁切换锁模式
```

#### SETVAL / GETVAL 操作

```
semctl(semid, semnum, SETVAL, val)：
  1. sem_obtain_object_check(ns, semid)  获取 sem_array
  2. sem_lock(sma, NULL, -1)            获取全局或细粒度锁
  3. sma->sems[semnum].semval = val
  4. sma->sems[semnum].sempid = task_tgid_vnr(current)
  5. sma->sem_ctime = ktime_get_real_seconds()
  6. update_queue(sma, semnum, &wake_q)  <- 检查是否有操作现在可以满足
  7. sem_unlock(sma, -1)
  8. wake_up_q(&wake_q)                 <- 在锁外执行唤醒

semctl(semid, semnum, GETVAL)：
  1. sem_obtain_object(ns, semid)  获取 sem_array（RCU 读锁，更快）
  2. 检查 kern_ipc_perm.mode 访问权限
  3. return sma->sems[semnum].semval   <- 直接读取值
  注：GETVAL 不需要锁，RCU 保护 sem_array 不被释放即可
```

#### SEM_UNDO 机制

`ipc/sem.c:146`：

```c
struct sem_undo {
    struct list_head list_proc;   // 进程的 undo 链表（RCU 保护）
    struct rcu_head  rcu;
    struct sem_undo_list *ulp;    // 反向指向 undo_list（CLONE_SYSVSEM 线程共享）
    struct list_head list_id;     // sem_array 上的 undo 链表
    int              semid;
    short            semadj[];    // 灵活数组：每个 sem 一个调整量
};
```

```
SEM_UNDO 工作原理：

  semop(semid, {sem_num=0, sem_op=-2, SEM_UNDO})
    执行：sems[0].semval -= 2
    记录：semadj[0] += 2  (逆向操作：退出时需 +2 还原)

  进程正常退出或崩溃 -> exit_sem() (ipc/sem.c)：
    遍历所有 sem_undo：
      for each semadj[i] != 0:
          new_val = clamp(sems[i].semval + semadj[i], 0, SEMVMX)
          sems[i].semval = new_val
          update_queue(sma, i)   <- 唤醒可能被满足的等待者

  CLONE_SYSVSEM：父子进程共享 sem_undo_list（sem_undo_list.refcnt > 1）
  sem_undo_list 通过 refcount 安全共享
```

### 4.4 共享内存（Shared Memory）

#### shmid_kernel 结构

`ipc/shm.c:54`：

```c
struct shmid_kernel {
    struct kern_ipc_perm shm_perm;    // 公共头（必须在最前）
    struct file         *shm_file;    // 底层 tmpfs 文件（实际数据存储）
    unsigned long        shm_nattch;  // 当前 attach 数（shmat 调用次数）
    unsigned long        shm_segsz;   // 段大小（字节，创建时指定）
    time64_t             shm_atim;    // 最后 shmat 时间
    time64_t             shm_dtim;    // 最后 shmdt 时间
    time64_t             shm_ctim;    // 最后 shmctl 修改时间
    struct pid          *shm_cprid;   // 创建者进程的 PID struct
    struct pid          *shm_lprid;   // 最后操作者的 PID struct
    struct ucounts      *mlock_ucounts;
    struct task_struct  *shm_creator; // 创建者 task（用于 creator 链表管理）
    struct list_head     shm_clist;   // 链入创建者的 mm_struct->context.shm_clist
    struct ipc_namespace *ns;
} __randomize_layout;
```

**设计要点**：SysV 共享内存以 tmpfs 文件作为底层存储（`shm_file`），将共享内存的 page 生命周期绑定到 VFS 文件系统机制，复用 tmpfs 的页缓存管理、swap-out 支持和大页支持。

#### shmat() 与 VMA 映射全流程

```
shmget(key, size, IPC_CREAT | 0666)
  -> newseg()  (ipc/shm.c:102)
       -> shmem_kernel_file_setup("SYSV%08x", size, flags)
            在 tmpfs 上创建匿名文件（名称包含 IPC key，仅用于调试）
            -> shmem_file_setup() -> alloc_file_pseudo()
       -> shp->shm_file = file  <- 存储 tmpfs 文件引用

shmat(shmid, addr_hint, shmflg)
  -> do_shmat()  (ipc/shm.c)
       -> shm_obtain_object_check(ns, shmid)  <- 找到 shmid_kernel
       -> shm_file_data 分配（描述一次 attach）：
            struct shm_file_data {
                int id;                  // shmid
                struct ipc_namespace *ns;
                struct file *file;       // 指向 tmpfs 文件
                const struct vm_operations_struct *vm_ops;
            };
       -> do_mmap(shm_file, addr, size, prot, flags, 0)
            在进程地址空间分配 VMA：
              vm_area_struct.vm_file = shm_file  <- 关键：VMA 指向 tmpfs 文件
              vm_area_struct.vm_ops  = &shm_vm_ops
       -> shm_open(vma)  <- vm_ops->open，shm_nattch++
       -> 返回 VMA 起始虚拟地址

首次内存访问（缺页故障）：
  进程访问 shmat 返回的地址
    -> handle_mm_fault()
      -> do_fault()          <- VMA 是文件映射
        -> shm_vm_ops.fault() = shm_fault()
          -> shmem_fault()   <- tmpfs 的缺页处理
            -> shmem_get_folio()  从 tmpfs page cache 分配/查找页
            -> 建立页表映射（两个进程的 PTE 都指向同一物理页）
```

```
共享内存 VMA 布局图：

  进程 A 虚拟地址空间        tmpfs page cache       进程 B 虚拟地址空间
  +------------------+                              +------------------+
  | VMA              |      +------------------+    | VMA              |
  | [0x7f00, 0x7f01) |      |  struct folio    |    | [0x7e00, 0x7e01) |
  | vm_file = shm_file|     |  (共享物理内存)  |    | vm_file = shm_file|
  +------------------+      +------------------+    +------------------+
         |                    ^              ^              |
         |       PTE(A)───────┘              └─────PTE(B)  |
         +------> 虚拟地址 A ──→ 物理页 <── 虚拟地址 B <----+
                              (零拷贝共享)
```

#### shmdt() 解除映射

```
shmdt(addr)
  -> do_munmap(mm, addr, size)
       -> unmap_vmas()         <- 清除页表映射
       -> vm_ops->close()      <- 即 shm_close()
            shm_nattch--
            if (shm_nattch == 0 && SHM_DEST 已设置)
                shm_destroy(ns, shp)
                    -> vfs_unlink(shm_file)  <- 删除 tmpfs 文件
                    -> 所有 page 引用释放，内存归还伙伴系统
```

### 4.5 消息队列（Message Queue）

#### msg_queue 结构

`ipc/msg.c:49`：

```c
struct msg_queue {
    struct kern_ipc_perm q_perm;
    time64_t             q_stime;
    time64_t             q_rtime;
    time64_t             q_ctime;
    unsigned long        q_cbytes;      // 当前队列字节总量
    unsigned long        q_qnum;        // 当前消息数量
    unsigned long        q_qbytes;      // 队列字节上限（MSGMNB，默认 16384）
    struct pid          *q_lspid;
    struct pid          *q_lrpid;
    struct list_head     q_messages;    // 消息链表（msg_msg 节点）
    struct list_head     q_receivers;   // 睡眠的接收者（msg_receiver）
    struct list_head     q_senders;     // 睡眠的发送者（msg_sender）
} __randomize_layout;
```

#### msgsnd() 流程

```
msgsnd(msqid, msgp, msgsz, msgflg)
  -> do_msgsnd(msqid, mtype, mtext, msgsz, msgflg)
       |
       +-- msq_obtain_object_check(ns, msqid)  <- 获取 msg_queue
       +-- ipc_lock_object(&msq->q_perm)       <- 加锁
       |
       +-- 容量检查：
       |     while (q_cbytes + msgsz > q_qbytes || q_qnum >= MSGMNB) {
       |         if (IPC_NOWAIT)  return -EAGAIN
       |         msg_sender 入 q_senders，schedule() 睡眠
       |         被 msgrcv() 中 ss_wakeup() 唤醒
       |     }
       |
       +-- load_msg(mtext, msgsz)  <- 从用户空间复制消息
       |     分配 msg_msg 结构：
       |       struct msg_msg {
       |           struct list_head m_list;   // 链表节点
       |           long m_type;               // 消息类型（用于接收时过滤）
       |           size_t m_ts;               // 消息大小
       |           struct msg_msgseg *next;   // 超大消息的链式存储
       |       };
       |     若 msgsz <= DATALEN_MSG (PAGE_SIZE - sizeof(msg_msg)):
       |         数据直接存在 msg_msg 后面
       |     否则：
       |         链接多个 msg_msgseg 分页存储
       |
       +-- pipelined_send(msq, msg, &wake_q)：
       |     检查 q_receivers 中是否有匹配的等待接收者
       |     若有：直接将 msg 传给接收者（跳过队列），唤醒
       |     若无：list_add_tail(&msg->m_list, &msq->q_messages)
       |
       +-- q_cbytes += msgsz; q_qnum++
       +-- ipc_unlock_object()
       +-- wake_up_q(&wake_q)  <- 锁外唤醒
```

#### msgrcv() 与类型匹配

`ipc/msg.c:94`，搜索模式常量：

```c
#define SEARCH_ANY      1   // msgtyp == 0：取第一条消息
#define SEARCH_EQUAL    2   // msgtyp > 0：取 m_type == msgtyp 的第一条
#define SEARCH_NOTEQUAL 3   // msgtyp < 0 且 MSG_EXCEPT：取 m_type != |msgtyp| 的第一条
#define SEARCH_LESSEQUAL 4  // msgtyp < 0：取 m_type <= |msgtyp| 的最小类型第一条
#define SEARCH_NUMBER   5   // msgtyp > 0 且 MSG_COPY：按位置而非类型查找（非删除）
```

```
msgrcv() 类型匹配示意图：

  队列（先进先出）：
  [type=1,"A"] -> [type=3,"B"] -> [type=2,"C"] -> [type=1,"D"]

  msgrcv(msgtyp=0)  SEARCH_ANY      -> 取 [type=1, "A"]（队列头）
  msgrcv(msgtyp=2)  SEARCH_EQUAL    -> 取 [type=2, "C"]（精确匹配）
  msgrcv(msgtyp=-3) SEARCH_LESSEQUAL-> 取 [type=1, "A"]（<=3 中最小类型1的第一条）
  msgrcv(msgtyp=3, MSG_EXCEPT)       -> 取 [type=1, "A"]（类型 != 3 的第一条）

do_msgrcv() 流程：
  1. find_msg(msq, msgtyp, mode)  遍历 q_messages 按规则查找
  2. 若找到：
       store_msg(mtext, msg, msgsz)  <- 拷贝到用户空间
       list_del(&msg->m_list)
       q_cbytes -= msg->m_ts; q_qnum--
       ss_wakeup(msq)  <- 唤醒睡眠的发送者
  3. 若未找到：
       if (IPC_NOWAIT)  return -ENOMSG
       msg_receiver 入 q_receivers，schedule() 睡眠
       由下次 msgsnd() 中 pipelined_send() 直接唤醒
```

---

## 5. POSIX IPC

### 5.1 POSIX 共享内存：shm_open() + mmap()

POSIX 共享内存基于 tmpfs 实现，通过挂载在 `/dev/shm` 的 tmpfs 提供命名访问：

```
shm_open("/myshm", O_CREAT | O_RDWR, 0666)
  -> sys_open()
       -> 在 /dev/shm（tmpfs 挂载点）下创建/打开文件
       -> 返回普通文件描述符（VFS 文件，非特殊对象）

ftruncate(fd, 4096 * 1024)  <- 设置共享内存大小（tmpfs 文件截断）

mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)
  -> do_mmap()
       -> shmem_mmap()  <- tmpfs 文件的 mmap 操作
       -> 建立 VMA，后续缺页通过 shmem_fault() 处理

shm_unlink("/myshm")  <- 删除 /dev/shm 中的目录项（不立即释放内存）
                         当所有 fd 和 mmap 都关闭后内存才真正释放
```

#### SysV shm vs POSIX shm 对比

```
+-------------------------------+----------------------------------+
|       System V shmget         |        POSIX shm_open            |
+-------------------------------+----------------------------------+
| shmget(key, size, flags)      | shm_open(name, flags, mode)      |
| shmat(id, addr, flags) -> ptr | mmap(NULL, size, ..., fd, 0)     |
| shmdt(ptr)                    | munmap(ptr, size)                |
| shmctl(id, IPC_RMID, NULL)    | shm_unlink(name)                 |
+-------------------------------+----------------------------------+
| 整数 key（ftok 或 IPC_PRIVATE）| 路径名（/name，限制 NAME_MAX）   |
| 内核管理对象（ipc_ids IDR树）   | 普通文件描述符（fd）             |
| 需 IPC_RMID 显式删除           | unlink 后最后一个引用关闭时删除  |
| 不支持密封                     | 不直接支持（需用 memfd）         |
| /proc/sysvipc/shm 可见        | /dev/shm/name 可见（ls 可见）    |
| 与 IPC namespace 关联         | 与 mount namespace 关联          |
+-------------------------------+----------------------------------+
```

### 5.2 POSIX 信号量

**有名 POSIX 信号量**（`sem_open()`）：

```
sem_open("/mysem", O_CREAT, 0666, 1)  <- 初始值 1
  -> 在 POSIX mqueue 文件系统或 tmpfs 下创建命名对象
  -> 返回 sem_t*（指向内存映射对象）

sem_wait(sem)    P 操作：原子减 1，若结果 < 0 则阻塞（futex wait）
sem_post(sem)    V 操作：原子加 1，唤醒等待者（futex wake）
sem_close(sem)   关闭（减少进程对该信号量的引用，不删除）
sem_unlink(name) 删除（最后一个关闭引用时释放资源）
```

**无名 POSIX 信号量**（`sem_init()`）：

```
无名信号量存放在用户指定内存地址（通常在 MAP_SHARED 共享内存中）：

sem_t sem;
sem_init(&sem, pshared=1, value=1)
  // pshared=1 表示进程间共享（需放在共享内存中）
  // pshared=0 表示线程间共享（可放在栈/堆上）

内部实现（glibc + futex）：
  sem_t 实际是一个 32 位整数（value 存储在低 31 位）
  sem_wait：
    if (atomic_decrement_if_positive(&sem->count))
        return;  // 无争用：纯用户空间，零系统调用
    syscall(futex, FUTEX_WAIT, ...)  // 有争用：陷入内核等待
  sem_post：
    atomic_increment(&sem->count)
    if (有等待者)
        syscall(futex, FUTEX_WAKE, 1)  // 唤醒一个等待者
```

### 5.3 POSIX 消息队列：mq_open()

#### mqueue_inode_info 结构

`ipc/mqueue.c:133`：

```c
struct mqueue_inode_info {
    spinlock_t lock;
    struct inode vfs_inode;           // 嵌入 VFS inode（通过 MQUEUE_I 宏反推）
    wait_queue_head_t wait_q;

    struct rb_root msg_tree;          // 按优先级排序的红黑树（根节点）
    struct rb_node *msg_tree_rightmost; // 指向最高优先级节点（O(1) 获取）
    struct posix_msg_tree_node *node_cache; // 单节点分配缓存（减少 kmalloc 次数）
    struct mq_attr attr;              // 队列属性（maxmsg, msgsize, curmsgs）

    struct sigevent notify;           // 通知方式（SIGEV_SIGNAL/THREAD/NONE）
    struct pid     *notify_owner;     // 注册了通知的进程 PID
    u32             notify_self_exec_id;
    struct user_namespace *notify_user_ns;
    struct ucounts *ucounts;          // 用于用户配额统计
    struct sock    *notify_sock;      // SIGEV_THREAD_ID 的 netlink socket
    struct sk_buff *notify_cookie;    // 通知 cookie

    struct ext_wait_queue e_wait_q[2]; // [SEND]=发送等待, [RECV]=接收等待
    unsigned long qsize;              // 队列总字节大小
};
```

#### 优先级红黑树设计

```
mqueue 的消息存储：

  msg_tree (rb_root)
        |
        +-- posix_msg_tree_node {priority=10}   <-- 最高优先级（rightmost）
        |         msg_list: msg_A -> msg_B        同优先级 FIFO
        |
        +-- posix_msg_tree_node {priority=5}
        |         msg_list: msg_C
        |
        +-- posix_msg_tree_node {priority=1}    <-- 最低优先级
                  msg_list: msg_D -> msg_E

  msg_tree_rightmost -> {priority=10} 节点
  mq_receive 直接取 rightmost 的 msg_list.front -> O(1)

  msg_insert() 流程（ipc/mqueue.c:190）：
    1. 遍历红黑树找同优先级节点
    2. 若找到：list_add_tail 到该节点的 msg_list（FIFO）
    3. 若未找到：
       a. 从 node_cache 取（或 kmalloc）posix_msg_tree_node
       b. rb_insert_color() 维护红黑树平衡
       c. 若新节点是最右节点：更新 msg_tree_rightmost
```

#### mq_send() / mq_receive() 实现

```
mq_send(mqd, msg_ptr, msg_len, msg_prio)
  -> do_mq_timedsend()
       spin_lock(&info->lock)
       if (info->attr.mq_curmsgs == info->attr.mq_maxmsg) {
           // 队列满：加入发送等待队列
           wait.task = current; wait.state = STATE_NONE;
           list_add(&wait.list, &info->e_wait_q[SEND].list)
           spin_unlock(&info->lock)
           schedule_hrtimeout(&timeout)  // 睡眠等待
           // 唤醒后重新检查
       }
       load_msg(msg_ptr, msg_len)     // 从用户空间复制消息内容
       msg_insert(msg, info)          // 按优先级插入红黑树
       info->attr.mq_curmsgs++
       // 唤醒等待接收者
       receiver = wq_get_first_waiter(&e_wait_q[RECV])
       if (receiver) {
           receiver->msg = msg
           wake_q_add_safe(&wake_q, receiver->task)
       }
       spin_unlock(&info->lock)
       wake_up_q(&wake_q)  // 锁外唤醒（MQ_BARRIER 保证内存序）

mq_receive(mqd, msg_ptr, msg_len, msg_prio)
  -> do_mq_timedreceive()
       spin_lock(&info->lock)
       if (info->attr.mq_curmsgs == 0) {
           // 队列空：加入接收等待队列，睡眠
           // ...
       }
       msg = msg_get(info)            // 从 rightmost 节点取最高优先级消息 O(1)
       info->attr.mq_curmsgs--
       // 唤醒等待发送者
       // ...
       spin_unlock(&info->lock)
       store_msg(msg_ptr, msg, msg_len)  // 复制到用户空间
```

---

## 6. memfd（内存文件描述符）

### 6.1 memfd_create() 实现

`memfd_create(2)` 创建一个匿名内存文件，不与任何路径名绑定，通过 fd 访问：

```
memfd_create("name", flags)  (mm/memfd.c)

  sys_memfd_create()
    |
    +-- check_sysctl_memfd_noexec(&flags)
    |     检查 vm.memfd_noexec sysctl：
    |       0: 允许可执行 memfd
    |       1: 默认 MFD_NOEXEC_SEAL（软性要求）
    |       2: 强制 MFD_NOEXEC_SEAL（-EACCES 若未设置）
    |
    +-- 若 MFD_HUGETLB：
    |     hugetlb_file_setup(name, size, ...)  <- 大页 tmpfs 文件
    |   否则：
    |     shmem_file_setup(name, 0, VM_NORESERVE)
    |       在 tmpfs 创建匿名 inode 和文件
    |       inode->i_mapping 作为数据存储（page cache）
    |
    +-- 设置初始密封：
    |     SHMEM_I(inode)->seals = 0（无密封，允许所有操作）
    |     若 MFD_ALLOW_SEALING：不额外设置（0 即允许添加密封）
    |     若 MFD_NOEXEC_SEAL：调用 memfd_add_seals(F_SEAL_EXEC)
    |     若 MFD_EXEC：清除隐式 exec 密封
    |
    +-- fd_install(fd, file)  <- 安装到进程 fd 表，返回 fd
```

文件命名（`mm/memfd.c:338`）：

```c
#define MFD_NAME_PREFIX "memfd:"
// 创建的文件在 /proc/PID/fd/ 下显示为 "memfd:name (deleted)"
// name 参数最大长度 = NAME_MAX - strlen("memfd:") = 255 - 6 = 249 字节
```

### 6.2 密封机制（F_SEAL_*）详解

密封通过 `fcntl(fd, F_ADD_SEALS, seals)` 添加，**只增不减**（单调性），多方共享时任一方添加的密封对所有人生效：

`mm/memfd.c:223`，完整密封标志集：

```c
#define F_ALL_SEALS (F_SEAL_SEAL          // 防止添加更多密封（"密封密封本身"）
                   | F_SEAL_EXEC          // 防止修改执行位（隐含 W^X：exec 时加 SHRINK+GROW+WRITE）
                   | F_SEAL_SHRINK        // 防止缩小文件（write + ftruncate(小于当前大小)）
                   | F_SEAL_GROW          // 防止增大文件（write 超出当前大小 + ftruncate(大于)）
                   | F_SEAL_WRITE         // 防止写入（write 系统调用 + 已有 MAP_SHARED|PROT_WRITE mmap）
                   | F_SEAL_FUTURE_WRITE) // 防止将来 MAP_SHARED|PROT_WRITE mmap（已有的不受影响）
```

`memfd_add_seals()` 核心逻辑（`mm/memfd.c:230`）：

```
F_ADD_SEALS 完整流程：

  验证前提：
    file->f_mode & FMODE_WRITE  必须有写权限
    seals & ~F_ALL_SEALS == 0   不能包含未知 seal 位

  若已有 F_SEAL_SEAL：
    return -EPERM  <- "密封已被密封，拒绝添加任何新密封"

  若添加 F_SEAL_WRITE（禁止写入）：
    1. mapping_deny_writable(file->f_mapping)
          标记 mapping 为不可写，此后 write() 返回 -EPERM
    2. memfd_wait_for_pins(mapping)
          等待所有通过 get_user_pages() 固定（pin）的页被释放：
          - 遍历 page cache 的 XArray，标记有额外引用的 folio
          - 最多重试 LAST_SCAN=4 次，指数退避（约 150ms）
          - 超时仍有 pin：mapping_allow_writable() 恢复并返回 -EBUSY
    3. 成功：写密封生效，所有 MAP_SHARED|PROT_WRITE 映射立即失效

  若添加 F_SEAL_EXEC（mm/memfd.c:301）：
    if (inode->i_mode & 0111)  <- 文件当前有执行位
        seals |= SHRINK | GROW | WRITE | FUTURE_WRITE  <- 隐含添加强保护

  最终：*file_seals |= seals  <- 原子 OR，不可逆
```

密封在 mmap 时的检查（`mm/memfd.c:397`，`memfd_check_seals_mmap()`）：

```c
// 在 mmap() 系统调用中调用，检查 VMA 权限是否与密封冲突
int memfd_check_seals_mmap(struct file *file, vm_flags_t *vm_flags_ptr) {
    if (is_write_sealed(seals)) {  // F_SEAL_WRITE 或 F_SEAL_FUTURE_WRITE
        // MAP_SHARED + PROT_WRITE 的新 mmap 请求被拒绝
        if ((*vm_flags_ptr & VM_SHARED) && (*vm_flags_ptr & VM_WRITE))
            return -EPERM;
        // 即使当前是只读映射，也清除 VM_MAYWRITE
        // 防止将来通过 mprotect() 升级为可写
        *vm_flags_ptr &= ~VM_MAYWRITE;
    }
    // F_SEAL_EXEC: 禁止设置 VM_EXEC
    // ...
}
```

### 6.3 典型使用模式

```
场景1：父子进程共享只读数据

  父进程：
    fd = memfd_create("config", MFD_ALLOW_SEALING)
    write(fd, config_data, size)      // 写入配置数据
    fcntl(fd, F_ADD_SEALS, F_SEAL_WRITE | F_SEAL_GROW | F_SEAL_SHRINK)
    // 密封后，内容不可再修改
    fork()  // 子进程继承 fd

  子进程：
    ptr = mmap(NULL, size, PROT_READ, MAP_SHARED, fd, 0)
    // 只能读取，无法绕过密封写入
    // 即使子进程尝试 fcntl(fd, F_ADD_SEALS, 0) 也无法移除密封

场景2：与 DMA-BUF 配合（GPU 驱动共享内存）

  fd = memfd_create("gpu_buf", MFD_ALLOW_SEALING | MFD_HUGETLB)
  ftruncate(fd, GPU_BUFFER_SIZE)
  // F_SEAL_SHRINK 防止 DMA 传输期间缓冲区被截断
  fcntl(fd, F_ADD_SEALS, F_SEAL_SHRINK)
  // 将 fd 通过 ioctl 传递给 GPU 驱动，驱动 DMA map 该内存
  ioctl(gpu_fd, GPU_MAP_DMABUF, fd)
```

### 6.4 memfd 与 DMA-BUF 关系

```
DMA-BUF 框架（drivers/dma-buf/）使用 memfd 作为基础：

  CPU 进程                              GPU/媒体驱动
  +---------------------+             +---------------------+
  | fd = memfd_create() |             |                     |
  | ftruncate(fd, size) |             |                     |
  | cpu_ptr = mmap(fd)  |             |                     |
  | 写入初始数据         |             |                     |
  |                     |             |                     |
  | dma_fd = ioctl(     |-----------> | dma_buf_attach()    |
  |   /dev/dri/card0,   |             | dma_buf_map()       |
  |   DRM_IOCTL_PRIME..)| dma_fd      | 建立 IOMMU 映射     |
  +---------------------+             +---------------------+
         |                                    |
         +----------- 同一批物理页 -----------+
               CPU 通过 mmap() 访问（MMU）
               GPU 通过 DMA 访问（IOMMU）

memfd_alloc_folio()（mm/memfd.c:67）：
  DMA 驱动需要在 memfd 的 page cache 中分配页时调用此函数
  支持 hugetlb 大页（DMA 需要连续内存时使用）
  F_SEAL_SHRINK 保护 DMA 期间内存不被截断
```

---

## 7. eventfd

### 7.1 eventfd_ctx 结构体

定义于 `fs/eventfd.c:30`：

```c
struct eventfd_ctx {
    struct kref          kref;   // 内核引用计数（内核内部路径使用）
    wait_queue_head_t    wqh;    // 等待队列 + 内嵌自旋锁（读/写/epoll 共用）
    __u64                count;  // 64 位无符号计数器（核心语义）
    unsigned int         flags;  // EFD_SEMAPHORE | EFD_CLOEXEC | EFD_NONBLOCK
    int                  id;     // /proc/PID/fdinfo 显示的唯一 ID（IDA 分配）
};
```

### 7.2 计数器语义与两种模式

```
普通模式（无 EFD_SEMAPHORE）：
  write(fd, &n, 8)  -> count += n
                       若 count 将超过 ULLONG_MAX-1：阻塞（或 -EAGAIN）
  read(fd, &v, 8)   -> v = count（读取全部）, count = 0（原子清零）

信号量模式（EFD_SEMAPHORE）：
  write(fd, &n, 8)  -> count += n（每次 write 增加 n 个"令牌"）
  read(fd, &v, 8)   -> v = 1（每次只消费一个令牌）, count -= 1

  信号量模式类似 POSIX sem_post/sem_wait：
    write 相当于 sem_post（可以一次 post 多个）
    read  相当于 sem_wait（每次 wait 消费 1 个）
```

`eventfd_ctx_do_read()`（`fs/eventfd.c:176`）：

```c
void eventfd_ctx_do_read(struct eventfd_ctx *ctx, __u64 *cnt) {
    lockdep_assert_held(&ctx->wqh.lock);
    *cnt = ((ctx->flags & EFD_SEMAPHORE) && ctx->count) ? 1 : ctx->count;
    ctx->count -= *cnt;
}
```

### 7.3 read/write/signal 实现

**eventfd_read**（`fs/eventfd.c:214`）：

```c
static ssize_t eventfd_read(struct kiocb *iocb, struct iov_iter *to) {
    struct eventfd_ctx *ctx = iocb->ki_filp->private_data;
    __u64 ucnt = 0;

    if (iov_iter_count(to) < sizeof(ucnt))
        return -EINVAL;

    spin_lock_irq(&ctx->wqh.lock);
    if (!ctx->count) {
        if ((file->f_flags & O_NONBLOCK) || (iocb->ki_flags & IOCB_NOWAIT)) {
            spin_unlock_irq(&ctx->wqh.lock);
            return -EAGAIN;
        }
        // 阻塞等待，持锁睡眠
        wait_event_interruptible_locked_irq(ctx->wqh, ctx->count);
    }
    eventfd_ctx_do_read(ctx, &ucnt);       // 原子读取并重置/减量
    current->in_eventfd = 1;
    if (waitqueue_active(&ctx->wqh))
        wake_up_locked_poll(&ctx->wqh, EPOLLOUT); // 通知写者（可以写入了）
    current->in_eventfd = 0;
    spin_unlock_irq(&ctx->wqh.lock);

    copy_to_iter(&ucnt, sizeof(ucnt), to);
    return sizeof(ucnt);
}
```

**eventfd_write**（`fs/eventfd.c:247`）：

```c
static ssize_t eventfd_write(struct file *file, const char __user *buf,
                              size_t count, loff_t *ppos) {
    __u64 ucnt;
    if (copy_from_user(&ucnt, buf, sizeof(ucnt)))  return -EFAULT;
    if (ucnt == ULLONG_MAX)  return -EINVAL;       // 不允许写入 ULLONG_MAX

    spin_lock_irq(&ctx->wqh.lock);
    if (ULLONG_MAX - ctx->count > ucnt) {
        ctx->count += ucnt;
        current->in_eventfd = 1;
        if (waitqueue_active(&ctx->wqh))
            wake_up_locked_poll(&ctx->wqh, EPOLLIN); // 唤醒读者
        current->in_eventfd = 0;
        res = sizeof(ucnt);
    } else {
        // 溢出：阻塞等待读者消费
        wait_event_interruptible_locked_irq(ctx->wqh,
            ULLONG_MAX - ctx->count > ucnt);
    }
    spin_unlock_irq(&ctx->wqh.lock);
}
```

**内核路径的 eventfd_signal_mask()**（`fs/eventfd.c:56`）：

```c
void eventfd_signal_mask(struct eventfd_ctx *ctx, __poll_t mask) {
    // 防止递归唤醒（current->in_eventfd 防止 wakeup handler 内再次调用）
    if (WARN_ON_ONCE(current->in_eventfd))
        return;

    spin_lock_irqsave(&ctx->wqh.lock, flags);
    current->in_eventfd = 1;
    if (ctx->count < ULLONG_MAX)
        ctx->count++;                              // 原子递增（持锁保护）
    if (waitqueue_active(&ctx->wqh))
        wake_up_locked_poll(&ctx->wqh, EPOLLIN | mask); // 唤醒等待者
    current->in_eventfd = 0;
    spin_unlock_irqrestore(&ctx->wqh.lock, flags);
}
EXPORT_SYMBOL_GPL(eventfd_signal_mask);
```

内核中使用 eventfd 的模块：KVM（`virt/kvm/`）、io_uring、vhost 等。

### 7.4 epoll 集成

**eventfd_poll**（`fs/eventfd.c:118`）：

```c
static __poll_t eventfd_poll(struct file *file, poll_table *wait) {
    struct eventfd_ctx *ctx = file->private_data;
    __poll_t events = 0;
    u64 count;

    poll_wait(file, &ctx->wqh, wait);  // 注册到 epoll 监视列表

    // 重要：READ_ONCE 读取 count，依赖 poll_wait 持有的锁内存序保证
    // （不能在 poll_wait 之前读取，否则可能错过 wakeup）
    count = READ_ONCE(ctx->count);

    if (count > 0)            events |= EPOLLIN;    // 有数据可读
    if (count == ULLONG_MAX)  events |= EPOLLERR;   // 溢出
    if (ULLONG_MAX - 1 > count) events |= EPOLLOUT; // 可写（count < MAX-1）

    return events;
}
```

`fs/eventfd.c:125` 的注释详细说明了无锁读取 `ctx->count` 的内存序分析（竞争 poll 和 write 操作），确保在 `poll_wait` 的 `add_wait_queue` 的 `spin_lock` 之后才读取 count，不会错过 wakeup。

```
epoll + eventfd 典型应用模式（异步 I/O 完成通知）：

  // 初始化
  epfd = epoll_create1(0)
  efd  = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC)
  epoll_ctl(epfd, EPOLL_CTL_ADD, efd, &(struct epoll_event){.events=EPOLLIN,.data.fd=efd})

  // 事件循环（主线程）
  while (1) {
      n = epoll_wait(epfd, events, MAX_EVENTS, -1)
      for (i=0; i<n; i++) {
          if (events[i].data.fd == efd) {
              read(efd, &val, 8)  // 消费计数
              // 处理 val 个完成事件
          }
      }
  }

  // I/O 完成（工作线程或内核回调）
  write(efd, &(uint64_t){1}, 8)  // 通知主循环
  // 或内核路径：eventfd_signal(ctx, 0)
```

---

## 8. signalfd 与 timerfd

### 8.1 signalfd_ctx 结构

`fs/signalfd.c:41`：

```c
struct signalfd_ctx {
    sigset_t sigmask;   // 感兴趣的信号掩码（用户通过 signalfd() 设置）
};
```

结构极简，因为 signalfd 的信号存储复用了进程已有的 pending 信号队列，不维护独立队列。

### 8.2 signalfd 工作机制

```
signalfd(fd, &mask, sizeof(mask))
  若 fd == -1：创建新 signalfd（分配匿名 inode，存储 signalfd_ctx）
  若 fd != -1：更新已有 signalfd 的 sigmask
  返回 fd（匿名 inode 文件描述符）

使用前提：
  sigprocmask(SIG_BLOCK, &mask, NULL)
  // 必须先阻塞这些信号的传统传递，否则信号会被传统 handler 消耗
  // signalfd 只能消费 pending 信号（不论被阻塞还是未阻塞）

read(sfd, &info, sizeof(struct signalfd_siginfo))
  signalfd_read() (fs/signalfd.c)：
    1. 遍历进程 pending 信号（sigmask & ctx->sigmask）
    2. dequeue_signal()  从 pending 队列取出匹配信号
    3. signalfd_copyinfo()  转化为 signalfd_siginfo（128字节）格式
    4. copy_to_iter()  拷贝到用户空间
    可以一次 read 多个信号（buf 足够大时）

signalfd_poll() (fs/signalfd.c:51)：
    poll_wait(file, &current->sighand->signalfd_wqh, wait)
    // 等待 sighand 上的 signalfd 等待队列
    // 信号到达时，kernel/signal.c 中的 complete_signal() 会唤醒 signalfd_wqh
    检查 next_signal(&current->pending, &ctx->sigmask)
    检查 next_signal(&current->signal->shared_pending, &ctx->sigmask)
    -> 有信号 -> EPOLLIN
```

signalfd 的关键优势：

```
传统信号处理的局限：
  handler() {
      // 只能调用 async-signal-safe 函数
      // 禁止：malloc, printf, mutex_lock, 几乎所有 glibc 函数
      // 原因：handler 可能在任意时刻打断 main 代码的执行
  }

signalfd 的优势：
  1. 将信号变为 fd 可读事件，可与 epoll/select/poll 统一处理
  2. read() 时处于普通上下文，可以调用任意函数
  3. 可以批量处理多个待处理信号（一次 read 多个 signalfd_siginfo）
  4. 可以设置超时（epoll_wait 的 timeout 参数）
  5. 信号处理代码可以完全在单线程的事件循环中执行（避免竞态）
```

### 8.3 timerfd_ctx 结构

`fs/timerfd.c:31`：

```c
struct timerfd_ctx {
    union {
        struct hrtimer tmr;     // 高精度定时器（CLOCK_REALTIME/MONOTONIC/BOOTTIME）
        struct alarm alarm;     // 闹钟定时器（CLOCK_REALTIME_ALARM/BOOTTIME_ALARM）
    } t;                        // 二者互斥，由 clockid 决定使用哪个

    ktime_t tintv;              // 周期定时器的间隔时间（0 表示单次触发）
    ktime_t moffs;              // 时钟偏移（CLOCK_REALTIME 跳变时更新）
    wait_queue_head_t wqh;      // 等待队列（独立于进程的信号结构）
    u64     ticks;              // 未读取的超时次数（可累积，不丢失）
    int     clockid;            // 时钟 ID
    short unsigned expired;     // 超时标志位
    short unsigned settime_flags; // TFD_TIMER_ABSTIME 等标志（用于 fdinfo）
    struct rcu_head rcu;
    struct list_head clist;     // 链入全局 cancel_list（时钟调整通知）
    spinlock_t cancel_lock;
    bool might_cancel;          // 是否需要加入 cancel_list
};
```

### 8.4 timerfd 触发与读取机制

**定时器触发回调**（`fs/timerfd.c:63`）：

```c
static void timerfd_triggered(struct timerfd_ctx *ctx) {
    unsigned long flags;
    spin_lock_irqsave(&ctx->wqh.lock, flags);
    ctx->expired = 1;
    ctx->ticks++;                              // 累计超时次数（不丢失）
    wake_up_locked_poll(&ctx->wqh, EPOLLIN);  // 唤醒读者/epoll
    spin_unlock_irqrestore(&ctx->wqh.lock, flags);
}

// hrtimer 回调路径（CLOCK_REALTIME/MONOTONIC）：
static enum hrtimer_restart timerfd_tmrproc(struct hrtimer *htmr) {
    struct timerfd_ctx *ctx = container_of(htmr, struct timerfd_ctx, t.tmr);
    timerfd_triggered(ctx);
    return HRTIMER_NORESTART;  // 单次触发；周期触发在 timerfd_read 中重新 arm
}
```

**timerfd_read 读取语义**：

```
read(tfd, &val, 8)  返回 uint64_t（8字节）：
  val = ticks  （自上次 read 以来的超时次数）
  ticks = 0    （清零，下次 read 重新累计）

  关键：若定时器在两次 read 之间触发了 N 次，
        read 返回 N（不是 1），保证不丢失超时事件

  与 eventfd 的区别：
    timerfd 的 count（ticks）由内核定时器回调递增
    eventfd 的 count 由用户 write() 或内核 eventfd_signal() 递增

  周期定时器重新 arm：
    若 tintv != 0（周期触发），timerfd_read 中在清零 ticks 后
    重新 arm hrtimer（hrtimer_forward_now）
    这避免了"定时器漂移"：每次重新 arm 基于上次超时时间，而非当前时间
```

**时钟调整处理**（`fs/timerfd.c:95`，`timerfd_clock_was_set()`）：

```c
void timerfd_clock_was_set(void) {
    ktime_t moffs = ktime_mono_to_real(0);
    struct timerfd_ctx *ctx;

    rcu_read_lock();
    list_for_each_entry_rcu(ctx, &cancel_list, clist) {
        if (!ctx->might_cancel) continue;
        spin_lock_irqsave(&ctx->wqh.lock, flags);
        if (ctx->moffs != moffs) {  // 时钟偏移发生了变化
            ctx->moffs = KTIME_MAX;  // 标记为"时钟已变"
            ctx->ticks++;
            wake_up_locked_poll(&ctx->wqh, EPOLLIN | EPOLLERR);
        }
        spin_unlock_irqrestore(&ctx->wqh.lock, flags);
    }
    rcu_read_unlock();
}
```

当 `adjtime()`/`settimeofday()` 调整 `CLOCK_REALTIME` 时，所有使用绝对时间（`TFD_TIMER_ABSTIME`）的 timerfd 会收到 `EPOLLERR` 通知，应用程序应重新设置定时器。

### 8.5 三种 fd 的统一 poll 接口对比

```
+------------------+-------------------+-------------------+------------------+
|                  |     eventfd        |    signalfd       |    timerfd       |
+------------------+-------------------+-------------------+------------------+
| 等待队列          | eventfd_ctx.wqh   | sighand.sfd_wqh   | timerfd_ctx.wqh |
| EPOLLIN 条件      | count > 0         | 有待处理信号       | ticks > 0        |
| EPOLLOUT 条件     | count < UMAX-1    | 永不可写           | 永不可写         |
| EPOLLERR 条件     | count==ULLONG_MAX | 永不               | 时钟调整（部分） |
| read 语义         | 读取/清零 count   | 读取 siginfo(128B) | 读取/清零 ticks  |
| read 返回字节数   | 8                 | sizeof(siginfo)    | 8                |
| write 语义        | count += n        | 不支持             | 不支持           |
| 内核可写          | eventfd_signal()  | 由信号子系统触发   | hrtimer 回调     |
| 数据来源          | write()/内核信号  | 进程 pending 信号  | 硬件定时器       |
+------------------+-------------------+-------------------+------------------+
```

这三种 fd 都通过 `anon_inode_getfile()` 创建（使用匿名 inode），`file->private_data` 分别指向各自的 ctx 结构，实现了统一的 VFS 接口。

---

## 9. IPC 命名空间

### 9.1 ipc_namespace 结构详解

`include/linux/ipc_namespace.h:31`，完整结构：

```c
struct ipc_namespace {
    struct ipc_ids ids[3];         // [0]=SEM, [1]=MSG, [2]=SHM
                                   // 每个 ipc_ids 包含独立的 IDR 树和 rhashtable

    // System V 信号量控制参数
    int      sem_ctls[4];          // [SEMMSL, SEMMNS, SEMOPM, SEMMNI]
    int      used_sems;            // 当前已用信号量总数（所有 sem_array 之和）

    // System V 消息队列控制参数
    unsigned int msg_ctlmax;       // 单条消息最大字节数（默认 8192）
    unsigned int msg_ctlmnb;       // 单个队列最大字节数（默认 16384）
    unsigned int msg_ctlmni;       // 最大消息队列数（默认 32000）
    struct percpu_counter percpu_msg_bytes; // 全局消息字节计数（per-cpu 聚合）
    struct percpu_counter percpu_msg_hdrs;  // 全局消息头计数

    // System V 共享内存控制参数
    size_t   shm_ctlmax;           // 单个段最大字节数（默认 ~16MB）
    size_t   shm_ctlall;           // 所有段总页数限制（默认 2^24 * PAGE_SIZE）
    unsigned long shm_tot;         // 当前使用的页数
    int      shm_ctlmni;           // 最大共享内存段数（默认 4096）
    int      shm_rmid_forced;      // 强制 IPC_RMID（容器清理时设为 1）

    // POSIX 消息队列（独立 mqueue 文件系统实例）
    struct vfsmount *mq_mnt;       // mqueue 文件系统的挂载点（每 ns 独立）
    unsigned int mq_queues_count;  // 当前 ns 中的队列数
    unsigned int mq_queues_max;    // 最大队列数（默认 256）
    unsigned int mq_msg_max;       // 单队列最大消息数（默认 10）
    unsigned int mq_msgsize_max;   // 单条消息最大字节数（默认 8192）
    unsigned int mq_msg_default;
    unsigned int mq_msgsize_default;

    // sysctl 配置
    struct ctl_table_set  mq_set;
    struct ctl_table_header *mq_sysctls;
    struct ctl_table_set  ipc_set;
    struct ctl_table_header *ipc_sysctls;

    struct user_namespace *user_ns; // 所属 user namespace（权限检查用）
    struct ucounts *ucounts;

    struct llist_node mnt_llist;
    struct ns_common ns;            // 通用 namespace 头（inum + ops + refcount）
} __randomize_layout;
```

### 9.2 SysV IPC 在容器中的隔离

```
+----------------------------------------------------------------------+
|                       Linux 主机                                      |
|                                                                      |
|  init_ipc_ns（初始命名空间）                                          |
|    ids[SEM]: semid=1->sem_array_A, semid=2->sem_array_B             |
|    ids[SHM]: shmid=1->shmid_kernel_C                                |
|    ids[MSG]: msqid=1->msg_queue_D                                   |
|                                                                      |
|  +-----------------------------+  +-----------------------------+   |
|  |  容器 1 (ipc_namespace ns1) |  |  容器 2 (ipc_namespace ns2) |  |
|  |  ids[SEM]: 独立的 IDR 树    |  |  ids[SEM]: 独立的 IDR 树    |  |
|  |  ids[SHM]: 独立的 IDR 树    |  |  ids[SHM]: 独立的 IDR 树    |  |
|  |                             |  |                             |  |
|  |  semget(0x1234) -> semid=1  |  |  semget(0x1234) -> semid=1  |  |
|  |  容器内 semid=1 != 主机 semid=1（完全隔离，不同内核对象）     |  |
|  +-----------------------------+  +-----------------------------+   |
+----------------------------------------------------------------------+
```

**隔离机制**：每次 `semget/shmget/msgget` 系统调用时，内核通过 `current->nsproxy->ipc_ns` 获取当前进程所属的 namespace，所有操作都在该 namespace 的独立 `ipc_ids` 上进行，不同 namespace 之间完全隔离。

### 9.3 namespace 的创建与继承

```
创建新 IPC namespace：
  clone(CLONE_NEWIPC, ...)  或  unshare(CLONE_NEWIPC)
    -> create_ipc_ns(user_ns, old_ns)  (ipc/namespace.c)
         |
         +-- ns = kmalloc(struct ipc_namespace, GFP_KERNEL_ACCOUNT)
         +-- sem_init_ns(ns)
         |     ipc_init_ids(&sem_ids(ns))   <- 初始化空 IDR + rhashtable
         |     ns->sc_semmsl = SEMMSL       <- 复制全局默认值
         |     ns->sc_semmns = SEMMNS
         |     ns->sc_semopm = SEMOPM
         |     ns->sc_semmni = SEMMNI
         +-- msg_init_ns(ns)
         |     ipc_init_ids(&msg_ids(ns))
         |     ns->msg_ctlmax = MSGMAX
         |     ns->msg_ctlmnb = MSGMNB
         |     ns->msg_ctlmni = MSGMNI
         +-- shm_init_ns(ns)
         |     ipc_init_ids(&shm_ids(ns))
         |     ns->shm_ctlmax = SHMMAX      <- 默认 16MB
         |     ns->shm_ctlall = SHMALL
         |     ns->shm_ctlmni = SHMMNI      <- 默认 4096
         +-- mq_init_ns(ns)
               创建独立的 mqueue 文件系统实例（vfs_kern_mount）
               挂载到 ns->mq_mnt

继承：
  fork()  <- 不使用 CLONE_NEWIPC
    子进程继承父进程的 nsproxy->ipc_ns（引用计数 +1）
    子进程与父进程共享同一 ipc_namespace
    在同一 namespace 内创建的 IPC 对象对双方可见
```

### 9.4 ipc_ids 双重查找结构深析

```
按 ID 查找（O(log n)）：
  ipc_obtain_object_idr(ids, id)
    -> idr_find(&ids->ipcs_idr, id)
    用途：semop(semid)/shmctl(shmid)/msgsnd(msqid) 中已知 ID 的快速查找

按 key 查找（O(1) 平均）：
  ipc_findkey(ids, key)
    -> rhashtable_lookup(&ids->key_ht, &key, ...)
    用途：semget(key)/shmget(key)/msgget(key) 中判断 key 是否已存在

RCU 保护机制：
  读取路径（semop、GETVAL）：
    rcu_read_lock()
    sem_obtain_object(ns, semid)  <- 无需等待写者
    rcu_read_unlock()

  写入路径（semctl RMID、newseg）：
    down_write(&ids->rwsem)       <- 排他锁
    ... 修改 IDR 和 rhashtable ...
    up_write(&ids->rwsem)

  对象释放：
    kern_ipc_perm.rcu 字段，通过 call_rcu(ipc_rcu_free) 延迟释放
    确保在所有 RCU 读者退出后才真正释放内存
```

### 9.5 sysctl 与 /proc 接口隔离

每个 `ipc_namespace` 拥有独立的 sysctl 配置（通过 `ctl_table_set` 隔离）：

```
容器内 /proc/sys/kernel/sem    -> ns->sem_ctls[]（与主机独立）
容器内 /proc/sys/kernel/shmmax -> ns->shm_ctlmax
容器内 /proc/sys/kernel/msgmax -> ns->msg_ctlmax
容器内 /proc/sys/fs/mqueue/    -> ns->mq_*（独立）

容器内 /proc/sysvipc/sem  -> 只列出 ns->ids[SEM] 中的信号量
容器内 /proc/sysvipc/msg  -> 只列出 ns->ids[MSG] 中的消息队列
容器内 /proc/sysvipc/shm  -> 只列出 ns->ids[SHM] 中的共享内存段

POSIX mqueue 隔离：
  容器内挂载独立的 mqueue 文件系统实例（ns->mq_mnt）
  mq_open("/myq") 在容器内仅可见，主机和其他容器的 /myq 互不干扰
```

---

## 10. 各机制性能对比

### 10.1 延迟与吞吐量估算

```
+--------------------+---------------+--------------------+--------------------+
| 机制               | 单次延迟      | 吞吐量              | 适用场景           |
+--------------------+---------------+--------------------+--------------------+
| pipe (小消息)       | ~1-2 µs       | ~2-4 GB/s          | 流水线，shell 重定向|
| pipe (splice)      | ~0.5 µs       | ~10+ GB/s（零拷贝） | 文件->socket 转发  |
| UNIX STREAM        | ~2-4 µs       | ~3-5 GB/s          | 进程间数据流       |
| UNIX DGRAM         | ~2-3 µs       | ~10M msg/s         | 日志，监控         |
| SCM_RIGHTS         | ~5-10 µs/fd   | ~100K fd/s         | fd 传递            |
| SysV shm (mmap)    | ~50-100 ns    | 内存带宽（~50GB/s）| 高频共享数据       |
| SysV sem (semop)   | ~0.5-2 µs     | ~2-5M ops/s        | 进程同步           |
| SysV msgq          | ~3-8 µs       | ~500K msg/s        | 带类型消息传递     |
| POSIX mqueue       | ~3-8 µs       | ~500K msg/s        | 带优先级消息传递   |
| eventfd (write)    | ~0.3-1 µs     | ~5-10M events/s    | 异步通知           |
| memfd + mmap       | ~50-100 ns    | 内存带宽           | 安全共享内存       |
| signalfd (read)    | ~1-3 µs       | N/A（信号驱动）     | 统一信号处理       |
| timerfd (read)     | ~1-2 µs       | N/A（定时器驱动）   | 精确定时           |
+--------------------+---------------+--------------------+--------------------+
（现代 x86-64 估算值，实际受 CPU 频率、NUMA 拓扑、L1/L2 cache 状态影响）
```

### 10.2 内核数据流对比

```
管道 write/read（2次拷贝）：
  用户缓冲区 --(copy_page_from_iter)--> pipe page --(copy_page_to_iter)--> 用户缓冲区

共享内存（0次拷贝，硬件 MMU 完成）：
  进程A VMA  <--页表--> 物理内存页 <--页表--> 进程B VMA

splice 零拷贝（page 引用转移，0次数据拷贝）：
  文件 page cache --(page ptr转移)--> pipe_buffer --(page ptr转移)--> socket skb
  最终 DMA 从物理页读到网卡

eventfd（0拷贝，仅 8 字节整数操作）：
  内核计数器 --(spin_lock + 原子加)--> 读者通过 read() 取出
```

### 10.3 选型决策树

```
需要进程间通信？
  |
  +-- 只需通知/计数（不传数据）？
  |     +-- 定时器触发   -> timerfd
  |     +-- 信号转 fd    -> signalfd
  |     +-- 通用计数通知 -> eventfd（最轻量）
  |
  +-- 需要传输数据？
        |
        +-- 数据量大 + 零拷贝关键？
        |     +-- 多进程读写 + 需要密封 -> memfd + mmap
        |     +-- 多进程读写            -> SysV shmget / POSIX shm_open
        |     +-- 流式（文件/socket）   -> pipe + splice
        |
        +-- 消息有边界？
        |     +-- 需要优先级            -> POSIX mqueue（mq_open）
        |     +-- 需要类型过滤          -> SysV msgget
        |     +-- 无特殊需求            -> UNIX DGRAM 或 SEQPACKET
        |
        +-- 需要传递 fd 给另一进程？
        |     -> UNIX socket + SCM_RIGHTS（唯一选择）
        |
        +-- 简单父子进程流式通信？
              +-- 单向              -> pipe（最简单）
              +-- 双向              -> socketpair(AF_UNIX, SOCK_STREAM)
              +-- 需要跨无亲缘进程  -> UNIX socket（有名）或 FIFO
```

### 10.4 各机制内核复杂度对比

```
实现复杂度（从简到繁）：

  eventfd < signalfd < timerfd
  < pipe (匿名) < FIFO (命名)
  < memfd
  < UNIX DGRAM < UNIX STREAM < UNIX SEQPACKET
  < SysV semaphore < SysV shm < SysV msgq
  < POSIX sem < POSIX shm < POSIX mqueue
  < UNIX socket + SCM_RIGHTS（最复杂，涉及 GC）

锁竞争热点：
  SysV sem：sem_array 的全局锁（复杂操作时）
  SysV shm：tmpfs page cache 的 i_mmap_rwsem（mmap/munmap 时）
  UNIX socket：sk_receive_queue 的 spin_lock
  pipe：pipe->mutex（所有读写都需要）
```

---

## 11. 关键文件索引

### 11.1 管道相关

| 文件 | 关键内容 |
|------|---------|
| `include/linux/pipe_fs_i.h` | `pipe_inode_info`（:84）、`pipe_buffer`（:26）、`pipe_buf_operations`（:122）、`pipe_buf()`（:234）、`pipe_occupancy()`（:175） |
| `fs/pipe.c` | `anon_pipe_read()`（:268）、`alloc_pipe_info()`、`pipe_fcntl()`、`pipe_resize_ring()`、`PIPE_MIN_DEF_BUFFERS`（:49）、`pipe_max_size`（:55） |
| `fs/splice.c` | `splice()` 零拷贝实现、`page_cache_pipe_buf_try_steal()`（:64）、`generic_pipe_buf_get()`、`tee()` |
| `fs/fifo.c` | `fifo_open()` FIFO 打开逻辑 |

### 11.2 UNIX socket 相关

| 文件 | 关键内容 |
|------|---------|
| `include/net/af_unix.h` | `unix_sock`（:36）、`unix_address`（:24）、`scm_stat`（:30）、`unix_sk()` 宏（:57） |
| `net/unix/af_unix.c` | `unix_stream_sendmsg()`、`unix_dgram_recvmsg()`、`unix_bind_abstract()`、`unix_stream_connect()` |
| `net/unix/garbage.c` | `unix_gc()` SCM_RIGHTS 循环引用垃圾回收 |
| `net/core/scm.c` | `__scm_send()`（:166）、`scm_fp_copy()`（:69）、`scm_check_creds()`（:49）、`__scm_destroy()`（:135） |

### 11.3 System V IPC 相关

| 文件 | 关键内容 |
|------|---------|
| `include/linux/ipc.h` | `kern_ipc_perm`（:12） |
| `include/linux/ipc_namespace.h` | `ipc_namespace`（:31）、`ipc_ids`（:18） |
| `ipc/util.c` | `ipc_obtain_object_idr()`、`ipc_findkey()`、`ipc_init_ids()` |
| `ipc/sem.c` | `sem`（:94）、`sem_array`（:113）、`sem_queue`（:129）、`sem_undo`（:146）、`do_semtimedop()`、`update_queue()`、`sem_init_ns()` |
| `ipc/shm.c` | `shmid_kernel`（:54）、`shm_file_data`（:85）、`newseg()`（:102）、`do_shmat()`、`shm_vm_ops`、`shm_init_ns()` |
| `ipc/msg.c` | `msg_queue`（:49）、`msg_receiver`（:76）、`msg_sender`（:88）、`do_msgsnd()`、`do_msgrcv()`、`pipelined_send()` |

### 11.4 POSIX IPC 相关

| 文件 | 关键内容 |
|------|---------|
| `ipc/mqueue.c` | `mqueue_inode_info`（:133）、`posix_msg_tree_node`（:60）、`ext_wait_queue`（:126）、`msg_insert()`（:190）、`do_mq_timedsend()`、`do_mq_timedreceive()` |
| `ipc/namespace.c` | `create_ipc_ns()`、`free_ipc_ns()` |

### 11.5 memfd / fd 扩展

| 文件 | 关键内容 |
|------|---------|
| `mm/memfd.c` | `sys_memfd_create()`、`memfd_add_seals()`（:230）、`memfd_wait_for_pins()`（:155）、`memfd_check_seals_mmap()`（:397）、`memfd_alloc_folio()`（:67）、`F_ALL_SEALS`（:223） |
| `include/uapi/linux/memfd.h` | `MFD_CLOEXEC`、`MFD_ALLOW_SEALING`、`MFD_HUGETLB`、`MFD_NOEXEC_SEAL`、`MFD_EXEC` |
| `include/uapi/linux/fcntl.h` | `F_SEAL_SEAL`、`F_SEAL_EXEC`、`F_SEAL_SHRINK`、`F_SEAL_GROW`、`F_SEAL_WRITE`、`F_SEAL_FUTURE_WRITE` |
| `fs/eventfd.c` | `eventfd_ctx`（:30）、`eventfd_read()`（:214）、`eventfd_write()`（:247）、`eventfd_signal_mask()`（:56）、`eventfd_poll()`（:118）、`eventfd_ctx_do_read()`（:176） |
| `fs/signalfd.c` | `signalfd_ctx`（:41）、`signalfd_poll()`（:51）、`signalfd_read()`、`signalfd_cleanup()` |
| `fs/timerfd.c` | `timerfd_ctx`（:31）、`timerfd_triggered()`（:63）、`timerfd_tmrproc()`（:74）、`timerfd_clock_was_set()`（:95） |

### 11.6 重要 sysctl / /proc 路径

```
管道：
  /proc/sys/fs/pipe-max-size         # 管道最大容量（默认 1048576 字节）
  /proc/sys/fs/pipe-user-pages-soft  # 用户管道软限制（pages）
  /proc/sys/fs/pipe-user-pages-hard  # 用户管道硬限制（pages，0=无限制）

SysV IPC：
  /proc/sys/kernel/sem               # SEMMSL SEMMNS SEMOPM SEMMNI
  /proc/sys/kernel/shmmax            # 单段最大字节数
  /proc/sys/kernel/shmall            # 总页数限制
  /proc/sys/kernel/shmmni            # 最大段数
  /proc/sys/kernel/msgmax            # 单消息最大字节数
  /proc/sys/kernel/msgmnb            # 单队列最大字节数
  /proc/sys/kernel/msgmni            # 最大队列数

POSIX mqueue：
  /proc/sys/fs/mqueue/queues_max     # 最大队列数
  /proc/sys/fs/mqueue/msg_max        # 单队列最大消息数
  /proc/sys/fs/mqueue/msgsize_max    # 单消息最大字节数

memfd：
  /proc/sys/vm/memfd_noexec          # memfd 默认 noexec 行为（0/1/2）

IPC 对象列表：
  /proc/sysvipc/sem                  # 所有信号量（当前 namespace）
  /proc/sysvipc/shm                  # 所有共享内存段
  /proc/sysvipc/msg                  # 所有消息队列
```

---

*由 Claude Code 分析生成*

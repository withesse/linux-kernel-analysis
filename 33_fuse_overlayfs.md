# Linux FUSE 与 OverlayFS 深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`fs/fuse/` | `fs/overlayfs/` | `include/uapi/linux/fuse.h`
> 当前协议版本：FUSE 7.45

---

## 目录

**FUSE 部分**
1. FUSE 概述与架构
2. FUSE 协议版本演进
3. 消息格式：`fuse_in_header` / `fuse_out_header`
4. 核心数据结构：`fuse_conn` / `fuse_dev` / `fuse_req`
5. 请求队列：pending / io / processing / interrupted
6. 请求生命周期：内核发出 → 用户态处理 → 返回
7. `fuse_simple_request()` 同步路径详解
8. `fuse_dev_read()` / `fuse_dev_write()` 用户态通信
9. Writeback Cache（`FUSE_WRITEBACK_CACHE`）
10. Direct IO 模式
11. FUSE DAX 与 virtiofs 零拷贝
12. FUSE 权限模型

**OverlayFS 部分**
13. OverlayFS 概述
14. 核心数据结构：`ovl_inode` / `ovl_entry` / `ovl_fs`
15. 目录查找（lookup）：多层 dentry 合并
16. Copy-Up 机制完整流程
17. 元数据 Copy-Up 与 `ovl_copy_up_metadata()`
18. Copy-Up 原子性保证
19. Whiteout 与 Opaque 目录
20. OVL_REDIRECT 与 metacopy 优化
21. 容器场景：Docker / Podman 使用 OverlayFS
22. virtiofs：基于 virtio 的 FUSE 实现

---

# FUSE 部分

## 1. FUSE 概述与架构

### 1.1 动机：无需内核补丁实现文件系统

传统上，实现一个新文件系统需要将代码合并进内核，编译、加载内核模块，且任何 bug 都可能导致系统崩溃。FUSE（Filesystem in Userspace）打破了这一限制：

- 文件系统逻辑完全在用户态进程（daemon）中实现
- 内核只提供通信通道（`/dev/fuse`）和 VFS 钩子
- 崩溃只影响用户态进程，不会 panic 内核
- 开发、调试、部署不需要修改内核

典型应用：SSHFS（挂载远程 SSH 目录）、GlusterFS 客户端、NTFS-3G、Google Drive FUSE、S3FS、virtiofs、GVFS 等。

### 1.2 整体架构

```
  用户程序 (ls, cat, vim, ...)
       |
       v
  ┌─────────────────────────────┐
  │         VFS Layer           │  内核态
  │  (open/read/write/stat...)  │
  └──────────┬──────────────────┘
             │  fuse_inode_operations / fuse_file_operations
             v
  ┌─────────────────────────────┐
  │       FUSE 内核模块          │
  │  fs/fuse/inode.c            │
  │  fs/fuse/file.c             │
  │  fs/fuse/dir.c              │
  │  fs/fuse/dev.c              │
  └──────┬──────────────────────┘
         │  /dev/fuse (字符设备)
         │  read() → 取请求  write() → 返回结果
         v
  ┌─────────────────────────────┐
  │    FUSE 用户态守护进程        │  用户态
  │  libfuse / sshfs / ntfs-3g  │
  └─────────────────────────────┘
```

### 1.3 挂载流程

用户执行 `mount -t fuse.sshfs ...` 时：

1. `mount(2)` → VFS 调用 `fuse_get_tree()`
2. 打开 `/dev/fuse` 获得 fd
3. 通过 `fuse_conn` 建立连接
4. 内核发送 `FUSE_INIT` 握手请求，协商协议版本和能力
5. 用户态守护进程回复 `fuse_init_out`，连接建立完成

---

## 2. FUSE 协议版本演进

FUSE 协议版本号格式为 `major.minor`，当前 major 固定为 **7**，minor 持续递增。版本协商规则（`include/uapi/linux/fuse.h:254`）：

- 若 major 相同，双方使用较小的 minor 版本
- 若内核 major 更大，用户态用自己支持的 major 回复，内核重新发起握手

```
include/uapi/linux/fuse.h:275
#define FUSE_KERNEL_VERSION 7
#define FUSE_KERNEL_MINOR_VERSION 45
```

### 2.1 重要版本里程碑

| 版本 | 新增能力 |
|------|---------|
| 7.1  | 基本文件系统操作（LOOKUP/READ/WRITE/...）|
| 7.7  | FUSE_INTERRUPT，POSIX 文件锁 |
| 7.12 | umask 支持，dentry/inode 失效通知 |
| 7.16 | BATCH_FORGET，减少 forget 请求开销 |
| 7.19 | FUSE_FALLOCATE |
| 7.21 | FUSE_READDIRPLUS，一次请求同时返回 dirent + attr |
| 7.22 | FUSE_ASYNC_DIO，异步直接 IO |
| 7.23 | **FUSE_WRITEBACK_CACHE**，回写缓存模式 |
| 7.26 | FUSE_HANDLE_KILLPRIV，FUSE_POSIX_ACL |
| 7.28 | FUSE_COPY_FILE_RANGE，FUSE_MAX_PAGES |
| 7.31 | **FUSE_SETUPMAPPING / FUSE_REMOVEMAPPING**，DAX 零拷贝 |
| 7.32 | FUSE_SUBMOUNTS，自动子挂载 |
| 7.36 | FUSE_HAS_INODE_DAX，per-inode DAX 模式 |
| 7.39 | FUSE_STATX，FUSE_DIRECT_IO_ALLOW_MMAP |
| 7.40 | FUSE_PASSTHROUGH，passthrough 读写 |
| 7.41 | FUSE_ALLOW_IDMAP，idmapped mount 支持 |
| 7.42 | FUSE_OVER_IO_URING，io_uring 传输层 |
| 7.43 | FUSE_REQUEST_TIMEOUT，请求超时 |
| 7.45 | FUSE_COPY_FILE_RANGE_64，FUSE_NOTIFY_PRUNE |

---

## 3. 消息格式：`fuse_in_header` / `fuse_out_header`

所有 FUSE 通信的基础是固定格式的消息头，定义于 `include/uapi/linux/fuse.h`。

### 3.1 请求头 `fuse_in_header`

```c
// include/uapi/linux/fuse.h:1034
struct fuse_in_header {
    uint32_t  len;           // 整个消息总长度（含 header + body）
    uint32_t  opcode;        // 操作码，见 enum fuse_opcode
    uint64_t  unique;        // 请求唯一 ID（用于匹配回复）
    uint64_t  nodeid;        // 操作的 inode ID（根节点为 FUSE_ROOT_ID=1）
    uint32_t  uid;           // 发起调用的进程 UID
    uint32_t  gid;           // 发起调用的进程 GID
    uint32_t  pid;           // 发起调用的进程 PID（TGID）
    uint16_t  total_extlen;  // 扩展字段总长（8字节单位）
    uint16_t  padding;
};
```

### 3.2 响应头 `fuse_out_header`

```c
// include/uapi/linux/fuse.h:1046
struct fuse_out_header {
    uint32_t  len;    // 整个回复消息长度
    int32_t   error;  // 错误码（0 表示成功，负数为 -errno）
    uint64_t  unique; // 对应请求的 unique ID
};
```

### 3.3 消息格式图

```
  ┌──────────── 请求消息（内核→用户态）────────────┐
  │ fuse_in_header (40 bytes)                    │
  │   len | opcode | unique | nodeid | uid | ... │
  ├──────────────────────────────────────────────┤
  │ opcode-specific body                         │
  │ 例：FUSE_READ → fuse_read_in { fh, offset,  │
  │                                size, ... }   │
  └──────────────────────────────────────────────┘

  ┌──────────── 响应消息（用户态→内核）────────────┐
  │ fuse_out_header (16 bytes)                   │
  │   len | error | unique                       │
  ├──────────────────────────────────────────────┤
  │ opcode-specific reply body                   │
  │ 例：FUSE_READ → 实际文件数据                  │
  └──────────────────────────────────────────────┘
```

### 3.4 全部操作码（`enum fuse_opcode`）

```c
// include/uapi/linux/fuse.h:614
enum fuse_opcode {
    FUSE_LOOKUP      = 1,
    FUSE_FORGET      = 2,   // 无回复
    FUSE_GETATTR     = 3,
    FUSE_SETATTR     = 4,
    FUSE_READLINK    = 5,
    FUSE_SYMLINK     = 6,
    FUSE_MKNOD       = 8,
    FUSE_MKDIR       = 9,
    FUSE_UNLINK      = 10,
    FUSE_RMDIR       = 11,
    FUSE_RENAME      = 12,
    FUSE_LINK        = 13,
    FUSE_OPEN        = 14,
    FUSE_READ        = 15,
    FUSE_WRITE       = 16,
    FUSE_STATFS      = 17,
    FUSE_RELEASE     = 18,
    FUSE_FSYNC       = 20,
    FUSE_SETXATTR    = 21,
    FUSE_GETXATTR    = 22,
    FUSE_LISTXATTR   = 23,
    FUSE_REMOVEXATTR = 24,
    FUSE_FLUSH       = 25,
    FUSE_INIT        = 26,
    FUSE_OPENDIR     = 27,
    FUSE_READDIR     = 28,
    FUSE_RELEASEDIR  = 29,
    FUSE_FSYNCDIR    = 30,
    FUSE_ACCESS      = 34,
    FUSE_CREATE      = 35,
    FUSE_INTERRUPT   = 36,
    FUSE_BMAP        = 37,
    FUSE_DESTROY     = 38,
    FUSE_READDIRPLUS = 44,
    FUSE_RENAME2     = 45,
    FUSE_COPY_FILE_RANGE = 47,
    FUSE_SETUPMAPPING   = 48,  // DAX 映射建立
    FUSE_REMOVEMAPPING  = 49,  // DAX 映射撤销
    FUSE_SYNCFS      = 50,
    FUSE_TMPFILE     = 51,
    FUSE_STATX       = 52,
    // ...
};
```

---

## 4. 核心数据结构：`fuse_conn` / `fuse_dev` / `fuse_req`

### 4.1 `fuse_conn`：连接总控

`fuse_conn` 代表内核与一个用户态 FUSE 守护进程之间的连接，是 FUSE 子系统中最核心的结构体，定义于 `fs/fuse/fuse_i.h:644`。

```c
// fs/fuse/fuse_i.h:644
struct fuse_conn {
    spinlock_t lock;          // 保护本结构成员
    refcount_t count;         // 引用计数
    atomic_t   dev_count;     // fuse_dev 数量（多设备）

    kuid_t  user_id;          // 挂载者 UID
    kgid_t  group_id;         // 挂载者 GID
    struct pid_namespace *pid_ns;
    struct user_namespace *user_ns;

    unsigned max_read;        // 单次读最大字节数
    unsigned max_write;       // 单次写最大字节数
    unsigned int max_pages;   // 单次请求最多页数

    struct fuse_iqueue iq;    // 输入队列（pending 请求）

    unsigned max_background;      // 最大并发后台请求数
    unsigned congestion_threshold; // 拥塞阈值
    unsigned num_background;       // 当前后台请求数
    struct list_head bg_queue;     // 等待队列

    unsigned connected;       // 连接是否建立
    bool aborted;             // 是否已通过 sysfs 中止

    // 能力协商标志位（INIT 协商结果）
    unsigned writeback_cache:1;    // 是否启用回写缓存
    unsigned async_read:1;
    unsigned posix_acl:1;
    unsigned default_permissions:1;
    unsigned allow_other:1;
    unsigned async_dio:1;
    unsigned inode_dax:1;
    unsigned passthrough:1;
    unsigned io_uring;         // io_uring 传输

    unsigned minor;            // 协商后的协议 minor 版本

    struct list_head devices;  // 关联的 fuse_dev 列表
    struct list_head mounts;   // 关联的 fuse_mount 列表

    void (*release)(struct fuse_conn *);

    // 超时配置（7.43+）
    struct {
        struct delayed_work work;
        unsigned int req_timeout;
    } timeout;

#ifdef CONFIG_FUSE_DAX
    enum fuse_dax_mode dax_mode;
    struct fuse_conn_dax *dax;  // DAX 专用数据
#endif
};
```

**关键字段说明：**

- `iq`（`fuse_iqueue`）：存放等待发往用户态的请求（pending list），守护进程通过 `read(/dev/fuse)` 取走
- `devices`：每个打开的 `/dev/fuse` fd 对应一个 `fuse_dev`，支持多线程/多队列
- `writeback_cache`：若为 1，写操作先写入 page cache，异步刷回；若为 0（默认），每次写都同步发送 `FUSE_WRITE`

### 4.2 `fuse_dev`：设备实例

每次 `open(/dev/fuse)` 创建一个 `fuse_dev`，对应守护进程的一个工作线程或连接 fd。

```c
// fs/fuse/fuse_i.h:578
struct fuse_dev {
    struct fuse_conn *fc;      // 所属连接
    struct fuse_pqueue pq;     // 处理队列（processing + io）
    struct list_head entry;    // 链入 fc->devices
};
```

`fuse_pqueue`（processing queue）保存已发往用户态、等待回复的请求：

```c
// fs/fuse/fuse_i.h:561
struct fuse_pqueue {
    unsigned connected;
    spinlock_t lock;
    struct list_head *processing;  // hash 表，按 unique ID 分桶
    struct list_head io;           // 正在 I/O 传输的请求
};
// 哈希表大小
#define FUSE_PQ_HASH_BITS 8
#define FUSE_PQ_HASH_SIZE (1 << FUSE_PQ_HASH_BITS)  // 256 个桶
```

### 4.3 `fuse_iqueue`：输入队列

`fuse_iqueue` 持有所有还未被守护进程取走的请求：

```c
// fs/fuse/fuse_i.h:522
struct fuse_iqueue {
    unsigned connected;
    spinlock_t lock;
    wait_queue_head_t waitq;    // 守护进程 poll/read 等待队列

    u64 reqctr;                 // 请求计数器（生成 unique ID）

    struct list_head pending;   // 待发送请求链表
    struct list_head interrupts; // 中断请求链表

    struct fuse_forget_link forget_list_head; // FORGET 批量链表
    struct fuse_forget_link *forget_list_tail;
    int forget_batch;

    struct fasync_struct *fasync; // O_ASYNC 支持

    const struct fuse_iqueue_ops *ops; // 回调（dev/virtio/uring 各不同）
    void *priv;
};
```

### 4.4 `fuse_req`：请求对象

每个 FUSE 操作对应一个 `fuse_req`，贯穿请求的整个生命周期：

```c
// fs/fuse/fuse_i.h:441
struct fuse_req {
    struct list_head list;      // 挂在 pending/processing/io 链表
    struct list_head intr_entry; // 挂在 interrupts 链表

    struct fuse_args *args;     // 输入/输出参数描述符

    refcount_t count;           // 引用计数
    unsigned long flags;        // 状态位 enum fuse_req_flag

    struct {
        struct fuse_in_header h;  // 请求头（内核填充）
    } in;

    struct {
        struct fuse_out_header h; // 回复头（用户态填充）
    } out;

    wait_queue_head_t waitq;    // 等待回复的内核线程等待在此

#if IS_ENABLED(CONFIG_VIRTIO_FS)
    void *argbuf;               // virtiofs 使用的物理连续缓冲区
#endif
    struct fuse_mount *fm;

    unsigned long create_time;  // 创建时间（jiffies），用于超时检测
};
```

**请求状态标志位（`enum fuse_req_flag`，`fs/fuse/fuse_i.h:418`）：**

| 标志位 | 含义 |
|--------|------|
| `FR_ISREPLY` | 请求需要回复 |
| `FR_FORCE` | 强制发送，即使连接被中断 |
| `FR_BACKGROUND` | 后台请求（不阻塞调用者） |
| `FR_WAITING` | 已计入等待计数 |
| `FR_ABORTED` | 请求已被中止 |
| `FR_INTERRUPTED` | 请求被信号中断 |
| `FR_LOCKED` | 数据正在被复制（防并发） |
| `FR_PENDING` | 在 pending 队列（未发往用户态） |
| `FR_SENT` | 已发往用户态，等待回复 |
| `FR_FINISHED` | 已完成 |
| `FR_PRIVATE` | 在私有链表上 |
| `FR_ASYNC` | 异步请求 |
| `FR_URING` | 通过 io_uring 传输 |

### 4.5 `fuse_inode`：FUSE inode

```c
// fs/fuse/fuse_i.h:117
struct fuse_inode {
    struct inode inode;         // 必须是第一个成员（container_of）
    u64 nodeid;                 // 用户态使用的 inode ID
    u64 nlookup;                // 查找次数（用于 FORGET）
    struct fuse_forget_link *forget;

    u64 i_time;                 // 属性缓存过期时间（jiffies）
    u32 inval_mask;             // 哪些属性无效

    umode_t orig_i_mode;        // 原始权限位（sticky bit 保护）
    u64 attr_version;           // 属性版本号

    // 普通文件特有
    struct list_head write_files;   // 参与 writepage 的文件
    struct list_head queued_writes;
    int writectr;               // 发出的写请求计数
    int iocachectr;             // 使用 page cache 的引用计数
    wait_queue_head_t page_waitq;
    wait_queue_head_t direct_io_waitq;

    unsigned long state;        // FUSE_I_* 状态位

#ifdef CONFIG_FUSE_DAX
    struct fuse_inode_dax *dax;
#endif
};
```

### 4.6 数据结构关系图

```
  fuse_conn (连接)
     │
     ├── fuse_iqueue iq (输入队列)
     │       ├── pending list (待发送)
     │       ├── interrupts list (中断)
     │       └── forget_list (FORGET 批次)
     │
     ├── devices list
     │       └── fuse_dev (每个 /dev/fuse fd)
     │               └── fuse_pqueue pq (处理队列)
     │                       ├── processing[256] (hash 表，已发送等回复)
     │                       └── io list (传输中)
     │
     └── mounts list
             └── fuse_mount → super_block → fuse_inode
                                                 └── nodeid
```

---

## 5. 请求队列：pending / io / processing / interrupted

FUSE 请求在生命周期中会经历多个队列：

```
  [内核创建请求]
        │
        v
  ┌─────────────┐   fuse_iqueue::pending
  │   PENDING   │   守护进程尚未取走
  └──────┬──────┘
         │  守护进程 read(/dev/fuse) 取走
         v
  ┌─────────────┐   fuse_pqueue::io
  │     IO      │   正在从内核拷贝数据到用户态
  └──────┬──────┘
         │  拷贝完成
         v
  ┌─────────────┐   fuse_pqueue::processing[unique % 256]
  │ PROCESSING  │   已在用户态处理，等待 write(/dev/fuse) 回复
  └──────┬──────┘
         │  守护进程 write(/dev/fuse) 写回结果
         v
  ┌─────────────┐
  │  FINISHED   │   内核唤醒等待线程，请求完成
  └─────────────┘

  [特殊路径]
  PENDING → interrupts list（收到信号时，插入中断请求）
  PROCESSING → FR_ABORTED（连接断开时）
```

**队列迁移的关键操作：**

- `fuse_simple_request()` → 将请求加入 `iq.pending`，然后等待
- `fuse_dev_read()` → 将请求从 `iq.pending` 移到 `fud->pq.io`，再拷贝到用户态，移到 `pq.processing`
- `fuse_dev_write()` → 从 `pq.processing` 按 unique ID 找到请求，填入结果，唤醒等待者

---

## 6. 请求生命周期：内核发出 → 用户态处理 → 返回

### 6.1 完整时序图

```
  内核线程（如 cat 调用 read）        用户态守护进程（如 sshfs）
       │                                        │
       │ 1. VFS read → fuse_file_read_iter()    │
       │    创建 fuse_req                        │
       │    设置 args (FUSE_READ)               │
       │                                        │
       │ 2. fuse_simple_request()               │
       │    加入 iq.pending                     │
       │    wake_up(&iq.waitq)                  │
       │    wait_event(req->waitq, FR_FINISHED) │
       │           [进入睡眠等待]                 │
       │                                        │ 3. read(/dev/fuse)
       │                                        │    被 waitq 唤醒
       │                                        │    取出 pending 请求
       │                                        │    复制 fuse_in_header
       │                                        │      + fuse_read_in
       │                                        │
       │                                        │ 4. 执行文件系统逻辑
       │                                        │    （SSH 读取远程文件）
       │                                        │
       │                                        │ 5. write(/dev/fuse)
       │                                        │    写 fuse_out_header
       │                                        │      + 文件数据
       │                                        │
       │ 6. fuse_dev_write() 处理回复           │
       │    按 unique 找到 req                  │
       │    复制数据，设置 FR_FINISHED           │
       │    wake_up(&req->waitq)                │
       │           [从睡眠返回]                  │
       │                                        │
       │ 7. 返回数据给用户程序                    │
```

### 6.2 `fuse_args` 描述参数

```c
// fs/fuse/fuse_i.h:329
struct fuse_args {
    uint64_t nodeid;
    uint32_t opcode;
    uint8_t  in_numargs;    // 输入参数数量（最多4个）
    uint8_t  out_numargs;   // 输出参数数量（最多2个）
    bool force:1;           // 强制发送
    bool noreply:1;         // 不需要回复（如 FORGET）
    bool nocreds:1;         // 不携带凭证
    bool in_pages:1;        // 输入使用 pages
    bool out_pages:1;       // 输出使用 pages
    bool out_argvar:1;      // 输出参数长度可变
    struct fuse_in_arg in_args[4];
    struct fuse_arg    out_args[2];
    // 请求完成回调（异步路径）
    void (*end)(struct fuse_mount *fm, struct fuse_args *args, int error);
};
```

---

## 7. `fuse_simple_request()` 同步路径详解

`fuse_simple_request()` 是 FUSE 内核端发起同步请求的主入口，定义于 `fs/fuse/dev.c`。

### 7.1 调用链

```
fuse_simple_request(fm, args)
  └── __fuse_request_alloc(fm, GFP_KERNEL)   // 分配 fuse_req
  └── fuse_args_to_req(req, args)             // 填充请求头
  └── __fuse_request_send(fm->fc, req)
        └── fuse_request_queue_background()   // 若后台：加入 bg_queue
        └── fuse_iqueue_add_req()             // 加入 iq.pending
        └── fuse_conn_wake_waitq()            // 唤醒守护进程
        └── wait_event_killable(req->waitq,   // 等待完成
                request_wait_answer(req))
  └── 返回 req->out.h.error
```

### 7.2 阻塞等待与中断处理

```
等待期间若进程收到信号：
  1. wait_event_killable() 返回 -ERESTARTSYS
  2. fuse_request_send_interrupted()
     - 如果 FR_PENDING：直接从 iq.pending 移除，返回 -EINTR
     - 如果 FR_SENT：发送 FUSE_INTERRUPT 请求给守护进程
       守护进程应回复 -EINTR，内核等待最终回复
       (FR_FORCE 防止中途再次被中断)
```

### 7.3 连接中止时的快速路径

若连接已断开（`fc->connected == 0`），内核不会排队等待，直接：
- 同步请求：返回 `-ENOTCONN`
- FORGET 请求：静默丢弃
- 后台请求：立即 end()，传入 `-ENOTCONN`

---

## 8. `fuse_dev_read()` / `fuse_dev_write()` 用户态通信

### 8.1 `fuse_dev_read()`：守护进程取请求

守护进程调用 `read(/dev/fuse)` 时，触发 `fuse_dev_read()` → `fuse_dev_do_read()`：

```
fuse_dev_do_read(fud, cs, nbytes)
  1. spin_lock(&fiq->lock)
  2. 若 interrupts 队列非空：优先处理中断
  3. 若 pending 队列非空：
     a. 取出链表头部 req
     b. 将 req 移入 fud->pq.io
     c. spin_unlock
     d. fuse_copy_one() 拷贝 fuse_in_header 到用户态 cs
     e. fuse_copy_args() 拷贝 in_args[] 到用户态
     f. 完成后将 req 从 pq.io 移入 pq.processing[hash(unique)]
     g. 设置 FR_SENT
  4. 若两个队列都为空：
     a. 若 forget_list 非空：处理 BATCH_FORGET
     b. 否则 wait_event(fiq->waitq, ...) 睡眠
```

**数据拷贝接口 `fuse_copy_state`：**
- 支持普通 `iovec`（用户态缓冲区）
- 支持 splice（零拷贝 pipe）
- virtiofs 直接使用 virtqueue scatter-gather

### 8.2 `fuse_dev_write()`：守护进程提交结果

守护进程调用 `write(/dev/fuse)` 时，触发 `fuse_dev_do_write()`：

```
fuse_dev_do_write(fud, cs, nbytes)
  1. 读取 fuse_out_header（16 字节）
  2. 从 cs 中取出 unique 值
  3. fuse_request_find(pq, unique)
     在 pq.processing[hash(unique)] 链表中查找
  4. 找到 req：
     a. 设置 FR_LOCKED
     b. spin_unlock
     c. fuse_copy_out_args() 拷贝 out_args 数据
     d. req->out.h.error = oh.error
     e. clear FR_LOCKED
     f. fuse_request_end(req)
        - 设置 FR_FINISHED
        - wake_up(&req->waitq)  ← 唤醒等待的内核线程
        - 若有 async end 回调：调用 args->end()
  5. 若 unique 不合法（notify 消息 unique=0）：
     处理 FUSE_NOTIFY_* 消息
```

### 8.3 FORGET 的特殊处理

`FUSE_FORGET` 没有回复，内核通过批量发送减少开销：

```c
// BATCH_FORGET（协议 7.16+）：一次发送多个 forget
struct fuse_forget_link {
    struct fuse_forget_one forget_one;  // nodeid + nlookup
    struct fuse_forget_link *next;
};
// iq.forget_list_head 链式存储，fuse_dev_read 时批量发出
```

---

## 9. Writeback Cache（`FUSE_WRITEBACK_CACHE`）

### 9.1 两种写模式对比

```
  Write-Through（默认）             Writeback Cache（FUSE_WRITEBACK_CACHE）
  ─────────────────────            ──────────────────────────────────────
  write(2) → 立即发 FUSE_WRITE     write(2) → 写入 page cache
           → 等待守护进程回复               → 后台异步发 FUSE_WRITE
           → 返回                          → 返回（更快！）

  优点：数据一致性强                 优点：吞吐量高，多次小写合并
  缺点：每次写都阻塞                  缺点：崩溃可能丢数据
```

### 9.2 能力协商

```c
// include/uapi/linux/fuse.h:468
#define FUSE_WRITEBACK_CACHE (1 << 16)

// fs/fuse/fuse_i.h:753
unsigned writeback_cache:1;  // fuse_conn 中的标志
```

守护进程在 `FUSE_INIT` 回复中设置 `FUSE_WRITEBACK_CACHE` 标志，内核将 `fc->writeback_cache` 置 1。

### 9.3 writeback 模式下的 write 路径

```
用户 write(fd, buf, len)
  │
  v
generic_file_write_iter()    // 写入 page cache（dirty pages）
  │
  v
fuse_writepages()            // 内核 writeback worker 触发
  │  遍历 dirty pages
  v
fuse_writepage_locked()
  │  构造 FUSE_WRITE 请求（FR_BACKGROUND）
  v
fuse_iqueue_add_req()        // 异步发送，不等待
  │
  v
守护进程处理并回复
  │
  v
fuse_writepage_end() callback
```

### 9.4 FUSE_WRITE_CACHE 标志

writeback 模式下发送的写请求，`fuse_write_in.write_flags` 中设置 `FUSE_WRITE_CACHE`，告知守护进程这是来自 page cache 的延迟写，而非用户直接写。

### 9.5 `iocachectr` 与 page cache 一致性

```c
// fs/fuse/fuse_i.h:165
int iocachectr;   // 使用 page cache 的引用计数
```

当 `iocachectr > 0` 时，表示有文件使用 page cache 模式，不允许与 direct_io 模式混用。

### 9.6 FUSE_NOFLUSH 标志（7.35+）

```c
// include/uapi/linux/fuse.h:389
#define FOPEN_NOFLUSH (1 << 5)
```

open 时返回此标志，内核关闭文件时不发 `FUSE_FLUSH`（除非 `FUSE_WRITEBACK_CACHE` 开启需要刷写）。

---

## 10. Direct IO 模式

### 10.1 触发条件

Direct IO 通过以下方式触发：
- 用户态守护进程在 `FUSE_OPEN` 回复中设置 `FOPEN_DIRECT_IO`
- 用户调用 `open(O_DIRECT)` 且 FS 支持
- FUSE 协议 7.22+ 的 `FUSE_ASYNC_DIO`

```c
// include/uapi/linux/fuse.h:387
#define FOPEN_DIRECT_IO (1 << 0)
```

### 10.2 Direct IO 读写路径

```
用户 read(fd) → fuse_direct_read_iter()
  │
  v
fuse_direct_io()
  │  构造 FUSE_READ，in_pages=true
  │  使用用户态缓冲区（user_pages=true）
  v
FUSE 发送 → 守护进程
  │  守护进程直接写数据到用户页面
  v
返回（绕过 page cache）
```

### 10.3 Direct IO 与 MMAP 的协调

协议 7.39 引入 `FUSE_DIRECT_IO_ALLOW_MMAP`：

```c
// include/uapi/linux/fuse.h:489
#define FUSE_DIRECT_IO_ALLOW_MMAP (1ULL << 36)

// fs/fuse/fuse_i.h:906
unsigned int direct_io_allow_mmap:1;
```

启用后，`FOPEN_DIRECT_IO` 模式下也允许 `mmap(MAP_SHARED)`，由 FUSE 层保证一致性。

### 10.4 Direct IO 中的 fuse_io_priv

```c
// fs/fuse/fuse_i.h:378
struct fuse_io_priv {
    struct kref refcnt;
    int async;           // 是否异步
    spinlock_t lock;
    unsigned reqs;       // 拆分成的子请求数
    ssize_t bytes;
    size_t size;
    __u64 offset;
    bool write;
    int err;
    struct kiocb *iocb;   // 异步 IO 控制块
    struct completion *done;
    bool blocking;
};
```

大 IO 请求按 `max_pages` 拆分成多个并发的子 `fuse_req`，`fuse_io_priv` 跟踪整体进度。

---

## 11. FUSE DAX 与 virtiofs 零拷贝

### 11.1 DAX 概述

DAX（Direct Access）允许用户态通过 mmap 直接映射宿主机内存，无需页面拷贝。在 virtiofs 中，宿主机的共享内存窗口（DAX window）被映射到客户机内核的地址空间。

```
  宿主机                              客户机
  ┌──────────────────────┐           ┌─────────────────────┐
  │  virtiofsd 守护进程   │           │  virtiofs 内核模块   │
  │  文件缓存（page cache）│           │  fuse_conn          │
  │       │              │           │       │              │
  │  DAX 共享内存窗口      │◄─────────►│  virtio_fs->        │
  │  window_kaddr        │  virtio   │  window_kaddr        │
  │  window_phys_addr    │  PCIe BAR │  window_len          │
  └──────────────────────┘           └─────────────────────┘
                                            │ mmap
                                     用户程序直接读写
                                     （无需系统调用）
```

### 11.2 `FUSE_SETUPMAPPING` 建立 DAX 映射

```c
// include/uapi/linux/fuse.h:1169
#define FUSE_SETUPMAPPING_FLAG_WRITE (1ull << 0)
#define FUSE_SETUPMAPPING_FLAG_READ  (1ull << 1)

struct fuse_setupmapping_in {
    uint64_t fh;      // 打开的文件句柄
    uint64_t foffset; // 文件中的偏移
    uint64_t len;     // 映射长度
    uint64_t flags;   // FUSE_SETUPMAPPING_FLAG_*
    uint64_t moffset; // DAX window 中的偏移
};
```

**建立映射时序：**

```
用户态 mmap(fd) → fuse_dax_mmap()
  │
  v
内核查找空闲 DAX window slot
  │
  v
发送 FUSE_SETUPMAPPING 请求
  │  → fh, foffset, len, moffset
  v
virtiofsd 处理：
  将文件数据映射到共享内存 window[moffset]
  │
  v
回复成功
  │
  v
内核完成 pfn_remap()：将 window 物理地址映射到进程地址空间
  │
  v
用户态直接读写（零拷贝！）
```

### 11.3 `FUSE_REMOVEMAPPING` 撤销 DAX 映射

```c
// include/uapi/linux/fuse.h:1184
struct fuse_removemapping_in {
    uint32_t count;  // 后跟 count 个 fuse_removemapping_one
};

struct fuse_removemapping_one {
    uint64_t moffset; // DAX window 偏移
    uint64_t len;     // 长度
};

// 每次最多可批量撤销的数量
#define FUSE_REMOVEMAPPING_MAX_ENTRY \
    (PAGE_SIZE / sizeof(struct fuse_removemapping_one))
```

### 11.4 DAX window 管理

```c
// fs/fuse/virtio_fs.c:64
struct virtio_fs {
    // ...
    void *window_kaddr;        // DAX 窗口内核虚拟地址
    phys_addr_t window_phys_addr; // 物理地址（用于 pfn_remap）
    size_t window_len;         // 窗口总大小
};
```

内核用 interval tree（区间树）管理 window 内的分配，避免区域重叠。每个 DAX 映射对应一个 `fuse_dax_mapping` 结构，记录 `foffset`、`moffset`、`len`。

### 11.5 per-inode DAX 模式（协议 7.36+）

```c
// include/uapi/linux/fuse.h:486
#define FUSE_HAS_INODE_DAX (1ULL << 33)
#define FUSE_ATTR_DAX      (1 << 1)
```

守护进程可以在 `fuse_attr.flags` 中设置 `FUSE_ATTR_DAX`，指示特定 inode 使用 DAX，而非全局 DAX 模式。

---

## 12. FUSE 权限模型

### 12.1 `allow_other` 挂载选项

默认情况下，FUSE 文件系统只允许挂载者访问。`allow_other` 选项开放给所有用户：

```c
// fs/fuse/fuse_i.h:868
unsigned allow_other:1;  // fuse_conn 标志
```

内核在 `fuse_allow_current_process()` 检查：若未设置 `allow_other`，非挂载用户的访问直接返回 `-EACCES`（**不发往守护进程**）。

```
allow_other = 0（默认）：
  其他用户访问 → 内核直接拒绝 -EACCES

allow_other = 1：
  其他用户访问 → 正常走 FUSE 协议流程
```

安全影响：`allow_other` 必须在 `/etc/fuse.conf` 中显式启用 `user_allow_other`，或由 root 挂载，否则普通用户无法使用此选项。

### 12.2 `default_permissions`：内核检查 vs 用户态检查

```c
// fs/fuse/fuse_i.h:865
unsigned default_permissions:1;
```

| 模式 | 行为 |
|------|------|
| `default_permissions=0`（默认） | 内核**不**做权限检查，每次访问都发 `FUSE_ACCESS` 请求让守护进程决定 |
| `default_permissions=1` | 内核依据 inode 的 `i_mode`/`uid`/`gid` 做标准 Unix 权限检查，不发 `FUSE_ACCESS` |

使用 `default_permissions` 的优点：减少 `FUSE_ACCESS` 请求数量，提升性能。缺点：守护进程无法实现自定义访问控制逻辑。

### 12.3 `FUSE_CAP_POSIX_ACL`（协议 7.26）

```c
// include/uapi/linux/fuse.h:472
#define FUSE_POSIX_ACL (1 << 20)

// fs/fuse/fuse_i.h:862
unsigned posix_acl:1;
```

协商 `FUSE_POSIX_ACL` 后：
- 内核启用 POSIX ACL 检查（通过 `posix_acl_permission()`）
- 隐式启用 `default_permissions`
- `FUSE_SETXATTR` / `FUSE_GETXATTR` 用于传递 ACL xattr

### 12.4 UID/GID 映射（协议 7.41）

```c
// include/uapi/linux/fuse.h:495
#define FUSE_ALLOW_IDMAP (1ULL << 40)
```

配合 idmapped mount，内核在填写 `fuse_in_header.uid/gid` 时会先经过 ID 映射转换。若映射失败，`uid/gid` 被设置为 `FUSE_INVALID_UIDGID (0xFFFFFFFF)`。

---

# OverlayFS 部分

## 13. OverlayFS 概述

OverlayFS 是 Linux 内核中的联合文件系统（union filesystem），将多个目录层叠呈现为单一视图，是容器技术（Docker、Podman）的基石。

### 13.1 四层结构

```
  ┌────────────────────────────────────────────────┐
  │               merged（合并视图）                │ ← 用户看到的
  └────────────────────────────────────────────────┘
          │ 写操作          │ 读操作
          v                 v
  ┌────────────┐    ┌────────────────────────────┐
  │ upper 层   │    │    lower 层（只读，可多个）  │
  │ （可读写）  │    │  lower[0] lower[1] ...     │
  └────────────┘    └────────────────────────────┘
  ┌────────────┐
  │ work 目录   │  ← copy-up 临时目录，用户不可见
  └────────────┘
```

- **upper**：可读写层，所有修改写入这里
- **lower**：只读层，可有多个（最多支持 500 层）
- **work**：与 upper 同一文件系统，用于 copy-up 的原子操作
- **merged**：虚拟合并视图，挂载点

### 13.2 挂载命令

```bash
mount -t overlay overlay \
  -o lowerdir=/lower1:/lower2,upperdir=/upper,workdir=/work \
  /merged
```

多个 lower 目录用 `:` 分隔，优先级从左到右递减（左侧优先）。

---

## 14. 核心数据结构：`ovl_inode` / `ovl_entry` / `ovl_fs`

### 14.1 `ovl_fs`：superblock 私有数据

```c
// fs/overlayfs/ovl_entry.h:58
struct ovl_fs {
    unsigned int numlayer;      // 总层数（包含 upper）
    unsigned int numfs;         // 唯一底层 fs 数量
    unsigned int numdatalayer;  // data-only lower 层数
    struct ovl_layer *layers;   // 层数组

    struct dentry *workbasedir; // workdir= 挂载选项路径
    struct dentry *workdir;     // work/ 或 index/ 子目录

    struct ovl_config config;   // 挂载选项
    const struct cred *creator_cred;

    bool tmpfile;               // upper fs 是否支持 O_TMPFILE
    bool noxattr;               // upper fs 是否支持 xattr
    bool upperdir_locked;
    bool workdir_locked;
    int xino_mode;              // inode number 扩展模式
    atomic_long_t last_ino;     // 非持久 inode number 分配器

    struct dentry *whiteout;    // 共享 whiteout dentry 缓存
    struct mutex whiteout_lock;

    errseq_t errseq;           // volatile 模式下的错误序列号
    bool casefold;             // 大小写不敏感
};
```

`ovl_config` 持有所有挂载选项：

```c
// fs/overlayfs/ovl_entry.h:8
struct ovl_config {
    char *upperdir;
    char *workdir;
    char **lowerdirs;
    bool default_permissions;
    int redirect_mode;      // redirect_dir 模式
    int verity_mode;        // fs-verity 校验模式
    bool index;             // index 目录支持
    int uuid;               // UUID 模式
    bool nfs_export;
    int xino;
    bool metacopy;          // metacopy 优化
    bool userxattr;         // 使用 user.overlay.* xattr
    bool ovl_volatile;      // volatile 模式（跳过 fsync）
};
```

### 14.2 `ovl_layer` / `ovl_path`：层描述

```c
// fs/overlayfs/ovl_entry.h:33
struct ovl_layer {
    struct vfsmount *mnt;  // 层的挂载点
    struct inode *trap;    // inode cache 中的哨兵 inode
    struct ovl_sb *fs;     // 对应底层 super_block 信息
    int idx;               // 层索引（upper = 0）
    int fsid;              // 唯一 fs ID（相同 sb 共享）
    bool has_xwhiteouts;   // 本层有扩展 whiteout
};

struct ovl_path {
    const struct ovl_layer *layer;
    struct dentry *dentry;
};
```

### 14.3 `ovl_entry`：dentry 的 lower 层堆栈

```c
// fs/overlayfs/ovl_entry.h:52
struct ovl_entry {
    unsigned int __numlower;
    struct ovl_path __lowerstack[] __counted_by(__numlower);
};
```

`ovl_entry` 记录一个文件在各 lower 层的对应路径，使用灵活数组。访问接口：

```c
// 获取 lower 路径堆栈
static inline struct ovl_path *ovl_lowerstack(struct ovl_entry *oe)
{
    return ovl_numlower(oe) ? oe->__lowerstack : NULL;
}

// 获取数据所在的 lower 路径（最后一项，用于 metacopy）
static inline struct ovl_path *ovl_lowerdata(struct ovl_entry *oe)
{
    struct ovl_path *lowerstack = ovl_lowerstack(oe);
    return lowerstack ? &lowerstack[oe->__numlower - 1] : NULL;
}
```

### 14.4 `ovl_inode`：OverlayFS inode

```c
// fs/overlayfs/ovl_entry.h:164
struct ovl_inode {
    union {
        struct ovl_dir_cache *cache;   // 目录：readdir 缓存
        const char *lowerdata_redirect; // 普通文件：lower data 重定向路径
    };
    const char *redirect;  // redirect xattr（重命名追踪）
    u64 version;           // 版本号（invalidation 用）
    unsigned long flags;   // OVL_* 标志位
    struct inode vfs_inode; // 嵌入的 VFS inode
    struct dentry *__upperdentry; // upper 层 dentry（若已 copy-up）
    struct ovl_entry *oe;  // lower 层路径信息

    struct mutex lock;     // 序列化 copy-up 等操作
};
```

访问 `ovl_inode` 的宏：

```c
// fs/overlayfs/ovl_entry.h:180
static inline struct ovl_inode *OVL_I(struct inode *inode)
{
    return container_of(inode, struct ovl_inode, vfs_inode);
}

static inline struct dentry *ovl_upperdentry_dereference(struct ovl_inode *oi)
{
    return READ_ONCE(oi->__upperdentry);  // RCU-safe 读取
}
```

### 14.5 整体数据结构关系图

```
  super_block
     └── s_fs_info → ovl_fs
                        ├── layers[0] (upper): ovl_layer → vfsmount
                        ├── layers[1] (lower1): ovl_layer → vfsmount
                        ├── layers[2] (lower2): ovl_layer → vfsmount
                        └── config: ovl_config

  dentry
     └── d_inode → ovl_inode
                        ├── vfs_inode (嵌入)
                        ├── __upperdentry → upper dentry
                        ├── oe → ovl_entry
                        │           └── __lowerstack[]
                        │                   ├── [0] ovl_path {layer[1], dentry}
                        │                   └── [1] ovl_path {layer[2], dentry}
                        └── flags: OVL_COPY_UP | OVL_INDEX | ...
```

---

## 15. 目录查找（lookup）：多层 dentry 合并

### 15.1 `ovl_lookup()` 流程

当 VFS 查找一个路径时，触发 `ovl_lookup()`（`fs/overlayfs/namei.c`）：

```
ovl_lookup(dir, dentry, flags)
  │
  ├── ovl_lookup_upper(ofs, name, &upperpath)
  │     在 upper 层查找对应 dentry
  │
  ├── ovl_lookup_layer_by_layer() 遍历所有 lower 层
  │     每层调用 lookup_one() 查找
  │     检查是否有 whiteout（停止向下查找）
  │     检查 opaque xattr（不穿透到更低层）
  │
  ├── 构建 ovl_entry，填入所有 lower 路径
  │
  └── ovl_new_inode() 或复用已有 inode
```

### 15.2 查找优先级

```
  查找 "foo"：

  upper 层存在 foo（普通文件）
      → 返回 upper 的 foo

  upper 层存在 foo（whiteout）
      → 文件已删除，返回 -ENOENT

  upper 层不存在 foo
      → 查找 lower[0] 的 foo
          → 存在：返回（可能继续合并更低层的属性）
          → lower[0] 有 whiteout：停止，返回 -ENOENT
          → 不存在：查找 lower[1]...
```

### 15.3 目录合并

目录是 OverlayFS 合并逻辑最复杂的部分：

```
  upper/dir/  lower[0]/dir/  lower[1]/dir/
    a.txt        b.txt           c.txt
    .wh.d.txt    d.txt           d.txt
                 e/              e/
                   x.txt           y.txt

  merged/dir/ 视图：
    a.txt    (from upper)
    b.txt    (from lower[0])
    c.txt    (from lower[1])
    # d.txt 被 upper 中的 .wh.d.txt whiteout 掉
    e/       (merged: x.txt from lower[0], y.txt from lower[1])
```

readdir 时，OverlayFS 调用各层的 iterate_shared，用红黑树去重并过滤 whiteout 文件。

---

## 16. Copy-Up 机制完整流程

Copy-Up 是 OverlayFS 的写时复制（Copy-on-Write）实现：首次写操作触发，将 lower 层文件复制到 upper 层。

### 16.1 触发时机

```
以下操作触发 copy-up：
  - write(fd, ...)   → 写数据
  - truncate()       → 修改大小
  - chmod/chown()    → 修改元数据
  - setxattr()       → 修改扩展属性
  - rename()         → 移动文件
  - link()           → 创建硬链接
  - open(O_RDWR)     → 注意：仅 O_WRONLY/O_RDWR 触发

入口：ovl_copy_up(dentry) → ovl_copy_up_one() → ovl_do_copy_up()
```

### 16.2 `ovl_copy_up_ctx`：copy-up 上下文

```c
// fs/overlayfs/copy_up.c:577
struct ovl_copy_up_ctx {
    struct dentry *parent;      // 父目录 dentry
    struct dentry *dentry;      // 待 copy-up 的 dentry
    struct path lowerpath;      // lower 层路径
    struct kstat stat;          // 文件属性
    struct kstat pstat;         // 父目录属性
    const char *link;           // 符号链接目标（如果是符号链接）
    struct dentry *destdir;     // 目标目录（upper 层父目录）
    struct qstr destname;       // 目标文件名
    struct dentry *workdir;     // work 目录
    const struct ovl_fh *origin_fh; // lower inode 的文件句柄（用于 origin xattr）
    bool origin;                // 是否设置 origin xattr
    bool indexed;               // 是否创建 index 条目
    bool metacopy;              // 是否仅 copy 元数据
    bool metacopy_digest;       // 是否记录数据摘要
    bool metadata_fsync;        // 元数据是否需要 fsync
};
```

### 16.3 完整 copy-up 流程

```
ovl_copy_up(dentry)
  │
  ├── 若已有 upperdentry：直接返回（已 copy-up）
  │
  ├── 若父目录未 copy-up：递归 copy-up 父目录
  │    ovl_copy_up(parent_dentry)
  │
  └── ovl_do_copy_up(ctx)
        │
        ├── 两条路径（取决于 upper fs 是否支持 O_TMPFILE）：
        │
        ├── 路径 A：ovl_copy_up_tmpfile()   [O_TMPFILE 路径]
        │     1. ovl_do_tmpfile()           在 workdir 创建临时文件（无名）
        │     2. ovl_copy_up_file()         拷贝文件数据
        │     3. ovl_copy_up_metadata()     拷贝元数据
        │     4. ovl_do_link()              硬链接到 upper 目标路径
        │     （无需 rename，原子性由硬链接保证）
        │
        └── 路径 B：ovl_copy_up_workdir()  [传统 workdir 路径]
              1. ovl_create_temp()         在 workdir 创建临时文件
              2. ovl_copy_up_data()        拷贝文件数据
              3. ovl_copy_up_metadata()    拷贝元数据
              4. ovl_do_rename()           原子 rename 到 upper 目标路径
              （rename 在同一 fs 内是原子的）
```

### 16.4 `ovl_copy_up_file()`：数据拷贝优化

```c
// fs/overlayfs/copy_up.c:260
static int ovl_copy_up_file(struct ovl_fs *ofs, struct dentry *dentry,
                             struct file *new_file, loff_t len, bool datasync)
```

数据拷贝采用多级优化策略：

```
1. vfs_clone_file_range()    // 尝试同文件系统克隆（引用计数拷贝，O(1)）
   → 成功：立即返回

2. 逐块读写（1MB 块 = OVL_COPY_UP_CHUNK_SIZE）
   a. 空洞优化（skip_hole）：
      - vfs_llseek(SEEK_DATA) 找下一个数据起始位置
      - 跳过空洞区域（目标文件对应区域保持为 0）
   b. do_splice_direct()：splice 零拷贝传输
```

```c
// fs/overlayfs/copy_up.c:23
#define OVL_COPY_UP_CHUNK_SIZE (1 << 20)  // 1MB
```

---

## 17. 元数据 Copy-Up 与 `ovl_copy_up_metadata()`

### 17.1 `ovl_copy_up_metadata()` 完整流程

```c
// fs/overlayfs/copy_up.c:659
static int ovl_copy_up_metadata(struct ovl_copy_up_ctx *c, struct dentry *temp)
```

按顺序执行以下步骤：

```
1. ovl_copy_xattr()         拷贝扩展属性（见下）
2. ovl_copy_fileattr()      拷贝文件属性标志（immutable/append-only）
3. ovl_set_origin_fh()      设置 overlay.origin xattr
                             记录 lower inode 的文件句柄
4. 若 metacopy 模式：
   ovl_get_verity_digest()  获取数据 fsverity 摘要
   ovl_set_metacopy_xattr() 记录数据摘要到 upper
5. inode_lock(temp)
   ovl_set_size()           设置文件大小
   ovl_set_attr()           设置 mode/uid/gid/timestamps
   inode_unlock(temp)
6. 若需要 fsync：
   ovl_sync_file()          元数据持久化（datasync=false）
```

### 17.2 `ovl_copy_xattr()`：xattr 拷贝规则

```c
// fs/overlayfs/copy_up.c:75
int ovl_copy_xattr(struct super_block *sb, const struct path *oldpath,
                   struct dentry *new)
```

xattr 拷贝规则：

```
遍历 lower inode 的所有 xattr：

  1. ovl_is_private_xattr()  → 跳过 overlay.* 私有 xattr（不拷贝）

  2. security_inode_copy_up_xattr()
     → 返回 -ECANCELED：丢弃（LSM 决定不继承）
     → 返回 0：继续

  3. POSIX ACL xattr（system.posix_acl_access/default）：
     → ovl_copy_acl()：克隆 ACL 对象，重新设置
     （ACL 必须拷贝，失败则中止整个 copy-up）

  4. 其他 xattr：
     → ovl_do_getxattr() + ovl_do_setxattr()
     → -EOPNOTSUPP 且非强制 xattr：忽略（upper fs 不支持该 xattr）
```

**强制拷贝的 xattr（`ovl_must_copy_xattr()`，`copy_up.c:39`）：**
```c
static bool ovl_must_copy_xattr(const char *name)
{
    return !strcmp(name, XATTR_POSIX_ACL_ACCESS) ||
           !strcmp(name, XATTR_POSIX_ACL_DEFAULT) ||
           !strncmp(name, XATTR_SECURITY_PREFIX, XATTR_SECURITY_PREFIX_LEN);
}
```

### 17.3 Origin xattr

copy-up 后，upper 层文件会携带 `overlay.origin` xattr，存储 lower 层 inode 的文件句柄：

```
ovl_set_origin_fh(ofs, fh, temp)
  └── ovl_check_setxattr(ofs, upper, OVL_XATTR_ORIGIN, fh->buf, fh->fb.len, 0)

OVL_XATTR_ORIGIN = "trusted.overlay.origin"
```

这个 xattr 使内核能从 upper dentry 追溯到 lower 原始 inode，用于 NFS export 和 index 目录支持。

---

## 18. Copy-Up 原子性保证

Copy-Up 的原子性至关重要：若系统在 copy-up 中途崩溃，文件系统必须保持一致。

### 18.1 O_TMPFILE 路径的原子性

```
ovl_copy_up_tmpfile():
  1. 在 workdir 中创建匿名临时文件（无 dentry）
  2. 写入数据 + 元数据
  3. 在 upper 目录中为其创建 dentry（硬链接）

  若 3 失败：临时文件随进程退出自动消失
  若 3 成功：文件立即对外可见且完整
```

```c
// fs/overlayfs/copy_up.c:852
static int ovl_copy_up_tmpfile(struct ovl_copy_up_ctx *c)
{
    // ...
    tmpfile = ovl_do_tmpfile(ofs, c->workdir, c->stat.mode);
    // 写数据...
    ovl_copy_up_metadata(c, temp);
    // 原子 link 到目标
    err = ovl_do_link(ofs, temp, udir, upper);
    // ...
}
```

### 18.2 workdir 路径的原子性

```
ovl_copy_up_workdir():
  1. 在 workdir 创建临时文件 temp（有名，但在 work 目录下）
  2. 写入数据（ovl_copy_up_data）
  3. 写入元数据（ovl_copy_up_metadata）
  4. rename(work/temp → upper/filename)  ← 原子操作

  若 4 前崩溃：temp 留在 workdir，挂载时清理
  若 4 成功：文件立即对外可见
```

关键：`rename()` 在同一文件系统内是 POSIX 保证的原子操作（至少对目录项的可见性而言）。元数据的 fsync 在 rename 前完成，确保数据先落盘再对外可见。

### 18.3 父目录原子性

Copy-up 使用 `start_renaming_dentry()` 持有 rename lock，防止并发 rename 修改目录结构：

```c
// fs/overlayfs/copy_up.c:807
rd.mnt_idmap = ovl_upper_mnt_idmap(ofs);
rd.old_parent = c->workdir;
rd.new_parent = c->destdir;
err = start_renaming_dentry(&rd, 0, temp, &QSTR_LEN(...));
// ...
err = ovl_do_rename_rd(&rd);
end_renaming(&rd);
```

---

## 19. Whiteout 与 Opaque 目录

### 19.1 Whiteout 文件

Whiteout 用于在 upper 层表示"删除"操作（因为 lower 层只读，无法真正删除）。

```
rm /merged/foo
  → 在 upper 层创建 .wh.foo（字符设备 0:0）
  → lookup 时发现 .wh.foo 即停止向下查找
  → merged 视图中 foo 消失
```

Whiteout 的本质是特殊字符设备文件：

```
主设备号 = 0，次设备号 = 0
mkdev(WHITEOUT_MAJOR, WHITEOUT_MINOR) = mkdev(0, 0)
```

**xwhiteout（扩展 whiteout）：** 协议扩展，通过 xattr 而非特殊设备节点标记 whiteout，避免底层 fs 不支持设备文件的问题。

### 19.2 Opaque 目录

当在 merged 层创建目录，该目录名与某个 lower 层目录重名时，需要标记为 "opaque"，防止向下穿透：

```
lower 层: dir/  包含 a.txt, b.txt
操作: rm -rf /merged/dir && mkdir /merged/dir
  → upper 层创建 dir/（新空目录）
  → 设置 xattr: trusted.overlay.opaque = "y"
  → lookup merged/dir 时发现 opaque，不再向 lower 查找
  → merged/dir 显示为空（而非 lower 的 a.txt, b.txt）
```

### 19.3 Overlay xattr 总览

| xattr 名称 | 含义 |
|-----------|------|
| `trusted.overlay.opaque` | 目录是 opaque（不穿透到 lower） |
| `trusted.overlay.origin` | 记录 lower inode 文件句柄 |
| `trusted.overlay.redirect` | 重命名追踪（新路径→旧路径） |
| `trusted.overlay.impure` | 目录包含 non-pure upper 文件 |
| `trusted.overlay.nlink` | 多层硬链接计数 |
| `trusted.overlay.upper` | index 目录中记录 upper dentry |
| `trusted.overlay.metacopy` | metacopy 数据摘要 |
| `trusted.overlay.protattr` | 受保护的文件属性（immutable/append） |

**userxattr 模式：** 若 upper fs 不支持 `trusted.*` xattr（如 VFAT），可用 `-o userxattr` 切换到 `user.overlay.*` 命名空间。

### 19.4 Whiteout 共享缓存

```c
// fs/overlayfs/ovl_entry.h:88
struct dentry *whiteout;         // 共享 whiteout dentry
bool no_shared_whiteout;
struct mutex whiteout_lock;
```

为避免频繁创建 whiteout 文件，OverlayFS 维护一个 whiteout 缓存，通过硬链接复用同一个 whiteout 文件。

---

## 20. OVL_REDIRECT 与 metacopy 优化

### 20.1 redirect_dir：重命名追踪

默认情况下，当用户 rename 一个目录时，OverlayFS 会 copy-up 整个目录树，代价极高。`redirect_dir` 模式通过 xattr 记录重命名，避免数据复制：

```bash
mount -o redirect_dir=on ...
```

```
mv /merged/old_dir /merged/new_dir
  → upper 层创建 new_dir/
  → 设置 xattr: trusted.overlay.redirect = "/old_dir"
  → readdir new_dir 时，按 redirect 到 lower 的 old_dir 查找
```

`redirect_mode` 的三种取值（`ovl_config.redirect_mode`）：
- `off`：禁用，rename 目录需要全量 copy-up
- `follow`：允许 follow redirect（只读），但不创建新 redirect
- `on`：完全启用，创建并 follow redirect

### 20.2 metacopy：仅复制元数据

`metacopy` 是协议 7.x 引入的重要优化，仅 copy-up 文件的元数据（inode、xattr、权限），不复制文件数据：

```bash
mount -o metacopy=on ...
```

```
chmod 755 /merged/large_file    （large_file 是 lower 层的 1GB 文件）
  → metacopy 模式：
     upper 层创建 large_file（空文件）
     设置 mode/uid/gid 等元数据
     设置 xattr: trusted.overlay.metacopy = <data_digest>
     数据通过 lowerdata_redirect 指向 lower 层
  → 原本：需要 copy-up 1GB 数据！
```

**读取时的数据路径（metacopy 模式）：**

```
read(large_file) → ovl_read_iter()
  → 检查 OVL_I(inode)->oe 的 lowerdata
  → 找到 lowerdata ovl_path（lower 层的实际数据）
  → 直接从 lower 层读取数据
```

### 20.3 metacopy_digest（数据完整性）

```c
// fs/overlayfs/copy_up.c:695
err = ovl_get_verity_digest(ofs, &lowerdatapath, &metacopy_data);
if (metacopy_data.digest_algo)
    c->metacopy_digest = true;
err = ovl_set_metacopy_xattr(ofs, temp, &metacopy_data);
```

如果 lower fs 支持 `fs-verity`，copy-up 时可以记录数据的密码学摘要到 `trusted.overlay.metacopy`。后续访问数据时内核可验证完整性。

### 20.4 metacopy + redirect 组合

在容器场景中，`metacopy` 配合 `redirect_dir` 使用效果最佳：
- 创建新容器层时，只需 copy-up 修改的文件元数据
- 数据通过 redirect/lowerdata 引用，不占用额外磁盘空间
- 启动速度显著提升（无需复制大量镜像数据）

---

## 21. 容器场景：Docker / Podman 使用 OverlayFS

### 21.1 Docker 镜像层结构

Docker 镜像由多个只读层（layer）组成，每层是一个目录：

```
镜像层次（以 ubuntu:22.04 + nginx 为例）：

  layer5: /var/lib/docker/overlay2/abc.../diff  （nginx 配置）
  layer4: /var/lib/docker/overlay2/def.../diff  （nginx 二进制）
  layer3: /var/lib/docker/overlay2/ghi.../diff  （apt 安装的依赖）
  layer2: /var/lib/docker/overlay2/jkl.../diff  （base ubuntu 工具）
  layer1: /var/lib/docker/overlay2/mno.../diff  （ubuntu 基础）

挂载命令（简化）：
mount -t overlay overlay \
  -o lowerdir=layer5:layer4:layer3:layer2:layer1,\
     upperdir=container_upper,\
     workdir=container_work \
  /var/lib/docker/containers/xyz/merged
```

### 21.2 容器读写隔离

```
  容器内 touch /etc/new_file
    → upper 层创建 new_file（不影响镜像层）

  容器内 rm /etc/hosts
    → upper 层创建 .wh.hosts
    → 容器内 /etc/hosts 消失，宿主机镜像层不受影响

  容器内 vim /etc/nginx/nginx.conf
    → 首次写：copy-up nginx.conf 从某 lower 层到 upper
    → 后续写：直接写 upper 层

  删除容器：
    → 删除 upper 层目录即可
    → lower 层（镜像）完全不受影响
```

### 21.3 多层 lower 目录链

```
                 ┌─ 容器1 upper
镜像层 (只读) ──┼─ 容器2 upper
                 └─ 容器3 upper

多个容器共享同一组 lower 层（镜像层），
节省磁盘空间，也节省 page cache（相同文件只缓存一份）
```

### 21.4 volatile 模式

```c
// fs/overlayfs/ovl_entry.h:21
bool ovl_volatile;

static inline bool ovl_should_sync(struct ovl_fs *ofs)
{
    return !ofs->config.ovl_volatile;
}
```

`-o volatile` 挂载选项跳过 copy-up 过程中的 `fsync` 调用，提升写性能，代价是机器崩溃时数据可能不一致：

```
正常 copy-up 流程：
  拷贝数据 → fsync（数据落盘）→ 拷贝元数据 → fsync → rename

volatile 模式：
  拷贝数据 → 拷贝元数据 → rename（跳过所有 fsync）
```

volatile 模式适用于容器内的**临时容器层**（如构建过程、测试环境），不适用于需要数据持久性的场景。

### 21.5 Podman 的 native overlay

Podman（rootless 模式）使用 `fuse-overlayfs` 代替内核 overlayfs，因为非 root 用户无法挂载内核 overlayfs（需要 `trusted.*` xattr 支持）。`fuse-overlayfs` 用 FUSE 在用户态实现 overlayfs 语义，通过 `user.overlay.*` xattr（对应 `userxattr` 选项）。

---

## 22. virtiofs：基于 virtio 的 FUSE 实现

### 22.1 概述

virtiofs 是专为虚拟化设计的 FUSE 实现，客户机通过 virtio 队列与宿主机的 `virtiofsd` 守护进程通信，替代 `/dev/fuse` 字符设备。

**与标准 FUSE 的主要差异：**

| 特性 | 标准 FUSE | virtiofs |
|------|----------|---------|
| 传输层 | `/dev/fuse` 字符设备 | virtio virtqueue |
| 内存共享 | 不支持 | DAX window 共享内存 |
| 延迟 | 较高（系统调用 + fd 通信）| 较低（virtio 直接传输）|
| 安全性 | 用户态守护进程 | hypervisor 辅助隔离 |
| 缓存一致性 | 复杂 | 宿主机 page cache 直接共享 |

### 22.2 `virtio_fs`：设备实例

```c
// fs/fuse/virtio_fs.c:64
struct virtio_fs {
    struct kobject kobj;
    struct kobject *mqs_kobj;
    struct list_head list;     // 链入 virtio_fs_instances
    char *tag;                 // 文件系统标签（挂载时用）

    struct virtio_fs_vq *vqs;           // virtqueue 数组
    unsigned int nvqs;                  // virtqueue 总数
    unsigned int num_request_queues;    // 请求队列数（可多核并行）

    struct dax_device *dax_dev;         // DAX 设备
    unsigned int *mq_map;               // CPU → request vq 映射

    void *window_kaddr;                 // DAX window 内核地址
    phys_addr_t window_phys_addr;       // DAX window 物理地址
    size_t window_len;                  // DAX window 大小
};
```

### 22.3 virtqueue 设计

```c
// fs/fuse/virtio_fs.c:40
enum {
    VQ_HIPRIO,    // 高优先级队列（interrupt 等紧急请求）
    VQ_REQUEST    // 普通请求队列（索引 1 开始，可多个）
};

// 每个 virtqueue 的状态
struct virtio_fs_vq {
    spinlock_t lock;
    struct virtqueue *vq;          // virtio 核心队列
    struct work_struct done_work;  // 完成处理 workqueue
    struct list_head queued_reqs;  // 等待入队的请求
    struct list_head end_reqs;     // 待完成的请求
    struct fuse_dev *fud;          // 关联的 fuse_dev
    long in_flight;                // 在途请求数
    char name[VQ_NAME_LEN];
};
```

**队列分工：**

```
  hiprio queue (VQ_HIPRIO):
    - FUSE_INTERRUPT（信号中断通知）
    - FUSE_FORGET（inode 回收通知）
    - 其他不需要回复的控制消息

  request queues (VQ_REQUEST, VQ_REQUEST+1, ...):
    - 所有普通文件系统操作
    - 每个 CPU（或 CPU 组）一个队列，减少锁竞争
    - mq_map[cpu_id] 决定使用哪个队列
```

### 22.4 virtiofs 的请求传输路径

```
内核 fuse_simple_request()
  │
  v
fuse_iqueue_ops::send_req (virtio_fs_fiq_ops)
  │  替代标准 /dev/fuse 路径
  v
virtio_fs_enqueue_req(fsvq, req)
  │
  ├── 分配 argbuf (物理连续缓冲区)
  │   req->argbuf: [fuse_in_header][in_args][fuse_out_header][out_args]
  │
  ├── 构建 scatter-gather list
  │   readable SG: 指向 [header + in_args]
  │   writable SG: 指向 [out_header + out_args]
  │
  └── virtqueue_add_sgs() + virtqueue_kick()
        │ 通知 hypervisor（VM exit）
        v
  virtiofsd（宿主机用户态）
        │ 处理请求
        v
  virtqueue_get_buf() + fuse_request_end()
        │ 客户机处理完成中断
        v
  唤醒等待的内核线程
```

### 22.5 virtiofs DAX 映射流程

```
用户态 mmap(fd) → fuse_dax_mmap()
  │
  v
dax_slot = alloc_interval(fs->window_len)  // 在 DAX window 分配区域
  │
  v
发送 FUSE_SETUPMAPPING：
  { fh, foffset=0, len=file_size,
    flags=FUSE_SETUPMAPPING_FLAG_READ,
    moffset=dax_slot }
  │
  v
virtiofsd 处理：
  将宿主机文件内容映射到 window[moffset]
  │
  v
客户机内核：pfn_remap()
  DAX window 的 [moffset, moffset+len] 直接映射到进程地址空间
  │
  v
用户程序直接读写（零拷贝，无 FUSE 消息开销）
```

### 22.6 virtiofs 与标准 FUSE 的 iqueue 差异

```c
// fs/fuse/virtio_fs.c 中的 fiq_ops 替换标准 fuse_dev_fiq_ops
// 标准 FUSE：通过 iq.waitq 唤醒 read(/dev/fuse) 的线程
// virtiofs：直接调用 virtio_fs_enqueue_req() 入队

extern const struct fuse_iqueue_ops fuse_dev_fiq_ops; // 标准
// virtiofs 使用 virtio_fs_fiq_ops（内部定义）
```

**virtiofs 的 forget 处理：**

```c
// fs/fuse/virtio_fs.c:82
struct virtio_fs_forget_req {
    struct fuse_in_header ih;
    struct fuse_forget_in arg;
};

struct virtio_fs_forget {
    struct list_head list;         // 临时排队在 vq 上
    struct virtio_fs_forget_req req;
};
```

FORGET 消息被直接放入 hiprio queue，不经过 fuse_iqueue，因为它不需要回复。

### 22.7 DAX 模式配置

```c
// fs/fuse/virtio_fs.c:103
static const struct constant_table dax_param_enums[] = {
    {"always",  FUSE_DAX_ALWAYS      },  // 全局强制 DAX
    {"never",   FUSE_DAX_NEVER       },  // 禁用 DAX
    {"inode",   FUSE_DAX_INODE_USER  },  // per-inode DAX（守护进程控制）
    {}
};
```

挂载选项：
```bash
mount -t virtiofs myfs /mnt -o dax=always   # 全部文件强制 DAX
mount -t virtiofs myfs /mnt -o dax=inode    # 按文件决定（virtiofsd 控制）
mount -t virtiofs myfs /mnt                 # 默认：dax=inode（内核默认）
```

---

## 附录 A：FUSE 与 OverlayFS 交互

在 Docker 等场景中，OverlayFS 的 lower/upper 层本身可以是 FUSE 文件系统。这形成了嵌套：

```
用户程序
  │
  v
VFS → OverlayFS（合并视图）
  │                  │
  v                  v
upper 层（ext4）   lower 层（FUSE/sshfs）
                     │
                     v
              /dev/fuse → sshfs 守护进程 → SSH 远程服务器
```

这种配置下，OverlayFS 的 copy-up 会将 FUSE 层的文件读出（触发 FUSE_READ），写入本地 ext4（upper 层），性能特性取决于 FUSE 守护进程。

---

## 附录 B：关键源文件速查

| 文件 | 内容 |
|------|------|
| `fs/fuse/fuse_i.h` | FUSE 所有核心结构体定义 |
| `fs/fuse/dev.c` | `/dev/fuse` 设备实现，read/write 路径 |
| `fs/fuse/inode.c` | FUSE VFS inode 操作 |
| `fs/fuse/file.c` | FUSE 文件读写，writeback，direct IO |
| `fs/fuse/dir.c` | FUSE 目录操作，lookup |
| `fs/fuse/dax.c` | DAX 映射管理 |
| `fs/fuse/virtio_fs.c` | virtiofs 驱动 |
| `include/uapi/linux/fuse.h` | FUSE 协议公共接口（用户态可见）|
| `fs/overlayfs/ovl_entry.h` | OverlayFS 核心结构体 |
| `fs/overlayfs/copy_up.c` | copy-up 全部实现 |
| `fs/overlayfs/namei.c` | OverlayFS lookup/create/rename |
| `fs/overlayfs/inode.c` | OverlayFS inode 操作 |
| `fs/overlayfs/readdir.c` | 目录合并与 whiteout 过滤 |
| `fs/overlayfs/super.c` | 挂载与 superblock 初始化 |

---

## 附录 C：调试与观测手段

### FUSE 调试

```bash
# 查看 FUSE 连接信息
ls /sys/fs/fuse/connections/

# 中止僵死的 FUSE 连接
echo 1 > /sys/fs/fuse/connections/<id>/abort

# 查看 FUSE 统计
cat /proc/fs/fuse/connections

# strace 跟踪守护进程的 /dev/fuse 读写
strace -e read,write -p <fuse_daemon_pid>
```

### OverlayFS 调试

```bash
# 查看 overlay 挂载的层次
findmnt -t overlay

# 查看 overlay xattr
getfattr -n trusted.overlay.opaque /upper/dir
getfattr -n trusted.overlay.origin /upper/file
getfattr -n trusted.overlay.redirect /upper/dir

# 查看 whiteout 文件
find /upper -name '.wh.*'

# 检查 metacopy 文件
getfattr -n trusted.overlay.metacopy /upper/file
```

### ftrace 跟踪 copy-up

```bash
# 跟踪 ovl_copy_up 函数
echo 'ovl_copy_up' > /sys/kernel/debug/tracing/set_ftrace_filter
echo function > /sys/kernel/debug/tracing/current_tracer
cat /sys/kernel/debug/tracing/trace_pipe
```

---

## 附录 D：性能注意事项

### FUSE 性能优化要点

1. **`FUSE_WRITEBACK_CACHE`**：批量合并小写，提升写吞吐
2. **`FUSE_READDIRPLUS`**：readdir 同时返回 attr，减少 GETATTR 次数
3. **`FUSE_MAX_PAGES`**：协商更大的单次传输大小，减少请求次数
4. **多线程守护进程**：多个线程同时 `read(/dev/fuse)`，提升并发
5. **splice**：使用 splice 在内核态传递数据，减少拷贝
6. **`FUSE_PASSTHROUGH`**（7.40+）：读写直接到底层 fd，跳过 FUSE 协议

### OverlayFS 性能优化要点

1. **`metacopy=on`**：chmod/chown 等元数据操作不触发数据 copy-up
2. **`redirect_dir=on`**：目录 rename 不触发全量 copy-up
3. **`volatile`**：去掉 copy-up 中的 fsync（适用于临时容器）
4. **`index=on`**：NFS export 支持，也优化硬链接的 copy-up
5. **`xino`**：跨层 inode number 唯一性，避免 st_ino 冲突
6. **O_TMPFILE 路径**：`ovl_copy_up_tmpfile()` 比 workdir 路径更高效（无需 rename lock）

---

*由 Claude Code 分析生成*

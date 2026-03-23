# Linux 内核 NFS 实现深度分析

> 分析基于 Linux 内核源码（当前 master 分支，最新合并：`8a30aeb0d`）

---

## 目录

1. [总体架构概览](#1-总体架构概览)
2. [NFS 客户端核心数据结构](#2-nfs-客户端核心数据结构)
   - 2.1 nfs_client — 客户端身份标识
   - 2.2 nfs_server — 挂载点超级块信息
   - 2.3 nfs_inode — NFS inode 扩展
3. [RPC 传输层架构](#3-rpc-传输层架构)
   - 3.1 rpc_clnt — 高层 RPC 客户端句柄
   - 3.2 rpc_task — RPC 任务状态机
   - 3.3 rpc_xprt — 传输层抽象
   - 3.4 rpc_rqst — 单次请求对象
4. [属性缓存机制](#4-属性缓存机制)
   - 4.1 nfs_fattr 与 cache_validity
   - 4.2 属性超时自适应算法
   - 4.3 委托（Delegation）对缓存的影响
5. [页缓存写回机制](#5-页缓存写回机制)
   - 5.1 写请求生命周期
   - 5.2 拥塞控制
   - 5.3 COMMIT 两阶段提交
6. [NFSv4 状态管理](#6-nfsv4-状态管理)
   - 6.1 Lease 与 renewal
   - 6.2 open_owner 与 lock_owner
   - 6.3 Delegation 机制
   - 6.4 stateid 类型与错误恢复
7. [NFSv4.1/4.2 高级特性](#7-nfsv41-42-高级特性)
   - 7.1 Session 机制与 COMPOUND 操作
   - 7.2 Slot 表管理
   - 7.3 pNFS 并行 NFS 架构
8. [目录缓存与 nfs_readdir](#8-目录缓存与-nfs_readdir)
9. [NFS 服务端（nfsd）](#9-nfs-服务端nfsd)
   - 9.1 nfsd_file 文件缓存
   - 9.2 NFSv4 服务端状态机
   - 9.3 nfs4_client 与会话管理
   - 9.4 文件句柄编解码
   - 9.5 nfsd4_compound 操作处理
10. [关键路径性能分析](#10-关键路径性能分析)
11. [VFS 接口实现详解](#11-vfs-接口实现详解)
    - 11.1 文件操作接口（file_operations）
    - 11.2 address_space_operations 与页缓存
    - 11.3 inode_operations 层次
    - 11.4 close-to-open 语义实现
12. [NFS 数据读取与预读机制](#12-nfs-数据读取与预读机制)
    - 12.1 nfs_readahead 实现
    - 12.2 nfs_pgio_header 与 I/O 聚合
    - 12.3 fscache 集成
13. [挂载选项解析（fs_context）](#13-挂载选项解析fs_context)
    - 13.1 nfs_fs_context 结构体
    - 13.2 选项解析流程
    - 13.3 nconnect 与多连接
    - 13.4 TLS 传输安全（xprtsec）
14. [NFSv4 状态恢复机制](#14-nfsv4-状态恢复机制)
    - 14.1 状态管理器（state manager）
    - 14.2 NFS4CLNT 标志位
    - 14.3 重启恢复与 grace period
    - 14.4 迁移（Migration）处理
15. [NFSv4 ACL 与扩展属性](#15-nfsv4-acl-与扩展属性)
    - 15.1 NFSv4 ACL（POSIX 语义映射）
    - 15.2 NFSv3 ACL（NFSACL 协议）
    - 15.3 NFSv4.2 用户自定义扩展属性
16. [NFSoRDMA 传输（xprtrdma）](#16-nfsordma-传输xprtrdma)
    - 16.1 RDMA 传输架构概览
    - 16.2 rpcrdma_xprt 顶层结构
    - 16.3 rpcrdma_ep — RDMA 端点
    - 16.4 rpcrdma_req — 请求/回复序列
    - 16.5 FRWR 内存注册机制
    - 16.6 Chunk 列表编码
17. [pNFS 布局驱动框架](#17-pnfs-布局驱动框架)
    - 17.1 layout 生命周期
    - 17.2 pnfs_layout_hdr 详解
    - 17.3 文件布局（LAYOUT4_NFSV4_1_FILES）
    - 17.4 灵活文件布局（Flex Files）
    - 17.5 块布局（Block Layout）
    - 17.6 pNFS 设备信息（deviceinfo）
18. [NFSv4.2 新特性深度分析](#18-nfsv42-新特性深度分析)
    - 18.1 服务端复制（Server-Side Copy）
    - 18.2 空间分配（ALLOCATE/DEALLOCATE）
    - 18.3 空洞查询（SEEK）
    - 18.4 数据克隆（CLONE）
    - 18.5 LAYOUTSTATS 与性能监控
    - 18.6 跨服务器复制（Inter-Server Copy）
19. [nfsd 线程池与请求处理](#19-nfsd-线程池与请求处理)
    - 19.1 svc_serv 与 svc_pool 架构
    - 19.2 nfsd 主线程循环
    - 19.3 nfsd_dispatch 请求分发
    - 19.4 nfsd 重复回复缓存
20. [XDR 编解码子系统](#20-xdr-编解码子系统)
    - 20.1 xdr_stream 接口
    - 20.2 NFSv4 XDR 自动生成
    - 20.3 编解码性能优化
21. [NFS 网络命名空间与多租户](#21-nfs-网络命名空间与多租户)
22. [RPC 认证子系统](#22-rpc-认证子系统)
    - 22.1 AUTH_SYS（Unix 认证）
    - 22.2 RPCSEC_GSS（Kerberos）
    - 22.3 TLS 传输安全（RFC 9289）
23. [调试与可观测性](#23-调试与可观测性)
    - 23.1 ftrace 追踪点
    - 23.2 debugfs 接口
    - 23.3 rpc_pipefs
    - 23.4 统计计数器
24. [参考源码位置索引](#24-参考源码位置索引)

---

## 1. 总体架构概览

Linux NFS 实现跨越客户端（`fs/nfs/`）和服务端（`fs/nfsd/`）两大子系统，共同依赖 SunRPC 层（`net/sunrpc/`）进行网络通信。

```
用户空间
    |
    | VFS 接口（read/write/open/stat...）
    v
+-----------------------------------+
|         VFS 虚拟文件系统层         |
|  inode_operations / file_operations|
+-----------------------------------+
    |
    v
+-----------------------------------+
|         NFS 客户端（fs/nfs/）      |
|                                   |
|  nfs_inode <-> nfs_server         |
|       |             |             |
|  页缓存写回      nfs_client        |
|  (write.c)      (inode.c)         |
|       |             |             |
|  nfs4_state    NFSv4 状态机        |
|  delegation    (nfs4proc.c)       |
|  pNFS layout   (pnfs.c)          |
+-----------------------------------+
    |
    | RPC 调用（net/sunrpc/）
    v
+-----------------------------------+
|        SunRPC 层                  |
|                                   |
|  rpc_clnt  --> rpc_task           |
|      |              |             |
|  rpc_xprt      XDR 编解码         |
|  (TCP/UDP/RDMA/TLS)               |
|  xprt_ops[]                      |
+-----------------------------------+
    |
    | 网络（TCP/UDP/RDMA）
    v
+-----------------------------------+
|      NFS 服务端（fs/nfsd/）        |
|                                   |
|  nfsd4_compound                   |
|  nfsd_file 缓存                   |
|  nfs4_client 状态机               |
|  nfs4_stid/delegation/session     |
|  文件句柄编解码（nfsfh.c）         |
+-----------------------------------+
    |
    v
本地 VFS / 文件系统（ext4/xfs/btrfs...）
```

支持的协议版本：NFSv2、NFSv3、NFSv4.0、NFSv4.1、NFSv4.2。
最大 NFS 传输数：`NFS_MAX_TRANSPORTS 16`（`include/linux/nfs_fs.h:50`）。

**fs/nfs/ 目录主要文件一览**：

```
fs/nfs/
├── inode.c          -- inode 创建/销毁/属性缓存
├── file.c           -- file_operations、address_space_operations
├── dir.c            -- directory 操作、READDIR 缓存
├── read.c           -- 读路径、预读（readahead）
├── write.c          -- 写路径、writeback、COMMIT
├── nfs4proc.c       -- NFSv4 操作实现（最大文件，~8000行）
├── nfs42proc.c      -- NFSv4.2 操作实现
├── nfs4state.c      -- 状态管理、lease 续约、错误恢复
├── nfs4session.c    -- Session/slot 管理
├── nfs4client.c     -- 客户端建立、EXCHANGE_ID、CREATE_SESSION
├── delegation.c     -- delegation 获取/返回/recall
├── pnfs.c           -- pNFS 核心框架
├── fs_context.c     -- 挂载参数解析（新挂载 API）
├── direct.c         -- O_DIRECT 路径
├── localio.c        -- LOCALIO（服务端与客户端在同一主机时的快速路径）
├── blocklayout/     -- LAYOUT4_BLOCK_VOLUME 驱动
├── filelayout/      -- LAYOUT4_NFSV4_1_FILES 驱动
└── flexfilelayout/  -- LAYOUT4_FLEX_FILES 驱动（RFC 8435）
```

---

## 2. NFS 客户端核心数据结构

### 2.1 nfs_client — 客户端身份标识

定义于 `include/linux/nfs_fs_sb.h:29`，是"客户端状态"的载体，多个挂载点（`nfs_server`）可共享同一个 `nfs_client`：

```c
// include/linux/nfs_fs_sb.h:29
struct nfs_client {
    refcount_t      cl_count;
    int             cl_cons_state;   // 初始化状态：NFS_CS_READY / NFS_CS_INITING
    unsigned long   cl_res_state;    // 资源状态位图
    unsigned long   cl_flags;        // 行为开关

    struct sockaddr_storage  cl_addr;  // 服务器地址
    char            *cl_hostname;

    struct list_head cl_superblocks;  // 关联的 nfs_server 链表
    struct rpc_clnt  *cl_rpcclient;   // 对应的 RPC 客户端

    u32              cl_minorversion; // NFSv4 次版本号

    /* NFSv4 专有字段 */
    u64              cl_clientid;     // 服务器分配的 clientid（常量）
    nfs4_verifier    cl_confirm;      // clientid verifier
    unsigned long    cl_lease_time;   // lease 时长
    unsigned long    cl_last_renewal; // 最后一次 renewal 时间
    struct delayed_work cl_renewd;    // lease 续约定时任务

    /* NFSv4.1 专有字段 */
    struct nfs4_session  *cl_session; // 共享会话
    u32              cl_seqid;        // 下一次 CREATE_SESSION 的 seqid
    u32              cl_exchange_flags;
};
```

**关键标志位**（`cl_res_state`）：
- `NFS_CS_CALLBACK`（bit 1）：callback 服务已启动
- `NFS_CS_RENEWD`（bit 3）：renewal 守护进程已启动
- `NFS_CS_STOP_RENEW`（bit 4）：无需续约（所有 state 已清除）

**NFSv4.1 SP4 机器凭证标志**（`cl_sp4_flags`）：

| 标志 | 含义 |
|------|------|
| `NFS_SP4_MACH_CRED_MINIMAL` | 状态操作必须使用机器凭证 |
| `NFS_SP4_MACH_CRED_CLEANUP` | CLOSE/LOCKU 使用机器凭证 |
| `NFS_SP4_MACH_CRED_STATEID` | TEST_STATEID/FREE_STATEID |
| `NFS_SP4_MACH_CRED_WRITE`   | WRITE 操作 |
| `NFS_SP4_MACH_CRED_PNFS_CLEANUP` | LAYOUTRETURN |

### 2.2 nfs_server — 挂载点超级块信息

定义于 `include/linux/nfs_fs_sb.h:141`，每次 `mount` 操作产生一个实例，持有挂载参数和 per-mount 的 RPC 客户端：

```c
// include/linux/nfs_fs_sb.h:141
struct nfs_server {
    struct nfs_client   *nfs_client;   // 共享的客户端状态
    struct rpc_clnt     *client;       // RPC 客户端（主）
    struct rpc_clnt     *client_acl;   // ACL 操作专用 RPC 客户端

    unsigned int    rsize;     // 单次 READ 大小（字节）
    unsigned int    wsize;     // 单次 WRITE 大小（字节）
    unsigned int    dtsize;    // READDIR 大小

    unsigned int    acregmin;  // 普通文件属性缓存最短时间（秒）
    unsigned int    acregmax;  // 普通文件属性缓存最长时间（秒）
    unsigned int    acdirmin;  // 目录属性缓存最短时间
    unsigned int    acdirmax;  // 目录属性缓存最长时间

    /* NFSv4 专有 */
    u32     attr_bitmask[3];   // 服务器支持的属性集合
    u32     cache_consistency_bitmask[3];  // change/size/ctime/mtime 子集
    struct pnfs_layoutdriver_type *pnfs_curr_ld; // 当前 pNFS 布局驱动

    /* delegation 管理 */
    struct list_head    delegations;
    spinlock_t          delegations_lock;
    atomic_long_t       nr_active_delegations;
    struct hlist_head   *delegation_hash_table;

    /* 写回拥塞控制 */
    atomic_long_t       writeback;        // 正在写回的页数
    unsigned int        write_congested;  // 拥塞标志
    wait_queue_head_t   write_congestion_wait;
};
```

`nfs_server` 与 `nfs_client` 的关系：多个 `nfs_server`（来自不同挂载）可以共享同一个 `nfs_client`，通过 `cl_superblocks` 链表链接。这是 NFSv4 会话复用的关键设计。

### 2.3 nfs_inode — NFS inode 扩展

定义于 `include/linux/nfs_fs.h:146`，通过 `container_of` 宏从 VFS `struct inode` 转换（`NFS_I(inode)` 宏）：

```c
// include/linux/nfs_fs.h:146
struct nfs_inode {
    __u64           fileid;           // 64 位 fileid（服务器端 inode 号）
    struct nfs_fh   fh;               // NFS 文件句柄

    unsigned long   flags;            // 原子标志位（bit ops）
    unsigned long   cache_validity;   // 缓存失效位图（重要！）

    struct timespec64 btime;          // NFSv4.2 birth time

    /* 属性缓存时间控制 */
    unsigned long   read_cache_jiffies;   // 属性缓存开始时间
    unsigned long   attrtimeo;            // 当前属性缓存超时值
    unsigned long   attrtimeo_timestamp;  // 上次超时时间戳

    unsigned long   attr_gencount;    // 属性版本计数器

    /* 访问权限缓存（红黑树 + LRU） */
    struct rb_root      access_cache;
    struct list_head    access_cache_entry_lru;

    union {
        /* 目录专有字段 */
        struct {
            unsigned long   cache_change_attribute;  // 目录元数据版本
            __be32          cookieverf[2];            // READDIR cookie verifier
            struct rw_semaphore rmdir_sem;
        };
        /* 普通文件专有字段 */
        struct {
            atomic_long_t   nrequests;       // 待写回请求数
            atomic_long_t   redirtied_pages; // 重新脏化的页数
            struct nfs_mds_commit_info commit_info; // COMMIT 状态
            struct mutex    commit_mutex;
        };
    };

    struct list_head    open_files;   // 已打开文件的 nfs_open_context 链表

    /* out-of-order reply 跟踪（changeid 序列） */
    struct {
        int cnt;
        struct { u64 start, end; } gap[16];
    } *ooo;

#if IS_ENABLED(CONFIG_NFS_V4)
    struct nfs4_cached_acl  *nfs4_acl;
    struct list_head         open_states;   // nfs4_state 链表
    struct nfs_delegation __rcu *delegation; // 当前 delegation
    struct rw_semaphore      rwsem;
    struct pnfs_layout_hdr  *layout;         // pNFS 布局头
#endif

    __u64   write_io;  // 累计写字节数（iostat）
    __u64   read_io;   // 累计读字节数（iostat）

    union {
        struct inode        vfs_inode;
        struct netfs_inode  netfs;  // 启用 fscache 时
    };
};
```

**`cache_validity` 位图**（关键！控制何时需要重新验证属性）：

| 标志 | 含义 |
|------|------|
| `NFS_INO_INVALID_DATA`   | 文件数据需要重新读取 |
| `NFS_INO_INVALID_ATTR`   | 文件属性（stat）需要重新获取 |
| `NFS_INO_INVALID_CHANGE` | change 属性已失效 |
| `NFS_INO_INVALID_SIZE`   | 文件大小需要重新验证 |
| `NFS_INO_INVALID_ATIME`  | atime 失效 |
| `NFS_INO_INVALID_MODE`   | mode 失效 |
| `NFS_INO_INVALID_OTHER`  | uid/gid 等失效 |
| `NFS_INO_INVALID_ACL`    | ACL 缓存失效 |
| `NFS_INO_INVALID_ACCESS` | access 权限缓存失效 |
| `NFS_INO_REVAL_FORCED`   | 强制重新验证（忽略 delegation） |
| `NFS_INO_STALE`          | inode 已过时（对应 ESTALE） |

---

## 3. RPC 传输层架构

### 3.1 rpc_clnt — 高层 RPC 客户端句柄

定义于 `include/linux/sunrpc/clnt.h:44`，是 NFS 与 SunRPC 层的接合点：

```c
// include/linux/sunrpc/clnt.h:44
struct rpc_clnt {
    refcount_t          cl_count;
    unsigned int        cl_clid;      // 客户端 ID（调试用）
    struct list_head    cl_clients;   // 全局客户端链表（用于 rpc_pipefs 通知）
    struct list_head    cl_tasks;     // 该客户端的所有 rpc_task

    spinlock_t          cl_lock;
    struct rpc_xprt __rcu *cl_xprt;  // RCU 保护的传输层指针

    u32     cl_prog,   // RPC 程序号（NFS: 100003）
            cl_vers,   // 版本号（NFSv4: 4）
            cl_maxproc;

    struct rpc_auth    *cl_auth;     // 认证模块（AUTH_SYS/GSSAPI）
    struct rpc_stat    *cl_stats;    // 统计信息
    struct rpc_rtt     *cl_rtt;      // RTT 估算器

    /* 超时策略 */
    unsigned int    cl_softrtry : 1;  // 软超时（超时返回错误）
    unsigned int    cl_discrtry : 1;  // 重试前断开连接
    const struct rpc_timeout *cl_timeout;

    struct rpc_clnt    *cl_parent;   // 克隆客户端指向父客户端
    const struct rpc_program *cl_program;
};
```

`rpc_clnt` 通过 `rpc_create()` 创建，内部会调用 `rpc_setup_pipedir()` 在 `rpc_pipefs`（`/var/lib/nfs/rpc_pipefs`）中创建调试目录（`net/sunrpc/clnt.c:115`）。

### 3.2 rpc_task — RPC 任务状态机

定义于 `include/linux/sunrpc/sched.h:54`，每个 NFS 操作对应一个 `rpc_task`，实现异步状态机：

```c
// include/linux/sunrpc/sched.h:54
struct rpc_task {
    atomic_t        tk_count;    // 引用计数
    int             tk_status;   // 最后一次操作的结果
    struct list_head tk_task;    // 全局任务链表

    void (*tk_callback)(struct rpc_task *); // 唤醒后回调
    void (*tk_action)(struct rpc_task *);   // 异步任务下一步动作

    unsigned long   tk_timeout;   // rpc_sleep() 超时
    unsigned long   tk_runstate;  // 运行状态位

    struct rpc_wait_queue *tk_waitqueue; // 当前等待队列

    struct rpc_message tk_msg;    // 调用参数（proc/args/resp/cred）
    const struct rpc_call_ops *tk_ops; // 调用方回调

    struct rpc_clnt    *tk_client;
    struct rpc_xprt    *tk_xprt;
    struct rpc_rqst    *tk_rqstp; // 关联的请求对象

    unsigned short  tk_flags;     // RPC_TASK_ASYNC/SOFT/MOVEABLE 等
    unsigned char   tk_priority : 2; // LOW/NORMAL/HIGH/PRIVILEGED
};
```

**任务状态位**（`tk_runstate`）：
- `RPC_TASK_RUNNING`：任务正在运行
- `RPC_TASK_QUEUED`：任务在等待队列中
- `RPC_TASK_NEED_XMIT`：需要发送数据
- `RPC_TASK_NEED_RECV`：等待接收回复

**RPC 状态机调用链**（`net/sunrpc/clnt.c:53-67`）：
```
call_start
  -> call_reserve
    -> call_reserveresult
      -> call_allocate
        -> call_encode
          -> call_bind
            -> call_bind_status
              -> call_connect
                -> call_connect_status
                  -> call_transmit
                    -> call_transmit_status
                      -> call_status
                        -> call_decode
```

每个阶段是一个回调函数，失败时可以回跳到更早的阶段（如 `call_refresh` 用于凭证刷新）。

### 3.3 rpc_xprt — 传输层抽象

定义于 `include/linux/sunrpc/xprt.h:213`，是 TCP/UDP/RDMA/TLS 传输的统一抽象：

```c
// include/linux/sunrpc/xprt.h:213
struct rpc_xprt {
    struct kref         kref;       // 引用计数
    const struct rpc_xprt_ops *ops; // 传输方法表

    const struct rpc_timeout *timeout;
    struct sockaddr_storage  addr;  // 服务器地址
    int             prot;           // IP 协议（IPPROTO_TCP / IPPROTO_UDP）

    /* 拥塞控制（类 TCP） */
    unsigned long   cong;   // 当前拥塞窗口计数
    unsigned long   cwnd;   // 拥塞窗口大小

    size_t          max_payload; // 最大 RPC payload（字节）

    /* 请求等待队列 */
    struct rpc_wait_queue binding;  // 等待 portmap
    struct rpc_wait_queue sending;  // 等待发送
    struct rpc_wait_queue pending;  // 已发送、等待回复
    struct rpc_wait_queue backlog;  // 等待空闲 slot

    unsigned int    max_reqs;  // 最大并发请求数
    unsigned int    num_reqs;  // 当前 slot 总数

    /* 多路径支持 */
    struct list_head    xprt_switch; // 多传输切换列表

    /* NFSv4.1 反向通道 */
    struct svc_xprt    *bc_xprt;
    struct svc_serv    *bc_serv;

    struct rb_root  recv_queue;   // 接收队列（按 XID 排序）
    u32             xid;          // 下一个 XID

    spinlock_t  transport_lock;
    spinlock_t  reserve_lock;
    spinlock_t  queue_lock;
};
```

**传输类型枚举**（`include/linux/sunrpc/xprt.h:202`）：

```c
enum xprt_transports {
    XPRT_TRANSPORT_UDP     = IPPROTO_UDP,  // 17
    XPRT_TRANSPORT_TCP     = IPPROTO_TCP,  // 6
    XPRT_TRANSPORT_BC_TCP  = IPPROTO_TCP | XPRT_TRANSPORT_BC, // 反向通道
    XPRT_TRANSPORT_RDMA    = 256,
    XPRT_TRANSPORT_LOCAL   = 257,  // Unix socket（LOCALIO）
    XPRT_TRANSPORT_TCP_TLS = 258,  // TLS over TCP（RFC 9289）
};
```

**传输方法表** `rpc_xprt_ops`（`include/linux/sunrpc/xprt.h:152`）定义了 25 个方法，包括：
- `reserve_xprt` / `release_xprt`：slot 预留与释放
- `connect`：建立连接
- `send_request`：发送请求
- `bc_setup` / `bc_destroy`：反向通道管理

### 3.4 rpc_rqst — 单次请求对象

定义于 `include/linux/sunrpc/xprt.h:56`，代表一个完整的 RPC 请求：

```c
// include/linux/sunrpc/xprt.h:56
struct rpc_rqst {
    struct rpc_xprt    *rq_xprt;    // 关联传输
    struct xdr_buf      rq_snd_buf; // 发送缓冲区（XDR 编码后的请求）
    struct xdr_buf      rq_rcv_buf; // 接收缓冲区（XDR 待解码的回复）

    struct rpc_task    *rq_task;
    struct rpc_cred    *rq_cred;
    __be32              rq_xid;     // 请求 XID（用于匹配回复）

    unsigned long   rq_majortimeo;  // 主超时（触发错误）
    unsigned long   rq_minortimeo;  // 次超时（触发重传）
    ktime_t         rq_rtt;         // round-trip 时间
    unsigned int    rq_retries;     // 重传次数

    u32             rq_bytes_sent;  // 已发送字节数（部分发送跟踪）
    ktime_t         rq_xtime;       // 发送时间戳

    /* GSS 序列号跟踪 */
    u32     rq_seqnos[3];  // RPC_GSS_SEQNO_ARRAY_SIZE = 3
    unsigned int rq_seqno_count;
};
```

---

## 4. 属性缓存机制

### 4.1 nfs_fattr 与 cache_validity

NFS 属性缓存的核心挑战：如何知道客户端缓存的文件属性是否还有效？

**检查缓存有效性**（`fs/nfs/inode.c:164`）：

```c
static bool nfs_check_cache_flags_invalid(struct inode *inode,
                                          unsigned long flags)
{
    unsigned long cache_validity = READ_ONCE(NFS_I(inode)->cache_validity);
    return (cache_validity & flags) != 0;
}

bool nfs_check_cache_invalid(struct inode *inode, unsigned long flags)
{
    if (nfs_check_cache_flags_invalid(inode, flags))
        return true;
    return nfs_attribute_cache_expired(inode); // 检查 attrtimeo 是否超时
}
```

**属性超时检查**（`fs/nfs/inode.c:157`）：

```c
static int nfs_attribute_timeout(struct inode *inode)
{
    struct nfs_inode *nfsi = NFS_I(inode);
    // jiffies 是否已超出 [read_cache_jiffies, read_cache_jiffies + attrtimeo)
    return !time_in_range_open(jiffies,
                               nfsi->read_cache_jiffies,
                               nfsi->read_cache_jiffies + nfsi->attrtimeo);
}
```

**设置缓存失效**（`fs/nfs/inode.c:192`）是关键路径，需要处理 delegation 持有的情况：

```c
void nfs_set_cache_invalid(struct inode *inode, unsigned long flags)
{
    struct nfs_inode *nfsi = NFS_I(inode);

    // 如果有 delegation，服务器端的部分属性变更对客户端无效
    if (nfs_have_delegated_attributes(inode)) {
        if (!(flags & NFS_INO_REVAL_FORCED))
            // delegation 持有时，忽略 mode/other/btime/xattr 的失效
            flags &= ~(NFS_INO_INVALID_MODE | NFS_INO_INVALID_OTHER |
                       NFS_INO_INVALID_BTIME | NFS_INO_INVALID_XATTR);
        // 同时忽略 change 和 size 的失效
        flags &= ~(NFS_INO_INVALID_CHANGE | NFS_INO_INVALID_SIZE);
    }

    // pairs with nfs_clear_invalid_mapping()'s smp_load_acquire()
    smp_store_release(&nfsi->cache_validity, flags | nfsi->cache_validity);
}
```

### 4.2 属性超时自适应算法

NFS 使用动态 `attrtimeo` 而非固定超时，提升缓存命中率：

```
初始值：acregmin（文件）或 acdirmin（目录），默认 3s/30s

每次属性重验证成功：attrtimeo = min(attrtimeo * 2, acregmax/acdirmax)
每次属性重验证失败：attrtimeo = acregmin/acdirmin（重置到最小值）
```

这一逻辑在 `fs/nfs/inode.c:229` 的 `nfs_zap_caches_locked()` 中执行重置：

```c
static void nfs_zap_caches_locked(struct inode *inode)
{
    struct nfs_inode *nfsi = NFS_I(inode);
    nfsi->attrtimeo = NFS_MINATTRTIMEO(inode);  // 重置超时
    nfsi->attrtimeo_timestamp = jiffies;
    // 然后标记所有缓存失效...
}
```

### 4.3 委托（Delegation）对缓存的影响

当客户端持有 write delegation 时，它可以完全控制文件的 size、change、mtime、atime 等属性（不需要询问服务器）。这在 `fs/nfs/nfs4proc.c:303` 的 `nfs4_bitmap_copy_adjust()` 中体现——根据 `cache_validity` 动态调整 GETATTR 请求的属性位图，跳过不需要从服务器获取的属性：

```c
// fs/nfs/nfs4proc.c:303
static void nfs4_bitmap_copy_adjust(__u32 *dst, const __u32 *src,
                                    struct inode *inode, unsigned long flags)
{
    if (!inode || !nfs_have_read_or_write_delegation(inode))
        return;

    // 有 delegation 时，从请求位图中移除可本地维护的属性
    if (!(cache_validity & NFS_INO_INVALID_SIZE))
        dst[0] &= ~FATTR4_WORD0_SIZE;
    if (!(cache_validity & NFS_INO_INVALID_CHANGE))
        dst[0] &= ~FATTR4_WORD0_CHANGE;
    // ...
}
```

---

## 5. 页缓存写回机制

### 5.1 写请求生命周期

NFS 写操作通过页缓存进行，整体流程如下：

```
用户 write(2)
    |
    v
nfs_file_write()
    |
    v
generic_perform_write() ---> 页缓存脏标记
    |
    v
（后台）写回触发（writeback_control / wbc）
    |
    v
nfs_writepages()
    |
    v
nfs_pageio_add_request()  // 将 nfs_page 加入 I/O 组
    |
    v
nfs_do_writepage() -> RPC WRITE 请求
    |
    v
（unstable write 返回）
    |
    v
nfs_commit_inode() -> RPC COMMIT 请求
    |
    v
（服务器 COMMIT 完成，数据落盘）
```

**核心数据结构**（`fs/nfs/write.c`）：
- `nfs_pgio_header`：I/O 操作头，通过 `nfs_wdata_cachep` slab 缓存分配（`write.c:94`）
- `nfs_commit_data`：COMMIT 操作数据，通过 `nfs_cdata_cachep` 分配（`write.c:72`）
- `nfs_io_completion`：I/O 完成通知（`write.c:47`），使用 kref 引用计数

### 5.2 拥塞控制

`nfs_server` 维护写回拥塞计数（`include/linux/nfs_fs_sb.h:151`）：

```c
// fs/nfs/write.c:291
static void nfs_folio_set_writeback(struct folio *folio)
{
    struct nfs_server *nfss = NFS_SERVER(folio->mapping->host);
    folio_start_writeback(folio);
    if (atomic_long_inc_return(&nfss->writeback) > NFS_CONGESTION_ON_THRESH)
        nfss->write_congested = 1;  // 触发拥塞
}

static void nfs_folio_end_writeback(struct folio *folio)
{
    struct nfs_server *nfss = NFS_SERVER(folio->mapping->host);
    folio_end_writeback_no_dropbehind(folio);
    if (atomic_long_dec_return(&nfss->writeback) < NFS_CONGESTION_OFF_THRESH) {
        nfss->write_congested = 0;  // 解除拥塞
        wake_up_all(&nfss->write_congestion_wait);
    }
}
```

拥塞阈值由模块参数 `nfs_congestion_kb` 控制（默认值 `nfs_congestion_kb >> (PAGE_SHIFT-10)` 页）。

### 5.3 COMMIT 两阶段提交

NFSv3/v4 的写操作默认使用 `FILE_SYNC=UNSTABLE`（数据写入服务器内存但不立即落盘），之后需要 `COMMIT` RPC 才能保证持久化：

```
WRITE (UNSTABLE) --> 服务器内存
WRITE (UNSTABLE) --> 服务器内存
...
COMMIT            --> 服务器落盘 + 返回 write_verifier
```

客户端保存 `nfs_writeverf`（写回验证符），若服务器重启则 verifier 会变化，客户端需要重新写入所有 unstable 数据。

`nfs_mds_commit_info` 结构（`include/linux/nfs_fs.h` 中 `nfs_inode.commit_info`）跟踪待 COMMIT 的请求数量，防止内存溢出。

---

## 6. NFSv4 状态管理

NFSv4 引入了有状态协议（stateful protocol），服务器需要跟踪客户端的打开文件、锁和委托状态。

### 6.1 Lease 与 renewal

NFSv4 客户端必须在 `lease_time` 内发送操作，否则服务器可以回收其状态。

**客户端 lease 续约**：
- `nfs_client.cl_renewd`（`include/linux/nfs_fs_sb.h:82`）：`struct delayed_work`，定期触发 RENEW 操作
- `NFS_CS_CHECK_LEASE_TIME`（bit 5）：标记需要检查 lease 时间的标志

```
nfs4_schedule_state_renewal()
    -> schedule_delayed_work(&clp->cl_renewd, next)
    -> nfs4_renew_state() [工作函数]
        -> nfs4_proc_renew() 或通过 SEQUENCE op 隐式续约
```

NFSv4.1 中 SEQUENCE 操作（每个 COMPOUND 的第一个操作）会隐式续约 lease，无需单独的 RENEW 操作。

### 6.2 open_owner 与 lock_owner

**客户端侧（`fs/nfs/`）**：

`nfs_open_context`（`include/linux/nfs_fs.h:98`）是对文件打开状态的封装：

```c
struct nfs_open_context {
    struct nfs_lock_context lock_context; // 包含锁 owner
    fl_owner_t flock_owner;
    struct dentry      *dentry;
    const struct cred  *cred;
    struct nfs4_state  *state;  // 对应的 NFSv4 open state
    fmode_t             mode;   // FMODE_READ / FMODE_WRITE
    unsigned long       flags;
    struct nfs4_threshold *mdsthreshold; // pNFS MDS 阈值
    struct list_head    list;   // 链接到 nfs_inode.open_files
    struct nfs_file_localio nfl; // LOCALIO 支持
};
```

`nfs4_state` 在 `fs/nfs/nfs4_fs.h` 中定义，代表一个打开状态，包含：
- `stateid`：服务器分配的状态标识符
- `open_shares`：共享访问计数
- `lock_states`：相关的锁状态链表

### 6.3 Delegation 机制

Delegation 是 NFSv4 的核心优化：服务器将文件的读或写权力委托给客户端，客户端可以在不联系服务器的情况下缓存数据和属性。

**客户端 delegation 结构**（`include/linux/nfs_fs.h:137`）：

```c
struct nfs_delegation; // 定义在 fs/nfs/delegation.h
```

`nfs_inode` 中的 `delegation` 字段（`include/linux/nfs_fs.h:259`）通过 RCU 保护（`__rcu`），支持无锁快速读。

delegation 被 recall（服务器通过反向通道回调）时触发路径：
```
CB_RECALL RPC (反向通道)
    -> nfs_async_inode_return_delegation()
    -> 清空本地缓存
    -> 发送 DELEGRETURN RPC
```

NFSv4.2 引入了属性委托（`OPEN_DELEGATE_READ_ATTRS_DELEG` / `OPEN_DELEGATE_WRITE_ATTRS_DELEG`），允许服务器把属性管理权委托给客户端。服务器端通过 CB_GETATTR 回调从客户端获取最新属性（`fs/nfsd/state.h:177` 的 `nfs4_cb_fattr`）。

### 6.4 stateid 类型与错误恢复

NFSv4 stateid 有多种类型（`fs/nfs/nfs4proc.c:489`）：

```c
static const nfs4_stateid *
nfs4_recoverable_stateid(const nfs4_stateid *stateid)
{
    switch (stateid->type) {
    case NFS4_OPEN_STATEID_TYPE:       // 打开状态
    case NFS4_LOCK_STATEID_TYPE:       // 锁状态
    case NFS4_DELEGATION_STATEID_TYPE: // delegation 状态
        return stateid;  // 这些类型的错误可以恢复
    default:
        break;
    }
    return NULL;  // 其他类型不可恢复
}
```

**错误恢复矩阵**（`fs/nfs/nfs4proc.c:503`）：

| 错误码 | 恢复动作 |
|--------|----------|
| `NFS4ERR_EXPIRED` / `NFS4ERR_BAD_STATEID` | 查找并恢复相关 state |
| `NFS4ERR_OPENMODE` | 返回 delegation，重新 OPEN |
| `NFS4ERR_STALE_STATEID` / `NFS4ERR_STALE_CLIENTID` | 触发 lease 恢复 |
| `NFS4ERR_BADSESSION` / `NFS4ERR_BADSLOT` | 触发 session 恢复（v4.1） |
| `NFS4ERR_MOVED` | 触发文件系统迁移恢复 |
| `NFS4ERR_DELAY` / `NFS4ERR_GRACE` | 指数退避重试 |

---

## 7. NFSv4.1/4.2 高级特性

### 7.1 Session 机制与 COMPOUND 操作

NFSv4.1 引入 session 机制，解决 NFSv4.0 的重传幂等性问题，并支持多连接并发。

**客户端 session 结构**（`fs/nfs/nfs4session.h:63`）：

```c
struct nfs4_session {
    struct nfs4_sessionid   sess_id;     // 128 位会话 ID
    u32                     flags;
    unsigned long           session_state;

    struct nfs4_channel_attrs fc_attrs;  // 前向通道属性
    struct nfs4_slot_table   fc_slot_table; // 前向通道 slot 表
    struct nfs4_channel_attrs bc_attrs;  // 反向通道属性
    struct nfs4_slot_table   bc_slot_table; // 反向通道 slot 表

    struct nfs_client       *clp;
};
```

每个 COMPOUND 操作都必须以 SEQUENCE 操作开头，SEQUENCE 携带 session ID、slot ID 和 sequenceid，服务器据此判断重传幂等性。

**COMPOUND 操作典型结构**：
```
SEQUENCE | PUTFH | GETATTR          （stat 文件）
SEQUENCE | PUTFH | OPEN | GETATTR   （打开文件）
SEQUENCE | PUTFH | READ             （读取数据）
SEQUENCE | PUTFH | WRITE | GETATTR  （写入数据）
```

`nfs4_fattr_bitmap`（`fs/nfs/nfs4proc.c:211`）定义了客户端在 GETATTR 中请求的标准属性集合：

```c
const u32 nfs4_fattr_bitmap[3] = {
    FATTR4_WORD0_TYPE | FATTR4_WORD0_CHANGE | FATTR4_WORD0_SIZE |
    FATTR4_WORD0_FSID | FATTR4_WORD0_FILEID,

    FATTR4_WORD1_MODE | FATTR4_WORD1_NUMLINKS | FATTR4_WORD1_OWNER |
    FATTR4_WORD1_OWNER_GROUP | FATTR4_WORD1_RAWDEV |
    FATTR4_WORD1_SPACE_USED | FATTR4_WORD1_TIME_ACCESS |
    FATTR4_WORD1_TIME_CREATE | FATTR4_WORD1_TIME_METADATA |
    FATTR4_WORD1_TIME_MODIFY | FATTR4_WORD1_MOUNTED_ON_FILEID,
    // Word2 仅在启用 SECURITY_LABEL 时包含 FATTR4_WORD2_SECURITY_LABEL
};
```

### 7.2 Slot 表管理

Slot 表是 NFSv4.1 并发控制的核心（`fs/nfs/nfs4session.h:39`）：

```c
struct nfs4_slot_table {
    struct nfs4_session    *session;
    struct nfs4_slot       *slots;          // slot 数组
    unsigned long   used_slots[SLOT_TABLE_SZ]; // 已用 slot 位图
    spinlock_t      slot_tbl_lock;
    struct rpc_wait_queue slot_tbl_waitq;  // 等待空闲 slot

    u32     max_slots;             // 最大 slot 数（服务器限制）
    u32     max_slotid;
    u32     highest_used_slotid;   // 发送给服务器用于动态调整
    u32     target_highest_slotid; // 目标 slotid（服务器通告）

    /* 自适应算法的一阶/二阶导数 */
    s32     d_target_highest_slotid;
    s32     d2_target_highest_slotid;
};
```

每个 slot 有独立的 sequenceid（`nfs4_slot.seq_nr`），服务器用其检测重传。最大 slot 数：客户端 `NFS4_MAX_SLOT_TABLE = 1024`（`nfs4session.h:14`），服务端 `NFSD_MAX_SLOTS_PER_SESSION = 2048`（`state.h:280`）。

### 7.3 pNFS 并行 NFS 架构

pNFS（RFC 5661 第 12 章）允许客户端直接与数据服务器（DS）通信，绕过 MDS（元数据服务器）。

```
pNFS 架构：

NFS 客户端
    |               +--------+
    | COMPOUND      |  MDS   |  元数据服务器（标准 NFS 服务）
    | (LAYOUTGET)   | (nfsd) |
    +-------------> +--------+
    |
    | 获得 layout（文件数据分布信息）
    |
    +---> 直接 I/O -----> DS1（数据服务器 1）
    +---> 直接 I/O -----> DS2（数据服务器 2）
    +---> 直接 I/O -----> DS3（数据服务器 3）
```

**客户端 pNFS 核心结构**（`fs/nfs/pnfs.h`）：

```c
// fs/nfs/pnfs.h:70
struct pnfs_layout_segment {
    struct list_head    pls_list;
    struct list_head    pls_lc_list;    // layoutcommit 列表
    struct list_head    pls_commits;
    struct pnfs_layout_range pls_range; // 覆盖的文件范围
    refcount_t          pls_refcount;
    u32                 pls_seq;
    unsigned long       pls_flags;      // NFS_LSEG_VALID/ROC/LAYOUTCOMMIT...
    struct pnfs_layout_hdr *pls_layout;
};

// fs/nfs/pnfs.h:131
struct pnfs_layoutdriver_type {
    const u32   id;    // LAYOUT4_NFSV4_1_FILES / LAYOUT4_FLEX_FILES 等
    const char *name;
    // ...
    struct pnfs_layout_segment *(*alloc_lseg)(...);
    void (*free_lseg)(...);
    enum pnfs_try_status (*read_pagelist)(...);  // 直接读数据
    enum pnfs_try_status (*write_pagelist)(...); // 直接写数据
};
```

布局类型（layout type）：
- `LAYOUT4_NFSV4_1_FILES`：文件布局（带状分布）
- `LAYOUT4_FLEX_FILES`：灵活文件布局（RFC 8435）
- `LAYOUT4_BLOCK_VOLUME`：块设备布局
- `LAYOUT4_OSD2_OBJECTS`：对象布局

`nfs_inode.layout`（`include/linux/nfs_fs.h:263`）指向当前文件的布局头，通过 `nfs4_inode.rwsem` 保护。

---

## 8. 目录缓存与 nfs_readdir

目录缓存通过页缓存实现，每个目录文件使用 `nfs_dir_aops`（`fs/nfs/dir.c:71`）。

**目录操作接口**（`fs/nfs/dir.c:62`）：

```c
const struct file_operations nfs_dir_operations = {
    .llseek         = nfs_llseek_dir,
    .read           = generic_read_dir,
    .iterate_shared = nfs_readdir,   // 迭代目录项
    .open           = nfs_opendir,
    .release        = nfs_closedir,
    .fsync          = nfs_fsync_dir,
};
```

**目录打开上下文**（`include/linux/nfs_fs.h:119`）：

```c
struct nfs_open_dir_context {
    struct list_head    list;           // 链接到 nfs_inode.open_files
    atomic_t            cache_hits;     // 缓存命中计数
    atomic_t            cache_misses;   // 缓存未命中计数
    unsigned long       attr_gencount;  // 用于检测目录元数据变化
    __be32  verf[NFS_DIR_VERIFIER_SIZE]; // cookie verifier（NFSv3/v4）
    __u64   dir_cookie;    // 当前读取位置（服务器 cookie）
    __u64   last_cookie;
    pgoff_t page_index;    // 当前页缓存索引
    unsigned int dtsize;   // READDIR 请求大小（动态调整）
    bool    force_clear;   // 强制清除缓存
    bool    eof;           // 已到达目录末尾
};
```

**NFSv4 READDIR 特殊处理**（`fs/nfs/nfs4proc.c:343`）：

NFSv4 服务器不返回 `.` 和 `..` 条目，客户端需要在用户空间伪造这两个条目：

```c
static void nfs4_setup_readdir(u64 cookie, __be32 *verifier, ...)
{
    // cookie 0 和 1 分别对应 '.' 和 '..'
    // cookie >= 2 才是真正的服务器数据
    if (cookie > 2) {
        readdir->cookie = cookie;
        return;
    }
    // 在页缓存中手动构建 '.' 和 '..' 的 XDR 编码条目
    // cookie=0 -> '.'  (cookie 1 in reply)
    // cookie=1 -> '..' (cookie 2 in reply)
}
```

**目录缓存失效条件**：
1. `cache_validity` 包含 `NFS_INO_INVALID_DATA`
2. `nfs_inode.ooo`（out-of-order reply）表非空时（打开目录时检测）
3. cookie verifier 发生变化（服务器重启或目录结构大变）

---

## 9. NFS 服务端（nfsd）

### 9.1 nfsd_file 文件缓存

`nfsd_file`（`fs/nfsd/filecache.h:37`）是服务端对打开文件的封装，通过 rhashtable 按 inode 指针哈希缓存：

```c
struct nfsd_file {
    struct rhlist_head  nf_rlist;    // rhashtable 节点
    void               *nf_inode;   // inode 指针（仅作 key，不持引用）
    struct file        *nf_file;    // 实际打开的文件
    const struct cred  *nf_cred;    // 打开文件的凭证
    struct net         *nf_net;

    unsigned long   nf_flags;       // HASHED/PENDING/REFERENCED/GC/RECENT
    refcount_t      nf_ref;         // 引用计数
    unsigned char   nf_may;         // MAY_READ/MAY_WRITE 权限

    struct nfsd_file_mark  *nf_mark; // fsnotify 标记（用于感知文件关闭）
    struct list_head        nf_lru;  // LRU 链表
    ktime_t                 nf_birthtime; // 创建时间

    /* DirectIO 对齐信息 */
    u32     nf_dio_mem_align;
    u32     nf_dio_offset_align;
};
```

注意 `nf_inode` 是 `void *` 而非 `struct inode *`——这是有意为之：nfsd 不通过 `nf_inode` 引用 inode，只用于哈希 key 比较，避免循环引用。

**文件缓存获取接口**（`fs/nfsd/filecache.h:75`）：
- `nfsd_file_acquire_gc()`：获取带 GC 的 nfsd_file（正常路径）
- `nfsd_file_acquire()`：获取不带 GC 的 nfsd_file
- `nfsd_file_acquire_opened()`：利用已有打开的 `struct file`
- `nfsd_file_acquire_local()`：LOCALIO 快速路径

### 9.2 NFSv4 服务端状态机

服务端状态核心基类 `nfs4_stid`（`fs/nfsd/state.h:112`）：

```c
struct nfs4_stid {
    refcount_t      sc_count;

    // 类型（在 cl_lock 下设置后不再变化）
    unsigned short  sc_type;    // SC_TYPE_OPEN/LOCK/DELEG/LAYOUT
    unsigned short  sc_status;  // CLOSED/REVOKED/ADMIN_REVOKED/FREED...

    stateid_t       sc_stateid;  // 状态标识符（generation + clientid + stateowner_id）
    spinlock_t      sc_lock;
    struct nfs4_client  *sc_client;
    struct nfs4_file    *sc_file;  // 对应的 nfs4_file
    void (*sc_free)(struct nfs4_stid *); // 析构函数
};
```

**stateid 格式**（`fs/nfsd/state.h:55`）：
```c
typedef struct {
    u32             si_generation;   // 每次修改递增
    stateid_opaque_t si_opaque;      // { clientid.cl_boot, clientid.cl_id, owner_id }
} stateid_t;
```

**状态类型层次**：
```
nfs4_stid (基类)
    |
    +-- nfs4_ol_stateid (open/lock stateid)
    |       |-- nfs4_openowner -> nfs4_stateowner
    |       |-- nfs4_lockowner -> nfs4_stateowner
    |       |-- st_access_bmap (共享访问位图)
    |       +-- st_deny_bmap   (共享拒绝位图)
    |
    +-- nfs4_delegation
    |       |-- dl_stid (嵌入的 nfs4_stid)
    |       |-- dl_type (READ/WRITE/READ_ATTRS_DELEG/WRITE_ATTRS_DELEG)
    |       |-- dl_recall (CB_RECALL 回调)
    |       +-- dl_cb_fattr (CB_GETATTR 属性)
    |
    +-- nfs4_layout_stateid (pNFS)
```

**共享访问/拒绝位图操作**（`fs/nfsd/nfs4state.c:430`）：

服务端用位图而非计数器追踪 OPEN 的 share access/deny 模式，以便准确检测非法 DOWNGRADE：

```c
// NONE=1<<0, READ=1<<1, WRITE=1<<2, BOTH=1<<3
static inline void set_access(u32 access, struct nfs4_ol_stateid *stp)
{
    unsigned char mask = 1 << access;
    stp->st_access_bmap |= mask;
}

static inline bool test_access(u32 access, struct nfs4_ol_stateid *stp)
{
    unsigned char mask = 1 << access;
    return (bool)(stp->st_access_bmap & mask);
}
```

### 9.3 nfs4_client 与会话管理

服务端的 `nfs4_client`（`fs/nfsd/state.h:448`）对应一个 NFSv4 客户端实例：

```c
struct nfs4_client {
    struct list_head    cl_idhash;      // 按 clientid 哈希
    struct rb_node      cl_namenode;    // 按客户端名字（opaque string）排序
    struct list_head    cl_openowners;  // openowner 链表
    struct idr          cl_stateids;    // stateid ID -> nfs4_stid 映射
    struct list_head    cl_delegations; // delegation 链表
    struct list_head    cl_revoked;     // 已撤销但未确认的状态（v4.1）

    struct xdr_netobj   cl_name;        // 客户端提交的不透明标识符
    nfs4_verifier       cl_verifier;    // 客户端提交的 verifier
    time64_t            cl_time;        // 最后 lease 续约时间（=0 表示已过期）

    clientid_t          cl_clientid;    // 服务器生成的 clientid
    nfs4_verifier       cl_confirm;     // 服务器生成的 confirm verifier

    /* 回调通道（v4.0/v4.1） */
    struct nfs4_cb_conn  cl_cb_conn;
    struct rpc_clnt     *cl_cb_client;  // 回调 RPC 客户端
    int                  cl_cb_state;   // CB_UP/CB_UNKNOWN/CB_DOWN/CB_FAULT

    /* v4.1 */
    struct list_head    cl_sessions;    // nfsd4_session 链表
    atomic_t            cl_rpc_users;   // 正在处理 RPC 数的引用计数

    /* 状态机 */
    unsigned int        cl_state;       // NFSD4_ACTIVE/COURTESY/EXPIRABLE
    spinlock_t          cl_lock;
    struct net         *net;
};
```

**客户端生命周期状态**（`fs/nfsd/state.h:414`）：

```
NFSD4_ACTIVE    <----> NFSD4_COURTESY
                           |
                     conflict 导致
                           |
                           v
                    NFSD4_EXPIRABLE
                           |
                    laundromat 清理
                           |
                           v
                        销毁
```

- `NFSD4_COURTESY`：客户端 lease 已过期，但为了平滑处理网络抖动，暂时保留其状态（courtesy client）
- `NFSD4_EXPIRABLE`：出现资源冲突，courtesy client 必须被清理

**服务端 session**（`fs/nfsd/state.h:367`）：

```c
struct nfsd4_session {
    atomic_t        se_ref;         // 引用计数
    spinlock_t      se_lock;
    struct list_head se_hash;       // 按 sessionid 哈希
    struct list_head se_perclnt;    // 链接到 nfs4_client.cl_sessions
    struct nfs4_client *se_client;

    struct nfs4_sessionid se_sessionid;
    struct nfsd4_channel_attrs se_fchannel; // 前向通道属性
    struct xarray   se_slots;       // 前向通道 slot 存储（xarray）
    u32             se_cb_slot_avail;  // 可用反向通道 slot 位图
    bool            se_dead;        // 会话已销毁标记
};
```

服务端 slot（`fs/nfsd/state.h:288`）包含 `sl_seqid`、`sl_status` 和缓存的回复数据 `sl_data[]`，用于实现幂等重传。

### 9.4 文件句柄编解码

NFS 文件句柄（filehandle）是服务器分配的不透明 ID，用于唯一标识文件系统对象。服务端的核心处理在 `fs/nfsd/nfsfh.c`。

**文件句柄验证路径**（`fs/nfsd/nfsfh.c:28`）：

```c
// 检查 dentry 是否在导出路径下（用于 subtree check）
static int nfsd_acceptable(void *expv, struct dentry *dentry)
{
    struct svc_export *exp = expv;
    if (exp->ex_flags & NFSEXP_NOSUBTREECHECK)
        return 1;  // 无子树检查，直接接受

    // 向上遍历 dentry 树，验证是否在导出路径下
    // 并检查每一级是否有执行权限
    tdentry = dget(dentry);
    while (tdentry != exp->ex_path.dentry && !IS_ROOT(tdentry)) {
        parent = dget_parent(tdentry);
        err = inode_permission(&nop_mnt_idmap, d_inode(parent), MAY_EXEC);
        ...
    }
}
```

**文件类型检查**（`fs/nfsd/nfsfh.c:64`）：

```c
static inline __be32
nfsd_mode_check(struct dentry *dentry, umode_t requested)
{
    // 精确匹配类型，不匹配时返回合适的 NFS 错误码
    // EISDIR / ENOTDIR / nfserr_symlink / nfserr_wrong_type
}
```

文件句柄编码通过 `exportfs` 的 `encode_fh()` 接口实现，不同文件系统提供各自的实现。解码时通过 `fh_to_dentry()` 将句柄转回 dentry。

### 9.5 nfsd4_compound 操作处理

NFSv4 所有请求都通过 `COMPOUND` 操作封装，可一次携带多个子操作。

```
最大操作数/compound：NFSD_MAX_OPS_PER_COMPOUND = 200
最大版本：NFSD_SUPPORTED_MINOR_VERSION = 2 （即 NFSv4.2）
```

nfsd4 compound 处理流程（`fs/nfsd/nfs4proc.c`）：

```
nfsd4_proc_compound()
    |
    +-- 解码整个 compound（XDR decode）
    |
    +-- 循环处理每个操作：
    |       |
    |       +-- SEQUENCE: 验证 slot/seqid，查找 session
    |       |     -> nfsd4_sequence()
    |       |
    |       +-- PUTFH: 切换当前文件句柄
    |       |     -> nfsd4_putfh()
    |       |
    |       +-- OPEN: 创建 openowner + nfs4_ol_stateid
    |       |     -> nfsd4_open()
    |       |
    |       +-- READ/WRITE: 通过 nfsd_file 执行 I/O
    |       |     -> nfsd4_read() / nfsd4_write()
    |       |
    |       +-- CLOSE: 释放 open stateid
    |             -> nfsd4_close()
    |
    +-- 编码回复（XDR encode）
    |
    +-- 更新 slot 缓存（用于幂等重传）
```

**XDR 编码辅助函数**（`fs/nfsd/xdr4.h`）提供了大量内联辅助：

```c
// 编码 bool 类型（4 字节）
nfsd4_encode_bool(xdr, val)

// 编码 uint32（4 字节）
nfsd4_encode_uint32_t(xdr, val)

// 编码 uint64（8 字节，大端序）
nfsd4_encode_uint64_t(xdr, val)

// 编码固定长度不透明数据（含填充到 4 字节对齐）
nfsd4_encode_opaque_fixed(xdr, data, size)
```

---

## 10. 关键路径性能分析

### 读路径（cache hit）

```
用户 read(2)
  -> nfs_file_read()
  -> generic_file_read_iter()  [检查 page cache]
  -> 缓存命中：直接从 page cache 返回

  开销：~100ns（无 RPC）
```

### 读路径（cache miss）

```
用户 read(2)
  -> nfs_file_read()
  -> nfs_readpages() / nfs_readpage()
  -> nfs_start_io_read()
  -> RPC READ（网络 RTT）
  -> 回填 page cache

  开销：网络 RTT + 服务器处理时间
```

### 写路径（unstable write + commit）

```
用户 write(2) -> page cache 脏标记       ~200ns
writeback 触发 -> RPC WRITE (unstable)  网络 RTT
RPC COMMIT                               网络 RTT
总计 ~2 * RTT
```

### pNFS 写路径

```
LAYOUTGET (一次性) -> 获取 layout         网络 RTT (MDS)
后续所有写 -> 直接访问 DS                 网络 RTT (DS)
LAYOUTCOMMIT (收尾) -> 通知 MDS           网络 RTT (MDS)
```

### 关键锁分析

| 锁 | 保护对象 | 竞争程度 |
|----|----------|----------|
| `inode->i_lock` | `nfs_inode.cache_validity` | 高（读写路径均触发） |
| `nfs_server.delegations_lock` | delegation 哈希表 | 中 |
| `nfs4_client.cl_lock` | stateid IDR、session 列表 | 中 |
| `nn->client_lock` | 全局 client 哈希表 | 低（仅创建/销毁时） |
| `state_lock`（nfsd）| del_recall_lru、file hash | 高（服务端 I/O 路径） |
| `rpc_xprt.transport_lock` | 发送队列、slot 分配 | 极高（每次 RPC） |

---

## 11. VFS 接口实现详解

### 11.1 文件操作接口（file_operations）

NFS 为普通文件和 NFSv4 文件分别注册了操作表。

**NFSv2/v3 通用文件操作**（`fs/nfs/file.c:952`）：

```c
const struct file_operations nfs_file_operations = {
    .read_iter      = nfs_file_read,
    .write_iter     = nfs_file_write,
    .mmap_prepare   = nfs_file_mmap_prepare,
    .open           = nfs_file_open,
    .flush          = nfs_file_flush,
    .release        = nfs_file_release,
    .fsync          = nfs_file_fsync,
    .lock           = nfs_lock,
    .flock          = nfs_flock,
    .splice_read    = nfs_file_splice_read,
    .splice_write   = iter_file_splice_write,
    .check_flags    = nfs_check_flags,
    .setlease       = nfs4_setlease,
};
```

**NFSv4 文件操作**（`fs/nfs/nfs4file.c:436`）额外增加了 NFSv4.2 特有操作：

```c
const struct file_operations nfs4_file_operations = {
    .read_iter      = nfs_file_read,
    .write_iter     = nfs_file_write,
    .mmap_prepare   = nfs_file_mmap_prepare,
    .open           = nfs4_file_open,
    .flush          = nfs4_file_flush,   // 与 v3 不同：处理 delegation 刷新
    .release        = nfs_file_release,
    .fsync          = nfs_file_fsync,
    .lock           = nfs_lock,
    .flock          = nfs_flock,
    .splice_read    = nfs_file_splice_read,
    .splice_write   = iter_file_splice_write,
    .check_flags    = nfs_check_flags,
    .setlease       = nfs4_setlease,
#ifdef CONFIG_NFS_V4_2
    .copy_file_range = nfs4_copy_file_range,  // NFSv4.2 服务端复制
    .llseek          = nfs4_file_llseek,       // NFSv4.2 SEEK（hole/data）
    .fallocate       = nfs42_fallocate,         // NFSv4.2 ALLOCATE/DEALLOCATE
    .remap_file_range = nfs42_remap_file_range, // NFSv4.2 CLONE
#else
    .llseek          = nfs_file_llseek,
#endif
    .fop_flags      = FOP_DONTCACHE,   // 禁止内核统一 drop-behind
};
```

`FOP_DONTCACHE` 标志（`fs/nfs/nfs4file.c:464`）告知 VFS 不要在 NFS 文件关闭时主动丢弃页缓存，让 NFS 自己管理缓存策略。

**文件打开流程**（`fs/nfs/file.c:63`）：

```c
nfs_file_open(struct inode *inode, struct file *filp)
{
    // 1. 检查 O_DIRECT/O_SYNC 等标志合法性
    res = nfs_check_flags(filp->f_flags);

    // 2. 创建 nfs_open_context，分配凭证
    res = nfs_open(inode, filp);

    // 3. 若成功，启用 O_DIRECT 支持
    if (res == 0)
        filp->f_mode |= FMODE_CAN_ODIRECT;
}
```

NFSv4 的 `nfs4_file_open`（`fs/nfs/nfs4file.c`）额外执行 OPEN 操作，向服务器申请 open stateid，处理 delegation 授予等。

### 11.2 address_space_operations 与页缓存

NFS 文件的 address_space_operations 控制如何在页缓存和网络之间传输数据（`fs/nfs/file.c:618`）：

```c
const struct address_space_operations nfs_file_aops = {
    .read_folio        = nfs_read_folio,      // 同步读取单个 folio
    .readahead         = nfs_readahead,        // 异步预读多个 folio
    .dirty_folio       = filemap_dirty_folio,  // 标记 folio 为脏（标准实现）
    .writepages        = nfs_writepages,       // 触发写回
    .write_begin       = nfs_write_begin,      // 写操作开始（锁 folio）
    .write_end         = nfs_write_end,        // 写操作结束（标脏）
    .invalidate_folio  = nfs_invalidate_folio, // 使 folio 无效
    .release_folio     = nfs_release_folio,    // 释放 folio
    .migrate_folio     = nfs_migrate_folio,    // 内存迁移
    .launder_folio     = nfs_launder_folio,    // 等待写回完成
    .is_dirty_writeback = nfs_check_dirty_writeback,
    .error_remove_folio = generic_error_remove_folio,
    .swap_activate     = nfs_swap_activate,    // swap over NFS 支持
    .swap_deactivate   = nfs_swap_deactivate,
    .swap_rw           = nfs_swap_rw,
};
```

**写操作时序**：

```
write_begin()
    -> folio = grab_cache_folio_write_begin()   // 找到/分配 folio
    -> nfs_flush_incompatible()                  // 刷新不兼容的写请求
    -> nfs_wait_on_requests()                    // 等待同一范围的旧请求

write_end()
    -> nfs_update_folio()                        // 合并到待写请求
    -> filemap_dirty_folio()                     // 标记脏，触发后续 writeback
```

**mmap 写入**通过 `nfs_vm_page_mkwrite()`（`fs/nfs/file.c:641`）处理，在使页面可写前强制刷新冲突范围。

### 11.3 inode_operations 层次

NFS inode 操作分为文件和目录两种：

```
nfs_inode_operations（普通文件）:
  .getattr      = nfs_getattr       -- GETATTR RPC
  .setattr      = nfs_setattr       -- SETATTR RPC
  .permission   = nfs_permission    -- ACCESS RPC（带本地缓存）
  .listxattr    = nfs4_listxattr    -- LISTXATTRS（v4.2）
  .get_inode_acl = nfs4_get_acl     -- GETATTR(ACL)

nfs_dir_inode_operations（目录）:
  .create       = nfs_create        -- CREATE RPC
  .lookup       = nfs_lookup        -- LOOKUP RPC
  .link         = nfs_link          -- LINK RPC
  .unlink       = nfs_unlink        -- REMOVE RPC
  .symlink      = nfs_symlink       -- SYMLINK RPC
  .mkdir        = nfs_mkdir         -- MKDIR / CREATE(directory)
  .rmdir        = nfs_rmdir         -- REMOVE(directory)
  .rename       = nfs_rename        -- RENAME RPC
  .permission   = nfs_permission
```

`nfs_getattr`（`fs/nfs/inode.c:982`）是一个复杂函数，因为它需要决定是否发起 RPC：

```
nfs_getattr()
  -> 若有 delegation 且 cache 有效: 直接从 nfs_inode 填充 stat
  -> 若启用 READDIRPLUS 且是目录: 允许用缓存的 attr
  -> 其他情况: nfs_revalidate_inode() -> GETATTR RPC
  -> 填充 kstat（包括 btime、NFS 特有字段）
```

### 11.4 close-to-open 语义实现

NFS close-to-open（CTO）语义保证：一个客户端 `close()` 后，另一个客户端 `open()` 能看到最新数据。

**实现机制**（`fs/nfs/nfs4file.c:111`）：

```c
static int nfs4_file_flush(struct file *file, fl_owner_t id)
{
    struct inode *inode = file_inode(file);

    if ((file->f_mode & FMODE_WRITE) == 0)
        return 0;

    /* 若持有 write delegation 且不需要在 close 时强制刷新（如通过
     * delegation 保证缓存一致性），则只启动异步写而不等待 COMMIT */
    if (!nfs4_delegation_flush_on_close(inode))
        return filemap_fdatawrite(file->f_mapping);

    /* 否则执行全量写回 + COMMIT，确保数据落到服务器持久存储 */
    since = filemap_sample_wb_err(file->f_mapping);
    nfs_wb_all(inode);
    return filemap_check_wb_err(file->f_mapping, since);
}
```

不持有 delegation 时，`nfs_file_flush`（NFSv3 路径，`fs/nfs/file.c:141`）也调用 `nfs_wb_all()` 等待所有写入完成并 COMMIT。

**open 时的数据重验证**（`fs/nfs/file.c:159`）：

```c
ssize_t nfs_file_read(struct kiocb *iocb, struct iov_iter *to)
{
    // O_DIRECT 走单独路径
    if (iocb->ki_flags & IOCB_DIRECT)
        return nfs_file_direct_read(iocb, to, false);

    // 加共享 I/O 锁（与 write/invalidate 互斥）
    result = nfs_start_io_read(inode);

    // 重验证 mapping（可能触发 GETATTR）
    result = nfs_revalidate_mapping(inode, iocb->ki_filp->f_mapping);
    if (!result) {
        result = generic_file_read_iter(iocb, to);
    }
    nfs_end_io_read(inode);
}
```

`nfs_revalidate_mapping()` 检查 `NFS_INO_INVALID_DATA` 标志，若被设置则使 page cache 无效并触发重新读取，这正是 CTO 的核心机制。

---

## 12. NFS 数据读取与预读机制

### 12.1 nfs_readahead 实现

NFS 实现了 VFS `readahead` 接口（`fs/nfs/read.c:406`），在缺页时批量预取数据：

```c
void nfs_readahead(struct readahead_control *ractl)
{
    struct nfs_pageio_descriptor pgio;
    struct nfs_open_context *ctx;
    unsigned int nr_pages = readahead_count(ractl);

    // STALE inode 不预读
    if (NFS_STALE(inode))
        goto out;

    // 优先使用 netfs/fscache 路径（启用 fscache 时）
    ret = nfs_netfs_readahead(ractl);
    if (!ret)
        goto out;

    // 初始化 pageio 描述符（可被 pNFS 覆写 pg_ops）
    nfs_pageio_init_read(&pgio, inode, false,
                         &nfs_async_read_completion_ops);

    // 逐个 folio 加入 I/O 组（合并相邻请求）
    while ((folio = readahead_folio(ractl)) != NULL) {
        ret = nfs_read_add_folio(&pgio, ctx, folio);
        if (ret)
            break;
    }

    // 触发合并后的 RPC READ 请求
    nfs_pageio_complete_read(&pgio);

    // 更新 delegation 跟踪的 atime
    nfs_update_delegated_atime(inode);
}
```

预读的关键参数由 VFS `readahead_control` 决定，包含预读窗口起始页和页数。NFS 将多个相邻 folio 合并为一个大的 RPC READ 请求，减少 RPC 往返次数。

### 12.2 nfs_pgio_header 与 I/O 聚合

`nfs_pgio_header`（`include/linux/nfs_fs.h`）是读写 I/O 的核心容器：

```
nfs_pgio_header
    |-- rw_mode:    FMODE_READ / FMODE_WRITE
    |-- args:       nfs_pgio_args（XDR 参数）
    |-- res:        nfs_pgio_res（XDR 返回值）
    |-- completion_ops: 完成回调
    |-- rw_ops:     nfs_rw_read_ops / nfs_rw_write_ops
    +-- pages[]:    folio 数组（要读/写的页）
```

`nfs_pageio_descriptor` 负责将多个单页请求聚合：

```c
// fs/nfs/read.c:68
void nfs_pageio_init_read(struct nfs_pageio_descriptor *pgio,
                           struct inode *inode, bool force_mds,
                           const struct nfs_pgio_completion_ops *compl_ops)
{
    struct nfs_server *server = NFS_SERVER(inode);
    const struct nfs_pageio_ops *pg_ops = &nfs_pgio_rw_ops;

    // pNFS 可以替换 pg_ops，走 DS 直接 I/O
#if IS_ENABLED(CONFIG_NFS_V4)
    if (server->pnfs_curr_ld && !force_mds)
        pg_ops = server->pnfs_curr_ld->pg_read_ops;
#endif
    nfs_pageio_init(pgio, inode, pg_ops, compl_ops,
                    &nfs_rw_read_ops, server->rsize, 0);
}
```

聚合的最大请求大小受 `server->rsize`（挂载时配置，默认 1MB）和传输层 `max_payload` 限制。

### 12.3 fscache 集成

NFS 通过 `netfs_inode`（`nfs_inode.netfs`）集成了内核网络文件系统缓存（fscache/cachefiles）：

```
nfs_readahead()
    -> nfs_netfs_readahead(ractl)
        -> netfs_readahead()           // netfs 层处理
            -> nfs_netfs_read_folio()  // 缓存未命中时回调
                -> nfs_do_read_folio() // 真正的 RPC 读
```

fscache 以磁盘作为二级缓存，减少重复的跨网络读取。挂载时通过 `fscache=yes` 或 `fscache=<tag>` 启用（`fs/nfs/fs_context.c:Opt_fscache`）。

---

## 13. 挂载选项解析（fs_context）

### 13.1 nfs_fs_context 结构体

`nfs_fs_context`（`fs/nfs/internal.h:94`）承载所有挂载参数，由 `nfs_init_fs_context()` 分配，`nfs_get_tree()` 使用：

```c
struct nfs_fs_context {
    bool            internal;       // 是否为内部克隆挂载
    bool            need_mount;     // 是否需要执行 MOUNT 协议
    unsigned int    flags;          // NFS_MOUNT_* 标志集合
    unsigned int    rsize, wsize;   // 读写大小
    unsigned int    timeo, retrans; // 超时和重传次数
    unsigned int    acregmin, acregmax;
    unsigned int    acdirmin, acdirmax;
    unsigned int    version;        // NFS 版本（2/3/4）
    unsigned int    minorversion;   // NFSv4 次版本（0/1/2）
    struct nfs_auth_info auth_info; // 认证方式列表
    struct xprtsec_parms xprtsec;   // TLS 参数
    char            *client_address;// NFSv4 客户端地址
    char            *fscache_uniq;  // fscache 唯一标识
    unsigned short  protofamily;    // AF_INET / AF_INET6
    int             lock_status;    // NFS_LOCK_LOCK / NFS_LOCK_NOLOCK

    /* 服务器连接信息 */
    struct {
        struct sockaddr_storage address;
        char    *hostname;
        char    *export_path;
        int     port;
        unsigned short protocol;    // XPRT_TRANSPORT_TCP/UDP/RDMA
        unsigned short nconnect;    // 并发连接数（nconnect=N）
        unsigned short max_connect; // 多路径最大连接数
    } nfs_server;

    /* mountd 服务信息 */
    struct {
        struct sockaddr_storage address;
        char    *hostname;
        u32     version;
        int     port;
        unsigned short protocol;
    } mount_server;

    struct nfs_fh   *mntfh;         // 根文件句柄
    struct nfs_server *server;      // 已创建的 nfs_server
    struct nfs_subversion *nfs_mod; // 协议版本模块
};
```

### 13.2 选项解析流程

挂载选项通过 `fs_parser` 框架解析（`fs/nfs/fs_context.c`）：

```
mount("nfs", ..., "vers=4.2,proto=rdma,sec=krb5p,nconnect=4")
    |
    v
nfs_init_fs_context()          -- 分配并初始化 nfs_fs_context
    |
    v
nfs_fs_context_parse_param()   -- 逐个解析选项
    |
    +-- Opt_vers  -> nfs_parse_version_string()
    |                  -> ctx->version=4, ctx->minorversion=2
    |
    +-- Opt_proto -> 设置 ctx->nfs_server.protocol = XPRT_TRANSPORT_RDMA
    |
    +-- Opt_sec   -> nfs_parse_security_flavors()
    |                  -> 添加 RPC_AUTH_GSS_KRB5P 到 auth_info
    |
    +-- Opt_nconnect -> ctx->nfs_server.nconnect = 4
    |
    v
nfs_get_tree()
    |
    +-- nfs_try_mount_request()  -- 执行 MOUNT 协议（NFSv3）
    |     或
    +-- nfs4_try_get_tree()      -- 执行 EXCHANGE_ID + CREATE_SESSION
    |
    v
nfs_get_tree_common()
    -> nfs_get_cache_cookie()
    -> sget_fc() -> nfs_set_super()
```

### 13.3 nconnect 与多连接

`nconnect=N`（`fs/nfs/fs_context.c:Opt_nconnect`）允许 NFS 客户端在同一服务器上建立多条 TCP 连接，提升并发性能：

```
                    +--> TCP 连接 1 (slot 0..255)
NFS 客户端          |
(rpc_clnt)  --------+--> TCP 连接 2 (slot 256..511)
                    |
                    +--> TCP 连接 3 (slot 512..767)
                    |
                    +--> TCP 连接 4 (slot 768..1023)
```

实现位于 `net/sunrpc/xprtmultipath.c`，通过 `rpc_xprt_switch` 在多个传输间轮询。最大值 `NFS_MAX_CONNECTIONS = 16`（`fs/nfs/fs_context.c:34`）。

### 13.4 TLS 传输安全（xprtsec）

NFSoTLS 基于 RFC 9289，通过 `xprtsec=tls|mtls` 挂载选项启用（`fs/nfs/fs_context.c:nfs_parse_xprtsec_policy`）：

| 选项 | 策略常量 | 含义 |
|------|----------|------|
| `xprtsec=none` | `RPC_XPRTSEC_NONE` | 不加密（默认） |
| `xprtsec=tls`  | `RPC_XPRTSEC_TLS_ANON` | TLS 匿名（服务器验证） |
| `xprtsec=mtls` | `RPC_XPRTSEC_TLS_X509` | 双向 TLS（需证书） |

TLS 握手通过内核 TLS 子系统（`net/tls/`）和 `tlshd` 用户态守护进程配合完成（`net/sunrpc/auth_tls.c`）。

---

## 14. NFSv4 状态恢复机制

### 14.1 状态管理器（state manager）

`nfs4_state_manager()`（`fs/nfs/nfs4state.c:2516`）是 NFSv4 客户端的核心恢复逻辑，在独立内核线程中运行：

```c
static void nfs4_state_manager(struct nfs_client *clp)
{
    /* 使用 GFP_NOFS 防止死锁（writeback 期间不能发起新 NFS 请求） */
    memflags = memalloc_nofs_save();

    do {
        /* 按优先级检查恢复标志 */
        if (test_bit(NFS4CLNT_PURGE_STATE, &clp->cl_state)) {
            // 清除所有状态（服务器不认识此 clientid）
            nfs4_purge_lease(clp);
        }
        if (test_bit(NFS4CLNT_LEASE_EXPIRED, &clp->cl_state)) {
            // lease 过期：重新执行 SETCLIENTID/EXCHANGE_ID
            nfs4_reclaim_lease(clp);
        }
        if (test_and_clear_bit(NFS4CLNT_SESSION_RESET, ...)) {
            // NFSv4.1：DESTROY_SESSION + CREATE_SESSION
            nfs4_reset_session(clp);
        }
        if (test_bit(NFS4CLNT_RECLAIM_REBOOT, ...)) {
            // 服务器重启后重声明（grace period 内）
            nfs4_do_reclaim(clp, reboot_recovery_ops);
        }
        if (test_bit(NFS4CLNT_RECLAIM_NOGRACE, ...)) {
            // 非 grace period 内的恢复（如网络断开重连）
            nfs4_do_reclaim(clp, nograce_recovery_ops);
        }
        if (test_bit(NFS4CLNT_DELEGRETURN, ...)) {
            // 批量归还 delegation
            nfs_client_return_marked_delegations(clp);
        }
    } while (test_bit(NFS4CLNT_RUN_MANAGER, &clp->cl_state));
}
```

### 14.2 NFS4CLNT 标志位

状态管理器的触发通过 `cl_state` 中的原子位标志（`fs/nfs/nfs4_fs.h:35`）：

| 标志 | 含义 | 触发动作 |
|------|------|----------|
| `NFS4CLNT_MANAGER_RUNNING` | 状态管理器正在运行 | 防止重入 |
| `NFS4CLNT_CHECK_LEASE` | 检查 lease 有效性 | 发送 RENEW |
| `NFS4CLNT_LEASE_EXPIRED` | lease 已过期 | 重建 clientid |
| `NFS4CLNT_RECLAIM_REBOOT` | 服务器重启恢复 | grace period 内重声明 |
| `NFS4CLNT_RECLAIM_NOGRACE` | 无 grace 期恢复 | 重建所有 state |
| `NFS4CLNT_DELEGRETURN` | 需要归还 delegation | DELEGRETURN |
| `NFS4CLNT_SESSION_RESET` | 会话需要重置 | DESTROY_SESSION |
| `NFS4CLNT_MOVED` | 文件系统已迁移 | 处理 NFS4ERR_MOVED |
| `NFS4CLNT_LEASE_MOVED` | Lease 已迁移 | 处理迁移的 lease |
| `NFS4CLNT_DELEGATION_EXPIRED` | delegation 已过期 | 归还 delegation |
| `NFS4CLNT_PURGE_STATE` | 清除所有状态 | 彻底重建 |
| `NFS4CLNT_BIND_CONN_TO_SESSION` | 绑定新连接到会话 | BIND_CONN_TO_SESSION |

### 14.3 重启恢复与 grace period

服务器重启后有 grace period（默认 90 秒），在此期间只接受客户端的重声明（reclaim）请求，不接受新的打开/锁定。

**客户端重声明流程**（`fs/nfs/nfs4state.c:1841`）：

```
nfs4_do_reclaim()
    -> 遍历所有 nfs4_state_owner（open_owner）
    -> nfs4_reclaim_open_state()
        -> 对每个 nfs4_state 发送 OPEN（带 CLAIM_PREVIOUS）
        -> nfs4_reclaim_locks()
            -> 对每个 nfs4_lock_state 发送 LOCK（带 RECLAIM 标志）
```

如果 grace period 已过（`NFS4ERR_NO_GRACE`），则走 `nograce_recovery_ops`，重新建立 state 而不是重声明。

### 14.4 迁移（Migration）处理

`NFS4ERR_MOVED` 表明文件系统已经迁移到另一台服务器（RFC 7931）：

```
NFS4ERR_MOVED 处理路径：
nfs4_handle_migration()
    -> nfs4_discover_server_trunking()  // 探测新服务器
    -> 若同一服务器的不同 IP：trunk（连接合并）
    -> 若不同服务器：建立新 nfs_client
    -> nfs4_proc_migrate()              // 状态迁移
```

---

## 15. NFSv4 ACL 与扩展属性

### 15.1 NFSv4 ACL（POSIX 语义映射）

NFSv4 ACL 基于 RFC 3530/7530，采用 ACE（Access Control Entry）模型，与 POSIX ACL 有本质区别。Linux 内核通过 `xattr` 接口暴露：`system.nfs4_acl`（`fs/nfs/nfs4proc.c:7799`）。

**ACL 缓存结构**（`include/linux/nfs_fs.h`）：

```c
// NFSv4 ACL 缓存（per-inode）
struct nfs4_cached_acl {
    int             cached;   // 1 = 已缓存; 0 = 未缓存
    size_t          len;      // ACL 数据长度
    unsigned char   data[];   // XDR 编码的 ACE 列表
};
```

**获取 ACL 流程**（`fs/nfs/nfs4proc.c:6047`）：

```
__nfs4_get_acl_uncached()
    -> 构建 GETATTR 请求，包含 FATTR4_WORD0_ACL 位
    -> 调用 nfs4_call_sync()
    -> 将返回的 ACL 数据保存到 nfsi->nfs4_acl
```

**ACL 类型**（`enum nfs4_acl_type`）：
- `NFS4_ACL_TYPE_ACCESS`：普通 ACL（控制文件访问权限）
- `NFS4_ACL_TYPE_DEFAULT`：默认 ACL（目录继承 ACL）

### 15.2 NFSv3 ACL（NFSACL 协议）

NFSv3 通过单独的 NFSACL 协议（RPC 程序 100227）实现 POSIX ACL：

```c
// fs/nfs/nfs3acl.c
struct posix_acl *nfs3_get_acl(struct inode *inode, int type, bool rcu)
{
    if (!nfs_server_capable(inode, NFS_CAP_ACLS))
        return ERR_PTR(-EOPNOTSUPP);

    // 优化：仅在显式请求时获取 access ACL
    if (type == ACL_TYPE_ACCESS)
        args.mask |= NFS_ACLCMD_GETACL;  // GETACL 操作

    status = nfs_proc_getacls(NFS_SERVER(inode), &args, &res);
    // res.acl_access / res.acl_default 包含 posix_acl 结构
}
```

NFSv3 ACL 操作使用竞态安全的 sentinel 技术（`nfs3_prepare_get_acl` / `nfs3_complete_get_acl` / `nfs3_abort_get_acl`）防止并发 getacl 导致的重复 RPC。

### 15.3 NFSv4.2 用户自定义扩展属性

NFSv4.2 新增了 `GETXATTR` / `SETXATTR` / `LISTXATTRS` / `REMOVEXATTR` 操作（RFC 8276），允许存储任意 `user.*` 命名空间的 xattr：

**xattr 缓存架构**（`fs/nfs/nfs42xattr.c`）：

```
per-inode xattr 缓存
    |
    +-- nfs4_xattr_cache（via i_private 或 nfs_inode 扩展）
    |       |
    |       +-- 哈希表（entry_hash）: name -> nfs4_xattr_entry
    |       |
    |       +-- LRU 链表（lru）: 驱逐策略
    |       |
    |       +-- listxattr_lock + listxattr: listxattr 结果缓存（特殊条目）
```

`nfs4_xattr_entry`（`fs/nfs/nfs42xattr.c:151`）存储单个 xattr 的名称和值，引用计数保护。listxattr 结果是一个特殊条目，受独立的 `listxattr_lock` 保护（`fs/nfs/nfs42xattr.c:74`）。

---

## 16. NFSoRDMA 传输（xprtrdma）

### 16.1 RDMA 传输架构概览

NFSoRDMA（RFC 8166）通过 InfiniBand 或 RoCE 网卡传输 RPC 消息，消除了 CPU 拷贝，大幅降低延迟：

```
NFS 客户端                      NFS 服务端
    |                               |
rpcrdma_xprt                   svc_rdma_transport
    |                               |
rpcrdma_ep (RDMA CM)  ======== rpcrdma_ep (RDMA CM)
    |         (RC QP)              |
rpcrdma_req              RDMA SEND/RECV         rpcrdma_rep
    |                   RDMA READ/WRITE              |
FRWR 内存注册          (零拷贝数据传输)          FRWR 内存注册
(ib_reg_mr / ib_map_mr_sg)                    (ib_reg_mr)
```

传输类型为 `XPRT_TRANSPORT_RDMA = 256`（`include/linux/sunrpc/xprt.h`），通过 `proto=rdma` 挂载选项选择。

### 16.2 rpcrdma_xprt 顶层结构

`rpcrdma_xprt`（`net/sunrpc/xprtrdma/xprt_rdma.h:429`）是 RDMA 传输的顶层容器：

```c
struct rpcrdma_xprt {
    struct rpc_xprt         rx_xprt;           // 嵌入的通用传输对象
    struct rpcrdma_ep       *rx_ep;             // RDMA 端点（连接状态）
    struct rpcrdma_buffer   rx_buf;             // 预分配缓冲区池
    struct delayed_work     rx_connect_worker;  // 异步重连工作项
    struct rpc_timeout      rx_timeout;         // 超时参数
    struct rpcrdma_stats    rx_stats;           // 统计计数器
};

// 辅助宏：从 rpc_xprt * 得到 rpcrdma_xprt *
#define rpcx_to_rdmax(x) container_of(x, struct rpcrdma_xprt, rx_xprt)
```

**RDMA 传输可调参数**（`net/sunrpc/xprtrdma/transport.c:67`）：

```c
static unsigned int xprt_rdma_slot_table_entries = RPCRDMA_DEF_SLOT_TABLE; // 默认 slot 数
unsigned int xprt_rdma_max_inline_read  = RPCRDMA_DEF_INLINE;  // 内联读取阈值（字节）
unsigned int xprt_rdma_max_inline_write = RPCRDMA_DEF_INLINE;  // 内联写入阈值（字节）
unsigned int xprt_rdma_memreg_strategy = RPCRDMA_FRWR;         // 内存注册策略
int          xprt_rdma_pad_optimize;                            // 是否优化填充
```

### 16.3 rpcrdma_ep — RDMA 端点

`rpcrdma_ep`（`net/sunrpc/xprtrdma/xprt_rdma.h:72`）封装 RDMA 连接状态：

```c
struct rpcrdma_ep {
    struct kref         re_kref;
    struct rdma_cm_id   *re_id;          // RDMA CM 连接 ID
    struct ib_pd        *re_pd;          // Protection Domain
    unsigned int        re_max_rdma_segs; // 最大 RDMA 段数
    unsigned int        re_max_fr_depth; // FRWR 最大深度
    struct rpcrdma_mr   *re_write_pad_mr; // 写填充 MR
    enum ib_mr_type     re_mrtype;        // MR 类型（FRWR/BOUNCEBUFFERS）
    struct completion   re_done;          // 连接完成信号

    /* 连接协商结果 */
    unsigned int        re_inline_send;  // 协商后的内联发送阈值
    unsigned int        re_inline_recv;  // 协商后的内联接收阈值
    unsigned int        re_max_requests; // 设备支持的最大并发请求数

    /* IB QP 参数 */
    struct ib_qp_init_attr re_attr;
    struct rdma_conn_param re_remote_cma;

    /* 连接通知 */
    struct rpcrdma_notification re_rn;
    wait_queue_head_t   re_connect_wait;
    struct rpc_xprt     *re_xprt;
};
```

**连接超时参数**（`net/sunrpc/xprtrdma/xprt_rdma.h`）：

```c
#define RDMA_RESOLVE_TIMEOUT    (5000)      // 5 秒解析超时
#define RDMA_CONNECT_RETRY_MAX  (2)         // 最多重试 2 次
#define RPCRDMA_BIND_TO         (60U * HZ)  // 60 秒绑定超时
#define RPCRDMA_INIT_REEST_TO   (5U * HZ)   // 初始重连间隔 5 秒
#define RPCRDMA_MAX_REEST_TO    (30U * HZ)  // 最大重连间隔 30 秒
#define RPCRDMA_IDLE_DISC_TO    (5U * 60 * HZ) // 空闲 5 分钟断开
```

### 16.4 rpcrdma_req — 请求/回复序列

`rpcrdma_req`（`net/sunrpc/xprtrdma/xprt_rdma.h:316`）是 RDMA 请求的核心数据结构：

```c
struct rpcrdma_req {
    struct list_head    rl_list;        // 在 buffer 中的链表节点
    struct rpc_rqst     rl_slot;        // 嵌入的通用请求 slot
    struct rpcrdma_rep  *rl_reply;      // 关联的回复对象

    struct xdr_stream   rl_stream;      // XDR 流
    struct xdr_buf      rl_hdrbuf;      // RDMA 头部缓冲区

    struct ib_send_wr   rl_wr;          // IB 发送工作请求
    struct rpcrdma_sendctx *rl_sendctx; // 发送上下文（含 SGE 列表）
    struct rpcrdma_regbuf *rl_rdmabuf;  // xprt 头部缓冲区
    struct rpcrdma_regbuf *rl_sendbuf;  // rq_snd_buf 缓冲区
    struct rpcrdma_regbuf *rl_recvbuf;  // rq_rcv_buf 缓冲区

    struct list_head    rl_free_mrs;    // 可复用的 MR 列表
    struct list_head    rl_registered;  // 已注册的 MR 列表
    struct rpcrdma_mr_seg rl_segments[RPCRDMA_MAX_SEGS]; // DMA 映射段
};
```

`RPCRDMA_MAX_SEGS`（约 256）= `RPCRDMA_MAX_DATA_SEGS`（1MB/4KB + 1）+ `RPCRDMA_MAX_IOV_SEGS`（3）。

### 16.5 FRWR 内存注册机制

FRWR（Fast Registration Work Request）是 NVMe-oF 和 NFSoRDMA 常用的内存注册方式（`net/sunrpc/xprtrdma/frwr_ops.c`）：

```
数据发送流程（RDMA WRITE / RDMA READ）：

1. ib_map_mr_sg()     -- 将用户页 DMA 映射到 MR 的 scatter-gather list
2. ib_reg_mr()        -- 快速注册 MR（Post 到 QP）
3. 在 SEND WR 中包含 READ/WRITE chunk（携带 rkey + iova）
4. 服务器执行 RDMA READ（拉数据）或 RDMA WRITE（推数据）
5. 操作完成后 ib_inv_mr()（可选）-- 注销 MR
```

`rpcrdma_mr`（`net/sunrpc/xprtrdma/xprt_rdma.h:241`）代表一个外部内存区域：

```c
struct rpcrdma_mr {
    struct list_head    mr_list;       // 在 req 的 rl_registered 中
    struct rpcrdma_req  *mr_req;       // 归属的请求
    struct ib_mr        *mr_ibmr;      // IB 内存区域对象
    struct ib_device    *mr_device;
    struct scatterlist  *mr_sg;        // scatter-gather 数组
    int                 mr_nents;      // sg 条目数
    enum dma_data_direction mr_dir;    // DMA 方向
    struct ib_cqe       mr_cqe;        // 完成事件上下文
    struct rpcrdma_xprt *mr_xprt;
};
```

### 16.6 Chunk 列表编码

RPC/RDMA 协议（RFC 8166）在 RDMA 头部携带 chunk 列表，描述数据的零拷贝传输方式：

```
RPC/RDMA 消息结构：
+------------------+
|  RDMA 固定头部   |  (XID, vers, credits, flags, proc)
+------------------+
|  Read  chunk 列表 |  (RDMA READ：服务器从客户端内存拉数据)
+------------------+
|  Write chunk 列表 |  (RDMA WRITE：服务器向客户端内存推数据)
+------------------+
|  Reply chunk     |  (服务器将整个 RPC Reply 写到此处)
+------------------+
|  内联 RPC 消息   |  (小消息直接内联)
+------------------+
```

最大头部 chunk 列表段数：`RPCRDMA_MAX_HDR_SEGS = 16`（`xprt_rdma.h`）。

---

## 17. pNFS 布局驱动框架

### 17.1 layout 生命周期

```
文件 I/O 请求
    |
    v
pnfs_try_to_write/read()
    |
    +--[有有效 layout]--> 调用布局驱动 write_pagelist/read_pagelist
    |
    +--[无 layout]------> nfs4_proc_layoutget()
                              -> LAYOUTGET RPC -> MDS
                              -> alloc_lseg() -> 布局驱动解析 layout 数据
                              -> 加入 plh_segs 链表
                              |
                              v
                          直接访问 DS 完成 I/O
                              |
                              v
                          pnfs_layoutcommit_inode()  (写操作后)
                              -> LAYOUTCOMMIT RPC -> MDS
                              |
                              v
                          pnfs_return_layout()       (文件关闭/recall)
                              -> LAYOUTRETURN RPC -> MDS
```

### 17.2 pnfs_layout_hdr 详解

`pnfs_layout_hdr`（`fs/nfs/pnfs.h:204`）是 per-inode 的布局头：

```c
struct pnfs_layout_hdr {
    refcount_t      plh_refcount;
    atomic_t        plh_outstanding;    // 正在进行的 RPC 数
    struct list_head plh_layouts;       // 全局布局链表
    struct list_head plh_segs;          // 有效 layout segment 链表
    struct list_head plh_return_segs;   // 待归还的无效 segment
    unsigned long   plh_block_lgets;    // 阻止 LAYOUTGET 的计数
    unsigned long   plh_flags;          // 状态标志
    nfs4_stateid    plh_stateid;        // 布局 stateid
    u32             plh_barrier;        // 序号屏障（忽略旧 seqid）
    u32             plh_return_seq;     // 待归还的序号
    enum pnfs_iomode plh_return_iomode; // 归还的 I/O 模式
    loff_t          plh_lwb;            // 最后写字节（用于 LAYOUTCOMMIT）
    const struct cred *plh_lc_cred;    // LAYOUTCOMMIT 凭证
    struct inode    *plh_inode;
    struct rcu_head plh_rcu;
};
```

布局标志（`plh_flags`）包括：
- `NFS_LAYOUT_ROC`：Return On Close（关闭时归还）
- `NFS_LAYOUT_RETURN_REQUESTED`：需要归还布局
- `NFS_LAYOUT_FIRST_LAYOUTGET`：第一次 LAYOUTGET

### 17.3 文件布局（LAYOUT4_NFSV4_1_FILES）

文件布局将文件按固定大小条带（stripe）分布在多个 DS 上：

```
文件数据分布（stripe_size = 1MB，3 个 DS）：

文件偏移 [0, 1MB)    -> DS 0
文件偏移 [1MB, 2MB)  -> DS 1
文件偏移 [2MB, 3MB)  -> DS 2
文件偏移 [3MB, 4MB)  -> DS 0  （循环）
...
```

驱动实现位于 `fs/nfs/filelayout/filelayout.c`，`filelayout_read_pagelist()` 和 `filelayout_write_pagelist()` 直接与 DS 的 RPC 连接交互。

### 17.4 灵活文件布局（Flex Files）

灵活文件布局（RFC 8435，`fs/nfs/flexfilelayout/`）比文件布局更灵活：
- 支持镜像（mirror）：同一数据写到多个 DS（容错）
- 支持混合版本：DS 可运行 NFSv3 或 NFSv4
- 支持错误报告：通过 LAYOUTERROR 向 MDS 汇报 DS 错误

```
Flex Files layout segment：
    |-- mirrors[]         -- 镜像列表
    |       +-- ds_list[] -- 每个镜像的 DS 地址列表
    |       +-- fh[]      -- 每个 DS 上的文件句柄
    +-- stripe_unit       -- 条带单元大小
    +-- first_stripe_index-- 第一个条带索引
```

### 17.5 块布局（Block Layout）

块布局（RFC 5663，`fs/nfs/blocklayout/`）将文件映射到原始块设备（SAN LUN），客户端直接通过 iSCSI 或 FC 访问数据。特点：
- 需要 `dm-multipath` 或直接块设备访问
- 通过 `nfs4_proc_getdeviceinfo()` 获取设备信息（LUN 标识）

### 17.6 pNFS 设备信息（deviceinfo）

`pnfs_device`（`fs/nfs/pnfs.h:220`）描述一个 DS：

```c
struct pnfs_device {
    struct nfs4_deviceid dev_id;    // 128 位设备 ID
    unsigned int    layout_type;    // 布局类型
    unsigned int    mincount;
    unsigned int    maxcount;       // 最大响应长度
    struct page     **pages;        // 响应页
    unsigned char   nocache : 1;    // 不缓存设备信息
};
```

设备信息通过 `GETDEVICEINFO` RPC 获取，并缓存在布局驱动特定的数据结构中（如 `filelayout` 中的 `nfs4_file_layout_dsaddr`）。

---

## 18. NFSv4.2 新特性深度分析

### 18.1 服务端复制（Server-Side Copy）

服务端复制（RFC 7862 §4.1）允许服务器在不传输数据到客户端的情况下在文件间复制数据，通过 `COPY` 操作实现。

**实现入口**（`fs/nfs/nfs4file.c:189`）：

```c
// Linux VFS copy_file_range() 系统调用的 NFSv4 实现
static ssize_t nfs4_copy_file_range(struct file *file_in, loff_t pos_in,
                                     struct file *file_out, loff_t pos_out,
                                     size_t count, unsigned int flags)
{
    // 若源和目标在不同 NFS 服务器，走跨服务器复制路径
    if (file_in->f_op != &nfs4_file_operations)
        return nfs42_proc_copy_file_range_with_src_stateid(...);
    ...
    ret = nfs42_proc_copy(...);
}
```

**核心实现**（`fs/nfs/nfs42proc.c:406`）：

```c
static ssize_t _nfs42_proc_copy(struct file *src, ..., struct file *dst, ...)
{
    // 1. 设置源文件的 read stateid
    nfs4_set_rw_stateid(&args.src_stateid, ..., FMODE_READ);

    // 2. 等待源文件缓存写回完成（保证数据一致性）
    nfs_filemap_write_and_wait_range(src->f_mapping, pos_src, ...);

    // 3. 设置目标文件的 write stateid
    nfs4_set_rw_stateid(&args.dst_stateid, ..., FMODE_WRITE);

    // 4. 发送 COPY RPC（通过 dst_server 的 session）
    status = nfs4_call_sync(dst_server->client, dst_server, &msg, ...);

    // 5. 若服务器选择异步复制（非同步完成）
    if (!res.synchronous) {
        status = handle_async_copy(res, ...);
    }

    // 6. 若需要 COMMIT（unstable 写）
    if (res.write_res.verifier.committed != NFS_FILE_SYNC) {
        status = process_copy_commit(dst, pos_dst, res);
    }
}
```

**异步复制**通过 `CB_OFFLOAD` 回调通知客户端完成（`fs/nfs/nfs42proc.c:234`）。服务器在后台执行复制，完成后通过反向通道回调客户端，客户端等待在 `nfs42_do_offload_cancel_async()` 创建的等待队列上。

### 18.2 空间分配（ALLOCATE/DEALLOCATE）

对应 `fallocate(2)` 系统调用，让服务器预分配或释放文件空间：

```c
// fs/nfs/nfs42proc.c:137
int nfs42_proc_fallocate(struct file *filep, loff_t offset, loff_t len)
{
    // ALLOCATE: 预分配空间（不改变文件大小）
    .rpc_proc = &nfs4_procedures[NFSPROC4_CLNT_ALLOCATE];

    // 检查服务器是否支持
    if (!nfs_server_capable(inode, NFS_CAP_ALLOCATE)) {
        server->caps &= ~(NFS_CAP_ALLOCATE | NFS_CAP_DEALLOCATE);
        return -EOPNOTSUPP;
    }
}

// DEALLOCATE: 打孔（hole punching），释放指定范围的磁盘空间
int nfs42_proc_deallocate(struct file *filep, loff_t offset, loff_t len)
{
    .rpc_proc = &nfs4_procedures[NFSPROC4_CLNT_DEALLOCATE];
    // 操作前先同步缓存写回（保证写入数据不被打孔覆盖）
    err = nfs_sync_inode(inode);
}
```

### 18.3 空洞查询（SEEK）

`lseek(SEEK_HOLE/SEEK_DATA)` 允许高效定位文件稀疏区域（`fs/nfs/nfs42proc.c:871`）：

```c
static loff_t _nfs42_proc_lseek(struct file *filep, loff_t offset, int whence)
{
    struct nfs42_seek_args args = {
        .sa_fh     = NFS_FH(inode),
        .sa_offset = offset,
        .sa_what   = (whence == SEEK_HOLE) ?
                     NFS4_CONTENT_HOLE : NFS4_CONTENT_DATA,
    };
    // 若服务器不支持 SEEK，回退到线性扫描
    if (!nfs_server_capable(inode, NFS_CAP_SEEK)) {
        server->caps &= ~NFS_CAP_SEEK;
        return -EOPNOTSUPP;
    }
    // SEEK RPC 返回下一个 hole/data 的偏移
    if (whence == SEEK_DATA && res.sr_eof)
        return -ENXIO;  // 没有更多数据
    return vfs_setpos(file, res.sr_offset, inode->i_size);
}
```

### 18.4 数据克隆（CLONE）

`CLONE` 操作（RFC 7862 §4.7）实现写时复制（Copy-on-Write）克隆，即两个文件共享相同的数据块直到其中一个被修改（`fs/nfs/nfs42proc.c:1253`）：

```c
static int _nfs42_proc_clone(struct rpc_message *msg, struct file *src_f,
                             struct file *dst_f, ...)
{
    struct nfs42_clone_args args = {
        .src_fh  = NFS_FH(src_inode),
        .dst_fh  = NFS_FH(dst_inode),
        .src_offset = pos_src,
        .dst_offset = pos_dst,
        .count      = count,
    };
    // 需要 src 的 read stateid 和 dst 的 write stateid
    nfs4_set_rw_stateid(&args.src_stateid, ..., FMODE_READ);
    nfs4_set_rw_stateid(&args.dst_stateid, ..., FMODE_WRITE);
    status = nfs4_call_sync(...);
}
```

克隆操作要求源和目标在同一文件系统（同一 `fsid`），底层文件系统需支持 reflink（如 XFS、Btrfs）。

### 18.5 LAYOUTSTATS 与性能监控

`LAYOUTSTATS` 操作（RFC 7862 §5.4）允许 pNFS 客户端向 MDS 报告 I/O 统计信息，用于负载均衡（`fs/nfs/nfs42proc.c:1057`）：

```c
// 报告内容包括：
// - 读/写字节数
// - 读/写操作次数
// - 延迟分布（histogram）
// - 聚合网络带宽
.rpc_proc = &nfs4_procedures[NFSPROC4_CLNT_LAYOUTSTATS];
```

统计周期由定时器控制，写操作完成后异步发送（通过 `NFS_INO_LAYOUTSTATS` 标志位标记）。

### 18.6 跨服务器复制（Inter-Server Copy）

当源文件和目标文件在不同 NFS 服务器时，使用 `COPY_NOTIFY` + `COPY` 实现跨服务器拷贝：

```
客户端 C           服务器 A（源）        服务器 B（目标）
    |                    |                      |
    |-- COPY_NOTIFY -->  |                      |
    |                    | 授予 SSC（源）stateid |
    |<-- nl4_server B -- |                      |
    |                                           |
    |---------- COPY(src_addr=A, SSC_stateid) ->|
    |                    |<---- 服务器间 COPY --|
    |                    |     （B 从 A 拉数据）|
    |<------ CB_OFFLOAD -+----------------------+
```

`nfs42_proc_copy_notify()`（`fs/nfs/nfs42proc.c:787`）向源服务器发送 `COPY_NOTIFY`，获取服务器间复制所需的凭证（`nl4_server` 结构）。

---

## 19. nfsd 线程池与请求处理

### 19.1 svc_serv 与 svc_pool 架构

nfsd 服务通过 `svc_serv`（`include/linux/sunrpc/svc.h`）和 `svc_pool` 管理线程：

```
svc_serv（全局服务对象）
    |
    +-- sv_pools[0]  (CPU 亲和性线程池 0)
    |       |-- sp_threads: 工作线程链表
    |       |-- sp_nrthreads: 当前线程数
    |       |-- sp_nrthrmin:  最小线程数（动态收缩下限）
    |       +-- sp_nrthrmax:  最大线程数（动态扩展上限）
    |
    +-- sv_pools[1]  (CPU 亲和性线程池 1)
    |       ...
    |
    +-- sv_permsocks: 永久监听 socket 列表（TCP/UDP）
    +-- sv_tempsocks: 临时连接 socket 列表
    +-- sv_nrpools:   线程池数量（默认 = CPU 核数）
```

`svc_create_pooled()`（`fs/nfsd/nfssvc.c:617`）创建服务并通过 `nfsd` 函数启动线程：

```c
serv = svc_create_pooled(nfsd_programs, ARRAY_SIZE(nfsd_programs),
                         &nn->nfsd_svcstats,
                         nfsd_max_blksize, nfsd); // nfsd 是线程函数
```

### 19.2 nfsd 主线程循环

每个 nfsd 线程执行 `nfsd()`（`fs/nfsd/nfssvc.c:883`）：

```c
static int nfsd(void *vrqstp)
{
    struct svc_rqst *rqstp = vrqstp;
    struct svc_pool *pool = rqstp->rq_pool;

    // 独立文件系统视图（umask = 0，继承 init 的 fs 结构后 unshare）
    svc_thread_init_status(rqstp, unshare_fs_struct());
    current->fs->umask = 0;

    while (!svc_thread_should_stop(rqstp)) {
        switch (svc_recv(rqstp, 5 * HZ)) {
        case -ETIMEDOUT:
            // 5 秒无请求：若线程数超过最小值，考虑退出
            if (mutex_trylock(&nfsd_mutex)) {
                if (pool->sp_nrthreads > pool->sp_nrthrmin)
                    set_bit(RQ_VICTIM, &rqstp->rq_flags);
                mutex_unlock(&nfsd_mutex);
            }
            break;

        case -EBUSY:
            // 线程不够用：尝试动态扩展线程池
            if (pool->sp_nrthreads < pool->sp_nrthrmax) {
                if (mutex_trylock(&nfsd_mutex)) {
                    svc_new_thread(rqstp->rq_server, pool);
                    mutex_unlock(&nfsd_mutex);
                }
            }
            break;
        }

        // 清理过期的 nfsd_file 缓存条目
        nfsd_file_net_dispose(nn);
        // svc_recv 成功时，rqstp->rq_proc 已填充请求，svc_process 自动调用
    }
    svc_exit_thread(rqstp);
}
```

**动态线程调整**：线程数在 `[sp_nrthrmin, sp_nrthrmax]` 范围内自动伸缩。管理员通过 `/proc/fs/nfsd/threads` 设置每个线程池的目标值（`fs/nfsd/nfssvc.c:680`）。

### 19.3 nfsd_dispatch 请求分发

`nfsd_dispatch()`（`fs/nfsd/nfssvc.c:959`）是所有 NFS 版本共用的分发入口：

```c
int nfsd_dispatch(struct svc_rqst *rqstp)
{
    const struct svc_procedure *proc = rqstp->rq_procinfo;

    // 1. XDR 解码请求参数
    if (!proc->pc_decode(rqstp, &rqstp->rq_arg_stream))
        goto out_decode_err;

    // 2. 查询重复回复缓存（幂等保证）
    switch (nfsd_cache_lookup(rqstp, start, len, &rp)) {
    case RC_DOIT:   break;           // 新请求，执行
    case RC_REPLY:  goto out_cached_reply;  // 返回缓存回复
    case RC_DROPIT: goto out_dropit;        // 丢弃重传
    }

    // 3. 执行具体操作（NFSv4 的话这里进入 nfsd4_proc_compound）
    *statp = proc->pc_func(rqstp);

    // 4. XDR 编码回复
    if (!proc->pc_encode(rqstp, &rqstp->rq_res_stream))
        goto out_encode_err;

    // 5. 更新重复回复缓存
    nfsd_cache_update(rqstp, rp, nfs_reply, ...);
    return 1;  // 1 = 发送回复
}
```

### 19.4 nfsd 重复回复缓存

`nfsd_cache_lookup()`（`fs/nfsd/nfscache.c`）实现 DRC（Duplicate Request Cache），防止重传导致非幂等操作（如 REMOVE、RENAME）被重复执行：

```
缓存键：{client_addr, xid, checksum(request)}
缓存值：{status, encoded_reply}

缓存策略（pc_cachetype）：
  RC_NOCACHE：不缓存（如 READ/WRITE，自身幂等或太大）
  RC_REPLBUF：缓存完整回复
  RC_REPLSTAT：仅缓存状态码
```

缓存使用 LRU 驱逐，按网络命名空间隔离（`nfsd_net.drc_hashtbl`）。NFSv4.0 的 COMPOUND 操作根据包含的子操作决定是否需要 DRC。

---

## 20. XDR 编解码子系统

### 20.1 xdr_stream 接口

NFS 使用 `xdr_stream`（`include/linux/sunrpc/xdr.h`）进行类型安全的 XDR 编解码：

```c
// 解码：从流中读取数据
__be32 *xdr_inline_decode(struct xdr_stream *xdr, size_t nbytes);
int     xdr_read_pages(struct xdr_stream *xdr, size_t len);

// 编码：向流中写入数据
__be32 *xdr_reserve_space(struct xdr_stream *xdr, size_t nbytes);
void    xdr_write_pages(struct xdr_stream *xdr, struct page **pages, ...);
```

`xdr_buf`（`include/linux/sunrpc/xdr.h`）将数据组织为三段：头部 iovec、页数组和尾部 iovec，零拷贝地与网络传输层交互。

### 20.2 NFSv4 XDR 自动生成

NFSv4 XDR 代码通过工具自动生成（`fs/nfsd/nfs4xdr_gen.c`，`fs/nfsd/nfs4xdr_gen.h`），减少手工编写 XDR 代码的错误。生成的代码包括：
- 基本类型（uint32、uint64、opaque、string）的编解码
- 复合类型（结构体、联合体）的嵌套编解码
- 属性位图（bitmask）的解析

### 20.3 编解码性能优化

1. **内联辅助函数**（`fs/nfsd/xdr4.h:62`）：大量编码函数定义为 `static inline`，避免函数调用开销
2. **零拷贝读写**：`READ` 和 `WRITE` 操作通过 `xdr_buf.pages[]` 直接使用 page cache 的页，不做内存拷贝
3. **预分配缓冲区**：`rpc_rqst` 的 `rq_snd_buf` / `rq_rcv_buf` 在连接建立时预分配
4. **RDMA chunk 列表**：对于大数据，通过 chunk 列表告知对方直接 RDMA Read/Write，完全绕过 Send 缓冲区

---

## 21. NFS 网络命名空间与多租户

NFS 服务端通过网络命名空间（netns）实现多租户隔离，每个 netns 有独立的：

```c
// fs/nfsd/netns.h
struct nfsd_net {
    struct svc_serv     *nfsd_serv;      // per-netns 服务实例
    struct nfsd_stats   nfsd_svcstats;   // 统计信息

    /* 客户端哈希表 */
    struct list_head    *conf_id_hashtbl; // clientid -> nfs4_client
    struct rb_root       conf_name_tree;  // name -> nfs4_client（按名排序）
    struct list_head    *unconf_id_hashtbl;
    struct rb_root       unconf_name_tree;
    spinlock_t          client_lock;

    /* 状态相关 */
    time64_t            boot_time;        // 服务器启动时间（写入 verifier）
    bool                grace_ended;      // grace period 是否已结束
    time64_t            grace_end_time;   // grace period 结束时间
    struct delayed_work laundromat_work;  // 定期清理过期客户端

    /* Session 哈希表（NFSv4.1） */
    struct list_head    *sessionid_hashtbl;

    /* DRC（Duplicate Request Cache） */
    struct nfsd_drc_bucket *drc_hashtbl;
    u32                 max_drc_entries;
    spinlock_t          drc_slab_lock;

    /* 写回验证符 */
    struct nfsd4_write_verifier write_verifier;

    /* Courtesy client 保留时间 */
    u32                 courtesy_client_expiry;
};
```

每个 netns 通过 `net_generic(net, nfsd_net_id)` 获取 `nfsd_net`，所有服务端状态操作都在 netns 范围内进行，容器化部署天然隔离。

---

## 22. RPC 认证子系统

### 22.1 AUTH_SYS（Unix 认证）

最简单的认证方式，携带 uid/gid/supplementary gids：

```c
// net/sunrpc/auth_unix.c
struct unx_cred {
    struct rpc_cred uc_base;    // 基类
    kuid_t          uc_uid;     // 用户 UID
    kgid_t          uc_gid;     // 主组 GID
    int             uc_gidcount;// 附加组数量（最多 16）
    kgid_t          uc_gids[]; // 附加组 GID 列表
};
```

缺点：客户端可以伪造 UID/GID，没有加密。适合完全信任的私有网络。

### 22.2 RPCSEC_GSS（Kerberos）

基于 RFC 2203，通过 GSSAPI 提供认证、完整性（krb5i）和加密（krb5p）：

```
认证流程（net/sunrpc/auth_gss/）：

1. 客户端 kinit 获取 TGT（票据授予票据）
2. NFS 发起时，gssd 向 KDC 申请 NFS 服务票据
3. RPCSEC_GSS 初始化握手（INIT / CONTINUE_INIT）
4. 建立安全上下文（ctx_id + seqno）
5. 后续每次 RPC：
   - krb5：附加 GSS MIC（消息完整性校验）
   - krb5i：MIC + 完整性保护
   - krb5p：全加密
```

服务端通过 `rpc_pipefs`（`/var/lib/nfs/rpc_pipefs/nfs/...`）与 `gssd` 用户态进程通信，委托 GSSAPI 操作。

### 22.3 TLS 传输安全（RFC 9289）

NFSoTLS 在 TCP 层提供加密（`net/sunrpc/auth_tls.c`）：

```
handshake 协议（STARTTLS 类似）：
  AUTH_TLS NULL RPC  -> 双方协商切换到 TLS
      |
      v
  内核调用 tlshd    -> 用户态 TLS 握手守护进程
      |
      v
  ktls 激活（sendmsg/recvmsg 透明加密）
```

客户端通过 `xprtsec=tls` 或 `xprtsec=mtls` 指定（mTLS 需要 x.509 客户端证书）。

---

## 23. 调试与可观测性

### 23.1 ftrace 追踪点

NFS 客户端和服务端都大量使用 Linux tracepoint 机制：

```bash
# 追踪 NFS 读操作
echo 'nfs:nfs_aop_readahead' > /sys/kernel/debug/tracing/set_event

# 追踪 NFSv4 操作
echo 'nfs4:*' > /sys/kernel/debug/tracing/set_event

# 追踪 RPC 层
echo 'sunrpc:*' > /sys/kernel/debug/tracing/set_event

# 追踪 nfsd
echo 'nfsd:*' > /sys/kernel/debug/tracing/set_event
```

关键追踪点（`fs/nfs/nfstrace.h`，`fs/nfsd/trace.h`）：
- `nfs_aop_readahead`：预读触发
- `nfs_file_read`/`nfs_file_write`：文件 I/O
- `nfs4_open_enter`/`nfs4_open_exit`：OPEN 操作
- `nfsd_read`/`nfsd_write`：服务端 I/O
- `nfsd4_sequence`：SEQUENCE 操作（session 管理）

### 23.2 debugfs 接口

```
/sys/kernel/debug/
├── nfsd/
│   ├── clients/      -- 客户端列表（每个目录对应一个 nfs4_client）
│   │   └── <id>/
│   │       ├── info  -- clientid、lease_time、cb_state 等
│   │       └── states -- stateid 列表
│   └── ...
├── sunrpc/
│   ├── rpc_clnt      -- RPC 客户端统计
│   ├── rpc_xprt      -- 传输层统计
│   └── cache/        -- 各缓存状态
```

### 23.3 rpc_pipefs

`rpc_pipefs` 挂载于 `/var/lib/nfs/rpc_pipefs`（或 `/run/rpc_pipefs`），通过虚拟文件系统与用户态守护进程通信：

```
rpc_pipefs/
├── nfs/
│   ├── clnt3c1/      -- NFS 客户端 ID
│   │   └── info      -- 服务器地址、程序号等
│   └── ...
├── auth.rpcsec.init  -- gssd GSSAPI 初始化通道
├── auth.rpcsec.context -- gssd 上下文通道
└── portmap/          -- rpcbind 通信
```

### 23.4 统计计数器

```bash
# NFS 客户端统计
cat /proc/net/rpc/nfs          # RPC 操作计数
cat /proc/net/rpc/nfsd         # 服务端 RPC 计数

# 详细 I/O 统计
nfsstat -c    # 客户端统计
nfsstat -s    # 服务端统计

# 挂载点统计（单个挂载）
cat /proc/self/mountstats      # 包含 I/O 字节数、延迟等
```

`NFSIOS_*` 计数器（`fs/nfs/iostat.h`）通过 `nfs_inc_stats()` / `nfs_add_stats()` 累加，每个 CPU 有独立副本（percpu），减少锁竞争。

---

## 24. 参考源码位置索引

| 主题 | 文件 | 关键位置 |
|------|------|----------|
| `nfs_client` 结构体 | `include/linux/nfs_fs_sb.h` | L29-136 |
| `nfs_server` 结构体 | `include/linux/nfs_fs_sb.h` | L141-299 |
| `nfs_inode` 结构体 | `include/linux/nfs_fs.h` | L146-277 |
| `nfs_open_context` 结构体 | `include/linux/nfs_fs.h` | L98-117 |
| `nfs_open_dir_context` 结构体 | `include/linux/nfs_fs.h` | L119-132 |
| `nfs_fs_context` 结构体 | `fs/nfs/internal.h` | L94-187 |
| cache_validity 处理 | `fs/nfs/inode.c` | L157-224 |
| inode 初始化（fhget） | `fs/nfs/inode.c` | L450-499 |
| 属性缓存失效 | `fs/nfs/inode.c` | L229-251 |
| nfs_getattr 实现 | `fs/nfs/inode.c` | L982-1102 |
| `rpc_clnt` 结构体 | `include/linux/sunrpc/clnt.h` | L44-99 |
| `rpc_task` 结构体 | `include/linux/sunrpc/sched.h` | L54-105 |
| RPC 状态机回调声明 | `net/sunrpc/clnt.c` | L53-67 |
| `rpc_xprt` 结构体 | `include/linux/sunrpc/xprt.h` | L213-324 |
| `rpc_xprt_ops` 接口 | `include/linux/sunrpc/xprt.h` | L152-190 |
| `rpc_rqst` 结构体 | `include/linux/sunrpc/xprt.h` | L56-121 |
| 传输类型枚举 | `include/linux/sunrpc/xprt.h` | L202-210 |
| NFSv4 属性位图 | `fs/nfs/nfs4proc.c` | L211-301 |
| bitmap_copy_adjust（delegation） | `fs/nfs/nfs4proc.c` | L303-341 |
| nfs4_setup_readdir（NFSv4 目录） | `fs/nfs/nfs4proc.c` | L343-400 |
| NFSv4 错误处理/恢复 | `fs/nfs/nfs4proc.c` | L503-599 |
| nfs4_file_operations | `fs/nfs/nfs4file.c` | L436-464 |
| nfs4_file_flush（close-to-open） | `fs/nfs/nfs4file.c` | L111-145 |
| nfs4_copy_file_range | `fs/nfs/nfs4file.c` | L136-210 |
| nfs_file_operations | `fs/nfs/file.c` | L952-968 |
| nfs_file_aops | `fs/nfs/file.c` | L618-635 |
| nfs_file_read（CTO 验证） | `fs/nfs/file.c` | L159-186 |
| nfs_file_flush（v3 CTO） | `fs/nfs/file.c` | L141-158 |
| 写回拥塞控制 | `fs/nfs/write.c` | L280-305 |
| nfs_readahead 实现 | `fs/nfs/read.c` | L406-450 |
| nfs_pageio_init_read（pNFS 切换）| `fs/nfs/read.c` | L68-82 |
| `nfs4_session`（客户端） | `fs/nfs/nfs4session.h` | L63-76 |
| `nfs4_slot_table`（客户端） | `fs/nfs/nfs4session.h` | L39-58 |
| NFS4CLNT 状态标志 | `fs/nfs/nfs4_fs.h` | L35-54 |
| nfs4_state_manager | `fs/nfs/nfs4state.c` | L2516-2695 |
| nfs4_schedule_state_manager | `fs/nfs/nfs4state.c` | L1142-1185 |
| nfs4_do_reclaim | `fs/nfs/nfs4state.c` | L1841-1920 |
| `pnfs_layout_hdr` | `fs/nfs/pnfs.h` | L204-224 |
| `pnfs_layout_segment` | `fs/nfs/pnfs.h` | L70-79 |
| `pnfs_layoutdriver_type` | `fs/nfs/pnfs.h` | L131-150 |
| 目录操作表 | `fs/nfs/dir.c` | L62-73 |
| 挂载选项枚举 | `fs/nfs/fs_context.c` | L36-100 |
| 安全认证选项解析 | `fs/nfs/fs_context.c` | L437-530 |
| TLS 选项解析 | `fs/nfs/fs_context.c` | L531-552 |
| NFS 版本解析 | `fs/nfs/fs_context.c` | L553-580 |
| nfs_get_tree 入口 | `fs/nfs/fs_context.c` | L1612-1690 |
| NFSv4.2 COPY 实现 | `fs/nfs/nfs42proc.c` | L406-590 |
| NFSv4.2 COPY_NOTIFY | `fs/nfs/nfs42proc.c` | L787-860 |
| NFSv4.2 SEEK 实现 | `fs/nfs/nfs42proc.c` | L871-910 |
| NFSv4.2 ALLOCATE/DEALLOCATE | `fs/nfs/nfs42proc.c` | L137-185 |
| NFSv4.2 CLONE 实现 | `fs/nfs/nfs42proc.c` | L1253-1355 |
| NFSv4.2 xattr 缓存 | `fs/nfs/nfs42xattr.c` | L1-970 |
| NFSv4 ACL 获取 | `fs/nfs/nfs4proc.c` | L6047-6140 |
| NFSv3 ACL（POSIX） | `fs/nfs/nfs3acl.c` | L1-200 |
| `nfsd_file` 结构体 | `fs/nfsd/filecache.h` | L37-61 |
| nfsd_file 获取接口 | `fs/nfsd/filecache.h` | L75-88 |
| `nfs4_stid` 基类 | `fs/nfsd/state.h` | L112-149 |
| `nfs4_delegation`（服务端） | `fs/nfsd/state.h` | L213-235 |
| `nfsd4_session`（服务端） | `fs/nfsd/state.h` | L367-386 |
| `nfs4_client`（服务端） | `fs/nfsd/state.h` | L448-530 |
| `nfs4_stateowner` | `fs/nfsd/state.h` | L586-597 |
| client 状态枚举 | `fs/nfsd/state.h` | L414-418 |
| 最大 slot 数 | `fs/nfsd/state.h` | L280-286 |
| 共享访问位图操作 | `fs/nfsd/nfs4state.c` | L430-499 |
| client 过期检查 | `fs/nfsd/nfs4state.c` | L163-208 |
| session 引用管理 | `fs/nfsd/nfs4state.c` | L237-270 |
| nfsd 主线程 | `fs/nfsd/nfssvc.c` | L883-957 |
| nfsd_create_serv | `fs/nfsd/nfssvc.c` | L596-640 |
| nfsd_dispatch | `fs/nfsd/nfssvc.c` | L959-1020 |
| nfsd_set_nrthreads | `fs/nfsd/nfssvc.c` | L680-725 |
| nfsd acceptability 检查 | `fs/nfsd/nfsfh.c` | L28-57 |
| XDR 编码辅助内联函数 | `fs/nfsd/xdr4.h` | L62-150 |
| 最大 compound 操作数 | `fs/nfsd/nfsd.h` | L61 |
| `rpcrdma_xprt` 结构体 | `net/sunrpc/xprtrdma/xprt_rdma.h` | L429-440 |
| `rpcrdma_ep` 结构体 | `net/sunrpc/xprtrdma/xprt_rdma.h` | L72-105 |
| `rpcrdma_req` 结构体 | `net/sunrpc/xprtrdma/xprt_rdma.h` | L316-335 |
| `rpcrdma_mr` 结构体 | `net/sunrpc/xprtrdma/xprt_rdma.h` | L241-260 |
| `rpcrdma_buffer` 结构体 | `net/sunrpc/xprtrdma/xprt_rdma.h` | L365-400 |
| RDMA 传输可调参数 | `net/sunrpc/xprtrdma/transport.c` | L67-72 |
| RDMA 连接超时常量 | `net/sunrpc/xprtrdma/xprt_rdma.h` | L58-67 |
| RDMA 发送 SGE 常量 | `net/sunrpc/xprtrdma/xprt_rdma.h` | L304-312 |
| `nfsd_net` 结构体 | `fs/nfsd/netns.h` | L1-100 |
| NFSv4.2 proc 枚举 | `include/linux/nfs4.h` | L683-700 |
| nfs4_file_layout_dsaddr | `fs/nfs/filelayout/filelayout.h` | - |
| flex_files layout_segment | `fs/nfs/flexfilelayout/flexfilelayout.h` | - |

---

*由 Claude Code 分析生成*

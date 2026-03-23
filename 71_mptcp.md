# Linux 内核 MPTCP（多路径 TCP）深度分析

> 源码版本：基于 Linux kernel master 分支（最新 merge tag: `nfsd-7.0-2`）
> 核心分析文件：`net/mptcp/protocol.h`、`net/mptcp/protocol.c`、`net/mptcp/subflow.c`、
> `net/mptcp/options.c`、`net/mptcp/sched.c`、`net/mptcp/pm_netlink.c`、`net/mptcp/ctrl.c`

---

## 目录

1. [MPTCP 协议概述](#1-mptcp-协议概述)
2. [核心数据结构](#2-核心数据结构)
3. [握手流程：MP_CAPABLE 与 MP_JOIN](#3-握手流程mp_capable-与-mp_join)
4. [数据序列号映射与 DSS 选项](#4-数据序列号映射与-dss-选项)
5. [调度器框架](#5-调度器框架)
6. [路径管理器](#6-路径管理器)
7. [发送路径](#7-发送路径)
8. [接收路径与数据重排序](#8-接收路径与数据重排序)
9. [sock_ops 层：socket 拦截机制](#9-sock_ops-层socket-拦截机制)
10. [sysctl 接口与 ip mptcp 命令](#10-sysctl-接口与-ip-mptcp-命令)
11. [fallback 机制](#11-fallback-机制)
12. [连接关闭流程](#12-连接关闭流程)
13. [整体架构图](#13-整体架构图)
14. [token 管理机制深度分析](#14-token-管理机制深度分析)
15. [密钥交换与密码学基础](#15-密钥交换与密码学基础)
16. [subflow 完整生命周期](#16-subflow-完整生命周期)
17. [MPTCP 选项编码与 TCP 选项空间管理](#17-mptcp-选项编码与-tcp-选项空间管理)
18. [拥塞控制与多路径耦合](#18-拥塞控制与多路径耦合)
19. [setsockopt 透明代理与应用兼容性](#19-setsockopt-透明代理与应用兼容性)
20. [用户空间路径管理器（pm_userspace）](#20-用户空间路径管理器pm_userspace)
21. [MPTCP Fast Close 与 MP_RST 机制](#21-mptcp-fast-close-与-mp_rst-机制)
22. [stale 子流检测与恢复](#22-stale-子流检测与恢复)
23. [IPv6 支持与双栈实现](#23-ipv6-支持与双栈实现)
24. [委托动作（Delegated Actions）深度分析](#24-委托动作delegated-actions深度分析)
25. [MIB 统计体系完整解析](#25-mib-统计体系完整解析)
26. [内核初始化流程](#26-内核初始化流程)
27. [MPTCP 与 BPF 集成](#27-mptcp-与-bpf-集成)
28. [同步机制与锁模型](#28-同步机制与锁模型)
29. [性能优化关键路径](#29-性能优化关键路径)
30. [调试与诊断接口](#30-调试与诊断接口)

---

## 1. MPTCP 协议概述

### 1.1 RFC 8684 标准背景

MPTCP（Multipath TCP）由 RFC 8684 定义（前身为 RFC 6824），允许一个 TCP 连接同时使用多个网络路径传输数据，在保持对应用层透明的前提下实现以下目标：

- **提高吞吐量**：利用多条路径的带宽叠加。
- **提高可靠性**：单条路径故障时其余路径接管。
- **无缝移动性**：在 Wi-Fi 和 LTE 之间平滑切换（如 iOS 的 Siri 所使用）。

### 1.2 子流（subflow）概念

MPTCP 的核心抽象是**子流**（subflow）：每一条底层 TCP 连接称为一个子流，多个子流共同承载一个逻辑上的 MPTCP 连接。每个子流都是一个普通的 TCP socket，但在 TCP 选项空间中携带额外的 MPTCP 控制信息。

MPTCP 为每个连接分配一个**连接级序列号空间（DSN，Data Sequence Number）**，独立于每个子流的 TCP 序列号（SSN，Subflow Sequence Number）之上。

### 1.3 Linux 内核实现位置

```
net/mptcp/
|-- protocol.h       # 核心数据结构定义（1369 行）
|-- protocol.c       # 主协议逻辑（sendmsg/recvmsg/close 等，4674 行）
|-- subflow.c        # 子流管理（握手、创建、销毁，2213 行）
|-- options.c        # TCP 选项编解码（MP_CAPABLE/MP_JOIN/DSS 等，1729 行）
|-- sched.c          # 调度器框架与默认调度器（215 行）
|-- pm_netlink.c     # 路径管理器 Netlink 接口（ip mptcp 命令后端）
|-- pm_kernel.c      # 内核路径管理器实现（1638 行）
|-- pm_userspace.c   # 用户空间路径管理器实现
|-- pm.c             # 路径管理器通用逻辑
|-- ctrl.c           # sysctl 配置（net/mptcp/* 参数）
|-- token.c          # 连接 token 管理（用于 MP_JOIN 时的连接匹配，424 行）
|-- crypto.c         # HMAC-SHA256（MP_JOIN 身份验证，52 行）
|-- sockopt.c        # MPTCP 特有的 setsockopt/getsockopt（1654 行）
|-- mib.c            # MIB 统计计数器
|-- mib.h            # MIB 枚举定义（91 个计数器）
|-- diag.c           # socket 诊断接口（ss 命令输出）
|-- fastopen.c       # TCP Fast Open 支持
|-- syncookies.c     # SYN cookie 支持
|-- bpf.c            # BPF 调度器/路径管理器集成
|-- mptcp_pm_gen.c   # Netlink 策略生成代码
```

---

## 2. 核心数据结构

### 2.1 mptcp_sock（msk）—— MPTCP 逻辑连接

`mptcp_sock` 定义于 `net/mptcp/protocol.h` 第 272 行，是用户空间可见的 MPTCP socket 对象，继承自 `inet_connection_sock`：

```c
// net/mptcp/protocol.h: 272
struct mptcp_sock {
    /* inet_connection_sock must be the first member */
    struct inet_connection_sock sk;

    u64     local_key;       /* 本端密钥（用于 MP_CAPABLE），受第一个子流锁保护 */
    u64     remote_key;      /* 对端密钥，同上 */
    u64     write_seq;       /* 下一个要写入的 DSN */
    u64     bytes_sent;      /* 发送字节统计 */
    u64     snd_nxt;         /* 已提交到子流的最大 DSN */
    u64     bytes_received;  /* 接收字节统计 */
    u64     ack_seq;         /* 已接收并处理的最大 DSN */
    atomic64_t rcv_wnd_sent; /* 已发送的接收窗口 */
    u64     rcv_data_fin_seq;/* 收到的对端 DATA_FIN 序列号 */
    u64     bytes_retrans;   /* 重传字节统计 */
    u64     bytes_consumed;  /* 已被应用层消费的字节数 */
    int     snd_burst;       /* 当前 burst 允许发送的最大字节数 */
    int     old_wspace;      /* 上次写空间缓存 */
    u64     recovery_snd_nxt;/* 恢复模式下允许接受到的最大 DSN */
    u64     bytes_acked;     /* 已被 DATA_ACK 确认的字节数 */
    u64     snd_una;         /* 已收到 DATA_ACK 确认的最大 DSN */
    u64     wnd_end;         /* 当前接收窗口终点 */
    u32     last_data_sent;  /* 上次发送数据的 jiffies 时间戳 */
    u32     last_data_recv;  /* 上次接收数据的 jiffies 时间戳 */
    u32     last_ack_recv;   /* 上次收到 ACK 的 jiffies 时间戳 */
    unsigned long timer_ival;/* 重传定时器间隔 */
    u32     token;           /* 32 位连接 token（用于 MP_JOIN 匹配）*/

    unsigned long flags;     /* 原子标志位（MPTCP_FALLBACK_DONE 等）*/
    unsigned long cb_flags;  /* release 回调标志（MPTCP_PUSH_PENDING 等）*/

    bool    recovery;        /* 关闭子流后写队列数据已重注入 */
    bool    can_ack;         /* 是否可以发送 ACK */
    bool    fully_established;/* MPC 握手完成标志 */
    bool    rcv_data_fin;    /* 是否收到对端 DATA_FIN */
    bool    snd_data_fin_enable; /* 是否启动本端 DATA_FIN 发送 */
    bool    rcv_fastclose;   /* 是否收到 MP_FASTCLOSE */
    bool    use_64bit_ack;   /* 是否收到过 64 位 DSN，进而发送 64 位 ACK */
    bool    csum_enabled;    /* DSS checksum 是否启用 */
    bool    allow_infinite_fallback; /* 允许退化为普通 TCP */

    u8      pending_state;   /* 子流请求设置的 sk_state，受 data_lock 保护 */
    u8      mpc_endpoint_id; /* MPC 握手使用的本地端点 ID */
    u8      recvmsg_inq:1,   /* 启用 TCP_INQ cmsg */
            cork:1,          /* TCP_CORK */
            nodelay:1,       /* TCP_NODELAY */
            fastopening:1,   /* 正在进行 TFO */
            in_accept_queue:1,/* 在监听 socket 的 accept 队列中 */
            free_first:1,    /* 第一个子流可以直接释放 */
            rcvspace_init:1, /* 接收空间已初始化 */
            fastclosing:1;   /* 正在执行快速关闭 */

    u32     notsent_lowat;   /* TCP_NOTSENT_LOWAT 阈值 */
    int     keepalive_cnt;   /* TCP_KEEPCNT */
    int     keepalive_idle;  /* TCP_KEEPIDLE */
    int     keepalive_intvl; /* TCP_KEEPINTVL */
    int     maxseg;          /* TCP_MAXSEG */

    struct work_struct work;        /* 工作队列项（异步任务）*/
    struct sk_buff  *ooo_last_skb;  /* 乱序队列最后一个 skb（O(1) 快速追加优化）*/
    struct rb_root  out_of_order_queue; /* 乱序接收队列（红黑树，以 DSN 为键）*/
    struct list_head conn_list;   /* 所有已建立子流的链表 */
    struct list_head rtx_queue;   /* 待重传的 mptcp_data_frag 链表 */
    struct mptcp_data_frag *first_pending; /* 指向下一个待发送片段 */
    struct list_head join_list;   /* 等待加入的子流链表 */
    struct sock *first;           /* 第一个子流 TCP socket（主子流）*/

    struct mptcp_pm_data    pm;   /* 路径管理器状态 */
    struct mptcp_sched_ops  *sched; /* 当前调度器 */

    struct {
        int   space;  /* 上一个测量窗口的字节复制数 */
        int   copied; /* 当前测量窗口的字节复制数 */
        u64   time;   /* 测量窗口开始时间 */
        u64   rtt_us; /* 各子流中最大的 RTT（微秒）*/
    } rcvq_space;     /* 接收队列空间自适应调整 */

    u8      scaling_ratio;   /* 发送缓冲区缩放比例 */
    bool    allow_subflows;  /* 允许新建子流 */
    u32     subflow_id;      /* 子流编号计数器（单调递增）*/
    u32     setsockopt_seq;  /* setsockopt 序列号（子流同步检测）*/
    char    ca_name[TCP_CA_NAME_MAX]; /* 拥塞控制算法名称 */

    spinlock_t fallback_lock; /* 保护 fallback/allow_infinite_fallback/allow_join */

    struct list_head backlog_list;  /* backlog skb 列表，受 data_lock 保护 */
    u32     backlog_len;            /* backlog 长度 */
    u32     backlog_unaccounted;    /* 未计入配额的 backlog 字节数 */
};
```

**关键字段说明：**

| 字段 | 作用 |
|------|------|
| `local_key` / `remote_key` | MP_CAPABLE 握手中交换的 64 位密钥，用于派生 token 和 IDSN |
| `write_seq` | 应用层写入的下一个 DSN（由 `mptcp_sendmsg` 递增）|
| `snd_nxt` | 已提交给子流发送的最大 DSN |
| `snd_una` | 收到 DATA_ACK 确认的最大 DSN |
| `ack_seq` | 已接收并向应用层交付的最大 DSN |
| `wnd_end` | 当前 MPTCP 接收窗口终点（= `ack_seq` + 接收窗口大小）|
| `conn_list` | 所有活跃子流的链表，通过 `mptcp_subflow_context.node` 串联 |
| `rtx_queue` | MPTCP 级别的发送队列，元素为 `mptcp_data_frag` |
| `out_of_order_queue` | 基于 DSN 的乱序重排队列（红黑树）|
| `sched` | 调度器指针，默认指向 `mptcp_sched_default` |
| `setsockopt_seq` | 当新子流加入时，通过对比此序列号决定是否需要同步 socket 选项 |
| `rcvq_space` | 类似 TCP 的接收队列空间自动调整，根据 RTT 和吞吐量动态扩展 `sk_rcvbuf` |

### 2.2 mptcp_subflow_context —— 子流上下文

每个子流 `tcp_sock` 通过 ULP（Upper Layer Protocol）机制携带一个 `mptcp_subflow_context` 指针，该结构定义于 `net/mptcp/protocol.h` 第 507 行：

```c
// net/mptcp/protocol.h: 507
struct mptcp_subflow_context {
    struct list_head node;   /* 挂入 mptcp_sock.conn_list */

    /* struct_group(reset, ...) 包含所有可批量清零的字段 */
    struct_group(reset,
        unsigned long avg_pacing_rate; /* 指数平均 pacing rate，受 msk 锁保护 */
        u64     local_key;       /* 本端密钥（MPC 子流） */
        u64     remote_key;      /* 对端密钥 */
        u64     idsn;            /* 初始数据序列号（Initial DSN）*/
        u64     map_seq;         /* 当前 DSS mapping 的起始 DSN */
        u64     rcv_wnd_sent;    /* 子流已发送的接收窗口 */
        u32     snd_isn;         /* 子流 SYN 序列号（发送端）*/
        u32     token;           /* 连接 token */
        u32     rel_write_seq;   /* 子流相对写序列号 */
        u32     map_subflow_seq; /* 当前 DSS mapping 的起始 SSN（相对值）*/
        u32     ssn_offset;      /* 子流 SYN 序列号偏移量，用于计算相对 SSN */
        u32     map_data_len;    /* 当前 DSS mapping 覆盖的数据长度 */
        __wsum  map_data_csum;   /* 当前 mapping 累积的 checksum */
        u32     map_csum_len;    /* 已参与 checksum 计算的数据长度 */

        /* 状态位（共 32 位）*/
        u32     request_mptcp:1, /* 将发送 MP_CAPABLE */
                request_join:1,  /* 将发送 MP_JOIN */
                request_bkup:1,  /* 将请求 backup 标志 */
                mp_capable:1,    /* 对端支持 MPTCP */
                mp_join:1,       /* 对端正在 JOIN */
                pm_notified:1,   /* 已向路径管理器报告 established */
                conn_finished:1, /* 连接完成处理 */
                map_valid:1,     /* DSS mapping 有效 */
                map_csum_reqd:1, /* mapping 需要 checksum */
                map_data_fin:1,  /* mapping 含 DATA_FIN */
                mpc_map:1,       /* MPC 首包携带 mapping */
                backup:1,        /* 是否为备用子流 */
                send_mp_prio:1,  /* 需要发送 MP_PRIO */
                send_mp_fail:1,  /* 需要发送 MP_FAIL */
                send_fastclose:1,/* 需要发送 MP_FASTCLOSE */
                send_infinite_map:1, /* 需要发送 Infinite Map */
                remote_key_valid:1,  /* 已收到对端密钥 */
                disposable:1,    /* ctx 在 ULP release 时可以释放 */
                closing:1,       /* 不能再向 msk 传递接收数据 */
                stale:1,         /* 子流无法收发，暂不用于发送 */
                valid_csum_seen:1,/* 至少验证过一次有效 checksum */
                is_mptfo:1,      /* 子流正在做 TFO */
                close_event_done:1, /* 已完成 post-closed 处理 */
                mpc_drop:1,      /* MPC 选项在重传中被丢弃 */
                __unused:8;

        bool    data_avail;      /* 有可向 msk 移动的数据 */
        bool    scheduled;       /* 调度器已选中此子流 */
        bool    pm_listener;     /* 由内核 PM 管理的监听器 */
        bool    fully_established; /* 子流路径已验证（JOIN 完成）*/

        u32     lent_mem_frag;   /* 借给 msk 的 page frag 内存（对齐计数）*/
        u32     remote_nonce;    /* MP_JOIN 中对端的 nonce */
        u64     thmac;           /* 收到的截断 HMAC（MP_JOIN SYN-ACK）*/
        u32     local_nonce;     /* 本地生成的 nonce */
        u32     remote_token;    /* MP_JOIN 中收到的 token（用于验证）*/

        union {
            u8  hmac[MPTCPOPT_HMAC_LEN]; /* MPJ 子流的完整 HMAC */
            u64 iasn;                    /* MPC 子流的初始 ACK 序列号 */
        };

        s16     local_id;        /* 本地地址 ID（负值表示未初始化）*/
        u8      remote_id;       /* 远端地址 ID */
        u8      reset_seen:1;    /* 收到了 MPTCP RST */
        u8      reset_transient:1;/* RST 是临时性的 */
        u8      reset_reason:4;  /* RST 原因码 */
        u8      stale_count;     /* 连续检测到 stale 的次数 */

        u32     subflow_id;      /* 子流编号（从 msk.subflow_id 分配）*/
        long    delegated_status;/* 委托动作标志位 */
        unsigned long fail_tout; /* MP_FAIL 超时时间 */
    );

    struct list_head delegated_node; /* 链入 delegated_actions，由本地 BH 保护 */

    u32     setsockopt_seq;  /* 上次同步 msk 选项时的序列号 */
    u32     stale_rcv_tstamp;/* 检测到 stale 时的接收时间戳 */
    int     cached_sndbuf;   /* 上次同步时的 sndbuf 大小，受 msk 锁保护 */

    struct sock *tcp_sock;   /* 指回到 tcp_sock */
    struct sock *conn;       /* 指向父 mptcp_sock */
    const struct inet_connection_sock_af_ops *icsk_af_ops; /* 保存原始 af_ops */
    void (*tcp_state_change)(struct sock *sk); /* 保存原始状态变更回调 */
    void (*tcp_error_report)(struct sock *sk); /* 保存原始错误报告回调 */

    struct rcu_head rcu;     /* RCU 释放头 */
};
```

**访问方式：**

```c
// net/mptcp/protocol.h: 595
static inline struct mptcp_subflow_context *
mptcp_subflow_ctx(const struct sock *sk)
{
    const struct inet_connection_sock *icsk = inet_csk(sk);
    /* Use RCU on icsk_ulp_data only for sock diag code */
    return (__force struct mptcp_subflow_context *)icsk->icsk_ulp_data;
}
```

子流 `tcp_sock` 通过 `icsk_ulp_data` 字段存储 `mptcp_subflow_context` 指针，这是 Linux TCP ULP 机制的标准用法。反向访问通过 `subflow->conn` 拿到父 `mptcp_sock`，通过 `subflow->tcp_sock` 拿到对应的 `tcp_sock`。

`struct_group(reset, ...)` 是一个内核宏，将字段分组以便批量初始化（`memset(&subflow->reset, 0, sizeof(subflow->reset))`），在子流连接重置时高效清零，见 `net/mptcp/protocol.h:611`：

```c
// net/mptcp/protocol.h: 611
static inline void
mptcp_subflow_ctx_reset(struct mptcp_subflow_context *subflow)
{
    memset(&subflow->reset, 0, sizeof(subflow->reset));
    subflow->request_mptcp = 1;
    WRITE_ONCE(subflow->local_id, -1);
}
```

### 2.3 mptcp_data_frag —— 发送队列片段

```c
// net/mptcp/protocol.h: 261
struct mptcp_data_frag {
    struct list_head list;
    u64 data_seq;       /* 该片段的起始 DSN */
    u16 data_len;       /* 片段数据长度 */
    u16 offset;         /* 在 page 中的偏移 */
    u16 overhead;       /* 结构体本身占用的头部开销 */
    u16 already_sent;   /* 已提交给子流发送的字节数 */
    struct page *page;  /* 零拷贝 page */
};
```

`mptcp_data_frag` 是 MPTCP 发送层的基本单元。发送数据时，`mptcp_sendmsg` 将用户数据写入 page 并创建 `mptcp_data_frag`，挂入 `msk->rtx_queue`。子流选定后再从 frag 中切片下发给 `tcp_sendmsg`。

`already_sent` 字段允许同一个 frag 被部分发送：当 burst 耗尽或子流拥塞时，可以从 `already_sent` 处继续发送剩余数据，也支持多个子流同时从同一 frag 的不同偏移发送（虽然默认调度器不这样做）。

### 2.4 mptcp_skb_cb —— SKB 的 MPTCP 元数据

```c
// net/mptcp/protocol.h: 128
struct mptcp_skb_cb {
    u64 map_seq;        /* 该 skb 对应的起始 DSN */
    u64 end_seq;        /* 该 skb 对应的结束 DSN（不含）*/
    u32 offset;         /* skb 数据在逻辑序列中的偏移 */
    u8  has_rxtstamp;   /* 是否携带接收时间戳 */
    u8  cant_coalesce;  /* 禁止与相邻 skb 合并 */
};
#define MPTCP_SKB_CB(__skb) ((struct mptcp_skb_cb *)&((__skb)->cb[0]))
```

接收路径中，每个 skb 的 `cb` 字段被覆写为 `mptcp_skb_cb`，记录该 skb 在连接级 DSN 空间的位置，用于乱序重排。

在 `net/mptcp/protocol.c:4613` 有一个编译期检查：

```c
BUILD_BUG_ON(sizeof(struct mptcp_skb_cb) > sizeof_field(struct sk_buff, cb));
```

这确保了 `mptcp_skb_cb`（22 字节）不会超过 `skb->cb`（48 字节）的容量。

### 2.5 mptcp_options_received —— 选项解析结果

```c
// net/mptcp/protocol.h: 145
struct mptcp_options_received {
    u64 sndr_key;        /* MP_CAPABLE SYN-ACK 中的发送端密钥 */
    u64 rcvr_key;        /* MP_CAPABLE ACK 中的接收端密钥 */
    u64 data_ack;        /* DSS 中的 DATA_ACK */
    u64 data_seq;        /* DSS 中的 DSN */
    u32 subflow_seq;     /* DSS 中的子流序列号 */
    u16 data_len;        /* DSS mapping 的数据长度 */
    __sum16 csum;        /* DSS checksum */
    struct_group(status,
        u16 suboptions;  /* 已识别的选项位集合（OPTION_MPTCP_* 位掩码）*/
        u16 use_map:1,
            dsn64:1,
            data_fin:1,
            use_ack:1,
            ack64:1,
            mpc_map:1,
            reset_reason:4,
            reset_transient:1,
            echo:1,
            backup:1,
            deny_join_id0:1,
            __unused:2;
    );
    u8  join_id;         /* MP_JOIN 中的地址 ID */
    u32 token;           /* MP_JOIN 中的连接 token */
    u32 nonce;           /* MP_JOIN 中的随机数 */
    u64 thmac;           /* MP_JOIN SYN-ACK 中的截断 HMAC */
    u8  hmac[MPTCPOPT_HMAC_LEN]; /* MP_JOIN ACK 中的完整 HMAC（20 字节）*/
    struct mptcp_addr_info addr; /* ADD_ADDR 中的地址信息 */
    struct mptcp_rm_list rm_list;/* RM_ADDR 中的地址 ID 列表 */
    u64 ahmac;           /* ADD_ADDR 中的 8 字节鉴权 HMAC */
    u64 fail_seq;        /* MP_FAIL 中的失败序列号 */
};
```

### 2.6 mptcp_subflow_request_sock —— SYN 请求 socket

```c
// net/mptcp/protocol.h: 465
struct mptcp_subflow_request_sock {
    struct tcp_request_sock sk;  /* 继承自 TCP 请求 socket */
    u16  mp_capable:1,           /* 是 MPC 握手 */
         mp_join:1,              /* 是 JOIN 握手 */
         backup:1,               /* 请求 backup 标志 */
         request_bkup:1,
         csum_reqd:1,            /* 需要 checksum */
         allow_join_id0:1;       /* 允许 JOIN ID=0 */
    u8   local_id;               /* 本地端点 ID */
    u8   remote_id;              /* 远端端点 ID */
    u64  local_key;              /* 服务端生成的密钥 */
    u64  idsn;                   /* 从密钥派生的 IDSN */
    u32  token;                  /* 从密钥派生的 token */
    u32  ssn_offset;             /* SYN 序列号，用于计算 SSN 偏移 */
    u64  thmac;                  /* 生成的截断 HMAC */
    u32  local_nonce;            /* 本地 nonce */
    u32  remote_nonce;           /* 对端 nonce */
    struct mptcp_sock *msk;      /* 对应的 mptcp_sock（JOIN 时使用）*/
    struct hlist_nulls_node token_node; /* 挂入 token hash 桶的请求链 */
};
```

### 2.7 mptcp_pm_data —— 每连接路径管理状态

```c
// net/mptcp/protocol.h: 217
struct mptcp_pm_data {
    struct mptcp_addr_info local;   /* 当前使用的本地地址 */
    struct mptcp_addr_info remote;  /* 对端宣告的远端地址 */
    struct list_head anno_list;     /* 已通告但未确认的地址（ADD_ADDR 重传用）*/
    struct list_head userspace_pm_local_addr_list; /* 用户空间 PM 的本地地址列表 */

    spinlock_t  lock;            /* 保护整个 pm data */

    struct_group(reset,          /* 可批量清零的字段 */
        u8  addr_signal;         /* 待发送的信号类型 */
        bool server_side;        /* 是否为服务端 */
        bool work_pending;       /* PM 工作队列有待处理任务 */
        bool accept_addr;        /* 是否接受对端 ADD_ADDR */
        bool accept_subflow;     /* 是否接受对端发起的新子流 */
        bool remote_deny_join_id0; /* 对端拒绝 JOIN ID=0 */
        u8  add_addr_signaled;   /* 已通告的 ADD_ADDR 数量 */
        u8  add_addr_accepted;   /* 已接受的 ADD_ADDR 数量 */
        u8  local_addr_used;     /* 已用于新建子流的本地地址数 */
        u8  pm_type;             /* 路径管理器类型（0=kernel, 1=userspace）*/
        u8  extra_subflows;      /* 额外子流数量 */
        u8  status;              /* PM 状态位（mptcp_pm_status 枚举）*/
    );

    DECLARE_BITMAP(id_avail_bitmap, MPTCP_PM_MAX_ADDR_ID + 1); /* 可用地址 ID 位图 */
    struct mptcp_rm_list rm_list_tx; /* 待发送 RM_ADDR 列表 */
    struct mptcp_rm_list rm_list_rx; /* 已接收 RM_ADDR 列表 */
};
```

### 2.8 数据结构关系总览

```
用户空间
    |  AF_INET/AF_INET6 socket (IPPROTO_MPTCP)
    v
+--------------------------------------------------------------+
|   mptcp_sock (msk)                                           |
|   +-- inet_connection_sock (sk)                              |
|   |     +-- inet_sock                                        |
|   |           +-- sock (通用 socket)                         |
|   |                                                          |
|   local_key=0xABCD... / remote_key=0xEF01...                |
|   write_seq=5000 / snd_nxt=4800 / snd_una=4200              |
|   ack_seq=8192 / wnd_end=73728                               |
|   token=0x12345678                                           |
|   sched --> [mptcp_sched_default]                            |
|   pm --> [mptcp_pm_data]                                     |
|        |                                                     |
|   conn_list --+----------------------------------+           |
|               |                                  |           |
|   rtx_queue --+--> [dfrag1] --> [dfrag2] --> ... |           |
|   out_of_order_queue (rb_root)                   |           |
+--------------------------------------------------------------+
                |                                  |
                v                                  v
  +---------------------------+     +---------------------------+
  |  mptcp_subflow_context    |     |  mptcp_subflow_context    |
  |  (subflow 1: 主子流)       |     |  (subflow 2: JOIN 子流)   |
  |  node (conn_list 节点)    |     |  node                     |
  |  map_seq=4096             |     |  map_seq=4096             |
  |  map_subflow_seq=100      |     |  map_subflow_seq=50       |
  |  ssn_offset=1000          |     |  ssn_offset=2000          |
  |  local_id=0               |     |  local_id=1               |
  |  backup=0                 |     |  backup=1                 |
  |  scheduled=true           |     |  scheduled=false          |
  |  avg_pacing_rate=1.2Gbps  |     |  avg_pacing_rate=500Mbps  |
  |  *tcp_sock --+            |     |  *tcp_sock --+            |
  |  *conn (msk)              |     |  *conn (msk)              |
  +---------------------------+     +---------------------------+
               |                                 |
               v                                 v
  +------------------+                +------------------+
  |   tcp_sock       |                |   tcp_sock       |
  |   (ssk1)         |                |   (ssk2)         |
  |   icsk_ulp_data--+--> subflow1    |   icsk_ulp_data--+--> subflow2
  |   sk_rcv_queue   |                |   sk_rcv_queue   |
  |   sk_write_queue |                |   sk_write_queue |
  |   TCP 拥塞控制   |                |   TCP 拥塞控制   |
  +--------+---------+                +--------+---------+
           |                                   |
           v                                   v
     192.168.1.1:50000                   10.0.0.1:50001
     --> 192.168.1.2:443                 --> 10.0.0.2:443
     (Wi-Fi 路径)                        (LTE 路径)
```

---

## 3. 握手流程：MP_CAPABLE 与 MP_JOIN

### 3.1 MP_CAPABLE 握手（新建连接）

MP_CAPABLE 选项的子类型编号为 `MPTCPOPT_MP_CAPABLE = 0`，定义于 `net/mptcp/protocol.h` 第 42 行。

#### 选项长度（`net/mptcp/protocol.h` 第 53 行）：

| 阶段 | 选项长度 | 内容 |
|------|----------|------|
| SYN | 4 字节 | 版本 + 标志位（TCPOLEN_MPTCP_MPC_SYN = 4）|
| SYN-ACK | 12 字节 | 版本 + 标志位 + 发送端密钥（64 位）|
| ACK | 20 字节 | 版本 + 标志位 + 发送端密钥 + 接收端密钥 |
| ACK (含数据) | 22 字节 | 同上 + 首段 DSS 数据长度（TCPOLEN_MPTCP_MPC_ACK_DATA）|
| ACK (含数据+csum) | 24 字节 | 同上 + 2 字节 checksum |

#### 标志位（`net/mptcp/protocol.h` 第 89 行）：

```c
#define MPTCP_CAP_CHECKSUM_REQD  BIT(7)  /* 要求 DSS checksum */
#define MPTCP_CAP_EXTENSIBILITY  BIT(6)  /* 保留扩展位 */
#define MPTCP_CAP_DENY_JOIN_ID0  BIT(5)  /* 拒绝 JOIN ID=0（禁止以初始地址新建子流）*/
#define MPTCP_CAP_HMAC_SHA256    BIT(0)  /* 使用 HMAC-SHA256（必须置位）*/
```

#### 握手时序：

```
客户端                                           服务端
  |                                                |
  |-- SYN [MP_CAPABLE v1, flags] -------------->  |  (4B 选项)
  |   (随机生成 local_key，但 SYN 不发送密钥)      |  生成随机 local_key_S
  |   检查 MD5SIG 冲突，选项空间检查               |  mptcp_token_new_request()
  |                                                |  将 req 挂入 token hash 桶
  |<-- SYN-ACK [MP_CAPABLE, Key-S] -------------- |  (12B 选项)
  |   记录 remote_key = Key-S                      |  已知 remote_key = Key-C (SYN 中暂无)
  |                                                |
  |-- ACK [MP_CAPABLE, Key-C, Key-S] ---------->  |  (20B 选项，含两个密钥)
  |   mptcp_finish_connect():                      |  mptcp_token_accept()
  |     local_key = Key-C                          |  将 req 替换为 msk，挂入 msk_chain
  |     remote_key = Key-S                         |  mptcp_crypto_key_sha(Key-S) => token, IDSN_S
  |     token = SHA256(Key-C)[0:31]                |  mptcp_crypto_key_sha(Key-C) => IDSN_C
  |     idsn = SHA256(Key-C)[192:255]              |  msk->fully_established = true
  |                                                |
  |             连接建立完成，开始数据传输           |
```

#### 内核处理入口（`net/mptcp/subflow.c` 第 147 行）：

```c
// net/mptcp/subflow.c: 147
static int subflow_check_req(struct request_sock *req,
                             const struct sock *sk_listener,
                             struct sk_buff *skb)
{
    struct mptcp_options_received mp_opt;
    bool opt_mp_capable, opt_mp_join;

#ifdef CONFIG_TCP_MD5SIG
    /* MD5SIG 与 MPTCP 不兼容（选项空间竞争）*/
    if (rcu_access_pointer(tcp_sk(sk_listener)->md5sig_info)) {
        subflow_add_reset_reason(skb, MPTCP_RST_EMPTCP);
        return -EINVAL;
    }
#endif

    mptcp_get_options(skb, &mp_opt);
    opt_mp_capable = !!(mp_opt.suboptions & OPTION_MPTCP_MPC_SYN);
    opt_mp_join    = !!(mp_opt.suboptions & OPTION_MPTCP_MPJ_SYN);

    if (opt_mp_capable && listener->request_mptcp) {
        int retries = MPTCP_TOKEN_MAX_RETRIES;
        subflow_req->ssn_offset = TCP_SKB_CB(skb)->seq;
again:
        /* 随机生成密钥，密钥不能为 0 */
        do {
            get_random_bytes(&subflow_req->local_key,
                             sizeof(subflow_req->local_key));
        } while (subflow_req->local_key == 0);

        err = mptcp_token_new_request(req);
        if (err == 0)
            subflow_req->mp_capable = 1;
        else if (retries-- > 0)
            goto again;   /* token 冲突，重试 */
        else
            SUBFLOW_REQ_INC_STATS(req, MPTCP_MIB_TOKENFALLBACKINIT);
    }
}
```

注意：token 生成失败会导致 `mp_capable = 0`，最终在 ACK 处理中 fallback 到普通 TCP。

### 3.2 MP_JOIN 握手（新增子流）

MP_JOIN 用于向已有 MPTCP 连接添加新子流，子类型编号为 `MPTCPOPT_MP_JOIN = 1`。

#### 选项长度（`net/mptcp/protocol.h` 第 57 行）：

| 阶段 | 长度 | 内容 |
|------|------|------|
| SYN | 12 字节 | 标志(B)+地址ID(8位) + 连接Token(32位) + 随机Nonce(32位) |
| SYN-ACK | 16 字节 | 标志(B)+地址ID(8位) + 截断HMAC(64位) + 随机Nonce(32位) |
| ACK | 24 字节 | 保留(32位) + 完整HMAC(160位) |

#### HMAC 计算（`net/mptcp/subflow.c` 第 50 行）：

```c
// net/mptcp/subflow.c: 50
static void subflow_generate_hmac(u64 key1, u64 key2,
                                  u32 nonce1, u32 nonce2, void *hmac)
{
    u8 msg[8];
    put_unaligned_be32(nonce1, &msg[0]);
    put_unaligned_be32(nonce2, &msg[4]);
    mptcp_crypto_hmac_sha(key1, key2, msg, 8, hmac);
}
```

- **SYN-ACK 截断 HMAC（thmac）**：
  `HMAC-SHA256(Key_S || Key_C, Nonce_S || Nonce_C)` 的高 64 位
- **ACK 完整 HMAC（hmac）**：
  `HMAC-SHA256(Key_C || Key_S, Nonce_C || Nonce_S)` 的全部 160 位（SHA256 输出 256 位，取低 160 位）

密钥顺序在两个方向是交换的，确保双向验证的不可伪造性。

#### JOIN 握手详细时序：

```
客户端（已有主子流，msk 已建立）                    服务端
  |                                                    |
  | [路径管理器发现新地址/路径]                          |
  | mptcp_pm_create_subflow_or_signal_addr()            |
  | __mptcp_subflow_connect(msk, local, remote)         |
  |                                                    |
  |-- SYN [MP_JOIN, token=T, id=1, nonce=Na] ------>  |
  |   T = msk->token                                   |  token 查找：
  |   Na = get_random_bytes()                          |  mptcp_token_get_sock(net, T)
  |                                                    |  找到对应 msk
  |                                                    |  生成 local_nonce = Nb
  |                                                    |  thmac = HMAC(Key_S,Key_C,Nb,Na)[63:0]
  |                                                    |  subflow_req->mp_join = 1
  |                                                    |  subflow_req->msk = found_msk
  |<-- SYN-ACK [MP_JOIN, thmac, addr_id=0, nonce=Nb] -|  (16B 选项)
  |   验证 thmac（本地重算对比）                         |
  |   若 thmac 错误 => MPTCP_MIB_JOINSYNACKMAC          |
  |                                                    |
  |-- ACK [MP_JOIN, hmac=full_hmac] --------------->  |
  |   full_hmac = HMAC(Key_C,Key_S,Na,Nb)[all]        |  服务端验证 full_hmac
  |                                                    |  mptcp_finish_join()
  |                                                    |  subflow 加入 msk->conn_list
  |             新子流加入成功                          |  MPTCP_EVENT_SUB_ESTABLISHED
```

#### token 查找（`net/mptcp/subflow.c` 第 85 行）：

```c
// net/mptcp/subflow.c: 85
static struct mptcp_sock *subflow_token_join_request(struct request_sock *req)
{
    struct mptcp_subflow_request_sock *subflow_req = mptcp_subflow_rsk(req);
    struct mptcp_sock *msk;
    int local_id;

    msk = mptcp_token_get_sock(sock_net(req_to_sk(req)), subflow_req->token);
    if (!msk) {
        SUBFLOW_REQ_INC_STATS(req, MPTCP_MIB_JOINNOTOKEN);
        return NULL;
    }

    local_id = mptcp_pm_get_local_id(msk, (struct sock_common *)req);
    if (local_id < 0) {
        sock_put((struct sock *)msk);
        return NULL;
    }

    subflow_req->local_id = local_id;
    subflow_req->request_bkup = mptcp_pm_is_backup(msk, (struct sock_common *)req);
    return msk;
}
```

`mptcp_pm_get_local_id` 查询路径管理器，确认该请求的目标地址是否在允许列表中，并返回对应的地址 ID。

### 3.3 SYN Cookie 支持

MPTCP 支持 TCP SYN Cookie（`net/mptcp/syncookies.c`），在服务端处于 SYN 洪水保护状态时仍能进行 MPTCP 握手。SYN Cookie 模式下，token 已存在时直接跳过 `mptcp_token_new_request()`：

```c
// net/mptcp/subflow.c: 197
if (unlikely(req->syncookie)) {
    mptcp_crypto_key_sha(subflow_req->local_key,
                         &subflow_req->token,
                         &subflow_req->idsn);
    if (mptcp_token_exists(subflow_req->token)) {
        if (retries-- > 0)
            goto again;
        SUBFLOW_REQ_INC_STATS(req, MPTCP_MIB_TOKENFALLBACKINIT);
    } else {
        subflow_req->mp_capable = 1;
    }
    return 0;
}
```

---

## 4. 数据序列号映射与 DSS 选项

### 4.1 DSS（Data Sequence Signal）选项格式

DSS 子类型编号为 `MPTCPOPT_DSS = 2`，是 MPTCP 数据传输阶段最核心的选项。

#### DSS 标志位（`net/mptcp/protocol.h` 第 98 行）：

```c
#define MPTCP_DSS_DATA_FIN  BIT(4)  /* 数据 FIN（整个连接级数据流结束）*/
#define MPTCP_DSS_DSN64     BIT(3)  /* DSN 为 64 位（否则 32 位）*/
#define MPTCP_DSS_HAS_MAP   BIT(2)  /* 携带 DSN-SSN 映射 */
#define MPTCP_DSS_ACK64     BIT(1)  /* DATA_ACK 为 64 位 */
#define MPTCP_DSS_HAS_ACK   BIT(0)  /* 携带 DATA_ACK */
```

#### DSS 选项内存布局（可变长，最小 4 字节）：

```
+--------+--------+-------------------+
|  0x1e  |  LEN   | SubType(2) | flags |
|  (Kind)| (1B)   |  (4bit)    | (8bit)|
+--------+--------+---+-------+--------+
                   2B  (基础头)
                       |
          +-----------+-----------+----------+----------+
          |  DATA_ACK              |  DSN                |
          |  (可选, 4 或 8 字节)    |  (可选, 4 或 8 字节) |
          +--------------------+--+----+----------+------+
                                    SF_SEQ(4B)  DATA_LEN(2B)
                                                    |
                                               [CSUM(2B)] 可选
```

**各变体长度对照：**

| 变体 | 公式 | 典型值 |
|------|------|--------|
| 仅 DATA_ACK (32位) | 4+4=8 | 8B |
| 仅 DATA_ACK (64位) | 4+8=12 | 12B |
| MAP only (32位 DSN) | 4+10=14 | 14B |
| MAP only (64位 DSN) | 4+14=18 | 18B |
| ACK(32位)+MAP(32位) | 4+4+10=18 | 18B |
| ACK(64位)+MAP(64位) | 4+8+14=26 | 26B |
| ACK(64位)+MAP(64位)+CSUM | 4+8+14+2=28 | 28B |

### 4.2 DSN-SSN 映射原理

每个子流的 TCP 序列号空间（SSN，Subflow Sequence Number）与连接级数据序列号空间（DSN，Data Sequence Number）之间通过 DSS 建立映射关系。

**映射公式：**

```
relative_ssn = tcp_sk(ssk)->copied_seq - subflow->ssn_offset
map_offset   = relative_ssn - subflow->map_subflow_seq
DSN          = subflow->map_seq + map_offset
```

内核实现（`net/mptcp/protocol.h` 第 691 行）：

```c
// net/mptcp/protocol.h: 691
static inline u64
mptcp_subflow_get_map_offset(const struct mptcp_subflow_context *subflow)
{
    return tcp_sk(mptcp_subflow_tcp_sock(subflow))->copied_seq -
                  subflow->ssn_offset -
                  subflow->map_subflow_seq;
}

// net/mptcp/protocol.h: 699
static inline u64
mptcp_subflow_get_mapped_dsn(const struct mptcp_subflow_context *subflow)
{
    return subflow->map_seq + mptcp_subflow_get_map_offset(subflow);
}
```

**字段含义图解：**

```
TCP 序列号空间（子流 1）:
  0                ssn_offset=1000                              copied_seq=2500
  |----------------|-------------------------------------|----------|
                   |<--- map_subflow_seq=100 ----------->|<- off -->|
                   |    DSS mapping 起始（相对 SSN=100）   |   = 1400 |

DSN 空间:
  map_seq=4096                                          mapped_dsn
  |------------------------------------------------->   = 4096 + (2500-1000-100) = 5496
```

### 4.3 DSS 选项解析（`net/mptcp/options.c`）

TCP 选项在 `mptcp_get_options` 中解析，DSS 处理片段：

```c
// net/mptcp/options.c: ~155
case MPTCPOPT_DSS:
    flags = (*ptr++) & MPTCP_DSS_FLAG_MASK;
    mp_opt->data_fin = (flags & MPTCP_DSS_DATA_FIN) != 0;
    mp_opt->dsn64    = (flags & MPTCP_DSS_DSN64) != 0;
    mp_opt->use_map  = (flags & MPTCP_DSS_HAS_MAP) != 0;
    mp_opt->ack64    = (flags & MPTCP_DSS_ACK64) != 0;
    mp_opt->use_ack  = (flags & MPTCP_DSS_HAS_ACK);

    if (mp_opt->use_ack) {
        mp_opt->data_ack = mp_opt->ack64 ?
            get_unaligned_be64(ptr) : get_unaligned_be32(ptr);
        ptr += mp_opt->ack64 ? 8 : 4;
    }
    if (mp_opt->use_map) {
        mp_opt->data_seq = mp_opt->dsn64 ?
            get_unaligned_be64(ptr) : get_unaligned_be32(ptr);
        ptr += mp_opt->dsn64 ? 8 : 4;
        mp_opt->subflow_seq = get_unaligned_be32(ptr); ptr += 4;
        mp_opt->data_len    = get_unaligned_be16(ptr); ptr += 2;
        if (opsize == expected_with_csum)
            mp_opt->csum = get_unaligned((__sum16 *)ptr);
    }
```

### 4.4 DSN 32/64 位扩展

MPTCP 通常在 DSS 中使用 32 位 DSN 以节省 TCP 选项空间，内核通过 `mptcp_expand_seq` 将其扩展为 64 位（`net/mptcp/protocol.h` 第 932 行）：

```c
// net/mptcp/protocol.h: 932
u64 __mptcp_expand_seq(u64 old_seq, u64 cur_seq);

static inline u64 mptcp_expand_seq(u64 old_seq, u64 cur_seq, bool use_64bit)
{
    if (use_64bit)
        return cur_seq;
    return __mptcp_expand_seq(old_seq, cur_seq);
}
```

`__mptcp_expand_seq` 通过与上一次已知 64 位序列号比较，推断高 32 位是否需要进位（处理绕回问题）。`msk->use_64bit_ack` 标志在收到 64 位 DATA_ACK 后置位，之后本端也会发送 64 位 DATA_ACK。

### 4.5 checksum 伪头部

当 DSS checksum 启用时（`csum_enabled = true`），每个 DSS mapping 都携带一个 16 位校验和，计算覆盖以下伪头部（`net/mptcp/protocol.h` 第 458 行）：

```c
// net/mptcp/protocol.h: 458
struct csum_pseudo_header {
    __be64 data_seq;      /* DSN */
    __be32 subflow_seq;   /* 起始 SSN */
    __be16 data_len;      /* 数据长度 */
    __sum16 csum;         /* 数据部分的校验和（互联网 checksum）*/
};
```

校验和的计算采用增量方式：`subflow->map_data_csum` 在每个 skb 到达时累积，最终在 mapping 结束时与伪头部合并校验。

### 4.6 DATA_ACK 处理

DATA_ACK 确认的是 MPTCP 连接级序列号，处理入口为 `__mptcp_data_acked`（`net/mptcp/protocol.h` 第 940 行），最终调用 `mptcp_clean_una` 清理 `rtx_queue` 中已确认的 `mptcp_data_frag`：

```
收到 DATA_ACK = 5000
    |
    v
msk->snd_una = max(msk->snd_una, 5000)
    |
    v
mptcp_clean_una():
    遍历 rtx_queue，释放 dfrag->data_seq + dfrag->data_len <= snd_una 的片段
    |
    v
更新 msk->bytes_acked
唤醒 sk->sk_write_space（通知应用层可以继续写入）
```

---

## 5. 调度器框架

### 5.1 调度器接口定义

调度器接口 `mptcp_sched_ops` 采用与 TCP 拥塞控制模块相似的插件化设计（`net/mptcp/sched.c`）：

```c
// net/mptcp/sched.c: 16
static DEFINE_SPINLOCK(mptcp_sched_list_lock);
static LIST_HEAD(mptcp_sched_list);
```

调度器操作集定义（`net/mptcp/protocol.h`）：

```c
struct mptcp_sched_ops {
    int (*get_send)(struct mptcp_sock *msk);
    int (*get_retrans)(struct mptcp_sock *msk);
    int (*init)(struct mptcp_sock *msk);     /* 可选：连接建立时初始化私有数据 */
    void (*release)(struct mptcp_sock *msk); /* 可选：连接关闭时释放私有数据 */
    char name[MPTCP_SCHED_NAME_MAX];         /* 最多 16 字节，通过 sysctl 设置 */
    struct module *owner;
    struct list_head list;
};
```

**约定（协议）：**
- `get_send` 必须实现，`get_retrans` 可选（未实现时退回到 `get_send`）
- `get_send` 通过调用 `mptcp_subflow_set_scheduled(subflow, true)` 标记选中的子流
- 每次调用只能标记一个子流（或不标记，表示当前无可用子流）
- 调用方（`__mptcp_push_pending`）在发送后会将 `scheduled` 清零

### 5.2 默认调度器实现

默认调度器 `mptcp_sched_default` 定义于 `net/mptcp/sched.c` 第 43 行：

```c
// net/mptcp/sched.c: 43
static struct mptcp_sched_ops mptcp_sched_default = {
    .get_send    = mptcp_sched_default_get_send,
    .get_retrans = mptcp_sched_default_get_retrans,
    .name        = "default",
    .owner       = THIS_MODULE,
};
```

实际子流选择逻辑在 `mptcp_subflow_get_send`（`net/mptcp/protocol.c` 第 1455 行），采用**最低预期发送延迟（Lowest Linger Time）**算法，这是 BLEST（BLocking ESTimation）算法的简化版本：

```c
// net/mptcp/protocol.c: 1455
struct sock *mptcp_subflow_get_send(struct mptcp_sock *msk)
{
    struct subflow_send_info send_info[SSK_MODE_MAX];  /* [0]=ACTIVE, [1]=BACKUP */
    struct mptcp_subflow_context *subflow;
    int i, nr_active = 0;
    u32 pace, burst, wmem;
    u64 linger_time;

    /* 初始化为"无穷大"linger_time */
    for (i = 0; i < SSK_MODE_MAX; ++i) {
        send_info[i].ssk = NULL;
        send_info[i].linger_time = -1;  /* u64 最大值 */
    }

    mptcp_for_each_subflow(msk, subflow) {
        bool backup = subflow->backup || subflow->request_bkup;

        ssk = mptcp_subflow_tcp_sock(subflow);
        if (!mptcp_subflow_active(subflow))  /* 跳过不可用子流 */
            continue;

        tout = max(tout, mptcp_timeout_from_subflow(subflow));
        nr_active += !backup;

        pace = subflow->avg_pacing_rate;
        if (unlikely(!pace)) {
            /* 首次使用子流：从 ssk 读取实时 pacing rate 初始化 */
            subflow->avg_pacing_rate = READ_ONCE(ssk->sk_pacing_rate);
            pace = subflow->avg_pacing_rate;
            if (!pace) continue;
        }

        /* linger_time = wmem / pace
         * 单位：wmem << 32 / pace（固定小数，避免浮点）
         * 物理含义：以当前 pacing rate 清空发送队列所需时间 */
        linger_time = div_u64((u64)READ_ONCE(ssk->sk_wmem_queued) << 32, pace);

        if (linger_time < send_info[backup].linger_time) {
            send_info[backup].ssk = ssk;
            send_info[backup].linger_time = linger_time;
        }
    }
    __mptcp_set_timeout(sk, tout);

    /* 无活跃子流时降级使用备用子流 */
    if (!nr_active)
        send_info[SSK_MODE_ACTIVE].ssk = send_info[SSK_MODE_BACKUP].ssk;

    ssk = send_info[SSK_MODE_ACTIVE].ssk;
    if (!ssk || !sk_stream_memory_free(ssk))
        return NULL;

    /* burst 受 MPTCP 窗口约束 */
    burst = min(MPTCP_SEND_BURST_SIZE, mptcp_wnd_end(msk) - msk->snd_nxt);
    wmem  = READ_ONCE(ssk->sk_wmem_queued);
    if (!burst)
        return ssk;

    /* 更新 avg_pacing_rate（指数移动平均 EMA）
     * 权重：wmem（旧值权重）vs burst（新样本权重）*/
    subflow = mptcp_subflow_ctx(ssk);
    subflow->avg_pacing_rate = div_u64(
        (u64)subflow->avg_pacing_rate * wmem +
        READ_ONCE(ssk->sk_pacing_rate) * burst,
        burst + wmem);
    msk->snd_burst = burst;
    return ssk;
}
```

**算法要点：**
1. 遍历所有子流，按 active/backup 分两组。
2. 选择各组中"预期发送队列清空时间最短"的子流（wmem/pace 最小）。
3. 更新选中子流的 `avg_pacing_rate`（EMA），避免 pacing rate 抖动引起的错误决策。
4. `burst` 大小受 `MPTCP_SEND_BURST_SIZE`（约 64KB）和 MPTCP 窗口双重限制。

### 5.3 调度器调用流程

```c
// net/mptcp/sched.c: 168
int mptcp_sched_get_send(struct mptcp_sock *msk)
{
    struct mptcp_subflow_context *subflow;

    msk_owned_by_me(msk);  /* 必须持有 msk 锁 */

    /* fallback 模式：直接使用唯一子流 */
    if (__mptcp_check_fallback(msk)) {
        if (msk->first &&
            __tcp_can_send(msk->first) &&
            sk_stream_memory_free(msk->first)) {
            mptcp_subflow_set_scheduled(mptcp_subflow_ctx(msk->first), true);
            return 0;
        }
        return -EINVAL;
    }

    /* 若已有 scheduled 子流则直接返回（避免重复调度）*/
    mptcp_for_each_subflow(msk, subflow) {
        if (READ_ONCE(subflow->scheduled))
            return 0;
    }

    /* 调用实际调度器 */
    if (msk->sched == &mptcp_sched_default || !msk->sched)
        return mptcp_sched_default_get_send(msk);
    return msk->sched->get_send(msk);
}
```

### 5.4 调度器注册/注销机制

```c
// net/mptcp/sched.c: 95
int mptcp_register_scheduler(struct mptcp_sched_ops *sched)
{
    int ret;

    ret = mptcp_validate_scheduler(sched);  /* 必须实现 get_send */
    if (ret) return ret;

    spin_lock(&mptcp_sched_list_lock);
    if (mptcp_sched_find(sched->name)) {    /* 检查重名 */
        spin_unlock(&mptcp_sched_list_lock);
        return -EEXIST;
    }
    list_add_tail_rcu(&sched->list, &mptcp_sched_list);
    spin_unlock(&mptcp_sched_list_lock);
    return 0;
}
```

### 5.5 BPF 调度器支持

`net/mptcp/sched.c` 第 136 行中 `mptcp_init_sched` 使用 `bpf_try_module_get`，允许通过 BPF 程序实现自定义调度器：

```c
// net/mptcp/sched.c: 130
int mptcp_init_sched(struct mptcp_sock *msk, struct mptcp_sched_ops *sched)
{
    if (!sched)
        sched = &mptcp_sched_default;

    if (!bpf_try_module_get(sched, sched->owner))
        return -EBUSY;

    msk->sched = sched;
    if (msk->sched->init)
        msk->sched->init(msk);
    return 0;
}
```

`bpf_try_module_get` 对 BPF struct_ops 程序和普通内核模块都能正确处理引用计数，使得 BPF 调度器与 C 调度器的接口完全统一。

### 5.6 重传调度

重传调度器 `get_retrans` 由 `mptcp_sched_get_retrans` 调用，选择用于重传的子流。默认实现使用 `mptcp_subflow_get_retrans`，与发送调度不同：优先选择**非 stale** 的备用子流，以避免在已知路径故障的子流上重传。

---

## 6. 路径管理器

### 6.1 路径管理器架构

路径管理器（Path Manager）负责管理 MPTCP 连接的地址通告（ADD_ADDR/RM_ADDR）和子流的创建/删除。Linux 内核实现了两种路径管理器：

| 类型 | `pm_type` 值 | 描述 |
|------|-------------|------|
| `kernel` | `MPTCP_PM_TYPE_KERNEL = 0` | 内核驱动，通过 `ip mptcp` 配置端点 |
| `userspace` | `MPTCP_PM_TYPE_USERSPACE = 1` | 用户空间通过 Netlink Genl 驱动 |

路径管理器的工作流程通过 `pm.status` 位图驱动，低于 `MPTCP_PM_ALREADY_ESTABLISHED` 的位需要 PM 工作队列处理（`MPTCP_PM_WORK_MASK`）：

```c
// net/mptcp/protocol.h: 185
enum mptcp_pm_status {
    MPTCP_PM_ADD_ADDR_RECEIVED,      /* 收到 ADD_ADDR，需要处理 */
    MPTCP_PM_ADD_ADDR_SEND_ACK,      /* 需要发送 ADD_ADDR echo */
    MPTCP_PM_RM_ADDR_RECEIVED,       /* 收到 RM_ADDR，需要处理 */
    MPTCP_PM_ESTABLISHED,            /* 连接已建立，PM 可以开始工作 */
    MPTCP_PM_SUBFLOW_ESTABLISHED,    /* 子流已建立，可以通告新地址 */
    MPTCP_PM_ALREADY_ESTABLISHED,   /* 持久状态：已处理 ESTABLISHED 事件 */
    MPTCP_PM_MPC_ENDPOINT_ACCOUNTED /* 持久状态：MPC 本地地址已计入配额 */
};
```

### 6.2 内核路径管理器（pm_kernel.c）

内核路径管理器维护一个全局的**端点列表**（`pm_nl_pernet.endp_list`）：

```c
// net/mptcp/pm_kernel.c: ~17
struct pm_nl_pernet {
    spinlock_t       lock;
    struct list_head endp_list;    /* struct mptcp_pm_addr_entry 链表 */
    u8  endpoints;
    u8  endp_signal_max;     /* 最多通告的信号地址数（sysctl）*/
    u8  endp_subflow_max;    /* 最多建立的子流数（sysctl）*/
    u8  next_id;             /* 下一个地址 ID 分配值 */
    DECLARE_BITMAP(id_bitmap, MPTCP_PM_MAX_ADDR_ID + 1);
};
```

`mptcp_pm_addr_entry` 是端点的核心数据结构：

```c
// net/mptcp/protocol.h: 253
struct mptcp_pm_addr_entry {
    struct list_head     list;
    struct mptcp_addr_info addr;  /* IP 地址、端口、地址族、ID */
    u32                  flags;   /* MPTCP_PM_ADDR_FLAG_* */
    int                  ifindex; /* 网卡 ifindex */
    struct socket        *lsk;    /* 端点监听 socket（pm_listener 使用）*/
};
```

端点标志位：

```c
/* include/uapi/linux/mptcp.h */
#define MPTCP_PM_ADDR_FLAG_SIGNAL    (1 << 0)  /* 通过 ADD_ADDR 通告给对端 */
#define MPTCP_PM_ADDR_FLAG_SUBFLOW   (1 << 1)  /* 用于主动发起新子流 */
#define MPTCP_PM_ADDR_FLAG_BACKUP    (1 << 2)  /* 标记为备用路径 */
#define MPTCP_PM_ADDR_FLAG_FULLMESH  (1 << 3)  /* 与所有对端地址建立子流 */
#define MPTCP_PM_ADDR_FLAG_IMPLICIT  (1 << 4)  /* 隐式地址（初始连接地址）*/
```

**地址选择逻辑**（简化）：

```c
// net/mptcp/pm_kernel.c: ~119
static bool select_local_address(const struct pm_nl_pernet *pernet,
                                 const struct mptcp_sock *msk,
                                 struct mptcp_pm_local *new_local)
{
    list_for_each_entry_rcu(entry, &pernet->endp_list, list) {
        if (!(entry->flags & MPTCP_PM_ADDR_FLAG_SUBFLOW))
            continue;
        if (!test_bit(entry->addr.id, msk->pm.id_avail_bitmap))
            continue;  /* 该地址已用过或被禁用 */
        /* 地址族匹配检查 */
        if (!mptcp_pm_addr_families_match(sk, &entry->addr, &msk->pm.remote))
            continue;
        *new_local = (struct mptcp_pm_local){entry->addr, entry->flags, entry->ifindex};
        found = true;
        break;  /* 选第一个满足条件的端点 */
    }
    return found;
}
```

### 6.3 ADD_ADDR 重传机制

ADD_ADDR 通告后，内核会等待对端发送 echo（回声），如果在超时（`add_addr_timeout`，默认 120 秒）内未收到 echo，则重传，最多重传 `ADD_ADDR_RETRANS_MAX = 3` 次：

```c
// net/mptcp/pm.c: 13
#define ADD_ADDR_RETRANS_MAX    3

struct mptcp_pm_add_entry {
    struct list_head    list;
    struct mptcp_addr_info addr;
    u8                  retrans_times;
    struct timer_list   add_timer;    /* ADD_ADDR 重传定时器 */
    struct mptcp_sock   *sock;
    struct rcu_head     rcu;
};
```

### 6.4 mptcp_pm_data —— 每连接路径管理状态

（已在 2.7 节详细描述）

### 6.5 ADD_ADDR 选项通告

ADD_ADDR 选项（子类型 `MPTCPOPT_ADD_ADDR = 3`）由路径管理器发起，通告本地的额外 IP 地址：

| 变体 | 长度 |
|------|------|
| IPv4 无端口，有 HMAC | 16B |
| IPv4 有端口，有 HMAC | 18B + 2B 对齐 = 20B |
| IPv6 无端口，有 HMAC | 28B |
| IPv6 有端口，有 HMAC | 30B + 2B 对齐 = 32B |
| Echo 模式（无 HMAC）| IPv4: 8B，IPv6: 20B |

ADD_ADDR 中 8 字节 HMAC 的计算：
`HMAC-SHA256(Key_S || Key_C, addr_id || addr || [port])` 的高 64 位，防止地址伪造攻击。

### 6.6 Netlink Genl 接口

路径管理器通过 Generic Netlink 与用户空间交互（`net/mptcp/pm_netlink.c`）：

```c
// net/mptcp/pm_netlink.c: ~15
static const struct genl_multicast_group mptcp_pm_mcgrps[] = {
    [MPTCP_PM_CMD_GRP_OFFSET] = { .name = MPTCP_PM_CMD_GRP_NAME, },
    [MPTCP_PM_EV_GRP_OFFSET]  = { .name = MPTCP_PM_EV_GRP_NAME,
                                   .flags = GENL_MCAST_CAP_NET_ADMIN, },
};
```

用户空间可以监听 `MPTCP_PM_EV_GRP_NAME` 多播组（通过 `ip mptcp monitor`）接收连接事件。

事件类型：
- `MPTCP_EVENT_CREATED`：MPTCP 连接创建
- `MPTCP_EVENT_ESTABLISHED`：连接建立完成
- `MPTCP_EVENT_CLOSED`：连接关闭
- `MPTCP_EVENT_ANNOUNCED`：收到 ADD_ADDR
- `MPTCP_EVENT_REMOVED`：收到 RM_ADDR
- `MPTCP_EVENT_SUB_ESTABLISHED`：子流建立
- `MPTCP_EVENT_SUB_CLOSED`：子流关闭
- `MPTCP_EVENT_SUB_PRIORITY`：子流优先级变化

---

## 7. 发送路径

### 7.1 整体发送路径

```
mptcp_sendmsg()                     [用户空间写数据，net/mptcp/protocol.c]
    |
    +-- 检查 notsent_lowat 限制
    +-- 分配/复用 page_frag
    +-- 创建/扩展 mptcp_data_frag
    +-- do_copy_data_nocache()       [用户数据 -> page，零拷贝路径]
    +-- 更新 msk->write_seq
    +-- 挂入 msk->rtx_queue
    |
    v
__mptcp_push_pending()              [触发实际发送]
    |
    +-- mptcp_sched_get_send()      [调度器选择子流]
    |       |
    |       +-- subflow->scheduled = true
    |
    +-- lock_sock(ssk)
    +-- __subflow_push_pending()    [针对选中子流发送]
    |       |
    |       +-- mptcp_sendmsg_frag() [dfrag -> 子流 sk_write_queue]
    |       |       |
    |       |       +-- tcp_write_queue_tail(ssk) 或 mptcp_alloc_tx_skb()
    |       |       +-- skb_ext_add(skb, SKB_EXT_MPTCP)
    |       |       +-- 填充 mptcp_ext（DSS mapping）
    |       |       +-- mptcp_update_data_checksum() (可选)
    |       |       +-- skb_add_data_nocache() 或 skb_copy_to_page_nocache()
    |       |
    |       +-- dfrag->already_sent += sent
    |       +-- msk->snd_burst -= sent
    |       +-- msk->snd_nxt 更新
    |
    +-- mptcp_push_release():
            tcp_push(ssk, ...)      [触发子流 TCP 层发送]
    |
    v
tcp_write_xmit() -> tcp_transmit_skb()
    |   在 TCP 选项回调中调用 mptcp_options_write()
    |   将 mptcp_ext 中的 DSS 信息编码为 TCP 选项
    v
ip_queue_xmit() -> 网卡驱动
```

### 7.2 mptcp_sendmsg 核心逻辑

```c
// net/mptcp/protocol.c: ~1862（简化）
static int mptcp_sendmsg(struct sock *sk, struct msghdr *msg, size_t len)
{
    lock_sock(sk);

    while (msg_data_left(msg)) {
        /* 检查 notsent_lowat 约束：未发送字节过多时等待 */
        if (!mptcp_stream_memory_free(sk, 0)) {
            /* 等待写空间 */
            if (sk_stream_wait_memory(sk, &timeo))
                goto out;
        }

        /* 尝试复用尾部 dfrag（追加写），减少内存分配 */
        dfrag = mptcp_pending_tail(sk);
        dfrag_collapsed = mptcp_frag_can_collapse_to(msk, pfrag, dfrag);
        if (!dfrag_collapsed) {
            if (!mptcp_page_frag_refill(sk, pfrag))
                goto wait_for_memory;
            dfrag = mptcp_carve_data_frag(msk, pfrag, pfrag->offset);
        }

        /* 复制用户数据到 page（零系统调用路径）*/
        ret = do_copy_data_nocache(sk, copy, &msg->msg_iter,
                                   page_address(dfrag->page) + offset);

        /* 原子更新序列号 */
        WRITE_ONCE(msk->write_seq, msk->write_seq + copy);
        dfrag->data_len += copy;

        if (!dfrag_collapsed) {
            list_add_tail(&dfrag->list, &msk->rtx_queue);
            msk->first_pending = dfrag;
        }
        copied += copy;
    }

    if (copied)
        __mptcp_push_pending(sk, msg->msg_flags);
out:
    release_sock(sk);
    return copied ?: ret;
}
```

### 7.3 mptcp_sendmsg_frag —— 将片段写入子流

`mptcp_sendmsg_frag` 是发送路径的核心函数，负责将 `mptcp_data_frag` 附加到子流的 TCP 发送队列，并填充 `mptcp_ext`（DSS 信息）。关键在于 skb 合并（coalesce）优化：

```
情况 A：可以合并（coalesce）
  子流尾部 skb 的 mptcp_ext.data_seq 连续且无 checksum 边界 -> 追加 frag

情况 B：无法合并
  分配新 skb + skb_ext（mptcp_ext），开始新 DSS mapping
```

`mptcp_ext` 通过 `skb_ext` 机制附加（`skb_ext_add(skb, SKB_EXT_MPTCP)`），在 TCP 发送时由 `mptcp_options_write` 读取并编码为 TCP 选项：

```c
/* mptcp_ext 定义（include/net/mptcp.h）*/
struct mptcp_ext {
    union {
        u64 data_ack;
        u32 data_ack32;
    };
    u64  data_seq;        /* DSS 起始 DSN */
    u32  subflow_seq;     /* DSS 起始 SSN */
    u16  data_len;        /* DSS 数据长度 */
    __sum16 csum;         /* DSS checksum */
    u8   use_map:1,       /* 携带 DSN-SSN mapping */
         dsn64:1,         /* 使用 64 位 DSN */
         data_fin:1,      /* 是 DATA_FIN */
         use_ack:1,       /* 携带 DATA_ACK */
         ack64:1,         /* 使用 64 位 ACK */
         mpc_map:1,       /* MPC 首包 mapping */
         frozen:1,        /* skb 正在处理中，禁止修改 */
         reset_transient:1;
    u8   reset_reason:4,
         csum_reqd:1,
         infinite_map:1;
};
```

### 7.4 发送 burst 控制与窗口管理

```c
// net/mptcp/protocol.c: 1518
burst = min(MPTCP_SEND_BURST_SIZE, mptcp_wnd_end(msk) - msk->snd_nxt);
```

`MPTCP_SEND_BURST_SIZE` 约为 64KB（减去 TCP/IP 头部开销）。

`wnd_end` 由接收端通告的 DATA_ACK + 接收窗口计算，子流的 TCP 窗口通过 `mptcp_win_from_space` 映射到连接级窗口。当连接级窗口为 0 时，MPTCP 会发送连接级零窗口探测（`MPTCP_MIB_WINPROBE`）。

---

## 8. 接收路径与数据重排序

### 8.1 接收路径总览

```
网卡中断 -> 软中断 -> IP 层 -> TCP 层
    |
    | TCP 选项解析: tcp_parse_options() -> mptcp_parse_option()
    |   解析出 DSS、ADD_ADDR、RM_ADDR、MP_PRIO 等
    v
tcp_rcv_established() / tcp_data_queue()
    |
    | skb 进入子流 sk_receive_queue
    v
subflow_data_ready(ssk)          [子流的 sk_data_ready 回调]
    |
    v
mptcp_data_ready(msk_sk, ssk)   [net/mptcp/protocol.c: ~882]
    |
    +-- mptcp_data_lock(msk_sk)  [获取 msk data_lock（spin_lock_bh）]
    |
    +-- 若 msk 未被用户持有：
    |       move_skbs_to_msk(msk, ssk)
    |           -> __mptcp_move_skbs_from_subflow()
    |               -> 从 ssk->sk_receive_queue 逐个取 skb
    |               -> mptcp_subflow_get_mapped_dsn()
    |               -> MPTCP_SKB_CB(skb)->map_seq = dsn
    |               -> __mptcp_move_skb() 入有序队列或 OFO 队列
    |       __mptcp_ofo_queue()  [将 OFO 中有序数据移入接收队列]
    |       若 mptcp_epollin_ready: sk->sk_data_ready(msk_sk)
    |
    +-- 若 msk 被用户持有（锁冲突）：
            加入 backlog_list，等待 release_sock 时处理
    |
    v
mptcp_recvmsg()                  [用户空间 read/recv]
    |
    +-- 从 sk_receive_queue 取 skb
    +-- 根据 MPTCP_SKB_CB(skb)->offset 确定读取起点
    +-- 向用户空间复制数据
    +-- 更新 msk->bytes_consumed
    +-- mptcp_data_acked() -> 更新 DATA_ACK
```

### 8.2 mptcp_data_ready 实现

```c
// net/mptcp/protocol.c: ~882
void mptcp_data_ready(struct sock *sk, struct sock *ssk)
{
    struct mptcp_subflow_context *subflow = mptcp_subflow_ctx(ssk);
    struct mptcp_sock *msk = mptcp_sk(sk);
    int sk_rbuf, ssk_rbuf;

    if (unlikely(subflow->closing))
        return;

    /* 接收缓冲区共享：若 msk 缓冲区更大，覆写子流缓冲区 */
    ssk_rbuf = READ_ONCE(ssk->sk_rcvbuf);
    sk_rbuf  = READ_ONCE(sk->sk_rcvbuf);
    if (unlikely(ssk_rbuf != sk_rbuf)) {
        WRITE_ONCE(ssk->sk_rcvbuf, sk_rbuf);
        MPTCP_INC_STATS(sock_net(sk), MPTCP_MIB_RCVWNDSHARED);
    }

    mptcp_data_lock(sk);
    if (!sock_owned_by_user(sk)) {
        if (move_skbs_to_msk(msk, ssk) && mptcp_epollin_ready(sk))
            sk->sk_data_ready(sk);
    } else {
        set_bit(MPTCP_DATA_READY, &msk->flags);
        /* 仅移动 skb，避免死锁；release_sock 时再处理 */
    }
    mptcp_data_unlock(sk);
}
```

### 8.3 skb 移动与 DSN 顺序处理

`__mptcp_move_skb`（简化逻辑）：

```c
// net/mptcp/protocol.c: ~376
static bool __mptcp_move_skb(struct sock *sk, struct sk_buff *skb)
{
    struct mptcp_sock *msk = mptcp_sk(sk);
    u64 map_seq = MPTCP_SKB_CB(skb)->map_seq;

    if (map_seq == msk->ack_seq) {
        /* 按序到达：直接进入接收队列 */
        msk->bytes_received += copy_len;
        WRITE_ONCE(msk->ack_seq, msk->ack_seq + copy_len);

        /* 尝试与队尾 skb 合并（减少内存碎片）*/
        if (skb_queue_len(&sk->sk_receive_queue) > 0) {
            last = skb_peek_tail(&sk->sk_receive_queue);
            if (__mptcp_try_coalesce(sk, last, skb, ...))
                return true;
        }
        __skb_queue_tail(&sk->sk_receive_queue, skb);
        return true;

    } else if (after64(map_seq, msk->ack_seq)) {
        /* 乱序到达：插入 OFO 红黑树 */
        mptcp_data_queue_ofo(msk, skb);
        return false;
    }

    /* 重复数据（map_seq < ack_seq）：直接丢弃 */
    MPTCP_INC_STATS(sock_net(sk), MPTCP_MIB_DUPDATA);
    mptcp_drop(sk, skb);
    return false;
}
```

### 8.4 乱序队列（OFO Queue）

MPTCP 使用**红黑树**（`msk->out_of_order_queue`）存储乱序数据，键为 DSN：

```c
// net/mptcp/protocol.c: ~243
static void mptcp_data_queue_ofo(struct mptcp_sock *msk, struct sk_buff *skb)
{
    u64 seq     = MPTCP_SKB_CB(skb)->map_seq;
    u64 end_seq = MPTCP_SKB_CB(skb)->end_seq;
    u64 max_seq = atomic64_read(&msk->rcv_wnd_sent);

    /* 窗口检查：超出接收窗口的数据丢弃 */
    if (after64(end_seq, max_seq)) {
        mptcp_drop(sk, skb);
        MPTCP_INC_STATS(sock_net(sk), MPTCP_MIB_NODSSWINDOW);
        return;
    }

    /* 快速路径：新数据紧接在 ooo_last_skb 之后（双子流最常见场景）*/
    if (msk->ooo_last_skb) {
        u64 last_end = MPTCP_SKB_CB(msk->ooo_last_skb)->end_seq;
        if (seq == last_end &&
            mptcp_ooo_try_coalesce(msk, msk->ooo_last_skb, skb)) {
            MPTCP_INC_STATS(sock_net(sk), MPTCP_MIB_OFOMERGE);
            return;
        }
    }

    /* 红黑树插入（O(log N) 路径）*/
    p = &msk->out_of_order_queue.rb_node;
    parent = NULL;
    while (*p) {
        parent = *p;
        skb1 = rb_to_skb(parent);
        if (before64(seq, MPTCP_SKB_CB(skb1)->map_seq))
            p = &parent->rb_left;
        else
            p = &parent->rb_right;
    }
    rb_link_node(&skb->rbnode, parent, p);
    rb_insert_color(&skb->rbnode, &msk->out_of_order_queue);
    msk->ooo_last_skb = skb;
    MPTCP_INC_STATS(sock_net(sk), MPTCP_MIB_OFOQUEUE);
}
```

`ooo_last_skb` 是一个 O(1) 快速路径优化：在双子流场景中，两条子流的数据通常交替到达，新数据正好追加在 OFO 队列尾部，无需红黑树查找。

### 8.5 __mptcp_ofo_queue —— OFO 转有序队列

```c
// net/mptcp/protocol.c: ~210（简化）
static bool __mptcp_ofo_queue(struct mptcp_sock *msk)
{
    struct sock *sk = (struct sock *)msk;
    bool moved = false;

    while (!RB_EMPTY_ROOT(&msk->out_of_order_queue)) {
        skb = skb_rb_first(&msk->out_of_order_queue);
        seq = MPTCP_SKB_CB(skb)->map_seq;

        if (before64(msk->ack_seq, seq))
            break;  /* OFO 队头还不是下一个期望的序列号 */

        rb_erase(&skb->rbnode, &msk->out_of_order_queue);
        /* 处理部分覆盖（edge case）*/
        if (MPTCP_SKB_CB(skb)->end_seq <= msk->ack_seq) {
            mptcp_drop(sk, skb);  /* 完全重复 */
            continue;
        }
        /* 移入有序队列，更新 ack_seq */
        WRITE_ONCE(msk->ack_seq, MPTCP_SKB_CB(skb)->end_seq);
        msk->bytes_received += MPTCP_SKB_CB(skb)->end_seq - seq;
        __skb_queue_tail(&sk->sk_receive_queue, skb);
        moved = true;
    }
    return moved;
}
```

### 8.6 接收窗口管理

MPTCP 接收窗口由连接级 `rcv_wnd_sent`（`atomic64_t`）管理，通过 `mptcp_rcv_space_adjust` 动态调整：

```
rcv_wnd_sent = ack_seq + sk_rcvbuf / 2
```

各子流的接收窗口由 TCP 层独立管理，但会被 MPTCP 层覆写以保持一致性（`MPTCP_MIB_RCVWNDSHARED` 统计此事件）。

---

## 9. sock_ops 层：socket 拦截机制

### 9.1 ULP（Upper Layer Protocol）拦截

MPTCP 通过 TCP 的 ULP 机制（`icsk_ulp_ops`）将子流 `tcp_sock` 的若干回调替换为 MPTCP 实现，实现对传输层的"透明"接管。

当子流创建时（`net/mptcp/subflow.c`），替换以下回调：

```
ssk->sk_data_ready    --> subflow_data_ready
                           (检查 DSS mapping 有效性，调用 mptcp_data_ready)
ssk->sk_state_change  --> subflow_state_change
                           (TCP 状态变更时同步 MPTCP 状态，触发路径管理器)
ssk->sk_error_report  --> subflow_error_report
                           (向 msk 传递错误，关闭子流)
ssk->sk_write_space   --> subflow_write_space
                           (通知 msk 子流可以继续发送)
icsk->icsk_af_ops     --> subflow_{v4,v6}_specific
                           (覆盖 SYN 发送、路由查询、SYN-ACK 生成等)
```

ULP 操作集注册：

```c
// net/mptcp/subflow.c: ~后半段
static const struct tcp_ulp_ops subflow_ulp_ops = {
    .name           = "mptcp",
    .owner          = THIS_MODULE,
    .init           = subflow_ulp_init,
    .release        = subflow_ulp_release,
    .clone          = subflow_ulp_clone,
    .get_info       = subflow_get_info,
    .get_info_size  = subflow_get_info_size,
};
```

### 9.2 AF_INET/AF_INET6 协议注册

MPTCP socket 对用户空间注册为 `IPPROTO_MPTCP` 协议（值为 262），在 `net/mptcp/protocol.c` 末尾通过 `proto_register` 和 `inet_register_protosw` 注册：

```c
// net/mptcp/protocol.c: ~4530（简化）
static struct proto mptcp_prot = {
    .name           = "MPTCP",
    .owner          = THIS_MODULE,
    .init           = mptcp_init_sock,
    .disconnect     = mptcp_disconnect,
    .close          = mptcp_close,
    .sendmsg        = mptcp_sendmsg,
    .recvmsg        = mptcp_recvmsg,
    .bind           = mptcp_bind,
    .accept         = mptcp_stream_accept,
    .listen         = mptcp_listen,
    .setsockopt     = mptcp_setsockopt,
    .getsockopt     = mptcp_getsockopt,
    .shutdown       = mptcp_shutdown,
    .destroy        = mptcp_destroy,
    .obj_size       = sizeof(struct mptcp_sock),
    .h.hashinfo     = &tcp_hashinfo,  /* 共用 TCP hash 表 */
    ...
};
```

IPv6 通过 `mptcp_proto_v6_init` 注册，`mptcp6_sock` 在 `mptcp_sock` 后追加 `ipv6_pinfo`：

```c
// net/mptcp/protocol.c: 37
#if IS_ENABLED(CONFIG_MPTCP_IPV6)
struct mptcp6_sock {
    struct mptcp_sock msk;
    struct ipv6_pinfo np;
};
#endif
```

### 9.3 子流如何被 MPTCP 拦截

```
客户端 connect():
    mptcp_connect()
        __mptcp_socket_create()
            mptcp_subflow_create_socket()   [创建 TCP socket]
            subflow_ulp_init()              [安装 ULP]
                icsk->icsk_ulp_ops = &subflow_ulp_ops
                icsk->icsk_ulp_data = subflow_ctx
            subflow_req->request_mptcp = 1

服务端 SYN 处理:
    subflow_v4_route_req()
        tcp_rsk(req)->is_mptcp = 1
        subflow_check_req()
            解析 MP_CAPABLE/MP_JOIN
            mptcp_token_new_request()

服务端 accept() (三次握手完成后):
    tcp_v4_syn_recv_sock()
        -> mptcp_sk_clone_init()            [创建 mptcp_sock]
             分配 mptcp_sock
             克隆监听 socket 的属性
             初始化 subflow_ctx
             安装 ULP
```

`tcp_rsk(req)->is_mptcp = 1` 标记确保在 `tcp_check_req`/`tcp_v4_syn_recv_sock` 中走 MPTCP 的 socket 克隆路径。

### 9.4 fallback 时的回调恢复

当连接退化为普通 TCP 时（`net/mptcp/protocol.h` 第 864 行）：

```c
// net/mptcp/protocol.h: 864
static inline void mptcp_subflow_tcp_fallback(struct sock *sk,
                                               struct mptcp_subflow_context *ctx)
{
    sk->sk_data_ready    = sock_def_readable;     /* 恢复 TCP 原始实现 */
    sk->sk_state_change  = ctx->tcp_state_change; /* 恢复保存的 TCP 回调 */
    sk->sk_write_space   = sk_stream_write_space;
    sk->sk_error_report  = ctx->tcp_error_report;
    inet_csk(sk)->icsk_af_ops = ctx->icsk_af_ops; /* 恢复原始 AF ops */
}
```

### 9.5 delegated actions（跨 CPU 子流操作）

当 ACK 触发数据推送时，持有子流锁的 BH 上下文可能需要向另一个子流发送数据。MPTCP 通过 `mptcp_subflow_delegate` 将该动作"委托"给 NAPI 轮询（`net/mptcp/protocol.h` 第 500 行 / `net/mptcp/protocol.c` 第 53 行）：

```c
// net/mptcp/protocol.c: 53
DEFINE_PER_CPU(struct mptcp_delegated_action, mptcp_delegated_actions) = {
    .bh_lock = INIT_LOCAL_LOCK(bh_lock),
};

// net/mptcp/protocol.h: 500
#define MPTCP_DELEGATE_SCHEDULED  0
#define MPTCP_DELEGATE_SEND       1
#define MPTCP_DELEGATE_ACK        2
#define MPTCP_DELEGATE_SNDBUF     3
```

委托机制的工作原理：

```
BH 上下文（处理子流 ssk1 的 ACK）
    |
    | 发现需要向 ssk2 发送数据
    | 不能直接 lock_sock(ssk2)（锁序问题）
    v
mptcp_subflow_delegate(subflow, MPTCP_DELEGATE_SEND)
    |
    +-- set_mask_bits(&subflow->delegated_status, 0, BIT(MPTCP_DELEGATE_SEND))
    +-- 将 subflow 加入 per_cpu mptcp_delegated_actions.head
    +-- napi_schedule(&delegated->napi)   [触发 NAPI 轮询]
    |
    v
mptcp_napi_poll()（在 NAPI 软中断中执行）
    |
    +-- 遍历 delegated_actions.head
    +-- 对每个 delegated subflow 执行 mptcp_subflow_delegated_work()
    +-- 处理 SEND/ACK/SNDBUF 等动作
```

每个 CPU 都有独立的 `mptcp_delegated_actions` 实例（per-cpu），用一个虚拟 netdev（`mptcp_napi_dev`）驱动 NAPI，避免跨 CPU 的锁嵌套死锁。

---

## 10. sysctl 接口与 ip mptcp 命令

### 10.1 sysctl 参数

MPTCP 的 sysctl 参数定义于 `net/mptcp/ctrl.c`，路径为 `/proc/sys/net/mptcp/`：

```c
// net/mptcp/ctrl.c: 274
static struct ctl_table mptcp_sysctl_table[] = {
    { .procname = "enabled",                   /* 0/1，启用/禁用 MPTCP */
      .proc_handler = proc_dou8vec_minmax, },
    { .procname = "add_addr_timeout",          /* ADD_ADDR 重试超时（jiffies）*/
      .proc_handler = proc_dointvec_jiffies, },
    { .procname = "checksum_enabled",          /* 是否要求 DSS checksum */
      .proc_handler = proc_dou8vec_minmax, },
    { .procname = "allow_join_initial_addr_port", /* 允许 JOIN id=0（使用初始连接端口）*/
      .proc_handler = proc_dou8vec_minmax, },
    { .procname = "stale_loss_cnt",            /* 触发子流 stale 判定的丢包阈值 */
      .proc_handler = proc_douintvec_minmax, },
    { .procname = "pm_type",                   /* 路径管理器类型：0=kernel, 1=userspace */
      .proc_handler = proc_pm_type, },
    { .procname = "scheduler",                 /* 调度器名称（如 "default"）*/
      .proc_handler = proc_scheduler, },
    { .procname = "available_schedulers",      /* 只读，列出可用调度器 */
      .mode = 0444, },
    { .procname = "close_timeout",             /* 连接关闭超时 */
      .proc_handler = proc_dointvec_jiffies, },
    { .procname = "blackhole_timeout",         /* 黑洞检测超时（秒）*/
      .proc_handler = proc_blackhole_detect_timeout, },
    { .procname = "syn_retrans_before_tcp_fallback", /* SYN 重传多少次后退化 TCP */
      .proc_handler = proc_dou8vec_minmax, },
    { .procname = "path_manager",              /* 路径管理器名称（"kernel"/"userspace"）*/
      .proc_handler = proc_path_manager, },
    { .procname = "available_path_managers",   /* 只读，列出可用路径管理器 */
      .mode = 0444, },
};
```

**默认值：**

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `mptcp_enabled` | 1（启用）| 全局 MPTCP 开关 |
| `add_addr_timeout` | `TCP_RTO_MAX`（120秒）| ADD_ADDR 重传等待时间 |
| `checksum_enabled` | 0（禁用）| DSS checksum 增加约 2B 选项空间占用 |
| `stale_loss_cnt` | 4 | 连续 4 次丢包后子流标记为 stale |
| `pm_type` | 0（kernel）| 内核路径管理器 |
| `scheduler` | "default" | 最低延迟调度器 |
| `path_manager` | "kernel" | 内核路径管理器 |
| `close_timeout` | `TCP_TIMEWAIT_LEN`（60秒）| 最后一个子流关闭后的等待时间 |
| `blackhole_timeout` | 3600 秒 | 黑洞检测重置间隔 |
| `syn_retrans_before_tcp_fallback` | 2 | SYN 重传 2 次未收到 MP_CAPABLE 响应后退化 |

### 10.2 ip mptcp 命令（iproute2）

`ip mptcp` 命令通过 Generic Netlink 与内核 `mptcp_genl_family` 交互：

```bash
# 添加本地端点（用于通告或新建子流）
ip mptcp endpoint add 192.168.2.1 dev eth1 subflow signal

# 删除端点
ip mptcp endpoint delete id 1

# 列出端点
ip mptcp endpoint show

# 设置连接限制
ip mptcp limits set subflows 2 add_addr_accepted 2

# 查看连接限制
ip mptcp limits show

# 监控事件（子流建立/关闭、地址通告等）
ip mptcp monitor

# 列出当前 MPTCP 连接（需 ss 工具）
ss -M

# 查看详细 MPTCP 信息
ss -Mi

# 查看 MPTCP MIB 统计
nstat -as | grep -i mptcp

# 通过 /proc/net/netstat 查看
cat /proc/net/netstat | tr ' ' '\n' | grep -i mptcp
```

---

## 11. fallback 机制

### 11.1 fallback 触发条件

当 MPTCP 协商失败或中间设备干扰时，连接会"退化"为普通 TCP，由 `__mptcp_try_fallback` 处理（`net/mptcp/protocol.c` 第 76 行）：

```c
// net/mptcp/protocol.c: 76
bool __mptcp_try_fallback(struct mptcp_sock *msk, int fb_mib)
{
    struct net *net = sock_net((struct sock *)msk);

    if (__mptcp_check_fallback(msk))
        return true;  /* 已经是 fallback 状态 */

    /* 有乱序队列数据时不能退化（已有多路径数据混合）*/
    if (!RB_EMPTY_ROOT(&msk->out_of_order_queue))
        return false;

    spin_lock_bh(&msk->fallback_lock);
    if (!msk->allow_infinite_fallback) {
        /* 已有多条子流，无法退化 */
        spin_unlock_bh(&msk->fallback_lock);
        return false;
    }

    msk->allow_subflows = false;
    set_bit(MPTCP_FALLBACK_DONE, &msk->flags);
    __MPTCP_INC_STATS(net, fb_mib);
    spin_unlock_bh(&msk->fallback_lock);
    return true;
}
```

退化条件（同时满足）：
- `allow_infinite_fallback = true`（连接仍处于单子流阶段）
- OFO 队列为空（无乱序的多路径数据）
- 尚未成功建立多子流连接

触发 fallback 的场景：

| 触发点 | MIB 计数器 | 原因 |
|--------|-----------|------|
| 服务端不支持 MPTCP | `MPCAPABLEPASSIVEFALLBACK` | SYN-ACK 无 MP_CAPABLE |
| 中间设备剥离选项 | `MPCAPABLEACTIVEDROP` | ACK 中 MPC 选项丢失 |
| token 冲突 | `TOKENFALLBACKINIT` | token 生成失败 |
| DSS 损坏 | `DSSCORRUPTIONFALLBACK` | 中间设备修改了 DSS |
| MD5SIG 冲突 | `MD5SIGFALLBACK` | TCP MD5 签名不兼容 |
| 首包缺失 DSS | `MPCAPABLEDATAFALLBACK` | 首包数据无 MPC+data |

### 11.2 Infinite Mapping

退化场景中可能发送 "Infinite Mapping" DSS（`mpext->infinite_map = 1, data_len = 0`），告知对端该子流将用原始 TCP 语义接管整个连接，所有后续数据不再携带 DSS 选项：

```c
// net/mptcp/subflow_context 中:
send_infinite_map:1,  /* 需要发送 Infinite Map */
```

接收 Infinite Mapping 时（`MPTCP_MIB_INFINITEMAPRX`），msk 立即切换到 fallback 模式：所有后续接收的 TCP 数据直接从子流通过而不经过 DSN 映射。

---

## 12. 连接关闭流程

### 12.1 DATA_FIN 发送

MPTCP 使用独立的 DATA_FIN 语义关闭连接级数据流，体现在 DSS 选项的 `MPTCP_DSS_DATA_FIN` 标志位。

```c
// net/mptcp/protocol.c: 3194
static void __mptcp_wr_shutdown(struct sock *sk)
{
    struct mptcp_sock *msk = mptcp_sk(sk);

    /* 将 DATA_FIN 编码为 write_seq + 1（占 1 字节序列号空间）*/
    WRITE_ONCE(msk->write_seq, msk->write_seq + 1);
    WRITE_ONCE(msk->snd_data_fin_enable, 1);

    mptcp_check_send_data_fin(sk);
}
```

DATA_FIN 发送条件：

```c
// net/mptcp/protocol.c: 3169
static void mptcp_check_send_data_fin(struct sock *sk)
{
    struct mptcp_sock *msk = mptcp_sk(sk);

    /* snd_data_fin_enable 必须置位，且无待发数据 */
    if (!msk->snd_data_fin_enable || msk->snd_nxt + 1 != msk->write_seq ||
        mptcp_send_head(sk))
        return;

    /* 通知所有子流发送 FIN */
    WRITE_ONCE(msk->snd_nxt, msk->write_seq);
    mptcp_for_each_subflow(msk, subflow) {
        struct sock *tcp_sk = mptcp_subflow_tcp_sock(subflow);
        mptcp_subflow_shutdown(sk, tcp_sk, SEND_SHUTDOWN);
    }
}
```

### 12.2 状态机

MPTCP 连接的状态转换表（`net/mptcp/protocol.c` 第 3141 行）：

```c
// net/mptcp/protocol.c: 3141
static const unsigned char new_state[16] = {
    [TCP_ESTABLISHED]   = TCP_FIN_WAIT1 | TCP_ACTION_FIN,
    [TCP_SYN_SENT]      = TCP_CLOSE,
    [TCP_SYN_RECV]      = TCP_FIN_WAIT1 | TCP_ACTION_FIN,
    [TCP_FIN_WAIT1]     = TCP_FIN_WAIT1,
    [TCP_FIN_WAIT2]     = TCP_FIN_WAIT2,
    [TCP_TIME_WAIT]     = TCP_CLOSE,
    [TCP_CLOSE]         = TCP_CLOSE,
    [TCP_CLOSE_WAIT]    = TCP_LAST_ACK | TCP_ACTION_FIN,
    [TCP_LAST_ACK]      = TCP_LAST_ACK,
    [TCP_LISTEN]        = TCP_CLOSE,
    [TCP_CLOSING]       = TCP_CLOSING,
    [TCP_NEW_SYN_RECV]  = TCP_CLOSE,
};
```

关闭状态机（简化）：

```
ESTABLISHED
    |
    | close() / shutdown(WR)
    v
__mptcp_wr_shutdown()
    write_seq += 1
    snd_data_fin_enable = 1
    |
    v
FIN_WAIT1 [在所有子流上发送 FIN + DATA_FIN]
    |
    | 收到对端 DATA_FIN
    v
FIN_WAIT2 -> CLOSE_WAIT（对端先关）
    |
    | 收到所有子流的 FIN ACK
    v
TIME_WAIT / CLOSE（由超时计时器控制）
```

### 12.3 子流关闭

`mptcp_close_ssk`（`net/mptcp/protocol.c` 第 2614 行）负责关闭单个子流：

```c
// net/mptcp/protocol.c: 2614
void mptcp_close_ssk(struct sock *sk, struct sock *ssk,
                     struct mptcp_subflow_context *subflow)
{
    struct mptcp_sock *msk = mptcp_sk(sk);

    /* 防止重复关闭 */
    if (subflow->close_event_done || READ_ONCE(subflow->local_id) < 0)
        return;
    subflow->close_event_done = true;

    /* 通知路径管理器（产生 MPTCP_EVENT_SUB_CLOSED 事件）*/
    if (sk->sk_state == TCP_ESTABLISHED)
        mptcp_event(MPTCP_EVENT_SUB_CLOSED, mptcp_sk(sk), ssk, GFP_KERNEL);

    /* 清理 backlog 中引用此 ssk 的 skb */
    list_for_each_entry(skb, &msk->backlog_list, list) {
        if (skb->sk != ssk) continue;
        atomic_sub(skb->truesize, &skb->sk->sk_rmem_alloc);
        skb->sk = NULL;
    }

    /* 尝试创建下一个子流（路径管理器决策）*/
    mptcp_pm_subflow_check_next(mptcp_sk(sk), subflow);

    __mptcp_close_ssk(sk, ssk, subflow, MPTCP_CF_PUSH);
}
```

当最后一个子流关闭时，如果 msk 仍处于 ESTABLISHED 状态，会启动 `close_timeout` 超时计时器（`mptcp_start_tout_timer`），等待一段时间后才关闭 msk。

---

## 13. 整体架构图

### 13.1 水平层次架构

```
+------------------------------------------------------------------+
|                      应用层 (用户空间)                            |
|       socket(AF_INET, SOCK_STREAM, IPPROTO_MPTCP)               |
|       read/write/send/recv -> 系统调用                           |
+------------------------------------------------------------------+
                             |
+------------------------------------------------------------------+
|                    MPTCP 协议层 (net/mptcp/)                     |
|                                                                  |
|  +------------------+  +---------------+  +------------------+  |
|  |  mptcp_sendmsg   |  | mptcp_recvmsg |  |  mptcp_close     |  |
|  |  mptcp_setsockopt|  | mptcp_poll    |  |  mptcp_shutdown  |  |
|  +--------+---------+  +-------+-------+  +-------+----------+  |
|           |                    |                  |              |
|  +--------v------------------------------------------v--------+ |
|  |                    mptcp_sock (msk)                         | |
|  |  write_seq / snd_nxt / ack_seq / snd_una / wnd_end         | |
|  |  local_key / remote_key / token                            | |
|  |  rtx_queue (mptcp_data_frag 双向链表)                       | |
|  |  out_of_order_queue (DSN 红黑树)                           | |
|  |  conn_list --> [ctx1] <-> [ctx2] <-> ...                   | |
|  |  pm (mptcp_pm_data)    sched (mptcp_sched_ops *)           | |
|  +------------------------------------------------------------+ |
|           |                    |                                 |
|  +--------v---------+ +--------v--------+                        |
|  |   调度器框架       | |  路径管理器      |                        |
|  | mptcp_sched_ops   | | kernel/userspace |                        |
|  | default / BPF     | | ADD_ADDR/RM_ADDR |                        |
|  | linger_time 算法   | | pm_netlink Genl  |                        |
|  +-------------------+ +-----------------+                        |
+------------------------------------------------------------------+
           |                    |
+----------v--------------------v-----------------------------+
|                    子流管理层 (ULP)                          |
|                                                              |
|  子流 1 (主子流)            子流 2 (JOIN 子流)               |
|  +------------------+      +------------------+             |
|  | tcp_sock (ssk1)  |      | tcp_sock (ssk2)  |             |
|  | icsk_ulp_data--->|ctx1  | icsk_ulp_data--->|ctx2         |
|  | sk_data_ready    |      | sk_data_ready    |             |
|  |  =subflow_data_  |      |  =subflow_data_  |             |
|  |   ready()        |      |   ready()        |             |
|  | sk_receive_queue |      | sk_receive_queue |             |
|  | sk_write_queue   |      | sk_write_queue   |             |
|  | TCP CC (cubic)   |      | TCP CC (cubic)   |             |
|  +--------+---------+      +--------+---------+             |
+-----------|------------------------|-----------------------+
            |                        |
+-----------v------------------------v---------------------+
|       IP/网络层 + 物理网卡                               |
|                                                          |
|   接口1: eth0 (192.168.1.1)   接口2: wlan0 (10.0.0.1)   |
|   目标: 192.168.1.2:443       目标: 10.0.0.2:443        |
|   Wi-Fi/有线                  LTE/移动网络              |
+---------------------------------------------------------+
```

### 13.2 发送路径数据流

```
mptcp_sendmsg()
    |
    | 写入 page_frag（零拷贝）
    v
mptcp_data_frag (DSN: 1000-2000)
    |
    | list_add_tail(&dfrag->list, &msk->rtx_queue)
    v
__mptcp_push_pending()
    |
    | 调用调度器
    v
mptcp_sched_get_send()
    |   -> mptcp_subflow_get_send()
    |   -> 选择 ssk1 (linger_time = wmem/pace 最小)
    |   -> subflow->scheduled = true
    v
__subflow_push_pending(sk, ssk1)
    |
    | mptcp_sendmsg_frag()
    v
skb in ssk1->sk_write_queue
    |   skb_ext: mptcp_ext {
    |       data_seq = 1000,
    |       subflow_seq = subflow->rel_write_seq,
    |       data_len = 1000,
    |       use_map = 1
    |   }
    v
tcp_push(ssk1) -> tcp_write_xmit()
    |
    | TCP 选项写入（mptcp_options_write 被调用）：
    |   Kind=30 (MPTCP), SubType=DSS (2)
    |   DATA_ACK=X, DATA_SEQ=1000, SF_SEQ=500, DATA_LEN=1000
    v
ip_queue_xmit() -> 网卡发送
```

### 13.3 接收路径数据流

```
网卡中断 -> IP 层 -> TCP 层
    |
    | tcp_parse_options() -> mptcp_parse_option()
    |   mp_opt.data_seq = 1000, subflow_seq = 500, data_len = 1000
    v
subflow_data_ready(ssk)
    |
    | 检查 DSS mapping 有效性（map_valid）
    | 验证 checksum（若 csum_enabled）
    v
mptcp_data_ready(msk_sk, ssk)
    |
    | __mptcp_move_skbs_from_subflow():
    |   MPTCP_SKB_CB(skb)->map_seq
    |     = map_seq + (copied_seq - ssn_offset - map_subflow_seq)
    |     = 1000 + (2500 - 1000 - 500) = 2000 <- 示例
    v
__mptcp_move_skb():
    |
    +-- map_seq == msk->ack_seq? YES
    |       sk_receive_queue (有序入队)
    |       ack_seq += data_len
    |       bytes_received += data_len
    |
    +-- map_seq > msk->ack_seq? YES
            out_of_order_queue (红黑树插入)
    |
    | __mptcp_ofo_queue(): 检查 OFO 是否可移入有序队列
    v
mptcp_recvmsg() -> 返回数据给用户空间
    | 更新 bytes_consumed
    | 触发 DATA_ACK 发送
```

---

## 14. token 管理机制深度分析

### 14.1 token 的作用

MPTCP token 是一个 32 位的连接标识符，在 MP_JOIN SYN 中携带，服务端通过它找到对应的 `mptcp_sock`，从而将新的子流关联到正确的逻辑连接上。

token 的重要性质：
- **全局唯一性**：在整个内核网络命名空间内唯一
- **不可预测性**：通过密钥的 SHA256 哈希派生，无法从外部猜测
- **临时性**：连接关闭后 token 立即从哈希表移除

### 14.2 token 派生算法

```c
// net/mptcp/crypto.c: 30
void mptcp_crypto_key_sha(u64 key, u32 *token, u64 *idsn)
{
    __be32 mptcp_hashed_key[SHA256_DIGEST_WORDS]; /* 256位 = 8个 u32 */
    __be64 input = cpu_to_be64(key);

    sha256((__force u8 *)&input, sizeof(input), (u8 *)mptcp_hashed_key);

    if (token)
        *token = be32_to_cpu(mptcp_hashed_key[0]);  /* 高 32 位 */
    if (idsn)
        *idsn = be64_to_cpu(*((__be64 *)&mptcp_hashed_key[6])); /* 低 64 位 */
}
```

**SHA256(key) 的使用方式：**

```
SHA256(Key_A) = [  W0  ][  W1  ][  W2  ][  W3  ][  W4  ][  W5  ][  W6,W7 ]
                   ^                                               ^
                 token = W0[31:0]                    IDSN = W6||W7 (64位)
```

- **Token**：SHA256 输出的高 32 位（大端序）
- **IDSN**（Initial Data Sequence Number）：SHA256 输出的低 64 位（大端序）
- 每端各有独立的 key，派生各自的 token 和 IDSN

### 14.3 token 哈希表实现

```c
// net/mptcp/token.c: 38
#define TOKEN_MAX_CHAIN_LEN  4  /* 每个桶最多 4 个连接，超出则 token 冲突 */

struct token_bucket {
    spinlock_t           lock;
    int                  chain_len;       /* 当前桶内连接数 */
    struct hlist_nulls_head req_chain;    /* 处于 SYN_RECV 状态的请求 socket */
    struct hlist_nulls_head msk_chain;    /* 已建立的 mptcp_sock */
};

static struct token_bucket *token_hash __read_mostly;
static unsigned int token_mask __read_mostly; /* 哈希表大小 - 1 */
```

哈希表大小由 `alloc_large_system_hash` 根据内存大小自动计算（20 位，约 1MB 内存对应一个槽位），最大 64K 个桶：

```c
// net/mptcp/token.c: 402
token_hash = alloc_large_system_hash("MPTCP token",
                                     sizeof(struct token_bucket),
                                     0,
                                     20,     /* 每 1MB 内存一个槽位 */
                                     HASH_ZERO,
                                     NULL,
                                     &token_mask,
                                     0,
                                     64 * 1024); /* 最大 64K 桶 */
```

### 14.4 token 生命周期

```
连接建立（服务端）:
1. subflow_check_req()
   -> get_random_bytes(&local_key)
   -> mptcp_token_new_request()
      bucket = token_bucket(token)
      hlist_nulls_add_head_rcu(&req->token_node, &bucket->req_chain)
      bucket->chain_len++

2. mptcp_token_accept() (三次握手完成)
   -> 从 req_chain 移除请求 socket
   -> 向 msk_chain 添加 mptcp_sock
   -> sock_prot_inuse_add(+1)

连接建立（客户端）:
1. mptcp_token_new_connect()
   -> mptcp_crypto_key_gen_sha() 生成密钥和 token
   -> 检查 token 唯一性（最多重试 MPTCP_TOKEN_MAX_RETRIES=4 次）
   -> __sk_nulls_add_node_rcu(msk, &bucket->msk_chain)

MP_JOIN 处理:
1. subflow_token_join_request()
   -> mptcp_token_get_sock(net, token)
      rcu_read_lock()
      遍历 msk_chain，找到匹配 token 且同一 net ns 的 msk
      refcount_inc_not_zero(&sk->sk_refcnt)   /* 获取引用 */
      rcu_read_unlock()

连接关闭:
1. mptcp_token_destroy()
   -> bucket = token_bucket(msk->token)
   -> spin_lock_bh(&bucket->lock)
   -> __sk_nulls_del_node_init_rcu(msk)
   -> bucket->chain_len--
   -> WRITE_ONCE(msk->token, 0)  /* 防止后续误用 */
   -> sock_prot_inuse_add(-1)
```

### 14.5 nulls 链表技术

token 哈希表使用 `hlist_nulls`（带 nulls 标记的哈希链表），nulls 值等于桶索引，用于检测并发的哈希表扩容或错误的桶查找：

```c
// net/mptcp/token.c: 220
again:
    sk_nulls_for_each_rcu(sk, pos, &bucket->msk_chain) {
        msk = mptcp_sk(sk);
        if (READ_ONCE(msk->token) == token && net_eq(sock_net(sk), net))
            goto found;
    }
    /* nulls 值不匹配表明遍历期间发生了并发哈希变化，重试 */
    if (get_nulls_value(pos) != (token & token_mask))
        goto again;
```

---

## 15. 密钥交换与密码学基础

### 15.1 密钥的生成

```c
// net/mptcp/token.c: 85
static void mptcp_crypto_key_gen_sha(u64 *key, u32 *token, u64 *idsn)
{
    /* 使用内核随机数生成器，保证密钥的不可预测性 */
    get_random_bytes(key, sizeof(u64));
    mptcp_crypto_key_sha(*key, token, idsn);
}
```

在服务端，密钥在 SYN 包到达时生成（`subflow_check_req`）；在客户端，密钥在 `connect()` 时生成（`mptcp_token_new_connect`）。

### 15.2 HMAC-SHA256 实现

```c
// net/mptcp/crypto.c: 43
void mptcp_crypto_hmac_sha(u64 key1, u64 key2, u8 *msg, int len, void *hmac)
{
    __be64 key[2] = { cpu_to_be64(key1), cpu_to_be64(key2) };
    hmac_sha256_usingrawkey((const u8 *)key, sizeof(key), msg, len, hmac);
}
```

密钥以大端序拼接（16 字节），消息为 nonce 拼接（8 字节）：

```
key = [key1_be64][key2_be64]  (16 字节 HMAC 密钥)
msg = [nonce1_be32][nonce2_be32]  (8 字节消息)
HMAC = HMAC-SHA256(key, msg)  (256 位 = 32 字节输出)

SYN-ACK thmac = HMAC[0:63]   (高 64 位，8 字节)
ACK hmac      = HMAC[0:159]  (高 160 位，20 字节 = MPTCPOPT_HMAC_LEN)
```

注意方向差异：
- SYN-ACK 中：`HMAC(Key_S || Key_C, Nonce_S || Nonce_C)` -> 服务端验证
- ACK 中：`HMAC(Key_C || Key_S, Nonce_C || Nonce_S)` -> 客户端验证

两个方向密钥顺序相反，防止反向重放攻击。

### 15.3 安全考量

1. **密钥不在网络上明文传输第三次**：MP_CAPABLE ACK 包含两个密钥，但仅在初始三次握手中出现一次，之后的 DSS 选项不再携带密钥。
2. **token 不能泄露密钥**：token = SHA256(key)[0:31]，SHA256 是单向函数，无法从 token 反推 key。
3. **HMAC 防 JOIN 伪造**：MP_JOIN 握手使用 HMAC-SHA256 双向认证，中间人无法伪造子流加入。
4. **ADD_ADDR HMAC 防地址注入**：ADD_ADDR 携带 HMAC，防止攻击者插入虚假地址通告。

---

## 16. subflow 完整生命周期

### 16.1 主子流（MPC 子流）创建

```
用户调用 connect(IPPROTO_MPTCP):
    |
    v
mptcp_init_sock()               [mptcp_sock 初始化]
    -> mptcp_pm_data_init()     [路径管理器状态初始化]
    -> mptcp_sched_init()       [调度器初始化]
    -> WRITE_ONCE(msk->allow_infinite_fallback, true)
    -> WRITE_ONCE(msk->allow_subflows, true)
    |
    v
mptcp_connect()
    -> __mptcp_socket_create()  [创建第一个 TCP socket (ssk1)]
       | mptcp_subflow_create_socket()
       | subflow_ulp_init():
       |   icsk->icsk_ulp_data = subflow_ctx
       |   覆盖 sk_data_ready 等回调
       | subflow->request_mptcp = 1
       | subflow->local_id = 0
       v
    -> inet_stream_connect(ssk1)  [底层 TCP connect]
       | 发送 SYN + MP_CAPABLE(v1, Key-C)  (4B 选项)
       |
       v （SYN-ACK 到达）
    subflow_finish_connect()
       | 解析 MP_CAPABLE SYN-ACK
       | 保存 remote_key
       | mptcp_finish_connect():
       |   mptcp_crypto_key_sha(local_key) -> token, IDSN
       |   mptcp_token_new_connect()  [注册 token]
       |   msk->fully_established = true
       v
    发送 ACK + MP_CAPABLE(Key-C, Key-S)  (20B 选项)
```

### 16.2 JOIN 子流创建（客户端主动）

```
路径管理器决策（内核 PM 或用户空间 PM）：
    mptcp_pm_create_subflow_or_signal_addr()
        -> __mptcp_subflow_connect(msk, local, remote)
    |
    v
mptcp_subflow_create_socket(sk, AF_INET, &ssock)
    -> 创建新 TCP socket (ssk2)
    -> 安装 ULP
    -> subflow->request_join = 1
    -> subflow->token = msk->token
    -> subflow->local_id = local.addr.id
    -> subflow->remote_id = remote.id
    |
    v
inet_stream_connect(ssk2)
    -> 发送 SYN + MP_JOIN(token, addr_id, nonce)
    |
    v (SYN-ACK + MP_JOIN thmac 到达)
subflow_v4_req_init()
    -> 验证 thmac
    -> 保存 remote_nonce
    |
    v (三次握手完成)
mptcp_finish_join()
    -> HMAC 最终验证
    -> list_move_tail(&subflow->node, &msk->conn_list)  [从 join_list 移入 conn_list]
    -> mptcp_event(MPTCP_EVENT_SUB_ESTABLISHED, ...)
    -> 允许数据发送
```

### 16.3 JOIN 子流创建（服务端被动）

```
收到 SYN + MP_JOIN:
    subflow_check_req()
        -> opt_mp_join = 1
        -> subflow_req->token = mp_opt.token
        -> subflow_req->remote_nonce = mp_opt.nonce
        -> subflow_token_join_request(req)
           -> mptcp_token_get_sock(token)  [找到对应 msk]
           -> mptcp_pm_get_local_id()      [验证目标地址合法性]
        -> subflow_req_create_thmac()      [生成截断 HMAC]
        -> subflow_req->mp_join = 1
    |
    v
发送 SYN-ACK + MP_JOIN(thmac, local_nonce)
    |
    v (收到 ACK + MP_JOIN hmac)
subflow_syn_recv_sock()
    -> 验证完整 HMAC
    -> mptcp_can_accept_new_subflow(msk)   [容量检查]
    -> mptcp_finish_join()
       -> 加入 msk->join_list
       -> 等待首个数据包确认 fully_established
```

### 16.4 子流 stale 与恢复

子流在网络路径出现问题时会被标记为 `stale`（`stale = 1`），暂时不参与数据发送。`stale_loss_cnt`（默认 4）个连续 RTO 超时后触发 stale 判定。

```c
// mptcp_subflow_active() 检查 stale 状态:
// net/mptcp/protocol.c: ~1430
bool mptcp_subflow_active(struct mptcp_subflow_context *subflow)
{
    if (unlikely(subflow->stale)) {
        u32 rcv_tstamp = READ_ONCE(tcp_sk(ssk)->rcv_tstamp);

        if (subflow->stale_rcv_tstamp == rcv_tstamp)
            return false;  /* 仍处于 stale 状态 */

        /* 有新数据收到，恢复 stale 子流 */
        mptcp_subflow_set_active(subflow);
    }
    return __mptcp_subflow_active(subflow);
}
```

stale 子流恢复：当该子流的 `rcv_tstamp`（接收时间戳）更新时，说明对端仍能收到数据，恢复 active 状态，并通过 `MPTCP_MIB_SUBFLOWRECOVER` 计数。

---

## 17. MPTCP 选项编码与 TCP 选项空间管理

### 17.1 TCP 选项空间约束

TCP 选项总空间为 40 字节（TCP 头最大 60 字节减去 20 字节固定头）。MPTCP 需要与其他选项（时间戳 10B、SACK 10-34B 等）共享这个有限空间：

```
TCP 选项空间 40 字节的典型分配（MPTCP 连接中）:
+------------------+------------------------+------------------------+
| 时间戳 (10B)     | SACK (若有，10-34B)    | MPTCP DSS (可变长)     |
+------------------+------------------------+------------------------+

常见场景下 DSS 可用空间约为:
40 - 10(TS) - 4(SACK 基础) = 26B (若有 SACK)
40 - 10(TS) = 30B (无 SACK)
```

DSS 选项需要根据可用空间动态选择 32 位还是 64 位序列号。

### 17.2 选项写入入口

MPTCP 选项写入在 TCP 发送路径中调用，通过 `tcp_syn_options`、`tcp_established_options` 和 `tcp_options_write` 完成，关键入口：

```c
/* include/net/mptcp.h 中定义的钩子 */
void mptcp_options_write(__be32 *ptr, const struct tcp_sock *tp,
                         struct mptcp_out_options *opts);

void mptcp_write_options(struct tcphdr *th, __be32 *ptr,
                         struct tcp_sock *tp, struct tcp_out_options *opts);
```

### 17.3 选项空间不足时的降级策略

当选项空间不足以容纳完整 DSS 时：
1. 优先使用 32 位 DSN 而非 64 位（节省 4B）
2. 优先保留 DATA_ACK，丢弃 DATA_MAP（接收端会超时重传）
3. 如果 DATA_MAP 完全无法发送，标记 `mpc_drop = 1`，触发 `MPTCP_MIB_MPCAPABLEACTIVEDROP`

### 17.4 选项子类型编码格式

MPTCP 所有子类型共用 TCP Kind=30（`TCPOPT_MPTCP`），通过第三字节的高 4 位区分：

```
+--------+--------+--------+...
|  0x1e  |  LEN   | SubType|
| (30)   |        | (4bit) |
+--------+--------+--------+

SubType 对应关系:
0 = MP_CAPABLE    5 = MP_PRIO
1 = MP_JOIN       6 = MP_FAIL
2 = DSS           7 = MP_FASTCLOSE
3 = ADD_ADDR      8 = MP_RST
4 = RM_ADDR
```

这种设计使得一个 TCP kind 可以承载所有 MPTCP 控制消息，方便防火墙过滤（只需判断 kind=30）。

---

## 18. 拥塞控制与多路径耦合

### 18.1 各子流独立拥塞控制

默认情况下，每个子流运行独立的 TCP 拥塞控制算法（由 `msk->ca_name` 指定，通过 `TCP_CONGESTION` setsockopt 设置）。子流的 `sk_pacing_rate` 由各自的拥塞控制算法管理。

调度器通过 `avg_pacing_rate`（EMA）感知各子流的可用带宽，间接实现带宽感知调度。

### 18.2 带宽聚合与公平性问题

当 MPTCP 使用多个独立的 TCP 拥塞控制实例时，可能出现两种问题：

1. **不公平性（unfairness）**：一个 MPTCP 连接的 N 个子流可能占用 N 倍于单 TCP 连接的带宽份额。
2. **次优性（suboptimality）**：数据可能被调度到拥塞严重的子流，造成 Head-of-Line Blocking。

### 18.3 内核中的耦合拥塞控制

Linux 内核通过 `TCP_CA_NAME` setsockopt 允许为所有子流设置相同的拥塞控制算法，但**耦合拥塞控制**（如 LIA、OLIA、wVegas）需要外部模块实现，内核主线尚未包含标准耦合实现。

调度器的 EMA pacing rate 计算（`subflow->avg_pacing_rate`）提供了一定程度的隐式耦合：选择发送队列清空时间最短的子流，避免慢路径积压。

### 18.4 单核 TCP 拥塞状态与子流交互

子流的拥塞窗口（cwnd）由 TCP 层管理，MPTCP 层通过以下机制感知：
- `sk_stream_memory_free(ssk)`：检查子流是否还有发送空间
- `__tcp_can_send(ssk)`：检查子流 TCP 状态是否允许发送
- `mptcp_subflow_active(subflow)`：综合检查

当子流进入拥塞恢复（RECOVERY）或 RTO 重传时，`mptcp_subflow_active` 可能返回 false，调度器跳过该子流。

---

## 19. setsockopt 透明代理与应用兼容性

### 19.1 setsockopt 同步机制

MPTCP socket 的 socket 选项需要同步到所有子流，`mptcp_setsockopt` 实现了透明代理（`net/mptcp/sockopt.c`）：

```c
// net/mptcp/sockopt.c: 892
int mptcp_setsockopt(struct sock *sk, int level, int optname,
                     sockptr_t optval, unsigned int optlen)
{
    struct mptcp_sock *msk = mptcp_sk(sk);
    struct sock *ssk;

    if (level == SOL_SOCKET)
        return mptcp_setsockopt_sol_socket(msk, optname, optval, optlen);

    if (!mptcp_supported_sockopt(level, optname))
        return -ENOPROTOOPT;

    /* fallback 模式：直接透传到唯一子流 */
    lock_sock(sk);
    ssk = __mptcp_tcp_fallback(msk);
    release_sock(sk);
    if (ssk)
        return tcp_setsockopt(ssk, level, optname, optval, optlen);

    if (level == SOL_IP)
        return mptcp_setsockopt_v4(msk, optname, optval, optlen);
    if (level == SOL_IPV6)
        return mptcp_setsockopt_v6(msk, optname, optval, optlen);
    if (level == SOL_TCP)
        return mptcp_setsockopt_sol_tcp(msk, optname, optval, optlen);
    return -ENOPROTOOPT;
}
```

### 19.2 SOL_SOCKET 选项同步

`mptcp_sol_socket_sync_intval` 将选项同步到所有现有子流，并通过 `setsockopt_seq` 机制确保未来新建的子流也会同步：

```c
// net/mptcp/sockopt.c: 70
static void mptcp_sol_socket_sync_intval(struct mptcp_sock *msk, int optname, int val)
{
    struct mptcp_subflow_context *subflow;
    struct sock *sk = (struct sock *)msk;

    lock_sock(sk);
    sockopt_seq_inc(msk);   /* 递增序列号 */

    mptcp_for_each_subflow(msk, subflow) {
        struct sock *ssk = mptcp_subflow_tcp_sock(subflow);
        bool slow = lock_sock_fast(ssk);

        /* 每个选项的同步逻辑 */
        switch (optname) {
        case SO_SNDBUF:
        case SO_SNDBUFFORCE:
            ssk->sk_userlocks |= SOCK_SNDBUF_LOCK;
            WRITE_ONCE(ssk->sk_sndbuf, sk->sk_sndbuf);
            mptcp_subflow_ctx(ssk)->cached_sndbuf = sk->sk_sndbuf;
            break;
        case SO_MARK:
            if (READ_ONCE(ssk->sk_mark) != sk->sk_mark) {
                WRITE_ONCE(ssk->sk_mark, sk->sk_mark);
                sk_dst_reset(ssk);  /* 重置路由缓存 */
            }
            break;
        /* ... */
        }

        subflow->setsockopt_seq = msk->setsockopt_seq;
        unlock_sock_fast(ssk, slow);
    }
    release_sock(sk);
}
```

### 19.3 setsockopt_seq 新子流同步

新子流加入时，通过比对 `subflow->setsockopt_seq` 和 `msk->setsockopt_seq` 决定是否需要同步选项：

```c
// 新子流加入 conn_list 后（简化）:
if (subflow->setsockopt_seq != msk->setsockopt_seq)
    mptcp_sockopt_sync(msk, ssk);  /* 同步所有未同步的选项 */
```

`sockopt_seq` 的高 8 位包含 socket 状态（`sk->sk_state << 24`），使得监听 socket 和已建立 socket 的序列号空间不重叠，防止错误的同步。

### 19.4 SOL_TCP 选项支持情况

| 选项 | 支持 | 行为 |
|------|------|------|
| `TCP_CONGESTION` | 是 | 同步到所有子流 |
| `TCP_CORK` | 是 | 维护 msk 级别的 cork 状态 |
| `TCP_NODELAY` | 是 | 同步到所有子流 |
| `TCP_KEEPIDLE/INTVL/CNT` | 是 | 存储于 msk，同步子流 |
| `TCP_MAXSEG` | 是 | 同步到所有子流 |
| `TCP_INQ` | 是 | 启用 cmsg IN_SEQ_COUNT |
| `TCP_NOTSENT_LOWAT` | 是 | 存储于 `msk->notsent_lowat` |
| `TCP_FASTOPEN` | 是（仅第一子流）| `mptcp_setsockopt_first_sf_only` |
| `TCP_ULP` | 否 | `-EOPNOTSUPP`（已是 MPTCP ULP）|
| `TCP_MD5SIG` | 否 | 与 MPTCP 不兼容 |

### 19.5 应用透明性

对应用程序而言，MPTCP 完全透明：
- `socket(AF_INET, SOCK_STREAM, IPPROTO_MPTCP)` 创建 MPTCP socket
- 所有 POSIX socket API（read/write/send/recv/sendfile 等）行为与 TCP 一致
- `getsockname`/`getpeername` 返回主子流（第一个子流）的地址
- `select`/`poll`/`epoll` 对 MPTCP socket 的语义与 TCP 相同

---

## 20. 用户空间路径管理器（pm_userspace）

### 20.1 架构概述

用户空间路径管理器允许守护进程（如 `mptcpd`）通过 Netlink Genl 完全控制子流的创建和地址通告，适用于需要精细策略控制的场景（如运营商 MPTCP 网关）。

```
用户空间守护进程 (mptcpd)
    |       ^
    | Genl  | Events
    v       |
内核 mptcp_genl_family
    |
    v
pm_userspace.c
    |
    +-- mptcp_userspace_pm_get_local_id()
    +-- mptcp_userspace_pm_get_flags_and_ifindex_by_id()
    +-- mptcp_userspace_pm_active()
    v
msk->pm.userspace_pm_local_addr_list  [每连接地址列表]
```

### 20.2 用户空间 PM 地址管理

```c
// net/mptcp/pm_userspace.c: ~43
static int
mptcp_userspace_pm_append_new_local_addr(struct mptcp_sock *msk,
                                          struct mptcp_pm_addr_entry *entry,
                                          bool needs_id)
{
    DECLARE_BITMAP(id_bitmap, MPTCP_PM_MAX_ADDR_ID + 1);
    struct sock *sk = (struct sock *)msk;

    spin_lock_bh(&msk->pm.lock);
    mptcp_for_each_userspace_pm_addr(msk, e) {
        /* 检查地址是否已存在 */
        addr_match = mptcp_addresses_equal(&e->addr, &entry->addr, true);
        id_match   = (e->addr.id == entry->addr.id);
        if (addr_match || id_match) break;
        __set_bit(e->addr.id, id_bitmap);
    }

    if (!addr_match && !id_match) {
        /* 分配新地址条目（从 sock kmem 分配）*/
        e = sock_kmemdup(sk, entry, sizeof(*entry), GFP_ATOMIC);
        if (!e->addr.id && needs_id)
            e->addr.id = find_next_zero_bit(id_bitmap, ...);
        list_add_tail_rcu(&e->list, &msk->pm.userspace_pm_local_addr_list);
    }
    spin_unlock_bh(&msk->pm.lock);
}
```

### 20.3 用户空间 PM 的典型工作流程

```
守护进程 mptcpd 启动:
    1. 监听内核事件：MPTCP_EVENT_CREATED
    2. 获取系统网络接口和地址列表

收到 MPTCP_EVENT_CREATED (新连接建立):
    3. 调用 MPTCP_PM_CMD_ANNOUNCE 通知内核要通告的地址
    4. 调用 MPTCP_PM_CMD_SUBFLOW_CREATE 请求内核创建新子流
    5. 监听 MPTCP_EVENT_SUB_ESTABLISHED 确认子流建立成功

子流失败（MPTCP_EVENT_SUB_CLOSED）:
    6. 决策是否重试，调用 MPTCP_PM_CMD_SUBFLOW_CREATE

连接关闭（MPTCP_EVENT_CLOSED）:
    7. 清理本地地址列表
```

---

## 21. MPTCP Fast Close 与 MP_RST 机制

### 21.1 MP_FASTCLOSE

MP_FASTCLOSE 允许一端立即关闭连接，无需等待数据排空。在收到严重错误（如内存不足、认证失败）时使用：

```c
// 触发 fastclose:
WRITE_ONCE(msk->rcv_fastclose, 1);
msk->fastclosing = 1;
mptcp_do_fastclose(sk);
```

MP_FASTCLOSE 选项携带对端密钥（Key-R），接收端通过密钥验证消息真实性，然后立即重置所有子流。

### 21.2 MP_RST（MPTCP Reset）

MP_RST 用于关闭单个子流并向对端说明原因：

```c
// net/mptcp/protocol.h: 618
// RST 原因码:
MPTCP_RST_EUNSPEC    = 0  // 未指定原因
MPTCP_RST_EMPTCP     = 1  // 对端不支持 MPTCP（中间设备干扰）
MPTCP_RST_ERESOURCE  = 2  // 资源不足
MPTCP_RST_EPROHIBIT  = 3  // 操作被禁止
MPTCP_RST_EWQ2BIG    = 4  // 写队列过大
MPTCP_RST_EBADPERF   = 5  // 路径性能差
MPTCP_RST_EMIDDLEBOX = 6  // 中间设备干扰
```

`reset_transient` 标志表示这是临时性 RST，对端可以在另一个地址/端口重试 JOIN。

---

## 22. stale 子流检测与恢复

### 22.1 stale 判定机制

当子流上发生连续丢包（RTO 超时），MPTCP 会将其标记为 stale：

```c
// 在 TCP RTO 超时回调中（subflow_state_change 触发）:
subflow->stale_count++;
if (subflow->stale_count >= stale_loss_cnt) {
    subflow->stale = 1;
    MPTCP_INC_STATS(net, MPTCP_MIB_SUBFLOWSTALE);
    /* 记录当前接收时间戳，用于后续恢复检测 */
    subflow->stale_rcv_tstamp = tcp_sk(ssk)->rcv_tstamp;
}
```

### 22.2 stale 子流的影响

- **调度器跳过**：`mptcp_subflow_active()` 返回 false，发送调度跳过该子流
- **数据重传**：已发送但未确认的 `mptcp_data_frag` 会被重传到其他活跃子流
- **路径管理器通知**：`mptcp_pm_subflow_check_next` 可能触发新子流创建

### 22.3 stale 恢复

```c
// net/mptcp/protocol.c: ~1430
bool mptcp_subflow_active(struct mptcp_subflow_context *subflow)
{
    if (unlikely(subflow->stale)) {
        u32 rcv_tstamp = READ_ONCE(tcp_sk(ssk)->rcv_tstamp);

        if (subflow->stale_rcv_tstamp == rcv_tstamp)
            return false;  /* 仍无数据收到，维持 stale */

        /* 收到新数据，恢复 */
        mptcp_subflow_set_active(subflow);
        MPTCP_INC_STATS(net, MPTCP_MIB_SUBFLOWRECOVER);
    }
    return __mptcp_subflow_active(subflow);
}
```

恢复条件：`rcv_tstamp`（`tcp_sk->rcv_tstamp`，每次收到数据包更新）与 stale 判定时的时间戳不同，说明路径已恢复。

---

## 23. IPv6 支持与双栈实现

### 23.1 双栈 socket 结构

IPv6 MPTCP socket 使用 `mptcp6_sock`，在 `mptcp_sock` 之后追加 `ipv6_pinfo`：

```c
// net/mptcp/protocol.c: 37
struct mptcp6_sock {
    struct mptcp_sock msk;
    struct ipv6_pinfo np;   /* IPv6 相关信息（流标签、扩展头等）*/
};
```

IPv6 子流注册了独立的 AF ops：

```c
// net/mptcp/subflow.c: 后半段
static const struct inet_connection_sock_af_ops subflow_v6_specific = {
    .queue_xmit   = inet6_csk_xmit,
    .send_check   = tcp_v6_send_check,
    .route_req    = subflow_v6_route_req,     /* 覆盖路由查询 */
    ...
};
```

### 23.2 IPv4 映射 IPv6 地址处理

ADD_ADDR 中 IPv4 映射 IPv6 地址（::ffff:a.b.c.d）的比较需要特殊处理：

```c
// net/mptcp/pm.c: 63
bool mptcp_addresses_equal(const struct mptcp_addr_info *a,
                           const struct mptcp_addr_info *b, bool use_port)
{
    if (a->family != b->family) {
        /* 处理 IPv4-in-IPv6 映射地址比较 */
        if (a->family == AF_INET) {
            if (ipv6_addr_v4mapped(&b->addr6))
                addr_equals = (a->addr.s_addr == b->addr6.s6_addr32[3]);
        } else if (b->family == AF_INET) {
            if (ipv6_addr_v4mapped(&a->addr6))
                addr_equals = (a->addr6.s6_addr32[3] == b->addr.s_addr);
        }
    }
}
```

### 23.3 地址族匹配约束

在添加子流时，MPTCP 会检查地址族兼容性：

```c
// net/mptcp/pm.c: 32
bool mptcp_pm_addr_families_match(const struct sock *sk,
                                  const struct mptcp_addr_info *loc,
                                  const struct mptcp_addr_info *rem)
{
    bool mptcp_is_v4 = (sk->sk_family == AF_INET);

    if (mptcp_is_v4)
        return loc_is_v4 && rem_is_v4;    /* IPv4 socket 只能用 IPv4 地址 */
    if (ipv6_only_sock(sk))
        return !loc_is_v4 && !rem_is_v4;  /* IPv6-only socket 不能用 IPv4 */
    return loc_is_v4 == rem_is_v4;        /* 双栈：本地远端地址族必须匹配 */
}
```

---

## 24. 委托动作（Delegated Actions）深度分析

### 24.1 问题背景

MPTCP 的多子流架构面临一个并发问题：当子流 A 的接收中断（BH 上下文）需要触发向子流 B 的发送时，如果直接 `lock_sock(ssk_B)`，会产生锁序问题（BH 中获取 socket 锁 -> 可能与进程上下文锁顺序冲突）。

### 24.2 委托动作实现

```c
// net/mptcp/protocol.c: 53
DEFINE_PER_CPU(struct mptcp_delegated_action, mptcp_delegated_actions) = {
    .bh_lock = INIT_LOCAL_LOCK(bh_lock),
};

// net/mptcp/protocol.h: 492
struct mptcp_delegated_action {
    struct napi_struct napi;     /* 用于触发软中断 */
    local_lock_t bh_lock;        /* 保护 head 链表（仅 BH 上下文）*/
    struct list_head head;        /* 待处理的委托子流链表 */
};
```

委托流程：

```
BH 上下文（子流 ssk_A 的 ACK 处理）
    |
    | 需要向 ssk_B 发送数据或 ACK
    v
mptcp_subflow_delegate(subflow_B, MPTCP_DELEGATE_SEND)
    |
    | old = set_mask_bits(&subflow->delegated_status, 0, BIT(SEND))
    | if !(old & BIT(SCHEDULED)):
    |   local_lock_bh(&delegated->bh_lock)
    |   list_add_tail(&subflow->delegated_node, &delegated->head)
    |   local_unlock_bh(&delegated->bh_lock)
    |   napi_schedule(&delegated->napi)  <- 触发软中断
    v
NAPI 软中断（mptcp_napi_poll）
    |
    | local_lock_bh(&delegated->bh_lock)
    | list_splice_init(&delegated->head, &collect)
    | local_unlock_bh(&delegated->bh_lock)
    |
    | for each subflow in collect:
    |   mptcp_subflow_delegated_work(subflow)
    |     -> 处理 SEND/ACK/SNDBUF 等动作
    v
完成，return work_done
```

### 24.3 委托动作类型

| 动作 | 比特位 | 触发条件 | 处理逻辑 |
|------|--------|----------|----------|
| `DELEGATE_SCHEDULED` | 0 | 内部标志，表示已加入队列 | 防止重复入队 |
| `DELEGATE_SEND` | 1 | 需要推送待发送数据 | `__mptcp_push_pending(sk, 0)` |
| `DELEGATE_ACK` | 2 | 需要发送 DATA_ACK | `__mptcp_subflow_send_ack(ssk)` |
| `DELEGATE_SNDBUF` | 3 | 需要同步 sndbuf | `__mptcp_sync_sndbuf(sk)` |

### 24.4 初始化

```c
// net/mptcp/protocol.c: 4582
void __init mptcp_proto_init(void)
{
    struct mptcp_delegated_action *delegated;
    int cpu;

    mptcp_napi_dev = alloc_netdev_dummy(0);  /* 虚拟 netdev，仅用于 NAPI */
    for_each_possible_cpu(cpu) {
        delegated = per_cpu_ptr(&mptcp_delegated_actions, cpu);
        INIT_LIST_HEAD(&delegated->head);
        netif_napi_add_tx(mptcp_napi_dev, &delegated->napi, mptcp_napi_poll);
        napi_enable(&delegated->napi);
    }
    ...
}
```

---

## 25. MIB 统计体系完整解析

### 25.1 MIB 分类

MPTCP MIB 统计器定义于 `net/mptcp/mib.h`，共 91 个计数器（`__MPTCP_MIB_MAX`），分为以下类别：

#### MP_CAPABLE 握手统计

| 计数器 | 含义 |
|--------|------|
| `MPCAPABLEPASSIVE` | 收到 SYN + MP_CAPABLE（服务端入口）|
| `MPCAPABLEACTIVE` | 发送 SYN + MP_CAPABLE（客户端出口）|
| `MPCAPABLEACTIVEACK` | 收到 SYN-ACK + MP_CAPABLE（客户端）|
| `MPCAPABLEPASSIVEACK` | 收到三次握手 ACK + MP_CAPABLE（服务端）|
| `MPCAPABLEPASSIVEFALLBACK` | 服务端握手阶段退化 |
| `MPCAPABLEACTIVEFALLBACK` | 客户端握手阶段退化 |
| `MPCAPABLEACTIVEDROP` | 客户端因 MPC 选项丢失退化 |
| `MPCAPABLEACTIVEDISABLED` | 黑洞检测后禁用 MPTCP |

#### MP_JOIN 握手统计

| 计数器 | 含义 |
|--------|------|
| `JOINNOTOKEN` | MP_JOIN SYN 中 token 未找到 |
| `JOINSYNRX` | 收到 MP_JOIN SYN |
| `JOINSYNBACKUPRX` | 收到 MP_JOIN SYN + backup |
| `JOINSYNACKRX` | 收到 MP_JOIN SYN-ACK |
| `JOINSYNACKBACKUPRX` | 收到 MP_JOIN SYN-ACK + backup |
| `JOINSYNACKMAC` | SYN-ACK 截断 HMAC 验证失败 |
| `JOINACKRX` | 收到 MP_JOIN ACK |
| `JOINACKMAC` | ACK 完整 HMAC 验证失败 |
| `JOINREJECTED` | 路径管理器拒绝 JOIN |
| `JOINSYNTX` | 发送 MP_JOIN SYN |

#### 数据传输统计

| 计数器 | 含义 |
|--------|------|
| `RETRANSSEGS` | MPTCP 层触发的重传段数 |
| `DSSNOMATCH` | 收到的 DSS mapping 与前一个不一致 |
| `DSSCORRUPTIONFALLBACK` | DSS 损坏，退化为 TCP |
| `DSSCORRUPTIONRESET` | DSS 损坏，重置 MPJ 子流 |
| `INFINITEMAPTX` | 发送 Infinite Mapping |
| `INFINITEMAPRX` | 收到 Infinite Mapping |
| `DSSTCPMISMATCH` | DSS 序列号与 TCP 序列号不匹配 |
| `DATACSUMERR` | DSS checksum 校验失败 |
| `WINPROBE` | 发送 MPTCP 级零窗口探测 |

#### 乱序队列统计

| 计数器 | 含义 |
|--------|------|
| `OFOQUEUETAIL` | 插入 OFO 队尾（快速路径）|
| `OFOQUEUE` | 插入 OFO 队列（红黑树）|
| `OFOMERGE` | OFO 队列合并 |
| `NODSSWINDOW` | 超出接收窗口丢弃 |
| `DUPDATA` | 重复数据丢弃 |

#### 路径管理统计

| 计数器 | 含义 |
|--------|------|
| `ADDADDR` | 收到 ADD_ADDR（非 echo）|
| `ADDADDRTX` | 发送 ADD_ADDR（非 echo）|
| `ECHOADD` | 收到 ADD_ADDR echo |
| `ECHOADDTX` | 发送 ADD_ADDR echo |
| `PORTADD` | 收到带端口号的 ADD_ADDR |
| `RMADDR` | 收到 RM_ADDR |
| `RMADDRTX` | 发送 RM_ADDR |
| `RMSUBFLOW` | 移除子流 |
| `MPPRIOTX` / `MPPRIORX` | 发送/收到 MP_PRIO |

#### 子流状态统计

| 计数器 | 含义 |
|--------|------|
| `SUBFLOWSTALE` | 子流进入 stale 状态 |
| `SUBFLOWRECOVER` | 子流从 stale 恢复 |
| `SNDWNDSHARED` | 子流发送窗口被 msk 覆写 |
| `RCVWNDSHARED` | 子流接收窗口被 msk 覆写 |
| `RCVWNDCONFLICTUPDATE` | 更新 msk 接收窗口时与子流冲突 |
| `CURRESTAB` | 当前已建立的 MPTCP 连接数 |
| `BLACKHOLE` | 检测到黑洞 |

### 25.2 查询方式

```bash
# 方法一：nstat（需要 iproute2）
nstat -az | grep -i mptcp

# 方法二：/proc/net/netstat
awk '/^TcpExt/{next} /^[A-Z]/ && f{f=0; next} /^TcpExt/{f=1}' \
    /proc/net/netstat | tr ' ' '\n' | grep -i mptcp

# 方法三：ss（需要 iproute2 5.x+）
ss -Mi   # 显示 MPTCP 详细信息
```

---

## 26. 内核初始化流程

### 26.1 MPTCP 初始化顺序

```c
// net/mptcp/protocol.c: 4582
void __init mptcp_proto_init(void)
{
    struct mptcp_delegated_action *delegated;
    int cpu;

    /* 1. 设置哈希表引用（与 TCP 共用）*/
    mptcp_prot.h.hashinfo = tcp_prot.h.hashinfo;

    /* 2. 初始化全局 socket 计数器 */
    if (percpu_counter_init(&mptcp_sockets_allocated, 0, GFP_KERNEL))
        panic("Failed to allocate MPTCP pcpu counter\n");

    /* 3. 为委托动作创建虚拟 netdev 和 per-cpu NAPI */
    mptcp_napi_dev = alloc_netdev_dummy(0);
    for_each_possible_cpu(cpu) {
        delegated = per_cpu_ptr(&mptcp_delegated_actions, cpu);
        INIT_LIST_HEAD(&delegated->head);
        netif_napi_add_tx(mptcp_napi_dev, &delegated->napi, mptcp_napi_poll);
        napi_enable(&delegated->napi);
    }

    /* 4. 初始化子系统 */
    mptcp_subflow_init();   /* 注册子流 ULP */
    mptcp_pm_init();        /* 初始化路径管理器（注册内核 PM）*/
    mptcp_sched_init();     /* 注册默认调度器 */
    mptcp_token_init();     /* 分配 token 哈希表 */

    /* 5. 注册协议 */
    if (proto_register(&mptcp_prot, 1) != 0)
        panic("Failed to register MPTCP proto.\n");
    inet_register_protosw(&mptcp_protosw);

    /* 6. 编译期检查 */
    BUILD_BUG_ON(sizeof(struct mptcp_skb_cb) > sizeof_field(struct sk_buff, cb));
}
```

### 26.2 模块依赖

MPTCP 的初始化依赖于 TCP 栈完全初始化后执行，通过 `fs_initcall` 机制保证顺序：

```
inet_init()               -> 注册 AF_INET
  tcp_init()              -> 初始化 TCP 层
  ...
mptcp_proto_init()        -> 初始化 MPTCP（在 TCP 之后）
mptcp_proto_v6_init()     -> 注册 IPv6 MPTCP 协议
```

---

## 27. MPTCP 与 BPF 集成

### 27.1 BPF 调度器

通过 BPF struct_ops，可以将 BPF 程序注册为 MPTCP 调度器：

```c
// net/mptcp/bpf.c（BPF MPTCP 扩展）
// BPF 程序实现 mptcp_sched_ops 中的 get_send/get_retrans 函数
```

BPF 调度器的优势：
- 无需重新编译内核即可更新调度策略
- 可以访问 TCP 子流的所有统计信息
- 运行在安全沙箱中，不会崩溃内核

### 27.2 BPF 路径管理器

类似地，可以通过 BPF struct_ops 实现自定义路径管理器，覆盖地址选择和子流创建策略。

### 27.3 BPF 钩子点

MPTCP 在关键路径上提供了 trace points（`trace/events/mptcp.h`），可被 BPF 程序订阅：

| Trace Point | 触发时机 |
|-------------|----------|
| `mptcp_subflow_get_send` | 调度器评估子流时 |
| `mptcp_sendmsg_frag` | 片段写入子流时 |
| `mptcp_subflow_check_data_avail` | 检查子流数据可用性时 |

---

## 28. 同步机制与锁模型

### 28.1 MPTCP 的锁层次

```
进程上下文（系统调用）:
  lock_sock(msk)          <- 最外层，保护 msk 的主要状态

BH 上下文（软中断）:
  mptcp_data_lock(msk)    <- 保护接收相关状态（spin_lock_bh）
  lock_sock_fast(ssk)     <- 保护子流状态（尽量无中断禁用）

跨层锁序（必须遵守）:
  lock_sock(msk) -> lock_sock(ssk)  正确（从外到内）
  lock_sock(ssk) -> mptcp_data_lock(msk)  正确（BH 锁不嵌套在进程锁内时）
  禁止: lock_sock(ssk) -> lock_sock(msk)  (死锁风险)
```

### 28.2 关键锁介绍

| 锁 | 类型 | 保护范围 |
|----|------|----------|
| `sk->sk_lock` (msk) | `sock_lock_t` | msk 主要状态（sendmsg/recvmsg/close）|
| `sk->sk_lock.slock` (msk) | `spinlock` | msk data 状态（接收队列、bytes_received 等）|
| `msk->pm.lock` | `spinlock_t` | pm 状态（路径管理器数据）|
| `msk->fallback_lock` | `spinlock_t` | fallback 状态 |
| `token_bucket->lock` | `spinlock_t` | token 哈希桶 |
| `mptcp_sched_list_lock` | `spinlock_t` | 调度器链表 |
| `pernet->lock` | `spinlock_t` | 内核 PM 端点列表 |

### 28.3 data_lock vs sock_lock

`mptcp_data_lock` 是 `spin_lock_bh`，用于在 BH 上下文中保护接收路径数据，允许不持有 `lock_sock(msk)` 的情况下安全地更新接收状态。

```c
// net/mptcp/protocol.h: 366
#define mptcp_data_lock(sk) spin_lock_bh(&(sk)->sk_lock.slock)
#define mptcp_data_unlock(sk) spin_unlock_bh(&(sk)->sk_lock.slock)
```

这是对 TCP 层 `sk->sk_lock.slock` 的直接使用，与 `bh_lock_sock` 类似，但更明确地表达了 MPTCP 的语义。

### 28.4 RCU 使用

- `conn_list` 遍历使用 `mptcp_for_each_subflow`（需持有 msk 锁）
- token 哈希表查找使用 RCU 读锁（`mptcp_token_get_sock`）
- 调度器链表使用 RCU 读锁（`mptcp_sched_find`）
- 子流 `icsk_ulp_data` 的 sock diag 访问使用 RCU

---

## 29. 性能优化关键路径

### 29.1 零拷贝发送

发送路径使用 page cache 机制，用户数据通过 `do_copy_data_nocache` 写入内核 page，然后通过 skb frag 引用传递给 TCP 层，全程无多余内存复制：

```
用户缓冲区 -> page_frag（mptcp_data_frag->page）
                   |
                   v（通过 skb_add_data_nocache / skb_copy_to_page_nocache）
skb frag 引用（skb->frags[]）
                   |
                   v（DMA）
网卡发送
```

### 29.2 skb 合并优化

在接收和发送路径上，MPTCP 都尽量合并相邻的 skb，减少内存分配和 CPU 开销：

- **发送**：`mptcp_frag_can_collapse_to` / `mptcp_skb_can_collapse_to`
- **接收**：`__mptcp_try_coalesce`（有序队列）/ `mptcp_ooo_try_coalesce`（OFO 队列）

合并条件：
1. DSN 连续（`end_seq == next->map_seq`）
2. 无 checksum 边界（同一 DSS mapping）
3. skb 物理内存可合并（同一 page 或支持 `skb_try_coalesce`）
4. 合并后大小不超过 `sk_rcvbuf / 8`

### 29.3 ooo_last_skb 快速路径

乱序队列通常是 O(log N)，但有了 `ooo_last_skb` 指针，最常见的"追加到队尾"场景变为 O(1)：

```
双子流场景下乱序到达的典型模式:
DSN: 1 2 3 4 5 6 7 8 9 10
到达: 1 3 5 7 9 2 4 6 8 10  (奇数先到，偶数后到)

OFO 队列状态演变:
[3] -> [3,5] -> [3,5,7] -> ...   <- ooo_last_skb 追踪尾部，O(1) 追加
```

### 29.4 rcvq_space 自适应接收缓冲区

与 TCP 类似，MPTCP 实现了接收缓冲区自动扩展（`mptcp_rcv_space_adjust`）：

```c
// net/mptcp/protocol.c: ~820（简化）
static void mptcp_rcv_space_adjust(struct mptcp_sock *msk, int copied)
{
    struct mptcp_sock *msk = mptcp_sk(sk);
    u32 time = tcp_jiffies32;

    msk->rcvq_space.copied += copied;

    /* 每个 RTT 计算一次 */
    if (after(time, msk->rcvq_space.time + msk->rcvq_space.rtt_us / USEC_PER_MSEC)) {
        /* 带宽估算：bytes_copied / RTT */
        u64 rcvwin = msk->rcvq_space.copied;

        if (rcvwin > msk->rcvq_space.space) {
            /* 扩大接收缓冲区 */
            new_rcvbuf = min(rcvwin * 2, max_rcvbuf);
            WRITE_ONCE(sk->sk_rcvbuf, new_rcvbuf);
        }
        msk->rcvq_space.space  = rcvwin;
        msk->rcvq_space.copied = 0;
        msk->rcvq_space.time   = time;
    }
}
```

### 29.5 sndbuf 聚合

多个子流的发送缓冲区（`sk_sndbuf`）相加得到 msk 的实际可用发送空间，通过 `__mptcp_sync_sndbuf` 更新：

```c
// net/mptcp/protocol.h: 981
static inline void __mptcp_sync_sndbuf(struct sock *sk)
{
    struct mptcp_subflow_context *subflow;
    int ssk_sndbuf, new_sndbuf;

    if (sk->sk_userlocks & SOCK_SNDBUF_LOCK)
        return;  /* 用户显式设置了 sndbuf，不自动调整 */

    new_sndbuf = READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_wmem[0]);
    mptcp_for_each_subflow(msk, subflow) {
        ssk_sndbuf = READ_ONCE(mptcp_subflow_tcp_sock(subflow)->sk_sndbuf);
        subflow->cached_sndbuf = ssk_sndbuf;
        new_sndbuf += ssk_sndbuf;
    }

    if (new_sndbuf != sk->sk_sndbuf) {
        WRITE_ONCE(sk->sk_sndbuf, new_sndbuf);
        /* 唤醒等待写空间的应用层 */
    }
}
```

---

## 30. 调试与诊断接口

### 30.1 ss 命令输出

`ss -Mi` 通过 `net/mptcp/diag.c` 和 `net/mptcp/mptcp_diag.c` 获取信息：

```bash
$ ss -Mi
State  Recv-Q Send-Q  Local Address:Port  Peer Address:Port
ESTAB  0      0       192.168.1.1:50000   192.168.1.2:443
         mptcp-info
         flags:0x0 token:0x12345678 seq:0x1234 sfseq:0x5678 ssnoff:0x100 maplen:0x400
         subflows:2 add-addr-signal:0 add-addr-accepted:0 rm-addr:0
         subflow info:
           id 0 state:ESTAB addr:192.168.1.1 port:50000 -> 192.168.1.2:443 flags:[...]
           id 1 state:ESTAB addr:10.0.0.1   port:50001 -> 10.0.0.2:443   flags:[backup]
```

### 30.2 /proc/net/netstat

MPTCP MIB 计数器通过 `/proc/net/netstat` 暴露，与 TCP ExtMIB 在同一文件中：

```bash
$ grep -i mptcp /proc/net/netstat
MPTcpExt: MPCapableSYNRX MPCapableSYNTX ...
MPTcpExt: 42 37 ...
```

### 30.3 ftrace 追踪点

```bash
# 启用 MPTCP trace points
echo 1 > /sys/kernel/debug/tracing/events/mptcp/enable

# 查看可用的 trace events
ls /sys/kernel/debug/tracing/events/mptcp/

# 典型输出
# mptcp_subflow_get_send: msk=ffff... ssk=ffff... backup=0 avg_pacing=1200000000
# mptcp_sendmsg_frag: msk=ffff... ssk=ffff... data_seq=1000 subflow_seq=500 len=1000
```

### 30.4 内核调试选项

```
CONFIG_MPTCP=y           # 启用 MPTCP
CONFIG_MPTCP_IPV6=y      # 启用 IPv6 MPTCP
CONFIG_MPTCP_KUNIT_TEST=m # MPTCP 单元测试（token、crypto）
```

单元测试文件：
- `net/mptcp/token_test.c`：token 管理测试
- `net/mptcp/crypto_test.c`：密钥派生和 HMAC 测试

---

## 附录 A：关键常量与限制

| 常量 | 值 | 含义 |
|------|----|------|
| `MPTCP_SUPPORTED_VERSION` | 1 | 支持的 MPTCP 版本号 |
| `MPTCP_PM_MAX_ADDR_ID` | 255 (U8_MAX) | 最大地址 ID 值 |
| `MPTCP_PM_ADDR_MAX` | 8 | 每个 net ns 最多端点数 |
| `MPTCP_SEND_BURST_SIZE` | ~64KB | 单次调度最大发送量 |
| `MPTCPOPT_HMAC_LEN` | 20 | MP_JOIN ACK HMAC 长度（字节）|
| `MPTCP_TOKEN_MAX_RETRIES` | 4 | token 冲突最大重试次数 |
| `MPTCP_SCHED_NAME_MAX` | 16 | 调度器名称最大长度 |
| `MPTCP_PM_NAME_MAX` | 16 | 路径管理器名称最大长度 |
| `TOKEN_MAX_CHAIN_LEN` | 4 | token 哈希桶最大链长 |
| `ADD_ADDR_RETRANS_MAX` | 3 | ADD_ADDR 最大重传次数 |
| `SHA256_DIGEST_SIZE` | 32 | SHA256 输出长度（字节）|
| `IPPROTO_MPTCP` | 262 | MPTCP 协议号 |

## 附录 B：MIB 统计计数器完整列表

MPTCP 维护 91 个 MIB 统计计数器（定义于 `net/mptcp/mib.h`），通过 `/proc/net/netstat` 或 `nstat` 查看。见第 25 节完整分类说明。

## 附录 C：相关 RFC 与参考文献

| 文档 | 内容 |
|------|------|
| RFC 8684 | MPTCP v1 正式标准（取代 RFC 6824）|
| RFC 8041 | MPTCP 使用案例 |
| RFC 6897 | MPTCP 与中间设备的交互 |
| RFC 6356 | MPTCP 耦合拥塞控制（LIA）|
| RFC 7430 | MPTCP 安全考量 |

---

*由 Claude Code 分析生成*

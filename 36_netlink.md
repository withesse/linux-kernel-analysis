# Linux Netlink 协议深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`net/netlink/` | `net/core/rtnetlink.c` | `include/linux/netlink.h`

---

## 目录

1. [Netlink 概述](#1-netlink-概述)
2. [Netlink 协议族](#2-netlink-协议族)
3. [Netlink 消息格式](#3-netlink-消息格式)
4. [Netlink Socket 内核实现](#4-netlink-socket-内核实现)
5. [消息发送与接收流程](#5-消息发送与接收流程)
6. [rtnetlink（路由 Netlink）](#6-rtnetlink路由-netlink)
7. [Generic Netlink（genl）](#7-generic-netlinkgenl)
8. [nl80211 与无线网络管理](#8-nl80211-与无线网络管理)
9. [Netlink 多播](#9-netlink-多播)
10. [libnl：用户态 Netlink 库封装](#10-libnl用户态-netlink-库封装)
11. [`net/netlink/` 目录主要文件一览](#11-netnetlink-目录主要文件一览)
12. [调试工具](#12-调试工具)
13. [Netlink Dump 机制深度解析](#13-netlink-dump-机制深度解析)
14. [strict_check 模式与策略验证](#14-strict_check-模式与策略验证)
15. [netlink_ext_ack 扩展错误报告](#15-netlink_ext_ack-扩展错误报告)
16. [NETLINK_NETFILTER 深度解析](#16-netlink_netfilter-深度解析)
17. [Generic Netlink 控制族（genl_ctrl）](#17-generic-netlink-控制族genl_ctrl)
18. [genl_split_ops 与操作类型演进](#18-genl_split_ops-与操作类型演进)
19. [Netlink 多播内部机制](#19-netlink-多播内部机制)
20. [nlmon tap 机制](#20-nlmon-tap-机制)
21. [io_uring 与 Netlink 的异步集成](#21-io_uring-与-netlink-的异步集成)
22. [Netlink 在路由子系统中的深度应用](#22-netlink-在路由子系统中的深度应用)
23. [Netlink 在邻居子系统中的应用](#23-netlink-在邻居子系统中的应用)
24. [Netlink 在链路管理中的完整流程](#24-netlink-在链路管理中的完整流程)
25. [rtnl_link_ops：虚拟设备扩展框架](#25-rtnl_link_ops虚拟设备扩展框架)
26. [Netlink policy.c 策略 dump 机制](#26-netlink-policyc-策略-dump-机制)
27. [netlink_rcv_skb 消息分发循环](#27-netlink_rcv_skb-消息分发循环)
28. [Netlink Socket 选项详解](#28-netlink-socket-选项详解)
29. [portid 自动分配与 rhashtable 管理](#29-portid-自动分配与-rhashtable-管理)
30. [Netlink 安全模型](#30-netlink-安全模型)
31. [Netlink 性能优化与调优](#31-netlink-性能优化与调优)
32. [完整架构总览](#32-完整架构总览)

---

## 1. Netlink 概述

### 1.1 为什么不用 ioctl

ioctl 是 Unix 传统的内核/用户态通信方式，但存在根本性缺陷：

- **不可扩展**：每次添加新参数必须定义新的 ioctl 命令号，接口固化后难以演进
- **无多播能力**：只能点对点，内核无法主动通知多个监听进程
- **无异步支持**：ioctl 调用完全同步阻塞
- **无法跨网络命名空间**：ioctl 与进程绑定，无法携带 namespace 信息
- **32/64 位兼容性问题**：结构体对齐差异导致 compat ioctl 实现复杂

Netlink 的优势体现在以下几点：

```
+------------------+------------------+
|      特性        |  ioctl  Netlink  |
+------------------+---------+--------+
| 可扩展性(TLV)    |   无    |  有    |
| 内核主动通知     |   无    |  有    |
| 多播广播         |   无    |  有    |
| 异步操作         |   无    |  有    |
| 大消息支持       |   受限  |  有    |
| 网络命名空间     |   无    |  有    |
+------------------+---------+--------+
```

### 1.2 Netlink 的设计哲学

Netlink 本质上是 **AF_NETLINK 地址族的 socket**，采用标准的 BSD socket API（socket/bind/sendmsg/recvmsg）。这意味着：

- 用户态程序无需引入任何新的系统调用
- 可以使用 poll/select/epoll 进行多路复用
- 消息基于 TLV（Type-Length-Value）编码，天然支持向前/向后兼容
- 内核可以主动推送事件到已订阅的用户态进程

Netlink 在 Linux 网络配置领域已全面替代 ioctl，`ip` 命令、`iproute2` 工具集、`wpa_supplicant` 等工具全部使用 Netlink 与内核通信。

---

## 2. Netlink 协议族

Netlink socket 通过 `protocol` 参数区分不同子系统。内核在 `include/uapi/linux/netlink.h` 中定义了全部协议族编号：

```c
// include/uapi/linux/netlink.h, 第 9-31 行

#define NETLINK_ROUTE           0   /* 路由/设备管理 */
#define NETLINK_UNUSED          1   /* 未使用 */
#define NETLINK_USERSOCK        2   /* 用户态 socket 协议保留 */
#define NETLINK_SOCK_DIAG       4   /* socket 监控 (ss 命令) */
#define NETLINK_NFLOG           5   /* netfilter/iptables ULOG */
#define NETLINK_XFRM            6   /* IPsec */
#define NETLINK_SELINUX         7   /* SELinux 事件通知 */
#define NETLINK_AUDIT           9   /* 审计子系统 */
#define NETLINK_NETFILTER      12   /* netfilter 子系统 */
#define NETLINK_KOBJECT_UEVENT 15   /* 内核事件到用户态 (udev) */
#define NETLINK_GENERIC        16   /* Generic Netlink 多路复用器 */
#define NETLINK_CRYPTO         21   /* 内核加密层 */
#define NETLINK_SMC            22   /* SMC 协议监控 */

#define MAX_LINKS 32               /* 最多 32 个协议族 */
```

各协议族的典型用途：

```
+----------------------+---------------------------+-------------------+
| 协议族               | 编号  | 主要使用者                             |
+----------------------+-------+----------------------------------------+
| NETLINK_ROUTE        |   0   | ip, iproute2, NetworkManager           |
| NETLINK_SOCK_DIAG    |   4   | ss, iproute2                           |
| NETLINK_XFRM         |   6   | ip xfrm, strongSwan, libreswan         |
| NETLINK_AUDIT        |   9   | auditd, libaudit                       |
| NETLINK_NETFILTER    |  12   | iptables, nftables, conntrack          |
| NETLINK_KOBJECT_UEVENT| 15  | udev, systemd-udevd                    |
| NETLINK_GENERIC      |  16   | ethtool, nl80211, taskstats, devlink   |
+----------------------+-------+----------------------------------------+
```

内核在 `af_netlink.c` 中用全局数组 `nl_table[]` 管理这些协议族（`net/netlink/af_netlink.c:90`）：

```c
// net/netlink/af_netlink.c, 第 90 行
struct netlink_table *nl_table __read_mostly;
```

每个槽位对应一个协议族，最多支持 `MAX_LINKS`（32）个。

---

## 3. Netlink 消息格式

### 3.1 消息头 nlmsghdr

所有 Netlink 消息以固定 16 字节的消息头开始：

```c
// include/uapi/linux/netlink.h, 第 52-58 行
struct nlmsghdr {
    __u32  nlmsg_len;    /* 消息总长度（含头部） */
    __u16  nlmsg_type;   /* 消息类型（协议相关） */
    __u16  nlmsg_flags;  /* 标志位 */
    __u32  nlmsg_seq;    /* 序列号（用于请求/响应匹配） */
    __u32  nlmsg_pid;    /* 发送方端口 ID（portid） */
};
```

消息布局：

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         nlmsg_len                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          nlmsg_type           |          nlmsg_flags          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         nlmsg_seq                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         nlmsg_pid                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Payload (协议相关数据)                       |
|                     + TLV 属性列表                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### 3.2 标志位 nlmsg_flags

```c
// include/uapi/linux/netlink.h, 第 62-87 行

/* 基础标志 */
#define NLM_F_REQUEST    0x01   /* 这是一个请求消息 */
#define NLM_F_MULTI      0x02   /* 多部分消息，以 NLMSG_DONE 结尾 */
#define NLM_F_ACK        0x04   /* 请求应答 */
#define NLM_F_ECHO       0x08   /* 接收产生的通知 */

/* GET 操作修饰符 */
#define NLM_F_ROOT       0x100  /* 指定树根（dump 操作） */
#define NLM_F_MATCH      0x200  /* 返回所有匹配项 */
#define NLM_F_DUMP       (NLM_F_ROOT | NLM_F_MATCH)

/* NEW 操作修饰符 */
#define NLM_F_REPLACE    0x100  /* 替换已有对象 */
#define NLM_F_EXCL       0x200  /* 不允许修改已有对象 */
#define NLM_F_CREATE     0x400  /* 若不存在则创建 */
#define NLM_F_APPEND     0x800  /* 追加到列表末尾 */
```

### 3.3 系统预定义消息类型

```c
// include/uapi/linux/netlink.h, 第 112-117 行
#define NLMSG_NOOP    0x1  /* 无操作 */
#define NLMSG_ERROR   0x2  /* 错误响应（含 struct nlmsgerr）*/
#define NLMSG_DONE    0x3  /* Dump 结束标志 */
#define NLMSG_OVERRUN 0x4  /* 数据丢失告警 */
#define NLMSG_MIN_TYPE 0x10 /* 0x10 以下为系统保留 */
```

### 3.4 TLV 属性 nlattr

Netlink 消息负载中携带 TLV（Type-Length-Value）编码的属性：

```c
// include/uapi/linux/netlink.h, 第 229-232 行
struct nlattr {
    __u16  nla_len;   /* 属性总长度（含头部） */
    __u16  nla_type;  /* 属性类型（高 2 位为控制标志） */
};
```

`nla_type` 高位含义（第 244-246 行）：

```
15  14  13  12  ...  0
+---+---+-------------+
| N | O |  Type ID    |
+---+---+-------------+
N = 1: 嵌套属性 (NLA_F_NESTED)
O = 1: 网络字节序载荷 (NLA_F_NET_BYTEORDER)
```

TLV 内存布局（注释来自 `include/uapi/linux/netlink.h` 第 220-227 行）：

```
<------- NLA_HDRLEN (4B) ------> <-- NLA_ALIGN(payload) -->
+---------------------+- - -+- - - - - - - - - -+- - -+
|        Header       | Pad |     Payload        | Pad |
|   (struct nlattr)   | ing |                    | ing |
+---------------------+- - -+- - - - - - - - - -+- - -+
<-------------- nlattr->nla_len ----------------->
```

- 每个属性 **4 字节对齐**（`NLA_ALIGNTO = 4`）
- 属性可以**嵌套**，嵌套属性的 payload 本身是另一组 TLV 序列
- 遍历宏：`nla_for_each_attr()`

### 3.5 消息对齐宏

```c
// include/uapi/linux/netlink.h, 第 98-110 行
#define NLMSG_ALIGNTO    4U
#define NLMSG_ALIGN(len) (((len)+NLMSG_ALIGNTO-1) & ~(NLMSG_ALIGNTO-1))
#define NLMSG_HDRLEN     ((int) NLMSG_ALIGN(sizeof(struct nlmsghdr)))  /* = 16 */
#define NLMSG_LENGTH(len) ((len) + NLMSG_HDRLEN)
#define NLMSG_DATA(nlh)  ((void *)(((char *)nlh) + NLMSG_HDRLEN))
#define NLMSG_NEXT(nlh,len) ...   /* 遍历到下一条消息 */
#define NLMSG_OK(nlh,len) ...     /* 检查消息合法性 */
```

### 3.6 错误响应格式 nlmsgerr

当请求出错或开启了 `NLM_F_ACK`，内核返回 NLMSG_ERROR 消息：

```c
// include/uapi/linux/netlink.h, 第 119-131 行
struct nlmsgerr {
    int             error;      /* 0 表示成功，负值为 errno */
    struct nlmsghdr msg;        /* 触发错误的原始消息头 */
    /* 若开启 NETLINK_EXT_ACK，后跟 TLV 扩展错误信息 */
};
```

扩展 ACK（`NETLINK_EXT_ACK` socket 选项，第 175 行）可以携带：
- `NLMSGERR_ATTR_MSG`：错误描述字符串
- `NLMSGERR_ATTR_OFFS`：出错属性在消息中的偏移
- `NLMSGERR_ATTR_MISS_TYPE`：缺失的必选属性类型

---

## 4. Netlink Socket 内核实现

### 4.1 核心数据结构

#### netlink_sock：Netlink socket 的内核表示

```c
// net/netlink/af_netlink.h, 第 24-52 行
struct netlink_sock {
    struct sock         sk;            /* 必须是第一个成员，嵌入通用 socket */
    unsigned long       flags;         /* NETLINK_F_* 标志位集合 */
    u32                 portid;        /* 本端口 ID（通常为 PID） */
    u32                 dst_portid;    /* 目标端口 ID（connect 后设置） */
    u32                 dst_group;     /* 目标多播组 */
    u32                 subscriptions; /* 已订阅的多播组数量 */
    u32                 ngroups;       /* 支持的多播组总数 */
    unsigned long       *groups;       /* 已订阅组的位图 */
    unsigned long       state;         /* 拥塞状态位 */
    size_t              max_recvmsg_len;
    wait_queue_head_t   wait;
    bool                bound;         /* 是否已 bind */
    bool                cb_running;    /* 是否有 dump 正在进行 */
    int                 dump_done_errno; /* dump 完成时的错误码 */
    struct netlink_callback cb;        /* dump 回调上下文 */
    struct mutex        nl_cb_mutex;

    void (*netlink_rcv)(struct sk_buff *skb);          /* 内核端接收回调 */
    int  (*netlink_bind)(struct net *net, int group);  /* 订阅组时的钩子 */
    void (*netlink_unbind)(struct net *net, int group);
    void (*netlink_release)(struct sock *sk, unsigned long *groups);

    struct module       *module;
    struct rhash_head   node;          /* rhashtable 链接节点 */
    struct rcu_head     rcu;
};
```

通过 `container_of` 从 `struct sock *` 获取 `netlink_sock`（`net/netlink/af_netlink.h:54`）：

```c
static inline struct netlink_sock *nlk_sk(struct sock *sk)
{
    return container_of(sk, struct netlink_sock, sk);
}
```

访问标志位的快捷宏（`net/netlink/af_netlink.h:59`）：

```c
#define nlk_test_bit(nr, sk) test_bit(NETLINK_F_##nr, &nlk_sk(sk)->flags)
```

#### netlink_table：协议族管理表

```c
// net/netlink/af_netlink.h, 第 61-74 行
struct netlink_table {
    struct rhashtable       hash;        /* portid -> sock 哈希表 */
    struct hlist_head       mc_list;     /* 多播订阅者链表 */
    struct listeners __rcu  *listeners;  /* 监听者位图（RCU 保护） */
    unsigned int            flags;
    unsigned int            groups;      /* 支持的多播组数 */
    struct mutex            *cb_mutex;
    struct module           *module;
    int                     (*bind)(struct net *net, int group);
    void                    (*unbind)(struct net *net, int group);
    void                    (*release)(struct sock *sk, unsigned long *groups);
    int                     registered;  /* 注册计数 */
};
```

全局数组 `nl_table[MAX_LINKS]` 为每个 Netlink 协议族各持有一个 `netlink_table`。

### 4.2 结构层次

```
nl_table[MAX_LINKS]
    |
    +-- nl_table[0]  (NETLINK_ROUTE)
    |       +-- hash: rhashtable (portid -> netlink_sock)
    |       +-- mc_list: 多播订阅链表
    |       +-- listeners: 监听者位图 (RCU)
    |
    +-- nl_table[16] (NETLINK_GENERIC)
    |       +-- hash: ...
    |       +-- mc_list: ...
    |
    +-- ...

netlink_sock (每个 socket 一个)
    +-- sk: struct sock (通用 socket)
    +-- portid: 唯一标识（通常 = PID）
    +-- groups: 已订阅多播组位图
    +-- netlink_rcv: 内核端消息处理回调
    +-- node: rhashtable 节点（挂入 nl_table[proto].hash）
```

### 4.3 Netlink socket 的标志位

```c
// net/netlink/af_netlink.h, 第 10-18 行
enum {
    NETLINK_F_KERNEL_SOCKET,      /* 内核创建的 socket */
    NETLINK_F_RECV_PKTINFO,       /* 接收 pktinfo 辅助数据 */
    NETLINK_F_BROADCAST_SEND_ERROR, /* 广播发送出错时通知 */
    NETLINK_F_RECV_NO_ENOBUFS,    /* 广播缓冲区满时不报错 */
    NETLINK_F_LISTEN_ALL_NSID,    /* 监听所有 namespace */
    NETLINK_F_CAP_ACK,            /* 压缩 ACK（不回显原消息） */
    NETLINK_F_EXT_ACK,            /* 扩展 ACK 信息 */
    NETLINK_F_STRICT_CHK,         /* 严格属性检查 */
};
```

### 4.4 内核端 socket 创建

内核子系统通过 `netlink_kernel_create()` 创建服务端 socket（`include/linux/netlink.h:60`）：

```c
// include/linux/netlink.h, 第 47-54 行
struct netlink_kernel_cfg {
    unsigned int  groups;                         /* 多播组数量 */
    unsigned int  flags;
    void          (*input)(struct sk_buff *skb);  /* 消息接收回调 */
    int           (*bind)(struct net *net, int group);
    void          (*unbind)(struct net *net, int group);
    void          (*release)(struct sock *sk, unsigned long *groups);
};
```

以 rtnetlink 为例（`net/core/rtnetlink.c:7032`）：

```c
static int __net_init rtnetlink_net_init(struct net *net)
{
    struct sock *sk;
    struct netlink_kernel_cfg cfg = {
        .groups = RTNLGRP_MAX,
        .input  = rtnetlink_rcv,      /* 消息处理入口 */
        .flags  = NL_CFG_F_NONROOT_RECV,
        .bind   = rtnetlink_bind,
    };

    sk = netlink_kernel_create(net, NETLINK_ROUTE, &cfg);
    if (!sk)
        return -ENOMEM;
    net->rtnl = sk;      /* 保存到 net namespace */
    return 0;
}
```

`__netlink_kernel_create()`（`net/netlink/af_netlink.c:2000`）的核心逻辑：

```
1. sock_create_lite(PF_NETLINK, SOCK_DGRAM, unit, &sock)
2. __netlink_create(net, sock, unit, kern=1)
3. 设置 nlk->netlink_rcv = cfg->input
4. netlink_insert(sk, portid=0)  <-- 内核端 portid 固定为 0
5. set_bit(NETLINK_F_KERNEL_SOCKET, &nlk->flags)
6. 注册到 nl_table[unit]
```

### 4.5 初始化流程

```c
// net/netlink/af_netlink.c, 第 2914-2953 行
static int __init netlink_proto_init(void)
{
    /* 1. 注册 NETLINK proto */
    proto_register(&netlink_proto, 0);

    /* 2. 分配 nl_table[MAX_LINKS] 数组 */
    nl_table = kzalloc_objs(*nl_table, MAX_LINKS);

    /* 3. 为每个槽位初始化 rhashtable */
    for (i = 0; i < MAX_LINKS; i++)
        rhashtable_init(&nl_table[i].hash, &netlink_rhashtable_params);

    /* 4. 注册 AF_NETLINK socket 地址族 */
    sock_register(&netlink_family_ops);

    /* 5. 初始化 rtnetlink（NETLINK_ROUTE） */
    rtnetlink_init();
}
core_initcall(netlink_proto_init);
```

---

## 5. 消息发送与接收流程

### 5.1 用户态发送：netlink_sendmsg

`netlink_sendmsg()`（`net/netlink/af_netlink.c:1812`）处理用户态 `sendmsg()` 系统调用：

```
用户态 sendmsg()
    |
    v
netlink_sendmsg()
    |-- 解析 sockaddr_nl（目标 portid + 多播组）
    |-- 若未 bind，则调用 netlink_autobind()（使用 PID 作为 portid）
    |-- netlink_alloc_large_skb() 分配 skb
    |-- 填充 NETLINK_CB(skb)（portid, dst_group, creds）
    |-- memcpy_from_msg() 从用户态拷贝消息数据
    |-- security_netlink_send() LSM 安全检查
    |
    +-- 若目标是多播组（dst_group != 0）:
    |       netlink_broadcast(sk, skb, dst_portid, dst_group, GFP_KERNEL)
    |
    +-- 单播发送:
            netlink_unicast(sk, skb, dst_portid, nonblock)
```

### 5.2 单播发送：netlink_unicast

```c
// net/netlink/af_netlink.c, 第 1327-1361 行
int netlink_unicast(struct sock *ssk, struct sk_buff *skb,
                    u32 portid, int nonblock)
{
    struct sock *sk;
    // ...
retry:
    sk = netlink_getsockbyportid(ssk, portid);  /* 从 rhashtable 查找目标 */
    if (IS_ERR(sk)) { kfree_skb(skb); return PTR_ERR(sk); }

    if (netlink_is_kernel(sk))
        return netlink_unicast_kernel(sk, skb, ssk);  /* 内核端接收 */

    if (sk_filter(sk, skb)) { ... }  /* BPF socket filter */

    err = netlink_attachskb(sk, skb, &timeo, ssk);  /* 流量控制 */
    if (err == 1) goto retry;  /* 等待后重试 */

    return netlink_sendskb(sk, skb);  /* 入队并唤醒接收方 */
}
```

**内核端接收路径**（`net/netlink/af_netlink.c:1305`）：直接调用 `nlk->netlink_rcv(skb)`，跳过 socket 队列，零拷贝传递到子系统处理函数。

### 5.3 广播发送：netlink_broadcast

```c
// net/netlink/af_netlink.c, 第 1502-1560 行
int netlink_broadcast_filtered(struct sock *ssk, struct sk_buff *skb,
                               u32 portid, u32 group, gfp_t allocation,
                               netlink_filter_fn filter, void *filter_data)
{
    struct netlink_broadcast_data info = { ... };

    netlink_lock_table();
    /* 遍历该协议族的所有多播订阅者 */
    sk_for_each_bound(sk, &nl_table[ssk->sk_protocol].mc_list)
        do_one_broadcast(sk, &info);
    netlink_unlock_table();

    /* 返回 -ENOBUFS（有接收方拒绝）或 -ESRCH（无接收方） */
}
```

`do_one_broadcast()` 为每个匹配的订阅者克隆 skb 并调用 `netlink_broadcast_deliver()`。

### 5.4 Dump 机制（分批获取大量数据）

当用户态发送带 `NLM_F_DUMP` 的 GET 请求时，内核可能需要分多次返回大量数据（如所有路由表条目）。Dump 机制通过 `netlink_callback` 维护迭代状态：

```c
// include/linux/netlink.h, 第 281-305 行
struct netlink_callback {
    struct sk_buff          *skb;
    const struct nlmsghdr   *nlh;
    int (*dump)(struct sk_buff *skb, struct netlink_callback *cb);
    int (*done)(struct netlink_callback *cb);
    void                    *data;
    struct module           *module;
    struct netlink_ext_ack  *extack;
    u32                     min_dump_alloc;
    unsigned int            prev_seq, seq;
    union {
        u8   ctx[NETLINK_CTX_SIZE];  /* 48 字节迭代器上下文 */
        long args[6];
    };
};
```

Dump 流程：

```
用户态: recvmsg() (循环调用直到 NLMSG_DONE)
            |
            v
        netlink_recvmsg()
            |
            +--> 检测 nlk->cb_running
            |         |
            |         v
            |    netlink_dump(sk)
            |         |
            |         v
            |    cb->dump(skb, cb)   <-- 子系统填充 skb
            |         |
            |         +-- 填满则返回，下次继续
            |         +-- 数据耗尽返回 NLMSG_DONE
            v
        copy_to_user(skb->data)
```

### 5.5 完整消息路径图

```
用户态进程                     内核态
    |                            |
    | socket(AF_NETLINK, ...)    |
    |--------------------------->| netlink_create()
    |                            |   nlk_sk() 初始化
    |                            |
    | bind(sockaddr_nl)          |
    |--------------------------->| netlink_bind()
    |                            |   portid = nl_pid (或自动分配)
    |                            |   订阅多播组 (nl_groups)
    |                            |
    | sendmsg(nlmsghdr+payload)  |
    |--------------------------->| netlink_sendmsg()
    |                            |   alloc_skb + copy_from_user
    |                            |   netlink_unicast()
    |                            |     --> netlink_unicast_kernel()
    |                            |         --> nlk->netlink_rcv(skb)
    |                            |             --> rtnetlink_rcv()
    |                            |                 --> rtnl_newlink() 等
    |                            |
    | recvmsg(buf, len)          |
    |<---------------------------| netlink_unicast(portid=用户PID)
    |   nlmsghdr (响应)          |   或 netlink_broadcast()
    |                            |
```

---

## 6. rtnetlink（路由 Netlink）

rtnetlink 是 `NETLINK_ROUTE` 协议族的实现，是 Linux 网络配置的核心接口，负责管理网络接口、路由表、邻居表（ARP）等。

### 6.1 消息类型体系

rtnetlink 消息类型定义在 `include/uapi/linux/rtnetlink.h`，从 `RTM_BASE=16` 开始，每 4 个为一组（NEW/DEL/GET/SET）：

```c
// include/uapi/linux/rtnetlink.h, 第 24-207 行

RTM_NEWLINK  = 16  |
RTM_DELLINK  = 17  |-- 网络接口管理
RTM_GETLINK  = 18  |
RTM_SETLINK  = 19  |

RTM_NEWADDR  = 20  |
RTM_DELADDR  = 21  |-- IP 地址管理
RTM_GETADDR  = 22  |

RTM_NEWROUTE = 24  |
RTM_DELROUTE = 25  |-- 路由表管理
RTM_GETROUTE = 26  |

RTM_NEWNEIGH = 28  |
RTM_DELNEIGH = 29  |-- 邻居表（ARP）管理
RTM_GETNEIGH = 30  |

RTM_NEWRULE  = 32  |-- 策略路由规则
RTM_NEWQDISC = 36  |-- 流量控制
RTM_NEWTCLASS= 40  |
RTM_NEWTFILTER=44  |

RTM_NEWNEXTHOP=104 |-- NextHop 对象（多路径路由）
...
```

### 6.2 消息处理注册机制

rtnetlink 通过二维表 `rtnl_msg_handlers` 注册处理函数：

```c
// net/core/rtnetlink.c, 第 357 行
static struct rtnl_link __rcu *__rcu *rtnl_msg_handlers[RTNL_FAMILY_MAX + 1];
```

这是一个 **协议族 x 消息类型** 的二维分发表。注册函数（`net/core/rtnetlink.c:387`）：

```c
static int rtnl_register_internal(struct module *owner,
                                  int protocol, int msgtype,
                                  rtnl_doit_func doit,
                                  rtnl_dumpit_func dumpit,
                                  unsigned int flags)
```

启动时注册的核心处理器（`net/core/rtnetlink.c:7060`）：

```c
static const struct rtnl_msg_handler rtnetlink_rtnl_msg_handlers[] = {
    {.msgtype = RTM_NEWLINK, .doit = rtnl_newlink, ...},
    {.msgtype = RTM_DELLINK, .doit = rtnl_dellink, ...},
    {.msgtype = RTM_GETLINK, .doit = rtnl_getlink,
                             .dumpit = rtnl_dump_ifinfo, ...},
    {.msgtype = RTM_SETLINK, .doit = rtnl_setlink, ...},
    {.msgtype = RTM_GETADDR, .dumpit = rtnl_dump_all},
    {.msgtype = RTM_GETROUTE,.dumpit = rtnl_dump_all},
    ...
};
```

消息分发核心（`net/core/rtnetlink.c:6859`）`rtnetlink_rcv_msg()`：

```
rtnetlink_rcv_msg(skb, nlh, extack)
    |
    +-- 权限检查（非 GET 类操作需要 CAP_NET_ADMIN）
    |
    +-- 是 DUMP 请求？（NLM_F_DUMP）
    |       |
    |       v
    |   link = rtnl_get_link(family, type)
    |   netlink_dump_start(rtnl, skb, nlh, &c)
    |
    +-- 是普通操作？
            |
            v
        link = rtnl_get_link(family, type)
        rtnl_lock()
        link->doit(skb, nlh, extack)
        rtnl_unlock()
```

### 6.3 网络接口管理（NEWLINK/DELLINK/GETLINK）

`ifinfomsg` 是接口操作的基础消息体：

```c
// include/uapi/linux/rtnetlink.h, 第 571-577 行
struct ifinfomsg {
    unsigned char  ifi_family;   /* AF_UNSPEC */
    unsigned char  __ifi_pad;
    unsigned short ifi_type;     /* ARPHRD_ETHER 等 */
    int            ifi_index;    /* 网络接口 index */
    unsigned int   ifi_flags;    /* IFF_UP 等设备标志 */
    unsigned int   ifi_change;   /* 标志变化掩码 */
};
```

`ip link` 命令背后的 rtnetlink 调用：

```
ip link show
  --> RTM_GETLINK + NLM_F_DUMP
  --> rtnl_dump_ifinfo()
        --> rtnl_fill_ifinfo() 为每个接口构造 RTM_NEWLINK 消息
        --> nlmsg_multipart_reply()
  <-- 多条 RTM_NEWLINK 消息 + NLMSG_DONE

ip link add veth0 type veth peer name veth1
  --> RTM_NEWLINK + NLM_F_CREATE
      ifinfomsg + IFLA_IFNAME + IFLA_LINKINFO{IFLA_INFO_KIND="veth", ...}
  --> rtnl_newlink()
        --> rtnl_link_ops_get("veth")
        --> ops->newlink(net, dev, tb, data, extack)
  <-- RTM_NEWLINK 通知（广播到 RTNLGRP_LINK 组）

ip link set eth0 up
  --> RTM_NEWLINK + IFF_UP (ifi_flags) + IFF_UP (ifi_change)
  --> rtnl_setlink() -> dev_change_flags()
```

### 6.4 路由表操作（NEWROUTE/DELROUTE）

`rtmsg` 是路由操作的基础消息体：

```c
// include/uapi/linux/rtnetlink.h, 第 245-260 行
struct rtmsg {
    unsigned char rtm_family;    /* 地址族（AF_INET/AF_INET6）*/
    unsigned char rtm_dst_len;   /* 目标地址前缀长度 */
    unsigned char rtm_src_len;   /* 源地址前缀长度 */
    unsigned char rtm_tos;       /* TOS */
    unsigned char rtm_table;     /* 路由表 ID */
    unsigned char rtm_protocol;  /* 路由协议（RTPROT_STATIC 等）*/
    unsigned char rtm_scope;     /* 路由范围（RT_SCOPE_UNIVERSE 等）*/
    unsigned char rtm_type;      /* 路由类型（RTN_UNICAST 等）*/
    unsigned int  rtm_flags;
};
```

`ip route` 命令对应的 Netlink 操作：

```
ip route add 192.168.1.0/24 via 10.0.0.1 dev eth0
  --> RTM_NEWROUTE + NLM_F_CREATE
      rtmsg{family=AF_INET, dst_len=24, type=RTN_UNICAST, ...}
      + RTA_DST(192.168.1.0)
      + RTA_GATEWAY(10.0.0.1)
      + RTA_OIF(eth0的index)
  --> inet_rtm_newroute()

ip route show
  --> RTM_GETROUTE + NLM_F_DUMP
  --> inet_dump_fib() (IPv4) 或 inet6_dump_fib() (IPv6)
  <-- 多条 RTM_NEWROUTE 消息
```

### 6.5 邻居表（ARP）管理

`ndmsg` 是邻居表条目的消息体，通过 `RTM_NEWNEIGH/DELNEIGH/GETNEIGH` 操作：

```
ip neigh show
  --> RTM_GETNEIGH + NLM_F_DUMP
  --> neigh_dump_info()
  <-- 多条 RTM_NEWNEIGH 消息
      ndmsg{family=AF_INET, ifindex=2, state=NUD_REACHABLE}
      + NDA_DST(192.168.1.100)
      + NDA_LLADDR(aa:bb:cc:dd:ee:ff)

ip neigh add 192.168.1.100 lladdr aa:bb:cc:dd:ee:ff dev eth0
  --> RTM_NEWNEIGH + NLM_F_CREATE
```

### 6.6 rtnl_link_ops：虚拟设备类型扩展

内核通过 `rtnl_link_ops` 支持各类虚拟网络设备（veth、vlan、vxlan、bridge 等）：

```c
// net/core/rtnetlink.c, 第 597-634 行
int rtnl_link_register(struct rtnl_link_ops *ops)
```

各驱动实现 `ops->newlink/changelink/dellink/fill_info` 等回调，由 `rtnl_newlink()` 统一调用。

---

## 7. Generic Netlink（genl）

Generic Netlink 是构建于 `NETLINK_GENERIC` 之上的**多路复用框架**。由于 `MAX_LINKS = 32` 限制了协议族总数，genl 通过"族名"动态分配 family ID，允许任意数量的子系统复用同一个 Netlink 协议号。

### 7.1 架构层次

```
用户态 (genl_ctrl 查询)
    |
    | socket(AF_NETLINK, SOCK_RAW, NETLINK_GENERIC)
    | --> 发送 CTRL_CMD_GETFAMILY 查询 family ID
    |
    v
+-----------------------+
|   NETLINK_GENERIC     |  <-- 唯一的 Netlink 协议族入口
+-----------------------+
    |
    | genl_rcv() 分发
    |
    +------+-------+-------+--------+
    |      |       |       |        |
  ethtool nl80211 taskstats devlink ...
  (family) (family) (family) (family)
```

### 7.2 genl_family：族描述符

```c
// include/net/genetlink.h, 第 78-116 行
struct genl_family {
    unsigned int     hdrsize;    /* 自定义头部长度 */
    char             name[GENL_NAMSIZ]; /* 族名（用户态通过名字查询 ID） */
    unsigned int     version;    /* 协议版本 */
    unsigned int     maxattr;    /* 最大属性类型 ID */
    u8               netnsok:1;  /* 是否支持 netns */
    u8               parallel_ops:1; /* 是否允许并行处理 */
    const struct nla_policy  *policy;  /* 属性验证策略 */
    int (*pre_doit)(const struct genl_split_ops *ops,
                    struct sk_buff *skb, struct genl_info *info);
    void (*post_doit)(...);
    const struct genl_ops       *ops;       /* 操作表（old style）*/
    const struct genl_small_ops *small_ops; /* 精简操作表 */
    const struct genl_split_ops *split_ops; /* do/dump 分离操作表 */
    const struct genl_multicast_group *mcgrps; /* 多播组列表 */
    /* 私有字段（内核填充） */
    int             id;           /* 动态分配的 family ID */
    unsigned int    mcgrp_offset; /* 全局多播组偏移 */
};
```

### 7.3 genl_ops：操作描述符

```c
// include/net/genetlink.h, 第 213-226 行
struct genl_ops {
    int  (*doit)(struct sk_buff *skb, struct genl_info *info);  /* 单次操作 */
    int  (*start)(struct netlink_callback *cb);      /* dump 开始 */
    int  (*dumpit)(struct sk_buff *skb, struct netlink_callback *cb);
    int  (*done)(struct netlink_callback *cb);
    const struct nla_policy *policy; /* 操作级属性策略（优先于 family 级）*/
    unsigned int  maxattr;
    u8            cmd;            /* 命令 ID */
    u8            internal_flags;
    u8            flags;          /* GENL_ADMIN_PERM 等权限标志 */
    u8            validate;       /* GENL_DONT_VALIDATE_* */
};
```

### 7.4 genl_info：操作上下文

```c
// include/net/genetlink.h, 第 131-144 行
struct genl_info {
    u32                     snd_seq;      /* 发送方序列号 */
    u32                     snd_portid;   /* 发送方 portid */
    const struct genl_family *family;
    const struct nlmsghdr   *nlhdr;
    struct genlmsghdr       *genlhdr;     /* genl 消息头 */
    struct nlattr           **attrs;      /* 解析后的属性数组 */
    possible_net_t          _net;
    union {
        u8   ctx[NETLINK_CTX_SIZE];
        void *user_ptr[2];
    };
    struct netlink_ext_ack  *extack;
};
```

### 7.5 属性策略验证 nla_policy

genl 的核心安全机制是在调用 `doit` 之前对所有 TLV 属性进行严格验证：

```c
// include/net/netlink.h
struct nla_policy {
    u8   type;          /* NLA_U8/NLA_U32/NLA_STRING/NLA_NESTED 等 */
    u8   validation_type; /* NLA_VALIDATE_RANGE/MASK/FUNCTION 等 */
    u16  len;           /* 最大/最小长度（类型相关） */
    union {
        const u32        bitfield32_valid;
        const u32        mask;
        const char       *reject_message;
        const struct nla_policy *nested_policy;
        struct netlink_range_validation *range;
        /* ... */
    };
};
```

典型用法（以 nl80211 为例）：

```c
static const struct nla_policy nl80211_policy[NUM_NL80211_ATTR] = {
    [NL80211_ATTR_IFINDEX]  = { .type = NLA_U32 },
    [NL80211_ATTR_IFNAME]   = { .type = NLA_NUL_STRING, .len = IFNAMSIZ-1 },
    [NL80211_ATTR_SSID]     = { .type = NLA_BINARY,
                                 .len = IEEE80211_MAX_SSID_LEN },
    [NL80211_ATTR_WIPHY]    = { .type = NLA_U32 },
    ...
};
```

genl 在 `genl_family_rcv_msg_attrs_parse()` 中调用 `__nlmsg_parse()` 验证所有属性，验证失败直接返回 `-EINVAL` 并填充 extack 错误信息。

### 7.6 Family 注册流程

```c
// net/netlink/genetlink.c, 第 780-845 行
int genl_register_family(struct genl_family *family)
{
    // 1. genl_validate_ops() 验证 ops 定义合法性
    // 2. 通过 IDR (genl_fam_idr) 分配唯一 family ID
    //    (GENL_START_ALLOC=17 到 GENL_MAX_ID=1023 动态分配)
    // 3. 为每个多播组在全局位图中分配唯一编号
    // 4. 发送 CTRL_CMD_NEWFAMILY 通知（广播给已订阅的用户态程序）
}
```

### 7.7 消息处理流程

```
用户态 sendmsg(NETLINK_GENERIC)
    |
    v
genl_rcv()  [net/netlink/genetlink.c]
    |
    v
netlink_rcv_skb() -> genl_rcv_msg()
    |
    +-- 根据 nlmsg_type (family ID) 查找 genl_family
    |   genl_family_find_byid(nlh->nlmsg_type)
    |
    +-- 根据 genlhdr->cmd 查找操作
    |   genl_get_cmd(cmd, flags, family, &op)
    |
    +-- 权限检查（GENL_ADMIN_PERM 需要 CAP_NET_ADMIN）
    |
    +-- 属性解析与验证
    |   genl_family_rcv_msg_attrs_parse()
    |
    +-- 若是 DUMP 请求:
    |   genl_family_rcv_msg_dumpit()
    |       --> __netlink_dump_start()
    |
    +-- 若是 DO 请求:
        genl_family_rcv_msg_doit()
            --> ops->pre_doit() (可选)
            --> ops->doit(skb, &info)
            --> ops->post_doit() (可选)
```

### 7.8 Generic Netlink 消息格式

在 `nlmsghdr` 之后紧跟 `genlmsghdr`，再跟可选的用户自定义头，最后是 TLV 属性：

```
+------------------+
|   nlmsghdr       |  16 bytes  (nlmsg_type = family->id)
+------------------+
|   genlmsghdr     |   4 bytes  (cmd, version, reserved)
+------------------+
|  user hdr(可选)  |  hdrsize bytes
+------------------+
|  TLV attributes  |  nlattr...
+------------------+
```

`genlmsghdr` 定义（`include/uapi/linux/genetlink.h`）：

```c
struct genlmsghdr {
    __u8  cmd;       /* 命令 ID */
    __u8  version;   /* 版本号 */
    __u16 reserved;  /* 必须为 0 */
};
```

### 7.9 主要用户

| 族名          | 功能                  | 用户态工具           |
|---------------|-----------------------|----------------------|
| `nl80211`     | 无线网络管理           | `wpa_supplicant`, `iw` |
| `ethtool`     | 网卡参数配置           | `ethtool`            |
| `devlink`     | 设备/固件管理          | `devlink`            |
| `TASKSTATS`   | 进程/任务统计          | `cgroupstats`        |
| `NLBL_MGMT`   | NetLabel 管理          | `netlabelctl`        |
| `ovs_datapath`| Open vSwitch 内核数据面| `ovs-dpctl`          |

---

## 8. nl80211 与无线网络管理

### 8.1 架构层次

nl80211 是无线网络配置的 Generic Netlink 族，位于 cfg80211 抽象层之上：

```
wpa_supplicant / iw / hostapd (用户态)
        |
        | NETLINK_GENERIC (nl80211 family)
        |
        v
+-------------------+
|      nl80211      |  net/wireless/nl80211.c
+-------------------+
        |
        v
+-------------------+
|     cfg80211      |  net/wireless/core.c (无线配置抽象层)
+-------------------+
        |
        v
+-------------------+
|  mac80211 / driver|  具体硬件驱动
+-------------------+
```

### 8.2 nl80211_fam 定义

```c
// net/wireless/nl80211.c, 第 19165-19183 行
static struct genl_family nl80211_fam __ro_after_init = {
    .name    = NL80211_GENL_NAME,    /* "nl80211" */
    .hdrsize = 0,
    .version = 1,
    .maxattr = NL80211_ATTR_MAX,
    .policy  = nl80211_policy,
    .netnsok = true,
    .pre_doit    = nl80211_pre_doit,  /* 获取 wiphy/wdev/netdev 引用 */
    .post_doit   = nl80211_post_doit, /* 释放引用 */
    .ops         = nl80211_ops,
    .small_ops   = nl80211_small_ops,
    .resv_start_op = NL80211_CMD_REMOVE_LINK_STA + 1,
    .mcgrps  = nl80211_mcgrps,
    .n_mcgrps = ARRAY_SIZE(nl80211_mcgrps),
    .parallel_ops = true,             /* 允许多线程并发处理 */
};
```

### 8.3 多播组

```c
// net/wireless/nl80211.c, 第 42-51 行
enum nl80211_multicast_groups {
    NL80211_MCGRP_CONFIG,     /* "config"     -- 接口/BSS 配置变化 */
    NL80211_MCGRP_SCAN,       /* "scan"       -- 扫描结果 */
    NL80211_MCGRP_REGULATORY, /* "regulatory" -- 监管域变化 */
    NL80211_MCGRP_MLME,       /* "mlme"       -- 关联/认证事件 */
    NL80211_MCGRP_VENDOR,     /* "vendor"     -- 厂商事件 */
    NL80211_MCGRP_NAN,        /* "nan"        -- NAN 事件 */
};
```

### 8.4 wpa_supplicant 通信流程

```
wpa_supplicant 启动
    |
    +-- socket(AF_NETLINK, SOCK_RAW, NETLINK_GENERIC)
    +-- genl_ctrl_resolve() 查询 "nl80211" 的 family ID
    +-- 订阅 NL80211_MCGRP_MLME, NL80211_MCGRP_SCAN 等多播组
    |
    v
扫描流程:
    wpa_supplicant
        --> NL80211_CMD_TRIGGER_SCAN (doit)
            cfg80211_scan() -> driver->hw_scan()
        <-- NL80211_CMD_SCAN_RESULTS (多播到 scan 组)
        --> NL80211_CMD_GET_SCAN (dumpit, 获取扫描结果)

关联流程:
    wpa_supplicant
        --> NL80211_CMD_AUTHENTICATE
        <-- NL80211_CMD_AUTHENTICATE (MLME 事件)
        --> NL80211_CMD_ASSOCIATE
        <-- NL80211_CMD_ASSOCIATE (MLME 事件)
        --> NL80211_CMD_CONNECT (4-way handshake)
        <-- NL80211_CMD_CONNECT (成功通知)
```

### 8.5 pre_doit / post_doit 钩子

nl80211 利用 `pre_doit` 钩子在每次命令处理前自动完成设备查找和引用：

```c
// net/wireless/nl80211.c (pre_doit 逻辑示意)
static int nl80211_pre_doit(const struct genl_split_ops *ops,
                            struct sk_buff *skb, struct genl_info *info)
{
    // 根据 NL80211_ATTR_IFINDEX 查找 net_device
    // 根据 NL80211_ATTR_WIPHY 查找 wiphy
    // 锁定 wiphy_lock() 或 rtnl_lock()
    // 将引用存入 info->user_ptr[]
}
```

这避免了每个命令处理函数重复编写设备查找代码。

---

## 9. Netlink 多播

### 9.1 多播组机制

Netlink 多播允许内核**主动推送事件**到已订阅的用户态进程，无需轮询。

订阅方式（用户态）：

```c
struct sockaddr_nl sa = {
    .nl_family = AF_NETLINK,
    .nl_groups = RTMGRP_LINK | RTMGRP_IPV4_ROUTE, /* 订阅的组位图 */
};
bind(fd, (struct sockaddr *)&sa, sizeof(sa));

/* 或通过 setsockopt 动态订阅 */
setsockopt(fd, SOL_NETLINK, NETLINK_ADD_MEMBERSHIP, &group, sizeof(group));
```

`netlink_bind()` 处理多播订阅（`net/netlink/af_netlink.c:969`），将 socket 加入 `nl_table[proto].mc_list`。

### 9.2 内核事件通知路径

以网络接口状态变化为例：

```
网络设备状态变化
    |
    v
netdev_notifier (NETDEV_CHANGE 等事件)
    |
    v
rtnetlink_event()       [net/core/rtnetlink.c, 第 7000 行]
    |
    v
rtmsg_ifinfo_event()
    |
    v
rtmsg_ifinfo_build_msg() --> 构造 RTM_NEWLINK 消息 skb
    |
    v
rtnl_notify(skb, net, 0, RTNLGRP_LINK, NULL, GFP_ATOMIC)
    |
    v
netlink_broadcast(net->rtnl, skb, portid=0, group=RTNLGRP_LINK, ...)
    |
    v
do_one_broadcast(sk, &info)  -- 对每个订阅了该组的 socket
    |
    v
netlink_broadcast_deliver(sk, skb_clone)
```

### 9.3 RTNETLINK 多播组

```c
// include/uapi/linux/rtnetlink.h
enum rtnetlink_groups {
    RTNLGRP_LINK,         /* 接口状态变化 */
    RTNLGRP_NOTIFY,       /* 路由通知 */
    RTNLGRP_NEIGH,        /* 邻居表变化 */
    RTNLGRP_TC,           /* 流量控制 */
    RTNLGRP_IPV4_IFADDR,  /* IPv4 地址变化 */
    RTNLGRP_IPV4_MROUTE,  /* IPv4 多播路由 */
    RTNLGRP_IPV4_ROUTE,   /* IPv4 路由表变化 */
    RTNLGRP_IPV6_IFADDR,  /* IPv6 地址变化 */
    RTNLGRP_IPV6_ROUTE,   /* IPv6 路由变化 */
    ...
};
```

### 9.4 uevent：kobject 事件通知

`NETLINK_KOBJECT_UEVENT`（协议号 15）用于内核向 udev 发送设备热插拔事件：

```
设备热插拔
    |
    v
kobject_uevent(kobj, action)    [lib/kobject_uevent.c]
    |
    v
netlink_broadcast(uevent_sock, skb, 0, 1, GFP_KERNEL)
    |
    v
udevd 进程接收 --> 执行 udev 规则 --> 创建 /dev 节点
```

uevent 消息格式为以 `\0` 分隔的 `KEY=VALUE` 字符串，例如：

```
ACTION=add\0
DEVPATH=/devices/pci0000:00/0000:00:1d.0/usb2/...\0
SUBSYSTEM=usb\0
...
```

---

## 10. libnl：用户态 Netlink 库封装

libnl 是用户态 Netlink 编程的标准库，提供高级抽象屏蔽底层复杂性。

### 10.1 库组成

```
libnl-3         -- 核心库：socket 管理、消息收发、属性操作
libnl-route-3   -- rtnetlink 封装：接口/路由/邻居/地址操作
libnl-genl-3    -- Generic Netlink 封装：族查询、消息构造
libnl-nf-3      -- Netfilter Netlink 封装
```

### 10.2 核心 API 对照

| 内核操作                  | libnl API                              |
|---------------------------|----------------------------------------|
| `socket(AF_NETLINK, ...)` | `nl_socket_alloc()`                    |
| `bind()`                  | `nl_connect(sock, NETLINK_ROUTE)`      |
| `sendmsg(nlmsghdr)`       | `nl_send_auto(sock, msg)`              |
| `recvmsg()`               | `nl_recvmsgs_default(sock)`            |
| `nla_put_u32()`           | `nla_put_u32(msg, type, val)`          |
| `nla_get_u32()`           | `nla_get_u32(attr)`                    |
| `nla_nest_start()`        | `nla_nest_start(msg, type)`            |

### 10.3 libnl 使用示例（获取接口列表）

```c
struct nl_sock *sock = nl_socket_alloc();
nl_connect(sock, NETLINK_ROUTE);

struct nl_cache *cache;
rtnl_link_alloc_cache(sock, AF_UNSPEC, &cache);  /* RTM_GETLINK + DUMP */

struct rtnl_link *link = (struct rtnl_link *)nl_cache_get_first(cache);
while (link) {
    printf("%s\n", rtnl_link_get_name(link));
    link = (struct rtnl_link *)nl_cache_get_next((struct nl_object *)link);
}

nl_cache_free(cache);
nl_socket_free(sock);
```

### 10.4 Generic Netlink 用户态流程

```
1. nl_socket_alloc()
2. genl_connect(sock)          -- socket(AF_NETLINK, SOCK_RAW, NETLINK_GENERIC)
3. genl_ctrl_resolve(sock, "nl80211")  -- 发送 CTRL_CMD_GETFAMILY 查询 family ID
4. 构造命令消息（genlmsg_put + nla_put_*）
5. nl_send_auto(sock, msg)
6. nl_recvmsgs_default(sock)   -- 接收响应，回调 valid_cb
```

---

## 11. `net/netlink/` 目录主要文件一览

```
net/netlink/
    |
    +-- af_netlink.c    (2953 行) -- Netlink 核心实现
    |       socket 创建/销毁、bind/connect/sendmsg/recvmsg
    |       netlink_unicast / netlink_broadcast
    |       nl_table 管理、多播机制
    |       netlink_dump（分批 dump 机制）
    |       nlmon tap 支持（nlmon 接口抓包）
    |
    +-- af_netlink.h    -- 内核私有结构定义
    |       struct netlink_sock
    |       struct netlink_table
    |       nlk_sk() 内联函数
    |
    +-- genetlink.c     (1996 行) -- Generic Netlink 框架
    |       genl_register_family / genl_unregister_family
    |       genl_rcv / genl_family_rcv_msg
    |       genl_start / genl_dumpit / genl_done
    |       genlmsg_put / genl_notify
    |       genl_ctrl（内置控制族，处理 CTRL_CMD_GETFAMILY）
    |
    +-- genetlink.h     -- genl 内部接口声明
    |
    +-- policy.c        -- 属性策略 dump（NLMSGERR_ATTR_POLICY）
    |       netlink_policy_dump_write_attr
    |
    +-- diag.c          -- Netlink socket 诊断
            NETLINK_SOCK_DIAG 支持（ss -f netlink 使用）
```

---

## 12. 调试工具

### 12.1 ss -f netlink：查看 Netlink socket

```bash
$ ss -f netlink -ap
Netlink  State    Recv-Q Send-Q  Pid    Groups   Rmem   Wmem   Inode
UNCONN   0        0      udevd/389  00000001   0      0     ...
UNCONN   0        0      systemd/1  fffffffd   0      0     ...
```

- `Groups`：已订阅的多播组掩码（十六进制）
- `Pid`：socket 所有者进程 PID
- 数据由 `net/netlink/diag.c` 通过 `NETLINK_SOCK_DIAG` 提供

### 12.2 strace ip：观察 ip 命令的 Netlink 调用

```bash
$ strace -e trace=network ip link show 2>&1 | grep -E "socket|bind|sendmsg|recvmsg"
socket(AF_NETLINK, SOCK_RAW|SOCK_CLOEXEC, NETLINK_ROUTE) = 3
bind(3, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=0}, 12) = 0
sendmsg(3, {msg_name={sa_family=AF_NETLINK, nl_pid=0, nl_groups=0},
    msg_namelen=12, msg_iov=[{iov_base={nlmsg_len=40, nlmsg_type=RTM_GETLINK,
    nlmsg_flags=NLM_F_REQUEST|NLM_F_DUMP, ...}, iov_len=40}], ...}, 0) = 40
recvmsg(3, ...) = 1836   # 返回多条 RTM_NEWLINK 消息
recvmsg(3, ...) = 20     # NLMSG_DONE
```

### 12.3 nlmon：抓取所有 Netlink 流量

nlmon 是 Linux 内置的 Netlink 监控接口，可用 tcpdump/Wireshark 抓包：

```bash
# 创建 nlmon 接口
$ ip link add nlmon0 type nlmon
$ ip link set nlmon0 up

# 用 tcpdump 抓 Netlink 包（需要支持 DLT_NETLINK 的版本）
$ tcpdump -i nlmon0 -w netlink.pcap

# 用 Wireshark 分析（可解析 nlmsghdr + rtnetlink/genl 协议）
$ wireshark netlink.pcap
```

nlmon 的内核实现位于 `net/netlink/af_netlink.c`，通过 `netlink_add_tap()` / `netlink_deliver_tap()` 机制（第 192-341 行）钩入消息发送路径，对白名单协议族（ROUTE/GENERIC/NETFILTER 等）的每条消息生成 tap 副本。

### 12.4 /proc/net/netlink：查看 Netlink socket 状态

```bash
$ cat /proc/net/netlink
sk               Eth Pid    Groups   Rmem     Wmem     Dump  Locks    Drops    Inode
0000000000000000 0   0      00000000 0        0        0     2        0        ...
0000000000000000 0   389    00000001 0        0        0     2        0        ...
```

### 12.5 内核追踪：trace_netlink_extack

内核通过 tracepoint 暴露 Netlink 扩展 ACK 错误信息（`net/netlink/af_netlink.c:154`）：

```bash
# 开启 netlink extack 追踪
$ echo 1 > /sys/kernel/debug/tracing/events/netlink/netlink_extack/enable
$ cat /sys/kernel/debug/tracing/trace_pipe
# 输出包含内核返回的详细错误描述字符串
```

---

## 13. Netlink Dump 机制深度解析

### 13.1 Dump 的设计动机

当内核需要向用户态返回大量数据时（例如遍历整个路由表、所有网络接口等），无法在单个 `recvmsg()` 调用中传输全部数据。Dump 机制通过以下方式解决这个问题：

1. 将迭代器状态保存在 `netlink_callback.ctx`（48 字节）中
2. 每次调用 `dump` 回调尽量填满分配的 skb
3. 用户态循环调用 `recvmsg()` 直到收到 `NLMSG_DONE`

### 13.2 __netlink_dump_start 详细流程

```c
// net/netlink/af_netlink.c, 第 2386-2461 行
int __netlink_dump_start(struct sock *ssk, struct sk_buff *skb,
                         const struct nlmsghdr *nlh,
                         struct netlink_dump_control *control)
```

该函数的执行步骤：

```
1. 通过 NETLINK_CB(skb).portid 找到请求方的 sock
2. 加锁 nlk->nl_cb_mutex
3. 检查 nlk->cb_running（同一 socket 不允许并发 dump）
4. 初始化 netlink_callback:
   cb->dump    = control->dump       -- 迭代函数
   cb->done    = control->done       -- 完成回调
   cb->data    = control->data       -- 私有上下文
   cb->skb     = skb (增加引用计数)
   cb->strict_check = nlk_test_bit(STRICT_CHK, sender_sk)
5. 调用 control->start(cb) 初始化迭代器
6. WRITE_ONCE(nlk->cb_running, true)
7. 立即调用 netlink_dump(sk, true) 开始第一批数据传输
```

`netlink_dump_control` 结构：

```c
// include/net/netlink.h（内核私有）
struct netlink_dump_control {
    int (*start)(struct netlink_callback *);     /* 初始化迭代器 */
    int (*dump)(struct sk_buff *, struct netlink_callback *);
    int (*done)(struct netlink_callback *);
    void *data;
    struct module *module;
    u32 min_dump_alloc;    /* 每次 skb 最小分配大小 */
    u16 flags;
    struct netlink_ext_ack *extack;
};
```

### 13.3 netlink_dump 内部实现

`netlink_dump()`（`net/netlink/af_netlink.c:2253`）是实际执行迭代的核心：

```
netlink_dump(sk, lock_taken)
    |
    +-- 确定 skb 大小:
    |     alloc_min_size = max(cb->min_dump_alloc, NLMSG_GOODSIZE)
    |     若 alloc_min_size < nlk->max_recvmsg_len:
    |         尝试分配 max_recvmsg_len 大小（最大 32KiB）
    |
    +-- 流量控制检查:
    |     rmem = atomic_add_return(skb->truesize, &sk->sk_rmem_alloc)
    |     若 rmem >= sk_rcvbuf，丢弃 skb 返回 -ENOBUFS
    |
    +-- 调用 cb->dump(skb, cb):
    |     返回值 > 0：还有数据，skb 已填充，继续下一轮
    |     返回值 = 0：数据耗尽，追加 NLMSG_DONE
    |     返回值 -EMSGSIZE 且 skb.len > 0：skb 满，继续下一轮
    |
    +-- 若数据耗尽:
    |     netlink_dump_done() 写入 NLMSG_DONE 消息
    |     cb->done(cb) 清理迭代器
    |     WRITE_ONCE(nlk->cb_running, false)
    |
    +-- __netlink_sendskb(sk, skb) 放入接收队列
```

### 13.4 Dump 的 skb 尺寸策略

内核注释（`net/netlink/af_netlink.c:2302`）说明了尺寸选择的考量：

- `NLMSG_GOODSIZE`（约 4KiB）：避免高阶内存分配，适合小型 dump
- 尝试 `max_recvmsg_len`（最大 32KiB）：减少系统调用次数
- 分配后用 `skb_reserve()` 裁剪到精确大小，防止 `MSG_TRUNC` 错误

```
用户态 recvmsg 缓冲区大小建议：
  >= 16KiB（对于大型网络配置）
  >= 32KiB（对于系统全量 dump）
```

### 13.5 Dump 的触发时机

除了用户态主动调用 `recvmsg()` 触发外，`netlink_recvmsg()` 中的逻辑（`net/netlink/af_netlink.c:1974`）：

```c
if (READ_ONCE(nlk->cb_running) &&
    atomic_read(&sk->sk_rmem_alloc) < sk->sk_rcvbuf / 2) {
    ret = netlink_dump(sk, false);
    /* 预填充：在 recvmsg 返回时就准备好下一批数据 */
}
```

这个预取机制减少了用户态等待内核计算数据的时间。

### 13.6 Dump 迭代器上下文

`netlink_callback.ctx`（48 字节，即 `NETLINK_CTX_SIZE`）被子系统用来存储迭代状态。以路由表 dump 为例：

```c
/* 路由 dump 迭代器（存储于 cb->ctx 中） */
struct fib_dump_filter {
    u32    tb_id;          /* 当前路由表 ID */
    /* ... 其他过滤条件 */
};

/* 邻居表 dump 迭代器 */
struct neigh_dump_filter {
    int    ifindex;        /* 过滤的接口 */
    /* ... */
};
```

---

## 14. strict_check 模式与策略验证

### 14.1 背景：历史遗留的宽松验证

早期 Netlink 实现对属性验证较为宽松（`NL_VALIDATE_LIBERAL`）：
- 允许消息末尾存在垃圾数据（trailing data）
- 允许未知属性类型
- 允许属性长度超过策略定义的上限

这种宽松性导致了一些安全和兼容性问题。

### 14.2 NETLINK_GET_STRICT_CHK socket 选项

Linux 4.20 引入了 `NETLINK_GET_STRICT_CHK` 选项，允许用户态程序主动开启严格检查：

```c
// net/netlink/af_netlink.c, 第 1707-1708 行
case NETLINK_GET_STRICT_CHK:
    nr = NETLINK_F_STRICT_CHK;
    break;
```

用户态启用方式：

```c
int val = 1;
setsockopt(fd, SOL_NETLINK, NETLINK_GET_STRICT_CHK, &val, sizeof(val));
```

启用后，`nlk->flags` 中的 `NETLINK_F_STRICT_CHK` 位被设置。

### 14.3 严格检查的传播

在 dump 操作中，`__netlink_dump_start()` 将发送方的严格检查标志传递给回调（`net/netlink/af_netlink.c:2427`）：

```c
cb->strict_check = nlk_test_bit(STRICT_CHK, NETLINK_CB(skb).sk);
```

子系统在 dump 回调中可以检查此标志：

```c
// 以 rtnetlink 为例
if (cb->strict_check) {
    /* 严格模式：对属性进行更严格的验证 */
    err = nlmsg_parse_deprecated_strict(cb->nlh, ...);
} else {
    /* 宽松模式：兼容旧版本行为 */
    err = nlmsg_parse_deprecated(cb->nlh, ...);
}
```

`netlink_strict_get_check()` 函数（`net/netlink/af_netlink.c:1382`）提供便捷检查：

```c
bool netlink_strict_get_check(struct sk_buff *skb)
{
    return nlk_test_bit(STRICT_CHK, NETLINK_CB(skb).sk);
}
EXPORT_SYMBOL_GPL(netlink_strict_get_check);
```

### 14.4 验证级别体系

内核在 `include/net/netlink.h:518` 定义了完整的验证级别枚举：

```c
enum netlink_validation {
    NL_VALIDATE_LIBERAL = 0,          /* 完全宽松，兼容旧行为 */
    NL_VALIDATE_TRAILING = BIT(0),    /* 拒绝消息末尾垃圾数据 */
    NL_VALIDATE_MAXTYPE  = BIT(1),    /* 拒绝超出 maxtype 的属性 */
    NL_VALIDATE_UNSPEC   = BIT(2),    /* 拒绝策略中 NLA_UNSPEC 的属性 */
    NL_VALIDATE_STRICT_ATTRS = BIT(3),/* 严格检查属性长度（U8/U16/U32） */
    NL_VALIDATE_NESTED   = BIT(4),    /* 检查 NLA_F_NESTED 标志一致性 */
};

/* 旧式严格：仅检查尾部和最大类型 */
#define NL_VALIDATE_DEPRECATED_STRICT (NL_VALIDATE_TRAILING | \
                                       NL_VALIDATE_MAXTYPE)

/* 完全严格：所有检查都开启 */
#define NL_VALIDATE_STRICT (NL_VALIDATE_TRAILING | \
                            NL_VALIDATE_MAXTYPE   | \
                            NL_VALIDATE_UNSPEC    | \
                            NL_VALIDATE_STRICT_ATTRS | \
                            NL_VALIDATE_NESTED)
```

### 14.5 genl 中的 strict_check 与 validate 标志

genl 操作可以在 `genl_ops.validate` 中指定豁免：

```c
// include/net/genetlink.h, 第 173-177 行
enum genl_validate_flags {
    GENL_DONT_VALIDATE_STRICT      = BIT(0), /* doit 不做严格检查 */
    GENL_DONT_VALIDATE_DUMP        = BIT(1), /* dumpit 不做验证 */
    GENL_DONT_VALIDATE_DUMP_STRICT = BIT(2), /* dumpit 不做严格检查 */
};
```

在 `genl_family_rcv_msg_attrs_parse()` 中（`net/netlink/genetlink.c:930`）：

```c
enum netlink_validation validate = ops->validate & no_strict_flag ?
                                   NL_VALIDATE_LIBERAL :
                                   NL_VALIDATE_STRICT;
```

这允许新旧接口共存：新代码使用严格验证，旧代码设置豁免标志以保持兼容。

### 14.6 strict_check 对用户态的影响

以 `iproute2` 为例，新版本 `ip` 命令会主动开启严格检查：

```
用户态程序启用 NETLINK_GET_STRICT_CHK
    |
    +-- 发送 RTM_GETROUTE + NLM_F_DUMP
    |   附带过滤条件（如只获取某接口的路由）
    |
    v
内核 rtnetlink_rcv_msg()
    |-- 检测 cb->strict_check = true
    |-- 严格解析请求消息中的过滤属性
    |-- 拒绝未知属性（返回 -EINVAL + extack 说明）
    |
    v
返回精确匹配的路由条目（非全量 dump）
```

---

## 15. netlink_ext_ack 扩展错误报告

### 15.1 数据结构定义

`netlink_ext_ack` 是 Linux 4.12 引入的扩展错误报告机制（`include/linux/netlink.h:82`）：

```c
struct netlink_ext_ack {
    const char  *_msg;              /* 错误描述字符串（静态常量） */
    const struct nlattr *bad_attr;  /* 引发错误的属性指针 */
    const struct nla_policy *policy;/* 出错属性对应的策略 */
    const struct nlattr *miss_nest; /* 缺少属性的嵌套容器 */
    u16          miss_type;         /* 缺失的属性类型 */
    u8           cookie[NETLINK_MAX_COOKIE_LEN]; /* 成功时的 cookie */
    u8           cookie_len;
    char         _msg_buf[NETLINK_MAX_FMTMSG_LEN]; /* 格式化消息缓冲区 */
};
```

### 15.2 设置错误信息的宏

内核代码使用以下宏设置 extack（`include/linux/netlink.h:98`）：

```c
/* 设置静态错误字符串 */
NL_SET_ERR_MSG(extack, "Interface does not exist")

/* 设置格式化错误字符串（最多 80 字节） */
NL_SET_ERR_MSG_FMT(extack, "Invalid MTU %u, range [%u, %u]",
                   mtu, dev->min_mtu, dev->max_mtu)

/* 指定出错的属性 */
NL_SET_BAD_ATTR(extack, tb[IFLA_MTU])

/* 指出缺失的必选属性 */
NL_REQ_ATTR_CHECK(extack, NULL, tb, IFLA_IFNAME)
```

### 15.3 错误响应的 TLV 编码

`netlink_ack_tlv_fill()`（`net/netlink/af_netlink.c:2194`）将 extack 中的信息编码为 TLV：

```
NLMSG_ERROR 消息结构（开启 EXT_ACK 后）：
+------------------+
|   nlmsghdr       |  type=NLMSG_ERROR
+------------------+
|   nlmsgerr       |  error=-EINVAL, msg=原始请求头
+------------------+
|  NLMSGERR_ATTR_MSG   | "MTU value out of range"  (字符串)
+------------------+
|  NLMSGERR_ATTR_OFFS  | 偏移量（指向出错的 nlattr）
+------------------+
|  NLMSGERR_ATTR_POLICY| 属性类型的策略信息
+------------------+
|  NLMSGERR_ATTR_MISS_TYPE | 缺失的属性类型 ID
+------------------+
```

### 15.4 EXT_ACK 的激活方式

用户态程序需主动开启（`net/netlink/af_netlink.c:1704`）：

```c
int val = 1;
setsockopt(fd, SOL_NETLINK, NETLINK_EXT_ACK, &val, sizeof(val));
```

内核在 `netlink_ack_tlv_len()` 中检查（`net/netlink/af_netlink.c:2162`）：

```c
if (!extack || !test_bit(NETLINK_F_EXT_ACK, &nlk->flags))
    return 0;  /* 未开启则不附加 TLV */
```

### 15.5 tracepoint 集成

每次设置 `_msg` 时都触发 tracepoint（`include/linux/netlink.h:102`）：

```c
do_trace_netlink_extack(__msg);
```

该 tracepoint 定义在 `include/trace/events/netlink.h`，可通过 ftrace 追踪所有内核 Netlink 错误消息。

---

## 16. NETLINK_NETFILTER 深度解析

### 16.1 架构概述

`NETLINK_NETFILTER`（协议号 12）是 netfilter 子系统的通信通道，被 iptables、nftables、conntrack 等工具使用：

```
用户态
  iptables/nftables/conntrack/ipset
        |
        | AF_NETLINK, NETLINK_NETFILTER
        |
        v
+-----------------------+
|     nfnetlink.c       |  net/netfilter/nfnetlink.c
|  (子系统分发层)       |
+-----------------------+
        |
        | 按 subsys_id 分发
        |
    +---+---+---+---+---+---+
    |   |   |   |   |   |   |
  CT  EXP QUEUE ULOG NFT ...
(conntrack 连接跟踪 子系统)
```

### 16.2 消息类型编码

nfnetlink 消息类型使用高 8 位表示子系统 ID，低 8 位表示消息编号（`include/uapi/linux/netfilter/nfnetlink.h:46`）：

```c
#define NFNL_SUBSYS_ID(x)  ((x & 0xff00) >> 8)
#define NFNL_MSG_TYPE(x)   (x & 0x00ff)
```

子系统 ID 定义（`include/uapi/linux/netfilter/nfnetlink.h:51`）：

```c
#define NFNL_SUBSYS_NONE            0
#define NFNL_SUBSYS_CTNETLINK       1   /* conntrack：连接跟踪 */
#define NFNL_SUBSYS_CTNETLINK_EXP   2   /* conntrack 期望连接 */
#define NFNL_SUBSYS_QUEUE           3   /* NFQUEUE 用户空间队列 */
#define NFNL_SUBSYS_ULOG            4   /* ULOG 日志 */
#define NFNL_SUBSYS_OSF             5   /* 操作系统指纹 */
#define NFNL_SUBSYS_IPSET           6   /* IP 集合 */
#define NFNL_SUBSYS_ACCT            7   /* 连接计数 */
#define NFNL_SUBSYS_CTNETLINK_TIMEOUT 8
#define NFNL_SUBSYS_CTHELPER        9   /* 连接跟踪 helper */
#define NFNL_SUBSYS_NFTABLES       10   /* nftables */
#define NFNL_SUBSYS_NFT_COMPAT     11   /* nftables iptables 兼容 */
#define NFNL_SUBSYS_HOOK           12   /* hook 查询 */
```

### 16.3 nfnetlink_subsystem 注册

每个子系统通过 `nfnetlink_subsystem` 结构注册（`include/linux/netfilter/nfnetlink.h:39`）：

```c
struct nfnetlink_subsystem {
    const char  *name;
    __u8         subsys_id;   /* 子系统 ID */
    __u8         cb_count;    /* 回调数量 */
    const struct nfnl_callback *cb;   /* 回调数组 */
    struct module *owner;
    int  (*commit)(struct net *net, struct sk_buff *skb);
    int  (*abort)(struct net *net, struct sk_buff *skb,
                  enum nfnl_abort_action action);
    bool (*valid_genid)(struct net *net, u32 genid);
};
```

注册函数（`net/netfilter/nfnetlink.c:116`）：

```c
int nfnetlink_subsys_register(const struct nfnetlink_subsystem *n)
{
    nfnl_lock(n->subsys_id);
    rcu_assign_pointer(table[n->subsys_id].subsys, n);
    nfnl_unlock(n->subsys_id);
    return 0;
}
```

### 16.4 nfgenmsg：基础消息体

所有 nfnetlink 消息在 `nlmsghdr` 后紧跟 `nfgenmsg`（`include/uapi/linux/netfilter/nfnetlink.h:34`）：

```c
struct nfgenmsg {
    __u8  nfgen_family;   /* 地址族（AF_INET/AF_INET6/AF_UNSPEC） */
    __u8  version;        /* 版本号（NFNETLINK_V0 = 0） */
    __be16 res_id;        /* 资源 ID（对应 subsys 内部使用） */
};
```

### 16.5 多播组

nfnetlink 多播组（`include/uapi/linux/netfilter/nfnetlink.h:8`）：

```c
enum nfnetlink_groups {
    NFNLGRP_NONE,
    NFNLGRP_CONNTRACK_NEW,      /* 新连接事件 */
    NFNLGRP_CONNTRACK_UPDATE,   /* 连接状态更新 */
    NFNLGRP_CONNTRACK_DESTROY,  /* 连接销毁 */
    NFNLGRP_CONNTRACK_EXP_NEW,
    NFNLGRP_CONNTRACK_EXP_UPDATE,
    NFNLGRP_CONNTRACK_EXP_DESTROY,
    NFNLGRP_NFTABLES,           /* nftables 规则变更 */
    NFNLGRP_ACCT_QUOTA,         /* 计数配额告警 */
    NFNLGRP_NFTRACE,            /* nftables 数据包追踪 */
};
```

### 16.6 消息发送接口

nfnetlink 提供了标准化的消息发送 API（`net/netfilter/nfnetlink.c:176`）：

```c
/* 发送通知（单播 + 可选广播） */
int nfnetlink_send(struct sk_buff *skb, struct net *net, u32 portid,
                   unsigned int group, int echo, gfp_t flags);

/* 纯广播 */
void nfnetlink_broadcast(struct net *net, struct sk_buff *skb,
                         __u32 portid, __u32 group, gfp_t allocation);

/* 单播回复 */
int nfnetlink_unicast(struct sk_buff *skb, struct net *net, u32 portid);
```

---

## 17. Generic Netlink 控制族（genl_ctrl）

### 17.1 控制族的作用

`genl_ctrl` 是 Generic Netlink 的内置控制族（family ID = `GENL_ID_CTRL = 0x10`），负责提供族元数据查询功能，是用户态程序动态发现 family ID 的唯一途径。

### 17.2 ctrl_fill_info：族信息的构造

`ctrl_fill_info()` 函数（`net/netlink/genetlink.c:1228`）构造包含以下信息的响应消息：

```
CTRL_ATTR_FAMILY_NAME   = "nl80211"
CTRL_ATTR_FAMILY_ID     = 动态分配的 ID（如 0x17）
CTRL_ATTR_VERSION       = 1
CTRL_ATTR_HDRSIZE       = 0
CTRL_ATTR_MAXATTR       = NL80211_ATTR_MAX
CTRL_ATTR_OPS           = [嵌套：所有命令的 ID 和标志]
CTRL_ATTR_MCAST_GROUPS  = [嵌套：多播组名和编号]
```

### 17.3 IDR 管理 family ID

genl 使用内核 IDR（ID Radix Tree）动态分配 family ID（`net/netlink/genetlink.c:69`）：

```c
static DEFINE_IDR(genl_fam_idr);
```

ID 范围分配（`net/netlink/genetlink.c:783`）：

```
GENL_ID_CTRL   = 0x10（16）  固定保留给控制族
GENL_ID_PMCRAID = 0x12（18） 历史遗留特殊 ID
GENL_ID_VFS_DQUOT = 0x13（19）历史遗留特殊 ID
GENL_START_ALLOC = 0x13+1=20  正常动态分配起点
GENL_MAX_ID    = 1023          最大 ID
```

`idr_alloc_cyclic()` 从起点开始循环搜索空闲 ID，保证分配的连续性和复用性。

### 17.4 多播组编号的全局管理

genl 维护一个全局多播组计数器，确保所有 family 的多播组编号不冲突（`net/netlink/genetlink.c:89`）：

```c
static unsigned long mc_group_start = 0x3 | BIT(GENL_ID_CTRL) |
                                      BIT(GENL_ID_PMCRAID) | ...;
```

`genl_validate_assign_mc_groups()` 为新 family 的每个多播组在全局位图中分配唯一位置，结果存入 `family->mcgrp_offset`。

用户态通过 `CTRL_ATTR_MCAST_GROUPS` 查询到多播组的全局编号后，可以用 `setsockopt(NETLINK_ADD_MEMBERSHIP)` 订阅。

### 17.5 CTRL_CMD_GETFAMILY 的处理

```
用户态发送:
  nlmsghdr { type = GENL_ID_CTRL, flags = NLM_F_REQUEST }
  genlmsghdr { cmd = CTRL_CMD_GETFAMILY }
  CTRL_ATTR_FAMILY_NAME = "nl80211"

内核处理路径 (net/netlink/genetlink.c:1436):
  ctrl_getfamily()
    --> genl_family_find_byname("nl80211")
    --> ctrl_fill_info(family, portid, seq, 0, skb, CTRL_CMD_NEWFAMILY)
    --> genlmsg_unicast(net, skb, portid)
```

---

## 18. genl_split_ops 与操作类型演进

### 18.1 三代操作结构的演进

Generic Netlink 的操作描述符经历了三代演进：

```
第一代: genl_ops (include/net/genetlink.h:213)
  - 单个结构同时包含 doit 和 dumpit
  - 每个操作一个 policy
  - 存量用户：大量老代码

第二代: genl_small_ops (include/net/genetlink.h:191)
  - 精简版，去掉了 policy/maxattr/start/done
  - 节省内存，适合简单操作

第三代: genl_split_ops (include/net/genetlink.h:253)
  - do/dump 完全分离为两个结构
  - 每个操作（do 或 dump）有独立的 policy
  - 支持操作级别的 pre_doit/post_doit
  - 是推荐的新代码实现方式
```

### 18.2 genl_split_ops 结构详解

```c
// include/net/genetlink.h, 第 253-278 行
struct genl_split_ops {
    union {
        /* DO 操作（单次请求/响应） */
        struct {
            int (*pre_doit)(const struct genl_split_ops *ops,
                            struct sk_buff *skb, struct genl_info *info);
            int (*doit)(struct sk_buff *skb, struct genl_info *info);
            void (*post_doit)(const struct genl_split_ops *ops,
                              struct sk_buff *skb, struct genl_info *info);
        };
        /* DUMP 操作（批量数据传输） */
        struct {
            int (*start)(struct netlink_callback *cb);
            int (*dumpit)(struct sk_buff *skb, struct netlink_callback *cb);
            int (*done)(struct netlink_callback *cb);
        };
    };
    const struct nla_policy *policy;   /* 该操作专属的属性策略 */
    unsigned int   maxattr;
    u8             cmd;
    u8             internal_flags;
    u8             flags;              /* GENL_ADMIN_PERM 等 */
    u8             validate;
};
```

`flags` 字段必须设置以下之一（互斥）：

```
GENL_CMD_CAP_DO   = BIT(0)  -- 这是一个 do 操作
GENL_CMD_CAP_DUMP = BIT(1)  -- 这是一个 dump 操作
```

### 18.3 并发控制：parallel_ops

当 `genl_family.parallel_ops = true` 时，多个命令可以并发处理：

```c
// net/netlink/genetlink.c
static void genl_op_lock(const struct genl_family *family)
{
    if (!family->parallel_ops)
        mutex_lock(&genl_mutex);
}

static void genl_op_unlock(const struct genl_family *family)
{
    if (!family->parallel_ops)
        mutex_unlock(&genl_mutex);
}
```

不开启 `parallel_ops` 时，全局 `genl_mutex` 串行化所有 genl 操作。nl80211 开启了 `parallel_ops` 以支持多网卡并发操作。

---

## 19. Netlink 多播内部机制

### 19.1 订阅者管理数据结构

多播订阅者通过两个数据结构管理：

```
nl_table[proto].mc_list   (struct hlist_head)
    |
    +--> netlink_sock.sk_bind_node  -- 已订阅至少一个多播组的 socket 链表

nl_table[proto].listeners  (struct listeners, RCU 保护)
    |
    +--> listeners->masks[]  -- 按多播组 ID 索引的位图数组
                                用于快速判断某组是否有监听者
```

### 19.2 订阅流程 netlink_bind

`netlink_bind()`（`net/netlink/af_netlink.c:969`）中订阅多播组的关键步骤：

```
netlink_bind(sock, sockaddr_nl)
    |
    +-- 若 nl_groups != 0（订阅多播组）:
    |     netlink_table_grab()   -- 写锁
    |     for each bit in nl_groups:
    |         if not subscribed:
    |             nlk->subscriptions++
    |             nl_table[proto].bind(net, group)  -- 协议族钩子
    |     __sk_add_bind_node(sk, &nl_table[proto].mc_list)
    |     netlink_update_listeners(sk)  -- 更新 listeners 位图
    |     netlink_table_ungrab()
    |
    +-- netlink_insert(sk, nl_pid)  -- portid 注册到 rhashtable
```

### 19.3 listeners 位图的作用

在 `netlink_broadcast_filtered()` 发送广播前，通过 `netlink_has_listeners()` 快速判断是否有订阅者（避免遍历空链表）：

```c
// net/netlink/af_netlink.c:1365
bool netlink_has_listeners(struct sock *sk, unsigned int group)
{
    struct listeners *listeners;
    bool res = false;

    rcu_read_lock();
    listeners = rcu_dereference(nl_table[sk->sk_protocol].listeners);
    if (listeners && group <= nl_table[sk->sk_protocol].groups)
        res = test_bit(group - 1, listeners->masks);
    rcu_read_unlock();
    return res;
}
```

这是一个无锁的 O(1) 操作，避免了在无订阅者时遍历 `mc_list`。

### 19.4 广播的流量控制

`netlink_broadcast_deliver()`（`net/netlink/af_netlink.c:1388`）在投递时检查接收缓冲区：

```c
static int netlink_broadcast_deliver(struct sock *sk, struct sk_buff *skb)
{
    unsigned int rmem, rcvbuf;

    rmem = atomic_add_return(skb->truesize, &sk->sk_rmem_alloc);
    rcvbuf = READ_ONCE(sk->sk_rcvbuf);

    if ((rmem == skb->truesize || rmem <= rcvbuf) &&
        !test_bit(NETLINK_S_CONGESTED, &nlk->state)) {
        netlink_skb_set_owner_r(skb, sk);
        __netlink_sendskb(sk, skb);
        return rmem > (rcvbuf >> 1);  /* 返回是否接近满载 */
    }

    /* 缓冲区满：丢弃本次广播 */
    atomic_sub(skb->truesize, &sk->sk_rmem_alloc);
    return -1;
}
```

返回 -1 时表示该订阅者的缓冲区已满，`do_one_broadcast()` 会记录此情况。若设置了 `NETLINK_F_BROADCAST_SEND_ERROR`，调用方会收到 `-ENOBUFS` 错误通知。

---

## 20. nlmon tap 机制

### 20.1 设计思路

nlmon（Netlink Monitor）是 Linux 3.7 引入的虚拟网络接口类型，通过在 Netlink 消息发送路径上插入 tap 点，将所有 Netlink 流量复制到 pcap 抓包接口。

### 20.2 核心数据结构

```c
// net/netlink/af_netlink.c, 第 185-190 行
struct netlink_tap_net {
    struct list_head netlink_tap_all;  /* 已注册的 tap 设备链表 */
    struct mutex     netlink_tap_lock;
};
```

每个网络命名空间维护独立的 tap 设备链表，通过 `netlink_tap_net_id` 这个 pernet ID 访问。

### 20.3 白名单过滤

`netlink_filter_tap()`（`net/netlink/af_netlink.c:263`）限制 tap 只捕获特定协议族的流量：

```c
switch (sk->sk_protocol) {
case NETLINK_ROUTE:
case NETLINK_USERSOCK:
case NETLINK_SOCK_DIAG:
case NETLINK_NFLOG:
case NETLINK_XFRM:
case NETLINK_FIB_LOOKUP:
case NETLINK_NETFILTER:
case NETLINK_GENERIC:
    return true;
}
```

这个白名单设计防止敏感的内核内部 Netlink 通信（如 AUDIT、SELINUX）被用户态程序通过 nlmon 监听。

### 20.4 消息复制流程

`netlink_deliver_tap()`（`net/netlink/af_netlink.c:331`）在每条消息发送时被调用：

```
netlink_deliver_tap(net, skb)
    |
    +-- rcu_read_lock()
    +-- 若 netlink_tap_all 非空:
    |       __netlink_deliver_tap(skb, nn)
    |           |
    |           +-- 若 netlink_filter_tap(skb) 允许:
    |               for each tap in nn->netlink_tap_all:
    |                   __netlink_deliver_tap_skb(skb, tap->dev)
    |                       |
    |                       +-- skb_clone(skb, GFP_ATOMIC)
    |                       +-- nskb->dev = tap->dev
    |                       +-- nskb->protocol = sk->sk_protocol
    |                       +-- nskb->pkt_type = PACKET_KERNEL or PACKET_USER
    |                       +-- dev_queue_xmit(nskb)
    |
    +-- rcu_read_unlock()
```

### 20.5 DLT_NETLINK 链路类型

nlmon 接口使用 `DLT_NETLINK`（253）作为 pcap 链路类型，Wireshark 可以解析其内容，支持显示 `nlmsghdr`、rtnetlink、genl 等协议细节。

---

## 21. io_uring 与 Netlink 的异步集成

### 21.1 基本集成方式

io_uring 通过 `IORING_OP_SENDMSG` 和 `IORING_OP_RECVMSG` 操作码支持对任意 socket（包括 AF_NETLINK）的异步消息收发，无需对 Netlink 子系统做特殊改动。

核心实现在 `io_uring/net.c`，`io_sendmsg()` 函数（`io_uring/net.c:543`）：

```c
int io_sendmsg(struct io_kiocb *req, unsigned int issue_flags)
{
    struct socket *sock = sock_from_file(req->file);

    /* 非阻塞模式：设置 MSG_DONTWAIT */
    if (issue_flags & IO_URING_F_NONBLOCK)
        flags |= MSG_DONTWAIT;

    ret = __sys_sendmsg_sock(sock, &kmsg->msg, flags);

    if (ret == -EAGAIN && (issue_flags & IO_URING_F_NONBLOCK))
        return -EAGAIN;  /* 让 io_uring 轮询或等待 */
    /* ... */
}
```

### 21.2 异步 Netlink 操作的典型流程

```
用户态程序（io_uring）
    |
    1. io_uring_setup() + io_uring_register()
    |
    2. 准备 SQE:
    |     io_uring_prep_sendmsg(sqe, nlfd, &msg, 0)
    |         -- nlfd 是已 bind 的 AF_NETLINK socket fd
    |         -- msg 包含 nlmsghdr + rtnetlink 消息
    |
    3. io_uring_submit() 提交到 SQ Ring
    |
    4. 可以继续提交其他 SQE（如多个 Netlink 请求）
    |
    5. io_uring_wait_cqe() 等待完成
    |
    6. 处理 CQE（检查 res 字段获取发送字节数）
    |
    7. 准备 RECVMSG SQE 接收响应:
    |     io_uring_prep_recvmsg(sqe, nlfd, &msg, 0)
    |
    8. 循环直到收到 NLMSG_DONE
```

### 21.3 异步 Netlink 的优势场景

```
场景 1：批量路由配置
  传统方式: sendmsg -> recvmsg -> sendmsg -> recvmsg（串行）
  io_uring: 一次 io_uring_submit() 提交 N 个 sendmsg SQE
            等待 N 个 CQE 完成（并发执行）

场景 2：监控多个 Netlink 协议族
  传统方式: epoll + 多个 socket + 事件循环（代码复杂）
  io_uring: 对多个 socket 同时挂起 RECVMSG SQE
            任意一个有数据时 CQE 完成

场景 3：Netlink 与文件 I/O 混合
  io_uring 统一管理网络和磁盘 I/O，无需多线程/多事件循环
```

### 21.4 非阻塞 Netlink 与 EAGAIN 处理

AF_NETLINK socket 是面向消息的，读取时需要保证缓冲区足够大。io_uring 处理 `EAGAIN` 的逻辑（`io_uring/net.c:571`）：

```c
if (ret == -EAGAIN && (issue_flags & IO_URING_F_NONBLOCK))
    return -EAGAIN;  /* io_uring 将该请求放入 poll 等待 */
if (ret > 0 && io_net_retry(sock, flags)) {
    sr->done_io += ret;
    return -EAGAIN;  /* 部分完成，继续 */
}
```

对于 Netlink dump 操作，由于每次 recvmsg 可能触发新的 dump 迭代，应使用阻塞模式或循环提交 SQE。

### 21.5 io_uring 固定缓冲区优化

配合 `IORING_OP_PROVIDE_BUFFERS`，可以预分配 Netlink 消息接收缓冲区池，避免每次 recvmsg 的内存分配开销：

```c
/* 注册缓冲区池 */
io_uring_prep_provide_buffers(sqe, bufs, buf_size, buf_count,
                              NETLINK_BUF_GROUP, 0);

/* 使用缓冲区池接收 Netlink 消息 */
io_uring_prep_recvmsg(sqe, nlfd, &msg, MSG_WAITALL);
sqe->buf_group = NETLINK_BUF_GROUP;
sqe->flags |= IOSQE_BUFFER_SELECT;
```

---

## 22. Netlink 在路由子系统中的深度应用

### 22.1 rtnl_mutex 与路由子系统锁

rtnetlink 使用一个全局互斥锁保护网络配置操作（`net/core/rtnetlink.c:76`）：

```c
static DEFINE_MUTEX(rtnl_mutex);

void rtnl_lock(void)
{
    mutex_lock(&rtnl_mutex);
}

void rtnl_unlock(void)
{
    netdev_run_todo();   /* 解锁前处理 todo 列表（接口注册/注销等） */
}
```

`rtnl_unlock()` 不是简单解锁，而是通过 `netdev_run_todo()` 处理在持锁期间积累的延迟操作（如 `unregister_netdevice` 的最终清理）。

### 22.2 rtnl_link 处理器的二维分发

`rtnl_get_link()` 实现了 `(protocol, msgtype)` 二维查找（`net/core/rtnetlink.c:373`）：

```c
static struct rtnl_link *rtnl_get_link(int protocol, int msgtype)
{
    struct rtnl_link **tab;

    if (protocol <= RTNL_FAMILY_MAX)
        tab = rtnl_msg_handlers[protocol];
    else
        return NULL;

    if (!tab)
        tab = rtnl_msg_handlers[PF_UNSPEC];

    return tab ? rcu_dereference_rtnl(tab[msgtype]) : NULL;
}
```

查找顺序：首先按协议族（如 `PF_INET`）查找，若无则回退到 `PF_UNSPEC` 通用处理器。

### 22.3 rtnl_fill_ifinfo：接口信息序列化

`rtnl_fill_ifinfo()`（`net/core/rtnetlink.c:2027`）将 `net_device` 的状态序列化为 RTM_NEWLINK 消息：

```c
static int rtnl_fill_ifinfo(struct sk_buff *skb,
                             struct net_device *dev, struct net *src_net,
                             int type, u32 pid, u32 seq, u32 change,
                             unsigned int flags, u32 ext_filter_mask,
                             u32 event, ...)
{
    nlh = nlmsg_put(skb, pid, seq, type, sizeof(*ifm), flags);
    ifm = nlmsg_data(nlh);

    ifm->ifi_family = AF_UNSPEC;
    ifm->ifi_type   = dev->type;        /* ARPHRD_ETHER 等 */
    ifm->ifi_index  = dev->ifindex;
    ifm->ifi_flags  = netif_get_flags(dev);
    ifm->ifi_change = change;

    /* 填充各类 IFLA_* 属性 */
    nla_put_string(skb, IFLA_IFNAME, dev->name);
    nla_put_u32(skb, IFLA_MTU, dev->mtu);
    nla_put_u8(skb, IFLA_OPERSTATE, dev->operstate);
    nla_put_u32(skb, IFLA_TXQLEN, dev->tx_queue_len);
    /* ... 还有 IFLA_STATS64、IFLA_AF_SPEC 等 */
}
```

包含的 IFLA 属性总览：

```
IFLA_IFNAME       -- 接口名
IFLA_MTU          -- MTU 值
IFLA_LINK         -- 父接口 ifindex（VLAN、VETH 等）
IFLA_TXQLEN       -- 发送队列长度
IFLA_OPERSTATE    -- 操作状态（IF_OPER_UP 等）
IFLA_STATS        -- 32 位统计（rtnl_link_stats）
IFLA_STATS64      -- 64 位统计（rtnl_link_stats64）
IFLA_AF_SPEC      -- 地址族特定信息（IPv4/IPv6 配置）
IFLA_LINKINFO     -- 设备类型信息（veth/vxlan 等专属数据）
IFLA_XDP          -- XDP 程序信息
IFLA_CARRIER      -- 物理连接状态
IFLA_PROMISCUITY  -- 混杂模式计数
IFLA_NUM_TX_QUEUES-- 发送队列数
IFLA_NUM_RX_QUEUES-- 接收队列数
...
```

### 22.4 rtnetlink_rcv_msg 的锁定策略演进

早期实现中，所有 rtnetlink 操作（包括只读的 GET）都持 `rtnl_lock`。现在的实现针对只读操作进行了优化（`net/core/rtnetlink.c:6954`）：

```c
if (flags & RTNL_FLAG_DOIT_UNLOCKED) {
    /* 无需持 rtnl_lock 的操作（通常是只读查询） */
    doit = link->doit;
    rcu_read_unlock();
    err = doit(skb, nlh, extack);
    return err;
}
```

`RTNL_FLAG_DOIT_UNLOCKED` 标志允许子系统声明某操作不需要全局锁，通过 RCU 或私有锁保护即可。

---

## 23. Netlink 在邻居子系统中的应用

### 23.1 邻居表的 Netlink 接口

邻居子系统（ARP/NDP）通过 `RTM_NEWNEIGH/DELNEIGH/GETNEIGH` 消息管理邻居缓存（ARP 表/IPv6 邻居表）。

`ndmsg` 结构体定义（`include/uapi/linux/neighbour.h`）：

```c
struct ndmsg {
    __u8    ndm_family;   /* 地址族 */
    __u8    ndm_pad1;
    __u16   ndm_pad2;
    __s32   ndm_ifindex;  /* 接口 ifindex */
    __u16   ndm_state;    /* NUD_REACHABLE 等状态 */
    __u8    ndm_flags;    /* NTF_PROXY 等标志 */
    __u8    ndm_type;     /* RTN_UNICAST 等 */
};
```

邻居状态机（`ndm_state`）：

```
NUD_NONE        = 0x00  初始状态
NUD_INCOMPLETE  = 0x01  解析中（发送了 ARP 请求）
NUD_REACHABLE   = 0x02  可达（刚确认过）
NUD_STALE       = 0x04  过期（需要重新确认）
NUD_DELAY       = 0x08  延迟探测中
NUD_PROBE       = 0x10  主动探测中
NUD_FAILED      = 0x20  解析失败
NUD_NOARP       = 0x40  无需 ARP（如 lo 接口）
NUD_PERMANENT   = 0x80  永久静态条目
```

### 23.2 邻居事件通知

内核通过多播组 `RTNLGRP_NEIGH` 通知邻居表变化：

```
ARP 状态变化（如 NUD_REACHABLE -> NUD_STALE）
    |
    v
neigh_update() [net/core/neighbour.c]
    |
    v
neigh_update_notify()
    |
    v
rtmsg_neigh_update()
    |
    v
neigh_nlmsg_build_ifaddr() --> RTM_NEWNEIGH 消息
    |
    v
rtnl_notify(skb, net, 0, RTNLGRP_NEIGH, NULL, GFP_ATOMIC)
```

用户态监听邻居变化：

```c
struct sockaddr_nl sa = {
    .nl_family = AF_NETLINK,
    .nl_groups = (1 << (RTNLGRP_NEIGH - 1)),
};
bind(fd, (struct sockaddr *)&sa, sizeof(sa));
/* 现在可以接收所有邻居表变化事件 */
```

---

## 24. Netlink 在链路管理中的完整流程

### 24.1 创建 veth 接口对的完整流程

以 `ip link add veth0 type veth peer name veth1` 为例，追踪完整的内核路径：

```
用户态 iproute2
    |
    | RTM_NEWLINK + NLM_F_CREATE
    | ifinfomsg{family=AF_UNSPEC}
    | IFLA_IFNAME = "veth0"
    | IFLA_LINKINFO:
    |   IFLA_INFO_KIND = "veth"
    |   IFLA_INFO_DATA:
    |     VETH_INFO_PEER:
    |       ifinfomsg{}
    |       IFLA_IFNAME = "veth1"
    |
    v
rtnetlink_rcv_msg()
    |-- rtnl_lock()
    |-- rtnl_newlink()
    |       |
    |       +-- 解析 IFLA_LINKINFO
    |       |     ops = rtnl_link_ops_get("veth")
    |       |
    |       +-- rtnl_newlink_create()
    |             |
    |             +-- ops->alloc() -- alloc_netdev("veth0")
    |             +-- ops->setup() -- veth_setup()
    |             +-- ops->newlink()
    |                   -- 创建 veth1 peer
    |                   -- 连接两端
    |                   -- register_netdevice(veth0)
    |                   -- register_netdevice(veth1)
    |
    v
rtmsg_ifinfo(RTM_NEWLINK, veth0, ..., RTNLGRP_LINK)
rtmsg_ifinfo(RTM_NEWLINK, veth1, ..., RTNLGRP_LINK)
    |
    v (广播到订阅了 RTNLGRP_LINK 的进程)
NetworkManager/systemd-networkd 等接收通知并处理
```

### 24.2 IP 地址管理（NEWADDR/DELADDR）

`ifa_msghdr` 是 IP 地址操作的基础消息体（`include/uapi/linux/rtnetlink.h`）：

```c
struct ifaddrmsg {
    __u8   ifa_family;     /* 地址族（AF_INET/AF_INET6）*/
    __u8   ifa_prefixlen;  /* 前缀长度（如 24 表示 /24）*/
    __u8   ifa_flags;      /* IFA_F_SECONDARY 等标志 */
    __u8   ifa_scope;      /* RT_SCOPE_HOST 等 */
    __u32  ifa_index;      /* 接口 ifindex */
};
```

`ip addr add 192.168.1.1/24 dev eth0` 对应的消息：

```
RTM_NEWADDR + NLM_F_CREATE | NLM_F_EXCL
ifaddrmsg{family=AF_INET, prefixlen=24, scope=RT_SCOPE_UNIVERSE, index=2}
IFA_LOCAL      = 192.168.1.1
IFA_ADDRESS    = 192.168.1.255（广播地址，可选）
IFA_LABEL      = "eth0"（可选）
IFA_FLAGS      = IFA_F_PERMANENT
```

处理函数：`inet_rtm_newaddr()`（`net/ipv4/devinet.c`）

---

## 25. rtnl_link_ops：虚拟设备扩展框架

### 25.1 完整结构定义

`rtnl_link_ops` 是 rtnetlink 虚拟设备框架的核心（`include/net/rtnetlink.h:140`）：

```c
struct rtnl_link_ops {
    struct list_head    list;
    struct srcu_struct  srcu;

    const char          *kind;         /* 设备类型名，如 "veth" */

    size_t              priv_size;     /* net_device 私有数据大小 */
    struct net_device *(*alloc)(struct nlattr *tb[], ...);
    void               (*setup)(struct net_device *dev);

    bool                netns_refund;  /* 移出 netns 时退回 init_net */
    const u16           peer_type;     /* VETH_INFO_PEER 等 */
    unsigned int        maxtype;
    const struct nla_policy *policy;

    /* 创建/修改/删除 */
    int  (*newlink)(struct net_device *dev,
                    struct rtnl_newlink_params *params,
                    struct netlink_ext_ack *extack);
    int  (*changelink)(struct net_device *dev,
                       struct nlattr *tb[], struct nlattr *data[],
                       struct netlink_ext_ack *extack);
    void (*dellink)(struct net_device *dev, struct list_head *head);

    /* 信息序列化（用于 RTM_NEWLINK 响应） */
    size_t (*get_size)(const struct net_device *dev);
    int    (*fill_info)(struct sk_buff *skb, const struct net_device *dev);

    /* 扩展统计 */
    size_t (*get_xstats_size)(const struct net_device *dev);
    int    (*fill_xstats)(struct sk_buff *skb, const struct net_device *dev);

    /* 队列数量 */
    unsigned int (*get_num_tx_queues)(void);
    unsigned int (*get_num_rx_queues)(void);

    /* slave 设备操作（如 bridge slave） */
    unsigned int slave_maxtype;
    const struct nla_policy *slave_policy;
    int  (*slave_changelink)(struct net_device *dev, ...);
    /* ... */
};
```

### 25.2 主要虚拟设备类型

| 类型名      | 源文件                        | 描述               |
|-------------|-------------------------------|--------------------|
| `veth`      | `drivers/net/veth.c`          | 虚拟以太网对       |
| `vlan`      | `net/8021q/vlan_netlink.c`    | VLAN 接口          |
| `bridge`    | `net/bridge/br_netlink.c`     | 网桥               |
| `vxlan`     | `drivers/net/vxlan/vxlan.c`   | VXLAN 隧道         |
| `geneve`    | `drivers/net/geneve.c`        | GENEVE 隧道        |
| `macvlan`   | `drivers/net/macvlan.c`       | MAC VLAN           |
| `ipvlan`    | `drivers/net/ipvlan/ipvlan.c` | IP VLAN            |
| `tun`       | `drivers/net/tun.c`           | TUN/TAP 设备       |
| `dummy`     | `drivers/net/dummy.c`         | Dummy 接口         |
| `wireguard` | `drivers/net/wireguard/`      | WireGuard VPN      |

### 25.3 注册机制

```c
// net/core/rtnetlink.c, 第 597 行
int rtnl_link_register(struct rtnl_link_ops *ops)
{
    int err;

    /* 验证 ops 合法性 */
    if (WARN_ON(!ops->kind || !ops->maxtype))
        return -EINVAL;
    if (WARN_ON(rtnl_link_ops_get(ops->kind)))
        return -EEXIST;

    /* 初始化 SRCU 保护 */
    err = init_srcu_struct(&ops->srcu);
    if (err)
        return err;

    list_add_tail_rcu(&ops->list, &link_ops);
    return 0;
}
```

---

## 26. Netlink policy.c 策略 dump 机制

### 26.1 策略信息的外部暴露

`net/netlink/policy.c` 实现了一个机制，允许用户态程序查询某个 genl 族或 rtnetlink 消息类型支持的属性及其约束。这使得工具（如 iproute2）可以在运行时动态了解内核支持哪些属性。

### 26.2 核心数据结构

```c
// net/netlink/policy.c, 第 17 行
struct netlink_policy_dump_state {
    unsigned int    policy_idx;    /* 当前遍历的策略索引 */
    unsigned int    attr_idx;      /* 当前遍历的属性索引 */
    unsigned int    n_alloc;       /* 已分配的策略数 */
    struct {
        const struct nla_policy *policy;
        unsigned int maxtype;
    } policies[];                  /* 策略数组（弹性数组） */
};
```

### 26.3 策略属性的序列化

`__netlink_policy_dump_write_attr()`（`net/netlink/policy.c:253`）将单个 `nla_policy` 条目序列化为 TLV：

```
对于每个属性，编码以下信息：
NL_POLICY_TYPE_ATTR_TYPE     -- 属性类型（NLA_U32 等）
NL_POLICY_TYPE_ATTR_MIN_VALUE -- 最小值（整数类型）
NL_POLICY_TYPE_ATTR_MAX_VALUE -- 最大值
NL_POLICY_TYPE_ATTR_MIN_LENGTH -- 最小长度（字符串/二进制）
NL_POLICY_TYPE_ATTR_MAX_LENGTH -- 最大长度
NL_POLICY_TYPE_ATTR_POLICY_IDX -- 嵌套策略的索引
NL_POLICY_TYPE_ATTR_BITFIELD32_MASK -- 位域掩码
```

### 26.4 在错误响应中携带策略信息

当 `NETLINK_EXT_ACK` 开启且属性验证失败时，`netlink_ack_tlv_fill()` 自动将出错属性的策略信息附加到 `NLMSGERR_ATTR_POLICY` 中（`net/netlink/af_netlink.c:2209`）：

```c
if (extack->policy)
    netlink_policy_dump_write_attr(skb, extack->policy,
                                   NLMSGERR_ATTR_POLICY);
```

这让用户态程序不仅知道属性验证失败，还能了解该属性的合法取值范围。

---

## 27. netlink_rcv_skb 消息分发循环

### 27.1 函数实现

`netlink_rcv_skb()`（`net/netlink/af_netlink.c:2524`）是内核子系统处理 Netlink 请求的通用分发器：

```c
int netlink_rcv_skb(struct sk_buff *skb, int (*cb)(struct sk_buff *,
                                                     struct nlmsghdr *,
                                                     struct netlink_ext_ack *))
{
    struct netlink_ext_ack extack;
    struct nlmsghdr *nlh;
    int err;

    while (skb->len >= nlmsg_total_size(0)) {
        memset(&extack, 0, sizeof(extack));
        nlh = nlmsg_hdr(skb);

        /* 基本合法性检查 */
        if (nlh->nlmsg_len < NLMSG_HDRLEN || skb->len < nlh->nlmsg_len)
            return 0;

        /* 只处理请求消息（NLM_F_REQUEST） */
        if (!(nlh->nlmsg_flags & NLM_F_REQUEST))
            goto ack;

        /* 跳过系统控制消息（< NLMSG_MIN_TYPE） */
        if (nlh->nlmsg_type < NLMSG_MIN_TYPE)
            goto ack;

        err = cb(skb, nlh, &extack);
        if (err == -EINTR)
            goto skip;  /* -EINTR 表示 dump 已启动，不发 ACK */

ack:
        /* 发送 ACK 或错误响应 */
        if (nlh->nlmsg_flags & NLM_F_ACK || err)
            netlink_ack(skb, nlh, err, &extack);

skip:
        /* 移动到 skb 中的下一条消息 */
        msglen = NLMSG_ALIGN(nlh->nlmsg_len);
        skb_pull(skb, min(msglen, skb->len));
    }
    return 0;
}
```

### 27.2 重要细节

**批量消息处理**：单个 `sendmsg()` 可以在一个 skb 中携带多条 Netlink 消息（`NLMSG_NEXT` 遍历），`netlink_rcv_skb` 通过循环逐条处理，每条消息独立生成 ACK。

**-EINTR 的特殊含义**：当 callback 返回 `-EINTR` 时，表示 dump 操作已成功启动（而非真正的中断错误）。此时跳过 ACK 发送，避免将 dump 的首批数据与 ACK 混淆。

**skb 所有权**：内核端接收时，skb 属于内核，callback 不能释放 skb（由框架管理）。

---

## 28. Netlink Socket 选项详解

### 28.1 setsockopt/getsockopt 支持的选项

rtnetlink 的 socket 选项在 `SOL_NETLINK` 层（`net/netlink/af_netlink.c:1660`）：

```
NETLINK_PKTINFO (1)
  设置: 开启后 recvmsg 的 cmsg 中携带 struct nl_pktinfo
        包含 nl_group（接收该消息的多播组）
  获取: 读取当前开启状态

NETLINK_ADD_MEMBERSHIP (group)
  动态订阅多播组（group 从 1 开始）
  等效于 bind() 中设置 nl_groups

NETLINK_DROP_MEMBERSHIP (group)
  取消订阅多播组

NETLINK_BROADCAST_ERROR (bool)
  广播发送失败时，通过 ENOBUFS 错误通知发送方
  默认情况下静默丢弃

NETLINK_NO_ENOBUFS (bool)
  订阅者设置：接收缓冲区满时不产生 ENOBUFS 错误
  适合不关心丢包的监控程序

NETLINK_LISTEN_ALL_NSID (bool)
  监听所有网络命名空间的事件（需要 CAP_NET_BROADCAST）

NETLINK_CAP_ACK (bool)
  压缩 ACK 响应：仅返回 nlmsgerr.error，不回显原始请求消息头
  减少内存拷贝，适合高频请求场景

NETLINK_EXT_ACK (bool)
  开启扩展 ACK（包含错误描述字符串和属性偏移）

NETLINK_GET_STRICT_CHK (bool)
  开启严格属性验证模式
  影响 dump 操作中对请求过滤属性的解析严格程度

NETLINK_LIST_MEMBERSHIPS
  只读：返回当前订阅的多播组列表（u32 位图数组）
```

### 28.2 CAP_ACK 的性能优势

`NETLINK_CAP_ACK` 的工作原理（`net/netlink/af_netlink.c:2463`）：

```
传统 ACK（NLM_F_ACK 请求的响应）：
  nlmsghdr { type=NLMSG_ERROR }
  nlmsgerr { error=0, msg=<原始请求的完整 nlmsghdr，16 字节> }
  总计约 36 字节

CAP_ACK 模式：
  nlmsghdr { type=NLMSG_ERROR }
  nlmsgerr { error=0, msg=<截断的 nlmsghdr，仅保留 nlmsg_len/type/seq/pid> }
  节省了 payload 部分的拷贝

  实现：nlk_test_bit(CAP_ACK, in_skb->sk) 时
        nlh_len = sizeof(*nlh)（不拷贝 payload）
```

对于高频批量操作（如批量路由配置），此优化可显著减少 ACK 流量。

---

## 29. portid 自动分配与 rhashtable 管理

### 29.1 portid 的含义

portid（端口 ID）是 Netlink socket 的唯一标识符，类似 UDP 的端口号：

- 用户态 socket：通常等于进程 PID，冲突时使用负数随机值
- 内核端 socket：固定为 0

### 29.2 netlink_autobind 算法

当用户态程序调用 `sendmsg()` 时未先 `bind()`，内核自动分配 portid（`net/netlink/af_netlink.c:800`）：

```c
static int netlink_autobind(struct socket *sock)
{
    s32 portid = task_tgid_vnr(current);  /* 优先使用线程组 ID */
    s32 rover  = -4096;

retry:
    cond_resched();
    rcu_read_lock();
    ok = !__netlink_lookup(table, portid, net);  /* 检查是否冲突 */
    rcu_read_unlock();

    if (!ok) {
        /* PID 冲突，使用随机负数 */
        if (rover == -4096)
            rover = S32_MIN + get_random_u32_below(-4096 - S32_MIN);
        else if (rover >= -4096)
            rover = -4097;
        portid = rover--;
        goto retry;
    }

    return netlink_insert(sk, portid);
}
```

注意：portid 冲突时使用 `[S32_MIN, -4097]` 范围内的随机负数，避免与合法 PID（正数）冲突。

### 29.3 rhashtable 查找

`netlink_insert()` 和查找操作使用 RCU 保护的 rhashtable（`net/netlink/af_netlink.c:502`）：

```c
static int __netlink_insert(struct netlink_table *table, struct sock *sk)
{
    struct netlink_compare_arg arg;
    netlink_compare_arg_init(&arg, sock_net(sk), nlk_sk(sk)->portid);
    return rhashtable_lookup_insert_key(&table->hash, &arg,
                                        &nlk_sk(sk)->node,
                                        netlink_rhashtable_params);
}
```

rhashtable 的 compare 函数（`net/netlink/af_netlink.c:474`）同时匹配 `portid` 和 `net`（网络命名空间），确保不同 netns 的同 portid socket 不冲突。

---

## 30. Netlink 安全模型

### 30.1 能力（Capability）检查

Netlink 操作的权限模型基于 Linux capabilities：

```
NETLINK_ROUTE 只读操作（RTM_GETLINK/GETROUTE 等）：
  不需要任何 capability（NL_CFG_F_NONROOT_RECV 标志允许非 root 接收）

NETLINK_ROUTE 写操作（RTM_NEWLINK/DELROUTE 等）：
  需要 CAP_NET_ADMIN

genl 操作（GENL_ADMIN_PERM）：
  需要 CAP_NET_ADMIN

genl 操作（GENL_UNS_ADMIN_PERM）：
  需要用户命名空间内的 CAP_NET_ADMIN
  允许非特权容器管理本命名空间的网络
```

权限检查实现（`net/netlink/genetlink.c:1182`）：

```c
if ((op.flags & GENL_ADMIN_PERM) &&
    !netlink_capable(skb, CAP_NET_ADMIN))
    return -EPERM;

if ((op.flags & GENL_UNS_ADMIN_PERM) &&
    !netlink_ns_capable(skb, net->user_ns, CAP_NET_ADMIN))
    return -EPERM;
```

### 30.2 LSM（Linux Security Module）集成

`security_netlink_send()` 在 `netlink_sendmsg()` 中被调用，允许 SELinux/AppArmor 等 LSM 模块对 Netlink 消息进行访问控制：

- SELinux 可以根据发送进程的安全上下文和消息类型决定是否允许
- AppArmor 可以限制特定 profile 只能发送特定类型的 Netlink 消息

### 30.3 用户命名空间与 Netlink

每个网络命名空间有独立的 `nl_table` 哈希表和多播组，不同 netns 的 Netlink socket 彼此隔离：

```c
// rhashtable 比较同时匹配 portid 和 net
static inline int netlink_compare(struct rhashtable_compare_arg *arg,
                                   const void *ptr)
{
    const struct netlink_compare_arg *x = arg->key;
    const struct netlink_sock *nlk = ptr;

    return nlk->portid != x->portid ||
           !net_eq(sock_net(&nlk->sk), x->net);
}
```

内核端 socket（如 `net->rtnl`）也是按 netns 独立创建的，每个命名空间拥有自己的 rtnetlink 服务。

### 30.4 NETLINK_CB 与凭证传递

`NETLINK_CB(skb)` 记录了发送方的安全凭证（`include/linux/netlink.h:35`）：

```c
struct netlink_skb_parms {
    struct scm_creds  creds;      /* 发送方的 uid/gid/pid 凭证 */
    __u32             portid;     /* 发送方 portid */
    __u32             dst_group;  /* 目标多播组 */
    __u32             flags;
    struct sock       *sk;        /* 发送方 sock 指针（用于能力检查）*/
    bool              nsid_is_set;
    int               nsid;
};
```

内核在处理消息时通过 `netlink_capable(skb, cap)` 检查发送方是否具备指定 capability，而不是当前进程的 capability，防止权限提升攻击。

---

## 31. Netlink 性能优化与调优

### 31.1 接收缓冲区调优

Netlink socket 的默认接收缓冲区较小，对于大量 dump 操作可能导致丢包：

```bash
# 查看当前缓冲区大小
$ cat /proc/sys/net/core/rmem_default
$ cat /proc/sys/net/core/rmem_max

# 通过 setsockopt 增大
int rcvbuf = 1024 * 1024;  /* 1MiB */
setsockopt(fd, SOL_SOCKET, SO_RCVBUF, &rcvbuf, sizeof(rcvbuf));

# 或通过系统全局配置
$ sysctl -w net.core.rmem_max=8388608
```

### 31.2 NLM_F_DUMP 的过滤优化

开启 `NETLINK_GET_STRICT_CHK` 后，可以在 dump 请求中携带过滤条件，减少内核返回的数据量：

```c
/* 只获取特定接口的路由（非全量 dump） */
struct {
    struct nlmsghdr nlh;
    struct rtmsg rtm;
} req = {
    .nlh = {
        .nlmsg_type  = RTM_GETROUTE,
        .nlmsg_flags = NLM_F_REQUEST | NLM_F_DUMP,
    },
    .rtm = {
        .rtm_family = AF_INET,
    },
};
/* 附加 RTA_OIF 过滤指定接口 */
```

### 31.3 批量操作与事务

nftables 通过 NFNL_MSG_BATCH_BEGIN / NFNL_MSG_BATCH_END 支持事务性批量操作：

```
用户态发送:
  NFNL_MSG_BATCH_BEGIN
  NFT_MSG_NEWTABLE{ table "filter" }
  NFT_MSG_NEWCHAIN{ chain "input" }
  NFT_MSG_NEWRULE{ rule ... }
  NFNL_MSG_BATCH_END

内核在 BATCH_END 时原子性提交所有操作（commit）
失败时通过 abort 回滚
```

### 31.4 NETLINK_NO_ENOBUFS 的适用场景

对于仅监控用途的订阅者（如 NetworkManager 监听接口变化），设置此选项避免因缓冲区满导致程序异常：

```c
int val = 1;
setsockopt(fd, SOL_NETLINK, NETLINK_NO_ENOBUFS, &val, sizeof(val));
```

效果：当广播 skb 无法投递到此 socket 时，静默丢弃而不报告 `-ENOBUFS`。

### 31.5 min_dump_alloc 调优

子系统可以在 `netlink_dump_control.min_dump_alloc` 中指定每次 dump 回调期望的最小 skb 大小：

```c
/* rtnetlink 对 link dump 的计算 */
static u32 rtnl_calcit(struct sk_buff *skb, struct nlmsghdr *nlh)
{
    /* 根据接口数量和每个接口的预估大小计算 min_dump_alloc */
    /* 目标：尽量一次 dump 完成，减少 recvmsg 调用次数 */
    return min_t(u32, ..., NLMSG_GOODSIZE);
}
```

---

## 32. 完整架构总览

### 32.1 Netlink 全局架构图

```
+========================================================================+
|                        用户态程序                                       |
|   ip  iproute2  wpa_supplicant  nftables  ethtool  NetworkManager ...  |
+========================================================================+
     |              |              |              |
     | AF_NETLINK   | AF_NETLINK   | AF_NETLINK   | AF_NETLINK
     | NETLINK_ROUTE| NETLINK_GENERIC| NETLINK_NETFILTER| ...
     |              |              |              |
+========================================================================+
|                     内核 Netlink 核心层                                  |
|                   net/netlink/af_netlink.c                              |
|                                                                          |
|  nl_table[0]   nl_table[12]  nl_table[16]   ...  nl_table[31]          |
|  (ROUTE)       (NETFILTER)   (GENERIC)            (最大 32 个)          |
|  +--------+   +----------+  +---------+                                  |
|  |rhashtab|   |rhashtab  |  |rhashtab |                                  |
|  |mc_list |   |mc_list   |  |mc_list  |                                  |
|  |listener|   |listener  |  |listener |                                  |
|  +--------+   +----------+  +---------+                                  |
+========================================================================+
     |              |              |
     |              |              |
+----------+  +-----------+  +---------------------------------------------+
|rtnetlink |  |nfnetlink  |  |        Generic Netlink 框架                  |
|net/core/ |  |net/netfilt|  |        net/netlink/genetlink.c               |
|rtnetlink |  |er/nfnetlin|  |                                              |
|.c        |  |k.c        |  |  genl_fam_idr (IDR)                         |
|          |  |           |  |  ID:16 -> genl_ctrl (内置控制族)             |
| rtnl_msg |  | table[]   |  |  ID:17-1023 -> 动态注册的族                  |
| _handlers|  | (subsys)  |  |                                              |
|          |  |           |  |  +--------+ +--------+ +--------+ +--------+ |
|RTM_NEWLINK|  |CTNETLINK  |  |  |nl80211 | |ethtool | |devlink | |tasksta| |
|RTM_DELLINK|  |NFTABLES   |  |  +--------+ +--------+ +--------+ +--------+ |
|RTM_GETLINK|  |IPSET      |  |                                              |
|RTM_NEWROUTE|  |QUEUE      |  +---------------------------------------------+
|...        |  |...        |
+----------+  +-----------+
```

### 32.2 消息流向汇总

```
方向 1：用户态请求 -> 内核处理
  用户态进程
    sendmsg(AF_NETLINK) -> netlink_sendmsg()
      -> netlink_unicast_kernel() -> nlk->netlink_rcv()
        -> netlink_rcv_skb() -> protocol-specific handler
          -> rtnl_lock() -> doit() -> rtnl_unlock()
          -> netlink_ack() 返回结果

方向 2：内核 dump -> 用户态批量读取
  用户态: recvmsg() [循环]
    内核: netlink_recvmsg()
      -> 若 cb_running: netlink_dump()
        -> cb->dump() [子系统填充数据]
        -> __netlink_sendskb() [放入接收队列]
      -> copy_to_user()

方向 3：内核事件 -> 用户态多播通知
  内核事件（网络设备变化/ARP/路由等）
    -> rtmsg_ifinfo() / neigh_nlmsg_build() / ...
    -> rtnl_notify() / netlink_broadcast()
      -> do_one_broadcast() 对每个订阅者
        -> netlink_broadcast_deliver() [入队]
  用户态订阅者: recvmsg() 接收事件
```

### 32.3 关键设计决策回顾

```
+----------------------------------------------------------+
|               Netlink 协议关键设计决策                    |
+----------------------------------------------------------+
| TLV 编码（nlattr）   --> 向前兼容，新属性旧代码忽略       |
| portid 寻址          --> 无需文件描述符传递，支持多进程   |
| 多播组机制           --> 内核主动推送，无需轮询           |
| Dump 机制            --> 分批返回大量数据，避免内存溢出   |
| genl 多路复用        --> 突破 MAX_LINKS=32 限制           |
| nla_policy 验证      --> 内核侧输入验证，安全边界清晰     |
| netlink_ext_ack      --> 丰富的错误诊断信息               |
| nlmon tap            --> 可观测性，支持 tcpdump 抓包      |
| strict_check         --> 向严格模式迁移，提升安全性       |
| split_ops            --> do/dump 职责分离，策略更精细     |
| rhashtable           --> O(1) 平均时间的 portid 查找      |
| RCU 保护             --> 高并发读取性能                   |
+----------------------------------------------------------+
```

### 32.4 新特性演进时间线

```
内核版本  | 新特性
---------|-----------------------------------------------
2.2      | AF_NETLINK socket 体系建立
2.6      | Generic Netlink 框架 (genetlink.c)
3.7      | nlmon 虚拟接口（pcap 抓包支持）
4.12     | netlink_ext_ack 扩展错误报告
4.20     | NETLINK_GET_STRICT_CHK socket 选项
5.2      | genl_split_ops（do/dump 分离操作结构）
5.10     | netlink_policy_dump（策略信息外部暴露）
5.15+    | 持续优化：RTNL_FLAG_DOIT_UNLOCKED 减少全局锁竞争
```

---

## 总结

Netlink 协议在 Linux 内核中承担了几乎全部的**网络子系统内核/用户态通信**任务。其核心设计要点回顾：

```
+----------------------------------------------------------+
|               Netlink 协议关键设计决策                    |
+----------------------------------------------------------+
| TLV 编码（nlattr）   --> 向前兼容，新属性旧代码忽略       |
| portid 寻址          --> 无需文件描述符传递，支持多进程   |
| 多播组机制           --> 内核主动推送，无需轮询           |
| Dump 机制            --> 分批返回大量数据，避免内存溢出   |
| genl 多路复用        --> 突破 MAX_LINKS=32 限制           |
| nla_policy 验证      --> 内核侧输入验证，安全边界清晰     |
| netlink_ext_ack      --> 丰富的错误诊断信息               |
| nlmon tap            --> 可观测性，支持 tcpdump 抓包      |
+----------------------------------------------------------+
```

Netlink 的演进方向是 Generic Netlink——新的内核子系统应优先使用 genl 框架，配合严格的 `nla_policy` 和 `netlink_ext_ack`，既保证安全性，又提供良好的用户态调试体验。

---

*由 Claude Code 分析生成*

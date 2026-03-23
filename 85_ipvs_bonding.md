# Linux 内核 IPVS/LVS 负载均衡与 Bonding/VLAN/MACVLAN 虚拟网络接口深度分析

> 基于 Linux 内核源码的深度技术分析文档
> 主要参考源码路径：`net/netfilter/ipvs/`、`drivers/net/bonding/`、`net/8021q/`、`drivers/net/macvlan.c`、`drivers/net/ipvlan/`

---

## 目录

1. [IPVS/LVS 概述](#1-ipvslvs-概述)
2. [IPVS 核心数据结构](#2-ipvs-核心数据结构)
3. [IPVS 三种转发模式](#3-ipvs-三种转发模式)
4. [IPVS 调度算法](#4-ipvs-调度算法)
5. [IPVS Netfilter Hook 机制](#5-ipvs-netfilter-hook-机制)
6. [IPVS conntrack 集成](#6-ipvs-conntrack-集成)
7. [Bonding 驱动概述](#7-bonding-驱动概述)
8. [Bonding 核心数据结构](#8-bonding-核心数据结构)
9. [Bonding 七种模式详解](#9-bonding-七种模式详解)
10. [LACP（802.3ad）实现](#10-lacp8023ad实现)
11. [Bonding 故障检测机制](#11-bonding-故障检测机制)
12. [802.1Q VLAN 实现](#12-8021q-vlan-实现)
13. [MACVLAN 实现](#13-macvlan-实现)
14. [IPVLAN 实现](#14-ipvlan-实现)
15. [虚拟网络接口协作场景](#15-虚拟网络接口协作场景)
16. [性能优化与调优要点](#16-性能优化与调优要点)
17. [IPVS 负载均衡算法深度分析](#17-ipvs-负载均衡算法深度分析)
18. [IPVS 连接跟踪与持久化机制](#18-ipvs-连接跟踪与持久化机制)
19. [IPVS 转发模式内核实现细节](#19-ipvs-转发模式内核实现细节)
20. [IPVS 与 nftables/iptables 交互](#20-ipvs-与-nftablesiptables-交互)
21. [LACP 协商状态机深度分析](#21-lacp-协商状态机深度分析)
22. [Bonding 与 VLAN 深度分析](#22-bonding-与-vlan-深度分析)
23. [Team 驱动（新一代 Bonding）](#23-team-驱动新一代-bonding)
24. [IPVS 与 Bonding 协作架构](#24-ipvs-与-bonding-协作架构)
25. [内核网络栈全链路追踪](#25-内核网络栈全链路追踪)

---

## 1. IPVS/LVS 概述

IPVS（IP Virtual Server）是 Linux 内核实现的第四层负载均衡器，也被称为 LVS（Linux Virtual Server）的内核组件。它基于 Netfilter 框架实现，能够将外部请求分发到集群中的真实服务器，对外呈现为一个高可用、高性能的虚拟服务。

```
文件：net/netfilter/ipvs/ip_vs_core.c (第 1-10 行)

IPVS 实现为 Netfilter 之上的模块，支持构建基于服务器集群的高性能、
高可用服务。
```

IPVS 支持三种协议：TCP、UDP、SCTP，以及 ICMP 的特殊处理，同时通过 `CONFIG_IP_VS_IPV6` 支持 IPv6。

### 1.1 整体架构

```
                    客户端 (Client)
                         |
                    [公网 IP / VIP]
                         |
                +--------+--------+
                |    IPVS 负载均衡器  |
                |  (Director/LB)   |
                +--------+--------+
                         |
              +----------+-----------+
              |          |           |
         [RealServer1] [RealServer2] [RealServer3]
           (RS1)         (RS2)         (RS3)
```

### 1.2 Netfilter 位置

IPVS 通过 Netfilter hook 嵌入内核网络栈，注册点位于：

```
NF_INET_LOCAL_IN  (优先级: NF_IP_PRI_NAT_SRC-1)  -> ip_vs_in_hook
NF_INET_LOCAL_OUT (优先级: NF_IP_PRI_NAT_DST+2)  -> ip_vs_in_hook
NF_INET_FORWARD   (优先级: 99)                    -> ip_vs_forward_icmp
NF_INET_LOCAL_IN  (优先级: NF_IP_PRI_NAT_SRC-2)  -> ip_vs_out_hook
NF_INET_FORWARD   (优先级: 100)                   -> ip_vs_out_hook
```

详见 `net/netfilter/ipvs/ip_vs_core.c` 第 2129-2175 行的 `ip_vs_ops4[]` 数组。

---

## 2. IPVS 核心数据结构

IPVS 的核心数据结构定义在 `include/net/ip_vs.h`，这三个结构体构成了 IPVS 运行时的基础骨架。

### 2.1 `ip_vs_service`：虚拟服务

```c
// include/net/ip_vs.h, 第 675-704 行
struct ip_vs_service {
    struct hlist_node   s_list;   /* 普通服务哈希表链接 */
    struct hlist_node   f_list;   /* fwmark 服务哈希表链接 */
    atomic_t            refcnt;   /* 引用计数 */

    u16                 af;       /* 地址族 AF_INET/AF_INET6 */
    __u16               protocol; /* TCP/UDP */
    union nf_inet_addr  addr;     /* 虚拟 IP 地址 (VIP) */
    __be16              port;     /* 虚拟端口 */
    __u32               fwmark;   /* 防火墙标记 */
    unsigned int        flags;    /* 服务状态标志 */
    unsigned int        timeout;  /* 持久化超时 (ticks) */
    __be32              netmask;  /* 持久化分组粒度掩码 */
    struct netns_ipvs   *ipvs;

    struct list_head    destinations;  /* 真实服务器双向链表 */
    __u32               num_dests;     /* 真实服务器数量 */
    struct ip_vs_stats  stats;         /* 统计信息 */

    struct ip_vs_scheduler __rcu *scheduler; /* 绑定的调度器 */
    spinlock_t          sched_lock;    /* 调度数据锁 */
    void                *sched_data;   /* 调度器私有数据 */

    struct ip_vs_pe __rcu *pe;         /* 持久化引擎 */
    int                 conntrack_afmask;
    struct rcu_head     rcu_head;
};
```

`ip_vs_service` 代表一个虚拟服务（VIP:port），是负载均衡的入口点。`flags` 字段中的 `IP_VS_SVC_F_PERSISTENT`（0x0001）表示持久化服务，同一客户端的请求会始终被调度到同一真实服务器。

### 2.2 `ip_vs_dest`：真实服务器

```c
// include/net/ip_vs.h, 第 717-757 行
struct ip_vs_dest {
    struct list_head    n_list;   /* 服务的目标链表 */
    struct hlist_node   d_list;   /* 全局目标哈希表 */

    u16                 af;       /* 地址族 */
    __be16              port;     /* 真实服务器端口 */
    union nf_inet_addr  addr;     /* 真实服务器 IP 地址 */
    volatile unsigned int flags;  /* IP_VS_DEST_F_AVAILABLE 等 */
    atomic_t            conn_flags; /* 连接标志（转发方式） */
    atomic_t            weight;   /* 服务器权重 */
    atomic_t            last_weight; /* 最近权重 */
    __u16               tun_type; /* 隧道类型 */
    __be16              tun_port; /* 隧道端口 */
    __u16               tun_flags;/* 隧道标志 */

    refcount_t          refcnt;   /* 引用计数 */
    struct ip_vs_stats  stats;    /* 统计信息 */

    /* 连接数量与阈值 */
    atomic_t            activeconns;  /* 活跃连接数 */
    atomic_t            inactconns;   /* 非活跃连接数 */
    atomic_t            persistconns; /* 持久化连接数 */
    __u32               u_threshold;  /* 连接上限阈值 */
    __u32               l_threshold;  /* 连接下限阈值 */

    spinlock_t          dst_lock;     /* 目标路由缓存锁 */
    struct ip_vs_dest_dst __rcu *dest_dst; /* 缓存的路由条目 */

    struct ip_vs_service __rcu *svc;  /* 所属虚拟服务 */
    __u16               protocol;     /* TCP/UDP */
    __be16              vport;        /* 虚拟端口 */
    union nf_inet_addr  vaddr;        /* 虚拟 IP */
    __u32               vfwmark;      /* fwmark */
};
```

`ip_vs_dest` 代表一个真实服务器（Real Server）。`conn_flags` 中包含转发方式标志，决定了到该服务器的连接使用哪种转发模式：

```c
// include/uapi/linux/ip_vs.h, 第 82-87 行
#define IP_VS_CONN_F_FWD_MASK   0x0007   /* 转发方式掩码 */
#define IP_VS_CONN_F_MASQ       0x0000   /* 伪装/NAT 模式 */
#define IP_VS_CONN_F_LOCALNODE  0x0001   /* 本地节点 */
#define IP_VS_CONN_F_TUNNEL     0x0002   /* IP 隧道模式 */
#define IP_VS_CONN_F_DROUTE     0x0003   /* 直接路由模式 */
#define IP_VS_CONN_F_BYPASS     0x0004   /* 缓存旁路 */
```

### 2.3 `ip_vs_conn`：连接表项

```c
// include/net/ip_vs.h, 第 563-623 行
struct ip_vs_conn {
    struct hlist_node   c_list;   /* 哈希链表 */
    /* 五元组信息 */
    __be16              cport;    /* 客户端端口 */
    __be16              dport;    /* 目标（真实服务器）端口 */
    __be16              vport;    /* 虚拟服务端口 */
    u16                 af;       /* 地址族 */
    union nf_inet_addr  caddr;    /* 客户端地址 */
    union nf_inet_addr  vaddr;    /* 虚拟地址 */
    union nf_inet_addr  daddr;    /* 目标地址（真实服务器） */
    volatile __u32      flags;    /* 状态标志 */
    __u16               protocol; /* TCP/UDP */
    __u16               daf;      /* 目标地址族 */
    struct netns_ipvs   *ipvs;

    /* 计数器和定时器 */
    refcount_t          refcnt;   /* 引用计数 */
    struct timer_list   timer;    /* 超时定时器 */
    volatile unsigned long timeout; /* 超时时间 */

    /* 状态机 */
    spinlock_t          lock;     /* 状态转换锁 */
    volatile __u16      state;    /* 当前状态 */
    volatile __u16      old_state;/* 旧状态（用于同步触发） */
    __u32               fwmark;   /* 防火墙标记 */

    /* 控制关联 */
    struct ip_vs_conn   *control;    /* 主控连接（FTP 等） */
    atomic_t            n_control;   /* 受控连接数量 */
    struct ip_vs_dest   *dest;        /* 真实服务器 */
    atomic_t            in_pkts;     /* 入方向包计数 */

    /* 转发函数指针（根据转发模式在创建时设置） */
    int (*packet_xmit)(struct sk_buff *skb, struct ip_vs_conn *cp,
                       struct ip_vs_protocol *pp, struct ip_vs_iphdr *iph);

    /* NAT 序列号调整（仅 VS/NAT 使用） */
    struct ip_vs_seq    in_seq;  /* 入方向序列号结构 */
    struct ip_vs_seq    out_seq; /* 出方向序列号结构 */
};
```

连接表（ip_vs_conn）是 IPVS 运行的核心：每个客户端连接对应一个 `ip_vs_conn` 实例。`packet_xmit` 函数指针根据转发模式（NAT/DR/TUN）在连接创建时初始化为对应的发送函数。

### 2.4 `ip_vs_scheduler`：调度器接口

```c
// include/net/ip_vs.h, 第 760-781 行
struct ip_vs_scheduler {
    struct list_head    n_list;    /* 调度器链表 */
    char                *name;     /* 调度器名称（如 "rr", "wlc"） */
    atomic_t            refcnt;    /* 引用计数 */
    struct module       *module;   /* 模块指针 */

    int (*init_service)(struct ip_vs_service *svc);
    void (*done_service)(struct ip_vs_service *svc);
    int (*add_dest)(struct ip_vs_service *svc, struct ip_vs_dest *dest);
    int (*del_dest)(struct ip_vs_service *svc, struct ip_vs_dest *dest);
    int (*upd_dest)(struct ip_vs_service *svc, struct ip_vs_dest *dest);

    /* 核心调度函数：从服务中选择一个目标真实服务器 */
    struct ip_vs_dest* (*schedule)(struct ip_vs_service *svc,
                                   const struct sk_buff *skb,
                                   struct ip_vs_iphdr *iph);
};
```

---

## 3. IPVS 三种转发模式

### 3.1 VS/NAT（网络地址转换）

NAT 模式（`IP_VS_CONN_F_MASQ = 0x0000`）是最完整的转发模式，负载均衡器同时处理请求和响应流量。

```
数据包流向：
                            (修改 DST IP:Port)
Client --> [Director/IPVS] -----------------> RealServer
           VIP:80                             RIP:8080
       <-- [Director/IPVS] <----------------- RealServer
           (修改 SRC IP:Port 还原)
```

**内核实现路径：**
```
ip_vs_in_hook()          [net/netfilter/ipvs/ip_vs_core.c:1907]
  -> ip_vs_schedule()    [选择 RS，建立 conn]
  -> cp->packet_xmit()   [= ip_vs_nat_xmit, 修改 DST IP/Port]

ip_vs_out_hook()         [处理 RS 回包]
  -> ip_vs_out()
  -> snat_handler()      [修改 SRC IP/Port，还原为 VIP]
```

NAT 模式的特点：
- Director 必须是 RS 的默认网关
- 所有流量（进出）均经过 Director
- 支持端口映射（VIP:80 -> RIP:8080）
- Director 成为性能瓶颈

### 3.2 VS/DR（直接路由）

直接路由模式（`IP_VS_CONN_F_DROUTE = 0x0003`）中，Director 仅修改数据帧的 MAC 地址，响应流量由 RS 直接回复客户端。

```
数据包流向：

Client ---> [Director/IPVS]
            修改 DST MAC 为 RS 的 MAC
              |
              v
           [RealServer]
              |（RS 有 VIP 配置在 lo 接口，ARP 禁止对外响应）
              |
              +----------直接回复-----------> Client
```

**核心特点：**
- Director 和所有 RS 必须在同一物理网络（二层可达）
- RS 上需配置 VIP 到 `lo:0` 并禁止 ARP（`arp_ignore=1, arp_announce=2`）
- 响应流量不经过 Director，吞吐量大幅提升
- 不支持端口映射（VIP 和 RIP 端口必须相同）

**连接标志：** `IP_VS_CONN_F_DROUTE = 0x0003`，转发函数为 `ip_vs_dr_xmit()`。

### 3.3 VS/TUN（IP 隧道）

IP 隧道模式（`IP_VS_CONN_F_TUNNEL = 0x0002`）通过 IP-in-IP 封装，将请求包发往 RS，RS 解封装后处理并直接回复客户端。

```
数据包流向：

Client ---> [Director/IPVS]
            外层 IP: Director IP -> RS IP
            内层 IP: Client IP  -> VIP
              |
        (IP-in-IP 隧道传输)
              |
              v
           [RealServer]
              |（解封装 IP-in-IP，处理内层数据包）
              |（RS 配置 VIP 在隧道接口，可跨 L3 路由）
              +----------直接回复-----------> Client
```

**与 DR 的差异：**
- TUN 模式可跨越不同网络（三层路由可达即可）
- RS 需要支持 IP 隧道接口（`ipip` 模块）
- 额外 IP 头部带来约 20 字节开销

**内核实现：** `ip_vs_tunnel_xmit()` 在 `net/netfilter/ipvs/ip_vs_xmit.c` 中实现 IP-in-IP 封装。

### 3.4 三种模式对比

```
+----------+----------+----------+----------+----------+----------+
| 模式     | 转发流量 | 回复流量 | 跨网段   | 端口映射 | 性能     |
+----------+----------+----------+----------+----------+----------+
| NAT      | Director | Director | 支持     | 支持     | 中等     |
| DR       | Director | RS直接   | 不支持   | 不支持   | 高       |
| TUN      | Director | RS直接   | 支持     | 不支持   | 高       |
+----------+----------+----------+----------+----------+----------+
```

---

## 4. IPVS 调度算法

调度算法通过 `ip_vs_scheduler` 接口实现，源文件位于 `net/netfilter/ipvs/` 目录下。

### 4.1 `ip_vs_schedule()` 核心流程

```c
// net/netfilter/ipvs/ip_vs_core.c, 第 439-442 行
struct ip_vs_conn *
ip_vs_schedule(struct ip_vs_service *svc, struct sk_buff *skb,
               struct ip_vs_proto_data *pd, int *ignored,
               struct ip_vs_iphdr *iph)
```

该函数先检查是否有持久化连接模板（`ip_vs_sched_persist`），没有则调用具体调度器的 `schedule()` 方法选择 RS。

### 4.2 主要调度算法

| 算法 | 名称 | 源文件 | 说明 |
|------|------|--------|------|
| rr   | Round Robin | `ip_vs_rr.c` | 轮询，依次选择 |
| wrr  | Weighted RR | `ip_vs_wrr.c` | 加权轮询 |
| lc   | Least Connection | `ip_vs_lc.c` | 最少连接数 |
| wlc  | Weighted LC | `ip_vs_wlc.c` | 加权最少连接（默认） |
| sh   | Source Hash | `ip_vs_sh.c` | 源IP哈希，会话保持 |
| dh   | Destination Hash | `ip_vs_dh.c` | 目标IP哈希 |
| sed  | Shortest Expected Delay | `ip_vs_sed.c` | 最短期望延迟 |
| nq   | Never Queue | `ip_vs_nq.c` | 无空闲不排队 |
| fo   | Failover | `ip_vs_fo.c` | 主备切换 |
| ovf  | Overflow | `ip_vs_ovf.c` | 溢出分发 |

### 4.3 WLC 算法实现要点

加权最少连接（WLC）是默认调度算法，其打分公式为：

```
overhead = (activeconns * 256 + inactconns) / weight
```

选择 overhead 最小的 RS。这个算法在活跃连接和非活跃连接之间使用 256 倍的系数差异，优先考虑活跃连接数的影响。

### 4.4 持久化调度

持久化调度（`IP_VS_SVC_F_PERSISTENT`）通过连接模板实现同一客户端始终被调度到同一 RS：

```c
// net/netfilter/ipvs/ip_vs_core.c, 第 251-415 行
// ip_vs_sched_persist() 函数

/* 非 FTP 连接模板格式：
 * <protocol, caddr/snet, 0, vaddr, vport, daddr, dport>
 * FTP 连接模板格式（端口无关）：
 * <protocol, caddr/snet, 0, vaddr, 0, daddr, 0>
 */
```

---

## 5. IPVS Netfilter Hook 机制

### 5.1 `ip_vs_in_hook()` 详解

```c
// net/netfilter/ipvs/ip_vs_core.c, 第 1906-2088 行
static unsigned int
ip_vs_in_hook(void *priv, struct sk_buff *skb, const struct nf_hook_state *state)
```

处理流程：

```
ip_vs_in_hook()
  |
  +-- skb->ipvs_property 已设置？ -> NF_ACCEPT（避免重复处理）
  |
  +-- 填充 ip_vs_iphdr（五元组解析）
  |
  +-- ICMP 协议？ -> ip_vs_in_icmp()
  |
  +-- 查找协议处理器 ip_vs_proto_data_get()
  |
  +-- 查询现有连接：pp->conn_in_get() -> cp
  |
  +-- 若 cp 不存在：ip_vs_try_to_schedule()
  |     -> ip_vs_schedule() 选择 RS
  |     -> ip_vs_conn_new() 创建新连接项
  |
  +-- 检查 RS 可用性 (IP_VS_DEST_F_AVAILABLE)
  |
  +-- ip_vs_in_stats() 更新统计
  |
  +-- ip_vs_set_state() 状态机转换
  |
  +-- cp->packet_xmit(skb, cp, pp, &iph) -> 转发数据包
  |     根据转发模式调用：
  |     - ip_vs_nat_xmit()     (NAT)
  |     - ip_vs_dr_xmit()      (DR)
  |     - ip_vs_tunnel_xmit()  (TUN)
  |
  +-- ip_vs_sync_conn() 同步连接状态到备机
```

关键代码段（`ip_vs_core.c` 第 2058-2064 行）：

```c
ip_vs_in_stats(cp, skb);
ip_vs_set_state(cp, IP_VS_DIR_INPUT, skb, pd);
if (cp->packet_xmit)
    ret = cp->packet_xmit(skb, cp, pp, &iph);
else {
    IP_VS_DBG_RL("warning: packet_xmit is null");
    ret = NF_ACCEPT;
}
```

### 5.2 Netfilter Hook 注册

IPv4 的 hook 注册通过 `ip_vs_ops4[]` 数组完成（`ip_vs_core.c` 第 2129-2175 行），IPv6 通过 `ip_vs_ops6[]` 完成。`ip_vs_register_hooks()` 函数（第 2227 行）负责将这些 hook 注册到对应的网络命名空间。

```
hook 注册点（IPv4）：
  NF_INET_LOCAL_IN  -> ip_vs_out_hook  (priority: NF_IP_PRI_NAT_SRC-2)
  NF_INET_LOCAL_IN  -> ip_vs_in_hook   (priority: NF_IP_PRI_NAT_SRC-1)
  NF_INET_LOCAL_OUT -> ip_vs_out_hook  (priority: NF_IP_PRI_NAT_DST+1)
  NF_INET_LOCAL_OUT -> ip_vs_in_hook   (priority: NF_IP_PRI_NAT_DST+2)
  NF_INET_FORWARD   -> ip_vs_forward_icmp (priority: 99)
  NF_INET_FORWARD   -> ip_vs_out_hook  (priority: 100)
```

### 5.3 连接查找与并发控制

IPVS 连接表使用哈希表实现，哈希键由五元组（协议、客户端IP、客户端端口、虚拟IP、虚拟端口）计算得出。连接超时通过每个连接的 `struct timer_list timer` 管理。

---

## 6. IPVS conntrack 集成

### 6.1 与 Netfilter conntrack 的关系

IPVS 与 Netfilter conntrack 集成，实现在 `net/netfilter/ipvs/ip_vs_nfct.c`。

### 6.2 `ip_vs_update_conntrack()`

```c
// net/netfilter/ipvs/ip_vs_nfct.c, 第 70-129 行
void
ip_vs_update_conntrack(struct sk_buff *skb, struct ip_vs_conn *cp, int outin)
```

该函数的职责是修改 conntrack 表中的回复方向元组，确保 conntrack 的状态与 IPVS 的 NAT 操作保持一致：

```
Client IP:Port -> VIP:80
  IPVS NAT 后 -> RIP:8080

conntrack reply tuple 需修改为：
  RIP:8080 -> Client IP:Port
（确保回包能够正确匹配 conntrack 并被 IPVS 的 out_hook 处理）
```

关键条件检查（`ip_vs_nfct.c` 第 81 行）：

```c
/* 只有 NAT 模式才需要修改 conntrack */
if (IP_VS_FWD_METHOD(cp) != IP_VS_CONN_F_MASQ)
    return;
```

### 6.3 连接期望与 FTP 支持

`ip_vs_nfct_expect_callback()` 函数（`ip_vs_nfct.c` 第 139 行）处理 conntrack 期望连接的回调，这是 IPVS 支持 FTP active/passive 模式等应用层协议的关键机制。通过期望连接机制，数据通道（FTP DATA）能够被正确地关联到主控连接（FTP CONTROL）。

### 6.4 连接确认

```c
// net/netfilter/ipvs/ip_vs_nfct.c, 第 131-134 行
int ip_vs_confirm_conntrack(struct sk_buff *skb)
{
    return nf_conntrack_confirm(skb);
}
```

IPVS 在合适的时机调用此函数，将新的 conntrack 条目确认并加入哈希表。

---

## 7. Bonding 驱动概述

Linux Bonding 驱动将多个物理网卡绑定为一个逻辑网络接口，提供链路冗余和带宽聚合功能。主文件为 `drivers/net/bonding/bond_main.c`。

Bonding 驱动支持 7 种模式，通过模块参数 `mode` 配置（`bond_main.c` 第 147-150 行）：

```
0: balance-rr      (轮询负载均衡)
1: active-backup   (主备冗余)
2: balance-xor     (XOR 哈希负载均衡)
3: broadcast       (广播模式)
4: 802.3ad         (LACP 动态聚合)
5: balance-tlb     (自适应发送负载均衡)
6: balance-alb     (自适应负载均衡)
```

---

## 8. Bonding 核心数据结构

### 8.1 `bonding`：绑定设备主结构

```c
// include/net/bonding.h, 第 218-275 行
struct bonding {
    struct net_device *dev;                    /* 绑定接口 net_device */
    struct slave __rcu *curr_active_slave;     /* 当前活跃 slave */
    struct slave __rcu *current_arp_slave;     /* 当前 ARP 探测 slave */
    struct slave __rcu *primary_slave;         /* 首选 slave */
    struct bond_up_slave __rcu *usable_slaves; /* 可用 slave 列表 */
    struct bond_up_slave __rcu *all_slaves;    /* 所有 slave 列表 */
    bool     force_primary;
    bool     notifier_ctx;
    s32      slave_cnt;      /* slave 数量（只能通过 attach/detach 修改） */
    int     (*recv_probe)(const struct sk_buff *, struct bonding *,
                          struct slave *);
    spinlock_t mode_lock;    /* 模式相关锁（802.3ad/TLB/ALB 使用） */
    spinlock_t stats_lock;
    u32      send_peer_notif;  /* 发送对端通知计数 */
    u8       igmp_retrans;     /* IGMP 重传次数 */
    /* ... proc 文件系统相关 ... */
    struct list_head bond_list;
    u32 __percpu *rr_tx_counter;   /* balance-rr 每 CPU 发送计数器 */
    struct ad_bond_info ad_info;    /* 802.3ad 信息 */
    struct alb_bond_info alb_info;  /* ALB 信息 */
    struct bond_params params;      /* 参数配置 */
    struct workqueue_struct *wq;    /* 工作队列 */
    /* ... 定时器、锁等 ... */
};
```

### 8.2 `slave`：从设备结构

```c
// include/net/bonding.h, 第 159-191 行
struct slave {
    struct net_device *dev;         /* slave 网络设备（位于首位，便于 panic 调试） */
    struct bonding *bond;           /* 指向 master bonding 结构 */
    int    delay;
    unsigned long last_link_up;     /* 最后一次链路 UP 的 jiffies */
    unsigned long last_tx;          /* 最后发包时间 */
    unsigned long last_rx;          /* 最后收包时间 */
    unsigned long target_last_arp_rx[BOND_MAX_ARP_TARGETS]; /* ARP 目标最后响应时间 */
    s8     link;               /* BOND_LINK_UP/DOWN/FAIL 等 */
    s8     link_new_state;     /* 新链路状态 */
    u8     backup:1,           /* 是否为备用 slave */
           inactive:1,         /* 是否非活跃 */
           rx_disabled:1,      /* RX 是否禁用 */
           should_notify:1,    /* 状态变更需通知 */
           should_notify_link:1; /* 链路变更需通知 */
    u8     duplex;             /* 全双工/半双工 */
    u32    original_mtu;       /* 原始 MTU */
    u32    link_failure_count; /* 链路故障计数 */
    u32    speed;              /* 链路速度 */
    u16    queue_id;           /* 传输队列 ID */
    u8     perm_hwaddr[MAX_ADDR_LEN]; /* 原始 MAC 地址（备份） */
    int    prio;               /* slave 优先级 */
    struct ad_slave_info *ad_info;  /* 802.3ad 信息指针 */
    struct tlb_slave_info tlb_info; /* TLB 信息 */
    struct delayed_work notify_work; /* 延迟通知工作 */
    struct kobject kobj;
    struct rtnl_link_stats64 slave_stats; /* 统计信息 */
};
```

### 8.3 `bond_params`：参数配置

```c
// include/net/bonding.h, 第 120-157 行
struct bond_params {
    int mode;                   /* 绑定模式 0-6 */
    int xmit_policy;            /* 发送哈希策略 */
    int miimon;                 /* MII 监控间隔（毫秒） */
    u8  num_peer_notif;         /* Failover 时发送通知数量 */
    u8  missed_max;             /* 最大丢失 ARP 探测次数 */
    int arp_interval;           /* ARP 监控间隔（毫秒） */
    int arp_validate;           /* ARP 验证模式 */
    int arp_all_targets;        /* ARP 目标验证策略 */
    int fail_over_mac;          /* failover 时 MAC 处理策略 */
    int updelay;                /* 链路 UP 延迟 */
    int downdelay;              /* 链路 DOWN 延迟 */
    int peer_notif_delay;       /* 对端通知延迟 */
    int lacp_active;            /* LACP 激活状态 */
    int lacp_fast;              /* LACP 快速模式 */
    unsigned int min_links;     /* 最小激活链路数 */
    int ad_select;              /* 802.3ad 聚合选择逻辑 */
    char primary[IFNAMSIZ];     /* 首选 slave 名 */
    int primary_reselect;       /* 首选 slave 重选策略 */
    __be32 arp_targets[BOND_MAX_ARP_TARGETS]; /* ARP 探测目标 IP */
    int tx_queues;              /* 最大发送队列数 */
    int all_slaves_active;      /* 所有 slave 接收模式 */
    int resend_igmp;            /* IGMP 成员报告重发次数 */
    int lp_interval;            /* 学习包发送间隔（秒） */
    /* ... */
};
```

---

## 9. Bonding 七种模式详解

### 9.1 Mode 0：balance-rr（轮询均衡）

按顺序轮流使用每个 slave 发送数据包，实现带宽聚合。

```
数据流：
bond0 TX: skb1->eth0, skb2->eth1, skb3->eth0, skb4->eth1 ...
```

使用每 CPU 计数器 `rr_tx_counter` 实现无锁轮询（`bond_main.c` 中 `struct bonding` 第 246 行）。不需要交换机特殊配置，但对于同一 TCP 流的数据包可能因使用不同路径而乱序。

### 9.2 Mode 1：active-backup（主备）

只有一个 slave 处于活跃状态，其余处于备用状态。当活跃 slave 故障时，立即切换到备用 slave。

```
正常状态：    eth0(ACTIVE) -- switch
              eth1(BACKUP) -- switch  (不发送数据)

故障切换：    eth0(FAULT)  -- switch
              eth1(ACTIVE) -- switch  (接管流量)
```

`curr_active_slave` 字段指向当前活跃 slave。切换时发送 Gratuitous ARP 通知交换机更新 MAC 地址表。

### 9.3 Mode 2：balance-xor（XOR 均衡）

使用哈希函数（XOR）将数据包分配到不同 slave：

```
slave_index = hash(src_mac XOR dst_mac) % slave_count
```

配合 `xmit_hash_policy` 参数可使用不同的哈希策略（Layer2/Layer3+4/Layer2+3）。

### 9.4 Mode 3：broadcast（广播）

所有数据包从所有 slave 同时发送，提供容错能力，但不实现负载均衡。适用于需要数据冗余的场景。

### 9.5 Mode 4：802.3ad（LACP 动态聚合）

基于 IEEE 802.3ad 标准的链路聚合控制协议（LACP），详见第 10 节。

### 9.6 Mode 5：balance-tlb（自适应传输负载均衡）

根据各 slave 当前的实际负载自适应分配出站流量，入站流量集中在当前活跃 slave。无需交换机特殊支持。

```
bond0 TX 分配:
  eth0 (低负载) <-- 分配更多出站流量
  eth1 (高负载) <-- 分配较少出站流量

bond0 RX:
  全部通过当前 primary slave 接收
```

### 9.7 Mode 6：balance-alb（自适应负载均衡）

在 balance-tlb 基础上增加了接收负载均衡（Adaptive Load Balancing）。通过 ARP 协商将不同客户端的入站流量分配到不同 slave：

```
bond0 (MAC: AA:BB:CC:DD:EE:FF)
  eth0 --> 部分客户端 ARP 应答使用 eth0's MAC
  eth1 --> 另一部分客户端 ARP 应答使用 eth1's MAC
```

无需交换机支持，但要求所有 slave 必须能够修改 MAC 地址。

---

## 10. LACP（802.3ad）实现

### 10.1 概述

802.3ad 模式的 LACP 实现在 `drivers/net/bonding/bond_3ad.c`，数据结构定义在 `include/net/bond_3ad.h`。

### 10.2 LACPDU 数据结构

```c
// include/net/bond_3ad.h, 第 100-128 行
typedef struct lacpdu {
    u8  subtype;              /* = LACP (= 0x01) */
    u8  version_number;
    u8  tlv_type_actor_info;  /* Actor 信息类型 */
    u8  actor_information_length; /* = 20 */
    __be16 actor_system_priority; /* Actor 系统优先级 */
    struct mac_addr actor_system; /* Actor 系统 MAC */
    __be16 actor_key;         /* Actor 聚合键 */
    __be16 actor_port_priority; /* Actor 端口优先级 */
    __be16 actor_port;        /* Actor 端口号 */
    u8  actor_state;          /* Actor 状态位 */
    u8  reserved_3_1[3];
    /* Partner 信息（相同格式） */
    u8  tlv_type_partner_info;
    u8  partner_information_length; /* = 20 */
    __be16 partner_system_priority;
    struct mac_addr partner_system;
    __be16 partner_key;
    __be16 partner_port_priority;
    __be16 partner_port;
    u8  partner_state;
    u8  reserved_3_2[3];
    /* Collector 信息 */
    u8  tlv_type_collector_info;
    u8  collector_information_length; /* = 16 */
    __be16 collector_max_delay;
    u8  reserved_12[12];
    u8  tlv_type_terminator;
    u8  terminator_length;    /* = 0 */
    u8  reserved_50[50];
} __packed lacpdu_t;
```

LACPDU 通过组播地址 `01:80:C2:00:00:02` 发送（`bond_3ad.c` 第 90-92 行），使用 `ETH_P_SLOW` 协议类型（0x8809）。

### 10.3 Port 和 Aggregator 结构

```c
// include/net/bond_3ad.h, 第 209-250 行
typedef struct port {
    u16 actor_port_number;
    u16 actor_port_priority;
    struct mac_addr actor_system;
    u16 actor_system_priority;
    u16 actor_port_aggregator_identifier;
    bool ntt;                          /* 需要传输标志 */
    u16 actor_admin_port_key;
    u16 actor_oper_port_key;           /* 根据速度和双工编码 */
    u8  actor_admin_port_state;
    u8  actor_oper_port_state;

    struct port_params partner_admin;  /* 管理配置的 partner 参数 */
    struct port_params partner_oper;   /* 运行中的 partner 参数 */

    bool is_enabled;
    /* 状态机变量 */
    u16 sm_vars;
    rx_states_t sm_rx_state;           /* RX 状态机状态 */
    periodic_states_t sm_periodic_state; /* 周期状态机 */
    mux_states_t sm_mux_state;         /* MUX 状态机 */
    tx_states_t sm_tx_state;           /* TX 状态机 */
    /* ... 定时器计数器 ... */
    struct slave *slave;               /* 指向所属 slave */
    struct aggregator *aggregator;     /* 指向聚合器 */
    struct port *next_port_in_aggregator; /* 聚合器内链表 */
    u32 transaction_id;                /* Marker PDU 事务 ID */
    struct lacpdu lacpdu;              /* 将要发送的 LACPDU */
} port_t;
```

### 10.4 Port Key 编码

端口 Key 由速度、双工和用户配置共同编码（`bond_3ad.c` 第 49-59 行）：

```
Port key bit 格式：
  Bit 15-6  : 用户 key (10 bits)    AD_USER_KEY_MASKS   = 0xFFC0
  Bit 5-1   : 速度 (5 bits)          AD_SPEED_KEY_MASKS  = 0x3E
  Bit 0     : 双工 (1 bit)           AD_DUPLEX_KEY_MASKS = 0x01
```

同一聚合组的端口必须具有相同的 Actor Key 和相同的 Partner Key。

### 10.5 状态机

LACP 实现了 4 个状态机（遵循 IEEE 802.3ad 43.4 节）：

```
RX 状态机（ad_rx_machine）：
  AD_RX_INITIALIZE -> AD_RX_PORT_DISABLED -> AD_RX_LACP_DISABLED
  -> AD_RX_EXPIRED -> AD_RX_DEFAULTED -> AD_RX_CURRENT

TX 状态机（ad_tx_machine）：
  AD_TX_DUMMY -> AD_TRANSMIT

MUX 状态机（ad_mux_machine）：
  AD_MUX_DETACHED -> AD_MUX_WAITING -> AD_MUX_ATTACHED
  -> AD_MUX_COLLECTING -> AD_MUX_DISTRIBUTING
  -> AD_MUX_COLLECTING_DISTRIBUTING

Periodic 状态机（ad_periodic_machine）：
  AD_PERIODIC_DUMMY -> AD_NO_PERIODIC -> AD_FAST_PERIODIC
  -> AD_SLOW_PERIODIC -> AD_PERIODIC_TX
```

**定时器参数（`bond_3ad.c` 第 20-31 行）：**

```c
#define AD_FAST_PERIODIC_TIME      1   /* 1 秒 */
#define AD_SLOW_PERIODIC_TIME      30  /* 30 秒 */
#define AD_SHORT_TIMEOUT_TIME      (3*AD_FAST_PERIODIC_TIME)   /* 3 秒 */
#define AD_LONG_TIMEOUT_TIME       (3*AD_SLOW_PERIODIC_TIME)   /* 90 秒 */
#define AD_CHURN_DETECTION_TIME    60  /* 60 秒 */
#define AD_AGGREGATE_WAIT_TIME     2   /* 2 秒 */
```

### 10.6 聚合器选择

`ad_agg_selection_logic()` 函数根据 `ad_select` 参数选择聚合器：

```c
// include/net/bond_3ad.h, 第 25-30 行
enum {
    BOND_AD_STABLE    = 0,  /* 稳定模式：最先选中的聚合器 */
    BOND_AD_BANDWIDTH = 1,  /* 带宽最大的聚合器 */
    BOND_AD_COUNT     = 2,  /* 端口数量最多的聚合器 */
    BOND_AD_PRIO      = 3,  /* 优先级最高的端口 */
};
```

### 10.7 Marker PDU

```c
// include/net/bond_3ad.h, 第 136-149 行
typedef struct bond_marker {
    u8  subtype;                  /* = 0x02 (Marker PDU) */
    u8  version_number;           /* = 0x01 */
    u8  tlv_type;                 /* 0x01=information, 0x02=response */
    u8  marker_length;            /* = 0x16 */
    u16 requester_port;           /* 请求端端口号 */
    struct mac_addr requester_system; /* 请求端系统 MAC */
    u32 requester_transaction_id; /* 事务 ID */
    u16 pad;
    u8  tlv_type_terminator;
    u8  terminator_length;
    u8  reserved_90[90];
} __packed bond_marker_t;
```

Marker PDU 用于确保在重新配置聚合器时没有飞行中的数据包，保证流量切换的一致性。

---

## 11. Bonding 故障检测机制

Bonding 提供两种相互独立的链路故障检测机制。

### 11.1 MII Monitoring（MII 监控）

通过查询网卡 MII（Media Independent Interface）寄存器状态来检测链路是否正常，直接感知物理链路状态。

**配置参数：**
```
miimon=100          # 每 100ms 检查一次链路状态
updelay=200         # 链路 UP 后延迟 200ms 才视为稳定
downdelay=200       # 链路 DOWN 后延迟 200ms 才触发故障转移
use_carrier=1       # 使用 netif_carrier_ok() 而非 MII ioctl
```

**实现路径：**
```
bond_mii_monitor()   [定时器回调，bond_main.c]
  -> bond_check_dev_link()   [检查 carrier 状态]
     -> netif_carrier_ok(slave->dev)
  -> bond_set_slave_link_state()  [更新 slave 链路状态]
  -> bond_miimon_commit()        [提交状态变更]
```

**特点：**
- 能检测物理层故障（光纤断开、接头松动）
- 不能检测网络层/应用层故障
- 检测速度快，延迟低
- 推荐在所有 bonding 模式中使用

### 11.2 ARP Monitoring（ARP 监控）

通过定期发送 ARP 请求并检查是否收到回复来验证链路可达性。

**配置参数（`bond_main.c` 第 176-185 行）：**
```
arp_interval=1000          # 每 1000ms 发送一次 ARP 探测
arp_ip_target=192.168.1.1  # ARP 探测目标（最多 16 个）
arp_validate=none|active|backup|all  # 验证范围
arp_all_targets=any|all    # 所有目标都需响应，还是任意一个响应即可
```

**实现路径：**
```
bond_arp_monitor()   [定时器回调]
  -> bond_send_validate()
     -> arp_send_dst()     [向目标发送 ARP 请求]
  -> bond_arp_rcv()        [接收 ARP 响应时更新 last_arp_rx]
  -> bond_ab_arp_inspect() [检查是否超时]
```

**特点：**
- 能检测端到端的网络可达性
- 可检测交换机/路由器故障
- 对网络层以上的问题敏感
- 不适合 balance-tlb 和 balance-alb 模式（需与 arp_validate 配合）

### 11.3 对比

```
+------------------+------------------+------------------+
| 特性             | MII Monitoring   | ARP Monitoring   |
+------------------+------------------+------------------+
| 检测层次         | 物理层           | 网络层           |
| 检测速度         | 快（100ms 级）   | 较慢（1000ms 级）|
| 交换机故障检测   | 不支持           | 部分支持         |
| 物理断线检测     | 支持             | 延迟较大         |
| 802.3ad 兼容     | 支持             | 不支持           |
| 实现复杂度       | 简单             | 中等             |
+------------------+------------------+------------------+
```

---

## 12. 802.1Q VLAN 实现

### 12.1 VLAN 帧格式

802.1Q 在标准以太帧的 EtherType 字段之前插入 4 字节 VLAN Tag：

```
+--------+--------+------+------+-------+------+------+
| DST MAC| SRC MAC| 0x8100|TCI   |EtherType|Payload|FCS  |
| 6 bytes| 6 bytes| 2 B  | 2 B  | 2 B   | ...  | 4 B  |
+--------+--------+------+------+-------+------+------+
                   ^VLAN  ^Tag Control Information^
                    Proto  PCP(3b)|DEI(1b)|VID(12b)
```

**相关常量（`include/linux/if_vlan.h` 第 16-77 行）：**
```c
#define VLAN_HLEN          4      /* VLAN Tag 额外字节数 */
#define VLAN_ETH_HLEN     18      /* 总以太帧头长度（含 VLAN） */
#define VLAN_ETH_FRAME_LEN 1518   /* 最大帧长（不含 FCS） */
#define VLAN_MAX_DEPTH     8      /* 最大嵌套 VLAN 深度 */
#define VLAN_PRIO_MASK    0xe000  /* Priority Code Point (3 bits) */
#define VLAN_VID_MASK     0x0fff  /* VLAN Identifier (12 bits) */
#define VLAN_N_VID        4096    /* VLAN ID 总数 */
```

### 12.2 核心数据结构

**`vlan_dev_priv`：VLAN 设备私有数据（`include/linux/if_vlan.h` 第 176-196 行）：**

```c
struct vlan_dev_priv {
    unsigned int    nr_ingress_mappings;     /* 入方向优先级映射数 */
    u32             ingress_priority_map[8]; /* 802.1p -> skb 优先级 */
    unsigned int    nr_egress_mappings;      /* 出方向优先级映射数 */
    struct vlan_priority_tci_mapping *egress_priority_map[16]; /* 哈希表 */

    __be16          vlan_proto;    /* VLAN 协议类型（8021Q/8021AD） */
    u16             vlan_id;       /* VLAN ID (1-4094) */
    u16             flags;         /* VLAN_FLAG_* */

    struct net_device *real_dev;   /* 底层物理/绑定设备 */
    netdevice_tracker dev_tracker;

    unsigned char   real_dev_addr[ETH_ALEN]; /* 底层设备 MAC */
    struct proc_dir_entry *dent;
    struct vlan_pcpu_stats __percpu *vlan_pcpu_stats; /* 每 CPU 统计 */
};
```

**`vlan_group`：VLAN 组织结构（`net/8021q/vlan.h` 第 22-27 行）：**

```c
struct vlan_group {
    unsigned int nr_vlan_devs;                /* VLAN 设备数量 */
    struct hlist_node hlist;                  /* 哈希链表 */
    struct net_device *vlan_devices_arrays    /* 二维数组：[协议][分区][VLAN ID] */
        [VLAN_PROTO_NUM][VLAN_GROUP_ARRAY_SPLIT_PARTS];
};
```

`VLAN_GROUP_ARRAY_SPLIT_PARTS = 8`，将 4096 个 VLAN ID 拆分为 8 个分区，每个分区 512 个条目。这种分割避免了为不使用的 VLAN ID 预分配内存（`net/8021q/vlan.h` 第 13-14 行）。

**`vlan_info`：挂载在 `net_device` 上的 VLAN 信息：**

```c
// net/8021q/vlan.h, 第 29-38 行
struct vlan_info {
    struct net_device *real_dev;  /* 底层设备反向引用 */
    struct vlan_group grp;        /* VLAN 分组，用于快速查找 */
    struct list_head vid_list;    /* VID 链表（含引用计数） */
    unsigned int nr_vids;         /* VID 数量 */
    bool auto_vid0;               /* 是否自动添加 VID 0 */
    struct rcu_head rcu;
};
```

### 12.3 VLAN 设备查找

`__vlan_find_dev_deep_rcu()` 是 VLAN 数据包分发的核心函数（`net/8021q/vlan_core.c` 第 76-99 行）：

```c
struct net_device *__vlan_find_dev_deep_rcu(struct net_device *dev,
                                            __be16 vlan_proto, u16 vlan_id)
{
    struct vlan_info *vlan_info = rcu_dereference(dev->vlan_info);

    if (vlan_info) {
        return vlan_group_get_device(&vlan_info->grp, vlan_proto, vlan_id);
    } else {
        /* Bonding/Team 的从设备没有 grp，需要通过 master 查找 */
        struct net_device *upper_dev;
        upper_dev = netdev_master_upper_dev_get_rcu(dev);
        if (upper_dev)
            return __vlan_find_dev_deep_rcu(upper_dev, vlan_proto, vlan_id);
    }
    return NULL;
}
```

注意这里对 Bonding 的特殊处理：Bonding 的 slave 设备本身没有 `vlan_info`，需要向上查找 master bonding 设备的 VLAN 配置。

### 12.4 VLAN 数据包接收

`vlan_do_receive()` 函数（`net/8021q/vlan_core.c` 第 10-73 行）处理带有 VLAN tag 的数据包：

```c
bool vlan_do_receive(struct sk_buff **skbp)
{
    struct sk_buff *skb = *skbp;
    __be16 vlan_proto = skb->vlan_proto;
    u16 vlan_id = skb_vlan_tag_get_id(skb);
    struct net_device *vlan_dev;

    vlan_dev = vlan_find_dev(skb->dev, vlan_proto, vlan_id);
    if (!vlan_dev)
        return false;  /* 没有对应 VLAN 设备，回退处理 */

    skb->dev = vlan_dev;  /* 重定向到 VLAN 虚拟设备 */
    /* 处理 MAC 地址匹配、VLAN header reorder、优先级映射等 */
    skb->priority = vlan_get_ingress_priority(vlan_dev, skb->vlan_tci);
    __vlan_hwaccel_clear_tag(skb);
    /* 更新 per-CPU 统计 */
    return true;
}
```

### 12.5 VLAN 与 Bonding 的层叠关系

```
应用层
  |
VLAN 虚拟设备 (eth0.100, eth0.200)
  |
bond0 (bonding 逻辑设备)
  |        \
eth0       eth1  (物理网卡)
```

VLAN 设备可以建立在 bonding 之上，也可以将 VLAN trunk 口作为 bonding slave。内核通过 `__vlan_find_dev_deep_rcu()` 的递归查找处理这种层叠关系。

---

## 13. MACVLAN 实现

### 13.1 概述

MACVLAN 允许在一个物理网卡上创建多个具有不同 MAC 地址的虚拟网络接口。实现文件：`drivers/net/macvlan.c`。

```
macvlan 架构：
                     物理网卡 eth0
                    (下层设备)
                         |
             +-----------+-----------+
             |           |           |
          macvlan0    macvlan1    macvlan2
          (独立MAC)   (独立MAC)   (独立MAC)
```

### 13.2 `macvlan_dev`：MACVLAN 设备结构

```c
// include/linux/if_macvlan.h, 第 18-38 行
struct macvlan_dev {
    struct net_device  *dev;           /* 本 MACVLAN 设备 */
    struct list_head   list;           /* port->vlans 链表 */
    struct hlist_node  hlist;          /* MAC 哈希表节点 */
    struct macvlan_port *port;         /* 所属 port */
    struct net_device  *lowerdev;      /* 底层设备 */
    netdevice_tracker  dev_tracker;
    void               *accel_priv;    /* 硬件卸载私有数据 */
    struct vlan_pcpu_stats __percpu *pcpu_stats; /* 每 CPU 统计 */

    DECLARE_BITMAP(mc_filter, MACVLAN_MC_FILTER_SZ); /* 组播过滤器 */

    netdev_features_t  set_features;
    enum macvlan_mode  mode;           /* MACVLAN 工作模式 */
    u16                flags;
    unsigned int       macaddr_count;  /* SOURCE 模式的 MAC 数量 */
    u32                bc_queue_len_req; /* 广播队列长度 */
};
```

### 13.3 `macvlan_port`：端口管理结构

```c
// drivers/net/macvlan.c, 第 44-58 行
struct macvlan_port {
    struct net_device   *dev;          /* 底层（实际）设备 */
    struct hlist_head   vlan_hash[MACVLAN_HASH_SIZE]; /* MAC->MACVLAN 哈希表 */
    struct list_head    vlans;         /* 所有 MACVLAN 设备链表 */
    struct sk_buff_head bc_queue;      /* 广播包队列 */
    struct work_struct  bc_work;       /* 广播处理工作 */
    u32                 bc_queue_len_used;
    int                 bc_cutoff;
    u32                 flags;         /* MACVLAN_F_PASSTHRU 等 */
    int                 count;         /* MACVLAN 设备数量 */
    struct hlist_head   vlan_source_hash[MACVLAN_HASH_SIZE]; /* SOURCE 模式 MAC 哈希 */
    DECLARE_BITMAP(bc_filter, MACVLAN_MC_FILTER_SZ);
    DECLARE_BITMAP(mc_filter, MACVLAN_MC_FILTER_SZ);
    unsigned char       perm_addr[ETH_ALEN]; /* 底层设备原始 MAC */
};
```

### 13.4 四种工作模式

MACVLAN 通过 `enum macvlan_mode` 定义四种（实际五种）工作模式：

#### 13.4.1 Private 模式

所有 MACVLAN 设备之间完全隔离，互相不可见。即使是同一底层设备上的 MACVLAN，数据包也必须经过外部交换机才能相互通信。

```
macvlan0  macvlan1  macvlan2   (互相不可见)
    \          |         /
         eth0
           |
    外部交换机（数据需出去再回来）
```

**`macvlan_supports_dest_filter()` 返回 true（`if_macvlan.h` 第 96-103 行）。**

#### 13.4.2 VEPA 模式（Virtual Ethernet Port Aggregator）

同一底层设备上的 MACVLAN 之间的流量会先发送到外部交换机，交换机的 hairpin 功能再将其转发回来。

```
macvlan0  macvlan1  macvlan2
    \          |         /
         eth0
           |
    外部 VEPA 交换机（支持 hairpin 功能）
```

#### 13.4.3 Bridge 模式

同一底层设备上的 MACVLAN 之间可以直接通信，不需要经过外部交换机，类似内部软件交换机。

```c
// drivers/net/macvlan.c, 第 543-560 行
static int macvlan_queue_xmit(struct sk_buff *skb, struct net_device *dev)
{
    const struct macvlan_dev *vlan = netdev_priv(dev);
    const struct macvlan_port *port = vlan->port;
    const struct macvlan_dev *dest;

    if (vlan->mode == MACVLAN_MODE_BRIDGE) {
        /* 在 bridge 模式下，先查找本地目标 MACVLAN */
        dest = macvlan_hash_lookup(port, eth->h_dest);
        if (dest && dest->mode == MACVLAN_MODE_BRIDGE) {
            /* 本地直接转发，不经过外部网络 */
            dev_forward_skb(vlan->lowerdev, skb);
            return NET_XMIT_SUCCESS;
        }
    }
    /* 发往外部网络 */
    skb->dev = vlan->lowerdev;
    return dev_queue_xmit_accel(skb, ...);
}
```

#### 13.4.4 Passthru 模式

底层设备上只能创建一个 MACVLAN 设备，该 MACVLAN 继承底层设备的 MAC 地址并接管所有流量。常用于 SR-IOV VF（虚拟功能）的场景。

### 13.5 接收处理：`macvlan_handle_frame()`

```c
// drivers/net/macvlan.c, 第 452-535 行
static rx_handler_result_t macvlan_handle_frame(struct sk_buff **pskb)
{
    struct macvlan_port *port = macvlan_port_get_rcu(skb->dev);

    if (is_multicast_ether_addr(eth->h_dest)) {
        /* 组播/广播：根据模式决定是否泛洪 */
        if (test_bit(hash, port->bc_filter))
            macvlan_broadcast_enqueue(port, src, skb);
        else if (test_bit(hash, port->mc_filter))
            macvlan_multicast_rx(port, src, skb);
        return RX_HANDLER_PASS;  /* 让上层也处理 */
    }

    /* 单播：查找 MAC 对应的 MACVLAN 设备 */
    if (macvlan_passthru(port))
        vlan = list_first_or_null_rcu(&port->vlans, ...);
    else
        vlan = macvlan_hash_lookup(port, eth->h_dest);

    if (!vlan)
        return RX_HANDLER_PASS;  /* 不属于任何 MACVLAN */

    /* 重定向到对应 MACVLAN 设备 */
    skb->dev = vlan->dev;
    skb->pkt_type = PACKET_HOST;
    return RX_HANDLER_ANOTHER;  /* 重新处理 */
}
```

### 13.6 MAC 地址哈希

MACVLAN 使用 8 位哈希（256 个桶，`MACVLAN_HASH_BITS = 8`）：

```c
// drivers/net/macvlan.c, 第 102-113 行
static u32 macvlan_eth_hash(const unsigned char *addr)
{
    u64 value = get_unaligned((u64 *)addr);
    /* 只取 6 字节有效数据 */
#ifdef __BIG_ENDIAN
    value >>= 16;
#else
    value <<= 16;
#endif
    return hash_64(value, MACVLAN_HASH_BITS);
}
```

---

## 14. IPVLAN 实现

### 14.1 概述

IPVLAN 允许在一个物理网卡上创建多个共享同一 MAC 地址但拥有不同 IP 地址的虚拟接口。源码位于 `drivers/net/ipvlan/`。

```
IPVLAN 架构：
      ipvlan0(IP1)  ipvlan1(IP2)  ipvlan2(IP3)
           \              |             /
                     eth0 (共享 MAC)
```

### 14.2 核心数据结构

```c
// drivers/net/ipvlan/ipvlan.h, 第 62-102 行
struct ipvl_dev {
    struct net_device  *dev;         /* IPVLAN 设备 */
    struct list_head   pnode;        /* port->ipvlans 链表 */
    struct ipvl_port   *port;        /* 所属端口 */
    struct net_device  *phy_dev;     /* 底层物理设备 */
    struct list_head   addrs;        /* IP 地址链表 */
    struct ipvl_pcpu_stats __percpu *pcpu_stats;
    DECLARE_BITMAP(mac_filters, IPVLAN_MAC_FILTER_SIZE);
};

struct ipvl_addr {
    struct ipvl_dev  *master;        /* 指向所属 IPVLAN 设备 */
    union {
        struct in6_addr ip6;         /* IPv6 地址 */
        struct in_addr  ip4;         /* IPv4 地址 */
    } ipu;
    struct hlist_node hlnode;        /* IP 哈希表节点（port 级别） */
    struct list_head  anode;         /* 设备 IP 地址链表节点 */
    ipvl_hdr_type     atype;         /* IPVL_IPV4/IPV6/ARP/ICMPV6 */
    struct rcu_head   rcu;
};

struct ipvl_port {
    struct net_device  *dev;          /* 底层设备 */
    possible_net_t     pnet;
    struct hlist_head  hlhead[IPVLAN_HASH_SIZE]; /* IP 地址哈希表 */
    spinlock_t         addrs_lock;
    struct list_head   ipvlans;       /* IPVLAN 设备链表 */
    u16                mode;          /* 工作模式 */
    u16                flags;
    struct work_struct wq;
    struct sk_buff_head backlog;
    int                count;
    struct ida         ida;
    netdevice_tracker  dev_tracker;
};
```

### 14.3 两种工作模式

IPVLAN 通过 `ipvlan_set_port_mode()` 函数（`ipvlan_main.c` 第 10-60 行）切换模式。

#### 14.3.1 L2 模式（IPVLAN_MODE_L2）

工作在第二层，IPVLAN 设备响应 ARP 请求。数据包在同一底层设备的 IPVLAN 之间可以直接本地交换。

```
入站数据包路由：
  底层设备 eth0 收包
    -> ipvlan_handle_frame()
      -> 解析 L2/L3 头部
      -> 查找目标 IP 对应的 IPVLAN 设备
      -> 本地交付或转发到上层协议栈
```

#### 14.3.2 L3 模式（IPVLAN_MODE_L3）

工作在第三层，IPVLAN 设备不响应 ARP（设置了 `IFF_NOARP` 标志，见 `ipvlan_main.c` 第 21-24 行），路由表决定数据包走向。

```c
// drivers/net/ipvlan/ipvlan_main.c, 第 21-24 行
if (nval == IPVLAN_MODE_L3 || nval == IPVLAN_MODE_L3S) {
    err = dev_change_flags(ipvlan->dev,
                           flags | IFF_NOARP, extack);
}
```

L3 模式适合需要细粒度 IP 路由控制的场景，如容器网络。

#### 14.3.3 L3S 模式（IPVLAN_MODE_L3S）

L3S（L3 with Symmetric/iptables support）在 L3 基础上通过 Netfilter 注册（`ipvlan_l3s_register()`），使得 iptables/nftables 规则能够正确处理 IPVLAN 流量。

### 14.4 IP 地址哈希查找

```c
// drivers/net/ipvlan/ipvlan_core.c, 第 89-100 行
static struct ipvl_addr *ipvlan_ht_addr_lookup4(const struct ipvl_port *port,
                                                __be32 addr4)
{
    struct ipvl_addr *addr;
    u8 hash = ipvlan_get_v4_hash(addr4);

    hlist_for_each_entry_rcu(addr, &port->hlhead[hash], hlnode)
        if (addr->atype == IPVL_IPV4 && addr->ip4addr.s_addr == addr4)
            return addr;
    return NULL;
}
```

使用 `jhash_1word()` 计算 IPv4 地址的哈希值，哈希表大小为 256（`IPVLAN_HASH_SIZE`）。

### 14.5 MACVLAN vs IPVLAN 对比

```
+------------------+-----------------------+-----------------------+
| 特性             | MACVLAN               | IPVLAN                |
+------------------+-----------------------+-----------------------+
| 分配基础         | 独立 MAC 地址         | 独立 IP 地址          |
| MAC 地址         | 每个设备唯一          | 共享底层设备 MAC      |
| ARP             | 独立响应 ARP          | L2: 独立 / L3: 禁用   |
| 使用场景         | 虚拟机网络仿真        | 容器网络（高密度）    |
| 交换机 MAC 学习  | 需要学习多个 MAC      | 只需学习一个 MAC      |
| 同网段通信       | Bridge 模式支持       | L2 模式支持           |
| iptables 支持    | 完整支持              | L3S 模式支持          |
| 底层限制         | 无特殊限制            | 不适合混杂模式        |
+------------------+-----------------------+-----------------------+
```

---

## 15. 虚拟网络接口协作场景

### 15.1 IPVS + MACVLAN 场景

在云计算环境中，MACVLAN 为虚拟机提供独立网络接口，IPVS 运行在宿主机上提供服务负载均衡：

```
                     +--[VM1: 192.168.1.10]
                     |   macvlan0 (MAC:AA)
物理机 eth0 --------+
  (IPVS 运行)        |   macvlan1 (MAC:BB)
                     +--[VM2: 192.168.1.20]

外部访问 VIP:80 -> IPVS DR 模式 -> VM1/VM2 直接回包
```

### 15.2 IPVS + Bonding + VLAN 场景（数据中心典型部署）

```
                         IPVS 负载均衡器
                              |
                           bond0            (802.3ad LACP)
                          /      \
                        eth0    eth1         (物理链路，双上行)
                          |      |
                      [核心交换机]            (支持 LACP)
                      /    |    \
                   RS1    RS2   RS3          (真实服务器)
                (bond0.100/200 VLAN 隔离不同服务)
```

```
RS1 VLAN 配置：
  bond0      -> 管理网络
  bond0.100  -> 服务网络 VLAN 100
  bond0.200  -> 服务网络 VLAN 200
```

### 15.3 IPVLAN L3 模式 + IPVS（Kubernetes 场景）

```
Node1:
  eth0 (物理接口)
    |
  ipvlan0 (Pod A, IP: 10.0.1.2)
  ipvlan1 (Pod B, IP: 10.0.1.3)

kube-proxy (IPVS mode):
  VIP: 10.96.0.1:80 -> Pod A/B via IPVS NAT
```

Kubernetes 的 kube-proxy 在 IPVS 模式下使用 `ipset` 管理地址集合，并将 VIP 配置在 dummy 网络接口上，通过 IPVS 将 ClusterIP 流量调度到各 Pod。

### 15.4 整体数据流示意

```
入站数据包处理路径：
  NIC 硬件接收
    -> NAPI 轮询
    -> netif_receive_skb()
    -> rx_handler（MACVLAN/IPVLAN 注册的处理器）
    -> vlan_do_receive()（剥离 VLAN tag）
    -> Netfilter PRE_ROUTING
    -> IPVS in_hook（查找/创建连接，选择 RS）
    -> 转发函数（修改地址/封装隧道）
    -> 路由决策
    -> 发往 RS
```

---

## 16. 性能优化与调优要点

### 16.1 IPVS 调优

**连接表大小：**
```bash
# 查看当前连接表大小
cat /proc/sys/net/ipv4/vs/conn_max

# 连接表使用哈希桶，默认大小通过 ip_vs_conn_tab_size 控制
# include/net/ip_vs.h 第 44 行：extern int ip_vs_conn_tab_size;
```

**统计机制：**

IPVS 使用每 CPU 统计（`ip_vs_cpu_stats`）避免锁竞争，通过 `ip_vs_est_kt_data` 中的估算线程周期性汇总（`ip_vs_core.c` 相关代码）。估算周期为 2 秒（`IPVS_EST_NTICKS = 50` 个 tick，每 tick `(2*HZ)/50`）。

**IPVS 连接同步（高可用）：**

通过 `ip_vs_sync_conn()` 将连接状态同步到备机，仅 Master 角色的 IPVS 实例触发同步（`ip_vs_core.c` 第 2080 行）：

```c
if (ipvs->sync_state & IP_VS_STATE_MASTER)
    ip_vs_sync_conn(ipvs, cp, pkts);
```

### 16.2 Bonding 调优

**LACP 速率选择：**
- `lacp_fast=1`：1 秒发送一次 LACPDU（快速检测，3 秒超时）
- `lacp_fast=0`：30 秒发送一次（慢速，90 秒超时）
- 生产环境建议使用 `lacp_fast=1`

**发送哈希策略（`xmit_hash_policy`）：**

```
layer2:       仅基于 MAC 地址（适合 ARP/广播密集场景）
layer3+4:     基于 IP + 传输层端口（推荐，同一 TCP 流不乱序）
layer2+3:     MAC + IP 结合哈希
encap-layer3+4: 支持 VXLAN/GRE 等封装协议的内部头部哈希
```

**最小链路数（min_links）：**

```bash
# 当活跃 slave 数量低于此阈值时，bond0 关闭 carrier
# 避免只有单路径时仍然对外提供服务（可能丢包）
echo 2 > /sys/class/net/bond0/bonding/min_links
```

### 16.3 VLAN 调优

**硬件 VLAN 卸载：**

现代网卡支持硬件 VLAN 过滤，减少软件处理开销：

```c
// net/8021q/vlan_core.c, 第 169-178 行
static bool vlan_hw_filter_capable(const struct net_device *dev, __be16 proto)
{
    if (proto == htons(ETH_P_8021Q) &&
        dev->features & NETIF_F_HW_VLAN_CTAG_FILTER)
        return true;
    if (proto == htons(ETH_P_8021AD) &&
        dev->features & NETIF_F_HW_VLAN_STAG_FILTER)
        return true;
    return false;
}
```

当 `NETIF_F_HW_VLAN_CTAG_FILTER` 功能可用时，通过 `ndo_vlan_rx_add_vid()` 将 VLAN ID 下推到硬件过滤器，网卡只接收感兴趣的 VLAN 帧，减少软件处理量。

**VLAN per-CPU 统计：**

```c
// include/linux/if_vlan.h, 第 123-132 行
struct vlan_pcpu_stats {
    u64_stats_t  rx_packets;
    u64_stats_t  rx_bytes;
    u64_stats_t  rx_multicast;
    u64_stats_t  tx_packets;
    u64_stats_t  tx_bytes;
    struct u64_stats_sync syncp;
    u32          rx_errors;
    u32          tx_dropped;
};
```

使用 `u64_stats_t` 和 `u64_stats_sync` 在 64 位平台实现无锁统计，在 32 位平台提供 seqcount 保护。

### 16.4 MACVLAN 广播优化

MACVLAN 使用两级组播过滤器（`bc_filter` 和 `mc_filter` 位图，`macvlan_port` 结构体第 55-56 行）。广播包通过工作队列（`bc_work`）异步处理，避免在 softirq 上下文中做大量克隆操作：

```c
// drivers/net/macvlan.c, 第 351-384 行
static void macvlan_broadcast_enqueue(struct macvlan_port *port,
                                      const struct macvlan_dev *src,
                                      struct sk_buff *skb)
{
    // 将广播包克隆后放入 bc_queue
    // 通过 queue_work(system_dfl_wq, &port->bc_work) 异步处理
}
```

广播队列长度受 `bc_queue_len_used`（由所有 MACVLAN 设备的 `bc_queue_len_req` 汇总）控制，超出后丢弃，避免内存耗尽。

---

## 17. IPVS 负载均衡算法深度分析

### 17.1 Round Robin（RR）算法

RR 算法是最简单的调度算法，实现位于 `net/netfilter/ipvs/ip_vs_rr.c`。

**核心数据结构：**

RR 调度器不需要额外的私有数据结构，直接利用 `ip_vs_service.sched_data` 存储当前调度到的目标链表指针（`ip_vs_rr.c` 第 27 行）：

```c
// net/netfilter/ipvs/ip_vs_rr.c, 第 25-29 行
static int ip_vs_rr_init_svc(struct ip_vs_service *svc)
{
    svc->sched_data = &svc->destinations;
    return 0;
}
```

**调度核心逻辑（`ip_vs_rr.c` 第 51-97 行）：**

```c
static struct ip_vs_dest *
ip_vs_rr_schedule(struct ip_vs_service *svc, const struct sk_buff *skb,
                  struct ip_vs_iphdr *iph)
{
    struct list_head *p;
    struct ip_vs_dest *dest, *last;
    int pass = 0;

    spin_lock_bh(&svc->sched_lock);
    p = (struct list_head *) svc->sched_data;
    last = dest = list_entry(p, struct ip_vs_dest, n_list);

    do {
        list_for_each_entry_continue_rcu(dest,
                                         &svc->destinations,
                                         n_list) {
            /* 跳过超载和权重为 0 的节点 */
            if (!(dest->flags & IP_VS_DEST_F_OVERLOAD) &&
                atomic_read(&dest->weight) > 0)
                goto out;  /* 找到候选，跳出 */
            if (dest == last)
                goto stop;
        }
        pass++;
    } while (pass < 2 && p != &svc->destinations);
    /* ... */
out:
    svc->sched_data = &dest->n_list;  /* 更新下一次调度起点 */
    spin_unlock_bh(&svc->sched_lock);
    return dest;
}
```

**关键设计点：**
- 使用 `svc->sched_lock` 保护调度状态，保证并发安全
- `list_for_each_entry_continue_rcu` 从上次位置继续遍历，实现轮询
- 最多遍历两轮（`pass < 2`），避免在所有节点都不可用时死循环
- 权重为 0 的节点被视为静默（quiesced），不接受新连接

**RR 算法适用场景：**
- 所有真实服务器性能相当
- 请求处理时间相对均匀
- 不需要会话保持

### 17.2 Weighted Round Robin（WRR）算法

WRR 算法在 RR 基础上引入权重，实现位于 `net/netfilter/ipvs/ip_vs_wrr.c`。

**WRR 调度状态（`ip_vs_wrr.c` 第 59-65 行）：**

```c
struct ip_vs_wrr_mark {
    struct ip_vs_dest *cl;  /* 当前位置（目标节点或链表头） */
    int cw;                 /* 当前权重阈值 */
    int mw;                 /* 最大权重 - (di - 1) */
    int di;                 /* 权重步长（所有权重的最大公约数） */
    struct rcu_head rcu_head;
};
```

**WRR 算法原理：**

WRR 通过多轮遍历实现权重分配：

```
假设 3 台服务器权重为：RS1=5, RS2=3, RS3=1
GCD(5,3,1) = 1 = di
最大权重 mw = 5 - (1-1) = 5

调度序列：
  pass 1 (cw=5): RS1
  pass 2 (cw=4): RS1
  pass 3 (cw=3): RS1, RS2
  pass 4 (cw=2): RS1, RS2
  pass 5 (cw=1): RS1, RS2, RS3
  (重复)

实际顺序: RS1, RS1, RS1, RS2, RS1, RS2, RS1, RS2, RS3 ...
RS1 分配 5/9 请求, RS2 分配 3/9, RS3 分配 1/9
```

**`ip_vs_wrr_schedule` 核心（`ip_vs_wrr.c` 第 158-230 行）：**

```c
static struct ip_vs_dest *
ip_vs_wrr_schedule(struct ip_vs_service *svc, const struct sk_buff *skb,
                   struct ip_vs_iphdr *iph)
{
    struct ip_vs_wrr_mark *mark = svc->sched_data;

    spin_lock_bh(&svc->sched_lock);
    dest = mark->cl;
    while (1) {
        list_for_each_entry_continue_rcu(dest,
                                         &svc->destinations, n_list) {
            if (!(dest->flags & IP_VS_DEST_F_OVERLOAD) &&
                atomic_read(&dest->weight) >= mark->cw)
                goto found;
        }
        /* 一轮结束，降低阈值 */
        mark->cw -= mark->di;
        if (mark->cw <= 0) {
            mark->cw = mark->mw;  /* 重置到最高权重 */
            /* 检查是否已完成最后一轮 */
        }
    }
found:
    mark->cl = dest;
    spin_unlock_bh(&svc->sched_lock);
    return dest;
}
```

### 17.3 Least Connection（LC）算法

LC 算法选择当前活跃连接数最少的服务器，实现位于 `net/netfilter/ipvs/ip_vs_lc.c`。

**调度公式：**

```
overhead(dest) = activeconns(dest) * 256 + inactconns(dest)
```

选择 overhead 最小的目标。活跃连接数（`activeconns`）是处于 ESTABLISHED 等活跃状态的连接，非活跃连接数（`inactconns`）是处于 TIME_WAIT 等状态的连接。256 倍系数使活跃连接优先级更高。

### 17.4 Weighted Least Connection（WLC）算法

WLC 是 IPVS 的**默认调度算法**，实现位于 `net/netfilter/ipvs/ip_vs_wlc.c`。

**调度核心（`ip_vs_wlc.c` 第 27-84 行）：**

```c
static struct ip_vs_dest *
ip_vs_wlc_schedule(struct ip_vs_service *svc, const struct sk_buff *skb,
                   struct ip_vs_iphdr *iph)
{
    struct ip_vs_dest *dest, *least;
    int loh, doh;

    /* 找第一个可用目标作为初始候选 */
    list_for_each_entry_rcu(dest, &svc->destinations, n_list) {
        if (!(dest->flags & IP_VS_DEST_F_OVERLOAD) &&
            atomic_read(&dest->weight) > 0) {
            least = dest;
            loh = ip_vs_dest_conn_overhead(least);
            goto nextstage;
        }
    }
    return NULL;

nextstage:
    /* 遍历剩余目标，使用交叉乘法避免浮点运算 */
    list_for_each_entry_continue_rcu(dest, &svc->destinations, n_list) {
        if (dest->flags & IP_VS_DEST_F_OVERLOAD)
            continue;
        doh = ip_vs_dest_conn_overhead(dest);
        /* 比较 loh/least->weight vs doh/dest->weight */
        /* 等价于：loh * dest->weight > doh * least->weight */
        if ((__s64)loh * atomic_read(&dest->weight) >
            (__s64)doh * atomic_read(&least->weight)) {
            least = dest;
            loh = doh;
        }
    }
    return least;
}
```

**`ip_vs_dest_conn_overhead` 函数：**

```c
// include/net/ip_vs.h
static inline int ip_vs_dest_conn_overhead(struct ip_vs_dest *dest)
{
    return (atomic_read(&dest->activeconns) << 8) +
            atomic_read(&dest->inactconns);
}
```

**WLC 的优势：**
- 综合考虑连接数和服务器处理能力（权重）
- 动态适应服务器负载变化
- 对长连接友好
- 使用整数乘法避免除法开销

### 17.5 Source Hashing（SH）算法

SH 算法基于客户端源 IP（和可选的端口）将请求始终路由到同一服务器，实现位于 `net/netfilter/ipvs/ip_vs_sh.c`。

**哈希表结构（`ip_vs_sh.c` 第 53-70 行）：**

```c
struct ip_vs_sh_bucket {
    struct ip_vs_dest __rcu *dest;  /* 对应的真实服务器 */
};

/* 哈希表大小：默认 256 个桶（可通过 CONFIG_IP_VS_SH_TAB_BITS 配置） */
#define IP_VS_SH_TAB_BITS    8
#define IP_VS_SH_TAB_SIZE    (1 << IP_VS_SH_TAB_BITS)  /* = 256 */

struct ip_vs_sh_state {
    struct rcu_head      rcu_head;
    struct ip_vs_sh_bucket buckets[IP_VS_SH_TAB_SIZE];
};
```

**哈希键计算（`ip_vs_sh.c` 第 82-96 行）：**

```c
static inline unsigned int
ip_vs_sh_hashkey(int af, const union nf_inet_addr *addr,
                 __be16 port, unsigned int offset)
{
    __be32 addr_fold = addr->ip;
#ifdef CONFIG_IP_VS_IPV6
    if (af == AF_INET6)
        addr_fold = addr->ip6[0] ^ addr->ip6[1] ^
                    addr->ip6[2] ^ addr->ip6[3];
#endif
    /* port 可选（通过 IP_VS_SVC_F_SCHED_SH_PORT 标志启用） */
    return (offset + hash_32(ntohs(port) + ntohl(addr_fold),
                             IP_VS_SH_TAB_BITS)) &
            IP_VS_SH_TAB_MASK;
}
```

**哈希桶分配（`ip_vs_sh_reassign`，`ip_vs_sh.c` 第 161-203 行）：**

```c
static int ip_vs_sh_reassign(struct ip_vs_sh_state *s,
                              struct ip_vs_service *svc)
{
    /* 按权重分配 256 个哈希桶到各真实服务器 */
    /* 权重为 w 的服务器分配约 w / sum_weights * 256 个桶 */
    for (i = 0; i < IP_VS_SH_TAB_SIZE; i++) {
        dest = list_entry(p, struct ip_vs_dest, n_list);
        RCU_INIT_POINTER(b->dest, dest);
        if (++d_count >= atomic_read(&dest->weight)) {
            p = p->next;
            d_count = 0;
        }
        b++;
    }
}
```

**Fallback 机制：**

当服务标志设置了 `IP_VS_SVC_F_SCHED_SH_FALLBACK` 时，如果目标服务器不可用，会从原始哈希位置开始环形查找下一个可用服务器（`ip_vs_sh_get_fallback`，`ip_vs_sh.c` 第 119-156 行）。

**SH 算法适用场景：**
- 缓存服务器集群（同一客户端请求命中同一缓存节点）
- 需要会话保持但不要求严格持久化的场景
- 与 `IP_VS_SVC_F_SCHED_SH_PORT` 结合可实现基于五元组的会话保持

### 17.6 Locality-Based Least Connection（LBLC）算法

LBLC 算法主要用于缓存集群，实现于 `net/netfilter/ipvs/ip_vs_lblc.c`。

**算法伪代码（`ip_vs_lblc.c` 第 19-35 行注释）：**

```
if cachenode[dest_ip] is null then
    n, cachenode[dest_ip] <- {weighted least-conn node};
else
    n <- cachenode[dest_ip];
    if (n is dead) OR
       (n.conns > n.weight AND
        there is a node m with m.conns < m.weight/2) then
        n, cachenode[dest_ip] <- {weighted least-conn node};

return n;
```

**核心数据结构（`ip_vs_lblc.c` 第 87-113 行）：**

```c
/* 目标 IP -> 真实服务器 的映射条目 */
struct ip_vs_lblc_entry {
    struct hlist_node   list;
    int                 af;       /* 地址族 */
    union nf_inet_addr  addr;     /* 目标 IP 地址 */
    struct ip_vs_dest   *dest;    /* 映射的真实服务器 */
    unsigned long       lastuse;  /* 最后使用时间（用于 GC） */
    struct rcu_head     rcu_head;
};

/* 哈希表 */
struct ip_vs_lblc_table {
    struct rcu_head     rcu_head;
    struct hlist_head   bucket[IP_VS_LBLC_TAB_SIZE]; /* 1024 个桶 */
    struct timer_list   periodic_timer; /* GC 定时器 */
    unsigned long       last_use;
    int                 entries;    /* 当前条目数 */
    int                 max_size;   /* 最大条目数 */
    atomic_t            entries_dec;
    int                 rover;      /* GC 轮询位置 */
    int                 counter;    /* 触发全量 GC 的计数 */
    bool                dead;
};
```

**GC 机制：**
- 超过 6 小时（`ENTRY_TIMEOUT = 6*60*HZ`）未使用的条目会被标记为候选淘汰
- 超过 24 小时（`DEFAULT_EXPIRATION = 24*60*60*HZ`）未使用的条目被强制清除
- 每 60 秒触发一次部分 GC，每 30 次部分 GC 后触发一次全量 GC

### 17.7 调度算法对比总结

```
+--------+----------+-----------+----------+----------+----------+
| 算法   | 会话保持 | 动态感知  | 权重支持 | 复杂度   | 适用场景 |
+--------+----------+-----------+----------+----------+----------+
| RR     | 无       | 无        | 无       | O(n)     | 均质集群 |
| WRR    | 无       | 无        | 有       | O(n)     | 异构集群 |
| LC     | 无       | 连接数    | 无       | O(n)     | 长连接   |
| WLC    | 无       | 连接数    | 有       | O(n)     | 通用场景 |
| SH     | 源IP     | 无        | 有       | O(1)     | 缓存集群 |
| DH     | 目标IP   | 无        | 有       | O(1)     | Web代理  |
| LBLC   | 目标IP   | 连接数    | 有       | O(1)+GC  | CDN缓存  |
+--------+----------+-----------+----------+----------+----------+
```

---

## 18. IPVS 连接跟踪与持久化机制

### 18.1 连接表哈希结构

IPVS 连接表实现于 `net/netfilter/ipvs/ip_vs_conn.c`，使用哈希表组织。

**哈希键设计：**

```c
/* 五元组哈希：协议 + 客户端IP + 客户端端口 + 虚拟IP + 虚拟端口 */
/* ip_vs_conn.c 中的 ip_vs_conn_hashkey() 函数 */

static inline unsigned int
ip_vs_conn_hashkey(struct netns_ipvs *ipvs, int af, unsigned proto,
                   const union nf_inet_addr *addr, __be16 port)
{
    /* 使用 jhash2 计算哈希值 */
    /* 哈希表大小由 ip_vs_conn_tab_bits 决定（默认 12 位，4096 桶） */
}
```

**连接表并发控制：**

```
连接查找路径（热路径，无锁）：
  ip_vs_conn_in_get()
    -> RCU 读侧临界区
    -> 哈希表查找
    -> refcount 引用计数保护

连接创建路径（需加锁）：
  ip_vs_conn_new()
    -> 分配 ip_vs_conn 内存
    -> 初始化 packet_xmit 函数指针
    -> ip_vs_bind_dest() 绑定真实服务器
    -> 加入哈希表（需持 tab_lock[hash]）
    -> 启动定时器
```

### 18.2 TCP 状态机

IPVS 为 TCP 连接维护完整的状态机，定义于 `net/netfilter/ipvs/ip_vs_proto_tcp.c`。

```
TCP 状态机状态：
  IP_VS_TCP_S_NONE       = 0
  IP_VS_TCP_S_ESTABLISHED = 1
  IP_VS_TCP_S_SYN_SENT   = 2
  IP_VS_TCP_S_SYN_RECV   = 3
  IP_VS_TCP_S_FIN_WAIT   = 4
  IP_VS_TCP_S_TIME_WAIT  = 5
  IP_VS_TCP_S_CLOSE      = 6
  IP_VS_TCP_S_CLOSE_WAIT = 7
  IP_VS_TCP_S_LAST_ACK   = 8
  IP_VS_TCP_S_LISTEN     = 9
  IP_VS_TCP_S_SYNACK     = 10

各状态默认超时（秒）：
  ESTABLISHED: 900 (15分钟)
  SYN_RECV:    45
  FIN_WAIT:    120
  TIME_WAIT:   120
  CLOSE:       10
  LAST_ACK:    30
```

状态机转换图：

```
                  SYN
NONE ---------> SYN_RECV ---------> ESTABLISHED
                   |                    |
                   | SYN+ACK           | FIN
                   v                    v
               SYNACK              FIN_WAIT
                                       |
                                       | FIN+ACK
                                       v
                                   TIME_WAIT
                                       |
                                       | (超时)
                                       v
                                     CLOSE
```

### 18.3 持久化连接机制深度解析

持久化连接（Persistent Connections）允许将同一客户端的多个连接始终调度到同一真实服务器，通过"连接模板"实现。

**连接模板（Connection Template）：**

连接模板是一种特殊的 `ip_vs_conn` 对象，用于代表一个客户端 IP（或网段）与真实服务器的绑定关系：

```c
/* 模板与普通连接的区别：
 * - 普通连接: cp->flags & IP_VS_CONN_F_TEMPLATE == 0
 * - 连接模板: cp->flags & IP_VS_CONN_F_TEMPLATE == 1
 * - 模板的 cport/vport 为 0（端口无关）
 * - 模板的超时时间等于 svc->timeout（持久化超时）
 */
```

**持久化调度流程（`ip_vs_core.c` 第 251-415 行）：**

```
ip_vs_sched_persist() 调用路径：
  1. 构造连接模板查找键：
     <protocol, snet(客户端IP & netmask), 0, vaddr, vport, *, *>

  2. ip_vs_ct_in_get(&param)
     -> 在连接表中查找现有模板

  3. 若模板存在且目标服务器有效：
     -> 使用模板绑定的目标服务器
     -> 创建新的普通连接条目 ip_vs_conn_new()
     -> 关联到模板: cp->control = ct

  4. 若模板不存在或目标无效：
     -> 调用 svc->scheduler->schedule() 选择新的 RS
     -> 创建新模板 ip_vs_conn_new()（含 IP_VS_CONN_F_TEMPLATE 标志）
     -> 创建新的普通连接条目
```

**持久化粒度控制：**

通过 `svc->netmask` 控制持久化的粒度，支持按子网（而不是单个客户端IP）共享模板：

```
netmask = 255.255.255.255  -> 每个客户端 IP 独立的模板
netmask = 255.255.255.0    -> 同一 /24 子网共享一个模板
netmask = 0.0.0.0          -> 所有客户端共享一个模板（相当于 sticky）
```

### 18.4 连接同步（Cluster HA）

IPVS 提供连接同步机制，将主节点的连接表实时同步到备节点，实现无中断故障切换。

**同步架构：**

```
主节点 (MASTER)                    备节点 (BACKUP)
  ip_vs_sync_conn()   --UDP组播-->  ip_vs_sync_process_message()
  每 N 个包同步一次                    重建连接表条目
  仅同步 ESTABLISHED 状态              不执行实际转发
```

**同步触发条件（`ip_vs_core.c`）：**

```c
if (ipvs->sync_state & IP_VS_STATE_MASTER)
    ip_vs_sync_conn(ipvs, cp, pkts);
```

`pkts` 是当前连接的包计数，可通过 `sync_threshold` 控制同步频率。

**同步消息格式：**

同步消息通过 UDP 组播发送（默认组播地址 `224.0.0.81`，端口 `8848`），消息体包含：
- 连接五元组信息
- 当前状态
- 超时剩余时间
- 目标服务器信息

---

## 19. IPVS 转发模式内核实现细节

### 19.1 NAT 模式发送函数 `ip_vs_nat_xmit`

NAT 发送函数实现了 DNAT（目标地址转换），核心逻辑位于 `net/netfilter/ipvs/ip_vs_xmit.c`。

**NAT 转发关键步骤（`ip_vs_xmit.c` 第 760-854 行）：**

```
ip_vs_nat_xmit()
  |
  +-- __ip_vs_get_out_rt()   查找到目标服务器的路由
  |   - IP_VS_RT_MODE_LOCAL | IP_VS_RT_MODE_NON_LOCAL | IP_VS_RT_MODE_RDR
  |
  +-- 检查目标是否是本机地址（local = 1 表示目标在本地）
  |
  +-- skb_ensure_writable()  确保数据包可写（COW）
  |
  +-- pp->dnat_handler()      协议层 DNAT 处理
  |   对于 TCP：修改目的端口，更新 TCP 校验和
  |   对于 UDP：修改目的端口，更新 UDP 校验和
  |
  +-- ip_hdr(skb)->daddr = cp->daddr.ip   修改目的 IP
  +-- ip_send_check()         更新 IP 头校验和
  |
  +-- ip_vs_nat_send_or_cont()
      - 设置 skb->ipvs_property = 1（避免重复处理）
      - 调用 ip_vs_update_conntrack()（更新 conntrack 回复元组）
      - NF_HOOK(NF_INET_LOCAL_OUT, ..., dst_output)  重新走出站路径
```

**ip_vs_nat_send_or_cont 实现（`ip_vs_xmit.c` 第 651-679 行）：**

```c
static inline int ip_vs_nat_send_or_cont(int pf, struct sk_buff *skb,
                                          struct ip_vs_conn *cp, int local)
{
    int ret = NF_STOLEN;

    skb->ipvs_property = 1;
    if (likely(!(cp->flags & IP_VS_CONN_F_NFCT)))
        ip_vs_notrack(skb);   /* 不跟踪此包 */
    else
        ip_vs_update_conntrack(skb, cp, 1);  /* 更新 conntrack */

    /* 处理早期解复用的 socket 关联 */
    if (!local || cp->vport != cp->dport ||
        !ip_vs_addr_equal(cp->af, &cp->vaddr, &cp->daddr))
        ip_vs_drop_early_demux_sk(skb);

    if (!local) {
        skb_forward_csum(skb);
        if (skb->dev)
            skb_clear_tstamp(skb);
        /* 重新经过 LOCAL_OUT hook 链，走出站路径 */
        NF_HOOK(pf, NF_INET_LOCAL_OUT, cp->ipvs->net, NULL, skb,
                NULL, skb_dst(skb)->dev, dst_output);
    } else
        ret = NF_ACCEPT;  /* 目标在本地，让上层处理 */

    return ret;
}
```

### 19.2 DR 模式发送函数 `ip_vs_dr_xmit`

DR 模式只修改以太网帧的目标 MAC 地址，不改变任何 IP/TCP/UDP 头部：

```
DR 模式数据包修改：
  原始帧：
    [Eth 头: SRC=LB_MAC, DST=LB_MAC] [IP: SRC=Client, DST=VIP] [TCP]

  修改后：
    [Eth 头: SRC=LB_MAC, DST=RS_MAC] [IP: SRC=Client, DST=VIP] [TCP]
                          ^^^^^^^^
                          只改这里
```

**关键约束：**
- `cp->daddr.ip` 必须与 VIP 在同一 L2 域（ARP 可达）
- RS 必须在 loopback 接口配置 VIP，并设置 ARP 抑制
- 不支持端口重映射（VIP 端口必须等于 RIP 端口）

### 19.3 TUN 模式发送函数 `ip_vs_tunnel_xmit`

TUN 模式在原始数据包外层封装一个新的 IP 头：

```
封装前：
  [IP: SRC=Client, DST=VIP] [TCP: SRC=cport, DST=vport] [Payload]

封装后（IPIP 隧道）：
  [IP: SRC=LB_IP, DST=RS_IP]  [IP: SRC=Client, DST=VIP] [TCP] [Payload]
  外层头                         内层头（原始包）

封装后（GUE 隧道）：
  [IP: SRC=LB_IP, DST=RS_IP] [UDP] [GUE头] [原始 IP 包]

封装后（GRE 隧道）：
  [IP: SRC=LB_IP, DST=RS_IP] [GRE头] [原始 IP 包]
```

**TUN 模式隧道类型（`ip_vs_xmit.c` 相关）：**

```c
/* 隧道类型由 dest->tun_type 字段决定 */
#define IP_VS_CONN_F_TUNNEL_TYPE_IPIP  0  /* 传统 IP-in-IP */
#define IP_VS_CONN_F_TUNNEL_TYPE_GUE   1  /* Generic UDP Encapsulation */
#define IP_VS_CONN_F_TUNNEL_TYPE_GRE   2  /* Generic Routing Encapsulation */
```

**隧道发送准备（`ip_vs_xmit.c` 第 618-633 行）：**

```c
static inline int ip_vs_tunnel_xmit_prepare(struct sk_buff *skb,
                                             struct ip_vs_conn *cp)
{
    int ret = NF_ACCEPT;

    skb->ipvs_property = 1;
    if (unlikely(cp->flags & IP_VS_CONN_F_NFCT))
        ret = ip_vs_confirm_conntrack(skb);  /* 先确认 conntrack */
    if (ret == NF_ACCEPT) {
        nf_reset_ct(skb);          /* 清除 conntrack 引用 */
        skb_forward_csum(skb);     /* 更新校验和 */
        if (skb->dev)
            skb_clear_tstamp(skb); /* 清除时间戳 */
    }
    return ret;
}
```

**MTU 处理：**

TUN 模式需要额外处理 MTU 问题（封装增加了头部开销）：

```
实际可用 MTU（IPIP）= 外层链路 MTU - sizeof(struct iphdr)
                     = 1500 - 20 = 1480 字节

实际可用 MTU（GUE）  = 外层链路 MTU - sizeof(iphdr) - sizeof(udphdr) - sizeof(guehdr)
                     = 1500 - 20 - 8 - 4 = 1468 字节
```

---

## 20. IPVS 与 nftables/iptables 的交互

### 20.1 IPVS 在 Netfilter 框架中的位置

IPVS 的 hook 注册在特定的优先级，与 iptables/nftables 的相对位置决定了数据包处理顺序。

**优先级关系图（IPv4 LOCAL_IN 链）：**

```
优先级（数值越小越先执行）：
  NF_IP_PRI_CONNTRACK_DEFRAG = -400  (连接跟踪 - 碎片重组)
  NF_IP_PRI_RAW              = -300  (raw 表)
  NF_IP_PRI_SELINUX_FIRST    = -225  (SELinux)
  NF_IP_PRI_CONNTRACK        = -200  (连接跟踪)
  NF_IP_PRI_MANGLE           = -150  (mangle 表)
  NF_IP_PRI_NAT_DST          = -100  (DNAT)
  NF_IP_PRI_FILTER           =    0  (filter 表)
  NF_IP_PRI_SECURITY         =   50  (安全策略)
  NF_IP_PRI_NAT_SRC          =  100  (SNAT)
  ---
  IPVS ip_vs_out_hook        =   98  (NF_IP_PRI_NAT_SRC - 2)
  IPVS ip_vs_in_hook         =   99  (NF_IP_PRI_NAT_SRC - 1)
```

**关键含义：**

在 LOCAL_IN 链上，`ip_vs_in_hook` 的优先级（99）在 `NF_IP_PRI_NAT_SRC`（100）之前执行，在 iptables filter 表（0）之后执行。这意味着：

1. iptables/nftables 的 filter 规则先执行 - 可以用 DROP 丢弃不需要的包
2. IPVS 在 SNAT 之前执行 - 避免 SNAT 修改了 IPVS 需要匹配的源地址

### 20.2 IPVS 与 iptables NAT 的共存

当 IPVS 和 iptables NAT 规则同时存在时，需要小心配置。

**常见问题：iptables MASQUERADE 覆盖 IPVS SNAT**

```
问题场景：
  iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

  IPVS NAT 模式回包：
    RS -> Director: SRC=RS_IP, DST=Client_IP
    IPVS out_hook 将 SRC 改为 VIP
    然后...
    iptables MASQUERADE 又将 SRC 改为 eth0 的 IP !!!
    -> 客户端收到的包 SRC IP 错误
```

**解决方案：**

```bash
# 方法 1: 对 IPVS 流量跳过 MASQUERADE
iptables -t nat -A POSTROUTING -m ipvs --ipvs -j ACCEPT

# 方法 2: 使用 mark 标记，IPVS 流量不 MASQUERADE
iptables -t nat -A POSTROUTING ! --match mark --mark 0x1 -o eth0 -j MASQUERADE
```

### 20.3 nftables 与 IPVS

nftables 与 IPVS 可以共存，nftables 通过 `nf_tables` 核心框架注册 hook，其优先级系统与 iptables 相同。

**在 nftables 中匹配 IPVS 流量：**

```nft
# nftables 暂不提供直接的 ipvs 匹配器
# 可以通过 fwmark 间接配合

# IPVS 配置：
# ipvsadm -A -t 192.168.1.100:80 -s wlc -M 255.255.255.0
# ipvsadm -a -t 192.168.1.100:80 -r 10.0.0.1:80 -m

# nftables 可通过监控连接状态表实现协作：
table ip filter {
    chain forward {
        type filter hook forward priority 0;
        ct state established,related accept
        # IPVS 转发的包不会经过此处（DR/TUN 直接发出）
    }
}
```

### 20.4 IPVS 与 conntrack 的精细控制

**`ip_vs_notrack`：禁止 conntrack 跟踪：**

对于性能敏感的场景（如 DR 模式），可以禁止 conntrack 跟踪 IPVS 管理的连接，减少 conntrack 开销：

```c
/* 在 ip_vs_xmit.c 的各发送函数中：
 * 如果未设置 IP_VS_CONN_F_NFCT 标志，则调用 ip_vs_notrack()
 * 设置 skb->mark 使 conntrack 不跟踪此包
 */
static inline void ip_vs_notrack(struct sk_buff *skb)
{
#if IS_ENABLED(CONFIG_NF_CONNTRACK)
    struct nf_conn *ct = nf_ct_get(skb, &(enum ip_conntrack_info){0});
    if (!ct || !nf_ct_is_template(ct)) {
        skb->_nfct = IP_CT_UNTRACKED;
        __nf_ct_set_status(skb, IP_CT_UNTRACKED);
    }
#endif
}
```

**通过 sysctl 控制 conntrack 行为：**

```bash
# 启用 IPVS conntrack 支持（允许与 iptables conntrack 联动）
sysctl net.ipv4.vs.conntrack=1

# 关闭 conntrack 支持（性能优化，不兼容 iptables NAT）
sysctl net.ipv4.vs.conntrack=0
```

---

## 21. LACP 协商状态机深度分析

### 21.1 状态机驱动机制

LACP 状态机由 `bond_3ad_state_machine_handler()` 函数驱动，通过工作队列定期执行（`bond_3ad.c`）。

**调用链：**

```
bonding 初始化
  -> bond_3ad_initiate_agg_selection()
  -> 注册 bond->ad_work 延迟工作队列

定时器触发（每 AD_TIMER_INTERVAL = 100ms）：
  bond_3ad_state_machine_handler()
    -> bond_for_each_slave() 遍历所有 slave
       -> ad_rx_machine()       RX 状态机
       -> ad_periodic_machine() 周期发送状态机
       -> ad_mux_machine()      MUX 状态机
       -> ad_tx_machine()       TX 状态机
    -> ad_agg_selection_logic() 聚合器选择
```

### 21.2 RX 状态机详解

RX 状态机处理接收到的 LACPDU 并维护 Partner 信息（`bond_3ad.c` 第 1239-1395 行）。

**状态转换图（完整版）：**

```
                  BEGIN=true
                      |
                      v
              +------------------+
              | AD_RX_INITIALIZE |
              +------------------+
                      |
              port.is_enabled?
              /              \
           yes                no
            |                  |
            v                  v
    +----------------+  +---------------------+
    | AD_RX_EXPIRED  |  | AD_RX_PORT_DISABLED |
    +----------------+  +---------------------+
            |                  |
    timer==0|          LACP enabled?
            |           /         \
            v         yes           no
    +-----------------+           +---------------------+
    | AD_RX_DEFAULTED |           | AD_RX_LACP_DISABLED |
    +-----------------+           +---------------------+
            |
    receive LACPDU
            |
            v
    +----------------+
    | AD_RX_CURRENT  |
    +----------------+
            |
    timer==0(long timeout)
            |
            v
    +----------------+
    | AD_RX_EXPIRED  |  -> 进入 EXPIRED，使用短超时重试
    +----------------+
```

**AD_RX_CURRENT 状态处理（`bond_3ad.c` 第 1302-1395 行）：**

```c
case AD_RX_CURRENT:
    /* 更新 partner 操作参数 */
    __update_selected(lacpdu, port);
    __update_ntt(lacpdu, port);
    __record_pdu(lacpdu, port);
    port->sm_rx_timer_counter = __ad_timer_to_ticks(
        AD_CURRENT_WHILE_TIMER,
        (port->actor_oper_port_state & LACP_STATE_LACP_TIMEOUT));
    port->actor_oper_port_state &= ~LACP_STATE_EXPIRED;
    break;
```

**`__update_selected` 函数：**

该函数检查收到的 LACPDU 中 Actor 信息是否与本地记录的 Partner 操作参数一致（`bond_3ad.c` 第 616-633 行）。如果以下任何参数发生变化，则清除 `AD_PORT_SELECTED` 标志，触发重新协商：

```c
// 关键比较字段（bond_3ad.c 第 624-630 行）：
if (ntohs(lacpdu->actor_port) != partner->port_number ||
    ntohs(lacpdu->actor_port_priority) != partner->port_priority ||
    !MAC_ADDRESS_EQUAL(&lacpdu->actor_system, &partner->system) ||
    ntohs(lacpdu->actor_system_priority) != partner->system_priority ||
    ntohs(lacpdu->actor_key) != partner->key ||
    (lacpdu->actor_state & LACP_STATE_AGGREGATION) !=
    (partner->port_state & LACP_STATE_AGGREGATION))
{
    port->sm_vars &= ~AD_PORT_SELECTED;
}
```

### 21.3 MUX 状态机详解

MUX 状态机控制端口的收集（Collecting）和分发（Distributing）能力（`bond_3ad.c` 第 1024-1228 行）。

**状态转换与 slave 行为：**

```
AD_MUX_DETACHED:
  - slave 不可用于收发
  - actor_state: ~SYNCHRONIZATION, ~COLLECTING, ~DISTRIBUTING

AD_MUX_WAITING:
  - 等待 wait_while_timer（AD_AGGREGATE_WAIT_TIME = 2秒）
  - 确保同一聚合组的所有端口都就绪

AD_MUX_ATTACHED:
  - actor_state: SYNCHRONIZATION=1, COLLECTING=0, DISTRIBUTING=0
  - 已加入聚合器但不接收/发送数据

AD_MUX_COLLECTING:
  - actor_state: SYNCHRONIZATION=1, COLLECTING=1, DISTRIBUTING=0
  - 可以接收数据包（uncoupled_control 模式）

AD_MUX_DISTRIBUTING:
  - actor_state: SYNCHRONIZATION=1, COLLECTING=0, DISTRIBUTING=1
  - 可以发送数据包（uncoupled_control 模式）

AD_MUX_COLLECTING_DISTRIBUTING:
  - actor_state: SYNCHRONIZATION=1, COLLECTING=1, DISTRIBUTING=1
  - 完全激活状态（默认 coupled_control 模式）
```

**`coupled_control` vs `uncoupled_control`（`bond_3ad.c` 第 1088-1094 行）：**

```c
case AD_MUX_ATTACHED:
    if ((port->sm_vars & AD_PORT_SELECTED) &&
        (port->partner_oper.port_state & LACP_STATE_SYNCHRONIZATION) &&
        !__check_agg_selection_timer(port)) {
        if (port->aggregator->is_active) {
            int state = AD_MUX_COLLECTING_DISTRIBUTING;  /* 默认 */
            if (!bond->params.coupled_control)
                state = AD_MUX_COLLECTING;  /* uncoupled 模式先只收 */
            port->sm_mux_state = state;
        }
    }
```

### 21.4 聚合器选择逻辑

`ad_agg_selection_logic()` 函数（`bond_3ad.c`）根据 `ad_select` 参数从多个聚合器中选择活跃聚合器：

**带宽计算（`bond_3ad.c` 第 779-845 行）：**

```c
static u32 __get_agg_bandwidth(struct aggregator *aggregator)
{
    int nports = __agg_active_ports(aggregator);
    u32 bandwidth = 0;

    if (nports) {
        switch (__get_link_speed(aggregator->lag_ports)) {
        case AD_LINK_SPEED_1MBPS:    bandwidth = nports;          break;
        case AD_LINK_SPEED_10MBPS:   bandwidth = nports * 10;     break;
        case AD_LINK_SPEED_100MBPS:  bandwidth = nports * 100;    break;
        case AD_LINK_SPEED_1000MBPS: bandwidth = nports * 1000;   break;
        case AD_LINK_SPEED_10000MBPS:bandwidth = nports * 10000;  break;
        case AD_LINK_SPEED_25000MBPS:bandwidth = nports * 25000;  break;
        case AD_LINK_SPEED_40000MBPS:bandwidth = nports * 40000;  break;
        case AD_LINK_SPEED_100000MBPS:bandwidth= nports * 100000; break;
        /* ... 更高速率 ... */
        }
    }
    return bandwidth;
}
```

**聚合器选择策略对比：**

```
BOND_AD_STABLE（默认）：
  - 保持当前活跃聚合器不变
  - 只有在当前聚合器无活跃端口时才切换
  - 优点：稳定，减少流量中断
  - 缺点：可能不是带宽最大的

BOND_AD_BANDWIDTH：
  - 始终选择总带宽最大的聚合器
  - 可能频繁切换（不稳定）
  - 适合确保最大吞吐量的场景

BOND_AD_COUNT：
  - 选择活跃端口数最多的聚合器
  - 通常与 BANDWIDTH 结果相近（等速链路时完全一致）

BOND_AD_PRIO：
  - 选择端口优先级之和最小的聚合器（优先级越小越优先）
  - 允许用户通过端口优先级精确控制聚合器选择
```

### 21.5 LACP 报文发送流程

LACPDU 发送实现于 `ad_lacpdu_send()` 函数（`bond_3ad.c` 第 927-961 行）：

```c
static int ad_lacpdu_send(struct port *port)
{
    struct slave *slave = port->slave;
    struct sk_buff *skb;
    struct lacpdu_header *lacpdu_header;

    skb = dev_alloc_skb(sizeof(struct lacpdu_header));

    /* 统计计数 */
    atomic64_inc(&SLAVE_AD_INFO(slave)->stats.lacpdu_tx);
    atomic64_inc(&BOND_AD_INFO(slave->bond).stats.lacpdu_tx);

    skb->dev = slave->dev;        /* 从 slave 物理接口发出 */
    skb->protocol = PKT_TYPE_LACPDU;
    skb->priority = TC_PRIO_CONTROL;  /* 高优先级 */

    lacpdu_header = skb_put(skb, sizeof(struct lacpdu_header));

    /* 目标 MAC：LACP 组播地址 01:80:C2:00:00:02 */
    ether_addr_copy(lacpdu_header->hdr.h_dest, lacpdu_mcast_addr);
    /* 源 MAC：slave 的永久 MAC 地址（用于识别回环 LACPDU） */
    ether_addr_copy(lacpdu_header->hdr.h_source, slave->perm_hwaddr);
    lacpdu_header->hdr.h_proto = PKT_TYPE_LACPDU;  /* 0x8809 */

    lacpdu_header->lacpdu = port->lacpdu;  /* 复制当前 LACPDU 内容 */

    dev_queue_xmit(skb);
    return 0;
}
```

---

## 22. Bonding 与 VLAN 深度分析

### 22.1 VLAN over Bond（VLAN 建在 Bond 之上）

这是最常见的配置方式，VLAN 子接口建立在 bond 接口之上：

```
应用层
  |
bond0.100 (VLAN 100 接口, IP: 10.100.0.1/24)
bond0.200 (VLAN 200 接口, IP: 10.200.0.1/24)
  |
bond0     (Bonding 逻辑接口, 无 IP)
  |        |
eth0      eth1   (物理接口，发送带 VLAN tag 的 trunk 帧)
  |        |
[LACP 汇聚到交换机]
```

**配置步骤：**

```bash
# 创建 bond 接口
ip link add bond0 type bond mode 802.3ad lacp_rate fast

# 添加 slave
ip link set eth0 master bond0
ip link set eth1 master bond0

# 创建 VLAN 子接口（在 bond0 之上）
ip link add link bond0 name bond0.100 type vlan id 100
ip link add link bond0 name bond0.200 type vlan id 200

# 配置 IP
ip addr add 10.100.0.1/24 dev bond0.100
ip addr add 10.200.0.1/24 dev bond0.200

ip link set bond0 up
ip link set bond0.100 up
ip link set bond0.200 up
```

**数据流向（发送）：**

```
应用写数据（VLAN 100）
  -> bond0.100 设备
     -> vlan_dev_hard_start_xmit()
        -> 给 skb 添加 VLAN tag（vlan_id=100）
        -> 调用 dev_queue_xmit(skb, bond0)
           -> bond 选择 slave（hash 或 LACP）
              -> 发送到 eth0 或 eth1（带 802.1Q tag）
```

**数据流向（接收）：**

```
物理网卡收到带 tag 的帧
  -> eth0/eth1 硬件 VLAN 卸载（如果支持）
     -> skb->vlan_tci 被填充，vlan_proto 设置
  -> bond_handle_frame()（bond 的 rx_handler）
     -> 向上传递到 bond0
        -> __netif_receive_skb()
           -> vlan_do_receive()
              -> 根据 vlan_id 找到 bond0.100
              -> skb->dev = bond0.100
           -> 上层协议栈处理
```

### 22.2 Bond over VLAN（Bond 建在 VLAN 之上）

这种配置将 VLAN 子接口作为 bonding 的 slave：

```
应用层
  |
bond0     (Bonding 逻辑接口, IP: 10.100.0.1/24)
  |        |
eth0.100  eth1.100   (VLAN 100 子接口)
  |        |
eth0      eth1   (物理接口)
```

**内核处理差异：**

这种模式在实际应用中较少见，且存在一些限制：
- VLAN 帧标签在进入 bonding 之前已被剥离
- bonding 的 slave 链路检测基于 VLAN 接口状态
- ARP 广播的处理需要特别注意

**VLAN over Bond 与 Bond over VLAN 对比：**

```
+------------------+------------------------+------------------------+
| 特性             | VLAN over Bond         | Bond over VLAN         |
+------------------+------------------------+------------------------+
| 常见程度         | 非常常见               | 较少见                 |
| 交换机配置       | 交换机配 trunk 到两个口| 复杂（每 VLAN 独立 LAG）|
| 故障切换         | Bond 层面透明切换      | 各 VLAN 独立切换       |
| LACP 协商        | 一个 LACP 实例         | 每 VLAN 独立 LACP 实例 |
| 带宽             | 所有 VLAN 共享聚合带宽 | 各 VLAN 独立带宽       |
| 适用场景         | 数据中心主机接入       | 特殊隔离需求           |
+------------------+------------------------+------------------------+
```

### 22.3 Bonding 的 VLAN 感知机制

Bonding 驱动对 VLAN 有特殊处理，实现于 `drivers/net/bonding/bond_main.c`。

**VLAN 注册：**

当在 bond 接口上创建 VLAN 子接口时，内核通过 `ndo_vlan_rx_add_vid()` 通知 bond 驱动，bond 驱动会将 VLAN ID 同步到所有 slave 接口（如果 slave 支持硬件 VLAN 过滤）。

**slave 切换时的 VLAN 处理：**

在 active-backup 模式下，当 slave 发生切换时，bonding 驱动需要确保新活跃 slave 正确配置了 VLAN：

```
slave 故障切换：
  bond_select_active_slave()
    -> 通知新活跃 slave
    -> bond_set_slave_active_flags()
    -> 对每个 VLAN 发送 Gratuitous ARP
       bond_send_validate() -> arp_send_dst() * VLAN_COUNT
```

### 22.4 QinQ（802.1ad）双标签

Linux 内核支持 QinQ（802.1ad 或 double tagging），允许在 VLAN tag 外再套一层 VLAN tag：

```
QinQ 帧格式：
+--------+--------+-------+------+-------+------+------+------+
| DST MAC| SRC MAC| 0x88A8| SVID | 0x8100| CVID |EType |Payload|
|        |        | S-Tag |      | C-Tag |      |      |       |
+--------+--------+-------+------+-------+------+------+------+

SVID = Service VLAN ID（运营商 VLAN）
CVID = Customer VLAN ID（客户 VLAN）
```

**Linux 中的 QinQ 配置：**

```bash
# 外层 VLAN（S-Tag，使用 802.1ad 协议）
ip link add link bond0 name bond0.100 type vlan \
    protocol 802.1ad id 100

# 内层 VLAN（C-Tag，建在外层 VLAN 之上）
ip link add link bond0.100 name bond0.100.200 type vlan \
    protocol 802.1q id 200
```

---

## 23. Team 驱动（新一代 Bonding）

### 23.1 Team 驱动概述

Team 驱动是 Linux 内核中比传统 Bonding 更现代的链路聚合驱动，由 Jiri Pirko 开发，首次出现在 Linux 3.3 内核。源码位于 `drivers/net/team/`。

**Team 与 Bonding 的主要区别：**

```
+-------------------+---------------------------+---------------------------+
| 特性              | Bonding                   | Team                      |
+-------------------+---------------------------+---------------------------+
| 用户空间接口      | sysfs + /proc             | Generic Netlink (genl)    |
| 配置灵活性        | 预定义 7 种模式           | 可插拔模式                |
| BPF 支持          | 有限                      | 负载均衡模式支持 BPF      |
| 统计信息          | 基本统计                  | 丰富的 per-hash 统计      |
| 内核复杂度        | 单一大文件                | 模块化设计                |
| 生产环境使用      | 广泛                      | 较少（NetworkManager 支持)|
+-------------------+---------------------------+---------------------------+
```

### 23.2 Team 核心数据结构

**`team_port` 结构（`include/linux/if_team.h` 第 28-71 行）：**

```c
struct team_port {
    struct net_device *dev;     /* slave 设备 */
    struct hlist_node hlist;    /* 在启用端口哈希链表中的节点 */
    struct list_head  list;     /* 在普通链表中的节点 */
    struct team      *team;     /* 所属 team */
    int               index;    /* 启用端口的索引；禁用时为 -1 */

    bool linkup;                /* 当前链路状态 */

    struct {
        bool linkup;
        u32  speed;
        u8   duplex;
    } state;                    /* 从内核获取的链路状态 */

    struct {
        bool linkup;
        bool linkup_enabled;
    } user;                     /* 用户空间设置的状态 */

    struct {
        unsigned char dev_addr[MAX_ADDR_LEN]; /* 原始 MAC 地址 */
        unsigned int  mtu;
    } orig;                     /* 成为端口前的原始值 */

    s32  priority;              /* 端口优先级（值越小优先级越高） */
    u16  queue_id;              /* 传输队列 ID */
    long mode_priv[];           /* 模式私有数据（柔性数组） */
};
```

**`team` 主结构（`include/linux/if_team.h` 第 188-230 行）：**

```c
struct team {
    struct net_device *dev;
    struct team_pcpu_stats __percpu *pcpu_stats;
    const struct header_ops *header_ops_cache;

    int en_port_count;          /* 启用的端口数量 */
    struct hlist_head en_port_hlist[TEAM_PORT_HASHENTRIES]; /* 启用端口哈希表 */

    struct list_head port_list; /* 所有端口链表 */

    struct list_head option_list;
    struct list_head option_inst_list;

    struct rcu_head  rcu;
    struct list_head list;

    u32     user_carrier_enabled:1;  /* 用户设置的 carrier 状态 */
    u32     nl_mcast_group_id;       /* netlink 组播组 ID */

    struct {
        struct delayed_work notify_peers_work;
        unsigned int count;
        unsigned long interval;
    } notify_peers;

    struct {
        struct delayed_work send_igmp_join_work;
        unsigned int count;
        unsigned long interval;
    } mcast_rejoin;

    const struct team_mode *mode;   /* 当前模式 */
    struct team_mode_ops    *ops;   /* 模式操作函数表 */
    long mode_priv[TEAM_MODE_PRIV_LONGS]; /* 模式私有数据 */
};
```

**`team_mode_ops` 操作表（`include/linux/if_team.h` 第 114-126 行）：**

```c
struct team_mode_ops {
    int  (*init)(struct team *team);
    void (*exit)(struct team *team);
    rx_handler_result_t (*receive)(struct team *team,
                                    struct team_port *port,
                                    struct sk_buff *skb);
    bool (*transmit)(struct team *team, struct sk_buff *skb);
    int  (*port_enter)(struct team *team, struct team_port *port);
    void (*port_leave)(struct team *team, struct team_port *port);
    void (*port_change_dev_addr)(struct team *team, struct team_port *port);
    void (*port_enabled)(struct team *team, struct team_port *port);
    void (*port_disabled)(struct team *team, struct team_port *port);
};
```

### 23.3 Team 工作模式

Team 驱动支持 5 种可插拔模式（各自是独立的内核模块）：

**23.3.1 Roundrobin 模式（`team_mode_roundrobin.c`）**

```c
/* drivers/net/team/team_mode_roundrobin.c */
static bool rr_transmit(struct team *team, struct sk_buff *skb)
{
    struct team_port *port;
    int port_index;

    port_index = team_num_to_port_index(team,
                    this_cpu_inc_return(rr_priv->sent_packets));
    port = team_get_port_by_index_rcu(team, port_index);
    if (unlikely(!port))
        goto drop;
    if (unlikely(!team_port_txable(port)))
        goto drop;

    skb->dev = port->dev;
    dev_queue_xmit(skb);
    return false;
drop:
    dev_kfree_skb_any(skb);
    return false;
}
```

**23.3.2 Activebackup 模式（`team_mode_activebackup.c`）**

维护一个活跃端口（`ab_priv->active_port`），其他端口处于备用状态。端口链路状态变化时触发 `ab_port_enabled`/`ab_port_disabled` 回调更新活跃端口。

**23.3.3 Loadbalance 模式（`team_mode_loadbalance.c`）**

这是 Team 驱动中最复杂的模式，支持 BPF 程序作为哈希函数：

```c
// drivers/net/team/team_mode_loadbalance.c 第 68-73 行
struct lb_priv {
    struct bpf_prog __rcu *fp;                    /* BPF 哈希程序 */
    lb_select_tx_port_func_t __rcu *select_tx_port_func; /* 端口选择函数 */
    struct lb_pcpu_stats __percpu *pcpu_stats;    /* 每 CPU 统计 */
    struct lb_priv_ex *ex;                        /* 扩展私有数据 */
};
```

**BPF 哈希：**

用户可以通过 `teamdctl` 加载自定义 BPF 程序作为哈希函数，实现比传统哈希策略更灵活的流量分发：

```bash
# 加载 BPF 哈希程序（teamd 配置）
teamdctl team0 config set '{"runner": {"name": "loadbalance",
  "tx_hash": ["eth", "ipv4", "tcp"]}}'
```

**哈希桶到端口的映射：**

```
256 个哈希桶（LB_TX_HASHTABLE_SIZE = 256）
  |
  +-> 每个桶映射到一个 team_port
  |   lb_port_mapping tx_hash_to_port_mapping[256]
  |
  +-> 定期根据流量统计重新均衡桶分配
      lb_priv_ex.stats.refresh_dw（延迟工作）
```

**23.3.4 Random 模式（`team_mode_random.c`）**

随机选择可用端口发送，通过 `prandom_u32()` 生成随机数。

**23.3.5 Broadcast 模式（`team_mode_broadcast.c`）**

所有端口同时发送数据包，类似 bonding 的 broadcast 模式。

### 23.4 Team 的 Generic Netlink 接口

Team 驱动通过 Generic Netlink 暴露配置接口，实现于 `drivers/net/team/team_nl.c`：

```
用户空间（teamd）
    |
    | (Generic Netlink)
    v
team_nl_cmd_options_set()   -> 设置选项（端口优先级、link_watch 等）
team_nl_cmd_port_list_get() -> 获取端口列表
team_nl_cmd_options_get()   -> 获取选项
    |
    v
内核 Team 驱动
```

**与 Bonding 对比的接口优势：**

```
Bonding 配置方式：
  echo "802.3ad" > /sys/class/net/bond0/bonding/mode
  echo "100" > /sys/class/net/bond0/bonding/miimon
  # 每个参数单独一个 sysfs 文件，无事务性

Team 配置方式：
  teamdctl team0 config set '{"runner": {"name": "lacp"},
                               "link_watch": {"name": "ethtool"}}'
  # 通过 JSON 配置，支持原子性更新
  # 通过 Generic Netlink 传输，支持异步通知
```

---

## 24. IPVS 与 Bonding 协作架构

### 24.1 典型数据中心部署架构

在高可用、高性能的数据中心场景中，IPVS 和 Bonding 通常协同工作：

```
                          Internet
                              |
                          [路由器]
                         /         \
                       /             \
               [IPVS LB1]           [IPVS LB2]
               (active)             (standby)
                  |                     |
               bond0                 bond0
              (802.3ad)             (802.3ad)
             /        \            /        \
           eth0       eth1       eth0       eth1
             \          \         /          /
              +----------+---------+----------+
                         [核心交换机]
                     /        |       \
              [RS1]        [RS2]       [RS3]
            bond0.100    bond0.100   bond0.100
            bond0.200    bond0.200   bond0.200
              |            |           |
            eth0+eth1    eth0+eth1   eth0+eth1
              (LACP)       (LACP)     (LACP)
```

**LB 节点配置：**

```bash
# 创建 LACP bond
ip link add bond0 type bond mode 802.3ad lacp_rate fast miimon 100
ip link set eth0 master bond0
ip link set eth1 master bond0
ip link set bond0 up

# 创建 VLAN 子接口（服务网络）
ip link add link bond0 name bond0.100 type vlan id 100
ip addr add 192.168.100.254/24 dev bond0.100

# 配置 IPVS 虚拟服务
ipvsadm -A -t 10.0.0.1:80 -s wlc
ipvsadm -a -t 10.0.0.1:80 -r 192.168.100.1:80 -g -w 10
ipvsadm -a -t 10.0.0.1:80 -r 192.168.100.2:80 -g -w 10
ipvsadm -a -t 10.0.0.1:80 -r 192.168.100.3:80 -g -w 10

# 配置 VIP（需要让 VIP 路由到 LB）
ip addr add 10.0.0.1/32 dev lo
```

**RS 节点配置（DR 模式）：**

```bash
# LACP bond 配置
ip link add bond0 type bond mode 802.3ad
ip link set eth0 master bond0
ip link set eth1 master bond0

# VLAN 子接口
ip link add link bond0 name bond0.100 type vlan id 100
ip addr add 192.168.100.1/24 dev bond0.100

# 配置 VIP 在 loopback（DR 模式需要）
ip addr add 10.0.0.1/32 dev lo

# 禁止 VIP ARP 响应（关键！）
sysctl net.ipv4.conf.all.arp_ignore=1
sysctl net.ipv4.conf.all.arp_announce=2
sysctl net.ipv4.conf.lo.arp_ignore=1
```

### 24.2 IPVS DR 模式与 Bonding 的交互

在 DR 模式下，IPVS 修改数据包的目标 MAC 地址，而 Bonding 负责将数据包从合适的物理接口发出。

**关键问题：MAC 地址解析**

IPVS DR 模式需要知道 RS 的 MAC 地址：

```
Director 的 ARP 表：
  192.168.100.1 -> AA:BB:CC:DD:EE:01 (RS1 的 bond0 MAC)
  192.168.100.2 -> AA:BB:CC:DD:EE:02 (RS2 的 bond0 MAC)

注意：RS 的 bond0 MAC 是 bond 逻辑接口的 MAC（来自第一个 slave），
而不是某个 slave 物理接口的 MAC。
```

**Bonding MAC 地址管理：**

```
Bond 接口的 MAC 地址来源：
  - 默认：第一个加入的 slave 的 MAC 地址
  - active-backup 模式：切换时 bond MAC 随 active slave 变化
                        (fail_over_mac=active 时)
  - 802.3ad 模式：通常保持第一个 slave 的 MAC
```

**DR 模式数据包流程（含 Bonding）：**

```
数据包到达 LB（eth0/eth1）：
  |
  bond_handle_frame()
    -> 找到 bond0 作为接收设备
  |
  Netfilter LOCAL_IN
    -> ip_vs_in_hook()
       -> 查找连接表（或新建连接）
       -> ip_vs_dr_xmit()
          -> __ip_vs_get_out_rt() 查找路由
          -> 修改 skb 目标 MAC 为 RS 的 bond0 MAC
          -> dev_queue_xmit(skb)
             -> bond 的 ndo_start_xmit()
                -> 根据哈希策略选择 slave（eth0 或 eth1）
                -> 从选中的 slave 发出
```

### 24.3 IPVS 高可用与 Bonding 故障检测的层次

在高可用部署中，Bonding 和 IPVS 各自处理不同层次的故障：

```
故障类型        检测机制              恢复机制
-----------+-------------------+----------------------------+
物理链路断  | Bonding MII 监控  | Bond 自动切换到备用 slave |
           | (100ms 级)         |                            |
交换机故障  | Bonding ARP 监控  | Bond 切换 + ARP 通知       |
           | (1000ms 级)        |                            |
RS 服务故障 | IPVS Health Check | IPVS 将 RS 标记为 DOWN    |
           | (通过外部 LVS-DR  | ip_vs_edit_dest() 修改     |
           |  health checker)  | IP_VS_DEST_F_AVAILABLE     |
LB 节点故障 | keepalived VRRP  | VIP 漂移到备节点           |
           | (1-3秒)            | + 连接表同步               |
-----------+-------------------+----------------------------+
```

**keepalived 与 IPVS 集成：**

keepalived 是最常用的 IPVS 健康检查和高可用管理工具，通过 `libipvs` 库（对接 `ip_vs_ctl.c` 的 netlink 接口）管理 IPVS：

```
keepalived
  |
  +-- VRRP 模块：处理主备切换，控制 VIP
  |
  +-- Healthchecker 模块：
      -> TCP_CHECK：TCP 三次握手检测
      -> HTTP_GET：HTTP 状态码检测
      -> SSL_GET：HTTPS 检测
      -> MISC_CHECK：自定义脚本检测
      |
      -> 故障时：ipvs_cmd(IP_VS_SO_SET_EDITDEST, ...)
                 -> 修改 dest->flags |= IP_VS_DEST_F_INHIBITED
         恢复时：ipvs_cmd(IP_VS_SO_SET_EDITDEST, ...)
                 -> 清除 IP_VS_DEST_F_INHIBITED
```

---

## 25. 内核网络栈全链路追踪

### 25.1 入站数据包完整路径（IPVS NAT 模式）

以一个外部客户端访问 VIP 的完整路径为例，追踪数据包从网卡中断到 IPVS 调度的全过程：

```
+-------------------------------------------------------------------+
|  硬件中断 / NAPI                                                   |
|  网卡 DMA 到 sk_buff                                               |
|  netif_receive_skb()                                              |
+-------------------------------------------------------------------+
         |
         v
+-------------------------------------------------------------------+
|  __netif_receive_skb_core()                                       |
|  -> deliver_skb() 调用各个 ptype_all 协议处理器                   |
|  -> rx_handler（如果 bond/macvlan 注册了）                        |
|     bond_handle_frame() -> 转到 bond master 设备                  |
+-------------------------------------------------------------------+
         |
         v
+-------------------------------------------------------------------+
|  vlan_do_receive()（如果有 VLAN tag）                             |
|  -> 查找 VLAN 设备                                                |
|  -> 更新 skb->dev 为 VLAN 子设备                                  |
+-------------------------------------------------------------------+
         |
         v
+-------------------------------------------------------------------+
|  Netfilter NF_INET_PRE_ROUTING                                    |
|  -> conntrack: nf_conntrack_in()  新建或查找 conntrack 条目       |
|  -> iptables/nftables raw/mangle/DNAT 规则                        |
+-------------------------------------------------------------------+
         |
         v
+-------------------------------------------------------------------+
|  ip_rcv_finish() -> 路由决策                                      |
|  -> ip_route_input() 查找路由表                                   |
|  -> 确定是 LOCAL_IN（VIP 在本机）                                 |
+-------------------------------------------------------------------+
         |
         v
+-------------------------------------------------------------------+
|  Netfilter NF_INET_LOCAL_IN                                       |
|  优先级 -200: nf_conntrack（确认连接状态）                        |
|  优先级   0:  iptables filter 表                                   |
|  优先级  98:  IPVS ip_vs_out_hook（处理 RS 回包，此处跳过）        |
|  优先级  99:  IPVS ip_vs_in_hook  <== 新连接调度发生在这里        |
|     -> ip_vs_in_hook()                                            |
|        -> ip_vs_schedule() -> WLC 选择 RS2                        |
|        -> ip_vs_conn_new() 创建连接表项                           |
|           cp->packet_xmit = ip_vs_nat_xmit                       |
|        -> ip_vs_nat_xmit()                                        |
|           -> 修改 DST IP 为 RS2 IP                                |
|           -> 修改 DST Port                                        |
|           -> ip_vs_update_conntrack()                             |
|           -> NF_HOOK(NF_INET_LOCAL_OUT, ..., dst_output)         |
+-------------------------------------------------------------------+
         |
         v  (数据包重新走出站路径)
+-------------------------------------------------------------------+
|  Netfilter NF_INET_LOCAL_OUT                                      |
|  -> iptables mangle/filter 规则                                   |
|  -> skb->ipvs_property=1 防止 IPVS 重复处理                      |
+-------------------------------------------------------------------+
         |
         v
+-------------------------------------------------------------------+
|  ip_output() -> ip_finish_output()                                |
|  -> 分片（如果需要）                                              |
|  -> NF_INET_POST_ROUTING                                          |
|     -> iptables SNAT/MASQUERADE（注意与 IPVS 的冲突）            |
+-------------------------------------------------------------------+
         |
         v
+-------------------------------------------------------------------+
|  dev_queue_xmit()                                                 |
|  -> bond 选择 slave（LACP 哈希或轮询）                            |
|  -> eth0/eth1 发送数据帧                                          |
+-------------------------------------------------------------------+
```

### 25.2 LACP 协商完整时序

以两台 Linux 主机通过交换机连接为例，描述 LACP 协商的完整时序：

```
时间轴：

Linux Host (Bond)                          Switch
    |                                          |
    | ---- LACPDU (Actor: INIT, Partner: 0) -> |
    |      actor_state: LACP_ACTIVITY          |
    |      actor_key: speed+duplex             |
    |                                          |
    | <- LACPDU (Actor: Switch, Partner: Host)-|
    |      partner 信息填入本地 partner_oper   |
    |                                          |
    | -- 状态机更新 --                          |
    | AD_RX_CURRENT                            |
    | __update_selected()                      |
    | (检查 partner 参数一致性)                 |
    |                                          |
    | ---- LACPDU (同步响应) ----------------> |
    |      actor_state |= LACP_SYNCHRONIZATION |
    |                                          |
    | <- LACPDU (Switch 确认同步) ------------ |
    |      partner_state |= SYNCHRONIZATION    |
    |                                          |
    | -- MUX 状态机 --                          |
    | DETACHED -> WAITING (等待 2 秒)          |
    | WAITING  -> ATTACHED                     |
    | ATTACHED -> COLLECTING_DISTRIBUTING      |
    |                                          |
    | 端口正式激活，开始收发数据包             |
    |                                          |
    | ---- LACPDU (每 30 秒或 1 秒) ---------> |  (维持会话)
    | <- LACPDU --------------------------------|
```

### 25.3 IPVS 连接表内存布局

```
ip_vs_conn_tab[] 哈希数组（4096 个桶，tab_bits=12）:

  bucket[0]:   -> ip_vs_conn A -> ip_vs_conn B -> NULL
  bucket[1]:   -> ip_vs_conn C -> NULL
  bucket[2]:   -> NULL
  ...
  bucket[4095]: -> ip_vs_conn X -> ip_vs_conn Y -> NULL

每个 ip_vs_conn：
  +--------------------------------------------------+
  | c_list: hlist_node (在哈希桶链表中)              |
  | caddr: 192.168.1.100  cport: 54321               |
  | vaddr: 10.0.0.1       vport: 80                  |
  | daddr: 10.1.0.1       dport: 80                  |
  | protocol: TCP                                     |
  | state: IP_VS_TCP_S_ESTABLISHED                    |
  | timeout: 900s (倒计时)                            |
  | timer: (内核定时器，超时删除此条目)              |
  | dest: -> ip_vs_dest (RS1)                         |
  | packet_xmit: ip_vs_nat_xmit / ip_vs_dr_xmit      |
  | refcnt: 1                                         |
  +--------------------------------------------------+
```

### 25.4 Bonding 数据结构内存关系图

```
struct bonding (bond0)
  +-------------------------------------------+
  | dev: -> net_device (bond0)                |
  | curr_active_slave: -> slave (eth0)  (RCU) |
  | all_slaves: -> bond_up_slave              |
  |   +- slave_arr[]: -> slave*, slave*, ...  |
  | params: bond_params                       |
  |   +- mode: BOND_MODE_8023AD               |
  |   +- lacp_fast: 1                         |
  |   +- miimon: 100                          |
  | ad_info: ad_bond_info                     |
  |   +- agg_select_timer: countdown          |
  |   +- stats: lacpdu_tx/rx, ...             |
  | wq: workqueue (bond_work)                 |
  +-------------------------------------------+
         |
         | slave 链表
         v
  struct slave (eth0)
  +-------------------------------------------+
  | dev: -> net_device (eth0)                 |
  | bond: -> bonding                          |
  | link: BOND_LINK_UP                        |
  | duplex: DUPLEX_FULL                       |
  | speed: SPEED_10000                        |
  | perm_hwaddr: AA:BB:CC:DD:EE:01            |
  | ad_info: -> ad_slave_info                 |
  |   +- aggregator: struct aggregator        |
  |   |   +- lag_ports: -> port               |
  |   |   +- is_active: true                  |
  |   |   +- actor/partner 系统信息           |
  |   +- port: struct port                    |
  |       +- sm_rx_state: AD_RX_CURRENT       |
  |       +- sm_mux_state: AD_MUX_C_D         |
  |       +- actor_oper_port_state: 0x3D      |
  |       +- partner_oper: port_params        |
  +-------------------------------------------+
         |
         | next slave
         v
  struct slave (eth1)
  +-------------------------------------------+
  | (类似 eth0 结构)                           |
  +-------------------------------------------+
```

---

## 附录：关键源码文件索引

| 文件路径 | 主要内容 |
|----------|----------|
| `net/netfilter/ipvs/ip_vs_core.c` | IPVS 核心：hook 注册、调度逻辑、状态机 |
| `net/netfilter/ipvs/ip_vs_xmit.c` | IPVS 转发：NAT/DR/TUN 发送函数 |
| `net/netfilter/ipvs/ip_vs_nfct.c` | IPVS conntrack 集成 |
| `net/netfilter/ipvs/ip_vs_conn.c` | 连接表管理 |
| `net/netfilter/ipvs/ip_vs_rr.c` | Round Robin 调度器 |
| `net/netfilter/ipvs/ip_vs_wrr.c` | Weighted Round Robin 调度器 |
| `net/netfilter/ipvs/ip_vs_wlc.c` | Weighted Least Connection 调度器 |
| `net/netfilter/ipvs/ip_vs_sh.c` | Source Hash 调度器 |
| `net/netfilter/ipvs/ip_vs_lblc.c` | Locality-Based LC 调度器 |
| `include/net/ip_vs.h` | IPVS 数据结构定义 |
| `include/uapi/linux/ip_vs.h` | IPVS 用户态 API 和连接标志 |
| `drivers/net/bonding/bond_main.c` | Bonding 主逻辑 |
| `drivers/net/bonding/bond_3ad.c` | 802.3ad LACP 实现 |
| `drivers/net/bonding/bond_alb.c` | ALB/TLB 实现 |
| `include/net/bonding.h` | Bonding 数据结构 |
| `include/net/bond_3ad.h` | 802.3ad 数据结构（lacpdu、port、aggregator） |
| `net/8021q/vlan_core.c` | VLAN 核心逻辑（接收、查找） |
| `net/8021q/vlan.h` | VLAN 内部数据结构（vlan_group、vlan_info） |
| `include/linux/if_vlan.h` | VLAN 公共数据结构（vlan_dev_priv、vlan_ethhdr） |
| `drivers/net/macvlan.c` | MACVLAN 完整实现 |
| `include/linux/if_macvlan.h` | MACVLAN 公共接口（macvlan_dev） |
| `drivers/net/ipvlan/ipvlan_core.c` | IPVLAN 核心（IP 哈希、地址查找） |
| `drivers/net/ipvlan/ipvlan_main.c` | IPVLAN 设备管理、模式切换 |
| `drivers/net/ipvlan/ipvlan.h` | IPVLAN 内部数据结构 |
| `drivers/net/team/team_core.c` | Team 驱动核心逻辑 |
| `drivers/net/team/team_mode_loadbalance.c` | Team 负载均衡模式（含 BPF） |
| `drivers/net/team/team_mode_activebackup.c` | Team 主备模式 |
| `drivers/net/team/team_nl.c` | Team Generic Netlink 接口 |
| `include/linux/if_team.h` | Team 数据结构定义 |

---

*由 Claude Code 分析生成*

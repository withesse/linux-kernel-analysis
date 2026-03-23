# Linux 内核隧道网络深度分析：VXLAN / Geneve / GRE

> 基于 Linux 内核源码（master 分支，commit 8a30aeb0d）深度分析
> 主要参考文件：
> - `drivers/net/vxlan/vxlan_core.c`
> - `drivers/net/vxlan/vxlan_private.h`
> - `include/net/vxlan.h`
> - `drivers/net/geneve.c`
> - `include/net/geneve.h`
> - `net/ipv4/ip_tunnel.c`
> - `include/net/ip_tunnels.h`
> - `net/ipv4/gre_demux.c`
> - `include/net/gre.h`
> - `net/core/lwtunnel.c`

---

## 目录

1. [隧道网络概述](#1-隧道网络概述)
2. [VXLAN 深度分析](#2-vxlan-深度分析)
   - 2.1 封装格式
   - 2.2 核心数据结构
   - 2.3 发送路径
   - 2.4 接收路径
   - 2.5 FDB 转发表与学习机制
   - 2.6 VXLAN 扩展：GPE / GBP / RCO
3. [Geneve 深度分析](#3-geneve-深度分析)
   - 3.1 协议格式与可变长选项
   - 3.2 核心数据结构
   - 3.3 收发路径
   - 3.4 与 VXLAN 的对比
4. [GRE / IP-in-IP 隧道](#4-gre--ip-in-ip-隧道)
   - 4.1 GRE 头部格式
   - 4.2 gre_demux 解复用机制
   - 4.3 IP-in-IP (ipip) 驱动
5. [tunnel 基础设施](#5-tunnel-基础设施)
   - 5.1 ip_tunnel 通用框架
   - 5.2 ip_tunnel_info 元数据
   - 5.3 lwtunnel 轻量级隧道
   - 5.4 UDP tunnel offload (UDP GSO)
6. [整体架构总览](#6-整体架构总览)
7. [关键 RCU 并发模型](#7-关键-rcu-并发模型)
8. [性能与调优要点](#8-性能与调优要点)
9. [VXLAN 多播与单播学习模式](#9-vxlan-多播与单播学习模式)
10. [VXLAN 多 VNI 过滤与 vnifilter](#10-vxlan-多-vni-过滤与-vnifilter)
11. [VXLAN 与 EVPN 集成](#11-vxlan-与-evpn-集成)
12. [WireGuard：噪声协议与内核实现](#12-wireguard噪声协议与内核实现)
13. [IPsec xfrm 框架深度分析](#13-ipsec-xfrm-框架深度分析)
14. [隧道元数据与 OVS 集成](#14-隧道元数据与-ovs-集成)
15. [硬件卸载：Checksum Offload 与 TSO](#15-硬件卸载checksum-offload-与-tso)
16. [隧道协议横向对比](#16-隧道协议横向对比)

---

## 1. 隧道网络概述

Linux 内核中的网络隧道机制负责将一个网络协议的数据包封装（encapsulate）到另一种协议中传输，从而在物理网络之上构建虚拟网络覆盖（overlay）。这是云计算、数据中心网络虚拟化的核心技术。

内核支持的主要隧道类型：

```
+----------------------------------------------------------+
|                  应用层 / 容器 / VM                       |
+----------------------------------------------------------+
|                   虚拟网络设备层                           |
|   vxlan0     geneve0     gre0     ipip0    tun/tap       |
+----------------------------------------------------------+
|              隧道封装层 (Overlay)                          |
|   VXLAN      Geneve      GRE      IP-in-IP               |
|   (UDP)      (UDP)      (IP47)    (IP4/IP4)              |
+----------------------------------------------------------+
|              物理/传输网络 (Underlay)                      |
|              IPv4 / IPv6                                  |
+----------------------------------------------------------+
|                   物理网卡                                 |
+----------------------------------------------------------+
```

三种主要隧道的对比：

| 特性           | VXLAN           | Geneve          | GRE            |
|----------------|-----------------|-----------------|----------------|
| 封装协议       | UDP             | UDP             | IP (proto 47)  |
| 标准端口       | 4789 (IANA)     | 6081            | N/A            |
| 标识符位宽     | 24 bit VNI      | 24 bit VNI      | 32 bit Key     |
| 可扩展选项     | 固定头部扩展    | 可变长选项      | 有限           |
| RFC            | RFC 7348        | RFC 8926        | RFC 2784/2890  |
| 内层协议       | 以太帧 (L2)     | 以太帧/L3       | 任意           |
| 硬件卸载支持   | 广泛            | 部分            | 广泛           |

---

## 2. VXLAN 深度分析

### 2.1 封装格式

VXLAN（Virtual eXtensible Local Area Network，RFC 7348）将完整的以太帧封装进 UDP 数据包中。

**完整封装结构（IPv4 下层）：**

```
+--------------------+  外层以太帧头 (14 字节)
| Outer Ethernet HDR |  dst/src MAC, EtherType=0x0800
+--------------------+
| Outer IPv4 Header  |  20 字节, Protocol=UDP(17)
+--------------------+
| Outer UDP Header   |  8 字节
|  sport: 随机源端口 |  基于内层流的哈希
|  dport: 4789/8472  |  IANA: 4789, Linux 默认: 8472
+--------------------+
| VXLAN Header       |  8 字节 (vxlanhdr)
|  vx_flags: I-bit=1 |  bit 27 必须置1 (VXLAN_HF_VNI)
|  vx_vni:   24-bit  |  高24位 = VNI，低8位保留
+--------------------+
| Inner Ethernet HDR |  14 字节，原始以太帧头
+--------------------+
| Inner IP / Payload |  原始内层载荷
+--------------------+
```

VXLAN 头部结构在 `include/net/vxlan.h:25` 定义：

```c
// include/net/vxlan.h:25
struct vxlanhdr {
    __be32 vx_flags;   // bit 27 (VXLAN_HF_VNI) 必须置1
    __be32 vx_vni;     // 高24位为VNI，低8位保留
};
```

关键常量（`include/net/vxlan.h:13-36`）：

```c
#define IANA_VXLAN_UDP_PORT     4789
#define IANA_VXLAN_GPE_UDP_PORT 4790
#define VXLAN_HF_VNI    cpu_to_be32(BIT(27))   // I-bit
#define VXLAN_N_VID     (1u << 24)              // 最大VNI数量 = 16M
#define VXLAN_VID_MASK  (VXLAN_N_VID - 1)
#define VXLAN_VNI_MASK  cpu_to_be32(VXLAN_VID_MASK << 8)
#define VXLAN_HLEN      (sizeof(struct udphdr) + sizeof(struct vxlanhdr))
```

VNI 提取逻辑（`include/net/vxlan.h:410-416`）：

```c
// vx_vni 字段的高24位存放VNI
static inline __be32 vxlan_vni(__be32 vni_field)
{
#if defined(__BIG_ENDIAN)
    return (__force __be32)((__force u32)vni_field >> 8);
#else
    return (__force __be32)((__force u32)(vni_field & VXLAN_VNI_MASK) << 8);
#endif
}
```

Linux 内核默认使用 8472 端口（早期实现的遗留兼容），可通过模块参数 `udp_port` 修改（`vxlan_core.c:50`）：

```c
// drivers/net/vxlan/vxlan_core.c:50
static unsigned short vxlan_port __read_mostly = 8472;
module_param_named(udp_port, vxlan_port, ushort, 0444);
```

### 2.2 核心数据结构

**vxlan_dev — 虚拟网络设备（`include/net/vxlan.h:284-313`）**

```
+------------------------------------------------------------+
|                    struct vxlan_dev                        |
+------------------------------------------------------------+
| hlist4 / hlist6    | VNI 哈希表节点 (IPv4/IPv6 分开)      |
| vn4_sock  __rcu    | -> 指向 IPv4 UDP 监听 socket         |
| vn6_sock  __rcu    | -> 指向 IPv6 UDP 监听 socket         |
| dev                | -> 底层 net_device                   |
| net                | 数据包 I/O 所属网络命名空间           |
| default_dst        | 默认目的地 (vxlan_rdst)              |
| age_timer          | FDB 老化定时器                       |
| hash_lock          | 保护 FDB 哈希表的自旋锁             |
| cfg (vxlan_config) | 配置参数（VNI、端口、flag 等）       |
| fdb_hash_tbl       | rhashtable，主 FDB 哈希表           |
| fdb_list           | hlist_head，所有 FDB 条目链表       |
+------------------------------------------------------------+
```

`struct vxlan_dev` 定义（`include/net/vxlan.h:284`）：

```c
struct vxlan_dev {
    struct vxlan_dev_node hlist4;       // vni hash table for IPv4 socket
    struct vxlan_dev_node hlist6;       // vni hash table for IPv6 socket
    struct list_head  next;             // vxlan's per namespace list
    struct vxlan_sock __rcu *vn4_sock;  // listening socket for IPv4
    struct vxlan_sock __rcu *vn6_sock;  // listening socket for IPv6
    struct net_device *dev;
    struct net        *net;             // netns for packet i/o
    struct vxlan_rdst default_dst;      // default destination
    struct timer_list age_timer;
    spinlock_t        hash_lock;
    unsigned int      addrcnt;
    struct gro_cells  gro_cells;
    struct vxlan_config cfg;
    struct vxlan_vni_group __rcu *vnigrp;
    struct rhashtable fdb_hash_tbl;
    struct hlist_head fdb_list;
    ...
};
```

**vxlan_sock — UDP 监听 socket（`include/net/vxlan.h:186-192`）**

```c
struct vxlan_sock {
    struct hlist_node  hlist;                    // 链入全局 sock_list
    struct socket     *sock;                     // 底层 UDP socket
    struct hlist_head  vni_list[VNI_HASH_SIZE];  // VNI -> vxlan_dev 映射
    refcount_t         refcnt;                   // 引用计数（多个vxlan_dev共享）
    u32                flags;                    // VXLAN_F_RCV_FLAGS
};
```

`vxlan_sock` 通过 `VNI_HASH_SIZE`（1024）个桶的哈希表将 VNI 映射到 `vxlan_dev_node`，实现多个 VXLAN 设备共享同一个 UDP socket。

**vxlan_fdb — 转发数据库条目（`drivers/net/vxlan/vxlan_private.h:33-46`）**

```
+------------------------------------+
|         struct vxlan_fdb           |
+------------------------------------+
| rhnode        | rhashtable 节点    |
| key           | vxlan_fdb_key      |
|   eth_addr[6] |   目的 MAC 地址    |
|   vni         |   所属 VNI         |
| remotes       | 远端目的地列表     |
|   -> vxlan_rdst (可多个，ECMP用)   |
| state         | NUD_REACHABLE 等   |
| flags         | NTF_SELF 等        |
| updated       | 最后更新时间戳     |
| used          | 最近使用时间戳     |
| nh  __rcu     | nexthop 对象       |
+------------------------------------+
```

**vxlan_rdst — 远端目的地（`include/net/vxlan.h:200-210`）**

```c
struct vxlan_rdst {
    union vxlan_addr  remote_ip;       // 远端 VTEP IP（IPv4 或 IPv6）
    __be16            remote_port;     // 远端 UDP 端口
    u8                offloaded:1;     // 是否已硬件卸载
    __be32            remote_vni;      // 目的 VNI
    u32               remote_ifindex;  // 出口接口索引
    struct net_device *remote_dev;
    struct list_head  list;            // 链入 fdb->remotes
    struct rcu_head   rcu;
    struct dst_cache  dst_cache;       // 路由缓存
};
```

一个 `vxlan_fdb` 条目可以关联多个 `vxlan_rdst`，用于实现 ECMP 或广播/多播组复制。

**vxlan_config — 设备配置（`include/net/vxlan.h:212-231`）**

```c
struct vxlan_config {
    union vxlan_addr  remote_ip;        // 默认远端 IP
    union vxlan_addr  saddr;            // 本地源 IP
    __be32            vni;              // 本设备 VNI
    int               remote_ifindex;
    int               mtu;
    __be16            dst_port;         // 目的 UDP 端口
    u16               port_min;         // 源端口范围下界
    u16               port_max;         // 源端口范围上界
    u8                tos;
    u8                ttl;
    __be32            label;            // IPv6 Flow Label
    u32               flags;            // VXLAN_F_* 标志集合
    unsigned long     age_interval;     // FDB 老化间隔
    ...
};
```

**VXLAN 功能标志位（`include/net/vxlan.h:315-335`）**

```c
#define VXLAN_F_LEARN           0x01   // 开启 FDB 动态学习
#define VXLAN_F_PROXY           0x02   // ARP/ND 代理
#define VXLAN_F_RSC             0x04   // 路由短路
#define VXLAN_F_L2MISS          0x08   // 通告 L2 miss
#define VXLAN_F_L3MISS          0x10   // 通告 L3 miss
#define VXLAN_F_IPV6            0x20   // 使用 IPv6 底层
#define VXLAN_F_REMCSUM_TX      0x200  // 远端校验和卸载（发送）
#define VXLAN_F_REMCSUM_RX      0x400  // 远端校验和卸载（接收）
#define VXLAN_F_GBP             0x800  // Group Based Policy 扩展
#define VXLAN_F_COLLECT_METADATA 0x2000 // 元数据收集模式（OVS/TC 使用）
#define VXLAN_F_GPE             0x4000 // Generic Protocol Extension
#define VXLAN_F_VNIFILTER       0x20000 // 多 VNI 过滤
#define VXLAN_F_MDB             0x40000 // 多播数据库
```

**全局哈希表组织**

```
struct vxlan_net (per-netns)
    |
    +-- sock_list[PORT_HASH_SIZE=256]   按端口号哈希
            |
            +-- vxlan_sock              一个 UDP socket
                    |
                    +-- vni_list[VNI_HASH_SIZE=1024]  按 VNI 哈希
                            |
                            +-- vxlan_dev_node --> vxlan_dev
```

### 2.3 发送路径

VXLAN 发送路径是 `ndo_start_xmit` → `vxlan_xmit` → `vxlan_xmit_one` → `vxlan_build_skb` → `udp_tunnel_xmit_skb` 的调用链。

**完整发送流程：**

```
ndo_start_xmit(skb, dev)
    |
    v
vxlan_xmit()  [vxlan_core.c:2723]
    |
    +--[COLLECT_METADATA 模式]
    |      |
    |      +-- 从 skb 的 ip_tunnel_info 获取元数据
    |      +-- 直接调用 vxlan_xmit_one()
    |
    +--[普通模式]
    |      |
    |      +-- 提取以太帧目的 MAC (eth->h_dest)
    |      +-- vxlan_find_mac_tx()  查 FDB
    |      |       |
    |      |       +-- rhashtable_lookup() 按 (MAC, VNI) 查找
    |      |
    |      +--[未找到]
    |      |    +-- 查全零 MAC (默认路由/flood 表项)
    |      |    +-- 若未找到且 L2MISS: 发 RTM_GETNEIGH 通知
    |      |    +-- 丢包
    |      |
    |      +--[找到 nexthop]
    |      |    +-- vxlan_xmit_nh()  ECMP nexthop 路径
    |      |
    |      +--[找到 remotes 列表]
    |           +-- 对每个 rdst 克隆 skb
    |           +-- 调用 vxlan_xmit_one() 每个目的地
    |
    v
vxlan_xmit_one()  [vxlan_core.c:2342]
    |
    +-- 确定 addr_family, dst_port, vni, tos, ttl
    +-- 计算源端口: udp_flow_src_port() 基于内层流哈希
    +-- 路由查找: udp_tunnel_dst_lookup() / udp_tunnel6_dst_lookup()
    +-- 检查 PMTU: skb_tunnel_check_pmtu()
    +-- ECN 封装: ip_tunnel_ecn_encap()
    +-- 构建 VXLAN skb: vxlan_build_skb()
    |
    v
vxlan_build_skb()  [vxlan_core.c:2186]
    |
    +-- 扩展 skb headroom: skb_cow_head()
    |      min_headroom = LL_RESERVED_SPACE + dst->header_len
    |                   + VXLAN_HLEN + iphdr_len
    +-- 处理 GSO offload: iptunnel_handle_offloads()
    +-- __skb_push(skb, sizeof(vxlanhdr))
    +-- 填充 VXLAN 头:
    |      vxh->vx_flags = VXLAN_HF_VNI
    |      vxh->vx_vni   = vxlan_vni_field(vni)
    +-- [GBP] vxlan_build_gbp_hdr()
    +-- [GPE] vxlan_build_gpe_hdr()
    +-- udp_tunnel_set_inner_protocol()
    |
    v
udp_tunnel_xmit_skb()  [net/ipv4/udp_tunnel_core.c]
    |
    +-- udp_set_csum() 设置 UDP 校验和
    +-- iptunnel_xmit()
            |
            +-- 填写外层 IP 头
            +-- ip_local_out() → 正常 IP 路由发送
```

关键代码片段，`vxlan_xmit_one` 中的路由查找和发送（`vxlan_core.c:2479-2547`）：

```c
// 查找路由 (IPv4 路径)
rt = udp_tunnel_dst_lookup(skb, dev, vxlan->net, ifindex,
                           &saddr, pkey, src_port, dst_port,
                           tos, use_cache ? dst_cache : NULL);

// 构建 VXLAN skb
err = vxlan_build_skb(skb, ndst, sizeof(struct iphdr),
                      vni, md, flags, udp_sum);

// 通过 UDP tunnel 发送
udp_tunnel_xmit_skb(rt, sock4->sock->sk, skb, saddr,
                    pkey->u.ipv4.dst, tos, ttl, df,
                    src_port, dst_port, xnet, !udp_sum,
                    ipcb_flags);
```

`vxlan_build_skb` 中 GSO 类型设置的关键代码（`vxlan_core.c:2191`）：

```c
// 根据是否启用 UDP 校验和选择 GSO 类型
int type = udp_sum ? SKB_GSO_UDP_TUNNEL_CSUM : SKB_GSO_UDP_TUNNEL;

// 计算所需 headroom
min_headroom = LL_RESERVED_SPACE(dst->dev) + dst->header_len
             + VXLAN_HLEN + iphdr_len;

// 扩展 headroom
err = skb_cow_head(skb, min_headroom);

// 处理已有的 partial offload
double_encap = udp_tunnel_handle_partial(skb);
err = iptunnel_handle_offloads(skb, type);

// 填写 VXLAN 头部
vxh = __skb_push(skb, sizeof(*vxh));
vxh->vx_flags = VXLAN_HF_VNI;
vxh->vx_vni = vxlan_vni_field(vni);
```

**源端口计算：** VXLAN 使用 `udp_flow_src_port()` 基于内层报文的 5 元组哈希计算源端口，确保同一流的报文走相同路径（ECMP 一致性），同时实现跨流的负载均衡。

### 2.4 接收路径

VXLAN 接收通过 UDP socket 的 `encap_rcv` 钩子触发：

```
UDP 层收到数据包
    |
    v
udp_queue_rcv_skb()
    |
    v  (encap_rcv 钩子，注册于 vxlan_core.c:3613)
vxlan_rcv()  [vxlan_core.c:1644]
    |
    +-- pskb_may_pull(skb, VXLAN_HLEN)  确保头部完整
    +-- vh = vxlan_hdr(skb)             获取 VXLAN 头指针
    +-- 验证 VXLAN_HF_VNI flag 是否置位
    |       if (!(vh->vx_flags & VXLAN_HF_VNI)) -> drop
    +-- vs = rcu_dereference_sk_user_data(sk)  获取 vxlan_sock
    +-- vni = vxlan_vni(vh->vx_vni)           提取 VNI
    +-- vxlan = vxlan_vs_find_vni(vs, ifindex, vni, ...)
    |       在 vni_list 哈希表中查找对应 vxlan_dev
    +-- 检查 reserved_bits 是否被非法使用
    +-- [GPE 模式] vxlan_parse_gpe_proto()    解析 next protocol
    +-- __iptunnel_pull_header()              剥离 VXLAN+UDP 头
    +-- [REMCSUM] vxlan_remcsum()             处理远端校验和
    +-- [COLLECT_METADATA] 构建 metadata_dst:
    |       udp_tun_rx_dst() 填充 ip_tunnel_info
    +-- [GBP] vxlan_parse_gbp_hdr()
    +-- vxlan_set_mac()  [vxlan_core.c:1587]
    |       +-- eth_type_trans() 设置内层协议
    |       +-- [LEARN flag] vxlan_snoop() 学习源 MAC -> 远端 IP 映射
    +-- 重置网络头到内层
    +-- vxlan_ecn_decapsulate()  处理 ECN
    +-- gro_cells_receive()  送入 GRO 层 -> netif_rx
```

`vxlan_snoop` 是动态学习的核心，在 `vxlan_core.c:1440` 附近：

```c
// 在收到报文时，从外层 IP 和内层 MAC 学习 FDB 条目
f = vxlan_find_mac_rcu(vxlan, src_mac, vni);
if (likely(f)) {
    // 更新已有条目的时间戳
    WRITE_ONCE(f->updated, now);
    // 若源 IP 变化则迁移（MAC 移动）
    if (!vxlan_addr_equal(&rdst->remote_ip, src_ip))
        rdst->remote_ip = *src_ip;
} else {
    // 新学习：创建 NUD_REACHABLE 条目
    vxlan_fdb_update(vxlan, src_mac, src_ip,
                     NUD_REACHABLE,
                     NLM_F_EXCL|NLM_F_CREATE,
                     vxlan->cfg.dst_port,
                     vni, ..., NTF_SELF, 0, true, NULL);
}
```

实际代码中，`vxlan_core.c:1441-1484` 展示了完整的 snoop 逻辑，包括对 MAC 迁移的处理：

```c
// vxlan_core.c:1441
f = vxlan_find_mac_rcu(vxlan, src_mac, vni);
if (likely(f)) {
    struct vxlan_rdst *rdst = first_remote_rcu(f);
    unsigned long now = jiffies;

    if (READ_ONCE(f->updated) != now)
        WRITE_ONCE(f->updated, now);

    /* Don't override an fdb with nexthop with a learnt entry */
    if (rcu_access_pointer(f->nh))
        return SKB_DROP_REASON_VXLAN_ENTRY_EXISTS;

    if (likely(vxlan_addr_equal(&rdst->remote_ip, src_ip) &&
               rdst->remote_ifindex == ifindex))
        return SKB_NOT_DROPPED_YET;

    /* Don't migrate static entries, drop packets */
    if (f->state & (NUD_PERMANENT | NUD_NOARP))
        return SKB_DROP_REASON_VXLAN_ENTRY_EXISTS;

    // MAC 发生迁移，记录日志并更新
    rdst->remote_ip = *src_ip;
    vxlan_fdb_notify(vxlan, f, rdst, RTM_NEWNEIGH, true, NULL);
} else {
    /* learned new entry */
    spin_lock(&vxlan->hash_lock);
    if (netif_running(dev))
        vxlan_fdb_update(vxlan, src_mac, src_ip,
                         NUD_REACHABLE,
                         NLM_F_EXCL|NLM_F_CREATE,
                         vxlan->cfg.dst_port,
                         vni,
                         vxlan->default_dst.remote_vni,
                         ifindex, NTF_SELF, 0, true, NULL);
    spin_unlock(&vxlan->hash_lock);
}
```

### 2.5 FDB 转发表与学习机制

**FDB 组织结构**

VXLAN FDB 使用 `rhashtable`（可扩展哈希表）实现，键值为 `vxlan_fdb_key`（MAC地址 + VNI 的组合）。

```
rhashtable (vxlan_dev.fdb_hash_tbl)
    |
    +-- key: {eth_addr[6], vni}  (vxlan_fdb_key)
    |
    +-- vxlan_fdb
            |
            +-- remotes (链表)
                    |
                    +-- vxlan_rdst #1  (主路径)
                    +-- vxlan_rdst #2  (ECMP/多播)
                    ...
```

哈希表参数（`vxlan_core.c:67-72`）：

```c
static const struct rhashtable_params vxlan_fdb_rht_params = {
    .head_offset       = offsetof(struct vxlan_fdb, rhnode),
    .key_offset        = offsetof(struct vxlan_fdb, key),
    .key_len           = sizeof(struct vxlan_fdb_key),
    .automatic_shrinking = true,
};
```

**查找函数（`vxlan_core.c:380`）**

```c
static struct vxlan_fdb *vxlan_find_mac_rcu(struct vxlan_dev *vxlan,
                                            const u8 *mac, __be32 vni)
{
    struct vxlan_fdb_key key;
    memset(&key, 0, sizeof(key));
    memcpy(key.eth_addr, mac, sizeof(key.eth_addr));
    // COLLECT_METADATA 模式用报文中的 VNI，否则用设备默认 VNI
    if (!(vxlan->cfg.flags & VXLAN_F_COLLECT_METADATA))
        key.vni = vxlan->default_dst.remote_vni;
    else
        key.vni = vni;
    return rhashtable_lookup(&vxlan->fdb_hash_tbl, &key, vxlan_fdb_rht_params);
}
```

**FDB 条目状态机：**

```
                  vxlan_fdb_update()
                  NLM_F_CREATE
                       |
                       v
               +---------------+
               | NUD_REACHABLE |  动态学习条目
               +-------+-------+
                       |
               age_timer 超时 (默认300秒, FDB_AGE_DEFAULT)
                       |
                       v
               +---------------+
               |   NUD_STALE   |  老化，等待删除
               +-------+-------+
                       |
               vxlan_fdb_destroy()
                       |
                       v
                    删除条目

静态条目: NUD_PERMANENT / NUD_NOARP  -> 不参与老化
```

老化定时器（`vxlan_core.c:2843-2878`）每 `FDB_AGE_INTERVAL`（10秒）扫描一次，条目超过 `age_interval * HZ` 未被使用则删除：

```c
#define FDB_AGE_DEFAULT 300   // 默认 5 分钟
#define FDB_AGE_INTERVAL (10 * HZ)  // 扫描间隔 10 秒
```

**两种学习模式：**

1. **静态配置**：通过 `ip link` 或 `bridge fdb` 命令手动添加，状态为 `NUD_PERMANENT`，不会老化
   ```
   bridge fdb add 00:11:22:33:44:55 dev vxlan0 dst 192.168.1.2 permanent
   ```

2. **动态学习**（`VXLAN_F_LEARN` 标志）：在收包时由 `vxlan_snoop()` 自动学习，条目状态 `NUD_REACHABLE`，会定期老化

3. **多播 FLOOD**：当找不到目的 MAC 对应的 FDB 条目时，向"全零 MAC"对应的条目（通常是多播组）发送，实现 BUM（Broadcast, Unknown-unicast, Multicast）流量泛洪

### 2.6 VXLAN 扩展：GPE / GBP / RCO

#### VXLAN-GPE（Generic Protocol Extension）

VXLAN-GPE 通过扩展头部标志位 `VXLAN_HF_NP` 在 VXLAN 中携带非以太帧的上层协议，使 VXLAN 不再局限于传输 L2 以太帧。

GPE 头部（`include/net/vxlan.h:151-171`）：

```c
struct vxlanhdr_gpe {
    u8  oam_flag:1,
        reserved_flags1:1,
        np_applied:1,        // Next Protocol bit (P bit)
        instance_applied:1,  // I bit
        version:2,
        reserved_flags2:2;
    u8  reserved_flags3;
    u8  reserved_flags4;
    u8  next_protocol;       // 内层协议: IPv4=0x01, IPv6=0x02, Ethernet=0x03
    __be32 vx_vni;
};
```

GPE 标志位（`include/net/vxlan.h:174-176`）：

```c
#define VXLAN_HF_VER    cpu_to_be32(BIT(29) | BIT(28))  // 版本号
#define VXLAN_HF_NP     cpu_to_be32(BIT(26))            // Next Protocol 字段存在
#define VXLAN_HF_OAM    cpu_to_be32(BIT(24))            // OAM 报文
```

GPE 使用独立的 IANA 端口 4790（`IANA_VXLAN_GPE_UDP_PORT`）。

#### VXLAN-GBP（Group Based Policy）

GBP 扩展在 VXLAN 头部携带组策略 ID，用于实现基于组的安全策略：

```c
// include/net/vxlan.h:90-109
struct vxlanhdr_gbp {
    u8   vx_flags;
    u8   reserved_flags1:3,
         policy_applied:1,    // A bit: 策略已应用
         reserved_flags2:2,
         dont_learn:1,        // D bit: 不要学习源地址
         reserved_flags3:1;
    __be16 policy_id;         // 16 bit 组策略 ID
    __be32 vx_vni;
};

#define VXLAN_HF_GBP    cpu_to_be32(BIT(31))  // G bit
```

#### VXLAN-RCO（Remote Checksum Offload）

RCO 允许发送端通知接收端内层报文需要进行校验和计算，实现跨隧道的校验和卸载：

```c
// include/net/vxlan.h:62-69
#define VXLAN_HF_RCO     cpu_to_be32(BIT(21))  // C bit
#define VXLAN_RCO_MASK   cpu_to_be32(0x7f)     // 校验和起始位置
#define VXLAN_RCO_UDP    cpu_to_be32(0x80)      // UDP (否则为 TCP)
```

接收侧 RCO 处理逻辑（`vxlan_core.c:1535`）：

```c
static enum skb_drop_reason vxlan_remcsum(struct sk_buff *skb, u32 vxflags)
{
    const struct vxlanhdr *vh = vxlan_hdr(skb);

    if (!(vh->vx_flags & VXLAN_HF_RCO) || skb->remcsum_offload)
        return SKB_NOT_DROPPED_YET;

    start = vxlan_rco_start(vh->vx_vni);
    offset = start + vxlan_rco_offset(vh->vx_vni);

    skb_remcsum_process(skb, (void *)(vxlan_hdr(skb) + 1),
                        start, offset,
                        !!(vxflags & VXLAN_F_REMCSUM_NOPARTIAL));
    return SKB_NOT_DROPPED_YET;
}
```

---

## 3. Geneve 深度分析

### 3.1 协议格式与可变长选项

Geneve（Generic Network Virtualization Encapsulation，RFC 8926）是 VXLAN 的下一代替代协议，核心优势在于支持可变长选项头，允许在隧道报文中携带任意扩展元数据。

**Geneve 报文格式：**

```
+--------------------+  外层以太帧头
| Outer Ethernet HDR |
+--------------------+
| Outer IP Header    |  IPv4 或 IPv6
+--------------------+
| Outer UDP Header   |  dport = 6081
+--------------------+
| Geneve Header      |  8 字节（固定部分）
|  Ver(2) OptLen(6)  |  版本 + 选项长度（4字节倍数）
|  O | C | Rsvd      |  O=OAM, C=Critical Options
|  Protocol Type(16) |  内层协议，0x6558=ETH, 0x0800=IP
|  VNI(24) | Rsvd(8) |  24位虚拟网络标识
+--------------------+
| Variable Options   |  0-252 字节可变长选项
+--------------------+
| Inner Payload      |  内层以太帧或 IP 报文
+--------------------+
```

Geneve 固定头结构（`include/net/geneve.h:45-63`）：

```c
struct genevehdr {
    u8 opt_len:6;    // 选项长度（单位：4字节），最大 252 字节
    u8 ver:2;        // 版本号，当前为 0
    u8 rsvd1:6;
    u8 critical:1;   // 存在 Critical 选项
    u8 oam:1;        // OAM 控制报文
    __be16 proto_type;  // 内层协议类型
    u8 vni[3];          // 24 bit VNI
    u8 rsvd2;
    u8 options[];       // 可变长选项（柔性数组）
};
```

**Geneve 选项头（`include/net/geneve.h:26-41`）**

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Option Class         |      Type     |R|R|R| Length  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      Variable Option Data                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

```c
struct geneve_opt {
    __be16  opt_class;      // 选项类（命名空间），IANA 分配
    u8      type;           // 选项类型（bit7=Critical）
    u8      r1:1, r2:1, r3:1;
    u8      length:5;       // 选项数据长度（4字节倍数 - 1）
    u8      opt_data[];     // 可变长选项数据
};

#define GENEVE_CRIT_OPT_TYPE (1 << 7)  // type bit7=1 表示 Critical
```

Critical 选项（`type & 0x80 = 1`）若不被接收端理解则必须丢弃报文；Non-critical 选项可以忽略。

内核中 Geneve 驱动还定义了一种内部使用的 GRO 优化选项（`geneve.c:46-52`）：

```c
// drivers/net/geneve.c:46
#define GENEVE_OPT_NETDEV_CLASS     0x100
#define GENEVE_OPT_GRO_HINT_TYPE    1
#define GENEVE_OPT_GRO_HINT_LEN     1

struct geneve_opt_gro_hint {
    u8  inner_proto_id:2,
        nested_is_v6:1;
    u8  nested_nh_offset;
    u8  nested_tp_offset;
    u8  nested_hdr_len;
};
```

这是内核为 GRO（Generic Receive Offload）添加的 hint 选项，携带内层协议信息以加速 GRO 合并。

### 3.2 核心数据结构

**geneve_dev（`drivers/net/geneve.c:90-104`）**

```c
struct geneve_dev {
    struct geneve_dev_node hlist4;          // VNI 哈希节点（IPv4）
    struct geneve_dev_node hlist6;          // VNI 哈希节点（IPv6）
    struct net           *net;              // 数据包 I/O 网络命名空间
    struct net_device    *dev;              // 对应网络设备
    struct geneve_sock __rcu *sock4;        // IPv4 UDP socket
    struct geneve_sock __rcu *sock6;        // IPv6 UDP socket
    struct list_head    next;               // per-netns 链表
    struct gro_cells    gro_cells;          // GRO 接收缓冲
    struct geneve_config cfg;              // 配置（含 ip_tunnel_info）
};
```

**geneve_sock（`drivers/net/geneve.c:106-114`）**

```c
struct geneve_sock {
    bool              collect_md;              // 元数据收集模式
    bool              gro_hint;               // 是否启用 GRO hint
    struct list_head  list;
    struct socket    *sock;                    // 底层 UDP socket
    struct rcu_head   rcu;
    int               refcnt;                 // 引用计数
    struct hlist_head vni_list[VNI_HASH_SIZE]; // VNI -> geneve_dev 映射
};
```

**geneve_config（`drivers/net/geneve.c:75-87`）**

```c
struct geneve_config {
    bool                collect_md;
    bool                use_udp6_rx_checksums;
    bool                ttl_inherit;
    bool                gro_hint;
    enum ifla_geneve_df df;
    bool                inner_proto_inherit;  // 支持非以太帧内层协议
    u16                 port_min, port_max;
    /* 必须是最后一个成员，因为 info 末尾有柔性数组 */
    struct ip_tunnel_info info;               // 统一元数据（key + encap + options）
};
```

与 VXLAN 不同，Geneve 将 `ip_tunnel_info` 直接嵌入配置结构，充分利用其可变长 options 区域存储 Geneve 选项。

### 3.3 收发路径

**Geneve 接收（`geneve_rx()`，`drivers/net/geneve.c:261`）：**

```
UDP 接收 -> geneve_rcv() -> 解析 genevehdr
    |
    +-- collect_md 模式:
    |       udp_tun_rx_dst() 创建 metadata_dst
    |       ip_tunnel_info_opts_set() 拷贝 Geneve 选项到 tun_info
    |
    +-- 普通模式:
    |       若有 critical 选项但不支持 -> 丢包
    |
    +-- ETH_P_TEB 协议: eth_type_trans() 解析以太帧
    +-- 其他协议: 设置 skb->pkt_type = PACKET_HOST
    +-- ECN 解封装
    +-- netif_rx(skb) 或 gro_cells_receive()
```

**VNI 查找（`drivers/net/geneve.c:174-190`）：**

```c
static struct geneve_dev *geneve_lookup(struct geneve_sock *gs,
                                        __be32 addr, u8 vni[])
{
    hash = geneve_net_vni_hash(vni);  // 3字节VNI的哈希
    vni_list_head = &gs->vni_list[hash];
    hlist_for_each_entry_rcu(node, vni_list_head, hlist) {
        // 同时匹配 VNI 和源 IP（防止 VNI 冲突）
        if (eq_tun_id_and_vni(...vni) && addr == ...ipv4.dst)
            return node->geneve;
    }
    return NULL;
}
```

**VNI 转 tunnel_id（`drivers/net/geneve.c:139-148`）**

```c
// Geneve 的 3 字节 VNI 映射到 64 位 tunnel_id（统一元数据格式）
static __be64 vni_to_tunnel_id(const __u8 *vni)
{
#ifdef __BIG_ENDIAN
    return (vni[0] << 16) | (vni[1] << 8) | vni[2];
#else
    return (__force __be64)(((__force u64)vni[0] << 40) |
                            ((__force u64)vni[1] << 48) |
                            ((__force u64)vni[2] << 56));
#endif
}
```

### 3.4 与 VXLAN 的对比

| 特性               | VXLAN                      | Geneve                      |
|--------------------|----------------------------|-----------------------------|
| 头部大小           | 8 字节固定                 | 8 字节 + 最多 252 字节选项  |
| 扩展性             | 通过预定义标志位扩展（有限）| 可变长选项，任意扩展        |
| 选项命名空间       | 无                         | opt_class（16 bit）         |
| Critical 选项      | 无此概念                   | 支持，接收方必须理解否则丢包|
| VNI 宽度           | 24 bit                     | 24 bit                      |
| ARP 代理支持       | 内核内置（VXLAN_F_PROXY）  | 无内置                      |
| FDB 学习           | 内核内置                   | 无内置（依赖控制平面）      |
| 控制平面集成       | 自治或外部                 | 主要依赖 OVS/TC 等          |
| 协议灵活性         | L2（以太帧）+ GPE 扩展     | L2 或 L3，inner_proto_inherit|
| Linux 内核中的 socket 共享 | `vxlan_sock` 多设备共享 | `geneve_sock` 同样共享     |
| GRO 加速           | 标准 GRO                   | 额外 GRO hint 选项          |

**核心差异总结：**
- VXLAN 更完整自治（内置 FDB、ARP 代理），适合独立部署
- Geneve 更灵活可扩展，适合与 SDN 控制器（如 OVS-DPDK、Cilium）配合，使用 metadata 模式
- 两者都支持 `COLLECT_METADATA` 模式，配合 TC/BPF 程序实现细粒度策略

---

## 4. GRE / IP-in-IP 隧道

### 4.1 GRE 头部格式

GRE（Generic Routing Encapsulation，RFC 2784/2890）是 IP 协议号 47 的隧道协议，不基于 UDP，直接在 IP 层封装任意网络层协议。

**GRE 基本头部（`include/net/gre.h:8-19`）：**

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|C| |K|S|  Reserved   | Ver |         Protocol Type             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Checksum (可选，C=1时存在)     |         Reserved          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Key（可选，K=1时存在）                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                Sequence Number（可选，S=1时存在）               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

C = Checksum Present
K = Key Present（32 bit Key，类似 VNI 的隧道标识符）
S = Sequence Number Present
Ver = 版本（0=标准GRE, 1=PPTP）
```

内核中 GRE 头部结构：

```c
// include/net/gre.h:8-19
struct gre_base_hdr {
    __be16 flags;    // C/K/S 标志位
    __be16 protocol; // 内层协议（EtherType）
} __packed;

struct gre_full_hdr {
    struct gre_base_hdr fixed_header;
    __be16 csum;       // 可选 checksum
    __be16 reserved1;
    __be32 key;        // 可选 32 bit key
    __be32 seq;        // 可选序列号
} __packed;
```

头部长度计算（`include/net/gre.h:52-63`）：

```c
static inline int gre_calc_hlen(const unsigned long *o_flags)
{
    int addend = 4;  // 基础 gre_base_hdr

    if (test_bit(IP_TUNNEL_CSUM_BIT, o_flags))    addend += 4;
    if (test_bit(IP_TUNNEL_KEY_BIT, o_flags))     addend += 4;
    if (test_bit(IP_TUNNEL_SEQ_BIT, o_flags))     addend += 4;
    return addend;  // 最大 16 字节
}
```

### 4.2 gre_demux 解复用机制

GRE 解复用器（`net/ipv4/gre_demux.c`）注册为 IP 协议处理器，接收所有 IP 协议 47 的数据包，再根据 GRE 版本字段分发给不同的 GRE 子协议处理器。

**注册机制（`gre_demux.c:29`）：**

```c
// 最多支持 2 个 GRE 版本
static const struct gre_protocol __rcu *gre_proto[GREPROTO_MAX] __read_mostly;
// GREPROTO_CISCO = 0 (标准 GRE, ip_gre.ko 注册)
// GREPROTO_PPTP  = 1 (PPTP,  pptp.ko 注册)
```

**接收入口（`gre_demux.c:146-172`）：**

```c
static int gre_rcv(struct sk_buff *skb)
{
    if (!pskb_may_pull(skb, 12))
        goto drop;

    ver = skb->data[1] & 0x7f;      // 提取 GRE 版本号（bits 0-6）
    if (ver >= GREPROTO_MAX)
        goto drop;

    rcu_read_lock();
    proto = rcu_dereference(gre_proto[ver]);
    if (!proto || !proto->handler)
        goto drop_unlock;
    ret = proto->handler(skb);       // 调用具体 GRE 版本的处理函数
    rcu_read_unlock();
    return ret;
}
```

**GRE 头部解析（`gre_demux.c:62-143`）：**

```c
int gre_parse_header(struct sk_buff *skb, struct tnl_ptk_info *tpi,
                     bool *csum_err, __be16 proto, int nhs)
{
    greh = (struct gre_base_hdr *)(skb->data + nhs);
    // 拒绝 GRE_VERSION 和 GRE_ROUTING（路由记录，已废弃）
    if (unlikely(greh->flags & (GRE_VERSION | GRE_ROUTING)))
        return -EINVAL;

    // 将 GRE flags 转换为内核统一的 IP_TUNNEL_* 标志位
    gre_flags_to_tnl_flags(tpi->flags, greh->flags);
    hdr_len = gre_calc_hlen(tpi->flags);

    tpi->proto = greh->protocol;
    options = (__be32 *)(greh + 1);

    if (greh->flags & GRE_CSUM) {
        // 验证校验和
        skb_checksum_try_convert(skb, IPPROTO_GRE, null_compute_pseudo);
        options++;
    }
    if (greh->flags & GRE_KEY) {
        tpi->key = *options++;  // 提取 Key
    }
    if (greh->flags & GRE_SEQ) {
        tpi->seq = *options++;  // 提取序列号
    }
    // 特殊处理 WCCP v1/v2
    // 特殊处理 ERSPAN（提取 session ID 作为 key）
    return hdr_len;
}
```

**GRE 标志位映射（`include/net/gre.h:65-78`）：**

```c
// GRE flags (wire format) -> IP_TUNNEL flags (内核统一格式)
static inline void gre_flags_to_tnl_flags(unsigned long *dst, __be16 flags)
{
    __assign_bit(IP_TUNNEL_CSUM_BIT,    res, flags & GRE_CSUM);
    __assign_bit(IP_TUNNEL_ROUTING_BIT, res, flags & GRE_ROUTING);
    __assign_bit(IP_TUNNEL_KEY_BIT,     res, flags & GRE_KEY);
    __assign_bit(IP_TUNNEL_SEQ_BIT,     res, flags & GRE_SEQ);
    __assign_bit(IP_TUNNEL_STRICT_BIT,  res, flags & GRE_STRICT);
    __assign_bit(IP_TUNNEL_REC_BIT,     res, flags & GRE_REC);
    __assign_bit(IP_TUNNEL_VERSION_BIT, res, flags & GRE_VERSION);
    ip_tunnel_flags_copy(dst, res);
}
```

**GRE 网络协议注册（`gre_demux.c:195-198`）：**

```c
static const struct net_protocol net_gre_protocol = {
    .handler     = gre_rcv,
    .err_handler = gre_err,
};
// 注册为 IPPROTO_GRE (47) 的处理器
inet_add_protocol(&net_gre_protocol, IPPROTO_GRE);
```

### 4.3 IP-in-IP (ipip) 驱动

IP-in-IP（`net/ipv4/ipip.c`，IP 协议号 4）是最简单的隧道协议，直接将 IPv4 包封装在另一个 IPv4 包中，无任何额外头部字段。

**IP-in-IP 封装格式：**

```
+--------------------+
| Outer IPv4 Header  |  Protocol=4 (IPIP)
+--------------------+
| Inner IPv4 Header  |  原始数据包
+--------------------+
| Inner Payload      |
+--------------------+
```

IP-in-IP 使用 `ip_tunnel` 基础设施，注册为 `IPPROTO_IPIP` 的协议处理器。由于没有封装头部，开销最小，常用于固定点对点隧道（如 6in4 IPv6 过渡）。

---

## 5. tunnel 基础设施

### 5.1 ip_tunnel 通用框架

`ip_tunnel` 结构（`include/net/ip_tunnels.h:153-197`）是 GRE、IPIP、SIT 等 IP 隧道的公共基类：

```c
struct ip_tunnel {
    struct ip_tunnel __rcu  *next;     // 哈希桶链表
    struct hlist_node hash_node;       // 链入 ip_tunnel_net.tunnels

    struct net_device       *dev;      // 对应网络设备
    struct net              *net;      // 数据包 I/O 网络命名空间

    unsigned long err_time;            // 最后收到 ICMP 错误的时间
    int           err_count;           // ICMP 错误计数

    /* GRE 专用 */
    u32           i_seqno;             // 上次收到的序列号
    atomic_t      o_seqno;            // 下次发送的序列号
    int           tun_hlen;           // 隧道头预计算长度

    struct dst_cache dst_cache;        // 路由缓存

    struct ip_tunnel_parm_kern parms;  // 隧道参数（源/目的IP、flags、key等）

    int  encap_hlen;   // FOU/GUE 额外封装头长度
    int  hlen;         // = tun_hlen + encap_hlen
    struct ip_tunnel_encap encap;      // 额外封装类型（FOU, GUE）

    __u32 fwmark;
    bool  collect_md;  // 元数据收集模式
    bool  ignore_df;   // 忽略 DF 标志（允许分片）
};
```

**ip_tunnel_net — per-netns 隧道管理（`include/net/ip_tunnels.h:214-220`）：**

```c
struct ip_tunnel_net {
    struct net_device *fb_tunnel_dev;          // fallback 隧道设备
    struct rtnl_link_ops *rtnl_link_ops;
    struct hlist_head tunnels[IP_TNL_HASH_SIZE]; // 按(key,remote)哈希的隧道表
    struct ip_tunnel __rcu *collect_md_tun;    // metadata 模式的专用隧道
    int type;                                  // ARPHRD_* 类型
};
```

**隧道查找（`net/ipv4/ip_tunnel.c:81-169`）：**

`ip_tunnel_lookup` 按优先级（从精确到模糊）在哈希表中查找匹配隧道：

```
查找优先级（从高到低）：
1. 完全匹配：local + remote + key + link
2. 任意源：any-src + remote + key
3. 任意目的：local + any-dst（本地地址在 src 位置的情况）
4. 仅 Key 匹配：keyless 隧道作为 fallback
5. collect_md_tun：metadata 模式隧道
6. fb_tunnel_dev：最终 fallback 设备
```

**隧道接收（`net/ipv4/ip_tunnel.c:377-457`）：**

```c
int ip_tunnel_rcv(struct ip_tunnel *tunnel, struct sk_buff *skb,
                  const struct tnl_ptk_info *tpi, struct metadata_dst *tun_dst,
                  bool log_ecn_error)
{
    // 验证校验和标志是否匹配
    // 验证序列号（若启用）
    // 重置 skb 网络头到内层
    // ECN 解封装: IP_ECN_decapsulate()
    // 更新统计: dev_sw_netstats_rx_add()
    // 设置 skb->dev 为隧道设备
    // 若有 tun_dst: skb_dst_set() 附加元数据
    // gro_cells_receive() -> 送入 GRO
}
```

### 5.2 ip_tunnel_info 元数据

`ip_tunnel_info` 是内核中隧道元数据的统一结构，用于在网络栈层之间传递隧道信息，OVS、TC、BPF 等控制平面广泛使用。

**结构定义（`include/net/ip_tunnels.h:112-121`）：**

```c
struct ip_tunnel_info {
    struct ip_tunnel_key  key;          // 隧道 key（最核心，见下）
    struct ip_tunnel_encap encap;       // 附加封装（FOU/GUE）
    struct dst_cache      dst_cache;    // 路由缓存
    u8                    options_len;  // 选项长度（字节）
    u8                    mode;         // TX/RX/BRIDGE 模式标志
    u8                    options[] __counted_by(options_len); // Geneve 等选项数据
};
```

**ip_tunnel_key — 隧道键（`include/net/ip_tunnels.h:67-87`）：**

```c
struct ip_tunnel_key {
    __be64                tun_id;    // 64 bit 隧道 ID（VNI 的通用化）
    union {
        struct { __be32 src, dst; } ipv4;
        struct { struct in6_addr src, dst; } ipv6;
    } u;
    IP_TUNNEL_DECLARE_FLAGS(tun_flags); // 位图标志（IP_TUNNEL_KEY_BIT 等）
    __be32  label;    // IPv6 Flow Label
    u32     nhid;     // nexthop ID
    u8      tos;      // TOS/TC
    u8      ttl;      // TTL/HL
    __be16  tp_src;   // 传输层源端口（UDP tunnel）
    __be16  tp_dst;   // 传输层目的端口
    __u8    flow_flags;
};
```

**mode 标志（`include/net/ip_tunnels.h:97-99`）：**

```c
#define IP_TUNNEL_INFO_TX    0x01  // 发送方向的隧道参数
#define IP_TUNNEL_INFO_IPV6  0x02  // 使用 IPv6 地址
#define IP_TUNNEL_INFO_BRIDGE 0x04 // 桥接隧道 ID
```

**使用模式：**

在 OVS/Cilium 等控制平面中，`ip_tunnel_info` 存储在 `skb->_skb_refdst` 指向的 `metadata_dst` 中：

```
skb
 |
 +-- skb_dst(skb) -> metadata_dst
                          |
                          +-- type = METADATA_IP_TUNNEL
                          +-- u.tun_info (ip_tunnel_info)
                                    |
                                    +-- key.tun_id    = VNI/Geneve VNI
                                    +-- key.u.ipv4.dst = 远端 VTEP IP
                                    +-- key.tp_dst    = 目的 UDP 端口
                                    +-- options[]     = Geneve 选项
```

发送时，`vxlan_xmit_one` 和 `geneve_xmit` 都能从 `skb_tunnel_info(skb)` 取出这些参数（`COLLECT_METADATA` 模式）。

### 5.3 lwtunnel 轻量级隧道

lwtunnel（Lightweight Tunnel）是内核提供的一种机制，将隧道封装信息**直接附加到路由条目**（`dst_entry.lwtstate`），而非依赖独立的隧道设备。

**架构（`net/core/lwtunnel.c`）：**

```
路由表（fib 条目）
    |
    +-- fib_nh_exception / dst_entry
            |
            +-- lwtstate (lwtunnel_state)
                    |
                    +-- type (LWTUNNEL_ENCAP_*)
                    +-- ops  (lwtunnel_encap_ops)
                    |       .build_state()
                    |       .xmit()
                    |       .output()
                    |       .input()
                    +-- data[]  (协议相关参数)
```

支持的封装类型（`net/core/lwtunnel.c:38-64`）：

```c
switch (encap_type) {
    case LWTUNNEL_ENCAP_MPLS:      "MPLS"
    case LWTUNNEL_ENCAP_ILA:       "ILA"      // Identifier Locator Addressing
    case LWTUNNEL_ENCAP_SEG6:      "SEG6"     // SRv6
    case LWTUNNEL_ENCAP_BPF:       "BPF"      // BPF 程序作为 lwtunnel
    case LWTUNNEL_ENCAP_SEG6_LOCAL:"SEG6LOCAL"
    case LWTUNNEL_ENCAP_RPL:       "RPL"
    case LWTUNNEL_ENCAP_IOAM6:     "IOAM6"
    case LWTUNNEL_ENCAP_IP:   // IP-in-IP / GRE via 路由属性
    case LWTUNNEL_ENCAP_IP6:  // IPv6 封装
    case LWTUNNEL_ENCAP_XFRM: // IPsec
}
```

**lwtunnel 工作流程：**

```
ip route add 10.0.0.0/24 encap ip id 42 dst 192.168.1.1 via 192.168.0.1
                                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                  这部分信息存储在 lwtunnel_state 中

发送路径:
ip_output() [net/ipv4/ip_output.c:223]
    |
    +-- if (lwtunnel_xmit_redirect(dst->lwtstate))
    |       lwtunnel_xmit(skb)    <- 触发封装
    |
    v
lwtunnel_xmit() [net/core/lwtunnel.c:373]
    |
    +-- lws->ops->xmit(skb)   <- 调用协议特定封装
```

`lwtunnel_build_state` 在路由加载时解析 netlink 属性并创建 `lwtunnel_state`；`lwtunnel_xmit` 在发包路径上执行封装。

与传统隧道设备的对比：

| 特性           | 隧道设备 (vxlan0/gre0) | lwtunnel              |
|----------------|------------------------|----------------------|
| 设备可见性     | ifconfig 可见          | 无独立设备           |
| 配置方式       | ip link add            | ip route add encap   |
| 灵活性         | 每设备配置             | 每路由条目配置       |
| 应用场景       | 通用隧道               | MPLS/SRv6/BPF 路由   |

### 5.4 UDP tunnel offload (UDP GSO)

UDP tunnel offload 允许硬件网卡直接处理隧道报文的分段（GSO）和校验和计算，减少 CPU 开销。

**SKB GSO 类型（关键标志位）：**

```c
SKB_GSO_UDP_TUNNEL        // UDP 隧道 GSO（不含校验和）
SKB_GSO_UDP_TUNNEL_CSUM   // UDP 隧道 GSO（含内外层校验和）
SKB_GSO_GRE               // GRE 隧道 GSO
SKB_GSO_GRE_CSUM          // GRE + 校验和 GSO
SKB_GSO_TUNNEL_REMCSUM    // 远端校验和卸载 GSO
```

**VXLAN GSO 处理（`vxlan_build_skb` 中）：**

```c
// vxlan_core.c:2191-2191
int type = udp_sum ? SKB_GSO_UDP_TUNNEL_CSUM : SKB_GSO_UDP_TUNNEL;

// ...
err = iptunnel_handle_offloads(skb, type);
// iptunnel_handle_offloads 设置 skb_shinfo(skb)->gso_type
// 和 skb->encapsulation = 1，通知驱动这是隧道报文
```

**硬件卸载特性检查（`include/net/vxlan.h:364-393`）：**

```c
static inline netdev_features_t vxlan_features_check(struct sk_buff *skb,
                                                      netdev_features_t features)
{
    // 检查 skb 是否满足 VXLAN 硬件卸载条件：
    // 1. 是封装报文 (skb->encapsulation)
    // 2. 内层协议是以太帧 (ETH_P_TEB)
    // 3. 外层是 UDP (IPPROTO_UDP)
    // 4. UDP+VXLAN 头部长度正确
    if ((l4_hdr == IPPROTO_UDP) &&
        (skb->inner_protocol_type != ENCAP_TYPE_ETHER || ...))
        return features & ~(NETIF_F_CSUM_MASK | NETIF_F_GSO_MASK);
    return features;
}
```

**VXLAN headroom 计算（`include/net/vxlan.h:395-403`）：**

```c
static inline int vxlan_headroom(u32 flags)
{
    // VXLAN:     IP4/6 header + UDP + VXLAN + Ethernet header
    // VXLAN-GPE: IP4/6 header + UDP + VXLAN (无以太帧头)
    return (flags & VXLAN_F_IPV6 ? sizeof(struct ipv6hdr) :
                                   sizeof(struct iphdr)) +
           sizeof(struct udphdr) + sizeof(struct vxlanhdr) +
           (flags & VXLAN_F_GPE ? 0 : ETH_HLEN);
}
```

典型值：IPv4 VXLAN = 20 + 8 + 8 + 14 = **50 字节**

---

## 6. 整体架构总览

### 6.1 系统全局视图

```
+=========================================================+
|                  用户空间                                |
|  iproute2  bridge  OVS  Cilium  containerd  kubelet     |
+--------------------------+------------------------------+
           | netlink / ioctl
+----------v-------------------------------------------------+
|                    Linux 内核                              |
|                                                            |
|  +--------------------------------------------------+     |
|  |           虚拟隧道设备层                          |     |
|  |  vxlan0   geneve0   gre0   ipip0   wireguard0    |     |
|  +---------+--------+--------+-----+----------------+     |
|            |        |        |     |                      |
|  +---------v--------v--------v-----v----------------+     |
|  |              隧道封装核心                         |     |
|  |  vxlan_xmit   geneve_xmit   ip_tunnel_xmit       |     |
|  |  vxlan_rcv    geneve_rx     ip_tunnel_rcv         |     |
|  +---------+--------+--------+-----------------------+     |
|            |        |        |                            |
|  +---------v--------v--------v-----------------------+     |
|  |           UDP tunnel / GRE 基础设施               |     |
|  |  udp_tunnel_xmit_skb   gre_demux   lwtunnel       |     |
|  +---------+--------+--------------------------+-----+     |
|            |        |                          |          |
|  +---------v--------v--------------------------v-----+     |
|  |                   IP 路由层                       |     |
|  |   ip_output()   ip_forward()   ip_input()        |     |
|  |   lwtunnel_xmit (在路由 dst 中触发封装)           |     |
|  +---------------------------------------------------+     |
|                          |                                 |
|  +------------------------v--------------------------+     |
|  |                  网络设备驱动                     |     |
|  |  netif_rx  gro_cells_receive  udp_gso_segment     |     |
|  +---------------------------+-----+-----------+----+     |
+============================+=========+==========+=========+
           物理网卡            硬件 GSO   硬件 Csum
                               卸载       卸载
```

### 6.2 收包路径（VXLAN）

```
物理网卡 RX (DMA)
    |
    +-- [硬件 GRO] 或软件 GRO 合并
    |
    v
netif_receive_skb()
    |
    v
ip_input() -> ip_local_deliver()
    |
    v  (IPPROTO_UDP)
udp_rcv() -> __udp4_lib_rcv()
    |
    v  (根据 dest port 查找 socket，找到 VXLAN sock)
    |  (sk->sk_user_data = vxlan_sock)
    |
    v  (encap_rcv 钩子)
vxlan_rcv()
    |
    +-- 解析 VXLAN 头，提取 VNI
    +-- vxlan_vs_find_vni() 找到 vxlan_dev
    +-- __iptunnel_pull_header() 剥离封装头
    +-- vxlan_set_mac() -> vxlan_snoop() (FDB 学习)
    +-- 重置网络头，ECN 处理
    |
    v
gro_cells_receive(skb)
    |
    v
netif_rx(skb) -> 协议栈继续处理内层报文
```

### 6.3 发包路径（VXLAN）

```
内层应用 write() / sendmsg()
    |
    v  (内层协议栈路由)
vxlan0 dev->ndo_start_xmit
    |
    v
vxlan_xmit()
    |
    +-- FDB 查找: vxlan_find_mac_tx()
    +-- 获取 vxlan_rdst（远端 VTEP IP）
    |
    v
vxlan_xmit_one()
    |
    +-- 计算源端口（流哈希）
    +-- 路由查找: udp_tunnel_dst_lookup()
    +-- PMTU 检查
    |
    v
vxlan_build_skb()
    |
    +-- 扩展 headroom: skb_cow_head()
    +-- 处理 GSO: iptunnel_handle_offloads()
    +-- 填写 vxlanhdr（flags + vni）
    |
    v
udp_tunnel_xmit_skb()
    |
    +-- 填写外层 UDP 头
    +-- iptunnel_xmit() -> 填写外层 IP 头
    |
    v
ip_local_out() -> ip_output()
    |
    v  （若 lwtunnel 在路由上附加了 MPLS/SRv6 等则先触发）
netdev_start_xmit() -> 物理网卡驱动
    |
    +-- [硬件 GSO 分段] 或软件 gso_segment()
    +-- [硬件 Checksum 卸载]
    |
    v
物理网络传输
```

---

## 7. 关键 RCU 并发模型

VXLAN 内核实现大量使用 RCU（Read-Copy-Update）保证无锁高性能读取。

**主要 RCU 保护点：**

```
vxlan_dev.vn4_sock  __rcu    读侧: rcu_dereference()，写侧: rtnl_lock
vxlan_dev.vn6_sock  __rcu    同上
vxlan_fdb.nh        __rcu    nexthop 对象，读: rcu_access_pointer()
vxlan_rdst.list     RCU list 读: list_for_each_entry_rcu()
vxlan_sock.vni_list          读: hlist_for_each_entry_rcu()
gre_proto[]         __rcu    gre_demux: rcu_dereference()
```

**FDB 读写并发控制：**

```
读取（收发包热路径）:
    rcu_read_lock()
    vxlan_find_mac_rcu()  -> rhashtable_lookup()
    ... 使用 FDB 条目 ...
    rcu_read_unlock()

写入（学习/删除/用户配置）:
    spin_lock_bh(&vxlan->hash_lock)
    vxlan_fdb_update() / vxlan_fdb_destroy()
    spin_unlock_bh(&vxlan->hash_lock)
    // 删除时: call_rcu(&f->rcu, vxlan_fdb_free)
```

**时间戳无锁更新：**

FDB 条目的 `used` 和 `updated` 字段使用 `READ_ONCE/WRITE_ONCE` 而非锁，允许略微过时（在 timer 精度内），避免每次收包都抢锁：

```c
// vxlan_core.c:404-407
if (READ_ONCE(f->used) != now)
    WRITE_ONCE(f->used, now);
```

---

## 8. 性能与调优要点

### 8.1 源端口范围

VXLAN 源端口基于内层流的哈希计算，可通过以下参数配置：

```bash
# 查看当前配置
ip -d link show vxlan0 | grep dstport

# 设置源端口范围（影响 ECMP 负载均衡分布）
ip link add vxlan0 type vxlan id 100 \
    dstport 4789 \
    dev eth0 \
    port 1024 65535   # 源端口范围
```

内核中对应 `vxlan_config.port_min/port_max`，发送时调用：

```c
src_port = udp_flow_src_port(dev_net(dev), skb,
                             vxlan->cfg.port_min,
                             vxlan->cfg.port_max, true);
```

### 8.2 FDB 老化调优

```bash
# 设置 FDB 老化时间（秒），默认 300
ip link add vxlan0 type vxlan id 100 ageing 600

# 禁用动态学习（需要静态配置所有 FDB）
ip link add vxlan0 type vxlan id 100 nolearning
```

### 8.3 硬件 Offload

```bash
# 查看网卡是否支持 VXLAN offload
ethtool -k eth0 | grep -i vxlan

# 重要特性:
# tx-udp_tnl-segmentation  - 硬件 GSO 分段
# tx-udp_tnl-csum-segmentation - 带校验和的 GSO
```

### 8.4 COLLECT_METADATA 模式

在 OVS/Cilium/Flannel 等 SDN 场景中，通常启用 `COLLECT_METADATA` 模式，将隧道控制逻辑完全移交给用户空间或 BPF 程序：

```bash
ip link add vxlan0 type vxlan external  # external = COLLECT_METADATA
```

此模式下，`vxlan_xmit` 直接从 `skb` 的 `ip_tunnel_info` 获取所有参数，不使用内核的 FDB 机制。

### 8.5 VXLAN-GPE vs 标准 VXLAN

VXLAN-GPE 可以直接封装 IPv4/IPv6 报文（而非以太帧），减少 14 字节的以太帧头开销，适用于 L3 overlay 场景（如 NSH 服务链）。

```bash
ip link add vxlan_gpe0 type vxlan id 100 \
    dstport 4790 \
    gpe          # 启用 GPE
```

---

## 9. VXLAN 多播与单播学习模式

### 9.1 多播模式（Multicast Underlay）

VXLAN 使用 IP 多播传输 BUM（Broadcast/Unknown-unicast/Multicast）流量是最传统的部署方式。每个 VNI 映射到一个 IP 多播组，所有该 VNI 的 VTEP 加入同一多播组。

**多播组加入流程（`drivers/net/vxlan/vxlan_multicast.c:17`）：**

```c
// 通过 ip_mc_join_group() 加入 IP 多播组
int vxlan_igmp_join(struct vxlan_dev *vxlan, union vxlan_addr *rip,
                    int rifindex)
{
    union vxlan_addr *ip = (rip ? : &vxlan->default_dst.remote_ip);
    int ifindex = (rifindex ? : vxlan->default_dst.remote_ifindex);

    if (ip->sa.sa_family == AF_INET) {
        struct vxlan_sock *sock4 = rtnl_dereference(vxlan->vn4_sock);
        struct ip_mreqn mreq = {
            .imr_multiaddr.s_addr = ip->sin.sin_addr.s_addr,
            .imr_ifindex          = ifindex,
        };
        sk = sock4->sock->sk;
        lock_sock(sk);
        ret = ip_mc_join_group(sk, &mreq);  // 加入多播组
        release_sock(sk);
    }
    // IPv6 使用 ipv6_stub->ipv6_sock_mc_join()
}
```

离开多播组（`vxlan_multicast.c:51`）同样通过 `ip_mc_leave_group()` 实现。

**多播模式的 BUM 处理流程：**

```
发送未知单播/广播/多播流量:
    vxlan_xmit()
        |
        +-- FDB 查找目的 MAC -> 未找到
        +-- 查全零 MAC (all_zeros_mac) -> 找到 flood 条目
        +-- flood 条目的 remote_ip = 多播组地址 (如 239.1.1.1)
        |
        v
    vxlan_xmit_one()
        |
        +-- 目的 IP = 多播组地址
        +-- TTL 自动设为 1（组播默认 TTL）
        +-- udp_tunnel_xmit_skb() -> IP 多播路由
        |
        v
    所有加入该多播组的远端 VTEP 收到报文
        |
        v
    vxlan_rcv() -> vxlan_snoop() 学习源 MAC
```

**多播组配置示例：**

```bash
# 使用多播组 239.1.1.1，加入接口 eth0
ip link add vxlan100 type vxlan id 100 \
    group 239.1.1.1 \
    dev eth0 \
    dstport 4789

# 多播 FDB 条目（全零 MAC）会自动创建
bridge fdb show dev vxlan100
# 00:00:00:00:00:00 dst 239.1.1.1 via eth0 self permanent
```

### 9.2 单播头端复制（Head-End Replication）

在不支持多播的 Underlay 网络中（如多数公有云环境），使用单播头端复制：每个 VTEP 为每个远端 VTEP 维护一条全零 MAC 的 FDB 条目。

```
FDB 中的 flood 条目（全零 MAC）:
    00:00:00:00:00:00 -> rdst#1 (VTEP 192.168.1.1)
                      -> rdst#2 (VTEP 192.168.1.2)
                      -> rdst#3 (VTEP 192.168.1.3)

发送 BUM 流量时，vxlan_xmit_one() 对每个 rdst 单独克隆 skb 并发送
```

**静态配置单播头端复制：**

```bash
# 不使用多播，静态配置所有远端 VTEP
ip link add vxlan100 type vxlan id 100 dstport 4789 nolearning

# 添加 flood 条目（全零 MAC 对应各远端 VTEP）
bridge fdb append 00:00:00:00:00:00 dev vxlan100 dst 192.168.1.2
bridge fdb append 00:00:00:00:00:00 dev vxlan100 dst 192.168.1.3
```

### 9.3 动态单播学习

`VXLAN_F_LEARN` 标志开启后，VTEP 通过观察收到的报文自动学习远端 VTEP 地址，无需多播也无需静态配置：

```
步骤 1: 主机 A（在 VTEP1）发送数据给未知主机 B
    VTEP1: FDB 中无 B 的 MAC -> flood 到所有已知 VTEP

步骤 2: 主机 B（在 VTEP2）的报文到达 VTEP1
    vxlan_rcv() -> vxlan_snoop()
    学习到: {B_MAC, VNI} -> {VTEP2_IP}

步骤 3: 后续主机 A 发送给 B 的报文
    FDB 命中 -> 直接发往 VTEP2，不再泛洪
```

### 9.4 VXLAN 多播数据库（MDB）

当 `VXLAN_F_MDB` 标志启用时（`vxlan_core.c:2773`），VXLAN 内核实现了完整的多播数据库（MDB），支持 IGMP/MLD Snooping：

```c
// vxlan_core.c:2773-2786
if (vxlan->cfg.flags & VXLAN_F_MDB) {
    struct vxlan_mdb_entry *mdb_entry;

    rcu_read_lock();
    mdb_entry = vxlan_mdb_entry_skb_get(vxlan, skb, vni);
    if (mdb_entry) {
        netdev_tx_t ret;
        ret = vxlan_mdb_xmit(vxlan, mdb_entry, skb);
        rcu_read_unlock();
        return ret;
    }
    rcu_read_unlock();
}
```

MDB 功能由 `drivers/net/vxlan/vxlan_mdb.c` 实现，通过 IGMP/MLD Snooping 避免多播流量无差别泛洪，只向真正需要的 VTEP 复制。

---

## 10. VXLAN 多 VNI 过滤与 vnifilter

### 10.1 VNIFILTER 机制

传统 VXLAN 实现中，一个 VXLAN 设备只能处理一个 VNI。`VXLAN_F_VNIFILTER` 标志（由 `drivers/net/vxlan/vxlan_vnifilter.c` 实现）允许一个设备处理多个 VNI，在 `COLLECT_METADATA` 模式下特别有用。

**vxlan_vni_node — 每 VNI 节点（`vxlan_private.h`）：**

```
+------------------------------------------+
|          struct vxlan_vni_node           |
+------------------------------------------+
| vnode       | rhashtable 节点            |
| vni         | __be32 VNI 值              |
| hlist4      | 链入 vxlan_sock 的 VNI 链表 |
| hlist6      | IPv6 版本                  |
| stats       | per-VNI 统计               |
+------------------------------------------+
```

**rhashtable 参数（`vxlan_vnifilter.c:29-37`）：**

```c
const struct rhashtable_params vxlan_vni_rht_params = {
    .head_offset = offsetof(struct vxlan_vni_node, vnode),
    .key_offset  = offsetof(struct vxlan_vni_node, vni),
    .key_len     = sizeof(__be32),
    .nelem_hint  = 3,
    .max_size    = VXLAN_N_VID,        // 最大 16M VNI
    .obj_cmpfn   = vxlan_vni_cmp,
    .automatic_shrinking = true,
};
```

**使用场景：**

```bash
# 启用 vnifilter
ip link add vxlan0 type vxlan external vnifilter

# 添加多个 VNI
bridge vni add dev vxlan0 vni 100
bridge vni add dev vxlan0 vni 200
bridge vni add dev vxlan0 vni 300

# 查看 VNI 过滤器
bridge vni show dev vxlan0
```

此功能在 Kubernetes CNI 插件（如 Flannel）和多租户场景下广泛使用，一个 VXLAN 接口可以服务多个 VLAN/VRF。

---

## 11. VXLAN 与 EVPN 集成

### 11.1 EVPN 概述

EVPN（Ethernet VPN，RFC 7432/8365）是基于 BGP 的控制平面协议，用于分发 VXLAN 的 MAC/IP 绑定信息，替代了传统的 IP 多播 + 动态学习方案。

**EVPN 路由类型：**

```
EVPN 路由类型 2 (MAC/IP Advertisement Route):
    +------------------------------------------+
    | RD (Route Distinguisher, 8字节)           |
    | ESI (Ethernet Segment ID, 10字节)          |
    | Ethernet Tag ID (4字节)                    |
    | MAC Address Length (1字节)                 |
    | MAC Address (6字节)                        |
    | IP Address Length (1字节)                  |
    | IP Address (4或16字节)                     |
    | MPLS Label1 (VNI, 3字节)                  |
    | MPLS Label2 (可选, 3字节)                  |
    +------------------------------------------+

EVPN 路由类型 3 (Inclusive Multicast Ethernet Tag Route):
    用于通告 VTEP 地址，替代 IP 多播组发现
```

### 11.2 Linux 内核中的 EVPN 集成

Linux 内核本身不实现 BGP，而是通过以下组件协作实现 EVPN：

```
+--------------------------------------+
|          用户空间                     |
|  FRRouting (BGP/EVPN)                |
|     |                                |
|     +-- 学习到 MAC/IP 绑定            |
|     +-- 通过 netlink 写入 FDB/邻居表  |
+---------|----------------------------+
          | netlink (RTM_NEWNEIGH / RTM_NEWROUTE)
+---------v----------------------------+
|          Linux 内核                  |
|                                      |
|  VXLAN FDB (vxlan_fdb_update)        |
|     |                                |
|     +-- NUD_PERMANENT 条目           |
|     +-- remote_ip = 对端 VTEP IP     |
|     +-- remote_vni = 目标 VNI        |
|                                      |
|  ARP/NDP 表 (neigh_table)            |
|     |                                |
|     +-- IP -> MAC 映射               |
+--------------------------------------+
```

**FRRouting 写入 FDB 的方式：**

FRRouting 通过标准的 `RTM_NEWNEIGH` netlink 消息向内核写入 VXLAN FDB 条目：

```c
// 内核侧接收 RTM_NEWNEIGH 的入口
// net/core/neighbour.c -> neigh_add() -> vxlan_fdb_add_from_nl()
// vxlan_fdb_update() 最终写入 FDB
```

**VXLAN L2MISS 和 L3MISS 通知机制：**

当开启 `VXLAN_F_L2MISS` 或 `VXLAN_F_L3MISS` 时，内核在无法转发报文时向用户空间发送通知，控制平面可据此触发 BGP 查询：

```c
// vxlan_core.c:2804-2806
if ((vxlan->cfg.flags & VXLAN_F_L2MISS) &&
    !is_multicast_ether_addr(eth->h_dest))
    vxlan_fdb_miss(vxlan, eth->h_dest);
```

**EVPN 完整工作流程：**

```
步骤 1: 本地 MAC 学习
    VM 发送流量 -> 内核 VXLAN FDB 学习 -> FRR 从 FDB 读取
    FRR 通过 BGP 向所有对端 VTEP 通告 EVPN Type-2 路由

步骤 2: 远端 MAC 安装
    FRR 收到对端的 EVPN Type-2 路由
    -> 解析 MAC/IP 绑定和 VTEP IP
    -> RTM_NEWNEIGH -> 写入 vxlan FDB
    -> NUD_PERMANENT 条目 (静态，不老化)

步骤 3: VTEP 发现（Type-3 路由）
    FRR 通过 BGP Type-3 路由发现所有 VTEP
    -> 写入全零 MAC 的 FDB 条目（头端复制列表）
    -> 取代 IP 多播组

步骤 4: 数据平面转发
    内核 FDB 直接查找 -> 单播封装 -> 无需多播
```

**ARP Suppression（ARP 抑制）：**

EVPN 控制平面与 `VXLAN_F_PROXY` 配合，实现 ARP 抑制——当内核已有目标 IP 的 MAC 映射时，直接回复 ARP 请求而不泛洪：

```c
// vxlan_core.c:2752-2756
if (vxlan->cfg.flags & VXLAN_F_PROXY) {
    eth = eth_hdr(skb);
    if (ntohs(eth->h_proto) == ETH_P_ARP)
        return arp_reduce(dev, skb, vni);
    // IPv6: NDP Neighbor Solicitation -> neigh_reduce()
}
```

---

## 12. WireGuard：噪声协议与内核实现

### 12.1 WireGuard 概述

WireGuard（`drivers/net/wireguard/`）是 Linux 5.6 引入的现代 VPN 隧道协议，基于 Noise 协议框架，使用 ChaCha20-Poly1305 加密和 Curve25519 密钥交换，设计上极度简洁（内核代码约 4000 行）。

WireGuard 封装格式：

```
+--------------------+
| Outer IPv4/IPv6    |  UDP transport
+--------------------+
| UDP Header         |  可配置端口
+--------------------+
| WireGuard Header   |  message_data 结构
|  type=4 (DATA)     |  4字节 LE类型
|  key_idx           |  4字节：接收方会话索引
|  counter           |  8字节：64位单调递增计数器
+--------------------+
| Encrypted Payload  |  ChaCha20-Poly1305 加密
|  (AEAD ciphertext) |  内层 IP 包 + 16字节认证标签
+--------------------+
```

**消息类型（`drivers/net/wireguard/messages.h:56-62`）：**

```c
enum message_type {
    MESSAGE_INVALID             = 0,
    MESSAGE_HANDSHAKE_INITIATION = 1,  // 握手发起
    MESSAGE_HANDSHAKE_RESPONSE   = 2,  // 握手响应
    MESSAGE_HANDSHAKE_COOKIE     = 3,  // Cookie（DoS 防护）
    MESSAGE_DATA                 = 4   // 数据包
};
```

**数据包结构（`messages.h:105-110`）：**

```c
struct message_data {
    struct message_header header;  // __le32 type = 4
    __le32 key_idx;                // 接收方会话 key 索引
    __le64 counter;                // AEAD nonce
    u8 encrypted_data[];           // 变长加密载荷
};
```

### 12.2 Noise_IKpsk2 握手协议

WireGuard 实现了 `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s` 协议（`noise.c:28`）：

```
协议符号说明:
  I = 发起方知道响应方静态公钥
  K = 响应方知道发起方静态公钥（预共享）
  psk2 = 在第二个消息后混入预共享密钥

握手过程（两条消息）:

-> e, es, s, ss, {t}    发起方 -> 响应方
   e:  发起方临时公钥（unencrypted_ephemeral）
   es: DH(发起方临时私钥, 响应方静态公钥)
   s:  发起方静态公钥（encrypted_static, AEAD 加密）
   ss: DH(发起方静态私钥, 响应方静态公钥)（预计算）
   {t}: 加密时间戳（encrypted_timestamp，防重放）

<- e, ee, se, psk, {}   响应方 -> 发起方
   e:  响应方临时公钥
   ee: DH(响应方临时私钥, 发起方临时公钥)
   se: DH(响应方临时私钥, 发起方静态公钥)
   psk: 混入预共享密钥（可选）
   {}: 空载荷（AEAD，仅认证）
```

**握手发起消息结构（`messages.h:80-87`）：**

```c
struct message_handshake_initiation {
    struct message_header header;              // type=1
    __le32 sender_index;                       // 发起方会话索引
    u8 unencrypted_ephemeral[NOISE_PUBLIC_KEY_LEN];  // 32字节临时公钥
    u8 encrypted_static[noise_encrypted_len(NOISE_PUBLIC_KEY_LEN)]; // 48字节
    u8 encrypted_timestamp[noise_encrypted_len(NOISE_TIMESTAMP_LEN)]; // 28字节
    struct message_macs macs;                  // mac1 + mac2 (各16字节)
};
```

### 12.3 WireGuard 核心数据结构

**wg_device（`drivers/net/wireguard/device.h:40-57`）：**

```c
struct wg_device {
    struct net_device *dev;
    struct crypt_queue encrypt_queue, decrypt_queue, handshake_queue;
    struct sock __rcu *sock4, *sock6;       // UDP socket
    struct net __rcu  *creating_net;
    struct noise_static_identity static_identity; // 本机静态密钥对
    struct workqueue_struct *packet_crypt_wq;     // 加解密工作队列
    struct workqueue_struct *handshake_receive_wq;
    struct workqueue_struct *handshake_send_wq;
    struct cookie_checker    cookie_checker;      // DoS Cookie 验证
    struct pubkey_hashtable *peer_hashtable;      // 公钥 -> peer 映射
    struct index_hashtable  *index_hashtable;     // 会话索引 -> peer 映射
    struct allowedips        peer_allowedips;     // AllowedIPs 前缀树
    struct mutex device_update_lock, socket_update_lock;
    struct list_head peer_list;                   // 所有 peer 链表
    atomic_t handshake_queue_len;
    unsigned int num_peers;
    u32 fwmark;
    u16 incoming_port;
};
```

**wg_peer（`drivers/net/wireguard/peer.h:37-67`）：**

```c
struct wg_peer {
    struct wg_device    *device;
    struct prev_queue    tx_queue, rx_queue;     // 待加/解密队列
    struct sk_buff_head  staged_packet_queue;   // 握手完成前暂存的包
    struct noise_keypairs keypairs;             // 当前/前一/下一个密钥对
    struct endpoint      endpoint;              // 对端地址（IPv4或IPv6）
    struct dst_cache     endpoint_cache;        // 路由缓存
    struct noise_handshake handshake;           // 握手状态机
    atomic64_t last_sent_handshake;
    struct work_struct transmit_handshake_work;
    u64 rx_bytes, tx_bytes;
    // 定时器：重传握手、保活、密钥轮换
    struct timer_list timer_retransmit_handshake;
    struct timer_list timer_send_keepalive;
    struct timer_list timer_new_handshake;
    struct timer_list timer_zero_key_material;
    u16 persistent_keepalive_interval;
    struct kref refcount;
    struct list_head allowedips_list;           // 该 peer 的 AllowedIPs 列表
    struct napi_struct napi;                    // NAPI 接收
    u64 internal_id;
};
```

**noise_keypair — 对称密钥对（`noise.h:30-41`）：**

```c
struct noise_keypair {
    struct index_hashtable_entry entry;   // 会话索引查找
    struct noise_symmetric_key sending;   // 发送密钥
    atomic64_t sending_counter;           // 发送计数器（nonce）
    struct noise_symmetric_key receiving; // 接收密钥
    struct noise_replay_counter receiving_counter; // 重放防护窗口
    __le32 remote_index;                 // 对端的会话索引
    bool i_am_the_initiator;             // 是否为握手发起方
    struct kref refcount;
    struct rcu_head rcu;
    u64 internal_id;
};
```

**noise_keypairs — 三代密钥管理（`noise.h:43-48`）：**

```c
struct noise_keypairs {
    struct noise_keypair __rcu *current_keypair;   // 当前使用中
    struct noise_keypair __rcu *previous_keypair;  // 上一个（过渡期使用）
    struct noise_keypair __rcu *next_keypair;      // 握手完成待激活
    spinlock_t keypair_update_lock;
};
```

这三代密钥的设计允许在密钥轮换期间（`REKEY_AFTER_TIME = 120` 秒）平滑过渡，不丢包。

### 12.4 AllowedIPs 路由表

WireGuard 使用前缀树（trie）实现 AllowedIPs，决定哪些目的 IP 通过哪个 peer 发送，以及验证收到的报文的合法性。

**allowedips_node（`drivers/net/wireguard/allowedips.h:15-27`）：**

```c
struct allowedips_node {
    struct wg_peer __rcu *peer;           // 对应的 peer
    struct allowedips_node __rcu *bit[2]; // 子节点（左/右）
    u8 cidr, bit_at_a, bit_at_b, bitlen; // 前缀信息
    u8 bits[16] __aligned(__alignof(u64)); // IP 地址（最长 IPv6 = 16字节）
    unsigned long parent_bit_packed;
    // ...
};

struct allowedips {
    struct allowedips_node __rcu *root4;  // IPv4 前缀树根
    struct allowedips_node __rcu *root6;  // IPv6 前缀树根
    u64 seq;                              // 版本号
};
```

**两个方向的查找：**
- 发送：`wg_allowedips_lookup_dst(table, skb)` — 目的 IP 匹配哪个 peer
- 接收验证：`wg_allowedips_lookup_src(table, skb)` — 解密后的源 IP 是否在该 peer 的允许范围内

### 12.5 WireGuard 发送路径

```
ndo_start_xmit(skb, wg_dev)
    |
    v
wg_xmit()  [send.c]
    |
    +-- 内层 IP 包的目的地址 -> wg_allowedips_lookup_dst()
    +-- 找到对应 peer
    +-- 检查是否有可用 keypair
    |       若没有 -> 暂存到 staged_packet_queue
    |               触发握手: wg_packet_send_queued_handshake_initiation()
    |
    +-- 将 skb 入队 peer->tx_queue
    |
    v
encrypt_worker (workqueue, 多核并行)
    |
    +-- 取出 keypair
    +-- 分配 message_data 头部空间
    +-- counter = atomic64_inc_return(&keypair->sending_counter)
    +-- chacha20poly1305_encrypt(skb, key, counter)
        AEAD 加密 + 认证标签
    |
    v
wg_socket_send_skb_to_peer()
    |
    +-- 路由查找 peer->endpoint
    +-- 填写外层 UDP/IP 头
    +-- ip_send_skb() / ip6_send_skb()
```

**握手发起（`send.c:21`）：**

```c
static void wg_packet_send_handshake_initiation(struct wg_peer *peer)
{
    struct message_handshake_initiation packet;

    // 速率限制：REKEY_TIMEOUT=5秒内不重发
    if (!wg_birthdate_has_expired(atomic64_read(&peer->last_sent_handshake),
                                  REKEY_TIMEOUT))
        return;

    atomic64_set(&peer->last_sent_handshake, ktime_get_coarse_boottime_ns());

    if (wg_noise_handshake_create_initiation(&packet, &peer->handshake)) {
        wg_cookie_add_mac_to_packet(&packet, sizeof(packet), peer);
        wg_socket_send_buffer_to_peer(peer, &packet, sizeof(packet),
                                      HANDSHAKE_DSCP);  // DSCP=0x88 (AF41)
        wg_timers_handshake_initiated(peer);
    }
}
```

### 12.6 WireGuard 接收路径

```
UDP socket 收到数据包 (wg_socket_receive_handler)
    |
    v
wg_receive_worker()  [receive.c]
    |
    +-- prepare_skb_header() 验证 UDP 头部
    +-- validate_header_len() 按消息类型分发:
    |
    +--[MESSAGE_HANDSHAKE_INITIATION]
    |       wg_noise_handshake_consume_initiation()
    |       curve25519 DH 运算
    |       wg_noise_handshake_create_response()
    |       发送 MESSAGE_HANDSHAKE_RESPONSE
    |
    +--[MESSAGE_HANDSHAKE_RESPONSE]
    |       wg_noise_handshake_consume_response()
    |       wg_noise_handshake_begin_session() -> 激活 keypair
    |       发送暂存的数据包 (staged_packet_queue)
    |
    +--[MESSAGE_DATA]
            从 key_idx 查找 keypair (index_hashtable)
            chacha20poly1305_decrypt()
            wg_allowedips_lookup_src() 验证源 IP 合法性
            netif_rx(skb) 送入协议栈
```

### 12.7 密钥生命周期管理

WireGuard 密钥轮换参数（`messages.h:40-54`）：

```c
enum limits {
    REKEY_AFTER_MESSAGES  = 1ULL << 60,  // 发送 2^60 包后强制重新握手
    REJECT_AFTER_MESSAGES = U64_MAX - COUNTER_WINDOW_SIZE - 1, // 拒绝阈值
    REKEY_TIMEOUT         = 5,           // 握手超时秒数
    REKEY_AFTER_TIME      = 120,         // 120秒后主动重新握手
    REJECT_AFTER_TIME     = 180,         // 180秒后拒绝使用旧密钥
    MAX_PEERS_PER_DEVICE  = 1U << 20,   // 最大 peer 数量（约 100 万）
};
```

```
密钥生命周期:
  0s                120s             180s
  |---[可用]---------|---[降级]--------|---[失效]-->
                    ^                ^
                    REKEY_AFTER_TIME REJECT_AFTER_TIME
                    触发主动重新握手  旧密钥被拒绝使用

密钥轮换流程:
  握手完成 -> next_keypair 就绪
  发送第一个用 next_keypair 加密的数据包
  -> add_new_keypair():
      previous_keypair = current_keypair
      current_keypair = next_keypair
      next_keypair = NULL
  -> 旧 previous_keypair 在 RCU 宽限期后释放
```

**重放攻击防护（`noise.h:18-22`）：**

```c
struct noise_replay_counter {
    u64 counter;                                          // 最高已见计数器
    spinlock_t lock;
    unsigned long backtrack[COUNTER_BITS_TOTAL / BITS_PER_LONG]; // 8192 bit 窗口
};

// COUNTER_WINDOW_SIZE = COUNTER_BITS_TOTAL - COUNTER_REDUNDANT_BITS
//                     = 8192 - 64 = 8128
// 允许乱序接收窗口大小：8128 个包
```

---

## 13. IPsec xfrm 框架深度分析

### 13.1 xfrm 框架概述

xfrm（Transform）是 Linux 内核的 IPsec 实现框架（`net/xfrm/`），提供 AH/ESP/IPComp 等安全协议的统一接口。xfrm 有两个核心概念：**安全策略（SP）** 和 **安全关联（SA）**。

```
+-------------------------------------------+
|              xfrm 框架结构                 |
+-------------------------------------------+
|                                           |
|  SPD (Security Policy Database)           |
|    xfrm_policy                            |
|    按 (方向, 选择符) 查找策略              |
|                                           |
|  SAD (Security Association Database)      |
|    xfrm_state                             |
|    按 (SPI, 目的IP, 协议) 查找 SA          |
|                                           |
|  xfrm_dst (策略->SA 绑定缓存)             |
|    dst_entry 链（可叠加多个 SA）           |
|                                           |
+-------------------------------------------+
```

### 13.2 xfrm_state — 安全关联

`xfrm_state`（`include/net/xfrm.h:188`）代表一个单向的 IPsec SA，包含所有加解密所需的参数：

```c
struct xfrm_state {
    // 哈希表节点（按 bydst / bysrc / byspi 三种索引）
    struct hlist_node bydst;
    struct hlist_node bysrc;
    struct hlist_node byspi;
    struct hlist_node byseq;

    refcount_t  refcnt;
    spinlock_t  lock;

    struct xfrm_id id;         // {daddr, spi, proto}  SA 唯一标识
    struct xfrm_selector sel;  // 选择符（src/dst IP/port/proto 过滤）
    struct xfrm_mark mark;     // fwmark 过滤

    struct {
        u32 reqid;             // 关联 SP 与 SA 的 ID
        u8  mode;              // XFRM_MODE_TRANSPORT / TUNNEL / BEET
        u8  replay_window;     // 重放窗口大小
        u8  aalgo, ealgo, calgo; // 算法 ID
        u8  flags;
        u16 family;
        xfrm_address_t saddr;  // 本端隧道 IP
        int header_len;        // 封装头长度
        int trailer_len;       // 认证尾长度
    } props;

    struct xfrm_algo_auth *aalg;   // 认证算法（AH/ESP-HMAC）
    struct xfrm_algo      *ealg;   // 加密算法（ESP 的加密部分）
    struct xfrm_algo_aead *aead;   // AEAD 算法（如 AES-GCM）

    struct xfrm_replay_state replay;    // 重放检测状态
    struct xfrm_replay_state_esn *replay_esn; // 扩展序列号

    struct xfrm_dev_offload xso;   // 硬件卸载信息
    struct xfrm_mode inner_mode;   // 内层模式
    struct xfrm_mode outer_mode;   // 外层模式

    const struct xfrm_type *type;  // 协议操作（AH/ESP/IPComp）
    void *data;                    // 协议私有数据
};
```

**SA 查找哈希表（`xfrm_state.c:42-48`）：**

```
SA 有三个哈希表索引：
1. bydst: hash(spi, daddr, proto)  -- 按 SPI 查找（接收解密用）
2. bysrc: hash(daddr, saddr, reqid) -- 按目的+reqid 查找（发送加密用）
3. byspi: hash(daddr, spi, proto)   -- SPI 唯一性检查
```

### 13.3 xfrm_policy — 安全策略

`xfrm_policy`（`include/net/xfrm.h:632`）定义了哪些流量需要经过 IPsec 处理：

```c
struct xfrm_policy {
    struct hlist_node bydst;     // SPD 哈希表节点（精确匹配）
    struct hlist_node byidx;     // 按策略 index 查找

    rwlock_t    lock;
    refcount_t  refcnt;
    u32         priority;        // 优先级（越小越高）
    u32         index;           // 策略唯一 ID
    u32         if_id;           // 虚拟 xfrm 接口 ID
    struct xfrm_selector selector;   // 流量选择符
    struct xfrm_lifetime_cfg lft;    // 生命周期配置

    u8 type;    // XFRM_POLICY_TYPE_MAIN / SUB
    u8 action;  // XFRM_POLICY_ALLOW / BLOCK
    u8 xfrm_nr; // 模板数量（SA 链深度）
    struct xfrm_tmpl xfrm_vec[XFRM_MAX_DEPTH]; // SA 模板数组

    struct xfrm_dev_offload xdo; // 硬件卸载
};
```

**xfrm_tmpl — SA 模板（策略中引用 SA 的方式）：**

```c
struct xfrm_tmpl {
    struct xfrm_id id;         // SA 的 id（daddr/spi/proto）
    xfrm_address_t saddr;      // SA 源地址
    u32 reqid;                 // 关联 SA 的 reqid
    u8  mode;                  // 传输或隧道模式
    u8  share;                 // SA 共享策略
    u8  optional;              // 可选（不强制有 SA）
    u8  allalgs;               // 允许任何算法
    u32 aalgos, ealgos, calgos; // 算法掩码
};
```

### 13.4 IPsec 策略数据库（SPD）组织

SPD 使用两种数据结构（`xfrm_policy.c:79-118`）：

```
精确策略（精确前缀，IPv4 >= /16，IPv6 >= /48）：
    哈希表 net->xfrm.policy_bydst[]

模糊策略（短前缀或通配地址）：
    xfrm_pol_inexact_bin（rhashtable）
    按 (dir, type, family, if_id) 分组
    每组内有两棵红黑树：
        root_d: 按 daddr/prefix 排序
        root_s: 按 saddr/prefix 排序
```

模糊策略查找返回四组候选（`xfrm_policy.c:107`）：
1. `any:any` 通配策略
2. `any:daddr` 仅目的地址匹配
3. `saddr:daddr` 两者都匹配
4. `saddr:any` 仅源地址匹配

最终从候选中选择优先级最低（数值最小）的策略。

### 13.5 IPsec 发送路径

```
ip_output()
    |
    v  [若存在 xfrm_dst]
xfrm_output()  [net/xfrm/xfrm_output.c]
    |
    +-- xfrm_output2() 循环处理 SA 链
    |       |
    |       +-- x->outer_mode.flags & XFRM_MODE_FLAG_TUNNEL
    |       |       xfrm4_tunnel_output() 添加外层 IP 头
    |       |
    |       +-- x->type->output(x, skb)
    |               ESP:  esp_output() -> AEAD 加密
    |               AH:   ah_output() -> HMAC 认证
    |
    +-- 若还有下一个 SA（SA 链）: 继续 xfrm_output2()
    |
    v
ip_output() (外层 IP)
    |
    v
物理网络发送
```

xfrm 支持 SA 链（多个 SA 叠加），例如先 ESP 加密再 AH 认证，或者嵌套隧道。

**xfrm 隧道模式封装（`xfrm_output.c:65-78`）：**

```c
// 传输模式（不添加外层 IP）
static int xfrm4_transport_output(struct xfrm_state *x, struct sk_buff *skb)
{
    struct iphdr *iph = ip_hdr(skb);
    int ihl = iph->ihl * 4;

    skb_set_inner_transport_header(skb, skb_transport_offset(skb));
    skb_set_network_header(skb, -x->props.header_len);
    // 移动原始 IP 头，在前面插入 AH/ESP 头
    memmove(skb_network_header(skb), iph, ihl);
    return 0;
}
```

### 13.6 IPsec 接收路径

```
ip_input()
    |
    v  (IPPROTO_ESP=50 / IPPROTO_AH=51)
xfrm_input()  [net/xfrm/xfrm_input.c]
    |
    +-- 按 (SPI, daddr, proto) 查找 xfrm_state (SA)
    +-- x->type->input(x, skb)
    |       ESP: esp_input() -> AEAD 解密 + 验证
    |       AH:  ah_input() -> HMAC 验证
    +-- 重放检测: xfrm_replay_check()
    +-- 选择符验证: xfrm_selector_match()
    +-- 策略检查: __xfrm_policy_check()
    |
    v
内层报文继续处理 (ip_input 或 netif_rx)
```

**重放窗口检测（`net/xfrm/xfrm_replay.c`）：**

```
接收计数器: u64 counter（已见最大值）
滑动窗口:   backtrack[COUNTER_BITS_TOTAL / 64]（位图，标记已收到的计数器）

检测逻辑:
  若 seq <= counter - WINDOW_SIZE: 丢包（过于古老）
  若 seq > counter:               更新 counter，滑动窗口
  若 seq 在窗口内:                检查位图（重复包丢弃）
```

### 13.7 xfrm 硬件卸载

`net/xfrm/xfrm_device.c` 实现了 IPsec 硬件卸载接口，现代网卡（如 Mellanox ConnectX-5+）可以直接在网卡中完成 ESP 加解密：

```
XFRM_DEV_OFFLOAD_CRYPTO:  仅卸载加密操作，策略处理仍在软件
XFRM_DEV_OFFLOAD_PACKET:  完全卸载（加密+封装+策略匹配）
```

卸载方向：
```c
enum {
    XFRM_DEV_OFFLOAD_IN  = 1,  // 接收（解密）卸载
    XFRM_DEV_OFFLOAD_OUT,      // 发送（加密）卸载
    XFRM_DEV_OFFLOAD_FWD,      // 转发路径卸载
};
```

**xfrm_dev_offload 结构（`include/net/xfrm.h:149-168`）：**

```c
struct xfrm_dev_offload {
    struct net_device *dev;          // 卸载到的物理网卡
    netdevice_tracker dev_tracker;
    struct net_device *real_dev;     // bonding 场景下的实际设备
    unsigned long offload_handle;    // 驱动私有句柄
    u8 dir   : 2;  // IN / OUT / FWD
    u8 type  : 2;  // CRYPTO / PACKET
    u8 flags : 2;  // XFRM_DEV_OFFLOAD_FLAG_ACQ
};
```

---

## 14. 隧道元数据与 OVS 集成

### 14.1 OVS 与 COLLECT_METADATA 模式

Open vSwitch（OVS）是 Linux 内核中最广泛使用的虚拟交换机，在 VXLAN/Geneve 隧道上与内核的 `COLLECT_METADATA` 模式深度集成。

**OVS 隧道工作模式：**

```
+---------------------------------------------+
|                 OVS 数据面                   |
|                                              |
|  Flow Table (哈希表)                         |
|    match: {in_port, tunnel_id, src_ip, ...}  |
|    action: {output(port), set_field, ...}    |
|                                              |
|  隧道端口 (vxlan0/geneve0, external 模式)    |
+----------|----------------------------------+
           |  metadata_dst (ip_tunnel_info)
           |
+----------v----------------------------------+
|                Linux 内核                   |
|                                             |
|  vxlan_rcv() -> COLLECT_METADATA           |
|    -> 填充 metadata_dst                     |
|    -> skb_dst_set(skb, tun_dst)             |
|    -> 送入 OVS 的 napi_gro_receive()        |
|                                             |
|  OVS action: set tunnel_info               |
|    -> ip_tunnel_info 写入 skb               |
|    -> vxlan_xmit() 读取并封装               |
+---------------------------------------------+
```

**OVS 读取隧道元数据：**

```c
// OVS 内核模块通过 skb_tunnel_info() 获取元数据
struct ip_tunnel_info *tun_info = skb_tunnel_info(skb);
if (tun_info && tun_info->mode & IP_TUNNEL_INFO_RX) {
    // 读取 VNI
    __be64 tun_id = tun_info->key.tun_id;
    // 读取远端 VTEP IP
    __be32 remote_ip = tun_info->key.u.ipv4.src;
    // 读取 Geneve 选项
    u8 *opts = ip_tunnel_info_opts(tun_info);
    u8 opts_len = tun_info->options_len;
}
```

**OVS 写入隧道元数据（发送方向）：**

```c
// OVS 设置隧道参数后交给内核驱动封装
struct metadata_dst *tun_dst = tun_rx_dst(ip_tunnel_info_opts_len(info));
ip_tunnel_key_init(&tun_dst->u.tun_info.key,
                   remote_ip, local_ip,
                   tos, ttl,
                   0 /* tp_src */, dst_port,
                   tun_id,
                   tun_flags);
// 将 metadata_dst 绑定到 skb
skb_dst_set(skb, &tun_dst->dst);
// 交给 vxlan0/geneve0 的 ndo_start_xmit
dev_queue_xmit(skb);
```

### 14.2 TC 隧道动作（TC tunnel_key）

Linux TC（Traffic Control）的 `tunnel_key` 动作可以设置或清除 skb 的 `ip_tunnel_info`，与 `COLLECT_METADATA` 模式配合实现基于 TC 的隧道控制：

```bash
# TC flower + tunnel_key: 设置隧道元数据发送 VXLAN
tc filter add dev vxlan0 protocol ip parent ffff: flower \
    ip_proto tcp \
    action tunnel_key set \
        src_ip 10.0.0.1 \
        dst_ip 10.0.0.2 \
        id 100 \
        dst_port 4789
```

### 14.3 BPF 与隧道元数据

BPF 程序可以通过辅助函数直接读写隧道元数据：

```c
// BPF 辅助函数（内核提供的 BPF API）
// 读取隧道 key
bpf_skb_get_tunnel_key(skb, &key, sizeof(key), 0);
// 读取隧道 opt（Geneve 选项等）
bpf_skb_get_tunnel_opt(skb, opt_data, opt_size);

// 写入隧道 key（配合 redirect 到 vxlan 设备）
bpf_skb_set_tunnel_key(skb, &key, sizeof(key), 0);
bpf_skb_set_tunnel_opt(skb, opt_data, opt_size);
```

这使得 BPF TC 程序可以实现自定义的隧道封装逻辑，例如：根据流量特征动态选择目标 VTEP，或在 Geneve 选项中写入服务链信息（NSH）。

### 14.4 Cilium 的隧道模型

Cilium（基于 BPF 的容器网络）使用 Geneve `COLLECT_METADATA` 模式，将所有路由决策移至 BPF 程序：

```
Pod A (节点1)
    |
    v BPF TC egress 程序
    |   bpf_skb_set_tunnel_key() 设置目标节点 IP 和 VNI
    |
    v
geneve0 (external 模式)
    |   geneve_xmit() 从 ip_tunnel_info 读取参数并封装
    |
    v
物理网络

节点2 物理网卡
    |
    v
geneve_rcv() COLLECT_METADATA
    |   填充 metadata_dst
    |
    v BPF TC ingress 程序
    |   bpf_skb_get_tunnel_key() 读取 VNI/源节点 IP
    |   安全策略检查、流量统计
    |
    v
Pod B (节点2)
```

---

## 15. 硬件卸载：Checksum Offload 与 TSO

### 15.1 隧道报文的校验和挑战

隧道封装引入了两层校验和问题：外层报文需要校验和，内层报文也可能需要校验和。Linux 内核通过 `skb->ip_summed` 状态机管理这一复杂性。

**ip_summed 状态值：**

```
CHECKSUM_NONE:        不需要计算校验和（或已失效）
CHECKSUM_UNNECESSARY: 已验证（硬件完成或不需要）
CHECKSUM_COMPLETE:    硬件计算了 csum（存在 skb->csum）
CHECKSUM_PARTIAL:     需要软件/硬件完成计算（存在 skb->csum_start/offset）
```

**VXLAN 中的校验和处理流程：**

```
内层 skb (来自 VM/容器):
    ip_summed = CHECKSUM_PARTIAL
    csum_start = 指向 TCP/UDP 头
    csum_offset = TCP/UDP checksum 字段偏移

vxlan_build_skb():
    1. REMCSUM 模式: 将内层 CHECKSUM_PARTIAL 信息编码进 VXLAN 头
       vxh->vx_flags |= VXLAN_HF_RCO
       内层 checksum 由接收端网卡计算

    2. 普通模式: iptunnel_handle_offloads()
       skb->encapsulation = 1
       设置 gso_type = SKB_GSO_UDP_TUNNEL_CSUM
       外层 UDP checksum: CHECKSUM_PARTIAL

    3. 无校验和模式 (VXLAN_F_UDP_ZERO_CSUM_TX):
       外层 UDP checksum = 0 (合法的IPv4行为)
```

### 15.2 GSO（Generic Segmentation Offload）分层

隧道报文的 GSO 分段需要同时处理外层和内层报头：

```
大帧 (超过 MTU 的 VXLAN 封装报文):

+----------+---+--------+------+-------------------+
| Outer IP | UDP| VXLAN | Inner ETH + Inner IP | TCP | 大载荷 |
+----------+---+--------+------+-------------------+

GSO 分段后（例如 MTU=1500，内层 MSS=1400）:

报文 1:
+----------+---+--------+------+-------------------+
| Outer IP | UDP| VXLAN | Inner IP | TCP | 载荷1(1400B) |
+----------+---+--------+------+-------------------+

报文 2:
+----------+---+--------+------+-------------------+
| Outer IP | UDP| VXLAN | Inner IP | TCP | 载荷2(1400B) |
+----------+---+--------+------+-------------------+
```

**`skb->encapsulation` 标志：**

当 `skb->encapsulation = 1` 时，内核的 GSO 分段逻辑（`udp_gso_segment` 等）知道需要保留外层头部并只对内层进行分段。分段完成后每个分段都有独立的外层头。

**硬件 TSO 卸载能力协商：**

```
网卡特性 (ethtool -k):
  tx-udp_tnl-segmentation:         on   -- UDP 隧道 TSO (无校验和)
  tx-udp_tnl-csum-segmentation:    on   -- UDP 隧道 TSO (含校验和)
  tx-gre-segmentation:             on   -- GRE 隧道 TSO
  rx-udp_tunnel-port-offload:      on   -- 硬件识别 VXLAN/Geneve 端口
```

当网卡支持 `tx-udp_tnl-csum-segmentation` 时，带 GSO 的大帧可以直接交给网卡完成分段和校验和计算，CPU 开销接近零。

**`vxlan_features_check` — 特性降级（`include/net/vxlan.h:364`）：**

```c
static inline netdev_features_t vxlan_features_check(struct sk_buff *skb,
                                                       netdev_features_t features)
{
    u8 l4_hdr = 0;

    if (!skb->encapsulation)
        return features;

    // 只有内层协议是以太帧（ETH_P_TEB）才能用隧道卸载
    if (skb->inner_protocol_type != ENCAP_TYPE_ETHER ||
        skb->inner_protocol != htons(ETH_P_TEB) || ...) {
        // 降级：去掉校验和和 GSO 相关特性
        return features & ~(NETIF_F_CSUM_MASK | NETIF_F_GSO_MASK);
    }
    return features;
}
```

这是防止不支持的内层协议被错误地卸载到硬件的重要保护。

### 15.3 VXLAN TX Checksum 策略

```
IPv4 下层 + 内层校验和完整:
    VXLAN_F_UDP_ZERO_CSUM_TX 未设置:
        外层 UDP csum 为 CHECKSUM_PARTIAL（软件或硬件完成）
    VXLAN_F_UDP_ZERO_CSUM_TX 已设置:
        外层 UDP csum = 0（允许，RFC 768 允许 UDP IPv4 csum=0）

IPv6 下层:
    外层 UDP csum 是必须的（RFC 2460 强制要求）
    VXLAN_F_UDP_ZERO_CSUM6_TX 控制是否零校验和

内层 REMCSUM:
    VXLAN_HF_RCO 置位，接收端（或其网卡）计算内层校验和
    适用于接收端网卡支持校验和计算、而发送端不支持的场景
```

### 15.4 接收路径的 GRO 优化

GRO（Generic Receive Offload）将多个同流的小帧合并为一个大帧再送入协议栈，减少 CPU 处理次数。VXLAN/Geneve 都支持 GRO：

```
硬件 (或软件 GRO):
    收到多个 VXLAN 报文 (同 VNI, 同内层 5-tuple)
    -> GRO 合并为一个大 skb
    -> 一次 vxlan_rcv() 处理整批数据

gro_cells_receive() [vxlan_rcv 的最后一步]:
    将合并后的 skb 送入 GRO cell 队列
    由 NAPI 轮询取出 -> netif_receive_skb()

VXLAN GRO 条件（需要完全匹配）:
    - 相同 VNI
    - 相同外层 src/dst IP
    - 相同外层 UDP src/dst port
    - 内层协议匹配（TCP/IPv4 等）
    - 内层 5 元组匹配
```

Geneve 的 GRO hint 选项正是为了加速这一匹配过程，避免每次都重新解析内层协议头。

### 15.5 VXLAN 硬件卸载通知机制

内核通过 `udp_tunnel_notify_add_rx_port` / `udp_tunnel_notify_del_rx_port` 向网卡驱动通知 VXLAN 端口，使驱动能在硬件中识别 VXLAN 报文：

```c
// vxlan_core.c:1497-1500 (删除时)
udp_tunnel_notify_del_rx_port(vs->sock,
    (vs->flags & VXLAN_F_GPE) ?
    UDP_TUNNEL_TYPE_VXLAN_GPE :
    UDP_TUNNEL_TYPE_VXLAN);
```

网卡驱动收到通知后会将 VXLAN 端口写入硬件寄存器，之后收到该端口的 UDP 包会被识别为 VXLAN，启用：
- 内外层 Checksum 验证
- 内层 RSS（基于内层 5 元组的网卡收包队列分配）
- 硬件 GRO 合并（部分高端网卡支持）

---

## 16. 隧道协议横向对比

### 16.1 五种主要隧道技术对比

| 特性                  | VXLAN          | Geneve         | GRE            | WireGuard      | IPsec (xfrm)   |
|-----------------------|----------------|----------------|----------------|----------------|----------------|
| 内核位置              | drivers/net    | drivers/net    | net/ipv4       | drivers/net    | net/xfrm       |
| 传输协议              | UDP            | UDP            | IP/47          | UDP            | IP/50,51       |
| 加密                  | 无             | 无             | 无（NVGRE有）  | ChaCha20Poly   | AES-GCM等      |
| 标准                  | RFC 7348       | RFC 8926       | RFC 2784       | IETF草案       | RFC 4301/4303  |
| FDB/路由              | 内核 FDB       | 无内置         | 无内置         | AllowedIPs trie| xfrm SPD/SAD   |
| 控制平面              | 自治/EVPN/BGP  | OVS/TC/BPF     | 静态/GRE封装   | 内置 Noise     | IKEv2          |
| VNI/Key 位宽          | 24 bit         | 24 bit         | 32 bit         | N/A            | 32 bit SPI     |
| 可变选项              | 受限(GBP/GPE)  | 最高252字节    | 无             | 无             | 无             |
| 硬件卸载              | 广泛支持       | 部分           | 广泛           | 极少           | 部分(newer NIC)|
| 多播 BUM              | 支持           | 不支持         | 不支持         | N/A            | N/A            |
| 内层协议              | L2(ETH)        | L2/L3          | 任意           | L3 only        | 传输/隧道模式  |
| ARP 代理              | 内核内置       | 无             | 无             | N/A            | N/A            |
| 密钥管理              | 无             | 无             | 无             | 内置自动轮换   | IKEv2 协商     |
| per-flow 并发         | 多工作队列     | 多工作队列     | per-CPU        | per-CPU加密    | per-CPU        |

### 16.2 选型建议

**数据中心 Overlay（容器/VM）：**
- 首选 **VXLAN**（普遍支持、生态完整、硬件卸载广泛）
- 若需要可编程元数据，选 **Geneve**（与 OVS/Cilium 配合）

**安全 VPN（站点互联）：**
- 首选 **WireGuard**（配置简单、性能高、现代密码学）
- 合规要求（FIPS/CC）：必须选 **IPsec（xfrm）**

**传统三层隧道（无安全需求）：**
- 简单点对点：**IP-in-IP (ipip)**
- 需要封装任意协议：**GRE**

**Kubernetes CNI：**
- Flannel 默认：**VXLAN**
- Cilium：**Geneve COLLECT_METADATA**（BPF 控制）
- Calico：**IP-in-IP 或 VXLAN**

### 16.3 报文开销对比

```
协议       外层头总开销（IPv4 下层）          MTU 损失（基于 1500 bytes 物理 MTU）
----------------------------------------------------------------------
VXLAN      Eth(14) + IP(20) + UDP(8) + VXLAN(8) = 50 bytes    50 bytes
Geneve     Eth(14) + IP(20) + UDP(8) + Geneve(8+opt) = 50+    50+ bytes
GRE        IP(20) + GRE(4-16) = 24-36 bytes                   24-36 bytes
IPIP       IP(20) = 20 bytes                                   20 bytes
WireGuard  IP(20) + UDP(8) + WG_hdr(32) + AEAD_tag(16) = 76   76 bytes
IPsec ESP  IP(20) + ESP(8) + IV(8-16) + AEAD_tag(16) = 52-60  52-60 bytes
```

---

## 参考源码位置速查

| 功能                        | 文件路径                                          | 关键行号        |
|-----------------------------|---------------------------------------------------|-----------------|
| vxlanhdr 结构               | `include/net/vxlan.h`                             | L25-28          |
| VXLAN-GPE 头部              | `include/net/vxlan.h`                             | L151-171        |
| VXLAN-GBP 头部              | `include/net/vxlan.h`                             | L90-109         |
| VXLAN 功能标志              | `include/net/vxlan.h`                             | L315-335        |
| vxlan_dev 结构              | `include/net/vxlan.h`                             | L284-313        |
| vxlan_sock 结构             | `include/net/vxlan.h`                             | L186-192        |
| vxlan_rdst 结构             | `include/net/vxlan.h`                             | L200-210        |
| vxlan_fdb 结构              | `drivers/net/vxlan/vxlan_private.h`               | L33-46          |
| vxlan_fdb_key 结构          | `drivers/net/vxlan/vxlan_private.h`               | L27-30          |
| vxlan_net 结构              | `drivers/net/vxlan/vxlan_private.h`               | L20-25          |
| vxlan_fdb rhashtable 参数   | `drivers/net/vxlan/vxlan_core.c`                  | L67-72          |
| vxlan_rcv 函数              | `drivers/net/vxlan/vxlan_core.c`                  | L1644           |
| vxlan_set_mac / snoop       | `drivers/net/vxlan/vxlan_core.c`                  | L1587 / L1441   |
| vxlan 动态学习完整逻辑      | `drivers/net/vxlan/vxlan_core.c`                  | L1441-1484      |
| vxlan_remcsum 函数          | `drivers/net/vxlan/vxlan_core.c`                  | L1535           |
| vxlan_xmit 函数             | `drivers/net/vxlan/vxlan_core.c`                  | L2723           |
| vxlan_xmit COLLECT_METADATA | `drivers/net/vxlan/vxlan_core.c`                  | L2738-2750      |
| vxlan ARP proxy 处理        | `drivers/net/vxlan/vxlan_core.c`                  | L2752-2768      |
| vxlan MDB 处理              | `drivers/net/vxlan/vxlan_core.c`                  | L2773-2786      |
| vxlan L2MISS 通知           | `drivers/net/vxlan/vxlan_core.c`                  | L2804-2806      |
| vxlan_xmit_one 函数         | `drivers/net/vxlan/vxlan_core.c`                  | L2342           |
| vxlan_build_skb 函数        | `drivers/net/vxlan/vxlan_core.c`                  | L2186           |
| vxlan_build_skb GSO 类型    | `drivers/net/vxlan/vxlan_core.c`                  | L2191           |
| vxlan_find_mac_rcu          | `drivers/net/vxlan/vxlan_core.c`                  | L380            |
| vxlan_fdb_update            | `drivers/net/vxlan/vxlan_core.c`                  | L1103           |
| FDB 老化 vxlan_cleanup      | `drivers/net/vxlan/vxlan_core.c`                  | L2843           |
| FDB 老化常量                | `drivers/net/vxlan/vxlan_core.c`                  | L43-44          |
| vxlan_sock_release          | `drivers/net/vxlan/vxlan_core.c`                  | L1505           |
| VXLAN 多播 igmp_join        | `drivers/net/vxlan/vxlan_multicast.c`             | L17             |
| VXLAN 多播 igmp_leave       | `drivers/net/vxlan/vxlan_multicast.c`             | L51             |
| VXLAN vnifilter rht 参数    | `drivers/net/vxlan/vxlan_vnifilter.c`             | L29-37          |
| genevehdr 结构              | `include/net/geneve.h`                            | L45-63          |
| geneve_opt 结构             | `include/net/geneve.h`                            | L26-41          |
| geneve_dev 结构             | `drivers/net/geneve.c`                            | L90-104         |
| geneve_rx 函数              | `drivers/net/geneve.c`                            | L261            |
| geneve_lookup 函数          | `drivers/net/geneve.c`                            | L174            |
| gre_base_hdr 结构           | `include/net/gre.h`                               | L8-11           |
| gre_full_hdr 结构           | `include/net/gre.h`                               | L13-19          |
| gre_parse_header 函数       | `net/ipv4/gre_demux.c`                            | L62             |
| gre_rcv 函数                | `net/ipv4/gre_demux.c`                            | L146            |
| gre_build_header 函数       | `include/net/gre.h`                               | L102            |
| ip_tunnel 结构              | `include/net/ip_tunnels.h`                        | L153-197        |
| ip_tunnel_key 结构          | `include/net/ip_tunnels.h`                        | L67-87          |
| ip_tunnel_info 结构         | `include/net/ip_tunnels.h`                        | L112-121        |
| ip_tunnel_net 结构          | `include/net/ip_tunnels.h`                        | L214-220        |
| ip_tunnel_lookup 函数       | `net/ipv4/ip_tunnel.c`                            | L81             |
| ip_tunnel_rcv 函数          | `net/ipv4/ip_tunnel.c`                            | L377            |
| lwtunnel_state_alloc        | `net/core/lwtunnel.c`                             | L69             |
| lwtunnel_xmit 函数          | `net/core/lwtunnel.c`                             | L373            |
| lwtunnel 封装类型           | `net/core/lwtunnel.c`                             | L38-64          |
| vxlan_features_check        | `include/net/vxlan.h`                             | L364-393        |
| vxlan_headroom 计算         | `include/net/vxlan.h`                             | L395-403        |
| WireGuard noise 协议名      | `drivers/net/wireguard/noise.c`                   | L28-29          |
| wg_noise_init               | `drivers/net/wireguard/noise.c`                   | L34             |
| noise_handshake 结构        | `drivers/net/wireguard/noise.h`                   | L65-90          |
| noise_keypair 结构          | `drivers/net/wireguard/noise.h`                   | L30-41          |
| noise_keypairs 结构         | `drivers/net/wireguard/noise.h`                   | L43-48          |
| noise_replay_counter        | `drivers/net/wireguard/noise.h`                   | L18-22          |
| wg_device 结构              | `drivers/net/wireguard/device.h`                  | L40-57          |
| wg_peer 结构                | `drivers/net/wireguard/peer.h`                    | L37-67          |
| message_type 枚举           | `drivers/net/wireguard/messages.h`                | L56-62          |
| message_data 结构           | `drivers/net/wireguard/messages.h`                | L105-110        |
| message_handshake_initiation| `drivers/net/wireguard/messages.h`                | L80-87          |
| WireGuard 密钥生命周期常量  | `drivers/net/wireguard/messages.h`                | L40-54          |
| allowedips_node 结构        | `drivers/net/wireguard/allowedips.h`              | L15-27          |
| wg_packet_send_handshake    | `drivers/net/wireguard/send.c`                    | L21             |
| wg_packet_send_handshake_response | `drivers/net/wireguard/send.c`              | L85             |
| wg receive prepare_skb_header | `drivers/net/wireguard/receive.c`               | L47             |
| xfrm_state 结构             | `include/net/xfrm.h`                             | L188            |
| xfrm_policy 结构            | `include/net/xfrm.h`                             | L632            |
| xfrm_dev_offload 结构       | `include/net/xfrm.h`                             | L149-168        |
| xfrm_mode 结构              | `include/net/xfrm.h`                             | L170-174        |
| xfrm_pol_inexact_bin        | `net/xfrm/xfrm_policy.c`                         | L127-143        |
| xfrm SPD 搜索树描述         | `net/xfrm/xfrm_policy.c`                         | L79-118         |
| xfrm_state 哈希表说明       | `net/xfrm/xfrm_state.c`                          | L42-47          |
| xfrm_skb_check_space        | `net/xfrm/xfrm_output.c`                         | L31             |
| xfrm4_transport_output      | `net/xfrm/xfrm_output.c`                         | L65             |
| xfrm_device offload 类型    | `net/xfrm/xfrm_device.c`                         | L22             |
| xfrm_input afinfo 注册      | `net/xfrm/xfrm_input.c`                          | L55             |

---

*由 Claude Code 分析生成*

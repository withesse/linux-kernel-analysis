# Linux 网络栈与 Netfilter 框架深度解析

> 基于 Linux Kernel 源码深度分析（含当前工作区修改文件的精确解析）
>
> 主要路径：`net/` | `net/netfilter/` | `include/linux/` | `include/uapi/linux/netfilter/`
>
> 内核版本参考：Linux 6.x mainline（当前分支 master，最近合并 nfsd-7.0-2）

---

## 目录

1. [Linux 网络栈整体架构](#1-linux-网络栈整体架构)
2. [sk_buff：网络数据包核心数据结构](#2-sk_buff网络数据包核心数据结构)
3. [套接字层：socket / sock / inet_sock](#3-套接字层socket--sock--inet_sock)
4. [收包完整路径](#4-收包完整路径)
5. [发包完整路径](#5-发包完整路径)
6. [Netfilter 框架深度解析](#6-netfilter-框架深度解析)
7. [xtables 模块：match 与 target](#7-xtables-模块match-与-target)
8. [当前工作区修改的四个 xtables 模块](#8-当前工作区修改的四个-xtables-模块)
9. [nf_conntrack 连接跟踪](#9-nf_conntrack-连接跟踪)
10. [TSO / GSO / GRO 硬件卸载](#10-tso--gso--gro-硬件卸载)
11. [性能优化与并发模型](#11-性能优化与并发模型)
12. [设计哲学与总结](#12-设计哲学与总结)

---

## 1. Linux 网络栈整体架构

### 1.1 分层模型与内核映射

Linux 网络栈是内核中最复杂、最精妙的子系统之一。它实现了完整的 TCP/IP 协议族，同时支持多协议族并存（IPv4、IPv6、ARP、NETLINK 等），通过统一的 `struct socket` 抽象向用户空间提供 POSIX socket API。

```
┌─────────────────────────────────────────────────────────────────────┐
│                        用户空间（User Space）                        │
│  应用程序：nginx / curl / sshd / iptables                           │
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │         POSIX Socket API：socket/bind/connect/send/recv         ││
│  └─────────────────────────────────────────────────────────────────┘│
└────────────────────────────────┬────────────────────────────────────┘
                                 │  系统调用边界（syscall）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┿━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                                 │
┌────────────────────────────────▼────────────────────────────────────┐
│                        内核网络子系统                                 │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  套接字层  struct socket / struct sock / struct inet_sock     │  │
│  │  include/linux/net.h : 116     include/net/sock.h : 360       │  │
│  └──────────────────────────────┬───────────────────────────────┘  │
│                                 │                                   │
│  ┌──────────────────────────────▼───────────────────────────────┐  │
│  │  传输层   TCP（net/ipv4/tcp*.c） UDP（net/ipv4/udp.c）       │  │
│  │  tcp_sendmsg → tcp_write_xmit → tcp_v4_rcv                   │  │
│  └──────────────────────────────┬───────────────────────────────┘  │
│                                 │                                   │
│  ┌──────────────────────────────▼───────────────────────────────┐  │
│  │  网络层   IPv4（net/ipv4/ip_input.c / ip_output.c）          │  │
│  │  ip_rcv → ip_local_deliver     ip_queue_xmit → ip_output     │  │
│  └──────────────────────────────┬───────────────────────────────┘  │
│                                 │                                   │
│  ┌──────────────────────────────▼───────────────────────────────┐  │
│  │  Netfilter 框架  5 个 hook 点（PREROUTING/INPUT/FORWARD/      │  │
│  │                 OUTPUT/POSTROUTING）                          │  │
│  │  include/linux/netfilter.h : 88   NF_HOOK / nf_hook_slow     │  │
│  └──────────────────────────────┬───────────────────────────────┘  │
│                                 │                                   │
│  ┌──────────────────────────────▼───────────────────────────────┐  │
│  │  数据链路层   dev_queue_xmit → ndo_start_xmit                │  │
│  │              netif_receive_skb → __netif_receive_skb_core    │  │
│  └──────────────────────────────┬───────────────────────────────┘  │
│                                 │                                   │
│  ┌──────────────────────────────▼───────────────────────────────┐  │
│  │  网卡驱动层   NAPI / DMA / 硬件中断                           │  │
│  │  napi_schedule → napi_poll → netif_rx                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.2 为什么这样分层设计

**问题**：为何网络栈要设计成如此严格的分层结构？

**回答**：这是经典的"关注点分离"原则在操作系统中的体现：

1. **可替换性**：上层协议不依赖具体驱动，下层驱动不知道上层业务。TCP 可以跑在以太网、Wi-Fi、虚拟设备之上。
2. **安全边界**：Netfilter 钩子被插入在层边界，确保每一个离开/进入本机的包都经过策略检查。
3. **性能优化空间**：每一层都有独立的优化机会——NAPI 批量收包在驱动层，GSO/TSO 在传输层，conntrack 在网络层。
4. **零拷贝理念**：`sk_buff` 贯穿所有层，通过移动指针而非复制数据，实现高性能处理。

---

## 2. sk_buff：网络数据包核心数据结构

`sk_buff`（Socket Buffer）是 Linux 网络栈的灵魂。所有协议层共享同一个 skb 对象，通过移动 `data`/`tail` 指针来添加或剥离协议头，不做数据复制。

### 2.1 完整内存布局

源文件：`include/linux/skbuff.h`

内核在 `skbuff.h:735` 处有一段精彩的文字描述了 sk_buff 的几何结构：

```
                                ┌───────────────────┐
                                │    struct sk_buff  │  ← 元数据区（控制块）
                                │    ~200+ 字节      │
                                └─────────┬─────────┘
                        ,─────────────────  head
                       /        ,─────────  data
                      /        /     ,─────  tail
                     /        /     /       ,─ end
                    ▼        ▼     ▼        ▼
┌─────────────────────────────────────────────────────────────────────┐
│         连续内存缓冲区（skb linear buffer）                          │
│                                                                     │
│  ┌──────────┬──────────────────────────────────┬──────────────────┐ │
│  │ headroom │   有效数据区（各层协议头 + 数据） │    tailroom      │ │
│  │（预留区） │                                  │   （预留区）     │ │
│  └──────────┴──────────────────────────────────┴──────────────────┘ │
│                                                                     │
│                         ┌─── skb_shared_info ────────────────────┐  │
│                         │  nr_frags: 5               (最多17片)  │  │
│                         │  frags[]:  [ page1 | page2 | ... ]    │  │
│                         │  frag_list: → sk_buff → sk_buff → ...  │  │
│                         │  gso_size:  1460  (TSO 分段大小)       │  │
│                         │  gso_segs:  45   (分段数量)            │  │
│                         └────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

**关键设计**：`skb_shared_info` 结构体紧随在线性缓冲区尾部（`end` 指针所指处），而非独立分配。这样访问时 CPU cache 命中率更高。

### 2.2 struct sk_buff 关键字段详解

```c
// include/linux/skbuff.h:885
struct sk_buff {
    /* --- 链表与队列管理 --- */
    struct sk_buff  *next;      // 下一个 skb（链表）
    struct sk_buff  *prev;      // 上一个 skb
    struct net_device *dev;     // 关联的网络设备（line 893）

    /* --- 所属 socket --- */
    struct sock     *sk;        // 拥有此 skb 的套接字（line 906）

    /* --- 时间戳 --- */
    ktime_t         tstamp;     // 收/发时间戳（line 909）

    /* --- 控制缓冲区（协议私有数据）--- */
    char            cb[48];     // 48字节私有区，每层自定义（line 918）
                                // TCP 用它存 tcp_skb_cb
                                // IP 用它存 inet_skb_parm

    /* --- 路由目标 --- */
    unsigned long   _skb_refdst; // 目的路由缓存（line 922）

    /* --- 连接跟踪 --- */
    unsigned long   _nfct;      // 关联的 nf_conn（line 932）

    /* --- 长度信息 --- */
    unsigned int    len;        // 数据总长度 = 线性区 + 分片（line 934）
    unsigned int    data_len;   // 仅分片区长度（page frags）
    __u16           mac_len;    // MAC 头长度（line 936）
    __u16           hdr_len;    // 克隆 skb 的可写头长度

    /* --- 校验和 --- */
    __wsum          csum;       // 校验和（line 1040）
    __u16           csum_start; // 校验开始偏移
    __u16           csum_offset;// 校验写入偏移

    /* --- 分类标记 --- */
    __u32           priority;   // QoS 优先级（line 1046）
    __u32           hash;       // 包哈希值（line 1048）
    __u32           mark;       // 通用 mark（用于策略路由/iptables）(line 1067)

    /* --- VLAN 信息 --- */
    __be16          vlan_proto; // VLAN 协议（line 1052）
    __u16           vlan_tci;   // VLAN 标签

    /* --- 各层头部偏移（相对于 head 的偏移量）--- */
    __u16           transport_header; // L4 头偏移（line 1081）
    __u16           network_header;   // L3 头偏移（line 1082）
    __u16           mac_header;       // L2 头偏移（line 1083）

    /* --- 内部封装头部（隧道）--- */
    __u16           inner_transport_header; // 内层 L4（line 1076）
    __u16           inner_network_header;   // 内层 L3（line 1077）
    __u16           inner_mac_header;       // 内层 L2（line 1078）

    /* --- 数据指针（必须在结构体末尾）--- */
    sk_buff_data_t  tail;           // 数据尾（line 1092）
    sk_buff_data_t  end;            // 缓冲区尾（skb_shared_info 起始）
    unsigned char   *head;          // 缓冲区头
    unsigned char   *data;          // 有效数据头
    unsigned int    truesize;       // 实际占用内存（含 struct sk_buff 自身）
    refcount_t      users;          // 引用计数
};
```

**64 位架构上的特殊处理**：`include/linux/skbuff.h:718` 处有条件编译：

```c
// include/linux/skbuff.h:718
#if BITS_PER_LONG > 32
#define NET_SKBUFF_DATA_USES_OFFSET 1
#endif
```

在 64 位系统上，`tail` 和 `end` 是相对于 `head` 的整数偏移量（`unsigned int`），而非裸指针。这减少了内存占用并避免了指针更新时的竞态问题。

### 2.3 headroom 与 tailroom 预留机制

```
发送路径的指针移动演示（以 TCP over IPv4 over Ethernet 为例）：

alloc_skb 时：
  head ────────────────────────────────────────────────── end
  data ↑ (= head + NET_SKB_PAD + headroom_reserved)
  tail ↑

以太网帧头（14B）：
  skb_push(skb, ETH_HLEN);  → data 向左移动 14 字节

  head  [ETH(14)]────────────────────────────────────── end
  data ↑

IP 头（20B）：
  skb_push(skb, sizeof(struct iphdr));  → data 再向左移动 20 字节

  head  [IP(20)][ETH(14)]─────────────────────────────── end
  data ↑

TCP 头（20~60B）：
  skb_push(skb, tcp_hdrlen);

  head  [TCP(20+opts)][IP(20)][ETH(14)]───────────────── end
  data ↑

应用数据（由 TCP 填入 tailroom）：
  skb_put(skb, data_len);   → tail 向右移动

  head  [TCP][IP][ETH][    payload    ]─────────────── end
  data ↑                               tail ↑
```

**设计原因**：事先预留 headroom，是因为在上层协议分配 skb 时，下层协议需要预先知道自己要加多少字节的头。`LL_MAX_HEADER`（链路层最大头长度）+ `MAX_HEADER`（传输层）的组合保证了一次分配就能满足所有协议层的需求。

### 2.4 skb_clone 与 skb_copy：为何有两种克隆方式

```
skb_clone：轻量级克隆
┌─────────────┐      ┌─────────────┐
│  orig skb   │      │  clone skb  │
│ (metadata)  │      │ (metadata)  │
└──────┬──────┘      └──────┬──────┘
       │                    │
       └────────────────────┘
            共享同一数据缓冲区
            dataref 计数 +1
            修改数据前需 skb_make_writable()

skb_copy：深度复制
┌─────────────┐      ┌─────────────┐
│  orig skb   │      │  copy skb   │
│ (metadata)  │      │ (metadata)  │
└──────┬──────┘      └──────┬──────┘
       │                    │
  [原缓冲区]           [新缓冲区]
                      （完全独立）
```

**使用场景**：
- `skb_clone`：TCP 重传队列保留原始数据，向下发送时 clone 一份，clone 失败才需要直接用原始 skb。开销极小（仅复制元数据结构）。
- `skb_copy`：需要修改数据内容时使用，如 NAT 修改 IP 地址和端口时调用 `skb_make_writable()`，若 skb 被共享则触发 copy-on-write 通过 `pskb_expand_head()` 或 `skb_copy()` 实现。

### 2.5 分片机制：skb_shinfo 与 frag_list

`struct skb_shared_info` 位于线性缓冲区末尾（`skb->end` 处），定义见 `include/linux/skbuff.h:593`：

```c
// include/linux/skbuff.h:593
struct skb_shared_info {
    __u8        flags;          // SKBFL_* 标志
    __u8        meta_len;
    __u8        nr_frags;       // 非线性分片数量（page frags）
    __u8        tx_flags;       // 发送时间戳标志
    unsigned short gso_size;    // GSO 段大小（line 598）
    unsigned short gso_segs;    // GSO 段数量（line 600）
    struct sk_buff *frag_list;  // 分片链表头（line 601）
    ...
    unsigned int   gso_type;    // SKB_GSO_TCPV4 等（line 606）
    atomic_t       dataref;     // 数据区引用计数（line 612）
    skb_frag_t     frags[MAX_SKB_FRAGS]; // 最多 17 个 page 分片（line 628）
};
```

两种分片形式：

```
方式一：page fragments（用于 scatter-gather DMA）
skb->data_len > 0 时，数据分布在 skb_shinfo->frags[] 中：

┌─────────────────────────────────┐
│   线性区（headers）              │   ← skb->data 到 skb->tail
└─────────────────────────────────┘
         +
┌──────────┐  ┌──────────┐  ┌──────────┐
│ page[0]  │  │ page[1]  │  │ page[2]  │   ← frags[0..n]
│ (4KB)    │  │ (4KB)    │  │ (4KB)    │   page pool 管理
└──────────┘  └──────────┘  └──────────┘

方式二：frag_list（用于 IP 分片重组）
skb_shinfo(skb)->frag_list 指向子 skb 链：

┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  parent skb   │───▶│  frag skb #1  │───▶│  frag skb #2  │
│（完整头部）    │    │（偏移量 1480）│    │（偏移量 2960）│
└───────────────┘    └───────────────┘    └───────────────┘
```

`frag_list` 主要用于 IP 分片重组（`ip_defrag`）后的 skb 链，以及 TCP 粘包场景。当 TCP 接收方收到多个有序分段时，可以将它们串成 frag_list 避免多次 memcpy，直到 `__pskb_pull_tail()` 被调用才真正线性化。

---

## 3. 套接字层：socket / sock / inet_sock

### 3.1 三层抽象的设计哲学

Linux socket 子系统用三个层次的结构体来分离不同的关注点：

```
┌─────────────────────────────────────────────────────────────┐
│                struct socket（VFS 接口层）                    │
│  include/linux/net.h:116                                    │
│  ┌──────────┬────────┬──────────┬─────────────┐            │
│  │ state    │ type   │ flags    │  ops (vtbl)  │            │
│  │ SS_FREE  │STREAM  │NOSPACE   │ proto_ops    │            │
│  │ SS_CONN  │DGRAM   │          │ sendmsg      │            │
│  │ ...      │RAW     │          │ recvmsg      │            │
│  └──────────┴────────┴──────────┘ bind/connect │            │
│                                  └─────────────┘            │
│              ↓ sk 指针（跨越协议族边界）                      │
├─────────────────────────────────────────────────────────────┤
│                struct sock（传输层通用抽象）                   │
│  include/net/sock.h:360                                     │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ __sk_common（sock_common 共享部分）                   │  │
│  │  skc_daddr / skc_rcv_saddr  目的/源 IP               │  │
│  │  skc_dport / skc_num        目的/源 端口              │  │
│  │  skc_family                 协议族 AF_INET 等         │  │
│  │  skc_state                  连接状态                  │  │
│  │  skc_refcnt                 引用计数                  │  │
│  ├──────────────────────────────────────────────────────┤  │
│  │ sk_receive_queue            接收队列（skb 链表）      │  │
│  │ sk_write_queue              发送队列                  │  │
│  │ sk_rcvbuf                   接收缓冲区大小（字节）    │  │
│  │ sk_sndbuf                   发送缓冲区大小（字节）    │  │
│  │ sk_lock                     套接字自旋锁              │  │
│  │ sk_prot                     协议处理函数表            │  │
│  │ sk_data_ready               数据就绪回调              │  │
│  └──────────────────────────────────────────────────────┘  │
│              ↓ inet_sk(sk) 转换                              │
├─────────────────────────────────────────────────────────────┤
│                struct inet_sock（IPv4 专属扩展）               │
│  include/net/inet_sock.h:218                                │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ sk（struct sock 内嵌，必须是第一个字段）              │  │
│  │ inet_saddr       发送源 IP                           │  │
│  │ inet_sport       源端口                               │  │
│  │ uc_ttl           单播 TTL（-1 表示使用系统默认）      │  │
│  │ tos              IP TOS 字段                         │  │
│  │ mc_ttl           组播 TTL                            │  │
│  │ inet_opt         IP 选项（时间戳/路由等）             │  │
│  │ inet_id          IP ID 计数器（分片用）               │  │
│  │ cork             发送聚合（corking）状态              │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

**为什么要这样设计**：

- `struct socket` 是 VFS 可见的抽象，通过 `struct file` 暴露给用户空间，负责处理 O_NONBLOCK 等文件标志，与进程的 wait queue 交互。
- `struct sock` 是协议无关的传输层抽象，保存缓冲区、锁、回调函数等所有协议共享的状态。
- `struct inet_sock` 是 IPv4/IPv6 专属扩展，用 C 语言实现了"继承"（第一字段内嵌父结构）。

`container_of` 宏和 `inet_sk(sk)` 这样的转换宏允许安全地在这三层之间转换指针，无需运行时类型信息（RTTI）。

### 3.2 协议族注册机制

`struct net_proto_family` 定义在 `include/linux/net.h:231`：

```c
// include/linux/net.h:231
struct net_proto_family {
    int     family;              // AF_INET = 2
    int     (*create)(struct net *net, struct socket *sock,
                      int protocol, int kern);
    struct module *owner;
};
```

当用户调用 `socket(AF_INET, SOCK_STREAM, 0)` 时：

```
socket()  →  __sys_socket()  →  sock_create()
    →  __sock_create()
        1. 从 net_families[] 数组查找 AF_INET 的 net_proto_family
        2. 调用 inet_create()（注册在 net/ipv4/af_inet.c）
        3. inet_create 根据 type/protocol 查找 struct inet_protosw
           找到 tcp_prot，分配 struct tcp_sock（包含 inet_sock 包含 sock）
        4. 初始化 sock->sk_prot = &tcp_prot
        5. 返回绑定了 struct sock 的 struct socket
```

### 3.3 发送/接收缓冲区管理

```
struct sock 中的缓冲区机制（include/net/sock.h:437~521）：

发送方向：
  sk_sndbuf         = 最大发送缓冲区字节数（默认 87380B，可 setsockopt 调整）
  sk_wmem_queued    = 当前排队等待发送的字节数
  sk_wmem_alloc     = 已分配的发送 skb 总字节数（refcount_t）
  sk_write_queue    = 待发送 skb 队列（sk_buff_head）

  发送时检查：
    if (sk_stream_wspace(sk) <= 0) {
        // 缓冲区满，阻塞（SOCK_STREAM）或返回 EAGAIN（O_NONBLOCK）
        sk_stream_wait_memory(sk, &timeo);
    }

接收方向：
  sk_rcvbuf         = 最大接收缓冲区字节数（默认 87380B）
  sk_rmem_alloc     = 当前接收缓冲区中的字节数（sk_backlog.rmem_alloc）
  sk_receive_queue  = 已接收完整 skb 队列（供 recv 系统调用读取）
  sk_backlog        = 软中断路径上的 skb 暂存区（避免持 sk_lock 时直接入队）

  接收时检查：
    sk_acceptq_is_full()  判断接收队列是否满
    sk_rmem_alloc_get()   获取当前接收内存占用
```

**backlog 队列的意义**：当 BH（软中断）处理网络包时，如果 socket 正被用户进程持锁（`sk->sk_lock.owned`），内核不能直接插入 `sk_receive_queue`，而是先放入 `sk_backlog`。当锁释放时，`release_sock()` 会调用 `sk_backlog_rcv()` 将 backlog 中的包转移到 `receive_queue`。这是无锁收包路径的关键设计。

### 3.4 socket 状态机（以 TCP 为例）

```
TCP socket 状态转换（struct sock 中 skc_state 字段）：

服务端：
  CLOSE ──listen()──▶ LISTEN ──SYN──▶ SYN_RECV ──ACK──▶ ESTABLISHED
                                                              │
                                                    close()  │
                                                             ▼
                                                         FIN_WAIT1
                                                              │
                                                    对端 ACK  │
                                                             ▼
                                                         FIN_WAIT2
                                                              │
                                                    对端 FIN  │
                                                             ▼
                                                          TIME_WAIT ──(2MSL)──▶ CLOSE

客户端：
  CLOSE ──connect()──▶ SYN_SENT ──SYN+ACK──▶ ESTABLISHED
                                                    │
                                          close()  │
                                                   ▼
                                               FIN_WAIT1 → ... → TIME_WAIT → CLOSE
```

状态定义在 `include/net/tcp_states.h`，`sk->sk_state` 是 `volatile unsigned char`（`include/net/sock.h:173` 处的 `skc_state` 字段），由于多个 CPU 可能并发读取（如 netfilter 中连接跟踪），volatile 修饰是必要的。

---

## 4. 收包完整路径

### 4.1 总体流程图

```
NIC 硬件接收数据帧
         │
         │  DMA 写入 ring buffer
         ▼
┌─────────────────────┐
│  硬中断（HW IRQ）    │  驱动注册的 irq handler
│  e.g. igb_intr()    │
└────────┬────────────┘
         │  禁用 NIC 中断，调度 NAPI softirq
         │  napi_schedule(&adapter->napi)
         ▼
┌─────────────────────────────────────────────────────────┐
│  软中断（NET_RX_SOFTIRQ）                                │
│  net_rx_action()  ← 在 ksoftirqd 或 do_softirq() 中运行 │
│                                                         │
│  遍历 poll_list 中的 napi_struct：                       │
│    napi_poll(n, weight)                                 │
│      → driver->poll()  e.g. igb_poll()                  │
│          → igb_clean_rx_irq()                            │
│              → 从 DMA ring 取出 skb                      │
│              → 设置 skb->protocol（ETH_P_IP 等）         │
│              → napi_gro_receive(napi, skb)              │
│                  → dev_gro_receive()  [GRO 合并]         │
│                  → napi_skb_finish()                    │
│                      → netif_receive_skb(skb)           │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  netif_receive_skb()  →  __netif_receive_skb()          │
│  →  __netif_receive_skb_core()                          │
│                                                         │
│  1. 处理 ptype_all 注册的抓包器（tcpdump/AF_PACKET）     │
│  2. RCU 查找 ptype_base[ETH_P_IP]（协议处理表）          │
│  3. deliver_skb(skb, pt, orig_dev)                      │
│       → pt->func(skb, dev, pt, orig_dev)               │
│       即 ip_rcv(skb, dev, pt, orig_dev)                 │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  IP 层接收：ip_rcv()  →  ip_rcv_finish()                │
│                                                         │
│  1. 基本校验（版本/长度/校验和）                          │
│  2. NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING, ...)     │  ← PREROUTING hook
│       如果 hook 允许：                                   │
│  3. ip_rcv_finish_core()                                │
│       → ip_route_input_noref()  路由查找                 │
│       → skb->dst = &rt->dst    设置路由目标              │
│  4. 根据路由目标分发：                                   │
│     ├─ dst->input = ip_local_deliver（本地）             │
│     └─ dst->input = ip_forward（转发）                   │
└─────────────────────────────────────────────────────────┘
         │（本地交付路径）
         ▼
┌─────────────────────────────────────────────────────────┐
│  ip_local_deliver()                                     │
│  1. IP 分片重组（ip_defrag）                             │
│  2. NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_IN, ...)        │  ← INPUT hook
│       如果允许：                                        │
│  3. ip_local_deliver_finish()                           │
│       → 查找上层协议处理器（net_protocol）               │
│       → tcp_v4_rcv() 或 udp_rcv()                       │
└─────────────────────────────────────────────────────────┘
         │（TCP 路径）
         ▼
┌─────────────────────────────────────────────────────────┐
│  tcp_v4_rcv()                                           │
│  1. 校验 TCP 头部                                       │
│  2. 查找 socket（__inet_lookup_skb）                    │
│  3. 根据 socket 状态分发：                              │
│     ├─ ESTABLISHED: tcp_rcv_established()               │
│     ├─ LISTEN:      tcp_v4_do_rcv()                    │
│     └─ 其他:        tcp_v4_do_rcv()                    │
│                                                         │
│  tcp_rcv_established()                                  │
│  1. 快速路径（Fast Path）：头部预测                      │
│     if (TCP_SKB_CB(skb)->seq == tp->rcv_nxt &&          │
│         skb->len == tcp_header_len) → 快速入队          │
│  2. 慢速路径（Slow Path）：out-of-order, SACK 等        │
│  3. 将数据放入 sk_receive_queue                         │
│  4. sk->sk_data_ready(sk)  唤醒等待数据的进程           │
└─────────────────────────────────────────────────────────┘
```

### 4.2 NAPI 的设计原理

```
传统中断方式（高负载时的问题）：

  包1 → 硬中断 → 处理 → 包2 → 硬中断 → 处理 → ...

  10Gbps 网卡可产生 14.88 Mpps（百万包/秒）
  每包一次中断 = CPU 被中断淹没，上下文切换开销极大

NAPI（New API）轮询+中断混合方式：

  包1 → 硬中断 → 禁用中断 → 加入 poll_list
                              │
                              ▼
             软中断 net_rx_action() 批量轮询：
             ┌─────────────────────────────┐
             │  while (quota > 0):         │
             │    skb = get_from_ring()    │
             │    process(skb)             │
             │    quota--                  │
             │  if (ring_empty):           │
             │    重新开启中断             │
             │  else:                      │
             │    放弃时间片，下次继续     │
             └─────────────────────────────┘

优点：
  1. 高负载时转为纯轮询，消除中断开销
  2. 批量处理提高 cache 命中率
  3. 中断恢复时机可控（`netif_rx_complete`）
  4. 每个 napi_struct 有 weight 限制，防止单设备饥饿其他设备
```

### 4.3 `__netif_receive_skb_core` 的分发机制

该函数是 L2 向 L3 分发的枢纽：

```
__netif_receive_skb_core() 处理步骤：

1. 更新 skb->dev 和时间戳

2. 遍历 ptype_all 链表（抓包器）：
   → tcpdump 通过 packet_rcv() 拿到所有包的副本

3. VLAN 处理：
   → 剥离 VLAN tag，更新 skb->vlan_tci

4. TC ingress（流量控制入口）：
   → 执行 ingress qdisc 规则

5. 查找上层协议处理器：
   → 根据 skb->protocol（如 ETH_P_IP = 0x0800）
   → 从 ptype_base 哈希表查找 packet_type
   → ip_rcv 就是这样注册的

6. deliver_skb()：
   → 调用 pt_prev->func(skb, skb->dev, pt_prev, orig_dev)
   → 即调用 ip_rcv()
```

---

## 5. 发包完整路径

### 5.1 总体流程图

```
用户空间调用 send(fd, buf, len, 0)
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  syscall: sys_sendto → sock_sendmsg → inet_sendmsg       │
│  → tcp_sendmsg()                                        │
│                                                         │
│  1. 检查 sk_sndbuf 是否有空间                            │
│  2. 将用户数据复制到 skb（sk_stream_alloc_skb）          │
│  3. 附加到 sk_write_queue                               │
│  4. tcp_push() → __tcp_push_pending_frames()            │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  tcp_write_xmit()                                       │
│                                                         │
│  循环发送：                                              │
│  1. tcp_send_head(sk) 获取队列头 skb                    │
│  2. 检查拥塞窗口（cwnd）和发送窗口（snd_wnd）           │
│  3. MSS 分段（tcp_fragment / tso_fragment）             │
│  4. 设置 TCP 头（序号/确认号/标志/窗口大小）             │
│  5. tcp_transmit_skb()                                  │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  tcp_transmit_skb() → ip_queue_xmit()                   │
│                                                         │
│  IP 层发送：                                            │
│  1. 查找/使用路由缓存（sk_dst_cache）                   │
│  2. 构建 IP 头（ip_build_and_send_pkt）                 │
│  3. NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_OUT, ...)       │  ← OUTPUT hook
│     如果 hook 允许：                                    │
│  4. ip_queue_xmit2() → ip_local_out() → dst_output()   │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  ip_output() → ip_finish_output()                       │
│                                                         │
│  1. NF_HOOK(NFPROTO_IPV4, NF_INET_POST_ROUTING, ...)    │  ← POSTROUTING hook
│  2. ip_finish_output2()                                 │
│     → 根据 MTU 决定是否分片（ip_fragment）               │
│     → 查找下一跳邻居（neigh_lookup）                     │
│     → 构建以太网头（neigh_output → dev_hard_header）     │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  dev_queue_xmit()                                       │
│                                                         │
│  1. 选择发送队列（netdev_pick_tx）                       │
│  2. 调用 qdisc（流量控制调度器）：                       │
│     → pfifo_fast / fq_codel / htb 等                    │
│  3. sch_direct_xmit() → dev_hard_start_xmit()          │
│     → ops->ndo_start_xmit(skb, dev)                    │
│     → 驱动函数，写入 DMA ring，触发硬件发送             │
└─────────────────────────────────────────────────────────┘
```

### 5.2 TCP 拥塞控制与发送窗口

`tcp_write_xmit` 中的关键限制：

```
可发送字节数 = min(snd_cwnd, snd_wnd) × MSS - already_in_flight

  snd_cwnd：拥塞窗口（由拥塞控制算法维护，如 cubic/bbr）
  snd_wnd： 对端接收窗口（来自对端 TCP 头的 Window 字段）
  MSS：     最大段大小（通常 1460B for ETH + IPv4）

TCP Small Queues（TSQ）机制：
  sk_tsq_flags 中的标志位控制每次最多排队多少数据到 qdisc 层
  防止单个流占满 qdisc 队列导致其他流饥饿
  相关字段 sk_sndbuf（send/net/sock.h:521）
```

---

## 6. Netfilter 框架深度解析

### 6.1 五个 hook 点的位置与作用

Netfilter 是 Linux 内核中最重要的包过滤框架，其设计允许内核模块在数据包的多个关键路径上插入处理逻辑。

```
IPv4 数据包流经 Netfilter 的完整路径：

  ┌─────────────────────────────────────────────────────────────────────┐
  │                         网络设备（NIC）                              │
  └───────────────────────────────┬─────────────────────────────────────┘
                                  │  入方向
                                  ▼
                    ╔═════════════════════╗
                    ║   NF_INET_PRE_ROUTING    ║  ← PREROUTING（iptables -t nat -A PREROUTING）
                    ╚══════════╦══════════╝    路由决策前：DNAT、重定向、连接跟踪
                               ║
                      ┌────────▼────────┐
                      │   路由判决       │
                      │  ip_route_input  │
                      └────┬────────┬───┘
                           │本地     │转发
                           ▼        ▼
          ╔══════════════╗    ╔══════════════════╗
          ║ NF_INET_LOCAL_IN ║    ║ NF_INET_FORWARD  ║
          ╚══════╦═══════╝    ╚═════════╦═════════╝
                 ║INPUT                  ║FORWARD
                 ║（本地进程接收）         ║（IP 转发/路由器模式）
                 ▼                       ▼
          ┌──────────────┐         ╔══════════════════╗
          │  本地进程     │         ║ NF_INET_POST_ROUTING ║
          │  TCP/UDP      │         ╚══════════╦═════════╝
          └──────┬───────┘                    ║POSTROUTING
                 │ 出方向（本地发出）           ║
                 ▼                            ▼
  ╔══════════════════════╗          ┌─────────────────────┐
  ║ NF_INET_LOCAL_OUT    ║          │   网络设备（NIC）    │
  ╚══════════╦═══════════╝          │      发出数据         │
             ║OUTPUT                └─────────────────────┘
             ║（本地进程发出）
             ▼
  ╔══════════════════════╗
  ║ NF_INET_POST_ROUTING ║  ← POSTROUTING（SNAT、伪装 MASQUERADE）
  ╚══════════╦═══════════╝
             ║
             ▼
     ┌───────────────────┐
     │ 网络设备（NIC）   │
     └───────────────────┘

五个 hook 点的数值定义（include/uapi/linux/netfilter.h）：
  NF_INET_PRE_ROUTING  = 0
  NF_INET_LOCAL_IN     = 1
  NF_INET_FORWARD      = 2
  NF_INET_LOCAL_OUT    = 3
  NF_INET_POST_ROUTING = 4
```

### 6.2 nf_hook_ops 注册机制

`struct nf_hook_ops` 定义在 `include/linux/netfilter.h:98`：

```c
// include/linux/netfilter.h:98
struct nf_hook_ops {
    struct list_head    list;           // 链表节点（已废弃，仅内部使用）
    struct rcu_head     rcu;            // RCU 回收

    /* 使用者填写以下字段 */
    nf_hookfn          *hook;          // 钩子处理函数（line 103）
    struct net_device  *dev;           // 绑定设备（NETDEV hook 用）
    void               *priv;          // 传递给 hook 函数的私有数据
    u8                  pf;            // 协议族（NFPROTO_IPV4 等）
    enum nf_hook_ops_type hook_ops_type:8; // 类型（NF_TABLES/BPF/...）
    unsigned int        hooknum;       // hook 点编号（0~4）
    int                 priority;      // 优先级（越小越先执行）
};
```

**hook 函数类型**（`include/linux/netfilter.h:88`）：

```c
// include/linux/netfilter.h:88
typedef unsigned int nf_hookfn(void *priv,
                               struct sk_buff *skb,
                               const struct nf_hook_state *state);
```

**返回值语义**：
- `NF_ACCEPT`（1）：接受，继续传递给下一个 hook 或协议栈
- `NF_DROP`（0）：丢弃，调用 `kfree_skb_reason()` 释放 skb
- `NF_STOLEN`（2）：hook 接管 skb，不再由内核处理
- `NF_QUEUE`（3）：将包发往用户空间队列（nfqueue）
- `NF_REPEAT`（4）：重新调用当前 hook

### 6.3 nf_hook_state：hook 调用上下文

`struct nf_hook_state` 定义在 `include/linux/netfilter.h:78`：

```c
// include/linux/netfilter.h:78
struct nf_hook_state {
    u8 hook;                    // 当前 hook 编号
    u8 pf;                      // 协议族
    struct net_device *in;      // 入接口（PREROUTING/INPUT 有效）
    struct net_device *out;     // 出接口（OUTPUT/POSTROUTING 有效）
    struct sock *sk;            // 关联套接字（可能为 NULL）
    struct net *net;            // 网络命名空间
    int (*okfn)(struct net *, struct sock *, struct sk_buff *);
                                // hook 允许后的继续处理函数
};
```

### 6.4 nf_hook 调用路径：从宏到 nf_hook_slow

`NF_HOOK` 宏定义在 `include/linux/netfilter.h:312`：

```c
// include/linux/netfilter.h:312
static inline int
NF_HOOK(uint8_t pf, unsigned int hook, struct net *net, struct sock *sk,
        struct sk_buff *skb, struct net_device *in, struct net_device *out,
        int (*okfn)(struct net *, struct sock *, struct sk_buff *))
{
    int ret = nf_hook(pf, hook, net, sk, skb, in, out, okfn);
    if (ret == 1)
        ret = okfn(net, sk, skb);  // hook 允许后立即调用继续处理函数
    return ret;
}
```

`nf_hook` 函数（`include/linux/netfilter.h:227`）：

```c
// include/linux/netfilter.h:227
static inline int nf_hook(u_int8_t pf, unsigned int hook, struct net *net,
                          struct sock *sk, struct sk_buff *skb,
                          struct net_device *indev, struct net_device *outdev,
                          int (*okfn)(...))
{
    struct nf_hook_entries *hook_head = NULL;
    int ret = 1;

    // 关键优化：CONFIG_JUMP_LABEL 使得未注册任何 hook 时，
    // 这段代码被编译为直接跳过（静态分支预测），零开销
#ifdef CONFIG_JUMP_LABEL
    if (__builtin_constant_p(pf) && __builtin_constant_p(hook) &&
        !static_key_false(&nf_hooks_needed[pf][hook]))
        return 1;   // ← 无 hook 时直接返回，不进入 RCU 临界区
#endif

    rcu_read_lock();
    switch (pf) {
    case NFPROTO_IPV4:
        hook_head = rcu_dereference(net->nf.hooks_ipv4[hook]);
        break;
    // ... 其他协议族
    }

    if (hook_head) {
        struct nf_hook_state state;
        nf_hook_state_init(&state, hook, pf, indev, outdev, sk, net, okfn);
        ret = nf_hook_slow(skb, &state, hook_head, 0);
    }
    rcu_read_unlock();
    return ret;
}
```

**核心性能优化：`static_key`（跳转标签）**

当系统没有任何 Netfilter 规则时，`nf_hooks_needed[pf][hook]` 对应的 static_key 为 false，编译器将 `if (!static_key_false(...)) return 1;` 编译为一条 NOP（无操作）指令。一旦有规则注册，`nf_register_net_hook()` 会调用 `static_key_slow_inc()` 将 NOP 替换为条件跳转，此时性能略有损失，但有规则的情况下这种损失是不可避免的。

`nf_hook_slow`（`net/netfilter/core.c`）遍历 `nf_hook_entries` 数组，对每个 `nf_hook_entry` 调用 `nf_hook_entry_hookfn()`（`include/linux/netfilter.h:154~159`）。

### 6.5 hook 的注册与存储结构

```
每个网络命名空间（struct net）中的 hook 存储：

net->nf.hooks_ipv4[NF_INET_PRE_ROUTING]
net->nf.hooks_ipv4[NF_INET_LOCAL_IN]
net->nf.hooks_ipv4[NF_INET_FORWARD]
net->nf.hooks_ipv4[NF_INET_LOCAL_OUT]
net->nf.hooks_ipv4[NF_INET_POST_ROUTING]

每个 hooks_ipv4[n] 是一个 RCU 保护的 nf_hook_entries 指针：

struct nf_hook_entries {
    u16                  num_hook_entries;  // hook 数量（line 124）
    struct nf_hook_entry hooks[];           // 紧随其后的 hook 函数数组
    // 尾部：const struct nf_hook_ops *orig_ops[]
    // 尾部：struct nf_hook_entries_rcu_head head
};

多个 hook 按 priority 排序存储：
  priority = -200  (NF_IP_PRI_CONNTRACK_DEFRAG)  ← 最先执行
  priority = -150  (NF_IP_PRI_RAW)
  priority = -100  (NF_IP_PRI_SELINUX_FIRST)
  priority =  -50  (NF_IP_PRI_CONNTRACK)          ← 连接跟踪
  priority =    0  (NF_IP_PRI_FILTER)             ← iptables filter
  priority =  100  (NF_IP_PRI_NAT_SRC/DST)        ← NAT
  priority =  150  (NF_IP_PRI_SELINUX_LAST)
  priority =  200  (NF_IP_PRI_CONNTRACK_CONFIRM)  ← 最后执行
```

### 6.6 iptables 与 nf_tables 的关系

```
用户空间工具         内核框架
─────────────────────────────────────────────
iptables-legacy ──▶  ip_tables（xt_table + xt_entry）
ip6tables       ──▶  ip6_tables
arptables       ──▶  arp_tables
nftables        ──▶  nf_tables（更现代的字节码虚拟机）

两套框架都依赖：
  - nf_hook_ops 注册 Netfilter hook
  - xtables 扩展模块（match 和 target）
  - nf_conntrack 连接跟踪
```

---

## 7. xtables 模块：match 与 target

### 7.1 xt_match 结构体详解

定义在 `include/linux/netfilter/x_tables.h:132`：

```c
// include/linux/netfilter/x_tables.h:132
struct xt_match {
    struct list_head list;          // 模块链表节点

    const char name[XT_EXTENSION_MAXNAMELEN];  // 模块名（如 "dscp"、"ttl"）
    u_int8_t revision;              // 版本号（允许同名不同版本共存）

    // 核心匹配函数：返回 true 表示匹配，hotdrop=true 则强制丢包
    bool (*match)(const struct sk_buff *skb,
                  struct xt_action_param *);

    // 插入规则时的有效性检查（可选）
    int (*checkentry)(const struct xt_mtchk_param *);

    // 删除规则时的清理函数（可选）
    void (*destroy)(const struct xt_mtdtor_param *);

    struct module *me;              // THIS_MODULE（防止模块卸载）
    const char *table;              // 限定只能在某个表（如 "mangle"）
    unsigned int matchsize;         // matchinfo 结构体大小
    unsigned int usersize;          // 用户空间可见的大小（<= matchsize）
    unsigned int hooks;             // 允许在哪些 hook 点使用（位掩码）
    unsigned short proto;           // 限定协议（0=任意，6=TCP，17=UDP）
    unsigned short family;          // 协议族（NFPROTO_IPV4/IPV6/UNSPEC）
};
```

### 7.2 xt_target 结构体详解

定义在 `include/linux/netfilter/x_tables.h:172`：

```c
// include/linux/netfilter/x_tables.h:172
struct xt_target {
    struct list_head list;

    const char name[XT_EXTENSION_MAXNAMELEN];  // 如 "DSCP"、"HL"、"RATEEST"
    u_int8_t revision;

    // 目标处理函数：返回 NF_ACCEPT/NF_DROP 等 verdict
    unsigned int (*target)(struct sk_buff *skb,
                           const struct xt_action_param *);

    // 有效性检查
    int (*checkentry)(const struct xt_tgchk_param *);
    // 清理
    void (*destroy)(const struct xt_tgdtor_param *);

    struct module *me;
    const char *table;
    unsigned int targetsize;        // targinfo 结构体大小
    unsigned int usersize;
    unsigned int hooks;             // 允许使用的 hook 点位掩码
    unsigned short proto;
    unsigned short family;
};
```

### 7.3 xt_action_param：match/target 的调用上下文

定义在 `include/linux/netfilter/x_tables.h:30`：

```c
// include/linux/netfilter/x_tables.h:30
struct xt_action_param {
    union {
        const struct xt_match  *match;   // 当前执行的 match 模块
        const struct xt_target *target;  // 或 target 模块
    };
    union {
        const void *matchinfo;  // 用户配置的 match 参数（如 xt_dscp_info）
        const void *targinfo;   // 用户配置的 target 参数
    };
    const struct nf_hook_state *state;   // hook 上下文
    unsigned int thoff;                  // 传输层头部偏移（相对于 skb->data）
    u16 fragoff;                         // IP 分片偏移
    bool hotdrop;                        // 设为 true 则强制丢包
};
```

辅助内联函数（`x_tables.h:44~67`）：
- `xt_net(par)` → `par->state->net`：当前网络命名空间
- `xt_in(par)` → `par->state->in`：入接口
- `xt_out(par)` → `par->state->out`：出接口
- `xt_hooknum(par)` → `par->state->hook`：当前 hook 编号
- `xt_family(par)` → `par->state->pf`：协议族

### 7.4 xtables 的每 CPU 计数器（xt_recseq）

`include/linux/netfilter/x_tables.h:336` 声明了 `DECLARE_PER_CPU(seqcount_t, xt_recseq)`。

包处理路径中，每个 iptables 规则都有 packet/byte 计数器。为了避免每次更新都使用锁，内核使用**每 CPU 计数器**（per-cpu counter）加上 seqcount 来实现高效无锁的读写：

```
xt_write_recseq_begin() / xt_write_recseq_end() 机制：

  写入（包处理 softirq 路径，抢占已关闭）：
    addend = (sequence + 1) & 1;  // 0 或 1
    __this_cpu_add(xt_recseq.sequence, addend);  // 奇数 = 写入进行中
    // ... 更新计数器 ...
    __this_cpu_add(xt_recseq.sequence, addend);  // 回到偶数 = 写入完成

  读取（iptables -nvL，用户空间通过 getsockopt）：
    old = read_seqcount_begin(&xt_recseq);
    // 读取所有 CPU 的计数器并求和
    if (read_seqcount_retry(&xt_recseq, old))
        goto retry;  // 读到写入进行中，重试
```

---

## 8. 当前工作区修改的四个 xtables 模块

本节分析 git status 显示的已修改文件：
- `net/netfilter/xt_DSCP.c`
- `net/netfilter/xt_HL.c`
- `net/netfilter/xt_RATEEST.c`
- `net/netfilter/xt_TCPMSS.c`

以及对应的 UAPI 头文件（已修改）：
- `include/uapi/linux/netfilter/xt_DSCP.h`
- `include/uapi/linux/netfilter/xt_RATEEST.h`
- `include/uapi/linux/netfilter/xt_TCPMSS.h`
- `include/uapi/linux/netfilter_ipv4/ipt_TTL.h`
- `include/uapi/linux/netfilter_ipv6/ip6t_HL.h`

### 8.1 xt_DSCP.c：DSCP/TOS 字段匹配模块

**功能**：匹配 IP 数据包头部中的 DSCP（Differentiated Services Code Point）或 TOS（Type of Service）字段，用于 QoS 策略。

**DSCP 字段在 IPv4 头部的位置**：

```
IPv4 头部（20 字节最小）：

 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |DSCP (6位)|ECN|         Total Length          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| ...（TTL、Protocol、Src IP、Dst IP）                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

TOS 字节（第 2 字节）：
Bit 7..2：DSCP（6位，值范围 0~63）
Bit 1..0：ECN（显式拥塞通知）

关键常量（include/uapi/linux/netfilter/xt_DSCP.h）：
  XT_DSCP_MASK  = 0xfc  = 11111100  ← 提取 TOS 字节的高 6 位
  XT_DSCP_SHIFT = 2                 ← 右移 2 位得到 DSCP 值
  XT_DSCP_MAX   = 0x3f              ← DSCP 最大值（63）
```

**用户空间配置结构体**（`include/uapi/linux/netfilter/xt_DSCP.h`）：

```c
struct xt_dscp_info {
    __u8 dscp;      // 目标 DSCP 值（0~63）
    __u8 invert;    // 是否取反匹配
};

struct xt_tos_match_info {
    __u8 tos_mask;   // 掩码
    __u8 tos_value;  // 目标值
    __u8 invert;     // 是否取反
};
```

**核心匹配逻辑**（`net/netfilter/xt_DSCP.c:24~31`）：

```c
// net/netfilter/xt_DSCP.c:24
static bool
dscp_mt(const struct sk_buff *skb, struct xt_action_param *par)
{
    const struct xt_dscp_info *info = par->matchinfo;
    u_int8_t dscp = ipv4_get_dsfield(ip_hdr(skb)) >> XT_DSCP_SHIFT;
    //              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^  读取 TOS 字节
    //                                            ^^^^^^^^^^^^^^^^^^ 右移 2 位提取 DSCP

    return (dscp == info->dscp) ^ !!info->invert;
    //     ^^^^^^^^^^^^^^^^^^^^^^^^ 精妙的 XOR 实现取反匹配
    //     当 invert=0：dscp==info->dscp 时返回 true（正向匹配）
    //     当 invert=1：dscp!=info->dscp 时返回 true（反向匹配）
}
```

**IPv6 版本**（`net/netfilter/xt_DSCP.c:33~40`）同理，使用 `ipv6_get_dsfield(ipv6_hdr(skb))` 获取 IPv6 的流量类别字段（Traffic Class）中的 DSCP 部分。

**参数校验**（`net/netfilter/xt_DSCP.c:42~50`）：
```c
static int dscp_mt_check(const struct xt_mtchk_param *par)
{
    const struct xt_dscp_info *info = par->matchinfo;
    if (info->dscp > XT_DSCP_MAX)  // 超过 0x3f (63) 则拒绝
        return -EDOM;
    return 0;
}
```

**模块注册**（`net/netfilter/xt_DSCP.c:64~111`）：

该模块注册了四个 match：
1. `"dscp"` for NFPROTO_IPV4
2. `"dscp"` for NFPROTO_IPV6
3. `"tos"` revision 1 for NFPROTO_IPV4
4. `"tos"` revision 1 for NFPROTO_IPV6

```
模块别名（MODULE_ALIAS）的意义：
  MODULE_ALIAS("ipt_dscp");   ← iptables 旧接口兼容
  MODULE_ALIAS("ip6t_dscp");  ← ip6tables 旧接口兼容
  MODULE_ALIAS("ipt_tos");
  MODULE_ALIAS("ip6t_tos");

  当用户执行 iptables -m dscp ... 时，内核自动 modprobe xt_dscp
```

**使用场景**：

```bash
# 匹配 DSCP 值为 46（EF - 加速转发）的包
iptables -A INPUT -m dscp --dscp 46 -j ACCEPT

# 反向匹配（不是 EF 的包）
iptables -A INPUT -m dscp ! --dscp 46 -j DROP

# 匹配 TOS 字段（掩码 0xff，值 0x10）
iptables -A FORWARD -m tos --tos 0x10/0xff -j MARK --set-mark 2
```

### 8.2 xt_HL.c：TTL/Hop Limit 字段匹配模块

**功能**：匹配 IPv4 的 TTL（Time To Live）字段或 IPv6 的 Hop Limit 字段。TTL 在每个路由器转发时递减，到 0 时丢包并发送 ICMP Time Exceeded。

**头文件数据结构**：

```c
// include/uapi/linux/netfilter_ipv4/ipt_TTL.h
enum {
    IPT_TTL_EQ = 0,  // 等于
    IPT_TTL_NE,      // 不等于
    IPT_TTL_LT,      // 小于
    IPT_TTL_GT,      // 大于
};

struct ipt_ttl_info {
    __u8 mode;   // 比较模式
    __u8 ttl;    // 目标 TTL 值
};

// include/uapi/linux/netfilter_ipv6/ip6t_HL.h
enum {
    IP6T_HL_EQ = 0,
    IP6T_HL_NE,
    IP6T_HL_LT,
    IP6T_HL_GT,
};

struct ip6t_hl_info {
    __u8 mode;
    __u8 hop_limit;
};
```

**IPv4 TTL 匹配逻辑**（`net/netfilter/xt_HL.c:25~42`）：

```c
// net/netfilter/xt_HL.c:25
static bool ttl_mt(const struct sk_buff *skb, struct xt_action_param *par)
{
    const struct ipt_ttl_info *info = par->matchinfo;
    const u8 ttl = ip_hdr(skb)->ttl;  // 直接读取 IP 头的 TTL 字段

    switch (info->mode) {
    case IPT_TTL_EQ: return ttl == info->ttl;
    case IPT_TTL_NE: return ttl != info->ttl;
    case IPT_TTL_LT: return ttl <  info->ttl;
    case IPT_TTL_GT: return ttl >  info->ttl;
    }
    return false;
}
```

**IPv6 Hop Limit 匹配逻辑**（`net/netfilter/xt_HL.c:44~61`）：

```c
// net/netfilter/xt_HL.c:44
static bool hl_mt6(const struct sk_buff *skb, struct xt_action_param *par)
{
    const struct ip6t_hl_info *info = par->matchinfo;
    const struct ipv6hdr *ip6h = ipv6_hdr(skb);  // 获取 IPv6 头

    switch (info->mode) {
    case IP6T_HL_EQ: return ip6h->hop_limit == info->hop_limit;
    case IP6T_HL_NE: return ip6h->hop_limit != info->hop_limit;
    case IP6T_HL_LT: return ip6h->hop_limit <  info->hop_limit;
    case IP6T_HL_GT: return ip6h->hop_limit >  info->hop_limit;
    }
    return false;
}
```

**注册的两个 match**（`net/netfilter/xt_HL.c:63~80`）：

```c
// net/netfilter/xt_HL.c:63
static struct xt_match hl_mt_reg[] __read_mostly = {
    {
        .name       = "ttl",
        .revision   = 0,
        .family     = NFPROTO_IPV4,
        .match      = ttl_mt,
        .matchsize  = sizeof(struct ipt_ttl_info),
        .me         = THIS_MODULE,
    },
    {
        .name       = "hl",
        .revision   = 0,
        .family     = NFPROTO_IPV6,
        .match      = hl_mt6,
        .matchsize  = sizeof(struct ip6t_hl_info),
        .me         = THIS_MODULE,
    },
};
```

**`__read_mostly` 的含义**：

`__read_mostly` 是 `__attribute__((__section__(".data..read_mostly")))` 的宏定义，将数据放入 `.data..read_mostly` 节。链接器将该节的数据放在同一个 cache line 中，由于模块注册后这些结构体几乎只读，可以减少 cache 行 invalidation，提升多 CPU 系统的性能。

**使用场景**：

```bash
# 匹配 TTL 值为 1 的包（通常是 traceroute 探测包）
iptables -A INPUT -m ttl --ttl-eq 1 -j LOG --log-prefix "traceroute: "

# 匹配 TTL 小于 10 的包（可能是攻击者绕过 IDS 的小 TTL 包）
iptables -A FORWARD -m ttl --ttl-lt 10 -j DROP

# IPv6 匹配 Hop Limit 等于 64
ip6tables -A INPUT -m hl --hl-eq 64 -j ACCEPT
```

### 8.3 xt_RATEEST.c：流量速率估计匹配模块

**功能**：这是一个较为复杂的模块，与 `RATEEST` target（`net/sched/act_police.c` 或 `xt_RATEEST` target）配合使用。它读取流量速率估计器（rate estimator）的当前估计值，并与阈值或另一个估计器进行比较，实现基于带宽的精确流量分类。

**内核中的速率估计器数据结构**（`include/net/netfilter/xt_rateest.h`）：

```c
// include/net/netfilter/xt_rateest.h:7
struct xt_rateest {
    // 热路径：bstats 和 lock 在同一 cache line（注释中明确说明）
    struct gnet_stats_basic_sync bstats;  // 基础统计（byte/packet）
    spinlock_t                   lock;

    // 非热路径字段
    unsigned int    refcnt;          // 引用计数
    struct hlist_node list;          // 通过名称查找的哈希链表
    char            name[IFNAMSIZ];  // 估计器名称
    struct gnet_estimator params;    // 估计参数（时间窗口等）
    struct rcu_head rcu;

    // 与 bstats 分开存放以优化 xt_rateest_mt() 的热路径
    struct net_rate_estimator __rcu *rate_est;  // 实际速率估计器
};
```

**用户空间配置结构体**（`include/uapi/linux/netfilter/xt_RATEEST.h`）：

```c
// include/uapi/linux/netfilter/xt_RATEEST.h
enum xt_rateest_match_flags {
    XT_RATEEST_MATCH_INVERT = 1<<0,  // 取反
    XT_RATEEST_MATCH_ABS    = 1<<1,  // 与绝对值比较
    XT_RATEEST_MATCH_REL    = 1<<2,  // 与另一个估计器比较（相对）
    XT_RATEEST_MATCH_DELTA  = 1<<3,  // 使用差值比较
    XT_RATEEST_MATCH_BPS    = 1<<4,  // 比较字节率（bytes per second）
    XT_RATEEST_MATCH_PPS    = 1<<5,  // 比较包率（packets per second）
};

enum xt_rateest_match_mode {
    XT_RATEEST_MATCH_NONE,
    XT_RATEEST_MATCH_EQ,   // 等于
    XT_RATEEST_MATCH_LT,   // 小于
    XT_RATEEST_MATCH_GT,   // 大于
};

struct xt_rateest_match_info {
    char     name1[IFNAMSIZ];   // 第一个估计器名称
    char     name2[IFNAMSIZ];   // 第二个估计器名称（REL 模式时使用）
    __u16    flags;             // xt_rateest_match_flags 组合
    __u16    mode;              // 比较模式
    __u32    bps1, pps1;        // 估计器1 的阈值/基准
    __u32    bps2, pps2;        // 估计器2 的阈值/基准
    // 内核私有字段（用户空间不可写）：
    struct xt_rateest *est1 __attribute__((aligned(8)));
    struct xt_rateest *est2 __attribute__((aligned(8)));
};
```

**核心匹配逻辑**（`net/netfilter/xt_RATEEST.c:14~70`）：

```c
// net/netfilter/xt_RATEEST.c:14
static bool
xt_rateest_mt(const struct sk_buff *skb, struct xt_action_param *par)
{
    const struct xt_rateest_match_info *info = par->matchinfo;
    struct gnet_stats_rate_est64 sample = {0};
    u_int32_t bps1, bps2, pps1, pps2;
    bool ret = true;

    // 读取估计器1 的当前速率快照
    gen_estimator_read(&info->est1->rate_est, &sample);

    // DELTA 模式：用配置值减去实测值（测量"偏差"）
    if (info->flags & XT_RATEEST_MATCH_DELTA) {
        bps1 = info->bps1 >= sample.bps ? info->bps1 - sample.bps : 0;
        pps1 = info->pps1 >= sample.pps ? info->pps1 - sample.pps : 0;
    } else {
        bps1 = sample.bps;  // 直接使用实测值
        pps1 = sample.pps;
    }

    // ABS 模式：与静态阈值比较
    if (info->flags & XT_RATEEST_MATCH_ABS) {
        bps2 = info->bps2;
        pps2 = info->pps2;
    } else {
        // REL 模式：读取估计器2 的速率进行相对比较
        gen_estimator_read(&info->est2->rate_est, &sample);
        // 同样支持 DELTA...
        bps2 = sample.bps;
        pps2 = sample.pps;
    }

    // 三种比较模式
    switch (info->mode) {
    case XT_RATEEST_MATCH_LT:
        if (info->flags & XT_RATEEST_MATCH_BPS) ret &= bps1 < bps2;
        if (info->flags & XT_RATEEST_MATCH_PPS) ret &= pps1 < pps2;
        break;
    case XT_RATEEST_MATCH_GT:
        if (info->flags & XT_RATEEST_MATCH_BPS) ret &= bps1 > bps2;
        if (info->flags & XT_RATEEST_MATCH_PPS) ret &= pps1 > pps2;
        break;
    case XT_RATEEST_MATCH_EQ:
        if (info->flags & XT_RATEEST_MATCH_BPS) ret &= bps1 == bps2;
        if (info->flags & XT_RATEEST_MATCH_PPS) ret &= pps1 == pps2;
        break;
    }

    ret ^= info->flags & XT_RATEEST_MATCH_INVERT ? true : false;
    return ret;
}
```

**参数校验逻辑**（`net/netfilter/xt_RATEEST.c:72~114`）是该模块的关键部分：

```c
// net/netfilter/xt_RATEEST.c:72
static int xt_rateest_mt_checkentry(const struct xt_mtchk_param *par)
{
    struct xt_rateest_match_info *info = par->matchinfo;
    struct xt_rateest *est1, *est2;

    // 检查：ABS 和 REL 必须恰好选一个（hweight32 返回置位位数）
    if (hweight32(info->flags & (XT_RATEEST_MATCH_ABS |
                                 XT_RATEEST_MATCH_REL)) != 1)
        goto err1;

    // 至少要比较 BPS 或 PPS 中的一个
    if (!(info->flags & (XT_RATEEST_MATCH_BPS | XT_RATEEST_MATCH_PPS)))
        goto err1;

    // 通过名称查找已创建的速率估计器（必须先用 RATEEST target 创建）
    est1 = xt_rateest_lookup(par->net, info->name1);
    if (!est1) goto err1;

    // REL 模式下需要第二个估计器
    est2 = NULL;
    if (info->flags & XT_RATEEST_MATCH_REL) {
        est2 = xt_rateest_lookup(par->net, info->name2);
        if (!est2) goto err2;
    }

    // 将内核指针存回 matchinfo（用户空间不可见，因为 usersize < matchsize）
    info->est1 = est1;
    info->est2 = est2;
    return 0;
    ...
}
```

**`usersize` 的安全设计**：

```c
// net/netfilter/xt_RATEEST.c:125
static struct xt_match xt_rateest_mt_reg __read_mostly = {
    ...
    .matchsize  = sizeof(struct xt_rateest_match_info),
    .usersize   = offsetof(struct xt_rateest_match_info, est1),
    //            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    // 用户空间只能看到/修改 est1 字段之前的部分
    // est1 和 est2 指针是内核私有的，防止用户伪造指针进行权限提升
    .me         = THIS_MODULE,
};
```

这是内核安全设计的典范：`usersize < matchsize` 确保了内核私有字段（这里是两个内核指针 `est1`/`est2`）不会被用户空间直接写入，防止权限提升攻击。`xt_data_to_user()` 函数仅向用户空间复制 `usersize` 字节。

**使用场景**：

```bash
# 先创建速率估计器（通过 tc 或 RATEEST target）
# 然后匹配：当 eth0_bw 的当前速率大于 100Mbps 时匹配
iptables -A FORWARD -m rateest \
    --rateest1 eth0_bw --rateest1-bps \
    --rateest-gt \
    --rateest2-bps2 12500000 \
    -j LOG --log-prefix "OVER 100Mbps: "
```

### 8.4 xt_TCPMSS.c：TCP MSS 值匹配模块

**功能**：匹配 TCP SYN 包中 MSS（Maximum Segment Size）选项的值。通常与 TCPMSS target 配合使用，实现路径 MTU 钳制（MTU clamping），解决 PPPoE/VPN 环境中的 MTU 黑洞问题。

**用户空间配置结构体**（`include/uapi/linux/netfilter/xt_TCPMSS.h`）：

```c
// include/uapi/linux/netfilter/xt_TCPMSS.h
struct xt_tcpmss_match_info {
    __u16 mss_min;  // MSS 最小值（含）
    __u16 mss_max;  // MSS 最大值（含）
    __u8  invert;   // 是否取反
};
```

**核心匹配逻辑**（`net/netfilter/xt_TCPMSS.c:24~75`）：

```c
// net/netfilter/xt_TCPMSS.c:24
static bool
tcpmss_mt(const struct sk_buff *skb, struct xt_action_param *par)
{
    const struct xt_tcpmss_match_info *info = par->matchinfo;
    const struct tcphdr *th;
    struct tcphdr _tcph;
    const u_int8_t *op;
    u8 _opt[15 * 4 - sizeof(_tcph)];  // TCP 选项最多 40 字节（doff max 15×4-20）
    unsigned int i, optlen;

    // 安全获取 TCP 头（skb_header_pointer 处理非线性 skb）
    th = skb_header_pointer(skb, par->thoff, sizeof(_tcph), &_tcph);
    if (th == NULL)
        goto dropit;  // TCP 头不完整 → hotdrop

    // 畸形包检查：doff（数据偏移）必须 >= 5（20字节）
    if (th->doff*4 < sizeof(*th))
        goto dropit;

    optlen = th->doff*4 - sizeof(*th);  // 选项区长度
    if (!optlen)
        goto out;  // 无选项，返回 invert 的值

    // 安全获取 TCP 选项区
    op = skb_header_pointer(skb, par->thoff + sizeof(*th), optlen, _opt);
    if (op == NULL)
        goto dropit;

    // 遍历 TCP 选项链
    for (i = 0; i < optlen; ) {
        if (op[i] == TCPOPT_MSS            // MSS 类型 = 2
            && (optlen - i) >= TCPOLEN_MSS  // 剩余长度够
            && op[i+1] == TCPOLEN_MSS) {   // MSS 长度字段 = 4
            u_int16_t mssval;
            mssval = (op[i+2] << 8) | op[i+3];  // 大端序读取 2 字节 MSS 值

            return (mssval >= info->mss_min &&
                    mssval <= info->mss_max) ^ info->invert;
        }
        // 处理单字节选项（NOP=1, EOL=0）和多字节选项
        if (op[i] < 2 || i == optlen - 1)
            i++;
        else
            i += op[i+1] ? : 1;  // 根据长度字段跳过
    }
out:
    return info->invert;  // 没找到 MSS 选项，返回 invert

dropit:
    par->hotdrop = true;  // ← 关键：设置 hotdrop 强制丢包
    return false;
}
```

**hotdrop 机制的意义**：

当 TCP 头部不完整或畸形时，`par->hotdrop = true` 会导致包立即被丢弃，不再继续匹配后续规则。这是防止畸形包绕过规则的安全机制。在 `ipt_do_table()` 主匹配循环中：

```c
if (par.hotdrop) {
    kfree_skb_reason(skb, SKB_DROP_REASON_NETFILTER_DROP);
    return NF_DROP;
}
```

**TCP 选项解析逻辑详解**：

```
TCP 选项格式（RFC 793）：

  单字节选项：
    00000000 (EOL) = 选项列表结束
    00000001 (NOP) = 无操作，用于对齐

  多字节选项：
    类型(1B) | 长度(1B) | 数据(length-2 B)

MSS 选项格式：
    02 04 XX XX
    │  │  └──── MSS 值（2字节，大端序）
    │  └─────── 长度 = 4
    └────────── 类型 = TCPOPT_MSS (2)

典型 TCP SYN 包的选项区：
    02 04 05 B4  ← MSS = 0x05B4 = 1460
    04 02        ← SACK_OK
    08 0A XX XX XX XX  ← Timestamp
    01           ← NOP
    03 03 07     ← Window Scale = 7
```

**注册两个协议族的 match**（`net/netfilter/xt_TCPMSS.c:77~94`）：

```c
// net/netfilter/xt_TCPMSS.c:77
static struct xt_match tcpmss_mt_reg[] __read_mostly = {
    {
        .name     = "tcpmss",
        .family   = NFPROTO_IPV4,
        .match    = tcpmss_mt,
        .matchsize = sizeof(struct xt_tcpmss_match_info),
        .proto    = IPPROTO_TCP,  // ← 只匹配 TCP 包，其他包不调用此 match
        .me       = THIS_MODULE,
    },
    {
        .name     = "tcpmss",
        .family   = NFPROTO_IPV6,
        .match    = tcpmss_mt,
        .matchsize = sizeof(struct xt_tcpmss_match_info),
        .proto    = IPPROTO_TCP,
        .me       = THIS_MODULE,
    },
};
```

**`.proto = IPPROTO_TCP` 的意义**：在 `xt_check_match()` 中，内核会验证规则只能用于 TCP 协议的流量上，非 TCP 包会直接跳过此 match 而无需进入 `tcpmss_mt()` 函数，提升了效率并增强了安全性。

**使用场景**：

```bash
# PPPoE/VPN 典型配置：将 SYN 包的 MSS 值限制为 1452（ETH 1500 - IP 20 - TCP 20 - PPPoE 8）
iptables -A FORWARD -p tcp --tcp-flags SYN,RST SYN \
    -m tcpmss --mss 1453:65535 \
    -j TCPMSS --set-mss 1452

# 匹配 MSS 值在正常范围之外的异常包（可能是 DoS 工具生成）
iptables -A INPUT -p tcp --syn \
    -m tcpmss ! --mss 536:1460 \
    -j LOG --log-prefix "ABNORMAL_MSS: "
```

---

## 9. nf_conntrack 连接跟踪

### 9.1 连接跟踪的作用

连接跟踪（Connection Tracking）是 Netfilter 框架中最重要的基础设施，它使内核能够"记住"每一条网络连接的状态，为 NAT 和有状态防火墙提供支撑。

```
连接跟踪的状态机：

  ┌─────────┐  首包（SYN）    ┌───────────┐
  │   NEW   │ ─────────────▶  │ ESTABLISHED │
  └─────────┘                 └─────────────┘
                                     │
                               FIN/RST│
                                     ▼
                              ┌──────────┐
                              │   CLOSE  │
                              └──────────┘

  RELATED：由已有连接衍生的新连接
           （如 FTP 数据连接由 FTP 控制连接衍生）
  INVALID：不属于任何已知连接的包
```

### 9.2 在 sk_buff 中的存储

```c
// include/linux/skbuff.h:931
#if defined(CONFIG_NF_CONNTRACK) || defined(CONFIG_NF_CONNTRACK_MODULE)
    unsigned long  _nfct;
#endif
```

`_nfct` 低位用于存储连接状态信息（`IP_CT_*` 枚举值），高位存储 `struct nf_conn *` 指针（由于结构体对齐，低位永远为 0，因此这个技巧是安全的）。

辅助宏：
- `nf_ct_get(skb, ctinfo)` → 获取连接和状态
- `nf_ct_set(skb, ct, ctinfo)` → 设置连接
- `nf_conntrack_put(nfct)` → 减少引用计数

### 9.3 连接跟踪的哈希表查找

```
struct nf_conn 查找路径（PREROUTING hook，priority = -50）：

nf_conntrack_in()
  → resolve_normal_ct()
      → hash_conntrack_raw()  对五元组（srcIP/dstIP/srcPort/dstPort/proto）取哈希
      → __nf_conntrack_find_get()  在哈希表中查找
          → 命中：返回现有 nf_conn，设置 skb->_nfct
          → 未命中：调用 init_conntrack() 创建新 nf_conn（状态 NEW）
  → 根据协议调用协议特定 helper（如 ftp_help 为 FTP 数据连接创建 RELATED 期望）
```

### 9.4 连接跟踪与 NAT 的协作

```
SNAT（源地址转换）的典型流程：

  客户端 192.168.1.100:12345 ──▶ 公网服务器 1.2.3.4:80

  PREROUTING（priority -50）：
    nf_conntrack_in() 创建 nf_conn，记录原始五元组

  POSTROUTING（priority 100，NAT_SRC）：
    nf_nat_packet()：
      修改 skb 中的源 IP 为公网 IP（如 203.0.113.1）
      修改 skb 中的 TCP 源端口（如 54321）
      将映射关系写入 nf_conn->tuplehash[REPLY]

  回包（1.2.3.4 → 203.0.113.1:54321）：
  PREROUTING（priority -50）：
    nf_conntrack_in()：
      在哈希表中找到对应 nf_conn（通过 REPLY 方向五元组）
      状态标记为 ESTABLISHED

  PREROUTING（priority 100，NAT_DST）：
    nf_nat_packet()：
      将目的 IP 改回 192.168.1.100，端口改回 12345
      包被正确路由回客户端
```

---

## 10. TSO / GSO / GRO 硬件卸载

### 10.1 TSO（TCP Segmentation Offload）

**问题背景**：TCP 在发送时需要将大块数据分割成 MSS 大小（通常 1460B）的段。对于 1MB 的数据传输，需要分割 ~720 次，每次都需要构建 TCP/IP 头，CPU 开销极大。

**TSO 的解决方案**：

```
TSO 机制示意图：

  不使用 TSO（软件路径）：
  ┌───────────────────────────────────────┐
  │  应用层 1MB 数据                       │
  └──────────────────┬────────────────────┘
                     │ tcp_write_xmit()
                     ▼ 分割 ~720 次
  [IP+TCP(1460)][IP+TCP(1460)][IP+TCP(1460)]...  → DMA → NIC

  使用 TSO（硬件卸载）：
  ┌───────────────────────────────────────┐
  │  应用层 1MB 数据                       │
  └──────────────────┬────────────────────┘
                     │ tcp_write_xmit()（仅分割 2~3 次 GSO 超级帧）
                     ▼
  [IP+TCP(64KB)](GSO super-segment) → DMA → NIC
                                      NIC 硬件自动分割成 1460B 的帧
                                      每帧自动计算序号和校验和
```

**在内核中的表示**（`include/linux/skbuff.h:593~628`）：

```
skb_shinfo(skb)->gso_size  = 1460  ← 目标分段大小
skb_shinfo(skb)->gso_segs  = 45    ← 预计分段数量
skb_shinfo(skb)->gso_type  = SKB_GSO_TCPV4  ← 分段类型

SKB_GSO_* 类型（include/linux/skbuff.h:669）：
  SKB_GSO_TCPV4  = 1<<0  (TCP over IPv4)
  SKB_GSO_TCPV6  = 1<<4  (TCP over IPv6)
  SKB_GSO_UDP    = 1<<16 (UDP GSO，Linux 4.18+)
  SKB_GSO_UDP_L4 = 1<<17 (UDP L4 GSO)
  SKB_GSO_GRE    = 1<<6  (GRE 封装的 GSO)
  SKB_GSO_FRAGLIST = 1<<18 (使用 frag_list 的 GSO)
```

**驱动能力检测**：

在 `dev_queue_xmit()` 路径上，`validate_xmit_skb()` 检查设备的 `features`（`netdev_features_t`）：

```c
if (skb_is_gso(skb)) {
    if (skb_gso_ok(skb, features | NETIF_F_GSO_ROBUST)) {
        // NIC 支持这种 GSO 类型，直接交给硬件
    } else {
        // 软件分段：调用 skb_gso_segment() 展开成多个 skb
        segs = skb_gso_segment(skb, features & ~NETIF_F_GSO_MASK);
    }
}
```

### 10.2 GSO（Generic Segmentation Offload）

GSO 是 TSO 的软件泛化版本，当 NIC 不支持硬件 TSO 时，内核在软件层面完成分段，但尽量推迟到最后时刻（`dev_hard_start_xmit` 之前），以减少中间层的处理开销。

```
GSO 的"延迟分段"策略：

应用层 → TCP → IP → Netfilter → qdisc
  ↑                                ↓
  │   整个路径只有一个大 skb        │
  │   Netfilter 处理大包更高效      │
  │                                ↓
  │                          dev_hard_start_xmit
  │                                ↓
  │                          skb_gso_segment()  ← 此时才真正分段
  └──────────────────── 最终多个小 skb 进入 DMA ring
```

**GSO 与 Netfilter 的交互**：

当 iptables 规则修改了 skb（如 DSCP target 修改 TOS 字段），必须确保 GSO 超级帧中所有分段都被正确处理。这通常通过 `skb_make_writable()` 确保线性化，以及在 target 函数中调用 `ip_send_check()` 重新计算校验和来实现。

### 10.3 GRO（Generic Receive Offload）

GRO 是 TSO/GSO 的接收方向对应技术，它将多个相关的小包合并成一个大包，减少上层协议栈的处理次数。

```
GRO 机制示意图：

  NIC 接收多个 TCP 段：
  [IP+TCP(1460)] [IP+TCP(1460)] [IP+TCP(1460)] ...
        ↓ napi_gro_receive()
  ┌────────────────────────────────────────┐
  │  dev_gro_receive()：                   │
  │  1. 检查 GRO 合并条件：                │
  │     - IP 头相同（src/dst/ttl）         │
  │     - TCP 头相同（src/dst port、flags）│
  │     - TCP 序号连续                     │
  │  2. 合并：将多个 skb 加入 frag_list    │
  │     或直接合并到 linear buffer         │
  │  3. 更新 TCP 头（确认号/窗口/校验和）  │
  └────────────────────────────────────────┘
        ↓ napi_skb_finish()
  [IP+TCP(4380)] ← 合并后的大包
        ↓ netif_receive_skb()
  上层协议栈只处理 1 个大包，而非 3 个小包

GRO 标志位：
  skb->slow_gro   = 需要慢速 GRO 处理（如 VLAN/encap）
  skb_shinfo(skb)->gso_size  在 GRO 合并后仍记录原始分段大小
```

**GRO 与 TCP 分组的关联**：

GRO 合并的包在进入 TCP 协议栈时，`tcp_gro_receive()` 可以进一步在传输层合并，避免重复的 TCP 状态机处理。GRO 是现代高速网络栈（10Gbps/100Gbps）实现高吞吐量的关键技术之一。

### 10.4 三种卸载技术对比

```
┌──────────┬──────────────┬────────────────┬────────────────┐
│ 技术     │ 方向         │ 位置           │ 核心作用       │
├──────────┼──────────────┼────────────────┼────────────────┤
│ TSO      │ 发送         │ NIC 硬件       │ 硬件分割大包   │
│ GSO      │ 发送         │ 内核软件       │ 软件延迟分割   │
│ GRO      │ 接收         │ 内核软件（NAPI）│ 合并小包减开销 │
│ LRO      │ 接收         │ NIC 硬件       │ 硬件合并小包   │
└──────────┴──────────────┴────────────────┴────────────────┘

LRO（Large Receive Offload）被 GRO 取代的原因：
  LRO 在硬件层合并后，修改了 skb 的内容，导致连接跟踪和 Netfilter
  无法看到原始的 TCP 序号和 ACK，与 NAT/iptables 不兼容。
  GRO 在软件层合并，且保留了原始分段信息（gso_size/gso_segs），
  与整个网络栈完全兼容。
```

---

## 11. 性能优化与并发模型

### 11.1 RCU 在网络栈中的应用

Linux 网络栈大量使用 RCU（Read-Copy-Update）来实现无锁的读取路径：

```
Netfilter hook 的 RCU 保护：

  写入（hook 注册/注销，罕见）：
    nf_register_net_hook()：
      分配新的 nf_hook_entries（含新 hook）
      rcu_assign_pointer(net->nf.hooks_ipv4[hooknum], new_entries)
      synchronize_net()  ← 等待所有 RCU 读者完成
      释放旧的 nf_hook_entries（通过 call_rcu）

  读取（每个包，极高频率）：
    rcu_read_lock()
    hook_head = rcu_dereference(net->nf.hooks_ipv4[hook])
    // ... 遍历并调用所有 hook ...
    rcu_read_unlock()
    // 无需任何锁！

优势：读取路径完全无锁，在多核系统上几乎没有性能损耗
代价：写入路径需要等待 RCU 宽限期（grace period），通常几毫秒
```

### 11.2 多队列（多 CPU）与 RSS

```
现代高速 NIC 的多队列架构：

  NIC 硬件
  ┌────────────────────────────────────────────┐
  │  RSS（Receive Side Scaling）                │
  │  对 5 元组做哈希，将不同流分配到不同队列   │
  │                                            │
  │  Queue 0 ──▶ CPU 0 中断 ──▶ napi_struct 0  │
  │  Queue 1 ──▶ CPU 1 中断 ──▶ napi_struct 1  │
  │  Queue 2 ──▶ CPU 2 中断 ──▶ napi_struct 2  │
  │  Queue 3 ──▶ CPU 3 中断 ──▶ napi_struct 3  │
  └────────────────────────────────────────────┘

每个 CPU 独立处理自己队列的包，完全无锁（同一流的包总是到同一队列）
sk_buff.napi_id 记录该包来自哪个 NAPI 实例（line 1058）
```

### 11.3 sk_buff 的缓存池

频繁分配/释放 sk_buff 会产生大量 slab 操作开销。内核使用以下机制优化：

```
1. skbuff_head_cache：struct sk_buff 本身的 slab 缓存
   kmem_cache_create("skbuff_head_cache", sizeof(struct sk_buff), ...)

2. skbuff_fclone_cache：支持快速克隆的 skb 对（通过 SKB_FCLONE_* 机制）
   两个 sk_buff 相邻分配，克隆时直接使用第二个，无需再次分配

3. page_pool：NIC 驱动使用 page_pool 管理 DMA 页面
   skb->pp_recycle = 1 时，skb 释放后页面回收到 pool 而非还给伙伴系统
   (include/linux/skbuff.h:961)
```

---

## 12. 设计哲学与总结

### 12.1 Linux 网络栈的核心设计原则

**1. 零拷贝优先**

`sk_buff` 的 head/data/tail/end 指针架构，使得协议头的添加和剥离只需移动指针，完全避免数据复制。只有在必须分离数据时（NAT 写操作、用户空间拷贝）才发生复制。

**2. 延迟处理**

GSO 延迟分段、GRO 延迟上交、TCP delayed ACK、TCP corking 等机制都体现了"能批量处理就批量处理"的思想，减少每包开销。

**3. 可扩展性 > 性能微优化**

Netfilter 的 hook 机制、xtables 的 match/target 插件架构，牺牲了少量函数调用开销，换来了极强的可扩展性——任何模块都可以注册 hook 或扩展，无需修改内核核心代码。

**4. 命名空间隔离**

`struct net`（网络命名空间）的引入使得每个容器（Docker/Kubernetes Pod）拥有独立的网络栈、iptables 规则、路由表，同时重用大量内核代码。

**5. RCU 与 per-CPU 设计**

现代 Linux 网络栈的热路径（收包/发包）几乎不使用全局自旋锁，而是通过 RCU（读无锁）和 per-CPU 数据结构（计数器、缓冲区）来实现高并发。

### 12.2 当前工作区修改文件总结

```
已修改文件（git status M 标记）的功能总结：

UAPI 头文件（内核与用户空间接口）：
  include/uapi/linux/netfilter/xt_CONNMARK.h  ← CONNMARK target/match 数据结构
  include/uapi/linux/netfilter/xt_DSCP.h      ← DSCP match 配置结构体
  include/uapi/linux/netfilter/xt_MARK.h      ← MARK target/match 数据结构
  include/uapi/linux/netfilter/xt_RATEEST.h   ← 速率估计 match 标志和结构体
  include/uapi/linux/netfilter/xt_TCPMSS.h    ← TCP MSS match 范围结构体
  include/uapi/linux/netfilter_ipv4/ipt_ECN.h ← ECN target（IPv4）
  include/uapi/linux/netfilter_ipv4/ipt_TTL.h ← TTL match（IPv4）
  include/uapi/linux/netfilter_ipv6/ip6t_HL.h ← Hop Limit match（IPv6）

实现文件：
  net/netfilter/xt_DSCP.c    ← DSCP/TOS 字段匹配（dscp/tos match 模块）
  net/netfilter/xt_HL.c      ← TTL/Hop Limit 字段匹配
  net/netfilter/xt_RATEEST.c ← 流量速率估计比较匹配
  net/netfilter/xt_TCPMSS.c  ← TCP MSS 选项值匹配

其他：
  tools/memory-model/litmus-tests/Z6.0+pooncelock+poonceLock+pombonce.litmus
                               ← 内存一致性模型的 litmus 测试
```

### 12.3 关键路径性能数字参考

```
典型场景下的延迟（现代服务器，10Gbps NIC）：

  中断到完成收包：     ~1-5 μs
  Netfilter hook 遍历：~0.1-0.5 μs（有规则时）
                        ~0（无规则，static_key 优化）
  conntrack 查找：     ~0.5-2 μs（哈希表命中）
  TCP 协议栈处理：     ~5-20 μs（包含 ACK 生成）
  内存复制（1MB）：    ~100-500 μs（取决于 NUMA 拓扑）

  10Gbps 网卡最大包率（64B 包）：14.88 Mpps
  单 CPU 核理论最大处理能力：    ~2-5 Mpps（无 Netfilter）
  多 CPU + RSS + GRO：           ~10-14 Mpps（接近线速）
```

---

*由 Claude Code 分析生成*

# Linux 内核 BPF 高级网络功能深度分析

> 基于 Linux 内核源码（master 分支，最新提交 8a30aeb0d）
> 主要参考文件：
> - `net/core/sock_map.c`
> - `include/linux/skmsg.h`
> - `net/core/filter.c`
> - `kernel/bpf/cgroup.c`
> - `net/ipv4/tcp_bpf.c`
> - `net/ipv4/bpf_tcp_ca.c`
> - `net/core/flow_dissector.c`
> - `net/core/lwt_bpf.c`
> - `net/netfilter/nf_conntrack_bpf.c`
> - `net/netfilter/nf_bpf_link.c`
> - `net/sched/cls_bpf.c`
> - `include/net/xdp.h`
> - `include/uapi/linux/bpf.h`
> - `include/linux/filter.h`
> - `include/linux/bpf.h`

---

## 目录

1. [BPF 网络子系统总体架构](#1-bpf-网络子系统总体架构)
2. [sockmap / sockhash](#2-sockmap--sockhash)
3. [sk_msg：消息级 BPF 拦截](#3-sk_msg消息级-bpf-拦截)
4. [sk_skb 与 strparser 流解析器](#4-sk_skb-与-strparser-流解析器)
5. [cgroup BPF](#5-cgroup-bpf)
6. [SOCK_OPS：TCP 参数精细控制](#6-sock_opstcp-参数精细控制)
7. [sk_reuseport：BPF 负载均衡](#7-sk_reuseportbpf-负载均衡)
8. [BPF_PROG_TYPE_SK_LOOKUP：套接字查找重定向](#8-bpf_prog_type_sk_lookup套接字查找重定向)
9. [struct_ops：BPF 实现 TCP 拥塞控制](#9-struct_opsbpf-实现-tcp-拥塞控制)
10. [bpf_flow_dissector：流分类器](#10-bpf_flow_dissector流分类器)
11. [程序类型与挂载点汇总](#11-程序类型与挂载点汇总)
12. [关键数据结构速查](#12-关键数据结构速查)
13. [BPF Socket Filter：SO_ATTACH_BPF 经典过滤](#13-bpf-socket-filterso_attach_bpf-经典过滤)
14. [XDP：eXpress Data Path 深度分析](#14-xdpeexpress-data-path-深度分析)
15. [TC BPF：流量控制子系统中的 BPF 程序](#15-tc-bpf流量控制子系统中的-bpf-程序)
16. [SKB Helper：skb 数据操作](#16-skb-helperskb-数据操作)
17. [BPF LWT：轻量级隧道](#17-bpf-lwt轻量级隧道)
18. [BPF 与 conntrack 集成](#18-bpf-与-conntrack-集成)
19. [BPF Netfilter：挂载到 netfilter hook](#19-bpf-netfilter挂载到-netfilter-hook)
20. [Cilium 与 Calico 中的 BPF 网络实现原理](#20-cilium-与-calico-中的-bpf-网络实现原理)
21. [BPF 网络程序的性能优化技术](#21-bpf-网络程序的性能优化技术)
22. [BPF 程序调试与可观测性](#22-bpf-程序调试与可观测性)

---

## 1. BPF 网络子系统总体架构

Linux 内核的 BPF 网络子系统由多个层次的挂载点组成，覆盖了从套接字创建到数据包收发的全链路。下图展示各类网络 BPF 程序在协议栈中的位置：

```
用户空间 sendmsg()/recvmsg()
         |
         v
+--------+--------+---------------------------+
|   socket layer  |  BPF_PROG_TYPE_SK_MSG     |  <-- 拦截 sendmsg
|  (SOCK_STREAM)  |  (msg_parser 程序)        |
+--------+--------+---------------------------+
         |
         v  tcp_bpf_sendmsg
+--------+-------------------------------------------+
|   TCP send path                                     |
|   tcp_bpf_push() -> tcp_sendmsg_locked()           |
|   tcp_bpf_send_verdict(): SK_PASS/SK_DROP/REDIRECT |
+--------+-------------------------------------------+
         |
         v
+--------+-------------------------------------------+
|   net/core/sock_map.c                               |
|   BPF_MAP_TYPE_SOCKMAP / BPF_MAP_TYPE_SOCKHASH      |
|   bpf_msg_redirect_map()  -->  目标 sock            |
+--------+-------------------------------------------+
         |
   [接收端 sk_psock ingress queue]
         |
         v
+--------+-------------------------------------------+
|   sk_skb (strparser path)                           |
|   BPF_SK_SKB_STREAM_PARSER  + STREAM_VERDICT        |
|   BPF_SK_SKB_VERDICT (无 parser 模式)               |
+--------+-------------------------------------------+
         |
         v  recvmsg
用户空间 recv()

                     [另一个维度：cgroup 挂载点]

                     connect()/bind()/sendmsg()
                              |
              +---------------+---------------+
              |  cgroup BPF attach points     |
              |  BPF_CGROUP_INET4_CONNECT     |
              |  BPF_CGROUP_SOCK_OPS          |
              |  BPF_CGROUP_INET_SKB_INGRESS  |
              +-------------------------------+

                     [内核接收路径]

   NIC RX -> netif_receive_skb -> ip_rcv -> tcp_v4_rcv
                                               |
                               +---------------+
                               | BPF_SK_LOOKUP |  <-- 重定向 accept socket
                               +---------------+
                                               |
                               +---------------+
                               | SK_REUSEPORT  |  <-- 选择监听 socket
                               +---------------+
```

BPF 网络程序的核心特点是**零拷贝消息重定向**——通过 sockmap 将一个连接的数据直接转发到另一个连接，内核态完成，无需用户态参与。

---

## 2. sockmap / sockhash

### 2.1 概述

sockmap（`BPF_MAP_TYPE_SOCKMAP`）和 sockhash（`BPF_MAP_TYPE_SOCKHASH`）是两种存储套接字指针的 BPF map 类型，定义在 `include/uapi/linux/bpf.h` 第 1015、1018 行：

```c
BPF_MAP_TYPE_SOCKMAP,     // 行 1015：数组结构，key 为 u32 下标
BPF_MAP_TYPE_SOCKHASH,    // 行 1018：哈希结构，key 为任意类型
```

两者的核心功能相同：将 BPF 程序与套接字绑定，实现消息拦截和重定向。

### 2.2 内核数据结构 struct bpf_stab

sockmap 在内核中的表示是 `struct bpf_stab`，定义在 `net/core/sock_map.c` 第 17-22 行：

```c
struct bpf_stab {
    struct bpf_map map;         // 嵌入通用 bpf_map 头
    struct sock **sks;          // sock 指针数组，大小为 max_entries
    struct sk_psock_progs progs;// 与此 map 关联的 BPF 程序集合
    spinlock_t lock;            // 保护 sks 数组的自旋锁
};
```

`sock_map_alloc()` 在第 39-66 行分配该结构：键长度必须是 4 字节（u32），值大小是 sizeof(u32) 或 sizeof(u64)（后者用于通过 bpf_map_lookup_elem 读取 socket cookie）。底层存储使用 `bpf_map_area_alloc()` 分配 `max_entries` 个 `struct sock *`。

### 2.3 关联程序集合 struct sk_psock_progs

每个 sockmap/sockhash 可以关联最多 4 类 BPF 程序，定义在 `include/linux/skmsg.h` 第 56-65 行：

```c
struct sk_psock_progs {
    struct bpf_prog  *msg_parser;       // SK_MSG verdict 程序
    struct bpf_prog  *stream_parser;    // SK_SKB stream parser 程序
    struct bpf_prog  *stream_verdict;   // SK_SKB stream verdict 程序
    struct bpf_prog  *skb_verdict;      // SK_SKB skb verdict 程序（无 parser 模式）
    struct bpf_link  *msg_parser_link;
    struct bpf_link  *stream_parser_link;
    struct bpf_link  *stream_verdict_link;
    struct bpf_link  *skb_verdict_link;
};
```

### 2.4 sk_psock：每 socket 的 BPF 控制块

当一个 sock 被加入 sockmap 时，内核为其创建 `struct sk_psock`，这是 BPF 网络功能的核心运行时结构，定义在 `include/linux/skmsg.h` 第 83-124 行：

```c
struct sk_psock {
    struct sock          *sk;            // 关联的 sock
    struct sock          *sk_redir;      // 重定向目标 sock
    u32                   apply_bytes;   // 剩余需要应用的字节数
    u32                   cork_bytes;    // cork 缓冲字节数
    u32                   eval;          // 当前 verdict 缓存
    bool                  redir_ingress; // 重定向方向：ingress or egress
    struct sk_msg        *cork;          // cork 消息缓冲
    struct sk_psock_progs progs;         // 运行时关联的程序
#if IS_ENABLED(CONFIG_BPF_STREAM_PARSER)
    struct strparser      strp;          // 流解析器实例
    u32                   copied_seq;    // 已复制的序列号
    u32                   ingress_bytes; // ingress 字节数
#endif
    struct sk_buff_head   ingress_skb;   // ingress skb 队列（sk_skb 路径）
    struct list_head      ingress_msg;   // ingress sk_msg 队列（sk_msg 路径）
    spinlock_t            ingress_lock;
    u32                   msg_tot_len;   // 队列中消息总字节数
    unsigned long         state;         // SK_PSOCK_TX_ENABLED 等标志位
    struct list_head      link;          // 链接到所属 map 的列表
    spinlock_t            link_lock;
    refcount_t            refcnt;
    /* 保存的原始 sock 回调函数，psock 接管后将其替换 */
    void (*saved_unhash)(struct sock *sk);
    void (*saved_destroy)(struct sock *sk);
    void (*saved_close)(struct sock *sk, long timeout);
    void (*saved_write_space)(struct sock *sk);
    void (*saved_data_ready)(struct sock *sk);
    int  (*psock_update_sk_prot)(struct sock *sk, struct sk_psock *psock,
                                 bool restore);
    struct proto         *sk_proto;      // 原始 sk_prot 备份
    struct mutex          work_mutex;
    struct sk_psock_work_state work_state;
    struct delayed_work   work;          // 异步处理工作队列
    struct sock          *sk_pair;
    struct rcu_work       rwork;
};
```

`sk_psock` 通过 `__rcu_assign_sk_user_data_with_flags()` 存储在 `sk->sk_user_data` 中，访问时用 `sk_psock(sk)` 宏（`include/linux/skmsg.h` 第 296-300 行）：

```c
static inline struct sk_psock *sk_psock(const struct sock *sk)
{
    return __rcu_dereference_sk_user_data_with_flags(sk,
                                                     SK_USER_DATA_PSOCK);
}
```

### 2.5 将 sock 加入 sockmap 的流程

核心路径：`sock_map_update_common()` → `sock_map_link()` → `sk_psock_init()`，实现在 `net/core/sock_map.c` 第 470-519 行。

```
用户态 bpf_map_update_elem(sockmap_fd, &key, &sock_fd, flags)
    |
    v  sys_bpf -> map->ops->map_update_elem
    |
    v  sock_map_update_elem_sys()  [net/core/sock_map.c:556]
       sockfd_lookup(ufd)  ->  获取 struct socket
       sock_map_sk_is_suitable()  <-- 要求 sk_prot->psock_update_sk_prot 非空
       sock_map_sk_state_allowed() <-- TCP 需处于 ESTABLISHED 或 LISTEN 状态
       |
       v  sock_map_update_common()  [net/core/sock_map.c:470]
          sk_psock_init_link()     <- 分配 sk_psock_link 节点
          sock_map_link(map, sk)   <- 核心链接函数
          |
          v  sock_map_link()  [net/core/sock_map.c:217]
             获取 map 关联的程序集 (stream_verdict, stream_parser, msg_parser, skb_verdict)
             sk_psock_init(sk, map->numa_node)  <- 分配并初始化 sk_psock
             psock_set_prog() 设置各程序指针
             sock_map_init_proto(sk, psock)
               -> sk_prot->psock_update_sk_prot(sk, psock, false)
               -> 对 TCP：替换为 tcp_bpf_prot（tcp_bpf.c 中定义）
             if (stream_parser && stream_verdict):
               sk_psock_init_strp(sk, psock)   <- 启动 strparser
               sk_psock_start_strp(sk, psock)
             elif stream_verdict 或 skb_verdict（无 parser）:
               sk_psock_start_verdict(sk, psock)
```

关键约束（`net/core/sock_map.c` 第 521-551 行）：

- `sock_map_op_okay()` 要求在 `BPF_SOCK_OPS_PASSIVE_ESTABLISHED_CB`、`BPF_SOCK_OPS_ACTIVE_ESTABLISHED_CB` 或 `BPF_SOCK_OPS_TCP_LISTEN_CB` 回调中通过 `bpf_sock_map_update()` 添加 sock；
- `sock_map_sk_state_allowed()` 限制：TCP 必须是 `ESTABLISHED` 或 `LISTEN` 状态，Unix stream socket 必须是 `ESTABLISHED`。

### 2.6 消息重定向：bpf_msg_redirect_map

这是 sk_msg BPF 程序调用的核心 helper，实现在 `net/core/sock_map.c` 第 673-702 行：

```c
BPF_CALL_4(bpf_msg_redirect_map, struct sk_msg *, msg,
           struct bpf_map *, map, u32, key, u64, flags)
{
    struct sock *sk;

    if (unlikely(flags & ~(BPF_F_INGRESS)))
        return SK_DROP;

    sk = __sock_map_lookup_elem(map, key);        // O(1) 数组查找
    if (unlikely(!sk || !sock_map_redirect_allowed(sk)))
        return SK_DROP;
    if (!(flags & BPF_F_INGRESS) && !sk_is_tcp(sk))
        return SK_DROP;    // egress 重定向只支持 TCP
    if (sk_is_vsock(sk))
        return SK_DROP;

    msg->flags   = flags;       // 记录 BPF_F_INGRESS 标志
    msg->sk_redir = sk;         // 设置重定向目标
    return SK_PASS;
}
```

对应的 skb 级别重定向是 `bpf_sk_redirect_map()`（第 645-671 行），用于 sk_skb 路径：

```c
BPF_CALL_4(bpf_sk_redirect_map, struct sk_buff *, skb,
           struct bpf_map *, map, u32, key, u64, flags)
{
    ...
    skb_bpf_set_redir(skb, sk, flags & BPF_F_INGRESS);
    return SK_PASS;
}
```

`flags` 说明：
- `BPF_F_INGRESS`（值为 1）：将数据注入目标 sock 的接收队列（ingress），对端 recv() 可读到；
- 不设置此标志：数据从目标 sock 的发送路径发出（egress）。

### 2.7 sockhash 与 sockmap 的区别

| 特性 | BPF_MAP_TYPE_SOCKMAP | BPF_MAP_TYPE_SOCKHASH |
|------|---------------------|----------------------|
| 存储结构 | 数组 | 哈希表 |
| key 类型 | u32 | 任意（由 key_size 决定） |
| 查找复杂度 | O(1) 直接寻址 | O(1) 平均哈希 |
| 适用场景 | 下标固定的小型映射 | 以 {src_ip,src_port,dst_ip,dst_port} 为键的动态映射 |
| 内核实现 | `bpf_stab` | `bpf_shtab` |

---

## 3. sk_msg：消息级 BPF 拦截

### 3.1 struct sk_msg

`struct sk_msg` 是 BPF 在消息层（sendmsg 路径）操作的核心数据结构，定义在 `include/linux/skmsg.h` 第 43-54 行：

```c
/* UAPI in filter.c depends on struct sk_msg_sg being first element. */
struct sk_msg {
    struct sk_msg_sg    sg;          // scatter-gather 链表（最大 MAX_SKB_FRAGS+2 个段）
    void               *data;        // 当前段的数据起始指针
    void               *data_end;    // 当前段的数据结束指针
    u32                 apply_bytes; // 本次 verdict 应用的字节数（partial verdict）
    u32                 cork_bytes;  // cork 模式需积累的字节数
    u32                 flags;       // BPF_F_INGRESS 等标志
    struct sk_buff     *skb;         // 对应的 skb（若来自 skb 路径）
    struct sock        *sk_redir;    // 重定向目标 sock（由 BPF 程序设置）
    struct sock        *sk;          // 发送方 sock
    struct list_head    list;        // 链入 psock->ingress_msg
};
```

内嵌的 scatter-gather 结构 `struct sk_msg_sg`（第 26-40 行）使用环形索引管理数据分片：

```c
struct sk_msg_sg {
    u32              start;      // 第一个有效 sg 元素的索引
    u32              curr;       // 当前处理位置
    u32              end;        // 最后一个有效 sg 元素的下一个索引（环形）
    u32              size;       // 总字节数
    u32              copybreak;  // 需要复制的分界点
    DECLARE_BITMAP(copy, MAX_MSG_FRAGS + 2);  // 标记哪些 sg 元素需要复制
    struct scatterlist data[MAX_MSG_FRAGS + 2]; // sg 数组（含 2 个链接槽）
};
```

环形遍历宏（第 170-189 行）：
```c
#define sk_msg_iter_var_next(var)    \
    do {                             \
        var++;                       \
        if (var == NR_MSG_FRAG_IDS) \
            var = 0;                 \
    } while (0)
```

### 3.2 BPF_PROG_TYPE_SK_MSG 的执行路径

```
用户进程 sendmsg(fd, msg, flags)
    |
    v  inet_sendmsg -> tcp_sendmsg -> tcp_bpf_sendmsg  [net/ipv4/tcp_bpf.c]
    |
    v  sk_msg_alloc() + sk_msg_memcopy_from_iter() 或 sk_msg_zerocopy_from_iter()
       将用户数据填充到 struct sk_msg 的 sg 链表
    |
    v  tcp_bpf_send_verdict()  [net/ipv4/tcp_bpf.c:404]
       psock->eval = sk_psock_msg_verdict(sk, psock, msg)
         -> bpf_prog_run(psock->progs.msg_parser, msg)
         -> 返回 __SK_PASS / __SK_DROP / __SK_REDIRECT / __SK_NONE
    |
    +-- __SK_PASS:     tcp_bpf_push() -> tcp_sendmsg_locked() 正常发送
    |
    +-- __SK_DROP:     sk_msg_free() 释放数据，返回 -EACCES 给用户
    |
    +-- __SK_REDIRECT: tcp_bpf_sendmsg_redir(sk_redir, ingress, msg, ...)
        |
        +-- ingress=true:  bpf_tcp_ingress()  注入目标 sock 的 ingress 队列
        +-- ingress=false: tcp_bpf_push_locked() 从目标 sock 的发送路径发出
```

`tcp_bpf_send_verdict()` 中的 verdict 执行（`net/ipv4/tcp_bpf.c` 第 404-499 行）实现了三路分支及 cork 积累模式：当设置了 `msg->cork_bytes` 且当前消息未积累到指定大小时，程序暂不发送，等待后续 sendmsg 积累足够数据后批量处理。

### 3.3 bpf_sk_msg_pull_data

BPF 程序在访问 `msg->data` 和 `msg->data_end` 时，只保证第一个 sg 段是线性可访问的。若需访问后续分片，须调用 helper `bpf_sk_msg_pull_data(msg, start, end, flags)`，它会将 [start, end) 范围内的数据合并为线性缓冲区，更新 `msg->data` 和 `msg->data_end`。

`sk_msg_compute_data_pointers()` 函数（`include/linux/skmsg.h` 第 245-256 行）负责在每次修改 sg.start 后重新计算这两个指针：

```c
static inline void sk_msg_compute_data_pointers(struct sk_msg *msg)
{
    struct scatterlist *sge = sk_msg_elem(msg, msg->sg.start);

    if (test_bit(msg->sg.start, msg->sg.copy)) {
        msg->data = NULL;       // copy 标志置位时数据不可直接访问
        msg->data_end = NULL;
    } else {
        msg->data = sg_virt(sge);
        msg->data_end = msg->data + sge->length;
    }
}
```

### 3.4 apply_bytes：部分 verdict

`apply_bytes` 允许 BPF 程序对消息的一部分应用 verdict，而不是整个消息。例如，对前 100 字节执行重定向，后续字节继续走正常路径。内核通过 `sk_msg_apply_bytes()` 递减计数（`include/linux/skmsg.h` 第 155-163 行）：

```c
static inline void sk_msg_apply_bytes(struct sk_psock *psock, u32 bytes)
{
    if (psock->apply_bytes) {
        if (psock->apply_bytes < bytes)
            psock->apply_bytes = 0;
        else
            psock->apply_bytes -= bytes;
    }
}
```

---

## 4. sk_skb 与 strparser 流解析器

### 4.1 概述

`BPF_PROG_TYPE_SK_SKB` 程序运行在 TCP 数据接收路径，操作的对象是 `struct sk_buff`（而非 sk_msg）。它有两种模式：

| 挂载点 | 说明 |
|--------|------|
| `BPF_SK_SKB_STREAM_PARSER` | stream parser 程序：解析 skb 边界，返回消息长度 |
| `BPF_SK_SKB_STREAM_VERDICT` | stream verdict 程序：对完整消息做 PASS/DROP/REDIRECT |
| `BPF_SK_SKB_VERDICT` | 直接 verdict，无需 parser（skb_verdict 路径） |

### 4.2 strparser 工作原理

strparser（stream parser，`include/net/strparser.h` / `net/strparser.c`）是内核的通用 TCP 流分帧器，通过替换 `sk->sk_data_ready` 回调截获数据到达事件。

```
TCP 数据到达: tcp_data_ready()
    |
    v  sk->sk_data_ready(sk)   <-- 被 psock 替换为 psock_data_ready()
    |
    v  strp_data_ready()
       strp_process()
         -> strp->cb.parse_msg(strp, skb)
            -> BPF_PROG_TYPE_SK_SKB (stream_parser) 程序
               返回值 > 0：消息长度（字节）
               返回值 = 0：需要更多数据
               返回值 < 0：解析错误
    |
    v  消息边界确定后: strp->cb.rcv_msg(strp, skb)
       -> sk_psock_strp_msg_ready()
          -> BPF_PROG_TYPE_SK_SKB (stream_verdict) 程序
             SK_PASS  -> 转发到接收队列或重定向目标
             SK_DROP  -> 丢弃数据
             SK_REDIRECT -> 将 skb 转发到另一 sock
```

sock_map_link() 中的启动逻辑（`net/core/sock_map.c` 第 304-320 行）：

```c
write_lock_bh(&sk->sk_callback_lock);
if (stream_parser && stream_verdict && !psock->saved_data_ready) {
    // 同时有 parser 和 verdict 程序：启动 strparser
    if (sk_is_tcp(sk))
        ret = sk_psock_init_strp(sk, psock);
    sk_psock_start_strp(sk, psock);
} else if (!stream_parser && stream_verdict && !psock->saved_data_ready) {
    // 只有 verdict 程序（无 parser）：直接 verdict 模式
    sk_psock_start_verdict(sk, psock);
} else if (!stream_verdict && skb_verdict && !psock->saved_data_ready) {
    // skb_verdict 程序（BPF_SK_SKB_VERDICT 挂载点）
    sk_psock_start_verdict(sk, psock);
}
write_unlock_bh(&sk->sk_callback_lock);
```

注意：stream_parser 只在 TCP (`sk_is_tcp(sk)`) 上受支持，UDP 等不支持（返回 -EOPNOTSUPP）。

### 4.3 sk_skb 的 BPF 上下文

sk_skb 程序的上下文是 `struct __sk_buff`（UAPI 视图），内核实际传入 `struct sk_buff`。`include/uapi/linux/bpf.h` 第 6357-6365 行显示，sk_skb 类型额外可访问：

```
/* Accessed by BPF_PROG_TYPE_sk_skb types from here to ... */
__u32 family;
__u32 remote_ip4;   /* 网络字节序 */
__u32 local_ip4;
__u32 remote_ip6[4];
__u32 local_ip6[4];
__u32 remote_port;  /* 网络字节序 */
__u32 local_port;   /* 主机字节序 */
/* ... here. */
```

这些字段由内核从 sk 的相关字段填充，使 BPF 程序能够在流分帧时访问连接信息。

### 4.4 ingress 队列的消息读取

verdict 程序将消息路由到 psock 的 ingress 队列后，用户态 recv() 通过以下路径读取：

```
用户 recv()
    |
    v  tcp_bpf_recvmsg_parser()  [net/ipv4/tcp_bpf.c:221]
       lock_sock(sk)
       __sk_msg_recvmsg(sk, psock, msg, len, flags, &copied_from_self)
         -> sk_psock_dequeue_msg(psock)  从 ingress_msg 队列取 sk_msg
         -> copy_page_to_iter() 将数据复制到用户缓冲区
       WRITE_ONCE(tcp->copied_seq, seq)
       tcp_rcv_space_adjust(sk)
```

---

## 5. cgroup BPF

### 5.1 架构概述

cgroup BPF 允许将 BPF 程序挂载到 cgroup 层次结构上，对该 cgroup 及其子 cgroup 中的所有进程生效。其执行入口在 `kernel/bpf/cgroup.c`，通过静态 key 数组控制开销：

```c
// kernel/bpf/cgroup.c 第 24-25 行
DEFINE_STATIC_KEY_ARRAY_FALSE(cgroup_bpf_enabled_key, MAX_CGROUP_BPF_ATTACH_TYPE);
EXPORT_SYMBOL(cgroup_bpf_enabled_key);
```

每种 attach type 对应一个静态 key，未启用时分支开销为 NOP（通过 jump label 优化）。

### 5.2 核心执行函数 bpf_prog_run_array_cg

`kernel/bpf/cgroup.c` 第 61-93 行定义了 cgroup BPF 程序数组的执行器：

```c
static __always_inline int
bpf_prog_run_array_cg(const struct cgroup_bpf *cgrp,
                      enum cgroup_bpf_attach_type atype,
                      const void *ctx, bpf_prog_run_fn run_prog,
                      int retval, u32 *ret_flags)
{
    const struct bpf_prog_array_item *item;
    const struct bpf_prog *prog;
    const struct bpf_prog_array *array;
    struct bpf_run_ctx *old_run_ctx;
    struct bpf_cg_run_ctx run_ctx;

    run_ctx.retval = retval;
    rcu_read_lock_dont_migrate();
    array = rcu_dereference(cgrp->effective[atype]);  // 获取有效程序数组（含继承）
    item = &array->items[0];
    old_run_ctx = bpf_set_run_ctx(&run_ctx.run_ctx);
    while ((prog = READ_ONCE(item->prog))) {
        run_ctx.prog_item = item;
        func_ret = run_prog(prog, ctx);
        if (!func_ret && !IS_ERR_VALUE((long)run_ctx.retval))
            run_ctx.retval = -EPERM;  // 任一程序返回 0（deny）则 -EPERM
        item++;
    }
    bpf_reset_run_ctx(old_run_ctx);
    rcu_read_unlock_migrate();
    return run_ctx.retval;
}
```

`effective[]` 数组是核心——每个 cgroup 的 `effective` 程序数组继承了祖先 cgroup 的所有程序（以 BPF_F_ALLOW_MULTI 模式叠加），因此挂载到父 cgroup 的程序自动对所有子孙 cgroup 生效。

### 5.3 主要 cgroup BPF 挂载点

#### 5.3.1 BPF_PROG_TYPE_CGROUP_SKB

在 `net/core/filter.c` 第 150-153 行的 `sk_filter_trim_cap()` 中可以看到 ingress 路径的触发点：

```c
err = BPF_CGROUP_RUN_PROG_INET_INGRESS(sk, skb);
if (err) {
    *reason = SKB_DROP_REASON_SOCKET_FILTER;
    return err;
}
```

| 挂载点 | 触发时机 | 返回值含义 |
|--------|---------|-----------|
| `BPF_CGROUP_INET_INGRESS` | inet 数据包进入 socket 时 | 非零 = 丢弃 |
| `BPF_CGROUP_INET_EGRESS` | inet 数据包从 socket 发出时 | 非零 = 丢弃 |

#### 5.3.2 BPF_PROG_TYPE_CGROUP_SOCK

在套接字生命周期关键点触发：

| 挂载点 | 触发时机 |
|--------|---------|
| `BPF_CGROUP_INET_SOCK_CREATE` | socket() 系统调用后 |
| `BPF_CGROUP_INET_SOCK_RELEASE` | socket 释放时 |
| `BPF_CGROUP_INET4_POST_BIND` | bind() 成功后（IPv4） |
| `BPF_CGROUP_INET6_POST_BIND` | bind() 成功后（IPv6） |

#### 5.3.3 BPF_PROG_TYPE_CGROUP_SOCK_ADDR

可修改套接字的地址或端口，在 connect/bind/sendmsg/recvmsg/getpeername/getsockname 时触发（`include/uapi/linux/bpf.h` 第 1106-1151 行）：

```
BPF_CGROUP_INET4_BIND          // bind() IPv4
BPF_CGROUP_INET6_BIND          // bind() IPv6
BPF_CGROUP_INET4_CONNECT       // connect() IPv4
BPF_CGROUP_INET6_CONNECT       // connect() IPv6
BPF_CGROUP_UDP4_SENDMSG        // UDP sendmsg IPv4
BPF_CGROUP_UDP6_SENDMSG        // UDP sendmsg IPv6
BPF_CGROUP_UDP4_RECVMSG        // UDP recvmsg IPv4
BPF_CGROUP_UDP6_RECVMSG        // UDP recvmsg IPv6
BPF_CGROUP_INET4_GETPEERNAME
BPF_CGROUP_INET6_GETPEERNAME
BPF_CGROUP_INET4_GETSOCKNAME
BPF_CGROUP_INET6_GETSOCKNAME
BPF_CGROUP_UNIX_CONNECT        // Unix domain socket connect
BPF_CGROUP_UNIX_SENDMSG
BPF_CGROUP_UNIX_RECVMSG
BPF_CGROUP_UNIX_GETPEERNAME
BPF_CGROUP_UNIX_GETSOCKNAME
```

典型用例：透明代理——在 `BPF_CGROUP_INET4_CONNECT` 中将目标地址改写为代理地址，实现无感知流量重定向。

#### 5.3.4 其他 cgroup 程序类型

| 类型 | 挂载点 | 用途 |
|------|--------|------|
| `BPF_PROG_TYPE_CGROUP_SOCKOPT` | `BPF_CGROUP_GETSOCKOPT` / `BPF_CGROUP_SETSOCKOPT` | 拦截 setsockopt/getsockopt |
| `BPF_PROG_TYPE_CGROUP_SYSCTL` | `BPF_CGROUP_SYSCTL` | 拦截 sysctl 读写 |
| `BPF_PROG_TYPE_CGROUP_DEVICE` | `BPF_CGROUP_DEVICE` | 控制设备文件访问 |

### 5.4 cgroup BPF 的继承机制

```
                   rootcgroup
                   bpf.effective[INET_INGRESS] = [prog_A]
                        |
              +---------+---------+
              |                   |
           cgroup_A            cgroup_B
           bpf.effective =    bpf.effective =
           [prog_A, prog_B]   [prog_A]
                |
            process_P
            任何套接字操作都运行 prog_A, prog_B
```

当使用 `BPF_F_ALLOW_MULTI` 挂载时，子 cgroup 可附加额外程序，所有祖先程序按层次顺序执行；若任一程序返回 deny，则整体 deny。

---

## 6. SOCK_OPS：TCP 参数精细控制

### 6.1 struct bpf_sock_ops

`BPF_PROG_TYPE_SOCK_OPS` 程序以 `struct bpf_sock_ops` 为上下文（UAPI），定义在 `include/uapi/linux/bpf.h` 第 6898-6973 行，包含丰富的 TCP 状态信息：

```c
struct bpf_sock_ops {
    __u32 op;           // 触发此次调用的事件类型（BPF_SOCK_OPS_* 枚举）
    union {
        __u32 args[4];      // 事件相关参数（输入）
        __u32 reply;        // BPF 程序返回值（如超时值、窗口大小）
        __u32 replylong[4];
    };
    __u32 family;           // 地址族
    __u32 remote_ip4;       // 对端 IPv4 地址（网络字节序）
    __u32 local_ip4;        // 本地 IPv4 地址（网络字节序）
    __u32 remote_ip6[4];    // 对端 IPv6 地址
    __u32 local_ip6[4];
    __u32 remote_port;      // 对端端口（网络字节序）
    __u32 local_port;       // 本地端口（主机字节序）
    __u32 is_fullsock;      // 是否有完整的 TCP sock（SYN 阶段可能无）
    // --- TCP 状态字段 ---
    __u32 snd_cwnd;         // 拥塞窗口（段数）
    __u32 srtt_us;          // 平滑 RTT（microseconds << 3）
    __u32 bpf_sock_ops_cb_flags; // 控制哪些事件触发 BPF 回调
    __u32 state;            // TCP 状态
    __u32 rtt_min;
    __u32 snd_ssthresh;
    __u32 rcv_nxt;
    __u32 snd_nxt;
    __u32 snd_una;
    __u32 mss_cache;        // MSS
    __u32 ecn_flags;
    __u32 rate_delivered;
    __u32 rate_interval_us;
    __u32 packets_out;
    __u32 retrans_out;
    __u32 total_retrans;
    __u32 segs_in;
    __u32 data_segs_in;
    __u32 segs_out;
    __u32 data_segs_out;
    __u32 lost_out;
    __u32 sacked_out;
    __u32 sk_txhash;
    __u64 bytes_received;
    __u64 bytes_acked;
    __bpf_md_ptr(struct bpf_sock *, sk);
    __bpf_md_ptr(void *, skb_data);     // TCP 头部数据（部分事件可用）
    __bpf_md_ptr(void *, skb_data_end);
    __u32 skb_len;
    __u32 skb_tcp_flags;
    __u64 skb_hwtstamp;
};
```

### 6.2 op 事件类型

BPF 程序通过 `ctx->op` 判断当前事件，定义在 `include/uapi/linux/bpf.h` 第 7037-7130 行：

```c
enum {
    BPF_SOCK_OPS_VOID,
    BPF_SOCK_OPS_TIMEOUT_INIT,       // SYN 重传超时值（返回 RTO，-1=使用默认值）
    BPF_SOCK_OPS_RWND_INIT,          // 初始接收窗口（返回包数，-1=默认）
    BPF_SOCK_OPS_TCP_CONNECT_CB,     // 主动连接初始化前（connect() 时）
    BPF_SOCK_OPS_ACTIVE_ESTABLISHED_CB,  // 主动连接建立（收到 SYNACK）
    BPF_SOCK_OPS_PASSIVE_ESTABLISHED_CB, // 被动连接建立（发送 ACK 完成 3WHS）
    BPF_SOCK_OPS_NEEDS_ECN,          // 是否需要 ECN
    BPF_SOCK_OPS_BASE_RTT,           // 获取基础 RTT（拥塞阈值）
    BPF_SOCK_OPS_RTO_CB,             // RTO 超时触发（Arg1=retransmits, Arg2=rto, Arg3=expired）
    BPF_SOCK_OPS_RETRANS_CB,         // skb 重传（Arg1=序号, Arg2=段数, Arg3=结果）
    BPF_SOCK_OPS_STATE_CB,           // TCP 状态变迁（Arg1=old_state, Arg2=new_state）
    BPF_SOCK_OPS_TCP_LISTEN_CB,      // listen() 后 socket 进入 LISTEN 状态
    BPF_SOCK_OPS_RTT_CB,             // 每次 RTT 测量（Arg1=mrtt, Arg2=srtt）
    BPF_SOCK_OPS_PARSE_HDR_OPT_CB,  // 解析收到的 TCP 头部选项
    BPF_SOCK_OPS_HDR_OPT_LEN_CB,    // 预留外出包的 TCP 选项空间
    BPF_SOCK_OPS_WRITE_HDR_OPT_CB,  // 写入外出包的 TCP 选项
};
```

### 6.3 cb_flags：按需启用回调

并非所有事件都默认触发，程序需通过 `bpf_sock_ops_cb_flags_set()` 在 `BPF_SOCK_OPS_ACTIVE_ESTABLISHED_CB` 或 `BPF_SOCK_OPS_PASSIVE_ESTABLISHED_CB` 中启用额外标志（`include/uapi/linux/bpf.h` 第 6976-7026 行）：

```c
enum {
    BPF_SOCK_OPS_RTO_CB_FLAG             = (1<<0), // 启用 RTO 回调
    BPF_SOCK_OPS_RETRANS_CB_FLAG         = (1<<1), // 启用重传回调
    BPF_SOCK_OPS_STATE_CB_FLAG           = (1<<2), // 启用状态变迁回调
    BPF_SOCK_OPS_RTT_CB_FLAG             = (1<<3), // 启用 RTT 回调
    BPF_SOCK_OPS_PARSE_ALL_HDR_OPT_CB_FLAG  = (1<<4), // 解析所有收到的 TCP 选项
    BPF_SOCK_OPS_PARSE_UNKNOWN_HDR_OPT_CB_FLAG = (1<<5), // 只解析未知 TCP 选项
    BPF_SOCK_OPS_WRITE_HDR_OPT_CB_FLAG  = (1<<6), // 写入 TCP 选项
    BPF_SOCK_OPS_ALL_CB_FLAGS            = 0x7F,
};
```

### 6.4 典型用例：TCP 参数调优

**场景 1：基于 IP 段动态调整初始拥塞窗口**

```
BPF_SOCK_OPS_ACTIVE_ESTABLISHED_CB:
    if (ctx->remote_ip4 == datacenter_subnet)
        bpf_setsockopt(ctx, SOL_TCP, TCP_CONGESTION, "bbr", 4)
        bpf_setsockopt(ctx, SOL_TCP, TCP_NOTSENT_LOWAT, &val, sizeof(val))
```

**场景 2：自定义 SYN 超时**

```
BPF_SOCK_OPS_TIMEOUT_INIT:
    ctx->reply = 100;  // 100ms SYN 重传超时（代替内核默认 1s）
```

**场景 3：将连接信息存入 sockmap（实现 sock_ops 与 sockmap 联动）**

`net/core/sock_map.c` 第 622-643 行的 `bpf_sock_map_update()` 允许在 sock_ops 回调中将当前 socket 加入 sockmap：

```c
BPF_CALL_4(bpf_sock_map_update, struct bpf_sock_ops_kern *, sops,
           struct bpf_map *, map, void *, key, u64, flags)
{
    WARN_ON_ONCE(!rcu_read_lock_held());
    if (likely(sock_map_sk_is_suitable(sops->sk) &&
               sock_map_op_okay(sops)))    // 只允许在特定 op 中调用
        return sock_map_update_common(map, *(u32 *)key, sops->sk, flags);
    return -EOPNOTSUPP;
}
```

`sock_map_op_okay()` 限制只有三种 op 可以添加 sock（`net/core/sock_map.c` 第 521-526 行）：

```c
static bool sock_map_op_okay(const struct bpf_sock_ops_kern *ops)
{
    return ops->op == BPF_SOCK_OPS_PASSIVE_ESTABLISHED_CB ||
           ops->op == BPF_SOCK_OPS_ACTIVE_ESTABLISHED_CB ||
           ops->op == BPF_SOCK_OPS_TCP_LISTEN_CB;
}
```

---

## 7. sk_reuseport：BPF 负载均衡

### 7.1 概述

`BPF_PROG_TYPE_SK_REUSEPORT` 程序在内核选择 SO_REUSEPORT socket 时运行，可替代内核默认的哈希负载均衡，实现自定义策略（如基于 cookie 的会话保持）。

### 7.2 struct sk_reuseport_kern

内核侧上下文结构定义在 `include/linux/bpf.h` 第 3788-3797 行：

```c
struct sk_reuseport_kern {
    struct sk_buff  *skb;          // 触发查找的数据包
    struct sock     *sk;           // 当前候选 socket（内核默认选择的）
    struct sock     *selected_sk;  // BPF 程序选择的 socket（输出）
    struct sock     *migrating_sk; // 迁移场景：源 socket（连接迁移时有值）
    void            *data_end;     // skb 数据边界
    u32              hash;         // 数据包哈希值
    u32              reuseport_id; // reuseport 组 ID
    bool             bind_inany;   // 是否绑定到 INADDR_ANY
};
```

UAPI 侧映射为 `struct sk_reuseport_md`（`include/linux/bpf_types.h` 第 65-66 行）：

```c
BPF_PROG_TYPE(BPF_PROG_TYPE_SK_REUSEPORT, sk_reuseport,
              struct sk_reuseport_md, struct sk_reuseport_kern)
```

### 7.3 执行路径

`net/core/filter.c` 第 11436-11451 行：

```c
struct sock *bpf_run_sk_reuseport(struct sock_reuseport *reuse, struct sock *sk,
                                  struct bpf_prog *prog, struct sk_buff *skb,
                                  struct sock *migrating_sk, u32 hash)
{
    struct sk_reuseport_kern reuse_kern;
    enum sk_action action;

    bpf_init_reuseport_kern(&reuse_kern, reuse, sk, skb, migrating_sk, hash);
    action = bpf_prog_run(prog, &reuse_kern);

    if (action == SK_PASS)
        return reuse_kern.selected_sk;  // BPF 选择的 sock，NULL 则使用内核默认
    else
        return ERR_PTR(-ECONNREFUSED);  // SK_DROP：拒绝连接
}
```

`bpf_init_reuseport_kern()`（第 11420-11434 行）填充上下文：

```c
static void bpf_init_reuseport_kern(struct sk_reuseport_kern *reuse_kern, ...)
{
    reuse_kern->skb          = skb;
    reuse_kern->sk           = sk;
    reuse_kern->selected_sk  = NULL;   // BPF 程序需要设置此字段
    reuse_kern->migrating_sk = migrating_sk;
    reuse_kern->data_end     = skb->data + skb_headlen(skb);
    reuse_kern->hash         = hash;
    reuse_kern->reuseport_id = reuse->reuseport_id;
    reuse_kern->bind_inany   = reuse->bind_inany;
}
```

### 7.4 sk_select_reuseport helper

BPF 程序通过 `bpf_sk_select_reuseport(ctx, map, key, flags)` 从 sockmap/sockhash 中选择目标 socket（`net/core/filter.c` 第 11453-11511 行）：

```c
BPF_CALL_4(sk_select_reuseport, struct sk_reuseport_kern *, reuse_kern,
           struct bpf_map *, map, void *, key, u32, flags)
{
    bool is_sockarray = map->map_type == BPF_MAP_TYPE_REUSEPORT_SOCKARRAY;
    struct sock_reuseport *reuse;
    struct sock *selected_sk;

    selected_sk = map->ops->map_lookup_elem(map, key);
    if (!selected_sk)
        return -ENOENT;

    reuse = rcu_dereference(selected_sk->sk_reuseport_cb);
    // 验证目标 sock 属于同一 reuseport 组
    if (unlikely(reuse->reuseport_id != reuse_kern->reuseport_id)) {
        ...  // 错误处理
    }

    reuse_kern->selected_sk = selected_sk;
    return 0;
}
```

### 7.5 挂载点

| 挂载点 | 说明 |
|--------|------|
| `BPF_SK_REUSEPORT_SELECT` | 选择接受连接/数据报的 socket |
| `BPF_SK_REUSEPORT_SELECT_OR_MIGRATE` | 选择或迁移（支持连接迁移到新进程） |

连接迁移（`BPF_SK_REUSEPORT_SELECT_OR_MIGRATE`）是较新的功能，用于滚动升级场景：旧进程的已有连接迁移到新进程的 socket，此时 `migrating_sk` 字段有值（表示原连接的 socket）。

---

## 8. BPF_PROG_TYPE_SK_LOOKUP：套接字查找重定向

### 8.1 概述

`BPF_PROG_TYPE_SK_LOOKUP` 程序在内核的 socket 查找阶段（`inet_lookup`/`inet6_lookup`）介入，可将连接重定向到任意监听 socket，突破传统 IP:Port 绑定的限制。

**典型用例**：
- 一个端口监听多个服务（根据 SNI、第一个数据包内容路由）；
- 多个 IP 共用同一个监听 socket；
- 实现不绑定端口的 "wildcard" 服务。

### 8.2 struct bpf_sk_lookup_kern

内核侧上下文，定义在 `include/linux/filter.h` 第 1592-1608 行：

```c
struct bpf_sk_lookup_kern {
    u16           family;
    u16           protocol;
    __be16        sport;
    u16           dport;
    struct {
        __be32 saddr;
        __be32 daddr;
    } v4;
    struct {
        const struct in6_addr *saddr;
        const struct in6_addr *daddr;
    } v6;
    struct sock  *selected_sk;     // BPF 程序设置此字段来重定向
    u32           ingress_ifindex;
    bool          no_reuseport;    // 选定 sk 后跳过 reuseport 选择
};
```

UAPI 映射（`include/linux/bpf_types.h` 第 67-68 行）：

```c
BPF_PROG_TYPE(BPF_PROG_TYPE_SK_LOOKUP, sk_lookup,
              struct bpf_sk_lookup, struct bpf_sk_lookup_kern)
```

### 8.3 执行语义

`include/linux/filter.h` 第 1612-1628 行的注释描述了程序链的聚合规则：

```
BPF_PROG_SK_LOOKUP_RUN_ARRAY 的语义：

1. 若任一程序返回 SK_PASS 且设置了非 NULL 的 ctx.selected_sk：
   结果 = SK_PASS，使用最后一个设置的 selected_sk

2. 若任一程序返回 SK_DROP：
   结果 = SK_DROP（拒绝，返回 ECONNREFUSED）

3. 否则（所有程序 SK_PASS 且 selected_sk = NULL）：
   结果 = SK_PASS，继续内核默认哈希表查找
```

### 8.4 挂载方式

SK_LOOKUP 程序挂载到**网络命名空间**（而非 cgroup 或 socket），使用 `BPF_LINK_CREATE` + `BPF_SK_LOOKUP` 挂载类型。`include/linux/filter.h` 第 1675-1688 行展示了 IPv4 的触发逻辑：

```c
// inet_lookup_run_bpf()（IPv4 路径）
run_array = rcu_dereference(net->bpf.run_array[NETNS_BPF_SK_LOOKUP]);
if (run_array) {
    struct bpf_sk_lookup_kern ctx = {
        .family   = AF_INET,
        .protocol = protocol,
        .v4.saddr = saddr,
        .v4.daddr = daddr,
        .sport    = sport,
        .dport    = dport,
        .ingress_ifindex = ifindex,
    };
    // 运行程序数组
    act = BPF_PROG_SK_LOOKUP_RUN_ARRAY(run_array, ctx, bpf_prog_run);
```

---

## 9. struct_ops：BPF 实现 TCP 拥塞控制

### 9.1 概述

`BPF_PROG_TYPE_STRUCT_OPS` 允许 BPF 程序实现内核定义的操作集（ops 结构体），最重要的应用是实现自定义 TCP 拥塞控制算法，完全替代内核模块（如 CUBIC、BBR）。

### 9.2 架构

```
                    内核 tcp_congestion_ops 结构体
                    +---------------------------------+
                    | .name            = "my_ca"     |
                    | .init()          -> BPF 程序 1  |
                    | .ssthresh()      -> BPF 程序 2  |
                    | .cong_avoid()    -> BPF 程序 3  |
                    | .set_state()     -> BPF 程序 4  |
                    | .cwnd_event()    -> BPF 程序 5  |
                    | .pkts_acked()    -> BPF 程序 6  |
                    | .undo_cwnd()     -> BPF 程序 7  |
                    +---------------------------------+
                              |
                    register_tcp_congestion_ops()
                              |
                    TCP 路径直接调用，无 BPF 框架开销
```

### 9.3 内核实现：bpf_tcp_ca.c

`net/ipv4/bpf_tcp_ca.c` 是 BPF TCP 拥塞控制的实现文件，第 15 行声明：

```c
static struct bpf_struct_ops bpf_tcp_congestion_ops;
```

初始化函数（第 21-42 行）通过 BTF 解析定位关键类型：

```c
static int bpf_tcp_ca_init(struct btf *btf)
{
    s32 type_id;

    type_id = btf_find_by_name_kind(btf, "sock", BTF_KIND_STRUCT);
    sock_id = type_id;

    type_id = btf_find_by_name_kind(btf, "tcp_sock", BTF_KIND_STRUCT);
    tcp_sock_id = type_id;
    tcp_sock_type = btf_type_by_id(btf, tcp_sock_id);

    type_id = btf_find_by_name_kind(btf, "tcp_congestion_ops", BTF_KIND_STRUCT);
    tcp_congestion_ops_type = btf_type_by_id(btf, type_id);
    return 0;
}
```

### 9.4 BPF 程序的写权限控制

BPF TCP CA 程序可直接写入部分 tcp_sock 字段（`net/ipv4/bpf_tcp_ca.c` 第 61-119 行）：

```c
static int bpf_tcp_ca_btf_struct_access(..., int off, int size)
{
    switch (off) {
    case offsetof(struct sock, sk_pacing_rate):        // 发送速率
    case offsetof(struct sock, sk_pacing_status):
    case bpf_ctx_range(struct inet_connection_sock, icsk_ca_priv):  // CA 私有数据
    case offsetof(struct tcp_sock, snd_cwnd):          // 拥塞窗口
    case offsetof(struct tcp_sock, snd_cwnd_cnt):
    case offsetof(struct tcp_sock, snd_cwnd_stamp):
    case offsetof(struct tcp_sock, snd_ssthresh):      // 慢启动阈值
    case offsetof(struct tcp_sock, ecn_flags):
    case offsetof(struct tcp_sock, app_limited):
        // 允许写入
        break;
    default:
        bpf_log(log, "no write support to tcp_sock at off %d\n", off);
        return -EACCES;
    }
    ...
}
```

### 9.5 注册流程

第 344-347 行：

```c
ret = register_btf_kfunc_id_set(BPF_PROG_TYPE_STRUCT_OPS,
                                 &bpf_tcp_ca_kfunc_set);
ret = ret ?: register_bpf_struct_ops(&bpf_tcp_congestion_ops,
                                      tcp_congestion_ops);
```

用户态通过 `BPF_MAP_TYPE_STRUCT_OPS` 类型的 map 加载 BPF TCP CA，map 的 value 是 `struct tcp_congestion_ops`，每个函数指针槽位对应一个 BPF 程序。加载后通过 `setsockopt(TCP_CONGESTION)` 或 sysctl 为连接指定算法名。

### 9.6 kfunc 支持

BPF TCP CA 程序可使用特定的内核函数（kfunc），例如 `bpf_tcp_send_ack()`（第 121-136 行）：

```c
BPF_CALL_2(bpf_tcp_send_ack, struct tcp_sock *, tp, u32, rcv_nxt)
{
    __tcp_send_ack((struct sock *)tp, rcv_nxt, 0);
    return 0;
}
```

这使 CA 算法可以在适当时机主动触发 ACK 发送。

---

## 10. bpf_flow_dissector：流分类器

### 10.1 概述

`BPF_PROG_TYPE_FLOW_DISSECTOR` 程序替换内核默认的流分类逻辑，用于从数据包中提取五元组等流标识信息，影响：
- ECMP 路由的哈希计算
- RSS（Receive Side Scaling）队列分发
- tc 的 flow hash
- bond/team 驱动的负载均衡

挂载点：`BPF_FLOW_DISSECTOR`，挂载到网络命名空间。

### 10.2 struct bpf_flow_keys

BPF 程序填写的输出结构，定义在 `include/uapi/linux/bpf.h` 第 7426-7449 行：

```c
struct bpf_flow_keys {
    __u16  nhoff;          // 网络层头部偏移
    __u16  thoff;          // 传输层头部偏移
    __u16  addr_proto;     // ETH_P_IP / ETH_P_IPV6
    __u8   is_frag;        // 是否分片
    __u8   is_first_frag;  // 是否第一个分片
    __u8   is_encap;       // 是否封装（VXLAN 等）
    __u8   ip_proto;       // IP 协议号
    __be16 n_proto;        // 网络层协议
    __be16 sport;          // 源端口
    __be16 dport;          // 目的端口
    union {
        struct {
            __be32 ipv4_src;
            __be32 ipv4_dst;
        };
        struct {
            __u32 ipv6_src[4];
            __u32 ipv6_dst[4];
        };
    };
    __u32  flags;          // BPF_FLOW_DISSECTOR_F_* 标志
    __be32 flow_label;     // IPv6 flow label
};
```

流分类标志（第 7420-7424 行）：

```c
enum {
    BPF_FLOW_DISSECTOR_F_PARSE_1ST_FRAG   = (1U << 0), // 解析第一个分片
    BPF_FLOW_DISSECTOR_F_STOP_AT_FLOW_LABEL = (1U << 1), // 在 IPv6 flow label 处停止
    BPF_FLOW_DISSECTOR_F_STOP_AT_ENCAP    = (1U << 2), // 在封装层停止（不深入解析）
};
```

### 10.3 执行入口 bpf_flow_dissect

`net/core/flow_dissector.c` 第 1004-1031 行：

```c
u32 bpf_flow_dissect(struct bpf_prog *prog, struct bpf_flow_dissector *ctx,
                     __be16 proto, int nhoff, int hlen, unsigned int flags)
{
    struct bpf_flow_keys *flow_keys = ctx->flow_keys;
    u32 result;

    memset(flow_keys, 0, sizeof(*flow_keys));
    flow_keys->n_proto = proto;
    flow_keys->nhoff   = nhoff;
    flow_keys->thoff   = flow_keys->nhoff;

    // 内核标志与 BPF 标志定义一致（BUILD_BUG_ON 静态验证）
    flow_keys->flags = flags;

    result = bpf_prog_run_pin_on_cpu(prog, ctx); // 在当前 CPU 上运行，禁止抢占

    // 钳制偏移值以防止越界
    flow_keys->nhoff = clamp_t(u16, flow_keys->nhoff, nhoff, hlen);
    flow_keys->thoff = clamp_t(u16, flow_keys->thoff, flow_keys->nhoff, hlen);

    return result;
}
```

触发路径（`net/core/flow_dissector.c` 第 1139-1145 行）：

```c
if (run_array) {
    struct bpf_flow_keys flow_keys;
    struct bpf_flow_dissector ctx = {
        .flow_keys = &flow_keys,
        .data      = data,
        .data_end  = data + hlen,
    };
    result = bpf_flow_dissect(run_array->items[0].prog, &ctx, proto, nhoff, hlen, flags);
    ...
}
```

### 10.4 bpf_flow_dissector_load_bytes helper

BPF 程序访问原始数据包字节使用此 helper（`net/core/filter.c` 第 1788-1813 行）：

```c
BPF_CALL_4(bpf_flow_dissector_load_bytes,
           const struct bpf_flow_dissector *, ctx, u32, offset,
           void *, to, u32, len)
{
    void *ptr;

    if (unlikely(offset > 0xffff))
        return -EFAULT;

    if (likely(ctx->skb))
        return ____bpf_skb_load_bytes(ctx->skb, offset, to, len);
    // 无 skb 时从 data/data_end 缓冲区读取
    ptr = ctx->data + offset;
    if (likely(ptr + len <= ctx->data_end)) {
        memcpy(to, ptr, len);
        return 0;
    }
    return -EFAULT;
}
```

程序返回 `BPF_OK`（成功解析）或 `BPF_DROP`（解析失败，回退到内核默认）。

---

## 11. 程序类型与挂载点汇总

### 11.1 完整网络 BPF 程序类型表

以下程序类型定义在 `include/uapi/linux/bpf.h` 第 1060-1094 行（`enum bpf_prog_type`）：

| 程序类型 | 值（枚举序号） | 挂载方式 | 主要用途 |
|---------|-------------|---------|---------|
| `BPF_PROG_TYPE_SOCKET_FILTER` | 1 | `SO_ATTACH_BPF` | 经典 socket filter |
| `BPF_PROG_TYPE_SCHED_CLS` | 3 | tc classifier | TC 流量分类/过滤 |
| `BPF_PROG_TYPE_SCHED_ACT` | 4 | tc action | TC 动作 |
| `BPF_PROG_TYPE_XDP` | 6 | `XDP_ATTACH` | 网卡驱动层高速处理 |
| `BPF_PROG_TYPE_CGROUP_SKB` | 8 | `BPF_PROG_ATTACH` | cgroup 数据包过滤 |
| `BPF_PROG_TYPE_CGROUP_SOCK` | 9 | `BPF_PROG_ATTACH` | cgroup socket 事件 |
| `BPF_PROG_TYPE_SOCK_OPS` | 13 | `BPF_PROG_ATTACH` | TCP 参数调优/事件 |
| `BPF_PROG_TYPE_SK_SKB` | 14 | sockmap | 流解析/重定向 |
| `BPF_PROG_TYPE_SK_MSG` | 16 | sockmap | 消息过滤/重定向 |
| `BPF_PROG_TYPE_CGROUP_SOCK_ADDR` | 18 | `BPF_PROG_ATTACH` | 地址/端口重写 |
| `BPF_PROG_TYPE_SK_REUSEPORT` | 21 | 自动（SO_REUSEPORT） | 连接分发/负载均衡 |
| `BPF_PROG_TYPE_FLOW_DISSECTOR` | 22 | 网络命名空间 | 流哈希计算 |
| `BPF_PROG_TYPE_CGROUP_SOCKOPT` | 25 | `BPF_PROG_ATTACH` | sockopt 拦截 |
| `BPF_PROG_TYPE_STRUCT_OPS` | 27 | `BPF_MAP_TYPE_STRUCT_OPS` | 实现内核 ops |
| `BPF_PROG_TYPE_SK_LOOKUP` | 30 | 网络命名空间 | socket 查找重定向 |
| `BPF_PROG_TYPE_NETFILTER` | 32 | netfilter hook | netfilter 规则 |

### 11.2 attach_type 对应关系

`include/uapi/linux/bpf.h` 第 1097-1158 行的 `enum bpf_attach_type` 定义了所有挂载点：

```
sockmap 相关：
    BPF_SK_SKB_STREAM_PARSER         -> BPF_PROG_TYPE_SK_SKB
    BPF_SK_SKB_STREAM_VERDICT        -> BPF_PROG_TYPE_SK_SKB
    BPF_SK_SKB_VERDICT               -> BPF_PROG_TYPE_SK_SKB
    BPF_SK_MSG_VERDICT               -> BPF_PROG_TYPE_SK_MSG

cgroup 相关：
    BPF_CGROUP_INET_INGRESS          -> BPF_PROG_TYPE_CGROUP_SKB
    BPF_CGROUP_INET_EGRESS           -> BPF_PROG_TYPE_CGROUP_SKB
    BPF_CGROUP_INET_SOCK_CREATE      -> BPF_PROG_TYPE_CGROUP_SOCK
    BPF_CGROUP_SOCK_OPS              -> BPF_PROG_TYPE_SOCK_OPS
    BPF_CGROUP_INET4_BIND / _CONNECT / _GETPEERNAME / _GETSOCKNAME
                                     -> BPF_PROG_TYPE_CGROUP_SOCK_ADDR
    BPF_CGROUP_GETSOCKOPT
    BPF_CGROUP_SETSOCKOPT            -> BPF_PROG_TYPE_CGROUP_SOCKOPT

reuseport 相关：
    BPF_SK_REUSEPORT_SELECT          -> BPF_PROG_TYPE_SK_REUSEPORT
    BPF_SK_REUSEPORT_SELECT_OR_MIGRATE

lookup / dissector：
    BPF_SK_LOOKUP                    -> BPF_PROG_TYPE_SK_LOOKUP
    BPF_FLOW_DISSECTOR               -> BPF_PROG_TYPE_FLOW_DISSECTOR

struct_ops：
    BPF_STRUCT_OPS                   -> BPF_PROG_TYPE_STRUCT_OPS
```

---

## 12. 关键数据结构速查

### 12.1 结构体层次关系

```
struct sock                          [net/sock.h]
  |-- sk_user_data -> struct sk_psock  [include/linux/skmsg.h:83]
  |     |-- progs: struct sk_psock_progs  [skmsg.h:56]
  |     |     |-- msg_parser    (SK_MSG verdict)
  |     |     |-- stream_parser (SK_SKB parser)
  |     |     |-- stream_verdict(SK_SKB verdict)
  |     |     `-- skb_verdict   (SK_SKB direct verdict)
  |     |-- strp: struct strparser    [net/strparser.h]
  |     |-- ingress_skb: sk_buff_head (skb 接收队列)
  |     |-- ingress_msg: list_head    (sk_msg 接收队列)
  |     |-- cork: *struct sk_msg      (cork 缓冲)
  |     `-- sk_redir: *struct sock    (重定向目标)
  |
  `-- sk_prot -> tcp_bpf_prot         [net/ipv4/tcp_bpf.c]
                  (替换 sendmsg/recvmsg 等 prot 操作)

struct sk_msg                        [include/linux/skmsg.h:43]
  |-- sg: struct sk_msg_sg
  |     |-- data[]: scatterlist 数组（最大 MAX_SKB_FRAGS+2）
  |     |-- start, curr, end: 环形索引
  |     `-- size: 总字节数
  |-- data, data_end: 当前 sg 段的线性指针
  |-- sk_redir: 重定向目标（由 BPF 程序设置）
  `-- flags: BPF_F_INGRESS 等

struct bpf_stab                      [net/core/sock_map.c:17]
  |-- map: struct bpf_map            (通用 map 头)
  |-- sks[]: struct sock *           (socket 指针数组)
  |-- progs: struct sk_psock_progs   (关联程序)
  `-- lock: spinlock_t

struct sk_reuseport_kern             [include/linux/bpf.h:3788]
  |-- skb, sk, selected_sk
  |-- migrating_sk                   (连接迁移时使用)
  |-- hash, reuseport_id, bind_inany

struct bpf_sk_lookup_kern            [include/linux/filter.h:1592]
  |-- family, protocol, sport, dport
  |-- v4.{saddr, daddr} / v6.{saddr, daddr}
  |-- selected_sk                    (BPF 程序设置此字段)
  `-- no_reuseport, ingress_ifindex

struct bpf_sock_ops                  [include/uapi/linux/bpf.h:6898]
  |-- op: 事件类型
  |-- reply/args: 输入输出参数
  |-- TCP 状态：snd_cwnd, srtt_us, rtt_min ...
  `-- skb_data/skb_data_end: TCP 头部数据（部分事件可用）

struct bpf_flow_keys                 [include/uapi/linux/bpf.h:7426]
  |-- nhoff, thoff: 头部偏移
  |-- sport, dport: 端口
  |-- ipv4_{src,dst} / ipv6_{src,dst}: 地址
  `-- flags, flow_label
```

### 12.2 BPF 程序执行结果（verdict）

| 返回值 | 含义 | 适用程序类型 |
|--------|------|-------------|
| `SK_PASS`（= 1） | 允许/通过 | SK_SKB, SK_MSG, SK_LOOKUP, SK_REUSEPORT |
| `SK_DROP`（= 0） | 丢弃 | SK_SKB, SK_MSG, SK_LOOKUP, SK_REUSEPORT |
| `__SK_REDIRECT` | 重定向（内部值） | SK_MSG, SK_SKB（设置 sk_redir 后返回 SK_PASS） |
| `BPF_OK`（= 0） | 成功 | FLOW_DISSECTOR |
| `BPF_DROP`（= 2） | 失败/回退 | FLOW_DISSECTOR |
| `1`（true） | 允许 | CGROUP_SKB, CGROUP_SOCK |
| `0`（false） | 拒绝（-EPERM） | CGROUP_SKB, CGROUP_SOCK |

### 12.3 enum __sk_action（内部 verdict 枚举）

定义在 `include/linux/skmsg.h` 第 19-24 行：

```c
enum __sk_action {
    __SK_DROP     = 0,
    __SK_PASS,
    __SK_REDIRECT,
    __SK_NONE,     // 尚未执行 verdict
};
```

`tcp_bpf_send_verdict()` 中使用 `psock->eval` 缓存此枚举值，实现 partial verdict（apply_bytes）下的跨多次 sendmsg 状态保持。

### 12.4 关键源文件索引

| 文件 | 行数范围 | 内容 |
|------|---------|------|
| `net/core/sock_map.c` | 1-66 | bpf_stab 定义、sock_map_alloc |
| `net/core/sock_map.c` | 217-337 | sock_map_link（核心链接逻辑） |
| `net/core/sock_map.c` | 470-519 | sock_map_update_common |
| `net/core/sock_map.c` | 521-551 | 状态检查函数 |
| `net/core/sock_map.c` | 622-702 | bpf_sock_map_update、bpf_msg_redirect_map |
| `include/linux/skmsg.h` | 43-54 | struct sk_msg |
| `include/linux/skmsg.h` | 56-65 | struct sk_psock_progs |
| `include/linux/skmsg.h` | 83-124 | struct sk_psock |
| `include/linux/skmsg.h` | 296-300 | sk_psock() 访问宏 |
| `net/core/filter.c` | 134-179 | sk_filter_trim_cap（cgroup ingress 触发点） |
| `net/core/filter.c` | 11420-11451 | bpf_init_reuseport_kern、bpf_run_sk_reuseport |
| `net/core/filter.c` | 11453-11511 | sk_select_reuseport helper |
| `kernel/bpf/cgroup.c` | 24-25 | cgroup_bpf_enabled_key 静态 key |
| `kernel/bpf/cgroup.c` | 61-93 | bpf_prog_run_array_cg |
| `net/ipv4/tcp_bpf.c` | 33-89 | bpf_tcp_ingress |
| `net/ipv4/tcp_bpf.c` | 91-151 | tcp_bpf_push |
| `net/ipv4/tcp_bpf.c` | 164-178 | tcp_bpf_sendmsg_redir |
| `net/ipv4/tcp_bpf.c` | 221-334 | tcp_bpf_recvmsg_parser |
| `net/ipv4/tcp_bpf.c` | 404-499 | tcp_bpf_send_verdict |
| `net/ipv4/bpf_tcp_ca.c` | 1-150 | BPF TCP 拥塞控制实现 |
| `net/ipv4/bpf_tcp_ca.c` | 327-348 | bpf_tcp_congestion_ops 注册 |
| `net/core/flow_dissector.c` | 1004-1031 | bpf_flow_dissect |
| `include/linux/filter.h` | 1592-1608 | struct bpf_sk_lookup_kern |
| `include/linux/filter.h` | 1633-1660 | BPF_PROG_SK_LOOKUP_RUN_ARRAY 宏 |
| `include/linux/bpf.h` | 3788-3797 | struct sk_reuseport_kern |
| `include/uapi/linux/bpf.h` | 1015,1018 | BPF_MAP_TYPE_SOCKMAP/SOCKHASH |
| `include/uapi/linux/bpf.h` | 1060-1094 | enum bpf_prog_type |
| `include/uapi/linux/bpf.h` | 1097-1158 | enum bpf_attach_type |
| `include/uapi/linux/bpf.h` | 6898-6973 | struct bpf_sock_ops |
| `include/uapi/linux/bpf.h` | 7037-7130 | BPF_SOCK_OPS_* 枚举 |
| `include/uapi/linux/bpf.h` | 7426-7449 | struct bpf_flow_keys |

---

## 13. BPF Socket Filter：SO_ATTACH_BPF 经典过滤

### 13.1 概述与历史背景

Socket filter 是 Linux BPF 最早的应用形式，可以追溯到 1994 年的 cBPF（classic BPF）。通过 `SO_ATTACH_FILTER`（cBPF）或 `SO_ATTACH_BPF`（eBPF）选项，用户态可以将过滤程序附加到任意套接字，让内核在数据包进入套接字缓冲区之前先运行 BPF 程序，决定是否丢弃或截断数据包。

`tcpdump` 和 `libpcap` 的底层正是依赖 socket filter 实现抓包。

### 13.2 struct sk_filter 与附加流程

内核中 socket filter 的表示是 `struct sk_filter`，定义在 `include/linux/filter.h` 第 682-686 行：

```c
struct sk_filter {
    refcount_t   refcnt;       // 引用计数
    struct rcu_head rcu;       // RCU 头，延迟释放
    struct bpf_prog *prog;     // 实际的 BPF 程序
};
```

通过 `setsockopt(SO_ATTACH_BPF, fd)` 触发的附加流程（`net/core/filter.c` 第 1599-1660 行）：

```
setsockopt(sock_fd, SOL_SOCKET, SO_ATTACH_BPF, &bpf_fd, sizeof(bpf_fd))
    |
    v  sock_setsockopt() -> sk_attach_bpf()  [net/core/filter.c:1599]
       bpf_prog_get_type(bpf_fd, BPF_PROG_TYPE_SOCKET_FILTER)
         -> 验证程序类型为 SOCKET_FILTER
       __sk_attach_prog(prog, sk)  [net/core/filter.c:1480]
         -> kmalloc(struct sk_filter)
         -> __sk_filter_charge(sk, fp)  // 检查并更新 socket rmem 限制
         -> rcu_assign_pointer(sk->sk_filter, fp)  // 原子赋值新过滤器
         -> 如果存在旧过滤器，sk_filter_uncharge() 释放旧的
```

内存限制检查（`__sk_filter_charge`）防止恶意程序通过 filter 占用过多套接字内存，每个 BPF 程序的指令数计入 sk->sk_omem_alloc。

### 13.3 数据包过滤的执行路径

`sk_filter_trim_cap()` 是 socket filter 的核心执行函数，定义在 `net/core/filter.c` 第 134-179 行：

```c
int sk_filter_trim_cap(struct sock *sk, struct sk_buff *skb,
                       unsigned int cap, enum skb_drop_reason *reason)
{
    int err;
    struct sk_filter *filter;

    // 1. pfmemalloc 保护：仅允许内存压力下的特殊 socket 接收 pfmemalloc skb
    if (skb_pfmemalloc(skb) && !sock_flag(sk, SOCK_MEMALLOC)) {
        NET_INC_STATS(sock_net(sk), LINUX_MIB_PFMEMALLOCDROP);
        *reason = SKB_DROP_REASON_PFMEMALLOC;
        return -ENOMEM;
    }

    // 2. cgroup ingress BPF 程序（BPF_CGROUP_INET_INGRESS）
    err = BPF_CGROUP_RUN_PROG_INET_INGRESS(sk, skb);
    if (err) { ... return err; }

    // 3. LSM security hook
    err = security_sock_rcv_skb(sk, skb);
    if (err) { ... return err; }

    // 4. socket filter 程序（sk->sk_filter）
    rcu_read_lock();
    filter = rcu_dereference(sk->sk_filter);
    if (filter) {
        struct sock *save_sk = skb->sk;
        unsigned int pkt_len;

        skb->sk = sk;
        pkt_len = bpf_prog_run_save_cb(filter->prog, skb);
        skb->sk = save_sk;
        // pkt_len = 0：丢弃；pkt_len > 0：截断到 max(cap, pkt_len)
        err = pkt_len ? pskb_trim(skb, max(cap, pkt_len)) : -EPERM;
        if (err)
            *reason = SKB_DROP_REASON_SOCKET_FILTER;
    }
    rcu_read_unlock();
    return err;
}
```

返回值语义：
- BPF 程序返回 **0**：丢弃数据包（返回 -EPERM）
- BPF 程序返回 **N > 0**：保留前 N 字节（截断）
- BPF 程序返回 **0xffffffff**（`SKF_RET_DATA`）：保留全部数据

### 13.4 cBPF 与 eBPF 的互操作

当通过 `SO_ATTACH_FILTER` 传入经典 cBPF 字节码时，内核在 `bpf_prepare_filter()`（`net/core/filter.c` 第 1300 行附近）中调用 `bpf_migrate_filter()` 将 cBPF 自动翻译为 eBPF 指令，再经 JIT 编译。这意味着所有现存的 cBPF filter（如 tcpdump 生成的）都透明运行在 eBPF 基础设施之上。

```
cBPF 字节码 (sock_fprog)
    |
    v  __get_filter()  [net/core/filter.c:1507]
       copy_from_user(prog->insns, fprog->filter, fsize)
    |
    v  bpf_prepare_filter()
       bpf_check_classic()     // 验证 cBPF 程序安全性
       bpf_convert_filter()    // cBPF -> eBPF 翻译
       bpf_prog_select_runtime()  // JIT 编译（如果可用）
    |
    v  struct bpf_prog（eBPF 格式）
       prog->bpf_func = JIT 编译后的机器码
```

### 13.5 锁定过滤器：SOCK_FILTER_LOCKED

通过 `setsockopt(SO_LOCK_FILTER, 1)` 可以锁定套接字的 filter，防止后续修改。这是 seccomp 等安全机制防止绕过的重要手段。锁定后调用 `sk_attach_bpf()` 或 `sk_detach_filter()` 均返回 `-EPERM`（`net/core/filter.c` 第 1513 行的 `SOCK_FILTER_LOCKED` 检查）。

---

## 14. XDP：eXpress Data Path 深度分析

### 14.1 XDP 的定位与优势

XDP（eXpress Data Path）是 Linux 内核最高性能的数据包处理框架，BPF 程序在网卡驱动的 RX 路径中执行，此时数据包尚未分配 `sk_buff`，避免了昂贵的内存分配开销。

```
NIC 硬件 DMA 写入内存
    |
    v  驱动层 poll() / napi_poll()
       [此处运行 XDP BPF 程序，在 sk_buff 分配之前]
       bpf_prog_run_xdp(xdp_prog, &xdp_buff)
    |
    +-- XDP_DROP:    直接丢弃，释放页（无任何协议栈开销）
    +-- XDP_TX:      从同一网卡发出（发夹转发，u-turn）
    +-- XDP_PASS:    继续进入协议栈（分配 sk_buff）
    +-- XDP_REDIRECT: 转发到其他设备/CPU/AF_XDP socket
    +-- XDP_ABORTED: 发生错误（触发 xdp:xdp_exception tracepoint）
```

性能对比（典型场景）：
- 软件转发（netdev）：~3 Mpps per core
- XDP native（驱动层）：~20-30 Mpps per core
- XDP offload（网卡硬件执行）：可超过 100 Mpps

### 14.2 struct xdp_buff：XDP 程序的上下文

`struct xdp_buff` 是 XDP BPF 程序的核心上下文，定义在 `include/net/xdp.h` 第 86-107 行：

```c
struct xdp_buff {
    void *data;              // 数据起始指针（L2 帧头）
    void *data_end;          // 数据结束指针
    void *data_meta;         // 元数据区域起始（在 data 之前）
    void *data_hard_start;   // 帧缓冲的绝对起始（用于 headroom 计算）
    struct xdp_rxq_info *rxq; // RX 队列信息（设备、队列号、内存类型）
    struct xdp_txq_info *txq; // TX 队列信息（XDP_TX/REDIRECT 时使用）
    union {
        struct {
            u32 frame_sz;    // 帧缓冲大小（用于 tailroom 计算）
            u32 flags;       // XDP_FLAGS_HAS_FRAGS 等
        };
        u64 frame_sz_flags_init; // micro-optimization
    };
};
```

BPF 程序通过 UAPI 结构 `struct xdp_md` 访问（`include/uapi/linux/bpf.h` 第 6557-6566 行）：

```c
struct xdp_md {
    __u32 data;              // 数据起始偏移（相对于帧基地址）
    __u32 data_end;          // 数据结束偏移
    __u32 data_meta;         // 元数据偏移
    __u32 ingress_ifindex;   // 入口网卡 ifindex
    __u32 rx_queue_index;    // RX 队列号
    __u32 egress_ifindex;    // 出口网卡 ifindex（XDP_REDIRECT 后设置）
};
```

RX 队列信息（`include/net/xdp.h` 第 62-68 行）：

```c
struct xdp_rxq_info {
    struct net_device *dev;   // 网卡设备
    u32 queue_index;          // 队列号
    u32 reg_state;            // 注册状态
    struct xdp_mem_info mem;  // 内存分配器类型（page pool / umem 等）
    u32 frag_size;            // 分片大小（multi-buf XDP）
} ____cacheline_aligned;      // 缓存行对齐，避免伪共享
```

### 14.3 XDP 操作 helpers

#### bpf_xdp_adjust_head

将 `data` 指针向前或向后移动，改变 L2 帧头的起始位置。常用于添加或剥离封装头（如 VXLAN、GRE）。定义在 `net/core/filter.c` 第 3984 行：

```c
BPF_CALL_2(bpf_xdp_adjust_head, struct xdp_buff *, xdp, int, offset)
{
    void *xdp_frame_end = xdp->data_hard_start + sizeof(struct xdp_frame);
    unsigned long metalen = xdp->data - xdp->data_meta;
    void *data = xdp->data + offset;

    if (unlikely(data < xdp_frame_end || data > xdp->data_end))
        return -EINVAL;
    // 更新 meta 和 data 指针
    xdp->data_meta += offset;
    xdp->data = data;
    return 0;
}
```

使用场景：
- `offset < 0`：向帧头方向扩展（增加 headroom，用于添加封装头）
- `offset > 0`：剥离帧头（解封装，如去掉 VXLAN 外层头）

#### bpf_xdp_adjust_tail

修改 `data_end` 指针，用于扩展或收缩帧尾部（`net/core/filter.c` 第 4251 行）。支持 multi-buffer XDP（`XDP_FLAGS_HAS_FRAGS`）场景下对分片的操作。

#### bpf_xdp_load_bytes / bpf_xdp_store_bytes

用于访问非线性 XDP 缓冲区中的数据（`net/core/filter.c` 第 4091、4123 行）。`bpf_xdp_pointer()` 函数（第 4059 行）负责定位偏移，对于多段 XDP 缓冲需要跨段访问。

### 14.4 XDP 重定向机制与 DEVMAP/CPUMAP/XSKMAP

XDP_REDIRECT 是 XDP 最强大的功能之一，通过 `bpf_redirect_map()` 将数据包重定向到不同目标：

```
                     bpf_redirect_map(map, key, flags)
                              |
              +---------------+---------------+
              |               |               |
        DEVMAP          CPUMAP           XSKMAP
        (网卡转发)      (CPU 转发)      (AF_XDP socket)
              |               |               |
        xdp_do_redirect  cpu_map_enqueue  xsk_rcv
        (驱动层转发)    (跨 CPU 发送)   (零拷贝到用户态)
```

三种 map 类型各有侧重：

**BPF_MAP_TYPE_DEVMAP / DEVMAP_HASH**（`include/uapi/linux/bpf.h` 第 1014、1039 行）：

- 将 XDP 数据包重定向到另一个网络设备
- map value 是 `struct bpf_devmap_val`（`include/uapi/linux/bpf.h` 第 6573-6579 行）

```c
struct bpf_devmap_val {
    __u32 ifindex;     // 目标网卡 ifindex
    union {
        int   fd;      // 写入 map 时传入 BPF 程序 fd（可选，在 TX 端执行）
        __u32 id;      // 读取 map 时返回程序 id
    } bpf_prog;
};
```

DEVMAP 支持在目标网卡 TX 端挂载一个 BPF 程序（XDP_TX 程序），用于修改数据包（如修改 MAC 地址）后再发送。

**BPF_MAP_TYPE_CPUMAP**（`include/uapi/linux/bpf.h` 第 1016 行）：

- 将数据包重定向到指定 CPU 的 RX 队列继续处理
- 实现跨 CPU 的数据包负载均衡，常用于 RSS 不均匀的场景

**BPF_MAP_TYPE_XSKMAP**（`include/uapi/linux/bpf.h` 第 1017 行）：

- 将数据包重定向到 AF_XDP socket（用户态 DPDK 风格处理）
- 实现零拷贝数据包传递到用户态

### 14.5 bpf_redirect_info：重定向信息的传递

XDP 和 TC 的重定向目标通过 `struct bpf_redirect_info` 从 BPF 程序传递到内核执行层，定义在 `include/linux/filter.h` 第 775-784 行：

```c
struct bpf_redirect_info {
    u64  tgt_index;           // 重定向目标索引（ifindex 或 map key）
    void *tgt_value;          // 重定向目标值指针
    struct bpf_map *map;      // 目标 map 指针
    u32  flags;               // BPF_F_INGRESS, BPF_F_PEER 等
    u32  map_id;
    enum bpf_map_type map_type;
    struct bpf_nh_params nh;  // 下一跳参数（bpf_redirect_neigh 使用）
    u32  kern_flags;          // 内核内部标志
};
```

`bpf_redirect_info` 存储在 `struct bpf_net_context` 中（`include/linux/filter.h` 第 786-791 行），通过 `task_struct->bpf_net_context` 访问，每次 BPF 运行前通过 `bpf_net_ctx_set()` 初始化，运行后通过 `bpf_net_ctx_clear()` 清理。

```c
struct bpf_net_context {
    struct bpf_redirect_info ri;
    struct list_head cpu_map_flush_list;   // CPU map 批量刷新链表
    struct list_head dev_map_flush_list;   // DEV map 批量刷新链表
    struct list_head xskmap_map_flush_list; // XSK map 批量刷新链表
};
```

### 14.6 Native XDP 与 Generic XDP

| 模式 | 执行时机 | 性能 | 约束 |
|------|---------|------|------|
| Native XDP | 驱动 RX poll 内（sk_buff 分配前） | 最高，可达线速 | 需要网卡驱动支持 |
| Generic XDP | `netif_receive_skb()` 前（sk_buff 已分配） | 低，约和 TC 相当 | 所有网卡均支持 |
| HW Offload XDP | 网卡硬件执行 | 极高，不占 CPU | 仅少数网卡支持 |

Generic XDP 的执行入口（`net/core/dev.c` 第 5611-5644 行）：

```c
int do_xdp_generic(const struct bpf_prog *xdp_prog, struct sk_buff **pskb)
{
    if (xdp_prog) {
        struct xdp_buff xdp;
        u32 act;

        bpf_net_ctx = bpf_net_ctx_set(&__bpf_net_ctx);
        act = netif_receive_generic_xdp(pskb, &xdp, xdp_prog);
        if (act != XDP_PASS) {
            switch (act) {
            case XDP_REDIRECT:
                err = xdp_do_generic_redirect((*pskb)->dev, *pskb,
                                              &xdp, xdp_prog);
                break;
            case XDP_TX:
                generic_xdp_tx(*pskb, xdp_prog);
                break;
            }
            bpf_net_ctx_clear(bpf_net_ctx);
            return XDP_DROP;   // XDP_DROP / XDP_TX / XDP_REDIRECT 均不进协议栈
        }
        bpf_net_ctx_clear(bpf_net_ctx);
    }
    return XDP_PASS;           // XDP_PASS 继续协议栈处理
}
```

### 14.7 multi-buffer XDP

传统 XDP 要求数据包是连续的线性缓冲区，无法处理 Jumbo frame 或分片的 GSO 数据包。multi-buffer XDP（从 Linux 5.18 开始支持）通过 `XDP_FLAGS_HAS_FRAGS` 标志允许 XDP 处理非线性数据包：

```c
enum xdp_buff_flags {
    XDP_FLAGS_HAS_FRAGS         = BIT(0), // 有分片（非线性 xdp buff）
    XDP_FLAGS_FRAGS_PF_MEMALLOC = BIT(1), // xdp 分片来自 pfmemalloc 保留区
    XDP_FLAGS_FRAGS_UNREADABLE  = BIT(2), // 分片不可读（驱动特殊用途）
};
```

分片信息通过 `xdp_get_shared_info_from_buff()` 获取（`include/net/xdp.h` 第 185-189 行），与 skb 的 `skb_shinfo()` 类似，使用 `skb_shared_info` 结构存储分片列表。

---

## 15. TC BPF：流量控制子系统中的 BPF 程序

### 15.1 TC BPF 的定位

TC（Traffic Control）BPF 程序运行在 Linux 流量控制子系统，位于 XDP 之后、socket 层之前，可以读写 sk_buff 的全部内容，并能访问 socket、路由等完整内核状态。TC BPF 比 XDP 功能更丰富，是 Cilium 等 CNI 的主要实现基础。

```
NIC RX                                         NIC TX
    |                                              ^
    v                                              |
[XDP 程序]                                   [TC egress]
    |                                              |
    v                                              |
netif_receive_skb()                          dev_queue_xmit()
    |                                              |
    v                                              |
[TC ingress]                                 IP 路由/转发
    |                                              |
    v                                              |
IP 层 (ip_rcv)                               socket sendmsg
    |                                              ^
    v                                              |
socket recv                                  用户态 send()
```

### 15.2 TC BPF 的挂载方式

TC BPF 程序挂载到 tc qdisc 的 clsact（direct-action）层，有两种 API：

**传统方式：tc 命令行**
```
tc qdisc add dev eth0 clsact
tc filter add dev eth0 ingress bpf da obj prog.o sec tc
tc filter add dev eth0 egress  bpf da obj prog.o sec tc
```

**新方式：BPF_LINK（推荐）**
通过 `bpf_tc_hook_create()` 和 `bpf_tc_attach()` libbpf API，在用户态通过 fd 管理 TC 程序的生命周期（挂载点不随进程退出而消失，需显式 detach）。

### 15.3 cls_bpf_classify：TC BPF 的执行路径

TC BPF 程序通过 `cls_bpf_classify()` 被调用，定义在 `net/sched/cls_bpf.c` 第 81-136 行：

```c
TC_INDIRECT_SCOPE int cls_bpf_classify(struct sk_buff *skb,
                                       const struct tcf_proto *tp,
                                       struct tcf_result *res)
{
    struct cls_bpf_head *head = rcu_dereference_bh(tp->root);
    bool at_ingress = skb_at_tc_ingress(skb);
    struct cls_bpf_prog *prog;
    int ret = -1;

    list_for_each_entry_rcu(prog, &head->plist, link) {
        int filter_res;

        if (tc_skip_sw(prog->gen_flags)) {
            filter_res = prog->exts_integrated ? TC_ACT_UNSPEC : 0;
        } else if (at_ingress) {
            // ingress 时需要把 mac 头部推回（BPF 程序可访问 L2 头）
            __skb_push(skb, skb->mac_len);
            filter_res = bpf_prog_run_data_pointers(prog->filter, skb);
            __skb_pull(skb, skb->mac_len);
        } else {
            filter_res = bpf_prog_run_data_pointers(prog->filter, skb);
        }
        ...
    }
    return ret;
}
```

### 15.4 TC BPF 程序返回值（TC 动作码）

TC BPF 程序返回的是 TC 动作码，定义在 `include/uapi/linux/pkt_cls.h` 第 63-71 行：

```c
#define TC_ACT_UNSPEC   (-1)   // 继续下一个过滤器
#define TC_ACT_OK        0     // 允许通过（发到 qdisc 发送队列）
#define TC_ACT_SHOT      2     // 丢弃（kfree_skb）
#define TC_ACT_PIPE      3     // 传递给下一个 action
#define TC_ACT_STOLEN    4     // 接管 skb（程序自行处理）
#define TC_ACT_REDIRECT  7     // 重定向（配合 bpf_redirect() 使用）
```

TC BPF direct-action（da）模式下，程序直接返回 TC 动作码；非 da 模式下程序返回 classid，由 tc actions 处理。

### 15.5 TC BPF vs XDP 对比

| 特性 | XDP | TC BPF |
|------|-----|--------|
| 执行位置 | 驱动层 RX（sk_buff 前） | 协议栈 ingress/egress |
| 上下文结构 | `struct xdp_buff` | `struct sk_buff`（`__sk_buff`） |
| 功能丰富度 | 有限（无路由/socket 信息） | 完整（可访问所有 skb 字段） |
| 性能 | 极高（最高 ~20-30 Mpps） | 较高（~5-10 Mpps） |
| 修改能力 | 调整 head/tail 指针 | 完整 skb 操作（adjust_room 等） |
| egress 支持 | 有（XDP_TX/REDIRECT） | 有（TC egress hook） |
| 连接跟踪 | 有限（需 kfunc） | 完整（skb 有 nf_conn 信息） |

### 15.6 bpf_redirect_peer：容器网络优化

`bpf_redirect_peer()`（`net/core/filter.c` 第 2570-2581 行）是 TC BPF 的特殊重定向模式，用于 veth 对（容器 <-> 主机）之间的零额外开销转发：

```c
BPF_CALL_2(bpf_redirect_peer, u32, ifindex, u64, flags)
{
    struct bpf_redirect_info *ri = bpf_net_ctx_get_ri();

    if (unlikely(flags))
        return TC_ACT_SHOT;

    ri->flags = BPF_F_PEER;     // 标记为 peer 重定向
    ri->tgt_index = ifindex;
    return TC_ACT_REDIRECT;
}
```

`BPF_F_PEER` 表示将 skb 直接注入 veth 对端的 ingress 路径，跳过标准的 XDP 和 TC ingress 处理，是 Cilium 实现容器东西向流量的核心技术。

---

## 16. SKB Helper：skb 数据操作

TC BPF 和 SK_SKB 类型的程序可以使用丰富的 skb 操作 helper，以下重点分析两个关键 helper。

### 16.1 bpf_skb_pull_data：线性化非线性 skb

**背景**：Linux skb 是非线性的——只有 `skb->data` 到 `skb->data + skb_headlen()` 的部分是线性可访问的，其余数据分布在 `skb_shinfo(skb)->frags[]` 分片中。BPF 程序只能直接访问线性部分（通过 `data` 和 `data_end` 指针检查）。

当需要访问非线性部分（如 TCP payload）时，`bpf_skb_pull_data()` 将指定长度的数据拉入线性区域（`net/core/filter.c` 第 1867-1879 行）：

```c
BPF_CALL_2(bpf_skb_pull_data, struct sk_buff *, skb, u32, len)
{
    /* 若 len=0，则尝试线性化整个 skb headlen 部分。
     * 调用后会使先前对 data/data_end 的检查失效，
     * 程序必须重新验证 data/data_end 范围。
     */
    return bpf_try_make_writable(skb, len ? : skb_headlen(skb));
}
```

内部调用链：
```
bpf_try_make_writable()
  -> skb_ensure_writable()
     -> pskb_may_pull()     // 检查线性区域是否已足够
        或 pskb_expand_head() // 扩展线性区域（可能重新分配内存）
```

重要约束：调用 `bpf_skb_pull_data()` 后，`data` 和 `data_end` 指针可能发生变化（realloc），BPF verifier 要求程序重新执行范围检查（通过 `skb->data` 和 `skb->data + skb->len` 的边界再次验证）。

### 16.2 bpf_skb_adjust_room：动态修改 skb 头部空间

`bpf_skb_adjust_room()` 是实现数据包封装/解封装的核心 helper，可以在网络层（L3）或 MAC 层（L2）动态增加或减少报文头部空间（`net/core/filter.c` 第 3707-3768 行）：

```c
BPF_CALL_4(bpf_skb_adjust_room, struct sk_buff *, skb, s32, len_diff,
           u32, mode, u64, flags)
{
    u32 len_cur, len_diff_abs = abs(len_diff);
    bool shrink = len_diff < 0;
    u32 off;
    int ret;

    // 仅支持 IPv4/IPv6
    if (unlikely(proto != htons(ETH_P_IP) &&
                 proto != htons(ETH_P_IPV6)))
        return -ENOTSUPP;

    off = skb_mac_header_len(skb);
    switch (mode) {
    case BPF_ADJ_ROOM_NET:
        off += bpf_skb_net_base_len(skb);  // 在 IP 头之后操作
        break;
    case BPF_ADJ_ROOM_MAC:
        break;                              // 在 MAC 头之后操作
    }

    ret = shrink ? bpf_skb_net_shrink(skb, off, len_diff_abs, flags) :
                   bpf_skb_net_grow(skb, off, len_diff_abs, flags);

    if (!ret && !(flags & BPF_F_ADJ_ROOM_NO_CSUM_RESET))
        __skb_reset_checksum_unnecessary(skb);  // 重置 checksum 标记

    bpf_compute_data_pointers(skb);  // 更新 data/data_end
    return ret;
}
```

**封装（增加头部）示例**：添加 8 字节 UDP 头（用于 VXLAN 封装）

```
bpf_skb_adjust_room(skb, 8, BPF_ADJ_ROOM_NET,
                    BPF_F_ADJ_ROOM_ENCAP_L4_UDP |
                    BPF_F_ADJ_ROOM_ENCAP_L3_IPV4 |
                    BPF_F_ADJ_ROOM_ENCAP_L2(14))
```

flags 说明（`include/uapi/linux/bpf.h` 第 6213-6221 行）：

```
BPF_F_ADJ_ROOM_FIXED_GSO      = (1ULL << 0)  // 不调整 GSO 分段大小
BPF_F_ADJ_ROOM_ENCAP_L3_IPV4  = (1ULL << 1)  // 封装了 IPv4 外层头
BPF_F_ADJ_ROOM_ENCAP_L3_IPV6  = (1ULL << 2)  // 封装了 IPv6 外层头
BPF_F_ADJ_ROOM_ENCAP_L4_GRE   = (1ULL << 3)  // 封装了 GRE L4 头
BPF_F_ADJ_ROOM_ENCAP_L4_UDP   = (1ULL << 4)  // 封装了 UDP L4 头
BPF_F_ADJ_ROOM_NO_CSUM_RESET  = (1ULL << 5)  // 不重置 checksum offload 标记
BPF_F_ADJ_ROOM_ENCAP_L2_ETH   = (1ULL << 6)  // 封装了以太网 L2 头
BPF_F_ADJ_ROOM_DECAP_L3_IPV4  = (1ULL << 7)  // 解封装，去除 IPv4 外层头
BPF_F_ADJ_ROOM_DECAP_L3_IPV6  = (1ULL << 8)  // 解封装，去除 IPv6 外层头
```

这些标志使内核能正确更新 GSO offload 参数（gso_type、skb->encapsulation），保证大包分片的正确性。

### 16.3 skb 重定向相关 helpers

TC BPF 的重定向 helpers（`net/core/filter.c`）：

| helper | 返回值 | 说明 |
|--------|--------|------|
| `bpf_redirect(ifindex, flags)` | `TC_ACT_REDIRECT` | 重定向到其他网卡 |
| `bpf_redirect_peer(ifindex, 0)` | `TC_ACT_REDIRECT` | 重定向到 veth 对端（BPF_F_PEER） |
| `bpf_redirect_neigh(ifindex, ...)` | `TC_ACT_REDIRECT` | 重定向并查询邻居表（填充 L2 头） |
| `bpf_clone_redirect(skb, ifindex, flags)` | int | 克隆并重定向（保留原始包继续处理） |

`bpf_redirect_neigh()`（第 2591-2607 行）特别适用于路由转发场景，它会查询内核路由表和 ARP/邻居缓存，自动填充目标 MAC 地址，实现无需用户态参与的三层转发。

---

## 17. BPF LWT：轻量级隧道

### 17.1 概述

LWT（Light Weight Tunnels）是 Linux 路由子系统的一个扩展机制，允许在路由条目上关联封装/解封装逻辑。BPF LWT 允许用 BPF 程序替代传统隧道封装逻辑（如 VXLAN 模块），实现灵活的自定义隧道协议。

BPF LWT 程序的定义在 `net/core/lwt_bpf.c` 中，共有三种程序类型（`include/uapi/linux/bpf.h` 第 1071-1073 行）：

```c
BPF_PROG_TYPE_LWT_IN,    // 入方向（数据包进入路由时）
BPF_PROG_TYPE_LWT_OUT,   // 出方向（数据包路由决策后，转发前）
BPF_PROG_TYPE_LWT_XMIT,  // 发送方向（数据包实际发出前，可重定向）
```

### 17.2 struct bpf_lwt 数据结构

`net/core/lwt_bpf.c` 第 18-28 行定义了 BPF LWT 的核心结构：

```c
struct bpf_lwt_prog {
    struct bpf_prog *prog;   // BPF 程序指针
    char *name;              // 程序名称（用于调试）
};

struct bpf_lwt {
    struct bpf_lwt_prog in;   // LWT_IN 程序
    struct bpf_lwt_prog out;  // LWT_OUT 程序
    struct bpf_lwt_prog xmit; // LWT_XMIT 程序
    int family;               // 地址族（AF_INET/AF_INET6）
};
```

`struct bpf_lwt` 嵌入在 `struct lwtunnel_state` 的 data 字段中，通过 `bpf_lwt_lwtunnel()` 访问（第 32-35 行）：

```c
static inline struct bpf_lwt *bpf_lwt_lwtunnel(struct lwtunnel_state *lwt)
{
    return (struct bpf_lwt *)lwt->data;
}
```

### 17.3 执行路径

三种 LWT BPF 程序的执行时机不同（`net/core/lwt_bpf.c`）：

```
数据包接收路径（LWT_IN）：
    ip_local_deliver() -> dst->lwtstate->orig_input()
    -> bpf_input() [lwt_bpf.c:120]
       run_lwt_bpf(skb, &bpf->in, dst, NO_REDIRECT)
       BPF 返回 BPF_LWT_REROUTE -> 重新路由查找

数据包转发路径（LWT_OUT）：
    ip_forward() -> ip_output() -> dst->lwtstate->orig_output()
    -> bpf_output() [lwt_bpf.c:143]
       run_lwt_bpf(skb, &bpf->out, dst, NO_REDIRECT)
       注意：LWT_OUT 不允许重定向（NO_REDIRECT）

数据包发送路径（LWT_XMIT）：
    dst_output() -> lwtunnel_xmit()
    -> bpf_xmit() [lwt_bpf.c:277]
       run_lwt_bpf(skb, &bpf->xmit, dst, CAN_REDIRECT)
       BPF 可返回 BPF_REDIRECT 并配合 bpf_redirect() 将数据包发到其他接口
```

核心执行函数 `run_lwt_bpf()`（`net/core/lwt_bpf.c` 第 40-87 行）：

```c
static int run_lwt_bpf(struct sk_buff *skb, struct bpf_lwt_prog *lwt,
                       struct dst_entry *dst, bool can_redirect)
{
    // 禁止下半部（BH），保护 per-CPU bpf_redirect_info
    local_bh_disable();
    bpf_net_ctx = bpf_net_ctx_set(&__bpf_net_ctx);
    bpf_compute_data_pointers(skb);
    ret = bpf_prog_run_save_cb(lwt->prog, skb);

    switch (ret) {
    case BPF_OK:
    case BPF_LWT_REROUTE:  // 触发重新路由查找
        break;
    case BPF_REDIRECT:
        if (unlikely(!can_redirect)) {
            // LWT_OUT 不允许重定向
            pr_warn_once("Illegal redirect return code in prog %s\n", ...);
            ret = BPF_OK;
        } else {
            skb_reset_mac_header(skb);
            skb_do_redirect(skb);   // 执行 bpf_redirect() 设置的重定向
            ret = BPF_REDIRECT;
        }
        break;
    case BPF_DROP:
        kfree_skb(skb);
        ret = -EPERM;
        break;
    }
    ...
}
```

### 17.4 LWT BPF 的配置方式

通过 `ip route` 命令配置 BPF LWT（使用 netlink `LWTUNNEL_ENCAP_BPF` 类型）：

```bash
# 为路由条目关联 LWT_XMIT BPF 程序
ip route add 10.0.0.0/24 \
    encap bpf xmit obj encap.o section xmit \
    via 192.168.1.1 dev eth0

# 配置入方向和出方向
ip route add 10.0.0.0/24 \
    encap bpf in obj in.o section in \
               out obj out.o section out \
    dev eth0
```

BPF LWT 程序的上下文是 `struct __sk_buff`，可使用 TC BPF 的大多数 helper（包括 `bpf_skb_adjust_room()`），但有以下限制：
- LWT_IN / LWT_OUT 不能调用 `bpf_redirect()`（NO_REDIRECT 限制）
- LWT_OUT 的返回值 `BPF_LWT_REROUTE` 会触发重新路由查找

### 17.5 LWT_SEG6LOCAL

`BPF_PROG_TYPE_LWT_SEG6LOCAL`（`include/uapi/linux/bpf.h` 第 1080 行）是 LWT 的特殊变体，专门用于 SRv6（Segment Routing over IPv6）的 End 函数处理，允许 BPF 程序实现自定义 SRv6 行为。

---

## 18. BPF 与 conntrack 集成

### 18.1 背景

Netfilter conntrack（连接跟踪）记录了所有经过内核的连接状态（TCP 三元组、UDP 五元组等），是防火墙、NAT 的基础。BPF 程序通过 kfunc（内核函数）直接访问和操作 conntrack 表项，避免了 nftables/iptables 的规则链开销。

BPF conntrack 集成实现在 `net/netfilter/nf_conntrack_bpf.c`，适用于 XDP 和 TC（SCHED_CLS）两种程序类型。

### 18.2 bpf_ct_opts：查找选项

查找 conntrack 表项的选项结构（`net/netfilter/nf_conntrack_bpf.c` 第 54-62 行）：

```c
struct bpf_ct_opts {
    s32 netns_id;     // 网络命名空间 ID（-1 = 当前）
    s32 error;        // 出参：错误码
    u8  l4proto;      // 传输层协议（IPPROTO_TCP / IPPROTO_UDP）
    u8  dir;          // conntrack tuple 方向
    u16 ct_zone_id;   // conntrack zone ID
    u8  ct_zone_dir;  // zone 方向
    u8  reserved[3];  // 保留（必须为 0）
};
```

### 18.3 核心 kfunc 列表

conntrack BPF kfunc 定义在 `net/netfilter/nf_conntrack_bpf.c`，通过 `register_btf_kfunc_id_set()` 注册，分为 XDP 和 TC（skb）两组：

**查找类**：

```c
// XDP 路径查找（第 324-339 行）
__bpf_kfunc struct nf_conn *
bpf_xdp_ct_lookup(struct xdp_md *xdp_ctx,
                  struct bpf_sock_tuple *bpf_tuple, u32 tuple__sz,
                  struct bpf_ct_opts *opts, u32 opts__sz);

// TC/skb 路径查找（第 374-404 行）
__bpf_kfunc struct nf_conn *
bpf_skb_ct_lookup(struct __sk_buff *skb_ctx,
                  struct bpf_sock_tuple *bpf_tuple, u32 tuple__sz,
                  struct bpf_ct_opts *opts, u32 opts__sz);
```

**分配类**（创建新 conntrack 表项）：

```c
// XDP 路径分配（第 291-306 行）
__bpf_kfunc struct nf_conn___init *
bpf_xdp_ct_alloc(struct xdp_md *xdp_ctx, ...);

// TC 路径分配（第 356-371 行）
__bpf_kfunc struct nf_conn___init *
bpf_skb_ct_alloc(struct __sk_buff *skb_ctx, ...);
```

**操作类**：

```c
// 插入分配的表项（第 414-428 行）
__bpf_kfunc struct nf_conn *
bpf_ct_insert_entry(struct nf_conn___init *nfct_i);

// 释放引用（第 440-443 行）
__bpf_kfunc void bpf_ct_release(struct nf_conn *nfct);

// 设置/修改超时（第 455-472 行）
__bpf_kfunc void bpf_ct_set_timeout(struct nf_conn___init *nfct, u32 timeout);
__bpf_kfunc int bpf_ct_change_timeout(struct nf_conn *nfct, u32 timeout);

// 设置/修改状态（第 485-503 行）
__bpf_kfunc int bpf_ct_set_status(const struct nf_conn___init *nfct, u32 status);
__bpf_kfunc int bpf_ct_change_status(struct nf_conn *nfct, u32 status);
```

### 18.4 conntrack 的 BPF 访问控制

BPF 程序对 `struct nf_conn` 的写访问受到严格限制（`net/netfilter/nf_conntrack_bpf.c` 第 235-266 行），只允许修改以下字段：

```c
case offsetof(struct nf_conn, mark):   // 仅允许写 mark 字段
    end = offsetofend(struct nf_conn, mark);
    break;
default:
    bpf_log(log, "no write support to nf_conn at off %d\n", off);
    return -EACCES;
```

其他字段（如 timeout、status）必须通过专用 kfunc 修改。

### 18.5 使用流程示例

```
XDP 程序内：

1. 解析数据包，填充 bpf_sock_tuple
2. nfct = bpf_xdp_ct_lookup(ctx, &tuple, sizeof(tuple.ipv4), &opts, sizeof(opts))
3. if (nfct != NULL) {
       // 读取连接状态（如 timeout、mark）
       // 写入 mark（如打标签）
       nfct->mark = 0x100;
       bpf_ct_release(nfct);  // 必须释放引用！
   }
4. 返回 XDP_PASS / XDP_DROP
```

引用计数管理是关键：`bpf_xdp_ct_lookup()`/`bpf_skb_ct_lookup()` 返回引用，必须通过 `bpf_ct_release()` 释放，否则 BPF verifier 会拒绝加载（检测到未释放的引用）。

### 18.6 与 nf_tables 的性能对比

BPF conntrack kfunc 相比 nf_tables 的优势：
- 跳过 nf_tables 规则链解析（O(n) 规则匹配）
- 直接哈希表查找（O(1) 平均）
- 可与 XDP 结合，在 sk_buff 分配前完成连接判断
- 可读写 conntrack mark（替代 CONNMARK target）

---

## 19. BPF Netfilter：挂载到 netfilter hook

### 19.1 BPF_PROG_TYPE_NETFILTER 概述

`BPF_PROG_TYPE_NETFILTER`（`include/uapi/linux/bpf.h` 枚举值 32）是较新的 BPF 程序类型，允许 BPF 程序作为 netfilter hook 函数注册，代替 iptables/nftables 规则进行数据包过滤。

实现在 `net/netfilter/nf_bpf_link.c` 中，通过 `BPF_LINK_CREATE` API 挂载，与网络命名空间绑定。

### 19.2 执行流程

BPF netfilter 程序的执行入口（`net/netfilter/nf_bpf_link.c` 第 11-21 行）：

```c
static unsigned int nf_hook_run_bpf(void *bpf_prog, struct sk_buff *skb,
                                    const struct nf_hook_state *s)
{
    const struct bpf_prog *prog = bpf_prog;
    struct bpf_nf_ctx ctx = {
        .state = s,    // netfilter hook 状态（协议族、hook 号、网卡等）
        .skb = skb,    // 数据包
    };

    return bpf_prog_run_pin_on_cpu(prog, &ctx);
}
```

BPF 程序的上下文是 `struct bpf_nf_ctx`，可以访问 `nf_hook_state`（包含入/出接口、路由信息等）和原始 `sk_buff`。

### 19.3 bpf_nf_link 生命周期管理

netfilter BPF link 结构体（`net/netfilter/nf_bpf_link.c` 第 23-30 行）：

```c
struct bpf_nf_link {
    struct bpf_link      link;          // 通用 BPF link 头
    struct nf_hook_ops   hook_ops;      // netfilter hook 操作结构
    netns_tracker        ns_tracker;    // 网络命名空间跟踪
    struct net          *net;           // 所属网络命名空间
    u32                  dead;          // 是否已销毁（防双释放）
    const struct nf_defrag_hook *defrag_hook; // IP 分片重组 hook（可选）
};
```

link ops 实现了完整的生命周期管理（第 171-178 行）：

```c
static const struct bpf_link_ops bpf_nf_link_lops = {
    .release = bpf_nf_link_release,    // 注销 nf hook
    .dealloc = bpf_nf_link_dealloc,    // 释放内存
    .detach  = bpf_nf_link_detach,
    .show_fdinfo = bpf_nf_link_show_info,
    .fill_link_info = bpf_nf_link_fill_link_info,
    .update_prog = bpf_nf_link_update, // 不支持热更新（返回 -EOPNOTSUPP）
};
```

### 19.4 hook 注册约束

`bpf_nf_check_pf_and_hooks()`（第 180-210 行）对挂载点有以下约束：

```c
switch (attr->link_create.netfilter.pf) {
case NFPROTO_IPV4:
case NFPROTO_IPV6:
    // 仅支持 IPv4/IPv6
    if (hooknum >= NF_INET_NUMHOOKS)
        return -EPROTO;
    break;
default:
    return -EAFNOSUPPORT;  // 不支持 ARP、bridge 等
}

// 优先级限制：不允许在 conntrack confirm 之后（保证连接状态一致性）
prio = attr->link_create.netfilter.priority;
if (prio == NF_IP_PRI_FIRST)
    return -ERANGE;  // 不允许最高优先级
```

### 19.5 IP 分片重组支持

通过 `BPF_F_NETFILTER_IP_DEFRAG` 标志，BPF netfilter 程序可以请求内核自动进行 IP 分片重组（`bpf_nf_enable_defrag()`），使程序看到完整的未分片数据包：

```c
if (attr->link_create.netfilter.flags & BPF_F_NETFILTER_IP_DEFRAG) {
    ret = bpf_nf_enable_defrag(nf_link);
    // 根据 pf 加载 nf_defrag_ipv4 或 nf_defrag_ipv6 模块
}
```

---

## 20. Cilium 与 Calico 中的 BPF 网络实现原理

### 20.1 Cilium 的 BPF 网络架构

Cilium 是 Kubernetes 最流行的 CNI 插件之一，其核心网络功能完全基于 BPF 实现，不使用 iptables/netfilter（通过 `--kube-proxy-replacement=strict` 完全替代 kube-proxy）。

Cilium 的 BPF 程序挂载点分布：

```
+------------------+
|  Pod (容器)       |
|   eth0 (veth)    |
+------------------+
       |  veth pair
       v
+------------------+      +------------------+
| 宿主机 lxcXXX    |      |  cilium_host      |
| TC ingress BPF   |      |  TC ingress/egress|
| (来自 Pod 的流量) |      |  BPF              |
+------------------+      +------------------+
       |                          |
       v                          |
+------------------+              |
| bpf_redirect_peer|              |
| 重定向到目标 Pod  |              |
+------------------+              |
       |                          |
       +-------+------------------+
               |
       +----------------+
       | 物理网卡 eth0   |
       | XDP 程序        |  <-- Cilium XDP 加速（可选）
       | TC ingress/egress|
       +----------------+
```

Cilium 使用 TC BPF 的核心技术：
- **`bpf_redirect_peer()`**：Pod 间东西向流量直接通过 veth 对端重定向，绕过内核协议栈
- **BPF sockmap**：sidecar 代理场景下的高效流量转发
- **cgroup BPF（`BPF_CGROUP_INET4_CONNECT`）**：透明代理，将 Pod 流量重定向到 Envoy
- **BPF conntrack**：替代 netfilter conntrack，减少内核态锁竞争
- **BPF LB（负载均衡）**：替代 kube-proxy 的 iptables NAT 规则，使用 BPF map 直接实现 Service 的 DSR（Direct Server Return）或 DNAT

### 20.2 Cilium 的 BPF 程序组织

Cilium 的 BPF 程序按对象文件（Object File）组织，主要包括：

| 程序文件 | 类型 | 功能 |
|---------|------|------|
| `bpf_lxc.c` | TC BPF（ingress/egress） | Pod 出入流量处理、策略执行 |
| `bpf_host.c` | TC BPF | 宿主机网卡流量处理 |
| `bpf_overlay.c` | TC BPF | VXLAN/Geneve 隧道流量处理 |
| `bpf_xdp.c` | XDP | 高速数据平面（DSR 负载均衡） |
| `bpf_sock.c` | cgroup BPF（SOCK_ADDR 等） | 服务发现、透明代理 |
| `bpf_sockops.c` | SOCK_OPS | TCP 参数调优、sockmap 填充 |
| `bpf_redir.c` | SK_MSG | Sockmap 消息重定向 |

### 20.3 Cilium Service 负载均衡的 BPF 实现

Cilium 用 BPF map 替代 iptables DNAT 规则实现 Kubernetes Service 负载均衡：

```
BPF map 结构：
+--------------------------------+
| cilium_lb4_services            |  // Service 表：VIP:Port -> {service_id, count}
| cilium_lb4_backends            |  // 后端表：backend_id -> {pod_ip, pod_port}
| cilium_lb4_reverse_nat         |  // 反向 NAT 表（SNAT 后映射）
+--------------------------------+

数据平面流程（TC BPF ingress 上）：

新连接：
    1. 查找 cilium_lb4_services[dst_ip:dst_port]
    2. 随机/一致性哈希选择 backend_id
    3. 查找 cilium_lb4_backends[backend_id] 得到 pod_ip:pod_port
    4. 修改 skb->cb 记录 DNAT 映射
    5. 调用 bpf_fib_lookup() 查找路由
    6. 通过 bpf_redirect_neigh() 发送到目标 Pod

回包（反向 DNAT）：
    1. 查找 cilium_lb4_reverse_nat 还原客户端看到的 Service IP
    2. 修改源地址为 VIP:Port
    3. 正常转发
```

### 20.4 Calico 的 BPF 网络实现

Calico eBPF dataplane（从 v3.13 开始）同样用 BPF 替代 iptables，但实现策略与 Cilium 有所不同：

**Calico 的 BPF 挂载点**：

```
+------------------+
| Pod eth0 (veth)  |
+------------------+
       |
       v
+------------------+
| 宿主机 caliXXX   |  TC BPF（ingress + egress）
| Calico endpoint  |  执行 NetworkPolicy（三层/四层规则）
+------------------+
       |
       v
+------------------+
| 物理网卡          |  TC BPF（用于跨节点流量）
+------------------+
```

**Calico 与 Cilium 的 BPF 实现差异**：

| 特性 | Cilium | Calico eBPF |
|------|--------|------------|
| Service LB | BPF map（cgroup + TC） | TC BPF + conntrack BPF |
| 网络策略 | TC BPF + BPF map 规则 | TC BPF + BPF map 规则 |
| 连接跟踪 | BPF 自实现 conntrack | 内核 netfilter conntrack |
| MTU | 自动处理 | 自动处理 |
| IPv6 | 完整支持 | 部分支持 |
| Wireguard 加密 | 内核 Wireguard | 内核 Wireguard |
| BPF kube-proxy 替代 | 完整（strict 模式） | 完整 |

### 20.5 BPF 在 Service Mesh 中的应用

在 Envoy/Istio 等 Service Mesh 场景中，BPF 可以显著降低 sidecar 代理的性能开销：

**传统 iptables 方案的问题**：
```
Pod 发出数据包
  -> iptables PREROUTING（NAT redirect 到 15001）
  -> Envoy 15001 端口接收
  -> Envoy 处理后向目标发送
  -> iptables OUTPUT（确保非循环）
  -> 目标端点
```
每个数据包经过 iptables 的 O(n) 规则匹配两次。

**BPF + sockmap 方案**：
```
Pod 发出数据包（sendmsg）
  -> BPF SOCK_OPS 回调（连接建立时）
     -> bpf_sock_map_update() 将 socket 加入 sockmap
  -> BPF SK_MSG 程序（每次 sendmsg）
     -> bpf_msg_redirect_map() 直接重定向到 Envoy socket
  -> 数据在内核态直接从 Pod socket 转到 Envoy socket（零拷贝）
```

这是 Cilium Hubble/Istio 等方案实现透明流量劫持的内核原理。

---

## 21. BPF 网络程序的性能优化技术

### 21.1 BPF map 的并发访问优化

BPF 网络程序在高并发场景下频繁访问 map，需要选择合适的并发控制策略：

**每 CPU map（per-CPU）**：

```c
BPF_MAP_TYPE_PERCPU_HASH
BPF_MAP_TYPE_PERCPU_ARRAY
BPF_MAP_TYPE_LRU_PERCPU_HASH
```

每 CPU map 为每个 CPU 维护独立的 map 副本，读写无需任何锁，适合统计计数、流状态记录等场景。

**LRU map**：

```c
BPF_MAP_TYPE_LRU_HASH      // LRU 淘汰的哈希表（全局锁，单链表）
BPF_MAP_TYPE_LRU_PERCPU_HASH // per-CPU LRU（更高并发）
```

**BPF spinlock**：对于无法使用 per-CPU 的场景，可以在 map value 中嵌入 `struct bpf_spin_lock`。

### 21.2 批量操作 API

从 Linux 5.6 开始，BPF map 支持批量操作 API：

```c
// 批量查找（减少系统调用次数）
BPF_MAP_LOOKUP_BATCH
BPF_MAP_LOOKUP_AND_DELETE_BATCH

// 批量更新
BPF_MAP_UPDATE_BATCH

// 批量删除
BPF_MAP_DELETE_BATCH
```

批量 API 对于 conntrack 表定期清理、Service endpoint 批量更新等场景有显著性能提升（可减少 10x 以上的系统调用开销）。

### 21.3 XDP 的零拷贝路径：AF_XDP

AF_XDP socket 配合 BPF XSKMAP，实现用户态到网卡的零拷贝数据收发：

```
         内核空间                    用户空间
+-------------------+         +------------------+
| NIC DMA 写入 UMEM |  <----> | UMEM（共享内存）  |
| XDP BPF 程序       |         | AF_XDP socket    |
| bpf_redirect_map  |         | poll()/recvfrom()|
| (XSKMAP)          |         +------------------+
+-------------------+
         ^
         |  零拷贝（数据不经过内核协议栈）
```

`UMEM`（User Memory）是用户态与内核共享的内存区域，XDP 程序通过 XSKMAP 将数据帧直接映射到 AF_XDP socket，用户态通过 `poll()` + `recvfrom()` 接收，全程无数据拷贝（仅地址传递）。

### 21.4 BPF 尾调用（tail call）优化程序规模

对于复杂的网络策略（如 Cilium 的多条 NetworkPolicy），单个 BPF 程序可能超过指令数限制（BPF_MAXINSNS = 1M 条指令）。BPF 尾调用通过 `bpf_tail_call()` 实现程序链式执行：

```c
// 在 BPF 程序中：
bpf_tail_call(ctx, &policy_prog_array, policy_index);
// 若 policy_prog_array[policy_index] 存在，则跳转执行并不返回
// 若不存在，继续执行当前程序的下一条指令（fallthrough）
```

尾调用栈深度上限是 33 层（`MAX_TAIL_CALL_CNT = 33`），每次尾调用不增加调用栈，实际是 "jump to another program"。

### 21.5 静态 key 与 jump label 优化

如第 5 节所述，cgroup BPF 使用 `DEFINE_STATIC_KEY_ARRAY_FALSE` 控制 hot path 开销：

```c
// 未挂载任何程序时（大多数时候），以下宏展开为单条 NOP
if (cgroup_bpf_enabled(atype))
    run_cgroup_bpf_programs(...)
```

通过 jump label 机制，当没有 cgroup BPF 程序时，条件分支被 JIT 编译为 NOP 指令，热路径开销接近零。只有在首次挂载程序时，内核才通过 stop_machine() 全局修补所有 NOP 为条件跳转。

---

## 22. BPF 程序调试与可观测性

### 22.1 BPF 网络程序的 tracepoint 与 kprobe

内核为 XDP 程序提供了专用 tracepoint：

```
tracepoint:xdp:xdp_exception          // XDP_ABORTED 时触发
tracepoint:xdp:xdp_bulk_tx            // DEVMAP 批量 TX 时触发
tracepoint:xdp:xdp_redirect           // XDP_REDIRECT 时触发
tracepoint:xdp:xdp_redirect_err       // XDP_REDIRECT 失败时触发
tracepoint:xdp:xdp_redirect_map       // bpf_redirect_map 时触发
tracepoint:xdp:xdp_redirect_map_err   // bpf_redirect_map 失败时触发
tracepoint:xdp:xdp_cpumap_enqueue     // CPUMAP enqueue 时触发
tracepoint:xdp:xdp_cpumap_kthread     // CPUMAP kthread 处理时触发
tracepoint:xdp:xdp_devmap_xmit        // DEVMAP 发送时触发
```

TC BPF 的调试可使用：

```
tracepoint:net:net_dev_xmit           // dev_queue_xmit 时
tracepoint:net:net_dev_queue          // skb 入队时
tracepoint:skb:kfree_skb              // skb 被丢弃时（含 drop reason）
```

### 22.2 BPF_PROG_TYPE_SK_LOOKUP 的调试

SK_LOOKUP 程序的执行结果可通过以下方式观测：

```
kprobe:inet_lookup_run_bpf            // SK_LOOKUP 程序触发
fexit:inet_lookup_run_bpf             // 观察返回的 selected_sk
```

### 22.3 bpf_printk 与 trace_pipe

开发阶段可在 BPF 程序中使用 `bpf_printk()` 输出调试信息：

```c
bpf_printk("XDP: packet from %pI4 to %pI4, action=%d\n",
            &iph->saddr, &iph->daddr, action);
```

输出到 `/sys/kernel/debug/tracing/trace_pipe`，通过 `cat` 读取。生产环境应禁用，因为 `bpf_printk` 内部使用 trace ring buffer，有 per-CPU 锁开销。

### 22.4 perf event 与 BPF perf_buffer

网络 BPF 程序通过 `bpf_perf_event_output()` 将事件发送到用户态（per-CPU perf ring buffer）：

```c
// BPF 程序内
struct event {
    u32 src_ip, dst_ip;
    u16 src_port, dst_port;
    u32 action;
};
struct event evt = { ... };
bpf_perf_event_output(ctx, &events_map, BPF_F_CURRENT_CPU,
                       &evt, sizeof(evt));
```

用户态通过 `perf_buffer__poll()` 接收事件，延迟通常在微秒级。

### 22.5 BPF ring buffer（推荐替代 perf_buffer）

`BPF_MAP_TYPE_RINGBUF`（Linux 5.8+）是 perf_buffer 的改进版：

- **全局 ring buffer**：不需要为每个 CPU 分配，减少内存开销
- **多生产者安全**：多 CPU 并发写入无锁（CAS 操作）
- **顺序保证**：消费端看到的事件按提交顺序排列
- **条件输出**：支持 `bpf_ringbuf_reserve()` + `bpf_ringbuf_submit()` 零拷贝写入

```c
// BPF 程序内
struct event *e;
e = bpf_ringbuf_reserve(&ring_events, sizeof(*e), 0);
if (!e) return XDP_PASS;  // 缓冲区满，丢弃事件
e->src_ip = iph->saddr;
e->action = XDP_DROP;
bpf_ringbuf_submit(e, 0);
```

---

## 附录：完整数据流程图

### A.1 东西向流量（容器间通信）完整路径

```
  Pod A (10.0.1.2)                       Pod B (10.0.2.3)
  eth0 veth-端                           eth0 veth-端
       |                                      |
       |  sendmsg()                           |  recvmsg()
       |                                      |
  [TCP 层]                                [TCP 层]
       |                                      |
  [sk_msg BPF]                          [sk_skb BPF]
  (msg_parser)                          (stream_verdict)
       |  bpf_msg_redirect_map()              |
       |  sk_redir = Pod_B_sock              |
       |                                      |
  [sockmap]  ----  ingress redirect  ---> [ingress_msg queue]
                                              |
                                              |  sk_psock_dequeue_msg()
                                              |
                                         用户态 recv()

------- 或通过 TC BPF 路径（无 sockmap）-------

  Pod A 发出 IP 数据包
       |
       |  veth pair（宿主机侧 lxcXXX）
       v
  [TC ingress BPF on lxcXXX]
       | bpf_redirect_peer(Pod_B_ifindex, 0)
       |
       v  直接注入到 Pod B 的 veth ingress
  [TC ingress BPF on Pod_B_veth]
       |  （策略检查）
       v
  Pod B eth0 协议栈
```

### A.2 南北向流量（Service 访问）路径

```
  外部客户端 -> NodePort (eth0:30080)
       |
       v
  [XDP 程序 on eth0]（若启用 XDP 加速）
  或
  [TC ingress BPF on eth0]
       | 查 cilium_lb4_services[30080]
       | 选择后端 Pod B (10.0.2.3:8080)
       | bpf_fib_lookup() 查路由
       v
  [bpf_redirect_neigh(veth_B_ifindex, ...)]
       | 填充目标 MAC，直接发到 Pod B
       v
  [TC ingress on lxcXXX]
       | 策略检查
       v
  Pod B eth0
```

---

*由 Claude Code 分析生成*

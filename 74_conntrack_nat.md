# Linux 内核 Netfilter Conntrack 与 NAT 深度分析

## 目录

1. [概述与架构](#1-概述与架构)
2. [核心数据结构：nf_conn](#2-核心数据结构nf_conn)
3. [nf_conntrack_tuple：五元组设计](#3-nf_conntrack_tuple五元组设计)
4. [哈希表：nf_conntrack_hash](#4-哈希表nf_conntrack_hash)
5. [连接状态与生命周期](#5-连接状态与生命周期)
6. [nf_conntrack_l4proto：协议处理接口](#6-nf_conntrack_l4proto协议处理接口)
7. [TCP 连接状态机](#7-tcp-连接状态机)
8. [连接跟踪 Extensions 扩展机制](#8-连接跟踪-extensions-扩展机制)
9. [Helper（ALG）应用层网关](#9-helperalg应用层网关)
10. [Expectations：关联连接预期](#10-expectations关联连接预期)
11. [NAT 核心机制](#11-nat-核心机制)
12. [ct offload：nf_flow_table 卸载加速](#12-ct-offloadnf_flow_table-卸载加速)
13. [/proc/net/nf_conntrack 与 conntrack 工具](#13-procnetnf_conntrack-与-conntrack-工具)
14. [连接跟踪生命周期完整流程](#14-连接跟踪生命周期完整流程)
15. [锁机制与并发设计](#15-锁机制与并发设计)
16. [性能优化与调优](#16-性能优化与调优)

---

## 1. 概述与架构

Linux Netfilter Conntrack（连接跟踪）子系统是网络地址转换（NAT）、状态防火墙、流量计量等高级网络功能的基础。它通过跟踪经过系统的每一条网络连接的状态，使内核能够将属于同一连接的数据包关联起来并进行一致的处理。

Conntrack 最初由 Paul Rusty Russell 于 1999–2001 年开发，后由 Netfilter Core Team 持续维护演进。其源码核心文件是：

- `net/netfilter/nf_conntrack_core.c`：连接跟踪核心实现（哈希表管理、确认、GC 等）
- `include/net/netfilter/nf_conntrack.h`：核心数据结构定义
- `include/net/netfilter/nf_conntrack_tuple.h`：五元组结构
- `net/netfilter/nf_conntrack_proto_tcp.c`：TCP 协议状态机
- `net/netfilter/nf_nat_core.c`：NAT 核心逻辑
- `net/netfilter/nf_conntrack_ftp.c`：FTP ALG helper

### 整体架构图

```
  网卡 (RX)
     |
     v
+--------------------+
|   NF_INET_PRE_ROUTING hook      |
|   (PREROUTING)     |
|   - DNAT 发生此处   |
+--------------------+
     |
     v
+--------------------+
|   路由决策          |
+--------------------+
    /          \
   /            \
本地进程       转发路径
   |               |
   v               v
NF_INET_LOCAL_IN   NF_INET_FORWARD
   |               |
   v               v
本地接收        NF_INET_POST_ROUTING
               |
               v
+--------------------+
|   NF_INET_POST_ROUTING hook     |
|   (POSTROUTING)    |
|   - SNAT/MASQ 此处 |
+--------------------+
     |
     v
  网卡 (TX)

每个 hook 点的 conntrack 处理流程：
  skb 到达
     |
     v
  nf_ct_get(skb)  -- 从 skb->_nfct 取已关联的 ct
     |
     +--> 无 ct --> 查哈希表 --> 找到 --> 关联 ESTABLISHED/RELATED
     |                   |
     |                   +-- 未找到 --> 分配新 nf_conn --> IP_CT_NEW
     |
     +--> 有 ct --> 直接处理
```

### Conntrack 与 NAT 的关系

```
+------------------------------------------+
|              nf_conn                     |
|  tuplehash[ORIGINAL] <-- 客户端原始tuple  |
|  tuplehash[REPLY]    <-- 服务端回复tuple  |
|  status              <-- IPS_* 位集合     |
|  proto.tcp           <-- 协议私有状态      |
|  ext                 <-- 可选扩展（NAT等） |
+------------------------------------------+

NAT 修改 reply tuple，使连接跟踪能识别回包：
  SNAT: src IP:port 改写 --> reply tuple 的 dst 变化
  DNAT: dst IP:port 改写 --> reply tuple 的 src 变化
```

---

## 2. 核心数据结构：nf_conn

`struct nf_conn` 是 conntrack 系统的核心数据结构，每个被跟踪的连接对应一个实例。定义于 `include/net/netfilter/nf_conntrack.h` 第 74–125 行：

```c
struct nf_conn {
    /* 引用计数：哈希表引用 +1，每个 skb +1，master 引用 +1
     * 通过 skb->_nfct 与 nf_conntrack_get()/nf_conntrack_put() 管理
     */
    struct nf_conntrack ct_general;   /* 包含 refcount_t use */

    spinlock_t  lock;                 /* 保护 proto 私有数据修改 */
    u32 timeout;                      /* jiffies32，过期时间戳 */

#ifdef CONFIG_NF_CONNTRACK_ZONES
    struct nf_conntrack_zone zone;    /* 连接跟踪分区 */
#endif

    /* 双向 tuple 哈希节点：[0]=ORIGINAL 方向，[1]=REPLY 方向 */
    struct nf_conntrack_tuple_hash tuplehash[IP_CT_DIR_MAX];

    unsigned long status;             /* IPS_* 状态位集合 */

    possible_net_t ct_net;            /* 所属网络命名空间 */

#if IS_ENABLED(CONFIG_NF_NAT)
    struct hlist_node nat_bysource;   /* NAT bysource 哈希链节点 */
#endif

    struct { } __nfct_init_offset;    /* memset 初始化边界标记 */

    /* 若本连接由 expectation 触发，master 指向主连接 */
    struct nf_conn *master;

#if defined(CONFIG_NF_CONNTRACK_MARK)
    u_int32_t mark;                   /* connmark 标记 */
#endif

#ifdef CONFIG_NF_CONNTRACK_SECMARK
    u_int32_t secmark;                /* SELinux 安全标记 */
#endif

    struct nf_ct_ext *ext;            /* 可选扩展区（helper/NAT/acct/tstamp 等） */

    /* 协议私有数据，必须是最后一个成员 */
    union nf_conntrack_proto proto;
};
```

**各字段详解：**

| 字段 | 说明 | 所在文件/行号 |
|------|------|---------------|
| `ct_general` | 封装 `refcount_t use`，连接引用计数基础 | `nf_conntrack_common.h:27` |
| `lock` | spinlock，保护 `proto` 内协议状态的并发修改 | `nf_conntrack.h:87` |
| `timeout` | u32 jiffies 时间戳，`nf_ct_expires()` 计算剩余存活时间 | `nf_conntrack.h:89` |
| `tuplehash[2]` | 双向 tuple+哈希链节点，索引 0=原始方向，1=回复方向 | `nf_conntrack.h:96` |
| `status` | `unsigned long` 位图，存储 `IPS_*` 标志 | `nf_conntrack.h:99` |
| `ct_net` | 网络命名空间引用，通过 `nf_ct_net()` 访问 | `nf_conntrack.h:101` |
| `nat_bysource` | SNAT 场景下，按源地址散列到 `nf_nat_bysource[]` | `nf_conntrack.h:104` |
| `master` | RELATED 连接指向触发它的 master 连接 | `nf_conntrack.h:110` |
| `ext` | 指向动态分配的扩展区，NAT/helper/acct 等 | `nf_conntrack.h:121` |
| `proto` | `union nf_conntrack_proto`，TCP/UDP/SCTP/GRE 各自私有状态 | `nf_conntrack.h:124` |

### nf_conntrack 引用计数管理

`struct nf_conntrack`（`nf_conntrack_common.h:27`）只包含 `refcount_t use`，是 `nf_conn.ct_general` 的类型。引用管理函数：

```c
// 获取引用（include/net/netfilter/nf_conntrack.h:182-186）
static inline void nf_ct_put(struct nf_conn *ct)
{
    if (ct && refcount_dec_and_test(&ct->ct_general.use))
        nf_ct_destroy(&ct->ct_general);
}

// 从 skb 获取 ct，不增加引用计数（nf_conntrack.h:168-175）
static inline struct nf_conn *
nf_ct_get(const struct sk_buff *skb, enum ip_conntrack_info *ctinfo)
{
    unsigned long nfct = skb_get_nfct(skb);
    *ctinfo = nfct & NFCT_INFOMASK;      // 低 3 位存 ctinfo
    return (struct nf_conn *)(nfct & NFCT_PTRMASK);  // 高位存指针
}
```

注意 `skb->_nfct` 的编码方式：低 3 位（`NFCT_INFOMASK = 7UL`）存储 `ip_conntrack_info` 枚举值，高位存储对齐的 `nf_conn` 指针。这利用了指针对齐特性，无需额外内存。

### 超时机制

```c
// nf_conntrack.h:293-298
static inline unsigned long nf_ct_expires(const struct nf_conn *ct)
{
    s32 timeout = READ_ONCE(ct->timeout) - nfct_time_stamp;
    return max(timeout, 0);
}

#define nfct_time_stamp ((u32)(jiffies))
```

`timeout` 存储的是绝对过期时刻（jiffies32），通过与当前 `jiffies` 相减得到剩余时间。使用有符号 s32 比较自然处理了 jiffies 回绕问题。

---

## 3. nf_conntrack_tuple：五元组设计

`struct nf_conntrack_tuple` 定义于 `include/net/netfilter/nf_conntrack_tuple.h` 第 37–76 行，是连接唯一标识的核心。

```c
struct nf_conntrack_tuple {
    struct nf_conntrack_man src;    /* 可操作部分（NAT 可修改） */

    struct {
        union nf_inet_addr u3;      /* 目标 IP（IPv4/IPv6） */
        union {
            __be16 all;             /* 通用端口访问 */
            struct { __be16 port; } tcp;
            struct { __be16 port; } udp;
            struct { u_int8_t type, code; } icmp;
            struct { __be16 port; } dccp;
            struct { __be16 port; } sctp;
            struct { __be16 key;  } gre;
        } u;
        u_int8_t protonum;          /* 传输层协议号 */
        struct { } __nfct_hash_offsetend;  /* 哈希计算终止标记 */
        u_int8_t dir;               /* IP_CT_DIR_ORIGINAL/REPLY */
    } dst;
};

/* 可操作部分：NAT 可以修改这部分 */
struct nf_conntrack_man {
    union nf_inet_addr u3;          /* 源 IP（IPv4/IPv6） */
    union nf_conntrack_man_proto u; /* 源端口/ICMP ID */
    u_int16_t l3num;                /* 地址族（AF_INET/AF_INET6） */
};
```

**五元组的完整信息：**

```
nf_conntrack_tuple 包含：
  src.l3num        --> 地址族（AF_INET = IPv4）
  src.u3.ip        --> 源 IP 地址
  src.u.tcp.port   --> 源端口
  dst.u3.ip        --> 目标 IP 地址
  dst.u.tcp.port   --> 目标端口
  dst.protonum     --> 协议号（IPPROTO_TCP = 6）

合起来就是"五元组"：(src_ip, src_port, dst_ip, dst_port, proto)
```

### 双向 Tuple 设计

每个 `nf_conn` 保存两个方向的 tuple：

```
ORIGINAL 方向（客户端 -> 服务端）：
  src: 192.168.1.10:1234 --> dst: 1.2.3.4:80  proto: TCP

REPLY 方向（服务端 -> 客户端，逻辑上的反向）：
  src: 1.2.3.4:80        --> dst: 192.168.1.10:1234  proto: TCP
```

**引入 NAT 后**，REPLY tuple 被修改以反映地址转换：

```
SNAT 场景（内网 192.168.x.x 访问外网，NAT 路由器出口 IP=203.0.113.1）：
  ORIGINAL: 192.168.1.10:1234 --> 1.2.3.4:80  (TCP)
  REPLY:    1.2.3.4:80        --> 203.0.113.1:1234  (TCP)
  注意：REPLY 的 dst 被改为 NAT 公网 IP，这样回包能被正确识别
```

### tuple 哈希节点

`struct nf_conntrack_tuple_hash`（`nf_conntrack_tuple.h:122-125`）包含哈希链表节点和 tuple 本身：

```c
struct nf_conntrack_tuple_hash {
    struct hlist_nulls_node hnnode;   /* 哈希链表节点（RCU nulls 链表） */
    struct nf_conntrack_tuple tuple;  /* 内嵌的 tuple 数据 */
};
```

通过 `nf_ct_tuplehash_to_ctrack()` 宏可以从 `tuplehash` 反向获取 `nf_conn`：

```c
// nf_conntrack.h:133-138
static inline struct nf_conn *
nf_ct_tuplehash_to_ctrack(const struct nf_conntrack_tuple_hash *hash)
{
    return container_of(hash, struct nf_conn,
                        tuplehash[hash->tuple.dst.dir]);
}
```

### tuple 反转（invert）

`nf_ct_invert_tuple()` 在 `nf_conntrack_core.c:431-468` 实现，将 ORIGINAL tuple 转换为逻辑上的 REPLY tuple：

- IPv4/IPv6：交换 src 和 dst IP 地址
- TCP/UDP：src port 与 dst port 互换
- ICMP：type/code 特殊映射（Echo Request -> Echo Reply）
- `dir` 字段取反：`IP_CT_DIR_ORIGINAL` 变为 `IP_CT_DIR_REPLY`

### 哈希计算

连接跟踪使用 SipHash 计算 tuple 哈希，增强了抗碰撞性（`nf_conntrack_core.c:210-226`）：

```c
static u32 hash_conntrack_raw(const struct nf_conntrack_tuple *tuple,
                              unsigned int zoneid,
                              const struct net *net)
{
    siphash_key_t key;
    get_random_once(&nf_conntrack_hash_rnd, sizeof(nf_conntrack_hash_rnd));
    key = nf_conntrack_hash_rnd;
    key.key[0] ^= zoneid;
    key.key[1] ^= net_hash_mix(net);   /* 混入网络命名空间 */

    /* 只对 tuple 中到 __nfct_hash_offsetend 的部分计算，dir 字段不参与哈希 */
    return siphash((void *)tuple,
                   offsetofend(struct nf_conntrack_tuple, dst.__nfct_hash_offsetend),
                   &key);
}
```

重要细节：`dir` 字段位于 `__nfct_hash_offsetend` **之后**，因此不参与哈希计算。这使得同一连接的 ORIGINAL tuple 和 REPLY tuple（互为反向）可能哈希到不同的桶，各自独立存入哈希表。

---

## 4. 哈希表：nf_conntrack_hash

### 全局哈希表

连接跟踪表是一个全局的 `hlist_nulls_head` 数组，声明于 `include/net/netfilter/nf_conntrack.h:330`：

```c
extern struct hlist_nulls_head *nf_conntrack_hash;
extern unsigned int nf_conntrack_htable_size;
extern seqcount_spinlock_t nf_conntrack_generation;
extern unsigned int nf_conntrack_max;
```

实例化于 `net/netfilter/nf_conntrack_core.c:63`：

```c
struct hlist_nulls_head *nf_conntrack_hash __read_mostly;
```

每个 `nf_conn` 的两个方向（ORIGINAL 和 REPLY）分别以自己的 tuple 哈希后插入不同的桶，也就是说每个连接在哈希表中占据 **两个** 节点位置。

### 桶锁设计（CONNTRACK_LOCKS）

为了避免单一全局锁成为瓶颈，连接跟踪使用 `CONNTRACK_LOCKS` 个 spinlock 分段保护哈希桶，定义于 `nf_conntrack_core.c:57`：

```c
__cacheline_aligned_in_smp spinlock_t nf_conntrack_locks[CONNTRACK_LOCKS];
```

各锁 cache-line 对齐，防止伪共享。桶与锁的映射关系：

```c
// hash % CONNTRACK_LOCKS 得到锁的索引
// nf_conntrack_lock() 使用 spinlock，nf_conntrack_all_lock() 全局锁定
```

**双桶锁定（Double Lock）**：插入/删除需要同时锁定 ORIGINAL 和 REPLY 两个桶：

```c
// nf_conntrack_core.c:139-158
static bool nf_conntrack_double_lock(unsigned int h1, unsigned int h2,
                                     unsigned int sequence)
{
    h1 %= CONNTRACK_LOCKS;
    h2 %= CONNTRACK_LOCKS;
    if (h1 <= h2) {
        nf_conntrack_lock(&nf_conntrack_locks[h1]);
        if (h1 != h2)
            spin_lock_nested(&nf_conntrack_locks[h2], SINGLE_DEPTH_NESTING);
    } else {
        nf_conntrack_lock(&nf_conntrack_locks[h2]);
        spin_lock_nested(&nf_conntrack_locks[h1], SINGLE_DEPTH_NESTING);
    }
    /* 检测哈希表大小是否在持锁期间改变 */
    if (read_seqcount_retry(&nf_conntrack_generation, sequence)) {
        nf_conntrack_double_unlock(h1, h2);
        return true;  /* 需要重新计算哈希 */
    }
    return false;
}
```

**始终按锁索引升序加锁**，防止死锁。

### 哈希表 resize 保护

`nf_conntrack_generation` 是 `seqcount_spinlock_t`，在 resize 时递增。查找路径在无锁（RCU read lock）状态下读取，通过 seqcount 检测是否需要重试：

```c
// nf_conntrack.h:336-350
static inline void
nf_conntrack_get_ht(struct hlist_nulls_head **hash, unsigned int *hsize)
{
    struct hlist_nulls_head *hptr;
    unsigned int sequence, hsz;

    do {
        sequence = read_seqcount_begin(&nf_conntrack_generation);
        hsz = nf_conntrack_htable_size;
        hptr = nf_conntrack_hash;
    } while (read_seqcount_retry(&nf_conntrack_generation, sequence));

    *hash = hptr;
    *hsize = hsz;
}
```

### 查找流程

`____nf_conntrack_find()` 是底层查找函数（`nf_conntrack_core.c:734-770`），使用 RCU 无锁读：

```c
hlist_nulls_for_each_entry_rcu(h, n, &ct_hash[bucket], hnnode) {
    ct = nf_ct_tuplehash_to_ctrack(h);
    if (nf_ct_is_expired(ct)) {
        nf_ct_gc_expired(ct);    /* 惰性 GC */
        continue;
    }
    if (nf_ct_key_equal(h, tuple, zone, net))
        return h;
}
/* nulls 值检查：防止节点移动导致遗漏 */
if (get_nulls_value(n) != bucket) {
    goto begin;  /* restart */
}
```

**hlist_nulls**：链表末尾节点的值编码了桶编号，可以检测链表尾节点是否来自正确的桶，解决 SLAB_TYPESAFE_BY_RCU 带来的 ABA 问题。

### 插入与确认（Confirm）

新连接首包时分配 `nf_conn`，但此时是"未确认"状态，不在哈希表中。当包离开 Netfilter 钩子时，由 `__nf_conntrack_confirm()`（`nf_conntrack_core.c:1201`）正式插入哈希表：

```c
// nf_conntrack_core.c:1297-1320（简化）
/* timeout 从 confirm 时刻开始计算，避免创建到确认之间的延迟影响 */
WRITE_ONCE(ct->timeout, nf_ct_reset_timeout(...));
smp_wmb();
refcount_set(&ct->ct_general.use, 2);
__nf_conntrack_hash_insert(ct, hash, reply_hash);
set_bit(IPS_CONFIRMED_BIT, &ct->status);
```

`__nf_conntrack_hash_insert()` 将两个 `tuplehash` 节点分别加入对应桶的头部（RCU 安全）：

```c
// nf_conntrack_core.c:829-837
static void __nf_conntrack_hash_insert(struct nf_conn *ct,
                                       unsigned int hash,
                                       unsigned int reply_hash)
{
    hlist_nulls_add_head_rcu(&ct->tuplehash[IP_CT_DIR_ORIGINAL].hnnode,
                             &nf_conntrack_hash[hash]);
    hlist_nulls_add_head_rcu(&ct->tuplehash[IP_CT_DIR_REPLY].hnnode,
                             &nf_conntrack_hash[reply_hash]);
}
```

---

## 5. 连接状态与生命周期

### ip_conntrack_info（ctinfo）

`ctinfo` 是挂在 `skb->_nfct` 低 3 位中的枚举值，定义于 `include/uapi/linux/netfilter/nf_conntrack_common.h:7`：

```c
enum ip_conntrack_info {
    IP_CT_ESTABLISHED,          /* 0: 已建立连接的包（原始方向） */
    IP_CT_RELATED,              /* 1: 关联连接（如 ICMP 错误、FTP 数据） */
    IP_CT_NEW,                  /* 2: 新连接的第一包 */
    IP_CT_IS_REPLY = 3,         /* 回复方向偏移量 */
    IP_CT_ESTABLISHED_REPLY,    /* 3: 已建立连接（回复方向） */
    IP_CT_RELATED_REPLY,        /* 4: 关联连接（回复方向） */
    IP_CT_UNTRACKED = 7,        /* 内核专用：未跟踪包 */
};
```

这些值作为过滤规则中 `-m state --state` 对应的内核枚举：
- `NEW`：连接未见双向流量，仅见单向包
- `ESTABLISHED`：已见双向流量
- `RELATED`：由 helper/expectation 创建的关联连接
- `INVALID`：不匹配任何已知连接状态

### ip_conntrack_status（IPS_* 位图）

`nf_conn.status` 是 `unsigned long` 位图，定义于 `include/uapi/linux/netfilter/nf_conntrack_common.h:42-130`：

```c
enum ip_conntrack_status {
    IPS_EXPECTED_BIT = 0,      /* 由 expectation 期待的连接 */
    IPS_SEEN_REPLY_BIT = 1,    /* 已看到双向流量 */
    IPS_ASSURED_BIT = 2,       /* 不应被提前 GC（TCP ESTABLISHED） */
    IPS_CONFIRMED_BIT = 3,     /* 已插入哈希表 */
    IPS_SRC_NAT_BIT = 4,       /* 需要源地址 NAT */
    IPS_DST_NAT_BIT = 5,       /* 需要目的地址 NAT */
    IPS_SEQ_ADJUST_BIT = 6,    /* 需要 TCP 序号调整（FTP NAT） */
    IPS_SRC_NAT_DONE_BIT = 7,  /* SRC NAT 已初始化 */
    IPS_DST_NAT_DONE_BIT = 8,  /* DST NAT 已初始化 */
    IPS_DYING_BIT = 9,         /* 正在删除，已从链表移除 */
    IPS_FIXED_TIMEOUT_BIT = 10,/* 超时不可被修改 */
    IPS_TEMPLATE_BIT = 11,     /* conntrack 模板（用于 nftables） */
    IPS_OFFLOAD_BIT = 14,      /* 已卸载到软件 flow table */
    IPS_HW_OFFLOAD_BIT = 15,   /* 已卸载到硬件 */
};
```

### 连接状态转换图

```
包到来
  |
  v
  nf_conntrack_in()
  |
  +---> 查哈希表
  |       |
  |       +--> 未找到 --> nf_conntrack_alloc() --> IP_CT_NEW
  |       |                                         status = 0
  |       |
  |       +--> 找到 ORIGINAL dir --> IP_CT_ESTABLISHED 或 IP_CT_NEW
  |       |
  |       +--> 找到 REPLY dir   --> IP_CT_ESTABLISHED_REPLY
  |                                 status |= IPS_SEEN_REPLY
  |
  v
  __nf_conntrack_confirm()  [包离开钩子时]
  |
  +--> 插入哈希表
  +--> status |= IPS_CONFIRMED
  +--> 设置 timeout

之后：
  TCP ESTABLISHED + IPS_SEEN_REPLY --> status |= IPS_ASSURED
  IPS_ASSURED 连接不会被 early_drop GC 回收

删除：
  nf_ct_delete() --> status |= IPS_DYING --> 从哈希表移除 --> nf_ct_put()
```

### GC 垃圾回收机制

连接跟踪使用延迟工作队列 `conntrack_gc_work`（`nf_conntrack_core.c:66-74`）进行垃圾回收：

```c
struct conntrack_gc_work {
    struct delayed_work dwork;
    u32  next_bucket;     /* 下次 GC 从哪个桶开始 */
    u32  avg_timeout;     /* 平均超时时间，用于自适应 GC 间隔 */
    u32  count;           /* 本轮扫描的连接数 */
    u32  start_time;      /* 本轮 GC 开始时间 */
    bool exiting;
    bool early_drop;      /* 是否处于压力下的提前回收模式 */
};
```

GC 间隔在 `GC_SCAN_INTERVAL_MIN`（1s）和 `GC_SCAN_INTERVAL_MAX`（60s）之间自适应调整。每轮最多运行 `GC_SCAN_MAX_DURATION`（10ms）。

---

## 6. nf_conntrack_l4proto：协议处理接口

`struct nf_conntrack_l4proto` 定义于 `include/net/netfilter/nf_conntrack_l4proto.h:20-62`，是连接跟踪协议插件的接口：

```c
struct nf_conntrack_l4proto {
    u_int8_t l4proto;           /* 协议号 IPPROTO_* */

    bool allow_clash;           /* 是否允许插入时的哈希冲突（UDP） */

    u16 nlattr_size;            /* protoinfo netlink 属性大小 */

    /* GC 工作队列中，当哈希表满时是否可以提前回收 */
    bool (*can_early_drop)(const struct nf_conn *ct);

    /* netlink 序列化/反序列化 */
    int (*to_nlattr)(struct sk_buff *skb, struct nlattr *nla,
                     struct nf_conn *ct, bool destroy);
    int (*from_nlattr)(struct nlattr *tb[], struct nf_conn *ct);

    int (*tuple_to_nlattr)(struct sk_buff *skb,
                           const struct nf_conntrack_tuple *t);
    unsigned int (*nlattr_tuple_size)(void);
    int (*nlattr_to_tuple)(struct nlattr *tb[],
                           struct nf_conntrack_tuple *t,
                           u_int32_t flags);
    const struct nla_policy *nla_policy;

    /* conntrack timeout 相关（ctnl_timeout） */
    struct { ... } ctnl_timeout;

#ifdef CONFIG_NF_CONNTRACK_PROCFS
    void (*print_conntrack)(struct seq_file *s, struct nf_conn *);
#endif
};
```

**已注册的 L4 协议处理器：**

| 协议 | 处理函数 | 特点 |
|------|----------|------|
| TCP | `nf_conntrack_tcp_packet()` | 完整状态机，10 种 TCP 状态 |
| UDP | `nf_conntrack_udp_packet()` | 基于计时器，`allow_clash = true` |
| ICMP | `nf_conntrack_icmp_packet()` | Echo type/code 双向关联 |
| ICMPv6 | `nf_conntrack_icmpv6_packet()` | 类似 ICMP |
| SCTP | `nf_conntrack_sctp_packet()` | 多路径支持 |
| GRE | `nf_conntrack_gre_packet()` | PPTP 支持 |

协议查找通过 `nf_ct_l4proto_find(u8 l4proto)` 完成，每个协议在数组中占一个槽（`MAX_NF_CT_PROTO = IPPROTO_UDPLITE`）。

---

## 7. TCP 连接状态机

TCP 状态机是连接跟踪中最复杂的部分，实现于 `net/netfilter/nf_conntrack_proto_tcp.c`。

### TCP Conntrack 内部状态

定义于 `include/linux/netfilter/nf_conntrack_tcp.h`（在 `nf_conntrack_proto_tcp.c:37-48` 中可见状态名称）：

```c
static const char *const tcp_conntrack_names[] = {
    "NONE",       /* 初始状态 */
    "SYN_SENT",   /* 仅见 SYN 包 */
    "SYN_RECV",   /* 见到 SYN-ACK */
    "ESTABLISHED",/* 连接建立 */
    "FIN_WAIT",   /* 已见 FIN */
    "CLOSE_WAIT", /* 已见 FIN 的 ACK */
    "LAST_ACK",   /* 双向 FIN，等待最后 ACK */
    "TIME_WAIT",  /* 最后 ACK 已见 */
    "CLOSE",      /* RST 关闭 */
    "SYN_SENT2",  /* 同时打开 */
};
```

注意：这些是连接跟踪内部状态，并非 TCP RFC793 中的状态，区别在于连接跟踪是"中间人"视角。

### TCP 超时配置

`net/netfilter/nf_conntrack_proto_tcp.c:61-76`：

```c
static const unsigned int tcp_timeouts[TCP_CONNTRACK_TIMEOUT_MAX] = {
    [TCP_CONNTRACK_SYN_SENT]    = 2 MINS,
    [TCP_CONNTRACK_SYN_RECV]    = 60 SECS,
    [TCP_CONNTRACK_ESTABLISHED] = 5 DAYS,   /* 432000 秒 */
    [TCP_CONNTRACK_FIN_WAIT]    = 2 MINS,
    [TCP_CONNTRACK_CLOSE_WAIT]  = 60 SECS,
    [TCP_CONNTRACK_LAST_ACK]    = 30 SECS,
    [TCP_CONNTRACK_TIME_WAIT]   = 2 MINS,
    [TCP_CONNTRACK_CLOSE]       = 10 SECS,
    [TCP_CONNTRACK_SYN_SENT2]   = 2 MINS,
    [TCP_CONNTRACK_RETRANS]     = 5 MINS,
    [TCP_CONNTRACK_UNACK]       = 5 MINS,
};
```

### TCP 状态转移表（tcp_conntracks）

状态转移表定义于 `nf_conntrack_proto_tcp.c:134-262`，是一个二维数组：`[方向][TCP标志][当前状态] = 新状态`：

```c
static const u8 tcp_conntracks[2][6][TCP_CONNTRACK_MAX] = {
    {
/* ORIGINAL 方向 */
/*           sNO  sSS  sSR  sES  sFW  sCW  sLA  sTW  sCL  sS2 */
/*syn*/    { sSS, sSS, sIG, sIG, sIG, sIG, sIG, sSS, sSS, sS2 },
/*synack*/ { sIV, sIV, sSR, sIV, sIV, sIV, sIV, sIV, sIV, sSR },
/*fin*/    { sIV, sIV, sFW, sFW, sLA, sLA, sLA, sTW, sCL, sIV },
/*ack*/    { sES, sIV, sES, sES, sCW, sCW, sTW, sTW, sCL, sIV },
/*rst*/    { sIV, sCL, sCL, sCL, sCL, sCL, sCL, sCL, sCL, sCL },
/*none*/   { sIV, sIV, sIV, sIV, sIV, sIV, sIV, sIV, sIV, sIV }
    },
    {
/* REPLY 方向 */
/*           sNO  sSS  sSR  sES  sFW  sCW  sLA  sTW  sCL  sS2 */
/*syn*/    { sIV, sS2, sIV, sIV, sIV, sIV, sIV, sSS, sIV, sS2 },
/*synack*/ { sIV, sSR, sIG, sIG, sIG, sIG, sIG, sIG, sIG, sSR },
/*fin*/    { sIV, sIV, sFW, sFW, sLA, sLA, sLA, sTW, sCL, sIV },
/*ack*/    { sIV, sIG, sSR, sES, sCW, sCW, sTW, sTW, sCL, sIG },
/*rst*/    { sIV, sCL, sCL, sCL, sCL, sCL, sCL, sCL, sCL, sCL },
/*none*/   { sIV, sIV, sIV, sIV, sIV, sIV, sIV, sIV, sIV, sIV }
    }
};
```

**状态缩写：**

| 缩写 | 含义 |
|------|------|
| sNO | NONE（初始） |
| sSS | SYN_SENT |
| sSR | SYN_RECV |
| sES | ESTABLISHED |
| sFW | FIN_WAIT |
| sCW | CLOSE_WAIT |
| sLA | LAST_ACK |
| sTW | TIME_WAIT |
| sCL | CLOSE |
| sS2 | SYN_SENT2（同时打开） |
| sIV | INVALID（无效，触发 DROP） |
| sIG | IGNORE（忽略，不改变状态） |

### 典型 TCP 握手状态转移

```
客户端              连接跟踪              服务端
   |                    |                    |
   |---SYN------------>|  ORIGINAL/syn       |
   |              sNO->sSS                   |
   |                    |--SYN------------>  |
   |                    |                    |
   |<--SYN-ACK----------|  REPLY/synack      |
   |              sSS->sSR                   |
   |                    |                    |
   |---ACK------------>|  ORIGINAL/ack       |
   |              sSR->sES  (ESTABLISHED!)   |
   |                    |                    |
   ... 数据传输 ...
   |---FIN------------>|  ORIGINAL/fin       |
   |              sES->sFW                   |
   |<--ACK-------------|  REPLY/ack          |
   |              sFW->sCW                   |
   |<--FIN-------------|  REPLY/fin          |
   |              sCW->sLA                   |
   |---ACK------------>|  ORIGINAL/ack       |
   |              sLA->sTW (TIME_WAIT)       |
```

### TCP 序号跟踪

连接跟踪维护每个方向的 TCP 窗口状态（`struct ip_ct_tcp_state`），用于合法性检查：

```
td_end    = max(seq + len) 已发送的最大字节
td_maxend = max(sack + max(win, 1)) 回包中见到的最大期望值
td_maxwin = max(max(win, 1)) + (sack - ack) 发送方通告的最大窗口
```

合法性检查规则（`nf_conntrack_proto_tcp.c:300-311`）：
- `seq <= sender.td_maxend`：不超出接收方窗口上界
- `seq + len >= sender.td_end - receiver.td_maxwin`：不低于接收方窗口下界
- `sack <= receiver.td_end`：ACK 不超出对方已发送数据
- `sack >= receiver.td_end - MAXACKWINDOW`：ACK 不低于合理下界

---

## 8. 连接跟踪 Extensions 扩展机制

连接跟踪使用灵活的扩展机制，避免为每个可选特性都在 `nf_conn` 中占用空间。扩展区通过 `nf_conn.ext` 指针访问，定义于 `include/net/netfilter/nf_conntrack_extend.h`。

### nf_ct_ext 结构

```c
// nf_conntrack_extend.h:38-43
struct nf_ct_ext {
    u8 offset[NF_CT_EXT_NUM];  /* 各扩展在 data[] 中的偏移量 */
    u8 len;                    /* data[] 总长度 */
    unsigned int gen_id;       /* 扩展 ID 一致性检查 */
    char data[] __aligned(8);  /* 变长扩展数据区 */
};
```

### 已定义的扩展类型

`nf_conntrack_extend.h:9-35` 定义了所有扩展 ID：

```c
enum nf_ct_ext_id {
    NF_CT_EXT_HELPER,       /* nf_conn_help: ALG helper 私有数据 */
    NF_CT_EXT_NAT,          /* nf_conn_nat: NAT 私有数据（含 masq_index） */
    NF_CT_EXT_SEQADJ,       /* nf_conn_seqadj: TCP 序号调整（FTP NAT） */
    NF_CT_EXT_ACCT,         /* nf_conn_acct: 流量计数（packets/bytes） */
    NF_CT_EXT_ECACHE,       /* event cache: 连接事件缓存 */
    NF_CT_EXT_TSTAMP,       /* nf_conn_tstamp: 连接创建/销毁时间戳 */
    NF_CT_EXT_TIMEOUT,      /* 自定义超时策略 */
    NF_CT_EXT_LABELS,       /* connlabel: 连接标签（最多 128 位） */
    NF_CT_EXT_SYNPROXY,     /* SYN proxy 状态 */
    NF_CT_EXT_ACT_CT,       /* TC act_ct 动作使用 */
    NF_CT_EXT_NUM,
};
```

### 扩展访问接口

```c
// 查找扩展（nf_conntrack_extend.h:57-68）
static inline void *nf_ct_ext_find(const struct nf_conn *ct, u8 id)
{
    struct nf_ct_ext *ext = ct->ext;
    if (!ext || !__nf_ct_ext_exist(ext, id))
        return NULL;
    /* gen_id != 0 说明扩展可能已过期，走慢速路径 */
    if (unlikely(ext->gen_id))
        return __nf_ct_ext_find(ext, id);
    return (void *)ct->ext + ct->ext->offset[id];
}
```

`gen_id` 机制用于处理 helper 模块卸载后残留的 stale 扩展指针：当 `nf_conntrack_ext_genid` 递增时，已有扩展的 `gen_id` 不匹配，触发安全检查。

### NAT 扩展

NAT 扩展 `struct nf_conn_nat`（`include/net/netfilter/nf_nat.h:31-36`）：

```c
struct nf_conn_nat {
    union nf_conntrack_nat_help help;  /* NAT helper 私有数据（如 PPTP） */
#if IS_ENABLED(CONFIG_NF_NAT_MASQUERADE)
    int masq_index;                    /* 出口网络接口索引，用于 masquerade */
#endif
};
```

通过 `nfct_nat(ct)` 访问，内部调用 `nf_ct_ext_find(ct, NF_CT_EXT_NAT)`。

---

## 9. Helper（ALG）应用层网关

某些协议（如 FTP、SIP、H.323）在控制连接的载荷中嵌入了数据连接的地址信息。连接跟踪 helper（ALG）需要解析这些载荷，并为即将到来的数据连接创建 expectation。

### nf_conntrack_helper 结构

定义于 `include/net/netfilter/nf_conntrack_helper.h:32-64`：

```c
struct nf_conntrack_helper {
    struct hlist_node hnode;           /* 全局 helper 哈希链节点 */

    char name[NF_CT_HELPER_NAME_LEN];  /* helper 名称，如 "ftp" */
    refcount_t refcnt;
    struct module *me;
    const struct nf_conntrack_expect_policy *expect_policy;

    struct nf_conntrack_tuple tuple;   /* 匹配条件（协议+端口） */

    /* 核心回调：处理属于此 helper 的数据包 */
    int (*help)(struct sk_buff *skb,
                unsigned int protoff,
                struct nf_conn *ct,
                enum ip_conntrack_info conntrackinfo);

    void (*destroy)(struct nf_conn *ct);   /* 连接销毁时清理 */

    unsigned int expect_class_max;         /* 最大期望连接类数 */
    unsigned int flags;                    /* NF_CT_HELPER_F_* */
    unsigned int queue_num;                /* 用户空间 helper 队列号 */
    u16 data_len;                          /* helper 私有数据大小 */
    char nat_mod_name[NF_CT_HELPER_NAME_LEN]; /* 对应 NAT helper 模块名 */
};
```

### nf_conn_help 扩展

每个启用了 helper 的连接通过 `NF_CT_EXT_HELPER` 扩展存储 helper 状态（`nf_conntrack_helper.h:70-81`）：

```c
struct nf_conn_help {
    struct nf_conntrack_helper __rcu *helper;  /* 关联的 helper */
    struct hlist_head expectations;             /* 本连接创建的所有 expectations */
    u8 expecting[NF_CT_MAX_EXPECT_CLASSES];     /* 各类别当前期望连接数 */
    char data[32] __aligned(8);                 /* helper 私有数据（如 ftp master state） */
};
```

`data[32]` 是 helper 存储私有状态的空间，编译时通过 `NF_CT_HELPER_BUILD_BUG_ON` 检查大小。

### FTP Helper 深度分析

FTP helper (`net/netfilter/nf_conntrack_ftp.c`) 是最经典的 ALG 实现，分析其工作原理：

**FTP 协议模式：**

```c
// nf_conntrack_ftp.c:64-106
static struct ftp_search {
    const char *pattern;
    size_t plen;
    char skip;
    char term;
    enum nf_ct_ftp_type ftptype;
    int (*getnum)(...);
} search[IP_CT_DIR_MAX][2] = {
    [IP_CT_DIR_ORIGINAL] = {
        { .pattern = "PORT", .ftptype = NF_CT_FTP_PORT, .getnum = try_rfc959 },
        { .pattern = "EPRT", .ftptype = NF_CT_FTP_EPRT, .getnum = try_eprt },
    },
    [IP_CT_DIR_REPLY] = {
        { .pattern = "227 ", .ftptype = NF_CT_FTP_PASV, .getnum = try_rfc1123 },
        { .pattern = "229 ", .ftptype = NF_CT_FTP_EPSV, .getnum = try_epsv_response },
    },
};
```

主动模式（PORT）：客户端发送 `PORT a,b,c,d,p1,p2`，helper 解析出 IP:Port，为服务端到客户端的数据连接创建 expectation。

被动模式（PASV）：服务端回复 `227 Entering Passive Mode (a,b,c,d,p1,p2)`，helper 解析出服务端数据端口，创建客户端到服务端数据端口的 expectation。

**FTP help() 函数核心逻辑**（`nf_conntrack_ftp.c:369-545`）：

```c
static int help(struct sk_buff *skb, unsigned int protoff,
                struct nf_conn *ct, enum ip_conntrack_info ctinfo)
{
    /* 1. 只处理 ESTABLISHED 状态的包 */
    if (ctinfo != IP_CT_ESTABLISHED &&
        ctinfo != IP_CT_ESTABLISHED_REPLY)
        return NF_ACCEPT;

    /* 2. 扫描 FTP 命令/响应模式 */
    for (i = 0; i < ARRAY_SIZE(search[dir]); i++) {
        found = find_pattern(fb_ptr, datalen,
                             search[dir][i].pattern, ...);
        if (found) break;
    }

    /* 3. 分配 expectation */
    exp = nf_ct_expect_alloc(ct);

    /* 4. 初始化 expectation：期待服务端或客户端数据连接 */
    nf_ct_expect_init(exp, NF_CT_EXPECT_CLASS_DEFAULT, cmd.l3num,
                      &ct->tuplehash[!dir].tuple.src.u3, daddr,
                      IPPROTO_TCP, NULL, &cmd.u.tcp.port);

    /* 5. 若存在 NAT，调用 nf_nat_ftp_hook 修改报文并注册 expectation */
    nf_nat_ftp = rcu_dereference(nf_nat_ftp_hook);
    if (nf_nat_ftp && ct->status & IPS_NAT_MASK)
        ret = nf_nat_ftp(skb, ctinfo, ...);
    else
        nf_ct_expect_related(exp, 0);   /* 注册期望连接 */
}
```

**RFC 959 地址解析**（`nf_conntrack_ftp.c:150-165`）：

```c
static int try_rfc959(const char *data, size_t dlen,
                      struct nf_conntrack_man *cmd, char term,
                      unsigned int *offset)
{
    u_int32_t array[6];
    length = try_number(data, dlen, array, 6, ',', term);
    /* PORT a,b,c,d,p1,p2 --> IP = a.b.c.d, port = p1*256+p2 */
    cmd->u3.ip = htonl((array[0] << 24) | (array[1] << 16) |
                       (array[2] << 8) | array[3]);
    cmd->u.tcp.port = htons((array[4] << 8) | array[5]);
    return length;
}
```

### 其他已支持的 Helper

| Helper | 文件 | 用途 |
|--------|------|------|
| FTP | `nf_conntrack_ftp.c` | FTP 主动/被动模式 |
| SIP | `nf_conntrack_sip.c` | SIP 信令，打开 RTP 端口 |
| H.323 | `nf_conntrack_h323.c` | H.323 多媒体 |
| TFTP | `nf_conntrack_tftp.c` | TFTP 数据连接 |
| PPTP | `nf_conntrack_pptp.c` | PPTP GRE 关联 |
| Amanda | `nf_conntrack_amanda.c` | Amanda 备份 |
| IRC | `nf_conntrack_irc.c` | IRC DCC |

---

## 10. Expectations：关联连接预期

`struct nf_conntrack_expect` 定义于 `include/net/netfilter/nf_conntrack_expect.h:18-61`，描述一个"即将到来的关联连接"：

```c
struct nf_conntrack_expect {
    struct hlist_node lnode;    /* 挂在 nf_conn_help.expectations 上 */
    struct hlist_node hnode;    /* 挂在全局 nf_ct_expect_hash[] 上 */

    struct nf_conntrack_tuple tuple; /* 期望的 tuple */
    struct nf_conntrack_tuple_mask mask; /* tuple 掩码（哪些字段有效） */

    refcount_t use;
    unsigned int flags;          /* NF_CT_EXPECT_PERMANENT 等 */
    unsigned int class;          /* 期望类别（helper 内分类） */

    /* 新连接到来时的回调：可设置 master 指针、调整 NAT 等 */
    void (*expectfn)(struct nf_conn *new,
                     struct nf_conntrack_expect *this);

    struct nf_conntrack_helper *helper;  /* 触发此期望的 helper */
    struct nf_conn *master;             /* 触发此期望的 master 连接 */

    struct timer_list timeout;           /* 期望超时定时器 */

#if IS_ENABLED(CONFIG_NF_NAT)
    union nf_inet_addr saved_addr;       /* NAT 前的原始地址 */
    union nf_conntrack_man_proto saved_proto; /* NAT 前的原始端口 */
    enum ip_conntrack_dir dir;           /* 相对于 master 的方向 */
#endif

    struct rcu_head rcu;
};
```

### Expectation 工作流程

```
FTP 控制连接（ct_master）
   |
   | FTP helper 解析到 PORT/PASV 命令
   |
   v
nf_ct_expect_alloc(ct_master)
   --> 分配 nf_conntrack_expect
   --> 设置 .tuple = 期望的数据连接五元组
   --> 设置 .master = ct_master
   --> 设置 .expectfn = 回调函数

nf_ct_expect_related(exp, 0)
   --> 插入 nf_ct_expect_hash[]（全局期望哈希表）
   --> 启动 timeout 定时器（默认 5 分钟）

数据连接首包到来：
   nf_conntrack_in() 查哈希表 --> 未找到 ct
   nf_ct_find_expectation() --> 在期望哈希表中匹配到 exp
   --> 分配新 nf_conn（数据连接）
   --> 设置 ct->master = exp->master（=控制连接）
   --> 设置 ct->status |= IPS_EXPECTED
   --> 调用 exp->expectfn(ct, exp)（NAT 设置等）
   --> ctinfo = IP_CT_RELATED
```

### 期望哈希表

```c
// nf_conntrack_expect.h:14-16
extern unsigned int nf_ct_expect_hsize;
extern unsigned int nf_ct_expect_max;
extern struct hlist_head *nf_ct_expect_hash;
```

期望的查找使用掩码匹配（不是精确匹配），允许通配端口：

```c
// nf_conntrack_tuple.h:181-188
static inline bool
nf_ct_tuple_mask_cmp(const struct nf_conntrack_tuple *t,
                     const struct nf_conntrack_tuple *tuple,
                     const struct nf_conntrack_tuple_mask *mask)
{
    return nf_ct_tuple_src_mask_cmp(t, tuple, mask) &&
           __nf_ct_tuple_dst_equal(t, tuple);
}
```

---

## 11. NAT 核心机制

NAT 实现于 `net/netfilter/nf_nat_core.c`，通过修改 `nf_conn` 的 reply tuple 来实现地址转换，并在后续数据包经过时应用相同的转换。

### NAT 扩展数据结构

```c
// nf_nat.h:13-16
enum nf_nat_manip_type {
    NF_NAT_MANIP_SRC,    /* SNAT：修改源地址 */
    NF_NAT_MANIP_DST     /* DNAT：修改目的地址 */
};
```

NAT 使用独立的 bysource 哈希表（`nf_nat_core.c:38-40`）：

```c
static struct hlist_head *nf_nat_bysource __read_mostly;
static unsigned int nf_nat_htable_size __read_mostly;
static siphash_aligned_key_t nf_nat_hash_rnd;
```

### nf_nat_setup_info：NAT 规则应用

`nf_nat_setup_info()`（`nf_nat_core.c:770-837`）是 NAT 规则应用的核心函数，由 iptables/nftables 的 SNAT/DNAT 目标调用：

```c
unsigned int
nf_nat_setup_info(struct nf_conn *ct,
                  const struct nf_nat_range2 *range,
                  enum nf_nat_manip_type maniptype)
{
    struct net *net = nf_ct_net(ct);
    struct nf_conntrack_tuple curr_tuple, new_tuple;

    /* 只能对未确认的连接设置 NAT */
    if (nf_ct_is_confirmed(ct))
        return NF_ACCEPT;

    /* 当前反向 tuple 即为当前的 curr */
    nf_ct_invert_tuple(&curr_tuple,
                       &ct->tuplehash[IP_CT_DIR_REPLY].tuple);

    /* 在指定范围内找一个唯一的新 tuple */
    get_unique_tuple(&new_tuple, &curr_tuple, range, ct, maniptype);

    if (!nf_ct_tuple_equal(&new_tuple, &curr_tuple)) {
        struct nf_conntrack_tuple reply;
        /* 修改 reply tuple，使连接跟踪识别回包 */
        nf_ct_invert_tuple(&reply, &new_tuple);
        nf_conntrack_alter_reply(ct, &reply);

        if (maniptype == NF_NAT_MANIP_SRC)
            ct->status |= IPS_SRC_NAT;
        else
            ct->status |= IPS_DST_NAT;
    }

    if (maniptype == NF_NAT_MANIP_SRC) {
        /* 加入 bysource 哈希，保证同源连接一致映射 */
        srchash = hash_by_src(net, nf_ct_zone(ct), ...);
        hlist_add_head_rcu(&ct->nat_bysource,
                           &nf_nat_bysource[srchash]);
    }

    /* 标记 NAT 已初始化 */
    if (maniptype == NF_NAT_MANIP_DST)
        ct->status |= IPS_DST_NAT_DONE;
    else
        ct->status |= IPS_SRC_NAT_DONE;

    return NF_ACCEPT;
}
```

### get_unique_tuple：唯一 tuple 选取

`get_unique_tuple()`（`nf_nat_core.c:694-755`）的策略：

1. **复用已有映射**：若同源之前已有映射且在范围内，直接复用（`find_appropriate_src()`）
2. **最优 IP 选择**：在范围内选择使用最少的 IP（`find_best_ips_proto()`），使用 jhash 均匀分散
3. **唯一端口查找**：`nf_nat_l4proto_unique_tuple()` 随机选取端口，最多尝试 `NF_NAT_MAX_ATTEMPTS = 128` 次

端口选取逻辑（`nf_nat_core.c:628-686`）保持源端口范围语义：
- 源端口 < 512：分配 1-511 范围（特权端口保护）
- 512-1023：分配 600-1023
- >= 1024：分配 1024-65535

### nf_nat_packet：逐包地址转换

`nf_nat_packet()`（`nf_nat_core.c:866-891`）在每个数据包经过时应用地址转换：

```c
unsigned int nf_nat_packet(struct nf_conn *ct,
                           enum ip_conntrack_info ctinfo,
                           unsigned int hooknum,
                           struct sk_buff *skb)
{
    enum nf_nat_manip_type mtype = HOOK2MANIP(hooknum);
    enum ip_conntrack_dir dir = CTINFO2DIR(ctinfo);
    unsigned long statusbit;

    /* 根据 hook 点和方向确定 status 位 */
    if (mtype == NF_NAT_MANIP_SRC)
        statusbit = IPS_SRC_NAT;
    else
        statusbit = IPS_DST_NAT;

    /* 回复方向取反（SNAT 对回包相当于 DNAT） */
    if (dir == IP_CT_DIR_REPLY)
        statusbit ^= IPS_NAT_MASK;

    if (ct->status & statusbit)
        verdict = nf_nat_manip_pkt(skb, ct, mtype, dir);

    return verdict;
}
```

### SNAT 与 DNAT 的 Hook 点

```
Hook 映射关系（nf_nat.h:19-20）：
#define HOOK2MANIP(hooknum) \
    ((hooknum) != NF_INET_POST_ROUTING && (hooknum) != NF_INET_LOCAL_IN)

NF_INET_POST_ROUTING --> NF_NAT_MANIP_SRC (SNAT/MASQUERADE)
NF_INET_LOCAL_IN     --> NF_NAT_MANIP_SRC
NF_INET_PRE_ROUTING  --> NF_NAT_MANIP_DST (DNAT/REDIRECT)
NF_INET_LOCAL_OUT    --> NF_NAT_MANIP_DST
NF_INET_FORWARD      --> 不直接设置 NAT（依赖已有的 ct NAT 信息）
```

### NAT 与 XFRM（IPsec）集成

当 IPsec 与 NAT 共存时，`nf_nat_ipv4_decode_session()`（`nf_nat_core.c:58-86`）将 NAT 转换后的地址信息注入 `struct flowi`，使路由查找和 IPsec SA 选择使用转换后的地址。

### NAT Clash 处理

当两个 CPU 同时为相同的连接创建 `nf_conn` 时发生哈希冲突。`nf_ct_resolve_clash_harder()`（`nf_conntrack_core.c:1083-1133`）处理此情况：

- 若两个 ct 的 tuple 完全相同，合并流量统计，丢弃 loser ct
- 否则，为 loser ct 设置 1 秒超时和 `IPS_NAT_CLASH` 标志，限制其影响范围

---

## 12. ct offload：nf_flow_table 卸载加速

`nf_flow_table`（`include/net/netfilter/nf_flow_table.h`）提供了绕过 Netfilter 完整处理路径的快速路径，分为软件 offload 和硬件 offload 两种模式。

### nf_flowtable 结构

```c
// nf_flow_table.h:76-87
struct nf_flowtable {
    unsigned int flags;          /* NF_FLOWTABLE_HW_OFFLOAD 等 */
    int priority;
    struct rhashtable rhashtable; /* 数据面查找表（rhashtable，非 hlist） */
    struct list_head list;
    const struct nf_flowtable_type *type;  /* 操作函数表 */
    struct delayed_work gc_work;           /* GC 工作队列 */
    struct flow_block flow_block;          /* 硬件卸载块 */
    struct rw_semaphore flow_block_lock;
    possible_net_t net;
};
```

`rhashtable` 相比普通 `hlist` 提供了自动 resize 和并发安全访问。

### flow_offload 结构

```c
// nf_flow_table.h:197-204
struct flow_offload {
    struct flow_offload_tuple_rhash tuplehash[FLOW_OFFLOAD_DIR_MAX];
    struct nf_conn *ct;         /* 关联的 conntrack 条目 */
    unsigned long flags;        /* NF_FLOW_SNAT/DNAT/CLOSING/HW 等 */
    u16 type;
    u32 timeout;                /* 流超时（独立于 ct timeout） */
    struct rcu_head rcu_head;
};
```

### 软件 offload 工作原理

```
条件：连接处于 ESTABLISHED 状态，经过 nftables flowtable 规则

1. nft_flow_offload 动作：
   - 调用 flow_offload_alloc(ct)
   - 填充 flow_offload_tuple（含 L2/L3 路由缓存）
   - 将 flow 加入 nf_flowtable.rhashtable
   - ct->status |= IPS_OFFLOAD

2. 后续数据包：
   nf_flow_table_hook() [优先于完整 netfilter 处理]
   --> rhashtable 查找 flow_offload_tuple
   --> 命中：直接执行 L3 转发（跳过 conntrack/NAT hooks）
   --> 修改 MAC 头、TTL/Hop-limit 递减、发出
   --> flow.timeout 刷新

3. 流过期/连接关闭：
   nf_flow_table_gc_work() 周期性检查
   --> 超时或 ct dying 时，设置 NF_FLOW_TEARDOWN
   --> 从 rhashtable 删除，ct->status 清除 IPS_OFFLOAD
```

### 硬件 offload

当 `NF_FLOWTABLE_HW_OFFLOAD` 标志设置时，通过 `nf_flowtable_type->action()` 将流规则下发给网卡驱动：

```c
// nf_flow_table.h:52-68
struct nf_flowtable_type {
    int (*init)(struct nf_flowtable *ft);
    bool (*gc)(const struct flow_offload *flow);
    int (*setup)(struct nf_flowtable *ft, struct net_device *dev,
                 enum flow_block_command cmd);  /* 绑定网卡 */
    int (*action)(struct net *net, struct flow_offload *flow,
                  enum flow_offload_tuple_dir dir,
                  struct nf_flow_rule *flow_rule);  /* 生成硬件规则 */
    void (*free)(struct nf_flowtable *ft);
    nf_hookfn *hook;         /* 软件快速路径 hook */
    struct module *owner;
};
```

硬件 offload 的流量完全在网卡 ASIC 中处理，不经过内核，实现线速转发。流规则通过 TC 花分类器（Flower classifier）下发给支持的网卡（如 mlx5、nfp 等）。

### offload 状态标志

```c
// nf_flow_table.h:179-190
enum nf_flow_flags {
    NF_FLOW_SNAT,               /* 此流需要 SNAT */
    NF_FLOW_DNAT,               /* 此流需要 DNAT */
    NF_FLOW_CLOSING,            /* 连接正在关闭 */
    NF_FLOW_TEARDOWN,           /* 准备从 flowtable 移除 */
    NF_FLOW_HW,                 /* 已卸载到硬件 */
    NF_FLOW_HW_DYING,           /* 硬件条目正在删除 */
    NF_FLOW_HW_DEAD,            /* 硬件条目已删除 */
    NF_FLOW_HW_PENDING,         /* 硬件下发中 */
    NF_FLOW_HW_BIDIRECTIONAL,   /* 硬件双向卸载 */
    NF_FLOW_HW_ESTABLISHED,     /* 硬件侧已确认建立 */
};
```

---

## 13. /proc/net/nf_conntrack 与 conntrack 工具

### /proc/net/nf_conntrack 格式

通过 `CONFIG_NF_CONNTRACK_PROCFS` 编译选项启用，每行描述一个连接：

```
ipv4     2 tcp      6 431962 ESTABLISHED src=192.168.1.10 dst=1.2.3.4 sport=1234
    dport=80 packets=100 bytes=5000 src=1.2.3.4 dst=203.0.113.1 sport=80
    dport=1234 packets=80 bytes=40000 [ASSURED] mark=0 zone=0 use=2
```

**字段含义：**

| 字段 | 说明 |
|------|------|
| `ipv4`/`ipv6` | 地址族 |
| `2`/`10` | 地址族数值 |
| `tcp`/`udp` | 协议名 |
| `6`/`17` | 协议数值 |
| `431962` | 剩余超时（秒） |
| `ESTABLISHED` | TCP 内部状态（来自 `tcp_print_conntrack()`） |
| 第一个 src/dst 组 | ORIGINAL 方向 tuple |
| 第二个 src/dst 组 | REPLY 方向 tuple（NAT 后） |
| `[ASSURED]` | IPS_ASSURED 标志已设置 |
| `mark` | connmark 值 |
| `zone` | 连接跟踪分区 ID |
| `use` | 引用计数 |

### conntrack 命令行工具

`conntrack` 工具通过 nfnetlink 协议与内核通信（`libnetfilter_conntrack` 库）。

**常用命令：**

```bash
# 查看所有连接
conntrack -L

# 实时监控连接事件
conntrack -E

# 删除特定连接
conntrack -D --proto tcp --src 192.168.1.10 --dst 1.2.3.4 --sport 1234 --dport 80

# 统计信息（每 CPU 计数器）
conntrack -S

# 修改 connmark
conntrack -U --proto tcp --src 192.168.1.10 --mark 0x100
```

**统计字段说明（来自 `ip_conntrack_stat`，`nf_conntrack_common.h:8-22`）：**

```c
struct ip_conntrack_stat {
    unsigned int found;           /* 哈希表查找命中次数 */
    unsigned int invalid;         /* 协议状态机拒绝的包数 */
    unsigned int insert;          /* 成功插入连接数 */
    unsigned int insert_failed;   /* 插入失败（冲突或 DYING） */
    unsigned int clash_resolve;   /* 哈希冲突解决次数 */
    unsigned int drop;            /* 因连接跟踪而丢弃的包 */
    unsigned int early_drop;      /* 表满时提前回收的连接数 */
    unsigned int error;           /* 错误包数 */
    unsigned int expect_new;      /* 由 expectation 创建的新连接数 */
    unsigned int expect_create;   /* 创建 expectation 次数 */
    unsigned int expect_delete;   /* 删除 expectation 次数 */
    unsigned int search_restart;  /* RCU nulls 重启次数 */
    unsigned int chaintoolong;    /* 哈希链过长触发的丢弃 */
};
```

### sysctl 调优参数

```
/proc/sys/net/netfilter/
├── nf_conntrack_buckets       # 哈希桶数量（影响内存用量和性能）
├── nf_conntrack_count         # 当前连接数（只读）
├── nf_conntrack_max           # 最大连接数（超过触发 early_drop）
├── nf_conntrack_tcp_timeout_established  # TCP ESTABLISHED 超时（秒）
├── nf_conntrack_tcp_timeout_time_wait    # TCP TIME_WAIT 超时
├── nf_conntrack_udp_timeout               # UDP 一般超时
├── nf_conntrack_udp_timeout_stream        # UDP 流超时（双向流量后）
├── nf_conntrack_generic_timeout           # 通用协议超时
└── nf_conntrack_log_invalid               # 记录无效包的协议（bitmask）
```

---

## 14. 连接跟踪生命周期完整流程

### 新 TCP 连接完整流程（以 SYN 包为例）

```
1. SYN 包到达 NF_INET_PRE_ROUTING
   |
   v
2. nf_conntrack_in() [net/netfilter/nf_conntrack_core.c]
   |
   v
3. nf_ct_get_tuplepr() -- 从 skb 提取五元组 tuple
   调用链: get_l4proto() --> nf_ct_get_tuple() --> nf_ct_get_tuple_ports()
   |
   v
4. 查哈希表: nf_conntrack_find_get(net, zone, &tuple)
   调用链: __nf_conntrack_find_get() --> ____nf_conntrack_find()
   结果: 未找到（新连接）
   |
   v
5. 检查 expectations: nf_ct_find_expectation()
   结果: 未找到（非关联连接）
   |
   v
6. nf_conntrack_alloc()
   --> kmem_cache_alloc(nf_conntrack_cachep)
   --> 初始化 tuplehash[ORIGINAL] 和 tuplehash[REPLY]
   --> ct->status = 0（尚未确认）
   --> ct->timeout 暂时设置（后在 confirm 时重置）
   |
   v
7. L4 协议处理: nf_conntrack_tcp_packet()
   --> 调用 tcp_conntracks[ORIGINAL][TCP_SYN_SET][TCP_CONNTRACK_NONE]
   --> 新状态 = sSS (SYN_SENT)
   --> 更新 ct->proto.tcp.state = TCP_CONNTRACK_SYN_SENT
   --> 设置超时为 tcp_timeouts[TCP_CONNTRACK_SYN_SENT] = 2 MINS
   |
   v
8. helper 检查: nf_ct_helper()（通常无匹配）
   |
   v
9. nf_ct_set(skb, ct, IP_CT_NEW)  -- ct 挂到 skb->_nfct
   |
   v
10. 包通过其他 hook（路由、FORWARD 等）
    |
    v
11. 包到达 NF_INET_POST_ROUTING 出口
    |
    v
12. __nf_conntrack_confirm() -- 正式确认连接
    --> local_bh_disable()
    --> nf_conntrack_double_lock(hash, reply_hash)
    --> 检查哈希表无重复
    --> WRITE_ONCE(ct->timeout, 超时时间)
    --> __nf_conntrack_hash_insert(ct, hash, reply_hash)
       tuplehash[ORIGINAL] 插入 bucket[hash]
       tuplehash[REPLY]    插入 bucket[reply_hash]
    --> set_bit(IPS_CONFIRMED_BIT, &ct->status)
    --> nf_conntrack_event(IPCT_NEW, ct)  -- 通知用户空间
```

### SYN-ACK 和 ACK 包处理

```
SYN-ACK 到达（回复方向）：
   nf_conntrack_in()
   --> 查哈希表，以 REPLY 方向 tuple 查找
   --> 找到 ct（tuplehash[REPLY].hnnode）
   --> nf_ct_tuplehash_to_ctrack() 得到 ct
   --> ctinfo = IP_CT_ESTABLISHED_REPLY（但 TCP 状态还是 SYN_SENT）
   --> nf_conntrack_tcp_packet()
       tcp_conntracks[REPLY][TCP_SYNACK_SET][TCP_CONNTRACK_SYN_SENT]
       --> 新状态 = sSR (SYN_RECV)
   --> ct->status |= IPS_SEEN_REPLY（双向流量已见）

ACK 到达（原始方向）：
   --> 查哈希表，以 ORIGINAL 方向 tuple 查找
   --> ctinfo = IP_CT_ESTABLISHED
   --> tcp_conntracks[ORIGINAL][TCP_ACK_SET][TCP_CONNTRACK_SYN_RECV]
       --> 新状态 = sES (ESTABLISHED)
   --> ct->status |= IPS_ASSURED（已建立，不会被提前 GC）
```

### 连接删除流程

```
超时触发（GC 工作队列）：
   conntrack_gc_worker()
   --> 扫描哈希桶
   --> nf_ct_is_expired(ct) == true
   --> nf_ct_kill(ct)

显式删除（用户空间 conntrack -D 或规则匹配）：
   nf_ct_delete(ct, portid, report)
   --> test_and_set_bit(IPS_DYING_BIT)（原子操作，防重复）
   --> 记录时间戳（如果启用）
   --> nf_conntrack_event_report(IPCT_DESTROY, ct)
   --> nf_ct_delete_from_lists(ct)
       --> nf_ct_helper_destroy(ct)（清理 helper 状态）
       --> local_bh_disable()
       --> clean_from_lists(ct)
           --> hlist_nulls_del_rcu(tuplehash[ORIGINAL].hnnode)
           --> hlist_nulls_del_rcu(tuplehash[REPLY].hnnode)
           --> nf_ct_remove_expectations(ct)（清理所有 expectations）
       --> local_bh_enable()
   --> nf_ct_put(ct)（引用计数 -1，为 0 则 nf_conntrack_free()）
```

---

## 15. 锁机制与并发设计

### 分层锁结构

```
第一层：nf_conntrack_locks[]（CONNTRACK_LOCKS 个 spinlock）
   - 保护哈希桶的插入/删除操作
   - cache-line 对齐防伪共享
   - bucket% CONNTRACK_LOCKS 映射到锁

第二层：nf_conntrack_locks_all_lock（全局 spinlock）
   - 用于哈希表 resize 时获取所有桶锁
   - 也用于 nf_ct_iterate_cleanup()

第三层：nf_conntrack_expect_lock（单一 spinlock）
   - 保护 nf_ct_expect_hash[] 的修改

第四层：nf_conn.lock（每 ct spinlock）
   - 保护 ct->proto 内协议状态的修改

第五层：nf_nat_locks[]（CONNTRACK_LOCKS 个 spinlock）
   - 保护 nf_nat_bysource[] 哈希表
```

### RCU 无锁读路径

查找操作（`nf_conntrack_find_get`）在 RCU 读锁保护下无锁执行：

```c
rcu_read_lock();
thash = __nf_conntrack_find_get(net, zone, tuple, hash);
rcu_read_unlock();
```

数据包处理路径（PREROUTING/FORWARD/POSTROUTING）使用 RCU，保证最小的锁开销。

### nf_conntrack_all_lock 慢速路径

`nf_conntrack_lock()`（`nf_conntrack_core.c:104-127`）实现了一个优化的"全局锁"语义：

```c
void nf_conntrack_lock(spinlock_t *lock)
{
    spin_lock(lock);
    /* 快速路径：检查 nf_conntrack_locks_all 标志 */
    if (likely(smp_load_acquire(&nf_conntrack_locks_all) == false))
        return;

    /* 慢速路径：有全局锁需求（resize 进行中） */
    spin_unlock(lock);
    spin_lock(&nf_conntrack_locks_all_lock);
    spin_lock(lock);
    spin_unlock(&nf_conntrack_locks_all_lock);
}
```

这使得数据包路径（快速路径）避免了全局锁的性能开销，只有在极少数 resize 操作期间才走慢速路径。

### seqcount 机制

`nf_conntrack_generation`（`seqcount_spinlock_t`）用于哈希表 resize 的无锁检测：

```c
// 读者：
unsigned int seq = read_seqcount_begin(&nf_conntrack_generation);
// ... 读取 hash 和 htable_size ...
if (read_seqcount_retry(&nf_conntrack_generation, seq))
    goto retry;  // resize 发生，重试

// 写者（resize 时）：
write_seqcount_begin_nested(&nf_conntrack_generation, ...);
// ... 修改 nf_conntrack_hash 和 nf_conntrack_htable_size ...
write_seqcount_end(&nf_conntrack_generation);
```

---

## 16. 性能优化与调优

### SLAB_TYPESAFE_BY_RCU

`nf_conn` 对象从 `nf_conntrack_cachep` slab 分配，该 slab 使用 `SLAB_TYPESAFE_BY_RCU`。这意味着：

- 对象销毁后，其内存可能被重用，但不会立即释放给系统
- 重用前先调用构造函数初始化
- RCU 读者可以安全地访问可能被重用的对象，通过重新检查关键字段验证一致性

这使得 `____nf_conntrack_find()` 不需要持 spinlock 就能安全遍历哈希链表。

### 哈希表大小调优

```
默认大小计算（内核启动时）：
  nf_conntrack_htable_size = max(nf_conntrack_max / 8, 16384)

  nf_conntrack_max = 内存大小(MB) * 8   [近似]

推荐：桶数 ≈ 最大连接数 / 8（保持平均链长 < 1）

调整方法：
  echo 65536 > /proc/sys/net/netfilter/nf_conntrack_buckets
  sysctl net.netfilter.nf_conntrack_max=524288
```

### TCP 优化：liberal 模式

对于异步路由/负载均衡场景，可以启用 liberal 模式，放松 TCP 序号检查：

```c
// nf_conntrack_l4proto.h:207-210
static inline void nf_ct_set_tcp_be_liberal(struct nf_conn *ct)
{
    ct->proto.tcp.seen[0].flags |= IP_CT_TCP_FLAG_BE_LIBERAL;
    ct->proto.tcp.seen[1].flags |= IP_CT_TCP_FLAG_BE_LIBERAL;
}
```

对应 sysctl：`net.netfilter.nf_conntrack_tcp_be_liberal = 1`

### GC 参数

```c
// nf_conntrack_core.c:83-97
#define GC_SCAN_INTERVAL_MAX    (60ul * HZ)   // 最长 60s 扫描一次
#define GC_SCAN_INTERVAL_MIN    (1ul * HZ)    // 最短 1s 扫描一次
#define GC_SCAN_INTERVAL_CLAMP  (300ul * HZ)  // 超时钳制值
#define GC_SCAN_INITIAL_COUNT   100           // 初始偏置连接数
#define GC_SCAN_MAX_DURATION    msecs_to_jiffies(10)  // 每轮最多 10ms
#define GC_SCAN_EXPIRED_MAX     (64000u / HZ) // 每轮最多回收数量
#define MIN_CHAINLEN    50u
#define MAX_CHAINLEN    (80u - MIN_CHAINLEN)  // 哈希链最大长度
```

GC 间隔根据实际过期连接比例自适应调整：过期连接多时间隔缩短，少时间隔延长。

### NAT 端口分配优化

`nf_nat_bysource` 哈希表用于保证同一源到同一目标的连接使用相同的映射，避免端口重新分配：

```c
// nf_nat_core.c:464-488
static int find_appropriate_src(struct net *net, ...)
{
    /* 在 bysource 哈希中查找：相同 (src_ip, proto) 的已有映射 */
    hlist_for_each_entry_rcu(ct, &nf_nat_bysource[h], nat_bysource) {
        if (same_src(ct, tuple) && net_eq(...) && zone_equal(...)) {
            /* 复用已有 reply tuple 的源地址部分 */
            nf_ct_invert_tuple(result, &ct->tuplehash[IP_CT_DIR_REPLY].tuple);
            result->dst = tuple->dst;
            if (nf_in_range(result, range))
                return 1;
        }
    }
    return 0;
}
```

这确保了同一内网主机访问同一外网主机时，SNAT 映射的端口保持稳定。

### 主要数据流总结

```
数据包进入 --> nf_conntrack_in()
              |
              +-- 查哈希（RCU 无锁）
              |    +--> 命中：ctinfo = ESTABLISHED/RELATED
              |    +--> 未命中：分配 nf_conn，ctinfo = NEW
              |
              +-- L4 协议处理（TCP 状态机等）
              |
              +-- helper 调用（ALG：FTP/SIP 等）
              |
              v
数据包离开 --> __nf_conntrack_confirm()（若 ctinfo == NEW）
              |
              +-- NAT 规则已设置？
              |    +--> nf_nat_setup_info()（修改 reply tuple）
              |
              +-- 双锁插入哈希表（ORIGINAL + REPLY）
              |
              +-- set IPS_CONFIRMED
              |
              v
nf_nat_packet() 在每包应用地址转换（根据 ct->status 的 NAT 位）
              |
              v
可选：nf_flow_table offload（软件/硬件快速路径）
```

---

## 参考源码位置汇总

| 文件 | 主要内容 |
|------|----------|
| `include/net/netfilter/nf_conntrack.h` | `nf_conn` 结构、核心 API |
| `include/net/netfilter/nf_conntrack_tuple.h` | `nf_conntrack_tuple`、`tuple_hash` |
| `include/uapi/linux/netfilter/nf_conntrack_common.h` | `ip_conntrack_info`、`IPS_*` 状态位 |
| `include/net/netfilter/nf_conntrack_l4proto.h` | L4 协议接口 |
| `include/net/netfilter/nf_conntrack_helper.h` | helper/ALG 接口 |
| `include/net/netfilter/nf_conntrack_expect.h` | expectation 结构 |
| `include/net/netfilter/nf_conntrack_extend.h` | 扩展机制 |
| `include/net/netfilter/nf_nat.h` | NAT API |
| `include/net/netfilter/nf_flow_table.h` | flow offload 结构 |
| `net/netfilter/nf_conntrack_core.c` | 核心实现（哈希、GC、confirm） |
| `net/netfilter/nf_conntrack_proto_tcp.c` | TCP 状态机、序号跟踪 |
| `net/netfilter/nf_nat_core.c` | NAT 核心（setup_info、packet） |
| `net/netfilter/nf_conntrack_ftp.c` | FTP ALG helper |

---

*由 Claude Code 分析生成*

---

## 17. nf_conntrack_in 主入口深度解析

`nf_conntrack_in()` 是整个连接跟踪系统的主入口，注册在各个 Netfilter hook 点上，定义于 `net/netfilter/nf_conntrack_core.c:2011`。

### 函数签名与调用位置

```c
// nf_conntrack_core.c:2011
unsigned int
nf_conntrack_in(struct sk_buff *skb, const struct nf_hook_state *state)
```

该函数由各协议族的 conntrack hook 调用：
- IPv4: `nf_conntrack_ipv4_in()` 经过 hook 后调用 `nf_conntrack_in()`
- IPv6: `nf_conntrack_ipv6_in()` 经过 hook 后调用 `nf_conntrack_in()`

### 完整执行路径分析

```
nf_conntrack_in(skb, state)
  |
  +--> 检查 skb 是否已有 ct（loopback/untracked 快速返回）
  |      nf_conntrack_core.c:2018-2025
  |      tmpl = nf_ct_get(skb, &ctinfo);
  |      if ((tmpl && !nf_ct_is_template(tmpl)) || ctinfo == IP_CT_UNTRACKED)
  |          return NF_ACCEPT;
  |
  +--> get_l4proto(skb, nhoff, pf, &protonum)
  |      解析 L4 协议号（IPv4 直接读 iph->protocol）
  |      nf_conntrack_core.c:2028
  |
  +--> ICMP 特殊处理：nf_conntrack_handle_icmp()
  |      ICMP 错误包内嵌原始 IP 头，需要关联到被引用的连接
  |      nf_conntrack_core.c:2035-2045
  |
  +--> resolve_normal_ct(tmpl, skb, dataoff, protonum, state)
  |      核心路径：nf_conntrack_core.c:1863-1925
  |      详见下方分析
  |
  +--> nf_conntrack_handle_packet()
  |      分发到具体协议处理器（如 nf_conntrack_tcp_packet）
  |      nf_conntrack_core.c:2064
  |
  +--> 检查 IPS_SEEN_REPLY_BIT
         回复方向包时设置此位，触发事件通知
         nf_conntrack_core.c:2085-2087
```

### resolve_normal_ct 详解

`resolve_normal_ct()`（`nf_conntrack_core.c:1863`）是查找/创建连接的核心函数：

```c
// nf_conntrack_core.c:1863-1925（简化）
static int
resolve_normal_ct(struct nf_conn *tmpl, struct sk_buff *skb,
                  unsigned int dataoff, u_int8_t protonum,
                  const struct nf_hook_state *state)
{
    /* 1. 提取五元组 */
    if (!nf_ct_get_tuple(skb, skb_network_offset(skb),
                         dataoff, state->pf, protonum, state->net, &tuple))
        return 0;

    /* 2. 计算哈希（考虑 zone） */
    zone_id = nf_ct_zone_id(zone, IP_CT_DIR_ORIGINAL);
    hash = hash_conntrack_raw(&tuple, zone_id, state->net);
    h = __nf_conntrack_find_get(state->net, zone, &tuple, hash);

    /* 3. 未找到则检查 REPLY 方向（zone 不同时） */
    if (!h) {
        rid = nf_ct_zone_id(zone, IP_CT_DIR_REPLY);
        if (zone_id != rid)
            h = __nf_conntrack_find_get(..., rid);
    }

    /* 4. 仍未找到则创建新连接 */
    if (!h) {
        h = init_conntrack(state->net, tmpl, &tuple, skb, dataoff, hash);
    }

    ct = nf_ct_tuplehash_to_ctrack(h);

    /* 5. 确定 ctinfo（NEW/ESTABLISHED/RELATED） */
    if (NF_CT_DIRECTION(h) == IP_CT_DIR_REPLY) {
        ctinfo = IP_CT_ESTABLISHED_REPLY;
    } else {
        unsigned long status = READ_ONCE(ct->status);
        if (likely(status & IPS_SEEN_REPLY))
            ctinfo = IP_CT_ESTABLISHED;
        else if (status & IPS_EXPECTED)
            ctinfo = IP_CT_RELATED;
        else
            ctinfo = IP_CT_NEW;
    }
    nf_ct_set(skb, ct, ctinfo);
}
```

### init_conntrack 流程

`init_conntrack()`（`nf_conntrack_core.c:1758`）创建新 `nf_conn`：

```
init_conntrack 执行步骤：

1. nf_ct_invert_tuple(&repl_tuple, tuple)
   生成 REPLY 方向的 tuple（src/dst 互换）

2. __nf_conntrack_alloc(net, zone, tuple, &repl_tuple, GFP_ATOMIC, hash)
   从 SLAB 分配 nf_conn，count 原子递增

3. 从模板（tmpl）继承超时策略
   nf_ct_timeout_ext_add(ct, ...)

4. 添加扩展
   nf_ct_acct_ext_add()    -- 流量统计
   nf_ct_tstamp_ext_add()  -- 时间戳
   nf_ct_labels_ext_add()  -- 连接标签

5. 查找 expectation
   exp = nf_ct_find_expectation(net, zone, tuple, ...)
   if (exp):
     ct->status |= IPS_EXPECTED
     ct->master = exp->master
     ct->mark = exp->master->mark

6. 若无 exp 且有模板，尝试分配 helper
   __nf_ct_try_assign_helper(ct, tmpl, GFP_ATOMIC)

7. smp_wmb() + refcount_set(&ct->ct_general.use, 1)
   内存屏障后设置引用计数为 1，让其他 CPU 可见

8. exp->expectfn(ct, exp)  -- 调用 expectation 回调
   nf_ct_expect_put(exp)   -- 释放 exp 引用
```

### 哈希保存优化

`nf_conntrack_core.c:1697-1698` 有一个精妙的优化：在分配时将哈希值保存到 `tuplehash[REPLY].hnnode.pprev` 字段（此时尚未插入哈希表，该字段为 NULL）：

```c
/* save hash for reusing when confirming */
*(unsigned long *)(&ct->tuplehash[IP_CT_DIR_REPLY].hnnode.pprev) = hash;
```

确认时（`nf_conntrack_core.c:1232`）直接读回该哈希值：

```c
hash = *(unsigned long *)&ct->tuplehash[IP_CT_DIR_REPLY].hnnode.pprev;
hash = scale_hash(hash);
```

避免了重新计算哈希，减少 CPU 开销。

---

## 18. GC 垃圾回收机制深度分析

### gc_worker 自适应调度算法

`gc_worker()`（`nf_conntrack_core.c:1513`）实现了精密的自适应调度算法。

```
GC 间隔计算原理：
  next_run 累加器从 avg_timeout 开始
  对每个扫描到的非过期 ct，调整：
    expires = clamp(nf_ct_expires(ct),
                    GC_SCAN_INTERVAL_MIN,    // 下限 1s
                    GC_SCAN_INTERVAL_CLAMP)  // 上限 300s（TCP unack）
    expires = (expires - next_run) / ++count
    next_run += expires

  含义：next_run 趋向于所有活跃连接超时的加权调和均值
  最终 clamp 到 [GC_SCAN_INTERVAL_MIN, GC_SCAN_INTERVAL_MAX]

效果（举例）：
  全部 UDP 短连接（30s）  -> GC 约 30s 后运行
  全部 TCP 长连接（432000s）-> GC 约 60s 后运行（被 MAX 截断）
  混合场景             -> 按比例自适应

初始偏置 GC_SCAN_INITIAL_COUNT=100 条 GC_SCAN_INTERVAL_MAX：
  防止系统刚启动只有少量短超时连接时频繁唤醒 GC
```

### gc_worker 运行控制

```c
// nf_conntrack_core.c:1641-1648
if (next_run)
    gc_work->early_drop = false;

queue_delayed_work(system_power_efficient_wq, &gc_work->dwork, next_run);
```

使用 `system_power_efficient_wq`（省电工作队列），允许 tickless 内核推迟 GC，减少不必要的 CPU 唤醒。

### early_drop 机制

当连接数超过 `nf_conntrack_max` 时触发 `early_drop()`（`nf_conntrack_core.c:1466`）：

```c
static noinline int early_drop(struct net *net, unsigned int hash)
{
    /* 从当前哈希桶起扫描 NF_CT_EVICTION_RANGE(=8) 个桶 */
    for (i = 0; i < NF_CT_EVICTION_RANGE; i++) {
        drops = early_drop_list(net, &ct_hash[bucket]);
        if (drops) {
            NF_CT_STAT_ADD_ATOMIC(net, early_drop, drops);
            return true;
        }
    }
    return false;
}
```

`early_drop_list()` 选择回收条件：
- 跳过 `IPS_ASSURED` 连接（已建立的 TCP）
- 跳过非当前命名空间的连接
- 跳过已在 DYING 状态的连接
- 通过 `nf_ct_delete()` 删除选中的连接

### 连接计数与 95% 阈值

```c
// nf_conntrack_core.c:1527
nf_conntrack_max95 = nf_conntrack_max / 100u * 95u;

// gc_worker 内：超过 95% 时 GC worker 也介入
if (atomic_read(&cnet->count) < nf_conntrack_max95)
    continue;  // 未超过 95%，跳过提前回收

// 超过 95%：对非 ASSURED 的连接调用 gc_worker_can_early_drop()
if (gc_worker_can_early_drop(tmp)) {
    nf_ct_kill(tmp);
    expired_count++;
}
```

### 链长限制防哈希攻击

```c
// nf_conntrack_core.c:1271-1295
max_chainlen = MIN_CHAINLEN + get_random_u32_below(MAX_CHAINLEN);
// MIN_CHAINLEN=50, MAX_CHAINLEN=30
// 随机化范围：50 到 79

hlist_nulls_for_each_entry(h, n, &nf_conntrack_hash[hash], hnnode) {
    if (nf_ct_key_equal(h, ...))
        goto out;
    if (chainlen++ > max_chainlen)
        goto chaintoolong;   // 链过长：丢包并记录 stat
}
```

随机化链长上限（50-79）防止攻击者通过精确构造哈希碰撞来使某个链无限增长。

---

## 19. NAT MASQUERADE 与接口变化处理

### MASQUERADE 工作原理

MASQUERADE 是 SNAT 的动态变体，实时查询出口接口的当前 IP 地址，实现于 `net/netfilter/nf_nat_masquerade.c:27-75`。

**与静态 SNAT 的对比：**

```
静态 SNAT：
  iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -j SNAT --to-source 203.0.113.1
  优点：性能略好（不需每包查询接口地址）
  缺点：拨号/DHCP 场景下 IP 变化后规则需手动更新

MASQUERADE：
  iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE
  优点：自动适应接口 IP 变化
  缺点：每个新连接都需查询 inet_select_addr()
```

**关键实现（`nf_nat_masquerade.c:27-75`）：**

```c
unsigned int
nf_nat_masquerade_ipv4(struct sk_buff *skb, unsigned int hooknum,
                       const struct nf_nat_range2 *range,
                       const struct net_device *out)
{
    rt = skb_rtable(skb);
    nh = rt_nexthop(rt, ip_hdr(skb)->daddr);
    newsrc = inet_select_addr(out, nh, RT_SCOPE_UNIVERSE);

    nat = nf_ct_nat_ext_add(ct);
    if (nat)
        nat->masq_index = out->ifindex;  /* 记录接口索引 */

    newrange.flags       = range->flags | NF_NAT_RANGE_MAP_IPS;
    newrange.min_addr.ip = newsrc;
    newrange.max_addr.ip = newsrc;

    return nf_nat_setup_info(ct, &newrange, NF_NAT_MANIP_SRC);
}
```

### 接口地址变化时的清理

网络接口变化（地址删除、接口 DOWN）通过 NETDEV notifier 通知：

```
接口地址删除流程：
  inet_del_ifa() 触发 NETDEV 通知
    --> nf_nat_masquerade_inet_event()
    --> 若地址匹配已有 MASQUERADE 连接：
        schedule_work(&masq_dev_work)

后台清理（iterate_cleanup_work）：
  nf_ct_iterate_cleanup_net(masq_dev_worker, &iter_data)
    --> 遍历所有连接跟踪条目
    --> 对 nat->masq_index == changed_ifindex 的连接：
        返回 1 -> 触发 nf_ct_delete()
    --> 连接被删除后，客户端的下一个包会创建新连接并使用新 IP
```

**清理限流（`nf_nat_masquerade.c:21-25`）：**

```c
#define MAX_MASQ_WORKER_COUNT  16
static atomic_t masq_worker_count __read_mostly;

/* 超过 16 个并发清理任务时跳过，让连接自然超时 */
if (atomic_read(&masq_worker_count) > MAX_MASQ_WORKER_COUNT)
    return;
```

### nf_nat_range2 标志详解

```
NF_NAT_RANGE_MAP_IPS (0x1):
  指定了 IP 地址范围，映射到 min_addr..max_addr

NF_NAT_RANGE_PROTO_SPECIFIED (0x2):
  指定了端口/ID 范围，映射到 min_proto..max_proto

NF_NAT_RANGE_PROTO_RANDOM (0x4):
  随机分配端口（基于 prandom）

NF_NAT_RANGE_PERSISTENT (0x8):
  同一内网主机总是映射到同一外网 IP（多 IP 池时）
  使用 jhash(src_ip, 0) 而非 jhash(src_ip, dst_ip)

NF_NAT_RANGE_PROTO_RANDOM_ALL (0x10):
  NF_NAT_RANGE_PROTO_RANDOM | NF_NAT_RANGE_PROTO_RANDOM_FULLY

NF_NAT_RANGE_PROTO_OFFSET (0x20):
  端口 = base_proto + (orig_port - base_orig_port)
  适用于 1:1 端口映射场景
```

---

## 20. SIP Helper 深度分析

SIP（Session Initiation Protocol）helper 实现于 `net/netfilter/nf_conntrack_sip.c`（共 1707 行），是连接跟踪中最复杂的 ALG 之一。

### SIP 协议与 NAT 的矛盾

SIP 在应用层消息中嵌入 IP 地址和端口信息，NAT 只修改 IP/TCP 头而不修改载荷，导致以下问题：

```
NAT 环境下 SIP 呼叫失败场景：

内网电话              NAT 路由器              SIP 服务器
192.168.1.10          203.0.113.1             sip.example.com
     |                     |                       |
     |---INVITE SIP:bob -->|----INVITE ----------->|
     | Via: 192.168.1.10   | Via: 192.168.1.10     | <-- 内网 IP 泄露！
     | Contact: sip:alice@ | （NAT 未修改载荷）    |
     |   192.168.1.10:5060 |                       |
     |                     |                       |
     |                     |<---200 OK-------------|
     |<----200 OK------    | Contact: sip:bob@...  |
     |                     |                       |
     | SDP: c=IN IP4       |                       |
     |   192.168.1.10      | <-- 内网 IP，外网无法连接 RTP！
     |   m=audio 5004      |                       |

SIP helper 解决方案：
  1. 识别 Via/Contact/SDP c=/m= 中的内网 IP
  2. 替换为 NAT 出口公网 IP
  3. 为 RTP 端口创建 expectation
  4. 修改 TCP/UDP 载荷后更新 L4 校验和
```

### SIP helper 注册多端口支持

```c
// nf_conntrack_sip.c:38-41
static unsigned short ports[MAX_PORTS];   /* 最多 8 个端口 */
static unsigned int ports_c;
module_param_array(ports, ushort, &ports_c, 0400);
/* 加载时：modprobe nf_conntrack_sip ports=5060,5061 */

/* 默认监听端口 5060（SIP） */
static struct nf_conntrack_helper sip[MAX_PORTS][2] __read_mostly;
/* [MAX_PORTS][2] = [端口数][IPv4/IPv6] */
```

### SIP 参数控制

```
sip_timeout (默认 SIP_TIMEOUT=3600s)：
  SIP 控制连接的超时时间

sip_direct_signalling (默认 1)：
  为 1 时：只接受 Via 头中记录的注册服务器发来的呼叫
  为 0 时：允许任意来源的 SIP 信令
  安全考量：防止外部随意建立 SIP 连接

sip_direct_media (默认 1)：
  为 1 时：RTP expectation 的对端必须是 SIP 信令的对端
  为 0 时：允许 RTP 来自第三方地址（媒体代理场景）

sip_external_media (默认 0)：
  允许 SDP 中指定的外部媒体端点（非信令方地址）
  适用于 B2BUA（Back-to-Back User Agent）场景
```

### ct_sip_parse_request 解析流程

```c
// nf_conntrack_sip.c:237-285
int ct_sip_parse_request(const struct nf_conn *ct,
                         const char *dptr, unsigned int datalen,
                         unsigned int *matchoff, unsigned int *matchlen,
                         union nf_inet_addr *addr, __be16 *port)
{
    /* 1. 跳过方法名（INVITE/REGISTER/BYE 等） */
    mlen = string_len(ct, dptr, limit, NULL);
    dptr += mlen;
    if (++dptr >= limit)
        return 0;

    /* 2. 在请求行中查找 "sip:" 前缀 */
    for (; dptr < limit - strlen("sip:"); dptr++) {
        if (*dptr == '\r' || *dptr == '\n')
            return -1;
        if (strncasecmp(dptr, "sip:", strlen("sip:")) == 0) {
            dptr += strlen("sip:");
            break;
        }
    }

    /* 3. 跳过 user info（user@ 部分） */
    if (!skp_epaddr_len(ct, dptr, limit, &shift))
        return 0;
    dptr += shift;

    /* 4. 解析地址和端口 */
    if (!sip_parse_addr(ct, dptr, &end, addr, limit, true))
        return -1;
    if (end < limit && *end == ':') {
        p = simple_strtoul(end + 1, (char **)&end, 10);
        if (p < 1024 || p > 65535)
            return -1;
        *port = htons(p);
    } else
        *port = htons(SIP_PORT);

    *matchoff = dptr - start;
    *matchlen = end - dptr;
    return 1;
}
```

### RTP Expectation 创建

SIP helper 为每个 SDP 媒体流创建两个 expectation（RTP + RTCP）：

```
SDP 解析并创建 expectation 流程：
  解析 c= 行 -> 获取媒体连接 IP
  解析 m=audio PORT -> 获取 RTP 端口

  创建 RTP expectation：
    exp_rtp = nf_ct_expect_alloc(ct)
    nf_ct_expect_init(exp_rtp, SIP_EXPECT_AUDIO,
                      l3num,
                      &saddr,           /* 信令源地址（或 ANY） */
                      &daddr,           /* SDP c= 地址 */
                      IPPROTO_UDP,
                      NULL,
                      &rtp_port)        /* SDP m= 端口 */

  创建 RTCP expectation（RTP 端口 + 1）：
    exp_rtcp = nf_ct_expect_alloc(ct)
    rtcp_port = htons(ntohs(rtp_port) + 1)
    nf_ct_expect_init(exp_rtcp, SIP_EXPECT_AUDIO,
                      l3num, &saddr, &daddr,
                      IPPROTO_UDP, NULL, &rtcp_port)

  注册：
    nf_ct_expect_related(exp_rtp, 0)
    nf_ct_expect_related(exp_rtcp, 0)
```

---

## 21. conntrack 超时管理系统

### 超时值来源优先级

每个连接的超时值按以下优先级确定：

```
优先级（高 -> 低）：

1. nf_conn_timeout 扩展（NF_CT_EXT_TIMEOUT）
   由 nftables conntrack timeout 策略指定：
     nft add ct timeout tcp-established {
         l3proto ip; protocol tcp;
         policy = { established : 120 }
     }
   通过 nf_ct_set_timeout() 绑定到连接

2. 网络命名空间级别的 sysctl 默认超时
   如 net.netfilter.nf_conntrack_tcp_timeout_established

3. 协议硬编码的默认值（编译时常量）
   如 tcp_timeouts[TCP_CONNTRACK_ESTABLISHED] = 5 DAYS
```

### nf_ct_set_timeout 实现

`nf_ct_set_timeout()`（`nf_conntrack_timeout.c:64-122`）：

```c
int nf_ct_set_timeout(struct net *net, struct nf_conn *ct,
                      u8 l3num, u8 l4num, const char *timeout_name)
{
    rcu_read_lock();
    h = rcu_dereference(nf_ct_timeout_hook);
    if (!h) {
        ret = -ENOENT;   /* timeout 模块未加载 */
        goto out;
    }

    timeout = h->timeout_find_get(net, timeout_name);
    if (!timeout) {
        pr_info_ratelimited("No such timeout policy \"%s\"\n", timeout_name);
        ret = -ENOENT;
        goto out;
    }

    /* 验证 L3/L4 协议类型匹配 */
    if (timeout->l3num != l3num) { ret = -EINVAL; goto err_put_timeout; }
    if (timeout->l4proto->l4proto != l4num) { ret = -EINVAL; goto err_put_timeout; }

    /* 为 ct 添加 timeout 扩展并绑定策略 */
    timeout_ext = nf_ct_timeout_ext_add(ct, timeout, GFP_ATOMIC);
    if (!timeout_ext) { ret = -ENOMEM; goto err_put_timeout; }

    rcu_read_unlock();
    return 0;
}
```

### nf_ct_untimeout：解绑超时策略

当 timeout 对象被删除时，所有引用它的连接需要解绑（`nf_conntrack_timeout.c:45-53`）：

```c
void nf_ct_untimeout(struct net *net, struct nf_ct_timeout *timeout)
{
    struct nf_ct_iter_data iter_data = {
        .net  = net,
        .data = timeout,
    };
    /* 遍历所有连接，清除对该 timeout 对象的引用 */
    nf_ct_iterate_cleanup_net(untimeout, &iter_data);
}
```

`untimeout()` 回调将 `timeout_ext->timeout` 设为 NULL，使该连接退回到使用默认超时。

### 超时刷新与 IPS_FIXED_TIMEOUT

```c
// nf_conntrack_core.c:2097-2115（__nf_ct_refresh_acct 简化）
void __nf_ct_refresh_acct(struct nf_conn *ct, ..., u32 extra_jiffies)
{
    /* IPS_FIXED_TIMEOUT：不刷新超时（NAT clash / 硬件 offload） */
    if (test_bit(IPS_FIXED_TIMEOUT_BIT, &ct->status))
        goto acct;

    /* extra_jiffies 是相对值，加上当前时间得到绝对过期时刻 */
    if (nf_ct_is_confirmed(ct))
        extra_jiffies += nfct_time_stamp;

    if (READ_ONCE(ct->timeout) != extra_jiffies)
        WRITE_ONCE(ct->timeout, extra_jiffies);
acct:
    /* 更新流量统计（若启用了 acct 扩展） */
}
```

### jiffies 回绕处理

连接跟踪使用 u32 存储超时时间戳（jiffies32），使用有符号 s32 做差运算：

```
超时判断：
  s32 remaining = (s32)(ct->timeout - nfct_time_stamp)
  if (remaining <= 0): 已过期

jiffies 是 unsigned long，在 32 位系统约 497 天回绕一次
在 64 位系统则几乎不会回绕（几十年量级）

ct->timeout 使用 u32（而不是 unsigned long），在所有平台行为一致：
  最大支持约 248 天的超时（2^31 / HZ）
  TCP ESTABLISHED 的 5 天超时（432000s）完全在安全范围内

jiffies32 技巧（arch/x86/include/asm/timer.h 等）：
  #define nfct_time_stamp ((u32)(jiffies))
  直接截断为 32 位，依赖有符号减法处理回绕
```

---

## 22. nf_flow_table 快速路径详解

### flow_offload_alloc 详解

`flow_offload_alloc()`（`nf_flow_table_core.c:53`）创建 flow offload 条目：

```c
struct flow_offload *flow_offload_alloc(struct nf_conn *ct)
{
    if (unlikely(nf_ct_is_dying(ct)))
        return NULL;

    flow = kmem_cache_zalloc(flow_offload_cachep, GFP_ATOMIC);
    refcount_inc(&ct->ct_general.use);   /* flow 持有 ct 引用 */
    flow->ct = ct;

    /* 填充两个方向的 tuple */
    flow_offload_fill_dir(flow, FLOW_OFFLOAD_DIR_ORIGINAL);
    flow_offload_fill_dir(flow, FLOW_OFFLOAD_DIR_REPLY);

    /* 继承 ct 的 NAT 状态 */
    if (ct->status & IPS_SRC_NAT)
        __set_bit(NF_FLOW_SNAT, &flow->flags);
    if (ct->status & IPS_DST_NAT)
        __set_bit(NF_FLOW_DNAT, &flow->flags);
}
```

### flow_offload_fill_dir 填充路由缓存

`flow_offload_fill_dir()`（`nf_flow_table_core.c:22-51`）将 conntrack tuple 转换为 flow 格式，并**预缓存路由信息**以避免每包查路由：

```c
static void
flow_offload_fill_dir(struct flow_offload *flow,
                      enum flow_offload_tuple_dir dir)
{
    struct flow_offload_tuple *ft = &flow->tuplehash[dir].tuple;
    struct nf_conntrack_tuple *ctt = &flow->ct->tuplehash[dir].tuple;

    ft->dir = dir;

    /* 复制 L3 地址（NAT 后的地址） */
    switch (ctt->src.l3num) {
    case NFPROTO_IPV4:
        ft->src_v4 = ctt->src.u3.in;
        ft->dst_v4 = ctt->dst.u3.in;
        break;
    case NFPROTO_IPV6:
        ft->src_v6 = ctt->src.u3.in6;
        ft->dst_v6 = ctt->dst.u3.in6;
        break;
    }

    ft->l3proto = ctt->src.l3num;
    ft->l4proto = ctt->dst.protonum;

    /* 复制端口（NAT 后的端口） */
    switch (ctt->dst.protonum) {
    case IPPROTO_TCP:
    case IPPROTO_UDP:
        ft->src_port = ctt->src.u.tcp.port;
        ft->dst_port = ctt->dst.u.tcp.port;
        break;
    }
    /* 路由缓存在 flow_offload_route_init() 中单独填充 */
}
```

### 软件快速路径执行流程

`nf_flow_offload_ip_hook()`（`nf_flow_table_ip.c`）实现 IPv4 软件快速路径：

```
PRE_ROUTING 或 FORWARD hook 触发
  |
  v
nf_flow_offload_ip_hook()
  |
  +--> rhashtable_lookup_fast() 查找 flow
  |      key = (src_ip, dst_ip, src_port, dst_port, proto, iifidx)
  |
  +--> 未命中 --> return NF_ACCEPT（正常 netfilter 路径）
  |
  +--> 命中：检查流状态
  |    |
  |    +--> NF_FLOW_TEARDOWN 或 NF_FLOW_CLOSING
  |    |      --> return NF_ACCEPT（让 conntrack 处理连接关闭）
  |    |
  |    +--> 正常流量：
  |         |
  |         +--> nf_flow_offload_ip_check()
  |         |      验证 IP 头（TTL >= 2，否则需要 ICMP TTL exceed）
  |         |
  |         +--> ip_decrease_ttl(iph)  TTL -= 1
  |         |
  |         +--> 执行 NAT（若需要）：
  |         |      nf_flow_snat_ip/nf_flow_dnat_ip
  |         |      修改 src/dst IP 和端口
  |         |      增量更新 IP/TCP 校验和
  |         |
  |         +--> 修改以太网帧（MAC 头替换）
  |         |      eth_hdr(skb)->h_dest = flow->h_dest（预缓存）
  |         |      eth_hdr(skb)->h_source = out->dev_addr
  |         |
  |         +--> 刷新 flow->timeout
  |         |
  |         +--> 发送包：
  |                xmit_type == FLOW_OFFLOAD_XMIT_NEIGH:
  |                  dst_neigh_output()（走邻居子系统）
  |                xmit_type == FLOW_OFFLOAD_XMIT_DIRECT:
  |                  dev_queue_xmit()（直接发送，最快）
  |
  v
return NF_STOLEN  (包已被 flow table 处理)
```

### flow table GC 流程

`nf_flow_table_gc_work()`（`nf_flow_table_core.c` 中）定期检查流的有效性：

```
GC 检查条件（任一满足则触发 teardown）：
  1. nf_ct_is_dying(flow->ct)     -- ct 正在被删除
  2. flow->timeout 过期             -- 流超时
  3. 路由发生变化（dst cookie 不匹配）
  4. TCP 连接关闭（见到 FIN/RST）
  5. 硬件 offload 失败

teardown 流程：
  __set_bit(NF_FLOW_TEARDOWN, &flow->flags)
  --> 下一个包经过 nf_flow_offload_ip_hook() 时：
      检测到 TEARDOWN -> NF_ACCEPT（回退到完整处理路径）
  --> conntrack 接管连接关闭处理
  --> nf_flow_table_cleanup() 从 rhashtable 删除 flow
  --> ct->status 清除 IPS_OFFLOAD/IPS_HW_OFFLOAD
  --> flow->ct 引用计数减少（nf_ct_put）
```

---

## 23. Conntrack Zone 隔离机制

### Zone 的典型应用场景

```
场景 1：VRF（虚拟路由转发）隔离
  eth0 (vrf-red)  ---> zone 1
  eth1 (vrf-blue) ---> zone 2
  同一五元组的连接在不同 zone 中独立跟踪，互不干扰

场景 2：负载均衡回包
  客户端 -> 负载均衡器 -> 后端 A（zone 10）
                       -> 后端 B（zone 20）
  回包五元组相同，zone 不同，避免连接条目混淆

场景 3：Docker/Kubernetes 网络
  不同容器网络使用不同 zone，实现网络隔离
  同时允许主机侧和容器侧各自的 NAT 连接跟踪
```

### Zone 的内存开销

Zone 支持通过 `CONFIG_NF_CONNTRACK_ZONES` 编译选项控制。启用时，`nf_conn` 增加 `struct nf_conntrack_zone zone` 字段（4 字节），哈希计算时额外混入 zone ID。

### Zone 感知的 ct 查找

`nf_ct_zone_equal()` 是 zone 匹配的核心检查：

```c
static inline bool
nf_ct_zone_equal(const struct nf_conn *ct,
                 const struct nf_conntrack_zone *zone,
                 enum ip_conntrack_dir dir)
{
#ifdef CONFIG_NF_CONNTRACK_ZONES
    return nf_ct_zone_id(nf_ct_zone(ct), dir) ==
           nf_ct_zone_id(zone, dir);
#else
    return true;
#endif
}
```

在 `nf_ct_key_equal()` 中（`nf_conntrack_core.c:685-699`），zone 匹配是查找成功的必要条件之一：

```c
return nf_ct_tuple_equal(tuple, &h->tuple) &&
       nf_ct_zone_equal(ct, zone, NF_CT_DIRECTION(h)) &&
       nf_ct_is_confirmed(ct) &&
       net_eq(net, nf_ct_net(ct));
```

---

## 24. nf_conn 内存布局与 SLAB 管理

### nf_conntrack_cachep 的特殊对齐

`nf_conn` SLAB 的对齐要求来自 `skb->_nfct` 的编码方式：

```
skb->_nfct 编码（nf_conntrack.h）：
  低 3 位：ip_conntrack_info 枚举值（0-7）
  高位：nf_conn 指针

要求：nf_conn 地址至少 8 字节对齐
  NFCT_INFOMASK = 7UL（二进制：111）
  NFCT_PTRMASK  = ~7UL（高位掩码）

SLAB 对齐参数：
  kmem_cache_create("nf_conntrack",
      sizeof(struct nf_conn),
      NFCT_INFOMASK + 1,   /* align = 8 */
      ...)
```

### __nfct_init_offset 作用

`struct { } __nfct_init_offset` 是零大小结构体，作为 `memset_after()` 的边界：

```c
// nf_conntrack_core.c:1702
memset_after(ct, 0, __nfct_init_offset);
```

等价于：

```c
memset((char *)ct + offsetofend(struct nf_conn, __nfct_init_offset),
       0,
       sizeof(*ct) - offsetofend(struct nf_conn, __nfct_init_offset));
```

__nfct_init_offset 之前的字段（tuplehash、status、ct_net、nat_bysource）已经在分配时单独初始化，不需要 memset。

### nf_conntrack_free 中的 NAT 清理

`nf_conntrack_free()`（`nf_conntrack_core.c:1726`）在释放 ct 前处理 NAT 状态：

```c
void nf_conntrack_free(struct nf_conn *ct)
{
    WARN_ON(refcount_read(&ct->ct_general.use) != 0);

    if (ct->status & IPS_SRC_NAT_DONE) {
        /* 从 nf_nat_bysource 哈希中移除此 ct */
        rcu_read_lock();
        nat_hook = rcu_dereference(nf_nat_hook);
        if (nat_hook)
            nat_hook->remove_nat_bysrc(ct);
        rcu_read_unlock();
    }

    kfree(ct->ext);
    kmem_cache_free(nf_conntrack_cachep, ct);

    /* 更新命名空间计数器 */
    smp_mb__before_atomic();
    atomic_dec(&cnet->count);
}
```

### SLAB_TYPESAFE_BY_RCU 安全模式

```
SLAB_TYPESAFE_BY_RCU 的关键规则：

1. 不能在 RCU read-lock 外通过裸指针访问对象
2. 获取引用计数必须使用 refcount_inc_not_zero()（原子 CAS）
3. 引用计数增加后必须有内存屏障 smp_acquire__after_ctrl_dep()
4. 必须重新验证对象身份（tuple/zone/net 等字段）

典型的 RCU 安全访问模式（nf_conntrack_core.c:780-800）：

h = ____nf_conntrack_find(net, zone, tuple, hash);
if (h) {
    ct = nf_ct_tuplehash_to_ctrack(h);
    if (likely(refcount_inc_not_zero(&ct->ct_general.use))) {
        /* 屏障：确保后续读取看到有效内容 */
        smp_acquire__after_ctrl_dep();

        if (likely(nf_ct_key_equal(h, tuple, zone, net)))
            return h;   /* 成功获取 ct */

        /* 对象被 SLAB 重用了，放弃 */
        nf_ct_put(ct);
    }
    h = NULL;
}
```

---

## 25. NAT Clash 冲突解决机制

### 冲突的根本原因

在 SMP 系统中，两个不同 CPU 可以同时处理来自同一连接的两个数据包（如 TCP 重传），都创建 `nf_conn` 并到达 `__nf_conntrack_confirm()` 尝试插入哈希表。

### nf_ct_resolve_clash 三级处理

```
第一级：__nf_ct_resolve_clash()（精确匹配）

  条件：winner ct 和 loser ct 的双向 tuple 完全相同
  处理：
    - skb 关联到 winner ct（nf_ct_set）
    - loser ct 引用计数不增加，等待被释放
    - 流量统计（若有 acct 扩展）从 loser 合并到 winner
    - 返回 NF_ACCEPT：包正常通过，使用 winner 跟踪

  实现（nf_conntrack_core.c:1066-1101）：
    if (nf_ct_match(ct, loser_ct)) {
        nf_ct_acct_merge(ct, ctinfo, loser_ct);
        nf_ct_put(loser_ct);
        nf_ct_set(skb, ct, ctinfo);
        return NF_ACCEPT;
    }

第二级：nf_ct_resolve_clash_harder()（UDP 宽容模式）

  条件：l4proto->allow_clash == true（如 UDP）
        REPLY 方向没有冲突（只有 ORIGINAL 方向冲突）

  处理：
    - loser ct 以"假插入"方式插入 ORIGINAL 方向
      hlist_nulls_add_fake(&loser_ct->tuplehash[IP_CT_DIR_ORIGINAL].hnnode)
    - loser ct 正常插入 REPLY 方向桶
    - loser ct 设置 IPS_NAT_CLASH | IPS_FIXED_TIMEOUT
    - loser ct 超时设为 1 秒（nfct_time_stamp + HZ）
    - 效果：loser ct 可以处理回包，但对正向包不可见
            1 秒后自动消失

  实现（nf_conntrack_core.c:1104-1133）

第三级：Drop

  条件：以上均失败
  处理：
    NF_CT_STAT_INC(net, drop)
    NF_CT_STAT_INC(net, insert_failed)
    return NF_DROP
```

### IPS_NAT_CLASH 的特殊行为

```
IPS_NAT_CLASH 标志的效果：

1. conntrack -L / ctnetlink 迭代时不可见
   hlist_nulls_add_fake() 使 ORIGINAL 方向的哈希节点
   指向自身（fake），不会出现在正常遍历中

2. UDP tracker 不会将其升级为 ASSURED
   避免占用资源超过 1 秒

3. 接到 REPLY 方向包时：
   IPS_SEEN_REPLY 设置
   由于是 REPLY 方向，正常处理即可
   连接自然消亡（1 秒超时）
```

---

## 26. TCP 序号调整（SeqAdj）机制

### 序号调整的触发场景

序号调整（SeqAdj）在以下场景必须启用：

```
场景 1：FTP 主动/被动模式的载荷修改
  NAT 将内网 IP（如 192.168.1.10）替换为公网 IP（203.0.113.1）
  字符串长度变化：原 16 字节 -> 新 12 字节，差值 -4
  后续所有 TCP 包的 seq/ack 需减去 4

场景 2：SIP 信令修改（SIP helper + NAT）
  Via 头、Contact 头、SDP c= 行中的 IP 被替换
  每次替换可能改变长度，累积偏移

场景 3：IRC DCC 助手
  DCC 命令中嵌入 IP:PORT，替换后长度变化

共同特征：
  ALG helper 修改了 TCP 载荷的长度（nf_nat_mangle_tcp_packet）
  导致后续包的 TCP seq/ack 相对于对端期望的值发生偏移
```

### nf_conn_seqadj 数据结构

```c
// include/net/netfilter/nf_conntrack_seqadj.h
struct nf_ct_seqadj {
    u32  correction_pos;  /* 触发调整的 TCP seq 位置 */
    s32  offset_before;   /* correction_pos 之前累积的偏移 */
    s32  offset_after;    /* correction_pos 之后的偏移 */
};

struct nf_conn_seqadj {
    struct nf_ct_seqadj seq[IP_CT_DIR_MAX];
};
```

### 序号调整更新逻辑

当 NAT helper 修改载荷时（`nf_nat_mangle_tcp_packet` 调用 `nf_ct_seqadj_set()`）：

```
设 old_len = 原始载荷片段长度
设 new_len = 替换后载荷片段长度
设 delta   = new_len - old_len（正值 = 变长，负值 = 缩短）
设 pos     = 当前 TCP seq（该替换发生的位置）

更新规则：
  if pos > seqadj->correction_pos:
    /* 新的修改发生在上次记录点之后 */
    seqadj->offset_before = seqadj->offset_after
    seqadj->correction_pos = pos
  seqadj->offset_after += delta
```

### 序号调整应用

在每个 TCP 包经过时（`nf_ct_seq_adjust()`）：

```
对于 ORIGINAL 方向的包（发送方）：
  if seq after correction_pos:
    new_seq  = old_seq  + seqadj[ORIGINAL].offset_after
  else:
    new_seq  = old_seq  + seqadj[ORIGINAL].offset_before

对于 REPLY 方向的包（应答方）：
  ACK 号需要减去发送方的偏移：
  if ack_seq after correction_pos:
    new_ack = old_ack - seqadj[ORIGINAL].offset_after
  else:
    new_ack = old_ack - seqadj[ORIGINAL].offset_before

双向的序号调整独立进行：
  ORIGINAL 方向包：修改 seq，用 ORIGINAL seqadj
  REPLY 方向包：修改 ack_seq，用 ORIGINAL seqadj（取反）
              修改 seq，用 REPLY seqadj
              修改 ack_seq，用 REPLY seqadj（取反）
```

---

## 27. conntrack 与 nftables 集成

### nf_conn 模板（IPS_TEMPLATE_BIT）

nftables 使用模板 ct 在首包确定连接属性（helper、zone、timeout 等），定义于 `nf_conntrack_core.c:523`：

```c
struct nf_conn *nf_ct_tmpl_alloc(struct net *net,
                                 const struct nf_conntrack_zone *zone,
                                 gfp_t flags)
{
    /* 分配小对象（模板不需要 SLAB_TYPESAFE_BY_RCU） */
    tmpl = kzalloc(sizeof(*tmpl) + NFCT_INFOMASK, flags);
    /* 地址对齐到 NFCT_INFOMASK+1 */
    tmpl = (struct nf_conn *)NFCT_ALIGN((unsigned long)p);

    tmpl->status = IPS_TEMPLATE;   /* 标记为模板，不参与普通查找 */
    write_pnet(&tmpl->ct_net, net);
    nf_ct_zone_add(tmpl, zone);
    refcount_set(&tmpl->ct_general.use, 1);
    return tmpl;
}
```

模板的生命周期：
1. nftables 规则匹配时，通过 `nft_ct_helper_set_obj_eval()` 等在 skb 上关联模板 ct
2. `nf_conntrack_in()` 检测到 skb 携带模板（`nf_ct_is_template(tmpl)`）
3. 创建真实 ct 时从模板继承属性（helper、timeout、zone 等）
4. 真实 ct 确认后，模板 ct 的引用释放

### nftables ct 表达式与 conntrack 字段

```
ct 表达式支持读取的字段（nftables 侧）：

ct state  -> ctinfo 转换为 NEW/ESTABLISHED/RELATED/UNTRACKED
ct status -> IPS_* 位图
ct mark   -> nf_conn.mark
ct expiration -> nf_ct_expires(ct) 剩余秒数
ct helper -> nfct_help(ct)->helper->name
ct l3proto -> ct->tuplehash[ORIG].tuple.src.l3num
ct saddr/daddr -> tuple IP 地址
ct proto  -> tuple 协议号
ct sport/dport -> tuple 端口
ct bytes/packets -> nf_conn_acct 扩展
ct id     -> nf_ct_get_id(ct)（唯一标识符）
ct zone   -> nf_ct_zone(ct)->id

ct 表达式支持写入的字段：
ct mark   -> 修改 nf_conn.mark（用于 connmark）
ct zone   -> 只能在 ct 未确认前修改
```

### nftables flowtable 与 conntrack 的协作

```
nftables flowtable 依赖 conntrack 作为前置条件：

配置示例：
  table inet nat {
      flowtable ft {
          hook ingress priority filter
          devices = { eth0, eth1 }
      }

      chain forward {
          type filter hook forward priority filter
          ip protocol { tcp, udp } flow add @ft
      }
  }

工作流程：
  第 1 包（NEW）：
    --> conntrack 建立 ct
    --> nftables 规则匹配 NEW 状态，创建 flow 条目加入 ft
    --> ct->status |= IPS_OFFLOAD

  后续包（ESTABLISHED）：
    --> 先到达 ingress hook（NF_NETDEV_INGRESS）
    --> nf_flow_table_hook 查找 flowtable
    --> 命中：直接转发，跳过 conntrack/NAT hooks
    --> 未命中：正常 netfilter 路径

  连接关闭（TCP FIN/RST 或超时）：
    --> 若通过快速路径：flow table 检测 TCP flags
        nf_flow_table_tcp_check() 检查 TCP state
    --> NF_FLOW_CLOSING -> NF_FLOW_TEARDOWN
    --> 回退到普通路径，让 conntrack 处理关闭
```

---

## 28. IPv6 连接跟踪特殊处理

### ICMPv6 类型处理

ICMPv6 比 ICMPv4 更复杂，因为它同时用于控制功能（邻居发现、路由通告）和错误报告：

```
ICMPv6 类型与连接跟踪处理：

type 128 (Echo Request) / type 129 (Echo Reply):
  双向关联，使用 identifier 作为"端口"（类似 ICMPv4）
  正常跟踪为 NEW/ESTABLISHED

type 135 (Neighbor Solicitation) / type 136 (Neighbor Advertisement):
  NDP 消息，不需要跟踪
  在 nf_conntrack_proto_icmpv6.c 中标记为 INVALID 或特殊处理

type 1-127 (错误消息，如 type 3 Destination Unreachable):
  内嵌原始数据包的 IP 头
  需要关联到被错误引用的连接
  通过 nf_conntrack_handle_icmp() 处理（与 ICMPv4 类似）

type 133-137 (路由器/邻居发现):
  不跟踪（conntrack 配置为不处理这些类型）
```

### IPv6 分片处理

```
IPv6 分片与 conntrack 的关系：

IPv6 不允许中间路由器分片（与 IPv4 不同）
分片只在源端进行，使用 Fragment Extension Header

conntrack 策略：
  nf_defrag_ipv6 模块注册在 PREROUTING 高优先级 hook
  在 conntrack 之前重组所有 IPv6 分片
  确保 conntrack 总是看到完整数据包

分片头（Fragment Header，NextHeader=44）：
  ipv6_skip_exthdr() 在 nf_conntrack_core.c:384 中跳过它
  frag_off 非零（非首片）-> conntrack 无法提取 L4 信息 -> INVALID
  frag_off == 0（首片）-> 正常处理
```

### IPv6 NAT 的校验和更新

IPv6 中 TCP/UDP 校验和是强制的（ICMPv6 也包含伪头），NAT 修改 IP 地址时必须更新校验和：

```
IPv4 校验和更新：
  IP 头有自己的校验和
  TCP/UDP 伪头包含 src/dst IP -> 修改 IP 时更新 TCP/UDP checksum
  增量算法：
    new_cksum = old_cksum - old_addr + new_addr（16 位补码运算）

IPv6 校验和更新：
  IPv6 头本身无校验和
  TCP/UDP/ICMPv6 伪头包含 src/dst IPv6 地址（各 16 字节）
  增量更新需要处理 4 个 32 位字（128 位地址）
  通过 inet_proto_csum_replace16() 实现
```

---

## 29. conntrack 事件子系统（ecache）

### 事件发布与订阅模型

conntrack 事件系统基于 nfnetlink（`NFNL_SUBSYS_CTNETLINK`），用户空间通过 `conntrack -E` 订阅：

```
内核侧事件发布路径：
  状态变化 --> nf_conntrack_event_cache(event, ct)
    --> 缓存到 per-CPU ecache
    --> 软中断退出时批量发送

用户空间订阅：
  socket(AF_NETLINK, SOCK_RAW, NETLINK_NETFILTER)
  绑定到 NFNLGRP_CONNTRACK_NEW / UPDATE / DESTROY 组播组

libnetfilter_conntrack 封装：
  nfct_callback_register2(h, NFCT_T_ALL, callback, NULL)
  nfct_catch(h)  -> select() + recv() + 解析 nlmsg
```

### 事件类型与触发点

```
事件                触发位置                           场景
IPCT_NEW           __nf_conntrack_confirm()            首包确认
IPCT_RELATED       __nf_conntrack_confirm()            关联连接确认
IPCT_DESTROY       nf_ct_delete()                     连接超时或被删除
IPCT_REPLY         nf_conntrack_in()                  首次见到回包
IPCT_ASSURED       conntrack TCP状态机                 TCP ESTABLISHED
IPCT_PROTOINFO     nf_conntrack_proto_tcp_packet()    TCP 状态变化
IPCT_HELPER        nf_ct_helper_ext_add()             helper 关联
IPCT_MARK          nf_connmark target                 connmark 修改
IPCT_LABEL         connlabel target                   标签修改
```

### 事件缓存（ecache）扩展

`NF_CT_EXT_ECACHE` 扩展存储待发送的事件（`nf_conntrack_ecache.h`）：

```c
struct nf_conntrack_ecache {
    struct nf_conn *ct;       /* 关联的 ct */
    unsigned short events;    /* 待发送的事件位图 */
    unsigned short missed;    /* 上次发送失败，需要重发的事件 */
    unsigned int portid;      /* 触发事件的进程端口 ID */
    int report;               /* 是否报告（0=仅 DESTROY 时报告） */
};
```

`nf_conntrack_event_cache()` 不立即发送，而是 OR 到 `ecache->events`，在软中断结束时统一处理，减少系统调用和上下文切换。

### DESTROY 事件的可靠传递

连接销毁事件不能丢失。失败时 ct 加入 `dying_list`，后台工作队列重试：

```c
// nf_conntrack_core.c:644-682（nf_ct_delete 简化）
bool nf_ct_delete(struct nf_conn *ct, u32 portid, int report)
{
    if (test_and_set_bit(IPS_DYING_BIT, &ct->status))
        return false;   /* 已在删除流程中 */

    /* 记录销毁时间戳（若有 tstamp 扩展） */
    tstamp = nf_conn_tstamp_find(ct);
    if (tstamp)
        tstamp->stop = ktime_get_real_ns();

    /* 尝试发送 DESTROY 事件 */
    if (nf_conntrack_event_report(IPCT_DESTROY, ct, portid, report) < 0) {
        /* 发送失败（netlink 缓冲区满等）：
         * 加入 dying_list 等待后台重试 */
        nf_ct_helper_destroy(ct);
        local_bh_disable();
        __nf_ct_delete_from_lists(ct);
        nf_ct_add_to_ecache_list(ct);  /* 加入 dying_list */
        local_bh_enable();
        nf_conntrack_ecache_work(net, NFCT_ECACHE_DESTROY_FAIL);
        return false;  /* ct 还未释放，等待重试 */
    }

    /* 正常删除路径 */
    nf_ct_delete_from_lists(ct);
    nf_ct_put(ct);
    return true;
}
```

---

## 30. 参考源码位置汇总

| 文件 | 主要内容 |
|------|----------|
| `include/net/netfilter/nf_conntrack.h` | `nf_conn` 结构、核心 API |
| `include/net/netfilter/nf_conntrack_tuple.h` | `nf_conntrack_tuple`、`tuple_hash` |
| `include/uapi/linux/netfilter/nf_conntrack_common.h` | `ip_conntrack_info`、`IPS_*` 状态位 |
| `include/net/netfilter/nf_conntrack_l4proto.h` | L4 协议接口 |
| `include/net/netfilter/nf_conntrack_helper.h` | helper/ALG 接口 |
| `include/net/netfilter/nf_conntrack_expect.h` | expectation 结构 |
| `include/net/netfilter/nf_conntrack_extend.h` | 扩展机制 |
| `include/net/netfilter/nf_nat.h` | NAT API |
| `include/net/netfilter/nf_flow_table.h` | flow offload 结构 |
| `net/netfilter/nf_conntrack_core.c` | 核心实现（哈希、GC、confirm、alloc） |
| `net/netfilter/nf_conntrack_proto_tcp.c` | TCP 状态机、序号跟踪 |
| `net/netfilter/nf_nat_core.c` | NAT 核心（setup_info、packet） |
| `net/netfilter/nf_nat_masquerade.c` | MASQUERADE 实现 |
| `net/netfilter/nf_conntrack_ftp.c` | FTP ALG helper |
| `net/netfilter/nf_conntrack_sip.c` | SIP ALG helper |
| `net/netfilter/nf_conntrack_timeout.c` | 超时策略管理 |
| `net/netfilter/nf_flow_table_core.c` | flow offload 核心 |
| `net/netfilter/nf_flow_table_ip.c` | IP 层快速路径 |

### 关键函数速查表

| 函数 | 文件:行号 | 功能 |
|------|-----------|------|
| `nf_conntrack_in()` | `nf_conntrack_core.c:2011` | conntrack 主入口 |
| `resolve_normal_ct()` | `nf_conntrack_core.c:1863` | 查找/创建连接 |
| `init_conntrack()` | `nf_conntrack_core.c:1758` | 新建 nf_conn |
| `__nf_conntrack_confirm()` | `nf_conntrack_core.c:1201` | 确认连接，插入哈希 |
| `nf_ct_delete()` | `nf_conntrack_core.c:644` | 删除连接 |
| `nf_conntrack_free()` | `nf_conntrack_core.c:1726` | 释放 nf_conn 内存 |
| `____nf_conntrack_find()` | `nf_conntrack_core.c:734` | 哈希表查找（RCU） |
| `hash_conntrack_raw()` | `nf_conntrack_core.c:210` | SipHash 计算 |
| `nf_ct_invert_tuple()` | `nf_conntrack_core.c:431` | 反转 tuple 方向 |
| `nf_ct_get_tuplepr()` | `nf_conntrack_core.c:416` | 从 skb 提取 tuple |
| `gc_worker()` | `nf_conntrack_core.c:1513` | GC 工作函数 |
| `early_drop()` | `nf_conntrack_core.c:1466` | 压力下的连接回收 |
| `nf_nat_setup_info()` | `nf_nat_core.c:770` | 设置 NAT 映射 |
| `nf_nat_packet()` | `nf_nat_core.c:866` | 逐包地址转换 |
| `get_unique_tuple()` | `nf_nat_core.c:694` | 查找唯一映射元组 |
| `find_appropriate_src()` | `nf_nat_core.c:465` | 查找已有 SNAT 映射 |
| `nf_nat_masquerade_ipv4()` | `nf_nat_masquerade.c:27` | MASQUERADE 实现 |
| `nf_ct_set_timeout()` | `nf_conntrack_timeout.c:64` | 设置自定义超时 |
| `nf_ct_untimeout()` | `nf_conntrack_timeout.c:45` | 解绑超时策略 |
| `flow_offload_alloc()` | `nf_flow_table_core.c:53` | 创建 flow offload 条目 |
| `nf_ct_resolve_clash()` | `nf_conntrack_core.c:1168` | 哈希冲突解决 |
| `nf_ct_tmpl_alloc()` | `nf_conntrack_core.c:523` | 分配 ct 模板 |
| `nf_conntrack_lock()` | `nf_conntrack_core.c:104` | 分段锁（快速路径） |
| `nf_conntrack_all_lock()` | `nf_conntrack_core.c:161` | 全局锁（resize 用） |


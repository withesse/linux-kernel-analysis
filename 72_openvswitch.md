# Linux 内核 OpenvSwitch（OVS）数据面深度分析

> 基于 Linux 内核源码，主要分析文件：
> - `net/openvswitch/datapath.c`
> - `net/openvswitch/datapath.h`
> - `net/openvswitch/flow.h`
> - `net/openvswitch/flow_table.h`
> - `net/openvswitch/flow_table.c`
> - `net/openvswitch/actions.c`
> - `net/openvswitch/conntrack.c`
> - `net/openvswitch/flow_netlink.c`
> - `net/openvswitch/vport-netdev.c`
> - `net/openvswitch/vport.h`
> - `net/openvswitch/meter.h`
> - `net/openvswitch/drop.h`

---

## 目录

1. [OVS 整体架构](#1-ovs-整体架构)
2. [核心数据结构](#2-核心数据结构)
3. [流表管理：flow_table](#3-流表管理flow_table)
4. [流缓存：mask_cache（SMC）与 EMC 替代方案](#4-流缓存mask_cache与流查找加速)
5. [数据包处理主路径](#5-数据包处理主路径)
6. [Action 执行引擎](#6-action-执行引擎)
7. [Netlink 接口与用户态通信](#7-netlink-接口与用户态通信)
8. [Upcall 机制](#8-upcall-机制)
9. [Connection Tracking 集成](#9-connection-tracking-集成)
10. [TC Offload 与硬件卸载路径](#10-tc-offload-与硬件卸载路径)
11. [锁机制与并发模型](#11-锁机制与并发模型)
12. [性能统计](#12-性能统计)
13. [vport 子系统深度分析](#13-vport-子系统深度分析)
14. [隧道封装：VxLAN / GRE / Geneve](#14-隧道封装vxlan--gre--geneve)
15. [Meter 限速子系统](#15-meter-限速子系统)
16. [丢包原因追踪：drop.h 与 dropreason 框架](#16-丢包原因追踪droph-与-dropreason-框架)
17. [MegaFlow 缓存深度解析](#17-megaflow-缓存深度解析)
18. [OVS 模块初始化与注销流程](#18-ovs-模块初始化与注销流程)
19. [网络命名空间支持](#19-网络命名空间支持)
20. [OVS-DPDK vs 内核 OVS 性能对比](#20-ovs-dpdk-vs-内核-ovs-性能对比)
21. [TC Offload 与 OVS 硬件卸载深度分析](#21-tc-offload-与-ovs-硬件卸载深度分析)
22. [OVS 与 eBPF 新方向](#22-ovs-与-ebpf-新方向)
23. [OVS 调试与可观测性](#23-ovs-调试与可观测性)
24. [常见性能问题与调优](#24-常见性能问题与调优)
25. [附录：关键代码位置速查](#25-附录关键代码位置速查)

---

## 1. OVS 整体架构

Open vSwitch 采用典型的用户态控制面 + 内核数据面分离架构。

```
+------------------------------------------------------------------+
|                        用户态 (User Space)                        |
|                                                                  |
|  +-------------------+         +---------------------------+     |
|  |    ovs-vswitchd   |<------->|        OVSDB              |     |
|  |  (控制/管理进程)   |  OVSDB  |  (配置数据库, JSON-RPC)   |     |
|  |                   |  协议    |                           |     |
|  +--------+----------+         +---------------------------+     |
|           |                                                       |
|           | Generic Netlink (OVS_FLOW_FAMILY / OVS_PACKET_FAMILY)|
|           | 流规则增删改查 / upcall 消息接收                       |
+-----------|------------------------------------------------------+
            |
============|===  内核态边界  ========================================
            |
+-----------|------------------------------------------------------+
|           v                       内核态 (Kernel Space)          |
|  +-------------------+                                           |
|  |  Generic Netlink  |  OVS_DP_FAMILY / OVS_FLOW_FAMILY         |
|  |  genl_family 注册  |  OVS_PACKET_FAMILY / OVS_VPORT_FAMILY   |
|  +--------+----------+                                           |
|           |                                                       |
|           v                                                       |
|  +-------------------+    查流    +-------------------------+     |
|  |     datapath      |---------->|       flow_table        |     |
|  |  (struct datapath)|           | (struct flow_table)     |     |
|  |                   |           |  - table_instance (ti)  |     |
|  |  stats_percpu     |           |  - mask_array           |     |
|  |  ports hash tbl   |           |  - mask_cache (SMC)     |     |
|  |  meter_tbl        |           +-------------------------+     |
|  +---+----+----------+                                           |
|      |    |                                                       |
|      |    | 命中: ovs_execute_actions()                          |
|      |    | 未命中: ovs_dp_upcall() -> Netlink -> vswitchd        |
|      |    |                                                       |
|  +---v----v----------+                                           |
|  |    vport 子系统    |  netdev / internal / tunnel (GRE/VxLAN)  |
|  |  (struct vport)   |                                           |
|  +-------------------+                                           |
+------------------------------------------------------------------+
```

### 架构三层

| 层次 | 组件 | 作用 |
|------|------|------|
| 配置层 | OVSDB + ovsdb-server | 存储网桥、端口、流策略配置 |
| 控制层 | ovs-vswitchd | 将 OVSDB 配置转换为流规则，通过 Netlink 下发内核；接收 upcall 生成新流规则 |
| 数据层 | OVS 内核模块 | 快速路径：流表查找 + action 执行；慢路径：upcall 上送 vswitchd |

### 1.1 内核模块文件目录结构

`net/openvswitch/` 目录共包含以下源文件（参见 `net/openvswitch/Makefile`）：

```
net/openvswitch/
├── Kconfig                  # 内核配置选项
├── Makefile                 # 构建规则
├── actions.c                # Action 执行引擎（数据面核心）
├── conntrack.c              # Netfilter conntrack 集成（依赖 CONFIG_NF_CONNTRACK）
├── conntrack.h
├── datapath.c               # Datapath 管理、Netlink 协议处理
├── datapath.h               # 核心数据结构定义
├── dp_notify.c              # 网络设备事件通知（端口插拔）
├── drop.h                   # 丢包原因枚举（集成内核 dropreason 框架）
├── flow.c                   # 流 key 提取（skb -> sw_flow_key）
├── flow.h                   # 流相关数据结构
├── flow_netlink.c           # Netlink 属性与流 key/mask/actions 互转
├── flow_netlink.h
├── flow_table.c             # 流表操作（哈希表、掩码缓存、rehash）
├── flow_table.h
├── meter.c                  # 限速器（令牌桶）
├── meter.h
├── openvswitch_trace.c      # ftrace/tracepoint 定义
├── openvswitch_trace.h
├── vport.c                  # vport 抽象层
├── vport.h
├── vport-geneve.c           # Geneve 隧道 vport
├── vport-gre.c              # GRE 隧道 vport
├── vport-internal_dev.c     # Internal（ovs-system）vport
├── vport-internal_dev.h
├── vport-netdev.c           # 物理/虚拟网卡 vport（rx_handler 注册）
├── vport-netdev.h
└── vport-vxlan.c            # VxLAN 隧道 vport
```

编译逻辑说明（`net/openvswitch/Makefile:6`）：
- 基础模块 `openvswitch.ko` 始终包含 `actions.o datapath.o flow.o flow_table.o meter.o vport.o vport-netdev.o vport-internal_dev.o`
- `conntrack.o` 仅在 `CONFIG_NF_CONNTRACK` 非空时编译
- `vport-vxlan.o / vport-geneve.o / vport-gre.o` 作为独立模块，分别由 `CONFIG_OPENVSWITCH_VXLAN/GENEVE/GRE` 控制

---

## 2. 核心数据结构

### 2.1 struct datapath（`net/openvswitch/datapath.h:88`）

```c
struct datapath {
    struct rcu_head rcu;
    struct list_head list_node;   /* 全局 dps 链表（ovs_net->dps） */

    struct flow_table table;      /* 流表（核心，内联不是指针） */

    struct hlist_head *ports;     /* vport 哈希表，DP_VPORT_HASH_BUCKETS=1024 个桶 */

    struct dp_stats_percpu __percpu *stats_percpu;  /* 每 CPU 统计 */

    possible_net_t net;           /* 网络命名空间引用 */
    u32 user_features;            /* OVS_DP_F_* 特性位图 */
    u32 max_headroom;             /* 所有 vport 的最大 headroom，用于 internal dev */
    struct dp_meter_table meter_tbl;     /* 限速器表 */
    struct dp_nlsk_pids __rcu *upcall_portids;  /* 每 CPU upcall Netlink PID */
};
```

`struct datapath` 是整个 OVS 数据面的根结构。每个网桥实例对应一个 `datapath`，其中 `table` 字段保存所有流规则（注意这是内联结构体，不是指针）；`ports` 哈希表以端口号为键保存 `vport`。

`table` 内联是为了避免额外的指针解引用，在 CPU 缓存行上将 datapath 头部与流表元数据放在一起。

**`user_features` 位标志含义：**

| 标志 | 含义 |
|------|------|
| `OVS_DP_F_UNALIGNED` | 允许非对齐的 Netlink 属性，启用零拷贝 upcall |
| `OVS_DP_F_VPORT_PIDS` | vport 级别的 upcall PID 分配 |
| `OVS_DP_F_DISPATCH_UPCALL_PER_CPU` | 按 CPU id 分发 upcall，支持多线程 vswitchd |
| `OVS_DP_F_TC_RECIRC_SHARING` | TC recirc ID 与 OVS recirc ID 共享 |

### 2.2 struct dp_nlsk_pids（`net/openvswitch/datapath.h:64`）

```c
struct dp_nlsk_pids {
    struct rcu_head rcu;
    u32 n_pids;   /* pids 数组大小（通常等于 nr_cpu_ids） */
    u32 pids[];   /* 按 CPU id 索引的 Netlink socket PID */
};
```

当 `OVS_DP_F_DISPATCH_UPCALL_PER_CPU` 启用时，内核根据当前 CPU id 从此数组取出对应 portid，将 upcall 分发给 vswitchd 对应的 CPU 线程，实现多核并行处理 upcall，规避单线程瓶颈。

### 2.3 struct ovs_skb_cb（`net/openvswitch/datapath.h:127`）

```c
struct ovs_skb_cb {
    struct vport    *input_vport;  /* 原始入端口（接收时缓存） */
    u16              mru;          /* 最大接收分片大小；0 表示未分片 */
    u16              acts_origlen; /* 流 actions 的原始 Netlink 字节长度 */
    u32              cutlen;       /* 从包尾截去的字节数（TRUNC action） */
    u32              probability;  /* SAMPLE action 的采样概率 */
    u32              upcall_pid;   /* 指定 upcall 目标 Netlink PID；0 表示未指定 */
};
#define OVS_CB(skb) ((struct ovs_skb_cb *)(skb)->cb)
```

OVS 利用 `skb->cb`（控制块，52 字节）存储自有元数据。`OVS_CB(skb)` 宏提供类型安全访问。

### 2.4 struct ovs_pcpu_storage（`net/openvswitch/datapath.h:218`）

```c
struct ovs_pcpu_storage {
    struct action_fifo  action_fifos;  /* 延迟 action 队列 */
    struct action_flow_keys flow_keys; /* 预分配 key 克隆空间 */
    struct ovs_frag_data frag_data;    /* IP 分片临时数据 */
    int exec_level;                    /* 当前递归执行层级 */
    struct task_struct *owner;         /* 当前持有者（PREEMPT_RT 防重入） */
    local_lock_t bh_lock;              /* PREEMPT_RT 下的 BH 锁 */
};

extern struct ovs_pcpu_storage __percpu *ovs_pcpu_storage;
```

这是 per-CPU 的执行上下文，在 `actions.c:42` 处分配。`exec_level` 追踪 recirc/sample 引起的递归深度，最大为 `OVS_RECURSION_LIMIT=5`。`action_fifo` 的大小为 `DEFERRED_ACTION_FIFO_SIZE=10`。

```
执行层级保护机制：

ovs_execute_actions()
    exec_level++         (level=1)
    do_execute_actions()
        RECIRC action -> clone_execute()
            exec_level++     (level=2)
            ...
                RECIRC action -> clone_execute()
                    exec_level++  (level=3, 到达 OVS_DEFERRED_ACTION_THRESHOLD=3)
                    -> 放入 action_fifo 延迟，不立即递归
    exec_level--
    // 处理 action_fifo 中的延迟项
    while (da = action_fifo_get(...))
        do_execute_actions(da->skb, da->actions)
```

### 2.5 struct action_fifo（`net/openvswitch/datapath.h:207`）

```c
#define DEFERRED_ACTION_FIFO_SIZE 10
#define OVS_RECURSION_LIMIT       5
#define OVS_DEFERRED_ACTION_THRESHOLD (OVS_RECURSION_LIMIT - 2)  /* = 3 */

struct action_fifo {
    int head;
    int tail;
    struct deferred_action fifo[DEFERRED_ACTION_FIFO_SIZE];
};

struct deferred_action {
    struct sk_buff *skb;
    const struct nlattr *actions;
    int actions_len;
    struct sw_flow_key pkt_key;   /* 克隆的 flow key */
};
```

当递归深度达到 `OVS_DEFERRED_ACTION_THRESHOLD` 时，后续的 RECIRC/SAMPLE/CLONE 不再立即递归，而是将 `(skb, actions, key)` 放入 FIFO，由最外层 `ovs_execute_actions` 统一处理，防止栈溢出。

### 2.6 struct sw_flow_key（`net/openvswitch/flow.h:75`）

`sw_flow_key` 是流匹配的关键字，它包含了从网络数据包解析出的所有可匹配字段：

```c
struct sw_flow_key {
    /* 隧道封装字段 */
    u8 tun_opts[IP_TUNNEL_OPTS_MAX];
    u8 tun_opts_len;
    struct ip_tunnel_key tun_key;   /* 封装隧道 key（GRE/VxLAN 等） */

    /* 物理层 */
    struct {
        u32 priority;     /* 数据包 QoS 优先级 */
        u32 skb_mark;     /* SKB mark */
        u16 in_port;      /* 入端口（或 DP_MAX_PORTS） */
    } __packed phy;       /* 紧接 tun_key，保证内存布局连续 */

    u8 mac_proto;         /* MAC 层协议：MAC_PROTO_NONE/MAC_PROTO_ETHERNET */
    u8 tun_proto;         /* 封装隧道协议 */
    u32 ovs_flow_hash;    /* Datapath 计算的哈希值 */
    u32 recirc_id;        /* 再循环 ID */

    /* 以太网 */
    struct {
        u8 src[ETH_ALEN]; u8 dst[ETH_ALEN];
        struct vlan_head vlan;  /* 外层 VLAN（tpid + tci） */
        struct vlan_head cvlan; /* 内层 VLAN（QinQ） */
        __be16 type;            /* 以太帧类型 */
    } eth;

    /* Conntrack 状态（填充空洞，利用 eth 后的 padding） */
    u8 ct_state;
    u8 ct_orig_proto;    /* CT 原始方向元组的 IP 协议号 */
    union {
        struct { u8 proto, tos, ttl, frag; } ip;
    };
    u16 ct_zone;         /* Conntrack zone */

    /* 传输层 */
    struct { __be16 src, dst, flags; } tp;

    /* 协议特定（IPv4/IPv6/MPLS/NSH/ARP） */
    union {
        struct {
            struct { __be32 src, dst; } addr;
            union {
                struct { __be32 src, dst; } ct_orig;  /* CT 原始方向 IP */
                struct { u8 sha[ETH_ALEN]; u8 tha[ETH_ALEN]; } arp;
            };
        } ipv4;
        struct {
            struct { struct in6_addr src, dst; } addr;
            __be32 label;     /* IPv6 flow label */
            u16 exthdrs;      /* IPv6 扩展头标志位（ofp12_ipv6exthdr_flags）*/
            union {
                struct { struct in6_addr src, dst; } ct_orig;
                struct {
                    struct in6_addr target;  /* ND 目标地址 */
                    u8 sll[ETH_ALEN];        /* ND 源链路层地址 */
                    u8 tll[ETH_ALEN];        /* ND 目标链路层地址 */
                } nd;
            };
        } ipv6;
        struct {
            u32 num_labels_mask;             /* MPLS 标签栈有效位图 */
            __be32 lse[MPLS_LABEL_DEPTH];    /* MPLS 标签栈条目（最多 3 层） */
        } mpls;
        struct ovs_key_nsh nsh;              /* NSH（Network Service Header） */
    };

    /* Conntrack 扩展字段 */
    struct {
        struct { __be16 src, dst; } orig_tp;  /* CT 原始方向传输层端口 */
        u32 mark;
        struct ovs_key_ct_labels labels;
    } ct;

} __aligned(BITS_PER_LONG/8); /* 保证按 long 宽度对齐，掩码操作可用 long 批量位与 */
```

**关键设计点：**

1. `__aligned(BITS_PER_LONG/8)` 对齐（64 位系统 = 8 字节）使得 `ovs_flow_mask_key` 可按 `long` 宽度批量位与，比逐字节操作快 8 倍（`net/openvswitch/flow_table.c:53`）。

2. `ct_state` 和 `ct_orig_proto` 被有意放置在 `eth` 和 `ip` 之间，填充了结构体因对齐而产生的空洞字节，节省空间。

3. `tun_opts` 采用"从尾部存储"策略（`TUN_METADATA_OFFSET`），短选项存储在数组尾部，使得可变长度的隧道选项匹配仍能利用 `range` 优化（`net/openvswitch/flow.h:52`）：
   ```c
   #define TUN_METADATA_OFFSET(opt_len) \
       (sizeof_field(struct sw_flow_key, tun_opts) - opt_len)
   ```

4. `mac_proto` 的高位 `SW_FLOW_KEY_INVALID=0x80` 被复用为"key 已失效"标志，避免单独维护一个 bool 字段（`net/openvswitch/flow.h:32`）。

### 2.7 struct vlan_head（`net/openvswitch/flow.h:61`）

```c
struct vlan_head {
    __be16 tpid; /* VLAN 类型：802.1q (0x8100) 或 802.1ad (0x88a8) */
    __be16 tci;  /* 0 表示无 VLAN；有 VLAN 时 VLAN_CFI_MASK 位必须置 1 */
};
```

`tci == 0` 时代表无 VLAN，而非 VID=0。OVS 利用 `VLAN_CFI_MASK` 位区分"无 VLAN"和"VID=0 的 VLAN"。

### 2.8 struct sw_flow（`net/openvswitch/flow.h:221`）

```c
struct sw_flow {
    struct rcu_head rcu;
    struct {
        struct hlist_node node[2];  /* 双版本哈希节点（用于无锁 rehash） */
        u32 hash;
    } flow_table, ufid_table;       /* 两套索引：key 哈希 + UFID 哈希 */

    int stats_last_writer;          /* 最后写 stats[0] 的 CPU id（-1 = 无） */
    struct sw_flow_key key;         /* 掩码后的流 key（匹配字段） */
    struct sw_flow_id id;           /* 流标识（UFID 或 unmasked_key 指针） */
    struct cpumask *cpu_used_mask;  /* 哪些 CPU 分配了 per-CPU stats 条目 */
    struct sw_flow_mask *mask;      /* 指向 sw_flow_mask（通配符掩码） */
    struct sw_flow_actions __rcu *sf_acts;  /* RCU 保护的 action 列表 */
    struct sw_flow_stats __rcu *stats[];    /* 每 CPU 统计，动态按需分配 */
};
```

**`hlist_node node[2]` 双版本设计说明：**

```
node[0]  node[1]
  |         |
  +----+----+
       |
       v
  table_instance.node_ver
       0 -> 用 node[0]
       1 -> 用 node[1]

rehash 时：
  new_ti.node_ver = 1 - old_ti.node_ver
  将所有 flow 插入 new_ti（使用 node[1-old_ver]）
  rcu_assign_pointer(tbl->ti, new_ti)
  RCU 宽限期后释放 old_ti
```

新旧两个 `table_instance` 同时存在于 RCU 宽限期内，读者持有哪个 `ti` 就用哪个 `node_ver`，两者都是有效指针，不会出现悬空访问。

### 2.9 struct sw_flow_mask（`net/openvswitch/flow.h:183`）

```c
struct sw_flow_mask {
    int ref_count;                  /* 引用计数（写时持 ovs_mutex，读不加锁） */
    struct rcu_head rcu;
    struct sw_flow_key_range range; /* 有效掩码字段的字节范围 [start, end) */
    struct sw_flow_key key;         /* 掩码值（每个字段的有效匹配位） */
};
```

**掩码共享机制：** 多条流规则可以共用同一个 `sw_flow_mask`，例如"匹配 src_ip/24 + dst_port"对应同一掩码。`range` 字段指明了实际有意义的字节范围，避免在无关字段上做无谓的位与运算。

`range` 的计算逻辑（`net/openvswitch/flow_netlink.c`）：遍历所有非零掩码字段，取最小 offset 为 `start`，最大 offset+size 为 `end`，并向下/上舍入到 `sizeof(long)` 边界。

### 2.10 struct sw_flow_actions（`net/openvswitch/flow.h:206`）

```c
struct sw_flow_actions {
    struct rcu_head rcu;
    size_t orig_len;       /* 原始 Netlink actions 的字节长度（用于 upcall 内容省略判断） */
    u32 actions_len;
    struct nlattr actions[]; /* 变长 nlattr 数组，内联存储 action 列表 */
};
```

Actions 以 Netlink 属性格式（`nlattr`）内联存储在结构体尾部，通过 `rcu_assign_pointer` 原子替换实现流规则的无停机更新。

---

## 3. 流表管理：flow_table

### 3.1 struct flow_table（`net/openvswitch/flow_table.h:62`）

```c
struct flow_table {
    struct table_instance __rcu *ti;       /* 主流表（key 哈希索引） */
    struct table_instance __rcu *ufid_ti;  /* UFID 索引表 */
    struct mask_cache __rcu *mask_cache;   /* per-CPU mask 缓存（SMC） */
    struct mask_array __rcu *mask_array;   /* 所有有效掩码的数组 */
    unsigned long last_rehash;             /* 上次 rehash 的 jiffies 时间戳 */
    unsigned int count;                    /* 流条目总数 */
    unsigned int ufid_count;               /* 有 UFID 的流条目数 */
};
```

### 3.2 struct table_instance（`net/openvswitch/flow_table.h:54`）

```c
struct table_instance {
    struct hlist_head *buckets;  /* 哈希桶数组 */
    unsigned int n_buckets;      /* 桶数量（必须是 2 的幂，最小 TBL_MIN_BUCKETS=1024） */
    struct rcu_head rcu;
    int node_ver;     /* 当前使用的 hlist_node 版本（0 或 1），rehash 时切换 */
    u32 hash_seed;    /* 随机化哈希种子（防哈希碰撞攻击，table_instance_alloc 时用 get_random_u32()） */
};
```

### 3.3 struct mask_array（`net/openvswitch/flow_table.h:46`）

```c
struct mask_array {
    struct rcu_head rcu;
    int count, max;                                  /* 当前掩码数和最大槽数 */
    struct mask_array_stats __percpu *masks_usage_stats;  /* per-CPU 命中计数 */
    u64 *masks_usage_zero_cntr;                      /* 重排 baseline（零点） */
    struct sw_flow_mask __rcu *masks[] __counted_by(max); /* 掩码指针数组 */
};

struct mask_array_stats {
    struct u64_stats_sync syncp;
    u64 usage_cntrs[];  /* 变长，每个槽一个 u64 */
};
```

掩码数组的增长策略：`MASK_ARRAY_SIZE_MIN=16`，每次不够时倍增（`tbl_mask_array_alloc`）。

### 3.4 流表初始化（`net/openvswitch/flow_table.c:409`）

```c
int ovs_flow_tbl_init(struct flow_table *table)
{
    mc = tbl_mask_cache_alloc(MC_DEFAULT_HASH_ENTRIES);  // 256 个条目
    ma = tbl_mask_array_alloc(MASK_ARRAY_SIZE_MIN);       // 最小 16 个掩码槽
    ti = table_instance_alloc(TBL_MIN_BUCKETS);           // 1024 个哈希桶
    ufid_ti = table_instance_alloc(TBL_MIN_BUCKETS);

    rcu_assign_pointer(table->ti, ti);
    rcu_assign_pointer(table->ufid_ti, ufid_ti);
    rcu_assign_pointer(table->mask_array, ma);
    rcu_assign_pointer(table->mask_cache, mc);
    table->last_rehash = jiffies;
    table->count = 0;
    ...
}
```

### 3.5 流表哈希计算（`net/openvswitch/flow_table.c:643`）

```c
static u32 flow_hash(const struct sw_flow_key *key,
                     const struct sw_flow_key_range *range)
{
    const u32 *hash_key = (const u32 *)((const u8 *)key + range->start);
    int hash_u32s = range_n_bytes(range) >> 2;
    return jhash2(hash_key, hash_u32s, 0);
}
```

哈希仅覆盖掩码 `range` 指定的有效字节区间，大幅减少 `jhash2` 的计算量。当隧道字段不参与匹配时，`flow_key_start` 函数会从 `phy` 字段开始，跳过隧道头（`net/openvswitch/flow_table.c:654`）：

```c
static int flow_key_start(const struct sw_flow_key *key)
{
    if (key->tun_proto)
        return 0;                          /* 有隧道：从头开始 */
    else
        return rounddown(offsetof(struct sw_flow_key, phy),
                         sizeof(long));    /* 无隧道：从 phy 开始 */
}
```

### 3.6 掩码匹配核心函数（`net/openvswitch/flow_table.c:696`）

```c
static struct sw_flow *masked_flow_lookup(struct table_instance *ti,
                                          const struct sw_flow_key *unmasked,
                                          const struct sw_flow_mask *mask,
                                          u32 *n_mask_hit)
{
    struct sw_flow_key masked_key;
    ovs_flow_mask_key(&masked_key, unmasked, false, mask);  /* key & mask */
    hash = flow_hash(&masked_key, &mask->range);
    head = find_bucket(ti, hash);
    (*n_mask_hit)++;

    hlist_for_each_entry_rcu(flow, head, flow_table.node[ti->node_ver],
                             lockdep_ovsl_is_held()) {
        if (flow->mask == mask && flow->flow_table.hash == hash &&
            flow_cmp_masked_key(flow, &masked_key, &mask->range))
            return flow;
    }
    return NULL;
}
```

核心步骤：
1. `ovs_flow_mask_key`：将原始 key 与掩码做位与，得到通配符匹配后的 key
2. 计算掩码后的 key 的哈希，找到哈希桶
3. 遍历哈希桶中的流条目，先比较 `mask` 指针和 `hash` 值（快速排除），再做字段级比较

`flow_cmp_masked_key` 调用 `cmp_key`，同样按 `long` 宽度批量 XOR 比较（`net/openvswitch/flow_table.c:663`）：

```c
static bool cmp_key(const struct sw_flow_key *key1,
                    const struct sw_flow_key *key2,
                    int key_start, int key_end)
{
    const long *cp1 = (const long *)((const u8 *)key1 + key_start);
    const long *cp2 = (const long *)((const u8 *)key2 + key_start);
    int i;

    for (i = key_start; i < key_end; i += sizeof(long))
        if (*cp1++ ^ *cp2++)   /* XOR 后非零即不同 */
            return false;
    return true;
}
```

### 3.7 掩码操作（`net/openvswitch/flow_table.c:53`）

```c
void ovs_flow_mask_key(struct sw_flow_key *dst, const struct sw_flow_key *src,
                       bool full, const struct sw_flow_mask *mask)
{
    int start = full ? 0 : mask->range.start;
    int len   = full ? sizeof *dst : range_n_bytes(&mask->range);
    const long *m = (const long *)((const u8 *)&mask->key + start);
    const long *s = (const long *)((const u8 *)src + start);
    long *d = (long *)((u8 *)dst + start);

    for (i = 0; i < len; i += sizeof(long))
        *d++ = *s++ & *m++;   /* 按 long 宽度做位与 */
}
```

利用结构体 `__aligned(BITS_PER_LONG/8)` 的对齐保证，以机器字宽度（8 字节）批量执行位与，效率远高于逐字节操作。当 `full=false` 时仅处理 `mask->range` 范围，进一步减少工作量。

### 3.8 流表 Rehash 机制（`net/openvswitch/flow_table.c:601`）

流表在以下条件下触发 rehash：
- 每 `REHASH_INTERVAL = 10 * 60 * HZ`（10 分钟）执行一次主动 rehash，打乱哈希分布，防止碰撞攻击
- `count > n_buckets` 时扩容为 `2 * n_buckets`
- `count < n_buckets / 4` 时缩容为 `n_buckets / 2`（最小保持 `TBL_MIN_BUCKETS`）

```
rehash 过程（无停机，利用双版本节点）：

旧 table_instance (node_ver=0)          新 table_instance (node_ver=1)
  bucket[0] -> flow_A.node[0] -> ...      （空桶）
  bucket[1] -> flow_B.node[0] -> ...

  step1: 分配新 table_instance（new_ti）
  step2: flow_table_copy_flows()
         将所有 flow 用 node[1] 插入新桶
  step3: rcu_assign_pointer(tbl->ti, new_ti)
         内存屏障保证读者看到最新指针
  step4: call_rcu(old_ti->rcu, __table_instance_destroy)
         RCU 宽限期后释放旧 table_instance

  并发读者：
    持旧 ti（node_ver=0）-> 用 node[0] 仍有效
    持新 ti（node_ver=1）-> 用 node[1] 已初始化
    两者都安全，无需停机
```

flush 操作（`ovs_flow_tbl_flush`，`net/openvswitch/flow_table.c:615`）则分配全新的 `ti` 和 `ufid_ti`，再用 `table_instance_flow_flush` 逐流调用 RCU 释放，是 "清空流表" 的高效路径。

---

## 4. 流缓存：mask_cache 与流查找加速

### 4.1 MegaFlow 概念

OVS 的通配符匹配（Wildcarded Flow / MegaFlow）允许一条流规则匹配多个具体数据包（例如"源 IP 在 10.0.0.0/24 内且 dst_port=80"）。内核态通过 `mask_array` 保存所有有效掩码，对每个入包遍历所有掩码执行匹配。

```
mask_array 中的掩码遍历：

入包 key: {src=10.0.0.5, dst=10.0.1.1, dport=80, proto=TCP, ...}

mask[0]: {src=255.255.255.0, dst=255.255.255.255, dport=0xffff, proto=0xff}
  masked_key: {src=10.0.0.0, dst=10.0.1.1, dport=80, proto=TCP}
  hash -> bucket -> 遍历 -> 命中 flow_A (src_net=10.0.0.0/24, dst=10.0.1.1, dport=80)

如果 mask[0] 未命中则继续尝试 mask[1], mask[2], ...
最坏情况遍历所有 N 个掩码
```

**性能影响：** 掩码数量 N 与平均每包比较次数正相关。OVS 在实践中通过 `mask_array` 自动重排和 `mask_cache` 记忆化来减少平均比较次数。

### 4.2 mask_cache（SMC，Software Mask Cache）

`struct mask_cache` 是 per-CPU 的哈希缓存，记录 skb_hash 到 mask_index 的映射，避免每次都从 `mask[0]` 开始顺序扫描。

**相关定义（`net/openvswitch/flow_table.h:25`，`net/openvswitch/flow_table.c:41`）：**

```c
struct mask_cache_entry {
    u32 skb_hash;    /* 记录的 skb 哈希值 */
    u32 mask_index;  /* 上次命中的掩码在 mask_array 中的索引 */
};

struct mask_cache {
    struct rcu_head rcu;
    u32 cache_size;  /* 必须是 2 的幂，默认 MC_DEFAULT_HASH_ENTRIES=256 */
    struct mask_cache_entry __percpu *mask_cache;
};

#define MC_DEFAULT_HASH_ENTRIES  256  /* 默认 cache 大小 */
#define MC_HASH_SHIFT            8    /* 每段哈希位数 */
#define MC_HASH_SEGS             4    /* 分段数：32/8=4，即最多探测 4 个槽位 */
```

**分段探测策略：** 将 `skb_hash` 的 32 位分成 4 段（每段 8 位），每段对应一个候选 cache 槽。这是一种 4-way 关联的 set-associative cache，避免了简单直接映射的高冲突率。

```
skb_hash = 0xABCDEF01

seg=0: index = hash & 0xFF = 0x01        -> 检查 entries[0x01]
seg=1: index = (hash>>8) & 0xFF = 0xEF  -> 检查 entries[0xEF]
seg=2: index = (hash>>16) & 0xFF = 0xCD -> 检查 entries[0xCD]
seg=3: index = (hash>>24) & 0xFF = 0xAB -> 检查 entries[0xAB]

若任一槽的 skb_hash 匹配，直接用其 mask_index 开始查找
若全不匹配（cache miss），选 skb_hash 最小的槽替换（LRU-like）
```

### 4.3 ovs_flow_tbl_lookup_stats 查找流程（`net/openvswitch/flow_table.c:781`）

```c
struct sw_flow *ovs_flow_tbl_lookup_stats(struct flow_table *tbl,
                                          const struct sw_flow_key *key,
                                          u32 skb_hash,
                                          u32 *n_mask_hit,
                                          u32 *n_cache_hit)
{
    struct mask_cache *mc = rcu_dereference(tbl->mask_cache);
    struct mask_array *ma = rcu_dereference(tbl->mask_array);
    struct table_instance *ti = rcu_dereference(tbl->ti);

    *n_mask_hit = 0;
    *n_cache_hit = 0;

    /* 无有效 skb_hash 或 cache 已禁用，直接全表扫描 */
    if (unlikely(!skb_hash || mc->cache_size == 0)) {
        u32 mask_index = 0;
        u32 cache = 0;
        return flow_lookup(tbl, ti, ma, key, n_mask_hit, &cache, &mask_index);
    }

    /* 再循环流需要 rehash 以避免碰撞 */
    if (key->recirc_id)
        skb_hash = jhash_1word(skb_hash, key->recirc_id);

    /* 分 MC_HASH_SEGS=4 段查找 cache */
    hash = skb_hash;
    entries = this_cpu_ptr(mc->mask_cache);
    for (seg = 0; seg < MC_HASH_SEGS; seg++) {
        int index = hash & (mc->cache_size - 1);
        struct mask_cache_entry *e = &entries[index];

        if (e->skb_hash == skb_hash) {
            /* 缓存命中：直接从 e->mask_index 开始查找 */
            flow = flow_lookup(tbl, ti, ma, key, n_mask_hit,
                               n_cache_hit, &e->mask_index);
            if (!flow) e->skb_hash = 0;  /* 流已删除，使 cache 条目失效 */
            return flow;
        }

        if (!ce || e->skb_hash < ce->skb_hash)
            ce = e;  /* 替换候选：选 skb_hash 最小（最"冷"）的条目 */

        hash >>= MC_HASH_SHIFT;
    }

    /* 缓存未命中：全表扫描，命中后更新缓存 */
    flow = flow_lookup(tbl, ti, ma, key, n_mask_hit, n_cache_hit,
                       &ce->mask_index);
    if (flow)
        ce->skb_hash = skb_hash;
    /* *n_cache_hit 仍为 0，表示这次不是 cache hit */
    return flow;
}
```

### 4.4 flow_lookup 与掩码优先级（`net/openvswitch/flow_table.c:725`）

```c
static struct sw_flow *flow_lookup(struct flow_table *tbl,
                                   struct table_instance *ti,
                                   struct mask_array *ma,
                                   const struct sw_flow_key *key,
                                   u32 *n_mask_hit,
                                   u32 *n_cache_hit,
                                   u32 *index)
{
    struct mask_array_stats *stats = this_cpu_ptr(ma->masks_usage_stats);
    struct sw_flow *flow;
    struct sw_flow_mask *mask;
    int i;

    /* 先尝试缓存中记录的 mask_index（最有可能命中） */
    if (likely(*index < ma->max)) {
        mask = rcu_dereference_ovsl(ma->masks[*index]);
        if (mask) {
            flow = masked_flow_lookup(ti, key, mask, n_mask_hit);
            if (flow) {
                /* 命中：更新该掩码的命中计数（用于重排） */
                u64_stats_update_begin(&stats->syncp);
                stats->usage_cntrs[*index]++;
                u64_stats_update_end(&stats->syncp);
                (*n_cache_hit)++;
                return flow;
            }
        }
    }

    /* 全遍历所有掩码（跳过已试过的 *index） */
    for (i = 0; i < ma->max; i++) {
        if (i == *index) continue;
        mask = rcu_dereference_ovsl(ma->masks[i]);
        if (unlikely(!mask)) break;

        flow = masked_flow_lookup(ti, key, mask, n_mask_hit);
        if (flow) {
            *index = i;   /* 更新 cache 中的 mask_index */
            u64_stats_update_begin(&stats->syncp);
            stats->usage_cntrs[i]++;
            u64_stats_update_end(&stats->syncp);
            return flow;
        }
    }
    return NULL;
}
```

**掩码自动重排：** `mask_array_stats.usage_cntrs[]` 记录每个掩码的命中次数，`ovs_flow_masks_rebalance`（`net/openvswitch/flow_table.c`，由 `ovs_net->masks_rebalance` 延迟工作队列定期触发，间隔 `DP_MASKS_REBALANCE_INTERVAL=4000ms`）会将高频掩码排到 `mask_array` 前面，减少平均比较次数。

### 4.5 mask_cache 大小调整

用户态可通过 `OVS_DP_CMD_SET` Netlink 命令动态调整 mask_cache 大小：

```bash
# 通过 ovs-appctl 查询当前 cache 大小
ovs-appctl dpctl/show

# 通过 Netlink 调整（需要 ovs-dpctl 工具支持）
ovs-dpctl set-dp-masks-cache-size <size>
```

对应内核函数为 `ovs_flow_tbl_masks_cache_resize`（`net/openvswitch/flow_table.h:90`），它分配新的 per-CPU `mask_cache` 并 RCU 替换旧的。将 size 设为 0 可完全禁用 mask_cache，每包都做全掩码扫描（用于调试）。

---

## 5. 数据包处理主路径

### 5.1 数据包进入内核 OVS

```
网卡 RX 中断
    |
    v
netif_receive_skb() / GRO
    |
    v
netdev_rx_handler_call()           [net/core/dev.c]
    |   调用已注册的 rx_handler
    v
netdev_frame_hook()                [net/openvswitch/vport-netdev.c:57]
    |   (通过 netdev_rx_handler_register 注册)
    v
netdev_port_receive()              [net/openvswitch/vport-netdev.c:29]
    |   skb_share_check()          // 若 skb 被共享则 clone（避免污染其他接收者如 tcpdump）
    |   if (dev->type == ARPHRD_ETHER)
    |       skb_push_rcsum(ETH_HLEN)   // 以太网帧头推回（rx 路径已 pull）
    |   ovs_vport_receive(vport, skb, skb_tunnel_info(skb))
    v
ovs_vport_receive()                [net/openvswitch/vport.c]
    |   ovs_flow_key_extract(tun_info, skb, &key)  // 解析 skb 填充 sw_flow_key
    v
ovs_dp_process_packet(skb, &key)   [net/openvswitch/datapath.c:245]
```

**`dev_set_promiscuity(vport->dev, 1)` 的含义：** 当网卡加入 OVS datapath 时，被设置为混杂模式（`net/openvswitch/vport-netdev.c:114`），这样才能接收目的 MAC 不是本机的帧（作为交换机行为）。

### 5.2 ovs_dp_process_packet（`net/openvswitch/datapath.c:245`）

这是内核数据面的核心函数，完整展示了快慢路径的分叉点：

```c
void ovs_dp_process_packet(struct sk_buff *skb, struct sw_flow_key *key)
{
    struct ovs_pcpu_storage *ovs_pcpu = this_cpu_ptr(ovs_pcpu_storage);
    const struct vport *p = OVS_CB(skb)->input_vport;
    struct datapath *dp = p->dp;
    struct sw_flow *flow;
    struct sw_flow_actions *sf_acts;
    struct dp_stats_percpu *stats;
    bool ovs_pcpu_locked = false;
    u64 *stats_counter;
    u32 n_mask_hit, n_cache_hit;
    int error;

    stats = this_cpu_ptr(dp->stats_percpu);

    /* ============ 流表查找（快路径核心） ============ */
    flow = ovs_flow_tbl_lookup_stats(&dp->table, key,
                                     skb_get_hash(skb),
                                     &n_mask_hit, &n_cache_hit);

    if (unlikely(!flow)) {
        /* ========== 慢路径：流未命中，上送 vswitchd ========== */
        struct dp_upcall_info upcall;
        memset(&upcall, 0, sizeof(upcall));
        upcall.cmd = OVS_PACKET_CMD_MISS;

        /* 确定 upcall 目标 Netlink port ID（三种策略按优先级选择） */
        if (OVS_CB(skb)->upcall_pid)
            upcall.portid = OVS_CB(skb)->upcall_pid;        /* skb 上的覆盖 */
        else if (dp->user_features & OVS_DP_F_DISPATCH_UPCALL_PER_CPU)
            upcall.portid = ovs_dp_get_upcall_portid(dp, smp_processor_id()); /* per-CPU */
        else
            upcall.portid = ovs_vport_find_upcall_portid(p, skb); /* vport 轮询 */

        upcall.mru = OVS_CB(skb)->mru;
        error = ovs_dp_upcall(dp, skb, key, &upcall, 0);
        switch (error) {
        case 0:
        case -EAGAIN:
        case -ERESTARTSYS:
        case -EINTR:
            consume_skb(skb);   /* upcall 成功，skb 转移给 Netlink */
            break;
        default:
            kfree_skb(skb);     /* upcall 失败，直接丢弃 */
            break;
        }
        stats_counter = &stats->n_missed;
        goto out;
    }

    /* ========== 快路径：流命中，执行 actions ========== */
    ovs_flow_stats_update(flow, key->tp.flags, skb);
    sf_acts = rcu_dereference(flow->sf_acts);

    /* PREEMPT_RT 下，per-CPU 变量可能被抢占，需要持 BH 锁防重入 */
    if (IS_ENABLED(CONFIG_PREEMPT_RT) && ovs_pcpu->owner != current) {
        local_lock_nested_bh(&ovs_pcpu_storage->bh_lock);
        ovs_pcpu->owner = current;
        ovs_pcpu_locked = true;
    }

    error = ovs_execute_actions(dp, skb, sf_acts, key);
    if (unlikely(error))
        net_dbg_ratelimited("ovs: action execution error on datapath %s: %d\n",
                            ovs_dp_name(dp), error);

    if (ovs_pcpu_locked) {
        ovs_pcpu->owner = NULL;
        local_unlock_nested_bh(&ovs_pcpu_storage->bh_lock);
    }

    stats_counter = &stats->n_hit;

out:
    u64_stats_update_begin(&stats->syncp);
    (*stats_counter)++;
    stats->n_mask_hit += n_mask_hit;
    stats->n_cache_hit += n_cache_hit;
    u64_stats_update_end(&stats->syncp);
}
```

### 5.3 快慢路径数据流图

```
数据包进入 OVS
    |
    v
ovs_flow_tbl_lookup_stats()
    |
    +-- [mask_cache 命中] --> flow_lookup(从缓存的 mask_index 开始)
    |                              |
    |                    [masked_flow_lookup() 命中]
    |                              |
    |                              v
    |                     [快路径] ovs_execute_actions()
    |                              |
    |                   +----------+----------+
    |                   |          |          |
    |                OUTPUT       SET       CT/NAT
    |                   |          |          |
    |            ovs_vport_send  修改包头  nf_conntrack_in
    |
    +-- [mask_cache 未命中] --> 全量扫描 mask_array
    |         |
    |         +-- [命中] --> 更新 mask_cache，执行 actions（快路径）
    |         |
    |         +-- [未命中] --> [慢路径]
    |                              |
    |                    ovs_dp_upcall()
    |                              |
    |               queue_userspace_packet()    // 组装 Netlink 消息
    |                              |
    |               genlmsg_unicast()           // 发送给 ovs-vswitchd
    |                              |
    |               vswitchd 处理后下发新流规则
    |               OVS_FLOW_CMD_NEW -> ovs_flow_tbl_insert()
    |               后续同类包走快路径
```

### 5.4 流 key 提取：ovs_flow_key_extract（`net/openvswitch/flow.c`）

`ovs_flow_key_extract()` 从 `sk_buff` 中解析所有协议头，填充 `sw_flow_key`：

```
L2 解析：
  - 以太网 src/dst MAC
  - 外层 VLAN（skb_vlan_tag_present 或帧内 802.1q/802.1ad 解析）
  - 内层 VLAN（QinQ）
  - EtherType（含 MPLS push/pop 后的最终类型）

L3 解析（根据 EtherType 分支）：
  IPv4: src/dst addr, proto, tos, ttl, frag_off
  IPv6: src/dst addr, flow label, next_hdr, hop_limit, exthdrs
  ARP:  操作码, SHA/SPA/THA/TPA
  MPLS: 最多 MPLS_LABEL_DEPTH=3 层标签栈

L4 解析（根据 proto 分支）：
  TCP:  src/dst port + TCP flags（含 ECN 标志）
  UDP:  src/dst port
  SCTP: src/dst port
  ICMP: type/code（复用 tp.src/tp.dst）
  ICMPv6 ND: 目标地址、源/目标链路层地址

隧道字段（若 skb 携带隧道信息）：
  ip_tunnel_key: tun_id（VNI/GRE key）、远端 IP、TOS、TTL、flags
  tun_opts: Geneve/VXLAN GBP 扩展选项

CT 字段（若 skb->_nfct 已有连接跟踪结果）：
  ct_state, ct_zone, ct_mark, ct_labels
  ct_orig（原始方向五元组）
```

---

## 6. Action 执行引擎

### 6.1 do_execute_actions（`net/openvswitch/actions.c:1250`）

Action 列表以 Netlink 属性串联存储，`do_execute_actions` 逐个解析执行：

```c
static int do_execute_actions(struct datapath *dp, struct sk_buff *skb,
                               struct sw_flow_key *key,
                               const struct nlattr *attr, int len)
{
    for (a = attr, rem = len; rem > 0; a = nla_next(a, &rem)) {
        /* 可选 tracepoint（ftrace 探针） */
        if (trace_ovs_do_execute_action_enabled())
            trace_ovs_do_execute_action(dp, skb, key, a, rem);

        switch (nla_type(a)) {
        case OVS_ACTION_ATTR_OUTPUT:          /* 转发到端口 */
        case OVS_ACTION_ATTR_TRUNC:           /* 截断包（用于镜像/sFlow） */
        case OVS_ACTION_ATTR_USERSPACE:       /* 上送用户态（action upcall） */
        case OVS_ACTION_ATTR_HASH:            /* 计算哈希（用于 ECMP 负载均衡） */
        case OVS_ACTION_ATTR_PUSH_MPLS:       /* 压入 MPLS 标签 */
        case OVS_ACTION_ATTR_ADD_MPLS:        /* 压入 MPLS 标签（L3 隧道模式） */
        case OVS_ACTION_ATTR_POP_MPLS:        /* 弹出 MPLS 标签 */
        case OVS_ACTION_ATTR_PUSH_VLAN:       /* 压入 VLAN */
        case OVS_ACTION_ATTR_POP_VLAN:        /* 弹出 VLAN */
        case OVS_ACTION_ATTR_RECIRC:          /* 再循环 */
        case OVS_ACTION_ATTR_SET:             /* 设置报头字段（全量替换） */
        case OVS_ACTION_ATTR_SET_MASKED:      /* 带掩码设置字段 */
        case OVS_ACTION_ATTR_SET_TO_MASKED:   /* 掩码设置（预计算版本） */
        case OVS_ACTION_ATTR_SAMPLE:          /* 采样（概率性） */
        case OVS_ACTION_ATTR_CT:              /* Connection Tracking */
        case OVS_ACTION_ATTR_CT_CLEAR:        /* 清除 CT 状态 */
        case OVS_ACTION_ATTR_PUSH_ETH:        /* 压入以太网头（L3 隧道使用） */
        case OVS_ACTION_ATTR_POP_ETH:         /* 弹出以太网头 */
        case OVS_ACTION_ATTR_PUSH_NSH:        /* 压入 NSH（Network Service Header） */
        case OVS_ACTION_ATTR_POP_NSH:         /* 弹出 NSH */
        case OVS_ACTION_ATTR_METER:           /* 限速（令牌桶） */
        case OVS_ACTION_ATTR_CLONE:           /* 克隆包后独立执行子 actions */
        case OVS_ACTION_ATTR_CHECK_PKT_LEN:   /* 条件分支（长度比较） */
        case OVS_ACTION_ATTR_DEC_TTL:         /* TTL/hop-limit 递减 */
        case OVS_ACTION_ATTR_DROP:            /* 显式丢弃 */
        case OVS_ACTION_ATTR_PSAMPLE:         /* psample（通用采样框架） */
        }

        if (unlikely(err)) {
            ovs_kfree_skb_reason(skb, OVS_DROP_ACTION_ERROR);
            return err;
        }
    }
    ovs_kfree_skb_reason(skb, OVS_DROP_LAST_ACTION);
    return 0;
}
```

**skb 所有权规则：** 若 action 是列表中的最后一个（`nla_is_last(a, rem)`），函数直接使用原 skb（不克隆），消耗后 return 0；若不是最后一个，先 `skb_clone` 再操作克隆体，原 skb 继续执行后续 actions。

### 6.2 OVS_ACTION_ATTR_OUTPUT（`net/openvswitch/actions.c:1268`）

```c
case OVS_ACTION_ATTR_OUTPUT: {
    int port = nla_get_u32(a);
    struct sk_buff *clone;

    if (nla_is_last(a, rem)) {
        /* 最后一个 action：直接发送，无需克隆 */
        do_output(dp, skb, port, key);
        return 0;
    }
    /* 非最后 action：克隆后发送，原 skb 继续 */
    clone = skb_clone(skb, GFP_ATOMIC);
    if (clone)
        do_output(dp, clone, port, key);
    OVS_CB(skb)->cutlen = 0;  /* 重置截断长度，克隆已处理 */
    break;
}
```

`do_output`（`net/openvswitch/actions.c:828`）完整逻辑：

```c
static void do_output(struct datapath *dp, struct sk_buff *skb, int out_port,
                      struct sw_flow_key *key)
{
    struct vport *vport = ovs_vport_rcu(dp, out_port);

    if (likely(vport &&
               netif_running(vport->dev) &&
               netif_carrier_ok(vport->dev))) {
        u16 mru = OVS_CB(skb)->mru;
        u32 cutlen = OVS_CB(skb)->cutlen;

        /* 截断处理（用于镜像端口限带宽） */
        if (unlikely(cutlen > 0)) {
            if (skb->len - cutlen > ovs_mac_header_len(key))
                pskb_trim(skb, skb->len - cutlen);
            else
                pskb_trim(skb, ovs_mac_header_len(key));
        }

        /* MRU 检查：若包长超过 MRU，执行 IP 分片 */
        if (likely(!mru || skb->len <= mru + vport->dev->hard_header_len))
            ovs_vport_send(vport, skb, ovs_key_mac_proto(key));
        else if (mru <= vport->dev->mtu)
            ovs_fragment(net, vport, skb, mru, key);  /* IP 分片 */
        else
            kfree_skb_reason(skb, SKB_DROP_REASON_PKT_TOO_BIG);
    } else {
        kfree_skb_reason(skb, SKB_DROP_REASON_DEV_READY);
    }
}
```

### 6.3 OVS_ACTION_ATTR_SET / SET_MASKED（`net/openvswitch/actions.c`）

SET_MASKED 支持带掩码的字段修改，`get_mask` 宏从 nlattr 数据的中间位置读取掩码：

```c
/* SET_MASKED 的 nlattr 内存布局：
 * [ ovs_key_* value | ovs_key_* mask ]
 * 前半段是值，后半段是掩码，内联在同一 nlattr 中 */
#define get_mask(a, type) ((const type)nla_data(a) + 1)

/* 完整的 SET_MASKED 处理器 */
static int execute_masked_set_action(struct sk_buff *skb,
                                     struct sw_flow_key *flow_key,
                                     const struct nlattr *a)
{
    switch (nla_type(a)) {
    case OVS_KEY_ATTR_PRIORITY:
        OVS_SET_MASKED(skb->priority, nla_get_u32(a), *get_mask(a, u32 *));
        flow_key->phy.priority = skb->priority;
        break;
    case OVS_KEY_ATTR_SKB_MARK:
        OVS_SET_MASKED(skb->mark, nla_get_u32(a), *get_mask(a, u32 *));
        flow_key->phy.skb_mark = skb->mark;
        break;
    case OVS_KEY_ATTR_ETHERNET:
        set_eth_addr(skb, flow_key, nla_data(a),
                     get_mask(a, struct ovs_key_ethernet *));
        break;
    case OVS_KEY_ATTR_IPV4:
        set_ipv4(skb, flow_key, nla_data(a),
                 get_mask(a, struct ovs_key_ipv4 *));
        break;
    case OVS_KEY_ATTR_IPV6:
        set_ipv6(skb, flow_key, nla_data(a),
                 get_mask(a, struct ovs_key_ipv6 *));
        break;
    case OVS_KEY_ATTR_TCP:
        set_tcp(skb, flow_key, nla_data(a),
                get_mask(a, struct ovs_key_tcp *));
        break;
    case OVS_KEY_ATTR_UDP:
        set_udp(skb, flow_key, nla_data(a),
                get_mask(a, struct ovs_key_udp *));
        break;
    case OVS_KEY_ATTR_SCTP:
        set_sctp(skb, flow_key, nla_data(a),
                 get_mask(a, struct ovs_key_sctp *));
        break;
    case OVS_KEY_ATTR_MPLS:
        set_mpls(skb, flow_key, nla_data(a), get_mask(a, __be32 *));
        break;
    }
}
```

`set_eth_addr`（`net/openvswitch/actions.c:225`）修改以太网 MAC 地址时，先调用 `skb_postpull_rcsum` 撤销旧值对校验和的贡献，修改后 `skb_postpush_rcsum` 重新计入，保持滚动校验和正确。

### 6.4 OVS_ACTION_ATTR_PUSH_VLAN / POP_VLAN（`net/openvswitch/actions.c:196`）

```c
static int push_vlan(struct sk_buff *skb, struct sw_flow_key *key,
                     const struct ovs_action_push_vlan *vlan)
{
    if (skb_vlan_tag_present(skb)) {
        /* 当前已有 VLAN，再压一层变成 QinQ，key 需要重新解析 */
        invalidate_flow_key(key);
    } else {
        /* 直接更新 key（无需重解析） */
        key->eth.vlan.tci  = vlan->vlan_tci;
        key->eth.vlan.tpid = vlan->vlan_tpid;
    }
    err = skb_vlan_push(skb, vlan->vlan_tpid,
                        ntohs(vlan->vlan_tci) & ~VLAN_CFI_MASK);
    skb_reset_mac_len(skb);
    return err;
}

static int pop_vlan(struct sk_buff *skb, struct sw_flow_key *key)
{
    int err = skb_vlan_pop(skb);
    if (skb_vlan_tag_present(skb)) {
        /* 弹出后还有 VLAN（之前是 QinQ），key 需要重新解析 */
        invalidate_flow_key(key);
    } else {
        /* 弹出最后一层 VLAN，直接清零 key */
        key->eth.vlan.tci  = 0;
        key->eth.vlan.tpid = 0;
    }
    return err;
}
```

`invalidate_flow_key` 设置 `key->mac_proto |= SW_FLOW_KEY_INVALID`，标记 key 需要重新从 skb 解析（惰性重解析策略）。后续 action（如 CT、RECIRC）执行前会检查并刷新 key。

### 6.5 OVS_ACTION_ATTR_PUSH_MPLS / POP_MPLS（`net/openvswitch/actions.c:129`）

```c
static int push_mpls(struct sk_buff *skb, struct sw_flow_key *key,
                     __be32 mpls_lse, __be16 mpls_ethertype, __u16 mac_len)
{
    err = skb_mpls_push(skb, mpls_lse, mpls_ethertype, mac_len, !!mac_len);
    if (err) return err;
    if (!mac_len)
        key->mac_proto = MAC_PROTO_NONE;  /* L3 MPLS 隧道，无以太网头 */
    invalidate_flow_key(key);
    return 0;
}

static int pop_mpls(struct sk_buff *skb, struct sw_flow_key *key,
                    const __be16 ethertype)
{
    err = skb_mpls_pop(skb, ethertype, skb->mac_len,
                       ovs_key_mac_proto(key) == MAC_PROTO_ETHERNET);
    if (err) return err;
    if (ethertype == htons(ETH_P_TEB))
        key->mac_proto = MAC_PROTO_ETHERNET;
    invalidate_flow_key(key);
    return 0;
}
```

`ADD_MPLS`（`OVS_ACTION_ATTR_ADD_MPLS`）是 `PUSH_MPLS` 的变体，通过 `OVS_MPLS_L3_TUNNEL_FLAG_MASK` 控制是否携带以太网头，支持纯 L3 的 MPLS 隧道封装。

### 6.6 OVS_ACTION_ATTR_RECIRC（`net/openvswitch/actions.c:1114`）

再循环（Recirculation）允许一个包在 OVS 流水线中重入流表进行二次匹配：

```c
static int execute_recirc(struct datapath *dp, struct sk_buff *skb,
                          struct sw_flow_key *key,
                          const struct nlattr *a, bool last)
{
    if (!is_flow_key_valid(key)) {
        /* key 被之前的 VLAN/MPLS 操作失效，先刷新 */
        err = ovs_flow_key_update(skb, key);
        if (err) return err;
    }
    BUG_ON(!is_flow_key_valid(key));

    recirc_id = nla_get_u32(a);
    return clone_execute(dp, skb, key, recirc_id, NULL, 0, last, true);
}
```

`clone_execute` 决定是立即递归还是放入 FIFO（`net/openvswitch/actions.c:1479`）：

```c
static int clone_execute(struct datapath *dp, struct sk_buff *skb,
                         struct sw_flow_key *key, u32 recirc_id,
                         const struct nlattr *actions, int len,
                         bool last, bool clone_flow_key)
{
    skb = last ? skb : skb_clone(skb, GFP_ATOMIC);
    if (!skb) return 0;

    if (clone_flow_key) {
        clone = clone_key(key);   /* 从 per-CPU flow_keys 获取预分配空间 */
        if (!clone) {
            /* 已达 OVS_DEFERRED_ACTION_THRESHOLD，放入 FIFO */
            da = add_deferred_actions(skb, key, actions, len);
            if (da && recirc_id)
                da->pkt_key.recirc_id = recirc_id;
            return 0;
        }
        key = clone;
    }

    /* 立即递归执行 */
    ...
    key->recirc_id = recirc_id;
    ovs_dp_process_packet(skb, key);
    return 0;
}
```

**RECIRC 使用场景：**
1. **CT + 策略分离：** `ct(commit) -> recirc(id=1)` 后在第二张流表根据 `ct_state` 做策略
2. **VLAN 解封装后再匹配：** `pop_vlan -> recirc` 使内层 VLAN 的流规则独立管理
3. **多级 QoS：** 先 meter 限速，再 recirc 做精细化调度

### 6.7 OVS_ACTION_ATTR_SAMPLE（`net/openvswitch/actions.c:940`）

```c
static int sample(struct datapath *dp, struct sk_buff *skb,
                  struct sw_flow_key *key, const struct nlattr *attr,
                  bool last)
{
    sample_arg = nla_data(attr);
    arg = nla_data(sample_arg);
    actions = nla_next(sample_arg, &rem);

    /* 概率判断：arg->probability=U32_MAX 表示 100%；
     * 0 表示 0%；其他按比例随机 */
    if ((arg->probability != U32_MAX) &&
        (!arg->probability || get_random_u32() > arg->probability)) {
        if (last)
            ovs_kfree_skb_reason(skb, OVS_DROP_LAST_ACTION);
        return 0;
    }

    OVS_CB(skb)->probability = arg->probability;
    clone_flow_key = !arg->exec;   /* exec=true 时共享 key，不克隆 */
    return clone_execute(dp, skb, key, 0, actions, rem, last, clone_flow_key);
}
```

SAMPLE 主要用于 sFlow/IPFIX 采样、镜像端口（`OVS_ACTION_ATTR_USERSPACE` 嵌入 sample）。

### 6.8 OVS_ACTION_ATTR_DEC_TTL（`net/openvswitch/actions.c:1172`）

```c
static int execute_dec_ttl(struct sk_buff *skb, struct sw_flow_key *key)
{
    if (skb->protocol == htons(ETH_P_IPV6)) {
        nh = ipv6_hdr(skb);
        if (nh->hop_limit <= 1)
            return -EHOSTUNREACH;   /* TTL 耗尽，触发异常处理 */
        key->ip.ttl = --nh->hop_limit;
    } else if (skb->protocol == htons(ETH_P_IP)) {
        nh = ip_hdr(skb);
        if (nh->ttl <= 1)
            return -EHOSTUNREACH;
        old_ttl = nh->ttl--;
        /* 增量更新 IP 头校验和（仅修改 TTL 字节） */
        csum_replace2(&nh->check, htons(old_ttl << 8), htons(nh->ttl << 8));
        key->ip.ttl = nh->ttl;
    }
    return 0;
}
```

当 TTL 耗尽（返回 `-EHOSTUNREACH`），由 `dec_ttl_exception_handler` 调用附加的 `OVS_DEC_TTL_ATTR_ACTION` 子 actions（通常是 USERSPACE upcall 或 DROP）。

### 6.9 OVS_ACTION_ATTR_CHECK_PKT_LEN（`net/openvswitch/actions.c:1133`）

条件分支 action，根据包长度（或 MRU）选择执行不同的子 actions：

```
CHECK_PKT_LEN action 结构：
  pkt_len = 1500
  exec_for_lesser_equal = false
  exec_for_greater = false
  ACTIONS_IF_LESS_EQUAL: [ OUTPUT(port=1) ]
  ACTIONS_IF_GREATER:    [ USERSPACE(pid=...) ]   // 过长则上送处理

用途：
  - 实现基于 MTU 的条件路由
  - 配合 TRUNC 做采样（先 CHECK_PKT_LEN，短包直接 SAMPLE，长包先 TRUNC 再 SAMPLE）
```

### 6.10 OVS_ACTION_ATTR_PSAMPLE（`net/openvswitch/actions.c:1211`）

通用采样框架集成（需要 `CONFIG_PSAMPLE`）：

```c
#if IS_ENABLED(CONFIG_PSAMPLE)
static void execute_psample(struct datapath *dp, struct sk_buff *skb,
                             const struct nlattr *attr)
{
    struct psample_group psample_group = {};
    struct psample_metadata md = {};

    /* 从 nlattr 解析 group_num 和 cookie */
    nla_for_each_attr(a, nla_data(attr), nla_len(attr), rem) {
        switch (nla_type(a)) {
        case OVS_PSAMPLE_ATTR_GROUP:
            psample_group.group_num = nla_get_u32(a);
            break;
        case OVS_PSAMPLE_ATTR_COOKIE:
            md.user_cookie = nla_data(a);
            md.user_cookie_len = nla_len(a);
            break;
        }
    }

    psample_group.net = ovs_dp_get_net(dp);
    md.in_ifindex = OVS_CB(skb)->input_vport->dev->ifindex;
    md.trunc_size = skb->len - OVS_CB(skb)->cutlen;
    md.rate_as_probability = 1;
    rate = OVS_CB(skb)->probability ? OVS_CB(skb)->probability : U32_MAX;

    psample_sample_packet(&psample_group, skb, rate, &md);
}
```

`psample` 是 Linux 5.9 引入的通用采样框架，通过 Generic Netlink 将采样数据发送给用户空间工具（如 `sampletool`），包含入端口、采样率、cookie 等元数据。

### 6.11 延迟 Action 执行（action_fifo）

```
action_fifo 执行模型（per-CPU FIFO，大小 DEFERRED_ACTION_FIFO_SIZE=10）

ovs_execute_actions()
    |
    +-- exec_level 递增到 1
    |
    +-- do_execute_actions()
    |       |
    |       +-- RECIRC/SAMPLE/CLONE (level < THRESHOLD=3)
    |       |       |
    |       |       v
    |       |   clone_execute()
    |       |       |
    |       |       +-- level < THRESHOLD -> 立即递归（level++）
    |       |       +-- level >= THRESHOLD -> add_deferred_actions() -> fifo
    |       |
    |       +-- 其他 actions 直接执行
    |
    +-- exec_level 恢复
    |
    +-- 处理 action_fifo 中的延迟项
            while ((da = action_fifo_get(fifo)) != NULL)
                OVS_CB(da->skb)->input_vport = ...
                ovs_dp_process_packet(da->skb, &da->pkt_key)
                    -> 重新进入流表查找（使用 da->pkt_key.recirc_id）
```

---

## 7. Netlink 接口与用户态通信

### 7.1 Generic Netlink Family 注册（`net/openvswitch/datapath.c:54`）

OVS 注册了四个 Generic Netlink Family：

```c
static struct genl_family dp_packet_genl_family;    /* OVS_PACKET_FAMILY */
static struct genl_family dp_flow_genl_family;      /* OVS_FLOW_FAMILY   */
static struct genl_family dp_datapath_genl_family;  /* OVS_DP_FAMILY     */
/* OVS_VPORT_FAMILY 在 vport.c 中注册 */
extern struct genl_family dp_vport_genl_family;
/* OVS_METER_FAMILY 在 meter.c 中注册 */
extern struct genl_family dp_meter_genl_family;
```

| Family | 主要命令 | 方向 |
|--------|----------|------|
| OVS_PACKET_FAMILY | CMD_MISS（upcall）、CMD_ACTION（action upcall）、CMD_EXECUTE（注入） | 双向 |
| OVS_FLOW_FAMILY | CMD_NEW/GET/SET/DEL/DUMP | 用户→内核 |
| OVS_DP_FAMILY | CMD_NEW/GET/SET/DEL | 用户→内核 |
| OVS_VPORT_FAMILY | CMD_NEW/GET/SET/DEL | 用户→内核 |
| OVS_METER_FAMILY | CMD_SET/GET/DEL | 用户→内核 |

### 7.2 Multicast 通知组（`net/openvswitch/datapath.c:60`）

```c
static const struct genl_multicast_group ovs_dp_flow_multicast_group = {
    .name = OVS_FLOW_MCGROUP,     /* "ovs_flow"：流规则变更通知 */
};
static const struct genl_multicast_group ovs_dp_datapath_multicast_group = {
    .name = OVS_DATAPATH_MCGROUP, /* "ovs_datapath"：Datapath 变更通知 */
};
static const struct genl_multicast_group ovs_dp_vport_multicast_group = {
    .name = OVS_VPORT_MCGROUP,    /* "ovs_vport"：端口变更通知 */
};
```

vswitchd 订阅这些 multicast 组，实时感知内核状态变化（如端口 link down 触发 `dp_notify.c` 中的设备通知回调）。

### 7.3 ovs_flow_cmd_new（`net/openvswitch/datapath.c:995`）

vswitchd 下发新流规则时调用：

```
ovs_flow_cmd_new 执行流程：

1. 解析 OVS_FLOW_ATTR_KEY + OVS_FLOW_ATTR_MASK
   ovs_nla_get_match() -> 验证 key/mask 合法性，key 字段不得超出 mask

2. 掩码后 key 存入 new_flow->key
   ovs_flow_mask_key(&new_flow->key, key, true, &mask)

3. 解析流标识（UFID 或原始 key）
   ovs_nla_get_identifier()

4. 解析并验证 actions
   ovs_nla_copy_actions()
   - 验证 action 类型合法性
   - 验证 OUTPUT 端口存在
   - 验证 CT zone 范围

5. ovs_lock()（全局互斥锁）

6. 查重（防止重复插入）
   ovs_flow_tbl_lookup_ufid() 或 ovs_flow_tbl_lookup()

7. 若无重复：ovs_flow_tbl_insert()
   - 找到或创建匹配的 sw_flow_mask（共享掩码）
   - 将 flow 插入 ti 哈希桶
   - 将 flow 插入 ufid_ti 哈希桶（若有 UFID）
   - 更新 table->count

8. 若已存在：原子替换 sf_acts
   old_acts = ovsl_dereference(flow->sf_acts)
   rcu_assign_pointer(flow->sf_acts, new_acts)
   ovs_nla_free_flow_actions_rcu(old_acts)

9. ovs_unlock()

10. 若需要通知：genl_notify() -> OVS_FLOW_MCGROUP 广播
```

### 7.4 UFID（User-space Flow Identifier）

UFID 是 vswitchd 为流规则分配的 128 位唯一标识符，最长 `MAX_UFID_LENGTH=16` 字节（`net/openvswitch/flow.h:196`）。

```c
struct sw_flow_id {
    u32 ufid_len;
    union {
        u32 ufid[MAX_UFID_LENGTH / 4];  /* UFID 模式：直接存储 UUID */
        struct sw_flow_key *unmasked_key; /* Key 模式：指向原始 key */
    };
};
```

UFID 优势：
- 避免每次操作都传输完整 flow key（节省 Netlink 带宽，尤其隧道 key 很大）
- 支持 `OVS_UFID_F_OMIT_KEY/MASK/ACTIONS` 标志按需省略响应字段
- 查询性能：UFID 使用独立哈希表 `ufid_ti`，不与 key 查找混用

### 7.5 ovs_packet_cmd_execute（`net/openvswitch/datapath.c:610`）

vswitchd 向内核注入测试包或回放包时使用此命令，内核直接执行指定 actions，不经过流表查找：

```
使用场景：
1. vswitchd 处理完 upcall 后，用 EXECUTE 将处理结果（含 actions）
   注入回内核，让内核执行这批 actions
2. 测试工具：模拟发包测试 OVS pipeline（ovs-dpctl execute-actions）
3. 快速转发：vswitchd 查表后直接执行，避免再次经历流表查找
```

---

## 8. Upcall 机制

### 8.1 Upcall 触发条件

1. **流未命中（MISS）**：`ovs_dp_process_packet` 中流表查找返回 NULL
2. **Action upcall**：flow actions 中包含 `OVS_ACTION_ATTR_USERSPACE`
3. **SAMPLE action**：嵌套 `OVS_ACTION_ATTR_USERSPACE` 的采样（sFlow/IPFIX）

### 8.2 ovs_dp_upcall（`net/openvswitch/datapath.c:329`）

```c
int ovs_dp_upcall(struct datapath *dp, struct sk_buff *skb,
                  const struct sw_flow_key *key,
                  const struct dp_upcall_info *upcall_info,
                  uint32_t cutlen)
{
    /* tracepoint 探针，用于 ftrace/perf 追踪 */
    if (trace_ovs_dp_upcall_enabled())
        trace_ovs_dp_upcall(dp, skb, key, upcall_info);

    if (upcall_info->portid == 0) {
        err = -ENOTCONN;  /* 没有有效的 Netlink portid，直接计 n_lost */
        goto err;
    }

    if (!skb_is_gso(skb))
        err = queue_userspace_packet(dp, skb, key, upcall_info, cutlen);
    else
        err = queue_gso_packets(dp, skb, key, upcall_info, cutlen);
    /* GSO 包先分段（__skb_gso_segment），再分别上送，
     * 每个 segment 独立成一个 upcall 消息 */

    ovs_vport_update_upcall_stats(skb, upcall_info, !err);
    if (err) goto err;
    return 0;

err:
    /* 增加 n_lost 计数 */
    u64_stats_update_begin(&stats->syncp);
    stats->n_lost++;
    u64_stats_update_end(&stats->syncp);
    return err;
}
```

### 8.3 queue_gso_packets（`net/openvswitch/datapath.c:366`）

```c
static int queue_gso_packets(struct datapath *dp, struct sk_buff *skb,
                              const struct sw_flow_key *key,
                              const struct dp_upcall_info *upcall_info,
                              uint32_t cutlen)
{
    unsigned int gso_type = skb_shinfo(skb)->gso_type;
    struct sw_flow_key later_key;
    struct sk_buff *segs, *nskb;

    segs = __skb_gso_segment(skb, NETIF_F_SG, false);  /* 拆分 GSO 包 */

    if (gso_type & SKB_GSO_UDP) {
        /* UDP GSO：首包 frag=NONE，后续包 frag=LATER */
        later_key = *key;
        later_key.ip.frag = OVS_FRAG_TYPE_LATER;
    }

    /* 逐 segment 发送 upcall */
    skb_list_walk_safe(segs, skb, nskb) {
        if (gso_type & SKB_GSO_UDP && skb != segs)
            key = &later_key;
        err = queue_userspace_packet(dp, skb, key, upcall_info, cutlen);
        if (err) break;
    }
    ...
}
```

### 8.4 queue_userspace_packet（`net/openvswitch/datapath.c:451`）

该函数组装发往 vswitchd 的 Netlink 消息：

```
upcall Netlink 消息结构：

+-----------------------------+
| nlmsghdr                    |  标准 Netlink 头
| genlmsghdr                  |  cmd = OVS_PACKET_CMD_MISS / CMD_ACTION
| ovs_header (dp_ifindex)     |  Datapath 接口索引
+-----------------------------+
| OVS_PACKET_ATTR_KEY         |  流 key（嵌套 nlattr）：L2/L3/L4/CT 字段
| OVS_PACKET_ATTR_USERDATA    |  可选：OVS_USERSPACE_ATTR_USERDATA 自定义数据
| OVS_PACKET_ATTR_EGRESS_TUN_KEY | 可选：出隧道 key（tunnel action 后的出口信息）
| OVS_PACKET_ATTR_ACTIONS     |  可选：触发 action upcall 的 action 列表原文
| OVS_PACKET_ATTR_MRU         |  可选：最大接收单元（分片场景）
| OVS_PACKET_ATTR_LEN         |  可选：原始包长（被截断时）
| OVS_PACKET_ATTR_HASH        |  包哈希（含 OVS_PACKET_HASH_SW_BIT/L4_BIT 标志）
| OVS_PACKET_ATTR_PACKET      |  实际包数据（最后放，便于零拷贝）
+-----------------------------+
```

**关键优化：**

1. **零拷贝（`OVS_DP_F_UNALIGNED` 特性）：** 通过 `skb_zerocopy` 避免包数据复制到 Netlink skb，使用 `skb_shinfo->frags` 引用。仅对非 VLAN 对齐的包有效。

2. **Per-CPU 分发（`OVS_DP_F_DISPATCH_UPCALL_PER_CPU`）：** 按当前 CPU id 映射不同的 Netlink portid，vswitchd 可多线程并行处理 upcall，避免单 socket 的接收队列成为瓶颈。

3. **包哈希传递：** 将 `skb_get_hash()` 的结果通过 `OVS_PACKET_ATTR_HASH` 传给 vswitchd，vswitchd 生成流规则时可复用哈希值，避免重计算。

### 8.5 Per-CPU Upcall 分发架构

```
CPU0                 CPU1                 CPU2
  |                    |                    |
  v                    v                    v
upcall_portids[0]   upcall_portids[1]   upcall_portids[2]
  |                    |                    |
  v                    v                    v
vswitchd thread0    vswitchd thread1    vswitchd thread2
  |                    |                    |
  +--------------------+--------------------+
                        |
                   ovs_flow_cmd_new()
                   （流规则写操作持 ovs_mutex）
```

每个 vswitchd 线程监听各自的 Netlink socket，处理属于自己 CPU 的 upcall，互不干扰。流规则写入时串行化（ovs_mutex 保护），但读取（数据面查找）完全无锁（RCU）。

---

## 9. Connection Tracking 集成

### 9.1 OVS CT 架构

OVS 的 CT action 通过调用 Linux Netfilter 的 `nf_conntrack_in` 实现连接跟踪，将跟踪结果（连接状态、zone、mark、label）写回 `sw_flow_key`，供后续流规则匹配使用。

```
OVS CT action 执行流程（net/openvswitch/conntrack.c:1036）：

OVS_ACTION_ATTR_CT
    |
    v
ovs_ct_execute(net, skb, key, info)
    |
    +-- 定位网络层偏移 nh_ofs = skb_network_offset(skb)
    |   skb_pull_rcsum(skb, nh_ofs)      // 去除 L2 头，对齐到 L3
    |
    +-- nf_ct_skb_network_trim()         // 修剪超出 IP 包长的数据
    |
    +-- 处理 IP 分片
    |   if (key->ip.frag != OVS_FRAG_TYPE_NONE)
    |       ovs_ct_handle_fragments()    // 重组或记录分片状态
    |
    +-- info->commit ?
    |       YES: ovs_ct_commit()         // 提交连接（nf_conntrack_confirm）
    |       NO:  ovs_ct_lookup()         // 只查询不提交
    |
    +-- if (err == -EINPROGRESS)
    |       return err;                  // IP 分片被 "stolen"，不继续处理
    |
    +-- skb_push_rcsum(skb, nh_ofs)     // 恢复 L2 头
    |
    v
key->ct_state / ct_zone / ct_mark / ct_labels 更新
```

### 9.2 struct ovs_conntrack_info（`net/openvswitch/conntrack.c:61`）

```c
struct ovs_conntrack_info {
    struct nf_conntrack_helper *helper;   /* ALG helper（FTP/SIP/H.323 等） */
    struct nf_conntrack_zone zone;        /* CT zone（隔离 CT 表） */
    struct nf_conn *ct;                   /* 模板 nf_conn（携带 zone） */
    u8 commit : 1;       /* 是否提交连接（确认并加入 CT 表） */
    u8 nat : 3;          /* enum ovs_ct_nat (OVS_CT_NAT/SRC_NAT/DST_NAT) */
    u8 force : 1;        /* 强制创建新连接（忽略已有状态） */
    u8 have_eventmask : 1;
    u16 family;          /* NFPROTO_IPV4 / NFPROTO_IPV6 */
    u32 eventmask;       /* 事件掩码（1 << IPCT_*），控制 conntrack 事件通知 */
    struct md_mark mark;       /* CT mark 的值和掩码（带掩码写入） */
    struct md_labels labels;   /* CT label 的值和掩码 */
    char timeout[CTNL_TIMEOUT_NAME_MAX];   /* 自定义超时策略名称 */
    struct nf_ct_timeout *nf_ct_timeout;   /* 超时策略指针 */
#if IS_ENABLED(CONFIG_NF_NAT)
    struct nf_nat_range2 range;  /* NAT 地址/端口范围（SNAT/DNAT） */
#endif
};
```

### 9.3 enum ovs_ct_nat（`net/openvswitch/conntrack.c:54`）

```c
enum ovs_ct_nat {
    OVS_CT_NAT     = 1 << 0,  /* 对已提交连接执行 NAT（不指定方向，用于回程包） */
    OVS_CT_SRC_NAT = 1 << 1,  /* 源 NAT（SNAT）：用于新连接 */
    OVS_CT_DST_NAT = 1 << 2,  /* 目的 NAT（DNAT）：用于新连接 */
};
```

NAT 执行时机设计：
- **新连接首包**（`!nf_ct_is_confirmed(ct) && info->commit`）：先做 NAT 再 commit，使 conntrack NEW 事件携带正确 NAT 信息
- **已建立连接**（`nf_ct_is_confirmed(ct)`）：查到已有 NAT 规则后立即应用
- **NAT 标志位**（`key->ct_state & OVS_CS_F_NAT_MASK`）：防止同一包在同一 zone 内被 NAT 两次

### 9.4 __ovs_ct_lookup（`net/openvswitch/conntrack.c:724`）

```c
static int __ovs_ct_lookup(struct net *net, struct sw_flow_key *key,
                            const struct ovs_conntrack_info *info,
                            struct sk_buff *skb)
{
    /* 避免同一个包在同一 zone 被重复 conntrack（recirc 场景） */
    bool cached = skb_nfct_cached(net, key, info, skb);

    if (!cached) {
        struct nf_hook_state state = {
            .hook = NF_INET_PRE_ROUTING,
            .pf = info->family,
            .net = net,
        };
        struct nf_conn *tmpl = info->ct;

        /* 关联 zone 模板（携带 zone 信息到 nf_conntrack_in） */
        if (tmpl) {
            ct = nf_ct_get(skb, &ctinfo);
            nf_ct_put(ct);
            nf_conntrack_get(&tmpl->ct_general);
            nf_ct_set(skb, tmpl, IP_CT_NEW);
        }

        /* 调用 Netfilter 连接跟踪核心 */
        err = nf_conntrack_in(skb, &state);
        if (err != NF_ACCEPT)
            return verdict_to_errno(err);

        key->ct_state = 0;  /* 清零，ovs_ct_update_key 重新填充 */
        ovs_ct_update_key(skb, info, key, true, true);
    }

    ct = nf_ct_get(skb, &ctinfo);
    if (ct) {
        /* NAT 处理（仅对已确认连接或 commit 请求） */
        if (info->nat && !(key->ct_state & OVS_CS_F_NAT_MASK) &&
            (nf_ct_is_confirmed(ct) || info->commit)) {
            ovs_ct_nat(net, key, info, skb, ct, ctinfo);
        }

        /* ALG Helper 处理（FTP/SIP 等需要修改数据内容的协议） */
        if (!nf_ct_is_confirmed(ct) && info->commit &&
            info->helper && !nfct_help(ct)) {
            __nf_ct_try_assign_helper(ct, info->ct, GFP_ATOMIC);
            /* 若 NAT 且 seqadj 扩展未分配，分配之（FTP 序号调整） */
            if (info->nat && !nfct_seqadj(ct))
                nfct_seqadj_ext_add(ct);
        }

        if ((nf_ct_is_confirmed(ct) ? !cached || add_helper : info->commit))
            nf_ct_helper(skb, ct, ctinfo, info->family);

        /* TCP 连接放宽乱序检查（云环境丢包率较高时避免 INVALID） */
        if (nf_ct_protonum(ct) == IPPROTO_TCP && nf_ct_is_confirmed(ct))
            nf_ct_set_tcp_be_liberal(ct);
    }
    return 0;
}
```

### 9.5 ovs_ct_commit（`net/openvswitch/conntrack.c:956`）

```c
static int ovs_ct_commit(struct net *net, struct sw_flow_key *key,
                         const struct ovs_conntrack_info *info,
                         struct sk_buff *skb)
{
    err = __ovs_ct_lookup(net, key, info, skb);
    if (err) return err;

    ct = nf_ct_get(skb, &ctinfo);
    if (!ct) return 0;

    /* 连接数限制检查（需 CONFIG_NETFILTER_CONNCOUNT） */
#if IS_ENABLED(CONFIG_NETFILTER_CONNCOUNT)
    if (static_branch_unlikely(&ovs_ct_limit_enabled)) {
        if (!nf_ct_is_confirmed(ct)) {
            err = ovs_ct_check_limit(net, skb, info);
            if (err) {
                net_warn_ratelimited("openvswitch: zone: %u exceeds conntrack limit\n",
                                     info->zone.id);
                return err;
            }
        }
    }
#endif

    /* 设置事件掩码（控制 conntrack 事件通知） */
    if (info->have_eventmask) {
        struct nf_conntrack_ecache *cache = nf_ct_ecache_find(ct);
        if (cache) cache->ctmask = info->eventmask;
    }

    /* 在 confirm 前设置 mark 和 labels（使 NEW 事件携带正确值） */
    if (info->mark.mask)
        ovs_ct_set_mark(ct, key, info->mark.value, info->mark.mask);
    if (!nf_ct_is_confirmed(ct))
        ovs_ct_init_labels(ct, key, &info->labels.value, &info->labels.mask);

    nf_conn_act_ct_ext_add(skb, ct, ctinfo);

    /* 提交连接（加入 CT 表，发送 NEW 事件） */
    err = nf_conntrack_confirm(skb);
    return verdict_to_errno(err);
}
```

### 9.6 CT Zone 与连接限制（`net/openvswitch/conntrack.c:930`）

```c
static int ovs_ct_check_limit(struct net *net,
                               const struct sk_buff *skb,
                               const struct ovs_conntrack_info *info)
{
    struct ovs_ct_limit_info *ct_limit_info = ovs_net->ct_limit_info;
    u32 per_zone_limit;
    u32 conncount_key = info->zone.id;

    per_zone_limit = ct_limit_get(ct_limit_info, info->zone.id);
    if (per_zone_limit == OVS_CT_LIMIT_UNLIMITED)
        return 0;

    connections = nf_conncount_count_skb(net, skb, info->family,
                                          ct_limit_info->data, &conncount_key);
    if (connections > per_zone_limit)
        return -ENOMEM;
    return 0;
}
```

Zone 限制由 `struct ovs_ct_limit`（哈希表，512 桶）管理，通过独立的 `OVS_CT_LIMIT_FAMILY` Netlink family 配置（需 `CONFIG_NETFILTER_CONNCOUNT`）。`static_branch_unlikely` 确保未启用时此功能零开销。

### 9.7 ct_state 标志位含义

| 标志 | 数值 | 含义 |
|------|------|------|
| `OVS_CS_F_NEW` | 0x01 | 新连接，尚未 confirm |
| `OVS_CS_F_ESTABLISHED` | 0x02 | 已建立（confirmed）连接 |
| `OVS_CS_F_RELATED` | 0x04 | 关联连接（如 FTP 数据通道） |
| `OVS_CS_F_REPLY_DIR` | 0x08 | 数据包来自连接的反向方向 |
| `OVS_CS_F_INVALID` | 0x10 | conntrack 认为无效的包 |
| `OVS_CS_F_TRACKED` | 0x20 | 已通过 CT action 处理 |
| `OVS_CS_F_SRC_NAT` | 0x40 | 源地址已 NAT |
| `OVS_CS_F_DST_NAT` | 0x80 | 目的地址已 NAT |

### 9.8 OVS CT 与 Netfilter CT 的关系

```
OVS CT 复用 Netfilter CT 的核心表（nf_conntrack_htable），
但并不经过完整的 Netfilter hooks 链。

Netfilter 标准路径：
  NF_INET_PRE_ROUTING hook -> nf_conntrack_in -> ... -> NF_INET_POST_ROUTING

OVS CT 路径：
  直接调用 nf_conntrack_in()（模拟 NF_INET_PRE_ROUTING）
  跳过其他 hooks（NF_INET_FORWARD、iptables 规则等）
  这使 OVS 可以独立控制 CT 行为，与 iptables/nftables 隔离

注意事项：
  - CT zone 可将 OVS 的 CT 表与系统 iptables 的 CT 表隔离
  - zone=0 是默认 zone，与 iptables 共享 CT 表（需谨慎）
  - 生产环境建议使用非零 zone 避免与主机 CT 干扰
```

---

## 10. TC Offload 与硬件卸载路径

### 10.1 总体思路

OVS 内核模块通过 Linux TC（Traffic Control）子系统的 flower 分类器（`cls_flower`）将 OVS 流规则卸载到支持 TC offload 的 NIC 上（如 Mellanox/NVIDIA CX-5/CX-6、Intel E810 等）。

```
+---------------------------+
|   ovs-vswitchd            |
|   下发流规则               |
+-----------+---------------+
            |
            | OVS_FLOW_CMD_NEW（Generic Netlink）
            v
+---------------------------+
|   OVS 内核模块             |
|   ovs_flow_tbl_insert()   |
|                           |
|   若 vport 关联了          |
|   TC ingress block：       |
|   通过 flow_block_cb       |
|   回调 TC offload 接口     |
+-----------+---------------+
            |
            | tc_setup_cb() / cls_flower offload
            v
+---------------------------+
|   网卡驱动                 |
|   mlx5 / nfp / ice ...    |
|   通过 NDO ndo_setup_tc()  |
|   下发流规则到 ASIC         |
+---------------------------+
            |
            v
+---------------------------+
|   SmartNIC / ASIC          |
|   硬件直接匹配转发           |
|   零内核软件开销             |
+---------------------------+
```

### 10.2 vport 接收路径与 TC 集成（`net/openvswitch/vport-netdev.c`）

```c
/* ovs_netdev_link() 注册阶段（net/openvswitch/vport-netdev.c:76）：
 * 1. 建立 master/upper 关系（让 ovs-system 成为 master）
 * 2. 注册 rx_handler（接管 L2 帧处理）
 * 3. 设置混杂模式
 * 4. 禁用 LRO
 */
err = netdev_master_upper_dev_link(vport->dev, get_dpdev(vport->dp), ...);
err = netdev_rx_handler_register(vport->dev, netdev_frame_hook, vport);
dev_disable_lro(vport->dev);
dev_set_promiscuity(vport->dev, 1);
vport->dev->priv_flags |= IFF_OVS_DATAPATH;
```

当硬件匹配到 TC flower 规则并执行卸载动作时，数据包**不经过** `netdev_frame_hook`，完全由 ASIC 处理，软件流表的 `n_hit` 计数不会递增。

### 10.3 OVS TC Offload 的双向统计

```
TC Offload 启用后的统计分离：

软件统计（dp_stats_percpu）：
  n_hit     - 软件流表命中的包
  n_missed  - 软件流表未命中（upcall）的包

硬件统计（需通过 ethtool/devlink 查询）：
  mlx5_flow_stats.packets/bytes  - 硬件命中的包

注意：硬件卸载的流不经过软件路径，
      ovs-appctl dpctl/dump-flows 中的 n_packets 仅反映软件路径
      需要配合硬件统计才能得到完整视图
```

### 10.4 卸载状态查询

```bash
# 查询 TC ingress 已安装的 flower 规则
tc filter show dev eth0 ingress

# OVS 查询卸载状态（需 ovs-vswitchd 支持）
ovs-appctl dpctl/dump-flows type=offloaded

# 查询 OVS datapath 信息
ovs-appctl dpif/show
```

### 10.5 TC Offload 限制

| 特性 | 支持状态 |
|------|---------|
| 精确匹配（5 元组） | 广泛支持 |
| 通配符匹配（MegaFlow） | 部分驱动支持 |
| VLAN push/pop | 多数 SmartNIC 支持 |
| MPLS push/pop | 高端 ASIC 支持 |
| CT / NAT | 部分支持（如 mlx5 CT offload） |
| Meter | 有限支持 |
| Tunnel encap/decap | VxLAN 广泛支持，GRE/Geneve 部分支持 |

---

## 11. 锁机制与并发模型

### 11.1 锁层次（`net/openvswitch/datapath.c:87`）

```
锁层次（由外到内）：

1. ovs_mutex（全局互斥锁，DEFINE_MUTEX）
   |
   +-- 保护所有配置写操作：
   |   - datapath 增删（dp 链表修改）
   |   - vport 增删（ports 哈希表修改）
   |   - 流表写操作（flow_tbl_insert/remove）
   |   - vport 配置修改
   |
   +-- RTNL lock 必须嵌套在 ovs_mutex 内部（先 ovs_lock，再 rtnl_lock）

2. RCU（读侧无锁，写侧有 ovs_mutex 保证单写）
   |
   +-- 保护所有数据面读操作：
       - flow_table 查找（rcu_dereference）
       - actions 执行（rcu_dereference(flow->sf_acts)）
       - vport 查找（ovs_vport_rcu）
       - mask_array / mask_cache 访问

3. spinlock（统计写操作）
   |
   +-- sw_flow_stats[cpu].lock（per-CPU 统计按需分配时）
   +-- dp_meter.lock（限速器的令牌桶更新）

4. u64_stats_sync（syncp）
   |
   +-- dp_stats_percpu.syncp（32 位平台防 64 位撕裂读）
   +-- mask_array_stats.syncp（掩码命中计数）
```

### 11.2 RCU 保护的数据结构

```c
/* RCU 保护的指针（写：rcu_assign_pointer，读：rcu_dereference） */
struct flow_table {
    struct table_instance __rcu *ti;        /* 流表主索引 */
    struct table_instance __rcu *ufid_ti;   /* UFID 索引 */
    struct mask_cache __rcu *mask_cache;    /* mask 缓存 */
    struct mask_array __rcu *mask_array;    /* 掩码数组 */
};

struct sw_flow {
    struct sw_flow_actions __rcu *sf_acts;  /* action 列表 */
    struct sw_flow_stats __rcu *stats[];    /* per-CPU 统计 */
};

struct vport {
    struct vport_portids __rcu *upcall_portids; /* upcall portid 列表 */
};

struct datapath {
    struct dp_nlsk_pids __rcu *upcall_portids; /* per-CPU upcall portid */
};
```

### 11.3 per-CPU 统计无锁更新

```c
struct dp_stats_percpu {
    u64 n_hit;
    u64 n_missed;
    u64 n_lost;
    u64 n_mask_hit;
    u64 n_cache_hit;
    struct u64_stats_sync syncp;  /* 防止 32 位平台上的 64 位读撕裂 */
};
```

更新时用 `u64_stats_update_begin/end`（仅在 32 位平台上有开销，64 位上是空操作），读取全局统计时用 `u64_stats_fetch_begin/retry` 循环处理并发写入（`net/openvswitch/datapath.c:764`）。

### 11.4 sw_flow_stats per-CPU 按需分配

```
sw_flow_stats 分配策略：

sw_flow.stats[0]  <- 流创建时分配，在 NUMA node 0
sw_flow.stats[1]  <- CPU 1 首次更新时分配（持 stats[0].lock）
sw_flow.stats[N]  <- CPU N 首次更新时分配
sw_flow.cpu_used_mask  <- 记录哪些 CPU 已分配

优化效果：
- 避免为 nr_cpu_ids 个 CPU 全部预分配（浪费内存）
- 仅对实际访问过该流的 CPU 分配 stats
- stats 收集时只遍历 cpu_used_mask 中的 CPU

stats_last_writer：
- 记录最后一次写 stats[0] 的 CPU id
- 若当前 CPU == stats_last_writer，直接更新 stats[0]（无需查 cpu_used_mask）
- 利用流量局部性（同一流通常由同一 CPU 处理）
```

### 11.5 PREEMPT_RT 兼容性（`net/openvswitch/datapath.c:297`）

```c
/* PREEMPT_RT 内核中，软中断可以被抢占，per-CPU 变量需要通过
 * local_lock_nested_bh 保护，防止两个 task 同时访问同一 CPU 的 per-CPU 变量 */
if (IS_ENABLED(CONFIG_PREEMPT_RT) && ovs_pcpu->owner != current) {
    local_lock_nested_bh(&ovs_pcpu_storage->bh_lock);
    ovs_pcpu->owner = current;
    ovs_pcpu_locked = true;
}
error = ovs_execute_actions(dp, skb, sf_acts, key);
if (ovs_pcpu_locked) {
    ovs_pcpu->owner = NULL;
    local_unlock_nested_bh(&ovs_pcpu_storage->bh_lock);
}
```

`owner` 字段检测递归调用（recirc 场景），确保锁只获取一次（`nested` 表示允许同一 task 重入）。在非 `PREEMPT_RT` 内核上，整段代码被编译器优化为空（`IS_ENABLED` 是编译时常量）。

---

## 12. 性能统计

### 12.1 dp_stats_percpu 字段语义（`net/openvswitch/datapath.h:46`）

| 字段 | 含义 | 用途 |
|------|------|------|
| `n_hit` | 流表命中的包数 | 快路径吞吐量指标 |
| `n_missed` | 流表未命中（触发 upcall）的包数 | 新流建立速率 |
| `n_lost` | upcall 失败（Netlink 队列满/无 portid）丢弃的包数 | vswitchd 处理能力瓶颈 |
| `n_mask_hit` | 总共比较了多少次掩码 | 平均 = n_mask_hit / (n_hit + n_missed) |
| `n_cache_hit` | mask_cache 成功命中的次数 | SMC 有效性指标 |

`n_mask_hit / (n_hit + n_missed)` 是衡量流表效率的核心指标，值越低说明掩码越少或 mask_cache 命中率越高。理想情况（单一全精确掩码）= 1.0。

### 12.2 sw_flow_stats 字段（`net/openvswitch/flow.h:213`）

```c
struct sw_flow_stats {
    u64 packet_count;    /* 匹配该流的包数 */
    u64 byte_count;      /* 匹配该流的字节数 */
    unsigned long used;  /* 最后命中时间（jiffies） */
    spinlock_t lock;     /* per-CPU stats 按需分配时的保护锁 */
    __be16 tcp_flags;    /* 见过的 TCP flags 的累积并集（用于检测 RST/SYN/FIN 等） */
};
```

### 12.3 掩码重排（`net/openvswitch/flow_table.c`）

```c
/* tbl_mask_array_reset_counters：
 * 将当前各 CPU 计数器累加值保存为基线（zero_cntr），
 * 后续通过 counter - zero_cntr 得到增量，实现相对计数 */
static void tbl_mask_array_reset_counters(struct mask_array *ma)
{
    for (i = 0; i < ma->max; i++) {
        ma->masks_usage_zero_cntr[i] = 0;
        for_each_possible_cpu(cpu) {
            stats = per_cpu_ptr(ma->masks_usage_stats, cpu);
            ma->masks_usage_zero_cntr[i] += stats->usage_cntrs[i];
        }
    }
}

/* ovs_flow_masks_rebalance：
 * 按增量计数对 mask_array 重新排序（冒泡/插入排序），
 * 将高频掩码移到前面 */
void ovs_flow_masks_rebalance(struct flow_table *table)
{
    /* 计算自上次重排以来每个掩码的增量计数 */
    /* 按增量降序重排 ma->masks[] */
    /* 重置计数器 */
}
```

重排触发条件：
- 添加/删除掩码时（立即重置计数基线，公平竞争）
- 定时器：`ovs_net->masks_rebalance` 延迟工作队列，每 `DP_MASKS_REBALANCE_INTERVAL=4000ms` 执行一次

---

## 13. vport 子系统深度分析

### 13.1 vport 抽象层设计（`net/openvswitch/vport.h:133`）

```c
struct vport_ops {
    enum ovs_vport_type type;  /* OVS_VPORT_TYPE_NETDEV/INTERNAL/GRE/VXLAN/GENEVE */

    /* Called with ovs_mutex held */
    struct vport *(*create)(const struct vport_parms *);
    void (*destroy)(struct vport *);

    int (*set_options)(struct vport *, struct nlattr *);
    int (*get_options)(const struct vport *, struct sk_buff *);

    int (*send)(struct sk_buff *skb);  /* 发送函数 */
    struct module *owner;
    struct list_head list;
};
```

OVS vport 类型及对应实现：

| 类型 | 实现文件 | send 函数 | 说明 |
|------|---------|-----------|------|
| `NETDEV` | `vport-netdev.c` | `dev_queue_xmit` | 物理/虚拟网卡 |
| `INTERNAL` | `vport-internal_dev.c` | 内置 | `ovs-system` 内部接口 |
| `GRE` | `vport-gre.c` | `gre_fb_xmit` | GRE 隧道（基于 IP） |
| `VXLAN` | `vport-vxlan.c` | `vxlan_xmit` | VxLAN UDP 隧道 |
| `GENEVE` | `vport-geneve.c` | `geneve_xmit` | Geneve 通用网络虚拟化 |

### 13.2 struct vport（`net/openvswitch/vport.h:74`）

```c
struct vport {
    struct net_device *dev;              /* 关联的网络设备 */
    netdevice_tracker dev_tracker;       /* 引用计数追踪 */
    struct datapath *dp;                 /* 所属 datapath */
    struct vport_portids __rcu *upcall_portids; /* upcall PID 列表 */
    u16 port_no;                         /* 端口号（用于 OUTPUT action） */

    struct hlist_node hash_node;         /* 全局 dev_table 哈希（名称查找） */
    struct hlist_node dp_hash_node;      /* datapath->ports 哈希节点 */
    const struct vport_ops *ops;         /* 类型操作表 */
    struct vport_upcall_stats_percpu __percpu *upcall_stats; /* per-CPU upcall 统计 */

    struct list_head detach_list;        /* net-exit 时延迟销毁列表 */
    struct rcu_head rcu;
};
```

### 13.3 vport 私有数据布局

```c
/* vport 私有数据紧随 vport 结构体之后，按 VPORT_ALIGN=8 字节对齐 */
static inline void *vport_priv(const struct vport *vport)
{
    return (u8 *)(uintptr_t)vport + ALIGN(sizeof(struct vport), VPORT_ALIGN);
}

/* 示例：netdev vport 无私有数据（priv_size=0）
 *       GRE vport 私有数据存储 ip_tunnel 配置
 *       VXLAN vport 私有数据为 0（直接用 vport->dev 对应的 vxlan_dev） */
```

### 13.4 vport 接收路径完整调用链

```
【NETDEV vport 接收（以太网）】
network card IRQ / NAPI
    -> __netif_receive_skb()
    -> netdev_rx_handler_call()   [net/core/dev.c]
    -> netdev_frame_hook()        [vport-netdev.c:57]
    -> netdev_port_receive()
         -> skb_share_check()
         -> skb_push_rcsum(ETH_HLEN)   [恢复 eth 头]
         -> ovs_vport_receive(vport, skb, NULL)

【VXLAN vport 接收】
UDP socket -> vxlan_rcv() -> vxlan_ecn_decapsulate()
    -> vxlan_rx_handler()
    -> ovs_vport_receive(vport, skb, tun_info)

【共同路径】
ovs_vport_receive()  [vport.c]
    -> ovs_flow_key_extract(tun_info, skb, &key)
    -> ovs_dp_process_packet(skb, &key)
```

### 13.5 vport 发送路径

```
do_output(dp, skb, out_port, key)
    -> ovs_vport_rcu(dp, out_port)     [查找目标 vport]
    -> ovs_vport_send(vport, skb, mac_proto)  [vport.c]
         -> vport->ops->send(skb)
              NETDEV: dev_queue_xmit(skb)     [走 qdisc 发出]
              INTERNAL: netif_rx(skb)          [注入内核协议栈]
              VXLAN: vxlan_xmit(skb)           [封装后发出]
              GRE:   gre_fb_xmit(skb)          [GRE 封装后发出]
```

### 13.6 vport_portids 轮询分发（`net/openvswitch/vport.c`）

```c
u32 ovs_vport_find_upcall_portid(const struct vport *vport, struct sk_buff *skb)
{
    struct vport_portids *ids = rcu_dereference(vport->upcall_portids);

    if (ids->n_ids == 1 && ids->ids[0] == 0)
        return 0;

    /* 用 skb 哈希做轮询（保证同一流总是到同一 vswitchd 线程） */
    return ids->ids[reciprocal_scale(skb_get_hash(skb), ids->n_ids)];
}
```

`reciprocal_scale` 是快速取模的替代（利用 `struct reciprocal_value rn_ids` 预计算倒数），将哈希值映射到 `[0, n_ids)` 区间。

---

## 14. 隧道封装：VxLAN / GRE / Geneve

### 14.1 VxLAN vport（`net/openvswitch/vport-vxlan.c`）

```c
static struct vport *vxlan_tnl_create(const struct vport_parms *parms)
{
    struct vxlan_config conf = {
        .no_share = true,       /* 不与其他 VXLAN 设备共享底层 UDP socket */
        .flags = VXLAN_F_COLLECT_METADATA |  /* 收集元数据（用于流匹配） */
                 VXLAN_F_UDP_ZERO_CSUM6_TX |  /* IPv6 UDP 校验和可为零 */
                 VXLAN_F_UDP_ZERO_CSUM6_RX |
                 VXLAN_F_REMCSUM_TX | VXLAN_F_REMCSUM_RX, /* 远端校验和 offload */
    };
    /* GBP 扩展（Group Based Policy）：
     * OVS 支持 VXLAN GBP，用于策略组标记 */
    if (exts[OVS_VXLAN_EXT_GBP])
        conf.flags |= VXLAN_F_GBP;
}
```

`VXLAN_F_COLLECT_METADATA` 是关键标志，使 VxLAN 设备工作在"元数据模式"：不绑定固定 VNI，而是从 skb 的 `dst_metadata`（`ip_tunnel_info`）读取 VNI 和远端 IP，支持动态隧道建立。

### 14.2 隧道 key 在 OVS 中的流转

```
入方向（解封装）：
  vxlan_rcv() -> ip_tunnel_info 附着到 skb 的 dst_metadata
  ovs_flow_key_extract()
      tun_info = skb_tunnel_info(skb)
      key->tun_key = *ip_tunnel_key_from_info(tun_info)
      key->tun_proto = tun_info->mode & IP_TUNNEL_INFO_TX ? ... : IPPROTO_UDP
      memcpy(key->tun_opts, ip_tunnel_opts(tun_info), tun_info->options_len)

出方向（封装）：
  OVS_KEY_ATTR_TUNNEL_INFO action
      -> set_tunnel_info(skb, tunnel_key)
      -> 封装 skb 的 dst_metadata
  ovs_vport_send() -> vxlan_xmit()
      -> 读取 skb 的 ip_tunnel_info
      -> 封装 VXLAN 头（VNI, 远端 IP, TTL 等）
```

### 14.3 Geneve 扩展选项支持

Geneve 支持可变长度选项（`geneve_opt`），OVS 通过 `tun_opts[]` 存储选项数据（最大 `IP_TUNNEL_OPTS_MAX` 字节），并利用"从尾部存储"策略使短选项仍能参与 `range` 优化：

```
tun_opts[IP_TUNNEL_OPTS_MAX] 布局（选项从尾部存储）：

IP_TUNNEL_OPTS_MAX=255
    |<--- 未用空间 --->|<--- opt_len 字节的选项数据 --->|
    0                  start=255-opt_len              255

TUN_METADATA_OFFSET(opt_len) = 255 - opt_len
TUN_METADATA_OPTS(key, opt_len) = &key->tun_opts[255 - opt_len]

优点：
  opt_len 较小时，mask->range.start 也接近 255，
  ovs_flow_mask_key 只处理尾部少量字节，减少工作量
```

---

## 15. Meter 限速子系统

### 15.1 数据结构（`net/openvswitch/meter.h`）

```c
struct dp_meter {
    spinlock_t lock;        /* per-meter 锁，保护令牌桶更新 */
    struct rcu_head rcu;
    u32 id;
    u16 kbps : 1;           /* 速率单位：1=kbps，0=包/秒 */
    u16 keep_stats : 1;     /* 是否保留 per-band 统计 */
    u16 n_bands;
    u32 max_delta_t;        /* 最大令牌积累时间（防 burst 无限增长） */
    u64 used;               /* 最后使用时间（jiffies） */
    struct ovs_flow_stats stats;
    struct dp_meter_band bands[] __counted_by(n_bands); /* 令牌桶 band */
};

struct dp_meter_band {
    u32 type;         /* OVS_BAND_TYPE_DROP / OVS_BAND_TYPE_DSCP_REMARK */
    u32 rate;         /* 速率（kbps 或 pps） */
    u32 burst_size;   /* burst 大小 */
    u64 bucket;       /* 当前令牌桶剩余量（以 1/1000 包或 bits 为单位） */
    struct ovs_flow_stats stats;  /* 超限统计 */
};
```

### 15.2 Meter 执行逻辑（`net/openvswitch/meter.c`）

```c
bool ovs_meter_execute(struct datapath *dp, struct sk_buff *skb,
                       struct sw_flow_key *key, u32 meter_id)
{
    struct dp_meter *meter = lookup_meter(&dp->meter_tbl, meter_id);
    if (!meter) return false;  /* meter 不存在，不限速 */

    spin_lock(&meter->lock);

    /* 计算自上次令牌桶刷新以来的时间差（精度：微秒） */
    now = ktime_get_ns();
    delta_t = min_t(u64, now - meter->used, meter->max_delta_t);
    meter->used = now;

    /* 遍历所有 band，找到触发超限的 band */
    for (i = 0; i < meter->n_bands; i++) {
        band = &meter->bands[i];
        /* 添加令牌：delta_t * rate */
        band->bucket += (u64)band->rate * delta_t;
        /* 限制桶容量（防止 burst 无限积累） */
        max_bucket_size = (u64)band->burst_size * NSEC_PER_MSEC * 8;
        band->bucket = min(band->bucket, max_bucket_size);

        if (band->bucket >= cost) {
            band->bucket -= cost;  /* 令牌充足，通过 */
        } else {
            /* 超限：执行 band action（DROP 或 DSCP_REMARK） */
            band->stats.packet_count++;
            band->stats.byte_count += skb->len;
            if (band->type == OVS_BAND_TYPE_DROP) {
                spin_unlock(&meter->lock);
                return true;  /* 返回 true 表示包已被丢弃 */
            }
        }
    }
    spin_unlock(&meter->lock);
    return false;  /* 未超限，继续执行后续 actions */
}
```

Meter 容量限制：`DP_METER_NUM_MAX=200000`（最多 20 万个 meter），`DP_MAX_BANDS=1`（每个 meter 目前仅支持 1 个 band）。Meter 实例存储在 `dp_meter_instance` 数组中，通过简单取模哈希（`meter_id % n_meters`）查找。

---

## 16. 丢包原因追踪：drop.h 与 dropreason 框架

### 16.1 OVS 丢包原因定义（`net/openvswitch/drop.h`）

```c
#define OVS_DROP_REASONS(R)
    R(OVS_DROP_LAST_ACTION)          /* action 列表执行完毕，skb 无更多去处 */
    R(OVS_DROP_ACTION_ERROR)         /* action 执行返回错误 */
    R(OVS_DROP_EXPLICIT)             /* 显式 DROP action（错误码=0） */
    R(OVS_DROP_EXPLICIT_WITH_ERROR)  /* 显式 DROP action（携带错误码） */
    R(OVS_DROP_METER)                /* 被限速器丢弃 */
    R(OVS_DROP_RECURSION_LIMIT)      /* 超过递归执行深度限制 */
    R(OVS_DROP_DEFERRED_LIMIT)       /* deferred action FIFO 已满 */
    R(OVS_DROP_FRAG_L2_TOO_LONG)     /* IP 分片时 L2 头超长 */
    R(OVS_DROP_FRAG_INVALID_PROTO)   /* 分片时协议不支持（非 IPv4/IPv6） */
    R(OVS_DROP_CONNTRACK)            /* conntrack 处理失败 */
    R(OVS_DROP_IP_TTL)               /* TTL 耗尽（DEC_TTL action） */

enum ovs_drop_reason {
    __OVS_DROP_REASON = SKB_DROP_REASON_SUBSYS_OPENVSWITCH <<
                            SKB_DROP_REASON_SUBSYS_SHIFT,
    OVS_DROP_LAST_ACTION, OVS_DROP_ACTION_ERROR, ...
};
```

OVS 丢包原因使用 Linux 内核统一的 `skb_drop_reason` 框架（`SKB_DROP_REASON_SUBSYS_OPENVSWITCH` 子系统标识），通过 `kfree_skb_reason()` 记录。这使得 `ss -s` 或 `nstat` 等工具可以区分 OVS 内部丢包与其他子系统丢包。

```c
static inline void ovs_kfree_skb_reason(struct sk_buff *skb,
                                         enum ovs_drop_reason reason)
{
    kfree_skb_reason(skb, (u32)reason);
}
```

---

## 17. MegaFlow 缓存深度解析

### 17.1 MegaFlow 与精确匹配缓存（EMC）的历史

原始 OVS 内核数据面只有精确匹配（Exact Match Cache，EMC）：

```
早期 OVS 三级缓存架构（已变化）：

L0: EMC（内核态，per-CPU 哈希表）
    精确匹配 5 元组，命中率高但流表大时内存消耗大
    现内核版本已移除 EMC，改为 MegaFlow + SMC

L1: MegaFlow（内核态，mask_array 遍历）
    通配符匹配，一条规则覆盖多个流
    当前内核 OVS 的主要查找机制

L2: 用户态流表（vswitchd）
    upcall 触发，vswitchd 学习并下发新 MegaFlow 规则
```

当前内核 OVS（Linux 5.x+）已不使用 EMC，完全依赖 MegaFlow + SMC（Software Mask Cache）：

```
当前内核 OVS 二级查找：

SMC（mask_cache）：记忆化 skb_hash -> mask_index
    |
    +-- cache hit -> flow_lookup(从 cached mask_index 开始)
    |                     |
    |                 命中 MegaFlow -> 执行 actions（快路径）
    |
    +-- cache miss -> 遍历所有 mask（最坏情况）
                          |
                      命中 MegaFlow -> 更新 SMC -> 执行 actions
                          |
                      全部未命中 -> upcall（慢路径）
```

### 17.2 MegaFlow 粒度的权衡

MegaFlow 的粒度（掩码细化程度）由 vswitchd 决定，影响内核性能：

```
细粒度 MegaFlow（精确掩码）：
  优点：规则数少，内存小
  缺点：一个新五元组就产生一条新规则，upcall 频繁
  适用：连接数少的场景

粗粒度 MegaFlow（宽通配）：
  优点：一条规则覆盖大量流，upcall 少
  缺点：掩码数增多，每包需比较更多掩码
  适用：连接数大、流量相似的场景

OVS 的自适应策略（vswitchd 层面）：
  学习阶段：精确匹配，快速积累规则
  优化阶段：合并相似流为 MegaFlow（OFPP_NORMAL 学习）
```

### 17.3 掩码数量对性能的影响

```
理论分析：

设掩码数量为 N，mask_cache 命中率为 H
平均每包掩码比较次数 = H * 1 + (1-H) * N/2

当 H=0.9, N=10：平均 = 0.9 + 0.5 = 1.4 次
当 H=0.9, N=100：平均 = 0.9 + 5 = 5.9 次
当 H=0.9, N=1000：平均 = 0.9 + 50 = 50.9 次

结论：掩码数量超过 ~50 时，即使 SMC 命中率很高，
      每包的掩码比较开销也开始显著影响吞吐量。

监控方法：
  n_mask_hit / (n_hit + n_missed) = 平均掩码比较次数
  理想值 < 5，超过 20 时需关注
```

---

## 18. OVS 模块初始化与注销流程

### 18.1 模块初始化（`net/openvswitch/datapath.c`）

```c
static int __init dp_init(void)
{
    /* 1. 初始化 flow 相关的 kmem_cache */
    err = ovs_flow_init();   /* flow_cache + flow_stats_cache */

    /* 2. 初始化 vport 操作注册表 */
    err = ovs_vport_init();

    /* 3. 注册网络命名空间子系统 */
    err = register_pernet_device(&ovs_net_ops);
    /* ovs_net_ops.init = ovs_init_net：为每个 net namespace 初始化 ovs_net */

    /* 4. 注册网络设备事件通知（端口插拔） */
    err = register_netdevice_notifier(&ovs_dp_device_notifier);

    /* 5. 注册内置 vport 类型（netdev + internal_dev） */
    err = ovs_netdev_init();   /* OVS_VPORT_TYPE_NETDEV */
    err = ovs_internal_dev_rtnl_link_register();  /* OVS_VPORT_TYPE_INTERNAL */

    /* 6. 注册 Generic Netlink families */
    err = dp_register_genl();
    /* 注册 OVS_PACKET/FLOW/DP/VPORT/METER 五个 Netlink family */

    /* 7. 注册 per-CPU 存储 */
    ovs_pcpu_storage = alloc_percpu(struct ovs_pcpu_storage);
    /* 初始化 bh_lock, exec_level=0, owner=NULL */
}
module_init(dp_init);

static void dp_cleanup(void)
{
    dp_unregister_genl(ARRAY_SIZE(dp_genl_families));
    ovs_internal_dev_rtnl_link_unregister();
    ovs_netdev_exit();
    unregister_netdevice_notifier(&ovs_dp_device_notifier);
    unregister_pernet_device(&ovs_net_ops);
    rcu_barrier();             /* 等待所有 RCU 回调完成 */
    ovs_vport_exit();
    ovs_flow_exit();
    free_percpu(ovs_pcpu_storage);
}
module_exit(dp_cleanup);
```

### 18.2 per-namespace 初始化（`net/openvswitch/datapath.c`）

```c
static int ovs_init_net(struct net *net)
{
    struct ovs_net *ovs_net = net_generic(net, ovs_net_id);

    INIT_LIST_HEAD(&ovs_net->dps);
    INIT_WORK(&ovs_net->dp_notify_work, ovs_dp_notify_wq);
    INIT_DELAYED_WORK(&ovs_net->masks_rebalance, ovs_dp_masks_rebalance);

#if IS_ENABLED(CONFIG_NETFILTER_CONNCOUNT)
    err = ovs_ct_limit_init(net, ovs_net);
#endif
    return err;
}

static void ovs_exit_net(struct net *net)
{
    struct datapath *dp, *dp_next;
    struct ovs_net *ovs_net = net_generic(net, ovs_net_id);

    ovs_lock();
    /* 销毁该 namespace 下的所有 datapath */
    list_for_each_entry_safe(dp, dp_next, &ovs_net->dps, list_node)
        __dp_destroy(dp);
    ovs_unlock();

    cancel_delayed_work_sync(&ovs_net->masks_rebalance);
    cancel_work_sync(&ovs_net->dp_notify_work);

#if IS_ENABLED(CONFIG_NETFILTER_CONNCOUNT)
    ovs_ct_limit_exit(net, ovs_net);
#endif
}
```

---

## 19. 网络命名空间支持

### 19.1 struct ovs_net（`net/openvswitch/datapath.h:170`）

```c
struct ovs_net {
    struct list_head dps;              /* 该 namespace 下的所有 datapath */
    struct work_struct dp_notify_work; /* 端口插拔事件处理工作队列 */
    struct delayed_work masks_rebalance; /* 掩码重排延迟工作队列 */
#if IS_ENABLED(CONFIG_NETFILTER_CONNCOUNT)
    struct ovs_ct_limit_info *ct_limit_info; /* per-zone CT 连接数限制 */
#endif
    bool xt_label;  /* 是否为该 namespace 配置了 connlabels */
};
```

### 19.2 Namespace 隔离机制

```
network namespace 隔离：

namespace A（如容器 1）       namespace B（如容器 2）
    |                              |
    v                              v
ovs_net_A                      ovs_net_B
  dps: [br0, br1]                dps: [br0]
  masks_rebalance                masks_rebalance
    |                              |
    v                              v
datapath_br0_A                 datapath_br0_B
  flow_table（独立）              flow_table（独立）
  ports: [eth0, veth0]           ports: [eth1, veth1]

每个 namespace 有独立的流表、端口和 conntrack 限制
不同 namespace 的 OVS 配置完全隔离
```

`get_dp_rcu`（`net/openvswitch/datapath.h:288`）通过 `dev_get_by_index_rcu(net, dp_ifindex)` 在特定 namespace 中查找 datapath，保证不同 namespace 的 datapath 命名不冲突。

---

## 20. OVS-DPDK vs 内核 OVS 性能对比

### 20.1 架构对比

```
内核 OVS（kernel datapath）：
  优势：
    - 无需额外组件，与标准内核完全集成
    - 支持所有内核网络特性（conntrack、iptables 联动）
    - 小规模场景部署简单
    - 内核版本更新自动获得优化
  劣势：
    - 软中断处理，有上下文切换开销
    - 内存复制（skb 数据可能需要多次 copy）
    - 无法绕过内核 L2 层处理
    - 单核包速上限约 5-10 Mpps

OVS-DPDK（DPDK datapath）：
  优势：
    - 用户态轮询（PMD），无中断、无上下文切换
    - 零拷贝（DPDK mbuf 直接操作）
    - NUMA 感知内存分配
    - 单核包速可达 20-40 Mpps（取决于包大小）
    - 支持 SR-IOV 直通、RDMA
  劣势：
    - 需要独占 CPU core 做 PMD 轮询（CPU 资源浪费）
    - 内核网络特性（iptables、conntrack）不可直接使用
    - 部署和调优复杂
    - 内存（hugepage）需要预分配
```

### 20.2 性能指标对比（参考值）

| 指标 | 内核 OVS | OVS-DPDK | 硬件 TC Offload |
|------|---------|---------|----------------|
| 单核 64 字节包速 | ~2-5 Mpps | ~20-40 Mpps | ~100+ Mpps |
| 单核 1500 字节包速 | ~1-3 Mpps | ~5-10 Mpps | ~10+ Mpps |
| 流表规模 | 百万级 | 百万级 | 千~万级（ASIC 限制） |
| CT 支持 | 完整支持 | 部分支持（OVS-DPDK CT） | 部分支持 |
| 延迟（64B 包） | ~10-50 µs | ~1-5 µs | <1 µs |
| 内存占用 | 低（按需分配） | 高（hugepage 预分配） | 极低 |

### 20.3 性能关键路径对比（代码层面）

```
内核 OVS 快路径（典型 5 元组精确匹配）：
  ovs_dp_process_packet()
    rcu_dereference() × 3         # mask_cache, mask_array, table_instance
    jhash_1word() × 1             # skb_hash rehash（若有 recirc）
    mask_cache 查找 × 4 段        # 4 次内存读取
    ovs_flow_mask_key() × 1       # ~20 次 64 位 AND 操作
    jhash2() × 1                  # ~40 字节 hash
    hlist 遍历 × 1                # 通常 1-2 个元素
    rcu_dereference(sf_acts) × 1
    nla_next() 遍历 actions       # 通常 2-5 个 action
  总开销：~200-500 ns（~500-1200 cycles @ 2.4GHz）

OVS-DPDK PMD 快路径：
  类似逻辑，但在用户态执行，无 softirq overhead
  可使用 hugepage TLB，减少 cache miss
  总开销：~100-300 ns（无中断/调度开销）
```

### 20.4 DPDK EMC（精确匹配缓存）

OVS-DPDK 保留了 EMC（Exact Match Cache），内核 OVS 已移除。EMC 是 per-CPU 的 8192 条精确哈希表，命中时绕过掩码匹配，延迟最低。

```
OVS-DPDK 三级查找（用户态）：

EMC (8192 entries, per-CPU, exact match)
  -> 命中 -> 直接执行 actions
  -> 未命中
      -> SMC (mask cache)
          -> 命中 -> MegaFlow 匹配 -> 执行
          -> 未命中 -> 全量 MegaFlow 扫描 -> upcall
```

---

## 21. TC Offload 与 OVS 硬件卸载深度分析

### 21.1 TC Offload 架构层次

```
+--------------------------------+
|  OVS 控制面（vswitchd + OVSDB） |
+---------------+----------------+
                | OVS_FLOW_CMD_NEW
                v
+---------------+----------------+
|  OVS 内核模块（openvswitch.ko） |
|  ovs_flow_tbl_insert()         |
|  tc_cls_common_offload()       |   （若 vport 支持 TC offload）
+---------------+----------------+
                |
    +-----------+-----------+
    |                       |
    v                       v
+--------+           +----------+
| 软件   |           | TC flower |
| 流表   |           | offload   |
| (默认) |           | (卸载)    |
+--------+           +-----+----+
                           |
                           v
                    +------+------+
                    | 网卡驱动     |
                    | ndo_setup_tc|
                    +------+------+
                           |
                           v
                    +------+------+
                    |  NIC ASIC   |
                    | 硬件流表    |
                    +------------+
```

### 21.2 OVS 与 TC 的 recirc ID 共享

当 `OVS_DP_F_TC_RECIRC_SHARING` 特性启用时，OVS 的 recirc ID 与内核 TC 的 recirc ID 共用同一命名空间，使得硬件可以实现多阶段流水线处理：

```
OVS 流规则（带 recirc）：
  match(in_port=eth0, vlan=100) -> action(pop_vlan, recirc(id=5))
  match(recirc_id=5, ip_dst=10.0.0.1) -> action(output(port=eth1))

TC flower offload：
  tc filter add dev eth0 ingress \
    flower vlan_id 100 \
    action vlan pop \
    action goto chain 5    # recirc_id=5 映射为 TC chain 5

  tc filter add dev eth0 ingress chain 5 \
    flower ip_dst 10.0.0.1 \
    action mirred egress redirect dev eth1
```

### 21.3 部分卸载（Partial Offload）

当流规则中包含硬件不支持的 action（如 CT NAT）时，可以进行部分卸载：

```
完整流规则：
  match(...) -> [pop_vlan, output(eth1), ct(commit, nat)]

部分卸载策略：
  硬件处理：pop_vlan + output（支持）
  软件处理：ct + nat（不支持硬件卸载）

实现方式：
  TC flower 规则：match(...) -> [pop_vlan, trap]
  ^-- 硬件处理可卸载部分，trap 后上送软件
  软件接收 trapped 包 -> 继续执行 ct + nat

注意：这种方式硬件只能加速部分工作，软件仍需介入
```

### 21.4 硬件流表统计读取

```bash
# 读取硬件 TC flower 统计
tc filter show dev eth0 ingress
# 输出包含 hw_stats: immediate

# 通过 ethtool 读取 NIC 硬件流表统计
ethtool -S eth0 | grep -i tc_

# 通过 mlx5 驱动读取精确硬件统计
cat /sys/class/net/eth0/device/infiniband/mlx5_*/ports/1/hw_counters/rx_packets
```

---

## 22. OVS 与 eBPF 新方向

### 22.1 ovs-bpf 概念

ovs-bpf 是将 OVS 数据面部分或全部迁移到 eBPF 程序中的研究方向，主要有以下几种实现思路：

```
1. XDP（eXpress Data Path）offload：
   在网卡驱动层（甚至 SmartNIC）运行 eBPF 程序，
   比内核 OVS 更早截获数据包

   XDP_DROP   <- 直接丢弃（无需 SKB 分配）
   XDP_TX     <- 直接发回同一网卡
   XDP_PASS   <- 传递给上层（含 OVS rx_handler）

2. TC BPF（cls_bpf）：
   在 TC ingress/egress 挂载 eBPF 程序
   可与 OVS TC offload 协同工作

3. Bpfilter + OVS：
   用 eBPF 实现 conntrack，替代 nf_conntrack
   减少内核 CT 路径开销

4. OVS BPF datapath（实验性）：
   完全用 eBPF maps 实现流表查找
   使用 BPF_MAP_TYPE_HASH 作为流表
   使用 BPF_PROG_TYPE_SCHED_CLS 作为 action 执行引擎
```

### 22.2 eBPF Maps 作为 OVS 流表

```
eBPF OVS 流表概念设计：

struct bpf_map flow_table {
    type = BPF_MAP_TYPE_HASH
    key_size = sizeof(struct sw_flow_key)
    value_size = sizeof(struct encoded_actions)
    max_entries = 1M
}

eBPF 程序（tc_cls ingress）：
  1. 解析 skb -> 填充 sw_flow_key
  2. bpf_map_lookup_elem(&flow_table, &key)
  3. 命中：执行编码后的 actions（OUTPUT/SET/...）
  4. 未命中：bpf_redirect_map 到 upcall socket

优势：
  - 无需内核模块
  - 可动态更新流表（BPF map update 无需重载模块）
  - 与 XDP 协同，可实现极低延迟

挑战：
  - eBPF 程序大小和指令数限制
  - 通配符匹配（MegaFlow）在 eBPF 中实现复杂
  - CT/NAT 集成困难
  - 与现有 OVS 管理面兼容性
```

### 22.3 现有 eBPF 与 OVS 的集成点

```
当前可行的 OVS + eBPF 集成点：

1. OVS TC Offload + XDP 协同：
   XDP 处理已知高频流（精确匹配）
   OVS 软件路径处理新流和通配符匹配
   通过 BPF_MAP 共享状态

2. eBPF-based sFlow/IPFIX：
   用 eBPF 程序实现采样，替代 OVS SAMPLE action
   通过 perf_event_output 发送样本到用户态
   减少对 vswitchd 的依赖

3. BPF kprobe/tracepoint 监控：
   在 ovs_dp_process_packet、masked_flow_lookup 等函数
   挂载 kprobe 进行性能分析，无需修改内核代码

4. Katran（Meta 开源）：
   使用 XDP + eBPF 实现四层负载均衡
   可与 OVS 共存，分担 L4 LB 负载
```

### 22.4 tracepoint 集成（`net/openvswitch/openvswitch_trace.h`）

OVS 已内置 tracepoint，用于 ftrace/eBPF 追踪（`net/openvswitch/openvswitch_trace.c`）：

```c
/* 主要 tracepoint：*/
DEFINE_TRACE(ovs_do_execute_action);  /* 每个 action 执行前触发 */
DEFINE_TRACE(ovs_dp_upcall);          /* upcall 发送时触发 */

/* 使用 perf/bpftrace 追踪 OVS action 执行：*/
// bpftrace -e 'tracepoint:openvswitch:ovs_do_execute_action { @[args->action_type] = count(); }'
```

---

## 23. OVS 调试与可观测性

### 23.1 常用调试命令

```bash
# 查看 datapath 基本信息和统计
ovs-appctl dpif/show

# 查看所有流表（含统计）
ovs-appctl dpctl/dump-flows
# 输出示例：
# in_port(1),eth(...),ipv4(src=10.0.0.1,dst=10.0.0.2,proto=6,...),
#   tcp(src=1234,dst=80) packets:1234, bytes:123456, used:0.123s, actions:2

# 查看流表统计概要
ovs-appctl dpctl/show

# 清空流表（危险！会导致所有流重走慢路径）
ovs-appctl dpctl/del-flows

# 查看 mask 数量和 cache 效率
ovs-appctl dpctl/show
# 输出含：lookups: hit:N missed:N lost:N
#         flows: N
#         masks: hit:N total:N hit/pkt:N.NN

# 动态追踪 upcall（需要 ovs-vswitchd 调试级别）
ovs-appctl vlog/set dpif:file:dbg

# 测试流规则匹配（注入虚拟包）
ovs-appctl ofproto/trace br0 in_port=1,tcp,nw_src=10.0.0.1,tp_dst=80
```

### 23.2 内核 tracepoint 追踪

```bash
# 追踪 OVS upcall（需要 ftrace 支持）
echo 1 > /sys/kernel/debug/tracing/events/openvswitch/ovs_dp_upcall/enable
cat /sys/kernel/debug/tracing/trace

# 追踪所有 OVS 事件
echo 1 > /sys/kernel/debug/tracing/events/openvswitch/enable

# 用 perf 统计 OVS 热函数
perf top -e cycles:k --call-graph dwarf -p $(pgrep ovs-vswitchd)
```

### 23.3 流表性能指标分析

```
关键性能指标（通过 ovs-appctl dpctl/show 获取）：

1. hit/pkt 比率（掩码命中效率）：
   hit/pkt = n_mask_hit / (n_hit + n_missed)
   理想值：< 2
   警戒值：> 10（说明掩码过多，需要优化流规则）

2. 缓存命中率：
   cache_hit_rate = n_cache_hit / (n_hit + n_missed)
   理想值：> 80%
   低值说明：流量多样性高，或 mask_cache 大小不足

3. upcall 比率：
   upcall_rate = n_missed / (n_hit + n_missed)
   理想值：< 1%（稳定流量下）
   高值说明：流规则不稳定或 vswitchd 处理慢

4. 丢包率：
   lost_rate = n_lost / n_missed
   任何非零值都需要关注：vswitchd 处理 upcall 的速度跟不上
```

### 23.4 /proc 与 sysfs 接口

```bash
# 查看 OVS 内核模块信息
cat /sys/module/openvswitch/parameters/

# 通过 /proc/net 查看 Netlink 连接状态
cat /proc/net/netlink | grep openvswitch

# 通过 perf_event 追踪 kfree_skb_reason（查看 OVS 丢包）
perf stat -e 'skb:kfree_skb' -a sleep 1
```

---

## 24. 常见性能问题与调优

### 24.1 问题：n_missed 过高（upcall 风暴）

```
症状：CPU 使用率高，n_missed 持续增长，vswitchd 日志频繁

原因分析：
  1. 新流建立速率过高（如端口扫描、DDoS）
  2. 流规则超时太短，频繁老化重建
  3. vswitchd 处理 upcall 的速度赶不上

调优方案：
  # 延长流规则超时
  ovs-vsctl set Bridge br0 other-config:max-idle=30000

  # 启用 per-CPU upcall 分发（提高 vswitchd 并发处理能力）
  ovs-vsctl set Open_vSwitch . other-config:n-handler-threads=4

  # 检查 vswitchd 处理延迟
  ovs-appctl coverage/show | grep -i upcall
```

### 24.2 问题：hit/pkt 过高（掩码过多）

```
症状：hit/pkt > 10，CPU 在 masked_flow_lookup 上开销大

原因分析：
  1. 流规则设计不当，产生了大量不同的掩码
  2. 连接跟踪（CT）状态变化导致每种 CT state 对应不同掩码

调优方案：
  # 查看当前掩码数量
  ovs-appctl dpctl/show | grep masks

  # 优化流规则，减少掩码多样性
  # 例如，将 ct_state 精确匹配改为 ct_state+tracked 通配
  ovs-ofctl add-flow br0 "ct_state=+trk+est,actions=NORMAL"

  # 调整 mask_cache 大小（单位：条目数，必须是 2 的幂）
  ovs-appctl dpctl/set-masks-cache-size 1024
```

### 24.3 问题：n_lost 非零（upcall 队列满）

```
症状：n_lost 计数增长，部分新流丢失

原因分析：
  vswitchd 的 Netlink socket 接收缓冲区溢出
  通常在流量突发时发生

调优方案：
  # 增大 Netlink 接收缓冲区
  sysctl -w net.core.rmem_max=268435456
  sysctl -w net.core.rmem_default=268435456

  # 增加 vswitchd 的 Netlink 线程数
  ovs-vsctl set Open_vSwitch . other-config:n-revalidator-threads=4

  # 检查 vswitchd 是否存在锁竞争
  ovs-appctl coverage/show | grep ofproto
```

### 24.4 问题：PREEMPT_RT 下性能下降

```
症状：启用 CONFIG_PREEMPT_RT 后 OVS 吞吐量下降

原因：
  ovs_pcpu_storage->bh_lock 成为竞争热点
  PREEMPT_RT 下 local_lock_nested_bh 有实际加锁开销

分析路径：
  1. 确认是否有多个任务竞争同一 CPU 的 ovs_pcpu_storage
  2. 检查 exec_level 是否经常 > 0（recirc 深度过大）
  3. 减少流规则中的 RECIRC action 层级

调优：
  减少 recirc 深度，将多级 pipeline 合并为单级规则
  使用 OVS_CHECK_PKT_LEN 替代部分 recirc 场景
```

### 24.5 内存调优

```
流表内存估算：

每条流（sw_flow）的内存开销：
  sizeof(sw_flow) ≈ 400-500 bytes（含 key、stats[0]）
  + sizeof(sw_flow_actions) ≈ 64 + actions_len bytes（平均约 100 bytes）
  + cpu_used_mask（per-CPU bitmap）

100万条流的估算内存：
  100w × (500 + 100) = ~600 MB

掩码数组（mask_array）：
  通常 < 100 个掩码，内存可忽略

mask_cache：
  默认 256 条 × 8 bytes × nr_cpus
  32 CPU 机器：256 × 8 × 32 = 64 KB

调优建议：
  - 避免不必要的掩码多样性（减少内存和 CPU）
  - 对高并发场景，增大哈希表初始大小（无直接参数，需修改 TBL_MIN_BUCKETS）
  - 及时清理老化流（设置合理的 max-idle）
```

---

## 25. 附录：关键代码位置速查

| 功能 | 文件 | 行号（参考） |
|------|------|------------|
| `ovs_dp_process_packet` | `net/openvswitch/datapath.c` | 245 |
| `ovs_dp_upcall` | `net/openvswitch/datapath.c` | 329 |
| `queue_gso_packets` | `net/openvswitch/datapath.c` | 366 |
| `queue_userspace_packet` | `net/openvswitch/datapath.c` | 451 |
| `ovs_flow_cmd_new` | `net/openvswitch/datapath.c` | 995 |
| `dp_init (module_init)` | `net/openvswitch/datapath.c` | 末尾 |
| `struct dp_stats_percpu` | `net/openvswitch/datapath.h` | 46 |
| `struct datapath` | `net/openvswitch/datapath.h` | 88 |
| `struct ovs_skb_cb` | `net/openvswitch/datapath.h` | 127 |
| `struct dp_upcall_info` | `net/openvswitch/datapath.h` | 151 |
| `struct ovs_net` | `net/openvswitch/datapath.h` | 170 |
| `struct ovs_pcpu_storage` | `net/openvswitch/datapath.h` | 218 |
| `OVS_RECURSION_LIMIT` | `net/openvswitch/datapath.h` | 204 |
| `struct sw_flow_key` | `net/openvswitch/flow.h` | 75 |
| `SW_FLOW_KEY_INVALID` | `net/openvswitch/flow.h` | 32 |
| `MPLS_LABEL_DEPTH` | `net/openvswitch/flow.h` | 33 |
| `struct vlan_head` | `net/openvswitch/flow.h` | 61 |
| `struct sw_flow_mask` | `net/openvswitch/flow.h` | 183 |
| `struct sw_flow_id` | `net/openvswitch/flow.h` | 198 |
| `MAX_UFID_LENGTH` | `net/openvswitch/flow.h` | 196 |
| `struct sw_flow_actions` | `net/openvswitch/flow.h` | 206 |
| `struct sw_flow_stats` | `net/openvswitch/flow.h` | 213 |
| `struct sw_flow` | `net/openvswitch/flow.h` | 221 |
| `struct mask_cache_entry` | `net/openvswitch/flow_table.h` | 25 |
| `struct mask_cache` | `net/openvswitch/flow_table.h` | 30 |
| `struct mask_array` | `net/openvswitch/flow_table.h` | 46 |
| `struct table_instance` | `net/openvswitch/flow_table.h` | 54 |
| `struct flow_table` | `net/openvswitch/flow_table.h` | 62 |
| `TBL_MIN_BUCKETS` | `net/openvswitch/flow_table.c` | 37 |
| `MASK_ARRAY_SIZE_MIN` | `net/openvswitch/flow_table.c` | 38 |
| `REHASH_INTERVAL` | `net/openvswitch/flow_table.c` | 39 |
| `MC_DEFAULT_HASH_ENTRIES` | `net/openvswitch/flow_table.c` | 41 |
| `ovs_flow_mask_key` | `net/openvswitch/flow_table.c` | 53 |
| `ovs_flow_alloc` | `net/openvswitch/flow_table.c` | 72 |
| `table_instance_rehash` | `net/openvswitch/flow_table.c` | 601 |
| `flow_hash` | `net/openvswitch/flow_table.c` | 643 |
| `flow_key_start` | `net/openvswitch/flow_table.c` | 654 |
| `cmp_key` | `net/openvswitch/flow_table.c` | 663 |
| `masked_flow_lookup` | `net/openvswitch/flow_table.c` | 696 |
| `flow_lookup` | `net/openvswitch/flow_table.c` | 725 |
| `ovs_flow_tbl_lookup_stats` | `net/openvswitch/flow_table.c` | 781 |
| `clone_key` | `net/openvswitch/actions.c` | 47 |
| `action_fifo_put / get` | `net/openvswitch/actions.c` | 73-87 |
| `add_deferred_actions` | `net/openvswitch/actions.c` | 90 |
| `push_mpls / pop_mpls` | `net/openvswitch/actions.c` | 129-160 |
| `pop_vlan / push_vlan` | `net/openvswitch/actions.c` | 182-211 |
| `set_eth_addr` | `net/openvswitch/actions.c` | 225 |
| `do_output` | `net/openvswitch/actions.c` | 828 |
| `output_userspace` | `net/openvswitch/actions.c` | 861 |
| `sample` | `net/openvswitch/actions.c` | 940 |
| `execute_recirc` | `net/openvswitch/actions.c` | 1114 |
| `execute_check_pkt_len` | `net/openvswitch/actions.c` | 1133 |
| `execute_dec_ttl` | `net/openvswitch/actions.c` | 1172 |
| `execute_psample` | `net/openvswitch/actions.c` | 1211 |
| `do_execute_actions` | `net/openvswitch/actions.c` | 1250 |
| `clone_execute` | `net/openvswitch/actions.c` | 1479 |
| `enum ovs_ct_nat` | `net/openvswitch/conntrack.c` | 54 |
| `struct ovs_conntrack_info` | `net/openvswitch/conntrack.c` | 61 |
| `ovs_ct_limit_enabled` | `net/openvswitch/conntrack.c` | 84 |
| `__ovs_ct_lookup` | `net/openvswitch/conntrack.c` | 724 |
| `ovs_ct_check_limit` | `net/openvswitch/conntrack.c` | 930 |
| `ovs_ct_commit` | `net/openvswitch/conntrack.c` | 956 |
| `ovs_ct_execute` | `net/openvswitch/conntrack.c` | 1036 |
| `ovs_ct_clear` | `net/openvswitch/conntrack.c` | 1075 |
| `netdev_port_receive` | `net/openvswitch/vport-netdev.c` | 29 |
| `netdev_frame_hook` | `net/openvswitch/vport-netdev.c` | 57 |
| `ovs_netdev_link` | `net/openvswitch/vport-netdev.c` | 76 |
| `ovs_netdev_get_vport` | `net/openvswitch/vport-netdev.c` | 201 |
| `struct vport` | `net/openvswitch/vport.h` | 74 |
| `struct vport_ops` | `net/openvswitch/vport.h` | 133 |
| `struct vport_upcall_stats_percpu` | `net/openvswitch/vport.h` | 155 |
| `vport_priv` | `net/openvswitch/vport.h` | 178 |
| `struct dp_meter` | `net/openvswitch/meter.h` | 32 |
| `struct dp_meter_table` | `net/openvswitch/meter.h` | 50 |
| `DP_METER_NUM_MAX` | `net/openvswitch/meter.h` | 23 |
| `OVS_DROP_REASONS` | `net/openvswitch/drop.h` | 11 |

---

*由 Claude Code 分析生成*

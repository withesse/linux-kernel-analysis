# Linux TC 流量控制子系统深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`net/sched/` | `include/net/sch_generic.h`

---

## 目录

1. [TC 概述](#1-tc-概述)
2. [TC 在发送路径中的位置](#2-tc-在发送路径中的位置)
3. [Qdisc 框架](#3-qdisc-框架)
4. [主要 Qdisc 算法](#4-主要-qdisc-算法)
5. [TC 分类器](#5-tc-分类器)
6. [TC Action](#6-tc-action)
7. [TC BPF（eBPF 在 TC 中）](#7-tc-bpfebpf-在-tc-中)
8. [Ingress Qdisc](#8-ingress-qdisc)
9. [实际应用场景](#9-实际应用场景)
10. [Netlink 接口](#10-netlink-接口)
11. [`net/sched/` 目录主要文件一览](#11-netsched-目录主要文件一览)
12. [调试工具](#12-调试工具)
13. [Qdisc 三层结构深度解析](#13-qdisc-三层结构深度解析)
14. [Qdisc 运行时并发控制](#14-qdisc-运行时并发控制)
15. [HFSC 层级公平服务曲线](#15-hfsc-层级公平服务曲线)
16. [FQ：面向 TCP Pacing 的公平队列](#16-fq面向-tcp-pacing-的公平队列)
17. [TC filter 框架深度解析](#17-tc-filter-框架深度解析)
18. [flower 分类器与硬件卸载](#18-flower-分类器与硬件卸载)
19. [TC 硬件卸载机制（TC Offload）](#19-tc-硬件卸载机制tc-offload)
20. [TC Action 深度解析](#20-tc-action-深度解析)
21. [eBPF TC：cls_bpf 与 direct-action 模式](#21-ebpf-tccls_bpf-与-direct-action-模式)
22. [TCX：多程序 TC BPF 框架](#22-tcx多程序-tc-bpf-框架)
23. [入向（ingress）vs 出向（egress）全路径对比](#23-入向ingress-vs-出向egress全路径对比)
24. [MQPRIO 与多队列设备](#24-mqprio-与多队列设备)
25. [TAPRIO：时间感知优先级整形](#25-taprio时间感知优先级整形)
26. [网络命名空间与 TC 隔离](#26-网络命名空间与-tc-隔离)
27. [Watchdog 定时器机制](#27-watchdog-定时器机制)
28. [TC 性能优化与 NOLOCK 模式](#28-tc-性能优化与-nolock-模式)
29. [完整数据流总结](#29-完整数据流总结)

---

## 1. TC 概述

Linux TC（Traffic Control，流量控制）是内核网络栈中实现 QoS（Quality of Service）的核心子系统。它工作在网络设备的发送队列层，能够对流量进行调度、整形、分类、过滤和重定向。

### 1.1 TC 能做什么

- **带宽限速（Shaping）**：限制某个接口或某类流量的最大发送速率
- **带宽分层分配（Scheduling）**：为不同业务分配不同带宽优先级（如 HTB）
- **主动队列管理（AQM）**：在缓冲区满之前主动丢包/标记，解决 bufferbloat
- **流量分类（Classification）**：将报文按 5 元组、DSCP、cgroup 等特征分流
- **重定向与镜像（Redirect/Mirror）**：将报文转发到另一个接口或复制一份
- **数据包改写（Mangling）**：修改报文头部字段

### 1.2 tc 命令与内核的关系

用户空间的 `tc` 工具（来自 iproute2）通过 **rtnetlink** 套接字向内核发送 `RTM_NEWQDISC`、`RTM_NEWTFILTER`、`RTM_NEWCHAIN` 等消息，内核侧由 `net/sched/sch_api.c` 和 `net/sched/cls_api.c` 接收并处理。

```
用户空间                       内核空间
+-----------+   rtnetlink    +------------------+
|  tc 命令  | ------------> | sch_api.c        |
|  iproute2 |  RTM_NEWQDISC | cls_api.c        |
|           | <------------ | act_api.c        |
+-----------+   netlink ack +------------------+
```

TC 子系统由三大对象组成：

```
+--------------------------------------------------+
|                   TC 子系统                       |
|                                                  |
|  Qdisc (排队规则)                                 |
|    |-- Filter/Classifier (分类器)                 |
|         |-- Action (动作)                         |
+--------------------------------------------------+
```

每个**网络设备的每条发送队列**（`struct netdev_queue`）都关联一个 root qdisc。

---

## 2. TC 在发送路径中的位置

### 2.1 整体发送路径

```
应用层 write()/sendmsg()
        |
        v
    socket 层 (TCP/UDP)
        |
        v
    IP 层 ip_output() / ip6_output()
        |
        v
    dev_queue_xmit()          <-- TC 入口
        |
        +--> sch_handle_egress()   (clsact egress BPF/filter)
        |
        +--> __dev_xmit_skb()
              |
              +--> q->enqueue(skb, q, ...)   入队到 qdisc
              |
              +--> __qdisc_run(q)
                    |
                    +--> qdisc_restart()
                          |
                          +--> dequeue_skb()    从 qdisc 出队
                          |
                          +--> sch_direct_xmit()
                                |
                                +--> dev_hard_start_xmit()  --> 驱动
```

### 2.2 `__dev_queue_xmit()` 关键代码

文件：`net/core/dev.c`，第 4743 行

```c
int __dev_queue_xmit(struct sk_buff *skb, struct net_device *sb_dev)
{
    // ...
    // egress clsact 处理（BPF/filter on egress）
    skb = sch_handle_egress(skb, &rc, dev);

    // 选择 TX 队列
    txq = netdev_core_pick_tx(dev, skb, sb_dev);

    // 获取该队列关联的 qdisc
    q = rcu_dereference_bh(txq->qdisc);

    if (q->enqueue) {
        rc = __dev_xmit_skb(skb, q, dev, txq);  // 走 qdisc 路径
        goto out;
    }
    // 无 qdisc（noqueue）时直接发送
    // ...
}
```

### 2.3 `__dev_xmit_skb()` 的快速路径

当 qdisc 标记了 `TCQ_F_CAN_BYPASS`（如空的 pfifo_fast）且队列为空时，可以绕过 enqueue/dequeue，直接调用 `sch_direct_xmit()`，降低延迟。

### 2.4 `__qdisc_run()` 发包循环

文件：`net/sched/sch_generic.c`，第 415 行

```c
void __qdisc_run(struct Qdisc *q)
{
    int quota = READ_ONCE(net_hotdata.dev_tx_weight);  // 默认 64
    int packets;

    while (qdisc_restart(q, &packets, quota)) {
        quota -= packets;
        if (quota <= 0) {
            __netif_schedule(q);  // 延迟到 softirq 继续
            break;
        }
    }
}
```

`dev_tx_weight` 限制单次调度最多发送的包数，防止一个设备独占 CPU。

---

## 3. Qdisc 框架

### 3.1 `struct Qdisc` 核心结构

文件：`include/net/sch_generic.h`，第 66 行

```
struct Qdisc {
    +------------------------------------------+
    | enqueue()          入队函数指针            |
    | dequeue()          出队函数指针            |
    | flags              TCQ_F_* 标志位          |
    | limit              队列长度上限            |
    | ops                --> struct Qdisc_ops   |
    | handle             qdisc 句柄 (MAJ:MIN)   |
    | parent             父 qdisc 句柄           |
    | dev_queue          --> struct netdev_queue |
    +------------------------------------------+
    | [cacheline: read-mostly]                  |
    | gso_skb            GSO 重入队列            |
    | next_sched         调度链表                |
    +------------------------------------------+
    | [cacheline: write-heavy]                  |
    | q (qdisc_skb_head) 主队列头尾指针 + qlen   |
    | state              MISSED/DRAINING 标志    |
    | bstats             字节/包统计             |
    | qstats             backlog/drops 统计      |
    | running            是否正在 dequeue        |
    +------------------------------------------+
    | seqlock            NOLOCK qdisc 用         |
    | privdata[]         算法私有数据            |
    +------------------------------------------+
}
```

关键标志位（`include/net/sch_generic.h`，第 72 行起）：

| 标志 | 值 | 含义 |
|------|----|------|
| `TCQ_F_BUILTIN` | 1 | 内置 qdisc（noop/noqueue），不需要 refcount |
| `TCQ_F_INGRESS` | 2 | 入方向 qdisc |
| `TCQ_F_CAN_BYPASS` | 4 | 允许快速路径绕过 enqueue/dequeue |
| `TCQ_F_NOLOCK` | 0x100 | 无锁 qdisc（如 FQ），用 seqlock |
| `TCQ_F_OFFLOADED` | 0x200 | 已卸载到硬件 |
| `TCQ_F_CPUSTATS` | 0x20 | 使用 per-CPU 统计 |

### 3.2 `struct Qdisc_ops` — 操作表

文件：`include/net/sch_generic.h`，第 304 行

```c
struct Qdisc_ops {
    struct Qdisc_ops     *next;       // 全局链表（qdisc_base）
    const struct Qdisc_class_ops *cl_ops; // 有类 qdisc 的 class 操作
    char                  id[IFNAMSIZ]; // 名称，如 "htb"/"fq_codel"
    int                   priv_size;  // 算法私有数据大小
    unsigned int          static_flags; // 静态标志（不可运行时改变）

    // 核心操作
    int  (*enqueue)(struct sk_buff *, struct Qdisc *, struct sk_buff **);
    struct sk_buff *(*dequeue)(struct Qdisc *);
    struct sk_buff *(*peek)(struct Qdisc *);

    // 生命周期
    int  (*init)(struct Qdisc *, struct nlattr *, struct netlink_ext_ack *);
    void (*reset)(struct Qdisc *);
    void (*destroy)(struct Qdisc *);
    int  (*change)(struct Qdisc *, struct nlattr *, struct netlink_ext_ack *);
    void (*attach)(struct Qdisc *);   // root qdisc 挂载到设备时调用

    // 多队列相关
    int  (*change_tx_queue_len)(struct Qdisc *, unsigned int);
    void (*change_real_num_tx)(struct Qdisc *, unsigned int);

    // 统计输出
    int  (*dump)(struct Qdisc *, struct sk_buff *);
    int  (*dump_stats)(struct Qdisc *, struct gnet_dump *);

    // 共享 block 支持（用于硬件卸载）
    void (*ingress_block_set)(struct Qdisc *, u32);
    void (*egress_block_set)(struct Qdisc *, u32);
    u32  (*ingress_block_get)(struct Qdisc *);
    u32  (*egress_block_get)(struct Qdisc *);

    struct module *owner;
};
```

### 3.3 `struct Qdisc_class_ops` — 有类 qdisc 的 class 操作

文件：`include/net/sch_generic.h`，第 263 行

有类 qdisc（classful qdisc，如 HTB、PRIO）需要实现此接口：

```c
struct Qdisc_class_ops {
    struct netdev_queue *(*select_queue)(...);
    int    (*graft)(...);        // 将子 qdisc 嫁接到 class
    struct Qdisc *(*leaf)(...);  // 获取 class 的叶子 qdisc
    unsigned long (*find)(...);  // 按 classid 查找 class
    int    (*change)(...);       // 创建/修改 class
    int    (*delete)(...);       // 删除 class
    void   (*walk)(...);         // 遍历所有 class

    // 关联过滤链
    struct tcf_block *(*tcf_block)(...);
    unsigned long (*bind_tcf)(...);
    void (*unbind_tcf)(...);
};
```

### 3.4 Qdisc 注册机制

所有 qdisc 通过 `register_qdisc()` 注册到全局链表 `qdisc_base`（`net/sched/sch_api.c`，第 133 行）。内核启动时默认 qdisc 为：

```c
// net/sched/sch_generic.c, 第 37 行
const struct Qdisc_ops *default_qdisc_ops = &pfifo_fast_ops;
```

可通过 `net.core.default_qdisc` sysctl 修改（如改为 `fq_codel`）。

系统初始化时在 `pktsched_init()`（`net/sched/sch_api.c`，第 2496 行）中注册内置 qdisc：

```c
static int __init pktsched_init(void)
{
    register_pernet_subsys(&psched_net_ops);   // 注册 per-netns 操作
    register_qdisc(&pfifo_fast_ops);
    register_qdisc(&pfifo_qdisc_ops);
    register_qdisc(&bfifo_qdisc_ops);
    register_qdisc(&pfifo_head_drop_qdisc_ops);
    register_qdisc(&mq_qdisc_ops);
    register_qdisc(&noqueue_qdisc_ops);
    rtnl_register_many(psched_rtnl_msg_handlers);
    tc_wrapper_init();
    return 0;
}
subsys_initcall(pktsched_init);
```

### 3.5 Root Qdisc vs Leaf Qdisc

```
网络设备 eth0
  |
  +-- TX Queue 0 --> [root qdisc: htb handle 1:]
  |                        |
  |                        +-- class 1:1 (inner)
  |                              |
  |                              +-- class 1:10 (leaf) --> [leaf qdisc: fq_codel]
  |                              |
  |                              +-- class 1:20 (leaf) --> [leaf qdisc: pfifo]
  |
  +-- TX Queue 1 --> [root qdisc: fq_codel]
  |
  +-- RX (ingress) --> [ingress/clsact qdisc]
```

- **Root qdisc**：直接关联到 `netdev_queue->qdisc`，`parent == TC_H_ROOT (0xFFFFFFFF)`
- **Leaf qdisc**：被有类 qdisc 的某个 class 持有，实际存放数据包
- **Inner class**：有类 qdisc 内部的中间节点，不直接持有数据包队列

---

## 4. 主要 Qdisc 算法

### 4.1 pfifo / bfifo — 简单 FIFO

文件：`net/sched/sch_fifo.c`

最简单的队列规则。

- **pfifo**：按**包数**限制队列长度
- **bfifo**：按**字节数**限制队列长度

```c
// pfifo 入队（第 29 行）
static int pfifo_enqueue(struct sk_buff *skb, struct Qdisc *sch,
                         struct sk_buff **to_free)
{
    if (likely(sch->q.qlen < READ_ONCE(sch->limit)))
        return qdisc_enqueue_tail(skb, sch);  // 尾插
    return qdisc_drop(skb, sch, to_free);     // 满了就丢
}
```

**pfifo_fast**（历史默认）：3 个优先级 band，按 IP ToS 字段分 band，高优先级 band 先 dequeue。

### 4.2 TBF（Token Bucket Filter，令牌桶过滤器）

文件：`net/sched/sch_tbf.c`

#### 原理

令牌以恒定速率 R 累积在桶中，桶的深度为 B（burst）。发送一个包需要消耗等量的令牌；若令牌不足，包被延迟（整形）或丢弃（限速）。

```
                  rate R (bytes/s)
                  |
                  v
  +-----------+   令牌累积     +---------+
  | 令牌生成  | ----------->  |  token  |  depth B
  +-----------+               |  bucket |
                              +---------+
                                  |  若 tokens >= pkt_len
                                  v
                          发送数据包 ---> 驱动
                                  |  若 tokens < pkt_len
                                  v
                          延迟发送（watchdog timer）
```

#### 私有数据结构（第 98 行）

```c
struct tbf_sched_data {
    u32  limit;       // 最大 backlog（字节）
    s64  buffer;      // token bucket 深度（ns 单位）
    s64  mtu;         // peak bucket 深度（对应 MTU）
    struct psched_ratecfg rate;   // 持续速率
    struct psched_ratecfg peak;   // 峰值速率（可选）

    s64  tokens;      // 当前 token 数（ns 单位）
    s64  ptokens;     // peak token 数
    s64  t_c;         // 上次检查点时间（ns）
    struct Qdisc *qdisc;          // 内部子 qdisc（默认 bfifo）
    struct qdisc_watchdog watchdog; // 延迟定时器
};
```

#### dequeue 核心逻辑（第 276 行）

```c
static struct sk_buff *tbf_dequeue(struct Qdisc *sch)
{
    skb = q->qdisc->ops->peek(q->qdisc);   // 看队头
    if (skb) {
        now  = ktime_get_ns();
        // 按时间差补充 token，但不超过 buffer 上限
        toks = min_t(s64, now - q->t_c, q->buffer);
        toks += q->tokens;
        if (toks > q->buffer) toks = q->buffer;
        toks -= psched_l2t_ns(&q->rate, len); // 消耗 token

        if (toks >= 0 && ptoks >= 0) {
            // token 充足，出队发送
            q->tokens  = toks;
            q->ptokens = ptoks;
            q->t_c     = now;
            // 从内部 qdisc dequeue...
        } else {
            // token 不足，设置 watchdog 定时器唤醒
            qdisc_watchdog_schedule_ns(&q->watchdog, 唤醒时间);
        }
    }
}
```

**时间单位转换**：内核用纳秒（ns）作为 token 单位，`psched_l2t_ns()` 将字节数转为传输耗时（ns）。

### 4.3 HTB（Hierarchical Token Bucket，层级令牌桶）

文件：`net/sched/sch_htb.c`

HTB 是生产环境最常用的 classful qdisc，实现带宽的层级分配与借用（borrowing）。

#### 核心概念

```
HTB class 树示例：

root qdisc (htb 1:)
    |
    +-- class 1:1  rate=100Mbit ceil=100Mbit
          |
          +-- class 1:10  rate=30Mbit  ceil=80Mbit  (Web 流量)
          |       |
          |       +-- leaf qdisc: fq_codel
          |
          +-- class 1:20  rate=20Mbit  ceil=80Mbit  (DB 流量)
          |       |
          |       +-- leaf qdisc: pfifo
          |
          +-- class 1:30  rate=50Mbit  ceil=100Mbit (其他)
                  |
                  +-- leaf qdisc: fq_codel
```

- **rate**：保证带宽（guaranteed bandwidth），token 满后可以发送
- **ceil**：上限带宽（ceiling），借来的带宽不超过此值
- **借用（borrow）**：当某 class 的 rate token 耗尽，但 ceil token 尚余，可向父 class 借用

#### Class 状态机（第 70 行）

```c
enum htb_cmode {
    HTB_CANT_SEND,   // tokens 和 ctokens 都耗尽，必须等待
    HTB_MAY_BORROW,  // rate tokens 耗尽，但可向父 class 借 ceil tokens
    HTB_CAN_SEND     // rate tokens 充足，可直接发送
};
```

```
状态转换：

HTB_CAN_SEND
    | tokens < 0
    v
HTB_MAY_BORROW  --------+
    | ctokens < 0        | 父 class 有余量
    v                    | 可借
HTB_CANT_SEND           |
    | watchdog timer     |
    | tokens 恢复        |
    +--------------------+
```

#### `struct htb_class` 核心字段（第 94 行）

```c
struct htb_class {
    struct psched_ratecfg rate;    // 保证速率配置
    struct psched_ratecfg ceil;    // 上限速率配置
    s64   buffer, cbuffer;         // token bucket 深度
    s64   tokens, ctokens;         // 当前 token 数（ns）
    s64   t_c;                     // 上次更新时间点

    int   level;                   // 层级（leaf=0，root=最大）
    struct htb_class *parent;      // 父 class

    enum htb_cmode cmode;          // 当前状态
    struct rb_node pq_node;        // 等待队列（红黑树）节点
    struct rb_node node[TC_HTB_NUMPRIO]; // 活跃发送树节点

    union {
        struct { struct Qdisc *q; } leaf;   // 叶节点：持有子 qdisc
        struct { struct htb_prio clprio[]; } inner; // 内部节点
    };
};
```

#### HTB dequeue 算法概要

```
htb_dequeue():
  1. 处理 wait_pq（红黑树）中到期的 class，更新其状态
  2. 在当前 level 的 row（按 prio 排列的红黑树）中选最高优先级的 class
  3. 若 class 是 HTB_CAN_SEND -> 从其 leaf qdisc dequeue 一包
  4. 若 class 是 HTB_MAY_BORROW -> 向上找父 class 借带宽
  5. 对发送的包调用 htb_charge_class() 扣除 tokens/ctokens
  6. 若 tokens 耗尽 -> 将 class 移入 wait_pq 等待 watchdog
```

#### HTB enqueue 分类过程（第 219 行）

```c
static struct htb_class *htb_classify(struct sk_buff *skb, ...)
{
    // 1. 先看 skb->priority 是否直接指定了 classid
    cl = htb_find(skb->priority, sch);

    // 2. 遍历 filter chain，调用 tcf_classify()
    while (tcf && tcf_classify(skb, NULL, tcf, &res, false) >= 0) {
        cl = res.class;
        if (!cl->level) return cl;         // 命中叶节点
        tcf = cl->filter_list;             // 继续内部 filter
    }

    // 3. 未命中，使用 defcls 默认 class
    return htb_find(TC_H_MAKE(sch->handle, q->defcls), sch);
}
```

### 4.4 FQ-CoDel（Fair Queuing + Controlled Delay）

文件：`net/sched/sch_fq_codel.c`

FQ-CoDel 结合了公平排队（Fair Queuing）和 CoDel AQM 算法，是解决 bufferbloat 的主要方案，也是目前 Linux 的推荐默认 qdisc。

#### 两大组件

**FQ（Fair Queuing）**：
- 按 flow（5 元组哈希）将报文分到不同的子队列（最多 1024 个）
- 使用 Deficit Round Robin（DRR）调度各 flow，保证公平性
- 新 flow 优先于旧 flow（new_flows 链表先处理）

**CoDel（Controlled Delay）**：
- 每个 flow 独立运行 CoDel 实例
- 监控包的排队时延（sojourn time）
- 若时延持续超过 target（默认 5ms），开始主动丢包或 ECN 标记
- 丢包频率按 `1/sqrt(count)` 规律控制，避免过激

#### 核心数据结构（第 42 行）

```c
struct fq_codel_flow {
    struct sk_buff  *head, *tail;  // 该 flow 的队列
    struct list_head flowchain;    // 加入 new_flows/old_flows 链表
    int              deficit;      // DRR 赤字计数器
    struct codel_vars cvars;       // CoDel 状态（时延估算等）
};  // 尽量控制在 64 字节内（一个 cache line）

struct fq_codel_sched_data {
    struct fq_codel_flow *flows;   // flow 表（哈希数组）
    u32   *backlogs;               // 每个 flow 的 backlog（字节）
    u32    flows_cnt;              // flow 槽位数，默认 1024
    u32    quantum;                // DRR 每轮配额（= MTU）
    struct codel_params cparams;   // CoDel 参数（target/interval）
    struct list_head new_flows;    // 新建 flow 链表（优先调度）
    struct list_head old_flows;    // 旧 flow 链表
};
```

#### enqueue 流程（第 185 行）

```
fq_codel_enqueue():
  1. 对 skb 做 flow 分类（5 元组哈希 或 外部 classifier）
  2. 将 skb 加入对应 flow 的队尾
  3. 若该 flow 是新建的，加入 new_flows 链表
  4. 若总 qlen 超限或内存超限，调用 fq_codel_drop() 丢弃最胖 flow 的包
```

#### dequeue 流程（第 282 行）

```
fq_codel_dequeue():
  1. 优先从 new_flows 取第一个 flow
  2. 若 flow.deficit <= 0: 给其加 quantum，移到 old_flows，重试
  3. 调用 codel_dequeue()，后者：
       a. 从 flow 的 FIFO 队头取包
       b. 计算该包的排队时延（now - enqueue_time）
       c. 若时延持续 > target: 触发 drop/ECN 标记
  4. 发送成功后 flow.deficit -= pkt_len
```

#### bufferbloat 问题与解决

```
传统 FIFO 队列的 bufferbloat 问题：
  大缓冲区 ---> 队列永远不满 ---> 排队时延极高（秒级）
  ---> TCP 认为网络正常，持续发包 ---> 问题恶化

CoDel 的解决方案：
  监控排队时延（而非队列长度）
  时延超过 target（5ms）且持续超过 interval（100ms）
  ---> 主动丢包/ECN 标记
  ---> TCP 收缩窗口
  ---> 时延降低
```

### 4.5 CAKE（Common Applications Kept Enhanced）

文件：`net/sched/sch_cake.c`

CAKE 是 FQ-CoDel 的进阶版本，在一个 qdisc 中集成了整形（shaping）、公平排队（FQ）和 AQM，减少了配置复杂度。

#### CAKE 核心特性（文件头注释，第 13 行起）

- **整形器（shaper）**：内置 TBF 整形，用 deficit 模式（无需 burst 参数）
- **DiffServ 感知优先级**：支持最多 8 个 tin（类似 HTB class），可按 DSCP/ECN 分流
- **每 tin 独立 FQ**：set-associative 哈希（8路组相联），每个 flow 独立队列
- **Cobalt AQM**：CoDel + Blue 算法的结合，在低带宽场景下参数自动调整

```
CAKE 内部结构：

+--------------------------------------------+
|              CAKE qdisc                     |
|  +---------+ +---------+ +---------+        |
|  | tin 0   | | tin 1   | | tin 2   | ...    |
|  | (高优先)| | (普通)  | | (低优先)|        |
|  |         | |         | |         |        |
|  | flow[0] | | flow[0] | | flow[0] |        |
|  | flow[1] | | flow[1] | | flow[1] |        |
|  | ...     | | ...     | | ...     |        |
|  | Cobalt  | | Cobalt  | | Cobalt  |        |
|  +---------+ +---------+ +---------+        |
|  [整形器: deficit-mode TBF]                 |
+--------------------------------------------+
```

---

## 5. TC 分类器

分类器（classifier/filter）用于将数据包匹配到 qdisc 的某个 class，或触发 action。

### 5.1 `struct tcf_proto` — 过滤器链节点

文件：`include/net/sch_generic.h`，第 423 行

```c
struct tcf_proto {
    struct tcf_proto __rcu *next;    // 链接下一个 filter（优先级递增）
    void __rcu           *root;      // 具体分类器的私有根（如 u32 的 hash table）

    int (*classify)(struct sk_buff *, const struct tcf_proto *,
                    struct tcf_result *);  // 分类函数（热路径）

    __be16  protocol;   // 匹配的 EtherType（ETH_P_ALL 表示所有）
    u32     prio;       // 优先级，数值越小越先匹配
    const struct tcf_proto_ops *ops;  // 操作函数表
    struct tcf_chain *chain;          // 所属 chain
};
```

### 5.2 Filter Chain 与 Block

```
tcf_block (共享 block)
    |
    +-- chain 0 (默认 chain)
    |       |
    |       +-- tcf_proto (prio=100, kind=u32)
    |       |       |-- filter rule 1
    |       |       |-- filter rule 2
    |       |
    |       +-- tcf_proto (prio=200, kind=bpf)
    |               |-- BPF program
    |
    +-- chain 1 (goto chain 1 跳转目标)
            |
            +-- tcf_proto (prio=100, kind=flower)
```

分类器按 prio 从小到大依次尝试，第一个匹配的 `tcf_proto` 返回结果（classid 或 action）。

### 5.3 主要分类器类型

#### u32 分类器（`net/sched/cls_u32.c`）

最通用的分类器，基于任意偏移量的 32bit key/mask 匹配，支持多级哈希表加速。

```c
struct tc_u_knode {          // 单条 u32 规则
    struct tcf_exts  exts;   // 关联的 actions
    struct tcf_result res;   // 分类结果（classid）
    struct tc_u32_sel sel;   // 匹配条件（offset + key/mask 数组）
};
```

典型用法：
```bash
# 匹配目标端口 80 的 TCP，归入 class 1:10
tc filter add dev eth0 protocol ip parent 1: prio 10 u32 \
    match ip dport 80 0xffff flowid 1:10
```

#### flower 分类器（`net/sched/cls_flower.c`）

基于报文字段（5 元组、VLAN、MPLS、CT 状态等）精确匹配，支持硬件卸载（TC offload）。现代 Open vSwitch/SR-IOV 场景广泛使用。

#### BPF 分类器（`net/sched/cls_bpf.c`）

运行 eBPF 程序进行分类，返回值作为 classid 或 action code。

```c
// cls_bpf.c 第 81 行
TC_INDIRECT_SCOPE int cls_bpf_classify(struct sk_buff *skb,
                                       const struct tcf_proto *tp,
                                       struct tcf_result *res)
{
    list_for_each_entry_rcu(prog, &head->plist, link) {
        // 在 ingress 时需要 push/pull mac header
        if (at_ingress) {
            __skb_push(skb, skb->mac_len);
            filter_res = bpf_prog_run_data_pointers(prog->filter, skb);
            __skb_pull(skb, skb->mac_len);
        } else {
            filter_res = bpf_prog_run_data_pointers(prog->filter, skb);
        }

        if (prog->exts_integrated) {
            // direct-action 模式：BPF 返回值直接作为 TC_ACT_*
            ret = cls_bpf_exec_opcode(filter_res);
        } else {
            // 传统模式：BPF 返回 classid
            res->classid = filter_res;
            ret = tcf_exts_exec(skb, &prog->exts, res);
        }
    }
}
```

**direct-action 模式**（`TCA_BPF_FLAG_ACT_DIRECT`）：BPF 程序直接返回 `TC_ACT_OK`/`TC_ACT_SHOT`/`TC_ACT_REDIRECT` 等，无需额外配置 action，是现代 TC BPF 的标准用法。

### 5.4 分类器返回值（`TC_ACT_*`）

```
TC_ACT_OK        (0)  - 继续正常处理
TC_ACT_SHOT      (2)  - 丢弃报文
TC_ACT_STOLEN    (4)  - 报文被接管（如 redirect 后），不再经过后续处理
TC_ACT_QUEUED    (5)  - 报文已入队（如 conntrack 异步处理）
TC_ACT_TRAP      (8)  - 陷入用户空间（TC offload 反馈）
TC_ACT_REDIRECT  (7)  - 重定向到另一设备
TC_ACT_UNSPEC   (-1)  - 使用默认 action（pass 或 drop 取决于上下文）
```

---

## 6. TC Action

Action 是附加在分类器或 filter 链上的可执行操作单元。多个 action 可以串联（pipeline）。

### 6.1 `struct tc_action` 基础结构

```c
struct tc_action {
    const struct tc_action_ops *ops;  // 操作函数表
    __u32  type;                      // action 类型
    struct tcf_tm    tcf_tm;          // 时间戳（lastuse 等）
    struct gnet_stats_basic_sync __percpu *cpu_bstats;
    struct gnet_stats_queue __percpu  *cpu_qstats;
    // ...
};
```

### 6.2 mirred — 重定向与镜像

文件：`net/sched/act_mirred.c`

支持四种操作模式（第 32 行）：

```
TCA_EGRESS_REDIR    - 重定向到另一设备的 egress 队列（原包不再处理）
TCA_EGRESS_MIRROR   - 镜像到另一设备的 egress 队列（原包继续处理）
TCA_INGRESS_REDIR   - 重定向注入到另一设备的 ingress 路径
TCA_INGRESS_MIRROR  - 镜像到另一设备的 ingress 路径
```

典型用法——将所有流量镜像到监控口：
```bash
tc filter add dev eth0 parent ffff: protocol all u32 \
    match u8 0 0 action mirred egress mirror dev eth1
```

重定向用于实现网络虚拟化（如将 veth 流量重定向到 XDP 程序处理的物理口）：
```bash
tc filter add dev veth0 egress bpf da obj prog.o sec tc \
    action mirred egress redirect dev eth0
```

### 6.3 BPF action

文件：`net/sched/act_bpf.c`

将 eBPF 程序作为 action 执行。BPF 程序的返回值映射到 `TC_ACT_*`（第 70 行）：

```c
TC_INDIRECT_SCOPE int tcf_bpf_act(struct sk_buff *skb, ...)
{
    filter_res = bpf_prog_run_data_pointers(filter, skb);
    switch (filter_res) {
    case TC_ACT_PIPE:
    case TC_ACT_OK:
    case TC_ACT_REDIRECT:
        action = filter_res; break;
    case TC_ACT_SHOT:
        action = filter_res;
        qstats_drop_inc(...); break;
    case TC_ACT_UNSPEC:
        action = prog->tcf_action;  // 使用 tc 配置的默认动作
        break;
    default:
        action = TC_ACT_UNSPEC;
    }
}
```

### 6.4 police — 限速丢包

文件：`net/sched/act_police.c`

对超过速率的报文直接丢弃（区别于 TBF 的"延迟发送"）。常用于 ingress 限速：

```bash
tc filter add dev eth0 parent ffff: protocol ip u32 \
    match ip src 10.0.0.0/8          \
    police rate 100mbit burst 200k   \
    drop flowid :1
```

`police` 内部也使用令牌桶算法（支持 rate 和 peakrate），但超限时直接执行 `tcf_action`（通常为 `TC_ACT_SHOT`）而非等待。

### 6.5 其他常用 Action

| Action | 文件 | 功能 |
|--------|------|------|
| `gact` | `act_gact.c` | 通用动作：drop/pass/reclassify |
| `nat` | `act_nat.c` | 简单 SNAT/DNAT（不依赖 conntrack） |
| `pedit` | `act_pedit.c` | 任意修改报文头部字段 |
| `skbedit` | `act_skbedit.c` | 修改 skb 元数据（priority/mark/queue） |
| `vlan` | `act_vlan.c` | VLAN push/pop/modify |
| `tunnel_key` | `act_tunnel_key.c` | 设置隧道 metadata（Geneve/VxLAN） |
| `ct` | `act_ct.c` | Conntrack 集成（流量跟踪/NAT） |
| `sample` | `act_sample.c` | 采样上报到 psample（供 sFlow/IPFIX） |

---

## 7. TC BPF（eBPF 在 TC 中）

### 7.1 TC BPF 与 XDP 的对比

```
+-------------+---------------------------+---------------------------+
|             | XDP                       | TC BPF                    |
+-------------+---------------------------+---------------------------+
| 挂载点      | 驱动/网卡接收最早期        | TC ingress / egress        |
| 可访问数据  | 原始帧（含 L2 头）         | sk_buff（含内核元数据）    |
| skb 操作    | 不可用（无 skb）           | 完整 skb helper 可用       |
| 方向        | 仅 ingress                 | ingress 和 egress 均支持    |
| 丢包性能    | 极高（驱动层）             | 较高（软件层）              |
| 转发功能    | XDP_REDIRECT（有限）        | mirred redirect（完整）     |
| GSO 兼容    | 不支持                     | 支持（可见 GSO skb）        |
| 适用场景    | 极高性能 DDoS 过滤          | 精细化流量策略、容器网络   |
+-------------+---------------------------+---------------------------+
```

### 7.2 `cls_bpf` 工作原理

TC BPF 通过 `cls_bpf`（`net/sched/cls_bpf.c`）挂载到 TC filter chain，支持两种模式：

#### 传统模式（Legacy）
BPF 程序返回 classid（非零为匹配，-1 为使用 filter 默认 classid），然后再执行配置的 action。

#### Direct-Action 模式（da 模式）
BPF 程序直接返回 `TC_ACT_*`，无需额外 action 配置。这是现代用法：

```bash
tc filter add dev eth0 egress bpf da obj my_prog.o sec tc/egress
tc filter add dev eth0 ingress bpf da obj my_prog.o sec tc/ingress
```

BPF 程序的 section 名与挂载方向对应，内核用 `bpf_prog_run_data_pointers()` 执行程序。

### 7.3 TC BPF 能访问的 helper

TC BPF 程序类型为 `BPF_PROG_TYPE_SCHED_CLS`，可用 helper 包括：
- `bpf_skb_load_bytes()` / `bpf_skb_store_bytes()`：读写报文数据
- `bpf_l3_csum_replace()` / `bpf_l4_csum_replace()`：更新校验和
- `bpf_redirect()` / `bpf_redirect_map()`：重定向到接口/map
- `bpf_skb_change_head()` / `bpf_skb_change_tail()`：调整 skb 大小
- `bpf_get_hash_recalc()`：获取/重算 flow hash
- `bpf_skb_vlan_push()` / `bpf_skb_vlan_pop()`：VLAN 操作
- `bpf_sk_lookup_tcp()` 等 socket 查找 helper

### 7.4 clsact qdisc — TC BPF 的最佳挂载点

文件：`net/sched/sch_ingress.c`，第 334 行

`clsact` qdisc 是专门为 TC BPF 设计的特殊 qdisc，同时支持 ingress 和 egress 两个方向：

```c
static struct Qdisc_ops clsact_qdisc_ops = {
    .id    = "clsact",
    .init  = clsact_init,
    // 对应两个 tcf_block：ingress_block 和 egress_block
};
```

挂载方式：
```bash
tc qdisc add dev eth0 clsact
tc filter add dev eth0 ingress bpf da obj prog.o sec ingress
tc filter add dev eth0 egress  bpf da obj prog.o sec egress
```

`clsact` 不实际排队报文（无 enqueue/dequeue），仅用于挂载 filter。ingress 方向在 `__netif_receive_skb_core()` 之前执行，egress 方向在 `__dev_queue_xmit()` 中通过 `sch_handle_egress()` 执行。

---

## 8. Ingress Qdisc

### 8.1 入方向流量控制

Linux 默认的 TC 机制针对出方向（egress）。对于入方向，需要挂载 `ingress` 或 `clsact` qdisc。

```
NIC 接收
    |
    v
网卡驱动 -> napi_gro_receive()
    |
    v
__netif_receive_skb_core()
    |
    +-- tc_run() (若有 ingress/clsact qdisc)
    |       |
    |       +-- 执行 filter chain
    |       |     --> 可 drop / redirect / mark
    |       |
    |       +-- 若 TC_ACT_SHOT: 丢包，不送上层
    |
    +-- 路由/桥接/协议栈
```

### 8.2 `ingress` qdisc

文件：`net/sched/sch_ingress.c`，第 77 行

只支持 ingress 方向，内部用 `mini_Qdisc` 实现（不是完整 Qdisc，避免开销）：

```c
static struct Qdisc_ops ingress_qdisc_ops = {
    .id          = "ingress",
    .static_flags = TCQ_F_INGRESS | TCQ_F_CPUSTATS,
    .init        = ingress_init,
    .destroy     = ingress_destroy,
};
```

```bash
# ingress 限速（结合 police action）
tc qdisc add dev eth0 handle ffff: ingress
tc filter add dev eth0 parent ffff: protocol ip u32 \
    match ip src 0.0.0.0/0 \
    police rate 100mbit burst 1mbit drop
```

### 8.3 与 XDP 的配合

`ingress` qdisc 和 XDP 都能在接收方向处理报文，但层次不同：

```
NIC 硬件
    |
    v
XDP (driver/generic)   <-- 最早期，可直接 DROP/TX/REDIRECT
    |  XDP_PASS
    v
GRO / skb 分配
    |
    v
ingress TC (cls_bpf)   <-- 此时有完整 skb，可做复杂操作
    |
    v
协议栈
```

典型配合模式：
- XDP 做粗粒度快速丢包（DDoS 防护）
- TC ingress 做细粒度策略（容器网络、conntrack、NAT）

---

## 9. 实际应用场景

### 9.1 带宽限速（TBF）

对出口流量限速到 100Mbit/s，允许 200KB 突发：

```bash
# 添加 TBF，rate=100mbit，burst=200kb，latency=50ms
tc qdisc add dev eth0 root tbf rate 100mbit burst 200kb latency 50ms
```

内核侧：`tbf_enqueue()` 将包放入内部 bfifo，`tbf_dequeue()` 检查 token，不足时设置 watchdog timer 延迟发送。

### 9.2 流量整形（HTB）

为不同业务分配不同带宽，允许突发借用：

```bash
# 创建 HTB root qdisc
tc qdisc add dev eth0 root handle 1: htb default 30

# 父 class：总带宽 100Mbit
tc class add dev eth0 parent 1:  classid 1:1  htb rate 100mbit

# Web 业务：保证 30Mbit，最多借到 80Mbit
tc class add dev eth0 parent 1:1 classid 1:10 htb rate 30mbit ceil 80mbit

# DB 业务：保证 20Mbit，最多借到 80Mbit
tc class add dev eth0 parent 1:1 classid 1:20 htb rate 20mbit ceil 80mbit

# 其他流量：保证 50Mbit（default class）
tc class add dev eth0 parent 1:1 classid 1:30 htb rate 50mbit ceil 100mbit

# 为每个 class 添加叶子 qdisc（FQ-CoDel）
tc qdisc add dev eth0 parent 1:10 fq_codel
tc qdisc add dev eth0 parent 1:20 fq_codel

# 添加分类规则：目的端口 80/443 -> Web class
tc filter add dev eth0 parent 1: protocol ip prio 10 u32 \
    match ip dport 80  0xffff flowid 1:10
tc filter add dev eth0 parent 1: protocol ip prio 10 u32 \
    match ip dport 443 0xffff flowid 1:10

# 目的端口 5432 -> DB class
tc filter add dev eth0 parent 1: protocol ip prio 20 u32 \
    match ip dport 5432 0xffff flowid 1:20
```

### 9.3 按 cgroup 限速（net_cls + HTB）

结合 cgroup `net_cls` 子系统，为不同进程组分配带宽：

```bash
# 1. 创建 cgroup 并设置 classid
mkdir /sys/fs/cgroup/net_cls/web_app
echo 0x00010010 > /sys/fs/cgroup/net_cls/web_app/net_cls.classid
# classid 0x00010010 = 1:16（MAJ:MIN，十六进制）

# 2. 将进程加入 cgroup
echo $PID > /sys/fs/cgroup/net_cls/web_app/tasks

# 3. TC 侧：创建对应 class
tc class add dev eth0 parent 1:1 classid 1:16 htb rate 50mbit

# 4. 用 cls_cgroup 分类器匹配（报文携带 skb->priority = cgroup classid）
tc filter add dev eth0 parent 1: protocol ip prio 5 handle 0x10 \
    cgroup flowid 1:16
```

内核中 `net_cls` cgroup 会将 classid 写入 `skb->priority`，HTB 的 `htb_classify()` 直接用 `skb->priority` 匹配（第 232 行），无需遍历 filter。

### 9.4 解决 bufferbloat（FQ-CoDel 替换默认 qdisc）

```bash
# 全局替换默认 qdisc
sysctl -w net.core.default_qdisc=fq_codel

# 或对单个接口设置
tc qdisc replace dev eth0 root fq_codel
```

### 9.5 使用 TC BPF 实现容器网络策略

```bash
# 为容器 veth 接口挂载 clsact
tc qdisc add dev veth0 clsact

# 加载 BPF 程序（egress：出容器流量）
tc filter add dev veth0 egress bpf da obj container_policy.o sec tc

# 加载 BPF 程序（ingress：入容器流量）
tc filter add dev veth0 ingress bpf da obj container_policy.o sec tc/ingress
```

BPF 程序可访问 `__sk_buff` 上下文，读取/修改报文头，查询 BPF map 中的策略，返回 `TC_ACT_OK`/`TC_ACT_SHOT`/`TC_ACT_REDIRECT`。

---

## 10. Netlink 接口

### 10.1 消息类型

TC 通过 rtnetlink 与内核通信，主要消息类型（注册于 `net/sched/sch_api.c` 第 2485 行）：

```
Qdisc 操作：
  RTM_NEWQDISC  -> tc_modify_qdisc()   创建/修改 qdisc
  RTM_DELQDISC  -> tc_get_qdisc()      删除 qdisc（nlmsg_type 判断）
  RTM_GETQDISC  -> tc_get_qdisc()      查询 qdisc

Filter 操作：
  RTM_NEWTFILTER -> tc_ctl_tfilter()
  RTM_DELTFILTER -> tc_ctl_tfilter()
  RTM_GETTFILTER -> tc_dump_tfilter()

Chain 操作：
  RTM_NEWCHAIN   -> tc_ctl_chain()
  RTM_DELCHAIN   -> tc_ctl_chain()
  RTM_GETCHAIN   -> tc_dump_chain()

Action 操作：
  RTM_NEWACTION  -> tc_ctl_action()
  RTM_DELACTION  -> tc_ctl_action()
  RTM_GETACTION  -> tc_dump_action()
```

### 10.2 `tc_modify_qdisc()` 处理流程

文件：`net/sched/sch_api.c`，第 1795 行

```
tc_modify_qdisc()
    |
    +-- nlmsg_parse() 解析 netlink 消息 -> tca[]
    |
    +-- __dev_get_by_index() 查找网络设备
    |
    +-- __tc_modify_qdisc()
          |
          +-- 解析 tcm->tcm_parent 和 tcm->tcm_handle
          |
          +-- 若 RTM_NEWQDISC:
          |     +-- qdisc_lookup_ops() 查找 Qdisc_ops（by name）
          |     +-- qdisc_create() 分配并初始化 qdisc
          |           |-- kzalloc(sizeof(Qdisc) + priv_size)
          |           |-- ops->init(sch, opt, extack)
          |           |-- qdisc_hash_add()
          |
          +-- 若 RTM_DELQDISC:
          |     +-- qdisc_destroy()
          |
          +-- 发送 RTM_NEWQDISC notification 通知其他监听者
```

### 10.3 消息格式（`struct tcmsg`）

```c
struct tcmsg {
    unsigned char tcm_family;   // AF_UNSPEC
    int           tcm_ifindex;  // 网络设备 ifindex
    __u32         tcm_handle;   // qdisc handle（MAJ:MIN 格式）
    __u32         tcm_parent;   // 父 qdisc handle
    __u32         tcm_info;     // filter: prio<<16 | protocol
};
```

Handle 编码：
```
MAJOR:MINOR  (各 16bit，十六进制)

1:0   = root qdisc（只有 major）
1:1   = class 1:1
1:10  = class 1:10
ffff: = ingress qdisc 的特殊 handle（TC_H_INGRESS = 0xFFFFFFF1）
```

### 10.4 Netlink 属性（TCA_*）

```
TCA_KIND     -> qdisc/filter/action 类型名（字符串，如 "htb"）
TCA_OPTIONS  -> 类型相关配置（嵌套 nlattr，由各 ops 解析）
TCA_STATS    -> 统计信息
TCA_STATS2   -> 扩展统计
TCA_FCNT     -> filter 计数
TCA_CHAIN    -> chain 索引
```

---

## 11. `net/sched/` 目录主要文件一览

### 框架层

| 文件 | 功能 |
|------|------|
| `sch_generic.c` | Qdisc 核心框架：`__qdisc_run()`、`sch_direct_xmit()`、noop/noqueue qdisc、watchdog |
| `sch_api.c` | Qdisc 注册/管理 API，rtnetlink 消息处理（`tc_modify_qdisc()` 等） |
| `cls_api.c` | Classifier（filter）注册/管理 API |
| `act_api.c` | Action 注册/管理 API |
| `ematch.c` | 扩展匹配（ematch）框架 |

### Qdisc 实现

| 文件 | 算法 | 特点 |
|------|------|------|
| `sch_fifo.c` | pfifo / bfifo | 最简 FIFO，pfifo_fast（3 band）是历史默认 |
| `sch_tbf.c` | TBF | 令牌桶，出口限速，支持峰值速率 |
| `sch_htb.c` | HTB | 层级令牌桶，生产常用，支持 class 树 |
| `sch_fq_codel.c` | FQ-CoDel | 公平队列 + AQM，解决 bufferbloat，现代推荐 |
| `sch_fq.c` | FQ | Google 的 Fair Queue，面向 TCP Pacing |
| `sch_cake.c` | CAKE | FQ-CoDel 的进阶版，内置整形 |
| `sch_codel.c` | CoDel | 纯 CoDel AQM（无 FQ） |
| `sch_red.c` | RED | Random Early Detection，经典 AQM |
| `sch_sfq.c` | SFQ | Stochastic Fair Queuing |
| `sch_prio.c` | PRIO | 静态优先级调度（3 band），classful |
| `sch_hfsc.c` | HFSC | 层级公平服务曲线，保证时延 |
| `sch_drr.c` | DRR | Deficit Round Robin，classful |
| `sch_ets.c` | ETS | Enhanced Transmission Selection，IEEE 802.1Qaz |
| `sch_netem.c` | netem | 网络仿真（延迟/抖动/丢包/乱序），测试专用 |
| `sch_ingress.c` | ingress/clsact | 入方向 qdisc，TC BPF 主要挂载点 |
| `sch_mq.c` | MQ | 多队列设备的 root qdisc（每 TX queue 一个子 qdisc） |
| `sch_taprio.c` | TAPRIO | 时间感知优先级（IEEE 802.1Qbv），TSN 场景 |
| `sch_blackhole.c` | blackhole | 丢弃所有包（调试用） |
| `bpf_qdisc.c` | BPF qdisc | 用 BPF 程序实现完整 qdisc（实验性） |

### 分类器

| 文件 | 分类器 | 特点 |
|------|--------|------|
| `cls_u32.c` | u32 | 通用 32bit 匹配，多级哈希表 |
| `cls_flower.c` | flower | 字段精确匹配，支持硬件卸载 |
| `cls_bpf.c` | bpf | eBPF 程序分类，direct-action 模式 |
| `cls_cgroup.c` | cgroup | 按 cgroup classid 匹配 |
| `cls_fw.c` | fw | 按 fwmark 匹配 |
| `cls_route.c` | route | 按路由 realm 匹配 |
| `cls_matchall.c` | matchall | 匹配所有报文（统一打 action） |
| `cls_flow.c` | flow | 按多种 key 的哈希分流 |

### Action

| 文件 | Action | 功能 |
|------|--------|------|
| `act_mirred.c` | mirred | 重定向/镜像到其他接口 |
| `act_bpf.c` | bpf | 执行 eBPF 程序 |
| `act_police.c` | police | 速率限制，超限丢弃 |
| `act_gact.c` | gact | 通用动作（drop/pass/reclassify） |
| `act_nat.c` | nat | 简单 NAT（不依赖 conntrack） |
| `act_pedit.c` | pedit | 任意修改报文字节 |
| `act_skbedit.c` | skbedit | 修改 skb 元数据 |
| `act_vlan.c` | vlan | VLAN 操作 |
| `act_ct.c` | ct | Conntrack 集成 |
| `act_tunnel_key.c` | tunnel_key | 隧道 metadata |
| `act_sample.c` | sample | 随机采样上报 |
| `act_mpls.c` | mpls | MPLS 标签操作 |

---

## 12. 调试工具

### 12.1 `tc qdisc show`

查看设备上的所有 qdisc：

```bash
tc qdisc show dev eth0

# 典型输出：
# qdisc htb 1: root refcnt 2 r2q 10 default 0x30 ...
# qdisc fq_codel 10: parent 1:10 ...
# qdisc fq_codel 20: parent 1:20 ...
# qdisc ingress ffff: parent ffff:fff1 ...
```

### 12.2 `tc -s qdisc show`（带统计）

```bash
tc -s qdisc show dev eth0

# 输出包含：
# Sent X bytes Y pkts                 - 已发送
# dropped Z, overlimits W requeues V  - 丢包/超限/重入队
# backlog Bb Pp requeues V            - 当前 backlog
```

关键计数器：
- `dropped`：入队时丢弃（队列满或 police）
- `overlimits`：HTB class 超出 ceil 的次数
- `requeues`：驱动返回 BUSY，报文被重新放回队列
- `backlog`：当前队列中的字节数/包数

### 12.3 `tc -s class show`

查看 HTB class 的带宽使用情况：

```bash
tc -s class show dev eth0

# 输出：
# class htb 1:10 parent 1:1 prio 0 rate 30Mbit ceil 80Mbit burst 1875b cburst 6250b
#  Sent 1234567 bytes, 9876 pkts (dropped 0, overlimits 120)
#  rate 28.5Mbit 2234pps backlog 0b 0p requeues 0
#  lended: 50  borrowed: 120  giants: 0
```

- `lended`：借出给子 class 的次数
- `borrowed`：向父 class 借入的次数

### 12.4 `tc filter show`

查看 filter 规则：

```bash
tc filter show dev eth0 parent 1:
# filter protocol ip pref 10 u32 chain 0
# filter protocol ip pref 10 u32 chain 0 fh 800: ht divisor 1
# filter protocol ip pref 10 u32 chain 0 fh 800::800 order 2048 key ht 800 bkt 0 flowid 1:10 not_in_hw
#   match 00500000/ffff0000 at 20
```

### 12.5 `ss -i`（socket 统计，含 pacing 信息）

```bash
ss -tin dst 10.0.0.1

# 输出中的 tc 相关字段：
# pacing_rate 95Mbps  max_pacing_rate 100Mbps
# sk->sk_pacing_rate 由 sch_fq 使用，实现 TCP pacing
```

### 12.6 `/proc` 和 `sysctl` 接口

```bash
# 查看/修改默认 qdisc
cat /proc/sys/net/core/default_qdisc
sysctl net.core.default_qdisc=fq_codel

# TX 队列长度（影响默认 pfifo/bfifo 的 limit）
cat /sys/class/net/eth0/tx_queue_len
ip link set eth0 txqueuelen 1000
```

### 12.7 tracepoint 调试

内核提供 qdisc 相关 tracepoint（`include/trace/events/qdisc.h`）：

```bash
# 追踪 dequeue 事件
echo 1 > /sys/kernel/debug/tracing/events/qdisc/qdisc_dequeue/enable
cat /sys/kernel/debug/tracing/trace

# 追踪报文路径
echo 1 > /sys/kernel/debug/tracing/events/net/net_dev_queue/enable
```

---

## 13. Qdisc 三层结构深度解析

### 13.1 三层结构全景

TC 子系统的三层结构（qdisc、class、filter）之间的关系是整个框架的核心。

```
+================================================================+
|                     TC 三层结构全景                             |
+================================================================+
|                                                                |
|  Layer 1: Qdisc（排队规则）                                    |
|  +---------------------------------------------------------+   |
|  | struct Qdisc                                           |   |
|  |   enqueue() / dequeue()   核心调度逻辑                  |   |
|  |   ops -> Qdisc_ops        算法操作表                    |   |
|  |   privdata[]              算法私有状态（HTB class 树等） |   |
|  +---------------------------------------------------------+   |
|           |                                                    |
|           | 有类 qdisc（classful）才有 Layer 2                  |
|           v                                                    |
|  Layer 2: Class（流量类别）                                    |
|  +---------------------------------------------------------+   |
|  | 每个 class 由 qdisc 内部管理（如 htb_class）             |   |
|  |   rate / ceil             带宽参数                       |   |
|  |   tokens / ctokens        令牌状态                       |   |
|  |   leaf qdisc              子队列（叶节点 class 专属）     |   |
|  |   filter_list             绑定到 class 上的 filter 链    |   |
|  +---------------------------------------------------------+   |
|           |                                                    |
|           | filter 通过 classid 将报文分配到 class              |
|           v                                                    |
|  Layer 3: Filter/Classifier（分类器）                          |
|  +---------------------------------------------------------+   |
|  | struct tcf_proto                                        |   |
|  |   classify()              分类函数（热路径）              |   |
|  |   prio                    优先级链序                     |   |
|  |   exts -> actions[]       关联的 action 链               |   |
|  +---------------------------------------------------------+   |
|           |                                                    |
|           | action 对匹配包执行操作                             |
|           v                                                    |
|  Actions（动作）                                               |
|  drop / pass / redirect / mirror / mark / pedit / ...         |
+================================================================+
```

### 13.2 `struct tcf_proto_ops` — 分类器操作表

文件：`include/net/sch_generic.h`，第 354 行

```c
struct tcf_proto_ops {
    struct list_head head;        // 全局注册链表
    char    kind[IFNAMSIZ];       // 类型名，如 "u32", "flower"

    // 核心分类（热路径，RCU 保护）
    int  (*classify)(struct sk_buff *, const struct tcf_proto *,
                     struct tcf_result *);

    // 生命周期
    int  (*init)(struct tcf_proto *);
    void (*destroy)(struct tcf_proto *, bool rtnl_held,
                    struct netlink_ext_ack *);

    // 规则管理
    void *(*get)(struct tcf_proto *, u32 handle);
    void  (*put)(struct tcf_proto *, void *f);
    int   (*change)(struct net *, struct sk_buff *, struct tcf_proto *,
                    unsigned long, u32, struct nlattr **, void **,
                    u32, struct netlink_ext_ack *);
    int   (*delete)(struct tcf_proto *, void *, bool *, bool,
                    struct netlink_ext_ack *);
    void  (*walk)(struct tcf_proto *, struct tcf_walker *, bool);

    // 硬件卸载支持
    int   (*reoffload)(struct tcf_proto *, bool add, flow_setup_cb_t *,
                       void *, struct netlink_ext_ack *);
    void  (*hw_add)(struct tcf_proto *, void *type_data);
    void  (*hw_del)(struct tcf_proto *, void *type_data);

    // dump/统计
    int   (*dump)(struct net *, struct tcf_proto *, void *, struct sk_buff *,
                  struct tcmsg *, bool);
    int   (*terse_dump)(struct net *, struct tcf_proto *, void *,
                        struct sk_buff *, struct tcmsg *, bool);
    int   (*dump_stats)(struct net *, struct tcf_proto *, void *,
                        struct sk_buff *, struct tcmsg *, bool);

    struct module *owner;
};
```

### 13.3 tcf_block 与共享 block 机制

`tcf_block` 是 filter chain 的容器，支持多个 qdisc 共享同一套 filter，实现批量卸载到硬件：

```c
// net/sched/cls_api.c 第 559 行
struct tcf_block {
    struct xarray         ports;        // 关联的网络设备（用于广播卸载）
    struct mutex          lock;
    struct list_head      chain_list;   // chain 链表（chain 0 是默认）
    u32                   index;        // block index（0 = 私有，>0 = 共享）
    u32                   classid;      // 绑定的 classid
    refcount_t            refcnt;
    struct net            *net;
    struct Qdisc          *q;
    struct flow_block     flow_block;   // 硬件卸载 callback 列表
    struct list_head      owner_list;   // 持有此 block 的 qdisc 列表
    bool                  keep_dst;     // 保留 dst（用于 tunnel 操作）
    unsigned int          miniq_cnt;    // mini_Qdisc 引用计数
    unsigned int          filtercnt;    // filter 总数
};
```

共享 block 的典型用法（多个网卡共享同一套 offload 规则）：

```bash
# 创建共享 block（block 1）
tc qdisc add dev eth0 ingress_block 1 clsact
tc qdisc add dev eth1 ingress_block 1 clsact

# 向共享 block 添加 flower 规则（自动 offload 到所有关联设备）
tc filter add block 1 ingress protocol ip flower \
    dst_ip 10.0.0.0/8 action drop
```

---

## 14. Qdisc 运行时并发控制

### 14.1 两种并发模型

TC 子系统为不同类型的 qdisc 提供了两套并发控制机制：

```
+---------------------------+    +---------------------------+
|  传统锁模型（默认）         |    |  NOLOCK 模型（TCQ_F_NOLOCK）|
|                           |    |                           |
|  spinlock_t root_lock     |    |  spinlock_t seqlock       |
|  + running flag           |    |  + atomic state bits      |
|                           |    |                           |
|  适用：HTB、TBF、SFQ 等   |    |  适用：FQ、pfifo_fast 等  |
|  enqueue/dequeue 串行化   |    |  允许并发 enqueue          |
+---------------------------+    +---------------------------+
```

### 14.2 传统锁模型的 `qdisc_run_begin/end`

文件：`include/net/sch_generic.h`，第 199 行

```c
static inline bool qdisc_run_begin(struct Qdisc *qdisc)
{
    if (qdisc->flags & TCQ_F_NOLOCK) {
        // NOLOCK 路径：用 seqlock
        if (spin_trylock(&qdisc->seqlock))
            return true;
        // 设置 MISSED 标志，让持锁方退出后重调度
        if (test_and_set_bit(__QDISC_STATE_MISSED, &qdisc->state))
            return false;
        return spin_trylock(&qdisc->seqlock);
    }
    // 传统路径：用 running flag
    if (READ_ONCE(qdisc->running))
        return false;
    WRITE_ONCE(qdisc->running, true);
    return true;
}
```

### 14.3 NOLOCK qdisc 的 MISSED 机制

```
CPU A (正在 dequeue)          CPU B (想要 dequeue)
     |                              |
     | spin_trylock(seqlock) OK     | spin_trylock 失败
     |                              |
     | dequeue/xmit 循环...         | set MISSED bit
     |                              |
     | qdisc_run_end():             |
     |   spin_unlock(seqlock)       |
     |   smp_mb()                   |
     |   if MISSED:                 |
     |     __netif_schedule(q)  <-- | 重新触发 NET_TX_SOFTIRQ
     |                              |
     v                              v
   下次 softirq 继续 dequeue
```

这种机制避免了 CPU B 在 A 持锁时自旋等待，改为异步重调度，减少了锁竞争。

### 14.4 `qdisc_skb_head` 的原子操作

文件：`include/net/sch_generic.h`，第 59 行

```c
struct qdisc_skb_head {
    struct sk_buff  *head;   // 队首
    struct sk_buff  *tail;   // 队尾
    __u32           qlen;    // 当前队列长度（原子更新）
    spinlock_t      lock;    // NOLOCK qdisc 中保护 head/tail
};
```

对于 NOLOCK qdisc，`qlen` 的更新通过 `qdisc_qlen_sum()` 辅助函数聚合 per-CPU 的计数，避免 cache 行竞争。

---

## 15. HFSC 层级公平服务曲线

### 15.1 HFSC 基本概念

文件：`net/sched/sch_hfsc.c`

HFSC（Hierarchical Fair Service Curve）来源于 Carnegie Mellon 大学 1997 年的论文，是理论上最严格的 QoS 算法，能同时保证带宽**和**延迟上界。

HFSC 使用**服务曲线（Service Curve）**描述流量要求：

```
服务量（字节）
     |              /  <-- 实际服务
     |            /
     |          /  <- 服务曲线（最低服务保证）
     |        /
     |   ___/   <- 两段曲线：初始斜率 m1（突发），后续斜率 m2（持续）
     |  /
     | /
     +-------------------------> 时间
            d（初始段持续时间）
```

### 15.2 三种服务曲线

```c
// net/sched/sch_hfsc.c 第 105 行
enum hfsc_class_flags {
    HFSC_RSC = 0x1,  // Real-time Service Curve：实时曲线，保证延迟上界
    HFSC_FSC = 0x2,  // Fair Service Curve：公平曲线，保证带宽公平
    HFSC_USC = 0x4   // Upper-limit Service Curve：上限曲线，限制最大带宽
};
```

| 曲线 | 作用 | 调度器 |
|------|------|--------|
| RSC（实时曲线）| 保证报文的最晚发送时间（deadline）| eligible 树（按 deadline 排序）|
| FSC（公平曲线）| 保证长期带宽分配公平 | virtual time 树（按 vt 排序）|
| USC（上限曲线）| 限制该 class 的最大发送速率 | fit 时间检查 |

### 15.3 核心数据结构

文件：`net/sched/sch_hfsc.c`，第 111 行

```c
struct hfsc_class {
    struct Qdisc_class_common cl_common;  // 通用 class 字段（classid 等）

    // 服务曲线（内部表示，已预计算斜率）
    struct internal_sc cl_rsc;  // 实时服务曲线
    struct internal_sc cl_fsc;  // 公平服务曲线
    struct internal_sc cl_usc;  // 上限服务曲线

    // 运行时曲线状态（随时间推进更新）
    struct runtime_sc cl_deadline;  // 基于 RSC 的 deadline 曲线
    struct runtime_sc cl_eligible;  // 基于 RSC 的 eligible 曲线
    struct runtime_sc cl_virtual;   // 基于 FSC 的虚拟时间曲线
    struct runtime_sc cl_ulimit;    // 基于 USC 的上限曲线

    // 调度状态
    u64  cl_d;      // deadline：必须在此时间前发送
    u64  cl_e;      // eligible time：最早可发送时间
    u64  cl_vt;     // virtual time：累计虚拟时间（用于公平调度）
    u64  cl_f;      // fit time：考虑 USC 后的最早允许发送时间

    // 红黑树节点
    struct rb_node el_node;   // 在 eligible 树中的位置（按 cl_e 排序）
    struct rb_root vt_tree;   // 本 class 的活跃子 class（按 cl_vt 排序）
    struct rb_node vt_node;   // 在父 class vt_tree 中的位置
    struct rb_root cf_tree;   // 活跃子 class（按 cl_f 排序，USC 调度用）
    struct rb_node cf_node;   // 在父 class cf_tree 中的位置

    struct Qdisc        *qdisc;      // 叶节点的子 qdisc
    struct hfsc_class   *cl_parent;  // 父 class
    struct list_head    siblings;    // 兄弟 class 链表
    struct list_head    children;    // 子 class 链表

    u64  cl_total;   // 已发送总字节数
    u64  cl_cumul;   // 实时配额已完成的累计字节
    u8   cl_flags;   // 哪些曲线有效
    u32  cl_nactive; // 活跃子 class 数量
};
```

### 15.4 HFSC 调度逻辑

```
hfsc_dequeue():
  1. 实时调度（RSC）：
     a. 扫描 eligible 树（按 cl_e 排序），找 cl_e <= now 的 class
     b. 在满足 eligible 条件的 class 中，选 cl_d（deadline）最小的
     c. 发送该包，更新 cl_d、cl_e（推进 eligible/deadline 曲线）

  2. 公平调度（FSC）：
     a. 扫描 vt_tree，选 cl_vt 最小的 class（虚拟时间最落后的优先）
     b. 检查 USC：若 cl_f > now，跳过（避免超过上限）
     c. 发送该包，更新 cl_vt（推进虚拟时间曲线）

  3. 优先级：RSC（实时）> FSC（公平）
```

### 15.5 内部服务曲线的数学表示

```c
// net/sched/sch_hfsc.c 第 84 行
struct internal_sc {
    u64 sm1;   // scaled slope of segment 1（初始斜率，对应突发速率）
    u64 ism1;  // scaled inverse-slope of segment 1（斜率倒数，用于 x->y 转换）
    u64 dx;    // x-projection of segment 1（初始段时间长度）
    u64 dy;    // y-projection of segment 1（初始段服务量）
    u64 sm2;   // scaled slope of segment 2（持续斜率，对应稳定速率）
    u64 ism2;  // scaled inverse-slope of segment 2
};
```

坐标系：x 轴为时钟计数（时间），y 轴为服务字节数。通过 `sm1`/`sm2` 可以在给定时间内计算出应获得的服务量，反之亦然。斜率单位经过缩放（避免 32 位溢出）。

### 15.6 HFSC 配置示例

```bash
# 创建 HFSC root qdisc
tc qdisc add dev eth0 root handle 1: hfsc default 10

# 根 class：总链路 100Mbit
tc class add dev eth0 parent 1: classid 1:1 hfsc sc rate 100mbit ul rate 100mbit

# VoIP 类：保证 1Mbit，同时保证 10ms 延迟上界（m1=10mbit d=5ms m2=1mbit）
tc class add dev eth0 parent 1:1 classid 1:10 hfsc \
    rt m1 10mbit d 5ms m2 1mbit   \
    ls m1 10mbit d 5ms m2 1mbit   \
    ul rate 10mbit

# 普通流量：公平分配剩余带宽
tc class add dev eth0 parent 1:1 classid 1:20 hfsc \
    ls m2 99mbit ul rate 100mbit
```

---

## 16. FQ：面向 TCP Pacing 的公平队列

### 16.1 FQ 的设计目标

文件：`net/sched/sch_fq.c`

FQ（Fair Queue）是 Google 设计的 qdisc，主要目标是支持 **TCP Pacing**——让 TCP 根据 BBR/CUBIC 的估算发送速率，精确控制包的发送时机，而非突发一批包。

```
传统发包模式（burst）：
TCP cwnd = 100 pkts
  [XXXXXXXXXXXXXXXXXXXXXXXXXXXX...] 一次性发送
  驱动队列瞬间堆满 --> 排队时延增加 --> RTT 抖动 --> 拥塞估算失准

FQ + TCP Pacing：
TCP sk_pacing_rate = 50Mbps
  [X...X...X...X...] 每包间隔精确控制
  队列始终平稳 --> RTT 稳定 --> 更准确的拥塞控制
```

### 16.2 核心数据结构

文件：`net/sched/sch_fq.c`，第 69 行

```c
struct fq_flow {
    struct rb_root  t_root;     // 按 time_next_packet 排序的 rbtree（用于限速）
    struct sk_buff  *head;      // flow 队列头（无限速时用链表，快速路径）
    union {
        struct sk_buff *tail;   // flow 队列尾
        unsigned long   age;    // flow 清空时的时间戳（用于 GC）
    };
    union {
        struct rb_node fq_node; // 在 fq_root 哈希树中的节点
        u64 stat_fastpath_packets; // 仅 internal flow 使用
    };
    struct sock *sk;            // 关联的 socket（可能为 NULL）
    u32  socket_hash;           // sk_hash 快照（检测 socket 重用）
    int  qlen;                  // 该 flow 的包数
    int  credit;                // DRR 赤字（字节）
    int  band;                  // 所属 band（0=高优先级，2=低优先级）
    struct fq_flow *next;       // 在 band_flows 链表中的下一个
    struct rb_node rate_node;   // 在 delayed 红黑树中的节点
    u64  time_next_packet;      // 下一个包的最早允许发送时间（ns）
};
```

### 16.3 三 Band 优先级

FQ 内部分为三个 band，优先级递减：

```c
// net/sched/sch_fq.c 第 109 行
#define FQ_BANDS 3

struct fq_perband_flows {
    struct fq_flow_head new_flows;  // 新建 flow（优先调度）
    struct fq_flow_head old_flows;  // 旧 flow（DRR 调度）
    int   credit;                   // band 的 DRR 赤字
    int   quantum;                  // band 的每轮配额
    // Band 0: quantum=576KB（高优先级，用于控制包）
    // Band 1: quantum=192KB（普通流量）
    // Band 2: quantum=64KB（低优先级，批量传输）
};
```

按 `skb->priority` 将报文分配到 band，可用 `prio2band` 映射表自定义。

### 16.4 TCP Pacing 集成

```c
// net/sched/sch_fq.c 第 352 行
static struct fq_flow *fq_classify(struct Qdisc *sch, struct sk_buff *skb,
                                   struct fq_sched_data *q)
{
    struct sock *sk = skb->sk;
    // ...
    // 读取 socket 的 pacing rate
    if (sk && sk->sk_pacing_status != SK_PACING_NONE) {
        // 将 sk->sk_pacing_rate 写入 flow->time_next_packet
        // 后续 dequeue 时检查时间，若未到则放入 delayed 红黑树
    }
}
```

发包时序控制：

```
fq_dequeue():
  1. 检查 delayed 红黑树中是否有到期的 flow（time_next_packet <= now）
     -> 将到期 flow 移回 old_flows
  2. 按 band 优先级取包：
     band 0 new_flows -> band 0 old_flows -> band 1 -> band 2
  3. 若 flow 有 pacing rate 限制：
     time_next_packet = now + pkt_len / sk_pacing_rate
     若 time_next_packet > now + q->offload_horizon：
       -> 放入 delayed 红黑树，设置 watchdog 定时器
```

### 16.5 Fast Path（内部 flow）

```c
// net/sched/sch_fq.c 第 137 行
struct fq_sched_data {
    // ...
    struct fq_flow internal;  // 快速路径队列（非 TCP 流量或无限速流量）
    // ...
};
```

对于无 socket（如 ARP、ICMP）或无 pacing 需求的报文，直接使用 `q->internal` flow，避免哈希查找开销。

---

## 17. TC filter 框架深度解析

### 17.1 filter 的完整生命周期

```
用户空间 tc filter add ...
    |
    v
RTM_NEWTFILTER -> tc_ctl_tfilter() [cls_api.c]
    |
    +-- 查找或创建 tcf_chain（by chain_index）
    |
    +-- 查找或创建 tcf_proto（by kind + prio + protocol）
    |       |
    |       +-- tp_ops->init(tp)       初始化分类器实例
    |
    +-- tp_ops->change(...)            添加/修改具体规则
    |       |
    |       +-- 分配规则私有结构
    |       +-- 解析 nlattr 配置
    |       +-- 若硬件卸载：
    |             tp_ops->reoffload() -> ndo_setup_tc()
    |
    +-- tcf_chain_tp_insert_unique()   原子插入到 chain 链表
    |
    +-- 广播 RTM_NEWTFILTER 事件
```

### 17.2 分类器的 RCU 更新机制

filter chain 的热路径更新需要无锁化：

```
                读路径（软中断）           写路径（用户态/RTNL）
                     |                          |
      rcu_read_lock()                    rtnl_lock()
                     |                          |
      tcf = rcu_dereference(tp->root)    old_root = tp->root
                     |                          |
      tp->classify(skb, tp, res)         new_root = alloc_new_root()
                     |                          |
      rcu_read_unlock()                  rcu_assign_pointer(tp->root,
                                                             new_root)
                                         rtnl_unlock()
                                                |
                                         call_rcu(old_root_rcu_free)
```

写路径持有 RTNL 锁，读路径只需 RCU 读锁（实际上已在 softirq/BH 中隐含），两者不互斥。

### 17.3 `tcf_exts` — action 链

每个 filter 规则关联一组 action（通过 `tcf_exts`）：

```c
// include/net/pkt_cls.h
struct tcf_exts {
    __u32   type;         // TCA_OLD_COMPAT 或 新式（TCA_KIND）
    int     nr_actions;   // action 数量
    struct tc_action **actions;  // action 数组（支持多个串联）
    struct net *net;
};
```

执行过程：

```c
// net/sched/cls_api.c
static int tcf_exts_exec(struct sk_buff *skb, struct tcf_exts *exts,
                         struct tcf_result *res)
{
    // 遍历 action 数组，依次执行
    for (i = 0; i < exts->nr_actions; i++) {
        int ret = tc_act(skb, exts->actions[i], res);
        // 若 ret != TC_ACT_PIPE，立即返回（不继续后续 action）
        if (ret != TC_ACT_PIPE)
            return ret;
    }
    return TC_ACT_OK;
}
```

`TC_ACT_PIPE` 是 action pipeline 专用返回值，表示继续执行下一个 action。

### 17.4 跳转（goto chain）机制

filter 规则可以通过 `goto chain N` action 跳转到另一条 chain，实现有状态的多级匹配：

```bash
# chain 0 按源 IP 前缀匹配，跳转到 chain 1 做端口匹配
tc filter add dev eth0 ingress chain 0 protocol ip flower \
    src_ip 10.0.0.0/8 action goto chain 1

# chain 1 按端口决定最终 action
tc filter add dev eth0 ingress chain 1 protocol ip flower \
    ip_proto tcp dst_port 80 action drop
```

内核实现：

```c
// tcf_result.goto_tp 指向目标 chain 的 tcf_proto
if (ret == TC_ACT_GOTO_CHAIN) {
    tcf = res.goto_tp;          // 切换到目标 chain
    goto reclassify;            // 重新分类
}
```

---

## 18. flower 分类器与硬件卸载

### 18.1 flower 的 flow key 结构

文件：`net/sched/cls_flower.c`，第 54 行

flower 支持的匹配字段极为丰富，所有字段打包在 `fl_flow_key` 中：

```c
struct fl_flow_key {
    struct flow_dissector_key_meta       meta;       // 接收接口、CPU 等
    struct flow_dissector_key_control    control;    // IPv4/IPv6 控制字段
    struct flow_dissector_key_basic      basic;      // EtherType、IP proto
    struct flow_dissector_key_eth_addrs  eth;        // 源/目的 MAC
    struct flow_dissector_key_vlan       vlan;       // VLAN ID/prio
    struct flow_dissector_key_vlan       cvlan;      // QinQ 内层 VLAN
    union {
        struct flow_dissector_key_ipv4_addrs ipv4;   // IPv4 src/dst
        struct flow_dissector_key_ipv6_addrs ipv6;   // IPv6 src/dst
    };
    struct flow_dissector_key_ports      tp;         // TCP/UDP 端口
    struct flow_dissector_key_icmp       icmp;       // ICMP type/code
    struct flow_dissector_key_arp        arp;        // ARP 字段
    struct flow_dissector_key_mpls       mpls;       // MPLS 标签
    struct flow_dissector_key_tcp        tcp;        // TCP flags
    struct flow_dissector_key_ip         ip;         // DSCP/ECN
    struct flow_dissector_key_ct         ct;         // Conntrack 状态/zone
    struct flow_dissector_key_keyid      enc_key_id; // 隧道 key
    // ... 隧道封装的内层字段（enc_ipv4/enc_ipv6/enc_tp）
    // ... L2TPv3、IPSec、PPPoE、CFM 等
} __aligned(BITS_PER_LONG / 8);
```

### 18.2 flower 的匹配算法

flower 使用 **rhashtable**（resizable hash table）加速匹配：

```
flower 匹配流程：

1. flow_dissector 解析报文，填充 fl_flow_key
   （仅解析 mask 中非零的字段，避免全量解析）

2. 用 (key & mask) 作为哈希 key，查找 rhashtable
   （O(1) 平均复杂度，支持最多数百万条规则）

3. 匹配成功 -> 执行关联的 actions

mask 的作用：
  mask 字段指定哪些 key 参与匹配（0 = 忽略该字段）
  例：只匹配 dst_ip，src_ip 的 mask = 0，不参与哈希
```

多个 mask 对应多张哈希表（`fl_flow_mask` 链表），每个 mask 一张表，查找时遍历所有 mask 表。

### 18.3 flower 的硬件卸载流程

文件：`net/sched/cls_flower.c`，第 463 行

```c
static int fl_hw_replace_filter(struct tcf_proto *tp,
                                struct cls_fl_filter *f, ...)
{
    struct flow_cls_offload cls_flower = {};

    cls_flower.command    = FLOW_CLS_REPLACE;
    cls_flower.cookie     = (unsigned long)f;  // 用于后续统计/删除
    cls_flower.rule       = flow_rule_alloc();
    cls_flower.classid    = f->res.classid;

    // 将 tcf_exts 中的 actions 转换为 flow_action
    err = tc_setup_flow_action(&cls_flower.rule->action, &f->exts);

    // 调用 block 上注册的所有 offload callback
    return tc_setup_cb_add(block, tp, TC_SETUP_CLSFLOWER,
                           &cls_flower, skip_sw, ...);
}
```

`flow_cls_offload` 是内核传递给驱动的卸载描述符，包含：
- `rule`：匹配条件（`flow_rule` 格式）
- `action`：要执行的 action 链（`flow_action` 格式）
- `command`：`REPLACE`/`DESTROY`/`STATS`/`TMPLT_CREATE`

---

## 19. TC 硬件卸载机制（TC Offload）

### 19.1 整体架构

TC offload 允许将 filter 规则下沉到网卡硬件（SmartNIC、ASIC）执行，绕过软件 TC 处理，大幅提升性能：

```
软件 TC（无卸载）：
  NIC RX -> 内核 TC filter（软件）-> action -> 协议栈
  吞吐量：受 CPU 限制，数十万 pps

硬件 TC offload：
  NIC RX -> 网卡 ASIC（硬件 filter）-> action（drop/redirect）
  吞吐量：线速（数十亿 pps），不占 CPU
```

### 19.2 `ndo_setup_tc` 接口

文件：`include/linux/netdevice.h`，第 1516 行

```c
// netdev_ops 中的 TC 卸载入口
int (*ndo_setup_tc)(struct net_device *dev,
                    enum tc_setup_type type,
                    void *type_data);
```

`tc_setup_type` 枚举（`include/linux/netdevice.h`，第 947 行）：

```c
enum tc_setup_type {
    TC_QUERY_CAPS,           // 查询硬件 TC 能力
    TC_SETUP_QDISC_MQPRIO,   // 卸载 MQPRIO qdisc
    TC_SETUP_CLSU32,         // 卸载 u32 filter
    TC_SETUP_CLSFLOWER,      // 卸载 flower filter（最常用）
    TC_SETUP_CLSMATCHALL,    // 卸载 matchall filter
    TC_SETUP_CLSBPF,         // 卸载 BPF classifier
    TC_SETUP_BLOCK,          // 绑定/解绑 block
    TC_SETUP_QDISC_CBS,      // 卸载 CBS（Credit Based Shaper）
    TC_SETUP_QDISC_RED,      // 卸载 RED AQM
    TC_SETUP_QDISC_PRIO,     // 卸载 PRIO qdisc
    TC_SETUP_QDISC_MQ,       // 卸载 MQ qdisc
    TC_SETUP_QDISC_ETF,      // 卸载 ETF（时间精确发送）
    TC_SETUP_ROOT_QDISC,     // 设置 root qdisc
    TC_SETUP_QDISC_GRED,     // 卸载 GRED
    TC_SETUP_QDISC_TAPRIO,   // 卸载 TAPRIO（TSN 时间感知）
    TC_SETUP_FT,             // Flow Table（合并 action pipeline）
    TC_SETUP_QDISC_ETS,      // 卸载 ETS
    TC_SETUP_QDISC_TBF,      // 卸载 TBF 限速
    TC_SETUP_QDISC_FIFO,     // 卸载 FIFO
    TC_SETUP_QDISC_HTB,      // 卸载 HTB
    TC_SETUP_ACT,            // 卸载独立 action
};
```

### 19.3 `flow_cls_offload` — 卸载描述符

文件：`include/net/flow_offload.h`，第 694 行

```c
struct flow_cls_offload {
    struct flow_cls_common_offload common;   // 公共字段
    enum flow_cls_command  command;          // REPLACE/DESTROY/STATS
    bool                   use_act_stats;   // 是否用 action 统计
    unsigned long          cookie;          // filter 唯一标识（驱动用）
    struct flow_rule       *rule;           // 匹配 + action 规则
    struct flow_stats       stats;          // 统计数据（STATS 命令用）
    u32                    classid;         // 目标 classid
};
```

### 19.4 卸载的软硬件协同

当 filter 同时在软件和硬件执行时（`skip_sw` 未设置），需要防止报文被处理两次：

```
报文经过硬件 TC filter：
  硬件 drop -> 报文不到达驱动 -> 软件 TC 不会看到 -> OK

  硬件 pass -> 报文送驱动 -> skb 带有 offload 标记
    |
    +-- skb->offload_fwd_mark 或 skb->tc_skip_classify 被置位
    |
    +-- 软件 TC 检查标记，跳过已处理的规则

skip_sw 模式：
  仅在硬件执行，软件不执行（高性能模式）
  若硬件不支持某规则，add 返回 -ENOTSUPP

skip_hw 模式：
  仅在软件执行，不尝试卸载（调试/兼容模式）
```

### 19.5 flower 的统计同步

硬件 counter 需要定期同步回软件：

```c
// net/sched/cls_flower.c 第 512 行
static void fl_hw_update_stats(struct tcf_proto *tp, struct cls_fl_filter *f,
                               bool rtnl_held)
{
    struct flow_cls_offload cls_flower = {};
    cls_flower.command = FLOW_CLS_STATS;
    cls_flower.cookie  = (unsigned long)f;

    // 调用驱动的 ndo_setup_tc 获取硬件统计
    tc_setup_cb_call(block, TC_SETUP_CLSFLOWER, &cls_flower, false, ...);

    // 合并到软件计数
    tcf_exts_stats_update(&f->exts, cls_flower.stats.bytes,
                          cls_flower.stats.pkts, ...);
}
```

---

## 20. TC Action 深度解析

### 20.1 action 的生命周期与引用计数

action 支持在多个 filter 间共享（`TCA_ACT_FLAGS_BIND`），通过引用计数管理生命周期：

```
action 创建与共享：

filter A --bind--> [action #1: drop]
filter B --bind--> [action #1: drop]   <-- 同一个 action 实例
filter C --bind--> [action #2: mirred dev eth1]

action 索引表（per-netns）：
  index 1 -> refcnt=2 (A, B)
  index 2 -> refcnt=1 (C)

当 filter A 删除时：
  action #1 refcnt=1 -> 继续存在（filter B 仍在用）

当 filter B 也删除时：
  action #1 refcnt=0 -> 销毁
```

### 20.2 `mirred` action 的递归防护

文件：`net/sched/act_mirred.c`，第 420 行

mirred 将报文重定向到另一设备时，目标设备可能也有 TC，形成环路。内核用 per-CPU 的嵌套计数防护：

```c
TC_INDIRECT_SCOPE int tcf_mirred_act(struct sk_buff *skb, ...)
{
#ifdef CONFIG_PREEMPT_RT
    xmit = &current->net_xmit;
#else
    xmit = this_cpu_ptr(&softnet_data.xmit);
#endif

    // 检查嵌套深度（MIRRED_NEST_LIMIT = 4）
    if (unlikely(xmit->sched_mirred_nest >= MIRRED_NEST_LIMIT)) {
        net_warn_ratelimited("Packet exceeded mirred recursion limit...");
        return TC_ACT_SHOT;
    }

    // 记录当前设备，防止同一设备的自环
    for (i = 0; i < xmit->sched_mirred_nest; i++) {
        if (xmit->sched_mirred_dev[i] != dev)
            continue;
        pr_notice_once("tc mirred: loop on device %s\n", netdev_name(dev));
        return retval;
    }

    xmit->sched_mirred_dev[xmit->sched_mirred_nest++] = dev;
    // ... 执行重定向 ...
    xmit->sched_mirred_nest--;
}
```

### 20.3 `police` action 的令牌桶实现

文件：`net/sched/act_police.c`，第 246 行

```c
TC_INDIRECT_SCOPE int tcf_police_act(struct sk_buff *skb, ...)
{
    struct tcf_police_params *p = rcu_dereference_bh(police->params);

    now = ktime_get_ns();
    spin_lock_bh(&police->tcfp_lock);

    // 按时间差补充令牌
    toks = min_t(s64, now - police->tcfp_t_c, p->tcfp_burst);
    toks += police->tcfp_toks;
    if (toks > p->tcfp_burst)
        toks = p->tcfp_burst;

    // 消耗令牌（速率 × 包大小）
    toks -= (s64)psched_l2t_ns(&p->rate, qdisc_pkt_len(skb));

    if (toks >= 0) {
        // 令牌充足：允许通过，返回 p->tcfp_result（通常 TC_ACT_OK）
        police->tcfp_toks = toks;
        police->tcfp_t_c  = now;
        spin_unlock_bh(&police->tcfp_lock);
        return p->tcfp_result;
    }

    spin_unlock_bh(&police->tcfp_lock);

inc_overlimits:
    // 令牌不足：超限，返回 p->action（通常 TC_ACT_SHOT）
    qstats_overlimit_inc(this_cpu_ptr(police->common.cpu_qstats));
    return p->action;
}
```

与 TBF 的区别：police 不等待令牌恢复，超限即丢弃（policing），适用于 ingress 限速。

### 20.4 `ct` action — Conntrack 集成

文件：`net/sched/act_ct.c`

`ct` action 将报文通过 nf_conntrack 进行连接跟踪，支持 NAT，并将 CT 状态写入 `skb->_nfct`，供后续 flower 分类器的 `ct_state` 字段匹配：

```bash
# 典型 OVS/Cilium 用法：先做 CT，再按 CT 状态分流
tc filter add dev eth0 ingress chain 0 flower \
    ct_state -trk action ct table 0

tc filter add dev eth0 ingress chain 0 flower \
    ct_state +trk+new action drop

tc filter add dev eth0 ingress chain 0 flower \
    ct_state +trk+est action mirred egress redirect dev veth0
```

### 20.5 `skbedit` action

文件：`net/sched/act_skbedit.c`

修改 skb 元数据而不改变报文内容，常用操作：

| 参数 | 含义 | 用途 |
|------|------|------|
| `priority PRIO` | 设置 `skb->priority` | 影响 HTB 分类、ToS 标记 |
| `mark MARK` | 设置 `skb->mark` | 供 iptables/nftables 匹配 |
| `queue_mapping QID` | 设置目标 TX 队列 | 精确控制多队列调度 |
| `ptype host/otherhost` | 修改 `skb->pkt_type` | 改变报文接收类型 |
| `inheritdsfield` | 将 IP DSCP 复制到 `skb->priority` | 配合 DSCP 分类 |

---

## 21. eBPF TC：cls_bpf 与 direct-action 模式

### 21.1 BPF 程序挂载到 TC 的完整流程

```
用户空间：
  bpf_prog_load(BPF_PROG_TYPE_SCHED_CLS, ...) -> fd

  tc filter add dev eth0 ingress bpf da obj prog.o sec tc
    |
    v
  RTM_NEWTFILTER -> tc_ctl_tfilter()
    |
    +-- cls_bpf_init()
    |
    +-- cls_bpf_change():
          |
          +-- bpf_prog_get_type_dev(fd, BPF_PROG_TYPE_SCHED_CLS)
          |
          +-- 若 da 模式：prog->exts_integrated = true
          |
          +-- RCU 更新 cls_bpf_head->plist
```

### 21.2 cls_bpf 执行路径（direct-action 模式）

文件：`net/sched/cls_bpf.c`，第 81 行

```c
TC_INDIRECT_SCOPE int cls_bpf_classify(struct sk_buff *skb,
                                       const struct tcf_proto *tp,
                                       struct tcf_result *res)
{
    struct cls_bpf_head *head = rcu_dereference_bh(tp->root);

    list_for_each_entry_rcu(prog, &head->plist, link) {
        if (tc_skip_sw(prog->gen_flags))
            continue;  // 仅 offload，跳过软件执行

        qdisc_skb_cb(skb)->pkt_len = skb->len;

        // 调整 mac header（ingress 场景）
        if (at_ingress) {
            __skb_push(skb, skb->mac_len);
            bpf_compute_data_pointers(skb);
            filter_res = bpf_prog_run(prog->filter, skb);
            __skb_pull(skb, skb->mac_len);
        } else {
            bpf_compute_data_pointers(skb);
            filter_res = bpf_prog_run(prog->filter, skb);
        }

        if (prog->exts_integrated) {
            // direct-action：BPF 返回值 == TC_ACT_*
            res->class   = 0;
            res->classid = TC_H_MAJ(sch->handle);

            ret = cls_bpf_exec_opcode(filter_res);
            if (ret == TC_ACT_UNSPEC)
                continue;  // 继续尝试下一个 BPF 程序
            break;
        } else {
            // legacy：BPF 返回值 == classid
            if (filter_res == 0)
                continue;  // miss
            if (filter_res != -1)
                res->classid = filter_res;
            ret = tcf_exts_exec(skb, &prog->exts, res);
            if (ret == TC_ACT_UNSPEC)
                continue;
            break;
        }
    }
    return ret;
}
```

### 21.3 BPF 程序的 __sk_buff 上下文

TC BPF 程序通过 `struct __sk_buff *skb` 访问报文元数据，这是内核 `struct sk_buff` 的用户态视图（ABI 稳定）：

```c
// 常用字段（include/uapi/linux/bpf.h）
struct __sk_buff {
    __u32 len;          // 报文总长度
    __u32 pkt_type;     // PACKET_HOST/BROADCAST/MULTICAST 等
    __u32 mark;         // skb->mark（可读写）
    __u32 queue_mapping;// TX 队列（可读写）
    __u32 protocol;     // EtherType（网络字节序）
    __u32 vlan_present; // 是否携带 VLAN
    __u32 vlan_tci;     // VLAN TCI
    __u32 vlan_proto;   // VLAN EtherType
    __u32 priority;     // skb->priority（可读写，影响 HTB 分类）
    __u32 ingress_ifindex; // 入接口 ifindex
    __u32 ifindex;      // 当前接口 ifindex
    __u32 tc_index;     // TC 索引（用于 DSCP 映射）
    __u32 cb[5];        // 应用私有控制块
    __u32 hash;         // flow hash
    __u32 tc_classid;   // TC classid（可写，用于传统模式）
    // ... 数据指针（data/data_end/data_meta）
    __u32 napi_id;      // NAPI ID（可用于 SO_INCOMING_NAPI_ID）
    __u32 family;       // 地址族
    __u32 remote_ip4;   // 远端 IPv4（socket 信息）
    __u32 local_ip4;    // 本端 IPv4
    // ...
};
```

### 21.4 TC BPF 重定向机制

TC BPF 支持通过 helper 函数将报文重定向到另一接口，无需经过完整的协议栈：

```c
// BPF 程序中的重定向
SEC("tc/egress")
int redirect_prog(struct __sk_buff *skb)
{
    // 方法1：直接重定向到指定 ifindex
    return bpf_redirect(TARGET_IFINDEX, 0);

    // 方法2：通过 map（devmap/cpumap）重定向
    return bpf_redirect_map(&tx_port_map, skb->ifindex, 0);
}
```

`bpf_redirect()` 与 `mirred redirect` 的区别：
- `bpf_redirect()`：在 BPF 程序中直接触发，不经过 mirred action 链
- `mirred redirect`：通过 action 框架处理，开销略高但配置更灵活
- 两者底层都调用 `skb_do_redirect()`，最终效果相同

---

## 22. TCX：多程序 TC BPF 框架

### 22.1 TCX 的背景与设计

传统 `cls_bpf` 每次只能挂载一个 BPF 程序（通过 filter prio 串联）。内核 6.6 引入 **TCX（TC eXtension）**，支持多个 BPF 程序形成 **mprog chain**，类似 XDP 的 `BPF_LINK` 机制，提供更结构化的程序管理。

文件：`include/net/tcx.h`

```c
// TCX 入口结构
struct tcx_entry {
    struct mini_Qdisc     *miniq;    // 关联的 mini_Qdisc（传统 TC filter 用）
    struct bpf_mprog_bundle bundle;  // multi-prog bundle
    bool                  miniq_active; // mini_Qdisc 是否活跃
    struct rcu_head       rcu;
};
```

### 22.2 TCX 与传统 cls_bpf 的共存

```
dev->tcx_ingress
    |
    v
bpf_mprog_entry (TCX 程序链)
    |
    +-- TCX BPF prog 1 (BPF_LINK 挂载)
    |
    +-- TCX BPF prog 2 (BPF_LINK 挂载)
    |
    +-- tcx_entry->miniq（若有传统 cls_bpf/flower filter）
          |
          +-- tcf_proto (cls_bpf, prio=100)
          +-- tcf_proto (cls_flower, prio=200)
```

执行顺序：TCX mprog chain 先执行，然后传统 TC filter chain（通过 `tc_run()`）。

### 22.3 `sch_handle_ingress` 的执行逻辑

文件：`net/core/dev.c`，第 4437 行

```c
sch_handle_ingress(struct sk_buff *skb, ...)
{
    struct bpf_mprog_entry *entry = rcu_dereference_bh(skb->dev->tcx_ingress);

    if (!entry)
        return skb;  // 无 TC 挂载，快速返回

    // 1. 优先执行 TCX mprog chain（若有）
    if (static_branch_unlikely(&tcx_needed_key)) {
        sch_ret = tcx_run(entry, skb, true);
        if (sch_ret != TC_ACT_UNSPEC)
            goto ingress_verdict;  // TCX 有决定性结果，跳过传统 TC
    }

    // 2. 执行传统 TC filter chain（cls_bpf/flower/u32 等）
    sch_ret = tc_run(tcx_entry(entry), skb, &drop_reason);

ingress_verdict:
    switch (sch_ret) {
    case TC_ACT_REDIRECT: /* 重定向 */
    case TC_ACT_SHOT:     /* 丢弃 */
    case TC_ACT_STOLEN:   /* 接管 */
    case TC_ACT_QUEUED:   /* 入队 */
    case TC_ACT_TRAP:     /* 陷入 */
        // 不继续送协议栈
        return NULL;
    }
    return skb;  // TC_ACT_OK 或 TC_ACT_UNSPEC：继续处理
}
```

`tcx_needed_key` 是 `DEFINE_STATIC_KEY_FALSE`（`net/core/dev.c`，第 4403 行），仅在有 TCX 程序挂载时通过 `static_branch_inc` 启用，避免空检查开销。

### 22.4 TCX 的 BPF_LINK 接口

TCX 通过 `BPF_LINK_CREATE` 挂载，支持 attach/detach/replace 操作，比传统 `tc filter add` 更结构化：

```c
// 用户态通过 libbpf 使用
struct bpf_tcx_opts opts = {
    .flags     = BPF_F_ALLOW_MULTI,  // 允许多个程序共存
    .relative_id = 0,                // 插入位置（0=末尾）
};
int link_fd = bpf_prog_attach(prog_fd, ifindex,
                               BPF_TC_INGRESS, BPF_F_ALLOW_MULTI);
```

---

## 23. 入向（ingress）vs 出向（egress）全路径对比

### 23.1 完整路径对比图

```
+========================================================+
|                 ingress 方向（入向）                     |
+========================================================+
|                                                        |
|  NIC 硬件 RX DMA                                       |
|      |                                                 |
|      v                                                 |
|  XDP (bpf_prog attached via ndo_bpf / BPF_XDP)        |
|      | XDP_PASS                                        |
|      v                                                 |
|  NAPI poll -> napi_gro_receive() -> GRO 合并           |
|      |                                                 |
|      v                                                 |
|  __netif_receive_skb_core()                            |
|      |                                                 |
|      +-- sch_handle_ingress()                          |
|      |       |                                         |
|      |       +-- tcx_run (TCX BPF mprog)               |
|      |       +-- tc_run (cls_bpf/flower/u32/...)       |
|      |       +-- TC_ACT_SHOT -> kfree_skb              |
|      |       +-- TC_ACT_REDIRECT -> skb_do_redirect    |
|      |                                                 |
|      +-- packet_type->func() (IP/ARP/...)              |
|      |                                                 |
|      v                                                 |
|  ip_rcv() -> 路由 -> 本地或转发                         |
+========================================================+

+========================================================+
|                 egress 方向（出向）                      |
+========================================================+
|                                                        |
|  socket write/sendmsg                                  |
|      |                                                 |
|      v                                                 |
|  TCP/UDP -> IP 层                                       |
|      |                                                 |
|      v                                                 |
|  ip_output() / ip6_output()                            |
|      |                                                 |
|      v                                                 |
|  __dev_queue_xmit()                                    |
|      |                                                 |
|      +-- sch_handle_egress()                           |
|      |       |                                         |
|      |       +-- tcx_run (TCX BPF mprog, egress)       |
|      |       +-- tc_run (cls_bpf/flower/...)           |
|      |       +-- TC_ACT_SHOT -> kfree_skb              |
|      |       +-- TC_ACT_REDIRECT -> dev_queue_xmit     |
|      |                                                 |
|      +-- netdev_core_pick_tx() -> 选 TX 队列            |
|      |                                                 |
|      +-- __dev_xmit_skb()                              |
|      |       |                                         |
|      |       +-- q->enqueue(skb, q)  入队到 qdisc      |
|      |       +-- __qdisc_run(q)      发包循环           |
|      |                                                 |
|      v                                                 |
|  dev_hard_start_xmit() -> 驱动 ndo_start_xmit          |
|      |                                                 |
|      v                                                 |
|  NIC 硬件 TX DMA                                       |
+========================================================+
```

### 23.2 ingress TC 的特殊性

ingress TC 面临的挑战：

1. **无法真正"整形"**：ingress 无法存储报文后延迟发送（无法控制对端发送速率），只能 drop 或 mark
2. **CPU 消耗**：报文已到达内存，policer 丢弃仍消耗 CPU 和内存带宽
3. **时机优势**：在 GRO 之后，有完整的 skb 和 CT 信息，可做精细分类

ingress 能做的操作：
- **policing**（丢弃超限流量）
- **marking**（设置 DSCP/mark，影响后续处理）
- **redirect**（将报文注入另一设备的 ingress 或 egress）
- **conntrack**（通过 `ct` action 做 CT 状态跟踪）
- **NAT**（通过 `nat` 或 `ct` action 做 DNAT）

### 23.3 `clsact` qdisc 的双向挂载

`clsact` 同时管理 ingress 和 egress 两个 filter block：

```c
// net/sched/sch_ingress.c
struct clsact_qdisc_data {
    struct tcf_block *ingress_block;
    struct tcf_block *egress_block;
    u32              ingress_block_idx;
    u32              egress_block_idx;
    struct mini_Qdisc_pair miniqp_ingress;
    struct mini_Qdisc_pair miniqp_egress;
};
```

ingress 方向在 `sch_handle_ingress()` 中通过 `dev->tcx_ingress` 访问，egress 方向在 `sch_handle_egress()` 中通过 `dev->tcx_egress` 访问，两者通过 `tcx_entry_update()` 关联到网络设备。

---

## 24. MQPRIO 与多队列设备

### 24.1 MQPRIO 概述

文件：`net/sched/sch_mqprio.c`

MQPRIO（Multi-Queue Priority）将网卡的多个 TX 队列映射到不同的 TC（Traffic Class），通常配合支持 IEEE 802.1Q/p 的智能网卡使用。

```
                 MQPRIO 映射示意：

skb->priority -> TC(Traffic Class) -> TX Queue 范围
     0-2       ->    TC 0           -> Queue 0-3
     3-4       ->    TC 1           -> Queue 4-7
     5-6       ->    TC 2           -> Queue 8-11
       7       ->    TC 3           -> Queue 12-15
```

### 24.2 `struct mqprio_sched`

文件：`net/sched/sch_mqprio.c`，第 23 行

```c
struct mqprio_sched {
    struct Qdisc **qdiscs;  // 每个 TX 队列对应一个叶子 qdisc
    u16  mode;              // TC_MQPRIO_MODE_DCB 或 MODE_CHANNEL
    u16  shaper;            // TC_MQPRIO_SHAPER_DCB 或 SHAPER_BW_RATE
    int  hw_offload;        // 是否已卸载到硬件
    u32  flags;
    u64  min_rate[TC_QOPT_MAX_QUEUE]; // 每个 TC 的最小速率
    u64  max_rate[TC_QOPT_MAX_QUEUE]; // 每个 TC 的最大速率
    u32  fp[TC_QOPT_MAX_QUEUE];       // 帧抢占配置（IEEE 802.1Qbu）
};
```

### 24.3 MQPRIO 的硬件卸载

```c
// net/sched/sch_mqprio.c 第 34 行
static int mqprio_enable_offload(struct Qdisc *sch, ...)
{
    struct tc_mqprio_qopt_offload mqprio = {
        .qopt = *qopt,   // num_tc、offset[]、count[] 等参数
    };

    // 调用驱动的 ndo_setup_tc
    err = dev->netdev_ops->ndo_setup_tc(dev, TC_SETUP_QDISC_MQPRIO,
                                        &mqprio);
}
```

支持卸载的网卡（如 Intel i40e、Mellanox mlx5）可将 TC 到队列的映射写入网卡寄存器，由硬件根据报文的 VLAN PCP 或 DSCP 直接调度到对应队列。

### 24.4 MQPRIO 配置示例

```bash
# 配置 4 个 TC，每个 TC 对应 2 个队列
tc qdisc replace dev eth0 root mqprio        \
    num_tc 4                                 \
    map 0 0 0 1 1 2 2 3                      \
    queues 2@0 2@2 2@4 2@6                   \
    hw 1                                     # 尝试硬件卸载

# 验证卸载状态
tc qdisc show dev eth0
# qdisc mqprio 8001: root ... hw 1 mode channel
```

---

## 25. TAPRIO：时间感知优先级整形

### 25.1 TSN 与 IEEE 802.1Qbv

TAPRIO（Time-Aware Priority Scheduler）实现了 IEEE 802.1Qbv 标准，是 TSN（Time-Sensitive Networking）的核心整形机制。

**核心思想**：网络中所有设备时钟同步（PTP/IEEE 1588），按照预先规划的门控列表（Gate Control List，GCL），周期性地开/关各个 TC 的发送门，保证时间敏感流量（如工业控制、音视频同步）在确定性时间窗口内传输。

```
GCL 示例（周期 = 1ms）：

时间(us)   0    100  300  600  1000
           |    |    |    |    |
TC 0 (TSN) ████     ████
TC 1 (视频)     ████          ████
TC 2 (普通)          ████
TC 3 (尽力)                   ████

████ = 门打开（允许发送）
空白 = 门关闭（禁止发送）
```

### 25.2 核心数据结构

文件：`net/sched/sch_taprio.c`，第 52 行

```c
// 门控列表条目（GCL entry）
struct sched_entry {
    // 各 TC 的门开放持续时间（用于 budget 计算）
    u64         gate_duration[TC_MAX_QUEUE];
    atomic_t    budget[TC_MAX_QUEUE];      // 该窗口剩余可发送字节
    ktime_t     gate_close_time[TC_MAX_QUEUE]; // 各 TC 门关闭时间

    struct list_head list;
    ktime_t     end_time;        // 本条目结束时间
    ktime_t     next_txtime;     // 下一包最早发送时间
    int         index;           // 条目序号
    u32         gate_mask;       // 当前打开的 TC 位图（bit N = TC N 打开）
    u32         interval;        // 本条目持续时间（ns）
    u8          command;         // SET-AND-HOLD-MAC / SET-AND-RELEASE-MAC 等
};

// 门控调度列表
struct sched_gate_list {
    u64  max_open_gate_duration[TC_MAX_QUEUE]; // 各 TC 最大连续开放时间
    u32  max_frm_len[TC_MAX_QUEUE];  // 各 TC 允许的最大帧长（快速路径用）
    struct rcu_head rcu;
    struct list_head entries;        // GCL 条目链表
    size_t num_entries;              // 条目数量
    ktime_t cycle_end_time;          // 当前周期结束时间
    s64  cycle_time;                 // 周期长度（ns）
    s64  cycle_time_extension;       // 当前周期允许的最大延伸（ns）
    s64  base_time;                  // 调度起始时间（绝对时间，PTP 时钟）
};

// TAPRIO 私有状态
struct taprio_sched {
    struct Qdisc **qdiscs;    // 每个 TX 队列一个子 qdisc
    u32  flags;               // TXTIME_ASSIST / FULL_OFFLOAD
    int  clockid;             // 时钟源（CLOCK_TAI/CLOCK_REALTIME 等）
    bool offloaded;           // 是否已硬件卸载

    atomic64_t picos_per_byte; // 皮秒/字节（用于帧传输时间计算）
    spinlock_t current_entry_lock;
    struct sched_entry __rcu *current_entry; // 当前活跃的 GCL 条目
    struct sched_gate_list __rcu *oper_sched;  // 当前生效的 GCL
    struct sched_gate_list __rcu *admin_sched; // 待生效的新 GCL
    struct hrtimer advance_timer;  // 条目推进定时器（hrtimer，高精度）
    u32  txtime_delay;             // TX 时间戳偏置（补偿驱动延迟）
};
```

### 25.3 TAPRIO 的两种工作模式

**软件模式（Software TAPRIO）**：
- 内核用 hrtimer 精确调度 GCL 条目切换
- dequeue 时检查 `gate_mask`，只出队允许通过的 TC 报文
- 精度受内核调度器影响（通常 ~100μs 抖动）

**硬件卸载模式（`TCA_TAPRIO_ATTR_FLAG_FULL_OFFLOAD`）**：
- 通过 `ndo_setup_tc(TC_SETUP_QDISC_TAPRIO)` 将 GCL 下发网卡
- 网卡硬件（如 Intel i225、NXP LS1028A）直接根据 PTP 时钟控制门
- 抖动可低至 ~10ns，满足工业 TSN 要求

### 25.4 TAPRIO dequeue 逻辑

文件：`net/sched/sch_taprio.c`，第 832 行

```c
static struct sk_buff *taprio_dequeue(struct Qdisc *sch)
{
    struct taprio_sched *q = qdisc_priv(sch);
    struct sched_entry *entry;

    rcu_read_lock();
    entry = rcu_dereference(q->current_entry);

    if (!entry)
        goto done;  // GCL 未激活

    // 检查当前 entry 的 gate_mask（哪些 TC 可发）
    gate_mask = entry->gate_mask;

    // 按 TC 优先级（高到低）依次尝试 dequeue
    for (tc = TC_MAX_QUEUE - 1; tc >= 0; tc--) {
        if (!(gate_mask & BIT(tc)))
            continue;  // 该 TC 的门当前关闭

        // 从对应 TX queue 的 qdisc 取包
        skb = taprio_dequeue_from_txq(sch, q->cur_txq[tc], entry, ...);
        if (skb)
            break;
    }
    rcu_read_unlock();
    return skb;
}
```

### 25.5 TAPRIO 配置示例

```bash
# 配置 TAPRIO：2 个 TC，周期 2ms
# TC 0（高优先级 TSN 流量）：前 500us 开放
# TC 1（普通流量）：后 1500us 开放
tc qdisc replace dev eth0 parent root handle 100 taprio     \
    num_tc 2                                                 \
    map 1 1 1 0 0 0 0 0                                     \
    queues 1@0 1@1                                           \
    base-time 1000000000                                     \
    sched-entry S 01 500000                                  \
    sched-entry S 02 1500000                                 \
    clockid CLOCK_TAI

# S 01 = SET gate_mask=0b01（TC 0 开放），持续 500000ns=500us
# S 02 = SET gate_mask=0b10（TC 1 开放），持续 1500000ns=1.5ms
```

---

## 26. 网络命名空间与 TC 隔离

### 26.1 TC 的 per-netns 隔离机制

Linux 网络命名空间（network namespace）为每个 ns 提供独立的网络栈。TC 子系统的隔离依赖于：

1. **网络设备隔离**：每个 netdev 属于某个 netns，qdisc 跟随 netdev
2. **per-ns 统计**：TC 统计通过 `pernet_operations` 每 ns 独立维护
3. **action 作用域**：action（如 mirred redirect）只能跨越同 netns 的接口（或显式配置允许跨 ns 的 peer）

文件：`net/sched/sch_api.c`，第 2476 行

```c
static struct pernet_operations psched_net_ops = {
    .init = psched_net_init,   // 创建 /proc/net/psched
    .exit = psched_net_exit,   // 删除 /proc/net/psched
};
```

### 26.2 跨命名空间的 TC 使用模式

容器（Docker/containerd）通常使用 veth pair 连接容器 netns 和宿主 netns：

```
容器 netns                    宿主 netns
+------------------+          +------------------+
|  eth0 (veth)     |          |  vethXXX (veth)  |
|  [clsact]        |          |  [clsact]        |
|  ingress BPF <-- | <------> | --> egress BPF   |
|  egress BPF  --> | <------> | <-- ingress BPF  |
+------------------+          +------------------+
                                    |
                              物理网卡 eth0
                              [HTB qdisc]
```

宿主侧的 veth 接口挂载 clsact，可对进出容器的流量统一做策略：
- **出容器（container egress = host veth ingress）**：流量计费、限速
- **入容器（container ingress = host veth egress）**：注入策略、标记

### 26.3 TC 规则不跟随 netdev 移动

当 netdev 被移动到另一 netns（`ip link set dev eth0 netns ns1`）时，其上的 qdisc 和 filter 全部被销毁，移动后设备恢复为默认 qdisc。这是设计决策，避免 filter 引用无效的跨 ns 资源（如 mirred 目标设备、CT 表等）。

### 26.4 BPF TC 程序的 netns 关联

TC BPF 程序通过 `bpf_link` 与接口绑定，bpf_link 的生命周期跟随进程（通过 fd）或 pinned 文件（通过 bpffs）。当接口被移动到另一 ns 时，关联的 bpf_link 会随接口销毁。

```bash
# 在宿主 ns 为容器 veth 挂载 BPF（需要 root 权限）
tc qdisc add dev veth0 clsact
tc filter add dev veth0 ingress bpf da pinned /sys/fs/bpf/container_ingress

# 用 bpf_link 方式（持久化，不依赖 tc 命令）
# bpftool prog attach pinned /sys/fs/bpf/prog tc ingress dev veth0
```

### 26.5 `cls_flower` 的 per-netns 共享 block

不同 netns 的接口不能共享同一个 TC block（block 与 netns 绑定）。容器网络中若需要多接口共享规则，需在同一 netns 内配置共享 block：

```bash
# 宿主 ns 内：多个容器 veth 共享 block 1
ip netns exec host tc qdisc add dev veth0 ingress_block 1 clsact
ip netns exec host tc qdisc add dev veth1 ingress_block 1 clsact

# 向 block 1 添加规则，自动应用到 veth0 和 veth1
ip netns exec host tc filter add block 1 ingress protocol ip flower \
    dst_ip 192.168.1.100 action drop
```

---

## 27. Watchdog 定时器机制

### 27.1 `qdisc_watchdog` 结构

文件：`include/net/pkt_sched.h`，第 60 行

```c
struct qdisc_watchdog {
    struct hrtimer  timer;   // 高精度定时器
    struct Qdisc    *qdisc;  // 关联的 qdisc
};
```

watchdog 用于整形 qdisc（TBF、HTB、FQ 等）在令牌不足时设置"唤醒时间"，到期后重新触发 dequeue。

### 27.2 工作流程

```
dequeue() 发现 token 不足
    |
    v
qdisc_watchdog_schedule_ns(wd, wakeup_time)
    |
    +-- hrtimer_start(&wd->timer, wakeup_time, HRTIMER_MODE_ABS)
    |
    |  ... 等待 hrtimer 到期 ...
    v
hrtimer 回调（软中断上下文）：
    |
    v
qdisc_watchdog_timer_fn():
    __netif_schedule(wd->qdisc)  // 触发 NET_TX_SOFTIRQ
    |
    v
net_tx_action() softirq 处理：
    qdisc_run(q)  // 重新执行 enqueue/dequeue 循环
```

### 27.3 时钟精度

`hrtimer` 使用 `CLOCK_MONOTONIC`，精度为纳秒级。对于 TBF/HTB 等整形 qdisc，唤醒时间的计算公式为：

```
wakeup_ns = now + deficit_bytes * NSEC_PER_SEC / rate_bps
```

其中 `deficit_bytes` 是令牌亏欠量（需要等待多少字节的令牌累积）。内核还支持 `qdisc_watchdog_init_clockid()`，允许 TAPRIO 等 qdisc 使用 `CLOCK_TAI` 或 `CLOCK_REALTIME` 作为时钟源，配合 PTP 硬件时钟。

### 27.4 FQ 的分层 watchdog

FQ qdisc（`net/sched/sch_fq.c`）不仅有 qdisc 级别的 watchdog，还对每个限速的 flow 独立维护 `time_next_packet`，通过 delayed 红黑树管理：

```
q->delayed 红黑树（按 time_next_packet 排序）：
    flow_A (next=now+100ms)
    flow_B (next=now+200ms)
    flow_C (next=now+500ms)

watchdog 设置为最近的到期时间：
    qdisc_watchdog_schedule_ns(&q->watchdog, flow_A->time_next_packet)

到期后：
    fq_flow_unset_throttled(q, flow_A)  // 从 delayed 移到 old_flows
    继续 dequeue
```

---

## 28. TC 性能优化与 NOLOCK 模式

### 28.1 cache line 对齐优化

`struct Qdisc` 经过精心的 cache line 布局（`include/net/sch_generic.h`，第 108 行），将热路径字段（dequeue 频繁访问）与冷路径字段（统计）分离：

```c
struct Qdisc {
    // cache line 0：读热路径（enqueue/dequeue 函数指针）
    int (*enqueue)(...);
    struct sk_buff *(*dequeue)(...);
    unsigned int flags;
    u32 limit;
    const struct Qdisc_ops *ops;
    // ...

    // cacheline: read-mostly（__qdisc_run 中访问）
    __cacheline_group_begin(Qdisc_read_mostly) ____cacheline_aligned;
        struct sk_buff_head gso_skb;
        struct Qdisc *next_sched;
        struct sk_buff_head skb_bad_txq;
    __cacheline_group_end(Qdisc_read_mostly);

    // cacheline: write（dequeue 写入统计）
    __cacheline_group_begin(Qdisc_write) ____cacheline_aligned;
        struct qdisc_skb_head q;
        unsigned long state;
        struct gnet_stats_basic_sync bstats;
        bool running;
        struct gnet_stats_queue qstats;
        struct sk_buff *to_free;
    __cacheline_group_end(Qdisc_write);
};
```

通过将读热字段和写热字段放在不同 cache line，减少 CPU 核间 cache 失效（false sharing）。

### 28.2 per-CPU 统计（TCQ_F_CPUSTATS）

对于 NOLOCK qdisc，统计计数使用 per-CPU 变量，避免原子操作：

```c
// 入队统计（per-CPU）
static inline void bstats_update(struct gnet_stats_basic_sync *bstats,
                                  const struct sk_buff *skb)
{
    u64_stats_update_begin(&bstats->syncp);
    u64_stats_add(&bstats->bytes, qdisc_pkt_len(skb));
    u64_stats_inc(&bstats->packets);
    u64_stats_update_end(&bstats->syncp);
}
```

读取统计时需要跨 CPU 求和：

```c
for_each_possible_cpu(cpu) {
    const struct gnet_stats_basic_sync *bcpu = per_cpu_ptr(cpu_bstats, cpu);
    // 用 u64_stats_fetch_begin/retry 避免撕裂读
    do {
        start = u64_stats_fetch_begin(&bcpu->syncp);
        tbytes   += u64_stats_read(&bcpu->bytes);
        tpackets += u64_stats_read(&bcpu->packets);
    } while (u64_stats_fetch_retry(&bcpu->syncp, start));
}
```

### 28.3 批量发送（Bulk Dequeue）

文件：`net/sched/sch_generic.c`，第 180 行

`try_bulk_dequeue_skb()` 尝试一次 dequeue 多个包（skb 链），减少锁获取次数和 `dev_hard_start_xmit` 调用开销：

```c
static void try_bulk_dequeue_skb(struct Qdisc *q,
                                  struct sk_buff *skb,
                                  const struct netdev_queue *txq,
                                  int *packets, int budget)
{
    int bytelimit = qdisc_avail_bulklimit(txq) - skb->len;

    while (bytelimit > 0) {
        struct sk_buff *nskb = q->dequeue(q);
        if (!nskb)
            break;
        bytelimit -= nskb->len;
        (*packets)++;
        skb->next = nskb;   // 形成 skb 链
        skb = nskb;
    }
}
```

批量 dequeue 后，`dev_hard_start_xmit()` 处理整个 skb 链，驱动可以合并 DMA 描述符，提升吞吐。

### 28.4 TC Indirect Call（RETPOLINE 优化）

文件：`include/net/tc_wrapper.h`

由于 Spectre v2 的缓解措施（RETPOLINE），间接函数调用（如 `q->enqueue()`、`tp->classify()`）会有性能损耗。TC 框架通过 `TC_INDIRECT_SCOPE` 宏和 `static_call`（在支持的架构上）将热路径的间接调用转为直接调用：

```c
// sch_api.c 第 2482 行
#if IS_ENABLED(CONFIG_MITIGATION_RETPOLINE)
DEFINE_STATIC_KEY_FALSE(tc_skip_wrapper);
#endif
```

`tc_wrapper_init()` 在启动时根据 CPU 是否受 Spectre 影响决定是否启用 wrapper 优化。

---

## 29. 完整数据流总结

### 29.1 发送路径核心调用链

```
应用层数据包
      |
      v
  [IP 层出口]
      |
      v
  __dev_queue_xmit()          net/core/dev.c:4743
      |
      +--[egress clsact]-->  sch_handle_egress()  net/core/dev.c:4501
      |                          |
      |                          +-- tcx_run()    (TCX mprog chain)
      |                          +-- tc_run()     (传统 filter chain)
      |                          +-- action: drop/redirect/pass
      |
      v
  __dev_xmit_skb()
      |
      v
  q->enqueue(skb, q)          各 qdisc 实现（htb/fq_codel/tbf...）
      |                           - htb: 分类 -> 写入 leaf qdisc
      |                           - fq_codel: hash -> flow 队列
      |                           - tbf: 写入内部 bfifo
      |                           - fq: hash -> flow，检查 pacing
      |
      v
  __qdisc_run(q)              sch_generic.c:415
      |
      v
  qdisc_restart() [loop]      sch_generic.c:393
      |
      +-- dequeue_skb()       从 qdisc 取包
      |       |
      |       +-- gso_skb 重入队优先
      |       +-- q->dequeue(q)  各算法 dequeue
      |             - htb: token 检查，借用，htb_charge_class()
      |             - fq_codel: DRR 轮转，codel_dequeue() AQM
      |             - tbf: token 检查，watchdog 或发送
      |             - fq: pacing 检查，time_next_packet
      |             - taprio: gate_mask 检查，只发允许 TC 的包
      |
      +-- sch_direct_xmit()   sch_generic.c:319
              |
              +-- validate_xmit_skb_list()  GSO/checksum
              |
              +-- dev_hard_start_xmit()     调用驱动 ndo_start_xmit
```

### 29.2 接收路径核心调用链

```
NIC 硬件 DMA 中断
      |
      v
  NAPI poll() -> napi_gro_receive()
      |
      v
  __netif_receive_skb_core()  net/core/dev.c:5990
      |
      +--[ingress clsact]--> sch_handle_ingress()  net/core/dev.c:4437
      |                          |
      |                          +-- tcx_run()    (TCX mprog)
      |                          +-- tc_run()     (传统 filter)
      |                          +-- TC_ACT_SHOT -> kfree_skb
      |                          +-- TC_ACT_REDIRECT -> skb_do_redirect
      |
      +-- ptype_specific / ip_rcv() / ip6_rcv()
```

### 29.3 关键内核符号速查表

| 符号 | 文件 | 行号 | 说明 |
|------|------|------|------|
| `struct Qdisc` | `include/net/sch_generic.h` | 66 | qdisc 核心结构 |
| `struct Qdisc_ops` | `include/net/sch_generic.h` | 304 | qdisc 操作表 |
| `struct Qdisc_class_ops` | `include/net/sch_generic.h` | 263 | class 操作表（classful qdisc 用）|
| `struct tcf_proto` | `include/net/sch_generic.h` | 423 | filter 链节点 |
| `struct tcf_proto_ops` | `include/net/sch_generic.h` | 354 | classifier 操作表 |
| `struct mini_Qdisc` | `include/net/sch_generic.h` | 1400 | ingress/clsact 轻量 qdisc |
| `struct tcx_entry` | `include/net/tcx.h` | 13 | TCX mprog 入口 |
| `struct flow_cls_offload` | `include/net/flow_offload.h` | 694 | TC 卸载描述符 |
| `enum tc_setup_type` | `include/linux/netdevice.h` | 947 | `ndo_setup_tc` 类型枚举 |
| `struct qdisc_watchdog` | `include/net/pkt_sched.h` | 60 | 整形定时器 |
| `__qdisc_run()` | `net/sched/sch_generic.c` | 415 | 发包主循环 |
| `qdisc_restart()` | `net/sched/sch_generic.c` | 393 | 单次出队+发送 |
| `sch_direct_xmit()` | `net/sched/sch_generic.c` | 319 | 直接调驱动发送 |
| `sch_handle_ingress()` | `net/core/dev.c` | 4437 | ingress TC 入口 |
| `sch_handle_egress()` | `net/core/dev.c` | 4501 | egress TC 入口 |
| `pktsched_init()` | `net/sched/sch_api.c` | 2496 | TC 子系统初始化 |
| `tcf_mirred_act()` | `net/sched/act_mirred.c` | 420 | mirred action 执行 |
| `tcf_police_act()` | `net/sched/act_police.c` | 246 | police action 执行 |
| `cls_bpf_classify()` | `net/sched/cls_bpf.c` | 81 | BPF classifier 执行 |
| `fl_hw_replace_filter()` | `net/sched/cls_flower.c` | 463 | flower 硬件卸载 |
| `mqprio_enable_offload()` | `net/sched/sch_mqprio.c` | 34 | MQPRIO 硬件卸载 |
| `taprio_dequeue()` | `net/sched/sch_taprio.c` | 832 | TAPRIO 出队 |
| `tcx_needed_key` | `net/core/dev.c` | 4403 | TCX 静态 key |

---

*由 Claude Code 分析生成*

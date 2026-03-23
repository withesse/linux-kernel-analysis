# Linux XDP 与 AF_XDP 高性能网络深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`net/core/xdp.c` | `net/xdp/` | `include/net/xdp.h`

---

## 目录

1. [XDP 概述：内核高速包处理的革命](#1-xdp-概述)
2. [XDP 的位置：收包路径最早介入点](#2-xdp-的位置)
3. [xdp_buff vs xdp_frame：两种数据包表示](#3-xdp_buff-vs-xdp_frame)
4. [XDP 程序返回值语义](#4-xdp-程序返回值语义)
5. [XDP 操作模式对比](#5-xdp-操作模式对比)
6. [XDP redirect 机制](#6-xdp-redirect-机制)
7. [AF_XDP 用户态零拷贝](#7-afxdp-用户态零拷贝)
8. [XDP 与 TC BPF 的对比](#8-xdp-与-tc-bpf-的对比)
9. [典型应用场景](#9-典型应用场景)
10. [驱动侧实现要点](#10-驱动侧实现要点)
11. [性能调优](#11-性能调优)
12. [相关源码目录文件一览](#12-相关源码目录文件一览)
13. [调试工具](#13-调试工具)
14. [Generic XDP 深度解析](#14-generic-xdp-深度解析)
15. [XDP BPF 辅助函数全解](#15-xdp-bpf-辅助函数全解)
16. [BPF Maps 与 XDP：cpumap、devmap、xskmap 深度分析](#16-bpf-maps-与-xdp)
17. [AF_XDP Rings 实现细节](#17-afxdp-rings-实现细节)
18. [AF_XDP 零拷贝发送路径](#18-afxdp-零拷贝发送路径)
19. [XDP 内存管理：page_pool 与 MEM_TYPE](#19-xdp-内存管理)
20. [XDP 元数据（Metadata）机制](#20-xdp-元数据机制)
21. [XDP Multi-Buffer 支持](#21-xdp-multi-buffer-支持)
22. [DPDK vs XDP 性能深度对比](#22-dpdk-vs-xdp-性能深度对比)
23. [生产案例：Cloudflare、Facebook、Cilium](#23-生产案例)
24. [XDP 程序开发实战](#24-xdp-程序开发实战)
25. [内核版本演进与功能时间线](#25-内核版本演进与功能时间线)

---

## 1. XDP 概述

### 1.1 为什么需要 XDP

传统 Linux 网络栈在高速包处理场景下面临严峻挑战：每个数据包从驱动收到到用户空间，需经历 DMA 映射、SKB 分配、协议栈解析（以太网/IP/TCP）、socket 队列等多个步骤，每步都有 cache miss 和内存分配开销。

业界常用 DPDK（Data Plane Development Kit）绕过内核完全在用户空间处理网络包，虽然性能极佳，但代价是放弃内核网络栈的所有功能（连接跟踪、路由、防火墙），且需要独占网卡。

**XDP（eXpress Data Path）** 是 Linux 内核在 4.8 版本引入的方案：在网卡驱动收包路径的**最早时刻**（DMA 完成、SKB 尚未分配之前）挂入一个 eBPF 程序，实现高性能包处理，同时保留与内核网络栈的集成能力。

### 1.2 性能数字对比

| 方案              | 性能（Mpps/核） | 延迟    | 特点                        |
|-------------------|---------------|---------|----------------------------|
| 传统内核网络栈     | ~1-2 Mpps     | ~10 us  | 功能完整，开销大             |
| Generic XDP（SKB模式）| ~3-5 Mpps  | ~5 us   | 兼容所有网卡，性能有限       |
| Native XDP（驱动模式）| ~20-25 Mpps | ~1 us  | 需驱动支持，性能优秀         |
| AF_XDP 零拷贝      | ~50+ Mpps    | <1 us   | 接近 DPDK，内核辅助          |
| DPDK               | ~80+ Mpps    | <0.5 us | 最高性能，完全绕过内核       |

XDP 的核心优势：**不需要分配 SKB、不需要完整协议栈解析**，可以在 DMA 缓冲区直接对原始以太帧做决策。

### 1.3 核心设计原则

- 在 NAPI poll 循环中运行，天然受 softirq 保护
- 所有内存操作都在预分配的固定大小缓冲区上进行
- 程序返回值决定包的命运（丢弃/通过/转发/重定向）
- 不支持阻塞操作，不能 sleep

---

## 2. XDP 的位置

### 2.1 收包路径全景

```
网卡硬件 (NIC)
    |
    | DMA 传输
    v
RX Ring Buffer（驱动预分配的 DMA 缓冲区）
    |
    | NAPI poll() 被调度
    v
+----------------------------------+
|       驱动 NAPI poll 函数         |
|  (e.g. i40e_napi_poll)           |
|                                  |
|   xdp_init_buff()                |<-- 构建 xdp_buff（零拷贝）
|   xdp_prepare_buff()             |
|                                  |
|   bpf_prog_run_xdp(prog, xdp)   |<-- 运行 XDP BPF 程序
|                                  |
|   switch(act):                   |
|     XDP_DROP    --> 丢弃，释放    |
|     XDP_PASS    --> 继续上传      |
|     XDP_TX      --> 从同网口发出  |
|     XDP_REDIRECT --> 重定向       |
|     XDP_ABORTED --> 记录异常丢弃  |
+----------------------------------+
    |
    | XDP_PASS
    v
napi_build_skb() / build_skb()  <-- 此时才分配 SKB
    |
    v
netif_receive_skb()
    |
    v
协议栈（L3 IP、L4 TCP/UDP、...）
    |
    v
socket 接收队列
    |
    v
用户空间 recvmsg()
```

### 2.2 关键函数：bpf_prog_run_xdp

XDP 程序的执行入口定义在 `include/net/xdp.h` 第 689 行：

```c
// include/net/xdp.h:689
static __always_inline u32 bpf_prog_run_xdp(const struct bpf_prog *prog,
                                             struct xdp_buff *xdp)
{
    // 驱动 XDP hooks 在单个 NAPI poll cycle 内调用，
    // 处于 local_bh_disable() 保护下，提供 RCU 保护
    u32 act = __bpf_prog_run(prog, xdp, BPF_DISPATCHER_FUNC(xdp));

    if (static_branch_unlikely(&bpf_master_redirect_enabled_key)) {
        if (act == XDP_TX && netif_is_bond_slave(xdp->rxq->dev))
            act = xdp_master_redirect(xdp);
    }
    return act;
}
```

### 2.3 Generic XDP 的执行位置

Generic XDP 运行时机更晚，在 `net/core/dev.c:5531` 的 `netif_receive_generic_xdp()` 中，此时 SKB 已分配：

```c
// net/core/dev.c:5531
static u32 netif_receive_generic_xdp(struct sk_buff **pskb,
                                      struct xdp_buff *xdp,
                                      const struct bpf_prog *xdp_prog)
```

这也是 Generic XDP 性能不如 Native XDP 的根本原因：SKB 分配已经发生。

---

## 3. xdp_buff vs xdp_frame

XDP 中有两种数据包表示，理解其差异是理解整个 XDP 架构的关键。

### 3.1 xdp_buff：短生命周期的原始缓冲区视图

定义在 `include/net/xdp.h:86`：

```c
// include/net/xdp.h:86
struct xdp_buff {
    void *data;               // 数据包开始（L2 以太网头）
    void *data_end;           // 数据包结束
    void *data_meta;          // 元数据区域（data_meta <= data）
    void *data_hard_start;    // 缓冲区硬件起始（headroom 起点）
    struct xdp_rxq_info *rxq; // 接收队列信息（NAPI 期间有效）
    struct xdp_txq_info *txq; // 发送队列信息

    union {
        struct {
            u32 frame_sz; // 缓冲区总大小（含 tailroom）
            u32 flags;    // XDP_FLAGS_HAS_FRAGS 等
        };
        u64 frame_sz_flags_init; // 小端优化：一次写两个字段
    };
};
```

内存布局：

```
+------------------+  <-- data_hard_start
|   headroom       |  (XDP_PACKET_HEADROOM = 256 字节，供 encap 使用)
+------------------+  <-- data_meta (可选元数据，在 data 之前)
|   metadata       |
+------------------+  <-- data (实际以太帧开始)
|   packet data    |
|   (L2 + L3 + L4) |
+------------------+  <-- data_end
|   tailroom       |  (预留给 skb_shared_info)
+------------------+  <-- data_hard_start + frame_sz
|  skb_shared_info |  (XDP_PASS 时 build_skb 使用)
+------------------+
```

**关键约束：**
- 生命周期仅限于 NAPI/softirq 上下文（因为 `rxq` 指针在 NAPI 结束后失效）
- 直接指向 DMA 缓冲区（Native XDP 下零拷贝）

### 3.2 xdp_frame：可跨 CPU 传递的帧封装

定义在 `include/net/xdp.h:294`：

```c
// include/net/xdp.h:294
struct xdp_frame {
    void *data;
    u32 len;
    u32 headroom;
    u32 metasize;          // 低 8 位有效
    enum xdp_mem_type mem_type:32; // 不含 rxq 指针，仅保留内存类型
    struct net_device *dev_rx;     // cpumap 使用
    u32 frame_sz;
    u32 flags;             // XDP_FLAGS_HAS_FRAGS 等
};
```

**xdp_frame 存储位置：** 嵌入在 headroom 区域的顶部：

```
+------------------+  <-- data_hard_start (= xdp_frame 本身)
|  xdp_frame 头部  |  (sizeof(xdp_frame) = 48 字节)
+------------------+  <-- data_hard_start + sizeof(xdp_frame)
|   剩余 headroom  |
+------------------+  <-- data (= xdp_frame->data)
|   packet data    |
+------------------+  <-- data + len
```

### 3.3 两者转换

**xdp_buff -> xdp_frame（XDP_REDIRECT/XDP_TX 时）：**

```c
// include/net/xdp.h:430
static inline struct xdp_frame *xdp_convert_buff_to_frame(struct xdp_buff *xdp)
{
    struct xdp_frame *xdp_frame;

    // AF_XDP zero-copy 的特殊处理：需要复制一份
    if (xdp->rxq->mem.type == MEM_TYPE_XSK_BUFF_POOL)
        return xdp_convert_zc_to_xdp_frame(xdp);

    // 普通情况：直接在 headroom 区域写入 xdp_frame 结构
    xdp_frame = xdp->data_hard_start;
    if (unlikely(xdp_update_frame_from_buff(xdp, xdp_frame) < 0))
        return NULL;

    // rxq 仅 NAPI 有效，转换为 mem_type 供后续使用
    xdp_frame->mem_type = xdp->rxq->mem.type;
    return xdp_frame;
}
```

**xdp_frame -> xdp_buff（重新注入时）：**

```c
// include/net/xdp.h:387
static inline void xdp_convert_frame_to_buff(const struct xdp_frame *frame,
                                              struct xdp_buff *xdp)
{
    xdp->data_hard_start = frame->data - frame->headroom - sizeof(*frame);
    xdp->data      = frame->data;
    xdp->data_end  = frame->data + frame->len;
    xdp->data_meta = frame->data - frame->metasize;
    xdp->frame_sz  = frame->frame_sz;
    xdp->flags     = frame->flags;
}
```

### 3.4 对比总结

| 特性           | xdp_buff                  | xdp_frame                    |
|----------------|---------------------------|------------------------------|
| 生命周期       | 仅 NAPI 上下文             | 可跨 CPU/上下文传递           |
| 携带信息       | rxq 指针（队列完整信息）   | mem_type（仅内存类型）        |
| 使用场景       | XDP 程序运行时             | XDP_REDIRECT/TX 后续处理      |
| 内存开销       | 无额外开销                 | 占用 headroom 约 48 字节      |
| ZC 模式转换    | 直接是 UMEM 内存           | 需要 memcpy 到新页             |

---

## 4. XDP 程序返回值语义

XDP 程序返回值定义在 `include/uapi/linux/bpf.h:6546`：

```c
// include/uapi/linux/bpf.h:6546
enum xdp_action {
    XDP_ABORTED  = 0,   // 程序异常终止
    XDP_DROP,           // 丢弃数据包
    XDP_PASS,           // 传递给内核网络栈
    XDP_TX,             // 从接收网口发回
    XDP_REDIRECT,       // 重定向到其他目标
};
```

### 4.1 各返回值详解

```
收到数据包
    |
    v
[XDP BPF 程序运行]
    |
    +-- XDP_ABORTED  --> trace_xdp_exception() 记录，然后同 XDP_DROP
    |                    用途：程序 bug 或验证失败时使用，可被 tracepoint 捕获
    |
    +-- XDP_DROP     --> 立即释放缓冲区（page_pool_put / xsk_buff_free）
    |                    最快路径，用于 DDoS 过滤、防火墙
    |
    +-- XDP_PASS     --> 交给内核分配 SKB，进入正常协议栈
    |                    此时 xdp_build_skb_from_buff() 将 xdp_buff 转为 skb
    |
    +-- XDP_TX       --> 原路发回（同一网口），适合负载均衡中的 hairpin 转发
    |                    驱动调用 ndo_xdp_xmit() 或直接操作 TX ring
    |
    +-- XDP_REDIRECT --> 重定向到 devmap/cpumap/xskmap 中的目标
                         需要调用 xdp_do_redirect() 和 xdp_do_flush()
```

### 4.2 XDP_PASS 的 SKB 构建

当 XDP 程序返回 `XDP_PASS` 时，内核在 `net/core/xdp.c:633` 中将 `xdp_buff` 包装为 SKB：

```c
// net/core/xdp.c:633
struct sk_buff *xdp_build_skb_from_buff(const struct xdp_buff *xdp)
{
    skb = napi_build_skb(xdp->data_hard_start, xdp->frame_sz);
    skb_reserve(skb, xdp->data - xdp->data_hard_start);
    __skb_put(skb, xdp->data_end - xdp->data);

    if (rxq->mem.type == MEM_TYPE_PAGE_POOL)
        skb_mark_for_recycle(skb); // 复用 page_pool 页面
    skb->protocol = eth_type_trans(skb, rxq->dev);
    return skb;
}
```

注意：`data_hard_start` 处已预留 tailroom 给 `skb_shared_info`，因此 `build_skb` 是零拷贝的（直接在原缓冲区上建立 SKB 头部）。

### 4.3 XDP_ABORTED 与 tracing

`XDP_ABORTED` 是特殊的错误返回值，会触发 `trace_xdp_exception` tracepoint，便于调试：

```c
// drivers/net/ethernet/intel/i40e/i40e_xsk.c:236
case XDP_ABORTED:
    result = I40E_XDP_CONSUMED;
out_failure:
    trace_xdp_exception(rx_ring->netdev, xdp_prog, act);
```

---

## 5. XDP 操作模式对比

XDP 通过 `ip link set dev ethX xdp` 时的 flags 选择模式，定义在 `include/uapi/linux/if_link.h:1887`：

```c
// include/uapi/linux/if_link.h:1887
#define XDP_FLAGS_SKB_MODE   (1U << 1)  // Generic XDP
#define XDP_FLAGS_DRV_MODE   (1U << 2)  // Native XDP
#define XDP_FLAGS_HW_MODE    (1U << 3)  // Offloaded XDP
```

### 5.1 三种模式架构图

```
+========================================+
|          Offloaded XDP (HW)            |
|  XDP 程序编译为网卡固件指令集           |
|  在网卡硬件内执行，CPU 完全不参与       |
|  支持网卡: Netronome Agilio            |
+========================================+
            |  数据包经硬件过滤后
            v
+========================================+
|           Native XDP (DRV)             |
|  驱动 NAPI poll 最开始执行             |
|  DMA 完成后，SKB 分配前                |
|  需要驱动实现 ndo_bpf 回调             |
|  支持: i40e, mlx5, ixgbe, ena...       |
+========================================+
            |  XDP_PASS 或未安装 XDP
            v
+========================================+
|         Generic XDP (SKB)              |
|  net/core/dev.c 的 netif_receive_skb   |
|  SKB 已分配后执行                       |
|  任意网卡均支持（含虚拟设备）           |
|  性能受 SKB 分配开销影响               |
+========================================+
            |
            v
      内核协议栈
```

### 5.2 网卡 XDP 能力声明

网卡通过 `xdp_features` 字段（`include/uapi/linux/netdev.h`）声明其支持的 XDP 能力：

```c
// include/uapi/linux/netdev.h:29
enum netdev_xdp_act {
    NETDEV_XDP_ACT_BASIC        = 1,  // XDP_ABORTED/DROP/PASS/TX
    NETDEV_XDP_ACT_REDIRECT     = 2,  // XDP_REDIRECT
    NETDEV_XDP_ACT_NDO_XMIT     = 4,  // ndo_xdp_xmit（被 redirect 使用）
    NETDEV_XDP_ACT_XSK_ZEROCOPY = 8,  // AF_XDP 零拷贝模式
    NETDEV_XDP_ACT_HW_OFFLOAD   = 16, // 硬件卸载
    NETDEV_XDP_ACT_RX_SG        = 32, // 非线性 XDP buffer（multi-buf）
    NETDEV_XDP_ACT_NDO_XMIT_SG  = 64, // ndo_xdp_xmit 支持 SG
};
```

在 `net_device` 结构体中（`include/linux/netdevice.h:2212`）：

```c
// include/linux/netdevice.h:2212
xdp_features_t  xdp_features;          // XDP 能力标志位
const struct xdp_metadata_ops *xdp_metadata_ops; // 元数据操作
```

### 5.3 ndo_bpf 驱动回调

驱动通过 `ndo_bpf` 处理 XDP 程序的安装/卸载（`include/linux/netdevice.h:1647`）：

```c
// include/linux/netdevice.h:1647
int (*ndo_bpf)(struct net_device *dev, struct netdev_bpf *bpf);
```

`struct netdev_bpf` 用于传递 XDP 操作命令（`include/linux/netdevice.h:1008`）：

```c
// include/linux/netdevice.h:1008
struct netdev_bpf {
    enum bpf_netdev_command command; // XDP_SETUP_PROG / XDP_SETUP_XSK_POOL
    union {
        struct {           // XDP_SETUP_PROG
            u32 flags;
            struct bpf_prog *prog;
            struct bpf_xdp_link *link;
        };
        struct {           // XDP_SETUP_XSK_POOL
            struct xsk_buff_pool *pool;
            u16 queue_id;
        };
    };
};
```

### 5.4 三种模式对比

| 特性             | Generic XDP       | Native XDP         | Offloaded XDP      |
|------------------|-------------------|--------------------|--------------------|
| 执行时机         | SKB 分配后         | DMA 完成后          | 网卡硬件内          |
| 需要驱动支持     | 不需要             | 需要                | 需要专用固件        |
| 典型性能         | 3-5 Mpps           | 20-25 Mpps          | 受网卡限制          |
| SKB 开销         | 有                 | 无                  | 无                  |
| AF_XDP ZC        | 不支持             | 支持                | 部分支持            |
| 适用场景         | 开发/测试          | 生产环境            | 特定硬件卸载        |
| GRO 兼容性       | 禁用 GRO_HW        | 大多可兼容          | 不适用              |

---

## 6. XDP redirect 机制

### 6.1 三步式重定向流程

源码注释（`net/core/filter.c:4317`）精确描述了重定向的三步协议：

```
步骤 1: bpf_redirect() / bpf_redirect_map() 辅助函数
        将目标信息存入 per-CPU 的 bpf_redirect_info 结构

步骤 2: XDP 程序返回 XDP_REDIRECT
        驱动调用 xdp_do_redirect(dev, xdp, prog)
        将帧入队到 map 类型对应的批量队列

步骤 3: NAPI poll 循环退出前调用 xdp_do_flush()
        批量刷新所有队列，完成实际重定向
        注意：必须在 napi_complete_done() 之前调用
```

### 6.2 xdp_do_redirect 实现

```c
// net/core/filter.c:4509
int xdp_do_redirect(struct net_device *dev, struct xdp_buff *xdp,
                    const struct bpf_prog *xdp_prog)
{
    struct bpf_redirect_info *ri = bpf_net_ctx_get_ri();
    enum bpf_map_type map_type = ri->map_type;

    // AF_XDP socket map 使用 xdp_buff 直接传递（零拷贝）
    if (map_type == BPF_MAP_TYPE_XSKMAP)
        return __xdp_do_redirect_xsk(ri, dev, xdp, xdp_prog);

    // 其他情况转换为 xdp_frame 后处理
    return __xdp_do_redirect_frame(ri, dev,
               xdp_convert_buff_to_frame(xdp), xdp_prog);
}
```

对于非 XSKMAP 的情况，按 map 类型分发（`net/core/filter.c:4459`）：

```c
switch (map_type) {
case BPF_MAP_TYPE_DEVMAP:
case BPF_MAP_TYPE_DEVMAP_HASH:
    err = dev_map_enqueue(fwd, xdpf, dev);      // 转发到另一网口
    break;
case BPF_MAP_TYPE_CPUMAP:
    err = cpu_map_enqueue(fwd, xdpf, dev);      // 送往另一个 CPU
    break;
case BPF_MAP_TYPE_UNSPEC:                       // bpf_redirect(ifindex)
    err = dev_xdp_enqueue(fwd, xdpf, dev);
    break;
}
```

### 6.3 xdp_do_flush 批量刷新

```c
// net/core/filter.c:4350
void xdp_do_flush(void)
{
    struct list_head *lh_map, *lh_dev, *lh_xsk;

    bpf_net_ctx_get_all_used_flush_lists(&lh_map, &lh_dev, &lh_xsk);
    if (lh_dev)  __dev_flush(lh_dev);    // devmap 刷新
    if (lh_map)  __cpu_map_flush(lh_map); // cpumap 刷新
    if (lh_xsk)  __xsk_map_flush(lh_xsk); // AF_XDP socket map 刷新
}
```

### 6.4 重定向目标类型

```
XDP_REDIRECT 目标类型
    |
    +-- BPF_MAP_TYPE_DEVMAP / DEVMAP_HASH
    |   bpf_redirect_map(&devmap, ifindex, 0)
    |   --> 将帧发送到 devmap 中指定的网口
    |   --> 支持广播（BPF_F_BROADCAST）
    |   --> 驱动需实现 ndo_xdp_xmit()
    |
    +-- BPF_MAP_TYPE_CPUMAP
    |   bpf_redirect_map(&cpumap, cpu_id, 0)
    |   --> 将帧发送到指定 CPU 的 RX 队列
    |   --> 用于 RSS 重平衡、跨 NUMA 处理
    |   --> 目标 CPU 上可再次运行 XDP 程序
    |
    +-- BPF_MAP_TYPE_XSKMAP
    |   bpf_redirect_map(&xskmap, queue_id, 0)
    |   --> 将帧送入 AF_XDP socket
    |   --> 零拷贝模式下直接传递 DMA 地址
    |
    +-- 直接 ifindex（bpf_redirect）
        bpf_redirect(ifindex, 0)
        --> 直接重定向到目标网口
        --> 不走 devmap 批量优化
```

---

## 7. AF_XDP 用户态零拷贝

### 7.1 总体架构

AF_XDP（Address Family XDP）允许用户空间应用通过共享内存（UMEM）与内核交换数据包，实现**真正的零拷贝**：网卡 DMA 直接写入用户空间分配的内存。

```
用户空间                            内核空间
+------------------+          +------------------+
|    Application   |          |   XDP BPF Prog   |
|                  |          |   (运行在驱动中)  |
|  UMEM (mmap)     |<-------->|                  |
|  +------------+  |  共享内存 |   xsk_map        |
|  |  chunk[0]  |  |          |   (索引 queue_id) |
|  |  chunk[1]  |  |          +------------------+
|  |  ...       |  |
|  +------------+  |   四个 ring（mmap 映射）
|                  |
|  FILL ring    ---+---------> 内核（用于分配 RX 缓冲区）
|  COMPLETION ring <---------  内核（通知 TX 完成）
|  TX ring      ---+---------> 内核（发送帧）
|  RX ring      <-----------   内核（接收帧）
+------------------+
```

### 7.2 UMEM：用户态内存区

用户空间通过 `setsockopt(XDP_UMEM_REG)` 注册内存区域，UAPI 定义在 `include/uapi/linux/if_xdp.h:84`：

```c
// include/uapi/linux/if_xdp.h:84
struct xdp_umem_reg {
    __u64 addr;            // 用户空间内存起始地址（mmap 返回值）
    __u64 len;             // 总长度
    __u32 chunk_size;      // 每个帧的大小（通常 2048 或 4096 字节）
    __u32 headroom;        // 每帧头部保留空间
    __u32 flags;           // XDP_UMEM_UNALIGNED_CHUNK_FLAG 等
    __u32 tx_metadata_len; // TX 元数据长度
};
```

内核侧的 `xsk_buff_pool` 结构（`include/net/xsk_buff_pool.h:46`）管理 UMEM：

```c
// include/net/xsk_buff_pool.h:46
struct xsk_buff_pool {
    struct xsk_queue *fq;        // Fill queue（cacheline 对齐）
    struct xsk_queue *cq;        // Completion queue
    dma_addr_t *dma_pages;       // 每页的 DMA 地址
    struct xdp_buff_xsk *heads;  // 预分配的 xdp_buff_xsk 数组
    u64 chunk_mask;              // chunk 对齐掩码
    u32 chunk_size;
    u32 frame_len;               // 实际帧大小（chunk_size - headroom）
    bool uses_need_wakeup;       // 是否启用 NEED_WAKEUP 机制
    bool unaligned;              // 非对齐模式
    void *addrs;                 // UMEM 的内核虚拟地址映射
    struct xdp_buff_xsk *free_heads[]; // 空闲帧头池
};
```

`xdp_buff_xsk` 是 AF_XDP 专用的 xdp_buff 扩展（`include/net/xsk_buff_pool.h:25`）：

```c
// include/net/xsk_buff_pool.h:25
struct xdp_buff_xsk {
    struct xdp_buff xdp;       // 嵌入的 xdp_buff
    u8 cb[XSK_PRIV_MAX];       // 驱动私有数据（24 字节）
    dma_addr_t dma;            // 数据帧的 DMA 地址
    dma_addr_t frame_dma;      // 帧起始的 DMA 地址
    struct xsk_buff_pool *pool;
    struct list_head list_node;
} __aligned_largest;
```

### 7.3 四个 Ring 的职责

UAPI 中四个 ring 的偏移定义（`include/uapi/linux/if_xdp.h:110`）：

```c
// include/uapi/linux/if_xdp.h:110
#define XDP_PGOFF_RX_RING              0
#define XDP_PGOFF_TX_RING         0x80000000
#define XDP_UMEM_PGOFF_FILL_RING  0x100000000ULL
#define XDP_UMEM_PGOFF_COMPLETION_RING 0x180000000ULL
```

**四个 Ring 的作用：**

```
FILL Ring（用户 --> 内核）
    用户将空闲缓冲区地址写入此 ring，通知内核可以用这些地址接收数据包
    描述符类型：u64（UMEM 内的偏移地址）

RX Ring（内核 --> 用户）
    内核将收到的数据包描述符写入此 ring
    描述符：struct xdp_desc { addr, len, options }

TX Ring（用户 --> 内核）
    用户将待发送帧的描述符写入此 ring
    描述符：struct xdp_desc { addr, len, options }

COMPLETION Ring（内核 --> 用户）
    内核将已发送完成的帧地址写回，用户可以重用这些缓冲区
    描述符类型：u64（UMEM 内的偏移地址）
```

Ring 结构（`net/xdp/xsk_queue.h:16`）：

```c
// net/xdp/xsk_queue.h:16
struct xdp_ring {
    u32 producer ____cacheline_aligned_in_smp;
    u32 pad1     ____cacheline_aligned_in_smp; // 防 false sharing
    u32 consumer ____cacheline_aligned_in_smp;
    u32 pad2     ____cacheline_aligned_in_smp;
    u32 flags;
    u32 pad3     ____cacheline_aligned_in_smp;
};
```

producer 和 consumer 分别独占 cacheline，避免生产者-消费者互相导致 cache 失效。

### 7.4 xsk_socket 创建流程

用户空间创建 AF_XDP socket 的标准流程（对应 libxdp 的 `xsk_socket__create()`）：

```
1. socket(AF_XDP, SOCK_RAW, 0)
   --> xsk_create()
   --> 创建 xdp_sock 结构

2. setsockopt(fd, SOL_XDP, XDP_UMEM_REG, &umem_reg, ...)
   --> xsk_setsockopt() case XDP_UMEM_REG
   --> xdp_umem_create()：mmap 用户内存，建立 DMA 映射

3. setsockopt(fd, SOL_XDP, XDP_UMEM_FILL_RING, &ring_size, ...)
   setsockopt(fd, SOL_XDP, XDP_UMEM_COMPLETION_RING, &ring_size, ...)
   setsockopt(fd, SOL_XDP, XDP_RX_RING, &ring_size, ...)
   setsockopt(fd, SOL_XDP, XDP_TX_RING, &ring_size, ...)
   --> 为各 ring 分配内核内存（xsk_queue）

4. getsockopt(fd, SOL_XDP, XDP_MMAP_OFFSETS, ...)
   --> 获取各 ring 的 mmap 偏移

5. mmap(fd, ..., XDP_PGOFF_RX_RING) 等
   --> 将 ring 映射到用户空间（生产者/消费者指针共享）

6. bind(fd, &sxdp, sizeof(sxdp))
   --> xsk_bind()：绑定到特定网口 + 队列 ID
   --> xp_assign_dev()：建立 buff pool 与网卡队列的绑定
   --> 如果是 ZC 模式，调用 ndo_bpf(XDP_SETUP_XSK_POOL) 通知驱动

7. 加载 XDP BPF 程序（使用 bpf_redirect_map 到 xskmap）
   ip link set dev ethX xdp obj prog.o
```

`xsk_bind` 的核心逻辑（`net/xdp/xsk.c:1281`）：

```c
// net/xdp/xsk.c:1418
xs->pool = xp_create_and_assign_umem(xs, xs->umem);
err = xp_assign_dev(xs->pool, dev, qid, flags);
// 内部调用 ndo_bpf(XDP_SETUP_XSK_POOL) 通知驱动
// ZC 模式下驱动建立 DMA 映射，重建 RX ring
```

### 7.5 零拷贝模式（ZC）vs 拷贝模式

| 特性             | 零拷贝模式（ZC）               | 拷贝模式                      |
|------------------|-------------------------------|-------------------------------|
| 触发条件         | sxdp_flags |= XDP_ZEROCOPY     | 默认 / XDP_COPY               |
| DMA 目标         | 直接到 UMEM                   | 驱动内部缓冲区，再复制到 UMEM  |
| 需要驱动支持     | 是（NETDEV_XDP_ACT_XSK_ZEROCOPY）| 否                           |
| 内存来源         | xdp_buff_xsk.dma              | xsk_buff_alloc() + memcpy     |
| 内核代码路径     | xsk_rcv_zc()                  | __xsk_rcv()                   |
| 性能             | 最高（0 拷贝）                 | 较低（1 次拷贝）               |

零拷贝收包路径（`net/xdp/xsk.c:163`）：

```c
// net/xdp/xsk.c:163
static int xsk_rcv_zc(struct xdp_sock *xs, struct xdp_buff *xdp, u32 len)
{
    struct xdp_buff_xsk *xskb = container_of(xdp, struct xdp_buff_xsk, xdp);
    // 直接将 UMEM 地址写入 RX ring，不做数据拷贝
    err = __xsk_rcv_zc(xs, xskb, len, contd);
}
```

拷贝模式接收（`net/xdp/xsk.c:240`）：

```c
// net/xdp/xsk.c:240
static int __xsk_rcv(struct xdp_sock *xs, struct xdp_buff *xdp, u32 len)
{
    // 从 FILL ring 取一个空闲 UMEM 缓冲区
    xsk_xdp = xsk_buff_alloc(xs->pool);
    // 将数据从驱动缓冲区复制到 UMEM
    memcpy(xsk_xdp->data - meta_len, copy_from, rem);
    // 写入 RX ring
    __xsk_rcv_zc(xs, xskb, len, 0);
}
```

### 7.6 NEED_WAKEUP 机制

当内核和用户空间运行在同一 CPU 核上时，`XDP_USE_NEED_WAKEUP` 标志非常重要：

```c
// include/uapi/linux/if_xdp.h:27
#define XDP_USE_NEED_WAKEUP (1 << 3)
// 当驱动要休眠时，会在 FILL/TX ring 的 flags 字段设置：
#define XDP_RING_NEED_WAKEUP (1 << 0)
```

用户空间检查此 flag，若设置则通过 `poll()` 或 `sendto()` 唤醒驱动，避免忙轮询浪费 CPU。

---

## 8. XDP 与 TC BPF 的对比

### 8.1 挂载点对比

```
网卡 RX
  |
  +--[XDP]-- 驱动 NAPI poll（DMA 完成后）
  |           最早介入点，无 SKB
  |
  v
SKB 分配
  |
  v
TC ingress --[TC BPF cls_bpf / act_bpf]-- SKB 存在，可修改 L2-L4
  |
  v
协议栈（路由、netfilter）
  |
  v
TC egress  --[TC BPF]-- 发出前
  |
  v
网卡 TX
```

### 8.2 功能特性对比

| 特性                    | XDP                          | TC BPF                        |
|-------------------------|------------------------------|-------------------------------|
| 执行时机                | 驱动层（RX only）             | TC 层（RX + TX）               |
| 数据结构                | xdp_buff（无 SKB）            | sk_buff                        |
| 修改能力                | 仅 headroom/data/tail         | 完整 SKB 操作                  |
| 访问 socket/conntrack   | 不可（无 SKB）                | 可以                           |
| L7 数据访问             | 受限（需手动解析）             | 通过 skb helpers               |
| 性能                   | 最高（无 SKB 开销）            | 较高（SKB 已存在）             |
| 双向（ingress+egress）  | 仅 ingress（TX 可用 XDP_TX）   | 双向                           |
| 典型场景                | DDoS 丢包、LB、AF_XDP        | 流量整形、策略路由、NAT         |
| 修改包后 checksum 更新  | 需手动（bpf_l3_csum_replace） | 同左，但有更多辅助函数          |
| 连接追踪访问            | 不可                         | bpf_sk_lookup_tcp 等           |

### 8.3 选择建议

- **选 XDP**：需要最高性能丢包/转发；实现 DDoS 防护；需要 AF_XDP 零拷贝；负载均衡（hairpin）
- **选 TC BPF**：需要 TX 方向处理；需要访问连接状态；需要与内核路由/netfilter 协作；K8s 网络策略（Cilium 早期版本）

---

## 9. 典型应用场景

### 9.1 DDoS 防护（高速丢包）

```
XDP 程序示例逻辑（伪代码）：
    解析以太头 -> IPv4 头 -> 检查 src IP
    if src_ip 在黑名单 BPF map 中:
        return XDP_DROP  // 在驱动层丢弃，不消耗 CPU
    return XDP_PASS

性能：单核可达 20+ Mpps 丢包（Native XDP）
典型部署：Cloudflare Magic Transit, Facebook 开源防护系统
```

### 9.2 负载均衡（Facebook Katran）

```
架构：
Client --> [LB with XDP] --> Backend Server
                  |
                  +-- 解析 IP + TCP/UDP 头
                  +-- 根据 VIP + ECMP 选后端
                  +-- XDP_TX（hairpin）或 XDP_REDIRECT（另一网口）
                  +-- 修改目标 MAC/IP 实现 DSR 或 NAT

Katran 性能（Facebook 披露）：
  - 单核处理 >15 Mpps
  - 无需独占 CPU（与其他服务共存）
```

### 9.3 高速包处理（AF_XDP）

```c
// 用户空间收发包核心循环
while (running) {
    // 检查 RX ring 中是否有新包
    u32 rcvd = xsk_ring_cons__peek(&rx, BATCH_SIZE, &idx_rx);
    for (int i = 0; i < rcvd; i++) {
        const struct xdp_desc *desc = xsk_ring_cons__rx_desc(&rx, idx_rx++);
        u64 addr = desc->addr;
        u32 len  = desc->len;
        void *pkt = xsk_umem__get_data(umem->buffer, addr);
        // 直接访问原始以太帧，零拷贝
        process_packet(pkt, len);
        // 将地址放回 FILL ring
        *xsk_ring_prod__fill_addr(&fq, idx_fq++) = addr;
    }
    xsk_ring_cons__release(&rx, rcvd);
    xsk_ring_prod__submit(&fq, rcvd);
}
```

### 9.4 内核旁路与 DPDK 协作

XDP 可以与 DPDK 在同一系统共存：
- DPDK 独占部分队列处理高性能流量
- XDP 处理其余队列，保留内核网络栈功能
- 通过 XDP redirect 在两套系统间交换数据包

---

## 10. 驱动侧实现要点

### 10.1 i40e 驱动 ZC 实现

以 Intel i40e 网卡为例（`drivers/net/ethernet/intel/i40e/i40e_xsk.c`）：

**启用 AF_XDP 零拷贝池：**

```c
// drivers/net/ethernet/intel/i40e/i40e_xsk.c:82
static int i40e_xsk_pool_enable(struct i40e_vsi *vsi,
                                struct xsk_buff_pool *pool, u16 qid)
{
    // 1. DMA 映射 UMEM 的所有页面到设备
    err = xsk_pool_dma_map(pool, &vsi->back->pdev->dev, I40E_RX_DMA_ATTR);

    // 2. 标记该队列为 AF_XDP ZC 队列
    set_bit(qid, vsi->af_xdp_zc_qps);

    // 3. 关闭队列，重新分配 ZC 专用的 RX buffer（xdp_buff_xsk）
    i40e_queue_pair_disable(vsi, qid);
    i40e_realloc_rx_xdp_bi(vsi->rx_rings[qid], true);
    i40e_queue_pair_enable(vsi, qid);

    // 4. 唤醒 NAPI 开始接收
    i40e_xsk_wakeup(vsi->netdev, qid, XDP_WAKEUP_RX);
}
```

**ZC 模式下分配 RX 缓冲区（直接使用 UMEM 地址）：**

```c
// drivers/net/ethernet/intel/i40e/i40e_xsk.c:241
bool i40e_alloc_rx_buffers_zc(struct i40e_ring *rx_ring, u16 count)
{
    // 从 xsk_buff_pool 批量分配（实际是从 FILL ring 取地址）
    nb_buffs = xsk_buff_alloc_batch(rx_ring->xsk_pool, xdp, nb_buffs);
    while (i--) {
        // 获取 UMEM 缓冲区的 DMA 地址，写入 HW RX descriptor
        dma = xsk_buff_xdp_get_dma(*xdp);
        rx_desc->read.pkt_addr = cpu_to_le64(dma); // 告知网卡 DMA 目标
    }
}
```

**运行 XDP 程序（ZC 模式）：**

```c
// drivers/net/ethernet/intel/i40e/i40e_xsk.c:198
static int i40e_run_xdp_zc(struct i40e_ring *rx_ring, struct xdp_buff *xdp,
                             struct bpf_prog *xdp_prog)
{
    act = bpf_prog_run_xdp(xdp_prog, xdp);

    if (likely(act == XDP_REDIRECT)) {
        err = xdp_do_redirect(rx_ring->netdev, xdp, xdp_prog);
        // 若目标是 xskmap，xdp_buff_xsk.xdp 被直接传递，零拷贝
    }
    // ... 处理其他返回值
}
```

### 10.2 驱动支持 XDP 的最小要求

1. **实现 `ndo_bpf`**：处理 `XDP_SETUP_PROG` 命令（安装/卸载 XDP 程序）
2. **实现 `ndo_xdp_xmit`**：供 `XDP_REDIRECT` 到本网卡时调用（发送 xdp_frame）
3. **在 NAPI poll 中调用 `bpf_prog_run_xdp`**：收到数据包时执行 XDP 程序
4. **在 NAPI 末尾调用 `xdp_do_flush()`**：批量刷新 redirect 队列
5. **预留足够 headroom**：至少 `XDP_PACKET_HEADROOM`（256 字节）

```c
// XDP_PACKET_HEADROOM 定义（供 encapsulation 使用）
#define XDP_PACKET_HEADROOM 256
```

### 10.3 注册 XDP RX 队列信息

驱动在初始化 RX ring 时必须注册 `xdp_rxq_info`（`net/core/xdp.c:167`）：

```c
// net/core/xdp.c:167
int __xdp_rxq_info_reg(struct xdp_rxq_info *xdp_rxq,
                        struct net_device *dev, u32 queue_index,
                        unsigned int napi_id, u32 frag_size)
{
    xdp_rxq->dev = dev;
    xdp_rxq->queue_index = queue_index;
    xdp_rxq->frag_size = frag_size;
    xdp_rxq->reg_state = REG_STATE_REGISTERED;
}
```

然后注册内存模型（page_pool 或 XSK buff pool）：

```c
xdp_rxq_info_reg_mem_model(&xdp_rxq, MEM_TYPE_PAGE_POOL, page_pool);
// 或
xdp_rxq_info_reg_mem_model(&xdp_rxq, MEM_TYPE_XSK_BUFF_POOL, xsk_pool);
```

---

## 11. 性能调优

### 11.1 批处理（Batching）

XDP redirect 的性能关键之一是批处理。`XDP_BULK_QUEUE_SIZE = 16`（`include/net/xdp.h:319`），即每次最多批量入队 16 帧，在 `xdp_do_flush()` 时一次性提交。

```c
// include/net/xdp.h:319
#define XDP_BULK_QUEUE_SIZE  16
```

AF_XDP 发送侧的批量大小（`net/xdp/xsk.c:36`）：

```c
// net/xdp/xsk.c:36
#define TX_BATCH_SIZE 32
```

### 11.2 NAPI 轮询优化

- **Busy polling**：AF_XDP socket 支持 `SO_PREFER_BUSY_POLL` + `SO_BUSY_POLL`，让内核在同一 CPU 上忙轮询，避免中断/唤醒延迟
- **NAPI weight**：适当增加 NAPI budget（默认 64），允许每次 poll 处理更多包
- **IRQ 合并（coalescing）**：配合 `ethtool -C ethX rx-usecs 50` 减少中断频率

### 11.3 CPU 亲和性

```bash
# 绑定网卡 IRQ 到特定 CPU
echo 2 > /proc/irq/42/smp_affinity_list

# AF_XDP 应用程序绑定到同一 CPU（避免跨核通信）
taskset -c 1 ./xsk_app --iface eth0 --queue 0
```

### 11.4 UMEM 大小选择

```
UMEM chunk 大小建议：
  - 2048 字节：适合 <=1500 MTU 场景，内存效率高
  - 4096 字节：适合 jumbo frame 或 XDP_USE_SG（多 buffer 包）

FILL ring 大小：
  - 建议 >= 2 * RX ring 大小，确保内核始终有空闲缓冲区可用

完成 ring 大小：
  - 建议 >= TX ring 大小
```

### 11.5 NUMA 感知

```c
// 分配 UMEM 时应使用 NUMA 本地内存
void *umem_buf = mmap(NULL, umem_size,
                      PROT_READ | PROT_WRITE,
                      MAP_PRIVATE | MAP_ANONYMOUS | MAP_HUGETLB,
                      -1, 0);
// 使用大页（2M/1G）减少 TLB 压力
```

### 11.6 xdp_frame 批量回收

`xdp_return_frame_bulk` 利用 `xdp_frame_bulk` 结构批量回收，减少 page_pool 锁竞争：

```c
// include/net/xdp.h:320
struct xdp_frame_bulk {
    int count;
    netmem_ref q[XDP_BULK_QUEUE_SIZE]; // 批量队列
};

// 使用模式：
struct xdp_frame_bulk bq;
xdp_frame_bulk_init(&bq);
xdp_return_frame_bulk(xdpf, &bq);  // 积累
xdp_flush_frame_bulk(&bq);          // 统一回收
```

---

## 12. 相关源码目录文件一览

### 12.1 核心头文件

| 文件路径                                      | 内容                                    |
|-----------------------------------------------|-----------------------------------------|
| `include/net/xdp.h`                           | xdp_buff, xdp_frame, xdp_rxq_info 定义 |
| `include/net/xsk_buff_pool.h`                 | xsk_buff_pool, xdp_buff_xsk 定义        |
| `include/uapi/linux/if_xdp.h`                 | AF_XDP UAPI：sockaddr_xdp, xdp_umem_reg |
| `include/uapi/linux/bpf.h`                    | enum xdp_action 返回值定义               |
| `include/uapi/linux/if_link.h`                | XDP_FLAGS_SKB/DRV/HW_MODE 定义          |
| `include/uapi/linux/netdev.h`                 | netdev_xdp_act 能力枚举                 |
| `include/linux/netdevice.h`                   | netdev_bpf, ndo_bpf, xdp_features      |

### 12.2 核心实现文件

| 文件路径                                      | 内容                                    |
|-----------------------------------------------|-----------------------------------------|
| `net/core/xdp.c`                              | XDP 核心：内存管理、帧转换、rxq_info    |
| `net/core/filter.c`                           | xdp_do_redirect, xdp_do_flush           |
| `net/core/dev.c`                              | Generic XDP, bpf_prog_run_generic_xdp   |
| `net/xdp/xsk.c`                               | AF_XDP socket 实现                      |
| `net/xdp/xsk_buff_pool.c`                     | xsk buff pool 管理                      |
| `net/xdp/xdp_umem.c`                          | UMEM 注册/注销                          |
| `net/xdp/xsk_queue.c`                         | Ring 队列创建/销毁                      |
| `net/xdp/xsk_queue.h`                         | Ring 操作内联函数                       |
| `net/xdp/xskmap.c`                            | BPF_MAP_TYPE_XSKMAP 实现                |
| `kernel/bpf/devmap.c`                         | BPF_MAP_TYPE_DEVMAP 实现                |
| `kernel/bpf/cpumap.c`                         | BPF_MAP_TYPE_CPUMAP 实现                |

### 12.3 驱动实现示例

| 文件路径                                               | 内容                      |
|--------------------------------------------------------|---------------------------|
| `drivers/net/ethernet/intel/i40e/i40e_xsk.c`          | i40e AF_XDP ZC 实现       |
| `drivers/net/ethernet/intel/ixgbe/ixgbe_xsk.c`        | ixgbe AF_XDP ZC 实现      |
| `drivers/net/ethernet/mellanox/mlx5/core/en/xsk/`     | mlx5 AF_XDP 实现目录      |
| `drivers/net/ethernet/amazon/ena/ena_xdp.c`           | AWS ENA XDP 实现          |
| `drivers/net/virtio_net.c`                             | virtio_net XDP 实现       |
| `drivers/net/tun.c`                                    | TUN 设备 Generic XDP      |
| `drivers/net/veth.c`                                   | veth XDP 实现             |

### 12.4 测试与示例

| 文件路径                                        | 内容                        |
|-------------------------------------------------|-----------------------------|
| `samples/bpf/xdp_redirect_kern.c`              | XDP redirect 内核程序示例   |
| `samples/bpf/xdpsock_kern.c`                   | AF_XDP 内核侧示例           |
| `tools/testing/selftests/bpf/prog_tests/xdp*`  | XDP 自测试                  |
| `tools/testing/selftests/bpf/xsk_*.c`          | AF_XDP 自测试               |

---

## 13. 调试工具

### 13.1 bpftool

```bash
# 查看已加载的 XDP 程序
bpftool prog show type xdp

# 查看 devmap/xskmap/cpumap 内容
bpftool map dump id <map_id>

# 查看网卡上挂载的 XDP 程序
bpftool net show dev eth0

# 分析 XDP 程序的指令（JIT 输出）
bpftool prog dump jited id <prog_id>

# 查看 BTF 类型（用于 kfunc 调试）
bpftool btf dump id <btf_id>
```

### 13.2 xdp-tools / xdpdump

```bash
# 安装 xdp-tools（包含 xdpdump, xdp-loader, xdp-bench）
# https://github.com/xdp-project/xdp-tools

# xdp-loader：加载/卸载 XDP 程序（支持多程序链式挂载）
xdp-loader load eth0 prog.o
xdp-loader unload eth0 --all

# xdpdump：类似 tcpdump，但捕获 XDP 处理点的数据包
xdpdump -i eth0 --rx-capture entry    # 捕获 XDP 入口
xdpdump -i eth0 --rx-capture exit     # 捕获 XDP 出口（含决策）

# xdp-bench：XDP 性能基准测试
xdp-bench drop eth0     # 测试最大丢包性能
xdp-bench pass eth0     # 测试 pass 路径性能
```

### 13.3 perf 与 tracepoint

```bash
# 监控 XDP 异常（XDP_ABORTED）
perf stat -e xdp:xdp_exception -a sleep 5

# 监控 XDP redirect 事件
perf trace -e xdp:xdp_redirect -e xdp:xdp_redirect_err

# 所有 XDP tracepoints
ls /sys/kernel/debug/tracing/events/xdp/
# xdp_exception xdp_bulk_tx xdp_redirect xdp_redirect_err
# xdp_redirect_map xdp_redirect_map_err xdp_cpumap_kthread
# xdp_cpumap_enqueue xdp_devmap_xmit mem_disconnect mem_connect
```

### 13.4 ethtool 统计

```bash
# 查看 XDP 相关统计（驱动需支持）
ethtool -S eth0 | grep -i xdp
#   tx_xdp_pkts: 12345
#   rx_xdp_drop: 0
#   rx_xdp_redirect: 67890

# 查看 AF_XDP 统计（通过 getsockopt）
getsockopt(fd, SOL_XDP, XDP_STATISTICS, &stats, ...)
# rx_dropped, rx_invalid_descs, tx_invalid_descs
# rx_ring_full, rx_fill_ring_empty_descs
```

### 13.5 /sys 接口

```bash
# 查看网卡 XDP 特性支持
cat /sys/class/net/eth0/xdp_features
# 输出：NETDEV_XDP_ACT_BASIC|NETDEV_XDP_ACT_REDIRECT|...

# 查看 XDP 程序 ID（通过 ip 命令）
ip link show eth0 | grep xdp

# ip 命令安装/卸载 XDP
ip link set eth0 xdp obj prog.bpf.o sec xdp
ip link set eth0 xdp off
```

### 13.6 常见问题排查

| 问题                          | 排查方法                                                      |
|-------------------------------|---------------------------------------------------------------|
| XDP_REDIRECT 性能低            | 确认调用了 xdp_do_flush()，检查 devmap bulk 是否生效           |
| AF_XDP 包丢失                  | 检查 FILL ring 是否填满足够地址；查看 XDP_STATISTICS           |
| Generic XDP 性能差             | 确认驱动支持 Native XDP；检查 XDP_FLAGS_DRV_MODE               |
| AF_XDP ZC 模式不生效           | 确认网卡支持 NETDEV_XDP_ACT_XSK_ZEROCOPY；检查 XDP 程序是否加载 |
| XDP 程序安装失败               | 检查 headroom 是否足够；确认驱动实现了 ndo_bpf                 |
| xdp_do_flush 未调用导致丢包    | 开启 CONFIG_DEBUG_NET，会有 WARN_ONCE 提醒                    |

---

## 附录：关键数据结构关系图

```
struct net_device
    |
    +-- xdp_features (能力标志)
    +-- xdp_prog (Generic XDP 程序)
    +-- xdp_metadata_ops
    +-- _rx[queue_id].pool ---------> struct xsk_buff_pool
    |                                      |
    |                                      +-- fq (FILL ring)
    |                                      +-- cq (COMPLETION ring)
    |                                      +-- dma_pages[]
    |                                      +-- heads[] (xdp_buff_xsk[])
    |                                      +-- umem --> struct xdp_umem
    |                                                       |
    |                                                       +-- pgs[] (用户页面)
    |                                                       +-- addrs (虚拟地址)
    |
    +-- ndo_bpf()
    +-- ndo_xdp_xmit()


RX 处理流程中的数据结构：

    struct xdp_rxq_info
        |-- dev
        |-- queue_index
        |-- mem (xdp_mem_info: type + id)
        |-- frag_size
        (每个 RX ring 一个，NAPI 期间有效)

    struct xdp_buff (运行时)
        |-- data / data_end / data_meta / data_hard_start
        |-- rxq ---> xdp_rxq_info
        |-- frame_sz / flags
        (XDP 程序的输入参数)

    struct xdp_frame (跨上下文)
        |-- data / len / headroom / metasize
        |-- mem_type (不含 rxq 指针)
        |-- dev_rx (cpumap 用)
        (存储在 headroom 区域)
```

---

## 14. Generic XDP 深度解析

### 14.1 Generic XDP 的完整执行路径

Generic XDP 在 `net/core/dev.c` 中的 `do_xdp_generic()` 函数执行，该函数在 `netif_receive_skb_core()` 中被调用：

```
netif_receive_skb()
    |
    v
netif_receive_skb_core()  [net/core/dev.c:5970]
    |
    | if (static_branch_unlikely(&generic_xdp_needed_key))
    v
do_xdp_generic(rcu_dereference(skb->dev->xdp_prog), &skb)
    |
    v
netif_receive_generic_xdp(pskb, &xdp, xdp_prog)  [net/core/dev.c:5531]
    |
    +-- 检查 skb_is_redirected() -- 跳过再注入包
    +-- 确保 headroom >= XDP_PACKET_HEADROOM
    +-- 若 skb_cloned 或非线性，调用 skb_cow_data_for_xdp()
    |
    v
bpf_prog_run_generic_xdp(skb, &xdp, xdp_prog)  [net/core/dev.c:5403]
    |
    +-- 从 SKB 反向构造 xdp_buff（使用 skb->data_hard_start）
    +-- 运行 bpf_prog_run_xdp()
    +-- 将 xdp_buff 的修改同步回 SKB（adjust_head/tail）
    v
返回 act
```

关键代码段 `bpf_prog_run_generic_xdp`（`net/core/dev.c:5403`）：

```c
// net/core/dev.c:5403
u32 bpf_prog_run_generic_xdp(struct sk_buff *skb, struct xdp_buff *xdp,
                              const struct bpf_prog *xdp_prog)
{
    void *orig_data, *orig_data_end, *hard_start;
    struct netdev_rx_queue *rxqueue;
    u32 mac_len, frame_sz;
    __be16 orig_eth_type;
    u32 metalen, act;

    // 从 SKB 的 headroom 倒推 hard_start
    mac_len    = skb->data - skb_mac_header(skb);
    hard_start = skb->data - skb_headroom(skb);

    // SKB head area 必然有 skb_shared_info 的 tailroom
    frame_sz  = (void *)skb_end_pointer(skb) - hard_start;
    frame_sz += SKB_DATA_ALIGN(sizeof(struct skb_shared_info));

    rxqueue = netif_get_rxqueue(skb);
    xdp_init_buff(xdp, frame_sz, &rxqueue->xdp_rxq);
    xdp_prepare_buff(xdp, hard_start, skb_headroom(skb) - mac_len,
                     skb_headlen(skb) + mac_len, true);

    act = bpf_prog_run_xdp(xdp_prog, xdp);

    // 将 XDP 程序对 data/data_end 的修改同步回 SKB
    off = xdp->data - orig_data;
    if (off) {
        if (off > 0) __skb_pull(skb, off);
        else         __skb_push(skb, -off);
        skb->mac_header += off;
        skb_reset_network_header(skb);
    }
    return act;
}
```

### 14.2 Generic XDP 的局限性

Generic XDP 有以下已知限制，均来自内核注释（`net/core/dev.c:5580`）：

```
/* When doing generic XDP we have to bypass the qdisc layer and the
 * network taps in order to match in-driver-XDP behavior. This also means
 * that XDP packets are able to starve other packets going through a qdisc,
 * and DDOS attacks will be more effective. In-driver-XDP use dedicated TX
 * queues, so they do not have this starvation issue.
 */
```

**关键限制列表：**

1. **SKB 已分配**：在到达 Generic XDP hook 之前，SKB 分配已经发生，带来额外开销
2. **GRO 兼容性差**：Generic XDP 与 GRO（Generic Receive Offload）存在冲突，可能导致 GRO 被禁用
3. **不支持 AF_XDP ZC**：Generic XDP 不能配合 AF_XDP 零拷贝模式，因为没有 DMA 直接到 UMEM 的机会
4. **不支持 XDP_TX 队列隔离**：Generic XDP 的 XDP_TX 使用 qdisc 层的 TX 路径，而非专用 XDP TX 队列

### 14.3 Generic XDP 安装过程

Generic XDP 通过 `generic_xdp_install` 函数安装（`net/core/dev.c:6312`）：

```c
// net/core/dev.c:6312
static int generic_xdp_install(struct net_device *dev, struct netdev_bpf *xdp)
{
    struct bpf_prog *old = rtnl_dereference(dev->xdp_prog);

    switch (xdp->command) {
    case XDP_SETUP_PROG:
        rcu_assign_pointer(dev->xdp_prog, xdp->prog);
        if (old)
            bpf_prog_put(old);

        if (old && !xdp->prog)
            static_branch_dec(&generic_xdp_needed_key);  // 无程序时关掉 static key
        else if (!old && xdp->prog)
            static_branch_inc(&generic_xdp_needed_key);  // 安装时打开 static key
        break;
    }
}
```

`generic_xdp_needed_key` 是一个 `static_key`，只有当某个网卡安装了 Generic XDP 程序时才为 true。通过 `static_branch_unlikely()` 检查，保证无 Generic XDP 时零开销。

### 14.4 Generic XDP 与 netif_receive_skb 的集成

```c
// net/core/dev.c:5970（简化）
static int __netif_receive_skb_core(struct sk_buff **pskb, ...)
{
    // Generic XDP 检查：仅当有程序安装时才进入
    if (static_branch_unlikely(&generic_xdp_needed_key)) {
        ret = do_xdp_generic(rcu_dereference(skb->dev->xdp_prog), &skb);
        if (ret != XDP_PASS) {
            ret = NET_RX_DROP;
            goto out;
        }
    }
    // 继续正常协议栈处理
}
```

---

## 15. XDP BPF 辅助函数全解

### 15.1 包修改辅助函数

XDP 程序可通过以下辅助函数修改数据包：

**bpf_xdp_adjust_head**（`net/core/filter.c:3984`）

```c
// net/core/filter.c:3984
BPF_CALL_2(bpf_xdp_adjust_head, struct xdp_buff *, xdp, int, offset)
{
    // offset > 0: 向后移动 data 指针（缩小 headroom，增大包头）
    // offset < 0: 向前移动 data 指针（增大 headroom，缩小包头）
    void *xdp_frame_end = xdp->data_hard_start + sizeof(struct xdp_frame);
    void *data = xdp->data + offset;

    if (unlikely(data < xdp_frame_end ||   // 不能进入 xdp_frame 区域
                 data > xdp->data_end - ETH_HLEN))  // 至少保留以太头
        return -EINVAL;

    if (metalen)
        memmove(xdp->data_meta + offset, xdp->data_meta, metalen);
    xdp->data_meta += offset;
    xdp->data = data;
    return 0;
}
```

典型用途：
- `offset = -14`：增加 14 字节 headroom，添加新的以太头（用于 VXLAN 封装）
- `offset = +14`：剥掉以太头，将 data 移到 IP 层开始处

**bpf_xdp_adjust_tail**（`net/core/filter.c:4255`）

```c
// net/core/filter.c:4255
// offset > 0: 增大包尾（添加数据）
// offset < 0: 缩小包尾（截断数据）
BPF_CALL_2(bpf_xdp_adjust_tail, struct xdp_buff *, xdp, int, offset)
```

**bpf_xdp_adjust_meta**（`net/core/filter.c:4287`）

```c
// net/core/filter.c:4287
// 调整 data_meta 指针，为元数据腾出或释放空间
// offset < 0: 向前移动 data_meta，增加元数据空间
BPF_CALL_2(bpf_xdp_adjust_meta, struct xdp_buff *, xdp, int, offset)
{
    void *meta = xdp->data_meta + offset;
    unsigned long metalen = xdp->data - meta;

    if (xdp_data_meta_unsupported(xdp))
        return -ENOTSUPP;
    if (unlikely(meta < xdp_frame_end || meta > xdp->data))
        return -EINVAL;
    if (unlikely(xdp_metalen_invalid(metalen)))
        return -EACCES;

    xdp->data_meta = meta;
    return 0;
}
```

### 15.2 重定向辅助函数

**bpf_redirect**（`net/core/filter.c:2549`）

```c
// net/core/filter.c:2549
BPF_CALL_2(bpf_redirect, u32, ifindex, u64, flags)
{
    struct bpf_redirect_info *ri = bpf_net_ctx_get_ri();

    ri->flags = flags;
    ri->tgt_index = ifindex;

    return XDP_REDIRECT;   // 注意：XDP 程序需返回此值
}
```

**bpf_redirect_map**（`net/core/filter.c:4658`）

```c
// net/core/filter.c:4658
BPF_CALL_3(bpf_xdp_redirect_map, struct bpf_map *, map, u64, key, u64, flags)
{
    // 调用 map->ops->map_redirect()，由各 map 类型实现
    // devmap: dev_map_redirect()
    // cpumap: cpu_map_redirect()
    // xskmap: xsk_map_redirect()
    return map->ops->map_redirect(map, key, flags);
}
```

### 15.3 数据包读取辅助函数

XDP 程序可使用 `bpf_xdp_load_bytes`/`bpf_xdp_store_bytes` 访问非线性包（multi-buffer）：

```c
// 读取数据（支持跨 fragment 读取）
long bpf_xdp_load_bytes(struct xdp_buff *xdp, u32 offset,
                         void *buf, u32 len);

// 写入数据（支持跨 fragment 写入）
long bpf_xdp_store_bytes(struct xdp_buff *xdp, u32 offset,
                          void *buf, u32 len);
```

### 15.4 XDP 辅助函数完整列表

```
包修改类：
  bpf_xdp_adjust_head()    -- 移动 data 指针（封装/解封装）
  bpf_xdp_adjust_tail()    -- 调整包尾
  bpf_xdp_adjust_meta()    -- 调整元数据区域

重定向类：
  bpf_redirect()           -- 重定向到指定 ifindex
  bpf_redirect_map()       -- 重定向到 map 中的目标
  bpf_redirect_neigh()     -- 重定向（查询邻居表，填写 L2 头）

数据访问类：
  bpf_xdp_load_bytes()     -- 从包中读取任意位置数据
  bpf_xdp_store_bytes()    -- 向包中写入任意位置数据

校验和类：
  bpf_csum_diff()          -- 计算校验和增量
  bpf_l3_csum_replace()    -- 更新 L3 校验和
  bpf_l4_csum_replace()    -- 更新 L4 校验和

Map 操作类：
  bpf_map_lookup_elem()    -- 查找 BPF map（用于黑名单/计数器）
  bpf_map_update_elem()    -- 更新 BPF map
  bpf_map_delete_elem()    -- 删除 BPF map 条目

时间类：
  bpf_ktime_get_ns()       -- 获取单调时钟（nanoseconds）
  bpf_ktime_get_coarse_ns() -- 获取粗粒度时钟（性能更好）

Metadata kfuncs（需驱动支持）：
  bpf_xdp_metadata_rx_timestamp()  -- 读取硬件 RX 时间戳
  bpf_xdp_metadata_rx_hash()       -- 读取硬件计算的 RSS hash
  bpf_xdp_metadata_rx_vlan_tag()   -- 读取硬件剥离的 VLAN tag
```

---

## 16. BPF Maps 与 XDP：cpumap、devmap、xskmap 深度分析

### 16.1 BPF_MAP_TYPE_CPUMAP 深度分析

cpumap 是 XDP 中实现 CPU 间包传递的核心机制，定义在 `kernel/bpf/cpumap.c`。

**核心数据结构：**

```c
// kernel/bpf/cpumap.c:51
struct xdp_bulk_queue {
    void *q[CPU_MAP_BULK_SIZE];   // 批量队列，8个槽位（一个 cacheline）
    struct list_head flush_node;
    struct bpf_cpu_map_entry *obj;
    unsigned int count;
    local_lock_t bq_lock;
};

// kernel/bpf/cpumap.c:60
struct bpf_cpu_map_entry {
    u32 cpu;          // 目标 CPU
    int map_id;       // 反向引用 map ID

    // 每 CPU 的入队暂存区（生产侧）
    struct xdp_bulk_queue __percpu *bulkq;

    // 多生产者单消费者队列（kthread 消费）
    struct ptr_ring *queue;
    struct task_struct *kthread; // 目标 CPU 上运行的内核线程

    struct bpf_cpumap_val value;
    struct bpf_prog *prog; // 可选：在目标 CPU 上运行的第二级 XDP 程序
    struct gro_node gro;   // GRO 支持

    struct completion kthread_running;
    struct rcu_work free_work;
};
```

**cpumap 的工作流程：**

```
生产者 CPU（网卡驱动收包 CPU）：
    XDP 程序返回 XDP_REDIRECT
        |
        v
    cpu_map_enqueue(rcpu, xdpf, dev_rx)
        |
        +-- 获取 this_cpu_ptr(rcpu->bulkq)
        +-- 将 xdp_frame 追加到 bq->q[]
        +-- 若 bq->count == CPU_MAP_BULK_SIZE，立即 flush

    xdp_do_flush() 时：
        cpu_map_flush(lh_map)
            |
            v
        ptr_ring_produce_batched(rcpu->queue, bq->q, bq->count)
        // 将 xdp_frame 批量写入 lock-free ring
        // 通知消费者 kthread（wake_up_process）


消费者 kthread（目标 CPU 上运行）：
    cpu_map_kthread_run()  [kernel/bpf/cpumap.c:290]
        |
        v
    while (!kthread_should_stop() || !ring_empty) {
        // 1. 从 ptr_ring 批量取出帧
        n = __ptr_ring_consume_batched(rcpu->queue, frames, CPUMAP_BATCH)

        // 2. 可选：在目标 CPU 运行第二级 XDP 程序
        cpu_map_bpf_prog_run(rcpu, frames, skbs, &ret, &stats)

        // 3. 为 xdp_frame 构建 SKB
        __xdp_build_skb_from_frame(xdpf, skbs[i], xdpf->dev_rx)

        // 4. 通过 GRO 路径注入协议栈
        gro_receive_skb(&rcpu->gro, skbs[i])

        // 5. 定期 flush GRO
        cpu_map_gro_flush(rcpu, empty)
    }
```

**关键设计：** `CPU_MAP_BULK_SIZE = 8`（一个 cacheline），保证入队操作尽量在 cacheline 内完成。

**第二级 XDP 程序：** cpumap 支持在目标 CPU 上再次运行 XDP 程序（`BPF_XDP_CPUMAP` attach type），实现两级流水线处理：

```c
// kernel/bpf/cpumap.c:183
static int cpu_map_bpf_prog_run_xdp(struct bpf_cpu_map_entry *rcpu,
                                     void **frames, int n,
                                     struct xdp_cpumap_stats *stats)
{
    for (i = 0; i < n; i++) {
        struct xdp_frame *xdpf = frames[i];

        xdp_convert_frame_to_buff(xdpf, &xdp);  // xdp_frame -> xdp_buff
        act = bpf_prog_run_xdp(rcpu->prog, &xdp);

        switch (act) {
        case XDP_PASS:
            frames[nframes++] = xdpf;  // 继续送入协议栈
            break;
        case XDP_REDIRECT:
            xdp_do_redirect(xdpf->dev_rx, &xdp, rcpu->prog); // 再次重定向
            break;
        case XDP_DROP:
            xdp_return_frame(xdpf);
            break;
        }
    }
}
```

### 16.2 BPF_MAP_TYPE_DEVMAP 深度分析

devmap 用于将 XDP 帧转发到另一个网口，定义在 `kernel/bpf/devmap.c`。

**核心数据结构：**

```c
// kernel/bpf/devmap.c:57
struct xdp_dev_bulk_queue {
    struct xdp_frame *q[DEV_MAP_BULK_SIZE]; // 批量 TX 队列
    struct list_head flush_node;
    struct net_device *dev;        // 目标网卡
    struct net_device *dev_rx;     // 源网卡
    struct bpf_prog *xdp_prog;     // 目标网卡上的 egress XDP 程序
    unsigned int count;
    local_lock_t bq_lock;
};

// kernel/bpf/devmap.c:67
struct bpf_dtab_netdev {
    struct net_device *dev;     // 目标网卡（必须是第一个成员，供 tracepoint 使用）
    struct hlist_node index_hlist;
    struct bpf_prog *xdp_prog;  // 可选 egress XDP 程序
    struct rcu_head rcu;
    unsigned int idx;
    struct bpf_devmap_val val;
};
```

**devmap 批量发送流程：**

```
XDP_REDIRECT 到 devmap 时：
    dev_map_enqueue(dst, xdpf, dev_rx)
        |
        v
    __xdp_enqueue(dev, xdpf, dev_rx, dst->xdp_prog)
        |
        +-- 检查 NETDEV_XDP_ACT_NDO_XMIT 能力
        +-- bq_enqueue(dev, xdpf, dev_rx, xdp_prog)
            -- 获取 this_cpu_ptr(dev->xdp_bulkq)
            -- 追加到 bq->q[]
            -- 若满则立即 bq_xmit_all()

    xdp_do_flush() 时：
        __dev_flush(lh_dev)
            |
            v
        bq_xmit_all(bq, 0)
            |
            +-- 若有 egress XDP 程序，先对每帧运行程序
            +-- dev->netdev_ops->ndo_xdp_xmit(dev, bq->count, bq->q, 0)
            +-- 处理发送失败的帧（调用 xdp_return_frame）
```

**devmap 的 egress XDP 程序：** 从 Linux 5.8 起，devmap 支持在目标网卡的出口方向挂载 XDP 程序，实现完整的 XDP 流水线：

```
源网卡 ingress XDP --> devmap --> 目标网卡 egress XDP --> 目标网卡 TX
```

**devmap 广播（BPF_F_BROADCAST）：** 使用 `BPF_F_BROADCAST` 标志可将一个包复制转发给 devmap 中所有条目：

```c
// 发送到 map 中所有网口（广播）
bpf_redirect_map(&devmap, 0, BPF_F_BROADCAST);

// 发送到所有网口，但排除入口网口（防止环路）
bpf_redirect_map(&devmap, 0, BPF_F_BROADCAST | BPF_F_EXCLUDE_INGRESS);
```

内核实现在 `kernel/bpf/devmap.c:622` 的 `dev_map_enqueue_multi()`，通过克隆帧（`xdpf_clone`）向多个目标分发。

### 16.3 BPF_MAP_TYPE_XSKMAP 深度分析

xskmap 是 XDP 与 AF_XDP socket 之间的桥梁，定义在 `net/xdp/xskmap.c`。

**xskmap 条目结构：**

```c
// net/xdp/xskmap.c
struct xsk_map {
    struct bpf_map map;
    spinlock_t lock;
    struct xdp_sock __rcu *xsk_map[]; // per-queue AF_XDP socket 数组
};
```

**XSKMAP 重定向路径（最快路径）：**

```c
// net/core/filter.c:4414
static inline int __xdp_do_redirect_xsk(struct bpf_redirect_info *ri,
                                         const struct net_device *dev,
                                         struct xdp_buff *xdp,
                                         const struct bpf_prog *xdp_prog)
{
    void *fwd = ri->tgt_value;  // xdp_sock 指针

    // 直接传递 xdp_buff（不转换为 xdp_frame）
    // ZC 模式：xdp_buff 就是 xdp_buff_xsk，包含 UMEM DMA 地址
    err = __xsk_map_redirect(fwd, xdp);
    // 进入 net/xdp/xsk.c:xsk_rcv() -> xsk_rcv_zc()
}
```

xskmap 与 devmap/cpumap 的关键区别是：**xskmap 直接传递 `xdp_buff` 指针而非先转为 `xdp_frame`**，保留了零拷贝的可能性。

**xskmap 数组索引含义：** 通常按队列 ID 索引，即 `xskmap[queue_id]` 存放该队列对应的 AF_XDP socket。XDP 程序通过 `bpf_redirect_map(&xskmap, rx_queue_index, 0)` 将特定队列的包送到对应的用户空间应用。

### 16.4 三种 Map 对比表

```
特性对比：

                 CPUMAP          DEVMAP          XSKMAP
Key 含义        CPU 编号        ifindex         队列 ID
Value 含义      目标 CPU 配置   目标网卡配置    AF_XDP socket
帧格式          xdp_frame       xdp_frame       xdp_buff（ZC）
异步性          异步（kthread） 异步（flush）   同步（NAPI flush）
第二级 XDP      支持            支持（egress）  不支持
SKB 路径        是（kthread）   否              否
用途            CPU 均衡        网口转发        用户空间接收/发送
```

---

## 17. AF_XDP Rings 实现细节

### 17.1 Ring 内存布局与 mmap

AF_XDP 的四个 ring 均通过 `mmap` 映射到用户空间，内核侧使用 `vmalloc_user()` 分配（`net/xdp/xsk_queue.c:14`）：

```c
// net/xdp/xsk_queue.c:24
struct xsk_queue *xskq_create(u32 nentries, bool umem_queue)
{
    struct xsk_queue *q;
    size_t size;

    q = kzalloc_obj(*q);
    q->nentries  = nentries;
    q->ring_mask = nentries - 1;  // 快速取模：idx & ring_mask

    size = xskq_get_ring_size(q, umem_queue);
    size = PAGE_ALIGN(size);

    // vmalloc_user 分配：物理页连续，可被 mmap 到用户空间
    q->ring = vmalloc_user(size);
    q->ring_vmalloc_size = size;
    return q;
}
```

**Ring 内存结构：**

```
struct xdp_rxtx_ring（RX ring / TX ring）：
+------------------+
| struct xdp_ring  |  <-- ring header（含 producer/consumer/flags）
|  producer: u32   |
|  (pad, 64B)      |
|  consumer: u32   |
|  (pad, 64B)      |
|  flags: u32      |
|  (pad, 64B)      |
+------------------+
| desc[0]          |  <-- struct xdp_desc { addr, len, options }
| desc[1]          |
| ...              |
| desc[nentries-1] |
+------------------+

struct xdp_umem_ring（FILL ring / COMPLETION ring）：
+------------------+
| struct xdp_ring  |  <-- ring header
+------------------+
| desc[0]: u64     |  <-- UMEM 内偏移地址
| desc[1]: u64     |
| ...              |
+------------------+
```

### 17.2 Ring 操作原语（无锁实现）

Ring 操作通过 `net/xdp/xsk_queue.h` 中的内联函数实现，采用生产者/消费者模型：

**生产者侧（写入 ring）：**

```c
// xsk_queue.h（内联函数）
static inline int xskq_prod_reserve_desc(struct xsk_queue *q,
                                         u64 addr, u32 len, u32 flags)
{
    struct xdp_rxtx_ring *ring = (struct xdp_rxtx_ring *)q->ring;
    u32 idx;

    if (xskq_prod_is_full(q))  // 检查 ring 是否已满
        return -ENOBUFS;

    idx = q->cached_prod++ & q->ring_mask;
    ring->desc[idx].addr    = addr;
    ring->desc[idx].len     = len;
    ring->desc[idx].options = flags;
    return 0;
}

// 提交生产者位置（发布对消费者可见）
static inline void xskq_prod_submit(struct xsk_queue *q)
{
    smp_wmb();  // 确保 desc 写入在 producer 更新之前完成
    WRITE_ONCE(q->ring->producer, q->cached_prod);
}
```

**消费者侧（读取 ring）：**

```c
// xsk_queue.h（内联函数）
static inline bool xskq_cons_peek_desc(struct xsk_queue *q,
                                        struct xdp_desc *desc,
                                        struct xsk_buff_pool *pool)
{
    if (q->cached_cons == q->cached_prod) {
        // 缓存已空，从 ring 刷新
        q->cached_prod = READ_ONCE(q->ring->producer);
        smp_rmb();  // 确保 producer 更新在 desc 读取之前可见
    }

    if (q->cached_cons == q->cached_prod)
        return false;  // ring 确实为空

    *desc = q->ring->desc[q->cached_cons & q->ring_mask];
    return true;
}

// 释放消费者位置（通知生产者可以重用）
static inline void xskq_cons_release(struct xsk_queue *q)
{
    q->cached_cons++;
    WRITE_ONCE(q->ring->consumer, q->cached_cons);
}
```

### 17.3 Ring 操作的 Cache 优化策略

```
生产者（内核）写入 RX ring：
  1. 使用 cached_prod 局部变量追踪，不每次读 ring->producer
  2. 批量写入多个 desc 后，一次性更新 ring->producer
  3. smp_wmb() 保证 desc 内容先于 producer index 可见

消费者（用户空间）读取 RX ring：
  1. 使用 cached_cons/cached_prod 缓存 ring 状态
  2. 每次 peek 前检查缓存，不需要每次读 ring->producer
  3. smp_rmb() 确保读到最新 producer 后，desc 内容也是最新的

双方各自独占一个 cacheline（struct xdp_ring 中 producer/consumer 分开），
避免 false sharing 导致的 cache 颠簸。
```

### 17.4 XDP_RING_NEED_WAKEUP 的实现细节

`NEED_WAKEUP` 标志的设置时机（`net/xdp/xsk.c:46`）：

```c
// net/xdp/xsk.c:46
void xsk_set_rx_need_wakeup(struct xsk_buff_pool *pool)
{
    if (pool->cached_need_wakeup & XDP_WAKEUP_RX)
        return;  // 已设置，避免重复

    pool->fq->ring->flags |= XDP_RING_NEED_WAKEUP;  // 在 FILL ring 的 flags 中设置
    pool->cached_need_wakeup |= XDP_WAKEUP_RX;
}
EXPORT_SYMBOL(xsk_set_rx_need_wakeup);

void xsk_set_tx_need_wakeup(struct xsk_buff_pool *pool)
{
    rcu_read_lock();
    list_for_each_entry_rcu(xs, &pool->xsk_tx_list, tx_list) {
        xs->tx->ring->flags |= XDP_RING_NEED_WAKEUP;  // 在 TX ring 的 flags 中设置
    }
    rcu_read_unlock();
    pool->cached_need_wakeup |= XDP_WAKEUP_TX;
}
EXPORT_SYMBOL(xsk_set_tx_need_wakeup);
```

用户空间检查并响应：

```c
// 用户空间代码模式（来自 libbpf/xsk.c）
if (xsk_ring_prod__needs_wakeup(&umem->fq)) {
    // 内核休眠了，需要唤醒
    recvfrom(xsk_socket__fd(xsk), NULL, 0, MSG_DONTWAIT, NULL, NULL);
    // 或 poll(fds, nfds, timeout)
}

if (xsk_ring_prod__needs_wakeup(&xsk->tx)) {
    sendto(xsk_socket__fd(xsk), NULL, 0, MSG_DONTWAIT, NULL, 0);
}
```

---

## 18. AF_XDP 零拷贝发送路径

### 18.1 ZC 发送概述

AF_XDP 的发送路径分两种模式：

- **零拷贝驱动发送**：驱动实现了 `IFF_TX_SKB_NO_LINEAR`，直接用 UMEM 页面构建 SKB 引用（不复制数据）
- **普通发送**：将 UMEM 数据复制到新页面，通过 SKB 发送

### 18.2 ZC 发送核心流程

```
用户空间：
  1. 在 TX ring 填入 xdp_desc { addr (UMEM偏移), len }
  2. 调用 sendto()/poll() 触发发送

内核：
  xsk_sendmsg() / xsk_recvmsg()
      |
      v
  __xsk_sendmsg()  [net/xdp/xsk.c:1031]
      |
      | pool->cached_need_wakeup & XDP_WAKEUP_TX
      v
  xsk_generic_xmit() 或 xsk_wakeup()（驱动专用路径）
      |
      v
  __xsk_generic_xmit()  [net/xdp/xsk.c:908]
      |
      +-- xskq_cons_peek_desc() -- 从 TX ring 取帧描述符
      +-- xsk_cq_reserve_locked() -- 在 COMPLETION ring 预留空间
      +-- xsk_build_skb() -- 构建 SKB（ZC 或 copy 路径）
      +-- __dev_direct_xmit() -- 绕过 qdisc 直接发送
      +-- __xsk_tx_release() -- 释放 TX ring 消费位置
```

### 18.3 ZC SKB 构建（`xsk_build_skb_zerocopy`）

```c
// net/xdp/xsk.c:720
static struct sk_buff *xsk_build_skb_zerocopy(struct xdp_sock *xs,
                                               struct xdp_desc *desc)
{
    struct xsk_buff_pool *pool = xs->pool;
    u64 addr = desc->addr;
    void *buffer = xsk_buff_raw_get_data(pool, addr);

    // 分配只有 header 的 SKB（无 linear data）
    hr = max(NET_SKB_PAD, L1_CACHE_ALIGN(xs->dev->needed_headroom));
    skb = sock_alloc_send_skb(&xs->sk, hr, 1, &err);
    skb_reserve(skb, hr);

    // 将 UMEM 页面作为 frag 附加（不复制数据）
    page = pool->umem->pgs[addr >> PAGE_SHIFT];
    get_page(page);
    copy = min_t(u32, PAGE_SIZE - offset, len);
    skb_fill_page_desc(skb, i, page, offset, copy); // zero-copy: 引用页面

    skb->len       += len;
    skb->data_len  += len;
    skb->truesize  += ts;
    // 增加 sk_wmem_alloc，驱动发送后调用 destructor 归还
    refcount_add(ts, &xs->sk.sk_wmem_alloc);
}
```

### 18.4 TX 完成与 COMPLETION Ring

发送完成后，内核通过 `xsk_tx_completed()` 通知用户空间：

```c
// net/xdp/xsk.c:419
void xsk_tx_completed(struct xsk_buff_pool *pool, u32 nb_entries)
{
    // 向 COMPLETION ring 写入已完成的 UMEM 偏移地址
    xskq_prod_submit_n(pool->cq, nb_entries);
}
EXPORT_SYMBOL(xsk_tx_completed);
```

驱动在 TX 完成中断处理时调用此函数，将已发送帧的 UMEM 地址写回 COMPLETION ring，用户空间可以重新使用这些缓冲区。

### 18.5 TX 背压机制

AF_XDP 的发送背压通过 COMPLETION ring 空间控制：

```c
// net/xdp/xsk.c:935
// 在发送前必须在 COMPLETION ring 中预留空间
err = xsk_cq_reserve_locked(xs->pool);
if (err) {
    err = -EAGAIN;  // COMPLETION ring 满了，告知用户重试
    goto out;
}
```

这避免了任何发送侧缓冲：如果 COMPLETION ring 没有空间（意味着之前的帧还没被驱动处理完），发送操作会直接返回 `-EAGAIN`。

---

## 19. XDP 内存管理：page_pool 与 MEM_TYPE

### 19.1 内存类型枚举

XDP 支持多种内存后端，通过 `xdp_mem_type` 枚举区分：

```c
// include/net/xdp.h
enum xdp_mem_type {
    MEM_TYPE_PAGE_SHARED = 0, // 普通共享页（引用计数）
    MEM_TYPE_PAGE_ORDER0,     // order-0 页面（page_frag 或单页）
    MEM_TYPE_PAGE_POOL,       // page_pool 管理的页面（最常用）
    MEM_TYPE_XSK_BUFF_POOL,   // AF_XDP UMEM 页面
    MEM_TYPE_MAX,
};
```

### 19.2 page_pool 与 XDP 的集成

page_pool 是专为网络驱动设计的内存池，与 XDP 深度集成（`net/core/xdp.c`）：

```c
// net/core/xdp.c:323
if (type == MEM_TYPE_PAGE_POOL)
    page_pool_use_xdp_mem(allocator, mem_allocator_disconnect, mem);
```

**page_pool 的核心优势：**

```
+----------------------------------------+
|              page_pool                 |
|                                        |
|  per-CPU 快速分配路径（无锁）           |
|    alloc_pages_bulk_array_node()        |
|                                        |
|  DMA 映射缓存                           |
|    DMA 地址预映射，避免每包重新 map      |
|                                        |
|  skb_mark_for_recycle() 集成           |
|    SKB 释放时自动归还页面到 pool        |
|                                        |
|  IOVA 连续性                           |
|    支持 jumbo frame 的大块 DMA 分配     |
+----------------------------------------+
```

**page_pool 注册流程：**

```c
// 驱动初始化时注册 page_pool
int xdp_reg_page_pool(struct page_pool *pool)
{
    struct xdp_mem_info mem;
    return xdp_reg_mem_model(&mem, MEM_TYPE_PAGE_POOL, pool);
}

// 将注册的 pool 附加到 RX 队列
void xdp_rxq_info_attach_page_pool(struct xdp_rxq_info *xdp_rxq,
                                    const struct page_pool *pool)
{
    xdp_rxq->mem.type = MEM_TYPE_PAGE_POOL;
    xdp_rxq->mem.id   = pool->xdp_mem_id;
}
```

### 19.3 XDP 帧回收路径

XDP 帧根据 `mem_type` 走不同的回收路径（`net/core/xdp.c:433`）：

```c
// net/core/xdp.c:433
void __xdp_return(netmem_ref netmem, enum xdp_mem_type mem_type,
                  bool napi_safe, struct xdp_buff *xdp)
{
    switch (mem_type) {
    case MEM_TYPE_PAGE_POOL:
        // 还给 page_pool，直接回到 per-CPU 缓存
        page_pool_put_full_netmem(page_pool, netmem, napi_safe);
        break;
    case MEM_TYPE_PAGE_ORDER0:
        // 释放普通页面
        put_page(netmem_to_page(netmem));
        break;
    case MEM_TYPE_PAGE_SHARED:
        // 普通页面引用计数减 1
        page_frag_free(__netmem_address(netmem));
        break;
    case MEM_TYPE_XSK_BUFF_POOL:
        // 还给 AF_XDP UMEM 池
        xsk_buff_free(xdp);
        break;
    }
}
```

**批量回收优化：**

为了减少 page_pool 的锁竞争，XDP 提供批量回收接口：

```c
// 批量回收模式（减少 page_pool 锁争用）
struct xdp_frame_bulk bq;
xdp_frame_bulk_init(&bq);

// 多次入队
xdp_return_frame_bulk(xdpf1, &bq);
xdp_return_frame_bulk(xdpf2, &bq);
// ...

// 一次性刷新到 page_pool
xdp_flush_frame_bulk(&bq);
```

### 19.4 xdp_frame 复制（xdpf_clone）

当需要将同一帧发给多个目标时（如 devmap 广播），通过 `xdpf_clone` 复制：

```c
// net/core/xdp.c:860（简化）
struct xdp_frame *xdpf_clone(struct xdp_frame *xdpf)
{
    // 分配 order-0 页面作为新帧的载体
    struct page *page = dev_alloc_page();
    void *addr = page_to_virt(page);

    // 将原帧全部内容（包括 headroom + data）复制到新页面
    u32 totalsize = xdpf->headroom + xdpf->len;
    memcpy(addr, xdpf, totalsize);

    // 调整新帧的 data 指针
    nxdpf = addr;
    nxdpf->data    = addr + headroom;
    nxdpf->frame_sz = PAGE_SIZE;
    nxdpf->mem_type = MEM_TYPE_PAGE_ORDER0;

    return nxdpf;
}
```

---

## 20. XDP 元数据（Metadata）机制

### 20.1 元数据区域概述

XDP 支持在数据包前面的 `data_meta` 到 `data` 之间存储元数据，供协议栈或 TC BPF 程序读取：

```
+------------------+  <-- data_hard_start
|   headroom       |
+------------------+  <-- data_meta  (XDP 程序通过 bpf_xdp_adjust_meta 设置)
|   metadata       |  <-- 大小 = data - data_meta，最大 252 字节
+------------------+  <-- data
|   packet data    |
+------------------+  <-- data_end
```

元数据由 XDP 程序写入，可以被：
1. 后续的 TC BPF 程序通过 `skb->data_meta` 访问
2. XDP 程序通过 `xdp->data_meta` 直接读写

### 20.2 XDP 程序传递元数据示例

```c
// XDP 程序（内核侧）：将哈希值写入元数据
SEC("xdp")
int xdp_prog_with_meta(struct xdp_md *ctx)
{
    void *data     = (void *)(long)ctx->data;
    void *data_meta = (void *)(long)ctx->data_meta;

    // 向前扩展 meta 区域（4 字节）
    if (bpf_xdp_adjust_meta(ctx, -(int)sizeof(u32)))
        return XDP_PASS;

    data_meta = (void *)(long)ctx->data_meta;

    // 写入元数据（例如预计算的哈希）
    struct meta_info *meta = data_meta;
    meta->rx_hash = compute_hash(data);

    return XDP_PASS;
}

// TC BPF 程序（内核侧）：读取 XDP 写入的元数据
SEC("tc")
int tc_prog_read_meta(struct __sk_buff *skb)
{
    void *data_meta = (void *)(long)skb->data_meta;
    void *data      = (void *)(long)skb->data;

    if (data_meta + sizeof(struct meta_info) > data)
        return TC_ACT_OK;

    struct meta_info *meta = data_meta;
    u32 hash = meta->rx_hash;  // 读取 XDP 写入的哈希
    // 使用哈希做流量分类...
}
```

### 20.3 硬件元数据 kfunc（XDP Metadata kfuncs）

从 Linux 6.0 起，XDP 引入了基于 kfunc 的硬件元数据接口，允许 XDP 程序直接访问网卡硬件提供的元数据，而无需解析包头：

```c
// net/core/xdp.c:903
// 读取网卡硬件 RX 时间戳
__bpf_kfunc int bpf_xdp_metadata_rx_timestamp(const struct xdp_md *ctx,
                                               u64 *timestamp)
{
    return -EOPNOTSUPP;  // 默认不支持，由驱动覆盖
}

// net/core/xdp.c:925
// 读取网卡计算的 RSS 哈希（及类型）
__bpf_kfunc int bpf_xdp_metadata_rx_hash(const struct xdp_md *ctx,
                                          u32 *hash,
                                          enum xdp_rss_hash_type *rss_type)
{
    return -EOPNOTSUPP;  // 默认不支持，由驱动覆盖
}

// net/core/xdp.c:958
// 读取网卡剥离的 VLAN 标签
__bpf_kfunc int bpf_xdp_metadata_rx_vlan_tag(const struct xdp_md *ctx,
                                              __be16 *vlan_proto,
                                              u16 *vlan_tci)
{
    return -EOPNOTSUPP;  // 默认不支持，由驱动覆盖
}
```

驱动通过 `xdp_metadata_ops` 覆盖默认实现，注册方式（`net/core/xdp.c:993`）：

```c
// 驱动注册元数据操作
static int __init xdp_metadata_init(void)
{
    return register_btf_kfunc_id_set(BPF_PROG_TYPE_XDP,
                                      &xdp_metadata_kfunc_set);
}
late_initcall(xdp_metadata_init);
```

**元数据 kfunc 与传统方式对比：**

```
传统方式（解析包头）：                  kfunc 方式（直接读硬件元数据）：
  void *data = ctx->data;               u64 rx_ts;
  struct ethhdr *eth = data;            bpf_xdp_metadata_rx_timestamp(ctx, &rx_ts);
  struct iphdr  *ip  = data + 14;
  struct udphdr *udp = data + 14 + 20;
  u32 hash = jhash(ip, sizeof(*ip), 0); u32 hw_hash;
                                        bpf_xdp_metadata_rx_hash(ctx, &hw_hash,
  // 需要 CPU 计算 hash                         &rss_type);
  // 时间戳只能用 bpf_ktime_get_ns()    // 直接用网卡计算好的 hash 和时间戳
```

### 20.4 TX 元数据（发送端）

AF_XDP 发送路径也支持携带元数据（从 Linux 6.6 起），控制发送行为：

```c
// include/uapi/linux/if_xdp.h
struct xsk_tx_metadata {
    u64 flags;
    union {
        struct {
            __u16 csum_start;   // checksum 起始偏移
            __u16 csum_offset;  // checksum 写入偏移
        } request;
        struct {
            __u64 tx_timestamp; // 记录实际发送时间戳（TX completion 时回填）
        } completion;
    };
};

#define XDP_TXMD_FLAGS_CHECKSUM    (1 << 0)  // 请求硬件 checksum 卸载
#define XDP_TXMD_FLAGS_LAUNCH_TIME (1 << 1)  // 指定发送时间（hardware pacing）
```

---

## 21. XDP Multi-Buffer 支持

### 21.1 Multi-Buffer 背景

传统 XDP 假设每个帧都是连续的单个缓冲区。对于 TSO（TCP Segmentation Offload）、jumbo frame 或硬件分片的数据包，单缓冲区模型无法处理。

Linux 5.18 引入 **XDP Multi-Buffer** 支持，允许 XDP 处理跨多个 `skb_frag` 的非线性数据包。

### 21.2 Multi-Buffer 数据结构

通过 `xdp_buff` 的 `flags` 字段标记：

```c
// include/net/xdp.h
#define XDP_FLAGS_HAS_FRAGS    BIT(0)   // 帧有额外的 frags

// 检查 flags
static inline bool xdp_buff_has_frags(struct xdp_buff *xdp)
{
    return !!(xdp->flags & XDP_FLAGS_HAS_FRAGS);
}
```

额外的 fragments 存储在 `skb_shared_info` 中（复用 SKB 基础设施）：

```c
// 获取 multi-buffer 的 shared_info（在 tailroom 区域）
static inline struct skb_shared_info *
xdp_get_shared_info_from_buff(struct xdp_buff *xdp)
{
    return (struct skb_shared_info *)xdp_data_hard_end(xdp);
    // xdp_data_hard_end = data_hard_start + frame_sz - SKB_DATA_ALIGN(sizeof(skb_shared_info))
}
```

### 21.3 Multi-Buffer 帧的内存布局

```
单缓冲帧（普通 XDP）：
+------------------+  <-- data_hard_start
|   headroom       |
+------------------+  <-- data
|   帧数据（完整）  |
+------------------+  <-- data_end
|   tailroom       |
|  (skb_shared_info)| <-- nr_frags = 0
+------------------+

多缓冲帧（XDP Multi-Buffer）：
+------------------+  <-- data_hard_start
|   headroom       |
+------------------+  <-- data
|   第一个缓冲区数据|  <-- data_end
|（如 ETH+IP+TCP 头）|
+------------------+  <-- data_end（第一个 buf 结束）
|   tailroom       |
|  skb_shared_info |
|    nr_frags = 2  |  <-- 还有 2 个 fragments
|    frags[0] -----+---> 第二个缓冲区（payload 1）
|    frags[1] -----+---> 第三个缓冲区（payload 2）
+------------------+
```

### 21.4 Multi-Buffer 对驱动的要求

网卡需声明支持 `NETDEV_XDP_ACT_RX_SG` 能力，驱动须在 NAPI poll 中构建正确的 multi-buffer xdp_buff：

```c
// 驱动组装 multi-buffer（伪代码）
xdp_init_buff(&xdp, frame_sz, &rxq->xdp_rxq);
xdp_prepare_buff(&xdp, hard_start, headroom, first_buf_len, false);

if (has_more_fragments) {
    struct skb_shared_info *sinfo = xdp_get_shared_info_from_buff(&xdp);
    sinfo->xdp_frags_size = total_frag_len;
    xdp_buff_set_frags_flag(&xdp);

    for each frag {
        __skb_fill_page_desc(sinfo, frag_idx, frag_page, offset, len);
        sinfo->nr_frags++;
    }
}

act = bpf_prog_run_xdp(prog, &xdp);
```

### 21.5 AF_XDP 中的 Multi-Buffer 支持

AF_XDP 通过 `XDP_USE_SG` 标志（bind 时指定）启用 scatter-gather 模式。接收路径：

```c
// net/xdp/xsk.c:163（简化）
static int xsk_rcv_zc(struct xdp_sock *xs, struct xdp_buff *xdp, u32 len)
{
    struct xdp_buff_xsk *xskb = container_of(xdp, struct xdp_buff_xsk, xdp);
    u32 frags = xdp_buff_has_frags(xdp);

    if (likely(!frags)) {
        // 单缓冲：直接写入 RX ring
        return __xsk_rcv_zc(xs, xskb, len, 0);
    }

    // 多缓冲：需要多个 RX ring 条目（通过 XDP_PKT_CONTD 标志链接）
    contd = XDP_PKT_CONTD;
    num_desc = xdp_get_shared_info_from_buff(xdp)->nr_frags + 1;
    // 检查 RX ring 是否有足够空间
    if (xskq_prod_nb_free(xs->rx, num_desc) < num_desc) {
        xs->rx_queue_full++;
        return -ENOBUFS;
    }

    __xsk_rcv_zc(xs, xskb, len, XDP_PKT_CONTD);
    // 依次处理每个 fragment，最后一个用 contd=0 标记结束
}
```

---

## 22. DPDK vs XDP 性能深度对比

### 22.1 架构模型对比

```
DPDK 架构：
+----------------------------------+
|         用户空间进程              |
|                                  |
|   UIO/VFIO 驱动（内核模块）      |
|        |                         |
|   用户空间 PMD（驱动）            |
|        |                         |
|   轮询 RX 队列（busy poll）       |
|        |                         |
|   直接访问 NIC 寄存器/DMA         |
+----------------------------------+
   NIC （DPDK 独占）

优势：
  - 最低延迟（<0.5 us）
  - 最高吞吐（80+ Mpps/核）
  - 完全用户态，无上下文切换

劣势：
  - 独占网卡，无法与内核协作
  - 需要实现所有协议栈功能
  - 调试困难，缺乏内核工具支持


XDP/AF_XDP 架构：
+----------------------------------+
|         用户空间进程              |
|   (AF_XDP socket + UMEM)         |
|        |                         |
|   共享内存（UMEM 映射）            |
+-----|----------------------------+
      |  系统调用（sendto/poll）
+-----|----------------------------+
|     v     内核空间                |
|   AF_XDP socket layer            |
|        |                         |
|   XDP 驱动钩子（NAPI poll）       |
|        |                         |
|   DMA 直接到 UMEM（ZC）           |
+----------------------------------+
   NIC （与内核共享）

优势：
  - 无需独占网卡，与内核协作
  - 可利用内核路由/连接跟踪
  - 标准调试工具（perf, bpftool）
  - 安全模型好（内核验证 BPF 程序）

劣势：
  - 延迟略高（需系统调用唤醒）
  - 吞吐略低（~50 Mpps vs 80+ Mpps）
```

### 22.2 详细性能数据

| 测试场景 | DPDK (i40e, 25G) | Native XDP | AF_XDP ZC | Generic XDP |
|----------|-----------------|------------|-----------|-------------|
| 最大丢包（Mpps/核）| 80-100 | 20-25 | 40-50 | 3-5 |
| L3 转发延迟（P99） | 0.3-0.5 us | 1-2 us | 1-3 us | 5-10 us |
| 内存带宽占用 | 低（直接DMA） | 低（page_pool） | 极低（UMEM DMA） | 高（SKB开销） |
| CPU 占用（idle） | 高（忙轮询） | 低（中断驱动） | 可配置 | 低 |
| NUMA 感知 | 完全控制 | 依赖内核调度 | 可控制（UMEM分配） | 依赖内核 |

**测试条件说明：**
- 硬件：Intel E810（100G），Mellanox CX6（100G）
- 驱动：i40e（Intel）、mlx5（Mellanox）
- 数据来源：Linux 内核社区 Netdev 会议演讲、xdp-project.github.io

### 22.3 延迟分解分析

```
数据包延迟各阶段分解（单核，Native XDP，i40e 25G）：

  NIC RX DMA 完成          ~200 ns
  NAPI 调度延迟            ~50-200 ns（取决于中断配置）
  bpf_prog_run_xdp()       ~20-100 ns（取决于程序复杂度）
  XDP_PASS -> SKB 构建     ~200-500 ns（page_pool 分配）
  协议栈（IP+TCP）          ~1-3 us
  套接字队列唤醒            ~1-5 us
  用户空间 recvmsg()        ~200-500 ns

  总延迟（AF_XDP ZC）：     ~1-3 us（仅 DMA + NAPI + XDP + UMEM 写入）
  总延迟（传统内核栈）：     ~10-30 us
```

### 22.4 何时选择 XDP vs DPDK

**选择 XDP/AF_XDP 的场景：**

1. 需要与内核协议栈集成（路由、NAT、连接跟踪）
2. 需要内核安全模型（BPF 验证器）
3. 网卡需要处理多种流量（部分给内核，部分给应用）
4. 需要内核调试工具（perf, ftrace, bpftool）
5. 团队熟悉 Linux 内核编程而非 DPDK

**选择 DPDK 的场景：**

1. 延迟要求极苛刻（<1 us）
2. 吞吐量需求超出 XDP 能力（>50 Mpps/核）
3. 需要完全控制硬件资源分配
4. 运行在专用机器，网卡可独占使用
5. 团队有成熟的 DPDK 经验和生态支持

### 22.5 XDP 与 DPDK 协同工作

在大型部署中，XDP 和 DPDK 可以共同使用：

```
+---------+       +---------+
| Queue 0 |--XDP->| Kernel  |  处理控制面流量（SSH、管理流量）
| Queue 1 |--XDP->| Stack   |  BGP/OSPF 路由协议包
+---------+       +---------+
    |
+---------+       +---------+
| Queue 2 |DPDK-->| User App|  高速数据面（媒体流、金融交易）
| Queue 3 |DPDK-->| (DPDK)  |  需要极低延迟的流量
+---------+       +---------+
```

通过 `ethtool -L eth0 rx-flow-hash` 和 `ntuple` 规则将不同流量引导到不同队列。

---

## 23. 生产案例：Cloudflare、Facebook、Cilium

### 23.1 Cloudflare：魔法传输（Magic Transit）与 DDoS 防护

Cloudflare 的 DDoS 防护系统使用 XDP 在每个 PoP（接入点）进行高速丢包：

**架构：**
```
互联网 --> Cloudflare Edge Router
               |
               | 所有流量先到 XDP 过滤层
               v
         +------------------+
         |   XDP Drop Engine |
         |                  |
         | BPF Map: IP黑名单 |
         | BPF Map: 速率限制 |
         | BPF Map: 模式匹配 |
         +------------------+
               |
               | 合法流量通过
               v
         客户源站
```

**关键技术：**
- 使用 XDP_DROP 在驱动层拦截攻击流量，每核可达 20+ Mpps 丢包率
- BPF LPM trie map 进行 IP 前缀匹配（比传统防火墙快 10x）
- 使用 `BPF_MAP_TYPE_PERCPU_HASH` 进行无锁速率限制计数
- 通过 `bpf_ktime_get_coarse_ns()` 获取高精度时间戳做时间窗口统计

**开源成果：** Cloudflare 开源了 `xdpcap`（基于 XDP 的 tcpdump 替代品）和 `gorilla`（基于 XDP 的 DDoS 防护框架）。

### 23.2 Facebook/Meta：Katran 负载均衡

Katran 是 Facebook 开源的高性能 L4 负载均衡器，核心使用 XDP 实现：

**架构：**
```
客户端 --> Katran LB（XDP）
               |
               | 1. 解析 IP + TCP/UDP
               | 2. 通过 ECMP + consistent hashing 选后端
               | 3. 修改目标 IP/MAC（DSR 或 GUE 封装）
               | 4. XDP_TX（hairpin）或 XDP_REDIRECT
               v
         后端服务器集群
```

**Katran 的 XDP 程序核心逻辑：**

```c
// katran/lib/bpf/balancer_kern.c（简化伪代码）
SEC("xdp")
int balancer_ingress(struct xdp_md *ctx) {
    struct packet_description pd = {};

    // 1. 解析以太头、IP 头、TCP/UDP 头
    if (parse_packet(ctx, &pd) < 0)
        return XDP_PASS;

    // 2. 查找 VIP（虚拟 IP）
    struct vip_definition vip = {pd.dst, pd.port, pd.proto};
    struct vip_meta *vm = bpf_map_lookup_elem(&vip_map, &vip);
    if (!vm)
        return XDP_PASS;  // 非 VIP 流量，送给内核协议栈

    // 3. Consistent hashing 选后端
    u32 key = get_packet_hash(&pd, vm->flags);
    struct real_definition *real = bpf_map_lookup_elem(&ch_rings, &key);

    // 4. 修改目标地址 + 发送
    if (vm->flags & V6_DADDR)
        return encap_v6(ctx, real);
    else
        return modify_headers_and_tx(ctx, real);
}
```

**性能数据（Facebook 披露）：**
- 单核处理 >15 Mpps（Katran + XDP）
- 替换了此前的基于 IPVS 的方案，CPU 使用率降低 10x
- 全球部署在数千台机器上

### 23.3 Cilium：Kubernetes 网络策略

Cilium 是基于 BPF/XDP 的 Kubernetes 网络插件：

**XDP 在 Cilium 中的使用：**

```
Pod A <--> veth pair <--> TC BPF（ingress/egress）<--> Host Network
                               |
                               v
                    XDP on physical NIC（可选加速）
                         |
                         | XDP_REDIRECT to veth
                         v
                    对应 Pod 的 veth
```

Cilium 主要使用 TC BPF（而非 XDP）处理策略，因为需要访问连接跟踪状态。但在物理网卡上，Cilium 使用 XDP 加速：

1. **XDP 加速的 NodePort**：使用 XDP_REDIRECT 直接将 NodePort 流量转发到目标 Pod，绕过多层 iptables 规则
2. **XDP DDoS 防护**：使用 XDP_DROP 快速丢弃已知攻击流量
3. **Maglev 负载均衡**：使用 Maglev 一致性哈希算法通过 XDP 实现 L4 LB

### 23.4 微软 Azure：AccelNet 与 XDP

微软 Azure 的 SmartNIC 方案（AccelNet）使用 Offloaded XDP：

- FPGA 加速卡运行 XDP 程序的卸载版本
- 支持 SR-IOV + XDP 组合，每个 VM 独立的 XDP 程序
- 用于实现每租户的 QoS、ACL 策略在网卡层执行

### 23.5 VPP（Vector Packet Processing）集成

VPP 提供了与 AF_XDP 的集成接口：

```
AF_XDP app <--> UMEM <--> XDP BPF prog <--> NIC
    ^
    |
   VPP plugin（libxdp 封装）
```

允许 VPP 的高性能数据面通过 AF_XDP 零拷贝接收数据包，同时保持与内核的协作。

---

## 24. XDP 程序开发实战

### 24.1 最小化 XDP 程序框架

```c
// prog.kern.c - XDP 内核程序模板
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_endian.h>
#include <linux/if_ether.h>
#include <linux/ip.h>

// BPF map：IP 黑名单
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 65536);
    __type(key, __u32);       // IPv4 地址
    __type(value, __u8);      // 占位
} blocklist SEC(".maps");

SEC("xdp")
int xdp_firewall(struct xdp_md *ctx)
{
    void *data     = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;

    // 1. 解析以太头
    struct ethhdr *eth = data;
    if (eth + 1 > data_end)
        return XDP_DROP;

    if (eth->h_proto != bpf_htons(ETH_P_IP))
        return XDP_PASS;

    // 2. 解析 IP 头
    struct iphdr *ip = data + sizeof(*eth);
    if (ip + 1 > data_end)
        return XDP_DROP;

    // 3. 查黑名单
    __u32 src_ip = ip->saddr;
    if (bpf_map_lookup_elem(&blocklist, &src_ip))
        return XDP_DROP;

    return XDP_PASS;
}

char _license[] SEC("license") = "GPL";
```

### 24.2 带 XDP redirect 的完整程序

```c
// xdp_redirect.kern.c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

struct {
    __uint(type, BPF_MAP_TYPE_DEVMAP);
    __uint(max_entries, 256);
    __type(key, __u32);
    __type(value, struct bpf_devmap_val);
} tx_ports SEC(".maps");

SEC("xdp")
int xdp_redirect_prog(struct xdp_md *ctx)
{
    // 根据某些条件选择目标端口
    __u32 target_ifindex = 3; // 目标网口的 ifindex

    return bpf_redirect_map(&tx_ports, target_ifindex, XDP_PASS);
    // 若 target_ifindex 在 devmap 中则重定向，否则 fallback 到 XDP_PASS
}

char _license[] SEC("license") = "GPL";
```

### 24.3 AF_XDP 用户空间程序框架

```c
// afxdp_app.c - AF_XDP 用户空间程序
#include <xdp/xsk.h>
#include <xdp/libxdp.h>

#define NUM_FRAMES    4096
#define FRAME_SIZE    XSK_UMEM__DEFAULT_FRAME_SIZE  // 4096
#define RX_BATCH_SIZE 64

struct xsk_socket_info {
    struct xsk_ring_cons rx;
    struct xsk_ring_prod tx;
    struct xsk_ring_prod fq;
    struct xsk_ring_cons cq;
    struct xsk_umem     *umem;
    struct xsk_socket   *xsk;
    void                *umem_area;
    u64                  umem_frame_addr[NUM_FRAMES];
    u32                  umem_frame_free;
};

// 初始化 UMEM
static int xsk_configure_umem(struct xsk_socket_info *xsk,
                               void *buffer, u64 size)
{
    struct xsk_umem_config cfg = {
        .fill_size      = XSK_RING_PROD__DEFAULT_NUM_DESCS * 2,
        .comp_size      = XSK_RING_CONS__DEFAULT_NUM_DESCS,
        .frame_size     = FRAME_SIZE,
        .frame_headroom = XSK_UMEM__DEFAULT_FRAME_HEADROOM,
        .flags          = 0,
    };

    return xsk_umem__create(&xsk->umem, buffer, size,
                             &xsk->fq, &xsk->cq, &cfg);
}

// 初始化 XDP socket
static int xsk_configure_socket(struct xsk_socket_info *xsk,
                                  const char *ifname, u32 queue_id)
{
    struct xsk_socket_config cfg = {
        .rx_size        = XSK_RING_CONS__DEFAULT_NUM_DESCS,
        .tx_size        = XSK_RING_PROD__DEFAULT_NUM_DESCS,
        .xdp_flags      = XDP_FLAGS_UPDATE_IF_NOEXIST,
        .bind_flags     = XDP_ZEROCOPY,  // 零拷贝模式
        .libbpf_flags   = 0,
    };

    return xsk_socket__create(&xsk->xsk, ifname, queue_id,
                               xsk->umem, &xsk->rx, &xsk->tx, &cfg);
}

// 主收包循环
static void rx_and_process(struct xsk_socket_info *xsk)
{
    unsigned int stock_frames;
    u32 idx_rx = 0, idx_fq = 0;
    unsigned int rcvd;

    // 检查是否有新数据包
    rcvd = xsk_ring_cons__peek(&xsk->rx, RX_BATCH_SIZE, &idx_rx);
    if (!rcvd) {
        // 检查是否需要唤醒内核（NEED_WAKEUP 机制）
        if (xsk_ring_prod__needs_wakeup(&xsk->fq))
            recvfrom(xsk_socket__fd(xsk->xsk), NULL, 0,
                     MSG_DONTWAIT, NULL, NULL);
        return;
    }

    // 预填充 FILL ring（保证内核有空缓冲区）
    stock_frames = xsk_prod_nb_free(&xsk->fq, xsk->umem_frame_free);
    if (stock_frames > 0) {
        u32 reserved = xsk_ring_prod__reserve(&xsk->fq, stock_frames, &idx_fq);
        for (u32 i = 0; i < reserved; i++) {
            u64 addr = xsk->umem_frame_addr[--xsk->umem_frame_free];
            *xsk_ring_prod__fill_addr(&xsk->fq, idx_fq++) = addr;
        }
        xsk_ring_prod__submit(&xsk->fq, reserved);
    }

    // 处理收到的数据包
    for (u32 i = 0; i < rcvd; i++) {
        const struct xdp_desc *desc;
        void *pkt;

        desc = xsk_ring_cons__rx_desc(&xsk->rx, idx_rx++);
        pkt  = xsk_umem__get_data(xsk->umem_area, desc->addr);

        // 处理原始以太帧（零拷贝）
        process_packet(pkt, desc->len);

        // 将缓冲区地址放回可用池
        xsk->umem_frame_addr[xsk->umem_frame_free++] =
            xsk_umem__extract_addr(desc->addr);
    }

    xsk_ring_cons__release(&xsk->rx, rcvd);
}
```

### 24.4 使用 libbpf 加载 XDP 程序

```c
// 通过 libbpf 加载并附加 XDP 程序
#include <bpf/libbpf.h>

struct bpf_object *obj;
struct bpf_program *prog;
struct bpf_link *link;

// 加载 BPF 目标文件
obj = bpf_object__open("prog.kern.bpf.o");
bpf_object__load(obj);

// 找到 XDP 程序段
prog = bpf_object__find_program_by_name(obj, "xdp_firewall");

// 附加到指定网口（推荐使用 XDP link，支持多程序）
link = bpf_program__attach_xdp(prog, ifindex);
// 或通过 ip 命令：ip link set eth0 xdp obj prog.kern.bpf.o sec xdp

// 操作 BPF map
struct bpf_map *map = bpf_object__find_map_by_name(obj, "blocklist");
int map_fd = bpf_map__fd(map);
u32 blocked_ip = inet_addr("1.2.3.4");
u8 val = 1;
bpf_map_update_elem(map_fd, &blocked_ip, &val, BPF_ANY);
```

### 24.5 XDP 程序调试技巧

```c
// 技巧 1：使用 bpf_trace_printk 调试（仅用于开发，性能差）
char fmt[] = "XDP got pkt: len=%d\n";
bpf_trace_printk(fmt, sizeof(fmt), (data_end - data));
// 输出在 /sys/kernel/debug/tracing/trace_pipe

// 技巧 2：使用 BPF ringbuf 高效事件上报
struct {
    __uint(type, BPF_MAP_TYPE_RINGBUF);
    __uint(max_entries, 1 << 12);
} events SEC(".maps");

struct event {
    __u32 src_ip;
    __u16 src_port;
    __u8  action;
};

SEC("xdp")
int xdp_trace(struct xdp_md *ctx) {
    struct event *e = bpf_ringbuf_reserve(&events, sizeof(*e), 0);
    if (e) {
        e->src_ip   = ip->saddr;
        e->src_port = udp->source;
        e->action   = XDP_DROP;
        bpf_ringbuf_submit(e, 0);
    }
    return XDP_DROP;
}

// 技巧 3：通过 XDP_ABORTED 触发 tracepoint 调试
if (unlikely(some_error_condition))
    return XDP_ABORTED;  // 会触发 xdp:xdp_exception tracepoint
// 监控：perf stat -e xdp:xdp_exception -a
```

---

## 25. 内核版本演进与功能时间线

### 25.1 XDP 功能演进时间线

```
版本       发布时间    关键功能
-------    --------    --------------------------------------------------------
4.8        2016-10     XDP 基础框架引入（native XDP, XDP_DROP, XDP_TX, XDP_PASS）
4.9        2017-01     XDP_REDIRECT 支持；devmap 类型
4.11       2017-05     cpumap 类型（CPU 间重定向）
4.13       2017-09     xskmap 类型；AF_XDP 基础框架
4.18       2018-08     AF_XDP 零拷贝模式（ZC）正式支持；XDP metadata
5.1        2019-05     bpf_xdp_adjust_tail() 支持增大包
5.3        2019-09     NEED_WAKEUP 机制
5.4        2019-11     devmap 支持每条目 egress XDP 程序
5.6        2020-03     devmap 广播（BPF_F_BROADCAST）
5.8        2020-08     XDP TX 批处理接口（xdp_frame_bulk）
5.9        2020-10     cpumap 支持第二级 XDP 程序（BPF_XDP_CPUMAP）
5.12       2021-04     AF_XDP 多消费者模式（XDP_SHARED_UMEM）
5.17       2022-03     devmap DEVMAP_HASH 类型
5.18       2022-05     XDP Multi-Buffer 支持（XDP_FLAGS_HAS_FRAGS）
6.0        2022-10     XDP Metadata kfuncs（硬件元数据直接访问）
6.1        2022-12     AF_XDP 多生产者 TX（xsk_tx_list）
6.6        2023-10     AF_XDP TX 元数据（checksum offload, launch time）
6.8        2024-03     XDP link（支持多程序链式执行）
6.9        2024-05     XDP 多程序 dispatcher（libxdp 集成）
```

### 25.2 各版本关键变化详解

**Linux 4.8（2016）- XDP 诞生**

- 核心设计者：Jesper Dangaard Brouer（Red Hat）、Brenden Blanco（PLUMgrid）
- 首个支持驱动：mlx4（Mellanox）
- 引入 `xdp_buff`、`bpf_prog_run_xdp`、`XDP_PASS/DROP/TX`

**Linux 4.9（2017）- redirect 机制**

- 引入 `XDP_REDIRECT` + `bpf_redirect()`
- `BPF_MAP_TYPE_DEVMAP`：实现网口间转发
- 关键贡献者：Tom Herbert（Barefoot Networks）

**Linux 4.18（2018）- AF_XDP 框架**

- 完整的 AF_XDP socket 框架（UMEM, 4 rings）
- ZC 路径初步支持（需驱动配合）
- 关键贡献者：Björn Töpel、Magnus Karlsson（Intel）

**Linux 5.9（2020）- cpumap 第二级 XDP**

```c
// 配置 cpumap 携带 XDP 程序
struct bpf_cpumap_val val = {
    .qsize        = 2048,
    .bpf_prog.fd  = prog_fd,  // 目标 CPU 上运行的 XDP 程序 fd
};
bpf_map_update_elem(cpumap_fd, &cpu_id, &val, 0);
```

**Linux 5.18（2022）- Multi-Buffer**

- 支持跨多个缓冲区的非线性数据包
- 引入 `XDP_FLAGS_HAS_FRAGS`、`xdp_get_shared_info_from_buff()`
- 使能了对 jumbo frame 和 TSO 的 XDP 处理

**Linux 6.0（2022）- Metadata kfuncs**

- 引入基于 BTF/kfunc 的硬件元数据接口
- 注册机制：`register_btf_kfunc_id_set(BPF_PROG_TYPE_XDP, ...)`
- 驱动可覆盖 `bpf_xdp_metadata_rx_timestamp` 等接口

### 25.3 当前（6.x）支持 Native XDP 的主要驱动

| 驱动文件 | 网卡系列 | ZC 支持 | Multi-buf |
|----------|----------|---------|-----------|
| `drivers/net/ethernet/intel/i40e/` | Intel X710/XL710 | 是 | 是 |
| `drivers/net/ethernet/intel/ixgbe/` | Intel X540/X550 | 是 | 部分 |
| `drivers/net/ethernet/intel/ice/` | Intel E810 | 是 | 是 |
| `drivers/net/ethernet/mellanox/mlx5/` | Mellanox CX4/5/6 | 是 | 是 |
| `drivers/net/ethernet/amazon/ena/` | AWS ENA | 是 | 是 |
| `drivers/net/ethernet/broadcom/bnxt/` | Broadcom BCM57xxx | 是 | 是 |
| `drivers/net/virtio_net.c` | virtio-net (KVM) | 是 | 是 |
| `drivers/net/veth.c` | veth (容器网络) | 是 | 是 |
| `drivers/net/tun.c` | TUN/TAP | 否（Generic） | 否 |

### 25.4 未来展望

**正在开发的功能（来自 netdev 邮件列表和 RFC patch）：**

1. **XDP 程序链（Multi-prog）**：允许在同一网口串联多个 XDP 程序，已通过 `bpf_link` 框架支持，`libxdp` 提供用户态管理
2. **AF_XDP TX 时间戳精度提升**：基于 PTP 的硬件发送时间精确控制
3. **XDP 与 io_uring 集成**：允许用户态通过 io_uring 接口高效收发 AF_XDP 数据包，减少系统调用
4. **Per-CPU devmap**：避免 devmap 中的跨 CPU 竞争，进一步提升 redirect 性能
5. **XDP 程序与 P4 编译器集成**：允许 P4 描述的包处理逻辑自动编译为 XDP BPF 程序

---

## 附录 A：关键数据结构关系图（完整版）

```
struct net_device
    |
    +-- xdp_features (能力标志)
    +-- xdp_prog (Generic XDP 程序)
    +-- xdp_metadata_ops
    +-- _rx[queue_id].pool ---------> struct xsk_buff_pool
    |                                      |
    |                                      +-- fq (FILL ring)
    |                                      +-- cq (COMPLETION ring)
    |                                      +-- dma_pages[]
    |                                      +-- heads[] (xdp_buff_xsk[])
    |                                      +-- umem --> struct xdp_umem
    |                                                       |
    |                                                       +-- pgs[] (用户页面)
    |                                                       +-- addrs (虚拟地址)
    |
    +-- ndo_bpf()
    +-- ndo_xdp_xmit()


RX 处理流程中的数据结构：

    struct xdp_rxq_info
        |-- dev
        |-- queue_index
        |-- mem (xdp_mem_info: type + id)
        |-- frag_size
        (每个 RX ring 一个，NAPI 期间有效)

    struct xdp_buff (运行时)
        |-- data / data_end / data_meta / data_hard_start
        |-- rxq ---> xdp_rxq_info
        |-- frame_sz / flags
        (XDP 程序的输入参数)

    struct xdp_frame (跨上下文)
        |-- data / len / headroom / metasize
        |-- mem_type (不含 rxq 指针)
        |-- dev_rx (cpumap 用)
        (存储在 headroom 区域)
```

## 附录 B：XDP 完整调用栈（Native XDP）

```
CPU 收到硬件中断（或 NAPI 轮询触发）
    |
    v
驱动 NAPI poll 函数（e.g. i40e_napi_poll）
    |
    v
i40e_clean_rx_irq()  或同等函数
    |
    +-- xsk_buff_alloc_batch() 或 page_pool alloc（取决于队列是否绑定了 xsk pool）
    +-- DMA 完成，数据已在缓冲区
    +-- xdp_init_buff(&xdp, ...)
    +-- xdp_prepare_buff(&xdp, ...)
    |
    v
bpf_prog_run_xdp(prog, &xdp)
    |-- __bpf_prog_run(prog, xdp, BPF_DISPATCHER_FUNC(xdp))
    |   [JIT 编译后的 BPF 机器码在此运行]
    |
    v
返回 act（XDP_DROP/PASS/TX/REDIRECT/ABORTED）
    |
    +-- XDP_DROP:
    |       xdp_return_buff(&xdp)  --> 归还缓冲区到 page_pool 或 xsk_pool
    |
    +-- XDP_PASS:
    |       build_skb(data_hard_start, frame_sz)  --> 分配 SKB
    |       skb_reserve(skb, data - hard_start)
    |       __skb_put(skb, data_end - data)
    |       skb_mark_for_recycle(skb)  --> 注册 page_pool 回收
    |       napi_gro_receive(napi, skb) 或 netif_receive_skb(skb)
    |
    +-- XDP_TX:
    |       i40e_xmit_xdp_ring(xdp, xdp_ring)  --> 直接写入本网口 TX ring
    |
    +-- XDP_REDIRECT:
    |       xdp_do_redirect(dev, &xdp, prog)
    |           --> __xdp_do_redirect_xsk()   [XSKMAP]
    |           --> dev_map_enqueue()          [DEVMAP]
    |           --> cpu_map_enqueue()          [CPUMAP]
    |       在 NAPI 结尾：xdp_do_flush()
    |
    +-- XDP_ABORTED:
            trace_xdp_exception(dev, prog, act)
            xdp_return_buff(&xdp)
```

## 附录 C：AF_XDP 数据包生命周期（零拷贝模式）

```
用户空间预分配 UMEM（mmap 大页）
    |
    | setsockopt(XDP_UMEM_REG)
    v
内核建立 UMEM 的物理页 DMA 映射
    |
    | 用户写 FILL ring：填入空闲帧地址
    v

------ 收包路径 ------
驱动从 FILL ring 取地址，设置 HW RX descriptor
    |  （告知网卡 DMA 目标地址）
    v
网卡 DMA 到 UMEM 地址（物理地址，无拷贝）
    |
    v
驱动 NAPI poll：收到 DMA 完成
    |-- 构造 xdp_buff_xsk（xdp.data 指向 UMEM）
    |-- 运行 XDP 程序：bpf_prog_run_xdp()
    |-- XDP 程序 return XDP_REDIRECT
    |-- xdp_do_redirect() -> __xsk_map_redirect()
    |-- xsk_rcv_zc()：计算 UMEM 偏移，写入 RX ring
    |-- xdp_do_flush() -> __xsk_map_flush() -> xsk_flush()
    v
xsk_flush()：更新 RX ring producer，通知用户空间
    |
    v
用户空间 poll/recvfrom 唤醒
    |-- xsk_ring_cons__peek(&rx, ...)
    |-- xsk_ring_cons__rx_desc() 读取 {addr, len}
    |-- xsk_umem__get_data() 直接访问帧（无拷贝！）
    |-- 处理数据包
    |-- xsk_ring_cons__release() 释放 RX ring 条目
    v
用户把地址写回 FILL ring（循环使用）

------ 发包路径（ZC）------
用户写 TX ring：{addr, len}（UMEM 内数据已准备好）
    |
    | sendto()/poll()
    v
xsk_sendmsg() -> __xsk_generic_xmit()
    |-- xsk_build_skb_zerocopy()：构建 SKB 引用 UMEM 页面（无拷贝）
    |-- __dev_direct_xmit()：发送 SKB
    |-- 网卡 DMA 直接读取 UMEM 数据发出
    v
TX 完成中断：xsk_tx_completed()
    |-- 写入 COMPLETION ring：{addr}
    v
用户从 COMPLETION ring 取地址，重新加入可用池
```

---

*由 Claude Code 分析生成*

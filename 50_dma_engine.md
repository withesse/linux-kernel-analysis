# Linux 内核 DMA Engine 框架深度分析

> 基于 Linux Kernel 源码（主分支，commit 8a30aeb0d 附近）
> 核心文件：`include/linux/dmaengine.h`、`drivers/dma/dmaengine.c`、
> `drivers/dma/virt-dma.h`、`drivers/dma/pl330.c`、
> `crypto/async_tx/async_memcpy.c`、`crypto/async_tx/async_xor.c`

---

## 目录

1. [框架概览与设计目标](#1-框架概览与设计目标)
2. [整体架构](#2-整体架构)
3. [核心数据结构](#3-核心数据结构)
4. [DMA 传输类型](#4-dma-传输类型)
5. [dma_device 操作集](#5-dma_device-操作集)
6. [提交流程：dmaengine_submit 到 dma_async_issue_pending](#6-提交流程dmaengine_submit-到-dma_async_issue_pending)
7. [DMA Cookie 机制](#7-dma-cookie-机制)
8. [Slave DMA（外设 DMA）](#8-slave-dma外设-dma)
9. [virt-dma：虚拟通道抽象层](#9-virt-dma虚拟通道抽象层)
10. [async_tx API：RAID 加速](#10-async_tx-apiraid-加速)
11. [设备树 DMA Binding](#11-设备树-dma-binding)
12. [典型控制器：PL330（ARM）](#12-典型控制器pl330arm)
13. [典型控制器：IOAT（Intel）](#13-典型控制器ioatintel)
14. [通道分配与 NUMA 感知](#14-通道分配与-numa-感知)
15. [驱动注册流程](#15-驱动注册流程)
16. [调试接口](#16-调试接口)
17. [关键设计权衡](#17-关键设计权衡)
18. [dmatest 内核模块](#18-dmatest-内核模块)
19. [Scatter-Gather 列表与 DMA Engine 深度集成](#19-scatter-gather-列表与-dma-engine-深度集成)
20. [async_tx 框架深度分析](#20-async_tx-框架深度分析)
21. [ASoC 音频中的 DMA 传输](#21-asoc-音频中的-dma-传输)
22. [IOMMU 与 DMA Engine 协作](#22-iommu-与-dma-engine-协作)
23. [DMA 描述符管理与内存池](#23-dma-描述符管理与内存池)
24. [DMA Engine 错误处理与恢复](#24-dma-engine-错误处理与恢复)
25. [高级 DMA 特性：Metadata 与 Descriptor Reuse](#25-高级-dma-特性metadata-与-descriptor-reuse)
26. [典型控制器深度分析：IMX SDMA](#26-典型控制器深度分析imx-sdma)
27. [性能分析与优化策略](#27-性能分析与优化策略)
28. [关键文件索引](#关键文件索引)

---

## 1. 框架概览与设计目标

DMA（Direct Memory Access）Engine 框架是 Linux 内核提供的一套**硬件无关的异步 DMA 传输接口**，由 Intel 工程师于 2004 年最初引入（版权注释见 `include/linux/dmaengine.h` 第 1–4 行与 `drivers/dma/dmaengine.c` 第 1–4 行）。

框架的核心目标有三：

1. **硬件抽象**：不同厂商的 DMA 控制器（ARM PL330、Intel IOAT、Qualcomm BAM 等）统一注册为 `dma_device`，向上提供相同 API。
2. **异步执行**：传输请求提交后立即返回，通过 cookie 轮询或回调通知完成，避免 CPU 阻塞等待。
3. **多场景支持**：内存拷贝（memcpy）、外设 DMA（Slave DMA）、音频循环缓冲（cyclic）、RAID 校验（XOR/PQ）等传输模式均在同一框架下统一管理。

`drivers/dma/dmaengine.c` 开头注释明确点出了其设计哲学：

```
 * Due to the fact we are accelerating what is already a relatively fast
 * operation, the code goes to great lengths to avoid additional overhead,
 * such as locking.
```

即框架设计极力减少锁开销——全局设备列表用 `dma_list_mutex` 保护，而热路径（提交、状态查询）则尽量无锁。

---

## 2. 整体架构

```
+----------------------------------------------------------------------+
|                        内核使用方（clients）                          |
|  网络子系统  |  Sound/ALSA  |  crypto/RAID  |  存储驱动  |  用户驱动 |
+------+-------+------+-------+------+--------+-----+------+-----------+
       |              |              |               |
       | async_tx API |              | dma_request_chan()
       |              |              |               |
+------v--------------v--------------v---------------v-----------------+
|                    DMA Engine 框架层 (dmaengine.c)                    |
|                                                                      |
|  dma_device_list (全局链表，受 dma_list_mutex 保护)                   |
|  channel_table[DMA_TX_TYPE_END][NR_CPUS]  (per-CPU 查找表)           |
|                                                                      |
|  dmaengine_get() / dmaengine_put()   -- 引用计数管理                  |
|  dma_request_chan()                  -- 独占式通道请求                 |
|  dma_find_channel()                  -- 共享通道快速查找               |
|  dma_channel_rebalance()             -- NUMA 感知重平衡                |
+---+------------------+------------------+----------------------------+
    |                  |                  |
+---v---+          +---v---+          +---v---+
|dma_dev|          |dma_dev|          |dma_dev|
|  PL330|          | IOAT  |          |  ...  |
+---+---+          +---+---+          +-------+
    |                  |
 [chan0][chan1]..   [chan0][chan1]..
    |
    | device_prep_dma_memcpy()
    | device_prep_slave_sg()
    | device_prep_dma_cyclic()
    | device_issue_pending()
    | device_tx_status()
    v
  硬件 DMA 控制器寄存器
```

框架内部存在三个层次的对象：

| 层次 | 结构体 | 职责 |
|------|--------|------|
| 控制器层 | `struct dma_device` | 代表一个 DMA 硬件控制器，包含能力掩码和操作集 |
| 通道层 | `struct dma_chan` | 控制器的一个 DMA 通道，客户端操作的基本单元 |
| 描述符层 | `struct dma_async_tx_descriptor` | 单次传输请求的描述，携带 cookie、回调和标志 |

---

## 3. 核心数据结构

### 3.1 dma_cookie_t

**文件**：`include/linux/dmaengine.h`，第 22 行

```c
typedef s32 dma_cookie_t;
#define DMA_MIN_COOKIE  1
```

`dma_cookie_t` 是一个有符号 32 位整数，作为每次 DMA 传输的**唯一追踪令牌（ticket）**：
- 正值（`>= DMA_MIN_COOKIE`）：合法的传输 cookie。
- 负值：错误码（`-EBUSY` 等）。
- 0：描述符已完成，由 `dma_cookie_complete()` 清零（见 `drivers/dma/dmaengine.h` 第 56 行）。

### 3.2 dma_async_tx_descriptor

**文件**：`include/linux/dmaengine.h`，第 614–632 行

```c
struct dma_async_tx_descriptor {
    dma_cookie_t cookie;
    enum dma_ctrl_flags flags;
    dma_addr_t phys;
    struct dma_chan *chan;
    dma_cookie_t (*tx_submit)(struct dma_async_tx_descriptor *tx);
    int (*desc_free)(struct dma_async_tx_descriptor *tx);
    dma_async_tx_callback callback;
    dma_async_tx_callback_result callback_result;
    void *callback_param;
    struct dmaengine_unmap_data *unmap;
    enum dma_desc_metadata_mode desc_metadata_mode;
    struct dma_descriptor_metadata_ops *metadata_ops;
#ifdef CONFIG_ASYNC_TX_ENABLE_CHANNEL_SWITCH
    struct dma_async_tx_descriptor *next;
    struct dma_async_tx_descriptor *parent;
    spinlock_t lock;
#endif
};
```

关键字段说明：

| 字段 | 含义 |
|------|------|
| `cookie` | 分配的传输 ID，初始为 `-EBUSY`，调用 `tx_submit()` 后变为正值 |
| `flags` | `DMA_PREP_INTERRUPT`（完成时触发中断/回调）、`DMA_PREP_FENCE`（顺序屏障）等 |
| `tx_submit` | 函数指针，调用后将描述符加入待发队列并分配 cookie |
| `callback` / `callback_result` | 传输完成后的回调，前者为简单回调，后者携带结果（成功/失败/残留字节） |
| `unmap` | 传输完成后需要取消映射的 DMA 地址，引用计数管理 |
| `next` / `parent` | 仅在 `CONFIG_ASYNC_TX_ENABLE_CHANNEL_SWITCH` 时存在，用于 async_tx 依赖链 |

`dma_ctrl_flags` 枚举（第 204–214 行）：

```c
enum dma_ctrl_flags {
    DMA_PREP_INTERRUPT  = (1 << 0),  // 完成后触发回调
    DMA_CTRL_ACK        = (1 << 1),  // 客户端确认后才能复用
    DMA_PREP_PQ_DISABLE_P = (1 << 2),
    DMA_PREP_PQ_DISABLE_Q = (1 << 3),
    DMA_PREP_CONTINUE   = (1 << 4),
    DMA_PREP_FENCE      = (1 << 5),  // 后续操作依赖此结果
    DMA_CTRL_REUSE      = (1 << 6),  // 可反复提交
    DMA_PREP_CMD        = (1 << 7),
    DMA_PREP_REPEAT     = (1 << 8),  // 自动循环重复
    DMA_PREP_LOAD_EOT   = (1 << 9),  // 替换当前循环传输
};
```

### 3.3 dma_chan

**文件**：`include/linux/dmaengine.h`，第 338–362 行

```c
struct dma_chan {
    struct dma_device *device;       // 归属控制器
    struct device *slave;            // 使用该通道的外设设备
    dma_cookie_t cookie;             // 最后分配的 cookie
    dma_cookie_t completed_cookie;   // 最后完成的 cookie

    int chan_id;
    struct dma_chan_dev *dev;        // sysfs 设备节点
    const char *name;
    struct list_head device_node;
    struct dma_chan_percpu __percpu *local;  // per-CPU 统计
    int client_count;
    int table_count;

    struct dma_router *router;
    void *route_data;
    void *private;
};
```

`cookie` 与 `completed_cookie` 两个字段是追踪传输进度的关键：
- `cookie`：单调递增，每次 `tx_submit()` 都会递增（`drivers/dma/dmaengine.h` 第 34 行：`cookie = chan->cookie + 1`）。
- `completed_cookie`：每当一个传输在硬件中断里完成时，驱动调用 `dma_cookie_complete()` 更新此值。

`dma_chan_percpu` 结构体（第 303–307 行）存储 per-CPU 统计计数：

```c
struct dma_chan_percpu {
    unsigned long memcpy_count;
    unsigned long bytes_transferred;
};
```

这些数值通过 sysfs（`/sys/class/dma/dmaXchanY/memcpy_count`）暴露给用户空间。

### 3.4 dma_device

**文件**：`include/linux/dmaengine.h`，第 868–960 行

`dma_device` 是整个框架的核心，代表一个物理 DMA 控制器：

```c
struct dma_device {
    struct kref ref;
    unsigned int chancnt;
    unsigned int privatecnt;
    struct list_head channels;
    struct list_head global_node;    // 挂入 dma_device_list
    struct dma_filter filter;
    dma_cap_mask_t cap_mask;         // 能力位图
    ...
    int dev_id;
    struct device *dev;
    struct module *owner;
    struct ida chan_ida;

    // 能力参数
    u32 src_addr_widths;
    u32 dst_addr_widths;
    u32 directions;
    u32 min_burst;
    u32 max_burst;
    u32 max_sg_burst;
    bool descriptor_reuse;
    enum dma_residue_granularity residue_granularity;

    // 操作集（函数指针）
    int (*device_alloc_chan_resources)(struct dma_chan *chan);
    void (*device_free_chan_resources)(struct dma_chan *chan);
    struct dma_async_tx_descriptor *(*device_prep_dma_memcpy)(...);
    struct dma_async_tx_descriptor *(*device_prep_slave_sg)(...);
    struct dma_async_tx_descriptor *(*device_prep_dma_cyclic)(...);
    struct dma_async_tx_descriptor *(*device_prep_interleaved_dma)(...);
    int (*device_config)(struct dma_chan *chan, struct dma_slave_config *config);
    int (*device_pause)(struct dma_chan *chan);
    int (*device_resume)(struct dma_chan *chan);
    int (*device_terminate_all)(struct dma_chan *chan);
    void (*device_synchronize)(struct dma_chan *chan);
    enum dma_status (*device_tx_status)(...);
    void (*device_issue_pending)(struct dma_chan *chan);
    void (*device_release)(struct dma_device *dev);
};
```

`cap_mask`（`dma_cap_mask_t`，第 240 行）是基于 `DMA_TX_TYPE_END` 大小的位图：

```c
typedef struct { DECLARE_BITMAP(bits, DMA_TX_TYPE_END); } dma_cap_mask_t;
```

框架提供宏操作能力位：`dma_cap_set(cap, mask)`、`dma_cap_zero(mask)`、`dma_has_cap(cap, mask)`。

### 3.5 传输方向与事务类型

**传输方向**（`include/linux/dmaengine.h`，第 79–85 行）：

```c
enum dma_transfer_direction {
    DMA_MEM_TO_MEM,  // 内存到内存
    DMA_MEM_TO_DEV,  // 内存到设备（TX）
    DMA_DEV_TO_MEM,  // 设备到内存（RX）
    DMA_DEV_TO_DEV,  // 设备到设备
    DMA_TRANS_NONE,
};
```

**事务类型**（第 51–70 行，用于 `cap_mask` 中的能力声明）：

```c
enum dma_transaction_type {
    DMA_MEMCPY,        // 内存拷贝
    DMA_XOR,           // 异或（RAID-5）
    DMA_PQ,            // P+Q 校验（RAID-6）
    DMA_XOR_VAL,       // XOR 零值检验
    DMA_PQ_VAL,        // PQ 零值检验
    DMA_MEMSET,        // 内存填充
    DMA_MEMSET_SG,     // SG 内存填充
    DMA_INTERRUPT,     // 仅触发中断
    DMA_PRIVATE,       // 独占通道（不进入公共分配池）
    DMA_ASYNC_TX,      // 由框架自动设置
    DMA_SLAVE,         // 外设 DMA
    DMA_CYCLIC,        // 循环 DMA
    DMA_INTERLEAVE,    // 交织传输
    DMA_COMPLETION_NO_ORDER,
    DMA_REPEAT,
    DMA_LOAD_EOT,
};
```

### 3.6 DMA 传输状态

```c
enum dma_status {
    DMA_COMPLETE,      // 传输完成
    DMA_IN_PROGRESS,   // 进行中
    DMA_PAUSED,        // 已暂停
    DMA_ERROR,         // 出错
    DMA_OUT_OF_ORDER,  // 乱序完成
};
```

---

## 4. DMA 传输类型

### 4.1 Memcpy（内存拷贝）

最基本的传输类型，用于内存到内存的大块数据搬移。

```
源地址 [src]           目标地址 [dst]
+----------+           +----------+
| data ... | ---DMA--> | data ... |
+----------+           +----------+
      len 字节
```

**准备接口**（`include/linux/dmaengine.h`，第 1082–1091 行）：

```c
static inline struct dma_async_tx_descriptor *dmaengine_prep_dma_memcpy(
        struct dma_chan *chan, dma_addr_t dest, dma_addr_t src,
        size_t len, unsigned long flags)
{
    if (!chan || !chan->device || !chan->device->device_prep_dma_memcpy)
        return NULL;
    return chan->device->device_prep_dma_memcpy(chan, dest, src, len, flags);
}
```

底层驱动操作集签名（第 903–905 行）：

```c
struct dma_async_tx_descriptor *(*device_prep_dma_memcpy)(
    struct dma_chan *chan, dma_addr_t dst, dma_addr_t src,
    size_t len, unsigned long flags);
```

### 4.2 Scatter-Gather（分散聚集）

外设 DMA 最常用的模式，将物理上不连续的内存区域合并为一次 DMA 传输。

```
Scatter（读取）:              Gather（写入）:
内存散块 --> DMA --> 设备     设备 --> DMA --> 内存散块

scatterlist:
+-------+    +---------+    +------+
| sg[0] |--->| sg[1]   |--->| sg[2]| ...
| addr0 |    | addr1   |    | addr2|
| len0  |    | len1    |    | len2 |
+-------+    +---------+    +------+
```

**准备接口**（第 1012–1021 行）：

```c
static inline struct dma_async_tx_descriptor *dmaengine_prep_slave_sg(
    struct dma_chan *chan, struct scatterlist *sgl, unsigned int sg_len,
    enum dma_transfer_direction dir, unsigned long flags)
{
    if (!chan || !chan->device || !chan->device->device_prep_slave_sg)
        return NULL;
    return chan->device->device_prep_slave_sg(chan, sgl, sg_len,
                                              dir, flags, NULL);
}
```

底层驱动操作集签名（第 933–936 行）：

```c
struct dma_async_tx_descriptor *(*device_prep_slave_sg)(
    struct dma_chan *chan, struct scatterlist *sgl,
    unsigned int sg_len, enum dma_transfer_direction direction,
    unsigned long flags, void *context);
```

`dmaengine_prep_slave_single()` 是 SG 的简化版（第 977–991 行），在内部创建单元素 scatterlist，方便驱动发起单缓冲区传输。

### 4.3 Cyclic DMA（循环 DMA）

专为音频、视频等周期性数据流设计，DMA 在环形缓冲区上不停循环传输，每传输一个 `period_len` 就触发一次回调。

```
环形缓冲区（buf_len = 4 * period_len）：

 +------------+------------+------------+------------+
 |  period 0  |  period 1  |  period 2  |  period 3  |
 +------------+------------+------------+------------+
  ^-- callback  ^-- callback  ^-- callback  ^-- callback
      (音频驱动向上层汇报一个周期完成)

DMA 持续循环，无需重新提交
```

**准备接口**（第 1038–1048 行）：

```c
static inline struct dma_async_tx_descriptor *dmaengine_prep_dma_cyclic(
        struct dma_chan *chan, dma_addr_t buf_addr, size_t buf_len,
        size_t period_len, enum dma_transfer_direction dir,
        unsigned long flags)
{
    ...
    return chan->device->device_prep_dma_cyclic(chan, buf_addr, buf_len,
                                                period_len, dir, flags);
}
```

底层驱动操作集签名（第 937–940 行）：

```c
struct dma_async_tx_descriptor *(*device_prep_dma_cyclic)(
    struct dma_chan *chan, dma_addr_t buf_addr, size_t buf_len,
    size_t period_len, enum dma_transfer_direction direction,
    unsigned long flags);
```

ALSA SoC 框架大量使用此接口，`DMA_DEV_TO_MEM` 用于录音，`DMA_MEM_TO_DEV` 用于播放。

### 4.4 Interleaved DMA（交织 DMA）

最通用也最复杂的传输模式，用于 2D/3D 数据的非连续搬移（如图像行间跨度、音频多声道交织）。

**数据结构**（第 150–161 行）：

```c
struct dma_interleaved_template {
    dma_addr_t src_start;
    dma_addr_t dst_start;
    enum dma_transfer_direction dir;
    bool src_inc;
    bool dst_inc;
    bool src_sgl;   // 源端按 sgl[].icg 跳跃
    bool dst_sgl;   // 目的端按 sgl[].dst_icg 跳跃
    size_t numf;    // 帧数
    size_t frame_size;
    struct data_chunk sgl[];  // 柔性数组，每帧的 chunk 列表
};
```

`data_chunk`（第 125–130 行）定义每个数据段：

```c
struct data_chunk {
    size_t size;     // 数据块大小
    size_t icg;      // inter-chunk-gap（跳过的字节数）
    size_t dst_icg;
    size_t src_icg;
};
```

传输模式示意（源码注释，第 103–107 行）：

```
|      Frame-1        |       Frame-2       |
|====....==.===...=...|====....==.===...=...|
  ==  Chunk size
  ... ICG（间隙，不传输）
```

---

## 5. dma_device 操作集

驱动必须实现的核心操作（`include/linux/dmaengine.h`，第 899–959 行）：

### 5.1 资源管理回调

```c
// 首个客户端绑定通道时调用，分配描述符池等资源
int (*device_alloc_chan_resources)(struct dma_chan *chan);

// 最后一个客户端释放通道时调用，释放硬件资源
void (*device_free_chan_resources)(struct dma_chan *chan);
```

在 `dma_chan_get()`（`drivers/dma/dmaengine.c`，第 448–488 行）中可以看到调用时机：

```c
// 首次有客户端引用时分配资源
if (chan->device->device_alloc_chan_resources) {
    ret = chan->device->device_alloc_chan_resources(chan);
    if (ret < 0)
        goto err_out;
}
```

### 5.2 device_prep_dma_memcpy

内存到内存拷贝准备。驱动从描述符池分配一个描述符，填充硬件所需的源地址、目标地址和长度，然后返回通用描述符指针。

**操作集签名**（第 903–905 行）：

```c
struct dma_async_tx_descriptor *(*device_prep_dma_memcpy)(
    struct dma_chan *chan, dma_addr_t dst, dma_addr_t src,
    size_t len, unsigned long flags);
```

### 5.3 device_prep_slave_sg

外设 DMA（Slave DMA）的核心接口，接收 scatterlist 并生成硬件链式描述符：

```c
struct dma_async_tx_descriptor *(*device_prep_slave_sg)(
    struct dma_chan *chan, struct scatterlist *sgl,
    unsigned int sg_len, enum dma_transfer_direction direction,
    unsigned long flags, void *context);
```

驱动通常需要：
1. 遍历 scatterlist，为每个物理段生成一个硬件描述符。
2. 将硬件描述符链成链表（descriptor chain）。
3. 设置最后一个描述符的 "end of transfer" 位。

### 5.4 device_prep_dma_cyclic

循环 DMA 准备接口：

```c
struct dma_async_tx_descriptor *(*device_prep_dma_cyclic)(
    struct dma_chan *chan, dma_addr_t buf_addr, size_t buf_len,
    size_t period_len, enum dma_transfer_direction direction,
    unsigned long flags);
```

驱动将 `buf_len / period_len` 个描述符链成**环形链表**，硬件完成最后一个后自动回到第一个，每个周期完成时通过中断触发回调。

### 5.5 device_config

将 `dma_slave_config` 配置推入通道（第 946 行）：

```c
int (*device_config)(struct dma_chan *chan, struct dma_slave_config *config);
```

上层调用路径（第 962–969 行）：

```c
static inline int dmaengine_slave_config(struct dma_chan *chan,
                                          struct dma_slave_config *config)
{
    if (chan->device->device_config)
        return chan->device->device_config(chan, config);
    return -ENOSYS;
}
```

### 5.6 device_tx_status 与 device_issue_pending

两个最核心的生命周期钩子：

```c
// 查询 cookie 对应的传输状态，同时可以获取剩余字节数
enum dma_status (*device_tx_status)(struct dma_chan *chan,
                                    dma_cookie_t cookie,
                                    struct dma_tx_state *txstate);

// 将 pending 队列中的描述符推入硬件，真正开始 DMA 传输
void (*device_issue_pending)(struct dma_chan *chan);
```

`device_tx_status` 必须实现（`drivers/dma/dmaengine.c`，第 1209–1212 行注册时校验）；`device_issue_pending` 同样强制要求（第 1215–1218 行）。

### 5.7 控制操作

```c
int (*device_pause)(struct dma_chan *chan);       // 暂停传输
int (*device_resume)(struct dma_chan *chan);      // 恢复传输
int (*device_terminate_all)(struct dma_chan *chan); // 中止所有传输
void (*device_synchronize)(struct dma_chan *chan);  // 同步等待中止完成
```

`dmaengine_terminate_sync()`（第 1212–1223 行）封装了"先异步中止，再同步等待"的两步操作：

```c
static inline int dmaengine_terminate_sync(struct dma_chan *chan)
{
    int ret = dmaengine_terminate_async(chan);
    if (ret)
        return ret;
    dmaengine_synchronize(chan);
    return 0;
}
```

---

## 6. 提交流程：dmaengine_submit 到 dma_async_issue_pending

DMA 传输的完整生命周期如下：

```
client                 DMA Engine Framework               Hardware Driver
  |                           |                                |
  |-- dmaengine_prep_*() ---->|                                |
  |                           |-- device_prep_*() ----------->|
  |                           |<-- dma_async_tx_descriptor ---|
  |<-- tx descriptor ---------|                                |
  |                           |                                |
  |-- dmaengine_submit(tx) -->|                                |
  |   (调用 tx->tx_submit())  |-- tx_submit() -------------- >|
  |                           |   分配 cookie，加入 submitted 队列
  |<-- cookie  ---------------|                                |
  |                           |                                |
  |-- dma_async_issue_pending(chan) -->|                       |
  |                           |-- device_issue_pending() ---->|
  |                           |                                |-- 启动硬件 DMA
  |                           |                                |
  |                           |    中断（传输完成）             |
  |                           |<-- IRQ handler ---------------|
  |                           |   dma_cookie_complete()        |
  |                           |   callback()                   |
  |                           |                                |
  |-- dmaengine_tx_status() ->|                                |
  |   检查 cookie 状态        |                                |
```

### 6.1 第一步：准备描述符

```c
// 以 memcpy 为例
struct dma_async_tx_descriptor *tx;
tx = dmaengine_prep_dma_memcpy(chan, dst_dma, src_dma, len,
                                DMA_PREP_INTERRUPT);
tx->callback = my_dma_callback;
tx->callback_param = my_data;
```

### 6.2 第二步：提交（dmaengine_submit）

**文件**：`include/linux/dmaengine.h`，第 1247–1250 行

```c
static inline dma_cookie_t dmaengine_submit(struct dma_async_tx_descriptor *desc)
{
    return desc->tx_submit(desc);
}
```

`tx_submit` 指针在描述符准备阶段由驱动设置，通常指向驱动自定义的 submit 函数（或 `vchan_tx_submit`，见 `drivers/dma/virt-dma.h` 第 47 行）。

在 virt-dma 实现中（`drivers/dma/virt-dma.h`，第 56–74 行）：

```c
static inline struct dma_async_tx_descriptor *vchan_tx_prep(
    struct virt_dma_chan *vc, struct virt_dma_desc *vd,
    unsigned long tx_flags)
{
    dma_async_tx_descriptor_init(&vd->tx, &vc->chan);
    vd->tx.flags = tx_flags;
    vd->tx.tx_submit = vchan_tx_submit;
    vd->tx.desc_free = vchan_tx_desc_free;
    // ...
    spin_lock_irqsave(&vc->lock, flags);
    list_add_tail(&vd->node, &vc->desc_allocated);
    spin_unlock_irqrestore(&vc->lock, flags);
    return &vd->tx;
}
```

`vchan_tx_submit` 内部调用 `dma_cookie_assign()` 分配 cookie，并将描述符移入 `desc_submitted` 链表。

### 6.3 第三步：触发传输（dma_async_issue_pending）

```c
static inline void dma_async_issue_pending(struct dma_chan *chan)
{
    chan->device->device_issue_pending(chan);
}
```

在 virt-dma 中，`device_issue_pending` 通常调用 `vchan_issue_pending()`（`drivers/dma/virt-dma.h`，第 82–88 行）：

```c
static inline bool vchan_issue_pending(struct virt_dma_chan *vc)
{
    lockdep_assert_held(&vc->lock);
    list_splice_tail_init(&vc->desc_submitted, &vc->desc_issued);
    return !list_empty(&vc->desc_issued);
}
```

此函数将 `desc_submitted` 列表整体合并到 `desc_issued` 列表，然后驱动从 `desc_issued` 取描述符写入硬件寄存器真正开始传输。

### 6.4 第四步：完成处理

硬件 DMA 完成后触发中断，驱动 ISR 中调用：

```c
// virt-dma.h 第 96–109 行
static inline void vchan_cookie_complete(struct virt_dma_desc *vd)
{
    struct virt_dma_chan *vc = to_virt_chan(vd->tx.chan);
    dma_cookie_t cookie;

    cookie = vd->tx.cookie;
    dma_cookie_complete(&vd->tx);  // 更新 completed_cookie，清零 tx.cookie
    list_add_tail(&vd->node, &vc->desc_completed);
    tasklet_schedule(&vc->task);   // 调度 tasklet 执行回调
}
```

Tasklet 在软中断上下文中执行用户注册的 `callback`。

### 6.5 dma_sync_wait：同步等待

对于需要同步等待的场景（`drivers/dma/dmaengine.c`，第 522–540 行）：

```c
enum dma_status dma_sync_wait(struct dma_chan *chan, dma_cookie_t cookie)
{
    enum dma_status status;
    unsigned long dma_sync_wait_timeout = jiffies + msecs_to_jiffies(5000);

    dma_async_issue_pending(chan);
    do {
        status = dma_async_is_tx_complete(chan, cookie, NULL, NULL);
        if (time_after_eq(jiffies, dma_sync_wait_timeout)) {
            dev_err(chan->device->dev, "%s: timeout!\n", __func__);
            return DMA_ERROR;
        }
        if (status != DMA_IN_PROGRESS)
            break;
        cpu_relax();
    } while (1);

    return status;
}
```

这是一个忙等循环，5 秒超时。生产代码中应优先使用回调机制，避免占用 CPU。

---

## 7. DMA Cookie 机制

Cookie 机制是 DMA Engine 框架中实现**无锁状态查询**的核心设计。

### 7.1 Cookie 分配

**文件**：`drivers/dma/dmaengine.h`，第 29–40 行

```c
static inline dma_cookie_t dma_cookie_assign(
    struct dma_async_tx_descriptor *tx)
{
    struct dma_chan *chan = tx->chan;
    dma_cookie_t cookie;

    cookie = chan->cookie + 1;
    if (cookie < DMA_MIN_COOKIE)    // 溢出回绕保护
        cookie = DMA_MIN_COOKIE;
    tx->cookie = chan->cookie = cookie;
    return cookie;
}
```

Cookie 从 `DMA_MIN_COOKIE`（值为 1）开始单调递增，`s32` 类型在溢出时会跳回 1（而不是 0 或负数），0 保留为"已完成"标志。

### 7.2 Cookie 完成

**文件**：`drivers/dma/dmaengine.h`，第 52–57 行

```c
static inline void dma_cookie_complete(struct dma_async_tx_descriptor *tx)
{
    BUG_ON(tx->cookie < DMA_MIN_COOKIE);
    tx->chan->completed_cookie = tx->cookie;
    tx->cookie = 0;  // 清零防止重复完成
}
```

### 7.3 Cookie 状态查询

**文件**：`drivers/dma/dmaengine.h`，第 68–83 行

```c
static inline enum dma_status dma_cookie_status(struct dma_chan *chan,
    dma_cookie_t cookie, struct dma_tx_state *state)
{
    dma_cookie_t used, complete;

    used = chan->cookie;
    complete = chan->completed_cookie;
    barrier();  // 读取屏障，防止乱序
    if (state) {
        state->last = complete;
        state->used = used;
        state->residue = 0;
        state->in_flight_bytes = 0;
    }
    return dma_async_is_complete(cookie, complete, used);
}
```

**`dma_async_is_complete()` 的状态判断逻辑**（`include/linux/dmaengine.h`，第 1492–1502 行）：

```c
static inline enum dma_status dma_async_is_complete(dma_cookie_t cookie,
        dma_cookie_t last_complete, dma_cookie_t last_used)
{
    if (last_complete <= last_used) {
        // 正常情况：[last_complete, last_used] 范围内的 cookie 在进行中
        if ((cookie <= last_complete) || (cookie > last_used))
            return DMA_COMPLETE;
    } else {
        // 发生了环绕（last_complete > last_used）
        if ((cookie <= last_complete) && (cookie > last_used))
            return DMA_COMPLETE;
    }
    return DMA_IN_PROGRESS;
}
```

此函数正确处理了 cookie 数值回绕的边界情况。

### 7.4 dmaengine_tx_status 上层封装

**文件**：`include/linux/dmaengine.h`，第 1241–1245 行

```c
static inline enum dma_status dmaengine_tx_status(struct dma_chan *chan,
    dma_cookie_t cookie, struct dma_tx_state *state)
{
    return chan->device->device_tx_status(chan, cookie, state);
}
```

`dma_tx_state` 结构（第 737–742 行）提供更丰富的状态信息：

```c
struct dma_tx_state {
    dma_cookie_t last;       // 最后完成的 cookie
    dma_cookie_t used;       // 最后分配的 cookie
    u32 residue;             // 当前传输的剩余字节（若驱动支持）
    u32 in_flight_bytes;     // DMA 内部缓存中的字节数
};
```

`residue` 的精度取决于驱动的 `residue_granularity` 设置（第 482–486 行）：描述符级（只能判断整个描述符完成与否）、段级（SG 每段完成后更新）、或突发级（基于进度寄存器实时更新）。

---

## 8. Slave DMA（外设 DMA）

外设 DMA 是最广泛的 DMA 应用场景，用于 UART、SPI、I2C、SAI 等外设的数据搬移。

### 8.1 dma_slave_config

**文件**：`include/linux/dmaengine.h`，第 447–460 行

```c
struct dma_slave_config {
    enum dma_transfer_direction direction;  // DEPRECATED
    phys_addr_t src_addr;       // 外设 RX FIFO 物理地址
    phys_addr_t dst_addr;       // 外设 TX FIFO 物理地址
    enum dma_slave_buswidth src_addr_width;  // 源端总线宽度
    enum dma_slave_buswidth dst_addr_width;  // 目的端总线宽度
    u32 src_maxburst;           // 单次突发传输的最大 word 数
    u32 dst_maxburst;
    u32 src_port_window_size;   // 外设寄存器窗口大小
    u32 dst_port_window_size;
    bool device_fc;             // 外设作为流控制器
    void *peripheral_config;   // 驱动私有配置
    size_t peripheral_size;
};
```

`dma_slave_buswidth` 枚举（第 383–394 行）定义了外设总线宽度：1、2、3、4、8、16、32、64、128 字节。

### 8.2 DMA Request Line（请求线）

外设 DMA 通过"DMA 请求线"（request line / DMA line）连接外设与 DMA 控制器。外设通过硬件信号通知 DMA 控制器"我的 FIFO 需要服务"，DMA 控制器响应并搬移数据。

在设备树中，请求线由 `dmas` 属性中的 specifier 指定（见第 11 节）。

### 8.3 典型 Slave DMA 使用流程

```c
// 1. 请求通道（from DT binding）
chan = dma_request_chan(dev, "tx");

// 2. 配置通道参数
struct dma_slave_config config = {
    .dst_addr = fifo_phys_addr,
    .dst_addr_width = DMA_SLAVE_BUSWIDTH_2_BYTES,
    .dst_maxburst = 16,
};
dmaengine_slave_config(chan, &config);

// 3. 准备 SG 传输描述符
tx = dmaengine_prep_slave_sg(chan, sgl, sg_len,
                              DMA_MEM_TO_DEV, DMA_PREP_INTERRUPT);
tx->callback = tx_callback;
tx->callback_param = priv;

// 4. 提交并触发
cookie = dmaengine_submit(tx);
dma_async_issue_pending(chan);

// 5. 等待回调或轮询状态
```

### 8.4 dma_slave_caps 能力查询

**文件**：`include/linux/dmaengine.h`，第 511–523 行

```c
struct dma_slave_caps {
    u32 src_addr_widths;   // 支持的源端宽度位掩码
    u32 dst_addr_widths;   // 支持的目的端宽度位掩码
    u32 directions;        // 支持的传输方向位掩码
    u32 min_burst;
    u32 max_burst;
    u32 max_sg_burst;
    bool cmd_pause;
    bool cmd_resume;
    bool cmd_terminate;
    enum dma_residue_granularity residue_granularity;
    bool descriptor_reuse;
};
```

`dma_get_slave_caps()`（`drivers/dma/dmaengine.c`，第 573–618 行）从 `dma_device` 结构中读取这些能力，若驱动注册了 `device_caps` 回调，则以通道级覆盖设备级默认值。

---

## 9. virt-dma：虚拟通道抽象层

**文件**：`drivers/dma/virt-dma.h`

`virt-dma` 是 Linux 内核提供的一个**驱动开发辅助层**，封装了描述符队列管理和 tasklet 调度的通用逻辑，使驱动开发者无需从头实现这些重复代码。

### 9.1 核心数据结构

```c
struct virt_dma_desc {
    struct dma_async_tx_descriptor tx;
    struct dmaengine_result tx_result;
    struct list_head node;    // protected by vc.lock
};

struct virt_dma_chan {
    struct dma_chan chan;
    struct tasklet_struct task;
    void (*desc_free)(struct virt_dma_desc *);

    spinlock_t lock;

    // 五个阶段的描述符队列（均受 lock 保护）
    struct list_head desc_allocated;   // 刚分配，未准备好
    struct list_head desc_submitted;   // 已 submit，待 issue
    struct list_head desc_issued;      // 已 issue，硬件处理中
    struct list_head desc_completed;   // 硬件完成，待回调
    struct list_head desc_terminated;  // 已中止

    struct virt_dma_desc *cyclic;      // 当前 cyclic 描述符
};
```

### 9.2 描述符状态机

```
     vchan_tx_prep()
         |
         v
  [desc_allocated]
         |
         | vchan_tx_submit() --> 分配 cookie
         v
  [desc_submitted]
         |
         | vchan_issue_pending()
         v
  [desc_issued] <----- 硬件处理
         |
         | vchan_cookie_complete() （IRQ 上下文）
         v
  [desc_completed]
         |
         | tasklet --> 执行回调 --> vchan_vdesc_fini()
         v
  [释放] 或 [desc_allocated]（若 DMA_CTRL_REUSE）
```

### 9.3 Cyclic 传输的特殊处理

Cyclic 描述符不进入 `desc_completed`，而是通过 `vchan_cyclic_callback()`（第 135–141 行）直接触发 tasklet，描述符继续留在 `desc_issued`，等待下一个周期的中断。

中止 cyclic 传输时，`vchan_terminate_vdesc()`（第 149–159 行）将描述符移入 `desc_terminated`，并清除 `vc->cyclic` 指针：

```c
static inline void vchan_terminate_vdesc(struct virt_dma_desc *vd)
{
    struct virt_dma_chan *vc = to_virt_chan(vd->tx.chan);
    list_add_tail(&vd->node, &vc->desc_terminated);
    if (vc->cyclic == vd)
        vc->cyclic = NULL;
}
```

---

## 10. async_tx API：RAID 加速

`async_tx` 是构建于 DMA Engine 之上的**异步加速 API**，专为 md-raid 等模块提供 XOR、PQ 校验计算的硬件卸载。

### 10.1 async_memcpy

**文件**：`crypto/async_tx/async_memcpy.c`

```c
struct dma_async_tx_descriptor *
async_memcpy(struct page *dest, struct page *src, unsigned int dest_offset,
             unsigned int src_offset, size_t len,
             struct async_submit_ctl *submit)
{
    struct dma_chan *chan = async_tx_find_channel(submit, DMA_MEMCPY,
                                                  &dest, 1, &src, 1, len);
    struct dma_device *device = chan ? chan->device : NULL;
    struct dma_async_tx_descriptor *tx = NULL;
    struct dmaengine_unmap_data *unmap = NULL;

    if (device)
        unmap = dmaengine_get_unmap_data(device->dev, 2, GFP_NOWAIT);

    if (unmap && is_dma_copy_aligned(device, src_offset, dest_offset, len)) {
        // 映射页面，发起 DMA
        unmap->addr[0] = dma_map_page(device->dev, src, src_offset, len,
                                      DMA_TO_DEVICE);
        unmap->addr[1] = dma_map_page(device->dev, dest, dest_offset, len,
                                      DMA_FROM_DEVICE);
        tx = device->device_prep_dma_memcpy(chan, unmap->addr[1],
                                            unmap->addr[0], len,
                                            dma_prep_flags);
    }

    if (tx) {
        // 异步路径：硬件 DMA
        dma_set_unmap(tx, unmap);
        async_tx_submit(chan, tx, submit);
    } else {
        // 同步降级路径：CPU 软件拷贝
        dest_buf = kmap_atomic(dest) + dest_offset;
        src_buf = kmap_atomic(src) + src_offset;
        memcpy(dest_buf, src_buf, len);
        kunmap_atomic(src_buf);
        kunmap_atomic(dest_buf);
        async_tx_sync_epilog(submit);
    }

    dmaengine_unmap_put(unmap);
    return tx;
}
```

这里体现了 async_tx 的关键设计：**硬件 DMA 不可用时自动降级为软件路径**，调用方无需感知，保证了代码的可移植性。

### 10.2 async_xor（RAID-5 XOR 加速）

**文件**：`crypto/async_tx/async_xor.c`，第 22–97 行

```c
static __async_inline struct dma_async_tx_descriptor *
do_async_xor(struct dma_chan *chan, struct dmaengine_unmap_data *unmap,
             struct async_submit_ctl *submit)
{
    struct dma_device *dma = chan->device;
    int src_cnt = unmap->to_cnt;

    while (src_cnt) {
        xor_src_cnt = min(src_cnt, (int)dma->max_xor);

        // 超出单次 XOR 源数量上限时，分段处理，中间结果作为下一段的输入
        if (src_cnt > xor_src_cnt) {
            submit->flags &= ~ASYNC_TX_ACK;
            submit->flags |= ASYNC_TX_FENCE;
        }

        tx = dma->device_prep_dma_xor(chan, dma_dest, src_list,
                                       xor_src_cnt, unmap->len, dma_flags);
        // ...
        async_tx_submit(chan, tx, submit);
        submit->depend_tx = tx;

        src_cnt -= xor_src_cnt;
    }
    return tx;
}
```

`dma->max_xor` 限制了单次 XOR 操作的最大源数量。当源页面数超过此限制时，框架**自动分拆为多个串联的 XOR 操作**，中间用 `DMA_PREP_FENCE` 确保顺序，对上层的 md-raid 完全透明。

### 10.3 RAID-6 P+Q 校验（DMA_PQ）

`dma_device` 同样支持 Galois Field P+Q 校验（Reed-Solomon 用于 RAID-6）：

```c
struct dma_async_tx_descriptor *(*device_prep_dma_pq)(
    struct dma_chan *chan, dma_addr_t *dst, dma_addr_t *src,
    unsigned int src_cnt, const unsigned char *scf,
    size_t len, unsigned long flags);
```

其中 `scf`（scaling coefficients）是 GF(2^8) 乘法系数数组，用于计算 Q 校验值。

### 10.4 async_tx 依赖链

`CONFIG_ASYNC_TX_ENABLE_CHANNEL_SWITCH` 开启时，`dma_async_tx_descriptor` 的 `next` 和 `parent` 指针允许构造**跨通道依赖链**：

```
tx_A (chan0) --> tx_B (chan1) --> tx_C (chan0)
 [memcpy]         [XOR]          [PQ]

tx_B.parent = tx_A
tx_C.parent = tx_B
```

当 tx_A 在 chan0 完成时，框架自动在 chan1 上提交 tx_B（通过 `txd_chain()` 和 `txd_next()` 实现）。

---

## 11. 设备树 DMA Binding

### 11.1 控制器节点

DMA 控制器在设备树中通过 `#dma-cells` 属性声明自己接受的 specifier 大小：

```dts
/* ARM PL330 DMA 控制器 */
dmac0: dma-controller@12680000 {
    compatible = "arm,pl330", "arm,primecell";
    reg = <0x12680000 0x1000>;
    interrupts = <GIC_SPI 35 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&clk_pdma0>;
    clock-names = "apb_pclk";
    #dma-cells = <1>;     /* 每个 DMA 引用使用 1 个 cell（请求线 ID）*/
};
```

### 11.2 外设节点引用

外设设备通过 `dmas` 和 `dma-names` 属性绑定 DMA 通道：

```dts
serial@13800000 {
    compatible = "samsung,s3c6400-uart";
    reg = <0x13800000 0x100>;
    dmas = <&dmac0 15>,   /* TX 通道，请求线 15 */
           <&dmac0 16>;   /* RX 通道，请求线 16 */
    dma-names = "tx", "rx";
};
```

### 11.3 dma_request_chan()

**文件**：`drivers/dma/dmaengine.c`，第 815–873 行

```c
struct dma_chan *dma_request_chan(struct device *dev, const char *name)
{
    struct fwnode_handle *fwnode = dev_fwnode(dev);
    struct dma_chan *chan = NULL;

    // 1. 优先通过设备树 OF binding 解析
    if (is_of_node(fwnode))
        chan = of_dma_request_slave_channel(to_of_node(fwnode), name);

    // 2. 其次尝试 ACPI DMA binding
    else if (is_acpi_device_node(fwnode))
        chan = acpi_dma_request_slave_chan_by_name(dev, name);

    if (PTR_ERR(chan) == -EPROBE_DEFER)
        return chan;

    if (!IS_ERR_OR_NULL(chan))
        goto found;

    // 3. 最后通过 dma_slave_map 过滤函数（平台数据方式）
    mutex_lock(&dma_list_mutex);
    list_for_each_entry_safe(d, _d, &dma_device_list, global_node) {
        const struct dma_slave_map *map = dma_filter_match(d, name, dev);
        if (!map)
            continue;
        dma_cap_zero(mask);
        dma_cap_set(DMA_SLAVE, mask);
        chan = find_candidate(d, &mask, d->filter.fn, map->param);
        if (!IS_ERR(chan))
            break;
    }
    mutex_unlock(&dma_list_mutex);

found:
    // 建立 sysfs 链接
    chan->dbg_client_name = kasprintf(GFP_KERNEL, "%s:%s", dev_name(dev), name);
    sysfs_create_link(&chan->dev->device.kobj, &dev->kobj, DMA_SLAVE_NAME);
    return chan;
}
EXPORT_SYMBOL_GPL(dma_request_chan);
```

`dma_request_chan()` 支持三种 DMA 通道发现方式，优先级从高到低：设备树 OF -> ACPI -> 平台过滤函数。这使得驱动代码无需针对不同平台分叉。

`devm_dma_request_chan()`（第 944–957 行）是托管版本，驱动 detach 时自动调用 `dma_release_channel()`。

### 11.4 OF DMA 解析流程

```
of_dma_request_slave_channel(np, "tx")
    |
    +--> of_parse_phandle_with_args(np, "dmas", "#dma-cells", idx, &dma_spec)
    |    解析 DT "dmas" 属性，找到对应控制器节点和 specifier
    |
    +--> of_dma_find_controller(&dma_spec)
    |    在 of_dma_list 中查找注册的控制器
    |
    +--> ofdma->of_dma_xlate(&dma_spec, ofdma)
         控制器提供的翻译函数（如 pl330_of_xlate）
         将 specifier 中的请求线 ID 转换为 dma_chan *
```

---

## 12. 典型控制器：PL330（ARM）

**文件**：`drivers/dma/pl330.c`

PL330（PrimeCell DMA Controller）是 ARM 提供的 IP，被广泛用于三星 Exynos、Rockchip、STM32 等 SoC。

### 12.1 PL330 架构特点

PL330 使用一个专用的**微控制器（Micro Controller）**来执行 DMA 程序，而不是简单的硬件状态机。驱动需要向 PL330 提交一段微代码（microcode）序列，控制器执行这段程序来完成数据搬移。

```
CPU（Linux 驱动）
    |
    | 生成 microcode 序列（保存在 mcode_cpu 缓冲区）
    |
    v
PL330 Manager Thread
    |
    | 通过 DMAGO 指令启动 Channel Thread
    v
PL330 Channel Thread 0..7
    |
    | 执行微代码：DMALD（加载）-> DMAST（存储）
    v
AXI/AHB 总线 --> 外设 / 内存
```

### 12.2 PL330 寄存器布局

关键寄存器定义（`pl330.c`，第 59–143 行）：

```c
#define DS        0x0     // DMA 状态寄存器
#define DPC       0x4     // DMA 程序计数器
#define INTEN     0x20    // 中断使能
#define INTSTATUS 0x28    // 中断状态
#define INTCLR    0x2c    // 中断清除

// 通道寄存器（以 0x8 为步长）
#define _CS   0x100       // 通道状态
#define CS(n) (_CS + (n)*0x8)
#define _SA   0x400       // 源地址
#define SA(n) (_SA + (n)*0x20)
#define _DA   0x404       // 目标地址
#define DA(n) (_DA + (n)*0x20)
#define _CC   0x408       // 通道控制（burst size/length 等）
#define CC(n) (_CC + (n)*0x20)

// 调试寄存器（用于下发 DMAGO）
#define DBGSTATUS 0xd00
#define DBGCMD    0xd04
#define DBGINST0  0xd08
#define DBGINST1  0xd0c

// 配置寄存器
#define CR0 0xe00         // 通道数、外设数、事件数
#define CRD 0xe14         // 数据总线宽度、缓冲深度
```

### 12.3 PL330 微代码指令集

PL330 支持一套专用指令集（第 197–235 行），驱动通过 `_emit_XXX()` 系列函数生成：

| 指令 | 操作码 | 描述 |
|------|--------|------|
| `DMAEND` | 0x00 | 结束传输 |
| `DMALD` | 0x04 | 从源地址加载数据 |
| `DMAST` | 0x08 | 向目标地址存储数据 |
| `DMALP` | 0x20 | 循环开始（loop） |
| `DMALPEND` | 0x28 | 循环结束 |
| `DMAWFP` | 0x30 | 等待外设请求 |
| `DMASTP` | 0x29 | 存储并向外设发信号 |
| `DMAFLUSHP` | 0x35 | 刷新外设 FIFO |
| `DMASEV` | 0x34 | 发送事件（触发中断） |
| `DMAGO` | 0xa0 | 启动通道线程 |

### 12.4 PL330 驱动关键结构体

**`pl330_dmac`**（第 465–507 行）——PL330 控制器的驱动表示：

```c
struct pl330_dmac {
    struct dma_device ddma;       // 嵌入 dma_device，提供注册接口
    struct list_head desc_pool;
    spinlock_t pool_lock;
    unsigned mcbufsz;             // 每通道微代码缓冲区大小
    void __iomem *base;           // 寄存器映射地址
    struct pl330_config pcfg;     // 从硬件寄存器读取的配置
    struct pl330_thread *channels; // 通道线程数组
    struct pl330_thread *manager;  // 管理线程
    struct tasklet_struct tasks;   // 错误处理 tasklet
    dma_addr_t mcode_bus;          // 微代码缓冲区总线地址
    void *mcode_cpu;               // 微代码缓冲区 CPU 地址
};
```

**`dma_pl330_desc`**（第 523–548 行）——描述符，同时包含通用层和 PL330 私有数据：

```c
struct dma_pl330_desc {
    struct list_head node;
    struct dma_async_tx_descriptor txd;  // 通用描述符
    struct pl330_xfer px;                // PL330 传输参数
    struct pl330_reqcfg rqcfg;          // PL330 请求配置
    enum desc_status status;
    int bytes_requested;
    bool last;
    struct dma_pl330_chan *pchan;
    enum dma_transfer_direction rqtype;
    unsigned peri:5;                    // 外设 ID（请求线）
};
```

### 12.5 PL330 通道状态机

```
UNINIT --> INIT --> DYING
             |
             | pl330_update() (IRQ)
             v
  STOPPED <--> EXECUTING
      ^             |
      |             | 外设请求
      |             v
      +------- WFP (等待外设)
```

---

## 13. 典型控制器：IOAT（Intel）

**文件**：`drivers/dma/ioat/init.c`

Intel I/OAT（I/O Acceleration Technology）是 Intel 服务器平台（Xeon）上的高性能 DMA 引擎，通过 PCIe 接入，专为网络数据包拷贝和存储加速设计。

### 13.1 IOAT 设备识别

IOAT 作为 PCI 设备注册，支持大量 Xeon 平台（`init.c`，第 30–114 行）：

```c
static const struct pci_device_id ioat_pci_tbl[] = {
    /* I/OAT v3 platforms */
    { PCI_VDEVICE(INTEL, PCI_DEVICE_ID_INTEL_IOAT_TBG0) },
    ...
    /* Sandy Bridge / Ivy Bridge / Haswell / Broadwell */
    { PCI_VDEVICE(INTEL, PCI_DEVICE_ID_INTEL_IOAT_SNB0) },
    ...
    /* I/OAT v3.4 platforms */
    { PCI_VDEVICE(INTEL, PCI_DEVICE_ID_INTEL_IOAT_ICX) },
    { 0, }
};
```

### 13.2 IOAT 与 PL330 的对比

| 特性 | PL330 | IOAT |
|------|-------|------|
| 接口 | AMBA/AXI | PCIe |
| 适用平台 | 嵌入式 ARM SoC | Intel Xeon 服务器 |
| 编程模型 | 微代码程序 | 描述符环（ring buffer） |
| 最大通道数 | 8 | 每设备 4–32 |
| 主要用途 | 外设 DMA、内存拷贝 | 网络拷贝、DCA |
| 模块参数 | 无 | `ioat_pending_level`、`ioat_interrupt_style` |

IOAT 还支持 DCA（Direct Cache Access），允许 DMA 数据直接写入 CPU 缓存，减少网络包处理的 LLC miss。

### 13.3 IOAT 模块参数（第 126–137 行）

```c
int ioat_dca_enabled = 1;
module_param(ioat_dca_enabled, int, 0644);

int ioat_pending_level = 7;
module_param(ioat_pending_level, int, 0644);
// 描述符积压到 7 个时自动触发 issue_pending

char ioat_interrupt_style[32] = "msix";
module_param_string(ioat_interrupt_style, ...);
// 支持 msix（默认）、msi、intx
```

---

## 14. 通道分配与 NUMA 感知

### 14.1 全局数据结构

**文件**：`drivers/dma/dmaengine.c`，第 60–63 行

```c
static DEFINE_MUTEX(dma_list_mutex);      // 保护 dma_device_list 和引用计数
static DEFINE_IDA(dma_ida);               // 设备 ID 分配
static LIST_HEAD(dma_device_list);        // 全局 DMA 设备链表
static long dmaengine_ref_count;          // 公共通道使用方引用计数
```

Per-CPU 通道查找表（第 262 行）：

```c
static struct dma_chan_tbl_ent __percpu *channel_table[DMA_TX_TYPE_END];
```

每个 CPU 对每种操作类型（memcpy、xor 等）缓存一个最优通道引用，使 `dma_find_channel()` 成为 O(1) 操作：

```c
struct dma_chan *dma_find_channel(enum dma_transaction_type tx_type)
{
    return this_cpu_read(channel_table[tx_type]->chan);
}
```

### 14.2 NUMA 感知通道选择

`dma_chan_is_local()`（第 304–309 行）：

```c
static bool dma_chan_is_local(struct dma_chan *chan, int cpu)
{
    int node = dev_to_node(chan->device->dev);
    return node == NUMA_NO_NODE ||
        cpumask_test_cpu(cpu, cpumask_of_node(node));
}
```

`min_chan()`（第 322–352 行）在选择通道时优先选同 NUMA 节点的通道，引用计数相同时选本地通道，本地通道不可用时才跨 NUMA：

```
min_chan() 选择逻辑：

  遍历所有设备的通道：
    - 记录全局最低引用计数通道 (min)
    - 记录本地 NUMA 最低引用计数通道 (localmin)

  返回 localmin ?? min
```

`dma_channel_rebalance()`（第 363–392 行）在设备注册/注销、客户端引用计数变化时触发，重新分配 per-CPU 通道表：

```c
static void dma_channel_rebalance(void)
{
    // 清空现有分配
    for_each_dma_cap_mask(cap, dma_cap_mask_all)
        for_each_possible_cpu(cpu)
            per_cpu_ptr(channel_table[cap], cpu)->chan = NULL;

    // 重新分配：每个 CPU 每种能力选最优通道
    for_each_dma_cap_mask(cap, dma_cap_mask_all)
        for_each_online_cpu(cpu) {
            chan = min_chan(cap, cpu);
            per_cpu_ptr(channel_table[cap], cpu)->chan = chan;
        }
}
```

### 14.3 通道引用计数管理

`dmaengine_get()` / `dmaengine_put()`（第 962–1018 行）用于内核子系统声明对 DMA 通道的使用意向：

```c
// 声明使用（如 md-raid 子系统启动时）
dmaengine_get();   // dmaengine_ref_count++，对所有非私有通道加 client_count

// 释放使用
dmaengine_put();   // dmaengine_ref_count--，对所有通道减 client_count
```

私有通道（`DMA_PRIVATE`）不参与这个引用计数机制，只能通过 `dma_request_chan()` 独占分配。

---

## 15. 驱动注册流程

### 15.1 dma_async_device_register

**文件**：`drivers/dma/dmaengine.c`，第 1171–1290 行

驱动调用此函数将 `dma_device` 注册到框架。注册时框架会进行严格的能力检查：

```c
// 宏展开：检查声明了能力但未提供对应函数指针的情况
#define CHECK_CAP(_name, _type)                                 \
{                                                               \
    if (dma_has_cap(_type, device->cap_mask) &&                \
        !device->device_prep_##_name) {                        \
        dev_err(...); return -EIO;                             \
    }                                                           \
}

CHECK_CAP(dma_memcpy,      DMA_MEMCPY);
CHECK_CAP(dma_xor,         DMA_XOR);
CHECK_CAP(dma_pq,          DMA_PQ);
CHECK_CAP(dma_memset,      DMA_MEMSET);
CHECK_CAP(dma_cyclic,      DMA_CYCLIC);
CHECK_CAP(interleaved_dma, DMA_INTERLEAVE);
```

同时检查必须实现的回调：`device_tx_status`（第 1209 行）和 `device_issue_pending`（第 1215 行）。

注册成功后（第 1229–1265 行）：
1. 若设备支持所有 async_tx 类型，框架自动设置 `DMA_ASYNC_TX` 能力位（第 1229–1230 行）。
2. 将设备加入 `dma_device_list`（第 1262 行）。
3. 触发 `dma_channel_rebalance()` 重新分配 per-CPU 通道表（第 1265 行）。

### 15.2 完整注册示意

```
驱动 probe() 函数:
  1. 分配 struct pl330_dmac（内嵌 dma_device）
  2. ioremap 寄存器
  3. 初始化 dma_device:
     dma_dev->dev = &pdev->dev;
     dma_cap_zero(dma_dev->cap_mask);
     dma_cap_set(DMA_MEMCPY, dma_dev->cap_mask);
     dma_cap_set(DMA_SLAVE, dma_dev->cap_mask);
     dma_dev->device_prep_dma_memcpy = pl330_prep_dma_memcpy;
     dma_dev->device_prep_slave_sg   = pl330_prep_slave_sg;
     dma_dev->device_tx_status       = pl330_tx_status;
     dma_dev->device_issue_pending   = pl330_issue_pending;
     ...
  4. 初始化通道列表:
     INIT_LIST_HEAD(&dma_dev->channels);
     list_add_tail(&pch->chan.device_node, &dma_dev->channels);
  5. 注册:
     dma_async_device_register(dma_dev);
     (或托管版 dmaenginem_async_device_register)
```

---

## 16. 调试接口

### 16.1 debugfs

**文件**：`drivers/dma/dmaengine.c`，第 66–144 行

框架在 `CONFIG_DEBUG_FS` 下创建 `/sys/kernel/debug/dmaengine/summary`（第 133 行）：

```c
debugfs_create_file("summary", 0444, rootdir, NULL,
                    &dmaengine_summary_fops);
```

输出示例：
```
dma0 (ffc00000.dma-controller): number of channels: 8
 dma0chan0    | 13800000.serial:tx
 dma0chan1    | 13800000.serial:rx
 dma0chan2    | in-use

dma1 (ioatdma): number of channels: 4
 dma1chan0    | in-use
```

若驱动提供了 `dbg_summary_show` 回调（第 958 行），则使用自定义输出；否则使用框架默认格式。

每个通道也有独立的 debugfs 目录（`dmaengine_debug_register()`，第 71–77 行）：

```c
dma_dev->dbg_dev_root = debugfs_create_dir(dev_name(dma_dev->dev), rootdir);
```

驱动可通过 `dmaengine_get_debugfs_root()` 获取根目录，在其下创建驱动私有调试文件。

### 16.2 sysfs

每个通道在 `/sys/class/dma/` 下有一个目录，提供（第 164–232 行）：

| 文件 | 内容 |
|------|------|
| `memcpy_count` | 该通道执行的 memcpy 操作次数（per-CPU 累计） |
| `bytes_transferred` | 该通道传输的总字节数 |
| `in_use` | 当前使用该通道的客户端数量 |

同时，`dma_request_chan()` 成功后会在 sysfs 中创建符号链接（第 866–870 行）：
- `chan->dev->device.kobj` 下：`slave` -> 外设设备
- 外设设备 `kobj` 下：`dma:tx` -> DMA 通道设备

---

## 17. 关键设计权衡

### 17.1 无锁热路径 vs 有锁管理路径

框架将锁分为两个层级：
- **管理路径**（注册/注销/分配）：使用 `dma_list_mutex`，允许睡眠。
- **传输路径**（submit/issue/status）：设计为无锁，依赖 per-CPU 通道表和原子操作。

这使得在高频率 DMA 提交场景下，框架层开销可以忽略不计。

### 17.2 通道私有 vs 共享

| 模式 | 标志 | 使用场景 |
|------|------|----------|
| 共享通道 | 无 `DMA_PRIVATE` | async_tx、内存拷贝，多方共用 |
| 私有通道 | `DMA_PRIVATE` | Slave DMA，一设备独占一通道 |

私有通道不进入 `channel_table`，不参与 `dmaengine_get/put` 引用计数管理，避免外设 DMA 通道被 RAID 模块"借走"。

### 17.3 virt-dma 的五队列设计

virt-dma 将描述符生命周期分为五个独立队列（allocated -> submitted -> issued -> completed -> terminated），每个状态转换都在 `vc.lock` 保护下进行，使得**中断上下文（ISR）和进程上下文可以安全并发操作**。

tasklet 作为"软中断到进程上下文"的桥梁，在中断上下文中调度，在软中断上下文中执行回调，避免在硬中断中做过多工作。

### 17.4 async_tx 的降级策略

当：
- 没有可用的 DMA 通道（`chan == NULL`）
- DMA 通道忙，描述符准备失败（`tx == NULL`）
- 对齐检查失败（`!is_dma_copy_aligned()`）

时，async_tx 自动回退到软件实现（CPU 执行 memcpy / xor），保证语义正确性，代价是不再异步。这是**性能可降级的健壮设计**。

### 17.5 Cookie 回绕安全性

`dma_async_is_complete()` 的条件逻辑专门处理了 32 位有符号整数回绕：当 `last_complete > last_used`（说明 cookie 从正数侧绕回 `DMA_MIN_COOKIE`）时，使用不同的比较逻辑，确保回绕不会导致状态误判。

---

## 18. dmatest 内核模块

**文件**：`drivers/dma/dmatest.c`

`dmatest` 是 Linux 内核内置的 DMA 功能测试模块，通过内核线程对 DMA 控制器执行系统性功能测试和性能基准测试。

### 18.1 模块参数完整列表

`dmatest` 通过 `module_param` 提供丰富的运行时配置（`dmatest.c`，第 24–93 行）：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `test_buf_size` | uint | 16384 | 测试缓冲区大小（字节） |
| `device` | string | 任意 | 指定测试哪个 DMA 设备（Bus ID） |
| `channel` | string | 任意 | 指定测试哪个通道 |
| `threads_per_chan` | uint | 1 | 每通道并发测试线程数 |
| `max_channels` | uint | 全部 | 最大使用通道数 |
| `iterations` | uint | 无限 | 测试迭代次数（0 = 无限） |
| `dmatest` | uint | 0 | 0=memcpy，1=memset |
| `xor_sources` | uint | 3 | XOR 测试源缓冲区个数 |
| `pq_sources` | uint | 3 | P+Q 测试源缓冲区个数 |
| `timeout` | int | 3000 | 传输超时（毫秒，-1=无限） |
| `noverify` | bool | false | 禁用数据验证 |
| `norandom` | bool | false | 禁用随机偏移（使用固定偏移） |
| `alignment` | int | -1 | 自定义对齐（2^alignment，-1=驱动默认） |
| `transfer_size` | uint | 0 | 固定传输大小（0=随机） |
| `polled` | bool | false | 使用轮询代替中断等待完成 |
| `nobounce` | bool | false | 禁止使用 swiotlb 缓冲区（使用 GFP_DMA） |
| `verbose` | bool | false | 打印每次成功测试的详细信息 |

### 18.2 核心数据结构

**`dmatest_params`**（第 113–129 行）——测试参数容器：

```c
struct dmatest_params {
    bool        nobounce;
    unsigned int buf_size;
    char        channel[20];
    char        device[32];
    unsigned int threads_per_chan;
    unsigned int max_channels;
    unsigned int iterations;
    unsigned int xor_sources;
    unsigned int pq_sources;
    int         timeout;
    bool        noverify;
    bool        norandom;
    int         alignment;
    unsigned int transfer_size;
    bool        polled;
};
```

**`dmatest_thread`**（第 229–241 行）——每个测试线程的状态：

```c
struct dmatest_thread {
    struct list_head    node;
    struct dmatest_info *info;
    struct task_struct  *task;      // kthread
    struct dma_chan     *chan;
    struct dmatest_data src;        // 源缓冲区（可多个，用于 XOR/PQ）
    struct dmatest_data dst;        // 目标缓冲区
    enum dma_transaction_type type; // MEMCPY / MEMSET / XOR / PQ
    wait_queue_head_t done_wait;
    struct dmatest_done test_done;
    bool done;
    bool pending;
};
```

**`dmatest_data`**（第 221–227 行）——缓冲区描述符：

```c
struct dmatest_data {
    u8      **raw;      // 原始分配指针（用于 kfree）
    u8      **aligned;  // 对齐后的指针（传给 DMA）
    gfp_t   gfp_flags;
    unsigned int cnt;   // 缓冲区个数（XOR 需要多个）
    unsigned int off;   // 当前传输偏移
};
```

### 18.3 测试数据模式

`dmatest` 使用特殊的位模式区分缓冲区角色（第 201–205 行）：

```
源缓冲区模式（PATTERN_SRC = 0x80）：
  bit 7 = 1  : 标识为源缓冲区
  bit 6 = 1  : 标识为"应被拷贝"区域（PATTERN_COPY = 0x40）
  bit 4:0    : 反转的地址计数器（用于检测地址偏移错误）

目标缓冲区模式（PATTERN_DST = 0x00）：
  bit 7 = 0  : 标识为目标缓冲区
  bit 5 = 1  : 标识为"应被覆写"区域（PATTERN_OVERWRITE = 0x20）
```

示例：假设在 DMA 完成后：
- 若目标缓冲区某字节的 bit 7 == 1，说明源缓冲区数据被错误写到了目标位置之外
- 若目标的 COPY 区域仍为 `PATTERN_DST`，说明 DMA 根本没有拷贝

### 18.4 dmatest_func：测试主循环

**文件**：`drivers/dma/dmatest.c`，第 574–946 行

```
dmatest_func() 执行流程：

1. 确定对齐要求（dev->copy_align / fill_align / xor_align / pq_align）
2. 为 src 和 dst 分配对齐缓冲区（考虑 alignment 参数）
3. 循环执行测试（直到 kthread_stop 或迭代次数耗尽）：
   a. 随机选择 len（受 transfer_size / buf_size 约束）
   b. 随机选择 src->off 和 dst->off（按 alignment 对齐）
   c. 初始化 src 缓冲区（PATTERN_SRC | PATTERN_COPY）
   d. 初始化 dst 缓冲区（PATTERN_DST | PATTERN_OVERWRITE）
   e. 调用 dma_map_page() 映射 DMA 地址
   f. 准备 TX 描述符（memcpy / memset / xor / pq）
   g. 设置 callback，提交并等待（回调或轮询）
   h. 验证：
      - src 的 COPY 区域未被修改（测试 DMA 是否写入了源）
      - dst 的 COPY 区域已被正确填充
      - dst 的非 COPY 区域未被修改（测试 DMA 是否越界）
4. 输出统计：总测试数、失败数、IOPS、吞吐量（KB/s）
```

关键的 DMA 映射与发送片段（第 759–814 行）：

```c
// 映射源缓冲区（DMA_TO_DEVICE）
um->addr[i] = dma_map_page(dma_dev, pg, pg_off, um->len, DMA_TO_DEVICE);
srcs[i] = um->addr[i] + src->off;

// 映射目标缓冲区（DMA_BIDIRECTIONAL 强制 writeback/invalidate）
dsts[i] = dma_map_page(dma_dev, pg, pg_off, um->len, DMA_BIDIRECTIONAL);

// 根据类型选择 prep 函数
if (thread->type == DMA_MEMCPY)
    tx = dev->device_prep_dma_memcpy(chan,
                                     dsts[0] + dst->off,
                                     srcs[0], len, flags);
else if (thread->type == DMA_XOR)
    tx = dev->device_prep_dma_xor(chan,
                                  dsts[0] + dst->off,
                                  srcs, src->cnt, len, flags);
else if (thread->type == DMA_PQ) {
    for (i = 0; i < dst->cnt; i++)
        dma_pq[i] = dsts[i] + dst->off;
    tx = dev->device_prep_dma_pq(chan, dma_pq, srcs,
                                 src->cnt, pq_coefs, len, flags);
}
```

### 18.5 polled 模式与中断模式对比

```
中断模式（默认）:
  cookie = tx->tx_submit(tx)
  dma_async_issue_pending(chan)
  wait_event_freezable_timeout(thread->done_wait, done->done,
                               msecs_to_jiffies(params->timeout))
  status = dma_async_is_tx_complete(chan, cookie, NULL, NULL)

轮询模式（polled=true）:
  cookie = tx->tx_submit(tx)
  status = dma_sync_wait(chan, cookie)   // 内部循环 + cpu_relax()
  dmaengine_terminate_sync(chan)         // 清理通道
```

轮询模式避免了中断开销，适合测试不支持中断的最简 DMA 控制器，但会占用 CPU 直到传输完成。

### 18.6 使用 dmatest 进行测试

通过 `sysfs` 接口（`/sys/module/dmatest/parameters/`）动态控制测试：

```bash
# 加载模块
modprobe dmatest

# 设置测试参数
echo "dma0chan0" > /sys/module/dmatest/parameters/channel
echo 65536 > /sys/module/dmatest/parameters/test_buf_size
echo 1000 > /sys/module/dmatest/parameters/iterations

# 启动测试
echo 1 > /sys/module/dmatest/parameters/run

# 等待完成（写入 run=0 也可以停止）
cat /sys/module/dmatest/parameters/wait

# 查看内核日志输出
dmesg | grep dmatest
# 输出示例：
# dmatest: dma0chan0-copy0: summary 1000 tests, 0 failures 350.00 iops 5600 KB/s (0)
```

---

## 19. Scatter-Gather 列表与 DMA Engine 深度集成

DMA Engine 框架与内核的 scatter-gather（SG）列表机制深度集成，这是实现零拷贝和高效 I/O 的关键。

### 19.1 scatterlist 数据结构

**文件**：`include/linux/scatterlist.h`

```c
struct scatterlist {
    unsigned long   page_link;    // 编码了 page 指针和链接标志
    unsigned int    offset;       // 在 page 内的偏移
    unsigned int    length;       // 数据段长度
    dma_addr_t      dma_address;  // DMA 映射后的总线地址
    unsigned int    dma_length;   // DMA 映射长度（可能合并了相邻段）
#ifdef CONFIG_NEED_SG_DMA_FLAGS
    unsigned int    dma_flags;    // P2P DMA 等标志
#endif
};
```

`page_link` 的低 2 位有特殊含义：
- bit 0：置 1 表示这是 chain entry（指向下一个 scatterlist 数组）
- bit 1：置 1 表示这是最后一个 entry（end marker）

这种编码允许 scatterlist 形成**链式数组**，突破单个数组大小的限制。

### 19.2 SG 表操作接口

```
scatterlist 构建流程：

sg_alloc_table(sgt, nents, GFP_KERNEL)
    |
    +--> 分配 scatterlist 数组（大于 SG_MAX_SINGLE_ALLOC 时自动分链）
    |
sg_set_buf(sg, buf, buflen) 或 sg_set_page(sg, page, len, offset)
    |
    +--> 填充每个 scatterlist 条目
    |
dma_map_sg(dev, sgl, nents, dir)
    |
    +--> 为每个 sg 段分配 DMA 地址（可能合并相邻物理段）
    +--> 返回实际映射的段数（<=nents，因为合并）
    |
dmaengine_prep_slave_sg(chan, sgl, mapped_nents, dir, flags)
    |
    +--> 驱动遍历 sg 生成硬件描述符链
    |
(传输完成后)
    |
dma_unmap_sg(dev, sgl, nents, dir)
    |
    +--> 释放 DMA 映射，CPU 可访问数据
    |
sg_free_table(sgt)
```

### 19.3 dmaengine_unmap_data：零拷贝内存管理

**文件**：`include/linux/dmaengine.h`，第 560–573 行

```c
struct dmaengine_unmap_data {
    u16 map_cnt;   // 总映射条目数（CONFIG_DMA_ENGINE_RAID 时 16 位）
    u8  to_cnt;    // DMA_TO_DEVICE 的条目数
    u8  from_cnt;  // DMA_FROM_DEVICE 的条目数
    u8  bidi_cnt;  // DMA_BIDIRECTIONAL 的条目数
    struct device *dev;
    struct kref kref;      // 引用计数（多个 tx 共享同一 unmap 数据）
    size_t len;
    dma_addr_t addr[];     // 柔性数组，存储所有 DMA 地址
};
```

`dmaengine_unmap_data` 通过引用计数管理，允许**多个描述符共享一组 DMA 映射**。在 async_tx 的 XOR 场景中，多个源页面映射到同一个 `unmap` 对象，最后一个完成的操作触发统一的取消映射，避免重复映射/取消映射的开销：

```c
// 设置 unmap 数据（由 async_tx 内部调用）
void dma_set_unmap(struct dma_async_tx_descriptor *tx,
                   struct dmaengine_unmap_data *unmap)
{
    kref_get(&unmap->kref);
    tx->unmap = unmap;
}

// 传输完成后释放映射（在 tx_descriptor 释放时自动调用）
void dmaengine_unmap_put(struct dmaengine_unmap_data *unmap)
{
    if (unmap)
        kref_put(&unmap->kref, dmaengine_unmap_release);
}
```

### 19.4 sg_dma_address 与 sg_dma_len 宏

DMA 映射完成后，通过专用宏访问映射结果：

```c
// 访问 DMA 地址和长度（映射后的值，可能与物理地址不同）
#define sg_dma_address(sg)  ((sg)->dma_address)
#define sg_dma_len(sg)      ((sg)->dma_length)

// 遍历已映射的 scatterlist
for_each_sg(sgl, sg, mapped_nents, i) {
    dma_addr_t dma_addr = sg_dma_address(sg);
    unsigned int len    = sg_dma_len(sg);
    // 将 (dma_addr, len) 写入硬件描述符
}
```

在支持 IOMMU 的系统上，`dma_map_sg()` 可能将多个物理不连续的段**合并为更少的 DMA 段**（如果它们在 IOVA 空间上连续），从而减少硬件描述符数量，提升 DMA 传输效率。

### 19.5 SG 与 DMA 的完整交互示意

```
用户/驱动层                  IOMMU/DMA API 层              硬件
    |                               |                        |
    | sg_alloc_table()              |                        |
    | sg_set_page() * N             |                        |
    |                               |                        |
    | dma_map_sg(dev, sg, N, dir)-->|                        |
    |                               | 计算 IOVA 需求         |
    |                               | iommu_map_sg(domain, .)|
    |                               | 建立 IOVA -> PA 映射   |
    |<-- mapped_nents (<=N) --------|                        |
    |                               |                        |
    | device_prep_slave_sg(chan,     |                        |
    |   sg, mapped_nents, dir, ..)  |                        |
    |-----> 遍历 sg                 |                        |
    |       for_each_sg {           |                        |
    |         sg_dma_address(s)     |                        |
    |         sg_dma_len(s)         |                        |
    |       }                       |                        |
    | 生成硬件 BD 链 ---------------------------------------->|
    |                               |                        | 启动 DMA
    |                               |                        | (使用 IOVA 地址)
    |                               |                        |
    | (完成中断)                    |                        |
    | dma_unmap_sg(dev, sg, N, dir) |                        |
    |                               | iommu_unmap(domain,..) |
    |                               | 释放 IOVA             |
```

---

## 20. async_tx 框架深度分析

**文件**：`crypto/async_tx/async_tx.c`、`include/linux/async_tx.h`

### 20.1 async_submit_ctl：提交控制结构

**文件**：`include/linux/async_tx.h`，第 62–75 行

```c
struct async_submit_ctl {
    enum async_tx_flags flags;                    // 提交标志
    struct dma_async_tx_descriptor *depend_tx;    // 前置依赖描述符
    dma_async_tx_callback cb_fn;                  // 完成回调
    void *cb_param;                               // 回调参数
    void *scribble;  // 调用方提供的临时空间（用于 DMA/page 地址转换）
};
```

`async_tx_flags` 枚举（第 53–59 行）：

```c
enum async_tx_flags {
    ASYNC_TX_XOR_ZERO_DST = (1 << 0), // XOR 前先将目标清零
    ASYNC_TX_XOR_DROP_DST = (1 << 1), // 目标地址同时是源地址之一
    ASYNC_TX_ACK          = (1 << 2), // 立即 ACK，不设依赖链
    ASYNC_TX_FENCE        = (1 << 3), // 后续操作需在此完成后执行
    ASYNC_TX_PQ_XOR_DST   = (1 << 4), // PQ RMW 模式
};
```

### 20.2 async_tx_submit：依赖链调度核心

**文件**：`crypto/async_tx/async_tx.c`，第 142–210 行

`async_tx_submit()` 是 async_tx 框架中最核心的调度函数，处理三种提交路径：

```
async_tx_submit(chan, tx, submit):

  case 1: 无依赖（depend_tx == NULL）
    --> 直接提交：tx->tx_submit(tx)

  case 2: 有依赖，同一通道
    --> ASYNC_TX_SUBMITTED: 链接到 depend_tx->next（在锁内）
        当 depend_tx 完成时，框架自动提交 tx

  case 3: 有依赖，不同通道（跨通道切换）
    --> ASYNC_TX_CHANNEL_SWITCH: 调用 async_tx_channel_switch()
        在 depend_tx 通道上准备一个 INTERRUPT 描述符
        INTERRUPT 完成时触发 tx 在新通道上的提交
```

跨通道切换的实现（第 64–123 行）：

```c
static void
async_tx_channel_switch(struct dma_async_tx_descriptor *depend_tx,
                        struct dma_async_tx_descriptor *tx)
{
    struct dma_chan *chan = depend_tx->chan;
    struct dma_device *device = chan->device;
    struct dma_async_tx_descriptor *intr_tx = (void *) ~0;

    txd_lock(depend_tx);
    // 尝试直接追加到 depend_tx
    if (txd_parent(depend_tx) && depend_tx->chan == tx->chan) {
        txd_chain(depend_tx, tx);
        intr_tx = NULL;
    }
    txd_unlock(depend_tx);

    if (!intr_tx) {
        // 已追加，直接 issue
        device->device_issue_pending(chan);
        return;
    }

    // 在源通道上创建一个 INTERRUPT 描述符，完成时触发 tx 的提交
    if (dma_has_cap(DMA_INTERRUPT, device->cap_mask))
        intr_tx = device->device_prep_dma_interrupt(chan, 0);

    if (intr_tx) {
        txd_chain(intr_tx, tx);
        txd_chain(depend_tx, intr_tx);
        device->device_issue_pending(chan);
    } else {
        // 回退：同步等待 depend_tx，然后直接提交 tx
        if (dma_wait_for_async_tx(depend_tx) != DMA_COMPLETE)
            panic("%s: DMA error\n", __func__);
        tx->tx_submit(tx);
    }
}
```

### 20.3 async_trigger_callback：纯回调描述符

**文件**：`crypto/async_tx/async_tx.c`，第 212–257 行

```c
struct dma_async_tx_descriptor *
async_trigger_callback(struct async_submit_ctl *submit)
```

此函数用于在 async_tx 依赖链的末尾注册一个回调，无需实际数据传输。它通过 `DMA_INTERRUPT` 能力在 DMA 通道上注册一个仅触发中断的描述符：

- 若通道支持 `DMA_INTERRUPT`：创建 interrupt-only 描述符，在 DMA 通道上触发
- 若不支持：调用 `async_tx_quiesce()` 同步等待，然后直接执行回调

### 20.4 async_tx_quiesce：同步等待

```c
void async_tx_quiesce(struct dma_async_tx_descriptor **tx)
{
    if (*tx) {
        BUG_ON(async_tx_test_ack(*tx));
        if (dma_wait_for_async_tx(*tx) != DMA_COMPLETE)
            panic("%s: DMA error waiting for transaction\n", __func__);
        async_tx_ack(*tx);
        *tx = NULL;
    }
}
```

`async_tx_quiesce()` 用于将异步执行转换为同步：等待指定描述符完成，然后清空引用，允许调用方安全地使用结果数据。

### 20.5 async_tx 初始化

**文件**：`crypto/async_tx/async_tx.c`，第 18–34 行

```c
static int __init async_tx_init(void)
{
    async_dmaengine_get();   // 增加 dmaengine_ref_count，分配公共通道
    printk(KERN_INFO "async_tx: api initialized (async)\n");
    return 0;
}

static void __exit async_tx_exit(void)
{
    async_dmaengine_put();   // 释放所有通道引用
}
```

`async_dmaengine_get()` 内部调用 `dmaengine_get()`，从而触发 `dma_channel_rebalance()`，将所有公共 DMA 通道分配到 per-CPU 的 `channel_table` 中，使后续 `async_tx_find_channel()` 可以 O(1) 时间找到最优通道。

### 20.6 RAID-6 恢复加速

**文件**：`crypto/async_tx/async_raid6_recov.c`

async_tx 还提供了 RAID-6 数据恢复（重建）的硬件加速接口，用于在磁盘失效时从奇偶校验重建数据：

```c
// 从 P 和 Q 恢复两块失效磁盘（双盘失效场景）
struct dma_async_tx_descriptor *
async_raid6_2data_recov(int disks, size_t bytes, int faila, int failb,
                        struct page **blocks, struct async_submit_ctl *submit);

// 从 P 恢复单块失效磁盘（单盘失效场景，与 XOR 等价）
struct dma_async_tx_descriptor *
async_raid6_datap_recov(int disks, size_t bytes, int faila,
                        struct page **blocks, struct async_submit_ctl *submit);
```

这些函数在内部会根据失效磁盘的位置和 GF(2^8) 系数，将恢复过程分解为多个 PQ 和 XOR 操作，构建 async_tx 依赖链，充分利用硬件 RAID 加速能力。

---

## 21. ASoC 音频中的 DMA 传输

ASoC（ALSA System on Chip）框架将 DMA Engine 作为音频数据传输的标准后端，通过 PCM DMA 层（`sound/core/pcm_dmaengine.c`）实现低延迟的循环音频传输。

### 21.1 整体架构

```
用户空间（播放/录音）
       |
   ALSA 框架（alsa-lib）
       |
   snd_pcm_write/read（内核 PCM 接口）
       |
   ASoC 层（sound/soc/）
       |  snd_soc_component_driver.ops
       |
+------+--------------------------------------+
|      ASoC Generic PCM DMA 层               |
|      sound/soc/soc-generic-dmaengine-pcm.c |
|                                             |
|  dmaengine_pcm_hw_params()                 |
|  dmaengine_pcm_trigger()                   |
|  dmaengine_pcm_pointer()                   |
+------+--------------------------------------+
       |
   DMA Engine（sound/core/pcm_dmaengine.c）
       |
   dmaengine_prep_dma_cyclic()
   dmaengine_submit()
   dma_async_issue_pending()
       |
   硬件 DMA 控制器（PL330 / EDMA / etc.）
       |
   I2S / SAI / PDM 外设 FIFO
       |
   DAC / ADC / CODEC
```

### 21.2 snd_dmaengine_dai_dma_data：DAI DMA 配置

**文件**：`include/sound/dmaengine_pcm.h`，第 77–88 行

```c
struct snd_dmaengine_dai_dma_data {
    dma_addr_t addr;            // 外设 FIFO 地址（DAC/ADC 寄存器）
    enum dma_slave_buswidth addr_width;  // FIFO 数据宽度
    u32 maxburst;               // 最大突发传输字数
    void *filter_data;          // 非 DT 平台的通道过滤数据
    const char *chan_name;      // DMA 通道名称（DT 中的 dma-names）
    unsigned int fifo_size;     // FIFO 大小（影响 hw.fifo_size）
    unsigned int flags;         // SND_DMAENGINE_PCM_DAI_FLAG_PACK 等
    void *peripheral_config;    // 驱动私有外设配置
    size_t peripheral_size;
    u32 port_window_size;       // 外设端口窗口大小
};
```

DAI 驱动（如 `sound/soc/fsl/fsl_sai.c`）在 `probe()` 或 `startup()` 阶段设置此结构并通过 `snd_soc_dai_set_dma_data()` 注册。

### 21.3 snd_hwparams_to_dma_slave_config：参数转换

**文件**：`sound/core/pcm_dmaengine.c`，第 54–86 行

```c
int snd_hwparams_to_dma_slave_config(const struct snd_pcm_substream *substream,
    const struct snd_pcm_hw_params *params,
    struct dma_slave_config *slave_config)
{
    enum dma_slave_buswidth buswidth;
    int bits = params_physical_width(params);  // 样本物理宽度

    // 根据位宽选择 DMA 传输宽度
    if (bits == 8)        buswidth = DMA_SLAVE_BUSWIDTH_1_BYTE;
    else if (bits == 16)  buswidth = DMA_SLAVE_BUSWIDTH_2_BYTES;
    else if (bits == 24)  buswidth = DMA_SLAVE_BUSWIDTH_3_BYTES;
    else if (bits <= 32)  buswidth = DMA_SLAVE_BUSWIDTH_4_BYTES;
    else                  buswidth = DMA_SLAVE_BUSWIDTH_8_BYTES;

    if (substream->stream == SNDRV_PCM_STREAM_PLAYBACK) {
        slave_config->direction = DMA_MEM_TO_DEV;
        slave_config->dst_addr_width = buswidth;
    } else {
        slave_config->direction = DMA_DEV_TO_MEM;
        slave_config->src_addr_width = buswidth;
    }
    slave_config->device_fc = false;
    return 0;
}
```

此函数将 ALSA 的 `snd_pcm_hw_params`（采样率、位深等）转换为 DMA 传输参数，是音频子系统与 DMA Engine 框架的桥梁。

### 21.4 dmaengine_pcm_prepare_and_submit：音频 Cyclic DMA 启动

**文件**：`sound/core/pcm_dmaengine.c`，第 150–177 行

```c
static int dmaengine_pcm_prepare_and_submit(struct snd_pcm_substream *substream)
{
    struct dmaengine_pcm_runtime_data *prtd = substream_to_prtd(substream);
    struct dma_chan *chan = prtd->dma_chan;
    struct dma_async_tx_descriptor *desc;
    enum dma_transfer_direction direction;
    unsigned long flags = DMA_CTRL_ACK;

    direction = snd_pcm_substream_to_dma_direction(substream);

    if (!substream->runtime->no_period_wakeup)
        flags |= DMA_PREP_INTERRUPT;    // 每个 period 完成后触发中断

    prtd->pos = 0;
    desc = dmaengine_prep_dma_cyclic(chan,
        substream->runtime->dma_addr,   // DMA 缓冲区物理地址
        snd_pcm_lib_buffer_bytes(substream),  // 总缓冲区大小
        snd_pcm_lib_period_bytes(substream),  // 每个周期大小
        direction, flags);

    if (!desc)
        return -ENOMEM;

    desc->callback = dmaengine_pcm_dma_complete;  // period 完成回调
    desc->callback_param = substream;
    prtd->cookie = dmaengine_submit(desc);
    return 0;
}
```

这里使用了 `dmaengine_prep_dma_cyclic()`，实现音频的连续循环 DMA 传输。

### 21.5 snd_dmaengine_pcm_trigger：PCM 状态机

**文件**：`sound/core/pcm_dmaengine.c`，第 189–224 行

```c
int snd_dmaengine_pcm_trigger(struct snd_pcm_substream *substream, int cmd)
{
    switch (cmd) {
    case SNDRV_PCM_TRIGGER_START:
        ret = dmaengine_pcm_prepare_and_submit(substream);
        dma_async_issue_pending(prtd->dma_chan);
        break;
    case SNDRV_PCM_TRIGGER_RESUME:
    case SNDRV_PCM_TRIGGER_PAUSE_RELEASE:
        dmaengine_resume(prtd->dma_chan);      // 从暂停状态恢复
        break;
    case SNDRV_PCM_TRIGGER_SUSPEND:
        if (runtime->info & SNDRV_PCM_INFO_PAUSE)
            dmaengine_pause(prtd->dma_chan);   // 支持暂停则暂停
        else
            dmaengine_terminate_async(prtd->dma_chan);  // 否则终止
        break;
    case SNDRV_PCM_TRIGGER_PAUSE_PUSH:
        dmaengine_pause(prtd->dma_chan);
        break;
    case SNDRV_PCM_TRIGGER_STOP:
        dmaengine_terminate_async(prtd->dma_chan);
        break;
    }
}
```

PCM trigger 命令与 DMA 操作的对应关系：
```
TRIGGER_START  --> dmaengine_prep_dma_cyclic() + issue_pending()
TRIGGER_PAUSE  --> dmaengine_pause()
TRIGGER_RESUME --> dmaengine_resume()
TRIGGER_STOP   --> dmaengine_terminate_async()
```

### 21.6 snd_dmaengine_pcm_pointer：位置查询

**文件**：`sound/core/pcm_dmaengine.c`，第 251–272 行

```c
snd_pcm_uframes_t snd_dmaengine_pcm_pointer(struct snd_pcm_substream *substream)
{
    struct dmaengine_pcm_runtime_data *prtd = substream_to_prtd(substream);
    struct snd_pcm_runtime *runtime = substream->runtime;
    struct dma_tx_state state;
    enum dma_status status;
    unsigned int buf_size;
    unsigned int pos = 0;

    status = dmaengine_tx_status(prtd->dma_chan, prtd->cookie, &state);
    if (status == DMA_IN_PROGRESS || status == DMA_PAUSED) {
        buf_size = snd_pcm_lib_buffer_bytes(substream);
        if (state.residue > 0 && state.residue <= buf_size)
            pos = buf_size - state.residue;  // 利用 residue 计算精确位置

        // in_flight_bytes 转换为帧延迟（用于 delay 报告）
        runtime->delay = bytes_to_frames(runtime, state.in_flight_bytes);
    }

    return bytes_to_frames(runtime, pos);
}
```

`state.residue` 字段是音频延迟计算的关键——它表示当前 DMA 传输中还剩余多少字节，用于计算音频 DMA 播放位置（`hw_ptr`），保证 ALSA 时序精度。

### 21.7 音频 DMA 通道请求

**文件**：`sound/core/pcm_dmaengine.c`，第 283–294 行

```c
struct dma_chan *snd_dmaengine_pcm_request_channel(dma_filter_fn filter_fn,
    void *filter_data)
{
    dma_cap_mask_t mask;
    dma_cap_zero(mask);
    dma_cap_set(DMA_SLAVE, mask);
    dma_cap_set(DMA_CYCLIC, mask);   // 音频必须支持 cyclic
    return dma_request_channel(mask, filter_fn, filter_data);
}
```

音频使用的 DMA 通道必须同时支持 `DMA_SLAVE` 和 `DMA_CYCLIC` 能力，这是硬性要求。不支持 cyclic 的 DMA 控制器无法直接用于 ASoC。

### 21.8 ASoC Generic PCM DMA 层

**文件**：`sound/soc/soc-generic-dmaengine-pcm.c`

Generic PCM DMA 层提供了 `snd_dmaengine_pcm_config` 配置体系，使音频 SoC 驱动无需编写大量样板代码：

```c
static const struct snd_dmaengine_pcm_config fsl_pcm_config = {
    .prepare_slave_config = snd_dmaengine_pcm_prepare_slave_config,
    .prealloc_buffer_size = 512 * 1024,  // 512KB 预分配 DMA 缓冲区
};

// 注册 Generic DMA PCM 组件
devm_snd_dmaengine_pcm_register(&pdev->dev, &fsl_pcm_config, 0);
```

`dmaengine_pcm_hw_params()`（第 76–95 行）在 hw_params 阶段将 PCM 参数转换为 DMA 配置并下发给控制器：

```c
static int dmaengine_pcm_hw_params(struct snd_soc_component *component,
                                   struct snd_pcm_substream *substream,
                                   struct snd_pcm_hw_params *params)
{
    struct dmaengine_pcm *pcm = soc_component_to_pcm(component);
    struct dma_chan *chan = snd_dmaengine_pcm_get_chan(substream);
    struct dma_slave_config slave_config;

    memset(&slave_config, 0, sizeof(slave_config));
    ret = pcm->config->prepare_slave_config(substream, params, &slave_config);
    return dmaengine_slave_config(chan, &slave_config);
}
```

---

## 22. IOMMU 与 DMA Engine 协作

IOMMU（Input/Output Memory Management Unit）通过虚拟化 DMA 地址空间，为 DMA 操作提供内存隔离、地址转换和保护功能。

### 22.1 IOMMU DMA 架构概览

```
设备驱动
    |
    | dma_map_sg() / dma_map_page() / dma_alloc_coherent()
    v
DMA API 层（include/linux/dma-mapping.h）
    |
    +--[无 IOMMU]---> 直接物理地址（phys == dma addr）
    |
    +--[有 IOMMU]---> dma-iommu.c（drivers/iommu/dma-iommu.c）
                           |
                           | 1. 从 IOVA 域分配虚拟地址
                           | 2. iommu_map(domain, iova, phys, size, prot)
                           | 3. 返回 IOVA 地址给设备驱动
                           |
                        IOMMU 硬件（ARM SMMU / Intel VT-d）
                           |
                           | IOVA -> PA 地址转换
                           v
                        物理内存
```

### 22.2 iommu_dma_cookie：DMA 管理上下文

**文件**：`drivers/iommu/dma-iommu.c`，第 57–77 行

```c
struct iommu_dma_cookie {
    struct iova_domain iovad;           // IOVA 分配器（RB 树）
    struct list_head msi_page_list;     // MSI 地址映射列表
    union {
        struct iova_fq *single_fq;          // 单队列模式
        struct iova_fq __percpu *percpu_fq; // per-CPU 队列模式（默认）
    };
    atomic64_t fq_flush_start_cnt;     // IOTLB flush 开始计数
    atomic64_t fq_flush_finish_cnt;    // IOTLB flush 完成计数
    struct timer_list fq_timer;        // 定时刷新定时器
    atomic_t fq_timer_on;
    struct iommu_domain *fq_domain;    // flush queue 对应的 IOMMU domain
    struct iommu_dma_options options;
};
```

`iovad`（`struct iova_domain`）使用红黑树管理 IOVA 空间，支持从指定大小对齐处快速分配连续 IOVA 范围。

### 22.3 iommu_dma_map_sg：SG 列表 IOMMU 映射

**文件**：`drivers/iommu/dma-iommu.c`，第 1388–1507 行

这是最复杂的 IOMMU-DMA 交互路径，处理 scatter-gather 列表的 IOMMU 映射：

```c
int iommu_dma_map_sg(struct device *dev, struct scatterlist *sg, int nents,
        enum dma_data_direction dir, unsigned long attrs)
{
    struct iommu_domain *domain = iommu_get_dma_domain(dev);
    struct iommu_dma_cookie *cookie = domain->iova_cookie;
    struct iova_domain *iovad = &cookie->iovad;
    size_t iova_len = 0;

    // Phase 1: 遍历 sg 列表，计算所需 IOVA 总长度
    // 同时在 sg->dma_address 中暂存对齐偏移（巧妙复用字段）
    for_each_sg(sg, s, nents, i) {
        size_t s_iova_off = iova_offset(iovad, s->offset);
        // 临时修改 s->offset 以对齐 IOVA 页
        sg_dma_address(s) = s_iova_off;  // 暂存偏移
        sg_dma_len(s) = s->length;       // 暂存原始长度
        s->offset -= s_iova_off;
        s->length = iova_align(iovad, s->length + s_iova_off);
        iova_len += s->length;
    }

    // Phase 2: 一次性分配 iova_len 大小的 IOVA 空间
    iova = iommu_dma_alloc_iova(domain, iova_len, dma_get_mask(dev), dev);

    // Phase 3: 调用 IOMMU 驱动建立映射
    ret = iommu_map_sg(domain, iova, sg, nents, prot, GFP_ATOMIC);

    // Phase 4: 恢复 sg 的原始值，填入正确的 dma_address 和 dma_length
    return __finalise_sg(dev, sg, nents, iova);
}
```

关键设计：**通过临时修改 `sg->dma_address` 暂存对齐偏移**，仅需一次 IOVA 分配就覆盖所有段，大幅减少 IOTLB 条目数量。

### 22.4 IOVA Flush Queue：延迟 IOTLB 刷新

**文件**：`drivers/iommu/dma-iommu.c`，第 105–247 行

IOTLB（IOMMU TLB）刷新是代价极高的操作，必须在所有 CPU 上同步执行。flush queue 通过**批量延迟刷新**来均摊开销：

```
iommu_dma_unmap_sg() --> queue_iova() 入队
                              |
                              v
                     per-CPU flush queue（iova_fq）
                              |
                              | 满了 / 定时器触发
                              v
                     fq_flush_iotlb()
                       domain->ops->flush_iotlb_all()
                              |
                              v
                     释放已刷新的 IOVA
```

per-CPU flush queue 每个 CPU 最多缓存 `IOVA_DEFAULT_FQ_SIZE`（256 项）待刷新的 IOVA。当队列满时才触发全局 IOTLB 刷新，同时通过 `fq_flush_start_cnt` / `fq_flush_finish_cnt` 原子计数器追踪刷新进度，避免释放尚未刷新的 IOVA。

```
per-CPU flush queue 结构（iova_fq）:
+----+----+----+----+..........+----+
| e0 | e1 | e2 | e3 |          | eN |
+----+----+----+----+..........+----+
  ^head                            ^tail

iova_fq_entry:
  .iova_pfn   -- 待释放的 IOVA 页帧号
  .pages      -- 页数
  .freelist   -- 对应的物理页列表
  .counter    -- 入队时的 flush_start_cnt（用于判断是否可以释放）
```

### 22.5 IOMMU 对 DMA Engine 的透明性

对于 DMA Engine 驱动（如 PL330）来说，IOMMU 的存在是**完全透明的**：

1. 驱动通过 `dma_map_sg()` 或 `dma_map_page()` 获取 DMA 地址
2. 若系统有 IOMMU，返回的是 IOVA；若没有，返回的是物理地址
3. 驱动将这些地址写入硬件描述符，DMA 控制器用这些地址访问内存
4. DMA 控制器发出的总线地址经过 IOMMU 翻译后变为物理地址

这种透明性使得同一个 DMA 驱动可以在有/无 IOMMU 的系统上运行，无需任何修改。

### 22.6 DMA_ATTR_SKIP_CPU_SYNC：控制缓存维护

在非缓存一致性系统（如 ARM 非 CCI 互联）中，DMA 操作前后需要刷新 CPU 缓存。`DMA_ATTR_SKIP_CPU_SYNC` 属性允许调用方接管缓存维护责任：

```c
// 带属性的 SG 映射（跳过 CPU 同步）
int dma_map_sgtable(struct device *dev, struct sg_table *sgt,
                    enum dma_data_direction dir, unsigned long attrs);
```

在 `iommu_dma_map_sg()` 中（第 1412–1413 行）：

```c
if (!(attrs & DMA_ATTR_SKIP_CPU_SYNC))
    iommu_dma_sync_sg_for_device(dev, sg, nents, dir);
```

若未设置 `SKIP_CPU_SYNC`，框架会自动调用 `arch_sync_dma_for_device()` 刷新缓存，确保 DMA 看到最新的内存内容（写传输）或 CPU 不会读到缓存中的旧数据（读传输）。

---

## 23. DMA 描述符管理与内存池

DMA 描述符是 DMA Engine 框架中分配/释放最频繁的对象，高效的描述符内存管理对系统性能至关重要。

### 23.1 描述符池设计模式

大多数 DMA 驱动使用预分配的描述符池（descriptor pool）来避免频繁的动态内存分配：

```
驱动初始化（device_alloc_chan_resources）:
    |
    | dma_pool_create() 或 dmaengine_desc_alloc_pool
    v
描述符池（N 个预分配描述符）
    |
    | 链表连接
    v
+------+    +------+    +------+    +------+
| desc0|<-->| desc1|<-->| desc2|<-->| desc3|  ...
+------+    +------+    +------+    +------+
 free_list（空闲队列）

使用时：
  从 free_list 取出 desc
  填充传输参数
  加入 submitted/issued 队列

完成时：
  清零 desc
  归还 free_list
```

典型实现（以 PL330 为例，`drivers/dma/pl330.c`）：

```c
// 从池中分配描述符
static struct dma_pl330_desc *pl330_get_desc(struct dma_pl330_chan *pch)
{
    struct pl330_dmac *pdmac = pch->dmac;
    struct dma_pl330_desc *desc = NULL;

    spin_lock_irqsave(&pdmac->pool_lock, flags);
    if (!list_empty(&pdmac->desc_pool)) {
        desc = list_first_entry(&pdmac->desc_pool,
                                struct dma_pl330_desc, node);
        list_del_init(&desc->node);
    }
    spin_unlock_irqrestore(&pdmac->pool_lock, flags);
    return desc;
}
```

### 23.2 DMA 一致性内存（Coherent Memory）

对于描述符本身（DMA 控制器和 CPU 都需要读写的内存），必须使用 DMA 一致性内存：

```c
// 分配 CPU/DMA 双方可见的一致性内存
void *dma_alloc_coherent(struct device *dev, size_t size,
                          dma_addr_t *dma_handle, gfp_t gfp);
```

在 PL330 中，微代码缓冲区（`mcode_cpu`）就是通过 `dma_alloc_coherent()` 分配的：CPU 写入微代码程序，PL330 从 DMA 地址执行该程序，无需显式缓存同步。

### 23.3 dma_pool：小块 DMA 内存分配

对于大量小型 DMA 描述符（如 IOAT 的描述符环），使用 `dma_pool` 比每次调用 `dma_alloc_coherent()` 更高效：

```c
// 创建 DMA 内存池（对象大小固定、对齐一致）
struct dma_pool *dma_pool_create(const char *name, struct device *dev,
                                  size_t size, size_t align, size_t allocation);

// 从池中分配
void *dma_pool_alloc(struct dma_pool *pool, gfp_t gfp_flags,
                     dma_addr_t *dma_handle);

// 归还到池
void dma_pool_free(struct dma_pool *pool, void *vaddr, dma_addr_t dma);

// 销毁池（在 device_free_chan_resources 中调用）
void dma_pool_destroy(struct dma_pool *pool);
```

### 23.4 描述符重用（DMA_CTRL_REUSE）

**文件**：`include/linux/dmaengine.h`，第 163 行（`DMA_CTRL_REUSE`）

设置 `DMA_CTRL_REUSE` 标志的描述符在完成后不会被释放，而是重新放入 `desc_allocated` 队列，可以通过再次调用 `tx_submit()` 重新提交，避免重复的描述符分配和填充开销：

```c
// 准备可重用描述符
tx = dmaengine_prep_dma_memcpy(chan, dst, src, len,
                                DMA_PREP_INTERRUPT | DMA_CTRL_REUSE);
cookie1 = dmaengine_submit(tx);
dma_async_issue_pending(chan);
// ... 等待完成 ...

// 无需重新 prep，直接再次提交
cookie2 = dmaengine_submit(tx);
dma_async_issue_pending(chan);
```

驱动在 `device_free_chan_resources()` 时需要调用 `dmaengine_desc_free()` 显式释放所有带 `REUSE` 标志的描述符。

---

## 24. DMA Engine 错误处理与恢复

### 24.1 传输错误检测

DMA 传输错误可通过以下途径检测：

**方式一：状态查询**

```c
enum dma_status status = dmaengine_tx_status(chan, cookie, &state);
if (status == DMA_ERROR) {
    dev_err(dev, "DMA transfer failed\n");
    dmaengine_terminate_sync(chan);
    // 重新配置并重试
}
```

**方式二：callback_result 回调**

```c
// 使用新式回调（携带结果）
static void my_dma_callback_result(void *param,
                                    const struct dmaengine_result *result)
{
    if (result->result != DMA_TRANS_NOERROR) {
        pr_err("DMA error: %d, residue: %u\n",
               result->result, result->residue);
    }
}

tx->callback_result = my_dma_callback_result;
tx->callback_param = priv;
```

`dmaengine_result.result` 枚举（`include/linux/dmaengine.h`）：

```c
enum dmaengine_tx_result {
    DMA_TRANS_NOERROR = 0,    // 传输成功
    DMA_TRANS_READ_FAILED,    // 读取内存时出错（总线错误）
    DMA_TRANS_WRITE_FAILED,   // 写入内存时出错
    DMA_TRANS_ABORTED,        // 传输被中止
};
```

### 24.2 terminate_all 与 synchronize 的区别

```
dmaengine_terminate_async(chan):
  - 异步中止：通知硬件停止，但不等待完成
  - 不睡眠，可在原子上下文调用
  - 调用后通道的状态是"正在停止"，不保证完全停止

dmaengine_synchronize(chan):
  - 同步等待：确保 terminate_async 已完全生效
  - 可能睡眠
  - 调用后保证：所有 pending 的回调已执行完毕，所有传输已停止

dmaengine_terminate_sync(chan):
  - 等价于 terminate_async() + synchronize()
  - 最安全的停止方式，适合 release/remove 路径
```

重要警告：调用 `terminate_async()` 后、`synchronize()` 之前，不能释放 DMA 通道使用的内存，因为 DMA 可能仍在使用（写入）这些内存。

### 24.3 virt-dma 中的终止处理

**文件**：`drivers/dma/virt-dma.c`，`vchan_get_all_descriptors()`

```
terminate_all 的实现流程（基于 virt-dma）:

1. 驱动 device_terminate_all():
   a. 通知硬件停止（写寄存器）
   b. 调用 vchan_get_all_descriptors(vc, &head)
      - 将 desc_issued 和 desc_submitted 链表中的描述符全部收集到 head
      - 加入 desc_terminated（不释放，等待 synchronize 后释放）
   c. 返回

2. synchronize():
   a. 等待硬件完全停止（可能 spin wait 或 sleep）
   b. 调用 vchan_dma_desc_free_list(vc, &head)
      - 释放 desc_terminated 中的所有描述符
   c. 返回
```

这种两阶段设计确保在硬件完全停止之前，描述符对应的内存不会被释放，避免 DMA 写入已释放内存。

---

## 25. 高级 DMA 特性：Metadata 与 Descriptor Reuse

### 25.1 描述符 Metadata

**文件**：`include/linux/dmaengine.h`，第 577–585 行

```c
struct dma_descriptor_metadata_ops {
    int (*attach)(struct dma_async_tx_descriptor *desc, void *data,
                  size_t len);           // 附加 metadata 到描述符
    void *(*get_ptr)(struct dma_async_tx_descriptor *desc,
                     size_t *payload_len, size_t *max_len);  // 获取 metadata 指针
    int (*set_len)(struct dma_async_tx_descriptor *desc,
                   size_t payload_len);  // 设置实际 metadata 长度
};
```

Metadata 用于在 DMA 传输旁路传递额外信息，典型应用：
- **SPI/I2C 芯片选择**：在 DMA 描述符中携带 CS 控制信息
- **网络包头**：携带网络包的 checksum/VLAN tag
- **音频格式**：携带 IEC60958/HDMI 音频格式标记

`dma_desc_metadata_mode` 枚举定义了两种模式：
- `DESC_METADATA_CLIENT`：客户端管理 metadata 缓冲区（指针有效期由客户端保证）
- `DESC_METADATA_ENGINE`：DMA 引擎内部管理 metadata（通过 `attach()` 拷贝数据）

### 25.2 DMA_REPEAT 与 DMA_LOAD_EOT

这两个新增的传输类型（`include/linux/dmaengine.h`，第 68–69 行）用于支持更高效的循环传输：

```
DMA_REPEAT：
  - 描述符在完成后自动重新触发
  - 类似 cyclic，但每次重复可以通过 DMA_PREP_LOAD_EOT 替换
  - 应用：需要动态更新循环缓冲区内容的场景

DMA_LOAD_EOT（End of Transfer Load）：
  - 在当前传输快结束时，替换下一次的描述符
  - 与 DMA_PREP_REPEAT 配合实现"滚动更新"循环传输
  - 应用：持续流式传输中需要动态切换数据源的场景
```

使用示例（概念性）：

```c
// 准备一个循环传输
tx = dmaengine_prep_dma_memcpy(chan, dst, src1, len,
                                DMA_PREP_REPEAT | DMA_PREP_INTERRUPT);
cookie = dmaengine_submit(tx);
dma_async_issue_pending(chan);

// 在回调中替换下一次传输的源（通过 DMA_PREP_LOAD_EOT）
tx_new = dmaengine_prep_dma_memcpy(chan, dst, src2, len,
                                    DMA_PREP_LOAD_EOT);
dmaengine_submit(tx_new);
```

---

## 26. 典型控制器深度分析：IMX SDMA

**文件**：`drivers/dma/imx-sdma.c`

i.MX SDMA（Smart Direct Memory Access）是 NXP/Freescale i.MX SoC 中的 DMA 控制器，具有可编程性强的特点，使用独立的 SDMA 脚本（scripts）来处理各种外设协议。

### 26.1 SDMA 架构特点

```
ARM CPU
    |
    | 加载 SDMA 固件（firmware）
    v
SDMA 核心（32 位 RISC 处理器）
    |
    | 执行 SDMA 脚本（针对不同外设优化的程序）
    v
SDMA 通道（32 个）
    |
    | 各通道绑定不同的 SDMA 脚本
    v
外设（UART、SPI、I2C、SPDIF、ESAI 等）
```

SDMA 与 PL330 的核心区别：SDMA 的"微代码"以固件形式提供，驱动只需指定哪个脚本、哪些参数，而 PL330 的微代码由驱动实时生成。

### 26.2 SDMA 驱动关键结构

```c
struct sdma_channel {
    struct virt_dma_chan     vc;         // 基于 virt-dma 实现
    struct sdma_engine       *sdma;
    enum sdma_transfer_type  direction;
    struct dma_slave_config  slave_config;
    enum sdma_peripheral_type peripheral_type;
    unsigned int             event_id0;  // SDMA 事件 ID（外设请求线）
    unsigned int             event_id1;
    struct sdma_buffer_descriptor *bd;  // 缓冲区描述符数组
    dma_addr_t               bd_phys;
    unsigned int             buf_tail;
    unsigned int             buf_ptail;
    unsigned int             num_bd;
    struct sdma_context_data *context;  // SDMA 通道上下文
    struct sdma_script_start_addrs *script_addrs;  // 脚本地址表
};
```

### 26.3 SDMA 固件加载

SDMA 在 `probe()` 时通过 `request_firmware()` 异步加载固件文件（如 `sdma-imx6q.bin`）。固件包含所有 SDMA 脚本的二进制代码和地址表，驱动解析后写入 SDMA 的 RAM：

```
imx_sdma_probe()
    |
    +--> request_firmware_nowait("sdma-imx6q.bin", ...)
    |
    v  (固件加载完成回调)
sdma_load_firmware()
    |
    +--> 验证 SDMA 固件头（magic、版本）
    +--> sdma_load_script() -- 将脚本代码写入 SDMA RAM
    +--> 记录各外设脚本的起始地址
```

### 26.4 SDMA 通道上下文与脚本选择

每个 SDMA 通道有独立的 32 字上下文（Context）寄存器，保存脚本的执行状态：

```c
struct sdma_context_data {
    struct sdma_state_registers  channel_state;  // 通道状态寄存器
    u32 gReg[8];       // 通用寄存器
    u32 mda;           // 主目标地址
    u32 msa;           // 主源地址
    u32 ms;            // 主统计寄存器
    u32 md;            // 主数据寄存器
    u32 pda;           // 外设目标地址
    u32 psa;           // 外设源地址
    u32 ps;            // 外设统计
    u32 pd;            // 外设数据
    u32 ca;            // 代码地址（脚本 PC）
    u32 cs;            // 代码状态
    u32 dda;           // 描述符目标地址
    u32 dsa;           // 描述符源地址
    u32 ds;            // 描述符统计
    u32 dd;            // 描述符数据
};
```

脚本选择逻辑根据外设类型（UART RX/TX、SPI、I2C 等）和传输方向自动选择合适的 SDMA 脚本地址。

---

## 27. 性能分析与优化策略

### 27.1 DMA Engine 性能的关键因素

影响 DMA 传输性能的因素按重要性排序：

```
1. 硬件能力上限（总线带宽、DMA 突发长度）
   |
2. 描述符准备开销（CPU 时间 + 内存映射）
   |
3. 中断频率（每次完成触发一次中断 vs 批量完成）
   |
4. IOVA 分配与 IOTLB 刷新（有 IOMMU 时）
   |
5. 缓存一致性维护（非 CCI 系统需要显式刷缓存）
   |
6. 描述符链深度（硬件队列深度 vs 提交频率）
```

### 27.2 吞吐量优化：批量提交

避免每次传输都调用 `dma_async_issue_pending()`，而是积累多个描述符后一次性触发：

```c
// 低效：每提交一个就触发
for (i = 0; i < N; i++) {
    tx[i] = dmaengine_prep_dma_memcpy(...);
    cookie[i] = dmaengine_submit(tx[i]);
    dma_async_issue_pending(chan);  // 每次都触发！
}

// 高效：批量提交后统一触发
for (i = 0; i < N; i++) {
    tx[i] = dmaengine_prep_dma_memcpy(...);
    cookie[i] = dmaengine_submit(tx[i]);
    // 不触发
}
dma_async_issue_pending(chan);  // 一次触发所有 N 个传输
```

IOAT 驱动中的 `ioat_pending_level` 参数（默认 7）就是这种优化的体现：积累 7 个描述符后自动触发，减少 MMIO 写入次数。

### 27.3 延迟优化：减少描述符准备开销

**描述符重用（DMA_CTRL_REUSE）**：对于固定大小、固定地址的周期性传输，避免每次重新分配和填充描述符。

**per-CPU 通道表**：`dma_find_channel()` 通过 `this_cpu_read()` 实现 O(1) 通道查找，避免加锁。

**锁粒度优化**：virt-dma 的 `vc->lock` 是 spinlock，只在状态转换时持有，中断处理路径极短（只做 `list_add + tasklet_schedule`），避免在 IRQ 上下文持锁过久。

### 27.4 IOMMU 场景优化

**IOVA 缓存**：`alloc_iova_fast()` 使用 per-CPU 缓存的 IOVA 块（rcache），避免每次都查 RB 树：

```
IOVA 分配优化路径:
  1. 先查 per-CPU rcache（无锁，极快）
  2. rcache miss -> 批量分配一块 IOVA 填充 rcache
  3. 仍然失败 -> 查 RB 树（慢路径）
```

**flush queue 合并**：`queue_iova()` 将 IOVA 释放推迟到定时器或队列满，通过批量 IOTLB 刷新均摊高昂的 flush 开销。

### 27.5 dmatest 性能基准结果解读

`dmatest` 的输出格式如下：

```
dmatest: dma0chan0-copy0: summary 1000 tests, 0 failures 350.23 iops 5603 KB/s (0)
                                                          ^          ^
                                                     IOPS（使用定点算术）
                                                                   吞吐量（KB/s）
```

- **IOPS**：每秒完成的 DMA 传输次数（不含 DMA 时间以外的开销）
- **KB/s**：实际测量的有效传输带宽（扣除了 CPU 端初始化和验证时间）
- **failures**：数据验证失败次数（不为 0 说明 DMA 数据损坏）

性能数据参考（典型嵌入式 ARM 系统）：

| 传输类型 | 缓冲区大小 | 典型吞吐量 |
|----------|------------|------------|
| memcpy | 64KB | 500-2000 MB/s |
| memcpy | 4KB | 100-500 MB/s（描述符准备开销显著） |
| slave SG | 4KB * 8 | 200-1000 MB/s |
| cyclic audio | 48kHz*2ch*32bit | ~4 MB/s（小带宽高实时性） |

### 27.6 调试技巧

**查看当前通道分配状态**：

```bash
# 查看所有 DMA 通道和其使用者
cat /sys/kernel/debug/dmaengine/summary

# 查看通道统计
cat /sys/class/dma/dma0chan0/bytes_transferred
cat /sys/class/dma/dma0chan0/memcpy_count
```

**追踪 DMA 传输**（需要 ftrace）：

```bash
echo 'dma:dma_map_sg dma:dma_unmap_sg' > /sys/kernel/debug/tracing/set_event
echo 1 > /sys/kernel/debug/tracing/tracing_on
cat /sys/kernel/debug/tracing/trace
```

**检查 IOMMU 映射**：

```bash
# ARM SMMU 的 IOVA 统计
cat /sys/kernel/debug/iommu/dma-api/maps
```

---

## 关键文件索引

| 文件 | 说明 |
|------|------|
| `include/linux/dmaengine.h` | 核心接口定义：所有数据结构、内联函数、枚举 |
| `drivers/dma/dmaengine.c` | 框架实现：设备注册、通道分配、NUMA 感知 |
| `drivers/dma/dmaengine.h` | 驱动内部接口：cookie 操作、回调辅助函数 |
| `drivers/dma/virt-dma.h` | 虚拟通道抽象层：队列管理、tasklet 调度 |
| `drivers/dma/virt-dma.c` | 虚拟通道抽象层实现 |
| `drivers/dma/pl330.c` | ARM PL330 控制器驱动：微代码生成、外设 DMA |
| `drivers/dma/ioat/init.c` | Intel IOAT 控制器驱动入口 |
| `drivers/dma/imx-sdma.c` | NXP i.MX SDMA 控制器驱动 |
| `drivers/dma/dmatest.c` | DMA 功能测试模块 |
| `crypto/async_tx/async_tx.c` | async_tx 框架核心：依赖链调度 |
| `crypto/async_tx/async_memcpy.c` | async_tx 内存拷贝：DMA/CPU 双路径 |
| `crypto/async_tx/async_xor.c` | async_tx XOR：RAID-5 硬件加速 |
| `crypto/async_tx/async_pq.c` | async_tx PQ：RAID-6 硬件加速 |
| `crypto/async_tx/async_raid6_recov.c` | RAID-6 数据恢复加速 |
| `include/linux/async_tx.h` | async_tx 接口定义 |
| `sound/core/pcm_dmaengine.c` | ALSA PCM DMA Engine 后端 |
| `sound/soc/soc-generic-dmaengine-pcm.c` | ASoC Generic PCM DMA 层 |
| `include/sound/dmaengine_pcm.h` | 音频 DMA 接口定义 |
| `drivers/iommu/dma-iommu.c` | IOMMU-DMA 胶水层：IOVA 管理、flush queue |
| `include/linux/dma-mapping.h` | DMA 映射 API：dma_map_sg、dma_alloc_coherent |
| `drivers/dma/of-dma.c` | 设备树 DMA 通道解析 |
| `drivers/dma/acpi-dma.c` | ACPI DMA 通道解析 |

---

*由 Claude Code 分析生成*

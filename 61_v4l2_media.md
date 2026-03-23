# Linux 内核 V4L2 与 Media 子系统深度分析

> 基于 Linux 内核源码（主线 master 分支）深度分析，分析日期：2026-03-22

---

## 目录

1. [V4L2 子系统总体架构](#1-v4l2-子系统总体架构)
2. [三层核心结构：video_device / v4l2_device / v4l2_subdev](#2-三层核心结构)
3. [v4l2_file_operations：用户空间接口](#3-v4l2_file_operations用户空间接口)
4. [videobuf2 缓冲区管理框架](#4-videobuf2-缓冲区管理框架)
5. [流式传输：STREAMON 到 DMA 传输](#5-流式传输streamon-到-dma-传输)
6. [v4l2_subdev：子设备框架](#6-v4l2_subdev子设备框架)
7. [Media Controller：实体、Pad 与 Link](#7-media-controller实体pad-与-link)
8. [V4L2 Controls 控制框架](#8-v4l2-controls-控制框架)
9. [Request API：原子配置](#9-request-api原子配置)
10. [DMABUF：与 DRM 的 buffer 共享](#10-dmabuf与-drm-的-buffer-共享)
11. [典型摄像头 Pipeline 全流程](#11-典型摄像头-pipeline-全流程)
12. [关键数据流与锁机制](#12-关键数据流与锁机制)
13. [video_device 注册与 file_operations 深度分析](#13-video_device-注册与-file_operations-深度分析)
14. [V4L2 缓冲区内存分配器实现](#14-v4l2-缓冲区内存分配器实现)
15. [V4L2 M2M（内存到内存）框架](#15-v4l2-m2m内存到内存框架)
16. [MIPI CSI-2 接口支持](#16-mipi-csi-2-接口支持)
17. [V4L2 异步子设备注册](#17-v4l2-异步子设备注册)
18. [V4L2 文件句柄与事件机制](#18-v4l2-文件句柄与事件机制)
19. [Media Controller mc/ 框架深度分析](#19-media-controller-mc-框架深度分析)
20. [V4L2 控件框架深度实现](#20-v4l2-控件框架深度实现)
21. [videobuf2 内存模式深度对比](#21-videobuf2-内存模式深度对比)
22. [用户空间工具与接口对接](#22-用户空间工具与接口对接)
23. [附录：关键源码文件与行号索引](#附录关键源码文件与行号索引)

---

## 1. V4L2 子系统总体架构

V4L2（Video for Linux 2）是 Linux 内核的视频子系统，自 2.6 内核引入，为摄像头、视频采集卡、ISP（图像信号处理器）、编解码器等设备提供统一的用户空间接口。与之配套的是 Media Controller 框架，它将复杂硬件的拓扑关系抽象为图（graph）模型加以管理。

### 1.1 整体层次架构图

```
用户空间 (User Space)
  |
  |  open("/dev/video0")
  |  ioctl(VIDIOC_REQBUFS, VIDIOC_STREAMON ...)
  |  mmap() / DMABUF
  |  poll()
  v
============================================================
  V4L2 字符设备层 (Character Device Layer)
  /dev/video0, /dev/video1, /dev/v4l-subdev0 ...
  /dev/media0  (Media Controller 节点)
============================================================
  |
  v
+----------------------------------------------------------+
|              V4L2 核心框架 (v4l2-core)                    |
|                                                           |
|  +------------------+   +---------------------------+    |
|  |  video_device    |   |  v4l2_file_operations     |    |
|  |  (video节点描述)  |   |  .ioctl / .mmap / .poll   |    |
|  +--------+---------+   +---------------------------+    |
|           |                                              |
|           v                                              |
|  +------------------+                                    |
|  |   v4l2_device    |  <-- 驱动的顶层设备               |
|  |  (桥接/主控设备)  |                                    |
|  +--------+---------+                                    |
|           |  subdevs 链表                                |
|           v                                              |
|  +------------------+                                    |
|  |  v4l2_subdev     |  <-- 传感器/ISP/编解码子设备       |
|  |  v4l2_subdev_ops |                                    |
|  +------------------+                                    |
|                                                           |
|  +------------------+                                    |
|  | videobuf2 (vb2)  |  缓冲区管理                        |
|  | vb2_queue        |                                    |
|  | vb2_buffer       |                                    |
|  +------------------+                                    |
+----------------------------------------------------------+
  |
  v
+----------------------------------------------------------+
|           Media Controller 框架                           |
|                                                           |
|  media_device  ---  media_entity  ---  media_pad         |
|                          |                                |
|                     media_link                            |
|                     (实体间连接)                          |
+----------------------------------------------------------+
  |
  v
+----------------------------------------------------------+
|             硬件驱动 (Platform / I2C / SPI)               |
|  摄像头传感器 | ISP | MIPI CSI-2 | 视频编解码器            |
+----------------------------------------------------------+
```

### 1.2 关键源码文件索引

| 文件路径 | 作用 |
|---|---|
| `include/media/v4l2-device.h` | `v4l2_device` 结构体及 API |
| `include/media/v4l2-dev.h` | `video_device`、`v4l2_file_operations` |
| `include/media/v4l2-subdev.h` | `v4l2_subdev`、`v4l2_subdev_ops` |
| `include/media/videobuf2-core.h` | vb2 核心：`vb2_queue`、`vb2_buffer`、`vb2_ops` |
| `include/media/videobuf2-v4l2.h` | vb2 V4L2 适配层：`vb2_v4l2_buffer` |
| `include/media/media-device.h` | `media_device` |
| `include/media/media-entity.h` | `media_entity`、`media_pad`、`media_link` |
| `include/media/media-request.h` | `media_request`（Request API）|
| `include/media/v4l2-ctrls.h` | `v4l2_ctrl`、`v4l2_ctrl_handler` |
| `drivers/media/v4l2-core/v4l2-dev.c` | `video_device` 注册实现 |
| `drivers/media/common/videobuf2/videobuf2-core.c` | vb2 核心实现 |

---

## 2. 三层核心结构

V4L2 框架采用三层嵌套结构：`video_device`（设备节点层）→ `v4l2_device`（驱动顶层）→ `v4l2_subdev`（子设备层）。

### 2.1 v4l2_device：驱动顶层设备

定义于 `include/media/v4l2-device.h`，第 45 行：

```c
// include/media/v4l2-device.h: 45-57
struct v4l2_device {
    struct device *dev;              // 指向内核 device
    struct media_device *mdev;       // 可选：Media Controller 设备
    struct list_head subdevs;        // 所有已注册子设备的链表
    spinlock_t lock;                 // 保护此结构的自旋锁
    char name[36];                   // 设备唯一名称
    void (*notify)(struct v4l2_subdev *sd,
                   unsigned int notification, void *arg); // 子设备通知回调
    struct v4l2_ctrl_handler *ctrl_handler; // 全局控制句柄（可为 NULL）
    struct v4l2_prio_state prio;     // 设备优先级状态（BACKGROUND/DEFAULT/RECORD/INTERACTIVE）
    struct kref ref;                 // 引用计数
    void (*release)(struct v4l2_device *v4l2_dev); // 引用计数归零时调用
};
```

`v4l2_device` 是整个 V4L2 驱动的"根"。每个桥接驱动（bridge driver，如 USB 摄像头控制器、ISP 驱动）都会初始化一个 `v4l2_device` 实例，通常通过嵌入更大的驱动私有结构体来使用。

**子设备迭代宏**（`include/media/v4l2-device.h`，第 293-297 行）：

```c
#define __v4l2_device_call_subdevs_p(v4l2_dev, sd, cond, o, f, args...)    \
    do {                                                                      \
        list_for_each_entry((sd), &(v4l2_dev)->subdevs, list)               \
            if ((cond) && (sd)->ops->o && (sd)->ops->o->f)                  \
                (sd)->ops->o->f((sd) , ##args);                             \
    } while (0)
```

这组宏可以按组 ID 或掩码批量向所有子设备分发操作调用（如启动/停止流、设置格式等）。

**注册 API**（`include/media/v4l2-device.h`，第 94-95 行）：

```c
int __must_check v4l2_device_register(struct device *dev,
                                      struct v4l2_device *v4l2_dev);
```

调用此函数后，`dev->driver_data` 指针指向 `v4l2_dev`。

**Request API 支持检测**（第 250-254 行）：

```c
static inline bool v4l2_device_supports_requests(struct v4l2_device *v4l2_dev)
{
    return v4l2_dev->mdev && v4l2_dev->mdev->ops &&
           v4l2_dev->mdev->ops->req_queue;
}
```

只有同时配置了 `media_device` 且实现了 `req_queue` 回调，才支持 Request API。

### 2.2 video_device：设备节点层

定义于 `include/media/v4l2-dev.h`，第 264-310 行：

```c
// include/media/v4l2-dev.h: 264-310
struct video_device {
#if defined(CONFIG_MEDIA_CONTROLLER)
    struct media_entity entity;      // 嵌入 media_entity，参与 Media graph
    struct media_intf_devnode *intf_devnode; // 接口与设备节点的关联
    struct media_pipeline pipe;      // 所属的 media pipeline
#endif
    const struct v4l2_file_operations *fops; // 文件操作集合

    u32 device_caps;                 // 设备能力（V4L2_CAP_VIDEO_CAPTURE 等）

    struct device dev;               // 内核设备（用于 sysfs）
    struct cdev *cdev;               // 字符设备

    struct v4l2_device *v4l2_dev;    // 指向父 v4l2_device
    struct device *dev_parent;       // 可选的父设备

    struct v4l2_ctrl_handler *ctrl_handler; // 设备级控制句柄
    struct vb2_queue *queue;         // 关联的 vb2 缓冲队列

    struct v4l2_prio_state *prio;    // 优先级状态（NULL 则使用 v4l2_dev->prio）

    char name[64];                   // 设备名
    enum vfl_devnode_type vfl_type;  // VIDEO/VBI/RADIO/SUBDEV/SDR/TOUCH
    enum vfl_devnode_direction vfl_dir; // RX/TX/M2M
    int minor;                       // 设备次设备号（-1 表示注册失败）
    u16 num;                         // 设备节点编号（对应 /dev/videoN 的 N）
    unsigned long flags;             // V4L2_FL_REGISTERED 等标志位
    int index;                       // 同一物理设备下的索引

    spinlock_t fh_lock;              // 保护 fh_list
    struct list_head fh_list;        // 文件句柄链表

    void (*release)(struct video_device *vdev);
    const struct v4l2_ioctl_ops *ioctl_ops; // ioctl 操作集合
    DECLARE_BITMAP(valid_ioctls, BASE_VIDIOC_PRIVATE);

    struct mutex *lock;              // 序列化锁
};
```

`video_device` 对应用户空间的 `/dev/videoN` 节点。注册时会在 `drivers/media/v4l2-core/v4l2-dev.c` 中分配字符设备号：

```c
// drivers/media/v4l2-core/v4l2-dev.c: 34, 101-103
#define VIDEO_NUM_DEVICES   256
static struct video_device *video_devices[VIDEO_NUM_DEVICES];
static DEFINE_MUTEX(videodev_lock);
static DECLARE_BITMAP(devnode_nums[VFL_TYPE_MAX], VIDEO_NUM_DEVICES);
```

**设备节点类型**（`include/media/v4l2-dev.h`，第 35-43 行）：

```c
enum vfl_devnode_type {
    VFL_TYPE_VIDEO,    // /dev/videoN   视频输入/输出
    VFL_TYPE_VBI,      // /dev/vbiN     垂直消隐数据
    VFL_TYPE_RADIO,    // /dev/radioN   无线调谐器
    VFL_TYPE_SUBDEV,   // /dev/v4l-subdevN  子设备
    VFL_TYPE_SDR,      // 软件定义无线电
    VFL_TYPE_TOUCH,    // 触摸传感器
    VFL_TYPE_MAX
};
```

**注册函数**（`include/media/v4l2-dev.h`，第 386-391 行）：

```c
static inline int __must_check video_register_device(struct video_device *vdev,
                                                      enum vfl_devnode_type type,
                                                      int nr)
{
    return __video_register_device(vdev, type, nr, 1, vdev->fops->owner);
}
```

### 2.3 v4l2_subdev：子设备层

定义于 `include/media/v4l2-subdev.h`，第 1050-1091 行：

```c
// include/media/v4l2-subdev.h: 1050-1091
struct v4l2_subdev {
#if defined(CONFIG_MEDIA_CONTROLLER)
    struct media_entity entity;       // 参与 Media graph
#endif
    struct list_head list;            // 链入 v4l2_device->subdevs
    struct module *owner;
    bool owner_v4l2_dev;
    u32 flags;                        // V4L2_SUBDEV_FL_IS_I2C 等
    struct v4l2_device *v4l2_dev;     // 指向父 v4l2_device
    const struct v4l2_subdev_ops *ops;           // 操作集
    const struct v4l2_subdev_internal_ops *internal_ops; // 内部操作
    struct v4l2_ctrl_handler *ctrl_handler;      // 子设备级控制句柄
    char name[52];
    u32 grp_id;                       // 组 ID，用于批量操作过滤
    void *dev_priv;                   // 驱动私有数据
    void *host_priv;                  // 宿主（桥接）驱动数据
    struct video_device *devnode;     // 若有 V4L2_SUBDEV_FL_HAS_DEVNODE 则非 NULL
    struct device *dev;
    struct fwnode_handle *fwnode;     // 固件节点（DT / ACPI）
    struct v4l2_subdev_state *active_state; // 活跃状态（格式/选区等）
    u64 enabled_pads;                 // 已启用 pad 的位掩码
    bool s_stream_enabled;            // s_stream 是否已启用（内部追踪）
};
```

**子设备标志**（`include/media/v4l2-subdev.h`，第 952-974 行）：

```c
#define V4L2_SUBDEV_FL_IS_I2C       (1U << 0)  // I2C 设备
#define V4L2_SUBDEV_FL_IS_SPI       (1U << 1)  // SPI 设备
#define V4L2_SUBDEV_FL_HAS_DEVNODE  (1U << 2)  // 需要设备节点
#define V4L2_SUBDEV_FL_HAS_EVENTS   (1U << 3)  // 生成事件
#define V4L2_SUBDEV_FL_STREAMS      (1U << 4)  // 支持多路流复用
```

### 2.4 三层结构关系图

```
+--------------------------------------+
|  Platform / USB / PCI 驱动私有结构   |
|  (通常包含全部三者)                    |
|                                      |
|  +---------------------------+       |
|  |  v4l2_device v4l2_dev    |       |
|  |  .dev  -> struct device  |       |
|  |  .mdev -> media_device   |       |
|  |  .subdevs -> [链表头]    |       |
|  +-----|---------------------+       |
|        |                            |
|        | list_for_each_entry        |
|        v                            |
|  +---------------------------+  x N |
|  |  v4l2_subdev  (传感器/ISP)|       |
|  |  .v4l2_dev = &v4l2_dev   |       |
|  |  .ops = &sensor_ops      |       |
|  |  .entity -> media_entity |       |
|  +---------------------------+       |
|                                      |
|  +---------------------------+  x N |
|  |  video_device  vdev       |       |
|  |  .v4l2_dev = &v4l2_dev   |       |
|  |  .fops = &capture_fops   |       |
|  |  .queue = &vb2_queue     |       |
|  |  .entity -> media_entity |       |
|  +---------------------------+       |
+--------------------------------------+
```

---

## 3. v4l2_file_operations：用户空间接口

定义于 `include/media/v4l2-dev.h`，第 201-215 行：

```c
// include/media/v4l2-dev.h: 201-215
struct v4l2_file_operations {
    struct module *owner;
    ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
    ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
    __poll_t (*poll) (struct file *, struct poll_table_struct *);
    long (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);
#ifdef CONFIG_COMPAT
    long (*compat_ioctl32) (struct file *, unsigned int, unsigned long);
#endif
    unsigned long (*get_unmapped_area) (struct file *, unsigned long,
                unsigned long, unsigned long, unsigned long);
    int (*mmap) (struct file *, struct vm_area_struct *);
    int (*open) (struct file *);
    int (*release) (struct file *);
};
```

V4L2 核心在此基础上提供了 helper 实现（`include/media/videobuf2-v4l2.h`，第 342-349 行）：

```c
int vb2_fop_mmap(struct file *file, struct vm_area_struct *vma);
int vb2_fop_release(struct file *file);
ssize_t vb2_fop_write(struct file *file, const char __user *buf, ...);
ssize_t vb2_fop_read(struct file *file, char __user *buf, ...);
__poll_t vb2_fop_poll(struct file *file, poll_table *wait);
```

驱动通常只需实现 `open`/`release`，其余委托给 vb2 helper。

### 3.1 ioctl 分发路径

```
用户调用 ioctl(fd, VIDIOC_QBUF, &buf)
    |
    v
v4l2-dev.c: v4l2_ioctl()
    |-- 权限检查（优先级 v4l2_prio_check）
    |-- video_device->lock 加锁
    v
v4l2-ioctl.c: video_ioctl2()
    |-- 查找 ioctl_ops->vidioc_qbuf
    v
驱动 vidioc_qbuf() 或 vb2_ioctl_qbuf()
    |
    v
vb2_qbuf() -> vb2_core_qbuf() -> buf_prepare() -> buf_queue()
```

### 3.2 mmap 实现

MMAP 内存模式下，用户空间调用 `mmap()` 将内核缓冲区映射到用户地址空间：

```
用户 mmap(fd, offset)
    |
    v
vb2_fop_mmap()
    |
    v
vb2_mmap(q, vma)   // include/media/videobuf2-core.h: 1042
    |-- 根据 vma->vm_pgoff 找到对应 vb2_buffer 的 plane
    |-- 调用 mem_ops->mmap(buf_priv, vma)
    v
实际映射（vmalloc / dma_alloc_coherent / scatter-gather 等）
```

`vb2_plane` 中的 `m.offset` 字段（`include/media/videobuf2-core.h`，第 188-192 行）即 mmap 的 cookie，用于标识该 plane：

```c
union {
    unsigned int offset;    // VB2_MEMORY_MMAP: mmap cookie
    unsigned long userptr;  // VB2_MEMORY_USERPTR: 用户空间指针
    int fd;                 // VB2_MEMORY_DMABUF: 文件描述符
} m;
```

### 3.3 poll 实现

`vb2_fop_poll()` 检查 `done_list` 是否有已完成缓冲区：

- **CAPTURE 队列**：若有 DONE 状态 buffer，返回 `EPOLLIN | EPOLLRDNORM`
- **OUTPUT 队列**：若驱动已释放 buffer，返回 `EPOLLOUT | EPOLLWRNORM`
- 无可用 buffer 时进入 `done_wq` 等待队列（`vb2_queue.done_wq`）

---

## 4. videobuf2 缓冲区管理框架

videobuf2（vb2）是 V4L2 的缓冲区管理子系统，由三个核心结构组成。

### 4.1 vb2_queue：缓冲队列

定义于 `include/media/videobuf2-core.h`，第 601-678 行：

```c
// include/media/videobuf2-core.h: 601-678
struct vb2_queue {
    unsigned int type;          // V4L2_BUF_TYPE_VIDEO_CAPTURE 等
    unsigned int io_modes;      // VB2_MMAP | VB2_USERPTR | VB2_DMABUF | ...

    struct device *dev;         // 默认 DMA 分配设备

    unsigned int supports_requests:1;  // 支持 Request API
    unsigned int requires_requests:1;  // 强制要求 Request API
    unsigned int uses_qbuf:1;          // 正在使用直接 QBUF 模式
    unsigned int uses_requests:1;      // 正在使用 Request 模式
    unsigned int allow_cache_hints:1;  // 允许用户空间传入缓存管理提示

    struct mutex *lock;         // 保护队列操作的互斥锁
    void *owner;                // 拥有此队列的文件句柄（私有）

    const struct vb2_ops *ops;         // 驱动回调
    const struct vb2_mem_ops *mem_ops; // 内存分配器回调
    const struct vb2_buf_ops *buf_ops; // 用户空间数据交换回调

    void *drv_priv;             // 驱动私有指针
    u32 min_queued_buffers;     // start_streaming 前最少入队缓冲数
    u32 min_reqbufs_allocation; // REQBUFS 分配的最小 buffer 数

    /* --- 私有字段 --- */
    unsigned int memory;        // 当前内存类型
    enum dma_data_direction dma_dir;
    struct vb2_buffer **bufs;   // buffer 指针数组
    unsigned long *bufs_bitmap; // 槽位占用位图
    unsigned int max_num_buffers;

    struct list_head queued_list; // 用户已入队、等待驱动处理的缓冲列表
    unsigned int queued_count;
    atomic_t owned_by_drv_count; // 驱动持有的 buffer 计数
    struct list_head done_list;   // 驱动已完成、等待用户 DQBUF 的缓冲列表
    spinlock_t done_lock;
    wait_queue_head_t done_wq;    // 等待 DQBUF 的进程等待队列

    unsigned int streaming:1;
    unsigned int start_streaming_called:1;
    unsigned int error:1;
    unsigned int waiting_for_buffers:1;
    // ...
};
```

### 4.2 vb2_buffer：缓冲区描述符

定义于 `include/media/videobuf2-core.h`，第 252-325 行：

```c
// include/media/videobuf2-core.h: 252-325
struct vb2_buffer {
    struct vb2_queue *vb2_queue;   // 所属队列
    unsigned int index;            // buffer 编号（0 ~ max-1）
    unsigned int type;             // 队列类型
    unsigned int memory;           // 内存模式
    unsigned int num_planes;       // plane 数量（单平面或多平面）
    u64 timestamp;                 // 帧时间戳（纳秒）
    struct media_request *request; // 关联的 Request（Request API）
    struct media_request_object req_obj; // Request 对象（用于引用计数）

    /* 状态（私有）*/
    enum vb2_buffer_state state;   // DEQUEUED/IN_REQUEST/PREPARING/QUEUED/ACTIVE/DONE/ERROR
    unsigned int synced:1;         // 已 DMA 同步
    unsigned int prepared:1;       // 已完成 buf_prepare
    unsigned int skip_cache_sync_on_prepare:1;
    unsigned int skip_cache_sync_on_finish:1;

    struct vb2_plane planes[VB2_MAX_PLANES]; // 最多 8 个 plane
    struct list_head queued_entry; // 在 queued_list 中的节点
    struct list_head done_entry;   // 在 done_list 中的节点
};
```

**buffer 状态机**：

```
DEQUEUED ──QBUF──> QUEUED ──buf_queue──> ACTIVE
    ^                                       |
    |                            vb2_buffer_done()
    |                                       |
    +<──DQBUF── DONE/ERROR <────────────────+
    |
    +<── IN_REQUEST（绑定到 Request 时）
    |
    +<── PREPARING（PREPARE_BUF ioctl 处理中）
```

**状态枚举**（`include/media/videobuf2-core.h`，第 226-234 行）：

```c
enum vb2_buffer_state {
    VB2_BUF_STATE_DEQUEUED,    // 在用户空间控制下
    VB2_BUF_STATE_IN_REQUEST,  // 绑定到 media request
    VB2_BUF_STATE_PREPARING,   // vb2 内部准备中
    VB2_BUF_STATE_QUEUED,      // 已入队到 vb2，但未传给驱动
    VB2_BUF_STATE_ACTIVE,      // 已传给驱动，可能正在 DMA
    VB2_BUF_STATE_DONE,        // 驱动已完成，等待 DQBUF
    VB2_BUF_STATE_ERROR,       // 操作出错，等待 DQBUF（携带错误标志）
};
```

### 4.3 vb2_v4l2_buffer：V4L2 扩展

定义于 `include/media/videobuf2-v4l2.h`，第 44-54 行：

```c
// include/media/videobuf2-v4l2.h: 44-54
struct vb2_v4l2_buffer {
    struct vb2_buffer vb2_buf;    // 必须为第一个字段
    __u32 flags;                  // V4L2_BUF_FLAG_* 标志
    __u32 field;                  // 场序（逐行/顶场/底场等）
    struct v4l2_timecode timecode;
    __u32 sequence;               // 帧序号
    __s32 request_fd;             // 关联的 Request 文件描述符
    bool is_held;                 // 是否为保留帧（M2M 用）
    struct vb2_plane planes[VB2_MAX_PLANES];
};
```

转换宏（`include/media/videobuf2-v4l2.h`，第 62-63 行）：

```c
#define to_vb2_v4l2_buffer(vb) \
    container_of(vb, struct vb2_v4l2_buffer, vb2_buf)
```

### 4.4 内存模式（Memory Types）

V4L2 支持三种内存模式，定义于 `include/media/videobuf2-core.h`，第 40-44 行：

```c
enum vb2_memory {
    VB2_MEMORY_UNKNOWN = 0,
    VB2_MEMORY_MMAP    = 1,  // 内核分配，mmap 映射到用户空间
    VB2_MEMORY_USERPTR = 2,  // 用户空间分配，传递指针给内核
    VB2_MEMORY_DMABUF  = 4,  // 基于 DMA-BUF 的零拷贝共享
};
```

**io_modes 位图**（`include/media/videobuf2-core.h`，第 204-210 行）：

```c
enum vb2_io_modes {
    VB2_MMAP    = BIT(0),
    VB2_USERPTR = BIT(1),
    VB2_READ    = BIT(2),
    VB2_WRITE   = BIT(3),
    VB2_DMABUF  = BIT(4),
};
```

#### MMAP 模式

```
REQBUFS → 内核用 dma_alloc_coherent/vmalloc 分配 buffer
QUERYBUF → 返回 planes[i].m.offset（mmap cookie）
mmap(offset) → 用户空间映射该 buffer
QBUF → 用户通知内核 buffer 已填充（output）或可接收（capture）
DQBUF → 用户取回完成的 buffer
```

#### USERPTR 模式

```
REQBUFS → 仅分配 vb2_buffer 结构，不分配实际内存
QBUF → 携带 buf.m.userptr（用户空间地址）
       vb2 调用 mem_ops->get_userptr() 锁定页面并建立 DMA 映射
DQBUF → mem_ops->put_userptr() 解除锁定
```

#### DMABUF 模式

```
外部分配器（如 DRM/ION）分配 dma_buf，得到 fd
REQBUFS → 仅分配结构
QBUF → 携带 buf.m.fd（dma_buf fd）
       vb2 调用 mem_ops->attach_dmabuf() + map_dmabuf()
DQBUF → mem_ops->unmap_dmabuf() + detach_dmabuf()
```

### 4.5 vb2_ops：驱动回调接口

定义于 `include/media/videobuf2-core.h`，第 427-446 行：

```c
// include/media/videobuf2-core.h: 427-446
struct vb2_ops {
    // 在 REQBUFS/CREATE_BUFS 时调用，协商缓冲数、plane 数和 plane 大小
    int (*queue_setup)(struct vb2_queue *q,
                       unsigned int *num_buffers, unsigned int *num_planes,
                       unsigned int sizes[], struct device *alloc_devs[]);

    int (*buf_out_validate)(struct vb2_buffer *vb); // OUTPUT 队列：验证用户数据
    int (*buf_init)(struct vb2_buffer *vb);    // MMAP: 分配后初始化
    int (*buf_prepare)(struct vb2_buffer *vb); // 每次 QBUF 前调用，CPU 可访问
    void (*buf_finish)(struct vb2_buffer *vb); // 每次 DQBUF 前调用，CPU 可访问
    void (*buf_cleanup)(struct vb2_buffer *vb);// buffer 释放前调用

    int (*prepare_streaming)(struct vb2_queue *q);  // STREAMON 时，验证/获取资源
    int (*start_streaming)(struct vb2_queue *q, unsigned int count); // 启动 DMA
    void (*stop_streaming)(struct vb2_queue *q);    // 停止 DMA，归还所有 buffer
    void (*unprepare_streaming)(struct vb2_queue *q); // STREAMOFF 时释放资源

    void (*buf_queue)(struct vb2_buffer *vb);       // 将 buffer 送入驱动/DMA 引擎
    void (*buf_request_complete)(struct vb2_buffer *vb); // Request 被取消时调用
};
```

### 4.6 vb2_mem_ops：内存分配器回调

定义于 `include/media/videobuf2-core.h`，第 118-150 行：

```c
// include/media/videobuf2-core.h: 118-150
struct vb2_mem_ops {
    void *(*alloc)(struct vb2_buffer *vb, struct device *dev, unsigned long size);
    void  (*put)(void *buf_priv);
    struct dma_buf *(*get_dmabuf)(struct vb2_buffer *vb, void *buf_priv, unsigned long flags);

    void *(*get_userptr)(struct vb2_buffer *vb, struct device *dev,
                         unsigned long vaddr, unsigned long size);
    void  (*put_userptr)(void *buf_priv);

    void  (*prepare)(void *buf_priv);   // cache 同步（prepare 方向）
    void  (*finish)(void *buf_priv);    // cache 同步（finish 方向）

    void *(*attach_dmabuf)(struct vb2_buffer *vb, struct device *dev,
                           struct dma_buf *dbuf, unsigned long size);
    void  (*detach_dmabuf)(void *buf_priv);
    int   (*map_dmabuf)(void *buf_priv);
    void  (*unmap_dmabuf)(void *buf_priv);

    void *(*vaddr)(struct vb2_buffer *vb, void *buf_priv);
    void *(*cookie)(struct vb2_buffer *vb, void *buf_priv);
    unsigned int (*num_users)(void *buf_priv);
    int   (*mmap)(void *buf_priv, struct vm_area_struct *vma);
};
```

Linux 提供了三种内置分配器实现：

| 分配器 | 文件 | 适用场景 |
|---|---|---|
| `vb2-vmalloc` | `drivers/media/common/videobuf2/videobuf2-vmalloc.c` | 无 DMA 要求 |
| `vb2-dma-contig` | `drivers/media/common/videobuf2/videobuf2-dma-contig.c` | 连续 DMA 内存（CMA）|
| `vb2-dma-sg` | `drivers/media/common/videobuf2/videobuf2-dma-sg.c` | Scatter-Gather DMA |

### 4.7 缓冲区分配实现

`__vb2_queue_alloc()` 函数（`drivers/media/common/videobuf2/videobuf2-core.c`，第 465-549 行）是核心分配逻辑：

```c
// videobuf2-core.c: 502-546
for (buffer = 0; buffer < num_buffers; ++buffer) {
    vb = kzalloc(q->buf_struct_size, GFP_KERNEL); // 分配 vb2_buffer
    if (!vb) break;

    vb->state = VB2_BUF_STATE_DEQUEUED;
    vb->num_planes = num_planes;
    vb->type = q->type;
    vb->memory = memory;
    init_buffer_cache_hints(q, vb);             // 设置 cache sync 策略

    for (plane = 0; plane < num_planes; ++plane) {
        vb->planes[plane].length = plane_sizes[plane];
        vb->planes[plane].min_length = plane_sizes[plane];
    }

    vb2_queue_add_buffer(q, vb, index++);
    call_void_bufop(q, init_buffer, vb);

    if (memory == VB2_MEMORY_MMAP) {
        ret = __vb2_buf_mem_alloc(vb);  // 调用 mem_ops->alloc()
        if (ret) { /* 清理并退出 */ break; }
        __setup_offsets(vb);            // 设置 mmap cookie
        ret = call_vb_qop(vb, buf_init, vb); // 驱动 buf_init 回调
    }
}
```

---

## 5. 流式传输：STREAMON 到 DMA 传输

### 5.1 STREAMON 调用链

```
用户: ioctl(VIDIOC_STREAMON)
    |
    v
vb2_ioctl_streamon()   // include/media/videobuf2-v4l2.h: 333
    |
    v
vb2_streamon()         // include/media/videobuf2-v4l2.h: 201
    |
    v
vb2_core_streamon()    // include/media/videobuf2-core.h: 940
    |
    |-- 验证 queue type
    |-- 检查 queued_count >= min_queued_buffers
    |-- q->streaming = 1
    |-- 调用 vb2_ops->prepare_streaming()（可选）
    |
    v
__vb2_queue_for_each_queued()
    |-- 将所有已 QBUF 的 buffer 调用 vb2_ops->buf_queue()
    |
    v
vb2_ops->start_streaming(q, count)
    |-- 驱动启动 DMA 引擎
    |-- 如果 count < min_queued_buffers，返回 -ENOBUFS，
    |   vb2 将所有 buffer 归还为 QUEUED 状态
```

### 5.2 vb2_buffer_done：DMA 完成回调

定义于 `include/media/videobuf2-core.h`，第 736 行：

```c
void vb2_buffer_done(struct vb2_buffer *vb, enum vb2_buffer_state state);
```

硬件 DMA 完成（通常在中断处理或 tasklet 中）后，驱动调用此函数：

```
硬件中断 / DMA 完成
    |
    v
驱动 ISR: vb2_buffer_done(vb, VB2_BUF_STATE_DONE)
    |
    |-- vb->state = DONE
    |-- list_add_tail(&vb->done_entry, &q->done_list)
    |-- wake_up(&q->done_wq)   // 唤醒等待 DQBUF 的进程
    v
用户 poll() 返回 EPOLLIN
    |
    v
用户 ioctl(VIDIOC_DQBUF) -> vb2_dqbuf()
    |-- 从 done_list 取出 buffer
    |-- 调用 vb2_ops->buf_finish()（cache sync）
    |-- 填充 v4l2_buffer 结构返回给用户空间
    |-- vb->state = DEQUEUED
```

### 5.3 典型流式传输时序图

```
用户空间                  vb2 核心                    驱动/硬件
   |                        |                            |
   |-- REQBUFS(4) --------> |                            |
   |                        |-- queue_setup() ---------> |
   |                        |<-- num_bufs=4, plane_sz -- |
   |                        |-- alloc() x 4 planes ----> | (MMAP)
   |<-- buf 0,1,2,3 offsets |                            |
   |                        |                            |
   |-- mmap(offset_0) ----> |                            |
   |-- mmap(offset_1) ----> |                            |
   |-- ... x 4             |                            |
   |                        |                            |
   |-- QBUF(buf0) --------> |                            |
   |-- QBUF(buf1) --------> |                            |
   |-- QBUF(buf2) --------> |                            |
   |                        |                            |
   |-- STREAMON ----------> |                            |
   |                        |-- prepare_streaming() ---> |
   |                        |-- buf_queue(buf0) -------> |
   |                        |-- buf_queue(buf1) -------> |
   |                        |-- buf_queue(buf2) -------> |
   |                        |-- start_streaming(3) ----> |
   |                        |                            |-- 启动 DMA
   |                        |                            |
   |                        |                 硬件捕获帧 |
   |                        |<-- vb2_buffer_done(buf0) - |
   |<-- poll() EPOLLIN      |                            |
   |-- DQBUF -----------> buf0 返回                      |
   |  [处理帧数据]          |                            |
   |-- QBUF(buf0) --------> |                            |
   |                        |-- buf_queue(buf0) -------> |
   |                        |                            |
```

### 5.4 STREAMOFF 流程

```c
// include/media/videobuf2-v4l2.h: 220
int vb2_streamoff(struct vb2_queue *q, enum v4l2_buf_type type);
```

流程：
1. 调用 `vb2_ops->stop_streaming()`，驱动停止 DMA，将所有 ACTIVE buffer 归还 `vb2_buffer_done(..., VB2_BUF_STATE_ERROR)`
2. 将 `done_list` 和 `queued_list` 中的所有 buffer 重置为 `DEQUEUED`
3. 调用 `vb2_ops->unprepare_streaming()`（可选）
4. `q->streaming = 0`

---

## 6. v4l2_subdev：子设备框架

### 6.1 v4l2_subdev_ops 操作集结构

定义于 `include/media/v4l2-subdev.h`，第 902-911 行：

```c
// include/media/v4l2-subdev.h: 902-911
struct v4l2_subdev_ops {
    const struct v4l2_subdev_core_ops  *core;   // 通用操作
    const struct v4l2_subdev_tuner_ops *tuner;  // 调谐器操作
    const struct v4l2_subdev_audio_ops *audio;  // 音频操作
    const struct v4l2_subdev_video_ops *video;  // 视频操作
    const struct v4l2_subdev_vbi_ops   *vbi;    // VBI 操作
    const struct v4l2_subdev_ir_ops    *ir;     // 红外操作
    const struct v4l2_subdev_sensor_ops *sensor;// 传感器特定操作
    const struct v4l2_subdev_pad_ops   *pad;    // Pad 级操作
};
```

#### 6.1.1 v4l2_subdev_core_ops

定义于 `include/media/v4l2-subdev.h`，第 196-221 行，关键回调：

```c
struct v4l2_subdev_core_ops {
    int (*log_status)(struct v4l2_subdev *sd);    // 打印状态（调试）
    int (*s_power)(struct v4l2_subdev *sd, int on); // 电源控制（已废弃）
    int (*interrupt_service_routine)(struct v4l2_subdev *sd,
                                     u32 status, bool *handled); // 中断服务（IRQ 上下文）
    int (*subscribe_event)(struct v4l2_subdev *sd, ...);   // 事件订阅
    int (*unsubscribe_event)(struct v4l2_subdev *sd, ...); // 取消事件
    // ...
};
```

#### 6.1.2 v4l2_subdev_video_ops

定义于 `include/media/v4l2-subdev.h`，第 481-497 行，关键回调：

```c
struct v4l2_subdev_video_ops {
    int (*s_stream)(struct v4l2_subdev *sd, int enable);  // 启停流（已废弃，见下）
    int (*pre_streamon)(struct v4l2_subdev *sd, u32 flags); // 流前置（如 CSI-2 LP-11 模式）
    int (*post_streamoff)(struct v4l2_subdev *sd);          // 流后置清理
    int (*g_input_status)(struct v4l2_subdev *sd, u32 *status);
    // ...
};
```

注：`s_stream` 已标记为 DEPRECATED，新驱动应使用 `v4l2_subdev_pad_ops` 中的 `enable_streams` / `disable_streams`。

#### 6.1.3 v4l2_subdev_pad_ops

定义于 `include/media/v4l2-subdev.h`，第 827-888 行，这是现代子设备的核心接口：

```c
struct v4l2_subdev_pad_ops {
    // 格式协商
    int (*enum_mbus_code)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                          struct v4l2_subdev_mbus_code_enum *code);
    int (*enum_frame_size)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                           struct v4l2_subdev_frame_size_enum *fse);
    int (*get_fmt)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                   struct v4l2_subdev_format *format);
    int (*set_fmt)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                   struct v4l2_subdev_format *format);

    // 选区操作（裁剪/合成）
    int (*get_selection)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                         struct v4l2_subdev_selection *sel);
    int (*set_selection)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                         struct v4l2_subdev_selection *sel);

    // 帧率控制
    int (*get_frame_interval)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                              struct v4l2_subdev_frame_interval *interval);
    int (*set_frame_interval)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                              struct v4l2_subdev_frame_interval *interval);

    // Media link 验证
    int (*link_validate)(struct v4l2_subdev *sd, struct media_link *link,
                         struct v4l2_subdev_format *source_fmt,
                         struct v4l2_subdev_format *sink_fmt);

    // 帧描述符（CSI-2 虚拟通道等）
    int (*get_frame_desc)(struct v4l2_subdev *sd, unsigned int pad,
                          struct v4l2_mbus_frame_desc *fd);

    // 路由（多路流）
    int (*set_routing)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                       enum v4l2_subdev_format_whence which,
                       struct v4l2_subdev_krouting *route);

    // 流控制（取代 s_stream）
    int (*enable_streams)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                          u32 pad, u64 streams_mask);
    int (*disable_streams)(struct v4l2_subdev *sd, struct v4l2_subdev_state *state,
                           u32 pad, u64 streams_mask);
};
```

### 6.2 v4l2_subdev_state：活跃状态

定义于 `include/media/v4l2-subdev.h`，第 727-735 行：

```c
// include/media/v4l2-subdev.h: 727-735
struct v4l2_subdev_state {
    struct mutex _lock;            // 默认锁
    struct mutex *lock;            // 可被驱动替换
    struct v4l2_subdev *sd;
    struct v4l2_subdev_pad_config *pads; // 每个 pad 的格式/裁剪/合成配置
    struct v4l2_subdev_krouting routing; // 路由表（多路流）
    struct v4l2_subdev_stream_configs stream_configs; // 流配置
};
```

每个 `pad_config` 包含（`include/media/v4l2-subdev.h`，第 680-685 行）：

```c
struct v4l2_subdev_pad_config {
    struct v4l2_mbus_framefmt format; // 媒体总线格式（width/height/code/field/cs）
    struct v4l2_rect crop;            // 裁剪矩形
    struct v4l2_rect compose;         // 合成矩形
    struct v4l2_fract interval;       // 帧间隔
};
```

### 6.3 传感器子设备典型架构

```
+------------------------------------------+
|  Camera Sensor Driver (e.g. imx258.c)    |
|                                          |
|  struct v4l2_subdev sd;                  |
|  struct v4l2_subdev_ops imx258_ops = {   |
|      .core  = &imx258_core_ops,          |
|      .video = &imx258_video_ops,         |
|      .pad   = &imx258_pad_ops,           |
|  };                                      |
|                                          |
|  imx258_pad_ops.set_fmt()                |
|    -> 写入传感器寄存器（I2C）            |
|       设置分辨率 / 像素格式              |
|                                          |
|  imx258_pad_ops.enable_streams()         |
|    -> 发送 MIPI CSI-2 启动序列           |
|                                          |
|  struct media_pad pads[2]                |
|  pads[0]: SINK (接收控制信号)            |
|  pads[1]: SOURCE (输出图像到 CSI-2)      |
+------------------------------------------+
         |  CSI-2 总线（MIPI）
         v
+------------------------------------------+
|  CSI-2 Host Controller Driver            |
|  (e.g. sun6i-csi, rcar-csi2)             |
|                                          |
|  struct v4l2_subdev csi_sd;              |
|                                          |
|  csi_pad_ops.link_validate()             |
|    -> 检查 source/sink 格式是否兼容      |
|                                          |
|  struct media_pad pads[2]                |
|  pads[0]: SINK (接收 MIPI 数据)          |
|  pads[1]: SOURCE (输出到 DMA 节点)       |
+------------------------------------------+
         |  DMA 内存总线
         v
+------------------------------------------+
|  Video Capture Node (video_device)       |
|  /dev/video0                             |
|                                          |
|  vb2_queue -> DMA 引擎                   |
+------------------------------------------+
```

---

## 7. Media Controller：实体、Pad 与 Link

### 7.1 media_device：顶层设备

定义于 `include/media/media-device.h`，第 149-192 行：

```c
// include/media/media-device.h: 149-192
struct media_device {
    struct device *dev;
    struct media_devnode *devnode;   // /dev/mediaX

    char model[32];                  // 设备型号名
    char driver_name[32];
    char serial[40];
    char bus_info[32];
    u32 hw_revision;

    u64 topology_version;            // 拓扑版本号（每次变更递增）

    struct list_head entities;       // 所有实体链表
    struct list_head interfaces;     // 所有接口链表
    struct list_head pads;           // 所有 pad 链表
    struct list_head links;          // 所有 link 链表

    struct list_head entity_notify;  // 实体注册通知回调链表
    struct mutex graph_mutex;        // 保护图操作

    void *source_priv;
    int (*enable_source)(struct media_entity *entity, struct media_pipeline *pipe);
    void (*disable_source)(struct media_entity *entity);

    const struct media_device_ops *ops;

    struct mutex req_queue_mutex;
    atomic_t num_requests;           // 当前活跃 request 数
    atomic_t num_request_objects;
};
```

**media_device_ops**（`include/media/media-device.h`，第 67-74 行）：

```c
struct media_device_ops {
    int (*link_notify)(struct media_link *link, u32 flags,
                       unsigned int notification); // link 状态变更通知
    struct media_request *(*req_alloc)(struct media_device *mdev);
    void (*req_free)(struct media_request *req);
    int (*req_validate)(struct media_request *req);
    void (*req_queue)(struct media_request *req); // 提交 request 到硬件
};
```

### 7.2 media_entity：拓扑节点

定义于 `include/media/media-entity.h`，media entity 通过嵌入实现多态：

```c
// include/media/media-entity.h: 59-63
struct media_gobj {
    struct media_device *mdev;  // 所属 media_device
    u32 id;                     // 唯一 ID（类型+序号编码）
    struct list_head list;      // 在 mdev 对应类型链表中的节点
};
```

`media_entity` 嵌入于 `video_device`（`v4l2-dev.h` 第 266 行）和 `v4l2_subdev`（`v4l2-subdev.h` 第 1052 行），实现了图节点的多态：

```c
// include/media/media-entity.h: 296-301
enum media_entity_type {
    MEDIA_ENTITY_TYPE_BASE,            // 独立实体
    MEDIA_ENTITY_TYPE_VIDEO_DEVICE,    // 嵌入在 video_device 中
    MEDIA_ENTITY_TYPE_V4L2_SUBDEV,     // 嵌入在 v4l2_subdev 中
};
```

### 7.3 media_pad：信号端口

定义于 `include/media/media-entity.h`，第 236-249 行：

```c
// include/media/media-entity.h: 236-249
struct media_pad {
    struct media_gobj graph_obj;   // 图对象基类（必须为第一字段）
    struct media_entity *entity;   // 所属实体
    u16 index;                     // pad 在实体 pads 数组中的索引
    u16 num_links;                 // 连接到此 pad 的 link 数量
    enum media_pad_signal_type sig_type; // DEFAULT/ANALOG/DV/AUDIO
    unsigned long flags;           // MEDIA_PAD_FL_SINK / MEDIA_PAD_FL_SOURCE
    struct media_pipeline *pipe;   // 所属 pipeline（streaming 时设置）
};
```

**Pad 标志**：
- `MEDIA_PAD_FL_SINK`：该 pad 消费数据（输入方向）
- `MEDIA_PAD_FL_SOURCE`：该 pad 产生数据（输出方向）

### 7.4 media_link：实体间连接

定义于 `include/media/media-entity.h`，第 176-192 行：

```c
// include/media/media-entity.h: 176-192
struct media_link {
    struct media_gobj graph_obj;
    struct list_head list;
    union {
        struct media_gobj *gobj0;
        struct media_pad *source;    // 源 pad（pad->pad link）
        struct media_interface *intf; // 源接口（intf->entity link）
    };
    union {
        struct media_gobj *gobj1;
        struct media_pad *sink;      // 目标 pad
        struct media_entity *entity; // 目标实体
    };
    struct media_link *reverse;      // 反向 link（同一连接的反方向引用）
    unsigned long flags;             // MEDIA_LNK_FL_ENABLED / IMMUTABLE / DYNAMIC
    bool is_backlink;
};
```

### 7.5 media_pipeline：流水线管理

定义于 `include/media/media-entity.h`，第 108-113 行：

```c
struct media_pipeline {
    bool allocated;                // 是否由框架分配
    struct media_device *mdev;
    struct list_head pads;         // pipeline 包含的 pad 列表（media_pipeline_pad）
    int start_count;               // 嵌套调用 pipeline_start 的计数
};
```

**pipeline 启动流程**：

```
video_device_pipeline_start(vdev, pipe)
    |
    v
media_pipeline_start()    // 持有 graph_mutex
    |-- 从 video_device 的 pad 开始图遍历（BFS/DFS）
    |-- 沿启用的 link 访问所有相连 entity 的 pad
    |-- 对每个 pad 设置 pad->pipe = pipe
    |-- 调用 entity->ops->link_validate() 验证每条 link 的格式兼容性
    |
    v
所有 pad 都属于同一个 pipeline，硬件可以开始流传输
```

### 7.6 典型 Media Graph 示例

```
传感器 (Sensor)              CSI-2 Host              视频捕获节点
+------------+              +----------+              +-----------+
|            |   MIPI       |          |   DMA        |           |
| imx258     |============> | sun6i-   |============> | /dev/     |
|            | CSI-2 link   | csi2     |   link       | video0    |
| [pad0 SRC] |   enabled    | [pad0    |              | [pad0     |
|            |              |  SINK]   |              |  SINK]    |
+------------+              | [pad1    |              +-----------+
                            |  SRC]    |
                            +----------+

media_link:
  imx258.pad0(SRC) --> sun6i_csi2.pad0(SINK)  flags: ENABLED
  sun6i_csi2.pad1(SRC) --> video0.pad0(SINK)  flags: ENABLED

pipeline 启动后：
  所有三个实体的 pad->pipe 指向同一 media_pipeline
```

---

## 8. V4L2 Controls 控制框架

### 8.1 v4l2_ctrl：控制结构

定义于 `include/media/v4l2-ctrls.h`，第 269-325 行：

```c
// include/media/v4l2-ctrls.h: 269-325
struct v4l2_ctrl {
    struct list_head node;          // 在 handler->ctrls 链表中的节点
    struct list_head ev_subs;       // 事件订阅列表
    struct v4l2_ctrl_handler *handler;
    struct v4l2_ctrl **cluster;     // 簇（相关控制组成的簇）
    unsigned int ncontrols;         // 簇中控制数量

    unsigned int is_new:1;          // 用户设置了新值
    unsigned int has_changed:1;     // 新值与当前值不同
    unsigned int is_auto:1;         // 是否为自动/手动切换控制
    unsigned int is_int:1;          // 简单整数值

    const struct v4l2_ctrl_ops *ops;
    u32 id;                         // V4L2_CID_BRIGHTNESS 等
    const char *name;
    enum v4l2_ctrl_type type;       // INTEGER/BOOLEAN/MENU/STRING/...
    s64 minimum, maximum, default_value;
    u32 elems;                      // 元素数量（数组控制用）
    union { u64 step; u64 menu_skip_mask; };
    unsigned long flags;            // V4L2_CTRL_FLAG_READ_ONLY 等
    s32 val;                        // 新 s32 值
    struct { s32 val; } cur;        // 当前 s32 值
    union v4l2_ctrl_ptr p_cur;      // 当前值（复合类型）
    union v4l2_ctrl_ptr p_new;      // 新值（复合类型）
};
```

### 8.2 v4l2_ctrl_ops：驱动回调

定义于 `include/media/v4l2-ctrls.h`，第 124-128 行：

```c
struct v4l2_ctrl_ops {
    int (*g_volatile_ctrl)(struct v4l2_ctrl *ctrl); // 读取易失性控制（如信号强度）
    int (*try_ctrl)(struct v4l2_ctrl *ctrl);         // 验证新值（可选）
    int (*s_ctrl)(struct v4l2_ctrl *ctrl);           // 实际应用新值（必须实现）
};
```

### 8.3 常用标准控制 ID

| 控制 ID | 说明 | 类型 |
|---|---|---|
| `V4L2_CID_BRIGHTNESS` | 亮度 | INTEGER |
| `V4L2_CID_CONTRAST` | 对比度 | INTEGER |
| `V4L2_CID_SATURATION` | 饱和度 | INTEGER |
| `V4L2_CID_HUE` | 色调 | INTEGER |
| `V4L2_CID_EXPOSURE` | 曝光时间 | INTEGER |
| `V4L2_CID_GAIN` | 增益 | INTEGER |
| `V4L2_CID_AUTO_WHITE_BALANCE` | 自动白平衡 | BOOLEAN |
| `V4L2_CID_AUTOGAIN` | 自动增益 | BOOLEAN |
| `V4L2_CID_EXPOSURE_AUTO` | 自动曝光模式 | MENU |
| `V4L2_CID_FOCUS_AUTO` | 自动对焦 | BOOLEAN |

### 8.4 控制框架层次与继承

```
+---------------------------------------------------+
|  v4l2_ctrl_handler (video_device 级别)            |
|                                                   |
|  ctrl_ref 链表:                                   |
|   -> V4L2_CID_BRIGHTNESS (来自 video_device)      |
|   -> V4L2_CID_CONTRAST   (继承自 subdev)          |
|   -> V4L2_CID_EXPOSURE   (继承自 sensor subdev)   |
+---------------------------------------------------+

+---------------------------------------------------+
|  v4l2_ctrl_handler (v4l2_subdev 级别)             |
|                                                   |
|  ctrl_ref 链表:                                   |
|   -> V4L2_CID_EXPOSURE   (传感器直接实现)         |
|   -> V4L2_CID_GAIN       (传感器直接实现)         |
+---------------------------------------------------+
```

子设备的控制可以通过 `v4l2_ctrl_add_handler()` 合并到父设备的控制句柄，使用户空间可以通过视频节点统一访问。

### 8.5 控制值应用流程

```
用户 ioctl(VIDIOC_S_CTRL, {CID_BRIGHTNESS, 128})
    |
    v
v4l2_s_ctrl() / v4l2_ext_ctrls()
    |-- handler->lock 加锁
    |-- 查找对应 v4l2_ctrl
    |-- ctrl->val = new_val（范围检查）
    |-- 若 try_ctrl 实现，则调用验证
    |-- 调用 s_ctrl(ctrl)  <--- 驱动实现，写 I2C 寄存器等
    |-- handler->lock 释放
    |
    v
驱动 s_ctrl():
    switch (ctrl->id) {
    case V4L2_CID_BRIGHTNESS:
        sensor_write_reg(priv, BRIGHTNESS_REG, ctrl->val);
        break;
    }
```

### 8.6 自动/手动簇（Auto-cluster）

曝光/增益等控制通常形成"自动簇"：

```c
// 示例：构建 AE 簇
v4l2_ctrl_auto_cluster(3, &ctrls[EXPOSURE_AUTO_IDX],
                        V4L2_EXPOSURE_MANUAL, false);
// 当 EXPOSURE_AUTO 设为 MANUAL 时，EXPOSURE 和 GAIN 才可手动设置
```

---

## 9. Request API：原子配置

### 9.1 概述

Request API（内核 5.1 引入）允许用户空间将多个控制值和缓冲区捆绑为一个"请求"，以原子方式应用到下一帧。常用于无状态视频编解码器（stateless codec）。

### 9.2 media_request 结构

定义于 `include/media/media-request.h`，第 65-77 行：

```c
// include/media/media-request.h: 65-77
struct media_request {
    struct media_device *mdev;
    struct kref kref;
    char debug_str[TASK_COMM_LEN + 11];
    enum media_request_state state;    // IDLE/VALIDATING/QUEUED/COMPLETE/CLEANING/UPDATING
    unsigned int updating_count;       // 正在更新的操作数
    unsigned int access_count;         // 正在访问的操作数
    struct list_head objects;          // 绑定的 request object 列表
    unsigned int num_incomplete_objects; // 未完成的对象数
    bool manual_completion;            // 是否手动完成
    wait_queue_head_t poll_wait;
    spinlock_t lock;
};
```

**request 状态机**（`include/media/media-request.h`，第 37-45 行）：

```c
enum media_request_state {
    MEDIA_REQUEST_STATE_IDLE,        // 创建后的初始状态
    MEDIA_REQUEST_STATE_VALIDATING,  // 正在验证（不允许状态变更）
    MEDIA_REQUEST_STATE_QUEUED,      // 已提交到驱动队列
    MEDIA_REQUEST_STATE_COMPLETE,    // 所有对象已完成
    MEDIA_REQUEST_STATE_CLEANING,    // 正在重新初始化
    MEDIA_REQUEST_STATE_UPDATING,    // 正在添加/修改/删除对象
};
```

### 9.3 media_request_object：请求对象

定义于 `include/media/media-request.h`，第 306-314 行：

```c
// include/media/media-request.h: 306-314
struct media_request_object {
    struct media_device *mdev;
    const struct media_request_object_ops *ops;
    void *priv;              // 关联的驱动私有数据（如 vb2_queue 指针）
    struct media_request *req;
    struct list_head list;   // 在 request->objects 中的节点
    struct kref kref;
    bool completed;          // 是否已完成
};
```

**ops 回调**（`include/media/media-request.h`，第 283-289 行）：

```c
struct media_request_object_ops {
    int (*prepare)(struct media_request_object *object);   // 验证和准备
    void (*unprepare)(struct media_request_object *object);
    void (*queue)(struct media_request_object *object);    // 提交到硬件
    void (*unbind)(struct media_request_object *object);
    void (*release)(struct media_request_object *object);  // 释放（必须）
};
```

### 9.4 Request API 使用流程

```
用户空间：
1. fd = ioctl(media_fd, MEDIA_IOC_REQUEST_ALLOC)
   -> 创建 media_request，得到文件描述符

2. ioctl(v4l2_fd, VIDIOC_QBUF, {.request_fd = fd, ...})
   -> 将 buffer 绑定到 request（VB2_BUF_STATE_IN_REQUEST）

3. ioctl(v4l2_fd, VIDIOC_S_EXT_CTRLS, {.request_fd = fd, ...})
   -> 将控制值绑定到 request

4. ioctl(request_fd, MEDIA_REQUEST_IOC_QUEUE)
   -> 提交 request

内核：
5. media_device_ops->req_validate()
   -> 验证 request 的完整性

6. media_device_ops->req_queue()
   -> 依次处理所有非 buffer 对象（控制值），最后处理 buffer
   -> buffer 入队 kickstarts 硬件处理

7. 硬件完成后：
   -> vb2_buffer_done() 将 buffer 标记为 DONE
   -> media_request_object_complete() 将 request 对象标记完成
   -> 当所有对象完成：request 进入 COMPLETE 状态

8. poll(request_fd, POLLIN) 返回可读
   ioctl(request_fd, MEDIA_REQUEST_IOC_REINIT) 重用
```

### 9.5 vb2 与 Request 的集成

`vb2_queue` 中的 Request API 相关字段（`include/media/videobuf2-core.h`，第 499-514 行）：

```c
unsigned int supports_requests:1;  // 支持但不强制
unsigned int requires_requests:1;  // 强制（如无状态 codec）
unsigned int uses_qbuf:1;          // 已使用直接 QBUF（与 request 互斥）
unsigned int uses_requests:1;      // 已使用 request 模式
```

`vb2_core_qbuf()` 中：若 `req != NULL`，buffer 状态置为 `IN_REQUEST`，绑定到 request object 列表；否则直接进入 `queued_list`（`include/media/videobuf2-core.h`，第 899-900 行）：

```c
int vb2_core_qbuf(struct vb2_queue *q, struct vb2_buffer *vb, void *pb,
                  struct media_request *req);
```

---

## 10. DMABUF：与 DRM 的 buffer 共享

### 10.1 DMABUF 概述

DMABUF 是 Linux 内核的跨子系统 buffer 共享机制。V4L2 通过 DMABUF 与 DRM/KMS（显示）子系统实现零拷贝数据流。

### 10.2 V4L2 DMABUF 导出（EXPBUF）

```c
// include/media/videobuf2-core.h: 976-977
int vb2_core_expbuf(struct vb2_queue *q, int *fd, unsigned int type,
                    struct vb2_buffer *vb, unsigned int plane, unsigned int flags);
```

导出流程：
```
用户 ioctl(VIDIOC_EXPBUF, {index=0, plane=0})
    |
    v
vb2_expbuf() -> vb2_core_expbuf()
    |-- 获取 vb2_buffer 对应 plane 的 dma_buf
    |-- 调用 mem_ops->get_dmabuf()  (如 vb2-dma-contig 的实现)
    |-- dma_buf_fd() 创建文件描述符
    |
    v
用户空间得到 fd（代表此 V4L2 buffer plane 的 dma_buf）
    |
    v
DRM 驱动: drmPrimeFDToHandle(fd)
    -> 导入此 dma_buf 作为 DRM GEM 对象
    -> 直接显示（无需拷贝）
```

### 10.3 V4L2 DMABUF 导入

```
外部设备（如 GPU/DRM）分配 dma_buf，得到 fd
    |
    v
用户: ioctl(VIDIOC_QBUF, {memory=DMABUF, m.fd=ext_fd})
    |
    v
vb2_qbuf() -> vb2_core_qbuf()
    |-- vb->planes[0].m.fd = ext_fd
    |-- dma_buf_get(ext_fd) 获取 dma_buf *
    |
    v
buf_prepare():
    mem_ops->attach_dmabuf(vb, dev, dbuf, size)
        -> dma_buf_attach() 建立设备与 buffer 的关联
    mem_ops->map_dmabuf()
        -> dma_buf_map_attachment() 获取 sg_table，建立 IOMMU 映射
    |
    v
硬件可通过 IOMMU 地址直接 DMA 访问此 buffer
```

### 10.4 DMABUF 生命周期

```
dma_buf_attach()   -- attach:  设备声明将使用此 buffer
dma_buf_map_attachment() -- map: 获取 DMA 地址（sg_table）
    [DMA 传输进行中]
dma_buf_unmap_attachment() -- unmap: 释放 DMA 映射
dma_buf_detach()   -- detach: 设备不再使用
dma_buf_put()      -- 减少引用计数
```

### 10.5 cache 同步策略

`init_buffer_cache_hints()`（`drivers/media/common/videobuf2/videobuf2-core.c`，第 408-427 行）：

```c
static void init_buffer_cache_hints(struct vb2_queue *q, struct vb2_buffer *vb)
{
    if (q->memory == VB2_MEMORY_DMABUF) {
        // DMABUF 导出者负责 cache 同步，vb2 可跳过
        vb->skip_cache_sync_on_finish = 1;
        vb->skip_cache_sync_on_prepare = 1;
        return;
    }
    // DMA_TO_DEVICE 方向无需 finish 时 sync（数据从 CPU 流向设备）
    if (q->dma_dir == DMA_TO_DEVICE)
        vb->skip_cache_sync_on_finish = 1;
}
```

---

## 11. 典型摄像头 Pipeline 全流程

以下以 Android Camera HAL 3 + 嵌入式 SoC ISP 为例，展示完整的 pipeline 配置与数据流。

### 11.1 硬件拓扑

```
+--------+   MIPI   +---------+   内存总线   +----------+   显示总线
|Sensor  |=========>| MIPI    |=============>|  ISP     |=========>| Display |
|IMX258  |  CSI-2   |CSI-2    |              |          |          |         |
|        |          |Receiver |              | (可选)   |          |         |
+--------+          +---------+              +----------+           +---------+
                         |                       |
                         | DMA                   | DMA
                         v                       v
                   /dev/video0             /dev/video1
                  (RAW 捕获)             (YUV 捕获)
```

### 11.2 初始化序列

```
1. 驱动 probe:
   v4l2_device_register()         // 注册 v4l2_device
   media_device_init()            // 初始化 media_device

2. 子设备注册:
   v4l2_device_register_subdev(v4l2_dev, &sensor_sd)  // 传感器
   v4l2_device_register_subdev(v4l2_dev, &csi_sd)     // CSI-2 接收器

3. video 节点注册:
   video_register_device(vdev, VFL_TYPE_VIDEO, -1)

4. Media 实体与 pad 注册:
   media_device_register_entity(mdev, &sensor_sd.entity)
   media_device_register_entity(mdev, &csi_sd.entity)
   media_device_register_entity(mdev, &vdev->entity)

5. 创建 link:
   media_create_pad_link(
       &sensor_sd.entity, SENSOR_PAD_SOURCE,
       &csi_sd.entity, CSI_PAD_SINK,
       MEDIA_LNK_FL_IMMUTABLE | MEDIA_LNK_FL_ENABLED)

   media_create_pad_link(
       &csi_sd.entity, CSI_PAD_SOURCE,
       &vdev->entity, VDEV_PAD_SINK, 0)

6. 注册 media_device:
   media_device_register(mdev)
```

### 11.3 用户空间操作序列

```
Camera HAL:
1. 打开设备:
   media_fd = open("/dev/media0", O_RDWR)
   video_fd = open("/dev/video0", O_RDWR)
   subdev_fd = open("/dev/v4l-subdev0", O_RDWR) // 传感器

2. 枚举拓扑:
   ioctl(media_fd, MEDIA_IOC_DEVICE_INFO)
   ioctl(media_fd, MEDIA_IOC_ENUM_ENTITIES)
   ioctl(media_fd, MEDIA_IOC_ENUM_LINKS)

3. 配置 link:
   ioctl(media_fd, MEDIA_IOC_SETUP_LINK, {flags: ENABLED})

4. 配置传感器格式（subdev pad ops）:
   ioctl(subdev_fd, VIDIOC_SUBDEV_S_FMT, {
       pad = SENSOR_PAD_SOURCE,
       format = {width=4032, height=3024, code=MEDIA_BUS_FMT_SRGGB10_1X10}
   })

5. 配置 CSI-2 接收器格式（传播格式）:
   ioctl(csi_subdev_fd, VIDIOC_SUBDEV_S_FMT, {...})

6. 配置视频节点格式:
   ioctl(video_fd, VIDIOC_S_FMT, {
       type = V4L2_BUF_TYPE_VIDEO_CAPTURE,
       pix.width = 4032, pix.height = 3024,
       pix.pixelformat = V4L2_PIX_FMT_SRGGB10
   })

7. 分配缓冲区:
   ioctl(video_fd, VIDIOC_REQBUFS, {count=4, memory=MMAP})
   for (i=0; i<4; i++) ioctl(video_fd, VIDIOC_QUERYBUF, &buf[i])
   for (i=0; i<4; i++) mmap(buf[i].m.offset)

8. 启动流:
   for (i=0; i<3; i++) ioctl(video_fd, VIDIOC_QBUF, &buf[i])
   ioctl(video_fd, VIDIOC_STREAMON, V4L2_BUF_TYPE_VIDEO_CAPTURE)
   // 内核调用 media_pipeline_start() 验证 pipeline
   // 内核调用 sensor.enable_streams() 启动 MIPI 输出

9. 捕获循环:
   while (capturing) {
       poll(video_fd, POLLIN)
       ioctl(video_fd, VIDIOC_DQBUF, &buf)
       [处理 RAW 图像数据]
       ioctl(video_fd, VIDIOC_QBUF, &buf)  // 归还 buffer
   }

10. 停止流:
    ioctl(video_fd, VIDIOC_STREAMOFF)
    // 内核调用 sensor.disable_streams()
    // 内核调用 media_pipeline_stop()
```

---

## 12. 关键数据流与锁机制

### 12.1 锁层次

```
graph_mutex（media_device 级）
    |-- 保护 Media graph 的拓扑修改（entity/pad/link 的增删）
    |-- 保护 media_pipeline_start/stop
    v
vb2_queue->lock（队列级）
    |-- 保护 REQBUFS / QBUF / DQBUF / STREAMON / STREAMOFF
    |-- 在等待 DQBUF 时会释放并重新获取
    v
vb2_queue->done_lock（spinlock）
    |-- 保护 done_list（在 IRQ/tasklet 上下文中使用）
    v
v4l2_ctrl_handler->lock
    |-- 保护控制值的读写
    v
media_request->lock（spinlock）
    |-- 保护 request 状态机和对象列表
```

### 12.2 中断上下文安全

`vb2_buffer_done()` 通常在中断上下文（DMA 完成中断）中调用：

- 使用 `spin_lock_irqsave(&q->done_lock)` 保护 `done_list`
- 通过 `wake_up(&q->done_wq)` 唤醒等待进程
- **不得**在此处调用任何可能睡眠的函数

### 12.3 内存屏障与 DMA 一致性

```
CPU 写 buffer → mem_ops->prepare() → DMA 传输 → mem_ops->finish() → CPU 读 buffer
                  ^cache flush                      ^cache invalidate

DMABUF 模式：
  dma_buf_map_attachment() 内部处理 IOMMU 映射和 cache 同步
  V4L2 vb2 层跳过额外的 prepare/finish（skip_cache_sync_on_* = 1）
```

### 12.4 数据流汇总图

```
用户空间
   |
   | QBUF
   v
[queued_list]  ──(buf_queue)──> 驱动/DMA引擎
                                     |
                                     | DMA 传输
                                     |（硬件捕获/处理）
                                     v
                              vb2_buffer_done()
                                     |
                                     v
                              [done_list]  ──(wake_up)──> poll() 返回
                                     |
                                     | DQBUF
                                     v
                               用户空间取走帧数据
                                     |
                                     | 再次 QBUF
                                     v
                               [queued_list]（循环）
```

### 12.5 vb2_queue 核心指标常量

| 常量 | 值 | 含义 |
|---|---|---|
| `VB2_MAX_FRAME` | 32 | 队列最大 buffer 数 |
| `VB2_MAX_PLANES` | 8 | 每个 buffer 最大 plane 数 |
| `VIDEO_NUM_DEVICES` | 256 | 系统最大 video 设备数 |
| `MEDIA_ENTITY_ENUM_MAX_DEPTH` | 16 | graph 遍历最大深度 |
| `V4L2_FRAME_DESC_ENTRY_MAX` | 8 | 帧描述符最大条目数 |

---

## 13. video_device 注册与 file_operations 深度分析

### 13.1 __video_register_device 完整流程

定义于 `drivers/media/v4l2-core/v4l2-dev.c`，第 910 行，完整注册流程如下：

```
__video_register_device(vdev, type, nr, warn_if_nr_in_use, owner)
    |
    |-- 1. 验证参数合法性（vdev->fops、vdev->v4l2_dev 等）
    |
    |-- 2. 根据 type 确定设备号范围和名称前缀
    |      VIDEO: major=VIDEO_MAJOR, 前缀 "video"
    |      VBI:   major=VIDEO_MAJOR, 前缀 "vbi"
    |      SUBDEV:major=VIDEO_MAJOR, 前缀 "v4l-subdev"
    |
    |-- 3. 从 devnode_nums[type] 位图中分配设备编号 N
    |      nr=-1 表示自动分配最小可用编号
    |
    |-- 4. video_devices[vdev->minor] = vdev
    |      记录到全局 video_devices 数组
    |
    |-- 5. vdev->cdev = cdev_alloc()
    |      vdev->cdev->ops = &v4l2_fops   // 内核统一 fops
    |      cdev_add(vdev->cdev, MKDEV(VIDEO_MAJOR, minor), 1)
    |
    |-- 6. 若有 Media Controller：
    |      media_device_register_entity(mdev, &vdev->entity)
    |      v4l2_mc_create_media_graph()    // 创建默认 pipeline（可选）
    |
    |-- 7. device_register(&vdev->dev)    // 在 sysfs 创建节点
    |      设置 set_bit(V4L2_FL_REGISTERED, &vdev->flags)
```

**v4l2_fops 定义**（`drivers/media/v4l2-core/v4l2-dev.c`，第 484-497 行）：

```c
// drivers/media/v4l2-core/v4l2-dev.c: 484-497
static const struct file_operations v4l2_fops = {
    .owner          = THIS_MODULE,
    .read           = v4l2_read,
    .write          = v4l2_write,
    .open           = v4l2_open,
    .get_unmapped_area = v4l2_get_unmapped_area,
    .mmap           = v4l2_mmap,
    .unlocked_ioctl = v4l2_ioctl,
#ifdef CONFIG_COMPAT
    .compat_ioctl   = v4l2_compat_ioctl32,
#endif
    .release        = v4l2_release,
    .poll           = v4l2_poll,
    .llseek         = no_llseek,
};
```

这是内核注册到字符设备层的统一 `file_operations`，与驱动提供的 `v4l2_file_operations` 不同——后者是前者调用的下一层。

### 13.2 v4l2_open 实现细节

定义于 `drivers/media/v4l2-core/v4l2-dev.c`，第 411 行：

```
v4l2_open(inode, filp)
    |
    |-- mutex_lock(&videodev_lock)
    |-- vdev = video_devdata(filp)
    |      = video_devices[iminor(inode)]
    |-- if (!video_is_registered(vdev)) return -ENODEV
    |-- video_get(vdev)   // kref_get，防止设备在 open 期间被注销
    |-- mutex_unlock(&videodev_lock)
    |
    |-- if (!video_is_registered(vdev)) goto done  // 二次检查
    |
    |-- vdev->fops->open(filp)   // 调用驱动的 open
    |
    |-- WARN_ON(!test_bit(V4L2_FL_USES_V4L2_FH, &vdev->flags))
    |      所有驱动必须在 open 中调用 v4l2_fh_open()
    |
done:
    |-- if (ret) video_put(vdev)  // 失败时减少引用计数
```

### 13.3 v4l2_release 与 Request 互斥

```c
// drivers/media/v4l2-core/v4l2-dev.c: 455-482
static int v4l2_release(struct inode *inode, struct file *filp)
{
    struct video_device *vdev = video_devdata(filp);
    int ret;

    // 如果设备支持 Request API，release 必须与 req_queue 互斥
    // 防止 streaming 关闭过程中有新 Request 提交
    if (v4l2_device_supports_requests(vdev->v4l2_dev)) {
        mutex_lock(&vdev->v4l2_dev->mdev->req_queue_mutex);
        ret = vdev->fops->release(filp);
        mutex_unlock(&vdev->v4l2_dev->mdev->req_queue_mutex);
    } else {
        ret = vdev->fops->release(filp);
    }

    video_put(vdev);  // kref_put，引用为 0 时触发 vdev->release()
    return ret;
}
```

### 13.4 valid_ioctls 位图机制

`video_device` 中的 `valid_ioctls` 位图（定义于 `include/media/v4l2-dev.h`，`DECLARE_BITMAP(valid_ioctls, BASE_VIDIOC_PRIVATE)`）用于快速判断驱动是否实现了某个 ioctl，从而在 `video_ioctl2()` 中直接返回 `-ENOTTY` 而无需进入驱动。

```
video_device 注册时:
    v4l2_disable_ioctl_locking(vdev, VIDIOC_QUERYBUF) // 可选择不加锁
    v4l2_disable_ioctl(vdev, VIDIOC_OVERLAY)           // 不支持的 ioctl

用户 ioctl(VIDIOC_OVERLAY):
    -> v4l2_ioctl() 检查 valid_ioctls bit
    -> bit 为 0 -> 直接返回 -ENOTTY
    -> bit 为 1 -> 加锁并调用 ioctl_ops->vidioc_overlay()
```

### 13.5 v4l2_ioctl_ops 核心接口

定义于 `include/media/v4l2-ioctl.h`，关键 ioctl 实现接口：

```c
struct v4l2_ioctl_ops {
    // 能力查询
    int (*vidioc_querycap)(struct file *file, void *fh, struct v4l2_capability *cap);

    // 格式协商
    int (*vidioc_enum_fmt_vid_cap)(struct file *f, void *fh, struct v4l2_fmtdesc *f);
    int (*vidioc_g_fmt_vid_cap)(struct file *f, void *fh, struct v4l2_format *fmt);
    int (*vidioc_s_fmt_vid_cap)(struct file *f, void *fh, struct v4l2_format *fmt);
    int (*vidioc_try_fmt_vid_cap)(struct file *f, void *fh, struct v4l2_format *fmt);

    // 缓冲区管理（通常由 vb2_ioctl_* helpers 填充）
    int (*vidioc_reqbufs)(struct file *f, void *fh, struct v4l2_requestbuffers *b);
    int (*vidioc_querybuf)(struct file *f, void *fh, struct v4l2_buffer *b);
    int (*vidioc_qbuf)(struct file *f, void *fh, struct v4l2_buffer *b);
    int (*vidioc_expbuf)(struct file *f, void *fh, struct v4l2_exportbuffer *e);
    int (*vidioc_dqbuf)(struct file *f, void *fh, struct v4l2_buffer *b);
    int (*vidioc_streamon)(struct file *f, void *fh, enum v4l2_buf_type i);
    int (*vidioc_streamoff)(struct file *f, void *fh, enum v4l2_buf_type i);

    // 控制
    int (*vidioc_queryctrl)(struct file *f, void *fh, struct v4l2_queryctrl *a);
    int (*vidioc_g_ctrl)(struct file *f, void *fh, struct v4l2_control *a);
    int (*vidioc_s_ctrl)(struct file *f, void *fh, struct v4l2_control *a);
    int (*vidioc_g_ext_ctrls)(struct file *f, void *fh, struct v4l2_ext_controls *a);
    int (*vidioc_s_ext_ctrls)(struct file *f, void *fh, struct v4l2_ext_controls *a);
};
```

---

## 14. V4L2 缓冲区内存分配器实现

### 14.1 vb2-dma-contig：连续 DMA 内存

适用于需要物理连续内存的硬件（如不支持 Scatter-Gather 的 DMA 控制器），底层使用 CMA（Contiguous Memory Allocator）。

**核心数据结构**（`drivers/media/common/videobuf2/videobuf2-dma-contig.c`，第 26 行）：

```c
// videobuf2-dma-contig.c: 26-47
struct vb2_dc_buf {
    struct device           *dev;
    void                    *vaddr;       // 内核虚拟地址（CPU 访问用）
    unsigned long           size;
    void                    *cookie;      // dma_alloc_attrs 返回的 cookie
    dma_addr_t              dma_addr;     // DMA 总线地址（硬件 DMA 用）
    unsigned long           attrs;        // DMA 属性（DMA_ATTR_*）
    enum dma_data_direction dma_dir;
    struct sg_table         *dma_sgt;     // 用于 DMABUF 导出的 scatter list

    /* MMAP 相关 */
    struct vb2_vmarea_handler handler;    // vm_area 引用计数管理
    refcount_t              refcount;
    struct sg_table         *sgt_base;

    /* DMABUF 导入相关 */
    struct dma_buf_attachment *db_attach; // 外部 dma_buf 附件

    struct vb2_buffer       *vb;
    bool                    non_coherent_mem; // 是否使用非一致性内存
};
```

**分配流程**（`videobuf2-dma-contig.c`，第 191 行）：

```
vb2_dc_alloc_coherent(buf):
    buf->cookie = dma_alloc_attrs(buf->dev, buf->size,
                                  &buf->dma_addr, GFP_KERNEL, buf->attrs)
    -> CMA 分配物理连续页面
    -> 建立内核虚拟地址映射
    -> buf->vaddr = buf->cookie（coherent 模式下 vaddr = cookie）

vb2_dc_alloc_non_coherent(buf):
    buf->vaddr = dma_alloc_noncontiguous(buf->dev, buf->size,
                                          buf->dma_dir, ...)
    -> 允许非连续物理内存，但设备必须支持 IOMMU
```

**memops 实现**（`videobuf2-dma-contig.c`，第 808 行）：

```c
const struct vb2_mem_ops vb2_dma_contig_memops = {
    .alloc          = vb2_dc_alloc,
    .put            = vb2_dc_put,
    .get_dmabuf     = vb2_dc_get_dmabuf,
    .cookie         = vb2_dc_cookie,    // 返回 &dma_addr
    .vaddr          = vb2_dc_vaddr,     // 返回内核虚拟地址
    .mmap           = vb2_dc_mmap,
    .get_userptr    = vb2_dc_get_userptr,
    .put_userptr    = vb2_dc_put_userptr,
    .prepare        = vb2_dc_prepare,   // dma_sync_sgtable_for_device
    .finish         = vb2_dc_finish,    // dma_sync_sgtable_for_cpu
    .map_dmabuf     = vb2_dc_map_dmabuf,
    .unmap_dmabuf   = vb2_dc_unmap_dmabuf,
    .attach_dmabuf  = vb2_dc_attach_dmabuf,
    .detach_dmabuf  = vb2_dc_detach_dmabuf,
    .num_users      = vb2_dc_num_users,
};
```

### 14.2 vb2-dma-sg：Scatter-Gather DMA

适用于支持 IOMMU 的平台，物理内存可以不连续，通过 IOMMU 映射为设备连续地址空间。

```
alloc():
    alloc_pages_bulk_array()  // 分配多个物理页（可不连续）
    sg_alloc_table_from_pages()  // 建立 scatter-gather 表
    dma_map_sgtable()           // 通过 IOMMU 建立设备地址映射

DMA 传输时设备看到的是连续地址（IOMMU 重映射），
但实际物理内存是分散的页面。
```

```
+--------------+    IOMMU 映射    +------------------+
| 物理页 A     | <-- 虚拟连续 --> | 设备 DMA 地址空间 |
| 物理页 C     |                  | [addr_start ..   |
| 物理页 F     |                  |  addr_end]       |
+--------------+                  +------------------+
```

### 14.3 vb2-vmalloc：内核虚拟内存

最简单的分配器，使用 `vmalloc()` 分配内核虚拟连续但物理可不连续的内存，不支持 DMA。主要用于 USB 摄像头等通过 CPU 拷贝传输数据的场景。

```c
static void *vb2_vmalloc_alloc(struct vb2_buffer *vb, struct device *dev,
                                unsigned long size)
{
    struct vb2_vmalloc_buf *buf = kzalloc(sizeof(*buf), GFP_KERNEL);
    buf->vaddr = vmalloc_user(buf->size);  // vmalloc + 映射为用户可访问
    // ...
}
```

### 14.4 三种分配器对比

```
+------------------+----------+----------+----------+
| 特性             | vmalloc  | dma-contig| dma-sg   |
+------------------+----------+----------+----------+
| 物理连续         | 不要求   | 必须     | 不要求   |
| DMA 支持         | 不支持   | 支持     | 需 IOMMU |
| 性能             | 最低     | 中等     | 最高     |
| 内存压力         | 低       | 高(CMA)  | 低       |
| DMABUF 导出      | 不支持   | 支持     | 支持     |
| 典型用途         | USB 摄像头| ISP/CSI  | GPU 共享 |
+------------------+----------+----------+----------+
```

---

## 15. V4L2 M2M（内存到内存）框架

### 15.1 M2M 框架概述

V4L2 M2M（Memory-to-Memory）框架用于硬件视频编解码器、图像处理器等"读取输入缓冲区、写入输出缓冲区"的设备类型。与采集设备不同，M2M 设备同时拥有 **OUTPUT 队列**（输入给硬件）和 **CAPTURE 队列**（硬件输出）。

```
用户空间写入                       用户空间读取
压缩视频数据                         解码帧数据
     |                                  ^
     v                                  |
+----------+                       +----------+
| OUTPUT   |                       | CAPTURE  |
| queue    |                       | queue    |
| (vb2)   |                       | (vb2)   |
+----+-----+                       +-----^----+
     |  QBUF                             |  DQBUF
     v                                   |
+-------------------------------------------+
|          硬件编解码器                      |
|   (H.264 / HEVC / VP8 / JPEG 等)          |
+-------------------------------------------+
         ^                   |
         |  OUTPUT buf       |  CAPTURE buf
         +--- DMA 读 --------+--- DMA 写
```

### 15.2 核心数据结构

#### v4l2_m2m_ops：驱动回调

定义于 `include/media/v4l2-mem2mem.h`，第 42 行：

```c
// include/media/v4l2-mem2mem.h: 42-46
struct v4l2_m2m_ops {
    // 必须实现：触发硬件执行一次编解码操作
    // 此回调返回后硬件可以仍在运行（异步）
    void (*device_run)(void *priv);

    // 可选：检查是否准备好执行一次 job
    // 返回 0 表示未就绪，非 0 表示就绪
    int (*job_ready)(void *priv);

    // 可选：请求尽快中止当前正在运行的 job
    void (*job_abort)(void *priv);
};
```

#### v4l2_m2m_ctx：每个文件句柄的上下文

定义于 `include/media/v4l2-mem2mem.h`，第 105 行：

```c
// include/media/v4l2-mem2mem.h: 105-130
struct v4l2_m2m_ctx {
    struct mutex                *q_lock;         // 保护两个队列的互斥锁

    bool                        new_frame;       // 是否为新帧的开始
    bool                        is_draining;     // 是否在排空（EOS 处理）
    struct vb2_v4l2_buffer     *last_src_buf;    // 最后一个 OUTPUT buffer（EOS 标记）
    bool                        next_buf_last;   // 下一个 CAPTURE buf 将被标记为 last
    bool                        has_stopped;     // 设备已停止
    bool                        ignore_cap_streaming; // 即使 CAPTURE 未 stream，也可调度

    struct v4l2_m2m_dev        *m2m_dev;         // 所属 M2M 设备（不透明）

    struct v4l2_m2m_queue_ctx   cap_q_ctx;       // CAPTURE 队列上下文
    struct v4l2_m2m_queue_ctx   out_q_ctx;       // OUTPUT 队列上下文

    struct list_head            queue;           // 在 m2m_dev->job_queue 中的节点
    unsigned long               job_flags;       // TRANS_QUEUED/TRANS_RUNNING/TRANS_ABORT
    wait_queue_head_t           finished;        // 等待 job 完成的等待队列

    void                       *priv;            // 驱动私有数据
};
```

#### v4l2_m2m_queue_ctx：单队列上下文

定义于 `include/media/v4l2-mem2mem.h`，第 65 行：

```c
// include/media/v4l2-mem2mem.h: 65-72
struct v4l2_m2m_queue_ctx {
    struct vb2_queue    q;           // 嵌入的 vb2 队列
    struct list_head    rdy_queue;   // 已就绪（QBUF 后）的 buffer 列表
    spinlock_t          rdy_spinlock;
    u8                  num_rdy;     // 就绪 buffer 数量
    bool                buffered;    // 是否为"buffered"模式（始终认为有一个 buf 可用）
};
```

#### v4l2_m2m_dev：设备级状态

定义于 `drivers/media/v4l2-core/v4l2-mem2mem.c`，第 95 行：

```c
// v4l2-mem2mem.c: 95-115
struct v4l2_m2m_dev {
    struct v4l2_m2m_ctx     *curr_ctx;       // 当前正在执行的上下文
#ifdef CONFIG_MEDIA_CONTROLLER
    struct media_entity     *source;          // Media graph: source 实体
    struct media_pad        source_pad;
    struct media_entity     sink;             // Media graph: sink 实体
    struct media_pad        sink_pad;
    struct media_entity     proc;             // Media graph: 处理器实体
    struct media_pad        proc_pads[2];
    struct media_intf_devnode *intf_devnode;
#endif
    struct list_head        job_queue;        // 等待执行的 job（m2m_ctx 链表）
    spinlock_t              job_spinlock;     // 保护 job_queue 和 curr_ctx
    struct work_struct      job_work;         // 工作队列项，用于异步调度
    unsigned long           job_queue_flags;  // QUEUE_PAUSED 等

    const struct v4l2_m2m_ops *m2m_ops;
    struct kref             kref;
};
```

### 15.3 M2M 调度机制

M2M 框架的核心是 job 调度器，负责在硬件空闲时选择下一个就绪的上下文并执行。

**v4l2_m2m_try_run 实现**（`v4l2-mem2mem.c`，第 252 行）：

```c
// v4l2-mem2mem.c: 252-282
static void v4l2_m2m_try_run(struct v4l2_m2m_dev *m2m_dev)
{
    unsigned long flags;

    spin_lock_irqsave(&m2m_dev->job_spinlock, flags);

    // 如果当前有 job 在运行，不调度新 job
    if (NULL != m2m_dev->curr_ctx) {
        spin_unlock_irqrestore(&m2m_dev->job_spinlock, flags);
        return;
    }

    // job 队列为空
    if (list_empty(&m2m_dev->job_queue)) {
        spin_unlock_irqrestore(&m2m_dev->job_spinlock, flags);
        return;
    }

    // 队列被暂停（如 suspend 时）
    if (m2m_dev->job_queue_flags & QUEUE_PAUSED) {
        spin_unlock_irqrestore(&m2m_dev->job_spinlock, flags);
        return;
    }

    // 取队列头的 m2m_ctx 作为当前 job
    m2m_dev->curr_ctx = list_first_entry(&m2m_dev->job_queue,
                               struct v4l2_m2m_ctx, queue);
    m2m_dev->curr_ctx->job_flags |= TRANS_RUNNING;
    spin_unlock_irqrestore(&m2m_dev->job_spinlock, flags);

    // 调用驱动的 device_run，启动硬件
    m2m_dev->m2m_ops->device_run(m2m_dev->curr_ctx->priv);
}
```

**调度流程图**：

```
用户 QBUF (OUTPUT 或 CAPTURE)
    |
    v
vb2_qbuf() -> buf_queue()
    |
    v
v4l2_m2m_try_schedule(m2m_ctx)
    |
    v
__v4l2_m2m_try_queue():
    检查条件：
    1. OUTPUT queue streaming 中
    2. CAPTURE queue streaming 中（或 ignore_cap_streaming）
    3. 有就绪的 OUTPUT buffer（src != NULL）
    4. 有就绪的 CAPTURE buffer（dst != NULL）或 buffered 模式
    5. job 未已在队列中（!TRANS_QUEUED）
    6. job_ready() 返回非 0（驱动认可）
    -> 满足：list_add_tail(m2m_ctx, &m2m_dev->job_queue)
    |
    v
v4l2_m2m_try_run(m2m_dev)
    |-- curr_ctx == NULL（无 job 运行）
    |-- job_queue 非空
    |-- 取头部 m2m_ctx，设置 curr_ctx
    |-- 调用 device_run(priv)
    |
    v
驱动启动 DMA 编解码
    |
    v
编解码完成中断
    |
    v
v4l2_m2m_buf_done_and_job_finish(m2m_dev, m2m_ctx, state)
    |-- vb2_buffer_done(src_buf, state)
    |-- vb2_buffer_done(dst_buf, state)
    |-- curr_ctx = NULL
    |-- 调度下一个 job（v4l2_m2m_schedule_next_job）
```

### 15.4 EOS（End of Stream）处理

M2M 解码器需要处理码流结束的情况：

```
1. 用户发送空 OUTPUT buffer（bytesused=0）标记 EOS
   -> m2m_ctx->is_draining = true
   -> m2m_ctx->last_src_buf = 空 buffer

2. 驱动处理完最后的压缩数据后调用
   v4l2_m2m_last_buffer_done(m2m_ctx, last_dst_buf)
   -> V4L2_BUF_FLAG_LAST 标志设置在最后的 CAPTURE buffer
   -> m2m_ctx->has_stopped = true

3. 用户 DQBUF 取回带 V4L2_BUF_FLAG_LAST 的 CAPTURE buffer
   -> 知道解码已完成

4. 用户发送 VIDIOC_DECODER_CMD(V4L2_DEC_CMD_STOP) 或重置队列
```

### 15.5 M2M 驱动实现模式

```c
// 典型 M2M 驱动结构示意（伪代码）
static const struct v4l2_m2m_ops codec_m2m_ops = {
    .device_run  = codec_device_run,
    .job_ready   = codec_job_ready,
    .job_abort   = codec_job_abort,
};

// probe 时：
ctx->m2m_dev = v4l2_m2m_init(&codec_m2m_ops);

// open 时：
ctx->m2m_ctx = v4l2_m2m_ctx_init(ctx->m2m_dev, ctx,
                                   &codec_queue_init);

// codec_device_run:
static void codec_device_run(void *priv)
{
    struct codec_ctx *ctx = priv;
    struct vb2_v4l2_buffer *src = v4l2_m2m_next_src_buf(ctx->m2m_ctx);
    struct vb2_v4l2_buffer *dst = v4l2_m2m_next_dst_buf(ctx->m2m_ctx);

    // 设置 DMA 地址到硬件寄存器
    writel(vb2_dma_contig_plane_dma_addr(&src->vb2_buf, 0), codec->src_addr);
    writel(vb2_dma_contig_plane_dma_addr(&dst->vb2_buf, 0), codec->dst_addr);

    // 启动硬件
    writel(START_BIT, codec->ctrl_reg);
    // device_run 返回，硬件异步运行
}

// 中断处理:
static irqreturn_t codec_irq_handler(int irq, void *dev_id)
{
    // ...
    v4l2_m2m_buf_done_and_job_finish(ctx->m2m_dev, ctx->m2m_ctx,
                                      VB2_BUF_STATE_DONE);
    return IRQ_HANDLED;
}
```

### 15.6 M2M Media Controller 集成

M2M 设备可选择性地注册到 Media Controller，展示为三个实体：

```
+----------+       +----------+       +----------+
|  source  | ----> |   proc   | ----> |   sink   |
| (OUTPUT) |       | (codec)  |       | (CAPTURE)|
+----------+       +----------+       +----------+
     |                  |                  |
     |           media_entity              |
     |           /dev/video_codec          |
     v                                     v
  输入端口                              输出端口

v4l2_m2m_register_media_controller(m2m_dev, vdev, function)
    -> 创建 source/proc/sink 三个 media_entity
    -> 创建 source->proc 和 proc->sink 两条 link
    -> 用 media_create_intf_link() 关联 video_device 接口
```

---

## 16. MIPI CSI-2 接口支持

### 16.1 MIPI CSI-2 概述

MIPI CSI-2（Camera Serial Interface 2）是移动设备摄像头的主流接口标准，由 MIPI Alliance 定义。Linux 内核通过 V4L2 子设备框架和媒体总线 API 来支持 CSI-2。

### 16.2 CSI-2 物理层

CSI-2 支持两种物理层：

```
D-PHY（更常见）:
  差分信号对：Clock Lane（1对）+ Data Lane（最多 8 对）
  工作模式：
    LP（Low Power）模式：控制状态、停止时
    HS（High Speed）模式：高速数据传输
  典型速率：每通道 80 Mbps ~ 4.5 Gbps

C-PHY:
  三线信号组：每个 trio 可达 5.7 Gbps
  更适合超高分辨率传感器
  Linux: V4L2_MBUS_CSI2_CPHY
```

### 16.3 v4l2_mbus_config_mipi_csi2 结构

定义于 `include/media/v4l2-mediabus.h`，第 105 行：

```c
// include/media/v4l2-mediabus.h: 105-112
struct v4l2_mbus_config_mipi_csi2 {
    unsigned int flags;               // V4L2_MBUS_CSI2_NONCONTINUOUS_CLOCK 等
    unsigned char data_lanes[V4L2_MBUS_CSI2_MAX_DATA_LANES]; // 每个数据通道的物理编号
    unsigned char clock_lane;         // 时钟通道的物理编号
    unsigned char num_data_lanes;     // 数据通道数（1/2/4/8）
    bool lane_polarities[1 + V4L2_MBUS_CSI2_MAX_DATA_LANES]; // 通道极性反转
    enum v4l2_mbus_csi2_cphy_line_orders_type line_orders[V4L2_MBUS_CSI2_MAX_DATA_LANES];
};
```

**CSI-2 媒体总线类型**（`include/media/v4l2-mediabus.h`，第 157 行）：

```c
enum v4l2_mbus_type {
    V4L2_MBUS_UNKNOWN,
    V4L2_MBUS_PARALLEL,   // 并行接口（HSYNC/VSYNC/PCLK）
    V4L2_MBUS_BT656,      // BT.656/BT.1120 嵌入同步
    V4L2_MBUS_CSI1,       // MIPI CSI-1
    V4L2_MBUS_CCP2,       // CCP2（Compact Camera Port 2）
    V4L2_MBUS_CSI2_DPHY,  // MIPI CSI-2 D-PHY
    V4L2_MBUS_CSI2_CPHY,  // MIPI CSI-2 C-PHY
    V4L2_MBUS_DPI,        // MIPI DPI（视频显示）
    V4L2_MBUS_INVALID,
};
```

### 16.4 v4l2_fwnode_endpoint：设备树绑定

定义于 `include/media/v4l2-fwnode.h`，第 42 行，用于从设备树/ACPI 解析 CSI-2 配置：

```c
// include/media/v4l2-fwnode.h: 42-52
struct v4l2_fwnode_endpoint {
    struct fwnode_endpoint base;     // fwnode 端点基类
    enum v4l2_mbus_type bus_type;    // 总线类型（自动检测或从 DT 读取）
    struct {
        struct v4l2_mbus_config_parallel parallel;
        struct v4l2_mbus_config_mipi_csi1 mipi_csi1;
        struct v4l2_mbus_config_mipi_csi2 mipi_csi2; // CSI-2 配置
    } bus;
    u64 *link_frequencies;           // 支持的链路频率列表（Hz）
    unsigned int nr_of_link_frequencies;
};
```

**设备树示例**：

```dts
/* 摄像头传感器节点 */
imx258: camera@1a {
    compatible = "sony,imx258";
    reg = <0x1a>;

    port {
        imx258_out: endpoint {
            remote-endpoint = <&csi2_in>;
            bus-type = <4>;           /* V4L2_FWNODE_BUS_TYPE_CSI2_DPHY */
            data-lanes = <1 2 3 4>;   /* 4 条数据通道，物理编号 1-4 */
            clock-lanes = <0>;        /* 时钟通道物理编号 0 */
            link-frequencies = /bits/ 64 <498000000>;  /* 498 MHz */
        };
    };
};

/* CSI-2 接收器 */
csi2: csi2@fe980000 {
    compatible = "rockchip,rk3399-mipi-dphy";
    /* ... */
    ports {
        port@0 {
            csi2_in: endpoint {
                remote-endpoint = <&imx258_out>;
                data-lanes = <1 2 3 4>;
            };
        };
    };
};
```

**解析代码**：

```c
// 驱动 probe 中
struct v4l2_fwnode_endpoint ep = {
    .bus_type = V4L2_MBUS_CSI2_DPHY
};
ret = v4l2_fwnode_endpoint_alloc_parse(endpoint_fwnode, &ep);
// ep.bus.mipi_csi2.num_data_lanes = 4
// ep.bus.mipi_csi2.data_lanes = {1, 2, 3, 4}
// ep.link_frequencies[0] = 498000000
```

### 16.5 CSI-2 帧描述符与虚拟通道

CSI-2 支持多路复用（虚拟通道 VC 0-3 和数据类型 DT），通过帧描述符传递给接收器：

**v4l2_mbus_frame_desc**（`include/media/v4l2-subdev.h`，第 398 行）：

```c
// include/media/v4l2-subdev.h: 393-401
struct v4l2_mbus_frame_desc {
    enum v4l2_mbus_frame_desc_type type;  // PARALLEL / CSI2
    unsigned short num_entries;
    struct v4l2_mbus_frame_desc_entry entry[V4L2_FRAME_DESC_ENTRY_MAX];
};

// 每个条目描述一路流
struct v4l2_mbus_frame_desc_entry {
    enum v4l2_mbus_frame_desc_flags flags;
    u32 stream;         // 多路流中的流 ID
    u32 pixelcode;      // 媒体总线像素格式码
    u32 length;         // 帧字节数（估算）
    union {
        struct v4l2_mbus_frame_desc_entry_csi2 csi2; // CSI-2 专用
    } bus;
};

struct v4l2_mbus_frame_desc_entry_csi2 {
    u8 vc;   // Virtual Channel（0-3）
    u8 dt;   // Data Type ID（如 0x2B = RAW10，0x1E = YUV422 8-bit）
};
```

**多路流 CSI-2 典型配置**：

```
传感器发送 2 路流（RAW12 主图像 + 嵌入式数据）:

entry[0]: vc=0, dt=0x2C (RAW12), pixelcode=SRGGB12_1X12
entry[1]: vc=0, dt=0x12 (embedded), flags=FL_BLOB

CSI-2 接收器 get_frame_desc() 返回此描述符
路由配置（routing）将 vc0/dt0x2C 路由到 DMA 节点 /dev/video0
```

### 16.6 CSI-2 时序与 LP-11 模式

CSI-2 链路在启动前需要传感器将所有通道置于 LP-11（高电平）状态，再切换到 HS 模式：

```
LP-11 状态（停止模式）:
  Dp = High, Dn = High

HS 进入序列:
  LP-11 -> LP-01 -> LP-00 -> HS-0 -> HS 数据

驱动处理（v4l2_subdev_video_ops.pre_streamon）:
    sensor_pre_streamon(sd, V4L2_SUBDEV_PRE_STREAMON_FL_MANUAL_LP)
    -> 传感器将 MIPI 通道置于 LP-11

    csi_receiver_wait_lp11()
    -> CSI-2 接收器等待 LP-11 状态稳定

    sensor_enable_streams()
    -> 传感器开始发送 HS 数据
```

---

## 17. V4L2 异步子设备注册

### 17.1 异步注册的必要性

在复杂的嵌入式系统中，摄像头 Pipeline 中的各设备（传感器、CSI 接收器、ISP）可能由不同的驱动管理，且 probe 顺序无法保证。V4L2 的异步子设备注册机制允许桥接驱动在子设备尚未 probe 完成时先行初始化，等待子设备注册后再完成整体初始化。

### 17.2 核心结构

#### v4l2_async_notifier：桥接驱动的等待器

定义于 `include/media/v4l2-async.h`，第 118 行：

```c
// include/media/v4l2-async.h: 118-129
struct v4l2_async_notifier {
    const struct v4l2_async_notifier_operations *ops;
    struct v4l2_device       *v4l2_dev;    // 绑定的 v4l2_device
    struct v4l2_subdev       *sd;          // 绑定的 subdev（subdev notifier 用）
    struct v4l2_async_notifier *parent;    // 父 notifier（嵌套）

    struct list_head          waiting_list;  // 尚未 bound 的 connection 列表
    struct list_head          done_list;     // 已 bound 的 connection 列表
};
```

#### v4l2_async_notifier_operations：notifier 回调

```c
// include/media/v4l2-async.h: 95-103
struct v4l2_async_notifier_operations {
    // 子设备成功 bound 到 notifier 时调用
    int (*bound)(struct v4l2_async_notifier *notifier,
                 struct v4l2_subdev *subdev,
                 struct v4l2_async_connection *asc);

    // 所有等待的子设备都已 bound 时调用（整体 pipeline 就绪）
    int (*complete)(struct v4l2_async_notifier *notifier);

    // 子设备 unbound 时调用（如驱动卸载）
    void (*unbind)(struct v4l2_async_notifier *notifier,
                   struct v4l2_subdev *subdev,
                   struct v4l2_async_connection *asc);

    // 释放 asc 私有数据时调用
    void (*destroy)(struct v4l2_async_connection *asc);
};
```

#### v4l2_async_connection：匹配描述符

定义于 `include/media/v4l2-async.h`，第 79 行：

```c
struct v4l2_async_connection {
    struct v4l2_async_notifier *notifier;
    struct list_head asc_entry;       // 在 notifier->waiting_list/done_list 中
    struct list_head asc_subdev_entry; // 在子设备的 fwnode endpoint 列表中
};
```

### 17.3 异步注册流程

```
桥接驱动 probe:
+------------------------------------------+
| 1. v4l2_async_nf_init(&notifier, v4l2_dev)
|
| 2. 通过 fwnode 解析子设备端点：
|    for each remote endpoint:
|        asc = v4l2_async_nf_add_fwnode_remote(
|                  &notifier, endpoint_fwnode, sizeof(my_asc))
|        // asc 描述"期望的"子设备
|
| 3. v4l2_async_nf_register(&notifier)
|    -> 扫描已注册的 v4l2_subdev，尝试匹配
|    -> 未匹配的放入 waiting_list
+------------------------------------------+
         |
         | 等待...
         |
传感器驱动 probe（I2C 驱动加载后）:
+------------------------------------------+
| v4l2_async_register_subdev(sd)
|    -> 遍历所有 notifier 的 waiting_list
|    -> 根据 fwnode 匹配
|    -> 找到匹配: notifier->ops->bound(notifier, sd, asc)
|    -> 移入 done_list
|
| 若所有 waiting_list 为空:
|    -> notifier->ops->complete(notifier)
|    -> 此时桥接驱动完成 pipeline 创建
+------------------------------------------+
```

### 17.4 fwnode 匹配机制

匹配逻辑基于 `fwnode_handle` 比较：

```c
// v4l2-async.c 中的匹配判断（简化）
static bool v4l2_async_match_fwnode(struct v4l2_subdev *sd,
                                     struct fwnode_handle *fwnode)
{
    // 子设备的 sd->fwnode 与 asc 中记录的 fwnode 比较
    return sd->fwnode == fwnode ||
           fwnode_graph_is_endpoint(fwnode) &&
           sd->fwnode == fwnode_graph_get_port_parent(fwnode);
}
```

fwnode 来源：
- **设备树**：`of_fwnode_handle(np)` 从 `struct device_node *` 获取
- **ACPI**：`acpi_fwnode_handle(adev)` 从 ACPI 设备获取

---

## 18. V4L2 文件句柄与事件机制

### 18.1 v4l2_fh：文件句柄

每次 `open()` 调用都对应一个 `v4l2_fh` 实例，定义于 `include/media/v4l2-fh.h`，第 42 行：

```c
// include/media/v4l2-fh.h: 42-62
struct v4l2_fh {
    struct list_head        list;      // 在 video_device->fh_list 中的节点
    struct video_device    *vdev;      // 所属视频设备
    struct v4l2_ctrl_handler *ctrl_handler; // 文件句柄级控制句柄（可选）

    enum v4l2_priority      prio;      // 此文件句柄的优先级

    /* 事件相关 */
    wait_queue_head_t       wait;      // 等待事件的等待队列
    struct mutex            subscribe_lock;
    struct list_head        subscribed; // 已订阅的事件类型列表
    struct list_head        available;  // 待取走的事件队列
    unsigned int            navailable; // available 队列中的事件数
    u32                     sequence;   // 事件序列号
    struct v4l2_subscribed_event *panic_sev; // 紧急事件（不可丢弃）
};
```

**生命周期**：

```
驱动 .open():
    v4l2_fh_init(fh, vdev)    // 初始化结构
    v4l2_fh_add(fh, filp)     // 添加到 vdev->fh_list，关联到 filp
    // 等价于: v4l2_fh_open(filp) 一步完成

驱动 .release():
    v4l2_fh_del(fh, filp)     // 从 vdev->fh_list 移除
    v4l2_fh_exit(fh)          // 清理（取消所有事件订阅）
    // 等价于: v4l2_fh_release(filp) 一步完成
```

### 18.2 V4L2 事件系统

V4L2 事件机制允许内核向用户空间异步发送通知（如控制值变化、信号丢失等）。

**用户空间接口**：

```c
// 订阅事件
struct v4l2_event_subscription sub = {
    .type = V4L2_EVENT_CTRL,   // 控制值变化
    .id   = V4L2_CID_BRIGHTNESS,
};
ioctl(fd, VIDIOC_SUBSCRIBE_EVENT, &sub);

// poll 等待事件
poll(fd, POLLIN | POLLPRI, timeout);  // 事件触发 POLLPRI

// 取出事件
struct v4l2_event ev;
ioctl(fd, VIDIOC_DQEVENT, &ev);
```

**内核发送事件**（`include/media/v4l2-event.h`，第 106 行）：

```c
// include/media/v4l2-event.h: 95-121
void v4l2_event_queue(struct video_device *vdev, const struct v4l2_event *ev);
void v4l2_event_queue_fh(struct v4l2_fh *fh, const struct v4l2_event *ev);
```

**事件类型**（`include/uapi/linux/videodev2.h`）：

| 事件类型 | 值 | 触发场景 |
|---|---|---|
| `V4L2_EVENT_ALL` | 0 | 通配（取消所有订阅时使用）|
| `V4L2_EVENT_VSYNC` | 1 | 垂直同步（场/帧开始）|
| `V4L2_EVENT_EOS` | 2 | 码流结束（M2M 解码完成）|
| `V4L2_EVENT_CTRL` | 3 | 控制值变化（自动曝光调整等）|
| `V4L2_EVENT_FRAME_SYNC` | 4 | 帧同步（与 Request API 配合）|
| `V4L2_EVENT_SOURCE_CHANGE` | 5 | 输入信号变化（采集卡）|
| `V4L2_EVENT_MOTION_DET` | 6 | 运动检测（智能摄像头）|
| `V4L2_EVENT_PRIVATE_START` | 0x08000000 | 驱动自定义事件起始值 |

**事件数据结构**：

```c
struct v4l2_event {
    __u32                   type;       // 事件类型
    union {
        struct v4l2_event_vsync         vsync;
        struct v4l2_event_ctrl          ctrl;    // 控制事件：old/new 值
        struct v4l2_event_frame_sync    frame_sync;
        struct v4l2_event_source_change src_change;
        struct v4l2_event_motion_det    motion_det;
        __u8                data[64];   // 自定义数据
    } u;
    __u32                   pending;    // 队列中剩余事件数
    __u32                   sequence;   // 序列号（可检测丢事件）
    struct timespec64       timestamp;  // 事件时间戳
    __u32                   id;         // 与 sub.id 对应
    __u32                   reserved[8];
};
```

### 18.3 控制事件

当控制值被改变（无论通过哪个文件句柄，或被自动控制算法修改）时，若用户已订阅 `V4L2_EVENT_CTRL`，会收到通知：

```
用户 A 订阅 V4L2_EVENT_CTRL(CID_EXPOSURE)
    |
    v
用户 B（或内核自动曝光算法）修改 EXPOSURE
    |
v4l2_ctrl_notify() 触发事件
    |
    v
用户 A poll() 返回 POLLPRI
用户 A ioctl(VIDIOC_DQEVENT) 得到:
    ev.u.ctrl.changes = V4L2_EVENT_CTRL_CH_VALUE
    ev.u.ctrl.value   = 新的曝光值
```

---

## 19. Media Controller mc/ 框架深度分析

### 19.1 mc/ 目录源码组成

`drivers/media/mc/` 目录包含 Media Controller 的核心实现：

| 文件 | 功能 |
|---|---|
| `mc-device.c` | `media_device` 的注册、ioctl、graph 管理 |
| `mc-devnode.c` | `/dev/mediaX` 字符设备节点 |
| `mc-entity.c` | `media_entity`、`media_pad`、`media_link` 操作 |
| `mc-request.c` | `media_request` 实现（Request API 后端）|
| `mc-dev-allocator.c` | Media 设备分配器（按总线类型去重）|

### 19.2 graph 遍历算法

Media Controller 提供图遍历 API，用于 pipeline 启动/停止、格式验证等：

**media_graph_walk**（`include/media/media-entity.h`）：

```c
struct media_graph {
    struct {
        struct media_entity *entity;
        struct list_head    *link;
    } stack[MEDIA_ENTITY_ENUM_MAX_DEPTH];  // DFS 遍历栈
    struct media_entity_enum ent_enum;     // 已访问实体位图（防止环路）
    int top;                               // 栈顶指针
};
```

**遍历流程**：

```
media_graph_walk_init(&graph, mdev)
media_graph_walk_start(&graph, start_pad)

while ((entity = media_graph_walk_next(&graph))) {
    // 处理 entity...
    // 遍历所有启用的 link，将未访问的相邻 entity 压栈
}

media_graph_walk_cleanup(&graph)
```

**DFS 实现逻辑**（`drivers/media/mc/mc-entity.c`）：

```
媒体图遍历（深度优先）示意:

  Sensor --[link]--> CSI2 --[link]--> ISP --[link]--> video0

遍历序（从 video0 反向）：
  push(video0)
  pop -> video0, 检查其 SINK pads 的启用 link
    push(ISP)
  pop -> ISP, 检查其 SINK pads
    push(CSI2)
  pop -> CSI2, 检查其 SINK pads
    push(Sensor)
  pop -> Sensor, 无 SINK pads（source only）
  遍历完成
```

### 19.3 media_pipeline_start 详细流程

```c
// drivers/media/mc/mc-entity.c
int media_pipeline_start(struct media_pad *pad, struct media_pipeline *pipe)
{
    struct media_device *mdev = pad->entity->graph_obj.mdev;

    mutex_lock(&mdev->graph_mutex);
    ret = __media_pipeline_start(pad, pipe);
    mutex_unlock(&mdev->graph_mutex);
    return ret;
}

static int __media_pipeline_start(struct media_pad *start_pad,
                                    struct media_pipeline *pipe)
{
    // 1. 增加 pipe->start_count（支持嵌套调用）
    // 2. 若 start_count 已 > 0，直接返回（已启动）
    // 3. 图遍历：从 start_pad 开始
    //    for each pad in graph:
    //        if pad->pipe && pad->pipe != pipe: 返回 -EBUSY（冲突）
    //        pad->pipe = pipe
    //        加入 pipe->pads 列表
    // 4. 对每条 link 调用 media_entity->ops->link_validate()
    //    子设备 link_validate 检查 source/sink 格式是否匹配
    // 5. 若验证失败：回滚（清除所有 pad->pipe）
}
```

### 19.4 link 状态管理

**link flags** 含义：

```c
// include/media/media-entity.h
#define MEDIA_LNK_FL_ENABLED    BIT(0)  // link 当前启用（数据可流通）
#define MEDIA_LNK_FL_IMMUTABLE  BIT(1)  // 不可修改（硬件固定连接）
#define MEDIA_LNK_FL_DYNAMIC    BIT(2)  // 可在 streaming 中动态修改
```

**MEDIA_IOC_SETUP_LINK** 流程：

```
用户 ioctl(media_fd, MEDIA_IOC_SETUP_LINK, {flags: ENABLED/DISABLED})
    |
    v
media_device_link_notify(link, flags, MEDIA_DEV_NOTIFY_PRE_LINK_CH)
    -> 驱动可在此拒绝 link 切换（如 ISP 不允许 streaming 时切换输入）
    |
    v
__media_entity_setup_link()
    -> 修改 link->flags 和 reverse->flags
    -> 更新 pad->num_links 计数
    |
    v
media_device_link_notify(link, flags, MEDIA_DEV_NOTIFY_POST_LINK_CH)
    -> 驱动处理 link 变更后的配置更新
```

### 19.5 media_request 在 mc/ 中的实现

Request API 的核心实现在 `drivers/media/mc/mc-request.c`：

```
MEDIA_IOC_REQUEST_ALLOC:
    ops->req_alloc(mdev)  或 media_request_alloc(mdev)
    anon_inode_getfd("media request", &request_fops, req, ...)
    返回 fd

MEDIA_REQUEST_IOC_QUEUE:
    state: IDLE -> VALIDATING
    ops->req_validate(req)   // 驱动验证 request 完整性
    state: VALIDATING -> QUEUED
    ops->req_queue(req)      // 驱动提交硬件

MEDIA_REQUEST_IOC_REINIT:
    state: COMPLETE -> CLEANING
    清除所有绑定的 request object
    state: CLEANING -> IDLE
    可重复使用
```

---

## 20. V4L2 控件框架深度实现

### 20.1 v4l2_ctrl_handler 结构

控件框架的顶层容器（`include/media/v4l2-ctrls.h`）：

```c
struct v4l2_ctrl_handler {
    struct mutex        _lock;       // 默认互斥锁
    struct mutex       *lock;        // 实际使用的锁（可被替换）
    struct list_head    ctrls;       // 所有 v4l2_ctrl 链表
    struct list_head    ctrl_refs;   // 所有 v4l2_ctrl_ref（含继承的）链表
    struct v4l2_ctrl_handler *next;  // 链表中的下一个 handler（控制继承链）
    struct v4l2_ctrl   **buckets;    // 哈希桶（按 ctrl->id 快速查找）
    u32                 nr_of_buckets;
    int                 error;       // 首次错误的错误码（延迟上报）
    bool                request_is_queued;
    struct list_head    requests;    // 关联的 media_request 对象列表
    struct list_head    requests_queued;
    struct media_request_object_ops *req_obj_ops;
};
```

### 20.2 v4l2_ctrl_handler_init 与分配

```c
// 使用示例
struct v4l2_ctrl_handler hdl;
v4l2_ctrl_handler_init(&hdl, 10);  // 10 = 预期控制数量（用于哈希桶大小提示）

// 添加标准控制
struct v4l2_ctrl *brightness = v4l2_ctrl_new_std(&hdl, &sensor_ctrl_ops,
    V4L2_CID_BRIGHTNESS,
    -128,   // min
    127,    // max
    1,      // step
    0);     // default

// 添加菜单控制
static const char * const wb_menu[] = {
    "Auto", "Sunny", "Cloudy", "Fluorescent", NULL
};
v4l2_ctrl_new_std_menu_items(&hdl, &sensor_ctrl_ops,
    V4L2_CID_AUTO_N_PRESET_WHITE_BALANCE,
    /* max= */ 3, /* mask= */ 0, /* def= */ 0, wb_menu);
```

### 20.3 控件类型系统

```
v4l2_ctrl_type 枚举：

INTEGER        : 32 位整数，有 min/max/step
INTEGER64      : 64 位整数
BOOLEAN        : 布尔值（0/1）
MENU           : 枚举菜单（整数索引）
INTEGER_MENU   : 整数值菜单（不是索引而是实际值）
BITMASK        : 位掩码（只能置位，不能清除保留位）
STRING         : 可变长字符串
U8             : uint8 数组（如 3A 统计数据）
U16            : uint16 数组
U32            : uint32 数组
AREA           : v4l2_area 结构（宽×高）
HDR_10_CLL_INFO     : HDR 内容亮度级别
HDR_10_MASTERING_DISPLAY : HDR 主控显示信息
H264_SPS/PPS/...    : H.264 编解码参数（无状态 codec 用）
HEVC_SPS/PPS/...    : HEVC 编解码参数
VP8/VP9 相关类型    : VP8/VP9 编解码参数
```

### 20.4 v4l2_ctrl_new_std 调用链

```
v4l2_ctrl_new_std(hdl, ops, id, min, max, step, def)
    |
    |-- v4l2_ctrl_new(hdl, ops, id, NULL, type, min, max, step, def,
    |                  0, NULL, NULL, ptr)
    |       |
    |       |-- kzalloc(sizeof(v4l2_ctrl) + elems * elem_size)
    |       |-- 设置 ctrl 各字段
    |       |-- handler_new_ref(hdl, ctrl)
    |       |       |-- kzalloc(v4l2_ctrl_ref)
    |       |       |-- 插入 hdl->ctrl_refs 链表（按 id 排序）
    |       |       |-- 插入 hdl->buckets 哈希桶
    |       |
    |       +-- return ctrl
    |
    +-- return ctrl  （或在 hdl->error 置位后返回 NULL）
```

### 20.5 控件继承（v4l2_ctrl_add_handler）

```c
// include/media/v4l2-ctrls.h: 797-813
int v4l2_ctrl_add_handler(struct v4l2_ctrl_handler *hdl,
                           struct v4l2_ctrl_handler *add,
                           bool (*filter)(const struct v4l2_ctrl *ctrl),
                           bool from_other_dev);
```

**继承示例**：

```
video_device 的 ctrl_handler 通过 add_handler 引用 sensor_subdev 的控件:

sensor_hdl:
  CID_EXPOSURE (v4l2_ctrl)  <--- 实际 ctrl 对象在 sensor_hdl 中
  CID_GAIN     (v4l2_ctrl)

video_hdl (add_handler 后):
  CID_EXPOSURE (v4l2_ctrl_ref) --> 指向 sensor_hdl 中的 ctrl
  CID_GAIN     (v4l2_ctrl_ref) --> 指向 sensor_hdl 中的 ctrl
  CID_BRIGHTNESS (v4l2_ctrl)   --> 视频节点自有控件

用户通过 /dev/video0 设置 CID_EXPOSURE:
  -> video_hdl 找到 ref -> 找到 sensor_hdl 的 ctrl
  -> 加 sensor_hdl->lock
  -> 调用 sensor_ctrl_ops->s_ctrl()
```

### 20.6 无状态编解码器控件

无状态编解码器（Stateless Codec）通过复合类型控件传递编解码参数。以 H.264 解码为例：

```
每帧解码（通过 Request API）：

1. VIDIOC_S_EXT_CTRLS + request_fd:
   V4L2_CID_STATELESS_H264_SPS         : SPS NAL 参数
   V4L2_CID_STATELESS_H264_PPS         : PPS NAL 参数
   V4L2_CID_STATELESS_H264_SCALING_MATRIX : 量化矩阵
   V4L2_CID_STATELESS_H264_SLICE_PARAMS   : slice 头参数
   V4L2_CID_STATELESS_H264_DECODE_PARAMS  : 帧解码参数（参考帧列表等）

2. VIDIOC_QBUF (OUTPUT) + request_fd:
   绑定包含当前 slice NALU 数据的 buffer

3. VIDIOC_QBUF (CAPTURE) + request_fd:
   绑定接收解码后 YUV 数据的 buffer

4. MEDIA_REQUEST_IOC_QUEUE:
   原子提交以上所有参数，驱动一次性拿到所有信息开始解码
```

---

## 21. videobuf2 内存模式深度对比

### 21.1 MMAP 模式内部机制

**mmap cookie 分配**（`__setup_offsets()`，`videobuf2-core.c`）：

```
每个 plane 的 mmap cookie 计算：
  planes[plane].m.offset = (buffer_index * max_planes + plane_index) << PAGE_SHIFT

cookie >> PAGE_SHIFT 作为 vma->vm_pgoff 的值传入 mmap()
vb2_mmap() 通过 pgoff 反向计算出 buffer 和 plane 索引
```

**MMAP 模式时序**：

```
vb2_mmap(q, vma):
    pgoff = vma->vm_pgoff
    buffer = pgoff / max_planes  // 注：简化，实际使用位移
    plane  = pgoff % max_planes

    // 找到对应 vb2_buffer
    vb = q->bufs[buffer]

    // 调用分配器的 mmap
    vb->mem_ops->mmap(vb->planes[plane].mem_priv, vma)
        |
        // dma-contig 实现：
        vb2_dc_mmap():
            dma_mmap_attrs(buf->dev, vma, buf->cookie,
                           buf->dma_addr, buf->size, buf->attrs)
```

### 21.2 USERPTR 模式分析

USERPTR 模式允许用户空间分配内存，由内核完成 DMA 映射。适用于想要控制内存对齐或来源的场景：

```
用户分配（示例）：
  posix_memalign(&addr, PAGE_SIZE, size)  // 页对齐的用户空间内存

QBUF 时内核处理：
  vb2_get_userptr(vb, dev, vaddr, size):
      1. get_user_pages_unlocked()  // 锁定用户空间页面（防止被换出）
      2. sg_alloc_table_from_pages()  // 建立 scatter-gather 表
      3. dma_map_sgtable()           // 建立 DMA 映射
      -> 返回 vb2_userptr_buf（含 frame_vector、sg_table 等）

DQBUF 时：
  vb2_put_userptr():
      dma_unmap_sgtable()
      unpin_user_pages()   // 释放页面锁定
```

**USERPTR 的局限**：
- 需要内存是可 DMA 访问的（在 DMA zone 中）
- 无法保证物理连续（除非使用 CMA/HugePage）
- 每次 QBUF/DQBUF 都要做 DMA map/unmap，性能开销大

### 21.3 DMABUF 模式深度

DMABUF 是零拷贝跨子系统共享的标准方案：

```
+------------------+         +------------------+
|  Camera (V4L2)   |         |  GPU/Display     |
|   vb2_queue      |         |  (DRM/KMS)       |
|                  |  共享   |                  |
|  dma_buf * ------+-------> |  gem_obj         |
|  （导出者）       |         |  （导入者）      |
+------------------+         +------------------+
         |                           |
         |   IOMMU 映射              | IOMMU 映射
         v                           v
+----------------------------------------------+
|               系统总线（IOMMU/SMMU）         |
+----------------------------------------------+
         |                           |
         v                           v
  Camera DMA                    GPU/Display DMA
  （同一块物理内存，各自映射）
```

**dma_buf_ops 实现**（V4L2 dma-contig 实现为导出者）：

```c
static const struct dma_buf_ops vb2_dc_dmabuf_ops = {
    .attach         = vb2_dc_dmabuf_ops_attach,   // 导入者 attach
    .detach         = vb2_dc_dmabuf_ops_detach,
    .map_dma_buf    = vb2_dc_dmabuf_ops_map,       // 获取 sg_table
    .unmap_dma_buf  = vb2_dc_dmabuf_ops_unmap,
    .vmap           = vb2_dc_dmabuf_ops_vmap,      // CPU 访问
    .mmap           = vb2_dc_dmabuf_ops_mmap,      // 用户空间 mmap
    .release        = vb2_dc_dmabuf_ops_release,   // 引用计数归零时释放
};
```

### 21.4 CREATE_BUFS：动态扩充缓冲区

除 `REQBUFS` 外，V4L2 还支持 `VIDIOC_CREATE_BUFS`，允许在已有缓冲区基础上动态添加不同大小的缓冲区：

```
首次分配:
  REQBUFS({count=4, memory=MMAP}) -> 分配 buf 0-3
  queue->max_num_buffers = 4

追加分配:
  CREATE_BUFS({count=2, format={width=1280, height=720, ...}})
  -> 分配 buf 4-5（大小可与 buf 0-3 不同）
  -> 用于动态分辨率切换或多格式同时捕获

释放:
  REQBUFS({count=0}) -> 释放所有缓冲区
```

---

## 22. 用户空间工具与接口对接

### 22.1 v4l-utils 工具集

v4l-utils 是 V4L2 的官方用户空间工具集，包含：

| 工具 | 功能 |
|---|---|
| `v4l2-ctl` | 查询/设置设备格式、控制值、缓冲区 |
| `media-ctl` | 配置 Media Controller 拓扑、link、pad 格式 |
| `v4l2-compliance` | 驱动合规性测试 |
| `yavta` | 视频捕获/输出测试工具 |
| `libv4l2` | 用户空间 V4L2 辅助库（格式转换）|

**media-ctl 典型操作**：

```bash
# 枚举媒体图拓扑
media-ctl -d /dev/media0 -p

# 配置 link（启用传感器 -> CSI 的 link）
media-ctl -d /dev/media0 -l '"imx258 4-001a":0 -> "rkcsi2":0 [1]'

# 配置传感器 pad 格式
media-ctl -d /dev/media0 -V '"imx258 4-001a":0 [fmt:SRGGB10_1X10/4032x3024]'
media-ctl -d /dev/media0 -V '"rkcsi2":1 [fmt:SRGGB10_1X10/4032x3024]'
```

**v4l2-ctl 典型操作**：

```bash
# 查询设备能力
v4l2-ctl -d /dev/video0 --all

# 设置捕获格式
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12

# 分配并捕获帧（MMAP 模式）
v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=10 --stream-to=frame.raw

# 设置控制值
v4l2-ctl -d /dev/video0 --set-ctrl=brightness=50

# 通过 Request API 捕获（编解码器）
v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=1 --stream-request
```

### 22.2 libv4l2：格式转换库

libv4l2 提供了一个透明的格式转换层，应用程序可以不关心摄像头输出的原始格式：

```
应用程序 (RGB/YUV)
      |
      v
libv4l2 (v4l2_open/v4l2_read/v4l2_mmap)
      |-- 拦截 ioctl，虚拟支持 RGB24/YUV420 等格式
      |-- 实际驱动可能只支持 YUYV/MJPEG/NV12 等
      |-- 通过 libv4lconvert 在用户空间做格式转换
      v
/dev/video0 (实际驱动)
```

### 22.3 FFmpeg 对接 V4L2

FFmpeg 通过两个关键接口使用 V4L2：

#### V4L2 采集（video4linux2 demuxer）

```bash
# 捕获 V4L2 设备到文件
ffmpeg -f video4linux2 -input_format mjpeg -video_size 1920x1080 \
       -framerate 30 -i /dev/video0 output.mp4

# 使用 MMAP 缓冲区模式
ffmpeg -f v4l2 -memory mmap -i /dev/video0 output.avi
```

**FFmpeg v4l2 实现关键路径**（`libavdevice/v4l2.c`）：

```
v4l2_open_video():
    open("/dev/video0", O_RDWR)
    ioctl(VIDIOC_QUERYCAP)           // 检查设备能力
    ioctl(VIDIOC_S_FMT)             // 设置格式
    ioctl(VIDIOC_REQBUFS, MMAP, 4)  // 分配 4 个 MMAP buffer
    for each buffer: mmap()
    for each buffer: ioctl(VIDIOC_QBUF)
    ioctl(VIDIOC_STREAMON)

v4l2_read_packet():
    poll(fd, POLLIN, timeout)
    ioctl(VIDIOC_DQBUF, &buf)
    copy/reference buffer data -> AVPacket
    ioctl(VIDIOC_QBUF, &buf)        // 归还 buffer
```

#### V4L2 硬件编解码（V4L2 M2M）

FFmpeg 通过 `v4l2_m2m` 编解码器使用内核 M2M 框架：

```bash
# 使用 V4L2 M2M 硬件解码
ffmpeg -vcodec h264_v4l2m2m -i input.mp4 output.yuv

# 使用 V4L2 M2M 硬件编码
ffmpeg -i input.yuv -vcodec h264_v4l2m2m -b:v 4M output.mp4
```

**M2M 编解码器 FFmpeg 内部流程**：

```
AVCodecContext + v4l2_m2m_context
    |
    v
OUTPUT queue (输入压缩数据/原始帧):
    v4l2_m2m_codec_send_frame()
        -> VIDIOC_QBUF (OUTPUT queue)
        -> 若是首帧，先 VIDIOC_STREAMON

CAPTURE queue (输出解码帧/编码数据):
    v4l2_m2m_codec_receive_packet()
        -> poll() 等待 CAPTURE queue
        -> VIDIOC_DQBUF (CAPTURE queue)
        -> 将数据填入 AVPacket/AVFrame
        -> VIDIOC_QBUF 归还 CAPTURE buffer
```

### 22.4 GStreamer V4L2 插件

GStreamer 提供了 `v4l2src`、`v4l2sink`、`v4l2videoenc`、`v4l2videodec` 等元素：

```bash
# V4L2 捕获 pipeline
gst-launch-1.0 v4l2src device=/dev/video0 ! \
    video/x-raw,format=NV12,width=1920,height=1080 ! \
    v4l2h264enc ! h264parse ! mp4mux ! filesink location=out.mp4

# 使用 DMABUF 零拷贝显示
gst-launch-1.0 v4l2src device=/dev/video0 io-mode=dmabuf ! \
    video/x-raw,format=NV12 ! \
    glimagesink

# V4L2 M2M 解码
gst-launch-1.0 filesrc location=input.h264 ! h264parse ! \
    v4l2h264dec ! v4l2sink
```

**GStreamer v4l2src 内部实现要点**：

```
io-mode 参数：
  mmap(默认): 内核分配 + mmap 到用户空间
  userptr:    GStreamer 分配内存，传给内核
  dmabuf:     导出 dma_buf fd，上游元素使用 DMABUF 接收
  dmabuf-import: 接收上游 DMABUF，导入给 V4L2

DMABUF 零拷贝链路：
  v4l2src (dmabuf-export) -> glimagesink
      V4L2 buffer -> EXPBUF -> dma_buf_fd -> EGL image -> OpenGL texture
      全程无 CPU 拷贝
```

### 22.5 用户空间 ioctl 速查

**常用 V4L2 ioctl 与功能**：

| ioctl | 功能 | 相关 vb2 API |
|---|---|---|
| `VIDIOC_QUERYCAP` | 查询设备能力 | - |
| `VIDIOC_ENUM_FMT` | 枚举支持的像素格式 | - |
| `VIDIOC_G_FMT` | 获取当前格式 | - |
| `VIDIOC_S_FMT` | 设置格式 | - |
| `VIDIOC_REQBUFS` | 请求分配缓冲区 | `vb2_ioctl_reqbufs` |
| `VIDIOC_QUERYBUF` | 查询缓冲区信息 | `vb2_ioctl_querybuf` |
| `VIDIOC_QBUF` | 入队缓冲区 | `vb2_ioctl_qbuf` |
| `VIDIOC_DQBUF` | 出队完成的缓冲区 | `vb2_ioctl_dqbuf` |
| `VIDIOC_EXPBUF` | 导出 DMABUF fd | `vb2_ioctl_expbuf` |
| `VIDIOC_STREAMON` | 启动流 | `vb2_ioctl_streamon` |
| `VIDIOC_STREAMOFF` | 停止流 | `vb2_ioctl_streamoff` |
| `VIDIOC_CREATE_BUFS` | 追加分配缓冲区 | `vb2_ioctl_create_bufs` |
| `VIDIOC_PREPARE_BUF` | 预准备缓冲区 | `vb2_ioctl_prepare_buf` |
| `VIDIOC_G_CTRL` | 获取控制值 | - |
| `VIDIOC_S_CTRL` | 设置控制值 | - |
| `VIDIOC_G_EXT_CTRLS` | 批量获取扩展控制 | - |
| `VIDIOC_S_EXT_CTRLS` | 批量设置扩展控制 | - |
| `VIDIOC_SUBSCRIBE_EVENT` | 订阅事件 | `v4l2_event_subscribe` |
| `VIDIOC_DQEVENT` | 取出事件 | `v4l2_event_dequeue` |
| `VIDIOC_SUBDEV_S_FMT` | 设置子设备 pad 格式 | - |
| `VIDIOC_SUBDEV_S_SELECTION` | 设置子设备裁剪/合成 | - |
| `MEDIA_IOC_ENUM_ENTITIES` | 枚举 Media 实体 | - |
| `MEDIA_IOC_ENUM_LINKS` | 枚举 Media 链路 | - |
| `MEDIA_IOC_SETUP_LINK` | 配置 link 启用/禁用 | - |
| `MEDIA_IOC_REQUEST_ALLOC` | 分配 Request | - |
| `MEDIA_REQUEST_IOC_QUEUE` | 提交 Request | - |
| `MEDIA_REQUEST_IOC_REINIT` | 重置 Request | - |

---

## 附录：关键源码文件与行号索引

| 数据结构/函数 | 文件路径 | 行号 |
|---|---|---|
| `struct v4l2_device` | `include/media/v4l2-device.h` | 45 |
| `struct video_device` | `include/media/v4l2-dev.h` | 264 |
| `struct v4l2_file_operations` | `include/media/v4l2-dev.h` | 201 |
| `struct v4l2_subdev` | `include/media/v4l2-subdev.h` | 1050 |
| `struct v4l2_subdev_ops` | `include/media/v4l2-subdev.h` | 902 |
| `struct v4l2_subdev_pad_ops` | `include/media/v4l2-subdev.h` | 827 |
| `struct v4l2_subdev_video_ops` | `include/media/v4l2-subdev.h` | 481 |
| `struct v4l2_subdev_core_ops` | `include/media/v4l2-subdev.h` | 196 |
| `struct v4l2_subdev_state` | `include/media/v4l2-subdev.h` | 727 |
| `struct v4l2_mbus_frame_desc_entry` | `include/media/v4l2-subdev.h` | 358 |
| `struct v4l2_mbus_frame_desc` | `include/media/v4l2-subdev.h` | 398 |
| `struct v4l2_mbus_frame_desc_entry_csi2` | `include/media/v4l2-subdev.h` | 326 |
| `enum vb2_memory` | `include/media/videobuf2-core.h` | 40 |
| `enum vb2_buffer_state` | `include/media/videobuf2-core.h` | 226 |
| `struct vb2_buffer` | `include/media/videobuf2-core.h` | 252 |
| `struct vb2_plane` | `include/media/videobuf2-core.h` | 180 |
| `struct vb2_queue` | `include/media/videobuf2-core.h` | 601 |
| `struct vb2_ops` | `include/media/videobuf2-core.h` | 427 |
| `struct vb2_mem_ops` | `include/media/videobuf2-core.h` | 118 |
| `vb2_buffer_done()` | `include/media/videobuf2-core.h` | 736 |
| `vb2_core_streamon()` | `include/media/videobuf2-core.h` | 940 |
| `vb2_core_expbuf()` | `include/media/videobuf2-core.h` | 976 |
| `struct vb2_v4l2_buffer` | `include/media/videobuf2-v4l2.h` | 44 |
| `struct media_device` | `include/media/media-device.h` | 149 |
| `struct media_device_ops` | `include/media/media-device.h` | 67 |
| `struct media_gobj` | `include/media/media-entity.h` | 59 |
| `struct media_pad` | `include/media/media-entity.h` | 236 |
| `struct media_link` | `include/media/media-entity.h` | 176 |
| `struct media_pipeline` | `include/media/media-entity.h` | 108 |
| `struct media_request` | `include/media/media-request.h` | 65 |
| `enum media_request_state` | `include/media/media-request.h` | 37 |
| `struct media_request_object` | `include/media/media-request.h` | 306 |
| `struct v4l2_ctrl` | `include/media/v4l2-ctrls.h` | 269 |
| `struct v4l2_ctrl_ops` | `include/media/v4l2-ctrls.h` | 124 |
| `v4l2_ctrl_new_std()` | `include/media/v4l2-ctrls.h` | 681 |
| `v4l2_ctrl_add_handler()` | `include/media/v4l2-ctrls.h` | 797 |
| `struct v4l2_m2m_ops` | `include/media/v4l2-mem2mem.h` | 42 |
| `struct v4l2_m2m_ctx` | `include/media/v4l2-mem2mem.h` | 105 |
| `struct v4l2_m2m_queue_ctx` | `include/media/v4l2-mem2mem.h` | 65 |
| `struct v4l2_fwnode_endpoint` | `include/media/v4l2-fwnode.h` | 42 |
| `struct v4l2_mbus_config_mipi_csi2` | `include/media/v4l2-mediabus.h` | 105 |
| `enum v4l2_mbus_type` | `include/media/v4l2-mediabus.h` | 157 |
| `struct v4l2_async_notifier` | `include/media/v4l2-async.h` | 118 |
| `struct v4l2_async_connection` | `include/media/v4l2-async.h` | 79 |
| `struct v4l2_fh` | `include/media/v4l2-fh.h` | 42 |
| `VIDEO_NUM_DEVICES` | `drivers/media/v4l2-core/v4l2-dev.c` | 34 |
| `video_devices[]` | `drivers/media/v4l2-core/v4l2-dev.c` | 101 |
| `v4l2_fops` | `drivers/media/v4l2-core/v4l2-dev.c` | 484 |
| `v4l2_open()` | `drivers/media/v4l2-core/v4l2-dev.c` | 411 |
| `v4l2_release()` | `drivers/media/v4l2-core/v4l2-dev.c` | 455 |
| `__video_register_device()` | `drivers/media/v4l2-core/v4l2-dev.c` | 910 |
| `struct v4l2_m2m_dev` | `drivers/media/v4l2-core/v4l2-mem2mem.c` | 95 |
| `v4l2_m2m_try_run()` | `drivers/media/v4l2-core/v4l2-mem2mem.c` | 252 |
| `__v4l2_m2m_try_queue()` | `drivers/media/v4l2-core/v4l2-mem2mem.c` | 293 |
| `__vb2_queue_alloc()` | `drivers/media/common/videobuf2/videobuf2-core.c` | 465 |
| `init_buffer_cache_hints()` | `drivers/media/common/videobuf2/videobuf2-core.c` | 408 |
| `vb2_queue_add_buffer()` | `drivers/media/common/videobuf2/videobuf2-core.c` | 435 |
| `struct vb2_dc_buf` | `drivers/media/common/videobuf2/videobuf2-dma-contig.c` | 26 |
| `vb2_dma_contig_memops` | `drivers/media/common/videobuf2/videobuf2-dma-contig.c` | 808 |
| `mc-device.c` | `drivers/media/mc/mc-device.c` | 全文 |
| `mc-entity.c` | `drivers/media/mc/mc-entity.c` | 全文 |
| `mc-request.c` | `drivers/media/mc/mc-request.c` | 全文 |

---

*由 Claude Code 分析生成*

# Linux 内核 Input 输入子系统深度分析

> 基于 Linux 内核源码 (master 分支，commit 8a30aeb0d)
> 主要参考文件：
> - `drivers/input/input.c` — input core
> - `include/linux/input.h` — 核心数据结构
> - `drivers/input/evdev.c` — evdev handler
> - `drivers/hid/hid-core.c` — HID core
> - `drivers/input/keyboard/atkbd.c` — 键盘驱动
> - `include/uapi/linux/input.h` — 用户空间接口
> - `include/linux/input/mt.h` — 多点触控
> - `include/linux/hid.h` — HID 数据结构
> - `include/uapi/linux/input-event-codes.h` — 事件码定义
> - `drivers/input/ff-core.c` — 力反馈
> - `drivers/input/misc/uinput.c` — 用户空间输入注入
> - `drivers/input/mouse/psmouse-base.c` — PS/2 鼠标驱动
> - `drivers/input/mouse/trackpoint.c` — IBM TrackPoint 驱动
> - `drivers/input/input-mt.c` — MT 多点触控库
> - `drivers/input/ff-memless.c` — 无内存力反馈

---

## 目录

1. [子系统总体架构](#1-子系统总体架构)
2. [input_dev 核心结构体](#2-input_dev-核心结构体)
3. [事件类型与能力位图](#3-事件类型与能力位图)
4. [input_handler 与 input_handle](#4-input_handler-与-input_handle)
5. [input core 事件处理流程](#5-input-core-事件处理流程)
6. [evdev handler：用户空间接口](#6-evdev-handler用户空间接口)
7. [HID 子系统](#7-hid-子系统)
8. [键盘驱动：atkbd](#8-键盘驱动atkbd)
9. [多点触控协议（MT Protocol）](#9-多点触控协议mt-protocol)
10. [Force Feedback 子系统](#10-force-feedback-子系统)
11. [设备热插拔与 udev 联动](#11-设备热插拔与-udev-联动)
12. [调试接口与观测手段](#12-调试接口与观测手段)
13. [关键路径性能与锁机制](#13-关键路径性能与锁机制)
14. [鼠标与指点杆驱动深度分析](#14-鼠标与指点杆驱动深度分析)
15. [uinput：用户空间输入注入](#15-uinput用户空间输入注入)
16. [输入设备轮询框架](#16-输入设备轮询框架)
17. [GPIO 按键驱动框架](#17-gpio-按键驱动框架)
18. [设备属性（INPUT_PROP）机制](#18-设备属性input_prop机制)
19. [MT 多点触控库深度分析](#19-mt-多点触控库深度分析)
20. [Force Feedback 无内存设备支持](#20-force-feedback-无内存设备支持)
21. [libinput 与内核的交互](#21-libinput-与内核的交互)
22. [总结](#22-总结)

---

## 1. 子系统总体架构

### 1.1 三层架构概览

Linux Input 子系统采用经典的三层分层设计，将硬件差异、事件归一化、用户空间接口三个关切点彻底解耦：

```
用户空间
+-----------------------------------------------------------+
|  应用程序 (X11/Wayland/libinput/SDL/游戏引擎)             |
|  read("/dev/input/eventN")  ioctl(EVIOCGBIT)              |
+-----------------------------------------------------------+
            ^                          |
            | struct input_event       | EVIOCGRAB / EVIOCSFF
            v                          v
+-----------------------------------------------------------+
|                  Handler 层 (第三层)                       |
|   evdev       joydev      mousedev    kbd      leds       |
|  /dev/input/  /dev/input/ /dev/input/ (tty)  (LED)       |
|  event[N]     js[N]       mouse[N]                        |
+-----------------------------------------------------------+
            ^
            | input_value 批量事件
            | (handle_events callback)
            v
+-----------------------------------------------------------+
|                  Input Core (第二层)                       |
|   drivers/input/input.c                                   |
|                                                           |
|   input_dev_list <--> input_handler_list                  |
|        |                    |                             |
|   input_dev          input_handler                        |
|        |____________________________|                     |
|                  input_handle                             |
|                                                           |
|   input_event() -> input_handle_event()                   |
|                 -> input_get_disposition()                |
|                 -> input_event_dispose()                  |
|                 -> input_pass_values()                    |
+-----------------------------------------------------------+
            ^
            | input_event(dev, type, code, value)
            |
+-----------------------------------------------------------+
|                  Driver 层 (第一层)                        |
|                                                           |
|   HID 驱动          serio 驱动     I2C/SPI 驱动           |
|   hid-core.c        atkbd.c        elants_i2c.c          |
|        |                |                |               |
|   USB transport    PS/2 (i8042)    平台总线               |
|   BT transport     serio_port                            |
|   I2C-HID                                               |
+-----------------------------------------------------------+
            ^
            | 硬件中断 / USB 中断 / I2C 中断
            v
+-----------------------------------------------------------+
|                  硬件层                                    |
|   USB HID 设备  PS/2 键盘鼠标  触摸屏控制器  游戏手柄      |
+-----------------------------------------------------------+
```

### 1.2 核心全局数据结构

Input core 在 `drivers/input/input.c` 第 41-50 行维护两个全局链表和一把互斥锁：

```c
// drivers/input/input.c:41-50
static LIST_HEAD(input_dev_list);       // 所有已注册 input_dev
static LIST_HEAD(input_handler_list);   // 所有已注册 input_handler

// 保护两个链表的全局锁
static DEFINE_MUTEX(input_mutex);
```

- `input_dev_list`：每当驱动调用 `input_register_device()` 时，设备节点被加入此链表。
- `input_handler_list`：每当 handler（如 evdev）调用 `input_register_handler()` 时，handler 节点被加入此链表。
- 两个链表的所有写操作都受 `input_mutex` 保护，确保注册/注销互斥。

---

## 2. input_dev 核心结构体

`struct input_dev` 定义于 `include/linux/input.h` 第 137-212 行，是整个子系统的核心抽象，代表一个输入设备：

```c
// include/linux/input.h:137-212
struct input_dev {
    const char *name;    // 设备名，如 "AT Translated Set 2 keyboard"
    const char *phys;    // 物理路径，如 "isa0060/serio0/input0"
    const char *uniq;    // 唯一标识符（序列号，可选）
    struct input_id id;  // 总线类型、vendor、product、version

    // --- 能力位图（Capability Bitmaps） ---
    unsigned long propbit[BITS_TO_LONGS(INPUT_PROP_CNT)]; // 设备属性
    unsigned long evbit[BITS_TO_LONGS(EV_CNT)];           // 支持的事件类型
    unsigned long keybit[BITS_TO_LONGS(KEY_CNT)];         // 支持的按键
    unsigned long relbit[BITS_TO_LONGS(REL_CNT)];         // 相对轴
    unsigned long absbit[BITS_TO_LONGS(ABS_CNT)];         // 绝对轴
    unsigned long mscbit[BITS_TO_LONGS(MSC_CNT)];         // 杂项事件
    unsigned long ledbit[BITS_TO_LONGS(LED_CNT)];         // LED
    unsigned long sndbit[BITS_TO_LONGS(SND_CNT)];         // 声音
    unsigned long ffbit[BITS_TO_LONGS(FF_CNT)];           // 力反馈效果
    unsigned long swbit[BITS_TO_LONGS(SW_CNT)];           // 开关

    unsigned int hint_events_per_packet; // 每帧平均事件数（帮助 handler 分配缓冲区）

    // --- 按键映射 ---
    unsigned int keycodemax;   // keycode 表的大小
    unsigned int keycodesize;  // keycode 表中每个元素的字节数（1/2/4）
    void *keycode;             // scancode -> keycode 映射表

    // 可选的 keycode 操作钩子
    int (*setkeycode)(struct input_dev *dev,
                      const struct input_keymap_entry *ke,
                      unsigned int *old_keycode);
    int (*getkeycode)(struct input_dev *dev,
                      struct input_keymap_entry *ke);

    struct ff_device *ff;           // 力反馈设备（若支持）
    struct input_dev_poller *poller; // 轮询模式支持

    // --- 自动重复 ---
    unsigned int repeat_key;        // 正在重复的按键码
    struct timer_list timer;        // 自动重复定时器
    int rep[REP_CNT];               // REP_DELAY / REP_PERIOD（毫秒）

    // --- 多点触控 ---
    struct input_mt *mt;            // MT 状态机

    // --- 绝对轴信息 ---
    struct input_absinfo *absinfo;  // 每个绝对轴的 min/max/fuzz/flat/res

    // --- 当前状态快照 ---
    unsigned long key[BITS_TO_LONGS(KEY_CNT)]; // 已按下的键
    unsigned long led[BITS_TO_LONGS(LED_CNT)]; // LED 状态
    unsigned long snd[BITS_TO_LONGS(SND_CNT)]; // 声音状态
    unsigned long sw[BITS_TO_LONGS(SW_CNT)];   // 开关状态

    // --- 设备生命周期钩子 ---
    int (*open)(struct input_dev *dev);
    void (*close)(struct input_dev *dev);
    int (*flush)(struct input_dev *dev, struct file *file);
    // 用于接收发往设备的事件（EV_LED、EV_SND 等）
    int (*event)(struct input_dev *dev, unsigned int type,
                 unsigned int code, int value);

    struct input_handle __rcu *grab; // 当前独占设备的 handle（EVIOCGRAB）

    // --- 同步原语 ---
    spinlock_t event_lock; // 中断上下文事件处理时持有
    struct mutex mutex;    // 序列化 open/close/flush

    unsigned int users;    // 引用计数（打开该设备的 handle 数）
    bool going_away;       // 正在注销

    struct device dev;     // 嵌入到设备模型中

    struct list_head h_list; // 关联的 input_handle 链表
    struct list_head node;   // 挂在 input_dev_list 上

    // --- 事件批处理缓冲区 ---
    unsigned int num_vals;  // 当前帧中已累积的事件数
    unsigned int max_vals;  // 帧缓冲区容量
    struct input_value *vals; // 帧缓冲区

    bool devres_managed;    // 由 devres 管理的设备
    ktime_t timestamp[INPUT_CLK_MAX]; // 驱动设置的时间戳
    bool inhibited;         // 设备被抑制时忽略所有事件
};
```

**关键设计要点**：

1. **能力位图**：每个事件类型拥有独立的位图（`keybit`、`relbit`、`absbit` 等），驱动通过 `set_bit()` 声明支持的功能，handler 通过 `EVIOCGBIT` ioctl 查询。
2. **状态快照**：`key[]`、`led[]`、`sw[]` 数组维护设备当前状态，使得新打开设备的 handler 可以通过 ioctl 同步当前状态，避免"状态盲区"。
3. **帧缓冲区**：`vals[]` 数组积累一帧内的所有事件，直到 `EV_SYN/SYN_REPORT` 才批量派发，减少锁争用和上下文切换。
4. **双向链接**：`h_list` 链接所有关联的 handle，允许一个设备同时被多个 handler（evdev、kbd、mousedev 等）处理。

---

## 3. 事件类型与能力位图

### 3.1 事件类型（EV_*）

事件类型定义于 `include/uapi/linux/input-event-codes.h` 第 39-52 行：

```c
// include/uapi/linux/input-event-codes.h:39-52
#define EV_SYN          0x00  // 同步事件（帧边界标志）
#define EV_KEY          0x01  // 按键/按钮事件
#define EV_REL          0x02  // 相对轴（鼠标移动、滚轮）
#define EV_ABS          0x03  // 绝对轴（触摸坐标、游戏手柄摇杆）
#define EV_MSC          0x04  // 杂项（原始扫描码 MSC_SCAN、MSC_RAW）
#define EV_SW           0x05  // 开关（笔记本盖子、耳机插拔）
#define EV_LED          0x11  // LED 灯（NumLock、CapsLock、ScrollLock）
#define EV_SND          0x12  // 声音（蜂鸣器）
#define EV_REP          0x14  // 自动重复参数（delay/period）
#define EV_FF           0x15  // 力反馈效果上传/播放
#define EV_PWR          0x16  // 电源管理
#define EV_FF_STATUS    0x17  // 力反馈状态反馈
#define EV_MAX          0x1f
#define EV_CNT          (EV_MAX+1)
```

### 3.2 同步事件（EV_SYN）

```c
// include/uapi/linux/input-event-codes.h:58-63
#define SYN_REPORT      0  // 一帧事件结束，handler 应处理前面的所有事件
#define SYN_CONFIG      1  // 配置变更
#define SYN_MT_REPORT   2  // MT 协议 A 型：一个触点数据结束
#define SYN_DROPPED     3  // 事件丢失（缓冲区溢出时由内核生成）
```

`SYN_REPORT` 是事件帧的同步标志，功能类似于数据库的 commit。驱动每调用一次 `input_sync(dev)`（即 `input_event(dev, EV_SYN, SYN_REPORT, 0)`），input core 就将累积的 `vals[]` 批量传递给所有 handler。

### 3.3 EV_KEY：按键事件

按键值语义：
- `value = 1`：按下（key press）
- `value = 0`：释放（key release）
- `value = 2`：自动重复（auto-repeat）

`atkbd_set2_keycode[]` 数组（`drivers/input/keyboard/atkbd.c` 第 78-107 行）将 PS/2 Set 2 扫描码映射到 Linux 按键码，大小为 512 个条目（`ATKBD_KEYMAP_SIZE`）。

### 3.4 EV_ABS：绝对轴与 input_absinfo

```c
// include/uapi/linux/input.h:93-100
struct input_absinfo {
    __s32 value;      // 最近上报的值
    __s32 minimum;    // 轴最小值
    __s32 maximum;    // 轴最大值
    __s32 fuzz;       // 噪声过滤阈值（见 input_defuzz_abs_event）
    __s32 flat;       // 死区（joydev 用此过滤轴中心抖动）
    __s32 resolution; // 分辨率（units/mm 或 units/g）
};
```

`input_defuzz_abs_event()` 函数（`drivers/input/input.c` 第 71-85 行）实现三段式滤波：
- 在 fuzz/2 范围内：保持旧值（丢弃噪声）
- 在 fuzz 范围内：3:1 加权平均 `(old*3+new)/4`
- 在 fuzz*2 范围内：1:1 均值 `(old+new)/2`
- 超出 fuzz*2：直接使用新值

### 3.5 设备能力声明 API

驱动通过以下 API 声明能力，内部通过 `set_bit()` 操作对应位图：

```c
// include/linux/input.h:472 (声明单个能力)
void input_set_capability(struct input_dev *dev, unsigned int type, unsigned int code);

// include/linux/input.h:490-491 (声明绝对轴参数)
void input_set_abs_params(struct input_dev *dev, unsigned int axis,
                          int min, int max, int fuzz, int flat);

// drivers/input/input.c:455-473
void input_set_abs_params(struct input_dev *dev, unsigned int axis,
                          int min, int max, int fuzz, int flat)
{
    __set_bit(EV_ABS, dev->evbit);
    __set_bit(axis, dev->absbit);
    input_alloc_absinfo(dev);
    absinfo = &dev->absinfo[axis];
    absinfo->minimum = min;
    absinfo->maximum = max;
    absinfo->fuzz = fuzz;
    absinfo->flat = flat;
}
```

---

## 4. input_handler 与 input_handle

### 4.1 input_handler：Handler 抽象

`struct input_handler` 定义于 `include/linux/input.h` 第 315-337 行，代表一类事件消费者（evdev、joydev、mousedev、kbd 等）：

```c
// include/linux/input.h:315-337
struct input_handler {
    void *private;  // handler 的私有数据

    // 单事件回调（已弃用，保留兼容）
    void (*event)(struct input_handle *handle,
                  unsigned int type, unsigned int code, int value);

    // 批量事件回调（主路径，返回实际处理的事件数）
    unsigned int (*events)(struct input_handle *handle,
                           struct input_value *vals, unsigned int count);

    // 过滤器回调（在普通 handler 之前执行）
    bool (*filter)(struct input_handle *handle,
                   unsigned int type, unsigned int code, int value);

    // 细粒度设备匹配（在 id_table 匹配之后调用）
    bool (*match)(struct input_handler *handler, struct input_dev *dev);

    // 设备匹配成功时调用，负责创建 input_handle 并注册
    int (*connect)(struct input_handler *handler, struct input_dev *dev,
                   const struct input_device_id *id);

    // 设备断开连接时调用
    void (*disconnect)(struct input_handle *handle);

    // 设备被独占释放后，通知 handler 可以重新接收事件
    void (*start)(struct input_handle *handle);

    bool passive_observer; // 若为 true，不会触发设备 open()
    bool legacy_minors;    // 是否使用旧式固定 minor 分配
    int minor;             // 旧式 minor 起始值
    const char *name;

    const struct input_device_id *id_table; // 支持的设备 ID 表

    struct list_head h_list; // handler 拥有的 handle 链表
    struct list_head node;   // 挂在 input_handler_list 上
};
```

### 4.2 input_handle：设备与 Handler 的连接器

`struct input_handle` 定义于 `include/linux/input.h` 第 356-371 行，是 `input_dev` 和 `input_handler` 之间的连接点，形成 M:N 关系：

```c
// include/linux/input.h:356-371
struct input_handle {
    void *private;  // 指向 handler 的私有实例（如 struct evdev *）

    int open;       // 引用计数（是否应该转发事件）
    const char *name; // 句柄名称（如 "event0"）

    struct input_dev *dev;        // 关联的设备
    struct input_handler *handler; // 关联的 handler

    // 内核根据 handler->events 或 handler->event 选择的事件分发函数
    unsigned int (*handle_events)(struct input_handle *handle,
                                  struct input_value *vals,
                                  unsigned int count);

    struct list_head d_node; // 挂在 input_dev->h_list 上
    struct list_head h_node; // 挂在 input_handler->h_list 上
};
```

**M:N 关系图**：

```
    input_dev A ----d_node----> handle(A,evdev)  --h_node--> evdev_handler
                  \--d_node----> handle(A,kbd)   --h_node--> kbd_handler
                   \-d_node----> handle(A,joydev)--h_node--> joydev_handler

    input_dev B ----d_node----> handle(B,evdev)  --h_node--> evdev_handler (同一 evdev_handler)
```

一个 `input_dev` 可以同时连接多个 handler，而一个 handler 也可以同时服务多个设备。

### 4.3 Handler 注册与设备匹配

当 handler 调用 `input_register_handler()` 时，或设备调用 `input_register_device()` 时，input core 会遍历全局链表进行配对：

```
input_register_handler(handler)
    for each dev in input_dev_list:
        input_attach_handler(dev, handler)

input_attach_handler(dev, handler)          [drivers/input/input.c:985-1000]
    id = input_match_device(handler, dev)
        for each id in handler->id_table:
            input_match_device_id(dev, id)  // 检查 bus/vendor/product/evbit/keybit...
        if match && handler->match(handler, dev):
            return id
    handler->connect(handler, dev, id)      // 创建 handle 并注册
```

`input_match_device_id()` 函数（`drivers/input/input.c` 第 934-967 行）通过 `bitmap_subset()` 检查设备的能力位图是否满足 handler 的要求，这是 handler 与设备自动绑定的核心机制。

### 4.4 过滤器（Filter）

Handler 可以设置 `filter` 回调，成为事件过滤器。过滤器在普通 handler 之前执行（挂在 `h_list` 头部），可以丢弃或修改事件：

```
// drivers/input/input.c:103-110 注释
/*
 * Pass values first through all filters and then, if event has not been
 * filtered out, through all open handles. This order is achieved by placing
 * filters at the head of the list of handles attached to the device, and
 * placing regular handles at the tail of the list.
 */
```

---

## 5. input core 事件处理流程

### 5.1 事件上报入口：input_event()

```c
// drivers/input/input.c:391-398
void input_event(struct input_dev *dev,
                 unsigned int type, unsigned int code, int value)
{
    if (is_event_supported(type, dev->evbit, EV_MAX)) {
        guard(spinlock_irqsave)(&dev->event_lock);
        input_handle_event(dev, type, code, value);
    }
}
EXPORT_SYMBOL(input_event);
```

关键点：
- `is_event_supported()` 检查 `evbit` 位图，不支持的事件类型直接丢弃
- `event_lock` spinlock 以 irqsave 方式持有（中断上下文安全）
- 驱动提供的便捷内联函数（`include/linux/input.h` 第 437-465 行）：`input_report_key()`、`input_report_rel()`、`input_report_abs()` 均最终调用 `input_event()`

### 5.2 事件分类（input_get_disposition）

`input_get_disposition()` 函数（`drivers/input/input.c` 第 208-316 行）决定每个事件的处置方式：

```
事件类型                   处置逻辑
-----------               -------
EV_KEY (keycode 无效)     INPUT_IGNORE_EVENT（不支持的键）
EV_KEY (value=2)          INPUT_PASS_TO_HANDLERS（自动重复，绕过状态更新）
EV_KEY (状态未变)          INPUT_IGNORE_EVENT（去重）
EV_KEY (状态改变)          INPUT_PASS_TO_HANDLERS + 更新 key[] 位图
EV_REL (value=0)          INPUT_IGNORE_EVENT（零位移无意义）
EV_REL (value!=0)         INPUT_PASS_TO_HANDLERS
EV_ABS                    input_handle_abs_event（含 fuzz 滤波）
EV_SW (状态未变)           INPUT_IGNORE_EVENT
EV_MSC                    INPUT_PASS_TO_ALL（同时经过设备和 handler）
EV_LED                    INPUT_PASS_TO_ALL（驱动和 handler 都需要知道）
SYN_REPORT                INPUT_PASS_TO_HANDLERS | INPUT_FLUSH（触发批量派发）
```

处置标志位定义（`drivers/input/input.c` 第 149-154 行）：

```c
#define INPUT_IGNORE_EVENT    0  // 丢弃
#define INPUT_PASS_TO_HANDLERS 1  // 发给 handler
#define INPUT_PASS_TO_DEVICE   2  // 发回给驱动（如 EV_LED）
#define INPUT_SLOT             4  // 需要先插入 ABS_MT_SLOT 事件
#define INPUT_FLUSH            8  // 触发帧派发
#define INPUT_PASS_TO_ALL (INPUT_PASS_TO_HANDLERS | INPUT_PASS_TO_DEVICE)
```

### 5.3 帧批处理与派发

```c
// drivers/input/input.c:318-356
static void input_event_dispose(...)
{
    if ((disposition & INPUT_PASS_TO_DEVICE) && dev->event)
        dev->event(dev, type, code, value);  // 回调驱动（LED/声音等）

    if (disposition & INPUT_PASS_TO_HANDLERS) {
        if (disposition & INPUT_SLOT) {
            // 插入 ABS_MT_SLOT 事件（MT slot 切换时）
            v = &dev->vals[dev->num_vals++];
            v->type = EV_ABS; v->code = ABS_MT_SLOT;
            v->value = dev->mt->slot;
        }
        v = &dev->vals[dev->num_vals++];
        v->type = type; v->code = code; v->value = value;
    }

    if (disposition & INPUT_FLUSH) {
        if (dev->num_vals >= 2)
            input_pass_values(dev, dev->vals, dev->num_vals);
        dev->num_vals = 0;
        dev->timestamp[INPUT_CLK_MONO] = ktime_set(0, 0);
    } else if (dev->num_vals >= dev->max_vals - 2) {
        // 缓冲区即将满时强制刷新（加一个合成 SYN_REPORT）
        dev->vals[dev->num_vals++] = input_value_sync;
        input_pass_values(dev, dev->vals, dev->num_vals);
        dev->num_vals = 0;
    }
}
```

### 5.4 多路分发（input_pass_values）

```c
// drivers/input/input.c:111-147
static void input_pass_values(struct input_dev *dev,
                              struct input_value *vals, unsigned int count)
{
    scoped_guard(rcu) {
        handle = rcu_dereference(dev->grab);
        if (handle) {
            // 独占模式：只派发给 grab handle
            count = handle->handle_events(handle, vals, count);
            break;
        }

        // 普通模式：遍历所有打开的 handle（过滤器在前）
        list_for_each_entry_rcu(handle, &dev->h_list, d_node) {
            if (handle->open) {
                count = handle->handle_events(handle, vals, count);
                if (!count) break;  // 事件被过滤掉了
            }
        }
    }

    // 触发自动重复定时器
    if (test_bit(EV_REP, dev->evbit) && test_bit(EV_KEY, dev->evbit)) {
        for (v = vals; v != vals + count; v++) {
            if (v->type == EV_KEY && v->value != 2) {
                if (v->value) input_start_autorepeat(dev, v->code);
                else          input_stop_autorepeat(dev);
            }
        }
    }
}
```

RCU 保护的读取确保在无锁的快路径中安全遍历 handle 链表，写入（注册/注销 handle）时使用 `synchronize_rcu()` 等待读者退出。

### 5.5 完整事件流时序图

```
驱动中断处理程序
    |
    v
input_report_key(dev, KEY_A, 1)
    |
    v
input_event(dev, EV_KEY, KEY_A, 1)
    acquire event_lock (spinlock_irqsave)
    |
    v
input_handle_event(dev, EV_KEY, KEY_A, 1)
    |
    v
input_get_disposition()
    检查 keybit[KEY_A] -> 支持
    检查 key[KEY_A] -> 0 (未按下)
    设置 key[KEY_A] = 1
    返回 INPUT_PASS_TO_HANDLERS
    |
    v
input_event_dispose()
    vals[num_vals++] = {EV_KEY, KEY_A, 1}
    num_vals < max_vals - 2, 不刷新
    |
    release event_lock
    |
input_sync(dev)   <--- 驱动调用
    |
    v
input_event(dev, EV_SYN, SYN_REPORT, 0)
    acquire event_lock
    |
    v
input_get_disposition() -> INPUT_PASS_TO_HANDLERS | INPUT_FLUSH
    |
    v
input_event_dispose()
    vals[num_vals++] = {EV_SYN, SYN_REPORT, 0}
    INPUT_FLUSH -> input_pass_values(dev, vals, num_vals)
        |
        v
        [RCU read lock]
        handle->handle_events(handle, vals, count)  <- evdev_events()
            for each client in evdev->client_list:
                evdev_pass_values(client, vals, count, ev_time)
                    for each val:
                        __pass_event(client, &event)
                            client->buffer[client->head++] = event
                    wake_up_interruptible_poll(&client->wait, ...)
        [RCU read unlock]
    num_vals = 0
    |
    release event_lock
```

---

## 6. evdev handler：用户空间接口

### 6.1 evdev 总体结构

evdev 是最重要的 handler，为用户空间提供 `/dev/input/eventN` 设备节点。

```c
// drivers/input/evdev.c:10-13
#define EVDEV_MINOR_BASE    64   // minor 号起始值（event0 = minor 64）
#define EVDEV_MINORS        32   // 最多 32 个 legacy evdev 设备
#define EVDEV_MIN_BUFFER_SIZE 64U
#define EVDEV_BUF_PACKETS   8   // 缓冲区大小 = hint_events_per_packet * 8

// drivers/input/evdev.c:28-38
struct evdev {
    int open;                       // 打开计数
    struct input_handle handle;     // 与 input_dev 的连接
    struct evdev_client __rcu *grab; // 当前独占的 client
    struct list_head client_list;   // 所有打开此 evdev 的 client
    spinlock_t client_lock;
    struct mutex mutex;
    struct device dev;
    struct cdev cdev;
    bool exist;
};
```

每个打开 `/dev/input/eventN` 的文件描述符对应一个 `evdev_client`：

```c
// drivers/input/evdev.c:40-54
struct evdev_client {
    unsigned int head;          // 写指针
    unsigned int tail;          // 读指针
    unsigned int packet_head;   // 最新完整帧的写指针位置
    spinlock_t buffer_lock;
    wait_queue_head_t wait;     // 用于 poll/read 阻塞等待
    struct fasync_struct *fasync; // 异步通知（SIGIO）
    struct evdev *evdev;
    struct list_head node;
    enum input_clock_type clk_type; // CLOCK_REALTIME/MONOTONIC/BOOTTIME
    bool revoked;               // 设备被 EVIOCREVOKE
    unsigned long *evmasks[EV_CNT]; // 每客户端事件掩码（EVIOCSMASK）
    unsigned int bufsize;       // 缓冲区大小（2 的幂次）
    struct input_event buffer[] __counted_by(bufsize); // 环形缓冲区
};
```

### 6.2 struct input_event：用户空间事件格式

```c
// include/uapi/linux/input.h:28-47
struct input_event {
    // 时间戳：tv_sec + tv_usec（微秒精度）
    struct timeval time;  // 或 __kernel_ulong_t __sec/__usec
    __u16 type;           // 事件类型（EV_KEY/EV_REL/EV_ABS/EV_SYN...）
    __u16 code;           // 事件码（KEY_A/REL_X/ABS_X...）
    __s32 value;          // 事件值
};
// 总大小：通常 24 字节（64 位系统）
```

用户空间读取示例（典型的键盘按下 'A' 键序列）：

```
time=T0  type=EV_MSC  code=MSC_SCAN  value=0x001e  (原始扫描码)
time=T0  type=EV_KEY  code=KEY_A(30) value=1        (按下)
time=T0  type=EV_SYN  code=SYN_REPORT value=0      (帧结束)

time=T1  type=EV_MSC  code=MSC_SCAN  value=0x001e
time=T1  type=EV_KEY  code=KEY_A(30) value=0        (释放)
time=T1  type=EV_SYN  code=SYN_REPORT value=0
```

### 6.3 事件派发路径

```c
// drivers/input/evdev.c:291-311
static unsigned int evdev_events(struct input_handle *handle,
                                 struct input_value *vals, unsigned int count)
{
    struct evdev *evdev = handle->private;
    struct evdev_client *client;
    ktime_t *ev_time = input_get_timestamp(handle->dev);

    rcu_read_lock();
    client = rcu_dereference(evdev->grab);
    if (client)
        evdev_pass_values(client, vals, count, ev_time);
    else
        list_for_each_entry_rcu(client, &evdev->client_list, node)
            evdev_pass_values(client, vals, count, ev_time);
    rcu_read_unlock();

    return count;
}
```

缓冲区溢出处理（`drivers/input/evdev.c` 第 220-242 行）：当 `head == tail` 时（缓冲区满），evdev 自动丢弃旧事件并插入 `SYN_DROPPED` 事件。用户空间收到 `SYN_DROPPED` 后应重新同步设备状态（通过 `EVIOCGKEY`、`EVIOCGABS` 等 ioctl）。

### 6.4 设备连接（evdev_connect）

```c
// drivers/input/evdev.c:1334-1397
static int evdev_connect(struct input_handler *handler, struct input_dev *dev,
                         const struct input_device_id *id)
{
    // 分配 minor 号（从 EVDEV_MINOR_BASE=64 开始）
    minor = input_get_new_minor(EVDEV_MINOR_BASE, EVDEV_MINORS, true);

    evdev = kzalloc_obj(struct evdev);
    dev_set_name(&evdev->dev, "event%d", dev_no);

    evdev->handle.dev = input_get_device(dev);
    evdev->handle.name = dev_name(&evdev->dev);
    evdev->handle.handler = handler;
    evdev->handle.private = evdev;

    evdev->dev.devt = MKDEV(INPUT_MAJOR, minor); // 设备号
    input_register_handle(&evdev->handle);        // 注册到 dev->h_list
    cdev_device_add(&evdev->cdev, &evdev->dev);   // 创建字符设备节点
}
```

### 6.5 主要 ioctl 接口

| ioctl | 方向 | 功能 |
|-------|------|------|
| `EVIOCGVERSION` | R | 获取驱动版本（`EV_VERSION = 0x010001`）|
| `EVIOCGID` | R | 获取设备 `input_id`（bus/vendor/product/version）|
| `EVIOCGNAME(len)` | R | 获取设备名称字符串 |
| `EVIOCGPHYS(len)` | R | 获取物理路径字符串 |
| `EVIOCGBIT(ev,len)` | R | 获取指定事件类型的能力位图 |
| `EVIOCGABS(abs)` | R | 获取绝对轴参数（`input_absinfo`）|
| `EVIOCSABS(abs)` | W | 设置绝对轴参数 |
| `EVIOCGKEY(len)` | R | 获取当前按键状态位图 |
| `EVIOCGKEYCODE_V2` | R | 查询 scancode->keycode 映射 |
| `EVIOCSKEYCODE_V2` | W | 修改 scancode->keycode 映射 |
| `EVIOCGMTSLOTS(len)` | R | 获取 MT slot 值 |
| `EVIOCGRAB` | W | 独占设备（其他 client 不再收到事件）|
| `EVIOCREVOKE` | W | 撤销当前 client 对设备的访问 |
| `EVIOCSMASK` | W | 设置每 client 事件过滤掩码 |
| `EVIOCSCLOCKID` | W | 设置时间戳时钟源（CLOCK_REALTIME/MONOTONIC/BOOTTIME）|
| `EVIOCSFF` | W | 上传力反馈效果 |
| `EVIOCRMFF` | W | 删除力反馈效果 |

### 6.6 时钟源选择

evdev 支持三种时间戳时钟（`drivers/input/evdev.c` 第 174-212 行）：

```c
switch (clkid) {
case CLOCK_REALTIME:  clk_type = INPUT_CLK_REAL;  break; // 实时时钟（可跳变）
case CLOCK_MONOTONIC: clk_type = INPUT_CLK_MONO;  break; // 单调时钟（默认，推荐）
case CLOCK_BOOTTIME:  clk_type = INPUT_CLK_BOOT;  break; // 含睡眠时间
}
```

切换时钟时，evdev 自动清空缓冲区并投递 `SYN_DROPPED` 防止时间戳混淆。

### 6.7 file_operations 注册

```c
// drivers/input/evdev.c:1290-1302
static const struct file_operations evdev_fops = {
    .owner          = THIS_MODULE,
    .read           = evdev_read,
    .write          = evdev_write,   // 用于向设备注入事件（EV_FF 等）
    .poll           = evdev_poll,    // 支持 select/poll/epoll
    .open           = evdev_open,
    .release        = evdev_release,
    .unlocked_ioctl = evdev_ioctl,
    .compat_ioctl   = evdev_ioctl_compat,
    .fasync         = evdev_fasync,  // 支持 SIGIO 异步通知
};
```

---

## 7. HID 子系统

### 7.1 HID 架构

HID（Human Interface Device）是 USB 规范定义的一类设备协议，Linux 的 HID 子系统实现了 HID 报告描述符解析、输入映射，并通过可插拔的传输层支持 USB、蓝牙、I2C 等多种总线。

```
应用层 (/dev/input/eventN)
        |
        v
  Input Core
        |
        v
  HID Input Layer (hidinput)   <-- drivers/hid/hid-input.c
        |                           将 HID usage 映射到 input_dev 事件
        v
  HID Core (hid-core.c)
        |-- Report Descriptor 解析
        |-- Usage 到 Event 转换
        |-- 设备 Quirk 处理
        v
  HID Transport Layer
  +------+----------+----------+
  | USB  | Bluetooth | I2C-HID |
  | HID  | HID       | HID     |
  | usbhid| hidp     |hid-i2c  |
  +------+----------+----------+
```

### 7.2 hid_device 结构体

```c
// include/linux/hid.h:640-730
struct hid_device {
    const __u8 *rdesc;          // 当前使用的报告描述符
    unsigned int rsize;         // 描述符长度
    struct hid_collection *collection; // HID 集合树
    unsigned int maxcollection; // 解析到的集合数
    unsigned int maxapplication;// 应用级集合数

    __u16 bus;      // BUS_USB / BUS_BLUETOOTH / BUS_I2C
    __u16 group;    // HID_GROUP_GENERIC / HID_GROUP_MULTITOUCH / ...
    __u32 vendor;   // Vendor ID
    __u32 product;  // Product ID
    __u32 version;  // HID 版本

    enum hid_type type;   // HID_TYPE_OTHER / HID_TYPE_USBMOUSE / ...
    struct hid_report_enum report_enum[HID_REPORT_TYPES]; // Input/Output/Feature

    struct device dev;
    struct hid_driver *driver;
    const struct hid_ll_driver *ll_driver; // 传输层操作集

    unsigned long status;    // HID_STAT_ADDED / HID_STAT_PARSED ...
    unsigned claimed;        // HID_CLAIMED_INPUT | HID_CLAIMED_HIDRAW | ...
    unsigned quirks;         // 设备 quirk 标志

    struct list_head inputs; // struct hid_input 链表
    char name[128];
    char phys[64];
    char uniq[64];

    void *driver_data;

    // FF 初始化钩子
    int (*ff_init)(struct hid_device *);

#ifdef CONFIG_HID_BPF
    struct hid_bpf bpf;     // BPF 程序钩子（内核 6.3+ 新增）
#endif
};
```

### 7.3 HID 报告描述符解析

HID 报告描述符是一段二进制数据，描述设备可产生和接收的数据格式。`hid-core.c` 中的解析器将其转化为内部数据结构：

```
报告描述符字节流 --> hid_parser --> hid_report --> hid_field --> hid_usage
                                         |
                                    HID_MAIN_ITEM_TAG_INPUT
                                    HID_MAIN_ITEM_TAG_OUTPUT
                                    HID_MAIN_ITEM_TAG_FEATURE
```

关键结构（`include/linux/hid.h`）：

- `struct hid_global`（第 463-474 行）：全局状态（usage_page、logical_min/max、report_size/count 等）
- `struct hid_local`（第 483-491 行）：局部状态（usage 数组，最多 `HID_MAX_USAGES=12288` 个）
- `struct hid_collection`（第 498-503 行）：集合（Physical/Application/Logical）
- `struct hid_field`（第 523-551 行）：报告字段（包含 usage 数组、逻辑/物理值范围）
- `struct hid_report`（第 563-579 行）：完整的报告（最多 `HID_MAX_FIELDS=256` 个字段）
- `struct hid_usage`（第 505-519 行）：单个用途项，含 HID usage code 和 input 子系统的 type/code

`hid_register_report()` 函数（`drivers/hid/hid-core.c` 第 84-115 行）实现报告的注册，而 `hid_add_field()` 函数（第 287-300 行附近）为每个报告注册字段，关联 usage 信息。

### 7.4 Usage Page 到 Linux 事件码的映射

`include/linux/hid.h` 定义了大量 HID Usage Page 常量（第 146-300 行）：

```c
#define HID_UP_GENDESK      0x00010000  // Generic Desktop（鼠标/键盘/游戏手柄）
#define HID_UP_KEYBOARD     0x00070000  // Keyboard/Keypad
#define HID_UP_BUTTON       0x00090000  // Button
#define HID_UP_DIGITIZER    0x000d0000  // Digitizer（触摸屏/手写板）

// 典型 usage 映射（hidinput_configure_usage，hid-input.c）：
// HID_GD_X (0x00010030)    --> EV_ABS, ABS_X
// HID_GD_Y (0x00010031)    --> EV_ABS, ABS_Y
// HID_GD_WHEEL (0x00010038)--> EV_REL, REL_WHEEL
// HID_DG_CONTACTID (0x000d0051) --> EV_ABS, ABS_MT_TRACKING_ID
// HID_DG_TOUCHSCREEN (0x000d0004) --> 设置 INPUT_PROP_DIRECT
```

### 7.5 HID 传输层（ll_driver）

HID 传输层通过 `struct hid_ll_driver` 接口抽象，不同总线实现各自的传输逻辑：

| 传输 | 模块 | 总线类型 |
|------|------|---------|
| USB HID | `drivers/hid/usbhid/usbhid.c` | BUS_USB (0x03) |
| 蓝牙 HID | `net/bluetooth/hidp/core.c` | BUS_BLUETOOTH (0x05) |
| I2C-HID | `drivers/hid/i2c-hid/i2c-hid-core.c` | BUS_I2C (0x18) |

### 7.6 HID Quirk 机制

HID 规范实现参差不齐，`quirks` 字段（定义于 `include/linux/hid.h` 第 396-422 行）记录设备的已知缺陷：

```c
#define HID_QUIRK_NOTOUCH       BIT(1)   // 不上报触摸事件
#define HID_QUIRK_MULTI_INPUT   BIT(6)   // 每个应用集合独立的 input_dev
#define HID_QUIRK_ALWAYS_POLL   BIT(10)  // 强制轮询模式
#define HID_QUIRK_INPUT_PER_APP BIT(11)  // 按应用分组输入
#define HID_QUIRK_X_INVERT      BIT(12)  // X 轴反转
#define HID_QUIRK_NO_INPUT_SYNC BIT(31)  // 不发送 SYN_REPORT
```

Quirk 通过 `HID_USB_DEVICE(vendor, product)` 宏在 `drivers/hid/hid-ids.h` 中以静态表方式配置。

### 7.7 HID BPF（内核 6.3+）

`struct hid_bpf` 字段支持通过 BPF 程序动态修改 HID 报告描述符或拦截原始 HID 报告，无需编写内核模块即可修复有缺陷的 HID 设备。

---

## 8. 键盘驱动：atkbd

### 8.1 PS/2 键盘硬件协议

`atkbd`（`drivers/input/keyboard/atkbd.c`）处理标准的 AT/PS2 键盘，通过 serio（serial I/O）抽象层与 i8042 控制器通信。

键盘扫描码集（Scan Code Set）：
- **Set 1**（旧式 XT）：已很少使用
- **Set 2**（默认）：现代 PS/2 键盘默认使用，i8042 硬件通常做 Set2->Set1 的翻译（translated 模式）
- **Set 3**（PS/2 原生）：通过 `atkbd_set=3` 模块参数启用

### 8.2 atkbd 控制结构

```c
// drivers/input/keyboard/atkbd.c:202-240
struct atkbd {
    struct ps2dev ps2dev;   // PS/2 设备（含 serio 端口引用）
    struct input_dev *dev;  // 关联的 input_dev

    char name[64];          // "AT Translated Set 2 keyboard"
    char phys[32];          // "isa0060/serio0/input0"
    unsigned short id;      // 键盘 ID（通常 0xab83）

    unsigned short keycode[ATKBD_KEYMAP_SIZE]; // scancode -> keycode 映射（512 项）
    DECLARE_BITMAP(force_release_mask, ATKBD_KEYMAP_SIZE); // 强制 release 的键

    unsigned char set;      // 当前使用的扫描码集（2 或 3）
    bool translated;        // i8042 是否处于翻译模式
    bool extra;             // 是否支持扩展 LED
    bool write;             // 是否可向键盘写命令
    bool softrepeat;        // 软件自动重复
    bool softraw;           // 软件原始模式

    // 中断上下文状态
    unsigned char emul;     // E0/E1 转义前缀计数
    bool resend;            // 是否在等待重传
    bool release;           // Set2 的 F0 release 前缀

    struct delayed_work event_work; // LED/重复率变更工作队列
};
```

### 8.3 扫描码表

`atkbd_set2_keycode[]`（第 78-107 行）是 Set2 扫描码到 Linux keycode 的静态映射表，大小为 512（`ATKBD_KEYMAP_SIZE`），前 128 个条目对应基本键，后 384 个条目对应 E0 扩展键。

扫描码前 16 个条目示例：
```c
// atkbd.c:87
  0, 67, 65, 63, 61, 59, 60, 88, 183, 68, 66, 64, 62, 15, 41, 117,
// sc=0: 未定义
// sc=1: KEY_F9(67)
// sc=2: KEY_F7(65)
// sc=13(0x0d): KEY_TAB(15)
// sc=14(0x0e): KEY_GRAVE(41)
```

主要命令常量（第 136-150 行）：
```c
#define ATKBD_CMD_SETLEDS   0x10ed  // 设置 LED（1字节参数）
#define ATKBD_CMD_SSCANSET  0x10f0  // 设置扫描码集
#define ATKBD_CMD_GETID     0x02f2  // 获取键盘 ID（返回2字节）
#define ATKBD_CMD_SETREP    0x10f3  // 设置重复率
#define ATKBD_CMD_ENABLE    0x00f4  // 启用键盘
#define ATKBD_CMD_RESET_BAT 0x02ff  // 复位并自检

#define ATKBD_RET_EMUL0     0xe0    // 扩展键前缀（大多数扩展键）
#define ATKBD_RET_EMUL1     0xe1    // 扩展键前缀（Pause 键）
#define ATKBD_RET_RELEASE   0xf0    // Set2/Set3 release 前缀
#define ATKBD_RET_BAT       0xaa    // Power-On Self Test 成功
```

### 8.4 中断接收与事件上报

```c
// drivers/input/keyboard/atkbd.c:442-581
static void atkbd_receive_byte(struct ps2dev *ps2dev, u8 data)
{
    struct atkbd *atkbd = container_of(ps2dev, struct atkbd, ps2dev);
    struct input_dev *dev = atkbd->dev;
    unsigned int code = data;

    // 1. 上报原始扫描码（供 showkey 等工具使用）
    input_event(dev, EV_MSC, MSC_RAW, code);

    // 2. 平台特定扫描码修正钩子
    if (atkbd_platform_scancode_fixup)
        code = atkbd_platform_scancode_fixup(atkbd, code);

    // 3. 翻译模式处理（i8042 硬件已做 Set2->Set1 转换）
    if (atkbd->translated) {
        if (atkbd->emul || atkbd_need_xlate(atkbd->xl_bit, code)) {
            atkbd->release = code >> 7;   // bit7 为 release 标志（Set1）
            code &= 0x7f;
        }
    }

    // 4. 处理特殊字节
    switch (code) {
    case ATKBD_RET_BAT:    // 0xAA: 键盘 power-on reset
        atkbd->enabled = false;
        serio_reconnect(atkbd->ps2dev.serio);
        return;
    case ATKBD_RET_EMUL0:  // 0xE0: 扩展键前缀
        atkbd->emul = 1; return;
    case ATKBD_RET_EMUL1:  // 0xE1: Pause 键前缀
        atkbd->emul = 2; return;
    case ATKBD_RET_RELEASE: // 0xF0: Set2 release 前缀
        atkbd->release = true; return;
    }

    // 5. 合成兼容扫描码（含 E0 前缀和 release 位）
    code = atkbd_compat_scancode(atkbd, code);

    // 6. 查表获取 Linux keycode
    keycode = atkbd->keycode[code];

    // 7. 上报 MSC_SCAN（标准化扫描码）
    input_event(dev, EV_MSC, MSC_SCAN, code);

    // 8. 根据 keycode 上报 EV_KEY
    if (atkbd->release)
        value = 0;           // key release
    else if (!atkbd->softrepeat && test_bit(keycode, dev->key))
        value = 2;           // auto-repeat（物理重复）
    else
        value = 1;           // key press

    input_event(dev, EV_KEY, keycode, value);
    input_sync(dev);
}
```

### 8.5 LED 控制与工作队列

当 input core 调用 `dev->event(dev, EV_LED, LED_CAPSLOCK, 1)` 时（用户空间写 LED 状态），atkbd 的事件回调将操作推迟到工作队列：

```c
// drivers/input/keyboard/atkbd.c:685-707
static int atkbd_event(struct input_dev *dev, unsigned int type,
                       unsigned int code, int value)
{
    switch (type) {
    case EV_LED:
        // 中断上下文：不能睡眠，调度工作队列
        atkbd_schedule_event_work(atkbd, ATKBD_LED_EVENT_BIT);
        return 0;
    case EV_REP:
        // 自动重复参数变更
        if (!atkbd->softrepeat)
            atkbd_schedule_event_work(atkbd, ATKBD_REP_EVENT_BIT);
        return 0;
    }
}

// atkbd_set_leds()（在工作队列中执行，可以睡眠）
// drivers/input/keyboard/atkbd.c:607-630
static int atkbd_set_leds(struct atkbd *atkbd)
{
    // LED 编码：bit0=ScrollLock, bit1=NumLock, bit2=CapsLock
    param[0] = (test_bit(LED_SCROLLL, dev->led) ? 1 : 0)
             | (test_bit(LED_NUML,    dev->led) ? 2 : 0)
             | (test_bit(LED_CAPSL,   dev->led) ? 4 : 0);
    ps2_command(&atkbd->ps2dev, param, ATKBD_CMD_SETLEDS); // 0x10ed
}
```

### 8.6 Keycode 动态修改

用户空间可通过 `EVIOCSKEYCODE_V2` ioctl 动态修改 keymap，内核路径为：

```
setkeycodes(用户工具)
    --> EVIOCSKEYCODE_V2 ioctl
    --> evdev_handle_set_keycode_v2()
    --> input_set_keycode(dev, &ke)      [input.c:889-931]
        --> dev->setkeycode(dev, &ke, &old_keycode)
            --> input_default_setkeycode()  [input.c:803-863]
                --> atkbd->keycode[index] = ke->keycode
                --> 更新 keybit 位图
```

---

## 9. 多点触控协议（MT Protocol）

### 9.1 MT 协议概述

Linux 多点触控协议分为两种类型：

| 协议 | 特征 | 适用场景 |
|------|------|---------|
| **A 型（无槽位）** | 每帧用 `SYN_MT_REPORT` 分隔各触点，无持久追踪 | 早期电容屏 |
| **B 型（槽位制）** | 用 `ABS_MT_SLOT` 选择槽位，槽位持久追踪触点 | 现代触摸屏（推荐）|

### 9.2 MT 状态机结构

```c
// include/linux/input/mt.h:44-52
struct input_mt {
    int trkid;      // 下一个追踪 ID（循环分配，0-TRKID_MAX=0xffff）
    int num_slots;  // 硬件支持的最大同时触点数
    int slot;       // 当前激活的槽位索引
    unsigned int flags;  // INPUT_MT_DIRECT / INPUT_MT_POINTER / ...
    unsigned int frame;  // 帧计数器（每次 input_mt_sync_frame 递增）
    int *red;            // 内核追踪算法使用的代价矩阵
    struct input_mt_slot slots[] __counted_by(num_slots);
};

// include/linux/input/mt.h:28-32
struct input_mt_slot {
    int abs[ABS_MT_LAST - ABS_MT_FIRST + 1]; // 此槽位的所有 MT 绝对轴值
    unsigned int frame;  // 最后活跃的帧编号
    unsigned int key;    // 驱动指定的触点键（用于 slot 分配）
};
```

判断槽位是否活跃（第 66-69 行）：
```c
static inline bool input_mt_is_active(const struct input_mt_slot *slot)
{
    return input_mt_get_value(slot, ABS_MT_TRACKING_ID) >= 0;
}
```

MT 标志（`include/linux/input/mt.h` 第 15-20 行）：

```c
#define INPUT_MT_POINTER    0x0001  // 指针设备（如触摸板）
#define INPUT_MT_DIRECT     0x0002  // 直接设备（触摸屏，坐标对应物理位置）
#define INPUT_MT_DROP_UNUSED 0x0004 // 自动丢弃本帧未更新的槽位
#define INPUT_MT_TRACK      0x0008  // 使用内核匈牙利算法做触点追踪
#define INPUT_MT_SEMI_MT    0x0010  // 半 MT 设备（只报告矩形区域）
```

### 9.3 B 型 MT 协议事件序列

单指触摸（槽位 0）：
```
EV_ABS  ABS_MT_SLOT         0        (切换到槽位 0)
EV_ABS  ABS_MT_TRACKING_ID  42       (新触点，ID=42)
EV_ABS  ABS_MT_POSITION_X   520
EV_ABS  ABS_MT_POSITION_Y   310
EV_ABS  ABS_MT_PRESSURE      128
EV_SYN  SYN_REPORT           0       (帧结束)

--- 触点移动：
EV_ABS  ABS_MT_SLOT         0
EV_ABS  ABS_MT_POSITION_X   525     (X 轴变化)
EV_SYN  SYN_REPORT           0

--- 触点释放：
EV_ABS  ABS_MT_SLOT         0
EV_ABS  ABS_MT_TRACKING_ID  -1      (值=-1 表示槽位释放)
EV_SYN  SYN_REPORT           0
```

双指触摸（槽位 0 和 1 同时活跃）：
```
EV_ABS  ABS_MT_SLOT         0
EV_ABS  ABS_MT_TRACKING_ID  42
EV_ABS  ABS_MT_POSITION_X   100
EV_ABS  ABS_MT_POSITION_Y   200
EV_ABS  ABS_MT_SLOT         1
EV_ABS  ABS_MT_TRACKING_ID  43
EV_ABS  ABS_MT_POSITION_X   400
EV_ABS  ABS_MT_POSITION_Y   300
EV_SYN  SYN_REPORT           0
```

### 9.4 MT 事件处理（input core 侧）

`input_handle_abs_event()` 函数（`drivers/input/input.c` 第 156-206 行）特别处理 MT 事件：

```c
// drivers/input/input.c:156-206
static int input_handle_abs_event(struct input_dev *dev,
                                  unsigned int code, int *pval)
{
    struct input_mt *mt = dev->mt;

    if (code == ABS_MT_SLOT) {
        // ABS_MT_SLOT 被"暂存"：等到有实际 MT 数据时才插入
        if (mt && *pval >= 0 && *pval < mt->num_slots)
            mt->slot = *pval;
        return INPUT_IGNORE_EVENT; // 不立即传递给 handler
    }

    is_mt_event = input_is_mt_value(code);
    if (is_mt_event && mt) {
        // MT 事件：从当前槽位的状态数组获取旧值
        pold = &mt->slots[mt->slot].abs[code - ABS_MT_FIRST];
        is_new_slot = (mt->slot != dev->absinfo[ABS_MT_SLOT].value);
    }

    // 应用 fuzz 滤波
    *pval = input_defuzz_abs_event(*pval, *pold, dev->absinfo[code].fuzz);

    if (is_new_slot) {
        // 槽位切换：现在将之前暂存的 ABS_MT_SLOT 事件插入
        dev->absinfo[ABS_MT_SLOT].value = mt->slot;
        return INPUT_PASS_TO_HANDLERS | INPUT_SLOT;
    }

    return INPUT_PASS_TO_HANDLERS;
}
```

### 9.5 内核 MT 追踪算法

当设置 `INPUT_MT_TRACK` 标志时，`input_mt_assign_slots()` 使用匈牙利算法（Munkres/Hungarian algorithm）将当前帧的触点位置与上一帧的槽位最优匹配，最小化总移动距离，从而实现稳健的触点 ID 持久化。

### 9.6 主要 MT 相关 ABS 轴

| ABS 码 | 含义 |
|--------|------|
| `ABS_MT_SLOT` | 当前槽位索引（0 到 num_slots-1）|
| `ABS_MT_TOUCH_MAJOR` | 触点长轴（mm）|
| `ABS_MT_TOUCH_MINOR` | 触点短轴（mm）|
| `ABS_MT_ORIENTATION` | 触点椭圆方向 |
| `ABS_MT_POSITION_X` | 触点 X 坐标 |
| `ABS_MT_POSITION_Y` | 触点 Y 坐标 |
| `ABS_MT_TOOL_TYPE` | 工具类型（MT_TOOL_FINGER/PEN/PALM）|
| `ABS_MT_BLOB_ID` | A 型协议的触点组 ID |
| `ABS_MT_TRACKING_ID` | B 型协议的触点追踪 ID（-1 = 释放）|
| `ABS_MT_PRESSURE` | 压力值 |
| `ABS_MT_DISTANCE` | 悬停距离 |
| `ABS_MT_TOOL_X` | 工具（非触点）X 坐标 |
| `ABS_MT_TOOL_Y` | 工具（非触点）Y 坐标 |

---

## 10. Force Feedback 子系统

### 10.1 FF 架构

Force Feedback（力反馈/振动反馈）子系统实现于 `drivers/input/ff-core.c`，允许应用程序向游戏手柄、方向盘等设备发送振动/力反馈效果。

```
用户空间 (游戏/fftest 工具)
    EVIOCSFF ioctl (上传效果)
    EV_FF 事件 (触发/停止效果)
    EVIOCRMFF ioctl (删除效果)
        |
        v
  evdev_do_ioctl() / evdev_events()
        |
        v
  input_ff_upload() / input_ff_play()
        |
        v
  ff_device->upload() / ff_device->playback()  (驱动实现)
        |
        v
  硬件振动马达 / 力反馈马达
```

### 10.2 FF 效果类型

```c
// include/uapi/linux/input.h（FF_* 类型常量）
// ff_effect.type 可取以下值：
FF_CONSTANT   // 恒定力（方向盘模拟路感）
FF_PERIODIC   // 周期力（方波/三角波/正弦波/锯齿波）
FF_RAMP       // 渐变力（从 start_level 到 end_level 线性变化）
FF_SPRING     // 弹簧力（将摇杆拉回中心）
FF_FRICTION   // 摩擦力（模拟摩擦阻力）
FF_DAMPER     // 阻尼力（速度相关阻力）
FF_RUMBLE     // 粗细马达（强/弱震动，游戏手柄通用）
FF_INERTIA    // 惯性力（模拟质量感）
FF_CUSTOM     // 自定义波形（driver-specific）
```

`ff_effect` 结构（`include/uapi/linux/input.h` 第 300 行之后）：

```c
struct ff_effect {
    __u16 type;       // 效果类型（FF_RUMBLE / FF_PERIODIC / ...）
    __s16 id;         // 效果 ID（-1 = 新效果，由内核分配）
    __u16 direction;  // 力的方向（0=向下，0x4000=向左...）
    struct ff_trigger trigger;  // 触发条件（按键/定时器）
    struct ff_replay replay;    // 播放参数（length ms, delay ms）
    union {
        struct ff_constant_effect  constant;
        struct ff_ramp_effect      ramp;
        struct ff_periodic_effect  periodic;
        struct ff_condition_effect condition[2]; // X/Y 轴各一个
        struct ff_rumble_effect    rumble;       // strong_magnitude + weak_magnitude
        struct ff_haptic_effect    haptic;       // HID Haptics（现代触觉反馈）
    } u;
};
```

### 10.3 FF 效果兼容层

`ff-core.c` 中的 `compat_effect()` 函数（第 50-83 行）实现效果降级：当硬件不支持 `FF_RUMBLE` 但支持 `FF_PERIODIC` 时，将 rumble 转换为正弦波振动：

```c
// drivers/input/ff-core.c:50-83
case FF_RUMBLE:
    if (!test_bit(FF_PERIODIC, ff->ffbit))
        return -EINVAL;
    // 以强马达 2/3 + 弱马达 1/3 的混合计算正弦波幅值
    magnitude = effect->u.rumble.strong_magnitude / 3 +
                effect->u.rumble.weak_magnitude / 6;
    effect->type = FF_PERIODIC;
    effect->u.periodic.waveform = FF_SINE;
    effect->u.periodic.period = 50;
    effect->u.periodic.magnitude = magnitude;
```

---

## 11. 设备热插拔与 udev 联动

### 11.1 注册流程

```
input_register_device(dev)
    ida_alloc(&input_ida)          -- 分配数字 ID
    list_add_tail(&dev->node, &input_dev_list)

    for each handler in input_handler_list:
        input_attach_handler(dev, handler)
            input_match_device(handler, dev)
            handler->connect(handler, dev, id)
                创建 input_handle
                input_register_handle(handle)
                    list_add_tail(&handle->d_node, &dev->h_list)
                    list_add_tail(&handle->h_node, &handler->h_list)
                cdev_device_add() / device_add()
                    --> kobject_uevent(KOBJ_ADD)
                        --> udev 接收 uevent
                            --> 创建 /dev/input/eventN 设备节点
                            --> /etc/udev/rules.d/ 规则匹配
                            --> 权限设置、符号链接、notify systemd
```

### 11.2 modalias 与驱动自动加载

input core 在 `input_dev_show_modalias()`（`drivers/input/input.c` 第 1370-1383 行）中生成 modalias 字符串：

```
input:b0011v0001p0001e0100-e0,1,4,k71,72,73,r0,1,8,a0,1,am0,l0,s0,ffb,sw0,
      |    |    |    |     |                |
      总线  厂商  产品  版本  支持的事件类型  相对轴 绝对轴 ...
```

udev 通过此 modalias 字符串触发内核模块的自动加载（`modprobe input:b...`）。

### 11.3 /proc 接口

```c
// drivers/input/input.c:1219-1232
// 在 /proc/bus/input/ 下创建两个伪文件
proc_create("devices",  ...)  // 列出所有 input_dev 及其能力位图
proc_create("handlers", ...)  // 列出所有注册的 handler
```

`/proc/bus/input/devices` 示例：

```
I: Bus=0011 Vendor=0001 Product=0001 Version=ab83
N: Name="AT Translated Set 2 keyboard"
P: Phys=isa0060/serio0/input0
S: Sysfs=/devices/platform/i8042/serio0/input/input0
U: Uniq=
H: Handlers=sysrq kbd event0
B: PROP=0
B: EV=120013
B: KEY=402000000 3803078f800d001 feffffdfffefffff fffffffffffffffe
B: MSC=10
B: LED=7
```

### 11.4 sysfs 属性

每个 `input_dev` 在 sysfs 下暴露以下属性（`drivers/input/input.c` 第 1435-1443 行）：

```
/sys/class/input/input0/
    name         -- 设备名称
    phys         -- 物理路径
    uniq         -- 唯一标识
    modalias     -- 模块别名（用于自动加载）
    properties   -- 设备属性位图
    inhibited    -- 是否被抑制（可读写）
    id/bustype   -- 总线类型
    id/vendor    -- 厂商 ID
    id/product   -- 产品 ID
    id/version   -- 版本号
```

### 11.5 设备抑制（Inhibit）

`inhibited` 功能允许系统管理员通过写 sysfs 属性临时禁用一个输入设备：

```bash
echo 1 > /sys/class/input/input3/inhibited  # 抑制设备
echo 0 > /sys/class/input/input3/inhibited  # 恢复设备
```

在 `input_get_disposition()` 中（第 215-216 行），被抑制的设备所有事件都会被丢弃：

```c
/* filter-out events from inhibited devices */
if (dev->inhibited)
    return INPUT_IGNORE_EVENT;
```

---

## 12. 调试接口与观测手段

### 12.1 evtest 工具原理

`evtest` 工具通过以下步骤观测输入事件：

```c
fd = open("/dev/input/eventN", O_RDONLY);
ioctl(fd, EVIOCGID, &id);           // 获取设备 ID
ioctl(fd, EVIOCGNAME(256), name);   // 获取设备名
ioctl(fd, EVIOCGBIT(0, sizeof(evtype_bitmask)), evtype_bitmask); // 能力位图

// 阻塞读取事件
while (1) {
    read(fd, &ev, sizeof(struct input_event));
    printf("type=%u code=%u value=%d\n", ev.type, ev.code, ev.value);
}
```

### 12.2 内核 tracepoint

input 子系统提供以下 tracepoint（在 `include/trace/events/input.h` 中定义）：

```bash
# 追踪所有 input 事件
echo 1 > /sys/kernel/debug/tracing/events/input/input_event/enable
cat /sys/kernel/debug/tracing/trace_pipe

# 输出示例：
# ksoftirqd/0-3  [000] .... 1234.567890: input_event:
#     dev=input0 type=EV_KEY(1) code=KEY_A(30) value=1
```

### 12.3 udevadm 监控

```bash
udevadm monitor --property --udev  # 监控 udev 事件（热插拔）
udevadm info -a /dev/input/event0  # 查看设备属性链
```

### 12.4 libinput debug

```bash
libinput debug-events   # libinput 层事件调试
libinput record         # 记录输入事件用于回放
```

---

## 13. 关键路径性能与锁机制

### 13.1 锁层次

```
input_mutex          -- 全局，保护 dev_list / handler_list（注册/注销时，可睡眠）
  |
  +-- dev->mutex     -- 每设备，序列化 open/close/flush（可睡眠）
        |
        +-- dev->event_lock  -- 每设备 spinlock，保护事件处理（IRQ 禁用）
              |
              +-- client->buffer_lock  -- 每 client spinlock，保护事件缓冲区
```

### 13.2 快路径（事件上报）

事件的快路径（从驱动中断到 handler）全程无睡眠，持有 `event_lock` 的时间极短：

```
硬件中断
  |
  v
input_event()
  spinlock_irqsave(dev->event_lock)
  input_handle_event()
    input_get_disposition()       -- 状态检查、位图操作
    input_event_dispose()         -- 积累到 dev->vals[]
  (SYN_REPORT) input_pass_values()
    [RCU read lock]
    list_for_each_entry_rcu(handle, &dev->h_list)
      handle->handle_events()     -- evdev_events()
        spin_lock(client->buffer_lock)  -- 极短临界区
        memcpy event to ring buffer
        spin_unlock(client->buffer_lock)
        wake_up_interruptible_poll()    -- 唤醒等待进程
    [RCU read unlock]
  spinunlock_irqrestore(dev->event_lock)
```

### 13.3 RCU 在 handle 链表中的使用

- `dev->h_list` 使用 RCU 保护，`input_pass_values()` 在 RCU 读侧临界区内遍历
- `dev->grab`（独占 handle 指针）使用 `rcu_assign_pointer()` 更新，`rcu_dereference()` 读取
- handle 的注销使用 `synchronize_rcu()` 等待所有读者完成，确保无悬空指针

### 13.4 帧缓冲区的设计考量

`dev->vals[]`（帧缓冲区）在 `event_lock` 保护下操作，其大小由 `hint_events_per_packet` 控制（`drivers/input/input.c` 第 351-354 行）：

```c
// 缓冲区快满时，强制刷新（避免丢失 SYN_REPORT 占位）
} else if (dev->num_vals >= dev->max_vals - 2) {
    dev->vals[dev->num_vals++] = input_value_sync;
    input_pass_values(dev, dev->vals, dev->num_vals);
    dev->num_vals = 0;
}
```

这种设计确保批处理减少唤醒次数，同时在极端情况下也不会溢出。

### 13.5 evdev 缓冲区大小计算

```c
// drivers/input/evdev.c:452-459
static unsigned int evdev_compute_buffer_size(struct input_dev *dev)
{
    unsigned int n_events =
        max(dev->hint_events_per_packet * EVDEV_BUF_PACKETS,
            EVDEV_MIN_BUFFER_SIZE);  // 至少 64 个事件
    return roundup_pow_of_two(n_events); // 向上取 2 的幂
}
// EVDEV_BUF_PACKETS = 8
// 示例：触摸屏 hint=10 触点 * 6 轴 = 60，则 bufsize = roundup(60*8, 2^N) = 512
```

---

## 14. 鼠标与指点杆驱动深度分析

### 14.1 PS/2 鼠标协议层次

PS/2 鼠标协议在 Linux 中通过 psmouse 框架实现，`drivers/input/mouse/psmouse-base.c` 是核心文件。PS/2 鼠标与键盘共享 i8042 控制器，通过不同的 serio 端口连接：

```
i8042 控制器 (isa0060)
    |-- serio0  --> atkbd (键盘端口，IRQ 1)
    |-- serio1  --> psmouse (鼠标端口，IRQ 12)
```

### 14.2 psmouse 结构体

`struct psmouse` 定义于 `drivers/input/mouse/psmouse.h` 第 89-131 行，是所有 PS/2 鼠标协议的基础：

```c
// drivers/input/mouse/psmouse.h:89-131
struct psmouse {
    void *private;              // 协议特定私有数据（如 struct alps_data *）
    struct input_dev *dev;      // 关联的 input_dev
    struct ps2dev ps2dev;       // 底层 PS/2 设备（含 serio 引用）
    struct delayed_work resync_work; // 协议重新同步工作队列

    const char *vendor;         // 厂商名（"Synaptics"/"ALPS"/...）
    const char *name;           // 设备名（"TouchPad"/"GlidePoint"/...）
    const struct psmouse_protocol *protocol; // 当前使用的协议

    unsigned char packet[8];    // 接收缓冲区（最长 8 字节数据包）
    unsigned char badbyte;      // 坏数据字节（用于重同步）
    unsigned char pktcnt;       // 当前已接收的字节数
    unsigned char pktsize;      // 当前协议的数据包大小

    unsigned int rate;          // 采样率（samples/sec，默认 100）
    unsigned int resolution;    // 分辨率（dpi，默认 200）
    unsigned int resetafter;    // 多少个坏数据包后重置（默认 0=禁用）
    unsigned int resync_time;   // 重同步超时（秒，默认 5）

    enum psmouse_state state;   // 当前状态机状态
    bool smartscroll;           // 仅 Logitech：智能滚动

    // 协议回调
    psmouse_ret_t (*protocol_handler)(struct psmouse *psmouse);
    void (*set_rate)(struct psmouse *psmouse, unsigned int rate);
    void (*set_resolution)(struct psmouse *psmouse, unsigned int resolution);

    // 热插拔回调
    int (*reconnect)(struct psmouse *psmouse);
    void (*disconnect)(struct psmouse *psmouse);
    int (*poll)(struct psmouse *psmouse);
};
```

### 14.3 psmouse 协议枚举与自动检测

`enum psmouse_type`（`psmouse.h` 第 48-73 行）列出了所有支持的 PS/2 鼠标协议变体：

```c
// drivers/input/mouse/psmouse.h:48-73
enum psmouse_type {
    PSMOUSE_NONE,
    PSMOUSE_PS2,           // 标准 PS/2（3字节数据包）
    PSMOUSE_PS2PP,         // Logitech PS/2++（扩展 Logitech 协议）
    PSMOUSE_THINKPS,       // ThinkPad 专有协议
    PSMOUSE_GENPS,         // 通用 PS/2 滚轮鼠标
    PSMOUSE_IMPS,          // IntelliMouse（4字节，滚轮）
    PSMOUSE_IMEX,          // IntelliMouse Explorer（4字节，5键+滚轮）
    PSMOUSE_SYNAPTICS,     // Synaptics 触摸板（PS/2 扩展协议）
    PSMOUSE_ALPS,          // ALPS 触摸板
    PSMOUSE_LIFEBOOK,      // Lifebook 触摸板
    PSMOUSE_TRACKPOINT,    // IBM TrackPoint
    PSMOUSE_ELANTECH,      // Elantech 触摸板
    PSMOUSE_FSP,           // Sentelic FSP 触摸板
    PSMOUSE_FOCALTECH,     // FocalTech 触摸板
    PSMOUSE_VMMOUSE,       // VMware 虚拟鼠标
    PSMOUSE_BYD,           // BYD 触摸板
    PSMOUSE_SYNAPTICS_SMBUS, // Synaptics SMBus（RMI4）
    PSMOUSE_ELANTECH_SMBUS,  // Elantech SMBus
    PSMOUSE_AUTO           // 自动检测（必须是最后一项）
};
```

协议自动检测顺序（从高级到低级）：协议检测函数（`psmouse_protocol_list[]` 数组）按顺序尝试，通过发送特殊命令序列来识别设备类型。例如 Synaptics 检测发送 `0xE6 0xE6 0xE6 0xE9` 并检查返回数据中的标识字节。

### 14.4 标准 PS/2 数据包解析

标准 PS/2 鼠标数据包为 3 字节，`psmouse_report_standard_motion()` 函数（`drivers/input/mouse/psmouse-base.c` 第 133-142 行）负责解析：

```
数据包结构（3字节）：
  byte[0]: [YO][XO][YS][XS][ 1][MB][RB][LB]
  byte[1]: X 轴增量（有符号，配合 byte[0] bit3 作为符号扩展）
  byte[2]: Y 轴增量（有符号，配合 byte[0] bit4 作为符号扩展）

  YO/XO: Y/X 轴溢出标志
  YS/XS: Y/X 轴符号位（0=正，1=负）
  MB/RB/LB: 中/右/左键状态
```

```c
// drivers/input/mouse/psmouse-base.c:126-148
void psmouse_report_standard_buttons(struct input_dev *dev, u8 buttons)
{
    input_report_key(dev, BTN_LEFT,   buttons & BIT(0));
    input_report_key(dev, BTN_MIDDLE, buttons & BIT(2));
    input_report_key(dev, BTN_RIGHT,  buttons & BIT(1));
}

void psmouse_report_standard_motion(struct input_dev *dev, u8 *packet)
{
    int x, y;
    // 9位有符号数：低8位来自 packet[1/2]，第9位（符号）来自 packet[0]
    x = packet[1] ? packet[1] - ((packet[0] << 4) & 0x100) : 0;
    y = packet[2] ? packet[2] - ((packet[0] << 3) & 0x100) : 0;

    input_report_rel(dev, REL_X, x);
    input_report_rel(dev, REL_Y, -y);  // Y 轴翻转（硬件坐标 vs 屏幕坐标）
}
```

### 14.5 IntelliMouse 滚轮扩展

IntelliMouse（IMPS）协议扩展为 4 字节数据包，第 4 字节包含滚轮增量（`drivers/input/mouse/psmouse-base.c` 第 165-170 行）：

```c
// PSMOUSE_IMPS: 第4字节直接作为有符号滚轮增量
input_report_rel(dev, REL_WHEEL, -(s8) packet[3]);

// PSMOUSE_IMEX: IntelliMouse Explorer，第4字节高2位标识滚轮轴
switch (packet[3] & 0xC0) {
case 0x80:  // 垂直滚轮（IntelliMouse Explorer 4.0）
    input_report_rel(dev, REL_WHEEL, -sign_extend32(packet[3], 5));
    break;
case 0x40:  // 水平滚轮（IntelliMouse Explorer 4.0）
    input_report_rel(dev, REL_HWHEEL, sign_extend32(packet[3], 5));
    break;
case 0x00:  // 额外按键
    input_report_key(dev, BTN_SIDE,   packet[3] & BIT(4));
    input_report_key(dev, BTN_EXTRA,  packet[3] & BIT(5));
    break;
}
```

### 14.6 psmouse 状态机

`enum psmouse_state` 描述 PS/2 鼠标驱动的状态：

```
PSMOUSE_IGNORE        -- 忽略该端口（可能由其他驱动使用）
      |
      v
PSMOUSE_INITIALIZING  -- 正在初始化（检测协议）
      |
      v
PSMOUSE_RESYNCING     -- 重同步（收到不认识的数据后）
      |    ^
      |    | 重同步失败
      v    |
PSMOUSE_CMD_MODE      -- 命令模式（正在发送命令）
      |
      v
PSMOUSE_ACTIVATED     -- 激活状态（正常接收数据包）
```

重同步机制（`drivers/input/mouse/psmouse-base.c` 第 277-340 行）：当驱动连续收到不合法的数据字节（`psmouse->badbyte` 超阈值）时，进入 `PSMOUSE_RESYNCING` 状态，通过工作队列发送 `PSMOUSE_CMD_RESET_BAT` 命令重置鼠标，然后重新探测协议。

### 14.7 IBM TrackPoint 驱动

TrackPoint（小红点）是 IBM/Lenovo ThinkPad 笔记本上内置于键盘中的指点杆，使用 PS/2 鼠标协议的扩展命令集。

`drivers/input/mouse/trackpoint.c` 实现了 TrackPoint 的检测与配置：

```c
// drivers/input/mouse/trackpoint.c:396-430
int trackpoint_detect(struct psmouse *psmouse, bool set_properties)
{
    struct ps2dev *ps2dev = &psmouse->ps2dev;

    // 发送 TrackPoint 检测命令序列
    // E8 00 E8 00 E8 00 E8 00 E9（魔术序列）
    if (ps2_command(ps2dev, NULL, PSMOUSE_CMD_SETSCALE11) ||
        ps2_command(ps2dev, NULL, PSMOUSE_CMD_SETSCALE11) ||
        ps2_command(ps2dev, NULL, PSMOUSE_CMD_SETSCALE11) ||
        ps2_command(ps2dev, param, PSMOUSE_CMD_GETINFO))
        return -ENODEV;

    // param[1] 应为 0x01（TrackPoint 标识）
    if (param[1] != 0x01)
        return -ENODEV;

    // 读取固件版本和能力
    // ...
}
```

TrackPoint 特有的 sysfs 属性（通过 `TRACKPOINT_INT_ATTR` 宏生成）：

```
/sys/bus/serio/devices/serioX/
    sensitivity    -- 灵敏度（1-255，默认 128）
    speed          -- 速度
    inertia        -- 惯性
    reach          -- 触压灵敏度
    draghys        -- 拖拽滞后
    mindrag        -- 最小拖拽力
    thresh         -- 阈值
    upthresh       -- 向上阈值
    ztime          -- 零点时间
    jenks          -- Jenks 曲线
    drift_time     -- 漂移时间
    press_to_select -- 按压点击（是否启用）
    ext_dev        -- 外置设备检测
```

### 14.8 Synaptics 触摸板

Synaptics 是最广泛使用的笔记本触摸板品牌之一。现代 Synaptics 触摸板（RMI4）通过 SMBus/I2C 接口连接，由 `PSMOUSE_SYNAPTICS_SMBUS` 处理；旧式通过 PS/2 扩展协议。

SMBus 路径：`drivers/input/mouse/synaptics.c` 检测到 SMBus 能力后，会通知驱动升级到 `hid-rmi` 驱动，提供更丰富的多点触控功能。

### 14.9 鼠标驱动能力声明示例

以标准 PS/2 鼠标为例（`psmouse-base.c` 第 970-980 行）：

```c
// drivers/input/mouse/psmouse-base.c:970-980（设备能力声明）
input_set_capability(input_dev, EV_KEY, BTN_LEFT);
input_set_capability(input_dev, EV_KEY, BTN_RIGHT);
input_set_capability(input_dev, EV_REL, REL_X);
input_set_capability(input_dev, EV_REL, REL_Y);

// IntelliMouse 额外能力
if (psmouse->protocol->type >= PSMOUSE_IMPS) {
    __set_bit(BTN_MIDDLE, input_dev->keybit);
    __set_bit(REL_WHEEL, input_dev->relbit);
}

// IntelliMouse Explorer 额外能力
if (psmouse->protocol->type >= PSMOUSE_IMEX) {
    __set_bit(BTN_SIDE,  input_dev->keybit);
    __set_bit(BTN_EXTRA, input_dev->keybit);
    __set_bit(REL_HWHEEL, input_dev->relbit);
}
```

---

## 15. uinput：用户空间输入注入

### 15.1 uinput 概述

uinput 模块（`drivers/input/misc/uinput.c`）允许用户空间程序创建虚拟输入设备并向 input core 注入事件。这是实现：屏幕录制回放、辅助功能工具（如 xdotool）、虚拟键盘/鼠标、测试框架的核心机制。

```
用户空间进程
    open("/dev/uinput", O_WRONLY)
    ioctl(fd, UI_SET_EVBIT, EV_KEY)       --> 声明能力
    ioctl(fd, UI_SET_KEYBIT, KEY_A)
    ioctl(fd, UI_DEV_SETUP, &setup)       --> 配置设备信息
    ioctl(fd, UI_DEV_CREATE)              --> 在 input core 注册虚拟设备
         |
         v  (input core 创建 /dev/input/eventN)
    write(fd, &ev, sizeof(ev))            --> 注入事件
         |
         v
    Input Core --> evdev handler --> /dev/input/eventN --> 应用程序
```

### 15.2 uinput_device 结构体

```c
// drivers/input/misc/uinput.c:56-70
struct uinput_device {
    struct input_dev    *dev;           // 虚拟 input_dev
    struct mutex        mutex;          // 序列化 ioctl 操作
    enum uinput_state   state;          // 设备状态机

    wait_queue_head_t   waitq;          // 等待队列（用于 read/poll）
    unsigned char       ready;          // 是否有待读取事件
    unsigned char       head;           // 事件缓冲区写指针
    unsigned char       tail;           // 事件缓冲区读指针
    struct input_event  buff[UINPUT_BUFFER_SIZE]; // 内核->用户事件缓冲区（16项）
    unsigned int        ff_effects_max; // 最大力反馈效果数

    // 力反馈请求槽（用于 UI_BEGIN/END_FF_UPLOAD）
    struct uinput_request *requests[UINPUT_NUM_REQUESTS]; // 16 个并发请求槽
    wait_queue_head_t   requests_waitq;
    spinlock_t          requests_lock;
};
```

### 15.3 uinput 状态机

`enum uinput_state`（`uinput.c` 第 38 行）定义三个状态：

```
UIST_NEW_DEVICE        -- 刚打开 /dev/uinput，尚未配置
        |
        | ioctl(UI_SET_EVBIT / UI_SET_KEYBIT / ...)
        | ioctl(UI_DEV_SETUP)  或  write(struct uinput_user_dev)
        v
UIST_SETUP_COMPLETE    -- 已配置设备属性，等待创建
        |
        | ioctl(UI_DEV_CREATE)
        v
UIST_CREATED           -- 虚拟设备已在 input core 注册
        |
        | write(struct input_event)  -- 注入事件
        | read(struct input_event)   -- 读取发给设备的事件（EV_FF/EV_LED）
        |
        | ioctl(UI_DEV_DESTROY)  或  close(fd)
        v
(设备注销并释放)
```

### 15.4 uinput ioctl 接口

```c
// include/uapi/linux/uinput.h:63-170（主要 ioctl 定义）

// 设备生命周期控制
#define UI_DEV_CREATE   _IO(UINPUT_IOCTL_BASE, 1)   // 创建虚拟设备
#define UI_DEV_DESTROY  _IO(UINPUT_IOCTL_BASE, 2)   // 销毁虚拟设备

// 新式配置 API（推荐，内核 3.12+）
#define UI_DEV_SETUP    _IOW(UINPUT_IOCTL_BASE, 3, struct uinput_setup)
#define UI_ABS_SETUP    _IOW(UINPUT_IOCTL_BASE, 4, struct uinput_abs_setup)

// 能力声明（每个 ioctl 声明一个能力位）
#define UI_SET_EVBIT    _IOW(UINPUT_IOCTL_BASE, 100, int)  // 设置事件类型
#define UI_SET_KEYBIT   _IOW(UINPUT_IOCTL_BASE, 101, int)  // 设置按键
#define UI_SET_RELBIT   _IOW(UINPUT_IOCTL_BASE, 102, int)  // 设置相对轴
#define UI_SET_ABSBIT   _IOW(UINPUT_IOCTL_BASE, 103, int)  // 设置绝对轴
#define UI_SET_MSCBIT   _IOW(UINPUT_IOCTL_BASE, 104, int)  // 设置杂项
#define UI_SET_LEDBIT   _IOW(UINPUT_IOCTL_BASE, 105, int)  // 设置 LED
#define UI_SET_SNDBIT   _IOW(UINPUT_IOCTL_BASE, 106, int)  // 设置声音
#define UI_SET_FFBIT    _IOW(UINPUT_IOCTL_BASE, 107, int)  // 设置力反馈
#define UI_SET_PHYS     _IOW(UINPUT_IOCTL_BASE, 108, char*) // 设置物理路径
#define UI_SET_SWBIT    _IOW(UINPUT_IOCTL_BASE, 109, int)  // 设置开关
#define UI_SET_PROPBIT  _IOW(UINPUT_IOCTL_BASE, 110, int)  // 设置设备属性

// 力反馈异步处理
#define UI_BEGIN_FF_UPLOAD  _IOWR(UINPUT_IOCTL_BASE, 200, struct uinput_ff_upload)
#define UI_END_FF_UPLOAD    _IOW(UINPUT_IOCTL_BASE, 201, struct uinput_ff_upload)
#define UI_BEGIN_FF_ERASE   _IOWR(UINPUT_IOCTL_BASE, 202, struct uinput_ff_erase)
#define UI_END_FF_ERASE     _IOW(UINPUT_IOCTL_BASE, 203, struct uinput_ff_erase)

// 查询
#define UI_GET_SYSNAME(len) _IOC(_IOC_READ, UINPUT_IOCTL_BASE, 44, len) // 获取 sysfs 名
#define UI_GET_VERSION      _IOR(UINPUT_IOCTL_BASE, 45, unsigned int)   // 获取 API 版本
```

`uinput_setup` 结构体（`include/uapi/linux/uinput.h` 第 67 行）：

```c
struct uinput_setup {
    struct input_id id;       // bus/vendor/product/version
    char name[UINPUT_MAX_NAME_SIZE]; // 设备名称
    __u32 ff_effects_max;     // 最大力反馈效果数（0=不支持）
};
```

### 15.5 事件注入路径

用户空间调用 `write()` 注入 `struct input_event`，内核路径（`uinput.c` 第 615-665 行）：

```c
// drivers/input/misc/uinput.c:615-645
static ssize_t uinput_inject_events(struct uinput_device *udev,
                                    const char __user *buffer, size_t count)
{
    // 每次写入必须是 input_event 大小的整数倍
    if (count != 0 && count < input_event_size())
        return -EINVAL;

    while (count >= input_event_size()) {
        if (input_event_from_user(buffer, &event))
            return -EFAULT;

        // 时间戳合法性检查（允许偏差 UINPUT_TIMESTAMP_ALLOWED_OFFSET_SECS=10秒）
        if (event.type == EV_SYN && event.code == SYN_REPORT) {
            // 验证时间戳
        }

        // 直接调用 input_event() 注入到 input core
        input_event(udev->dev, event.type, event.code, event.value);

        buffer += input_event_size();
        count  -= input_event_size();
    }
    return retval;
}
```

### 15.6 反向事件读取（EV_FF/EV_LED 回调）

当 input core 需要向虚拟设备发送反向事件（如应用程序请求力反馈），uinput 通过 `uinput_dev_event()` 将事件写入内部环形缓冲区，用户空间通过 `read()` 读取：

```c
// drivers/input/misc/uinput.c:72-93
static int uinput_dev_event(struct input_dev *dev,
                            unsigned int type, unsigned int code, int value)
{
    struct uinput_device *udev = input_get_drvdata(dev);
    struct timespec64 ts;

    ktime_get_ts64(&ts);

    // 写入环形缓冲区（大小 UINPUT_BUFFER_SIZE=16）
    udev->buff[udev->head] = (struct input_event) {
        .input_event_sec  = ts.tv_sec,
        .input_event_usec = ts.tv_nsec / NSEC_PER_USEC,
        .type = type, .code = code, .value = value,
    };
    udev->head = (udev->head + 1) % UINPUT_BUFFER_SIZE;

    // 唤醒正在 read/poll 的用户进程
    wake_up_interruptible(&udev->waitq);
    return 0;
}
```

### 15.7 uinput 实际应用示例

以下是用 uinput 创建虚拟鼠标的完整流程（伪代码）：

```c
// 创建虚拟鼠标的典型流程
int fd = open("/dev/uinput", O_WRONLY | O_NONBLOCK);

// 1. 声明能力
ioctl(fd, UI_SET_EVBIT,  EV_KEY);
ioctl(fd, UI_SET_KEYBIT, BTN_LEFT);
ioctl(fd, UI_SET_KEYBIT, BTN_RIGHT);
ioctl(fd, UI_SET_EVBIT,  EV_REL);
ioctl(fd, UI_SET_RELBIT, REL_X);
ioctl(fd, UI_SET_RELBIT, REL_Y);
ioctl(fd, UI_SET_RELBIT, REL_WHEEL);

// 2. 配置设备
struct uinput_setup setup = {
    .name = "My Virtual Mouse",
    .id = { .bustype = BUS_USB, .vendor = 0x1234, .product = 0x5678 }
};
ioctl(fd, UI_DEV_SETUP, &setup);

// 3. 创建设备（此时 /dev/input/eventN 出现）
ioctl(fd, UI_DEV_CREATE);

// 4. 注入事件（鼠标右移 10 像素并点击左键）
struct input_event ev;
ev.type = EV_REL; ev.code = REL_X; ev.value = 10;
write(fd, &ev, sizeof(ev));
ev.type = EV_SYN; ev.code = SYN_REPORT; ev.value = 0;
write(fd, &ev, sizeof(ev));

// 5. 销毁设备
ioctl(fd, UI_DEV_DESTROY);
close(fd);
```

### 15.8 力反馈异步处理机制

当 input core 通过 `ff_device->upload()` 回调通知 uinput 上传力反馈效果时，uinput 使用请求-响应机制避免在 spinlock 临界区内阻塞：

```
内核 (event_lock 内):
    input_ff_upload() --> ff->upload()
        uinput_request_reserve_slot()   -- 分配请求槽 ID
        uinput_request_send()           -- 通知用户空间（通过 waitq）
        wait_for_completion(&request.done)  -- 等待用户空间响应

用户空间:
    poll(fd) --> 有可读数据
    ioctl(fd, UI_BEGIN_FF_UPLOAD, &upload)  -- 读取效果数据
    ... 处理效果 ...
    ioctl(fd, UI_END_FF_UPLOAD, &upload)    -- 返回处理结果

内核:
    complete(&request.done)  -- 唤醒等待的内核代码
```

---

## 16. 输入设备轮询框架

### 16.1 轮询框架概述

许多嵌入式输入设备（ADC 按键、电容按钮、轻触开关等）没有中断能力，需要周期性轮询来检测状态变化。`drivers/input/input-poller.c` 提供了统一的轮询框架，避免驱动自行管理定时器。

### 16.2 input_dev_poller 结构体

```c
// drivers/input/input-poller.c:16-25
struct input_dev_poller {
    struct delayed_work work;           // 延迟工作队列（使用系统工作队列）

    unsigned int poll_interval;         // 轮询间隔（毫秒，默认 500）
    unsigned int poll_interval_max;     // 最大轮询间隔（ms）
    unsigned int poll_interval_min;     // 最小轮询间隔（ms）

    struct input_dev *input;            // 关联的 input_dev
    void (*poll)(struct input_dev *dev); // 驱动提供的轮询函数
};
```

### 16.3 轮询 API

驱动初始化流程（`drivers/input/input-poller.c` 第 69-115 行）：

```c
// 1. 设置轮询函数（同时分配 input_dev_poller）
int input_setup_polling(struct input_dev *dev,
                        void (*poll_fn)(struct input_dev *dev));

// 2. 配置轮询参数
void input_set_poll_interval(struct input_dev *dev, unsigned int interval);
void input_set_max_poll_interval(struct input_dev *dev, unsigned int interval);
void input_set_min_poll_interval(struct input_dev *dev, unsigned int interval);

// 3. 正常注册设备（input_register_device 内部会启动轮询）
input_register_device(dev);
```

轮询工作队列回调（`input-poller.c` 第 40-53 行）：

```c
static void input_dev_poller_work(struct work_struct *work)
{
    struct input_dev_poller *poller =
        container_of(work, struct input_dev_poller, work.work);

    // 调用驱动提供的轮询函数
    poller->poll(poller->input);

    // 重新调度（实现周期轮询）
    input_dev_poller_queue_work(poller);
}
```

轮询间隔可通过 sysfs 动态调整（`input_poller_attribute_group`，`input-poller.c` 第 218 行）：

```
/sys/class/input/inputN/
    poll_interval      -- 当前轮询间隔（ms，可读写）
    poll_interval_max  -- 最大轮询间隔（ms）
    poll_interval_min  -- 最小轮询间隔（ms）
```

### 16.4 典型使用场景

ADC 按键驱动（`drivers/input/keyboard/adc-keys.c`）是轮询框架的典型用户：

```c
// 驱动初始化（典型模式）
static int adc_keys_probe(struct platform_device *pdev)
{
    // ... 初始化 ADC 通道 ...

    input_setup_polling(input, adc_keys_poll);
    input_set_poll_interval(input, ADC_KEYS_POLL_INTERVAL_MS); // 通常 60ms

    // 声明按键能力
    for each button:
        input_set_capability(input, EV_KEY, button->keycode);

    return input_register_device(input);
}

static void adc_keys_poll(struct input_dev *input)
{
    // 读取 ADC 值，映射到按键
    iio_read_channel_processed(channel, &value);
    for each button:
        input_report_key(input, button->keycode,
                         value >= button->voltage_min &&
                         value <= button->voltage_max);
    input_sync(input);
}
```

---

## 17. GPIO 按键驱动框架

### 17.1 gpio_keys 驱动概述

`drivers/input/keyboard/gpio_keys.c` 是最广泛使用的嵌入式按键驱动，通过 GPIO 引脚连接物理按键，支持中断和轮询两种模式。

### 17.2 关键数据结构

```c
// drivers/input/keyboard/gpio_keys.c:33-56
struct gpio_button_data {
    const struct gpio_keys_button *button;  // 按键配置（来自 DT 或 platform_data）
    struct input_dev *input;
    struct gpio_desc *gpiod;               // GPIO 描述符

    unsigned short *code;                  // 按键码（支持运行时修改）
    struct delayed_work work;              // 消抖工作队列
    unsigned int software_debounce;        // 软件消抖时间（ms）

    bool disabled;                         // 是否被 sysfs 禁用
    bool key_pressed;                      // 当前按下状态
    bool suspended;                        // 系统挂起时状态
};

struct gpio_keys_drvdata {
    const struct gpio_keys_platform_data *pdata;
    struct input_dev *input;
    struct mutex disable_lock;
    unsigned short *keymap;
    struct gpio_button_data data[];        // 每个按键的运行时数据
};
```

### 17.3 中断处理与消抖

GPIO 按键的核心处理逻辑（`gpio_keys.c`）：

```
硬件 GPIO 中断
    |
    v
gpio_keys_gpio_isr()
    schedule_delayed_work(&bdata->work, debounce_ms)
    |
    v  (延迟执行，消抖)
gpio_keys_gpio_work_func()
    state = gpiod_get_value_cansleep(bdata->gpiod)
    input_report_key(input, button->code, state ^ button->active_low)
    input_sync(input)
```

消抖参数来源（优先级从高到低）：
1. 硬件消抖（GPIO 控制器支持时）：通过 `gpiod_set_debounce()` 设置
2. 软件消抖：通过 DT 属性 `debounce-interval` 或 `software-debounce` 设置
3. 默认值：`GPIOD_DEBOUNCE_NONE`（无消抖）

### 17.4 设备树配置示例

```
gpio-keys {
    compatible = "gpio-keys";
    autorepeat;           /* 启用按键自动重复 */

    power-key {
        label = "Power";
        gpios = <&gpio 0 GPIO_ACTIVE_LOW>;
        linux,code = <KEY_POWER>;
        debounce-interval = <50>;  /* 50ms 消抖 */
        wakeup-source;             /* 可唤醒系统 */
    };

    volume-up {
        label = "Volume Up";
        gpios = <&gpio 1 GPIO_ACTIVE_LOW>;
        linux,code = <KEY_VOLUMEUP>;
    };
};
```

---

## 18. 设备属性（INPUT_PROP）机制

### 18.1 INPUT_PROP 概念

`INPUT_PROP_*` 属性（定义于 `include/uapi/linux/input-event-codes.h` 第 23-29 行）描述输入设备的物理特性和行为约定，帮助用户空间（特别是 libinput）正确处理设备事件。

```c
// include/uapi/linux/input-event-codes.h:23-29
#define INPUT_PROP_POINTER          0x00  // 需要指针（如鼠标、触摸板）
#define INPUT_PROP_DIRECT           0x01  // 坐标直接对应屏幕（触摸屏）
#define INPUT_PROP_BUTTONPAD        0x02  // 触摸板表面即按键（无独立按键）
#define INPUT_PROP_SEMI_MT          0x03  // 半多点触控（仅报告边界框）
#define INPUT_PROP_TOPBUTTONPAD     0x04  // 顶部有按键区域的触摸板
#define INPUT_PROP_POINTING_STICK   0x05  // 指点杆（TrackPoint）
#define INPUT_PROP_ACCELEROMETER    0x06  // 加速度计
```

### 18.2 各属性的语义

**INPUT_PROP_DIRECT vs INPUT_PROP_POINTER**：

```
INPUT_PROP_DIRECT（触摸屏）：
    触点坐标 == 屏幕坐标
    用户手指在哪里，光标就在哪里
    不需要"相对移动"计算

INPUT_PROP_POINTER（触摸板）：
    触点坐标 != 屏幕坐标
    需要将触摸运动转换为相对指针移动
    libinput 需要做速度加速、边缘滚动等处理
```

**INPUT_PROP_BUTTONPAD**：

Apple 风格的 "ClickPad" 触摸板——整个触摸板表面可以按下作为按钮，没有独立的物理按键。libinput 收到此属性后会启用"软件按键区域"逻辑（触摸板底部区域模拟左/右键）。

**INPUT_PROP_POINTING_STICK**：

标记设备为指点杆（TrackPoint/TrackBall 等），libinput 会为其应用不同的加速曲线（通常更敏感，无加速度）。

### 18.3 属性设置示例

```c
// 触摸屏驱动设置
__set_bit(INPUT_PROP_DIRECT, dev->propbit);

// input_mt_init_slots 内部自动设置（drivers/input/input-mt.c:81-82）
if (flags & INPUT_MT_DIRECT)
    __set_bit(INPUT_PROP_DIRECT, dev->propbit);
if (flags & INPUT_MT_POINTER)
    __set_bit(INPUT_PROP_POINTER, dev->propbit);

// Apple MacBook ClickPad
__set_bit(INPUT_PROP_BUTTONPAD, dev->propbit);
// 对应 HID digitizer usage HID_DG_TOUCHPAD
```

### 18.4 libinput 对 INPUT_PROP 的处理

libinput 根据 `INPUT_PROP_*` 决定设备配置：

```
设备探测时:
    EVIOCGBIT(0) 获取 evbit
    EVIOCGPROP   获取 propbit

    if (INPUT_PROP_DIRECT && EV_ABS && ABS_MT_*)
        --> 分配为 LIBINPUT_DEVICE_CAP_TOUCH
    if (INPUT_PROP_POINTER && EV_ABS && ABS_MT_*)
        --> 分配为 LIBINPUT_DEVICE_CAP_POINTER (touchpad)
    if (INPUT_PROP_POINTING_STICK)
        --> 使用 trackpoint 加速配置
    if (INPUT_PROP_BUTTONPAD)
        --> 启用软件按键区域逻辑
    if (INPUT_PROP_ACCELEROMETER)
        --> 分配为 LIBINPUT_DEVICE_CAP_TABLET_PAD（传感器）
```

---

## 19. MT 多点触控库深度分析

### 19.1 input_mt_init_slots 详解

`input_mt_init_slots()` 是触摸设备驱动初始化的核心函数，位于 `drivers/input/input-mt.c` 第 39-102 行：

```c
// drivers/input/input-mt.c:39-102
int input_mt_init_slots(struct input_dev *dev, unsigned int num_slots,
                        unsigned int flags)
{
    // 校验参数
    if (!num_slots) return 0;
    if (num_slots > 1024) return -EINVAL;   // 防止过大内存分配

    // 分配 input_mt 结构（含 num_slots 个 input_mt_slot）
    struct input_mt *mt = kzalloc_flex(*mt, slots, num_slots);

    mt->num_slots = num_slots;
    mt->flags = flags;

    // 自动注册 ABS_MT_SLOT 和 ABS_MT_TRACKING_ID 轴
    input_set_abs_params(dev, ABS_MT_SLOT, 0, num_slots - 1, 0, 0);
    input_set_abs_params(dev, ABS_MT_TRACKING_ID, 0, TRKID_MAX, 0, 0);

    // 触摸板/触摸屏：自动启用指针仿真
    if (flags & (INPUT_MT_POINTER | INPUT_MT_DIRECT)) {
        __set_bit(EV_KEY, dev->evbit);
        __set_bit(BTN_TOUCH, dev->keybit);
        // 复制 MT 坐标轴参数到单点坐标轴
        copy_abs(dev, ABS_X, ABS_MT_POSITION_X);
        copy_abs(dev, ABS_Y, ABS_MT_POSITION_Y);
        copy_abs(dev, ABS_PRESSURE, ABS_MT_PRESSURE);
    }

    // 触摸板：根据槽位数自动声明多指手势按键
    if (flags & INPUT_MT_POINTER) {
        __set_bit(BTN_TOOL_FINGER, dev->keybit);    // 1 指
        __set_bit(BTN_TOOL_DOUBLETAP, dev->keybit); // 2 指
        if (num_slots >= 3) __set_bit(BTN_TOOL_TRIPLETAP, dev->keybit);
        if (num_slots >= 4) __set_bit(BTN_TOOL_QUADTAP, dev->keybit);
        if (num_slots >= 5) __set_bit(BTN_TOOL_QUINTTAP, dev->keybit);
    }

    // INPUT_MT_TRACK：分配匈牙利算法代价矩阵（num_slots * num_slots）
    if (flags & INPUT_MT_TRACK) {
        unsigned int n2 = num_slots * num_slots;
        mt->red = kzalloc_objs(*mt->red, n2);
    }

    // 所有槽位初始化为非活跃（TRACKING_ID = -1）
    for (unsigned int i = 0; i < num_slots; i++)
        input_mt_set_value(&mt->slots[i], ABS_MT_TRACKING_ID, -1);

    mt->frame = 1;   // 帧计数从 1 开始（0 = "从未更新"）
    dev->mt = mt;
    return 0;
}
```

### 19.2 input_mt_report_slot_state 详解

驱动在每帧中为每个触点调用此函数（`input-mt.c` 第 135-162 行）：

```c
// drivers/input/input-mt.c:135-162
bool input_mt_report_slot_state(struct input_dev *dev,
                                unsigned int tool_type, bool active)
{
    struct input_mt *mt = dev->mt;
    struct input_mt_slot *slot = &mt->slots[mt->slot];

    // 更新槽位帧标记（用于 DROP_UNUSED 功能）
    slot->frame = mt->frame;

    if (!active) {
        // 触点释放：上报 TRACKING_ID = -1
        input_event(dev, EV_ABS, ABS_MT_TRACKING_ID, -1);
        return false;
    }

    // 获取当前追踪 ID
    id = input_mt_get_value(slot, ABS_MT_TRACKING_ID);

    if (id < 0)
        // 新触点：分配新的追踪 ID（循环计数器）
        id = input_mt_new_trkid(mt);

    input_event(dev, EV_ABS, ABS_MT_TRACKING_ID, id);
    input_event(dev, EV_ABS, ABS_MT_TOOL_TYPE, tool_type);

    return true;  // 返回 true 表示触点活跃
}
```

### 19.3 input_mt_sync_frame 详解

每帧结束时（在 `input_sync()` 之前）调用（`input-mt.c` 第 332-352 行）：

```c
// drivers/input/input-mt.c:332-352
void input_mt_sync_frame(struct input_dev *dev)
{
    struct input_mt *mt = dev->mt;

    // INPUT_MT_DROP_UNUSED：自动将本帧未更新的槽位标记为释放
    // 适用于不能显式告知触点离开的硬件
    if (mt->flags & INPUT_MT_DROP_UNUSED) {
        guard(spinlock_irqsave)(&dev->event_lock);
        __input_mt_drop_unused(dev, mt);
    }

    // 指针仿真：将 MT 事件转换为单点事件（ABS_X/ABS_Y/BTN_TOUCH）
    // 对触摸板（INPUT_MT_POINTER）且非半 MT 设备
    if ((mt->flags & INPUT_MT_POINTER) && !(mt->flags & INPUT_MT_SEMI_MT))
        use_count = true;
    input_mt_report_pointer_emulation(dev, use_count);

    // 递增帧计数器
    mt->frame++;
}
```

### 19.4 指针仿真（input_mt_report_pointer_emulation）

此函数（`input-mt.c` 第 196-263 行）为不支持 MT 的旧版应用程序提供单点兼容：

```c
// drivers/input/input-mt.c:196-263
void input_mt_report_pointer_emulation(struct input_dev *dev, bool use_count)
{
    // 找到最古老的活跃触点（TRACKING_ID 最小）作为"主触点"
    oldest = NULL;
    for each active slot:
        if slot tracking_id < oldest_id:
            oldest = slot

    // 用主触点的坐标更新 ABS_X/ABS_Y/ABS_PRESSURE
    if (oldest) {
        input_event(dev, EV_ABS, ABS_X,
                    input_mt_get_value(oldest, ABS_MT_POSITION_X));
        input_event(dev, EV_ABS, ABS_Y,
                    input_mt_get_value(oldest, ABS_MT_POSITION_Y));
        input_event(dev, EV_ABS, ABS_PRESSURE,
                    input_mt_get_value(oldest, ABS_MT_PRESSURE));
    }
    input_event(dev, EV_KEY, BTN_TOUCH, oldest != NULL);

    // 触摸板：用活跃触点数更新 BTN_TOOL_FINGER/DOUBLETAP/...
    if (use_count)
        input_mt_report_finger_count(dev, count);
}
```

### 19.5 匈牙利算法触点追踪

当驱动使用 `INPUT_MT_TRACK` 标志且硬件不提供稳定的触点 ID 时，`input_mt_assign_slots()` 用匈牙利算法将当前帧位置分配到槽位（`input-mt.c` 第 462-500 行）：

```
算法流程：
1. 构建代价矩阵 cost[i][j] = 触点 i 到槽位 j 的距离（欧氏距离的平方）
2. find_reduced_matrix() 对矩阵做行/列消减（拉格朗日松弛）
3 通过 input_mt_set_matrix() 将位置代价写入 mt->red[]
4. 贪心选择最小代价的分配（最优匹配）

时间复杂度：O(num_slots^3)，但实际触点数通常很小（≤10），性能可接受
```

---

## 20. Force Feedback 无内存设备支持

### 20.1 ff-memless 概述

许多消费级游戏手柄（如 Xbox 控制器、PS 手柄）的振动马达没有内置内存，不能存储多个力反馈效果。`drivers/input/ff-memless.c` 为这类设备提供内核侧的效果管理和时序控制。

### 20.2 ml_device 结构体

```c
// drivers/input/ff-memless.c（内部结构）
struct ml_device {
    void *private;                      // 驱动私有数据
    struct ml_effect_state states[FF_MEMLESS_EFFECTS]; // 效果状态
    unsigned long gain;                 // 全局增益（0-0xffff）
    struct timer_list timer;            // 效果更新定时器
    struct input_dev *dev;

    // 驱动提供的底层效果播放回调
    int (*play_effect)(struct input_dev *, void *, struct ff_effect *);
};
```

### 20.3 input_ff_create_memless 初始化

```c
// drivers/input/ff-memless.c:504-548
int input_ff_create_memless(struct input_dev *dev, void *data,
        int (*play_effect)(struct input_dev *, void *, struct ff_effect *))
{
    struct ml_device *ml = kzalloc_obj(*ml);
    ml->play_effect = play_effect;
    ml->gain = 0xffff;              // 初始增益：最大
    timer_setup(&ml->timer, ml_effect_timer, 0);

    // 自动声明 FF_GAIN 能力（无内存设备通常支持增益控制）
    set_bit(FF_GAIN, dev->ffbit);

    error = input_ff_create(dev, FF_MEMLESS_EFFECTS);

    ff = dev->ff;
    ff->upload    = ml_ff_upload;    // 效果上传：保存到 states[]
    ff->playback  = ml_ff_playback;  // 效果播放：启动/停止计时器
    ff->set_gain  = ml_ff_set_gain;  // 增益设置
    ff->destroy   = ml_ff_destroy;   // 清理

    // FF_RUMBLE 能力自动扩展为 FF_PERIODIC（通过 sine 波仿真）
    if (test_bit(FF_RUMBLE, ff->ffbit)) {
        set_bit(FF_PERIODIC, dev->ffbit);
        set_bit(FF_SINE,     dev->ffbit);
        set_bit(FF_TRIANGLE, dev->ffbit);
        set_bit(FF_SQUARE,   dev->ffbit);
    }
}
```

### 20.4 ff_device 结构体详解

`struct ff_device` 定义于 `include/linux/input.h` 第 560-580 行，是 FF 子系统的核心接口：

```c
// include/linux/input.h:560-580
struct ff_device {
    // --- 驱动实现的操作集（在 event_lock 外调用，可睡眠）---
    int  (*upload)(struct input_dev *dev, struct ff_effect *effect,
                   struct ff_effect *old);     // 上传/更新效果到硬件
    int  (*erase)(struct input_dev *dev, int effect_id); // 从硬件删除效果

    // --- 以下在 event_lock 内调用，不可睡眠 ---
    int  (*playback)(struct input_dev *dev, int effect_id, int value);
                                              // value=1 开始，value=0 停止
    void (*set_gain)(struct input_dev *dev, u16 gain);       // 0-0xffff
    void (*set_autocenter)(struct input_dev *dev, u16 magnitude); // 自动居中

    void (*destroy)(struct ff_device *);     // 释放资源

    void *private;                           // 驱动私有数据（自动随设备释放）

    unsigned long ffbit[BITS_TO_LONGS(FF_CNT)]; // 硬件真实支持的能力
                                                 // （不含仿真能力）
    struct mutex mutex;
    int max_effects;             // 同时支持的最大效果数
    struct ff_effect *effects;   // 效果数组（max_effects 项）
    struct file *effect_owners[] __counted_by(max_effects);
                                 // 效果所有者（fd 关闭时自动清理）
};
```

### 20.5 效果所有权与自动清理

`ff_device->effect_owners[]` 数组记录每个效果的所有者文件描述符。当进程关闭 evdev fd 时（`evdev_release()`），input core 自动调用 `input_ff_flush()` 清理该进程拥有的所有效果，防止僵尸效果一直振动：

```c
// drivers/input/ff-core.c（evdev_release 触发路径）
evdev_release() --> input_flush_device() --> dev->flush()
    --> input_ff_flush(dev, file)
        for each effect i in ff->effects:
            if ff->effect_owners[i] == file:
                input_ff_erase(dev, i, file)
```

---

## 21. libinput 与内核的交互

### 21.1 libinput 架构概述

libinput 是 Wayland 合成器和现代 X.Org 输入后端（libinput X driver）的标准输入处理库，负责将内核的原始 `struct input_event` 流转换为高层次的输入事件（手势、滚动、点击）。

```
内核 (/dev/input/eventN)
    raw struct input_event stream
          |
          v
    libinput
    +------------------------------------------+
    | evdev backend                             |
    |   - 设备枚举（通过 udev/libudev）          |
    |   - EVIOCGBIT 能力查询                    |
    |   - INPUT_PROP 读取                       |
    |   - 事件读取与解析                         |
    |                                           |
    | 设备配置层                                 |
    |   - 触摸板加速                             |
    |   - 自然滚动                              |
    |   - 点击方式（buttonpad/clickfinger）      |
    |   - 触摸屏手势识别                         |
    |   - TrackPoint 加速                       |
    |   - 指点杆灵敏度                           |
    |                                           |
    | 高层事件 API                               |
    |   LIBINPUT_EVENT_POINTER_MOTION            |
    |   LIBINPUT_EVENT_TOUCH_DOWN/UP/MOTION      |
    |   LIBINPUT_EVENT_GESTURE_SWIPE_*           |
    |   LIBINPUT_EVENT_KEYBOARD_KEY              |
    +------------------------------------------+
          |
          v
    Wayland compositor / X.Org xf86-input-libinput
```

### 21.2 libinput 设备探测流程

libinput 通过 udev 监听 `INPUT_MAJOR` 设备的 uevent，对每个新出现的 `/dev/input/eventN`：

```
1. open("/dev/input/eventN", O_RDONLY | O_NONBLOCK | O_CLOEXEC)

2. 读取内核能力位图：
   ioctl(fd, EVIOCGBIT(0, EV_MAX), evbits)        -- 事件类型
   ioctl(fd, EVIOCGBIT(EV_KEY, KEY_MAX), keybits) -- 按键
   ioctl(fd, EVIOCGBIT(EV_ABS, ABS_MAX), absbits) -- 绝对轴
   ioctl(fd, EVIOCGBIT(EV_REL, REL_MAX), relbits) -- 相对轴
   ioctl(fd, EVIOCGPROP(INPUT_PROP_MAX), propbits) -- 设备属性

3. 读取绝对轴参数：
   for each set bit in absbits:
       ioctl(fd, EVIOCGABS(axis), &absinfo)        -- min/max/fuzz/flat/res

4. 读取设备信息：
   ioctl(fd, EVIOCGID, &id)           -- bus/vendor/product/version
   ioctl(fd, EVIOCGNAME, name)        -- 设备名称

5. 设备分类（dispatch 确定）：
   - 触摸屏：INPUT_PROP_DIRECT + ABS_MT_*
   - 触摸板：INPUT_PROP_POINTER + ABS_MT_* 或 ABS_X/ABS_Y
   - 鼠标：EV_REL + REL_X + REL_Y
   - 键盘：EV_KEY + KEY_A~KEY_Z
   - 指点杆：INPUT_PROP_POINTING_STICK
   - 游戏手柄：BTN_GAMEPAD / ABS_X + ABS_RX
```

### 21.3 libinput 对 SYN_DROPPED 的处理

当 evdev 缓冲区溢出时，内核投递 `SYN_DROPPED` 事件，libinput 必须重新同步设备状态（`libinput` 源码 `evdev.c` 中的 `evdev_sync_device()`）：

```
收到 SYN_DROPPED 后：

1. 丢弃当前帧中已收到的所有未提交事件

2. 重新读取设备完整状态：
   ioctl(EVIOCGKEY)  -- 重新同步按键状态
   ioctl(EVIOCGABS)  -- 重新同步绝对轴值
   ioctl(EVIOCGSW)   -- 重新同步开关状态
   ioctl(EVIOCGMTSLOTS) -- 重新同步 MT 槽位

3. 与上次已知状态对比，生成合成事件（synthetic events）通知应用程序

4. 继续正常处理后续事件
```

### 21.4 libinput 的触摸板加速

libinput 使用自适应加速算法（"pointer acceleration"），核心参数：

```
速度阈值（threshold）：低于此速度时线性缩放（灵敏度低）
                        高于此速度时指数加速（快速移动时光标飞快）

加速配置（通过 libinput_device_config_accel_set_profile()）：
  LIBINPUT_CONFIG_ACCEL_PROFILE_ADAPTIVE  -- 默认，自适应加速
  LIBINPUT_CONFIG_ACCEL_PROFILE_FLAT      -- 无加速，等比例映射
  LIBINPUT_CONFIG_ACCEL_PROFILE_CUSTOM    -- 自定义加速曲线（libinput 1.19+）
```

### 21.5 libinput record/replay 调试工具

```bash
# 记录设备输入（保存为 YAML 格式）
libinput record /dev/input/event3 > touchpad-record.yaml

# 重放（模拟原始输入，通过 uinput）
libinput replay touchpad-record.yaml

# 调试模式（实时显示 libinput 解析后的事件）
libinput debug-events --verbose
```

### 21.6 EVIOCGRAB 与 Wayland 合成器

Wayland 合成器在获得焦点后通过 `EVIOCGRAB` 独占输入设备，确保原始输入事件不会被其他进程（如 X11 Server）截获：

```c
// Wayland 合成器初始化时
ioctl(evdev_fd, EVIOCGRAB, 1);  // 独占抓取

// 会话切换时（切换到 TTY）
ioctl(evdev_fd, EVIOCGRAB, 0);  // 释放抓取
```

内核侧实现（`drivers/input/evdev.c` 第 867-910 行）：当 `EVIOCGRAB` 成功后，`evdev->grab` 指向当前 client，`input_pass_values()` 中检查 `dev->grab`，将所有事件只发给独占的 handle。

---

## 22. 总结

### 22.1 架构优势

1. **彻底解耦**：驱动层只关心如何读取硬件数据并调用 `input_event()`，完全不需要了解有哪些 handler 在监听。handler 只关心事件语义，不需要了解硬件细节。

2. **自动配对**：基于能力位图的 `input_match_device_id()` 机制，驱动和 handler 注册时自动配对，无需手动绑定。

3. **多路广播**：一个设备（如内置键盘）可以同时被 evdev（应用程序）、kbd（console 处理）、leds 等多个 handler 处理，互不干扰。

4. **事件归一化**：所有硬件差异（PS/2、USB、I2C、蓝牙）被统一为相同的 `struct input_event` 格式，用户空间代码一套逻辑处理所有输入设备。

5. **锁策略精巧**：关键路径使用 spinlock+RCU，控制路径使用 mutex，实现高性能的同时保证并发安全。

6. **可扩展性**：通过 `INPUT_PROP_*`、`input_dev_poller`、`ff_device`、MT 协议等机制，子系统可以适应从简单 GPIO 按键到复杂触摸屏的各种输入设备。

### 22.2 关键数据结构关系

```
input_dev_list
    |
    +-- input_dev (键盘)
    |       evbit = {EV_KEY, EV_MSC, EV_LED, EV_REP}
    |       keybit = {KEY_A, KEY_B, ..., KEY_ENTER, ...}
    |       h_list:
    |           +-- input_handle (d_node) <--> evdev_handler (h_node)
    |               private = struct evdev
    |                   client_list:
    |                       +-- evdev_client (fd=3) [ring buffer 512 events]
    |                       +-- evdev_client (fd=7) [ring buffer 512 events]
    |           +-- input_handle (d_node) <--> kbd_handler (h_node)
    |
    +-- input_dev (触摸屏)
    |       evbit = {EV_ABS, EV_KEY}
    |       propbit = {INPUT_PROP_DIRECT}
    |       absbit = {ABS_MT_SLOT, ABS_MT_TRACKING_ID, ABS_MT_POSITION_X, ...}
    |       mt --> input_mt (num_slots=10, frame=N)
    |              slots[0..9]: {abs[], frame, key}
    |       h_list:
    |           +-- input_handle <--> evdev_handler
    |
    +-- input_dev (虚拟鼠标/uinput)
    |       evbit = {EV_REL, EV_KEY}
    |       private = struct uinput_device
    |           buff[16]   -- 反向事件缓冲区（EV_LED/EV_FF）
    |
    +-- input_dev (游戏手柄)
            evbit = {EV_KEY, EV_ABS, EV_FF}
            ff --> ff_device
                   max_effects = 16
                   effects[0..15]: struct ff_effect
                   upload/playback/set_gain 回调
                   effect_owners[0..15]: struct file *

input_handler_list
    |
    +-- evdev_handler
    |       id_table = 匹配任何有 EV_KEY/EV_REL/EV_ABS 的设备
    |       connect = evdev_connect
    |       events  = evdev_events
    |
    +-- kbd_handler
    +-- joydev_handler
    +-- mousedev_handler
    +-- leds_handler (passive_observer=true)
```

### 22.3 完整事件路径速查

```
硬件设备
    |
    | 电信号/USB 包/I2C 数据
    v
驱动中断处理（如 atkbd_receive_byte / usbhid_irq）
    |
    | input_report_key/rel/abs() + input_sync()
    v
input_event()  [event_lock spinlock]
    |
    v
input_handle_event() -> input_get_disposition() -> input_event_dispose()
    |                      能力检查/状态更新          写入 vals[] 缓冲区
    | SYN_REPORT -> input_pass_values()
    v
[RCU read lock]
handle->handle_events()  --> evdev_events()
    |                            |
    |                            v
    |                       evdev_pass_values() -> __pass_event()
    |                           client->buffer[head++] = input_event
    |                           wake_up_interruptible_poll()
    v
[RCU read unlock]
    |
    v
用户空间 read("/dev/input/eventN") -> struct input_event
    |
    v
libinput / X11 / SDL / 应用程序
```

### 22.4 关键源码位置速查

| 功能 | 文件 | 关键行号 |
|------|------|---------|
| `struct input_dev` 定义 | `include/linux/input.h` | 137-212 |
| `struct input_handler` 定义 | `include/linux/input.h` | 315-337 |
| `struct input_handle` 定义 | `include/linux/input.h` | 356-371 |
| `struct ff_device` 定义 | `include/linux/input.h` | 560-580 |
| `input_event()` 入口 | `drivers/input/input.c` | 391-398 |
| `input_get_disposition()` | `drivers/input/input.c` | 208-316 |
| `input_pass_values()` | `drivers/input/input.c` | 111-147 |
| `input_attach_handler()` | `drivers/input/input.c` | 985-1000 |
| `input_match_device_id()` | `drivers/input/input.c` | 934-967 |
| `input_defuzz_abs_event()` | `drivers/input/input.c` | 71-85 |
| `input_set_abs_params()` | `drivers/input/input.c` | 455-473 |
| `input_open_device()` | `drivers/input/input.c` | 578-620 |
| `struct evdev`/`evdev_client` | `drivers/input/evdev.c` | 28-54 |
| `evdev_connect()` | `drivers/input/evdev.c` | 1334-1397 |
| `evdev_events()` | `drivers/input/evdev.c` | 291-311 |
| `__pass_event()` | `drivers/input/evdev.c` | 214-242 |
| `evdev_read()` | `drivers/input/evdev.c` | 556-605 |
| `evdev_fops` | `drivers/input/evdev.c` | 1290-1302 |
| `struct input_event` | `include/uapi/linux/input.h` | 28-47 |
| `struct input_absinfo` | `include/uapi/linux/input.h` | 93-100 |
| IOCTL 定义 | `include/uapi/linux/input.h` | 132-244 |
| EV_* 事件类型 | `include/uapi/linux/input-event-codes.h` | 39-52 |
| KEY_* 按键码 | `include/uapi/linux/input-event-codes.h` | 76-200 |
| INPUT_PROP_* 定义 | `include/uapi/linux/input-event-codes.h` | 23-29 |
| `struct hid_device` | `include/linux/hid.h` | 640-730 |
| `struct hid_field` | `include/linux/hid.h` | 523-551 |
| `struct hid_report` | `include/linux/hid.h` | 563-579 |
| `hid_register_report()` | `drivers/hid/hid-core.c` | 84-115 |
| `struct input_mt` | `include/linux/input/mt.h` | 44-52 |
| `struct input_mt_slot` | `include/linux/input/mt.h` | 28-32 |
| `input_mt_init_slots()` | `drivers/input/input-mt.c` | 39-102 |
| `input_mt_report_slot_state()` | `drivers/input/input-mt.c` | 135-162 |
| `input_mt_sync_frame()` | `drivers/input/input-mt.c` | 332-352 |
| `input_mt_assign_slots()` | `drivers/input/input-mt.c` | 462-500 |
| `input_mt_report_pointer_emulation()` | `drivers/input/input-mt.c` | 196-263 |
| `struct atkbd` | `drivers/input/keyboard/atkbd.c` | 202-240 |
| `atkbd_receive_byte()` | `drivers/input/keyboard/atkbd.c` | 442-581 |
| `atkbd_set2_keycode[]` | `drivers/input/keyboard/atkbd.c` | 78-107 |
| `atkbd_set_leds()` | `drivers/input/keyboard/atkbd.c` | 607-630 |
| `struct psmouse` | `drivers/input/mouse/psmouse.h` | 89-131 |
| `enum psmouse_type` | `drivers/input/mouse/psmouse.h` | 48-73 |
| `psmouse_process_byte()` | `drivers/input/mouse/psmouse-base.c` | 154-241 |
| `psmouse_report_standard_motion()` | `drivers/input/mouse/psmouse-base.c` | 133-142 |
| `trackpoint_detect()` | `drivers/input/mouse/trackpoint.c` | 396-430 |
| `struct uinput_device` | `drivers/input/misc/uinput.c` | 56-70 |
| `uinput_inject_events()` | `drivers/input/misc/uinput.c` | 615-645 |
| `uinput_dev_event()` | `drivers/input/misc/uinput.c` | 72-93 |
| `UI_DEV_SETUP` / `UI_SET_EVBIT` | `include/uapi/linux/uinput.h` | 100-147 |
| `input_ff_upload()` | `drivers/input/ff-core.c` | 91-159 |
| `compat_effect()` | `drivers/input/ff-core.c` | 50-83 |
| `input_ff_create_memless()` | `drivers/input/ff-memless.c` | 504-548 |
| `struct input_dev_poller` | `drivers/input/input-poller.c` | 16-25 |
| `input_setup_polling()` | `drivers/input/input-poller.c` | 69-93 |
| `input_set_poll_interval()` | `drivers/input/input-poller.c` | 106-111 |

---

*由 Claude Code 分析生成*

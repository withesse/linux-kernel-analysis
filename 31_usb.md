# Linux USB 子系统深度解析

> 基于 Linux Kernel 源码深度分析（kernel 6.x）
> 主要路径：`drivers/usb/` | `include/linux/usb.h` | `include/linux/usb/gadget.h`

---

## 目录

1. [USB 协议基础](#1-usb-协议基础)
2. [内核数据结构体系](#2-内核数据结构体系)
3. [描述符体系与解析](#3-描述符体系与解析)
4. [设备枚举流程](#4-设备枚举流程)
5. [URB：USB Request Block](#5-urburb-usb-request-block)
6. [xHCI 主机控制器驱动](#6-xhci-主机控制器驱动)
7. [USB Gadget 框架](#7-usb-gadget-框架)
8. [USB 电源管理](#8-usb-电源管理)
9. [USB 调试工具](#9-usb-调试工具)
10. [drivers/usb/ 目录全览](#10-driverusb-目录全览)

---

## 1. USB 协议基础

### 1.1 USB 协议层次

USB（Universal Serial Bus）采用分层协议栈设计，从物理介质到应用共分四层：

```
+--------------------------------------------------+
|  应用层 (Application Layer)                      |
|  USB Class Drivers: HID / MSC / CDC / Audio ...  |
+--------------------------------------------------+
|  协议层 (Protocol Layer)                         |
|  Control / Bulk / Interrupt / Isochronous 传输   |
|  描述符解析、端点管理、配置选择                  |
+--------------------------------------------------+
|  链路层 (Link Layer)                             |
|  事务 (Transaction): SETUP / DATA / STATUS       |
|  令牌包 / 数据包 / 握手包                        |
+--------------------------------------------------+
|  物理层 (Physical Layer)                         |
|  差分信号 D+/D-，NRZI 编码，位填充              |
|  USB 2.0: 半双工; USB 3.x: 全双工 SuperSpeed     |
+--------------------------------------------------+
```

USB 是一种主从（Host-Device）总线：Host 负责发起所有事务，Device 只能响应。Hub 作为集线器扩展拓扑，最多支持 5 级级联，理论上一条总线可接 127 个设备（地址 1～127，0 为默认地址）。

### 1.2 USB 速度等级（LS/FS/HS/SS/SS+）

| 速度标准 | 缩写 | 最大带宽 | 协议版本 | 物理线缆 |
|---------|------|---------|---------|---------|
| Low Speed | LS | 1.5 Mbps | USB 1.0/1.1 | 2线差分 |
| Full Speed | FS | 12 Mbps | USB 1.0/1.1 | 2线差分 |
| High Speed | HS | 480 Mbps | USB 2.0 | 2线差分 |
| SuperSpeed | SS | 5 Gbps | USB 3.0/3.1 Gen1 | 2+5线 |
| SuperSpeed+ | SS+ | 10 Gbps / 20 Gbps | USB 3.1 Gen2 / 3.2 | 2+5线 |

在内核中，速度由枚举类型 `usb_device_speed` 表示（定义在 `include/uapi/linux/usb/ch9.h`）：

```c
enum usb_device_speed {
    USB_SPEED_UNKNOWN = 0,
    USB_SPEED_LOW,         /* usb 1.1 */
    USB_SPEED_FULL,        /* usb 1.1 */
    USB_SPEED_HIGH,        /* usb 2.0 */
    USB_SPEED_WIRELESS,    /* wireless (usb 2.5) */
    USB_SPEED_SUPER,       /* usb 3.0 */
    USB_SPEED_SUPER_PLUS,  /* usb 3.1 */
};
```

USB 3.2 的双通道（dual-lane）模式在 `usb_device` 结构中以 `rx_lanes`/`tx_lanes` 字段体现（`include/linux/usb.h:664`）：

```c
// include/linux/usb.h:663
unsigned int  rx_lanes;   /* USB 3.2 双通道接收数 */
unsigned int  tx_lanes;   /* USB 3.2 双通道发送数 */
enum usb_ssp_rate  ssp_rate;   /* SuperSpeed Plus 速率 */
```

USB 3.x 引入了链路状态机（U0～U3），其中：
- **U0**：活跃传输
- **U1/U2**：浅睡眠，Host 或 Device 均可发起退出
- **U3**：深度睡眠（类似 suspend），需 Resume 信号唤醒

```
U0 (Active)
  |  inactivity timer
  v
U1 (Fast Suspend)  <-- host/device initiated
  |  deeper timeout
  v
U2 (Slow Suspend)  <-- host/device initiated
  |  system suspend / user request
  v
U3 (Suspend)       <-- host only
```

### 1.3 四种传输类型

USB 定义了四种端到端传输类型，分别适用于不同的数据特征：

#### 1.3.1 控制传输（Control Transfer）

控制传输用于设备配置与管理，是唯一在所有 USB 设备上强制存在的传输类型（端点 0）。

事务序列：

```
Host                              Device
 |                                  |
 |--[SETUP Token]------------------>|
 |--[DATA0: 8字节 Setup Packet]---->|
 |<-[ACK]---------------------------|
 |                                  |
 |--[IN/OUT Token]----------------->|  (Data Stage, 可选)
 |<-[DATAx: 数据]------------------|
 |--[ACK]-------------------------->|
 |                                  |
 |--[IN/OUT Token: Status Stage]--->|
 |<-[DATA1: 0字节]-----------------|
 |--[ACK]-------------------------->|
```

最大包大小：LS=8B, FS=8/16/32/64B, HS=64B, SS=512B。

#### 1.3.2 批量传输（Bulk Transfer）

大数据量、无实时性保证（U 盘、打印机）。使用尽力而为（best-effort）方式占用剩余带宽。支持错误重传，可靠性高。

- FS 最大包：64B
- HS 最大包：512B
- SS 最大包：1024B

USB 3.0 批量端点还引入了 **Streams** 机制（最多 65535 个流），允许在单个端点上复用多条数据流，提升并行度（UAS 协议 xHCI 驱动利用此特性）。

#### 1.3.3 中断传输（Interrupt Transfer）

周期性轮询，保证最大延迟（键盘、鼠标、HID 设备）。由 Host 按固定间隔发起 IN 令牌，Device 可 NAK 表示无数据。

- 轮询间隔：FS/LS 1～255 ms，HS/SS 125µs～4096ms（对数编码）

#### 1.3.4 同步传输（Isochronous Transfer）

等时传输，保证带宽与周期性，但无重传（音视频流）。每帧（FS: 1ms，HS: 125µs）必须发送固定量数据，无握手包。

- HS 同步端点：一个 microframe 内最多 3 个事务（mult=0/1/2）
- SS 同步端点：通过 SS companion descriptor 中的 `mult` 字段扩展

### 1.4 端点（Endpoint）与管道（Pipe）

**端点**是 Device 上的数据源或目的地，具有固定地址和传输类型。每个设备最多 16 个 IN 端点 + 16 个 OUT 端点，端点 0 固定为双向控制端点。

端点地址格式（`bEndpointAddress`）：
```
Bit[7]:   方向 (1=IN, 0=OUT)
Bit[6:4]: 保留
Bit[3:0]: 端点号 (0~15)
```

**管道（Pipe）**是内核中描述 Host ↔ Device 端点通信路径的抽象。内核用一个 32 位整数编码管道信息（`usb_rcvctrlpipe()`、`usb_sndbulkpipe()` 等宏）。

```
pipe 编码格式：
Bit[31]    = 方向 (0=OUT, 1=IN)
Bit[30]    = 类型 bit1
Bit[29]    = 类型 bit0
Bit[8:14]  = 设备地址
Bit[15:18] = 端点号
```

### 1.5 USB 拓扑结构

```
                    [Host Controller (xHCI/EHCI/OHCI)]
                           |
                    [Root Hub]
                    /    |    \
                [Hub1] [Dev1] [Dev2]
                /    \
            [Dev3]  [Hub2]
                    /    \
                [Dev4]  [Dev5]
```

Hub 扮演信号中继与帧分发角色。FS/LS 设备连接到 HS Hub 时，Hub 内部 **Transaction Translator (TT)** 负责速度转换，将 HS 上的 split transaction 转为 FS/LS 事务。

---

## 2. 内核数据结构体系

USB 子系统的数据结构形成严格的层次关系，其组织如下：

```
usb_bus
  └── usb_device (root_hub)
        └── usb_device (child)
              ├── usb_host_config [0..N]
              │     └── usb_interface [0..M]
              │           ├── usb_host_interface (altsetting[0])
              │           │     └── usb_host_endpoint [0..K]
              │           └── usb_host_interface (altsetting[1])
              └── usb_host_endpoint ep0 (control)
```

### 2.1 `struct usb_device`

定义于 `include/linux/usb.h:658`，是 USB 设备在内核中的完整表示：

```c
// include/linux/usb.h:658
struct usb_device {
    int         devnum;         /* 设备地址 1~127 */
    char        devpath[16];    /* 拓扑路径，如 "1.2.3" */
    u32         route;          /* xHCI Route String */
    enum usb_device_state   state;    /* 设备状态 */
    enum usb_device_speed   speed;    /* 设备速度 */
    unsigned int  rx_lanes;     /* USB 3.2 RX 通道数 */
    unsigned int  tx_lanes;     /* USB 3.2 TX 通道数 */
    enum usb_ssp_rate  ssp_rate;

    struct usb_tt    *tt;       /* Transaction Translator */
    int              ttport;

    unsigned int toggle[2];     /* 每端点的 data toggle 位 */

    struct usb_device      *parent;   /* 父 Hub */
    struct usb_bus         *bus;      /* 所在总线 */
    struct usb_host_endpoint ep0;     /* 控制端点 0 */

    struct device          dev;       /* 驱动模型设备 */
    struct usb_device_descriptor  descriptor;  /* 设备描述符 */
    struct usb_host_bos   *bos;       /* BOS 描述符集 */
    struct usb_host_config *config;   /* 所有配置描述符 */
    struct usb_host_config *actconfig; /* 当前激活配置 */
    struct usb_host_endpoint *ep_in[16];   /* IN 端点数组 */
    struct usb_host_endpoint *ep_out[16];  /* OUT 端点数组 */

    char **rawdescriptors;      /* 每配置的原始描述符缓存 */
    unsigned short bus_mA;      /* 总线可提供的电流 (mA) */
    u8   portnum;               /* 在父 Hub 上的端口号 */
    u8   level;                 /* USB Hub 层级深度 */
    u8   devaddr;               /* xHCI 分配的设备地址 */

    /* 状态位标志 */
    unsigned can_submit:1;
    unsigned persist_enabled:1;
    unsigned reset_in_progress:1;
    unsigned have_langid:1;
    unsigned authorized:1;
    unsigned lpm_capable:1;
    unsigned usb2_hw_lpm_capable:1;
    unsigned usb3_lpm_u1_enabled:1;
    unsigned usb3_lpm_u2_enabled:1;

    char *product;       /* iProduct 字符串 */
    char *manufacturer;  /* iManufacturer 字符串 */
    char *serial;        /* iSerialNumber 字符串 */

    int maxchild;        /* 若为 Hub，最大端口数 */
    u32 quirks;          /* 设备特殊处理标志 */
    atomic_t urbnum;     /* 已提交 URB 计数 */

    int slot_id;         /* xHCI 分配的 Slot ID */
    struct usb2_lpm_parameters l1_params;
    struct usb3_lpm_parameters u1_params;
    struct usb3_lpm_parameters u2_params;
    unsigned lpm_disable_count;
    u16 hub_delay;
    enum usb_link_tunnel_mode tunnel_mode;  /* USB4 隧道模式 */
};
```

**关键字段解析**：

- `devnum`：USB 总线地址（1～127），由 `usb_bus.devmap` 位图分配
- `route`：USB 3.x Route String，用于 xHCI 的 Slot Context，标识设备在拓扑中的位置（每 4 bit 表示一个 Hub 端口号）
- `toggle[2]`：每端点的 Data Toggle 状态，`toggle[0]` 对应 IN 方向，`toggle[1]` 对应 OUT 方向；批量和中断传输用此实现错误检测
- `ep0`：内嵌的控制端点，不在配置描述符中列出，始终可用
- `ep_in[16]`/`ep_out[16]`：快速查找端点的指针数组，由枚举时的描述符解析填充
- `quirks`：设备特殊 quirk 标志，处理不符合规范的设备（如 `USB_QUIRK_RESET_RESUME`、`USB_QUIRK_NO_LPM` 等）

### 2.2 `struct usb_bus`

定义于 `include/linux/usb.h:448`，代表一条 USB 总线（一个 Host Controller 管理一条总线）：

```c
// include/linux/usb.h:448
struct usb_bus {
    struct device *controller;       /* Host Controller 设备 */
    struct device *sysdev;
    int  busnum;                     /* 总线编号 */
    const char *bus_name;
    u8   otg_port;
    DECLARE_BITMAP(devmap, 128);     /* 设备地址分配位图 */
    struct usb_device *root_hub;     /* 根 Hub */

    int bandwidth_allocated;         /* 已分配周期性带宽 (µs/frame) */
    int bandwidth_int_reqs;          /* 中断传输请求数 */
    int bandwidth_isoc_reqs;         /* 同步传输请求数 */
    unsigned resuming_ports;

#if defined(CONFIG_USB_MON)
    struct mon_bus *mon_bus;         /* usbmon 监控 */
    int monitored;
#endif
};
```

### 2.3 `struct usb_host_endpoint`

定义于 `include/linux/usb.h:67`，是端点在主机侧的完整表示：

```c
// include/linux/usb.h:67
struct usb_host_endpoint {
    struct usb_endpoint_descriptor          desc;
    struct usb_ss_ep_comp_descriptor        ss_ep_comp;
    struct usb_ssp_isoc_ep_comp_descriptor  ssp_isoc_ep_comp;
    struct usb_eusb2_isoc_ep_comp_descriptor eusb2_isoc_ep_comp;
    struct list_head    urb_list;   /* 排队中的 URB 链表 */
    void               *hcpriv;    /* HCD 私有数据（如 xHCI QH 指针）*/
    struct ep_device   *ep_dev;    /* sysfs 端点设备 */

    unsigned char *extra;          /* 额外描述符 */
    int extralen;
    int enabled;
    int streams;                   /* USB 3.0 流数量 */
};
```

`hcpriv` 字段在不同 HCD 中含义不同：xHCI 中指向 `xhci_virt_ep` 结构，EHCI 中指向 QH（Queue Head）。

### 2.4 `struct usb_interface`

定义于 `include/linux/usb.h:243`，代表 USB 设备的一个接口（功能单元）：

```c
// include/linux/usb.h:243
struct usb_interface {
    struct usb_host_interface *altsetting;      /* 所有备用设置数组 */
    struct usb_host_interface *cur_altsetting;  /* 当前备用设置 */
    unsigned num_altsetting;

    struct usb_interface_assoc_descriptor *intf_assoc;

    int minor;                          /* 分配的次设备号 */
    enum usb_interface_condition condition; /* 绑定状态 */

    /* 状态位 */
    unsigned sysfs_files_created:1;
    unsigned ep_devs_created:1;
    unsigned unregistering:1;
    unsigned needs_remote_wakeup:1;
    unsigned needs_altsetting0:1;
    unsigned needs_binding:1;
    unsigned resetting_device:1;
    unsigned authorized:1;

    enum usb_wireless_status wireless_status;
    struct work_struct wireless_status_work;

    struct device     dev;        /* 驱动模型设备节点 */
    struct device    *usb_dev;
    struct work_struct reset_ws;
};
```

`condition` 的状态机：

```
USB_INTERFACE_UNBOUND
        |  probe() 开始
        v
USB_INTERFACE_BINDING
        |  probe() 成功
        v
USB_INTERFACE_BOUND
        |  disconnect() 开始
        v
USB_INTERFACE_UNBINDING
        |  disconnect() 完成
        v
USB_INTERFACE_UNBOUND
```

### 2.5 `struct usb_host_interface`

定义于 `include/linux/usb.h:83`，代表一个接口的某个备用设置（altsetting）：

```c
// include/linux/usb.h:83
struct usb_host_interface {
    struct usb_interface_descriptor  desc;
    int extralen;
    unsigned char *extra;
    struct usb_host_endpoint *endpoint;  /* 该设置的端点数组 */
    char *string;       /* iInterface 字符串 */
};
```

接口驱动通过 `usb_set_interface(dev, ifnum, altsetting)` 切换备用设置，常用于切换同步端点的带宽分配（如 USB 声卡在静音时使用 altsetting 0 释放同步带宽）。

### 2.6 `struct usb_driver`

定义于 `include/linux/usb.h:1238`，是接口驱动的注册结构：

```c
// include/linux/usb.h:1238
struct usb_driver {
    const char *name;

    int (*probe)(struct usb_interface *intf,
                 const struct usb_device_id *id);
    void (*disconnect)(struct usb_interface *intf);
    int (*unlocked_ioctl)(struct usb_interface *intf,
                          unsigned int code, void *buf);
    int (*suspend)(struct usb_interface *intf, pm_message_t message);
    int (*resume)(struct usb_interface *intf);
    int (*reset_resume)(struct usb_interface *intf);
    int (*pre_reset)(struct usb_interface *intf);
    int (*post_reset)(struct usb_interface *intf);
    void (*shutdown)(struct usb_interface *intf);

    const struct usb_device_id *id_table;
    const struct attribute_group **dev_groups;

    struct usb_dynids dynids;
    struct device_driver driver;
    unsigned int no_dynamic_id:1;
    unsigned int supports_autosuspend:1;
    unsigned int disable_hub_initiated_lpm:1;
    unsigned int soft_unbind:1;
};
```

与 `usb_driver`（接口驱动）对应，`struct usb_device_driver`（`include/linux/usb.h:1300`）绑定到 `usb_device` 而非 `usb_interface`，主要用于 USB hub 驱动和 generic 驱动。

```c
// include/linux/usb.h:1300
struct usb_device_driver {
    const char *name;
    bool (*match)(struct usb_device *udev);
    int (*probe)(struct usb_device *udev);
    void (*disconnect)(struct usb_device *udev);
    int (*suspend)(struct usb_device *udev, pm_message_t message);
    int (*resume)(struct usb_device *udev, pm_message_t message);
    int (*choose_configuration)(struct usb_device *udev);
    const struct attribute_group **dev_groups;
    struct device_driver driver;
    const struct usb_device_id *id_table;
    unsigned int supports_autosuspend:1;
    unsigned int generic_subclass:1;
};
```

---

## 3. 描述符体系与解析

### 3.1 描述符层次结构

USB 描述符是设备自描述机制的核心，从 Device 到 Endpoint 形成四级树状结构：

```
Device Descriptor (18 bytes)
  ├── bDescriptorType = 0x01
  ├── bDeviceClass / bDeviceSubClass / bDeviceProtocol
  ├── bMaxPacketSize0  (ep0 最大包大小)
  ├── idVendor / idProduct / bcdDevice
  └── bNumConfigurations
        |
        v
Configuration Descriptor (9 bytes)
  ├── bDescriptorType = 0x02
  ├── wTotalLength     (该配置所有描述符总长)
  ├── bNumInterfaces
  ├── bConfigurationValue
  └── bmAttributes / bMaxPower
        |
        v
Interface Descriptor (9 bytes)
  ├── bDescriptorType = 0x04
  ├── bInterfaceNumber / bAlternateSetting
  ├── bNumEndpoints
  └── bInterfaceClass / bInterfaceSubClass / bInterfaceProtocol
        |
        v
Endpoint Descriptor (7 bytes, SS: +6 bytes companion)
  ├── bDescriptorType = 0x05
  ├── bEndpointAddress   (方向 + 端点号)
  ├── bmAttributes       (传输类型)
  ├── wMaxPacketSize
  └── bInterval
```

### 3.2 BOS 描述符集

USB 3.x 引入 Binary device Object Store（BOS）描述符，聚合多个设备级能力描述符：

```c
// include/linux/usb.h:426
struct usb_host_bos {
    struct usb_bos_descriptor        *desc;
    struct usb_ext_cap_descriptor    *ext_cap;    /* USB 2.0 扩展能力 */
    struct usb_ss_cap_descriptor     *ss_cap;     /* SuperSpeed 能力 */
    struct usb_ssp_cap_descriptor    *ssp_cap;    /* SuperSpeed+ 能力 */
    struct usb_ss_container_id_descriptor *ss_id;
    struct usb_ptm_cap_descriptor    *ptm_cap;    /* 精确定时测量 */
};
```

BOS 通过 `GET_DESCRIPTOR(BOS)` 请求获取，在 `hub_port_init()` 后的枚举流程中调用。

### 3.3 描述符解析流程

内核在 `drivers/usb/core/config.c` 中完成描述符的解析与内核结构构建：

```
usb_get_configuration()
  └── usb_parse_configuration()
        ├── usb_parse_interface_descriptor()
        │     ├── usb_parse_endpoint()
        │     └── 处理 extra descriptors
        └── 处理 IAD (Interface Association Descriptor)
```

解析结果存储在 `usb_host_config` 的 `intf_cache[]` 数组中，`usb_interface` 的 `altsetting[]` 数组由此填充。

---

## 4. 设备枚举流程

### 4.1 枚举总体时序

```
Hub IRQ (Port Change)
    |
    v
hub_event() [drivers/usb/core/hub.c]
    |
    v
hub_port_connect_change()
    |
    v
hub_port_connect()
    |
    ├── usb_alloc_dev()    -- 分配 usb_device
    |
    ├── hub_port_init()    -- 复位 + 获取描述符 + 设置地址
    |       |
    |       ├── hub_port_reset()          -- USB Reset（50ms）
    |       ├── GET_DESCRIPTOR (8 bytes)  -- 获取 ep0 maxpacket
    |       ├── SET_ADDRESS               -- 分配设备地址
    |       └── GET_DESCRIPTOR (full)     -- 完整设备描述符
    |
    ├── usb_new_device()
    |       |
    |       ├── usb_enumerate_device()
    |       |     ├── usb_get_configuration()   -- 获取配置描述符
    |       |     ├── usb_get_bos_descriptor()  -- 获取 BOS
    |       |     └── usb_choose_configuration()
    |       |
    |       ├── usb_set_configuration()    -- SET_CONFIGURATION
    |       └── device_add()               -- 注册到驱动模型
    |
    └── usb_probe_interface()   -- 匹配并加载接口驱动
```

### 4.2 `hub_port_init()` 详解

`hub_port_init()` 定义于 `drivers/usb/core/hub.c:4902`，是设备枚举最核心的函数：

```c
// drivers/usb/core/hub.c:4902
hub_port_init(struct usb_hub *hub, struct usb_device *udev,
              int port1, int retry_counter,
              struct usb_device_descriptor *dev_descr)
```

函数内部流程分为以下阶段：

**阶段一：端口复位**

```c
// hub.c:4939
retval = hub_port_reset(hub, port1, udev, delay, false);
```

复位信号持续时间（`delay`）：
- 根 Hub 端口：`HUB_ROOT_RESET_TIME`（60ms）
- 普通 Hub 端口：`HUB_SHORT_RESET_TIME`（10ms）
- LS 设备：`HUB_LONG_RESET_TIME`（200ms，补偿 LS 时序问题）

复位后，从端口状态寄存器读取实际连接速度：

```c
// hub.c:4958~4979
switch (udev->speed) {
case USB_SPEED_SUPER_PLUS:
case USB_SPEED_SUPER:
    udev->ep0.desc.wMaxPacketSize = cpu_to_le16(512);
    break;
case USB_SPEED_HIGH:
    udev->ep0.desc.wMaxPacketSize = cpu_to_le16(64);
    break;
case USB_SPEED_FULL:
    udev->ep0.desc.wMaxPacketSize = cpu_to_le16(64); /* 后续修正 */
    break;
case USB_SPEED_LOW:
    udev->ep0.desc.wMaxPacketSize = cpu_to_le16(8);
    break;
}
```

**阶段二：获取设备描述符**

采用新方案（`do_new_scheme = true`，模仿 Windows 行为）先发 64 字节的 GET_DESCRIPTOR，从响应中提取 `bMaxPacketSize0` 后再重置；旧方案先 SET_ADDRESS 再读 8 字节描述符。

**阶段三：分配设备地址**

```c
// hub.c 内
retval = hub_set_address(udev, devnum);
// -> usb_control_msg(..., USB_REQ_SET_ADDRESS, ...)
```

### 4.3 驱动绑定：`usb_probe_interface()`

设备注册到驱动模型后，driver core 为每个 `usb_interface` 调用 `usb_probe_interface()`（`drivers/usb/core/driver.c`）：

```
device_add(usb_interface)
    |
    v
bus_probe_device()
    |
    v
really_probe()
    |
    v
usb_probe_interface()    [drivers/usb/core/driver.c]
    ├── id = usb_match_id(intf, driver->id_table)
    ├── intf->condition = USB_INTERFACE_BINDING
    ├── driver->probe(intf, id)   <-- 调用具体驱动 probe
    └── intf->condition = USB_INTERFACE_BOUND
```

`usb_match_id()` 基于 `usb_device_id` 结构逐字段匹配：VendorID/ProductID、设备类、接口类、接口协议等，支持通配符匹配。

### 4.4 完整枚举时序 ASCII 图

```
    Host                 Hub                Device (新插入)
     |                   |                    |
     |  Hub IRQ (C_PORT_CONNECTION=1)         |
     |<------------------+                    |
     |                   |                    |
     |--GET_PORT_STATUS->|                    |
     |<--[PORT_STATUS]---|                    |
     |                   |                    |
     |--SET_PORT_FEATURE(PORT_RESET)-------->|
     |                   |--[USB Reset 10ms]->|
     |<--Hub IRQ (C_PORT_RESET=1)------------|
     |                   |                    |
     |--GET_PORT_STATUS->|                    |
     |<--[speed detect]--|                    |
     |                   |                    |
     |===== hub_port_init() 开始 ============|
     |                   |                    |
     |--[SETUP: GET_DESCRIPTOR(8B, addr=0)]->|
     |<--[DATA: partial DevDesc]-------------|
     |   (获取 bMaxPacketSize0)              |
     |                   |                    |
     |--[SETUP: SET_ADDRESS(devnum=5)]------>|
     |<--[STATUS: ACK]----------------------|
     |   udev->devnum = 5                    |
     |                   |                    |
     |--[SETUP: GET_DESCRIPTOR(18B, addr=5)]>|
     |<--[DATA: full DevDesc]----------------|
     |   idVendor=0x1234, idProduct=0x5678  |
     |                   |                    |
     |===== usb_new_device() 开始 ===========|
     |                   |                    |
     |--[SETUP: GET_DESCRIPTOR(Config)]----->|
     |<--[DATA: ConfigDesc + IfDesc + EpDesc]|
     |                   |                    |
     |--[SETUP: GET_DESCRIPTOR(BOS)]-------->|
     |<--[DATA: BOS + SS_CAP + ...]---------|
     |                   |                    |
     |--[SETUP: SET_CONFIGURATION(1)]------->|
     |<--[STATUS: ACK]----------------------|
     |                   |                    |
     |  device_add() -> usb_probe_interface()|
     |  driver->probe(intf, id) 成功         |
     |                   |                    |
     |===== 枚举完成 =========================|
```

---

## 5. URB：USB Request Block

### 5.1 URB 概述

URB（USB Request Block）是 USB 传输的基本单位，类似于网络子系统的 `sk_buff`。所有 USB 数据传输——无论控制、批量、中断还是同步——都通过 URB 进行。URB 定义于 `include/linux/usb.h:1623`。

```
Driver                USB Core              HCD (xHCI)
  |                      |                      |
  |--usb_alloc_urb()---->|                      |
  |--usb_fill_bulk_urb()->|                      |
  |--usb_submit_urb()---->|                      |
  |                    validate                  |
  |                    map DMA                   |
  |                       |---hcd->urb_enqueue-->|
  |                       |                  TRB 入队
  |                       |               Doorbell 触发
  |                       |               硬件执行传输
  |                       |<--Transfer Event IRQ--|
  |                    unmap DMA                 |
  |<----urb->complete()---|                      |
  |--usb_free_urb()------>|                      |
```

### 5.2 `struct urb` 完整字段解析

定义于 `include/linux/usb.h:1623`：

```c
// include/linux/usb.h:1623
struct urb {
    /* ===== 内部字段（驱动不应直接访问）===== */
    struct kref kref;           /* 引用计数，防止提前释放 */
    int unlinked;               /* unlink 错误码 */
    void *hcpriv;               /* HCD 私有数据（xHCI: urb_priv）*/
    atomic_t use_count;         /* 并发提交计数 */
    atomic_t reject;            /* 非零时拒绝新提交 */

    /* ===== 公开字段（驱动使用）===== */
    struct list_head urb_list;     /* 端点 URB 链表节点 */
    struct list_head anchor_list;  /* anchor 机制节点 */
    struct usb_anchor *anchor;     /* 所属 anchor */
    struct usb_device *dev;        /* (in) 目标设备 */
    struct usb_host_endpoint *ep;  /* (内部) 目标端点 */
    unsigned int pipe;             /* (in) 管道编码 */
    unsigned int stream_id;        /* (in) USB 3.0 Stream ID */
    int status;                    /* (return) 完成状态码 */
    unsigned int transfer_flags;   /* (in) URB_SHORT_NOT_OK 等 */
    void *transfer_buffer;         /* (in) 数据缓冲区 */
    dma_addr_t transfer_dma;       /* (in) DMA 地址 */
    struct scatterlist *sg;        /* (in) 散列表 */
    struct sg_table *sgt;          /* (in) 非一致性缓冲散列表 */
    int num_mapped_sgs;            /* (内部) 已映射 SG 条目数 */
    int num_sgs;                   /* (in) SG 条目总数 */
    u32 transfer_buffer_length;    /* (in) 缓冲区长度 */
    u32 actual_length;             /* (return) 实际传输字节数 */
    unsigned char *setup_packet;   /* (in) 控制传输 Setup 包 */
    dma_addr_t setup_dma;          /* (in) Setup 包 DMA 地址 */
    int start_frame;               /* (modify) ISO 起始帧号 */
    int number_of_packets;         /* (in) ISO 包数量 */
    int interval;                  /* (modify) INT/ISO 轮询间隔 */
    int error_count;               /* (return) ISO 错误包数 */
    void *context;                 /* (in) 完成回调上下文 */
    usb_complete_t complete;       /* (in) 完成回调函数 */
    struct usb_iso_packet_descriptor iso_frame_desc[]; /* ISO 专用 */
};
```

**关键字段详解**：

| 字段 | 方向 | 说明 |
|------|------|------|
| `pipe` | in | 编码了设备地址、端点号、方向、类型 |
| `transfer_flags` | in | `URB_SHORT_NOT_OK`、`URB_ZERO_PACKET`、`URB_ISO_ASAP`、`URB_NO_TRANSFER_DMA_MAP` |
| `status` | return | 0=成功，`-ENOENT`=被取消，`-ECONNRESET`=异步取消，`-ESHUTDOWN`=设备断开 |
| `actual_length` | return | 实际传输字节，即使出错也会更新 |
| `kref` | private | 通过 `usb_get_urb()`/`usb_put_urb()` 管理，防止回调期间释放 |
| `use_count` | private | 记录活跃提交数，`usb_kill_urb()` 等待其归零 |
| `reject` | private | 设置后 `usb_submit_urb()` 返回 `-EPERM` |

### 5.3 URB 生命周期与 API

**创建与初始化**：

```c
// 分配 URB（iso_packets 为 ISO 包数，普通 URB 传 0）
struct urb *urb = usb_alloc_urb(iso_packets, GFP_KERNEL);

// 初始化控制 URB
usb_fill_control_urb(urb, dev,
    usb_rcvctrlpipe(dev, 0),
    setup_packet, transfer_buffer, length,
    complete_fn, context);

// 初始化批量 URB
usb_fill_bulk_urb(urb, dev,
    usb_sndbulkpipe(dev, endpoint),
    buffer, length, complete_fn, context);

// 初始化中断 URB
usb_fill_int_urb(urb, dev,
    usb_rcvintpipe(dev, endpoint),
    buffer, length, complete_fn, context, interval);
```

**提交**：

```c
// include/linux/usb.h 中声明，实现在 drivers/usb/core/urb.c:367
int ret = usb_submit_urb(urb, GFP_ATOMIC);  // 中断上下文
int ret = usb_submit_urb(urb, GFP_KERNEL);  // 进程上下文
```

**取消**：

```c
// 异步取消：立即返回，完成回调以 -ECONNRESET 调用
int usb_unlink_urb(struct urb *urb);

// 同步取消：阻塞直到 URB 完全完成或取消
void usb_kill_urb(struct urb *urb);

// 批量取消（anchor 机制）
void usb_kill_anchored_urbs(struct usb_anchor *anchor);
```

**释放**：

```c
void usb_free_urb(struct urb *urb);  // 引用计数归零时实际释放
```

### 5.4 `usb_submit_urb()` 内部路径

实现于 `drivers/usb/core/urb.c:367`：

```c
// drivers/usb/core/urb.c:367
int usb_submit_urb(struct urb *urb, gfp_t mem_flags)
{
    // 1. 基础参数验证（urb 非空、complete 非空）
    if (!urb || !urb->complete) return -EINVAL;
    if (urb->hcpriv) return -EBUSY;   // URB 不能重复提交

    // 2. 获取并验证端点
    ep = usb_pipe_endpoint(dev, urb->pipe);
    urb->ep = ep;
    urb->status = -EINPROGRESS;
    urb->actual_length = 0;

    // 3. 传输类型相关验证
    //    - 控制传输：验证 setup_packet 和 wLength
    //    - 批量/中断：验证 maxpacket 非零
    //    - ISO：验证 number_of_packets、interval

    // 4. 速率限制检查（带宽分配验证）

    // 5. DMA 映射
    //    若无 URB_NO_TRANSFER_DMA_MAP，内核自动 DMA map

    // 6. 调用 HCD 的 urb_enqueue
    return usb_hcd_submit_urb(urb, mem_flags);
        -> hcd->driver->urb_enqueue(hcd, urb, mem_flags)
        -> xhci_urb_enqueue(hcd, urb, mem_flags)
}
```

### 5.5 URB 完成回调

完成回调在**软中断上下文**（tasklet/bottom-half）中执行，不能睡眠：

```c
static void my_complete(struct urb *urb)
{
    switch (urb->status) {
    case 0:
        // 传输成功，处理 urb->actual_length 字节数据
        break;
    case -ENOENT:
    case -ECONNRESET:
        // URB 被取消
        break;
    case -ESHUTDOWN:
        // 设备断开
        break;
    default:
        // 传输错误，urb->status 为错误码
        break;
    }
    // 如需连续数据，重新提交
    usb_submit_urb(urb, GFP_ATOMIC);
}
```

### 5.6 URB 引用计数机制

`urb->kref` 通过 `usb_get_urb()`/`usb_put_urb()` 维护：

```
usb_alloc_urb()   -> kref_init(&urb->kref)  // count = 1
usb_get_urb()     -> kref_get(&urb->kref)   // count++
usb_put_urb()     -> kref_put(...)           // count--，归零时调用 urb_destroy()
usb_free_urb()    -> usb_put_urb()           // 驱动主动释放
```

`use_count` 原子计数器在 `usb_submit_urb()` 时递增，在 HCD 的 `giveback_urb()` 时递减，`usb_kill_urb()` 等待其归零。这两套计数器协同确保：
1. URB 在 HCD 使用期间不被释放（`use_count`）
2. 驱动可以安全持有多个引用（`kref`）

### 5.7 Anchor 机制

USB Anchor 是管理一组 URB 的容器，便于批量取消（如设备断开时）：

```c
struct usb_anchor anchor;
usb_init_anchor(&anchor);

// 提交时绑定
usb_anchor_urb(urb, &anchor);
usb_submit_urb(urb, GFP_KERNEL);

// 断开时批量杀死
usb_kill_anchored_urbs(&anchor);
// 或等待所有完成
usb_wait_anchor_empty_timeout(&anchor, 1000);
```

---

## 6. xHCI 主机控制器驱动

### 6.1 xHCI 架构概述

xHCI（eXtensible Host Controller Interface）是 USB 3.x 的控制器规范，同时向后兼容 USB 2.0。相比 EHCI/OHCI，xHCI 引入了更高效的基于环（ring）的命令/传输机制，彻底消除了 frame-list 和 QH 结构的限制。

```
+---------------------------------------------------+
|                  xHCI Controller                  |
|  +-------------+  +-----------+  +-------------+ |
|  | Capability  |  | Doorbell  |  |  Runtime     | |
|  | Registers   |  | Array     |  |  Registers   | |
|  +-------------+  +-----------+  +-------------+ |
|        |                |                |        |
|  +-----+-----+          |     +----------+-----+  |
|  | Operational|         |     | Interrupter [0]|  |
|  | Registers  |         |     |  Event Ring    |  |
|  +-----+-----+          |     +----------------+  |
|        |                |                         |
|  +-----v-----------+    |                         |
|  | DCBAA           |    |   Command Ring          |
|  | (Device Context |    |   Transfer Ring[slot][ep]|
|  |  Base Addr Array)|   |                         |
|  +-----+-----------+    |                         |
|        |                                          |
|  [Slot 1 Device Context]                          |
|  [Slot 2 Device Context] ...                      |
+---------------------------------------------------+
```

### 6.2 寄存器空间布局

xHCI 寄存器分为四个区域，定义于 `drivers/usb/host/xhci.h`：

#### 6.2.1 Capability Registers

```c
// drivers/usb/host/xhci.h:65
struct xhci_cap_regs {
    __le32  hc_capbase;   /* [7:0]=CAPLENGTH, [31:16]=HCIVERSION */
    __le32  hcs_params1;  /* MaxSlots, MaxIntrs, MaxPorts */
    __le32  hcs_params2;  /* IST, ERST max size, scratchpad */
    __le32  hcs_params3;  /* U1/U2 exit latency */
    __le32  hcc_params;   /* 64-bit 支持, BW negotiation... */
    __le32  db_off;       /* Doorbell Array 相对偏移 */
    __le32  run_regs_off; /* Runtime Registers 相对偏移 */
    __le32  hcc_params2;  /* xHCI 1.1 额外能力 */
};
```

从 `hc_capbase` 低 8 位读 CAPLENGTH，加上基地址得到 Operational Registers 基址。

#### 6.2.2 Operational Registers

```c
// drivers/usb/host/xhci.h:104
struct xhci_op_regs {
    __le32  command;        /* USBCMD: run/stop, reset, interrupt enable */
    __le32  status;         /* USBSTS: halt, fatal, port change, CNR */
    __le32  page_size;      /* 支持的页面大小 */
    __le32  reserved1;
    __le32  reserved2;
    __le32  dev_notification; /* DNCTRL: 设备通知类型掩码 */
    __le64  cmd_ring;        /* CRCR: Command Ring Control + 指针 */
    __le32  reserved3[4];
    __le64  dcbaa_ptr;       /* DCBAAP: Device Context Base Address Array */
    __le32  config_reg;      /* CONFIG: MaxSlotsEn */
    __le32  reserved4[241];
    struct xhci_port_regs port_regs[];  /* 每端口寄存器组 */
};
```

关键命令位：
- `CMD_RUN`：启动/停止 HC 调度
- `CMD_RESET`：复位控制器（不驱动 USB Reset）
- `CMD_EIE`：事件中断使能

#### 6.2.3 Runtime Registers

```c
// drivers/usb/host/xhci.h:283
struct xhci_run_regs {
    __le32              microframe_index;  /* MFINDEX: 当前微帧号 */
    __le32              rsvd[7];
    struct xhci_intr_reg ir_set[1024];    /* 最多 1024 个 Interrupter */
};
```

每个 Interrupter 对应一个 MSI-X 向量和一个独立的 Event Ring：

```c
// drivers/usb/host/xhci.h:227
struct xhci_intr_reg {
    __le32  iman;          /* 中断使能和挂起位 */
    __le32  imod;          /* 中断调制（节流）间隔 */
    __le32  erst_size;     /* Event Ring Segment Table 大小 */
    __le32  rsvd;
    __le64  erst_base;     /* ERST 基址 */
    __le64  erst_dequeue;  /* Event Ring 出队指针 */
};
```

#### 6.2.4 Doorbell Array

```c
// drivers/usb/host/xhci.h:298
struct xhci_doorbell_array {
    __le32  doorbell[256];  /* 每个 Slot 一个 doorbell */
};

// 写 Doorbell 触发传输
#define DB_VALUE(ep, stream)  ((((ep) + 1) & 0xff) | ((stream) << 16))
```

Host 每次向端点的 Transfer Ring 写入新的 TRB 后，写对应 Slot 的 Doorbell 寄存器，通知 xHC 处理新 TRB。

### 6.3 数据结构：Device Context 与 Slot Context

xHCI 通过 **Device Context Base Address Array (DCBAA)** 管理所有连接设备，数组下标为 Slot ID（1～MaxSlots）：

```
DCBAA[0]   = Scratchpad Buffer
DCBAA[1]   = Device Context for Slot 1
DCBAA[2]   = Device Context for Slot 2
...
DCBAA[255] = Device Context for Slot 255
```

每个 Device Context 包含 Slot Context + 31 个 Endpoint Context（EP 0 IN = index 1，EP 0 OUT/Control = index 0，其他端点按 `(ep_num * 2 + direction)` 计算）：

```c
// drivers/usb/host/xhci.h:342
struct xhci_slot_ctx {
    __le32  dev_info;    /* Route String[19:0], Speed[23:20], HUB[26] */
    __le32  dev_info2;   /* Max Exit Latency, Root Hub Port */
    __le32  tt_info;     /* TT Hub Slot ID, TT Port, Think Time */
    __le32  dev_state;   /* USB Address, Slot State */
    __le32  reserved[4];
};

// drivers/usb/host/xhci.h:426
struct xhci_ep_ctx {
    __le32  ep_info;    /* EP State, Mult, Max Streams, Interval */
    __le32  ep_info2;   /* EP Type, Max Burst, Max Packet Size */
    __le64  deq;        /* Transfer Ring Dequeue Pointer + Cycle bit */
    __le32  tx_info;    /* Average TRB Length, Max ESIT Payload */
    __le32  reserved[3];
};
```

Endpoint State 状态机：

```
DISABLED(0) -> [Enable Slot + Config Endpoint] -> RUNNING(1)
RUNNING(1)  -> [Halt Condition]                 -> HALTED(2)
HALTED(2)   -> [Reset Endpoint Command]         -> STOPPED(3)
STOPPED(3)  -> [Set TR Dequeue / Config]        -> RUNNING(1)
RUNNING(1)  -> [Stop Endpoint Command]          -> STOPPED(3)
RUNNING(1)  -> [TRB Error]                      -> ERROR(4)
ERROR(4)    -> [Reset Endpoint Command]         -> STOPPED(3)
```

### 6.4 Transfer Ring / Event Ring / Command Ring

三种环形缓冲区是 xHCI 的核心数据通路：

```
Command Ring (xHC 读)：
  Host --> [TRB] [TRB] [TRB] [Link TRB] --> (环绕)
              ^
           Producer: Host 写入命令
           Consumer: xHC 执行

Transfer Ring (xHC 读)：
  Host --> [TRB] [TRB] [TRB] [Link TRB] --> (环绕)
           每个端点一个 Transfer Ring
           Producer: Host 写入传输描述
           Consumer: xHC 执行传输

Event Ring (Host 读)：
  xHC  --> [Event TRB] [Event TRB] [Link TRB] --> (环绕)
           每个 Interrupter 一个 Event Ring
           Producer: xHC 写入完成事件
           Consumer: Host 读取并处理
```

Cycle bit 机制：Producer 写入 TRB 时切换 Cycle bit（初始=1），Consumer 通过比较当前 TRB 的 Cycle bit 与期望值判断 TRB 是否有效。这避免了环绕检测中的竞争条件。

### 6.5 `xhci_urb_enqueue()` 流程

实现于 `drivers/usb/host/xhci.c:1622`：

```c
// drivers/usb/host/xhci.c:1622
static int xhci_urb_enqueue(struct usb_hcd *hcd, struct urb *urb,
                             gfp_t mem_flags)
{
    struct xhci_hcd *xhci = hcd_to_xhci(hcd);
    // ...
    ep_index = xhci_get_endpoint_index(&urb->ep->desc);

    // 计算需要的 TD 数量
    if (usb_endpoint_xfer_isoc(...))
        num_tds = urb->number_of_packets;
    else if (bulk_out && URB_ZERO_PACKET && 整除 maxpacket)
        num_tds = 2;   // 额外零长包 TD
    else
        num_tds = 1;

    // 分配 urb_priv（TD 数组）
    urb_priv = kzalloc_flex(*urb_priv, td, num_tds, mem_flags);
    urb->hcpriv = urb_priv;

    spin_lock_irqsave(&xhci->lock, flags);

    // 状态检查
    ret = xhci_check_args(...);
    if (xhci->xhc_state & XHCI_STATE_DYING) return -ESHUTDOWN;
    ep_state = &xhci->devs[slot_id]->eps[ep_index].ep_state;
    if (*ep_state & (EP_GETTING_STREAMS | EP_GETTING_NO_STREAMS))
        return -EINVAL;

    // 按传输类型分发
    switch (usb_endpoint_type(&urb->ep->desc)) {
    case USB_ENDPOINT_XFER_CONTROL:
        ret = xhci_queue_ctrl_tx(xhci, GFP_ATOMIC, urb, slot_id, ep_index);
        break;
    case USB_ENDPOINT_XFER_BULK:
        // 处理 Stream 和非 Stream 两种路径
        ret = xhci_queue_bulk_tx(xhci, GFP_ATOMIC, urb, slot_id, ep_index);
        break;
    case USB_ENDPOINT_XFER_INT:
        ret = xhci_queue_intr_tx(xhci, GFP_ATOMIC, urb, slot_id, ep_index);
        break;
    case USB_ENDPOINT_XFER_ISOC:
        ret = xhci_queue_isoc_tx_prepare(xhci, GFP_ATOMIC, urb, slot_id, ep_index);
        break;
    }

    // 写 Doorbell 触发硬件
    xhci_ring_ep_doorbell(xhci, slot_id, ep_index, urb->stream_id);

    spin_unlock_irqrestore(&xhci->lock, flags);
    return ret;
}
```

**TRB 入队到 Doorbell 写的完整路径**：

```
xhci_queue_bulk_tx()
  |
  ├── 计算需要多少个 TRB（依据 transfer_buffer_length 和 maxpacket）
  |
  ├── xhci_td_to_trb() -- 为每个 TD segment 写入 Normal TRB
  |       TRB 字段：
  |       - dma: 数据缓冲区 DMA 地址
  |       - transfer_len: 本 TRB 传输量
  |       - td_size: 剩余 TRB 数（用于错误恢复）
  |       - flags: IOC(中断触发), ISP(短包中断), BEI, ENT, ...
  |
  ├── 写 Cycle bit（与当前 Producer Cycle State 一致）
  |
  └── xhci_ring_ep_doorbell()
        writel(DB_VALUE(ep_index, stream_id),
               &xhci->dba->doorbell[slot_id])
```

### 6.6 中断处理与事件完成

xHCI IRQ 处理流程：

```
xhci_irq()
  |
  ├── 读 USBSTS，检查 STS_EINT
  |
  ├── xhci_handle_event(xhci, ir)
  |       |
  |       ├── 读 Event Ring Dequeue Pointer
  |       |
  |       ├── 循环读取 Event TRB（检查 Cycle bit）
  |       |       |
  |       |       ├── TRB_TYPE_TRANSFER -> xhci_handle_tx_event()
  |       |       |     -> give_urb_back() -> usb_hcd_giveback_urb()
  |       |       |        -> urb->complete(urb)
  |       |       |
  |       |       ├── TRB_TYPE_CMD_COMPLETION -> xhci_handle_cmd_completion()
  |       |       |
  |       |       └── TRB_TYPE_PORT_STATUS -> xhci_handle_port_status()
  |       |
  |       └── 更新 Event Ring Dequeue Pointer（清 EHB 位）
  |
  └── 清 STS_EINT
```

### 6.7 流控（Streams）与多端点并发

USB 3.0 Bulk Stream 允许在同一端点上创建最多 65535 条独立数据流，每条流有独立的 Transfer Ring，互不干扰。xHCI 通过 **Stream Context Array** 实现：

```c
// drivers/usb/host/xhci.h:549
struct xhci_stream_ctx {
    __le64  stream_ring;    /* Stream Ring 地址 + Cycle bit + SCT */
    __le32  reserved[2];
};
```

SCT（Stream Context Type）字段区分 Primary/Secondary 流数组，支持层次化流结构（SSA_8/16/32/64/128/256）。

内核通过 `usb_alloc_streams()` / `usb_free_streams()` API 分配流，底层调用 `xhci_alloc_streams()`。

xHCI 驱动中每个虚拟端点（`xhci_virt_ep`，`drivers/usb/host/xhci.h:652`）独立维护其 Transfer Ring 和 Stream 信息：

```c
// drivers/usb/host/xhci.h:652
struct xhci_virt_ep {
    struct xhci_virt_device  *vdev;
    unsigned int              ep_index;
    struct xhci_ring         *ring;           /* 主 Transfer Ring */
    struct xhci_stream_info  *stream_info;    /* Stream 信息 */
    struct xhci_ring         *new_ring;       /* 配置切换时临时 */
    unsigned int              err_count;
    unsigned int              ep_state;       /* SET_DEQ_PENDING 等 */
    struct list_head          cancelled_td_list; /* 已取消 TD */
    bool                      skip;           /* ISO missed service */
    struct xhci_bw_info       bw_info;        /* 带宽信息 */
};
```

---

## 7. USB Gadget 框架

### 7.1 Gadget 框架概述

USB Gadget 框架使 Linux 系统能扮演 USB 设备（Device/Peripheral）角色，而非 Host。典型应用包括 Android 手机连接 PC 时作为 U 盘/串口/网卡，以及嵌入式 Linux 板卡作为 USB 测试仪器。

```
    PC (USB Host)
         |
    USB Cable
         |
    Linux SoC (USB Device / Gadget)
    +------------------------------------------+
    |  Gadget Driver (e.g., g_mass_storage)    |
    |  +------+  +--------+  +--------+        |
    |  | func1|  | func2  |  | func3  |  ...   |
    |  +------+  +--------+  +--------+        |
    |        Composite Framework               |
    |  +--------------------------------------+|
    |  |     usb_gadget / usb_gadget_driver   ||
    |  +--------------------------------------+|
    |              UDC (gadget glue)           |
    |  +--------------------------------------+|
    |  | DWC3 / ChipIdea / GadgetFS / ...     ||
    +------------------------------------------+
```

### 7.2 核心数据结构

#### 7.2.1 `struct usb_gadget`

定义于 `include/linux/usb/gadget.h:442`，代表 USB 设备控制器（UDC）的软件抽象：

```c
// include/linux/usb/gadget.h:442
struct usb_gadget {
    struct work_struct         work;     /* sysfs_notify 工作队列 */
    struct usb_udc            *udc;      /* 对应的 UDC */
    const struct usb_gadget_ops *ops;    /* UDC 操作向量 */
    struct usb_ep             *ep0;      /* 控制端点 0 */
    struct list_head           ep_list;  /* 所有非控制端点 */
    enum usb_device_speed      speed;    /* 当前连接速度 */
    enum usb_device_speed      max_speed; /* UDC 最大支持速度 */
    enum usb_ssp_rate          ssp_rate;
    enum usb_ssp_rate          max_ssp_rate;
    enum usb_device_state      state;
    spinlock_t                 state_lock;
    bool                       teardown;
    const char                *name;
    struct device              dev;
    unsigned                   isoch_delay;
    unsigned                   out_epnum;
    unsigned                   in_epnum;
    unsigned                   mA;
    struct usb_otg_caps       *otg_caps;

    /* quirk 标志 */
    unsigned  sg_supported:1;
    unsigned  is_otg:1;
    unsigned  quirk_ep_out_aligned_size:1;
    unsigned  quirk_stall_not_supp:1;
    unsigned  quirk_zlp_not_supp:1;
    unsigned  is_selfpowered:1;
    unsigned  deactivated:1;
    unsigned  connected:1;
    unsigned  lpm_capable:1;
    unsigned  wakeup_capable:1;
    unsigned  wakeup_armed:1;
    int       irq;
    int       id_number;
};
```

#### 7.2.2 `struct usb_gadget_ops`

定义于 `include/linux/usb/gadget.h:337`，是 UDC 驱动提供给 Gadget 框架的操作向量：

```c
// include/linux/usb/gadget.h:337
struct usb_gadget_ops {
    int   (*get_frame)(struct usb_gadget *);
    int   (*wakeup)(struct usb_gadget *);
    int   (*func_wakeup)(struct usb_gadget *, int intf_id);
    int   (*set_remote_wakeup)(struct usb_gadget *, int set);
    int   (*set_selfpowered)(struct usb_gadget *, int is_selfpowered);
    int   (*vbus_session)(struct usb_gadget *, int is_active);
    int   (*vbus_draw)(struct usb_gadget *, unsigned mA);
    int   (*pullup)(struct usb_gadget *, int is_on);    /* D+ 上拉 */
    int   (*ioctl)(struct usb_gadget *, unsigned code, unsigned long param);
    void  (*get_config_params)(struct usb_gadget *,
                               struct usb_dcd_config_params *);
    int   (*udc_start)(struct usb_gadget *, struct usb_gadget_driver *);
    int   (*udc_stop)(struct usb_gadget *);
    void  (*udc_set_speed)(struct usb_gadget *, enum usb_device_speed);
    void  (*udc_set_ssp_rate)(struct usb_gadget *, enum usb_ssp_rate rate);
    void  (*udc_async_callbacks)(struct usb_gadget *gadget, bool enable);
    struct usb_ep *(*match_ep)(struct usb_gadget *,
                               struct usb_endpoint_descriptor *,
                               struct usb_ss_ep_comp_descriptor *);
    int   (*check_config)(struct usb_gadget *gadget);
};
```

#### 7.2.3 `struct usb_ep` 与 `struct usb_ep_ops`

Gadget 端点（`include/linux/usb/gadget.h:230`）：

```c
// include/linux/usb/gadget.h:230
struct usb_ep {
    void                           *driver_data;
    const char                     *name;
    const struct usb_ep_ops        *ops;
    const struct usb_endpoint_descriptor  *desc;
    const struct usb_ss_ep_comp_descriptor *comp_desc;
    struct list_head               ep_list;
    struct usb_ep_caps             caps;    /* 支持的传输类型和方向 */
    bool                           claimed;
    bool                           enabled;
    unsigned                       mult:2;
    unsigned                       maxburst:5;
    u8                             address;
    u16                            maxpacket;
    u16                            maxpacket_limit;
    u16                            max_streams;
};
```

端点操作（`include/linux/usb/gadget.h:140`）：

```c
// include/linux/usb/gadget.h:140
struct usb_ep_ops {
    int  (*enable)(struct usb_ep *ep, const struct usb_endpoint_descriptor *desc);
    int  (*disable)(struct usb_ep *ep);
    void (*dispose)(struct usb_ep *ep);
    struct usb_request *(*alloc_request)(struct usb_ep *ep, gfp_t gfp_flags);
    void (*free_request)(struct usb_ep *ep, struct usb_request *req);
    int  (*queue)(struct usb_ep *ep, struct usb_request *req, gfp_t gfp_flags);
    int  (*dequeue)(struct usb_ep *ep, struct usb_request *req);
    int  (*set_halt)(struct usb_ep *ep, int value);
    int  (*set_wedge)(struct usb_ep *ep);
    int  (*fifo_status)(struct usb_ep *ep);
    void (*fifo_flush)(struct usb_ep *ep);
};
```

#### 7.2.4 `struct usb_request` vs `struct urb`

Gadget 侧使用 `usb_request`（`include/linux/usb/gadget.h:102`）替代主机侧的 `urb`：

```c
// include/linux/usb/gadget.h:102
struct usb_request {
    struct usb_ep   *ep;         /* 所属端点 */
    void            *buf;        /* 数据缓冲区 */
    unsigned         length;     /* 请求长度 */
    dma_addr_t       dma;        /* DMA 地址 */
    struct scatterlist *sg;      /* SG 列表 */
    unsigned         num_sgs;
    unsigned         num_mapped_sgs;
    unsigned         stream_id:16;
    unsigned         is_last:1;
    unsigned         no_interrupt:1;
    unsigned         zero:1;         /* IN 传输追加零长包 */
    unsigned         short_not_ok:1; /* 短包视为错误 */
    unsigned         dma_mapped:1;
    unsigned         sg_was_mapped:1;

    void (*complete)(struct usb_ep *ep, struct usb_request *req);
    void            *context;
    struct list_head list;
    unsigned         frame_number;   /* ISO 帧号 */
    int              status;         /* 完成状态 */
    unsigned         actual;         /* 实际传输字节数 */
};
```

**usb_request vs urb 对比**：

| 特性 | `struct urb`（主机侧） | `struct usb_request`（设备侧） |
|------|----------------------|-------------------------------|
| 分配方式 | `usb_alloc_urb()` | `usb_ep_alloc_request()` |
| 提交接口 | `usb_submit_urb()` | `usb_ep_queue()` |
| 取消接口 | `usb_kill_urb()` | `usb_ep_dequeue()` |
| DMA 映射 | USB Core 自动 | UDC 驱动负责 |
| 引用计数 | kref + use_count | 无内置引用计数 |
| ISO 包 | 变长尾部数组 | frame_number 单字段 |

### 7.3 Composite 框架

多功能 USB 设备（如 Android 手机同时提供 ADB + MTP）通过 Composite 框架（`drivers/usb/gadget/composite.c`）实现：

```
usb_composite_driver
    |
    ├── usb_configuration [0]
    |       ├── usb_function "f_acm" (ACM 串口)
    |       ├── usb_function "f_mass_storage" (U 盘)
    |       └── usb_function "f_rndis" (网卡)
    |
    └── usb_configuration [1]
            └── usb_function "f_ecm" (CDC Ethernet)
```

每个 `usb_function` 实现：
- `bind()`：分配端点、构建描述符
- `set_alt()`：响应 SET_INTERFACE
- `setup()`：处理 class/vendor 特定控制请求
- `disable()`：释放端点

### 7.4 configfs 接口

现代 Linux（3.11+）通过 **configfs** 在用户空间动态配置 Gadget，无需编译内核模块：

```bash
# 挂载 configfs
mount -t configfs none /sys/kernel/config

# 创建 Gadget
mkdir /sys/kernel/config/usb_gadget/mygadget
cd /sys/kernel/config/usb_gadget/mygadget

# 设置 VID/PID
echo 0x1d6b > idVendor     # Linux Foundation
echo 0x0104 > idProduct    # Multifunction Composite Gadget

# 字符串描述符
mkdir strings/0x409
echo "SerialNo001" > strings/0x409/serialnumber
echo "My Manufacturer" > strings/0x409/manufacturer
echo "My Gadget" > strings/0x409/product

# 创建配置
mkdir configs/c.1
echo 500 > configs/c.1/MaxPower

# 添加功能：Mass Storage
mkdir functions/mass_storage.0
echo /dev/sda > functions/mass_storage.0/lun.0/file
ln -s functions/mass_storage.0 configs/c.1/

# 添加功能：ACM 串口
mkdir functions/acm.0
ln -s functions/acm.0 configs/c.1/

# 绑定到 UDC（激活）
echo "fe800000.usb" > UDC
```

configfs 目录树结构：

```
/sys/kernel/config/usb_gadget/
└── mygadget/
    ├── idVendor, idProduct, bcdDevice, ...
    ├── strings/
    │   └── 0x409/
    │       ├── manufacturer, product, serialnumber
    ├── configs/
    │   └── c.1/
    │       ├── MaxPower, bmAttributes
    │       ├── strings/0x409/configuration
    │       └── [symlinks to functions]
    ├── functions/
    │   ├── mass_storage.0/
    │   │   └── lun.0/file, removable, ...
    │   └── acm.0/
    └── UDC
```

### 7.5 常见 Gadget 功能

| Gadget | 内核模块 | 用途 | 接口类 |
|--------|---------|------|--------|
| g_mass_storage | `usb_f_mass_storage` | U 盘模拟 | Mass Storage (08) |
| g_serial | `usb_f_acm` | 串口模拟 | CDC ACM (02/0A) |
| g_ether | `usb_f_ecm`, `usb_f_rndis` | USB 以太网 | CDC ECM/RNDIS |
| g_audio | `usb_f_uac1/2` | USB 声卡 | Audio (01) |
| g_webcam / f_uvc | `usb_f_uvc` | USB 摄像头 | Video (0E) |
| g_hid | `usb_f_hid` | HID 设备 | HID (03) |
| g_printer | `usb_f_printer` | USB 打印机 | Printer (07) |

**f_uvc（USB Video Class）** 是 Gadget 框架中最复杂的功能之一，支持 UVC 1.0/1.5 协议，可将 Linux 设备模拟为 USB 摄像头。其同步端点的配置依赖 `usb_function.get_alt()`/`set_alt()` 回调在带宽分配和视频流之间切换。

---

## 8. USB 电源管理

### 8.1 USB PM 层次

USB 电源管理与内核 PM 框架深度集成，形成多层次的电源控制：

```
System Suspend (S3/S4)
    |
    v
USB System Suspend
    |  foreach device (depth-first)
    |  usb_dev_pm_ops.suspend() -> driver->suspend()
    v
Device Suspend (L2/U3)
    |
    v
Port Suspend (Hub: PORT_SUSPEND 特性)
```

USB Runtime PM 允许在设备空闲时独立进入低功耗状态，无需系统整体挂起。

### 8.2 Autosuspend

**Autosuspend** 机制：当设备一段时间内无 URB 活动时，USB 子系统自动发起 suspend。

相关 API（`include/linux/usb.h:807`）：

```c
// include/linux/usb.h:807
extern void usb_enable_autosuspend(struct usb_device *udev);
extern void usb_disable_autosuspend(struct usb_device *udev);
extern int usb_autopm_get_interface(struct usb_interface *intf);
extern void usb_autopm_put_interface(struct usb_interface *intf);
extern int usb_autopm_get_interface_async(struct usb_interface *intf);
extern void usb_autopm_put_interface_async(struct usb_interface *intf);
```

驱动使用模式：

```c
// 在 probe() 中启用 autosuspend
usb_enable_autosuspend(interface_to_usbdev(intf));
pm_runtime_set_autosuspend_delay(&intf->dev, 2000); /* 2秒 */
pm_runtime_use_autosuspend(&intf->dev);

// 在 I/O 开始前阻止 autosuspend
usb_autopm_get_interface(intf);    /* 引用计数 +1 */
// ... 执行 I/O ...
usb_autopm_put_interface(intf);    /* 引用计数 -1，可能触发 autosuspend */
```

### 8.3 Selective Suspend

**Selective Suspend**（选择性挂起）允许 USB Hub 独立挂起某个端口，同总线上其他设备不受影响。这是 USB 3.x 的核心节能特性。

Linux 对 USB 2.0 使用 **L1 Link PM**（LPM）实现细粒度的链路节能：

```c
// include/linux/usb.h:526
struct usb2_lpm_parameters {
    unsigned int besl;   /* Best Effort Service Latency (0~15) */
    int timeout;         /* L1 inactivity timeout (µs) */
};
```

USB 3.x 使用 **U1/U2 Link PM**：

```c
// include/linux/usb.h:546
struct usb3_lpm_parameters {
    unsigned int mel;   /* Maximum Exit Latency (host-initiated) */
    unsigned int pel;   /* Path Exit Latency (device-initiated) */
    unsigned int sel;   /* System Exit Latency */
    int timeout;        /* U1/U2 inactivity timeout */
};
```

相关 API：

```c
// 禁用 LPM（需要低延迟的驱动调用）
extern int usb_disable_lpm(struct usb_device *udev);
extern void usb_enable_lpm(struct usb_device *udev);

// 带 bandwidth_mutex 的版本
extern int usb_unlocked_disable_lpm(struct usb_device *udev);
extern void usb_unlocked_enable_lpm(struct usb_device *udev);
```

### 8.4 `usb_dev_pm_ops`

USB 设备的 PM 回调集合在 `drivers/usb/core/driver.c` 中以 `usb_device_pm_ops` 定义：

```
struct dev_pm_ops usb_device_pm_ops = {
    .prepare        = usb_dev_prepare,
    .complete       = usb_dev_complete,
    .suspend        = usb_dev_suspend,
    .resume         = usb_dev_resume,
    .freeze         = usb_dev_freeze,
    .thaw           = usb_dev_thaw,
    .poweroff       = usb_dev_poweroff,
    .restore        = usb_dev_restore,
    .runtime_suspend = usb_runtime_suspend,
    .runtime_resume  = usb_runtime_resume,
    .runtime_idle    = usb_runtime_idle,
};
```

Resume 时序（含 reset-resume）：

```
System Resume
    |
    v
usb_dev_resume()
    |
    ├── 若 device->reset_resume:
    |     usb_reset_and_verify_device()
    |       ├── hub_port_reset()
    |       └── usb_set_configuration()
    |
    └── 否则:
          usb_port_resume()
            ├── 发送 RESUME 信号 (20~40ms)
            └── 等待设备进入 Resume 状态
```

### 8.5 USB 休眠与挂载的 Sysfs 接口

```bash
# 查看设备 autosuspend 状态
cat /sys/bus/usb/devices/1-1/power/autosuspend_delay_ms
cat /sys/bus/usb/devices/1-1/power/runtime_status

# 手动控制
echo -1 > /sys/bus/usb/devices/1-1/power/autosuspend_delay_ms  # 禁用
echo auto > /sys/bus/usb/devices/1-1/power/control             # 允许
echo on   > /sys/bus/usb/devices/1-1/power/control             # 强制唤醒

# 查看 LPM 状态
cat /sys/bus/usb/devices/1-1/power/usb3_lpm_permit
cat /sys/bus/usb/devices/1-1/power/usb2_lpm_l1_timeout
```

---

## 9. USB 调试工具

### 9.1 usbmon：USB 报文捕获

**usbmon** 是内核内置的 USB 监控框架（`drivers/usb/mon/`），类似网络的 tcpdump。

**启用**：

```bash
# 加载 usbmon 模块
modprobe usbmon

# 挂载 debugfs（通常已挂载）
mount -t debugfs none /sys/kernel/debug
ls /sys/kernel/debug/usb/usbmon/
# 输出: 0s 0u 1s 1u 2s 2u ...
# s = short format, u = URB format
```

**抓取报文**：

```bash
# 方式一：读取文本格式
cat /sys/kernel/debug/usb/usbmon/1u    # 总线 1 上所有传输

# 方式二：wireshark 图形化分析
tshark -i usbmon1 -w usb.pcap
wireshark usb.pcap
```

**usbmon 输出格式**（`/sys/kernel/debug/usb/usbmon/Ns`）：

```
ffff8800271dc2c0 3509575216 S Co:001:000 s 80 06 0100 0000 0012 18 <
ffff8800271dc2c0 3509575431 C Co:001:000 0 18 = 1201100200000040 5A090000 00000103 0109
```

字段含义：
- 列1：URB 地址（内核内存指针）
- 列2：时间戳（µs）
- 列3：`S`=提交 / `C`=完成 / `E`=错误
- 列4：`Co/Ci/Bo/Bi/Zo/Zi/Io/Ii`（类型+方向：Control/Bulk/Int/ISO）
- 列5：`bus:device:endpoint`
- 列6：状态码（0=成功）
- 列7：数据长度
- 列8：十六进制数据（`<`=OUT，`>`=IN，`=`=数据）

### 9.2 `/sys/bus/usb/devices/` 设备树

```bash
ls /sys/bus/usb/devices/
# usb1  usb2  1-0:1.0  1-1  1-1:1.0  1-1.1  1-1.1:1.0 ...
```

**命名规则**：
- `usb1`：总线 1 根 Hub（虚拟 Root Hub 设备）
- `1-1`：总线 1，端口 1 的设备
- `1-1.2`：总线 1，端口 1 下连接到端口 2 的设备（Hub 级联）
- `1-1:1.0`：总线 1，端口 1 的设备，配置 1，接口 0

**关键 sysfs 属性**：

```bash
# 设备级
cat /sys/bus/usb/devices/1-1/idVendor      # 04e8（Samsung）
cat /sys/bus/usb/devices/1-1/idProduct     # 6860
cat /sys/bus/usb/devices/1-1/speed         # 480（Mbps）
cat /sys/bus/usb/devices/1-1/busnum        # 1
cat /sys/bus/usb/devices/1-1/devnum        # 5
cat /sys/bus/usb/devices/1-1/bNumConfigurations
cat /sys/bus/usb/devices/1-1/manufacturer
cat /sys/bus/usb/devices/1-1/product
cat /sys/bus/usb/devices/1-1/serial
cat /sys/bus/usb/devices/1-1/authorized    # 授权控制

# 接口级
cat /sys/bus/usb/devices/1-1:1.0/bInterfaceClass
cat /sys/bus/usb/devices/1-1:1.0/bInterfaceProtocol
cat /sys/bus/usb/devices/1-1:1.0/driver   # -> ../../../../bus/usb/drivers/...

# 端点级（EP pseudo-devices）
ls /sys/bus/usb/devices/1-1:1.0/ep_01/     # 端点 01 的属性
cat /sys/bus/usb/devices/1-1:1.0/ep_81/type       # Interrupt
cat /sys/bus/usb/devices/1-1:1.0/ep_81/wMaxPacketSize
cat /sys/bus/usb/devices/1-1:1.0/ep_81/interval
```

### 9.3 lsusb 详细输出与内核对应

```bash
lsusb -v -d 1234:5678
```

输出中各字段与内核结构的对应：

```
Device Descriptor:
  bLength                18    <- usb_device_descriptor.bLength
  bDescriptorType         1    <- 0x01 = Device
  bcdUSB              3.10     <- USB 规范版本
  bDeviceClass            0    <- dev->descriptor.bDeviceClass
  idVendor           0x1234   <- dev->descriptor.idVendor
  idProduct          0x5678   <- dev->descriptor.idProduct
  bNumConfigurations      1    <- dev->descriptor.bNumConfigurations

  Configuration Descriptor:
    bNumInterfaces          2   <- config->desc.bNumInterfaces
    bmAttributes         0x80  <- Bus Powered

    Interface Descriptor:
      bInterfaceClass      8   <- Mass Storage
      bNumEndpoints        2   <- intf->cur_altsetting->desc.bNumEndpoints

      Endpoint Descriptor:
        bEndpointAddress  0x81 <- IN, EP 1
        bmAttributes         2 <- Bulk
        wMaxPacketSize    0x0200 = 512
```

### 9.4 其他调试手段

**`/sys/kernel/debug/usb/`**：

```bash
# xHCI 事件环状态
cat /sys/kernel/debug/usb/xhci-hcd.0/xhci_dump_ring
# Hub 端口状态
cat /sys/kernel/debug/usb/devices
# URB 传输统计
cat /sys/kernel/debug/usb/usbfs/bus/1/5
```

**动态调试（dyndbg）**：

```bash
# 开启 xHCI 驱动所有调试输出
echo "module xhci_hcd +p" > /sys/kernel/debug/dynamic_debug/control

# 开启 USB Core hub 调试
echo "file drivers/usb/core/hub.c +p" > /sys/kernel/debug/dynamic_debug/control

# 查看当前调试开关
cat /sys/kernel/debug/dynamic_debug/control | grep usb
```

**ftrace**：

```bash
# 追踪 USB 枚举关键路径
echo function > /sys/kernel/debug/tracing/current_tracer
echo 'hub_port_init usb_new_device usb_probe_interface' \
    > /sys/kernel/debug/tracing/set_ftrace_filter
echo 1 > /sys/kernel/debug/tracing/tracing_on
# ... 插拔设备 ...
cat /sys/kernel/debug/tracing/trace
```

---

## 10. drivers/usb/ 目录全览

```
drivers/usb/
├── core/                   USB 核心层
│   ├── hub.c               Hub 驱动 + 枚举逻辑（最重要，~7000 行）
│   ├── urb.c               URB 分配/提交/取消/释放
│   ├── driver.c            驱动注册/匹配/probe/disconnect
│   ├── config.c            描述符解析（config/interface/endpoint）
│   ├── message.c           usb_control_msg / usb_bulk_msg 等同步 API
│   ├── usb.c               总初始化、usb_register/unregister
│   ├── endpoint.c          端点 sysfs 属性
│   ├── port.c              Hub 端口抽象
│   ├── hcd.c               Host Controller Driver 框架
│   ├── devio.c             usbfs（/dev/bus/usb）用户空间接口
│   └── sysfs.c             设备属性 sysfs 导出
│
├── host/                   主机控制器驱动
│   ├── xhci.c              xHCI 主驱动（~7000 行）
│   ├── xhci.h              xHCI 数据结构和寄存器定义
│   ├── xhci-ring.c         Transfer/Event/Command Ring 管理
│   ├── xhci-mem.c          设备上下文、TRB 内存分配
│   ├── xhci-hub.c          xHCI 虚拟 Root Hub
│   ├── xhci-pci.c          xHCI PCI 绑定
│   ├── xhci-plat.c         xHCI Platform 绑定（DT/ACPI）
│   ├── ehci-hcd.c          EHCI（USB 2.0 HS）主驱动
│   ├── ohci-hcd.c          OHCI（USB 1.1 FS/LS）主驱动
│   └── uhci-hcd.c          UHCI（Intel USB 1.1）主驱动
│
├── gadget/                 USB Gadget 框架
│   ├── udc/                UDC（Device Controller）驱动
│   │   ├── core.c          UDC 注册框架
│   │   ├── dwc3/           DesignWare USB3 DRD 控制器
│   │   ├── ci_hdrc_usb2.c  ChipIdea USB2 控制器
│   │   └── ...
│   ├── function/           Gadget 功能模块
│   │   ├── f_mass_storage.c USB Mass Storage
│   │   ├── f_acm.c         Abstract Control Model (串口)
│   │   ├── f_ecm.c         CDC Ethernet Control Model
│   │   ├── f_rndis.c       RNDIS（Windows 兼容网卡）
│   │   ├── f_hid.c         HID 设备
│   │   ├── f_uvc.c         USB Video Class（摄像头）
│   │   ├── f_uac1.c        USB Audio Class 1.0
│   │   └── f_uac2.c        USB Audio Class 2.0
│   ├── legacy/             老式 Gadget 驱动（g_zero/g_serial 等）
│   └── composite.c         Composite 框架
│
├── class/                  USB 类驱动
│   ├── cdc-acm.c           CDC ACM 串口（调制解调器/USB 转串口）
│   ├── usbtmc.c            USB Test & Measurement（仪器）
│   └── ...
│
├── storage/                USB 存储驱动（U 盘）
│   ├── usb.c               主驱动框架
│   ├── transport.c         SCSI 命令传输（Bulk-Only/UAS）
│   └── scsiglue.c          SCSI 层对接
│
├── serial/                 USB 串口驱动
│   ├── usb-serial.c        框架层
│   ├── ftdi_sio.c          FTDI 芯片驱动
│   ├── ch341.c             CH340/CH341 驱动
│   └── cp210x.c            CP2102 等 Silicon Labs 芯片
│
├── misc/                   杂项 USB 设备驱动
│   ├── usbmon/             usbmon 抓包框架
│   └── ...
│
├── input/                  USB HID 输入设备（另见 drivers/hid/）
└── image/                  USB 图像设备（摄像头 V4L2 接口）
```

---

## 附录：关键数据结构关系图

```
        usb_bus
          |  busnum, devmap, root_hub
          |
          +----> usb_device (Root Hub)
                   |  descriptor, bos, config[], actconfig
                   |  ep0, ep_in[], ep_out[]
                   |
                   +----> usb_host_config
                   |        |  desc, interface[], intf_cache[]
                   |        |
                   |        +----> usb_interface
                   |                 |  altsetting[], cur_altsetting
                   |                 |  condition (BOUND/UNBOUND...)
                   |                 |
                   |                 +----> usb_host_interface
                   |                 |        |  desc, endpoint[], string
                   |                 |        |
                   |                 |        +----> usb_host_endpoint
                   |                 |                 |  desc, urb_list, hcpriv
                   |                 |                 |  ss_ep_comp, streams
                   |                 |
                   |                 +----> usb_driver (bound)
                   |                          probe/disconnect/suspend/resume
                   |
                   +----> usb_device (child, connected via hub)
                              ...（递归）

        urb
          |  kref, use_count, reject
          |  dev, ep, pipe, stream_id
          |  transfer_buffer, transfer_dma
          |  setup_packet (control only)
          |  complete, context
          |  status, actual_length
          |  iso_frame_desc[] (iso only)
          |
          v
        hcd->driver->urb_enqueue()
          |
          v (xHCI)
        xhci_virt_ep->ring (Transfer Ring)
          |  [TRB] [TRB] [TRB] [Link TRB]
          |
          v
        Doorbell Write
          |
          v
        xHCI Hardware -> 物理 USB 传输
          |
          v
        Event Ring -> xhci_irq() -> urb->complete()
```

---

## 附录：USB 枚举与 URB 处理的内核调用链

```
# USB 设备枚举调用链
usb_add_hcd()
  └── register_root_hub()
        └── usb_new_device() [Root Hub]
              └── device_add()

hub_activate() [Hub 中断 EP 第一个 URB 提交]
  └── kick_hub_wq()
        └── hub_event()
              └── port_event()
                    └── hub_port_connect()
                          └── hub_port_init()
                          └── usb_new_device()
                                └── usb_enumerate_device()
                                └── usb_set_configuration()
                                └── device_add() [触发 probe]

# URB 从提交到完成的调用链
usb_submit_urb()   [drivers/usb/core/urb.c:367]
  └── usb_hcd_submit_urb()   [drivers/usb/core/hcd.c]
        └── hcd->driver->urb_enqueue()   [xhci_urb_enqueue, xhci.c:1622]
              ├── xhci_queue_bulk_tx()   [xhci-ring.c]
              │     └── xhci_trb_to_noop() / prepare_transfer()
              └── xhci_ring_ep_doorbell()
                    └── writel(DB_VALUE(...), doorbell)

xhci_irq()   [xhci.c]
  └── xhci_handle_event()
        └── xhci_handle_tx_event()
              └── xhci_giveback_urb_in_irq()
                    └── usb_hcd_giveback_urb()
                          └── urb->complete(urb)
```

---

*由 Claude Code 分析生成*

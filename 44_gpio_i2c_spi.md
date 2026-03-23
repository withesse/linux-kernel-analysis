# Linux 内核 GPIO / I2C / SPI 嵌入式总线子系统深度分析

## 目录

1. [概述与整体架构](#1-概述与整体架构)
2. [GPIO 子系统](#2-gpio-子系统)
   - 2.1 [核心数据结构](#21-核心数据结构)
   - 2.2 [gpiod API 与旧式 gpio_* API](#22-gpiod-api-与旧式-gpio_-api)
   - 2.3 [GPIO 注册流程：gpiochip_add_data_with_key](#23-gpio-注册流程gpiochip_add_data_with_key)
   - 2.4 [GPIO interrupt 与 IRQ domain 整合](#24-gpio-interrupt-与-irq-domain-整合)
   - 2.5 [gpiolib-sysfs 与 /sys/class/gpio](#25-gpiolib-sysfs-与-sysclassgpio)
   - 2.6 [gpiolib-cdev 与 libgpiod](#26-gpiolib-cdev-与-libgpiod)
3. [I2C 子系统](#3-i2c-子系统)
   - 3.1 [三角核心结构](#31-三角核心结构)
   - 3.2 [i2c_transfer：消息队列与 SMBus 兼容](#32-i2c_transfer消息队列与-smbus-兼容)
   - 3.3 [设备树 binding 与 ACPI enumeration](#33-设备树-binding-与-acpi-enumeration)
   - 3.4 [regmap-i2c 集成](#34-regmap-i2c-集成)
   - 3.5 [总线恢复机制](#35-总线恢复机制)
4. [SPI 子系统](#4-spi-子系统)
   - 4.1 [核心数据结构](#41-核心数据结构)
   - 4.2 [消息传输机制](#42-消息传输机制)
   - 4.3 [DMA-based SPI transfer](#43-dma-based-spi-transfer)
   - 4.4 [SPI NOR Flash 驱动](#44-spi-nor-flash-驱动)
5. [三大总线横向对比](#5-三大总线横向对比)
6. [总结](#6-总结)

---

## 1. 概述与整体架构

GPIO、I2C、SPI 是嵌入式系统中三种最核心的低速总线协议，Linux 内核为它们各自建立了完整的子系统框架。这三个子系统都遵循 Linux 设备驱动模型（driver model），通过 `struct bus_type` 注册到内核总线中，并提供统一的用户态接口。

```
+---------------------------------------------------------------+
|                      用户空间 (User Space)                     |
|  libgpiod   /sys/class/gpio   /dev/i2c-N   spidev   spi-nor   |
+---------------+---------------+-------------+-----------------+
                |               |             |
+---------------v---------------v-------------v-----------------+
|                    系统调用 / ioctl 层                         |
+-------+---------------+----------------+---------------------+
        |               |                |
+-------v------+ +------v-------+ +------v-------+
|  GPIO 子系统  | |  I2C 子系统   | |  SPI 子系统   |
|              | |              | |              |
| gpiolib.c    | | i2c-core-    | | spi.c        |
| gpiolib-     | | base.c       | |              |
|  cdev.c      | | i2c-core-    | |              |
| gpiolib-     | |  smbus.c     | |              |
|  sysfs.c     | |              | |              |
| gpiolib-of.c | | regmap-i2c.c | |              |
+-------+------+ +------+-------+ +------+-------+
        |               |                |
+-------v------+ +------v-------+ +------v-------+
| gpio_chip    | | i2c_adapter  | |spi_controller|
| (硬件抽象层)  | | (硬件抽象层)  | | (硬件抽象层)  |
+-------+------+ +------+-------+ +------+-------+
        |               |                |
+-------v---------------v----------------v-----------------------+
|                     硬件 (SoC GPIO/I2C/SPI Controller)         |
+---------------------------------------------------------------+
```

### 关键源码文件

| 子系统 | 核心实现文件 | 数据结构定义 |
|--------|------------|------------|
| GPIO   | `drivers/gpio/gpiolib.c` | `include/linux/gpio/driver.h`, `drivers/gpio/gpiolib.h` |
| I2C    | `drivers/i2c/i2c-core-base.c` | `include/linux/i2c.h` |
| SPI    | `drivers/spi/spi.c` | `include/linux/spi/spi.h` |

---

## 2. GPIO 子系统

### 2.1 核心数据结构

GPIO 子系统的核心由三个结构体构成，形成清晰的分层关系。

#### struct gpio_chip — 硬件抽象层

定义于 `include/linux/gpio/driver.h`，第 402 行起：

```c
struct gpio_chip {
    const char              *label;
    struct gpio_device      *gpiodev;
    struct device           *parent;
    struct fwnode_handle    *fwnode;
    struct module           *owner;

    /* 核心操作回调 */
    int  (*request)(struct gpio_chip *gc, unsigned int offset);
    void (*free)(struct gpio_chip *gc, unsigned int offset);
    int  (*get_direction)(struct gpio_chip *gc, unsigned int offset);
    int  (*direction_input)(struct gpio_chip *gc, unsigned int offset);
    int  (*direction_output)(struct gpio_chip *gc, unsigned int offset, int value);
    int  (*get)(struct gpio_chip *gc, unsigned int offset);
    int  (*get_multiple)(struct gpio_chip *gc, unsigned long *mask,
                         unsigned long *bits);
    int  (*set)(struct gpio_chip *gc, unsigned int offset, int value);
    int  (*set_multiple)(struct gpio_chip *gc, unsigned long *mask,
                         unsigned long *bits);
    int  (*set_config)(struct gpio_chip *gc, unsigned int offset,
                       unsigned long config);
    int  (*to_irq)(struct gpio_chip *gc, unsigned int offset);

    int             base;     /* 全局 GPIO 号起始（已废弃静态分配） */
    u16             ngpio;    /* 该 chip 管理的 GPIO 线数 */
    u16             offset;   /* 同一设备内多个 chip 时的偏移 */
    const char      *const *names;
    bool            can_sleep; /* I2C/SPI 扩展器必须设置为 true */

#ifdef CONFIG_GPIOLIB_IRQCHIP
    struct gpio_irq_chip    irq;  /* IRQ chip 集成 */
#endif
};
```

`gpio_chip` 是驱动开发者实现的层次，每个物理 GPIO 控制器对应一个 `gpio_chip` 实例。驱动必须填充 `get`/`set`/`direction_*` 等回调，并调用 `gpiochip_add_data()` 注册。

#### struct gpio_device — 内核状态容器

定义于 `drivers/gpio/gpiolib.h`，第 62 行起：

```c
struct gpio_device {
    struct device       dev;
    struct cdev         chrdev;   /* 字符设备 /dev/gpiochipN */
    int                 id;
    struct module       *owner;
    struct gpio_chip __rcu *chip; /* RCU 保护的 chip 指针 */
    struct gpio_desc    *descs;   /* GPIO 描述符数组，ngpio 个元素 */
    unsigned long       *valid_mask; /* 有效 GPIO 位图（可选） */
    struct srcu_struct  desc_srcu;
    unsigned int        base;     /* 全局 GPIO 号起始 */
    u16                 ngpio;
    bool                can_sleep;
    const char          *label;
    void                *data;
    struct list_head    list;     /* 链入全局 gpio_devices 链表 */
    struct raw_notifier_head line_state_notifier;
    rwlock_t            line_state_lock;
    struct workqueue_struct *line_state_wq;
    struct blocking_notifier_head device_notifier;
    struct srcu_struct  srcu;     /* 保护 chip 指针 */
#ifdef CONFIG_PINCTRL
    struct list_head    pin_ranges;
#endif
};
```

`gpio_device` 是内核内部的生命周期容器。即使底层 `gpio_chip`（硬件驱动）被移除，`gpio_device` 仍可以在用户空间持有引用时存活。这一设计解决了热插拔场景下的安全问题。

在 `gpiolib.c` 第 99 行，全局链表通过 SRCU（Sleep-RCU）保护：

```c
static LIST_HEAD(gpio_devices);
static DEFINE_MUTEX(gpio_devices_lock);
DEFINE_STATIC_SRCU(gpio_devices_srcu);
```

#### struct gpio_desc — GPIO 描述符

定义于 `drivers/gpio/gpiolib.h`，第 185 行起：

```c
struct gpio_desc {
    struct gpio_device  *gdev;
    unsigned long        flags;
    /* flags 位定义（见 gpiolib.h 189-208 行）: */
    /* GPIOD_FLAG_REQUESTED    = 0  GPIO 已被请求使用 */
    /* GPIOD_FLAG_IS_OUT       = 1  输出模式 */
    /* GPIOD_FLAG_EXPORT       = 2  已导出到用户空间 */
    /* GPIOD_FLAG_ACTIVE_LOW   = 6  低电平有效 */
    /* GPIOD_FLAG_OPEN_DRAIN   = 7  开漏模式 */
    /* GPIOD_FLAG_USED_AS_IRQ  = 9  用作 IRQ */
    /* GPIOD_FLAG_IS_HOGGED    = 11 被 hog 占用 */
    /* GPIOD_FLAG_PULL_UP      = 13 上拉使能 */
    /* GPIOD_FLAG_PULL_DOWN    = 14 下拉使能 */
    /* GPIOD_FLAG_EDGE_RISING  = 16 CDEV 上升沿检测 */
    /* GPIOD_FLAG_EDGE_FALLING = 17 CDEV 下降沿检测 */

    struct gpio_desc_label __rcu *label; /* 消费者标签（RCU） */
    const char              *name;       /* GPIO 线名 */
};
```

`gpio_desc` 是用户（驱动）持有的句柄。新式 API 全部基于 `gpio_desc *` 操作，避免了整数 GPIO 号的二义性。

#### 三层结构关系图

```
+------------------+       +------------------+       +------------------+
|   gpio_chip      |       |   gpio_device    |       |   gpio_desc      |
|                  |<-rcu--|                  |<------| (per GPIO line)  |
| .request()       |       | .dev    (cdev)   |       |                  |
| .get()           |       | .descs[]         |------>| .gdev            |
| .set()           |       | .valid_mask      |       | .flags           |
| .direction_*()   |       | .label           |       | .label (rcu)     |
| .to_irq()        |       | .srcu            |       | .name            |
| .irq (irqchip)   |       | .list -> global  |       |                  |
|                  |       |   gpio_devices   |       |                  |
| .gpiodev ------->|       |                  |       |                  |
+------------------+       +------------------+       +------------------+
      ^                           |
      |                           | ngpio 个
      +---------------------------+
```

#### 全局 GPIO 号空间

`gpiolib.c` 第 83-89 行定义了号码空间：

```c
#define GPIO_DYNAMIC_BASE   512
#define GPIO_DYNAMIC_MAX    INT_MAX
```

0-511 为旧式静态分配保留，新驱动应传入 `base = -1` 让内核动态分配（从 512 开始）。这一静态号码空间被视为遗留问题，内核长期目标是完全迁移到描述符 API。

`gpiolib.c` 第 56-58 行还定义了字符设备相关：

```c
static DEFINE_IDA(gpio_ida);
static dev_t gpio_devt;
#define GPIO_DEV_MAX 256   /* 最多支持 256 个 GPIO chip 设备 */
```

### 2.2 gpiod API 与旧式 gpio_* API

#### 旧式 API（已废弃）

旧式 API 基于整数 GPIO 号：

```c
/* 旧式 API - include/linux/gpio.h */
int  gpio_request(unsigned gpio, const char *label);
void gpio_free(unsigned gpio);
int  gpio_direction_input(unsigned gpio);
int  gpio_direction_output(unsigned gpio, int value);
int  gpio_get_value(unsigned gpio);
void gpio_set_value(unsigned gpio, int value);
int  gpio_to_irq(unsigned gpio);
```

旧式 API 的问题在于整数号与物理引脚的映射不稳定，在同一平台不同 boot 时可能产生不同映射。

#### 新式 gpiod API

新式 API 基于 `gpio_desc *` 描述符，定义于 `include/linux/gpio/consumer.h`：

```c
/* 获取描述符 - 通过设备树/ACPI 连接名 */
struct gpio_desc *gpiod_get(struct device *dev, const char *con_id,
                            enum gpiod_flags flags);
struct gpio_desc *devm_gpiod_get(struct device *dev, const char *con_id,
                                 enum gpiod_flags flags);

/* 操作 GPIO */
int  gpiod_direction_input(struct gpio_desc *desc);
int  gpiod_direction_output(struct gpio_desc *desc, int value);
int  gpiod_get_value(const struct gpio_desc *desc);
int  gpiod_get_value_cansleep(const struct gpio_desc *desc);
int  gpiod_set_value(struct gpio_desc *desc, int value);
int  gpiod_set_value_cansleep(struct gpio_desc *desc, int value);
int  gpiod_to_irq(const struct gpio_desc *desc);
void gpiod_put(struct gpio_desc *desc);

/* 获取方向 */
int  gpiod_get_direction(struct gpio_desc *desc);   /* 0=输出, 1=输入 */
```

`gpiod_get_direction()` 定义于 `gpiolib.c` 第 445 行，实现了通过 `gpio_chip->get_direction` 回调获取方向，并更新 `desc->flags` 中的 `GPIOD_FLAG_IS_OUT` 位：

```c
int gpiod_get_direction(struct gpio_desc *desc)
{
    unsigned long flags;
    unsigned int offset;
    int ret;

    ret = validate_desc(desc, __func__);
    if (ret <= 0)
        return -EINVAL;

    CLASS(gpio_chip_guard, guard)(desc);
    if (!guard.gc)
        return -ENODEV;

    offset = gpiod_hwgpio(desc);
    flags = READ_ONCE(desc->flags);

    /* open drain 模拟输入模式时特殊处理 */
    if (test_bit(GPIOD_FLAG_OPEN_DRAIN, &flags) &&
        test_bit(GPIOD_FLAG_IS_OUT, &flags))
        return 0;

    ret = gpiochip_get_direction(guard.gc, offset);
    /* ... */
    assign_bit(GPIOD_FLAG_IS_OUT, &flags, !ret);
    WRITE_ONCE(desc->flags, flags);
    return ret;
}
```

#### 新旧 API 对比

| 特性 | 旧式 gpio_* API | 新式 gpiod API |
|------|----------------|---------------|
| 标识符 | 整数 GPIO 号 | `gpio_desc *` 描述符 |
| active-low 处理 | 手动 | 自动（flags 中） |
| open-drain 处理 | 手动 | 自动（flags 中） |
| DT/ACPI 集成 | 弱 | 原生支持 |
| 线程安全 | 一般 | 好（SRCU） |
| 热插拔支持 | 不支持 | 支持 |
| 状态 | 已废弃 | 推荐使用 |

`gpio_to_desc()` 函数（`gpiolib.c` 第 172 行）是连接新旧 API 的桥梁：

```c
struct gpio_desc *gpio_to_desc(unsigned gpio)
{
    struct gpio_device *gdev;
    scoped_guard(srcu, &gpio_devices_srcu) {
        list_for_each_entry_srcu(gdev, &gpio_devices, list,
                srcu_read_lock_held(&gpio_devices_srcu)) {
            if (gdev->base <= gpio && gdev->base + gdev->ngpio > gpio)
                return &gdev->descs[gpio - gdev->base];
        }
    }
    return NULL;
}
EXPORT_SYMBOL_GPL(gpio_to_desc);
```

`gpio_device_get_desc()`（`gpiolib.c` 第 212 行）提供了从 `gpio_device` + hw 偏移号获取描述符的安全接口，内部使用 `array_index_nospec` 防止 Spectre 侧信道攻击：

```c
struct gpio_desc *
gpio_device_get_desc(struct gpio_device *gdev, unsigned int hwnum)
{
    if (hwnum >= gdev->ngpio)
        return ERR_PTR(-EINVAL);
    return &gdev->descs[array_index_nospec(hwnum, gdev->ngpio)];
}
EXPORT_SYMBOL_GPL(gpio_device_get_desc);
```

### 2.3 GPIO 注册流程：gpiochip_add_data_with_key

驱动调用 `gpiochip_add_data()` 宏（最终展开为 `gpiochip_add_data_with_key()`，位于 `gpiolib.c` 第 1041 行）完成注册。以下是关键步骤：

```
gpiochip_add_data_with_key()  [gpiolib.c:1041]
  |
  +-- kzalloc(gpio_device)            [line:1054] 分配 gpio_device
  |
  +-- gdev->dev.type = &gpio_dev_type [line:1058]
  +-- gdev->dev.bus  = &gpio_bus_type [line:1059]
  +-- rcu_assign_pointer(gdev->chip, gc) [line:1061] RCU 赋值
  |
  +-- ida_alloc(&gpio_ida)            [line:1068] 分配唯一 ID
  |
  +-- dev_set_name(&gdev->dev, "gpiochipN")  [line:1073]
  |
  +-- gpiochip_get_ngpios()           [line:1085] 从 DT "ngpios" 属性读取
  |
  +-- kcalloc(ngpio, sizeof(gpio_desc))  [line:1089] 分配描述符数组
  |
  +-- [scoped_guard mutex gpio_devices_lock]
  |    +-- base = gpiochip_find_base_unlocked(ngpio)  动态分配 base >= 512
  |    +-- gdev->base = base
  |    +-- gpiodev_add_to_list_unlocked()  [line:1147] 按 base 排序插入链表
  |
  +-- gpiochip_set_desc_names()       [line:1159] 从 gc->names 赋名
  +-- gpiochip_set_names()            [line:1161] 从 DT "gpio-line-names" 赋名
  +-- gpiochip_init_valid_mask()      [line:1165] 初始化 valid_mask
  |
  +-- [描述符初始化循环 line:1169]
  |    for desc_index in 0..ngpio:
  |        desc->gdev = gdev
  |        若 gc->get_direction: 初始化 GPIOD_FLAG_IS_OUT
  |
  +-- of_gpiochip_add()              [line:1189] OF/DT 整合
  +-- gpiochip_add_pin_ranges()      [line:1193] pinctrl 整合
  +-- acpi_gpiochip_add()            [line:1197] ACPI 整合
  +-- machine_gpiochip_add()         [line:1198] 处理 machine-level hogs
  |
  +-- gpiochip_add_irqchip()         若 gc->irq.chip 已设置则初始化 IRQ domain
  |
  +-- gpiochip_setup_dev()           [line:895] 注册字符设备和 sysfs
       +-- gcdev_register()          gpiolib_cdev_register()
       +-- gpiochip_sysfs_register()
```

注意 `gpiochip_add_data_with_key` 第 1142 行的废弃警告：

```c
dev_warn(&gdev->dev,
    "Static allocation of GPIO base is deprecated, use dynamic allocation.\n");
```

### 2.4 GPIO interrupt 与 IRQ domain 整合

`gpio_irq_chip` 结构体（`include/linux/gpio/driver.h` 第 51 行起）实现了 GPIO 控制器与 Linux IRQ 子系统的深度整合：

```c
struct gpio_irq_chip {
    struct irq_chip     *chip;          /* IRQ chip 实现 */
    struct irq_domain   *domain;        /* hwirq -> Linux IRQ 映射域 */

#ifdef CONFIG_IRQ_DOMAIN_HIERARCHY
    struct fwnode_handle    *fwnode;
    struct irq_domain       *parent_domain;  /* 层次化 IRQ domain 父节点 */
    int (*child_to_parent_hwirq)(struct gpio_chip *gc,
                                 unsigned int child_hwirq,
                                 unsigned int child_type,
                                 unsigned int *parent_hwirq,
                                 unsigned int *parent_type);
    int (*populate_parent_alloc_arg)(...);
    unsigned int (*child_offset_to_irq)(struct gpio_chip *gc,
                                        unsigned int pin);
    struct irq_domain_ops child_irq_domain_ops;
#endif

    irq_flow_handler_t  handler;        /* IRQ flow handler */
    unsigned int        default_type;   /* 默认触发类型 */
    irq_flow_handler_t  parent_handler; /* 父中断处理（级联） */

    unsigned int        num_parents;
    unsigned int        *parents;       /* 父 IRQ 号数组 */
    bool                threaded;       /* 嵌套线程处理 */
    bool                initialized;

    int (*init_hw)(struct gpio_chip *gc);
    void (*init_valid_mask)(struct gpio_chip *gc,
                            unsigned long *valid_mask,
                            unsigned int ngpios);
    unsigned long  *valid_mask;         /* 可用作 IRQ 的 GPIO 位图 */
    unsigned int    first;              /* 静态 IRQ 分配起始 */

    /* 保存旧的 irq_chip 回调（供 gpiolib 包装使用）*/
    void (*irq_enable)(struct irq_data *data);
    void (*irq_disable)(struct irq_data *data);
    void (*irq_unmask)(struct irq_data *data);
    void (*irq_mask)(struct irq_data *data);
};
```

#### IRQ domain 两种模式

**扁平模式（非层次化）**：GPIO 控制器直接向父中断控制器（GIC 等）申请一条级联 IRQ。父中断触发后，GPIO 驱动读取状态寄存器，找到触发的 GPIO 线，再通过 `irq_domain` 将 GPIO 的 hwirq（偏移号）映射到 Linux IRQ 号，调用 `generic_handle_irq()`。

```
GIC --> GPIO_CONTROLLER_IRQ --> gpio_irq_handler()
                                     |
                                     v
                              读取中断状态寄存器
                                     |
                               irq_find_mapping(domain, hwirq)
                                     |
                               generic_handle_irq(virq)
                                     |
                               设备驱动的 IRQ handler
```

**层次化模式（CONFIG_IRQ_DOMAIN_HIERARCHY）**：支持 GIC-v3 Extended SPI 或其他层次化中断控制器。通过 `parent_domain` 和 `child_to_parent_hwirq` 回调建立 domain 链，实现中断路由的层次转换。这在 ARM SoC 中十分常见，例如 GPIO 控制器挂接在 GIC 的 SPI 域上。

每个 GPIO 线有独立的 IRQ 号，无需共享中断处理函数，`child_to_parent_hwirq` 负责将 GPIO 偏移号翻译为父 domain 的 hwirq 号。

#### 与 I2C/SPI GPIO 扩展器的特殊处理

当 `gpio_chip.can_sleep = true`（I2C/SPI GPIO 扩展器）时，IRQ 必须使用线程模式（`gpio_irq_chip.threaded = true`），因为扩展器的 `get()` 回调会休眠，不能在硬 IRQ 上下文中调用。`gpiod_free_irqs()`（`gpiolib.c` 第 824 行）在 chip 被移除时安全地释放所有已注册 IRQ：

```c
static void gpiod_free_irqs(struct gpio_desc *desc)
{
    int irq = gpiod_to_irq(desc);
    struct irq_desc *irqd = irq_to_desc(irq);
    void *cookie;

    for (;;) {
        scoped_guard(mutex, &irqd->request_mutex) {
            if (!irq_desc_has_action(irqd))
                return;
            cookie = irqd->action->dev_id;
        }
        free_irq(irq, cookie);
    }
}
```

### 2.5 gpiolib-sysfs 与 /sys/class/gpio

`drivers/gpio/gpiolib-sysfs.c` 实现了 sysfs 接口。sysfs 接口分两代。

**传统 sysfs 接口（CONFIG_GPIO_SYSFS_LEGACY）**

`gpiolib-sysfs.c` 第 27 行的条件编译将旧式接口包裹：

```c
#if IS_ENABLED(CONFIG_GPIO_SYSFS_LEGACY)
/* 旧式 /sys/class/gpio/ 接口 */
enum {
    GPIO_SYSFS_LINE_CLASS_ATTR_DIRECTION = 0,
    GPIO_SYSFS_LINE_CLASS_ATTR_VALUE,
    GPIO_SYSFS_LINE_CLASS_ATTR_EDGE,
    GPIO_SYSFS_LINE_CLASS_ATTR_ACTIVE_LOW,
    GPIO_SYSFS_LINE_CLASS_ATTR_SENTINEL,
    GPIO_SYSFS_LINE_CLASS_ATTR_SIZE,
};
#endif
```

用户通过 `/sys/class/gpio/` 操作：

```
/sys/class/gpio/
    export          写 GPIO 号导出该引脚
    unexport        写 GPIO 号取消导出
    gpiochipN/
        base        该 chip 的起始 GPIO 号
        ngpio       该 chip 的 GPIO 数量
        label       chip 标签
    gpioN/          (export 后出现)
        direction   in/out
        value       0/1
        edge        none/rising/falling/both
        active_low  0/1
```

**新式 sysfs（chip-level，仍在维护）**

每个 `gpio_device` 在 `/sys/bus/gpio/devices/gpiochipN/` 下提供行级属性：

```c
enum {
    GPIO_SYSFS_LINE_CHIP_ATTR_DIRECTION = 0,
    GPIO_SYSFS_LINE_CHIP_ATTR_VALUE,
    GPIO_SYSFS_LINE_CHIP_ATTR_SENTINEL,
    GPIO_SYSFS_LINE_CHIP_ATTR_SIZE,
};
```

sysfs 接口的根本问题在于：每次读写都需要文件 I/O，无法进行批量操作或精确时间戳事件通知。这促使了字符设备接口（gpiolib-cdev）的诞生。

`gpiochip_setup_dev()`（`gpiolib.c` 第 895 行）在注册时同时注册字符设备和 sysfs：

```c
static int gpiochip_setup_dev(struct gpio_device *gdev)
{
    ret = gcdev_register(gdev, gpio_devt);  /* 注册 /dev/gpiochipN */
    if (ret)
        return ret;
    ret = gpiochip_sysfs_register(gdev);   /* 注册 sysfs */
    /* ... */
    dev_dbg(&gdev->dev, "registered GPIOs %u to %u on %s\n", gdev->base,
            gdev->base + gdev->ngpio - 1, gdev->label);
}
```

### 2.6 gpiolib-cdev 与 libgpiod

`drivers/gpio/gpiolib-cdev.c` 实现了基于 ioctl 的字符设备接口，对应用户空间的 libgpiod 库。

每个 GPIO chip 对应一个 `/dev/gpiochipN` 字符设备（`gpio_device.chrdev`）。

#### uAPI 结构体对齐验证

`gpiolib-cdev.c` 第 41-53 行通过 `static_assert` 严格验证 v2 uAPI 的 64 位对齐：

```c
static_assert(IS_ALIGNED(sizeof(struct gpio_v2_line_attribute), 8));
static_assert(IS_ALIGNED(sizeof(struct gpio_v2_line_config_attribute), 8));
static_assert(IS_ALIGNED(sizeof(struct gpio_v2_line_config), 8));
static_assert(IS_ALIGNED(sizeof(struct gpio_v2_line_request), 8));
static_assert(IS_ALIGNED(sizeof(struct gpio_v2_line_info), 8));
static_assert(IS_ALIGNED(sizeof(struct gpio_v2_line_info_changed), 8));
static_assert(IS_ALIGNED(sizeof(struct gpio_v2_line_event), 8));
static_assert(IS_ALIGNED(sizeof(struct gpio_v2_line_values), 8));
```

这保证了在 32 位和 64 位用户空间程序与 64 位内核之间的 ioctl 兼容性。

#### v1 行句柄（已废弃，CONFIG_GPIO_CDEV_V1）

```c
/* gpiolib-cdev.c:74 */
struct linehandle_state {
    struct gpio_device  *gdev;
    const char          *label;
    struct gpio_desc    *descs[GPIOHANDLES_MAX];
    u32                 num_descs;
};
```

#### v2 接口特性

v2 接口（`GPIO_V2_*` ioctl）的核心改进：

- 同时操作多条 GPIO 线（批量读写）
- 带时间戳的边沿事件（支持 REALTIME 和硬件时间戳 HTE）
- 通过 `gpio_v2_line_config` 统一配置 direction/active-low/open-drain 等属性
- 基于 epoll/poll 的事件通知（内核 kfifo 缓冲边沿事件）
- 支持 GPIO 硬件时间戳引擎（HTE）

#### libgpiod 用户空间调用链

```
用户态 libgpiod                        内核态 gpiolib-cdev
-----------------------                --------------------------------
gpiod_chip_open("/dev/gpiochip0")
  open("/dev/gpiochip0")       -------> gpiolib_cdev_open()

gpiod_chip_request_lines(...)
  ioctl(GPIO_V2_GET_LINE_IOCTL) ------> gpio_v2_line_get_handler()
                                          gpiod_request() x N
                                          返回 line_fd

gpiod_line_request_get_values(req, &v)
  ioctl(GPIO_V2_LINE_GET_VALUES_IOCTL) -> gpio_v2_line_get_values()
                                           gpiod_get_value() x N

gpiod_line_request_wait_edge_events(...)
  poll(line_fd)                -------> 等待 kfifo 非空
                                          (由 IRQ handler 写入)
  read(line_fd, events, ...)   -------> 读取 gpio_v2_line_event
```

---

## 3. I2C 子系统

### 3.1 三角核心结构

I2C 子系统的设计以三个结构体为核心，构成"三角关系"。

```
           +------------------+
           |  i2c_adapter     |  (总线控制器)
           |                  |
           | .algo            |-----> i2c_algorithm
           | .bus_lock (rt)   |       .xfer()
           | .nr   (总线号)   |       .smbus_xfer()
           +--------+---------+       .functionality()
                    |
                    | 一对多
                    |
           +--------v---------+         +------------------+
           |  i2c_client      |-------->|  i2c_driver      |
           |  (从设备)        |  绑定   |  (协议驱动)      |
           |                  |         |                  |
           | .addr  (7bit)    |         | .probe()         |
           | .name            |         | .remove()        |
           | .adapter         |         | .id_table        |
           | .dev             |         | .driver          |
           | .irq             |         | .detect()        |
           +------------------+         +------------------+
```

#### struct i2c_adapter

定义于 `include/linux/i2c.h` 第 733 行起：

```c
struct i2c_adapter {
    struct module           *owner;
    unsigned int            class;
    const struct i2c_algorithm *algo;  /* 总线访问算法 */
    void                    *algo_data;

    const struct i2c_lock_operations *lock_ops;
    struct rt_mutex         bus_lock;   /* 实时互斥锁（支持 PREEMPT_RT）*/
    struct rt_mutex         mux_lock;   /* mux 专用锁 */

    int     timeout;        /* 超时（jiffies） */
    int     retries;        /* 重试次数 */
    struct device   dev;
    unsigned long   locked_flags;
    /* I2C_ALF_IS_SUSPENDED     = 0 */
    /* I2C_ALF_SUSPEND_REPORTED = 1 */

    int     nr;             /* 适配器编号（/dev/i2c-N 中的 N） */
    char    name[48];
    struct completion dev_released;

    struct mutex    userspace_clients_lock;
    struct list_head userspace_clients;

    struct i2c_bus_recovery_info *bus_recovery_info;
    const struct i2c_adapter_quirks *quirks;

    struct irq_domain   *host_notify_domain; /* SMBus Host Notify IRQ domain */
    struct regulator    *bus_regulator;
    struct dentry       *debugfs;
    DECLARE_BITMAP(addrs_in_instantiation, 1 << 7); /* 正在初始化的 7bit 地址 */
};
```

`bus_lock` 使用 `rt_mutex`（实时互斥锁）而非普通 mutex，以支持 PREEMPT_RT 内核中 I2C 操作的实时性需求（例如 PMIC 访问）。

`i2c_mark_adapter_suspended()`（`include/linux/i2c.h` 第 848 行）：

```c
static inline void i2c_mark_adapter_suspended(struct i2c_adapter *adap)
{
    i2c_lock_bus(adap, I2C_LOCK_ROOT_ADAPTER);
    set_bit(I2C_ALF_IS_SUSPENDED, &adap->locked_flags);
    i2c_unlock_bus(adap, I2C_LOCK_ROOT_ADAPTER);
}
```

系统挂起后，`__i2c_transfer` 会检查该标志拒绝新传输（`xfer_atomic` 路径除外）。

#### struct i2c_algorithm

`include/linux/i2c.h` 第 544 行，定义了总线传输算法：

```c
struct i2c_algorithm {
    union {
        int (*xfer)(struct i2c_adapter *adap, struct i2c_msg *msgs, int num);
        int (*master_xfer)(...);  /* 废弃名称，通过 union 保持兼容 */
    };
    union {
        int (*xfer_atomic)(struct i2c_adapter *adap, ...); /* 原子/关机上下文 */
        int (*master_xfer_atomic)(...);
    };
    int (*smbus_xfer)(struct i2c_adapter *adap, u16 addr,
                      unsigned short flags, char read_write,
                      u8 command, int size, union i2c_smbus_data *data);
    int (*smbus_xfer_atomic)(...);
    u32 (*functionality)(struct i2c_adapter *adap); /* 返回 I2C_FUNC_* */
#if IS_ENABLED(CONFIG_I2C_SLAVE)
    union {
        int (*reg_target)(struct i2c_client *client);
        int (*reg_slave)(...);   /* 废弃 */
    };
    union {
        int (*unreg_target)(struct i2c_client *client);
        int (*unreg_slave)(...); /* 废弃 */
    };
#endif
};
```

`xfer_atomic` 用于系统关机阶段（PMIC 需要在极晚期访问），此时不能使用可休眠的互斥锁。

#### struct i2c_client

`include/linux/i2c.h` 第 331 行，代表总线上的单个从设备：

```c
struct i2c_client {
    unsigned short  flags;
    /* I2C_CLIENT_PEC         = 0x04  使用 Packet Error Checking */
    /* I2C_CLIENT_TEN         = 0x10  10 位地址 */
    /* I2C_CLIENT_SLAVE       = 0x20  从机模式 */
    /* I2C_CLIENT_HOST_NOTIFY = 0x40  SMBus Host Notify */
    /* I2C_CLIENT_WAKE        = 0x80  可用于唤醒 */
    /* I2C_CLIENT_SCCB        = 0x9000 Omnivision SCCB 协议 */

    unsigned short  addr;       /* 7bit 地址存储在低 7 位 */
    char            name[I2C_NAME_SIZE];
    struct i2c_adapter *adapter;
    struct device   dev;
    int             init_irq;   /* 初始化时设置的 IRQ */
    int             irq;        /* 当前有效 IRQ */
    struct list_head detected;
#if IS_ENABLED(CONFIG_I2C_SLAVE)
    i2c_slave_cb_t  slave_cb;
#endif
    void            *devres_group_id;
    struct dentry   *debugfs;   /* per-client debugfs 目录（probe 中创建）*/
};
```

#### struct i2c_driver

`include/linux/i2c.h` 第 270 行：

```c
struct i2c_driver {
    unsigned int    class;
    int  (*probe)(struct i2c_client *client);
    void (*remove)(struct i2c_client *client);
    void (*shutdown)(struct i2c_client *client);
    void (*alert)(struct i2c_client *client,
                  enum i2c_alert_protocol protocol, unsigned int data);
    int  (*command)(struct i2c_client *client, unsigned int cmd, void *arg);
    struct device_driver    driver;
    const struct i2c_device_id *id_table;
    int  (*detect)(struct i2c_client *client, struct i2c_board_info *info);
    const unsigned short    *address_list; /* 用于 detect 的地址列表 */
    struct list_head        clients;       /* detect 创建的 client 链表 */
    u32                     flags;
    /* I2C_DRV_ACPI_WAIVE_D0_PROBE 不在 probe 前进入 D0 状态 */
};
```

#### 设备匹配流程

`i2c_device_match()`（`i2c-core-base.c` 第 139 行）按优先级依次尝试三种匹配：

```c
static int i2c_device_match(struct device *dev, const struct device_driver *drv)
{
    struct i2c_client *client = i2c_verify_client(dev);
    const struct i2c_driver *driver;

    /* 1. 设备树 of_match_table 匹配 */
    if (i2c_of_match_device(drv->of_match_table, client))
        return 1;

    /* 2. ACPI _HID/_CID 匹配 */
    if (acpi_driver_match_device(dev, drv))
        return 1;

    driver = to_i2c_driver(drv);

    /* 3. i2c_device_id 名称匹配 */
    if (i2c_match_id(driver->id_table, client))
        return 1;

    return 0;
}
```

I2C 总线的注册（`i2c-core-base.c` 第 695 行）：

```c
const struct bus_type i2c_bus_type = {
    .name     = "i2c",
    .match    = i2c_device_match,
    .probe    = i2c_device_probe,
    .remove   = i2c_device_remove,
    .shutdown = i2c_device_shutdown,
};
EXPORT_SYMBOL_GPL(i2c_bus_type);
```

### 3.2 i2c_transfer：消息队列与 SMBus 兼容

#### i2c_msg 结构

`uapi/linux/i2c.h` 中的消息结构，包含地址、标志、长度和数据指针：

```c
struct i2c_msg {
    __u16   addr;   /* 从设备地址 */
    __u16   flags;
    /* I2C_M_RD         = 0x0001  读方向 */
    /* I2C_M_TEN        = 0x0010  10 位地址 */
    /* I2C_M_DMA_SAFE   = 0x0200  缓冲区 DMA 安全 */
    /* I2C_M_RECV_LEN   = 0x0400  第一字节为长度 */
    /* I2C_M_NO_RD_ACK  = 0x0800  读时不 ACK */
    /* I2C_M_IGNORE_NAK = 0x1000  忽略 NAK */
    /* I2C_M_NOSTART    = 0x4000  无 START 条件 */
    /* I2C_M_STOP       = 0x8000  强制 STOP */
    __u16   len;
    __u8    *buf;
};
```

`i2c_check_7bit_addr_validity_strict()`（`i2c-core-base.c` 第 769 行）执行严格的地址验证，拒绝保留地址（0x00-0x07 和 0x78-0x7F）。

#### i2c_transfer 典型读取序列

以读取 I2C 寄存器为例（write-then-read 模式）：

```c
/* 示例：读取 I2C 设备寄存器 0x10 的 2 字节数据 */
struct i2c_msg msgs[2];
u8 reg_addr = 0x10;
u8 data[2];

msgs[0].addr  = client->addr;
msgs[0].flags = 0;              /* 写方向 */
msgs[0].len   = 1;
msgs[0].buf   = &reg_addr;

msgs[1].addr  = client->addr;
msgs[1].flags = I2C_M_RD;      /* 读方向 */
msgs[1].len   = 2;
msgs[1].buf   = data;

/* 一次原子传输，两个消息之间产生 Repeated START */
ret = i2c_transfer(client->adapter, msgs, 2);
```

`i2c_transfer()` 调用链（`include/linux/i2c.h` 第 130 行）：

```
i2c_transfer(adap, msgs, num)
  |
  +-- i2c_lock_bus(adap, I2C_LOCK_SEGMENT)
  |     adap->lock_ops->lock_bus()
  |     [使用 rt_mutex 支持实时内核]
  |
  +-- __i2c_transfer(adap, msgs, num)
  |     |
  |     +-- 检查 I2C_ALF_IS_SUSPENDED
  |     |
  |     +-- for retry in 0..adap->retries:
  |     |     ret = adap->algo->xfer(adap, msgs, num)
  |     |     if ret != -EAGAIN: break
  |     |
  |     +-- trace_i2c_result(adap, num, ret)
  |
  +-- i2c_unlock_bus(adap, I2C_LOCK_SEGMENT)
```

#### 频率模式

`i2c-core-base.c` 第 84 行的 `i2c_freq_mode_string()` 映射所有标准模式：

```c
const char *i2c_freq_mode_string(u32 bus_freq_hz)
{
    switch (bus_freq_hz) {
    case I2C_MAX_STANDARD_MODE_FREQ:    return "Standard Mode (100 kHz)";
    case I2C_MAX_FAST_MODE_FREQ:        return "Fast Mode (400 kHz)";
    case I2C_MAX_FAST_MODE_PLUS_FREQ:   return "Fast Mode Plus (1.0 MHz)";
    case I2C_MAX_TURBO_MODE_FREQ:       return "Turbo Mode (1.4 MHz)";
    case I2C_MAX_HIGH_SPEED_MODE_FREQ:  return "High Speed Mode (3.4 MHz)";
    case I2C_MAX_ULTRA_FAST_MODE_FREQ:  return "Ultra Fast Mode (5.0 MHz)";
    default: return "Unknown Mode";
    }
}
```

#### SMBus 兼容层

SMBus 是 I2C 的子集/扩展，常用于 PC 平台（电源管理、传感器）。当 `i2c_algorithm.smbus_xfer` 为 NULL 时，内核将 SMBus 调用自动转换为等价的 I2C 消息（软件模拟）。

`i2c_smbus_xfer()` 签名（`include/linux/i2c.h` 第 139 行）：

```c
s32 i2c_smbus_xfer(struct i2c_adapter *adapter, u16 addr,
                   unsigned short flags, char read_write, u8 command,
                   int protocol, union i2c_smbus_data *data);
```

七种 SMBus 操作类型：

| 操作 | protocol 参数 | 数据量 |
|------|------------|--------|
| Quick command | `I2C_SMBUS_QUICK` | 0 字节 |
| Send/Receive byte | `I2C_SMBUS_BYTE` | 1 字节 |
| Read/Write byte data | `I2C_SMBUS_BYTE_DATA` | 1 字节 + 命令 |
| Read/Write word data | `I2C_SMBUS_WORD_DATA` | 2 字节 + 命令 |
| Process call | `I2C_SMBUS_PROC_CALL` | 2+2 字节 |
| Block read/write | `I2C_SMBUS_BLOCK_DATA` | 最多 32 字节 |
| I2C block | `I2C_SMBUS_I2C_BLOCK_DATA` | 最多 32 字节 |

SMBus PEC（Packet Error Checking）通过 CRC-8 提供错误检测，由 `i2c_smbus_pec()` 计算。

#### adapter_quirks 硬件约束

`include/linux/i2c.h` 第 700 行描述控制器硬件限制：

```c
struct i2c_adapter_quirks {
    u64     flags;
    int     max_num_msgs;
    u16     max_write_len;
    u16     max_read_len;
    u16     max_comb_1st_msg_len;
    u16     max_comb_2nd_msg_len;
};
```

常用 flags（第 710-727 行）：

```c
#define I2C_AQ_COMB             BIT(0)  /* combined message 模式 */
#define I2C_AQ_COMB_WRITE_FIRST BIT(1)  /* combined 第一条必须是写 */
#define I2C_AQ_COMB_READ_SECOND BIT(2)  /* combined 第二条必须是读 */
#define I2C_AQ_COMB_SAME_ADDR   BIT(3)  /* combined 必须同地址 */
#define I2C_AQ_COMB_WRITE_THEN_READ  (I2C_AQ_COMB | I2C_AQ_COMB_WRITE_FIRST | \
                                       I2C_AQ_COMB_READ_SECOND | I2C_AQ_COMB_SAME_ADDR)
#define I2C_AQ_NO_CLK_STRETCH   BIT(4)  /* 不支持时钟延展 */
#define I2C_AQ_NO_ZERO_LEN      (BIT(5) | BIT(6)) /* 不支持零长度消息 */
#define I2C_AQ_NO_REP_START     BIT(7)  /* 不支持重复 START */
```

### 3.3 设备树 binding 与 ACPI enumeration

#### 设备树 I2C 节点示例

```dts
i2c1: i2c@40005400 {
    compatible = "st,stm32f7-i2c";
    reg = <0x40005400 0x400>;
    clocks = <&rcc STM32_CLOCK_APB1_I2C1>;
    #address-cells = <1>;
    #size-cells = <0>;
    status = "okay";

    /* 挂接在 i2c1 上的 EEPROM */
    eeprom@50 {
        compatible = "atmel,24c256";
        reg = <0x50>;       /* 7bit I2C 地址 */
        pagesize = <64>;
    };

    /* 温度传感器 */
    tmp102@48 {
        compatible = "ti,tmp102";
        reg = <0x48>;
        interrupt-parent = <&gpio>;
        interrupts = <23 IRQ_TYPE_EDGE_FALLING>;
    };
};
```

#### i2c_device_probe 中的 IRQ 枚举

`i2c-core-base.c` 第 491 行的 `i2c_device_probe()` 按来源获取 IRQ：

```c
static int i2c_device_probe(struct device *dev)
{
    /* 按优先级获取 IRQ */
    if (client->flags & I2C_CLIENT_HOST_NOTIFY) {
        /* SMBus Host Notify: 通过 irq_domain 为设备地址创建虚拟 IRQ */
        pm_runtime_get_sync(&client->adapter->dev);
        irq = i2c_smbus_host_notify_to_irq(client);
    } else if (is_of_node(fwnode)) {
        /* 设备树：优先按名称 "irq"，失败则取第 0 个 */
        irq = fwnode_irq_get_byname(fwnode, "irq");
        if (irq == -EINVAL || irq == -ENODATA)
            irq = fwnode_irq_get(fwnode, 0);
    } else if (is_acpi_device_node(fwnode)) {
        /* ACPI：通过 GPIO 中断，并检查是否可唤醒 */
        irq = i2c_acpi_get_irq(client, &wake_capable);
        if (irq > 0 && wake_capable)
            client->flags |= I2C_CLIENT_WAKE;
    }

    /* 创建 per-client debugfs 目录 */
    client->debugfs = debugfs_create_dir(dev_name(&client->dev),
                                         client->adapter->debugfs);

    /* 调用驱动 probe */
    status = driver->probe(client);
}
```

#### ACPI I2C 枚举

ACPI 通过 `I2cSerialBus()` 宏描述 I2C 连接，`i2c_acpi_get_irq()` 通过 ACPI GPIO 资源获取中断号，`acpi_driver_match_device()` 匹配 `_HID`/`_CID`。

I2C 设备 ID 格式（`i2c-core-base.c` 第 51-57 行）：

```c
#define I2C_ADDR_OFFSET_TEN_BIT  0xa000  /* 10 位地址偏移 */
#define I2C_ADDR_OFFSET_SLAVE    0x1000  /* slave 模式偏移 */
#define I2C_ADDR_7BITS_MAX       0x77
#define I2C_ADDR_DEVICE_ID       0x7c    /* 设备 ID 地址（NXP 规范）*/
```

### 3.4 regmap-i2c 集成

`drivers/base/regmap/regmap-i2c.c` 将 I2C 总线封装为 regmap 后端，使驱动可以通过统一寄存器访问 API 操作设备，无需关心底层协议细节。

#### 三种 regmap-i2c 后端

**SMBus byte 后端**（`regmap-i2c.c` 第 46 行）：

```c
static const struct regmap_bus regmap_smbus_byte = {
    .reg_write = regmap_smbus_byte_reg_write,
    .reg_read  = regmap_smbus_byte_reg_read,
};

/* 底层实现（第 15-31 行）*/
static int regmap_smbus_byte_reg_read(void *context, unsigned int reg,
                                      unsigned int *val)
{
    struct i2c_client *i2c = to_i2c_client(context);
    int ret;
    if (reg > 0xff) return -EINVAL;
    ret = i2c_smbus_read_byte_data(i2c, reg);
    if (ret < 0) return ret;
    *val = ret;
    return 0;
}
```

**SMBus word 后端**（第 82 行，用于 16 位寄存器）：

```c
static const struct regmap_bus regmap_smbus_word = {
    .reg_write = regmap_smbus_word_reg_write,
    .reg_read  = regmap_smbus_word_reg_read,
};
```

**Raw I2C 后端**（`regmap_i2c_write`，第 123 行）：

```c
static int regmap_i2c_write(void *context, const void *data, size_t count)
{
    struct i2c_client *i2c = to_i2c_client(context);
    int ret;
    ret = i2c_master_send(i2c, data, count);
    if (ret == count)
        return 0;
    else if (ret < 0)
        return ret;
    else
        return -EIO;
}
```

Raw I2C 读取（第 172 行）使用 write-then-read 模式：

```c
static int regmap_i2c_read(void *context,
                            const void *reg, size_t reg_size,
                            void *val, size_t val_size)
{
    struct i2c_client *i2c = to_i2c_client(context);
    struct i2c_msg xfer[2];
    int ret;

    xfer[0].addr  = i2c->addr;
    xfer[0].flags = 0;
    xfer[0].len   = reg_size;
    xfer[0].buf   = (void *)reg;

    xfer[1].addr  = i2c->addr;
    xfer[1].flags = I2C_M_RD;
    xfer[1].len   = val_size;
    xfer[1].buf   = val;

    ret = i2c_transfer(i2c->adapter, xfer, 2);
    /* ... */
}
```

#### 驱动使用示例

```c
static const struct regmap_config my_regmap_config = {
    .reg_bits   = 8,
    .val_bits   = 8,
    .max_register = 0xFF,
    .cache_type = REGCACHE_RBTREE,  /* 可选缓存，减少总线访问 */
};

static int my_probe(struct i2c_client *client)
{
    struct regmap *regmap;
    unsigned int val;

    regmap = devm_regmap_init_i2c(client, &my_regmap_config);
    if (IS_ERR(regmap))
        return PTR_ERR(regmap);

    regmap_read(regmap, 0x10, &val);
    regmap_write(regmap, 0x20, 0x55);
    regmap_update_bits(regmap, 0x10, BIT(3), BIT(3)); /* 原子位操作 */
}
```

### 3.5 总线恢复机制

`include/linux/i2c.h` 第 654 行定义的 `i2c_bus_recovery_info` 提供了 I2C 总线死锁恢复能力。当从设备在传输中途重置，SDA 被持续拉低时，主机通过 9 个时钟脉冲强制从设备释放总线。

```c
struct i2c_bus_recovery_info {
    int  (*recover_bus)(struct i2c_adapter *adap);
    int  (*get_scl)(struct i2c_adapter *adap);
    void (*set_scl)(struct i2c_adapter *adap, int val);
    int  (*get_sda)(struct i2c_adapter *adap);
    void (*set_sda)(struct i2c_adapter *adap, int val);
    int  (*get_bus_free)(struct i2c_adapter *adap);
    void (*prepare_recovery)(struct i2c_adapter *adap);
    void (*unprepare_recovery)(struct i2c_adapter *adap);
    /* GPIO 恢复模式 */
    struct gpio_desc    *scl_gpiod;
    struct gpio_desc    *sda_gpiod;
    struct pinctrl      *pinctrl;
    struct pinctrl_state *pins_default;  /* 正常 I2C 模式 pinctrl 状态 */
    struct pinctrl_state *pins_gpio;     /* 恢复期间 GPIO 模式 pinctrl 状态 */
};
```

`i2c-core-base.c` 第 179-196 行展示了恢复机制与 GPIO 子系统的耦合（通过 `gpiod_get_value_cansleep` / `gpiod_set_value_cansleep`）：

```c
static int get_scl_gpio_value(struct i2c_adapter *adap)
{
    return gpiod_get_value_cansleep(adap->bus_recovery_info->scl_gpiod);
}

static void set_scl_gpio_value(struct i2c_adapter *adap, int val)
{
    gpiod_set_value_cansleep(adap->bus_recovery_info->scl_gpiod, val);
}
```

恢复流程：通过 pinctrl 将 SCL/SDA 从 I2C 功能切换到普通 GPIO 模式 → 手动生成 9 个时钟脉冲 → 发送 STOP 条件 → 切回 I2C 功能模式。

---

## 4. SPI 子系统

### 4.1 核心数据结构

#### struct spi_device

`include/linux/spi/spi.h` 第 194 行，代表 SPI 总线上的一个从设备：

```c
struct spi_device {
    struct device       dev;
    struct spi_controller *controller;
    u32                 max_speed_hz;
    u8                  bits_per_word;  /* 0 = 默认 8 位 */
    bool                rt;             /* 使用实时优先级 pump 线程 */
    u32                 mode;
    /* 内核保留模式标志（spi/spi.h 200-221 行）: */
    /* SPI_NO_TX        = BIT(31)  无发送线 */
    /* SPI_NO_RX        = BIT(30)  无接收线 */
    /* SPI_TPM_HW_FLOW  = BIT(29)  TPM 硬件流控 */

    int                 irq;
    void                *controller_state;
    void                *controller_data;
    char                modalias[SPI_NAME_SIZE];
    const char          *driver_override;
    struct spi_statistics __percpu *pcpu_statistics;

    /* CS 时序（spi_delay 包含 value + unit 字段）*/
    struct spi_delay    word_delay;   /* 字间延迟 */
    struct spi_delay    cs_setup;     /* CS 建立时间 */
    struct spi_delay    cs_hold;      /* CS 保持时间 */
    struct spi_delay    cs_inactive;  /* CS 去激活延迟 */

    /* 多 CS 支持（SPI_DEVICE_CS_CNT_MAX = 4）*/
    u8                  chip_select[SPI_DEVICE_CS_CNT_MAX];
    u8                  num_chipselect;
    u32                 cs_index_mask : SPI_DEVICE_CS_CNT_MAX;
    struct gpio_desc    *cs_gpiod[SPI_DEVICE_CS_CNT_MAX]; /* GPIO CS 描述符 */

    /* 多数据通道（SPI_DEVICE_DATA_LANE_CNT_MAX = 8）*/
    u8                  tx_lane_map[SPI_DEVICE_DATA_LANE_CNT_MAX];
    u8                  num_tx_lanes;
    u8                  rx_lane_map[SPI_DEVICE_DATA_LANE_CNT_MAX];
    u8                  num_rx_lanes;
};
```

`spi_is_csgpiod()`（`spi.h` 第 329 行）检查是否使用 GPIO CS：

```c
static inline bool spi_is_csgpiod(struct spi_device *spi)
{
    u8 idx;
    for (idx = 0; idx < spi->num_chipselect; idx++) {
        if (spi_get_csgpiod(spi, idx))
            return true;
    }
    return false;
}
```

#### struct spi_controller

`include/linux/spi/spi.h` 第 573 行起，是 SPI 子系统中最复杂的结构体：

```c
struct spi_controller {
    struct device   dev;
    struct list_head list;         /* 全局 spi_controller_list 节点 */
    s16             bus_num;       /* 总线编号（-1 则动态分配）*/
    u16             num_chipselect;
    u16             dma_alignment;
    u32             mode_bits;     /* 支持的模式标志 */
    u32             bits_per_word_mask;
    u32             min_speed_hz;
    u32             max_speed_hz;
    u16             flags;
    /* SPI_CONTROLLER_HALF_DUPLEX = BIT(0)  半双工 */
    /* SPI_CONTROLLER_NO_RX      = BIT(1)  无接收 */
    /* SPI_CONTROLLER_NO_TX      = BIT(2)  无发送 */
    /* SPI_CONTROLLER_MUST_RX    = BIT(3)  必须接收 */
    /* SPI_CONTROLLER_MUST_TX    = BIT(4)  必须发送 */
    /* SPI_CONTROLLER_GPIO_SS    = BIT(5)  必须用 GPIO 做 CS */
    /* SPI_CONTROLLER_MULTI_CS   = BIT(7)  多 CS 同时激活 */

    bool            devm_allocated;
    union {
        bool        slave;   /* SPI slave 控制器标志 */
        bool        target;  /* 同上（新名称）*/
    };

    /* 传输大小限制回调 */
    size_t (*max_transfer_size)(struct spi_device *spi);
    size_t (*max_message_size)(struct spi_device *spi);

    struct mutex    io_mutex;
    struct mutex    add_lock;

    /* 总线锁（用于独占访问）*/
    spinlock_t      bus_lock_spinlock;
    struct mutex    bus_lock_mutex;
    bool            bus_lock_flag;

    /* 驱动操作回调 */
    int  (*setup)(struct spi_device *spi);
    int  (*set_cs_timing)(struct spi_device *spi);
    int  (*transfer)(struct spi_device *spi, struct spi_message *mesg);
    void (*cleanup)(struct spi_device *spi);

    /* DMA 支持 */
    bool (*can_dma)(struct spi_controller *ctlr, struct spi_device *spi,
                    struct spi_transfer *xfer);
    struct device   *dma_map_dev;
    struct device   *cur_rx_dma_dev;
    struct device   *cur_tx_dma_dev;

    /* 通用消息队列（kthread 泵）*/
    bool                queued;
    struct kthread_worker *kworker;
    struct kthread_work  pump_messages;
    spinlock_t          queue_lock;
    struct list_head    queue;
    struct spi_message  *cur_msg;
    struct completion   cur_msg_completion;
    bool                busy;
    bool                running;
    bool                rt;
    bool                auto_runtime_pm;
    bool                fallback;   /* DMA 失败时回退 PIO */

    /* 高级驱动接口（与 transfer() 互斥）*/
    int  (*optimize_message)(struct spi_message *msg);
    int  (*unoptimize_message)(struct spi_message *msg);
    int  (*prepare_transfer_hardware)(struct spi_controller *ctlr);
    int  (*transfer_one_message)(struct spi_controller *ctlr,
                                  struct spi_message *mesg);
    int  (*unprepare_transfer_hardware)(struct spi_controller *ctlr);
    int  (*prepare_message)(struct spi_controller *ctlr, ...);
    int  (*unprepare_message)(struct spi_controller *ctlr, ...);
    void (*set_cs)(struct spi_device *spi, bool enable);
    int  (*transfer_one)(struct spi_controller *ctlr,
                          struct spi_device *spi, struct spi_transfer *xfer);
    void (*handle_err)(struct spi_controller *ctlr, struct spi_message *msg);

    /* SPI memory 优化接口 */
    const struct spi_controller_mem_ops *mem_ops;
    const struct spi_controller_mem_caps *mem_caps;

    /* offload 支持（硬件加速）*/
    struct spi_offload *(*get_offload)(struct spi_device *spi,
                                        const struct spi_offload_config *config);
    void (*put_offload)(struct spi_offload *offload);

    /* GPIO CS */
    struct gpio_desc    **cs_gpiods;
    bool                use_gpio_descriptors;
    s8                  unused_native_cs;
    s8                  max_native_cs;

    /* DMA 通道（来自 dmaengine）*/
    struct dma_chan     *dma_tx;
    struct dma_chan     *dma_rx;
    void                *dummy_rx;  /* 全双工设备的哑接收缓冲 */
    void                *dummy_tx;  /* 全双工设备的哑发送缓冲 */

    struct spi_statistics __percpu *pcpu_statistics;
    size_t              max_dma_len;

    bool                ptp_sts_supported; /* 支持 PTP 时间戳 */
    bool                queue_empty;       /* sync 快速路径标志 */
    bool                must_async;        /* 禁用快速路径 */
    bool                defer_optimize_message;
};
```

#### struct spi_transfer

`include/linux/spi/spi.h` 第 1104 行，代表一次读/写缓冲区对：

```c
struct spi_transfer {
    const void  *tx_buf;    /* 发送缓冲区（NULL 发送哑数据）*/
    void        *rx_buf;    /* 接收缓冲区（NULL 丢弃接收数据）*/
    unsigned    len;

    u16         error;
    /* SPI_TRANS_FAIL_NO_START = BIT(0)  DMA 未能启动（可回退 PIO）*/
    /* SPI_TRANS_FAIL_IO       = BIT(1)  IO 错误 */

    bool        tx_sg_mapped;
    bool        rx_sg_mapped;
    struct sg_table tx_sg;      /* DMA scatter-gather 表 */
    struct sg_table rx_sg;
    dma_addr_t  tx_dma;
    dma_addr_t  rx_dma;

    unsigned    cs_off:1;      /* 传输期间 CS 无效 */
    unsigned    cs_change:1;   /* 传输后切换 CS 状态 */
    unsigned    tx_nbits:4;    /* 发送位宽 */
    unsigned    rx_nbits:4;    /* 接收位宽 */
    /* SPI_NBITS_SINGLE = 0x01  单线 SPI */
    /* SPI_NBITS_DUAL   = 0x02  双线 DSPI */
    /* SPI_NBITS_QUAD   = 0x04  四线 QSPI */
    /* SPI_NBITS_OCTAL  = 0x08  八线 OSPI */

    unsigned    multi_lane_mode: 2;
    /* SPI_MULTI_LANE_MODE_SINGLE = 0  单通道 */
    /* SPI_MULTI_LANE_MODE_STRIPE = 1  各通道传不同数据 */
    /* SPI_MULTI_LANE_MODE_MIRROR = 2  各通道传相同数据 */

    bool        dtr_mode;           /* DDR（双速率）传输 */
    u8          bits_per_word;      /* 本次字长（覆盖设备默认） */
    struct spi_delay delay;
    struct spi_delay cs_change_delay;
    struct spi_delay word_delay;
    u32         speed_hz;           /* 本次速率（覆盖设备默认） */
    u32         effective_speed_hz; /* 实际执行速率 */

    struct list_head transfer_list; /* 链入 spi_message.transfers */
};
```

#### struct spi_message

`include/linux/spi/spi.h` 第 1195 行，代表一个原子 SPI 事务：

```c
struct spi_message {
    struct list_head    transfers;   /* spi_transfer 链表（有序）*/
    struct spi_device   *spi;
    bool    pre_optimized;  /* 驱动已预优化 */
    bool    optimized;      /* 核心已完成优化 */
    bool    prepared;       /* prepare_message 已调用 */
    int     status;         /* 0 成功，负值错误 */
    void    (*complete)(void *context);  /* 完成回调 */
    void    *context;
    unsigned    frame_length;   /* 消息总字节数 */
    unsigned    actual_length;  /* 实际传输字节数 */
    struct list_head    queue;  /* 控制器队列节点 */
    void    *state;
    void    *opt_state;         /* 优化阶段私有状态 */
    struct spi_offload  *offload;
    struct list_head    resources; /* spi_res 资源链表 */
};
```

SPI 总线注册（`spi.c` 第 459 行）：

```c
const struct bus_type spi_bus_type = {
    .name     = "spi",
    .dev_groups = spi_dev_groups,
    .match    = spi_match_device,
    .uevent   = spi_uevent,
    .probe    = spi_probe,
    .remove   = spi_remove,
    .shutdown = spi_shutdown,
};
EXPORT_SYMBOL_GPL(spi_bus_type);
```

`spi_alloc_device()`（`spi.c` 第 564 行）分配 SPI 设备：

```c
struct spi_device *spi_alloc_device(struct spi_controller *ctlr)
{
    struct spi_device *spi;
    if (!spi_controller_get(ctlr))
        return NULL;

    spi = kzalloc_obj(*spi);
    spi->pcpu_statistics = spi_alloc_pcpu_stats(NULL);
    spi->controller  = ctlr;
    spi->dev.parent  = &ctlr->dev;
    spi->dev.bus     = &spi_bus_type;
    spi->dev.release = spidev_release;
    spi->mode        = ctlr->buswidth_override_bits;
    spi->num_chipselect = 1;
    device_initialize(&spi->dev);
    return spi;
}
EXPORT_SYMBOL_GPL(spi_alloc_device);
```

### 4.2 消息传输机制

SPI 核心采用 kthread 消息泵模式，避免阻塞调用者。

#### 驱动注册方式

```c
/* 简单模式 - 实现 transfer_one */
ctlr->transfer_one = my_transfer_one;    /* 单次 transfer 传输 */

/* 高级模式 - 实现 transfer_one_message */
ctlr->transfer_one_message = my_handle_message;  /* 完整消息处理 */

/* 最简模式 - 实现 transfer */
ctlr->transfer = my_transfer;  /* 直接投递到队列 */
```

#### 消息提交与执行流程

```
spi_sync(spi, msg)
  |
  +-- spi_async(spi, msg)
        |
        +-- ctlr->transfer(spi, msg)
              |
              +-- [若 ctlr->queued = true]
              |     spin_lock(queue_lock)
              |     list_add_tail(msg, &ctlr->queue)
              |     spin_unlock(queue_lock)
              |     kthread_queue_work(kworker, &pump_messages)
              |     [spi_sync: 等待 msg->complete 被调用]
              |
              +-- [kthread 泵: spi_pump_messages()]
                    |
                    +-- ctlr->prepare_transfer_hardware()
                    |
                    +-- [内置 transfer_one_message]
                    |     spi_set_cs(spi, true)  激活 CS
                    |     for each xfer in msg->transfers:
                    |         ctlr->prepare_message()
                    |         [DMA: __spi_map_msg()]
                    |         ctlr->transfer_one(ctlr, spi, xfer)
                    |         [等待 xfer_completion 或 DMA 中断]
                    |         [DMA: __spi_unmap_msg()]
                    |     spi_set_cs(spi, false) 释放 CS
                    |
                    +-- ctlr->unprepare_transfer_hardware()
                    |
                    +-- msg->complete(msg->context)
```

#### 统计信息（per-CPU）

`spi.c` 第 99-119 行实现了 per-CPU 统计，避免锁竞争：

```c
static struct spi_statistics __percpu *spi_alloc_pcpu_stats(struct device *dev)
{
    struct spi_statistics __percpu *pcpu_stats;
    /* 使用 per-CPU 统计避免缓存竞争 */
    for_each_possible_cpu(cpu) {
        struct spi_statistics *stat = per_cpu_ptr(pcpu_stats, cpu);
        u64_stats_init(&stat->syncp);
    }
    return pcpu_stats;
}
```

统计字段通过 sysfs 暴露：`messages`、`transfers`、`errors`、`timedout`、`bytes_tx`、`bytes_rx`、`transfer_bytes_histo[17]`（按传输大小分档的直方图）。

### 4.3 DMA-based SPI transfer

`drivers/spi/spi.c` 第 1120 行起实现了核心的 DMA 映射支持。

#### DMA 映射流程

`__spi_map_msg()`（`spi.c` 第 1222 行）：

```c
static int __spi_map_msg(struct spi_controller *ctlr, struct spi_message *msg)
{
    struct device *tx_dev, *rx_dev;
    struct spi_transfer *xfer;

    if (!ctlr->can_dma)
        return 0;

    /* 确定 DMA 设备（tx/rx 可以分别不同的 DMA 控制器）*/
    if (ctlr->dma_tx)
        tx_dev = ctlr->dma_tx->device->dev;
    else if (ctlr->dma_map_dev)
        tx_dev = ctlr->dma_map_dev;
    else
        tx_dev = ctlr->dev.parent;

    /* rx_dev 类似 ... */

    list_for_each_entry(xfer, &msg->transfers, transfer_list) {
        unsigned long attrs = DMA_ATTR_SKIP_CPU_SYNC;
        /* 对每个 transfer 分别映射 tx 和 rx 缓冲 */
        /* spi_map_buf(ctlr, tx_dev, &xfer->tx_sg, ...) */
        /* spi_map_buf(ctlr, rx_dev, &xfer->rx_sg, ...) */
    }
}
```

`spi_map_buf_attrs()`（第 1121 行）处理三种内存类型：

```c
static int spi_map_buf_attrs(struct spi_controller *ctlr, struct device *dev,
                              struct sg_table *sgt, void *buf, size_t len,
                              enum dma_data_direction dir, unsigned long attrs)
{
    const bool vmalloced_buf = is_vmalloc_addr(buf);
    unsigned int max_seg_size = dma_get_max_seg_size(dev);

    if (vmalloced_buf || kmap_buf) {
        /* vmalloc/kmap 内存：逐页建立 scatter-gather */
        desc_len = min_t(unsigned long, max_seg_size, PAGE_SIZE);
        sgs = DIV_ROUND_UP(len + offset_in_page(buf), desc_len);
    } else if (virt_addr_valid(buf)) {
        /* 普通内核内存：按 max_dma_len 分段 */
        desc_len = min_t(size_t, max_seg_size, ctlr->max_dma_len);
        sgs = DIV_ROUND_UP(len, desc_len);
    } else {
        return -EINVAL;
    }

    ret = sg_alloc_table(sgt, sgs, GFP_KERNEL);
    /* ... 填充 scatter-gather 条目 ... */
    ret = dma_map_sgtable(dev, sgt, dir, attrs);
}
```

DMA 完成后通过 `spi_unmap_buf()`（第 1216 行）解映射：

```c
void spi_unmap_buf(struct spi_controller *ctlr, struct device *dev,
                   struct sg_table *sgt, enum dma_data_direction dir)
{
    dma_unmap_sgtable(dev, sgt, dir, 0);
    sg_free_table(sgt);
    sgt->orig_nents = 0;
    sgt->nents = 0;
}
```

#### DMA 传输完整生命周期

```
1. 协议驱动构造 spi_message，填充 spi_transfer 链表
2. spi_sync() -> spi_async() -> ctlr->transfer()
3. __spi_map_msg()             DMA 映射所有 transfers
4. ctlr->prepare_message()     控制器准备（如设置 DMA 描述符）
5. ctlr->transfer_one() (每个 transfer)
   |-- 向 dmaengine 提交 DMA 请求
   |-- 等待 DMA 完成中断
   |-- 若 error=SPI_TRANS_FAIL_NO_START 且 fallback:
   |       回退 PIO 重试
   |-- spi_finalize_current_transfer()
6. __spi_unmap_msg()           DMA 解映射
7. ctlr->unprepare_message()
8. msg->complete(context)      通知调用者
```

### 4.4 SPI NOR Flash 驱动

`drivers/mtd/spi-nor/core.c` 实现了 SPI NOR Flash 的通用驱动，构建在 `spi-mem` 抽象层之上。

#### spi-mem 操作结构

`include/linux/spi/spi-mem.h` 定义了 `spi_mem_op`，将 SPI NOR 操作（命令+地址+哑周期+数据）统一封装：

```c
struct spi_mem_op {
    struct {
        u8  buswidth;   /* 命令阶段总线宽度 */
        u8  opcode;     /* 操作码（如 0x03=READ, 0x02=PAGE_PROG, 0xD8=SECTOR_ERASE）*/
        u8  dtr;        /* DDR 模式 */
    } cmd;
    struct {
        u8  buswidth;
        u8  dtr;
        u8  nbytes;     /* 地址字节数（3 或 4）*/
        u64 val;        /* 地址值 */
    } addr;
    struct {
        u8  buswidth;
        u8  dtr;
        u8  ncycles;    /* 哑周期数（适配读取延迟）*/
    } dummy;
    struct {
        u8  buswidth;
        u8  dtr;
        enum spi_mem_data_dir dir;  /* SPI_MEM_DATA_IN / OUT */
        unsigned int    nbytes;
        union {
            void        *in;
            const void  *out;
        } buf;
    } data;
};
```

#### SPI NOR 操作设置

`spi_nor_spimem_setup_op()`（`core.c` 第 82 行）根据当前协议模式设置操作参数：

```c
void spi_nor_spimem_setup_op(const struct spi_nor *nor,
                              struct spi_mem_op *op,
                              const enum spi_nor_protocol proto)
{
    op->cmd.buswidth = spi_nor_get_protocol_inst_nbits(proto);
    if (op->addr.nbytes)
        op->addr.buswidth = spi_nor_get_protocol_addr_nbits(proto);
    if (op->dummy.ncycles)
        op->dummy.buswidth = spi_nor_get_protocol_addr_nbits(proto);
    if (op->data.nbytes)
        op->data.buswidth = spi_nor_get_protocol_data_nbits(proto);
    if (spi_nor_protocol_is_dtr(proto)) {
        /* DTR 模式需要命令扩展字节 */
        u8 ext = spi_nor_get_cmd_ext(nor, op);
        op->cmd.dtr    = true;
        op->addr.dtr   = true;
        op->dummy.dtr  = true;
        op->data.dtr   = true;
        op->cmd.opcode = (op->cmd.opcode << 8) | ext;
        op->cmd.nbytes = 2;
    }
}
```

#### SPI NOR 协议模式

| 模式 | 命令 | 地址 | 哑周期 | 数据 | 说明 |
|------|------|------|--------|------|------|
| 1-1-1 | 1线 | 1线 | 1线 | 1线 | 标准 SPI |
| 1-1-2 | 1线 | 1线 | 1线 | 2线 | Dual Output |
| 1-2-2 | 1线 | 2线 | 2线 | 2线 | Dual I/O |
| 1-1-4 | 1线 | 1线 | 1线 | 4线 | Quad Output |
| 1-4-4 | 1线 | 4线 | 4线 | 4线 | Quad I/O |
| 4-4-4 | 4线 | 4线 | 4线 | 4线 | QPI |
| 8-8-8 | 8线 | 8线 | 8线 | 8线 | OPI（Octal）|

#### spi-mem 执行路径

```
spi_nor_spimem_exec_op()           [core.c:154]
  |
  +-- spi_mem_exec_op(nor->spimem, op)
        |
        +-- [若控制器有 mem_ops->exec_op]
        |     ctlr->mem_ops->exec_op(spimem, op)
        |     [QSPI 控制器硬件加速路径]
        |
        +-- [否则转换为标准 spi_message]
              __spi_mem_exec_op()
                构造 spi_transfer 链表
                spi_sync(spimem->spi, &msg)
```

控制器若实现 `mem_ops`（如 QSPI 控制器），可以绕过通用 SPI 传输栈，直接使用硬件的 XIP（Execute In Place）或内存映射模式，显著提升 NOR Flash 读取性能。

---

## 5. 三大总线横向对比

### 电气特性对比

| 特性 | GPIO | I2C | SPI |
|------|------|-----|-----|
| 信号线数 | 1 per pin | 2 (SCL+SDA) | 4+ (SCLK,MOSI,MISO,CS) |
| 拓扑 | 点对点 | 多主多从总线 | 点对多（星形）|
| 最大速率 | 取决于硬件 | 5 MHz (UFM) | 数十至数百 MHz |
| 双工模式 | N/A | 半双工 | 全双工 |
| 地址机制 | N/A | 7/10bit 软件地址 | 硬件 CS 选片 |
| 错误检测 | N/A | ACK/NACK | 无（应用层实现）|
| 总线仲裁 | N/A | 有（多主场景）| 无 |

### 内核对象模型对比

```
GPIO 子系统                I2C 子系统               SPI 子系统
--------------             ---------------          ----------------
gpio_chip                  i2c_adapter              spi_controller
  (硬件抽象层)                (总线控制器)              (总线控制器)
  .get/.set                  .algo->xfer              .transfer_one
  .direction_*               .algo->smbus_xfer        .transfer_one_message
  .to_irq                    .bus_lock(rt_mutex)      .can_dma
  .irq(gpio_irq_chip)                                 .dma_tx/.dma_rx
     |                           |                         |
     | 包含 ngpio 个              | 一对多                   | 一对多
     v                           v                         v
gpio_device                i2c_client               spi_device
  (设备生命周期)               (从设备实例)              (从设备实例)
  .descs[]                   .addr                    .chip_select[]
  .chrdev(/dev/gpiochipN)    .irq                     .cs_gpiod[]
  .srcu(chip 保护)           .debugfs                 .mode
     |                           |                         |
     | ngpio 个                  | 绑定                    | 绑定
     v                           v                         v
gpio_desc                  i2c_driver               spi_driver
  (每 pin 句柄)               (协议驱动)                (协议驱动)
  .flags                     .probe()                 .probe()
  .label(rcu)                .id_table                .id_table
  .gdev                      .detect()
```

### Bus Type 注册对比

| 子系统 | bus_type 名称 | 源文件行号 | 关键特性 |
|--------|--------------|-----------|---------|
| GPIO | `"gpio"` | `gpiolib.c:73` | 仅 match，无 probe |
| I2C | `"i2c"` | `i2c-core-base.c:695` | 完整 probe/remove/shutdown |
| SPI | `"spi"` | `spi.c:459` | 完整 probe/remove/shutdown |

GPIO bus 的 `match` 函数（`gpiolib.c` 第 60 行）特殊处理固件节点：

```c
static int gpio_bus_match(struct device *dev, const struct device_driver *drv)
{
    struct fwnode_handle *fwnode = dev_fwnode(dev);
    /* 仅当 fwnode 尚未有对应 struct device 时才匹配 */
    if (fwnode && fwnode->dev != dev)
        return 0;
    return 1;
}
```

### 用户空间接口对比

```
+--------------------+--------------------+--------------------+
|       GPIO         |        I2C         |        SPI         |
+--------------------+--------------------+--------------------+
| /dev/gpiochipN     | /dev/i2c-N         | /dev/spidevN.M     |
| (ioctl v2 API)     | (read/write/       | (ioctl:            |
| GPIO_V2_GET_LINE   |  ioctl I2C_RDWR    | SPI_IOC_MESSAGE)   |
| GPIO_V2_LINE_EVENT |  I2C_SMBUS)        |                    |
+--------------------+--------------------+--------------------+
| /sys/class/gpio/   | /sys/bus/i2c/      | /sys/bus/spi/      |
| (legacy sysfs)     | devices/           | devices/           |
| /sys/bus/gpio/     |                    |                    |
+--------------------+--------------------+--------------------+
| libgpiod           | python-smbus       | spidev (Python)    |
| (推荐用户态库)     | i2c-tools          | pyftdi             |
+--------------------+--------------------+--------------------+
```

### 中断支持对比

| 子系统 | 中断机制 | 说明 |
|--------|---------|------|
| GPIO | IRQ domain + gpio_irq_chip | gpio_chip 内嵌，支持扁平/层次两种 domain |
| I2C | 通过 client->irq | DT/ACPI 指定；SMBus Host Notify 走独立 irq_domain |
| SPI | 通过 spi->irq | DT `of_irq_get()` 或 ACPI GPIO 中断 |

### DMA 支持对比

| 子系统 | DMA 支持 | 实现机制 |
|--------|---------|---------|
| GPIO | 无 | N/A |
| I2C | 部分（取决于控制器）| `I2C_M_DMA_SAFE` 标志；控制器自行实现 |
| SPI | 完整框架支持 | `spi_controller.can_dma` + dmaengine + scatter-gather |

### 电源管理

三个子系统都集成了 Linux 的 PM 框架：

- GPIO：`gpiodev_release()` 处理设备移除时的清理，hog 引脚在系统休眠时保持状态
- I2C：`i2c_mark_adapter_suspended()` 挂起时拒绝新传输；`xfer_atomic` 支持极晚期访问
- SPI：`spi_controller_suspend()`/`resume()` + `auto_runtime_pm` 自动管理运行时 PM

---

## 6. 总结

### GPIO 子系统要点

1. **三层结构**：`gpio_chip`（驱动层，操作回调）→ `gpio_device`（生命周期管理，SRCU 保护）→ `gpio_desc`（用户句柄，RCU 标签）。`gpio_device` 的 SRCU 机制确保热插拔安全——即使 chip 被移除，持有 desc 的用户仍可安全运行。

2. **API 演进**：旧式整数 GPIO API 已废弃，新式 `gpiod_*` API 基于描述符，自动处理 active-low/open-drain，通过 DT/ACPI 原生枚举。全局 GPIO 号空间（动态分配从 512 开始）本身也在逐步退出历史。

3. **IRQ 整合**：`gpio_irq_chip` 结构实现从 GPIO 硬件偏移号到 Linux IRQ 号的完整映射，支持扁平和层次化两种 IRQ domain 模式。I2C/SPI GPIO 扩展器（`can_sleep=true`）强制使用线程 IRQ。

4. **用户接口演进**：`/sys/class/gpio`（legacy）→ 字符设备 ioctl v1（废弃）→ 字符设备 ioctl v2（当前推荐，libgpiod 使用，支持批量操作和带时间戳事件）。

### I2C 子系统要点

1. **三角关系**：`i2c_adapter`（总线，含 `rt_mutex`）、`i2c_client`（从设备）、`i2c_driver`（协议驱动）。`i2c_algorithm` 是硬件抽象核心，`xfer_atomic` 支持极端场景（关机期间 PMIC 访问）。

2. **SMBus 透明兼容**：若控制器不提供 `smbus_xfer`，内核自动将 7 种 SMBus 操作转换为等价 I2C 消息。SMBus Host Notify 通过独立 `irq_domain` 为每个设备地址提供虚拟 IRQ。

3. **多平台枚举**：设备匹配按 DT compatible → ACPI `_HID/_CID` → `i2c_device_id` 顺序尝试，覆盖嵌入式和 x86 平台。

4. **regmap 集成**：`regmap-i2c` 提供 SMBus byte/word/Raw I2C 三种后端，加上可选的寄存器缓存（rbtree/flat/maple），大幅简化驱动开发。

5. **总线恢复**：`i2c_bus_recovery_info` 通过 pinctrl 将 I2C 引脚临时切换为 GPIO 模式，实现标准 9-clocks 恢复，解决从设备死锁问题。

### SPI 子系统要点

1. **全双工消息模型**：`spi_message` 包含多个 `spi_transfer`，每个 transfer 可独立设置速率、字长、位宽（1/2/4/8 线，支持 DDR）和延迟。消息传输期间片选保持活动，具有原子性。

2. **kthread 消息泵**：通用队列机制将传输请求异步化，`spi_sync()` 在内部等待完成。驱动可实现 `transfer_one`（简单模式，推荐）或 `transfer_one_message`（完整控制）。`queue_empty` 快速路径允许同步传输跳过队列直接执行。

3. **完整 DMA 支持**：核心提供 scatter-gather 映射框架，透明处理 vmalloc/kmap/普通内存的差异，tx/rx 可使用不同 DMA 控制器，`fallback=true` 时 DMA 失败自动回退 PIO。

4. **SPI NOR 抽象**：`spi-mem` 层将 NOR Flash 操作统一为 `spi_mem_op`（cmd+addr+dummy+data 四段式），支持从 1-1-1 标准 SPI 到 8-8-8 Octal DDR 的所有协议模式。控制器可实现 `mem_ops` 硬件加速路径（QSPI XIP 等）。

### 三大总线的设计哲学

Linux 内核对这三个子系统的设计体现了一致的工程原则：

- **抽象分层**：硬件抽象层（chip/adapter/controller）与协议驱动层解耦，通过回调函数连接，驱动只需实现必要回调
- **设备模型集成**：所有对象都嵌入 `struct device`，受益于统一的引用计数、sysfs 导出、devres 资源管理、电源管理
- **多固件平台支持**：同一套枚举代码通过 DT/OF、ACPI、硬编码（board_info）三条路径工作
- **生命周期安全**：大量使用 devres（`devm_*`）、SRCU、RCU、rt_mutex 等机制保证并发和热插拔安全
- **向后兼容**：新 API（gpiod、xfer 替代 master_xfer、target 替代 slave）通过 union 或宏保持与旧驱动的编译兼容

---

*由 Claude Code 分析生成*

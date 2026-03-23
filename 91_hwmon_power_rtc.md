# Linux 内核子系统深度分析：hwmon + Power Supply + RTC

> 本文基于 Linux 内核源码（主线 master 分支，commit 8a30aeb0d）进行深度分析，所有代码引用均指向真实文件与行号。

---

## 目录

1. [总体架构概览](#1-总体架构概览)
2. [hwmon 硬件监控子系统](#2-hwmon-硬件监控子系统)
   - 2.1 核心数据结构
   - 2.2 传感器注册机制（hwmon_device_register_with_info）
   - 2.3 sysfs 属性自动生成
   - 2.4 事件通知与报警
3. [Power Supply 电源管理子系统](#3-power-supply-电源管理子系统)
   - 3.1 核心数据结构
   - 3.2 电源设备注册流程
   - 3.3 关键属性：capacity、status、health
   - 3.4 uevent 机制
   - 3.5 电池信息（battery_info）与 CC/CV 充电模型
4. [RTC 实时时钟子系统](#4-rtc-实时时钟子系统)
   - 4.1 核心数据结构
   - 4.2 rtc_class_ops 操作接口
   - 4.3 设备注册流程
   - 4.4 Alarm 闹钟功能
   - 4.5 hctosys：硬件时钟同步系统时间
5. [三个子系统驱动注册模式对比](#5-三个子系统驱动注册模式对比)
6. [与热管理（thermal）框架的联动](#6-与热管理thermal框架的联动)
7. [用户空间接口](#7-用户空间接口)
8. [典型驱动实现示例](#8-典型驱动实现示例)
9. [总结](#9-总结)

---

## 1. 总体架构概览

这三个子系统都围绕着 Linux **设备模型（driver model）** 构建，均以 `struct class` 为核心抽象，向用户空间暴露 sysfs 节点，并与 thermal 框架、电源管理框架有深度集成。

```
用户空间
  |
  |  /sys/class/hwmon/hwmon0/      /sys/class/power_supply/BAT0/    /dev/rtc0
  |  /sys/class/hwmon/hwmon1/      /sys/class/power_supply/AC/      /proc/driver/rtc
  |
  +-----------------------------+----------------------------------+------------------+
  |                             |                                  |                  |
  v                             v                                  v                  v
sysfs / chardev 层
  |                             |                                  |
  v                             v                                  v
+----------------+    +----------------------+    +-----------------------------+
|  hwmon 子系统  |    |  power_supply 子系统 |    |       RTC 子系统            |
|                |    |                      |    |                             |
| hwmon_class    |    | power_supply_class   |    | rtc_class                   |
| hwmon_ida      |    | BLOCKING_NOTIFIER    |    | rtc_ida                     |
| struct         |    | struct               |    | struct rtc_device           |
|  hwmon_device  |    |  power_supply        |    |   + struct cdev (char_dev)  |
+-------+--------+    +---------+------------+    +----------+------------------+
        |                       |                            |
        v                       v                            v
+----------------+    +----------------------+    +-----------------------------+
| hwmon_chip_info|    | power_supply_desc    |    | rtc_class_ops               |
| hwmon_ops      |    |  .get_property()     |    |  .read_time()               |
|  .is_visible() |    |  .set_property()     |    |  .set_time()                |
|  .read()       |    |  .external_power_    |    |  .read_alarm()              |
|  .write()      |    |    changed()         |    |  .set_alarm()               |
+-------+--------+    +---------+------------+    +----------+------------------+
        |                       |                            |
        v                       v                            v
+----------------+    +----------------------+    +-----------------------------+
| 具体硬件驱动   |    | 具体硬件驱动          |    | 具体硬件驱动                 |
| (lm75, k10temp |    | (bq27xxx, max17042,  |    | (ds1307, pcf8563,           |
|  nct6775, ...)  |    |  axp20x, ...)        |    |  rtc-cmos, ...)             |
+----------------+    +----------------------+    +-----------------------------+
        |                       |                            |
        +--------- thermal 框架联动 ---------+               |
                                                             |
                              PM（电源管理）suspend/resume --+
```

三个子系统共同遵循以下设计原则：

- **class 机制**：通过 `class_register()` 注册内核类，自动在 `/sys/class/` 下创建目录。
- **IDA 分配 ID**：`DEFINE_IDA()` 用于分配设备编号（hwmon0、rtc0 等）。
- **devm 资源管理**：推荐使用 `devm_*` 系列函数，驱动卸载时自动释放资源。
- **subsys_initcall**：三者均使用 `subsys_initcall` 在内核启动早期初始化。

---

## 2. hwmon 硬件监控子系统

### 2.1 核心数据结构

**文件**：`drivers/hwmon/hwmon.c`，`include/linux/hwmon.h`

#### hwmon_device（内核内部结构）

```c
// drivers/hwmon/hwmon.c:35-44
struct hwmon_device {
    const char *name;
    const char *label;
    struct device dev;
    const struct hwmon_chip_info *chip;
    struct mutex lock;
    struct list_head tzdata;      // 关联的 thermal zone 列表
    struct attribute_group group;
    const struct attribute_group **groups;
};
```

`hwmon_device` 是内核内部封装，驱动通过 `hwmon_device_register_with_info()` 返回的 `struct device *` 来操作它，不直接访问此结构。`tzdata` 链表（`drivers/hwmon/hwmon.c:41`）维护了该 hwmon 设备关联的所有 thermal zone 数据（`hwmon_thermal_data`），这是 hwmon 与 thermal 框架联动的关键。

#### hwmon_device_attribute（sysfs 属性封装）

```c
// drivers/hwmon/hwmon.c:50-57
struct hwmon_device_attribute {
    struct device_attribute dev_attr;
    const struct hwmon_ops *ops;
    enum hwmon_sensor_types type;
    u32 attr;
    int index;
    char name[MAX_SYSFS_ATTR_NAME_LENGTH];  // 32 字节，drivers/hwmon/hwmon.c:48
};
```

每个 sysfs 属性文件（如 `temp1_input`）背后都对应一个 `hwmon_device_attribute` 实例。它记录了传感器类型（`hwmon_temp`）、属性（`hwmon_temp_input`）和通道索引（0-based），读写时会回调 `hwmon_ops` 中的 `read()`/`write()`。宏 `to_hwmon_attr(d)` 在 `drivers/hwmon/hwmon.c:59` 定义，用于从 `device_attribute` 反向获取此结构。

#### hwmon_chip_info 与 hwmon_channel_info（驱动描述表）

```c
// include/linux/hwmon.h:453-456
struct hwmon_chip_info {
    const struct hwmon_ops *ops;
    const struct hwmon_channel_info * const *info;  // NULL 结尾的指针数组
};

// include/linux/hwmon.h:435-438
struct hwmon_channel_info {
    enum hwmon_sensor_types type;
    const u32 *config;  // 每个通道的能力位掩码，NULL 结尾
};
```

驱动通过填充 `hwmon_chip_info` 的静态表来声明支持的传感器通道。`info` 指针数组以 `NULL` 结尾，每个元素描述一类传感器的所有通道，`config` 数组中每个 `u32` 的位对应一个属性（如 `HWMON_T_INPUT | HWMON_T_MAX | HWMON_T_CRIT`）。辅助宏 `HWMON_CHANNEL_INFO(stype, ...)` 定义于 `include/linux/hwmon.h:440-446`。

#### hwmon_ops（驱动回调接口）

```c
// include/linux/hwmon.h:417-427
struct hwmon_ops {
    umode_t visible;                          // 静态权限（非零时忽略 is_visible）
    umode_t (*is_visible)(const void *drvdata,
                          enum hwmon_sensor_types type,
                          u32 attr, int channel);
    int (*read)(struct device *dev,
                enum hwmon_sensor_types type,
                u32 attr, int channel, long *val);
    int (*read_string)(struct device *dev,
                       enum hwmon_sensor_types type,
                       u32 attr, int channel, const char **str);
    int (*write)(struct device *dev,
                 enum hwmon_sensor_types type,
                 u32 attr, int channel, long val);
};
```

`is_visible()` 在注册时被调用一次，决定每个属性是否创建及权限（`0444`/`0644`/`0`）。`read()` 和 `write()` 在用户空间读写 sysfs 文件时被调用，通过 `(type, attr, channel)` 三元组精确定位传感器和属性。字符串属性（如 `temp1_label`）使用 `read_string()` 而非 `read()`，通过 `is_string_attr()` 函数（`drivers/hwmon/hwmon.c:501-510`）判断。

#### 传感器类型枚举

```c
// include/linux/hwmon.h:20-33
enum hwmon_sensor_types {
    hwmon_chip,      // 芯片级属性（update_interval、alarms 等）
    hwmon_temp,      // 温度传感器
    hwmon_in,        // 电压输入
    hwmon_curr,      // 电流
    hwmon_power,     // 功率
    hwmon_energy,    // 能量（焦耳）
    hwmon_energy64,  // 64 位能量计数器
    hwmon_humidity,  // 湿度
    hwmon_fan,       // 风扇转速
    hwmon_pwm,       // PWM 风扇控制
    hwmon_intrusion, // 机箱入侵检测
    hwmon_max,
};
```

### 2.2 传感器注册机制（hwmon_device_register_with_info）

现代驱动推荐使用 `hwmon_device_register_with_info()`（`include/linux/hwmon.h:474`），旧版 `hwmon_device_register()` 和 `hwmon_device_register_with_groups()` 均已废弃，调用旧版本时会打印 `dev_warn` 警告（`drivers/hwmon/hwmon.c:1115-1116`）。

注册流程如下：

```
驱动 probe()
    |
    v
hwmon_device_register_with_info(dev, name, drvdata, chip, extra_groups)
    |  [drivers/hwmon/hwmon.c:1064-1077]
    |  参数校验：dev/name/chip 均不能为 NULL，
    |             chip->ops 需有 visible 或 is_visible，
    |             chip->info 不能为 NULL
    v
__hwmon_device_register(dev, name, drvdata, chip, extra_groups)
    |  [drivers/hwmon/hwmon.c:900-1023]
    |
    +-- ida_alloc(&hwmon_ida, GFP_KERNEL)       // 分配设备 ID
    |
    +-- kzalloc_obj(*hwdev)                      // 分配 hwmon_device
    |
    +-- __hwmon_create_attrs(drvdata, chip)       // 根据 chip->info 生成所有 sysfs 属性
    |   [drivers/hwmon/hwmon.c:870-897]
    |       |
    |       +-- 遍历 chip->info 数组
    |       +-- hwmon_num_channel_attrs()  计算总属性数（hweight32 统计位数）
    |       +-- hwmon_genattrs()           为每种传感器类型生成属性
    |           [drivers/hwmon/hwmon.c:831-868]
    |           +-- hwmon_genattr()        为单个属性生成 device_attribute
    |               [drivers/hwmon/hwmon.c:512-563]
    |               +-- hwmon_is_visible() 调用 ops->visible 或 ops->is_visible()
    |               +-- 设置 .show = hwmon_attr_show
    |               +-- 设置 .store = hwmon_attr_store
    |
    +-- hdev->class = &hwmon_class              // 绑定到 hwmon class
    +-- dev_set_name(hdev, "hwmon%d", id)       // 命名为 hwmon0/hwmon1/...
    +-- device_register(hdev)                   // 注册到设备模型
    |   [drivers/hwmon/hwmon.c:984]
    |
    +-- INIT_LIST_HEAD(&hwdev->tzdata)           // 初始化 thermal zone 列表
    |
    +-- 若 HWMON_C_REGISTER_TZ 标志置位（config[0] & HWMON_C_REGISTER_TZ）：
    |   hwmon_thermal_register_sensors(hdev)    // 注册 thermal zone
    |   [drivers/hwmon/hwmon.c:996]
    |
    +-- 若 HWMON_C_PEC 标志置位（I2C PEC 支持）：
        hwmon_pec_register(hdev)
        [drivers/hwmon/hwmon.c:1007]
```

关键函数 `hwmon_genattr()`（`drivers/hwmon/hwmon.c:512-563`）：

```c
// drivers/hwmon/hwmon.c:512-563
static struct attribute *hwmon_genattr(const void *drvdata,
                                       enum hwmon_sensor_types type,
                                       u32 attr, int index,
                                       const char *template,
                                       const struct hwmon_ops *ops)
{
    // ...
    mode = hwmon_is_visible(ops, drvdata, type, attr, index);
    if (!mode)
        return ERR_PTR(-ENOENT);   // 权限为 0，不创建此属性

    hattr = kzalloc_obj(*hattr);

    // 用 template 格式化属性名，如 "temp%d_input" -> "temp1_input"
    scnprintf(hattr->name, sizeof(hattr->name), template,
              index + hwmon_attr_base(type));

    hattr->type  = type;
    hattr->attr  = attr;
    hattr->index = index;
    hattr->ops   = ops;

    dattr->show  = is_string ? hwmon_attr_show_string : hwmon_attr_show;
    dattr->store = hwmon_attr_store;
    // ...
}
```

`devm_hwmon_device_register_with_info()`（`drivers/hwmon/hwmon.c:1196-1231`）是推荐的资源管理版本，通过 `devres_alloc` 注册清理回调，驱动 `remove()` 时自动调用 `hwmon_device_unregister()`。

### 2.3 sysfs 属性自动生成

hwmon 框架内置了完整的属性名模板表，驱动无需手工命名每个属性：

**温度属性模板**（`drivers/hwmon/hwmon.c:584-613`）：

```c
static const char * const hwmon_temp_attr_templates[] = {
    [hwmon_temp_enable]    = "temp%d_enable",
    [hwmon_temp_input]     = "temp%d_input",
    [hwmon_temp_type]      = "temp%d_type",
    [hwmon_temp_lcrit]     = "temp%d_lcrit",
    [hwmon_temp_min]       = "temp%d_min",
    [hwmon_temp_max]       = "temp%d_max",
    [hwmon_temp_crit]      = "temp%d_crit",
    [hwmon_temp_emergency] = "temp%d_emergency",
    [hwmon_temp_alarm]     = "temp%d_alarm",
    [hwmon_temp_fault]     = "temp%d_fault",
    [hwmon_temp_label]     = "temp%d_label",
    [hwmon_temp_lowest]    = "temp%d_lowest",
    [hwmon_temp_highest]   = "temp%d_highest",
    // ...共 28 个模板
};
```

**风扇属性模板**（`drivers/hwmon/hwmon.c:716-730`）：

```c
static const char * const hwmon_fan_attr_templates[] = {
    [hwmon_fan_input]     = "fan%d_input",
    [hwmon_fan_label]     = "fan%d_label",
    [hwmon_fan_min]       = "fan%d_min",
    [hwmon_fan_max]       = "fan%d_max",
    [hwmon_fan_div]       = "fan%d_div",
    [hwmon_fan_pulses]    = "fan%d_pulses",
    [hwmon_fan_target]    = "fan%d_target",
    [hwmon_fan_alarm]     = "fan%d_alarm",
    [hwmon_fan_fault]     = "fan%d_fault",
    // ...共 13 个模板
};
```

**电压属性模板**（`drivers/hwmon/hwmon.c:615-636`）：

```c
static const char * const hwmon_in_attr_templates[] = {
    [hwmon_in_input]   = "in%d_input",
    [hwmon_in_min]     = "in%d_min",
    [hwmon_in_max]     = "in%d_max",
    [hwmon_in_lcrit]   = "in%d_lcrit",
    [hwmon_in_crit]    = "in%d_crit",
    [hwmon_in_average] = "in%d_average",
    [hwmon_in_alarm]   = "in%d_alarm",
    // ...共 20 个模板
};
```

**PWM 属性模板**（`drivers/hwmon/hwmon.c:732-738`）：

```c
static const char * const hwmon_pwm_attr_templates[] = {
    [hwmon_pwm_input]              = "pwm%d",
    [hwmon_pwm_enable]             = "pwm%d_enable",
    [hwmon_pwm_mode]               = "pwm%d_mode",
    [hwmon_pwm_freq]               = "pwm%d_freq",
    [hwmon_pwm_auto_channels_temp] = "pwm%d_auto_channels_temp",
};
```

注意：电压通道编号从 0 开始（`in0_input`），而温度和风扇从 1 开始（`temp1_input`、`fan1_input`），这由 `hwmon_attr_base()` 函数控制（`drivers/hwmon/hwmon.c:314-319`）：

```c
// drivers/hwmon/hwmon.c:314-319
static int hwmon_attr_base(enum hwmon_sensor_types type)
{
    if (type == hwmon_in || type == hwmon_intrusion)
        return 0;
    return 1;
}
```

所有模板被组织在两个查找表中（`drivers/hwmon/hwmon.c:745-771`）：

```c
static const char * const *__templates[] = {
    [hwmon_chip]      = hwmon_chip_attrs,
    [hwmon_temp]      = hwmon_temp_attr_templates,
    [hwmon_in]        = hwmon_in_attr_templates,
    // ...
};

static const int __templates_size[] = {
    [hwmon_chip]      = ARRAY_SIZE(hwmon_chip_attrs),
    [hwmon_temp]      = ARRAY_SIZE(hwmon_temp_attr_templates),
    // ...
};
```

`hwmon_genattrs()` 通过 `__ffs(attr_mask)` 逐一提取每个置位的属性位（`drivers/hwmon/hwmon.c:853`），对应查表获取模板名后调用 `hwmon_genattr()`。

### 2.4 事件通知与报警

当传感器越限时，驱动调用 `hwmon_notify_event()` 通知用户空间（`drivers/hwmon/hwmon.c:773-803`）：

```c
// drivers/hwmon/hwmon.c:773-803
int hwmon_notify_event(struct device *dev, enum hwmon_sensor_types type,
                       u32 attr, int channel)
{
    char event[MAX_SYSFS_ATTR_NAME_LENGTH + 5];
    char sattr[MAX_SYSFS_ATTR_NAME_LENGTH];
    char *envp[] = { event, NULL };
    // ...

    scnprintf(sattr, MAX_SYSFS_ATTR_NAME_LENGTH, template, base + channel);
    scnprintf(event, sizeof(event), "NAME=%s", sattr);

    sysfs_notify(&dev->kobj, NULL, sattr);          // 唤醒 poll() 等待者
    kobject_uevent_env(&dev->kobj, KOBJ_CHANGE, envp);  // 发送 uevent

    if (type == hwmon_temp)
        hwmon_thermal_notify(dev, channel);          // 通知 thermal 框架更新

    return 0;
}
EXPORT_SYMBOL_GPL(hwmon_notify_event);
```

这个函数同时做三件事：(1) 通过 `sysfs_notify` 唤醒正在 `poll()` sysfs 文件的用户态进程；(2) 通过 `kobject_uevent_env` 向 udev 发送环境变量携带属性名的 uevent；(3) 若为温度传感器，还会触发 thermal 框架重新评估热策略（通过 `thermal_zone_device_update`，`drivers/hwmon/hwmon.c:308-311`）。

sysfs 读操作的最终回调（`drivers/hwmon/hwmon.c:427-450`）：

```c
// drivers/hwmon/hwmon.c:427-450
static ssize_t hwmon_attr_show(struct device *dev,
                               struct device_attribute *devattr, char *buf)
{
    struct hwmon_device_attribute *hattr = to_hwmon_attr(devattr);
    struct hwmon_device *hwdev = to_hwmon_device(dev);
    long val;
    int ret;

    guard(mutex)(&hwdev->lock);  // 持锁保护并发读写

    ret = hattr->ops->read(dev, hattr->type, hattr->attr, hattr->index, &val);
    if (ret < 0)
        return ret;

    trace_hwmon_attr_show(hattr->index + hwmon_attr_base(hattr->type),
                          hattr->name, val);

    return sysfs_emit(buf, "%lld\n", (s64)val);
}
```

hwmon 框架使用 `struct mutex lock`（`drivers/hwmon/hwmon.c:40`）串行化所有属性读写操作，驱动本身无需再加锁（但也可以通过 `hwmon_lock()`/`hwmon_unlock()` 手动管理，`drivers/hwmon/hwmon.c:805-819`）。`guard(mutex)` 是 Linux 6.x 引入的作用域锁原语，函数返回时自动解锁。

---

## 3. Power Supply 电源管理子系统

### 3.1 核心数据结构

**文件**：`drivers/power/supply/power_supply_core.c`，`include/linux/power_supply.h`

#### power_supply（运行时对象）

```c
// include/linux/power_supply.h:315-352
struct power_supply {
    const struct power_supply_desc *desc;  // 静态描述符（驱动填充）

    char **supplied_to;           // 此电源为哪些设备供电（名称列表）
    size_t num_supplicants;

    char **supplied_from;         // 此设备从哪些电源获电（名称列表）
    size_t num_supplies;

    void *drv_data;               // 驱动私有数据

    /* private */
    struct device dev;            // 内嵌设备对象
    struct work_struct changed_work;             // 状态变更工作队列
    struct delayed_work deferred_register_work;  // 延迟注册工作队列
    spinlock_t changed_lock;
    bool changed;
    bool update_groups;
    bool initialized;
    bool removing;
    atomic_t use_cnt;             // 引用计数（防止使用中注销）
    struct power_supply_battery_info *battery_info;
    struct rw_semaphore extensions_sem;
    struct list_head extensions;  // 扩展属性列表

#ifdef CONFIG_THERMAL
    struct thermal_zone_device *tzd;   // 关联的 thermal zone
    struct thermal_cooling_device *tcd;
#endif
};
```

辅助宏 `dev_to_psy(__dev)` 定义于 `include/linux/power_supply.h:354`，通过 `container_of_const` 从 `struct device` 反向获取 `power_supply`。

#### power_supply_desc（驱动静态描述）

```c
// include/linux/power_supply.h:252-290
struct power_supply_desc {
    const char *name;                // 设备名称，作为 sysfs 目录名
    enum power_supply_type type;     // BATTERY、MAINS、USB 等
    u8 charge_behaviours;
    u32 charge_types;
    u32 usb_types;
    const enum power_supply_property *properties;  // 支持的属性列表
    size_t num_properties;

    int (*get_property)(struct power_supply *psy,
                        enum power_supply_property psp,
                        union power_supply_propval *val);
    int (*set_property)(struct power_supply *psy,
                        enum power_supply_property psp,
                        const union power_supply_propval *val);
    int (*property_is_writeable)(struct power_supply *psy,
                                 enum power_supply_property psp);
    void (*external_power_changed)(struct power_supply *psy);

    bool no_thermal;   // 是否跳过 thermal zone 注册
    int use_for_apm;
};
```

`get_property()` 是最核心的回调：框架通过枚举值 `psp` 请求某个属性，驱动将结果写入 `union power_supply_propval`（`int` 或 `const char *`）。框架在调用前通过 `psy_desc_has_property()` 确认该属性在 `properties` 数组中，驱动不会收到未声明属性的请求（`drivers/power/supply/power_supply_core.c:1197-1211`）。

#### power_supply_property 枚举（部分）

```c
// include/linux/power_supply.h:103-185
enum power_supply_property {
    POWER_SUPPLY_PROP_STATUS = 0,         // 充电状态
    POWER_SUPPLY_PROP_CHARGE_TYPE,        // 充电类型（快充/涓流等）
    POWER_SUPPLY_PROP_HEALTH,             // 健康状态
    POWER_SUPPLY_PROP_PRESENT,            // 是否在位
    POWER_SUPPLY_PROP_ONLINE,             // 是否在线（AC）
    POWER_SUPPLY_PROP_VOLTAGE_NOW,        // 当前电压（uV）
    POWER_SUPPLY_PROP_CURRENT_NOW,        // 当前电流（uA）
    POWER_SUPPLY_PROP_CAPACITY,           // 剩余电量百分比（0-100）
    POWER_SUPPLY_PROP_CAPACITY_LEVEL,     // 电量等级（Low/Normal/Full）
    POWER_SUPPLY_PROP_TEMP,               // 电池温度（0.1 摄氏度）
    POWER_SUPPLY_PROP_TIME_TO_EMPTY_NOW,  // 预计剩余时间（秒）
    POWER_SUPPLY_PROP_TIME_TO_FULL_NOW,   // 预计充满时间（秒）
    POWER_SUPPLY_PROP_TYPE,
    POWER_SUPPLY_PROP_USB_TYPE,
    // ...共 70+ 个属性
    POWER_SUPPLY_PROP_MODEL_NAME,         // 字符串属性（const char *）
    POWER_SUPPLY_PROP_MANUFACTURER,
    POWER_SUPPLY_PROP_SERIAL_NUMBER,
};
```

所有数值属性均使用 SI 基本单位的微量（uV、uA、uAh、uWh），温度使用 1/10 摄氏度，百分比直接用整数。框架提供了 `power_supply_is_amp_property()` 和 `power_supply_is_watt_property()` 辅助函数（`include/linux/power_supply.h:927-979`）用于判断属性的物理量纲。

### 3.2 电源设备注册流程

```
驱动 probe()
    |
    v
power_supply_register(parent, desc, cfg)  [or devm_power_supply_register()]
    |  [drivers/power/supply/power_supply_core.c:1700-1706]
    v
__power_supply_register(parent, desc, cfg)
    |  [drivers/power/supply/power_supply_core.c:1565-1684]
    |
    +-- 参数校验：desc->name/properties/num_properties 不能为空
    |
    +-- kzalloc(sizeof(*psy), GFP_KERNEL)
    |
    +-- device_initialize(&psy->dev)
    |   dev->class  = &power_supply_class    // 绑定 power_supply class
    |   dev->type   = &power_supply_dev_type // 含 power_supply_attr_groups
    |   dev->parent = parent
    |   dev->release = power_supply_dev_release
    |
    +-- dev_set_name(dev, "%s", desc->name)  // 如 "BAT0"、"AC"
    |   [drivers/power/supply/power_supply_core.c:1603]
    |
    +-- INIT_WORK(&psy->changed_work, power_supply_changed_work)
    +-- INIT_DELAYED_WORK(&psy->deferred_register_work,
    |                     power_supply_deferred_register_work)
    |   [drivers/power/supply/power_supply_core.c:1607-1609]
    |
    +-- power_supply_check_supplies(psy)     // 检查依赖电源是否已就绪
    |   若依赖未就绪，返回 -EPROBE_DEFER
    |
    +-- 若 type == BATTERY：
    |   power_supply_get_battery_info(psy, &psy->battery_info)
    |   从设备树 "monitored-battery" 节点解析电池参数
    |   [drivers/power/supply/power_supply_core.c:1622-1626]
    |
    +-- device_add(dev)                      // 触发 uevent，创建 sysfs 节点
    |   [drivers/power/supply/power_supply_core.c:1632]
    |
    +-- device_init_wakeup(dev, ...)         // 注册唤醒源
    |
    +-- psy_register_thermal(psy)            // 若有 TEMP 属性则注册 thermal zone
    |   [drivers/power/supply/power_supply_core.c:1640]
    |
    +-- power_supply_create_triggers(psy)    // 注册 LED 触发器
    |
    +-- power_supply_add_hwmon_sysfs(psy)    // 若 CONFIG_POWER_SUPPLY_HWMON
    |                                        // 则在 hwmon class 下也创建节点
    |   [drivers/power/supply/power_supply_core.c:1649]
    |
    +-- atomic_inc(&psy->use_cnt)            // 允许 get_property() 调用
    +-- psy->initialized = true
    |
    +-- queue_delayed_work(..., POWER_SUPPLY_DEFERRED_REGISTER_TIME=10ms)
        // 延迟 10ms 后调用 power_supply_changed()，避免 probe 未完成时的回调
        // [drivers/power/supply/power_supply_core.c:1666-1668]
```

`devm_power_supply_register()`（`drivers/power/supply/power_supply_core.c:1729-1749`）通过 `devres_alloc` 注册 `devm_power_supply_release` 清理回调，与父设备生命周期绑定。

### 3.3 关键属性：capacity、status、health

**status**（充电状态，`include/linux/power_supply.h:37-42`）：

```c
enum {
    POWER_SUPPLY_STATUS_UNKNOWN = 0,
    POWER_SUPPLY_STATUS_CHARGING,      // 充电中
    POWER_SUPPLY_STATUS_DISCHARGING,   // 放电中
    POWER_SUPPLY_STATUS_NOT_CHARGING,  // 已连接但不充电
    POWER_SUPPLY_STATUS_FULL,          // 已充满
};
```

用户空间读取 `/sys/class/power_supply/BAT0/status` 时，框架调用驱动的 `get_property(psy, POWER_SUPPLY_PROP_STATUS, &val)`，驱动返回上述枚举之一，框架将其转换为字符串（"Charging"、"Discharging" 等）输出。

**health**（健康状态，`include/linux/power_supply.h:57-76`）：

```c
enum {
    POWER_SUPPLY_HEALTH_UNKNOWN = 0,
    POWER_SUPPLY_HEALTH_GOOD,
    POWER_SUPPLY_HEALTH_OVERHEAT,             // 过热
    POWER_SUPPLY_HEALTH_DEAD,                 // 彻底损坏
    POWER_SUPPLY_HEALTH_OVERVOLTAGE,          // 过压
    POWER_SUPPLY_HEALTH_UNDERVOLTAGE,         // 欠压
    POWER_SUPPLY_HEALTH_UNSPEC_FAILURE,
    POWER_SUPPLY_HEALTH_COLD,                 // 过冷
    POWER_SUPPLY_HEALTH_WATCHDOG_TIMER_EXPIRE,
    POWER_SUPPLY_HEALTH_SAFETY_TIMER_EXPIRE,
    POWER_SUPPLY_HEALTH_OVERCURRENT,          // 过流
    POWER_SUPPLY_HEALTH_CALIBRATION_REQUIRED,
    POWER_SUPPLY_HEALTH_WARM,
    POWER_SUPPLY_HEALTH_COOL,
    POWER_SUPPLY_HEALTH_HOT,
    POWER_SUPPLY_HEALTH_NO_BATTERY,
    POWER_SUPPLY_HEALTH_BLOWN_FUSE,
    POWER_SUPPLY_HEALTH_CELL_IMBALANCE,       // 单体不均衡
};
```

**capacity** 直接以百分比整数返回（0-100），`POWER_SUPPLY_PROP_CAPACITY_LEVEL` 则返回 `POWER_SUPPLY_CAPACITY_LEVEL_*` 枚举（`include/linux/power_supply.h:88-95`）：

```c
enum {
    POWER_SUPPLY_CAPACITY_LEVEL_UNKNOWN = 0,
    POWER_SUPPLY_CAPACITY_LEVEL_CRITICAL,  // 极低（< 5%）
    POWER_SUPPLY_CAPACITY_LEVEL_LOW,       // 低（< 20%）
    POWER_SUPPLY_CAPACITY_LEVEL_NORMAL,
    POWER_SUPPLY_CAPACITY_LEVEL_HIGH,
    POWER_SUPPLY_CAPACITY_LEVEL_FULL,
};
```

### 3.4 uevent 机制

当电池状态发生变化时（如充电状态切换、电量变化），驱动调用：

```c
// include/linux/power_supply.h:844
void power_supply_changed(struct power_supply *psy);
```

```c
// drivers/power/supply/power_supply_core.c:150-162
void power_supply_changed(struct power_supply *psy)
{
    unsigned long flags;

    spin_lock_irqsave(&psy->changed_lock, flags);
    psy->changed = true;
    pm_stay_awake(&psy->dev);           // 防止进入休眠
    spin_unlock_irqrestore(&psy->changed_lock, flags);
    schedule_work(&psy->changed_work);  // 调度工作队列异步处理
}
```

工作队列回调 `power_supply_changed_work()`（`drivers/power/supply/power_supply_core.c:78-124`）执行：

1. 若 `update_groups` 置位，先调用 `sysfs_update_groups()` 刷新属性组（处理扩展属性动态添加/删除）。
2. 通过 `power_supply_for_each_psy()` 遍历所有电源设备，调用下游设备的 `external_power_changed()`。
3. 调用 `power_supply_update_leds(psy)` 更新 LED 触发器状态。
4. 通过 blocking notifier 通知所有注册了 `power_supply_reg_notifier()` 的内核模块（`drivers/power/supply/power_supply_core.c:110-111`）：

```c
// drivers/power/supply/power_supply_core.c:110-113
blocking_notifier_call_chain(&power_supply_notifier,
                             PSY_EVENT_PROP_CHANGED, psy);
kobject_uevent(&psy->dev.kobj, KOBJ_CHANGE);
```

5. 发送 `KOBJ_CHANGE` uevent（`drivers/power/supply/power_supply_core.c:112`），udev 收到后可执行如 UPower 守护进程更新、桌面电量图标刷新等操作。

全局 `power_supply_notifier`（`drivers/power/supply/power_supply_core.c:33`）是一个 `BLOCKING_NOTIFIER_HEAD`，其他内核子系统（如 Android wakelock 替代机制、充电调度器）通过它监听电源状态变更。

**延迟注册通知**（`drivers/power/supply/power_supply_core.c:174-191`）：

驱动 probe 期间注册的 power_supply 不会立即调用 `power_supply_changed()`，而是通过 `deferred_register_work` 延迟 10ms（`POWER_SUPPLY_DEFERRED_REGISTER_TIME`）执行。延迟工作先尝试获取父设备锁，若 probe 未完成则以 10ms 间隔重试，确保 `get_property()` 不会在驱动初始化完成前被调用。

#### 电源链依赖模型

power_supply 子系统支持电源链（power chain）：

```c
// drivers/power/supply/power_supply_core.c:42-66
static bool __power_supply_is_supplied_by(struct power_supply *supplier,
                                          struct power_supply *supply)
{
    // 支持两种模式：
    // 1. supply->supplied_from 列出供电者名称（消费者主导）
    // 2. supplier->supplied_to 列出被供电者名称（供电者主导）
    if (supply->supplied_from) {
        for (i = 0; i < supply->num_supplies; i++)
            if (!strcmp(supplier->desc->name, supply->supplied_from[i]))
                return true;
    } else {
        for (i = 0; i < supplier->num_supplicants; i++)
            if (!strcmp(supplier->supplied_to[i], supply->desc->name))
                return true;
    }
    return false;
}
```

### 3.5 电池信息（battery_info）与 CC/CV 充电模型

`power_supply_battery_info`（`include/linux/power_supply.h:761-800`）是一个详尽的电池参数结构，从设备树 `"monitored-battery"` 节点解析（`drivers/power/supply/power_supply_core.c:580-836`）：

```c
struct power_supply_battery_info {
    unsigned int technology;                     // NiMH/LION/LiPo 等
    int energy_full_design_uwh;                  // 设计容量（uWh）
    int charge_full_design_uah;                  // 设计电荷容量（uAh）
    int voltage_min_design_uv;                   // 最低设计电压
    int voltage_max_design_uv;                   // 最高设计电压（标称电压）
    int constant_charge_current_max_ua;          // CC 阶段最大充电电流
    int constant_charge_voltage_max_uv;          // CC->CV 切换电压
    int charge_term_current_ua;                  // CV 截止电流
    int charge_restart_voltage_uv;               // 重新充电触发电压
    int overvoltage_limit_uv;                    // 过压保护阈值
    // OCV 容量查表（最多 20 组温度，POWER_SUPPLY_OCV_TEMP_MAX）
    int ocv_temp[POWER_SUPPLY_OCV_TEMP_MAX];     // include/linux/power_supply.h:472
    const struct power_supply_battery_ocv_table *ocv_table[...];
    // 温度-内阻对应表（用于 OCV 补偿）
    const struct power_supply_resistance_temp_table *resist_table;
    // ...
};
```

框架提供了多个插值辅助函数：

- `power_supply_ocv2cap_simple()`（`drivers/power/supply/power_supply_core.c:1108`）：根据开路电压（OCV）插值计算剩余电量。
- `power_supply_temp2resist_simple()`（`drivers/power/supply/power_supply_core.c:997`）：根据温度插值计算内阻百分比，表必须按温度降序排列。
- `power_supply_vbat2ri()`（`drivers/power/supply/power_supply_core.c:1035`）：根据电池端电压插值计算内阻，区分充放电状态（`vbat2ri_charging`/`vbat2ri_discharging`）。
- `power_supply_batinfo_ocv2cap()`（`drivers/power/supply/power_supply_core.c:1161`）：综合 OCV 表和温度，选择最接近当前温度的查表进行插值。

CC/CV 充电阶段模型在 `include/linux/power_supply.h:612-695` 有详细的 ASCII 图表说明，描述了涓流充电（trickle）-> 预充电（precharge）-> 恒流（CC）-> 恒压（CV）-> 截止的完整过程。

**锂电 OCV 容量计算原理**（`include/linux/power_supply.h:700-757`）：

```
OCV = VBAT - (IBAT * Ri)

其中：
  VBAT = 电池端电压（可测量）
  IBAT = 放电电流（可测量）
  Ri   = 内阻（从 vbat2ri 表或 resist_table 推算）
  OCV  = 开路电压（推算值）

再用 OCV 查 ocv_table，得到 State of Charge（SoC）。
```

---

## 4. RTC 实时时钟子系统

### 4.1 核心数据结构

**文件**：`drivers/rtc/class.c`，`include/linux/rtc.h`

#### rtc_device

```c
// include/linux/rtc.h:87-164
struct rtc_device {
    struct device dev;
    struct module *owner;

    int id;                         // 设备编号（rtc0/rtc1/...）

    const struct rtc_class_ops *ops;
    struct mutex ops_lock;          // 保护 ops 调用的互斥锁

    struct cdev char_dev;           // 字符设备（/dev/rtcN）
    unsigned long flags;            // RTC_DEV_BUSY / RTC_NO_CDEV

    unsigned long irq_data;         // 中断数据（类型+次数）
    spinlock_t irq_lock;
    wait_queue_head_t irq_queue;    // 等待 RTC 中断的进程
    struct fasync_struct *async_queue;  // 异步通知队列

    int irq_freq;                   // 周期中断频率（默认 1 Hz）
    int max_user_freq;              // 用户态可设最大频率（默认 64 Hz）

    struct timerqueue_head timerqueue;  // 定时器优先队列
    struct rtc_timer aie_timer;         // Alarm IRQ Enable 定时器
    struct rtc_timer uie_rtctimer;      // Update IRQ Enable 定时器（每秒）
    struct hrtimer pie_timer;           // 周期中断（亚秒精度，hrtimer）
    int pie_enabled;

    struct work_struct irqwork;         // 定时器处理工作队列

    unsigned long set_offset_nsec;   // 写入偏移补偿（慢速总线）
    // 默认值：NSEC_PER_SEC + 5*NSEC_PER_MSEC
    // 含义：在 (t2 - set_offset_nsec) 时刻写入 (t2.tv_sec - 1) 的值

    unsigned long features[...];     // RTC_FEATURE_ALARM 等特性位图
    time64_t range_min;              // 硬件支持的最小时间戳
    timeu64_t range_max;             // 硬件支持的最大时间戳
    timeu64_t alarm_offset_max;      // alarm 最大偏移量（秒）

    time64_t start_secs;             // 用于扩展 RTC 范围的起始时间
    time64_t offset_secs;            // 时间偏移量（扩展范围时使用）
    bool set_start_time;
};
```

`ops_lock` mutex 是 RTC 子系统的核心同步原语，几乎所有 `rtc_class_ops` 回调都在持锁状态下被调用（`rtc_lock`/`rtc_unlock` 宏定义于 `include/linux/rtc.h:167-168`）。`timerqueue` 优先队列管理多个软件定时器（aie/uie/pie），当硬件 alarm 触发时，内核在 `irqwork` 工作队列中遍历队列并激活到期的定时器。

`set_offset_nsec` 的设计（`include/linux/rtc.h:116-143`）是 RTC 时间精度的关键：由于写入 RTC 和硬件实际更新秒计数器之间有延迟，框架在写入前提前计算出正确的写入时机，使得秒边界对齐精度达到毫秒级。

#### rtc_class_ops（驱动操作接口）

```c
// include/linux/rtc.h:59-71
struct rtc_class_ops {
    int (*ioctl)(struct device *, unsigned int, unsigned long);
    int (*read_time)(struct device *, struct rtc_time *);
    int (*set_time)(struct device *, struct rtc_time *);
    int (*read_alarm)(struct device *, struct rtc_wkalrm *);
    int (*set_alarm)(struct device *, struct rtc_wkalrm *);
    int (*proc)(struct device *, struct seq_file *);
    int (*alarm_irq_enable)(struct device *, unsigned int enabled);
    int (*read_offset)(struct device *, long *offset);
    int (*set_offset)(struct device *, long offset);
    int (*param_get)(struct device *, struct rtc_param *param);
    int (*param_set)(struct device *, struct rtc_param *param);
};
```

最基础的 RTC 驱动只需实现 `read_time` 和 `set_time`。支持 alarm 唤醒功能的驱动还需实现 `read_alarm`、`set_alarm`、`alarm_irq_enable`。`read_offset`/`set_offset` 用于对晶振精度的硬件补偿（频率校正，单位 ppm * 2^-16）。`param_get`/`param_set` 是通用参数接口（Linux 5.17 引入），可传递驱动特定参数，如预测补偿（aging compensation）。

### 4.2 rtc_class_ops 操作接口详解

**read_time 调用链**（`drivers/rtc/interface.c:110-123`）：

```c
int rtc_read_time(struct rtc_device *rtc, struct rtc_time *tm)
{
    int err;

    err = mutex_lock_interruptible(&rtc->ops_lock);
    if (err)
        return err;

    err = __rtc_read_time(rtc, tm);
    // __rtc_read_time 内部：
    //   调用 ops->read_time(rtc->dev.parent, tm)
    //   然后 rtc_add_offset(rtc, tm)  // 加上范围扩展偏移量
    //   然后 rtc_valid_tm(tm)         // 校验时间合法性
    mutex_unlock(&rtc->ops_lock);

    trace_rtc_read_time(rtc_tm_to_time64(tm), err);
    return err;
}
```

**set_time 调用链**（`drivers/rtc/interface.c:126-176`）：

```c
int rtc_set_time(struct rtc_device *rtc, struct rtc_time *tm)
{
    int err, uie;

    err = rtc_valid_tm(tm);          // 校验时间合法性
    err = rtc_valid_range(rtc, tm);  // 校验是否在硬件支持范围内

    rtc_subtract_offset(rtc, tm);    // 减去范围扩展偏移量

    // 设置时间前临时禁用 UIE（更新中断），避免中间状态触发
    if (uie)
        rtc_update_irq_enable(rtc, 0);

    mutex_lock_interruptible(&rtc->ops_lock);
    err = rtc->ops->set_time(rtc->dev.parent, tm);
    pm_stay_awake(rtc->dev.parent);  // 防止 I2C 总线进入低功耗
    mutex_unlock(&rtc->ops_lock);
    schedule_work(&rtc->irqwork);    // 时间变更后重新评估定时器

    trace_rtc_set_time(rtc_tm_to_time64(tm), err);
    return err;
}
```

### 4.3 设备注册流程

RTC 子系统推荐的现代注册流程使用两步法：

```
驱动 probe()
    |
    v
rtc = devm_rtc_allocate_device(dev)
    |  [drivers/rtc/class.c:363-389]
    |
    +-- rtc_device_get_id(dev)
    |   [drivers/rtc/class.c:252-271]
    |   优先从 OF aliases 获取 ID（of_alias_get_id）
    |   若 DTS 中有 "rtc0: rtc@..." 别名，则强制使用 ID 0
    |   否则 ida_alloc(&rtc_ida) 分配新 ID
    |
    +-- rtc_allocate_device()
    |   [drivers/rtc/class.c:207-250]
    |   +-- kzalloc_obj(*rtc)
    |   +-- device_initialize(&rtc->dev)
    |   +-- rtc->dev.class = &rtc_class
    |   +-- rtc->dev.groups = rtc_get_dev_attribute_groups()  // sysfs 属性组
    |   +-- rtc->dev.release = rtc_device_release
    |   +-- rtc->set_offset_nsec = NSEC_PER_SEC + 5*NSEC_PER_MSEC
    |   +-- rtc->irq_freq = 1;  rtc->max_user_freq = 64
    |   +-- mutex_init(&rtc->ops_lock)
    |   +-- spin_lock_init(&rtc->irq_lock)
    |   +-- init_waitqueue_head(&rtc->irq_queue)
    |   +-- timerqueue_init_head(&rtc->timerqueue)
    |   +-- INIT_WORK(&rtc->irqwork, rtc_timer_do_work)
    |   +-- rtc_timer_init(&rtc->aie_timer, rtc_aie_update_irq, rtc)
    |   +-- rtc_timer_init(&rtc->uie_rtctimer, rtc_uie_update_irq, rtc)
    |   +-- hrtimer_setup(&rtc->pie_timer, rtc_pie_update_irq, ...)
    |   +-- set_bit(RTC_FEATURE_ALARM, rtc->features)
    |   +-- set_bit(RTC_FEATURE_UPDATE_INTERRUPT, rtc->features)
    |
    +-- dev_set_name(&rtc->dev, "rtc%d", id)  // 命名为 rtc0/rtc1/...
    |
    v
rtc->ops = &my_rtc_ops;                     // 驱动赋值操作接口
（驱动还可在此设置 rtc->range_min/max, set_offset_nsec 等）

    |
    v
devm_rtc_register_device(rtc)
    = __devm_rtc_register_device(THIS_MODULE, rtc)
    |  [drivers/rtc/class.c:392-440]
    |
    +-- 若 !ops->set_alarm：
    |   clear_bit(RTC_FEATURE_ALARM, rtc->features)  // 不支持 alarm
    |
    +-- 若 ops->set_offset：
    |   set_bit(RTC_FEATURE_CORRECTION, rtc->features)
    |
    +-- rtc_device_get_offset(rtc)
    |   从 DTS "start-year" 属性计算范围扩展偏移量
    |   [drivers/rtc/class.c:273-338]
    |
    +-- __rtc_read_alarm(rtc, &alrm)         // 读取硬件中已存在的 alarm
    +-- rtc_initialize_alarm(rtc, &alrm)     // 若有效则初始化软件 alarm 定时器
    |
    +-- rtc_dev_prepare(rtc)                 // 初始化字符设备（cdev_init）
    +-- cdev_device_add(&rtc->char_dev, &rtc->dev)  // 注册 /dev/rtcN
    |
    +-- rtc_proc_add_device(rtc)             // 创建 /proc/driver/rtc
    |
    +-- 若匹配 CONFIG_RTC_HCTOSYS_DEVICE：
    |   [drivers/rtc/class.c:433-435]
    |   rtc_hctosys(rtc)                     // 立即同步硬件时钟到系统时间
    |
    +-- devm_add_action_or_reset(..., devm_rtc_unregister_device, rtc)
        // 注册清理回调：卸载时调用 cdev_device_del、rtc_proc_del_device
        // 并将 rtc->ops 设为 NULL
```

`rtc_class` 的定义（`drivers/rtc/class.c:201-204`）：

```c
const struct class rtc_class = {
    .name = "rtc",
    .pm = RTC_CLASS_DEV_PM_OPS,  // suspend/resume 回调
};
```

### 4.4 Alarm 闹钟功能

RTC alarm 用于在指定时间唤醒系统（wake from suspend），是嵌入式系统定时唤醒的关键机制。

**alarm 结构**（来自 `uapi/linux/rtc.h`）：

```c
struct rtc_wkalrm {
    unsigned char enabled;  // 是否启用 alarm
    unsigned char pending;  // alarm 是否正在等待处理（尚未被读取的中断）
    struct rtc_time time;   // alarm 触发时间
};
```

**读取 alarm 的复杂处理**（`drivers/rtc/interface.c:212-300`）：

许多 RTC 硬件的 alarm 只存储时/分/秒，不存储完整的年月日。`__rtc_read_alarm()` 需要用当前时间的日期部分填补 alarm 时间的 `-1` 字段。由于读取 alarm 和读取当前时间之间存在竞态，内核采用"三次读取"策略（`drivers/rtc/interface.c:220-265`）：

```
读取当前时间 t1（rtc_read_time）
读取 alarm 时间（ops->read_alarm）
读取当前时间 t2（rtc_read_time）

若 t1 和 t2 的某些字段（秒/分/时/日等）发生变化，
说明读取 alarm 期间发生了进位，需要重试，
直到两次时间读取之间没有关键字段变化。
```

**中断处理链**：

```
硬件 RTC IRQ
    |
    v
驱动 ISR 调用 rtc_update_irq(rtc, 1, RTC_AF | RTC_IRQF)
    |  [include/linux/rtc.h:197]
    |  更新 rtc->irq_data（中断类型位 | 次数）
    |  唤醒 rtc->irq_queue（用于 read() 阻塞）
    v
schedule_work(&rtc->irqwork)
    |
    v
rtc_timer_do_work()  [drivers/rtc/interface.c]
    持 ops_lock，遍历 timerqueue 优先队列
    激活所有到期的 rtc_timer（调用 .func 回调）
    aie_timer.func = rtc_aie_update_irq
        -> 唤醒等待 alarm 的进程，发送 SIGIO
    uie_timer.func = rtc_uie_update_irq
        -> 每秒更新（UIE）
    重新计算下一次到期时间
    调用 ops->set_alarm() 更新硬件 alarm 寄存器
```

`rtc_timer` 结构（`include/linux/rtc.h:75-81`）：

```c
struct rtc_timer {
    struct timerqueue_node node;  // 优先队列节点（按到期时间排序）
    ktime_t period;               // 0 表示单次，非零表示周期
    void (*func)(struct rtc_device *rtc);
    struct rtc_device *rtc;
    int enabled;
};
```

### 4.5 hctosys：硬件时钟同步系统时间

`rtc_hctosys()`（`drivers/rtc/class.c:58-89`）在配置了 `CONFIG_RTC_HCTOSYS_DEVICE` 的指定 RTC 设备注册时被调用一次，也在 resume 时通过 `rtc_resume()` 重新调用：

```c
// drivers/rtc/class.c:58-89
static void rtc_hctosys(struct rtc_device *rtc)
{
    struct rtc_time tm;
    struct timespec64 tv64 = {
        .tv_nsec = NSEC_PER_SEC >> 1,  // 加 0.5 秒（500ms）补偿截断误差
    };

    rtc_read_time(rtc, &tm);
    tv64.tv_sec = rtc_tm_to_time64(&tm);
    do_settimeofday64(&tv64);  // 将系统时钟设置为 RTC 时间

    dev_info(rtc->dev.parent, "setting system clock to %ptR UTC (%lld)\n",
             &tm, (long long)tv64.tv_sec);
}
```

0.5 秒的补偿是因为 RTC 只保存整秒，读出的值是截断的（不进位），加 0.5 秒使期望误差最小化（参见 `drivers/rtc/class.c:47-56` 注释）。

**resume 时的时间注入**（`drivers/rtc/class.c:145-193`）：

```c
static int rtc_resume(struct device *dev)
{
    // 计算 sleep_time = (new_rtc - old_rtc) - (new_system - old_system)
    // 减去内核 suspend/resume 路径本身消耗的时间
    sleep_time = timespec64_sub(new_rtc, old_rtc);
    sleep_time = timespec64_sub(sleep_time,
                                timespec64_sub(new_system, old_system));

    if (sleep_time.tv_sec >= 0)
        timekeeping_inject_sleeptime64(&sleep_time);  // 注入睡眠时间
    rtc_hctosys_ret = 0;
    return 0;
}
```

`rtc_hctosys_ret` 全局变量（`drivers/rtc/class.c:45`）记录最近一次 hctosys 操作的结果，通过 `/sys/class/rtc/rtc0/hctosys` 暴露给用户空间，NTP 工具可用此判断系统时钟是否已由 RTC 初始化。

---

## 5. 三个子系统驱动注册模式对比

```
+------------------+--------------------+----------------------+--------------------+
| 维度             | hwmon              | power_supply         | RTC                |
+------------------+--------------------+----------------------+--------------------+
| class 名称       | "hwmon"            | "power_supply"       | "rtc"              |
|                  | hwmon.c:143        | power_supply_core.c  | class.c:201        |
|                  |                    | :28-31               |                    |
+------------------+--------------------+----------------------+--------------------+
| 设备命名         | hwmon0/hwmon1/...  | BAT0/AC/USB0/...     | rtc0/rtc1/...      |
|                  | "hwmon%d"          | desc->name 直接使用  | "rtc%d"            |
+------------------+--------------------+----------------------+--------------------+
| ID 分配          | DEFINE_IDA         | 无需数字 ID          | DEFINE_IDA         |
|                  | (hwmon_ida)        | （用名称区分）        | (rtc_ida)          |
|                  | hwmon.c:148        |                      | class.c:23         |
+------------------+--------------------+----------------------+--------------------+
| 驱动描述结构     | hwmon_chip_info    | power_supply_desc    | rtc_class_ops      |
| 操作回调方式     | 三元组分发          | 枚举 psp 分发         | 独立函数指针       |
|                  | (type, attr, ch)   | get_property(psp)    | read_time() 等     |
+------------------+--------------------+----------------------+--------------------+
| 推荐注册函数     | devm_hwmon_device_ | devm_power_supply_   | devm_rtc_allocate_ |
|                  | register_with_info | register()           | device() +         |
|                  | hwmon.c:1196       | core.c:1729          | devm_rtc_register_ |
|                  |                    |                      | device()           |
|                  |                    |                      | class.c:363/392    |
+------------------+--------------------+----------------------+--------------------+
| sysfs 属性生成   | 框架全自动生成      | 框架枚举已声明属性    | 框架固定属性集     |
|                  | （模板+位掩码）     | 逐个查询驱动          | （date/time 等）   |
+------------------+--------------------+----------------------+--------------------+
| 字符设备         | 无                 | 无                    | 有（/dev/rtcN）    |
|                  |                    |                      | class.c:418        |
| proc 接口        | 无                 | 无                    | /proc/driver/rtc   |
|                  |                    |                      | class.c:428        |
+------------------+--------------------+----------------------+--------------------+
| 并发保护         | mutex              | spinlock +            | mutex (ops_lock)  |
|                  | (hwdev->lock)      | rwsem(extensions)    | 所有 ops 调用前    |
|                  | 框架自动持锁        | 工作队列异步处理      | 由框架持锁         |
+------------------+--------------------+----------------------+--------------------+
| uevent           | kobject_uevent_env | kobject_uevent +      | 无主动 uevent      |
|                  | (hwmon_notify_     | BLOCKING_NOTIFIER    |（仅 class 默认的  |
|                  | event)             | core.c:110-112       | add/remove uevent）|
|                  | hwmon.c:796        |                      |                    |
+------------------+--------------------+----------------------+--------------------+
| thermal 集成     | 自动注册 tz        | psy_register_thermal | 无直接集成         |
|                  | (REGISTER_TZ 标志) | 注册 tripless zone   | (仅 suspend/resume |
|                  | hwmon.c:996        | core.c:1521          | 同步时钟)          |
+------------------+--------------------+----------------------+--------------------+
| 扩展机制         | extra_groups       | power_supply_ext     | 无扩展机制         |
|                  | （附加属性组）      | （运行时追加属性）    |                    |
|                  | hwmon.h:484        | power_supply.h:292   |                    |
+------------------+--------------------+----------------------+--------------------+
| 初始化时机       | subsys_initcall    | subsys_initcall      | subsys_initcall    |
|                  | hwmon.c:1336       | core.c:1790          | class.c:491        |
+------------------+--------------------+----------------------+--------------------+
```

**注册复杂度比较**：

- **hwmon** 最为声明式：驱动只需填写静态的 `hwmon_chip_info` 表（声明有哪些传感器、哪些属性）和实现 `hwmon_ops` 中的 `read`/`write`，框架自动生成所有 sysfs 文件。这种方式消除了属性名拼写错误的可能性，并保证了属性名的 ABI 一致性。

- **power_supply** 最为灵活：`get_property()` 单一入口处理所有属性，驱动可以动态决定返回值；`power_supply_ext` 机制（`include/linux/power_supply.h:292-313`）允许不同驱动（如充电器驱动、USB PD 驱动）向已注册的电源设备追加属性，不需要修改原驱动。`power_supply_register_extension()`（`drivers/power/supply/power_supply_core.c:1409`）会在已注册的 power_supply 上动态更新 sysfs 和 hwmon 节点。

- **RTC** 最为传统：每个操作是独立的函数指针，接口简单清晰，但缺乏 hwmon 那种属性级别的动态能力。两步注册（allocate + register）允许驱动在注册前修改 `rtc_device` 的各项参数。

---

## 6. 与热管理（thermal）框架的联动

三个子系统与 thermal 框架的集成深度各不相同。

### 6.1 hwmon 与 thermal 的双向集成

hwmon 子系统是 thermal 框架最重要的传感器来源之一。

**注册 thermal zone**（`drivers/hwmon/hwmon.c:264-296`）：

当驱动在 `hwmon_chip_info` 中的 `info[0]->config[0]` 设置 `HWMON_C_REGISTER_TZ` 标志，并且设备有设备树节点时，hwmon 框架会为每个可见的温度通道调用 `hwmon_thermal_add_sensor()`：

```c
// drivers/hwmon/hwmon.c:229-262
static int hwmon_thermal_add_sensor(struct device *dev, int index)
{
    struct hwmon_device *hwdev = to_hwmon_device(dev);
    struct hwmon_thermal_data *tdata;
    struct thermal_zone_device *tzd;

    tdata = devm_kzalloc(dev, sizeof(*tdata), GFP_KERNEL);
    tdata->dev   = dev;
    tdata->index = index;

    // 从 DTS thermal-zones 节点找到此传感器对应的 thermal zone
    tzd = devm_thermal_of_zone_register(dev, index, tdata,
                                        &hwmon_thermal_ops);
    if (IS_ERR(tzd)) {
        if (PTR_ERR(tzd) != -ENODEV)
            return PTR_ERR(tzd);
        // -ENODEV 表示 DTS 中没有对应的 thermal zone，不是错误
        dev_info(dev, "temp%d_input not attached to any thermal zone\n",
                 index + 1);
        return 0;
    }

    tdata->tzd = tzd;
    list_add(&tdata->node, &hwdev->tzdata);  // 加入链表
    return 0;
}
```

`hwmon_thermal_ops`（`drivers/hwmon/hwmon.c:219-222`）：

```c
static const struct thermal_zone_device_ops hwmon_thermal_ops = {
    .get_temp  = hwmon_thermal_get_temp,   // 从 hwmon 读取温度
    .set_trips = hwmon_thermal_set_trips,  // 写入 hwmon 的 temp_min/max
};
```

**get_temp 实现**（`drivers/hwmon/hwmon.c:163-180`）：

```c
static int hwmon_thermal_get_temp(struct thermal_zone_device *tz, int *temp)
{
    struct hwmon_thermal_data *tdata = thermal_zone_device_priv(tz);
    struct hwmon_device *hwdev = to_hwmon_device(tdata->dev);
    long t;

    guard(mutex)(&hwdev->lock);

    // 调用驱动的 read()，type=hwmon_temp, attr=hwmon_temp_input
    ret = hwdev->chip->ops->read(tdata->dev, hwmon_temp, hwmon_temp_input,
                                 tdata->index, &t);
    *temp = t;  // 毫摄氏度直接传给 thermal 框架
    return 0;
}
```

**set_trips 实现**（`drivers/hwmon/hwmon.c:182-217`）：

```c
static int hwmon_thermal_set_trips(struct thermal_zone_device *tz,
                                   int low, int high)
{
    // ...
    guard(mutex)(&hwdev->lock);

    if (info[i]->config[tdata->index] & HWMON_T_MIN) {
        chip->ops->write(tdata->dev, hwmon_temp,
                         hwmon_temp_min, tdata->index, low);
    }
    if (info[i]->config[tdata->index] & HWMON_T_MAX) {
        chip->ops->write(tdata->dev, hwmon_temp,
                         hwmon_temp_max, tdata->index, high);
    }
    return 0;
}
```

这里实现了 **双向联动**：thermal 框架更新行程点（trip points）时，将低温/高温阈值写入 hwmon 设备的硬件寄存器，使芯片在越限时自行触发中断，无需轮询。

**反向通知**：`hwmon_notify_event()` 在温度变化时调用 `hwmon_thermal_notify()`（`drivers/hwmon/hwmon.c:298-312`），遍历 `hwdev->tzdata` 链表，对每个关联的 thermal zone 调用 `thermal_zone_device_update(tzd, THERMAL_EVENT_UNSPECIFIED)`，触发 thermal 框架重新评估策略并可能调整 cpufreq/散热风扇等冷却设备。

### 6.2 power_supply 与 thermal 的集成

power_supply 子系统通过 `psy_register_thermal()`（`drivers/power/supply/power_supply_core.c:1521-1545`）注册 thermal zone：

```c
static int psy_register_thermal(struct power_supply *psy)
{
    if (psy->desc->no_thermal)
        return 0;

    // 若电源设备暴露 POWER_SUPPLY_PROP_TEMP 属性，则注册 thermal zone
    if (psy_desc_has_property(psy->desc, POWER_SUPPLY_PROP_TEMP)) {
        struct thermal_zone_params tzp = {
            // 若 POWER_SUPPLY_HWMON 启用，hwmon 层会创建节点，
            // 这里通知 thermal 框架不要重复从 hwmon 获取数据
            .no_hwmon = IS_ENABLED(CONFIG_POWER_SUPPLY_HWMON)
        };
        psy->tzd = thermal_tripless_zone_device_register(
            psy->desc->name, psy, &psy_tzd_ops, &tzp);
        thermal_zone_device_enable(psy->tzd);
    }
    return 0;
}
```

注意 `thermal_tripless_zone_device_register()` 创建的是无行程点（tripless）的 thermal zone——仅上报温度，不配置热策略。这与 hwmon 的有行程点 thermal zone 不同；电池温度策略通常由充电器驱动或用户空间（如 thermal-daemon）负责。

`psy_tzd_ops.get_temp`（`drivers/power/supply/power_supply_core.c:1498-1515`）：

```c
static int power_supply_read_temp(struct thermal_zone_device *tzd, int *temp)
{
    struct power_supply *psy = thermal_zone_device_priv(tzd);
    union power_supply_propval val;

    power_supply_get_property(psy, POWER_SUPPLY_PROP_TEMP, &val);
    *temp = val.intval * 100;  // 1/10 摄氏度 -> 毫摄氏度（thermal 单位）
    return 0;
}
```

`CONFIG_POWER_SUPPLY_HWMON` 启用时，`power_supply_add_hwmon_sysfs()`（`drivers/power/supply/power_supply_core.c:1649`）还会在 hwmon class 下为 power_supply 设备创建附加节点，使 `sensors` 等工具也能读取电池温度。

### 6.3 RTC 与电源管理的联动

RTC 不直接参与 thermal 框架，但在电源管理（suspend/resume）中起核心作用。RTC class 通过 `SIMPLE_DEV_PM_OPS` 宏注册 PM 回调（`drivers/rtc/class.c:195`）：

```
系统 suspend
    |
    v
rtc_suspend() [drivers/rtc/class.c:100-143]
    仅对 CONFIG_RTC_HCTOSYS_DEVICE 指定的 RTC 执行：
    1. 调用 timekeeping_rtc_skipsuspend() 检查是否跳过
    2. 读取当前 RTC 时间 (old_rtc)
    3. 获取系统时间 (old_system = ktime_get_real_ts64)
    4. 计算 delta_delta，若偏差过大说明时钟校准了，
       更新 old_delta；否则补偿 old_system 消除累计误差

系统 resume
    |
    v
rtc_resume() [drivers/rtc/class.c:145-193]
    1. 读取新的 RTC 时间 (new_rtc)
    2. 获取系统时间 (new_system)
    3. sleep_time = (new_rtc - old_rtc) - (new_system - old_system)
    4. timekeeping_inject_sleeptime64(&sleep_time)
       将睡眠时间注入 timekeeping，修正 wall clock
```

此外，RTC alarm 是实现 **定时唤醒（scheduled wake）** 的标准机制。Android 的 AlarmManager 最终会通过 `/dev/rtc0` 的 `RTC_WKALM_SET` ioctl 设置硬件 alarm，当系统休眠后在指定时刻被硬件中断唤醒。`rtc_device` 的 alarm_offset_max 字段（`include/linux/rtc.h:149`）允许驱动声明硬件 alarm 的最大偏移量，超出时由框架的 `rtc_bound_alarmtime()` 内联函数（`include/linux/rtc.h:236-243`）截断。

---

## 7. 用户空间接口

### 7.1 /sys/class/hwmon/

```
/sys/class/hwmon/hwmon0/
    name            <- "nct6775"、"k10temp"、"coretemp" 等
    label           <- 可选的人类可读标签（来自 DTS label 属性）
    temp1_input     <- 温度（毫摄氏度，如 45000 = 45.0 摄氏度）
    temp1_max       <- 最高限制（可写，0644）
    temp1_max_hyst  <- 最高限制迟滞（可写）
    temp1_crit      <- 临界温度（可写，超过后触发保护）
    temp1_crit_alarm <- 越限报警（0/1，只读）
    temp1_label     <- 该温度通道的描述文字（如 "Package id 0"）
    temp2_input
    ...
    fan1_input      <- 转速（RPM）
    fan1_min        <- 最低转速告警阈值
    fan1_alarm      <- 报警标志（转速低于 min 时置 1）
    fan1_label
    ...
    in0_input       <- 电压（毫伏，注意 in 通道从 0 开始）
    in0_min
    in0_max
    in0_alarm
    ...
    pwm1            <- PWM 占空比（0-255，可读写，0=完全停转，255=全速）
    pwm1_enable     <- 0=手动控制, 1=风扇控制器自动, 2=热控（CPU 温度控制）
    pwm1_mode       <- 0=DC 电压模式, 1=PWM 脉宽模式
    pwm1_freq       <- PWM 频率（Hz）
    pwm1_auto_channels_temp <- 关联的温度通道位掩码
    ...
    update_interval <- 采样间隔（毫秒，可写）
    device -> ../../../0000:00:00.0   （符号链接到父设备）
    subsystem -> ../../../../class/hwmon
```

**读取温度示例（shell）**：

```sh
# 读取温度（毫摄氏度）
cat /sys/class/hwmon/hwmon0/temp1_input
# 输出：45000  (45.0 摄氏度)

# 设置报警阈值（需要 root）
echo 80000 > /sys/class/hwmon/hwmon0/temp1_max

# 监控报警（poll 等待变化，inotify 不适合 sysfs，应用 poll() 系统调用）
# 参见 libsensors 实现
```

### 7.2 /sys/class/power_supply/

```
/sys/class/power_supply/BAT0/
    type            <- "Battery"
    status          <- "Charging"/"Discharging"/"Full"/"Not charging"/"Unknown"
    health          <- "Good"/"Overheat"/"Dead"/"Overvoltage"/"Unknown" 等
    present         <- 1（电池在位）/ 0（未在位）
    capacity        <- 78（剩余 78%，整数）
    capacity_level  <- "Normal"/"Low"/"Critical"/"High"/"Full"/"Unknown"
    voltage_now     <- 11520000（uV，即 11.52V）
    voltage_avg     <- 平均电压（uV）
    current_now     <- -850000（uA，负数表示放电电流）
    power_now       <- 当前功率（uW）
    charge_now      <- 3200000（uAh，当前剩余电荷）
    charge_full     <- 4400000（uAh，满充电荷）
    charge_full_design <- 4800000（uAh，设计满充容量）
    energy_now      <- 当前能量（uWh）
    energy_full     <- 满充能量（uWh）
    temp            <- 295（摄氏度 * 10，即 29.5 摄氏度）
    temp_alert_min  <- 温度低告警阈值
    temp_alert_max  <- 温度高告警阈值
    time_to_empty_now   <- 7200（秒，预计剩余时间）
    time_to_full_now    <- 0（充电时，预计充满时间）
    model_name      <- "Primary Battery"
    manufacturer    <- "SMP"
    serial_number   <- "0001"
    technology      <- "Li-ion"/"Li-poly"/"NiMH" 等
    cycle_count     <- 42（充放电循环次数）
    charge_type     <- "Standard"/"Fast"/"Trickle"/"Adaptive"/"Custom"/"Unknown"
    charge_behaviour <- "auto"/"inhibit-charge"/"force-discharge"
    input_current_limit <- 输入电流限制（uA，可写）
    uevent          <- 包含所有属性的 uevent 格式文件（KEY=VALUE，用于 udev）
    powers -> ../USB0   （符号链接，此电源供电给 USB0）

/sys/class/power_supply/AC/
    type            <- "Mains"
    online          <- 1（AC 已连接）/ 0（未连接）
    uevent
```

**监听电池状态变化（Python udev）**：

```python
import pyudev

context = pyudev.Context()
monitor = pyudev.Monitor.from_netlink(context)
monitor.filter_by(subsystem='power_supply')

for device in iter(monitor.poll, None):
    if device.action == 'change':
        node = f"/sys/class/power_supply/{device.sys_name}"
        status = open(f"{node}/status").read().strip()
        capacity = open(f"{node}/capacity").read().strip()
        print(f"{device.sys_name}: {status}, {capacity}%")
```

### 7.3 /dev/rtc0 与 /proc/driver/rtc

**字符设备 ioctl**（定义于 `uapi/linux/rtc.h`）：

```
RTC_RD_TIME        读取当前时间 -> struct rtc_time
RTC_SET_TIME       设置时间 <- struct rtc_time
RTC_ALM_READ       读取 alarm 时间 -> struct rtc_time
RTC_ALM_SET        设置 alarm 时间 <- struct rtc_time（仅时间，无使能控制）
RTC_WKALM_RD       读取 wake alarm -> struct rtc_wkalrm（含 enabled/pending）
RTC_WKALM_SET      设置 wake alarm <- struct rtc_wkalrm
RTC_AIE_ON         开启 alarm 中断（将 alarm enabled 写入硬件）
RTC_AIE_OFF        关闭 alarm 中断
RTC_UIE_ON         开启秒更新中断（每秒触发一次，用于精确计时）
RTC_UIE_OFF        关闭秒更新中断
RTC_PIE_ON         开启周期中断（频率由 RTC_IRQP_SET 设定）
RTC_PIE_OFF        关闭周期中断
RTC_IRQP_SET       设置周期中断频率（Hz，2 的幂，最大 max_user_freq=64）
RTC_IRQP_READ      读取当前周期中断频率
RTC_EPOCH_READ     读取 epoch（用于 2 位年份解码）
RTC_EPOCH_SET      设置 epoch
RTC_PARAM_GET      获取驱动参数（struct rtc_param）
RTC_PARAM_SET      设置驱动参数
```

用户态程序通过 `read()` 从 `/dev/rtc0` 读取中断事件（阻塞，返回 `unsigned long`，低字节为中断类型位，高字节为次数）。

**sysfs 接口**（`/sys/class/rtc/rtc0/`）：

```
/sys/class/rtc/rtc0/
    date         <- "2026-03-23"（只读，格式 YYYY-MM-DD）
    time         <- "12:34:56"（只读，格式 HH:MM:SS）
    since_epoch  <- 秒数（只读，UNIX 时间戳）
    name         <- 驱动名（如 "rtc-ds1307"、"rtc-cmos"）
    max_user_freq <- 64（最大用户态周期中断频率，可写调低）
    hctosys      <- 1 表示此 RTC 已用于同步系统时间（只读）
    wakealarm    <- alarm 的 UNIX 时间戳（读：当前 alarm；写：设置/清除）
    offset       <- 频率补偿值（ppm * 2^-16，若驱动实现 set_offset）
    features     <- 特性位图文件（如 "0x7" 表示 ALARM+UIE+CORRECTION）
    range        <- 支持的时间范围（两个时间戳）
```

**wakealarm 接口（shell）**：

```sh
# 设置 60 秒后唤醒（相对时间，+ 前缀）
echo "+60" > /sys/class/rtc/rtc0/wakealarm

# 设置绝对 UNIX 时间戳唤醒
date -d "2026-03-23 15:00:00 UTC" +%s > /sys/class/rtc/rtc0/wakealarm

# 取消 alarm（写 0）
echo "0" > /sys/class/rtc/rtc0/wakealarm

# 读取当前 alarm 时间
cat /sys/class/rtc/rtc0/wakealarm
```

**hwclock 工具**对 `/dev/rtc0` 的使用：

```sh
hwclock --show               # 读取 RTC 时间（RTC_RD_TIME ioctl）
hwclock --systohc            # 将系统时间写入 RTC（RTC_SET_TIME ioctl）
hwclock --hctosys            # 读取 RTC 时间设置系统时间
hwclock --adjust             # 按校正因子调整 RTC 时间
hwclock --verbose            # 显示详细信息，包括 drift 计算
```

**/proc/driver/rtc**（`drivers/rtc/proc.c`）输出格式示例：

```
rtc_time        : 12:34:56
rtc_date        : 2026-03-23
alrm_time       : 15:00:00
alrm_date       : 2026-03-23
alarm_IRQ       : yes
alrm_pending    : no
update IRQ enabled      : no
periodic IRQ enabled    : no
periodic IRQ frequency  : 1
max user IRQ frequency  : 64
24hr                    : yes
```

---

## 8. 典型驱动实现示例

### 8.1 简单 hwmon 驱动骨架

以下展示基于 `hwmon_device_register_with_info()` 的现代驱动模式（可参考 `drivers/hwmon/lm75.c` 等实际驱动）：

```c
#include <linux/hwmon.h>
#include <linux/i2c.h>

struct my_sensor_data {
    struct i2c_client *client;
    // 驱动私有数据
};

static umode_t my_is_visible(const void *drvdata,
                             enum hwmon_sensor_types type,
                             u32 attr, int channel)
{
    switch (type) {
    case hwmon_temp:
        switch (attr) {
        case hwmon_temp_input: return 0444;
        case hwmon_temp_max:   return 0644;  // 可写
        case hwmon_temp_crit:  return 0644;
        case hwmon_temp_alarm: return 0444;
        default: return 0;
        }
    case hwmon_fan:
        if (attr == hwmon_fan_input) return 0444;
        return 0;
    default:
        return 0;
    }
}

static int my_read(struct device *dev, enum hwmon_sensor_types type,
                   u32 attr, int channel, long *val)
{
    struct my_sensor_data *data = dev_get_drvdata(dev);

    switch (type) {
    case hwmon_temp:
        if (attr == hwmon_temp_input) {
            *val = read_temp_millidegrees(data, channel);
            return 0;
        }
        break;
    case hwmon_fan:
        if (attr == hwmon_fan_input) {
            *val = read_fan_rpm(data, channel);
            return 0;
        }
        break;
    }
    return -EOPNOTSUPP;
}

static int my_write(struct device *dev, enum hwmon_sensor_types type,
                    u32 attr, int channel, long val)
{
    struct my_sensor_data *data = dev_get_drvdata(dev);

    if (type == hwmon_temp && attr == hwmon_temp_max) {
        write_temp_max_millidegrees(data, channel, val);
        return 0;
    }
    return -EOPNOTSUPP;
}

static const struct hwmon_ops my_ops = {
    .is_visible = my_is_visible,
    .read       = my_read,
    .write      = my_write,
};

// 声明：2 个温度通道，2 个风扇通道
// info[0] 必须是 hwmon_chip（包含芯片级标志）
static const struct hwmon_channel_info * const my_info[] = {
    HWMON_CHANNEL_INFO(chip,
        HWMON_C_REGISTER_TZ),     // 自动注册 thermal zone（需要 DTS 配合）
    HWMON_CHANNEL_INFO(temp,
        HWMON_T_INPUT | HWMON_T_MAX | HWMON_T_CRIT | HWMON_T_ALARM,
        HWMON_T_INPUT | HWMON_T_MAX | HWMON_T_CRIT | HWMON_T_ALARM),
    HWMON_CHANNEL_INFO(fan,
        HWMON_F_INPUT,
        HWMON_F_INPUT),
    NULL  // 必须以 NULL 结尾
};

static const struct hwmon_chip_info my_chip_info = {
    .ops  = &my_ops,
    .info = my_info,
};

static int my_probe(struct i2c_client *client)
{
    struct my_sensor_data *data;
    struct device *hwmon_dev;

    data = devm_kzalloc(&client->dev, sizeof(*data), GFP_KERNEL);
    if (!data)
        return -ENOMEM;
    data->client = client;
    i2c_set_clientdata(client, data);

    // 注册后自动创建（假设分配到 hwmon0）：
    // /sys/class/hwmon/hwmon0/name       = "my_sensor"
    // /sys/class/hwmon/hwmon0/temp1_input（通道 0，base=1，故 temp1）
    // /sys/class/hwmon/hwmon0/temp1_max  （可写）
    // /sys/class/hwmon/hwmon0/temp1_crit （可写）
    // /sys/class/hwmon/hwmon0/temp1_alarm
    // /sys/class/hwmon/hwmon0/temp2_input ...
    // /sys/class/hwmon/hwmon0/fan1_input
    // /sys/class/hwmon/hwmon0/fan2_input
    // 并自动为两个温度通道尝试注册 thermal zone（DTS 中需有配置）
    hwmon_dev = devm_hwmon_device_register_with_info(
        &client->dev, "my_sensor", data, &my_chip_info, NULL);
    return PTR_ERR_OR_ZERO(hwmon_dev);
}
```

### 8.2 简单 power_supply 驱动骨架

```c
#include <linux/power_supply.h>
#include <linux/platform_device.h>

static const enum power_supply_property bat_props[] = {
    POWER_SUPPLY_PROP_STATUS,
    POWER_SUPPLY_PROP_HEALTH,
    POWER_SUPPLY_PROP_PRESENT,
    POWER_SUPPLY_PROP_CAPACITY,
    POWER_SUPPLY_PROP_VOLTAGE_NOW,
    POWER_SUPPLY_PROP_CURRENT_NOW,
    POWER_SUPPLY_PROP_TEMP,
    POWER_SUPPLY_PROP_MODEL_NAME,   // 字符串属性
};

static int bat_get_property(struct power_supply *psy,
                            enum power_supply_property psp,
                            union power_supply_propval *val)
{
    struct bat_priv *priv = power_supply_get_drvdata(psy);

    switch (psp) {
    case POWER_SUPPLY_PROP_STATUS:
        // 返回 POWER_SUPPLY_STATUS_* 枚举
        val->intval = read_charge_status(priv);
        break;
    case POWER_SUPPLY_PROP_HEALTH:
        val->intval = read_health(priv);   // 返回 POWER_SUPPLY_HEALTH_*
        break;
    case POWER_SUPPLY_PROP_PRESENT:
        val->intval = 1;
        break;
    case POWER_SUPPLY_PROP_CAPACITY:
        val->intval = read_soc_percent(priv);    // 0-100
        break;
    case POWER_SUPPLY_PROP_VOLTAGE_NOW:
        val->intval = read_voltage_uv(priv);     // 微伏
        break;
    case POWER_SUPPLY_PROP_CURRENT_NOW:
        val->intval = read_current_ua(priv);     // 微安（放电时为负）
        break;
    case POWER_SUPPLY_PROP_TEMP:
        val->intval = read_temp_decisc(priv);    // 1/10 摄氏度
        break;
    case POWER_SUPPLY_PROP_MODEL_NAME:
        val->strval = "LithiumPack-4000mAh";     // const char *
        break;
    default:
        return -EINVAL;
    }
    return 0;
}

static const struct power_supply_desc bat_desc = {
    .name            = "BAT0",
    .type            = POWER_SUPPLY_TYPE_BATTERY,
    .properties      = bat_props,
    .num_properties  = ARRAY_SIZE(bat_props),
    .get_property    = bat_get_property,
    // 不设置 no_thermal，允许框架自动注册 thermal zone
};

static int bat_probe(struct platform_device *pdev)
{
    struct bat_priv *priv;
    struct power_supply_config cfg = {};
    struct power_supply *psy;

    priv = devm_kzalloc(&pdev->dev, sizeof(*priv), GFP_KERNEL);
    if (!priv)
        return -ENOMEM;

    cfg.drv_data = priv;
    cfg.fwnode   = dev_fwnode(&pdev->dev);

    // 注册后创建：
    // /sys/class/power_supply/BAT0/
    // 所有在 bat_props 中声明的属性文件
    // 以及框架自动创建的 type/uevent 等
    psy = devm_power_supply_register(&pdev->dev, &bat_desc, &cfg);
    if (IS_ERR(psy))
        return PTR_ERR(psy);

    platform_set_drvdata(pdev, psy);

    // 注册 IRQ（如电量变化中断）
    // devm_request_irq(&pdev->dev, irq, bat_irq_handler, ...)
    return 0;
}

// 在 IRQ 处理函数或轮询工作队列中：
static irqreturn_t bat_irq_handler(int irq, void *data)
{
    struct power_supply *psy = data;
    // 触发状态变更通知：更新 sysfs、发送 uevent、触发 notifier
    power_supply_changed(psy);
    return IRQ_HANDLED;
}
```

### 8.3 简单 RTC 驱动骨架

```c
#include <linux/rtc.h>
#include <linux/i2c.h>
#include <linux/bcd.h>

static int myrtc_read_time(struct device *dev, struct rtc_time *tm)
{
    struct i2c_client *client = to_i2c_client(dev);
    u8 buf[7];

    // 从 I2C 寄存器 0x00 起读取 7 字节 BCD 格式时间
    i2c_smbus_read_i2c_block_data(client, 0x00, 7, buf);

    tm->tm_sec  = bcd2bin(buf[0] & 0x7F);
    tm->tm_min  = bcd2bin(buf[1] & 0x7F);
    tm->tm_hour = bcd2bin(buf[2] & 0x3F);
    // buf[3] = 星期（0-6），通常不使用
    tm->tm_mday = bcd2bin(buf[4] & 0x3F);
    tm->tm_mon  = bcd2bin(buf[5] & 0x1F) - 1;   // 0-based month
    tm->tm_year = bcd2bin(buf[6]) + 100;          // 相对于 1900 年，2000 年 = 100
    return 0;
}

static int myrtc_set_time(struct device *dev, struct rtc_time *tm)
{
    struct i2c_client *client = to_i2c_client(dev);
    u8 buf[7];

    buf[0] = bin2bcd(tm->tm_sec);
    buf[1] = bin2bcd(tm->tm_min);
    buf[2] = bin2bcd(tm->tm_hour);
    buf[3] = bin2bcd(tm->tm_wday);
    buf[4] = bin2bcd(tm->tm_mday);
    buf[5] = bin2bcd(tm->tm_mon + 1);
    buf[6] = bin2bcd(tm->tm_year - 100);

    return i2c_smbus_write_i2c_block_data(client, 0x00, 7, buf);
}

static int myrtc_read_alarm(struct device *dev, struct rtc_wkalrm *alarm)
{
    // 从硬件读取 alarm 寄存器
    alarm->enabled = read_alarm_enable_bit(dev);
    alarm->pending = read_alarm_flag(dev);
    // 填充 alarm->time（BCD 解码，-1 表示硬件不支持该字段）
    alarm->time.tm_sec  = -1;  // 若硬件不支持秒级 alarm
    alarm->time.tm_min  = bcd2bin(read_alarm_min(dev));
    alarm->time.tm_hour = bcd2bin(read_alarm_hour(dev));
    alarm->time.tm_mday = -1;  // 若硬件不支持日期 alarm
    alarm->time.tm_mon  = -1;
    alarm->time.tm_year = -1;
    return 0;
}

static int myrtc_set_alarm(struct device *dev, struct rtc_wkalrm *alarm)
{
    // 写入 alarm 寄存器
    write_alarm_min(dev, bin2bcd(alarm->time.tm_min));
    write_alarm_hour(dev, bin2bcd(alarm->time.tm_hour));
    // 设置 alarm 使能位
    if (alarm->enabled)
        set_alarm_enable_bit(dev);
    else
        clear_alarm_enable_bit(dev);
    return 0;
}

static int myrtc_alarm_irq_enable(struct device *dev, unsigned int enabled)
{
    if (enabled)
        set_alarm_irq_bit(dev);
    else
        clear_alarm_irq_bit(dev);
    return 0;
}

static const struct rtc_class_ops myrtc_ops = {
    .read_time        = myrtc_read_time,
    .set_time         = myrtc_set_time,
    .read_alarm       = myrtc_read_alarm,
    .set_alarm        = myrtc_set_alarm,
    .alarm_irq_enable = myrtc_alarm_irq_enable,
};

static int myrtc_probe(struct i2c_client *client)
{
    struct rtc_device *rtc;
    int err;

    // 第一步：分配并初始化 rtc_device
    rtc = devm_rtc_allocate_device(&client->dev);
    if (IS_ERR(rtc))
        return PTR_ERR(rtc);

    // 驱动可在注册前修改 rtc_device 的各项参数
    rtc->ops = &myrtc_ops;

    // 声明硬件支持的时间范围（避免框架接受无效时间）
    rtc->range_min = RTC_TIMESTAMP_BEGIN_2000;   // 2000-01-01
    rtc->range_max = RTC_TIMESTAMP_END_2099;     // 2099-12-31

    // I2C 总线延迟约 40ms，调整写入偏移补偿
    rtc->set_offset_nsec = NSEC_PER_SEC + 40 * NSEC_PER_MSEC;

    // 注册 alarm 中断（若支持）
    if (client->irq > 0) {
        err = devm_request_threaded_irq(&client->dev, client->irq,
                                        NULL, myrtc_irq_handler,
                                        IRQF_ONESHOT | IRQF_TRIGGER_FALLING,
                                        "myrtc alarm", rtc);
        if (err)
            return err;
    }

    // 第二步：正式注册到内核
    // 注册后创建：
    //   /dev/rtc0（若为首个）
    //   /sys/class/rtc/rtc0/（date/time/wakealarm 等）
    //   /proc/driver/rtc（若 CONFIG_RTC_INTF_PROC）
    //   若匹配 CONFIG_RTC_HCTOSYS_DEVICE，立即同步系统时间
    return devm_rtc_register_device(rtc);
}

// alarm 中断处理（线程化 IRQ，可调用可睡眠函数）
static irqreturn_t myrtc_irq_handler(int irq, void *data)
{
    struct rtc_device *rtc = data;
    u8 status = read_irq_status(rtc);  // 读取并清除中断标志

    // 通知 RTC 核心：发生了 1 次 alarm 中断（RTC_AF）
    rtc_update_irq(rtc, 1, RTC_IRQF | RTC_AF);
    return IRQ_HANDLED;
}
```

---

## 9. 总结

### 设计哲学对比

| 子系统 | 设计重点 | 抽象层级 | 适用场景 |
|--------|----------|----------|----------|
| hwmon  | 标准化传感器属性命名，最大化减少驱动样板代码 | 属性级（每个 sysfs 文件独立） | 主板 EC、CPU 温控芯片、风扇控制器 |
| power_supply | 统一电源拓扑（电源链），支持复杂充电算法 | 设备级（属性通过枚举统一访问） | 锂电池/充电器/AC 适配器/UPS |
| RTC | 简单可靠，确保时间同步的正确性 | 操作级（独立函数指针，清晰边界） | 时钟芯片、CMOS RTC、EFI 时间服务 |

### 初始化顺序

三者均使用 `subsys_initcall`，在 `device_initcall`（驱动 probe）之前完成：

```
early_initcall
    |
postcore_initcall
    |
arch_initcall
    |
subsys_initcall
    +-- hwmon_init()           class_register(&hwmon_class)
    +-- power_supply_class_init()  power_supply_init_attrs();
    |                              class_register(&power_supply_class)
    +-- rtc_init()             class_register(&rtc_class); rtc_dev_init()
    |
fs_initcall
    |
device_initcall  <-- 所有具体驱动的 probe() 在此阶段被调用
    +-- module_i2c_driver(lm75_driver)       -> lm75_probe()
    +-- module_platform_driver(bq27xxx_driver) -> bq27xxx_probe()
    +-- module_i2c_driver(ds1307_driver)     -> ds1307_probe()
```

### 关键设计模式

1. **devm 生命周期绑定**：所有现代驱动使用 `devm_*` API，确保驱动卸载时自动清理，无需手写 `remove()` 函数中的逆初始化代码。`devres_alloc` + `devm_add_action_or_reset` 构成通用的资源释放注册机制。

2. **IDA 设备编号管理**：hwmon（`hwmon_ida`，`drivers/hwmon/hwmon.c:148`）和 RTC（`rtc_ida`，`drivers/rtc/class.c:23`）使用 `DEFINE_IDA` 分配唯一序号；power_supply 使用设备名称（`desc->name`）直接作为 sysfs 目录名，不需要序号，但这要求名称在系统中唯一。

3. **工作队列异步通知**：power_supply 的状态变更（`changed_work`，`include/linux/power_supply.h:329`）、RTC 的 alarm 处理（`irqwork`，`include/linux/rtc.h:112`）均通过工作队列异步完成，避免在中断上下文直接操作 sysfs。hwmon 的报警通知（`hwmon_notify_event`）通常由驱动在工作队列中调用。

4. **thermal 框架集成**：hwmon 通过 `HWMON_C_REGISTER_TZ` + DTS 自动集成（双向：读温度+写阈值）；power_supply 通过 `POWER_SUPPLY_PROP_TEMP` 属性存在性自动集成（单向：仅读温度）；两者均实现 `thermal_zone_device_ops`，使 thermal 框架可以控制冷却动作。RTC 不参与 thermal，但在 suspend/resume 中同步系统时钟，间接支持热管理策略的时序精确性。

5. **属性扩展机制**：power_supply 的 `power_supply_ext` 扩展 API（`include/linux/power_supply.h:292`）允许运行时动态追加属性，而无需修改原驱动，这在 USB PD 协商、充电器热插拔等场景中非常有用。`power_supply_register_extension()`（`drivers/power/supply/power_supply_core.c:1409`）执行时会同步更新 sysfs 属性组和 hwmon 节点。

6. **锁的层次**：hwmon 在框架层持 `mutex`（一把锁保护所有属性访问）；power_supply 使用 `spinlock`（`changed_lock`）保护变更标志和 `rwsem`（`extensions_sem`）保护扩展列表；RTC 在框架层持 `mutex ops_lock`（每次 ops 调用前），同时用 `spinlock irq_lock` 保护中断数据。三者在不同场景的锁粒度体现了各自的并发访问模式。

---

*由 Claude Code 分析生成*

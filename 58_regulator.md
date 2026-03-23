# Linux 内核 Regulator（电源轨调节）框架深度分析

> 基于 Linux 内核源码，主要分析文件：
> - `drivers/regulator/core.c`
> - `include/linux/regulator/driver.h`
> - `include/linux/regulator/consumer.h`
> - `include/linux/regulator/machine.h`
> - `drivers/regulator/fixed.c`
> - `drivers/regulator/internal.h`

---

## 目录

1. [框架概述与设计目标](#1-框架概述与设计目标)
2. [整体架构](#2-整体架构)
3. [核心数据结构](#3-核心数据结构)
4. [regulator_ops 操作集详解](#4-regulator_ops-操作集详解)
5. [电压范围：linear_range 与电压表](#5-电压范围linear_range-与电压表)
6. [使能计数与多 consumer 共享](#6-使能计数与多-consumer-共享)
7. [级联供电与 regulator 树](#7-级联供电与-regulator-树)
8. [约束系统（Constraints）](#8-约束系统constraints)
9. [设备树 Binding](#9-设备树-binding)
10. [固定电压调节器：fixed.c](#10-固定电压调节器fixedc)
11. [PMIC 与 MFD 多功能设备](#11-pmic-与-mfd-多功能设备)
12. [动态模式切换（DRMS）](#12-动态模式切换drms)
13. [regulator_register 注册流程](#13-regulator_register-注册流程)
14. [regulator_get 与 consumer 获取流程](#14-regulator_get-与-consumer-获取流程)
15. [Regulator 与 PM QoS 的关系](#15-regulator-与-pm-qos-的关系)
16. [错误检测与通知链](#16-错误检测与通知链)
17. [sysfs 与 debugfs 接口](#17-sysfs-与-debugfs-接口)
18. [锁机制：wound-wait mutex](#18-锁机制wound-wait-mutex)
19. [实际应用示例](#19-实际应用示例)
20. [总结](#20-总结)

---

## 1. 框架概述与设计目标

Linux Regulator 框架是内核中负责管理电源轨（power rail）的子系统，由 Wolfson Microelectronics 的 Liam Girdwood 于 2007-2008 年开发，最初的版权归属于 Wolfson Microelectronics PLC 和 SlimLogic Ltd（见 `drivers/regulator/core.c` 第 1-8 行）。

框架的核心设计目标：

1. **电压/电流控制**：允许软件动态调整电源轨的输出电压或电流限制。
2. **工作模式控制**：支持 fast/normal/idle/standby 等多种效率模式。
3. **共享与引用计数**：多个 consumer 设备可安全共享同一 regulator。
4. **硬件抽象**：屏蔽底层 PMIC 的寄存器差异，提供统一 API。
5. **动态模式切换（DRMS）**：根据实际负载自动选择最高效的工作模式。
6. **电源树管理**：支持 regulator 级联（父 regulator 为子 regulator 供电）。

`consumer.h` 头文件第 19-28 行的注释很好地阐述了 DRMS 的设计意图：

> 设备 x、y、z 共享 regulator r。设备 x 和 y 在 IO 时各消耗 20mA，空闲时 1mA；设备 z 负载时消耗 100mA，空闲时 5mA。当负载 > 100mA 时 regulator r 在 NORMAL 模式效率 > 90%，但低于 100mA 时效率急剧下降到 60%；在 IDLE 模式负载 < 10mA 时效率 > 90%。因此 regulator r 将在负载 > 10mA 时工作在 normal 模式，负载 <= 10mA 时工作在 IDLE 模式。

---

## 2. 整体架构

```
用户空间
   |
   | (sysfs / debugfs)
   v
+------------------------------------------------------------------+
|                     Regulator 核心层                              |
|   drivers/regulator/core.c                                        |
|                                                                    |
|  +------------------+    +------------------+                     |
|  | regulator_map    |    | regulator_coupler|                     |
|  | (供给映射表)      |    | (耦合调节器)     |                     |
|  +------------------+    +------------------+                     |
|                                                                    |
|  全局链表:                                                         |
|  regulator_map_list        regulator_coupler_list                 |
|  regulator_ena_gpio_list   regulator_supply_alias_list            |
+------------------------------------------------------------------+
         |                               |
         | regulator_register()          | regulator_get()
         v                               v
+--------------------+          +--------------------+
|  regulator_dev     |<---------| regulator          |
|  (rdev, 硬件侧)    | consumer | (consumer handle)  |
|                    |  _list   |                    |
|  .desc----------->|          |  .rdev------------>|
|  .constraints      |          |  .enable_count     |
|  .consumer_list    |          |  .uA_load          |
|  .supply---------> |          |  .voltage[]        |
|  .use_count        |          +--------------------+
|  .mutex (ww)       |
+--------------------+
         |
         | .desc
         v
+--------------------+
|  regulator_desc    |
|  (静态描述，只读)  |
|                    |
|  .name             |
|  .ops----------->  |
|  .supply_name      |
|  .n_voltages       |
|  .linear_ranges    |
|  .volt_table       |
|  .enable_reg       |
|  .vsel_reg         |
+--------------------+
         |
         | .ops
         v
+--------------------+
|  regulator_ops     |
|                    |
|  .enable()         |
|  .disable()        |
|  .is_enabled()     |
|  .set_voltage()    |
|  .get_voltage()    |
|  .set_mode()       |
|  .get_mode()       |
|  ...               |
+--------------------+

电源树（supply chain）示例：
  [VBAT: 锂电池]
       |
       | supply
       v
  [PMIC DCDC1: 5V]
       |
       | supply
       v
  [LDO1: 3.3V] <-- rdev->supply 指向上级 regulator 的 consumer handle
       |
       | consumer
       v
  [WiFi 模块, Camera, ...]
```

---

## 3. 核心数据结构

### 3.1 `struct regulator_dev`（rdev）—— 硬件侧

`regulator_dev` 是 Regulator 框架中代表一个物理调节器设备的结构体，其完整定义分散在 `include/linux/regulator/driver.h`（对外暴露部分）和内部头文件中。通过 `drivers/regulator/core.c` 的 `regulator_register()` 函数（第 5983 行）创建和初始化。

关键字段（由 `core.c` 的使用模式推断）：

```c
struct regulator_dev {
    const struct regulator_desc *desc;     // 静态描述符，指向不可变的硬件描述
    struct regulation_constraints *constraints; // 运行时约束（从 init_data 复制）
    struct regulator *supply;              // 上游供电 regulator 的 consumer handle
    const char *supply_name;              // 上游供电名称（用于延迟绑定）

    struct list_head consumer_list;       // 所有 consumer 的链表
    unsigned int use_count;              // 被使能的 consumer 数量（全局引用计数）
    unsigned int open_count;             // 被 get 的 consumer 数量
    unsigned int bypass_count;

    struct ww_mutex mutex;               // wound-wait 互斥锁（防死锁）
    struct task_struct *mutex_owner;     // 当前持有者（支持嵌套加锁）
    int ref_cnt;                         // 同一任务的重入计数

    struct regmap *regmap;               // regmap 句柄（用于寄存器访问）
    struct regulator_enable_gpio *ena_pin; // 共享 GPIO 使能引脚
    unsigned int ena_gpio_state;         // GPIO 当前状态

    struct device dev;                   // 嵌入 device（注册到 sysfs）
    struct dentry *debugfs;             // debugfs 目录项

    struct blocking_notifier_head notifier; // 事件通知链
    struct delayed_work disable_work;    // 延迟禁用工作队列项

    struct coupling_desc coupling_desc;  // 耦合调节器描述（用于电压平衡）
    struct notifier_block supply_fwd_nb; // 供电事件转发 notifier

    unsigned int is_switch:1;           // 是否是纯开关型（无电压控制）
    ktime_t last_off;                   // 上次关闭时间（用于 off_on_delay）
    int pw_requested_mW;                // 已请求的功率预算
};
```

关键点：
- `use_count`（第 809 行 `num_users_show` 中直接读取 `rdev->use_count`）是全局使能计数，当任何一个 consumer 调用 `regulator_enable()` 时递增。
- `consumer_list` 链接所有持有该 rdev 的 `struct regulator`（consumer handle）实例。
- `supply` 字段指向父 regulator 的 consumer handle，构成 regulator 树，在 `_regulator_enable()` 第 3123 行有直接体现：`if (rdev->use_count == 0 && rdev->supply)`。

### 3.2 `struct regulator`（consumer handle）—— consumer 侧

定义于 `drivers/regulator/internal.h` 第 45-59 行：

```c
struct regulator {
    struct device *dev;                  // consumer 设备
    struct list_head list;               // 链入 rdev->consumer_list
    unsigned int always_on:1;            // 该 consumer 是否要求始终开启
    unsigned int bypass:1;               // 是否处于 bypass 模式
    unsigned int device_link:1;          // 是否建立了 device_link
    int uA_load;                         // 该 consumer 的负载电流（用于 DRMS）
    unsigned int enable_count;           // 该 consumer 的使能计数（per-consumer）
    unsigned int deferred_disables;      // 延迟禁用次数
    struct regulator_voltage voltage[REGULATOR_STATES_NUM]; // 每个 PM 状态的电压请求
    const char *supply_name;            // supply 名称
    struct device_attribute dev_attr;   // sysfs 属性
    struct regulator_dev *rdev;         // 指向对应的 rdev
    struct dentry *debugfs;             // 该 consumer 的 debugfs 目录
};
```

`REGULATOR_STATES_NUM` 定义为 `PM_SUSPEND_MAX + 1`（`internal.h` 第 16 行），涵盖：
- `PM_SUSPEND_ON`（运行态）
- `PM_SUSPEND_TO_IDLE`
- `PM_SUSPEND_STANDBY`
- `PM_SUSPEND_MEM`
- `PM_SUSPEND_MAX`（磁盘休眠）

`struct regulator_voltage`（`internal.h` 第 29-32 行）：

```c
struct regulator_voltage {
    int min_uV;
    int max_uV;
};
```

每个 consumer 为自己请求的电压范围存储在 `voltage[state]` 数组中，核心层在 `regulator_check_consumers()`（`core.c` 第 474 行）中遍历所有 consumer 的请求，求交集来确定最终电压。

### 3.3 `struct regulator_desc`（静态描述符）

定义于 `include/linux/regulator/driver.h` 第 369-445 行，是驱动注册时提供的**只读**静态信息：

```c
struct regulator_desc {
    const char *name;              // regulator 名称（如 "DCDC1"、"LDO1"）
    const char *supply_name;       // 上游供电名称（用于建立 regulator 树）
    const char *of_match;          // DT compatible 匹配名
    bool of_match_full_name;       // 是否用全路径名匹配 DT 节点
    const char *regulators_node;   // DT 中包含 regulator 定义的节点名
    int (*of_parse_cb)(...);       // DT 解析回调
    int (*init_cb)(...);           // 初始化回调

    int id;                        // 数字 ID
    unsigned int continuous_voltage_range:1; // 是否支持连续电压范围
    unsigned n_voltages;           // 支持的电压挡位数量（list_voltage 的上限）
    unsigned int n_current_limits; // 支持的电流限制挡位数量

    const struct regulator_ops *ops; // 操作函数集（核心）

    enum regulator_type type;      // REGULATOR_VOLTAGE 或 REGULATOR_CURRENT

    // 线性电压映射（简单情况）
    unsigned int min_uV;           // 最低选择器对应的电压（uV）
    unsigned int uV_step;          // 每个选择器步长（uV）
    unsigned int linear_min_sel;   // 线性映射的最小选择器值
    int fixed_uV;                  // 固定电压值（固定型 regulator）
    unsigned int ramp_delay;       // 电压稳定时间（uV/us）
    int min_dropout_uV;            // 最小压差（LDO 特性）

    // 分段线性映射
    const struct linear_range *linear_ranges;
    const unsigned int *linear_range_selectors_bitfield;
    int n_linear_ranges;

    // 非线性电压表
    const unsigned int *volt_table; // 电压映射表（非线性情况）
    const unsigned int *curr_table; // 电流限制映射表

    // 寄存器映射（配合 regmap 使用）
    unsigned int vsel_reg;         // 电压选择器寄存器
    unsigned int vsel_mask;        // 选择器位掩码
    unsigned int vsel_step;        // 选择器步进（用于渐变）
    unsigned int enable_reg;       // 使能控制寄存器
    unsigned int enable_mask;      // 使能位掩码
    unsigned int enable_val;       // 使能值
    unsigned int disable_val;      // 禁用值
    bool enable_is_inverted;       // 使能逻辑是否反转

    unsigned int enable_time;      // 使能后稳定时间（us）
    unsigned int off_on_delay;     // 关闭到再开启的最小间隔（us）
    unsigned int poll_enabled_time; // 轮询使能状态的间隔（us）

    unsigned int (*of_map_mode)(unsigned int mode); // DT mode 值映射回调
};
```

### 3.4 `struct regulator_config`（动态配置）

定义于 `include/linux/regulator/driver.h` 第 463-471 行，在驱动 probe 时临时构造，传递给 `regulator_register()`：

```c
struct regulator_config {
    struct device *dev;                  // 驱动的 device（通常是 PMIC 子设备）
    const struct regulator_init_data *init_data; // 平台初始化数据（含约束）
    void *driver_data;                   // 驱动私有数据
    struct device_node *of_node;         // 对应的 DT 节点
    struct regmap *regmap;               // regmap 句柄
    struct gpio_desc *ena_gpiod;         // GPIO 使能描述符
};
```

### 3.5 各结构体关系总结

```
regulator_config -----(probe 时传入)----> regulator_register()
                                                |
                                                v
                                          regulator_dev (rdev)
                                          |     |      |
                              .desc ------+  .constraints  .supply
                              |                |               |
                         regulator_desc    regulation_      regulator
                         (静态只读)        constraints       (上游 consumer
                              |            (动态，含           handle)
                              v             always_on 等)
                         regulator_ops
                         (函数指针集)

                    rdev->consumer_list --> regulator --> regulator --> ...
                                           (consumer A)  (consumer B)
```

---

## 4. `regulator_ops` 操作集详解

`struct regulator_ops` 定义于 `include/linux/regulator/driver.h` 第 159-244 行，是驱动与框架之间的核心接口。所有字段均为函数指针，驱动只需实现与硬件能力对应的子集。

### 4.1 使能/禁用操作

```c
int (*enable)(struct regulator_dev *);
int (*disable)(struct regulator_dev *);
int (*is_enabled)(struct regulator_dev *);
```

**调用路径**（`core.c` 第 2967-3048 行，`_regulator_do_enable()`）：

```
regulator_enable(consumer_handle)
  -> regulator_lock_dependent(rdev, &ww_ctx)  // 递归锁定供电链
  -> _regulator_enable(regulator)
       -> _regulator_enable(rdev->supply)     // 先使能上游供电（递归）
       -> _regulator_handle_consumer_enable() // consumer->enable_count++
       -> _regulator_do_enable(rdev)
            -> 查询 enable_time（稳定时间）
            -> if rdev->ena_pin:              // GPIO 控制
                 regulator_ena_gpio_ctrl(rdev, true)
               elif ops->enable:             // 驱动回调
                 ops->enable(rdev)
            -> fsleep(delay)                 // 等待电压稳定
            -> if poll_enabled_time:         // 轮询确认使能成功
                 is_enabled(rdev) 或 get_status(rdev)
       -> rdev->use_count++                  // 全局使能计数递增
  -> regulator_unlock_dependent(rdev, &ww_ctx)
```

`_regulator_is_enabled()`（第 3458-3469 行）的判断优先级：

```c
static int _regulator_is_enabled(struct regulator_dev *rdev)
{
    /* GPIO 控制始终优先 */
    if (rdev->ena_pin)
        return rdev->ena_gpio_state;

    /* 无 is_enabled 回调则假定始终开启 */
    if (!rdev->desc->ops->is_enabled)
        return 1;

    return rdev->desc->ops->is_enabled(rdev);
}
```

### 4.2 电压控制操作

```c
int (*set_voltage)(struct regulator_dev *, int min_uV, int max_uV,
                   unsigned *selector);
int (*map_voltage)(struct regulator_dev *, int min_uV, int max_uV);
int (*set_voltage_sel)(struct regulator_dev *, unsigned selector);
int (*get_voltage)(struct regulator_dev *);
int (*get_voltage_sel)(struct regulator_dev *);
int (*list_voltage)(struct regulator_dev *, unsigned selector);
```

框架提供两条设置电压的路径（`_regulator_do_set_voltage()`，`core.c` 第 3895-4000 行）：

**路径一：直接电压设置**（驱动实现 `set_voltage`）
```
set_voltage(rdev, min_uV, max_uV, &selector)
  -> list_voltage(rdev, selector) 获取实际电压值
```

**路径二：选择器设置**（驱动实现 `set_voltage_sel`，更常见）
```
map_voltage(rdev, min_uV, max_uV)    // 电压 -> 选择器
  -> set_voltage_sel(rdev, selector) // 写入寄存器
  -> list_voltage(rdev, selector)    // 反查确认
```

电压变更后的稳定等待：

```c
if (ops->set_voltage_time_sel) {
    // 使用新旧选择器计算等待时间（更精确）
    delay = ops->set_voltage_time_sel(rdev, old_selector, selector);
} else {
    // 使用新旧电压值计算等待时间
    delay = ops->set_voltage_time(rdev, old_uV, best_val);
}
fsleep(delay);  // 等待电压稳定后再继续
```

**注意**：`set_voltage` 和 `set_voltage_sel` 只能实现其中一个（`core.c` 第 6020-6023 行有 `WARN_ON` 检查）；类似地，`get_voltage` 和 `get_voltage_sel` 也是互斥的。

### 4.3 电流限制操作

```c
int (*set_current_limit)(struct regulator_dev *, int min_uA, int max_uA);
int (*get_current_limit)(struct regulator_dev *);
int (*set_input_current_limit)(struct regulator_dev *, int lim_uA);
```

注意参数单位是微安（uA）。`set_current_limit` 接收一个范围，驱动应选择不超过 `max_uA` 的最接近值。

### 4.4 工作模式操作

```c
int (*set_mode)(struct regulator_dev *, unsigned int mode);
unsigned int (*get_mode)(struct regulator_dev *);
unsigned int (*get_optimum_mode)(struct regulator_dev *, int input_uV,
                                  int output_uV, int load_uA);
int (*set_load)(struct regulator_dev *, int load_uA);
```

四种工作模式（`consumer.h` 第 82-86 行）：

```c
#define REGULATOR_MODE_INVALID   0x0   // 无效
#define REGULATOR_MODE_FAST      0x1   // 快速响应（高功耗）
#define REGULATOR_MODE_NORMAL    0x2   // 正常模式（最常用）
#define REGULATOR_MODE_IDLE      0x4   // 空闲模式（轻负载高效）
#define REGULATOR_MODE_STANDBY   0x8   // 待机模式（极轻负载）
```

模式值的设计：数值越小功耗越高，越大越节能。`regulator_mode_constrain()` 的查找逻辑（`core.c` 第 554-559 行）：

```c
while (*mode) {
    if (rdev->constraints->valid_modes_mask & *mode)
        return 0;
    *mode /= 2;  // 若请求模式不支持，尝试更高性能的模式
}
```

### 4.5 保护与错误检测操作

```c
int (*set_over_current_protection)(struct regulator_dev *, int lim_uA,
                                    int severity, bool enable);
int (*set_over_voltage_protection)(struct regulator_dev *, int lim_uV,
                                    int severity, bool enable);
int (*set_under_voltage_protection)(struct regulator_dev *, int lim_uV,
                                     int severity, bool enable);
int (*set_thermal_protection)(struct regulator_dev *, int lim,
                               int severity, bool enable);
int (*get_error_flags)(struct regulator_dev *, unsigned int *flags);
```

严重级别（`driver.h` 第 43-50 行）：
- `REGULATOR_SEVERITY_PROT`：硬件自动关断输出
- `REGULATOR_SEVERITY_ERR`：硬件可能损坏但未自动关断
- `REGULATOR_SEVERITY_WARN`：仍可恢复但需采取措施

### 4.6 挂起状态操作

```c
int (*set_suspend_voltage)(struct regulator_dev *, int uV);
int (*set_suspend_enable)(struct regulator_dev *);
int (*set_suspend_disable)(struct regulator_dev *);
int (*set_suspend_mode)(struct regulator_dev *, unsigned int mode);
int (*resume)(struct regulator_dev *rdev);
```

这些操作在 PMIC 进入全局 STANDBY/HIBERNATE 时被调用，允许独立于运行态配置挂起状态下的电压和模式。

---

## 5. 电压范围：`linear_range` 与电压表

### 5.1 `struct linear_range`（分段线性映射）

定义于 `include/linux/linear_range.h`，在 `driver.h` 第 52-59 行提供辅助宏：

```c
/* 用选择器范围初始化 linear_range */
#define REGULATOR_LINEAR_RANGE(_min_uV, _min_sel, _max_sel, _step_uV) \
    LINEAR_RANGE(_min_uV, _min_sel, _max_sel, _step_uV)

/* 用电压范围（不是选择器）初始化 */
#define REGULATOR_LINEAR_VRANGE(_offs_uV, _min_uV, _max_uV, _step_uV) \
    LINEAR_RANGE(_min_uV, ((_min_uV) - (_offs_uV)) / (_step_uV),      \
                 ((_max_uV) - (_offs_uV)) / (_step_uV), _step_uV)
```

`struct linear_range` 的语义：

```
选择器:   _min_sel    _min_sel+1    ...    _max_sel
电压:     _min_uV    _min_uV+step  ...    _min_uV + (_max_sel - _min_sel) * step
```

**应用示例**（典型 LDO 驱动）：

```c
/* 某 PMIC LDO 支持两段线性范围 */
static const struct linear_range ldo_ranges[] = {
    REGULATOR_LINEAR_RANGE(1000000, 0,  15, 100000), // 1.0V~2.5V, step=100mV
    REGULATOR_LINEAR_RANGE(2700000, 16, 31,  50000), // 2.7V~3.45V, step=50mV
};

static const struct regulator_desc ldo_desc = {
    .linear_ranges   = ldo_ranges,
    .n_linear_ranges = ARRAY_SIZE(ldo_ranges),
    .n_voltages      = 32,
    /* ops 中通过 regulator_map_voltage_linear_range() 实现映射 */
};
```

`regulator_desc` 中相关字段（`driver.h` 第 396-399 行）：

```c
const struct linear_range *linear_ranges;
const unsigned int *linear_range_selectors_bitfield;
int n_linear_ranges;
```

当 PMIC 的电压范围选择器本身也需要写入寄存器时（"pickable ranges"），`linear_range_selectors_bitfield` 提供每个范围对应的位字段值，配合 `vsel_range_reg`/`vsel_range_mask` 使用。

### 5.2 简单线性映射

当电压范围只有一段线性区间时，`regulator_desc` 直接提供三个字段（`driver.h` 第 389-391 行）：

```c
unsigned int min_uV;          // 选择器 0（或 linear_min_sel）对应的电压
unsigned int uV_step;         // 每个选择器的电压步长
unsigned int linear_min_sel;  // 有效选择器的起点（0 以下视为不可用）
```

框架内置的 `regulator_list_voltage_linear()` 辅助函数实现：

```
voltage = min_uV + (selector - linear_min_sel) * uV_step
```

### 5.3 非线性电压表（volt_table）

对于电压不均匀分布的 regulator（`driver.h` 第 401-402 行）：

```c
const unsigned int *volt_table;   // 按选择器索引的电压值数组（uV）
const unsigned int *curr_table;   // 按选择器索引的电流限制值数组（uA）
```

示例：

```c
static const unsigned int ldo_volt_table[] = {
    1800000, 2500000, 2800000, 3000000, 3300000,
};

static const struct regulator_desc ldo_desc = {
    .volt_table = ldo_volt_table,
    .n_voltages = ARRAY_SIZE(ldo_volt_table),
    /* 框架通过 regulator_list_voltage_table() 实现 list_voltage */
};
```

### 5.4 固定电压

最简单的情况，驱动直接设置 `fixed_uV`（`driver.h` 第 392 行）：

```c
int fixed_uV;   // 若 n_voltages == 1 且 fixed_uV != 0，则电压固定
```

`_regulator_list_voltage()` 中的处理（`core.c` 第 3477-3479 行）：

```c
if (rdev->desc->fixed_uV && rdev->desc->n_voltages == 1 && !selector)
    return rdev->desc->fixed_uV;
```

---

## 6. 使能计数与多 consumer 共享

Regulator 框架通过两级引用计数实现多 consumer 安全共享：

### 6.1 两级计数机制

```
                    rdev->use_count（全局）
                           |
         +-------------------------------------+
         |                 |                   |
  regulator_A         regulator_B         regulator_C
  .enable_count        .enable_count        .enable_count
  （per-consumer）      （per-consumer）      （per-consumer）
```

- **`regulator->enable_count`**（consumer 级）：记录同一个 consumer handle 调用 `regulator_enable()` 的次数，必须对应相同次数的 `regulator_disable()` 才能真正减少全局计数。
- **`rdev->use_count`**（全局级）：记录当前使能状态下的 consumer 数量（每个 consumer 的 `enable_count` 从 0 变为 1 时递增，从 1 变为 0 时递减）。

### 6.2 使能路径详解

`_regulator_enable()`（`core.c` 第 3116-3179 行）：

```c
static int _regulator_enable(struct regulator *regulator)
{
    struct regulator_dev *rdev = regulator->rdev;
    int ret;

    // 1. 若 rdev 还没有任何使能的 consumer，先递归使能上游供电
    if (rdev->use_count == 0 && rdev->supply) {
        ret = _regulator_enable(rdev->supply);
        if (ret < 0) return ret;
    }

    // 2. 耦合 regulator 的电压平衡
    if (rdev->coupling_desc.n_coupled > 1) {
        ret = regulator_balance_voltage(rdev, PM_SUSPEND_ON);
        ...
    }

    // 3. consumer->enable_count++，并触发 DRMS 更新
    ret = _regulator_handle_consumer_enable(regulator);

    // 4. 若全局 use_count 为 0，检查当前状态并实际使能硬件
    if (rdev->use_count == 0) {
        ret = _regulator_is_enabled(rdev);
        if (ret == -EINVAL || ret == 0) {
            // 硬件未使能，调用 _regulator_do_enable()
            ret = _regulator_do_enable(rdev);
            _notifier_call_chain(rdev, REGULATOR_EVENT_ENABLE, NULL);
        }
        // 若 ret > 0 说明硬件已使能（由 bootloader 等留下），直接 fall through
    }

    // 5. 只有当 consumer 的 enable_count 从 0 变为 1 时，use_count 才递增
    if (regulator->enable_count == 1)
        rdev->use_count++;

    return 0;
}
```

### 6.3 禁用路径详解

`_regulator_disable()`（`core.c` 第 3237-3290 行）：

```c
static int _regulator_disable(struct regulator *regulator)
{
    struct regulator_dev *rdev = regulator->rdev;

    if (regulator->enable_count == 1) {
        // 当前 consumer 的 enable_count 即将归零
        if (rdev->use_count == 1 &&
            !rdev->constraints->always_on) {
            // 是最后一个使能者且允许关闭
            ret = _regulator_do_disable(rdev); // 实际关闭硬件
            _notifier_call_chain(rdev, REGULATOR_EVENT_DISABLE, NULL);
            rdev->use_count = 0;
        } else if (rdev->use_count > 1) {
            rdev->use_count--;  // 仍有其他 consumer，只减计数
        }
    }

    // consumer->enable_count--
    ret = _regulator_handle_consumer_disable(regulator);

    // 若全局计数归零，递归禁用上游供电
    if (rdev->use_count == 0 && rdev->supply)
        ret = _regulator_disable(rdev->supply);

    return ret;
}
```

### 6.4 per-consumer enable_count 的作用

`_regulator_handle_consumer_enable()`（`core.c` 第 3071-3087 行）说明了 per-consumer 计数的意义：

```c
static int _regulator_handle_consumer_enable(struct regulator *regulator)
{
    struct regulator_dev *rdev = regulator->rdev;
    regulator->enable_count++;
    // 只有首次使能（从 0 变 1）时，才需要更新 DRMS（重新计算总负载）
    if (regulator->uA_load && regulator->enable_count == 1) {
        ret = drms_uA_update(rdev);
        ...
    }
    return 0;
}
```

### 6.5 延迟禁用

`regulator_disable_deferred()`（`core.c` 第 3441-3456 行）允许在指定毫秒后才执行禁用，适用于需要一定淬灭时间的设备：

```c
int regulator_disable_deferred(struct regulator *regulator, int ms)
{
    struct regulator_dev *rdev = regulator->rdev;
    if (!ms)
        return regulator_disable(regulator);

    regulator_lock(rdev);
    regulator->deferred_disables++;
    mod_delayed_work(system_power_efficient_wq, &rdev->disable_work,
                     msecs_to_jiffies(ms));
    regulator_unlock(rdev);
    return 0;
}
```

---

## 7. 级联供电与 regulator 树

### 7.1 供电链的建立

regulator 之间的父子关系通过 `supply_name` 字段建立。核心层在注册时解析这个关系（`core.c` 第 6104-6107 行）：

```c
if (init_data && init_data->supply_regulator)
    rdev->supply_name = init_data->supply_regulator;
else if (regulator_desc->supply_name)
    rdev->supply_name = regulator_desc->supply_name;
```

`set_supply()`（`core.c` 第 1798 行附近）被调用后，`rdev->supply` 指向父 regulator 的 consumer handle，父子关系通过懒绑定（lazy binding）机制解析：

```c
// 注册时立即尝试解析
ret = regulator_resolve_supply(rdev);
if (ret)
    // 失败则注册一个 bus device，等待父 regulator 注册后重试
    device_add(&rdev->bdev);
```

### 7.2 供电树示例

```
                   [VIN: 3.6V 锂电池]
                          |
                    supply_name = "vin"
                          |
                          v
              [DCDC1: 1.8V (desc->supply_name = "vin")]
                     rdev->supply --> consumer_handle_for_vin
                          |
             +------------+-------------+
             |                          |
       supply_name="vdd1"        supply_name="vdd1"
             |                          |
             v                          v
    [LDO1: 1.2V]               [LDO2: 1.05V]
       (CPU core)                 (GPU core)
             |
         consumers:
         CPU driver
         (regulator_get(dev, "vdd-cpu"))
```

### 7.3 enable 递归传播

当 consumer 调用 `regulator_enable()` 时，框架自动递归使能整个供电链（`_regulator_enable()` 第 3122-3127 行）：

```c
if (rdev->use_count == 0 && rdev->supply) {
    ret = _regulator_enable(rdev->supply);
    if (ret < 0) return ret;
}
```

同样，当最后一个 consumer 调用 `regulator_disable()` 时，父 regulator 也会被自动禁用（第 3286-3287 行）：

```c
if (ret == 0 && rdev->use_count == 0 && rdev->supply)
    ret = _regulator_disable(rdev->supply);
```

### 7.4 事件向上传播

供电事件（如欠压）通过 `regulator_event_forward_notifier()` 机制向下游传播（`core.c` 第 1727-1755 行）：

```c
static int regulator_event_forward_notifier(struct notifier_block *nb,
                                            unsigned long event, ...)
{
    switch (event) {
    case REGULATOR_EVENT_UNDER_VOLTAGE:
        break;      // 只转发欠压事件
    default:
        return NOTIFY_DONE;
    }
    // 通过 workqueue 异步转发，避免在 notifier 上下文中持锁
    queue_work(system_highpri_wq, &rew->work);
    return NOTIFY_OK;
}
```

---

## 8. 约束系统（Constraints）

### 8.1 `struct regulation_constraints`

定义于 `include/linux/regulator/machine.h` 第 174-242 行，是平台/板级对 regulator 的操作限制：

```c
struct regulation_constraints {
    const char *name;        // 约束名称（也用于 sysfs 显示）

    /* 电压约束 */
    int min_uV;              // 允许设置的最小电压（uV）
    int max_uV;              // 允许设置的最大电压（uV）
    int uV_offset;           // 补偿电压降的偏移量

    /* 电流约束 */
    int min_uA;
    int max_uA;
    int ilim_uA;             // 输入电流限制
    int pw_budget_mW;        // 功率预算（mW）
    int system_load;         // 系统固有负载（不被任何 consumer 捕获）

    /* 耦合约束 */
    u32 *max_spread;         // 耦合 regulator 间允许的最大电压差
    int max_uV_step;         // 每次电压变更的最大步长

    /* 允许的操作掩码 */
    unsigned int valid_modes_mask;  // 允许的工作模式（REGULATOR_MODE_* 的 OR）
    unsigned int valid_ops_mask;    // 允许的操作（REGULATOR_CHANGE_* 的 OR）

    /* 挂起状态配置 */
    struct regulator_state state_disk;     // 磁盘休眠状态
    struct regulator_state state_mem;      // 内存挂起状态
    struct regulator_state state_standby;  // 待机状态
    suspend_state_t initial_state;         // 初始挂起状态

    /* 时序参数 */
    unsigned int ramp_delay;          // 电压爬升速率（uV/us）
    unsigned int settling_time;       // 非线性变压后稳定时间（us）
    unsigned int settling_time_up;    // 升压后稳定时间（us）
    unsigned int settling_time_down;  // 降压后稳定时间（us）
    unsigned int enable_time;         // 使能后稳定时间（us）
    unsigned int uv_less_critical_window_ms; // 欠压事件后的安全窗口（ms）

    /* 位标志 */
    unsigned always_on:1;        // 永不关闭
    unsigned boot_on:1;          // 启动时已使能（bootloader 留下）
    unsigned apply_uV:1;         // 初始化时应用电压约束
    unsigned ramp_disable:1;     // 禁用爬升延迟
    unsigned soft_start:1;       // 软启动（缓慢爬升）
    unsigned pull_down:1;        // 禁用时下拉输出
    unsigned system_critical:1;  // 系统关键 regulator（失效时触发关机）
    unsigned over_current_protection:1;  // 过流自动保护
    unsigned over_current_detection:1;  // 过流通知
    unsigned over_voltage_detection:1;  // 过压通知
    unsigned under_voltage_detection:1; // 欠压通知
    unsigned over_temp_detection:1;     // 过温通知
};
```

### 8.2 `valid_ops_mask` 的作用

允许的操作掩码（`machine.h` 第 35-40 行）：

```c
#define REGULATOR_CHANGE_VOLTAGE    0x1   // 允许软件调压
#define REGULATOR_CHANGE_CURRENT    0x2   // 允许调整电流限制
#define REGULATOR_CHANGE_MODE       0x4   // 允许切换工作模式
#define REGULATOR_CHANGE_STATUS     0x8   // 允许使能/禁用
#define REGULATOR_CHANGE_DRMS       0x10  // 允许 DRMS 自动模式切换
#define REGULATOR_CHANGE_BYPASS     0x20  // 允许进入 bypass 模式
```

`regulator_ops_is_valid()` 在每次操作前检查（`core.c` 第 135-146 行）：

```c
static bool regulator_ops_is_valid(struct regulator_dev *rdev, int ops)
{
    if (!rdev->constraints) {
        rdev_err(rdev, "no constraints\n");
        return false;
    }
    if (rdev->constraints->valid_ops_mask & ops)
        return true;
    return false;
}
```

### 8.3 约束应用流程

`set_machine_constraints()`（`core.c` 第 1446-1689 行）是注册时的关键函数：

```
set_machine_constraints(rdev)
  1. 若无使能机制（无 GPIO 无 ops->enable），强制设为 always_on
  2. machine_constraints_voltage()
     - 若 apply_uV 且 min_uV==max_uV，立即将电压设到约束值
     - 遍历所有 n_voltages，收窄 constraints 到硬件实际支持范围
  3. machine_constraints_current()
     - 调用 ops->set_current_limit() 设置初始电流限制
  4. 设置 ilim_uA（输入电流限制）
  5. suspend_set_initial_state()（设置初始挂起状态）
  6. ops->set_mode()（设置 initial_mode）或 drms_uA_update()
  7. ops->set_ramp_delay()（配置爬升速率）
  8. ops->set_pull_down()、ops->set_soft_start()
  9. 配置过流/过压/欠压/过温保护
  10. 若 always_on 或 boot_on：调用 _regulator_do_enable()
```

### 8.4 `struct regulator_state`（挂起状态配置）

定义于 `machine.h` 第 84-91 行：

```c
struct regulator_state {
    int uV;              // 挂起时的电压（uV）
    int min_uV;          // 允许的最小挂起电压
    int max_uV;          // 允许的最大挂起电压
    unsigned int mode;   // 挂起时的工作模式
    int enabled;         // DO_NOTHING/DISABLE_IN_SUSPEND/ENABLE_IN_SUSPEND
    bool changeable;     // 是否可在运行时修改
};
```

---

## 9. 设备树 Binding

### 9.1 通用 regulator 属性

Linux 内核为 regulator 定义了一套标准 DT binding，以下是最常用的属性（解析逻辑在 `drivers/regulator/of_regulator.c` 中）：

```dts
/* 典型的可调压 LDO 节点 */
ldo1: ldo1 {
    regulator-name = "LDO1";                    /* 映射到 constraints->name */
    regulator-min-microvolt = <1800000>;         /* constraints->min_uV */
    regulator-max-microvolt = <3300000>;         /* constraints->max_uV */
    regulator-microvolt-offset = <0>;            /* constraints->uV_offset */
    regulator-min-microamp = <100000>;           /* constraints->min_uA */
    regulator-max-microamp = <500000>;           /* constraints->max_uA */
    regulator-input-microamp = <1000000>;        /* constraints->ilim_uA */
    regulator-always-on;                         /* constraints->always_on = 1 */
    regulator-boot-on;                           /* constraints->boot_on = 1 */
    regulator-allow-bypass;                      /* 允许 bypass 模式 */
    regulator-allow-set-load;                    /* 允许 set_load */
    regulator-ramp-delay = <100>;                /* ramp_delay（uV/us）*/
    regulator-settling-time-up-us = <500>;       /* settling_time_up */
    regulator-settling-time-down-us = <200>;     /* settling_time_down */
    regulator-enable-ramp-delay = <100>;         /* enable_time（us）*/
    regulator-soft-start;                        /* soft_start = 1 */
    regulator-pull-down;                         /* pull_down = 1 */
    regulator-system-critical;                   /* system_critical = 1 */

    /* 挂起状态配置 */
    regulator-state-mem {
        regulator-on-in-suspend;                 /* ENABLE_IN_SUSPEND */
        regulator-suspend-microvolt = <1800000>; /* 挂起电压 */
        regulator-mode = <REGULATOR_MODE_IDLE>;  /* 挂起模式 */
    };
    regulator-state-disk {
        regulator-off-in-suspend;               /* DISABLE_IN_SUSPEND */
    };

    /* 有效操作掩码（通常由驱动根据 hw 能力自动设置，也可从 DT 覆盖）*/
    regulator-op-mode = <REGULATOR_MODE_NORMAL>;
};
```

### 9.2 固定电压 regulator 的 DT Binding

`drivers/regulator/fixed.c` 匹配的 DT 节点格式（第 363-378 行）：

```dts
/* 固定电压 regulator（regulator-fixed）*/
vdd_3v3: regulator-3v3 {
    compatible = "regulator-fixed";
    regulator-name = "VDD_3V3";
    regulator-min-microvolt = <3300000>;
    regulator-max-microvolt = <3300000>;
    gpio = <&gpio1 10 GPIO_ACTIVE_HIGH>;  /* 使能 GPIO */
    enable-active-high;
    startup-delay-us = <100>;             /* config->startup_delay */
    off-on-delay-us = <1000>;             /* config->off_on_delay */
    vin-supply = <&vbat>;                 /* 上游供电（config->input_supply="vin"）*/
    regulator-always-on;
    regulator-boot-on;
};

/* 时钟控制型固定 regulator */
vdd_clk: regulator-clk {
    compatible = "regulator-fixed-clock";
    regulator-name = "VDD_CLK";
    regulator-min-microvolt = <1800000>;
    regulator-max-microvolt = <1800000>;
    clocks = <&clk_controller 5>;
};

/* 电源域控制型固定 regulator */
vdd_domain: regulator-domain {
    compatible = "regulator-fixed-domain";
    regulator-name = "VDD_DOMAIN";
    regulator-min-microvolt = <1200000>;
    regulator-max-microvolt = <1200000>;
    required-opps = <&opp_1>;
};
```

### 9.3 consumer 侧 DT 引用

consumer 设备在 DT 中通过 `XXX-supply` 属性引用 regulator：

```dts
/* consumer 设备（如 WiFi 控制器）*/
wifi: wifi@1e100000 {
    compatible = "vendor,wifi-controller";
    reg = <0x1e100000 0x10000>;

    /* 引用所需的 regulator（名称为驱动中调用 regulator_get 时的 id）*/
    vdd-supply = <&ldo1>;          /* regulator_get(dev, "vdd") */
    vddio-supply = <&vdd_3v3>;     /* regulator_get(dev, "vddio") */
};
```

框架在 `of_regulator_dev_lookup()` 中查找 `"vdd-supply"` 属性对应的 regulator phandle，实现 consumer 与 regulator 的自动绑定。

### 9.4 PMIC 内部 regulator 的 DT 组织

PMIC 驱动通常将多路 regulator 集中在一个子节点中：

```dts
pmic@20 {
    compatible = "vendor,pmic-xyz";
    reg = <0x20>;

    regulators {
        compatible = "vendor,pmic-xyz-regulators";

        dcdc1: dcdc1 {
            regulator-name = "DCDC1";
            regulator-min-microvolt = <800000>;
            regulator-max-microvolt = <1800000>;
            regulator-always-on;
        };

        ldo1: ldo1 {
            regulator-name = "LDO1";
            regulator-min-microvolt = <1200000>;
            regulator-max-microvolt = <3300000>;
        };
    };
};
```

驱动通过 `of_regulator_match()` 批量解析 `regulators` 节点下的各 regulator 子节点。

---

## 10. 固定电压调节器：`fixed.c`

`drivers/regulator/fixed.c` 是最简洁的 regulator 驱动，适合不可调压的硬件，是学习 regulator 驱动开发的最佳范例。

### 10.1 内部数据结构

```c
/* fixed.c 第 36-43 行 */
struct fixed_voltage_data {
    struct regulator_desc desc;    // 内嵌 desc（驱动持有）
    struct regulator_dev *dev;     // 注册后获得的 rdev

    struct clk *enable_clock;      // 用于 regulator-fixed-clock 类型
    unsigned int enable_counter;   // 计数器（模拟使能状态）
    int performance_state;         // 用于 regulator-fixed-domain 类型
};
```

### 10.2 三种 ops 集合

`fixed.c` 根据硬件类型选择不同的 ops（第 207-220 行）：

```c
/* 纯固定电压，无控制（ops 为空表——框架接管所有逻辑）*/
static const struct regulator_ops fixed_voltage_ops = {
};

/* 时钟控制型：使能/禁用通过时钟来实现 */
static const struct regulator_ops fixed_voltage_clkenabled_ops = {
    .enable     = reg_clock_enable,   // clk_prepare_enable()
    .disable    = reg_clock_disable,  // clk_disable_unprepare()
    .is_enabled = reg_is_enabled,     // enable_counter > 0
};

/* 电源域控制型：通过 genpd 性能状态实现 */
static const struct regulator_ops fixed_voltage_domain_ops = {
    .enable     = reg_domain_enable,  // dev_pm_genpd_set_performance_state()
    .disable    = reg_domain_disable, // 设 performance_state 为 0
    .is_enabled = reg_is_enabled,
};
```

### 10.3 probe 流程

`reg_fixed_voltage_probe()`（`fixed.c` 第 222-348 行）：

```
1. 分配 fixed_voltage_data
2. 从 DT 解析 of_get_fixed_voltage_config()
   - 读取 constraints（min/max microvolt 必须相等）
   - 读取 startup-delay-us, off-on-delay-us
   - 检测 vin-supply 属性
3. 设置 desc:
   - .name = supply_name
   - .type = REGULATOR_VOLTAGE
   - .fixed_uV = config->microvolts
   - .n_voltages = 1（固定电压）
   - .supply_name = "vin"（若有 vin-supply）
   - .enable_time = startup_delay
4. 根据 drvtype 选择 ops（三种之一）
5. 获取使能 GPIO（gpiod_get_optional()）
6. 调用 devm_regulator_register() 注册
7. 注册可选的 under-voltage IRQ
```

### 10.4 DT 解析中的电压验证

`of_get_fixed_voltage_config()`（`fixed.c` 第 166-205 行）在解析时严格要求 min_uV == max_uV：

```c
if (init_data->constraints.min_uV == init_data->constraints.max_uV) {
    config->microvolts = init_data->constraints.min_uV;
} else {
    dev_err(dev, "Fixed regulator specified with variable voltages\n");
    return ERR_PTR(-EINVAL);
}
```

---

## 11. PMIC 与 MFD 多功能设备

### 11.1 PMIC 的内核模型

电源管理芯片（PMIC）通常包含多路 DCDC 转换器和 LDO，在 Linux 内核中通过 **MFD（Multi-Function Device）框架**建模：

```
PMIC 物理芯片
    |
    | I2C/SPI 总线
    v
+-------------------+
|   MFD 父设备       |  drivers/mfd/xxx-pmic.c
|  (注册 regmap,     |
|   管理 IRQ 域,     |
|   创建子设备)      |
+-------------------+
    |         |          |
    v         v          v
[regulator  [rtc      [charger
 子设备]    子设备]    子设备]
    |
    v
drivers/regulator/xxx-regulator.c
(循环注册每路 regulator)
```

### 11.2 PMIC regulator 驱动典型模式

```c
/* 伪代码，展示典型 PMIC regulator 驱动结构 */

/* 1. 静态描述符数组（每路 regulator 一个 desc）*/
static const struct regulator_desc pmic_regulators[] = {
    {
        .name        = "DCDC1",
        .id          = PMIC_DCDC1,
        .ops         = &pmic_ops,
        .type        = REGULATOR_VOLTAGE,
        .n_voltages  = 64,
        .linear_ranges = dcdc_ranges,
        .n_linear_ranges = ARRAY_SIZE(dcdc_ranges),
        .vsel_reg    = PMIC_DCDC1_VSEL,
        .vsel_mask   = 0x3F,
        .enable_reg  = PMIC_DCDC1_CTRL,
        .enable_mask = BIT(0),
        .supply_name = "vin1",          // 上游供电
        .of_match    = of_match_ptr("DCDC1"),
        .regulators_node = "regulators",
        .owner       = THIS_MODULE,
    },
    /* ... 其他 regulator ... */
};

/* 2. probe 时批量注册 */
static int pmic_regulator_probe(struct platform_device *pdev)
{
    struct pmic_data *pmic = dev_get_drvdata(pdev->dev.parent);
    struct regulator_config config = {};
    int i;

    config.dev    = &pdev->dev;
    config.regmap = pmic->regmap;  // 共用父设备的 regmap

    for (i = 0; i < ARRAY_SIZE(pmic_regulators); i++) {
        config.init_data = &pmic->init_data[i]; // 平台数据或从 DT 解析

        rdev = devm_regulator_register(&pdev->dev,
                                       &pmic_regulators[i], &config);
        if (IS_ERR(rdev))
            return PTR_ERR(rdev);
    }
    return 0;
}
```

### 11.3 regmap 在 regulator 驱动中的作用

大多数现代 PMIC 驱动不手动实现 `enable`/`set_voltage_sel` 等 ops，而是使用框架提供的 regmap 辅助函数，只需在 `regulator_desc` 中填写寄存器地址和位掩码：

| desc 字段 | 对应 regmap 辅助函数 |
|-----------|---------------------|
| `enable_reg` + `enable_mask` | `regulator_enable_regmap()` |
| `vsel_reg` + `vsel_mask` | `regulator_set_voltage_sel_regmap()` |
| `vsel_reg` + `vsel_mask` | `regulator_get_voltage_sel_regmap()` |
| `linear_ranges` | `regulator_map_voltage_linear_range()` |
| `linear_ranges` | `regulator_list_voltage_linear_range()` |
| `bypass_reg` + `bypass_mask` | `regulator_set_bypass_regmap()` |

---

## 12. 动态模式切换（DRMS）

### 12.1 DRMS 概述

Dynamic Regulator Mode Switching（DRMS）根据所有 consumer 的实时负载总和，自动选择效率最高的工作模式。

启用条件：`constraints->valid_ops_mask & REGULATOR_CHANGE_DRMS`

### 12.2 `drms_uA_update()` 实现

`core.c` 第 983-1076 行：

```c
static int drms_uA_update(struct regulator_dev *rdev)
{
    struct regulator *sibling;
    int current_uA = 0, output_uV, input_uV, err;
    unsigned int mode;

    // 检查是否允许 DRMS 操作
    if (!regulator_ops_is_valid(rdev, REGULATOR_CHANGE_DRMS))
        return 0;
    if (!rdev->desc->ops->get_optimum_mode && !rdev->desc->ops->set_load)
        return 0;

    // 计算所有已使能 consumer 的负载总和
    list_for_each_entry(sibling, &rdev->consumer_list, list) {
        if (sibling->enable_count)        // 只统计已使能的 consumer
            current_uA += sibling->uA_load;
    }
    current_uA += rdev->constraints->system_load; // 加上系统固有负载

    if (rdev->desc->ops->set_load) {
        // 新式接口：直接告知驱动总负载，由驱动自行决策模式
        err = rdev->desc->ops->set_load(rdev, current_uA);
    } else {
        // 旧式接口：框架查询最优模式后设置
        output_uV = regulator_get_voltage_rdev(rdev);
        input_uV  = rdev->supply ? regulator_get_voltage_rdev(rdev->supply->rdev)
                                 : rdev->constraints->input_uV;

        mode = rdev->desc->ops->get_optimum_mode(rdev, input_uV,
                                                  output_uV, current_uA);
        err = regulator_mode_constrain(rdev, &mode); // 验证模式在约束范围内
        if (!err)
            err = rdev->desc->ops->set_mode(rdev, mode);
    }
    return err;
}
```

### 12.3 DRMS 触发时机

- consumer 调用 `regulator_set_load(consumer, uA)` 设置自身负载
- consumer 调用 `regulator_enable()` 时（首次使能，`enable_count` 从 0 到 1）
- consumer 调用 `regulator_disable()` 时（最后禁用，`enable_count` 从 1 到 0）

---

## 13. `regulator_register` 注册流程

`regulator_register()`（`core.c` 第 5983-6263 行）是 regulator 驱动的入口：

```
regulator_register(dev, regulator_desc, cfg)
  |
  +-- 参数校验（name/ops 不能为 NULL，type 必须有效）
  |   WARN_ON 检查互斥的 ops（get_voltage 和 get_voltage_sel 不能同时实现）
  |
  +-- kzalloc(struct regulator_dev)
  |   device_initialize(&rdev->dev)
  |   rdev->dev.class = &regulator_class
  |
  +-- kmemdup(cfg)（复制 config，驱动可在 init_cb 中修改）
  |
  +-- regulator_of_get_init_data()
  |   从 DT 解析 init_data（可能覆盖平台传入的 init_data）
  |   同时解析 GPIO（ena_gpiod）
  |
  +-- ww_mutex_init(&rdev->mutex, &regulator_ww_class)
  |   rdev->desc = regulator_desc
  |   rdev->regmap = ...（优先 config->regmap，其次 dev_get_regmap）
  |   INIT_LIST_HEAD(&rdev->consumer_list)
  |   BLOCKING_INIT_NOTIFIER_HEAD(&rdev->notifier)
  |
  +-- 解析 supply_name（从 init_data 或 desc）
  |
  +-- 分配并复制 constraints（kmemdup init_data->constraints）
  |
  +-- regulator_desc->init_cb()（驱动自定义初始化）
  |
  +-- regulator_ena_gpio_request()（若有 GPIO 使能）
  |
  +-- set_machine_constraints()（应用约束，可能触发 -EPROBE_DEFER）
  |   若 EPROBE_DEFER：立即尝试 regulator_resolve_supply()
  |
  +-- regulator_init_coupling()（初始化耦合描述符）
  |
  +-- set_consumer_device_supply()（注册消费者映射到 regulator_map_list）
  |
  +-- device_add(&rdev->dev)（注册到 sysfs，路径 /sys/class/regulator/）
  |
  +-- regulator_resolve_supply()（尝试查找并绑定上游 regulator）
  |   若失败：device_add(&rdev->bdev)（注册 bus device，等待重试）
  |
  +-- rdev_init_debugfs()（创建 debugfs 目录）
  |
  +-- regulator_resolve_coupling()（解析耦合 regulator）
  |
  +-- return rdev
```

---

## 14. `regulator_get` 与 consumer 获取流程

consumer 驱动通过以下 API 获取 regulator 句柄（`consumer.h` 第 153-167 行）：

```c
struct regulator *regulator_get(struct device *dev, const char *id);
struct regulator *devm_regulator_get(struct device *dev, const char *id);
struct regulator *regulator_get_exclusive(struct device *dev, const char *id);
struct regulator *regulator_get_optional(struct device *dev, const char *id);

/* 便捷 API（获取并立即使能）*/
int devm_regulator_get_enable(struct device *dev, const char *id);
```

三种获取模式（`internal.h` 第 68-73 行）：

```c
enum regulator_get_type {
    NORMAL_GET,     // 普通获取，允许多个 consumer 共享
    EXCLUSIVE_GET,  // 独占获取，不允许其他 consumer 同时持有
    OPTIONAL_GET,   // 可选获取，找不到时返回 NULL 而非 ERR_PTR
    MAX_GET_TYPE
};
```

查找逻辑（简化）：

```
regulator_get(dev, "vdd")
  |
  +-- 查找 regulator_map_list（静态注册的供给映射）
  |   根据 (dev_name(dev), "vdd") 查找对应的 rdev
  |
  +-- 若支持 OF，调用 of_regulator_dev_lookup()
  |   在 DT 中查找 dev->of_node 的 "vdd-supply" 属性对应的 rdev
  |
  +-- 找到 rdev 后，create_regulator(rdev, dev, "vdd")
  |   分配 struct regulator
  |   链入 rdev->consumer_list
  |   在 sysfs 建立软链接
  |
  +-- return consumer handle（struct regulator *）
```

**Bulk API** 允许一次获取多个 regulator（`consumer.h` 第 201-221 行）：

```c
struct regulator_bulk_data consumers[] = {
    { .supply = "vdd" },
    { .supply = "vddio" },
};
ret = devm_regulator_bulk_get(dev, ARRAY_SIZE(consumers), consumers);
ret = regulator_bulk_enable(ARRAY_SIZE(consumers), consumers);
```

---

## 15. Regulator 与 PM QoS 的关系

### 15.1 概述

Regulator 框架与 Linux PM QoS（Power Management Quality of Service）子系统存在间接关联，主要体现在以下几个方面：

### 15.2 通过 DRMS 的隐式关联

当 consumer 调用 `regulator_set_load()` 指定负载需求时，实质上是在向框架传达一种"性能需求"，框架通过 DRMS 机制将需求转化为 regulator 工作模式的选择。这与 PM QoS 的"请求-仲裁"模式高度相似：

```
Consumer A: regulator_set_load(reg, 100000)  // 100mA 负载需求
Consumer B: regulator_set_load(reg, 50000)   // 50mA 负载需求
                    |
                    v
         drms_uA_update(): total = 150mA
                    |
                    v
         get_optimum_mode(rdev, input_uV, output_uV, 150000)
                    |
                    v
         set_mode(rdev, REGULATOR_MODE_NORMAL)  // 选择合适模式
```

### 15.3 电压域的 OPP（Operating Performance Points）

在 CPU 调频场景中，Regulator 与 PM QoS 通过 OPP 框架协同工作：

```
cpufreq 驱动
    |
    | target_freq 变更
    v
dev_pm_opp_set_opp()
    |
    +-- 查询对应 OPP 的电压需求（opp->supplies[].u_volt）
    |
    +-- regulator_set_voltage(cpu_reg, min_uV, max_uV)
    |
    +-- 实际调频
```

### 15.4 `system_critical` 与系统保护

当 `constraints->system_critical = 1` 时，regulator 失效会触发系统保护（`core.c` 第 5532-5556 行）：

```c
static void regulator_handle_critical(struct regulator_dev *rdev,
                                      unsigned long event)
{
    if (!rdev->constraints->system_critical)
        return;

    switch (event) {
    case REGULATOR_EVENT_UNDER_VOLTAGE:
        reason = "System critical regulator: voltage drop detected";
        break;
    case REGULATOR_EVENT_OVER_CURRENT:
        reason = "System critical regulator: over-current detected";
        break;
    case REGULATOR_EVENT_FAIL:
        reason = "System critical regulator: unknown error";
    }

    // 触发硬件保护关机，给出 uv_less_critical_window_ms 的安全窗口
    hw_protection_trigger(reason, rdev->constraints->uv_less_critical_window_ms);
}
```

### 15.5 与 genpd（通用电源域）的关联

`regulator-fixed-domain`（`fixed.c` 第 74-102 行）通过 `dev_pm_genpd_set_performance_state()` 将 regulator 使能直接映射到 PM 电源域的性能状态：

```c
static int reg_domain_enable(struct regulator_dev *rdev)
{
    struct fixed_voltage_data *priv = rdev_get_drvdata(rdev);
    struct device *dev = rdev->dev.parent;
    int ret;

    ret = dev_pm_genpd_set_performance_state(dev, priv->performance_state);
    if (ret) return ret;
    priv->enable_counter++;
    return ret;
}
```

### 15.6 suspend 状态的协同

`regulation_constraints` 中的 `state_mem`、`state_disk`、`state_standby`（`machine.h` 第 208-210 行）与 PM suspend 状态直接对应，在系统挂起路径中由 `regulator_suspend_prepare()` 触发配置：

```
PM suspend 路径
    |
    v
regulator_suspend_prepare(state)
    |
    +-- 遍历所有 rdev
    +-- regulator_get_suspend_state(rdev, state)
    +-- __suspend_set_state(rdev, rstate)
         +-- ops->set_suspend_enable() 或 set_suspend_disable()
         +-- ops->set_suspend_voltage()
         +-- ops->set_suspend_mode()
```

---

## 16. 错误检测与通知链

### 16.1 错误标志

`consumer.h` 第 100-109 行定义了错误标志位：

```c
#define REGULATOR_ERROR_UNDER_VOLTAGE       BIT(1)
#define REGULATOR_ERROR_OVER_CURRENT        BIT(2)
#define REGULATOR_ERROR_REGULATION_OUT      BIT(3)  // 输出偏离调节范围
#define REGULATOR_ERROR_FAIL                BIT(4)  // 输出彻底失效
#define REGULATOR_ERROR_OVER_TEMP           BIT(5)

/* 警告级别（不一定损坏，但需要关注）*/
#define REGULATOR_ERROR_UNDER_VOLTAGE_WARN  BIT(6)
#define REGULATOR_ERROR_OVER_CURRENT_WARN   BIT(7)
#define REGULATOR_ERROR_OVER_VOLTAGE_WARN   BIT(8)
#define REGULATOR_ERROR_OVER_TEMP_WARN      BIT(9)
```

### 16.2 事件通知

consumer 可注册 notifier 监听 regulator 事件：

```c
int regulator_register_notifier(struct regulator *regulator,
                                 struct notifier_block *nb);
```

主要事件类型（来自 `include/linux/regulator/driver.h` 和 trace 头文件）：
- `REGULATOR_EVENT_UNDER_VOLTAGE`：欠压
- `REGULATOR_EVENT_OVER_CURRENT`：过流
- `REGULATOR_EVENT_REGULATION_OUT`：调节失效
- `REGULATOR_EVENT_FAIL`：完全失效
- `REGULATOR_EVENT_OVER_TEMP`：过温
- `REGULATOR_EVENT_ENABLE`：被使能
- `REGULATOR_EVENT_DISABLE`：被禁用
- `REGULATOR_EVENT_VOLTAGE_CHANGE`：电压变更
- `REGULATOR_EVENT_PRE_DISABLE`：即将禁用（可阻止）
- `REGULATOR_EVENT_FORCE_DISABLE`：强制禁用

### 16.3 IRQ-based 错误处理

`driver.h` 第 512-580 行定义的 `struct regulator_irq_desc` 提供了基于中断的错误处理框架，支持：
- `map_event`：将中断状态映射到具体的 regulator 错误事件
- `renable`：错误消除后重新使能 IRQ
- `die`：严重错误时的最终保护回调（失败则触发系统关机）
- `fatal_cnt`：连续失败阈值，超过后触发 `die()` 或系统关机

---

## 17. sysfs 与 debugfs 接口

### 17.1 sysfs 接口

每个 regulator 在 `/sys/class/regulator/regulator.N/` 下提供以下只读属性（`core.c` 第 5606-5641 行的 `regulator_dev_attrs` 数组）：

| sysfs 属性 | 对应字段/ops | 说明 |
|-----------|-------------|------|
| `name` | `rdev_get_name()` | regulator 名称 |
| `num_users` | `rdev->use_count` | 当前使能 consumer 数量 |
| `type` | `rdev->desc->type` | "voltage" 或 "current" |
| `microvolts` | `ops->get_voltage()` | 当前输出电压（uV） |
| `microamps` | `ops->get_current_limit()` | 当前电流限制（uA） |
| `opmode` | `ops->get_mode()` | 当前工作模式 |
| `state` | `ops->is_enabled()` | "enabled" 或 "disabled" |
| `status` | `ops->get_status()` | 详细状态（fast/normal/idle/standby/bypass/error/off/undefined） |
| `bypass` | `ops->get_bypass()` | bypass 模式状态 |
| `min_microvolts` | `constraints->min_uV` | 约束最小电压 |
| `max_microvolts` | `constraints->max_uV` | 约束最大电压 |
| `requested_microamps` | 遍历 consumer_list | 所有已使能 consumer 的负载总和 |
| `suspend_mem_microvolts` | `constraints->state_mem.uV` | 内存挂起状态电压 |
| `suspend_disk_microvolts` | `constraints->state_disk.uV` | 磁盘挂起状态电压 |
| `under_voltage` | `ops->get_error_flags()` | 欠压状态 |
| `over_current` | `ops->get_error_flags()` | 过流状态 |
| `power_budget_milliwatt` | `constraints->pw_budget_mW` | 功率预算（mW） |
| `power_requested_milliwatt` | `rdev->pw_requested_mW` | 已请求功率 |

属性的可见性由 `regulator_attr_is_visible()` 动态控制（`core.c` 第 5648-5727 行）——只有驱动实现了对应 ops 的属性才会出现。

### 17.2 debugfs 接口

debugfs 根目录在模块初始化时创建（`core.c` 第 49 行）：

```c
static struct dentry *debugfs_root;  // 通常为 /sys/kernel/debug/regulator/
```

每个 rdev 在注册时通过 `rdev_init_debugfs()` 创建子目录（`core.c` 第 5749-5772 行）：

```c
static void rdev_init_debugfs(struct regulator_dev *rdev)
{
    const char *rname = rdev_get_name(rdev);

    // 避免目录名重复：若与父设备名相同，加上父设备名前缀
    if (parent && rname == rdev->desc->name)
        snprintf(name, sizeof(name), "%s-%s", dev_name(parent), rname);

    rdev->debugfs = debugfs_create_dir(rname, debugfs_root);

    debugfs_create_u32("use_count", 0444, rdev->debugfs, &rdev->use_count);
    debugfs_create_u32("open_count", 0444, rdev->debugfs, &rdev->open_count);
    debugfs_create_u32("bypass_count", 0444, rdev->debugfs, &rdev->bypass_count);
}
```

**debugfs 路径结构**：

```
/sys/kernel/debug/regulator/
├── regulator_summary          # 所有 regulator 的汇总视图
├── DCDC1/
│   ├── use_count              # 全局使能计数
│   ├── open_count             # get() 计数
│   └── bypass_count           # bypass 模式使用计数
├── LDO1/
│   ├── use_count
│   ├── open_count
│   └── bypass_count
└── ...
```

**regulator_summary** 文件（核心运行时视图）展示整个 regulator 树的层级结构、各路电压/电流/模式和 consumer 信息，是调试电源问题的首要工具。

### 17.3 tracepoint

`core.c` 第 31-32 行启用了 tracepoint 支持：

```c
#define CREATE_TRACE_POINTS
#include <trace/events/regulator.h>
```

关键 tracepoint：
- `trace_regulator_enable(name)` / `trace_regulator_enable_complete(name)`
- `trace_regulator_disable(name)` / `trace_regulator_disable_complete(name)`
- `trace_regulator_set_voltage(name, min_uV, max_uV)`
- `trace_regulator_set_voltage_complete(name, best_val)`
- `trace_regulator_enable_delay(name)`

可用 `ftrace` 动态开启：

```bash
echo 1 > /sys/kernel/debug/tracing/events/regulator/enable/

# 查看 regulator_summary
cat /sys/kernel/debug/regulator/regulator_summary
```

---

## 18. 锁机制：wound-wait mutex

### 18.1 问题背景

regulator 树的级联结构（child → parent）天然存在需要同时锁定多个 rdev 的场景：
- 设置 child 电压时需要锁定 parent（检查供电能力）
- 耦合 regulator（coupled regulators）需要同时锁定多个 peer rdev

朴素的嵌套锁方案容易导致死锁（ABBA 死锁）。

### 18.2 wound-wait 算法

Linux 内核使用 **wound-wait（WW）互斥锁**（`include/linux/ww_mutex.h`）解决此问题。

基本思想：
- 所有 WW 互斥锁属于同一个 WW class（`regulator_ww_class`，`core.c` 第 38 行）
- 每次加锁操作关联一个 `ww_acquire_ctx`（acquire context），ctx 有时间戳
- 若锁持有者遇到竞争（`-EDEADLK`），则将 "较年轻" 的任务 wound（强制使其回退重试）
- 被 wound 的任务放弃已持有的锁，等待"较老"的锁持有者完成后重试

### 18.3 框架中的 WW 锁使用

```c
/* core.c 第 38-39 行 */
static DEFINE_WW_CLASS(regulator_ww_class);
static DEFINE_MUTEX(regulator_nesting_mutex);

/* 嵌套加锁（同一任务可多次加锁）*/
static inline int regulator_lock_nested(struct regulator_dev *rdev,
                                        struct ww_acquire_ctx *ww_ctx)
{
    /* 若当前任务已持有该锁，则仅增加 ref_cnt（不会重新加锁）*/
    if (!ww_mutex_trylock(&rdev->mutex, ww_ctx)) {
        if (rdev->mutex_owner == current)
            rdev->ref_cnt++;    // 重入：不实际加锁
        else
            lock = true;        // 需要等待
    }
    ...
}

/* 操作前锁定整个依赖链 */
static void regulator_lock_dependent(struct regulator_dev *rdev,
                                     struct ww_acquire_ctx *ww_ctx)
{
    ww_acquire_init(ww_ctx, &regulator_ww_class);
    do {
        err = regulator_lock_recursive(rdev, &new_contended_rdev,
                                       &old_contended_rdev, ww_ctx);
        // 若遇到 EDEADLK，slow-lock 竞争者后重试
    } while (err == -EDEADLK);
    ww_acquire_done(ww_ctx);
}
```

`regulator_enable()` 的调用序列（`core.c` 第 3194-3205 行）：

```c
int regulator_enable(struct regulator *regulator)
{
    struct regulator_dev *rdev = regulator->rdev;
    struct ww_acquire_ctx ww_ctx;
    int ret;

    regulator_lock_dependent(rdev, &ww_ctx);   // 锁定 rdev 及其整个供电链
    ret = _regulator_enable(regulator);         // 实际使能操作
    regulator_unlock_dependent(rdev, &ww_ctx); // 解锁

    return ret;
}
```

---

## 19. 实际应用示例

### 19.1 consumer 驱动使用示例

```c
/* 典型的 consumer 驱动 probe */
static int my_device_probe(struct platform_device *pdev)
{
    struct my_device *dev;
    int ret;

    dev = devm_kzalloc(&pdev->dev, sizeof(*dev), GFP_KERNEL);
    if (!dev) return -ENOMEM;

    /* 1. 获取 regulator（DT 中需有 "vdd-supply" 属性）*/
    dev->vdd = devm_regulator_get(&pdev->dev, "vdd");
    if (IS_ERR(dev->vdd)) {
        ret = PTR_ERR(dev->vdd);
        if (ret != -EPROBE_DEFER)
            dev_err(&pdev->dev, "Failed to get vdd: %d\n", ret);
        return ret;
    }

    dev->vddio = devm_regulator_get(&pdev->dev, "vddio");
    if (IS_ERR(dev->vddio))
        return PTR_ERR(dev->vddio);

    /* 2. 设置负载需求（用于 DRMS）*/
    ret = regulator_set_load(dev->vdd, 100000); /* 100mA */
    if (ret < 0) return ret;

    /* 3. 设置所需电压范围 */
    ret = regulator_set_voltage(dev->vdd, 1200000, 1300000); /* 1.2~1.3V */
    if (ret < 0) return ret;

    /* 4. 使能（自动使能整个供电链）*/
    ret = regulator_enable(dev->vdd);
    if (ret < 0) return ret;

    ret = regulator_enable(dev->vddio);
    if (ret < 0) {
        regulator_disable(dev->vdd);
        return ret;
    }

    /* 5. 设备初始化 ... */

    return 0;
}

static int my_device_remove(struct platform_device *pdev)
{
    struct my_device *dev = platform_get_drvdata(pdev);

    /* devm_regulator_get 会自动 put，但 enable 需要手动 disable */
    regulator_disable(dev->vddio);
    regulator_disable(dev->vdd);
    return 0;
}
```

### 19.2 运行时电压调整（CPU DVFS 场景）

```c
/* cpufreq 驱动中的电压调整 */
static int set_target_freq(struct device *cpu_dev,
                            struct dev_pm_opp *opp)
{
    unsigned long volt = dev_pm_opp_get_voltage(opp);
    unsigned long freq = dev_pm_opp_get_freq(opp);
    int ret;

    /* 升频时：先升压，再升频 */
    if (freq > current_freq) {
        ret = regulator_set_voltage_tol(cpu_reg, volt, 10); /* 10% 容差 */
        if (ret) return ret;
    }

    ret = clk_set_rate(cpu_clk, freq);
    if (ret) return ret;

    /* 降频时：先降频，再降压 */
    if (freq < current_freq) {
        ret = regulator_set_voltage_tol(cpu_reg, volt, 10);
        if (ret) return ret;
    }

    current_freq = freq;
    return 0;
}
```

### 19.3 debugfs 调试操作

```bash
# 查看系统中所有 regulator 的状态树
cat /sys/kernel/debug/regulator/regulator_summary

# 查看某个 regulator 的当前电压（sysfs）
cat /sys/class/regulator/regulator.5/microvolts

# 查看使能 consumer 数量
cat /sys/class/regulator/regulator.5/num_users

# 查看工作模式
cat /sys/class/regulator/regulator.5/opmode

# 查看约束电压范围
cat /sys/class/regulator/regulator.5/min_microvolts
cat /sys/class/regulator/regulator.5/max_microvolts

# 使用 ftrace 跟踪 regulator 操作
echo 1 > /sys/kernel/debug/tracing/events/regulator/enable
echo 1 > /sys/kernel/debug/tracing/events/regulator/set_voltage/enable
echo 1 > /sys/kernel/debug/tracing/tracing_on
cat /sys/kernel/debug/tracing/trace_pipe
```

---

## 20. 总结

### 20.1 框架设计亮点

| 设计点 | 实现方式 | 源码位置 |
|--------|---------|---------|
| 两级引用计数 | `enable_count`（consumer 级）+ `use_count`（rdev 级） | `core.c` 3071-3113 |
| 供电链自动传播 | `_regulator_enable()` 递归使能上游 | `core.c` 3123-3127 |
| 无死锁的树锁 | wound-wait mutex（WW class） | `core.c` 161-275 |
| 动态模式切换 | DRMS：`drms_uA_update()` 汇聚所有 consumer 负载 | `core.c` 983-1076 |
| 约束强制执行 | `regulator_ops_is_valid()` 前置检查 | `core.c` 135-146 |
| DT 懒绑定 | 注册 `bdev`，父 regulator 出现后自动重试 | `core.c` 6216-6226 |
| 事件向下传播 | `regulator_event_forward_notifier` + workqueue | `core.c` 1727-1787 |
| 系统关键保护 | `system_critical` + `hw_protection_trigger()` | `core.c` 5532-5556 |

### 20.2 关键路径速查

```
使能: regulator_enable -> regulator_lock_dependent -> _regulator_enable
                       -> _regulator_do_enable -> ops->enable / GPIO
禁用: regulator_disable -> _regulator_disable
                        -> _regulator_do_disable -> ops->disable / GPIO
调压: regulator_set_voltage -> _regulator_do_set_voltage
                            -> map_voltage -> set_voltage_sel
                            -> fsleep(stabilize)
模式: regulator_set_load -> drms_uA_update -> get_optimum_mode -> set_mode
注册: regulator_register -> set_machine_constraints -> device_add
                         -> rdev_init_debugfs
获取: regulator_get -> of_regulator_dev_lookup -> create_regulator
```

### 20.3 主要源码文件索引

| 文件 | 行数（约） | 主要内容 |
|------|-----------|---------|
| `drivers/regulator/core.c` | ~6300 | 框架核心：注册/使能/调压/DRMS/sysfs/debugfs |
| `include/linux/regulator/driver.h` | ~600 | `regulator_desc`、`regulator_ops`、`regulator_config` |
| `include/linux/regulator/consumer.h` | ~400 | consumer API、工作模式定义、错误标志 |
| `include/linux/regulator/machine.h` | ~310 | `regulation_constraints`、`regulator_init_data` |
| `drivers/regulator/internal.h` | ~139 | `struct regulator`（consumer handle）的内部定义 |
| `drivers/regulator/fixed.c` | ~400 | 固定电压 regulator 驱动（三种变体） |
| `drivers/regulator/of_regulator.c` | ~500 | DT binding 解析 |
| `include/linux/regulator/of_regulator.h` | ~47 | DT 解析辅助 API |

---

*由 Claude Code 分析生成*

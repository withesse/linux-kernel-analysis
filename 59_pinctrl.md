# Linux 内核 Pin Control 子系统深度分析

> 基于 Linux kernel 源码（commit 8a30aeb0d）分析
> 主要分析文件：`drivers/pinctrl/core.c`、`include/linux/pinctrl/`、`drivers/pinctrl/bcm/pinctrl-bcm2835.c`

---

## 目录

1. [子系统概述与设计背景](#1-子系统概述与设计背景)
2. [整体架构图](#2-整体架构图)
3. [核心数据结构](#3-核心数据结构)
4. [三级抽象：Pin、Pin Group、Function](#4-三级抽象pinpin-groupfunction)
5. [pinctrl_state 与状态管理](#5-pinctrl_state-与状态管理)
6. [Pinmux：引脚复用机制](#6-pinmux引脚复用机制)
7. [Pinconf：引脚配置机制](#7-pinconf引脚配置机制)
8. [设备树 binding 与 DT 解析](#8-设备树-binding-与-dt-解析)
9. [GPIO 与 pinctrl 的整合](#9-gpio-与-pinctrl-的整合)
10. [典型实现：pinctrl-bcm2835（树莓派）](#10-典型实现pinctrl-bcm2835树莓派)
11. [驱动注册流程](#11-驱动注册流程)
12. [Consumer API：设备驱动视角](#12-consumer-api设备驱动视角)
13. [debugfs 接口](#13-debugfs-接口)
14. [pinctrl-single：通用寄存器模型](#14-pinctrl-single通用寄存器模型)
15. [常见问题与调试技巧](#15-常见问题与调试技巧)
16. [总结](#16-总结)
17. [高通 TLMM 深度分析](#17-高通-tlmm-深度分析)
18. [联发科 pinctrl-paris 分析](#18-联发科-pinctrl-paris-分析)
19. [pinctrl_commit_state 完整源码走读](#19-pinctrl_commit_state-完整源码走读)
20. [pin_request 与互斥机制详解](#20-pin_request-与互斥机制详解)
21. [设备树解析完整流程](#21-设备树解析完整流程)
22. [设备核心与 pinctrl 的自动集成](#22-设备核心与-pinctrl-的自动集成)
23. [IOMUX 与 pinctrl 的关系](#23-iomux-与-pinctrl-的关系)
24. [通用 pinconf 参数深度解析](#24-通用-pinconf-参数深度解析)
25. [运行时引脚状态切换与电源管理](#25-运行时引脚状态切换与电源管理)
26. [pinctrl 子系统锁机制分析](#26-pinctrl-子系统锁机制分析)
27. [debugfs 深度调试实战](#27-debugfs-深度调试实战)
28. [pinctrl 与中断子系统的集成](#28-pinctrl-与中断子系统的集成)
29. [自定义 pinconf 参数扩展机制](#29-自定义-pinconf-参数扩展机制)
30. [完整源码文件索引与架构总结](#30-完整源码文件索引与架构总结)

---

## 1. 子系统概述与设计背景

### 1.1 为什么需要 pinctrl

现代 SoC（如树莓派 BCM2835、RK3399）的引脚（Pin）通常具有以下特性：

- **多路复用（Mux）**：同一个物理引脚可以配置为 GPIO、UART TX、SPI CLK、I2C SDA 等多种功能，一次只能选择其中一种。
- **电气特性配置**：每个引脚可以独立配置上拉/下拉电阻、驱动强度、开漏模式、施密特触发等。
- **状态感知**：系统在不同电源状态下（运行、空闲、休眠）需要将引脚切换到不同配置，例如休眠时将 UART 引脚拉低以减少功耗。

在 pinctrl 子系统出现之前，这些配置散落在各处：有的在 board 文件里硬编码，有的在各设备驱动中直接操作寄存器，导致代码冗余、难以维护、平台移植困难。

### 1.2 设计目标

pinctrl 子系统由 ST-Ericsson 的 Linus Walleij 设计，2011 年合入内核（见 `drivers/pinctrl/core.c` 第 3-11 行注释），主要目标：

1. 提供统一的引脚控制框架，将 SoC 特定代码封装在驱动层
2. 将 **引脚复用（pinmux）** 和 **引脚配置（pinconf）** 标准化
3. 与 GPIO 子系统无缝整合
4. 支持设备树（Device Tree）描述硬件配置
5. 支持电源管理状态切换

---

## 2. 整体架构图

```
+------------------------------------------------------------------+
|                    消费者层（Consumer Layer）                      |
|  设备驱动（uart_driver, spi_driver, i2c_driver, ...）             |
|  调用 pinctrl_get() / pinctrl_select_state() 等 Consumer API     |
+------------------------------------------------------------------+
         |                              |
         | pinctrl_get(dev)             | pinctrl_select_state(p, s)
         v                              v
+------------------------------------------------------------------+
|                   pinctrl 核心层（Core Layer）                     |
|                  drivers/pinctrl/core.c                           |
|                                                                   |
|  +--------------------+    +----------------------------------+   |
|  | struct pinctrl     |    | 全局链表：pinctrl_list            |   |
|  | (per-device handle)|    | 全局链表：pinctrldev_list         |   |
|  | .states            |    | 全局链表：pinctrl_maps            |   |
|  | .state (current)   |    +----------------------------------+   |
|  +--------------------+                                          |
|           |                                                       |
|  +--------------------+    +----------------------------------+   |
|  | struct pinctrl_    |    | struct pinctrl_maps              |   |
|  | state              |    | (mapping table chunks)           |   |
|  | .name ("default")  |    +----------------------------------+   |
|  | .settings (list)   |                                          |
|  +--------------------+                                          |
+------------------------------------------------------------------+
         |
         | ops 调用（通过 pinctrl_desc）
         v
+------------------------------------------------------------------+
|                  引脚控制器驱动层（Controller Driver）              |
|                                                                   |
|  +--------------------+  +--------------+  +------------------+  |
|  | struct pinctrl_dev |  | pinctrl_ops  |  | pinmux_ops       |  |
|  | .desc              |  | (group 管理) |  | (mux 操作)       |  |
|  | .pin_desc_tree     |  +--------------+  +------------------+  |
|  | .pin_group_tree    |                                          |
|  | .pin_function_tree |  +--------------+                        |
|  | .gpio_ranges       |  | pinconf_ops  |                        |
|  +--------------------+  | (pin 配置)   |                        |
|                           +--------------+                        |
|  具体实现：pinctrl-bcm2835.c / pinctrl-single.c / pinctrl-rk.c   |
+------------------------------------------------------------------+
         |
         | GPIO 范围映射
         v
+------------------------------------------------------------------+
|                      GPIO 子系统                                   |
|  struct gpio_chip / struct gpio_device                            |
|  gpiochip_add_pin_range() 连接 pinctrl 与 gpio 命名空间          |
+------------------------------------------------------------------+
         |
         v
+------------------------------------------------------------------+
|                   物理硬件（SoC Pins）                              |
|  GPIO 寄存器 / 功能选择寄存器 / Pull-up/down 寄存器              |
+------------------------------------------------------------------+
```

### 2.1 数据流示意

```
设备树 DT                  驱动探测                   运行时
─────────                  ─────────                   ───────
pinctrl-0 = <&ref>  →  pinctrl_dt_to_map()  →  create_pinctrl()
pinctrl-names = "default"   dt_to_map_one_config()     add_setting()
                             ops->dt_node_to_map()      find_state()
                                  |                          |
                                  v                          v
                            pinctrl_map[]            pinctrl_state
                            (mapping table)          pinctrl_setting
```

---

## 3. 核心数据结构

### 3.1 struct pinctrl_dev — 引脚控制器设备

定义于 `drivers/pinctrl/core.h`（第 52-75 行）：

```c
struct pinctrl_dev {
    struct list_head node;           // 链入全局 pinctrldev_list
    const struct pinctrl_desc *desc; // 控制器描述符（ops 入口）
    struct radix_tree_root pin_desc_tree;  // pin 编号 -> pin_desc 的 radix tree
#ifdef CONFIG_GENERIC_PINCTRL_GROUPS
    struct radix_tree_root pin_group_tree; // group 编号 -> group_desc
    unsigned int num_groups;
#endif
#ifdef CONFIG_GENERIC_PINMUX_FUNCTIONS
    struct radix_tree_root pin_function_tree; // func 编号 -> function_desc
    unsigned int num_functions;
#endif
    struct list_head gpio_ranges;    // 该控制器覆盖的 GPIO 范围列表
    struct device *dev;              // 对应的平台设备
    struct module *owner;
    void *driver_data;               // 驱动私有数据（通过 pinctrl_dev_get_drvdata()）
    struct pinctrl *p;               // 控制器自身的 pinctrl handle（用于 hog）
    struct pinctrl_state *hog_default; // hog 模式下的 default 状态
    struct pinctrl_state *hog_sleep;   // hog 模式下的 sleep 状态
    struct mutex mutex;              // 保护该设备的锁
#ifdef CONFIG_DEBUG_FS
    struct dentry *device_root;      // debugfs 根目录
#endif
};
```

**关键点**：
- `pin_desc_tree` 使用 radix tree 以 O(log n) 查找 pin，支持稀疏 pin 空间（pin number 可不连续）
- `hog_default/hog_sleep` 用于控制器自身 "hogging"（独占）引脚的电源管理

### 3.2 struct pinctrl_desc — 控制器描述符

定义于 `include/linux/pinctrl/pinctrl.h`（第 151-165 行）：

```c
struct pinctrl_desc {
    const char *name;                       // 控制器名称
    const struct pinctrl_pin_desc *pins;    // 所有 pin 的描述数组
    unsigned int npins;                     // pin 的总数量
    const struct pinctrl_ops *pctlops;      // 核心操作（group 管理）
    const struct pinmux_ops *pmxops;        // 复用操作（可选）
    const struct pinconf_ops *confops;      // 配置操作（可选）
    struct module *owner;
#ifdef CONFIG_GENERIC_PINCONF
    unsigned int num_custom_params;         // 驱动自定义参数数量
    const struct pinconf_generic_params *custom_params;
    const struct pin_config_item *custom_conf_items;
#endif
    bool link_consumers;  // 是否为 pinctrl 和消费者间创建 device_link
};
```

**设计哲学**：`pmxops` 和 `confops` 都是可选的，允许控制器只实现 pinconf 而不实现 pinmux（如某些只管电气配置的芯片）。

### 3.3 struct pinctrl_pin_desc — 单个 pin 描述

定义于 `include/linux/pinctrl/pinctrl.h`（第 57-61 行）：

```c
struct pinctrl_pin_desc {
    unsigned int number;  // 全局唯一 pin 编号
    const char *name;     // pin 名称（如 "gpio14"、"UART0_TX"）
    void *drv_data;       // 驱动自定义数据
};

// 便利宏
#define PINCTRL_PIN(a, b) { .number = a, .name = b }
```

### 3.4 struct pin_desc — pin 的运行时状态

定义于 `drivers/pinctrl/core.h`（第 169-182 行）：

```c
struct pin_desc {
    struct pinctrl_dev *pctldev;    // 所属控制器
    const char *name;
    bool dynamic_name;              // name 是否动态分配（形如 "PIN%u"）
    void *drv_data;
#ifdef CONFIG_PINMUX
    unsigned int mux_usecount;      // 被引用计数（支持同一 pin 被多次申请）
    const char *mux_owner;          // 持有 mux 的设备名
    const struct pinctrl_setting_mux *mux_setting; // 当前 mux 设置
    const char *gpio_owner;         // 持有 GPIO 的设备名
    struct mutex mux_lock;          // 保护 mux 状态的锁
#endif
};
```

**互斥机制**：`mux_owner` 和 `gpio_owner` 共同实现了 pinmux 与 GPIO 的互斥——当 pin 已被 mux 某个功能时，不允许再 request 为 GPIO（除非控制器设置 `strict = false`）。

### 3.5 struct pinctrl — 设备的 pinctrl 句柄

定义于 `drivers/pinctrl/core.h`（第 87-94 行）：

```c
struct pinctrl {
    struct list_head node;          // 链入全局 pinctrl_list
    struct device *dev;             // 持有此句柄的设备
    struct list_head states;        // 所有状态链表（pinctrl_state）
    struct pinctrl_state *state;    // 当前激活的状态
    struct list_head dt_maps;       // 来自 DT 解析的 mapping chunks
    struct kref users;              // 引用计数
};
```

### 3.6 struct pinctrl_state — 状态对象

定义于 `drivers/pinctrl/core.h`（第 102-106 行）：

```c
struct pinctrl_state {
    struct list_head node;      // 链入 pinctrl.states
    const char *name;           // 状态名称（如 "default"、"sleep"）
    struct list_head settings;  // 该状态包含的所有配置项
};
```

### 3.7 struct pinctrl_setting — 单个配置项

定义于 `drivers/pinctrl/core.h`（第 141-150 行）：

```c
struct pinctrl_setting {
    struct list_head node;
    enum pinctrl_map_type type;     // MUX_GROUP / CONFIGS_PIN / CONFIGS_GROUP
    struct pinctrl_dev *pctldev;    // 负责执行此配置的控制器
    const char *dev_name;
    union {
        struct pinctrl_setting_mux mux;         // group + func selector
        struct pinctrl_setting_configs configs; // pin/group + 配置数组
    } data;
};
```

### 3.8 数据结构完整关系图

```
struct device
    |
    +-- struct dev_pin_info *pins     [include/linux/pinctrl/devinfo.h:36]
           |
           +-- struct pinctrl *p
           |       |
           |       +-- struct list_head states
           |       |       |
           |       |       +-- struct pinctrl_state "default"
           |       |       |       |
           |       |       |       +-- struct list_head settings
           |       |       |               |
           |       |       |               +-- setting(MUX_GROUP)
           |       |       |               |       .pctldev -> pinctrl_dev
           |       |       |               |       .data.mux.group = 14
           |       |       |               |       .data.mux.func  = 4
           |       |       |               |
           |       |       |               +-- setting(CONFIGS_PIN)
           |       |       |                       .data.configs.configs[]
           |       |       |
           |       |       +-- struct pinctrl_state "sleep"
           |       |               ...
           |       +-- struct pinctrl_state *state  (当前激活)
           |
           +-- struct pinctrl_state *default_state
           +-- struct pinctrl_state *sleep_state
           +-- struct pinctrl_state *idle_state

struct pinctrl_dev  (全局 pinctrldev_list 中)
    |
    +-- struct radix_tree_root pin_desc_tree
    |       key: pin_number -> struct pin_desc
    |
    +-- struct radix_tree_root pin_group_tree
    |       key: selector -> struct group_desc
    |
    +-- struct list_head gpio_ranges
            |
            +-- struct pinctrl_gpio_range
                    .base    = GPIO编号起始
                    .pin_base= pin编号起始
                    .gc      -> struct gpio_chip
```

---

## 4. 三级抽象：Pin、Pin Group、Function

pinctrl 子系统采用三级抽象来描述硬件配置能力：

```
Level 1: Pin（单个物理引脚）
         pinctrl_pin_desc { .number = 14, .name = "gpio14" }

Level 2: Pin Group（引脚组）
         pingroup { .name = "uart0_grp", .pins = {14, 15}, .npins = 2 }
         一组同时操作的 pin，例如 UART 的 TX/RX 构成一组

Level 3: Function（功能）
         pinfunction { .name = "uart0", .groups = {"uart0_grp"}, .ngroups = 1 }
         一个功能可以对应多个 groups（同一功能可通过不同引脚组实现）
```

### 4.1 pingroup 结构

定义于 `include/linux/pinctrl/pinctrl.h`（第 36-40 行）：

```c
struct pingroup {
    const char *name;
    const unsigned int *pins;  // pin 编号数组
    size_t npins;
};

// 便利宏
#define PINCTRL_PINGROUP(_name, _pins, _npins) \
(struct pingroup) { .name = _name, .pins = _pins, .npins = _npins, }
```

### 4.2 pinfunction 结构

定义于 `include/linux/pinctrl/pinctrl.h`（第 216-221 行）：

```c
struct pinfunction {
    const char *name;
    const char * const *groups;   // 该 function 可用的 group 名称数组
    size_t ngroups;
    unsigned long flags;          // PINFUNCTION_FLAG_GPIO 等
};

#define PINCTRL_PINFUNCTION(_name, _groups, _ngroups) ...
// GPIO 专用宏
#define PINCTRL_GPIO_PINFUNCTION(_name, _groups, _ngroups) ... // flags = PINFUNCTION_FLAG_GPIO
```

### 4.3 抽象关系图

```
Function: "spi0"
   |
   +-- groups: ["spi0_grp_a", "spi0_grp_b"]  (可选多组引脚路径)
                    |                   |
         Group: "spi0_grp_a"    Group: "spi0_grp_b"
           pins: [10,11,12,13]    pins: [50,51,52,53]
               |
           Pin 10: "GPIO10/SPI0_CLK"
           Pin 11: "GPIO11/SPI0_MOSI"
           Pin 12: "GPIO12/SPI0_MISO"
           Pin 13: "GPIO13/SPI0_CS0"
```

**一个 pin 可以属于多个 group**（例如 GPIO10 既属于 "spi0_grp_a"，也可属于 "gpio10" group），但某一时刻只能被一个 function 使用。

### 4.4 通用 group 管理 API

`drivers/pinctrl/core.c`（第 547-679 行）提供了通用 group 管理接口，驱动可使用它们而不必自己实现 radix tree：

```c
// 获取 group 数量
int pinctrl_generic_get_group_count(struct pinctrl_dev *pctldev);   // 返回 pctldev->num_groups

// 添加 group（动态注册，驱动从 DT 解析后调用）
int pinctrl_generic_add_group(struct pinctrl_dev *pctldev, const char *name,
                               const unsigned int *pins, int num_pins, void *data);
// 内部将 group 插入 pctldev->pin_group_tree（radix tree，key = selector）

// 查找 group selector
int pinctrl_get_group_selector(struct pinctrl_dev *pctldev, const char *pin_group);
// 遍历 ops->get_group_name() 逐一对比（O(n)），返回 selector 整数
```

### 4.5 group_desc 与 function_desc 的通用实现

当驱动使用 `CONFIG_GENERIC_PINCTRL_GROUPS` 和 `CONFIG_GENERIC_PINMUX_FUNCTIONS` 时，`core.h` 定义了通用的 group 和 function 描述符：

```c
// drivers/pinctrl/core.h:205-208
struct group_desc {
    struct pingroup grp;   // 嵌入通用 pingroup
    void *data;            // 驱动自定义数据（如寄存器值）
};

// 使用便利宏定义 group
#define PINCTRL_GROUP_DESC(_name, _pins, _num_pins, _data) \
(struct group_desc) { \
    .grp = PINCTRL_PINGROUP(_name, _pins, _num_pins), \
    .data = _data, \
}
```

高通 MSM 驱动正是利用这套通用机制，在 `pinctrl-msm.h`（第 81 行）中将 `struct pingroup grp` 嵌入 `struct msm_pingroup`，再由 `msm_get_group_pins()` 返回 `grp.pins` 和 `grp.npins`。

---

## 5. pinctrl_state 与状态管理

### 5.1 标准状态定义

定义于 `include/linux/pinctrl/pinctrl-state.h`（第 33-36 行）：

```c
#define PINCTRL_STATE_DEFAULT "default"  // 正常运行状态
#define PINCTRL_STATE_INIT    "init"     // probe 前的初始状态
#define PINCTRL_STATE_IDLE    "idle"     // 空闲状态（runtime PM suspend）
#define PINCTRL_STATE_SLEEP   "sleep"    // 深度睡眠状态（system suspend）
```

### 5.2 状态的语义

```
系统上电
   |
   v
[init state]     <- 驱动 probe() 调用前，避免 probe 过程中引脚毛刺
   |
   | probe() 完成后，若仍在 init，自动切换
   v
[default state]  <- 设备正常工作时的引脚配置（UART TX/RX 使能等）
   |
   | pm_runtime_suspend() / pm_runtime_idle()
   v
[idle state]     <- 时钟可能已关闭，但系统未完全休眠（引脚可低功耗）
   |
   | system suspend / .suspend()
   v
[sleep state]    <- 系统最低功耗状态（引脚可能需要特定拉高/拉低）
   |
   | system resume / .resume()
   v
[default state]
```

### 5.3 pinctrl_select_state() 实现

`drivers/pinctrl/core.c`（第 1377-1383 行）：

```c
int pinctrl_select_state(struct pinctrl *p, struct pinctrl_state *state)
{
    if (p->state == state)
        return 0;               // 已在目标状态，直接返回
    return pinctrl_commit_state(p, state);
}
EXPORT_SYMBOL_GPL(pinctrl_select_state);
```

`pinctrl_commit_state()`（第 1279-1370 行）的执行逻辑：

```
pinctrl_commit_state(p, new_state)
  1. 释放旧状态的所有 MUX_GROUP 设置（pinctrl_cond_disable_mux_setting）
     - 遍历 old_state->settings，调用 pinmux_disable_setting()
     - 清除 pin_desc 的 mux_owner 和 mux_usecount
  2. p->state = NULL（临时置空，防止重入）
  3. 第一轮遍历 new_state->settings：应用 MUX_GROUP
     - 调用 pinmux_enable_setting() -> ops->set_mux()
     - 同时建立 device_link（若 pctldev->desc->link_consumers）
  4. 第二轮遍历 new_state->settings：应用 CONFIGS_PIN / CONFIGS_GROUP
     - 调用 pinconf_apply_setting() -> ops->pin_config_set() / pin_config_group_set()
  5. p->state = new_state（成功）
  6. 若任一步失败：回滚，尝试恢复 old_state
```

**注意**：pinmux 在 pinconf 之前应用，确保 mux 切换完成后再配置电气参数。

### 5.4 PM 辅助函数

`include/linux/pinctrl/consumer.h`（第 50-70 行）提供 PM 专用切换函数：

```c
int pinctrl_pm_select_default_state(struct device *dev);  // resume 时调用
int pinctrl_pm_select_sleep_state(struct device *dev);    // suspend 时调用
int pinctrl_pm_select_idle_state(struct device *dev);     // runtime suspend 时调用
int pinctrl_pm_select_init_state(struct device *dev);     // 罕见，re-probe 场景
```

内部均通过 `pinctrl_select_bound_state()` 实现，操作 `dev->pins->sleep_state` 等预绑定的状态指针。

### 5.5 init state 的特殊处理

`drivers/pinctrl/core.c`（第 1584-1605 行）的 `pinctrl_init_done()`：

```c
int pinctrl_init_done(struct device *dev)
{
    // probe() 完成后由设备核心调用
    // 如果当前仍在 init state，自动切换到 default state
    if (pins->p->state == pins->init_state)
        return pinctrl_select_state(pins->p, pins->default_state);
}
```

---

## 6. Pinmux：引脚复用机制

### 6.1 pinmux_ops 接口

定义于 `include/linux/pinctrl/pinmux.h`（第 69-93 行）：

```c
struct pinmux_ops {
    // 必须实现的接口：
    int (*get_functions_count)(struct pinctrl_dev *pctldev);
    const char *(*get_function_name)(struct pinctrl_dev *pctldev, unsigned int selector);
    int (*get_function_groups)(struct pinctrl_dev *pctldev, unsigned int selector,
                               const char * const **groups, unsigned int *num_groups);
    int (*set_mux)(struct pinctrl_dev *pctldev,
                   unsigned int func_selector, unsigned int group_selector);

    // 可选接口：
    int (*request)(struct pinctrl_dev *pctldev, unsigned int offset);
    int (*free)(struct pinctrl_dev *pctldev, unsigned int offset);
    bool (*function_is_gpio)(struct pinctrl_dev *pctldev, unsigned int selector);
    int (*gpio_request_enable)(struct pinctrl_dev *pctldev,
                               struct pinctrl_gpio_range *range, unsigned int offset);
    void (*gpio_disable_free)(struct pinctrl_dev *pctldev,
                              struct pinctrl_gpio_range *range, unsigned int offset);
    int (*gpio_set_direction)(struct pinctrl_dev *pctldev,
                              struct pinctrl_gpio_range *range,
                              unsigned int offset, bool input);
    bool strict;  // 是否严格禁止 GPIO 和 mux 同时使用同一 pin
};
```

### 6.2 pin_request()：引脚申请与互斥

`drivers/pinctrl/pinmux.c`（第 120-219 行），核心互斥逻辑：

```c
static int pin_request(struct pinctrl_dev *pctldev,
                       int pin, const char *owner,
                       struct pinctrl_gpio_range *gpio_range)
{
    struct pin_desc *desc = pin_desc_get(pctldev, pin);
    const struct pinmux_ops *ops = pctldev->desc->pmxops;

    scoped_guard(mutex, &desc->mux_lock) {
        // 检查 mux 冲突：若 pin 已被其他 mux owner 占用
        if ((!gpio_range || ops->strict) && !gpio_ok &&
            desc->mux_usecount && strcmp(desc->mux_owner, owner)) {
            // 返回错误：pin 已被 %s 占用
        }

        // 检查 GPIO 冲突：若 pin 已被 GPIO 占用
        if ((gpio_range || ops->strict) && !gpio_ok && desc->gpio_owner) {
            // 返回错误：pin 已被 GPIO %s 占用
        }

        // 登记 owner
        if (gpio_range) {
            desc->gpio_owner = owner;   // GPIO 模式
        } else {
            desc->mux_usecount++;       // mux 模式（支持同设备多次申请）
            desc->mux_owner = owner;
        }
    }

    // 调用驱动回调
    if (gpio_range && ops->gpio_request_enable)
        status = ops->gpio_request_enable(pctldev, gpio_range, pin);
    else if (ops->request)
        status = ops->request(pctldev, pin);
}
```

### 6.3 pinmux_enable_setting() 流程

从 `pinctrl_commit_state()` 到硬件寄存器的完整路径：

```
pinmux_enable_setting(setting)              [drivers/pinctrl/pinmux.c]
  └─ for each pin in group:
       pin_request(pctldev, pin, dev_name, NULL)
         └─ desc->mux_usecount++
         └─ ops->request(pctldev, pin)      [可选，驱动实现]
  └─ ops->set_mux(pctldev, func_selector, group_selector)
       └─ 驱动写入功能选择寄存器（如 BCM2835 的 GPFSEL）
```

### 6.4 function 与 GPIO 的互斥策略

pinmux 子系统提供两种互斥模式（`drivers/pinctrl/pinmux.c` 第 88-109 行）：

```
strict = false（默认，宽松模式）：
  - 同一个 pin 可以既被 mux 某 function，又被 GPIO 使用
  - 用于某些 SoC：GPIO 就是 function 之一，不需要严格区分
  - 由 function_is_gpio() 回调协助判断

strict = true（严格模式）：
  - 同一个 pin 不允许同时被 mux 和 GPIO 占用
  - 适用于 pin 有明确独立 GPIO 功能的控制器
  - pinmux_can_be_used_for_gpio() 在 strict 模式下会拒绝已被 mux 的 pin
```

---

## 7. Pinconf：引脚配置机制

### 7.1 pinconf_ops 接口

定义于 `include/linux/pinctrl/pinconf.h`（第 38-65 行）：

```c
struct pinconf_ops {
#ifdef CONFIG_GENERIC_PINCONF
    bool is_generic;  // 是否使用通用 pinconf 参数格式
#endif
    int (*pin_config_get)(struct pinctrl_dev *pctldev,
                          unsigned int pin, unsigned long *config);
    int (*pin_config_set)(struct pinctrl_dev *pctldev,
                          unsigned int pin,
                          unsigned long *configs, unsigned int num_configs);
    int (*pin_config_group_get)(struct pinctrl_dev *pctldev,
                                unsigned int selector, unsigned long *config);
    int (*pin_config_group_set)(struct pinctrl_dev *pctldev,
                                unsigned int selector,
                                unsigned long *configs, unsigned int num_configs);
    void (*pin_config_dbg_show)(...);
    void (*pin_config_group_dbg_show)(...);
    void (*pin_config_config_dbg_show)(...);
};
```

### 7.2 通用配置参数（pin_config_param）

定义于 `include/linux/pinctrl/pinconf-generic.h`（第 131-162 行），完整枚举：

```c
enum pin_config_param {
    PIN_CONFIG_BIAS_BUS_HOLD,         // 总线保持（弱锁存）
    PIN_CONFIG_BIAS_DISABLE,          // 禁用所有偏置
    PIN_CONFIG_BIAS_HIGH_IMPEDANCE,   // 高阻抗（三态）
    PIN_CONFIG_BIAS_PULL_DOWN,        // 下拉电阻（参数为阻值，单位 Ω）
    PIN_CONFIG_BIAS_PULL_PIN_DEFAULT, // 使用芯片默认上下拉
    PIN_CONFIG_BIAS_PULL_UP,          // 上拉电阻（参数为阻值，单位 Ω）
    PIN_CONFIG_DRIVE_OPEN_DRAIN,      // 开漏输出
    PIN_CONFIG_DRIVE_OPEN_SOURCE,     // 开源输出（开集电极上管）
    PIN_CONFIG_DRIVE_PUSH_PULL,       // 推挽输出（最常见）
    PIN_CONFIG_DRIVE_STRENGTH,        // 驱动强度（单位 mA）
    PIN_CONFIG_DRIVE_STRENGTH_UA,     // 驱动强度（单位 uA）
    PIN_CONFIG_INPUT_DEBOUNCE,        // 输入消抖时间（单位 usec）
    PIN_CONFIG_INPUT_ENABLE,          // 使能输入缓冲
    PIN_CONFIG_INPUT_SCHMITT,         // 施密特触发器（带滞回）
    PIN_CONFIG_INPUT_SCHMITT_ENABLE,  // 使能施密特触发
    PIN_CONFIG_INPUT_SCHMITT_UV,      // 施密特触发阈值（单位 uV）
    PIN_CONFIG_MODE_LOW_POWER,        // 低功耗模式
    PIN_CONFIG_MODE_PWM,              // PWM 模式
    PIN_CONFIG_LEVEL,                 // 输出电平（0 或 1）
    PIN_CONFIG_OUTPUT_ENABLE,         // 使能输出缓冲
    PIN_CONFIG_OUTPUT_IMPEDANCE_OHMS, // 输出阻抗（单位 Ω）
    PIN_CONFIG_PERSIST_STATE,         // 跨休眠保持状态
    PIN_CONFIG_POWER_SOURCE,          // 选择电源域
    PIN_CONFIG_SKEW_DELAY,            // 时钟偏斜延迟
    PIN_CONFIG_SKEW_DELAY_INPUT_PS,   // 输入偏斜（单位 ps）
    PIN_CONFIG_SKEW_DELAY_OUTPUT_PS,  // 输出偏斜（单位 ps）
    PIN_CONFIG_SLEEP_HARDWARE_STATE,  // 睡眠状态标志
    PIN_CONFIG_SLEW_RATE,             // 信号边沿速率
    PIN_CONFIG_END = 0x7F,            // 标准参数终止（驱动自定义从 0x80 开始）
    PIN_CONFIG_MAX = 0xFF,
};
```

### 7.3 配置参数的编码格式

`include/linux/pinctrl/pinconf-generic.h`（第 167-190 行）定义了 packed 格式：

```
unsigned long config = PIN_CONF_PACKED(param, argument)

Bit layout:
  bits [7:0]  = param  (enum pin_config_param，最大 0xFF)
  bits [31:8] = argument (24-bit 参数值，如电阻值、电流值等)

解码：
  param    = pinconf_to_config_param(config)   = config & 0xffUL
  argument = pinconf_to_config_argument(config) = (config >> 8) & 0xffffffUL
```

示例：配置上拉 50kΩ：
```c
unsigned long config = PIN_CONF_PACKED(PIN_CONFIG_BIAS_PULL_UP, 50000);
// = (50000 << 8) | PIN_CONFIG_BIAS_PULL_UP
```

### 7.4 通用 DT 参数解析

`pinconf_generic_dt_node_to_map()` 函数会自动将 DT 属性转换为 `pinctrl_map`，支持的标准 DT 属性包括：

| DT 属性 | 对应 pin_config_param |
|---------|----------------------|
| `bias-disable` | PIN_CONFIG_BIAS_DISABLE |
| `bias-pull-up` | PIN_CONFIG_BIAS_PULL_UP |
| `bias-pull-down` | PIN_CONFIG_BIAS_PULL_DOWN |
| `drive-open-drain` | PIN_CONFIG_DRIVE_OPEN_DRAIN |
| `drive-push-pull` | PIN_CONFIG_DRIVE_PUSH_PULL |
| `drive-strength = <mA>` | PIN_CONFIG_DRIVE_STRENGTH |
| `input-debounce = <us>` | PIN_CONFIG_INPUT_DEBOUNCE |
| `input-schmitt-enable` | PIN_CONFIG_INPUT_SCHMITT_ENABLE |
| `slew-rate = <val>` | PIN_CONFIG_SLEW_RATE |
| `output-high` | PIN_CONFIG_LEVEL (arg=1) |
| `output-low` | PIN_CONFIG_LEVEL (arg=0) |

---

## 8. 设备树 binding 与 DT 解析

### 8.1 Consumer 侧 DT 写法

任何使用 pinctrl 的设备节点都需要声明：

```dts
/* 设备节点（消费者） */
uart0: serial@fe001000 {
    compatible = "example,uart";
    reg = <0xfe001000 0x100>;

    pinctrl-names = "default", "sleep";   // 状态名称列表
    pinctrl-0 = <&uart0_pins_default>;    // default 状态 -> pin config node 的 phandle
    pinctrl-1 = <&uart0_pins_sleep>;      // sleep 状态
};
```

**规则**：
- `pinctrl-N` 中的 N 与 `pinctrl-names` 的第 N 个字符串对应
- 一个 `pinctrl-N` 可以包含多个 phandle（多个 pin config 节点共同组成该状态）
- 如果没有 `pinctrl-names`，状态名默认为 "0"、"1" 等数字字符串

### 8.2 Pin Controller 侧 DT 写法

```dts
/* Pin controller 节点（典型 BCM2835 风格） */
gpio: gpio@7e200000 {
    compatible = "brcm,bcm2835-gpio";
    reg = <0x7e200000 0xb4>;
    #gpio-cells = <2>;
    #interrupt-cells = <2>;

    /* gpio14 配置为 alt0（UART0 TX）+ 无上下拉 */
    uart0_pins: uart0 {
        brcm,pins = <14 15>;     // 引用 pin 编号
        brcm,function = <4>;     // alt0 = UART0（BCM2835 特有属性）
        brcm,pull = <0>;         // no pull
    };

    /* 现代 generic binding 写法 */
    i2c1_pins: i2c1 {
        pins = "gpio2", "gpio3";
        function = "alt0";
        bias-pull-up;
    };
};
```

### 8.3 DT 解析流程

`drivers/pinctrl/devicetree.c`（第 200-291 行）的 `pinctrl_dt_to_map()` 函数：

```
pinctrl_dt_to_map(p, pctldev)
  for state = 0, 1, 2, ... {
    propname = "pinctrl-0", "pinctrl-1", ...
    prop = of_find_property(np, propname, &size)
    if (!prop) break

    statename = of_property_read_string_index(np, "pinctrl-names", state)
    // 若无 pinctrl-names，statename = "0", "1", ...

    for each phandle in prop->value {
      np_config = of_find_node_by_phandle(phandle)

      // 向上查找父节点，直到找到注册过的 pinctrl_dev
      dt_to_map_one_config(p, pctldev, statename, np_config)
        pctldev = get_pinctrl_dev_from_of_node(np_pctldev)
        ops->dt_node_to_map(pctldev, np_config, &map, &num_maps)
        // 驱动解析 DT 节点，生成 pinctrl_map 数组
        dt_remember_or_free_map(p, statename, pctldev, map, num_maps)
        // 注册 mapping 并记录，最终加入 pinctrl_maps 全局链表
    }
  }
```

**关键**：`ops->dt_node_to_map()` 是驱动实现 DT 解析的核心钩子。BCM2835 驱动中对应 `bcm2835_pctl_dt_node_to_map()`（`drivers/pinctrl/bcm/pinctrl-bcm2835.c` 第 820 行），解析 `brcm,pins`、`brcm,function`、`brcm,pull` 属性，生成 `PIN_MAP_TYPE_MUX_GROUP` 和 `PIN_MAP_TYPE_CONFIGS_PIN` 类型的映射项。

### 8.4 pinctrl_map 结构

定义于 `include/linux/pinctrl/machine.h`（第 67-76 行）：

```c
struct pinctrl_map {
    const char *dev_name;       // 消费设备名（如 "fe001000.uart"）
    const char *name;           // 状态名（如 "default"）
    enum pinctrl_map_type type; // PIN_MAP_TYPE_MUX_GROUP / CONFIGS_PIN / CONFIGS_GROUP
    const char *ctrl_dev_name;  // 控制器设备名（如 "7e200000.gpio"）
    union {
        struct pinctrl_map_mux mux;         // { .group, .function }
        struct pinctrl_map_configs configs; // { .group_or_pin, .configs[], .num_configs }
    } data;
};
```

mapping type 枚举（`include/linux/pinctrl/machine.h` 第 18-24 行）：

```c
enum pinctrl_map_type {
    PIN_MAP_TYPE_INVALID,
    PIN_MAP_TYPE_DUMMY_STATE,   // 空状态（无需操作硬件，仅占位）
    PIN_MAP_TYPE_MUX_GROUP,     // 配置 group 的 function mux
    PIN_MAP_TYPE_CONFIGS_PIN,   // 配置单个 pin 的电气参数
    PIN_MAP_TYPE_CONFIGS_GROUP, // 配置整个 group 的电气参数
};
```

---

## 9. GPIO 与 pinctrl 的整合

### 9.1 整合的必要性

GPIO 和 pinctrl 是两个独立的子系统，但在硬件上通常共享同一套引脚：
- pinctrl 管理引脚的**功能选择**和**电气配置**
- GPIO 子系统管理引脚的**方向控制**和**电平读写**

两者需要协作，避免冲突（例如一个 pin 已被 UART 使用，不应再被配置为 GPIO）。

### 9.2 GPIO range：建立映射关系

`include/linux/pinctrl/pinctrl.h`（第 79-88 行）定义了 GPIO 范围：

```c
struct pinctrl_gpio_range {
    struct list_head node;
    const char *name;        // 描述名称
    unsigned int id;         // 范围 ID
    unsigned int base;       // GPIO 编号空间的起始值
    unsigned int pin_base;   // 对应的 pin 编号空间起始值（线性映射时使用）
    unsigned int npins;      // 范围内 pin 的数量
    unsigned int const *pins; // 非线性映射时的 pin 编号数组
    struct gpio_chip *gc;    // 对应的 GPIO chip
};
```

**两种映射模式**：

```
线性映射（pin_base + offset = GPIO base + offset）：
  GPIO 0  -> Pin 0
  GPIO 1  -> Pin 1
  ...

非线性映射（pins[] 数组）：
  GPIO 0  -> Pin 7
  GPIO 1  -> Pin 12
  GPIO 2  -> Pin 3
  （pins[] = {7, 12, 3, ...}）
```

### 9.3 gpiochip_add_pin_range()

GPIO 驱动调用此函数将 GPIO chip 的引脚范围注册到 pinctrl：

```c
// drivers/gpio/gpiolib.c
int gpiochip_add_pin_range(struct gpio_chip *gc, const char *pinctl_name,
                            unsigned int gpio_offset,
                            unsigned int pin_offset,
                            unsigned int npins)
```

BCM2835 中的使用（`drivers/pinctrl/bcm/pinctrl-bcm2835.c` 第 387-388 行）：

```c
return gpiochip_add_pin_range(gc, pinctrl_dev_get_devname(pctldev), 0, 0,
                              gc->ngpio);
// 将 GPIO 0..53 线性映射到 Pin 0..53
```

### 9.4 GPIO 请求流程

当用户调用 `gpio_request()` 时，pinctrl 会介入：

```
gpio_request(gpio_num)
  └─ gpiochip_generic_request(gc, offset)  [如果设置了]
       └─ pinctrl_gpio_request(gc, offset)  [core.c:800]
            └─ pinctrl_get_device_gpio_range(gc, offset, &pctldev, &range)
                 // 在所有 pinctrldev 中找匹配的 gpio_range
            └─ pin = gpio_to_pin(range, gc, offset)
                 // GPIO offset 转换为 pin 编号
            └─ pinmux_request_gpio(pctldev, range, pin, gpio)
                 // 调用 pin_request()，设置 desc->gpio_owner
```

### 9.5 GPIO 方向设置

```
gpio_direction_input(gpio_num)
  └─ pinctrl_gpio_direction_input(gc, offset)  [core.c:889]
       └─ pinctrl_gpio_direction(gc, offset, true)
            └─ pinmux_gpio_direction(pctldev, range, pin, input=true)
                 └─ ops->gpio_set_direction(pctldev, range, pin, true)
                      // 驱动写寄存器，如 BCM2835 设置 GPFSEL 为 GPIO_IN
```

### 9.6 GPIO 与 pinmux 互斥检查

`drivers/pinctrl/core.c`（第 763-789 行）的 `pinctrl_gpio_can_use_line()`：

```c
bool pinctrl_gpio_can_use_line(struct gpio_chip *gc, unsigned int offset)
{
    // 找到对应的 pinctrl_dev 和 range
    pin = gpio_to_pin(range, gc, offset);
    result = pinmux_can_be_used_for_gpio(pctldev, pin);
    // 若 strict 模式且 pin 已被 mux 占用，返回 false
}
```

---

## 10. 典型实现：pinctrl-bcm2835（树莓派）

BCM2835 是树莓派 1/Zero 使用的 SoC，BCM2711 是树莓派 4 的 SoC。

### 10.1 硬件特性

来源：`drivers/pinctrl/bcm/pinctrl-bcm2835.c`（第 42-73 行）：

```
BCM2835_NUM_GPIOS = 54  (GPIO 0~53)
BCM2711_NUM_GPIOS = 58  (GPIO 0~57)
BCM2835_NUM_BANKS = 2   (每 bank 32 个 GPIO 的 IRQ 分组)
BCM2835_NUM_IRQS  = 3   (IRQ0: GPIO0-27, IRQ1: GPIO28-45, IRQ2: GPIO46-57)

每个 GPIO 有 8 种功能（3 bit 编码）：
  BCM2835_FSEL_GPIO_IN  = 0 (输入)
  BCM2835_FSEL_GPIO_OUT = 1 (输出)
  BCM2835_FSEL_ALT0     = 4
  BCM2835_FSEL_ALT1     = 5
  BCM2835_FSEL_ALT2     = 6
  BCM2835_FSEL_ALT3     = 7
  BCM2835_FSEL_ALT4     = 3
  BCM2835_FSEL_ALT5     = 2
```

### 10.2 关键寄存器

```c
// drivers/pinctrl/bcm/pinctrl-bcm2835.c 第 47-73 行
#define GPFSEL0     0x00  // Function Select (10 pins per 32-bit reg, 3 bits/pin)
#define GPSET0      0x1c  // Pin Output Set
#define GPCLR0      0x28  // Pin Output Clear
#define GPLEV0      0x34  // Pin Level (read current state)
#define GPEDS0      0x40  // Pin Event Detect Status
#define GPREN0      0x4c  // Rising Edge Detect Enable
#define GPFEN0      0x58  // Falling Edge Detect Enable
#define GPPUD       0x94  // Pull-up/down Enable (BCM2835 old method)
#define GPPUDCLK0   0x98  // Pull-up/down Enable Clock
#define GP_GPIO_PUP_PDN_CNTRL_REG0 0xe4  // BCM2711 Pull select (2 bits/pin)

// 功能选择寄存器访问宏
#define FSEL_REG(p)   (GPFSEL0 + (((p) / 10) * 4))  // 每 10 个 pin 一个寄存器
#define FSEL_SHIFT(p) (((p) % 10) * 3)              // 每 pin 占 3 bit
```

### 10.3 驱动私有结构

`drivers/pinctrl/bcm/pinctrl-bcm2835.c`（第 79-96 行）：

```c
struct bcm2835_pinctrl {
    struct device *dev;
    void __iomem *base;          // 寄存器基地址
    int *wake_irq;               // wake-up IRQ 数组

    unsigned long enabled_irq_map[BCM2835_NUM_BANKS];  // 已使能 IRQ 的位图
    unsigned int irq_type[BCM2711_NUM_GPIOS];           // 每 pin 的 IRQ 类型

    struct pinctrl_dev *pctl_dev;       // pinctrl core 注册返回的句柄
    struct gpio_chip gpio_chip;         // 内嵌的 GPIO chip
    struct pinctrl_desc pctl_desc;      // 控制器描述符
    struct pinctrl_gpio_range gpio_range;  // GPIO 范围映射

    raw_spinlock_t irq_lock[BCM2835_NUM_BANKS]; // IRQ 快速路径锁
    spinlock_t fsel_lock;            // 保护 GPFSEL 寄存器的读-改-写
};
```

### 10.4 功能选择（set_mux）实现

`drivers/pinctrl/bcm/pinctrl-bcm2835.c`（第 278-327 行）：

```c
static inline void bcm2835_pinctrl_fsel_set(struct bcm2835_pinctrl *pc,
                                             unsigned pin, enum bcm2835_fsel fsel)
{
    u32 val;
    unsigned long flags;

    spin_lock_irqsave(&pc->fsel_lock, flags);
    val = bcm2835_gpio_rd(pc, FSEL_REG(pin));

    // BCM2835 要求：切换功能时必须先经过 GPIO_IN 中间态
    if (cur != BCM2835_FSEL_GPIO_IN && fsel != BCM2835_FSEL_GPIO_IN) {
        val &= ~(BCM2835_FSEL_MASK << FSEL_SHIFT(pin));
        val |= BCM2835_FSEL_GPIO_IN << FSEL_SHIFT(pin);
        bcm2835_gpio_wr(pc, FSEL_REG(pin), val);
    }

    // 设置目标功能
    val &= ~(BCM2835_FSEL_MASK << FSEL_SHIFT(pin));
    val |= fsel << FSEL_SHIFT(pin);
    bcm2835_gpio_wr(pc, FSEL_REG(pin), val);
    spin_unlock_irqrestore(&pc->fsel_lock, flags);
}
```

### 10.5 BCM2835 上拉配置的两代实现

**BCM2835（老方法，需要时序操作）**：

```c
// drivers/pinctrl/bcm/pinctrl-bcm2835.c 第 1048-1058 行
static void bcm2835_pull_config_set(struct bcm2835_pinctrl *pc,
                                     unsigned int pin, unsigned int arg)
{
    bcm2835_gpio_wr(pc, GPPUD, arg & 3);    // 设置 PUD 类型
    udelay(1);                               // 等待 150 VPU 周期
    bcm2835_gpio_wr(pc, GPPUDCLK0 + (off * 4), BIT(bit)); // 时钟脉冲
    udelay(1);
    bcm2835_gpio_wr(pc, GPPUDCLK0 + (off * 4), 0);        // 清除时钟
}
```

**BCM2711（新方法，直接写寄存器）**：

```c
// drivers/pinctrl/bcm/pinctrl-bcm2835.c 第 1151-1164 行
static void bcm2711_pull_config_set(struct bcm2835_pinctrl *pc,
                                     unsigned int pin, unsigned int arg)
{
    u32 off = PUD_2711_REG_OFFSET(pin);     // 每 16 个 pin 一个寄存器
    u32 shifter = PUD_2711_REG_SHIFT(pin);  // 每 pin 占 2 bit

    value = bcm2835_gpio_rd(pc, GP_GPIO_PUP_PDN_CNTRL_REG0 + (off * 4));
    value &= ~(PUD_2711_MASK << shifter);
    value |= (arg << shifter);              // NONE=0, UP=1, DOWN=2
    bcm2835_gpio_wr(pc, GP_GPIO_PUP_PDN_CNTRL_REG0 + (off * 4), value);
}
```

### 10.6 BCM2835 ops 完整注册

`drivers/pinctrl/bcm/pinctrl-bcm2835.c`（第 923-1110 行）：

```c
// pinctrl_ops（group 管理）
static const struct pinctrl_ops bcm2835_pctl_ops = {
    .get_groups_count = bcm2835_pctl_get_groups_count,  // 返回 BCM2835_NUM_GPIOS=54
    .get_group_name   = bcm2835_pctl_get_group_name,    // 返回 "gpio0".."gpio53"
    .get_group_pins   = bcm2835_pctl_get_group_pins,    // 每 group 只有 1 个 pin
    .pin_dbg_show     = bcm2835_pctl_pin_dbg_show,
    .dt_node_to_map   = bcm2835_pctl_dt_node_to_map,   // 解析 brcm,pins/function/pull
    .dt_free_map      = bcm2835_pctl_dt_free_map,
};

// pinmux_ops（功能复用）
static const struct pinmux_ops bcm2835_pmx_ops = {
    .free                = bcm2835_pmx_free,            // 释放时恢复 GPIO_IN
    .get_functions_count = bcm2835_pmx_get_functions_count, // 8（GPIO_IN/OUT + alt0-5）
    .get_function_name   = bcm2835_pmx_get_function_name,
    .get_function_groups = bcm2835_pmx_get_function_groups, // 每个 func 可用所有 groups
    .set_mux             = bcm2835_pmx_set,             // 写 GPFSEL 寄存器
    .gpio_disable_free   = bcm2835_pmx_gpio_disable_free,
    .gpio_set_direction  = bcm2835_pmx_gpio_set_direction, // 写 FSEL=GPIO_IN/OUT
};

// pinconf_ops（电气配置）
static const struct pinconf_ops bcm2835_pinconf_ops = {
    .is_generic    = true,
    .pin_config_get = bcm2835_pinconf_get,  // 只支持 PIN_CONFIG_LEVEL
    .pin_config_set = bcm2835_pinconf_set,  // 支持 BIAS_PULL_UP/DOWN/DISABLE + LEVEL
};
```

### 10.7 BCM2835 的 DT 写法示例

```dts
/* arch/arm/boot/dts/bcm2835.dtsi */
gpio: gpio@7e200000 {
    compatible = "brcm,bcm2835-gpio";
    reg = <0x7e200000 0xb4>;
    interrupts = <2 17>, <2 19>, <2 18>;
    gpio-controller;
    #gpio-cells = <2>;
    interrupt-controller;
    #interrupt-cells = <2>;

    /* UART0 默认配置 */
    uart0_pins: uart0 {
        brcm,pins = <14 15>;        // GPIO14=TX, GPIO15=RX
        brcm,function = <4>;        // alt0 = UART0
        brcm,pull = <0 2>;          // TX: no pull, RX: pull-up
    };

    /* SPI0 配置 */
    spi0_pins: spi0 {
        brcm,pins = <9 10 11>;      // MISO, MOSI, CLK
        brcm,function = <4>;        // alt0 = SPI0
    };

    spi0_cs_pins: spi0-cs {
        brcm,pins = <8 7>;          // CE0, CE1
        brcm,function = <4>;
    };
};

/* 消费者节点 */
&uart0 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart0_pins>;
    status = "okay";
};
```

---

## 11. 驱动注册流程

### 11.1 推荐注册接口

`include/linux/pinctrl/pinctrl.h`（第 169-188 行）：

```c
// 推荐方式（两阶段注册）
int pinctrl_register_and_init(const struct pinctrl_desc *pctldesc,
                               struct device *dev, void *driver_data,
                               struct pinctrl_dev **pctldev);
int pinctrl_enable(struct pinctrl_dev *pctldev);

// resource managed 版本（自动注销）
int devm_pinctrl_register_and_init(struct device *dev,
                                    const struct pinctrl_desc *pctldesc,
                                    void *driver_data,
                                    struct pinctrl_dev **pctldev);
```

### 11.2 注册内部流程

`drivers/pinctrl/core.c`（第 2067-2199 行）`pinctrl_init_controller()` + `pinctrl_enable()`：

```
pinctrl_init_controller(pctldesc, dev, driver_data)
  1. 分配 struct pinctrl_dev（kzalloc）
  2. 初始化：
     - INIT_RADIX_TREE(&pctldev->pin_desc_tree)
     - INIT_RADIX_TREE(&pctldev->pin_group_tree)（CONFIG_GENERIC_PINCTRL_GROUPS）
     - INIT_RADIX_TREE(&pctldev->pin_function_tree)（CONFIG_GENERIC_PINMUX_FUNCTIONS）
     - INIT_LIST_HEAD(&pctldev->gpio_ranges)
  3. pinctrl_check_ops()：验证 pctlops 必须实现 get_groups_count + get_group_name
  4. pinmux_check_ops()：若有 pmxops，验证必须实现 4 个函数（get_functions_count 等）
  5. pinconf_check_ops()：若有 confops，验证合法性
  6. pinctrl_register_pins()：遍历 pctldesc->pins[]，逐一调用 pinctrl_register_one_pin()
     - 为每个 pin 创建 struct pin_desc
     - 插入 pctldev->pin_desc_tree（radix tree，key = pin number）

pinctrl_enable(pctldev)
  1. pinctrl_claim_hogs()：
     - create_pinctrl(pctldev->dev, pctldev)（若 dev 在 pinctrl_maps 中有 hog 映射）
     - 查找并激活 "default" hog 状态
     - 查找 "sleep" hog 状态（供后续 PM 使用）
  2. mutex_lock(&pinctrldev_list_mutex)
     list_add_tail(&pctldev->node, &pinctrldev_list)  // 加入全局列表，对外可见
  3. pinctrl_init_device_debugfs(pctldev)  // 创建 debugfs 目录
```

### 11.3 典型驱动 probe() 骨架

```c
static int my_pinctrl_probe(struct platform_device *pdev)
{
    struct my_pinctrl *pc;
    int ret;

    pc = devm_kzalloc(&pdev->dev, sizeof(*pc), GFP_KERNEL);
    // ... 初始化私有数据，ioremap 等 ...

    // 填充描述符
    pc->desc.name    = "my-pinctrl";
    pc->desc.pins    = my_pins;          // pinctrl_pin_desc 数组
    pc->desc.npins   = ARRAY_SIZE(my_pins);
    pc->desc.pctlops = &my_pctl_ops;    // pinctrl_ops
    pc->desc.pmxops  = &my_pmx_ops;     // pinmux_ops
    pc->desc.confops = &my_conf_ops;    // pinconf_ops
    pc->desc.owner   = THIS_MODULE;

    ret = devm_pinctrl_register_and_init(&pdev->dev, &pc->desc, pc, &pc->pctldev);
    if (ret)
        return ret;

    // 注册 GPIO chip（如果 pinctrl 和 GPIO 合并实现）
    ret = devm_gpiochip_add_data(&pdev->dev, &pc->gpio_chip, pc);
    if (ret)
        return ret;

    return pinctrl_enable(pc->pctldev);
}
```

---

## 12. Consumer API：设备驱动视角

### 12.1 完整 Consumer API

定义于 `include/linux/pinctrl/consumer.h`：

```c
// 获取/释放 pinctrl 句柄
struct pinctrl *pinctrl_get(struct device *dev);
void pinctrl_put(struct pinctrl *p);

// resource managed 版本（推荐）
struct pinctrl *devm_pinctrl_get(struct device *dev);
void devm_pinctrl_put(struct pinctrl *p);

// 查找状态
struct pinctrl_state *pinctrl_lookup_state(struct pinctrl *p, const char *name);

// 切换到指定状态
int pinctrl_select_state(struct pinctrl *p, struct pinctrl_state *s);

// 便利函数
int pinctrl_select_default_state(struct device *dev);

// PM 专用
int pinctrl_pm_select_default_state(struct device *dev);
int pinctrl_pm_select_sleep_state(struct device *dev);
int pinctrl_pm_select_idle_state(struct device *dev);

// 组合便利函数（获取+查找+激活）
static inline struct pinctrl *pinctrl_get_select(struct device *dev, const char *name);
static inline struct pinctrl *pinctrl_get_select_default(struct device *dev);
static inline struct pinctrl *devm_pinctrl_get_select(struct device *dev, const char *name);
static inline struct pinctrl *devm_pinctrl_get_select_default(struct device *dev);
```

### 12.2 典型设备驱动使用模式

**模式一：自动处理（推荐，设备核心已自动做）**

对于大多数设备，设备核心（`driver/base/pinctrl.c`）会在 probe 前自动调用 `pinctrl_get()` 和切换到 default 状态，驱动无需手动操作。

**模式二：驱动手动管理（需精细控制时）**

```c
static int my_driver_probe(struct platform_device *pdev)
{
    struct my_dev *d = ...;

    d->pinctrl = devm_pinctrl_get(&pdev->dev);
    if (IS_ERR(d->pinctrl))
        return PTR_ERR(d->pinctrl);

    d->pins_default = pinctrl_lookup_state(d->pinctrl, PINCTRL_STATE_DEFAULT);
    d->pins_sleep   = pinctrl_lookup_state(d->pinctrl, PINCTRL_STATE_SLEEP);

    // probe 期间先用 default
    return pinctrl_select_state(d->pinctrl, d->pins_default);
}

static int my_driver_suspend(struct device *dev)
{
    struct my_dev *d = dev_get_drvdata(dev);
    // 切换到 sleep 状态（低功耗引脚配置）
    return pinctrl_select_state(d->pinctrl, d->pins_sleep);
}

static int my_driver_resume(struct device *dev)
{
    struct my_dev *d = dev_get_drvdata(dev);
    return pinctrl_select_state(d->pinctrl, d->pins_default);
}
```

### 12.3 pinctrl_get() 的引用计数机制

`drivers/pinctrl/core.c`（第 1140-1161 行）：

```c
struct pinctrl *pinctrl_get(struct device *dev)
{
    // 先查找是否已有句柄
    p = find_pinctrl(dev);
    if (p) {
        kref_get(&p->users);  // 引用计数 +1
        return p;
    }
    return create_pinctrl(dev, NULL);  // 首次创建，触发 DT 解析
}

void pinctrl_put(struct pinctrl *p)
{
    kref_put(&p->users, pinctrl_release);  // 引用计数 -1，归零时释放
}
```

---

## 13. debugfs 接口

### 13.1 目录结构

`drivers/pinctrl/core.c`（第 1972-2031 行）在 `pinctrl_init_debugfs()` 和 `pinctrl_init_device_debugfs()` 中创建：

```
/sys/kernel/debug/pinctrl/
├── pinctrl-devices          # 所有注册的 pin controller（是否支持 pinmux/pinconf）
├── pinctrl-maps             # 全局 mapping table（设备->状态->控制器->group/pin 的映射）
├── pinctrl-handles          # 所有 pinctrl handle 及其当前状态
└── <controller-name>/       # 每个控制器的子目录（如 "7e200000.gpio"）
    ├── pins                 # 所有 pin 及其当前状态（mux owner、GPIO owner）
    ├── pingroups            # 所有 group 及其包含的 pins
    ├── gpio-ranges          # 注册的 GPIO 范围映射
    ├── pinmux-functions     # 所有可用功能（仅当 pmxops 存在）
    ├── pinmux-pins          # 每个 pin 的 mux 状态（仅当 pmxops 存在）
    └── pinconf-pins         # 每个 pin 的配置状态（仅当 confops 存在）
```

### 13.2 常用调试命令

```bash
# 查看所有 pin controller
cat /sys/kernel/debug/pinctrl/pinctrl-devices

# 查看全局 mapping table（了解哪个设备使用哪个 group/function）
cat /sys/kernel/debug/pinctrl/pinctrl-maps

# 查看当前所有 pinctrl 句柄的状态
cat /sys/kernel/debug/pinctrl/pinctrl-handles

# 查看某控制器所有 pin 的状态（owner、GPIO 信息）
cat /sys/kernel/debug/pinctrl/7e200000.gpio/pins

# 查看 group 配置
cat /sys/kernel/debug/pinctrl/7e200000.gpio/pingroups

# 查看每个 pin 的 mux 状态
cat /sys/kernel/debug/pinctrl/7e200000.gpio/pinmux-pins

# 查看 GPIO 范围
cat /sys/kernel/debug/pinctrl/7e200000.gpio/gpio-ranges
```

### 13.3 debugfs 输出示例解读

`pins` 文件输出（`core.c` 第 1690-1762 行）：

```
registered pins: 54
pin 0 (gpio0) 0:pinctrl-bcm2835
pin 14 (gpio14) 14:pinctrl-bcm2835 function uart0 in group gpio14
pin 15 (gpio15) 15:pinctrl-bcm2835 function uart0 in group gpio15
```

`pinmux-pins` 文件输出示例：

```
Pinmux settings per pin
Format: pin (name): mux_owner gpio_owner hog?
pin 14 (gpio14): fe201000.serial  (GPIO UNCLAIMED) function uart0 group gpio14
pin 15 (gpio15): fe201000.serial  (GPIO UNCLAIMED) function uart0 group gpio15
pin 2 (gpio2): (MUX UNCLAIMED) gpiochip0:2 gpio
```

---

## 14. pinctrl-single：通用寄存器模型

`pinctrl-single` 驱动（`drivers/pinctrl/pinctrl-single.c`）是一个极其通用的驱动，适用于"每个 pin 有一个或几个 bit 的寄存器"的 SoC。

### 14.1 核心思路

```
每个 pin 映射到内存中一段连续的寄存器空间：
  offset = pin_index * (register_width / BITS_PER_BYTE)

寄存器中某些 bit 用于功能选择（fmask/fshift），
某些 bit 用于 pin 配置（pull-up/down 等）。
```

### 14.2 关键结构

`drivers/pinctrl/pinctrl-single.c`（第 171-203 行）：

```c
struct pcs_device {
    void __iomem *base;   // 寄存器基地址
    unsigned size;        // 寄存器空间大小
    unsigned width;       // 每个寄存器的位宽（8/16/32）
    unsigned fmask;       // 功能选择的 bit mask（从寄存器提取功能值）
    unsigned fshift;      // 功能选择的 bit shift
    unsigned foff;        // 禁用功能的值（通常为 0）
    unsigned fmax;        // 功能值的最大数量
    bool bits_per_mux;    // 是否多个 pin 共享一个寄存器
    unsigned bits_per_pin; // 每个 pin 占用的 bit 数（bits_per_mux=true 时）
    struct pinctrl_desc desc;  // 内嵌描述符
    unsigned (*read)(void __iomem *reg);   // 寄存器读函数（8/16/32 bit）
    void (*write)(unsigned val, void __iomem *reg); // 寄存器写函数
    ...
};
```

### 14.3 pinctrl-single 的 DT binding

```dts
pinmux: pinmux@4a100000 {
    compatible = "pinctrl-single";
    reg = <0x4a100000 0x0196>;  // 寄存器基地址和大小

    #pinctrl-cells = <1>;       // 每个 pin 引用需要 1 个参数（寄存器值）
    pinctrl-single,register-width = <16>;  // 16-bit 寄存器
    pinctrl-single,function-mask = <0x7fff>; // 功能选择的 mask

    /* pin 配置节点 */
    uart0_pins: pinmux_uart0_pins {
        pinctrl-single,pins = <
            0x70 0x0118  /* uart0_rx: offset=0x70, value=0x0118 */
            0x72 0x0000  /* uart0_tx: offset=0x72, value=0x0000 */
        >;
    };
};
```

---

## 15. 常见问题与调试技巧

### 15.1 -EPROBE_DEFER 问题

Pin controller 通常比其消费设备先注册，但某些情况下消费设备先探测，会触发 `-EPROBE_DEFER`：

```c
// drivers/pinctrl/core.c 第 992-1009 行
if (!setting->pctldev) {
    kfree(setting);
    if (!strcmp(map->ctrl_dev_name, map->dev_name))
        return -ENODEV;  // hog 的控制器找不到自身（不应推迟）
    dev_info(p->dev, "unknown pinctrl device %s in map entry, deferring probe",
             map->ctrl_dev_name);
    return -EPROBE_DEFER;  // 控制器未就绪，推迟探测
}
```

**解决方法**：确保 pin controller 在 DT 中出现在消费者之前，或使用 `deferred_probe` 机制（内核自动处理）。

### 15.2 pin 已被占用错误

```
pinmux core: pin uart0_tx already requested by spi0; cannot claim for uart0
```

**原因**：同一个 pin 被两个设备同时申请，或前一个设备没有正确释放（`pinctrl_put()` 未调用）。

**调试**：`cat /sys/kernel/debug/pinctrl/<ctrl>/pinmux-pins` 查看当前 owner。

### 15.3 状态切换失败

```
failed to activate default pinctrl state
```

**常见原因**：
1. DT 中 `pinctrl-names` 和 `pinctrl-0` 数量不匹配
2. 引用的 pin config 节点不在 pin controller 子节点中
3. `dt_node_to_map()` 解析失败（属性名拼写错误）

### 15.4 hog 机制

当 `dev_name` 与 `ctrl_dev_name` 相同时，pin controller 会"hog"（独占）这些引脚——在注册完成后立即激活，不需要其他设备请求：

```c
// drivers/pinctrl/core.c 第 2147-2182 行
static int pinctrl_claim_hogs(struct pinctrl_dev *pctldev)
{
    pctldev->p = create_pinctrl(pctldev->dev, pctldev);
    // 找到 dev_name == ctrl_dev_name 的 mapping
    // 立即激活 "default" 状态
    pctldev->hog_default = pinctrl_lookup_state(pctldev->p, "default");
    pinctrl_select_state(pctldev->p, pctldev->hog_default);
    // 预查找 "sleep" 状态供 PM 使用
    pctldev->hog_sleep = pinctrl_lookup_state(pctldev->p, "sleep");
}
```

---

## 16. 总结

### 16.1 子系统层次关系回顾

```
Consumer（设备驱动）
  |-- pinctrl_get() / pinctrl_select_state()
  |
Core（drivers/pinctrl/core.c）
  |-- 状态管理（pinctrl_state、pinctrl_setting）
  |-- 映射表管理（pinctrl_maps）
  |-- DT 解析（devicetree.c）
  |-- GPIO 集成（gpio_ranges）
  |
Controller Driver（pinctrl-bcm2835.c 等）
  |-- pinctrl_ops（group 管理）
  |-- pinmux_ops（功能复用）
  |-- pinconf_ops（电气配置）
  |
Hardware（SoC Pin Registers）
```

### 16.2 关键设计决策

| 设计点 | 实现方式 | 优势 |
|--------|---------|------|
| pin 存储 | radix tree（`pin_desc_tree`） | 支持稀疏 pin 空间，O(log n) 查找 |
| 配置参数编码 | packed unsigned long（低8位param，高24位arg） | 单个寄存器大小即可传递param+value |
| 状态管理 | 链表（`states list`）+ 当前指针 | 灵活支持任意数量的状态 |
| GPIO 集成 | `gpio_ranges` 链表 + 转换函数 | 解耦 GPIO 和 pinctrl 命名空间 |
| DT 解析 | 驱动实现 `dt_node_to_map()` 钩子 | 各 SoC 可自定义 DT 格式 |
| 互斥保护 | 每 pin 独立 `mux_lock` | 细粒度锁，减少竞争 |

### 16.3 源码文件索引

| 文件 | 功能 |
|------|------|
| `drivers/pinctrl/core.c` | pinctrl 核心框架、状态管理、GPIO 集成、debugfs |
| `drivers/pinctrl/core.h` | 核心私有数据结构（`pinctrl_dev`、`pin_desc`、`pinctrl_state`等） |
| `drivers/pinctrl/pinmux.c` | pinmux 子系统（`pin_request`、`pinmux_enable_setting`等） |
| `drivers/pinctrl/pinconf.c` | pinconf 子系统（配置应用、debugfs 展示） |
| `drivers/pinctrl/devicetree.c` | DT 解析（`pinctrl_dt_to_map`、`dt_to_map_one_config`） |
| `drivers/pinctrl/pinctrl-single.c` | 通用寄存器模型驱动 |
| `drivers/pinctrl/bcm/pinctrl-bcm2835.c` | BCM2835/BCM2711 实现（树莓派） |
| `include/linux/pinctrl/pinctrl.h` | `pinctrl_desc`、`pinctrl_ops`、`pingroup`、`pinfunction` |
| `include/linux/pinctrl/pinmux.h` | `pinmux_ops` |
| `include/linux/pinctrl/pinconf.h` | `pinconf_ops` |
| `include/linux/pinctrl/pinconf-generic.h` | `pin_config_param` 枚举、packed 编码 |
| `include/linux/pinctrl/consumer.h` | Consumer API（`pinctrl_get`、`pinctrl_select_state`等） |
| `include/linux/pinctrl/machine.h` | `pinctrl_map`、`pinctrl_map_type` |
| `include/linux/pinctrl/pinctrl-state.h` | 标准状态名定义（`PINCTRL_STATE_DEFAULT`等） |

---

## 17. 高通 TLMM 深度分析

高通的 TLMM（Top Level Mode Multiplexer）是业界最复杂的 pinctrl 实现之一，被应用于 Snapdragon 系列 SoC（MSM8916、SDM845、SM8650 等）。其核心实现位于 `drivers/pinctrl/qcom/pinctrl-msm.c`，通过 SoC 特定的数据文件（如 `pinctrl-sdm845.c`、`pinctrl-sm8650.c`）描述 pin 布局。

### 17.1 TLMM 的设计特点

TLMM 的每一个 GPIO 都有一组独立的寄存器：

```
GPIO N 的寄存器布局（drivers/pinctrl/qcom/pinctrl-msm.h:80-120）：
  ctl_reg       控制寄存器：功能选择(mux)、驱动强度、上下拉、OE
  io_reg        IO 寄存器：输入位(IN)、输出位(OUT)
  intr_cfg_reg  中断配置：使能、极性、触发类型、RAW_STATUS_EN
  intr_status_reg 中断状态
  intr_target_reg 中断路由目标（KPSS / RPM / APCS）

ctl_reg 内部 bit 分配（以 SDM845 为例）：
  [30:28]  功能选择（3 bit，共支持 8 种 function）
  [22:20]  驱动强度（3 bit：2/4/6/8/10/12/14/16 mA）
  [8:7]    上下拉控制（2 bit：NO_PULL/PULL_DOWN/KEEPER/PULL_UP）
  [9]      开漏（OD）
  [1]      输出使能（OE）
```

### 17.2 msm_pingroup 结构

`drivers/pinctrl/qcom/pinctrl-msm.h`（第 80-120 行）是描述单个 GPIO 所有寄存器和 bit 位置的核心结构：

```c
struct msm_pingroup {
    struct pingroup grp;       // 嵌入通用 pingroup（含 name、pins[]、npins）

    unsigned *funcs;           // 该 GPIO 支持的 function 选择器数组
    unsigned nfuncs;           // function 数量（通常 8 或 16）

    // 寄存器偏移（相对于 tile 基地址）
    u32 ctl_reg;               // 控制寄存器偏移
    u32 io_reg;                // IO 寄存器偏移
    u32 intr_cfg_reg;          // 中断配置寄存器偏移
    u32 intr_status_reg;       // 中断状态寄存器偏移
    u32 intr_target_reg;       // 中断路由寄存器偏移

    unsigned int tile:2;       // 该 GPIO 属于哪个 tile（最多 4 个）

    // ctl_reg 内各字段的 bit 偏移
    unsigned mux_bit:5;        // 功能选择起始 bit
    unsigned pull_bit:5;       // 上下拉起始 bit
    unsigned drv_bit:5;        // 驱动强度起始 bit
    unsigned i2c_pull_bit:5;   // I2C 强上拉 bit（高通特有）
    unsigned od_bit:5;         // 开漏 bit
    unsigned oe_bit:5;         // 输出使能 bit

    // io_reg 内 bit 偏移
    unsigned in_bit:5;         // 输入值 bit
    unsigned out_bit:5;        // 输出值 bit

    // 中断相关 bit
    unsigned intr_enable_bit:5;
    unsigned intr_status_bit:5;
    unsigned intr_polarity_bit:5;
    unsigned intr_detection_bit:5;
    unsigned intr_detection_width:5; // 1=单边触发，2=双边触发
    ...
};
```

### 17.3 TLMM 的 Tile 机制

高通高端 SoC（如 SC8280XP）将 GPIO 分布在多个 tile 中，每个 tile 有独立的物理基地址：

```c
// drivers/pinctrl/qcom/pinctrl-msm.c:38-40
#define MAX_NR_GPIO 300
#define MAX_NR_TILES 4         // 最多 4 个 tile

struct msm_pinctrl {
    ...
    void __iomem *regs[MAX_NR_TILES];  // 每个 tile 的寄存器基地址
    u32 phys_base[MAX_NR_TILES];       // 物理地址（SCM 调用使用）
};
```

Tile 访问宏（`drivers/pinctrl/qcom/pinctrl-msm.c:85-95`）：

```c
#define MSM_ACCESSOR(name) \
static u32 msm_readl_##name(struct msm_pinctrl *pctrl, \
                            const struct msm_pingroup *g) \
{ \
    return readl(pctrl->regs[g->tile] + g->name##_reg); \
} \
static void msm_writel_##name(u32 val, struct msm_pinctrl *pctrl, \
                              const struct msm_pingroup *g) \
{ \
    writel(val, pctrl->regs[g->tile] + g->name##_reg); \
}

MSM_ACCESSOR(ctl)     // 生成 msm_readl_ctl / msm_writel_ctl
MSM_ACCESSOR(io)      // 生成 msm_readl_io  / msm_writel_io
MSM_ACCESSOR(intr_cfg)
MSM_ACCESSOR(intr_status)
MSM_ACCESSOR(intr_target)
```

### 17.4 TLMM 的 set_mux 实现

`drivers/pinctrl/qcom/pinctrl-msm.c`（第 154-247 行）展示了高通 TLMM 的 mux 设置逻辑，包含多个特殊处理：

```c
static int msm_pinmux_set_mux(struct pinctrl_dev *pctldev,
                              unsigned function, unsigned group)
{
    const struct msm_pingroup *g = &pctrl->soc->groups[group];

    // 1. 计算功能选择 mask（log2 计算所需 bit 数）
    mask = GENMASK(g->mux_bit + order_base_2(g->nfuncs) - 1, g->mux_bit);

    // 2. 处理已有 GPIO IRQ 的情况
    //    切换离 GPIO 时：disable_irq_nosync()，避免虚假触发
    //    切换回 GPIO 时：先清中断状态，再 enable_irq()

    // 3. 首次切换到 GPIO 功能时的特殊处理（防止输出毛刺）
    if (i == gpio_func && (val & BIT(g->oe_bit)) &&
        !test_and_set_bit(group, pctrl->ever_gpio)) {
        // 读取当前输入电平，同步到输出寄存器，再切换功能
        u32 io_val = msm_readl_io(pctrl, g);
        if (io_val & BIT(g->in_bit)) {
            if (!(io_val & BIT(g->out_bit)))
                msm_writel_io(io_val | BIT(g->out_bit), pctrl, g);
        }
    }

    // 4. eGPIO 支持（Embedded GPIO：GPIO 控制权可移交给 PMIC/外设）
    if (egpio_func && i == egpio_func) {
        if (val & BIT(g->egpio_present))
            val &= ~BIT(g->egpio_enable);
    } else {
        val &= ~mask;
        val |= i << g->mux_bit;
        if (egpio_func && val & BIT(g->egpio_present))
            val |= BIT(g->egpio_enable); // Claim ownership
    }

    msm_writel_ctl(val, pctrl, g);
}
```

### 17.5 高通 pinconf 的寄存器映射

`drivers/pinctrl/qcom/pinctrl-msm.c`（第 274-310 行）`msm_config_reg()` 将标准 `pin_config_param` 映射到寄存器 bit：

```
PIN_CONFIG_BIAS_PULL_UP/DOWN/DISABLE/BUS_HOLD
    -> ctl_reg[pull_bit : pull_bit+1]  (2 bit)
    值：NO_PULL=0, PULL_DOWN=1, KEEPER=2, PULL_UP=3
    特例：I2C 强上拉（2200 Ω）使用 i2c_pull_bit

PIN_CONFIG_DRIVE_STRENGTH
    -> ctl_reg[drv_bit : drv_bit+2]    (3 bit)
    转换：reg_val = (mA / 2) - 1，范围 2~16 mA
    msm_regval_to_drive(val) = (val + 1) * 2

PIN_CONFIG_DRIVE_OPEN_DRAIN
    -> ctl_reg[od_bit]                 (1 bit)

PIN_CONFIG_OUTPUT_ENABLE
    -> ctl_reg[oe_bit]                 (1 bit)

PIN_CONFIG_LEVEL (读)
    -> io_reg[in_bit]                  (输入电平，只读)
```

### 17.6 高通 TLMM 的 SoC 数据文件

每个 SoC 在独立的 C 文件中定义 `msm_pinctrl_soc_data`，包含：

```c
// drivers/pinctrl/qcom/pinctrl-sdm845.c 示例结构
static const struct msm_pingroup sdm845_groups[] = {
    // PINGROUP(id, l, f1, f2, f3, f4, f5, f6, f7, f8, f9)
    PINGROUP(0,  SOUTH, qup0, ibi_i3c, _, _, _, _, _, _, _),
    PINGROUP(1,  SOUTH, qup0, ibi_i3c, _, _, _, _, _, _, _),
    ...
    PINGROUP(150, NORTH, _, _, _, _, _, _, _, _, _),
};

static const struct msm_pinctrl_soc_data sdm845_pinctrl = {
    .pins     = sdm845_pins,
    .npins    = ARRAY_SIZE(sdm845_pins),
    .functions = sdm845_functions,
    .nfunctions = ARRAY_SIZE(sdm845_functions),
    .groups   = sdm845_groups,
    .ngroups  = ARRAY_SIZE(sdm845_groups),
    .ngpio    = 151,
    .wakeirq_map = sdm845_pdc_map,
    .nwakeirq_map = ARRAY_SIZE(sdm845_pdc_map),
};
```

`PINGROUP` 宏展开后生成完整的 `msm_pingroup`，其中包含该 GPIO 所有可选的 function 枚举值。

### 17.7 高通 SPMI GPIO（PMIC 侧引脚）

`drivers/pinctrl/qcom/pinctrl-spmi-gpio.c` 实现 PMIC（PM8941 等）的 GPIO/MPP 引脚控制，通过 SPMI 总线访问 PMIC 寄存器，与 TLMM 相互独立，各自有独立的 pinctrl_dev：

```
SoC 侧 TLMM                    PMIC 侧 SPMI GPIO
+------------------+           +------------------+
| msm_pinctrl      |  SPMI     | pmic_gpio_state  |
| GPIO 0..149      |<--------->| PMIC_GPIO 1..26  |
| ctl_reg (MMIO)   |           | spmi_reg (SPMI)  |
+------------------+           +------------------+
```

---

## 18. 联发科 pinctrl-paris 分析

联发科的 pinctrl-paris 驱动（`drivers/pinctrl/mediatek/pinctrl-paris.c`）用于 MT6765、MT8183、MT8195 等现代 MediaTek SoC，实现了丰富的厂商自定义 pinconf 参数。

### 18.1 自定义配置参数扩展

`drivers/pinctrl/mediatek/pinctrl-paris.c`（第 25-47 行）展示了如何在 `PIN_CONFIG_END` 之后定义厂商私有参数：

```c
/* Custom pinconf parameters (从 PIN_CONFIG_END+1 开始) */
#define MTK_PIN_CONFIG_TDSEL    (PIN_CONFIG_END + 1)  // 时序延迟选择
#define MTK_PIN_CONFIG_RDSEL    (PIN_CONFIG_END + 2)  // 读取延迟选择
#define MTK_PIN_CONFIG_PU_ADV   (PIN_CONFIG_END + 3)  // 高级上拉（精细阻值）
#define MTK_PIN_CONFIG_PD_ADV   (PIN_CONFIG_END + 4)  // 高级下拉
#define MTK_PIN_CONFIG_DRV_ADV  (PIN_CONFIG_END + 5)  // 高级驱动强度（uA 级别）

// DT binding 名称映射
static const struct pinconf_generic_params mtk_custom_bindings[] = {
    {"mediatek,tdsel",             MTK_PIN_CONFIG_TDSEL,  0},
    {"mediatek,rdsel",             MTK_PIN_CONFIG_RDSEL,  0},
    {"mediatek,pull-up-adv",       MTK_PIN_CONFIG_PU_ADV, 1},
    {"mediatek,pull-down-adv",     MTK_PIN_CONFIG_PD_ADV, 1},
    {"mediatek,drive-strength-adv",MTK_PIN_CONFIG_DRV_ADV,2},
};
```

### 18.2 联发科的驱动强度编码

MTK 的 `MTK_PIN_CONFIG_DRV_ADV`（高级驱动强度）使用 3-bit 编码（`pinctrl-paris.c:56-71`）：

```
bit[0]: EN = 使能高级驱动强度模式（0=禁用，使用标准 DRIVE_STRENGTH）
bit[2:1]: 选择强度等级
  E1=0, E0=0: 125 uA
  E1=0, E0=1: 250 uA
  E1=1, E0=0: 500 uA
  E1=1, E0=1: 1000 uA

static const int mtk_drv_adv_uA[] = { 125, 250, 500, 1000 };
```

### 18.3 多 function 支持

联发科引脚每个 pin 最多支持 16 种功能（func0-func15），由 `mtk_gpio_functions` 字符串数组索引（`pinctrl-paris.c:49-54`）：

```c
static const char * const mtk_gpio_functions[] = {
    "func0", "func1", "func2", "func3",
    "func4", "func5", "func6", "func7",
    "func8", "func9", "func10", "func11",
    "func12", "func13", "func14", "func15",
};
```

---

## 19. pinctrl_commit_state 完整源码走读

`pinctrl_commit_state()` 是 pinctrl 子系统最核心的函数，所有状态切换最终都由它完成。以下是从 `drivers/pinctrl/core.c`（第 1279-1380 行）的完整逻辑分析：

### 19.1 函数执行流程图

```
pinctrl_commit_state(p, new_state)
    |
    v
[1] old_state = READ_ONCE(p->state)
    if (old_state != NULL):
        pinctrl_cond_disable_mux_setting(old_state, NULL)
        // 遍历 old_state->settings，对每个 MUX_GROUP 调用：
        //   pinmux_disable_setting(setting)
        //     -> pin_free(pctldev, pin, NULL)  对组内每个 pin
        //       -> desc->mux_usecount--
        //       -> if mux_usecount == 0: desc->mux_owner = NULL
        //       -> ops->free(pctldev, pin)    [可选回调]
    |
    v
[2] p->state = NULL   // 临时置空，防止并发重入
    |
    v
[3] 第一轮遍历 new_state->settings（只处理 MUX_GROUP）：
    list_for_each_entry(setting, &state->settings, node):
        if (setting->type == PIN_MAP_TYPE_MUX_GROUP):
            pinmux_enable_setting(setting)
              -> for each pin in group:
                   pin_request(pctldev, pin, dev_name, NULL)
                     -> desc->mux_usecount++
                     -> ops->request(pctldev, pin) [可选]
              -> ops->set_mux(pctldev, func_selector, group_selector)
                   (写硬件寄存器，切换引脚功能)
        if (!hog): pinctrl_link_add(pctldev, p->dev)
                   // 建立 device_link，确保消费者先于控制器 suspend
    |
    v  （若任一 MUX_GROUP 失败 → goto unapply_new_state）
    |
    v
[4] 第二轮遍历 new_state->settings（只处理 CONFIGS）：
    list_for_each_entry(setting, &state->settings, node):
        if (CONFIGS_PIN or CONFIGS_GROUP):
            pinconf_apply_setting(setting)
              -> ops->pin_config_set() 或 ops->pin_config_group_set()
                   (写硬件寄存器，配置上下拉/驱动强度等)
    |
    v  （若任一 CONFIG 失败 → goto unapply_mux_setting）
    |
    v
[5] p->state = new_state   // 成功，更新当前状态
    return 0

错误处理路径：
unapply_mux_setting:
    pinctrl_cond_disable_mux_setting(state, NULL)
restore_old_state:
    if (old_state): pinctrl_commit_state(p, old_state)
    return ret
```

### 19.2 device_link 的建立时机

`drivers/pinctrl/core.c`（第 1251-1258 行）的 `pinctrl_link_add()`：

```c
static void pinctrl_link_add(struct pinctrl_dev *pctldev,
                             struct device *consumer)
{
    if (pctldev->desc->link_consumers)
        device_link_add(consumer, pctldev->dev,
                        DL_FLAG_PM_RUNTIME |
                        DL_FLAG_AUTOREMOVE_CONSUMER);
}
```

当 `pinctrl_desc.link_consumers = true` 时，框架自动建立 device_link，这确保了：
- 消费者设备的 PM runtime suspend 会先于 pinctrl 控制器
- 消费者 resume 之后 pinctrl 才能 resume
- 不需要驱动手动管理此依赖关系

---

## 20. pin_request 与互斥机制详解

### 20.1 mux_usecount 引用计数的意义

`pin_desc.mux_usecount` 不是简单的 0/1 布尔值，而是一个引用计数（`drivers/pinctrl/core.h:176`）。这是因为同一个设备的 `pinctrl_state` 中可能包含多个引用同一 pin 的 `pinctrl_setting`（例如一个 pin 既属于 "spi0_grp" 也属于 "spi0_cs_grp"）。

```
设备申请 state "default" 时：
  setting_1: group = "spi0_data", pins = [10, 11, 12]
    -> pin_request(pctldev, 10, "spi0", NULL) -> mux_usecount[10] = 1
    -> pin_request(pctldev, 11, "spi0", NULL) -> mux_usecount[11] = 1
  setting_2: group = "spi0_cs", pins = [10, 13]   (pin 10 重叠)
    -> pin_request(pctldev, 10, "spi0", NULL)
       -> mux_usecount[10]++ = 2（同一 owner，允许，直接返回 0）
    -> pin_request(pctldev, 13, "spi0", NULL) -> mux_usecount[13] = 1

释放时：
  pin_free(pctldev, 10, NULL) -> mux_usecount[10]-- = 1 → 不释放
  pin_free(pctldev, 10, NULL) -> mux_usecount[10]-- = 0 → 真正释放
```

`drivers/pinctrl/pinmux.c:170-175`：

```c
desc->mux_usecount++;
if (desc->mux_usecount > 1)
    return 0;  // 同一设备再次申请，直接成功

desc->mux_owner = owner;  // 首次申请时记录 owner
```

### 20.2 gpio_to_pin() 的两种转换路径

`drivers/pinctrl/core.c`（第 285-293 行）：

```c
static inline int gpio_to_pin(struct pinctrl_gpio_range *range,
                              struct gpio_chip *gc, unsigned int offset)
{
    unsigned int pin = gc->base + offset - range->base;
    if (range->pins)
        return range->pins[pin];    // 非线性映射：查表
    else
        return range->pin_base + pin; // 线性映射：基地址 + 偏移
}
```

**线性映射场景**（BCM2835）：GPIO 0-53 与 Pin 0-53 一一对应，`pin_base = 0`。

**非线性映射场景**（某些 SoC 的 GPIO 编号不连续）：`range->pins[]` 数组提供散乱的映射关系，例如 GPIO 0 对应 Pin 7，GPIO 1 对应 Pin 12 等。

### 20.3 pinmux_request_gpio 的 owner 名称格式

`drivers/pinctrl/pinmux.c:290-307`：

```c
int pinmux_request_gpio(struct pinctrl_dev *pctldev,
                        struct pinctrl_gpio_range *range,
                        unsigned int pin, unsigned int gpio)
{
    // owner 格式："{range->name}:{gpio_number}"
    // 示例："gpiochip0:14"
    owner = kasprintf(GFP_KERNEL, "%s:%d", range->name, gpio);
    ret = pin_request(pctldev, pin, owner, range);
    ...
}
```

这就是为什么在 `pinmux-pins` debugfs 输出中，GPIO owner 显示为 `gpiochip0:2` 格式。

---

## 21. 设备树解析完整流程

### 21.1 dt_to_map_one_config 的父节点查找算法

`drivers/pinctrl/devicetree.c`（第 109-200 行）展示了如何从 pin config 子节点回溯到 pinctrl_dev：

```
dt_to_map_one_config(p, hog_pctldev, statename, np_config)
  |
  np_pctldev = np_config   // 从目标节点开始
  |
  循环向上遍历父节点：
    allow_default |= of_property_read_bool(np, "pinctrl-use-default")
    np_pctldev = of_get_next_parent(np_pctldev)
    |
    if (np_pctldev == root) -> return -EPROBE_DEFER 或 -ENODEV
    |
    if (创建 hog 且 np_pctldev == 控制器自身节点):
        pctldev = hog_pctldev
        break
    |
    pctldev = get_pinctrl_dev_from_of_node(np_pctldev)
    if (pctldev != NULL): break  // 找到了注册的控制器
  |
  ops = pctldev->desc->pctlops
  ops->dt_node_to_map(pctldev, np_config, &map, &num_maps)
  dt_remember_or_free_map(p, statename, pctldev, map, num_maps)
    |
    为每个 map 设置 dev_name、statename、ctrl_dev_name
    pinctrl_register_mappings(map, num_maps)
      -> 封装进 struct pinctrl_maps，加入全局 pinctrl_maps 链表
```

**关键**：`pinctrl-use-default` 属性允许在找不到 pinctrl 控制器时不返回 -EPROBE_DEFER，而是使用平台默认配置继续运行，适用于没有 pinctrl 驱动的简单平台。

### 21.2 dt_remember_or_free_map 内部

`drivers/pinctrl/devicetree.c`（第 65-101 行）：

```c
static int dt_remember_or_free_map(struct pinctrl *p, const char *statename,
                                   struct pinctrl_dev *pctldev,
                                   struct pinctrl_map *map, unsigned int num_maps)
{
    // 1. 填充每个 map 条目的公共字段
    for (i = 0; i < num_maps; i++) {
        devname = kstrdup_const(dev_name(p->dev), GFP_KERNEL);
        map[i].dev_name = devname;     // 消费设备名
        map[i].name = statename;       // 状态名（如 "default"）
        if (pctldev)
            map[i].ctrl_dev_name = dev_name(pctldev->dev); // 控制器设备名
    }

    // 2. 分配 dt_map 节点，将 map 挂入 p->dt_maps
    dt_map->pctldev = pctldev;
    dt_map->map = map;
    dt_map->num_maps = num_maps;
    list_add_tail(&dt_map->node, &p->dt_maps);

    // 3. 注册到全局 mapping table
    return pinctrl_register_mappings(map, num_maps);
}
```

`p->dt_maps` 链表的作用：当设备被注销（`pinctrl_put` 归零引用计数）时，`pinctrl_dt_free_maps()` 遍历此链表，逐一调用 `pinctrl_unregister_mappings()` 和 `ops->dt_free_map()`，完成清理。

### 21.3 create_pinctrl 的完整流程

`drivers/pinctrl/core.c`（第 1040-1134 行）的 `create_pinctrl()`：

```
create_pinctrl(dev, hog_pctldev)
  1. 分配 struct pinctrl，初始化字段
     INIT_LIST_HEAD(&p->states)
     INIT_LIST_HEAD(&p->dt_maps)
     p->dev = dev

  2. 调用 pinctrl_dt_to_map(p, hog_pctldev)
     (DT 解析，生成 mapping table，挂入全局链表)

  3. 遍历全局 pinctrl_maps 链表（for_each_pin_map）：
     对每条 map，若 map->dev_name == dev_name(dev)：
       add_setting(p, hog_pctldev, map)
         -> find_state(p, map->name) 或 create_state(p, map->name)
         -> 分配 struct pinctrl_setting
         -> 根据 map->type 调用：
              pinmux_map_to_setting(map, setting)  [MUX_GROUP]
              pinconf_map_to_setting(map, setting) [CONFIGS_*]
         -> list_add_tail(&setting->node, &state->settings)

  4. kref_init(&p->users)
  5. list_add_tail(&p->node, &pinctrl_list)
```

---

## 22. 设备核心与 pinctrl 的自动集成

### 22.1 dev_pin_info 结构

`include/linux/pinctrl/devinfo.h`（第 36-44 行）定义了嵌入在 `struct device` 中的 pinctrl 信息：

```c
struct dev_pin_info {
    struct pinctrl *p;
    struct pinctrl_state *default_state;
    struct pinctrl_state *init_state;
#ifdef CONFIG_PM
    struct pinctrl_state *sleep_state;
    struct pinctrl_state *idle_state;
#endif
};
```

`struct device` 中的 `pins` 字段（`include/linux/device.h`）：

```c
struct device {
    ...
#ifdef CONFIG_PINCTRL
    struct dev_pin_info *pins;
#endif
    ...
};
```

### 22.2 设备核心的自动 pinctrl 处理

`drivers/base/pinctrl.c` 中的 `pinctrl_bind_pins()` 在每个设备 probe 之前被调用：

```
pinctrl_bind_pins(dev)  [drivers/base/pinctrl.c]
  |
  dev->pins = devm_kzalloc(dev, sizeof(*dev->pins))
  |
  dev->pins->p = devm_pinctrl_get(dev)
  // 触发 create_pinctrl()，解析 DT，建立 mapping
  |
  dev->pins->default_state = pinctrl_lookup_state("default")
  dev->pins->init_state    = pinctrl_lookup_state("init")
  dev->pins->sleep_state   = pinctrl_lookup_state("sleep")    [CONFIG_PM]
  dev->pins->idle_state    = pinctrl_lookup_state("idle")     [CONFIG_PM]
  |
  if (init_state exists):
      pinctrl_select_state(p, init_state)  // 先进入 init 状态
  else if (default_state exists):
      pinctrl_select_state(p, default_state) // 直接进入 default 状态
```

### 22.3 probe 完成后的 init_done 回调

`drivers/base/dd.c` 中，`really_probe()` 调用驱动的 `probe()` 函数后：

```c
// drivers/base/dd.c（简化）
ret = drv->probe(dev);
if (!ret) {
    pinctrl_init_done(dev);  // 通知 pinctrl probe 完成
    // 若当前仍在 init state，自动切换到 default state
}
```

这个机制的用途：某些引脚在 probe 过程中需要保持特殊状态（如不拉高某个 RESET 引脚），probe 结束后才能切换到正常工作状态。

### 22.4 PM 集成

系统 suspend/resume 时，`drivers/base/power/main.c` 自动调用：

```c
// 系统 suspend 路径
dpm_suspend() -> device_suspend() -> pinctrl_pm_select_sleep_state(dev)
// 等价于 pinctrl_select_state(dev->pins->p, dev->pins->sleep_state)

// 系统 resume 路径
dpm_resume() -> device_resume() -> pinctrl_pm_select_default_state(dev)

// runtime suspend
rpm_suspend() -> pinctrl_pm_select_idle_state(dev)

// runtime resume
rpm_resume() -> pinctrl_pm_select_default_state(dev)
```

---

## 23. IOMUX 与 pinctrl 的关系

### 23.1 IOMUX 的概念

IOMUX（IO Multiplexer）是 SoC 内部的硬件模块，负责将内部功能信号路由到物理引脚。不同 SoC 厂商对这一模块的命名不同：

```
Qualcomm:   TLMM（Top Level Mode Multiplexer）
NXP/Freescale: IOMUXC（IO MUX Controller）
Broadcom:   GPFSEL（GPIO Function Select registers）
Rockchip:   GRF（General Register Files）+ IOMUX 寄存器
TI OMAP:    SCM（System Control Module）
```

### 23.2 IOMUX 与 pinctrl 的层次关系

```
软件层（pinctrl 框架）          硬件层（SoC 内部）
─────────────────────          ─────────────────────

pinctrl_ops.set_mux()  ──>    IOMUX 寄存器写操作
                               （选择功能信号路由）
                                      │
pinconf_ops.pin_config_set() ─>  IO 缓冲控制寄存器
                               （上下拉、驱动强度）
                                      │
                               物理 PAD（焊盘）
                                      │
                               外部引脚（PCB 上的连接）
```

**关键区别**：
- IOMUX 是硬件概念，是 SoC 内部 mux 矩阵的统称
- pinctrl 是软件框架，将 IOMUX 操作抽象为标准 API
- 一个 SoC 可能有多个物理 IOMUX 模块（如高通的多 tile），但在软件上被统一管理

### 23.3 NXP i.MX 的 IOMUXC 实现

NXP i.MX 系列 SoC（如 i.MX8M）使用 `drivers/pinctrl/freescale/` 下的驱动，每个 pin 有两类寄存器：

```
MUX_CTL 寄存器（功能选择）：
  bits[3:0]: MUX_MODE（选择 alt0~alt8 功能）
  bit[4]:    SION（Software Input On，强制输入路径使能）

PAD_CTL 寄存器（电气配置）：
  bits[2:0]: DSE（驱动强度）
  bit[3]:    FSEL（翻转速率选择）
  bit[4]:    ODE（开漏使能）
  bits[6:5]: PUE/PUS（上下拉类型+使能）
  bit[7]:    HYS（施密特触发）
  bit[12]:   LVTTL（低压TTL模式）

DT 写法（i.MX 特有的 <mux_ctrl pad_ctrl> 格式）：
  pinctrl_uart1: uart1grp {
      fsl,pins = <
          MX8MM_IOMUXC_UART1_RXD_UART1_DCE_RX   0x140   /* mux=0, pad=0x140 */
          MX8MM_IOMUXC_UART1_TXD_UART1_DCE_TX   0x140
      >;
  };
```

### 23.4 Rockchip GRF 的 IOMUX

Rockchip SoC（如 RK3399）的 pinctrl 驱动（`drivers/pinctrl/rockchip/`）使用 GRF（General Register Files）管理 IOMUX，有时还需要 PMU GRF：

```
每个 bank（32 个 GPIO）的 IOMUX 寄存器：
  GRF_GPIO{n}A_IOMUX: GPIO_{n}A0 ~ GPIO_{n}A7  (每 pin 2 bit)
  GRF_GPIO{n}B_IOMUX: GPIO_{n}B0 ~ GPIO_{n}B7
  ...

写保护机制（Write-Enable bits）：
  RK3399 的 GRF 寄存器使用高 16 bit 作为写使能掩码
  val = (mask << 16) | value   // 必须同时写使能 bit 才能修改低 16 bit

例如：设置 GPIO3_B1 (UART3_TX) 为 func1：
  reg = GRF_GPIO3B_IOMUX
  bit = 3 * 2 + 1 = 7  （B1 = bit 2~3 相对 B组起始偏移）
  val = (0x3 << (16 + 2)) | (0x1 << 2)
  writel(val, grf_base + GRF_GPIO3B_IOMUX)
```

---

## 24. 通用 pinconf 参数深度解析

### 24.1 bias-pull-up/down 的参数语义

`include/linux/pinctrl/pinconf-generic.h`（第 39-55 行）说明：

```
PIN_CONFIG_BIAS_PULL_UP:
  argument != 0 → 使能上拉，argument 值为电阻阻值（Ω）
  argument = 0  → （不推荐）驱动应忽略此调用

DT 写法：
  bias-pull-up;              → arg = 1（使能，阻值由硬件决定）
  bias-pull-up = <50000>;    → arg = 50000（50kΩ，若硬件支持选择）

高通 MSM 的实现：
  arg 非零 → MSM_PULL_UP (reg val = 3)
  I2C 强上拉 → arg = 2200（2.2kΩ），设置 i2c_pull_bit

BCM2835 的实现：
  PIN_CONFIG_BIAS_PULL_UP   → GPPUD = 2（PUD_UP）+ 时钟脉冲序列
  PIN_CONFIG_BIAS_PULL_DOWN → GPPUD = 1（PUD_DOWN）
  PIN_CONFIG_BIAS_DISABLE   → GPPUD = 0（PUD_OFF）
```

### 24.2 drive-strength 的单位转换

`PIN_CONFIG_DRIVE_STRENGTH` 的参数单位是 mA，但不同 SoC 的硬件编码方式不同：

```
高通 MSM（drivers/pinctrl/qcom/pinctrl-msm.c:319）：
  reg_val = (mA / 2) - 1    范围：2~16 mA → reg 0~7
  msm_regval_to_drive(val) = (val + 1) * 2

联发科 MTK（高级模式，drivers/pinctrl/mediatek/pinctrl-paris.c:72）：
  使用 3-bit 编码（EN + E1 + E0），单位 uA
  125 uA → 0x1, 250 uA → 0x3, 500 uA → 0x5, 1000 uA → 0x7

NXP i.MX（DSE 字段）：
  3-bit，实际驱动电流由 IO 电源电压决定，通常：
  0=Hi-Z, 1=~150Ω, 2=~75Ω, 3=~50Ω, 4=~37Ω, 5=~30Ω, 6=~25Ω, 7=~21Ω

BCM2835：不支持 drive-strength 配置（无对应寄存器）
```

### 24.3 PIN_CONFIG_LEVEL 的特殊性

`PIN_CONFIG_LEVEL` 是一个兼具"读取"和"设置"语义的特殊参数（`pinconf-generic.h:91-99`）：

- 设置方向：输出指定电平（arg=1 高电平，arg=0 低电平）
- 读取方向：读取引脚当前电平（0 或 1）

这在 DT 中常用于：

```dts
/* 复位引脚初始低电平 */
reset_pin: reset {
    pins = "GPIO_RESET";
    output-low;   // 等价于 PIN_CONFIG_LEVEL, arg=0
};

/* 指示灯初始高电平 */
led_pin: led {
    pins = "GPIO_LED";
    output-high;  // 等价于 PIN_CONFIG_LEVEL, arg=1
};
```

### 24.4 debugfs 中的 pinconf 参数显示

`drivers/pinctrl/pinconf-generic.c`（第 31-59 行）中 `conf_items[]` 数组定义了 debugfs 显示格式：

```c
static const struct pin_config_item conf_items[] = {
    PCONFDUMP(PIN_CONFIG_BIAS_PULL_DOWN, "input bias pull down", "ohms", true),
    PCONFDUMP(PIN_CONFIG_BIAS_PULL_UP,   "input bias pull up",   "ohms", true),
    PCONFDUMP(PIN_CONFIG_DRIVE_STRENGTH, "output drive strength","mA",   true),
    PCONFDUMP(PIN_CONFIG_INPUT_SCHMITT_UV, "input schmitt threshold", "uV", true),
    PCONFDUMP(PIN_CONFIG_SLEW_RATE, "slew rate", NULL, true),
    ...
};
```

`PCONFDUMP(param, display, format, has_arg)` 宏展开后生成 `pin_config_item` 结构：

```c
struct pin_config_item {
    const enum pin_config_param param;  // 参数枚举
    const char *display;               // 显示名称
    const char *format;                // 单位字符串（"mA"/"ohms"等）
    bool has_arg;                      // 是否显示参数值
};
```

---

## 25. 运行时引脚状态切换与电源管理

### 25.1 devm_pinctrl_get 与生命周期

`include/linux/pinctrl/consumer.h` 中的 `devm_pinctrl_get()` 使用 devm 机制管理生命周期，当设备被注销时自动调用 `pinctrl_put()`：

```c
struct pinctrl *devm_pinctrl_get(struct device *dev)
{
    struct pinctrl **ptr, *p;

    ptr = devres_alloc(devm_pinctrl_release, sizeof(*ptr), GFP_KERNEL);
    ...
    p = pinctrl_get(dev);
    ...
    *ptr = p;
    devres_add(dev, ptr);  // 注册 cleanup 函数
    return p;
}

static void devm_pinctrl_release(struct device *dev, void *res)
{
    pinctrl_put(*(struct pinctrl **)res);
}
```

### 25.2 pinctrl_select_state 的幂等性

`pinctrl_select_state()` 有重要的幂等性保证（`drivers/pinctrl/core.c:1377`）：

```c
int pinctrl_select_state(struct pinctrl *p, struct pinctrl_state *state)
{
    if (p->state == state)
        return 0;  // 已在目标状态，直接返回，不做任何操作
    return pinctrl_commit_state(p, state);
}
```

这意味着驱动可以放心地在每次 resume 时调用 `pinctrl_pm_select_default_state()`，即使引脚已经在 default 状态，也不会触发不必要的硬件写操作。

### 25.3 runtime PM 状态切换序列

以一个典型的 UART 设备为例：

```
初始化阶段：
  uart_probe()
    -> pinctrl_bind_pins()    [设备核心自动调用]
       -> dev->pins->p = devm_pinctrl_get(dev)
       -> pinctrl_select_state(p, init_state)  [如果有 init 状态]
  uart_probe() 完成
    -> pinctrl_init_done()
       -> 若在 init state，切换至 default state
          （UART TX/RX 功能使能，上拉配置）

Runtime PM suspend：
  uart_runtime_suspend(dev)
    -> pinctrl_pm_select_idle_state(dev)
       -> pinctrl_select_state(p, idle_state)
          （UART 引脚改为高阻，减少漏电流）

Runtime PM resume：
  uart_runtime_resume(dev)
    -> pinctrl_pm_select_default_state(dev)
       -> pinctrl_select_state(p, default_state)
          （恢复 UART 引脚功能）

System suspend (S3)：
  uart_suspend_noirq(dev)
    -> pinctrl_pm_select_sleep_state(dev)
       -> pinctrl_select_state(p, sleep_state)
          （引脚可能需要保持特定电平，避免系统漏电）

System resume：
  uart_resume_noirq(dev)
    -> pinctrl_pm_select_default_state(dev)
```

### 25.4 pinctrl_force_sleep 与 pinctrl_force_default

`drivers/pinctrl/core.h`（第 255-256 行）提供了两个强制切换函数，供电源管理核心使用：

```c
extern int pinctrl_force_sleep(struct pinctrl_dev *pctldev);
extern int pinctrl_force_default(struct pinctrl_dev *pctldev);
```

这两个函数直接操作 `pctldev`（控制器级别），用于整个 SoC 进入/退出深度睡眠时，对所有 "hog" 引脚执行批量状态切换，而不是针对单个消费设备。

---

## 26. pinctrl 子系统锁机制分析

### 26.1 全局锁结构

`drivers/pinctrl/core.c`（第 42-58 行）定义了三个全局互斥锁：

```c
static DEFINE_MUTEX(pinctrl_list_mutex);    // 保护 pinctrl_list（struct pinctrl 链表）
DEFINE_MUTEX(pinctrl_maps_mutex);           // 保护 pinctrl_maps（mapping table）
static DEFINE_MUTEX(pinctrldev_list_mutex); // 保护 pinctrldev_list（控制器链表）
```

### 26.2 锁的层次关系

```
锁粒度（从粗到细）：

  pinctrldev_list_mutex          [全局：查找控制器时持有]
      |
      +--> pinctrl_maps_mutex    [全局：访问 mapping table 时持有]
               |
               +--> pctldev->mutex  [per-device：操作单个控制器时持有]
                        |
                        +--> pin_desc->mux_lock  [per-pin：操作单个 pin 互斥状态时持有]
```

**锁顺序规则**：不允许在持有细粒度锁的情况下申请粗粒度锁（防止死锁）。

### 26.3 per-pin mux_lock 的使用

`drivers/pinctrl/pinmux.c`（第 143-213 行）中，`pin_request()` 和 `pin_free()` 都使用 `scoped_guard(mutex, &desc->mux_lock)` 的新式 cleanup 语法：

```c
// 新式 cleanup-based 锁（kernel 6.x+）
scoped_guard(mutex, &desc->mux_lock) {
    // 检查 mux_usecount、gpio_owner
    // 设置 mux_owner、mux_usecount
    // 使用 scoped_guard 后不需要手动 unlock，离开 scope 自动解锁
}
```

这相对于旧式的 `mutex_lock` / `mutex_unlock` 配对更安全，避免错误路径遗漏解锁。

### 26.4 高通 MSM 的 raw_spinlock

高通 TLMM 驱动（`drivers/pinctrl/qcom/pinctrl-msm.c`）在中断处理路径中使用 `raw_spinlock_t`（`msm_pinctrl.lock`），而不是普通的 `spinlock_t` 或 `mutex`：

```c
raw_spin_lock_irqsave(&pctrl->lock, flags);
val = msm_readl_ctl(pctrl, g);
val &= ~mask;
val |= i << g->mux_bit;
msm_writel_ctl(val, pctrl, g);
raw_spin_unlock_irqrestore(&pctrl->lock, flags);
```

原因：GPIO IRQ 处理程序需要读取/修改中断配置寄存器，这些操作必须与 `set_mux` 等互斥，且不能在 softirq 上下文睡眠。`raw_spinlock_t` 即使在 PREEMPT_RT 内核中也不会被转换为互斥锁，保证中断延迟的确定性。

---

## 27. debugfs 深度调试实战

### 27.1 pinctrl-handles 的输出解读

`/sys/kernel/debug/pinctrl/pinctrl-handles` 由 `drivers/pinctrl/core.c`（第 1924-1967 行）的 `pinctrl_show()` 生成：

```
Requested pin control handlers their pinmux maps:
device: fe201000.serial current state: default
  state: default
    type: MUX_GROUP controller pinctrl-bcm2835 group gpio14 (14) function uart0 (4)
    type: MUX_GROUP controller pinctrl-bcm2835 group gpio15 (15) function uart0 (4)
    type: CONFIGS_PIN controller pinctrl-bcm2835 pin gpio14 (14)
      input bias pull up (50000 ohms)
device: fe804000.spi current state: default
  state: default
    type: MUX_GROUP controller pinctrl-bcm2835 group gpio10 (10) function alt0 (2)
    type: MUX_GROUP controller pinctrl-bcm2835 group gpio11 (11) function alt0 (2)
```

**字段含义**：
- `type: MUX_GROUP` — 功能复用设置，括号内为 selector 编号
- `type: CONFIGS_PIN` — 单个 pin 的电气配置
- `current state: default` — 当前激活的状态名

### 27.2 使用 debugfs 诊断引脚冲突

当出现 "pin already requested" 错误时：

```bash
# 1. 查看哪个 pin 被哪个设备占用
cat /sys/kernel/debug/pinctrl/soc:pinctrl/pinmux-pins | grep "gpio14"
# 输出：pin 14 (gpio14): fe201000.serial (GPIO UNCLAIMED)

# 2. 查看所有 mapping（谁声明了使用哪些 pin）
cat /sys/kernel/debug/pinctrl/pinctrl-maps | grep -A5 "device fe300000.spi"

# 3. 查看某控制器的 group 定义
cat /sys/kernel/debug/pinctrl/soc:pinctrl/pingroups | grep -A3 "gpio14"
# 输出：
# group: gpio14 (14)
#  pin 14 (gpio14)

# 4. 确认 GPIO 占用情况
cat /sys/kernel/debug/gpio | grep "gpio14"
```

### 27.3 pinconf-pins 的参数读取

`/sys/kernel/debug/pinctrl/<ctrl>/pinconf-pins` 依次为每个 pin 调用 `ops->pin_config_get()` 读取当前配置，输出格式：

```
Pin config settings per pin
Format: pin (name): configs
pin 2 (gpio2): input bias pull up (50000 ohms)
pin 3 (gpio3): input bias pull up (50000 ohms)
pin 14 (gpio14): input bias disabled
pin 15 (gpio15): input bias pull up (50000 ohms)
```

### 27.4 通过 sysfs 触发状态切换（开发调试）

某些驱动暴露 sysfs 接口允许手动切换 pinctrl 状态（不是标准接口，需驱动支持）：

```bash
# 查看设备当前 pinctrl 状态（若驱动支持）
cat /sys/bus/platform/devices/fe201000.serial/pinctrl-state

# 更直接的方式：通过 sysfs gpio 模拟
echo 14 > /sys/class/gpio/export
cat /sys/class/gpio/gpio14/direction  # 若 pinctrl 释放了该 pin
echo 14 > /sys/class/gpio/unexport
```

---

## 28. pinctrl 与中断子系统的集成

### 28.1 GPIO IRQ 的 pinctrl 依赖

在许多 SoC 上，GPIO 中断功能依赖 pinctrl 将引脚配置为 GPIO 模式。高通 TLMM 通过 `msm_pinmux_set_mux()` 处理切换到非 GPIO 功能时的中断禁用：

```c
// drivers/pinctrl/qcom/pinctrl-msm.c:190-193
// 从 GPIO function 切换到其他 function 时：
if (d && i != gpio_func &&
    !test_and_set_bit(d->hwirq, pctrl->disabled_for_mux))
    disable_irq_nosync(irq);
// 防止 non-GPIO function 期间的虚假 IRQ 触发

// 切换回 GPIO function 时：
if (d && i == gpio_func &&
    test_and_clear_bit(d->hwirq, pctrl->disabled_for_mux)) {
    msm_ack_intr_status(pctrl, g);  // 清除期间累积的中断状态
    enable_irq(irq);
}
```

### 28.2 TLMM 中断路由架构

高通 TLMM 的中断可以路由到多个处理器核：

```
TLMM GPIO IRQ
     |
     +--> KPSS（Application Processor）  ← intr_target_kpss_val
     |
     +--> RPM/PDC（Power Domain Controller）← 用于唤醒事件
     |         |
     |         +--> skip_wake_irqs bitmap 标记这些 IRQ
     |              由父 irqchip 处理
     |
     +--> APCS（Applications CPU Subsystem）

中断路由通过 intr_target_reg + intr_target_bit 配置：
  val = msm_readl_intr_target(pctrl, g);
  val &= ~(mask << g->intr_target_bit);
  val |= g->intr_target_kpss_val << g->intr_target_bit;
```

`drivers/pinctrl/qcom/pinctrl-msm.c`（第 1077-1098 行）的中断目标配置，对于安全世界（TrustZone）管控的寄存器，必须通过 SCM（Secure Channel Manager）调用来写：

```c
if (pctrl->intr_target_use_scm) {
    u32 addr = pctrl->phys_base[0] + g->intr_target_reg;
    qcom_scm_io_readl(addr, &val);   // 通过 SCM 读
    val &= ~(mask << g->intr_target_bit);
    val |= g->intr_target_kpss_val << g->intr_target_bit;
    qcom_scm_io_writel(addr, val);   // 通过 SCM 写（TrustZone 安全调用）
}
```

### 28.3 双边沿中断的软件模拟

某些 SoC（包括部分高通型号）的硬件不支持同时检测上升和下降沿（`intr_detection_width == 1`），需要软件模拟双边沿：

```c
// drivers/pinctrl/qcom/pinctrl-msm.c:797-795
static void msm_gpio_update_dual_edge_pos(struct msm_pinctrl *pctrl,
                                          const struct msm_pingroup *g,
                                          struct irq_data *d)
{
    // 每次中断触发后，根据当前引脚电平切换极性设置
    // 核心思想：
    // 1. 读取当前引脚电平
    // 2. 若当前为高，设置检测下降沿（等待下次下降）
    // 3. 若当前为低，设置检测上升沿（等待下次上升）
    // 4. 处理竞态：若电平在读取和配置间发生变化，重试
    do {
        val = msm_readl_io(pctrl, g) & BIT(g->in_bit);
        if (val) {
            val = msm_readl_intr_cfg(pctrl, g);
            val &= ~BIT(g->intr_polarity_bit); // 检测下降沿
        } else {
            val = msm_readl_intr_cfg(pctrl, g);
            val |= BIT(g->intr_polarity_bit);  // 检测上升沿
        }
        msm_writel_intr_cfg(val, pctrl, g);
        // 验证电平未变化，若变化则重试（最多 100 次）
    } while (level_changed && loop_limit-- > 0);
}
```

---

## 29. 自定义 pinconf 参数扩展机制

### 29.1 扩展机制概述

当标准 `pin_config_param`（0x00-0x7F）不满足需求时，驱动可以定义 `0x80-0xFF` 范围内的自定义参数，并通过 `pinctrl_desc` 注册：

```c
// 驱动定义自定义参数
#define MY_PIN_CONFIG_CUSTOM_A  (PIN_CONFIG_END + 1)  // = 0x80
#define MY_PIN_CONFIG_CUSTOM_B  (PIN_CONFIG_END + 2)  // = 0x81

// DT 属性名到参数的映射
static const struct pinconf_generic_params my_custom_bindings[] = {
    { "vendor,custom-a", MY_PIN_CONFIG_CUSTOM_A, 0 },
    { "vendor,custom-b", MY_PIN_CONFIG_CUSTOM_B, 0 },
};

// debugfs 显示描述
static const struct pin_config_item my_conf_items[] = {
    PCONFDUMP(MY_PIN_CONFIG_CUSTOM_A, "custom feature A", NULL, false),
    PCONFDUMP(MY_PIN_CONFIG_CUSTOM_B, "custom feature B", "units", true),
};

// 在 pinctrl_desc 中注册
pc->desc.num_custom_params  = ARRAY_SIZE(my_custom_bindings);
pc->desc.custom_params       = my_custom_bindings;
pc->desc.custom_conf_items   = my_conf_items;
```

### 29.2 联发科自定义参数的实际应用

`drivers/pinctrl/mediatek/pinctrl-paris.c`（第 25-47 行）是最典型的自定义参数扩展案例：

```
MTK_PIN_CONFIG_TDSEL (= PIN_CONFIG_END + 1):
  TDSEL（Time Delay Select）：控制 IO 信号输出的时间延迟
  用于调整高速信号的时序，防止传输线反射

MTK_PIN_CONFIG_RDSEL (= PIN_CONFIG_END + 2):
  RDSEL（Read Delay Select）：控制采样时钟延迟
  用于 DDR/eMMC 等高速接口的采样时序优化

MTK_PIN_CONFIG_DRV_ADV (= PIN_CONFIG_END + 5):
  高级驱动强度，支持 125/250/500/1000 uA 精细控制
  标准 DRIVE_STRENGTH_UA 的 MTK 特有实现

DT 使用示例：
  emmc_pins: emmc {
      pins = "MSDC0_CLK";
      drive-strength = <6>;         // 标准参数（mA）
      mediatek,drive-strength-adv = <3>;  // 高级模式，250 uA
      mediatek,tdsel = <2>;         // 时序延迟等级 2
  };
```

### 29.3 通用 DT 参数解析器的扩展

当驱动注册了 `custom_params`，`pinconf_generic_dt_node_to_map()` 会自动识别这些自定义 DT 属性名：

```c
// drivers/pinctrl/pinconf-generic.c（通用 DT 解析逻辑）
// 对每个 DT 节点属性，先查标准参数表，再查 custom_params
for (i = 0; i < pctldev->desc->num_custom_params; i++) {
    if (!strcmp(propname, pctldev->desc->custom_params[i].property)) {
        param = pctldev->desc->custom_params[i].param;
        // 解析属性值，生成 PIN_MAP_TYPE_CONFIGS_PIN 映射
    }
}
```

---

## 30. 完整源码文件索引与架构总结

### 30.1 核心框架文件

| 文件 | 行数概览 | 主要功能 |
|------|---------|---------|
| `drivers/pinctrl/core.c` | ~2300 行 | 核心框架：控制器注册、状态管理、GPIO 集成、debugfs |
| `drivers/pinctrl/core.h` | ~266 行 | 核心私有数据结构：`pinctrl_dev`、`pin_desc`、`pinctrl_state`、`pinctrl_setting` |
| `drivers/pinctrl/pinmux.c` | ~600 行 | pinmux：`pin_request`、`pin_free`、`pinmux_enable_setting` |
| `drivers/pinctrl/pinmux.h` | 私有头文件 | pinmux 内部函数声明 |
| `drivers/pinctrl/pinconf.c` | ~300 行 | pinconf：配置应用、debugfs 展示 |
| `drivers/pinctrl/pinconf-generic.c` | ~350 行 | 通用 DT 参数解析、debugfs dump |
| `drivers/pinctrl/devicetree.c` | ~300 行 | DT 解析：`pinctrl_dt_to_map`、`dt_to_map_one_config` |
| `drivers/pinctrl/pinctrl-single.c` | ~1700 行 | 通用寄存器模型（TI OMAP、AM335x 等） |
| `drivers/pinctrl/pinctrl-utils.c` | ~150 行 | 通用工具函数（`pinctrl_utils_free_map` 等） |

### 30.2 公共头文件

| 头文件 | 主要内容 |
|--------|---------|
| `include/linux/pinctrl/pinctrl.h` | `pinctrl_desc`、`pinctrl_ops`、`pinctrl_pin_desc`、`pingroup`、`pinfunction`、Consumer API 声明 |
| `include/linux/pinctrl/pinmux.h` | `pinmux_ops` 结构体定义 |
| `include/linux/pinctrl/pinconf.h` | `pinconf_ops` 结构体定义 |
| `include/linux/pinctrl/pinconf-generic.h` | `pin_config_param` 完整枚举、`PIN_CONF_PACKED` 宏、`pinconf_generic_params` |
| `include/linux/pinctrl/consumer.h` | Consumer API：`pinctrl_get`、`devm_pinctrl_get`、`pinctrl_select_state`、PM 函数 |
| `include/linux/pinctrl/machine.h` | `pinctrl_map`、`pinctrl_map_type`、静态 mapping 注册函数 |
| `include/linux/pinctrl/pinctrl-state.h` | 标准状态名：`PINCTRL_STATE_DEFAULT`、`PINCTRL_STATE_SLEEP` 等 |
| `include/linux/pinctrl/devinfo.h` | `dev_pin_info`、`pinctrl_bind_pins`、`pinctrl_init_done` |

### 30.3 典型 SoC 驱动

| 驱动文件 | 适用平台 | 特点 |
|---------|---------|------|
| `drivers/pinctrl/bcm/pinctrl-bcm2835.c` | 树莓派（BCM2835/BCM2711） | GPIO + pinctrl 合一，BCM2835 特有时序配置 |
| `drivers/pinctrl/qcom/pinctrl-msm.c` | 高通 Snapdragon 全系 | TLMM 多 tile、eGPIO、SCM 安全寄存器写 |
| `drivers/pinctrl/mediatek/pinctrl-paris.c` | 联发科 MT8183+ | 自定义参数扩展（TDSEL/RDSEL/DRV_ADV） |
| `drivers/pinctrl/rockchip/pinctrl-rockchip.c` | Rockchip RK3399/RK3588 | GRF 写保护、多 bank 管理 |
| `drivers/pinctrl/freescale/pinctrl-imx.c` | NXP i.MX 系列 | IOMUXC 双寄存器（MUX_CTL + PAD_CTL） |
| `drivers/pinctrl/intel/pinctrl-intel.c` | Intel SoC（CHT/BXT 等） | ACPI 集成、PAD 寄存器模型 |
| `drivers/pinctrl/pinctrl-single.c` | TI OMAP、AM335x 等 | 超通用寄存器模型，无需编写新驱动 |

### 30.4 子系统完整架构图（最终版）

```
+==================================================================+
||              Linux Kernel Pinctrl Subsystem                    ||
||                  （drivers/pinctrl/）                           ||
+==================================================================+

  用户空间 / 其他内核子系统
       |
       | 通过 gpio_request() / gpio_direction_*() 等
       v
+------------------------------------------------------------------+
|                    GPIO 子系统                                   |
|    struct gpio_chip   gpiochip_generic_request()                |
|    struct gpio_device gpiochip_add_pin_range()                  |
+------------------------------------------------------------------+
       |                                       ^
       | pinctrl_gpio_request()                | gpio_ranges 链表
       | pinctrl_gpio_direction()              |
       v                                       |
+------------------------------------------------------------------+
|                 Consumer API 层                                   |
|  include/linux/pinctrl/consumer.h                               |
|                                                                  |
|  pinctrl_get()  devm_pinctrl_get()  pinctrl_lookup_state()      |
|  pinctrl_select_state()  pinctrl_pm_select_*_state()            |
+------------------------------------------------------------------+
       |
       v
+------------------------------------------------------------------+
|                  pinctrl 核心层                                   |
|  drivers/pinctrl/core.c                                         |
|                                                                  |
|  全局链表：                                                       |
|    pinctrldev_list ─── 所有已注册的 struct pinctrl_dev           |
|    pinctrl_list    ─── 所有设备的 struct pinctrl 句柄            |
|    pinctrl_maps    ─── 所有 pinctrl_maps（mapping table chunk）  |
|                                                                  |
|  核心流程：                                                       |
|    create_pinctrl() ─── DT 解析 + mapping 建立                  |
|    pinctrl_commit_state() ─── 状态切换（mux + conf）             |
|    pinctrl_claim_hogs() ─── 控制器自占引脚                       |
+------------------------------------------------------------------+
       |             |              |
       |             |              |
       v             v              v
+----------+  +-----------+  +-------------+
| pinmux.c |  | pinconf.c |  | devicetree.c|
|          |  |           |  |             |
| pin_req  |  | apply_    |  | dt_to_map   |
| enable_  |  | setting() |  | one_config()|
| setting()|  |           |  |             |
+----------+  +-----------+  +-------------+
       |
       v
+------------------------------------------------------------------+
|              Controller Driver 层                                 |
|                                                                  |
|  +--------------------+  +--------------------+                 |
|  | pinctrl-bcm2835.c  |  | pinctrl-msm.c      |                 |
|  | BCM2835/BCM2711    |  | Qualcomm TLMM      |                 |
|  | GPFSEL 寄存器       |  | ctl/io/intr 寄存器  |                |
|  +--------------------+  +--------------------+                 |
|                                                                  |
|  +--------------------+  +--------------------+                 |
|  | pinctrl-paris.c    |  | pinctrl-single.c   |                 |
|  | MediaTek PARIS     |  | Generic one-reg    |                 |
|  | TDSEL/RDSEL/DRV_ADV|  | TI OMAP / AM335x   |                |
|  +--------------------+  +--------------------+                 |
+------------------------------------------------------------------+
       |
       v
+------------------------------------------------------------------+
|                  物理 SoC 硬件                                    |
|  TLMM / IOMUXC / GPFSEL / GRF / IOMUX 寄存器                   |
|  PAD 电气特性：上下拉、驱动强度、开漏、施密特触发               |
+------------------------------------------------------------------+
```

### 30.5 设计模式总结

pinctrl 子系统体现了 Linux 内核中多个经典设计模式：

1. **策略模式（Strategy Pattern）**：`pinctrl_ops`、`pinmux_ops`、`pinconf_ops` 是可互换的策略，驱动提供具体实现，框架调用统一接口。

2. **模板方法（Template Method）**：`pinctrl_commit_state()` 定义了状态切换的骨架（先 mux 后 conf，带错误回滚），驱动提供具体的 `set_mux()` 和 `pin_config_set()` 实现。

3. **资源管理（RAII）**：`devm_pinctrl_get()` 利用 devres 机制，在设备注销时自动释放资源，防止泄漏。

4. **组合模式（Composite）**：`pinctrl_state` 由多个 `pinctrl_setting` 组成，设置时统一应用，具有原子性语义（任一失败则回滚）。

5. **观察者模式（Observer）**：`device_link` 机制使 pinctrl 控制器感知消费设备的 PM 状态变化，自动处理 suspend/resume 顺序依赖。

---

*由 Claude Code 分析生成*

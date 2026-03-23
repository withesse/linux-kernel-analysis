# Linux 内核 devfreq 与 OPP 框架深度分析

> 源码基于 Linux kernel master 分支（commit 8a30aeb0d）

---

## 目录

1. [概述与背景](#1-概述与背景)
2. [OPP 框架](#2-opp-框架)
   - 2.1 核心数据结构
   - 2.2 内部组织结构
   - 2.3 设备树 binding
   - 2.4 OPP 表的创建与管理
   - 2.5 频率切换流程：dev_pm_opp_set_rate()
   - 2.6 OPP 电压缩放：dev_pm_opp_adjust_voltage()
   - 2.7 OPP 查找接口
3. [devfreq 框架](#3-devfreq-框架)
   - 3.1 核心数据结构
   - 3.2 Governor 机制
   - 3.3 devfreq_add_device() 注册流程
   - 3.4 负载监控：devfreq_monitor 机制
   - 3.5 update_devfreq() 调频流程
   - 3.6 PM QoS 集成
4. [Governor 详解](#4-governor-详解)
   - 4.1 simple_ondemand
   - 4.2 performance
   - 4.3 powersave
   - 4.4 userspace
   - 4.5 passive
5. [OPP 与 devfreq 的协同](#5-opp-与-devfreq-的协同)
6. [典型驱动案例](#6-典型驱动案例)
   - 6.1 RK3399 DRAM devfreq（rk3399_dmc）
   - 6.2 Exynos Bus devfreq
7. [sysfs 接口与调试](#7-sysfs-接口与调试)
8. [锁机制与并发](#8-锁机制与并发)
9. [整体架构图](#9-整体架构图)
10. [devfreq 事件（Event）子系统](#10-devfreq-事件-event-子系统)
11. [被动 Governor（passive devfreq）深度解析](#11-被动-governor-passive-devfreq-深度解析)
12. [devfreq 与热管理的集成](#12-devfreq-与热管理的集成)
13. [devfreq 挂起与恢复机制](#13-devfreq-挂起与恢复机制)
14. [Governor 切换机制](#14-governor-切换机制)
15. [devfreq sysfs 接口深度解析](#15-devfreq-sysfs-接口深度解析)
16. [OPP 框架进阶特性](#16-opp-框架进阶特性)
17. [DVFS 频率切换时序深度分析](#17-dvfs-频率切换时序深度分析)
18. [devfreq 统计系统](#18-devfreq-统计系统)
19. [设备树 OPP 节点高级特性](#19-设备树-opp-节点高级特性)
20. [自定义驱动开发指南](#20-自定义驱动开发指南)
21. [常见问题与调试方法](#21-常见问题与调试方法)
22. [附录：关键函数速查](#附录关键函数速查)

---

## 1. 概述与背景

### 1.1 DVFS 的必要性

现代 SoC 中，CPU 之外的大量设备（GPU、DDR 控制器、总线互联、图像处理器等）也需要根据实际负载动态调整工作频率和电压。频率越高，性能越好，但功耗也越大；频率越低，功耗降低，但吞吐量受限。DVFS（Dynamic Voltage and Frequency Scaling，动态电压频率调节）正是解决这一矛盾的核心机制。

Linux 内核为非 CPU 设备的 DVFS 提供了两个互补的子系统：

- **OPP（Operating Performance Points）框架**：负责描述和管理设备所支持的"频率-电压对"集合，并提供频率切换时对时钟（clk）和调压器（regulator）的协同操作。
- **devfreq（Device Frequency Scaling）框架**：负责根据设备实时负载，选择合适的 OPP 并触发切换，是 DVFS 的"决策层"。

### 1.2 框架在内核中的位置

```
kernel source tree
├── drivers/
│   ├── opp/                    # OPP 框架核心实现
│   │   ├── core.c              # OPP 核心逻辑（查找/切换/管理）
│   │   ├── of.c                # 设备树 binding 解析
│   │   ├── opp.h               # 内部数据结构定义
│   │   └── debugfs.c           # debugfs 支持
│   └── devfreq/                # devfreq 框架
│       ├── devfreq.c           # devfreq 核心
│       ├── governor_simpleondemand.c
│       ├── governor_performance.c
│       ├── governor_powersave.c
│       ├── governor_userspace.c
│       ├── governor_passive.c
│       ├── event/              # devfreq 事件子系统
│       │   ├── rockchip-dfi.c  # Rockchip DFI 事件设备
│       │   ├── exynos-ppmu.c   # Exynos PPMU 事件设备
│       │   └── exynos-nocp.c   # Exynos NoCP 事件设备
│       ├── rk3399_dmc.c        # RK3399 DRAM 驱动
│       └── exynos-bus.c        # Exynos 总线驱动
├── drivers/thermal/
│   └── devfreq_cooling.c       # devfreq 热冷却设备实现
└── include/linux/
    ├── pm_opp.h                # OPP 公开 API
    ├── devfreq.h               # devfreq 公开 API 与数据结构
    ├── devfreq-governor.h      # governor 接口定义
    └── devfreq-event.h         # devfreq 事件子系统接口
```

---

## 2. OPP 框架

### 2.1 核心数据结构

#### 2.1.1 `struct dev_pm_opp`

定义于 `drivers/opp/opp.h`，行 108：

```c
struct dev_pm_opp {
    struct list_head node;       // OPP 链表节点（按频率升序排列）
    struct kref kref;            // 引用计数

    bool available;              // 是否可用（可被 enable/disable 控制）
    bool dynamic;                // 是否为动态添加的 OPP（非 DT 静态）
    bool turbo;                  // 是否为 Turbo（超频）OPP
    bool suspend;                // 是否为挂起专用 OPP
    bool removed;                // OPP 核心已释放其引用的标志

    unsigned long *rates;        // 频率数组（单位 Hz，支持多 clk）
    unsigned int level;          // 性能级别

    struct dev_pm_opp_supply *supplies;  // 电压/电流信息数组（支持多路电源）
    struct dev_pm_opp_icc_bw *bandwidth; // 互联带宽值（avg/peak）

    unsigned long clock_latency_ns;      // 切换到此 OPP 的时钟延迟（纳秒）

    struct dev_pm_opp **required_opps;   // 依赖的其他设备的 OPP 列表
    struct opp_table *opp_table;         // 所属的 OPP 表（反向指针）

    struct device_node *np;              // 对应的 DT 节点
};
```

`rates` 是指针数组而非单个值，这是为了支持多时钟域设备（`opp_table->clk_count > 1`）。`supplies` 同样是数组，支持多路电源（`opp_table->regulator_count`）。

每个 `dev_pm_opp_supply` 结构（`include/linux/pm_opp.h`，行 42）包含：

```c
struct dev_pm_opp_supply {
    unsigned long u_volt;       // 目标电压（微伏）
    unsigned long u_volt_min;   // 最低可接受电压
    unsigned long u_volt_max;   // 最高可接受电压
    unsigned long u_amp;        // 最大电流（微安）
    unsigned long u_watt;       // 功耗（微瓦）
};
```

#### 2.1.2 `struct opp_table`

定义于 `drivers/opp/opp.h`，行 206，是设备 OPP 信息的核心容器：

```c
struct opp_table {
    struct list_head node, lazy;  // 全局链表节点；lazy 用于延迟链接

    struct blocking_notifier_head head;  // OPP 变更通知链
    struct list_head dev_list;    // 共享此 OPP 表的设备列表
    struct list_head opp_list;    // 该表下所有 OPP 的链表（升序）
    struct kref kref;             // 引用计数
    struct mutex lock;            // 保护 opp_list 和 dev_list

    struct device_node *np;              // DT 中 operating-points-v2 节点
    unsigned long clock_latency_ns_max;  // 所有 OPP 中最大时钟切换延迟

    unsigned long current_rate_single_clk; // 当前频率（单 clk 场景）
    struct dev_pm_opp *current_opp;        // 当前生效的 OPP
    struct dev_pm_opp *suspend_opp;        // 挂起时使用的 OPP

    struct opp_table **required_opp_tables; // 依赖的其他设备的 OPP 表
    struct device **required_devs;           // 对应的设备指针
    unsigned int required_opp_count;         // 依赖数量

    unsigned int *supported_hw;    // 硬件版本过滤数组
    unsigned int supported_hw_count;
    const char *prop_name;         // DT 属性名称后缀

    config_clks_t config_clks;     // 时钟配置回调
    struct clk **clks;             // 多时钟句柄数组
    struct clk *clk;               // 单时钟句柄（快速路径）
    int clk_count;                 // 时钟数量

    config_regulators_t config_regulators; // 调压器配置回调
    struct regulator **regulators; // 调压器句柄数组
    int regulator_count;           // 调压器数量（-1 表示未初始化）

    struct icc_path **paths;       // 互联路径句柄
    unsigned int path_count;       // 互联路径数量

    bool enabled;                  // 设备资源是否已配置/使能
    bool is_genpd;                 // 是否属于通用电源域
};
```

全局 OPP 表链表定义于 `drivers/opp/core.c`，行 30：

```c
LIST_HEAD(opp_tables);
DEFINE_MUTEX(opp_table_lock);
```

### 2.2 内部组织结构

```
opp_tables (全局链表，由 opp_table_lock 保护)
│
├── opp_table [device A]
│   ├── dev_list -> [opp_device: devA] -> [opp_device: devA2（共享）]
│   ├── opp_list (按 freq 升序)
│   │   ├── dev_pm_opp [300 MHz, 0.8V]  { available=true }
│   │   ├── dev_pm_opp [600 MHz, 0.9V]  { available=true }
│   │   ├── dev_pm_opp [800 MHz, 1.0V]  { available=true }
│   │   └── dev_pm_opp [1000 MHz, 1.1V] { turbo=true }
│   ├── clk  -> clk_handle
│   └── regulators[] -> regulator_handle
│
└── opp_table [device B]
    ├── dev_list -> [opp_device: devB]
    └── opp_list ...
```

`opp_table` 与 `opp_device` 的关系体现了"OPP 共享"特性：多个物理设备（如同一 SoC 上的多个 CPU cluster）可以指向同一个 OPP 表节点（`opp-shared` DT 属性），此时 `opp_table->dev_list` 中会有多个条目。

### 2.3 设备树 binding：operating-points-v2

OPP v2 binding（`operating-points-v2`）是当前推荐格式。解析入口在 `drivers/opp/of.c`：

```c
// of.c, 行 35
static struct device_node *_opp_of_get_opp_desc_node(struct device_node *np, int index)
{
    return of_parse_phandle(np, "operating-points-v2", index);
}
```

典型设备树示例：

```dts
/* 设备节点通过 phandle 引用 OPP 表 */
gpu: gpu@ff9a0000 {
    compatible = "arm,mali-t860";
    operating-points-v2 = <&gpu_opp_table>;
    /* 单路电源 */
    regulators = <&vdd_gpu>;
};

/* OPP 表节点 */
gpu_opp_table: opp-table-0 {
    compatible = "operating-points-v2";
    opp-shared;          /* 多设备共享同一 OPP 表 */

    opp-200000000 {      /* 节点名称通常包含频率 */
        opp-hz = /bits/ 64 <200000000>;      /* 频率：200 MHz */
        opp-microvolt = <800000 775000 825000>; /* 目标/最小/最大 uV */
        opp-microamp = <250000>;
        clock-latency-ns = <40000>;          /* 切换延迟 40 us */
    };

    opp-400000000 {
        opp-hz = /bits/ 64 <400000000>;
        opp-microvolt = <900000 875000 925000>;
        opp-supported-hw = <0x0F>;           /* 仅特定硬件版本支持 */
        turbo-mode;                          /* 标记为 Turbo OPP */
    };

    opp-600000000 {
        opp-hz = /bits/ 64 <600000000>;
        opp-microvolt = <1000000>;
        required-opps = <&pd_gpu_opp0>;     /* 依赖 GPU 电源域的特定 OPP */
    };
};
```

**主要 DT 属性说明：**

| 属性 | 说明 |
|------|------|
| `opp-hz` | 频率（必须，64-bit 值） |
| `opp-microvolt` | 电压，可为单值或三元组（target/min/max） |
| `opp-microamp` | 最大电流限制 |
| `clock-latency-ns` | 时钟切换延迟（纳秒） |
| `opp-supported-hw` | 硬件版本掩码过滤 |
| `turbo-mode` | 标记为 Turbo 模式 |
| `opp-suspend` | 挂起时使用此 OPP |
| `required-opps` | 依赖的其他设备 OPP（用于 required-opps 联动） |
| `opp-shared` | 表级属性，允许多设备共享同一表 |

### 2.4 OPP 表的创建与管理

#### 分配流程

调用 `dev_pm_opp_of_add_table(dev)` 触发以下链路（`drivers/opp/core.c`，行 1645）：

```
dev_pm_opp_of_add_table(dev)
  └── _add_opp_table_indexed(dev, 0, true)
        ├── mutex_lock(&opp_table_lock)
        ├── _find_opp_table_unlocked(dev)  // 检查是否已存在
        ├── _managed_opp(dev, 0)           // 检查 DT 共享 OPP 表
        ├── _allocate_opp_table(dev, 0)    // 分配新表
        │     ├── kzalloc(opp_table)
        │     ├── mutex_init(&opp_table->lock)
        │     ├── INIT_LIST_HEAD(&opp_table->opp_list)
        │     ├── opp_table->clk = ERR_PTR(-ENODEV)
        │     ├── opp_table->regulator_count = -1
        │     ├── _add_opp_dev(dev, opp_table)
        │     ├── _of_init_opp_table()    // 解析 DT OPP 节点
        │     └── dev_pm_opp_of_find_icc_paths()  // 找互联路径
        └── _update_opp_table_clk()       // 通过 clk_get() 获取时钟句柄
```

关键代码（`core.c`，行 1525-1578）：

```c
static struct opp_table *_allocate_opp_table(struct device *dev, int index)
{
    struct opp_table *opp_table;

    opp_table = kzalloc_obj(*opp_table);
    if (!opp_table)
        return ERR_PTR(-ENOMEM);

    mutex_init(&opp_table->lock);
    INIT_LIST_HEAD(&opp_table->dev_list);
    INIT_LIST_HEAD(&opp_table->lazy);

    opp_table->clk = ERR_PTR(-ENODEV);
    opp_table->regulator_count = -1;  // 标记为未初始化

    opp_dev = _add_opp_dev(dev, opp_table);

    _of_init_opp_table(opp_table, dev, index); // 解析 DT

    BLOCKING_INIT_NOTIFIER_HEAD(&opp_table->head);
    INIT_LIST_HEAD(&opp_table->opp_list);
    kref_init(&opp_table->kref);

    return opp_table;
}
```

`_update_opp_table_clk()` 在 `core.c` 行 1581 处实现了时钟获取逻辑：当设备只有一路时钟时，通过 `clk_get(dev, NULL)` 获取时钟句柄，并自动设置 `opp_table->config_clks = _opp_config_clk_single`（`core.c`，行 1600），`clk_count = 1`。

OPP 表采用 `kref` 引用计数管理生命周期：

- `dev_pm_opp_get_opp_table_ref()` → `kref_get()`
- `dev_pm_opp_put_opp_table()` → `kref_put_mutex()` → `_opp_table_kref_release()`

### 2.5 频率切换流程：dev_pm_opp_set_rate()

`dev_pm_opp_set_rate()` 是 OPP 框架最核心的 API，实现了"通过频率查找 OPP，然后按照升频/降频顺序协调 regulator 和 clk"的完整流程。

源码位于 `drivers/opp/core.c`，行 1413：

```c
int dev_pm_opp_set_rate(struct device *dev, unsigned long target_freq)
{
    struct dev_pm_opp *opp = NULL;
    unsigned long freq = 0, temp_freq;
    bool forced = false;

    struct opp_table *opp_table = _find_opp_table(dev);

    if (target_freq) {
        // 1. 通过 clk_round_rate() 对频率取整
        freq = clk_round_rate(opp_table->clk, target_freq);

        // 2. 查找 >= freq 的最小可用 OPP（ceil 查找）
        temp_freq = freq;
        opp = _find_freq_ceil(opp_table, &temp_freq);

        // 3. 检查是否需要强制切换
        forced = opp_table->current_rate_single_clk != freq;
    }

    return _set_opp(dev, opp_table, opp, &freq, forced);
}
```

`_set_opp()` 实现了完整的切换状态机（`core.c`，行 1297）：

```
_set_opp(dev, opp_table, new_opp, clk_data, forced)
│
├── [special case] opp == NULL → _disable_opp_table()
│
├── _find_current_opp()  // 通过 clk_get_rate() 确定当前 OPP
│
├── scaling_down = _opp_compare_key(old_opp, new_opp)
│     // 比较 rate、bandwidth、level，返回 -1/0/1
│
├── [升频路径: scaling_down == false]
│   ├── 1. _set_required_opps(..., up=true)   // 先设置依赖 OPP（正序）
│   ├── 2. _set_opp_level(dev, opp)           // 设置 performance state
│   ├── 3. _set_opp_bw(opp_table, opp, dev)  // 设置互联带宽
│   ├── 4. config_regulators(old, new, ...)  // 升压（先升压再升频）
│   └── 5. config_clks(dev, opp, ...)        // 升频
│
└── [降频路径: scaling_down == true]
    ├── 1. config_clks(dev, opp, ...)        // 先降频
    ├── 2. config_regulators(old, new, ...)  // 再降压（降频后降压）
    ├── 3. _set_opp_bw(opp_table, opp, dev)  // 降低带宽
    ├── 4. _set_opp_level(dev, opp)
    └── 5. _set_required_opps(..., up=false)  // 最后降低依赖 OPP（逆序）
```

这一顺序设计遵循了经典 DVFS 安全原则：
- **升频时**：先升电压（保证新频率有足够供电余量），再升频率
- **降频时**：先降频率（减小开关功耗），再降电压

核心调试日志（`core.c`，行 1318）：

```c
dev_dbg(dev, "%s: switching OPP: Freq %lu -> %lu Hz, Level %u -> %u, Bw %u -> %u\n",
    __func__, old_opp->rates[0], opp->rates[0], old_opp->level,
    opp->level, old_opp->bandwidth ? old_opp->bandwidth[0].peak : 0,
    opp->bandwidth ? opp->bandwidth[0].peak : 0);
```

#### 单时钟默认实现

当设备只有一路时钟时，OPP 框架会自动设置 `opp_table->config_clks = _opp_config_clk_single`（`core.c`，行 1600），该函数内部调用 `clk_set_rate()` 完成实际的频率设置。

### 2.6 OPP 电压缩放：dev_pm_opp_adjust_voltage()

`dev_pm_opp_adjust_voltage()` 允许在运行时动态修改某个 OPP 的电压范围，不改变频率，通常用于热降频（thermal throttling）场景下降低电压裕量，或在系统确认 SoC 可以在更低电压下稳定运行时节省功耗。

API 声明（`include/linux/pm_opp.h`，行 196）：

```c
int dev_pm_opp_adjust_voltage(struct device *dev, unsigned long freq,
                              unsigned long u_volt,
                              unsigned long u_volt_min,
                              unsigned long u_volt_max);
```

调用此函数后，OPP 框架通过通知链发出 `OPP_EVENT_ADJUST_VOLTAGE` 事件，已订阅该设备 OPP 通知的模块（如 devfreq、cpufreq）可以感知到电压变化并决定是否需要重新评估当前 OPP 的有效性。

通知链事件类型（`include/linux/pm_opp.h`，行 26）：

```c
enum dev_pm_opp_event {
    OPP_EVENT_ADD,              // 新 OPP 加入
    OPP_EVENT_REMOVE,           // OPP 被移除
    OPP_EVENT_ENABLE,           // OPP 被使能
    OPP_EVENT_DISABLE,          // OPP 被禁用
    OPP_EVENT_ADJUST_VOLTAGE,   // 电压参数被调整
};
```

### 2.7 OPP 查找接口

`include/linux/pm_opp.h` 提供了丰富的 OPP 查找 API，分为精确查找、向上取整（ceil）、向下取整（floor）三类：

```
频率查找：
  dev_pm_opp_find_freq_exact()      // 精确匹配频率
  dev_pm_opp_find_freq_ceil()       // 查找 >= freq 的最小 OPP
  dev_pm_opp_find_freq_floor()      // 查找 <= freq 的最大 OPP
  dev_pm_opp_find_freq_ceil_indexed() // 多时钟场景，指定 clk 索引

级别查找（performance level）：
  dev_pm_opp_find_level_exact()
  dev_pm_opp_find_level_ceil()
  dev_pm_opp_find_level_floor()

带宽查找：
  dev_pm_opp_find_bw_ceil()
  dev_pm_opp_find_bw_floor()

复合键查找：
  dev_pm_opp_find_key_exact()       // 同时匹配 freq/level/bw
```

所有返回 `dev_pm_opp *` 的函数在返回前都会对 OPP 进行 `kref_get()`，调用者**必须**在使用完毕后调用 `dev_pm_opp_put()` 释放引用，否则会导致内存泄漏。内核提供了作用域宏简化这一操作（`include/linux/pm_opp.h`，行 615）：

```c
DEFINE_FREE(put_opp, struct dev_pm_opp *, if (!IS_ERR_OR_NULL(_T)) dev_pm_opp_put(_T))
```

使用示例：

```c
struct dev_pm_opp *opp __free(put_opp) =
    dev_pm_opp_find_freq_ceil(dev, &freq);
// 离开作用域时自动调用 dev_pm_opp_put(opp)
```

---

## 3. devfreq 框架

### 3.1 核心数据结构

#### 3.1.1 `struct devfreq`

定义于 `include/linux/devfreq.h`，行 184，是 devfreq 实例的核心对象：

```c
struct devfreq {
    struct list_head node;         // 注册到全局 devfreq_list

    struct mutex lock;             // 保护整个结构的互斥锁
    struct device dev;             // 内嵌的设备对象（parent = 受管设备）
    struct devfreq_dev_profile *profile;  // 驱动提供的 profile
    const struct devfreq_governor *governor; // 当前 governor
    struct opp_table *opp_table;   // 受管设备的 OPP 表引用

    struct notifier_block nb;      // 订阅 OPP 变更通知
    struct delayed_work work;      // 定时监控的延迟工作队列

    unsigned long *freq_table;     // 频率表（从 OPP 表构建）
    unsigned int max_state;        // 频率表中的状态数量

    unsigned long previous_freq;   // 上一次设置的频率
    struct devfreq_dev_status last_status; // 上次获取的设备状态

    void *data;                    // 驱动私有数据（传给 governor）
    void *governor_data;           // governor 私有数据

    struct dev_pm_qos_request user_min_freq_req; // sysfs 用户最小频率
    struct dev_pm_qos_request user_max_freq_req; // sysfs 用户最大频率
    unsigned long scaling_min_freq; // OPP 约束的最小频率
    unsigned long scaling_max_freq; // OPP 约束的最大频率
    bool stop_polling;              // 是否停止轮询

    unsigned long suspend_freq;    // 挂起时的目标频率
    unsigned long resume_freq;     // 恢复时使用的频率
    atomic_t suspend_count;        // 挂起嵌套计数

    struct devfreq_stats stats;    // 状态统计（时间、转换次数）
    struct srcu_notifier_head transition_notifier_list; // 频率转换通知链
    struct thermal_cooling_device *cdev; // 热管理冷却设备（可选）

    struct notifier_block nb_min;  // 订阅 QoS min_freq 变更
    struct notifier_block nb_max;  // 订阅 QoS max_freq 变更
};
```

#### 3.1.2 `struct devfreq_dev_profile`

由驱动提供，描述设备能力，定义于 `include/linux/devfreq.h`，行 109：

```c
struct devfreq_dev_profile {
    unsigned long initial_freq;    // 初始工作频率
    unsigned int polling_ms;       // 轮询间隔（ms），0 禁止轮询
    enum devfreq_timer timer;      // DEFERRABLE 或 DELAYED

    // 核心回调：设置新频率
    int (*target)(struct device *dev, unsigned long *freq, u32 flags);

    // 获取设备当前负载统计
    int (*get_dev_status)(struct device *dev, struct devfreq_dev_status *stat);

    // 获取设备当前实际频率
    int (*get_cur_freq)(struct device *dev, unsigned long *freq);

    // 设备从 devfreq 框架移除时的清理回调
    void (*exit)(struct device *dev);

    // 可选：驱动预先提供的频率表
    unsigned long *freq_table;
    unsigned int max_state;

    bool is_cooling_device;        // 是否注册为热管理冷却设备
    const struct attribute_group **dev_groups; // 设备专用 sysfs 属性组
};
```

#### 3.1.3 `struct devfreq_dev_status`

governor 用于获取设备负载信息，定义于 `include/linux/devfreq.h`，行 59：

```c
struct devfreq_dev_status {
    unsigned long total_time;      // 采样周期总时间
    unsigned long busy_time;       // 采样周期内设备忙碌时间
    unsigned long current_frequency; // 当前工作频率
    void *private_data;            // governor 与驱动的私有数据通道
};
```

负载比 = `busy_time / total_time`，这是 simple_ondemand governor 判断是否需要升频的核心指标。

#### 3.1.4 `struct devfreq_governor`

定义于 `include/linux/devfreq-governor.h`，行 67：

```c
struct devfreq_governor {
    struct list_head node;          // 注册到全局 devfreq_governor_list

    const char name[DEVFREQ_NAME_LEN];  // governor 名称（最长 16 字节）
    const u64 attrs;                // 支持的 sysfs 属性标志
    const u64 flags;                // 特性标志（IMMUTABLE/IRQ_DRIVEN）

    // 核心决策函数：根据当前状态计算目标频率
    int (*get_target_freq)(struct devfreq *this, unsigned long *freq);

    // 事件处理：START/STOP/UPDATE_INTERVAL/SUSPEND/RESUME
    int (*event_handler)(struct devfreq *devfreq,
                         unsigned int event, void *data);
};
```

Governor 事件（`include/linux/devfreq-governor.h`，行 21）：

```c
#define DEVFREQ_GOV_START             0x1  // governor 被激活
#define DEVFREQ_GOV_STOP              0x2  // governor 被停止
#define DEVFREQ_GOV_UPDATE_INTERVAL   0x3  // 轮询间隔变更
#define DEVFREQ_GOV_SUSPEND           0x4  // 设备挂起
#define DEVFREQ_GOV_RESUME            0x5  // 设备恢复
```

#### 3.1.5 `struct devfreq_stats`

定义于 `include/linux/devfreq.h`，行 135，用于记录设备频率状态统计：

```c
struct devfreq_stats {
    unsigned int total_trans;      // 总频率转换次数
    unsigned int *trans_table;     // 转换矩阵（max_state x max_state）
    u64 *time_in_state;            // 各频率状态下的累积时间（jiffies）
    u64 last_update;               // 最后一次统计更新时间
};
```

`trans_table` 是一个二维矩阵，`trans_table[from_lev * max_state + to_lev]` 记录了从频率级别 `from_lev` 跳转到 `to_lev` 的次数，实现于 `devfreq_update_status()`（`devfreq.c`，行 213）。

### 3.2 Governor 机制

所有 governor 通过 `devfreq_add_governor()` 注册到全局链表 `devfreq_governor_list`：

```c
// devfreq.c, 行 50
static LIST_HEAD(devfreq_governor_list);
static LIST_HEAD(devfreq_list);
static DEFINE_MUTEX(devfreq_list_lock);
```

查找 governor 的核心函数（`devfreq.c`，行 259）：

```c
static struct devfreq_governor *find_devfreq_governor(const char *name)
{
    struct devfreq_governor *tmp_governor;

    lockdep_assert_held(&devfreq_list_lock);

    list_for_each_entry(tmp_governor, &devfreq_governor_list, node) {
        if (!strncmp(tmp_governor->name, name, DEVFREQ_NAME_LEN))
            return tmp_governor;
    }

    return ERR_PTR(-ENODEV);
}
```

当 governor 模块未加载时，`try_then_request_governor()` 会自动调用 `request_module()` 触发模块自动加载（`devfreq.c`，行 289）：

```c
static struct devfreq_governor *try_then_request_governor(const char *name)
{
    governor = find_devfreq_governor(name);
    if (IS_ERR(governor)) {
        mutex_unlock(&devfreq_list_lock);

        if (!strncmp(name, DEVFREQ_GOV_SIMPLE_ONDEMAND, DEVFREQ_NAME_LEN))
            err = request_module("governor_%s", "simpleondemand");
        else
            err = request_module("governor_%s", name);

        mutex_lock(&devfreq_list_lock);
        governor = find_devfreq_governor(name);
    }
    return governor;
}
```

注意 `simple_ondemand` 是特殊处理的，模块名是 `governor_simpleondemand`（去掉下划线），其余 governor 模块名是 `governor_<name>`。

### 3.3 devfreq_add_device() 注册流程

`devfreq_add_device()` 是驱动向 devfreq 框架注册设备的入口，源码位于 `drivers/devfreq/devfreq.c`，行 800。完整流程如下：

```
devfreq_add_device(dev, profile, governor_name, data)
│
├── [检查] find_device_devfreq(dev) → 确保设备未重复注册
│
├── kzalloc(struct devfreq)           // 分配 devfreq 实例
│
├── [初始化基本字段]
│   ├── devfreq->dev.parent = dev
│   ├── devfreq->dev.class = devfreq_class
│   ├── devfreq->profile = profile
│   ├── devfreq->previous_freq = profile->initial_freq
│   └── devfreq->nb.notifier_call = devfreq_notifier_call  // 订阅 OPP 通知
│
├── [构建频率表]
│   ├── if (profile->freq_table) → 直接使用驱动提供的频率表
│   └── else → set_freq_table(devfreq)
│         └── dev_pm_opp_get_opp_count() + dev_pm_opp_find_freq_ceil_indexed()
│               // 从 OPP 表自动构建升序频率表
│
├── [初始化频率范围]
│   ├── devfreq->scaling_min_freq = find_available_min_freq(devfreq)
│   └── devfreq->scaling_max_freq = find_available_max_freq(devfreq)
│
├── devfreq->suspend_freq = dev_pm_opp_get_suspend_opp_freq(dev)
├── devfreq->opp_table = dev_pm_opp_get_opp_table(dev)
│
├── device_register(&devfreq->dev)    // 注册到 sysfs
│
├── [分配统计表]
│   ├── stats.trans_table (max_state × max_state 矩阵)
│   └── stats.time_in_state (max_state 个时间槽)
│
├── [注册 PM QoS]
│   ├── dev_pm_qos_add_request(min_freq, 0)
│   ├── dev_pm_qos_add_request(max_freq, PM_QOS_DEFAULT)
│   ├── dev_pm_qos_add_notifier(nb_min, MIN_FREQUENCY)
│   └── dev_pm_qos_add_notifier(nb_max, MAX_FREQUENCY)
│
├── [选择并启动 governor]
│   ├── try_then_request_governor(governor_name)
│   │     └── find_devfreq_governor() 或 request_module("governor_xxx")
│   ├── devfreq->governor = governor
│   └── governor->event_handler(devfreq, DEVFREQ_GOV_START, NULL)
│
├── create_sysfs_files(devfreq, governor)
├── list_add(&devfreq->node, &devfreq_list)
│
└── [可选] devfreq_cooling_em_register()  // 注册为热管理冷却设备
```

关键代码片段（`devfreq.c`，行 951-963）：

```c
devfreq->governor = governor;
err = devfreq->governor->event_handler(devfreq, DEVFREQ_GOV_START, NULL);
if (err) {
    dev_err_probe(dev, err,
        "%s: Unable to start governor for the device\n", __func__);
    goto err_init;
}
create_sysfs_files(devfreq, devfreq->governor);
list_add(&devfreq->node, &devfreq_list);
```

### 3.4 负载监控：devfreq_monitor 机制

devfreq 使用工作队列（workqueue）实现周期性的负载采样，核心是 `devfreq_monitor()` 函数（`devfreq.c`，行 450）：

```c
static void devfreq_monitor(struct work_struct *work)
{
    int err;
    struct devfreq *devfreq = container_of(work, struct devfreq, work.work);

    mutex_lock(&devfreq->lock);
    err = update_devfreq(devfreq);       // 1. 评估负载并调频
    if (err)
        dev_err(&devfreq->dev, "dvfs failed with (%d) error\n", err);

    if (devfreq->stop_polling)
        goto out;

    // 2. 重新调度下次采样
    queue_delayed_work(devfreq_wq, &devfreq->work,
                       msecs_to_jiffies(devfreq->profile->polling_ms));
out:
    mutex_unlock(&devfreq->lock);
    trace_devfreq_monitor(devfreq);      // 3. 输出 trace 事件
}
```

监控生命周期管理（`devfreq.c`，行 482-604）：

```
devfreq_monitor_start(devfreq)          -- governor START 时调用
  ├── [检查] IS_SUPPORTED_FLAG(IRQ_DRIVEN) → IRQ 驱动模式不需要轮询
  ├── INIT_DEFERRABLE_WORK 或 INIT_DELAYED_WORK
  └── queue_delayed_work(polling_ms)    -- 启动首次采样

devfreq_monitor_stop(devfreq)           -- governor STOP 时调用
  └── cancel_delayed_work_sync()        -- 同步取消，等待当前任务完成

devfreq_monitor_suspend(devfreq)        -- 设备挂起时调用
  ├── devfreq_update_status()           -- 记录最终状态统计
  └── cancel_delayed_work_sync()

devfreq_monitor_resume(devfreq)         -- 设备恢复时调用
  └── queue_delayed_work(polling_ms)    -- 重新启动监控
```

**定时器类型**（`include/linux/devfreq.h`，行 33）：

- `DEVFREQ_TIMER_DEFERRABLE`：可延迟定时器，系统空闲时不会唤醒 CPU，节省功耗
- `DEVFREQ_TIMER_DELAYED`：普通延迟工作，到期必须执行

全局工作队列定义（`devfreq.c`，行 47）：

```c
static struct workqueue_struct *devfreq_wq;
```

### 3.5 update_devfreq() 调频流程

`update_devfreq()` 是 governor 和 devfreq 核心的核心调频触发点（`devfreq.c`，行 439）：

```c
int update_devfreq(struct devfreq *devfreq)
{
    return devfreq_update_target(devfreq, 0L);
}
```

`devfreq_update_target()` 完整实现（`devfreq.c`，行 400）：

```
devfreq_update_target(devfreq, freq)
│
├── governor->get_target_freq(devfreq, &freq)  // 1. governor 决策目标频率
│
├── devfreq_get_freq_range(devfreq, &min, &max)
│     ├── 从 freq_table 获取基础范围
│     ├── 叠加 PM QoS 约束（DEV_PM_QOS_MIN/MAX_FREQUENCY）
│     └── 叠加 scaling_min/max_freq（OPP 可用范围）
│
├── freq = clamp(freq, min_freq, max_freq)    // 2. 限频处理
│
└── devfreq_set_target(devfreq, freq, flags)
      ├── profile->get_cur_freq()            // 获取当前实际频率
      ├── devfreq_notify_transition(PRECHANGE)  // 3. 通知频率变更前
      ├── profile->target(dev, &new_freq, flags) // 4. 调用驱动设置频率
      ├── trace_devfreq_frequency(new_freq, cur_freq)  // 5. trace 事件
      ├── devfreq_notify_transition(POSTCHANGE) // 6. 通知频率变更后
      ├── devfreq_update_status(devfreq, new_freq) // 7. 更新统计
      └── devfreq->previous_freq = new_freq   // 8. 记录当前频率
```

`devfreq_get_freq_range()` 中的频率范围合并逻辑（`devfreq.c`，行 122）：

```c
void devfreq_get_freq_range(struct devfreq *devfreq,
                            unsigned long *min_freq, unsigned long *max_freq)
{
    // 1. 从 freq_table 取基础范围（支持升序/降序两种排列）
    if (freq_table[0] < freq_table[devfreq->max_state - 1]) {
        *min_freq = freq_table[0];
        *max_freq = freq_table[devfreq->max_state - 1];
    } else {
        *min_freq = freq_table[devfreq->max_state - 1];
        *max_freq = freq_table[0];
    }

    // 2. 叠加 PM QoS 约束
    qos_min_freq = dev_pm_qos_read_value(devfreq->dev.parent, DEV_PM_QOS_MIN_FREQUENCY);
    qos_max_freq = dev_pm_qos_read_value(devfreq->dev.parent, DEV_PM_QOS_MAX_FREQUENCY);
    *min_freq = max(*min_freq, (unsigned long)HZ_PER_KHZ * qos_min_freq);
    if (qos_max_freq != PM_QOS_MAX_FREQUENCY_DEFAULT_VALUE)
        *max_freq = min(*max_freq, (unsigned long)HZ_PER_KHZ * qos_max_freq);

    // 3. 叠加 OPP scaling 范围
    *max_freq = clamp(*max_freq, devfreq->scaling_min_freq, devfreq->scaling_max_freq);
    *min_freq = clamp(*min_freq, devfreq->scaling_min_freq, *max_freq);
}
```

`devfreq_set_target()` 的频率转换通知使用 SRCU（Sleepable Read-Copy-Update）通知链（`devfreq.c`，行 344），保证通知链调用过程中可以睡眠，而注册/注销通知者时不会阻塞读取者：

```c
static int devfreq_notify_transition(struct devfreq *devfreq,
        struct devfreq_freqs *freqs, unsigned int state)
{
    switch (state) {
    case DEVFREQ_PRECHANGE:
        srcu_notifier_call_chain(&devfreq->transition_notifier_list,
                DEVFREQ_PRECHANGE, freqs);
        break;
    case DEVFREQ_POSTCHANGE:
        srcu_notifier_call_chain(&devfreq->transition_notifier_list,
                DEVFREQ_POSTCHANGE, freqs);
        break;
    }
    return 0;
}
```

### 3.6 PM QoS 集成

devfreq 通过 PM QoS 机制接受来自其他子系统（热管理、用户空间等）的频率约束请求：

- `DEV_PM_QOS_MIN_FREQUENCY`：最小频率约束（kHz）
- `DEV_PM_QOS_MAX_FREQUENCY`：最大频率约束（kHz）

当 PM QoS 值变更时，`qos_min_notifier_call()` / `qos_max_notifier_call()` 被触发，进而调用 `update_devfreq()` 重新评估并切换频率（`devfreq.c`，行 699）：

```c
static int qos_notifier_call(struct devfreq *devfreq)
{
    int err;
    mutex_lock(&devfreq->lock);
    err = update_devfreq(devfreq);
    mutex_unlock(&devfreq->lock);
    return NOTIFY_OK;
}

static int qos_min_notifier_call(struct notifier_block *nb,
                                 unsigned long val, void *ptr)
{
    return qos_notifier_call(container_of(nb, struct devfreq, nb_min));
}
```

OPP 通知（`devfreq.c`，行 665）：

```c
static int devfreq_notifier_call(struct notifier_block *nb,
                                 unsigned long type, void *devp)
{
    struct devfreq *devfreq = container_of(nb, struct devfreq, nb);

    mutex_lock(&devfreq->lock);
    devfreq->scaling_min_freq = find_available_min_freq(devfreq);
    devfreq->scaling_max_freq = find_available_max_freq(devfreq);
    err = update_devfreq(devfreq);
    mutex_unlock(&devfreq->lock);
    return NOTIFY_OK;
}
```

当 OPP 表中某个 OPP 被 enable/disable 时，此通知回调被触发，自动更新 `scaling_min/max_freq` 并重新调频。

---

## 4. Governor 详解

### 4.1 simple_ondemand

**文件**：`drivers/devfreq/governor_simpleondemand.c`

最常用的 governor，基于设备负载百分比动态选择频率。

**默认参数**（行 16-17）：

```c
#define DFSO_UPTHRESHOLD    (90)    // 负载超过 90% 时升至最高频
#define DFSO_DOWNDIFFERENTIAL (5)   // 下调差分：低于 (90-5)% 开始降频
```

**决策算法**（行 18-85）：

```
devfreq_simple_ondemand_func(df, &freq)
│
├── devfreq_update_stats(df)         // 调用 get_dev_status() 刷新 busy/total
│
├── if (total_time == 0) → freq = MAX  // 避免除零，保守选择最高频
│
├── [溢出保护] busy_time/total_time >= (1<<24) → 右移 7 位缩减
│
├── if (busy_time * 100 > total_time * upthreshold)
│   └── freq = DEVFREQ_MAX_FREQ (ULONG_MAX)  // 负载 > 90%：拉满
│
├── if (busy_time * 100 > total_time * (upthreshold - downdifferential))
│   └── freq = current_frequency              // 85% ~ 90%：维持当前
│
└── else (负载 < 85%)
    └── freq = (busy_time * current_freq / total_time)
              * 100 / (upthreshold - downdifferential/2)
              // 目标频率 = 按负载比例缩放的频率
```

核心计算（行 77-82）：

```c
a = stat->busy_time;
a *= stat->current_frequency;
b = div_u64(a, stat->total_time);          // b = 归一化负载频率
b *= 100;
b = div_u64(b, (dfso_upthreshold - dfso_downdifferential / 2));
*freq = (unsigned long) b;
```

**Governor 注册**（行 118-124）：

```c
static struct devfreq_governor devfreq_simple_ondemand = {
    .name = DEVFREQ_GOV_SIMPLE_ONDEMAND,   // "simple_ondemand"
    .attrs = DEVFREQ_GOV_ATTR_POLLING_INTERVAL | DEVFREQ_GOV_ATTR_TIMER,
    .get_target_freq = devfreq_simple_ondemand_func,
    .event_handler = devfreq_simple_ondemand_handler,
};
```

`DEVFREQ_GOV_ATTR_POLLING_INTERVAL | DEVFREQ_GOV_ATTR_TIMER` 表示该 governor 支持通过 sysfs 调整轮询间隔和定时器类型。

**事件处理器**（行 87-116）：

```c
static int devfreq_simple_ondemand_handler(struct devfreq *devfreq,
                            unsigned int event, void *data)
{
    switch (event) {
    case DEVFREQ_GOV_START:
        devfreq_monitor_start(devfreq);
        break;
    case DEVFREQ_GOV_STOP:
        devfreq_monitor_stop(devfreq);
        break;
    case DEVFREQ_GOV_UPDATE_INTERVAL:
        devfreq_update_interval(devfreq, (unsigned int *)data);
        break;
    case DEVFREQ_GOV_SUSPEND:
        devfreq_monitor_suspend(devfreq);
        break;
    case DEVFREQ_GOV_RESUME:
        devfreq_monitor_resume(devfreq);
        break;
    }
    return 0;
}
```

### 4.2 performance

**文件**：`drivers/devfreq/governor_performance.c`

最简单的 governor，始终返回最高频率（`DEVFREQ_MAX_FREQ = ULONG_MAX`）。适用于对性能要求绝对优先、不考虑功耗的场景：

```c
static int devfreq_performance_func(struct devfreq *df, unsigned long *freq)
{
    *freq = DEVFREQ_MAX_FREQ;
    return 0;
}
```

### 4.3 powersave

**文件**：`drivers/devfreq/governor_powersave.c`

始终返回最低频率（`DEVFREQ_MIN_FREQ = 0`，由 devfreq 框架解释为 scaling_min_freq）：

```c
static int devfreq_powersave_func(struct devfreq *df, unsigned long *freq)
{
    *freq = DEVFREQ_MIN_FREQ;
    return 0;
}
```

### 4.4 userspace

**文件**：`drivers/devfreq/governor_userspace.c`

允许用户空间通过 sysfs 手动设置频率。内部维护一个 `userspace_data` 结构：

```c
struct userspace_data {
    unsigned long user_frequency;  // 用户指定的目标频率
    bool valid;                    // 是否已设置过有效频率
};
```

通过 sysfs 属性 `userspace/set_freq` 写入频率值，立即触发 `update_devfreq(devfreq)`。

**主要特点**：
- 不启动轮询定时器（无 `devfreq_monitor_start` 调用）
- 仅在用户写入新频率时才触发调频
- 适合开发调试场景，或有外部策略引擎控制的场景

### 4.5 passive

**文件**：`drivers/devfreq/governor_passive.c`

passive governor 不独立决策频率，而是"跟随"父设备（parent devfreq 或 cpufreq）的频率变化，按比例或通过 required-opps 映射到子设备的频率。

**数据结构**（`include/linux/devfreq.h`，行 328）：

```c
struct devfreq_passive_data {
    struct devfreq *parent;          // 父 devfreq 实例
    int (*get_target_freq)(struct devfreq *this, unsigned long *freq); // 自定义映射
    enum devfreq_parent_dev_type parent_type;  // DEVFREQ_PARENT_DEV 或 CPUFREQ_PARENT_DEV
    struct devfreq *this;            // 自身 devfreq 实例（框架填充）
    struct notifier_block nb;        // 订阅父设备通知
    struct list_head cpu_data_list;  // CPU 频率数据列表（cpufreq 父设备时用）
};
```

**频率映射策略**（`governor_passive.c`，行 75-99）：

```
get_target_freq_by_required_opp(p_dev, p_opp_table, opp_table, &freq)
│
├── devfreq_recommended_opp(p_dev, freq, 0)  // 在父 OPP 表中查 OPP
├── dev_pm_opp_xlate_required_opp(p_table, child_table, p_opp)
│     // 通过 required-opps DT 关联，将父 OPP 映射为子 OPP
└── return dev_pm_opp_get_freq(child_opp)
```

若 required-opps 未配置，则使用频率插值方法（`governor_passive.c`，行 140-150）：

```c
cpu_percent = ((cpu_cur - cpu_min) * 100) / (cpu_max - cpu_min);
freq = dev_min + mult_frac(dev_max - dev_min, cpu_percent, 100);
```

**关键标志**（`governor_passive.c`，行 451）：

```c
static struct devfreq_governor devfreq_passive = {
    .name = DEVFREQ_GOV_PASSIVE,
    .flags = DEVFREQ_GOV_FLAG_IMMUTABLE,  // 不允许运行时切换到其他 governor
    ...
};
```

`DEVFREQ_GOV_FLAG_IMMUTABLE` 保证了 passive 设备不会被意外切换到 simple_ondemand 等独立决策的 governor。

**事件处理流程**（`governor_passive.c`，行 417-447）：

```
DEVFREQ_GOV_START:
  DEVFREQ_PARENT_DEV → devfreq_passive_register_notifier(parent, nb, TRANSITION)
  CPUFREQ_PARENT_DEV → cpufreq_passive_register_notifier(CPUFREQ_TRANSITION)

父设备频率变更时：
  devfreq_passive_notifier_call(nb, event, freqs)
    ├── DEVFREQ_PRECHANGE + 父设备降频 → 子设备立即降频（先降慢的）
    └── DEVFREQ_POSTCHANGE + 父设备升频 → 子设备升频（父先升，子再升）
```

这种前/后通知的时序处理确保了父子设备调频的安全顺序。

---

## 5. OPP 与 devfreq 的协同

### 5.1 OPP 通知驱动 devfreq 重评估

```
OPP 状态变更（enable/disable/adjust_voltage）
  └── blocking_notifier_call_chain(&opp_table->head, event, opp)
        └── devfreq->nb.notifier_call (= devfreq_notifier_call)
              ├── 更新 scaling_min/max_freq（OPP 可用范围变化）
              └── update_devfreq()  // 触发重新评估
```

### 5.2 devfreq 使用 OPP API 查找频率

`devfreq_recommended_opp()` 是连接 devfreq 与 OPP 框架的关键桥接函数（`devfreq.c`）：

```c
struct dev_pm_opp *devfreq_recommended_opp(struct device *dev,
                                           unsigned long *freq, u32 flags)
{
    if (flags & DEVFREQ_FLAG_LEAST_UPPER_BOUND)
        return dev_pm_opp_find_freq_floor(dev, freq); // GLB: <= freq
    else
        return dev_pm_opp_find_freq_ceil(dev, freq);  // LUB: >= freq
}
```

驱动在 `profile->target()` 中典型用法：

```c
int my_dev_target(struct device *dev, unsigned long *freq, u32 flags)
{
    struct dev_pm_opp *opp;

    opp = devfreq_recommended_opp(dev, freq, flags);
    if (IS_ERR(opp))
        return PTR_ERR(opp);

    target_volt = dev_pm_opp_get_voltage(opp);
    target_rate = dev_pm_opp_get_freq(opp);
    dev_pm_opp_put(opp);

    // 实际调频调压由驱动自行实现（或直接调用 dev_pm_opp_set_rate()）
    return my_set_freq_volt(dev, target_rate, target_volt);
}
```

### 5.3 频率表构建

`set_freq_table()` 在注册时从 OPP 表自动构建频率表（`devfreq.c`，行 176-206）：

```c
static int set_freq_table(struct devfreq *devfreq)
{
    count = dev_pm_opp_get_opp_count(devfreq->dev.parent);
    devfreq->max_state = count;
    devfreq->freq_table = devm_kcalloc(..., count, sizeof(*devfreq->freq_table), ...);

    for (i = 0, freq = 0; i < count; i++, freq++) {
        opp = dev_pm_opp_find_freq_ceil_indexed(devfreq->dev.parent, &freq, 0);
        dev_pm_opp_put(opp);
        devfreq->freq_table[i] = freq;  // 保存频率值
    }
    return 0;
}
```

### 5.4 协作关系图

```
    +------------------+     OPP 通知      +-------------------+
    |   OPP Framework  |<----------------->|  devfreq Framework |
    |                  |                   |                   |
    | opp_table        |  set_freq_table() |  devfreq          |
    |  opp_list ------>|<--- freq table ---|   freq_table[]    |
    |  [300M, 0.8V]    |                   |   governor        |
    |  [600M, 0.9V]    |  recommend_opp()  |   profile         |
    |  [800M, 1.0V]    |<------------------|                   |
    +------------------+                   +-------------------+
           |                                        |
     clk_set_rate()                         target(dev, freq)
     regulator_set_voltage()                get_dev_status()
           |                                        |
    +------------------+                   +-------------------+
    |   Clock Driver   |                   |  Device Driver    |
    +------------------+                   +-------------------+
```

---

## 6. 典型驱动案例

### 6.1 RK3399 DRAM devfreq（rk3399_dmc）

**文件**：`drivers/devfreq/rk3399_dmc.c`

RK3399 的 DRAM 频率控制器是 devfreq 在 DRAM 场景的典型实现，涉及 ATF（ARM Trusted Firmware）交互。

**驱动结构**（行 40-68）：

```c
struct rk3399_dmcfreq {
    struct device *dev;
    struct devfreq *devfreq;
    struct devfreq_dev_profile profile;
    struct devfreq_simple_ondemand_data ondemand_data;
    struct clk *dmc_clk;
    struct devfreq_event_dev *edev;     // devfreq 事件设备（硬件性能计数器）
    struct mutex lock;
    struct regulator *vdd_center;       // DRAM 核心电压
    unsigned long rate, target_rate;
    unsigned long volt, target_volt;
    // ODT/功耗控制参数...
};
```

**target 回调核心逻辑**（行 70-100）：

```c
static int rk3399_dmcfreq_target(struct device *dev, unsigned long *freq, u32 flags)
{
    // 1. 通过 OPP API 查找目标 OPP
    opp = devfreq_recommended_opp(dev, freq, flags);
    target_rate = dev_pm_opp_get_freq(opp);
    target_volt = dev_pm_opp_get_voltage(opp);
    dev_pm_opp_put(opp);

    if (dmcfreq->rate == target_rate)
        return 0;

    // 2. 通过 ARM SMC 调用 ATF 实现 DRAM 参数切换
    // 3. 手动控制 regulator 升压/降压
    // 4. 调用 clk_set_rate() 设置 DRAM 时钟
}
```

**特点**：
- 使用 `simple_ondemand` governor，`upthreshold` 默认 90%
- 通过 `devfreq_event_dev`（硬件总线利用率计数器）获取负载
- DRAM 时序调整需要通过 ARM SMC 陷入 EL3（ATF）执行，内核无法直接访问 DRAM 控制器寄存器

### 6.2 Exynos Bus devfreq

**文件**：`drivers/devfreq/exynos-bus.c`

Exynos 系列 SoC 总线频率管理的通用驱动，支持 simple_ondemand 和 passive 两种 governor。

**驱动结构**（行 25-39）：

```c
struct exynos_bus {
    struct device *dev;
    struct devfreq *devfreq;
    struct devfreq_event_dev **edev;  // 可能有多个事件设备
    unsigned int edev_count;
    int opp_token;                    // OPP 配置 token
    struct clk *clk;
    unsigned int ratio;               // 采样饱和比（默认 40%）
};
```

**target 实现**（行 93-100）：

```c
static int exynos_bus_target(struct device *dev, unsigned long *freq, u32 flags)
{
    new_opp = devfreq_recommended_opp(dev, freq, flags);
    // 通过 dev_pm_opp_set_opp() 让 OPP 框架统一处理 clk+regulator
    ret = dev_pm_opp_set_opp(dev, new_opp);
    dev_pm_opp_put(new_opp);
    return ret;
}
```

直接使用 `dev_pm_opp_set_opp()` 而不是手动分别调用 clk/regulator，更加简洁，并且能自动享受 OPP 框架的升降频安全顺序保证。

---

## 7. sysfs 接口与调试

### 7.1 devfreq sysfs

每个注册的 devfreq 设备在 `/sys/class/devfreq/<device>/` 下提供：

```
/sys/class/devfreq/<device>/
├── governor              # 当前 governor 名称（可写，切换 governor）
├── available_governors   # 系统中已注册的所有 governor
├── cur_freq              # 当前频率（Hz）
├── target_freq           # 目标频率（Hz）
├── min_freq              # 最小频率限制（可写，PM QoS 请求）
├── max_freq              # 最大频率限制（可写，PM QoS 请求）
├── available_frequencies # OPP 表中所有可用频率
├── polling_interval      # 轮询间隔（ms，支持的 governor 可写）
├── timer                 # 定时器类型（deferrable/delayed）
├── trans_stat            # 频率转换统计矩阵
│                         # 行/列为频率级别，值为转换次数
└── time_in_state         # 各频率级别的累计时间（ms）
```

对于 userspace governor，还额外提供：

```
/sys/class/devfreq/<device>/userspace/
└── set_freq              # 可写，设置目标频率
```

### 7.2 OPP debugfs

若启用 `CONFIG_DEBUG_FS`，OPP 框架在 `/sys/kernel/debug/opp/` 提供详细信息：

```
/sys/kernel/debug/opp/<device>/
├── opp_summary           # 所有 OPP 的摘要（频率、电压、状态）
└── opp_table             # OPP 表详情
```

### 7.3 trace 事件

devfreq 提供两类 tracepoint（`include/trace/events/devfreq.h`）：

- `devfreq_frequency`：每次频率变更时触发，记录新旧频率
- `devfreq_monitor`：每次监控周期触发，记录负载统计

使用方法：

```bash
# 开启 devfreq trace
echo 1 > /sys/kernel/debug/tracing/events/devfreq/enable
cat /sys/kernel/debug/tracing/trace
```

---

## 8. 锁机制与并发

### 8.1 OPP 框架的锁层次

```
opp_table_lock (全局 mutex)      -- 保护 opp_tables 全局链表
  └── opp_table->lock (per-table mutex) -- 保护单个表的 opp_list 和 dev_list
```

**opp_tables_busy 标志**（`core.c`，行 35）：

OPP 核心采用了一种特殊的并发控制方式来避免在 `opp_table_lock` 持锁期间调用可能导致死锁的子系统（debugfs、interconnect、clk 框架）：

```c
// core.c, 行 1645-1693
struct opp_table *_add_opp_table_indexed(...)
{
again:
    mutex_lock(&opp_table_lock);
    opp_table = _find_opp_table_unlocked(dev);
    if (!IS_ERR(opp_table)) goto unlock;

    if (unlikely(opp_tables_busy)) {  // 另一个创建者正在执行
        mutex_unlock(&opp_table_lock);
        cpu_relax();
        goto again;  // 自旋等待
    }

    opp_tables_busy = true;
    // 找共享 OPP 表或分配新表
    mutex_unlock(&opp_table_lock);  // 释放锁，避免死锁
    // ... 执行耗时操作 ...
    mutex_lock(&opp_table_lock);
    opp_tables_busy = false;
unlock:
    mutex_unlock(&opp_table_lock);
}
```

### 8.2 devfreq 的锁保护

```
devfreq_list_lock (全局 mutex)  -- 保护 devfreq_list 和 devfreq_governor_list
devfreq->lock (per-devfreq mutex) -- 保护 devfreq 实例所有字段
```

规则：
- governor 的回调函数在 `devfreq->lock` 持锁状态下被调用（`devfreq-governor.h` 注释）
- `devfreq_monitor()` 在持 `devfreq->lock` 的情况下调用 `update_devfreq()`
- passive governor 使用 `mutex_lock_nested(&devfreq->lock, SINGLE_DEPTH_NESTING)` 避免死锁警告（父子设备存在嵌套锁场景）

### 8.3 OPP 引用计数

```
opp_table：kref（通过 kref_put_mutex 与 opp_table_lock 配合）
dev_pm_opp：kref（通过 kref_put_mutex 与 opp_table->lock 配合）
```

OPP 释放时的注意事项（`core.c` 注释，行 1851）：

```
/* Can't call dev_pm_opp_put() from under the lock as debugfs removal
 * needs to happen lock less to avoid circular dependency issues. */
```

---

## 9. 整体架构图

### 9.1 OPP 框架内部架构

```
                    +--------------------------------------------+
                    |           OPP Framework                    |
                    |                                            |
  DT (*.dts)        |  LIST_HEAD(opp_tables)                    |
  operating-points-v2|   |                                       |
  ----------------->|   +--[opp_table A]---+                    |
                    |   |   .opp_list       |                    |
  dev_pm_opp_       |   |    +-[opp: 300M,0.8V]                 |
  of_add_table() -->|   |    +-[opp: 600M,0.9V]                 |
                    |   |    +-[opp: 800M,1.0V]                 |
  dev_pm_opp_set_  |   |   .clk  -> clk_get()                  |
  rate(dev, freq) ->|   |   .regulators -> regulator_get()      |
                    |   +--[opp_table B]---+                    |
                    |                                            |
                    |  Core APIs:                                |
                    |   dev_pm_opp_find_freq_ceil()              |
                    |   dev_pm_opp_set_rate()                    |
                    |     -> _set_opp()                          |
                    |       [up]   regulator_up -> clk_set_rate  |
                    |       [down] clk_set_rate -> regulator_down|
                    |   dev_pm_opp_adjust_voltage()              |
                    +--------------------------------------------+
                             |              |
                      clk_set_rate()  regulator_set_voltage()
                             |              |
                     +----------+    +-------------+
                     | CLK Driver|    | PMIC/Regul. |
                     +----------+    +-------------+
```

### 9.2 devfreq 框架整体架构

```
+------------------------------------------------------------------+
|                      devfreq Framework                           |
|                                                                  |
|  devfreq_governor_list          devfreq_list                    |
|  +------------------+           +------------------------+      |
|  | simple_ondemand  |           | devfreq [GPU]          |      |
|  | performance      |           |  .governor -> ondemand |      |
|  | powersave        |           |  .profile -> gpu_prof  |      |
|  | userspace        |           |  .opp_table -> ...     |      |
|  | passive          |           |  .work (delayed_work)  |      |
|  +------------------+           +------------------------+      |
|                                 | devfreq [DRAM]         |      |
|                                 |  .governor -> passive  |      |
|  devfreq_wq                     |  .parent -> CPU devfreq|      |
|  (workqueue)                    +------------------------+      |
|       |                                                          |
|       v                                                          |
|  devfreq_monitor()  <-- periodic polling (polling_ms)            |
|       |                                                          |
|       v                                                          |
|  update_devfreq()                                                |
|       |                                                          |
|       +-> governor->get_target_freq()  // 1. 决策目标频率         |
|       |                                                          |
|       +-> devfreq_get_freq_range()     // 2. 限频（QoS + OPP）   |
|       |                                                          |
|       +-> devfreq_set_target()         // 3. 执行切换            |
|             |                                                    |
|             +-> notify PRECHANGE                                 |
|             +-> profile->target()  // 驱动实际调频              |
|             +-> notify POSTCHANGE                                |
|             +-> devfreq_update_status()  // 统计更新             |
+------------------------------------------------------------------+
             |                    ^
     profile->target()    OPP 通知（enable/disable/adjust_volt）
             |                    |
+------------------------------------------------------------------+
|                   Device Driver                                  |
|                                                                  |
|   devfreq_dev_profile {                                          |
|     .target = my_target,                                         |
|     .get_dev_status = my_get_status,                            |
|     .get_cur_freq = my_get_freq,                                 |
|     .polling_ms = 50,                                            |
|   }                                                              |
|                                                                  |
|   my_target(dev, freq, flags)                                   |
|     devfreq_recommended_opp(dev, freq, flags)  // 查 OPP        |
|     dev_pm_opp_set_opp(dev, opp)               // 通过 OPP 调频 |
|     // 或手动: clk_set_rate() + regulator_set_voltage()         |
+------------------------------------------------------------------+
```

### 9.3 频率决策与执行完整时序

```
  Timer Expiry               Governor                 OPP Framework    HW
      |                          |                          |           |
      v                          |                          |           |
 devfreq_monitor()               |                          |           |
      |                          |                          |           |
      +-- update_devfreq() ----> |                          |           |
                                 |                          |           |
                    get_dev_status() <-- [get busy/total]               |
                                 |                          |           |
                    get_target_freq()                       |           |
                    [compute: busy_time/total_time]         |           |
                    → target_freq = f(load)                 |           |
                                 |                          |           |
      <-- return target_freq --- |                          |           |
      |                                                     |           |
      +-- clamp(target, min, max)                           |           |
      |                                                     |           |
      +-- devfreq_set_target(freq) ----+                    |           |
                                       |                    |           |
                            notify PRECHANGE                |           |
                                       |                    |           |
                            profile->target(freq) -------> |           |
                                                 devfreq_recommended_opp()
                                                           |           |
                                            [up]  regulator_set_voltage()
                                                           |           |
                                                  clk_set_rate() ----> |
                                                           |           |
                                            [down] clk_set_rate() ---> |
                                                           |           |
                                                  regulator_set_voltage()
                                       |                    |           |
                            notify POSTCHANGE               |           |
                            update_status()                 |           |
                            reschedule work(polling_ms)     |           |
```

---

## 10. devfreq 事件（Event）子系统

### 10.1 概述与设计目标

devfreq 事件子系统（`CONFIG_PM_DEVFREQ_EVENT`）提供了一个标准化接口，让硬件性能监控单元（PMU）或总线利用率计数器（如 DFI、PPMU、NoCP）能够向 devfreq governor 提供真实的硬件负载数据，而不仅依赖软件时间统计。

核心接口定义在 `include/linux/devfreq-event.h`。

### 10.2 核心数据结构

#### 10.2.1 `struct devfreq_event_dev`

定义于 `include/linux/devfreq-event.h`，行 26：

```c
struct devfreq_event_dev {
    struct list_head node;       // 注册到全局事件设备链表

    struct device dev;           // 内嵌设备（parent = 物理硬件设备）
    struct mutex lock;           // 保护 enable_count
    u32 enable_count;            // 启用嵌套计数（支持多个消费者同时启用）

    const struct devfreq_event_desc *desc;  // 描述符（含 ops）
};
```

#### 10.2.2 `struct devfreq_event_data`

定义于 `include/linux/devfreq-event.h`，行 47：

```c
struct devfreq_event_data {
    unsigned long load_count;    // 采样周期内的负载计数（如 DDR 访问次数）
    unsigned long total_count;   // 采样周期内的总计数（如时钟周期数）
};
```

负载比 = `load_count / total_count`，这个比值将被 devfreq governor 的 `get_dev_status()` 转换为 `busy_time / total_time`。

#### 10.2.3 `struct devfreq_event_ops`

定义于 `include/linux/devfreq-event.h`，行 65：

```c
struct devfreq_event_ops {
    int (*enable)(struct devfreq_event_dev *edev);   // 启动计数器（可选）
    int (*disable)(struct devfreq_event_dev *edev);  // 停止计数器（可选）
    int (*reset)(struct devfreq_event_dev *edev);    // 复位计数器（可选）

    int (*set_event)(struct devfreq_event_dev *edev);         // 设置计数事件类型（必须）
    int (*get_event)(struct devfreq_event_dev *edev,          // 读取计数器值（必须）
                     struct devfreq_event_data *edata);
};
```

#### 10.2.4 `struct devfreq_event_desc`

定义于 `include/linux/devfreq-event.h`，行 92：

```c
struct devfreq_event_desc {
    const char *name;            // 事件设备名称
    u32 event_type;              // 事件类型（计数读/写/字节等，驱动自定义）
    void *driver_data;           // 驱动私有数据

    const struct devfreq_event_ops *ops;  // 操作函数集
};
```

### 10.3 事件设备的生命周期

```
devfreq_event_add_edev(dev, desc)
  ├── kzalloc(devfreq_event_dev)
  ├── device_register(&edev->dev)
  ├── list_add(&edev->node, &devfreq_event_list)
  └── return edev

devfreq_event_enable_edev(edev)
  ├── mutex_lock(&edev->lock)
  ├── if (++enable_count > 1) → 已启用，skip
  └── edev->desc->ops->enable(edev)   // 启动硬件计数器

devfreq_event_set_event(edev)
  └── edev->desc->ops->set_event(edev)   // 配置计数事件类型

devfreq_event_get_event(edev, edata)
  └── edev->desc->ops->get_event(edev, edata)   // 读取计数值

devfreq_event_disable_edev(edev)
  ├── mutex_lock(&edev->lock)
  ├── if (--enable_count > 0) → 仍有其他消费者，skip
  └── edev->desc->ops->disable(edev)  // 停止硬件计数器
```

### 10.4 Rockchip DFI 事件设备

**文件**：`drivers/devfreq/event/rockchip-dfi.c`

Rockchip DFI（DDR Frequency Interface）监控器是 devfreq 事件设备的一个典型实现，用于实时监控 DDR 的读写访问频率。

**关键数据结构**（行 89-100）：

```c
struct rockchip_dfi {
    struct devfreq_event_dev *edev;
    struct devfreq_event_desc desc;
    struct dmc_count last_event_count;    // 上次事件读取时的计数器值

    struct device *dev;
    void __iomem *regs;                   // DFI 控制器 MMIO 地址
    struct regmap *regmap_pmu;            // PMU 寄存器映射（通过 syscon）
    struct clk *clk;
    // ...
};
```

**寄存器定义**（行 34-50）：

```c
#define DDRMON_CTRL        0x04
#define DDRMON_CTRL_LPDDR5      BIT(6)
#define DDRMON_CTRL_DDR4        BIT(5)
#define DDRMON_CTRL_LPDDR4      BIT(4)
#define DDRMON_CTRL_HARDWARE_EN BIT(3)
#define DDRMON_CTRL_LPDDR23     BIT(2)
#define DDRMON_CTRL_SOFTWARE_EN BIT(1)
#define DDRMON_CTRL_TIMER_CNT_EN BIT(0)

#define DDRMON_CH0_DFI_ACCESS_NUM  0x2c  // CH0 DFI 访问次数计数
#define DDRMON_CH0_COUNT_NUM       0x28  // CH0 时钟周期计数
#define DDRMON_CH1_DFI_ACCESS_NUM  0x40
#define DDRMON_CH1_COUNT_NUM       0x3c
```

硬件通过 `DDRMON_CTRL_SOFTWARE_EN` 位触发一次采样：写 1 启动计数，写 0 停止并锁存结果，然后从寄存器读取本次周期内的 DFI 访问次数和时钟周期数。

**内存利用率计算**：

```
利用率 = DFI_ACCESS_NUM * 总线带宽 / (COUNT_NUM * DDR频率)
```

DFI 访问次数乘以每次访问的字节数（取决于总线宽度），除以采样窗口内的总时钟周期数，即得到带宽利用率。

### 10.5 事件数据到 devfreq 状态的转换

驱动的 `get_dev_status()` 负责将事件数据转换为 `devfreq_dev_status`：

```c
// 典型的 get_dev_status 实现
static int my_get_dev_status(struct device *dev,
                             struct devfreq_dev_status *stat)
{
    struct devfreq_event_data edata;

    devfreq_event_set_event(edev);       // 触发采样
    devfreq_event_get_event(edev, &edata); // 读取结果

    stat->busy_time = edata.load_count;
    stat->total_time = edata.total_count;
    stat->current_frequency = get_current_freq(dev);
    return 0;
}
```

### 10.6 事件设备完整数据流图

```
+------------------+       +-------------------+       +------------------+
|  Hardware PMU    |       | devfreq_event_dev |       |  devfreq driver  |
| (DFI/PPMU/NoCP)  |       | (rockchip_dfi等)  |       | (rk3399_dmc等)   |
+------------------+       +-------------------+       +------------------+
       |                          |                           |
       | [寄存器]                  |                           |
       |<-- set_event() ------    |  <-- devfreq_event_      |
       |    启动采样窗口           |      set_event()          |
       |                          |                           |
       | --> 计数寄存器自增 ----> |                           |
       |                          |                           |
       |<-- get_event() ------    |  <-- devfreq_event_      |
       |    读取/锁存计数值        |      get_event()          |
       |                          |                           |
       |     [load/total]         | --> edata.load/total --> |
       |                          |                           |
       |                          |              get_dev_status()
       |                          |              --> stat.busy_time
       |                          |              --> stat.total_time
       |                          |                           |
       |                          |              update_devfreq()
       |                          |              governor 决策频率
```

---

## 11. 被动 Governor（passive devfreq）深度解析

### 11.1 设计动机

在复杂的 SoC 中，多个设备之间往往存在严格的频率依赖关系，例如：

- GPU 核心频率的提升，要求 GPU 内存接口总线也同步提升带宽
- CPU 频率的变化，要求与 CPU 紧密耦合的 L3 Cache 或 NoC 互联跟随调整
- 主控制器（parent）变化时，附属子设备（child）必须跟随

passive governor 正是解决这类父子设备频率联动问题的机制。

### 11.2 两种父设备类型

passive governor 支持两种父设备类型，由 `devfreq_passive_data.parent_type` 指定：

```c
enum devfreq_parent_dev_type {
    DEVFREQ_PARENT_DEV,    // 父设备是另一个 devfreq 设备
    CPUFREQ_PARENT_DEV,    // 父设备是 cpufreq 管理的 CPU
};
```

两种类型的通知机制完全不同：

| 属性 | DEVFREQ_PARENT_DEV | CPUFREQ_PARENT_DEV |
|------|--------------------|--------------------|
| 通知机制 | SRCU 通知链（devfreq transition） | cpufreq 转换通知链 |
| 通知时机 | PRECHANGE + POSTCHANGE | 仅 POSTCHANGE |
| 注册函数 | `devfreq_register_notifier()` | `cpufreq_register_notifier()` |
| 数据结构 | `devfreq_freqs` | `cpufreq_freqs` |

### 11.3 频率映射的两条路径

#### 路径一：通过 required-opps DT 属性精确映射

```
父 OPP 表                      子 OPP 表
opp-table-parent               opp-table-child
  opp@1000MHz ----------+         opp@400MHz
    required-opps <------+   +---> (被父 OPP 引用)
  opp@800MHz            |    |
    required-opps <------+   |   opp@300MHz
                              +---> (被父 OPP 引用)
```

代码实现（`governor_passive.c`，行 75-99）：

```c
static unsigned long get_target_freq_by_required_opp(struct device *p_dev,
                                struct opp_table *p_opp_table,
                                struct opp_table *opp_table,
                                unsigned long *freq)
{
    p_opp = devfreq_recommended_opp(p_dev, freq, 0);
    // 利用 DT required-opps 建立的关联，反向查找子 OPP
    opp = dev_pm_opp_xlate_required_opp(p_opp_table, opp_table, p_opp);
    dev_pm_opp_put(p_opp);
    target_freq = dev_pm_opp_get_freq(opp);
    dev_pm_opp_put(opp);
    return target_freq;
}
```

`dev_pm_opp_xlate_required_opp()` 在 OPP 框架中遍历子 OPP 表，找到 `required_opps` 数组中包含目标父 OPP 的那个子 OPP。

#### 路径二：线性插值映射

当 required-opps 关联不可用时，通过 CPU/父设备的频率百分比线性映射到子设备频率：

```c
// governor_passive.c, 行 145-148
cpu_percent = ((cpu_cur - cpu_min) * 100) / (cpu_max - cpu_min);
freq = dev_min + mult_frac(dev_max - dev_min, cpu_percent, 100);
```

例如父设备频率为最大值的 60%，子设备也被映射到其频率范围的 60%。

### 11.4 父设备是 cpufreq 时的处理

当父设备是 CPU（`CPUFREQ_PARENT_DEV`）时，passive governor 需要为每个 CPU 策略（`cpufreq_policy`）维护一份数据结构 `devfreq_cpu_data`（`governor_passive.c`，行 33）：

```c
struct devfreq_cpu_data {
    struct list_head node;

    struct device *dev;          // CPU 设备指针
    unsigned int first_cpu;      // 策略中的第一个 CPU

    struct opp_table *opp_table; // CPU 的 OPP 表
    unsigned int cur_freq;       // 当前频率（kHz）
    unsigned int min_freq;       // 最小频率（kHz）
    unsigned int max_freq;       // 最大频率（kHz）
};
```

注册时（`cpufreq_passive_register_notifier()`，行 277-359），对每个可能的 CPU：
1. 获取 `cpufreq_policy`
2. 获取 CPU OPP 表（用于 required-opps 查找）
3. 创建 `devfreq_cpu_data` 记录当前频率和频率范围
4. 加入 `p_data->cpu_data_list`

### 11.5 安全的父子调频时序

passive governor 通过在 `DEVFREQ_PRECHANGE` 和 `DEVFREQ_POSTCHANGE` 两个时机分别处理降频和升频，实现了安全的父子调频顺序（`governor_passive.c`，行 361-391）：

```c
static int devfreq_passive_notifier_call(struct notifier_block *nb,
                        unsigned long event, void *ptr)
{
    unsigned long freq = freqs->new;

    mutex_lock_nested(&devfreq->lock, SINGLE_DEPTH_NESTING);
    switch (event) {
    case DEVFREQ_PRECHANGE:
        // 父设备降频前：子设备先降频（避免子设备在低电压下运行过高频率）
        if (parent->previous_freq > freq)
            ret = devfreq_update_target(devfreq, freq);
        break;
    case DEVFREQ_POSTCHANGE:
        // 父设备升频后：子设备再升频（父设备已在更高电压下运行）
        if (parent->previous_freq < freq)
            ret = devfreq_update_target(devfreq, freq);
        break;
    }
    mutex_unlock(&devfreq->lock);
    return NOTIFY_DONE;
}
```

这确保了：
- 降频场景：**子先降**（PRECHANGE 时），父再降（POSTCHANGE）
- 升频场景：父先升（PRECHANGE 时父已配置升频准备），**子再升**（POSTCHANGE 时）

### 11.6 passive governor 的 OPP 表联动图

```
CPU (CPUFREQ_PARENT_DEV)          GPU Bus (passive child)
  cpufreq_policy                    devfreq (passive)
       |                                  |
  CPUFREQ_POSTCHANGE                      |
  new_freq = 2.0GHz                       |
       |                                  |
       +-----> cpufreq_passive_           |
               notifier_call()            |
                    |                     |
               get_target_freq_          |
               with_cpufreq()           |
                    |                     |
               [try required-opps]       |
                    |  success           |
                    +-----> child_freq = 800MHz
                    |                     |
               [fallback: interpolation] |
                    |                     |
               devfreq_update_target(800MHz)
                                         |
                                   profile->target()
                                   clk_set_rate(800MHz)
```

---

## 12. devfreq 与热管理的集成

### 12.1 架构概述

devfreq 通过 `devfreq_cooling` 模块（`drivers/thermal/devfreq_cooling.c`）与 Linux 热管理框架（thermal framework）集成，实现了当设备温度超过阈值时，通过降低设备工作频率来控制功耗和热量的功能。

核心数据结构 `devfreq_cooling_device`（`devfreq_cooling.c`，行 50）：

```c
struct devfreq_cooling_device {
    struct thermal_cooling_device *cdev;       // 热框架冷却设备实例
    struct thermal_cooling_device_ops cooling_ops; // 冷却操作函数集
    struct devfreq *devfreq;                   // 关联的 devfreq 实例
    unsigned long cooling_state;               // 当前冷却状态（0 = 不限频）
    u32 *freq_table;                           // 频率表（降序排列）
    size_t max_state;                          // 最大冷却状态数 = OPP 数 - 1
    struct devfreq_cooling_power *power_ops;   // 精确功耗模型（可选）
    u32 res_util;                              // 资源利用率（100x 精度）
    int capped_state;                          // 当前被限制的冷却状态
    struct dev_pm_qos_request req_max_freq;    // PM QoS 最大频率请求
    struct em_perf_domain *em_pd;              // 能量模型（Energy Model）
};
```

### 12.2 注册流程

当 `devfreq_dev_profile.is_cooling_device = true` 时，`devfreq_add_device()` 会在最后调用：

```c
// devfreq.c, 行 965-969
if (devfreq->profile->is_cooling_device) {
    devfreq->cdev = devfreq_cooling_em_register(devfreq, NULL);
    if (IS_ERR(devfreq->cdev))
        devfreq->cdev = NULL;
}
```

`devfreq_cooling_em_register()` 的内部流程：

```
devfreq_cooling_em_register(devfreq, power_ops)
│
├── [分配] kzalloc(devfreq_cooling_device)
│
├── [构建频率表] 从 devfreq->freq_table 复制并倒序排列
│     state 0 → 最高频（最小限制）
│     state N → 最低频（最大限制）
│
├── [获取 Energy Model]
│   em_pd = em_pd_get(dev)   // 尝试获取设备的能量模型
│
├── [创建冷却设备]
│   thermal_of_cooling_device_register(np, name, dfc, &cooling_ops)
│
└── [注册 PM QoS 请求]
    dev_pm_qos_add_request(DEV_PM_QOS_MAX_FREQUENCY)
```

### 12.3 冷却操作实现

热框架通过 `cooling_ops` 中的三个函数控制设备功率：

#### 12.3.1 获取最大冷却状态

```c
static int devfreq_cooling_get_max_state(struct thermal_cooling_device *cdev,
                                         unsigned long *state)
{
    struct devfreq_cooling_device *dfc = cdev->devdata;
    *state = dfc->max_state;   // 通常等于 OPP 数量 - 1
    return 0;
}
```

#### 12.3.2 设置冷却状态

这是热框架控制频率的核心路径（`devfreq_cooling.c`，行 84）：

```c
static int devfreq_cooling_set_cur_state(struct thermal_cooling_device *cdev,
                                          unsigned long state)
{
    struct devfreq_cooling_device *dfc = cdev->devdata;
    struct devfreq *df = dfc->devfreq;
    unsigned long freq;
    int perf_idx;

    if (state > dfc->max_state)
        return -EINVAL;

    if (dfc->em_pd) {
        // 优先使用 Energy Model 索引（更精确）
        perf_idx = dfc->max_state - state;
        rcu_read_lock();
        table = em_perf_state_from_pd(dfc->em_pd);
        freq = table[perf_idx].frequency * 1000;   // kHz -> Hz
        rcu_read_unlock();
    } else {
        // 回退到频率表
        freq = dfc->freq_table[state];
    }

    // 通过 PM QoS 限制最大频率，devfreq 框架会在下次 update 时执行限频
    dev_pm_qos_update_request(&dfc->req_max_freq,
                              DIV_ROUND_UP(freq, HZ_PER_KHZ));

    dfc->cooling_state = state;
    return 0;
}
```

关键设计：热冷却设备**不直接调用** devfreq 的 target 函数，而是通过 PM QoS 设置最大频率请求。这样 devfreq 框架的 `devfreq_get_freq_range()` 会在下次调频决策时自动考虑热约束，保持了良好的解耦。

### 12.4 功耗估算（Power Model）

当关联了 Energy Model 时，热框架可以进行功耗感知的热限流（IPA - Intelligent Power Allocation）。`devfreq_cooling_get_requested_power()` 函数（`devfreq_cooling.c`，行 190）负责向热框架报告当前设备实际消耗的功率：

```
devfreq_cooling_get_requested_power(cdev, &power)
│
├── 读取 devfreq->last_status（当前频率和负载）
│
├── [有 power_ops] 调用 get_real_power(df, power, freq, voltage)
│   // 驱动提供的精确功耗测量
│
└── [无 power_ops] 使用 Energy Model 估算
    ├── 查找当前频率对应的 EM 性能状态
    ├── power_static = em_table[idx].power（满负载功耗）
    └── power = power_static * busy_time / total_time（按负载缩放）
```

### 12.5 热限频的全局视图

```
Thermal Zone
  (温度传感器读数 > trip point)
        |
        v
   Thermal Governor (step_wise / IPA)
   计算所需冷却量（cooling_state）
        |
        v
   thermal_cooling_device.ops.set_cur_state(cdev, new_state)
   [devfreq_cooling_set_cur_state]
        |
        v
   dev_pm_qos_update_request(max_freq = freq_table[new_state])
        |
        v
   qos_max_notifier_call()
        |
        v
   update_devfreq()
        |
        v
   devfreq_get_freq_range()  // 新的 max_freq 已被热限制
   governor->get_target_freq() 返回的值被 clamp 到新上限
        |
        v
   devfreq_set_target(capped_freq)
   profile->target(dev, capped_freq)
        |
        v
   设备实际降频，功耗降低，温度回落
```

---

## 13. devfreq 挂起与恢复机制

### 13.1 设备级挂起

`devfreq_suspend_device()` 实现设备挂起时的调频处理（`devfreq.c`，行 1152）：

```c
int devfreq_suspend_device(struct devfreq *devfreq)
{
    if (atomic_inc_return(&devfreq->suspend_count) > 1)
        return 0;  // 支持嵌套挂起，已挂起则直接返回

    // 1. 通知 governor 进入挂起状态（停止监控）
    if (devfreq->governor)
        devfreq->governor->event_handler(devfreq, DEVFREQ_GOV_SUSPEND, NULL);

    // 2. 切换到挂起频率（由 DT opp-suspend 属性指定）
    if (devfreq->suspend_freq) {
        mutex_lock(&devfreq->lock);
        ret = devfreq_set_target(devfreq, devfreq->suspend_freq, 0);
        mutex_unlock(&devfreq->lock);
    }

    return 0;
}
```

`suspend_freq` 来源于 DT 中标记了 `opp-suspend` 属性的 OPP，通过 `dev_pm_opp_get_suspend_opp_freq()` 获取。

### 13.2 设备级恢复

`devfreq_resume_device()` 恢复时的处理（`devfreq.c`，行 1189）：

```c
int devfreq_resume_device(struct devfreq *devfreq)
{
    if (atomic_dec_return(&devfreq->suspend_count) >= 1)
        return 0;

    // 1. 恢复到挂起前的最后频率
    if (devfreq->resume_freq) {
        mutex_lock(&devfreq->lock);
        ret = devfreq_set_target(devfreq, devfreq->resume_freq, 0);
        mutex_unlock(&devfreq->lock);
    }

    // 2. 恢复 governor 监控
    if (devfreq->governor)
        devfreq->governor->event_handler(devfreq, DEVFREQ_GOV_RESUME, NULL);

    return 0;
}
```

`resume_freq` 的更新逻辑在 `devfreq_set_target()` 中（`devfreq.c`，行 384）：

```c
if (devfreq->suspend_freq)
    devfreq->resume_freq = new_freq;
```

即每次成功调频后，如果设备有挂起频率配置，则更新 `resume_freq` 为最新频率，确保恢复时能回到挂起前的状态。

### 13.3 系统级挂起

`devfreq_suspend()` / `devfreq_resume()` 在系统全局挂起/恢复时被调用（`devfreq.c`，行 1226-1260），它们遍历 `devfreq_list` 对所有已注册设备执行挂起/恢复操作：

```c
void devfreq_suspend(void)
{
    mutex_lock(&devfreq_list_lock);
    list_for_each_entry(devfreq, &devfreq_list, node) {
        ret = devfreq_suspend_device(devfreq);
        if (ret)
            dev_err(&devfreq->dev, "failed to suspend devfreq device\n");
    }
    mutex_unlock(&devfreq_list_lock);
}
```

这两个函数由平台的 PM 代码调用，通常挂接到系统的 `suspend_ops` 或 `freeze` 回调中。

### 13.4 suspend_count 的嵌套计数设计

`atomic_t suspend_count` 支持嵌套挂起，允许设备的 `runtime_suspend` 和系统级 `suspend` 独立调用而不会相互干扰：

```
suspend_count = 0   → 正常运行
suspend_count = 1   → 挂起一次（系统挂起 或 runtime_suspend）
suspend_count = 2   → 挂起两次（系统挂起 + runtime_suspend 都触发了）
```

只有当 `suspend_count` 从 0 变为 1 时才真正执行挂起操作，从 1 变为 0 时才真正执行恢复。

---

## 14. Governor 切换机制

### 14.1 运行时 Governor 切换

用户可以通过 sysfs `governor` 节点切换 governor，对应的 `governor_store()` 函数实现了完整的切换流程（`devfreq.c`，行 1423）：

```
governor_store(buf = "performance")
│
├── sscanf(buf, "%" str "s", str_governor)  // 解析 governor 名称
│
├── mutex_lock(&devfreq_list_lock)
│
├── try_then_request_governor(str_governor) // 查找或自动加载
│
├── [IMMUTABLE 检查] 若新/旧 governor 有 IMMUTABLE 标志 → -EINVAL
│     passive governor 不能被切换
│
├── df->governor->event_handler(df, DEVFREQ_GOV_STOP, NULL)
│     // 停止旧 governor（停止监控定时器）
│
├── remove_sysfs_files(df, df->governor)
│     // 移除旧 governor 的专有 sysfs 文件
│
├── df->governor = new_governor
│
├── df->governor->event_handler(df, DEVFREQ_GOV_START, NULL)
│     // 启动新 governor
│   [失败时] 回滚到旧 governor 并重新 START
│
└── create_sysfs_files(df, df->governor)
    // 创建新 governor 的 sysfs 文件
```

### 14.2 Governor 注册时的自动关联

当一个 governor 模块通过 `devfreq_add_governor()` 注册时，框架会检查 `devfreq_list` 中是否有正在等待该 governor 的设备，并自动触发 START（`devfreq.c`，行 1288-1317）：

```c
int devfreq_add_governor(struct devfreq_governor *governor)
{
    list_add(&governor->node, &devfreq_governor_list);

    // 遍历所有设备，找到正在使用这个 governor 名称的设备
    list_for_each_entry(devfreq, &devfreq_list, node) {
        if (!strncmp(devfreq->governor->name, governor->name, DEVFREQ_NAME_LEN)) {
            // 停止旧 governor（如果有）
            if (devfreq->governor)
                devfreq->governor->event_handler(devfreq, DEVFREQ_GOV_STOP, NULL);
            // 绑定新 governor 并启动
            devfreq->governor = governor;
            devfreq->governor->event_handler(devfreq, DEVFREQ_GOV_START, NULL);
        }
    }
    return err;
}
```

这允许 governor 模块的热插拔：如果驱动在 governor 模块加载前就调用了 `devfreq_add_device()`，devfreq 框架会记录请求的 governor 名称，等 governor 模块加载时自动完成绑定。

### 14.3 Governor 的 sysfs 文件分组

不同 governor 有不同的专有 sysfs 属性。`create_sysfs_files()` / `remove_sysfs_files()` 根据 `governor->attrs` 标志位决定创建哪些文件：

| 标志位 | sysfs 文件 | 说明 |
|--------|-----------|------|
| `DEVFREQ_GOV_ATTR_POLLING_INTERVAL` | `polling_interval` | 轮询间隔（ms） |
| `DEVFREQ_GOV_ATTR_TIMER` | `timer` | 定时器类型 |

userspace governor 额外创建 `userspace/` 子目录：

```
/sys/class/devfreq/<device>/userspace/
└── set_freq
```

---

## 15. devfreq sysfs 接口深度解析

### 15.1 cur_freq

实现于 `devfreq.c`，行 1549：

```c
static ssize_t cur_freq_show(struct device *dev, ...)
{
    if (df->profile->get_cur_freq &&
        !df->profile->get_cur_freq(df->dev.parent, &freq))
        return sprintf(buf, "%lu\n", freq);  // 驱动实时读取

    return sprintf(buf, "%lu\n", df->previous_freq);  // 回退到记录值
}
```

`cur_freq` 优先调用驱动的 `get_cur_freq()` 获取实际硬件频率，若驱动未提供则返回上次 `devfreq_set_target()` 记录的频率。

### 15.2 min_freq / max_freq（可写）

**读取**（`devfreq.c`，行 1602）：

```c
static ssize_t min_freq_show(struct device *dev, ...)
{
    mutex_lock(&df->lock);
    devfreq_get_freq_range(df, &min_freq, &max_freq);
    mutex_unlock(&df->lock);
    return sprintf(buf, "%lu\n", min_freq);
}
```

读取的是合并了所有约束后的最终生效频率，不仅仅是用户设置的值。

**写入**（`devfreq.c`，行 1575）：

```c
static ssize_t min_freq_store(struct device *dev, ...)
{
    ret = sscanf(buf, "%lu", &value);
    // 单位转换：Hz -> kHz（PM QoS 使用 kHz）
    ret = dev_pm_qos_update_request(&df->user_min_freq_req,
                                    value / HZ_PER_KHZ);
    return count;
}
```

**max_freq 写入时的向上取整**（`devfreq.c`，行 1644）：

```c
// 向上取整确保 OPP 范围不会过度收窄
if (value)
    value = DIV_ROUND_UP(value, HZ_PER_KHZ);
else
    value = PM_QOS_MAX_FREQUENCY_DEFAULT_VALUE;  // 0 表示无限制
```

### 15.3 trans_stat（频率转换统计）

`trans_stat` 展示的是一个 `max_state × max_state` 的转换矩阵，每个单元表示从行频率到列频率的跳转次数。这对于分析设备的频率调度行为非常有用。

读取示例输出：

```
     From  :   To
           : 200MHz  400MHz  600MHz  800MHz
     200MHz:      0      15       3       1
     400MHz:     12       0      22       5
     600MHz:      2      18       0      30
     800MHz:      0       4      27       0

Total transition : 139
```

实现于 `devfreq.c`，通过 `devfreq_update_status()` 在每次频率变更后更新 `stats.trans_table`。

### 15.4 available_governors 的过滤逻辑

`available_governors_show()` 对 IMMUTABLE governor 有特殊处理（`devfreq.c`，行 1503）：

```c
// passive 设备只显示自己
if (IS_SUPPORTED_FLAG(df->governor->flags, IMMUTABLE)) {
    count = scnprintf(&buf[count], DEVFREQ_NAME_LEN,
                      "%s ", df->governor->name);
} else {
    // 其他设备显示所有非 IMMUTABLE governor
    list_for_each_entry(governor, &devfreq_governor_list, node) {
        if (IS_SUPPORTED_FLAG(governor->flags, IMMUTABLE))
            continue;    // 隐藏 passive governor（它对普通设备没意义）
        count += scnprintf(..., "%s ", governor->name);
    }
}
```

这意味着：
- 普通设备看不到 passive governor（因为它是 IMMUTABLE 的，无法被主动切换到）
- passive 设备只能看到自己的 governor，无法切换

---

## 16. OPP 框架进阶特性

### 16.1 多时钟设备支持

某些设备（如高通 MSM 的总线）需要同时控制多个时钟，OPP 框架通过 `opp_table->clks[]` 数组和 `opp->rates[]` 数组支持这种场景。

设备树多时钟 OPP 示例：

```dts
bus_opp_table: opp-table {
    compatible = "operating-points-v2";

    opp-200000000 {
        opp-hz = /bits/ 64 <200000000>,   /* clock-0 频率 */
                 /bits/ 64 <100000000>;   /* clock-1 频率 */
        opp-microvolt = <800000>;
    };
};
```

注册多时钟时需调用 `dev_pm_opp_set_clknames()` 明确指定每个时钟的名称，OPP 框架会依次调用 `clk_get(dev, name)` 填充 `opp_table->clks[]`。

切换时，`config_clks` 回调（`_opp_config_clks_multiple()`）会按照时钟数组顺序依次调用 `clk_set_rate()`。

### 16.2 required-opps（依赖 OPP）机制

`required-opps` 允许一个设备的 OPP 依赖另一个设备（通常是电源域或 genpd）的特定 OPP。

```dts
/* 子设备 OPP 依赖电源域的特定性能状态 */
gpu_opp_table: opp-table {
    opp-600000000 {
        opp-hz = /bits/ 64 <600000000>;
        opp-microvolt = <1000000>;
        required-opps = <&power_domain_opp_1>;  /* 依赖电源域 OPP */
    };
};

power_domain_opp_table: opp-table {
    power_domain_opp_1: opp-1 {
        /* 电源域进入特定性能状态 */
    };
};
```

在 `_set_opp()` 中，`_set_required_opps()` 函数负责在切换前/后设置依赖设备的 OPP：

```
升频时（scaling_down == false）：
  _set_required_opps(dev, opp_table, new_opp, up=true)
    → 遍历 required_opps 数组
    → dev_pm_opp_set_opp(required_dev, required_opp)
    → 先提升电源域到所需性能状态，再执行本设备升频

降频时（scaling_down == true）：
  _set_required_opps(dev, opp_table, new_opp, up=false)
    → 先执行本设备降频
    → 再降低电源域的性能状态
```

这个机制使得 DVFS 可以在多层次的电源域拓扑中正确运作。

### 16.3 OPP 动态添加与删除

除了从设备树解析 OPP，驱动也可以在运行时动态添加/删除 OPP：

```c
/* 动态添加一个 OPP */
int dev_pm_opp_add(struct device *dev, unsigned long freq, unsigned long u_volt);

/* 动态删除一个 OPP */
void dev_pm_opp_remove(struct device *dev, unsigned long freq);

/* 使能/禁用一个 OPP */
int dev_pm_opp_enable(struct device *dev, unsigned long freq);
int dev_pm_opp_disable(struct device *dev, unsigned long freq);
```

动态修改 OPP 表后，会通过 `blocking_notifier_call_chain()` 通知所有订阅者（包括 devfreq），触发 `devfreq_notifier_call()` 重新评估 scaling_min/max_freq 并调频。

### 16.4 OPP 硬件版本过滤

`opp-supported-hw` 属性允许根据硬件版本（通常从 eFuse 读取）过滤不适合当前芯片的 OPP。

设备树示例：

```dts
opp-1000000000 {
    opp-hz = /bits/ 64 <1000000000>;
    opp-microvolt = <1100000>;
    /* 只有版本号 bit 0 或 bit 1 置位的芯片才支持此 OPP */
    opp-supported-hw = <0x03>;
};
```

驱动通过 `dev_pm_opp_set_supported_hw()` 告诉 OPP 框架当前芯片的版本号，框架在解析 DT 时会自动跳过不支持的 OPP 节点。

### 16.5 OPP 互联带宽（ICC bandwidth）

对于总线设备，OPP 不仅要描述频率和电压，还需要描述互联带宽要求。OPP 框架通过 `opp->bandwidth` 数组和 `_set_opp_bw()` 函数与 interconnect（ICC）框架集成：

```dts
opp-400000000 {
    opp-hz = /bits/ 64 <400000000>;
    opp-microvolt = <900000>;
    opp-peak-kBps = <3200000>;   /* 峰值带宽 3.2 GB/s */
    opp-avg-kBps  = <800000>;    /* 平均带宽 800 MB/s */
};
```

在 `_set_opp()` 中，`_set_opp_bw()` 会调用 `icc_set_bw(path, avg, peak)` 设置互联路径的带宽。

---

## 17. DVFS 频率切换时序深度分析

### 17.1 升频完整时序

下图展示了从 300MHz 升频到 800MHz 的完整操作序列（假设有一路 regulator 和一路 clk）：

```
CPU (devfreq core)          OPP core               CLK driver      Regulator
      |                        |                       |                |
      | update_devfreq()       |                       |                |
      |----------------------->|                       |                |
      |                        | _find_opp_table()     |                |
      |                        |-----> opp_table       |                |
      |                        |                       |                |
      |                        | _find_freq_ceil()     |                |
      |                        |-----> new_opp(800MHz) |                |
      |                        |                       |                |
      |                        | _set_opp(up path)     |                |
      |                        |                       |                |
      |                        | [Step 1] config_regulators             |
      |                        |------------------------------> regulator_set_voltage(1.0V)
      |                        |                               [等待电压稳定]
      |                        |<------------------------------- OK
      |                        |                       |                |
      |                        | [Step 2] config_clks  |                |
      |                        |---------------------->| clk_set_rate(800MHz)
      |                        |                       | [等待 PLL 锁定]
      |                        |<----------------------| OK
      |                        |                       |                |
      |                        | update current_opp    |                |
      |                        | = new_opp (800MHz)    |                |
      |<-----------------------|                       |                |
      |                        |                       |                |
      | devfreq_notify_transition(POSTCHANGE)           |                |
      | devfreq_update_status(800MHz)                   |                |
      |                        |                       |                |
```

### 17.2 降频完整时序

从 800MHz 降至 300MHz：

```
CPU (devfreq core)          OPP core               CLK driver      Regulator
      |                        |                       |                |
      | update_devfreq()       |                       |                |
      |----------------------->|                       |                |
      |                        | _set_opp(down path)   |                |
      |                        |                       |                |
      |                        | [Step 1] config_clks  |                |
      |                        |---------------------->| clk_set_rate(300MHz)
      |                        |<----------------------| OK
      |                        |                       |                |
      |                        | [Step 2] config_regulators             |
      |                        |------------------------------> regulator_set_voltage(0.8V)
      |                        |<------------------------------- OK
      |                        |                       |                |
      |<-----------------------|                       |                |
```

### 17.3 required-opps 联动时序

当目标设备有 required-opps 时（例如设备 A 的高频 OPP 要求电源域 B 进入高性能状态）：

```
升频时 (scaling_down = false):
  Step 1: _set_required_opps(up=true)
          → 电源域 B 先进入高性能状态（提高供电）
  Step 2: 设备 A 的 regulator 升压
  Step 3: 设备 A 的 clk 升频

降频时 (scaling_down = true):
  Step 1: 设备 A 的 clk 降频
  Step 2: 设备 A 的 regulator 降压
  Step 3: _set_required_opps(up=false)
          → 电源域 B 再退出高性能状态（降低供电）
```

### 17.4 clk_round_rate 的作用

`dev_pm_opp_set_rate()` 在查找 OPP 前先通过 `clk_round_rate()` 对目标频率取整（`core.c`，行 1440）：

```c
freq = clk_round_rate(opp_table->clk, target_freq);
if ((long)freq <= 0)
    freq = target_freq;   // 时钟驱动不支持取整时，使用原始频率
```

这处理了时钟硬件精度问题：OPP 表中写的是 800000000Hz，但 PLL 实际只能设置到 799872000Hz，`clk_round_rate()` 返回最接近的可设置频率，然后用这个取整后的频率去查找 OPP（向上取整），保证不会因为微小的频率差异导致 OPP 查找失败。

---

## 18. devfreq 统计系统

### 18.1 统计数据结构

`devfreq_update_status()` 在每次频率切换后被调用（`devfreq.c`，行 213），维护两类统计：

**时间统计**（time_in_state）：

```c
devfreq->stats.time_in_state[prev_lev] +=
        cur_time - devfreq->stats.last_update;
```

记录设备在每个频率级别上花费的累积时间（以 jiffies 为单位）。

**转换矩阵**（trans_table）：

```c
if (lev != prev_lev) {
    devfreq->stats.trans_table[
        (prev_lev * devfreq->max_state) + lev]++;
    devfreq->stats.total_trans++;
}
```

### 18.2 统计数据的实际用途

1. **性能分析**：通过 `time_in_state` 可以了解设备在不同频率下的工作时间分布，判断设备是否长期运行在高频（可能过热）或低频（可能瓶颈）。

2. **Governor 调优**：通过 `trans_stat` 矩阵分析频率跳变的规律，例如：
   - 若大量 300MHz→800MHz 直接跳变，说明 `upthreshold` 可能设置过高
   - 若在 600MHz 和 800MHz 之间频繁振荡，说明 `downdifferential` 可能过小

3. **功耗估算**：结合各频率的功耗数据，可以粗略估算设备的总能量消耗。

### 18.3 统计数据读取示例

```bash
# 读取 GPU devfreq 的 trans_stat
cat /sys/class/devfreq/ff9a0000.gpu/trans_stat
```

输出示例（4 个 OPP：200/400/600/800 MHz）：

```
     From  :   To
           : 200000000 400000000 600000000 800000000  time(ms)
 200000000 :          0         3         1         0       1542
 400000000 :          1         0        12         2       4821
 600000000 :          0         8         0        15       8932
 800000000 :          0         0         9         0       2103
Total transition : 51
```

---

## 19. 设备树 OPP 节点高级特性

### 19.1 OPP 表共享（opp-shared）

当多个相同设备（如多核 GPU）需要使用相同的 OPP 表时，可以使用 `opp-shared` 属性：

```dts
gpu0: gpu@ff9a0000 {
    operating-points-v2 = <&shared_opp_table>;
};

gpu1: gpu@ffa00000 {
    operating-points-v2 = <&shared_opp_table>;
};

shared_opp_table: opp-table {
    compatible = "operating-points-v2";
    opp-shared;    /* gpu0 和 gpu1 共享此表 */
    /* OPP 节点... */
};
```

实现上，`_managed_opp()` 在 `of.c` 行 45 检查 DT 节点是否匹配已有的 `opp_table`：

```c
struct opp_table *_managed_opp(struct device *dev, int index)
{
    list_for_each_entry(opp_table, &opp_tables, node) {
        if (opp_table->np == np) {
            // 如果表有 opp-shared，复用它；否则不复用（独立表）
            if (opp_table->shared_opp == OPP_TABLE_ACCESS_SHARED)
                managed_table = dev_pm_opp_get_opp_table_ref(opp_table);
            break;
        }
    }
    return managed_table;
}
```

### 19.2 lazy_opp_tables（延迟初始化）

当 OPP 节点通过 `required-opps` 引用了尚未初始化的其他设备的 OPP 节点时，该 OPP 表会被加入 `lazy_opp_tables` 链表延迟处理（`of.c`，行 25）：

```c
static LIST_HEAD(lazy_opp_tables);
```

每次新设备的 OPP 表被初始化时，框架会重新尝试解析 lazy 表，直到所有依赖都被满足。这处理了驱动探测顺序不确定导致的依赖问题。

### 19.3 完整的 OPP DT 解析流程

`_of_add_opp_table_v2()` 是解析 OPP v2 格式的核心函数，流程如下：

```
_of_add_opp_table_v2(dev, opp_table)
│
├── for_each_available_child_of_node(opp_table->np, node)
│   ├── _opp_add_static_v2(opp_table, dev, node)
│   │   ├── 解析 opp-hz（频率）
│   │   ├── 解析 opp-microvolt（电压）
│   │   ├── 解析 opp-microamp（电流）
│   │   ├── 解析 clock-latency-ns（切换延迟）
│   │   ├── 解析 opp-supported-hw（硬件版本过滤）
│   │   ├── 解析 turbo-mode 标志
│   │   ├── 解析 opp-suspend 标志
│   │   ├── 解析 required-opps 引用
│   │   └── _opp_add(dev, new_opp, opp_table)
│   │         └── 按频率升序插入 opp_list
│   └── [成功] OPP 计数 ++
│
├── 找到 suspend OPP → opp_table->suspend_opp = ...
│
└── _resolve_required_opps(opp_table)
    └── 尝试解析 required-opps，失败则加入 lazy_opp_tables
```

### 19.4 多电压域 OPP 配置

对于有多路独立电源的设备，OPP 中可以按顺序列出多个 `opp-microvolt` 值（通过 `regulator-names` 属性对应）：

```dts
/* 驱动注册 regulator 名称 */
/* dev_pm_opp_set_regulators(dev, names, 2) */

opp_table: opp-table {
    opp-600000000 {
        opp-hz = /bits/ 64 <600000000>;
        /* 两路电源：VDD_CORE = 1.0V, VDD_CACHE = 0.9V */
        opp-microvolt = <1000000 975000 1025000>,  /* supply-0 */
                        <900000  875000  925000>;   /* supply-1 */
    };
};
```

OPP 框架的 `_opp_add_static_v2()` 会依次解析每个电压三元组，填充 `opp->supplies[]` 数组。`config_regulators()` 在切换时会依次调用每路 `regulator_set_voltage()`。

---

## 20. 自定义驱动开发指南

### 20.1 最小化 devfreq 驱动实现

以下是实现一个基本 devfreq 驱动的完整步骤：

#### 步骤 1：定义驱动私有数据

```c
struct my_devfreq_data {
    struct device *dev;
    struct devfreq *devfreq;
    struct clk *clk;
    struct regulator *regulator;
    unsigned long curr_freq;
    struct mutex lock;
};
```

#### 步骤 2：实现 profile 回调

```c
/* 设置频率：必须实现 */
static int my_target(struct device *dev, unsigned long *freq, u32 flags)
{
    struct my_devfreq_data *priv = dev_get_drvdata(dev);
    struct dev_pm_opp *opp;
    unsigned long target_volt, target_freq;
    int ret;

    opp = devfreq_recommended_opp(dev, freq, flags);
    if (IS_ERR(opp))
        return PTR_ERR(opp);

    target_freq = dev_pm_opp_get_freq(opp);
    target_volt = dev_pm_opp_get_voltage(opp);
    dev_pm_opp_put(opp);

    if (priv->curr_freq == target_freq)
        return 0;

    /* 升频：先升压 */
    if (target_freq > priv->curr_freq) {
        ret = regulator_set_voltage(priv->regulator, target_volt,
                                    target_volt);
        if (ret)
            return ret;
    }

    ret = clk_set_rate(priv->clk, target_freq);
    if (ret)
        return ret;

    /* 降频：后降压 */
    if (target_freq < priv->curr_freq) {
        ret = regulator_set_voltage(priv->regulator, target_volt,
                                    target_volt);
        if (ret)
            return ret;
    }

    priv->curr_freq = target_freq;
    *freq = target_freq;
    return 0;
}

/* 获取负载统计：governor 调用 */
static int my_get_dev_status(struct device *dev,
                             struct devfreq_dev_status *stat)
{
    struct my_devfreq_data *priv = dev_get_drvdata(dev);

    /* 从硬件 PMC 读取负载数据 */
    stat->busy_time = read_hw_busy_counter(priv);
    stat->total_time = read_hw_total_counter(priv);
    stat->current_frequency = priv->curr_freq;

    /* 复位计数器以供下次采样 */
    reset_hw_counters(priv);
    return 0;
}

/* 获取当前实际频率：可选但推荐 */
static int my_get_cur_freq(struct device *dev, unsigned long *freq)
{
    struct my_devfreq_data *priv = dev_get_drvdata(dev);
    *freq = clk_get_rate(priv->clk);
    return 0;
}
```

#### 步骤 3：定义 profile 并注册

```c
static struct devfreq_dev_profile my_devfreq_profile = {
    .polling_ms     = 50,                /* 50ms 采样间隔 */
    .timer          = DEVFREQ_TIMER_DEFERRABLE,
    .target         = my_target,
    .get_dev_status = my_get_dev_status,
    .get_cur_freq   = my_get_cur_freq,
    .is_cooling_device = true,           /* 注册为热冷却设备 */
};

static int my_probe(struct platform_device *pdev)
{
    struct my_devfreq_data *priv;
    struct device *dev = &pdev->dev;

    priv = devm_kzalloc(dev, sizeof(*priv), GFP_KERNEL);
    priv->dev = dev;
    platform_set_drvdata(pdev, priv);

    /* 获取时钟和电源 */
    priv->clk = devm_clk_get(dev, NULL);
    priv->regulator = devm_regulator_get(dev, "vdd");

    /* 从 DT 添加 OPP 表 */
    ret = dev_pm_opp_of_add_table(dev);
    if (ret)
        return ret;

    /* 获取初始频率 */
    my_devfreq_profile.initial_freq = clk_get_rate(priv->clk);

    /* 注册到 devfreq 框架 */
    priv->devfreq = devm_devfreq_add_device(dev, &my_devfreq_profile,
                                             DEVFREQ_GOV_SIMPLE_ONDEMAND,
                                             NULL);
    if (IS_ERR(priv->devfreq)) {
        dev_pm_opp_of_remove_table(dev);
        return PTR_ERR(priv->devfreq);
    }

    return 0;
}
```

### 20.2 使用 dev_pm_opp_set_opp() 的简化实现

对于完全依赖 OPP 框架管理时钟和电压的驱动，可以使用 `dev_pm_opp_set_opp()` 大幅简化 `target` 回调：

```c
static int my_target_simple(struct device *dev, unsigned long *freq, u32 flags)
{
    struct dev_pm_opp *opp;
    int ret;

    opp = devfreq_recommended_opp(dev, freq, flags);
    if (IS_ERR(opp))
        return PTR_ERR(opp);

    /* OPP 框架自动处理 clk+regulator 的升降顺序 */
    ret = dev_pm_opp_set_opp(dev, opp);
    dev_pm_opp_put(opp);
    return ret;
}
```

### 20.3 实现 passive devfreq 子设备

```c
static struct devfreq_passive_data my_passive_data = {
    .parent_type = DEVFREQ_PARENT_DEV,
    /* .parent 会在 probe 时通过 phandle 查找 */
};

static int my_slave_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;

    /* 通过 DT phandle 找到父 devfreq 设备 */
    my_passive_data.parent = devfreq_get_devfreq_by_phandle(dev,
                                 "devfreq", 0);
    if (IS_ERR(my_passive_data.parent))
        return -EPROBE_DEFER;

    dev_pm_opp_of_add_table(dev);

    priv->devfreq = devm_devfreq_add_device(dev, &my_profile,
                        DEVFREQ_GOV_PASSIVE, &my_passive_data);
    return PTR_ERR_OR_ZERO(priv->devfreq);
}
```

DT 配置：

```dts
slave_bus: bus@... {
    /* 通过 phandle 引用父 devfreq 设备 */
    devfreq = <&master_bus>;
    operating-points-v2 = <&slave_opp_table>;
};
```

---

## 21. 常见问题与调试方法

### 21.1 OPP 未生效排查

**问题**：设备频率无法切换到 OPP 表中的最高频率。

**排查步骤**：

```bash
# 1. 确认 OPP 表已正确加载
cat /sys/kernel/debug/opp/<device>/opp_summary

# 期望输出示例：
# OPP Table (device: ff9a0000.gpu):
#  OPP: 200000000, enabled: true, rate: 200000000
#  OPP: 400000000, enabled: true, rate: 400000000
#  OPP: 800000000, enabled: false, rate: 800000000  <- 被禁用？

# 2. 检查当前频率范围约束
cat /sys/class/devfreq/ff9a0000.gpu/min_freq
cat /sys/class/devfreq/ff9a0000.gpu/max_freq

# 3. 检查 PM QoS 约束
cat /sys/kernel/debug/pm_qos/dev_pm_qos_<device>

# 4. 检查热限制
cat /sys/class/thermal/cooling_device*/cur_state
```

**常见原因**：
- `opp-supported-hw` 过滤导致 OPP 不可用（芯片版本不匹配）
- 热管理通过 PM QoS 限制了 max_freq
- `dev_pm_opp_disable()` 被调用禁用了特定 OPP

### 21.2 devfreq 不调频排查

**问题**：设备频率始终保持不变，不响应负载变化。

**排查步骤**：

```bash
# 1. 确认 devfreq 设备已注册
ls /sys/class/devfreq/

# 2. 确认 governor 正在运行
cat /sys/class/devfreq/<device>/governor

# 3. 查看 polling_interval（0 表示轮询禁用）
cat /sys/class/devfreq/<device>/polling_interval

# 4. 手动触发一次更新（userspace governor）
echo performance > /sys/class/devfreq/<device>/governor
echo <device_freq> > /sys/class/devfreq/<device>/userspace/set_freq

# 5. 开启 devfreq trace 观察调频行为
echo 1 > /sys/kernel/debug/tracing/events/devfreq/enable
cat /sys/kernel/debug/tracing/trace | grep devfreq_frequency
```

**常见原因**：
- `polling_ms = 0`：轮询被禁用，需要 IRQ 驱动或手动触发
- `get_dev_status` 返回 `busy_time = total_time`（负载 100%，但频率已经最高）
- `min_freq == max_freq`（频率被 QoS 限制到同一个点）

### 21.3 devfreq 频率闪烁（频繁跳变）

**问题**：设备频率在两个相邻级别之间来回振荡。

**原因分析**：

设置 simple_ondemand governor，`upthreshold = 90`，`downdifferential = 5`：
- 当负载在 85%-90% 之间时，`devfreq_simple_ondemand_func` 返回"维持当前频率"
- 若负载恰好在 85% 边界附近波动，就会出现 "维持"→"降频"→"升频" 的振荡

**调优方案**：

```bash
# 增大 downdifferential（加大降频滞后区间，减小振荡）
# 通过 sysfs 写入（若驱动支持）

# 或者通过驱动代码配置：
struct devfreq_simple_ondemand_data data = {
    .upthreshold = 80,
    .downdifferential = 15,  // 更大的差值减小振荡
};
```

### 21.4 使用 ftrace 分析 DVFS 行为

```bash
# 开启 devfreq 和 clk、regulator 相关 trace
echo 1 > /sys/kernel/debug/tracing/events/devfreq/enable
echo 1 > /sys/kernel/debug/tracing/events/clk/clk_set_rate/enable
echo 1 > /sys/kernel/debug/tracing/events/regulator/enable

# 运行负载
stress-ng --matrix 4 --timeout 10s

# 读取 trace
cat /sys/kernel/debug/tracing/trace | head -100
```

典型输出：

```
devfreq_monitor: ff9a0000.gpu busy=72 total=100 freq=400000000
devfreq_frequency: ff9a0000.gpu new=400000000 old=200000000
clk_set_rate: clk=gpu_clk new_rate=400000000
regulator_set_voltage: vdd_gpu min=900000 max=900000
```

### 21.5 OPP 调试接口使用

```bash
# 查看所有设备的 OPP 摘要
cat /sys/kernel/debug/opp/opp_summary

# 查看特定设备的详细 OPP 信息
ls /sys/kernel/debug/opp/
cat /sys/kernel/debug/opp/<device>/opp_table
```

---

## 附录：关键函数速查

### OPP 框架 API

| 函数 | 文件:行 | 说明 |
|------|---------|------|
| `dev_pm_opp_set_rate()` | `core.c:1413` | 按频率切换 OPP（含 clk+regulator） |
| `dev_pm_opp_set_opp()` | `core.c:1481` | 按 OPP 指针切换 |
| `dev_pm_opp_adjust_voltage()` | `core.c` | 运行时调整电压范围 |
| `dev_pm_opp_find_freq_ceil()` | `core.c` | 查找 >= freq 的最小 OPP |
| `dev_pm_opp_find_freq_floor()` | `core.c` | 查找 <= freq 的最大 OPP |
| `dev_pm_opp_of_add_table()` | `of.c` | 从 DT 解析并添加 OPP 表 |
| `dev_pm_opp_get_opp_table()` | `core.c:1701` | 获取设备 OPP 表引用 |
| `dev_pm_opp_enable()` | `core.c` | 使能指定频率的 OPP |
| `dev_pm_opp_disable()` | `core.c` | 禁用指定频率的 OPP |
| `dev_pm_opp_add()` | `core.c` | 动态添加 OPP |
| `dev_pm_opp_remove()` | `core.c` | 动态删除 OPP |
| `dev_pm_opp_get_voltage()` | `core.c` | 获取 OPP 的目标电压 |
| `dev_pm_opp_get_freq()` | `core.c` | 获取 OPP 的频率 |
| `dev_pm_opp_get_opp_count()` | `core.c` | 获取可用 OPP 数量 |
| `dev_pm_opp_xlate_required_opp()` | `core.c` | 通过 required-opps 映射跨设备 OPP |
| `_set_opp()` | `core.c:1297` | OPP 切换内部实现（升降频安全顺序） |
| `_find_opp_table()` | `core.c:76` | 通过设备指针查找 OPP 表 |
| `_find_freq_ceil()` | `core.c` | 内部频率向上查找 |
| `_allocate_opp_table()` | `core.c:1525` | 分配新 OPP 表 |
| `_update_opp_table_clk()` | `core.c:1581` | 获取设备时钟句柄 |

### devfreq API

| 函数 | 文件:行 | 说明 |
|------|---------|------|
| `devfreq_add_device()` | `devfreq.c:800` | 注册设备到 devfreq 框架 |
| `devfreq_remove_device()` | `devfreq.c:991` | 从 devfreq 框架注销 |
| `devm_devfreq_add_device()` | `devfreq.c:1036` | 资源管理版注册 |
| `update_devfreq()` | `devfreq.c:439` | 触发频率重评估 |
| `devfreq_update_target()` | `devfreq.c:400` | 带频率参数的更新入口 |
| `devfreq_set_target()` | `devfreq.c:344` | 实际执行频率切换 |
| `devfreq_monitor_start()` | `devfreq.c:482` | 启动周期性监控 |
| `devfreq_monitor_stop()` | `devfreq.c:520` | 停止周期性监控 |
| `devfreq_monitor_suspend()` | `devfreq.c:549` | 挂起监控 |
| `devfreq_monitor_resume()` | `devfreq.c:571` | 恢复监控 |
| `devfreq_update_interval()` | `devfreq.c:614` | 更新轮询间隔 |
| `devfreq_recommended_opp()` | `devfreq.c` | 查找推荐 OPP（devfreq 桥接） |
| `devfreq_get_freq_range()` | `devfreq.c:122` | 获取当前有效频率范围 |
| `devfreq_update_status()` | `devfreq.c:213` | 更新频率转换统计 |
| `devfreq_suspend_device()` | `devfreq.c:1152` | 设备级挂起 |
| `devfreq_resume_device()` | `devfreq.c:1189` | 设备级恢复 |
| `devfreq_suspend()` | `devfreq.c:1226` | 系统级全局挂起 |
| `devfreq_resume()` | `devfreq.c:1247` | 系统级全局恢复 |
| `devfreq_add_governor()` | `devfreq.c:1266` | 注册 governor |
| `devfreq_remove_governor()` | `devfreq.c:1357` | 注销 governor |
| `devfreq_get_devfreq_by_phandle()` | `devfreq.c:1095` | 通过 DT phandle 查找 devfreq |
| `devfreq_notify_transition()` | `devfreq.c:321` | 发送频率转换通知 |

### devfreq 事件 API

| 函数 | 文件:行 | 说明 |
|------|---------|------|
| `devfreq_event_add_edev()` | `devfreq-event.c` | 注册事件设备 |
| `devfreq_event_enable_edev()` | `devfreq-event.c` | 启用事件设备 |
| `devfreq_event_disable_edev()` | `devfreq-event.c` | 禁用事件设备 |
| `devfreq_event_set_event()` | `devfreq-event.c` | 配置计数事件类型 |
| `devfreq_event_get_event()` | `devfreq-event.c` | 读取事件计数值 |
| `devfreq_event_get_edev_by_phandle()` | `devfreq-event.c` | 通过 DT phandle 查找事件设备 |

### 热管理 API

| 函数 | 文件:行 | 说明 |
|------|---------|------|
| `devfreq_cooling_em_register()` | `devfreq_cooling.c` | 注册 devfreq 冷却设备（含 EM） |
| `devfreq_cooling_unregister()` | `devfreq_cooling.c` | 注销冷却设备 |
| `devfreq_cooling_get_max_state()` | `devfreq_cooling.c:64` | 获取最大冷却状态 |
| `devfreq_cooling_set_cur_state()` | `devfreq_cooling.c:84` | 设置当前冷却状态（限频） |
| `devfreq_cooling_get_requested_power()` | `devfreq_cooling.c:190` | 向热框架报告功耗 |

### 关键宏与常量

| 符号 | 定义位置 | 说明 |
|------|---------|------|
| `DEVFREQ_MAX_FREQ` | `devfreq.h` | `ULONG_MAX`，表示请求最高频率 |
| `DEVFREQ_MIN_FREQ` | `devfreq.h` | `0`，表示请求最低频率 |
| `DEVFREQ_FLAG_LEAST_UPPER_BOUND` | `devfreq.h:73` | 频率查找标志：GLB（向下取整） |
| `DEVFREQ_GOV_FLAG_IMMUTABLE` | `devfreq-governor.h` | governor 不可运行时切换 |
| `DEVFREQ_GOV_FLAG_IRQ_DRIVEN` | `devfreq-governor.h` | IRQ 驱动模式，不用轮询 |
| `DEVFREQ_GOV_ATTR_POLLING_INTERVAL` | `devfreq-governor.h` | governor 支持 sysfs 调整轮询间隔 |
| `DEVFREQ_PRECHANGE` | `devfreq.h:29` | 频率变更前通知 |
| `DEVFREQ_POSTCHANGE` | `devfreq.h:30` | 频率变更后通知 |
| `DEVFREQ_GOV_START` | `devfreq-governor.h:21` | governor 启动事件 |
| `DEVFREQ_GOV_STOP` | `devfreq-governor.h:22` | governor 停止事件 |

---

*由 Claude Code 分析生成*

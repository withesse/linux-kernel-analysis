# Linux 内核 Common Clock Framework (CCF) 深度分析

> 分析基于 Linux 内核源码，主要文件：
> - `drivers/clk/clk.c`（共 5598 行，CCF 核心实现）
> - `include/linux/clk-provider.h`（时钟提供者 API）
> - `include/linux/clk.h`（时钟消费者 API）
> - `drivers/clk/clk-divider.c`（分频器实现）
> - `drivers/clk/clk-mux.c`（多路选择器实现）
> - `drivers/clk/clk-gate.c`（门控时钟实现）

---

## 目录

1. [CCF 背景与设计目标](#1-ccf-背景与设计目标)
2. [整体架构：三层设计](#2-整体架构三层设计)
3. [核心数据结构](#3-核心数据结构)
4. [clk_ops 操作集](#4-clk_ops-操作集)
5. [引用计数与使能计数](#5-引用计数与使能计数)
6. [时钟类型详解](#6-时钟类型详解)
7. [时钟树与频率级联传播](#7-时钟树与频率级联传播)
8. [clk_notifier：频率变更通知链](#8-clk_notifier频率变更通知链)
9. [设备树 Binding](#9-设备树-binding)
10. [debugfs：时钟树导出](#10-debugfs时钟树导出)
11. [clk_bulk_* API：批量时钟管理](#11-clk_bulk_-api批量时钟管理)
12. [锁机制与并发安全](#12-锁机制与并发安全)
13. [时钟注册与注销流程](#13-时钟注册与注销流程)
14. [未使用时钟的自动关闭](#14-未使用时钟的自动关闭)
15. [Runtime PM 集成](#15-runtime-pm-集成)
16. [clk_rate_request 与频率协商机制](#16-clk_rate_request-与频率协商机制)
17. [复合时钟（clk_composite）](#17-复合时钟clk_composite)
18. [固定因子时钟（clk_fixed_factor）](#18-固定因子时钟clk_fixed_factor)
19. [分数分频器（clk_fractional_divider）](#19-分数分频器clk_fractional_divider)
20. [时钟速率保护：clk_rate_exclusive_get/put](#20-时钟速率保护clk_rate_exclusive_getput)
21. [CLK_IS_CRITICAL 与关键时钟保护机制](#21-clk_is_critical-与关键时钟保护机制)
22. [CLK_IGNORE_UNUSED 与调试标志](#22-clk_ignore_unused-与调试标志)
23. [设备树时钟节点深度解析](#23-设备树时钟节点深度解析)
24. [时钟注册完整流程：__clk_core_init 深度分析](#24-时钟注册完整流程__clk_core_init-深度分析)
25. [消费者 API：clk_get / clk_put 实现分析](#25-消费者-apiclk_get--clk_put-实现分析)
26. [assigned-clocks：声明式时钟配置深度解析](#26-assigned-clocks声明式时钟配置深度解析)
27. [of_clk_init：设备树驱动的时钟初始化顺序](#27-of_clk_init设备树驱动的时钟初始化顺序)
28. [与 DVFS 的协作：clk_set_rate 触发调压全流程](#28-与-dvfs-的协作clk_set_rate-触发调压全流程)
29. [clk_set_rate 完整调用链路分析](#29-clk_set_rate-完整调用链路分析)
30. [clk_set_parent 的引用计数迁移机制](#30-clk_set_parent-的引用计数迁移机制)
31. [时钟精度（accuracy）与相位（phase）管理](#31-时钟精度accuracy与相位phase管理)
32. [占空比（duty cycle）控制](#32-占空比duty-cycle控制)
33. [CLK_OF_DECLARE 与早期时钟初始化](#33-clk_of_declare-与早期时钟初始化)
34. [clk_nodrv_ops：时钟注销保护机制](#34-clk_nodrv_ops时钟注销保护机制)
35. [时钟调试实战：debugfs 深度使用指南](#35-时钟调试实战debugfs-深度使用指南)
36. [常见问题与陷阱](#36-常见问题与陷阱)
37. [附录：关键函数速查表](#附录关键函数速查表)
38. [附录：clk_flags 标志位速查表](#附录clk_flags-标志位速查表)

---

## 1. CCF 背景与设计目标

在 CCF 引入之前（Linux 3.4 之前），各 SoC 厂商各自维护时钟管理代码，架构高度碎片化，重复代码大量存在。CCF 由 Jeremy Kerr（Canonical）和 Mike Turquette（Linaro）在 2010-2012 年间设计实现，目标是为 Linux 内核提供一套统一的时钟管理抽象层。

**设计原则：**

- 将时钟硬件操作（provider 层）与时钟使用（consumer 层）彻底解耦
- 通过操作集（`clk_ops`）抽象硬件差异，驱动只需实现少数几个回调
- 统一管理时钟树（clock tree）中的父子关系
- 提供引用计数机制保证时钟资源的正确生命周期管理
- 与设备树（Device Tree）深度集成，支持声明式时钟配置

源码头部说明（`drivers/clk/clk.c` 第 1-7 行）：

```c
// SPDX-License-Identifier: GPL-2.0
/*
 * Copyright (C) 2010-2011 Canonical Ltd <jeremy.kerr@canonical.com>
 * Copyright (C) 2011-2012 Linaro Ltd <mturquette@linaro.org>
 *
 * Standard functionality for the common clock API.
 * See Documentation/driver-api/clk.rst
 */
```

---

## 2. 整体架构：三层设计

CCF 采用经典的三层架构，将时钟的物理实体、硬件适配器和消费者句柄分别抽象为三个独立的结构体：

```
+------------------------------------------------------------------+
|                     Consumer Layer（消费者层）                    |
|                                                                  |
|  struct clk (per-consumer handle)                                |
|  +-----------+  +-----------+  +-----------+                     |
|  | clk (dev1)|  | clk (dev2)|  | clk (dev3)|  ...               |
|  | min_rate  |  | min_rate  |  | exclusive |                     |
|  | max_rate  |  | max_rate  |  | _count    |                     |
|  +-----------+  +-----------+  +-----------+                     |
|        |               |               |                         |
|        +---------------+---------------+                         |
|                        | (clks_node hlist)                       |
+------------------------+----------------------------------------+
|                     Core Layer（核心层）                          |
|                                                                  |
|  struct clk_core (单例，全局唯一)                                 |
|  +----------------------------------------------------------+    |
|  | name, ops, hw, rate, enable_count, prepare_count        |    |
|  | parent, children, flags, notifier_count                 |    |
|  | min_rate, max_rate, accuracy, phase, duty               |    |
|  | hashtable_node, child_node, dentry (debugfs)            |    |
|  +----------------------------------------------------------+    |
|        |                                                         |
+--------|--------------------------------------------------------+
|        |              HW Layer（硬件适配层）                      |
|        v                                                         |
|  struct clk_hw (嵌入到具体硬件结构体中)                           |
|  +---------------------------+                                   |
|  | core (-> clk_core)        |                                   |
|  | clk  (-> per-user clk)    |                                   |
|  | init (-> clk_init_data)   |                                   |
|  +---------------------------+                                   |
|        |                                                         |
|  struct clk_gate / clk_divider / clk_mux / clk_fixed_rate ...   |
|  (硬件特定结构，包含寄存器地址、位偏移等)                           |
+------------------------------------------------------------------+
```

**三层的职责：**

| 层次 | 结构体 | 职责 |
|------|--------|------|
| Consumer | `struct clk` | 每个消费者（驱动）持有独立句柄，记录 min/max 频率约束和独占计数 |
| Core | `struct clk_core` | 全局唯一的时钟核心，维护引用计数、速率、父子关系、通知链 |
| HW | `struct clk_hw` | 硬件适配器，嵌入具体时钟类型结构体，连接 core 与硬件操作 |

**关键指针关系（`drivers/clk/clk.c` 第 109-118 行）：**

```c
struct clk {
    struct clk_core *core;       // 指向唯一的 clk_core
    struct device   *dev;        // 持有该句柄的设备
    const char      *dev_id;
    const char      *con_id;
    unsigned long    min_rate;   // 该消费者要求的最低频率
    unsigned long    max_rate;   // 该消费者要求的最高频率
    unsigned int     exclusive_count;  // 速率独占计数
    struct hlist_node clks_node; // 挂入 clk_core.clks 链表
};
```

---

## 3. 核心数据结构

### 3.1 struct clk_core

`clk_core` 是 CCF 的核心，在全局哈希表中唯一注册。定义于 `drivers/clk/clk.c` 第 66-104 行：

```c
struct clk_core {
    const char          *name;           // 时钟名称（全局唯一）
    const struct clk_ops *ops;           // 硬件操作集指针
    struct clk_hw       *hw;             // 指向 HW 适配器
    struct module       *owner;          // 所属内核模块
    struct device       *dev;            // 关联的设备
    struct hlist_node    rpm_node;       // 挂入 runtime PM 列表
    struct device_node  *of_node;        // DT 节点

    // 父子关系
    struct clk_core     *parent;         // 当前父时钟
    struct clk_parent_map *parents;      // 所有可能父时钟的映射表
    u8                   num_parents;    // 可能的父时钟数量
    u8                   new_parent_index; // 速率变更时的新父索引

    // 速率信息
    unsigned long        rate;           // 当前速率（Hz）
    unsigned long        req_rate;       // 请求速率（用于边界变更后重新设置）
    unsigned long        new_rate;       // 速率变更计算中的新速率
    struct clk_core     *new_parent;     // 速率变更时的新父时钟
    struct clk_core     *new_child;      // 即将成为子时钟的节点

    unsigned long        flags;          // CLK_SET_RATE_PARENT 等标志位
    bool                 orphan;         // 是否处于孤儿状态
    bool                 rpm_enabled;    // 是否启用 runtime PM

    // 引用计数
    unsigned int         enable_count;   // 原子使能计数（spinlock 保护）
    unsigned int         prepare_count;  // 睡眠准备计数（mutex 保护）
    unsigned int         protect_count;  // 速率保护计数

    unsigned long        min_rate;       // 最低频率约束
    unsigned long        max_rate;       // 最高频率约束
    unsigned long        accuracy;       // 精度（ppb）
    int                  phase;          // 相位偏移（度）
    struct clk_duty      duty;           // 占空比

    // 树形结构
    struct hlist_head    children;       // 子时钟链表头
    struct hlist_node    child_node;     // 挂入父时钟 children 链表的节点
    struct hlist_node    hashtable_node; // 挂入全局哈希表的节点
    struct hlist_head    clks;           // 所有消费者句柄链表

    unsigned int         notifier_count; // 注册的通知器数量

#ifdef CONFIG_DEBUG_FS
    struct dentry       *dentry;         // debugfs 目录条目
    struct hlist_node    debug_node;     // debugfs 链表节点
#endif
    struct kref          ref;            // 内核引用计数（用于注销时释放）
};
```

### 3.2 struct clk_hw

`clk_hw` 是连接核心层与硬件层的桥梁，必须嵌入到具体的硬件时钟结构体中（`include/linux/clk-provider.h` 第 326-330 行）：

```c
struct clk_hw {
    struct clk_core          *core;  // 指回 clk_core
    struct clk               *clk;   // 默认 per-user 句柄
    const struct clk_init_data *init; // 注册时的初始化数据，注册后设为 NULL
};
```

### 3.3 struct clk_init_data

注册时提供的初始化数据（`include/linux/clk-provider.h` 第 299-308 行）：

```c
struct clk_init_data {
    const char              *name;
    const struct clk_ops    *ops;
    // 以下三个字段只能指定其中一个
    const char * const      *parent_names;    // 字符串父时钟名（旧式）
    const struct clk_parent_data *parent_data; // 结构体父时钟数据（新式）
    const struct clk_hw    **parent_hws;      // 直接指针（内部时钟用）
    u8                       num_parents;
    unsigned long            flags;
};
```

### 3.4 全局数据结构

`drivers/clk/clk.c` 第 30-54 行定义了全局的数据结构：

```c
// 锁：两把锁对应两个操作上下文
static DEFINE_SPINLOCK(enable_lock);   // 保护 enable_count，用于原子上下文
static DEFINE_MUTEX(prepare_lock);    // 保护 prepare_count，可睡眠

// 哈希表：O(1) 查找时钟（9位哈希，512个桶）
#define CLK_HASH_BITS 9
static DEFINE_HASHTABLE(clk_hashtable, CLK_HASH_BITS);

// 全局链表
static HLIST_HEAD(clk_root_list);     // 根时钟列表（无父时钟）
static HLIST_HEAD(clk_orphan_list);   // 孤儿时钟列表（父尚未注册）
static LIST_HEAD(clk_notifier_list);  // 频率通知器链表
static HLIST_HEAD(clk_rpm_list);      // 使用 runtime PM 的时钟列表
```

### 3.5 struct clk_parent_map

`clk_parent_map` 是 CCF 内部用于缓存父时钟信息的结构体，避免每次都进行字符串查找（`drivers/clk/clk.c` 第 57-64 行）：

```c
struct clk_parent_map {
    const struct clk_hw  *hw;       // 直接 hw 指针（parent_hws 方式）
    struct clk_core      *core;     // 已解析的 clk_core（缓存）
    const char           *fw_name;  // DT fw_name（parent_data 方式）
    const char           *name;     // 全局名称字符串（parent_names 方式）
    int                   index;    // DT phandle 索引
};
```

**父时钟解析优先级（`drivers/clk/clk.c` 第 478-507 行）：**

```
解析顺序（clk_core_fill_parent_index）：
  1. parent_map[i].hw != NULL   -> 直接使用 hw->core（最高效）
  2. parent_map[i].core != NULL -> 使用缓存的 core（已解析）
  3. parent_map[i].fw_name      -> 通过 DT fw_name 查找
  4. parent_map[i].name         -> 通过全局名称字符串查找（最慢）
  5. parent_map[i].index >= 0   -> 通过 DT phandle 索引查找
```

---

## 4. clk_ops 操作集

`clk_ops` 是时钟驱动与 CCF 框架交互的核心接口，定义于 `include/linux/clk-provider.h` 第 234-269 行：

```c
struct clk_ops {
    // --- 准备/就绪操作（可睡眠，mutex 上下文）---
    int   (*prepare)(struct clk_hw *hw);
    void  (*unprepare)(struct clk_hw *hw);
    int   (*is_prepared)(struct clk_hw *hw);
    void  (*unprepare_unused)(struct clk_hw *hw);  // 仅 clk_disable_unused 调用

    // --- 使能/禁用操作（原子，spinlock 上下文）---
    int   (*enable)(struct clk_hw *hw);
    void  (*disable)(struct clk_hw *hw);
    int   (*is_enabled)(struct clk_hw *hw);
    void  (*disable_unused)(struct clk_hw *hw);    // 仅 clk_disable_unused 调用

    // --- 上下文保存/恢复（suspend/resume）---
    int   (*save_context)(struct clk_hw *hw);
    void  (*restore_context)(struct clk_hw *hw);

    // --- 速率计算 ---
    unsigned long (*recalc_rate)(struct clk_hw *hw, unsigned long parent_rate);
    long          (*round_rate)(struct clk_hw *hw, unsigned long rate,
                                unsigned long *parent_rate);
    int           (*determine_rate)(struct clk_hw *hw,
                                    struct clk_rate_request *req);

    // --- 父时钟操作 ---
    int   (*set_parent)(struct clk_hw *hw, u8 index);
    u8    (*get_parent)(struct clk_hw *hw);

    // --- 速率设置 ---
    int   (*set_rate)(struct clk_hw *hw, unsigned long rate,
                      unsigned long parent_rate);
    int   (*set_rate_and_parent)(struct clk_hw *hw, unsigned long rate,
                                  unsigned long parent_rate, u8 index);

    // --- 精度/相位/占空比 ---
    unsigned long (*recalc_accuracy)(struct clk_hw *hw,
                                      unsigned long parent_accuracy);
    int   (*get_phase)(struct clk_hw *hw);
    int   (*set_phase)(struct clk_hw *hw, int degrees);
    int   (*get_duty_cycle)(struct clk_hw *hw, struct clk_duty *duty);
    int   (*set_duty_cycle)(struct clk_hw *hw, struct clk_duty *duty);

    // --- 生命周期 ---
    int   (*init)(struct clk_hw *hw);
    void  (*terminate)(struct clk_hw *hw);
    void  (*debug_init)(struct clk_hw *hw, struct dentry *dentry);
};
```

### 4.1 prepare/unprepare vs enable/disable

CCF 将时钟启用分为两个阶段，对应不同的执行上下文：

```
时钟使用顺序：
  clk_prepare()     <- 可睡眠，加 prepare_mutex
       |
       v
  clk_enable()      <- 原子，加 enable_spinlock（禁中断）
       |
       v
  [使用时钟]
       |
       v
  clk_disable()     <- 原子，加 enable_spinlock
       |
       v
  clk_unprepare()   <- 可睡眠，加 prepare_mutex

  便捷函数：
  clk_prepare_enable()   = clk_prepare() + clk_enable()
  clk_disable_unprepare() = clk_disable() + clk_unprepare()
```

**为什么需要两个阶段？**

- `prepare/unprepare`：用于需要睡眠的初始化操作（例如通过 I2C 控制外部时钟芯片、申请内存等）
- `enable/disable`：用于快速的寄存器写操作，必须是原子的（可在中断上下文调用）

`clk_core_prepare()` 实现（`drivers/clk/clk.c` 第 1100-1147 行）的关键逻辑：

```c
static int clk_core_prepare(struct clk_core *core)
{
    if (core->prepare_count == 0) {
        ret = clk_pm_runtime_get(core);          // 确保设备已 runtime resume
        ret = clk_core_prepare(core->parent);    // 先递归准备父时钟
        if (core->ops->prepare)
            ret = core->ops->prepare(core->hw);  // 调用硬件 prepare 回调
    }
    core->prepare_count++;                       // 引用计数递增
    if (core->flags & CLK_SET_RATE_GATE)
        clk_core_rate_protect(core);             // 若有 GATE 标志则保护速率
    return 0;
}
```

`clk_core_enable()` 实现（`drivers/clk/clk.c` 第 1238-1272 行）：

```c
static int clk_core_enable(struct clk_core *core)
{
    if (core->enable_count == 0) {
        ret = clk_core_enable(core->parent);     // 先递归使能父时钟
        if (core->ops->enable)
            ret = core->ops->enable(core->hw);   // 调用硬件 enable 回调
    }
    core->enable_count++;
    return 0;
}
```

### 4.2 recalc_rate / round_rate / determine_rate

频率计算的三个相关回调：

| 回调 | 用途 | 返回值 |
|------|------|--------|
| `recalc_rate` | 从寄存器重新计算当前频率 | 计算出的频率（Hz） |
| `round_rate` | 给定目标频率，返回实际可达的最近频率 | 四舍五入后的频率 |
| `determine_rate` | 更完整的频率协商，可同时更新 parent_rate | 0 成功，负值失败 |

`determine_rate` 优先于 `round_rate`（`drivers/clk/clk.c` 第 1592-1603 行）：

```c
if (clk_core_rate_is_protected(core)) {
    req->rate = core->rate;            // 速率被保护，直接返回当前速率
} else if (core->ops->determine_rate) {
    return core->ops->determine_rate(core->hw, req);  // 优先用 determine_rate
} else if (core->ops->round_rate) {
    rate = core->ops->round_rate(core->hw, req->rate,
                                 &req->best_parent_rate);
    req->rate = rate;
}
```

### 4.3 ops 合法性校验

CCF 在 `__clk_core_init()` 中对 `clk_ops` 进行严格校验（`drivers/clk/clk.c` 第 3921-3964 行），防止不完整的实现导致运行时崩溃：

```c
// set_rate 必须配套 round_rate 或 determine_rate，以及 recalc_rate
if (core->ops->set_rate &&
    !((core->ops->round_rate || core->ops->determine_rate) &&
      core->ops->recalc_rate)) {
    pr_err("...");
    ret = -EINVAL;
}

// set_parent 必须配套 get_parent
if (core->ops->set_parent && !core->ops->get_parent) {
    pr_err("...");
    ret = -EINVAL;
}

// set_parent 还需要 determine_rate（用于父时钟切换时的速率协商）
if (core->ops->set_parent && !core->ops->determine_rate) {
    pr_err("...");
    ret = -EINVAL;
}

// 多父时钟必须有 get_parent
if (core->num_parents > 1 && !core->ops->get_parent) {
    pr_err("...");
    ret = -EINVAL;
}
```

---

## 5. 引用计数与使能计数

CCF 维护两套独立的引用计数，分别由不同的锁保护：

```
                  prepare_count (mutex 保护)
                  +---> 每次 clk_prepare() 加 1
                  +---> 每次 clk_unprepare() 减 1
                  +---> 减为 0 时调用 ops->unprepare()

clk_core
  |
  +-- enable_count (spinlock 保护)
        +---> 每次 clk_enable() 加 1
        +---> 每次 clk_disable() 减 1
        +---> 减为 0 时调用 ops->disable()

  +-- protect_count
        +---> clk_rate_exclusive_get() 加 1
        +---> clk_rate_exclusive_put() 减 1
        +---> 非 0 时禁止修改频率
```

**关键约束（`drivers/clk/clk.c` 第 1047-1061 行）：**

```c
static void clk_core_unprepare(struct clk_core *core)
{
    if (--core->prepare_count > 0)
        return;

    // prepare_count == 0 时必须保证 enable_count 也为 0
    WARN(core->enable_count > 0, "Unpreparing enabled %s\n", core->name);

    if (core->ops->unprepare)
        core->ops->unprepare(core->hw);

    clk_core_unprepare(core->parent);  // 递归解准备父时钟
    clk_pm_runtime_put(core);
}
```

**`CLK_IS_CRITICAL` 标志**：

对于系统关键时钟（如 CPU 主频），设置 `CLK_IS_CRITICAL` 标志后，框架会拒绝 disable/unprepare 操作：

```c
if (WARN(core->enable_count == 1 && core->flags & CLK_IS_CRITICAL,
    "Disabling critical %s\n", core->name))
    return;
```

**`is_prepared` 和 `is_enabled` 的软件回退**：

若驱动未实现 `is_prepared`/`is_enabled`，CCF 使用软件计数器作为回退（`drivers/clk/clk.c` 第 294-360 行）：

```c
static bool clk_core_is_prepared(struct clk_core *core)
{
    if (!core->ops->is_prepared)
        return core->prepare_count;  // 软件计数器回退

    return core->ops->is_prepared(core->hw);
}

static bool clk_core_is_enabled(struct clk_core *core)
{
    if (!core->ops->is_enabled)
        return core->enable_count;   // 软件计数器回退

    return core->ops->is_enabled(core->hw);
}
```

---

## 6. 时钟类型详解

CCF 提供了 5 种基础时钟类型，对应实际硬件中最常见的时钟模块。

### 6.1 固定频率时钟（clk_fixed_rate）

最简单的时钟类型，频率在编译时固定。定义于 `include/linux/clk-provider.h` 第 352-357 行：

```c
struct clk_fixed_rate {
    struct clk_hw   hw;
    unsigned long   fixed_rate;      // 固定频率（Hz）
    unsigned long   fixed_accuracy;  // 固定精度（ppb）
    unsigned long   flags;
};
```

`clk_ops` 只需实现 `recalc_rate`，直接返回 `fixed_rate`。典型用例：晶振（XTAL）时钟。

注册宏（`include/linux/clk-provider.h` 第 380-382 行）：

```c
#define clk_hw_register_fixed_rate(dev, name, parent_name, flags, fixed_rate) \
    __clk_hw_register_fixed_rate((dev), NULL, (name), (parent_name), NULL, \
                                 NULL, (flags), (fixed_rate), 0, 0, false)
```

### 6.2 门控时钟（clk_gate）

通过寄存器中的一个 bit 控制时钟的使能/禁用。定义于 `include/linux/clk-provider.h` 第 526-532 行：

```c
struct clk_gate {
    struct clk_hw   hw;
    void __iomem   *reg;      // 控制寄存器地址
    u8              bit_idx;  // 控制位的索引
    u8              flags;    // CLK_GATE_SET_TO_DISABLE 等
    spinlock_t     *lock;     // 寄存器访问锁
};
```

**关键 flags：**
- `CLK_GATE_SET_TO_DISABLE`：逻辑反转，写 1 禁用，写 0 使能
- `CLK_GATE_HIWORD_MASK`：高 16 位为 mask，低 16 位为数据（Rockchip 风格）
- `CLK_GATE_BIG_ENDIAN`：大端寄存器访问

使能/禁用逻辑（`drivers/clk/clk-gate.c` 第 56-89 行）：

```c
static void clk_gate_endisable(struct clk_hw *hw, int enable)
{
    int set = gate->flags & CLK_GATE_SET_TO_DISABLE ? 1 : 0;
    set ^= enable;  // enable XOR set2dis

    if (gate->flags & CLK_GATE_HIWORD_MASK) {
        reg = BIT(gate->bit_idx + 16);  // mask 位在高 16 位
        if (set)
            reg |= BIT(gate->bit_idx);
    } else {
        reg = clk_gate_readl(gate);
        if (set)
            reg |= BIT(gate->bit_idx);
        else
            reg &= ~BIT(gate->bit_idx);
    }
    clk_gate_writel(gate, reg);
}
```

gate 的 `clk_ops`（`drivers/clk/clk-gate.c` 第 120-124 行）：

```c
const struct clk_ops clk_gate_ops = {
    .enable    = clk_gate_enable,
    .disable   = clk_gate_disable,
    .is_enabled = clk_gate_is_enabled,
};
```

### 6.3 分频器时钟（clk_divider）

通过寄存器中的位域控制分频比。定义于 `include/linux/clk-provider.h` 第 713-721 行：

```c
struct clk_divider {
    struct clk_hw   hw;
    void __iomem   *reg;    // 寄存器地址
    u8              shift;  // 位域起始位
    u8              width;  // 位域宽度（位数）
    u16             flags;  // CLK_DIVIDER_* 标志
    const struct clk_div_table *table;  // 查找表（非线性分频比）
    spinlock_t     *lock;
};
```

**分频模式标志（`include/linux/clk-provider.h` 第 726-734 行）：**

```c
#define CLK_DIVIDER_ONE_BASED       BIT(0)  // 寄存器值即分频比（无+1）
#define CLK_DIVIDER_POWER_OF_TWO    BIT(1)  // 分频比 = 2^寄存器值
#define CLK_DIVIDER_ALLOW_ZERO      BIT(2)  // 允许零值
#define CLK_DIVIDER_HIWORD_MASK     BIT(3)  // 高字节 mask 模式
#define CLK_DIVIDER_ROUND_CLOSEST   BIT(4)  // 四舍五入而非向上取整
#define CLK_DIVIDER_READ_ONLY       BIT(5)  // 只读，不可修改
#define CLK_DIVIDER_MAX_AT_ZERO     BIT(6)  // 0 表示最大分频
#define CLK_DIVIDER_BIG_ENDIAN      BIT(7)  // 大端模式
#define CLK_DIVIDER_EVEN_INTEGERS   BIT(8)  // 仅偶数分频（2,4,6,8...）
```

**最优分频比计算（`drivers/clk/clk-divider.c` 第 295-348 行）：**

当设置了 `CLK_SET_RATE_PARENT` 时，分频器会遍历所有可能的分频值，向父时钟协商最优速率：

```c
static int clk_divider_bestdiv(...)
{
    if (!(clk_hw_get_flags(hw) & CLK_SET_RATE_PARENT)) {
        // 父速率固定，直接计算最优分频
        bestdiv = _div_round(table, parent_rate, rate, flags);
        return bestdiv;
    }

    // 遍历所有合法分频值
    for (i = _next_div(table, 0, flags); i <= maxdiv;
         i = _next_div(table, i, flags)) {
        // 向父时钟询问 rate*i 的最近可达速率
        parent_rate = clk_hw_round_rate(parent, rate * i);
        now = DIV_ROUND_UP_ULL((u64)parent_rate, i);
        if (_is_best_div(rate, now, best, flags)) {
            bestdiv = i;
            best = now;
            *best_parent_rate = parent_rate;
        }
    }
}
```

**速率计算（`drivers/clk/clk-divider.c` 第 136-152 行）：**

```c
unsigned long divider_recalc_rate(struct clk_hw *hw, unsigned long parent_rate,
                                  unsigned int val, ...)
{
    div = _get_div(table, val, flags, width);
    return DIV_ROUND_UP_ULL((u64)parent_rate, div);  // 向上取整
}
```

### 6.4 多路选择器时钟（clk_mux）

从多个输入时钟中选择一个作为输出。定义于 `include/linux/clk-provider.h` 第 976-1002 行：

```c
struct clk_mux {
    struct clk_hw   hw;
    void __iomem   *reg;    // 选择寄存器
    const u32      *table;  // 寄存器值到父时钟索引的映射表
    u32             mask;   // 位域 mask
    u8              shift;  // 位域偏移
    u8              flags;  // CLK_MUX_* 标志
    spinlock_t     *lock;
};
```

父时钟选择实现（`drivers/clk/clk-mux.c` 第 99-127 行）：

```c
static int clk_mux_set_parent(struct clk_hw *hw, u8 index)
{
    // 将软件索引（0, 1, 2...）转换为寄存器值
    u32 val = clk_mux_index_to_val(mux->table, mux->flags, index);

    spin_lock_irqsave(mux->lock, flags);

    if (mux->flags & CLK_MUX_HIWORD_MASK) {
        reg = mux->mask << (mux->shift + 16);  // mask 在高 16 位
    } else {
        reg = clk_mux_readl(mux);
        reg &= ~(mux->mask << mux->shift);     // 清除原有值
    }
    reg |= val << mux->shift;
    clk_mux_writel(mux, reg);

    spin_unlock_irqrestore(mux->lock, flags);
    return 0;
}
```

mux 的 `clk_ops`（`drivers/clk/clk-mux.c` 第 137-146 行）：

```c
const struct clk_ops clk_mux_ops = {
    .get_parent     = clk_mux_get_parent,     // 读取当前父时钟
    .set_parent     = clk_mux_set_parent,     // 切换父时钟
    .determine_rate = clk_mux_determine_rate, // 协商最优父时钟和速率
};

const struct clk_ops clk_mux_ro_ops = {       // 只读 mux
    .get_parent     = clk_mux_get_parent,
};
```

**最优父时钟选择算法（`drivers/clk/clk.c` 第 717-771 行）：**

`clk_mux_determine_rate_flags()` 遍历所有可能的父时钟，选择能提供最接近目标频率（且不超过）的父时钟：

```c
int clk_mux_determine_rate_flags(struct clk_hw *hw,
                                  struct clk_rate_request *req,
                                  unsigned long flags)
{
    // 若 CLK_SET_RATE_NO_REPARENT，只考虑当前父时钟
    if (core->flags & CLK_SET_RATE_NO_REPARENT)
        return clk_core_determine_rate_no_reparent(hw, req);

    // 遍历所有父时钟，找最优
    for (i = 0; i < num_parents; i++) {
        parent = clk_core_get_parent_by_index(core, i);
        if (mux_is_better_rate(req->rate, parent_rate, best, flags)) {
            best_parent = parent;
            best = parent_rate;
        }
    }
    req->best_parent_hw = best_parent->hw;
    req->best_parent_rate = best;
    req->rate = best;
    return 0;
}
```

### 6.5 PLL 时钟

PLL（Phase-Locked Loop，锁相环）是 SoC 中最复杂的时钟类型，通常由 SoC 厂商实现专用驱动。CCF 没有提供通用的 PLL 实现，但规定了接口规范：

PLL 通常实现以下 ops：
- `prepare`：上电并等待 PLL 锁定（需要睡眠，因此在 prepare 中完成）
- `unprepare`：PLL 下电
- `recalc_rate`：根据 N/M/P 等分频寄存器计算输出频率
- `round_rate` / `determine_rate`：计算最优 N/M/P 组合
- `set_rate`：写入计算好的 N/M/P 到硬件寄存器

典型 PLL 频率公式：

```
output_rate = (input_rate * N) / (M * P)

其中：
  N = VCO 倍频系数
  M = 输入分频
  P = 输出后分频
```

---

## 7. 时钟树与频率级联传播

### 7.1 时钟树结构

CCF 将所有时钟组织成一棵树（实际上可能是森林）：

```
clk_root_list
    |
    +-- xtal (fixed, 24MHz)           <- 根时钟（无父）
    |     |
    |     +-- pll_cpu (PLL)           <- CPU PLL
    |     |     |
    |     |     +-- cpu_mux (mux)     <- CPU 时钟选择器
    |     |           |
    |     |           +-- cpu_clk (gate+div)
    |     |
    |     +-- pll_periph (PLL)        <- 外设 PLL
    |           |
    |           +-- ahb_div (divider) <- AHB 总线
    |           |     |
    |           |     +-- ahb_gate (gate)  <- AHB 门控
    |           |
    |           +-- apb_div (divider) <- APB 总线
    |
clk_orphan_list
    |
    +-- some_clk (父时钟尚未注册)     <- 孤儿时钟
```

时钟在 `clk_core` 中通过 `parent`/`children` 字段维护树形关系：

```c
// clk_core 中的树形节点
struct clk_core *parent;         // 指向父节点
struct hlist_head children;      // 子节点链表头
struct hlist_node child_node;    // 挂入父节点 children 链表
```

### 7.2 CLK_SET_RATE_PARENT 级联传播

`CLK_SET_RATE_PARENT` 是控制速率变更能否向上传播的关键标志（`include/linux/clk-provider.h` 第 21 行）：

```c
#define CLK_SET_RATE_PARENT  BIT(2)  /* 将速率变更请求传播给父时钟 */
```

**不带 CLK_SET_RATE_PARENT 的速率设置：**

```
clk_set_rate(clk_C, 100MHz)
    |
    v
clk_C.round_rate(100MHz, &parent_rate)
    父时钟速率不变，只在本级分频
    |
    v
clk_C.set_rate(100MHz, parent_rate)
```

**带 CLK_SET_RATE_PARENT 的速率设置（级联传播）：**

```
clk_set_rate(clk_C, 100MHz)
    |
    v
clk_calc_new_rates(clk_C, 100MHz)     <-- 计算新速率，确定拓扑顶点
    |
    +-- clk_C.determine_rate(100MHz)
           |
           +-- clk_B.round_rate(100MHz * div)  <- 向上协商
                  |
                  +-- clk_A.round_rate(...)      <- 继续向上
    |
    v
top = clk_A (速率变更从最顶层开始)
    |
    v
clk_propagate_rate_change(top, PRE_RATE_CHANGE)  <- 发送预通知
    |
    v
clk_change_rate(top)               <- 从顶层开始实际变更
    +-- clk_A.set_rate(new_rate_A)
    +-- clk_B.set_rate(new_rate_B)
    +-- clk_C.set_rate(new_rate_C)
    |
    v
POST_RATE_CHANGE 通知              <- 发送后通知
```

**`clk_calc_new_rates()` 实现（`drivers/clk/clk.c` 第 2270-2370 行）：**

该函数向上遍历时钟树，找到需要变更速率的最顶层时钟节点，并预计算整条链路的新速率。关键在于 `top` 指针的更新：当 `CLK_SET_RATE_PARENT` 触发父时钟速率变更时，`top` 会被提升到父时钟。

**`clk_change_rate()` 实现（`drivers/clk/clk.c` 第 2395-2481 行）：**

```c
static void clk_change_rate(struct clk_core *core)
{
    // 处理 CLK_SET_RATE_UNGATE：需要时钟运行才能设置速率
    if (core->flags & CLK_SET_RATE_UNGATE) {
        clk_core_prepare(core);
        clk_core_enable_lock(core);
    }

    // 若需要同时切换父时钟和速率，调用 set_rate_and_parent
    if (core->new_parent && core->new_parent != core->parent) {
        if (core->ops->set_rate_and_parent) {
            skip_set_rate = true;
            core->ops->set_rate_and_parent(core->hw, core->new_rate,
                                           best_parent_rate,
                                           core->new_parent_index);
        } else if (core->ops->set_parent) {
            core->ops->set_parent(core->hw, core->new_parent_index);
        }
    }

    if (!skip_set_rate && core->ops->set_rate)
        core->ops->set_rate(core->hw, core->new_rate, best_parent_rate);

    // 重新计算实际速率（可能与请求有偏差）
    core->rate = clk_recalc(core, best_parent_rate);

    // 发送 POST_RATE_CHANGE 通知
    if (core->notifier_count && old_rate != core->rate)
        __clk_notify(core, POST_RATE_CHANGE, old_rate, core->rate);

    // 递归更新子时钟
    hlist_for_each_entry_safe(child, tmp, &core->children, child_node)
        clk_change_rate(child);
}
```

### 7.3 父时钟查找与孤儿时钟

当时钟注册时，若父时钟尚未注册，该时钟进入 `clk_orphan_list`。每当新时钟注册时，CCF 会尝试重新收养孤儿（`drivers/clk/clk.c` 第 3840-3878 行）：

```c
static void clk_core_reparent_orphans_nolock(void)
{
    hlist_for_each_entry_safe(orphan, tmp2, &clk_orphan_list, child_node) {
        struct clk_core *parent = __clk_init_parent(orphan);
        if (parent) {
            __clk_set_parent_before(orphan, parent);
            __clk_set_parent_after(orphan, parent, NULL);
            __clk_recalc_accuracies(orphan);
            __clk_recalc_rates(orphan, true, 0);
            orphan->req_rate = orphan->rate;
        }
    }
}
```

### 7.4 clk_set_parent

切换 mux 类时钟的父时钟时，CCF 需要处理引用计数的迁移（`drivers/clk/clk.c` 第 2104-2200 行）：

```
clk_set_parent(clk, new_parent):
    1. 若时钟已 prepared，先 prepare+enable 新父时钟
    2. 更新拓扑（clk_reparent）
    3. 调用 ops->set_parent() 写硬件寄存器
    4. 减少旧父时钟的引用计数
    5. 重新计算速率
```

---

## 8. clk_notifier：频率变更通知链

### 8.1 数据结构

通知链相关结构体定义于 `include/linux/clk.h` 第 39-75 行：

```c
// 通知类型
#define PRE_RATE_CHANGE   BIT(0)  // 速率即将改变（可在此处阻止）
#define POST_RATE_CHANGE  BIT(1)  // 速率已改变（必须返回 OK）
#define ABORT_RATE_CHANGE BIT(2)  // 速率变更被中止（回滚通知）

// 每个被监视的时钟对应一个 clk_notifier
struct clk_notifier {
    struct clk                  *clk;           // 被监视的时钟
    struct srcu_notifier_head    notifier_head; // SRCU 通知器链表头
    struct list_head             node;          // 挂入全局 clk_notifier_list
};

// 通知回调收到的数据
struct clk_notifier_data {
    struct clk   *clk;
    unsigned long old_rate;   // 旧速率
    unsigned long new_rate;   // 新速率
};
```

CCF 使用 **SRCU（Sleepable RCU）通知器**，这允许通知回调在睡眠上下文中执行，同时保证取消注册的安全性。

### 8.2 通知注册与触发流程

```
clk_notifier_register(clk, nb):
    1. 遍历 clk_notifier_list，查找是否已有该 clk 的 notifier
    2. 若无，分配新的 struct clk_notifier，初始化 SRCU 链表头
    3. srcu_notifier_chain_register() 添加 nb
    4. clk->core->notifier_count++

速率变更时的通知流程：
    clk_core_set_rate_nolock()
        |
        +-- clk_propagate_rate_change(top, PRE_RATE_CHANGE)
        |       |
        |       +-- __clk_speculate_rates(core, parent_rate)
        |               |
        |               +-- __clk_notify(core, PRE_RATE_CHANGE, old, new)
        |               |       使用 srcu_notifier_call_chain()
        |               |       若回调返回 NOTIFY_BAD -> 中止速率变更
        |               |
        |               +-- 递归子时钟
        |
        +-- clk_change_rate(top)   <- 实际变更
        |
        +-- POST_RATE_CHANGE 通知（在 clk_change_rate 内触发）
```

### 8.3 使用示例

```c
static int my_clk_notifier(struct notifier_block *nb,
                            unsigned long event, void *data)
{
    struct clk_notifier_data *ndata = data;

    switch (event) {
    case PRE_RATE_CHANGE:
        // 频率即将从 ndata->old_rate 变为 ndata->new_rate
        // 若无法接受，返回 NOTIFY_BAD
        if (ndata->new_rate > MAX_RATE)
            return NOTIFY_BAD;
        return NOTIFY_OK;

    case POST_RATE_CHANGE:
        // 频率已经变更，更新本地状态
        update_local_divider(ndata->new_rate);
        return NOTIFY_OK;

    case ABORT_RATE_CHANGE:
        // 变更被中止，速率回到 old_rate
        return NOTIFY_OK;
    }
    return NOTIFY_DONE;
}

// 注册
static struct notifier_block my_nb = { .notifier_call = my_clk_notifier };
clk_notifier_register(clk, &my_nb);

// 注销
clk_notifier_unregister(clk, &my_nb);

// devm 版本（自动在设备销毁时注销）
devm_clk_notifier_register(dev, clk, &my_nb);
```

---

## 9. 设备树 Binding

### 9.1 时钟提供者（Provider）

时钟提供者通过 `#clock-cells` 属性声明它可以提供的时钟数量：

```dts
// 单个时钟提供者（如固定频率晶振）
xtal: clock-xtal {
    compatible = "fixed-clock";
    #clock-cells = <0>;            /* 引用时不需要额外参数 */
    clock-frequency = <24000000>;  /* 24 MHz */
};

// 多时钟提供者（如 SoC 内部 CCU）
ccu: clock-controller@1c20000 {
    compatible = "allwinner,sun50i-h6-ccu";
    reg = <0x01c20000 0x400>;
    clocks = <&xtal>, <&osc32k>;
    clock-names = "hosc", "losc";
    #clock-cells = <1>;            /* 引用时需要 1 个参数（时钟索引）*/
    #reset-cells = <1>;
};
```

提供者驱动通过 `of_clk_add_hw_provider()` 注册（`drivers/clk/clk.c` 第 5043-5077 行）：

```c
of_clk_add_hw_provider(np, of_clk_hw_onecell_get, hw_data);
```

`of_clk_hw_onecell_get()` 根据 DT 中的参数（索引）返回对应的 `clk_hw` 指针。

### 9.2 时钟消费者（Consumer）

时钟消费者通过 `clocks` 和 `clock-names` 属性引用时钟：

```dts
uart0: serial@1c28000 {
    compatible = "snps,dw-apb-uart";
    reg = <0x01c28000 0x400>;
    clocks = <&ccu CLK_BUS_UART0>, <&ccu CLK_UART0>;
    clock-names = "bus", "uart";   /* 与 clocks 一一对应 */
    interrupts = <GIC_SPI 0 IRQ_TYPE_LEVEL_HIGH>;
};
```

驱动中获取时钟：

```c
// 通过名称获取
struct clk *bus_clk = devm_clk_get(dev, "bus");
struct clk *uart_clk = devm_clk_get(dev, "uart");

// 或通过 bulk API 一次获取多个
static const char * const uart_clk_names[] = { "bus", "uart" };
struct clk_bulk_data clks[2];

clk_bulk_get(dev, 2, clks);
```

DT 解析流程（`drivers/clk/clk.c` 第 5168-5199 行）：

```c
// of_parse_clkspec() 解析 clocks 属性
// 支持两种方式：
//   of_parse_clkspec(np, -1, "uart", &args);  // 按名称
//   of_parse_clkspec(np, 1, NULL, &args);     // 按索引
```

### 9.3 assigned-clocks：声明式频率配置

`assigned-clocks` 允许在 DT 中直接指定时钟的初始频率和父时钟，无需修改驱动代码：

```dts
&ccu {
    assigned-clocks = <&ccu CLK_CPU>, <&ccu CLK_AHB>;
    assigned-clock-parents = <&ccu CLK_PLL_CPU>;  /* CLK_CPU 的父时钟 */
    assigned-clock-rates = <1008000000>, <200000000>; /* 频率 */
};
```

该功能由 `drivers/clk/clk-conf.c` 实现，在 `of_clk_set_defaults()` 中被调用，通常在时钟提供者注册后立即执行（`drivers/clk/clk.c` 第 5027 行）：

```c
ret = of_clk_set_defaults(np, true);
```

### 9.4 父时钟查找机制

CCF 支持三种方式指定父时钟，优先级依次降低（`drivers/clk/clk.c` 第 478-507 行）：

```
1. parent_hws 数组（直接指针，最高效，适用于同一 controller 内的时钟）
   |
   v
2. parent_data 中的 fw_name（DT clock-names 属性名，跨 controller 引用）
   |
   v
3. parent_names 字符串（全局时钟名，兼容旧代码，不推荐）
```

---

## 10. debugfs：时钟树导出

CCF 在 `CONFIG_DEBUG_FS` 开启时，将整个时钟树导出到 `/sys/kernel/debug/clk/`。

### 10.1 目录结构

```
/sys/kernel/debug/clk/
    clk_summary              <- 文本格式时钟树摘要
    clk_dump                 <- JSON 格式时钟树转储
    clk_orphan_summary       <- 孤儿时钟摘要
    clk_orphan_dump          <- 孤儿时钟 JSON 转储
    xtal/
        clk_rate             <- 读：当前频率；写：强制设置（需 CLOCK_ALLOW_WRITE_DEBUGFS）
        clk_prepare_count    <- prepare 引用计数
        clk_enable_count     <- enable 引用计数
        clk_protect_count    <- 速率保护计数
        clk_notifier_count   <- 通知器数量
        clk_accuracy         <- 精度（ppb）
        clk_flags            <- 标志位（文本格式）
        clk_min_rate         <- 最低频率约束
        clk_max_rate         <- 最高频率约束
        clk_phase            <- 相位偏移
        clk_duty_cycle       <- 占空比
    pll_cpu/
        clk_rate
        clk_parent           <- 当前父时钟名
        clk_possible_parents <- 所有可能的父时钟
        ...
```

### 10.2 debugfs 初始化

（`drivers/clk/clk.c` 第 3790-3832 行）debugfs 初始化为 `late_initcall`，因为 CCF 在早期启动时可能已注册大量时钟，而 debugfs 要到较晚才可用：

```c
static int __init clk_debug_init(void)
{
    rootdir = debugfs_create_dir("clk", NULL);

    debugfs_create_file("clk_summary", 0444, rootdir, ...);
    debugfs_create_file("clk_dump", 0444, rootdir, ...);

    // 为所有已注册的时钟创建 debugfs 条目
    hlist_for_each_entry(core, &clk_debug_list, debug_node)
        clk_debug_create_one(core, rootdir);

    inited = 1;
    return 0;
}
late_initcall(clk_debug_init);
```

每个时钟的 debugfs 条目在 `clk_debug_create_one()` 中创建（`drivers/clk/clk.c` 第 3702-3745 行）：

```c
static void clk_debug_create_one(struct clk_core *core, struct dentry *pdentry)
{
    root = debugfs_create_dir(core->name, pdentry);
    core->dentry = root;

    debugfs_create_file("clk_rate", clk_rate_mode, root, core, &clk_rate_fops);
    debugfs_create_u32("clk_prepare_count", 0444, root, &core->prepare_count);
    debugfs_create_u32("clk_enable_count", 0444, root, &core->enable_count);
    debugfs_create_u32("clk_protect_count", 0444, root, &core->protect_count);
    debugfs_create_u32("clk_notifier_count", 0444, root, &core->notifier_count);
    // ...
    if (core->ops->debug_init)
        core->ops->debug_init(core->hw, core->dentry);  // 驱动自定义条目
}
```

### 10.3 常用调试命令

```bash
# 查看完整时钟树（频率、使能状态、准备状态）
cat /sys/kernel/debug/clk/clk_summary

# 查看特定时钟的当前频率
cat /sys/kernel/debug/clk/cpu_clk/clk_rate

# 查看使能计数（> 0 表示时钟正在使用）
cat /sys/kernel/debug/clk/ahb/clk_enable_count

# 查看时钟标志
cat /sys/kernel/debug/clk/pll_cpu/clk_flags

# 查看所有可能的父时钟
cat /sys/kernel/debug/clk/cpu_mux/clk_possible_parents
```

**clk_summary 输出示例格式：**

```
                      enable  prepare  protect                                 duty
   clock             count   count    count        rate   accuracy phase  cycle
-------------------------------------------------------------------------------------
 xtal                    1       1        0    24000000          0     0  50000/100000
    pll_cpu               1       1        0  1008000000          0     0  50000/100000
       cpu_mux            1       1        0  1008000000          0     0  50000/100000
          cpu_clk         1       1        0  1008000000          0     0  50000/100000
```

---

## 11. clk_bulk_* API：批量时钟管理

当驱动需要同时管理多个时钟时，`clk_bulk_*` API 简化了代码并提供原子操作语义。

### 11.1 数据结构

```c
// include/linux/clk.h 第 87-90 行
struct clk_bulk_data {
    const char *id;    // 时钟消费者 ID（对应 DT 的 clock-names）
    struct clk *clk;   // 获取成功后填入
};
```

### 11.2 API 列表

| API | 说明 |
|-----|------|
| `clk_bulk_get(dev, n, clks)` | 一次获取 n 个时钟，任意失败则全部释放 |
| `clk_bulk_get_optional(dev, n, clks)` | 同上，但允许时钟不存在（返回 NULL） |
| `clk_bulk_get_all(dev, &clks)` | 获取设备所有时钟（数量自动探测） |
| `clk_bulk_prepare(n, clks)` | 批量 prepare |
| `clk_bulk_enable(n, clks)` | 批量 enable（任意失败则回滚已使能的） |
| `clk_bulk_prepare_enable(n, clks)` | prepare + enable 一步完成 |
| `clk_bulk_disable(n, clks)` | 批量 disable |
| `clk_bulk_unprepare(n, clks)` | 批量 unprepare |
| `clk_bulk_disable_unprepare(n, clks)` | disable + unprepare 一步完成 |
| `clk_bulk_put(n, clks)` | 释放所有时钟 |
| `devm_clk_bulk_get(dev, n, clks)` | managed 版本，自动释放 |
| `devm_clk_bulk_get_all(dev, &clks)` | managed + 自动探测版本 |
| `devm_clk_bulk_get_optional_enable(dev, n, clks)` | managed + 可选 + 自动使能 |

### 11.3 典型使用模式

```c
// 驱动探针函数中
struct my_dev {
    struct clk_bulk_data clks[3];
    // ...
};

static int my_probe(struct platform_device *pdev)
{
    struct my_dev *dev;
    int ret;

    dev->clks[0].id = "bus";
    dev->clks[1].id = "core";
    dev->clks[2].id = "ref";

    // 获取所有时钟
    ret = devm_clk_bulk_get(&pdev->dev, 3, dev->clks);
    if (ret)
        return ret;

    // 使能所有时钟
    ret = clk_bulk_prepare_enable(3, dev->clks);
    if (ret)
        return ret;

    // ... 使用时钟 ...

    return 0;
}

static void my_remove(struct platform_device *pdev)
{
    struct my_dev *dev = platform_get_drvdata(pdev);
    clk_bulk_disable_unprepare(3, dev->clks);
    // devm_clk_bulk_get 会自动 clk_bulk_put
}
```

---

## 12. 锁机制与并发安全

CCF 的并发安全由两把锁和一套可重入机制共同保证。

### 12.1 双锁设计

```
prepare_lock (mutex)                    enable_lock (spinlock)
+-------------------------------+       +----------------------------+
| 可睡眠操作                    |       | 原子操作（禁中断）         |
| clk_prepare / clk_unprepare   |       | clk_enable / clk_disable   |
| clk_set_rate                  |       |                            |
| clk_set_parent                |       | 保护：enable_count         |
| clk_notifier_register         |       |                            |
| 保护：prepare_count, rate,    |       | 可在中断上下文调用：        |
|        parent, flags, etc.    |       | clk_enable() / clk_disable()|
+-------------------------------+       +----------------------------+
```

### 12.2 可重入锁机制

为防止递归调用时死锁，两把锁均实现了可重入机制（`drivers/clk/clk.c` 第 221-287 行）：

```c
static void clk_prepare_lock(void)
{
    if (!mutex_trylock(&prepare_lock)) {
        if (prepare_owner == current) {  // 同一线程递归调用
            prepare_refcnt++;            // 引用计数递增，直接返回
            return;
        }
        mutex_lock(&prepare_lock);       // 其他线程，正常等待
    }
    prepare_owner = current;
    prepare_refcnt = 1;
}
```

enable_lock 同样实现了可重入（`drivers/clk/clk.c` 第 249-280 行）：

```c
static unsigned long clk_enable_lock(void)
{
    if (!IS_ENABLED(CONFIG_SMP) ||
        !spin_trylock_irqsave(&enable_lock, flags)) {
        if (enable_owner == current) {
            enable_refcnt++;
            __acquire(enable_lock);
            if (!IS_ENABLED(CONFIG_SMP))
                local_save_flags(flags);
            return flags;
        }
        spin_lock_irqsave(&enable_lock, flags);
    }
    enable_owner = current;
    enable_refcnt = 1;
    return flags;
}
```

### 12.3 锁的嵌套规则

CCF 明确规定了锁的获取顺序，防止死锁：

```
prepare_lock 必须在 enable_lock 之前获取：

clk_prepare():
    acquire prepare_lock
    ... do work ...
    maybe acquire enable_lock (for enable_count migration)
    release enable_lock
    release prepare_lock

clk_enable():
    acquire enable_lock
    ... do work ...
    release enable_lock
    (不会持有 enable_lock 的情况下去获取 prepare_lock)
```

---

## 13. 时钟注册与注销流程

### 13.1 注册流程

```
clk_hw_register(dev, hw)
    |
    v
__clk_register(dev, np, hw)         <- 分配并初始化 clk_core
    |
    +-- hw->init = NULL              <- 注册后清空 init 指针
    |
    +-- kzalloc clk_core             <- 分配核心结构体
    |
    +-- kref_init(&core->ref)        <- 初始化引用计数
    |
    +-- clk_core_populate_parent_map <- 复制父时钟映射表
    |
    +-- alloc_clk(core, NULL, NULL)  <- 分配默认消费者句柄 hw->clk
    |
    +-- clk_core_link_consumer       <- 链接到 core->clks 链表
    |
    v
__clk_core_init(core)                <- 核心初始化
    |
    +-- 获取 prepare_lock
    |
    +-- core->hw->core = core        <- 建立 hw <-> core 双向链接
    |
    +-- 合法性校验（ops 完整性）
    |
    +-- core->ops->init()            <- 可选的硬件初始化回调
    |
    +-- __clk_init_parent(core)      <- 查找并建立父子关系
    |       如找不到父时钟 -> 加入 orphan_list
    |
    +-- hash_add(clk_hashtable)      <- 加入全局哈希表
    |
    +-- 计算 accuracy、phase、duty
    |
    +-- rate = clk_recalc(core, parent_rate)  <- 初始化速率
    |
    +-- CLK_IS_CRITICAL 时立即 prepare+enable
    |
    +-- clk_core_reparent_orphans_nolock() <- 尝试收养孤儿时钟
    |
    +-- clk_debug_register(core)     <- 注册 debugfs 条目
    |
    +-- 释放 prepare_lock
```

### 13.2 注销流程

注销时需要处理仍有消费者的情况（`drivers/clk/clk.c` 第 4556-4612 行）：

```c
void clk_unregister(struct clk *clk)
{
    clk_debug_unregister(clk->core);
    clk_prepare_lock();

    // 将 ops 替换为空操作集，保护仍持有句柄的消费者
    flags = clk_enable_lock();
    clk->core->ops = &clk_nodrv_ops;   // 防止悬空调用
    clk_enable_unlock(flags);

    if (ops->terminate)
        ops->terminate(clk->core->hw); // 清理硬件资源

    // 将子时钟重新挂入 orphan_list
    hlist_for_each_entry_safe(child, t, &clk->core->children, child_node)
        clk_core_set_parent_nolock(child, NULL);

    hash_del(&clk->core->hashtable_node);
    hlist_del_init(&clk->core->child_node);

    clk_prepare_unlock();
    kref_put(&clk->core->ref, __clk_release);
    free_clk(clk);
}
```

---

## 14. 未使用时钟的自动关闭

CCF 在系统启动后期，通过 `late_initcall_sync` 自动关闭所有未被任何消费者使用的时钟，降低功耗（`drivers/clk/clk.c` 第 1519-1558 行）：

```c
static int __init clk_disable_unused(void)
{
    if (clk_ignore_unused) {  // 内核参数 clk_ignore_unused 可跳过
        pr_warn("clk: Not disabling unused clocks\n");
        return 0;
    }

    pr_info("clk: Disabling unused clocks\n");

    ret = clk_pm_runtime_get_all();  // 确保所有时钟提供者已 runtime resume
    clk_prepare_lock();

    // 深度优先遍历，先禁用子时钟
    hlist_for_each_entry(core, &clk_root_list, child_node)
        clk_disable_unused_subtree(core);  // 调用 ops->disable_unused 或 ops->disable

    // 再解准备子时钟
    hlist_for_each_entry(core, &clk_root_list, child_node)
        clk_unprepare_unused_subtree(core);

    clk_prepare_unlock();
    clk_pm_runtime_put_all();

    return 0;
}
late_initcall_sync(clk_disable_unused);
```

**跳过自动关闭的条件：**
- `enable_count > 0`：有消费者正在使用
- `CLK_IGNORE_UNUSED` 标志：驱动声明不允许关闭（如某些调试时钟）
- `CLK_IS_CRITICAL` 标志：系统关键时钟，永不关闭

内核参数 `clk_ignore_unused` 可用于调试：

```
# 启动时在 cmdline 添加，跳过未使用时钟关闭（方便调试）
clk_ignore_unused
```

---

## 15. Runtime PM 集成

CCF 与内核 Runtime PM 深度集成，确保时钟操作时对应的设备已处于活跃状态（`drivers/clk/clk.c` 第 121-218 行）：

### 15.1 RPM 初始化

```c
static void clk_pm_runtime_init(struct clk_core *core)
{
    struct device *dev = core->dev;

    if (dev && pm_runtime_enabled(dev)) {
        core->rpm_enabled = true;
        // 加入 RPM 时钟列表，用于 clk_disable_unused 时统一 get/put
        hlist_add_head(&core->rpm_node, &clk_rpm_list);
    }
}
```

### 15.2 RPM 与时钟操作的交互

```c
// clk_prepare 内部
static int clk_core_prepare(struct clk_core *core)
{
    if (core->prepare_count == 0) {
        ret = clk_pm_runtime_get(core);  // pm_runtime_resume_and_get()
        // ...
        if (ret) goto runtime_put;
    }
    // ...
}

// clk_unprepare 内部
static void clk_core_unprepare(struct clk_core *core)
{
    // ...
    clk_core_unprepare(core->parent);
    clk_pm_runtime_put(core);  // pm_runtime_put_sync()
}
```

### 15.3 clk_disable_unused 中的 RPM 处理

为避免 `clk_disable_unused_subtree()` 持有 `prepare_lock` 时调用 RPM 导致死锁，CCF 在进入 `prepare_lock` 之前先统一对所有 RPM 时钟执行 `runtime_get`，完成后再统一释放：

```c
ret = clk_pm_runtime_get_all();   // 在 prepare_lock 外，统一 resume 所有时钟提供者
clk_prepare_lock();
// ... 关闭未使用时钟 ...
clk_prepare_unlock();
clk_pm_runtime_put_all();         // 统一 put
```

---

## 16. clk_rate_request 与频率协商机制

### 16.1 struct clk_rate_request

`clk_rate_request` 是频率协商的载体，在 `determine_rate` 调用链中传递约束信息（`include/linux/clk-provider.h` 第 58-80 行）：

```c
struct clk_rate_request {
    struct clk_core *core;           // 发起请求的时钟
    unsigned long    rate;           // 请求的目标频率（会被调整）
    unsigned long    min_rate;       // 最低频率约束（来自消费者）
    unsigned long    max_rate;       // 最高频率约束（来自消费者）
    unsigned long    best_parent_rate; // 协商后父时钟应提供的速率
    struct clk_hw   *best_parent_hw;   // 协商后的最优父时钟
};
```

**初始化流程（`drivers/clk/clk.c` 第 1620-1654 行）：**

```c
static void clk_core_init_rate_req(struct clk_core *core,
                                   struct clk_rate_request *req,
                                   unsigned long rate)
{
    memset(req, 0, sizeof(*req));
    req->max_rate = ULONG_MAX;     // 初始化为无上限
    req->core = core;
    req->rate = rate;
    clk_core_get_boundaries(core, &req->min_rate, &req->max_rate);

    parent = core->parent;
    if (parent) {
        req->best_parent_hw = parent->hw;
        req->best_parent_rate = parent->rate;  // 当前父速率作为初始值
    }
}
```

### 16.2 频率协商链路

```
clk_set_rate(clk, target_rate)
    |
    v
clk_core_set_rate_nolock(core, target_rate)
    |
    v
clk_core_req_round_rate_nolock(core, target_rate)
    |
    v
clk_core_init_rate_req(core, &req, target_rate)    <- 初始化 req
    |
    v
clk_core_round_rate_nolock(core, &req)
    |
    +-- 若 core 有 determine_rate/round_rate:
    |       调用 -> 填充 req.rate 和 req.best_parent_rate/hw
    |
    +-- 若 core 无，向上传递:
            clk_core_round_rate_nolock(parent, &req)
    |
    v
返回协商后的 req.rate
```

### 16.3 clk_hw_init_rate_request 与 clk_hw_forward_rate_request

复合时钟和自定义时钟可通过这两个辅助函数构建父时钟的请求（`include/linux/clk-provider.h` 第 68-76 行）：

```c
// 为 hw 初始化一个新的速率请求
void clk_hw_init_rate_request(const struct clk_hw *hw,
                               struct clk_rate_request *req,
                               unsigned long rate);

// 将现有请求转发给父时钟
void clk_hw_forward_rate_request(const struct clk_hw *hw,
                                  const struct clk_rate_request *old_req,
                                  const struct clk_hw *parent,
                                  struct clk_rate_request *req,
                                  unsigned long parent_rate);
```

这两个函数在 `clk-composite.c` 的 `clk_composite_determine_rate()` 中大量使用，用于遍历所有父时钟寻找最优解。

---

## 17. 复合时钟（clk_composite）

### 17.1 设计思想

`clk_composite` 是 CCF 中最灵活的时钟类型，它将 mux、rate（divider/multiplier）、gate 三个子组件组合成一个统一的时钟对象，通过代理模式将各操作转发给相应子组件（`drivers/clk/clk-composite.c`）：

```
clk_composite
+------------------------------------------+
|  mux_hw  +  mux_ops    (父时钟选择)      |
|  rate_hw +  rate_ops   (速率调整)        |
|  gate_hw +  gate_ops   (使能/禁用)       |
|                                          |
|  composite_ops (代理层，按需转发)         |
+------------------------------------------+
```

### 17.2 数据结构

```c
struct clk_composite {
    struct clk_hw   hw;

    struct clk_ops  ops;        // 动态构建的复合 ops

    // 子组件
    struct clk_hw  *mux_hw;
    struct clk_hw  *rate_hw;
    struct clk_hw  *gate_hw;

    const struct clk_ops *mux_ops;
    const struct clk_ops *rate_ops;
    const struct clk_ops *gate_ops;
};
```

### 17.3 动态 ops 构建（`drivers/clk/clk-composite.c` 第 237-330 行）

注册时根据传入的子组件组合，动态填充 `composite_ops`：

```c
// 仅当 mux_hw 存在时设置父时钟相关 ops
if (mux_hw && mux_ops) {
    clk_composite_ops->get_parent = clk_composite_get_parent;
    if (mux_ops->set_parent)
        clk_composite_ops->set_parent = clk_composite_set_parent;
}

// 仅当 rate_hw 存在时设置速率相关 ops
if (rate_hw && rate_ops) {
    clk_composite_ops->recalc_rate = clk_composite_recalc_rate;
    if (rate_ops->determine_rate)
        clk_composite_ops->determine_rate = clk_composite_determine_rate;
    else if (rate_ops->round_rate)
        clk_composite_ops->round_rate = clk_composite_round_rate;
    if (rate_ops->set_rate)
        clk_composite_ops->set_rate = clk_composite_set_rate;
}

// 同时有 mux 和 rate 时支持原子切换
if (mux_hw && rate_hw && mux_ops->set_parent && rate_ops->set_rate)
    clk_composite_ops->set_rate_and_parent = clk_composite_set_rate_and_parent;

// gate 相关 ops
if (gate_hw && gate_ops) {
    clk_composite_ops->is_enabled = clk_composite_is_enabled;
    clk_composite_ops->enable     = clk_composite_enable;
    clk_composite_ops->disable    = clk_composite_disable;
}
```

### 17.4 set_rate_and_parent 的原子性保证

当同时需要切换父时钟和设置速率时，`clk_composite_set_rate_and_parent()` 保证操作的原子性，并根据当前速率与目标速率的大小关系决定操作顺序：

```c
static int clk_composite_set_rate_and_parent(struct clk_hw *hw,
                                              unsigned long rate,
                                              unsigned long parent_rate,
                                              u8 index)
{
    temp_rate = rate_ops->recalc_rate(rate_hw, parent_rate);
    if (temp_rate > rate) {
        // 先降频再切父（避免瞬间超频）
        rate_ops->set_rate(rate_hw, rate, parent_rate);
        mux_ops->set_parent(mux_hw, index);
    } else {
        // 先切父再升频（避免瞬间低频）
        mux_ops->set_parent(mux_hw, index);
        rate_ops->set_rate(rate_hw, rate, parent_rate);
    }
    return 0;
}
```

---

## 18. 固定因子时钟（clk_fixed_factor）

### 18.1 数据结构与功能

固定因子时钟以固定的倍频/分频比对父时钟进行变换（`include/linux/clk-provider.h`）：

```
output_rate = parent_rate * mult / div
```

适用场景：总线时钟的固定分频、PLL 后的固定倍频等。

```c
struct clk_fixed_factor {
    struct clk_hw   hw;
    unsigned int    mult;       // 倍频系数
    unsigned int    div;        // 分频系数
    unsigned long   acc;        // 固定精度（可选）
    unsigned int    flags;      // CLK_FIXED_FACTOR_FIXED_ACCURACY
};
```

### 18.2 ops 实现（`drivers/clk/clk-fixed-factor.c` 第 24-80 行）

```c
static unsigned long clk_factor_recalc_rate(struct clk_hw *hw,
                                             unsigned long parent_rate)
{
    struct clk_fixed_factor *fix = to_clk_fixed_factor(hw);
    unsigned long long int rate;

    rate = (unsigned long long int)parent_rate * fix->mult;
    do_div(rate, fix->div);
    return (unsigned long)rate;
}

static int clk_factor_determine_rate(struct clk_hw *hw,
                                      struct clk_rate_request *req)
{
    struct clk_fixed_factor *fix = to_clk_fixed_factor(hw);

    if (clk_hw_get_flags(hw) & CLK_SET_RATE_PARENT) {
        unsigned long best_parent;
        // 反推父时钟需要的速率
        best_parent = (req->rate / fix->mult) * fix->div;
        req->best_parent_rate = clk_hw_round_rate(
            clk_hw_get_parent(hw), best_parent);
    }
    req->rate = (req->best_parent_rate / fix->div) * fix->mult;
    return 0;
}
```

### 18.3 设备树声明

```dts
// 固定倍频因子时钟（2倍频）
pll_doubled: pll-doubled {
    compatible = "fixed-factor-clock";
    clocks = <&pll>;
    clock-mult = <2>;
    clock-div = <1>;
    #clock-cells = <0>;
};

// 固定分频时钟（4分频）
ahb_clk: ahb {
    compatible = "fixed-factor-clock";
    clocks = <&pll_periph>;
    clock-mult = <1>;
    clock-div = <4>;
    #clock-cells = <0>;
};
```

---

## 19. 分数分频器（clk_fractional_divider）

### 19.1 分数分频原理

分数分频器通过 M/N 比值实现任意精度的分频（`drivers/clk/clk-fractional-divider.c`）：

```
output_rate = parent_rate * numerator / denominator
```

适用于需要精确频率的场景，如音频时钟、网络参考时钟等。

### 19.2 数据结构

```c
struct clk_fractional_divider {
    struct clk_hw   hw;
    void __iomem   *reg;          // 控制寄存器
    u8              mshift;       // 分子（numerator）位域起始位
    u8              mwidth;       // 分子位域宽度
    u8              nshift;       // 分母（denominator）位域起始位
    u8              nwidth;       // 分母位域宽度
    u8              flags;        // CLK_FRAC_DIVIDER_* 标志
    void (*approximation)(struct clk_hw *hw,
                          unsigned long rate,
                          unsigned long *parent_rate,
                          unsigned long *m, unsigned long *n);
    spinlock_t     *lock;
};
```

### 19.3 最优分数近似算法（`drivers/clk/clk-fractional-divider.c` 第 120-155 行）

CCF 提供通用的最优近似算法 `clk_fractional_divider_general_approximation()`：

```c
void clk_fractional_divider_general_approximation(struct clk_hw *hw,
                                                    unsigned long rate,
                                                    unsigned long *parent_rate,
                                                    unsigned long *m,
                                                    unsigned long *n)
{
    struct clk_fractional_divider *fd = to_clk_fd(hw);

    /*
     * Get rate closer to *parent_rate to make sure their
     * relationship is enough to represent over a 32-bit value.
     * Limit the max denominator to the max bit width of the divider.
     */
    unsigned long scale = fls_long(*parent_rate / rate - 1);

    if (scale > fd->nwidth)
        rate <<= scale - fd->nwidth;

    rational_best_approximation(rate, *parent_rate,
        GENMASK(fd->mwidth - 1, 0), GENMASK(fd->nwidth - 1, 0),
        m, n);
}
```

该算法使用辗转相除法（`lib/rational.c:rational_best_approximation()`）找到最优的 M/N 近似值，在精度和寄存器位宽约束之间取得平衡。

---

## 20. 时钟速率保护：clk_rate_exclusive_get/put

### 20.1 速率保护机制

某些驱动在运行时不能容忍时钟频率被其他消费者修改（如高精度音频、高速 SPI 等）。CCF 提供速率保护机制通过 `protect_count` 实现（`drivers/clk/clk.c` 第 880-1020 行）：

```
clk_rate_exclusive_get(clk):
    1. 获取 prepare_lock
    2. 递归增加时钟及其所有祖先的 protect_count
    3. clk->exclusive_count++
    4. 释放 prepare_lock

受保护期间：
    任何 clk_set_rate() 都会返回 -EBUSY（若 protect_count > 0）
    clk_round_rate() 仍可调用，但会返回当前速率（不做实际协商）

clk_rate_exclusive_put(clk):
    1. 获取 prepare_lock
    2. 递归减少 protect_count
    3. clk->exclusive_count--
    4. 释放 prepare_lock
```

### 20.2 实现细节（`drivers/clk/clk.c` 第 962-1019 行）

```c
static void clk_core_rate_protect(struct clk_core *core)
{
    lockdep_assert_held(&prepare_lock);
    if (!core)
        return;
    // 首次保护时，递归保护父时钟
    if (core->protect_count == 0)
        clk_core_rate_protect(core->parent);
    core->protect_count++;
}

static void clk_core_rate_unprotect(struct clk_core *core)
{
    lockdep_assert_held(&prepare_lock);
    if (!core)
        return;
    if (WARN(core->protect_count == 0, "..."))
        return;
    if (--core->protect_count > 0)
        return;
    // 最后一个保护解除时，递归解除父时钟保护
    clk_core_rate_unprotect(core->parent);
}
```

### 20.3 clk_set_rate_exclusive

`clk_set_rate_exclusive()` 是原子的"设置速率并申请独占"操作，用于确保至少有一个消费者先锁定速率（`drivers/clk/clk.c` 第 2618-2647 行）：

```c
int clk_set_rate_exclusive(struct clk *clk, unsigned long rate)
{
    clk_prepare_lock();
    // 不先解除保护（与 clk_set_rate 的区别）
    ret = clk_core_set_rate_nolock(clk->core, rate);
    if (!ret) {
        clk_core_rate_protect(clk->core);
        clk->exclusive_count++;    // 设置成功才申请独占
    }
    clk_prepare_unlock();
    return ret;
}
```

---

## 21. CLK_IS_CRITICAL 与关键时钟保护机制

### 21.1 CLK_IS_CRITICAL 的含义

`CLK_IS_CRITICAL`（`BIT(11)`）标记系统运行必不可少的时钟，例如：
- CPU 主时钟
- 内存控制器时钟
- 总线互连时钟
- 看门狗时钟

这些时钟一旦被意外关闭，系统会立即崩溃。

### 21.2 初始化时的自动使能

注册时若检测到 `CLK_IS_CRITICAL` 标志，CCF 会立即进行 prepare 和 enable（`drivers/clk/clk.c` 第 4050-4072 行）：

```c
if (core->flags & CLK_IS_CRITICAL) {
    ret = clk_core_prepare(core);
    if (ret) {
        pr_warn("%s: critical clk '%s' failed to prepare\n",
               __func__, core->name);
        goto out;
    }
    ret = clk_core_enable_lock(core);
    if (ret) {
        pr_warn("%s: critical clk '%s' failed to enable\n",
               __func__, core->name);
        clk_core_unprepare(core);
        goto out;
    }
}
```

### 21.3 disable/unprepare 防护

在 `clk_core_disable()` 和 `clk_core_unprepare()` 中，若 `enable_count/prepare_count` 降至 1 且时钟被标记为 CRITICAL，会触发 WARN 并中止操作：

```c
// clk_core_disable（drivers/clk/clk.c 第 1191-1195 行）
if (WARN(core->enable_count == 1 && core->flags & CLK_IS_CRITICAL,
    "Disabling critical %s\n", core->name))
    return;

// clk_core_unprepare（drivers/clk/clk.c 第 1051-1055 行）
if (WARN(core->prepare_count == 1 && core->flags & CLK_IS_CRITICAL,
    "Unpreparing critical %s\n", core->name))
    return;
```

### 21.4 通过设备树标记 critical 时钟

对于旧式每节点一个时钟的 DT 绑定，可以通过 `clock-critical` 属性标记（`drivers/clk/clk.c` 第 5492-5522 行）：

```c
int of_clk_detect_critical(struct device_node *np, int index,
                            unsigned long *flags)
{
    uint32_t idx;
    of_property_for_each_u32(np, "clock-critical", idx)
        if (index == idx)
            *flags |= CLK_IS_CRITICAL;
    return 0;
}
```

对应 DT：

```dts
// 旧式：在 clock-controller 节点中标记
&ccu {
    clock-critical = <CLK_CPU>;   /* 索引 CLK_CPU 的时钟为关键时钟 */
};
```

新式驱动直接在 `clk_init_data.flags` 中设置：

```c
static const struct clk_init_data cpu_clk_init = {
    .name  = "cpu_clk",
    .ops   = &clk_cpu_ops,
    .flags = CLK_IS_CRITICAL | CLK_SET_RATE_PARENT,
};
```

---

## 22. CLK_IGNORE_UNUSED 与调试标志

### 22.1 CLK_IGNORE_UNUSED

`CLK_IGNORE_UNUSED`（`BIT(3)`）告诉 CCF，即使该时钟没有任何活跃的消费者，也不要在 `clk_disable_unused` 阶段关闭它。

**适用场景：**
- 调试阶段：需要特定时钟持续输出用于示波器测量
- 硬件初始化依赖：某些硬件启动时需要外部时钟持续运行，但驱动尚未 probe
- 遗留代码兼容：没有驱动显式管理的时钟

```c
// 驱动中设置
static const struct clk_init_data debug_clk_init = {
    .name  = "debug_clk_out",
    .ops   = &clk_gate_ops,
    .flags = CLK_IGNORE_UNUSED,
};
```

`clk_disable_unused_subtree()` 中的判断（`drivers/clk/clk.c` 第 1483-1490 行）：

```c
if (core->flags & CLK_IGNORE_UNUSED)
    goto unlock_out;    // 跳过，保持时钟开启
```

### 22.2 其他重要调试标志

| 标志 | 效果 |
|------|------|
| `CLK_GET_RATE_NOCACHE` | 每次 `clk_get_rate()` 都重新调用 `recalc_rate()`，禁止缓存 |
| `CLK_RECALC_NEW_RATES` | `POST_RATE_CHANGE` 通知后，重新计算整个子树的速率 |
| `CLK_SET_RATE_NO_REPARENT` | 设置速率时禁止切换父时钟，即使切换父时钟能提供更好的速率 |
| `CLK_OPS_PARENT_ENABLE` | 调用 gate/ungate/set_rate ops 前必须先使能父时钟 |

### 22.3 全局 clk_ignore_unused 内核参数

`clk_ignore_unused` 是内核启动参数，设置后所有时钟都不会被 `clk_disable_unused` 关闭，用于排查启动期间的时钟问题：

```c
// drivers/clk/clk.c 第 1519-1522 行
static bool clk_ignore_unused __initdata;
static int __init clk_ignore_unused_setup(char *__unused)
{
    clk_ignore_unused = true;
    return 1;
}
__setup("clk_ignore_unused", clk_ignore_unused_setup);
```

---

## 23. 设备树时钟节点深度解析

### 23.1 of_clk_provider 机制

CCF 在全局维护一个 `of_clk_providers` 链表，每个注册了 `#clock-cells` 属性的节点都对应一个 `of_clk_provider` 条目（`drivers/clk/clk.c` 第 4944-5000 行）：

```c
struct of_clk_provider {
    struct list_head link;       // 挂入 of_clk_providers
    struct device_node *node;    // 对应的 DT 节点
    struct clk *(*get)(struct of_phandle_args *clkspec, void *data);
    struct clk_hw *(*get_hw)(struct of_phandle_args *clkspec, void *data);
    void *data;                  // 传递给 get/get_hw 的上下文
};

static LIST_HEAD(of_clk_providers);
static DEFINE_MUTEX(of_clk_mutex);
```

### 23.2 时钟消费者查找流程

当驱动调用 `clk_get(dev, "uart")` 时，内部经历以下查找路径（`drivers/clk/clkdev.c` 第 100-115 行）：

```
clk_get(dev, "uart")
    |
    v
dev->of_node 是否存在？
    |
    +-- 是：of_clk_get_hw(np, 0, "uart")
    |           |
    |           v
    |       of_parse_clkspec(np, -1, "uart", &args)
    |           解析 clocks 属性中名为 "uart" 的条目
    |           |
    |           v
    |       __of_clk_get_hw_from_provider(args)
    |           遍历 of_clk_providers，找到匹配的 provider
    |           调用 provider->get_hw(args, data)
    |
    +-- 否：__clk_get_sys(dev_id, con_id)
                遍历 clocks 链表（平台注册的静态映射）
```

### 23.3 of_clk_hw_onecell_get 实现

多时钟控制器（CCU）通常使用 `of_clk_hw_onecell_get` 作为 get_hw 回调（`drivers/clk/clk.c` 第 4996-5009 行）：

```c
struct clk_hw *
of_clk_hw_onecell_get(struct of_phandle_args *clkspec, void *data)
{
    struct clk_hw_onecell_data *hw_data = data;
    unsigned int idx = clkspec->args[0];    // 取第一个参数作为索引

    if (idx >= hw_data->num) {
        pr_err("%s: invalid index %u\n", __func__, idx);
        return ERR_PTR(-EINVAL);
    }
    return hw_data->hws[idx];
}
```

对应驱动代码模式：

```c
// 驱动中注册所有时钟
static struct clk_hw_onecell_data *ccu_hw;

static int sun50i_h6_ccu_probe(struct platform_device *pdev)
{
    ccu_hw = devm_kzalloc(&pdev->dev,
        struct_size(ccu_hw, hws, CLK_NUMBER), GFP_KERNEL);

    // 注册各个时钟，填充 ccu_hw->hws[]
    ccu_hw->hws[CLK_CPU] = devm_clk_hw_register(...);
    ccu_hw->hws[CLK_AHB] = devm_clk_hw_register(...);
    // ...
    ccu_hw->num = CLK_NUMBER;

    // 注册为 DT 时钟提供者
    return devm_of_clk_add_hw_provider(&pdev->dev,
        of_clk_hw_onecell_get, ccu_hw);
}
```

### 23.4 clock-output-names 属性

时钟提供者可以通过 `clock-output-names` 属性在 DT 中重命名输出时钟：

```dts
osc24M: osc24M-clk {
    compatible = "fixed-clock";
    clock-frequency = <24000000>;
    clock-output-names = "osc24M";   /* 覆盖节点名作为时钟名 */
    #clock-cells = <0>;
};
```

CCF 在初始化时通过 `of_clk_get_parent_name()` 读取该属性（`drivers/clk/clk.c` 第 5175 行），用于 `parent_data[].name` 的填充。

---

## 24. 时钟注册完整流程：__clk_core_init 深度分析

`__clk_core_init()` 是时钟注册的核心函数，包含大量校验和初始化逻辑（`drivers/clk/clk.c` 第 3900-4100 行）。下面分阶段详细分析：

### 24.1 阶段一：并发安全与基础校验

```c
static int __clk_core_init(struct clk_core *core)
{
    clk_prepare_lock();

    // 将 core 链接到 hw（在锁内进行，防止并发访问 hw->core）
    core->hw->core = core;

    // runtime PM：确保控制器设备已处于活跃状态
    ret = clk_pm_runtime_get(core);

    // 检查同名时钟是否已注册
    if (clk_core_lookup(core->name)) {
        pr_debug("%s: clk %s already initialized\n", ...);
        ret = -EEXIST;
        goto out;
    }

    // ops 合法性校验（见 4.3 节）
    // ...
```

### 24.2 阶段二：可选 init 回调

```c
    // 调用 ops->init()（可选）
    // 用于那些需要动态分配资源或读取硬件状态的时钟
    if (core->ops->init) {
        ret = core->ops->init(core->hw);
        if (ret) goto out;
    }
```

### 24.3 阶段三：树形拓扑建立

```c
    // 查找父时钟
    parent = core->parent = __clk_init_parent(core);

    if (parent) {
        // 有父时钟：加入父时钟的 children 链表
        hlist_add_head(&core->child_node, &parent->children);
        core->orphan = parent->orphan;  // 继承父时钟的孤儿状态
    } else if (!core->num_parents) {
        // 无父时钟：加入根时钟列表
        hlist_add_head(&core->child_node, &clk_root_list);
        core->orphan = false;
    } else {
        // 有父时钟声明但父时钟尚未注册：进入孤儿列表
        hlist_add_head(&core->child_node, &clk_orphan_list);
        core->orphan = true;
    }

    // 加入全局哈希表（用于 O(1) 名称查找）
    hash_add(clk_hashtable, &core->hashtable_node,
             full_name_hash(NULL, core->name, strlen(core->name)));
```

### 24.4 阶段四：属性初始化

```c
    // 精度：优先用 recalc_accuracy，否则继承父时钟，根时钟为 0
    if (core->ops->recalc_accuracy)
        core->accuracy = core->ops->recalc_accuracy(core->hw,
                    clk_core_get_accuracy_no_lock(parent));
    else if (parent)
        core->accuracy = parent->accuracy;
    else
        core->accuracy = 0;

    // 相位：调用 get_phase 或默认 0
    phase = clk_core_get_phase(core);

    // 占空比
    clk_core_update_duty_cycle_nolock(core);

    // 速率：优先用 recalc_rate，否则继承父时钟，根时钟为 0
    if (core->ops->recalc_rate)
        rate = core->ops->recalc_rate(core->hw,
                clk_core_get_rate_nolock(parent));
    else if (parent)
        rate = parent->rate;
    else
        rate = 0;
    core->rate = core->req_rate = rate;
```

### 24.5 阶段五：关键时钟使能与孤儿收养

```c
    // CLK_IS_CRITICAL：立即 prepare + enable
    if (core->flags & CLK_IS_CRITICAL) {
        clk_core_prepare(core);
        clk_core_enable_lock(core);
    }

    // 尝试收养孤儿时钟
    clk_core_reparent_orphans_nolock();

    // 注册 debugfs 条目
    clk_debug_register(core);

    clk_prepare_unlock();
    return 0;
}
```

---

## 25. 消费者 API：clk_get / clk_put 实现分析

### 25.1 clk_get 完整流程

```
clk_get(dev, con_id)
    |
    +-- 优先尝试 DT 方式（若设备有 of_node）
    |       of_clk_get_hw(dev->of_node, 0, con_id)
    |           -> of_parse_clkspec -> __of_clk_get_hw_from_provider
    |
    +-- 回退到 clkdev 方式（平台注册的静态映射）
    |       __clk_get_sys(dev_id, con_id)
    |           -> clk_find_hw (遍历 clocks 链表)
    |
    v
clk_hw_create_clk(dev, hw, dev_id, con_id)
    |
    +-- alloc_clk(core, dev_id, con_id)  <- 分配 struct clk
    |       clk->core = core
    |       clk->max_rate = ULONG_MAX
    |
    +-- try_module_get(core->owner)      <- 持有模块引用
    |
    +-- kref_get(&core->ref)             <- 增加 clk_core 引用计数
    |
    +-- clk_core_link_consumer(core, clk) <- 链接到 core->clks 链表
    |
    v
返回 struct clk *
```

### 25.2 clk_put 流程

```c
// drivers/clk/clk.c 中的 __clk_put()
static void __clk_put(struct clk *clk)
{
    clk_prepare_lock();

    // 若消费者持有独占保护，先释放
    if (clk->exclusive_count)
        clk_core_rate_unprotect(clk->core);

    // 若消费者设置了 min/max 频率约束，恢复默认值
    clk->min_rate = 0;
    clk->max_rate = ULONG_MAX;

    // 重新执行一次 clk_set_rate 以可能松开之前的约束
    clk_core_set_rate_nolock(clk->core, clk->core->req_rate);

    clk_prepare_unlock();

    // 从消费者链表移除
    clk_prepare_lock();
    clk_core_unlink_consumer(clk);
    clk_prepare_unlock();

    kref_put(&clk->core->ref, __clk_release);
    module_put(clk->core->owner);
    free_clk(clk);
}
```

### 25.3 devm_clk_get 的自动释放机制

```c
// drivers/clk/clk-devres.c
static void devm_clk_release(struct device *dev, void *res)
{
    clk_put(*(struct clk **)res);
}

struct clk *devm_clk_get(struct device *dev, const char *id)
{
    struct clk **ptr, *clk;

    ptr = devres_alloc(devm_clk_release, sizeof(*ptr), GFP_KERNEL);
    if (!ptr)
        return ERR_PTR(-ENOMEM);

    clk = clk_get(dev, id);
    if (!IS_ERR(clk)) {
        *ptr = clk;
        devres_add(dev, ptr);
    } else {
        devres_free(ptr);
    }
    return clk;
}
```

---

## 26. assigned-clocks：声明式时钟配置深度解析

### 26.1 of_clk_set_defaults 完整流程

`of_clk_set_defaults()` 由 `drivers/clk/clk-conf.c` 实现，在时钟提供者注册后自动执行，用于应用 DT 中声明的时钟配置（`drivers/clk/clk-conf.c` 第 188-210 行）：

```c
int of_clk_set_defaults(struct device_node *node, bool clk_supplier)
{
    int rc;

    if (!node)
        return 0;

    // 步骤 1：设置父时钟（assigned-clock-parents）
    rc = __set_clk_parents(node, clk_supplier);
    if (rc < 0)
        return rc;

    // 步骤 2：设置速率（assigned-clock-rates 或 assigned-clock-rates-u64）
    return __set_clk_rates(node, clk_supplier);
}
```

### 26.2 父时钟设置（__set_clk_parents）

```c
// drivers/clk/clk-conf.c 第 15-82 行
static int __set_clk_parents(struct device_node *node, bool clk_supplier)
{
    // 遍历 assigned-clock-parents
    for (index = 0; index < num_parents; index++) {
        // 解析父时钟 phandle
        rc = of_parse_phandle_with_args(node, "assigned-clock-parents",
                    "#clock-cells", index, &clkspec);
        pclk = of_clk_get_from_provider(&clkspec);

        // 解析对应的目标时钟
        rc = of_parse_phandle_with_args(node, "assigned-clocks",
                    "#clock-cells", index, &clkspec);
        clk = of_clk_get_from_provider(&clkspec);

        // 执行父时钟切换
        rc = clk_set_parent(clk, pclk);
    }
}
```

### 26.3 速率设置（__set_clk_rates）

```c
// drivers/clk/clk-conf.c 第 82-187 行
static int __set_clk_rates(struct device_node *node, bool clk_supplier)
{
    // 优先使用 64 位速率（assigned-clock-rates-u64）
    count_64 = of_property_count_u64_elems(node, "assigned-clock-rates-u64");
    if (count_64 > 0) {
        // 读取 u64 格式的速率数组
        of_property_read_u64_array(node, "assigned-clock-rates-u64",
                                   rates_64, count);
    } else {
        of_property_read_u32_array(node, "assigned-clock-rates",
                                   rates, count);
    }

    for (index = 0; index < count; index++) {
        rate = rates_64 ? rates_64[index] : rates[index];
        if (rate) {
            clk = of_clk_get_from_provider(&clkspec);
            rc = clk_set_rate(clk, rate);
        }
    }
}
```

**注意：** 支持 64 位速率（`assigned-clock-rates-u64`）是较新内核添加的特性，用于超过 4GHz 的时钟（如某些内存控制器时钟）。

---

## 27. of_clk_init：设备树驱动的时钟初始化顺序

### 27.1 CLK_OF_DECLARE 宏

驱动通过 `CLK_OF_DECLARE` 宏在编译时注册 DT 时钟初始化函数（`include/linux/clk-provider.h` 第 1475-1486 行）：

```c
#define CLK_OF_DECLARE(name, compat, fn)                            \
    static void __init __##name##_of_clk_init_declare(              \
                                struct device_node *np)             \
    {                                                               \
        fn(np);                                                     \
        fwnode_dev_initialized(of_fwnode_handle(np), true);         \
    }                                                               \
    OF_DECLARE_1(clk, name, compat, __##name##_of_clk_init_declare)
```

`OF_DECLARE_1` 将初始化函数和 compatible 字符串存入 `__clk_of_table` 段：

```c
// 使用示例
static void __init sun50i_h6_ccu_setup(struct device_node *node)
{
    // 初始化 CCU 时钟控制器
}
CLK_OF_DECLARE(sun50i_h6_ccu, "allwinner,sun50i-h6-ccu", sun50i_h6_ccu_setup);
```

### 27.2 of_clk_init 的拓扑排序

`of_clk_init()` 不是简单地按 DT 出现顺序初始化时钟，而是实现了一套基于依赖关系的拓扑排序（`drivers/clk/clk.c` 第 5532-5598 行）：

```
of_clk_init():
    1. 扫描所有匹配的 DT 节点，构建 clk_provider_list
    2. 循环直到列表为空：
       a. 遍历列表，找到所有父时钟已就绪的节点
       b. 初始化这些节点（调用 CLK_OF_DECLARE 注册的函数）
       c. 从列表中移除已初始化的节点
       d. 若本轮没有初始化任何节点（陷入僵局）：
          force = true，强制初始化剩余所有节点
```

**父节点就绪判断（parent_ready）：** 检查 DT 中 `clocks` 属性引用的所有时钟提供者节点是否已被初始化。这确保了时钟树按照从根到叶的顺序初始化。

### 27.3 CLK_OF_DECLARE vs CLK_OF_DECLARE_DRIVER

两者的区别在于是否设置 `OF_POPULATED` 标志：

| 宏 | OF_POPULATED | 适用场景 |
|-----|-------------|----------|
| `CLK_OF_DECLARE` | 设置 | 纯 DT 驱动，不需要 platform driver |
| `CLK_OF_DECLARE_DRIVER` | 不设置 | 需要同时有 of_clk_init 和 platform probe 两个阶段 |

---

## 28. 与 DVFS 的协作：clk_set_rate 触发调压全流程

### 28.1 DVFS 架构概述

DVFS（Dynamic Voltage and Frequency Scaling，动态电压频率调节）是嵌入式 Linux 中节能的核心技术。在 Linux 内核中，DVFS 通过以下组件协作实现：

```
用户空间（governor 策略）
    |
    v
cpufreq 子系统（drivers/cpufreq/）
    |
    v
OPP（Operating Performance Point）框架
    |           |
    v           v
clk 框架    regulator 框架
（调频）      （调压）
```

### 28.2 OPP 表定义

OPP 表在设备树中定义每个工作点的频率-电压对：

```dts
cpu0: cpu@0 {
    operating-points-v2 = <&cpu_opp_table>;
    clocks = <&ccu CLK_CPU>;
    // ...
};

cpu_opp_table: opp-table {
    compatible = "operating-points-v2";
    opp-shared;

    opp-408000000 {
        opp-hz = /bits/ 64 <408000000>;
        opp-microvolt = <900000 900000 1100000>;  /* min, target, max */
    };
    opp-816000000 {
        opp-hz = /bits/ 64 <816000000>;
        opp-microvolt = <1000000 1000000 1100000>;
    };
    opp-1008000000 {
        opp-hz = /bits/ 64 <1008000000>;
        opp-microvolt = <1100000 1100000 1200000>;
    };
};
```

### 28.3 dev_pm_opp_set_rate 调压调频序列

当 cpufreq 发起频率切换时，通过 OPP 框架的 `dev_pm_opp_set_rate()` 执行完整的 DVFS 序列（`drivers/opp/core.c` 第 1403-1469 行）：

```
dev_pm_opp_set_rate(cpu_dev, target_freq)
    |
    +-- clk_round_rate(opp_table->clk, target_freq)   <- 找到最近可达频率
    |
    +-- _find_freq_ceil(opp_table, &freq)              <- 找到对应的 OPP 条目
    |
    v
_set_opp(dev, opp_table, opp, &freq, forced)
    |
    +-- 升频时（new_freq > old_freq）：
    |       1. regulator_set_voltage(supply, new_uV)  <- 先升压
    |       2. clk_set_rate(opp_table->clk, new_freq) <- 后升频
    |
    +-- 降频时（new_freq < old_freq）：
    |       1. clk_set_rate(opp_table->clk, new_freq) <- 先降频
    |       2. regulator_set_voltage(supply, new_uV)  <- 后降压
```

**升频与降频的顺序差异**至关重要：
- **升频**：必须先升压，确保 CPU 在更高频率时有足够电压维持时序稳定
- **降频**：必须先降频，避免在低电压下以高频率运行导致时序违例

### 28.4 cpufreq-dt 的具体实现

`drivers/cpufreq/cpufreq-dt.c` 是通用的基于 DT 的 CPU 频率驱动（第 50-60 行）：

```c
static int cpufreq_dt_target(struct cpufreq_policy *policy,
                              unsigned int target_freq,
                              unsigned int relation)
{
    struct private_data *priv = policy->driver_data;

    // 通过 OPP 框架完成频率（和电压）切换
    return dev_pm_opp_set_rate(priv->cpu_dev, target_freq * 1000);
}
```

### 28.5 多时钟 OPP（Multi-clock OPP）

部分 SoC（如 Rockchip RK3399）的 CPU 复合时钟由多个时钟源协同工作，切换时需要按特定顺序操作多个时钟（`drivers/opp/core.c` 第 1060-1110 行）：

```c
// 升频时：从低索引到高索引依次设置
int dev_pm_opp_config_clks_simple(struct device *dev,
                                   struct opp_table *opp_table,
                                   struct dev_pm_opp *opp,
                                   void *data, bool scaling_down)
{
    if (scaling_down) {
        // 降频：从高索引到低索引（反序）
        for (i = opp_table->clk_count - 1; i >= 0; i--)
            clk_set_rate(opp_table->clks[i], opp->rates[i]);
    } else {
        // 升频：从低索引到高索引（正序）
        for (i = 0; i < opp_table->clk_count; i++)
            clk_set_rate(opp_table->clks[i], opp->rates[i]);
    }
}
```

### 28.6 clk_notifier 在 DVFS 中的应用

驱动可以通过 `clk_notifier_register` 监听 CPU 频率变化，在频率切换前后进行必要的配置调整：

```c
// 典型用例：DDR 控制器在 CPU 升频时同步提升 DDR 速率
static int ddr_clk_notifier(struct notifier_block *nb,
                              unsigned long event, void *data)
{
    struct clk_notifier_data *cnd = data;

    if (event == PRE_RATE_CHANGE && cnd->new_rate > cnd->old_rate) {
        // CPU 即将升频，提前提升 DDR 带宽
        ddr_set_rate(cnd->new_rate * DDR_RATIO);
    } else if (event == POST_RATE_CHANGE && cnd->new_rate < cnd->old_rate) {
        // CPU 已降频，降低 DDR 带宽节省功耗
        ddr_set_rate(cnd->new_rate * DDR_RATIO);
    }
    return NOTIFY_OK;
}
```

---

## 29. clk_set_rate 完整调用链路分析

### 29.1 公共 API 层

`clk_set_rate()` 是时钟频率设置的主入口（`drivers/clk/clk.c` 第 2584-2614 行）：

```c
int clk_set_rate(struct clk *clk, unsigned long rate)
{
    int ret;

    if (!clk)
        return 0;

    clk_prepare_lock();

    // 若消费者有独占保护，临时解除以允许速率变更
    if (clk->exclusive_count)
        clk_core_rate_unprotect(clk->core);

    ret = clk_core_set_rate_nolock(clk->core, rate);

    // 恢复独占保护
    if (clk->exclusive_count)
        clk_core_rate_protect(clk->core);

    clk_prepare_unlock();
    return ret;
}
```

### 29.2 核心内部实现

```c
// drivers/clk/clk.c 第 2519-2565 行
static int clk_core_set_rate_nolock(struct clk_core *core,
                                     unsigned long req_rate)
{
    struct clk_core *top, *fail_clk;
    unsigned long rate;
    int ret;

    // 1. 先做 round_rate：确认实际可达速率
    rate = clk_core_req_round_rate_nolock(core, req_rate);

    // 2. 优化：若速率未变，直接返回
    if (rate == clk_core_get_rate_nolock(core))
        return 0;

    // 3. 若时钟受速率保护，拒绝变更
    if (clk_core_rate_is_protected(core))
        return -EBUSY;

    // 4. 向上传播计算，找到需要变更的最顶层时钟
    top = clk_calc_new_rates(core, req_rate);
    if (!top)
        return -EINVAL;

    // 5. 发送 PRE_RATE_CHANGE 通知，允许驱动拒绝
    fail_clk = clk_propagate_rate_change(top, PRE_RATE_CHANGE);
    if (fail_clk) {
        // 某个驱动返回了 NOTIFY_BAD，中止并发送 ABORT 通知
        clk_propagate_rate_change(top, ABORT_RATE_CHANGE);
        return -EBUSY;
    }

    // 6. 从顶层开始实际变更速率
    clk_change_rate(top);

    // 7. 保存请求速率（用于边界变更后重新触发）
    core->req_rate = req_rate;

    return ret;
}
```

### 29.3 clk_set_rate_range：频率边界约束

消费者可以通过 `clk_set_rate_range()` 设置自身能接受的频率范围（`drivers/clk/clk.c` 第 2680-2750 行）：

```c
int clk_set_rate_range(struct clk *clk, unsigned long min, unsigned long max)
```

多个消费者的边界取交集（`clk_core_get_boundaries()`），即最终有效范围是所有消费者约束的最严格组合：

```
consumer A:  [100MHz, 500MHz]
consumer B:  [200MHz, 800MHz]
             ---------------
有效范围：   [200MHz, 500MHz]
```

若设置的新范围与现有速率不兼容，CCF 会自动调用 `clk_set_rate()` 将速率夹在新边界内：

```c
// 将 req_rate 夹在 [min, max] 范围内，重新设置速率
rate = clamp(rate, min, max);
ret = clk_core_set_rate_nolock(clk->core, rate);
```

---

## 30. clk_set_parent 的引用计数迁移机制

### 30.1 问题背景

当切换 mux 时钟的父时钟时，如果该时钟已经处于 prepared/enabled 状态，需要将 prepare_count 和 enable_count 迁移到新的父时钟，同时防止在迁移过程中出现短暂的父时钟未就绪情况。

### 30.2 __clk_set_parent_before（`drivers/clk/clk.c` 第 2104-2162 行）

```c
static struct clk_core *__clk_set_parent_before(struct clk_core *core,
                                                  struct clk_core *parent)
{
    struct clk_core *old_parent = core->parent;

    // 若有 CLK_OPS_PARENT_ENABLE 标志：
    // 同时使能旧父和新父，防止切换期间断电
    if (core->flags & CLK_OPS_PARENT_ENABLE) {
        clk_core_prepare_enable(old_parent);
        clk_core_prepare_enable(parent);
    }

    // 若时钟已 prepared：
    // 将新父时钟也 prepare+enable，确保新父就绪
    if (core->prepare_count) {
        clk_core_prepare_enable(parent);
        clk_core_enable_lock(core);   // 防止 enable 竞争
    }

    // 在 enable_lock 保护下更新树形拓扑
    flags = clk_enable_lock();
    clk_reparent(core, parent);       // 更新 core->parent 和链表节点
    clk_enable_unlock(flags);

    return old_parent;
}
```

### 30.3 __clk_set_parent_after（`drivers/clk/clk.c` 第 2164-2184 行）

```c
static void __clk_set_parent_after(struct clk_core *core,
                                    struct clk_core *parent,
                                    struct clk_core *old_parent)
{
    // 解除旧父时钟的临时引用
    if (core->prepare_count) {
        clk_core_disable_lock(core);
        clk_core_disable_unprepare(old_parent);
    }

    // 恢复 CLK_OPS_PARENT_ENABLE 的临时引用
    if (core->flags & CLK_OPS_PARENT_ENABLE) {
        clk_core_disable_unprepare(parent);      // 解除新父的临时引用
        clk_core_disable_unprepare(old_parent);  // 解除旧父的临时引用
    }
}
```

### 30.4 完整切换时序

```
时钟 C (prepared) 从父时钟 A 切换到 B

Before:
  A (enable_count=1, prepare_count=1)  <-- C 的父
  C (enable_count=1, prepare_count=1)

__clk_set_parent_before(C, B):
  prepare_enable(B)     -> B (enable_count=1, prepare_count=1)
  enable_lock(C)        -> C enable 被临时阻塞
  clk_reparent(C, B)    -> C 的父更新为 B（在 enable_lock 内原子完成）
  enable_unlock

After hardware set_parent:
  A (仍保持使能，等待解除)
  B (enable_count=1, prepare_count=1)  <-- C 的新父
  C (enable_count=1, prepare_count=1)

__clk_set_parent_after(C, B, A):
  disable_lock(C)            -> 临时解除 C 的 enable 计数
  disable_unprepare(A)       -> A (enable_count=0, prepare_count=0) 被关闭

Final:
  A (enable_count=0, prepare_count=0)  <- 已关闭
  B (enable_count=1, prepare_count=1)  <- C 的父，已使能
  C (enable_count=1, prepare_count=1)  <- 正常工作
```

---

## 31. 时钟精度（accuracy）与相位（phase）管理

### 31.1 精度管理

精度用 ppb（parts per billion，十亿分之一）表示，描述时钟频率与标称值的偏差：

```c
// recalc_accuracy 的典型实现（向父时钟传播）
static unsigned long clk_fixed_accuracy(struct clk_hw *hw,
                                         unsigned long parent_accuracy)
{
    // 对于固定因子时钟，精度与父时钟相同
    return parent_accuracy;
}

// 对于晶振：通常由硬件规格指定，例如 ±20ppm = 20000 ppb
struct clk_fixed_rate xtal = {
    .fixed_rate     = 24000000,
    .fixed_accuracy = 20000,  // 20ppm
};
```

精度在整个时钟树中向下传播：父时钟精度高，子时钟通常也能保持较高精度（分频不影响 ppm 精度）。

### 31.2 相位管理

相位（phase）用度（0-359）表示输出时钟相对于参考时钟的相位偏移：

```c
// clk_ops 中的相位回调
int (*get_phase)(struct clk_hw *hw);                // 读取当前相位
int (*set_phase)(struct clk_hw *hw, int degrees);   // 设置相位
```

典型应用：
- **DDR 时钟相位调整**：校准数据采样窗口
- **I2S 时钟相位**：确保主从设备相位对齐
- **PCIe 参考时钟**：满足时序要求

相位获取（`drivers/clk/clk.c` 第 2836-2862 行）：

```c
static int clk_core_get_phase(struct clk_core *core)
{
    int phase;

    if (!core->ops->get_phase)
        return 0;  // 未实现则默认 0 度

    clk_pm_runtime_get(core);
    phase = core->ops->get_phase(core->hw);
    clk_pm_runtime_put(core);
    return phase;
}
```

---

## 32. 占空比（duty cycle）控制

### 32.1 struct clk_duty

```c
// include/linux/clk-provider.h
struct clk_duty {
    unsigned int num;  // 分子（高电平周期数）
    unsigned int den;  // 分母（总周期数）
};
// 50% 占空比：num=1, den=2  或  num=50000, den=100000
```

### 32.2 操作接口

```c
// 获取占空比
int clk_get_duty_cycle(struct clk *clk, struct clk_duty *duty);
int clk_hw_get_duty_cycle(struct clk_hw *hw, struct clk_duty *duty);

// 设置占空比
int clk_set_duty_cycle(struct clk *clk, unsigned int num, unsigned int den);
```

### 32.3 CLK_DUTY_CYCLE_PARENT 标志

若硬件不支持独立调整占空比，设置 `CLK_DUTY_CYCLE_PARENT` 标志，占空比操作会被转发给父时钟：

```c
// drivers/clk/clk.c 第 2893-2928 行
static int clk_core_get_duty_cycle(struct clk_core *core, struct clk_duty *duty)
{
    if (core->ops->get_duty_cycle)
        return core->ops->get_duty_cycle(core->hw, duty);

    // CLK_DUTY_CYCLE_PARENT：转发给父时钟
    if (core->flags & CLK_DUTY_CYCLE_PARENT && core->parent)
        return clk_core_get_duty_cycle(core->parent, duty);

    // 默认 50%
    duty->num = 1;
    duty->den = 2;
    return 0;
}
```

---

## 33. CLK_OF_DECLARE 与早期时钟初始化

### 33.1 为什么需要早期初始化

部分时钟控制器在 Linux 启动的非常早期（`core_initcall` 之前）就需要运行，例如：
- CPU 频率控制器（在 `setup_arch()` 阶段就需要）
- 早期 UART 时钟（`earlycon` 依赖）
- 系统定时器时钟

这些时钟无法等待 `platform_driver` 的 probe 机制，必须通过 `CLK_OF_DECLARE` + `of_clk_init()` 的早期路径初始化。

### 33.2 早期时钟与晚期时钟的区别

```
系统启动时序：

start_kernel()
    |
    +-- setup_arch()
    |       |
    |       +-- of_clk_init(NULL)  <- CLK_OF_DECLARE 注册的时钟在这里初始化
    |
    +-- rest_init() -> kernel_init() -> do_initcalls()
            |
            +-- core_initcall      <- platform_driver 开始 probe
            +-- subsys_initcall
            +-- ...
            +-- late_initcall_sync <- clk_disable_unused 在这里执行
```

### 33.3 CLK_OF_DECLARE 的实际使用

```c
// 示例：Allwinner H6 SoC 的 CCU 早期初始化
static void __init sun50i_h6_ccu_init(struct device_node *node)
{
    void __iomem *reg;

    reg = of_iomap(node, 0);
    if (!reg) {
        pr_err("%s: Could not map the clock registers\n", __func__);
        return;
    }

    // 注册所有时钟
    sun50i_h6_pll_setup(node, reg);
    // ...

    of_clk_add_hw_provider(node, of_clk_hw_onecell_get, &sun50i_h6_hw_clks);
}
CLK_OF_DECLARE(sun50i_h6_ccu, "allwinner,sun50i-h6-ccu", sun50i_h6_ccu_init);
```

---

## 34. clk_nodrv_ops：时钟注销保护机制

### 34.1 问题场景

当时钟控制器模块被卸载（`rmmod`）时，该模块注册的所有时钟的 ops 指针将变为悬空指针。若此时仍有消费者调用 `clk_enable()` 等操作，会导致内核 panic。

### 34.2 保护机制

CCF 通过替换 ops 为 `clk_nodrv_ops` 来防止悬空调用（`drivers/clk/clk.c` 中的 `clk_unregister` 逻辑）：

```c
// 注销时，在 enable_lock 保护下原子替换 ops
flags = clk_enable_lock();
clk->core->ops = &clk_nodrv_ops;
clk_enable_unlock(flags);
```

`clk_nodrv_ops` 是一个 stub 操作集，所有回调要么返回错误，要么打印警告：

```c
static const struct clk_ops clk_nodrv_ops = {
    .enable     = clk_nodrv_enable,    // 打印错误，返回 -ENXIO
    .disable    = clk_nodrv_disable,   // 打印错误，静默失败
    .prepare    = clk_nodrv_prepare,   // 返回 -ENXIO
    .unprepare  = clk_nodrv_unprepare, // 静默
};
```

---

## 35. 时钟调试实战：debugfs 深度使用指南

### 35.1 读取整棵时钟树

```bash
# 以树形格式显示所有时钟及其状态
cat /sys/kernel/debug/clk/clk_summary

# 示例输出：
#                     enable  prepare  protect                                duty
#   clock            count   count    count        rate   accuracy phase  cycle
# ---------------------------------------------------------------------------------
#  osc24M                1       1        0    24000000          0     0  50000/100000
#    pll_cpux             1       1        0  1008000000          0     0  50000/100000
#       cpux_mux          1       1        0  1008000000          0     0  50000/100000
#          cpu_clk        1       1        0  1008000000          0     0  50000/100000
#    pll_periph           2       2        0   600000000          0     0  50000/100000
#       ahb_div           2       2        0   150000000          0     0  50000/100000
#          gmac_clk       1       1        0   125000000          0     0  50000/100000
#          uart0_clk      1       1        0    24000000          0     0  50000/100000
```

### 35.2 JSON 格式转储（机器可读）

```bash
# 获取完整时钟树的 JSON 格式
cat /sys/kernel/debug/clk/clk_dump | python3 -m json.tool | head -50
```

### 35.3 单个时钟详细信息

```bash
# 查看特定时钟的所有 debugfs 属性
ls /sys/kernel/debug/clk/pll_cpux/
# 输出：clk_accuracy clk_duty_cycle clk_enable_count clk_flags
#        clk_max_rate clk_min_rate clk_notifier_count clk_parent
#        clk_phase clk_possible_parents clk_prepare_count
#        clk_protect_count clk_rate

# 读取频率（Hz）
cat /sys/kernel/debug/clk/pll_cpux/clk_rate

# 读取标志（文本格式）
cat /sys/kernel/debug/clk/pll_cpux/clk_flags
# 可能输出：CLK_IS_CRITICAL
#           CLK_SET_RATE_PARENT

# 读取所有可能的父时钟
cat /sys/kernel/debug/clk/cpux_mux/clk_possible_parents
# 输出：osc24M pll_cpux pll_cpux_div2

# 读取当前父时钟
cat /sys/kernel/debug/clk/cpux_mux/clk_parent
```

### 35.4 CLOCK_ALLOW_WRITE_DEBUGFS 写入模式

仅在内核配置 `CONFIG_COMMON_CLK` 并特别开启 `CLOCK_ALLOW_WRITE_DEBUGFS` 时，才允许通过 debugfs 写入时钟状态：

```bash
# 警告：仅限调试！此功能可能导致系统不稳定！

# 强制设置时钟频率
echo 800000000 > /sys/kernel/debug/clk/pll_cpux/clk_rate

# 强制 prepare+enable
echo 1 > /sys/kernel/debug/clk/some_clk/clk_prepare_enable

# 切换父时钟（写入父时钟在 clk_possible_parents 中的索引）
echo 1 > /sys/kernel/debug/clk/cpux_mux/clk_parent
```

内核会在启动时打印警告：

```
clk: **WRITEABLE clk DebugFS SUPPORT HAS BEEN ENABLED IN THIS KERNEL**
```

### 35.5 孤儿时钟排查

```bash
# 查看所有孤儿时钟（父时钟尚未注册的时钟）
cat /sys/kernel/debug/clk/clk_orphan_summary

# 排查步骤：
# 1. 确认孤儿时钟的 parent_names 是否有拼写错误
# 2. 确认父时钟控制器驱动是否已加载
# 3. 检查 DT 的 clocks 属性 phandle 是否正确
```

### 35.6 使用 trace_clk 跟踪时钟事件

CCF 集成了 tracepoints，可以实时跟踪时钟操作：

```bash
# 开启时钟相关的 tracepoints
echo 1 > /sys/kernel/debug/tracing/events/clk/enable
echo 1 > /sys/kernel/debug/tracing/events/clk/disable
echo 1 > /sys/kernel/debug/tracing/events/clk/set_rate
echo 1 > /sys/kernel/debug/tracing/events/clk/set_parent
echo 1 > /sys/kernel/debug/tracing/tracing_on

# 触发一些时钟操作，然后读取 trace
cat /sys/kernel/debug/tracing/trace | grep clk

# 示例输出：
# cpufreq-10 [001] ....  1234.567: clk_set_rate: pll_cpux 1008000000
# cpufreq-10 [001] ....  1234.568: clk_set_rate_complete: pll_cpux 1008000000
# cpufreq-10 [001] ....  1234.570: clk_set_rate: cpux_mux 1008000000
```

---

## 36. 常见问题与陷阱

### 36.1 clk_prepare 与 clk_enable 的上下文要求

**常见错误：在原子上下文中调用 clk_prepare()**

```c
// 错误：在中断处理函数中调用 clk_prepare()
irqreturn_t my_irq_handler(int irq, void *data)
{
    clk_prepare_enable(my_clk);  // 错误！clk_prepare 会睡眠
    // ...
}

// 正确：在 probe 时 prepare，在中断中只调用 clk_enable()
static int my_probe(struct platform_device *pdev)
{
    my_clk = devm_clk_get(&pdev->dev, "my_clk");
    clk_prepare(my_clk);  // 在可睡眠上下文中 prepare
    return 0;
}

irqreturn_t my_irq_handler(int irq, void *data)
{
    clk_enable(my_clk);   // 正确：原子操作
    // ...
    clk_disable(my_clk);
}
```

### 36.2 遗忘 clk_put 导致模块无法卸载

```c
// 错误：没有释放时钟句柄
static int my_probe(struct platform_device *pdev)
{
    struct clk *clk = clk_get(&pdev->dev, "my_clk");
    // 使用 clk，但 remove 时忘记调用 clk_put()
}

// 正确：使用 devm_clk_get 自动管理生命周期
static int my_probe(struct platform_device *pdev)
{
    struct clk *clk = devm_clk_get(&pdev->dev, "my_clk");
    // 设备销毁时自动 clk_put()
}
```

### 36.3 CLK_SET_RATE_PARENT 的意外速率传播

当多个时钟共用同一父时钟时，为某个子时钟设置速率可能意外影响其他子时钟：

```
pll_periph (600MHz)
    |
    +-- uart_div (÷25 = 24MHz)
    |
    +-- spi_div  (÷6 = 100MHz, CLK_SET_RATE_PARENT)

当 clk_set_rate(spi_clk, 150MHz) 时：
    spi_div.determine_rate(150MHz) -> 需要父时钟 900MHz
    -> 传播到 pll_periph.set_rate(900MHz)
    -> uart_div 的速率变为 900/25 = 36MHz（被意外修改！）
```

**解决方案：** 为 uart_div 注册 `clk_notifier`，在 `PRE_RATE_CHANGE` 时调整分频比以保持速率恒定。

### 36.4 孤儿时钟的注册顺序问题

在驱动 probe 时，若父时钟提供者尚未初始化，子时钟会进入孤儿状态。通常通过 DT 的 `of_clk_init()` 依赖排序自动处理，但对于动态注册的 platform_driver，可能需要确保驱动探测顺序：

```c
// 方案 1：使用 defer_probe 机制
static int child_clk_probe(struct platform_device *pdev)
{
    clk = devm_clk_get(&pdev->dev, "parent");
    if (IS_ERR(clk))
        return dev_err_probe(&pdev->dev, PTR_ERR(clk),
                             "failed to get parent clk\n");
    // 若父时钟未就绪，返回 -EPROBE_DEFER
}

// 方案 2：使用 parent_hws 直接指针（仅限同一模块内）
static const struct clk_hw *clk_parent_hws[] = { &parent_clk.hw };
static const struct clk_init_data child_init = {
    .parent_hws = clk_parent_hws,
    // ...
};
```

### 36.5 clk_set_rate 后速率与期望不符

由于硬件约束（PLL 整数倍限制、寄存器位宽限制等），实际设置的速率可能与请求的速率不同：

```c
// 总是通过 clk_get_rate() 确认实际速率
ret = clk_set_rate(clk, 100000000);
actual_rate = clk_get_rate(clk);
if (actual_rate != 100000000)
    pr_warn("requested 100MHz, got %luHz\n", actual_rate);
```

### 36.6 多消费者场景下的速率冲突

当多个消费者设置了不同的频率约束时，最后一次 `clk_set_rate()` 决定实际频率，可能违背其他消费者的约束：

```c
// 推荐做法：使用 clk_set_rate_range() 声明约束
clk_set_rate_range(uart_clk, 24000000, 24000000);  // 需要精确 24MHz

// 若另一驱动调用 clk_set_rate(uart_clk, 12000000)，
// CCF 会将速率夹在 [24MHz, 24MHz] 的范围内，
// 实际上不会成功设置到 12MHz（会得到 -EINVAL 或返回 24MHz）
```

---

## 附录：关键函数速查表

| 函数 | 文件 | 行号 | 说明 |
|------|------|------|------|
| `clk_prepare` | `clk.c` | 1172 | 准备时钟（可睡眠） |
| `clk_unprepare` | `clk.c` | 1091 | 解准备时钟 |
| `clk_enable` | `clk.c` | 1394 | 使能时钟（原子） |
| `clk_disable` | `clk.c` | 1229 | 禁用时钟 |
| `clk_set_rate` | `clk.c` | 2584 | 设置时钟频率 |
| `clk_set_rate_exclusive` | `clk.c` | 2618 | 设置频率并申请独占 |
| `clk_set_rate_range` | `clk.c` | 2680 | 设置频率边界约束 |
| `clk_round_rate` | `clk.c` | 1787 | 计算可达频率 |
| `clk_set_parent` | `clk.c` | ~2300 | 切换父时钟 |
| `clk_get_rate` | `clk.c` | ~580 | 获取当前频率 |
| `clk_rate_exclusive_get` | `clk.c` | 1007 | 申请速率独占保护 |
| `clk_rate_exclusive_put` | `clk.c` | 941 | 释放速率独占保护 |
| `clk_notifier_register` | `clk.c` | 4800 | 注册频率变更通知 |
| `clk_notifier_unregister` | `clk.c` | 4840 | 注销频率变更通知 |
| `devm_clk_notifier_register` | `clk.c` | 4880 | managed 通知注册 |
| `clk_bulk_get` | `clk-bulk.c` | - | 批量获取时钟 |
| `clk_bulk_prepare_enable` | `clk-bulk.c` | - | 批量准备+使能 |
| `of_clk_add_hw_provider` | `clk.c` | 5043 | 注册 DT 时钟提供者 |
| `of_clk_del_provider` | `clk.c` | ~5100 | 注销 DT 时钟提供者 |
| `devm_of_clk_add_hw_provider` | `clk.c` | ~5120 | managed 提供者注册 |
| `clk_hw_register` | `clk.c` | ~4200 | 注册时钟硬件 |
| `devm_clk_hw_register` | `clk.c` | ~4250 | managed 硬件注册 |
| `clk_hw_unregister` | `clk.c` | ~4280 | 注销时钟硬件 |
| `clk_mux_determine_rate_flags` | `clk.c` | 717 | mux 最优父时钟选择 |
| `clk_disable_unused` | `clk.c` | 1519 | 关闭未使用时钟 |
| `of_clk_set_defaults` | `clk-conf.c` | 188 | 应用 assigned-clocks |
| `of_clk_detect_critical` | `clk.c` | 5492 | 从 DT 标记关键时钟 |
| `of_clk_init` | `clk.c` | 5532 | DT 驱动时钟初始化 |
| `__clk_core_init` | `clk.c` | 3900 | 时钟核心初始化（内部） |
| `clk_hw_init_rate_request` | `clk.c` | 1660 | 初始化速率请求结构体 |
| `clk_hw_forward_rate_request` | `clk.c` | 1685 | 转发速率请求给父时钟 |
| `dev_pm_opp_set_rate` | `opp/core.c` | 1413 | OPP 框架 DVFS 入口 |

---

## 附录：clk_flags 标志位速查表

（来源：`drivers/clk/clk.c` 第 3524-3542 行 `clk_flags[]` 数组）

| 标志 | 位 | 说明 |
|------|----|------|
| `CLK_SET_RATE_GATE` | BIT(0) | 速率变更前必须先 gate |
| `CLK_SET_PARENT_GATE` | BIT(1) | 切换父时钟前必须先 gate |
| `CLK_SET_RATE_PARENT` | BIT(2) | 速率变更可向父时钟传播 |
| `CLK_IGNORE_UNUSED` | BIT(3) | 即使没有消费者也不关闭 |
| `CLK_GET_RATE_NOCACHE` | BIT(6) | 每次获取频率都重新从硬件读取 |
| `CLK_SET_RATE_NO_REPARENT` | BIT(7) | 速率变更时不切换父时钟 |
| `CLK_GET_ACCURACY_NOCACHE` | BIT(8) | 每次获取精度都重新计算 |
| `CLK_RECALC_NEW_RATES` | BIT(9) | 通知后重新计算速率 |
| `CLK_SET_RATE_UNGATE` | BIT(10) | 设置速率时需要时钟处于运行状态 |
| `CLK_IS_CRITICAL` | BIT(11) | 系统关键时钟，永不关闭 |
| `CLK_OPS_PARENT_ENABLE` | BIT(12) | gate/ungate/set_rate 需要先使能父时钟 |
| `CLK_DUTY_CYCLE_PARENT` | BIT(13) | 占空比调整转发给父时钟 |

---

## 附录：CLK_HW_INIT 系列宏速查

`include/linux/clk-provider.h` 提供了一系列便捷宏，用于简化 `clk_init_data` 的初始化：

```c
// 单父时钟（字符串名称，旧式）
CLK_HW_INIT(_name, _parent, _ops, _flags)

// 单父时钟（clk_hw 指针，推荐）
CLK_HW_INIT_HW(_name, _parent_hw, _ops, _flags)

// 无父时钟
CLK_HW_INIT_NO_PARENT(_name, _ops, _flags)

// 多父时钟（clk_hw 指针数组，推荐）
CLK_HW_INIT_PARENTS_HW(_name, _parent_hws, _ops, _flags)

// 多父时钟（parent_data 结构体数组）
CLK_HW_INIT_PARENTS_DATA(_name, _parent_data, _ops, _flags)

// 使用示例
static const struct clk_init_data cpu_clk_init = {
    CLK_HW_INIT_HW("cpu_clk", &pll_cpu.hw, &clk_cpu_ops,
                   CLK_IS_CRITICAL | CLK_SET_RATE_PARENT)
};
```

---

*由 Claude Code 分析生成*

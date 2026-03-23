# Linux 设备模型与驱动框架深度解析

> 基于 Linux Kernel 源码深度分析（内核版本：6.x mainline）
>
> 核心源文件：`include/linux/kobject.h` | `include/linux/device.h` |
> `include/linux/device/bus.h` | `include/linux/irqdesc.h` |
> `include/linux/irqdomain.h` | `drivers/base/core.c` | `drivers/base/dd.c`

---

## 目录

1. [Linux 设备模型概述与设计哲学](#1-linux-设备模型概述与设计哲学)
2. [kobject / ktype / kset 体系](#2-kobject--ktype--kset-体系)
3. [bus / device / driver 三角关系](#3-bus--device--driver-三角关系)
4. [设备绑定全链路执行路径](#4-设备绑定全链路执行路径)
5. [platform 总线特化机制](#5-platform-总线特化机制)
6. [devres 资源管理机制（devm_*）](#6-devres-资源管理机制devm_)
7. [中断子系统](#7-中断子系统)
8. [DMA 子系统](#8-dma-子系统)
9. [电源管理（Runtime PM 与系统休眠）](#9-电源管理runtime-pm-与系统休眠)
10. [sysfs 接口与 uevent 机制](#10-sysfs-接口与-uevent-机制)
11. [设备链接（Device Links）](#11-设备链接device-links)
12. [总结：设计哲学与全局视图](#12-总结设计哲学与全局视图)

---

## 1. Linux 设备模型概述与设计哲学

### 1.1 历史背景：为什么需要统一设备模型

Linux 2.4 时代，每个子系统（USB、PCI、SCSI）都维护各自独立的设备管理代码，导致：

- **电源管理混乱**：挂起时必须知道所有子系统的遍历顺序，代码重复且脆弱
- **热插拔割裂**：USB 热插拔、PCI 热插拔、ACPI 热插拔各自实现，无法统一通知用户空间
- **资源泄漏**：设备销毁时资源释放顺序不清晰，存在 use-after-free 风险

Linux 2.6 引入的**统一设备模型**（Unified Device Model）由 Patrick Mochel 主导设计，核心理念是：

```
所有内核中的设备，无论来自哪条总线，都通过同一套抽象层管理。
抽象层提供：
  1. 统一的引用计数与生命周期管理（kobject + kref）
  2. 统一的用户空间接口（sysfs）
  3. 统一的热插拔通知机制（uevent）
  4. 统一的电源管理回调顺序（dev_pm_ops）
```

### 1.2 三层架构鸟瞰

```
用户空间
  /sys/bus/pci/devices/0000:00:1f.2/
  /sys/bus/usb/devices/1-1.2/
  /sys/bus/platform/devices/soc:uart0/
           |
    uevent（netlink）
           |
─────────────────────────────────────────────────────
内核空间

  ┌──────────────────────────────────────────────────┐
  │               Driver Core (drivers/base/)         │
  │                                                   │
  │   kobject/kset/ktype   ← 基础设施层              │
  │         │                                         │
  │   bus_type ──── device ──── device_driver         │
  │   (match/probe)                                   │
  │         │                                         │
  │   platform_bus | pci_bus | usb_bus | i2c_bus ...  │
  └──────────────────────────────────────────────────┘
           |
  ┌────────┴──────────────┐
  │  sysfs (kernfs)       │  → /sys 文件系统
  └───────────────────────┘

─────────────────────────────────────────────────────
硬件层
  物理总线（PCIe/USB/I2C/SPI/platform）
```

### 1.3 关键设计决策的"为什么"

**为什么用 kobject 而不是直接用 struct device？**

kobject 是可组合的原语（primitive）。一个 `struct irq_desc` 也内嵌了 kobject（`include/linux/irqdesc.h:124`），这使得 IRQ 描述符也能出现在 sysfs 中、也受引用计数保护，而无需继承自 `struct device`。这体现了组合优于继承的设计哲学。

**为什么 bus 需要同时持有 devices 链表和 drivers 链表？**

双向遍历是匹配算法的核心需求：注册新设备时遍历驱动链表找匹配驱动，注册新驱动时遍历设备链表找匹配设备。这两个操作都需要 O(N) 遍历，将两个链表都维护在 bus 上，使得匹配代码集中在 `drivers/base/dd.c` 一处。

---

## 2. kobject / ktype / kset 体系

### 2.1 kobject 结构体深度解析

`include/linux/kobject.h:64-82` 定义了 kobject：

```c
struct kobject {
    const char          *name;          // sysfs 目录名，由 kobject_set_name() 设置
    struct list_head     entry;         // 挂入所属 kset->list 的节点
    struct kobject      *parent;        // 父 kobject，决定 sysfs 目录层次
    struct kset         *kset;          // 所属 kset（容器），可为 NULL
    const struct kobj_type *ktype;      // 类型操作集（必须非 NULL）
    struct kernfs_node  *sd;            // sysfs/kernfs 目录项
    struct kref          kref;          // 引用计数（基于 refcount_t）

    unsigned int state_initialized:1;       // 是否已调用 kobject_init()
    unsigned int state_in_sysfs:1;          // 是否已挂入 sysfs
    unsigned int state_add_uevent_sent:1;   // 是否已发送 KOBJ_ADD uevent
    unsigned int state_remove_uevent_sent:1;// 是否已发送 KOBJ_REMOVE uevent
    unsigned int uevent_suppress:1;         // 是否抑制 uevent 发送
};
```

**字段逐项解读：**

`name` 字段：kobject 的名字即 sysfs 中对应目录的名字。例如一个 PCI 设备的 kobject name 是 `"0000:00:1f.2"`，对应 `/sys/bus/pci/devices/0000:00:1f.2/`。名字通过 `kobject_set_name()`（`kobject.h:84`）以 printf 格式设置，内部分配堆内存保存。

`entry` 字段：当 kobject 加入某个 kset 时，`entry` 节点被链入 `kset->list`。这是 kobject 感知自己隶属于哪个集合的基础数据结构。

`parent` 字段：决定 sysfs 目录树的层次结构。`device->kobj.parent` 通常指向 `parent_device->kobj` 或总线对应的 kobj，从而在 sysfs 中形成 `bus/devices/device_name` 的层次。

`sd`（sysfs directory）字段：指向 kernfs 层的节点。kernfs 是 sysfs 的底层实现，kernfs_node 是 sysfs 文件/目录的内核表示。当 `kobject_add()` 被调用时，内核在 kernfs 中为该 kobject 创建一个目录节点，并将地址赋给 `sd`。

`kref` 字段：包含一个 `refcount_t`（`include/linux/kref.h:19-21`）：
```c
struct kref {
    refcount_t refcount;   // 基于 atomic_t，但带溢出保护
};
```

`refcount_t` 相比普通 `atomic_t` 的优势在于：溢出时会触发 `WARN_ON` 而不是静默回绕，防止引用计数被恶意用户空间操控。

**state 位字段的用途：**

这五个 bit 保护 kobject 操作的幂等性和顺序性。例如 `state_initialized` 防止对未初始化的 kobject 调用 `kobject_add()`。`uevent_suppress` 在系统初始化阶段批量注册设备时被置位，避免发送大量 uevent 拖慢 boot。

### 2.2 引用计数生命周期

kobject 的引用计数决定对象何时真正被释放：

```
kobject_init()         → kref 初始化为 1
kobject_get()          → kref_get()，引用加 1
kobject_put()          → kref_put()，引用减 1；降为 0 时调用 kobject_release()
kobject_release()      → 调用 ktype->release(kobj)，执行实际的 free

kref_put() 实现（include/linux/kref.h:62-68）：
static inline int kref_put(struct kref *kref,
                            void (*release)(struct kref *kref))
{
    if (refcount_dec_and_test(&kref->refcount)) {
        release(kref);
        return 1;
    }
    return 0;
}
```

生命周期状态机：

```
        kobject_init()
             |
             v
         [INITIALIZED]
             |
         kobject_add()
             |
             v
          [IN_SYSFS] ──── kobject_get() ──→ 引用 +1
             |                                |
         kobject_del()                    kobject_put()
             |                                |
             v                                |
         [DELETED]                      引用降为 0?
             |                              是/否
         kobject_put()            是 → ktype->release() → 内存回收
             |                    否 → 继续等待
```

**为什么不能直接 kfree(kobj)？**

因为 kobject 内嵌在更大的结构体中（如 `struct device` 内嵌 `struct kobject kobj`），`kfree(kobj)` 只会释放 kobject 的起始地址，而整个包含结构体通过 `container_of()` 才能获得。因此，`ktype->release()` 函数负责调用 `container_of()` 取得外层结构体并 kfree 整体：

```c
// 典型的 release 实现
static void my_device_release(struct kobject *kobj)
{
    struct my_device *dev = container_of(kobj, struct my_device, kobj);
    kfree(dev->private_data);
    kfree(dev);   // 释放包含 kobject 的整个结构体
}
```

### 2.3 ktype：行为类型定义

`include/linux/kobject.h:116-123` 定义 kobj_type：

```c
struct kobj_type {
    void (*release)(struct kobject *kobj);  // 引用归零时的析构函数
    const struct sysfs_ops *sysfs_ops;      // show/store 的通用操作集
    const struct attribute_group **default_groups;  // 默认属性组
    const struct kobj_ns_type_operations *(*child_ns_type)(const struct kobject *kobj);
    const void *(*namespace)(const struct kobject *kobj);
    void (*get_ownership)(const struct kobject *kobj, kuid_t *uid, kgid_t *gid);
};
```

ktype 的核心价值：**把"类型行为"与"实例数据"分离**。所有同类型的 kobject（例如所有 PCI 设备的 kobject）共享同一个 ktype 实例，节省内存，也使得类型行为的修改只需改 ktype 定义。

`sysfs_ops` 结构体包含 `show` 和 `store` 两个函数指针，是 sysfs 属性读写的底层入口。当用户读取 sysfs 文件时，内核调用 `sysfs_ops->show(kobj, attr, buf)`，由具体的 show 实现填充 buf。

`default_groups` 是属性组数组，在 `kobject_add()` 时自动创建这些属性文件。使用组（group）而非单个属性的好处是可以原子地添加/删除一组相关属性。

### 2.4 kset：kobject 的容器

`include/linux/kobject.h:168-173` 定义 kset：

```c
struct kset {
    struct list_head list;          // 所含 kobject 的链表头
    spinlock_t list_lock;           // 保护 list 的自旋锁
    struct kobject kobj;            // kset 自身也是一个 kobject（递归！）
    const struct kset_uevent_ops *uevent_ops;  // uevent 过滤与扩充操作
} __randomize_layout;
```

**kset 的两个核心功能：**

1. **分组归类**：维护 `list` 链表，所有成员 kobject 通过 `entry` 字段链入。例如 `/sys/bus/pci/devices/` 目录对应一个 kset，所有 PCI 设备的 kobject 都链入这个 kset。

2. **uevent 过滤**：`kset_uevent_ops` 让 kset 可以控制其成员的 uevent 行为：
   - `filter(kobj)`：返回 0 则该 kobject 的 uevent 被抑制，不发送给用户空间
   - `name(kobj)`：返回 uevent 的子系统名（SUBSYSTEM 环境变量）
   - `uevent(kobj, env)`：在发送 uevent 前向 env 添加额外环境变量

**kset 与 ktype 的区别（常被混淆）：**

```
kset  = 容器（Container）：解决"这个对象属于哪个集合"的问题
          → 维护 list，处理 uevent，kset 本身是一个 kobject

ktype = 类型（Type）：解决"这个对象如何被操作"的问题
          → release 析构函数，sysfs show/store 操作
          → 相当于 C++ 中的虚函数表（vtable）

一个 kobject 必须有 ktype（非 NULL），
但可以不属于任何 kset（kset 字段可为 NULL）。
```

### 2.5 container_of() 模式

Linux 设备模型大量使用 `container_of()` 将"基类指针"转换为"派生类指针"，实现 C 语言的多态：

```c
// include/linux/device.h:702
#define kobj_to_dev(__kobj) container_of_const(__kobj, struct device, kobj)

// 用法示例：sysfs show 函数收到 kobject 指针，转换为 device 指针
static ssize_t my_attr_show(struct kobject *kobj,
                             struct kobj_attribute *attr, char *buf)
{
    struct device *dev = kobj_to_dev(kobj);
    // 现在可以访问 dev->driver_data 等字段
}
```

`container_of(ptr, type, member)` 的工作原理：

```c
// 编译时计算 member 在 type 中的偏移量
// 用 ptr 减去这个偏移量，得到 type 的起始地址
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

这个模式的妙处：被嵌入的结构体（kobject）对外层结构体（device）一无所知，外层结构体通过 `container_of` 自己定位自己，彻底避免了循环依赖。

### 2.6 kobject_add() → sysfs 目录创建

`kobject_add()` 调用链（`include/linux/kobject.h:93-95`）：

```
kobject_add(kobj, parent, fmt, ...)
    │
    ├─ kobject_set_name_vargs()     // 格式化设置名字
    │
    └─ kobject_add_varg()
           │
           └─ kobject_add_internal()
                  │
                  ├─ 若 kobj->kset 非 NULL：
                  │    kset_get(kobj->kset)   // 增加 kset 引用
                  │    kobj->parent = &kset->kobj  // 设置父节点
                  │    list_add_tail(&kobj->entry, &kobj->kset->list)
                  │
                  └─ create_dir(kobj)
                         │
                         └─ sysfs_create_dir_ns(kobj, ns)
                                │
                                └─ kernfs_create_dir_ns()
                                       → 在 kernfs 中创建目录节点
                                       → 赋值给 kobj->sd
```

调用成功后：
- `kobj->state_in_sysfs` 置为 1
- sysfs 中出现对应目录
- 通过 `ktype->default_groups` 自动创建属性文件

---

## 3. bus / device / driver 三角关系

### 3.1 bus_type 结构体解析

`include/linux/device/bus.h:80-110` 定义了 bus_type：

```c
struct bus_type {
    const char          *name;          // 总线名，如 "pci"、"usb"、"platform"
    const char          *dev_name;      // 设备枚举名模板，如 "pci%04x:%02x"
    const struct attribute_group **bus_groups;  // 总线自身的 sysfs 属性组
    const struct attribute_group **dev_groups;  // 该总线上所有设备的默认属性
    const struct attribute_group **drv_groups;  // 该总线上所有驱动的默认属性

    // 核心匹配函数：决定 device 与 driver 是否兼容
    int (*match)(struct device *dev, const struct device_driver *drv);

    // uevent 补充：在 uevent env 中添加总线特有变量
    int (*uevent)(const struct device *dev, struct kobj_uevent_env *env);

    // bus 级别的 probe（可选，PCI 总线使用它统一管理 probe 流程）
    int (*probe)(struct device *dev);

    // 所有供应商都 probe 成功后，同步 device state
    void (*sync_state)(struct device *dev);

    void (*remove)(struct device *dev);     // 设备从总线移除
    void (*shutdown)(struct device *dev);   // 系统关机前的处理

    // SMP 中断亲和性查询（供 genirq 使用）
    const struct cpumask *(*irq_get_affinity)(struct device *dev,
            unsigned int irq_vec);

    int (*online)(struct device *dev);   // 热插拔上线
    int (*offline)(struct device *dev);  // 热插拔下线

    int (*suspend)(struct device *dev, pm_message_t state);
    int (*resume)(struct device *dev);

    int (*num_vf)(struct device *dev);   // SR-IOV 虚拟函数数量查询

    int (*dma_configure)(struct device *dev);   // DMA 配置（IOMMU 等）
    void (*dma_cleanup)(struct device *dev);    // DMA 清理

    const struct dev_pm_ops *pm;   // 电源管理操作集

    bool need_parent_lock;   // probe/remove 时是否需要持有 parent 的锁
};
```

**`match()` 函数是三角关系的核心：**

不同总线的 match 逻辑差异极大：

```
PCI 总线：match 对比 device 的 Vendor/Device ID 与 driver 的 id_table
USB 总线：match 对比 USB Class/SubClass/Protocol 或精确 idVendor/idProduct
platform 总线：match 对比字符串（device name vs driver name）或 Device Tree compatible
I2C 总线：match 对比 i2c_device_id 表或 Device Tree compatible
```

**`bus->probe()` vs `driver->probe()` 的区别：**

大多数总线不实现 `bus->probe()`，直接调用 `driver->probe()`。但某些总线（如 PCI）需要在 probe 前做总线特有的初始化（如分配 BAR 空间、使能设备），因此实现了 `bus->probe()`，在其中调用 `driver->probe()`（通过 `container_of` 获得 `pci_driver`）。

### 3.2 struct device 结构体解析

`include/linux/device.h:563-672` 定义了 device：

```c
struct device {
    struct kobject kobj;              // 嵌入 kobject，提供引用计数和 sysfs 目录
    struct device  *parent;           // 设备树中的父节点（通常是总线控制器）

    struct device_private *p;         // driver core 私有数据（链表节点等）

    const char      *init_name;       // 初始名字（device_add 后清零，改用 kobject name）
    const struct device_type *type;   // 设备类型（如 disk、partition、network）

    const struct bus_type   *bus;     // 设备所在总线
    struct device_driver    *driver;  // 当前绑定的驱动（probe 成功后设置）
    void            *platform_data;   // 板级平台数据（SOC 板卡描述）
    void            *driver_data;     // 驱动私有数据（dev_set_drvdata/dev_get_drvdata）
    struct mutex     mutex;           // 保护驱动操作的互斥锁

    struct dev_links_info links;      // device link 供应商/消费者链表
    struct dev_pm_info power;         // 电源管理运行时状态
    struct dev_pm_domain *pm_domain;  // 电源域回调

    struct dev_msi_info msi;          // MSI 中断域数据

    const struct dma_map_ops *dma_ops; // DMA 映射操作（IOMMU 使能时被替换）
    u64  *dma_mask;                    // DMA 地址掩码（32-bit/64-bit 设备）
    u64   coherent_dma_mask;           // 一致性 DMA 掩码（通常小于 dma_mask）
    u64   bus_dma_limit;               // 上游桥的 DMA 地址限制

    struct list_head dma_pools;        // DMA 内存池链表

    struct device_node  *of_node;      // Device Tree 节点
    struct fwnode_handle *fwnode;       // 固件节点（统一 DT/ACPI）

    dev_t    devt;                     // 主次设备号（字符/块设备）
    u32      id;                       // 设备实例编号

    spinlock_t       devres_lock;      // 保护 devres_head 的自旋锁
    struct list_head devres_head;      // devres 资源链表（devm_* 分配的资源）

    const struct class          *class;   // 设备类（input、block、net 等）
    const struct attribute_group **groups; // 额外属性组

    void (*release)(struct device *dev);   // 引用归零时的释放函数
    struct iommu_group *iommu_group;       // IOMMU 保护域
    struct dev_iommu   *iommu;             // per-device IOMMU 运行时数据

    bool offline_disabled:1;   // 不允许 offline
    bool offline:1;            // 已 offline
    bool of_node_reused:1;     // of_node 与祖先设备共享
    bool state_synced:1;       // sync_state 已被调用
    bool can_match:1;          // 至少匹配过一次驱动
    bool dma_coherent:1;       // 该设备 DMA 是一致性的
    bool dma_iommu:1;          // 使用 IOMMU DMA 默认实现
};
```

**`parent` vs `kobj.parent` 的区别：**

`device->parent` 描述**设备拓扑**意义上的父设备（例如 USB Hub 是 USB 设备的父设备），用于 PM 排序和设备树遍历。

`device->kobj.parent` 描述 **sysfs 目录树**意义上的父 kobject，通常与 `device->parent->kobj` 相同，但某些情况下（glue directory）存在"中间层目录"，使 sysfs 结构更清晰。

**`mutex` 字段的作用：**

```c
// include/linux/device.h:893-897
static inline void device_lock(struct device *dev)
{
    mutex_lock(&dev->mutex);
}
```

在执行 `probe()`、`remove()`、`runtime_suspend()`、`runtime_resume()` 期间，driver core 会持有 `dev->mutex`，防止这些操作并发执行。这是一个粗粒度的保护机制，确保同一设备在同一时刻只有一个操作在进行。

### 3.3 device_driver 结构体

`include/linux/device/driver.h` 定义 device_driver：

```c
struct device_driver {
    const char          *name;       // 驱动名
    const struct bus_type *bus;      // 所属总线

    struct module       *owner;      // 模块所有者（用于模块引用计数）
    const char          *mod_name;   // 模块名（用于 coldplug）

    bool suppress_bind_attrs;        // 禁用 sysfs bind/unbind 属性

    enum probe_type probe_type;      // 同步/异步 probe 策略

    const struct of_device_id   *of_match_table;   // Device Tree 匹配表
    const struct acpi_device_id *acpi_match_table;  // ACPI 匹配表

    int  (*probe)  (struct device *dev);    // 设备绑定（必须实现）
    void (*sync_state)(struct device *dev); // 状态同步（所有消费者 probe 后）
    void (*remove) (struct device *dev);    // 设备解绑
    void (*shutdown)(struct device *dev);   // 系统关机

    int  (*suspend)(struct device *dev, pm_message_t state);
    int  (*resume) (struct device *dev);

    const struct attribute_group **groups;      // 驱动绑定后添加的属性组
    const struct attribute_group **dev_groups;  // 驱动绑定后添加到设备的属性组

    const struct dev_pm_ops *pm;   // 电源管理操作集

    struct driver_private *p;      // driver core 私有数据
};
```

### 3.4 三角关系 ASCII 图

```
                    ┌─────────────────────────────┐
                    │         struct bus_type      │
                    │                             │
                    │  name: "platform"           │
                    │  match():  name 字符串比较   │
                    │  probe():  NULL（平台总线）  │
                    │  pm:       &platform_pm_ops │
                    │                             │
                    │  [subsys_private *p]        │
                    │    ├─ klist_devices ──────────────────────────┐
                    │    └─ klist_drivers ─────────────────────┐    │
                    └─────────────────────────────┘            │    │
                                                               │    │
              ┌────────────────────────────────────────────────┘    │
              │                                                       │
              v                                                       v
┌─────────────────────────┐          ┌──────────────────────────────────┐
│  struct device_driver   │          │         struct device            │
│                         │          │                                  │
│  name: "serial8250"     │  match() │  name: "serial8250.0"           │
│  bus: &platform_bus_type│ ◄──────► │  bus: &platform_bus_type        │
│                         │          │                                  │
│  probe():               │  probe() │  driver: ──────────────────────>│
│    serial8250_probe()  ─┼──────────►                                  │
│  remove():              │          │  platform_data: (board init_data)│
│    serial8250_remove()  │          │  devres_head: [iomap, irq, ...]  │
│  pm: &serial8250_pm_ops │          │  power: (runtime PM 状态)       │
└─────────────────────────┘          └──────────────────────────────────┘
                                                       │
                                               kobj_to_dev()
                                                       │
                                            /sys/bus/platform/devices/
                                            serial8250.0/
                                              ├── uevent
                                              ├── driver -> ../../../.../serial8250
                                              ├── power/
                                              └── [driver attrs]
```

---

## 4. 设备绑定全链路执行路径

### 4.1 device_add() 完整流程

设备注册的入口是 `device_register()`，它等价于 `device_initialize()` + `device_add()`。`device_add()` 定义在 `drivers/base/core.c:3571`：

```
device_add(dev)                               [core.c:3571]
 │
 ├─ get_device(dev)                           // 增加引用计数
 │
 ├─ device_private_init(dev)                  // 初始化 dev->p 私有数据
 │
 ├─ dev_set_name(dev, dev->init_name)         // 设置 kobject name
 │    dev->init_name = NULL;                  // 清空 init_name，后续用 kobject_name()
 │
 ├─ parent = get_device(dev->parent)
 │
 ├─ kobj = get_device_parent(dev, parent)     // 获取 sysfs 父节点
 │    (处理 class 层的 glue directory 逻辑)
 │
 ├─ kobject_add(&dev->kobj, kobj, NULL)       // 在 sysfs 创建设备目录
 │    → kernfs_create_dir_ns()
 │
 ├─ device_platform_notify(dev)              // 通知 platform (ACPI/OF)
 │
 ├─ device_create_file(dev, &dev_attr_uevent) // 创建 /sys/.../uevent 文件
 │
 ├─ device_add_class_symlinks(dev)            // 创建 class/subsystem 符号链接
 │
 ├─ device_add_attrs(dev)                     // 创建设备类型/class 的默认属性
 │
 ├─ bus_add_device(dev)                       // 把 dev 加入 bus->p->klist_devices
 │    → 创建 /sys/bus/xxx/devices/dev_name 符号链接
 │
 ├─ dpm_sysfs_add(dev)                       // 创建 power/ 目录
 │
 ├─ device_pm_add(dev)                        // 加入 PM 设备链表
 │
 ├─ [若有主次设备号] devtmpfs_create_node(dev) // 创建 /dev/xxx 节点
 │
 ├─ bus_notify(dev, BUS_NOTIFY_ADD_DEVICE)   // 通知 bus notifier 链
 │
 ├─ kobject_uevent(&dev->kobj, KOBJ_ADD)     // 发送 "add" uevent
 │
 ├─ fw_devlink_link_device(dev)              // 建立固件描述的 device link
 │
 └─ bus_probe_device(dev)                    [core.c:3689]
      │
      └─ [见下节]
```

关键点：`bus_probe_device(dev)` 在 `core.c:3689` 被调用，此时设备已经完整出现在 sysfs 中，uevent 已发送，PM 已初始化，这保证了 probe 期间驱动能访问完整的设备信息。

### 4.2 设备探测（probe）链路

```
bus_probe_device(dev)                        [drivers/base/bus.c]
 │
 └─ device_initial_probe(dev)
      │
      └─ __device_attach(dev, ...)
           │
           └─ bus_for_each_drv(dev->bus, NULL, dev, __device_attach_driver)
                  │
                  └─ __device_attach_driver(drv, dev)
                         │
                         ├─ driver_match_device(drv, dev)   // 调用 bus->match()
                         │    返回 0：不匹配，继续遍历
                         │    返回 >0：匹配，继续 probe
                         │    返回 -EPROBE_DEFER：延迟
                         │
                         └─ driver_probe_device(drv, dev)   [dd.c:827]
                                │
                                └─ __driver_probe_device(drv, dev) [dd.c:782]
                                       │
                                       └─ really_probe(dev, drv)   [dd.c:607]
```

`really_probe()` 是 probe 的真正执行者（`dd.c:607`）：

```c
static int really_probe(struct device *dev, const struct device_driver *drv)
{
    // 1. 检查是否全局 defer_all_probes（挂起期间）
    if (defer_all_probes)
        return -EPROBE_DEFER;

    // 2. 检查 device link 中所有 supplier 是否已 probe 成功
    link_ret = device_links_check_suppliers(dev);
    if (link_ret == -EPROBE_DEFER)
        return link_ret;

    // 3. 将 driver 与 device 关联（设置 dev->driver = drv）
    device_set_driver(dev, drv);

    // 4. 绑定 pinctrl（GPIO 引脚复用配置）
    ret = pinctrl_bind_pins(dev);

    // 5. 调用 bus->dma_configure()（IOMMU 映射初始化等）
    if (dev->bus->dma_configure)
        ret = dev->bus->dma_configure(dev);

    // 6. 创建 driver sysfs 链接（dev/driver -> driver目录）
    ret = driver_sysfs_add(dev);

    // 7. 激活 pm_domain（如果设备隶属于某个电源域）
    if (dev->pm_domain && dev->pm_domain->activate)
        ret = dev->pm_domain->activate(dev);

    // 8. 调用真正的 probe 函数！
    ret = call_driver_probe(dev, drv);  // dd.c:576

    // 9. 添加驱动的 dev_groups 属性
    ret = device_add_groups(dev, drv->dev_groups);

    // 10. 创建 state_synced sysfs 文件（如果驱动支持 sync_state）
    if (dev_has_sync_state(dev))
        device_create_file(dev, &dev_attr_state_synced);
    ...
}
```

`call_driver_probe()`（`dd.c:576`）的优先级选择：

```c
static int call_driver_probe(struct device *dev, const struct device_driver *drv)
{
    int ret = 0;

    if (dev->bus->probe)          // 优先使用总线级 probe（如 PCI 总线）
        ret = dev->bus->probe(dev);
    else if (drv->probe)          // 否则使用驱动自己的 probe
        ret = drv->probe(dev);

    switch (ret) {
    case 0:             break;         // 成功
    case -EPROBE_DEFER: ...break;      // 延迟 probe
    case -ENODEV:
    case -ENXIO:        ...break;      // 驱动主动拒绝
    default:            ...break;      // probe 失败
    }
    return ret;
}
```

### 4.3 延迟 probe（Deferred Probe）机制

当驱动依赖某个尚未 probe 的资源（如 GPIO 控制器、时钟控制器），`probe()` 应返回 `-EPROBE_DEFER`：

```
really_probe() 收到 -EPROBE_DEFER
 │
 └─ driver_deferred_probe_add(dev)      [dd.c:133]
      │
      └─ list_add_tail(&dev->p->deferred_probe,
                       &deferred_probe_pending_list)

当某个设备成功 probe 后：
 driver_bound(dev)
  │
  └─ driver_deferred_probe_trigger()
       │
       └─ 将 pending_list 移至 active_list
            schedule_work(&deferred_probe_work)
             │
             └─ deferred_probe_work_func()  [dd.c:82]
                  │
                  └─ 对 active_list 中每个设备重试 bus_probe_device(dev)
```

### 4.4 driver_register() 触发反向匹配

驱动注册时（`driver_register()`），driver core 遍历总线上所有设备，尝试与新驱动匹配：

```
driver_register(drv)
 │
 ├─ bus_add_driver(drv)
 │    → 将 drv 加入 bus->p->klist_drivers
 │    → 在 sysfs 创建 /sys/bus/xxx/drivers/drv_name/
 │
 └─ driver_attach(drv)
      │
      └─ bus_for_each_dev(drv->bus, NULL, drv, __driver_attach)
             │
             └─ __driver_attach(dev, drv)
                    │
                    ├─ driver_match_device(drv, dev)
                    └─ driver_probe_device(drv, dev)
```

这保证了"先有设备后有驱动"和"先有驱动后有设备"两种场景都能正确工作。

---

## 5. platform 总线特化机制

### 5.1 platform 总线存在的原因

嵌入式 SOC 中大量外设（UART、SPI、I2C 控制器、看门狗等）集成在芯片内部，没有真实的可发现总线（不像 PCIe 设备可以被枚举）。这些设备通过 **Device Tree**（ARM/RISC-V）或 **ACPI**（x86）描述，内核在启动时根据这些描述创建 platform_device。

platform 总线（`platform_bus_type`）就是为这类"无法自动发现的设备"设计的虚拟总线。

### 5.2 platform_device 与 platform_driver

`include/linux/platform_device.h:23-45` 定义 platform_device：

```c
struct platform_device {
    const char  *name;          // 设备名（用于字符串匹配）
    int          id;            // 实例编号（-1 表示唯一实例）
    bool         id_auto;       // 是否自动分配 id
    struct device dev;          // 嵌入的 device（关键：继承所有 device 功能）
    u64          platform_dma_mask;    // platform 设备的 DMA 掩码
    struct device_dma_parameters dma_parms;
    u32          num_resources;        // 资源数量
    struct resource *resource;         // 资源数组（IOMEM、IRQ、DMA 等）

    const struct platform_device_id *id_entry;  // 匹配到的 id 表项
    const char *driver_override;                 // 强制绑定指定驱动
};
```

`include/linux/platform_device.h:239-258` 定义 platform_driver：

```c
struct platform_driver {
    int (*probe)(struct platform_device *);
    void (*remove)(struct platform_device *);
    void (*shutdown)(struct platform_device *);
    int (*suspend)(struct platform_device *, pm_message_t state);
    int (*resume)(struct platform_device *);
    struct device_driver driver;    // 嵌入的 device_driver（关键！）
    const struct platform_device_id *id_table;  // name+data 匹配表
    bool prevent_deferred_probe;    // 禁止延迟 probe
    bool driver_managed_dma;        // 驱动自己管理 DMA，不需要 core 介入
};
```

`to_platform_driver()` 宏（`platform_device.h:258`）：
```c
#define to_platform_driver(drv) \
    container_of((drv), struct platform_driver, driver)
```

### 5.3 platform 总线 match 逻辑

platform 总线的 match 按优先级依次尝试：

```
platform_match(dev, drv)
 │
 ├─ 1. driver_override 检查
 │      if (pdev->driver_override)
 │          return !strcmp(pdev->driver_override, drv->name);
 │
 ├─ 2. Device Tree of_match_table 匹配
 │      of_driver_match_device(dev, drv)
 │          → 比较 device_node.compatible 与 drv->of_match_table
 │
 ├─ 3. ACPI acpi_match_table 匹配
 │      acpi_driver_match_device(dev, drv)
 │
 ├─ 4. platform_device_id 表匹配
 │      platform_match_id(pdrv->id_table, pdev)
 │          → 比较 pdev->name 与 id_table 中每个 id.name
 │
 └─ 5. 名字精确匹配（fallback）
        strcmp(pdev->name, drv->name) == 0
```

### 5.4 module_platform_driver() 宏的魔法

```c
// include/linux/platform_device.h:294-296
#define module_platform_driver(__platform_driver) \
    module_driver(__platform_driver, platform_driver_register, \
                  platform_driver_unregister)
```

展开后等价于：
```c
static int __init my_driver_init(void) {
    return platform_driver_register(&my_platform_driver);
}
module_init(my_driver_init);

static void __exit my_driver_exit(void) {
    platform_driver_unregister(&my_platform_driver);
}
module_exit(my_driver_exit);
```

这个宏消除了 99% 的 platform driver 需要写的样板代码。

### 5.5 platform 资源获取

```c
// 获取第 0 个 MMIO 资源并 ioremap
res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
base = devm_ioremap_resource(&pdev->dev, res);

// 获取第 0 个 IRQ 资源
irq = platform_get_irq(pdev, 0);
ret = devm_request_irq(&pdev->dev, irq, my_handler, 0, "my_device", priv);
```

`platform_get_irq()` 内部遍历 `pdev->resource` 数组，查找 `IORESOURCE_IRQ` 类型的资源。对于 Device Tree 设备，资源是在 `of_device_alloc()` 时从 DT 解析填充的。

---

## 6. devres 资源管理机制（devm_*）

### 6.1 为什么需要 devres

传统驱动 probe/remove 的资源管理模式：

```c
// 传统方式（容易遗漏，顺序易出错）
static int my_probe(struct platform_device *pdev)
{
    priv = kzalloc(sizeof(*priv), GFP_KERNEL);
    if (!priv) return -ENOMEM;

    priv->base = ioremap(res->start, resource_size(res));
    if (!priv->base) { ret = -ENOMEM; goto err_free; }

    ret = request_irq(irq, handler, 0, "dev", priv);
    if (ret) goto err_unmap;

    return 0;

err_unmap: iounmap(priv->base);
err_free:  kfree(priv);
    return ret;
}

static void my_remove(struct platform_device *pdev) {
    free_irq(priv->irq, priv);
    iounmap(priv->base);
    kfree(priv);
}
```

这种模式的问题：probe 失败时的 goto 链、remove 函数必须精确镜像 probe 的分配顺序，稍有不慎就是资源泄漏或 double-free。

### 6.2 devres 内部机制

`include/linux/device/devres.h:22-27` 定义分配接口：

```c
void * __malloc
__devres_alloc_node(dr_release_t release, size_t size, gfp_t gfp,
                    int nid, const char *name);
#define devres_alloc(release, size, gfp) \
    __devres_alloc_node(release, size, gfp, NUMA_NO_NODE, #release)
```

内部数据结构：

```
struct devres {
    struct devres_node node;      // 链表节点
    dr_release_t       release;   // 释放函数指针
    /* 实际数据紧跟其后（flexible array）*/
    u8 data[];
};

devres_alloc(release, size, gfp):
  → kmalloc(sizeof(struct devres) + size)
  → 设置 node.release = release
  → 返回 data 指针（用户看到的就是这个）

devres_add(dev, res):
  → spin_lock(&dev->devres_lock)
  → list_add_tail(&res->node.entry, &dev->devres_head)
  → spin_unlock()
```

资源链表如图：

```
dev->devres_head
    │
    ├─ [devres: devm_kzalloc_release]       ← 最后分配的最先释放（LIFO）
    │    data: priv (sizeof(*priv) bytes)
    │
    ├─ [devres: devm_ioremap_release]
    │    data: iomem 地址
    │
    └─ [devres: devm_free_irq]
         data: irq number + dev_id
```

`device_remove()`（probe 失败时）或 `driver_unbind_device()`（移除驱动时）会调用 `devres_release_all(dev)`，**按 LIFO 顺序**逐一调用每个节点的 release 函数，自动完成资源清理，顺序恰好与分配顺序相反，天然正确。

### 6.3 常用 devm_* 接口

```c
// include/linux/device/devres.h:44-86

// 内存分配
void *devm_kmalloc(struct device *dev, size_t size, gfp_t gfp);
void *devm_kzalloc(struct device *dev, size_t size, gfp_t gfp);
void *devm_kmalloc_array(struct device *dev, size_t n, size_t size, gfp_t flags);

// I/O 映射
void __iomem *devm_ioremap_resource(struct device *dev, const struct resource *res);

// 字符串
char *devm_kstrdup(struct device *dev, const char *s, gfp_t gfp);
char *devm_kasprintf(struct device *dev, gfp_t gfp, const char *fmt, ...);

// 自定义 action
int devm_add_action(struct device *dev, void (*action)(void *), void *data);
int devm_add_action_or_reset(struct device *dev, void (*action)(void *), void *data);

// 每 CPU 内存
void __percpu *__devm_alloc_percpu(struct device *dev, size_t size, size_t align);
#define devm_alloc_percpu(dev, type) \
    ((typeof(type) __percpu *)__devm_alloc_percpu(dev, sizeof(type), __alignof__(type)))
```

### 6.4 devres 组（Group）

对于需要"部分回滚"的场景（probe 中途失败，只想回滚某些资源），devres 提供了 group 机制：

```c
static int my_probe(struct platform_device *pdev)
{
    void *group;

    priv = devm_kzalloc(&pdev->dev, sizeof(*priv), GFP_KERNEL);

    group = devres_open_group(&pdev->dev, NULL, GFP_KERNEL);

    ret = setup_hardware(pdev, priv);  // 分配 hw 相关 devres
    if (ret) {
        devres_release_group(&pdev->dev, group);  // 只回滚 group 内的资源
        return ret;
    }

    devres_close_group(&pdev->dev, group);  // 关闭 group（资源仍保留）
    return 0;
}
```

---

## 7. 中断子系统

### 7.1 中断子系统三层架构

```
用户驱动层
  request_irq(virq, handler, flags, name, dev_id)
       │
       v
通用中断层（Generic IRQ Layer）
  irq_desc[virq]               ← 每个虚拟 IRQ 一个描述符
  irq_desc.handle_irq()        ← 流控处理器（handle_level_irq / handle_edge_irq 等）
  irq_desc.action             ← irqaction 链表（共享中断时有多个）
       │
       v
中断控制器层（irq_chip）
  irq_chip.irq_mask()          ← 屏蔽中断
  irq_chip.irq_unmask()        ← 解屏蔽
  irq_chip.irq_ack()           ← 应答中断
  irq_chip.irq_eoi()           ← End Of Interrupt
       │
       v
硬件
  GIC-400 / APIC / PIC / IOAPIC / ...
```

### 7.2 irq_desc 结构体解析

`include/linux/irqdesc.h:80-133` 定义 irq_desc：

```c
struct irq_desc {
    struct irq_common_data irq_common_data;  // 跨硬件共享的 IRQ 数据
    struct irq_data        irq_data;         // per-irq per-chip 数据（含 chip 指针）

    struct irqstat __percpu *kstat_irqs;     // per-CPU 中断计数统计
    irq_flow_handler_t handle_irq;           // 流控处理器（level/edge/...)

    struct irqaction *action;                // IRQ action 链表头（共享中断）

    unsigned int status_use_accessors;       // 中断状态标志
    unsigned int core_internal_state__do_not_mess_with_it; // 内部状态
    unsigned int depth;         // 嵌套 irq_disable() 计数（>0 表示 disabled）
    unsigned int wake_depth;    // irq_set_irq_wake() 嵌套计数
    unsigned int tot_count;     // 总中断次数统计
    unsigned int irq_count;     // 检测 stall 用的计数
    unsigned long last_unhandled; // 最后一次未处理的时间戳（jiffies）
    unsigned int irqs_unhandled; // 未处理计数（spurious 检测）

    atomic_t threads_handled;    // 线程化处理次数
    int      threads_handled_last;

    raw_spinlock_t lock;         // 保护 irq_desc 的自旋锁（不可睡眠）

    struct cpumask *percpu_enabled;  // per-CPU IRQ 使能掩码

#ifdef CONFIG_SMP
    struct irq_redirect redirect;       // 中断重定向（跨 CPU）
    const struct cpumask *affinity_hint; // 用户空间的亲和性提示
    struct irq_affinity_notify *affinity_notify; // 亲和性变更通知
#ifdef CONFIG_GENERIC_PENDING_IRQ
    cpumask_var_t pending_mask;    // 待迁移 CPU 掩码（SMP 亲和性迁移中）
#endif
#endif

    unsigned long threads_oneshot;   // one-shot 线程活跃位图
    atomic_t      threads_active;    // 当前活跃线程数
    wait_queue_head_t wait_for_threads; // sync_irq() 等待队列

    struct mutex request_mutex;  // 保护 request_irq / free_irq 的互斥锁

    int          parent_irq;   // 级联中断控制器场景下的父 IRQ
    struct module *owner;       // 持有该 IRQ action 的模块
    const char   *name;         // /proc/interrupts 显示的名字（流控器名）

#ifdef CONFIG_SPARSE_IRQ
    struct rcu_head rcu;
    struct kobject  kobj;       // SPARSE_IRQ 时暴露到 sysfs
#endif
} ____cacheline_internodealigned_in_smp;
```

**`____cacheline_internodealigned_in_smp` 的意义：**

中断处理是极高频操作，`irq_desc` 对齐到 cache line 边界（通常 64 或 128 字节）可以避免 false sharing：不同 CPU 处理不同 IRQ 时，各自的 `irq_desc` 不会落在同一 cache line，从而不会引发不必要的 cache 一致性流量。

**`depth` 字段与 IRQ 禁用嵌套：**

```
irq_disable() → depth++ ; if (depth == 1) chip->irq_mask()
irq_enable()  → depth-- ; if (depth == 0) chip->irq_unmask()
```

这允许多层代码嵌套禁用/使能同一中断，只有最外层的 enable 才真正解除屏蔽。

### 7.3 irqaction 结构体

`include/linux/interrupt.h:123-140` 定义 irqaction：

```c
struct irqaction {
    irq_handler_t    handler;          // 硬中断处理函数（hardirq context）
    union {
        void         *dev_id;          // 非 per-CPU 中断的设备标识
        void __percpu *percpu_dev_id;  // per-CPU 中断的设备标识
    };
    const struct cpumask *affinity;    // 该 action 的 CPU 亲和性约束
    struct irqaction *next;            // 共享中断链表中的下一个 action
    irq_handler_t    thread_fn;        // 线程化处理函数（IRQF_ONESHOT 等）
    struct task_struct *thread;        // 线程化中断对应的内核线程
    struct irqaction *secondary;       // 强制线程化时的二级 action
    unsigned int     irq;             // IRQ 号
    unsigned int     flags;           // IRQF_* 标志
    unsigned long    thread_flags;    // 线程相关标志
    unsigned long    thread_mask;     // 线程活跃位图位
    const char      *name;           // /proc/interrupts 中的驱动名
    struct proc_dir_entry *dir;       // /proc/irq/N/name 条目
} ____cacheline_internodealigned_in_smp;
```

**共享中断（IRQF_SHARED）的链表结构：**

```
irq_desc[N].action
    │
    ├─ irqaction [USB HCI]   → next
    │    handler: ehci_irq()
    │    dev_id: ehci_hcd
    │
    ├─ irqaction [Audio]     → next
    │    handler: snd_hda_intr()
    │    dev_id: hda_codec
    │
    └─ irqaction [SATA]      → NULL（链表末尾）
         handler: ahci_intr()
         dev_id: ahci_host
```

当共享 IRQ 触发时，内核按链表顺序调用每个 handler，handler 通过 `dev_id` 区分自己的设备是否真的触发了中断，返回 `IRQ_HANDLED` 或 `IRQ_NONE`。

### 7.4 irq_chip 中断控制器操作集

`include/linux/irq.h:494-547` 定义 irq_chip：

```c
struct irq_chip {
    const char *name;          // 控制器名称（如 "GIC-400"、"IOAPIC"）

    // 生命周期
    unsigned int (*irq_startup)(struct irq_data *data);
    void (*irq_shutdown)(struct irq_data *data);
    void (*irq_enable)(struct irq_data *data);
    void (*irq_disable)(struct irq_data *data);

    // 中断控制
    void (*irq_ack)(struct irq_data *data);       // 应答（清除 pending 状态）
    void (*irq_mask)(struct irq_data *data);       // 屏蔽（禁止该中断）
    void (*irq_mask_ack)(struct irq_data *data);   // 屏蔽 + 应答（原子操作）
    void (*irq_unmask)(struct irq_data *data);     // 解屏蔽（允许该中断）
    void (*irq_eoi)(struct irq_data *data);        // End Of Interrupt

    // SMP 亲和性
    int (*irq_set_affinity)(struct irq_data *data,
                            const struct cpumask *dest, bool force);

    // MSI/MSI-X
    void (*irq_compose_msi_msg)(struct irq_data *data, struct msi_msg *msg);
    void (*irq_write_msi_msg)(struct irq_data *data, struct msi_msg *msg);

    // 电源管理
    void (*irq_suspend)(struct irq_data *data);
    void (*irq_resume)(struct irq_data *data);
    void (*irq_pm_shutdown)(struct irq_data *data);

    unsigned long flags;   // IRQCHIP_* 标志
};
```

**irq_ack vs irq_eoi 的区别：**

- `irq_ack`：在硬中断处理开始时应答，告知控制器"我收到了"，用于 **edge-triggered** 中断，防止 edge 再次触发被遗漏
- `irq_eoi`：在硬中断处理结束时发送，告知控制器"我处理完了，可以发下一个"，用于 **level-triggered** 中断和 GIC 等需要显式 EOI 的控制器

### 7.5 irq_domain：硬件中断号映射

`include/linux/irqdomain.h:168-197` 定义 irq_domain：

```c
struct irq_domain {
    struct list_head link;      // 全局 irq_domain 链表节点
    const char       *name;    // 域名（调试用）
    const struct irq_domain_ops *ops;  // 操作集（map/unmap/xlate/alloc...）
    void             *host_data;       // 控制器私有数据

    unsigned int  flags;      // IRQ_DOMAIN_FLAG_* 标志
    unsigned int  mapcount;   // 已映射的 IRQ 数量
    struct mutex  mutex;      // 域操作互斥锁
    struct irq_domain *root;  // 层次域的根域

    struct fwnode_handle *fwnode;  // 关联的固件节点（DT/ACPI）
    enum irq_domain_bus_token bus_token;

    struct irq_domain *parent; // 层次域的父域（IRQ_DOMAIN_HIERARCHY）

    // 反向映射（hwirq → virq）
    irq_hw_number_t hwirq_max;       // 最大硬件 IRQ 号
    unsigned int    revmap_size;     // 线性映射表大小
    struct radix_tree_root revmap_tree;  // 基数树（大稀疏 hwirq 空间用）
    struct irq_data __rcu *revmap[]; // 线性映射表（小密集 hwirq 空间用）
};
```

**映射策略选择：**

```
irq_domain_create_linear()  [irqdomain.h:443]
    → revmap[] 线性数组
    → 适合 hwirq 范围小且连续（如 GIC 有 32-1020 个 hwirq）
    → 查找 O(1)，但预分配数组占用内存

irq_domain_create_tree()    [irqdomain.h:460]
    → radix_tree 基数树
    → 适合 hwirq 稀疏（如 PCI MSI，hwirq 是 Message Address 的一部分）
    → 查找 O(log N)，按需分配

irq_domain_create_nomap()   [irqdomain.h:414]
    → 直接映射（hwirq == virq）
    → 适合固定 IRQ 号的老式架构（x86 ISA 中断）
```

**irq_domain_ops 核心操作：**

```c
struct irq_domain_ops {
    // 匹配：domain 是否响应这个固件节点的中断请求
    int (*match)(struct irq_domain *d, struct device_node *node,
                 enum irq_domain_bus_token bus_token);

    // 映射：创建 hwirq → virq 的映射，初始化 irq_desc
    int (*map)(struct irq_domain *d, unsigned int virq, irq_hw_number_t hw);
    void (*unmap)(struct irq_domain *d, unsigned int virq);

    // 翻译：从固件描述（DT intspec）解析 hwirq 号和触发类型
    int (*xlate)(struct irq_domain *d, struct device_node *node,
                 const u32 *intspec, unsigned int intsize,
                 unsigned long *out_hwirq, unsigned int *out_type);

    // 层次域：分配/释放 IRQ
    int (*alloc)(struct irq_domain *d, unsigned int virq,
                 unsigned int nr_irqs, void *arg);
    void (*free)(struct irq_domain *d, unsigned int virq, unsigned int nr_irqs);

    // 层次域：激活（在 request_irq 时将 MSI msg 写入硬件）
    int (*activate)(struct irq_domain *d, struct irq_data *irqd, bool reserve);
    void (*deactivate)(struct irq_domain *d, struct irq_data *irq_data);
};
```

### 7.6 request_irq() 完整流程

`include/linux/interrupt.h:172-177` 定义 `request_irq()`：

```c
static inline int __must_check
request_irq(unsigned int irq, irq_handler_t handler, unsigned long flags,
            const char *name, void *dev)
{
    return request_threaded_irq(irq, handler, NULL,
                                flags | IRQF_COND_ONESHOT, name, dev);
}
```

调用链展开：

```
request_irq(irq, handler, flags, name, dev_id)
 │
 └─ request_threaded_irq(irq, handler, NULL, flags, name, dev_id)
       │
       ├─ irq_to_desc(irq)              // 查找 irq_desc
       │
       ├─ 分配并初始化 struct irqaction
       │    action->handler = handler
       │    action->thread_fn = thread_fn  // NULL
       │    action->flags = flags
       │    action->name = name
       │    action->dev_id = dev_id
       │
       ├─ mutex_lock(&desc->request_mutex)
       │
       ├─ __setup_irq(irq, desc, action)
       │    │
       │    ├─ 若 thread_fn 非 NULL：
       │    │    创建内核线程 kthread_create(irq_thread, ...)
       │    │
       │    ├─ 把 action 加入 desc->action 链表
       │    │    (共享中断按 IRQF_SHARED 标志判断)
       │    │
       │    ├─ irq_startup(desc, ...)     // 启动 IRQ（首次注册时）
       │    │    → chip->irq_startup()
       │    │    或 chip->irq_enable() / chip->irq_unmask()
       │    │
       │    └─ irq_domain_activate_irq() // 层次域场景下激活中断
       │         (例如：将 MSI message 写入 PCI 设备的 MSI 寄存器)
       │
       └─ mutex_unlock(&desc->request_mutex)
```

### 7.7 中断线程化（Threaded IRQ）

当 `thread_fn` 非 NULL 时，中断被线程化：

```
硬件中断触发
 │
 └─ generic_handle_irq_desc(desc)          [irqdesc.h:184]
       → desc->handle_irq(desc)            // 流控处理器
             │
             └─ handle_irq_event(desc)
                   │
                   ├─ action->handler(irq, dev_id)  // hardirq handler
                   │    返回 IRQ_WAKE_THREAD  → 唤醒线程
                   │    返回 IRQ_HANDLED      → 结束
                   │    返回 IRQ_NONE         → 尝试下一个 action（共享中断）
                   │
                   └─ 若 IRQ_WAKE_THREAD：
                        wake_up_process(action->thread)
                         │
                         └─ irq_thread()  // 内核线程（进程上下文）
                                │
                                └─ action->thread_fn(irq, dev_id)
```

**IRQF_ONESHOT 的语义：**

线程化中断在 hardirq handler 返回后，IRQ 保持 masked 状态（不再触发），直到 `thread_fn` 执行完毕才 unmask。这防止了线程还未处理完时 IRQ 重新进来造成竞态。所有只有 `thread_fn` 没有 `handler` 的中断必须使用 IRQF_ONESHOT。

### 7.8 MSI/MSI-X 中断流程

MSI（Message Signaled Interrupts）不使用物理 IRQ 线，而是通过 PCIe 总线的写操作触发中断：

```
PCI 设备初始化 MSI：
 pci_enable_msi(pdev)
   │
   └─ msi_setup_irqs(dev, nvec, type)
        │
        └─ irq_domain_alloc_irqs(dev->msi.domain, nvec, ...)
             │
             ├─ __irq_domain_alloc_irqs()
             │    → 分配 virq 号
             │    → 调用 domain->ops->alloc()（分配 CPU 向量）
             │
             └─ irq_domain_activate_irq()
                  → domain->ops->activate()
                  → chip->irq_compose_msi_msg()  // 组装 MSI 消息（Address + Data）
                  → chip->irq_write_msi_msg()    // 写入 PCI 配置空间
                       ↓
                  PCI 设备的 MSI Capability 寄存器：
                    Message Address: LAPIC 物理地址（x86 APIC）
                    Message Data: 向量号 + 触发方式

PCIe 设备产生中断时：
  → 发出写事务（Address=MSI Address, Data=MSI Data）
  → IOAPIC/LAPIC 接收后触发对应 CPU 的本地中断
  → 进入正常中断处理流程（generic_handle_irq_desc → handle_irq → ...）
```

MSI-X 在此基础上支持每个中断独立的 Message Address 和 Data，允许设备将不同中断路由到不同 CPU，实现真正的多队列并行。

---

## 8. DMA 子系统

### 8.1 DMA 子系统的核心问题

```
问题 1：地址空间不匹配
  设备 DMA 地址（总线地址）≠ CPU 物理地址 ≠ CPU 虚拟地址
  需要一套统一的 mapping API 完成地址转换

问题 2：cache 一致性
  CPU cache 与设备可见的内存内容可能不一致
  需要在 CPU 访问和设备访问之间做 cache 刷新/失效

问题 3：设备地址限制
  老设备只能访问 32-bit 甚至 24-bit 地址空间
  高地址内存需要 bounce buffer 才能被这些设备使用
```

### 8.2 DMA 方向枚举

```c
enum dma_data_direction {
    DMA_BIDIRECTIONAL = 0,  // 双向（读写均有，cache 需全面处理）
    DMA_TO_DEVICE     = 1,  // CPU → Device（DMA write）CPU 需先 flush cache
    DMA_FROM_DEVICE   = 2,  // Device → CPU（DMA read）DMA 完成后 CPU 需 invalidate cache
    DMA_NONE          = 3,  // 仅用于调试断言
};
```

正确选择方向的重要性：
- `DMA_TO_DEVICE`：map 时 flush CPU cache（把 dirty cache line 写回内存），保证设备读到最新数据
- `DMA_FROM_DEVICE`：unmap 时 invalidate CPU cache（丢弃 cache），保证 CPU 读到设备写入的最新数据
- `DMA_BIDIRECTIONAL`：map 时 flush + unmap 时 invalidate，性能最差但最安全

### 8.3 dma_map_single() 完整路径

`include/linux/dma-mapping.h:502-512` 定义：

```c
static inline dma_addr_t dma_map_single_attrs(struct device *dev, void *ptr,
        size_t size, enum dma_data_direction dir, unsigned long attrs)
{
    // 安全检查：拒绝映射 vmalloc 地址（vmalloc 的物理页不连续）
    if (dev_WARN_ONCE(dev, is_vmalloc_addr(ptr),
                      "rejecting DMA map of vmalloc memory\n"))
        return DMA_MAPPING_ERROR;

    debug_dma_map_single(dev, ptr, size);   // 调试辅助（CONFIG_DMA_API_DEBUG）

    return dma_map_page_attrs(dev,          // 转换为 page+offset 形式
            virt_to_page(ptr),
            offset_in_page(ptr),
            size, dir, attrs);
}
```

`dma_map_page_attrs()` 根据设备是否有 IOMMU 走不同路径：

```
dma_map_page_attrs(dev, page, offset, size, dir, attrs)
 │
 ├─ 路径 A：IOMMU 路径（dev->dma_iommu = true）
 │    iommu_dma_map_page(dev, page, offset, size, dir, attrs)
 │      → 在 IOMMU 页表中建立 IOVA（IO Virtual Address）→ PA 映射
 │      → 返回 IOVA 作为设备可见的 DMA 地址
 │
 ├─ 路径 B：直接映射（无 IOMMU，设备支持足够大地址）
 │    phys_to_dma(dev, page_to_phys(page) + offset)
 │      → 物理地址 + 可选的偏移（部分架构需要加 PCI_DRAM_OFFSET）
 │      → 返回物理地址（或其加偏移后的值）作为 DMA 地址
 │
 └─ 路径 C：SWIOTLB 路径（设备无法访问高地址内存）
      swiotlb_map(dev, phys, size, dir, attrs)
        → 在低地址 bounce buffer 区域分配替代缓冲区
        → DMA_TO_DEVICE：memcpy(bounce_buf, orig_buf, size)
        → 返回 bounce buffer 的物理地址作为 DMA 地址
        → unmap 时（DMA_FROM_DEVICE）：memcpy(orig_buf, bounce_buf, size)
```

### 8.4 SWIOTLB（Software IO TLB）深度解析

SWIOTLB 是在软件层面解决 DMA 地址限制的机制，主要用于：
1. 不支持 64-bit DMA 地址的老设备（如仅支持 32-bit 的网卡）在高内存系统中工作
2. 没有 IOMMU 时的隔离（Xen 等虚拟化场景）

```
物理内存布局（x86，4GB+ 内存）：

  0          4GB                         64GB
  ┌──────────┬──────────────────────────┐
  │ 低 4GB   │       高地址内存         │
  │ （设备   │  （只有支持 64-bit DMA   │
  │  可访问）│   的设备才能访问）       │
  └──────────┴──────────────────────────┘
       │
   SWIOTLB bounce buffer 在低 4GB 区域预留（默认 64MB，可通过 swiotlb= 调整）

DMA 写操作（FROM_DEVICE）：
  1. dma_map_single(dev, high_buf, size, DMA_FROM_DEVICE)
       → 在 bounce_buf（低地址）分配同等大小空间
       → 返回 bounce_buf 的物理地址给设备
  2. 设备 DMA 写入 bounce_buf
  3. dma_unmap_single(dev, dma_addr, size, DMA_FROM_DEVICE)
       → memcpy(high_buf, bounce_buf, size)   // 同步到原始缓冲区
       → 释放 bounce_buf 空间

DMA 读操作（TO_DEVICE）：
  1. dma_map_single(dev, high_buf, size, DMA_TO_DEVICE)
       → 分配 bounce_buf
       → memcpy(bounce_buf, high_buf, size)   // 先同步内容
       → 返回 bounce_buf 地址给设备
  2. 设备 DMA 读取 bounce_buf
  3. dma_unmap_single(): 释放 bounce_buf
```

SWIOTLB 的性能开销来自额外的 `memcpy`，因此高性能场景应尽量使用 IOMMU 或确保驱动分配在低地址。

### 8.5 Scatter-Gather DMA

`dma_map_sg()`（`include/linux/dma-mapping.h:588`）处理不连续的物理内存：

```c
#define dma_map_sg(d, s, n, r) dma_map_sg_attrs(d, s, n, r, 0)

// 内部：
// 将 scatterlist 数组中每个段映射到 DMA 地址
// 如果 IOMMU 支持，相邻段可能被合并为连续 IOVA 段
// 返回实际映射的段数（合并后可能小于输入段数）
```

使用模式：
```c
struct scatterlist sg[N];
sg_init_table(sg, N);
sg_set_page(&sg[0], page0, len0, 0);
sg_set_page(&sg[1], page1, len1, 0);

// 映射：返回实际 nents（IOMMU 可能合并）
nents = dma_map_sg(dev, sg, N, DMA_FROM_DEVICE);

// 编程硬件 DMA 描述符
for_each_sg(sg, s, nents, i) {
    hw_desc[i].addr = sg_dma_address(s);  // DMA 地址
    hw_desc[i].len  = sg_dma_len(s);      // 长度
}

// DMA 完成后解映射
dma_unmap_sg(dev, sg, N, DMA_FROM_DEVICE);
```

### 8.6 DMA 一致性内存

对于需要 CPU 和设备都能访问且始终保持一致的内存（如描述符环），使用一致性 DMA 分配：

```c
// 分配一致性内存（coherent / consistent DMA memory）
void *cpu_addr = dma_alloc_coherent(dev, size, &dma_handle, GFP_KERNEL);

// 这片内存：
// - CPU 可以直接读写（通过 cpu_addr 虚拟地址）
// - 设备可以直接读写（通过 dma_handle DMA 地址）
// - 两者总是看到相同内容，无需手动 sync
// - 通常实现为不可 cache 的映射（non-cacheable）或 cache 一致性映射

dma_free_coherent(dev, size, cpu_addr, dma_handle);
```

一致性内存与流式 DMA 的对比：

```
                  一致性 DMA              流式 DMA（map/unmap）
CPU 缓存         uncached 或 cache bypass   cached（正常访问）
同步开销         无（始终一致）             需要 map/unmap 时显式同步
延迟             较高（无 cache 加速）      较低（CPU 访问可 cache）
适用场景         DMA 描述符、命令队列       数据缓冲区（skb、bio page）
```

---

## 9. 电源管理（Runtime PM 与系统休眠）

### 9.1 电源管理的两个维度

Linux 设备电源管理分为两个正交的维度：

```
维度 1：系统级睡眠（System Sleep）
  用户发起：echo mem > /sys/power/state
  或 systemd suspend/hibernate
  所有设备按照 dpm_list 顺序执行 suspend/resume 回调
  目标：整个系统进入低功耗状态

维度 2：运行时 PM（Runtime PM）
  设备空闲时自动进入低功耗状态，无需系统整体休眠
  驱动通过 pm_runtime_get/put 管理设备激活/空闲
  各设备独立决策，互不干扰
```

### 9.2 dev_pm_ops 完整回调表

`include/linux/pm.h:288-312` 定义 dev_pm_ops：

```c
struct dev_pm_ops {
    // 系统睡眠（S3 suspend-to-RAM）
    int (*prepare)(struct device *dev);      // 禁止新的运行时 PM 请求
    void (*complete)(struct device *dev);    // 恢复运行时 PM
    int (*suspend)(struct device *dev);      // 保存设备状态，设备仍有电
    int (*resume)(struct device *dev);       // 恢复设备状态
    int (*suspend_late)(struct device *dev); // suspend 的后半段（中断已禁用）
    int (*resume_early)(struct device *dev); // resume 的前半段

    int (*suspend_noirq)(struct device *dev); // 系统完全停转后（最后）
    int (*resume_noirq)(struct device *dev);  // 系统恢复最早

    // 休眠（S4 hibernate）
    int (*freeze)(struct device *dev);        // 类似 suspend，但为 hibernation
    int (*thaw)(struct device *dev);          // 类似 resume
    int (*freeze_late)(struct device *dev);
    int (*thaw_early)(struct device *dev);
    int (*freeze_noirq)(struct device *dev);
    int (*thaw_noirq)(struct device *dev);
    int (*poweroff)(struct device *dev);      // 保存到磁盘后关闭设备
    int (*restore)(struct device *dev);       // 从磁盘镜像恢复
    int (*poweroff_late)(struct device *dev);
    int (*restore_early)(struct device *dev);
    int (*poweroff_noirq)(struct device *dev);
    int (*restore_noirq)(struct device *dev);

    // 运行时 PM
    int (*runtime_suspend)(struct device *dev);  // 设备空闲，进入低功耗
    int (*runtime_resume)(struct device *dev);   // 设备被需要，恢复
    int (*runtime_idle)(struct device *dev);     // 使用计数降为 0 时的回调
};
```

**系统睡眠的回调顺序（suspend 路径）：**

```
用户写 /sys/power/state = "mem"
 │
 ├─ dpm_prepare(PMSG_SUSPEND)    → 所有设备的 prepare()（顺序：父先子后）
 │
 ├─ dpm_suspend(PMSG_SUSPEND)    → 所有设备的 suspend()（顺序：父先子后）
 │    [调用 dev_pm_ops.suspend 或 bus->pm->suspend]
 │
 ├─ dpm_suspend_late(PMSG_SUSPEND) → suspend_late()（中断将被禁用）
 │
 ├─ dpm_suspend_noirq(PMSG_SUSPEND) → suspend_noirq()（中断已禁用）
 │
 └─ 进入低功耗状态（S3/S4）

resume 路径（相反顺序，子先父后）：
 ├─ dpm_resume_noirq(PMSG_RESUME) → resume_noirq()
 ├─ dpm_resume_early(PMSG_RESUME) → resume_early()
 ├─ dpm_resume(PMSG_RESUME)       → resume()
 └─ dpm_complete(PMSG_RESUME)     → complete()
```

### 9.3 Runtime PM 核心机制

Runtime PM 基于**使用计数**（usage count）：

```c
// include/linux/pm_runtime.h

// 增加使用计数 + 如果设备已 suspended 则触发 resume
pm_runtime_get_sync(dev)   // 同步（等待 resume 完成）
pm_runtime_get(dev)        // 异步（排队 resume 请求）

// 减少使用计数 + 如果降为 0 则检查是否可以 suspend
pm_runtime_put(dev)        // 异步（排队空闲检查）
pm_runtime_put_sync(dev)   // 同步（直接检查并 suspend）
```

内部状态机：

```
             pm_runtime_get_sync()
                     │
                     v
              ┌─────────────┐    pm_runtime_put_sync()   ┌──────────────┐
              │   RPM_ACTIVE │ ─────────────────────────> │  RPM_IDLE    │
              │              │ <────────────────────────── │  (检查是否   │
              └─────────────┘    runtime_idle() 返回 0    │   可以 susp) │
                                                          └──────┬───────┘
                                                                 │ runtime_idle()
                                                                 │ 返回 0 且
                                                                 │ usage_count == 0
                                                                 v
              ┌─────────────┐   runtime_resume()         ┌──────────────┐
              │ RPM_RESUMING │ <────────────────────────── │RPM_SUSPENDING│
              └─────────────┘                             └──────┬───────┘
                                                                 │ runtime_suspend()
                                                                 │ 成功
                                                                 v
                                                         ┌───────────────┐
                                                         │ RPM_SUSPENDED │
                                                         └───────────────┘
```

### 9.4 autosuspend 延迟机制

直接的 `pm_runtime_put_sync()` 可能导致设备频繁挂起/恢复，增加功耗和延迟。autosuspend 引入延迟：

```c
// 驱动初始化时：
pm_runtime_use_autosuspend(dev);              // 启用 autosuspend
pm_runtime_set_autosuspend_delay(dev, 2000);  // 设置 2000ms 延迟

// 驱动使用时：
pm_runtime_get_sync(dev);
    /* 使用设备 */
pm_runtime_put_autosuspend(dev);
// → 记录最后访问时间
// → 2000ms 后若没有新的 get，才真正调用 runtime_suspend()
```

autosuspend 的实现使用定时器：

```
pm_runtime_put_autosuspend(dev)
 │
 ├─ 更新 dev->power.last_busy = ktime_get()
 │
 └─ 排队 delayed_work（pm_request_autosuspend）
      delay = autosuspend_delay - (now - last_busy)
      若 delay <= 0：立即 suspend
      若 delay > 0：mod_timer，延迟 delay 毫秒后 suspend
```

### 9.5 Wakeup Source

设备在系统 suspend 期间可以作为唤醒源，通过 wakeup source 机制管理：

```c
// 声明设备可唤醒系统
device_init_wakeup(dev, true);

// 在中断 handler 中声明唤醒事件
pm_wakeup_event(dev, 0);    // 0 = 立即
pm_wakeup_event(dev, 500);  // 500ms 超时（用于防抖动）

// 驱动卸载时
device_init_wakeup(dev, false);
```

内部实现通过 `wakeup_source` 结构体跟踪每个设备的唤醒事件，suspend 过程中检查是否有挂起的唤醒事件，若有则终止 suspend 流程。

---

## 10. sysfs 接口与 uevent 机制

### 10.1 device_attribute 与 DEVICE_ATTR 宏族

`include/linux/device.h:105-111` 定义 device_attribute：

```c
struct device_attribute {
    struct attribute attr;    // 属性元数据（name、mode）
    ssize_t (*show)(struct device *dev, struct device_attribute *attr,
                    char *buf);   // 读操作：填充 buf，返回字节数
    ssize_t (*store)(struct device *dev, struct device_attribute *attr,
                     const char *buf, size_t count);  // 写操作
};
```

**宏族速查表（`include/linux/device.h:157-217`）：**

```c
// 完整宏（指定权限和函数名）
DEVICE_ATTR(_name, _mode, _show, _store)
  → struct device_attribute dev_attr_##_name = __ATTR(_name, _mode, _show, _store)

// 便利宏（函数名从属性名推导）
DEVICE_ATTR_RW(_name)      → mode=0644, show=_name##_show, store=_name##_store
DEVICE_ATTR_RO(_name)      → mode=0444, show=_name##_show, store=NULL
DEVICE_ATTR_WO(_name)      → mode=0200, show=NULL, store=_name##_store
DEVICE_ATTR_ADMIN_RW(_name)→ mode=0600
DEVICE_ATTR_ADMIN_RO(_name)→ mode=0400

// 标量类型专用（内置 show/store 实现）
DEVICE_ULONG_ATTR(_name, _mode, _var)  // 读写 unsigned long 变量
DEVICE_INT_ATTR(_name, _mode, _var)    // 读写 int 变量
DEVICE_BOOL_ATTR(_name, _mode, _var)   // 读写 bool 变量
DEVICE_STRING_ATTR_RO(_name, _mode, _var) // 只读 string 变量
```

### 10.2 sysfs_emit() 的正确用法

`sysfs_emit()` 是 sysfs show 函数的推荐输出函数（替代 `sprintf`）：

```c
// include/linux/sysfs.h:495-497
int sysfs_emit(char *buf, const char *fmt, ...);
int sysfs_emit_at(char *buf, int at, const char *fmt, ...);

// 正确的 show 函数实现：
static ssize_t my_attr_show(struct device *dev,
                             struct device_attribute *attr, char *buf)
{
    struct my_priv *priv = dev_get_drvdata(dev);
    return sysfs_emit(buf, "%u\n", priv->some_value);
    // sysfs_emit 自动处理 PAGE_SIZE 边界检查
    // 末尾的 '\n' 是 sysfs 约定（让 cat 输出更友好）
}
```

`sysfs_emit` 相比 `sprintf` 的优势：
1. 自动限制输出不超过 `PAGE_SIZE`（sysfs buf 大小上限）
2. 在超出时打印 `WARN_ONCE` 并截断，而非 buffer overflow
3. 可以与 `sysfs_emit_at` 组合进行多段输出

### 10.3 属性组（attribute_group）

```c
// 属性数组
static DEVICE_ATTR_RO(version);
static DEVICE_ATTR_RW(enable);
static DEVICE_ATTR_RO(status);

static struct attribute *my_attrs[] = {
    &dev_attr_version.attr,
    &dev_attr_enable.attr,
    &dev_attr_status.attr,
    NULL,
};

// 属性组（可选：条件可见性、子目录名）
static const struct attribute_group my_attr_group = {
    .name   = "my_subsystem",   // 若非 NULL，在设备目录下创建子目录
    .attrs  = my_attrs,
    .is_visible = my_attr_is_visible,  // 动态控制属性可见性
};

static const struct attribute_group *my_attr_groups[] = {
    &my_attr_group,
    NULL,
};

// 注册：在 driver 结构体中设置
static struct platform_driver my_driver = {
    .driver = {
        .name   = "my_device",
        .groups = my_attr_groups,  // probe 成功后自动创建
    },
    ...
};
```

### 10.4 sysfs_create_group() 手动管理

对于需要动态创建/删除属性组的场景：

```c
// include/linux/sysfs.h:445-447
int __must_check sysfs_create_group(struct kobject *kobj,
                                    const struct attribute_group *grp);
int __must_check sysfs_create_groups(struct kobject *kobj,
                                     const struct attribute_group **groups);

// 使用示例（在 probe 中）：
ret = sysfs_create_group(&dev->kobj, &my_attr_group);
if (ret)
    goto err_sysfs;

// 对应的清理（在 remove 中）：
sysfs_remove_group(&dev->kobj, &my_attr_group);

// devres 版本（自动清理）：
ret = devm_device_add_group(dev, &my_attr_group);
```

### 10.5 uevent 机制深度解析

uevent 是内核向用户空间（udev/systemd-udevd）通知设备状态变化的机制：

**`kobject_uevent()` 调用链（`include/linux/kobject.h:214`）：**

```
kobject_uevent(kobj, KOBJ_ADD)
 │
 └─ kobject_uevent_env(kobj, action, NULL)
       │
       ├─ 构建 kobj_uevent_env 环境变量：
       │    ACTION=add
       │    DEVPATH=/devices/platform/serial8250.0
       │    SUBSYSTEM=platform
       │    SEQNUM=12345     （全局单调递增，uevent_seqnum）
       │
       ├─ 遍历 kobj 的 kset 链，调用 kset->uevent_ops->uevent()
       │    → 补充总线/子系统特有变量（如 MODALIAS）
       │
       ├─ 若 CONFIG_UEVENT_HELPER 启用：
       │    call_usermodehelper(uevent_helper, argv, envp, ...)
       │    （执行 /sbin/hotplug 脚本）
       │
       └─ netlink_broadcast()
            → 通过 NETLINK_KOBJECT_UEVENT socket 广播给所有监听者
            → udev daemon 接收并处理（加载模块、创建设备节点等）
```

**uevent 动作类型（`include/linux/kobject.h:53-62`）：**

```c
enum kobject_action {
    KOBJ_ADD,       // 设备添加（device_add 末尾）
    KOBJ_REMOVE,    // 设备移除（device_del 开头）
    KOBJ_CHANGE,    // 设备状态变化（驱动主动触发，如 battery level 变化）
    KOBJ_MOVE,      // 设备在 sysfs 中移动（device_move）
    KOBJ_ONLINE,    // CPU/Memory 热插拔上线
    KOBJ_OFFLINE,   // CPU/Memory 热插拔下线
    KOBJ_BIND,      // 驱动绑定完成
    KOBJ_UNBIND,    // 驱动解绑完成
};
```

**uevent_seqnum 的作用：**

```c
// include/linux/kobject.h:41
extern atomic64_t uevent_seqnum;
```

全局单调递增序号确保用户空间能按正确顺序处理 uevent。udevd 通过 SEQNUM 实现"等待特定设备完全初始化"的语义（`udev_monitor_receive_device()` + `udev_queue_get_udev_is_active()`）。

### 10.6 MODALIAS 自动加载模块

MODALIAS 是 uevent 最重要的环境变量之一，它让内核自动加载合适的驱动模块：

```
以 USB 设备为例：
  MODALIAS=usb:v1234p5678d0100dc00dsc00dp00ic03isc01ip01in00

格式：总线类型:字段=值...
  v1234  → idVendor = 0x1234
  p5678  → idProduct = 0x5678
  d0100  → bcdDevice = 0x0100
  icXX   → bInterfaceClass

udevd 收到后执行：
  modprobe "usb:v1234p5678..."

内核的模块别名数据库（/lib/modules/version/modules.alias）包含：
  alias usb:v1234p5678* my_usb_driver

modprobe 找到 my_usb_driver 并加载，完成设备驱动的自动加载。
```

---

## 11. 设备链接（Device Links）

### 11.1 设备链接的背景

现代 SOC 中设备之间存在复杂的依赖关系，例如 USB 控制器依赖 PHY，PHY 依赖时钟，时钟依赖电源调节器。传统方式通过 `driver_register` 顺序和 `-EPROBE_DEFER` 隐式处理，但依赖关系不透明，运行时 PM 也无法正确管理"消费者先于供应商 suspend"的顺序。

设备链接（Device Links）显式描述这些依赖：

### 11.2 device_link 结构体

`include/linux/device.h:688-700` 定义 device_link：

```c
struct device_link {
    struct device *supplier;        // 供应商设备（被依赖方）
    struct list_head s_node;        // 链入 supplier->links.consumers
    struct device *consumer;        // 消费者设备（依赖方）
    struct list_head c_node;        // 链入 consumer->links.suppliers
    struct device link_dev;         // 链接自身作为设备出现在 sysfs
    enum device_link_state status;  // 链接状态
    u32 flags;                      // DL_FLAG_* 标志
    refcount_t rpm_active;          // 供应商 runtime PM 激活引用计数
    struct kref kref;               // 链接自身的引用计数
    struct work_struct rm_work;     // 异步删除 work
    bool supplier_preactivated;     // 供应商在消费者 probe 前已激活
};
```

**device_link_state 状态机（`include/linux/device.h:303-310`）：**

```c
enum device_link_state {
    DL_STATE_NONE = -1,         // 不追踪驱动状态
    DL_STATE_DORMANT = 0,       // 供应商/消费者驱动均未绑定
    DL_STATE_AVAILABLE,         // 供应商驱动已绑定，消费者未绑定
    DL_STATE_CONSUMER_PROBE,    // 消费者正在 probe（供应商已绑定）
    DL_STATE_ACTIVE,            // 供应商/消费者均已绑定
    DL_STATE_SUPPLIER_UNBIND,   // 供应商正在解绑
};
```

### 11.3 设备链接标志

```c
// include/linux/device.h:325-334
#define DL_FLAG_STATELESS          BIT(0)  // 静态链接，core 不自动删除
#define DL_FLAG_AUTOREMOVE_CONSUMER BIT(1) // 消费者解绑后自动删除链接
#define DL_FLAG_PM_RUNTIME          BIT(2) // 链接影响 runtime PM（供应商须先 resume）
#define DL_FLAG_RPM_ACTIVE          BIT(3) // 创建链接时立即激活供应商
#define DL_FLAG_AUTOREMOVE_SUPPLIER BIT(4) // 供应商解绑后自动删除链接
#define DL_FLAG_AUTOPROBE_CONSUMER  BIT(5) // 供应商 probe 后自动触发消费者 probe
#define DL_FLAG_MANAGED             BIT(6) // core 追踪驱动状态（内部用）
#define DL_FLAG_SYNC_STATE_ONLY     BIT(7) // 仅影响 sync_state() 行为
#define DL_FLAG_INFERRED            BIT(8) // 由固件数据（DT/ACPI）推导，非驱动主动创建
#define DL_FLAG_CYCLE               BIT(9) // 存在循环依赖（特殊处理）
```

### 11.4 设备链接的运行时 PM 影响

```
consumer->pm_runtime_get_sync()
  │
  └─ 遍历 consumer->links.suppliers
       对每个 DL_FLAG_PM_RUNTIME 的 supplier：
         pm_runtime_get_sync(supplier)   // 确保供应商先 resume
           │
           └─ 若 supplier->runtime_suspend()
                pm_runtime_resume(supplier)
                  [等待 supplier ready]

consumer->pm_runtime_put()
  │
  └─ 对每个 DL_FLAG_PM_RUNTIME 的 supplier：
       pm_runtime_put(supplier)   // 供应商的 usage count 也减少
         [supplier 可以在消费者 suspend 后再 suspend]
```

---

## 12. 总结：设计哲学与全局视图

### 12.1 分层抽象的价值

```
层次            抽象对象            解决的问题
─────────────────────────────────────────────────────
基础设施层    kobject/kref        引用计数、sysfs 目录、uevent
类型层        ktype/kset          对象行为定义、分组管理
总线层        bus_type            match 策略、probe 调度
设备层        device              设备树、资源、PM 状态
驱动层        device_driver       probe/remove 回调
特化层        platform_device     SOC 无总线设备
中断层        irq_desc/domain     IRQ 抽象、hwirq 映射
DMA 层        dma_map_ops         地址转换、cache 一致性
PM 层         dev_pm_ops          休眠/运行时 PM 回调
```

每层只知道下层的 API，上层只被下层反向调用（回调），形成清晰的依赖方向。

### 12.2 为什么这样设计——关键决策回顾

**决策 1：kobject 嵌入而非继承**

通过在具体结构体（`device`、`irq_desc`、`kset` 本身）中嵌入 kobject，避免了 C 语言虚函数继承的限制，同时通过 `container_of()` 实现了多态。这比 C++ 继承更灵活：一个结构体可以同时嵌入多个不同的"基类"。

**决策 2：kref 使用 refcount_t 而非 atomic_t**

`refcount_t` 有溢出保护，在引用计数意外降为 0 后阻止它从 0 再次增加（会触发 `WARN` 而非静默 UAF）。这对安全性至关重要，尤其是用户空间可以通过 sysfs 触发对 kobject 引用计数的操作。

**决策 3：probe 可返回 -EPROBE_DEFER**

而非"所有驱动按固定顺序加载"。这允许内核按 initcall 顺序初始化，依赖未满足的设备自动延迟，最终所有依赖都会被满足（或报告真正的错误），而不需要在 init 代码中硬编码顺序。

**决策 4：devres LIFO 释放顺序**

资源按分配的相反顺序释放，这对大多数资源来说是天然正确的（后分配的资源可能依赖先分配的），消除了手动管理 goto-cleanup 链的错误倾向。

**决策 5：irq_domain 隔离硬件与软件 IRQ 号**

不同平台的 GIC、APIC、IOAPIC 有各自的 hwirq 号空间，irq_domain 提供统一的 virq 号给内核其他代码，完全隔离了平台差异，使驱动代码不需要知道具体中断控制器的实现。

### 12.3 完整数据流视图

```
[用户写 /sys/bus/platform/drivers/my_driver/bind = "my_device.0"]
 │
 ↓ (sysfs write → driver_bind_store)
[device_driver_attach(drv, dev)]
 │
 ↓
[really_probe(dev, drv)]          [dd.c:607]
 ├─ device_links_check_suppliers()  // device link 检查
 ├─ pinctrl_bind_pins()             // pin mux 配置
 ├─ bus->dma_configure()            // IOMMU/DMA 初始化
 ├─ driver_sysfs_add()              // 创建 driver 符号链接
 ├─ pm_domain->activate()           // 电源域激活
 └─ drv->probe(dev)                 // 驱动 probe！
      │
      ├─ devm_kzalloc(dev, ...)         // devres 内存分配
      ├─ devm_ioremap_resource(...)     // I/O 内存映射
      ├─ platform_get_irq()            // 获取 IRQ 号
      │    └─ irq_domain 反向映射（hwirq → virq）
      ├─ devm_request_irq(...)         // 注册中断处理函数
      │    └─ __setup_irq → irq_startup → chip->irq_unmask
      ├─ dma_map_single(...)           // DMA 映射
      │    ├─ IOMMU 路径：建立 IOVA→PA 页表
      │    ├─ 直接映射：phys_to_dma
      │    └─ SWIOTLB：bounce buffer
      ├─ sysfs_create_group(...)       // 创建设备属性
      ├─ pm_runtime_enable(dev)        // 启用 runtime PM
      ├─ pm_runtime_use_autosuspend(dev)
      └─ pm_runtime_set_autosuspend_delay(dev, 2000)

      [probe 成功]
           │
           ↓
      kobject_uevent(KOBJ_BIND)       // 通知用户空间：驱动已绑定
      → udevd 处理 uevent
           │
           ↓
      设备正常运行：
        驱动通过 pm_runtime_get_sync/put 管理电源
        用户通过 sysfs 读写设备属性
        硬件中断 → irq_desc → irqaction.handler → 线程化处理
```

### 12.4 调试工具一览

```
sysfs 信息查询：
  /sys/bus/platform/devices/     - 所有 platform 设备
  /sys/bus/platform/drivers/     - 所有 platform 驱动
  cat /sys/bus/platform/devices/my_device.0/driver  - 查看绑定驱动
  cat /sys/devices/.../power/runtime_status          - runtime PM 状态

中断信息：
  cat /proc/interrupts            - 所有中断统计
  cat /proc/irq/N/affinity       - IRQ N 的 CPU 亲和性

DMA 调试（CONFIG_DMA_API_DEBUG）：
  CONFIG_DMA_API_DEBUG=y 时，每次 map/unmap 都会做一致性检查

设备链接：
  ls /sys/bus/platform/devices/my_device.0/consumer:... - 消费者链接
  ls /sys/bus/platform/devices/my_device.0/supplier:... - 供应商链接

uevent 监控：
  udevadm monitor                 - 实时监听 uevent
  udevadm info /sys/bus/.../dev   - 查询设备 uevent 信息
```

---

*由 Claude Code 分析生成*

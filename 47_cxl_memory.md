# Linux 内核 CXL（Compute Express Link）内存子系统深度分析

> 基于内核源码：`drivers/cxl/`，分析版本对应 commit `8a30aeb0d`（master 分支）

---

## 目录

1. [CXL 协议概述](#1-cxl-协议概述)
2. [CXL 设备类型](#2-cxl-设备类型)
3. [内核驱动架构总览](#3-内核驱动架构总览)
4. [核心数据结构](#4-核心数据结构)
5. [Mailbox 命令接口](#5-mailbox-命令接口)
6. [HDM Decoder 配置](#6-hdm-decoder-配置)
7. [CXL Region 管理](#7-cxl-region-管理)
8. [CXL Switch 与多层拓扑](#8-cxl-switch-与多层拓扑)
9. [内存热插拔：DAX 与 KMEM DAX 模式](#9-内存热插拔dax-与-kmem-dax-模式)
10. [NUMA 感知：HMAT/SRAT/CDAT 集成](#10-numa-感知hmatsratcdat-集成)
11. [sysfs 接口](#11-sysfs-接口)
12. [错误处理与毒化（Poison）](#12-错误处理与毒化poison)
13. [设备枚举流程](#13-设备枚举流程)
14. [关键代码路径总结](#14-关键代码路径总结)
15. [DVSEC 与寄存器发现机制](#15-dvsec-与寄存器发现机制)
16. [DPA 资源管理与 Skip 机制](#16-dpa-资源管理与-skip-机制)
17. [CXL Features 机制（CXL 3.x）](#17-cxl-features-机制cxl-3x)
18. [CXL PMU 性能监控单元](#18-cxl-pmu-性能监控单元)
19. [CXL RAS 与 AER 错误处理](#19-cxl-ras-与-aer-错误处理)
20. [持久内存（PMem）安全机制](#20-持久内存pmem安全机制)
21. [CXL 挂起与恢复约束](#21-cxl-挂起与恢复约束)
22. [Mailbox 命令用户空间接口（UAPI）](#22-mailbox-命令用户空间接口uapi)
23. [CXL Switch 与 Fabric 管理深度分析](#23-cxl-switch-与-fabric-管理深度分析)
24. [CXL 3.0 新特性：共享内存与 P2P 访问](#24-cxl-30-新特性共享内存与-p2p-访问)
25. [内存 Scrub 与 ECS 纠错特性](#25-内存-scrub-与-ecs-纠错特性)
26. [组件寄存器映射详解](#26-组件寄存器映射详解)
27. [XOR 交织算法深度解析](#27-xor-交织算法深度解析)
28. [CXL 内存分层与 Memory Tier 集成](#28-cxl-内存分层与-memory-tier-集成)
29. [CEL（Command Effect Log）机制](#29-celcommand-effect-log机制)
30. [端到端完整内存访问路径分析](#30-端到端完整内存访问路径分析)

---

## 1. CXL 协议概述

### 1.1 协议背景

CXL（Compute Express Link）是由 Intel 主导、由 CXL Consortium 维护的开放互联标准，基于 PCIe 物理层，专为高性能计算场景中 CPU 与加速器、内存扩展设备之间的低延迟、高带宽互联而设计。CXL 协议已经历多个主要版本迭代：

| 版本 | 关键特性 |
|------|----------|
| CXL 1.0/1.1 | 基于 PCIe 4.0，定义 CXL.io / CXL.cache / CXL.mem 三子协议 |
| CXL 2.0 | 引入 CXL Switch 支持多设备拓扑，持久内存支持，HDM Decoder 能力 |
| CXL 3.0 | 基于 PCIe 6.0（PAM4 信令，68 GB/s per lane），P2P DMA，扩展内存池，Fabric 支持 |
| CXL 3.1 | 进一步细化 QoS 遥测，DVSEC 扩展 |

内核源码注释中明确引用了具体规范章节，例如：
- `drivers/cxl/cxl.h` 第 26 行：`/* CXL 2.0 8.2.4 CXL Component Register Layout and Definition */`
- `drivers/cxl/cxlmem.h` 第 139 行：`/* Per CXL 3.0 Section 8.2.8.4.5.1 */`（命令返回码表）
- `drivers/cxl/pci.c` 第 41 行：`/* CXL 2.0 - 8.2.8.4 */`（Mailbox 超时定义）

### 1.2 三种子协议

```
+------------------------------------------+
|            CXL 协议栈                    |
+------------+------------+----------------+
| CXL.io     | CXL.cache  | CXL.mem        |
+------------+------------+----------------+
| PCIe 事务  | 设备侧缓存  | 主机管理设备内存|
| 配置/枚举  | 一致性维护  | 内存访问协议   |
| MMIO/DMA   | snoop/snoop | 扩展内存池     |
+------------+------------+----------------+
|              PCIe 物理层                 |
+------------------------------------------+
```

**CXL.io**：完全兼容 PCIe 协议的子协议，用于设备枚举、配置空间访问、中断（MSI/MSI-X）、MMIO 映射。所有 CXL 设备必须支持 CXL.io。

**CXL.cache**：允许设备（加速器）缓存主机内存，维护 CPU-设备之间的缓存一致性。设备通过 Snoop 请求参与主机缓存协议，避免在 CPU 和设备间传输大量数据时产生缓存失效开销。仅 Type 1 和 Type 2 设备实现。

**CXL.mem**：允许主机访问设备侧的内存（HDM，Host-Managed Device Memory），设备内存可以作为系统地址空间的一部分被 CPU 直接访问（load/store）。Type 2 和 Type 3 设备实现此协议。

### 1.3 协议版本与设备类型关系

```
设备类型       CXL.io   CXL.cache   CXL.mem
-----------   ------   ---------   -------
Type 1          YES       YES         NO
Type 2          YES       YES         YES
Type 3          YES       NO          YES
```

### 1.4 CXL 物理层与信令

CXL 复用 PCIe 物理层，因此支持与 PCIe 相同的插槽和线缆形态。协议通过 PCIe 配置空间中的 DVSEC（Designated Vendor-Specific Extended Capability）来声明 CXL 能力，vendor ID 为 Intel（0x8086）。

不同版本对应的 PCIe 基础规范：
- CXL 1.x → PCIe 4.0（16 GT/s）
- CXL 2.0 → PCIe 5.0（32 GT/s）
- CXL 3.0 → PCIe 6.0（64 GT/s PAM4）

内核源码中 DVSEC 相关检测在 `drivers/cxl/cxlpci.h` 中定义：

```c
/* drivers/cxl/cxlpci.h */
#define PCI_DVSEC_HEADER1_LENGTH_MASK   GENMASK(31, 20)
#define CXL_DVSEC_PCIE_VENDOR_ID        0x1e98   /* CXL Consortium Vendor ID */

/* CXL DVSEC ID 编号 */
#define CXL_DVSEC_PCIE_DEVICE           0  /* CXL Device DVSEC */
#define CXL_DVSEC_NONCOHERENT_DEVICE    2  /* 非一致性设备（Type 1）*/
#define CXL_DVSEC_MLD                   9  /* Multi-Logical Device */
```

---

## 2. CXL 设备类型

### 2.1 Type 1：带缓存的加速器（无本地内存）

Type 1 设备实现 CXL.io 和 CXL.cache，但不实现 CXL.mem。典型例子为纯计算加速器（如某些 FPGA、AI 推理芯片），设备本身没有可被主机直接寻址的持久内存，但可以参与主机内存的 Snoop 机制，实现设备缓存与 CPU 缓存的一致性。

### 2.2 Type 2：带缓存的加速器（含本地内存）

Type 2 设备同时实现三个子协议，是最复杂的设备类型。设备既有本地 DRAM/HBM 可作为 HDM 被主机访问，又可以通过 CXL.cache 在其加速逻辑中缓存主机内存。典型例子为 GPU with CXL 扩展、带 HBM 的 AI 训练加速器。

内核通过 `enum cxl_devtype` 区分 Type 2 设备（`drivers/cxl/cxlmem.h` 第 376-388 行）：

```c
/* drivers/cxl/cxlmem.h: 376-388 */
enum cxl_devtype {
    CXL_DEVTYPE_DEVMEM,    /* Type-2: HDM-D 或 HDM-DB，设备厂商私有 */
    CXL_DEVTYPE_CLASSMEM,  /* Type-3: 标准类定义，含 mailbox 和 HDM-H */
};
```

### 2.3 Type 3：纯内存扩展设备

Type 3 是最常见的 CXL 内存扩展设备，仅实现 CXL.io 和 CXL.mem。设备本质上是一个插在 PCIe 插槽上的内存模块（DIMM 替代品），可以使用 DDR5 或 NAND 作为存储介质，容量远大于 CPU 直连内存。

Linux 内核的 CXL 驱动主要面向 Type 3 设备设计，`cxl_mem` 驱动的 MODULE_DESCRIPTION 明确说明：

```c
/* drivers/cxl/mem.c: 247 */
MODULE_DESCRIPTION("CXL: Memory Expansion");
MODULE_ALIAS_CXL(CXL_DEVICE_MEMORY_EXPANDER);
```

Type 3 设备支持两种内存分区模式：
- **Volatile（RAM）**：易失性内存，映射为普通 DRAM，支持作为系统 RAM 使用
- **Persistent（PMEM）**：持久内存，类似 NVDIMM，数据断电不丢失

### 2.4 设备类型识别流程

```
PCI probe
    |
    +-- pci_pcie_type(pdev) == PCI_EXP_TYPE_RC_END?
    |       YES --> RCH/RCD 模式（Restricted CXL Host-bridge）
    |       NO  --> 标准 VH 模式
    |
    +-- 读取 CXL DVSEC（DVSEC ID 0）
    |       bit[2:1] == 0b01 --> 支持 CXL.cache（HDM-D/DB，Type 2）
    |       bit[2:1] == 0b10 --> 支持 CXL.mem（HDM-H，Type 3）
    |       bit[2:1] == 0b11 --> 同时支持（Type 2）
    |
    +-- 检查 Class Code
            0x050210 --> CXL Memory Expander（Type 3）
```

---

## 3. 内核驱动架构总览

### 3.1 驱动模块层次

```
用户空间工具（ndctl / cxl-cli）
      |
      | ioctl / sysfs
      v
+----------------------------------+
|       /dev/cxl/mem0 (cdev)       |  字符设备（UAPI）
+----------------------------------+
|    cxl_mem 驱动 (drivers/cxl/mem.c)   |  设备探测入口
+----------------------------------+
|    cxl_pci 驱动 (drivers/cxl/pci.c)  |  PCI 特定功能，mailbox 实现
+----------------------------------+
|         CXL Core                  |
|  core/port.c   core/region.c      |  端口/区域管理
|  core/memdev.c core/hdm.c         |  内存设备/HDM 解码器
|  core/mbox.c   core/cdat.c        |  mailbox 命令/CDAT 解析
+----------------------------------+
|  cxl_acpi (drivers/cxl/acpi.c)   |  ACPI CEDT 表解析（CFMWS/CHBS）
+----------------------------------+
|          Linux PCI 子系统         |
|          Linux ACPI 子系统        |
+----------------------------------+
```

### 3.2 源码目录结构

```
drivers/cxl/
├── acpi.c          # ACPI CEDT 表（CFMWS、CHBS、CXIMS）解析，XOR 映射计算
├── mem.c           # cxl_mem 驱动，设备 probe，端口枚举触发
├── pci.c           # cxl_pci 驱动，mailbox 实现，寄存器映射，IRQ 配置
├── pmem.c          # 持久内存相关驱动
├── port.c          # 端口驱动（port-driver）
├── security.c      # 安全命令（sanitize、erase、passphrase）
├── cxl.h           # 核心头文件：寄存器定义、cxl_port、cxl_region 等结构
├── cxlmem.h        # cxl_memdev 及 mailbox 相关定义
├── cxlpci.h        # PCI 相关辅助定义
└── core/
    ├── memdev.c    # cxl_memdev sysfs 属性，poison 管理
    ├── port.c      # cxl_port 创建/删除，decoder 类型定义
    ├── region.c    # cxl_region 状态机，interleave 配置，HDM commit
    ├── hdm.c       # HDM Decoder 寄存器解析与管理
    ├── mbox.c      # 内核内部 mailbox 命令分发，CEL 解析
    ├── cdat.c      # CDAT（Coherent Device Attribute Table）解析
    ├── pci.c       # 端口 PCI 层辅助函数
    ├── regs.c      # 寄存器映射（DVSEC 探测、BAR 映射）
    ├── pmem.c      # nvdimm 桥接
    ├── ras.c       # RAS（Reliability/Availability/Serviceability）
    ├── ras_rch.c   # RCH 模式下的 RAS 处理
    ├── edac.c      # EDAC（Error Detection And Correction）集成
    ├── features.c  # CXL Features 机制（CXL 3.x，内存 scrub/sparing）
    ├── pmu.c       # CXL PMU（Performance Monitoring Unit）
    ├── mce.c       # MCE（Machine Check Exception）集成
    ├── atl.c       # ATL（Address Translation Layer，地址转换层）
    ├── suspend.c   # 系统挂起活跃计数
    └── trace.c     # tracepoint 定义
```

### 3.3 模块依赖关系

```
cxl_acpi ──────────────────────────────┐
                                        v
cxl_pci ──> cxl_mem ──> cxl_port ──> cxl_core
                  \
                   +──> cxl_pmem ──> libnvdimm
```

核心模块导出符号通过 `EXPORT_SYMBOL_NS_GPL(sym, "CXL")` 限制在 `CXL` 命名空间内，只有声明 `MODULE_IMPORT_NS("CXL")` 的模块才能使用。这一机制确保 CXL 驱动生态的完整性。

---

## 4. 核心数据结构

### 4.1 `struct cxl_memdev`

`cxl_memdev` 是 CXL 总线上的内存设备对象，对应 `/dev/cxl/mem0` 等字符设备节点，定义于 `drivers/cxl/cxlmem.h` 第 59-73 行：

```c
/* drivers/cxl/cxlmem.h: 59-73 */
struct cxl_memdev {
    struct device dev;              /* 内核设备对象，嵌入到 cxl_bus */
    struct cdev cdev;               /* 字符设备，对应 /dev/cxl/memX */
    struct cxl_dev_state *cxlds;    /* 设备状态（mailbox、寄存器、分区信息）*/
    struct work_struct detach_work; /* 端口丢失时的异步解绑工作 */
    struct cxl_nvdimm_bridge *cxl_nvb; /* nvdimm bridge（持久内存用）*/
    struct cxl_nvdimm *cxl_nvd;    /* nvdimm 对象（如果支持 pmem）*/
    struct cxl_port *endpoint;      /* 连接到 CXL 端口拓扑的端点 */
    const struct cxl_memdev_attach *attach; /* 创建者依赖 CXL link attach */
    int id;                         /* memdev 实例编号（mem0、mem1...）*/
    int depth;                      /* 端点端口深度 */
    u8 scrub_cycle;                 /* 当前 scrub 周期 */
    int scrub_region_id;            /* 关联 region 的 ID（如果有）*/
    struct cxl_mem_err_rec *err_rec_array; /* 错误记录数组（EDAC）*/
};
```

最大设备数通过以下宏限制（`drivers/cxl/core/memdev.c` 第 20 行）：

```c
/* drivers/cxl/core/memdev.c: 20 */
#define CXL_MEM_MAX_DEVS 65536
```

memdev 的字符设备节点路径由 `cxl_memdev_devnode()` 函数生成（`drivers/cxl/core/memdev.c` 第 33-37 行）：

```c
/* drivers/cxl/core/memdev.c: 33-37 */
static char *cxl_memdev_devnode(const struct device *dev, umode_t *mode,
                                kuid_t *uid, kgid_t *gid)
{
    return kasprintf(GFP_KERNEL, "cxl/%s", dev_name(dev));
    /* 生成路径如 /dev/cxl/mem0 */
}
```

### 4.2 `struct cxl_dev_state` 与 `struct cxl_memdev_state`

这两个结构构成设备状态的层次体系，定义于 `drivers/cxl/cxlmem.h` 第 438-455 行和第 500-516 行：

```c
/* drivers/cxl/cxlmem.h: 438-455 */
struct cxl_dev_state {
    struct device *dev;             /* 关联的 PCI 设备 */
    struct cxl_memdev *cxlmd;       /* 对应的 cxl_memdev */
    struct cxl_register_map reg_map; /* 寄存器块映射参数 */
    struct cxl_device_regs regs;    /* 设备寄存器（status/mbox/memdev）*/
    int cxl_dvsec;                  /* PCIe DVSEC 偏移 */
    bool rcd;                       /* 是否以 RCD 模式运行（CXL 3.0 §9.11.8）*/
    bool media_ready;               /* 介质是否可用 */
    struct resource dpa_res;        /* 整体 DPA 资源树 */
    struct cxl_dpa_partition part[CXL_NR_PARTITIONS_MAX]; /* DPA 分区数组 */
    unsigned int nr_partitions;     /* 分区数量 */
    u64 serial;                     /* PCIe 设备序列号 */
    enum cxl_devtype type;          /* 设备类型（Type-2 vs Type-3）*/
    struct cxl_mailbox cxl_mbox;    /* CXL mailbox 上下文 */
};

/* drivers/cxl/cxlmem.h: 500-516 */
struct cxl_memdev_state {
    struct cxl_dev_state cxlds;     /* 基类（必须第一个成员）*/
    size_t lsa_size;                /* Label Storage Area 大小 */
    char firmware_version[0x10];   /* 固件版本字符串（16 字节）*/
    u64 total_bytes;                /* 总容量（字节）*/
    u64 volatile_only_bytes;        /* 纯 volatile 容量 */
    u64 persistent_only_bytes;      /* 纯 persistent 容量 */
    u64 partition_align_bytes;      /* 分区对齐粒度 */
    u64 active_volatile_bytes;      /* 当前激活的 volatile 容量 */
    u64 active_persistent_bytes;    /* 当前激活的 persistent 容量 */
    struct cxl_event_state event;   /* 事件日志状态 */
    struct cxl_poison_state poison; /* 毒化（poison）状态 */
    struct cxl_security_state security; /* 安全状态 */
    struct cxl_fw_state fw;         /* 固件上传/激活状态 */
    struct notifier_block mce_notifier; /* MCE 通知器 */
};
```

DPA 分区使用 `CXL_NR_PARTITIONS_MAX = 2`（`drivers/cxl/cxlmem.h` 第 116 行），最多两个分区（RAM + PMEM）。

### 4.3 `struct cxl_port`

`cxl_port` 是 CXL 内存解码拓扑的核心节点，代表从根（Host Bridge）到端点（Endpoint）路径上的每一级端口（定义于 `drivers/cxl/cxl.h` 第 637-661 行）：

```c
/* drivers/cxl/cxl.h: 637-661 */
struct cxl_port {
    struct device dev;              /* 内核设备对象，在 cxl_bus 上 */
    struct device *uport_dev;       /* 实现上行端口的 PCI 或平台设备 */
    struct device *host_bridge;     /* 到平台挂接点的快捷路径 */
    int id;                         /* 端口设备名 ID */
    struct xarray dports;           /* 下行端口（cxl_dport）集合 */
    struct xarray endpoints;        /* 本端口子树中的端点集合 */
    struct xarray regions;          /* 映射到本端口的区域引用 */
    struct cxl_dport *parent_dport; /* 父端口中指向本端口的 dport */
    struct ida decoder_ida;         /* Decoder ID 分配器 */
    struct cxl_register_map reg_map; /* 组件和 RAS 寄存器映射参数 */
    struct cxl_component_regs regs; /* 已映射的组件寄存器 */
    int nr_dports;                  /* dports 数量 */
    int hdm_end;                    /* 最后分配的 HDM Decoder 实例 */
    int commit_end;                 /* 已提交的最高 Decoder（commit 排序）*/
    bool dead;                      /* 最后一个 ep 被移除，强制重建 */
    unsigned int depth;             /* 相对于根的深度（根为 0）*/
    struct cxl_cdat { void *table; size_t length; } cdat; /* 缓存的 CDAT 数据 */
    bool cdat_available;            /* sysfs 是否暴露 CDAT 属性 */
    long pci_latency;               /* 上行 PCI 延迟（皮秒）*/
    resource_size_t component_reg_phys; /* 组件寄存器物理地址 */
};
```

端口层次判断函数（`drivers/cxl/cxl.h` 第 765-768 行）：

```c
/* drivers/cxl/cxl.h: 765-768 */
static inline bool is_cxl_root(struct cxl_port *port)
{
    return port->uport_dev == port->dev.parent;
}
```

端口类型识别（`drivers/cxl/core/port.c` 第 59-81 行）：

```c
/* drivers/cxl/core/port.c: 59-81 */
static int cxl_device_id(const struct device *dev)
{
    if (dev->type == &cxl_nvdimm_bridge_type)
        return CXL_DEVICE_NVDIMM_BRIDGE;
    if (dev->type == &cxl_nvdimm_type)
        return CXL_DEVICE_NVDIMM;
    if (dev->type == CXL_PMEM_REGION_TYPE())
        return CXL_DEVICE_PMEM_REGION;
    if (dev->type == CXL_DAX_REGION_TYPE())
        return CXL_DEVICE_DAX_REGION;
    if (is_cxl_port(dev)) {
        if (is_cxl_root(to_cxl_port(dev)))
            return CXL_DEVICE_ROOT;
        return CXL_DEVICE_PORT;
    }
    if (is_cxl_memdev(dev))
        return CXL_DEVICE_MEMORY_EXPANDER;
    if (dev->type == CXL_REGION_TYPE())
        return CXL_DEVICE_REGION;
    if (dev->type == &cxl_pmu_type)
        return CXL_DEVICE_PMU;
    return 0;
}
```

### 4.4 `struct cxl_region`

`cxl_region` 代表系统物理地址空间中的一段被映射的 CXL 内存容量，是用户可见的逻辑内存区域（定义于 `drivers/cxl/cxl.h` 第 551-565 行）：

```c
/* drivers/cxl/cxl.h: 551-565 */
struct cxl_region {
    struct device dev;              /* 设备对象 */
    int id;                         /* 全局唯一 region ID */
    struct cxl_root_decoder *cxlrd; /* 所属的根解码器 */
    struct range hpa_range;         /* 区域在 HPA 中的地址范围 */
    enum cxl_partition_mode mode;   /* 工作模式：RAM 或 PMEM */
    enum cxl_decoder_type type;     /* 端点解码器目标类型 */
    struct cxl_nvdimm_bridge *cxl_nvb; /* nvdimm bridge（pmem 用）*/
    struct cxl_pmem_region *cxlr_pmem; /* pmem region（如果是持久内存）*/
    unsigned long flags;            /* 区域状态标志 */
    struct cxl_region_params params; /* 活跃配置参数 */
    struct access_coordinate coord[ACCESS_COORDINATE_MAX]; /* QoS 访问坐标 */
    struct notifier_block node_notifier;  /* NUMA 节点访问坐标通知 */
    struct notifier_block adist_notifier; /* 抽象距离计算通知 */
};
```

Region 标志位定义（`drivers/cxl/cxl.h` 第 510-533 行）：

```c
#define CXL_REGION_F_AUTO 0                   /* 自动发现（非用户创建）*/
#define CXL_REGION_F_NEEDS_RESET 1            /* 已有 decoder 被 teardown，需要重置 */
#define CXL_REGION_F_LOCK 2                   /* 被锁定的 decoder，禁止重置 */
#define CXL_REGION_F_NORMALIZED_ADDRESSING 3  /* 规范化寻址（AMD Zen5 平台）*/
```

### 4.5 Decoder 层次结构

```
cxl_decoder（基类）
├── cxl_root_decoder    ← 根解码器，静态平台定义（ACPI CFMWS）
│   └── cxl_switch_decoder（内嵌）
├── cxl_switch_decoder  ← 交换机解码器，中间路由层
└── cxl_endpoint_decoder ← 端点解码器，SPA→DPA 最终映射
```

**`struct cxl_decoder`**（基类，`drivers/cxl/cxl.h` 第 366-378 行）：

```c
/* drivers/cxl/cxl.h: 366-378 */
struct cxl_decoder {
    struct device dev;
    int id;
    struct range hpa_range;         /* 本 decoder 映射的 HPA 范围 */
    int interleave_ways;            /* 交织路数（1/2/3/4/6/8/12/16）*/
    int interleave_granularity;     /* 每个 dport 的数据步长（字节）*/
    enum cxl_decoder_type target_type; /* DEVMEM（Type2）或 HOSTONLYMEM（Type3）*/
    struct cxl_region *region;      /* 当前关联的 region */
    unsigned long flags;            /* 能力与锁定标志 */
    u32 target_map[CXL_DECODER_MAX_INTERLEAVE]; /* 硬件端口 ID 列表 */
    int (*commit)(struct cxl_decoder *cxld);    /* 提交设置到硬件 */
    void (*reset)(struct cxl_decoder *cxld);    /* 重置硬件设置 */
};
```

**`struct cxl_endpoint_decoder`**（端点解码器，`drivers/cxl/cxl.h` 第 398-405 行）：

```c
/* drivers/cxl/cxl.h: 398-405 */
struct cxl_endpoint_decoder {
    struct cxl_decoder cxld;
    struct resource *dpa_res;       /* 已申请的 DPA 资源 span */
    resource_size_t skip;           /* @dpa_res 中 @cxld.hpa_range 映射偏移 */
    enum cxl_decoder_state state;   /* 自动发现 vs 手动配置 */
    int part;                       /* 所映射的 DPA 分区索引 */
    int pos;                        /* 在 region 中的交织位置 */
};
```

**`struct cxl_root_decoder`**（根解码器，`drivers/cxl/cxl.h` 第 447-456 行）：

```c
/* drivers/cxl/cxl.h: 447-456 */
struct cxl_root_decoder {
    struct resource *res;           /* 区域分配的父资源 */
    resource_size_t cache_size;     /* 扩展线性缓存大小（若存在）*/
    atomic_t region_id;             /* 下一个 region 的 ID */
    void *platform_data;            /* 平台私有数据（如 CXIMS XOR 映射）*/
    struct mutex range_lock;        /* 地址范围自动发现同步锁 */
    int qos_class;                  /* QoS 性能类别 cookie */
    struct cxl_rd_ops ops;          /* HPA<->SPA 地址转换回调 */
    struct cxl_switch_decoder cxlsd; /* 内嵌的 switch decoder */
};
```

### 4.6 `struct cxl_dport`

下行端口，代表 CXL 拓扑中从父端口向子设备/端口延伸的链路（`drivers/cxl/cxl.h` 第 713-724 行）：

```c
/* drivers/cxl/cxl.h: 713-724 */
struct cxl_dport {
    struct device *dport_dev;       /* 实现下行链路的 PCI bridge 或固件设备 */
    struct cxl_register_map reg_map; /* 寄存器映射参数 */
    int port_id;                    /* decoder target list 中的唯一硬件 ID */
    struct cxl_rcrb_info rcrb;      /* RCRB（Root Complex Register Block）信息 */
    bool rch;                       /* 是否以 RCH（Restricted CXL Host-bridge）模式枚举 */
    struct cxl_port *port;          /* 包含此 dport 的 cxl_port */
    struct cxl_regs regs;           /* dport 解析的寄存器块 */
    struct access_coordinate coord[ACCESS_COORDINATE_MAX]; /* 带宽/延迟性能属性 */
    long link_latency;              /* 计算得到的 PCIe 下行延迟 */
    int gpf_dvsec;                  /* 缓存的 GPF 端口 DVSEC */
};
```

### 4.7 数据结构关系图

```
cxl_root_decoder
│  (CFMWS: HPA window)
│
└──> cxl_port (root, depth=0)
       │
       ├── cxl_dport ──> cxl_port (host-bridge, depth=1)
       │                    │
       │                    ├── cxl_dport ──> cxl_port (switch, depth=2)
       │                    │                    │
       │                    │                    └── cxl_dport ──> cxl_memdev
       │                    │                                          │
       │                    │                                     cxl_endpoint_decoder
       │                    │                                          │
       │                    │                                     DPA space (RAM/PMEM)
       │                    │
       │                    └── cxl_dport ──> cxl_memdev (RCH/RCD 模式)
       │
cxl_region
  ├── hpa_range (SPA 中的物理地址)
  ├── params.targets[] ──> cxl_endpoint_decoder[]
  └── coord[] (CDAT 派生的 QoS 性能数据)
```

### 4.8 `struct cxl_mailbox` 结构

`cxl_mailbox` 是 mailbox 通信的抽象接口，定义在 `include/cxl/mailbox.h` 中，包含：

```c
struct cxl_mailbox {
    struct device *host;            /* mailbox 所属设备 */
    size_t payload_size;            /* 最大 payload 大小（字节）*/
    struct mutex mbox_mutex;        /* 互斥锁，保护 mailbox 独占访问 */
    struct rcuwait mbox_wait;       /* 后台命令等待 */
    int (*mbox_send)(struct cxl_mailbox *cxl_mbox,
                     struct cxl_mbox_cmd *cmd); /* 发送函数指针 */
    DECLARE_BITMAP(enabled_cmds, CXL_MEM_COMMAND_ID_MAX);  /* CEL 允许的命令 */
    DECLARE_BITMAP(exclusive_cmds, CXL_MEM_COMMAND_ID_MAX); /* 内核独占命令 */
};
```

---

## 5. Mailbox 命令接口

### 5.1 Mailbox 寄存器布局

CXL 2.0 §8.2.8.4 规范定义的 Mailbox 寄存器布局，内核在 `drivers/cxl/cxl.h` 第 184-202 行中完整映射：

```c
/* drivers/cxl/cxl.h: 184-202 */
#define CXLDEV_MBOX_CAPS_OFFSET     0x00  /* 能力寄存器 */
#define   CXLDEV_MBOX_CAP_PAYLOAD_SIZE_MASK GENMASK(4, 0) /* payload 大小指数 */
#define   CXLDEV_MBOX_CAP_BG_CMD_IRQ   BIT(6)  /* 后台命令中断能力 */
#define CXLDEV_MBOX_CTRL_OFFSET     0x04  /* 控制寄存器 */
#define   CXLDEV_MBOX_CTRL_DOORBELL BIT(0)  /* 门铃位，触发命令执行 */
#define   CXLDEV_MBOX_CTRL_BG_CMD_IRQ BIT(2) /* 启用后台命令中断 */
#define CXLDEV_MBOX_CMD_OFFSET      0x08  /* 命令寄存器 */
#define   CXLDEV_MBOX_CMD_COMMAND_OPCODE_MASK GENMASK_ULL(15, 0)   /* 操作码 */
#define   CXLDEV_MBOX_CMD_PAYLOAD_LENGTH_MASK GENMASK_ULL(36, 16)  /* payload 长度 */
#define CXLDEV_MBOX_STATUS_OFFSET   0x10  /* 状态寄存器 */
#define   CXLDEV_MBOX_STATUS_RET_CODE_MASK GENMASK_ULL(47, 32)     /* 返回码 */
#define CXLDEV_MBOX_BG_CMD_STATUS_OFFSET 0x18 /* 后台命令状态 */
#define CXLDEV_MBOX_PAYLOAD_OFFSET  0x20  /* Payload 数据区起始 */
```

### 5.2 Mailbox 发送流程

`drivers/cxl/pci.c` 中 `__cxl_pci_mbox_send_cmd()` 函数（第 198-374 行）严格按照 CXL 2.0 §8.2.8.4 定义的 8 步流程执行，源码注释明确标注了每个步骤：

```
步骤 1: 读 MB Control Register，确认 doorbell 为空闲
步骤 2: 写 Command Register（opcode + payload length）
步骤 3: 写 Command Payload Registers（如果有输入 payload）
步骤 4: 写 MB Control Register，置 doorbell 位触发执行
步骤 5: 轮询等待 doorbell 清零（或等待 MSI-X 中断）
步骤 6: 读 MB Status Register，获取返回码
步骤 7: 读 Command Register，获取输出 payload 长度
步骤 8: 读 Command Payload Registers，获取输出数据
```

步骤 2 和 3 可以任意顺序执行，步骤 6、7、8 也可以任意顺序（但有些顺序没有意义）。

超时时间（`drivers/cxl/pci.c` 第 42-53 行）：

```c
/* drivers/cxl/pci.c: 42-53 */
#define CXL_MAILBOX_TIMEOUT_MS (2 * HZ)

static unsigned short mbox_ready_timeout = 60; /* 默认 60 秒等待 mailbox ready */
module_param(mbox_ready_timeout, ushort, 0644);
```

### 5.3 Mailbox 初始化流程

`cxl_pci_setup_mailbox()`（`drivers/cxl/pci.c` 第 389-466 行）是 mailbox 初始化的核心，完整流程如下：

```
cxl_pci_setup_mailbox()
    |
    +-- 轮询等待 CXLMDEV_MBOX_IF_READY 置位
    |   （最长等待 mbox_ready_timeout 秒，默认 60 秒）
    |
    +-- 等待任意现有 doorbell 完成
    |   （处理 kexec 等场景的残留命令）
    |
    +-- 读取 CXLDEV_MBOX_CAP_PAYLOAD_SIZE_MASK
    |   payload_size = 1 << CAP_PAYLOAD_SIZE（指数编码）
    |   限制最大不超过 SZ_1M，最小不低于 256 字节
    |
    +-- 初始化 SANITIZE 后台轮询工作（INIT_DELAYED_WORK）
    |
    +-- 检查 BG_CMD_IRQ 能力
        YES --> 申请 MSI-X 向量，调用 cxl_request_irq()
                使能 CXLDEV_MBOX_CTRL_BG_CMD_IRQ
```

### 5.4 主要 Mailbox 操作码

完整操作码定义在 `drivers/cxl/cxlmem.h` 第 526-572 行，关键命令如下：

```c
/* drivers/cxl/cxlmem.h: 526-572（部分）*/
enum cxl_opcode {
    /* 事件管理 */
    CXL_MBOX_OP_GET_EVENT_RECORD    = 0x0100,
    CXL_MBOX_OP_CLEAR_EVENT_RECORD  = 0x0101,
    CXL_MBOX_OP_GET_EVT_INT_POLICY  = 0x0102,
    CXL_MBOX_OP_SET_EVT_INT_POLICY  = 0x0103,

    /* 固件管理 */
    CXL_MBOX_OP_GET_FW_INFO         = 0x0200,
    CXL_MBOX_OP_TRANSFER_FW         = 0x0201,
    CXL_MBOX_OP_ACTIVATE_FW         = 0x0202,

    /* Features (CXL 3.x) */
    CXL_MBOX_OP_GET_SUPPORTED_FEATURES = 0x0500,
    CXL_MBOX_OP_GET_FEATURE         = 0x0501,
    CXL_MBOX_OP_SET_FEATURE         = 0x0502,

    /* 内存设备管理（opcode 高字节 0x40）*/
    CXL_MBOX_OP_IDENTIFY            = 0x4000,  /* 识别设备，获取基本信息 */
    CXL_MBOX_OP_GET_PARTITION_INFO  = 0x4100,  /* 获取分区信息 */
    CXL_MBOX_OP_SET_PARTITION_INFO  = 0x4101,  /* 设置分区（需重启生效）*/
    CXL_MBOX_OP_GET_LSA             = 0x4102,  /* 读标签存储区 */
    CXL_MBOX_OP_SET_LSA             = 0x4103,  /* 写标签存储区 */

    /* 健康状态（0x42xx）*/
    CXL_MBOX_OP_GET_HEALTH_INFO     = 0x4200,

    /* Poison/媒体错误（0x43xx）*/
    CXL_MBOX_OP_GET_POISON          = 0x4300,
    CXL_MBOX_OP_INJECT_POISON       = 0x4301,
    CXL_MBOX_OP_CLEAR_POISON        = 0x4302,
    CXL_MBOX_OP_SCAN_MEDIA          = 0x4304,

    /* 安全（0x44xx / 0x45xx）*/
    CXL_MBOX_OP_SANITIZE            = 0x4400,  /* 数据销毁（后台命令）*/
    CXL_MBOX_OP_SECURE_ERASE        = 0x4401,  /* 安全擦除 */
    CXL_MBOX_OP_GET_SECURITY_STATE  = 0x4500,
    CXL_MBOX_OP_SET_PASSPHRASE      = 0x4501,
};
```

### 5.5 `cxl_mem_get_partition_info`

获取分区信息命令（opcode 0x4100），输出 payload 结构（`drivers/cxl/cxlmem.h` 第 602-618 行 identify 与分区相关）在 `core/mbox.c` 中处理，内核从中读取：
- `total_capacity`：总容量（单位 256MB，参见 `CXL_CAPACITY_MULTIPLIER = SZ_256M`）
- `volatile_capacity`：volatile 容量
- `persistent_capacity`：persistent 容量
- `partition_align`：分区对齐粒度

`drivers/cxl/cxlmem.h` 第 205 行：
```c
#define CXL_CAPACITY_MULTIPLIER SZ_256M  /* 容量单位：256MB */
```

### 5.6 后台命令处理

Sanitize（0x4400）是唯一的特殊后台命令，无法时间片化，以异步轮询方式处理（`drivers/cxl/pci.c` 第 152-173 行）：

```c
/* drivers/cxl/pci.c: 152-173 */
static void cxl_mbox_sanitize_work(struct work_struct *work)
{
    /* 轮询间隔从 1 秒开始，每次超时增加 10 秒，最长 15 分钟 */
    if (cxl_mbox_background_complete(cxlds)) {
        /* 完成：通知 sysfs，清除 sanitize_active */
        sysfs_notify_dirent(mds->security.sanitize_node);
        mds->security.sanitize_active = false;
    } else {
        int timeout = mds->security.poll_tmo_secs + 10;
        mds->security.poll_tmo_secs = min(15 * 60, timeout);
        schedule_delayed_work(&mds->security.poll_dwork, timeout * HZ);
    }
}
```

其他后台命令（非 Sanitize）的处理方式不同——驱动以时间片方式轮询，通过 `rcuwait_wait_event_timeout()` 等待中断或超时（`drivers/cxl/pci.c` 第 320-333 行）。

### 5.7 Mailbox 中断模式

`drivers/cxl/pci.c` 第 560-580 行说明 CXL 设备必须使用 MSI 或 MSI-X，不允许使用传统 INTx 中断（CXL 3.0 §3.1.1）：

```c
/* drivers/cxl/pci.c: 560-580 */
nvecs = pci_alloc_irq_vectors(pdev, 1, CXL_PCI_DEFAULT_MAX_VECTORS,
                              PCI_IRQ_MSIX | PCI_IRQ_MSI);
```

事件中断策略通过 mailbox 命令 `CXL_MBOX_OP_SET_EVT_INT_POLICY`（0x0103）配置，四种严重等级（Info/Warning/Failure/Fatal）分别对应独立的 MSI-X 向量。

### 5.8 命令表（cxl_mem_commands）

内核在 `drivers/cxl/core/mbox.c` 第 49-71 行定义了内核支持的命令表，使用 `CXL_CMD` 宏构建：

```c
/* drivers/cxl/core/mbox.c: 49-71 */
static struct cxl_mem_command cxl_mem_commands[CXL_MEM_COMMAND_ID_MAX] = {
    CXL_CMD(IDENTIFY,             0,                    0x43, CXL_CMD_FLAG_FORCE_ENABLE),
    CXL_CMD(GET_SUPPORTED_LOGS,   0,                    CXL_VARIABLE_PAYLOAD, CXL_CMD_FLAG_FORCE_ENABLE),
    CXL_CMD(GET_FW_INFO,          0,                    0x50, 0),
    CXL_CMD(GET_PARTITION_INFO,   0,                    0x20, 0),
    CXL_CMD(GET_LSA,              0x8,                  CXL_VARIABLE_PAYLOAD, 0),
    CXL_CMD(GET_HEALTH_INFO,      0,                    0x12, 0),
    CXL_CMD(GET_LOG,              0x18,                 CXL_VARIABLE_PAYLOAD, CXL_CMD_FLAG_FORCE_ENABLE),
    CXL_CMD(SET_PARTITION_INFO,   0x0a,                 0,    0),
    CXL_CMD(SET_LSA,              CXL_VARIABLE_PAYLOAD, 0,    0),
    CXL_CMD(GET_ALERT_CONFIG,     0,                    0x10, 0),
    CXL_CMD(SET_ALERT_CONFIG,     0xc,                  0,    0),
    CXL_CMD(GET_SHUTDOWN_STATE,   0,                    0x1,  0),
    CXL_CMD(SET_SHUTDOWN_STATE,   0x1,                  0,    0),
    /* ... */
};
```

`CXL_CMD_FLAG_FORCE_ENABLE` 表示即使设备未在 CEL 中列出该命令，驱动也会强制启用（用于必须支持的基础命令）。

---

## 6. HDM Decoder 配置

### 6.1 HDM Decoder 能力结构

HDM（Host-Managed Device Memory）Decoder 是 CXL 内存寻址的核心机制，规范定义于 CXL 2.0 §8.2.5.12，内核头文件 `drivers/cxl/cxl.h` 第 46-69 行完整定义了所有寄存器偏移：

```c
/* drivers/cxl/cxl.h: 46-70 */
#define CXL_HDM_DECODER_CAP_OFFSET  0x0    /* 能力寄存器 */
#define   CXL_HDM_DECODER_COUNT_MASK GENMASK(3, 0)         /* decoder 数量 */
#define   CXL_HDM_DECODER_TARGET_COUNT_MASK GENMASK(7, 4)  /* target 数量 */
#define   CXL_HDM_DECODER_INTERLEAVE_11_8   BIT(8)  /* 支持 addr[11:8] 交织 */
#define   CXL_HDM_DECODER_INTERLEAVE_14_12  BIT(9)  /* 支持 addr[14:12] 交织 */
#define   CXL_HDM_DECODER_INTERLEAVE_3_6_12_WAY BIT(11) /* 支持 3/6/12 路 */
#define   CXL_HDM_DECODER_INTERLEAVE_16_WAY BIT(12) /* 支持 16 路 */
#define CXL_HDM_DECODER_CTRL_OFFSET 0x4    /* 全局控制寄存器 */
#define   CXL_HDM_DECODER_ENABLE BIT(1)    /* 使能所有 decoder */

/* 每个 decoder 的寄存器偏移（以 decoder 索引 i 计算，步长 0x20）*/
#define CXL_HDM_DECODER0_BASE_LOW_OFFSET(i)  (0x20 * (i) + 0x10) /* 基地址低 32 位 */
#define CXL_HDM_DECODER0_BASE_HIGH_OFFSET(i) (0x20 * (i) + 0x14) /* 基地址高 32 位 */
#define CXL_HDM_DECODER0_SIZE_LOW_OFFSET(i)  (0x20 * (i) + 0x18) /* 大小低 32 位 */
#define CXL_HDM_DECODER0_SIZE_HIGH_OFFSET(i) (0x20 * (i) + 0x1c) /* 大小高 32 位 */
#define CXL_HDM_DECODER0_CTRL_OFFSET(i)      (0x20 * (i) + 0x20) /* 控制寄存器 */
#define   CXL_HDM_DECODER0_CTRL_IG_MASK    GENMASK(3, 0)   /* Interleave Granularity */
#define   CXL_HDM_DECODER0_CTRL_IW_MASK    GENMASK(7, 4)   /* Interleave Ways */
#define   CXL_HDM_DECODER0_CTRL_LOCK       BIT(8)   /* 锁定（防止修改）*/
#define   CXL_HDM_DECODER0_CTRL_COMMIT     BIT(9)   /* 提交写操作 */
#define   CXL_HDM_DECODER0_CTRL_COMMITTED  BIT(10)  /* 提交成功（只读）*/
#define   CXL_HDM_DECODER0_CTRL_COMMIT_ERROR BIT(11) /* 提交错误 */
#define   CXL_HDM_DECODER0_CTRL_HOSTONLY   BIT(12)  /* Host-only 内存（Type3）*/
#define CXL_HDM_DECODER0_TL_LOW(i)           (0x20 * (i) + 0x24) /* target list 低 */
#define CXL_HDM_DECODER0_TL_HIGH(i)          (0x20 * (i) + 0x28) /* target list 高 */
```

### 6.2 Interleave 编码

HDM Decoder 使用编码值（EIG/EIW）而非直接值表示交织参数（`drivers/cxl/cxl.h` 第 84-133 行）：

```c
/* drivers/cxl/cxl.h: 73-74 */
#define CXL_DECODER_MIN_GRANULARITY 256    /* 最小交织粒度 256 字节 */
#define CXL_DECODER_MAX_ENCODED_IG 6       /* 最大 EIG 值为 6（对应 16KB）*/

/* EIG -> granularity: granularity = 256 << eig（256B 到 16KB）*/
static inline int eig_to_granularity(u16 eig, unsigned int *granularity)
{
    *granularity = CXL_DECODER_MIN_GRANULARITY << eig;
}

/* EIW -> ways: 0-4 对应 1/2/4/8/16 路；8-10 对应 3/6/12 路 */
static inline int eiw_to_ways(u8 eiw, unsigned int *ways)
{
    switch (eiw) {
    case 0 ... 4: *ways = 1 << eiw; break;      /* 1,2,4,8,16 路 */
    case 8 ... 10: *ways = 3 << (eiw - 8); break; /* 3,6,12 路 */
    }
}
```

EIG/EIW 编码表：

```
EIG  粒度（字节）
---  ----------
 0   256
 1   512
 2   1024
 3   2048
 4   4096
 5   8192
 6   16384

EIW  交织路数
---  ------
 0   1
 1   2
 2   4
 3   8
 4   16
 8   3
 9   6
10   12
```

### 6.3 HDM Decoder 解析（`parse_hdm_decoder_caps`）

`drivers/cxl/core/hdm.c` 第 73-90 行解析硬件能力：

```c
/* drivers/cxl/core/hdm.c: 73-90 */
static void parse_hdm_decoder_caps(struct cxl_hdm *cxlhdm)
{
    u32 hdm_cap;

    hdm_cap = readl(cxlhdm->regs.hdm_decoder + CXL_HDM_DECODER_CAP_OFFSET);
    cxlhdm->decoder_count = cxl_hdm_decoder_count(hdm_cap);
    cxlhdm->target_count =
        FIELD_GET(CXL_HDM_DECODER_TARGET_COUNT_MASK, hdm_cap);
    if (FIELD_GET(CXL_HDM_DECODER_INTERLEAVE_11_8, hdm_cap))
        cxlhdm->interleave_mask |= GENMASK(11, 8);
    if (FIELD_GET(CXL_HDM_DECODER_INTERLEAVE_14_12, hdm_cap))
        cxlhdm->interleave_mask |= GENMASK(14, 12);
    /* 基础支持：1/2/4/8 路 */
    cxlhdm->iw_cap_mask = BIT(1) | BIT(2) | BIT(4) | BIT(8);
    if (FIELD_GET(CXL_HDM_DECODER_INTERLEAVE_3_6_12_WAY, hdm_cap))
        cxlhdm->iw_cap_mask |= BIT(3) | BIT(6) | BIT(12);
    if (FIELD_GET(CXL_HDM_DECODER_INTERLEAVE_16_WAY, hdm_cap))
        cxlhdm->iw_cap_mask |= BIT(16);
}
```

decoder 数量编码（`drivers/cxl/cxl.h` 第 76-81 行）：

```c
static inline int cxl_hdm_decoder_count(u32 cap_hdr)
{
    int val = FIELD_GET(CXL_HDM_DECODER_COUNT_MASK, cap_hdr);
    return val ? val * 2 : 1; /* 0=1个，1=2个，2=4个... */
}
```

### 6.4 直通 Decoder（Passthrough Decoder）

单端口 Host Bridge 无需发布 decoder 能力，内核为其创建"直通"解码器（`drivers/cxl/core/hdm.c` 第 52-71 行）：

```c
/* drivers/cxl/core/hdm.c: 52-71 */
static int devm_cxl_add_passthrough_decoder(struct cxl_port *port)
{
    struct cxl_switch_decoder *cxlsd;
    struct cxl_hdm *cxlhdm = dev_get_drvdata(&port->dev);

    /*
     * 直通 decoder 的能力检查无意义，支持所有可能的配置
     */
    cxlhdm->interleave_mask = ~0U;
    cxlhdm->iw_cap_mask = ~0UL;

    cxlsd = cxl_switch_decoder_alloc(port, 1);
    if (IS_ERR(cxlsd))
        return PTR_ERR(cxlsd);

    return add_hdm_decoder(port, &cxlsd->cxld);
}
```

### 6.5 ACPI CFMWS 与根 Decoder

`drivers/cxl/acpi.c` 处理 ACPI CEDT（CXL Early Discovery Table）中的 CFMWS（CXL Fixed Memory Window Structures）条目，为每个 CFMWS 创建一个 `cxl_root_decoder`。CFMWS 到 decoder flags 的映射（第 141-157 行）：

```c
/* drivers/cxl/acpi.c: 141-157 */
static unsigned long cfmws_to_decoder_flags(int restrictions)
{
    unsigned long flags = CXL_DECODER_F_ENABLE;
    if (restrictions & ACPI_CEDT_CFMWS_RESTRICT_DEVMEM)
        flags |= CXL_DECODER_F_TYPE2;    /* 允许 Type 2 设备 */
    if (restrictions & ACPI_CEDT_CFMWS_RESTRICT_HOSTONLYMEM)
        flags |= CXL_DECODER_F_TYPE3;    /* 允许 Type 3 设备 */
    if (restrictions & ACPI_CEDT_CFMWS_RESTRICT_VOLATILE)
        flags |= CXL_DECODER_F_RAM;      /* 允许 volatile 内存 */
    if (restrictions & ACPI_CEDT_CFMWS_RESTRICT_PMEM)
        flags |= CXL_DECODER_F_PMEM;     /* 允许 persistent 内存 */
    if (restrictions & ACPI_CEDT_CFMWS_RESTRICT_FIXED)
        flags |= CXL_DECODER_F_LOCK;     /* 固定（锁定）配置 */
    return flags;
}
```

CFMWS 要求 256MB 对齐（第 172-178 行）：

```c
if (!IS_ALIGNED(cfmws->base_hpa, SZ_256M))   /* 基地址必须 256MB 对齐 */
if (!IS_ALIGNED(cfmws->window_size, SZ_256M)) /* 窗口大小必须 256MB 对齐 */
```

### 6.6 XOR 交织映射（CXIMS）

CXL 3.x 支持 XOR 交织算法（用于 2/4/6/8/12/16 路），通过 ACPI CXIMS 表提供 XOR map。`drivers/cxl/acpi.c` 第 25-73 行实现了 XOR 计算（`cxl_do_xormap_calc`），该算法自反（XOR 是自己的逆运算），既用于 SPA→HPA 也用于 HPA→SPA 转换。

### 6.7 DVSEC 范围寄存器仿真

当设备没有 HDM decoder 寄存器（旧式 CXL 1.1 设备）但已配置了内存范围（通过 DVSEC Range Register），驱动会检测到这种情况并进行仿真（`drivers/cxl/core/hdm.c` 第 92-134 行的 `should_emulate_decoders()`）：

```
should_emulate_decoders() 返回 true 的条件：
1. info 不为空（有 DVSEC 信息）
2. mem_enabled = true（DVSEC 中内存使能位已置位）
3. HDM decoder 寄存器存在但没有已提交的 decoder
   （否则表明有更新的 HDM 配置，不需要仿真）
```

---

## 7. CXL Region 管理

### 7.1 Region 配置状态机

`drivers/cxl/cxl.h` 第 468-474 行定义配置状态：

```c
/* drivers/cxl/cxl.h: 468-474 */
enum cxl_config_state {
    CXL_CONFIG_IDLE,              /* 空闲，所有 sysfs 属性可自由写 */
    CXL_CONFIG_INTERLEAVE_ACTIVE, /* 已设置 size，不能再改 ways/granularity */
    CXL_CONFIG_ACTIVE,            /* 所有 target 已添加，region 激活 */
    CXL_CONFIG_RESET_PENDING,     /* commit_store() 后的重置挂起 */
    CXL_CONFIG_COMMIT,            /* 软件配置已提交到硬件 */
};
```

状态转换流程：

```
IDLE
  |-- 写 interleave_granularity
  |-- 写 interleave_ways ──────────────> INTERLEAVE_ACTIVE
                                              |
                                         写 size（分配 HPA）
                                              |
                                         写 target0..targetN ──> ACTIVE
                                              |
                                         写 commit=1 ──────────> COMMIT
                                              |
                                         写 commit=0 ──> RESET_PENDING ──> ACTIVE
```

### 7.2 HPA 分配（`alloc_hpa`）

`drivers/cxl/core/region.c` 第 629-673 行的 `alloc_hpa()` 函数负责在根解码器的资源范围内为 region 分配 HPA 地址空间：

```c
/* drivers/cxl/core/region.c: 629-673 */
static int alloc_hpa(struct cxl_region *cxlr, resource_size_t size)
{
    /* ways、granularity 和 uuid（PMEM）必须先设置 */
    if (!p->interleave_ways || !p->interleave_granularity ||
        (cxlr->mode == CXL_PARTMODE_PMEM && uuid_is_null(&p->uuid)))
        return -ENXIO;

    /* 大小必须是 256MB * ways 的整数倍 */
    div64_u64_rem(size, (u64)SZ_256M * p->interleave_ways, &remainder);
    if (remainder)
        return -EINVAL;

    /* 从根解码器的资源树中分配，256MB 对齐 */
    res = alloc_free_mem_region(cxlrd->res, size, SZ_256M,
                                dev_name(&cxlr->dev));
    p->state = CXL_CONFIG_INTERLEAVE_ACTIVE;
    return 0;
}
```

### 7.3 Region 提交（Commit）

`drivers/cxl/core/region.c` 第 375-407 行 `__commit()` 函数是关键路径：

1. 调用 `cxl_region_invalidate_memregion()`：使对应地址范围的 CPU 缓存失效（调用 `cpu_cache_invalidate_memregion()`）
2. 调用 `cxl_region_decode_commit()`：自底向上（从 endpoint 到 root）遍历所有参与 decoder，依次调用各 decoder 的 `commit()` 回调，将配置写入 HDM 寄存器

```c
/* drivers/cxl/core/region.c: 311-355（cxl_region_decode_commit）*/
/* commit bottom up: 从 endpoint decoder 向上遍历到 root */
for (iter = cxled_to_port(cxled); !is_cxl_root(iter);
     iter = to_cxl_port(iter->dev.parent)) {
    cxl_rr = cxl_rr_load(iter, cxlr);
    cxld = cxl_rr->decoder;
    rc = commit_decoder(cxld);   /* 写 HDM 寄存器，置 COMMIT 位 */
}
```

提交失败时的回滚逻辑（`drivers/cxl/core/region.c` 第 334-354 行）：若某级 decoder commit 失败，则对已成功 commit 的路径自顶向下调用 `reset()` 回调，确保一致性。

### 7.4 Region Reset（`cxl_region_decode_reset`）

`drivers/cxl/core/region.c` 第 246-293 行实现 region 重置，关键点：

```
1. 调用 cxl_region_invalidate_memregion() 刷新 CPU 缓存
2. 如果 CXL_REGION_F_LOCK 标志已设置，跳过重置（固件锁定的 region）
3. 对每个 target，从 host-bridge 端口向 endpoint 遍历，依次调用 reset()
4. 最后清除 CXL_REGION_F_NEEDS_RESET 标志
```

### 7.5 Region 参数

`struct cxl_region_params`（`drivers/cxl/cxl.h` 第 489-498 行）：

```c
struct cxl_region_params {
    enum cxl_config_state state;
    uuid_t uuid;                  /* 持久 region 的唯一标识 */
    int interleave_ways;          /* 端点数量（1/2/4/6/8/12/16）*/
    int interleave_granularity;   /* 每个端点贡献的数据条带（字节）*/
    struct resource *res;         /* 分配的 iomem 容量 */
    struct cxl_endpoint_decoder *targets[CXL_DECODER_MAX_INTERLEAVE];
    int nr_targets;               /* 已配置的 target 数 */
    resource_size_t cache_size;   /* 扩展线性缓存大小（若有）*/
};
```

DPA 大小必须 256MB 对齐（`drivers/cxl/core/port.c` 第 267 行）：

```c
if (!IS_ALIGNED(size, SZ_256M))
    return -EINVAL;
```

### 7.6 Region UUID 唯一性验证

对于 pmem 类型的 region，用户必须设置 UUID，且 UUID 在整个系统中必须唯一。`drivers/cxl/core/region.c` 第 160-179 行的 `is_dup()` 函数通过 `bus_for_each_dev()` 遍历所有 CXL 设备检查重复：

```c
/* drivers/cxl/core/region.c: 160-179 */
static int is_dup(struct device *match, void *data)
{
    /* 遍历所有 cxl_region，检查 UUID 是否已存在 */
    if (uuid_equal(&p->uuid, uuid)) {
        dev_dbg(match, "already has uuid: %pUb\n", uuid);
        return -EBUSY;
    }
    return 0;
}
```

### 7.7 Region 与 rwsem 保护

所有 region 配置操作受两把读写信号量保护（`drivers/cxl/core/hdm.c` 第 19-22 行）：

```c
struct cxl_rwsem cxl_rwsem = {
    .region = __RWSEM_INITIALIZER(cxl_rwsem.region), /* region 配置锁 */
    .dpa    = __RWSEM_INITIALIZER(cxl_rwsem.dpa),    /* DPA 资源锁 */
};
```

---

## 8. CXL Switch 与多层拓扑

### 8.1 拓扑层次

CXL 支持多级 Switch 拓扑，最终形成一棵以 Host Bridge 为根的解码树：

```
CPU/Host Bridge（CEDT CHBS）
    |
    +-- CXL Root Port（PCIe Root Complex 的一部分）
            |
            +-- CXL Switch（可多级）
            |       |
            |       +-- CXL Switch（第二层）
            |               |
            |               +-- CXL Type-3 Device（mem0）
            |               +-- CXL Type-3 Device（mem1）
            |
            +-- CXL Type-3 Device（mem2, RCH 模式）
```

每一个 Switch 在内核中对应一个 `cxl_port`，拥有：
- 若干 `cxl_dport`（指向下级端口或设备）
- 一组 `cxl_switch_decoder`（HDM 解码器，负责将 HPA 范围路由到子端口）

### 8.2 RCH 与 VH 两种工作模式

CXL 2.0 定义了两种拓扑模式：

**VH（Virtual Hierarchy）模式**：标准 CXL Switch 拓扑，每个 Switch 都有独立的 CXL 组件寄存器，支持完整的 HDM decoder 配置。Switch 以标准 PCI Bridge 形式出现。

**RCH（Restricted CXL Host-bridge）模式**：简化模式，用于不支持 VH 的平台。CXL 设备以 RCIEP（Root Complex Integrated Endpoint）形式挂载在 Root Complex 上，没有中间 Switch。内核通过 `is_cxl_restricted()` 检测（`drivers/cxl/pci.c` 第 472-475 行）：

```c
/* drivers/cxl/pci.c: 472-475 */
static bool is_cxl_restricted(struct pci_dev *pdev)
{
    return pci_pcie_type(pdev) == PCI_EXP_TYPE_RC_END;
}
```

### 8.3 端口深度追踪

`cxl_port.depth` 字段记录端口在拓扑中的深度（根为 0），用于 decoder commit 排序：

```
depth=0: Root（CFMWS 根解码器）
depth=1: Host Bridge 端口
depth=2: CXL Switch（第一级）
depth=3: CXL Switch（第二级）
depth=N: Endpoint（memdev）
```

`cxl_num_decoders_committed()` 函数（`drivers/cxl/core/port.c` 第 45-50 行）返回已提交的 decoder 数量，用于决定 commit 顺序：

```c
/* drivers/cxl/core/port.c: 45-50 */
int cxl_num_decoders_committed(struct cxl_port *port)
{
    lockdep_assert_held(&cxl_rwsem.region);
    return port->commit_end + 1;
}
```

### 8.4 Decoder 排序约束

HDM Decoder 必须按连续顺序提交（不能跳跃），由 `port->hdm_end` 和 `port->commit_end` 两个游标维护。这一约束来自规范：HDM Decoder 编号较小的必须先提交。

### 8.5 CXL Switch 的组件寄存器映射

对于标准 CXL Switch，内核通过以下流程映射其组件寄存器：

```
1. 遍历 PCI bridge 的 DVSEC 扩展能力（DVSEC ID 8 = Component Register Locator）
2. 从 DVSEC 的 Register Offset Low/High 字段获取 BAR 编号和偏移
3. 调用 cxl_map_component_regs() 映射 CXL.cache/CXL.mem 组件寄存器块
4. 在组件寄存器块的 0x1000 偏移处查找 HDM Decoder 能力
```

`drivers/cxl/core/regs.c` 第 38-100 行的 `cxl_probe_component_regs()` 函数实现了这一探测逻辑，它遍历 CXL Component Register Capability Array，识别 HDM Decoder（ID=2）和 RAS（ID=3）两种能力块。

---

## 9. 内存热插拔：DAX 与 KMEM DAX 模式

### 9.1 两种内存使用模式

CXL 内存可以以两种模式对操作系统可见：

**DAX（Direct Access）模式**：
- Region 通过 `/dev/dax0.0` 等字符设备暴露
- 用于 `mmap(MAP_SYNC)` 直接访问（适合 pmem 持久内存）
- 对应 `struct cxl_dax_region`（`drivers/cxl/cxl.h` 第 606-610 行）

**KMEM DAX 模式（System RAM 模式）**：
- 通过 `dax_kmem` 驱动将 DAX 设备转换为系统内存
- 使用 `memory_hotadd_request_notify()` 将内存热插拔到内核内存管理器
- 分配为独立的 NUMA 节点（慢速内存节点）
- 用户可通过 `online_movable` / `online_kernel` 策略控制

```
CXL Type-3 Device（mem0）
        |
        | HDM Decoder 配置
        v
   cxl_region（region0）
        |
        +-- pmem 模式 ──> cxl_pmem_region ──> nvdimm ──> /dev/pmem0 或 /dev/dax0.0
        |
        +-- ram 模式 ──> cxl_dax_region ──> dax_kmem ──> System RAM（NUMA node N）
```

### 9.2 内存热插拔与 memory_tier

在 `ram` 模式下，CXL 内存通过 `dax_kmem` 驱动调用内核内存热插拔接口：

```
dax_kmem_probe()
    |
    +-- devm_memremap_pages() 建立 struct page 映射
    |
    +-- add_memory_driver_managed() 向内核注册内存段
    |
    +-- memory_group_mark_online() 将内存标记为在线
    |
    +-- numa_add_memblk() 将内存块绑定到 NUMA 节点
```

CXL 内存的 NUMA 节点 ID 来自 ACPI SRAT（System Resource Affinity Table）或 HMAT，由 `acpi_map_pxm_to_node()` 转换。

### 9.3 持久内存（PMEM）与 NVDIMM 桥接

`drivers/cxl/mem.c` 第 117-124 行：当设备有 pmem 容量时，通过 `devm_cxl_add_nvdimm()` 创建 nvdimm 桥接对象：

```c
/* drivers/cxl/mem.c: 117-124 */
if (cxl_pmem_size(cxlds) && IS_ENABLED(CONFIG_CXL_PMEM)) {
    rc = devm_cxl_add_nvdimm(dev, parent_port, cxlmd);
    if (rc) {
        if (rc == -ENODEV)
            dev_info(dev, "PMEM disabled by platform\n");
        return rc;
    }
}
```

`cxl_nvdimm_bridge` 桥接结构（`drivers/cxl/cxl.h` 第 567-573 行）：

```c
struct cxl_nvdimm_bridge {
    int id;
    struct device dev;
    struct cxl_port *port;
    struct nvdimm_bus *nvdimm_bus;
    struct nvdimm_bus_descriptor nd_desc;
};
```

NVDIMM 的 `id` 属性来自设备序列号（`drivers/cxl/pmem.c` 第 49-56 行）：

```c
/* drivers/cxl/pmem.c: 49-56 */
static ssize_t id_show(struct device *dev, struct device_attribute *attr, char *buf)
{
    struct cxl_nvdimm *cxl_nvd = nvdimm_provider_data(nvdimm);
    struct cxl_dev_state *cxlds = cxl_nvd->cxlmd->cxlds;

    return sysfs_emit(buf, "%lld\n", cxlds->serial);
}
```

### 9.4 挂起（Suspend）限制

内核明确禁止 CXL 内存设备在热插拔到系统 RAM 后的挂起操作（`drivers/cxl/mem.c` 第 153-167 行的注释说明了原因）：

- 无法确定 CXL 设备是否在挂起期间保留内容
- CXL 内存可能包含 suspend 镜像本身（循环依赖）
- PCI 恢复与状态恢复之间存在顺序依赖

```c
/* drivers/cxl/mem.c: 166-167 */
cxl_mem_active_inc();
return devm_add_action_or_reset(dev, enable_suspend, NULL);
```

`cxl_mem_active` 是 `drivers/cxl/core/suspend.c` 中的全局原子计数器：

```c
/* drivers/cxl/core/suspend.c: 7-24 */
static atomic_t mem_active;

bool cxl_mem_active(void)
{
    return atomic_read(&mem_active) != 0;
}

void cxl_mem_active_inc(void) { atomic_inc(&mem_active); }
void cxl_mem_active_dec(void) { atomic_dec(&mem_active); }
```

系统挂起路径通过 `cxl_mem_active()` 检查，若返回 true 则阻止挂起操作进行。

---

## 10. NUMA 感知：HMAT/SRAT/CDAT 集成

### 10.1 CDAT（Coherent Device Attribute Table）

CDAT 是 CXL 设备提供的固件表，描述设备内存的访问特性（延迟和带宽），类似于 ACPI HMAT（Heterogeneous Memory Attribute Table）。Linux 内核通过 `drivers/cxl/core/cdat.c` 解析 CDAT。

**DSMAS**（Device Scoped Memory Affinity Structure）：描述设备 DPA 范围与内存特性句柄的映射（`drivers/cxl/core/cdat.c` 第 13-20 行）：

```c
/* drivers/cxl/core/cdat.c: 13-20 */
struct dsmas_entry {
    struct range dpa_range;         /* DPA 地址范围 */
    u8 handle;                      /* DSMAD handle */
    struct access_coordinate coord[ACCESS_COORDINATE_MAX]; /* 归一化访问坐标 */
    struct access_coordinate cdat_coord[ACCESS_COORDINATE_MAX]; /* 原始 CDAT 坐标 */
    int entries;
    int qos_class;                  /* QoS 性能类别 */
};
```

**DSLBIS**（Device Scoped Latency and Bandwidth Information Structure）：提供延迟和带宽数值，格式与 HMAT SLLBIS 相同（`drivers/cxl/core/cdat.c` 第 124-150 行的 `cdat_dslbis_handler()` 处理单位转换）：

```c
/* drivers/cxl/core/cdat.c: 22-50 */
static u32 cdat_normalize(u16 entry, u64 base, u8 type)
{
    /* 延迟单位：皮秒 -> 纳秒（除以 1000，向上取整）*/
    switch (type) {
    case ACPI_HMAT_ACCESS_LATENCY:
    case ACPI_HMAT_READ_LATENCY:
    case ACPI_HMAT_WRITE_LATENCY:
        value = DIV_ROUND_UP(value, 1000);  /* ps -> ns */
        break;
    /* 带宽：直接 MB/s，无需转换 */
    }
}
```

### 10.2 访问坐标（Access Coordinate）

`struct access_coordinate` 包含四个维度（`drivers/cxl/core/cdat.c` 第 90-115 行）：

```c
/* read_latency, write_latency（单位：皮秒转纳秒）*/
/* read_bandwidth, write_bandwidth（单位：MB/s）*/
```

`cxl_access_coordinate_set()` 函数（`drivers/cxl/core/cdat.c` 第 117-122 行）同时填充两个访问层次的坐标：

```c
static void cxl_access_coordinate_set(struct access_coordinate *coord,
                                      int access, unsigned int val)
{
    for (int i = 0; i < ACCESS_COORDINATE_MAX; i++)
        __cxl_access_coordinate_set(&coord[i], access, val);
}
```

访问坐标在两个层次存储：
- `ACCESS_COORDINATE_LOCAL`（0）：本地访问（不跨 NUMA）
- `ACCESS_COORDINATE_CPU`（1）：CPU 访问（跨 NUMA 路径）

### 10.3 Region 性能属性

`struct cxl_region` 中的 `coord[]` 数组由 CDAT 数据填充，并通过 sysfs 暴露（`drivers/cxl/core/region.c` 第 43-145 行）：

```c
ACCESS_ATTR_RO(0, read_bandwidth);
ACCESS_ATTR_RO(0, read_latency);
ACCESS_ATTR_RO(0, write_bandwidth);
ACCESS_ATTR_RO(0, write_latency);
```

对应 sysfs 路径：
```
/sys/bus/cxl/devices/region0/access0/read_bandwidth
/sys/bus/cxl/devices/region0/access0/read_latency
/sys/bus/cxl/devices/region0/access1/write_bandwidth
```

### 10.4 NUMA 节点通知

`cxl_region` 结构包含两个通知块（`drivers/cxl/cxl.h` 第 563-564 行）：

```c
struct notifier_block node_notifier;  /* 节点访问坐标更新通知 */
struct notifier_block adist_notifier; /* 抽象距离计算通知 */
```

通过 `nodemask_region_seen`（`drivers/cxl/core/region.c` 第 39 行），内核追踪哪些 NUMA 节点的 `access_coordinates` 已被 CXL 内存热插拔通知器更新。

### 10.5 QoS 类别匹配

`cxl_root_decoder.qos_class` 是一个平台特定的 cookie，用于将 CXL Window 与 ACPI HMAT 中的 QoS 性能级别相匹配，确保内存调度器能正确识别不同 CXL 设备的性能等级。此机制通过 `cxl_root_ops.qos_class` 回调实现（`drivers/cxl/cxl.h` 第 665-670 行）：

```c
struct cxl_root_ops {
    int (*qos_class)(struct cxl_root *cxl_root,
                     struct access_coordinate *coord, int entries,
                     int *qos_class);
    int (*translation_setup_root)(struct cxl_root *cxl_root, void *data);
};
```

ACPI 平台通过 `_OSC`（Operating System Capabilities）和 CEDT CHBS 来提供 QoS 类别信息，而 GUID `F365F9A6-A7DE-4071-A66A-B40C0B4F8E52` 用于标识 QoS 类别查询（`drivers/cxl/acpi.c` 第 14-16 行）。

---

## 11. sysfs 接口

### 11.1 CXL 总线层次结构

```
/sys/bus/cxl/
├── devices/
│   ├── mem0/                          # cxl_memdev（Type-3 设备）
│   │   ├── firmware_version           # 固件版本（来自 mailbox IDENTIFY）
│   │   ├── payload_max                # mailbox payload 最大字节数
│   │   ├── label_storage_size         # LSA 大小
│   │   ├── serial                     # PCIe 设备序列号
│   │   ├── numa_node                  # NUMA 节点 ID
│   │   ├── ram/size                   # volatile 容量（字节，十六进制）
│   │   ├── pmem/size                  # persistent 容量
│   │   └── security/
│   │       ├── state                  # 安全状态（disabled/unlocked/locked/frozen）
│   │       ├── sanitize               # 写 1 触发 sanitize（后台命令）
│   │       └── erase                  # 写 1 触发 secure erase
│   │
│   ├── port0/                         # Host Bridge 端口
│   │   ├── decoders_committed         # 已提交的 decoder 数量
│   │   ├── uport -> <pci_device>      # 符号链接到 PCI 设备
│   │   └── decoder0.0/               # 根解码器
│   │       ├── start                  # HPA 起始地址
│   │       ├── size                   # 范围大小
│   │       ├── interleave_ways        # 交织路数
│   │       ├── interleave_granularity # 交织粒度
│   │       ├── locked                 # 是否被锁定
│   │       ├── cap_pmem               # 支持 pmem
│   │       ├── cap_ram                # 支持 ram
│   │       ├── cap_type2              # 支持 Type-2 设备
│   │       ├── cap_type3              # 支持 Type-3 设备
│   │       ├── target_list            # 目标端口 ID 列表
│   │       ├── qos_class              # QoS 性能类别
│   │       ├── create_pmem_region     # 写名字创建 pmem region
│   │       └── create_ram_region      # 写名字创建 ram region
│   │
│   └── region0/                       # cxl_region
│       ├── uuid                       # 持久 region UUID
│       ├── commit                     # 读：提交状态；写 1 提交，写 0 重置
│       ├── interleave_ways
│       ├── interleave_granularity
│       ├── resource                   # HPA 起始地址（十六进制）
│       ├── size                       # region 大小
│       ├── mode                       # ram 或 pmem
│       ├── target0 .. targetN         # 端点 decoder 目标
│       ├── access0/                   # 本地访问性能
│       │   ├── read_bandwidth         # MB/s
│       │   ├── write_bandwidth
│       │   ├── read_latency           # ns
│       │   └── write_latency
│       └── access1/                   # CPU 访问性能（跨 NUMA）
│           ├── read_bandwidth
│           └── write_bandwidth
│
└── drivers/
    ├── cxl_mem                        # mem 驱动
    ├── cxl_port                       # port 驱动
    └── cxl_region                     # region 驱动
```

### 11.2 端点 Decoder sysfs 属性

端点 decoder（`drivers/cxl/core/port.c` 第 402-409 行）：

```c
static struct attribute *cxl_decoder_endpoint_attrs[] = {
    &dev_attr_target_type.attr,     /* "accelerator"（Type2）或 "expander"（Type3）*/
    &dev_attr_mode.attr,            /* "pmem"、"ram" 或 "none" */
    &dev_attr_dpa_size.attr,        /* 分配的 DPA 大小（可写）*/
    &dev_attr_dpa_resource.attr,    /* DPA 起始地址 */
    SET_CXL_REGION_ATTR(region)     /* 关联的 region */
};
```

`mode` 属性（`drivers/cxl/core/port.c` 第 214-233 行）可通过写入 `pmem` 或 `ram` 切换分区模式：

```c
if (sysfs_streq(buf, "pmem"))
    mode = CXL_PARTMODE_PMEM;
else if (sysfs_streq(buf, "ram"))
    mode = CXL_PARTMODE_RAM;
```

### 11.3 debugfs 接口

`drivers/cxl/mem.c` 第 92-100 行在 `/sys/kernel/debug/cxl/mem0/` 创建调试接口：

```
/sys/kernel/debug/cxl/
└── mem0/
    ├── dpamem            # 显示 DPA 资源树（seq_file）
    ├── inject_poison     # 写 DPA 地址注入 poison（仅 DEBUG 构建）
    └── clear_poison      # 写 DPA 地址清除 poison
```

---

## 12. 错误处理与毒化（Poison）

### 12.1 Poison 状态管理

`struct cxl_poison_state`（`drivers/cxl/cxlmem.h` 第 272-277 行）：

```c
struct cxl_poison_state {
    u32 max_errors;                  /* 设备缓存的最大错误记录数 */
    DECLARE_BITMAP(enabled_cmds, CXL_POISON_ENABLED_MAX); /* 已启用命令位图 */
    struct cxl_mbox_poison_out *list_out; /* poison list payload 缓冲 */
    struct mutex mutex;              /* 保护 poison list 读取 */
};
```

支持的 Poison 命令（`enum poison_cmd_enabled_bits`，`drivers/cxl/cxlmem.h` 第 236-244 行）：

```c
enum poison_cmd_enabled_bits {
    CXL_POISON_ENABLED_LIST,        /* GET_POISON（0x4300）*/
    CXL_POISON_ENABLED_INJECT,      /* INJECT_POISON（0x4301）*/
    CXL_POISON_ENABLED_CLEAR,       /* CLEAR_POISON（0x4302）*/
    CXL_POISON_ENABLED_SCAN_CAPS,   /* GET_SCAN_MEDIA_CAPS（0x4303）*/
    CXL_POISON_ENABLED_SCAN_MEDIA,  /* SCAN_MEDIA（0x4304）*/
    CXL_POISON_ENABLED_SCAN_RESULTS, /* GET_SCAN_MEDIA（0x4305）*/
};
```

### 12.2 Poison 获取策略

`drivers/cxl/core/memdev.c` 第 210-231 行 `cxl_get_poison_by_memdev()`：

- 对每个 DPA 分区分别发送 GET_POISON 请求
- CXL 3.0 §8.2.9.8.4.1 要求 PMEM 和 RAM 的 poison 请求分开处理
- Volatile 分区返回 `-EFAULT`（Invalid Physical Address）时为正常情况（设备支持可选）

```c
/* drivers/cxl/core/memdev.c: 216-231 */
for (int i = 0; i < cxlds->nr_partitions; i++) {
    const struct resource *res = &cxlds->part[i].res;
    offset = res->start;
    length = resource_size(res);
    rc = cxl_mem_get_poison(cxlmd, offset, length, NULL);
    /* volatile 分区 EFAULT 不是错误 */
    if (rc == -EFAULT && cxlds->part[i].mode == CXL_PARTMODE_RAM)
        rc = 0;
}
```

### 12.3 DPA 验证约束

Poison 操作的 DPA 地址必须满足（`drivers/cxl/core/memdev.c` 第 262-284 行）：
- 在设备的 `dpa_res` 资源范围内
- 64 字节对齐（`!IS_ALIGNED(dpa, 64)`）

### 12.4 事件日志与 MCE 集成

CXL 设备通过四种事件日志报告错误（`drivers/cxl/cxlmem.h` 第 168-177 行）：

```c
#define CXLDEV_EVENT_STATUS_INFO   BIT(0)  /* 信息级别 */
#define CXLDEV_EVENT_STATUS_WARN   BIT(1)  /* 警告级别 */
#define CXLDEV_EVENT_STATUS_FAIL   BIT(2)  /* 失败级别 */
#define CXLDEV_EVENT_STATUS_FATAL  BIT(3)  /* 致命级别 */
```

驱动通过 `cxl_mem_get_event_records()` 读取事件记录，并通过 `mce_notifier` 与内核 MCE（Machine Check Exception）框架集成，实现 CXL 内存错误与系统 RAS 基础设施的联动。

### 12.5 EDAC 集成

`drivers/cxl/core/edac.c` 实现了 CXL 内存设备的 EDAC（Error Detection and Correction）注册，通过 `devm_cxl_memdev_edac_register()` 在设备 probe 时注册（`drivers/cxl/mem.c` 第 149-151 行）：

```c
rc = devm_cxl_memdev_edac_register(cxlmd);
if (rc)
    dev_dbg(dev, "CXL memdev EDAC registration failed rc=%d\n", rc);
```

---

## 13. 设备枚举流程

### 13.1 完整 probe 流程

```
pci_driver.probe（cxl_pci.c）
    |
    ├── cxl_find_regblock()        # 找到寄存器块（通过 DVSEC）
    ├── cxl_map_device_regs()      # 映射 status/mbox/memdev 寄存器
    ├── cxl_pci_setup_regs()       # 映射组件寄存器（HDM/RAS）
    ├── cxl_pci_setup_mailbox()    # 初始化 mailbox，配置中断
    ├── cxl_mem_identify()         # 发送 IDENTIFY 命令（0x4000）
    ├── cxl_mem_get_partition_info() # 发送 GET_PARTITION_INFO（0x4100）
    ├── cxl_mem_create_range_info() # 设置 DPA 分区资源树
    └── devm_cxl_add_memdev()      # 注册 cxl_memdev，触发 cxl_mem probe

cxl_mem.probe（mem.c）
    |
    ├── devm_cxl_enumerate_ports() # 向上遍历 PCI 拓扑，发现/创建 cxl_port
    ├── cxl_mem_find_port()        # 找到父端口和 dport
    ├── devm_cxl_add_nvdimm()      # （如有 pmem）创建 nvdimm 桥接
    ├── devm_cxl_add_endpoint()    # 将 memdev 注册为端点端口
    └── cxl_mem_active_inc()       # 递增活跃计数（阻止 suspend）
```

### 13.2 端口枚举（`devm_cxl_enumerate_ports`）

端口枚举从 memdev 的 PCI 父设备开始，沿 PCI 总线向上遍历，为每个 CXL 感知的 PCI 桥/Root Port 创建 `cxl_port`：

1. 检查 PCI 设备是否有 CXL DVSEC（Designated Vendor-Specific Extended Capability）
2. 如有，调用 `devm_cxl_add_port()` 创建端口对象
3. 为端口映射 HDM Decoder 组件寄存器
4. 创建 `cxl_switch_decoder` 对象

### 13.3 自动区域发现

内核支持在已有固件配置（如 BIOS 预配置的 HDM Decoder）的情况下自动发现现有 region，而无需用户空间配置。通过检查已 committed 的 decoder（`CXL_DECODER_STATE_AUTO`）并反向重建 region 参数实现。

---

## 14. 关键代码路径总结

### 14.1 文件索引

| 功能 | 文件 | 关键行号 |
|------|------|---------|
| cxl_memdev 结构定义 | `drivers/cxl/cxlmem.h` | 59-73 |
| cxl_dev_state 结构 | `drivers/cxl/cxlmem.h` | 438-455 |
| cxl_memdev_state 结构 | `drivers/cxl/cxlmem.h` | 500-516 |
| cxl_port 结构 | `drivers/cxl/cxl.h` | 637-661 |
| cxl_region 结构 | `drivers/cxl/cxl.h` | 551-565 |
| cxl_decoder 基类 | `drivers/cxl/cxl.h` | 366-378 |
| cxl_endpoint_decoder | `drivers/cxl/cxl.h` | 398-405 |
| cxl_root_decoder | `drivers/cxl/cxl.h` | 447-456 |
| cxl_dport 结构 | `drivers/cxl/cxl.h` | 713-724 |
| HDM 寄存器宏定义 | `drivers/cxl/cxl.h` | 46-70 |
| Mailbox 寄存器宏 | `drivers/cxl/cxl.h` | 184-202 |
| Mailbox 操作码枚举 | `drivers/cxl/cxlmem.h` | 526-572 |
| Mailbox 发送流程 | `drivers/cxl/pci.c` | 198-374 |
| Mailbox 初始化 | `drivers/cxl/pci.c` | 389-466 |
| HDM 能力解析 | `drivers/cxl/core/hdm.c` | 73-90 |
| Region 提交 | `drivers/cxl/core/region.c` | 311-355 |
| Region 状态机 | `drivers/cxl/cxl.h` | 468-474 |
| CFMWS 解析 | `drivers/cxl/acpi.c` | 141-200 |
| XOR 交织计算 | `drivers/cxl/acpi.c` | 25-73 |
| CDAT DSMAS 解析 | `drivers/cxl/core/cdat.c` | 52-88 |
| CDAT DSLBIS 解析 | `drivers/cxl/core/cdat.c` | 124-150 |
| cxl_mem probe | `drivers/cxl/mem.c` | 68-168 |
| Poison 获取 | `drivers/cxl/core/memdev.c` | 210-231 |

### 14.2 关键设计原则

**层次化抽象**：`cxl_dev_state` 作为 Type-2 和 Type-3 设备的公共基类，`cxl_memdev_state` 通过 `container_of` 模式扩展，实现 C 语言面向对象继承。

**devm 生命周期管理**：几乎所有资源（端口、region、decoder、IRQ）均使用 `devm_*` 系列函数分配，与设备生命周期绑定，避免手动释放错误。

**rwsem 保护粒度**：`cxl_rwsem.region` 和 `cxl_rwsem.dpa` 分别保护 region 配置和 DPA 资源分配，细粒度锁设计避免不必要的串行化。

**自底向上提交**：HDM Decoder 必须从 endpoint 向 root 方向逐级提交（bottom-up commit），确保数据路径在激活时已完整配置。

**媒体延迟阻塞**：`cxl_mem_probe()` 在 `media_ready` 为 false 时返回 `-EBUSY`，避免在设备初始化完成前访问。

---

## 15. DVSEC 与寄存器发现机制

### 15.1 DVSEC 概述

DVSEC（Designated Vendor-Specific Extended Capability）是 PCIe 配置空间的扩展能力结构，用于声明设备的 CXL 特定能力。CXL 规范定义了多个 DVSEC ID：

```
DVSEC ID  含义
--------  ----
0x0000    CXL Device DVSEC（PCIe Device、CXL 1.1/2.0 设备能力）
0x0002    Non-CXL Function Map DVSEC
0x0003    CXL GPF（Global Persistent Flush）Port DVSEC
0x0004    CXL GPF Device DVSEC
0x0007    PCIe DVSEC for Flex Bus Port
0x0008    Register Locator DVSEC（寄存器块定位器）
0x0009    MLD（Multi-Logical Device）DVSEC
0x000A    CXL PCIe Link Control DVSEC（CXL 3.0）
```

内核在 `drivers/cxl/cxlpci.h` 中定义了关键 DVSEC 偏移：

```c
/* DVSEC 0x0008: Register Locator */
#define CXL_DVSEC_REG_LOCATOR_OFFSET    0xC
#define   CXL_DVSEC_REG_LOCATOR_BLOCK1_OFFSET 0x0C
#define CXL_DVSEC_REG_LOCATOR_RBI_MASK  GENMASK(7, 0)  /* 寄存器块标识符 */
#define CXL_DVSEC_REG_LOCATOR_BIR_MASK  GENMASK(2, 0)  /* BAR 索引 */
```

### 15.2 寄存器块标识符（RBI）

Register Block Identifier（RBI）指定寄存器块的类型：

```
RBI=0: 空（未使用）
RBI=1: Component Registers（HDM Decoder、RAS）
RBI=2: BAR 虚拟 CXL 2.0 设备寄存器
RBI=3: CXL 2.0 设备寄存器（Status、Mailbox、MemDev）
RBI=4-7: 保留
```

`drivers/cxl/core/regs.c` 中的 `cxl_probe_device_regs()` 函数扫描 Register Locator DVSEC，定位各类寄存器块：

```c
/* drivers/cxl/core/regs.c: 200-240 */
void cxl_probe_device_regs(struct device *dev, void __iomem *base,
                            struct cxl_device_reg_map *map)
{
    for (int offset = 0; offset < 0x100; offset += 8) {
        u32 regloc_lo = readl(base + offset);
        u32 regloc_hi = readl(base + offset + 4);
        u16 rbi = FIELD_GET(CXL_DVSEC_REG_LOCATOR_RBI_MASK, regloc_lo);
        u8 bir = FIELD_GET(CXL_DVSEC_REG_LOCATOR_BIR_MASK, regloc_lo);
        /* 根据 RBI 值映射对应寄存器块 */
    }
}
```

### 15.3 组件寄存器探测流程

```
cxl_probe_component_regs()（drivers/cxl/core/regs.c: 38）
    |
    +-- base += CXL_CM_OFFSET (0x1000)
    |   （CXL.cache 和 CXL.mem 寄存器位于 Component Register Block 偏移 0x1000 处）
    |
    +-- 读取 Component Capability Array Header（offset 0x0）
    |   验证 Cap ID == CM_CAP_HDR_CAP_ID
    |
    +-- 遍历能力列表（最多 cap_count 个条目）
        |
        +-- hdr = readl(base + cap * 4)
        |   cap_id = hdr[15:0]
        |   offset = hdr[31:16]（指向实际寄存器块）
        |
        +-- cap_id == CXL_CM_CAP_CAP_ID_HDM(2)?
        |   是 --> 计算长度：0x20 * decoder_cnt + 0x10
        |          填充 map->hdm_decoder
        |
        +-- cap_id == CXL_CM_CAP_CAP_ID_RAS(3)?
            是 --> 长度 = CXL_RAS_CAPABILITY_LENGTH
                   填充 map->ras
```

### 15.4 BAR 映射

最终 `cxl_map_component_regs()` 使用 `devm_ioremap()` 将物理地址映射到内核虚拟地址，映射信息保存在 `struct cxl_component_regs` 中：

```c
struct cxl_component_regs {
    void __iomem *hdm_decoder;  /* HDM Decoder 寄存器虚拟地址 */
    void __iomem *ras;          /* RAS 寄存器虚拟地址 */
};
```

---

## 16. DPA 资源管理与 Skip 机制

### 16.1 DPA 资源树

每个 CXL 设备的 DPA 空间通过 Linux 内核的 `struct resource` 树进行管理，顶层资源为 `cxl_dev_state.dpa_res`，下面挂载各分区资源：

```
dpa_res（整体设备 DPA 空间，如 0x0 - 0x7ffffffff）
    |
    +-- part[0].res（RAM 分区，如 0x0 - 0x3ffffffff）
    |       |
    |       +-- 端点 decoder 0 分配的 DPA 范围
    |       +-- 端点 decoder 1 分配的 DPA 范围
    |
    +-- part[1].res（PMEM 分区，如 0x400000000 - 0x7ffffffff）
            |
            +-- 端点 decoder 0 分配的 DPA 范围
```

### 16.2 Skip 机制

当 DPA 分配出现不连续（例如先分配了 PMEM 再想分配 RAM）时，会产生"跳过"（skip）空间。`drivers/cxl/core/hdm.c` 第 295-344 行的 `request_skip()` 详细注释了这一机制：

```
/* 来自 CXL 3.1 §8.2.4.19.13 "Decoder Protection" 的第三条实现说明 */

示例：设备有 RAM 分区（0x0 - 0x3fff...）和 PMEM 分区（0x4000...）
      用户想分配 PMEM 但 RAM 有未分配空间

  DPA 空间: [  RAM 未分配  ][  PMEM 分配范围  ]
                ^^^^^^^^^^^
                这段 RAM 空间必须作为 skip "浪费掉"
                通过 __request_region() 标记为已占用（阻止其他分配）

  分配后：  [  RAM skip   ][  PMEM decoder  ]
            ^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^
            在 dpa_res 中以 decoder 名字标记为占用
```

跳过的 DPA 被记录在 `cxl_endpoint_decoder.skip` 字段中，当 decoder 释放时，`__cxl_dpa_release()` 同时释放 skip 的 DPA 空间。

### 16.3 DPA 调试

`cxl_dpa_debug()`（`drivers/cxl/core/hdm.c` 第 206-216 行）通过 `seq_file` 接口输出 DPA 资源树，通过 debugfs 暴露：

```c
/* drivers/cxl/core/hdm.c: 206-216 */
void cxl_dpa_debug(struct seq_file *file, struct cxl_dev_state *cxlds)
{
    struct resource *p1, *p2;

    guard(rwsem_read)(&cxl_rwsem.dpa);
    for (p1 = cxlds->dpa_res.child; p1; p1 = p1->sibling) {
        __cxl_dpa_debug(file, p1, 0);      /* 分区层 */
        for (p2 = p1->child; p2; p2 = p2->sibling)
            __cxl_dpa_debug(file, p2, 1);  /* 分配层 */
    }
}
```

输出格式（对应 `/sys/kernel/debug/cxl/mem0/dpamem`）：

```
00000000-3fffffff : ram
  00000000-1fffffff : decoder1.0
  20000000-3fffffff : skip:decoder2.0
40000000-7fffffff : pmem
  40000000-7fffffff : decoder2.0
```

---

## 17. CXL Features 机制（CXL 3.x）

### 17.1 Features 概述

CXL 3.0 引入了 Features 机制，允许设备声明一组可选能力（如内存 scrub、纠错、内存稀疏化等），主机可以枚举、查询和配置这些 features。`drivers/cxl/core/features.c` 实现了 features 管理逻辑。

Features 命令组（操作码高字节 0x05）：
- `0x0500` `GET_SUPPORTED_FEATURES`：获取设备支持的 feature 列表
- `0x0501` `GET_FEATURE`：读取特定 feature 的当前配置
- `0x0502` `SET_FEATURE`：设置特定 feature 的配置

### 17.2 内核独占 Features

`drivers/cxl/core/features.c` 第 23-32 行定义了内核独占的 feature UUID 列表，这些 feature 不允许用户空间通过 fwctl 直接访问：

```c
/* drivers/cxl/core/features.c: 23-32 */
static const uuid_t cxl_exclusive_feats[] = {
    CXL_FEAT_PATROL_SCRUB_UUID,       /* 巡逻 scrub */
    CXL_FEAT_ECS_UUID,                /* Error Check Scrub */
    CXL_FEAT_SPPR_UUID,               /* Soft PPR（Post Package Repair）*/
    CXL_FEAT_HPPR_UUID,               /* Hard PPR */
    CXL_FEAT_CACHELINE_SPARING_UUID,  /* Cache line 稀疏化 */
    CXL_FEAT_ROW_SPARING_UUID,        /* Row 稀疏化 */
    CXL_FEAT_BANK_SPARING_UUID,       /* Bank 稀疏化 */
    CXL_FEAT_RANK_SPARING_UUID,       /* Rank 稀疏化 */
};
```

### 17.3 Features 枚举流程

```
devm_cxl_setup_features()（probe 时调用）
    |
    +-- cxl_get_supported_features_count()
    |   发送 GET_SUPPORTED_FEATURES（count=sizeof(output)）
    |   返回总 feature 数量
    |
    +-- get_supported_features()
    |   分批次读取所有 feature 条目（受 payload 大小限制）
    |   每个条目包含：UUID、版本、属性、大小信息
    |
    +-- 对每个 feature 条目：
        +-- is_cxl_feature_exclusive() 检查是否内核独占
        +-- 分别建立内核 feature 列表和用户 feature 列表
        +-- 注册 fwctl 接口（用于用户可访问的 features）
```

### 17.4 Patrol Scrub Feature

`CXL_FEAT_PATROL_SCRUB_UUID` 对应内存巡逻 scrub 功能，允许软件配置 scrub 周期、强制 scrub 特定地址范围。内核通过 `SET_FEATURE` 命令配置，并通过 `cxlmd->scrub_cycle` 字段跟踪当前周期。

---

## 18. CXL PMU 性能监控单元

### 18.1 CXL PMU 架构

CXL 规范在 CXL 2.0 及以后定义了性能监控单元（PMU），允许软件监控设备侧的性能计数器（如读/写带宽、延迟分布、协议事件等）。

`drivers/cxl/core/pmu.c` 实现了 PMU 设备的注册和管理：

```c
/* drivers/cxl/core/pmu.c: 29-68 */
int devm_cxl_pmu_add(struct device *parent, struct cxl_pmu_regs *regs,
                     int assoc_id, int index, enum cxl_pmu_type type)
{
    struct cxl_pmu *pmu;

    pmu->assoc_id = assoc_id;   /* 关联的设备 ID */
    pmu->index = index;         /* PMU 实例索引 */
    pmu->type = type;           /* CXL_PMU_MEMDEV */
    pmu->base = regs->pmu;      /* 寄存器基地址 */

    /* 设备名格式：pmu_mem{assoc_id}.{index} */
    rc = dev_set_name(dev, "pmu_mem%d.%d", assoc_id, index);
}
```

### 18.2 PMU 寄存器

PMU 能力寄存器定义在 `drivers/cxl/pmu.h`（引用自 `pmu.h`）：

```
CXL PMU 寄存器布局（相对 PMU 基地址）：
Offset  Register
------  --------
0x00    PMU Capabilities（counter size, overflow interrupt support）
0x08    PMU Configuration（global enable）
0x10    PMU Interrupt Register（pending, enable）
0x20    Event Counter Config 0（event select, unit, threshold）
0x28    Event Counter Value 0（64-bit 计数值）
...     （以步长 0x10 重复，最多 64 个计数器）
```

### 18.3 PMU 与 perf 子系统集成

PMU 设备注册后，配套的 `cxl_pmu` 驱动（在 `drivers/perf/cxl_pmu.c` 中，非 `drivers/cxl/` 目录）会绑定并注册到 Linux `perf` 框架，使用 `perf stat` 工具可以采集 CXL 内存带宽等指标：

```shell
# 示例：采集 CXL 内存读带宽
perf stat -e cxl_mem0/event=0x1/ -a sleep 1
```

---

## 19. CXL RAS 与 AER 错误处理

### 19.1 CXL RAS 能力寄存器

CXL 组件寄存器块中包含 RAS（Reliability, Availability, Serviceability）能力寄存器，格式类似 PCIe AER（Advanced Error Reporting）。相关宏定义：

```c
/* drivers/cxl/cxl.h */
#define CXL_RAS_UNCORRECTABLE_STATUS_OFFSET  0x00
#define CXL_RAS_UNCORRECTABLE_MASK_OFFSET    0x04
#define CXL_RAS_UNCORRECTABLE_SEVERITY_OFFSET 0x08
#define CXL_RAS_CORRECTABLE_STATUS_OFFSET    0x0C
#define CXL_RAS_CORRECTABLE_MASK_OFFSET      0x10
#define CXL_RAS_CAP_CONTROL_OFFSET           0x14
#define   CXL_RAS_CAP_CONTROL_FE_MASK        GENMASK(5, 0)  /* First Error Pointer */
#define CXL_RAS_HEADER_LOG_OFFSET            0x18
#define CXL_RAS_CAPABILITY_LENGTH            0x58  /* 总长度 */
```

### 19.2 错误类型

CXL 定义了协议层面的不可纠正错误（UCE）和可纠正错误（CE）：

**不可纠正错误（UCE）示例**：
- Cache Data Parity Error
- Cache Address Parity Error
- Cache BE Parity Error
- CXL.io Error（上游/下游）
- HDM Decoder Error

**可纠正错误（CE）示例**：
- Cache Data ECC Error
- Memory Data ECC Error
- Scrub Corrected Error
- Received Corrupt Data from Peer（CXL 2.0+）

### 19.3 RAS 错误上报流程

`drivers/cxl/core/ras.c` 处理通过 CPER（Common Platform Error Record）上报的 CXL 协议错误：

```c
/* drivers/cxl/core/ras.c: 67-110 */
void cxl_cper_handle_prot_err(struct cxl_cper_prot_err_work_data *data)
{
    /* 通过 PCI domain/bus/device/function 找到对应的 pci_dev */
    struct pci_dev *pdev = pci_get_domain_bus_and_slot(...);

    /* 判断端口类型（port vs endpoint）*/
    switch (port_type) {
    case PCI_EXP_TYPE_ROOT_PORT:
    case PCI_EXP_TYPE_UPSTREAM:
    case PCI_EXP_TYPE_DOWNSTREAM:
        /* 端口错误：trace CXL port AER 事件 */
        cxl_cper_trace_corr_port_prot_err(pdev, ras_cap);
        break;
    default:
        /* endpoint 错误：trace CXL memdev AER 事件 */
        cxl_cper_trace_corr_prot_err(cxlmd, ras_cap);
        break;
    }
}
```

### 19.4 First Error Pointer

当 `hweight32(uncor_status)` > 1 时（多个错误同时 pending），驱动通过 `CXL_RAS_CAP_CONTROL_FE_MASK` 找到 First Error（最先发生的错误），确保 Header Log 中记录的是正确的错误上下文：

```c
/* drivers/cxl/core/ras.c: 19-33 */
if (hweight32(status) > 1)
    fe = BIT(FIELD_GET(CXL_RAS_CAP_CONTROL_FE_MASK, ras_cap.cap_control));
else
    fe = status;

trace_cxl_port_aer_uncorrectable_error(&pdev->dev, status, fe,
                                        ras_cap.header_log);
```

### 19.5 RCH 模式的 RAS 处理

`drivers/cxl/core/ras_rch.c` 专门处理 RCH（Restricted CXL Host-bridge）模式下的 RAS 错误，与标准 VH 模式的主要区别在于寄存器位置不同——RCH 设备通过 RCRB（Root Complex Register Block）暴露 RAS 寄存器，而非通过 PCI BAR。

---

## 20. 持久内存（PMem）安全机制

### 20.1 安全状态机

CXL 持久内存设备实现了与 NVDIMM 兼容的安全模型，`drivers/cxl/security.c` 和 `drivers/cxl/pmem.c` 共同实现了这一机制。安全状态：

```
disabled（无密码）
    |
    +-- SET_PASSPHRASE --> unlocked（有密码，已解锁）
                               |
                               +-- 重启/掉电 --> locked（有密码，已锁定）
                               |                    |
                               |               UNLOCK --> unlocked
                               |
                               +-- FREEZE_SECURITY --> frozen（密码已冻结）
```

### 20.2 密码类型

CXL 规范定义了两种密码：
- **User Passphrase**：普通用户密码，用于日常解锁
- **Master Passphrase**：主密码，在 User 密码丢失时使用

`drivers/cxl/pmem.c` 中的 `cxl_pmem_get_security_flags()` 分别处理两种密码类型（第 41-65 行）：

```c
/* drivers/cxl/pmem.c: 41-65 */
if (ptype == NVDIMM_MASTER) {
    if (sec_out & CXL_PMEM_SEC_STATE_MASTER_PASS_SET)
        set_bit(NVDIMM_SECURITY_UNLOCKED, &security_flags);
    else
        set_bit(NVDIMM_SECURITY_DISABLED, &security_flags);
    if (sec_out & CXL_PMEM_SEC_STATE_MASTER_PLIMIT)
        set_bit(NVDIMM_SECURITY_FROZEN, &security_flags);
    return security_flags;
}
```

### 20.3 Passphrase Limit

CXL 规范规定密码输入错误达到上限时设备会进入 Passphrase Limit 状态（`PLIMIT`），此时：
- 密码操作被冻结（等同于 FREEZE_SECURITY）
- 只能通过 Secure Erase 重置设备（会丢失所有数据）
- `CXL_PMEM_SEC_STATE_USER_PLIMIT` 和 `CXL_PMEM_SEC_STATE_MASTER_PLIMIT` 位分别指示两种密码的 limit 状态

### 20.4 与 libnvdimm 集成

CXL 安全操作通过 libnvdimm 的标准密钥管理接口暴露给用户空间，利用 Linux 密钥保留服务（keyring）存储密码，确保密码不以明文形式出现在用户/内核接口边界（`drivers/cxl/core/mbox.c` 第 113-117 行说明安全命令集被限制，不允许通过 RAW 命令直接访问）：

```c
/* drivers/cxl/core/mbox.c: 113-117 */
/*
 * 安全命令集通过 keys ABI 包装，允许加密的 payload，
 * 确保不以明文形式通过用户/内核边界传递
 */
static u8 security_command_sets[] = {
    0x44, /* Sanitize */
    0x45, /* Persistent Memory Data-at-rest Security */
    0x46, /* Security Passthrough */
};
```

---

## 21. CXL 挂起与恢复约束

### 21.1 suspend 阻止机制

`drivers/cxl/core/suspend.c` 通过全局原子计数器 `mem_active` 跟踪系统中活跃的 CXL 内存设备数量：

```c
/* drivers/cxl/core/suspend.c */
static atomic_t mem_active;

/* 返回是否有活跃的 CXL 内存（影响系统 suspend）*/
bool cxl_mem_active(void) { return atomic_read(&mem_active) != 0; }

/* 设备 probe 时递增 */
void cxl_mem_active_inc(void) { atomic_inc(&mem_active); }
EXPORT_SYMBOL_NS_GPL(cxl_mem_active_inc, "CXL");

/* 设备 remove 时递减 */
void cxl_mem_active_dec(void) { atomic_dec(&mem_active); }
EXPORT_SYMBOL_NS_GPL(cxl_mem_active_dec, "CXL");
```

系统进入 S3/S4 suspend 时，`pm_suspend()` 调用链会检查 `cxl_mem_active()`，若返回 true 则拒绝挂起并返回 `-EBUSY`。

### 21.2 suspend 被阻止的技术原因

深层次原因分析：

**原因 1：CXL 设备状态不确定性**
CXL 规范没有定义设备在 PCIe link 断电后是否保留内存内容。不同厂商实现可能不同，内核无法安全假设设备会保留数据。

**原因 2：循环依赖问题**
如果 CXL 内存作为系统 RAM 被 dax_kmem 使用，则挂起镜像（hibernation image）可能被写入 CXL 内存本身，而恢复 CXL 内存又需要先读取 PCIe 配置，形成循环依赖。

**原因 3：PCIe 重置顺序**
系统从 suspend 恢复时，PCIe 总线需要按特定顺序重新枚举和初始化，而 CXL 内存已经被内核 mm 子系统使用，时序窗口内存在内存访问与设备初始化的竞争。

---

## 22. Mailbox 命令用户空间接口（UAPI）

### 22.1 ioctl 命令集

CXL 内存设备通过 `/dev/cxl/mem0` 提供 ioctl 接口（定义在 `include/uapi/linux/cxl_mem.h`）：

```c
/* CXL ioctl 命令 */
#define CXL_MEM_QUERY_COMMANDS  _IOR(0xCE, 1, struct cxl_mem_query_commands)
#define CXL_MEM_SEND_COMMAND    _IOWR(0xCE, 2, struct cxl_send_command)
```

`CXL_MEM_QUERY_COMMANDS` 允许用户空间枚举设备支持的命令：

```c
struct cxl_mem_query_commands {
    __u32 n_commands;           /* 输入：缓冲区大小；输出：实际命令数 */
    struct cxl_command_info commands[]; /* 命令信息数组 */
};

struct cxl_command_info {
    __u32 id;                   /* 命令 ID（CXL_MEM_COMMAND_ID_xxx）*/
    __u32 flags;                /* 标志（ENABLED/EXCLUSIVE）*/
    __u32 size_in;              /* 输入 payload 大小（0 或固定值）*/
    __u32 size_out;             /* 输出 payload 大小 */
};
```

### 22.2 命令发送流程

`cxl_send_cmd()`（`drivers/cxl/core/mbox.c` 第 638-663 行）实现了用户空间命令的完整处理：

```
用户空间 ioctl(CXL_MEM_SEND_COMMAND)
    |
    v
cxl_send_cmd()
    |
    +-- copy_from_user() 复制 cxl_send_command 结构
    |
    +-- cxl_validate_cmd_from_user()
    |   |
    |   +-- 检查命令 ID 有效性
    |   +-- 检查 payload 大小不超过硬件上限
    |   +-- 检查命令是否在 enabled_cmds 位图中
    |   +-- 检查命令是否在 exclusive_cmds 位图中（-EBUSY）
    |   +-- 验证 payload 内容安全性（cxl_payload_from_user_allowed）
    |   +-- 分配 payload 缓冲区（vmemdup_user / kvzalloc）
    |
    +-- handle_mailbox_cmd_from_user()
    |   |
    |   +-- cxl_mbox->mbox_send() 发送命令到硬件
    |   +-- copy_to_user() 复制输出 payload
    |
    +-- copy_to_user() 写回 size_out 和 retval
```

### 22.3 RAW 命令访问

内核提供了 RAW 命令通道（`CXL_MEM_COMMAND_ID_RAW`），允许向设备发送任意操作码，但有严格限制：

1. 必须编译时开启 `CONFIG_CXL_MEM_RAW_COMMANDS`
2. 不能处于 security lockdown 模式
3. 安全命令集（0x44/0x45/0x46）完全禁止
4. 以下命令被显式禁止（`cxl_disabled_raw_commands[]`，`drivers/cxl/core/mbox.c` 第 95-105 行）：
   - `CXL_MBOX_OP_ACTIVATE_FW`（固件激活需要 root bridge 超时协调）
   - `CXL_MBOX_OP_SET_PARTITION_INFO`（分区修改影响 HDM 映射）
   - `CXL_MBOX_OP_SET_LSA`（LSA 可能被内核缓存）
   - `CXL_MBOX_OP_SET_SHUTDOWN_STATE`（关机状态需内核协调）
   - `CXL_MBOX_OP_SCAN_MEDIA`、`CXL_MBOX_OP_GET_SCAN_MEDIA`（内核维护原生错误列表）
   - Poison 相关命令（需要内核安全编排）

---

## 23. CXL Switch 与 Fabric 管理深度分析

### 23.1 CXL Switch 内部架构

CXL Switch 是一个多端口设备，在 PCIe 层面表现为 PCI Bridge + Downstream Ports 的组合。在 CXL 层面，Switch 额外拥有：

```
CXL Switch 内部结构
+------------------------------------------+
|  Upstream Port（USP）                     |
|  +-------------------------------------+  |
|  |  CXL.io：PCIe 上行链路              |  |
|  |  CXL.mem：HDM Decoder 路由          |  |
|  |  组件寄存器（HDM Decoder Capability）|  |
|  +-------------------------------------+  |
|                    |                      |
|              Switch 内部互联              |
|                    |                      |
|  +-----+     +-----+     +-----+          |
|  | DSP0|     | DSP1|     | DSP2|          |
|  | CXL |     | CXL |     | CXL |          |
|  +-----+     +-----+     +-----+          |
+------------------------------------------+
       |              |            |
     设备0           设备1         设备2
```

### 23.2 Switch HDM Decoder 路由逻辑

Switch 的 HDM Decoder 负责将来自上行的 HPA 地址请求路由到正确的下行端口。路由逻辑基于：
- Decoder 的 HPA 基地址和大小范围
- Interleave Ways 和 Granularity（决定交织分片）
- Target List（列出参与交织的下行端口 ID）

多路交织时，地址路由算法（EIG=3，EIW=2，即 4KB 粒度、4 路）：

```
给定访问地址 addr：
1. 提取地址位：dport_select = addr[14:12]（基于 EIG+EIW 选择对应位段）
2. 模 interleave_ways 取余得到目标端口索引
3. 查 target_list[index] 得到实际端口 ID
4. 将请求路由到该端口
```

### 23.3 CXL Fabric 管理（CXL 3.0）

CXL 3.0 引入了 Fabric Manager（FM）概念，用于管理包含多个 Switch 的 CXL 互联结构（Fabric）。Fabric Manager 是一个外部实体（可能是 BMC 或专用管理处理器），通过 FM API 与 Switch 通信：

**FM 功能**：
- 动态调整 HDM Decoder 配置
- 支持设备的热插拔（物理端口绑定/解绑）
- QoS 带宽分配
- 物理端口与 Virtual Hierarchy 端口的映射管理

内核当前版本（7.0 分支）主要实现了 VH 模式的静态拓扑，动态 Fabric 管理的支持正在开发中。

### 23.4 MLD（Multi-Logical Device）支持

CXL 3.0 引入了 MLD，允许一个物理 CXL 设备呈现为多个逻辑设备（LD），每个 LD 拥有独立的 DPA 空间、mailbox 和 HDM Decoder。内核通过 DVSEC ID 9（MLD DVSEC）识别 MLD 设备，并为每个 LD 创建独立的 `cxl_memdev` 对象。

```
物理 CXL 3.0 MLD 设备
    |
    +-- Logical Device 0（LD0）: mem0, DPA [0, 16GB)
    +-- Logical Device 1（LD1）: mem1, DPA [0, 16GB)（独立 DPA 空间）
    +-- Logical Device 2（LD2）: mem2, DPA [0, 16GB)
```

LD 通过 MLD 控制器（MLDCOM）统一管理 VCS（Virtual CXL Switch）资源分配。

---

## 24. CXL 3.0 新特性：共享内存与 P2P 访问

### 24.1 Shared Memory（共享内存）

CXL 3.0 的重要新特性之一是支持内存共享（Global Fabric Attached Memory，GFAM）：

```
+------+    CXL    +--------+    CXL    +------+
| CPU0 |<--------->| Switch |<--------->| CPU1 |
+------+           +--------+           +------+
                       |
                   CXL 3.0
                       |
                  +---------+
                  | 共享内存 |
                  | （GFAM） |
                  +---------+
```

- 多个 CPU 可以同时将同一段物理内存映射到各自的地址空间
- 通过 CXL.mem 协议的硬件一致性机制保证数据一致性
- 支持 CPU 之间通过共享内存进行通信（替代 NUMA 跨 socket 互联）

内核侧的支持涉及 `struct cxl_region` 的 flags 扩展，允许一个 region 被多个端点共享。

### 24.2 P2P（Peer-to-Peer）DMA 访问

CXL 3.0 支持设备间的 P2P DMA，无需经过 CPU 或主机内存：

```
GPU（设备A）
    |
    | CXL.mem P2P DMA
    v
CXL Memory 设备（设备B）
    ^
    | CXL.mem P2P DMA
    |
NIC（设备C）
```

**P2P 访问的实现要求**：
- 所有参与设备必须在同一 CXL Switch 下行链路
- Switch 必须支持 P2P 路由能力（CXL 3.0 switch required）
- 发起方设备通过 CXL.io 发送内存读写事务，Switch 直接路由到目标设备

内核 P2P DMA 框架（`kernel/dma/p2pdma.c`）需要为 CXL 内存设备添加相应支持，主要涉及 `pci_p2pdma_add_resource()` 的 CXL 扩展。

### 24.3 扩展线性缓存（Extended Linear Cache）

CXL 3.0 引入了扩展线性缓存特性，允许将部分 CXL 设备内存用作 CPU 末级缓存（LLC）的扩展，透明地缓存主机 DRAM 的内容：

- `cxl_root_decoder.cache_size` 记录了为缓存预留的容量
- `cxl_region_params.cache_size` 对应 region 中的缓存部分
- 内核通过特殊的 decoder 配置将该部分内存标记为"扩展缓存"而非"普通内存"

---

## 25. 内存 Scrub 与 ECS 纠错特性

### 25.1 Patrol Scrub（巡逻扫描）

Patrol Scrub 是一种后台内存扫描机制，周期性地读取所有内存单元以触发 ECC 纠错，防止软错误积累导致不可纠正的多位错误。

内核通过 CXL Features 机制（`CXL_FEAT_PATROL_SCRUB_UUID`）控制 Patrol Scrub：

```
配置示例（通过 SET_FEATURE 命令）：
  scrub_cycle = 24h     # 24 小时扫描一次完整内存
  scrub_flags = ENABLE  # 启用 scrub
```

`struct cxl_memdev` 中的 `scrub_cycle` 字段（`drivers/cxl/cxlmem.h`）记录当前配置的 scrub 周期。

### 25.2 ECS（Error Check Scrub）

ECS 是 CXL 3.0 新增的特性，在检测到可纠正错误的内存行上执行针对性的 scrub：

- 设备自动在检测到 CE 后对该行执行纠正性写回
- 避免软错误积累成硬错误（UCE）
- `CXL_FEAT_ECS_UUID` 对应该 feature 的控制接口

### 25.3 PPR（Post Package Repair）

PPR 是一种将故障内存行替换为备用行的修复机制：
- **Soft PPR（SPPR）**：临时修复，断电后可能失效
- **Hard PPR（HPPR）**：永久修复，需要设备固件支持

两种 PPR 类型分别通过 `CXL_FEAT_SPPR_UUID` 和 `CXL_FEAT_HPPR_UUID` 控制。

### 25.4 Memory Sparing（内存稀疏化）

内存稀疏化是将故障区域（cacheline/row/bank/rank）从可用内存中排除的机制，对应四个 feature UUID：

| Feature | 粒度 | UUID 宏 |
|---------|------|---------|
| Cacheline Sparing | 64 字节 | `CXL_FEAT_CACHELINE_SPARING_UUID` |
| Row Sparing | 单行（DRAM row）| `CXL_FEAT_ROW_SPARING_UUID` |
| Bank Sparing | 单 Bank | `CXL_FEAT_BANK_SPARING_UUID` |
| Rank Sparing | 单 Rank | `CXL_FEAT_RANK_SPARING_UUID` |

---

## 26. 组件寄存器映射详解

### 26.1 CXL 组件寄存器块布局

CXL 2.0 §8.2.4 定义了组件寄存器块的标准布局：

```
Component Register Block（起始于组件寄存器基地址）
+------------------+ 0x000
|    保留          |
+------------------+ 0x1000
| CXL.cache/mem    |  ← CXL_CM_OFFSET = 0x1000
| Capability Array |
+------------------+ 0x1004
| Capability[0]    |  ← Cap Array Header（必须是 HDR 类型）
+------------------+ 0x1008
| Capability[1]    |  ← HDM Decoder
+------------------+ 0x100C
| Capability[2]    |  ← RAS
+------------------+ ...
| ...              |
+------------------+ 由 Capability 指针指向
| HDM Decoder      |  ← 实际 HDM 寄存器块
| Registers        |
+------------------+
| RAS Registers    |  ← RAS 寄存器块
+------------------+
```

### 26.2 Capability Array Header 格式

```c
/* CXL Component Capability Array Header（32 位）*/
/* Bits[15:0] = Capability ID（必须为 1，即 CM_CAP_HDR_CAP_ID）*/
/* Bits[19:16] = Array Size（能力条目数量）*/
/* Bits[23:20] = Version */
/* Bits[31:24] = 保留 */

#define CXL_CM_CAP_HDR_ID_MASK        GENMASK(15, 0)
#define CM_CAP_HDR_CAP_ID             1
#define CXL_CM_CAP_HDR_ARRAY_SIZE_MASK GENMASK(19, 16)
```

### 26.3 能力条目格式

```c
/* 每个能力条目（32 位）*/
/* Bits[15:0] = Capability ID */
/* Bits[31:16] = Pointer（相对于 0x1000 的字偏移）*/

#define CXL_CM_CAP_HDR_ID_MASK  GENMASK(15, 0)
#define CXL_CM_CAP_PTR_MASK     GENMASK(31, 16)

/* 能力 ID 值 */
#define CXL_CM_CAP_CAP_ID_HDM   2   /* HDM Decoder */
#define CXL_CM_CAP_CAP_ID_RAS   3   /* RAS */
```

### 26.4 设备寄存器块（Device Register Interface）

设备寄存器（区别于组件寄存器）通过 DVSEC Register Locator（ID=8）中 RBI=3 的条目定位，包含三个子区域：

```
Device Register Interface（RBI=3 对应的 BAR 区域）
+------------------+ +0x0000
| Memory Device    |  ← CXLMDEV: media status, mailbox ready
| Status Register  |
+------------------+ +0x0010
|                  |
| Mailbox          |  ← Caps, Ctrl, Cmd, Status, BG Status, Payload
| Registers        |
+------------------+ +0x2020（或能力确定的偏移）
| MemDev Registers |  ← 设备特定寄存器
+------------------+
```

`CXLMDEV_STATUS_OFFSET = 0x0`，`CXLMDEV_MBOX_IF_READY = BIT(4)`。

---

## 27. XOR 交织算法深度解析

### 27.1 算法背景

传统的 CXL 交织（按地址高位取模）要求目标端口的 DPA 空间必须连续且相等，而 XOR 交织允许更灵活的拓扑（特别是多 host bridge 情况下）。

CXL 3.1 §9-22 定义了 XORMAP 操作：

```
XORALLBITS(addr & XORMAP) = XOR of all bits in (addr & XORMAP)
                          = (hweight64(addr & XORMAP)) & 1
```

### 27.2 CXIMS（CXL XOR Interleave Math Structure）

ACPI CEDT 表中的 CXIMS 条目提供了 XOR 交织所需的 XORMAP 参数：

```c
struct acpi_cedt_cxims {
    struct acpi_cedt_header header;
    u16 reserved;
    u8  hbig;      /* Host Bridge Interleave Granularity（EIG 格式）*/
    u8  nr_xormaps; /* XORMAP 数量（= log2(hbiw) 或 log2(hbiw/3)+1）*/
    u64 xormaps[]; /* XORMAP 数组 */
};
```

### 27.3 XOR 计算过程

`cxl_do_xormap_calc()`（`drivers/cxl/acpi.c` 第 25-73 行）的核心逻辑：

```c
for (int i = 0; i < cximsd->nr_maps; i++) {
    if (!cximsd->xormaps[i])
        continue;
    pos = __ffs(cximsd->xormaps[i]);              /* 找 XORMAP 最低位 */
    val = (hweight64(addr & cximsd->xormaps[i]) & 1); /* XORALLBITS */
    addr = (addr & ~(1ULL << pos)) | (val << pos);    /* 翻转 pos 位 */
}
```

由于 XOR 操作的自反性，相同代码同时实现 SPA→HPA 和 HPA→SPA 的双向转换。

### 27.4 HBIW 与 XORMAP 数量关系

```c
/* drivers/cxl/acpi.c: 18-21 */
static const int hbiw_to_nr_maps[HBIW_TO_NR_MAPS_SIZE] = {
    [1]  = 0,  /* 1 路：无 XOR */
    [2]  = 1,  /* 2 路：1 个 XORMAP */
    [3]  = 0,  /* 3 路：无 XOR */
    [4]  = 2,  /* 4 路：2 个 XORMAP */
    [6]  = 1,  /* 6 路：1 个 XORMAP */
    [8]  = 3,  /* 8 路：3 个 XORMAP */
    [12] = 2,  /* 12 路：2 个 XORMAP */
    [16] = 4,  /* 16 路：4 个 XORMAP */
};
```

奇数路数（1、3）不需要 XOR 映射，使用传统的取模方式。

---

## 28. CXL 内存分层与 Memory Tier 集成

### 28.1 内存分层概述

Linux 5.19 引入了 Memory Tier（内存分层）框架，允许内核将不同性能特征的内存（DRAM、CXL 内存、PMEM 等）组织成层次结构，内存管理器可以据此做出更智能的页面放置和迁移决策。

相关内核框架：`include/linux/memory-tiers.h`，`mm/memory-tiers.c`

CXL 内存通常具有比本地 DRAM 更高的访问延迟，因此被分配到较低的性能层级（数字越大，性能越低）：

```
内存层级（memory tier）分配：
  Tier 0（最快）：CPU 本地 DRAM（HBM 或 DDR5）
  Tier 1：CPU 远端 DRAM（NUMA 远端）
  Tier 2：CXL 内存（DDR5-on-CXL）
  Tier 3：CXL PMEM / 持久内存
```

### 28.2 CXL 内存的 Tier 注册

当 CXL 内存通过 dax_kmem 热插拔为系统 RAM 时，`drivers/dax/kmem.c` 调用 `memory_tier_set_default_kb()` 或相关接口，根据 CDAT 中的延迟/带宽数据决定该内存所属的 tier 级别。

`drivers/cxl/core/region.c` 引用了 `linux/memory-tiers.h`（第 13 行），表明 region 层面也感知内存分层需求。

### 28.3 抽象距离（Abstract Distance）

Linux 内存分层框架使用"抽象距离"（abstract distance）来量化内存性能差异，值越大表示性能越差：

```
- 本地 DRAM 节点：abstract distance = 10
- CXL 内存节点：abstract distance = 30-60（根据 CDAT 延迟估算）
- PMEM 节点：abstract distance = 100+
```

`cxl_region.adist_notifier` 通知器在 CDAT 更新时重新计算抽象距离并更新内存 tier 信息。

### 28.4 页面迁移策略

结合内存分层，内核 `DEMOTION_POLICY`（页面降级策略）可以将冷页面从快速 DRAM 迁移到 CXL 内存：

```
热页面（频繁访问）→ 保留在 DRAM（Tier 0/1）
冷页面（长期未访问）→ 迁移到 CXL 内存（Tier 2）
```

这一策略通过内核的 `migrate_pages()` 机制实现，结合 CXL 内存的 NUMA 节点信息，自动在内存层级间平衡工作负载。

---

## 29. CEL（Command Effect Log）机制

### 29.1 CEL 概述

CEL（Command Effects Log）是 CXL 设备通过 mailbox 向主机报告支持的命令列表的机制。设备在 `GET_SUPPORTED_LOGS`（0x0004）命令返回中列出所有支持的日志 UUID，其中特定 UUID（CEL UUID）对应命令效果日志。

### 29.2 CEL 解析流程

内核启动时通过以下步骤建立命令允许列表（`drivers/cxl/core/mbox.c`）：

```
cxl_mem_get_supported_logs()
    |
    +-- 发送 GET_SUPPORTED_LOGS（0x0004）
    |   获取设备支持的日志 UUID 列表
    |
    +-- 遍历 UUID 列表，查找 CEL UUID
    |
    +-- cxl_mem_get_cel()
        |
        +-- 发送 GET_LOG（0x0401，UUID=CEL）
        |   获取设备支持的命令列表（opcode 数组）
        |
        +-- 对每个 opcode 调用 cxl_set_cmd_enabled()
            |
            +-- 在 cxl_mbox->enabled_cmds 位图中设置对应位
            +-- 对 poison/security 命令调用专用 enable 函数
```

### 29.3 命令强制启用（FORCE_ENABLE）

对于 CXL 规范要求所有设备必须支持的命令（如 `IDENTIFY`、`GET_SUPPORTED_LOGS`、`GET_LOG`），即使 CEL 中未列出，内核也会强制启用（通过 `CXL_CMD_FLAG_FORCE_ENABLE` 标志）：

```c
/* drivers/cxl/core/mbox.c: 50 */
CXL_CMD(IDENTIFY, 0, 0x43, CXL_CMD_FLAG_FORCE_ENABLE),
CXL_CMD(GET_SUPPORTED_LOGS, 0, CXL_VARIABLE_PAYLOAD, CXL_CMD_FLAG_FORCE_ENABLE),
CXL_CMD(GET_LOG, 0x18, CXL_VARIABLE_PAYLOAD, CXL_CMD_FLAG_FORCE_ENABLE),
```

这一设计确保驱动可以在任何兼容 CXL 设备上完成基本初始化。

---

## 30. 端到端完整内存访问路径分析

### 30.1 系统地址到设备地址的翻译链

当 CPU 发出一个访问 CXL 内存的 load/store 指令时，地址翻译经过以下层次：

```
CPU 虚拟地址（VA）
    |
    | 页表查找（MMU）
    v
系统物理地址（SPA / HPA）
    |
    | ACPI SRAT/HMAT：确定目标 NUMA 节点
    v
CXL Fixed Memory Window（CFMWS）
    |
    | Root Decoder：确定目标 Host Bridge 路径
    | （如有多 HB 交织，通过 XOR 或取模选路）
    v
Host Bridge 内部路由
    |
    | Switch Decoder：HPA -> 下行端口选择
    | （按 EIG/EIW 交织粒度选择 dport）
    v
CXL Endpoint
    |
    | Endpoint Decoder：HPA -> DPA 转换
    | DPA = (HPA - base) / interleave_ways * granularity + offset_in_granule
    v
设备物理地址（DPA）
    |
    | CXL.mem 协议：DRAM 控制器访问
    v
实际 DRAM/Flash 存储单元
```

### 30.2 HPA 到 DPA 的数学转换

对于标准（非 XOR）N 路交织，EIG 粒度为 G 字节：

```
position = ((HPA - base) / G) % N        # 确定当前地址属于哪个端点
DPA_offset = ((HPA - base) / G / N) * G  # 端点内的行偏移
DPA = DPA_base + DPA_offset + (HPA - base) % G  # 最终 DPA
```

其中 `DPA_base` 是端点 decoder 的 `dpa_res->start`，`skip` 偏移已在 DPA 分配时处理。

### 30.3 完整的软件配置到硬件生效路径

```
用户空间（cxl-cli 工具）
    |
    | sysfs write: region0/interleave_ways=4
    | sysfs write: region0/interleave_granularity=4096
    | sysfs write: region0/size=0x100000000（4GB）
    | sysfs write: region0/target0=decoder1.0
    | sysfs write: region0/target1=decoder1.1
    | sysfs write: region0/target2=decoder1.2
    | sysfs write: region0/target3=decoder1.3
    | sysfs write: region0/commit=1
    |
    v
内核 cxl_core（region.c）
    |
    | alloc_hpa() - 在根解码器资源树中分配 HPA 范围
    | 验证 interleave 兼容性
    | attach_target() x4 - 验证每个端点 decoder
    |
    v
__commit() -> cxl_region_decode_commit()
    |
    +-- 自底向上遍历每个 target 的 port 链
    |
    | endpoint decoder（如 decoder1.0）
    | +-- cxld->commit()
    |     +-- 写 HDM_DECODER0_BASE_LOW/HIGH
    |     +-- 写 HDM_DECODER0_SIZE_LOW/HIGH
    |     +-- 写 HDM_DECODER0_CTRL（IG, IW, HOSTONLY）
    |     +-- 写 HDM_DECODER0_TL（target list）
    |     +-- 设置 CTRL.COMMIT 位
    |     +-- 等待 CTRL.COMMITTED 位置位（硬件确认）
    |
    | switch decoder（如 decoder0.x）
    | +-- 同上，但 target list 指向下行端口 ID
    |
    v
硬件 HDM Decoder 激活
    |
    | PCIe 配置空间中 Mem_Enable 位置位（由 BIOS 或驱动）
    v
CPU load/store 可访问 CXL 内存的 HPA 范围
```

### 30.4 内存访问延迟分析

典型的 CXL 内存访问延迟（参考性数据）：

```
访问路径                      额外延迟
--------------------          --------
DDR5 本地 DRAM               ~100 ns（基准）
CXL 1.1（PCIe 4.0）          +50~100 ns（协议开销）
CXL 2.0（PCIe 5.0）          +30~50 ns（协议优化）
CXL 3.0（PCIe 6.0）          +20~40 ns（低延迟模式）
经过 1 级 Switch              额外 +20~30 ns
经过 2 级 Switch              额外 +40~60 ns
```

CDAT 中的 `read_latency` 和 `write_latency` 字段提供了厂商测量的实际延迟值（单位：纳秒），内核通过这些值为 NUMA 调度器提供性能参考。

---

## 附录：寄存器布局速查

### A.1 HDM Decoder 寄存器布局（每个 decoder 偏移 0x20）

```
Offset  Register
------  --------
0x00    HDM Decoder Capability Register（decoder_count, target_count, iw/ig 能力）
0x04    HDM Decoder Global Control Register（ENABLE bit）
0x10+i*0x20  Decoder i Base Address Low
0x14+i*0x20  Decoder i Base Address High
0x18+i*0x20  Decoder i Size Low
0x1C+i*0x20  Decoder i Size High
0x20+i*0x20  Decoder i Control（IG[3:0], IW[7:4], LOCK, COMMIT, COMMITTED, ERROR, HOSTONLY）
0x24+i*0x20  Decoder i Target List Low（交织目标端口 ID，4个/寄存器）
0x28+i*0x20  Decoder i Target List High
```

### A.2 Mailbox 寄存器布局

```
Offset  Register
------  --------
0x00    Mailbox Capabilities（payload_size, bg_cmd_irq）
0x04    Mailbox Control（doorbell, bg_cmd_irq_enable）
0x08    Command Register（opcode[15:0], payload_length[36:16]）
0x10    Status Register（bg_cmd[0], return_code[47:32]）
0x18    Background Command Status（opcode[15:0], pct[22:16], rc[47:32], vendor[63:48]）
0x20+   Payload（最大 1MB，实际大小由 Capabilities 决定）
```

### A.3 设备状态寄存器

```
Offset  Register
------  --------
0x00    Memory Device Status（DEV_FATAL[0], FW_HALT[1], MEDIA_STATUS[3:2],
                              MBOX_IF_READY[4], RESET_NEEDED[7:5]）
```

### A.4 RAS 寄存器布局

```
Offset  Register
------  --------
0x00    Uncorrectable Error Status（各错误类型的状态位）
0x04    Uncorrectable Error Mask（屏蔽特定错误类型上报）
0x08    Uncorrectable Error Severity（严重度：FatalError vs NonFatal）
0x0C    Correctable Error Status
0x10    Correctable Error Mask
0x14    Error Capability and Control（First Error Pointer[5:0]）
0x18    Header Log[0..15]（共 64 字节，记录触发错误的 TLP 头部）
总长度 = 0x58 字节（CXL_RAS_CAPABILITY_LENGTH）
```

### A.5 CDAT 结构类型速查

| 类型编号 | 结构名 | 用途 |
|----------|--------|------|
| 0 | DSMAS | 设备内存亲和性范围 |
| 1 | DSLBIS | 设备内存延迟/带宽 |
| 2 | DSMSCIS | 内存侧缓存信息 |
| 3 | DSIS | 设备发起流接口 |
| 4 | DSEMTS | 设备内存扩展类型 |
| 5 | SSLBIS | Switch 延迟/带宽 |

### A.6 DVSEC ID 速查

| DVSEC ID | 名称 | 用途 |
|----------|------|------|
| 0x0000 | CXL Device DVSEC | 声明 CXL 能力位（CXL.io/cache/mem）|
| 0x0002 | Non-CXL Function Map | 非 CXL 功能映射 |
| 0x0003 | GPF Port DVSEC | Global Persistent Flush 端口 |
| 0x0004 | GPF Device DVSEC | Global Persistent Flush 设备 |
| 0x0007 | Flex Bus Port DVSEC | 端口链路控制 |
| 0x0008 | Register Locator DVSEC | 定位组件/设备寄存器块 |
| 0x0009 | MLD DVSEC | Multi-Logical Device 支持 |

---

*由 Claude Code 分析生成*

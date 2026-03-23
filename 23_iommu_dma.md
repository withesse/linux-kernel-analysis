# Linux IOMMU 与 DMA 子系统深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`drivers/iommu/` | `kernel/dma/` | `include/linux/iommu.h`

---

## 目录

1. [IOMMU 概述：为什么需要 IOMMU](#1-iommu-概述为什么需要-iommu)
2. [IOMMU 硬件原理：IOVA 到物理地址映射与页表结构](#2-iommu-硬件原理iova-到物理地址映射与页表结构)
3. [Intel VT-d 与 AMD-Vi：两种实现的差异](#3-intel-vt-d-与-amd-vi两种实现的差异)
4. [Linux IOMMU 框架：iommu_ops、domain、group 概念](#4-linux-iommu-框架iommu_opsdomain-与-group-概念)
5. [DMA API 体系](#5-dma-api-体系)
6. [SWIOTLB：软件 IO TLB 与 Bounce Buffer](#6-swiotlb软件-io-tlb-与-bounce-buffer)
7. [IOMMU Group 与 VFIO：设备直通框架](#7-iommu-group-与-vfiodevice-passthrough-框架)
8. [DMA 调试：CONFIG_DMA_API_DEBUG](#8-dma-调试config_dma_api_debug)
9. [PCIe ATS/PRI：设备侧地址转换服务](#9-pcie-atspri设备侧地址转换服务)
10. [内存加密与 IOMMU：AMD SEV 与 Intel TDX 中的 DMA 保护](#10-内存加密与-iommuamd-sev-与-intel-tdx-中的-dma-保护)
11. [drivers/iommu/ 目录主要文件一览](#11-driversiommu-目录主要文件一览)
12. [ARM SMMU v3 深度分析](#12-arm-smmu-v3-深度分析)
13. [Intel VT-d 深度实现剖析](#13-intel-vt-d-深度实现剖析)
14. [IOVA 分配器：高性能地址空间管理](#14-iova-分配器高性能地址空间管理)
15. [DMA Coherent 内存分配：CMA 与 IOMMU 协作](#15-dma-coherent-内存分配cma-与-iommu-协作)
16. [io_pgtable 页表管理：arm_lpae_io_pgtable](#16-io_pgtable-页表管理arm_lpae_io_pgtable)
17. [dma-iommu.c：DMA-API 到 IOMMU 的胶水层](#17-dma-iommuc-dma-api-到-iommu-的胶水层)
18. [IOVA Flush Queue：延迟批量 TLB 失效机制](#18-iova-flush-queue延迟批量-tlb-失效机制)
19. [AMD-Vi 深度实现剖析](#19-amd-vi-深度实现剖析)
20. [SVA：共享虚拟地址空间](#20-sva共享虚拟地址空间)
21. [iommufd：新一代用户态 IOMMU 接口](#21-iommufd新一代用户态-iommu-接口)
22. [IOMMU 与电源管理、热插拔](#22-iommu-与电源管理热插拔)
23. [各架构 IOMMU 横向对比总结](#23-各架构-iommu-横向对比总结)

---

## 1. IOMMU 概述：为什么需要 IOMMU

### 1.1 背景：裸 DMA 的安全隐患

在没有 IOMMU 的系统中，设备（如网卡、GPU、NVMe 控制器）通过 DMA 直接访问物理内存。这带来两类根本性问题：

**问题一：DMA 攻击（DMA Attack）**

设备拥有完整的物理地址空间访问权限。一个受恶意固件污染的设备（甚至通过 Thunderbolt/PCIe 插入的外接设备）可以：
- 读取任意物理内存，窃取密钥、密码、内核数据；
- 覆写内核代码或数据，实现权限提升；
- 绕过操作系统的任何软件保护机制。

**问题二：地址空间不匹配**

早期 32 位设备（ISA/PCI 设备）只能寻址 24 位或 32 位地址空间（最大 4 GiB），无法访问 4 GiB 以上的物理内存，导致高地址 RAM 无法被这类设备用于 DMA。

### 1.2 IOMMU 的解决方案

IOMMU（Input/Output Memory Management Unit）是位于 CPU 与 PCIe/总线之间的硬件单元，提供：

1. **地址转换**：将设备发出的 I/O 虚拟地址（IOVA）翻译为物理地址（PA），与 CPU MMU 类似，但针对 DMA 流量；
2. **访问隔离**：每个设备（或设备组）拥有独立的页表，只能访问被明确授权的物理内存；
3. **DMA 攻击防护**：即使设备固件被攻陷，也只能访问其页表所允许的内存；
4. **32 位设备支持 64 位内存**：内核可将高地址内存映射到设备可寻址的 IOVA 空间。

```
  +------------------+       IOVA        +--------+      PA       +----------+
  |  PCIe Device     | ----------------> | IOMMU  | -----------> |  物理内存 |
  |  (NIC/GPU/NVMe)  |                   | 页表翻译|               |          |
  +------------------+                   +--------+               +----------+
                                              |
                                         访问控制
                                         (仅允许授权区域)
```

---

## 2. IOMMU 硬件原理：IOVA 到物理地址映射与页表结构

### 2.1 核心概念

| 概念 | 含义 |
|------|------|
| IOVA | I/O Virtual Address，设备发出的 DMA 地址 |
| PA   | Physical Address，实际物理内存地址 |
| IOTLB | I/O Translation Lookaside Buffer，IOMMU 的地址翻译缓存 |
| Domain | 一组共享同一套页表的设备集合 |

### 2.2 VT-d 页表结构（Intel）

Intel VT-d 采用多级页表，最高支持 5 级（57 位地址空间）。页表基地址写入 Context Table（上下文表），每个 PCIe 设备通过其 Bus:Device:Function（BDF）找到对应的 Context Entry，再找到页表根。

```
DMAR_RTADDR_REG（根表物理地址）
       |
       v
  Root Table（256 项，按 Bus 号索引）
       |
       v
  Context Table（256 项，按 Dev:Func 索引）
       |
       v
  SLPTE（Second-Level Page Table Entry）
  +------+------+------+------+------+
  | L4   | L3   | L2   | L1   |Offset|
  | 9bit | 9bit | 9bit | 9bit | 12bit|
  +------+------+------+------+------+
       |
       v
  物理地址
```

`drivers/iommu/intel/iommu.h` 中定义了 VT-d 专用页表项位：

```c
// drivers/iommu/intel/iommu.h: 44-55
#define DMA_PTE_READ        BIT_ULL(0)
#define DMA_PTE_WRITE       BIT_ULL(1)
#define DMA_PTE_LARGE_PAGE  BIT_ULL(7)
#define DMA_PTE_SNP         BIT_ULL(11)   // Snoop Control
```

寄存器布局（`iommu.h:68-100`）：

```
DMAR_VER_REG  0x00  版本
DMAR_CAP_REG  0x08  能力寄存器（支持的页大小、Domain 数等）
DMAR_ECAP_REG 0x10  扩展能力（ATS、PASID、嵌套翻译等）
DMAR_GCMD_REG 0x18  全局命令（启用翻译、刷新写缓冲等）
DMAR_RTADDR_REG 0x20  根表地址
DMAR_CCMD_REG 0x28  上下文缓存失效命令
DMAR_IOTLB    ecap_iotlb_offset()  IOTLB 寄存器
```

### 2.3 AMD-Vi 页表结构

AMD-Vi 使用设备表（Device Table，DTE），每个 PCIe 设备通过其 DeviceID 索引到一个 64 字节的 DTE 条目，DTE 包含页表根指针和控制位。

```
  Device Table（最多 65536 项）
  每项 64B，含：
  +----+--------+--------+-----+
  |V   |  DomID |  PTA   |Flags|
  +----+--------+--------+-----+
            |
            v
    IOMMU 页表（4/5 级，与 x86 页表结构相近）
```

`drivers/iommu/amd/iommu.c` 中可见 AMD-Vi 相关数据结构与 DTE 操作：

```c
// drivers/iommu/amd/iommu.c: 75-84
static void set_dte_entry(struct amd_iommu *iommu,
                          struct iommu_dev_data *dev_data,
                          phys_addr_t top_paddr, unsigned int top_level);
```

### 2.4 IOTLB 失效

映射更改后必须失效 IOTLB，否则设备可能使用旧的翻译。失效粒度：

- **全局失效**：清空所有条目（性能最差）；
- **Domain 级失效**（DSI）：只清空特定 Domain；
- **Page 级失效**（PSI）：只清空指定 IOVA 范围（最细粒度）。

`include/linux/iommu.h` 中定义了批量 IOTLB 收集结构，用于延迟聚合失效请求：

```c
// include/linux/iommu.h: 358-364
struct iommu_iotlb_gather {
    unsigned long   start;   // 待失效 IOVA 起始
    unsigned long   end;     // 待失效 IOVA 末端
    size_t          pgsize;
    struct iommu_pages_list freelist;
    bool            queued;  // 是否使用 flush queue
};
```

---

## 3. Intel VT-d 与 AMD-Vi：两种实现的差异

### 3.1 关键差异对比

| 特性 | Intel VT-d | AMD-Vi |
|------|------------|--------|
| 规范名称 | VT-d (Virtualization Technology for Directed I/O) | AMD-Vi / IOMMU v2 |
| 内核驱动 | `drivers/iommu/intel/` | `drivers/iommu/amd/` |
| 设备识别 | Root Table + Context Table（按 BDF） | Device Table（按 DeviceID，线性数组） |
| 页表格式 | 专用 SL/FL 页表（Second/First Level） | 类 x86 页表，可选 v1/v2 |
| PASID 支持 | Extended Context Entry（ECAP_PASID） | DTE PASID 表 |
| 嵌套翻译 | 二阶段翻译（First Level + Second Level） | Guest Translation + Host Translation |
| 中断重映射 | 支持（IRTA 寄存器） | 支持（Interrupt Remapping Table） |
| 脏页追踪 | 支持（Dirty Tracking） | 支持 |
| 命令队列 | Queued Invalidation (QI) | IOMMU Command Buffer |

### 3.2 Intel VT-d 的 Context Table 机制

每个 PCI 域（PCIe segment）对应一个 Root Table，Root Table 有 256 个条目（按 Bus 号索引）。每个 Root Entry 指向一个 Context Table，Context Table 有 256 个条目（按 Device:Function 索引）。

```c
// drivers/iommu/intel/iommu.c: 69-87
static phys_addr_t root_entry_lctp(struct root_entry *re)
{
    if (!(re->lo & 1))
        return 0;
    return re->lo & VTD_PAGE_MASK;  // Lower Context Table Pointer
}

static phys_addr_t root_entry_uctp(struct root_entry *re)
{
    if (!(re->hi & 1))
        return 0;
    return re->hi & VTD_PAGE_MASK;  // Upper Context Table Pointer
}
```

这里的 Lower/Upper 区分是因为某些设备支持"可扩展模式"（Scalable Mode），需要两个上下文表。

### 3.3 AMD-Vi 的 Protection Domain

AMD-Vi 最多支持 65536 个保护域（Protection Domain），每个域有唯一的 16 位 DomainID。域 ID 通过 IDA（`pdom_ids`）分配：

```c
// drivers/iommu/amd/iommu.c: 70
DEFINE_IDA(pdom_ids);  // AMD IOMMU 保护域 ID 分配器
```

AMD 使用 `amd_iommu_ops` 结构体导出统一 IOMMU ops 接口：

```c
// drivers/iommu/amd/iommu.c: 62
const struct iommu_ops amd_iommu_ops;
```

### 3.4 两者都使用的通用页表库

Linux 提供了通用 IO 页表库 `drivers/iommu/io-pgtable*.c`，AMD-Vi 的最新实现（`generic_pt`）基于此库，Intel 也在逐步向其迁移。

---

## 4. Linux IOMMU 框架：iommu_ops、domain 与 group 概念

### 4.1 整体架构

```
用户空间 (VFIO/iommufd)
     |
     v
+--------------------+
|   IOMMU 框架核心   |   drivers/iommu/iommu.c
|  iommu_group       |
|  iommu_domain      |
|  iommu_device      |
+--------------------+
     |
     v
+--------------------+    +--------------------+
|  Intel VT-d 驱动   |    |   AMD-Vi 驱动      |
|  drivers/iommu/    |    |   drivers/iommu/   |
|  intel/iommu.c     |    |   amd/iommu.c      |
+--------------------+    +--------------------+
     |                         |
     v                         v
  硬件 IOMMU                硬件 IOMMU
```

### 4.2 iommu_ops：驱动与框架的接口

`struct iommu_ops` 是 IOMMU 驱动向内核框架注册的操作集合，定义于 `include/linux/iommu.h:663-713`：

```c
struct iommu_ops {
    bool (*capable)(struct device *dev, enum iommu_cap);
    void *(*hw_info)(struct device *dev, u32 *length,
                     enum iommu_hw_info_type *type);

    // Domain 分配
    struct iommu_domain *(*domain_alloc_paging)(struct device *dev);
    struct iommu_domain *(*domain_alloc_sva)(struct device *dev,
                                              struct mm_struct *mm);
    struct iommu_domain *(*domain_alloc_nested)(...);

    // 设备探测与释放
    struct iommu_device *(*probe_device)(struct device *dev);
    void (*release_device)(struct device *dev);

    // Group 管理
    struct iommu_group *(*device_group)(struct device *dev);

    // 保留区域
    void (*get_resv_regions)(struct device *dev, struct list_head *list);

    // 默认 domain ops
    const struct iommu_domain_ops *default_domain_ops;
    struct module *owner;

    // 内置 domain（identity/blocked）
    struct iommu_domain *identity_domain;
    struct iommu_domain *blocked_domain;
};
```

### 4.3 iommu_domain：翻译域

Domain 是 IOMMU 的核心抽象，代表一套独立的地址翻译页表：

```c
// include/linux/iommu.h: 223-251
struct iommu_domain {
    unsigned type;                         // 域类型（见下表）
    const struct iommu_domain_ops *ops;    // 域操作集
    unsigned long pgsize_bitmap;           // 支持的页大小位图
    struct iommu_domain_geometry geometry; // IOVA 可寻址范围

    union {
        struct iommu_dma_cookie *iova_cookie; // DMA-API 使用
        struct iommufd_hw_pagetable *iommufd_hwpt; // iommufd 使用
        struct { iommu_fault_handler_t handler; void *handler_token; };
        struct { struct mm_struct *mm; int users; }; // SVA 使用
    };
};
```

**Domain 类型**（`iommu.h:211-221`）：

| 类型 | 值 | 含义 |
|------|----|------|
| `IOMMU_DOMAIN_BLOCKED` | 0 | 所有 DMA 被拒绝，用于隔离设备 |
| `IOMMU_DOMAIN_IDENTITY` | PT 位 | DMA 地址 = 物理地址（直通模式） |
| `IOMMU_DOMAIN_UNMANAGED` | PAGING 位 | 页表由用户（VFIO）管理 |
| `IOMMU_DOMAIN_DMA` | PAGING+DMA_API | DMA-API 管理，用于内核驱动 |
| `IOMMU_DOMAIN_DMA_FQ` | DMA+FQ | 同 DMA 但使用批量 TLB 刷新 |
| `IOMMU_DOMAIN_SVA` | SVA 位 | 共享进程虚拟地址空间 |

**Domain 操作集**（`iommu.h:753-782`）：

```c
struct iommu_domain_ops {
    int (*attach_dev)(struct iommu_domain *domain, struct device *dev,
                      struct iommu_domain *old);
    int (*map_pages)(struct iommu_domain *domain, unsigned long iova,
                     phys_addr_t paddr, size_t pgsize, size_t pgcount,
                     int prot, gfp_t gfp, size_t *mapped);
    size_t (*unmap_pages)(...);
    void (*flush_iotlb_all)(struct iommu_domain *domain);
    void (*iotlb_sync)(struct iommu_domain *domain, ...);
    phys_addr_t (*iova_to_phys)(struct iommu_domain *domain, dma_addr_t iova);
    bool (*enforce_cache_coherency)(struct iommu_domain *domain);
    void (*free)(struct iommu_domain *domain);
};
```

### 4.4 iommu_group：设备隔离单元

IOMMU group 是不可进一步分割的隔离单元——同一 group 内的设备共享 DMA 地址空间，必须一起分配给同一虚拟机或驱动。

```c
// drivers/iommu/iommu.c: 52-73
struct iommu_group {
    struct kobject kobj;
    struct list_head devices;       // 组内设备链表
    struct xarray pasid_array;      // PASID 数组
    struct mutex mutex;
    int id;                         // 组 ID（sysfs 显示）
    struct iommu_domain *default_domain; // 默认翻译域
    struct iommu_domain *domain;    // 当前活跃域
};
```

**为什么 PCIe 设备常常独占一个 group？**

因为 PCIe ACS（Access Control Services）可以阻止 peer-to-peer DMA，使得 IOMMU 能够独立控制每个设备。若设备之间共享同一 PCIe switch 且不支持 ACS，则它们必须在同一 group。

### 4.5 iommu_device：IOMMU 硬件实例

```c
// include/linux/iommu.h: 794-802
struct iommu_device {
    struct list_head list;          // 全局 IOMMU 设备列表
    const struct iommu_ops *ops;   // 该硬件实例的 ops
    struct fwnode_handle *fwnode;
    struct device *dev;
    struct iommu_group *singleton_group;
    u32 max_pasids;
    bool ready;
};
```

驱动通过 `iommu_device_register()` 将硬件实例注册到框架（`iommu.c:267`），框架会遍历所有已知总线，为每个设备调用 `probe_device()` 进行关联。

### 4.6 初始化流程

```
subsys_initcall(iommu_subsys_init)          // iommu.c:206
     |
     +-- 确定默认 domain 类型
     |    内存加密开启时强制使用翻译模式     // iommu.c:216-219
     |    cc_platform_has(CC_ATTR_MEM_ENCRYPT)
     |
     +-- 为各总线注册 iommu_bus_notifier
          |
          v
     设备添加时触发:
     iommu_bus_notifier
          --> iommu_probe_device()
               --> ops->probe_device()
               --> iommu_group_get_for_dev()
               --> iommu_setup_default_domain()
```

### 4.7 Domain 类型选择逻辑

```
iommu_subsys_init()
    |
    +-- CONFIG_IOMMU_DEFAULT_PASSTHROUGH?
    |       是 --> IDENTITY domain (设备直通访问物理地址)
    |       否 --> DMA domain (启用地址翻译)
    |
    +-- iommu_dma_strict?
            是 --> IOMMU_DOMAIN_DMA (每次 unmap 立即刷新 IOTLB)
            否 --> IOMMU_DOMAIN_DMA_FQ (批量延迟刷新，性能更好)
```

---

## 5. DMA API 体系

### 5.1 DMA 地址类型

Linux 中涉及三种地址：

```
CPU 视角            IOMMU             设备视角
物理地址 (PA)  <--> 翻译   <-->  DMA 地址 / IOVA (dma_addr_t)
虚拟地址 (VA)
```

`dma_addr_t` 是设备 DMA 地址，不能直接用 CPU 解引用。

### 5.2 DMA 数据方向

```c
// include/linux/dma-direction.h
enum dma_data_direction {
    DMA_BIDIRECTIONAL = 0,  // 双向（最保守，总需 cache 同步）
    DMA_TO_DEVICE     = 1,  // CPU -> 设备（数据已在内存，设备读）
    DMA_FROM_DEVICE   = 2,  // 设备 -> CPU（设备写，CPU 读）
    DMA_NONE          = 3,  // 调试用，标记错误
};
```

方向直接影响 SWIOTLB bounce buffer 的数据拷贝策略和 cache 同步操作。

### 5.3 Streaming DMA（流式 DMA）

流式 DMA 用于一次性或短期映射，是最常用的 DMA 方式：

**单缓冲区映射**（`include/linux/dma-mapping.h:144-148`）：

```c
// 驱动调用示例：
dma_addr_t dma_handle = dma_map_single(dev, buf, size, DMA_TO_DEVICE);
// ... 启动 DMA 传输 ...
dma_unmap_single(dev, dma_handle, size, DMA_TO_DEVICE);
```

实际实现路径（`kernel/dma/mapping.c:167-181`）：

```c
dma_addr_t dma_map_phys(struct device *dev, phys_addr_t phys, size_t size,
        enum dma_data_direction dir, unsigned long attrs)
{
    if (dma_map_direct(dev, ops))            // 无 IOMMU 直接映射
        addr = dma_direct_map_phys(...);
    else if (use_dma_iommu(dev))             // IOMMU 映射
        addr = iommu_dma_map_phys(...);
    else if (ops->map_phys)                  // 平台自定义
        addr = ops->map_phys(...);
    ...
}
```

**Scatter-Gather 映射**（`kernel/dma/mapping.c:230-260`）：

```c
unsigned int dma_map_sg_attrs(struct device *dev, struct scatterlist *sg,
        int nents, enum dma_data_direction dir, unsigned long attrs)
{
    if (dma_map_direct(dev, ops) || arch_dma_map_sg_direct(dev, sg, nents))
        ents = dma_direct_map_sg(...);
    else if (use_dma_iommu(dev))
        ents = iommu_dma_map_sg(...);   // IOMMU 可合并不连续物理页
    else
        ents = ops->map_sg(...);
    ...
}
```

IOMMU 的重要优势：分散的物理页可以映射到 IOVA 中的**连续地址**，设备看到的是连续空间，减少传输描述符数量。

### 5.4 Coherent DMA（一致性 DMA）

一致性 DMA 分配 CPU 和设备都可同时访问的内存，无需手动 cache 同步：

```c
// include/linux/dma-mapping.h:164-167
void *dma_alloc_attrs(struct device *dev, size_t size,
        dma_addr_t *dma_handle, gfp_t flag, unsigned long attrs);
void dma_free_attrs(struct device *dev, size_t size, void *cpu_addr,
        dma_addr_t dma_handle, unsigned long attrs);

// 便利宏：
#define dma_alloc_coherent(dev, size, dma_handle, gfp) \
    dma_alloc_attrs(dev, size, dma_handle, gfp, 0)
```

**实现策略**：
- 若 CPU/设备自然一致（如 x86 PCIe）：分配普通内存，标记 uncached 或 write-combining；
- 若不一致（如某些 ARM 平台）：分配 non-cacheable 内存；
- 在 IOMMU 存在时：通过 `dma-iommu.c` 分配并建立 IOMMU 映射。

### 5.5 DMA 属性（DMA Attributes）

`include/linux/dma-mapping.h` 定义了多个属性标志，影响映射行为：

| 属性 | 位 | 说明 |
|------|-----|------|
| `DMA_ATTR_WEAK_ORDERING` | 1 | 允许读写重排（提升性能） |
| `DMA_ATTR_WRITE_COMBINE` | 2 | 写合并，降低延迟 |
| `DMA_ATTR_NO_KERNEL_MAPPING` | 4 | 不建立内核虚拟地址映射 |
| `DMA_ATTR_SKIP_CPU_SYNC` | 5 | 跳过 CPU cache 同步 |
| `DMA_ATTR_FORCE_CONTIGUOUS` | 6 | 强制分配物理连续内存 |
| `DMA_ATTR_NO_WARN` | 8 | 抑制分配失败警告 |
| `DMA_ATTR_PRIVILEGED` | 9 | 仅高权限级别可访问 |
| `DMA_ATTR_MMIO` | 10 | MMIO 区域（非普通内存） |
| `DMA_ATTR_CPU_CACHE_CLEAN` | 11 | CPU 不会污染 cache line |

### 5.6 DMA 操作分发路径总览

```
dma_map_single(dev, buf, size, dir)
     |
     v
dma_map_phys(dev, phys, size, dir, attrs)
     |
     +-- dma_map_direct() == true?
     |        --> dma_direct_map_phys()   [无 IOMMU，直接映射]
     |
     +-- use_dma_iommu(dev) == true?
     |        --> iommu_dma_map_phys()    [IOMMU 翻译映射]
     |             |
     |             +-- iova_alloc()       [分配 IOVA 地址]
     |             +-- iommu_map()        [建立页表映射]
     |             +-- iotlb_sync_map()   [同步 IOTLB]
     |
     +-- ops->map_phys()                  [平台自定义]
```

### 5.7 DMA 同步操作

对于非一致性平台，必须在 CPU 与设备之间显式同步：

```c
// CPU 准备数据后，让设备看到
dma_sync_single_for_device(dev, dma_addr, size, DMA_TO_DEVICE);

// 设备写完后，让 CPU 看到最新数据
dma_sync_single_for_cpu(dev, dma_addr, size, DMA_FROM_DEVICE);
```

实现路径（`kernel/dma/mapping.c:368-401`）同样根据是否使用 IOMMU 分发到不同实现。

---

## 6. SWIOTLB：软件 IO TLB 与 Bounce Buffer

### 6.1 什么是 SWIOTLB

SWIOTLB（Software Input/Output Translation Lookaside Buffer）是 Linux 内核的纯软件 DMA 地址转换机制，不依赖硬件 IOMMU。其核心是 **bounce buffer**（跳转缓冲区）机制：

```
        原始缓冲区（高地址，设备无法访问）
        +---------------------------------+
        | 数据                            |
        +---------------------------------+
               |  memcpy (DMA 前)
               v
        Bounce Buffer（低地址，设备可访问）
        +---------------------------------+
        | 数据副本                        |
        +---------------------------------+
               |  设备 DMA 读写
               v
               |  memcpy (DMA 后)
               v
        原始缓冲区（数据更新）
```

### 6.2 适用场景

1. **32 位 DMA 地址限制**：设备只能寻址 4 GiB 以内，但数据在更高地址；
2. **内存加密（AMD SEV / Intel TDX）**：设备不可访问加密内存，需要在未加密的 bounce buffer 中传输；
3. **无硬件 IOMMU 的平台**：仍需要 DMA 地址到物理地址的软件转换；
4. **调试模式**（`swiotlb=force`）：强制所有 DMA 通过 bounce buffer，检测驱动行为。

### 6.3 数据结构

```c
// kernel/dma/swiotlb.c: 73-78
struct io_tlb_slot {
    phys_addr_t orig_addr;    // 原始缓冲区物理地址
    size_t alloc_size;        // 已分配大小
    unsigned short list;      // 从该索引开始的连续空闲 slot 数
    unsigned short pad_slots; // 对齐填充 slot 数
};

// kernel/dma/swiotlb.c: 113-117
struct io_tlb_area {
    unsigned long used;       // 已用 slot 数
    unsigned int index;       // 下次搜索起始位置
    spinlock_t lock;          // 保护 used/index
};
```

SWIOTLB 内存池由 `io_tlb_default_mem` 管理，默认大小 64 MiB（`IO_TLB_DEFAULT_SIZE`），分为多个区域（area）以减少锁竞争（每个 CPU 倾向于访问自己的 area）。

### 6.4 初始化

```c
// kernel/dma/swiotlb.c: 418-421
void __init swiotlb_init(bool addressing_limit, unsigned int flags)
{
    swiotlb_init_remap(addressing_limit, flags, NULL);
}
```

内核启动时，若检测到寻址限制（`addressing_limit=true`）或强制模式，则从低地址物理内存（`memblock_alloc_low`）分配 bounce buffer 池：

```c
// kernel/dma/swiotlb.c: 327-331
if (flags & SWIOTLB_ANY)
    tlb = memblock_alloc(bytes, PAGE_SIZE);      // 任意地址
else
    tlb = memblock_alloc_low(bytes, PAGE_SIZE);  // 低地址（默认）
```

### 6.5 Bounce 流程

**DMA 映射（TO_DEVICE）**：

```c
// kernel/dma/swiotlb.c: 1574-1601
dma_addr_t swiotlb_map(struct device *dev, phys_addr_t paddr, size_t size,
        enum dma_data_direction dir, unsigned long attrs)
{
    // 1. 在 bounce buffer 池中分配 slot
    swiotlb_addr = swiotlb_tbl_map_single(dev, paddr, size, 0, dir, attrs);

    // 2. 将原始数据复制到 bounce buffer
    //    (swiotlb_bounce -> memcpy from orig_addr to tlb_addr)

    // 3. 返回 bounce buffer 的 DMA 地址（可被设备访问）
    dma_addr = phys_to_dma_unencrypted(dev, swiotlb_addr);
    return dma_addr;
}
```

**DMA 解映射（FROM_DEVICE）**：

```c
// kernel/dma/swiotlb.c: 857-920
static void swiotlb_bounce(struct device *dev, phys_addr_t tlb_addr, size_t size,
                           enum dma_data_direction dir, struct io_tlb_pool *mem)
{
    phys_addr_t orig_addr = mem->slots[index].orig_addr;
    ...
    if (dir == DMA_TO_DEVICE)
        memcpy(vaddr, phys_to_virt(orig_addr), size); // orig -> bounce
    else
        memcpy(phys_to_virt(orig_addr), vaddr, size); // bounce -> orig
}
```

### 6.6 SWIOTLB 与内存加密

当 AMD SEV 或 Intel TDX 激活时，设备 DMA 必须通过未加密内存（否则设备读到的是密文）。内核在此场景下会：

1. 将 SWIOTLB bounce buffer 标记为未加密（`set_memory_decrypted`）；
2. 所有 DMA 通过 bounce buffer 进行。

```c
// kernel/dma/swiotlb.c: 264
set_memory_decrypted((unsigned long)mem->vaddr, bytes >> PAGE_SHIFT);

// kernel/dma/swiotlb.c: 1386-1387
if (cc_platform_has(CC_ATTR_MEM_ENCRYPT))
    pr_warn_once("Memory encryption is active and system is using DMA bounce buffers\n");
```

### 6.7 内核命令行参数

```
swiotlb=<nslabs>[,<nareas>][,force|noforce]

# 示例：
swiotlb=65536          # 设置 slot 数（1 slot = 2KiB）
swiotlb=65536,8        # 8 个 area
swiotlb=force          # 强制所有 DMA 使用 bounce buffer
swiotlb=noforce        # 禁用 SWIOTLB
```

---

## 7. IOMMU Group 与 VFIO：Device Passthrough 框架

### 7.1 设备直通的需求

虚拟化场景（KVM/QEMU）中，需要将物理设备直接分配给虚拟机（Guest）。这要求：

1. 设备的 DMA 访问由 Guest 的 GPA（Guest Physical Address）空间管理；
2. 主机内核不能被 Guest 通过 DMA 攻击；
3. 设备中断可以直接注入 Guest vCPU。

### 7.2 IOMMU Group 与安全边界

```
物理机                                    虚拟机 (Guest)
+----------------------------------+     +----------------+
|  Group 0:  GPU                   |     |  vGPU          |
|  Group 1:  NVMe SSD              | --> |  vNVMe         |
|  Group 2:  NIC (eth0)            |     |  vNIC          |
|  Group 3:  NIC (eth1) + Audio    |     |  无法独立分配! |
+----------------------------------+     +----------------+
        |
        | IOMMU 保护: Group 1 只能访问
        |             分配给它的物理内存范围
        v
   IOMMU 页表（guest 内存的 GPA->HPA 映射）
```

同一 group 的设备必须一起分配，因为它们在硬件上无法相互隔离。

### 7.3 VFIO 框架

VFIO（Virtual Function I/O）是 Linux 提供的用户态设备访问框架，构建于 IOMMU group 之上。

```
+------------------+
|  QEMU / 用户程序  |
+------------------+
         |  /dev/vfio/N (IOMMU group)
         |  /dev/vfio/vfio (容器)
         v
+------------------+
|   VFIO 框架核心   |   drivers/vfio/
|   vfio_main.c    |
|   group.c        |
|   container.c    |
+------------------+
         |
         v
+------------------+    +------------------+
|  VFIO PCI 驱动   |    |  iommufd         |
|  drivers/vfio/   |    |  (新一代 IOMMU   |
|  pci/            |    |   用户态接口)    |
+------------------+    +------------------+
         |
         v
   IOMMU Domain (UNMANAGED)
   设备 DMA 由 QEMU 管理
```

### 7.4 vfio_device 结构

```c
// include/linux/vfio.h: 38-82
struct vfio_device {
    struct device *dev;
    const struct vfio_device_ops *ops;    // 设备操作集
    const struct vfio_migration_ops *mig_ops; // 迁移操作（热迁移）
    struct kvm *kvm;                       // 关联的 KVM 实例
    unsigned int index;
    struct iommufd_access *iommufd_access;
    struct iommufd_device *iommufd_device; // iommufd 绑定
};
```

### 7.5 vfio_device_ops：设备操作集

```c
// include/linux/vfio.h: 116-...
struct vfio_device_ops {
    char *name;
    int  (*init)(struct vfio_device *vdev);
    void (*release)(struct vfio_device *vdev);
    int  (*bind_iommufd)(struct vfio_device *vdev, ...);
    int  (*attach_ioas)(struct vfio_device *vdev, ...);   // 绑定 IOVA 空间
    int  (*open_device)(struct vfio_device *vdev);
    void (*close_device)(struct vfio_device *vdev);
    long (*ioctl)(struct vfio_device *vdev, unsigned int cmd, ...);
    int  (*mmap)(struct vfio_device *vdev, struct vm_area_struct *vma);
    void (*dma_unmap)(struct vfio_device *vdev, u64 iova, u64 length);
};
```

### 7.6 设备直通完整流程

```
1. 用户解绑原生驱动（echo vfio-pci > /sys/bus/pci/devices/.../driver_override）
2. 绑定 vfio-pci 驱动
3. QEMU 打开 /dev/vfio/vfio（容器）
4. QEMU 打开 /dev/vfio/<group_id>（group）
5. QEMU 将 group 加入容器：VFIO_GROUP_SET_CONTAINER ioctl
6. QEMU 设置 IOMMU 类型：VFIO_SET_IOMMU ioctl
7. QEMU 映射 Guest 物理内存到 IOMMU：VFIO_IOMMU_MAP_DMA ioctl
     --> iommu_map(domain, guest_pa, host_pa, size, READ|WRITE)
8. Guest 运行，设备 DMA 地址 = Guest PA
     --> IOMMU 翻译 Guest PA -> Host PA -> 真实物理内存
9. 设备中断通过 KVM irqfd 直接注入 Guest vCPU
```

### 7.7 iommufd：新一代用户态 IOMMU 接口

iommufd（`drivers/iommu/iommufd/`）是比 VFIO type1 更现代的用户态 IOMMU 管理接口，支持：

- 独立于 VFIO group 的 IOMMU 域管理；
- 嵌套翻译（Guest OS 管理自己的页表，嵌套在 Host 的 Stage-2 上）；
- 脏页追踪（用于热迁移）；
- 更细粒度的权限控制。

---

## 8. DMA 调试：CONFIG_DMA_API_DEBUG

### 8.1 概述

`CONFIG_DMA_API_DEBUG` 开启后，内核为每次 DMA 映射维护一个调试跟踪表，用于检测：

- 映射未释放（泄漏）；
- 双重释放（double unmap）；
- 映射大小不匹配；
- 未检查 `dma_mapping_error()`；
- 非法地址或方向参数。

### 8.2 核心数据结构

```c
// kernel/dma/debug.c: 70-86
struct dma_debug_entry {
    struct list_head list;
    struct device    *dev;
    u64              dev_addr;       // DMA 地址
    u64              size;           // 映射大小
    int              type;           // single/sg/coherent/...
    int              direction;      // DMA_TO_DEVICE 等
    int              sg_call_ents;   // map_sg 时的 nents
    int              sg_mapped_ents; // 实际映射的 nents
    phys_addr_t      paddr;          // 物理地址
    enum map_err_types map_err_type; // 是否已检查错误
    bool             is_cache_clean;
    unsigned int     stack_len;
    unsigned long    stack_entries[5]; // 调用栈（backtrace）
};
```

### 8.3 调试信息组织

调试条目存储在哈希表中（`dma_entry_hash`，16384 个桶）。调试表预分配 65536 个条目（`PREALLOC_DMA_DEBUG_ENTRIES`），防止调试检测本身分配内存失败。

```
  dma_map_single() 调用
         |
         v
  debug_dma_map_single()    // dma-mapping.h 中的 debug wrapper
         |
         v
  add_dma_entry()            // 加入哈希表
  保存: dev, dma_addr, size, direction, backtrace
         |
  ...设备使用中...
         |
  dma_unmap_single() 调用
         |
         v
  debug_dma_unmap_single()
         |
         v
  check_unmap()              // 验证 addr/size/direction 匹配
  remove_dma_entry()         // 从哈希表删除
```

### 8.4 检测到的错误类型

| 错误 | 触发条件 |
|------|----------|
| `DMA-API: device driver frees DMA memory with wrong size` | unmap size != map size |
| `DMA-API: device driver frees DMA memory with wrong direction` | direction 不匹配 |
| `DMA-API: device driver failed to check map error` | 未调用 `dma_mapping_error()` |
| `DMA-API: device driver has pending DMA allocations` | 设备卸载时仍有未释放映射 |
| `DMA-API: overflow detected` | 访问超出映射范围（需配合 KASAN） |

### 8.5 使用方法

```bash
# 内核启动参数
dma_debug=on
dma_debug_entries=131072   # 增大条目池

# 运行时 debugfs 接口
/sys/kernel/debug/dma-api/
  ├── disabled        # 读写：禁用/启用调试
  ├── error_count     # 检测到的错误数
  ├── num_errors      # 显示错误次数上限
  └── dump            # 导出当前所有映射
```

---

## 9. PCIe ATS/PRI：设备侧地址转换服务

### 9.1 背景

传统 IOMMU 模型中，内核负责维护设备的 IOVA 映射。但对于高性能设备（如 GPU、智能网卡、RDMA 网卡），设备希望直接访问进程虚拟地址空间（SVA, Shared Virtual Addressing），避免提前 pin 内存和建立映射的开销。

为此，PCIe 定义了三个相关特性：

### 9.2 ATS（Address Translation Service）

ATS 允许 PCIe 设备缓存 IOMMU 翻译结果，在设备侧建立自己的 TLB（Device-IOTLB）：

```
设备发出 ATS 翻译请求 (IOVA) --> IOMMU 翻译 --> 返回 PA + 权限
设备缓存翻译结果
下次访问同一 IOVA --> 直接使用缓存，无需 IOMMU 干预（降低延迟）
```

`include/linux/pci-ats.h` 提供了 ATS 管理接口：

```c
// include/linux/pci-ats.h: 9-14
bool pci_ats_supported(struct pci_dev *dev);    // 设备是否支持 ATS
int  pci_enable_ats(struct pci_dev *dev, int ps);  // 启用 ATS（ps=页大小）
int  pci_prepare_ats(struct pci_dev *dev, int ps); // 准备 ATS（不激活）
void pci_disable_ats(struct pci_dev *dev);
int  pci_ats_queue_depth(struct pci_dev *dev);     // 设备 TLB 深度
int  pci_ats_page_aligned(struct pci_dev *dev);    // 是否页对齐模式
```

IOMMU 驱动在需要失效 IOTLB 时，也必须同时发送 ATS 失效请求（Device-IOTLB Invalidation）到设备，确保设备缓存的翻译也被清除。

### 9.3 PRI（Page Request Interface）

PRI 与按需分页（On-Demand Paging）配合，当设备访问的 IOVA 尚未建立映射时，设备可以发出页请求（Page Request）而非直接报错：

```
设备访问 IOVA (无映射)
     |
     v
设备发出 Page Request --> IOMMU 转发给内核
     |
     v
内核处理（建立映射/分配物理页）
     |
     v
内核发送 Page Response --> 设备继续 DMA
```

`include/linux/pci-ats.h:30-38`：

```c
#ifdef CONFIG_PCI_PRI
int  pci_enable_pri(struct pci_dev *pdev, u32 reqs);
void pci_disable_pri(struct pci_dev *pdev);
int  pci_reset_pri(struct pci_dev *pdev);
bool pci_pri_supported(struct pci_dev *pdev);
#endif
```

内核侧的页请求处理由 `drivers/iommu/io-pgfault.c` 实现，相关数据结构在 `include/linux/iommu.h` 中定义：

```c
// include/linux/iommu.h: 151-155
struct iopf_queue {
    struct workqueue_struct *wq;    // 工作队列（异步处理页故障）
    struct list_head devices;
    struct mutex lock;
};
```

### 9.4 PASID（Process Address Space ID）

PASID 允许单个 PCIe 设备同时参与多个进程的地址空间（每个进程分配一个 PASID），是 SVA 的硬件基础：

```c
// include/linux/pci-ats.h: 41-56
int  pci_enable_pasid(struct pci_dev *pdev, int features);
void pci_disable_pasid(struct pci_dev *pdev);
int  pci_max_pasids(struct pci_dev *pdev);    // 设备支持的最大 PASID 数
```

---

## 10. 内存加密与 IOMMU：AMD SEV 与 Intel TDX 中的 DMA 保护

### 10.1 内存加密的基本概念

AMD SEV（Secure Encrypted Virtualization）和 Intel TDX（Trust Domain Extensions）都提供基于硬件的内存加密：Guest 内存自动加密，VMM（Hypervisor）无法读取明文。

```
          加密内存 (C-bit=1)            未加密内存 (C-bit=0)
+----------------------------------+  +---------------------------+
|  Guest 代码/数据（自动加密）       |  |  SWIOTLB Bounce Buffer    |
|  对 VMM/设备不可读                 |  |  对设备可见               |
+----------------------------------+  +---------------------------+
         ^                                     ^
         |                                     |
    CPU MMU 访问                        设备 DMA 访问
```

### 10.2 对 DMA 的影响

当内存加密激活时，标准 DMA 流程面临问题：

- 设备读取加密内存得到的是密文，无法正确处理；
- 设备写入的数据若落到加密区域，会被 CPU 误解为密文。

**解决方案**：

1. **强制使用 SWIOTLB**：所有 DMA 通过未加密的 bounce buffer 进行；
2. **IOMMU passthrough 禁用**：`iommu.c:216-219` 中检测内存加密时自动切换到翻译模式。

```c
// drivers/iommu/iommu.c: 216-219
if (iommu_default_passthrough() && cc_platform_has(CC_ATTR_MEM_ENCRYPT)) {
    pr_info("Memory encryption detected - Disabling default IOMMU Passthrough\n");
    iommu_set_default_translated(false);
}
```

### 10.3 phys_to_dma_unencrypted()

内核提供专用函数将物理地址转换为"未加密"的 DMA 地址（清除加密 C-bit）：

```c
// kernel/dma/swiotlb.c: 1587
dma_addr = phys_to_dma_unencrypted(dev, swiotlb_addr);
```

这确保 SWIOTLB bounce buffer 的 DMA 地址不带加密位，设备可以正常访问。

### 10.4 SWIOTLB 与内存加密的初始化

AMD SEV 等场景需要更大的 SWIOTLB 池（因为更多 DMA 需要经过 bounce buffer）：

```c
// kernel/dma/swiotlb.c: 210-225
void __init swiotlb_adjust_size(unsigned long size)
{
    // 仅在未通过命令行指定 swiotlb 大小时生效
    if (default_nslabs != IO_TLB_DEFAULT_SIZE >> IO_TLB_SHIFT)
        return;
    ...
    pr_info("SWIOTLB bounce buffer size adjusted to %luMB", size >> 20);
}
```

架构代码（如 `arch/x86/kernel/sev.c`）会调用此函数扩大 SWIOTLB 池。

### 10.5 Intel TDX 的 IOMMU 增强

TDX 引入了 DMAR（DMA Remapping）的进一步增强：

- TDX 模块维护 Secure EPT，控制哪些内存页可被设备 DMA 访问；
- 设备必须通过经 TDX 认证的内存区域进行 DMA；
- IOMMU 与 TDX 模块协同验证 DMA 请求的合法性。

### 10.6 数据流对比

```
普通情况:
Driver --> dma_map_single() --> IOMMU map --> 设备 DMA 直接读写物理内存

内存加密情况:
Driver --> dma_map_single()
              |
              v
         dma_direct_map_phys()
              |
              +-- 地址可被设备访问? 是 --> phys_to_dma_unencrypted()
              +-- 需要 bounce?      是 --> swiotlb_map()
                                              |
                                              v
                                     找 bounce buffer slot
                                     memcpy (加密内存 -> 未加密 bounce)
                                     返回 bounce buffer 的 DMA 地址
```

---

## 11. drivers/iommu/ 目录主要文件一览

### 11.1 核心框架

| 文件 | 功能 |
|------|------|
| `iommu.c` | IOMMU 框架核心：group/domain/device 管理、DMA API 分发 |
| `iommu-priv.h` | 框架内部私有接口 |
| `dma-iommu.c` | DMA API 到 IOMMU 的胶水层（`iommu_dma_map_*` 实现） |
| `dma-iommu.h` | `dma-iommu.c` 内部接口 |
| `iova.c` | IOVA 地址空间分配器（红黑树 + 缓存） |
| `io-pgfault.c` | IO Page Fault / PRI 处理 |
| `iommu-sva.c` | SVA（Shared Virtual Addressing）实现 |
| `iommu-pages.c` | IOMMU 页表内存分配（专用分配器） |
| `iommu-sysfs.c` | `/sys/bus/.../iommu_group` 等 sysfs 接口 |
| `iommu-debugfs.c` | debugfs 接口 |
| `iommu-traces.c` | tracepoint 定义 |
| `irq_remapping.c` | 中断重映射框架 |

### 11.2 页表库

| 文件 | 功能 |
|------|------|
| `io-pgtable.c` | 通用 IO 页表框架（策略模式，支持多种格式） |
| `io-pgtable-arm.c` | ARMv8 LPAE/Stage-2 页表 |
| `io-pgtable-arm-v7s.c` | ARMv7 Short-descriptor 页表 |
| `io-pgtable-dart.c` | Apple DART IOMMU 页表 |
| `generic_pt/` | 新一代通用页表库（AMD-Vi 正在迁移） |

### 11.3 Intel VT-d（`intel/`）

| 文件 | 功能 |
|------|------|
| `intel/iommu.c` | Intel VT-d 主驱动（Domain、Context Table、Root Table 管理） |
| `intel/iommu.h` | VT-d 寄存器定义、数据结构 |
| `intel/dmar.c` | DMAR ACPI 表解析 |
| `intel/pasid.c` | PASID 表管理（SVM/SVA 支持） |
| `intel/nested.c` | 嵌套翻译（Guest IOMMU 支持） |
| `intel/svm.c` | SVM（Shared Virtual Memory）实现 |
| `intel/prq.c` | Page Request Queue 处理（PRI） |
| `intel/cache.c` | IOTLB/Device-IOTLB 缓存管理 |
| `intel/perf.c` | VT-d 性能监控 |

### 11.4 AMD-Vi（`amd/`）

| 文件 | 功能（AMD-Vi 目录） |
|------|------|
| `amd/iommu.c` | AMD-Vi 主驱动（DTE、命令缓冲区、翻译域） |
| `amd/iommu_init.c` | AMD-Vi 硬件初始化 |
| `amd/iommu_v2.c` | AMD-Vi v2（SVM 支持） |
| `amd/pasid.c` | PASID 管理 |

### 11.5 其他平台驱动

| 文件 | 平台 |
|------|------|
| `apple-dart.c` | Apple Silicon DART IOMMU |
| `arm/` | ARM SMMU v1/v2/v3 |
| `virtio-iommu.c` | VirtIO IOMMU（虚拟化场景） |
| `s390-iommu.c` | IBM s390 架构 |
| `rockchip-iommu.c` | Rockchip SoC |
| `tegra-smmu.c` | NVIDIA Tegra |
| `exynos-iommu.c` | Samsung Exynos |
| `hyperv-iommu.c` | Microsoft Hyper-V 虚拟 IOMMU |
| `iommufd/` | 用户态 IOMMU 接口（新一代 VFIO 后端） |
| `riscv/` | RISC-V IOMMU 支持 |

### 11.6 kernel/dma/ 核心文件

| 文件 | 功能 |
|------|------|
| `kernel/dma/mapping.c` | DMA API 顶层分发（`dma_map_*`、`dma_alloc_*`） |
| `kernel/dma/direct.c` | 直接 DMA 实现（无 IOMMU，物理地址直接使用） |
| `kernel/dma/swiotlb.c` | SWIOTLB Bounce Buffer 实现 |
| `kernel/dma/coherent.c` | Coherent DMA 内存池管理 |
| `kernel/dma/pool.c` | DMA 内存预留池（用于加密场景） |
| `kernel/dma/debug.c` | DMA API 调试（`CONFIG_DMA_API_DEBUG`） |
| `kernel/dma/contiguous.c` | CMA（Contiguous Memory Allocator）DMA 支持 |
| `kernel/dma/remap.c` | DMA 内存重映射（ioremap 相关） |

---

## 12. ARM SMMU v3 深度分析

### 12.1 SMMU v3 概述与架构定位

ARM SMMUv3（System Memory Management Unit version 3）是 ARM 架构上对应于 Intel VT-d 的 IOMMU 硬件规范，广泛应用于 ARM 服务器（如 Ampere Altra、AWS Graviton、Neoverse 系列）以及各类 SoC 中。

SMMUv3 相比前代 SMMU v1/v2 的主要改进：
- 支持 48/52 位地址空间（VA/PA）；
- 基于命令队列（Command Queue）的异步控制接口；
- 支持 PASID（SubStream ID）、ATS、PRI 等现代特性；
- 支持嵌套翻译（Stage-1 + Stage-2）；
- 支持 MSI 中断（EVTQ/GERROR/PRIQ）；
- 支持硬件脏页追踪（HA/HD bits）。

内核驱动位于 `drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c`，头文件 `arm-smmu-v3.h` 定义了所有寄存器和数据结构。

### 12.2 MMIO 寄存器布局

SMMUv3 的寄存器空间分为 Page 0 和 Page 1（当 `PAGE0_REGS_ONLY` 选项设置时只使用 Page 0）：

```
SMMU MMIO 基址
+-----+----------------------------------+----------------------------+
| 偏移 | 寄存器名                         | 功能                       |
+-----+----------------------------------+----------------------------+
| 0x00 | ARM_SMMU_IDR0                   | 特性标志（S1/S2/ATS/PRI等）|
| 0x04 | ARM_SMMU_IDR1                   | 队列/表大小限制            |
| 0x0c | ARM_SMMU_IDR3                   | FWB/RIL/BBM 支持           |
| 0x14 | ARM_SMMU_IDR5                   | 页粒度/OAS/VAX             |
| 0x20 | ARM_SMMU_CR0                    | 全局控制（SMMUEN 等）      |
| 0x24 | ARM_SMMU_CR0ACK                 | CR0 写确认                 |
| 0x44 | ARM_SMMU_GBPA                   | 全局旁路/中止配置          |
| 0x50 | ARM_SMMU_IRQ_CTRL               | 中断使能                   |
| 0x60 | ARM_SMMU_GERROR                 | 全局错误状态               |
| 0x80 | ARM_SMMU_STRTAB_BASE            | Stream Table 基地址        |
| 0x88 | ARM_SMMU_STRTAB_BASE_CFG        | Stream Table 格式/大小     |
| 0x90 | ARM_SMMU_CMDQ_BASE              | 命令队列基地址             |
| 0x98 | ARM_SMMU_CMDQ_PROD              | 命令队列生产者指针         |
| 0x9c | ARM_SMMU_CMDQ_CONS              | 命令队列消费者指针         |
| 0xa0 | ARM_SMMU_EVTQ_BASE              | 事件队列基地址             |
| 0xc0 | ARM_SMMU_PRIQ_BASE              | PRI 队列基地址             |
+-----+----------------------------------+----------------------------+
```

寄存器定义位于 `drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h:22-172`。

### 12.3 Stream Table（流表）结构

SMMUv3 使用 Stream Table 将设备标识符（StreamID，即 PCIe RID）映射到对应的翻译配置（STE，Stream Table Entry）。

**两级流表结构**（当 `IDR0_ST_LVL == IDR0_ST_LVL_2LVL` 时）：

```
STRTAB_BASE 寄存器
    |
    v
+---------------------------+
| L1 Stream Table           |
| (最多 131072 个 L1 项)     |
| 每项 8B，含 L2PTR          |
+---------------------------+
    |  (通过 SID 高位索引)
    v
+---------------------------+
| L2 Stream Table           |
| (256 个 STE，每页覆盖      |
|  一个 PCIe 总线号)         |
+---------------------------+
    |  (通过 SID 低位索引)
    v
+---------------------------+
| STE（Stream Table Entry） |
| 64 字节（8 个 u64）        |
| 含配置模式、页表指针等     |
+---------------------------+
```

STE 配置模式（`STRTAB_STE_0_CFG` 字段，`arm-smmu-v3.h:244-249`）：

| 值 | 名称 | 含义 |
|----|------|------|
| 0 | `ABORT` | 所有事务被中止 |
| 4 | `BYPASS` | 绕过翻译（直通） |
| 5 | `S1_TRANS` | 仅 Stage-1 翻译 |
| 6 | `S2_TRANS` | 仅 Stage-2 翻译 |
| 7 | `NESTED` | 嵌套翻译（S1+S2） |

数据结构定义（`arm-smmu-v3.h:219-226`）：

```c
// drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h: 219-226
#define STRTAB_STE_DWORDS  8

struct arm_smmu_ste {
    __le64 data[STRTAB_STE_DWORDS];
};

#define STRTAB_NUM_L2_STES  (1 << STRTAB_SPLIT)   // 256
struct arm_smmu_strtab_l2 {
    struct arm_smmu_ste stes[STRTAB_NUM_L2_STES];
};
```

### 12.4 Context Descriptor（上下文描述符）

对于 Stage-1 翻译，每个 STE 指向一个 Context Descriptor Table（CDT），CDT 中每个 CD 条目对应一个 SSID（SubStreamID / PASID），描述该上下文的 Stage-1 页表配置。

```
STE（S1_TRANS 模式）
    |
    v
+---------------------------+
| CD Table（上下文描述符表） |
| 线性表或两级表             |
+---------------------------+
    |  (通过 SSID 索引)
    v
+---------------------------+
| CD（Context Descriptor）  |
| 64 字节（8 个 u64）        |
| 含 TTB0（页表基址）、ASID  |
| TCR 配置（T0SZ/TG0 等）   |
+---------------------------+
    |
    v
  Stage-1 页表（与 CPU 页表格式相同）
```

CD 结构关键字段（`arm-smmu-v3.h:348-370`）：

```c
// drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h: 348-370
#define CTXDESC_CD_0_TCR_T0SZ    GENMASK_ULL(5, 0)    // IOVA 大小
#define CTXDESC_CD_0_TCR_TG0     GENMASK_ULL(7, 6)    // 粒度（4K/16K/64K）
#define CTXDESC_CD_0_TCR_IRGN0   GENMASK_ULL(9, 8)    // 内层缓存策略
#define CTXDESC_CD_0_TCR_ORGN0   GENMASK_ULL(11, 10)  // 外层缓存策略
#define CTXDESC_CD_0_TCR_SH0     GENMASK_ULL(13, 12)  // 共享性
#define CTXDESC_CD_0_V           (1UL << 31)           // 有效位
#define CTXDESC_CD_0_AA64        (1UL << 41)           // AArch64 模式
#define CTXDESC_CD_0_ASID        GENMASK_ULL(63, 48)   // ASID
#define CTXDESC_CD_1_TTB0_MASK   GENMASK_ULL(51, 4)    // 页表基地址
```

### 12.5 Command Queue（命令队列）

SMMUv3 通过命令队列进行异步控制，驱动将命令写入队列，SMMU 硬件依次执行。

**命令队列结构**（循环缓冲区，生产者/消费者指针模型）：

```
CMDQ_PROD  生产者指针（驱动写入）
CMDQ_CONS  消费者指针（硬件更新）

  +----+----+----+----+----+----+----+----+
  | C0 | C1 | C2 | C3 | .. | .. | Cn |.. |
  +----+----+----+----+----+----+----+----+
              ^              ^
              |              |
            CONS           PROD
          (已处理)        (下次写入)
```

队列指针结构（`arm-smmu-v3.h:594-608`）：

```c
// drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h: 594-608
struct arm_smmu_ll_queue {
    union {
        u64 val;
        struct {
            u32 prod;   // 生产者指针（含 wrap bit）
            u32 cons;   // 消费者指针
        };
        struct {
            atomic_t prod;
            atomic_t cons;
        } atomic;
        u8 __pad[SMP_CACHE_BYTES];
    } ____cacheline_aligned_in_smp;
    u32 max_n_shift;   // 队列容量 = 1 << max_n_shift
};
```

**主要命令类型**（`arm-smmu-v3.h:523-591`）：

| 命令 | opcode | 功能 |
|------|--------|------|
| `CMDQ_OP_PREFETCH_CFG` | 0x1 | 预取 STE 配置 |
| `CMDQ_OP_CFGI_STE` | 0x3 | 使 STE 缓存失效 |
| `CMDQ_OP_CFGI_ALL` | 0x4 | 全局 STE 缓存失效 |
| `CMDQ_OP_CFGI_CD` | 0x5 | 使 CD 缓存失效 |
| `CMDQ_OP_TLBI_NH_VA` | 0x12 | TLBI 虚拟地址（NH = Non-Hypervisor） |
| `CMDQ_OP_TLBI_S12_VMALL` | 0x28 | 失效整个 VM 的 S1+S2 TLB |
| `CMDQ_OP_TLBI_S2_IPA` | 0x2a | 失效 Stage-2 IPA 范围 |
| `CMDQ_OP_ATC_INV` | 0x40 | 失效设备 ATC 缓存 |
| `CMDQ_OP_PRI_RESP` | 0x41 | 响应 PRI 页请求 |
| `CMDQ_OP_CMD_SYNC` | 0x46 | 同步屏障（等待前面命令完成） |

命令构建函数（`arm-smmu-v3.c:269-400`）：

```c
// drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c: 269
static int arm_smmu_cmdq_build_cmd(u64 *cmd, struct arm_smmu_cmdq_ent *ent)
{
    memset(cmd, 0, 1 << CMDQ_ENT_SZ_SHIFT);
    cmd[0] |= FIELD_PREP(CMDQ_0_OP, ent->opcode);

    switch (ent->opcode) {
    case CMDQ_OP_TLBI_NH_VA:
        cmd[0] |= FIELD_PREP(CMDQ_TLBI_0_VMID, ent->tlbi.vmid);
        cmd[0] |= FIELD_PREP(CMDQ_TLBI_0_ASID, ent->tlbi.asid);
        cmd[1] |= FIELD_PREP(CMDQ_TLBI_1_LEAF, ent->tlbi.leaf);
        cmd[1] |= ent->tlbi.addr & CMDQ_TLBI_1_VA_MASK;
        break;
    case CMDQ_OP_ATC_INV:
        cmd[0] |= FIELD_PREP(CMDQ_ATC_0_SID, ent->atc.sid);
        cmd[1] |= FIELD_PREP(CMDQ_ATC_1_SIZE, ent->atc.size);
        cmd[1] |= ent->atc.addr & CMDQ_ATC_1_ADDR_MASK;
        break;
    ...
    }
}
```

### 12.6 Event Queue（事件队列）

SMMU 通过事件队列向驱动报告故障（翻译错误、权限错误等）：

```c
// drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h: 457-484
#define EVT_ID_TRANSLATION_FAULT    0x10   // 翻译故障（地址无映射）
#define EVT_ID_ADDR_SIZE_FAULT      0x11   // 地址大小越界
#define EVT_ID_ACCESS_FAULT         0x12   // 访问权限故障
#define EVT_ID_PERMISSION_FAULT     0x13   // 页权限不允许

#define EVTQ_0_SID      GENMASK_ULL(63, 32)  // 故障设备的 StreamID
#define EVTQ_2_ADDR     GENMASK_ULL(63, 0)   // 故障地址
```

错误字符串定义（`arm-smmu-v3.c:87-100`）：

```c
// drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c: 87-100
static const char * const event_str[] = {
    [EVT_ID_BAD_STREAMID_CONFIG] = "C_BAD_STREAMID",
    [EVT_ID_STE_FETCH_FAULT]     = "F_STE_FETCH",
    [EVT_ID_BAD_STE_CONFIG]      = "C_BAD_STE",
    [EVT_ID_TRANSLATION_FAULT]   = "F_TRANSLATION",
    [EVT_ID_ADDR_SIZE_FAULT]     = "F_ADDR_SIZE",
    [EVT_ID_ACCESS_FAULT]        = "F_ACCESS",
    [EVT_ID_PERMISSION_FAULT]    = "F_PERMISSION",
};
```

### 12.7 arm_smmu_device：SMMU 实例主结构

```c
// drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h: 737-799
struct arm_smmu_device {
    struct device         *dev;
    void __iomem          *base;     // Page 0 寄存器基址
    void __iomem          *page1;    // Page 1 寄存器基址

    u32                    features; // 特性位图（见下表）
    u32                    options;  // 驱动选项

    struct arm_smmu_cmdq   cmdq;     // 命令队列
    struct arm_smmu_evtq   evtq;     // 事件队列
    struct arm_smmu_priq   priq;     // PRI 队列

    unsigned long          oas;      // 物理地址位数
    unsigned long          pgsize_bitmap;

    unsigned int           asid_bits;
    unsigned int           vmid_bits;
    struct ida             vmid_map;
    unsigned int           ssid_bits;  // PASID 位数
    unsigned int           sid_bits;   // StreamID 位数

    struct arm_smmu_strtab_cfg strtab_cfg;  // Stream Table 配置
};
```

**特性位图**（`arm-smmu-v3.h:745-770`）：

| 位 | 宏名 | 含义 |
|----|------|------|
| 0 | `FEAT_2_LVL_STRTAB` | 支持两级流表 |
| 4 | `FEAT_PRI` | 支持 PRI |
| 5 | `FEAT_ATS` | 支持 ATS |
| 7 | `FEAT_MSI` | 支持 MSI 中断 |
| 8 | `FEAT_COHERENCY` | 页表 walk 硬件一致性 |
| 9 | `FEAT_TRANS_S1` | 支持 Stage-1 翻译 |
| 10 | `FEAT_TRANS_S2` | 支持 Stage-2 翻译 |
| 17 | `FEAT_SVA` | 支持 SVA |
| 19 | `FEAT_NESTING` | 支持嵌套翻译 |
| 21 | `FEAT_HA` | 硬件 Access 标志 |
| 22 | `FEAT_HD` | 硬件 Dirty 追踪 |

### 12.8 SMMU v3 翻译流程（Stage-2，虚拟化场景）

```
Guest 设备发出 DMA（使用 GPA，即 Guest Physical Address）
     |
     v
SMMU Stage-2 翻译
     |
     +-- 查询 STE（通过 StreamID）
     |       STE.S2 fields: VMID, VTTBR（S2 页表基址）
     |
     v
Stage-2 页表 walk（IPA -> HPA）
     |  IPA = Intermediate Physical Address = GPA
     |  HPA = Host Physical Address
     v
输出物理地址 HPA
     |
     v
内存控制器（访问真实物理内存）
```

对于嵌套翻译（NESTED 模式）：Guest OS 的页表作为 Stage-1（VA->IPA），Host 的 S2 页表（IPA->HPA）叠加在上面，两次翻译在硬件中流水线化执行。

### 12.9 SMMU v3 初始化流程

```
arm_smmu_device_probe()                    // platform/ACPI probe
     |
     +-- arm_smmu_device_hw_probe()        // 读取 IDR 寄存器
     |       检测特性、OAS、页粒度等
     |
     +-- arm_smmu_init_structures()        // 分配队列和流表内存
     |       arm_smmu_init_queues()        // 分配 CMDQ/EVTQ/PRIQ
     |       arm_smmu_init_strtab()        // 分配 Stream Table
     |
     +-- arm_smmu_device_reset()           // 写入配置寄存器
     |       写 STRTAB_BASE/STRTAB_BASE_CFG
     |       写 CMDQ_BASE/EVTQ_BASE/PRIQ_BASE
     |       写 CR0（使能 SMMU）
     |
     +-- iommu_device_register()           // 向 IOMMU 框架注册
```

---

## 13. Intel VT-d 深度实现剖析

### 13.1 DMAR ACPI 表解析

Intel VT-d 的硬件拓扑信息通过 ACPI DMAR 表（DMA Remapping Reporting Table）暴露给软件。内核在 `drivers/iommu/intel/dmar.c` 中解析此表：

```
DMAR 表结构:
+---------------------------+
| DMAR Header               |
+---------------------------+
| DRHD (DMA Remapping HW)   |  -- 描述一个 VT-d 硬件单元
|   base_addr               |     及其管辖的设备
|   segment                 |
|   devices[]               |
+---------------------------+
| RMRR (Reserved Memory)    |  -- 设备必须能访问的保留内存区域
|   base_addr, end_addr     |     （如显卡 BIOS framebuffer）
|   devices[]               |
+---------------------------+
| ATSR (ATS Capability)     |  -- 支持 ATS 的 Root Port 列表
+---------------------------+
| SATC (SoC ATC)            |  -- SoC 集成 ATS 控制器
+---------------------------+
```

内核数据结构（`drivers/iommu/intel/iommu.c:164-188`）：

```c
// drivers/iommu/intel/iommu.c: 164-188
struct dmar_rmrr_unit {
    struct list_head list;
    struct acpi_dmar_header *hdr;
    u64  base_address;    // RMRR 起始地址
    u64  end_address;     // RMRR 结束地址
    struct dmar_dev_scope *devices;
    int  devices_cnt;
};

struct dmar_atsr_unit {
    struct list_head list;
    struct acpi_dmar_header *hdr;
    struct dmar_dev_scope *devices;
    int  devices_cnt;
    u8   include_all:1;   // 是否包含所有 Root Port
};
```

### 13.2 intel_iommu 主结构

```
struct intel_iommu {
    void __iomem *reg;           // MMIO 寄存器基址
    u64  cap;                    // 能力寄存器值（CAP_REG）
    u64  ecap;                   // 扩展能力寄存器值（ECAP_REG）

    struct root_entry *root_entry;   // 根表（256 项）
    spinlock_t lock;

    struct rb_root device_rbtree;    // BDF -> device_domain_info 红黑树
    spinlock_t device_rbtree_lock;

    int  node;                   // NUMA 节点
    u32  flags;                  // VTD_FLAG_*
    ...
};
```

设备查找通过红黑树加速（`drivers/iommu/intel/iommu.c:89-137`）：

```c
// drivers/iommu/intel/iommu.c: 124-137
struct device *device_rbtree_find(struct intel_iommu *iommu, u16 rid)
{
    struct device_domain_info *info = NULL;
    struct rb_node *node;
    unsigned long flags;

    spin_lock_irqsave(&iommu->device_rbtree_lock, flags);
    node = rb_find(&rid, &iommu->device_rbtree, device_rid_cmp_key);
    if (node)
        info = rb_entry(node, struct device_domain_info, node);
    spin_unlock_irqrestore(&iommu->device_rbtree_lock, flags);
    return info ? info->dev : NULL;
}
```

### 13.3 Context Table 的访问与分配

上下文条目通过 `iommu_context_addr()` 函数获取，支持按需懒分配：

```c
// drivers/iommu/intel/iommu.c: 341-381
struct context_entry *iommu_context_addr(struct intel_iommu *iommu,
                                          u8 bus, u8 devfn, int alloc)
{
    struct root_entry *root = &iommu->root_entry[bus];
    struct context_entry *context;
    u64 *entry;

    entry = &root->lo;
    if (sm_supported(iommu)) {   // Scalable Mode: 使用 hi/lo 分离
        if (devfn >= 0x80) {
            devfn -= 0x80;
            entry = &root->hi;
        }
        devfn *= 2;
    }
    if (*entry & 1)
        context = phys_to_virt(*entry & VTD_PAGE_MASK);
    else {
        if (!alloc) return NULL;
        // 按需分配 4K Context Table 页
        context = iommu_alloc_pages_node_sz(iommu->node,
                                             GFP_ATOMIC, SZ_4K);
        ...
        *entry = phy_addr | 1;
    }
    return &context[devfn];
}
```

### 13.4 VT-d 地址宽度计算

VT-d 支持不同的 Guest Address Width（GAW），内核通过 CAP 寄存器的 SAGAW 字段确定支持的页表级数：

```c
// drivers/iommu/intel/iommu.c: 285-333
static unsigned long __iommu_calculate_sagaw(struct intel_iommu *iommu)
{
    unsigned long fl_sagaw, sl_sagaw;
    // First Level（FL）支持 4 级（39 位）和 5 级（48 位）
    fl_sagaw = BIT(2) | (cap_fl5lp_support(iommu->cap) ? BIT(3) : 0);
    // Second Level（SL）从 CAP.SAGAW 字段读取
    sl_sagaw = cap_sagaw(iommu->cap);

    if (!sm_supported(iommu) || !ecap_flts(iommu->ecap))
        return sl_sagaw;
    if (!ecap_slts(iommu->ecap))
        return fl_sagaw;
    return fl_sagaw & sl_sagaw;
}
```

默认地址宽度为 57 位（`DEFAULT_DOMAIN_ADDRESS_WIDTH = 57`，`iommu.c:46`），对应 5 级页表（LA57）。

### 13.5 VT-d Scalable Mode（可扩展模式）

可扩展模式（SM）通过 `intel_iommu_sm` 内核参数控制（`iommu.c:200`）：

```c
int intel_iommu_sm = IS_ENABLED(CONFIG_INTEL_IOMMU_SCALABLE_MODE_DEFAULT_ON);
```

SM 模式相比传统模式的主要扩展：
- 支持 First Level 页表（与 CPU 页表格式相同，便于 SVM/SVA）；
- 支持 PASID 扩展上下文；
- 每个设备可有多个独立的地址空间（每个 PASID 一个）；
- 支持嵌套翻译。

启用路径：`intel_iommu=sm_on` 内核命令行参数（`iommu.c:258-262`）。

### 13.6 Queued Invalidation（队列化失效）

Intel VT-d 的 QI（Queued Invalidation）机制允许批量提交失效请求，提高效率：

```
内核写入 QI 描述符到 Invalidation Queue (IQ) 缓冲区
     |
     v
更新 IQ Tail 寄存器（DMAR_IQT_REG）
     |
     v
VT-d 硬件异步处理队列
     |
     v
处理完成后更新 IQ Head（DMAR_IQH_REG）
可选：生成完成中断
```

主要失效描述符类型：
- **CC_INV_DESC**：Context Cache 失效（指定 BDF）；
- **IOTLB_INV_DESC**：IOTLB 失效（全局/Domain/Page 级）；
- **DEV_IOTLB_INV_DESC**：Device-IOTLB（ATS）失效；
- **IEC_INV_DESC**：中断条目缓存失效；
- **WAIT_DESC**：等待屏障（写入内存并可选触发中断）。

---

## 14. IOVA 分配器：高性能地址空间管理

### 14.1 IOVA 域（iova_domain）概述

每个使用 IOMMU 翻译的设备拥有一个 `iova_domain`，管理该设备的 IOVA 地址空间。核心数据结构定义于 `include/linux/iova.h`：

```c
struct iova_domain {
    spinlock_t    iova_rbtree_lock;  // 保护红黑树
    struct rb_root rbroot;           // 已分配 IOVA 的红黑树
    struct rb_node *cached_node;     // 上次分配节点缓存（64 位地址）
    struct rb_node *cached32_node;   // 上次分配节点缓存（32 位地址）
    unsigned long  granule;          // 最小分配粒度（通常为 PAGE_SIZE）
    unsigned long  start_pfn;        // 地址空间起始页帧
    unsigned long  dma_32bit_pfn;    // 32 位 DMA 边界
    unsigned long  max32_alloc_size; // 32 位空间最大可分配块
    struct iova    anchor;           // 哨兵节点（pfn_lo=pfn_hi=IOVA_ANCHOR）
    struct iova_rcache *rcaches;     // Per-CPU Magazine 缓存
};
```

### 14.2 红黑树分配算法

IOVA 分配采用**从高地址向低地址**的首次适应（First Fit Decreasing）策略，通过红黑树维护已分配区间：

```
IOVA 地址空间（从低到高）：
[start_pfn]               [dma_32bit_pfn]            [IOVA_ANCHOR]
     |-- 32 位 IOVA 区域 --|-- 64 位 IOVA 区域 ---|--- 哨兵 ---|

红黑树节点（按 pfn_lo 排序）：
                    anchor (IOVA_ANCHOR)
                   /
            [区间3]
           /       \
       [区间1]    [区间4]
           \
           [区间2]
```

核心分配函数（`drivers/iommu/iova.c:164-223`）：

```c
// drivers/iommu/iova.c: 164
static int __alloc_and_insert_iova_range(struct iova_domain *iovad,
        unsigned long size, unsigned long limit_pfn,
        struct iova *new, bool size_aligned)
{
    // 从 limit_pfn 向下搜索空闲区间
    curr = __get_cached_rbnode(iovad, limit_pfn);  // 从缓存节点开始
    do {
        high_pfn = min(high_pfn, curr_iova->pfn_lo);
        new_pfn = (high_pfn - size) & align_mask;
        prev = curr;
        curr = rb_prev(curr);
        curr_iova = to_iova(curr);
    } while (curr && new_pfn <= curr_iova->pfn_hi && new_pfn >= low_pfn);
    ...
}
```

`cached_node` 机制显著减少了搜索路径：大多数连续分配可以直接从上次分配位置附近开始，避免遍历整棵树。

### 14.3 IOVA Magazine 缓存（iova_rcache）

为了在高并发场景下避免红黑树锁竞争，IOVA 分配器借鉴了 Solaris VMem Magazine 机制（`iova.c:552-712`）：

```
iova_rcache 结构（每个大小类 6 种：1/2/4/8/16/32 页）：
+---------------------------+
| iova_rcache               |
|   lock                    |
|   depot（杂志仓库）       |  -- 全局满杂志池
|   depot_size              |
|   cpu_rcaches（per-CPU）  |  -- 每 CPU 两本杂志
+---------------------------+
         |
         v
+-------------------------+   +-------------------------+
| iova_cpu_rcache (CPU 0) |   | iova_cpu_rcache (CPU 1) |
|   loaded  (当前杂志)     |   |   loaded                |
|   prev    (备用杂志)     |   |   prev                  |
+-------------------------+   +-------------------------+
         |
         v
+----------------------+
| iova_magazine        |
|   size = 127         |   -- 固定 127 个 PFN slot（使 sizeof = 1024B）
|   pfns[127]          |   -- 存储已释放的 IOVA PFN
+----------------------+
```

```c
// drivers/iommu/iova.c: 566-576
#define IOVA_MAG_SIZE 127   // 127 个 slot，使结构体大小恰好为 1024B

struct iova_magazine {
    union {
        unsigned long size;      // 当前存储的 PFN 数量
        struct iova_magazine *next;  // 在 depot 链表中使用
    };
    unsigned long pfns[IOVA_MAG_SIZE];
};
```

**分配流程**（快路径）：

```
alloc_iova_fast()
     |
     +-- 1. 尝试从 per-CPU loaded 杂志弹出（无锁）
     |
     +-- 2. loaded 为空？交换 loaded 和 prev
     |
     +-- 3. prev 也为空？从 depot 取一本满杂志
     |
     +-- 4. depot 也为空？回落到红黑树分配（alloc_iova）
```

**释放流程**（快路径）：

```
free_iova_fast()
     |
     +-- 1. 向 per-CPU loaded 杂志压入 PFN（无锁）
     |
     +-- 2. loaded 已满？将 prev 送入 depot，prev = loaded，loaded = 新空杂志
     |
     +-- 3. depot 过大？延迟工作函数清理（iova_depot_work_func）
```

Depot 清理定时器（`iova.c:695-711`）：

```c
// drivers/iommu/iova.c: 695
static void iova_depot_work_func(struct work_struct *work)
{
    struct iova_rcache *rcache = container_of(work, typeof(*rcache), work.work);
    struct iova_magazine *mag = NULL;

    spin_lock_irqsave(&rcache->lock, flags);
    if (rcache->depot_size > num_online_cpus())
        mag = iova_depot_pop(rcache);  // 超出 CPU 数量则回收
    spin_unlock_irqrestore(&rcache->lock, flags);

    if (mag) {
        iova_magazine_free_pfns(mag, rcache->iovad);
        iova_magazine_free(mag);
        schedule_delayed_work(&rcache->work, IOVA_DEPOT_DELAY);  // 100ms 后再检查
    }
}
```

### 14.4 init_iova_domain 初始化

```c
// drivers/iommu/iova.c: 38-59
void init_iova_domain(struct iova_domain *iovad, unsigned long granule,
        unsigned long start_pfn)
{
    BUG_ON((granule > PAGE_SIZE) || !is_power_of_2(granule));

    spin_lock_init(&iovad->iova_rbtree_lock);
    iovad->rbroot = RB_ROOT;
    iovad->cached_node = &iovad->anchor.node;
    iovad->cached32_node = &iovad->anchor.node;
    iovad->granule = granule;
    iovad->start_pfn = start_pfn;
    iovad->dma_32bit_pfn = 1UL << (32 - iova_shift(iovad));  // 4GiB 边界
    iovad->max32_alloc_size = iovad->dma_32bit_pfn;
    // 插入哨兵节点（确保树不为空，简化查找逻辑）
    iovad->anchor.pfn_lo = iovad->anchor.pfn_hi = IOVA_ANCHOR;
    rb_link_node(&iovad->anchor.node, NULL, &iovad->rbroot.rb_node);
    rb_insert_color(&iovad->anchor.node, &iovad->rbroot);
}
```

### 14.5 reserve_iova：保留固定地址范围

某些设备有固定的 IOVA 保留需求（如 MSI 地址、RMRR 区域），通过 `reserve_iova` 在红黑树中预占这些范围，防止被正常分配使用：

```c
// drivers/iommu/iova.c: 514-549
struct iova *reserve_iova(struct iova_domain *iovad,
        unsigned long pfn_lo, unsigned long pfn_hi)
{
    // 在红黑树中遍历，合并重叠区间
    for (node = rb_first(&iovad->rbroot); node; node = rb_next(node)) {
        if (__is_range_overlap(node, pfn_lo, pfn_hi)) {
            iova = to_iova(node);
            __adjust_overlap_range(iova, &pfn_lo, &pfn_hi);
            ...
        }
    }
    iova = __insert_new_range(iovad, pfn_lo, pfn_hi);
    ...
}
```

---

## 15. DMA Coherent 内存分配：CMA 与 IOMMU 协作

### 15.1 CMA（Contiguous Memory Allocator）概述

CMA 是 Linux 内核的物理连续内存分配器，用于满足设备需要物理连续 DMA 内存的需求（无 IOMMU 时）。CMA 区域在启动时通过 `memblock` 预留，运行时可被页分配器用作可迁移页（避免碎片化），在 DMA 分配时将其迁移走后归还给设备使用。

```
物理内存布局：
+-------------+----------+-------------+----------+
| 普通内存     | CMA 区域 |  普通内存    | CMA 区域 |
| (可自由使用) | (预留)   | (可自由使用) | (预留)   |
+-------------+----------+-------------+----------+
              ^
              通常作为可迁移页使用（减少碎片）
              DMA 分配时迁移页 + 返还连续块
```

### 15.2 DMA Coherent 与 IOMMU 的协作

当设备拥有 IOMMU 时，`dma_alloc_coherent` 的工作流程发生变化：

```
有 IOMMU：
dma_alloc_coherent(dev, size, &dma_handle, gfp)
     |
     v
iommu_dma_alloc()                   // drivers/iommu/dma-iommu.c
     |
     +-- 分配物理页（不需要物理连续）
     |       alloc_pages() × N       // 可以是分散的物理页
     |
     +-- 分配连续 IOVA
     |       alloc_iova_fast()
     |
     +-- 建立 IOMMU 映射
     |       iommu_map_sg()          // 将分散物理页映射到连续 IOVA
     |
     +-- 建立内核虚拟地址映射
     |       vmap(pages, n, ...)
     |
     +-- 返回内核虚拟地址 + DMA 地址（IOVA）

无 IOMMU（使用 CMA）：
dma_alloc_coherent(dev, size, &dma_handle, gfp)
     |
     v
dma_direct_alloc()                  // kernel/dma/direct.c
     |
     +-- 分配物理连续内存
     |       cma_alloc() / alloc_pages(GFP_DMA)
     |
     +-- 返回物理地址作为 DMA 地址
```

IOMMU 的重要优势体现：**有 IOMMU 时无需物理连续内存**，大幅降低了内存碎片压力。

### 15.3 DMA 预留内存池（DMA Pool）

`kernel/dma/pool.c` 实现了专为加密场景（SEV/TDX）设计的 DMA 内存预留池：

```c
// kernel/dma/pool.c
// 预留未加密的 DMA 内存池，供 swiotlb bounce buffer 使用
// 通过 dma_make_coherent_pool() 在引导阶段初始化
```

内存池策略：
- 在引导阶段从低地址预留一块未加密内存；
- 运行时通过内存池分配器（`gen_pool`）管理；
- 专用于无法使用加密内存的 DMA 场景。

### 15.4 Force Contiguous 属性

当驱动传入 `DMA_ATTR_FORCE_CONTIGUOUS` 时，即使有 IOMMU，也强制分配物理连续内存：

```c
// 典型使用场景：视频编解码器需要大块连续内存供硬件直接访问
dma_alloc_attrs(dev, size, &dma_handle, GFP_KERNEL,
                DMA_ATTR_FORCE_CONTIGUOUS);
```

此时 `iommu_dma_alloc` 会调用 `dma_alloc_contiguous()` 尝试 CMA 分配，而非普通分散页。

---

## 16. io_pgtable 页表管理：arm_lpae_io_pgtable

### 16.1 io_pgtable 框架概述

`drivers/iommu/io-pgtable.c` 提供了通用的 IO 页表框架，使用**策略模式**支持多种页表格式：

```c
// drivers/iommu/io-pgtable.c: 16-31
static const struct io_pgtable_init_fns *
io_pgtable_init_table[IO_PGTABLE_NUM_FMTS] = {
    [ARM_32_LPAE_S1] = &io_pgtable_arm_32_lpae_s1_init_fns,  // ARMv7 LPAE Stage-1
    [ARM_32_LPAE_S2] = &io_pgtable_arm_32_lpae_s2_init_fns,  // ARMv7 LPAE Stage-2
    [ARM_64_LPAE_S1] = &io_pgtable_arm_64_lpae_s1_init_fns,  // ARMv8 LPAE Stage-1
    [ARM_64_LPAE_S2] = &io_pgtable_arm_64_lpae_s2_init_fns,  // ARMv8 LPAE Stage-2
    [ARM_MALI_LPAE]  = &io_pgtable_arm_mali_lpae_init_fns,   // ARM Mali GPU
    [APPLE_DART]     = &io_pgtable_apple_dart_init_fns,      // Apple DART
    [ARM_V7S]        = &io_pgtable_arm_v7s_init_fns,         // ARMv7 Short-desc
};
```

统一的分配/释放接口（`io-pgtable.c:53-97`）：

```c
struct io_pgtable_ops *alloc_io_pgtable_ops(enum io_pgtable_fmt fmt,
                                             struct io_pgtable_cfg *cfg,
                                             void *cookie)
{
    fns = io_pgtable_init_table[fmt];
    iop = fns->alloc(cfg, cookie);   // 格式特定的初始化
    iop->fmt    = fmt;
    iop->cookie = cookie;
    iop->cfg    = *cfg;
    return &iop->ops;
}
```

### 16.2 arm_lpae_io_pgtable：ARMv8 LPAE 实现

`drivers/iommu/io-pgtable-arm.c` 实现了 ARM LPAE（Large Physical Address Extension）格式的 IO 页表，与 ARMv8 CPU 页表格式相同（但用于 IO 访问控制）。

**主要数据结构**（`io-pgtable-arm.c:157-165`）：

```c
// drivers/iommu/io-pgtable-arm.c: 157-165
struct arm_lpae_io_pgtable {
    struct io_pgtable iop;      // 嵌入基础结构

    int   pgd_bits;             // 顶级页目录位数
    int   start_level;          // 起始级别（0/1/2/3）
    int   bits_per_level;       // 每级索引位数（通常 9，对应 4K 粒度）

    void *pgd;                  // 顶级页目录虚拟地址
};

typedef u64 arm_lpae_iopte;     // 页表项类型
```

**页表项位定义**（`io-pgtable-arm.c:66-117`）：

```c
// drivers/iommu/io-pgtable-arm.c: 66-117
// 通用位
#define ARM_LPAE_PTE_TYPE_BLOCK   1   // 块映射（大页）
#define ARM_LPAE_PTE_TYPE_TABLE   3   // 下级页表指针
#define ARM_LPAE_PTE_TYPE_PAGE    3   // 叶级页映射
#define ARM_LPAE_PTE_ADDR_MASK    GENMASK_ULL(47, 12)   // 物理地址位

// 访问控制位
#define ARM_LPAE_PTE_AF           (1ULL << 10)  // Access Flag
#define ARM_LPAE_PTE_SH_IS        (3ULL << 8)   // Inner Shareable
#define ARM_LPAE_PTE_VALID        (1ULL << 0)   // 有效位

// Stage-1 位
#define ARM_LPAE_PTE_AP_RDONLY    (1ULL << 7)   // 只读
#define ARM_LPAE_PTE_AP_UNPRIV    (1ULL << 6)   // 非特权访问
#define ARM_LPAE_PTE_DBM          (1ULL << 51)  // Dirty Bit Management

// Stage-2 位
#define ARM_LPAE_PTE_HAP_READ     (1ULL << 6)   // 读权限
#define ARM_LPAE_PTE_HAP_WRITE    (2ULL << 6)   // 写权限
#define ARM_LPAE_PTE_MEMATTR_OIWB (0xfULL << 2) // Normal Inner/Outer WB
```

### 16.3 LPAE 级别计算宏

```c
// drivers/iommu/io-pgtable-arm.c: 40-64
// 计算第 l 级页表的地址偏移量
#define ARM_LPAE_LVL_SHIFT(l, d)  \
    (((ARM_LPAE_MAX_LEVELS - (l)) * (d)->bits_per_level) + \
     ilog2(sizeof(arm_lpae_iopte)))

// 第 l 级能映射的块大小
#define ARM_LPAE_BLOCK_SIZE(l, d)  (1ULL << ARM_LPAE_LVL_SHIFT(l, d))

// 虚拟地址在第 l 级的索引
#define ARM_LPAE_LVL_IDX(a, l, d) \
    (((u64)(a) >> ARM_LPAE_LVL_SHIFT(l, d)) & \
     ((1 << ((d)->bits_per_level + ARM_LPAE_PGD_IDX(l, d))) - 1))
```

**4K 粒度、48 位地址空间的级别布局**：

```
虚拟地址（48 位）：
+-------+-------+-------+-------+--------+
| L0[9] | L1[9] | L2[9] | L3[9] | Off[12]|
+-------+-------+-------+-------+--------+
   47:39   38:30   29:21   20:12    11:0

Level 0: 512 GB per entry
Level 1: 1 GB per entry  (可作为 Block entry)
Level 2: 2 MB per entry  (可作为 Block entry)
Level 3: 4 KB per entry  (Page entry)
```

### 16.4 页表项的物理地址编码

对于 64K 粒度页表，物理地址编码需要特殊处理（高位压缩）：

```c
// drivers/iommu/io-pgtable-arm.c: 194-203
static phys_addr_t iopte_to_paddr(arm_lpae_iopte pte,
                                   struct arm_lpae_io_pgtable *data)
{
    u64 paddr = pte & ARM_LPAE_PTE_ADDR_MASK;
    if (ARM_LPAE_GRANULE(data) < SZ_64K)
        return paddr;
    // 64K 粒度：位 51:48 存储在 pte[15:12]，需要旋转回原位
    return (paddr | (paddr << (48 - 12))) & (ARM_LPAE_PTE_ADDR_MASK << 4);
}
```

### 16.5 页表内存分配

IOMMU 页表的内存分配有特殊要求（物理地址必须对齐，且 IOMMU 硬件要能访问到）：

```c
// drivers/iommu/io-pgtable-arm.c: 251-298
static void *__arm_lpae_alloc_pages(size_t size, gfp_t gfp,
                                     struct io_pgtable_cfg *cfg,
                                     void *cookie)
{
    // 最小分配 64 字节（覆盖各种对齐要求）
    alloc_size = max(size, 64);

    if (cfg->alloc)
        pages = cfg->alloc(cookie, alloc_size, gfp);  // 自定义分配器
    else
        pages = iommu_alloc_pages_node_sz(dev_to_node(dev), gfp, alloc_size);

    if (!cfg->coherent_walk) {
        // 非 coherent IOMMU walk：需要将页表 DMA 映射，确保 IOMMU 看到的是干净数据
        dma = dma_map_single(dev, pages, size, DMA_TO_DEVICE);
        if (dma != virt_to_phys(pages))
            goto out_unmap;  // DMA 地址必须等于物理地址（否则翻译错误）
    }
    return pages;
}
```

### 16.6 io_pgtable 操作集

```c
// include/linux/io-pgtable.h
struct io_pgtable_ops {
    // 建立 iova -> paddr 的映射（支持多页批量）
    int (*map_pages)(struct io_pgtable_ops *ops, unsigned long iova,
                     phys_addr_t paddr, size_t pgsize, size_t pgcount,
                     int prot, gfp_t gfp, size_t *mapped);

    // 撤销映射，返回释放的物理页列表（用于延迟 TLB 失效）
    size_t (*unmap_pages)(struct io_pgtable_ops *ops, unsigned long iova,
                          size_t pgsize, size_t pgcount,
                          struct iommu_iotlb_gather *gather);

    // 查询 iova 对应的物理地址（调试用）
    phys_addr_t (*iova_to_phys)(struct io_pgtable_ops *ops, unsigned long iova);
};
```

---

## 17. dma-iommu.c：DMA-API 到 IOMMU 的胶水层

### 17.1 模块职责

`drivers/iommu/dma-iommu.c` 是 DMA API 与底层 IOMMU 驱动之间的关键适配层，负责：

1. 管理每个 IOMMU 域的 IOVA 地址空间（`iommu_dma_cookie`）；
2. 实现 `iommu_dma_map_page()`、`iommu_dma_map_sg()` 等具体映射逻辑；
3. 管理 MSI 中断的 IOVA 映射；
4. 实现 Flush Queue（延迟 TLB 失效）。

### 17.2 iommu_dma_cookie 核心结构

```c
// drivers/iommu/dma-iommu.c: 57-77
struct iommu_dma_cookie {
    struct iova_domain  iovad;              // IOVA 分配域
    struct list_head    msi_page_list;      // MSI IOVA 映射列表

    // Flush Queue（延迟 TLB 失效）
    union {
        struct iova_fq *single_fq;          // 单队列模式
        struct iova_fq __percpu *percpu_fq; // Per-CPU 队列模式
    };
    atomic64_t fq_flush_start_cnt;   // 开始刷新的计数
    atomic64_t fq_flush_finish_cnt;  // 完成刷新的计数
    struct timer_list fq_timer;      // 定期刷新定时器
    atomic_t fq_timer_on;
    struct iommu_domain *fq_domain;  // 关联的 IOMMU 域

    struct iommu_dma_options options; // 队列类型和大小配置
};
```

### 17.3 Flush Queue 数据结构

```c
// drivers/iommu/dma-iommu.c: 106-119
struct iova_fq_entry {
    unsigned long iova_pfn;            // 待释放的 IOVA 页帧号
    unsigned long pages;               // 大小（页数）
    struct iommu_pages_list freelist;  // 对应的物理页列表
    u64 counter;                       // 加入时的 flush_start 计数
};

struct iova_fq {
    spinlock_t lock;
    unsigned int head, tail;
    unsigned int mod_mask;             // 环形缓冲区掩码
    struct iova_fq_entry entries[];   // 条目数组
};
```

### 17.4 queue_iova：延迟释放 IOVA

```c
// drivers/iommu/dma-iommu.c: 197-247
static void queue_iova(struct iommu_dma_cookie *cookie,
        unsigned long pfn, unsigned long pages,
        struct iommu_pages_list *freelist)
{
    // 内存屏障：确保 IOMMU 页表更新对所有 CPU 可见
    smp_mb();

    // 选择队列（单队列或 per-CPU 队列）
    if (cookie->options.qt == IOMMU_DMA_OPTS_SINGLE_QUEUE)
        fq = cookie->single_fq;
    else
        fq = raw_cpu_ptr(cookie->percpu_fq);

    spin_lock_irqsave(&fq->lock, flags);
    fq_ring_free_locked(cookie, fq);    // 先清理已完成 flush 的旧条目

    if (fq_full(fq)) {
        fq_flush_iotlb(cookie);          // 队列满了，强制 flush
        fq_ring_free_locked(cookie, fq);
    }

    idx = fq_ring_add(fq);
    fq->entries[idx].iova_pfn = pfn;
    fq->entries[idx].pages    = pages;
    fq->entries[idx].counter  = atomic64_read(&cookie->fq_flush_start_cnt);

    spin_unlock_irqrestore(&fq->lock, flags);

    // 启动定时器（如果还没有启动）
    if (!atomic_read(&cookie->fq_timer_on) &&
        !atomic_xchg(&cookie->fq_timer_on, 1))
        mod_timer(&cookie->fq_timer,
                  jiffies + msecs_to_jiffies(cookie->options.fq_timeout));
}
```

### 17.5 MSI IOVA 管理

MSI（Message Signaled Interrupt）通过 DMA 写入来触发，因此 IOMMU 必须映射 MSI 写入目标地址（MSI 门铃寄存器的 IOVA）。`dma-iommu.c` 维护一个 MSI 页列表，确保 MSI 地址在 IOMMU 中始终有效：

```c
// drivers/iommu/dma-iommu.c: 40-44
struct iommu_dma_msi_page {
    struct list_head list;
    dma_addr_t iova;    // MSI 门铃地址的 IOVA
    phys_addr_t phys;   // MSI 门铃的物理地址
};
```

在设备使能 MSI 时，内核调用 `iommu_dma_map_msi_page()` 为 MSI 目标地址建立永久映射；在域生命周期内始终保持映射有效，不随普通 DMA unmap 而释放。

---

## 18. IOVA Flush Queue：延迟批量 TLB 失效机制

### 18.1 为什么需要延迟失效

每次 `dma_unmap_*` 都立即触发 IOTLB 失效（`iommu_domain->ops->iotlb_sync`）代价极高：

- 失效命令需要写入 IOMMU 寄存器；
- 对于 Intel VT-d，需要等待 QI 完成（写寄存器 + 轮询）；
- 高频率 DMA（如网络 I/O）每秒可能触发数百万次 unmap。

`IOMMU_DOMAIN_DMA_FQ` 类型的 Domain 使用 Flush Queue 将 TLB 失效操作批量延迟：

```
DMA unmap 时：
     不立即 flush IOTLB
     将 (IOVA, size, 物理页列表) 放入 Flush Queue
     记录当前 flush_start 计数

定期（10ms 超时或队列满时）：
     执行一次全 Domain IOTLB flush
     increment flush_finish_cnt
     释放 counter <= flush_finish_cnt 的队列条目
     （此时 IOTLB 已刷新，IOVA 可以安全复用）
```

### 18.2 安全性保证

Flush Queue 必须保证：在 IOVA 被复用（再次 map 给新地址）之前，旧的翻译已从所有 IOTLB 中清除。实现通过计数器对来保证：

```
fq_flush_start_cnt:  每次开始 flush 时递增
fq_flush_finish_cnt: 每次 flush 完成时递增

条目的 counter = 加入时的 fq_flush_start_cnt

只有当 fq_flush_finish_cnt >= 条目的 counter 时，
说明该条目加入之后至少发生了一次完整的 flush，
此时 IOVA 才能安全释放。
```

### 18.3 双模式：Per-CPU vs 单队列

根据系统配置（`iommu_dma_options.qt`）选择队列模式：

```c
// drivers/iommu/dma-iommu.c: 46-55
enum iommu_dma_queue_type {
    IOMMU_DMA_OPTS_PER_CPU_QUEUE,   // 每 CPU 独立队列，减少锁竞争
    IOMMU_DMA_OPTS_SINGLE_QUEUE,    // 单个全局队列，内存占用更小
};

#define IOVA_DEFAULT_FQ_SIZE    256     // Per-CPU 模式队列大小
#define IOVA_SINGLE_FQ_SIZE   32768    // 单队列模式队列大小
#define IOVA_DEFAULT_FQ_TIMEOUT  10    // Per-CPU 模式超时 10ms
#define IOVA_SINGLE_FQ_TIMEOUT 1000    // 单队列模式超时 1000ms
```

---

## 19. AMD-Vi 深度实现剖析

### 19.1 AMD-Vi 命令缓冲区

AMD-Vi 使用环形命令缓冲区（Command Buffer）而非 Intel 的队列化失效。驱动将命令写入缓冲区，IOMMU 自动执行：

```
AMD-Vi 命令缓冲区：
+--------+--------+--------+--------+
| CMD[0] | CMD[1] | ...    | CMD[N] |
+--------+--------+--------+--------+
  ^                         ^
  |                         |
MMIO: MMIO_CMD_HEAD      MMIO: MMIO_CMD_TAIL
（IOMMU 消费指针）         （驱动写入指针）
```

主要命令类型：

| 命令 | opcode | 功能 |
|------|--------|------|
| `INVALIDATE_DEVTAB_ENTRY` | 0x02 | 失效设备表条目缓存 |
| `INVALIDATE_IOMMU_PAGES` | 0x03 | 失效 IOTLB（指定 DomainID/IOVA） |
| `INVALIDATE_IOTLB_PAGES` | 0x04 | 失效整个 IOTLB |
| `COMPLETE_PPR_REQUEST` | 0x07 | 完成 PPR（PRI）页请求 |
| `INVALIDATE_INTR_TABLE` | 0x05 | 失效中断重映射表 |

### 19.2 AMD-Vi 事件日志

AMD-Vi 通过事件日志（Event Log）报告错误，包含翻译故障、命令错误等信息。驱动中 `amd_iommu_int_handler()` 处理中断，读取事件条目并记录：

```
事件条目（每条 16 字节）：
+----------------------------------+
| [63:48] DeviceID                 |
| [47:32] PASID                    |
| [11:8]  EventType                |
|         0x1: ILLEGAL_DEV_TABLE_ENTRY
|         0x2: IO_PAGE_FAULT
|         0x4: DEV_TABLE_HW_ERROR |
+----------------------------------+
| [127:64] 故障地址（64 位）       |
+----------------------------------+
```

### 19.3 AMD-Vi 与 IOMMUFD 集成

AMD-Vi 最新版本（`drivers/iommu/amd/iommu.c`）已实现对 iommufd 的支持，包括：

- `hw_info()` 回调：向用户态报告硬件能力（通过 `IOMMU_HW_INFO_TYPE_AMD_V1`）；
- 嵌套翻译支持（Guest 管理 Stage-1 页表，Host 提供 Stage-2）；
- 脏页追踪（用于 VM 热迁移）。

---

## 20. SVA：共享虚拟地址空间

### 20.1 SVA 概念

SVA（Shared Virtual Addressing）允许设备与进程共享同一套虚拟地址空间：设备使用进程的虚拟地址（VA）发出 DMA，IOMMU 使用与 CPU MMU 相同的页表进行翻译。

这消除了传统 DMA 模型的开销：
- 无需提前 `pin` 用户内存；
- 无需分配 IOVA 并建立 IOMMU 映射；
- 设备可以直接操作指针，无需地址翻译。

典型应用场景：AI 加速器（直接操作进程的 tensor 内存）、RDMA 网卡（零拷贝网络）。

### 20.2 SVA 实现关键结构

```c
// drivers/iommu/iommu-sva.c
// SVA 通过以下机制实现：
// 1. PASID 分配：为每个进程（mm_struct）分配唯一 PASID
// 2. 将进程 mm 的页表注册到 IOMMU（Stage-1 翻译使用 CPU 页表）
// 3. 当进程缺页时，IOMMU 通过 PRI 通知内核处理
// 4. 当进程退出时，撤销 PASID 并清理 IOMMU 配置
```

### 20.3 SVA 与 PASID 的关系

```
进程 A（mm_A）                 进程 B（mm_B）
    |                              |
    | PASID = 1                    | PASID = 2
    v                              v
+------------------+    +------------------+
| IOMMU CD[1]      |    | IOMMU CD[2]      |
| TTB0 = mm_A->pgd |    | TTB0 = mm_B->pgd |
+------------------+    +------------------+
          |                      |
          v                      v
    CPU 页表（S1）          CPU 页表（S1）
          |                      |
          v                      v
    Stage-2 翻译（虚拟化时）      Stage-2 翻译
          |                      |
          v                      v
     物理内存                 物理内存

设备 DMA 时指定 PASID，IOMMU 选择对应 CD，
使用相应进程的页表翻译虚拟地址 -> 物理地址。
```

---

## 21. iommufd：新一代用户态 IOMMU 接口

### 21.1 iommufd 的设计目标

iommufd（`drivers/iommu/iommufd/`）是对 VFIO type1 的根本性重构，解决了后者的若干缺陷：

- **VFIO type1 问题**：IOMMU 域与 VFIO group 深度耦合，无法独立管理；
- **iommufd 改进**：独立的 IOMMU Address Space（IOAS）对象，可被多个设备或进程共享；
- **嵌套翻译**：支持 Guest OS 管理自己的 Stage-1 页表（用于 Intel VT-d/ARM SMMU 嵌套模式）；
- **脏页追踪接口**：统一的 dirty bitmap 接口用于热迁移。

### 21.2 核心概念层次

```
iommufd 对象层次结构：
+------------------+
|  iommufd_ctx     |   -- 文件描述符对应的上下文（/dev/iommu）
+------------------+
       |
       +-- iommufd_ioas (IO Address Space)
       |       -- 代表一个 IOVA 地址空间
       |       -- 可被多个 device 共享
       |
       +-- iommufd_device
       |       -- 绑定到该 ctx 的物理设备
       |
       +-- iommufd_hw_pagetable
               -- 硬件页表对象（由 IOMMU 驱动创建）
               -- 支持 normal（内核管理）和 nested（用户管理）
```

### 21.3 iommufd 与 VFIO 的关系

新版本 VFIO 已将设备管理后端切换为 iommufd：

```
QEMU（使用 iommufd 后端）：
     |
     v
/dev/iommu  (iommufd)
     |
     +-- IOMMU_IOAS_ALLOC          创建 IOAS
     +-- IOMMU_IOAS_MAP            映射 Guest 内存到 IOAS
     +-- VFIO_DEVICE_ATTACH_IOAS   将设备附加到 IOAS
     +-- IOMMU_HWPT_ALLOC          分配硬件页表（嵌套翻译）
```

---

## 22. IOMMU 与电源管理、热插拔

### 22.1 IOMMU 与系统休眠/唤醒

系统进入 S3/S4 休眠后，IOMMU 硬件会失去电源，内存中的页表、队列等状态也会丢失（S4 冬眠时保存到磁盘）。

Intel VT-d 通过 `syscore_ops` 注册 suspend/resume 回调：

```c
// drivers/iommu/intel/iommu.c
static struct syscore_ops iommu_syscore_ops = {
    .resume  = iommu_resume,   // 唤醒时重新写入根表地址、重新使能翻译
    .suspend = iommu_suspend,  // 休眠前刷新写缓冲，确保数据落盘
};
```

唤醒流程（简化）：
1. 重新映射 MMIO 寄存器；
2. 重写根表基址（`DMAR_RTADDR_REG`）；
3. 刷新写缓冲（`GCMD_WBF`）；
4. 重新使能 DMA 翻译（`GCMD_TE`）；
5. 重新使能 Queued Invalidation（`GCMD_QIE`）。

### 22.2 PCIe 热插拔与 IOMMU Group 动态更新

当设备热插入 PCIe 总线时：

```
PCIe 总线扫描发现新设备
     |
     v
pci_bus_add_device()
     |
     v
iommu_probe_device()           // 由 bus notifier 触发
     |
     +-- ops->probe_device()   // 驱动关联 IOMMU 实例
     |
     +-- iommu_group_get_for_dev()
     |       // 根据 ACS 能力确定 group 归属
     |       // 对于支持 ACS 的设备：独立 group
     |       // 对于不支持 ACS 的 PCIe switch 下游设备：共享 group
     |
     +-- iommu_setup_default_domain()
             // 为新设备创建或附加默认 domain
```

热拔出时（`iommu_release_device()`）：
1. 将设备从 group 移除；
2. 若 group 变空，释放 group 资源；
3. 撤销设备的所有 IOMMU 映射；
4. 释放 context entry（Intel VT-d）或 STE（ARM SMMU）。

---

## 23. 各架构 IOMMU 横向对比总结

### 23.1 硬件特性对比

```
+------------------+------------------+------------------+------------------+
| 特性              | Intel VT-d       | AMD-Vi           | ARM SMMUv3       |
+------------------+------------------+------------------+------------------+
| 设备识别          | BDF（Bus:Dev:Fn）| DeviceID（16位）  | StreamID（可变位）|
| 页表格式          | 专有 SL/FL       | 类 x86           | ARM LPAE S1/S2   |
| 最大地址空间      | 57 位（5 级）    | 48/57 位         | 48/52 位         |
| PASID 位数        | 20 位            | 20 位            | 可配置（SSID）   |
| 命令接口          | Queued Inval.    | Command Buffer   | Command Queue    |
| 硬件一致性        | ECAP.C 位        | DTE.IR 位        | IDR0.COHACC 位   |
| 嵌套翻译          | FL+SL            | v2 Guest/Host    | S1+S2            |
| 脏页追踪          | Dirty Tracking   | Dirty Tracking   | HA/HD bits       |
| ATS 支持          | 是               | 是               | 是               |
| PRI 支持          | 是               | PPR              | 是               |
| SVA 支持          | SVM              | IOMMU v2 SVA     | SVA              |
| 中断重映射        | IRTA 表          | Interrupt Table  | 不直接处理       |
| 初始化方式        | ACPI DMAR 表     | ACPI IVRS 表     | DT/ACPI IORT     |
+------------------+------------------+------------------+------------------+
```

### 23.2 Linux 内核代码量对比

```
$ wc -l drivers/iommu/intel/*.c drivers/iommu/intel/*.h
  约 15000 行（Intel VT-d）

$ wc -l drivers/iommu/amd/*.c drivers/iommu/amd/*.h
  约 9000 行（AMD-Vi）

$ wc -l drivers/iommu/arm/arm-smmu-v3/*.c drivers/iommu/arm/arm-smmu-v3/*.h
  约 10000 行（ARM SMMUv3）
```

### 23.3 完整 DMA 路径（有 IOMMU）

```
驱动调用 dma_map_single(dev, vaddr, size, dir)
     |
     v
kernel/dma/mapping.c: dma_map_phys()
     |
     +-- use_dma_iommu(dev)?
     |        |
     |        v
     |   drivers/iommu/dma-iommu.c: iommu_dma_map_phys()
     |        |
     |        +-- 分配 IOVA (iova.c: alloc_iova_fast)
     |        |     先查 rcache（无锁快路径）
     |        |     miss 则查红黑树（加锁慢路径）
     |        |
     |        +-- 判断是否需要 SWIOTLB
     |        |        |
     |        |        +-- 需要 --> swiotlb_map() -> bounce buffer
     |        |        +-- 不需要 -> 直接使用物理地址
     |        |
     |        +-- iommu_map(domain, iova, phys, size, prot)
     |        |        |
     |        |        v
     |        |   domain->ops->map_pages()  (Intel/AMD/ARM 实现)
     |        |   调用 io_pgtable_ops->map_pages()
     |        |   写入 IOMMU 页表条目
     |        |
     |        +-- iotlb_sync_map()  同步 IOTLB
     |        |
     |        +-- 返回 IOVA 给驱动
     |
     v
驱动使用 dma_addr_t 启动设备 DMA
     |
     v
设备发出 DMA (使用 IOVA)
     |
     v
IOMMU 硬件翻译 IOVA -> 物理地址
     |
     v
设备访问对应物理内存
```

### 23.4 完整解映射路径

```
dma_unmap_single(dev, dma_addr, size, dir)
     |
     v
iommu_dma_unmap_phys()
     |
     +-- iommu_dma_strict?
     |        是  --> iommu_unmap() + iotlb_sync() [立即刷新]
     |        否  --> iova_fq_put() [加入 flush queue，延迟刷新]
     |
     +-- 若有 bounce buffer --> 复制数据回原始缓冲区，释放 slot
     |
     +-- iova_free_fast(iova)   释放 IOVA（先尝试放入 rcache，满则回红黑树）
```

### 23.5 性能调优关键路径

在高性能 DMA 场景（如 100Gbps 网卡、NVMe SSD），IOMMU 开销主要来自：

1. **IOVA 分配**：通过 rcache 解决，正常路径 O(1) 无锁；
2. **IOTLB 失效**：通过 `IOMMU_DOMAIN_DMA_FQ` + Flush Queue 批量化；
3. **页表写入**：通过大页映射（2MB/1GB block entry）减少条目数量；
4. **IOTLB miss**：硬件 TLB 命中率，受映射数量和局部性影响。

**推荐配置**（高性能网络/存储服务器）：

```bash
# 使用延迟刷新模式（而非严格模式）
iommu.strict=0

# 使用大 IOVA 范围缓存
# （通过 IOVA_RANGE_CACHE_MAX_SIZE 控制，默认缓存 1-32 页共 6 档）

# 对于延迟敏感应用，可考虑 IOMMU passthrough（牺牲安全换性能）
iommu=pt     # 仅在可信设备环境下使用
```

---

## 关键数据流总结

### 完整 DMA 路径（有 IOMMU）

```
驱动调用 dma_map_single(dev, vaddr, size, dir)
     |
     v
kernel/dma/mapping.c: dma_map_phys()
     |
     +-- use_dma_iommu(dev)?
     |        |
     |        v
     |   drivers/iommu/dma-iommu.c: iommu_dma_map_phys()
     |        |
     |        +-- 分配 IOVA (iova.c: iova_alloc)
     |        +-- 判断是否需要 SWIOTLB
     |        |        |
     |        |        +-- 需要 --> swiotlb_map() -> bounce buffer
     |        |        +-- 不需要 -> 直接使用物理地址
     |        |
     |        +-- iommu_map(domain, iova, phys, size, prot)
     |        |        |
     |        |        v
     |        |   domain->ops->map_pages()  (Intel/AMD 实现)
     |        |   写入 IOMMU 页表条目
     |        |
     |        +-- iotlb_sync_map()  同步 IOTLB
     |        |
     |        +-- 返回 IOVA 给驱动
     |
     v
驱动使用 dma_addr_t 启动设备 DMA
     |
     v
设备发出 DMA (使用 IOVA)
     |
     v
IOMMU 硬件翻译 IOVA -> 物理地址
     |
     v
设备访问对应物理内存
```

### 完整解映射路径

```
dma_unmap_single(dev, dma_addr, size, dir)
     |
     v
iommu_dma_unmap_phys()
     |
     +-- iommu_dma_strict?
     |        是  --> iommu_unmap() + iotlb_sync() [立即刷新]
     |        否  --> iova_fq_put() [加入 flush queue，延迟刷新]
     |
     +-- 若有 bounce buffer --> 复制数据回原始缓冲区，释放 slot
     |
     +-- iova_free(iova)   释放 IOVA 地址空间
```

---

*由 Claude Code 分析生成*

# Linux KVM 虚拟化子系统深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`virt/kvm/` | `arch/x86/kvm/` | `include/linux/kvm_host.h`

---

## 目录

1. [KVM 概述](#1-kvm-概述)
2. [核心数据结构](#2-核心数据结构)
3. [VM 创建流程](#3-vm-创建流程)
4. [VCPU 运行循环](#4-vcpu-运行循环)
5. [Intel VMX 与 AMD SVM](#5-intel-vmx-与-amd-svm)
6. [内存虚拟化](#6-内存虚拟化)
7. [I/O 虚拟化](#7-io-虚拟化)
8. [中断虚拟化](#8-中断虚拟化)
9. [时钟虚拟化](#9-时钟虚拟化)
10. [KVM 与 eBPF / 性能计数器](#10-kvm-与-ebpf--性能计数器)
11. [/dev/kvm 接口](#11-devkvm-接口)
12. [源码目录文件一览](#12-源码目录文件一览)
13. [调试工具](#13-调试工具)
14. [VMCS/VMCB 字段深度解析](#14-vmcsvmcb-字段深度解析)
15. [VM-Exit 处理流程深度分析](#15-vm-exit-处理流程深度分析)
16. [EPT/NPT 嵌套分页深度分析](#16-eptnpt-嵌套分页深度分析)
17. [APIC 虚拟化与中断控制器模拟深度分析](#17-apic-虚拟化与中断控制器模拟深度分析)
18. [设备模拟：virtio 半虚拟化与 PIO/MMIO trap](#18-设备模拟virtio-半虚拟化与-piommio-trap)
19. [vCPU 调度：KVM 与 Linux 调度器的交互](#19-vcpu-调度kvm-与-linux-调度器的交互)
20. [KVM Live Migration：脏页追踪与内存热迁移](#20-kvm-live-migration脏页追踪与内存热迁移)
21. [KVM 嵌套虚拟化（Nested Virtualization）](#21-kvm-嵌套虚拟化nested-virtualization)
22. [KVM ARM64 实现分析](#22-kvm-arm64-实现分析)

---

## 1. KVM 概述

### 1.1 Type-1 vs Type-2 Hypervisor

虚拟化监控器（Hypervisor / VMM）有两种经典分类：

```
  Type-1 (裸金属 Hypervisor)         Type-2 (托管 Hypervisor)
  +------------------------------+    +------------------------------+
  |  VM1  |  VM2  |  VM3        |    |  VM1  |  VM2                |
  +--------+--------+------------+    +--------+---------------------+
  |      Hypervisor              |    |      KVM (内核模块)          |
  +------------------------------+    +------------------------------+
  |       硬件                   |    |  Linux Host Kernel           |
  +------------------------------+    +------------------------------+
                                      |       硬件                   |
                                      +------------------------------+

  例: VMware ESXi, Xen (dom0-less)   例: KVM, VirtualBox
```

KVM（Kernel-based Virtual Machine）在形式上属于 Type-2，运行在 Linux 内核之上；但它充分利用 Linux 已有的调度、内存、I/O 等子系统，并直接借助 CPU 的硬件虚拟化指令（Intel VT-x / AMD-V）在 Ring 0 运行 Guest，因此性能接近 Type-1。

### 1.2 KVM 在 Linux 中的位置

```
  用户态 (QEMU/VMM)
  +------------------------------------------+
  |  QEMU  -->  /dev/kvm (ioctl)             |
  +------------------------------------------+
         |               ^
         v               |
  +------------------------------------------+
  |  KVM 核心 (virt/kvm/kvm_main.c)         |  <- 架构无关层
  |  +--------------------------------------+ |
  |  |  arch/x86/kvm/x86.c                 | |  <- x86 通用层
  |  |  +----------------------------------+ | |
  |  |  |  arch/x86/kvm/vmx/vmx.c (Intel) | | |  <- 硬件后端
  |  |  |  arch/x86/kvm/svm/svm.c (AMD)   | | |
  |  |  +----------------------------------+ | |
  |  +--------------------------------------+ |
  +------------------------------------------+
  |         Linux Kernel                      |
  |  (mm, sched, irq, device model, ...)     |
  +------------------------------------------+
  |         CPU 硬件 (VMX/SVM 扩展)           |
  +------------------------------------------+
```

KVM 以内核模块（`kvm.ko` + `kvm-intel.ko` / `kvm-amd.ko`）形式存在，向用户态暴露 `/dev/kvm` 字符设备。

### 1.3 与 QEMU 的关系

```
  QEMU 进程
  +--------------------------------------------+
  |  设备模拟 (virtio, e1000, AHCI, USB ...)   |
  |  固件 (BIOS/UEFI/SeaBIOS)                  |
  |  CPU 状态管理 (register setup)              |
  |                                             |
  |  fd = open("/dev/kvm")         [global fd] |
  |  vmfd = ioctl(fd, KVM_CREATE_VM)  [vm fd]  |
  |  vcpufd = ioctl(vmfd, KVM_CREATE_VCPU, id) |
  |  run = mmap(vcpufd, ...)  <- struct kvm_run |
  |  ioctl(vcpufd, KVM_RUN)  <- 进入 Guest     |
  |  switch(run->exit_reason) { ... }           |
  +--------------------------------------------+
            |   ioctl / mmap
            v
  +---------------------------+
  |     KVM (内核模块)        |
  |  VMENTRY (VMLAUNCH/VMRESUME)
  |  <-- VM-Exit 处理         |
  +---------------------------+
            |
            v
  +---------------------------+
  |   Guest (虚拟机)          |
  +---------------------------+
```

QEMU 负责设备模拟和固件；KVM 负责 CPU 和内存的高效虚拟化。两者通过 `/dev/kvm` 的 ioctl 接口协作，形成完整的虚拟化栈。

---

## 2. 核心数据结构

### 2.1 struct kvm

代表一个完整的虚拟机实例，定义于 `include/linux/kvm_host.h:769`：

```c
struct kvm {
    // 内存虚拟化
    spinlock_t        mmu_lock;          // MMU 操作锁 (line 771/773)
    struct mutex      slots_lock;        // memslot 修改锁 (line 776)
    struct mm_struct *mm;                // 绑定的用户进程 mm (line 786)
    // 双缓冲 memslot 集合 [地址空间][active/inactive]
    struct kvm_memslots __memslots[KVM_MAX_NR_ADDRESS_SPACES][2]; // line 789
    struct kvm_memslots __rcu *memslots[KVM_MAX_NR_ADDRESS_SPACES]; // line 791

    // vCPU 管理
    struct xarray    vcpu_array;         // vCPU 数组 (xarray) (line 792)
    atomic_t         online_vcpus;       // 当前在线 vCPU 数 (line 814)
    int              max_vcpus;          // 最大 vCPU 数 (line 815)
    int              created_vcpus;      // 已创建 vCPU 数 (line 816)

    // I/O 总线
    struct kvm_io_bus __rcu *buses[KVM_NR_BUSES]; // MMIO/PIO 总线 (line 820)

    // 中断
    struct mutex     irq_lock;           // line 840
    struct kvm_irq_routing_table __rcu *irq_routing; // GSI 路由表 (line 845)

    // MMU 通知器
    struct mmu_notifier mmu_notifier;    // 与宿主机 mm 集成 (line 850)
    long mmu_invalidate_in_progress;     // 进行中的 unmap 次数 (line 852)

    // 统计与调试
    struct kvm_vm_stat stat;             // line 831
    struct kvm_arch   arch;             // 架构相关扩展 (line 832)
    struct dentry    *debugfs_dentry;    // /sys/kernel/debug/kvm/<pid>-<fd>
    struct srcu_struct srcu;             // SRCU 读写分离锁 (line 860)

    bool vm_bugged;                      // VM 异常标记 (line 867)
    bool vm_dead;                        // VM 已销毁 (line 868)
};
```

### 2.2 struct kvm_vcpu

代表一个虚拟 CPU，定义于 `include/linux/kvm_host.h:324`：

```c
struct kvm_vcpu {
    struct kvm *kvm;                  // 所属 VM (line 325)

    // CPU 绑定与调度
    int cpu;                          // 当前运行的物理 CPU (line 329)
    int vcpu_id;                      // 用户态分配的 ID (line 330)
    int vcpu_idx;                     // vcpu_array 中的下标 (line 331)
    int mode;                         // OUTSIDE/IN/EXITING_GUEST_MODE (line 336)
    u64 requests;                     // 待处理请求位图 (line 337)

    // 运行控制
    struct mutex mutex;               // vCPU 操作互斥锁 (line 340)
    struct kvm_run *run;              // 与用户态共享的 run 页 (line 341)
    struct rcuwait   wait;            // vCPU 等待队列 (line 344)
    unsigned int halt_poll_ns;        // 暂停轮询窗口 (line 350)

    // MMIO 状态
    int  mmio_needed;                 // 需要用户态处理 (line 354)
    int  mmio_nr_fragments;           // line 358
    struct kvm_mmio_fragment mmio_fragments[KVM_MAX_MMIO_FRAGMENTS]; // line 359

    // 架构与统计
    struct kvm_vcpu_arch arch;        // x86 扩展状态 (line 387)
    struct kvm_vcpu_stat stat;        // 统计计数器 (line 388)
    struct kvm_dirty_ring dirty_ring; // dirty ring 追踪 (line 390)

    // memslot 缓存（快速路径）
    struct kvm_memory_slot *last_used_slot;  // line 398
    u64 last_used_slot_gen;                  // line 399
};
```

vCPU 模式状态机（`kvm_host.h:278`）：

```
  OUTSIDE_GUEST_MODE  <---+----+
         |                |    |
         | vcpu_enter_guest|    | VM-Exit 完成
         v                |    |
  IN_GUEST_MODE           |    |
         |                |    |
         | 收到请求/中断   |    |
         v                |    |
  EXITING_GUEST_MODE -----+    |
         |                     |
         | 处理完成             |
         +---------------------+
```

### 2.3 struct kvm_memory_slot

描述 GPA 到 HVA 的一段映射，定义于 `include/linux/kvm_host.h:592`：

```c
struct kvm_memory_slot {
    // 双缓冲索引（hva_node[0/1], gfn_node[0/1]）
    struct hlist_node    id_node[2];        // line 593
    struct interval_tree_node hva_node[2]; // HVA 区间树节点 (line 594)
    struct rb_node       gfn_node[2];       // GFN 红黑树节点 (line 595)

    gfn_t base_gfn;           // 起始 Guest 帧号 (line 596)
    unsigned long npages;      // 页面数量 (line 597)
    unsigned long *dirty_bitmap; // 脏页位图 (line 598)
    struct kvm_arch_memory_slot arch; // 架构相关（EPT 等）(line 599)
    unsigned long userspace_addr; // 宿主进程虚拟地址 (line 600)
    u32 flags;                 // KVM_MEM_LOG_DIRTY_PAGES 等 (line 601)
    short id;                  // slot ID (line 602)
    u16 as_id;                 // 地址空间 ID (line 603)
};
```

### 2.4 struct kvm_memslots

管理一组 memslot，使用双缓冲机制实现无锁读取（`kvm_host.h:752`）：

```c
struct kvm_memslots {
    u64 generation;                  // 代号，用于缓存验证
    atomic_long_t last_used_slot;    // 最近访问 slot（快速路径）
    struct rb_root_cached hva_tree;  // HVA -> slot 区间树（MMU notifier）
    struct rb_root gfn_tree;         // GFN -> slot 红黑树（内存故障处理）
    DECLARE_HASHTABLE(id_hash, 7);   // slot ID -> slot 哈希表
    int node_idx;                    // 当前活跃集合索引 (0 或 1)
};
```

---

## 3. VM 创建流程

### 3.1 系统调用链总览

```
  用户态 (QEMU)                    内核态 (KVM)
  ────────────────────────────────────────────────────────
  open("/dev/kvm")  ------------>  misc device open
                                   注册于 kvm_main.c:5565

  ioctl(KVM_CREATE_VM) --------->  kvm_dev_ioctl()  [kvm_main.c:5529]
                                     kvm_dev_ioctl_create_vm() [line:5486]
                                       kvm_create_vm() [line:1105]
                                   返回 vm_fd (anon_inode)

  ioctl(vmfd, KVM_CREATE_VCPU) ->  kvm_vm_ioctl()  [line:5154]
                                     kvm_vm_ioctl_create_vcpu() [line:4158]
                                   返回 vcpu_fd (anon_inode)

  mmap(vcpu_fd, PAGE_SIZE) ----->  kvm_vcpu_mmap()
                                   返回 kvm_run 共享页

  ioctl(vcpu_fd, KVM_RUN) ------>  kvm_vcpu_ioctl() [line:4447]
                                     vcpu_run() [x86.c:11662]
                                       vcpu_enter_guest() [x86.c:11079]
```

### 3.2 kvm_create_vm 详解

`virt/kvm/kvm_main.c:1105` `kvm_create_vm()` 执行以下步骤：

```
  kvm_create_vm(type)
   |
   +-- kvm_arch_alloc_vm()         // 分配 struct kvm（含 arch 扩展）
   +-- KVM_MMU_LOCK_INIT()         // 初始化 mmu_lock（spinlock 或 rwlock）
   +-- mmgrab(current->mm)         // 绑定调用进程的 mm_struct
   +-- kvm_eventfd_init()          // 初始化 irqfd/ioeventfd
   +-- 初始化各类 mutex / spinlock
   +-- xa_init(&kvm->vcpu_array)   // 初始化 vCPU xarray
   +-- init_srcu_struct(&kvm->srcu)// SRCU 锁初始化
   +-- kvm_init_irq_routing()      // 初始化 GSI 路由表
   +-- 初始化双缓冲 memslots（2 个地址空间 x 2 个集合）
   +-- 为 KVM_NR_BUSES 分配 kvm_io_bus
   +-- kvm_arch_init_vm()          // x86: 初始化 APIC、EPT 等
   +-- kvm_enable_virtualization() // 启用 VMX/SVM（计数器 ++）
   +-- kvm_init_mmu_notifier()     // 注册 MMU 通知器（监听 TLB 失效）
   +-- kvm_coalesced_mmio_init()   // MMIO 合并环形缓冲区
   +-- kvm_create_vm_debugfs()     // 创建 debugfs 目录
   +-- list_add(&kvm->vm_list, &vm_list) // 加入全局 vm_list
```

### 3.3 kvm_vm_ioctl_create_vcpu 详解

`virt/kvm/kvm_main.c:4158`：

```
  kvm_vm_ioctl_create_vcpu(kvm, id)
   |
   +-- 检查 id < KVM_MAX_VCPU_IDS
   +-- kvm_arch_vcpu_precreate()   // x86: 检查 MSR / CPUID
   +-- kmem_cache_zalloc(kvm_vcpu_cache) // 从 slab 分配 struct kvm_vcpu
   +-- alloc_page()                // 分配 kvm_run 共享页（BUILD_BUG_ON sizeof <= PAGE_SIZE）
   +-- vcpu->run = page_address(page)
   +-- kvm_vcpu_init()             // 初始化公共字段
   +-- kvm_arch_vcpu_create()      // x86: 分配 VMCS/VMCB、初始化 MMU
   +-- kvm_dirty_ring_alloc()      // 分配 dirty ring（若启用）
   +-- xa_insert(&kvm->vcpu_array) // 加入 xarray
   +-- create_vcpu_fd()            // 创建 anon_inode（vcpu_fd）
   +-- atomic_inc(&kvm->online_vcpus)
   +-- kvm_arch_vcpu_postcreate()  // x86: 加载初始 MSR 等
   +-- kvm_create_vcpu_debugfs()   // 创建 debugfs/pid 文件
```

---

## 4. VCPU 运行循环

### 4.1 整体循环

`arch/x86/kvm/x86.c:11662` `vcpu_run()`：

```
  ioctl(vcpu_fd, KVM_RUN)
          |
          v
  kvm_vcpu_ioctl_run()
          |
          v
  vcpu_run()  [x86.c:11662]
   |
   +-- for (;;)
   |    |
   |    +-- if (kvm_vcpu_running(vcpu))
   |    |     vcpu_enter_guest()       <-- 进入 Guest
   |    |   else
   |    |     vcpu_block()             <-- 等待可运行状态（HLT/PAUSE）
   |    |
   |    +-- if (r <= 0) break          <-- 需要退出到用户态
   |    |
   |    +-- 处理 pending timer IRQ
   |    +-- 检查 IRQ_WINDOW_OPEN
   |    +-- 处理 guest mode work
   |
   +-- 返回 r 给用户态（kvm_run->exit_reason 已设置）
```

### 4.2 vcpu_enter_guest 详解

`arch/x86/kvm/x86.c:11079`，这是 KVM 最关键的函数：

```
  vcpu_enter_guest()
   |
   +-- [处理 pending requests]
   |    KVM_REQ_MMU_SYNC, KVM_REQ_TLB_FLUSH,
   |    KVM_REQ_CLOCK_UPDATE, KVM_REQ_NMI,
   |    KVM_REQ_STEAL_UPDATE ...
   |
   +-- kvm_mmu_reload()             // 确保 MMU（EPT/影子页表）就绪
   +-- kvm_lapic_expire_pit_timer() // 检查 LAPIC 定时器
   |
   +-- [关中断、设置 guest 模式]
   |    guest_timing_enter_irqoff()
   |    vcpu->mode = IN_GUEST_MODE
   |
   +-- for (;;)
   |    exit_fastpath = kvm_x86_call(vcpu_run)(vcpu)  // VMX: vmx_vcpu_run()
   |    if (exit_fastpath != EXIT_FASTPATH_REENTER_GUEST) break
   |    // 快速路径：部分 exit 无需回到 vcpu_run() 循环
   |
   +-- [VM-Exit 后]
   |    vcpu->mode = OUTSIDE_GUEST_MODE
   |    guest_state_exit_irqoff()
   |    handle_exit_irqoff()        // 不可屏蔽的 exit 处理（NMI 等）
   |
   +-- kvm_x86_ops.handle_exit()    // VMX: vmx_handle_exit() [vmx.c:6937]
   |    --> __vmx_handle_exit()      // 根据 exit_reason 分发
   |        vmx_exit_handlers[]      // 函数指针表
   |
   +-- 返回 r（1=继续循环, 0=退出到用户态, <0=错误）
```

### 4.3 VM-Exit 快速路径 vs 慢速路径

```
  VM-Exit
      |
      v
  exit_fastpath = EXIT_FASTPATH_REENTER_GUEST ?
      |                          |
     是                         否
      |                          |
      v                          v
  重新进入 Guest           handle_exit() 慢速路径
  （无需回用户态）           --> KVM_EXIT_IO
                              --> KVM_EXIT_MMIO
                              --> KVM_EXIT_HYPERCALL
                              --> 返回用户态（QEMU 处理）
```

常见 VM-Exit 原因（`include/uapi/linux/kvm.h`）：

| exit_reason          | 含义                     | 处理方            |
|----------------------|--------------------------|-------------------|
| KVM_EXIT_IO (2)      | PIO 指令（IN/OUT）       | QEMU 或内核模拟   |
| KVM_EXIT_MMIO (6)    | MMIO 访问                | QEMU 设备模拟     |
| KVM_EXIT_HLT (5)     | HLT 指令                 | KVM 内核处理      |
| KVM_EXIT_HYPERCALL(3)| VMCALL/VMMCALL           | KVM 或 QEMU       |
| KVM_EXIT_IRQ_WINDOW_OPEN (7) | 请求注入中断窗口 | QEMU 注入 IRQ   |
| KVM_EXIT_SHUTDOWN (8)| 三重错误/关机            | QEMU 重置 VM      |
| KVM_EXIT_INTERNAL_ERROR (17)| KVM 内部错误    | QEMU 报告错误     |

---

## 5. Intel VMX 与 AMD SVM

### 5.1 Intel VMX

#### VMCS 结构

VMCS（Virtual Machine Control Structure）是 Intel 硬件用于保存 Guest/Host 状态的内存结构，定义于 `arch/x86/kvm/vmx/vmcs.h:30`：

```c
struct vmcs {
    struct vmcs_hdr hdr;   // revision_id:31, shadow_vmcs:1
    u32 abort;             // VM-abort 错误码
    char data[];           // 实际 VMCS 域（CPU 格式，不可直接访问）
};
```

KVM 通过 `vmcs_read*()` / `vmcs_write*()` 封装指令 `VMREAD` / `VMWRITE` 访问各域。

`struct loaded_vmcs`（`vmcs.h:70`）跟踪当前加载在某 CPU 上的 VMCS：

```c
struct loaded_vmcs {
    struct vmcs *vmcs;         // 实际 VMCS 页
    struct vmcs *shadow_vmcs;  // 影子 VMCS（嵌套虚拟化用）
    int cpu;                   // 当前加载的 CPU（-1 = 未加载）
    bool launched;             // 是否已 VMLAUNCH（还是用 VMRESUME）
    struct vmcs_host_state host_state; // 宿主 CR3/CR4/GS 缓存
    struct vmcs_controls_shadow controls_shadow; // 控制域影子
};
```

#### vcpu_vmx 结构

`arch/x86/kvm/vmx/vmx.h:203`：

```c
struct vcpu_vmx {
    struct kvm_vcpu vcpu;           // 必须为第一个字段
    struct vcpu_vt   vt;            // 通用 VT 状态（exit_reason 等）
    u8               fail;          // VMENTRY 失败标志

    struct loaded_vmcs vmcs01;      // L1 Guest 的 VMCS
    struct loaded_vmcs *loaded_vmcs;// 当前激活 VMCS（嵌套时指向 vmcs02）

    int  vpid;                      // VPID（TLB 标签）
    struct nested_vmx nested;       // 嵌套虚拟化状态（L2 支持）
    struct page *pml_pg;            // PML（Page Modification Log）日志页
    // ...
};
```

#### VM Entry / Exit 指令

```
  Host Kernel (Ring 0)
       |
       | VMLAUNCH / VMRESUME  (首次/后续进入)
       v
  Guest (Ring 0/1/2/3)
       |
       | 触发 VM-Exit 事件（外部中断、I/O、EPT violation...）
       v
  Host Kernel (Ring 0) -- 从 VMCS 读取 exit_reason
```

`arch/x86/kvm/vmx/vmx.c:7699`：

```c
vmx_vcpu_enter_exit(vcpu, __vmx_vcpu_run_flags(vmx));
// 内部调用 __vmx_vcpu_run()，包含 VMLAUNCH/VMRESUME 汇编指令
```

#### 控制域（VMCS Controls）

```
  VMCS 控制域分类
  +----------------------------------+
  | Pin-based VM-Execution Controls  |
  |  外部中断退出、NMI 退出...       |
  +----------------------------------+
  | Primary/Secondary/Tertiary Exec  |
  |  EPT 启用、VPID、RDTSC 拦截...  |
  +----------------------------------+
  | VM-Entry Controls                |
  |  加载 IA32_EFER, 64 位 Guest... |
  +----------------------------------+
  | VM-Exit Controls                 |
  |  保存/加载宿主 MSR...           |
  +----------------------------------+
```

### 5.2 AMD SVM

#### VMCB 结构

VMCB（Virtual Machine Control Block）是 AMD 对应 VMCS 的结构，定义于 `arch/x86/include/asm/svm.h:536`：

```c
struct vmcb {
    struct vmcb_control_area control;  // 拦截位图、ASID、nCR3 等控制字段
    struct vmcb_save_area    save;     // Guest 寄存器状态
};
```

`struct vmcb_control_area` 包含大量拦截字段（`svm.h` 枚举 `intercept_words`），如：

```
  INTERCEPT_CR0_READ / WRITE  -- 控制寄存器访问
  INTERCEPT_CPUID             -- CPUID 指令
  INTERCEPT_HLT               -- HLT 指令
  INTERCEPT_IOIO_PROT         -- I/O 端口保护（PIO）
  INTERCEPT_MSR_PROT          -- MSR 读写拦截
  INTERCEPT_VMRUN             -- 嵌套虚拟化
```

#### vcpu_svm 结构

`arch/x86/kvm/svm/svm.h:252`：

```c
struct vcpu_svm {
    struct kvm_vcpu vcpu;           // 公共部分
    struct vmcb *vmcb;              // 当前激活 VMCB 指针
    struct kvm_vmcb_info vmcb01;    // L1 Guest 的 VMCB
    u32  asid;                      // AMD ASID（类似 VPID）
    void *msrpm;                    // MSR 权限位图
    struct svm_nested_state nested; // 嵌套 SVM 状态
    u64  avic_physical_id_entry;    // AVIC（Advanced Virtual IC）
    // ...
};
```

#### VMRUN / #VMEXIT

AMD 使用 `VMRUN` 指令进入 Guest，`#VMEXIT` 异常退出。

### 5.3 VMX vs SVM 对比

| 特性           | Intel VMX                    | AMD SVM                       |
|----------------|------------------------------|-------------------------------|
| 进入 Guest     | VMLAUNCH / VMRESUME          | VMRUN                         |
| 退出 Guest     | VM-Exit（硬件机制）          | #VMEXIT（异常）               |
| 状态结构       | VMCS（CPU 管理）             | VMCB（内存结构，可直接访问）   |
| TLB 标记       | VPID                         | ASID                          |
| 内存虚拟化     | EPT（Extended Page Tables）  | NPT（Nested Page Tables）     |
| 虚拟中断       | vAPIC / Posted Interrupt     | AVIC（Advanced Virtual IC）   |
| 访问控制       | VMREAD/VMWRITE 指令          | 直接内存访问 VMCB             |

---

## 6. 内存虚拟化

### 6.1 地址空间层次

```
  Guest Virtual Address (GVA)
       |
       | Guest OS 页表（CR3 指向）
       v
  Guest Physical Address (GPA)
       |
       | EPT / NPT（由 KVM 管理）
       v
  Host Physical Address (HPA)
```

### 6.2 EPT（Extended Page Tables）

EPT 是 Intel 的硬件二级页表，由 KVM 维护，硬件自动完成 GPA -> HPA 的转换，无需软件介入（影子页表则每次都要陷入）。

EPT 页表结构（4 级，类似 x86-64 普通页表）：

```
  EPT PML4 (512 项)
      |
      v
  EPT PDP (512 项)
      |
      v
  EPT PD (512 项, 支持 2MB 大页)
      |
      v
  EPT PT (512 项, 4KB 页)
      |
      v
  Host Physical Page
```

KVM 中 EPT 条目称为 SPTE（Shadow PTE），管理于 `arch/x86/kvm/mmu/`。

### 6.3 影子页表（Shadow Page Tables）

当不支持 EPT（老旧 CPU）时，KVM 使用软件影子页表将 GVA 直接映射到 HPA：

```
  Guest CR3 (GPA) --> 影子 CR3 (HPA)

  影子页表 = Guest 页表 x EPT 映射的复合
  每次 Guest 修改 CR3 或页表 --> VM-Exit --> KVM 重建影子页表
```

### 6.4 TDP MMU（Two-Dimensional Paging MMU）

`arch/x86/kvm/mmu/mmu.c:111`：

```c
bool __read_mostly tdp_mmu_enabled = true;
module_param_named(tdp_mmu, tdp_mmu_enabled, bool, 0444);
```

TDP MMU 是 EPT/NPT 的现代实现路径（`tdp_mmu.c`），相比传统路径：
- 不使用全局 `mmu_lock` 写锁，改用 RCU + 每页细粒度锁
- 支持并发 vCPU 同时缺页处理
- 通过 `kvm_mmu_page.tdp_mmu_page` 标志区分

### 6.5 缺页处理流程

`arch/x86/kvm/mmu/mmu.c:4791` `direct_page_fault()`：

```
  EPT violation (VM-Exit)
       |
       v
  kvm_mmu_page_fault()  [mmu.c:6395]
       |
       +-- handle_mmio_page_fault()  // MMIO 保留位检测
       |
       +-- kvm_mmu_do_page_fault()
       |    |
       |    +-- kvm_tdp_page_fault()  [mmu.c:4920]  (TDP 路径)
       |    |    --> direct_page_fault()
       |    |         |
       |    |         +-- fast_page_fault()         // 快速路径（只改写保护位）
       |    |         +-- kvm_mmu_faultin_pfn()     // 获取 Host PFN
       |    |         +-- direct_map()              // 建立 SPTE 映射
       |    |
       |    +-- kvm_mmu_page_fault() 影子页表路径   (非 EPT)
```

### 6.6 Memory Slot 管理

memslot 采用双缓冲（`kvm_host.h:789`），热路径通过 SRCU 无锁读取：

```
  Active Memslots [i][active_idx]    <-- vCPU 读取（SRCU 保护）
  Inactive Memslots [i][1-active_idx] <-- 修改中

  更新步骤：
  1. 复制 active 到 inactive
  2. 修改 inactive
  3. rcu_assign_pointer 切换 active
  4. synchronize_srcu 等待旧读者
  5. 更新另一份（使两份一致）
```

---

## 7. I/O 虚拟化

### 7.1 I/O 总线抽象

KVM 定义了多条虚拟总线（`kvm_host.h:214`）：

```c
enum kvm_bus {
    KVM_MMIO_BUS,           // MMIO 访问
    KVM_PIO_BUS,            // x86 PIO（IN/OUT 指令）
    KVM_VIRTIO_CCW_NOTIFY_BUS, // s390 virtio
    KVM_FAST_MMIO_BUS,      // 快速 MMIO（写操作忽略返回值）
    KVM_IOCSR_BUS,          // LoongArch IOCSR
    KVM_NR_BUSES
};
```

每条总线是 `struct kvm_io_bus`，内部按地址范围排序，查找用二分搜索。

### 7.2 MMIO 拦截

```
  Guest 访问未映射 GPA
       |
       v
  EPT Misconfiguration / EPT Violation (VM-Exit)
       |
       v
  kvm_mmu_page_fault()
       |
       v
  handle_mmio_page_fault()  // 检查 RSVD 位
       |
       +-- 若该 GPA 对应 MMIO 区域:
       |    kvm_io_bus_write() --> 查找 kvm_io_bus
       |    --> 调用注册设备的 write() 回调
       |        (内核模拟：APIC、PIT 等)
       |
       +-- 若无内核设备处理:
            vcpu->run->exit_reason = KVM_EXIT_MMIO
            填充 run->mmio.{phys_addr, data, len, is_write}
            --> 返回用户态 (QEMU 处理)
```

### 7.3 PIO 拦截

x86 IN/OUT 指令触发 VM-Exit（EXIT_REASON_IO_INSTRUCTION）：

```
  Guest IN/OUT 指令
       |
       v
  vmx_handle_exit() --> handle_io()
       |
       +-- kvm_fast_pio_in/out()   // 尝试内核快速路径
       |
       +-- 若无内核设备:
            vcpu->run->exit_reason = KVM_EXIT_IO
            填充 run->io.{direction, size, port, count}
            --> 返回用户态 (QEMU 处理)
```

### 7.4 合并 MMIO（Coalesced MMIO）

对于频繁写入且无需读取返回值的 MMIO（如帧缓冲），KVM 提供合并优化：写操作放入环形缓冲区，批量处理，减少 VM-Exit 次数。

`virt/kvm/coalesced_mmio.c` + `kvm_host.h:834`：

```c
struct kvm {
    struct kvm_coalesced_mmio_ring *coalesced_mmio_ring;
    // ...
};
```

### 7.5 ioeventfd 与 irqfd

```
  ioeventfd（QEMU --> Guest）
  Guest 写 MMIO/PIO
    --> KVM 检测 ioeventfd 匹配 --> eventfd_signal()
    --> QEMU 收到通知 (不需要 VM-Exit 返回用户态)

  irqfd（设备 --> Guest 注入中断）
  物理设备 MSI / 软件 eventfd_write()
    --> irqfd_wakeup() --> kvm_set_irq()
    --> 直接注入到 Guest APIC（可绕过 QEMU）
```

API: `include/uapi/linux/kvm.h:1283` `KVM_IRQFD`，`line:1286` `KVM_IOEVENTFD`。

### 7.6 virtio 协作

virtio 是 KVM 主要使用的半虚拟化 I/O 框架。Guest 通过 virtqueue（共享内存环形缓冲区）与宿主通信，KVM/QEMU 实现 virtio 后端。详见 virtio 子系统文档。

---

## 8. 中断虚拟化

### 8.1 vAPIC（虚拟 APIC）

KVM 在内核中模拟 Local APIC（LAPIC），主要实现于 `arch/x86/kvm/lapic.c`。vAPIC 页（4KB）被映射入 VMCS，硬件可直接读写部分 APIC 寄存器（如 EOI、TPR），无需 VM-Exit。

```
  Guest 写 APIC MSR / 访问 APIC 内存映射区
       |
       +-- TPR / EOI（APICv 加速）: 硬件直接处理，无 VM-Exit
       |
       +-- 其他寄存器: VM-Exit --> KVM lapic 模拟
```

### 8.2 Posted Interrupt（发布中断）

Intel 的 APICv 特性，允许物理设备（IOMMU / 网卡）直接将中断投递到 vCPU，不触发 VM-Exit。

```
  外部设备产生 MSI 中断
       |
       v
  IOMMU / Interrupt Remapping
       |
       v
  Posted Interrupt Descriptor (pi_desc) [in vmx.h / kvm_vcpu_hv]
       |
       v
  CPU 收到 POSTED_INTR_VECTOR
       |
  若 vCPU 正在运行:
       +-- 直接处理（不退出 Guest）
  若 vCPU 未运行（halted）:
       +-- 修改 pi_desc.ON 位，kick vCPU
```

`arch/x86/kvm/vmx/vmx.c:4475` `vmx_deliver_posted_interrupt()`：

```c
static int vmx_deliver_posted_interrupt(struct kvm_vcpu *vcpu, int vector) {
    // ...
    __vmx_deliver_posted_interrupt(vcpu, &vt->pi_desc, vector);
    // pi_desc 写入后 CPU 自动处理
}
```

### 8.3 IRQ 注入流程

```
  QEMU 调用 ioctl(vcpu_fd, KVM_INTERRUPT, &irq)
  或
  KVM 内核 kvm_inject_pending_timer_irqs()
       |
       v
  kvm_apic_set_irq()
       |
       v
  kvm_irq_delivery_to_apic()
       |
  若 vCPU 在运行: --> posted interrupt 或 kick
  若 vCPU 在 halt: --> kvm_vcpu_wake_up()
       |
       v
  vcpu_enter_guest() 前:
  kvm_x86_ops.inject_irq() / inject_nmi()
       |
       v
  VMCS VM-Entry Interruption Information 字段写入
       |
       v
  VMENTRY --> Guest 收到中断
```

### 8.4 中断控制器模拟

KVM 内核模拟以下中断控制器：

| 组件     | 源文件                       | 说明                        |
|----------|------------------------------|-----------------------------|
| i8259 PIC | `arch/x86/kvm/i8259.c`      | 8259A 可编程中断控制器      |
| ioapic   | `arch/x86/kvm/ioapic.c`     | IOAPIC，GSI 路由             |
| LAPIC    | `arch/x86/kvm/lapic.c`      | 本地 APIC，定时器/IPI        |
| i8254 PIT | `arch/x86/kvm/i8254.c`      | 可编程定时器                 |
| irq routing | `virt/kvm/irqchip.c`     | GSI -> chip/pin 路由表      |

---

## 9. 时钟虚拟化

### 9.1 kvmclock

kvmclock 是 KVM 提供的半虚拟化时钟，通过共享内存页（`struct pvclock_vcpu_time_info`）将宿主 TSC 信息传递给 Guest，避免 Guest 频繁 RDTSC VM-Exit。

数据结构（`arch/x86/kvm/x86.c:3314`）：

```c
struct pvclock_vcpu_time_info hv_clock = {
    .tsc_timestamp   = tsc_timestamp,    // Guest TSC 基准
    .system_time     = kernel_ns,         // 对应的纳秒时间
    .tsc_to_system_mul = ...,             // 频率转换乘数
    .tsc_shift       = ...,               // 频率转换移位
    .flags           = ...,               // PVCLOCK_TSC_STABLE_BIT 等
};
```

Guest 读时间（不需要 VM-Exit）：

```
  Guest rdtsc --> tsc_timestamp
  guest_time = system_time + ((tsc - tsc_timestamp) * tsc_to_system_mul) >> tsc_shift
```

更新由 `kvm_guest_time_update()` 在 VM-Entry 前完成（`x86.c:3312`）。

### 9.2 TSC 偏移

每个 vCPU 维护 TSC 偏移（`arch/x86/kvm/x86.c:2708`）：

```c
static void kvm_vcpu_write_tsc_offset(struct kvm_vcpu *vcpu, u64 l1_offset) {
    vcpu->arch.l1_tsc_offset = l1_offset;
    vcpu->arch.tsc_offset = l1_offset;
    kvm_x86_call(write_tsc_offset)(vcpu);  // 写入 VMCS TSC_OFFSET 字段
}
```

Guest TSC = Host TSC + tsc_offset，使 Guest 感知到从启动以来的虚拟时间。

迁移（vCPU 在不同物理 CPU 间切换）时，KVM 重新计算偏移以保持 TSC 单调性。

### 9.3 Steal Time

当 vCPU 被宿主调度器抢占（物理 CPU 时间被其他进程占用），KVM 通过 steal time 机制告知 Guest：

```
  kvm_steal_time_set_preempted() [x86.c:5238]
       |
       v
  写入 struct kvm_steal_time 共享页的 steal 字段
       |
       v
  Guest 读取 steal time --> 调整虚拟时钟 / 调度优先级
```

Guest MSR `MSR_KVM_STEAL_TIME` 指向宿主分配的共享页（HVA）。

### 9.4 时钟虚拟化全景

```
  Host TSC（物理硬件）
       |
       | + tsc_offset（per vCPU）
       v
  Guest TSC（虚拟 TSC）
       |
       | pvclock 转换公式
       v
  Guest 时间（纳秒）
       |
       | - steal_time（被抢占的时间）
       v
  Guest 感知的"有效"时间
```

---

## 10. KVM 与 eBPF / 性能计数器

### 10.1 KVM PMU 虚拟化

KVM 支持将宿主 PMU（Performance Monitoring Unit）虚拟化给 Guest（`arch/x86/kvm/pmu.c`）：

```
  Guest RDPMC / WRMSR(MSR_IA32_PERFCTR*)
       |
       v
  VM-Exit --> kvm_pmu_handle_event()
       |
       +-- 若允许直通 (perf passthrough): 映射物理计数器
       +-- 若软件模拟: kvm 维护虚拟计数器状态
```

### 10.2 kvm_vcpu_stat 统计

每个 vCPU 维护详细统计（`struct kvm_vcpu_stat`），通过 debugfs 暴露：

常见计数器（`arch/x86/kvm/x86.h` / `kvm_host.h`）：

```
  exits          -- 总 VM-Exit 次数
  fpu_reload     -- FPU 状态重载次数
  halt_exits     -- HLT 退出次数
  halt_wakeup    -- HLT 唤醒次数
  irq_exits      -- 中断导致的 VM-Exit
  mmio_exits     -- MMIO VM-Exit
  pf_fixed       -- EPT 缺页（已修复）
  pf_emulate     -- 需要指令模拟的缺页
  tlb_flush      -- TLB 刷新次数
  request_irq_exits -- IRQ 窗口 VM-Exit
```

### 10.3 KVM selftests

`tools/testing/selftests/kvm/` 目录包含 KVM 的用户态测试框架，可用于：
- 单元测试各类 VM-Exit 路径
- 测试 EPT / MMU 行为
- 验证嵌套虚拟化
- 性能基准测试（`dirty_log_perf_test` 等）

### 10.4 perf kvm 子命令

```bash
perf kvm stat record -a      # 录制 KVM 统计
perf kvm stat report         # 报告 VM-Exit 分布
perf kvm top                 # 实时显示热点 exit
```

底层依赖内核 tracepoint（`trace/events/kvm.h`），如 `kvm_entry`、`kvm_exit`、`kvm_page_fault` 等。

---

## 11. /dev/kvm 接口

### 11.1 文件描述符层次

```
  /dev/kvm (全局 fd)
      |
      +-- ioctl(KVM_CREATE_VM) --> vm_fd (匿名 inode)
      |        |
      |        +-- ioctl(KVM_CREATE_VCPU, id) --> vcpu_fd (匿名 inode)
      |        |        |
      |        |        +-- ioctl(KVM_RUN)
      |        |        +-- mmap() --> struct kvm_run (共享页)
      |        |
      |        +-- ioctl(KVM_CREATE_DEVICE) --> device_fd
```

### 11.2 /dev/kvm ioctl（全局）

| ioctl                    | 编号   | 功能                        |
|--------------------------|--------|-----------------------------|
| `KVM_GET_API_VERSION`    | 0x00   | 返回 KVM API 版本（当前为 12）|
| `KVM_CREATE_VM`          | 0x01   | 创建 VM，返回 vm_fd         |
| `KVM_CHECK_EXTENSION`    | 0x03   | 查询能力（KVM_CAP_*）       |
| `KVM_GET_VCPU_MMAP_SIZE` | 0x04   | kvm_run 页大小              |
| `KVM_GET_SUPPORTED_CPUID`| 0x05   | 获取支持的 CPUID            |

### 11.3 VM fd ioctl

| ioctl                       | 编号   | 功能                              |
|-----------------------------|--------|-----------------------------------|
| `KVM_CREATE_VCPU`           | 0x41   | 创建 vCPU，返回 vcpu_fd          |
| `KVM_SET_USER_MEMORY_REGION`| 0x46   | 注册 GPA->HVA 内存槽             |
| `KVM_SET_USER_MEMORY_REGION2`| 0x49  | 同上，支持 guest_memfd           |
| `KVM_CREATE_IRQCHIP`        | 0x60   | 创建内核虚拟中断控制器            |
| `KVM_IRQ_LINE`              | 0x61   | 设置中断线电平                    |
| `KVM_SET_GSI_ROUTING`       | 0x6a   | 设置 GSI -> chip/pin 路由        |
| `KVM_IRQFD`                 | 0x76   | 绑定 eventfd 到 IRQ              |
| `KVM_IOEVENTFD`             | 0x79   | 绑定 eventfd 到 MMIO/PIO 地址   |
| `KVM_SET_CLOCK`             | 0x7b   | 设置虚拟时钟                     |
| `KVM_GET_DIRTY_LOG`         | 0x42   | 获取脏页位图                     |
| `KVM_ENABLE_CAP`            | 0xa3   | 启用扩展能力                     |

### 11.4 vCPU fd ioctl

| ioctl              | 编号   | 功能                              |
|--------------------|--------|-----------------------------------|
| `KVM_RUN`          | 0x80   | 进入 Guest 运行（核心调用）       |
| `KVM_GET_REGS`     | 0x81   | 获取通用寄存器                    |
| `KVM_SET_REGS`     | 0x82   | 设置通用寄存器                    |
| `KVM_GET_SREGS`    | 0x83   | 获取段寄存器 / 控制寄存器         |
| `KVM_SET_SREGS`    | 0x84   | 设置段寄存器 / 控制寄存器         |
| `KVM_TRANSLATE`    | 0x85   | GVA -> GPA 地址转换              |
| `KVM_INTERRUPT`    | 0x86   | 注入虚拟中断                     |
| `KVM_GET_MSRS`     | 0x88   | 批量读取 MSR                     |
| `KVM_SET_MSRS`     | 0x89   | 批量写入 MSR                     |
| `KVM_SET_CPUID2`   | 0x90   | 设置 CPUID 叶子                  |
| `KVM_GET_LAPIC`    | 0x8e   | 获取 LAPIC 状态                  |
| `KVM_SET_LAPIC`    | 0x8f   | 设置 LAPIC 状态                  |
| `KVM_SET_TSC_KHZ`  | 0xa2   | 设置 TSC 频率                    |

### 11.5 struct kvm_run 关键字段

共享内存页，通过 `mmap(vcpu_fd)` 映射（`include/uapi/linux/kvm.h:223`）：

```c
struct kvm_run {
    // 输入（用户态 --> KVM）
    __u8 request_interrupt_window;  // 请求中断注入窗口
    __u8 immediate_exit;            // 立即退出 Guest

    // 输出（KVM --> 用户态）
    __u32 exit_reason;              // KVM_EXIT_* 原因码

    // 退出详情（union 按 exit_reason 选择）
    union {
        struct { __u8 direction; __u16 port; ... } io;    // KVM_EXIT_IO
        struct { __u64 phys_addr; __u8 data[8]; } mmio;  // KVM_EXIT_MMIO
        struct { __u64 nr; __u64 args[6]; } hypercall;   // KVM_EXIT_HYPERCALL
        // ...
    };
};
```

---

## 12. 源码目录文件一览

### 12.1 virt/kvm/ 目录（架构无关核心）

| 文件                | 功能                                          |
|---------------------|-----------------------------------------------|
| `kvm_main.c`        | KVM 入口，VM/vCPU 创建，ioctl 分发，内存管理 |
| `eventfd.c`         | irqfd / ioeventfd 实现                        |
| `irqchip.c`         | GSI 路由，中断控制器抽象                      |
| `coalesced_mmio.c`  | MMIO 合并优化                                 |
| `async_pf.c`        | 异步缺页（将缺页异步化，避免 vCPU 阻塞）      |
| `dirty_ring.c`      | Dirty Ring Buffer（高效脏页追踪）             |
| `guest_memfd.c`     | Guest 专属内存文件描述符（机密虚拟化）        |
| `pfncache.c`        | GPA -> PFN 缓存（避免重复 pin 页）            |
| `vfio.c`            | VFIO 设备直通集成                             |
| `binary_stats.c`    | 二进制统计接口                                |

### 12.2 arch/x86/kvm/ 目录

| 文件                | 功能                                          |
|---------------------|-----------------------------------------------|
| `x86.c`             | x86 KVM 主体，vcpu_enter_guest，时钟，MSR     |
| `lapic.c`           | Local APIC 模拟                               |
| `ioapic.c`          | IOAPIC 模拟                                   |
| `irq.c`             | x86 中断路由                                  |
| `i8259.c`           | 8259A PIC 模拟                                |
| `i8254.c`           | 8254 PIT 定时器模拟                           |
| `cpuid.c`           | CPUID 处理                                    |
| `emulate.c`         | 指令模拟器（处理无法直接执行的 Guest 指令）   |
| `mtrr.c`            | MTRR 内存类型寄存器模拟                       |
| `pmu.c`             | PMU 性能计数器虚拟化                          |
| `hyperv.c`          | Hyper-V 兼容层                                |
| `xen.c`             | Xen hypercall 兼容层                          |
| `smm.c`             | 系统管理模式（SMM）支持                       |
| `debugfs.c`         | KVM x86 调试文件                              |

### 12.3 arch/x86/kvm/vmx/ 目录（Intel VMX）

| 文件                | 功能                                          |
|---------------------|-----------------------------------------------|
| `vmx.c`             | VMX 主实现，vmx_vcpu_run，handle_exit         |
| `vmx.h`             | vcpu_vmx, kvm_vmx 结构体定义                  |
| `vmcs.h`            | vmcs, loaded_vmcs 结构体                      |
| `vmenter.S`         | `__vmx_vcpu_run` 汇编（VMLAUNCH/VMRESUME）    |
| `nested.c`          | 嵌套虚拟化（L2 Guest）                        |
| `pmu_intel.c`       | Intel PMU 虚拟化                              |

### 12.4 arch/x86/kvm/svm/ 目录（AMD SVM）

| 文件                | 功能                                          |
|---------------------|-----------------------------------------------|
| `svm.c`             | SVM 主实现，svm_vcpu_run，handle_exit         |
| `svm.h`             | vcpu_svm 结构体                               |
| `vmenter.S`         | `__svm_vcpu_run` 汇编（VMRUN）                |
| `nested.c`          | 嵌套 SVM                                      |
| `avic.c`            | AVIC（Advanced Virtual Interrupt Controller） |
| `sev.c`             | AMD SEV/SEV-ES（机密计算）                    |
| `pmu_amd.c`         | AMD PMU 虚拟化                                |

### 12.5 arch/x86/kvm/mmu/ 目录

| 文件                | 功能                                          |
|---------------------|-----------------------------------------------|
| `mmu.c`             | MMU 核心，缺页处理，影子/EPT 页表管理         |
| `tdp_mmu.c`         | TDP MMU（高并发 EPT 实现）                    |
| `mmu_internal.h`    | kvm_mmu_page（SPTE 页）结构体                 |
| `paging_tmpl.h`     | 影子页表模板（32/64/PAE 位模式）              |
| `spte.c` / `spte.h` | SPTE 操作封装                                 |

---

## 13. 调试工具

### 13.1 /sys/kernel/debug/kvm/

KVM 在 debugfs 下创建统计目录（`virt/kvm/kvm_main.c:6351`）：

```
  /sys/kernel/debug/kvm/
  +-- <pid>-<vm_fd>/          <- 每个 VM 一个目录
  |    +-- vcpu0/
  |    |    +-- pid           <- vCPU 对应线程 PID
  |    |    +-- halt_exits
  |    |    +-- irq_exits
  |    |    +-- exits
  |    |    +-- mmio_exits
  |    |    +-- pf_fixed
  |    |    +-- ...（其他 kvm_vcpu_stat 字段）
  |    +-- vcpu1/
  |    +-- ...
  +-- halt_poll_ns            <- 全局 halt 轮询参数
  +-- remote_tlb_flush        <- 全局 TLB 刷新统计
```

读取方法：

```bash
cat /sys/kernel/debug/kvm/*/vcpu0/exits
# 或通过 binary stats fd
ioctl(vcpu_fd, KVM_GET_STATS_FD)  -> 二进制格式统计
```

### 13.2 perf kvm

```bash
# 实时显示 VM-Exit 热点
perf kvm top

# 录制并分析
perf kvm stat record -a -- sleep 5
perf kvm stat report

# 典型输出（按 exit 类型分类）
#  VM-EXIT                 Samples  Samples%  Time%   ...
#  EXTERNAL_INTERRUPT     1000000    45.2%   32.1%
#  MSR_READ                200000     9.1%    5.2%
#  EPT_VIOLATION            50000     2.3%   18.4%
```

### 13.3 KVM Tracepoints

`trace/events/kvm.h` 定义了丰富的 tracepoint：

| Tracepoint               | 触发时机                        |
|--------------------------|---------------------------------|
| `kvm_entry`              | vCPU 进入 Guest 前              |
| `kvm_exit`               | VM-Exit 发生后                  |
| `kvm_page_fault`         | EPT/NPT 缺页处理                |
| `kvm_inj_virq`           | 向 Guest 注入虚拟中断           |
| `kvm_mmu_spte_requested` | 请求建立 SPTE                   |
| `kvm_write_tsc_offset`   | 写入 TSC 偏移                   |
| `kvm_unmap_hva_range`    | HVA 范围 unmap（MMU notifier）  |

使用方法：

```bash
# 启用 tracepoint
echo 1 > /sys/kernel/debug/tracing/events/kvm/kvm_exit/enable

# 查看输出
cat /sys/kernel/debug/tracing/trace_pipe

# 或用 perf trace
perf trace -e kvm:kvm_exit sleep 1
```

### 13.4 常用内核参数

```bash
# 模块加载参数（/sys/module/kvm/parameters/）
kvm.tdp_mmu=1           # 启用/禁用 TDP MMU
kvm.halt_poll_ns=50000  # halt 轮询时间（纳秒）
kvm.eager_page_split=1  # 积极拆分大页

# x86 特定（/sys/module/kvm_intel/parameters/）
kvm_intel.ept=1         # 启用 EPT
kvm_intel.enable_apicv=1# 启用 APICv
kvm_intel.nested=1      # 启用嵌套虚拟化
kvm_intel.enable_pml=1  # 启用 PML（脏页日志）
```

---

## 14. VMCS/VMCB 字段深度解析

### 14.1 VMCS 字段编码规则

Intel VMX VMCS 字段通过 16 位编码索引，定义于 `arch/x86/include/asm/vmx.h`。编码格式如下：

```
  VMCS 字段编码（16 位）
  +--------+-------+------+------+
  | [15:14]| [13:11]| [10] | [9:0]|
  | 访问类型| 宽度   | 保留  | 索引 |
  +--------+-------+------+------+

  访问类型:
    00 = Full （完整读写）
    01 = High （64 位高 32 位）

  宽度:
    00 = 16 位
    01 = 64 位
    10 = 32 位
    11 = 自然宽度（32/64 视模式）

  示例：
    GUEST_RIP = 0x0000681e
      访问类型=00(Full), 宽度=11(NW), 索引=0x0f
    GUEST_CR0 = 0x00006800
      访问类型=00(Full), 宽度=11(NW), 索引=0x00
```

### 14.2 VMCS 字段完整分类

VMCS 字段按功能分为六大类，编码范围对应不同的区域（`arch/x86/include/asm/vmx.h:230` 起枚举定义）：

```
  VMCS 字段分类总览
  ┌─────────────────────────────────────────────────────┐
  │ Guest 状态区 (Guest-State Area)                      │
  │  控制寄存器: GUEST_CR0(0x6800) GUEST_CR3 GUEST_CR4  │
  │  段寄存器:   GUEST_CS_BASE GUEST_SS_BASE ...         │
  │  通用寄存器: GUEST_RSP(0x681c) GUEST_RIP(0x681e)    │
  │  MSR 镜像:  GUEST_IA32_EFER(0x2806)                 │
  │  VMCS Link: VMCS_LINK_POINTER(0x2800) = -1 (L1)     │
  ├─────────────────────────────────────────────────────┤
  │ Host 状态区 (Host-State Area)                        │
  │  HOST_CR0(0x6c00) HOST_CR3 HOST_CR4                  │
  │  HOST_RSP(0x6c14) HOST_RIP(0x6c16)                  │
  │  HOST_FS_BASE HOST_GS_BASE HOST_TR_BASE              │
  ├─────────────────────────────────────────────────────┤
  │ VM-Execution 控制区                                   │
  │  PIN_BASED(0x4000) CPU_BASED(0x4002)                 │
  │  SECONDARY(0x401e) TERTIARY(独立 MSR)                │
  │  EXCEPTION_BITMAP(0x4004)                            │
  │  CR0/CR4 GUEST_HOST_MASK / READ_SHADOW               │
  │  EPT_POINTER(0x201a) VPID(0x0) TSC_OFFSET(0x2010)   │
  ├─────────────────────────────────────────────────────┤
  │ VM-Entry 控制区                                       │
  │  VM_ENTRY_CONTROLS(0x4012)                           │
  │  VM_ENTRY_INTR_INFO_FIELD(0x4016) ← 注入中断/异常   │
  │  VM_ENTRY_EXCEPTION_ERROR_CODE(0x4018)               │
  ├─────────────────────────────────────────────────────┤
  │ VM-Exit 控制区                                        │
  │  VM_EXIT_CONTROLS(0x400c)                            │
  │  VM_EXIT_REASON(0x4402) ← 最重要的只读字段           │
  │  EXIT_QUALIFICATION(0x6400) ← 附加信息               │
  │  VM_EXIT_INTR_INFO(0x4404) ← 异常向量信息            │
  ├─────────────────────────────────────────────────────┤
  │ VM-Exit 信息区 (只读)                                  │
  │  VM_INSTRUCTION_ERROR(0x4400)                        │
  │  IDT_VECTORING_INFO_FIELD(0x4408)                    │
  │  GUEST_LINEAR_ADDRESS(0x640a) ← 缺页时的线性地址     │
  └─────────────────────────────────────────────────────┘
```

### 14.3 关键 VMCS 字段详解

#### Pin-Based VM-Execution Controls（`arch/x86/include/asm/vmx.h:89`）

```
  PIN_BASED_EXT_INTR_MASK    (bit 0) = 外部中断引起 VM-Exit
  PIN_BASED_NMI_EXITING      (bit 3) = NMI 引起 VM-Exit
  PIN_BASED_VIRTUAL_NMIS     (bit 5) = 虚拟 NMI（配合 NMI-Window Exiting）
  PIN_BASED_VMX_PREEMPTION_TIMER (bit 6) = VMX 抢占定时器
  PIN_BASED_POSTED_INTR      (bit 7) = Posted Interrupt 启用
```

#### Primary Processor-Based Controls（`arch/x86/include/asm/vmx.h:28`）

```
  CPU_BASED_HLT_EXITING          (bit 7)  = HLT 指令 VM-Exit
  CPU_BASED_USE_TSC_OFFSETTING   (bit 3)  = TSC 偏移启用（kvmclock）
  CPU_BASED_CR8_LOAD_EXITING     (bit 19) = CR8 写引发 VM-Exit（TPR shadow 关闭时）
  CPU_BASED_TPR_SHADOW           (bit 21) = 虚拟 TPR（APICv）
  CPU_BASED_RDTSC_EXITING        (bit 12) = RDTSC VM-Exit（未启用 TSC scaling 时）
  CPU_BASED_USE_MSR_BITMAPS      (bit 28) = 使用 MSR 位图（性能关键）
  CPU_BASED_ACTIVATE_SECONDARY_CONTROLS (bit 31) = 启用二级控制
```

#### Secondary Processor-Based Controls（`arch/x86/include/asm/vmx.h:56`）

```
  SECONDARY_EXEC_ENABLE_EPT              = EPT 启用（二级页表）
  SECONDARY_EXEC_ENABLE_VPID             = VPID 启用（TLB 标记隔离）
  SECONDARY_EXEC_UNRESTRICTED_GUEST      = 不限制 Guest（PE=0 时）
  SECONDARY_EXEC_VIRTUALIZE_APIC_ACCESSES= APIC 访问虚拟化
  SECONDARY_EXEC_APIC_REGISTER_VIRT      = APIC 寄存器虚拟化（APICv）
  SECONDARY_EXEC_VIRTUAL_INTR_DELIVERY   = 虚拟中断投递（APICv）
  SECONDARY_EXEC_ENABLE_PML              = Page Modification Logging（脏页加速）
  SECONDARY_EXEC_ENABLE_XSAVES          = XSAVES/XRSTORS 支持
  SECONDARY_EXEC_TSC_SCALING             = TSC 频率缩放
  SECONDARY_EXEC_NOTIFY_VM_EXITING       = 通知性 VM-Exit（Notify Window）
```

#### VM-Entry Interruption Information Field

用于在进入 Guest 时注入中断或异常（`arch/x86/include/asm/vmx.h:307`）：

```
  VM_ENTRY_INTR_INFO_FIELD (0x4016)
  ┌────────────────────────────────────────────────────┐
  │ [31]    Valid (1=有效)                              │
  │ [30:28] Interruption Type:                          │
  │          000 = External interrupt                   │
  │          010 = NMI                                  │
  │          011 = Hardware exception                   │
  │          100 = Software interrupt (INT n)           │
  │          101 = Privileged software exception        │
  │          110 = Software exception (INT3/INTO)       │
  │          111 = Other event                          │
  │ [27]    Deliver error code (1=需要压栈错误码)       │
  │ [7:0]   Vector (中断/异常向量号 0-255)              │
  └────────────────────────────────────────────────────┘
```

KVM 注入路径（`arch/x86/kvm/vmx/vmx.c`）：

```c
// 注入外部中断示例
vmcs_write32(VM_ENTRY_INTR_INFO_FIELD,
    irq | INTR_TYPE_EXT_INTR | INTR_INFO_VALID_MASK);
```

### 14.4 VMCS 访问方式与性能

KVM 通过 `VMREAD`/`VMWRITE` 指令访问 VMCS，每次指令约 20-40 ns（相比普通内存访问慢 10 倍）。为此 KVM 使用 `controls_shadow` 缓存常用控制域的当前值，避免重复 VMREAD：

```
  arch/x86/kvm/vmx/vmcs.h
  struct vmcs_controls_shadow {
      u32 pin;              // PIN_BASED_VM_EXEC_CONTROL 的缓存
      u32 exec;             // CPU_BASED_VM_EXEC_CONTROL
      u32 secondary_exec;   // SECONDARY_VM_EXEC_CONTROL
      u64 tertiary_exec;    // 三级控制
      u32 entry;            // VM_ENTRY_CONTROLS
      u32 exit;             // VM_EXIT_CONTROLS
  };
```

### 14.5 VMCB 字段结构（AMD SVM）

VMCB 与 VMCS 功能对应但实现不同，可直接作为内存结构访问（`arch/x86/include/asm/svm.h`）：

```
  struct vmcb_control_area {
    ┌────────────────────────────────────────────────┐
    │ intercept_cr (CR 读写拦截位图)                   │
    │ intercept_dr (DR 读写拦截位图)                   │
    │ intercept_exceptions (异常拦截位图，每位一个向量) │
    │ intercept[MAX_INTERCEPT] (其余指令拦截位图)      │
    │ pause_filter_thresh / pause_filter_count         │
    │ iopm_base_pa (I/O 权限位图物理地址)              │
    │ msrpm_base_pa (MSR 权限位图物理地址)             │
    │ tsc_offset (TSC 偏移，同 VMCS)                  │
    │ asid (类似 VPID 的 TLB 标识)                    │
    │ tlb_ctl (TLB 控制)                               │
    │ int_ctl (虚拟中断控制，AVIC 相关)                │
    │ int_vector / int_state (注入中断状态)            │
    │ exit_code / exit_info_1 / exit_info_2 (退出信息) │
    │ exit_int_info (等效 IDT vectoring info)          │
    │ nested_ctl (NPT / SEV 控制位)                    │
    │ virt_ext (AVIC / vGIF 扩展)                      │
    │ nested_cr3 (nCR3，NPT 根页表)                    │
    └────────────────────────────────────────────────┘
  };
```

---

## 15. VM-Exit 处理流程深度分析

### 15.1 处理函数分发表

VMX 定义了完整的 VM-Exit 处理函数指针数组，位于 `arch/x86/kvm/vmx/vmx.c:6402`：

```c
static int (*kvm_vmx_exit_handlers[])(struct kvm_vcpu *vcpu) = {
    [EXIT_REASON_EXCEPTION_NMI]       = handle_exception_nmi,
    [EXIT_REASON_EXTERNAL_INTERRUPT]  = handle_external_interrupt,
    [EXIT_REASON_TRIPLE_FAULT]        = handle_triple_fault,
    [EXIT_REASON_IO_INSTRUCTION]      = handle_io,        // line 6407
    [EXIT_REASON_CR_ACCESS]           = handle_cr,
    [EXIT_REASON_MSR_READ]            = kvm_emulate_rdmsr,
    [EXIT_REASON_MSR_WRITE]           = kvm_emulate_wrmsr,
    [EXIT_REASON_HLT]                 = kvm_emulate_halt,
    [EXIT_REASON_CPUID]               = kvm_emulate_cpuid,
    [EXIT_REASON_EPT_VIOLATION]       = handle_ept_violation, // line 6438
    [EXIT_REASON_EPT_MISCONFIG]       = handle_ept_misconfig,
    [EXIT_REASON_VMCALL]              = kvm_emulate_hypercall,
    [EXIT_REASON_APIC_ACCESS]         = handle_apic_access,
    [EXIT_REASON_APIC_WRITE]          = handle_apic_write,
    [EXIT_REASON_PML_FULL]            = handle_pml_full,   // line 6448
    [EXIT_REASON_PREEMPTION_TIMER]    = handle_preemption_timer,
    [EXIT_REASON_BUS_LOCK]            = handle_bus_lock_vmexit,
    [EXIT_REASON_NOTIFY]              = handle_notify,
    // ...共计 40+ 个处理函数
};
```

`__vmx_handle_exit()` 函数（`vmx.c:6850` 起）执行实际分发：

```
  __vmx_handle_exit(vcpu, exit_fastpath)
   |
   +-- 1. 读取 exit_reason（来自 vt->exit_reason）
   |
   +-- 2. 检查 failed_vmentry 标志
   |       失败 --> handle_failed_vmentry()
   |
   +-- 3. 快速路径优先（retpoline 优化分支）
   |       EXIT_REASON_MSR_WRITE    --> kvm_emulate_wrmsr()
   |       EXIT_REASON_HLT         --> kvm_emulate_halt()
   |       EXIT_REASON_EPT_MISCONFIG --> handle_ept_misconfig()
   |       ...
   |
   +-- 4. 通用分发
   |       exit_handler_index = exit_reason.basic
   |       if (exit_handler_index >= kvm_vmx_max_exit_handlers)
   |           goto unexpected_vmexit
   |       return kvm_vmx_exit_handlers[exit_handler_index](vcpu)
   |
   +-- 5. unexpected_vmexit
           dump_vmcs(vcpu)
           kvm_prepare_unexpected_reason_exit(vcpu, reason)
```

### 15.2 典型 VM-Exit 处理详解

#### EPT Violation 处理（`vmx.c:6035`）

```
  handle_ept_violation(vcpu)
   |
   +-- 读取 EXIT_QUALIFICATION（fault 信息）
   |     [0]:   read-access      [1]: write-access
   |     [2]:   execute-access   [3]: 物理地址是否已经在 EPT 表中
   |     [7:3]: 实际访问权限
   |
   +-- 读取 GUEST_PHYSICAL_ADDRESS（出错的 GPA）
   |
   +-- 判断是否为 MMIO（保留位被设置）
   |     是 --> handle_mmio_page_fault()
   |
   +-- kvm_mmu_page_fault(vcpu, gpa, error_code)
           --> direct_page_fault() / kvm_tdp_mmu_map()
```

#### EPT Misconfig 处理（`vmx.c:6068`）

EPT Misconfig 在 EPT 条目配置错误时触发，KVM 故意利用此特性实现 MMIO 加速：在 MMIO GPA 对应的 EPT 条目中设置保留位，使每次 Guest 访问该地址时触发 EPT Misconfig 而非通用缺页，从而快速识别 MMIO 区域。

```
  handle_ept_misconfig(vcpu)
   |
   +-- 读取 GUEST_PHYSICAL_ADDRESS
   |
   +-- kvm_mmu_page_fault() with PFERR_RSVD_MASK
   |
   +-- handle_mmio_page_fault()
   |     --> 查找 kvm_io_bus 设备
   |     --> 若内核模拟设备：直接调用 write()/read()
   |     --> 否则：KVM_EXIT_MMIO --> 用户态
```

#### MSR 访问处理

MSR 访问通过位图（MSR Bitmap）实现零成本的直通或精确拦截：

```
  MSR Bitmap 结构（4KB 页，共 4 区域）
  ┌───────────────────────────────────┐
  │ [0x000..0x3ff] 低 MSR 读拦截位图  │
  │ [0x400..0x7ff] 高 MSR 读拦截位图  │
  │ [0x800..0xbff] 低 MSR 写拦截位图  │
  │ [0xc00..0xfff] 高 MSR 写拦截位图  │
  └───────────────────────────────────┘

  bit = 0 --> MSR 访问直通（无 VM-Exit）
  bit = 1 --> MSR 访问 VM-Exit --> kvm_emulate_rdmsr/wrmsr

  常见直通 MSR（不拦截）:
    IA32_GS_BASE, IA32_FS_BASE, IA32_KERNEL_GS_BASE
    MSR_CSTAR, MSR_LSTAR, MSR_SYSCALL_MASK（SYSCALL 指令相关）

  常见拦截 MSR（需处理）:
    IA32_EFER   --> 控制 LME/LMA（64 位切换）
    IA32_APIC_BASE --> APIC 模式切换
    MSR_KVM_SYSTEM_TIME --> kvmclock 注册
```

#### NMI/Exception 处理（`vmx.c:5477`）

```
  handle_exception_nmi(vcpu)
   |
   +-- 读取 VM_EXIT_INTR_INFO（向量、类型、错误码有效标志）
   |
   +-- is_nmi(intr_info) --> handle_nmi_induction()
   |
   +-- is_page_fault(intr_info) --> kvm_handle_page_fault()
   |     --> kvm_mmu_page_fault()（影子页表路径）
   |
   +-- is_invalid_opcode(intr_info) --> handle_ud()
   |     --> x86 指令模拟（emulate.c）
   |
   +-- is_breakpoint(intr_info) --> handle_exception_coalesced()
   |
   +-- 其他异常 --> kvm_requeue_exception()（重新注入到 Guest）
```

### 15.3 VM-Exit 性能优化

KVM 为减少 VM-Exit 开销采取了多重优化策略：

```
  优化策略总览
  ┌──────────────────────────────────────────────────────┐
  │ 1. MSR Bitmap                                         │
  │    直通高频 MSR，避免 VM-Exit 完全消除               │
  │                                                       │
  │ 2. APICv（虚拟 APIC 加速）                            │
  │    TPR/EOI/ISR 由硬件维护，无需 VM-Exit              │
  │    Posted Interrupt：中断直接投递，不打断 Guest       │
  │                                                       │
  │ 3. VPID（Virtual Processor ID）                       │
  │    VM-Entry/Exit 时保留 TLB，避免全局 TLB 刷新       │
  │                                                       │
  │ 4. EPT（Extended Page Tables）                        │
  │    GPA->HPA 硬件转换，消除影子页表 VM-Exit           │
  │    EPT Misconfig 加速 MMIO 识别                       │
  │                                                       │
  │ 5. Page Modification Logging（PML）                   │
  │    硬件记录脏页到 512 项日志页                         │
  │    满页才触发 VM-Exit（减少 99% 脏页 Exit）           │
  │                                                       │
  │ 6. 快速路径（EXIT_FASTPATH_*）                        │
  │    部分 Exit 在内核快速处理后直接 re-enter，不回用户态│
  │                                                       │
  │ 7. halt-polling                                       │
  │    HLT 后先自旋等待，再 schedule()，避免频繁上下文切换│
  └──────────────────────────────────────────────────────┘
```

---

## 16. EPT/NPT 嵌套分页深度分析

### 16.1 EPT 页表项（SPTE）格式

SPTE（Shadow Page Table Entry）即 EPT 的叶子条目，管理于 `arch/x86/kvm/mmu/spte.h`：

```
  EPT SPTE 位域（64 位）
  ┌────────────────────────────────────────────────────────────────┐
  │ [63]   Suppress #VE（VE 异常压制）                              │
  │ [62:52] 软件可用位（KVM 使用，如 Host-Writable、MMU-Writable） │
  │ [51:12] Host Physical Frame Number（HPA 的 PFN 部分）           │
  │ [11:8]  软件可用位                                               │
  │ [7]     Page-Size（1=大页：2MB 或 1GB）                         │
  │ [6]     Dirty（A/D 位开启时，写操作后硬件置 1）                 │
  │ [5]     Accessed（A/D 位开启时，任意访问后硬件置 1）            │
  │ [4:3]   EPT Memory Type (000=UC, 100=WB, 110=WT, 111=WC)       │
  │ [2]     Execute（执行权限）                                      │
  │ [1]     Write（写权限）                                          │
  │ [0]     Read（读权限）                                           │
  └────────────────────────────────────────────────────────────────┘

  特殊值：
  SPTE = 0                 --> 未映射（任何访问触发 EPT Violation）
  SPTE 含 RSVD 位 = 1      --> MMIO（触发 EPT Misconfig，KVM 特意设置）
  SPTE 写保护（W=0, R=1）  --> 脏页追踪（写操作触发 EPT Violation）
```

KVM 在 `arch/x86/kvm/mmu/spte.c` 中维护一系列 shadow mask 变量：

```c
// spte.c:29 起
u64 __read_mostly shadow_host_writable_mask;  // 表示宿主机可写
u64 __read_mostly shadow_mmu_writable_mask;   // 表示 MMU 可写（用于写保护追踪）
u64 __read_mostly shadow_nx_mask;             // NX 位
u64 __read_mostly shadow_dirty_mask;          // Dirty 位（A/D 位）
u64 __read_mostly shadow_mmio_value;          // MMIO 标记值（含 RSVD 位）
u64 __read_mostly shadow_present_mask;        // 存在位（Read 位）
```

### 16.2 kvm_mmu_page 结构体

每个非叶子 EPT/影子页表页由 `struct kvm_mmu_page` 管理（`arch/x86/kvm/mmu/mmu_internal.h:44`）：

```c
struct kvm_mmu_page {
    struct list_head link;       // 全局页链表（line 49）
    struct hlist_node hash_link; // 哈希链表（line 50）

    bool tdp_mmu_page;           // 是否为 TDP MMU 页（line 52）
    bool unsync;                 // 影子页表未同步标志（line 53）
    u8   mmu_valid_gen;          // 有效代号（用于批量失效）(line 55)

    bool nx_huge_page_disallowed;// NX 大页禁用（line 66）

    union kvm_mmu_page_role role; // 页表角色（level/gfn/type）(line 72)
    gfn_t gfn;                   // 对应的 Guest 帧号（line 73）

    u64 *spt;                    // 实际页表页内容（512 个 SPTE）(line 75)
    u64 *shadowed_translation;   // 被影子的 Guest 翻译结果（line 89）

    union {
        int root_count;              // L1 根页表引用计数
        refcount_t tdp_mmu_root_count; // TDP MMU 根计数
    };                           // line 93-95

    struct kvm_rmap_head parent_ptes; // 父页表的反向映射（line 116）
    DECLARE_BITMAP(unsync_child_bitmap, 512); // 未同步子页位图（line 119）
};
```

`kvm_mmu_page_role` 编码了页表的关键属性：

```
  union kvm_mmu_page_role（32位）
  ┌──────────────────────────────────────────────────────┐
  │ [3:0]  level       1=PT, 2=PD, 3=PDP, 4=PML4        │
  │ [4]    passthrough （直通模式）                       │
  │ [5]    has_4_byte_gpte （32位Guest页表项）            │
  │ [6]    quadrant    （32位PAE第几象限）                │
  │ [7]    access      （读写执行权限位）                 │
  │ [8]    invalid     （无效/过期标志）                  │
  │ [9]    efer_nx     （NXE 标志快照）                  │
  │ [10]   cr0_wp      （CR0.WP 标志快照）               │
  │ [11]   smep_andnot_wp ...                             │
  │ [16]   smm         （SMM 模式标志）                   │
  │ [31:17] gfn 低位   （根页表对应的 gfn 部分位）       │
  └──────────────────────────────────────────────────────┘
```

### 16.3 TDP MMU 核心实现

TDP MMU（Two Dimensional Paging MMU）是 KVM 为 EPT/NPT 专门优化的现代实现，位于 `arch/x86/kvm/mmu/tdp_mmu.c`。

**TDP MMU 映射建立流程（`tdp_mmu.c:1263`）**：

```
  kvm_tdp_mmu_map(vcpu, fault)
   |
   +-- 从 fault->sptep_root 开始（root SPTE 指针）
   |
   +-- tdp_iter_start()          // 初始化迭代器，从 root 往下
   |
   +-- for_each_tdp_pte(iter, root, gfn_range)
   |    |
   |    +-- 若当前级别 > fault->goal_level（目标映射级别）
   |    |     --> 中间节点：分配新页表 + 写入父 SPTE
   |    |
   |    +-- 若当前级别 == fault->goal_level（叶子级别）
   |         tdp_mmu_map_handle_target_level()  [line 1168]
   |           --> make_spte()  构造叶子 SPTE
   |           --> tdp_mmu_set_spte_atomic()  原子写入
   |
   +-- 处理 large page splitting（大页拆分）
```

**TDP MMU 并发设计**：

```
  传统 MMU 路径（mmu.c）:
    缺页处理  --> 获取 mmu_lock 写锁 --> 修改 SPTE --> 释放锁
    （全局序列化，多 vCPU 串行）

  TDP MMU 路径（tdp_mmu.c）:
    缺页处理  --> 仅 RCU 读锁 --> cmpxchg 原子写入 SPTE
    （无锁，多 vCPU 并发）

  关键接口：
    tdp_mmu_set_spte_atomic()  -- cmpxchg 写入
    tdp_mmu_zap_spte_atomic()  -- 原子清零
    tdp_mmu_iter_cond_resched()-- 长操作让出 CPU
```

### 16.4 A/D 位与脏页追踪

EPT 的 Accessed/Dirty 位（A/D 位）由 `SECONDARY_EXEC_ENABLE_EPT` + `EPT_AD_BITS` 控制，需要 CPU 支持（`CPUID.80000001H:EDX[bit 9]` 或 VMX capability）。

```
  A/D 位工作原理：
  ┌────────────────────────────────────────────────────┐
  │ Guest 首次访问 GPA X                               │
  │   --> CPU 硬件置 EPT 条目的 Accessed 位 = 1        │
  │                                                    │
  │ Guest 首次写入 GPA X                               │
  │   --> CPU 硬件置 EPT 条目的 Dirty 位 = 1          │
  │   --> 无需 VM-Exit                                  │
  │                                                    │
  │ KVM 读取脏页：                                      │
  │   遍历 EPT 树，收集 Dirty=1 的 GFN                 │
  │   清零 Dirty 位（重新 write-protect 或清位）        │
  └────────────────────────────────────────────────────┘
```

### 16.5 大页（Huge Page）支持

KVM 支持在 EPT 中使用 2MB（L2）和 1GB（L1）大页，显著减少 TLB 压力：

```
  大页映射条件：
  1. Host 物理内存本身是大页（透明大页 THP 或 hugetlbfs）
  2. GPA 对齐到 2MB 或 1GB 边界
  3. memslot 对应的 HVA 区域完整映射
  4. 没有该区域的写保护（脏页追踪可能拆分大页）

  大页拆分触发条件：
  - Guest 写某个 4KB 页（脏页追踪需要精细粒度）
  - MMIO 范围穿越大页
  - kvm.eager_page_split=1 时主动拆分

  实现：arch/x86/kvm/mmu/mmu.c  kvm_mmu_hugepage_adjust()
```

---

## 17. APIC 虚拟化与中断控制器模拟深度分析

### 17.1 Local APIC 内部状态

KVM 维护完整的 LAPIC 状态（`arch/x86/kvm/lapic.c`），核心是 4KB 的 APIC 寄存器页：

```
  LAPIC 寄存器布局（部分）
  ┌──────────────────────────────────────────────────┐
  │ 0x020  LAPIC ID Register                         │
  │ 0x030  LAPIC Version Register                    │
  │ 0x080  Task Priority Register (TPR)              │
  │ 0x090  Arbitration Priority Register (APR)       │
  │ 0x0a0  Processor Priority Register (PPR)         │
  │ 0x0b0  EOI Register  --> 写 0 触发 EOI 处理      │
  │ 0x0d0  Logical Destination Register (LDR)        │
  │ 0x100..0x170  ISR (256 位，当前服务中断位图)      │
  │ 0x180..0x1f0  TMR (256 位，触发模式位图)         │
  │ 0x200..0x270  IRR (256 位，中断请求位图)          │
  │ 0x280  Error Status Register                     │
  │ 0x300  Interrupt Command Register Low (ICR low)  │
  │ 0x310  Interrupt Command Register High (ICR high)│
  │ 0x320  LVT Timer                                 │
  │ 0x380  Initial Count (定时器初始计数)             │
  │ 0x390  Current Count (定时器当前计数)             │
  │ 0x3e0  Divide Configuration Register             │
  └──────────────────────────────────────────────────┘
```

### 17.2 APICv 硬件加速机制

Intel APICv（由 `SECONDARY_EXEC_APIC_REGISTER_VIRT` 等控制位启用）提供三层加速：

```
  APICv 三层加速
  ┌────────────────────────────────────────────────────────┐
  │ 层 1：APIC 寄存器虚拟化                                 │
  │   VMCS 中指定 Virtual APIC Page（4KB 物理页）           │
  │   Guest 读写 EOI/TPR/ISR/IRR 等直接访问此页             │
  │   无需 VM-Exit（硬件维护一致性）                         │
  │                                                        │
  │ 层 2：虚拟中断投递（Virtual Interrupt Delivery）         │
  │   VMCS VM-Entry 时 CPU 自动处理 IRR/ISR/PPR            │
  │   KVM 无需手动模拟中断确认逻辑                           │
  │   EOI 写入自动触发 EOI Induced Exit（可选）              │
  │                                                        │
  │ 层 3：Posted Interrupt（已在 8.2 节描述）               │
  │   物理设备 MSI --> PI Descriptor --> vCPU              │
  │   运行中的 vCPU 无需退出即可处理中断                    │
  └────────────────────────────────────────────────────────┘
```

### 17.3 LAPIC 定时器虚拟化

LAPIC 定时器是 Guest 的重要时钟源（如 Linux 的 lapic-timer），KVM 用宿主 hrtimer 模拟：

```
  kvm_lapic_set_timer()  [arch/x86/kvm/lapic.c]
   |
   +-- 计算 Guest 定时器周期（tsc / bus frequency）
   |
   +-- hrtimer_start(&apic->lapic_timer.timer, ...)
   |     --> 宿主 hrtimer 到期
   |
   +-- apic_timer_fn()
   |     --> kvm_apic_local_deliver(apic, APIC_LVTT)
   |     --> 触发 kvm_vcpu_kick()（若 vCPU 在 HALT 中）
   |
   +-- vcpu_enter_guest() 前:
         kvm_x86_ops.inject_irq()  注入 LAPIC 定时器中断
```

高精度定时器（TSC-deadline 模式）：

```
  Guest WRMSR(IA32_TSC_DEADLINE, deadline_tsc)
       |
       v
  VM-Exit --> kvm_emulate_wrmsr()
       |
       v
  kvm_set_lapic_tscdeadline_msr()
       |
       v
  hrtimer_start() 绝对时间 = (deadline_tsc - tsc_offset) / tsc_freq
```

### 17.4 IOAPIC 实现

IOAPIC 负责将外部中断（来自物理或虚拟设备）路由到目标 CPU 的 LAPIC（`arch/x86/kvm/ioapic.c`）：

```
  struct kvm_ioapic {
    u64 base_address;        // IOAPIC MMIO 基地址（通常 0xfec00000）
    u32 ioregsel;            // 寄存器选择
    u32 id;                  // IOAPIC ID
    u32 irr;                 // 中断请求寄存器
    u32 pad;
    union kvm_ioapic_redirect_entry redirtbl[IOAPIC_NUM_PINS]; // 24 个路由条目
    unsigned long irq_states[IOAPIC_NUM_PINS]; // 每引脚电平状态
    // ...
  };

  kvm_ioapic_redirect_entry（每引脚 64 位）:
    [7:0]   Vector（中断向量）
    [10:8]  Delivery Mode（Fixed/Lowest/SMI/NMI/INIT/ExtINT）
    [11]    Destination Mode（Physical/Logical）
    [13]    Level（电平/边沿触发）
    [15]    Mask（屏蔽位）
    [63:56] Destination（目标 APIC ID）
```

IOAPIC 触发中断路径（`arch/x86/kvm/ioapic.c`）：

```
  设备/IRQ 触发
   |
   v
  kvm_ioapic_set_irq(kvm, irq, level)
   |
   +-- 写入 irq_states[irq]
   +-- ioapic_service(ioapic, irq)
   |     +-- 读取 redirtbl[irq]（路由条目）
   |     +-- kvm_irq_delivery_to_apic()
   |           --> 查找目标 LAPIC（按 APIC ID 或 Logical Mode）
   |           --> kvm_apic_set_irq(vcpu)
   |                 --> apic_set_irr(vector)
   |                 --> kvm_vcpu_kick()（若 vCPU 阻塞）
```

### 17.5 i8259 PIC 模拟

虽然现代 VM 主要使用 APIC，但 KVM 仍模拟传统 8259A PIC 以支持遗留软件（`arch/x86/kvm/i8259.c`）：

```
  i8259A 级联结构（Master + Slave）
  ┌──────────┐         ┌──────────┐
  │  Master  │         │  Slave   │
  │  PIC     │<-- IRQ2 │  PIC     │
  │ IRQ0-7   │         │ IRQ8-15  │
  └──────────┘         └──────────┘
       |
       v
  struct kvm_pic {
    struct kvm_kpic_state pics[2];  // [0]=Master [1]=Slave
    // ...
  };

  struct kvm_kpic_state {
    u8 last_irr;   // 上次中断请求寄存器
    u8 irr;        // 中断请求寄存器（触发）
    u8 imr;        // 中断屏蔽寄存器（置 1 = 屏蔽）
    u8 isr;        // 服务中断寄存器（置 1 = 正在服务）
    u8 priority_add; // 优先级旋转偏移
    // ...
  };
```

---

## 18. 设备模拟：virtio 半虚拟化与 PIO/MMIO trap

### 18.1 virtio 框架架构

virtio 是 KVM 虚拟化生态中的核心半虚拟化 I/O 框架，通过共享内存环形队列（virtqueue）避免频繁 VM-Exit：

```
  virtio 架构总览

  Guest 内核（驱动侧）              Host（后端侧 QEMU/vhost）
  ┌─────────────────────┐          ┌─────────────────────────┐
  │  virtio 前端驱动     │          │  virtio 后端设备         │
  │  (virtio-net/blk/..)│          │  (QEMU netdev / vhost)  │
  │                     │          │                         │
  │  virtqueue          │          │  virtqueue              │
  │  ┌──────────────┐   │          │   ┌──────────────┐      │
  │  │ Available Ring│──┼──共享内存─┼──>│Available Ring│      │
  │  │ Used Ring    │<─┼──共享内存─┼───│Used Ring     │      │
  │  │ Descriptor   │  │          │   │Descriptor    │      │
  │  └──────────────┘  │          │   └──────────────┘      │
  │                     │          │                         │
  │  写 Notify Register │─PIO/MMIO─>KVM trap --> QEMU        │
  │  （通知后端）        │          │ eventfd notify          │
  └─────────────────────┘          └─────────────────────────┘
```

### 18.2 virtqueue 数据结构

virtqueue 定义于 `include/uapi/linux/virtio_ring.h`：

```
  Virtqueue 三要素

  1. Descriptor Table（描述符表）
     vring_desc[QUEUE_SIZE] {
         le64 addr;    // Guest 物理地址
         le32 len;     // 缓冲区长度
         le16 flags;   // NEXT/WRITE/INDIRECT 标志
         le16 next;    // 下一个描述符索引
     }

  2. Available Ring（前端通知后端）
     vring_avail {
         le16 flags;           // 抑制通知标志
         le16 idx;             // 当前可用索引（递增）
         le16 ring[QUEUE_SIZE];// 描述符链头索引
     }

  3. Used Ring（后端通知前端）
     vring_used {
         le16 flags;           // 抑制通知标志
         le16 idx;             // 当前已用索引（递增）
         vring_used_elem ring[QUEUE_SIZE]; // {id, len}
     }
```

### 18.3 virtio 通知机制与 KVM 集成

virtio 设备通知分为两个方向：

```
  前端 --> 后端通知（Kick）:
  ┌────────────────────────────────────────────────┐
  │ 方案 A: PIO/MMIO（传统 virtio）                 │
  │   Guest 写 NOTIFY 寄存器                        │
  │   --> VM-Exit (KVM_EXIT_IO/MMIO)               │
  │   --> QEMU 处理 virtqueue                       │
  │                                                │
  │ 方案 B: ioeventfd（优化，无 VM-Exit 回用户态）  │
  │   KVM 注册 ioeventfd 到 NOTIFY 地址             │
  │   Guest 写 --> KVM 直接 eventfd_signal()       │
  │   --> 唤醒 QEMU/vhost 线程（仍需线程调度）      │
  │                                                │
  │ 方案 C: vhost-net / vhost-blk（内核后端）       │
  │   vhost 内核线程直接处理 virtqueue              │
  │   完全绕过 QEMU 用户态                          │
  └────────────────────────────────────────────────┘

  后端 --> 前端通知（中断）:
  ┌────────────────────────────────────────────────┐
  │ 方案 A: irqfd + kvm_set_irq                    │
  │   后端写 eventfd --> irqfd_wakeup()            │
  │   --> kvm_set_irq() --> 注入 Guest MSI/INTx    │
  │                                                │
  │ 方案 B: Posted Interrupt（PCIe 直通设备）       │
  │   IOMMU 直接投递，不打断 Guest 运行             │
  └────────────────────────────────────────────────┘
```

### 18.4 PIO 处理路径详解

x86 PIO 指令（`IN`/`OUT`）的完整处理路径（`arch/x86/kvm/vmx/vmx.c:5654`）：

```
  Guest 执行 OUT 0x3f8, al（串口写）
   |
   v
  VM-Exit: EXIT_REASON_IO_INSTRUCTION
   |
   v
  handle_io(vcpu)  [vmx.c:5654]
   |
   +-- 从 EXIT_QUALIFICATION 解析:
   |     port, size, is_in, string, rep
   |
   +-- kvm_skip_emulated_instruction()  // 跳过 IN/OUT 指令
   |
   +-- kernel_pio(vcpu, vcpu->arch.pio_data)
   |     --> kvm_io_bus_read/write()
   |           --> 查找 KVM_PIO_BUS 上注册的设备
   |           --> 调用设备 read()/write() 回调
   |               (内核模拟设备: UART8250、RTC、PIT 等)
   |
   +-- 若无内核设备处理:
         run->exit_reason = KVM_EXIT_IO
         run->io = { direction, size, port, count, data_offset }
         return 0  // 退出到用户态 (QEMU)
```

### 18.5 MMIO 慢速路径（指令模拟）

当 MMIO 地址无法通过 EPT Misconfig 加速处理时，KVM 需要模拟 Guest 指令（`arch/x86/kvm/emulate.c`）：

```
  MMIO 慢速路径触发条件:
  - Guest 使用复杂指令访问 MMIO（如 MOVS 字符串指令）
  - 32 位 Guest 无 EPT 支持（影子页表模式）
  - 第一次建立 MMIO 区域映射（需要模拟来确认地址）

  kvm_mmu_page_fault()
   |
   +-- 无法快速处理 --> x86_emulate_instruction()  [x86.c]
         |
         +-- 读取 Guest 内存中的指令字节（通过 Guest 物理地址）
         +-- x86_decode_insn()  解码指令
         +-- x86_emulate_insn()  模拟执行
         |     --> ops->read_write_mmio() 回调
         |     --> kvm_io_bus_write() / KVM_EXIT_MMIO
         |
         +-- 更新 vCPU 寄存器状态（RIP 前进等）
```

---

## 19. vCPU 调度：KVM 与 Linux 调度器的交互

### 19.1 vCPU 线程模型

在 KVM 中，每个 vCPU 对应一个宿主用户态线程（QEMU 中由 QEMU 主线程或 vCPU 线程运行）。这些线程通过普通的 Linux 调度机制被调度：

```
  vCPU 线程调度关系
  ┌──────────────────────────────────────────────────────┐
  │  物理 CPU 0          物理 CPU 1          物理 CPU 2  │
  │   ┌─────────┐         ┌─────────┐         ┌────────┐ │
  │   │ vCPU-0  │         │ vCPU-1  │         │其他进程│ │
  │   │ (QEMU   │         │ (QEMU   │         │        │ │
  │   │  线程)  │         │  线程)  │         │        │ │
  │   └────┬────┘         └────┬────┘         └────────┘ │
  │        │                   │                          │
  │   KVM_RUN ioctl       KVM_RUN ioctl                   │
  │        │                   │                          │
  │   Ring 0: vcpu_run()  Ring 0: vcpu_run()             │
  │        │                   │                          │
  │   VMENTRY            VMENTRY                          │
  │   [Guest OS CPU 0]   [Guest OS CPU 1]                 │
  └──────────────────────────────────────────────────────┘

  注意：vCPU 线程本身受 Linux CFS 调度，
        可能被抢占或迁移到其他物理 CPU
```

### 19.2 Preempt Notifier 机制

KVM 使用内核的 `preempt_notifier` 机制在 vCPU 线程被调度进出时执行关键操作（`virt/kvm/kvm_main.c:6382`）：

```c
// kvm_main.c:6382
static void kvm_sched_in(struct preempt_notifier *pn, int cpu)
{
    struct kvm_vcpu *vcpu = preempt_notifier_to_vcpu(pn);

    WRITE_ONCE(vcpu->preempted, false);
    WRITE_ONCE(vcpu->ready, false);

    __this_cpu_write(kvm_running_vcpu, vcpu);
    kvm_arch_vcpu_load(vcpu, cpu);  // 加载 vCPU 到当前物理 CPU

    WRITE_ONCE(vcpu->scheduled_out, false);
}

// kvm_main.c:6395
static void kvm_sched_out(struct preempt_notifier *pn,
                          struct task_struct *next)
{
    struct kvm_vcpu *vcpu = preempt_notifier_to_vcpu(pn);

    WRITE_ONCE(vcpu->scheduled_out, true);

    if (task_is_runnable(current) && vcpu->wants_to_run) {
        WRITE_ONCE(vcpu->preempted, true);  // 标记被抢占
        WRITE_ONCE(vcpu->ready, true);
    }
    kvm_arch_vcpu_put(vcpu);  // 从物理 CPU 卸载 vCPU
    __this_cpu_write(kvm_running_vcpu, NULL);
}
```

`kvm_arch_vcpu_load()` 在 x86 上执行（`arch/x86/kvm/x86.c`）：

```
  kvm_arch_vcpu_load(vcpu, cpu)
   |
   +-- vmx_vcpu_load()（VMX 路径）
   |     --> vmcs_load(vmx->loaded_vmcs)   // VMPTRLD 加载 VMCS 到 CPU
   |     --> 更新 HOST_TR_BASE, HOST_GS_BASE 等宿主状态字段
   |     --> 同步 TSC 偏移（若 CPU 变了）
   |
   +-- 重新计算 TSC 偏移（跨物理 CPU 迁移后 TSC 可能不同步）
   |
   +-- kvm_steal_time_set_preempted(false)  // 清除 steal time 标记
```

### 19.3 vCPU Halt Polling

当 Guest 执行 HLT（x86）或 WFI（ARM）等待中断时，立即 schedule() 会导致频繁上下文切换。KVM 实现了 halt-polling 机制（`virt/kvm/kvm_main.c:3727`）：

```c
void kvm_vcpu_halt(struct kvm_vcpu *vcpu)
{
    unsigned int max_poll_ns = kvm_vcpu_max_halt_poll_ns(vcpu);
    bool waited = false;

    if (vcpu->halt_poll_ns && max_poll_ns) {
        // 先在用户态忙轮询一段时间
        ktime_t start = ktime_get();
        while (true) {
            // 检查是否有 pending 中断或其他唤醒条件
            if (kvm_vcpu_check_block(vcpu) < 0)
                goto out;
            if (ktime_to_ns(ktime_sub(ktime_get(), start))
                    > vcpu->halt_poll_ns)
                break;
            cpu_relax();  // 忙等待（PAUSE 指令）
        }
    }

    // 轮询未命中，才真正 schedule()
    waited = kvm_vcpu_block(vcpu);
out:
    // 动态调整 halt_poll_ns（自适应窗口）
    if (waited)
        shrink_halt_poll_ns(vcpu);  // 等待了说明窗口太短，缩短窗口
    else
        grow_halt_poll_ns(vcpu);    // 轮询命中，增大窗口
}
```

halt-polling 参数（`virt/kvm/kvm_main.c:79`）：

```
  halt_poll_ns       = 200000  (200 微秒，默认自旋窗口上限)
  halt_poll_ns_grow  = 2       (每次翻倍增长)
  halt_poll_ns_shrink= 2       (每次减半)
  halt_poll_ns_grow_start = 10000 (起始值 10 微秒)
```

### 19.4 vCPU 跨物理 CPU 迁移影响

vCPU 线程被 Linux 调度器迁移到不同物理 CPU 时，KVM 必须处理以下问题：

```
  跨 CPU 迁移影响清单
  ┌──────────────────────────────────────────────────────┐
  │ 1. VMCS 失效                                          │
  │    VMCS 绑定于物理 CPU                                │
  │    迁移后必须重新 VMPTRLD                             │
  │    kvm_sched_in() --> kvm_arch_vcpu_load() --> VMPTRLD│
  │                                                      │
  │ 2. TSC 偏移更新                                       │
  │    不同物理 CPU 的 TSC 可能不同（除非 TSC sync 内核   │
  │    保证）                                             │
  │    迁移后需重新计算 tsc_offset 保持 Guest TSC 单调    │
  │                                                      │
  │ 3. TLB 失效（若无 VPID）                              │
  │    无 VPID 时 VM-Entry 清空全局 TLB                   │
  │    有 VPID 时只需清理特定 VPID 的 TLB 条目            │
  │                                                      │
  │ 4. Steal Time 更新                                    │
  │    迁移前 kvm_sched_out() 记录 steal time             │
  │    迁移后 kvm_sched_in() 清除 preempted 标志          │
  └──────────────────────────────────────────────────────┘
```

---

## 20. KVM Live Migration：脏页追踪与内存热迁移

### 20.1 Live Migration 概述

KVM Live Migration（热迁移）允许将运行中的 VM 从源宿主机迁移到目标宿主机，过程中 VM 持续运行（停机时间极短）。

```
  热迁移阶段划分
  ┌────────────────────────────────────────────────────────────────┐
  │ 阶段 1: Pre-Copy（迭代内存传输）                                │
  │   源宿主: 启用脏页追踪（KVM_MEM_LOG_DIRTY_PAGES）              │
  │   反复传输脏页，直到脏页速率 < 带宽                             │
  │   VM 持续运行                                                  │
  ├────────────────────────────────────────────────────────────────┤
  │ 阶段 2: Stop-and-Copy（停机拷贝）                              │
  │   暂停源 VM（极短停机）                                         │
  │   传输剩余脏页 + CPU/设备状态                                   │
  │   传输 QEMU 状态（寄存器、设备模拟器状态）                       │
  ├────────────────────────────────────────────────────────────────┤
  │ 阶段 3: 目标启动                                               │
  │   目标宿主恢复 VM                                              │
  │   源 VM 销毁                                                   │
  └────────────────────────────────────────────────────────────────┘
```

### 20.2 脏页追踪机制：Dirty Bitmap

最传统的脏页追踪方式，通过写保护 EPT 页表条目实现（`virt/kvm/kvm_main.c:2159`）：

```
  启用脏页追踪
  KVM_SET_USER_MEMORY_REGION with KVM_MEM_LOG_DIRTY_PAGES
   |
   v
  kvm_set_memslot()
   |
   +-- kvm_alloc_dirty_bitmap()  // 分配 dirty_bitmap（每页 1 bit）
   |     memslot->dirty_bitmap = vcalloc(dirty_bytes)
   |
   +-- kvm_arch_mmu_enable_log_dirty_pt_masked()
         --> 遍历 EPT，清除所有叶子 SPTE 的 Write 位
         --> Guest 写操作 --> EPT Violation --> KVM 处理:
               kvm_mmu_handle_fault_prot() --> 设置 dirty_bitmap 相应位
               --> 恢复 Write 权限（允许继续写，下次再 trap）
               或
               保持写保护，每次写都 trap 并记录
```

获取脏页位图（`virt/kvm/kvm_main.c:2165`）：

```c
int kvm_get_dirty_log(struct kvm *kvm, struct kvm_dirty_log *log,
                      int *is_dirty, struct kvm_memory_slot **memslot)
{
    // 1. 同步脏页（kvm_arch_sync_dirty_log，确保硬件 A/D 位已读取）
    kvm_arch_sync_dirty_log(kvm, *memslot);

    // 2. 将 dirty_bitmap 复制给用户态（QEMU）
    if (copy_to_user(log->dirty_bitmap, (*memslot)->dirty_bitmap, n))
        return -EFAULT;

    // 3. QEMU 根据 bitmap 传输对应的内存页
}
```

### 20.3 脏页追踪机制：Dirty Ring Buffer

Dirty Ring 是 KVM 5.11 引入的高效脏页追踪方式，避免了写保护引发的大量 VM-Exit（`virt/kvm/dirty_ring.c`）：

```
  Dirty Ring vs Dirty Bitmap 对比
  ┌──────────────────────────────────────────────────────────┐
  │ Dirty Bitmap                                              │
  │   每次 Guest 写已追踪页 --> EPT Violation VM-Exit       │
  │   KVM 设置 bitmap 对应位 --> 恢复写权限                  │
  │   开销：每个脏页 1 次 VM-Exit（写首次访问时）            │
  │                                                          │
  │ Dirty Ring (KVM_CAP_DIRTY_LOG_RING)                      │
  │   使用 PML（Page Modification Logging）硬件支持          │
  │   CPU 硬件直接记录脏页 GPA 到 PML 日志（512 项/页）      │
  │   PML 满时才 VM-Exit (PML_FULL)                          │
  │   开销：512 个脏页 1 次 VM-Exit                          │
  └──────────────────────────────────────────────────────────┘
```

Dirty Ring 数据结构（`include/linux/kvm_dirty_ring.h`）：

```c
struct kvm_dirty_ring {
    u32 dirty_index;      // 下一个写入位置（生产者索引）
    u32 reset_index;      // 下一个读取位置（消费者索引）
    u32 size;             // ring 大小（页数）
    u32 soft_limit;       // 软限制：超过时请求暂停
    struct kvm_dirty_gfn *dirty_gfns; // 脏页数组
    int index;            // vCPU 索引（用于标识 ring 归属）
};
```

Dirty Ring 工作流程：

```
  PML 记录路径：
  Guest 写 GPA X
   |
   CPU 硬件写入 PML 日志（vcpu_vmx.pml_pg 页）
   记录格式：GPA（64 位，按 4KB 对齐）
   |
  若 PML 满（512 项）：
   VM-Exit: EXIT_REASON_PML_FULL
   handle_pml_full(vcpu)  [vmx.c:6246]
     --> vmx_flush_pml_buffer()
         --> 遍历 PML 日志，将每个 GFN 写入 kvm_dirty_ring
     --> 清空 PML 日志
     --> 返回 1（继续运行 Guest）

  QEMU 读取脏页：
   ioctl(vcpufd, KVM_DIRTY_LOG_RESET)  (reset_index 推进)
   mmap(vcpufd)  (直接访问 dirty_ring 映射区)
```

### 20.4 MMU Notifier 与宿主内存迁移

当宿主机（QEMU 进程）的虚拟内存发生变化时（如 `mmap`、`munmap`、透明大页分裂），内核通过 MMU Notifier 通知 KVM 及时 unmap 相关 EPT 条目（`virt/kvm/kvm_main.c:505`）：

```c
// kvm_main.c:726
static int kvm_mmu_notifier_invalidate_range_start(
        struct mmu_notifier *mn,
        const struct mmu_notifier_range *range)
{
    struct kvm *kvm = mmu_notifier_to_kvm(mn);
    const struct kvm_mmu_notifier_range hva_range = {
        .start  = range->start,
        .end    = range->end,
        .handler = kvm_unmap_gfn_range,  // 对 HVA 范围内的 GFN 执行 unmap
        // ...
    };

    atomic_inc(&kvm->mmu_invalidate_in_progress);
    // ...
    kvm_handle_hva_range(kvm, &hva_range);  // line 770
}
```

MMU Notifier 触发的完整链路：

```
  宿主 mm 变更（如 QEMU brk/mmap）
   |
   v
  mmu_notifier_invalidate_range_start()
   |
   v
  kvm_mmu_notifier_invalidate_range_start() [kvm_main.c:726]
   |
   +-- atomic_inc(&kvm->mmu_invalidate_in_progress)
   +-- kvm_handle_hva_range()
         --> 遍历 HVA 区间树找到对应 memslot
         --> kvm_unmap_gfn_range()
               --> 遍历 EPT，unmap GPA->HPA 映射
               --> 等待 vCPU 不在 Guest 模式（memory barrier）
   |
   v
  mmu_notifier_invalidate_range_end()
   |
   v
  atomic_dec(&kvm->mmu_invalidate_in_progress)
  kvm_mmu_notifier_change_pte()（可选，重建映射）
```

### 20.5 Post-Copy 迁移

Post-Copy 是 Pre-Copy 的互补方案，先迁移 CPU 状态，然后按需（page fault）传输内存：

```
  Post-Copy 流程
  ┌──────────────────────────────────────────────────┐
  │ 1. 停机：暂停源 VM，传输 CPU 寄存器状态           │
  │ 2. 目标恢复：目标 VM 开始运行，内存全部标记为空   │
  │ 3. 按需拉取：目标 VM 缺页 --> QEMU 捕获            │
  │              --> 向源宿主请求该页                  │
  │              --> 传输单页 --> 恢复 VM 运行          │
  │ 4. 背景传输：同时在后台传输所有剩余页              │
  │ 5. 完成：所有页传输完成后源 VM 安全销毁            │
  └──────────────────────────────────────────────────┘

  KVM 支持：KVM_CAP_USERFAULT（利用 userfaultfd 实现按需缺页）
  QEMU 使用 userfaultfd 注册 Guest 内存区域
  缺页时 QEMU 线程被唤醒，从源宿主拉取页面
```

---

## 21. KVM 嵌套虚拟化（Nested Virtualization）

### 21.1 嵌套虚拟化概念

嵌套虚拟化（Nested Virtualization）指在 KVM Guest（L1 Hypervisor）内运行另一层 KVM（L2 Guest）：

```
  嵌套虚拟化层次

  L0: 宿主机 (Host)
  ┌───────────────────────────────────────────────────┐
  │  KVM (L0 KVM)    arch/x86/kvm/vmx/vmx.c           │
  │  负责 L1 的运行                                    │
  │  管理 vmcs01（L1 的 VMCS）                         │
  ├───────────────────────────────────────────────────┤
  │  L1: Guest Hypervisor（如 L1 运行的 KVM）           │
  │  执行 VMXON，管理自己的 VMCS12                     │
  │  运行 L2 Guest                                     │
  ├───────────────────────────────────────────────────┤
  │  L2: Guest-of-Guest VM                            │
  │  普通操作系统                                      │
  └───────────────────────────────────────────────────┘

  VMCS 管理：
    vmcs01: L0 管理，描述 L0->L1 的转换
    vmcs12: L1 提供，描述 L1->L2 的"期望"控制
    vmcs02: L0 合成，实际用于运行 L2（合并 vmcs01 和 vmcs12）
```

### 21.2 nested_vmx 结构体

嵌套 VMX 状态维护于 `struct nested_vmx`（`arch/x86/kvm/vmx/vmx.h:74`）：

```c
struct nested_vmx {
    // L1 提供的 VMCS12 副本（GPA 和 HVA 缓存）
    struct vmcs12 *cached_vmcs12;         // line 87（GVA/HPA 访问副本）
    struct vmcs12 *cached_shadow_vmcs12;  // line 93（影子 VMCS 副本）

    struct gfn_to_hva_cache shadow_vmcs12_cache; // line 98
    struct gfn_to_hva_cache vmcs12_cache;        // line 103

    // 同步标志
    bool need_vmcs12_to_shadow_sync;  // vmcs12 已修改，需同步到影子 VMCS
    bool dirty_vmcs12;                // vmcs12 内容已脏
    bool vmcs02_initialized;          // vmcs02 是否已初始化（line 132）

    // 合成的 vmcs02（实际运行 L2 的 VMCS）
    struct loaded_vmcs vmcs02;        // line 147

    // L2 引用的 Guest 内存页（APIC access page 等）
    struct page *apic_access_page;    // line 150

    // L1 暴露给 L2 的 VMX capability MSR 集合
    struct nested_vmx_msrs msrs;      // line 186
};
```

### 21.3 嵌套 VM-Entry 流程

当 L1 Guest 执行 `VMLAUNCH`/`VMRESUME` 时，KVM L0 拦截并合成 vmcs02（`arch/x86/kvm/vmx/nested.c:3606`）：

```
  L1 执行 VMLAUNCH/VMRESUME
   |
   v
  VM-Exit to L0: EXIT_REASON_VMLAUNCH/VMRESUME
   |
   v
  handle_vmx_instruction(vcpu)
   |
   v
  nested_vmx_enter_non_root_mode(vcpu, from_vmentry=true) [nested.c:3606]
   |
   +-- 1. 一致性检查
   |       nested_vmx_check_vmentry_prereqs()   // 检查 vmcs12 合法性
   |       nested_vmx_check_vmentry_postreqs()
   |
   +-- 2. 准备 vmcs02（合并 vmcs01 + vmcs12）
   |       prepare_vmcs02_early(vmx, &vmx->vmcs01, vmcs12)  [line 2366]
   |         --> 合并控制域（PIN_BASED、CPU_BASED...）
   |             vmcs02.pin_based = vmcs01.pin | vmcs12.pin
   |             (确保 L0 必要的控制位不被 L1 关闭)
   |       prepare_vmcs02(vcpu, vmcs12, ...)  [line 2705]
   |         --> 加载 L2 的 Guest 状态（CS/SS/RIP/RSP...）
   |         --> 设置 L2 的 EPT 指针（vmcs02.EPT = L1 nCR3 或 L0 影子 EPT）
   |
   +-- 3. 切换到 vmcs02
   |       vmx->loaded_vmcs = &vmx->nested.vmcs02
   |       vmcs_load(vmx->loaded_vmcs)  // VMPTRLD vmcs02
   |
   +-- 4. 注入 VM-Entry event（若 vmcs12 有 VM-Entry intr info）
   |
   +-- 5. 设置 is_guest_mode(vcpu) = true
   |       --> 此后 vCPU 处于 L2 运行状态
   |
   +-- 6. VMENTRY → 运行 L2 Guest
```

### 21.4 嵌套 VM-Exit 处理

L2 发生 VM-Exit 时，L0 需要判断是处理还是"反射"（Reflect）给 L1：

```
  L2 VM-Exit
   |
   v
  L0 的 VM-Exit handler
   |
   +-- nested_vmx_exit_reflected(vcpu, exit_reason)?
   |     判断此 exit 是否应由 L1 处理
   |
   +-- 若由 L0 处理（EPT Violation、外部中断 etc.）:
   |     直接处理，继续运行 L2（return 1）
   |
   +-- 若应反射给 L1（L1 配置了此 exit）:
         nested_vmx_reflect_vmexit(vcpu)
           |
           +-- 填充 vmcs12 的 exit 信息区域:
           |     vmcs12->vm_exit_reason
           |     vmcs12->exit_qualification
           |     vmcs12->vm_exit_intr_info
           |
           +-- 切换回 vmcs01
           |     vmx->loaded_vmcs = &vmx->vmcs01
           |     vmcs_load(vmcs01)
           |
           +-- 恢复 L1 的 Host 状态（从 vmcs01 加载 L1 的 RIP/RSP 等）
           |
           +-- 清除 is_guest_mode(vcpu)
           |
           +-- 继续运行 L1（L1 处于 VM-Exit 处理代码）
```

### 21.5 影子 VMCS（Shadow VMCS）

为减少 L1 频繁 VMREAD/VMWRITE 的 VM-Exit 开销，KVM 支持 Shadow VMCS（`arch/x86/kvm/vmx/nested.c:24`）：

```
  影子 VMCS 工作原理（enable_shadow_vmcs=1 时）:

  L1 执行 VMREAD field
   |
   +-- 若 field 在 VMREAD bitmap 中（标记为直接访问）:
   |     硬件直接从影子 VMCS 读取
   |     无 VM-Exit（零开销）
   |
   +-- 若 field 不在 bitmap 中:
         VM-Exit --> L0 处理 --> 从 vmcs12 读取返回给 L1

  影子 VMCS = L0 维护的、L1 可直接 VMREAD 的 VMCS 副本
  通过 VMCS_LINK_POINTER 字段指向
  L0 定期将 vmcs12 中"可见"字段同步到影子 VMCS
```

---

## 22. KVM ARM64 实现分析

### 22.1 ARM64 KVM 架构概述

ARM64 KVM 利用 ARMv8-A 的 Virtualization Extensions（VHE/nVHE 两种模式），与 x86 KVM 结构相似但有重要差异：

```
  ARM64 KVM 架构层次

  EL0: 用户态（Guest 用户空间 / Host 用户空间）
  EL1: 内核态（Guest OS / Host OS）
  EL2: Hypervisor（KVM 在 nVHE 模式下；VHE 模式 EL2=EL1）
  EL3: Secure Monitor（TrustZone）

  nVHE 模式（无 VHE）:
  ┌────────────────────────────────────────────────────┐
  │  EL2: KVM Hypervisor（arch/arm64/kvm/hyp/）        │
  │       负责 World Switch（Host<-->Guest）            │
  │  EL1: Guest OS / Host OS（各自独立）               │
  │  EL0: Guest App / Host App                        │
  └────────────────────────────────────────────────────┘

  VHE 模式（ARMv8.1+ Virtualization Host Extension）:
  ┌────────────────────────────────────────────────────┐
  │  EL2+EL1（合并）: Host OS + KVM 合并运行于 EL2     │
  │  EL1（Guest 视角）: Guest OS                       │
  │  EL0: Guest App / Host App                        │
  └────────────────────────────────────────────────────┘
```

### 22.2 ARM64 KVM 关键文件

| 文件                              | 功能                               |
|-----------------------------------|------------------------------------|
| `arch/arm64/kvm/arm.c`            | ARM64 KVM 主体，ioctl 处理，VM 创建|
| `arch/arm64/kvm/handle_exit.c`    | 异常出口处理（ESR 分发）           |
| `arch/arm64/kvm/mmu.c`            | Stage 2 MMU（等同 x86 EPT）        |
| `arch/arm64/kvm/sys_regs.c`       | 系统寄存器模拟                     |
| `arch/arm64/kvm/vgic/`            | 虚拟通用中断控制器（GIC 模拟）     |
| `arch/arm64/kvm/arch_timer.c`     | 虚拟计时器（ARMv8 generic timer）  |
| `arch/arm64/kvm/nested.c`         | 嵌套虚拟化（NV）                   |
| `arch/arm64/kvm/pkvm.c`           | Protected KVM（pKVM，EL2 隔离）   |

### 22.3 ARM64 vcpu_arch 结构

`arch/arm64/include/asm/kvm_host.h:824`：

```c
struct kvm_vcpu_arch {
    struct kvm_cpu_context ctxt;  // 通用寄存器 + 系统寄存器状态 (line 825)

    // 浮点/SIMD 状态
    void *sve_state;              // SVE 向量寄存器 (line 837)
    enum fp_type fp_type;         // FPSIMD 或 SVE
    unsigned int sve_max_vl;      // 最大向量长度

    // Stage 2 MMU（等同 EPT）
    struct kvm_s2_mmu *hw_mmu;    // 当前使用的 Stage 2 MMU (line 842)

    // 陷阱控制寄存器
    u64 hcr_el2;                  // Hypervisor Configuration Register (line 845)
    u64 hcrx_el2;                 // 扩展 HCR
    u64 mdcr_el2;                 // Monitor Debug Configuration Register

    // 中断控制器状态
    struct vgic_cpu vgic_cpu;     // VGIC（虚拟 GIC）状态 (line 895)
    struct arch_timer_cpu timer_cpu; // 虚拟定时器 (line 896)
    struct kvm_pmu pmu;           // PMU 虚拟化 (line 897)

    // 调试状态
    struct kvm_guest_debug_arch vcpu_debug_state; // line 884
    // ...
};
```

### 22.4 ARM64 VM-Exit 处理（ESR 分发）

ARM64 使用 ESR_EL2（Exception Syndrome Register）编码退出原因，通过 EC（Exception Class）字段索引处理函数（`arch/arm64/kvm/handle_exit.c:376`）：

```c
static exit_handle_fn arm_exit_handlers[] = {
    [0 ... ESR_ELx_EC_MAX] = kvm_handle_unknown_ec,  // 默认处理
    [ESR_ELx_EC_WFx]       = kvm_handle_wfx,         // WFI/WFE（等同 HLT）
    [ESR_ELx_EC_SYS64]     = kvm_handle_sys_reg,     // 系统寄存器访问
    [ESR_ELx_EC_HVC64]     = handle_hvc,             // HVC（Hypercall）
    [ESR_ELx_EC_SMC64]     = handle_smc,             // SMC（Secure Monitor Call）
    [ESR_ELx_EC_IABT_LOW]  = kvm_handle_guest_abort, // 指令 Abort（等同 EPT violation）
    [ESR_ELx_EC_DABT_LOW]  = kvm_handle_guest_abort, // 数据 Abort（等同 EPT violation）
    [ESR_ELx_EC_FP_ASIMD]  = kvm_handle_fpasimd,     // FP/SIMD 陷阱
    [ESR_ELx_EC_SVE]       = handle_sve,             // SVE 陷阱
    [ESR_ELx_EC_PAC]       = kvm_handle_ptrauth,     // Pointer Auth 陷阱
    [ESR_ELx_EC_SOFTSTP_LOW] = kvm_handle_guest_debug, // 单步调试
    [ESR_ELx_EC_WATCHPT_LOW] = kvm_handle_guest_debug, // 观察点
    [ESR_ELx_EC_BRK64]    = kvm_handle_guest_debug,  // 断点
};
```

整体 Exit 分发流程（`handle_exit.c:446`）：

```
  ARM64 VM-Exit (Exception from EL1/EL0 to EL2)
   |
   v
  handle_exit(vcpu, exception_index)
   |
   +-- ARM_SERROR_PENDING: kvm_handle_guest_serror()
   |
   +-- ARM_EXCEPTION_IRQ:  return 1 (CPU 自动处理中断，回 Guest)
   |
   +-- ARM_EXCEPTION_EL1_SERROR: return 1
   |
   +-- ARM_EXCEPTION_TRAP:
         handle_trap_exceptions(vcpu)
           |
           +-- kvm_condition_valid() 检查条件码
           +-- kvm_get_exit_handler()
           |     --> ESR_ELx_EC(esr) 查表 arm_exit_handlers
           +-- exit_handler(vcpu)
                 返回 1 = 继续运行 Guest
                 返回 0 = 需要退到用户态（QEMU）
                 返回 <0 = 错误
```

### 22.5 ARM64 Stage 2 MMU

ARM64 的 Stage 2 MMU 等同于 x86 EPT，将 IPA（Intermediate Physical Address，等同 GPA）翻译到 PA（Physical Address）：

```
  ARM64 地址翻译两阶段
  ┌────────────────────────────────────────────────┐
  │ Stage 1（Guest OS 控制）:                       │
  │   VA (虚拟地址) --> IPA (中间物理地址)          │
  │   使用 TTBR0_EL1/TTBR1_EL1 页表                │
  │                                                │
  │ Stage 2（KVM 控制）:                           │
  │   IPA (中间物理地址) --> PA (物理地址)          │
  │   使用 VTTBR_EL2 页表（4 级 4KB 颗粒度）       │
  │   由 kvm_s2_mmu 管理                           │
  └────────────────────────────────────────────────┘
```

Stage 2 缺页处理（`arch/arm64/kvm/mmu.c`）：

```
  Guest 数据 Abort（IPA 缺页）
   |
   v
  kvm_handle_guest_abort(vcpu)
   |
   +-- 读取 HPFAR_EL2（IPA 的 bits[55:12]）和 FAR_EL2
   |
   +-- 判断是否为 MMIO（ipa 在 MMIO 范围内）:
   |     是 --> io_mem_abort(vcpu, run, fault_ipa)
   |            --> kvm_io_bus_write/read()
   |            或 --> KVM_EXIT_MMIO
   |
   +-- 普通内存缺页:
         user_mem_abort(vcpu, fault, fault_ipa, ...)
           |
           +-- 获取宿主 PFN（通过 gfn_to_pfn_prot()）
           +-- kvm_set_spte_gfn()（建立 Stage 2 映射）
```

### 22.6 ARM64 vGIC（虚拟通用中断控制器）

ARM64 不使用 x86 的 APIC 架构，而是使用 GIC（Generic Interrupt Controller）。KVM 提供 vGIC v2/v3/v4 模拟：

```
  vGIC 架构对比
  ┌──────────────────────────────────────────────────────┐
  │ GICv2 模拟（软件实现）:                               │
  │   vGIC Distributor: arch/arm64/kvm/vgic/vgic-v2.c   │
  │   vGIC CPU Interface: 每 vCPU 独立                   │
  │   中断注入: kvm_vgic_inject_irq()                    │
  │                                                      │
  │ GICv3 模拟（部分硬件加速）:                           │
  │   CPU Interface 访问通过系统寄存器                    │
  │   ICC_* 寄存器由 ARM 硬件 GIC Virtualization 处理    │
  │   减少 VM-Exit（类似 x86 APICv）                     │
  │                                                      │
  │ GICv4（Posted Interrupt）:                           │
  │   ITS（Interrupt Translation Service）硬件支持       │
  │   物理 MSI 直接投递到 vCPU（无 VM-Exit）             │
  │   arch/arm64/kvm/vgic/vgic-v4.c                     │
  └──────────────────────────────────────────────────────┘
```

### 22.7 ARM64 WFI 处理（等同 x86 HLT）

ARM64 Guest 执行 WFI（Wait For Interrupt）时触发 EL2 陷阱，KVM 处理路径（`handle_exit.c:130`）：

```c
static int kvm_handle_wfx(struct kvm_vcpu *vcpu)
{
    u64 esr = kvm_vcpu_get_esr(vcpu);
    bool is_wfe = !!(esr & ESR_ELx_WFx_ISS_WFE);

    if (is_wfe) {
        // WFE: yield（让出 CPU，等待 event）
        trace_kvm_wfx_arm64(*vcpu_pc(vcpu), true);
        vcpu->stat.wfe_exit_stat++;
        kvm_vcpu_on_spin(vcpu, vcpu_mode_priv(vcpu));
    } else {
        // WFI: 等待中断（等同 x86 HLT）
        trace_kvm_wfx_arm64(*vcpu_pc(vcpu), false);
        vcpu->stat.wfi_exit_stat++;
        kvm_vcpu_wfi(vcpu);  // --> kvm_vcpu_halt() --> halt-polling
    }

    kvm_incr_pc(vcpu);  // PC 前进（跳过 WFI/WFE 指令）
    return 1;
}
```

### 22.8 x86 KVM 与 ARM64 KVM 对比

| 特性               | x86 KVM                           | ARM64 KVM                          |
|--------------------|-----------------------------------|------------------------------------|
| 硬件虚拟化指令     | VMLAUNCH/VMRESUME/VMRUN           | ERET/HVC/SMC                       |
| 状态保存结构       | VMCS（Intel）/ VMCB（AMD）        | 软件维护寄存器上下文                |
| 二级页表           | EPT（Intel）/ NPT（AMD）          | Stage 2 MMU（VTTBR_EL2）           |
| 退出原因编码       | exit_reason（枚举值）             | ESR_EL2（Exception Class + ISS）   |
| 中断控制器         | i8259/IOAPIC/LAPIC                | vGIC v2/v3/v4                      |
| 虚拟化中断投递     | APICv + Posted Interrupt          | GICv3/v4 CPU Interface 硬件支持    |
| Hypervisor 特权级  | Root Mode（VMX on Ring 0）        | EL2 （独立 Hypervisor 级别）       |
| TLB 标记           | VPID                              | VMID（Virtual Machine ID）         |
| 定时器             | TSC + LAPIC Timer                 | ARMv8 Generic Timer（CNTVCT_EL0） |
| 嵌套虚拟化         | VMX-on-VMX（vmcs02 合成）         | NV（Nested Virtualization，ARMv8.3）|
| 内核模块           | kvm.ko + kvm-intel/amd.ko         | kvm.ko（单模块，arch 内置）         |

---

## 总结

KVM 的核心架构可以用以下简图概括：

```
  用户态 (QEMU)
  +-----------------------------------------+
  |  设备模拟 | 固件 | 寄存器初始化          |
  +-----------------------------------------+
         | ioctl (KVM_RUN / KVM_SET_*)
         v
  +-----------------------------------------+
  |  KVM 核心 (virt/kvm/kvm_main.c)        |
  |  - VM/vCPU 生命周期管理                |
  |  - memslot 管理（GPA->HVA 映射）       |
  |  - I/O 总线（MMIO/PIO 分发）           |
  |  - 中断路由（irqfd/irqchip）           |
  +-----------------------------------------+
         | 架构回调 (kvm_x86_ops)
         v
  +-----------------------------------------+
  |  x86 KVM 层 (arch/x86/kvm/x86.c)      |
  |  - vcpu_enter_guest() 主循环           |
  |  - MSR / CPUID 处理                    |
  |  - LAPIC / 时钟虚拟化                  |
  |  - MMU 管理（EPT 缺页）                |
  +-----------------------------------------+
         | 硬件后端
         +------------------+
         v                  v
  +-------------+    +-------------+
  |  VMX 后端   |    |  SVM 后端   |
  |  vmx.c      |    |  svm.c      |
  |  VMLAUNCH   |    |  VMRUN      |
  |  VMCS       |    |  VMCB       |
  |  EPT        |    |  NPT        |
  +-------------+    +-------------+
         |                  |
         v                  v
  +-----------------------------------------+
  |         CPU 硬件（VMX / SVM 扩展）       |
  |  Ring -1: Hypervisor Root Mode           |
  +-----------------------------------------+
         |
         v
  +-----------------------------------------+
  |  Guest VM（Ring 0/3）                   |
  +-----------------------------------------+
```

KVM 的精髓在于：以最小的软件介入，将 Linux 内核变成一个高效的 Type-1 级 Hypervisor，充分利用硬件虚拟化扩展（VMX/SVM）、EPT/NPT、vAPIC 等特性，将 VM-Exit 次数降至最低，从而实现接近原生的虚拟化性能。

---

*由 Claude Code 分析生成*

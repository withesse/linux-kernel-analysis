# Linux 内核 ARM64（AArch64）架构深度分析

> 基于 Linux 内核主线代码（commit 8a30aeb0d）实际源码分析

---

## 目录

1. [AArch64 异常级别（Exception Levels）](#1-aarch64-异常级别)
2. [异常向量表 vectors](#2-异常向量表-vectors)
3. [MMU 与四级页表](#3-mmu-与四级页表)
4. [TCR_EL1 配置与 TTBR0/TTBR1](#4-tcr_el1-配置与-ttbr0ttbr1)
5. [struct thread_info 与 cpu_context](#5-struct-thread_info-与-cpu_context)
6. [上下文切换：cpu_switch_to](#6-上下文切换cpu_switch_to)
7. [中断处理：GICv3 与 gic_handle_irq](#7-中断处理gicv3-与-gic_handle_irq)
8. [cpu_ops：Boot 协议（PSCI / spin-table）](#8-cpu_opsboot-协议psci--spin-table)
9. [ARM64 系统寄存器：mrs/msr 与 MIDR_EL1](#9-arm64-系统寄存器mrsmsr-与-midr_el1)
10. [KASLR on ARM64](#10-kaslr-on-arm64)
11. [BTI 与 PAC：分支目标标识与指针认证](#11-bti-与-pac分支目标标识与指针认证)
12. [MTE：内存标记扩展](#12-mte内存标记扩展)
13. [SVE / SME：向量扩展支持](#13-sve--sme向量扩展支持)
14. [内核虚拟地址空间布局](#14-内核虚拟地址空间布局)
15. [ARM64 启动流程：head.S 汇编深度分析](#15-arm64-启动流程heads-汇编深度分析)
16. [MMU 初始化：__cpu_setup 与 proc.S](#16-mmu-初始化__cpu_setup-与-procs)
17. [系统调用入口：el0_svc 与 syscall 分发](#17-系统调用入口el0_svc-与-syscall-分发)
18. [ARM64 CPU features 检测机制](#18-arm64-cpu-features-检测机制)
19. [ARM64 与 KVM 协作：VHE 模式](#19-arm64-与-kvm-协作vhe-模式)
20. [PMU 性能监控单元与 perf 集成](#20-pmu-性能监控单元与-perf-集成)
21. [ARM64 五级页表（LPA2）与 52 位 VA](#21-arm64-五级页表lpa2与-52-位-va)
22. [参考文件索引](#22-参考文件索引)

---

## 1. AArch64 异常级别

### 1.1 四个异常级别概述

AArch64 定义了四个异常级别（Exception Level，EL），权限从低到高递增：

```
+--------------------------------------------------+
|  EL3  |  Secure Monitor（TrustZone / ATF）       |
|       |  PSCI 固件调用，系统安全状态切换          |
+--------------------------------------------------+
|  EL2  |  Hypervisor（KVM / Xen）                 |
|       |  虚拟化控制，Guest OS 隔离                |
+--------------------------------------------------+
|  EL1  |  内核（Kernel）                          |
|       |  OS 内核，系统调用处理，设备驱动          |
+--------------------------------------------------+
|  EL0  |  用户空间（User）                        |
|       |  应用程序，libc，普通进程                 |
+--------------------------------------------------+
```

每个 EL 拥有独立的一组系统寄存器（例如 SP_EL0/SP_EL1/SP_EL2/SP_EL3，SCTLR_EL1/SCTLR_EL2 等），切换异常级别时由硬件自动管理。

### 1.2 内核引导时的 EL 检测

arch/arm64/mm/mmu.c 第 57 行定义了引导时的 CPU 模式数组：

```c
// arch/arm64/mm/mmu.c:57
u32 __boot_cpu_mode[] = { BOOT_CPU_MODE_EL2, BOOT_CPU_MODE_EL1 };
```

这两个值表示内核支持从 EL2（Hypervisor）或 EL1（Kernel）直接引导。引导加载程序（如 U-Boot 或 UEFI）通常将 CPU 置于 EL2，内核头部代码在 arch/arm64/kernel/head.S 中检测当前 EL 并决定是否降级到 EL1。

### 1.3 EL1 的栈指针选择

entry.S 异常向量的命名约定体现了 EL 与栈指针（SP）选择的关系：

- **EL1t**：使用 SP_EL0 作为栈指针（极少使用）
- **EL1h**：使用 SP_EL1 作为栈指针（内核正常运行模式）

向量表标签 1h 和 1t 中的 h（handler）和 t（thread）正是对这两种模式的区分，见 entry.S 第 520-538 行中的 kernel_ventry 宏展开。

---

## 2. 异常向量表 vectors

### 2.1 向量表定义

AArch64 异常向量表由 VBAR_EL1（Vector Base Address Register）指向。Linux 内核的主向量表定义在：

**arch/arm64/kernel/entry.S，第 519 行：**

```asm
    .align  11                        // 2KB 对齐（向量表基地址必须 2KB 对齐）
SYM_CODE_START(vectors)
    kernel_ventry   1, t, 64, sync    // Synchronous EL1t
    kernel_ventry   1, t, 64, irq     // IRQ EL1t
    kernel_ventry   1, t, 64, fiq     // FIQ EL1t
    kernel_ventry   1, t, 64, error   // Error EL1t

    kernel_ventry   1, h, 64, sync    // Synchronous EL1h
    kernel_ventry   1, h, 64, irq     // IRQ EL1h
    kernel_ventry   1, h, 64, fiq     // FIQ EL1h
    kernel_ventry   1, h, 64, error   // Error EL1h

    kernel_ventry   0, t, 64, sync    // Synchronous 64-bit EL0
    kernel_ventry   0, t, 64, irq     // IRQ 64-bit EL0
    kernel_ventry   0, t, 64, fiq     // FIQ 64-bit EL0
    kernel_ventry   0, t, 64, error   // Error 64-bit EL0

    kernel_ventry   0, t, 32, sync    // Synchronous 32-bit EL0
    kernel_ventry   0, t, 32, irq     // IRQ 32-bit EL0
    kernel_ventry   0, t, 32, fiq     // FIQ 32-bit EL0
    kernel_ventry   0, t, 32, error   // Error 32-bit EL0
SYM_CODE_END(vectors)
```

向量表共 16 个条目（4 组 x 4 种异常类型），每个条目占 128 字节（.align 7，见 kernel_ventry 宏第 40 行）。

### 2.2 向量表结构图

```
VBAR_EL1 指向的 2KB 对齐地址
+--------------------------------------------------------------------------+
| 偏移 0x000 | EL1t Synchronous  (SP_EL0 in use, sync exception)           |
| 偏移 0x080 | EL1t IRQ          (SP_EL0 in use, IRQ)                      |
| 偏移 0x100 | EL1t FIQ          (SP_EL0 in use, FIQ)                      |
| 偏移 0x180 | EL1t SError       (SP_EL0 in use, async abort)              |
+--------------------------------------------------------------------------+
| 偏移 0x200 | EL1h Synchronous  (SP_EL1 in use, sync exception) <- 常用   |
| 偏移 0x280 | EL1h IRQ          (SP_EL1 in use, IRQ)            <- 常用   |
| 偏移 0x300 | EL1h FIQ          (SP_EL1 in use, FIQ)                      |
| 偏移 0x380 | EL1h SError       (SP_EL1 in use, async abort)              |
+--------------------------------------------------------------------------+
| 偏移 0x400 | EL0/64 Synchronous (from AArch64 EL0, sync)     <- 系统调用 |
| 偏移 0x480 | EL0/64 IRQ        (from AArch64 EL0, IRQ)                   |
| 偏移 0x500 | EL0/64 FIQ        (from AArch64 EL0, FIQ)                   |
| 偏移 0x580 | EL0/64 SError     (from AArch64 EL0, async abort)           |
+--------------------------------------------------------------------------+
| 偏移 0x600 | EL0/32 Synchronous (from AArch32 EL0, sync)     <- compat   |
| 偏移 0x680 | EL0/32 IRQ        (from AArch32 EL0, IRQ)                   |
| 偏移 0x700 | EL0/32 FIQ        (from AArch32 EL0, FIQ)                   |
| 偏移 0x780 | EL0/32 SError     (from AArch32 EL0, async abort)           |
+--------------------------------------------------------------------------+
```

### 2.3 kernel_ventry 宏详解

kernel_ventry 宏（entry.S 第 39-101 行）是每个向量条目的骨架，关键操作：

```asm
.macro kernel_ventry, el:req, ht:req, regsize:req, label:req
    .align 7                            // 每个向量槽 128 字节
    sub    sp, sp, #PT_REGS_SIZE        // 在栈上分配 pt_regs 结构体空间
    // ... 检测栈溢出 ...
    add    sp, sp, x0
    sub    x0, sp, x0
    tbnz   x0, #THREAD_SHIFT, 0f       // 若溢出则跳转到溢出处理
    // 正常路径
    b      el\el\ht\()_\regsize\()_\label   // 跳转到实际处理函数
```

栈溢出时（THREAD_SHIFT 位为 1），跳转到 __bad_stack，切换到专用溢出栈（overflow_stack + OVERFLOW_STACK_SIZE），见第 85 行：

```asm
    adr_this_cpu sp, overflow_stack + OVERFLOW_STACK_SIZE, x0
```

### 2.4 kernel_entry 宏：保存寄存器

异常发生后，kernel_entry 宏（第 197 行）负责在栈帧中保存所有通用寄存器：

```asm
.macro  kernel_entry, el, regsize = 64
    // 保存 x0-x29（30 个 64 位通用寄存器）
    stp    x0,  x1,  [sp, #16 * 0]
    stp    x2,  x3,  [sp, #16 * 1]
    // ... 依此类推 ...
    stp    x28, x29, [sp, #16 * 14]
    // 来自 EL0 时，额外保存用户态 SP
    mrs    x21, sp_el0
    // 加载当前 task_struct 指针
    ldr_this_cpu  tsk, __entry_task, x20
    msr    sp_el0, tsk          // sp_el0 用于快速访问 current
```

寄存器 x28（tsk）专用于指向 thread_info/task_struct，见 entry.S 第 509 行：

```asm
tsk    .req    x28    // current thread_info
```

### 2.5 KPTI 与 tramp_vectors

当启用 CONFIG_UNMAP_KERNEL_AT_EL0（内核页表隔离，用于 Meltdown 缓解）时，用户空间在内核页表中没有内核映射，异常从 EL0 进入时通过 tramp_vectors（蹦床向量，entry.S 第 760 行）过渡：

```asm
SYM_CODE_START_LOCAL_NOALIGN(tramp_vectors)
    // 从 tramp_pg_dir 切换到 swapper_pg_dir
    tramp_map_kernel x30
    // 再跳回正常向量表
    msr    vbar_el1, x30
```

---

## 3. MMU 与四级页表

### 3.1 ARM64 页表层级

ARM64 支持最多 4 级（或 5 级 LPA2）页表转换，内核通常使用 4 级：

```
虚拟地址（以 48 位 VA、4K 页为例）：
  [63:48] 符号扩展位（全 0 或全 1）
  [47:39] PGD index（9 bits -> 512 entries）
  [38:30] PUD index（9 bits -> 512 entries）
  [29:21] PMD index（9 bits -> 512 entries）
  [20:12] PTE index（9 bits -> 512 entries）
  [11: 0] 页内偏移（12 bits -> 4KB）
```

```
                  48 位虚拟地址
+------+--------+--------+--------+--------+------------+
| 63:48|  47:39 |  38:30 |  29:21 |  20:12 |   11:0     |
| 扩展  |  PGD   |  PUD   |  PMD   |  PTE   |  页内偏移  |
+------+--------+--------+--------+--------+------------+
           |         |         |         |
           v         v         v         v
        PGD 表     PUD 表    PMD 表    PTE 表 --> 物理页
       (swapper_pg_dir)
```

### 3.2 页表层级宏定义

**arch/arm64/include/asm/pgtable-hwdef.h** 中定义了各级的偏移宏：

```c
// pgtable-hwdef.h:55（CONFIG_PGTABLE_LEVELS > 2）
#define PMD_SHIFT       ARM64_HW_PGTABLE_LEVEL_SHIFT(2)
#define PMD_SIZE        (_AC(1, UL) << PMD_SHIFT)    // 2MB（4K页）
#define PMD_MASK        (~(PMD_SIZE-1))
#define PTRS_PER_PMD    (1 << PTDESC_TABLE_SHIFT)    // 512

// pgtable-hwdef.h:65（CONFIG_PGTABLE_LEVELS > 3）
#define PUD_SHIFT       ARM64_HW_PGTABLE_LEVEL_SHIFT(1)
#define PUD_SIZE        (_AC(1, UL) << PUD_SHIFT)    // 1GB（4K页）
#define PUD_MASK        (~(PUD_SIZE-1))
#define PTRS_PER_PUD    (1 << PTDESC_TABLE_SHIFT)    // 512

// 顶级 PGD
#define PGDIR_SHIFT     ARM64_HW_PGTABLE_LEVEL_SHIFT(4 - CONFIG_PGTABLE_LEVELS)
#define PGDIR_SIZE      (_AC(1, UL) << PGDIR_SHIFT)  // 512GB（4K页）
#define PTRS_PER_PGD    (1 << (VA_BITS - PGDIR_SHIFT))
```

计算公式由 ARM64_HW_PGTABLE_LEVEL_SHIFT 统一表达（第 47 行）：

```c
#define ARM64_HW_PGTABLE_LEVEL_SHIFT(n) \
    (PTDESC_TABLE_SHIFT * (4 - (n)) + PTDESC_ORDER)
```

### 3.3 PTE 位域定义

**arch/arm64/include/asm/pgtable-hwdef.h，第 164-177 行：**

```c
#define PTE_VALID       (_AT(pteval_t, 1) << 0)   // 描述符有效
#define PTE_TYPE_PAGE   (_AT(pteval_t, 3) << 0)   // 类型：页描述符
#define PTE_USER        (_AT(pteval_t, 1) << 6)   // AP[1]: 用户可访问
#define PTE_RDONLY      (_AT(pteval_t, 1) << 7)   // AP[2]: 只读
#define PTE_SHARED      (_AT(pteval_t, 3) << 8)   // SH[1:0]: 内部共享
#define PTE_AF          (_AT(pteval_t, 1) << 10)  // 访问标志
#define PTE_NG          (_AT(pteval_t, 1) << 11)  // nG: 非全局（ASID）
#define PTE_GP          (_AT(pteval_t, 1) << 50)  // BTI 保护页
#define PTE_DBM         (_AT(pteval_t, 1) << 51)  // 脏位管理
#define PTE_CONT        (_AT(pteval_t, 1) << 52)  // 连续映射提示
#define PTE_PXN         (_AT(pteval_t, 1) << 53)  // 特权不可执行
#define PTE_UXN         (_AT(pteval_t, 1) << 54)  // 用户不可执行
```

pgtable.h 第 153-160 行基于这些位定义了便捷宏：

```c
#define pte_young(pte)      (!!(pte_val(pte) & PTE_AF))
#define pte_special(pte)    (!!(pte_val(pte) & PTE_SPECIAL))
#define pte_write(pte)      (!!(pte_val(pte) & PTE_WRITE))
#define pte_user_exec(pte)  (!(pte_val(pte) & PTE_UXN))
#define pte_tagged(pte)     ((pte_val(pte) & PTE_ATTRINDX_MASK) == \
                             PTE_ATTRINDX(MT_NORMAL_TAGGED))
```

### 3.4 页表初始化流程

arch/arm64/mm/mmu.c 中的页表初始化采用递归下钻的模式，调用链为：

```
__create_pgd_mapping_locked()    [mmu.c:467]
  +-- alloc_init_p4d()           [mmu.c:416]
        +-- alloc_init_pud()     [mmu.c:350]
              +-- alloc_init_cont_pmd()  [mmu.c:292]
                    +-- init_pmd()      [mmu.c:253]
                          +-- alloc_init_cont_pte()  [mmu.c:197]
                                +-- init_pte()       [mmu.c:174]
```

每一级都检查是否可以使用块映射（Section Mapping）来减少 TLB 条目数：

```c
// mmu.c:387 -- 4K 粒度支持 1GB PUD 块映射
if (pud_sect_supported() &&
   ((addr | next | phys) & ~PUD_MASK) == 0 &&
    (flags & NO_BLOCK_MAPPINGS) == 0) {
    pud_set_huge(pudp, phys, prot);
```

---

## 4. TCR_EL1 配置与 TTBR0/TTBR1

### 4.1 双地址空间设计

ARM64 的虚拟地址空间被分为两半，由 TTBR0_EL1 和 TTBR1_EL1 分别管理：

```
虚拟地址空间（以 48 位 VA 为例）：
+---------------------------+  0xFFFF_FFFF_FFFF_FFFF
|   内核空间（TTBR1 管理）   |
|   PAGE_OFFSET 以上         |
|   ~0xFFFF_0000_0000_0000  |
+---------------------------+  PAGE_OFFSET
|         无效区域           |  （地址不规范，访问触发 fault）
+---------------------------+  0x0000_FFFF_FFFF_FFFF
|   用户空间（TTBR0 管理）   |
|   0 ~ TASK_SIZE_64        |
+---------------------------+  0x0000_0000_0000_0000
```

arch/arm64/include/asm/memory.h 第 44-46 行：

```c
#define VA_BITS         (CONFIG_ARM64_VA_BITS)
#define _PAGE_OFFSET(va) (-(UL(1) << (va)))
#define PAGE_OFFSET      (_PAGE_OFFSET(VA_BITS))   // 内核线性映射基地址
```

### 4.2 TCR_EL1 关键字段

Translation Control Register（TCR_EL1）控制两套地址翻译的参数，pgtable-hwdef.h 第 231-277 行定义了所有字段宏：

| 字段 | 宏 | 含义 |
|------|----|------|
| T0SZ | TCR_T0SZ(x) | TTBR0 地址空间大小（64-VA_BITS） |
| T1SZ | TCR_T1SZ(x) | TTBR1 地址空间大小（64-VA_BITS） |
| TG0  | TCR_TG0_4K/16K/64K | TTBR0 页粒度 |
| TG1  | TCR_TG1_4K/16K/64K | TTBR1 页粒度 |
| IRGN0/1 | TCR_IRGN0_WBWA | 内部回写缓存策略 |
| ORGN0/1 | TCR_ORGN0_WBWA | 外部回写缓存策略 |
| SH0/1 | TCR_SH0_INNER | 内部共享性 |
| IPS  | TCR_IPS_MASK | 中间物理地址大小 |
| TBI0/1 | TCR_TBI0/1 | 顶字节忽略（MTE/PAC 相关） |
| HA   | TCR_HA | 硬件访问标志更新 |
| HD   | TCR_HD | 硬件脏位管理 |

典型配置（4K 页，48 位 VA）：

```
TCR_EL1 = T0SZ=16 | T1SZ=16 | TG0=4K | TG1=4K |
           IRGN0=WBWA | ORGN0=WBWA | SH0=Inner |
           IRGN1=WBWA | ORGN1=WBWA | SH1=Inner |
           IPS=0b101 (48-bit PA)
```

### 4.3 TTBR 切换

进程切换时，TTBR0_EL1 随之切换（指向新进程的用户页表），TTBR1_EL1 始终指向 swapper_pg_dir（内核页表）保持不变。

entry.S 第 622-626 行（tramp_map_kernel）展示了 TTBR1 的操作：

```asm
    mrs    \tmp, ttbr1_el1
    add    \tmp, \tmp, #TRAMP_SWAPPER_OFFSET
    bic    \tmp, \tmp, #USER_ASID_FLAG
    msr    ttbr1_el1, \tmp
```

pgtable.h 中的 emit_pte_barriers() 函数（第 43-60 行）解释了 PTE 更新后必须的屏障序列：

```c
static inline void emit_pte_barriers(void)
{
    // dsb(ishst)：使页表写操作对硬件 table-walker 可见
    dsb(ishst);
    // isb：清除流水线中的"无效翻译"投机标记
    isb();
}
```

---

## 5. struct thread_info 与 cpu_context

### 5.1 struct thread_info

**arch/arm64/include/asm/thread_info.h，第 24-46 行：**

```c
struct thread_info {
    unsigned long   flags;          // 低层标志位（TIF_* 位图）
#ifdef CONFIG_ARM64_SW_TTBR0_PAN
    u64             ttbr0;          // 保存的 TTBR0_EL1（SW-PAN 用）
#endif
    union {
        u64         preempt_count;  // 0 => 可抢占，<0 => bug
        struct {
            u32     count;          // 实际抢占计数
            u32     need_resched;   // 需要重新调度标志
        } preempt;
    };
#ifdef CONFIG_SHADOW_CALL_STACK
    void            *scs_base;      // Shadow Call Stack 基地址
    void            *scs_sp;        // Shadow Call Stack 当前指针
#endif
    u32             cpu;            // 当前 CPU 编号
};
```

thread_info 内嵌在 task_struct 中（通过 task_struct::thread_info 字段），可以通过 sp_el0 寄存器在异常处理中快速访问：

```asm
// entry.S:223-224
ldr_this_cpu  tsk, __entry_task, x20   // 从 per-cpu 变量获取 task_struct
msr           sp_el0, tsk              // 存入 sp_el0 以便快速访问
```

### 5.2 重要的 TIF 标志位

thread_info.h 第 60-87 行定义了 ARM64 的线程信息标志：

```c
#define TIF_SIGPENDING      0   // 待处理信号
#define TIF_NEED_RESCHED    1   // 需要重新调度
#define TIF_NOTIFY_RESUME   3   // 返回用户空间前的回调
#define TIF_FOREIGN_FPSTATE 4   // CPU 浮点寄存器不属于当前任务
#define TIF_MTE_ASYNC_FAULT 6   // MTE 异步标签检查错误
#define TIF_SYSCALL_TRACE   8   // 系统调用跟踪
#define TIF_SECCOMP         11  // 安全计算过滤
#define TIF_32BIT           22  // 32 位（AArch32）进程
#define TIF_SVE             23  // 正在使用 SVE 扩展
#define TIF_SSBD            25  // 需要 SSBD 缓解
#define TIF_SME             27  // 正在使用 SME 扩展
#define TIF_LAZY_MMU_PENDING 31 // 懒惰 MMU 模式待处理操作
```

### 5.3 struct cpu_context

**arch/arm64/include/asm/processor.h，第 133-147 行：**

```c
struct cpu_context {
    unsigned long x19;   // 被调用者保存寄存器（callee-saved）
    unsigned long x20;
    unsigned long x21;
    unsigned long x22;
    unsigned long x23;
    unsigned long x24;
    unsigned long x25;
    unsigned long x26;
    unsigned long x27;
    unsigned long x28;
    unsigned long fp;    // x29 - 帧指针（Frame Pointer）
    unsigned long sp;    // 栈指针快照
    unsigned long pc;    // 程序计数器（切换后的返回地址）
};
```

AArch64 ABI 规定 x19-x28 为被调用者保存寄存器（callee-saved），上下文切换只需保存/恢复这些寄存器，以及 fp、sp、pc。x0-x18 由调用者保存，切换时不需要处理。

### 5.4 struct thread_struct

**arch/arm64/include/asm/processor.h，第 149-201 行** 展示了完整的线程状态：

```c
struct thread_struct {
    struct cpu_context  cpu_context;    // CPU 上下文（切换核心）

    struct {
        unsigned long   tp_value;       // TPIDR_EL0：用户 TLS 指针
        unsigned long   tp2_value;      // TPIDR2_EL0（SME 懒惰保存）
        u64             fpmr;           // FPMR 寄存器
        unsigned long   pad;
        struct user_fpsimd_state fpsimd_state;  // 浮点/SIMD 状态
    } uw;                               // 用户空间白名单字段

    enum fp_type        fp_type;        // FPSIMD 或 SVE 状态
    unsigned int        fpsimd_cpu;     // 最后加载 FP 状态的 CPU
    void                *sve_state;     // SVE 寄存器存储
    void                *sme_state;     // SME ZA/ZT 状态存储
    unsigned int        vl[ARM64_VEC_MAX]; // SVE/SME 向量长度
    unsigned long       fault_address;  // 最近一次 fault 地址
    unsigned long       fault_code;     // ESR_EL1 值
    struct debug_info   debug;          // 硬件断点信息

#ifdef CONFIG_ARM64_PTR_AUTH
    struct ptrauth_keys_user  keys_user;    // 用户 PAC 密钥
    struct ptrauth_keys_kernel keys_kernel; // 内核 PAC 密钥
#endif
#ifdef CONFIG_ARM64_MTE
    u64                 mte_ctrl;       // MTE 控制字段
#endif
    u64                 sctlr_user;     // 用户 SCTLR 位（PAC/TCF）
    u64                 svcr;           // SVE/SME 控制寄存器快照
    u64                 tpidr2_el0;
    u64                 por_el0;        // Permission Overlay 寄存器
};
```

---

## 6. 上下文切换：cpu_switch_to

### 6.1 __switch_to 软件部分

**arch/arm64/kernel/process.c，第 706-745 行：**

```c
struct task_struct *__switch_to(struct task_struct *prev,
                                struct task_struct *next)
{
    struct task_struct *last;

    fpsimd_thread_switch(next);      // 懒惰 FP 状态切换
    tls_thread_switch(next);         // TLS 寄存器切换
    hw_breakpoint_thread_switch(next); // 硬件断点切换
    contextidr_thread_switch(next);  // CONTEXTIDR（调试用）
    entry_task_switch(next);         // 更新 per-cpu __entry_task
    ssbs_thread_switch(next);        // SSBS（Spectre-v4 缓解）
    cntkctl_thread_switch(prev, next); // 计数器访问控制
    ptrauth_thread_switch_user(next); // 切换用户 PAC 密钥
    permission_overlay_switch(next); // POE 权限覆盖切换
    gcs_thread_switch(next);         // GCS（守卫调用栈）切换

    // 完成所有 pending TLB/cache 维护操作
    dsb(ish);

    // MTE 线程切换（必须在 dsb 之后）
    mte_thread_switch(next);

    // 避免昂贵的 SCTLR_EL1 访问（仅在必要时更新）
    if (prev->thread.sctlr_user != next->thread.sctlr_user)
        update_sctlr_el1(next->thread.sctlr_user);

    // 实际的 CPU 寄存器切换（汇编实现）
    last = cpu_switch_to(prev, next);

    return last;
}
```

### 6.2 cpu_switch_to 汇编核心

**arch/arm64/kernel/entry.S，第 823-850 行：**

```asm
/*
 * AArch64 寄存器切换。保存并恢复被调用者保存的寄存器。
 * 入口：
 *   x0 = 前一个 task_struct（必须跨切换保留）
 *   x1 = 下一个 task_struct
 */
SYM_FUNC_START(cpu_switch_to)
    save_and_disable_daif x11       // 保存并禁用所有异常（DAIF）

    mov    x10, #THREAD_CPU_CONTEXT
    add    x8, x0, x10             // x8 = &prev->thread.cpu_context

    // 保存前一个任务的被调用者保存寄存器
    mov    x9, sp
    stp    x19, x20, [x8], #16    // 保存 x19-x20
    stp    x21, x22, [x8], #16    // 保存 x21-x22
    stp    x23, x24, [x8], #16    // 保存 x23-x24
    stp    x25, x26, [x8], #16    // 保存 x25-x26
    stp    x27, x28, [x8], #16    // 保存 x27-x28
    stp    x29, x9,  [x8], #16    // 保存 fp 和 sp
    str    lr,  [x8]              // 保存 pc（lr 是返回地址）

    // 加载下一个任务的寄存器
    add    x8, x1, x10            // x8 = &next->thread.cpu_context
    ldp    x19, x20, [x8], #16
    ldp    x21, x22, [x8], #16
    ldp    x23, x24, [x8], #16
    ldp    x25, x26, [x8], #16
    ldp    x27, x28, [x8], #16
    ldp    x29, x9,  [x8], #16
    ldr    lr,  [x8]
    mov    sp, x9                 // 恢复 sp（切换内核栈）
    msr    sp_el0, x1             // sp_el0 = next（快速访问 current）
    ptrauth_keys_install_kernel x1, x8, x9, x10  // 切换内核 PAC 密钥
    scs_save x0                   // 保存影子调用栈指针
    scs_load_current              // 加载新任务的影子调用栈
    restore_irq x11               // 恢复中断状态
    ret                           // 返回到 next 任务的 pc
SYM_FUNC_END(cpu_switch_to)
```

### 6.3 上下文切换时序图

```
prev task                     scheduler                    next task
    |                              |                            |
    +--- __switch_to(prev,next) -->|                            |
    |    fpsimd_thread_switch()    |                            |
    |    tls_thread_switch()       |                            |
    |    ptrauth_thread_switch()   |                            |
    |    dsb(ish)                  |                            |
    |    cpu_switch_to(prev,next)  |                            |
    |    |                         |                            |
    |    | stp x19-x28,fp,sp,lr   |  -> prev.cpu_context       |
    |    | (sp = next 内核栈)      |                            |
    |    | ldp x19-x28,fp,sp,lr   |  <- next.cpu_context       |
    |    | msr sp_el0, next        |                            |
    |    | ret                     |  (跳转到 next 的 pc)       |
    |                              |                            |
    |                              |        继续在此 CPU 执行 -->|
```

### 6.4 新进程的 cpu_context 初始化

process.c 第 508-509 行展示了 fork 时如何设置新进程的上下文：

```c
p->thread.cpu_context.pc = (unsigned long)ret_from_fork;
p->thread.cpu_context.sp = (unsigned long)childregs;
// fp 指向栈帧的元数据位置
p->thread.cpu_context.fp = (unsigned long)&childregs->stackframe;
```

对于内核线程（第 502-503 行）：

```c
p->thread.cpu_context.x19 = (unsigned long)args->fn;   // 线程函数
p->thread.cpu_context.x20 = (unsigned long)args->fn_arg; // 参数
```

---

## 7. 中断处理：GICv3 与 gic_handle_irq

### 7.1 ARM64 中断处理架构

```
硬件中断源（设备）
       |
       v
  GIC Distributor (GICD)
  - 全局 SPI 路由与优先级
  - 寄存器基地址：dist_base
       |
       v
  GIC Redistributor (GICR) [每 CPU 一个]
  - PPI / SGI 管理
  - LPI（消息中断）支持
       |
       v
  GIC CPU Interface (通过系统寄存器访问)
  - ICC_IAR1_EL1：中断确认寄存器
  - ICC_EOIR1_EL1：中断结束寄存器
  - ICC_PMR_EL1：优先级屏蔽寄存器
       |
       v
  CPU 核心异常
       |
       v
  entry.S::el0/el1_irq_handler
       |
       v
  handle_arch_irq()  [irq.c:87]
       |
       v
  gic_handle_irq()   [irq-gic-v3.c:915]
```

### 7.2 GICv3 数据结构

**drivers/irqchip/irq-gic-v3.c，第 56-70 行：**

```c
struct gic_chip_data {
    struct fwnode_handle    *fwnode;
    phys_addr_t             dist_phys_base;  // GICD 物理基地址
    void __iomem            *dist_base;      // GICD 虚拟地址
    struct redist_region    *redist_regions; // GICR 区域数组
    struct rdists           rdists;          // per-CPU Redistributor 状态
    struct irq_domain       *domain;         // Linux IRQ 域
    u64                     redist_stride;   // GICR 步长
    u32                     nr_redist_regions;
    u64                     flags;           // 硬件工作区标志
    bool                    has_rss;         // 范围特定序列号支持
};
```

### 7.3 irq.c 中的处理器注册

**arch/arm64/kernel/irq.c，第 87-88 行：**

```c
void (*handle_arch_irq)(struct pt_regs *) __ro_after_init = default_handle_irq;
void (*handle_arch_fiq)(struct pt_regs *) __ro_after_init = default_handle_fiq;
```

GICv3 初始化完成后（irq-gic-v3.c 第 2037 行）：

```c
set_handle_irq(gic_handle_irq);   // 注册 gic_handle_irq 为根中断处理函数
```

### 7.4 gic_handle_irq 实现

**drivers/irqchip/irq-gic-v3.c，第 915-921 行：**

```c
static void __exception_irq_entry gic_handle_irq(struct pt_regs *regs)
{
    if (unlikely(gic_supports_nmi() && !interrupts_enabled(regs)))
        __gic_handle_irq_from_irqsoff(regs);  // 来自 IRQ 关闭上下文（NMI）
    else
        __gic_handle_irq_from_irqson(regs);   // 来自 IRQ 开启上下文（普通 IRQ）
}
```

__gic_handle_irq（第 818-829 行）读取 IAR 寄存器并分发：

```c
static void __gic_handle_irq(u32 irqnr, struct pt_regs *regs)
{
    if (gic_irqnr_is_special(irqnr))   // 1020-1023 是特殊伪中断号
        return;

    gic_complete_ack(irqnr);           // 写 EOIR1_EL1 结束信号传递

    if (generic_handle_domain_irq(gic_data.domain, irqnr)) {
        WARN_ONCE(true, "Unexpected interrupt (irqnr %u)\n", irqnr);
        gic_deactivate_unhandled(irqnr);
    }
}
```

### 7.5 IRQ 栈初始化

**arch/arm64/kernel/irq.c，第 54-63 行：**

```c
static void __init init_irq_stacks(void)
{
    int cpu;
    unsigned long *p;

    for_each_possible_cpu(cpu) {
        // 使用 vmap 分配每 CPU IRQ 专用栈（带保护页）
        p = arch_alloc_vmap_stack(IRQ_STACK_SIZE, early_cpu_to_node(cpu));
        per_cpu(irq_stack_ptr, cpu) = p;
    }
}
```

### 7.6 IRQ 类型分类（GICv3）

| 中断类型 | 号段 | 说明 |
|----------|------|------|
| SGI (Software Generated Interrupt) | 0-15 | CPU 间中断，用于 SMP IPI |
| PPI (Private Peripheral Interrupt) | 16-31 | 每 CPU 私有，如定时器（IRQ 30）|
| SPI (Shared Peripheral Interrupt) | 32-1019 | 共享外设中断，由 GICD 路由 |
| 特殊号 | 1020-1023 | 伪中断号，无实际中断 |
| LPI (Locality-specific Peripheral Interrupt) | 8192+ | ITS 消息中断（PCIe MSI）|

---

## 8. cpu_ops：Boot 协议（PSCI / spin-table）

### 8.1 struct cpu_operations 接口

**arch/arm64/include/asm/cpu_ops.h，第 35-47 行：**

```c
struct cpu_operations {
    const char  *name;                          // 在 DT 中的名称
    int         (*cpu_init)(unsigned int);      // 读取 enable-method 数据
    int         (*cpu_prepare)(unsigned int);   // 早期准备（测试是否可引导）
    int         (*cpu_boot)(unsigned int);      // 引导目标 CPU 进入内核
    void        (*cpu_postboot)(void);          // 引导后清理（目标 CPU 执行）
#ifdef CONFIG_HOTPLUG_CPU
    bool        (*cpu_can_disable)(unsigned int cpu);
    int         (*cpu_disable)(unsigned int cpu);
    void        (*cpu_die)(unsigned int cpu);   // CPU 下线（不返回）
    int         (*cpu_kill)(unsigned int cpu);  // 确认目标 CPU 已下线
#endif
};
```

### 8.2 支持的引导协议

**arch/arm64/kernel/cpu_ops.c，第 25-37 行：**

```c
// DT 系统支持的 CPU 操作
static const struct cpu_operations *const dt_supported_cpu_ops[] = {
    &smp_spin_table_ops,    // spin-table 协议
    &cpu_psci_ops,          // PSCI 协议
    NULL,
};

// ACPI 系统支持的 CPU 操作
static const struct cpu_operations *const acpi_supported_cpu_ops[] = {
#ifdef CONFIG_ARM64_ACPI_PARKING_PROTOCOL
    &acpi_parking_protocol_ops,  // ACPI parking protocol
#endif
    &cpu_psci_ops,              // PSCI 协议
    NULL,
};
```

### 8.3 协议选择流程

init_cpu_ops() 函数（第 99-113 行）从 DT 或 ACPI 中读取 enable-method 属性：

```
设备树 CPU 节点：
  cpu@0 {
    compatible = "arm,cortex-a55";
    enable-method = "psci";     // 或 "spin-table"
    ...
  }
      |
      | of_get_property(dn, "enable-method", ...)
      v
cpu_get_ops(enable_method)      // 匹配 cpu_operations.name
      |
      v
cpu_ops[cpu] = &cpu_psci_ops    // 或 &smp_spin_table_ops
```

### 8.4 两种协议对比

**spin-table 协议：**
- 辅助 CPU 在固件中自旋等待，polling 一个内存地址
- 主 CPU 写入目标地址后，辅助 CPU 跳转执行
- 简单但需要固件配合，适用于简单嵌入式场景

**PSCI 协议（推荐）：**
- 通过 SMC/HVC 指令调用 EL3 固件服务
- CPU_ON（PSCI_0_2_FN_CPU_ON = 0xC4000003）唤醒目标 CPU
- CPU_OFF 使 CPU 下线，CPU_SUSPEND 实现 idle
- 标准化、可移植，Apple Silicon、Qualcomm 等都使用此协议

---

## 9. ARM64 系统寄存器：mrs/msr 与 MIDR_EL1

### 9.1 系统寄存器访问指令

AArch64 使用专用指令访问系统寄存器，编码为：

```
MRS Xt, <sysreg>   // 读系统寄存器到通用寄存器
MSR <sysreg>, Xt   // 写通用寄存器到系统寄存器
```

内核封装了 read_sysreg()/write_sysreg() 宏（asm/sysreg.h），例如：

```c
// process.c:253
write_sysreg(0, tpidr_el0);                   // 清除 TLS 寄存器

// process.c:440
*task_user_tls(p) = read_sysreg(tpidr_el0);  // 读取当前 TLS 值

// process.c:443
p->thread.por_el0 = read_sysreg_s(SYS_POR_EL0);  // 权限覆盖寄存器
```

对于不在标准编码表中的新寄存器，使用 _s 后缀（通过数值编码）：

```c
// process.c:254
write_sysreg_s(0, SYS_TPIDR2_EL0);  // SME 的第二 TLS 寄存器
```

### 9.2 MIDR_EL1：CPU ID 寄存器

**arch/arm64/include/asm/cputype.h，第 24-42 行** 定义了 MIDR_EL1 的位域解析：

```
MIDR_EL1 位域布局（31:0）：
+--------+------+------+--------+----------+--------+
| [31:24]|[23:20]|[19:16]|[15:4] |  [7:4]  | [3:0]  |
|Implement| Var  | Arch  | PartNum| (Variant)| Rev   |
| 0x41=ARM| ant  | 0xF   |       |          |        |
+--------+------+------+--------+----------+--------+
```

```c
#define MIDR_REVISION(midr)      ((midr) & 0xf)
#define MIDR_PARTNUM(midr)       (((midr) >> 4) & 0xfff)
#define MIDR_ARCHITECTURE(midr)  (((midr) >> 16) & 0xf)
#define MIDR_VARIANT(midr)       (((midr) >> 20) & 0xf)
#define MIDR_IMPLEMENTOR(midr)   (((midr) >> 24) & 0xff)
```

cputype.h 第 54-63 行列出了已知的实现者 ID：

```c
#define ARM_CPU_IMP_ARM       0x41   // ARM Limited
#define ARM_CPU_IMP_QCOM      0x51   // Qualcomm
#define ARM_CPU_IMP_NVIDIA    0x4E   // NVIDIA
#define ARM_CPU_IMP_APPLE     0x61   // Apple
#define ARM_CPU_IMP_AMPERE    0xC0   // Ampere Computing
#define ARM_CPU_IMP_MICROSOFT 0x6D   // Microsoft
```

以及部件号（PartNum）示例（第 66-100 行）：

```c
#define ARM_CPU_PART_CORTEX_A53   0xD03
#define ARM_CPU_PART_CORTEX_A55   0xD05
#define ARM_CPU_PART_CORTEX_A76   0xD0B
#define ARM_CPU_PART_NEOVERSE_N1  0xD0C
#define ARM_CPU_PART_CORTEX_A710  0xD47
#define ARM_CPU_PART_CORTEX_X4    0xD82   // 最新高端核心
#define ARM_CPU_PART_NEOVERSE_N3  0xD8E   // 服务器核心
```

### 9.3 MPIDR_EL1：核心拓扑寄存器

setup.c 第 91-96 行展示了 MPIDR_EL1 的使用：

```c
void __init smp_setup_processor_id(void)
{
    u64 mpidr = read_cpuid_mpidr() & MPIDR_HWID_BITMASK;
    set_cpu_logical_map(0, mpidr);
    pr_info("Booting Linux on physical CPU 0x%010lx [0x%08x]\n",
            (unsigned long)mpidr, read_cpuid_id());
}
```

MPIDR_EL1 编码 CPU 的亲和性层次（Aff0/Aff1/Aff2/Aff3），用于 SMP 路由和 GIC 亲和性路由。

### 9.4 常用系统寄存器速查

| 寄存器 | 访问级别 | 用途 |
|--------|----------|------|
| SCTLR_EL1 | EL1 | 系统控制（MMU、Cache、PAC 使能） |
| TCR_EL1 | EL1 | 翻译控制（VA 位数、页粒度） |
| TTBR0_EL1 | EL1 | 用户空间页表基地址 + ASID |
| TTBR1_EL1 | EL1 | 内核空间页表基地址 + ASID |
| ESR_EL1 | EL1 | 异常综合寄存器（故障原因） |
| FAR_EL1 | EL1 | 故障地址寄存器 |
| ELR_EL1 | EL1 | 异常链接寄存器（返回地址） |
| SPSR_EL1 | EL1 | 保存的程序状态 |
| DAIF | EL1 | 调试/异步/IRQ/FIQ 掩码 |
| TPIDR_EL0 | EL0/EL1 | 用户 TLS 指针 |
| MIDR_EL1 | EL1（只读）| CPU 型号标识 |
| MPIDR_EL1 | EL1（只读）| CPU 拓扑标识 |

---

## 10. KASLR on ARM64

### 10.1 KASLR 基本原理

KASLR（Kernel Address Space Layout Randomization）在 ARM64 上通过在物理地址空间随机放置内核镜像来实现。启用条件检查在 arch/arm64/kernel/kaslr.c：

```c
// kaslr.c:13
bool __ro_after_init __kaslr_is_enabled = false;

// kaslr.c:15-33
void __init kaslr_init(void)
{
    if (kaslr_disabled_cmdline()) {
        pr_info("KASLR disabled on command line\n");
        return;
    }

    // KASLR 偏移量 mod MIN_KIMG_ALIGN 来自物理放置位置，
    // 若偏移 < MIN_KIMG_ALIGN，说明固件没有提供随机种子
    if (kaslr_offset() < MIN_KIMG_ALIGN) {
        pr_warn("KASLR disabled due to lack of seed\n");
        return;
    }

    pr_info("KASLR enabled\n");
    __kaslr_is_enabled = true;
}
```

### 10.2 MIN_KIMG_ALIGN

**arch/arm64/include/asm/boot.h：**

```c
// ARM64 要求内核镜像放置在 2MB 对齐的基地址
#define MIN_KIMG_ALIGN    SZ_2M    // 2MB = 0x200000
```

这是因为默认的 PMD（Page Middle Directory）块大小正好是 2MB，对齐到此边界可以使用块映射。

### 10.3 kaslr_offset 计算

**arch/arm64/include/asm/memory.h，第 249-252 行：**

```c
static inline unsigned long kaslr_offset(void)
{
    // _text 的虚拟地址减去编译时的虚拟基地址
    return (u64)&_text - KIMAGE_VADDR;
}
```

### 10.4 物理地址随机化（早期引导）

**arch/arm64/kernel/pi/map_kernel.c，第 245 行：**

```c
u64 pa_base = (u64)&_text;
u64 kaslr_offset = pa_base % MIN_KIMG_ALIGN;  // 物理地址内部偏移
```

KASLR 种子来自固件（DTB 的 /chosen/kaslr-seed 节点），与物理放置偏移合并（第 281 行）：

```c
kaslr_offset |= kaslr_seed & ~(MIN_KIMG_ALIGN - 1);
```

最终虚拟基地址（第 287-288 行）：

```c
va_base = KIMAGE_VADDR + kaslr_offset;
map_kernel(kaslr_offset, va_base - pa_base, root_level);
```

### 10.5 arm64_memblock_init 与线性映射

**arch/arm64/mm/init.c，第 193-235 行** 展示了物理内存的线性映射初始化：

```c
void __init arm64_memblock_init(void)
{
    s64 linear_region_size = PAGE_END - _PAGE_OFFSET(vabits_actual);

    // 移除超出物理地址范围的内存
    memblock_remove(1ULL << PHYS_MASK_SHIFT, ULLONG_MAX);

    // 选择物理内存基地址（ARM64_MEMSTART_ALIGN 对齐）
    memstart_addr = round_down(memblock_start_of_DRAM(),
                               ARM64_MEMSTART_ALIGN);

    // 移除无法被线性映射覆盖的物理内存
    memblock_remove(max_t(u64, memstart_addr + linear_region_size,
                    __pa_symbol(_end)), ULLONG_MAX);
    ...
}
```

kimage_voffset（mmu.c 第 54 行，__ro_after_init）记录内核虚拟地址与物理地址之间的偏移，KASLR 激活时此值是随机的：

```c
// mmu.c:54
u64 kimage_voffset __ro_after_init;
EXPORT_SYMBOL(kimage_voffset);
```

---

## 11. BTI 与 PAC：分支目标标识与指针认证

### 11.1 BTI（Branch Target Identification）

BTI 是 ARMv8.5 引入的 CFI（Control Flow Integrity）硬件机制，防止 JOP（Jump-Oriented Programming）攻击。

**工作原理：**
- 标记合法的跳转目标指令（BTI c / BTI j / BTI jc）
- CPU 在执行间接跳转（BR/BLR）时检查目标地址是否是合法 BTI 指令
- 违规触发 Branch Target Exception

**PTE_GP 位：**
pgtable-hwdef.h 第 172 行：

```c
#define PTE_GP    (_AT(pteval_t, 1) << 50)    // BTI guarded page
```

受 BTI 保护的页面设置此位，所有对该页的间接跳转都必须目标合法 BTI 指令。

**PSTATE.BTYPE：**
process.c 第 151-157 行展示了 BTYPE 的调试字符串：

```c
static const char *const btypes[] = {
    bstr(NONE, "--"),
    bstr(  JC, "jc"),
    bstr(   C, "-c"),
    bstr(  J , "j-")
};
```

### 11.2 PAC（Pointer Authentication Code）

PAC 是 ARMv8.3 引入的特性，使用密码学方法对指针添加认证码，防止指针伪造攻击（如 ROP）。

**密钥体系：**

**arch/arm64/include/asm/pointer_auth.h，第 28-41 行：**

```c
struct ptrauth_key {
    unsigned long lo, hi;   // 128 位密钥（分为两个 64 位寄存器）
};

struct ptrauth_keys_user {
    struct ptrauth_key apia;  // 指令指针密钥 A（返回地址）
    struct ptrauth_key apib;  // 指令指针密钥 B（备用）
    struct ptrauth_key apda;  // 数据指针密钥 A
    struct ptrauth_key apdb;  // 数据指针密钥 B
    struct ptrauth_key apga;  // 通用密钥（PAC 计算用）
};
```

内核 PAC 只使用一个密钥（ptrauth_keys_kernel.apia），用于保护内核返回地址。

**上下文切换中的密钥切换：**

pointer_auth.h 第 63-70 行（ptrauth_keys_switch_kernel）：

```c
static __always_inline void ptrauth_keys_switch_kernel(struct ptrauth_keys_kernel *keys)
{
    if (!system_supports_address_auth())
        return;

    __ptrauth_key_install_nosync(APIA, keys->apia);  // 写入 APIAKEYLO_EL1/HI
    isb();  // 确保密钥安装完成
}
```

entry.S 第 845 行：

```asm
ptrauth_keys_install_kernel x1, x8, x9, x10  // 在 cpu_switch_to 中安装内核 PAC 密钥
```

**PAC 掩码：**

pointer_auth.h 第 17-18 行：

```c
// PAC 码嵌入在指针的高位（vabits_actual 以上的位）
#define ptrauth_user_pac_mask()    GENMASK_ULL(54, vabits_actual)
#define ptrauth_kernel_pac_mask()  GENMASK_ULL(63, vabits_actual)
```

用户 PAC 使用位 [54:vabits_actual]，内核 PAC 使用位 [63:vabits_actual]。

### 11.3 PAC 在异常处理中的集成

entry.S 第 237-257 行（从 EL0 进入内核时）：

```asm
#ifdef CONFIG_ARM64_PTR_AUTH
alternative_if ARM64_HAS_ADDRESS_AUTH
    // 若用户任务禁用了 IA，为内核启用 IA（用于内核 PAC）
    tbz    x0, SCTLR_ELx_ENIA_SHIFT, 1f
    __ptrauth_keys_install_kernel_nosync tsk, x20, x22, x23
    b      2f
1:
    mrs    x0, sctlr_el1
    orr    x0, x0, SCTLR_ELx_ENIA    // 强制启用内核 IA
    msr    sctlr_el1, x0
2:
alternative_else_nop_endif
#endif
```

---

## 12. MTE：内存标记扩展

### 12.1 MTE 基本概念

MTE（Memory Tagging Extension）是 ARMv8.5 引入的硬件特性，为内存安全检测提供支持：

- 每个 16 字节内存块有一个 4 位标签（存储在物理内存旁的 Tag RAM 中）
- 指针的高 4 位（bits [59:56]）嵌入分配标签
- 内存访问时硬件自动比较指针标签和内存标签，不匹配则触发异常

MTE 检查模式：
- **同步模式（TCF_SYNC）**：立即触发同步异常（精确定位）
- **异步模式（TCF_ASYNC）**：写入 TFSR_EL1 后异步报告（性能更好）
- **非对称模式（TCF_ASYMM）**：读同步，写异步

### 12.2 MTE 控制字段

**arch/arm64/include/asm/processor.h，第 19-26 行：**

```c
#define MTE_CTRL_GCR_USER_EXCL_SHIFT  0      // 用户排除标签掩码
#define MTE_CTRL_GCR_USER_EXCL_MASK   0xffff
#define MTE_CTRL_TCF_SYNC     (1UL << 16)    // 同步检查模式
#define MTE_CTRL_TCF_ASYNC    (1UL << 17)    // 异步检查模式
#define MTE_CTRL_TCF_ASYMM    (1UL << 18)    // 非对称模式
#define MTE_CTRL_STORE_ONLY   (1UL << 19)    // 仅检查存储操作
```

### 12.3 MTE 异步故障检测

entry.S 第 131-151 行（check_mte_async_tcf 宏）：

```asm
.macro check_mte_async_tcf, tmp, ti_flags, thread_sctlr
#ifdef CONFIG_ARM64_MTE
    // 仅在 ASYNC(2) 或 ASYM(3) 模式下检查
    tbz    \thread_sctlr, #(SCTLR_EL1_TCF0_SHIFT + 1), 1f
    mrs_s  \tmp, SYS_TFSRE0_EL1         // 读取标签故障状态寄存器
    tbz    \tmp, #SYS_TFSR_EL1_TF0_SHIFT, 1f
    // 用户空间 TTBR0 发生异步 TCF，设置线程标志
    mov    \tmp, #_TIF_MTE_ASYNC_FAULT
    add    \ti_flags, tsk, #TSK_TI_FLAGS
    stset  \tmp, [\ti_flags]             // 原子设置标志位（LSE 指令）
1:
#endif
```

### 12.4 MTE 标签内存初始化

**arch/arm64/kernel/mte.c，第 38-69 行**（mte_sync_tags）在页面首次用于 MTE 时初始化标签存储：

```c
void mte_sync_tags(pte_t pte, unsigned int nr_pages)
{
    struct page *page = pte_page(pte);

    for (i = 0; i < nr_pages; i++, page++) {
        if (try_page_mte_tagging(page)) {
            mte_clear_page_tags(page_address(page)); // 清零 Tag RAM
            set_page_mte_tagged(page);
        }
    }
    smp_wmb();  // 确保 tags 在 PTE 设置之前可见
}
```

### 12.5 KASAN-HW 与 MTE

当启用 CONFIG_KASAN_HW_TAGS 时，MTE 被用于实现内核地址消毒器（KASan），内核 GCR_EL1（标签控制寄存器）通过 entry.S 中的 mte_set_kernel_gcr 宏在每次异常进入内核时更新，从而实现内核堆内存的标签检测。

---

## 13. SVE / SME：向量扩展支持

### 13.1 SVE（Scalable Vector Extension）

SVE 是 ARMv8.2 引入的可扩展向量扩展，与固定宽度 SIMD 不同，SVE 的向量长度在实现时确定（128 到 2048 位，以 128 位为步长），由 ZCR_EL1.LEN 控制。

**thread_struct 中的 SVE 字段（processor.h，第 167-170 行）：**

```c
enum fp_type    fp_type;            // FP_STATE_FPSIMD 或 FP_STATE_SVE
void            *sve_state;         // SVE 寄存器状态缓冲区（动态分配）
unsigned int    vl[ARM64_VEC_MAX];  // 当前向量长度
unsigned int    vl_onexec[ARM64_VEC_MAX]; // exec 后的向量长度
```

**向量长度查询（processor.h，第 204-226 行）：**

```c
static inline unsigned int thread_get_cur_vl(struct thread_struct *thread)
{
    // SME 流式模式下使用 SME 向量长度
    if (system_supports_sme() && (thread->svcr & SVCR_SM_MASK))
        return thread_get_sme_vl(thread);
    else
        return thread_get_sve_vl(thread);
}
```

### 13.2 懒惰 SVE 状态保存

fpsimd.c 第 55-100 行详细解释了懒惰 FP/SVE 状态管理策略：

- 不在上下文切换时立即保存 FP 状态，而是通过 TIF_FOREIGN_FPSTATE 标志延迟到用户空间恢复时检查
- 若 fpsimd_last_state（per-CPU 变量）仍指向当前任务，则跳过重新加载
- 这大幅减少了无 FP 使用的进程切换开销

### 13.3 SME（Scalable Matrix Extension）

SME 是 ARMv9.0 引入的矩阵运算扩展，在 SVE 基础上增加：
- **ZA 寄存器**：二维矩阵存储，尺寸为 SVL x SVL 位
- **ZT0 寄存器**：查找表寄存器（ARMv9.2）
- **流式 SVE 模式**：独立于普通 SVE 的向量长度

fpsimd.h 第 69-70 行定义了最大向量长度：

```c
#define ARCH_SVE_VQ_MAX  ((ZCR_ELx_LEN_MASK >> ZCR_ELx_LEN_SHIFT) + 1)
#define SME_VQ_MAX       ((SMCR_ELx_LEN_MASK >> SMCR_ELx_LEN_SHIFT) + 1)
```

**SME 状态字段（processor.h，第 169-170 行）：**

```c
void           *sme_state;                  // ZA 和 ZT 寄存器状态
unsigned int   vl[ARM64_VEC_MAX];           // [0]=SVE VL, [1]=SME VL
```

**svcr（Streaming Vector Control Register，processor.h 第 192 行）：**

```c
u64     svcr;    // 快照 SVCR 寄存器（SM 流式模式、ZA 使能位）
```

SVCR_SM_MASK 表示流式模式激活，SVCR_ZA_MASK 表示 ZA 数组激活。

### 13.4 Fork 时的 SVE/SME 处理

process.c 第 363-376 行（arch_dup_task_struct）展示了 fork 时对向量状态的处理：

```c
// 子进程以 FPSIMD 模式开始（非 SVE），丢弃父进程的 SVE 状态引用
dst->thread.fp_type = FP_STATE_FPSIMD;
dst->thread.sve_state = NULL;
clear_tsk_thread_flag(dst, TIF_SVE);
task_smstop_sm(dst);     // 停止流式 SVE 模式

// SME ZA 状态：线程不继承（共享地址空间），进程可继承
dst->thread.sme_state = NULL;
clear_tsk_thread_flag(dst, TIF_SME);
dst->thread.svcr &= ~SVCR_ZA_MASK;
```

---

## 14. 内核虚拟地址空间布局

基于 arch/arm64/include/asm/memory.h 的定义，典型 48 位 VA 内核空间布局：

```
0xFFFF_FFFF_FFFF_FFFF  -+
                         | Fixmap 区域（固定虚拟映射）
0xFFFF_FFFF_FF80_0000  -+  FIXADDR_TOP = -8MB
                         |
0xFFFF_FFFF_FF08_0000  -+  PCI IO 区域（16MB）
                         |
0xFFFF_FFFF_FE08_0000  -+  PCI_IO_START = VMEMMAP_END + 8MB
                         |
0xFFFF_FFFF_C000_0000  -+  VMEMMAP_END = -1GB
                         |
                         | VMEMMAP 区域（struct page 数组）
                         |
0xFFFF_FFFF_Axxx_xxxx  -+  VMEMMAP_START
                         |
0xFFFF_C000_xxxx_xxxx  -+
                         | VMALLOC 区域（动态虚拟内存）
                         |
0xFFFF_8002_0000_0000  -+  VMALLOC_START = MODULES_END
                         |
0xFFFF_8000_0000_0000  -+  MODULES_END
                         |
                         | 内核模块区域（2GB）
                         |
0xFFFF_7FFF_8000_0000  -+  MODULES_VADDR = _PAGE_END(VA_BITS_MIN)
                         |
                         | ...
                         |
0xFFFF_0000_0000_0000  -+  PAGE_OFFSET（线性映射起点）
                         |
                         | 线性映射区域（直接物理内存映射）
                         | 内核代码/数据（KASLR 随机化后）
```

关键定义（memory.h 第 46-54 行）：

```c
#define KIMAGE_VADDR    (MODULES_END)           // 内核镜像虚拟起点
#define MODULES_END     (MODULES_VADDR + MODULES_VSIZE)
#define MODULES_VADDR   (_PAGE_END(VA_BITS_MIN))
#define MODULES_VSIZE   (SZ_2G)                 // 模块区域 2GB
#define VMEMMAP_END     (-UL(SZ_1G))            // vmemmap 结束 = -1GB
#define PCI_IO_START    (VMEMMAP_END + SZ_8M)
#define FIXADDR_TOP     (-UL(SZ_8M))            // fixmap 顶端
```

---

## 15. ARM64 启动流程：head.S 汇编深度分析

### 15.1 内核镜像头部格式

ARM64 内核镜像以一个符合 PE/COFF 格式的头部开始，同时也符合 ARM64 Linux 引导协议。该头部定义在 **arch/arm64/kernel/head.S，第 57-71 行**：

```asm
    __HEAD
    // PE/COFF EFI 签名 NOP（也是 ARM64 NOP，让 CPU 顺序执行到下一条 b 指令）
    efi_signature_nop
    b   primary_entry           // 跳转到内核入口

    .quad   0                   // Image 加载偏移（小端）
    le64sym _kernel_size_le     // 内核镜像大小
    le64sym _kernel_flags_le    // 信息标志
    .quad   0                   // 保留
    .quad   0                   // 保留
    .quad   0                   // 保留
    .ascii  ARM64_IMAGE_MAGIC   // 魔数："ARM\x64"
    .long   .Lpe_header_offset  // PE 头偏移
```

头部字段含义：

```
ARM64 Image Header（64 字节）
+--------------------------------------------------------------------+
| 偏移 0x00 | code0/code1  | 两条 32 位指令（NOP + B primary_entry） |
| 偏移 0x08 | text_offset  | 加载偏移（字节），通常 0x80000          |
| 偏移 0x10 | image_size   | 有效镜像大小                            |
| 偏移 0x18 | flags        | 内核特性标志（小端/大端/物理地址偏移）  |
| 偏移 0x20 | res2~res4    | 保留为 0                               |
| 偏移 0x38 | magic        | "ARM\x64"（0x644d5241）               |
| 偏移 0x3C | res5         | PE 格式偏移（EFI）                     |
+--------------------------------------------------------------------+
```

### 15.2 primary_entry：引导第一步

**arch/arm64/kernel/head.S，第 85-131 行：**

```asm
SYM_CODE_START(primary_entry)
    // 第一步：检测并记录 MMU 当前状态（入口时 MMU 可能已经开启）
    bl  record_mmu_state        // 结果保存在 x19：0=MMU关，非0=MMU开

    // 第二步：保存引导参数（x0=FDT地址，x1-x3 由 bootloader 传递）
    bl  preserve_boot_args      // 保存到 boot_args[]，FDT 地址存入 x21

    // 第三步：建立恒等映射（identity map），用于 MMU 开启前后的过渡
    adrp    x1, early_init_stack
    mov     sp, x1              // 切换到早期启动栈
    mov     x29, xzr            // 清空帧指针（帧链终结）
    adrp    x0, __pi_init_idmap_pg_dir
    mov     x1, xzr
    bl      __pi_create_init_idmap  // 创建 .idmap.text 的恒等映射

    // 第四步：Cache 一致性（根据 x19 决定是 clean 还是 invalidate）
    cbnz    x19, 0f             // MMU 已开，走 clean 路径
    dmb     sy
    mov     x1, x0
    adrp    x0, __pi_init_idmap_pg_dir
    adr_l   x2, dcache_inval_poc
    blr     x2                  // 无效化 idmap 的 cache 行
    b       1f
0:  // MMU 已开时的路径：clean idmap 区域到 PoC
    adrp    x0, __idmap_text_start
    adr_l   x1, __idmap_text_end
    adr_l   x2, dcache_clean_poc
    blr     x2

1:  mov     x0, x19
    bl      init_kernel_el      // 初始化 CPU 至最高可用 EL，返回 boot mode
    mov     x20, x0             // 保存 boot mode（EL1 或 EL2）

    // 第五步：CPU 特性初始化，准备开启 MMU（设置 MAIR/TCR）
    bl      __cpu_setup         // 见 proc.S，返回时 x0=SCTLR_EL1 初始值
    b       __primary_switch    // 跳转到开启 MMU 的代码
SYM_CODE_END(primary_entry)
```

### 15.3 record_mmu_state：检测 MMU 状态

**arch/arm64/kernel/head.S，第 134-165 行：**

```asm
SYM_CODE_START_LOCAL(record_mmu_state)
    // 读取当前 EL 并据此读对应的 SCTLR
    mrs     x19, CurrentEL
    cmp     x19, #CurrentEL_EL2
    mrs     x19, sctlr_el1      // 默认读 EL1 的 SCTLR
    b.ne    0f
    mrs     x19, sctlr_el2      // 若在 EL2，读 EL2 的 SCTLR

0:  // 检测字节序：若字节序不符则需先切换
    CPU_LE( tbnz x19, #SCTLR_ELx_EE_SHIFT, 1f )
    CPU_BE( tbz  x19, #SCTLR_ELx_EE_SHIFT, 1f )
    tst     x19, #SCTLR_ELx_C    // C 位（D-cache）== 0？
    and     x19, x19, #SCTLR_ELx_M  // 保留 M 位（MMU 使能）
    csel    x19, xzr, x19, eq    // 若 D-cache 关闭，清零（视为 MMU 关闭）
    ret

1:  // 需要切换字节序
    eor     x19, x19, #SCTLR_ELx_EE
    bic     x19, x19, #SCTLR_ELx_M  // 关闭 MMU
    ...
    mov     x19, xzr            // 返回 0 表示"MMU 已关闭"
    ret
SYM_CODE_END(record_mmu_state)
```

### 15.4 init_kernel_el：EL 级别初始化

**arch/arm64/kernel/head.S，第 71-132 行**（位于 .idmap.text 段）：

```asm
SYM_FUNC_START(init_kernel_el)
    mrs     x1, CurrentEL
    cmp     x1, #CurrentEL_EL2
    b.eq    init_el2            // 在 EL2，走 EL2 初始化路径

SYM_INNER_LABEL(init_el1, SYM_L_LOCAL)
    // 直接在 EL1 引导（不常见，某些安全启动场景）
    mov_q   x0, INIT_SCTLR_EL1_MMU_OFF  // 设置初始 SCTLR（关闭 MMU）
    pre_disable_mmu_workaround
    msr     sctlr_el1, x0
    isb
    mov_q   x0, INIT_PSTATE_EL1    // 初始化 PSTATE
    msr     spsr_el1, x0
    msr     elr_el1, lr             // 设置返回地址
    mov     w0, #BOOT_CPU_MODE_EL1
    eret                            // ERET 到 EL1，返回给调用者

SYM_INNER_LABEL(init_el2, SYM_L_LOCAL)
    msr     elr_el2, lr             // 保存返回地址（ERET 后回到调用处）
    // 设置 HCR_EL2（Hypervisor 配置寄存器）
    init_el2_hcr    HCR_HOST_NVHE_FLAGS | HCR_ATA
    init_el2_state  // 初始化各 EL2 系统寄存器
    // 安装 Hypervisor stub（临时向量表）
    adr_l   x0, __hyp_stub_vectors
    msr     vbar_el2, x0
    isb
    // 检测是否支持 VHE（E2H 位）
    mrs     x0, hcr_el2
    and     x0, x0, #HCR_E2H
    cbz     x0, 2f
    // VHE 路径：通过 SCTLR_EL12 设置（别名 EL1 寄存器）
    msr_s   SYS_SCTLR_EL12, x1
    mov     x2, #BOOT_CPU_FLAG_E2H
    b       3f
2:  // 非 VHE 路径
    msr     sctlr_el1, x1
    mov     x2, xzr
3:  mov     x0, #INIT_PSTATE_EL1
    msr     spsr_el2, x0
    mov     w0, #BOOT_CPU_MODE_EL2
    orr     x0, x0, x2          // 高 32 位携带上下文标志
    eret                        // 降级到 EL1
SYM_FUNC_END(init_kernel_el)
```

### 15.5 __primary_switch：开启 MMU

**arch/arm64/kernel/head.S，第 221-260 行（间接，通过 pi/map_kernel.c）：**

开启 MMU 的关键步骤：

```
primary_entry
    |
    +-> __cpu_setup()           // 写 MAIR_EL1, TCR_EL1，返回 SCTLR_EL1
    |
    +-> __primary_switch()
            |
            +-> __enable_mmu()  // 写 TTBR0/TTBR1，写 SCTLR_EL1（M 位）
            |       |
            |       | dsb ish  // 等待页表更新完成
            |       | isb      // 清流水线
            |       | msr sctlr_el1, x0  // MMU 开启！
            |       | isb
            |
            +-> __primary_switched()  // 运行在虚拟地址空间中
```

### 15.6 __primary_switched：MMU 开启后的初始化

**arch/arm64/kernel/head.S，第 21-49 行（基于 sed -n '200,523p' 的输出，第 21 行）：**

```asm
SYM_FUNC_START_LOCAL(__primary_switched)
    // 初始化 init_task 的 CPU 上下文
    adr_l   x4, init_task
    init_cpu_task x4, x5, x6   // 设置 sp_el0=init_task, 内核栈, SCS

    // 安装正式异常向量表
    adr_l   x8, vectors         // vectors 定义在 entry.S
    msr     vbar_el1, x8
    isb

    // 保存 FDT 指针
    str_l   x21, __fdt_pointer, x5

    // 计算并保存 kimage_voffset（虚拟地址与物理地址之差）
    adrp    x4, _text           // _text 的虚拟地址
    sub     x4, x4, x0          // x0 = __pa(KERNEL_START)
    str_l   x4, kimage_voffset, x5

    // 保存 CPU boot mode（EL1/EL2）
    mov     x0, x20
    bl      set_cpu_boot_mode_flag

    // 可选：KASAN 早期初始化
#if defined(CONFIG_KASAN_GENERIC) || defined(CONFIG_KASAN_SW_TAGS)
    bl      kasan_early_init
#endif

    // 尝试使能 VHE（若硬件支持且运行在 EL2）
    mov     x0, x20
    bl      finalise_el2

    // 跳转到 C 代码入口
    bl      start_kernel        // 永不返回
    ASM_BUG()
SYM_FUNC_END(__primary_switched)
```

### 15.7 secondary_holding_pen：辅助 CPU 等待

**arch/arm64/kernel/head.S，第 138-150 行：**

```asm
SYM_FUNC_START(secondary_holding_pen)
    mov     x0, xzr
    bl      init_kernel_el          // 初始化 EL
    // 读取当前 CPU 的 MPIDR
    mrs     x2, mpidr_el1
    mov_q   x1, MPIDR_HWID_BITMASK
    and     x2, x2, x1              // 提取硬件 CPU ID
    adr_l   x3, secondary_holding_pen_release

pen:
    ldr     x4, [x3]                // 读取释放地址
    cmp     x4, x2                  // 是否是我的 MPIDR？
    b.eq    secondary_startup       // 是则开始引导
    wfe                             // 否则等待事件（WFE 降低功耗）
    b       pen
SYM_FUNC_END(secondary_holding_pen)
```

### 15.8 启动流程全图

```
Bootloader / UEFI
      |
      | x0 = FDT 物理地址
      | CPU 在 EL2（或 EL1）
      v
primary_entry                         [head.S:85]
      |
      +-- record_mmu_state             [head.S:134]  检测 MMU/Cache 状态
      +-- preserve_boot_args           [head.S:170]  保存 x0-x3 到 boot_args
      +-- __pi_create_init_idmap               建立恒等映射
      +-- init_kernel_el               [head.S:71]   EL2->EL1 降级（如需要）
      +-- __cpu_setup                  [proc.S:483]  设置 MAIR/TCR/SCTLR
      |
      v
__primary_switch                                      开启 MMU
      |
      +-- __enable_mmu               写 TTBR0/TTBR1 + 置位 SCTLR.M
      |
      v（现在在虚拟地址空间运行）
__primary_switched                   [head.S:21]
      |
      +-- 安装 vectors (vbar_el1)
      +-- 保存 FDT 指针
      +-- 计算 kimage_voffset
      +-- kasan_early_init（可选）
      +-- finalise_el2（可选 VHE）
      |
      v
start_kernel()                                        进入 C 代码
      |
      +-- setup_arch()
      |     +-- arm64_memblock_init()
      |     +-- paging_init()
      +-- rest_init()
            +-- kernel_thread(init)
            +-- cpu_idle()
```

---

## 16. MMU 初始化：__cpu_setup 与 proc.S

### 16.1 __cpu_setup 完整流程

**arch/arm64/mm/proc.S，第 483-570 行** 是 MMU 开启前最关键的初始化函数：

```asm
SYM_FUNC_START(__cpu_setup)
    // 第一步：无效化本地 TLB
    tlbi    vmalle1         // 无效化 EL1&0 的所有 TLB 条目
    dsb     nsh             // 等待 TLB 无效化完成（Non-Shareable 域）

    // 第二步：复位调试/性能监控寄存器
    msr     cpacr_el1, xzr        // 复位协处理器访问控制
    mov     x1, MDSCR_EL1_TDCC   // 禁止从 EL0 访问调试通信通道
    msr     mdscr_el1, x1
    reset_pmuserenr_el0 x1        // 禁止用户空间访问 PMU
    reset_amuserenr_el0 x1        // 禁止用户空间访问 AMU

    // 第三步：设置 MAIR_EL1（内存属性寄存器）
    mov_q   mair, MAIR_EL1_SET
    // MAIR_EL1_SET 定义在 proc.S:74，包含：
    // Attr0 = 0xFF = Normal WB-WA (内核内存)
    // Attr1 = 0x04 = Device-nGnRE (MMIO)
    // Attr2 = 0x0C = Normal Non-Cacheable
    // Attr3 = 0xFF = Normal WB-WA Tagged (MTE 用)

    // 第四步：构建 TCR_EL1
    mov_q   tcr, TCR_T0SZ(IDMAP_VA_BITS) | TCR_T1SZ(VA_BITS_MIN) | \
                 TCR_CACHE_FLAGS | TCR_SHARED | TCR_TG_FLAGS |      \
                 TCR_KASLR_FLAGS | TCR_EL1_AS | TCR_EL1_TBI0 |     \
                 TCR_EL1_A1 | TCR_KASAN_SW_FLAGS | TCR_MTE_FLAGS
    // TCR_KASLR_FLAGS = TCR_EL1_NFD1（非故障转换禁止，KASLR 需要）

    // 第五步：动态调整 52 位 VA（LPA2）
#ifdef CONFIG_ARM64_VA_BITS_52
alternative_if ARM64_HAS_VA52
    tcr_set_t1sz    tcr, x9     // 调整 T1SZ 为 12（64-52=12）
#ifdef CONFIG_ARM64_LPA2
    orr     tcr, tcr, #TCR_EL1_DS  // 启用 52 位 PA（DS 位）
#endif
alternative_else_nop_endif
#endif

    // 第六步：根据硬件能力设置物理地址大小（IPS 字段）
    tcr_compute_pa_size tcr, #TCR_EL1_IPS_SHIFT, x5, x6
    // tcr_compute_pa_size 宏读 ID_AA64MMFR0_EL1.PARange 字段

    // 第七步：硬件访问标志更新（HA）
#ifdef CONFIG_ARM64_HW_AFDBM
    mrs     x9, ID_AA64MMFR1_EL1
    ubfx    x9, x9, ID_AA64MMFR1_EL1_HAFDBS_SHIFT, #4
    cbz     x9, 1f
    orr     tcr, tcr, #TCR_EL1_HA   // 硬件自动更新 AF 位
1:
#endif

    // 第八步：写入寄存器
    msr     mair_el1, mair
    msr     tcr_el1, tcr

    // 第九步：准备 SCTLR_EL1（开启 MMU 后的初始值）
    mov_q   x0, INIT_SCTLR_EL1_MMU_ON
    ret     // 返回值 x0 = SCTLR_EL1 初始值
SYM_FUNC_END(__cpu_setup)
```

### 16.2 MAIR_EL1 内存属性索引表

**arch/arm64/mm/proc.S，第 74-92 行：**

```asm
#define MAIR_EL1_SET                                                \
    (MAIR_ATTRIDX(MAIR_ATTR_DEVICE_nGnRnE, MT_DEVICE_nGnRnE) |   \
     MAIR_ATTRIDX(MAIR_ATTR_DEVICE_nGnRE,  MT_DEVICE_nGnRE)  |   \
     MAIR_ATTRIDX(MAIR_ATTR_DEVICE_GRE,    MT_DEVICE_GRE)    |   \
     MAIR_ATTRIDX(MAIR_ATTR_NORMAL_NC,     MT_NORMAL_NC)     |   \
     MAIR_ATTRIDX(MAIR_ATTR_NORMAL,        MT_NORMAL)        |   \
     MAIR_ATTRIDX(MAIR_ATTR_NORMAL_WT,     MT_NORMAL_WT)     |   \
     MAIR_ATTRIDX(MAIR_ATTR_NORMAL,        MT_NORMAL_TAGGED))
```

内存类型索引（MT_*）对应 PTE 的 ATTRINDX[2:0] 字段：

```
MT_DEVICE_nGnRnE  = 0  // 严格设备内存（无聚合/重排/早期写确认）
MT_DEVICE_nGnRE   = 1  // 设备内存（允许早期写确认）
MT_DEVICE_GRE     = 2  // 可聚合设备内存
MT_NORMAL_NC      = 3  // 普通内存，无缓存
MT_NORMAL         = 4  // 普通内存，回写（内核代码/数据）
MT_NORMAL_WT      = 5  // 普通内存，直写
MT_NORMAL_TAGGED  = 6  // 普通内存，回写，MTE 标签使能
```

### 16.3 页表格式：块描述符与页描述符

ARM64 页表描述符的低 2 位决定描述符类型：

```
位[1:0] = 00  --> 无效描述符
位[1:0] = 01  --> 块描述符（Level 1/2 中途）
位[1:0] = 11  --> 表描述符（Level 0/1/2）/ 页描述符（Level 3）
```

Level 3 页描述符结构（4K 页，48 位 PA）：

```
+-------+--------+---+---+---+---+---+---+---+----------+-------+
| 63:59 |  58:55 | 54| 53| 52| 51| 50| 11| 10|  47:12   |  9:2  |
| 保留   | PBHA  |UXN|PXN|Con|DBM| GP| AF| nG| OA[47:12]|ATTRINDX|
+-------+--------+---+---+---+---+---+---+---+----------+-------+
  [1:0] = 11 (页描述符)    [7:6] = AP[2:1]   [9:8] = SH[1:0]
```

### 16.4 TCR_EL1 完整字段说明

```
TCR_EL1 位域（64 位）：
[5:0]   T0SZ   = 64 - VA_BITS（TTBR0 地址范围）
[7]     EPD0   = 0（TTBR0 翻译未禁用）
[9:8]   IRGN0  = 11（内部回写回分配缓存）
[11:10] ORGN0  = 11（外部回写回分配缓存）
[13:12] SH0    = 11（内部共享）
[15:14] TG0    = 00（4K 页粒度）
[21:16] T1SZ   = 64 - VA_BITS（TTBR1 地址范围）
[22]    A1     = 1（TTBR1 的 ASID 字段有效）
[23]    EPD1   = 0（TTBR1 翻译未禁用）
[25:24] IRGN1  = 11
[27:26] ORGN1  = 11
[29:28] SH1    = 11
[31:30] TG1    = 10（4K 页粒度）
[34:32] IPS    = 101（48 位 PA，由 tcr_compute_pa_size 设置）
[36]    AS     = 1（16 位 ASID，最大 65536 个进程不刷 TLB）
[37]    TBI0   = 0（TTBR0 不忽略顶字节）
[38]    TBI1   = 0（TTBR1 不忽略顶字节）
[39]    HA     = 1（硬件访问标志更新）
[40]    HD     = 0（硬件脏标志，由 capabilities 后续启用）
[52]    NFD1   = 1（KASLR：TTBR1 非故障翻译禁止）
```

---

## 17. 系统调用入口：el0_svc 与 syscall 分发

### 17.1 系统调用的触发机制

用户程序通过 `SVC #0` 指令发起系统调用。该指令触发同步异常，CPU 跳转到 VBAR_EL1 + 0x400（EL0/64 同步异常向量槽）。

AArch64 系统调用约定（AAPCS64）：
- `x8`：系统调用号
- `x0`-`x7`：参数（最多 6 个，x0-x5）
- `x0`：返回值

### 17.2 el0t_64_sync_handler：同步异常分发

**arch/arm64/kernel/entry.S，第 720-760 行（el0 同步异常处理）：**

```asm
SYM_CODE_START_LOCAL(el0t_64_sync_handler)
    // kernel_entry 已保存用户寄存器到 pt_regs
    // ESR_EL1 中包含异常类型（EC 字段）
    mrs     x25, esr_el1
    lsr     x24, x25, #ESR_ELx_EC_SHIFT    // 提取 EC 字段（bits[31:26]）
    cmp     x24, #ESR_ELx_EC_SVC64          // 是否是 SVC（系统调用）？
    b.eq    el0_svc                         // 是，跳到系统调用入口
    cmp     x24, #ESR_ELx_EC_DABT_LOW       // 数据中止？
    b.eq    el0_da
    cmp     x24, #ESR_ELx_EC_IABT_LOW       // 指令中止？
    b.eq    el0_ia
    cmp     x24, #ESR_ELx_EC_FP_ASIMD       // FPSIMD 访问异常？
    b.eq    el0_fpsimd_acc
    cmp     x24, #ESR_ELx_EC_SVE            // SVE 访问异常？
    b.eq    el0_sve_acc
    // ... 其他异常类型
SYM_CODE_END(el0t_64_sync_handler)
```

### 17.3 el0_svc 汇编入口

**arch/arm64/kernel/entry.S，第 306 行（注释）及系统调用处理宏：**

```asm
    .macro  el0_svc_common, tsk, regs, nr, sc_nr, scno, stbl, x
    // 从 x8 寄存器读取系统调用号
    uxtw    \scno, w\nr
    // ... 准备参数，调用 C 函数
    bl      do_el0_svc
    .endm
```

系统调用号通过 `pt_regs->regs[8]`（即 w8）传递，`do_el0_svc` 定义在 syscall.c。

### 17.4 do_el0_svc 与 el0_svc_common

**arch/arm64/kernel/syscall.c，第 73-132 行：**

```c
static void el0_svc_common(struct pt_regs *regs, int scno, int sc_nr,
                           const syscall_fn_t syscall_table[])
{
    unsigned long flags = read_thread_flags();

    // 保存原始 x0（syscall 重启时需要）
    regs->orig_x0 = regs->regs[0];
    regs->syscallno = scno;

    // 优先处理 MTE 异步标签错误
    if (unlikely(flags & _TIF_MTE_ASYNC_FAULT)) {
        syscall_set_return_value(current, regs, -ERESTARTNOINTR, 0);
        return;
    }

    // 处理 ptrace/seccomp 等系统调用跟踪
    if (has_syscall_work(flags)) {
        if (scno == NO_SYSCALL)
            syscall_set_return_value(current, regs, -ENOSYS, 0);
        scno = syscall_trace_enter(regs);
        if (scno == NO_SYSCALL)
            goto trace_exit;
    }

    // 实际分发系统调用
    invoke_syscall(regs, scno, sc_nr, syscall_table);

    // 处理退出时的跟踪
    if (!has_syscall_work(flags) && !IS_ENABLED(CONFIG_DEBUG_RSEQ)) {
        flags = read_thread_flags();
        if (!has_syscall_work(flags) && !(flags & _TIF_SINGLESTEP))
            return;
    }
trace_exit:
    syscall_trace_exit(regs);
}

void do_el0_svc(struct pt_regs *regs)
{
    // 64 位系统调用：syscall 号来自 x8，表使用 sys_call_table
    el0_svc_common(regs, regs->regs[8], __NR_syscalls, sys_call_table);
}

#ifdef CONFIG_COMPAT
void do_el0_svc_compat(struct pt_regs *regs)
{
    // 32 位兼容系统调用：syscall 号来自 x7（AArch32 r7），表使用 compat_sys_call_table
    el0_svc_common(regs, regs->regs[7], __NR_compat32_syscalls,
                   compat_sys_call_table);
}
#endif
```

### 17.5 invoke_syscall：实际分发

**arch/arm64/kernel/syscall.c，第 38-65 行：**

```c
static void invoke_syscall(struct pt_regs *regs, unsigned int scno,
                           unsigned int sc_nr,
                           const syscall_fn_t syscall_table[])
{
    long ret;

    // 为内核栈指针增加随机偏移（对抗栈地址信息泄露）
    add_random_kstack_offset();

    if (likely(scno < sc_nr)) {
        syscall_fn_t syscall_fn;
        // array_index_nospec：防止 Spectre-v1（边界检查旁路攻击）
        syscall_fn = syscall_table[array_index_nospec(scno, sc_nr)];
        ret = __invoke_syscall(regs, syscall_fn);
    } else {
        ret = do_ni_syscall(regs, scno);  // 未知系统调用
    }

    // 将返回值写回 pt_regs->regs[0]（返回给用户的 x0）
    syscall_set_return_value(current, regs, 0, ret);

    // 再次随机化内核栈偏移
    choose_random_kstack_offset(get_random_u16());
}
```

### 17.6 系统调用完整流程图

```
用户空间 SVC #0
      |
      | CPU 自动：
      | - 保存 PSTATE 到 SPSR_EL1
      | - 保存 PC 到 ELR_EL1
      | - 切换到 EL1，使用 SP_EL1
      | - 跳转到 VBAR_EL1 + 0x400
      v
kernel_ventry 0, t, 64, sync        [entry.S:94]
      |
      | sub sp, sp, #PT_REGS_SIZE   // 分配 pt_regs 空间
      v
el0t_64_sync_handler                [entry.S]
      |
      | kernel_entry 0, 64          // 保存 x0-x29, sp_el0, tpidr
      | mrs x25, esr_el1            // 读异常综合寄存器
      | EC == ESR_ELx_EC_SVC64(0x15)
      v
el0_svc                             [entry.S]
      |
      v
do_el0_svc()                        [syscall.c:149]
      |
      v
el0_svc_common()                    [syscall.c:73]
      |
      +-- syscall_trace_enter()     // ptrace/seccomp 检查
      |
      v
invoke_syscall()                    [syscall.c:38]
      |
      | scno < __NR_syscalls?
      +-- YES: sys_call_table[scno](regs)  // 实际系统调用处理函数
      +-- NO:  do_ni_syscall()             // 返回 -ENOSYS
      |
      v
syscall_set_return_value()          // 写 pt_regs->regs[0]
      |
      v
ret_to_user                         [entry.S]
      |
      | do_notify_resume()           // 处理信号、TIF 标志
      | kernel_exit 0                // 恢复用户寄存器
      | eret                         // 返回 EL0
      v
用户空间 SVC 返回（x0 = 返回值）
```

### 17.7 系统调用号表

ARM64 系统调用号定义在 `include/uapi/asm-generic/unistd.h`，常见号段：

| 调用号范围 | 说明 |
|-----------|------|
| 0 - 255 | 通用 POSIX 系统调用（read/write/open/...） |
| 256 - 435 | 扩展/新增系统调用（io_uring/pidfd/...） |
| 0 - 384 (compat) | AArch32 兼容系统调用（compat_sys_call_table） |

---

## 18. ARM64 CPU features 检测机制

### 18.1 特性检测的核心问题

ARM64 内核需要在异构 CPU 系统（大小核、不同 SoC）中安全运行，**arch/arm64/kernel/cpufeature.c** 开头注释（第 1-63 行）概括了这一核心挑战：

```
基本问题：硬件厂商开始把特性不同的 CPU 粘在一起构成 SoC，
甚至同一 SoC 的不同核心功能集也不同。内核通过以下机制解决：

1. 启动时快照引导 CPU 的特性寄存器
2. 辅助 CPU 上线时，将其特性与快照对比
3. 若不匹配，更新快照为"最低公倍数"（safe value）
4. 用 sanitised 值决定哪些 capabilities 可用
```

### 18.2 struct arm64_ftr_bits：特性字段描述符

**arch/arm64/include/asm/cpufeature.h，第 62-68 行：**

```c
struct arm64_ftr_bits {
    bool        sign;       // 字段值是有符号的？（FTR_SIGNED）
    bool        visible;    // 对用户空间可见？（FTR_VISIBLE）
    bool        strict;     // 严格匹配要求？（FTR_STRICT）
    enum ftr_type type;     // 安全值类型（LOWER_SAFE/HIGHER_SAFE/EXACT）
    u8          shift;      // 字段在寄存器中的位移
    u8          width;      // 字段宽度（位数）
    s64         safe_val;   // FTR_EXACT 时的预设安全值
};
```

三种安全值类型：
- **FTR_LOWER_SAFE**：较小值更安全，取所有 CPU 中的最小值（如向量长度）
- **FTR_HIGHER_SAFE**：较大值更安全，取最大值（如 PA 大小）
- **FTR_EXACT**：所有 CPU 必须相同，否则使用 safe_val（如 ID scheme）

### 18.3 struct arm64_ftr_reg：寄存器描述符

**arch/arm64/include/asm/cpufeature.h，第 99-108 行：**

```c
struct arm64_ftr_reg {
    const char              *name;          // 寄存器名称（如 "ID_AA64ISAR0_EL1"）
    u64                     strict_mask;    // 严格匹配位掩码
    u64                     user_mask;      // 用户可见位掩码
    u64                     sys_val;        // 系统安全值（所有 CPU 的最低公倍数）
    u64                     user_val;       // 用户空间看到的值
    struct arm64_ftr_override *override;    // 命令行覆盖值
    const struct arm64_ftr_bits *ftr_bits;  // 各字段描述符数组
};
```

### 18.4 arm64_ftr_regs[]：已知特性寄存器列表

**arch/arm64/kernel/cpufeature.c，第 792-862 行** 定义了内核关心的所有特性寄存器，部分重要寄存器：

```c
static const struct {
    u32                     sys_id;   // SYS_ID_AA64* 编码
    struct arm64_ftr_reg    *reg;
} arm64_ftr_regs[] = {
    { SYS_ID_AA64DFR0_EL1,  &arm64_ftr_reg_aa64dfr0 }, // Debug/PMU
    { SYS_ID_AA64ISAR0_EL1, &arm64_ftr_reg_aa64isar0 }, // ISA（原子操作等）
    { SYS_ID_AA64ISAR1_EL1, &arm64_ftr_reg_aa64isar1 }, // ISA（PAC、MTE等）
    { SYS_ID_AA64MMFR0_EL1, &arm64_ftr_reg_aa64mmfr0 }, // MMU 特性
    { SYS_ID_AA64MMFR1_EL1, &arm64_ftr_reg_aa64mmfr1 }, // MMU 扩展特性
    { SYS_ID_AA64PFR0_EL1,  &arm64_ftr_reg_aa64pfr0 },  // 处理器特性
    { SYS_ID_AA64PFR1_EL1,  &arm64_ftr_reg_aa64pfr1 },  // 处理器扩展特性
    { SYS_CTR_EL0,          &arm64_ftr_reg_ctrel0 },     // 缓存类型寄存器
    ...
};
```

### 18.5 capabilities 两阶段检测流程

**arch/arm64/kernel/cpufeature.c，第 3494-3952 行：**

```
阶段 1：setup_boot_cpu_capabilities()
  - 在 boot CPU 上运行
  - 检测 SCOPE_BOOT_CPU 类型的能力
  - 例如：KASLR、VHE、KPTI、PAN

阶段 2：setup_system_capabilities()
  - 所有 CPU 上线后运行
  - 检测 SCOPE_SYSTEM 类型的能力
  - 例如：LSE 原子指令、SVE、MTE、PAC

辅助 CPU 上线时：
  secondary_start_kernel()
    --> check_local_cpu_capabilities()
          --> verify_local_cpu_capabilities()
                --> 若 capability 不匹配 -> CPU 下线或 panic
```

### 18.6 重要 capabilities 列表

**arch/arm64/kernel/cpufeature.c，第 2530-3100 行（arm64_features[]）：**

| capability | 描述 | 依赖特性寄存器字段 |
|-----------|------|----------------|
| ARM64_HAS_PAN | 特权访问禁止（Privileged Access Never） | ID_AA64MMFR1_EL1.PAN |
| ARM64_HAS_LSE_ATOMICS | 大系统扩展原子指令 | ID_AA64ISAR0_EL1.Atomic |
| ARM64_HAS_VIRT_HOST_EXTN | VHE（虚拟化主机扩展） | 运行在 EL2 |
| ARM64_SVE | 可扩展向量扩展 | ID_AA64PFR0_EL1.SVE |
| ARM64_UNMAP_KERNEL_AT_EL0 | KPTI（Meltdown 缓解） | ID_AA64PFR0_EL1.CSV3 |
| ARM64_HAS_RAS_EXTN | 可靠性/可用性/可服务性扩展 | ID_AA64PFR0_EL1.RAS |
| ARM64_HAS_STAGE2_FWB | Stage-2 强制写回 | ID_AA64MMFR2_EL1.FWB |
| ARM64_HAS_ADDRESS_AUTH_* | 指针认证（PAC） | ID_AA64ISAR1_EL1.APA/API/APA3 |
| ARM64_HAS_AMU_EXTN | 活动监控单元 | ID_AA64PFR0_EL1.AMU |
| ARM64_HAS_TLB_RANGE | TLB 范围维护指令 | ID_AA64ISAR0_EL1.TLB |

### 18.7 alternative patching 机制

capabilities 检测完成后，内核通过 **alternative patching** 将慢路径替换为针对当前 CPU 优化的快路径：

```c
// 示例：若 CPU 支持 LSE 原子指令，用单条 LDADD 替换 LL/SC 循环
alternative_if ARM64_HAS_LSE_ATOMICS
    ldadd   x0, x1, [x2]   // LSE 原子加法（单条指令）
alternative_else
    // LL/SC 循环（多条指令）
    ldxr    x3, [x2]
    add     x3, x3, x0
    stlxr   w4, x3, [x2]
    cbnz    w4, ...
alternative_endif
```

**arch/arm64/kernel/cpufeature.c，第 3940-3952 行** 的 `enable_cpu_capabilities()` 函数通过 `stop_machine()` 安全地在所有 CPU 上打补丁。

---

## 19. ARM64 与 KVM 协作：VHE 模式

### 19.1 VHE 基本概念

VHE（Virtualization Host Extensions，ARMv8.1）允许宿主机内核在 EL2 运行，消除了传统 Type-2 虚拟化中的 EL1/EL2 上下文切换开销。

传统 nVHE 模式：
```
EL3: ATF (TrustZone)
EL2: KVM Hypervisor (精简版，arch/arm64/kvm/hyp/nvhe/)
EL1: Linux Host Kernel + Guest Kernel
EL0: Host User Apps + Guest User Apps
```

VHE 模式（HCR_EL2.E2H=1, TGE=1）：
```
EL3: ATF (TrustZone)
EL2: Linux Host Kernel (完整内核运行在 EL2)
EL1: Guest Kernel (通过 vEL1 = EL1 虚拟化)
EL0: Host/Guest User Apps
```

### 19.2 VHE 寄存器别名

当 HCR_EL2.E2H=1 时，大量 EL1 寄存器被"重定向"到对应的 EL2 版本，允许内核代码无需修改就能在 EL2 运行：

```
EL1 访问         --> 实际访问（E2H=1时）
SCTLR_EL1        --> SCTLR_EL2
TCR_EL1          --> TCR_EL2
TTBR0_EL1        --> TTBR0_EL2
TTBR1_EL1        --> TTBR1_EL2（E2H+TGE=0时）
VBAR_EL1         --> VBAR_EL2
SPSR_EL1         --> SPSR_EL2
ELR_EL1          --> ELR_EL2
ESR_EL1          --> ESR_EL2
```

此映射由硬件透明完成，无需软件干预。

### 19.3 HCR_EL2 关键位

**arch/arm64/include/asm/kvm_arm.h，第 44-106 行：**

```c
#define HCR_E2H    __HCR(E2H)   // bit 34: 使能 EL2 Host
#define HCR_TGE    __HCR(TGE)   // bit 27: 陷阱到 EL2（宿主模式）
#define HCR_RW     __HCR(RW)    // bit 31: 低 EL 使用 AArch64

// VHE 宿主机标志：RW + TGE + E2H + AMO/IMO/FMO
#define HCR_HOST_VHE_FLAGS (HCR_RW | HCR_TGE | HCR_E2H | \
                            HCR_AMO | HCR_IMO | HCR_FMO)

// nVHE 宿主机标志：RW + API + APK（PAC 相关）
#define HCR_HOST_NVHE_FLAGS (HCR_RW | HCR_API | HCR_APK)
```

### 19.4 struct kvm_cpu_context：vCPU 状态

**arch/arm64/include/asm/kvm_host.h，第 691-706 行：**

```c
struct kvm_cpu_context {
    struct user_pt_regs regs;       // 通用寄存器（sp = sp_el0）

    u64     spsr_abt;   // AArch32 异常模式保存的 SPSR
    u64     spsr_und;
    u64     spsr_irq;
    u64     spsr_fiq;

    struct user_fpsimd_state fp_regs;  // 浮点/SIMD 寄存器

    u64 sys_regs[NR_SYS_REGS];  // 所有虚拟化系统寄存器快照

    struct kvm_vcpu *__hyp_running_vcpu;  // 当前运行的 vCPU（Hyp 用）

    u64 *vncr_array;  // VNCR 寄存器数组（NV2 嵌套虚拟化）
};
```

### 19.5 VHE 切换流程

当 KVM 在 VHE 模式下运行 Guest 时，Host 内核需要临时修改 HCR_EL2 来模拟 EL1/EL0 给 Guest：

```
Host Kernel (EL2, E2H=1, TGE=1)
      |
      | kvm_vcpu_run()
      v
vcpu_load() - 加载 vCPU 状态
      |
      | 修改 HCR_EL2.TGE=0（关闭陷阱，允许 Guest 运行在 EL1）
      | 加载 Guest 的 TTBR0/TTBR1、VBAR、TCR 等
      v
Guest Kernel (vEL1 = 物理 EL1, E2H=1, TGE=0)
      |
      | Guest SVC/中断/异常
      v
vcpu_put() - 保存 vCPU 状态，恢复 Host 状态
      |
      | 恢复 HCR_EL2.TGE=1
      v
Host Kernel 继续
```

### 19.6 finalise_el2：运行时启用 VHE

**arch/arm64/kernel/head.S** 中的 `finalise_el2` 调用（第 45 行）和 **arch/arm64/kernel/cpufeature.c** 中的 `runs_at_el2`（第 2088 行）协作：

```c
// cpufeature.c:2088
static bool runs_at_el2(const struct arm64_cpu_capabilities *entry, int __unused)
{
    // 检测内核是否实际运行在 EL2（VHE 使能状态）
    return is_kernel_in_hyp_mode();
}

// cpufeature.c:2093
static void cpu_copy_el2regs(const struct arm64_cpu_capabilities *__unused)
{
    // VHE 使能时，将 EL1 系统寄存器内容复制到对应 EL2 寄存器
    // （因为 E2H=1 后访问 EL1 寄存器实际访问 EL2 别名）
    if (!alternative_is_applied(ARM64_HAS_VIRT_HOST_EXTN))
        return;
    // 复制 SCTLR_EL1 -> SCTLR_EL12（EL1 Guest 可见版本）
}
```

### 19.7 nVHE 与 pKVM

对于不支持或不使用 VHE 的场景，KVM 运行在 nVHE 模式：

- **nVHE**：KVM Hypervisor 代码（arch/arm64/kvm/hyp/nvhe/）运行在 EL2，通过 HVC 指令与 EL1 的 Host 内核通信
- **pKVM（Protected KVM）**：在 nVHE 基础上增加内存隔离，即使 Host 内核也无法访问 Guest 内存，用于可信执行环境

```c
// cpufeature.c:2625
{
    .desc = "Protected KVM",
    .capability = ARM64_KVM_PROTECTED_MODE,
    .type = ARM64_CPUCAP_SYSTEM_FEATURE,
    .matches = is_kvm_protected_mode,
}
```

---

## 20. PMU 性能监控单元与 perf 集成

### 20.1 ARM PMUv3 架构概述

ARM PMUv3（Performance Monitors Unit version 3）是 ARMv8 的标准性能监控架构，提供：

- 1 个固定周期计数器（PMCCNTR_EL0）
- N 个可编程事件计数器（PMEVCNTRn_EL0，N 通常为 4-31）
- 事件类型由 PMEVTYPER 寄存器配置
- 溢出时触发 PMU IRQ

```
PMUv3 寄存器层次：
+--------------------------------------------+
| PMCR_EL0   - PMU 控制寄存器               |
|   E=1 开启所有计数器  P=1 复位所有计数器    |
|   N[15:11] 可编程计数器数量                |
+--------------------------------------------+
| PMCNTENSET_EL0 - 计数器使能集合            |
| PMCNTENCLR_EL0 - 计数器禁用集合            |
| PMOVSSET_EL0   - 溢出标志集合              |
| PMOVSCLR_EL0   - 溢出标志清除              |
+--------------------------------------------+
| PMEVCNTRn_EL0  - 事件计数器 n（0-30）      |
| PMEVTYPERn_EL0 - 事件类型配置 n           |
| PMCCNTR_EL0    - 周期计数器（固定）         |
+--------------------------------------------+
| PMCEID0_EL0    - 通用事件 ID 支持位图 0     |
| PMCEID1_EL0    - 通用事件 ID 支持位图 1     |
+--------------------------------------------+
```

### 20.2 PMCR_EL0 控制寄存器

**include/linux/perf/arm_pmuv3.h，第 211-224 行：**

```c
#define ARMV8_PMU_PMCR_E    (1 << 0)  // 使能所有计数器
#define ARMV8_PMU_PMCR_P    (1 << 1)  // 复位所有事件计数器
#define ARMV8_PMU_PMCR_C    (1 << 2)  // 复位周期计数器
#define ARMV8_PMU_PMCR_D    (1 << 3)  // CCNT 每 64 个周期计一次
#define ARMV8_PMU_PMCR_X    (1 << 4)  // 导出到 ETM（CoreSight 跟踪）
#define ARMV8_PMU_PMCR_DP   (1 << 5)  // 非侵入调试时禁用 CCNT
#define ARMV8_PMU_PMCR_LC   (1 << 6)  // 周期计数器 64 位溢出
#define ARMV8_PMU_PMCR_LP   (1 << 7)  // 事件计数器 64 位模式
#define ARMV8_PMU_PMCR_N    GENMASK(15, 11)  // 可编程计数器数量（只读）

#define ARMV8_PMU_MAX_GENERAL_COUNTERS 31
```

### 20.3 armv8pmuv3_perf_map：通用事件映射

**drivers/perf/arm_pmuv3.c，第 44-56 行：**

```c
static const unsigned armv8_pmuv3_perf_map[PERF_COUNT_HW_MAX] = {
    PERF_MAP_ALL_UNSUPPORTED,
    [PERF_COUNT_HW_CPU_CYCLES]         = ARMV8_PMUV3_PERFCTR_CPU_CYCLES,     // 0x11
    [PERF_COUNT_HW_INSTRUCTIONS]       = ARMV8_PMUV3_PERFCTR_INST_RETIRED,   // 0x08
    [PERF_COUNT_HW_CACHE_REFERENCES]   = ARMV8_PMUV3_PERFCTR_L1D_CACHE,      // 0x04
    [PERF_COUNT_HW_CACHE_MISSES]       = ARMV8_PMUV3_PERFCTR_L1D_CACHE_REFILL,// 0x03
    [PERF_COUNT_HW_BRANCH_MISSES]      = ARMV8_PMUV3_PERFCTR_BR_MIS_PRED,    // 0x10
    [PERF_COUNT_HW_BUS_CYCLES]         = ARMV8_PMUV3_PERFCTR_BUS_CYCLES,     // 0x1D
    [PERF_COUNT_HW_STALLED_CYCLES_FRONTEND] = ARMV8_PMUV3_PERFCTR_STALL_FRONTEND,// 0x23
    [PERF_COUNT_HW_STALLED_CYCLES_BACKEND]  = ARMV8_PMUV3_PERFCTR_STALL_BACKEND, // 0x24
};
```

### 20.4 __armv8pmu_probe_pmu：PMU 探测

**drivers/perf/arm_pmuv3.c，第 1307-1356 行：**

```c
static void __armv8pmu_probe_pmu(void *info)
{
    struct armv8pmu_probe_info *probe = info;
    struct arm_pmu *cpu_pmu = probe->pmu;
    u64 pmceid_raw[2];
    u32 pmceid[2];
    int pmuver;

    // 读 PMUVER 字段（ID_AA64DFR0_EL1.PMUVer）
    pmuver = read_pmuver();
    if (!pmuv3_implemented(pmuver))  // 0xF = IMP_DEF，不视为实现
        return;

    cpu_pmu->pmuver = pmuver;
    probe->present = true;

    // 从 PMCR_EL0.N 字段读取可编程计数器数量
    bitmap_set(cpu_pmu->cntr_mask, 0,
               FIELD_GET(ARMV8_PMU_PMCR_N, armv8pmu_pmcr_read()));
    // 添加周期计数器
    set_bit(ARMV8_PMU_CYCLE_IDX, cpu_pmu->cntr_mask);
    // PMUv3p9+：添加独立指令计数器
    if (pmuv3_has_icntr())
        set_bit(ARMV8_PMU_INSTR_IDX, cpu_pmu->cntr_mask);

    // 读 PMCEID0/1：支持的通用事件位图
    pmceid[0] = pmceid_raw[0] = read_pmceid0();
    pmceid[1] = pmceid_raw[1] = read_pmceid1();
    bitmap_from_arr32(cpu_pmu->pmceid_bitmap, pmceid,
                      ARMV8_PMUV3_MAX_COMMON_EVENTS);

    // PMUv3p4+：读 PMMIR 寄存器（内存访问信息）
    if (is_pmuv3p4(pmuver))
        cpu_pmu->reg_pmmir = read_pmmir();
}
```

### 20.5 armv8pmu_handle_irq：PMU 中断处理

**drivers/perf/arm_pmuv3.c，第 881-940 行：**

```c
static irqreturn_t armv8pmu_handle_irq(struct arm_pmu *cpu_pmu)
{
    u64 pmovsr;
    struct perf_sample_data data;
    struct pmu_hw_events *cpuc = this_cpu_ptr(cpu_pmu->hw_events);
    struct pt_regs *regs;
    int idx;

    // 读并清除溢出标志
    pmovsr = armv8pmu_getreset_flags();

    if (!armv8pmu_has_overflowed(pmovsr))
        return IRQ_NONE;

    // 停止 PMU，防止采样歪斜
    armv8pmu_stop(cpu_pmu);
    regs = get_irq_regs();

    for_each_set_bit(idx, cpu_pmu->cntr_mask, ARMPMU_MAX_HWEVENTS) {
        struct perf_event *event = cpuc->events[idx];
        struct hw_perf_event *hwc;

        if (!event)
            continue;
        if (!armv8pmu_counter_has_overflowed(pmovsr, idx))
            continue;

        hwc = &event->hw;
        armpmu_event_update(event);           // 读取并累加计数值
        perf_sample_data_init(&data, 0, hwc->last_period);
        if (!armpmu_event_set_period(event))  // 重新设置计数期间
            continue;

        // 触发 perf 采样（可能产生栈回溯、BPF 程序等）
        perf_event_overflow(event, &data, regs);
    }

    armv8pmu_start(cpu_pmu);  // 重新启动 PMU
    return IRQ_HANDLED;
}
```

### 20.6 armv8pmu_start/stop：全局开关

**drivers/perf/arm_pmuv3.c，第 836-868 行：**

```c
static void armv8pmu_start(struct arm_pmu *cpu_pmu)
{
    // 若有 branch stack 用户（BRBE），启用分支记录缓冲
    if (hw_events->branch_users)
        brbe_enable(cpu_pmu);

    // 设置 PMCR_EL0.E 位，启用所有计数器
    armv8pmu_pmcr_write(armv8pmu_pmcr_read() | ARMV8_PMU_PMCR_E);
}

static void armv8pmu_stop(struct arm_pmu *cpu_pmu)
{
    if (hw_events->branch_users)
        brbe_disable();

    // 清除 PMCR_EL0.E 位，禁用所有计数器
    armv8pmu_pmcr_write(armv8pmu_pmcr_read() & ~ARMV8_PMU_PMCR_E);
}
```

### 20.7 has_pmuv3：capabilities 检测

**arch/arm64/kernel/cpufeature.c，第 1925-1946 行：**

```c
#ifdef CONFIG_HW_PERF_EVENTS
static bool has_pmuv3(const struct arm64_cpu_capabilities *entry, int scope)
{
    u64 dfr0 = read_sanitised_ftr_reg(SYS_ID_AA64DFR0_EL1);
    unsigned int pmuver;

    // 从 ID_AA64DFR0_EL1.PMUVer 字段读取 PMU 版本
    pmuver = cpuid_feature_extract_unsigned_field(dfr0,
                                                  ID_AA64DFR0_EL1_PMUVer_SHIFT);
    // 0xF 是实现定义的特殊值（IMP_DEF），不视为标准 PMUv3 实现
    if (pmuver == ID_AA64DFR0_EL1_PMUVer_IMP_DEF)
        return false;

    return pmuver >= ID_AA64DFR0_EL1_PMUVer_IMP;
}
#endif
```

### 20.8 perf 工具使用 PMUv3

用户通过 `perf` 工具访问 PMUv3：

```bash
# 统计程序的 CPU 周期和指令数
perf stat -e cycles,instructions ./program

# 使用 ARM64 原始 PMU 事件（0x01=L1I_CACHE_REFILL）
perf stat -e r01 ./program

# 基于 PMU 溢出的采样分析
perf record -e cycles:u -F 1000 ./program
perf report

# 查看当前 CPU 支持的所有 PMU 事件
perf list pmu
```

`perf list pmu` 的输出来自 `/sys/bus/event_source/devices/armv8_pmuv3/events/`，由 `armv8_pmuv3_event_attrs[]`（drivers/perf/arm_pmuv3.c:172）在内核初始化时注册。

### 20.9 PMU 与 KVM 协作

当 Guest 访问 PMU 寄存器时，KVM 需要虚拟化这些访问：

```c
// kvm_vcpu_pmu_resync_el0()：在 Guest 返回时同步 PMU 状态
// 确保 Guest 的 PMU 计数器在 vCPU 切换时正确保存/恢复

// drivers/perf/arm_pmuv3.c:856
kvm_vcpu_pmu_resync_el0();  // 在 armv8pmu_start() 中调用
```

---

## 21. ARM64 五级页表（LPA2）与 52 位 VA

### 21.1 LPA2 扩展概述

ARMv8.7 引入的 LPA2（Large Physical Address 2）扩展允许：
- 物理地址扩展到 52 位（支持 4PB 物理内存）
- 虚拟地址扩展到 52 位（VA_BITS_52）
- 通过 TCR_EL1.DS=1 启用

传统 48 位 VA（4 级页表）与 52 位 VA（4 级 + 特殊编码）的对比：

```
48 位 VA，4 级页表（4K 页）：
[47:39]=PGD [38:30]=PUD [29:21]=PMD [20:12]=PTE [11:0]=offset

52 位 VA，4 级页表（LPA2，4K 页）：
[51:48]=高4位（编码到 TTBR + PTE 特殊位）
[47:39]=PGD [38:30]=PUD [29:21]=PMD [20:12]=PTE [11:0]=offset
```

LPA2 通过在 TTBR 和 PTE 中使用保留位来传递高 4 位地址，无需真正增加页表级数。

### 21.2 VA52 的内核支持

**arch/arm64/kernel/head.S（secondary_startup，第 168-173 行）：**

```asm
#ifdef CONFIG_ARM64_VA_BITS_52
alternative_if ARM64_HAS_VA52
    bl  __cpu_secondary_check52bitva  // 验证辅助 CPU 也支持 52 位 VA
alternative_else_nop_endif
#endif
```

**arch/arm64/mm/proc.S（__cpu_setup，第 508-517 行）：**

```asm
#ifdef CONFIG_ARM64_VA_BITS_52
    mov     x9, #64 - VA_BITS         // VA_BITS=52 时，x9=12
alternative_if ARM64_HAS_VA52
    tcr_set_t1sz    tcr, x9           // 设置 T1SZ=12（而非默认的 16）
#ifdef CONFIG_ARM64_LPA2
    orr     tcr, tcr, #TCR_EL1_DS     // 置位 DS，启用 52 位 PA
#endif
alternative_else_nop_endif
#endif
```

### 21.3 5 级页表（CONFIG_PGTABLE_LEVELS=5）

对于真正的 5 级页表（PGD + P4D + PUD + PMD + PTE），需要 CONFIG_PGTABLE_LEVELS=5，这适用于 57 位 VA 场景（ARMv9 部分实现）：

```
57 位 VA，5 级页表（4K 页）：
[56:48]=P4D（9 bits，512 entries）
[47:39]=PGD [38:30]=PUD [29:21]=PMD [20:12]=PTE [11:0]=offset
```

当前 Linux 内核的 ARM64 支持最高 52 位 VA（通过 LPA2），57 位 VA 的 5 级页表尚在开发中。

### 21.4 页粒度与 VA 组合

ARM64 支持三种页粒度，每种的最大 VA 位数不同：

| 页粒度 | 页大小 | 最大 VA（4级）| 最大 VA（5级）|
|--------|--------|--------------|--------------|
| 4KB    | 4096B  | 48 位（LPA2: 52位）| 52/57 位 |
| 16KB   | 16384B | 47 位         | 52 位    |
| 64KB   | 65536B | 42 位（LPA: 52位）| 未使用  |

---

## 22. 参考文件索引

| 分析主题 | 文件路径 | 关键行号 |
|----------|----------|----------|
| 内核镜像头部 | arch/arm64/kernel/head.S | L57-71 |
| primary_entry | arch/arm64/kernel/head.S | L85-131 |
| record_mmu_state | arch/arm64/kernel/head.S | L134-165 |
| init_kernel_el | arch/arm64/kernel/head.S | L71-132 |
| secondary_holding_pen | arch/arm64/kernel/head.S | L138-150 |
| __primary_switched | arch/arm64/kernel/head.S | L21-49（内嵌）|
| __cpu_setup | arch/arm64/mm/proc.S | L483-570 |
| MAIR_EL1_SET 定义 | arch/arm64/mm/proc.S | L74-92 |
| 异常向量表 | arch/arm64/kernel/entry.S | L519-539 |
| kernel_ventry 宏 | arch/arm64/kernel/entry.S | L39-101 |
| kernel_entry 宏 | arch/arm64/kernel/entry.S | L197-333 |
| el0t_64_sync_handler | arch/arm64/kernel/entry.S | L720-760 |
| cpu_switch_to | arch/arm64/kernel/entry.S | L823-851 |
| do_el0_svc | arch/arm64/kernel/syscall.c | L149-151 |
| el0_svc_common | arch/arm64/kernel/syscall.c | L73-132 |
| invoke_syscall | arch/arm64/kernel/syscall.c | L38-65 |
| struct thread_info | arch/arm64/include/asm/thread_info.h | L24-46 |
| TIF 标志定义 | arch/arm64/include/asm/thread_info.h | L60-87 |
| struct cpu_context | arch/arm64/include/asm/processor.h | L133-147 |
| struct thread_struct | arch/arm64/include/asm/processor.h | L149-201 |
| __switch_to | arch/arm64/kernel/process.c | L706-745 |
| copy_thread | arch/arm64/kernel/process.c | L411-519 |
| MMU 初始化 | arch/arm64/mm/mmu.c | L115-498 |
| PTE 位域定义 | arch/arm64/include/asm/pgtable-hwdef.h | L164-177 |
| pgtable 宏 | arch/arm64/include/asm/pgtable.h | L146-200 |
| TCR_EL1 宏 | arch/arm64/include/asm/pgtable-hwdef.h | L231-277 |
| irq.c 处理器注册 | arch/arm64/kernel/irq.c | L87-124 |
| GICv3 数据结构 | drivers/irqchip/irq-gic-v3.c | L56-70 |
| gic_handle_irq | drivers/irqchip/irq-gic-v3.c | L915-921 |
| struct cpu_operations | arch/arm64/include/asm/cpu_ops.h | L35-47 |
| Boot 协议选择 | arch/arm64/kernel/cpu_ops.c | L25-53 |
| KASLR 初始化 | arch/arm64/kernel/kaslr.c | L15-41 |
| kaslr_offset | arch/arm64/include/asm/memory.h | L249-252 |
| arm64_memblock_init | arch/arm64/mm/init.c | L193-275 |
| MIDR_EL1 解析 | arch/arm64/include/asm/cputype.h | L24-42 |
| CPU 型号列表 | arch/arm64/include/asm/cputype.h | L54-100 |
| PAC 密钥定义 | arch/arm64/include/asm/pointer_auth.h | L28-70 |
| MTE 控制宏 | arch/arm64/include/asm/processor.h | L19-26 |
| MTE 异步故障 | arch/arm64/kernel/entry.S | L131-151 |
| MTE 标签同步 | arch/arm64/kernel/mte.c | L38-69 |
| SVE/SME 状态 | arch/arm64/include/asm/fpsimd.h | L69-88 |
| 向量内存布局 | arch/arm64/include/asm/memory.h | L43-65 |
| struct arm64_ftr_bits | arch/arm64/include/asm/cpufeature.h | L62-68 |
| struct arm64_ftr_reg | arch/arm64/include/asm/cpufeature.h | L99-108 |
| arm64_ftr_regs[] | arch/arm64/kernel/cpufeature.c | L792-862 |
| arm64_features[] | arch/arm64/kernel/cpufeature.c | L2530-3100 |
| has_pmuv3 | arch/arm64/kernel/cpufeature.c | L1925-1946 |
| runs_at_el2 (VHE) | arch/arm64/kernel/cpufeature.c | L2088-2103 |
| struct kvm_cpu_context | arch/arm64/include/asm/kvm_host.h | L691-706 |
| HCR_HOST_VHE_FLAGS | arch/arm64/include/asm/kvm_arm.h | L106 |
| armv8_pmuv3_perf_map | drivers/perf/arm_pmuv3.c | L44-56 |
| __armv8pmu_probe_pmu | drivers/perf/arm_pmuv3.c | L1307-1356 |
| armv8pmu_handle_irq | drivers/perf/arm_pmuv3.c | L881-940 |
| armv8pmu_start/stop | drivers/perf/arm_pmuv3.c | L836-868 |
| PMCR_EL0 位定义 | include/linux/perf/arm_pmuv3.h | L211-224 |

---

*由 Claude Code 分析生成*

# Linux 内核安全加固机制深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`arch/x86/mm/` | `mm/kasan/` | `security/`

---

## 目录

1. [内核攻击面概述](#1-内核攻击面概述)
2. [地址空间隔离](#2-地址空间隔离)
3. [硬件执行保护](#3-硬件执行保护)
4. [内存检测工具](#4-内存检测工具)
5. [栈保护](#5-栈保护)
6. [堆保护](#6-堆保护)
7. [控制流完整性](#7-控制流完整性)
8. [编译期加固](#8-编译期加固)
9. [Spectre/Meltdown 系列缓解](#9-spectremeltdown-系列缓解)
10. [内核崩溃与 Panic 处理](#10-内核崩溃与-panic-处理)
11. [加固配置选项速查表](#11-加固配置选项速查表)
12. [攻击与防御的猫鼠游戏](#12-攻击与防御的猫鼠游戏)
13. [KASLR 深度分析：启动期随机化实现](#13-kaslr-深度分析启动期随机化实现)
14. [KPTI 深度分析：Meltdown 缓解机制](#14-kpti-深度分析meltdown-缓解机制)
15. [SMEP/SMAP/UMIP 硬件保护机制实现](#15-smepsmapumip-硬件保护机制实现)
16. [Spectre 缓解：retpoline、IBRS、IBPB、STIBP 深度实现](#16-spectre-缓解retpolineibrsibpbstibp-深度实现)
17. [Stack Canary 深度分析](#17-stack-canary-深度分析)
18. [CFI 控制流完整性：KCFI 与 FineIBT](#18-cfi-控制流完整性kcfi-与-fineibt)
19. [KASAN 内核地址消毒器深度原理](#19-kasan-内核地址消毒器深度原理)
20. [UBSAN、KCSAN 与 KMSAN 运行时检测](#20-ubsankcsan-与-kmsan-运行时检测)
21. [Lockdown 内核锁定模式](#21-lockdown-内核锁定模式)
22. [内存加密：AMD SME/SEV 与 Intel TME](#22-内存加密amd-smesev-与-intel-tme)
23. [综合防御架构与未来趋势](#23-综合防御架构与未来趋势)

---

## 1. 内核攻击面概述

### 1.1 内核的特权地位

Linux 内核运行在最高特权级（Ring 0），拥有对所有硬件和内存的完全访问权。一旦攻击者成功利用内核漏洞，通常可以：

- 提权至 root（本地提权，LPE）
- 绕过沙箱（容器逃逸）
- 泄露其他进程或虚拟机的内存数据
- 植入持久化后门

### 1.2 内核漏洞类型分类

```
+---------------------------------------------------------------+
|                   内核漏洞类型                                 |
+------------------+--------------------------------------------+
| 堆溢出           | kmalloc 分配的对象超出边界写入              |
| (Heap Overflow)  | 覆盖相邻对象的元数据或函数指针              |
+------------------+--------------------------------------------+
| 越界读写         | 数组下标未校验，读取/写入越界内存           |
| (OOB R/W)        | 可用于信息泄露或任意地址写                  |
+------------------+--------------------------------------------+
| Use-After-Free   | 释放后继续使用指针                         |
| (UAF)            | 配合堆喷射可控制被释放内存                  |
+------------------+--------------------------------------------+
| 竞态条件         | TOCTOU (Time-of-Check-Time-of-Use)          |
| (Race Condition) | 并发访问未保护的共享状态                    |
+------------------+--------------------------------------------+
| 整数溢出         | size 计算溢出导致分配过小的缓冲区           |
| (Integer Overflow)| 经典如 signed -> unsigned 转换陷阱         |
+------------------+--------------------------------------------+
| 信息泄露         | 未初始化内存、内核地址泄露给用户态          |
| (Info Leak)      | 绕过 KASLR 的前提条件                       |
+------------------+--------------------------------------------+
| 类型混淆         | 错误地将一种类型的对象视为另一种操作        |
| (Type Confusion) | 常见于继承体系或 union 字段误用             |
+------------------+--------------------------------------------+
```

### 1.3 典型攻击路径

```
用户态攻击者
    |
    | (1) 触发内核漏洞 (syscall/ioctl/驱动交互)
    v
内核态漏洞利用
    |
    | (2) 信息泄露 --> 获取内核基地址 (绕过 KASLR)
    | (3) 任意写 --> 覆盖 cred 结构体 / 函数指针
    | (4) 控制流劫持 --> ROP / JOP
    v
权限提升 (uid=0 / CAP_SYS_ADMIN)
    |
    v
完全控制系统
```

Linux 的安全加固体系就是在这条路径的每个环节设置障碍。

---

## 2. 地址空间隔离

### 2.1 KASLR（内核地址空间随机化）

#### 原理

KASLR（Kernel Address Space Layout Randomization）在系统启动时将内核镜像、内核堆（vmalloc）、直接物理内存映射等区域随机化到不同的虚拟地址，使攻击者无法预知内核符号的位置。

**核心实现**：`arch/x86/mm/kaslr.c`

```c
// arch/x86/mm/kaslr.c:48-63
static __initdata struct kaslr_memory_region {
    unsigned long *base;
    unsigned long *end;
    unsigned long size_tb;
} kaslr_regions[] = {
    {
        .base = &page_offset_base,     // 直接物理内存映射基址
        .end  = &direct_map_physmem_end,
    },
    {
        .base = &vmalloc_base,         // vmalloc 区域基址
    },
    {
        .base = &vmemmap_base,         // vmemmap 区域基址
    },
};
```

**随机化过程**（`arch/x86/mm/kaslr.c:79-168`，函数 `kernel_randomize_memory()`）：

```
启动时随机化流程：

  vaddr_start (L4: 0xffff880000000000 / L5: 更低)
       |
       | [随机偏移 entropy_1]
       v
  page_offset_base (直接映射物理内存，最大 ~16TB 范围)
       |
       | [随机偏移 entropy_2]
       v
  vmalloc_base (128TB vmalloc 空间)
       |
       | [随机偏移 entropy_3]
       v
  vmemmap_base (vmemmap 元数据区)
       |
       v
  CPU_ENTRY_AREA_BASE (vaddr_end，固定)
```

随机熵计算：
- 每个区域从剩余可用熵空间中取 `rand % (entropy + 1)`，对齐到 PUD 边界（1GB 对齐）
- 最佳配置下，每个内存区域有约 **30,000** 种可能的虚拟地址（注释原文如此说明）

**内核镜像本身的随机化**由 bootloader（如 GRUB 调用 EFI stub）在更早阶段完成，通过 `CONFIG_RANDOMIZE_BASE` 控制，随机偏移粒度为 2MB（PMD 对齐）。

#### KASLR 的局限性

- 一旦通过信息泄露（如未初始化内存、`/proc/kallsyms` 权限不当）获得一个内核地址，整个 KASLR 就被绕过
- 内核地址在 `dmesg`、内核 oops 等日志中可能暴露
- 暴力猜解在某些场景下可行（如 32 位系统）

**对应加固**：配合 `kptr_restrict`（控制 `%pK` 格式符输出）、`dmesg_restrict` 使用。

### 2.2 KPTI（内核页表隔离）

#### 背景：Meltdown 漏洞（CVE-2017-5754）

Meltdown 利用 CPU 乱序执行（OoOE）的特性：当内核页映射在用户态页表中时，CPU 会短暂地推测执行访问内核内存的指令，通过 cache 侧信道泄露内核数据——即便最终因权限检查而产生异常。

#### KPTI 原理

KPTI（Kernel Page-Table Isolation），在 Linux 中通过 `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION` 启用：

```
+----------------------------+    +----------------------------+
|     用户态页表 (user CR3)   |    |    内核态页表 (kernel CR3)  |
+----------------------------+    +----------------------------+
| 用户空间映射 (完整)         |    | 用户空间映射 (完整)         |
+----------------------------+    +----------------------------+
| 内核空间：仅保留            |    | 内核空间：完整映射          |
|  - 内核入口蹦床代码(tramp)  |    |  - 所有内核数据/代码        |
|  - 中断描述符表 (IDT)       |    |  - 所有物理内存映射         |
|  (其余内核地址 **不映射**)  |    |  - vmalloc/vmemmap 等       |
+----------------------------+    +----------------------------+
        用户态运行时使用                   内核态运行时使用
```

**关键配置项**（`arch/x86/Kconfig:2463`）：
```
config MITIGATION_PAGE_TABLE_ISOLATION
    bool "Remove the kernel mapping in user mode"
    default y
    depends on (X86_64 || X86_PAE)
```

**性能代价**：每次用户态/内核态切换（syscall、中断）都需要切换 CR3，带来 TLB 刷新开销（有 PCID 硬件支持时可缓解）。对 syscall 密集型应用影响约 5-30%。

---

## 3. 硬件执行保护

### 3.1 SMEP（Supervisor Mode Execution Prevention）

#### 功能

SMEP 通过 CR4 寄存器的第 20 位（`X86_CR4_SMEP`）启用，**禁止内核态（Ring 0）直接执行用户态地址空间中的代码**。

当内核尝试跳转到用户态页面执行时，CPU 产生 `#PF`（页面错误），内核捕获后输出错误信息：

```c
// arch/x86/mm/fault.c:529-532
if (pte && pte_present(*pte) && pte_exec(*pte) && !nx &&
        (pgd_flags(*pgd) & _PAGE_USER) &&
        (__read_cr4() & X86_CR4_SMEP))
    pr_crit("unable to execute userspace code (SMEP?) (uid: %d)\n",
            from_kuid(&init_user_ns, current_uid()));
```

#### 防御效果

阻断了经典的"ret2usr"攻击：攻击者将 shellcode 放在用户态内存，再将内核控制流劫持到该地址执行。

```
传统 ret2usr 攻击 (SMEP 之前):
  内核 RIP --> 用户态 shellcode --> commit_creds(prepare_kernel_cred(0))
                                 [SMEP 拦截，触发 #PF]

绕过方式: ROP（返回导向编程）——只使用内核自身的代码片段
```

### 3.2 SMAP（Supervisor Mode Access Prevention）

#### 功能

SMAP 通过 CR4 寄存器的第 21 位（`X86_CR4_SMAP`）启用，**禁止内核态直接读写用户态地址空间的数据**（除非 EFLAGS.AC=1）。

```c
// arch/x86/mm/fault.c:1253-1261
if (unlikely(cpu_feature_enabled(X86_FEATURE_SMAP) &&
             !(error_code & X86_PF_USER) &&
             !(regs->flags & X86_EFLAGS_AC))) {
    /* 内核在 SMAP 模式下访问了用户地址，非法 */
    page_fault_oops(regs, error_code, address);
    return;
}
```

内核在需要合法访问用户内存时（如 `copy_from_user()`），使用 `stac`（Set AC flag）临时开启访问权限，访问完毕后用 `clac`（Clear AC flag）关闭。

#### SMAP vs SMEP 对比

```
+-------+----------------------------------+-----------------------------+
| 特性  | SMEP                             | SMAP                        |
+-------+----------------------------------+-----------------------------+
| 防御  | 禁止内核执行用户代码             | 禁止内核访问用户数据        |
| 启用  | CR4.bit20                        | CR4.bit21                   |
| 临时  | 无法临时禁用                     | stac/clac 指令可临时开启    |
| 绕过  | 需要内核 ROP 链                  | 需要找到 stac...gadget      |
| 引入  | Intel Ivy Bridge (2012)           | Intel Broadwell (2014)      |
+-------+----------------------------------+-----------------------------+
```

**注意**：在存在 Meltdown 漏洞的 CPU 上，SMAP 无法阻止推测执行访问用户数据（`arch/x86/kernel/cpu/bugs.c:1041-1047`），因此对 Meltdown 的缓解主要依赖 KPTI。

### 3.3 CET（Control-flow Enforcement Technology）

Intel CET 包含两个子功能：

```
+-------------------------------+--------------------------------------+
| IBT (Indirect Branch         | SHSTK (Shadow Stack)                 |
| Tracking)                    |                                      |
+------------------------------+--------------------------------------+
| 间接跳转目标必须以           | 硬件维护独立的影子返回地址栈        |
| ENDBR64/ENDBR32 指令开头     | RET 指令同时验证影子栈顶与          |
| 防止 JOP (Jump-Oriented      | 普通栈顶，不一致则 #CP 异常         |
| Programming)                 | 防止 ROP 攻击                       |
+------------------------------+--------------------------------------+
```

Linux 内核的 CET 支持通过 `CONFIG_X86_CET`、`CONFIG_SHADOW_STACK` 等选项控制，是较新的硬件安全特性（需 Tiger Lake+ 级别 CPU）。

---

## 4. 内存检测工具

内存检测工具主要用于**调试阶段**和 **CI/Fuzzing** 环境，在生产环境通常因性能开销过大而关闭（KFENCE 是例外）。

### 4.1 KASAN（Kernel Address Sanitizer）

#### 工作原理：Shadow Memory

KASAN 将每 8 个字节的内核内存映射到 1 字节的"影子内存"（shadow memory），用这 1 字节记录该 8 字节区域的可访问状态：

```
实际内存 (8 bytes / granule):
+--------+--------+--------+--------+
| byte 0 | byte 1 | ...    | byte 7 |
+--------+--------+--------+--------+
          |  映射比例 8:1
          v
影子内存 (1 byte):
+--------+
| value  |  0x00 = 全部可访问
|        |  0x01-0x07 = 前 N 字节可访问（对象末尾的部分 granule）
|        |  0xFx = 投毒（不可访问，各种错误类型）
+--------+
    |
    | 影子内存地址计算（arch/x86 实现）
    v
shadow_addr = (real_addr >> KASAN_SHADOW_SCALE_SHIFT) + KASAN_SHADOW_OFFSET
```

**影子内存转换公式**（`include/linux/kasan.h:63-67`）：
```c
static inline void *kasan_mem_to_shadow(const void *addr)
{
    return (void *)((unsigned long)addr >> KASAN_SHADOW_SCALE_SHIFT)
        + KASAN_SHADOW_OFFSET;
}
```

#### 三种模式

```
+------------------+------------------+------------------+
| Generic KASAN    | SW Tag-based     | HW Tag-based     |
| (CONFIG_KASAN_   | KASAN            | KASAN            |
|  GENERIC)        | (CONFIG_KASAN_   | (CONFIG_KASAN_   |
|                  |  SW_TAGS)        |  HW_TAGS)        |
+------------------+------------------+------------------+
| 编译器插桩       | 编译器插桩+      | ARM MTE 硬件支持 |
| 每次内存访问     | 指针 tag (8bit)  | tag 嵌入指针高位 |
| 前检查影子内存   | 与内存 tag 比对  | 硬件自动检查     |
+------------------+------------------+------------------+
| ~2x 内存开销     | ~2x 内存开销     | 极低开销         |
| ~2x 性能开销     | ~2x 性能开销     | <5% 性能开销     |
+------------------+------------------+------------------+
```

#### 投毒（Poison）与解毒（Unpoison）机制

```c
// mm/kasan/shadow.c:124-147
void kasan_poison(const void *addr, size_t size, u8 value, bool init)
{
    // 将 [addr, addr+size) 对应的影子内存填充为 value（毒化值）
    shadow_start = kasan_mem_to_shadow(addr);
    shadow_end   = kasan_mem_to_shadow(addr + size);
    __memset(shadow_start, value, shadow_end - shadow_start);
}
```

**内存生命周期对应的影子状态**：

```
kmalloc 分配:
  kasan_unpoison() --> 影子 = 0x00 (可访问)

kmalloc 释放:
  kasan_poison() --> 影子 = KASAN_FREED_MAGIC (0xFC 等)

UAF 检测:
  访问时检查影子值 --> 0xFC 触发报告

OOB 检测:
  红区(redzone)投毒为 0xFC/0xFB
  越界访问红区 --> 触发报告
```

#### KASAN 检测类型

- **堆越界（Heap OOB）**：对象两侧设置红区
- **栈越界（Stack OOB）**：栈变量周围设置红区
- **全局变量越界（Global OOB）**：全局变量两侧红区
- **Use-After-Free (UAF)**：释放后对象被投毒
- **Use-After-Return**：返回后栈帧被投毒（需启用特定选项）
- **Use-After-Scope**：变量超出作用域后被投毒
- **初始化顺序问题**：检测初始化时访问未初始化的全局对象

```c
// mm/kasan/shadow.c:29-39
bool __kasan_check_read(const volatile void *p, unsigned int size)
{
    return kasan_check_range((void *)p, size, false, _RET_IP_);
}

bool __kasan_check_write(const volatile void *p, unsigned int size)
{
    return kasan_check_range((void *)p, size, true, _RET_IP_);
}
```

#### KFENCE（轻量级替代）

`CONFIG_KFENCE` 是 KASAN 的轻量级替代，基于采样（默认每 100ms 采样一次分配），用于生产环境，性能开销可忽略不计。`kernel/configs/hardening.config:55` 中推荐默认启用。

### 4.2 UBSAN（Undefined Behavior Sanitizer）

UBSAN 在编译时插入检查代码，于**运行时**检测 C/C++ 未定义行为。

**支持的检测类型**（`lib/ubsan.c:28-98`）：

```
+---------------------------+----------------------------------+
| 检测类型 (Kconfig)        | 对应 UB 行为                    |
+---------------------------+----------------------------------+
| CONFIG_UBSAN_BOUNDS       | 数组越界访问                    |
| CONFIG_UBSAN_SHIFT        | 移位操作超出类型宽度            |
| CONFIG_UBSAN_DIV_ZERO     | 整数除零                        |
| CONFIG_UBSAN_UNREACHABLE  | 到达不可达代码 (__builtin_      |
|                           | unreachable)                    |
| CONFIG_UBSAN_BOOL         | 布尔值加载非法值                |
| CONFIG_UBSAN_ENUM         | 枚举值加载超出范围              |
| CONFIG_UBSAN_ALIGNMENT    | 指针对齐违规                    |
| CONFIG_UBSAN_INTEGER_WRAP | 有符号整数溢出（加减乘）        |
+---------------------------+----------------------------------+
```

当 `CONFIG_UBSAN_TRAP=y` 时，检测到错误直接触发内核 trap（`BUG()`），而不仅仅打印警告：

```c
// lib/ubsan.c:36-37
case ubsan_out_of_bounds:
    return "UBSAN: array index out of bounds";
```

推荐配置（`kernel/configs/hardening.config:43-52`）：
- 生产环境：仅启用 `UBSAN_BOUNDS`（低开销）+ `UBSAN_TRAP`（直接 crash）
- 开发调试：启用所有检测类型

### 4.3 KMSAN（Kernel Memory Sanitizer）

KMSAN（`CONFIG_KMSAN`）检测使用**未初始化内存**的问题（UninitializedMemoryUse），与 Valgrind 的 Memcheck 功能类似，但在内核态运行。

工作原理：对每个内存字节维护一个"shadow"位，标记是否已初始化。任何使用未初始化数据的操作（分支、系统调用返回给用户态）都会触发报告。

主要用于 Fuzzing 流水线（如 syzkaller），开销极大（>2x 内存和 CPU），不适合生产环境。

---

## 5. 栈保护

### 5.1 Stack Canary（金丝雀）

#### 原理

GCC 的 `-fstack-protector-strong` 选项（对应 `CONFIG_STACKPROTECTOR_STRONG`）在含有数组或地址取用的函数的栈帧中插入一个随机"金丝雀值"，函数返回前校验该值是否被修改。

```
栈帧布局（有 canary）：

高地址  +-------------------+
        | 调用者的 saved RIP |
        +-------------------+
        | 调用者的 saved RBP |
        +-------------------+
        |    canary 值       |  <-- 函数入口放置随机值
        +-------------------+
        |   局部变量 / 数组  |
低地址  +-------------------+  <-- RSP

栈溢出时：
  数组越界写入 --> 覆盖 canary --> 覆盖 saved RIP
  函数返回前：检测到 canary 变化 --> __stack_chk_fail() --> kernel panic
```

**Canary 生成**（`include/linux/stackprotector.h:23-26`）：

```c
static inline unsigned long get_random_canary(void)
{
    return get_random_long() & CANARY_MASK;
}
```

在 64 位小端系统上，`CANARY_MASK = 0xffffffffffffff00UL`，即低字节固定为 0。这样可以防御 C 字符串型溢出——`\0` 终止符会中断对 canary 高位字节的复制：

```c
// include/linux/stackprotector.h:13-21
#ifdef CONFIG_64BIT
# ifdef __LITTLE_ENDIAN
#  define CANARY_MASK 0xffffffffffffff00UL  // 低字节=0，截断字符串溢出
# else
#  define CANARY_MASK 0x00ffffffffffffffUL
# endif
#else
# define CANARY_MASK 0xffffffffUL
#endif
```

#### 局限性

- 只能检测线性覆盖，无法检测精确覆写 RIP（跳过 canary 直接写更高地址）
- 需要获取 canary 值的信息泄露才能绕过

### 5.2 Shadow Call Stack（ARM64）

Shadow Call Stack 是更强的硬件辅助栈保护机制，目前主要在 ARM64 上支持（通过 `CONFIG_SHADOW_CALL_STACK`）：

```
普通调用栈 (SP):          影子调用栈 (x18寄存器指向):
+------------------+      +------------------+
| 局部变量         |      | return addr (N)   |
+------------------+      +------------------+
| saved LR (攻击者  |      | return addr (N-1) |  <-- 独立内存区域，
| 可覆写)          |      | ...               |      不与普通栈相邻
+------------------+      +------------------+
```

函数 CALL 时：同时将返回地址压入影子栈（通过 x18 寄存器）
函数 RET 时：从影子栈弹出返回地址，若与普通栈不符则触发错误

```c
// arch/arm64/kernel/irq.c:38-50
#ifdef CONFIG_SHADOW_CALL_STACK
DEFINE_PER_CPU(unsigned long *, irq_shadow_call_stack_ptr);
// IRQ 处理时也维护独立的影子调用栈
```

### 5.3 VMAP_STACK（虚拟映射栈）

传统内核栈直接分配连续物理页面，若溢出会直接覆盖相邻内存。`CONFIG_VMAP_STACK` 将内核栈改为通过 vmalloc 分配（虚拟地址连续，物理地址不连续），并在栈顶和栈底设置守护页（guard page）——不映射到任何物理页面：

```
vmalloc 栈区域布局：

  高地址  +==================+  (guard page - 未映射，访问产生 #PF)
          +------------------+
          | 内核栈 (16KB)    |  实际可用栈空间
          +------------------+
  低地址  +==================+  (guard page - 未映射，访问产生 #PF)
```

**实现**（`kernel/fork.c:193-210`）：
```c
#ifdef CONFIG_VMAP_STACK
#define NR_CACHED_STACKS 2
static DEFINE_PER_CPU(struct vm_struct *, cached_stacks[NR_CACHED_STACKS]);
#define GFP_VMAP_STACK (GFP_KERNEL | __GFP_ZERO)
```

当栈溢出碰到守护页时，触发缺页异常 `#PF`，内核进入 double fault 处理（double fault 使用独立的 IST 栈，不依赖被损坏的栈）。

另外，`CONFIG_RANDOMIZE_KSTACK_OFFSET_DEFAULT` 在每次 syscall 入口处对内核栈指针做随机偏移，防止攻击者预测栈变量的精确位置。

---

## 6. 堆保护

### 6.1 SLUB freelist 随机化与混淆

#### freelist 随机化（`CONFIG_SLAB_FREELIST_RANDOM`）

```
mm/Kconfig:203-209:
  Randomizes the freelist order used on creating new pages.
  This security feature reduces the predictability of the kernel
  slab allocator against heap overflows.
```

传统 SLUB 按顺序维护空闲链表，攻击者通过精心控制分配/释放顺序，可以预测目标对象与攻击者控制对象的相对位置。随机化后，freelist 的顺序在每个新 slab 页创建时被打乱。

#### freelist 硬化（`CONFIG_SLAB_FREELIST_HARDENED`）

```
mm/Kconfig:211-218:
  Many kernel heap attacks try to target slab cache metadata and
  other infrastructure. This options makes minor performance
  sacrifices to harden the kernel slab allocator against common
  freelist exploit methods.
```

对 freelist 指针进行混淆（XOR 加密），使攻击者即便控制了 freelist 内容，也无法直接伪造有效的下一个空闲对象指针。

#### 随机 kmalloc caches（`CONFIG_RANDOM_KMALLOC_CACHES`）

```
mm/Kconfig:250-265:
  Creates multiple copies of slab caches for normal kmalloc and
  makes kmalloc randomly pick one based on code address.
  Number of copies: 16
```

将 kmalloc 分配分散到 16 个同尺寸但独立的缓存中，基于调用者的代码地址选择，使不同子系统的分配分离，阻碍堆喷射攻击。

#### 用户控制分配隔离（`CONFIG_SLAB_BUCKETS`）

专门为用户控制的数据（如 `copy_from_user` 接收的内容）提供独立的 kmalloc bucket，防止与内核对象混布。

### 6.2 init_on_alloc / init_on_free

```
kernel/configs/hardening.config:61-64:
  CONFIG_INIT_ON_ALLOC_DEFAULT_ON=y  # 分配时清零
  CONFIG_INIT_ON_FREE_DEFAULT_ON=y   # 释放时清零
```

- `init_on_alloc`：分配内存时自动清零，防止使用未初始化内存泄露之前内容
- `init_on_free`：释放内存时清零，缩短敏感数据在内存中的驻留时间，防止 UAF 利用中读取有效内容

```c
// mm/slab.h:675-688
static inline bool slab_want_init_on_alloc(gfp_t flags, struct kmem_cache *c)
{
    if (static_branch_maybe(CONFIG_INIT_ON_ALLOC_DEFAULT_ON,
                            &init_on_alloc)) {
        // 满足条件时清零
    }
}
```

性能影响：约 5-15%，视工作负载而定。

---

## 7. 控制流完整性

### 7.1 Clang CFI

Clang 的控制流完整性（`CONFIG_CFI`）在间接调用（通过函数指针或虚函数）时检查目标函数的**类型签名**：

```
传统间接调用:
  call *rax   --> 跳转到 rax 指向的任意地址 (可被劫持)

CFI 保护的间接调用:
  __cfi_check_fail(rax)  --> 检查 rax 处函数的类型签名
  call *rax              --> 签名匹配才允许调用

CFI 类型检查示意:
  void (*fp)(int, char *) 类型的函数指针
  --> 只能调用签名为 (int, char *) 的函数
  --> 调用其他签名函数 --> CFI 违规 --> panic
```

```
kernel/configs/hardening.config:97-98:
  CONFIG_CFI=y
  # CONFIG_CFI_PERMISSIVE is not set  # permissive 模式只警告不 panic
```

#### CFI 的局限性

- 同类型签名的函数仍可相互替换（类型混淆依然可能）
- 对 BPF JIT 生成的代码、内核模块等需要特殊处理
- 需要 Clang 编译器（GCC 的 CFI 支持尚不完整）

### 7.2 Retpoline（Spectre v2 缓解）

Retpoline 是软件层面防止 CPU 推测间接分支的技术，通过将间接跳转转换为一个 "trampoline" 结构：

```
传统间接调用:
  jmp *rax  --> CPU 推测执行 rax 指向的代码（Spectre v2 利用点）

Retpoline 替代:
  call setup_thunk     ; 将真实目标地址压栈
  pause / lfence       ; 停止推测执行
  jmp pause_loop       ; 形成无限循环（推测执行受限）
  setup_thunk:
  mov [rsp], rax       ; 将目标地址写入栈顶（替代 call 压入的返回地址）
  ret                  ; CPU 从栈顶取"返回地址"（实际是目标地址）跳转
```

通过 `CONFIG_MITIGATION_RETPOLINE` 启用，要求编译器支持 `-mindirect-branch=thunk-extern`。

**迭代演化**（`arch/x86/kernel/cpu/bugs.c:2123-2290`，`spectre_v2_select_mitigation()`）：

```
Spectre v2 缓解方案演化树：

  SPECTRE_V2_RETPOLINE       -- 通用 retpoline（软件实现）
         |
  SPECTRE_V2_EIBRS           -- Enhanced IBRS（硬件，Intel Tiger Lake+）
         |
  SPECTRE_V2_EIBRS_RETPOLINE -- EIBRS + retpoline 组合
         |
  SPECTRE_V2_IBRS            -- 每次内核入口/退出写入 MSR_IA32_SPEC_CTRL
                                 （高性能开销，适合 Intel 特定 CPU）
```

---

## 8. 编译期加固

### 8.1 FORTIFY_SOURCE（字符串函数边界检查）

`CONFIG_FORTIFY_SOURCE` 对标准 C 字符串/内存操作函数进行替换，在**编译期**和**运行期**双重检测溢出：

**受保护的函数列表**（`include/linux/fortify-string.h:28-46`）：
```
strncpy, strnlen, strlen, strscpy, strlcat, strcat, strncat,
memset, memcpy, memmove, memscan, memcmp, memchr, memchr_inv,
kmemdup, strcpy
```

**运行期报告机制**（`include/linux/fortify-string.h:17-23`）：

```c
#ifndef fortify_panic
# define fortify_panic(func, write, avail, size, retfail)  \
     __fortify_panic(FORTIFY_REASON(func, write), avail, size)
#endif
```

**工作层次**：

```
编译期（compile-time）：
  __builtin_object_size() 获取目标缓冲区大小
  若源大小在编译期已知且必然越界 --> 编译错误

  __read_overflow()  --> compiletime_error（硬错误）
  __write_overflow() --> compiletime_error（硬错误）

运行期（runtime）：
  对象大小在编译期未知时 --> 生成运行期检查代码
  越界时调用 __fortify_panic() --> kernel panic
```

### 8.2 结构体字段随机化（CONFIG_RANDSTRUCT）

`CONFIG_RANDSTRUCT` 通过 GCC 插件（`scripts/gcc-plugins/randomize_layout_plugin.c`）或 Clang 插件，在**编译时**将被标记为 `__randomize_layout` 的结构体字段顺序随机打乱：

```c
// scripts/gcc-plugins/randomize_layout_plugin.c:54-60
// 处理 __randomize_layout 属性
static tree handle_randomize_layout_attr(tree *node, tree name, tree args,
                                          int flags, bool *no_add_attrs)
```

**效果**：
- 攻击者即便可以任意写某个偏移，也无法预知目标字段（如 `cred->uid`）在结构体中的偏移
- 随机种子在构建时生成，不同内核构建的偏移不同
- 受保护的关键结构体包括 `task_struct`、`cred` 等

`kernel/panic.c:58-59` 中可以看到 RANDSTRUCT 对内核 taint 标志位的影响：
```c
static unsigned long tainted_mask =
    IS_ENABLED(CONFIG_RANDSTRUCT) ? (1 << TAINT_RANDSTRUCT) : 0;
```

### 8.3 __ro_after_init（初始化后只读）

`__ro_after_init` 是一个 section 属性，将变量放入 `.data..ro_after_init` 节：

```c
// include/linux/cache.h:55-60
/*
 * __ro_after_init is used to mark things that are read-only after init
 */
#ifndef __ro_after_init
#define __ro_after_init __section(".data..ro_after_init")
#endif
```

初始化完成后，该节被设置为只读（通过页表权限），之后任何写入操作都会导致页面错误。

**典型用例**（遍布内核源码）：

```c
// arch/x86/kernel/cpu/bugs.c
u64 x86_pred_cmd __ro_after_init = PRED_CMD_IBPB;
void (*x86_return_thunk)(void) __ro_after_init = __x86_return_thunk;

// arch/x86/mm/kaslr.c:70
unsigned long direct_map_physmem_end __ro_after_init;
```

这些关键的安全缓解参数（缓解策略选择、函数指针等）在启动后就变为只读，攻击者无法通过任意写来修改安全策略。

### 8.4 STRICT_KERNEL_RWX（内核代码段只读）

`CONFIG_STRICT_KERNEL_RWX` 确保：
- 内核代码（`.text`）：可执行、只读
- 内核数据（`.data`）：可写、不可执行
- 内核只读数据（`.rodata`）：只读、不可执行

防止攻击者将 shellcode 写入数据区并执行，以及防止内核代码被动态修改（除 ftrace/kprobes 等显式机制外）。

---

## 9. Spectre/Meltdown 系列缓解

### 9.1 漏洞分类总览

```
+============+===============+========================================+
| 漏洞        | CVE           | 原理                                  |
+============+===============+========================================+
| Meltdown   | 2017-5754     | 用户态推测读取内核内存                 |
|            |               | CPU 乱序执行越过权限检查               |
+------------+---------------+----------------------------------------+
| Spectre v1 | 2017-5753     | 边界检查绕过 (BCB)                    |
|            |               | 通过分支预测器操控推测执行路径         |
+------------+---------------+----------------------------------------+
| Spectre v2 | 2017-5715     | 分支目标注入 (BTI)                    |
|            |               | 毒化分支预测器的间接分支目标          |
+------------+---------------+----------------------------------------+
| MDS        | 2018-12126    | 微架构数据采样                        |
| (RIDL/     | 2018-12130    | 读取 CPU 内部缓冲区（LFB/Store/L1D） |
| Fallout/   | 2018-12127    |                                       |
| ZombieLoad)| 2019-11091    |                                       |
+------------+---------------+----------------------------------------+
| TAA        | 2019-11135    | TSX 异步中止数据泄露                  |
+------------+---------------+----------------------------------------+
| L1TF       | 2018-3620     | L1 数据缓存侧信道                    |
|            | 2018-3646     | 可跨 VM 泄露数据                      |
+------------+---------------+----------------------------------------+
| Retbleed   | 2022-29900/1  | AMD/Intel 返回指令推测                |
|            |               | RSB 下溢后 ret 使用 BTB 预测          |
+------------+---------------+----------------------------------------+
| SRSO       | 2023-20569    | AMD 预测性返回栈溢出                  |
+------------+---------------+----------------------------------------+
| GDS        | 2023-20588    | Gather Data Sampling (Intel AVX)      |
+------------+---------------+----------------------------------------+
| RFDS       | 2024-23984    | 寄存器文件数据采样 (Intel Atom)       |
+------------+---------------+----------------------------------------+
```

### 9.2 内核应对方案

**Spectre v2 缓解流程**（`arch/x86/kernel/cpu/bugs.c:2123`，`spectre_v2_select_mitigation()`）：

```
启动时自动选择：

  检查 CPU 是否受影响 (boot_cpu_has_bug(X86_BUG_SPECTRE_V2))
    |
    | 是
    v
  检查 Enhanced IBRS 是否可用
    | 是 --> 使用 EIBRS (硬件方案，开销最小)
    | 否 --> 使用 Retpoline (软件方案)

  配合使用：
  - IBPB (Indirect Branch Prediction Barrier): 上下文切换时刷新预测器
  - STIBP (Single Thread Indirect Branch Predictor): 防止 SMT 兄弟线程污染
```

**MDS/TAA/RFDS 缓解**（`arch/x86/kernel/cpu/bugs.c:297-395`）：

核心手段：在返回用户态前执行 `VERW` 指令，清空 CPU 内部微架构缓冲区（LFB、Store Buffer 等）：

```c
// arch/x86/kernel/cpu/bugs.c:385-395
static void __init mds_apply_mitigation(void)
{
    if (mds_mitigation == MDS_MITIGATION_FULL ||
        mds_mitigation == MDS_MITIGATION_VMWERV) {
        setup_force_cpu_cap(X86_FEATURE_CLEAR_CPU_BUF);
        // 在退出到用户态/KVM 客户机时执行 VERW
```

**攻击向量矩阵**（`arch/x86/kernel/cpu/bugs.c:154-177`，`cpu_print_attack_vectors()`）：

```
Linux 将攻击向量分为四类，分别决策缓解策略：

  CPU_MITIGATE_USER_KERNEL   -- 用户态攻击内核数据
  CPU_MITIGATE_USER_USER     -- 用户态攻击其他用户态进程
  CPU_MITIGATE_GUEST_HOST    -- VM 客户机攻击宿主机
  CPU_MITIGATE_GUEST_GUEST   -- VM 客户机攻击其他客户机
```

通过 `mitigations=off/auto/auto,nosmt` 内核参数可以全局控制缓解策略。

---

## 10. 内核崩溃与 Panic 处理

### 10.1 错误级别层次

```
+----------------------------------------------------------+
|  错误类型        触发方式            可恢复性             |
+------------------+-------------------+------------------+
| WARN() /         | pr_warn + 栈跟踪   | 可继续运行        |
| WARN_ON(cond)    | 仅输出警告信息     | (视情况而定)       |
+------------------+-------------------+------------------+
| BUG()            | 触发 Oops         | 进程级：可 kill    |
| BUG_ON(cond)     | 强制 SIGKILL 当前 | 内核级：不可恢复   |
|                  | 进程              |                  |
+------------------+-------------------+------------------+
| panic()          | 系统完全停止      | 不可恢复          |
|                  | 打印消息后重启/挂  |                  |
+------------------+-------------------+------------------+
| Oops             | 未处理的内核异常  | 可选 panic_on_    |
|                  | (如 NULL deref)   | oops 转为 panic   |
+------------------+-------------------+------------------+
```

### 10.2 Oops 处理流程

```
未处理异常 (#PF, #GP, etc.)
    |
    v
架构异常处理器 (arch/x86/mm/fault.c 等)
    |
    v
page_fault_oops() / die()
    |
    v
oops_begin()
    |
    +--> 打印寄存器状态 (Registers)
    +--> 打印栈跟踪 (Stack Trace / Call Trace)
    +--> 打印代码附近指令 (Code)
    |
    v
oops_end()
    |
    +--[panic_on_oops=1]--> panic()
    |
    +--[panic_on_oops=0]--> 尝试 SIGKILL 当前进程并继续
```

### 10.3 Panic 详细流程

```
panic(fmt, ...)
    |
    | (1) 原子操作确保只有一个 CPU 执行 panic
    |     atomic_try_cmpxchg(&panic_cpu, &old, this_cpu)
    |
    | (2) 停止其他 CPU
    |     crash_smp_send_stop() / smp_send_stop()
    |
    | (3) 执行 panic_notifier_list 回调链
    |     (kdump、netconsole 等注册的通知器)
    |
    | (4) 打印 panic 信息
    |     kmsg_dump(KMSG_DUMP_PANIC)
    |
    | (5) 执行 crash_kexec()（若配置了 kdump）
    |     将控制权转交 crash kernel，保存内存快照
    |
    | (6) 根据 panic_timeout 决定：
    |     timeout > 0: 倒计时后重启
    |     timeout = 0: 永久挂起
    |     timeout < 0: 立即重启
    v
 系统停止或重启
```

**panic 关键配置**（`kernel/panic.c:57-67`）：

```c
int panic_on_oops = IS_ENABLED(CONFIG_PANIC_ON_OOPS);
int panic_on_warn __read_mostly;         // WARN() 也触发 panic
unsigned long panic_on_taint;            // 特定 taint 标志触发 panic
int panic_timeout = CONFIG_PANIC_TIMEOUT;
```

### 10.4 Taint 机制

内核维护一个 `tainted_mask` 位图，记录影响内核可信度的事件：

```
TAINT_PROPRIETARY_MODULE -- 加载了非 GPL 模块
TAINT_FORCED_MODULE      -- 强制加载了不兼容模块
TAINT_DIE                -- Oops 已发生
TAINT_RANDSTRUCT         -- 启用了结构体随机化（影响调试）
TAINT_OOT_MODULE         -- 加载了树外（out-of-tree）模块
```

Oops 报告中的 "Tainted:" 行帮助内核开发者判断 bug 的可信度。

---

## 11. 加固配置选项速查表

以下基于 `kernel/configs/hardening.config` 和各 `Kconfig` 文件整理：

### 地址空间防护

| Kconfig 选项 | 功能 | 性能影响 | 推荐 |
|---|---|---|---|
| CONFIG_RANDOMIZE_BASE | 内核镜像 KASLR | 启动时一次性 | 生产 |
| CONFIG_RANDOMIZE_MEMORY | 内存布局 KASLR（vmalloc/physmap） | 启动时一次性 | 生产 |
| CONFIG_MITIGATION_PAGE_TABLE_ISOLATION | KPTI（Meltdown 缓解） | ~5-30% syscall | Intel 生产 |
| CONFIG_RANDOMIZE_KSTACK_OFFSET_DEFAULT | syscall 内核栈随机偏移 | ~1% | 生产 |

### 内存访问防护

| Kconfig 选项 | 功能 | 性能影响 | 推荐 |
|---|---|---|---|
| CONFIG_STRICT_KERNEL_RWX | 内核代码段只读/不可执行 | 无 | 生产 |
| CONFIG_HARDENED_USERCOPY | copy_to/from_user 边界检查 | 极低 | 生产 |
| CONFIG_FORTIFY_SOURCE | 字符串函数编译/运行时检查 | 极低 | 生产 |
| CONFIG_VMAP_STACK | 虚拟映射栈+守护页 | 极低 | 生产 |

### 堆防护

| Kconfig 选项 | 功能 | 性能影响 | 推荐 |
|---|---|---|---|
| CONFIG_SLAB_FREELIST_RANDOM | freelist 顺序随机化 | 极低 | 生产 |
| CONFIG_SLAB_FREELIST_HARDENED | freelist 指针混淆 | 极低 | 生产 |
| CONFIG_SLAB_BUCKETS | 用户数据独立 bucket | 极低 | 生产 |
| CONFIG_RANDOM_KMALLOC_CACHES | kmalloc 16 个随机 cache | 低 | 生产 |
| CONFIG_INIT_ON_ALLOC_DEFAULT_ON | 分配时清零 | 5-15% | 生产 |
| CONFIG_INIT_ON_FREE_DEFAULT_ON | 释放时清零 | 5-15% | 生产 |
| CONFIG_INIT_STACK_ALL_ZERO | 栈变量全部初始化为 0 | 低 | 生产 |

### 栈保护

| Kconfig 选项 | 功能 | 性能影响 | 推荐 |
|---|---|---|---|
| CONFIG_STACKPROTECTOR_STRONG | 强栈 canary | 极低 | 生产 |
| CONFIG_SHADOW_CALL_STACK | ARM64 影子调用栈 | 极低 | ARM64 生产 |
| CONFIG_KSTACK_ERASE | syscall 返回时清空栈 | 低 | 生产 |

### 控制流完整性

| Kconfig 选项 | 功能 | 性能影响 | 推荐 |
|---|---|---|---|
| CONFIG_CFI | Clang CFI 间接调用检查 | 极低 | 生产(Clang) |
| CONFIG_MITIGATION_RETPOLINE | Spectre v2 软件缓解 | ~5-15% | 生产 |
| CONFIG_MITIGATION_RETHUNK | 返回指令 thunk | ~1% | 生产 |

### 编译期加固

| Kconfig 选项 | 功能 | 性能影响 | 推荐 |
|---|---|---|---|
| CONFIG_RANDSTRUCT | 结构体字段随机化 | 无运行时开销 | 生产 |
| CONFIG_LIST_HARDENED | 链表操作完整性检查 | 极低 | 生产 |
| CONFIG_PAGE_TABLE_CHECK | 页表一致性检查 | 极低 | 生产 |

### 调试/检测工具（不推荐生产环境）

| Kconfig 选项 | 功能 | 性能影响 | 推荐 |
|---|---|---|---|
| CONFIG_KASAN | 内存访问越界/UAF 检测 | ~2x | CI/Fuzzing |
| CONFIG_UBSAN | 未定义行为检测 | 中 | CI/Fuzzing |
| CONFIG_KMSAN | 未初始化内存使用检测 | >2x | CI/Fuzzing |
| CONFIG_KFENCE | 轻量级堆检测（采样） | <1% | 生产 |

### Spectre/Meltdown 系列缓解

| Kconfig 选项 | 功能 |
|---|---|
| CONFIG_MITIGATION_PAGE_TABLE_ISOLATION | Meltdown (PTI) |
| CONFIG_MITIGATION_MDS | MDS (VERW 清缓冲区) |
| CONFIG_MITIGATION_L1TF | L1 Terminal Fault |
| CONFIG_MITIGATION_TAA | TSX Async Abort |
| CONFIG_MITIGATION_SRSO | AMD Speculative RAS Overflow |
| CONFIG_MITIGATION_GDS | Gather Data Sampling |
| CONFIG_MITIGATION_RFDS | Register File Data Sampling |
| CONFIG_MITIGATION_SPECTRE_BHI | Branch History Injection |

---

## 12. 攻击与防御的猫鼠游戏

### 12.1 历史漏洞与对应加固

```
+===========+===============+==================+========================+
| 年份       | 典型漏洞      | 攻击手法         | 催生的加固措施         |
+===========+===============+==================+========================+
| 2009      | Null Pointer  | 映射 NULL 页面   | mmap_min_addr 默认     |
|           | Dereference   | 执行内核跳转后   | 65536，阻止用户态      |
|           |               | 的 NULL 解引用   | 映射低地址             |
+-----------+---------------+------------------+------------------------+
| 2010-     | Heap Overflow  | 覆盖 cred 结构  | SLAB_FREELIST_HARDENED |
| 2015      | / UAF 漏洞    | 体或函数指针    | KASAN (2014)           |
|           |               |                 | SLAB_FREELIST_RANDOM   |
+-----------+---------------+------------------+------------------------+
| 2012      | CVE-2012-0056 | ret2usr          | SMEP 推广 (Intel 2012) |
|           | sock_sendpage | 将内核 RIP 导   | SMAP (Intel 2014)      |
|           | 等经典提权    | 向用户态 payload |                        |
+-----------+---------------+------------------+------------------------+
| 2017      | Meltdown      | 用户态读内核    | KPTI/PTI 紧急发布      |
|           | (CVE-2017-    | 任意内存内容    | 所有主流 OS 紧急更新   |
|           | 5754)         |                 |                        |
+-----------+---------------+------------------+------------------------+
| 2017      | Spectre v1/v2 | 通过推测执行    | Retpoline, IBPB,       |
|           | (CVE-2017-    | 和侧信道泄露    | STIBP, IBRS, lfence    |
|           | 5753/5715)    | 跨进程数据      | 系列缓解措施           |
+-----------+---------------+------------------+------------------------+
| 2016-     | Dirty COW     | race condition  | RANDSTRUCT (加大       |
| 2019      | DirtyCred     | 竞争写保护页面  | 结构体偏移预测难度)     |
|           | 等竞态漏洞    | UAF + 堆喷射   | INIT_ON_FREE           |
+-----------+---------------+------------------+------------------------+
| 2018-     | MDS 系列      | 侧信道读取      | VERW 清缓冲区          |
| 2019      | RIDL/Fallout/ | CPU 内部 LFB   | SMT 禁用选项           |
|           | ZombieLoad    | Store Buffer等  | L1D_FLUSH              |
+-----------+---------------+------------------+------------------------+
| 2021-     | io_uring 系   | UAF/类型混淆   | KASAN 发现大量 bug     |
| 2023      | 列 0day       | 复杂状态机      | CFI 加固间接调用        |
|           |               |                 | SLAB_BUCKETS 隔离      |
+-----------+---------------+------------------+------------------------+
| 2022      | Retbleed      | AMD/Intel ret   | UNRET/IBPB 缓解        |
|           | (CVE-2022-    | 指令推测跳转    | return thunk 替换       |
|           | 29900/1)      | RSB 下溢攻击   |                        |
+-----------+---------------+------------------+------------------------+
| 2023      | SRSO          | AMD Zen 系列    | Safe RET 技术          |
|           | (CVE-2023-    | 预测性返回栈    | IBPB-on-vmexit         |
|           | 20569)        | 溢出            |                        |
+-----------+---------------+------------------+------------------------+
```

### 12.2 现代利用技术与防御现状

**利用技术演化**：

```
一代防御 --> 一代绕过

ret2usr
  --> SMEP/SMAP --> 纯 ROP/JOP

内核 ROP
  --> CFI (间接调用检查) --> 数据导向编程 (DOP)
                         --> 寻找类型兼容的 gadget

信息泄露 (绕过 KASLR)
  --> kptr_restrict/dmesg_restrict --> 利用 Spectre 侧信道泄露
                                   --> 内核堆布局推测

堆喷射 (Heap Spray)
  --> SLAB_FREELIST_RANDOM --> 更精密的时机控制
  --> SLAB_BUCKETS         --> 跨 cache 的类型混淆
  --> RANDOM_KMALLOC_CACHES--> 大量并发喷射

UAF
  --> INIT_ON_FREE         --> 竞态窗口内访问
  --> KFENCE               --> 跨 cache 复用
```

**当前防御趋势**：

1. **纵深防御（Defense in Depth）**：没有单一银弹，多层防御叠加
2. **硬件安全特性下沉**：CET/ShadowStack/MTE/BTI 从用户态扩展到内核态
3. **类型安全**：CFI + RANDSTRUCT 提升类型混淆的利用难度
4. **内存安全语言**：Rust for Linux（`CONFIG_RUST`）引入，通过语言级别阻止整类内存安全漏洞
5. **CI 流水线检测**：syzkaller + KASAN/KMSAN/UBSAN 组合实现持续 fuzzing

```
未来防御重点：

  内存安全语言 (Rust)
        |
  硬件 CFI (CET/BTI/PAC)
        |
  形式化验证 (内核关键子系统)
        |
  eBPF 安全策略 (细粒度访问控制)
        |
  可信执行环境 (TEE/TrustZone/SEV/TDX)
```

### 12.3 系统整体防御架构

```
+======================================================================+
|                    Linux 内核安全加固全景                             |
+======================================================================+

用户态攻击入口
    |
    | syscall/ioctl/驱动
    v
+---------------------------+
|  系统调用边界防护          |
|  - seccomp-BPF 过滤        |
|  - HARDENED_USERCOPY       |
|  - mmap_min_addr           |
+---------------------------+
    |
    v
+---------------------------+
|  地址空间防护              |
|  - KASLR (基址随机化)      |
|  - KPTI (内核/用户页表隔离)|
|  - KSTACK_OFFSET 随机化    |
+---------------------------+
    |
    v
+---------------------------+
|  硬件执行防护              |
|  - SMEP (禁执行用户代码)   |
|  - SMAP (禁访问用户数据)   |
|  - NX/XD (数据不可执行)    |
|  - CET (控制流执行)        |
+---------------------------+
    |
    v
+---------------------------+
|  内存分配防护              |
|  - SLAB_FREELIST_RANDOM    |
|  - SLAB_FREELIST_HARDENED  |
|  - INIT_ON_ALLOC/FREE      |
|  - SLAB_BUCKETS            |
+---------------------------+
    |
    v
+---------------------------+
|  控制流防护                |
|  - CFI (间接调用验证)      |
|  - STACKPROTECTOR (canary) |
|  - SHADOW_CALL_STACK       |
|  - RANDSTRUCT (偏移混淆)   |
+---------------------------+
    |
    v
+---------------------------+
|  数据保护                  |
|  - ro_after_init           |
|  - STRICT_KERNEL_RWX       |
|  - FORTIFY_SOURCE          |
|  - KSTACK_ERASE            |
+---------------------------+
    |
    v
+---------------------------+
|  推测执行缓解              |
|  - Retpoline/EIBRS         |
|  - KPTI (Meltdown)         |
|  - VERW/MDS 缓解           |
|  - 各类 MSR 配置           |
+---------------------------+
    |
    v
+---------------------------+
|  检测与报告                |
|  - KASAN/KFENCE            |
|  - UBSAN                   |
|  - panic/oops/WARN         |
|  - Taint 机制              |
+---------------------------+
```

---

## 13. KASLR 深度分析：启动期随机化实现

### 13.1 两阶段随机化架构

Linux x86-64 的 KASLR 分为两个独立阶段，分别由不同代码负责：

```
+=====================================================+
|              KASLR 两阶段架构                       |
+=====================================================+
|                                                     |
|  阶段 1: 物理地址随机化（压缩内核阶段）              |
|  代码位置: arch/x86/boot/compressed/kaslr.c         |
|  时机: 解压缩器运行时，内核镜像尚未解压             |
|  功能: 选择内核镜像解压目标的物理地址               |
|  入口: choose_random_location()                     |
|                                                     |
|  阶段 2: 虚拟地址布局随机化（内核初始化阶段）        |
|  代码位置: arch/x86/mm/kaslr.c                      |
|  时机: 内核启动 setup_arch() 调用期间               |
|  功能: 随机化 physmap/vmalloc/vmemmap 等区域基址    |
|  入口: kernel_randomize_memory()                    |
|                                                     |
+=====================================================+
```

### 13.2 压缩内核阶段的随机化（arch/x86/boot/compressed/kaslr.c）

#### 熵源采集

启动时的随机熵来源于多个输入，防止单一熵源被预测：

```c
// arch/x86/boot/compressed/kaslr.c:57-65
static unsigned long get_boot_seed(void)
{
    unsigned long hash = 0;

    /* 将编译时字符串与 boot_params 结构体混入哈希 */
    hash = rotate_xor(hash, build_str, sizeof(build_str));
    hash = rotate_xor(hash, boot_params_ptr, sizeof(*boot_params_ptr));

    return hash;
}
```

`rotate_xor()` 函数（`arch/x86/boot/compressed/kaslr.c:41-54`）通过循环移位 XOR 混合熵，利用 RDRAND/RDSEED 指令（若 CPU 支持）获得硬件随机数。

#### 需要回避的内存区域

内核解压目标地址不能与以下区域重叠（`arch/x86/boot/compressed/kaslr.c:86-96`）：

```c
enum mem_avoid_index {
    MEM_AVOID_ZO_RANGE = 0,    // 解压缩器自身代码和数据区
    MEM_AVOID_INITRD,          // initrd/initramfs 镜像
    MEM_AVOID_CMDLINE,         // 内核命令行缓冲区
    MEM_AVOID_BOOTPARAMS,      // boot_params 结构体
    MEM_AVOID_MEMMAP_BEGIN,    // 用户指定的 memmap= 区域
    MEM_AVOID_MEMMAP_END = MEM_AVOID_MEMMAP_BEGIN + MAX_MEMMAP_REGIONS - 1,
    MEM_AVOID_MAX,
};
```

#### 物理地址随机化流程

```
choose_random_location()
        |
        | 1. 记录不可用区域 mem_avoid_init()
        |
        | 2. 确定最小基址 min_addr
        |    = min(当前输出地址, 512MB)
        |
        | 3. 扫描可用物理内存区域
        |    优先级: KHO scratch > EFI memmap > E820 table
        |
        | 4. 对每个可用区域按 CONFIG_PHYSICAL_ALIGN 对齐
        |    计算可放置的 slot 数量，累加到 slot_areas[]
        |
        | 5. slots_fetch_random()
        |    按总 slot 数取随机索引，转换为物理地址
        |
        v
    随机物理地址 random_addr
```

`find_random_virt_addr()` 函数（`arch/x86/boot/compressed/kaslr.c:840-855`）：

```c
static unsigned long find_random_virt_addr(unsigned long minimum,
                                           unsigned long image_size)
{
    unsigned long slots, random_addr;

    /* 计算对齐后可用的 slot 总数 */
    slots = 1 + (KERNEL_IMAGE_SIZE - minimum - image_size) / CONFIG_PHYSICAL_ALIGN;

    random_addr = kaslr_get_random_long("Virtual") % slots;

    return random_addr * CONFIG_PHYSICAL_ALIGN + minimum;
}
```

#### 禁用 KASLR

通过内核命令行参数 `nokaslr` 可以完全关闭：

```c
// arch/x86/boot/compressed/kaslr.c:869
if (cmdline_find_option_bool("nokaslr")) {
    warn("KASLR disabled: 'nokaslr' on cmdline.");
    return;
}
```

禁用后 `KASLR_FLAG` 不会被设置到 `loadflags` 中，运行时内核可以通过此标志检测是否启用了 KASLR。

### 13.3 虚拟内存布局随机化（arch/x86/mm/kaslr.c）

内核镜像解压完成后，在 `setup_arch()` 阶段调用 `kernel_randomize_memory()` 对虚拟内存区域进行二次随机化：

```
x86-64 虚拟地址空间布局（启用 KASLR 后）：

  0xffff000000000000  <-- 内核空间起始
        |
        | [entropy_1：0~几十 TB 随机偏移]
        |
  page_offset_base    <-- 直接物理内存映射（physmap）
  (默认 0xffff888000000000 附近)
        |
        | [physmap 区域：最大约 64 TB]
        |
        | [entropy_2：随机间隔]
        |
  vmalloc_base        <-- vmalloc 区域
  (默认 0xffffc90000000000 附近)
        |
        | [vmalloc 区域：128 TB]
        |
        | [entropy_3：随机间隔]
        |
  vmemmap_base        <-- struct page 数组映射区
  (默认 0xffffea0000000000 附近)
        |
  CPU_ENTRY_AREA_BASE <-- 固定地址（不参与随机化）
```

随机偏移对齐到 PUD 粒度（1GB），因此：
- 每个区域的随机化精度：1GB
- 在可用熵空间约 30TB 的情况下，约有 30,000 种可能位置

---

## 14. KPTI 深度分析：Meltdown 缓解机制

### 14.1 Meltdown 攻击原理回顾

Meltdown（CVE-2017-5754）的核心在于 CPU 的乱序执行（Out-of-Order Execution）：

```
攻击代码伪代码：
  array[(*kernel_addr) * PAGE_SIZE]   // 读取内核地址（会产生 #PF）

CPU 执行流：
  1. CPU 推测执行，在权限检查完成前就读取 *kernel_addr
  2. 读到的字节值被用于 array 的下标计算（array 索引被加载入 cache）
  3. 权限检查失败，CPU 撤销乱序执行，触发 #PF 异常
  4. 但 array 对应的 cache line 已经被加载（侧信道已留下印记）
  5. 攻击者通过 Flush+Reload 技术测量 cache 命中，还原出字节值
```

如果内核页仍映射在用户态页表中（传统设计），攻击者可以读取任意内核内存。

### 14.2 KPTI 实现：双页表切换

**初始化**（`arch/x86/mm/pti.c:620-664`）：

```c
void __init pti_init(void)
{
    if (!boot_cpu_has(X86_FEATURE_PTI))
        return;

    pr_info("enabled\n");

    /* 1. 克隆 CPU_ENTRY_AREA 到用户页表（syscall 入口需要） */
    pti_clone_user_shared();

    /* 2. 清除内核镜像的 _PAGE_GLOBAL 标志 */
    /*    使内核页面不出现在用户态 TLB 中             */
    pti_set_kernel_image_nonglobal();

    /* 3. 克隆内核入口文本（entry text）到用户页表 */
    pti_clone_entry_text(false);

    /* 4. 设置 ESPFIX64（32位兼容模式栈修复）        */
    pti_setup_espfix64();

    /* 5. 设置 vsyscall 模拟页                      */
    pti_setup_vsyscall();
}
```

**页表克隆机制**（`arch/x86/mm/pti.c:314-422`）：

`pti_clone_pgtable()` 函数遍历内核页表，将指定地址范围的 PMD 或 PTE 条目复制到用户态影子页表：

```
内核页表结构（kernel CR3）:          用户态影子页表（user CR3）:

PGD[511] --> P4D --> PUD             PGD[511] --> P4D --> PUD
               |                                    |
               v                                    v
              PMD                                  PMD
               |                                    |
               +-- [0x...entry_text] --> PTE        +-- [0x...entry_text] --> PTE (克隆)
               |                                    |
               +-- [所有其他内核页]                 +-- [均不映射]
```

**用户态与内核态页表的共享设计**：

克隆时，同级 PMD 或 PTE 条目在两个页表中都指向同一组底层物理页，即两个页表**共享最末级页表页**（PTE 级别），节省内存并保证一致性：

```c
// arch/x86/mm/pti.c:387
/* Copy the PMD. kernelmode and usermode tables will share
 * the last-level page tables of this address range */
*target_pmd = *pmd;
```

### 14.3 CR3 切换机制与性能优化

**无 PCID（Process Context IDentifier）**：

每次 CR3 切换都会刷新整个 TLB，开销极大：

```
用户态 --> 内核态:
  mov cr3, kernel_cr3    ; 完整 TLB 刷新

内核态 --> 用户态:
  mov cr3, user_cr3      ; 完整 TLB 刷新
```

**有 PCID（CPUID.01H:ECX[17]=1）**：

PCID 允许为每个地址空间分配一个 12 位 ID，TLB 条目带有 PCID 标记，切换 CR3 时可以选择是否刷新：

```
内核 CR3  = kernel_pgd_pa | (PCID_KERNEL << 0) | (no_flush << 63)
用户 CR3  = user_pgd_pa   | (PCID_USER   << 0) | (no_flush << 63)

切换策略:
  内核 --> 用户: 使用 PCID_USER，TLB 中保留用户态条目（hit on return）
  用户 --> 内核: 使用 PCID_KERNEL，TLB 中保留内核态条目（hit on entry）
```

PCID 的存在使 KPTI 的性能代价从约 30% 降至约 5%，这也是为什么 Intel Skylake 以后的 CPU 对 KPTI 影响相对较小。

### 14.4 全局位（_PAGE_GLOBAL）的处理

传统 x86 TLB 设计中，标有 `_PAGE_GLOBAL` 的页面在 CR3 切换时**不会**被 TLB 刷新——这是性能优化，但对 KPTI 有害（内核页面会留在用户态 TLB 中）。

PTI 实现中的对策（`arch/x86/mm/pti.c:598-615`）：

```c
static void pti_set_kernel_image_nonglobal(void)
{
    unsigned long start = PFN_ALIGN(_text);
    unsigned long end = ALIGN((unsigned long)_end, PMD_SIZE);

    /* 清除整个内核镜像的 _PAGE_GLOBAL 标志 */
    set_memory_nonglobal(start, (end - start) >> PAGE_SHIFT);
}
```

只有被克隆到用户页表的入口代码（entry text）和部分 rodata 才会重新设置 GLOBAL 位，以提升性能。

### 14.5 KPTI 在 RANDSTRUCT 下的额外收益

`arch/x86/mm/pti.c:523-558` 中有一段注释说明了 RANDSTRUCT 与 KPTI 的协同作用：

```c
/*
 * RANDSTRUCT derives its hardening benefits from the
 * attacker's lack of knowledge about the layout of kernel
 * data structures.  Keep the kernel image non-global in
 * cases where RANDSTRUCT is in use to help keep the layout a
 * secret.
 */
if (IS_ENABLED(CONFIG_RANDSTRUCT))
    return false;
```

当启用 RANDSTRUCT 时，即使是 `pti=auto` 模式（通常允许将 rodata 映射为全局页以提升性能），也会保持内核镜像非全局，防止 Meltdown 式的内核布局探测。

---

## 15. SMEP/SMAP/UMIP 硬件保护机制实现

### 15.1 三者的初始化位置

x86 硬件保护机制的启用代码集中在 `arch/x86/kernel/cpu/common.c`：

```c
// arch/x86/kernel/cpu/common.c:371-410

static __always_inline void setup_smep(struct cpuinfo_x86 *c)
{
    if (cpu_has(c, X86_FEATURE_SMEP))
        cr4_set_bits(X86_CR4_SMEP);       // CR4.bit20 = 1
}

static __always_inline void setup_smap(struct cpuinfo_x86 *c)
{
    unsigned long eflags = native_save_fl();

    /* EFLAGS.AC 在此时必须为 0 */
    BUG_ON(eflags & X86_EFLAGS_AC);

    if (cpu_has(c, X86_FEATURE_SMAP))
        cr4_set_bits(X86_CR4_SMAP);       // CR4.bit21 = 1
}

static __always_inline void setup_umip(struct cpuinfo_x86 *c)
{
    if (!cpu_feature_enabled(X86_FEATURE_UMIP))
        goto out;

    if (!cpu_has(c, X86_FEATURE_UMIP))
        goto out;

    cr4_set_bits(X86_CR4_UMIP);           // CR4.bit11 = 1

    pr_info_once("x86/cpu: User Mode Instruction Prevention (UMIP) activated\n");
    return;
out:
    cr4_clear_bits(X86_CR4_UMIP);         // 确保 kexec 后不残留
}
```

### 15.2 CR4 寄存器的安全固定（CR4 Pinning）

一种高级攻击手段是利用内核任意写漏洞修改 CR4，从而禁用 SMEP/SMAP。内核通过 **CR4 寄存器固定机制**阻止这种攻击：

```c
// arch/x86/kernel/cpu/common.c:435-438
static const unsigned long cr4_pinned_mask =
    X86_CR4_SMEP | X86_CR4_SMAP | X86_CR4_UMIP |
    X86_CR4_FSGSBASE | X86_CR4_CET | X86_CR4_FRED;

static DEFINE_STATIC_KEY_FALSE_RO(cr_pinning);
static unsigned long cr4_pinned_bits __ro_after_init;
```

`native_write_cr4()` 函数在写入 CR4 前，会检查并强制保留这些固定位：

```
攻击者尝试清除 CR4.SMEP:
  native_write_cr4(val & ~X86_CR4_SMEP)
      |
      v
  static_branch_likely(&cr_pinning) 检查
      |
      v
  bits_missing = cr4_pinned_bits & ~val
      |           (SMEP 位丢失了!)
      v
  val |= bits_missing    // 强制恢复 SMEP 位
      |
      v
  实际写入 CR4（SMEP 依然有效）
```

### 15.3 SMEP 在漏洞利用链中的地位

```
漏洞利用链演化史（以 SMEP 为分界点）：

  +-----------+     +-----------+     +-----------+
  |  Pre-SMEP |     | Post-SMEP |     | Post-SMAP |
  |           |     |           |     |           |
  | ret2usr:  |     | 需要内核  |     | 即使有内  |
  | 将内核 IP |     | ROP 链：  |     | 核 gadget |
  | 导向用户  |     | 只用内核  |     | 也无法在  |
  | 态 payload|     | .text 中  |     | 用户态数  |
  |           |     | 的 gadget |     | 据辅助下  |
  |           |     |           |     | 构造 ROP  |
  +-----------+     +-----------+     +-----------+
```

### 15.4 UMIP（User Mode Instruction Prevention）

UMIP 禁止用户态执行特定的敏感指令，防止信息泄露：

```
受 UMIP 保护的指令（CR4.UMIP=1 时在 Ring 3 触发 #GP）：

  SGDT  -- 读取全局描述符表寄存器（GDTR）
  SIDT  -- 读取中断描述符表寄存器（IDTR）
  SLDT  -- 读取局部描述符表寄存器（LDTR）
  SMSW  -- 读取机器状态字（CR0 低 16 位）
  STR   -- 读取任务寄存器（TR）

泄露危害：
  GDTR/IDTR 包含内核地址，可用于绕过 KASLR
  UMIP 通过 #GP 拦截，内核提供模拟返回值（均为 0）
```

### 15.5 SMAP 与 copy_to/from_user 的交互

SMAP 启用后，内核代码不能直接访问用户态地址。所有合法的用户内存访问都必须通过专用接口，这些接口在内部使用 `stac`/`clac` 包裹实际访问：

```
copy_from_user(kernel_buf, user_ptr, size) 调用链：

  copy_from_user()
      |
      v
  __copy_from_user_nocheck()
      |
      v
  stac          ; 设置 EFLAGS.AC = 1，允许访问用户内存
      |
      v
  rep movsb     ; 实际复制数据
      |
      v
  clac          ; 清除 EFLAGS.AC = 1，重新禁止访问用户内存
      |
      v
  返回

攻击者若想绕过 SMAP，必须：
  (a) 找到包含 stac 指令的 ROP gadget，且
  (b) 在 stac...clac 窗口内控制执行流
  (c) 这两个条件都非常难满足
```

---

## 16. Spectre 缓解：retpoline、IBRS、IBPB、STIBP 深度实现

### 16.1 Spectre v2 的攻击原理

Spectre v2（CVE-2017-5715，分支目标注入）利用 CPU 的**间接分支预测器（Indirect Branch Predictor, IBP）**：

```
攻击流程：

  攻击进程（用户态）:
    1. 训练 IBP，使其预测间接分支跳转到攻击者控制的地址 X
    2. 这个"训练"在 IBP 中建立了条目: 地址 A -> 目标 X

  内核执行时:
    3. 内核执行到地址 A 处的间接分支（如 call *rax）
    4. IBP 预测目标为 X（被攻击者污染的预测）
    5. CPU 推测执行从 X 开始的代码
    6. 执行途中产生 cache 侧信道泄露（如 Spectre gadget）
    7. 分支解析后发现 X 是错误目标，回滚执行
    8. 但侧信道印记已经留下
```

### 16.2 Retpoline 的技术实现

Retpoline（Return Trampoline）通过巧妙地将 `jmp *reg` 替换为一组使用 `ret` 指令跳转的序列，规避分支预测器的污染：

```
原始间接调用:
  call *rax                 ; 直接使用 IBP 预测，可被污染

Retpoline 替换:
  .macro RETPOLINE_CALL reg
      call    .Ldo_rop_\@   ; 将返回地址 .Lafter\@ 压栈
  .Lspec_trap_\@:
      pause                  ; 停止推测执行（PAUSE 告知 CPU 这是自旋）
      lfence                 ; 序列化指令，确保之前的加载完成
      jmp     .Lspec_trap_\@; 形成推测执行陷阱循环
  .Ldo_rop_\@:
      mov     %reg, (%rsp)   ; 将实际目标地址写入栈顶
                             ; （覆盖 call 压入的 .Lafter\@ 地址）
      ret                    ; 从栈顶取地址跳转
                             ; CPU 预测 ret 目标时使用 RSB（Return Stack Buffer）
                             ; RSB 保存了 .Lafter\@ 作为 ret 目标
                             ; 但实际执行时栈顶已经是真实目标
  .Lafter_\@:
  .endm
```

关键在于：`ret` 指令使用 **RSB（Return Stack Buffer）**而非 IBP 进行预测，RSB 是每个线程独立维护的，攻击者无法从另一个进程污染它。

### 16.3 缓解方案的层次结构

`arch/x86/kernel/cpu/bugs.c:2123` 的 `spectre_v2_select_mitigation()` 实现了完整的缓解方案选择逻辑：

```
spectre_v2_select_mitigation() 决策树：

  检查 CPU 是否受 Spectre v2 影响
  (boot_cpu_has_bug(X86_BUG_SPECTRE_V2))
          |
          | 不受影响
          +---------> SPECTRE_V2_CMD_NONE，返回
          |
          | 受影响，检查命令行参数 spectre_v2=
          |
     +----+----+------+------+------+--------+
     |         |      |      |      |        |
   auto      force  ibrs  eibrs retpoline retpoline-lfence
     |
     v (auto 模式下的自动选择)
     |
     +--[有 IBRS_ENHANCED]---> SPECTRE_V2_EIBRS
     |
     +--[否]---> spectre_v2_select_retpoline()
                     |
                     +--[有 STIBP]---> SPECTRE_V2_RETPOLINE + STIBP
                     |
                     +--[否]---------> SPECTRE_V2_RETPOLINE
```

### 16.4 各缓解方案详解

#### IBRS（Indirect Branch Restricted Speculation）

写入 `MSR_IA32_SPEC_CTRL` 寄存器的 IBRS 位，限制间接分支的推测：

```
两种 IBRS 模式：

  Classic IBRS（每次内核入口/出口写 MSR）:
    优点：彻底隔离内核和用户态的分支预测器状态
    缺点：MSR 写入开销极大（~50ns per call），性能代价高

  Enhanced IBRS（eIBRS，Intel Tiger Lake+）:
    通过在 CPUID 标志 IBRS_ENHANCED 标记
    一旦置位就持续有效，无需每次切换时写 MSR
    性能代价极低
```

对应代码（`arch/x86/kernel/cpu/bugs.c:1112`）：
```c
enum spectre_v2_mitigation spectre_v2_enabled __ro_after_init = SPECTRE_V2_NONE;
```

缓解生效后，该变量被标记为 `__ro_after_init`，防止攻击者在运行时修改缓解策略。

#### IBPB（Indirect Branch Prediction Barrier）

IBPB 是一个单次操作的屏障，执行后清空间接分支预测器的状态，用于上下文切换场景：

```c
// arch/x86/kernel/cpu/bugs.c:71
u64 x86_pred_cmd __ro_after_init = PRED_CMD_IBPB;
```

IBPB 的使用时机：
- **进程上下文切换**：防止进程 A 污染进程 B 的分支预测器
- **KVM vCPU 切换**：防止客户机污染宿主机
- **从内核返回用户态前**（若有怀疑执行了不可信客户机）

#### STIBP（Single Thread Indirect Branch Predictors）

STIBP 专门针对 **SMT（超线程）**场景：在 Intel HT 系统上，两个逻辑 CPU 共享物理核，包括间接分支预测器。STIBP 阻止一个逻辑 CPU 的预测器状态被另一个逻辑 CPU 上的代码污染：

```
SMT 威胁模型（无 STIBP）：

  物理核 0
  +-----------+  +-----------+
  | 逻辑 CPU 0|  | 逻辑 CPU 1|
  |  内核态   |  |  用户态   |
  |           |  |   攻击者  |
  +-----+-----+  +-----+-----+
        |               |
        +-------+-------+
                |
         共享 IBP（可相互污染）
```

STIBP 通过 `MSR_IA32_SPEC_CTRL.STIBP` 位启用，阻断逻辑 CPU 之间的预测器影响。

### 16.5 Retbleed 与 Safe RET

Retbleed（CVE-2022-29900/29901）发现了一种新路径：在 RSB 为空（下溢）时，`ret` 指令**也会回退到 BTB（Branch Target Buffer）进行预测**，从而使攻击者可以再次污染 `ret` 指令的目标。

解决方案：**return thunk**（`arch/x86/kernel/cpu/bugs.c` 中的 RETBLEED 缓解部分）：

```
return thunk 的基本思路：
  不使用裸 ret 指令，而是 jmp 到一个 thunk
  thunk 中通过填充 RSB（speculative stuffing）来确保
  ret 时 RSB 中有有效条目，不会下溢到 BTB

SRSO（AMD Speculative RAS Overflow，CVE-2023-20569）的缓解：
  Safe RET：AMD 专用的返回指令序列
  确保在 Zen 系列 CPU 上 RAS 不被溢出利用
```

---

## 17. Stack Canary 深度分析

### 17.1 x86 Per-CPU Canary 架构

在 x86-64 架构上，内核为每个 CPU 维护独立的 canary 值，存储在 per-CPU 变量中：

```c
// arch/x86/include/asm/stackprotector.h:23
DECLARE_PER_CPU_CACHE_HOT(unsigned long, __stack_chk_guard);
```

`DECLARE_PER_CPU_CACHE_HOT` 将该变量放入 cache-hot 区域（通常是 CPU 局部存储或 percpu 段的前部），减少访问延迟。

**每个任务也有自己的 canary 副本**（`task_struct.stack_canary`），在任务切换时用于更新 per-CPU 的 `__stack_chk_guard`：

```c
// arch/x86/include/asm/stackprotector.h:44-47
static inline void cpu_init_stack_canary(int cpu, struct task_struct *idle)
{
    per_cpu(__stack_chk_guard, cpu) = idle->stack_canary;
}
```

### 17.2 Canary 初始化时机

```
系统启动 -> early_boot_irqs_disabled = true
    |
    v
boot_init_stack_canary()  [arch/x86/include/asm/stackprotector.h:36-42]
    |
    | get_random_canary()    -- 从内核熵池获取随机值
    |                           & CANARY_MASK（低字节清零）
    |
    v
current->stack_canary = canary;        // 保存到 task_struct
this_cpu_write(__stack_chk_guard, canary); // 写入 per-CPU 变量
```

`get_random_canary()` 在早期启动时会等待熵池就绪（通过 `get_random_long()`），确保 canary 值有足够的随机性。

### 17.3 __stack_chk_fail 的实现

当编译器检测到 canary 被修改时，会调用 `__stack_chk_fail()`：

```c
// kernel/panic.c:1147-1160
__visible noinstr void __stack_chk_fail(void)
{
    unsigned long flags;

    instrumentation_begin();
    flags = user_access_save();

    panic("stack-protector: Kernel stack is corrupted in: %pB",
          __builtin_return_address(0));

    user_access_restore(flags);
    instrumentation_end();
}
EXPORT_SYMBOL(__stack_chk_fail);
```

`%pB` 格式符打印符号名称（加上偏移），帮助开发者定位是哪个函数的栈帧被破坏。`noinstr` 标记确保该函数本身不受插桩影响（避免 canary 检查自身触发无限递归）。

### 17.4 编译器生成的 Canary 检查代码

GCC `-fstack-protector-strong` 生成的汇编骨架（x86-64）：

```asm
function_with_canary:
    ; 函数序言
    push   rbp
    mov    rbp, rsp
    sub    rsp, 0x40

    ; 读取 per-CPU canary 值并放置到栈上
    mov    rax, QWORD PTR fs:0x28   ; gs/fs 段基址 + 0x28 = __stack_chk_guard
    mov    QWORD PTR [rbp-0x8], rax ; 存入栈帧（canary 位置）
    xor    eax, eax

    ; ... 函数体 ...

    ; 函数尾声：校验 canary
    mov    rax, QWORD PTR [rbp-0x8] ; 读回栈上的 canary
    xor    rax, QWORD PTR fs:0x28   ; 与 per-CPU 值 XOR
    je     .L_ok                    ; 相等则跳过（正常路径）
    call   __stack_chk_fail         ; 不等则崩溃
.L_ok:
    leave
    ret
```

`fs:0x28` 在 x86-64 Linux 中对应 per-CPU 的 `__stack_chk_guard` 位置（通过 `SYSCALL_DEFINE` 等路径确保正确设置 fs 基址）。

### 17.5 栈随机化（KSTACK_OFFSET）

Linux 6.1+ 引入了 `CONFIG_RANDOMIZE_KSTACK_OFFSET_DEFAULT`，在每次系统调用入口处对内核栈指针施加一个随机偏移：

```
syscall 入口:
  add_random_kstack_offset()
      |
      v
  offset = this_cpu_read(kstack_offset)  // per-CPU 随机值
  sp = (sp - offset) & ~0xf              // 减去随机偏移，保持 16 字节对齐
      |
      v
  内核栈帧从随机位置开始
```

这使攻击者无法精确预测内核栈变量（尤其是 canary）的绝对地址，配合 KASLR 提供双重随机化。

---

## 18. CFI 控制流完整性：KCFI 与 FineIBT

### 18.1 CFI 的两种实现模式

Linux 内核支持两种 CFI 实现，由 `arch/x86/kernel/cfi.c` 统一处理：

```c
// arch/x86/kernel/cfi.c:73-94
enum bug_trap_type handle_cfi_failure(struct pt_regs *regs)
{
    unsigned long target, addr = regs->ip;
    u32 type;

    switch (cfi_mode) {
    case CFI_KCFI:
        /* Clang KCFI: ud2 陷阱 + 前向指令序列解码 */
        if (!is_cfi_trap(addr))
            return BUG_TRAP_TYPE_NONE;
        if (!decode_cfi_insn(regs, &target, &type))
            return report_cfi_failure_noaddr(regs, addr);
        break;

    case CFI_FINEIBT:
        /* Intel FineIBT: ENDBR + 哈希检查 */
        if (!decode_fineibt_insn(regs, &target, &type))
            return BUG_TRAP_TYPE_NONE;
        break;

    default:
        return BUG_TRAP_TYPE_NONE;
    }

    return report_cfi_failure(regs, addr, &target, type);
}
```

### 18.2 KCFI（Kernel Control Flow Integrity）

KCFI 是 Clang 为内核定制的 CFI 实现，与用户态 Clang CFI 类似但有所不同：

**编译器生成的间接调用检查序列**（`arch/x86/kernel/cfi.c:25-62`）：

```
Clang 为每个间接调用生成如下序列：

    movl    -<typeid>, %r10d       ; 6 字节: 将预期类型哈希取反后加载
    addl    -<offset>(%reg), %r10d ; 4 字节: 与目标函数的实际类型哈希相加
    je      .Ltarget               ; 2 字节: 相等则跳转（通过检查）
    ud2                            ; 2 字节: 不相等则触发未定义指令异常
    .Ltarget:
    call    *%reg                  ; 实际间接调用

每个函数在入口处（.text 开头）存储其 __kcfi_typeid 值：
    .long   __kcfi_typeid_func     ; 4 字节，函数类型哈希
    <function entry point>
```

`decode_cfi_insn()` 函数通过反向分析 `ud2` 前面的指令序列，提取期望的类型和目标地址，用于错误报告。

**类型哈希计算**：Clang 根据函数的完整类型签名（参数类型、返回类型）计算 FNV-1a 哈希作为 `__kcfi_typeid`，不同函数类型有极大概率产生不同哈希。

### 18.3 FineIBT（Fine-grained Indirect Branch Tracking）

FineIBT 结合了 Intel CET-IBT 硬件（ENDBR64 标记合法间接调用目标）与软件哈希检查：

```
FineIBT 函数入口布局：

  endbr64                    ; CET-IBT 要求：合法间接调用目标标记
  subl    $<typehash>, %r10d ; 检查调用者传入的哈希是否匹配
  je      .Lvalid            ; 匹配则继续执行
  ud2                        ; 不匹配则触发 #UD
.Lvalid:
  <actual function body>

调用方序列：
  movl    $<typehash>, %r10d ; 将被调用函数的预期类型哈希装入 r10d
  call    *target            ; 间接调用
```

FineIBT 的优点在于：
- 利用 ENDBR64 硬件检查（CET-IBT），CPU 级别阻止跳转到非函数入口
- 同时提供软件层面的类型检查
- 即使攻击者找到了 ENDBR64 标记的位置，仍需满足类型哈希约束

### 18.4 CFI 报告机制

```c
// kernel/cfi.c:14-30
bool cfi_warn __ro_after_init = IS_ENABLED(CONFIG_CFI_PERMISSIVE);

enum bug_trap_type report_cfi_failure(struct pt_regs *regs, unsigned long addr,
                                      unsigned long *target, u32 type)
{
    if (target)
        pr_err("CFI failure at %pS (target: %pS; expected type: 0x%08x)\n",
               (void *)addr, (void *)*target, type);
    else
        pr_err("CFI failure at %pS (no target information)\n",
               (void *)addr);

    if (cfi_warn) {
        __warn(NULL, 0, (void *)addr, 0, regs, NULL);
        return BUG_TRAP_TYPE_WARN;    // 仅警告，继续运行
    }

    return BUG_TRAP_TYPE_BUG;         // 触发 BUG()，中止当前上下文
}
```

`cfi_warn` 被标记为 `__ro_after_init`：初始值由 `CONFIG_CFI_PERMISSIVE` 决定，启动后不可更改——防止攻击者通过修改这个变量把 CFI 降级为仅警告模式。

### 18.5 KCFI 与模块的集成

内核模块中的 CFI 信息通过 ELF 段 `__kcfi_traps` 传递（`kernel/cfi.c:65-84`）：

```c
void module_cfi_finalize(const Elf_Ehdr *hdr, const Elf_Shdr *sechdrs,
                         struct module *mod)
{
    // 遍历 ELF section 表，找到 __kcfi_traps section
    for (i = 1; i < hdr->e_shnum; i++) {
        if (strcmp(secstrings + sechdrs[i].sh_name, "__kcfi_traps"))
            continue;

        mod->kcfi_traps     = (s32 *)sechdrs[i].sh_addr;
        mod->kcfi_traps_end = (s32 *)(sechdrs[i].sh_addr + sechdrs[i].sh_size);
        break;
    }
}
```

每个 CFI trap 的位置以相对偏移（`s32`）编码，节省空间同时保持重定位无关性。

---

## 19. KASAN 内核地址消毒器深度原理

### 19.1 Generic KASAN 的影子内存检查逻辑

`mm/kasan/generic.c` 实现了 Generic KASAN 的核心检查逻辑：

```c
// mm/kasan/generic.c:56-66
static __always_inline bool memory_is_poisoned_1(const void *addr)
{
    s8 shadow_value = *(s8 *)kasan_mem_to_shadow(addr);

    if (unlikely(shadow_value)) {
        /* shadow_value 非零：
         * 若 shadow_value < 0（即高位为 1）：整个 granule 不可访问
         * 若 0 < shadow_value <= 7：只有前 shadow_value 字节可访问
         *   addr 的低 3 位（在 granule 内的偏移）必须 < shadow_value
         */
        s8 last_accessible_byte = (unsigned long)addr & KASAN_GRANULE_MASK;
        return unlikely(last_accessible_byte >= shadow_value);
    }

    return false;
}
```

对于更大的访问（2、4、8 字节），还需要检查是否跨越了 granule 边界：

```c
// mm/kasan/generic.c:68-80
static __always_inline bool memory_is_poisoned_2_4_8(const void *addr,
                                                      unsigned long size)
{
    u8 *shadow_addr = (u8 *)kasan_mem_to_shadow(addr);

    /* 检查是否跨越 8 字节 granule 边界 */
    if (unlikely((((unsigned long)addr + size - 1) & KASAN_GRANULE_MASK) < size - 1))
        return *shadow_addr || memory_is_poisoned_1(addr + size - 1);

    return memory_is_poisoned_1(addr + size - 1);
}
```

### 19.2 KASAN Quarantine（隔离区）机制

`mm/kasan/quarantine.c` 实现了释放对象的隔离队列，是 UAF 检测的关键：

```
普通 kfree() 流程（无 KASAN）：
  kfree(ptr) --> 对象直接回到 freelist --> 可被立即重新分配

KASAN kfree() 流程（有隔离区）：
  kfree(ptr)
      |
      v
  kasan_poison(ptr, size, KASAN_KMALLOC_FREE)
      |                 影子内存标记为 "已释放"
      v
  kasan_quarantine_put(ptr)
      |                 对象放入隔离队列，不立即回到 freelist
      v
  隔离队列满（超过阈值）时，批量释放最老的对象

UAF 检测原理：
  对象在隔离期间，影子内存标记为 KASAN_FREED_MAGIC
  若此时有任何读写访问，检查影子内存时会发现毒化值
  --> 触发 UAF 报告
```

隔离区数据结构（`mm/kasan/quarantine.c:35-43`）：

```c
struct qlist_head {
    struct qlist_node *head;   // 队列头指针
    struct qlist_node *tail;   // 队列尾指针
    size_t bytes;              // 队列中对象总字节数
    bool offline;              // CPU 下线时标记
};
```

每个 CPU 有独立的 per-CPU 隔离队列（`quarantine_percpu`），避免锁竞争。当 per-CPU 队列超过阈值，对象批量移到全局队列，再从全局队列释放最老的对象。

### 19.3 红区（Redzone）的分配与大小

KASAN 在分配对象时，在对象前后各设置红区：

```
KASAN Generic 模式下 kmalloc 对象布局：

  +========================+   <- 分配起始（cache 对象起始）
  | 左红区（左 padding）    |   填充至 granule 对齐，影子 = KASAN_KMALLOC_REDZONE
  +------------------------+
  | 实际对象数据           |   影子 = 0x00（全部可访问）
  |                        |
  +------------------------+
  | 右红区（到 cache 对象  |   影子 = KASAN_KMALLOC_REDZONE
  |  末尾的剩余空间）       |
  +========================+   <- cache 对象结束

影子值含义：
  KASAN_KMALLOC_REDZONE = 0xFC  // 合法分配的越界区
  KASAN_KMALLOC_FREE    = 0xFB  // 已释放对象
  KASAN_GLOBAL_REDZONE  = 0xFA  // 全局变量越界区
  KASAN_STACK_MID       = 0xF2  // 栈变量之间的间隙
```

### 19.4 KASAN 报告格式解析

当 KASAN 检测到错误时，输出格式如下：

```
==================================================================
BUG: KASAN: heap-use-after-free in vulnerable_function+0x42/0x80
Read of size 4 at addr ffff888012345678 by task test/1234

CPU: 2 PID: 1234 Comm: test Not tainted 6.x.0 #1
Hardware name: QEMU Standard PC
Call Trace:
 <TASK>
 kasan_report+0xd0/0x110
 vulnerable_function+0x42/0x80
 test_func+0x20/0x50
 ...

Allocated by task 1234:
 kmalloc+0x48/0x80           <- 分配时的调用栈
 setup_object+0x30/0x60
 ...

Freed by task 1234:
 kfree+0x30/0x50              <- 释放时的调用栈
 cleanup_object+0x25/0x40
 ...

The buggy address belongs to the object at ffff888012345670
 which belongs to the cache kmalloc-32 of size 32
==================================================================
```

KASAN 通过 **Stack Depot**（`lib/stackdepot.c`）以压缩形式保存分配和释放时的调用栈，这正是 KASAN 能提供如此完整报告的原因。

### 19.5 KFENCE 与 KASAN 的区别

```
+====================+====================+====================+
| 特性               | KASAN Generic      | KFENCE             |
+====================+====================+====================+
| 覆盖率             | 全部内核分配       | 按采样率覆盖部分   |
| 采样率             | N/A（全量）        | 默认每 100ms 一次  |
| 内存开销           | ~2x                | 固定池（~2MB）     |
| 性能开销           | ~2x                | <1%                |
| 检测 OOB           | 通过红区           | 通过 guard page    |
| 检测 UAF           | 通过隔离区+投毒   | 通过 guard page    |
| 适用场景           | CI/Fuzzing         | 生产环境           |
| 分配对齐           | 按 KASAN granule  | 每对象单独 guard   |
+====================+====================+====================+
```

KFENCE 的核心思路：维护一个固定大小的内存池，池中每个对象都前后紧邻 guard page（不映射物理内存），任何 OOB 访问都会立即触发 `#PF`。

---

## 20. UBSAN、KCSAN 与 KMSAN 运行时检测

### 20.1 UBSAN 深度实现

UBSAN 通过编译器插桩在每个潜在 UB 发生点插入检查代码，错误处理函数位于 `lib/ubsan.c`。

**有符号整数溢出检测示例**：

```c
// 原始代码
int a = INT_MAX;
int b = a + 1;    // 有符号整数溢出（UB）

// UBSAN 插桩后（伪代码）
int a = INT_MAX;
if (__builtin_add_overflow_p(a, 1, (int)0)) {
    __ubsan_handle_add_overflow(&data, a, 1);  // 报告溢出
}
int b = a + 1;
```

**UBSAN 错误处理函数命名规则**（`lib/ubsan.c`）：
- `__ubsan_handle_add_overflow` — 加法溢出
- `__ubsan_handle_sub_overflow` — 减法溢出
- `__ubsan_handle_mul_overflow` — 乘法溢出
- `__ubsan_handle_out_of_bounds` — 数组越界
- `__ubsan_handle_shift_out_of_bounds` — 移位越界
- `__ubsan_handle_load_invalid_value` — 加载无效枚举/布尔值

**UBSAN_TRAP 模式**：

当 `CONFIG_UBSAN_TRAP=y` 时，所有 UBSAN 检查点改为插入 `BUG()` 而非调用报告函数：

```
普通 UBSAN 模式:
  检测到 UB --> 调用 __ubsan_handle_* --> 打印信息 --> 继续执行

UBSAN_TRAP 模式:
  检测到 UB --> BUG() --> panic (若 panic_on_oops=1) 或 SIGKILL
```

UBSAN_TRAP 模式适合生产环境：零额外内存开销，但 UB 时系统崩溃而非继续运行。

### 20.2 KCSAN（Kernel Concurrency Sanitizer）深度实现

KCSAN（`CONFIG_KCSAN`）是专门用于检测内核中**数据竞争（Data Race）**的工具，由 Google 贡献。

#### 检测原理：随机延迟 + 观察点（Watchpoint）

```
KCSAN 的核心机制（kernel/kcsan/core.c）：

  线程 A 写访问地址 X:
    1. 以一定概率决定是否设置观察点（基于采样率）
    2. 若设置：在 watchpoints[] 表中记录地址 X 和访问类型
    3. 执行实际写操作
    4. 等待一段随机时间（kcsan_udelay_task）
    5. 检查观察点是否被"消费"（其他线程是否也访问了 X）
    6. 清除观察点

  线程 B 在步骤 4 期间读/写地址 X:
    1. 检查 watchpoints[] 中是否有 X 的观察点
    2. 发现线程 A 设置的观察点
    3. 检查两次访问是否构成数据竞争（至少一方是写，且未持有同一锁）
    4. 若构成竞争：report_race() 输出报告
    5. "消费"观察点（标记为 CONSUMED_WATCHPOINT）
```

**观察点实现**（`kernel/kcsan/core.c:103`）：

```c
// 观察点数组，每个条目是一个原子 long
// 编码格式：[地址高位][访问大小][访问类型位]
static atomic_long_t watchpoints[CONFIG_KCSAN_NUM_WATCHPOINTS + NUM_SLOTS-1];
```

观察点设置（`kernel/kcsan/core.c:160-171`）：

```c
for (i = 0; i < NUM_SLOTS; ++i) {
    long expect_val = INVALID_WATCHPOINT;
    watchpoint = &watchpoints[SLOT_IDX(slot, i)];

    /* 原子 CAS 操作，将空槽替换为编码的观察点 */
    if (atomic_long_try_cmpxchg_relaxed(watchpoint, &expect_val, encoded_watchpoint))
        return watchpoint;
}
```

#### KCSAN 的 weak memory 模型检测

`CONFIG_KCSAN_WEAK_MEMORY` 使 KCSAN 能够检测依赖编译器内存模型的代码，在 relaxed atomic 操作处附加检查。

#### KCSAN 的注解系统

内核代码中通过特定注解与 KCSAN 交互：

```c
// 标记某访问是已知安全的数据竞争
READ_ONCE(x)       // 等价于 volatile 读，KCSAN 记录为 "原子读"
WRITE_ONCE(x, v)   // 等价于 volatile 写，KCSAN 记录为 "原子写"
data_race(x)       // 明确标记：此处数据竞争是已知/无害的
__no_kcsan         // 函数属性：禁止 KCSAN 检查此函数
```

### 20.3 KMSAN 工作原理

KMSAN（Kernel Memory Sanitizer）追踪每个内存位置是否已被初始化，使用**影子内存 + 起源追踪（origin tracking）**双重元数据：

```
KMSAN 元数据布局：

  内核内存 (1 byte):              影子内存 (1 byte):
  +--------+                      +--------+
  | data   |  <-- 可能未初始化    | shadow |  0x00 = 已初始化
  +--------+                      | value  |  0xFF = 未初始化
                                  +--------+

  起源追踪 (4 bytes per 4 bytes of kernel memory):
  +--------+
  | origin |  指向分配/写入位置的 ID
  +--------+  用于报告错误来源
```

**传播规则**（Taint Propagation）：
- 将未初始化字节赋值给新变量 → 新变量也标记为未初始化
- 将未初始化字节传递给函数 → 函数参数标记为未初始化
- 将未初始化值返回给用户空间 → 触发报告（泄漏未初始化内核数据）
- 对未初始化值做分支判断 → 触发报告（控制流依赖未初始化数据）

KMSAN 的开销：每个内存访问都需要访问影子内存，内存用量翻倍，CPU 开销 >2x，主要用于 syzkaller 驱动的内核 fuzzing。

---

## 21. Lockdown 内核锁定模式

### 21.1 Lockdown 的设计目标

Lockdown LSM（Linux Security Module）的核心设计哲学是：**即使攻击者获得了 root 权限，也应限制其对内核完整性的破坏**。

传统上，root 用户可以：
- 加载未签名内核模块（可植入 rootkit）
- 读写 `/dev/mem`、`/dev/kmem`（直接访问内核内存）
- 通过 ACPI 表、MSR 等修改内核行为

Lockdown 通过 LSM hook 机制，在这些操作上增加额外的安全检查。

### 21.2 两个锁定级别

```c
// security/lockdown/lockdown.c:20-22
static const enum lockdown_reason lockdown_levels[] = {
    LOCKDOWN_NONE,
    LOCKDOWN_INTEGRITY_MAX,       // 完整性保护级别
    LOCKDOWN_CONFIDENTIALITY_MAX  // 机密性保护级别
};
```

**完整性级别（Integrity）**：阻止对内核代码和数据的修改

**机密性级别（Confidentiality）**：在完整性保护基础上，还阻止读取内核数据

### 21.3 受保护的操作列表

`security/security.c:43-74` 定义了完整的 `lockdown_reasons` 数组：

```c
const char *const lockdown_reasons[LOCKDOWN_CONFIDENTIALITY_MAX + 1] = {
    // 完整性级别保护（防止修改内核）：
    [LOCKDOWN_MODULE_SIGNATURE]  = "unsigned module loading",
    [LOCKDOWN_DEV_MEM]           = "/dev/mem,kmem,port",
    [LOCKDOWN_EFI_TEST]          = "/dev/efi_test access",
    [LOCKDOWN_KEXEC]             = "kexec of unsigned images",
    [LOCKDOWN_HIBERNATION]       = "hibernation",
    [LOCKDOWN_PCI_ACCESS]        = "direct PCI access",
    [LOCKDOWN_IOPORT]            = "raw io port access",
    [LOCKDOWN_MSR]               = "raw MSR access",
    [LOCKDOWN_ACPI_TABLES]       = "modifying ACPI tables",
    [LOCKDOWN_DEBUGFS]           = "debugfs access",
    [LOCKDOWN_BPF_WRITE_USER]    = "use of bpf to write user RAM",
    [LOCKDOWN_DBG_WRITE_KERNEL]  = "use of kgdb/kdb to write kernel RAM",

    // 机密性级别保护（防止读取内核数据）：
    [LOCKDOWN_KCORE]             = "/proc/kcore access",
    [LOCKDOWN_KPROBES]           = "use of kprobes",
    [LOCKDOWN_BPF_READ_KERNEL]   = "use of bpf to read kernel RAM",
    [LOCKDOWN_DBG_READ_KERNEL]   = "use of kgdb/kdb to read kernel RAM",
    [LOCKDOWN_PERF]              = "unsafe use of perf",
    [LOCKDOWN_TRACEFS]           = "use of tracefs",
    [LOCKDOWN_XFRM_SECRET]       = "xfrm SA secret",
};
```

### 21.4 Lockdown 的实现机制

`lockdown_is_locked_down()` 函数（`security/lockdown/lockdown.c:59-73`）是核心检查接口：

```c
static int lockdown_is_locked_down(enum lockdown_reason what)
{
    if (WARN(what >= LOCKDOWN_CONFIDENTIALITY_MAX,
             "Invalid lockdown reason"))
        return -EPERM;

    if (kernel_locked_down >= what) {
        if (lockdown_reasons[what])
            pr_notice_ratelimited(
                "Lockdown: %s: %s is restricted; "
                "see man kernel_lockdown.7\n",
                current->comm, lockdown_reasons[what]);
        return -EPERM;
    }

    return 0;
}
```

该函数注册为 LSM hook `locked_down`，内核各子系统在执行敏感操作前调用 `security_locked_down(reason)` 进行检查。

**Hook 注册**（`security/lockdown/lockdown.c:75-77`）：

```c
static struct security_hook_list lockdown_hooks[] __ro_after_init = {
    LSM_HOOK_INIT(locked_down, lockdown_is_locked_down),
};
```

注意 `__ro_after_init` 修饰：hook 列表在初始化后变为只读，防止攻击者修改 hook 指针绕过 lockdown。

### 21.5 Lockdown 的激活方式

```
激活方式 1：内核命令行
  lockdown=integrity
  lockdown=confidentiality

激活方式 2：编译配置
  CONFIG_LOCK_DOWN_KERNEL_FORCE_INTEGRITY=y
  CONFIG_LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY=y

激活方式 3：运行时写 securityfs 接口
  echo "integrity" > /sys/kernel/security/lockdown
  (只能从低级别升级到高级别，不可降级)

激活方式 4：Secure Boot 联动
  CONFIG_SECURITY_LOCKDOWN_LSM_EARLY=y 时，
  EFI 安全启动检测到签名验证成功会自动升级到 integrity 级别
```

**单向锁定原则**（`security/lockdown/lockdown.c:27-36`）：

```c
static int lock_kernel_down(const char *where, enum lockdown_reason level)
{
    if (kernel_locked_down >= level)
        return -EPERM;    // 已经在该级别或更高级别，拒绝（不能降级）

    kernel_locked_down = level;
    pr_notice("Kernel is locked down from %s; "
              "see man kernel_lockdown.7\n", where);
    return 0;
}
```

一旦进入 confidentiality 级别，无法通过任何接口降回 integrity 或 none 级别，这是一种不可逆的安全升级。

### 21.6 Lockdown 与 Secure Boot 的集成

在安全启动（UEFI Secure Boot）环境下，bootloader 会验证内核签名，内核进入后自动启用 lockdown，防止签名验证被绕过：

```
安全启动信任链：

  UEFI 固件 (根信任锚)
      |
      v (签名验证)
  Bootloader (GRUB 签名)
      |
      v (签名验证)
  内核镜像 (签名)
      |
      v (Lockdown 自动激活)
  运行时内核 (不允许加载未签名模块等)
      |
      v
  内核模块 (必须有效签名)
```

这形成了从固件到内核再到驱动的完整信任链，Lockdown 是链条末端的软件执行机制。

---

## 22. 内存加密：AMD SME/SEV 与 Intel TME

### 22.1 内存加密的威胁模型

传统操作系统安全假设硬件平台（内存、总线）是可信的，只防范软件层面的攻击。而内存加密技术面向的威胁模型更为严峻：

```
内存加密防御的威胁场景：

  场景 1: 冷启动攻击（Cold Boot Attack）
    攻击者物理接触服务器，快速冷冻内存条（液氮）
    取出 DIMM 后用专用设备读取内存内容
    获取加密密钥、私钥、用户数据等

  场景 2: DMA 攻击（恶意外设）
    恶意 PCIe 设备通过 DMA 读取物理内存
    即使有 IOMMU 保护也存在绕过风险

  场景 3: 不可信超级管理程序（Confidential Computing）
    云租户不信任 VMM/Hypervisor
    需要硬件保证 VM 内存不被 VMM 读取
    (AMD SEV/Intel TDX 的核心应用场景)
```

### 22.2 AMD SME（Secure Memory Encryption）

SME 是 AMD EPYC（Naples 及以后）系列 CPU 提供的内存透明加密技术：

**工作原理**：

```
物理内存访问路径（SME 启用后）：

  CPU Core
     |
     | 物理地址
     v
  内存控制器
     |       +------------------+
     |       |  AES-128 加密引擎 |
     |       |  (每次 cache line |
     |       |   传输时自动加解密)|
     |       +------------------+
     |
     v
  DRAM 颗粒（存储加密后内容）
```

**关键技术参数**：
- 加密算法：AES-128，XTS 模式
- 加密粒度：cache line（64 字节）
- 密钥：CPU 内部硬件随机数生成，每次启动不同
- 加密位（C-bit）：物理地址中有一个特定位标记该地址是否启用加密

**sme_me_mask（C-bit 掩码）**（`arch/x86/mm/mem_encrypt_amd.c:42-43`）：

```c
// arch/x86/mm/mem_encrypt_amd.c:42
u64 sme_me_mask __section(".data") = 0;
```

当 SME 启用时，`sme_me_mask` 被设置为对应物理地址位的掩码。内核通过 `__sme_set(paddr)` 和 `__sme_clr(paddr)` 宏设置/清除物理地址中的 C-bit，控制该页是否加密存储。

**启动期加密初始化**（`arch/x86/boot/startup/sme.c`）：

由于内核镜像在加载时是明文的，内核初始化阶段需要将镜像原地加密（Encrypt-in-Place）：

```c
// arch/x86/mm/mem_encrypt_amd.c:91-144
static void __init __sme_early_enc_dec(resource_size_t paddr,
                                       unsigned long size, bool enc)
{
    // 使用双缓冲方式避免数据损坏（AMD APM 要求）
    // 步骤：
    // 1. 建立源地址的非加密映射（只读）
    // 2. 建立目标地址的加密映射（可写）
    // 3. 通过临时缓冲区 sme_early_buffer 逐段转换
    // 4. 解除临时映射
}
```

### 22.3 AMD SEV（Secure Encrypted Virtualization）

SEV 在 SME 基础上扩展，为虚拟机提供独立的加密密钥，对 Hypervisor 也不透明：

```
+===========================================================+
|                    AMD SEV 架构层次                        |
+===========================================================+
|                                                           |
|  SEV（基础）:                                             |
|    每个 VM 独立密钥（ASP 管理）                           |
|    VM 内存对 Hypervisor 不可读                            |
|    但 VM 寄存器对 Hypervisor 可见                         |
|                                                           |
|  SEV-ES（Encrypted State）:                               |
|    在 SEV 基础上，VM 寄存器状态也加密                     |
|    VM exit 时通过 VMSA 加密保存 CPU 状态                  |
|    Hypervisor 无法读取 vCPU 寄存器                        |
|                                                           |
|  SEV-SNP（Secure Nested Paging）:                         |
|    在 SEV-ES 基础上，增加内存完整性保护                   |
|    反向映射表（RMP）保证每个物理页只属于一个 VM           |
|    防止 Hypervisor 的内存重映射攻击                       |
|                                                           |
+===========================================================+
```

**sev_status 变量**（`arch/x86/mm/mem_encrypt_amd.c:44`）：

```c
u64 sev_status __section(".data") = 0;
```

内核通过 `cc_platform_has()` 函数查询当前运行的机密计算特性，例如：
- `CC_ATTR_GUEST_SEV_SNP` — 是否在 SEV-SNP 环境中运行
- `CC_ATTR_HOST_MEM_ENCRYPT` — 宿主机是否启用内存加密
- `CC_ATTR_HOST_SEV_SNP` — 宿主机是否提供 SEV-SNP 功能

### 22.4 Intel TME（Total Memory Encryption）

Intel 的内存加密方案 TME 由 `arch/x86/kernel/cpu/intel.c` 在 CPU 初始化时检测：

```c
// arch/x86/kernel/cpu/intel.c:149-184

#define MSR_IA32_TME_ACTIVATE    0x982   // TME 激活控制 MSR

/* TME_ACTIVATE MSR 位域定义 */
#define TME_ACTIVATE_LOCKED(x)    (x & 0x1)       // bit 0: BIOS 已锁定配置
#define TME_ACTIVATE_ENABLED(x)   (x & 0x2)       // bit 1: TME 已启用
#define TME_ACTIVATE_KEYID_BITS(x) ((x >> 32) & 0xf) // bits 35:32: 密钥 ID 位数

static void detect_tme_early(struct cpuinfo_x86 *c)
{
    u64 tme_activate;
    int keyid_bits;

    rdmsrq(MSR_IA32_TME_ACTIVATE, tme_activate);

    if (!TME_ACTIVATE_LOCKED(tme_activate) || !TME_ACTIVATE_ENABLED(tme_activate)) {
        pr_info_once("x86/tme: not enabled by BIOS\n");
        clear_cpu_cap(c, X86_FEATURE_TME);
        return;
    }
    pr_info_once("x86/tme: enabled by BIOS\n");

    keyid_bits = TME_ACTIVATE_KEYID_BITS(tme_activate);
    if (!keyid_bits)
        return;

    /* MKTME 激活：KeyID 位从物理地址高位借用，降低有效物理地址空间 */
    c->x86_phys_bits -= keyid_bits;
    pr_info_once("x86/mktme: BIOS enabled: x86_phys_bits reduced by %d\n",
                 keyid_bits);
}
```

**TME 与 MKTME 的区别**：

```
TME（Total Memory Encryption）：
  单一密钥，加密所有内存
  对软件完全透明（只需 BIOS 启用）
  保护范围：DRAM 总线和内存条上的数据

MKTME（Multi-Key TME）：
  多密钥，每个内存区域/虚拟机可使用独立密钥
  密钥 ID 嵌入物理地址高位（KeyID bits）
  支持细粒度的内存隔离
  Intel TDX（Trust Domain Extensions）依赖 MKTME
```

### 22.5 SME/SEV/TME 对比

```
+==================+==============+==============+==============+
| 特性              | AMD SME      | AMD SEV-SNP  | Intel TME    |
+==================+==============+==============+==============+
| 保护对象          | 主机内存     | 虚拟机内存   | 主机内存     |
| 密钥数量          | 单密钥       | 每 VM 独立键 | 单/多密钥    |
| Hypervisor 可见   | 是（宿主机） | 否           | 是（宿主机） |
| 内存完整性        | 无           | RMP 保护     | 无           |
| 寄存器加密        | 无           | SEV-ES/SNP   | 无           |
| 典型应用          | 防冷启动攻击 | 机密计算     | 防冷启动攻击 |
| 软件感知需求      | 最小（透明） | 需要 SNP 驱动| 透明         |
+==================+==============+==============+==============+
```

---

## 23. 综合防御架构与未来趋势

### 23.1 防御层次的协同效应

安全加固机制并非孤立存在，而是形成多层防御体系，各层次相互补充：

```
+====================================================================+
|                    攻击阶段与防御层次对应关系                       |
+====================================================================+

攻击阶段 1: 漏洞触发
  防御: FORTIFY_SOURCE（阻止溢出执行到达内存）
        UBSAN（阻止整数溢出导致错误计算）
        HARDENED_USERCOPY（防止用户数据跨界复制）

攻击阶段 2: 信息泄露（绕过 KASLR）
  防御: KASLR（增加爆破难度）
        kptr_restrict（屏蔽 %pK 格式的内核地址）
        dmesg_restrict（限制 dmesg 读取）
        KPTI（Meltdown 泄露通道封堵）
        UMIP（防止通过敏感指令获取内核地址）

攻击阶段 3: 内存操控
  防御: SLAB_FREELIST_RANDOM（堆布局不可预测）
        SLAB_FREELIST_HARDENED（freelist 指针混淆）
        INIT_ON_FREE（清除已释放内存）
        KASAN/KFENCE（检测越界/UAF）

攻击阶段 4: 控制流劫持
  防御: SMEP（阻止跳转用户空间代码执行）
        CFI/KCFI/FineIBT（间接调用类型检查）
        Shadow Call Stack（保护返回地址）
        RANDSTRUCT（混淆结构体偏移）
        Stack Canary（检测栈溢出）
        VMAP_STACK（栈溢出不影响相邻内存）

攻击阶段 5: 权限提升
  防御: ro_after_init（cred/安全策略变量不可修改）
        STRICT_KERNEL_RWX（代码段只读）
        Lockdown（root 权限受限）
        CR4 固定（SMEP/SMAP 不可被软件关闭）

攻击阶段 6: 侧信道泄露
  防御: Retpoline/EIBRS（Spectre v2）
        KPTI（Meltdown）
        IBPB/STIBP（跨进程/跨 SMT 污染）
        VERW（MDS/TAA/RFDS 缓冲区清空）
```

### 23.2 Rust for Linux 的安全意义

`CONFIG_RUST` 引入了 Rust 语言支持，允许用 Rust 编写内核模块和子系统代码。Rust 在语言级别消灭了整类内存安全问题：

```
Rust 内存安全保证（编译时强制）：

  所有权系统（Ownership）:
    每个值只有一个所有者，避免 double-free

  借用检查器（Borrow Checker）:
    不可变引用可以多个共存，可变引用只能有一个
    从根源上阻止数据竞争和 use-after-free

  生命周期系统（Lifetimes）:
    引用不能比被引用的对象活得更长
    消除悬空指针

  无空指针（No Null Pointer Dereference）:
    Option<T> 强制显式处理空值

Rust 不能防御的问题：
  unsafe 块中的内存操作（类似 C）
  逻辑错误（业务逻辑 bug）
  side-channel 攻击
```

Rust 代码目前（6.x 内核）主要覆盖驱动程序框架、文件系统等模块，核心内存管理和 arch 代码仍为 C。

### 23.3 eBPF 的安全挑战

eBPF（extended Berkeley Packet Filter）是内核中的可编程子系统，允许用户（需要 `CAP_BPF` 或 `CAP_SYS_ADMIN`）在内核中安全地执行用户定义的程序。然而 eBPF 也带来了新的攻击面：

```
eBPF 安全相关的加固点：

  验证器（Verifier）安全性:
    eBPF 程序在加载时由 verifier 静态分析
    历史上 verifier 多次存在漏洞，导致权限提升

  JIT 生成代码的 CFI 问题:
    eBPF JIT 生成的代码需要绕过 KCFI
    内核专门为 BPF JIT 代码预留 CFI 类型哈希:
    kernel/cfi.c:39-43
      DEFINE_CFI_TYPE(cfi_bpf_hash, __bpf_prog_runX);
      DEFINE_CFI_TYPE(cfi_bpf_subprog_hash, __bpf_callback_fn);

  Spectre 缓解:
    unprivileged eBPF 与 eIBRS 的兼容性问题
    arch/x86/kernel/cpu/bugs.c:1659:
      SPECTRE_V2_EIBRS_EBPF_MSG：警告潜在风险

  Lockdown 与 eBPF:
    confidentiality 级别下禁止读取内核内存的 BPF 程序
    LOCKDOWN_BPF_READ_KERNEL/BPF_WRITE_USER
```

### 23.4 机密计算（Confidential Computing）趋势

机密计算是将内存加密推向云环境的重要趋势，旨在让租户在不信任云服务商的情况下运行敏感工作负载：

```
机密计算技术栈：

  硬件层:
    AMD SEV-SNP（Secure Nested Paging）
    Intel TDX（Trust Domain Extensions，依赖 MKTME）
    ARM CCA（Confidential Compute Architecture）

  固件/Hypervisor 层:
    OVMF/SEABIOS 的 SEV-SNP 支持
    KVM 的 TDX/SEV 模块（arch/x86/kvm/）

  内核层:
    cc_platform 抽象层（include/linux/cc_platform.h）
    cc_platform_has() 统一查询机密计算特性
    SEV 内存共享协议（DMA 到共享内存区域）
    TDX guest 支持（arch/x86/coco/tdx/）

  用户态层:
    远程证明（Remote Attestation）接口
    机密容器（Kata Containers with SNP/TDX）
```

### 23.5 硬件辅助安全的发展路线图

```
x86 安全特性时间线：

  2012: Intel Ivy Bridge - SMEP
  2014: Intel Broadwell  - SMAP
  2016: AMD Naples EPYC  - SME/SEV
  2018: Intel Ice Lake   - CET (Shadow Stack)
        Intel Ice Lake   - Intel TME
  2019: AMD Rome EPYC    - SEV-ES
  2020: Intel Tiger Lake - CET (IBT)，eIBRS
  2021: AMD Milan EPYC   - SEV-SNP
  2023: Intel Sapphire   - TDX（生产级）
        Rapids
  2024: AMD Genoa+       - SEV-SNP 增强
        Intel Granite    - FRED（Flexible Return
        Rapids             and Event Delivery）

FRED（Flexible Return and Event Delivery）:
  替代传统的 IRET/SYSCALL 机制
  在模式切换时硬件自动保存/恢复影子栈指针
  消除现有 SYSCALL 路径的多个安全复杂性
```

---

## 参考源码路径索引

| 文件路径 | 内容 |
|---|---|
| `arch/x86/boot/compressed/kaslr.c` | 启动期物理地址 KASLR 实现 |
| `arch/x86/boot/startup/sme.c` | SME 早期启动支持 |
| `arch/x86/mm/kaslr.c` | KASLR 内存区域随机化实现 |
| `arch/x86/mm/pti.c` | KPTI 实现（双页表隔离） |
| `arch/x86/mm/fault.c` | SMEP/SMAP 错误检测与处理 |
| `arch/x86/mm/mem_encrypt_amd.c` | AMD SME/SEV 内存加密 |
| `arch/x86/mm/mem_encrypt.c` | 内存加密通用接口 |
| `arch/x86/kernel/cpu/common.c` | SMEP/SMAP/UMIP 初始化 |
| `arch/x86/kernel/cpu/bugs.c` | Spectre/Meltdown 全系列缓解 |
| `arch/x86/kernel/cpu/intel.c` | Intel TME 检测 |
| `arch/x86/kernel/cfi.c` | x86 CFI（KCFI/FineIBT）处理 |
| `arch/x86/Kconfig` | x86 加固相关 Kconfig 定义 |
| `arch/x86/include/asm/stackprotector.h` | x86 Stack Canary per-CPU 实现 |
| `kernel/cfi.c` | CFI 通用错误报告、模块集成 |
| `kernel/kcsan/core.c` | KCSAN 核心运行时（数据竞争检测） |
| `kernel/panic.c` | panic/oops/WARN/__stack_chk_fail |
| `kernel/fork.c` | VMAP_STACK 分配实现 |
| `kernel/configs/hardening.config` | 官方推荐加固配置集 |
| `mm/kasan/shadow.c` | KASAN shadow memory 核心 |
| `mm/kasan/common.c` | KASAN 公共代码 |
| `mm/kasan/generic.c` | Generic KASAN 检查逻辑 |
| `mm/kasan/quarantine.c` | KASAN 隔离区（UAF 检测） |
| `mm/kasan/report.c` | KASAN 错误报告 |
| `mm/kasan/init.c` | KASAN 初始化 |
| `mm/usercopy.c` | HARDENED_USERCOPY 实现 |
| `mm/Kconfig` | 堆防护相关 Kconfig |
| `include/linux/kasan.h` | KASAN 对外接口 |
| `include/linux/fortify-string.h` | FORTIFY_SOURCE 实现 |
| `include/linux/stackprotector.h` | Stack Canary 生成 |
| `include/linux/cache.h` | `__ro_after_init` 定义 |
| `include/linux/security.h` | lockdown_reason 枚举定义 |
| `include/linux/ubsan.h` | UBSAN 接口 |
| `include/linux/cc_platform.h` | 机密计算平台抽象接口 |
| `lib/ubsan.c` | UBSAN 错误报告实现 |
| `security/lockdown/lockdown.c` | Lockdown LSM 实现 |
| `security/security.c` | lockdown_reasons 数组定义 |
| `scripts/gcc-plugins/randomize_layout_plugin.c` | RANDSTRUCT GCC 插件 |
| `arch/arm64/kernel/irq.c` | ARM64 Shadow Call Stack |

---

*由 Claude Code 分析生成*

# Linux kdump 与 kexec 机制深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`kernel/kexec_core.c` | `kernel/crash_core.c` | `include/linux/kexec.h` | `kernel/panic.c`
> 内核版本：Linux 6.x（master 分支）

---

## 目录

1. [kexec 机制概述](#1-kexec-机制概述)
2. [kimage 核心数据结构](#2-kimage-核心数据结构)
3. [kexec_load 系统调用路径](#3-kexec_load-系统调用路径)
4. [页面收集与控制页管理](#4-页面收集与控制页管理)
5. [x86-64 kexec 汇编跳转](#5-x86-64-kexec-汇编跳转)
6. [ELF kexec_file_load 与签名验证](#6-elf-kexec_file_load-与签名验证)
7. [kdump 架构总览](#7-kdump-架构总览)
8. [crashkernel 内存预留](#8-crashkernel-内存预留)
9. [ELF core header 构建](#9-elf-core-header-构建)
10. [/proc/vmcore 接口](#10-procvmcore-接口)
11. [NMI shootdown 机制](#11-nmi-shootdown-机制)
12. [crash dump 分析工具](#12-crash-dump-分析工具)
13. [kdump 多架构实现](#13-kdump-多架构实现)
14. [makedumpfile 内存过滤](#14-makedumpfile-内存过滤)
15. [panic 处理完整路径](#15-panic-处理完整路径)
16. [pstore 持久化存储](#16-pstore-持久化存储)
17. [关键文件索引](#17-关键文件索引)

---

## 1. kexec 机制概述

kexec（kernel execute）是 Linux 内核自 2.6.13 引入的机制，允许从当前运行的内核直接引导启动另一个内核，**完全绕过 BIOS/UEFI 固件初始化**，实现快速热重启。

### 核心价值

| 场景 | 传统重启 | kexec 重启 |
|------|----------|-----------|
| 服务器重启时间 | 3～10 分钟 | 10～30 秒 |
| BIOS POST 阶段 | 必须执行 | 完全跳过 |
| 内存自检 | 完整执行 | 跳过 |
| kdump 支持 | 无 | 原生支持 |

### kexec 的两种使用场景

```
场景一：快速重启（kexec -l）
  用户态工具加载新内核 → kexec -e 触发跳转 → 新内核启动

场景二：kdump（kexec --load-panic）
  预加载 crash 内核 → 系统崩溃触发 panic() → 自动跳转到 crash 内核
```

kexec 的整体架构分为三个层次：

```
+-------------------------------------------------------+
|          用户空间：kexec-tools / makedumpfile          |
|   kexec -l vmlinuz --initrd=initrd.img --reuse-cmdline |
+-------------------------------------------------------+
            | 系统调用 sys_kexec_load / sys_kexec_file_load
+-------------------------------------------------------+
|         内核：kexec_core.c / crash_core.c              |
|   加载段、分配控制页、构建 ELF 头、管理 kimage          |
+-------------------------------------------------------+
            | 机器相关接口 machine_kexec()
+-------------------------------------------------------+
|         架构层：arch/x86/kernel/machine_kexec_64.c     |
|   relocate_kernel_64.S 汇编完成最终跳转                |
+-------------------------------------------------------+
```

---

## 2. kimage 核心数据结构

`struct kimage` 是 kexec 机制的中枢数据结构，封装了新内核镜像的所有信息。定义于 `include/linux/kexec.h:339`。

### 2.1 结构体全貌

```c
/* include/linux/kexec.h:339 */
struct kimage {
    kimage_entry_t head;           /* 间接列表头指针 */
    kimage_entry_t *entry;         /* 当前写入位置 */
    kimage_entry_t *last_entry;    /* 当前页末尾 */

    unsigned long start;           /* 新内核入口地址 */
    struct page *control_code_page;/* 控制代码页（relocate_kernel） */
    struct page *swap_page;        /* 页面交换临时页 */
    void *vmcoreinfo_data_copy;    /* vmcoreinfo 在 crash 内存中的副本 */

    unsigned long nr_segments;
    struct kexec_segment segment[KEXEC_SEGMENT_MAX]; /* 最多 16 个段 */
    struct page *segment_cma[KEXEC_SEGMENT_MAX];     /* CMA 支持 */

    struct list_head control_pages;  /* 控制页链表 */
    struct list_head dest_pages;     /* 目标页链表 */
    struct list_head unusable_pages; /* 不可用页链表 */

    unsigned long control_page;      /* crash 内核控制页起始地址 */

    unsigned int type : 1;           /* KEXEC_TYPE_DEFAULT / KEXEC_TYPE_CRASH */
    unsigned int preserve_context : 1;
    unsigned int file_mode : 1;      /* kexec_file_load 模式 */
    unsigned int hotplug_support : 1;/* CPU 热插拔支持 */
    unsigned int no_cma : 1;

    /* kexec_file_load 专用字段 */
    void *kernel_buf;
    unsigned long kernel_buf_len;
    void *initrd_buf;
    char *cmdline_buf;
    const struct kexec_file_ops *fops;/* 文件操作集 */
    void *image_loader_data;
    struct purgatory_info purgatory_info;

    /* ELF 核心头 */
    void *elf_headers;
    unsigned long elf_headers_sz;
    unsigned long elf_load_addr;

    /* dm-crypt 密钥 */
    unsigned long dm_crypt_keys_addr;
    unsigned long dm_crypt_keys_sz;
};
```

### 2.2 间接页表（indirection list）

kimage 使用链式间接页表描述源页到目标页的映射关系。`kimage_entry_t` 本质上是 `unsigned long`，低 4 位是标志位（`include/linux/kexec.h:5-14`）：

```
kimage_entry_t 低位标志：
  bit 0: IND_DESTINATION  — 后续为目标地址
  bit 1: IND_INDIRECTION  — 跳转到下一个间接页
  bit 2: IND_DONE         — 列表结束
  bit 3: IND_SOURCE       — 源页地址
```

间接列表结构图：

```
head ──→ [page0 entries]
          ┌─────────────────────────┐
          │ dst_addr | IND_DESTINATION │  目标地址
          │ src_addr | IND_SOURCE      │  源页地址
          │ dst_addr | IND_DESTINATION │
          │ src_addr | IND_SOURCE      │
          │ next_page| IND_INDIRECTION │──→ [page1 entries]
          └─────────────────────────┘         │...
                                              │ 0 | IND_DONE
```

`relocate_kernel_64.S` 的 `swap_pages` 函数会遍历这张表，将源页内容复制到目标页，实现新内核段的就位。

### 2.3 kexec_segment 结构

```c
/* include/linux/kexec.h:88 */
struct kexec_segment {
    union {
        void __user *buf;  /* kexec_load: 用户空间缓冲区 */
        void *kbuf;        /* kexec_file_load: 内核空间缓冲区 */
    };
    size_t bufsz;          /* 缓冲区大小 */
    unsigned long mem;     /* 目标物理地址 */
    size_t memsz;          /* 目标内存大小（可大于 bufsz，差值清零） */
};
```

段的内存大于数据大小时，多余部分在加载时被清零——这是 BSS 段处理的基础。

---

## 3. kexec_load 系统调用路径

### 3.1 系统调用入口

```c
/* kernel/kexec.c:242 */
SYSCALL_DEFINE4(kexec_load,
    unsigned long, entry,        /* 新内核入口物理地址 */
    unsigned long, nr_segments,  /* 段数量 */
    struct kexec_segment __user *, segments, /* 段描述符数组 */
    unsigned long, flags)        /* KEXEC_ON_CRASH 等 */
```

完整调用链：

```
sys_kexec_load()
  └─ kexec_load_check()          — 权限、LSM、lockdown 检查
       ├─ kexec_load_permitted()  — CAP_SYS_BOOT 或 CAP_SYS_ADMIN
       ├─ security_kernel_load_data(LOADING_KEXEC_IMAGE)
       └─ security_locked_down(LOCKDOWN_KEXEC)
  └─ do_kexec_load()
       ├─ kexec_trylock()         — 串行化，防止并发加载
       ├─ kimage_alloc_init()     — 分配并初始化 kimage
       │    ├─ do_kimage_alloc_init()
       │    ├─ sanity_check_segment_list()
       │    ├─ kimage_alloc_control_pages()  — 控制页
       │    └─ kimage_alloc_control_pages()  — swap 页
       ├─ machine_kexec_prepare() — 架构相关准备
       ├─ kimage_crash_copy_vmcoreinfo() — 复制 vmcoreinfo
       ├─ kimage_load_segment() × N — 加载各段
       ├─ kimage_terminate()     — 写入 IND_DONE
       ├─ machine_kexec_post_load()
       └─ xchg(dest_image, image) — 原子安装新镜像
```

### 3.2 权限检查（kexec_load_check）

```c
/* kernel/kexec.c:202 */
static inline int kexec_load_check(unsigned long nr_segments,
                                   unsigned long flags)
{
    int image_type = (flags & KEXEC_ON_CRASH) ?
                     KEXEC_TYPE_CRASH : KEXEC_TYPE_DEFAULT;

    /* 需要 CAP_SYS_BOOT 权限 */
    if (!kexec_load_permitted(image_type))
        return -EPERM;

    /* LSM（SELinux/AppArmor）可以拒绝 */
    result = security_kernel_load_data(LOADING_KEXEC_IMAGE, false);

    /* Secure Boot lockdown 下禁止 kexec */
    result = security_locked_down(LOCKDOWN_KEXEC);

    /* 最多 KEXEC_SEGMENT_MAX（16）个段 */
    if (nr_segments > KEXEC_SEGMENT_MAX)
        return -EINVAL;
}
```

安全锁定（Secure Boot + lockdown）时，`security_locked_down(LOCKDOWN_KEXEC)` 会直接返回 `-EPERM`，这是为了防止通过 kexec 加载未签名内核绕过安全启动链。

### 3.3 do_kexec_load 核心逻辑

```c
/* kernel/kexec.c:91 */
static int do_kexec_load(unsigned long entry, unsigned long nr_segments,
                         struct kexec_segment *segments, unsigned long flags)
{
    /* 选择目标槽位：普通镜像或 crash 镜像 */
    if (flags & KEXEC_ON_CRASH) {
        dest_image = &kexec_crash_image;
        if (kexec_crash_image)
            arch_kexec_unprotect_crashkres(); /* 解除写保护 */
    } else
        dest_image = &kexec_image;

    /* nr_segments == 0 表示卸载镜像 */
    if (nr_segments == 0) {
        kimage_free(xchg(dest_image, NULL));
        goto out_unlock;
    }

    ret = kimage_alloc_init(&image, entry, nr_segments, segments, flags);
    ret = machine_kexec_prepare(image);

    /* 必须在 machine_kexec_prepare 之后复制 vmcoreinfo */
    ret = kimage_crash_copy_vmcoreinfo(image);

    /* 逐段加载 */
    for (i = 0; i < nr_segments; i++) {
        ret = kimage_load_segment(image, i);
    }

    kimage_terminate(image); /* 写入 IND_DONE */

    /* 原子替换：旧镜像 → 新镜像 */
    image = xchg(dest_image, image);

    /* crash 镜像加写保护 */
    if ((flags & KEXEC_ON_CRASH) && kexec_crash_image)
        arch_kexec_protect_crashkres();
}
```

注意 `xchg(dest_image, image)` 这一原子操作：它将新镜像安装到全局指针，同时取回旧镜像（随后释放）。在 SMP 环境下这是安全的，因为整个过程在 `kexec_lock` 保护下运行。

---

## 4. 页面收集与控制页管理

### 4.1 kimage_alloc_control_pages

控制页（control page）包含 `relocate_kernel` 代码，必须在物理上连续且可执行。

```c
/* kernel/kexec_core.c:465 */
struct page *kimage_alloc_control_pages(struct kimage *image,
                                         unsigned int order)
{
    switch (image->type) {
    case KEXEC_TYPE_DEFAULT:
        pages = kimage_alloc_normal_control_pages(image, order);
        break;
    case KEXEC_TYPE_CRASH:
        pages = kimage_alloc_crash_control_pages(image, order);
        break;
    }
    return pages;
}
```

两种类型的区别：

```
普通 kexec（KEXEC_TYPE_DEFAULT）：
  从系统内存中分配，要求页不与任何段目标地址冲突
  → kimage_alloc_normal_control_pages()

kdump（KEXEC_TYPE_CRASH）：
  必须从 crashkernel= 预留区分配
  image->control_page 从 crashk_res.start 开始单调递增
  → kimage_alloc_crash_control_pages()
```

### 4.2 普通控制页分配策略

```c
/* kernel/kexec_core.c:~420 */
static struct page *kimage_alloc_normal_control_pages(struct kimage *image,
                                                       unsigned int order)
{
    /* 策略：分配后检查是否与目标段冲突。
     * 若冲突，将该页放入 unusable_pages，重试。
     * 避免控制代码被自身的页面复制操作覆盖。
     */
    do {
        pages = alloc_pages(KEXEC_CONTROL_MEMORY_GFP, order);
        if (!pages)
            return NULL;
        if (kimage_is_destination_range(image,
                page_to_phys(pages),
                page_to_phys(pages) + (PAGE_SIZE << order))) {
            /* 与目标冲突，放弃此页 */
            list_add(&pages->lru, &image->unusable_pages);
            pages = NULL;
        }
    } while (!pages);
    list_add(&pages->lru, &image->control_pages);
    return pages;
}
```

### 4.3 页面加载（kimage_load_segment）

```
kimage_load_segment(image, segment_idx)
  ├─ kimage_set_destination()    — 写入 IND_DESTINATION 条目
  └─ kimage_load_one_page()      — 逐页：
       ├─ 从用户空间 copy_from_user 或直接引用内核页
       ├─ kimage_add_page()      — 写入 IND_SOURCE 条目
       └─ kexec_flush_icache_page() — 刷新 I-cache（ARM 等需要）
```

段数据的传输示意：

```
用户空间 segment.buf
    │  copy_from_user
    ▼
内核临时页（kimage 分配）
    │  IND_SOURCE 记录物理地址
    ▼
间接列表（head → ... → IND_DONE）
    │  relocate_kernel 的 swap_pages 遍历执行
    ▼
目标物理地址（segment.mem）
```

### 4.4 kimage_terminate

```c
/* kernel/kexec_core.c */
static void kimage_terminate(struct kimage *image)
{
    if (*image->entry != 0)
        image->entry++;
    *image->entry = IND_DONE;  /* 标记列表结束 */
}
```

---

## 5. x86-64 kexec 汇编跳转

`arch/x86/kernel/relocate_kernel_64.S` 是整个 kexec 机制的最关键汇编代码，负责完成新内核的最终就位和跳转。它被复制到控制页中执行，因此必须是位置无关代码（PIC）。

### 5.1 函数签名与参数

```asm
/* arch/x86/kernel/relocate_kernel_64.S:62 */
SYM_CODE_START_NOALIGN(relocate_kernel)
    /*
     * %rdi — indirection_page（间接列表物理地址）
     * %rsi — pa_control_page（控制页物理地址）
     * %rdx — start address（新内核入口地址）
     * %rcx — flags: RELOC_KERNEL_*
     */
```

### 5.2 执行流程

```
relocate_kernel() 被调用
    │
    ├─ 保存 caller 寄存器：pushq %rbx/%rbp/%r12-r15 + pushf
    │
    ├─ 清空 GDT/IDT：lidt/lgdt 零长度描述符
    │    目的：防止旧 IDT/GDT 被新内核覆盖时产生问题
    │
    ├─ 切换到恒等映射页表（identity mapping）
    │    movq kexec_pa_table_page(%rip), %r9
    │    movq %r9, %cr3
    │
    ├─ 禁用 CR4.PGE（全局页）和 CR4.LASS
    │    确保恒等映射 RWX 权限
    │
    ├─ 保存 %rsp / CR0 / CR3 / CR4（用于 KEXEC_PRESERVE_CONTEXT 返回）
    │
    ├─ 设置新栈：lea PAGE_SIZE(%rsi), %rsp
    │    控制页末尾作为临时栈
    │
    └─ jmp identity_mapped    — 跳转到恒等映射地址执行
```

### 5.3 identity_mapped 函数

```asm
/* arch/x86/kernel/relocate_kernel_64.S:129 */
SYM_CODE_START_LOCAL_NOALIGN(identity_mapped)
    /* 清除 CR4.CET（绕过写保护） */
    movq %cr4, %rax
    andq $~(X86_CR4_CET), %rax
    movq %rax, %cr4

    /* 设置已知 CR0 状态 */
    movq %cr0, %rax
    andq $~(X86_CR0_AM | X86_CR0_WP | X86_CR0_TS | X86_CR0_EM), %rax
    orl  $(X86_CR0_PG | X86_CR0_PE), %eax
    movq %rax, %cr0

    /* 设置 CR4：保留 PAE + LA57（5级页表） */
    andl $(X86_CR4_PAE | X86_CR4_LA57), %r13d
    movq %r13, %cr4

    /* 刷新 TLB */
    movq %r9, %cr3

    /* 可选：WBINVD（SME/内存加密场景） */
    testb $RELOC_KERNEL_CACHE_INCOHERENT, %r11b
    jz .Lnowbinvd
    wbinvd
.Lnowbinvd:

    /* 核心：遍历间接列表复制页面 */
    call swap_pages

    /* 清零所有寄存器（新内核期望干净状态） */
    xorl %eax, %eax
    xorl %ebx, %ebx
    ... /* 所有通用寄存器 */

    /* 跳转到新内核入口！ */
    jmp *(%rsp)   /* start address 在栈顶 */
```

### 5.4 关键设计：控制页自保护

控制页必须在整个复制过程中保持完整，不能被 swap_pages 覆盖。这由两个机制保证：

1. **分配时排除**：`kimage_alloc_normal_control_pages` 反复重试，直到分配到不与任何目标段重叠的页
2. **IND_INDIRECTION 优先**：间接列表本身的页（不含控制页）会被标记为无法重用

```
控制页布局（4KB）：
┌──────────────────────────────┐  ← kexec_pa_control_page
│  .data..relocate_kernel       │  saved_rsp, saved_cr*, kexec_va_*
│  .text..relocate_kernel       │  relocate_kernel() 代码
│  identity_mapped()            │  swap_pages() 代码
│  ···                          │
├──────────────────────────────┤  ← PAGE_SIZE - 栈帧
│  临时栈（向下增长）            │
└──────────────────────────────┘  ← PAGE_SIZE
```

### 5.5 swap_pages 页面置换算法

当新内核的段地址与当前内核的某些页重叠时（自引用问题），不能简单 memcpy，需要三路交换。swap_page（kimage 中分配的一个额外页）作为临时缓冲区：

```
问题示例：
  当前内核页 A → 新内核想放到地址 X（当前是页 B）
  新内核页 B → 新内核想放到地址 Y（当前是页 A）
  直接复制会导致 A 被覆盖

swap_pages 使用三路交换：
  1. A → swap_page
  2. B → 地址 X（原 A 的位置）
  3. swap_page → 地址 Y
```

---

## 6. ELF kexec_file_load 与签名验证

`kexec_file_load`（系统调用号 320）是 kexec 的现代化接口，由内核直接解析 ELF 格式内核镜像，取代了用户态工具自行解析。

### 6.1 kexec_file_ops 接口

```c
/* include/linux/kexec.h:148 */
struct kexec_file_ops {
    kexec_probe_t    *probe;       /* 探测：是否能处理此格式 */
    kexec_load_t     *load;        /* 加载：解析并准备段 */
    kexec_cleanup_t  *cleanup;     /* 清理：释放加载器私有数据 */
#ifdef CONFIG_KEXEC_SIG
    kexec_verify_sig_t *verify_sig;/* 验证签名 */
#endif
};

extern const struct kexec_file_ops * const kexec_file_loaders[];
```

加载器数组 `kexec_file_loaders[]` 按优先级排列，`kexec_image_probe_default` 逐一调用 `.probe()` 找到合适的加载器。

### 6.2 purgatory 中间层

purgatory 是 kexec_file 模式下一个微型汇编 stub，插入在旧内核和新内核之间执行：

```
旧内核 machine_kexec()
    │
    ▼  跳转
purgatory（嵌入在控制页）
    ├─ SHA256 校验新内核段完整性
    ├─ 打印调试信息（可选）
    └─ 跳转到新内核入口
```

purgatory 以 ELF 对象形式链接到内核（`kernel/purgatory.c`），通过 `kexec_load_purgatory()` 完成重定位并注入控制页。

```c
/* include/linux/kexec.h:116 */
struct purgatory_info {
    const Elf_Ehdr *ehdr;    /* purgatory ELF 头（只读） */
    Elf_Shdr *sechdrs;       /* 临时可修改节头（用于重定位） */
    void *purgatory_buf;     /* 临时可修改 purgatory 副本 */
};
```

### 6.3 签名验证（CONFIG_KEXEC_SIG）

```c
/* include/linux/kexec.h:143 */
#ifdef CONFIG_KEXEC_SIG
typedef int (kexec_verify_sig_t)(const char *kernel_buf,
                                 unsigned long kernel_len);
#endif
```

签名验证的两种模式：

**PE 签名（UEFI Secure Boot）**：
```
kexec_kernel_verify_pe_sig()
  → 解析 PE/COFF 签名表
  → verify_pkcs7_signature()
  → 与内核内置证书链核对
```

**IMA 度量**：
```
CONFIG_IMA_KEXEC：
  kimage->ima_buffer — IMA 度量日志随 kexec 传递给新内核
  新内核可继续扩展度量链
```

当 `CONFIG_KEXEC_SIG_FORCE=y` 时，签名验证失败直接阻止加载；否则只是警告。

---

## 7. kdump 架构总览

kdump 是基于 kexec 的内核转储机制。系统正常运行时预先加载一个轻量级"crash 内核"，当主内核崩溃时自动跳转执行，在不破坏崩溃现场的前提下将内存转储为 ELF 文件（`/proc/vmcore`）。

### 7.1 整体工作流程

```
┌─────────────────────────────────────────────────────────┐
│                    系统启动阶段                           │
│  cmdline: crashkernel=256M                               │
│  memblock_reserve() 预留物理内存                          │
│  crash 内核区域：crashk_res                              │
└───────────────────────────────┬─────────────────────────┘
                                │ 系统正常运行
                                ▼
┌─────────────────────────────────────────────────────────┐
│   用户态：kexec -p /boot/vmlinuz --append="..."          │
│   系统调用 kexec_load(KEXEC_ON_CRASH)                   │
│   将 crash 内核加载到 crashk_res 区域                    │
│   全局指针 kexec_crash_image 指向 kimage                 │
└───────────────────────────────┬─────────────────────────┘
                                │ 系统崩溃
                                ▼
┌─────────────────────────────────────────────────────────┐
│   panic() → __crash_kexec()                             │
│   ├─ crash_setup_regs() — 保存寄存器                     │
│   ├─ crash_save_vmcoreinfo() — 刷新 vmcoreinfo           │
│   ├─ machine_crash_shutdown() — NMI 停止其他 CPU         │
│   └─ machine_kexec() → relocate_kernel_64.S              │
└───────────────────────────────┬─────────────────────────┘
                                │ crash 内核启动
                                ▼
┌─────────────────────────────────────────────────────────┐
│   crash 内核（轻量级，仅含基本驱动）                      │
│   读取 /proc/vmcore（主内核物理内存映射）                 │
│   makedumpfile 过滤并压缩                                │
│   写入 /var/crash/ 目录                                  │
└─────────────────────────────────────────────────────────┘
```

### 7.2 两个关键全局变量

```c
/* include/linux/kexec.h:447-448 */
extern struct kimage *kexec_image;        /* 普通 kexec 镜像 */
extern struct kimage *kexec_crash_image;  /* kdump crash 镜像 */
```

`kexec_crash_image` 被 `arch_kexec_protect_crashkres()` 写保护（x86 上通过修改页表属性），防止主内核意外写入 crash 内核区域。

---

## 8. crashkernel 内存预留

### 8.1 参数格式与解析

`crashkernel=` 参数支持多种格式：

```
crashkernel=256M              — 固定大小，内核自动选择位置
crashkernel=256M@512M         — 固定大小 + 固定偏移
crashkernel=512M-2G:64M,2G-:128M — 范围分段：内存 512M-2G 时预留 64M
crashkernel=128M,high         — 在高内存（>4G）预留（x86）
crashkernel=72M,low           — 在低内存（<4G）预留（与 high 配合）
```

### 8.2 memblock 预留流程

```c
/* kernel/crash_core.c 相关路径 */
setup_arch()
  └─ parse_crashkernel()          — 解析 crashkernel= 参数
       └─ reserve_crashkernel()   — 调用 memblock_reserve()
            ├─ crashk_res.start/end 记录预留区域
            └─ memblock_reserve(base, size)
```

预留后，这块内存对主内核完全不可见（不会被 buddy allocator 管理），等待 crash 内核独占使用。

### 8.3 crashk_res 资源结构

```c
/* 定义于 kernel/crash_core.c */
struct resource crashk_res = {
    .name  = "Crash kernel",
    .start = 0,
    .end   = 0,
    .flags = IORESOURCE_BUSY | IORESOURCE_SYSTEM_RAM,
};
```

在 `/proc/iomem` 中可以看到：
```
7f000000-8effffff : Crash kernel
```

### 8.4 kimage_alloc_init 中的 crash 内核校验

```c
/* kernel/kexec.c:32-37 */
if (kexec_on_panic) {
    /* 验证入口点在 crashk_res 范围内 */
    if ((entry < phys_to_boot_phys(crashk_res.start)) ||
        (entry > phys_to_boot_phys(crashk_res.end)))
        return -EADDRNOTAVAIL;
}
```

crash 内核的入口地址必须位于预留区内，否则拒绝加载。

### 8.5 crash 内核启动参数传递

主内核通过 `boot_params`（x86）将以下信息传递给 crash 内核：

```
boot_params.hdr.cmd_line_ptr  — 命令行（含 irqpoll, maxcpus=1 等）
boot_params.e820_table         — 内存布局（已过滤，仅含 crash 区）
boot_params.hdr.ramdisk_image  — initramfs 地址
elfcorehdr=<addr>              — ELF core header 物理地址（关键！）
```

crash 内核启动时典型命令行：
```
console=ttyS0,115200 irqpoll maxcpus=1 reset_devices
  elfcorehdr=0x7f000000 nr_cpus=1
```

`elfcorehdr=` 参数告诉 crash 内核哪里可以找到主内核崩溃时构建的 ELF 头，这是 `/proc/vmcore` 的数据来源。

---

## 9. ELF core header 构建

### 9.1 构建时机

ELF core header 在两个时刻被构建：
1. **kexec_load 时**（`kimage_crash_copy_vmcoreinfo`）：预构建框架
2. **崩溃发生时**（`crash_save_vmcoreinfo`）：填充实时数据

### 9.2 crash_prepare_elf64_headers

```c
/* kernel/crash_core.c:176 */
int crash_prepare_elf64_headers(struct crash_mem *mem, int need_kernel_map,
                                void **addr, unsigned long *sz)
{
    Elf64_Ehdr *ehdr;
    Elf64_Phdr *phdr;

    /* 计算需要多少个 PT_LOAD phdr：
     *   每个 CPU 一个 PT_NOTE（保存寄存器）
     *   vmcoreinfo 一个 PT_NOTE
     *   每个内存区域一个 PT_LOAD
     *   内核文本映射额外一个 PT_LOAD（供 gdb 使用）
     */
    nr_phdr = nr_cpus + 1;       /* PT_NOTE per CPU + vmcoreinfo */
    nr_phdr += mem->nr_ranges;   /* PT_LOAD per memory range */
    nr_phdr++;                   /* kernel text mapping */

    /* 初始化 ELF 头 */
    ehdr->e_type    = ET_CORE;
    ehdr->e_machine = ELF_ARCH;
    ehdr->e_phoff   = sizeof(Elf64_Ehdr);

    /* 为每个 CPU 生成 PT_NOTE */
    for_each_possible_cpu(cpu) {
        phdr->p_type   = PT_NOTE;
        notes_addr = per_cpu_ptr_to_phys(
                         per_cpu_ptr(crash_notes, cpu));
        phdr->p_offset = phdr->p_paddr = notes_addr;
        phdr->p_filesz = phdr->p_memsz = sizeof(note_buf_t);
        phdr++;
    }

    /* vmcoreinfo PT_NOTE */
    phdr->p_type   = PT_NOTE;
    phdr->p_paddr  = paddr_vmcoreinfo_note();
    phdr->p_filesz = phdr->p_memsz = VMCOREINFO_NOTE_SIZE;
    phdr++;

    /* 各内存区域 PT_LOAD */
    for (i = 0; i < mem->nr_ranges; i++) {
        phdr->p_type   = PT_LOAD;
        phdr->p_paddr  = mstart;
        phdr->p_vaddr  = (unsigned long)__va(mstart);
        phdr->p_filesz = phdr->p_memsz = mend - mstart + 1;
        phdr->p_offset = mstart; /* 文件偏移 = 物理地址 */
        phdr++;
    }
}
```

### 9.3 vmcoreinfo 注记结构

vmcoreinfo 是内核导出的关键数据字典，采用 ELF note 格式（`NT_VMCOREINFO`）：

```
+---------------------------+
| Elf64_Nhdr                |
|   n_namesz = 10           |
|   n_descsz = data_size    |
|   n_type   = 0 (NT_VMCOREINFO) |
+---------------------------+
| "VMCOREINFO\0" (name)     |
+---------------------------+
| key=value\n 文本数据       |
| OSRELEASE=6.x.y           |
| PAGESIZE=4096             |
| SYMBOL(init_uts_ns)=...   |
| SYMBOL(mem_map)=...       |
| OFFSET(task_struct.pid)=. |
| ...                       |
+---------------------------+
```

这些符号和偏移量是 crash 工具解析 vmcore 的基础。

### 9.4 crash_notes 每 CPU 结构

```c
/* include/linux/kexec.h:26 */
extern note_buf_t __percpu *crash_notes;
```

`note_buf_t` 是一个固定大小的缓冲区，存储 ELF note 格式的 CPU 寄存器状态：

```
每 CPU 的 crash_notes 布局：
+---------------------------+
| Elf64_Nhdr                |
|   n_type = NT_PRSTATUS    |
+---------------------------+
| "CORE\0" (name)           |
+---------------------------+
| struct elf_prstatus       |
|   pr_pid                  |
|   pr_reg (通用寄存器)      |
|   ...                     |
+---------------------------+
```

`crash_save_cpu(regs, cpu)` 在 NMI 处理中将寄存器数据写入对应 CPU 的 `crash_notes`。

---

## 10. /proc/vmcore 接口

### 10.1 概述

crash 内核启动后，`/proc/vmcore` 以只读文件形式暴露主内核的完整内存转储。它是一个虚拟文件，不实际占用磁盘空间，读取时直接映射到主内核的物理内存。

### 10.2 初始化流程

```c
/* fs/proc/vmcore.c */

/* 全局变量 */
static LIST_HEAD(vmcore_list);      /* 内存区块链表 */
static char *elfcorebuf;            /* ELF core header 缓冲区 */
static size_t elfcorebuf_sz;
static char *elfnotes_buf;          /* ELF notes 缓冲区 */
static u64 vmcore_size;             /* vmcore 文件总大小 */
static struct proc_dir_entry *proc_vmcore;
```

初始化路径：
```
vmcore_init()           — module_init
  └─ parse_crash_elf_headers()
       ├─ 从 elfcorehdr= 参数读取物理地址
       ├─ copy_from_oldmem() 读取 ELF 头
       ├─ 解析 PT_LOAD 段 → 填充 vmcore_list
       └─ proc_create("vmcore", 0400, NULL, &vmcore_fops)
```

### 10.3 vmcore 文件操作

```c
/* fs/proc/vmcore.c:135 */
static int open_vmcore(struct inode *inode, struct file *file)
{
    mutex_lock(&vmcore_mutex);
    vmcore_opened = true;  /* 标记已打开过 */
    vmcore_open++;
    mutex_unlock(&vmcore_mutex);
    return 0;
}
```

读取操作通过 `read_vmcore()` 实现：

```
用户 read(/proc/vmcore, offset, len)
  └─ read_vmcore()
       ├─ 若 offset < elfcorebuf_sz：直接从 elfcorebuf 返回 ELF 头
       ├─ 若 offset 在 notes 范围：从 elfnotes_buf 返回
       └─ 遍历 vmcore_list，找到对应物理内存区块
            └─ copy_from_oldmem(buf, paddr, len)
                 └─ ioremap_cache(paddr) + memcpy
```

### 10.4 pfn_is_ram 回调机制

```c
/* fs/proc/vmcore.c:118 */
static bool pfn_is_ram(unsigned long pfn)
{
    struct vmcore_cb *cb;
    bool ret = true;

    /* 遍历所有注册的 vmcore callback */
    list_for_each_entry_srcu(cb, &vmcore_cb_list, next,
                             srcu_read_lock_held(&vmcore_cb_srcu)) {
        if (unlikely(!cb->pfn_is_ram))
            continue;
        ret = cb->pfn_is_ram(cb, pfn);
        if (!ret)
            break;
    }
    return ret;
}
```

这个机制允许 KVM/virtio 等驱动注册回调，将虚拟机的热插拔内存等标记为"非 RAM"，避免读取这些无效区域。

### 10.5 vmcore ELF 格式布局

```
/proc/vmcore 文件结构（虚拟 ELF）：

偏移 0x0：
  Elf64_Ehdr（64 字节）
  e_type    = ET_CORE
  e_phnum   = N（段数量）

紧随其后：
  Elf64_Phdr × N（每段 56 字节）
  ├─ PT_NOTE × num_cpus    — CPU 寄存器（crash_notes）
  ├─ PT_NOTE × 1           — vmcoreinfo
  └─ PT_LOAD × num_ranges  — 物理内存段

文件数据区：
  ├─ notes 数据（各 CPU 寄存器 + vmcoreinfo）
  └─ 内存数据（物理地址直接对应，p_offset == p_paddr）
```

注意：`p_offset == p_paddr` 这个约定使得 crash 工具可以通过文件偏移直接定位到对应的物理内存，等同于裸读物理内存。

---

## 11. NMI shootdown 机制

### 11.1 为什么需要 NMI shootdown

在 SMP 系统中，主 CPU 发生 panic 时，其他 CPU 可能正在执行任意代码（包括修改内存）。kdump 需要在其他 CPU 停止后才能安全地执行内存转储，否则可能读到不一致的数据甚至触发机器故障。

### 11.2 crash_smp_send_stop 实现

x86 架构覆盖了 `kernel/panic.c` 中的弱函数：

```c
/* arch/x86/kernel/crash.c:77 */
void crash_smp_send_stop(void)
{
    static int cpus_stopped;

    if (cpus_stopped)
        return;

    /* 优先使用 crash-hardened 停止函数 */
    if (smp_ops.crash_stop_other_cpus)
        smp_ops.crash_stop_other_cpus();
    else
        smp_send_stop();

    cpus_stopped = 1;
}
```

`crash_stop_other_cpus` 在 x86 上实际调用 `kdump_nmi_shootdown_cpus`：

```c
/* arch/x86/kernel/crash.c:69 */
void kdump_nmi_shootdown_cpus(void)
{
    nmi_shootdown_cpus(kdump_nmi_callback);
    disable_local_APIC();  /* 禁用本地 APIC，防止中断 */
}

/* NMI 回调（在被 shootdown 的 CPU 上执行） */
static void kdump_nmi_callback(int cpu, struct pt_regs *regs)
{
    crash_save_cpu(regs, cpu);     /* 保存寄存器到 crash_notes */
    cpu_emergency_stop_pt();        /* 停止 Intel PT */
    kdump_sev_callback();           /* SEV 相关清理 */
    disable_local_APIC();           /* 禁用此 CPU 的 APIC */
}
```

### 11.3 NMI shootdown 流程

```
panic CPU（CPU 0）
    │
    ├─ local_irq_disable()
    ├─ panic_try_start()  ← atomic_try_cmpxchg(&panic_cpu, INVALID, cpu0)
    │   确保只有一个 CPU 执行后续逻辑
    │
    ├─ __crash_kexec() 中调用 machine_crash_shutdown()
    │   └─ crash_smp_send_stop()
    │        └─ nmi_shootdown_cpus()
    │             — 向所有其他 CPU 发送 NMI IPI
    │
    │   CPU 1, 2, ... 收到 NMI
    │    └─ kdump_nmi_callback()
    │         ├─ crash_save_cpu(regs, cpu)  ← 保存现场
    │         └─ disable_local_APIC() + halt()
    │
    └─ 所有其他 CPU 已停止，安全执行 machine_kexec()
```

### 11.4 atomic 原子操作保证唯一性

```c
/* kernel/panic.c:305-306 */
atomic_t panic_cpu = ATOMIC_INIT(PANIC_CPU_INVALID);

/* kernel/panic.c:451 */
bool panic_try_start(void)
{
    int old_cpu = PANIC_CPU_INVALID;
    int this_cpu = raw_smp_processor_id();
    return atomic_try_cmpxchg(&panic_cpu, &old_cpu, this_cpu);
}
```

`atomic_try_cmpxchg` 是 x86 的 `LOCK CMPXCHG` 指令，在硬件层面保证原子性。只有第一个成功 CAS 的 CPU 才能推进 kdump 流程，其余 CPU 在 `panic_smp_self_stop()` 中自旋。

### 11.5 crash_save_cpu 寄存器保存

```c
/* arch/x86/kernel/crash.c（通过 NMI callback 调用） */
void crash_save_cpu(struct pt_regs *regs, int cpu)
{
    struct elf_prstatus prstatus;
    u32 *buf;

    buf = (u32 *)per_cpu_ptr(crash_notes, cpu);

    /* 填充 ELF note 头 */
    buf = append_elf_note(buf, KEXEC_CORE_NOTE_NAME,
                          NT_PRSTATUS,
                          &prstatus, sizeof(prstatus));

    /* 填充寄存器状态 */
    elf_core_copy_kernel_regs(&prstatus.pr_reg, regs);
    prstatus.pr_pid = current->pid;

    final_note(buf); /* 写入终止 note */
}
```

每个 CPU 的 `crash_notes` per-CPU 变量存储一个完整的 `note_buf_t`，物理地址通过 `per_cpu_ptr_to_phys()` 获得，并写入 ELF header 的 PT_NOTE 段。

---

## 12. crash dump 分析工具

### 12.1 crash 工具架构

crash 工具（由 Dave Anderson 开发，红帽维护）是分析 Linux vmcore 的标准工具。它通过以下两个输入工作：

```
crash vmlinux /var/crash/.../vmcore
  ├─ vmlinux：带调试符号的未压缩内核（DWARF 调试信息）
  └─ vmcore：崩溃转储（ELF core 格式）
```

### 12.2 符号解析机制

crash 工具的符号解析优先级：

```
1. DWARF 调试信息（vmlinux 中的 .debug_info 段）
   最精确，包含类型信息、行号、成员偏移
   crash 使用 libdwarf 或内置解析器

2. ELF 符号表（vmlinux 的 .symtab / .dynsym）
   仅有地址和函数名，无类型信息

3. vmcoreinfo（/proc/vmcore 的 NT_VMCOREINFO note）
   崩溃内核导出的关键符号和偏移量
   无需 vmlinux 即可获取基本信息：
     SYMBOL(init_task)=ffffffff82614940
     OFFSET(task_struct.pid)=1220
     SIZE(task_struct)=9984
```

`/proc/kallsyms` 是运行时符号表，仅在活系统可用，不出现在 vmcore 中。vmcoreinfo 的 SYMBOL() 条目是其静态等价物。

### 12.3 核心命令原理

**bt（backtrace）命令**：
```
crash> bt
bt 命令执行流程：
  1. 读取目标进程 task_struct（通过 OFFSET(task_struct.stack)）
  2. 定位内核栈（thread_info 位于栈底）
  3. 遍历栈帧：
     ├─ 64位：读取 %rbp 链（frame pointer）
     │   或 ORC unwinder 表（.orc_unwind_ip）
     └─ 每帧查询 kallsyms（vmcoreinfo 中的符号表）解析函数名

堆栈回溯数据流：
  vmcore PT_LOAD → 内核栈内存 → 栈帧链 → 函数地址 → 符号名
```

**ps 命令**：
```
crash> ps
ps 命令执行流程：
  1. 找到 init_task（全局符号，通过 vmcoreinfo SYMBOL(init_task)）
  2. 遍历 task_struct.tasks 链表（OFFSET(task_struct.tasks) 已知）
  3. 对每个进程读取：pid、comm、state、mm 等字段
  4. 输出进程列表
```

**vm 命令**（虚拟内存映射）：
```
crash> vm
vm 命令执行流程：
  1. 读取 task_struct.mm（mm_struct 指针）
  2. 遍历 mm_struct.mm_rb（VMA 红黑树）
     或 mm_struct.mmap（VMA 链表，内核版本相关）
  3. 输出每个 vm_area_struct 的 vm_start, vm_end, vm_flags
```

**log 命令**（内核日志）：
```
crash> log
log 命令执行流程：
  1. 通过 vmcoreinfo 找到 log_buf 地址
     SYMBOL(log_buf) 和 SYMBOL(log_buf_len)
  2. 从 vmcore 读取 printk 环形缓冲区
  3. 解析 printk_ringbuffer 结构（5.x 后使用新格式）
  4. 按时间戳顺序输出日志
```

### 12.4 vmcore ELF PT_LOAD 段读取

crash 工具读取 vmcore 时，利用 `p_offset == p_paddr` 约定将虚拟地址转换为文件偏移：

```
虚拟地址 vaddr 转换：
  1. vaddr → 物理地址 paddr（通过读取崩溃时的页表）
  2. paddr → 文件偏移（遍历 PT_LOAD 段，找 p_paddr <= paddr < p_paddr + p_memsz）
  3. offset = p_offset + (paddr - p_paddr)
  4. lseek(vmcore_fd, offset) + read()
```

### 12.5 KASLR 处理

当崩溃内核启用 KASLR 时，内核符号地址在每次启动时随机化。crash 工具通过以下方式处理：

```
vmcoreinfo 中导出：
  KERNELOFFSET=<kaslr_offset>   — KASLR 偏移量

crash 工具：
  运行时地址 = 编译时地址 + KERNELOFFSET
```

---

## 13. kdump 多架构实现

### 13.1 x86-64 特有问题

**IOMMU 问题**：
crash 内核启动时，IOMMU 处于主内核配置的状态。如果主内核配置了 IOMMU 但 crash 内核不知道，DMA 操作会访问被 IOMMU 拦截的地址。

解决方案：
```bash
# crash 内核命令行中关闭 IOMMU
iommu=off intel_iommu=off amd_iommu=off
```

或者内核在 `machine_crash_shutdown()` 中调用 `cpu_emergency_disable_virtualization()`：

```c
/* arch/x86/kernel/crash.c:99 */
void native_machine_crash_shutdown(struct pt_regs *regs)
{
    local_irq_disable();
    crash_smp_send_stop();
    cpu_emergency_disable_virtualization();  /* 禁用 VT-x/SVM */
    cpu_emergency_stop_pt();                 /* 停止 Intel PT */
    /* ... 其他清理 ... */
}
```

**低内存（< 1MB）问题**：
x86 实模式中断向量表占据 0x0-0x3FF，部分固件区域不可读。vmcore 读取时需要跳过这些区域。crash 内核通过 `e820` 内存映射过滤。

**SME/SEV（内存加密）**：
```asm
/* arch/x86/kernel/relocate_kernel_64.S:215 */
testb $RELOC_KERNEL_CACHE_INCOHERENT, %r11b
jz .Lnowbinvd
wbinvd  /* 清空缓存，处理加密内存不一致 */
```

### 13.2 ARM64 实现差异

ARM64 没有 NMI（Non-Maskable Interrupt）的直接等价物，使用 FIQ（Fast Interrupt Request）实现 shootdown：

```
ARM64 kdump shootdown 流程：
  panic CPU
    │
    ├─ crash_smp_send_stop()
    │   └─ smp_cross_call(cpu_online_mask, IPI_CPU_CRASH_STOP)
    │        — 发送 CPU_CRASH_STOP 类型的 IPI
    │
    ├─ 在某些平台（GICv3）使用 FIQ 通道
    │   FIQ 优先级高于普通 IRQ，即使 IRQ 被关闭也能触发
    │
    └─ 其他 CPU 收到 IPI/FIQ
         └─ handle_IPI(IPI_CPU_CRASH_STOP)
              └─ crash_save_cpu() + cpu_park_loop()
```

ARM64 的 kexec 汇编位于 `arch/arm64/kernel/cpu-reset.S`，主要任务是切换到 EL1/EL2 适当模式并跳转。

**设备树（DTB）传递**：
ARM64 的 crash 内核需要正确的 DTB 描述硬件。kimage 中有专门的字段处理：

```c
/* include/linux/kexec.h（kimage 结构） */
bool force_dtb;  /* 强制从当前引导传递 DTB */
struct {
    struct kexec_segment *scratch;
    phys_addr_t fdt;         /* 扁平设备树物理地址 */
} kho;
```

### 13.3 KVM guest 内的 kdump

在虚拟机（KVM guest）中运行 kdump 面临特殊挑战：

**内存布局问题**：
```
Guest 物理地址空间：
  0x00000000 - 0xbfffffff: RAM（低于 3GB）
  0xc0000000 - 0xcfffffff: MMIO（PCI 设备）
  0x100000000 - ...       : RAM（超过 4GB）

crashkernel= 预留区必须避开 MMIO 区域：
  crashkernel=128M,high  # 预留在 4GB 以上
```

**虚拟机感知**：
hypervisor 可以注册 `vmcore_cb` 回调，标识哪些 GPA（guest physical address）是真正的 RAM：

```c
/* fs/proc/vmcore.c:84 */
void register_vmcore_cb(struct vmcore_cb *cb)
{
    list_add_tail(&cb->next, &vmcore_cb_list);
    if (!vmcore_open && cb->get_device_ram)
        vmcore_process_device_ram(cb);  /* 处理设备特定内存 */
}
```

**nested kdump**：
如果在 VM 内运行的内核崩溃，产生的 vmcore 包含 guest 物理内存。分析时需要 guest 的 vmlinux，不能直接用 host 的符号。

---

## 14. makedumpfile 内存过滤

makedumpfile 是将 `/proc/vmcore` 转换为压缩过滤后的 kdump 文件的工具。原始 vmcore 通常等于整个物理内存大小（数十 GB），过滤后可减小 90% 以上。

### 14.1 过滤级别

```
-d 级别（dump level），按位组合：
  bit 0 (1)  — 跳过零页（全为 0 的页）
  bit 1 (2)  — 跳过 cache 页（pagecache，可从磁盘重新读取）
  bit 2 (4)  — 跳过 cache 页（带私有标志）
  bit 3 (8)  — 跳过用户空间进程页
  bit 4 (16) — 跳过 free 页（buddy allocator 空闲页）

常用配置：
  -d 31  — 跳过以上所有（最小 dump，仅保留内核内存）
  -d 17  — 跳过零页 + free 页（常见生产配置）
```

### 14.2 page 标志位判断

makedumpfile 通过读取每个 `struct page` 的 `flags` 字段判断页类型：

```c
/* 判断是否为 free 页（在 buddy 中） */
bool is_buddy_page(struct page *page) {
    /* page->_mapcount == -1 且
     * page->flags & PAGE_BUDDY_MAPCOUNT_VALUE */
    return PageBuddy(page);
}

/* 判断是否为 cache 页 */
bool is_lru_cache_page(struct page *page) {
    return PageLRU(page) && !PageAnon(page);
}
```

makedumpfile 读取 vmcoreinfo 中的关键偏移量：
```
OFFSET(page.flags)=0
OFFSET(page._mapcount)=24
OFFSET(page.private)=32
SIZE(page)=64
```

### 14.3 压缩格式

makedumpfile 支持两种压缩格式：

**kdump-compressed 格式（默认）**：
```
文件头：
  makedumpfile_header（签名 + 版本）
  disk_dump_header（内存布局信息）
  bitmap（哪些页被包含）

数据区：
  每个 4KB 页独立 LZO/snappy/zlib 压缩
  page_header（压缩算法 + 原始大小 + 压缩大小）
  compressed_data
```

**LZO 压缩示例**：
```c
/* makedumpfile 内部 */
ret = lzo1x_1_compress(page_buf, PAGE_SIZE,
                        out_buf, &out_len,
                        wrkmem);
if (out_len < PAGE_SIZE) {
    /* 压缩有效，写入压缩数据 */
    write_page_header(FLAG_COMPRESSED_LZO, out_len);
    write(out_buf, out_len);
} else {
    /* 压缩无效（已随机），写入原始数据 */
    write_page_header(FLAG_NOT_COMPRESSED, PAGE_SIZE);
    write(page_buf, PAGE_SIZE);
}
```

### 14.4 --mem-usage 分析

在执行 makedumpfile 之前，可以使用 `--mem-usage` 分析内存组成：

```
# makedumpfile --mem-usage /proc/vmcore

TYPE            TOTAL   EXCLUDED        REMAIN
----------------------------------------------
free pages      8192MB  8192MB (100%)   0MB
cache pages     2048MB  2048MB (100%)   0MB
user pages      1024MB  1024MB (100%)   0MB
kernel pages    512MB   0MB    (0%)     512MB
----------------------------------------------
TOTAL           11776MB                512MB

预估：过滤后文件大小约 512MB（原始 11776MB 的 4.3%）
```

### 14.5 sadump 格式与快速卸载

在系统崩溃时内存太大而来不及完整转储的情况下，可以使用 `sadump`（Stand-Alone Dump）机制在重启时从 BIOS 层面保存内存到磁盘，绕过内核。sadump 与 kdump 的区别：

```
kdump：崩溃 → crash 内核 → 运行 makedumpfile → 写文件
sadump：崩溃 → BIOS/固件 → 写原始内存到磁盘 → 正常启动后处理
```

---

## 15. panic 处理完整路径

### 15.1 panic() 函数流程

```c
/* kernel/panic.c:576 */
void vpanic(const char *fmt, va_list args)
{
    /* 1. 关闭本地中断 + 禁用抢占 */
    local_irq_disable();
    preempt_disable_notrace();

    /* 2. 尝试重定向到 panic_force_cpu（新特性） */
    if (panic_try_force_cpu(fmt, args)) {
        set_cpu_online(smp_processor_id(), false);
        panic_smp_self_stop();
    }

    /* 3. CAS 原子操作：争夺 panic 执行权 */
    if (panic_try_start()) {
        /* 成功：我是第一个 panic 的 CPU */
    } else if (panic_on_other_cpu())
        panic_smp_self_stop();  /* 其他 CPU 已在 panic，自旋 */

    /* 4. 打印 panic 消息 */
    console_verbose();
    pr_emerg("Kernel panic - not syncing: %s\n", buf);
    dump_stack();

    /* 5. 给 kgdb 机会接管 */
    kgdb_panic(buf);

    /* 6a. 立即触发 kdump（不等 notifier） */
    if (!_crash_kexec_post_notifiers)
        __crash_kexec(NULL);

    /* 7. 停止其他 CPU */
    panic_other_cpus_shutdown(_crash_kexec_post_notifiers);

    /* 8. 运行 panic notifier 链 */
    atomic_notifier_call_chain(&panic_notifier_list, 0, buf);

    /* 9. 输出系统信息 */
    sys_info(panic_print);

    /* 10. kmsg dump（写入 pstore 等） */
    kmsg_dump_desc(KMSG_DUMP_PANIC, buf);

    /* 6b. 延迟触发 kdump（post-notifier 模式） */
    if (_crash_kexec_post_notifiers)
        __crash_kexec(NULL);

    /* 11. 等待 panic_timeout 秒后重启 */
    /* 或无限循环 halt */
}
```

### 15.2 __crash_kexec 核心函数

```c
/* kernel/crash_core.c:129 */
void __noclone __crash_kexec(struct pt_regs *regs)
{
    if (kexec_trylock()) {
        if (kexec_crash_image) {
            struct pt_regs fixed_regs;

            /* 1. 保存/修正寄存器状态 */
            crash_setup_regs(&fixed_regs, regs);

            /* 2. 刷新 vmcoreinfo 到安全副本 */
            crash_save_vmcoreinfo();

            /* 3. 关闭其他硬件（APIC、Intel PT、VT-x） */
            machine_crash_shutdown(&fixed_regs);

            /* 4. 等待 CMA DMA 完成 */
            crash_cma_clear_pending_dma();

            /* 5. 跳转！不返回 */
            machine_kexec(kexec_crash_image);
        }
        kexec_unlock();
    }
    /* 若 kexec_trylock 失败或无 crash image：继续 panic 流程 */
}
```

### 15.3 oops 到 panic 的路径

```
硬件异常（如除零、缺页）
    │
    ▼
do_error_trap() / exc_general_protection()
    │
    ▼
die()
    ├─ oops_begin()
    │   ├─ oops_in_progress++
    │   └─ bust_spinlocks(1)  /* 强制释放死锁的 spinlock */
    │
    ├─ __die()
    │   ├─ show_regs()        /* 打印寄存器 */
    │   └─ show_trace_log_lvl()/* 打印栈回溯 */
    │
    └─ oops_end()
         ├─ oops_in_progress--
         ├─ if (panic_on_oops) panic("Fatal exception")
         └─ if (task should die) make_task_dead(SIGSEGV)
              └─ do_exit()   /* 进程退出，内核继续 */

注意：panic_on_oops = 1 时，oops 直接触发 panic
      否则：仅杀死出错进程（oops in process context）
```

### 15.4 panic_notifier_list

```c
/* kernel/panic.c:80 */
ATOMIC_NOTIFIER_HEAD(panic_notifier_list);
EXPORT_SYMBOL(panic_notifier_list);
```

注册者示例：
```
- netconsole：通过网络发送 panic 消息
- drm/kms：恢复控制台显示
- watchdog：停止硬件看门狗
- kdump 前置处理（某些架构）
```

`crash_kexec_post_notifiers` 控制 kdump 与 notifier 的执行顺序：

```
crash_kexec_post_notifiers=0（默认）：
  panic() → __crash_kexec() → [notifier] → ...（不执行到这里）

crash_kexec_post_notifiers=1：
  panic() → [notifier 链] → kmsg_dump → __crash_kexec()
  优点：notifier 有机会添加更多信息到 vmcore
  风险：notifier 中的 bug 可能破坏 kdump
```

### 15.5 die() 与 do_exit() 的区别

```
die()                           do_exit() / make_task_dead()
───────────────────────         ───────────────────────────
内核 oops 处理                   进程退出
触发：访问违规、BUG()            触发：SIGSEGV/SIGKILL 信号
打印内核栈回溯                   不打印内核栈
可恢复（杀死进程）               进程终止，内核继续
panic_on_oops=1 时触发 panic    kexec_should_crash() 可触发 kdump
```

---

## 16. pstore 持久化存储

### 16.1 概述

pstore（persistent storage）是内核崩溃信息持久化框架，在 kdump 不可用时提供最后的"黑匣子"功能。内核崩溃时将关键日志写入非易失性存储（NVRAM、ACPI ERST、RAM 区域），下次启动后可读取。

### 16.2 pstore_record 结构

```c
/* include/linux/pstore.h:72 */
struct pstore_record {
    struct pstore_info  *psi;        /* 后端驱动指针 */
    enum pstore_type_id  type;       /* 记录类型 */
    u64                  id;         /* 记录 ID */
    struct timespec64    time;        /* 时间戳 */
    char                *buf;         /* 数据指针 */
    ssize_t              size;        /* 数据大小 */
    ssize_t              ecc_notice_size; /* ECC 信息 */
    void                *priv;        /* 后端私有数据 */

    /* PSTORE_TYPE_DMESG 专用字段 */
    int                  count;       /* 从启动以来的 oops 次数 */
    enum kmsg_dump_reason reason;     /* KMSG_DUMP_PANIC 等 */
    unsigned int         part;        /* 多部分记录的部分编号 */
    bool                 compressed;  /* 是否压缩 */
};
```

### 16.3 pstore_type_id 枚举

```c
/* include/linux/pstore.h:28 */
enum pstore_type_id {
    PSTORE_TYPE_DMESG   = 0,  /* 内核日志 */
    PSTORE_TYPE_MCE     = 1,  /* Machine Check Exception */
    PSTORE_TYPE_CONSOLE = 2,  /* 控制台输出 */
    PSTORE_TYPE_FTRACE  = 3,  /* ftrace 记录 */
    PSTORE_TYPE_PPC_RTAS = 4, /* PowerPC RTAS */
    PSTORE_TYPE_PPC_OF   = 5,
    PSTORE_TYPE_PPC_COMMON = 6,
    PSTORE_TYPE_PMSG    = 7,  /* 用户空间消息 */
    PSTORE_TYPE_PPC_OPAL = 8,
    PSTORE_TYPE_MAX
};
```

### 16.4 pstore_info 后端驱动接口

```c
/* include/linux/pstore.h:181 */
struct pstore_info {
    struct module   *owner;
    const char      *name;

    raw_spinlock_t   buf_lock;  /* 保护 buf，panic 时也可用 */
    char            *buf;        /* 预分配崩溃缓冲区 */
    size_t           bufsize;

    struct mutex     read_mutex; /* 序列化读取操作 */

    int              flags;      /* PSTORE_FLAGS_DMESG 等 */
    int              max_reason; /* 最大记录原因 */
    void            *data;

    /* 回调接口 */
    int     (*open)(struct pstore_info *psi);
    int     (*close)(struct pstore_info *psi);
    ssize_t (*read)(struct pstore_record *record);
    int     (*write)(struct pstore_record *record);
    int     (*write_user)(struct pstore_record *record,
                          const char __user *buf);
    int     (*erase)(struct pstore_record *record);
};
```

关键设计：`buf_lock` 使用 `raw_spinlock_t` 而非普通 spinlock，确保在 panic（关中断、抢占禁用）时依然可以写入。

### 16.5 ACPI ERST（Error Record Serialization Table）

ERST 是 ACPI 规范定义的硬件错误记录接口，通常由 NVRAM 或 Flash 支持：

```
ACPI ERST 操作流程：
  写入：
    1. firmware_op(BEGIN_WRITE)
    2. firmware_op(SET_RECORD_OFFSET, offset)
    3. memcpy(erst_buf, data, size)
    4. firmware_op(WRITE_RECORD)
    5. firmware_op(END_OPERATION)

  读取（下次启动）：
    1. firmware_op(BEGIN_READ)
    2. firmware_op(GET_RECORD_COUNT) → N
    3. for each record: firmware_op(READ_NEXT_RECORD)
    4. firmware_op(END_OPERATION)
```

内核驱动：`drivers/acpi/apei/erst.c`

BERT（Boot Error Record Table）是 ACPI 另一个接口，固件在启动时将上次的错误记录写入 BERT 表，内核读取后通过 pstore 暴露。

### 16.6 ramoops 驱动

ramoops 是最常用的 pstore 后端，使用一段物理 RAM 作为持久存储（依赖内存在软重启时内容保持）：

```c
/* fs/pstore/ram.c:84 */
struct ramoops_context {
    struct persistent_ram_zone **dprzs; /* oops dump 区 */
    struct persistent_ram_zone *cprz;   /* console 区 */
    struct persistent_ram_zone **fprzs; /* ftrace 区 */
    struct persistent_ram_zone *mprz;   /* pmsg 区 */
    phys_addr_t phys_addr;    /* 物理起始地址 */
    unsigned long size;       /* 总大小 */
    unsigned int memtype;     /* 内存类型（write-combined等） */
    size_t record_size;       /* 每个 oops 记录大小 */
    size_t console_size;
    size_t ftrace_size;
    size_t pmsg_size;
    u32 flags;
    struct persistent_ram_ecc_info ecc_info; /* ECC 参数 */
    unsigned int max_dump_cnt;    /* 最大存储 dump 数量 */
    unsigned int dump_write_cnt;  /* 写入计数 */
    unsigned int dump_read_cnt;   /* 读取计数 */
    struct pstore_info pstore;    /* 注册到 pstore 框架 */
};
```

ramoops 的内存区域被划分为多个环形缓冲区（`persistent_ram_zone`），支持 ECC 错误纠正。

```c
/* fs/pstore/ram.c:28-29 */
#define RAMOOPS_KERNMSG_HDR "===="
#define MIN_MEM_SIZE 4096UL
```

ramoops 启动参数：
```bash
# 通过内核命令行配置
ramoops.mem_address=0x8000000  # 预留内存起始地址
ramoops.mem_size=0x100000      # 1MB 大小
ramoops.record_size=0x40000    # 每条记录 256KB
ramoops.console_size=0x40000
```

### 16.7 pstore 写入时机

```
崩溃发生
    │
    ├─ panic() 调用 kmsg_dump(KMSG_DUMP_PANIC)
    │         └─ 触发 pstore 的 kmsg dump 回调
    │              └─ pstore_dump()
    │                   ├─ 获取 psi->buf_lock（raw_spinlock）
    │                   ├─ 压缩日志（可选，LZ4）
    │                   └─ psi->write(record)
    │                        └─ ramoops_pstore_write()
    │                             └─ persistent_ram_write(prz, buf, size)
    │
    └─ 下次启动：
         pstore_get_backend_records()
           └─ psi->read(record)
                └─ 在 /sys/fs/pstore/ 创建文件
                     dmesg-ramoops-0, dmesg-ramoops-1, ...
```

### 16.8 pstorefs 文件系统

pstore 通过伪文件系统暴露数据：

```
/sys/fs/pstore/
├─ dmesg-ramoops-0      — 最近一次崩溃的 dmesg
├─ dmesg-ramoops-1      — 更早的崩溃
├─ console-ramoops-0    — 控制台输出
├─ ftrace-ramoops-0     — ftrace 记录
└─ pmsg-ramoops-0       — 用户空间消息
```

读取后可以用 `rm` 删除（触发 `psi->erase(record)`），为下次崩溃腾出空间。

---

## 17. 关键文件索引

### 核心源文件

| 文件路径 | 主要内容 |
|---------|---------|
| `include/linux/kexec.h` | `struct kimage`、`struct kexec_segment`、kexec API |
| `kernel/kexec.c` | `sys_kexec_load` 系统调用、`do_kexec_load` |
| `kernel/kexec_core.c` | `kimage_alloc_control_pages`、段加载、间接列表 |
| `kernel/kexec_file.c` | `sys_kexec_file_load`、purgatory 加载 |
| `kernel/crash_core.c` | `__crash_kexec`、`crash_prepare_elf64_headers` |
| `kernel/panic.c` | `vpanic`、`panic_notifier_list`、`panic_try_start` |
| `fs/proc/vmcore.c` | `/proc/vmcore` 虚拟文件实现 |
| `fs/pstore/platform.c` | pstore 框架核心 |
| `fs/pstore/ram.c` | ramoops 后端驱动 |
| `include/linux/pstore.h` | `struct pstore_record`、`struct pstore_info` |

### x86-64 架构相关

| 文件路径 | 主要内容 |
|---------|---------|
| `arch/x86/kernel/relocate_kernel_64.S` | kexec 最终跳转汇编 |
| `arch/x86/kernel/crash.c` | `crash_smp_send_stop`、`kdump_nmi_shootdown_cpus` |
| `arch/x86/kernel/machine_kexec_64.c` | `machine_kexec`、控制页设置 |
| `arch/x86/include/asm/kexec.h` | x86 kexec 常量（页大小、内存限制） |

### ARM64 架构相关

| 文件路径 | 主要内容 |
|---------|---------|
| `arch/arm64/kernel/machine_kexec.c` | ARM64 machine_kexec 实现 |
| `arch/arm64/kernel/cpu-reset.S` | ARM64 CPU 复位汇编 |
| `arch/arm64/kernel/crash.c` | ARM64 crash_save_cpu |

### ACPI/固件相关

| 文件路径 | 主要内容 |
|---------|---------|
| `drivers/acpi/apei/erst.c` | ACPI ERST 驱动 |
| `drivers/acpi/apei/bert.c` | ACPI BERT 驱动 |
| `drivers/firmware/efi/efi-pstore.c` | EFI 变量 pstore 后端 |

### 内存预留相关

| 文件路径 | 主要内容 |
|---------|---------|
| `kernel/crash_reserve.c` | `parse_crashkernel`、`reserve_crashkernel` |
| `include/linux/crash_reserve.h` | `crashk_res`、`crashk_low_res` |
| `include/linux/vmcore_info.h` | vmcoreinfo 导出 API |

---

### 系统调用号参考

| 系统调用 | 编号（x86-64） | 功能 |
|---------|--------------|------|
| `kexec_load` | 246 | 传统 kexec，用户态解析内核 |
| `kexec_file_load` | 320 | 现代 kexec，内核态解析 ELF |

---

### 关键 sysctl 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `kernel/panic` | 0 | panic 后重启等待秒数（0=不重启） |
| `kernel/panic_on_oops` | 0/1 | oops 时是否触发 panic |
| `kernel/panic_on_warn` | 0 | WARN() 时是否触发 panic |
| `kernel/crash_kexec_post_notifiers` | 0 | kdump 在 notifier 之前还是之后 |
| `kernel/oops_all_cpu_backtrace` | 0 | oops 时打印所有 CPU 栈 |

---

### 端到端 kdump 配置示例

```bash
# 1. 内核命令行预留内存
GRUB_CMDLINE_LINUX="... crashkernel=256M"

# 2. 安装并启动 kexec-tools
systemctl enable --now kdump.service

# 3. kdump.service 内部执行（简化）
kexec -p /boot/vmlinuz-$(uname -r) \
      --initrd=/boot/initramfs-kdump.img \
      --reuse-cmdline \
      --append="irqpoll maxcpus=1 reset_devices \
               elfcorehdr=\$(cat /sys/kernel/kexec_crash_size)"

# 4. 崩溃后 crash 内核自动启动，执行
makedumpfile -d 31 -c lzo /proc/vmcore \
             /var/crash/$(date +%Y%m%d-%H%M%S)/vmcore

# 5. 分析
crash /usr/lib/debug/lib/modules/$(uname -r)/vmlinux \
      /var/crash/.../vmcore
```

---

*由 Claude Code 分析生成*

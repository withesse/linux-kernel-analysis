# Linux 内核 printk 与内核日志系统深度分析

> 基于 Linux 内核源码（主线 master 分支）的实际代码分析
> 主要文件：`kernel/printk/printk.c`、`kernel/printk/printk_ringbuffer.h`、
> `kernel/printk/printk_ringbuffer.c`、`include/linux/printk.h`、
> `include/linux/console.h`、`include/linux/kern_levels.h`

---

## 目录

1. [整体架构概览](#1-整体架构概览)
2. [日志级别体系](#2-日志级别体系)
3. [printk() 核心实现](#3-printk-核心实现)
4. [内核日志环形缓冲区](#4-内核日志环形缓冲区)
5. [Console 子系统](#5-console-子系统)
6. [NMI 安全与 PRINTK_SAFE 机制](#6-nmi-安全与-printk_safe-机制)
7. [/dev/kmsg 与 /proc/kmsg 接口](#7-devkmsg-与-prockmsg-接口)
8. [syslog 系统调用](#8-syslog-系统调用)
9. [pr_* 宏家族](#9-pr_-宏家族)
10. [dev_* 设备日志接口](#10-dev_-设备日志接口)
11. [printk 延迟与 PREEMPT_RT 线程化](#11-printk-延迟与-preempt_rt-线程化)
12. [nbcon：无锁 Console 新架构](#12-nbcon无锁-console-新架构)
13. [时间戳与 dmesg 格式](#13-时间戳与-dmesg-格式)
14. [关键数据结构总览](#14-关键数据结构总览)
15. [性能与调试考量](#15-性能与调试考量)

---

## 1. 整体架构概览

内核日志系统是 Linux 内核中历史最悠久、经历变化最多的子系统之一。它始于 Linus Torvalds 在 1991 年写下的最初版本（见 `kernel/printk/printk.c` 文件头注释：`Copyright (C) 1991, 1992 Linus Torvalds`），经过 Ted Ts'o（1993）、Manfred Spraul（1999 SMP 同步修复）等人的多次重构，到 Linux 5.10 引入了全新的无锁环形缓冲区实现（`struct printk_ringbuffer`），并在 5.x～6.x 期间持续引入了 nbcon（Non-Blocking Console）架构。

```
调用者代码
    |
    v
printk(fmt, ...)     [include/linux/printk.h:511]
    |                 -- 宏展开为 printk_index_wrap(_printk, fmt, ...)
    |
    v
_printk(fmt, ...)    [kernel/printk/printk.c:2498]
    |
    v
vprintk(fmt, args)   [kernel/printk/printk_safe.c:75]
    |
    v
vprintk_default(fmt, args)  [kernel/printk/printk.c:2492]
    |
    v
vprintk_emit(facility, level, dev_info, fmt, args)
    |                [kernel/printk/printk.c:2423]
    |
    +---> vprintk_store()    <-- 将消息写入环形缓冲区
    |        [kernel/printk/printk.c:2269]
    |
    +---> 刷出到 Console
           |
           +---> nbcon_atomic_flush_pending()   (nbcon 直接刷出)
           |
           +---> nbcon_kthreads_wake()           (nbcon 线程刷出)
           |
           +---> console_trylock_spinning()      (legacy 直接刷出)
           |     + console_unlock()
           |
           +---> defer_console_output()          (legacy 延迟刷出)
           |
           +---> wake_up_klogd()                 (唤醒 klogd 等待)

                         |
                         v
              +-----------------------+
              | struct printk_ringbuffer |
              |   desc_ring             |  <-- 元数据环形数组
              |   text_data_ring        |  <-- 文本数据环形缓冲
              +-----------------------+
                         |
           +-------------+-------------+
           |                           |
           v                           v
    /dev/kmsg               console subsystem
    /proc/kmsg              (uart/vga/netconsole...)
    syslog(2)
```

printk 子系统的文件组织如下：

```
kernel/printk/
    printk.c             -- 核心实现，约 4500+ 行
    printk_ringbuffer.c  -- 无锁环形缓冲区实现
    printk_ringbuffer.h  -- 环形缓冲区数据结构定义
    printk_safe.c        -- NMI 安全、deferred 实现
    nbcon.c              -- 新 Non-Blocking Console 实现
    internal.h           -- 内部头文件，定义重要常量
    sysctl.c             -- sysctl 参数接口
    index.c              -- printk index 静态分析支持
    braille.c            -- 盲文 console 支持
    console_cmdline.h    -- 命令行 console 配置

include/linux/
    printk.h             -- 公开 API，pr_* 宏定义
    kern_levels.h        -- 日志级别字符串常量
    console.h            -- struct console 定义
    dev_printk.h         -- dev_* 设备日志 API
```

---

## 2. 日志级别体系

### 2.1 KERN_* 字符串常量

日志级别定义在 `include/linux/kern_levels.h`，采用特殊的 ASCII SOH（`\001`，即 `^A`）字符作为级别前缀标记：

```c
// include/linux/kern_levels.h:5-24
#define KERN_SOH     "\001"      /* ASCII Start Of Header */
#define KERN_SOH_ASCII '\001'

#define KERN_EMERG   KERN_SOH "0"  /* system is unusable */
#define KERN_ALERT   KERN_SOH "1"  /* action must be taken immediately */
#define KERN_CRIT    KERN_SOH "2"  /* critical conditions */
#define KERN_ERR     KERN_SOH "3"  /* error conditions */
#define KERN_WARNING KERN_SOH "4"  /* warning conditions */
#define KERN_NOTICE  KERN_SOH "5"  /* normal but significant condition */
#define KERN_INFO    KERN_SOH "6"  /* informational */
#define KERN_DEBUG   KERN_SOH "7"  /* debug-level messages */

#define KERN_DEFAULT ""            /* the default kernel loglevel */
#define KERN_CONT    KERN_SOH "c"  /* continuation line */
```

整数级别常量（用于 `vprintk_emit` 等函数参数）：

```c
// include/linux/kern_levels.h:27-37
#define LOGLEVEL_SCHED    -2   /* 调度器内部使用的特殊级别 */
#define LOGLEVEL_DEFAULT  -1   /* 使用默认日志级别 */
#define LOGLEVEL_EMERG     0
#define LOGLEVEL_ALERT     1
#define LOGLEVEL_CRIT      2
#define LOGLEVEL_ERR       3
#define LOGLEVEL_WARNING   4
#define LOGLEVEL_NOTICE    5
#define LOGLEVEL_INFO      6
#define LOGLEVEL_DEBUG     7
```

### 2.2 console_loglevel 与过滤机制

`console_loglevel` 是控制哪些级别的消息会输出到控制台的阈值。级别数值**小于** `console_loglevel` 的消息才会输出（数值越小代表越严重）：

```c
// kernel/printk/printk.c:65-71
int console_printk[4] = {
    CONSOLE_LOGLEVEL_DEFAULT,    /* console_loglevel        */
    MESSAGE_LOGLEVEL_DEFAULT,    /* default_message_loglevel */
    CONSOLE_LOGLEVEL_MIN,        /* minimum_console_loglevel */
    CONSOLE_LOGLEVEL_DEFAULT,    /* default_console_loglevel */
};

// include/linux/printk.h:71-74
#define console_loglevel         (console_printk[0])
#define default_message_loglevel (console_printk[1])
#define minimum_console_loglevel (console_printk[2])
#define default_console_loglevel (console_printk[3])
```

`console_loglevel` 的特殊值定义（`include/linux/printk.h:53-56`）：

| 宏名 | 值 | 含义 |
|------|----|------|
| `CONSOLE_LOGLEVEL_SILENT` | 0 | 完全静默，不输出任何消息 |
| `CONSOLE_LOGLEVEL_MIN` | 1 | 最小允许级别 |
| `CONSOLE_LOGLEVEL_DEFAULT` | 配置项 | 默认级别（通常为 7） |
| `CONSOLE_LOGLEVEL_DEBUG` | 10 | 输出调试消息 |
| `CONSOLE_LOGLEVEL_MOTORMOUTH` | 15 | 输出所有消息 |

消息抑制的核心判断逻辑（`kernel/printk/printk.c:1287-1290`）：

```c
static bool suppress_message_printing(int level)
{
    return (level >= console_loglevel && !ignore_loglevel);
}
```

当 `ignore_loglevel=1`（可通过内核参数 `ignore_loglevel` 设置）时，所有消息都会被输出到控制台，不管 `console_loglevel` 的值。

### 2.3 消息记录中的级别存储

级别信息在记录到环形缓冲区时，存储于 `struct printk_info` 的 `level` 字段（3 位），`facility` 字段（8 位），与 syslog 格式兼容：

```c
// kernel/printk/printk.c:498-499
#define LOG_LEVEL(v)    ((v) & 0x07)
#define LOG_FACILITY(v) ((v) >> 3 & 0xff)
```

---

## 3. printk() 核心实现

### 3.1 调用链全貌

```
printk(fmt, ...)                      [include/linux/printk.h:511]
  --> printk_index_wrap(_printk, ...)  [可选：记录静态索引]
  --> _printk(fmt, ...)               [kernel/printk/printk.c:2498]
  --> vprintk(fmt, args)              [kernel/printk/printk_safe.c:75]
  --> vprintk_default(fmt, args)      [kernel/printk/printk.c:2492]
  --> vprintk_emit(0, LOGLEVEL_DEFAULT, NULL, fmt, args)
                                      [kernel/printk/printk.c:2423]
  --> vprintk_store(...)              [kernel/printk/printk.c:2269]
```

### 3.2 vprintk_emit：消息入口

`vprintk_emit` 是所有 printk 变体的核心入口点，定义在 `kernel/printk/printk.c:2423`。其主要逻辑：

```c
asmlinkage int vprintk_emit(int facility, int level,
                            const struct dev_printk_info *dev_info,
                            const char *fmt, va_list args)
{
    struct console_flush_type ft;
    int printed_len;

    // 1. 系统 panic 后抑制非关键消息
    if (unlikely(suppress_printk))
        return 0;

    // 2. panic 时抑制非 panic CPU 的消息
    if (panic_on_other_cpu() && !debug_non_panic_cpus && ...)
        return 0;

    // 3. 确定刷出策略（nbcon_atomic / nbcon_offload / legacy_direct / legacy_offload）
    printk_get_console_flush_type(&ft);

    // 4. 调度器特殊级别处理（LOGLEVEL_SCHED 不能在此上下文调用 up()）
    if (level == LOGLEVEL_SCHED) {
        level = LOGLEVEL_DEFAULT;
        ft.legacy_offload |= ft.legacy_direct && !console_irqwork_blocked;
        ft.legacy_direct = false;
    }

    // 5. 延迟打印（boot_delay / printk_delay_msec）
    printk_delay(level);

    // 6. 核心：将消息存入环形缓冲区
    printed_len = vprintk_store(facility, level, dev_info, fmt, args);

    // 7. 刷出到控制台（多种路径）
    if (ft.nbcon_atomic) nbcon_atomic_flush_pending();
    if (ft.nbcon_offload) nbcon_kthreads_wake();
    if (ft.legacy_direct) {
        preempt_disable();
        if (console_trylock_spinning())
            console_unlock();
        preempt_enable();
    }
    if (ft.legacy_offload) defer_console_output();
    else if (!console_irqwork_blocked) wake_up_klogd();

    return printed_len;
}
EXPORT_SYMBOL(vprintk_emit);
```

### 3.3 vprintk_store：格式化并写入环形缓冲区

`vprintk_store`（`kernel/printk/printk.c:2269`）是真正将消息格式化并写入 `printk_ringbuffer` 的函数：

```c
int vprintk_store(int facility, int level,
                  const struct dev_printk_info *dev_info,
                  const char *fmt, va_list args)
{
    struct prb_reserved_entry e;
    enum printk_info_flags flags = 0;
    struct printk_record r;
    unsigned long irqflags;
    u8 *recursion_ptr;
    u16 reserve_size;

    // 步骤 1：进入递归跟踪，禁用中断
    // 最多允许 PRINTK_MAX_RECURSION=3 层递归
    if (!printk_enter_irqsave(recursion_ptr, irqflags))
        return 0;

    // 步骤 2：尽早获取时间戳（local_clock()），贴近调用时刻
    ts_nsec = local_clock();

    // 步骤 3：获取调用者 ID
    // in_task()  --> PID（低 31 位）
    // in_irq()/NMI --> BIT(31) | CPU_ID
    caller_id = printk_caller_id();

    // 步骤 4：预先 vsnprintf 获取所需空间大小
    va_copy(args2, args);
    reserve_size = vsnprintf(&prefix_buf[0], sizeof(prefix_buf), fmt, args2) + 1;
    va_end(args2);

    if (reserve_size > PRINTKRB_RECORD_MAX)  // 上限 1024 字节
        reserve_size = PRINTKRB_RECORD_MAX;

    // 步骤 5：解析日志级别前缀（KERN_SOH + '0'~'7'）
    if (facility == 0)
        printk_parse_prefix(&prefix_buf[0], &level, &flags);

    if (level == LOGLEVEL_DEFAULT)
        level = default_message_loglevel;

    // 步骤 6：尝试续行（KERN_CONT）
    if (flags & LOG_CONT) {
        prb_rec_init_wr(&r, reserve_size);
        if (prb_reserve_in_last(&e, prb, &r, caller_id, PRINTKRB_RECORD_MAX)) {
            text_len = printk_sprint(...);
            r.info->text_len += text_len;
            prb_commit(&e) / prb_final_commit(&e);
            goto out;
        }
    }

    // 步骤 7：预留新记录
    prb_rec_init_wr(&r, reserve_size);
    if (!prb_reserve(&e, prb, &r)) {
        // 缓冲区满 -> 截断消息
        truncate_msg(&reserve_size, &trunc_msg_len);
        prb_rec_init_wr(&r, reserve_size + trunc_msg_len);
        if (!prb_reserve(&e, prb, &r)) goto out;
    }

    // 步骤 8：格式化文本（vscnprintf）
    text_len = printk_sprint(&r.text_buf[0], reserve_size, facility, &flags, fmt, args);
    if (trunc_msg_len)
        memcpy(&r.text_buf[text_len], trunc_msg, trunc_msg_len);

    // 步骤 9：填写 printk_info 元数据
    r.info->text_len  = text_len + trunc_msg_len;
    r.info->facility  = facility;
    r.info->level     = level & 7;
    r.info->flags     = flags & 0x1f;
    r.info->ts_nsec   = ts_nsec;
    r.info->caller_id = caller_id;
    if (dev_info)
        memcpy(&r.info->dev_info, dev_info, sizeof(r.info->dev_info));
    printk_store_execution_ctx(r.info);   // 可选：存储 comm/caller_id2

    // 步骤 10：提交记录
    if (!(flags & LOG_NEWLINE))
        prb_commit(&e);       // 未完结，可续写
    else
        prb_final_commit(&e); // 已完结，不可再修改

out:
    printk_exit_irqrestore(recursion_ptr, irqflags);
    return ret;
}
```

### 3.4 printk_sprint：实际格式化

`printk_sprint`（`kernel/printk/printk.c:2216`）调用 `vscnprintf` 执行实际的格式化：

```c
static u16 printk_sprint(char *text, u16 size, int facility,
                         enum printk_info_flags *flags, const char *fmt,
                         va_list args)
{
    u16 text_len = vscnprintf(text, size, fmt, args);

    // 标记并移除末尾换行符（LOG_NEWLINE 标志）
    if (text_len && text[text_len - 1] == '\n') {
        text_len--;
        *flags |= LOG_NEWLINE;
    }

    // 移除级别前缀（已在 printk_parse_prefix 解析过）
    if (facility == 0) {
        u16 prefix_len = printk_parse_prefix(text, NULL, NULL);
        if (prefix_len) {
            text_len -= prefix_len;
            memmove(text, text + prefix_len, text_len);
        }
    }

    // 触发 tracepoint：trace_console(text, text_len)
    trace_console(text, text_len);

    return text_len;
}
```

### 3.5 printk_parse_prefix：级别前缀解析

`printk_parse_prefix`（`kernel/printk/printk.c:2187`）解析消息开头的 `KERN_SOH + level_char` 前缀：

```c
u16 printk_parse_prefix(const char *text, int *level,
                        enum printk_info_flags *flags)
{
    u16 prefix_len = 0;
    int kern_level;

    while (*text) {
        kern_level = printk_get_level(text);  // 检查 \001 + '0'~'7' 或 'c'
        if (!kern_level) break;

        switch (kern_level) {
        case '0' ... '7':
            if (level && *level == LOGLEVEL_DEFAULT)
                *level = kern_level - '0';
            break;
        case 'c':  // KERN_CONT
            if (flags) *flags |= LOG_CONT;
        }

        prefix_len += 2;  // SOH + level_char
        text += 2;
    }
    return prefix_len;
}
```

`printk_get_level`（`include/linux/printk.h:21-30`）的快速检查：

```c
static inline int printk_get_level(const char *buffer)
{
    if (buffer[0] == KERN_SOH_ASCII && buffer[1]) {
        switch (buffer[1]) {
        case '0' ... '7':
        case 'c':    /* KERN_CONT */
            return buffer[1];
        }
    }
    return 0;
}
```

### 3.6 递归保护

printk 内部实现了多层递归保护（`kernel/printk/printk.c:2055-2118`）：

- 每个 CPU 有独立的递归计数器 `DEFINE_PER_CPU(u8, printk_count)`
- NMI 上下文有独立的计数器 `DEFINE_PER_CPU(u8, printk_count_nmi)`
- 引导阶段有 early 计数器（per-CPU 未就绪时使用）
- 最大允许递归深度 `PRINTK_MAX_RECURSION = 3`

```c
#define printk_enter_irqsave(recursion_ptr, flags)      \
({                                                       \
    bool success = true;                                 \
    local_irq_save(flags);                               \
    (recursion_ptr) = __printk_recursion_counter();      \
    if (*(recursion_ptr) > PRINTK_MAX_RECURSION) {       \
        local_irq_restore(flags);                        \
        success = false;                                 \
    } else {                                             \
        (*(recursion_ptr))++;                            \
    }                                                    \
    success;                                             \
})
```

`__printk_recursion_counter()` 根据当前上下文（NMI/普通/early）选择正确的计数器，确保 NMI 打断普通 printk 时使用独立计数器。

---

## 4. 内核日志环形缓冲区

### 4.1 设计动机

Linux 5.10 之前的日志缓冲区是一个简单的字节数组，依赖 `logbuf_lock` 自旋锁保护。该锁在 NMI 上下文中存在死锁风险，且在多核系统上并发性差。新的 `printk_ringbuffer` 实现（由 John Ogness 贡献）采用完全无锁设计，支持多个并发写入者，读者无需持有任何锁。

### 4.2 顶层数据结构

```c
// kernel/printk/printk_ringbuffer.h:95-99
struct printk_ringbuffer {
    struct prb_desc_ring    desc_ring;       // 描述符环形数组
    struct prb_data_ring    text_data_ring;  // 文本数据环形缓冲
    atomic_long_t           fail;            // 失败的预留次数统计
};
```

环形缓冲区由三个逻辑部分组成：

```
struct printk_ringbuffer
+----------------------------------+
| desc_ring                        |
|  +----------------------------+  |
|  | count_bits = N             |  |  --> 2^N 个描述符槽位
|  | descs[2^N]  (prb_desc)     |  |  --> 描述符数组（状态+数据块位置）
|  | infos[2^N]  (printk_info)  |  |  --> 元数据数组（1:1 对应描述符）
|  | head_id     (atomic_long)  |  |  --> 最新描述符 ID
|  | tail_id     (atomic_long)  |  |  --> 最旧描述符 ID
|  | last_finalized_seq          |  |  --> 最后已 finalized 的序列号
|  +----------------------------+  |
|                                  |
| text_data_ring                   |
|  +----------------------------+  |
|  | size_bits = M              |  |  --> 数据区大小 2^M 字节
|  | data[2^M]  (char *)        |  |  --> 文本数据字节数组
|  | head_lpos  (atomic_long)   |  |  --> 最新数据块逻辑位置
|  | tail_lpos  (atomic_long)   |  |  --> 最旧数据块逻辑位置
|  +----------------------------+  |
|                                  |
| fail  (atomic_long_t)            |  --> 预留失败计数
+----------------------------------+
```

### 4.3 描述符环（desc_ring）

```c
// kernel/printk/printk_ringbuffer.h:80-87
struct prb_desc_ring {
    unsigned int     count_bits;          // 2^count_bits 个描述符
    struct prb_desc  *descs;             // 描述符数组
    struct printk_info *infos;           // 元数据数组
    atomic_long_t    head_id;            // 头部描述符 ID
    atomic_long_t    tail_id;            // 尾部描述符 ID
    atomic_long_t    last_finalized_seq; // 最后 finalized 的序列号
};
```

单个描述符：

```c
// kernel/printk/printk_ringbuffer.h:66-69
struct prb_desc {
    atomic_long_t           state_var;      // 高 2 位存状态，低位存 ID
    struct prb_data_blk_lpos text_blk_lpos; // 数据块在 text_data_ring 中的位置
};

// kernel/printk/printk_ringbuffer.h:56-59
struct prb_data_blk_lpos {
    unsigned long begin;  // 数据块起始逻辑位置
    unsigned long next;   // 下一数据块起始逻辑位置
};
```

#### 描述符状态机

```
                  prb_reserve()
  desc_reusable ----------------> desc_reserved
       ^                              |
       |                    prb_commit() / prb_final_commit()
       |                              v
       |              desc_committed -----> desc_finalized
       |                    |                     |
       |         (下一次 reserve 自动 finalize)   |
       +-------- desc_reusable <-----------------+
                 (缓冲区满时被回收)
```

状态编码（`kernel/printk/printk_ringbuffer.h:121-127`）：

```c
enum desc_state {
    desc_miss       = -1,   // ID 不匹配（伪状态）
    desc_reserved   = 0x0,  // 写入者正在使用
    desc_committed  = 0x1,  // 已提交，可再次打开（续行）
    desc_finalized  = 0x2,  // 最终提交，不可修改，读者可见
    desc_reusable   = 0x3,  // 可复用（已超出缓冲区范围）
};
```

状态存储在 `state_var` 的高 2 位（`kernel/printk/printk_ringbuffer.h:131-137`）：

```c
#define DESC_SV_BITS      BITS_PER_LONG
#define DESC_FLAGS_SHIFT  (DESC_SV_BITS - 2)
#define DESC_FLAGS_MASK   (3UL << DESC_FLAGS_SHIFT)
#define DESC_STATE(sv)    (3UL & (sv >> DESC_FLAGS_SHIFT))
#define DESC_SV(id, state) (((unsigned long)state << DESC_FLAGS_SHIFT) | id)
#define DESC_ID_MASK      (~DESC_FLAGS_MASK)
#define DESC_ID(sv)       ((sv) & DESC_ID_MASK)
```

### 4.4 元数据结构 printk_info

```c
// kernel/printk/printk_ringbuffer.h:18-33
struct printk_info {
    u64   seq;          // 全局递增序列号（由 ringbuffer 代码分配）
    u64   ts_nsec;      // 纳秒时间戳
    u16   text_len;     // 文本消息长度
    u8    facility;     // syslog facility（LOG_KERN=0, LOG_USER=1 等）
    u8    flags:5;      // 内部标志（LOG_NEWLINE/LOG_CONT/LOG_FORCE_CON）
    u8    level:3;      // syslog 级别（0~7）
    u32   caller_id;    // 线程 PID 或 CPU ID（最高位区分）

    // 可选扩展（CONFIG_PRINTK_EXECUTION_CTX）
    u32   caller_id2;   // caller_id 的补充信息
    char  comm[TASK_COMM_LEN]; // 生成消息的任务名

    struct dev_printk_info dev_info; // 设备子系统/设备名
};
```

`caller_id` 编码规则（`kernel/printk/printk.c:2136-2142`）：

```c
#define CALLER_ID_MASK 0x80000000

static inline u32 printk_caller_id(void)
{
    return in_task() ? task_pid_nr(current) :
        CALLER_ID_MASK + smp_processor_id();
}
```

- Bit31=0：任务上下文，低 31 位为 PID
- Bit31=1：中断/NMI 上下文，低 31 位为 CPU ID

### 4.5 记录访问接口 printk_record

```c
// kernel/printk/printk_ringbuffer.h:49-53
struct printk_record {
    struct printk_info *info;         // 指向 desc_ring.infos 中的元数据
    char               *text_buf;     // 指向文本缓冲区
    unsigned int        text_buf_size;// 文本缓冲区大小
};
```

写入操作的预留句柄：

```c
// kernel/printk/printk_ringbuffer.h:113-118
struct prb_reserved_entry {
    struct printk_ringbuffer *rb;       // 所属 ringbuffer
    unsigned long             irqflags; // 保存的中断标志（用于原子操作）
    unsigned long             id;       // 预留的描述符 ID
    unsigned int              text_space; // 占用的文本数据空间
};
```

### 4.6 初始化与静态缓冲区

内核在编译时就预分配了静态日志缓冲区（`kernel/printk/printk.c:503-524`）：

```c
#define __LOG_BUF_LEN (1 << CONFIG_LOG_BUF_SHIFT)  // 默认 2^17 = 128KB
static char __log_buf[__LOG_BUF_LEN] __aligned(LOG_ALIGN);
static char *log_buf = __log_buf;
static u32 log_buf_len = __LOG_BUF_LEN;

#define PRB_AVGBITS 5  // 假设消息平均长度 32 字节

// 静态初始化的 printk_ringbuffer
// descbits = CONFIG_LOG_BUF_SHIFT - 5（例如 128KB -> 12 位 -> 4096 个描述符）
// avgtextbits = 5
_DEFINE_PRINTKRB(printk_rb_static, CONFIG_LOG_BUF_SHIFT - PRB_AVGBITS,
                 PRB_AVGBITS, &__log_buf[0]);

// 动态分配的 ringbuffer（setup_log_buf 后使用）
static struct printk_ringbuffer printk_rb_dynamic;

// 全局指针（初始指向静态版本）
struct printk_ringbuffer *prb = &printk_rb_static;
```

`_DEFINE_PRINTKRB` 宏（`kernel/printk/printk_ringbuffer.h:255-293`）在编译时完成整个 ringbuffer 的初始化，包括描述符数组和数据环的头尾指针。初始化时 tail 指向最后一个描述符（作为空缓冲区的 bootstrap），满足以下三个需求：
- Req1：tail 始终指向已有的（committed/reusable）描述符
- Req2：读者看到的初始状态是空缓冲区
- Req3：第一条消息的序列号为 0

`setup_log_buf()` 在内核初始化阶段（`kernel/printk/printk.c:1149`）被调用两次：
1. 早期调用（`early=1`）：在 `setup_arch()` 时建立初始缓冲区
2. 第二次调用（`early=0`）：percpu 区域就绪后，分配最终大小的缓冲区并迁移现有消息

### 4.7 无锁并发写入原理

读写操作使用原子 CAS（`cmpxchg`）操作，配合精心设计的内存序（memory barrier）。在 `printk_ringbuffer.c` 中，以 `LMM(function:letter)` 注释标注了 12 对 barrier pairs：

**写入流程**：
1. `prb_reserve()`：原子推进 `head_id`，分配描述符和数据块，置为 `desc_reserved`
2. 写入数据（文本内容 + printk_info 元数据）
3. `prb_commit()`：置为 `desc_committed`（未完结的续行消息）
4. `prb_final_commit()`：置为 `desc_finalized`（完整消息，读者可见）

**读取流程**：
1. 读者从 `tail_id` 开始遍历
2. 验证描述符状态（`desc_committed` 或 `desc_finalized`）
3. 验证数据块 ID 与描述符的对应关系
4. 读取 `printk_info`（元数据）和文本数据

**缓冲区满时**：
- 将最旧描述符置为 `desc_reusable`
- 推进 `tail_id`
- 新写入者复用该描述符和数据块

**ABA 问题的应对**（`printk_ringbuffer.c:243-259`）：
- 描述符和数据块均使用 ID（数组索引 + 环绕计数），而非简单指针
- 在 32 位系统上，额外使用 `cmpxchg`（即使 `set` 已足够）进行状态检查
- 理论上 32 位系统若在 NMI 中产生 400 万条 1KB 消息可能触发 ABA，实际极不可能

---

## 5. Console 子系统

### 5.1 struct console 数据结构

`struct console` 是 Console 驱动的核心描述符，定义在 `include/linux/console.h:338-456`：

```c
struct console {
    char    name[16];        // Console 名称（如 "ttyS", "tty", "netcon"）

    // Legacy console 回调
    void (*write)(struct console *co, const char *s, unsigned int count);
    int  (*read)(struct console *co, char *s, unsigned int count);
    struct tty_driver *(*device)(struct console *co, int *index);
    void (*unblank)(void);
    int  (*setup)(struct console *co, char *options);
    int  (*exit)(struct console *co);
    int  (*match)(struct console *co, char *name, int idx, char *options);

    short         flags;     // CON_* 标志集合（short，与 cons_flags 对应）
    short         index;     // 端口号/设备索引
    int           cflag;     // TTY 控制标志
    uint          ispeed;    // 输入波特率
    uint          ospeed;    // 输出波特率
    u64           seq;       // legacy 模式：下一条待打印记录的序列号
    unsigned long dropped;   // 丢弃记录计数
    void         *data;      // 驱动私有数据
    struct hlist_node node;  // 链表节点（console_list）

    // nbcon 专用成员
    void (*write_atomic)(struct console *con, struct nbcon_write_context *wctxt);
    void (*write_thread)(struct console *con, struct nbcon_write_context *wctxt);
    void (*device_lock)(struct console *con, unsigned long *flags);
    void (*device_unlock)(struct console *con, unsigned long flags);

    atomic_t          nbcon_state;        // prio/cpu/unsafe 原子状态
    atomic_long_t     nbcon_seq;          // nbcon 下一条待打印记录序列号
    struct nbcon_context nbcon_device_ctxt; // 非打印操作使用的上下文
    atomic_long_t     nbcon_prev_seq;     // 前任持有者的序列号
    struct printk_buffers *pbufs;         // nbcon 私有格式化缓冲区
    struct task_struct    *kthread;       // nbcon 打印线程
    struct rcuwait         rcuwait;       // 线程唤醒 RCU-safe 等待对象
    struct irq_work        irq_work;      // 延迟唤醒线程的 irq_work
};
```

### 5.2 Console 标志（cons_flags）

```c
// include/linux/console.h:184-194
enum cons_flags {
    CON_PRINTBUFFER  = BIT(0),  // 注册时回放已有消息（避免重复）
    CON_CONSDEV      = BIT(1),  // 对应 /dev/console
    CON_ENABLED      = BIT(2),  // 允许打印
    CON_BOOT         = BIT(3),  // 早期引导 console（real console 注册后自动注销）
    CON_ANYTIME      = BIT(4),  // 可在 OFFLINE CPU 上调用 write()
    CON_BRL          = BIT(5),  // 盲文设备（不接收普通 printk 消息）
    CON_EXTENDED     = BIT(6),  // 支持 /dev/kmsg 扩展格式输出
    CON_SUSPENDED    = BIT(7),  // 已暂停（write 回调不可调用）
    CON_NBCON        = BIT(8),  // nbcon 架构（无需 console_lock）
    CON_NBCON_ATOMIC_UNSAFE = BIT(9), // write_atomic 不安全，仅 panic flush 使用
};
```

### 5.3 register_console

`register_console` 将新的 console 驱动注册到系统（`kernel/printk/printk.c:4060`）。注册流程：

```
register_console(newcon)
    |
    +-- console_list_lock()（获取 console_mutex）
    |
    +-- 检查是否已注册（防重复）
    |
    +-- 如果是 CON_BOOT 但已有 real console -> 拒绝注册
    |
    +-- CON_NBCON: 分配 nbcon 缓冲区（nbcon_alloc）
    |
    +-- 确定初始序列号（get_init_console_seq）
    |   - 有 boot console 且是 real console: 跳过已打印消息
    |   - 有 CON_PRINTBUFFER: 从缓冲区头开始（回放所有消息）
    |   - 否则: 从最新消息之后开始（只打印新消息）
    |
    +-- 插入 console_list（hlist）
    |
    +-- 设置 have_legacy_console / have_nbcon_console / have_boot_console
    |
    +-- 如果有已注册的 boot console 且新注册是 real console:
    |   注销所有 boot console（unregister_console_locked）
    |
    +-- console_list_unlock()
    |
    +-- 触发消息回放（如果 CON_PRINTBUFFER）
```

Console 的全局链表和锁（`kernel/printk/printk.c:90-99`）：

```c
static DEFINE_MUTEX(console_mutex);     // 保护 console_list 更新和 flags 更新
static DEFINE_SEMAPHORE(console_sem, 1);// 串行化 console 打印（legacy 路径）
HLIST_HEAD(console_list);              // 全局 console 链表
DEFINE_STATIC_SRCU(console_srcu);      // 用于读者的 SRCU 保护（无锁遍历）
```

三把锁的分工：
- `console_mutex`：保护 console_list 结构性修改（注册/注销/flags 更新）
- `console_sem`（即 `console_lock`）：串行化 legacy 打印输出
- `console_srcu`：允许读者在无锁下安全遍历 console_list

### 5.4 Legacy Console 打印流程

Legacy console 路径使用 `console_sem` 信号量（即 `console_lock`）串行化打印（`kernel/printk/printk.c:3407`）：

```
console_unlock()
    |
    v
__console_flush_and_unlock()
    |
    v
loop:
    prb_read_valid(prb, seq, &r)   --> 从 ringbuffer 读取下一条记录
    |
    +-- record_print_text(&r, ...) --> 格式化带前缀的输出文本
    |                                  (添加时间戳/caller_id 前缀，处理多行)
    |
    +-- for_each_console_srcu(con):
    |       if (!console_is_usable(con, ...)) continue;
    |       con->write(con, text, len)  --> 调用驱动的 write 回调
    |
    +-- console_lock_spinning_disable_and_check()
    |   --> 如果有等待者，移交 console_lock 给等待者
    |
    seq++; 继续循环
```

`console_lock_spinning_enable/disable` 是减少软锁死的机制（`kernel/printk/printk.c:1882-1968`）：当前持锁者标记自己（`console_owner = current`），其他等待者可以通过 `console_trylock_spinning()` 自旋等待接管 lock，避免当前持锁者必须完成所有打印任务才能返回。

### 5.5 串口 Console 驱动

串口 Console 通过 `uart_console` 框架实现（`drivers/tty/serial/`），注册流程：

```c
// 以 8250 UART 为例
static struct console serial8250_console = {
    .name  = "ttyS",
    .write = serial8250_console_write,  // 实际写入串口寄存器
    .device = uart_console_device,
    .setup = serial8250_console_setup,
    .exit  = serial8250_console_exit,
    .match = uart_match_console,
    .flags = CON_PRINTBUFFER | CON_ANYTIME,
    .index = -1,
};
```

串口写操作（`serial8250_console_write`）直接操作 UART 硬件寄存器，逐字节轮询发送（polling mode），这正是为什么 console 输出在某些情况下会显著影响系统性能。

### 5.6 VGA Console

VGA console（`drivers/video/console/vgacon.c`）通过 `struct consw`（`include/linux/console.h:83-120`）定义回调，与 Virtual Terminal（VT）层交互：

```c
// include/linux/console.h:83-120
struct consw {
    struct module *owner;
    const char *(*con_startup)(void);
    void (*con_init)(struct vc_data *vc, bool init);
    void (*con_putcs)(struct vc_data *vc, const u16 *s,
                      unsigned int count, unsigned int ypos, unsigned int xpos);
    // 其他回调：con_clear, con_cursor, con_scroll, con_blank...
};

extern const struct consw vga_con;    // VGA 文字 console（vgacon.c）
extern const struct consw dummy_con;  // 哑 console（无输出）
```

VGA console 向 console 框架注册一个独立的 `struct console`（名为 `tty0`），其 write 回调最终调用 VT 层的 `do_con_write()`，后者再调用 `consw->con_putcs` 写入 VGA 显存。

---

## 6. NMI 安全与 PRINTK_SAFE 机制

### 6.1 问题背景

NMI（Non-Maskable Interrupt，不可屏蔽中断）上下文中，几乎所有的锁操作都不安全——因为 NMI 可以打断任何执行上下文，如果 NMI 处理程序尝试获取一个已被打断上下文持有的锁，就会死锁。

传统 printk 依赖 `logbuf_lock` 自旋锁，在 NMI 中调用 printk 是危险的。新的无锁 `printk_ringbuffer` 使得写入操作本身是 NMI 安全的（使用 `atomic_cmpxchg`），但 console 刷出部分仍然依赖锁，需要特殊处理。

### 6.2 PRINTK_SAFE 上下文

`printk_safe.c` 实现了一套 per-CPU 上下文计数机制（`kernel/printk/printk_safe.c:33-57`）：

```c
static DEFINE_PER_CPU(int, printk_context);

void __printk_safe_enter(void)
{
    this_cpu_inc(printk_context);  // 进入"安全"上下文（延迟 console 刷出）
}

void __printk_safe_exit(void)
{
    this_cpu_dec(printk_context);  // 退出
}

void __printk_deferred_enter(void)
{
    cant_migrate();        // 禁止 CPU 迁移（保持 per-CPU 状态一致）
    __printk_safe_enter();
}
```

对应的 irqsave 版本（`kernel/printk/internal.h:81-91`）：

```c
#define printk_safe_enter_irqsave(flags)    \
    do {                                    \
        local_irq_save(flags);              \
        __printk_safe_enter();              \
    } while (0)

#define printk_safe_exit_irqrestore(flags)  \
    do {                                    \
        __printk_safe_exit();               \
        local_irq_restore(flags);           \
    } while (0)
```

这些宏被用于 console 锁操作的内部实现（`kernel/printk/printk.c:328-348`），以防止在 console 锁操作过程中发生 printk 递归。

### 6.3 is_printk_legacy_deferred：判断是否需要延迟

在 `kernel/printk/printk_safe.c:59-73` 中：

```c
bool is_printk_legacy_deferred(void)
{
    return (force_legacy_kthread()        ||  // PREEMPT_RT: 总是延迟
            this_cpu_read(printk_context) ||  // 在 printk_safe 区域内
            in_nmi()                      ||  // NMI 上下文
            is_printk_cpu_sync_owner());      // 持有 cpu_sync 锁
}
```

当此函数返回 true 时，`printk_get_console_flush_type()` 会将 `ft.legacy_direct = false`，改为 `ft.legacy_offload = true`，让 console 刷出通过 `irq_work` 延迟执行。

### 6.4 deferred_printk 流程

当处于 NMI 或 `printk_safe` 上下文时，消息写入仍然通过无锁 ringbuffer 完成，但 console 刷出通过 `irq_work` 机制延迟到 IRQ 尾部执行：

```
NMI/printk_safe 上下文中的 printk()
    |
    +-- vprintk_store()  --> 无锁写入 ringbuffer（NMI 安全）
    |
    +-- ft.legacy_direct = false（is_printk_legacy_deferred() = true）
    |
    +-- ft.legacy_offload = true
    |
    +-- defer_console_output()
            |
            v
        irq_work_queue(&defer_console_output_irq_work)
            |
            v  （IRQ 返回时，或 irq_work 调度时执行）
        __wake_up_klogd()
            |
            v
        唤醒 syslogd/klogd 进程，或触发 console_unlock 路径
```

### 6.5 force_console

`printk_force_console_enter/exit` 提供了一种强制输出到 console 的机制（忽略 `console_loglevel`），用于内核 panic 等紧急情况（`kernel/printk/printk_safe.c:16-31`）：

```c
static atomic_t force_con;

void printk_force_console_enter(void)  { atomic_inc(&force_con); }
void printk_force_console_exit(void)   { atomic_dec(&force_con); }
bool is_printk_force_console(void)     { return atomic_read(&force_con); }
```

当 `is_printk_force_console()` 为真时，`vprintk_store` 会为记录设置 `LOG_FORCE_CON` 标志（`kernel/printk/internal.h:56`），绕过 `suppress_message_printing()` 的级别过滤。

---

## 7. /dev/kmsg 与 /proc/kmsg 接口

### 7.1 /dev/kmsg 设计

`/dev/kmsg` 是用户空间访问内核日志的主要接口，提供结构化的日志流。其 `file_operations` 定义在 `kernel/printk/printk.c:962-969`：

```c
const struct file_operations kmsg_fops = {
    .open        = devkmsg_open,
    .read        = devkmsg_read,
    .write_iter  = devkmsg_write,
    .llseek      = devkmsg_llseek,
    .poll        = devkmsg_poll,
    .release     = devkmsg_release,
};
```

每个打开 `/dev/kmsg` 的文件描述符都有独立的读取位置（`struct devkmsg_user`，`kernel/printk/printk.c:719-724`）：

```c
struct devkmsg_user {
    atomic64_t         seq;   // 当前读取位置（序列号）
    struct ratelimit_state rs;// 写入速率限制（防止用户注入洪泛）
    struct mutex       lock;  // 保护此结构的读取操作
    struct printk_buffers pbufs; // 格式化缓冲区（outbuf 2048 + scratchbuf 1024）
};
```

### 7.2 /dev/kmsg 读取格式

`/dev/kmsg` 的输出格式（`kernel/printk/printk.c:428-436`）：

```
<level>,<seq>,<timestamp>,<contflag>[,<optional_fields>];<message text>\n
 [optional key=value pairs, one per line, prefixed with space]\n
```

例如：
```
6,1234,5678901234,-;kernel: some info message
 SUBSYSTEM=pci
 DEVICE=+pci:0000:00:01.0
```

字段含义：
- `level`：`(facility << 3) | level`（与 syslog 格式兼容）
- `seq`：序列号
- `timestamp`：微秒时间戳（从 `ts_nsec / 1000` 得到）
- `contflag`：`c`（续行）或 `-`（普通）

实现在 `info_print_ext_header`（`kernel/printk/printk.c:641-660`）：

```c
static ssize_t info_print_ext_header(char *buf, size_t size,
                                     struct printk_info *info)
{
    u64 ts_usec = info->ts_nsec;
    char caller[20];
#ifdef CONFIG_PRINTK_CALLER
    u32 id = info->caller_id;
    snprintf(caller, sizeof(caller), ",caller=%c%u",
             id & 0x80000000 ? 'C' : 'T', id & ~0x80000000);
#else
    caller[0] = '\0';
#endif
    do_div(ts_usec, 1000);

    return scnprintf(buf, size, "%u,%llu,%llu,%c%s;",
                     (info->facility << 3) | info->level,
                     info->seq,
                     ts_usec,
                     info->flags & LOG_CONT ? 'c' : '-',
                     caller);
}
```

### 7.3 /dev/kmsg 写入

用户空间可以向 `/dev/kmsg` 写入消息注入内核日志（`kernel/printk/printk.c:739-798`）：

```c
static ssize_t devkmsg_write(struct kiocb *iocb, struct iov_iter *from)
{
    // 消息长度不得超过 PRINTKRB_RECORD_MAX (1024 字节)
    if (len > PRINTKRB_RECORD_MAX)
        return -EINVAL;

    // 如果 devkmsg_log=off（命令行设置），禁止所有写入
    if (devkmsg_log & DEVKMSG_LOG_MASK_OFF)
        return len;

    // 速率限制（devkmsg_log=ratelimit 时，默认模式）
    if (!(devkmsg_log & DEVKMSG_LOG_MASK_ON)) {
        if (!___ratelimit(&user->rs, current->comm))
            return ret;
    }

    // 解析可选的 syslog 优先级前缀 "<N>"
    if (line[0] == '<') {
        u = simple_strtoul(line + 1, &endp, 10);
        if (endp && endp[0] == '>') {
            level = LOG_LEVEL(u);
            if (LOG_FACILITY(u) != 0)
                facility = LOG_FACILITY(u);
        }
    }

    // 强制 facility 为 LOG_USER（facility=1），区分内核和用户注入消息
    devkmsg_emit(facility, level, "%s", line);
}
```

`devkmsg_log` 的控制（`kernel/printk/printk.c:139-198`）：
- 默认（ratelimit）：速率限制写入
- `printk.devkmsg=on`：允许无限制写入
- `printk.devkmsg=off`：禁止写入，且一旦通过命令行设置则不可通过 sysctl 更改（`DEVKMSG_LOG_MASK_LOCK`）

### 7.4 /dev/kmsg seek 语义

```c
// kernel/printk/printk.c:870-898
static loff_t devkmsg_llseek(struct file *file, loff_t offset, int whence)
{
    switch (whence) {
    case SEEK_SET:
        // 定位到第一条有效记录
        atomic64_set(&user->seq, prb_first_valid_seq(prb));
        break;
    case SEEK_DATA:
        // 定位到最后一次 dmesg -c（SYSLOG_ACTION_CLEAR）后的第一条记录
        // 读取 clear_seq（latched_seq，无锁双拷贝实现）
        atomic64_set(&user->seq, latched_seq_read_nolock(&clear_seq));
        break;
    case SEEK_END:
        // 定位到最新记录之后（只读新消息）
        atomic64_set(&user->seq, prb_next_seq(prb));
        break;
    }
}
```

### 7.5 /proc/kmsg

`/proc/kmsg` 是传统接口，由 `fs/proc/kmsg.c` 实现，通过 `do_syslog()` 访问同一日志缓冲区。与 `/dev/kmsg` 的主要区别：

| 特性 | /dev/kmsg | /proc/kmsg |
|------|-----------|------------|
| 访问方式 | 每进程独立游标（`devkmsg_user.seq`） | 全局共享游标（`syslog_seq`） |
| 数据格式 | 结构化（`level,seq,ts,flag;msg`） | 纯文本（`<level>[ts] msg`） |
| 多读者 | 支持（各自独立序列号） | 不支持（共享 `syslog_seq`） |
| 权限 | `CAP_SYSLOG` 或 `dmesg_restrict=0` | 同左 |
| 写入 | 支持注入消息 | 不支持 |
| poll 支持 | 是 | 是 |

---

## 8. syslog 系统调用

`syslog(2)` 系统调用通过 `do_syslog()` 实现（`kernel/printk/printk.c:1740-1855`）：

```c
// kernel/printk/printk.c:1853-1856
SYSCALL_DEFINE3(syslog, int, type, char __user *, buf, int, len)
{
    return do_syslog(type, buf, len, SYSLOG_FROM_READER);
}
```

支持的操作（`type` 参数）：

| type 值 | 宏名 | 功能 |
|---------|------|------|
| 0 | `SYSLOG_ACTION_CLOSE` | 关闭日志（无实际操作） |
| 1 | `SYSLOG_ACTION_OPEN` | 打开日志（无实际操作） |
| 2 | `SYSLOG_ACTION_READ` | 阻塞读取新消息（`syslog_seq` 跟踪位置） |
| 3 | `SYSLOG_ACTION_READ_ALL` | 读取所有消息（不更新读取位置） |
| 4 | `SYSLOG_ACTION_READ_CLEAR` | 读取所有消息并清除 |
| 5 | `SYSLOG_ACTION_CLEAR` | 清除日志（推进 `clear_seq`） |
| 6 | `SYSLOG_ACTION_CONSOLE_OFF` | 禁止 console 输出（保存并设置最小 loglevel） |
| 7 | `SYSLOG_ACTION_CONSOLE_ON` | 恢复 console 输出 |
| 8 | `SYSLOG_ACTION_CONSOLE_LEVEL` | 设置 `console_loglevel` |
| 9 | `SYSLOG_ACTION_SIZE_UNREAD` | 获取未读消息大小（字节数） |
| 10 | `SYSLOG_ACTION_SIZE_BUFFER` | 获取日志缓冲区总大小（`log_buf_len`） |

权限检查（`kernel/printk/printk.c:617-633`）：

```c
static int check_syslog_permissions(int type, int source)
{
    // /proc/kmsg 在 open 时已完成权限检查，后续读取不再检查
    if (source == SYSLOG_FROM_PROC && type != SYSLOG_ACTION_OPEN)
        goto ok;

    if (syslog_action_restricted(type)) {
        if (capable(CAP_SYSLOG))
            goto ok;
        return -EPERM;
    }
ok:
    return security_syslog(type);  // LSM 钩子（如 SELinux）
}
```

`dmesg_restrict` 的作用（`kernel/printk/printk.c:603`）：

```c
int dmesg_restrict = IS_ENABLED(CONFIG_SECURITY_DMESG_RESTRICT);
```

当 `dmesg_restrict=1` 时，`syslog_action_restricted()` 对所有操作（除 READ_ALL 和 SIZE_BUFFER）均返回 true，要求 `CAP_SYSLOG` 权限，防止非特权用户获取系统信息（如内核地址空间布局，有助于防范信息泄露类攻击）。

`clear_seq` 的无锁实现使用 `seqcount_latch` 双拷贝技术（`kernel/printk/printk.c:482-562`）：

```c
struct latched_seq {
    seqcount_latch_t latch;
    u64              val[2];
};

static struct latched_seq clear_seq = {
    .latch  = SEQCNT_LATCH_ZERO(clear_seq.latch),
    .val[0] = 0,
    .val[1] = 0,
};

// 写入（需要 syslog_lock）
static void latched_seq_write(struct latched_seq *ls, u64 val)
{
    write_seqcount_latch_begin(&ls->latch);
    ls->val[0] = val;
    write_seqcount_latch(&ls->latch);
    ls->val[1] = val;
    write_seqcount_latch_end(&ls->latch);
}

// 读取（任意上下文，无锁）
static u64 latched_seq_read_nolock(struct latched_seq *ls)
{
    unsigned int seq, idx;
    u64 val;
    do {
        seq = read_seqcount_latch(&ls->latch);
        idx = seq & 0x1;
        val = ls->val[idx];
    } while (read_seqcount_latch_retry(&ls->latch, seq));
    return val;
}
```

---

## 9. pr_* 宏家族

`pr_*` 宏是 `printk` 的便捷包装，定义在 `include/linux/printk.h`。

### 9.1 基本宏

```c
// include/linux/printk.h:511-596
#define printk(fmt, ...) printk_index_wrap(_printk, fmt, ##__VA_ARGS__)

#define pr_emerg(fmt, ...)   printk(KERN_EMERG pr_fmt(fmt), ##__VA_ARGS__)
#define pr_alert(fmt, ...)   printk(KERN_ALERT pr_fmt(fmt), ##__VA_ARGS__)
#define pr_crit(fmt, ...)    printk(KERN_CRIT pr_fmt(fmt), ##__VA_ARGS__)
#define pr_err(fmt, ...)     printk(KERN_ERR pr_fmt(fmt), ##__VA_ARGS__)
#define pr_warn(fmt, ...)    printk(KERN_WARNING pr_fmt(fmt), ##__VA_ARGS__)
#define pr_notice(fmt, ...)  printk(KERN_NOTICE pr_fmt(fmt), ##__VA_ARGS__)
#define pr_info(fmt, ...)    printk(KERN_INFO pr_fmt(fmt), ##__VA_ARGS__)
#define pr_cont(fmt, ...)    printk(KERN_CONT fmt, ##__VA_ARGS__)
```

注意 `pr_cont` 不使用 `pr_fmt()`，因为续行消息应该紧跟在前一条消息后面，不应该有额外前缀。

### 9.2 pr_fmt 前缀机制

`pr_fmt` 是可在源文件开头重定义的宏，为所有 `pr_*` 消息添加统一前缀（`include/linux/printk.h:400-402`）：

```c
#ifndef pr_fmt
#define pr_fmt(fmt) fmt   // 默认：不添加前缀
#endif
```

内核源文件中常见用法（注意 `kernel/printk/printk.c` 自身第 20 行的定义）：

```c
// kernel/printk/printk.c:20
#define pr_fmt(fmt) KBUILD_MODNAME ": " fmt

// 其他驱动中的常见形式
#define pr_fmt(fmt) "mydriver: " fmt
#define pr_fmt(fmt) "[%s] " fmt, KBUILD_MODNAME
```

### 9.3 pr_debug 与 DYNAMIC_DEBUG

`pr_debug` 的行为取决于编译配置（`include/linux/printk.h:618-642`）：

```c
#if defined(CONFIG_DYNAMIC_DEBUG) || \
    (defined(CONFIG_DYNAMIC_DEBUG_CORE) && defined(DYNAMIC_DEBUG_MODULE))
    // 动态调试：运行时可通过 /sys/kernel/debug/dynamic_debug/control 开关
    #define pr_debug(fmt, ...) dynamic_pr_debug(fmt, ##__VA_ARGS__)
#elif defined(DEBUG)
    // 静态调试：编译时指定 -DDEBUG
    #define pr_debug(fmt, ...) printk(KERN_DEBUG pr_fmt(fmt), ##__VA_ARGS__)
#else
    // 完全禁用（但保留 gcc 格式检查）
    #define pr_debug(fmt, ...) no_printk(KERN_DEBUG pr_fmt(fmt), ##__VA_ARGS__)
#endif
```

`no_printk` 的实现（`include/linux/printk.h:131-136`）通过 `if (0)` 保留格式检查但零运行时开销：

```c
#define no_printk(fmt, ...)     \
({                              \
    if (0)                      \
        _printk(fmt, ##__VA_ARGS__); \
    0;                          \
})
```

### 9.4 限速宏（ratelimited）

```c
// include/linux/printk.h:698-710
#define printk_ratelimited(fmt, ...)                        \
({                                                          \
    static DEFINE_RATELIMIT_STATE(_rs,                      \
                                  DEFAULT_RATELIMIT_INTERVAL, \
                                  DEFAULT_RATELIMIT_BURST); \
    if (__ratelimit(&_rs))                                  \
        printk(fmt, ##__VA_ARGS__);                         \
})

#define pr_err_ratelimited(fmt, ...)  \
    printk_ratelimited(KERN_ERR pr_fmt(fmt), ##__VA_ARGS__)
#define pr_warn_ratelimited(fmt, ...) \
    printk_ratelimited(KERN_WARNING pr_fmt(fmt), ##__VA_ARGS__)
// 类似的还有 pr_info_ratelimited, pr_notice_ratelimited 等
```

默认限速参数：`DEFAULT_RATELIMIT_INTERVAL = 5*HZ`，`DEFAULT_RATELIMIT_BURST = 10`，即每 5 秒最多 10 条消息。`static` 局部变量确保每个调用点有独立的速率限制状态。

### 9.5 一次性宏（_once 系列）

```c
// include/linux/printk.h:649-691
#define printk_once(fmt, ...)    DO_ONCE_LITE(printk, fmt, ##__VA_ARGS__)

#define pr_emerg_once(fmt, ...)  printk_once(KERN_EMERG pr_fmt(fmt), ##__VA_ARGS__)
#define pr_alert_once(fmt, ...)  printk_once(KERN_ALERT pr_fmt(fmt), ##__VA_ARGS__)
#define pr_err_once(fmt, ...)    printk_once(KERN_ERR pr_fmt(fmt), ##__VA_ARGS__)
#define pr_warn_once(fmt, ...)   printk_once(KERN_WARNING pr_fmt(fmt), ##__VA_ARGS__)
#define pr_info_once(fmt, ...)   printk_once(KERN_INFO pr_fmt(fmt), ##__VA_ARGS__)
// 注意：没有 pr_cont_once，续行语义不适合一次性
```

`DO_ONCE_LITE` 使用静态布尔变量加上 `READ_ONCE/WRITE_ONCE` 确保只执行一次，无锁实现。

### 9.6 printk_index（静态分析支持）

`CONFIG_PRINTK_INDEX` 开启后（`include/linux/printk.h:406-458`），每个 `pr_*` 调用会在 `.printk_index` 段记录一个 `pi_entry`：

```c
struct pi_entry {
    const char *fmt;        // 格式字符串（编译期常量）
    const char *func;       // 调用函数名（__func__）
    const char *file;       // 源文件名（__FILE__）
    unsigned int line;      // 行号（__LINE__）
    const char *level;      // 级别（如 KERN_INFO，可能为 NULL）
    const char *subsys_fmt_prefix; // 子系统前缀（如 "%s %s: "）
} __packed;
```

这为静态分析工具提供了全局格式字符串索引，可用于消息可观测性工具、文档生成等。

---

## 10. dev_* 设备日志接口

### 10.1 设计目标

`dev_*` 系列宏（`include/linux/dev_printk.h`）在普通 `pr_*` 基础上添加设备标识信息，使内核日志中的设备相关消息可以关联到具体硬件设备。`dev_err(dev, fmt, ...)` 会自动在消息中附加 `dev->bus->name` 和设备名，并将这些信息存储到 `printk_info.dev_info` 中，使得 `udev`/`systemd` 等工具可以关联日志与设备。

### 10.2 dev_printk_info 结构

```c
// include/linux/dev_printk.h:24-30
#define PRINTK_INFO_SUBSYSTEM_LEN  16
#define PRINTK_INFO_DEVICE_LEN     48

struct dev_printk_info {
    char subsystem[PRINTK_INFO_SUBSYSTEM_LEN]; // 如 "pci", "usb", "block"
    char device[PRINTK_INFO_DEVICE_LEN];       // 如 "+pci:0000:00:01.0"
};
```

此结构嵌入在 `struct printk_info` 中（`kernel/printk/printk_ringbuffer.h:32`），随消息一起存储在环形缓冲区，通过 `/dev/kmsg` 的扩展格式（`msg_add_dict_text`，`kernel/printk/printk.c:683-696`）暴露给用户空间。

### 10.3 dev_* 宏定义

```c
// include/linux/dev_printk.h:147-160
#define dev_emerg(dev, fmt, ...)  \
    dev_printk_index_wrap(_dev_emerg, KERN_EMERG, dev, dev_fmt(fmt), ##__VA_ARGS__)
#define dev_crit(dev, fmt, ...)   \
    dev_printk_index_wrap(_dev_crit, KERN_CRIT, dev, dev_fmt(fmt), ##__VA_ARGS__)
#define dev_alert(dev, fmt, ...)  \
    dev_printk_index_wrap(_dev_alert, KERN_ALERT, dev, dev_fmt(fmt), ##__VA_ARGS__)
#define dev_err(dev, fmt, ...)    \
    dev_printk_index_wrap(_dev_err, KERN_ERR, dev, dev_fmt(fmt), ##__VA_ARGS__)
#define dev_warn(dev, fmt, ...)   \
    dev_printk_index_wrap(_dev_warn, KERN_WARNING, dev, dev_fmt(fmt), ##__VA_ARGS__)
#define dev_notice(dev, fmt, ...) \
    dev_printk_index_wrap(_dev_notice, KERN_NOTICE, dev, dev_fmt(fmt), ##__VA_ARGS__)
#define dev_info(dev, fmt, ...)   \
    dev_printk_index_wrap(_dev_info, KERN_INFO, dev, dev_fmt(fmt), ##__VA_ARGS__)
```

`dev_fmt(fmt)` 类似 `pr_fmt(fmt)`，可在驱动文件开头重定义（`include/linux/dev_printk.h:18-20`）：

```c
#ifndef dev_fmt
#define dev_fmt(fmt) fmt
#endif
```

### 10.4 底层实现路径

```
dev_err(dev, fmt, ...)
    --> _dev_err(dev, fmt, ...)          [drivers/base/core.c]
    --> dev_vprintk_emit(level, dev, fmt, args)
            |
            +-- 从 struct device 提取 subsystem 和设备名
            |   填充 struct dev_printk_info
            |
            +-- vprintk_emit(facility, level, &dev_info, fmt, args)
                    |
                    v
               vprintk_store(...)       [消息 + dev_info 一并存入 ringbuffer]
```

---

## 11. printk 延迟与 PREEMPT_RT 线程化

### 11.1 延迟机制层次

printk 的延迟/线程化有几个层次：

```
Layer 1: LOGLEVEL_SCHED
  - 调度器代码（scheduler path）使用 _printk_deferred()
  - 强制使用 legacy_offload（irq_work），避免在调度路径调用 up()
  - vprintk_emit 检测到 LOGLEVEL_SCHED 时强制 ft.legacy_direct = false

Layer 2: printk_deferred_enter/exit
  - 某些关键临界区（如 RCU、时钟代码）使用此对宏
  - 增加 per-CPU printk_context 计数
  - is_printk_legacy_deferred() 返回 true
  - console 刷出被延迟到 irq_work 上下文

Layer 3: CONFIG_PREEMPT_RT（实时内核）
  - force_legacy_kthread() 永远返回 true
  - 所有 legacy console 打印均在专用 kthread 中进行
  - 避免实时进程被 console 打印阻塞（uart polling 耗时数微秒至毫秒）
```

### 11.2 PREEMPT_RT 下的 printk 线程化

在 `CONFIG_PREEMPT_RT` 内核中（`kernel/printk/internal.h:30-34`）：

```c
#ifdef CONFIG_PREEMPT_RT
# define force_legacy_kthread() (true)  // RT: 总是使用专用 kthread 打印
#else
# define force_legacy_kthread() (false)
#endif
```

在 RT 内核中，`is_printk_legacy_deferred()` 始终返回 true（因为 `force_legacy_kthread()` 为 true），所有 legacy console 打印均通过 `defer_console_output()` 延迟到 legacy printer kthread。

nbcon console 在 RT 和非 RT 内核中均使用专用 kthread（`con->kthread`）进行普通打印，只在 NMI/panic 等紧急情况下才使用 `write_atomic()` 直接写入。

### 11.3 console_flush_type 决策逻辑

`printk_get_console_flush_type()`（`kernel/printk/internal.h:194-262`）根据当前上下文决定刷出策略：

```
当前优先级 = nbcon_get_default_prio()
    |
    +-- NBCON_PRIO_NORMAL（普通上下文）:
    |     nbcon console 有 kthread 且不在阻止期 -> ft.nbcon_offload
    |     nbcon console 无 kthread 或在阻止期   -> ft.nbcon_atomic
    |     legacy console + 非延迟上下文         -> ft.legacy_direct
    |     legacy console + 延迟上下文           -> ft.legacy_offload
    |
    +-- NBCON_PRIO_EMERGENCY（WARN/OOPS）:
    |     nbcon: ft.nbcon_atomic（直接原子打印）
    |     legacy: 同普通情况
    |
    +-- NBCON_PRIO_PANIC:
          nbcon: ft.nbcon_atomic（无 boot console 时）
          legacy: 如果 nbcon 正在打印，等待 legacy_allow_panic_sync 置位
                  否则 ft.legacy_direct
```

### 11.4 printk_deferred 接口

```c
// include/linux/printk.h:512-513
#define printk_deferred(fmt, ...) \
    printk_index_wrap(_printk_deferred, fmt, ##__VA_ARGS__)
```

`_printk_deferred`（`include/linux/printk.h:165`）是专为调度器/时钟代码设计的接口，注释明确写道 `_DO_NOT_USE_`（普通代码不应使用），通过设置 `LOGLEVEL_SCHED` 确保 console 刷出被延迟。

---

## 12. nbcon：无锁 Console 新架构

### 12.1 设计背景

Legacy console 路径依赖 `console_sem`（信号量），这在以下场景存在问题：
- 实时内核（PREEMPT_RT）：持有信号量的进程无法被抢占，导致优先级反转
- NMI/panic：无法安全地获取信号量
- 多核性能：串行化的 console 打印成为瓶颈

nbcon（Non-Blocking Console）由 John Ogness 和 Thomas Gleixner 设计（版权注明在 `kernel/printk/nbcon.c:1-3`），从根本上解决了上述问题。

### 12.2 nbcon_state 原子状态

所有状态存储在单个原子整数中（`include/linux/console.h:215-226`）：

```c
struct nbcon_state {
    union {
        unsigned int atom;
        struct {
            unsigned int prio         :  2; // 当前持有者的优先级（0=无人持有）
            unsigned int req_prio     :  2; // 等待者的请求优先级（友好交接信号）
            unsigned int unsafe       :  1; // 正在操作共享硬件资源
            unsigned int unsafe_takeover : 1; // 曾发生过 unsafe 强制接管
            unsigned int cpu          : 24; // 持有者所在 CPU
        };
    };
};

static_assert(sizeof(struct nbcon_state) <= sizeof(int));
```

### 12.3 nbcon 优先级

```c
// include/linux/console.h:248-254
enum nbcon_prio {
    NBCON_PRIO_NONE      = 0,  // 未持有 console
    NBCON_PRIO_NORMAL    = 1,  // 普通打印（kthread 上下文）
    NBCON_PRIO_EMERGENCY = 2,  // 紧急情况（WARN/OOPS）
    NBCON_PRIO_PANIC     = 3,  // panic 路径（最高优先级）
    NBCON_PRIO_MAX       = 4,
};
```

更高优先级的上下文可以接管（takeover）console 所有权，确保 panic 消息能够在任何情况下输出。

### 12.4 接管机制（三种方式）

如 `kernel/printk/nbcon.c:30-100` 注释所描述：

```
1. Direct acquire（直接获取）
   条件：console 未被持有，或持有者优先级更低且处于 safe 状态
   操作：atomic_cmpxchg(nbcon_state, old, new) 直接设置 prio 和 cpu

2. Friendly handover（友好交接）
   条件：持有者优先级更低但处于 unsafe 状态
   操作：
     请求者 a: 设置 req_prio 字段
     请求者 b: 自旋等待（有超时）持有者释放
     持有者:  在退出 unsafe 区域时检查 req_prio，主动清除 prio 字段
     请求者 c: 检测到 prio=0 后，通过 cmpxchg 获取所有权

3. Unsafe hostile takeover（不安全强制接管）
   条件：panic 路径中 allow_unsafe_takeover=true
   操作：强制 cmpxchg，即使 unsafe=1
   代价：console 可能进入不一致状态
         设置 unsafe_takeover=1 标记
         后续 nbcon_enter_unsafe() 将失败
   适用：panic() 的最后尝试，"hope and pray" 模式
```

### 12.5 write_atomic 与 write_thread 回调语义

```c
// include/linux/console.h:388
void (*write_atomic)(struct console *con, struct nbcon_write_context *wctxt);
```

`write_atomic` 可在**任何上下文**（包括 NMI）中调用，驱动实现必须：
1. 不使用任何锁（依赖 nbcon 所有权进行同步）
2. 使用 `nbcon_enter_unsafe/nbcon_exit_unsafe` 标记访问共享硬件资源的区间
3. 在 `nbcon_enter_unsafe` 失败时立即返回（所有权可能已被接管）
4. 可以使用 `nbcon_reacquire_nobuf()` 重新获取所有权，但注意缓冲区内容已失效

```c
// include/linux/console.h:394-408
void (*write_thread)(struct console *con, struct nbcon_write_context *wctxt);
```

`write_thread` 只在 task 上下文中调用（由 `con->kthread` 调用），可以使用 `device_lock/device_unlock` 回调进行设备层面的同步。

### 12.6 nbcon_write_context

```c
// include/linux/console.h:297-307
struct nbcon_write_context {
    struct nbcon_context __private ctxt;  // 内部 acquire/release 上下文
    char         *outbuf;    // 指向格式化文本的指针
    unsigned int  len;       // 文本长度
    bool          unsafe_takeover;  // 是否发生过 unsafe 接管

    // CONFIG_PRINTK_EXECUTION_CTX
    int    cpu;   // 消息生成时的 CPU
    pid_t  pid;   // 消息生成时的 PID
    char   comm[TASK_COMM_LEN]; // 消息生成时的进程名
};
```

---

## 13. 时间戳与 dmesg 格式

### 13.1 时间戳记录

时间戳使用 `local_clock()`（`kernel/printk/printk.c:2296`）在 `vprintk_store` 入口处获取，单位为纳秒：

```c
// 尽早获取时间戳，提供与调用者更接近的时间点
ts_nsec = local_clock();
```

`local_clock()` 读取 per-CPU 的单调时钟（不受 NTP 调整影响，底层通常使用 TSC/HPET），避免锁争用，适合在任何上下文中调用。

### 13.2 时间戳格式化

控制台输出中的时间戳格式（`kernel/printk/printk.c:1355-1361`）：

```c
static size_t print_time(u64 ts, char *buf)
{
    unsigned long rem_nsec = do_div(ts, 1000000000);
    // 格式：[    1.234567]（秒，6位微秒）
    return sprintf(buf, "[%5lu.%06lu]",
                   (unsigned long)ts, rem_nsec / 1000);
}
```

通过 `printk.time=1` 内核参数或 `CONFIG_PRINTK_TIME` 编译选项启用时间戳显示。

### 13.3 Caller ID 格式化

```c
// kernel/printk/printk.c:1364-1374
static size_t print_caller(u32 id, char *buf)
{
    char caller[12];
    snprintf(caller, sizeof(caller), "%c%u",
             id & 0x80000000 ? 'C' : 'T', id & ~0x80000000);
    // T1234  = 任务 PID 1234
    // C3     = CPU 3 上的中断上下文
    return sprintf(buf, "[%6s]", caller);
}
```

通过 `CONFIG_PRINTK_CALLER` 启用，在多线程调试和分析并发 printk 时极为有用。

### 13.4 完整前缀格式

`info_print_prefix`（`kernel/printk/printk.c:1376-1395`）组合生成前缀：

```
示例输出（syslog=true, time=true, caller=true）：

<6>[    1.234567] [  T42] network: eth0: link is up
 ^       ^           ^       ^
 |       |           |       +-- 消息文本（通过 pr_fmt 格式化）
 |       |           +-- caller ID（T=任务, C=CPU）
 |       +-- 时间戳
 +-- syslog 优先级（facility<<3|level）
```

### 13.5 消息截断处理

超出 `PRINTKRB_RECORD_MAX`（1024 字节）的消息会被截断（`kernel/printk/printk.c:582-600`）：

```c
static const char trunc_msg[] = "<truncated>";

static void truncate_msg(u16 *text_len, u16 *trunc_msg_len)
{
    // 单条消息不得超过总缓冲区的 1/4，防止单条消息过快被覆盖
    u32 max_text_len = log_buf_len / MAX_LOG_TAKE_PART;  // MAX_LOG_TAKE_PART=4
    if (*text_len > max_text_len)
        *text_len = max_text_len;

    *trunc_msg_len = strlen(trunc_msg);  // 11 字节
    if (*text_len >= *trunc_msg_len)
        *text_len -= *trunc_msg_len;     // 为截断提示腾出空间
    else
        *trunc_msg_len = 0;
}
```

截断后消息尾部附加 `<truncated>` 字符串，用于提示用户消息不完整。

---

## 14. 关键数据结构总览

```
printk 子系统关键数据结构关系图
=====================================

struct printk_ringbuffer *prb
  (全局指针，指向 printk_rb_static 或 printk_rb_dynamic)
    |
    +-- struct prb_desc_ring desc_ring
    |       |
    |       +-- struct prb_desc descs[2^N]
    |       |       |
    |       |       +-- atomic_long_t state_var    (高2位=状态, 低位=ID)
    |       |       +-- struct prb_data_blk_lpos text_blk_lpos
    |       |               +-- unsigned long begin (数据块起始逻辑位置)
    |       |               +-- unsigned long next  (下一数据块逻辑位置)
    |       |
    |       +-- struct printk_info infos[2^N]     (1:1 对应 descs)
    |               +-- u64    seq                 (全局序列号)
    |               +-- u64    ts_nsec             (纳秒时间戳)
    |               +-- u16    text_len            (文本长度)
    |               +-- u8     facility            (LOG_KERN=0, LOG_USER=1...)
    |               +-- u8     flags:5 / level:3   (标志位/日志级别)
    |               +-- u32    caller_id           (PID 或 CPU|BIT31)
    |               +-- struct dev_printk_info dev_info
    |                       +-- char subsystem[16]  ("pci", "usb"...)
    |                       +-- char device[48]     ("+pci:0000:00:01.0")
    |
    +-- struct prb_data_ring text_data_ring
            +-- unsigned int size_bits     (数据区大小 = 2^size_bits)
            +-- char *data                 (文本数据字节数组)
            +-- atomic_long_t head_lpos    (最新数据块逻辑位置)
            +-- atomic_long_t tail_lpos    (最旧数据块逻辑位置)

struct printk_record r           (写/读操作的工作结构，栈分配)
    +-- struct printk_info *info  (指向 desc_ring.infos 中的元素)
    +-- char *text_buf            (指向 text_data_ring.data 中的位置)
    +-- unsigned int text_buf_size

struct prb_reserved_entry e      (写入操作的预留句柄，栈分配)
    +-- struct printk_ringbuffer *rb   (所属 ringbuffer)
    +-- unsigned long irqflags         (保存的中断标志)
    +-- unsigned long id               (预留的描述符 ID)
    +-- unsigned int text_space        (占用的文本数据空间)

HLIST_HEAD(console_list)         (全局 console 链表，hlist 头)
    |
    +-- struct console con1
    |       +-- char name[16]            ("ttyS", "tty0", "netcon"...)
    |       +-- void (*write)(...)        (legacy write 回调)
    |       +-- void (*write_atomic)(...)  (nbcon atomic 回调，任意上下文)
    |       +-- void (*write_thread)(...) (nbcon kthread 回调，任务上下文)
    |       +-- short flags              (CON_ENABLED | CON_NBCON | CON_BOOT...)
    |       +-- u64 seq                  (legacy: 下一条待打印记录序列号)
    |       +-- atomic_long_t nbcon_seq  (nbcon: 下一条待打印记录序列号)
    |       +-- atomic_t nbcon_state     (prio:2/req_prio:2/unsafe:1/cpu:24)
    |       +-- struct task_struct *kthread (nbcon 打印线程)
    |       +-- struct rcuwait rcuwait   (RCU-safe kthread 唤醒等待)
    |
    +-- struct console con2
    ...

struct devkmsg_user              (每个 /dev/kmsg fd 的私有状态)
    +-- atomic64_t seq           (当前读取序列号，独立于其他 fd)
    +-- struct ratelimit_state rs (写入速率限制)
    +-- struct mutex lock        (保护读取操作的顺序性)
    +-- struct printk_buffers pbufs
            +-- char outbuf[2048]    (PRINTK_MESSAGE_MAX：格式化后的输出)
            +-- char scratchbuf[1024] (PRINTKRB_RECORD_MAX：原始记录读取缓冲)

struct printk_message            (printk_get_next_message 的输出容器)
    +-- struct printk_buffers *pbufs
    +-- unsigned int outbuf_len  (准备好的输出长度，0表示跳过)
    +-- u64 seq                  (对应的记录序列号)
    +-- unsigned long dropped    (从上次读取到此条之间丢失的记录数)

struct latched_seq clear_seq     (dmesg -c 的清除位置，无锁双拷贝)
    +-- seqcount_latch_t latch
    +-- u64 val[2]               (两个拷贝，交替更新)
```

---

## 15. 性能与调试考量

### 15.1 关键常量与限制

| 常量 | 值 | 定义位置 | 说明 |
|------|----|----------|------|
| `PRINTKRB_RECORD_MAX` | 1024 字节 | `kernel/printk/internal.h:51` | 单条消息最大长度 |
| `PRINTK_MESSAGE_MAX` | 2048 字节 | `kernel/printk/internal.h:48` | 带前缀的格式化消息最大长度 |
| `PRINTK_PREFIX_MAX` | 48/32 字节 | `kernel/printk/internal.h:39-41` | 前缀最大长度（有/无 CALLER 选项） |
| `PRINTK_MAX_RECURSION` | 3 | `kernel/printk/printk.c:2068` | 最大递归深度 |
| `MAX_CMDLINECONSOLES` | 8 | `kernel/printk/printk.c:365` | 命令行指定的最大 console 数 |
| `LOG_BUF_LEN_MAX` | 2^31 | `kernel/printk/printk.c:504` | 日志缓冲区最大值（2GB） |
| `PRB_AVGBITS` | 5 | `kernel/printk/printk.c:514` | 消息平均长度假设（32字节） |
| `DEFAULT_RATELIMIT_INTERVAL` | 5*HZ | `include/linux/ratelimit.h` | 默认限速时间窗口 |
| `DEFAULT_RATELIMIT_BURST` | 10 | `include/linux/ratelimit.h` | 默认限速突发数 |

### 15.2 性能开销分析

**写入路径开销（vprintk_store）**：
1. `vsnprintf` 两次调用：第一次预测大小（使用 8 字节前缀缓冲区）+ 第二次实际格式化
2. `local_clock()` 读取时间戳（TSC 读取，约数纳秒）
3. `atomic_cmpxchg` 操作（无锁预留，可能少量重试）
4. `memcpy`/`memmove` 将数据写入 ring buffer
5. 递归检查（per-CPU 计数器的原子读写）

**Console 刷出开销（legacy 路径）**：
- UART polling 写入：每字符约数十微秒（极慢，这是串口 console 的主要开销）
- `console_sem` 信号量争用：可能导致调用者睡眠等待
- `record_print_text()` 格式化：添加时间戳/caller 前缀，处理多行

**优化手段**：
- `printk_ratelimited`：限速，防止洪泛日志
- `printk_deferred/_printk_deferred`：延迟到 irq_work，减少关键路径延迟
- nbcon kthread：将打印完全移出调用者上下文
- `CONFIG_PRINTK=n`：完全禁用 printk（嵌入式系统节省空间与 CPU）
- 调整 `CONFIG_LOG_BUF_SHIFT`：增大缓冲区，减少消息丢失

### 15.3 vmcore 集成

`log_buf_vmcoreinfo_setup()`（`kernel/printk/printk.c:980-1037`）将 printk 相关的符号和结构体偏移导出到 vmcore（`/proc/vmcore`），供 `crash`、`makedumpfile` 等工具在 kdump 后提取内核日志：

```c
VMCOREINFO_SYMBOL(prb);                // 全局 ringbuffer 指针
VMCOREINFO_SYMBOL(printk_rb_static);   // 静态 ringbuffer 地址
VMCOREINFO_SYMBOL(clear_seq);          // 清除位置

// 导出所有结构体大小和字段偏移，供工具解析
VMCOREINFO_STRUCT_SIZE(printk_ringbuffer);
VMCOREINFO_OFFSET(printk_ringbuffer, desc_ring);
VMCOREINFO_OFFSET(printk_ringbuffer, text_data_ring);
VMCOREINFO_STRUCT_SIZE(prb_desc);
VMCOREINFO_OFFSET(prb_desc, state_var);
VMCOREINFO_OFFSET(prb_desc, text_blk_lpos);
// ... 以及 printk_info, prb_data_ring 的全部字段偏移
```

### 15.4 sysctl 参数

通过 `/proc/sys/kernel/` 可调节的参数（定义在 `kernel/printk/sysctl.c`）：

| 参数 | 对应变量 | 默认值 | 说明 |
|------|----------|--------|------|
| `printk` | `console_printk[4]` | `7 4 1 7` | 四个 loglevel 值 |
| `printk_delay` | `printk_delay_msec` | 0 | 每次 printk 后的毫秒延迟（调试用） |
| `dmesg_restrict` | `dmesg_restrict` | 0 或 1 | 限制非特权用户读取 dmesg |
| `printk_devkmsg` | `devkmsg_log_str` | `"ratelimit"` | 控制 /dev/kmsg 写入行为 |

### 15.5 调试技巧

**查看当前 loglevel**：
```bash
cat /proc/sys/kernel/printk
# 输出示例: 7  4  1  7
# 含义: console_loglevel=7, default=4, min=1, default_console=7
```

**临时提高 loglevel（显示 DEBUG 消息）**：
```bash
echo 8 > /proc/sys/kernel/printk
dmesg -n debug             # 等效方式
```

**监控实时日志**：
```bash
cat /dev/kmsg              # 阻塞读取，每条消息带完整结构化元数据
dmesg -w                   # 类似 tail -f
journalctl -k -f           # systemd 方式
```

**注入用户消息到内核日志**：
```bash
echo "test message" > /dev/kmsg
echo "<3>error message" > /dev/kmsg  # level 3 = KERN_ERR
echo "<6>info message" > /dev/kmsg   # level 6 = KERN_INFO
```

**查看 printk 限速统计**：
```bash
dmesg | grep "callbacks suppressed"  # 限速触发时的提示
```

**查看缓冲区使用情况**：
```bash
dmesg --raw | wc -c    # 当前日志总大小
cat /proc/sys/kernel/printk  # 获取缓冲区总大小（syslog ACTION_SIZE_BUFFER）
```

### 15.6 netconsole：网络 Console

`drivers/net/netconsole.c` 实现了通过 UDP 发送内核日志的 netconsole，这是远程调试无头系统（headless server）的重要工具。其 `struct console` 注册为常规 console，`write` 回调通过网络发送数据包，使用 `netpoll` 机制在无完整网络栈支持的情况下直接驱动网卡（轮询 NAPI）。配置方式：

```bash
# 静态配置（内核参数）
console=netcon netconsole=6666@192.168.1.2/eth0,514@192.168.1.1/ff:ff:ff:ff:ff:ff

# 动态配置（通过 configfs）
modprobe netconsole
mkdir /sys/kernel/config/netconsole/target1
echo "192.168.1.1" > /sys/kernel/config/netconsole/target1/remote_ip
echo 1 > /sys/kernel/config/netconsole/target1/enabled
```

---

## 小结

Linux 内核的 printk/日志系统经历了从简单的单 spinlock 保护字节数组，到精心设计的无锁多描述符环形缓冲区（`printk_ringbuffer`），再到支持任意上下文（包括 NMI）的 nbcon 架构的演进历程。

核心演进时间线：
- 1991：Linus 写下最初的 printk，简单字符串输出
- 1993：Ted Ts'o 引入日志级别和循环缓冲区
- 1999：Manfred Spraul 添加 SMP 同步
- 2004：引入 kmsg（structured log）
- 2012：引入 /dev/kmsg（userspace structured access）
- 2020（5.10）：John Ogness 引入无锁 `printk_ringbuffer`
- 2022+（John Ogness + Thomas Gleixner）：nbcon 架构，解决 PREEMPT_RT 下的打印问题

**关键设计决策**：
1. **无锁写入**：新版 ringbuffer 利用 `atomic_cmpxchg` 实现，允许多上下文并发写入
2. **关注点分离**：写入（`vprintk_store`）与刷出（console 路径）完全解耦
3. **上下文感知**：通过 `console_flush_type` 机制，根据当前上下文（NMI/IRQ/Task/RT）选择最安全的刷出策略
4. **向后兼容**：保留 legacy console 路径，新的 nbcon 路径并行存在
5. **结构化日志**：每条消息携带完整元数据（时间戳、级别、caller、设备信息），支持结构化查询和崩溃分析

---

*由 Claude Code 分析生成*

# Linux 时间子系统深度解析

> 基于 Linux Kernel 源码深度分析
> 关键路径：`kernel/time/` | `include/linux/` | `arch/x86/entry/vdso/`
> 内核版本：基于 6.x mainline

---

## 目录

1. [时间子系统概述](#1-时间子系统概述)
2. [时间基础概念](#2-时间基础概念)
3. [clocksource 时钟源](#3-clocksource-时钟源)
4. [clockevent 时钟事件设备](#4-clockevent-时钟事件设备)
5. [hrtimer 高精度定时器](#5-hrtimer-高精度定时器)
6. [timer wheel 低精度定时器](#6-timer-wheel-低精度定时器)
7. [tickless NO_HZ 动态时钟](#7-tickless-nohz-动态时钟)
8. [timekeeping 时间维护](#8-timekeeping-时间维护)
9. [vDSO 用户态加速](#9-vdso-用户态加速)
10. [NTP 与 PTP 时间同步](#10-ntp-与-ptp-时间同步)
11. [延迟函数](#11-延迟函数)
12. [总结与性能优化建议](#12-总结与性能优化建议)

---

## 1. 时间子系统概述

Linux 时间子系统是内核中横跨硬件抽象、内核内部调度与用户态接口的复杂体系。它需要回答三个核心问题：

- **现在是什么时间？**（wall clock / 墙上时钟）
- **过去了多少时间？**（monotonic clock / 单调时钟）
- **某个事件何时触发？**（timer / 定时器机制）

时间子系统的正确性直接影响调度精度、网络协议（TCP 超时、NTP 同步）、文件系统时间戳、实时应用以及安全机制（证书有效期）。

```
时间子系统全局分层视图：

  ┌─────────────────────────────────────────────────────────────┐
  │                         用 户 态                             │
  │  clock_gettime()   gettimeofday()   nanosleep()  adjtimex() │
  │        │                 │               │            │      │
  │   ─────┼─────────────────┼───────────────┼────────────┼──── │
  │        │   vDSO（无系统调用开销）          │            │      │
  └────────┼─────────────────┼───────────────┼────────────┼─────┘
           │                 │               │            │
  ┌────────▼─────────────────▼───────────────▼────────────▼─────┐
  │                       内 核 态                               │
  │  ┌──────────────┐  ┌────────────┐  ┌──────────┐  ┌───────┐  │
  │  │ POSIX 时钟API │  │timekeeping │  │ hrtimer  │  │  NTP  │  │
  │  │clock_gettime │  │(wall/mono) │  │(高精度)   │  │(同步)  │  │
  │  └──────┬───────┘  └─────┬──────┘  └────┬─────┘  └───┬───┘  │
  │         │                │               │             │      │
  │  ┌──────▼───────────────▼───────────────▼─────────────▼───┐  │
  │  │                  clocksource / clockevent               │  │
  │  │              (硬件抽象：读取计数 / 触发中断)              │  │
  │  └──────────────────────────────────────────────────────────┘  │
  └─────────────────────────────────────────────────────────────┘
           │                                     │
  ┌────────▼─────────────────────────────────────▼─────────────┐
  │                        硬 件 层                              │
  │      TSC         HPET       ACPI PM       LAPIC Timer        │
  │  (时间戳计数)  (高精度定时) (PM 计数)  (本地 APIC 定时器)     │
  └─────────────────────────────────────────────────────────────┘
```

### 各组件职责划分

| 层次     | 组件                     | 职责                                       |
|----------|--------------------------|------------------------------------------|
| 硬件层   | TSC、HPET、APIC Timer     | 提供自由运行计数器或可编程中断               |
| 抽象层   | clocksource              | 统一硬件计数器差异，提供时间读取接口          |
| 抽象层   | clock_event_device       | 统一定时中断设备，提供 oneshot/periodic 编程 |
| 维护层   | timekeeping              | 利用 clocksource 维护 wall/mono/boot/TAI  |
| 定时层   | hrtimer / timer wheel    | 高精度与低精度定时器，驱动内核事件           |
| 节能层   | NO_HZ (tickless)         | 空闲时停止周期 tick，降低功耗               |
| 用户层   | vDSO                     | 将常用时钟操作映射到用户态，避免系统调用      |
| 同步层   | NTP / PTP                | 软/硬件时间同步，维护频率和时间偏差          |

---

## 2. 时间基础概念

### 2.1 四种时钟语义

Linux 内核定义了多种逻辑时钟，它们的起点、连续性和受外部干扰的行为各不相同。

```
四种时钟的时间线关系：

  系统启动点                           现在
       │                               │
  ─────┼───────────────────────────────┼────────▶  时间轴
       │                               │
       │◄──── CLOCK_MONOTONIC ────────►│  从启动起不跳变，不含休眠
       │                               │
       │◄──── CLOCK_BOOTTIME  ────────►│  从启动起不跳变，含休眠时间
       │                               │
  ─────┼────────────────────────────── ┼ ──────  (NTP/settimeofday 可跳变)
  epoch│◄──── CLOCK_REALTIME ─────────►│  UTC 挂钟时间，含闰秒调整
  (UTC)│                               │
       │◄──── CLOCK_TAI      ─────────►│  UTC + TAI 偏移（无闰秒）
```

**CLOCK_REALTIME（实时时钟）**

表示 UTC 挂钟时间，以 Unix epoch（1970-01-01 00:00:00 UTC）为起点。可以被 `settimeofday()`、NTP 或 PTP 向前/向后跳变，不保证单调递增。适合记录绝对时间戳（文件时间戳、日志）。

**CLOCK_MONOTONIC（单调时钟）**

从系统启动到当前的单调递增时间，不受 NTP 跳变影响。NTP 的频率调整会平滑作用于单调时钟（通过 adjtime 机制）。系统挂起（suspend）期间时间暂停，因此恢复后单调时钟不包含休眠时长。适合测量时间间隔、超时计算。

**CLOCK_BOOTTIME（启动时间）**

与 CLOCK_MONOTONIC 类似，但包含系统挂起的时间。从系统启动计时，包含所有休眠阶段。适合需要精确统计系统运行总时长的场景，如电池使用监控。

**CLOCK_TAI（国际原子时）**

TAI（Temps Atomique International）与 UTC 的差值为整数秒的闰秒偏移（当前约 37 秒），TAI 不引入闰秒。适合需要无闰秒连续时间线的精密测量系统和金融系统。

```c
// 内核中 TAI 偏移维护
// kernel/time/timekeeping.c (通过 timekeeper.tai_offset 记录)
WRITE_ONCE(tk->offs_tai, ktime_add(tk->offs_real, ktime_set(tk->tai_offset, 0)));
```

### 2.2 完整 CLOCK_* 类型列表

```
POSIX / Linux 时钟 ID 完整列表：

  CLOCK_REALTIME          = 0   UTC 挂钟，可跳变
  CLOCK_MONOTONIC         = 1   单调递增，不含休眠
  CLOCK_PROCESS_CPUTIME_ID= 2   进程 CPU 时间
  CLOCK_THREAD_CPUTIME_ID = 3   线程 CPU 时间
  CLOCK_MONOTONIC_RAW     = 4   原始硬件频率，不受 NTP 调整
  CLOCK_REALTIME_COARSE   = 5   低精度实时（jiffies 粒度）
  CLOCK_MONOTONIC_COARSE  = 6   低精度单调（jiffies 粒度）
  CLOCK_BOOTTIME          = 7   单调递增，含休眠
  CLOCK_REALTIME_ALARM    = 8   实时闹钟，可唤醒系统
  CLOCK_BOOTTIME_ALARM    = 9   启动时间闹钟，可唤醒系统
  CLOCK_SGI_CYCLE         = 10  SGI 专用（已废弃）
  CLOCK_TAI               = 11  国际原子时（无闰秒）
  CLOCK_AUX               = 用户自定义辅助时钟（新增）
```

**CLOCK_MONOTONIC_RAW** 是一个重要的特殊时钟：它直接读取硬件计数，不受 NTP 的 `adjtimex()` 频率调整影响，因此可以用来诊断 NTP 到底在以多大的速率调整系统时钟。

### 2.3 时间表示：`timespec64` 与 `ktime_t`

内核内部使用两种时间表示，各有适用场景。

```
两种时间表示对比：

  timespec64（两字段结构体）：
  ┌──────────────────────────────────────┐
  │  tv_sec  : s64  (秒)                 │
  │  tv_nsec : long (纳秒，0~999999999)   │
  └──────────────────────────────────────┘
  大小：16 字节，适合跨越长时间跨度的绝对时间

  ktime_t（单个 64 位整数）：
  ┌──────────────────────────────────────────────┐
  │  s64 nanoseconds（有符号纳秒，统一表示）       │
  │  最大约 ±292 年                              │
  └──────────────────────────────────────────────┘
  大小：8 字节，适合高频运算路径（hrtimer、timekeeping）
```

**`timespec64`** 使用两个字段（秒 + 纳秒）表示时间，是 POSIX 标准的内核实现形式。`_64` 后缀表示使用 64 位秒字段，避免 2038 年问题。

**`ktime_t`** 实际上是 `typedef s64 ktime_t`，以纳秒为单位的单一整数。它使内核热路径（hrtimer 红黑树比较、timekeeping 运算）只需整数加减，无需处理秒/纳秒的进位。两者可以相互转换：

```c
// include/linux/ktime.h
static inline ktime_t timespec64_to_ktime(struct timespec64 ts)
{
    return ktime_set(ts.tv_sec, ts.tv_nsec);
}

static inline struct timespec64 ktime_to_timespec64(ktime_t kt)
{
    // 将纳秒整数拆分为秒+纳秒
}
```

### 2.4 jiffies 与 HZ

`jiffies` 是内核的粗粒度时间单位，每个 tick 递增一次。`HZ` 定义每秒 tick 数，常见值为 100、250、300、1000。

```c
// kernel/time/timer.c:60
__visible u64 jiffies_64 __cacheline_aligned_in_smp = INITIAL_JIFFIES;
```

jiffies 是时间轮和 `schedule_timeout()` 的时间单位。在 HZ=1000 时精度为 1ms，在 HZ=100 时精度为 10ms。

---

## 3. clocksource 时钟源

clocksource 是对"自由运行计数器"硬件的抽象层。它只负责读取当前计数值，不产生中断。timekeeping 层定期读取 clocksource，结合 mult/shift 转换，维护系统时间。

### 3.1 `struct clocksource` 结构体详解

```c
// include/linux/clocksource.h:101
struct clocksource {
    u64   (*read)(struct clocksource *cs);  // 读取当前计数值的回调
    u64   mask;          // 计数器位宽掩码（用于溢出处理）
    u32   mult;          // 周期→纳秒 乘法因子
    u32   shift;         // 周期→纳秒 右移位数
    u64   max_idle_ns;   // NO_HZ 模式下允许的最大空闲时间（ns）
    u32   maxadj;        // NTP 可调整 mult 的最大幅度（约 ±11%）
    u32   uncertainty_margin; // 每半秒的最大不确定性（ns）
    u64   max_cycles;    // 不会导致乘法溢出的最大 delta 周期数
    u64   max_raw_delta; // 用于负方向运动检测的最大 delta
    const char *name;    // 时钟源名称（如 "tsc", "hpet"）
    struct list_head list; // 注册链表节点
    u32   freq_khz;      // 频率（kHz）
    int   rating;        // 质量评级（越高越优先）
    enum clocksource_ids id;          // 时钟源 ID
    enum vdso_clock_mode vdso_clock_mode; // vDSO 使用的时钟模式
    unsigned long flags; // 特性标志位

    // 可选回调
    int  (*enable)(struct clocksource *cs);
    void (*disable)(struct clocksource *cs);
    void (*suspend)(struct clocksource *cs);
    void (*resume)(struct clocksource *cs);
    void (*mark_unstable)(struct clocksource *cs); // watchdog 标记不稳定时调用
    void (*tick_stable)(struct clocksource *cs);   // watchdog 稳定同步点

    // watchdog 内部字段（CLOCKSOURCE_WATCHDOG 保护）
    struct list_head wd_list;
    u64   cs_last;  // 上次 watchdog 检测的 clocksource 计数
    u64   wd_last;  // 上次 watchdog 检测的 watchdog 计数

    struct module *owner;
};
```

**rating 评级体系**（`include/linux/clocksource.h:57`）：

```
评级范围   含义
─────────────────────────────────────────
1   - 99  不适合实际使用，仅供启动/测试
100 - 199  基本可用，但非首选
200 - 299  良好，正确且可用
300 - 399  优选，高速准确
400 - 499  完美，必须使用的理想时钟源
```

**flags 标志位**（`include/linux/clocksource.h:143`）：

```c
#define CLOCK_SOURCE_IS_CONTINUOUS      0x01  // 连续计数，无跳变
#define CLOCK_SOURCE_MUST_VERIFY        0x02  // 必须经过 watchdog 验证
#define CLOCK_SOURCE_WATCHDOG           0x10  // 已注册为 watchdog
#define CLOCK_SOURCE_VALID_FOR_HRES     0x20  // 支持高精度定时器
#define CLOCK_SOURCE_UNSTABLE           0x40  // 被 watchdog 标记为不稳定
#define CLOCK_SOURCE_SUSPEND_NONSTOP    0x80  // 挂起时不停止
#define CLOCK_SOURCE_RESELECT           0x100 // 需要重新选择时钟源
#define CLOCK_SOURCE_VERIFY_PERCPU      0x200 // 需要每 CPU 单独验证
```

### 3.2 主流 clocksource 对比

```
各 clocksource 性能对比（x86 平台）：

  clocksource  | rating | 频率     | 精度    | 缺点
  ─────────────┼────────┼─────────┼────────┼──────────────────────────
  TSC          |  300   | GHz 级  | < 1ns  | 多核同步、C-state 相关问题
  HPET         |  250   | ~14MHz  | ~70ns  | 读取延迟高（MMIO 访问）
  ACPI PM      |  200   | 3.58MHz | ~280ns | 读取慢，但稳定
  jiffies      |   1    | HZ 级   | 1/HZ s | 低精度，仅启动备用
  Hypervisor   | 400+   | 虚拟    | 取决于实现 | Xen/KVM 专用
```

**TSC（Time Stamp Counter）**：x86 的 RDTSC 指令读取，现代 CPU 提供"不变 TSC"（invariant TSC），跨 C-state 和 CPU 频率变化保持稳定频率。rating=300，是 x86 平台的默认 clocksource。多核 TSC 同步在 SMP 启动时校准。

**HPET（High Precision Event Timer）**：由 Intel 引入，提供标准化的 MMIO 计数器，频率至少 10MHz。由于访问需要 MMIO，读取延迟约 100-300ns，在高频访问时比 TSC 慢得多。rating=250。

**ACPI PM Timer**：频率固定 3.579545MHz，通过 I/O 端口访问，比 HPET 更慢但广泛可用。rating=200。

**jiffies**：软件计数器，随 tick 中断递增。精度最低（1/HZ），rating=1，作为兜底方案。

### 3.3 mult/shift 精度转换机制

clocksource 将硬件周期数转换为纳秒时，使用乘法+右移代替除法（除法在内核中极慢）：

```
cycles → nanoseconds 转换公式：

  ns = (cycles × mult) >> shift

推导：
  设时钟频率为 freq Hz，则每个周期的纳秒数为 10^9 / freq
  选择合适的 shift 使 mult 尽量大（提高精度）：
  mult = (10^9 << shift) / freq
```

具体计算代码（`include/linux/clocksource.h:155`）：

```c
static inline u32 clocksource_freq2mult(u32 freq, u32 shift_constant, u64 from)
{
    /*  freq = cyc/from
     *  mult/2^shift  = ns/cyc
     *  mult = ns/cyc * 2^shift
     *  mult = from/freq * 2^shift
     *  mult = from * 2^shift / freq
     *  mult = (from<<shift) / freq
     */
    u64 tmp = ((u64)from) << shift_constant;
    tmp += freq/2; /* 四舍五入 */
    do_div(tmp, freq);
    return (u32)tmp;
}
```

实际转换函数（`include/linux/clocksource.h:212`）：

```c
static inline s64 clocksource_cyc2ns(u64 cycles, u32 mult, u32 shift)
{
    return ((u64) cycles * mult) >> shift;
}
```

以 TSC 3GHz 为例：
- `from = NSEC_PER_SEC = 10^9`
- `freq = 3,000,000,000`
- 选 `shift = 22`
- `mult = (10^9 << 22) / 3×10^9 ≈ 1398`
- 验证：`(1 cycle × 1398) >> 22 ≈ 0.333 ns`（即 1/3 ns，正确）

`maxadj` 字段限制了 NTP 能调整 mult 的范围，约为 mult 的 ±11%（对应 ±100000 ppm），防止错误的 NTP 数据导致时间严重失准。

### 3.4 `clocksource_register_hz()` 注册流程

```
注册流程时序图：

  驱动代码
     │
     ▼
  clocksource_register_hz(cs, hz)           // include/linux/clocksource.h:251
     │  调用 __clocksource_register_scale(cs, 1, hz)
     ▼
  __clocksource_register_scale()            // kernel/time/clocksource.c
     │  1. clocks_calc_mult_shift() 计算 mult/shift
     │  2. clocks_calc_max_nsecs()  计算 max_idle_ns/max_cycles
     │  3. clocksource_enqueue()    按 rating 插入有序链表
     │  4. clocksource_enqueue_watchdog() 加入 watchdog 监控
     │  5. clocksource_select()     如果新 cs 评级最高，切换生效
     ▼
  clocksource_select()
     │  选出 rating 最高的 cs
     │  调用 timekeeping_notify() 通知 timekeeping 层切换
     ▼
  timekeeping_notify()                       // kernel/time/timekeeping.c
     │  停止 tick，更新 timekeeper 使用新 cs
     └─ 完成
```

内联注册函数（`include/linux/clocksource.h:251`）：

```c
static inline int clocksource_register_hz(struct clocksource *cs, u32 hz)
{
    return __clocksource_register_scale(cs, 1, hz);
}

static inline int clocksource_register_khz(struct clocksource *cs, u32 khz)
{
    return __clocksource_register_scale(cs, 1000, khz);
}
```

### 3.5 watchdog 可靠性检测机制

clocksource watchdog 是内核用来自动检测 TSC 等时钟源是否可靠的机制：

```
watchdog 检测流程：

  每 0.5s 触发一次 watchdog 定时器
         │
         ▼
  clocksource_watchdog()                    // kernel/time/clocksource.c
    ├── 读取 watchdog 计数 (wd_now)
    ├── 读取被测 cs 计数   (cs_now)
    ├── 计算 watchdog 经过的 ns：wd_nsec = (wd_now - cs->wd_last) * wd_mult/shift
    ├── 计算 cs 经过的 ns：  cs_nsec = (cs_now - cs->cs_last) * cs_mult/shift
    ├── 如果 |wd_nsec - cs_nsec| > uncertainty_margin × 2
    │       → 重试（最多 clocksource_get_max_watchdog_retry() 次）
    │       → 仍然超标：调用 clocksource_mark_unstable()
    │              → 设置 CLOCK_SOURCE_UNSTABLE 标志
    │              → 调度切换到下一个可用 cs
    └── 正常：更新 cs_last/wd_last
```

重试次数随 CPU 数量对数增长（`include/linux/clocksource.h:301`）：

```c
static inline unsigned int clocksource_get_max_watchdog_retry(void)
{
    return (ilog2(num_online_cpus()) / 2) + 1;
}
```

这是因为 CPU 数量越多，调度噪声越大，合法的读取延迟也越大，因此需要更多重试才能排除假阳性。

`struct clocksource_base` 用于描述某个 clocksource 所基于的底层物理时钟的基本属性（`include/linux/clocksource.h:329`）：

```c
struct clocksource_base {
    enum clocksource_ids id;
    u32 freq_khz;     // 基础时钟频率（kHz）
    u64 offset;       // 基础时钟与 clocksource 之间的偏移
    u32 numerator;    // 时钟比率分子
    u32 denominator;  // 时钟比率分母
};
```

---

## 4. clockevent 时钟事件设备

clockevent 是对"可编程定时器硬件"的抽象。与 clocksource 只读不同，clockevent 可以被编程为在指定时刻触发中断。它驱动内核的 tick 机制和 hrtimer 到期。

### 4.1 `struct clock_event_device` 结构体详解

```c
// include/linux/clockchips.h:100
struct clock_event_device {
    // 中断到期时的处理函数（由框架赋值）
    void (*event_handler)(struct clock_event_device *);

    // 编程下次到期：使用 clocksource delta（周期数）
    int  (*set_next_event)(unsigned long evt, struct clock_event_device *);
    // 编程下次到期：直接使用 ktime_t
    int  (*set_next_ktime)(ktime_t expires, struct clock_event_device *);

    ktime_t  next_event;      // oneshot 模式下存储下次到期时间

    u64      max_delta_ns;    // 最大可编程延迟（ns）
    u64      min_delta_ns;    // 最小可编程延迟（ns）
    u32      mult;            // ns → cycles 乘法因子
    u32      shift;           // ns → cycles 右移位数

    enum clock_event_state state_use_accessors; // 当前状态
    unsigned int features;    // 特性标志

    // 状态切换回调
    int (*set_state_periodic)(struct clock_event_device *);
    int (*set_state_oneshot)(struct clock_event_device *);
    int (*set_state_oneshot_stopped)(struct clock_event_device *);
    int (*set_state_shutdown)(struct clock_event_device *);
    int (*tick_resume)(struct clock_event_device *);

    void (*broadcast)(const struct cpumask *mask); // 广播函数（SMP 使用）
    void (*suspend)(struct clock_event_device *);
    void (*resume)(struct clock_event_device *);

    unsigned long min_delta_ticks; // 最小 tick 数（重配置用）
    unsigned long max_delta_ticks; // 最大 tick 数（重配置用）

    const char      *name;
    int              rating;
    int              irq;      // 非 per-CPU 设备的 IRQ 号
    int              bound_on; // 绑定的 CPU
    const struct cpumask *cpumask;
    struct list_head list;
    struct module   *owner;
} ____cacheline_aligned; // 对齐到 cache line 防止伪共享
```

### 4.2 设备状态机

```
clock_event_device 状态转换图：

           ┌──────────────────┐
           │    DETACHED      │◄─── 初始状态 / 从 SHUTDOWN 恢复
           └────────┬─────────┘
                    │ clockevents_register_device()
                    ▼
           ┌──────────────────┐
           │    SHUTDOWN      │◄──────────────┐
           └──┬──────────┬────┘               │
              │          │                    │
   set_state  │          │ set_state          │ set_state_shutdown
   _periodic  │          │ _oneshot           │
              ▼          ▼                    │
    ┌──────────────┐  ┌────────────────┐      │
    │  PERIODIC    │  │    ONESHOT     │──────┘
    └──────────────┘  └───────┬────────┘
                              │ set_state_oneshot_stopped
                              ▼
                    ┌──────────────────┐
                    │ ONESHOT_STOPPED  │
                    └──────────────────┘
```

状态含义（`include/linux/clockchips.h:35`）：

- **DETACHED**：设备未被 clockevents 核心使用，初始状态
- **SHUTDOWN**：设备断电，停止工作
- **PERIODIC**：定期产生事件（固定频率）
- **ONESHOT**：只产生一次事件，必须重新编程
- **ONESHOT_STOPPED**：oneshot 模式暂停（NO_HZ idle）

### 4.3 特性标志位

```c
// include/linux/clockchips.h:46
#define CLOCK_EVT_FEAT_PERIODIC  0x000001  // 支持周期模式
#define CLOCK_EVT_FEAT_ONESHOT   0x000002  // 支持单次模式
#define CLOCK_EVT_FEAT_KTIME     0x000004  // 支持直接编程 ktime
#define CLOCK_EVT_FEAT_C3STOP    0x000008  // CPU 进入 C3 状态时停止（需广播）
#define CLOCK_EVT_FEAT_DUMMY     0x000010  // 哑设备（LAPIC 作占位）
#define CLOCK_EVT_FEAT_DYNIRQ    0x000020  // 广播模式下动态设置中断亲和性
#define CLOCK_EVT_FEAT_PERCPU    0x000040  // per-CPU 设备
#define CLOCK_EVT_FEAT_HRTIMER   0x000080  // 基于 hrtimer 实现的广播设备
```

### 4.4 本地 APIC Timer（per-CPU）

x86 的本地 APIC（Local Advanced Programmable Interrupt Controller）每个 CPU 核心独立拥有一个 APIC Timer，具有以下特点：

```
APIC Timer 架构（SMP）：

  CPU 0                    CPU 1                    CPU N
  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
  │ Local APIC Timer │    │ Local APIC Timer │    │ Local APIC Timer │
  │  clock_event_dev  │    │  clock_event_dev  │    │  clock_event_dev  │
  │  (per-CPU)        │    │  (per-CPU)        │    │  (per-CPU)        │
  └────────┬──────────┘    └────────┬──────────┘    └────────┬──────────┘
           │                        │                        │
           ▼                        ▼                        ▼
        tick/hrtimer             tick/hrtimer             tick/hrtimer
        中断独立触发              中断独立触发              中断独立触发
```

per-CPU 设计的优势：
1. 无锁竞争：每 CPU 独立编程，无需跨 CPU 同步
2. 延迟低：中断本地交付，避免 IPI 开销
3. 支持 NO_HZ_FULL：每个 CPU 可以独立停止 tick

### 4.5 广播 Timer（SMP 睡眠唤醒）

部分 clockevent 设备（如 ACPI PM timer）在 CPU 进入深度睡眠（C3+）时停止工作（`CLOCK_EVT_FEAT_C3STOP`）。此时需要一个"广播" timer 来唤醒这些 CPU：

```
广播 Timer 工作原理：

  CPU 0 进入 C3 状态（LAPIC Timer 停止）
         │
         ▼
  tick_broadcast_enable_cpu(cpu)
         │  将该 CPU 加入 broadcast_mask
         ▼
  broadcast_timer 编程到最早的到期时间
         │  （汇总所有睡眠 CPU 的下次 tick 需求）
         ▼
  广播中断触发（全局 HPET/PIT 等）
         │
         ▼
  tick_receive_broadcast()
    └── 向 broadcast_mask 中的所有 CPU 发送 IPI
         │
         ▼
  被唤醒 CPU 处理 tick，重启 LAPIC Timer
```

`CONFIG_GENERIC_CLOCKEVENTS_BROADCAST` 控制此功能。也可以通过 hrtimer 实现软件广播（`CLOCK_EVT_FEAT_HRTIMER`，`include/linux/clockchips.h:68`）。

### 4.6 ns ↔ cycles 转换

clockevent 的 mult/shift 方向与 clocksource 相反——将纳秒转换为周期数（`include/linux/clockchips.h:171`）：

```c
static inline unsigned long
div_sc(unsigned long ticks, unsigned long nsec, int shift)
{
    u64 tmp = ((u64)ticks) << shift;
    do_div(tmp, nsec);
    return (unsigned long) tmp;
}
```

计算公式：`clock_ticks = (nanoseconds × factor) >> shift`

---

## 5. hrtimer 高精度定时器

hrtimer（high-resolution timer）提供纳秒级精度的定时器，基于 clockevent 的 oneshot 模式驱动，使用红黑树维护有序队列。

### 5.1 `struct hrtimer` 结构体详解

```c
// include/linux/hrtimer_types.h:39
struct hrtimer {
    struct timerqueue_node  node;        // 红黑树节点，node.expires 为绝对到期时间
    ktime_t                 _softexpires;// 最早可触发时间（允许提前）
    enum hrtimer_restart    (*function)(struct hrtimer *); // 回调函数
    struct hrtimer_clock_base *base;     // 所属时钟基（per-CPU per-clock）
    u8  state;    // 状态（INACTIVE=0, ENQUEUED=1）
    u8  is_rel;   // 1=相对时间启动
    u8  is_soft;  // 1=软中断上下文执行回调
    u8  is_hard;  // 1=硬中断上下文执行回调（PREEMPT_RT）
};
```

**soft vs hard expires**：`node.expires` 是"最晚"到期时间，`_softexpires` 是"最早"到期时间。内核会在 `[_softexpires, node.expires]` 窗口内批量触发相邻定时器，减少中断次数。这个范围由 `hrtimer_start_range_ns()` 的 `range_ns` 参数指定。

**回调返回值**（`include/linux/hrtimer_types.h:13`）：

```c
enum hrtimer_restart {
    HRTIMER_NORESTART,  // 不重新激活，定时器停止
    HRTIMER_RESTART,    // 重新激活（回调中更新 expires 后返回此值）
};
```

### 5.2 hrtimer_clock_base 和 cpu_base 结构

```
hrtimer 数据结构层次：

  per-CPU (struct hrtimer_cpu_base)
  ┌────────────────────────────────────────────┐
  │  lock (raw_spinlock_t)                     │
  │  hres_active: 1=高精度模式激活              │
  │  running: 指向正在执行回调的 hrtimer        │
  │                                            │
  │  clock_base[HRTIMER_MAX_CLOCK_BASES]       │
  │  ┌──────────────────────────────────────┐  │
  │  │ [0] CLOCK_REALTIME    (hard)         │  │
  │  │   timerqueue_head (红黑树根)          │  │
  │  │   offset (mono→realtime 偏移)        │  │
  │  ├──────────────────────────────────────┤  │
  │  │ [1] CLOCK_MONOTONIC   (hard)         │  │
  │  │   timerqueue_head (红黑树根)          │  │
  │  ├──────────────────────────────────────┤  │
  │  │ [2] CLOCK_BOOTTIME    (hard)         │  │
  │  ├──────────────────────────────────────┤  │
  │  │ [3] CLOCK_TAI         (hard)         │  │
  │  ├──────────────────────────────────────┤  │
  │  │ [4] CLOCK_REALTIME    (soft)         │  │
  │  │ [5] CLOCK_MONOTONIC   (soft)         │  │
  │  │ [6] CLOCK_BOOTTIME    (soft)         │  │
  │  │ [7] CLOCK_TAI         (soft)         │  │
  │  └──────────────────────────────────────┘  │
  └────────────────────────────────────────────┘
```

每个 `hrtimer_clock_base` 维护一棵红黑树（通过 `timerqueue_head`），树节点按绝对到期时间排序。红黑树的最左节点（最早到期）被缓存，O(1) 获取。

### 5.3 红黑树有序存储

```
红黑树插入示意（按 expires 排序）：

        [expires=100ms]
           /          \
  [expires=50ms]    [expires=200ms]
      /
  [expires=20ms]

  ↑ 最左节点（最早到期）= 20ms，缓存在 timerqueue_head.next
```

当新定时器插入时，若其到期时间早于当前最左节点，需要重新编程 clockevent 到更早的时刻。这是 `hrtimer_start()` 最关键的操作。

### 5.4 `hrtimer_start()` 调用链

```c
// include/linux/hrtimer.h:241
static inline void hrtimer_start(struct hrtimer *timer, ktime_t tim,
                                 const enum hrtimer_mode mode)
{
    hrtimer_start_range_ns(timer, tim, 0, mode);
}
```

完整调用链：

```
hrtimer_start(timer, tim, mode)
  └─► hrtimer_start_range_ns(timer, tim, 0, mode)   // include/linux/hrtimer.h:230
        │
        ├── 1. 计算绝对 expires（若 mode=REL，加上当前时间）
        ├── 2. 获取 cpu_base->lock（raw_spinlock）
        ├── 3. timerqueue_add() 插入红黑树
        ├── 4. 检查是否成为最早到期的定时器
        │       若是：hrtimer_reprogram()
        │               └── clockevent->set_next_event() 重新编程硬件
        └── 5. 释放锁
```

若新定时器到期时间早于当前 clockevent 编程值，必须立即重编程硬件，否则会错过到期时间。这是 hrtimer 实现精确定时的核心。

### 5.5 `hrtimer_interrupt()` 中断处理

当 clockevent 到期触发中断时，调用 `hrtimer_interrupt()`（`include/linux/hrtimer.h:158`）：

```
hrtimer_interrupt(dev)                    // 在硬中断上下文
  │
  ├── 1. 获取 per-CPU cpu_base
  ├── 2. 获取当前时间 now
  ├── 3. 遍历所有 clock_base 的红黑树
  │       找到 expires <= now 的定时器
  │       ├── 将 hrtimer 从树中移除
  │       ├── 设置 cpu_base->running = timer
  │       ├── 释放 lock
  │       ├── 调用 timer->function(timer)
  │       │     返回 HRTIMER_RESTART → 重新插入树
  │       │     返回 HRTIMER_NORESTART → 完成
  │       └── 重新获取 lock
  │
  ├── 4. 找到下一个最早到期时间
  └── 5. 重新编程 clockevent
```

soft irq 模式的 hrtimer（`is_soft=1`）不在 `hrtimer_interrupt()` 中执行，而是通过 `hrtimer_run_queues()` 在 TIMER_SOFTIRQ 上下文执行，适合可以睡眠或较慢的回调。

### 5.6 HRTIMER_MODE_* 模式完整列表

```c
// include/linux/hrtimer.h:35
enum hrtimer_mode {
    HRTIMER_MODE_ABS          = 0x00,  // 绝对时间
    HRTIMER_MODE_REL          = 0x01,  // 相对时间（加上当前时间）
    HRTIMER_MODE_PINNED       = 0x02,  // 绑定到当前 CPU
    HRTIMER_MODE_SOFT         = 0x04,  // 软中断上下文执行
    HRTIMER_MODE_HARD         = 0x08,  // 硬中断上下文执行（PREEMPT_RT）

    // 组合模式
    HRTIMER_MODE_ABS_PINNED         = 0x02,
    HRTIMER_MODE_REL_PINNED         = 0x03,
    HRTIMER_MODE_ABS_SOFT           = 0x04,
    HRTIMER_MODE_REL_SOFT           = 0x05,
    HRTIMER_MODE_ABS_PINNED_SOFT    = 0x06,
    HRTIMER_MODE_REL_PINNED_SOFT    = 0x07,
    HRTIMER_MODE_ABS_HARD           = 0x08,
    HRTIMER_MODE_REL_HARD           = 0x09,
    HRTIMER_MODE_ABS_PINNED_HARD    = 0x0A,
    HRTIMER_MODE_REL_PINNED_HARD    = 0x0B,
};
```

**PINNED 模式**：启动定时器时绑定到当前 CPU，不允许被 timer migration 迁移到其他 CPU。适合与特定 CPU 强相关的定时器。

**SOFT vs HARD**：在 PREEMPT_RT 内核中区别明显——HARD 模式回调在硬中断上下文（不可睡眠），SOFT 模式在软中断上下文（在 PREEMPT_RT 下可以被抢占）。在非 RT 内核中两者行为相同。

### 5.7 hrtimer_sleeper

`hrtimer_sleeper` 是对 hrtimer 的封装，专门用于实现进程睡眠（`include/linux/hrtimer.h:92`）：

```c
struct hrtimer_sleeper {
    struct hrtimer timer;
    struct task_struct *task;  // 到期时唤醒的任务，回调中置 NULL
};
```

`nanosleep()`、`clock_nanosleep()`、`usleep_range()` 等睡眠函数的底层实现均基于 `hrtimer_sleeper`。

---

## 6. timer wheel 低精度定时器

timer wheel 是处理大量低精度定时器的高效数据结构，以 jiffies 为时间单位，O(1) 入队，批量到期处理。

### 6.1 时间轮设计原理

```
时间轮分级结构（HZ=1000 时）：

  Level 0 (粒度 1ms, 范围 0~63ms)
  ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │ ...64 slots
  └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘

  Level 1 (粒度 8ms, 范围 64ms~511ms)
  ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │ ...64 slots
  └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘

  Level 2 (粒度 64ms, 范围 512ms~4095ms)
  ...

  Level 8 (粒度 ~4h, 范围 ~1d~~12d)
  ...

  总共 9 级（HZ>100），每级 64 个桶，共 576 个桶
```

核心宏定义（`kernel/time/timer.c:153`）：

```c
#define LVL_CLK_SHIFT   3               // 每级时钟除以因子 = 2^3 = 8
#define LVL_CLK_DIV     (1UL << LVL_CLK_SHIFT)  // 8
#define LVL_BITS        6               // 每级 2^6 = 64 个桶
#define LVL_SIZE        (1UL << LVL_BITS)  // 64
#define LVL_MASK        (LVL_SIZE - 1)   // 0x3F（索引掩码）
#define LVL_DEPTH       9               // 总层数（HZ>100）
#define WHEEL_SIZE      (LVL_SIZE * LVL_DEPTH)  // 576 个桶
```

入队规则：定时器的到期时间（delta = expires - now）决定放入哪一级：
- `delta < LVL_START(1)` → level 0（1ms 粒度）
- `delta < LVL_START(2)` → level 1（8ms 粒度）
- ...以此类推

### 6.2 `struct timer_base` 结构体

```c
// kernel/time/timer.c:250
struct timer_base {
    raw_spinlock_t      lock;           // 保护整个 timer_base
    struct timer_list   *running_timer; // 正在执行回调的定时器指针
#ifdef CONFIG_PREEMPT_RT
    spinlock_t          expiry_lock;    // RT 下防止优先级反转
    atomic_t            timer_waiters; // RT 下等待定时器完成的计数
#endif
    unsigned long       clk;           // 当前 base 时钟（jiffies）
    unsigned long       next_expiry;   // 下一个到期时间
    unsigned int        cpu;           // 所属 CPU

    bool next_expiry_recalc; // 有定时器被删除，需重新计算 next_expiry
    bool is_idle;            // NO_HZ 下标记为 idle
    bool timers_pending;     // 是否有待处理定时器

    DECLARE_BITMAP(pending_map, WHEEL_SIZE);  // 各桶是否有定时器的位图
    struct hlist_head vectors[WHEEL_SIZE];    // 每个桶的定时器链表
} ____cacheline_aligned;

// 每 CPU 有多个 base（取决于配置）
static DEFINE_PER_CPU(struct timer_base, timer_bases[NR_BASES]);
```

**多 base 设计**（`kernel/time/timer.c:194`）：

```c
// CONFIG_NO_HZ_COMMON 开启时：
#define NR_BASES   3
#define BASE_LOCAL 0   // 本地定时器（只在当前 CPU 运行）
#define BASE_GLOBAL 1  // 全局定时器（可迁移到任意 CPU）
#define BASE_DEF   2   // 可延迟定时器（TIMER_DEFERRABLE）
```

`pending_map` 是 576 位的位图，每个 bit 对应一个桶，避免遍历空桶，显著加速 `next_expiry` 计算。

### 6.3 `add_timer()` / `mod_timer()` / `del_timer()`

```
add_timer(timer) 流程：

  add_timer(timer)
    └── mod_timer(timer, timer->expires)
          │
          ├── internal_add_timer(base, timer)
          │     │
          │     ├── 计算 delta = timer->expires - base->clk
          │     ├── 根据 delta 选择 level 和 index
          │     │     idx = calc_index(delta, level, &bucket_expiry)
          │     ├── 插入 base->vectors[idx] 链表头部
          │     └── 置位 base->pending_map 中对应 bit
          │
          └── 若新 expires < base->next_expiry：
                更新 next_expiry，通知 hrtimer 层调整 clockevent
```

`mod_timer()` 先调用 `detach_if_pending()` 从旧桶中摘除，再重新入队：

```
mod_timer(timer, expires) 流程：

  ├── 若 timer 不在队列中 → 直接 add_timer
  ├── 若新 expires 与当前相同 → 直接返回
  └── 否则：detach_timer() 从旧桶移除
            internal_add_timer() 插入新桶
```

`del_timer()` 只是从链表摘除，置位 `next_expiry_recalc` 标志以延迟重新计算最近到期时间。

`del_timer_sync()` 会等待正在执行的回调完成（通过轮询 `base->running_timer`），保证删除后回调不再被调用，适合需要安全清理的场景。

### 6.4 定时器到期处理

```
tick 到期时（TIMER_SOFTIRQ 软中断）：

  run_timer_softirq()
    └── __run_timers(base)
          │
          ├── while (base->clk != jiffies)
          │     idx = base->clk & WHEEL_MASK
          │     expire_timers(base, vectors[idx])
          │       ├── 遍历桶中所有 timer
          │       ├── detach_timer()
          │       ├── base->running_timer = timer
          │       ├── 释放 lock
          │       ├── call_timer_fn(timer, fn, baseclk)
          │       └── 重新获取 lock
          └── base->clk++
```

注意：timer wheel 没有"精确"到期，到期时间有粒度误差（level 0 误差可达 1 jiffie）。这对于网络超时、磁盘 I/O 超时等场景是完全可接受的。

### 6.5 timer migration（NOHZ_COMMON_BASE）

在 NO_HZ 配置下，当某个 CPU 进入 idle 时，其上的定时器可能需要迁移到其他 CPU 以保证在正确时间触发。这通过 `timer_migration.h` 中的机制实现（`kernel/time/timer.c:55`）：

```c
#include "timer_migration.h"
```

`BASE_GLOBAL` 基的定时器在运行时可以被迁移：当某 CPU 即将进入 idle 而其 global base 有待处理定时器时，迁移算法选择一个忙碌的 CPU 来处理这些定时器。

---

## 7. tickless NO_HZ 动态时钟

tickless 是一个关键的节能机制：在 CPU 空闲或单任务运行时，停止周期性 tick，从而减少不必要的中断和功耗。

### 7.1 三种 NO_HZ 配置模式

```
三种模式对比：

  CONFIG_HZ_PERIODIC       CONFIG_NO_HZ_IDLE       CONFIG_NO_HZ_FULL
  ────────────────────     ────────────────────     ─────────────────────
  传统周期性 tick           空闲时停止 tick           空闲+单任务时停止 tick
  每 1/HZ 秒必定中断        idle 进入后停止           仅需 tick 时才启动
  无节能效果               大幅减少空闲中断           减少几乎所有 tick 中断
  调度器最简单              大多数服务器默认           高性能计算/RT 场景
```

**NO_HZ_IDLE** 是服务器和桌面系统的默认选择。CPU 进入 idle 时停止 tick，当有中断或定时器时才恢复。

**NO_HZ_FULL** 更激进：在只有一个用户态任务运行时也停止 tick，消除周期性调度器中断（scheduler tick）。需要额外配置哪些 CPU 参与（通过 `nohz_full=` 内核参数）。

### 7.2 `tick_nohz_idle_enter()` 流程详解

CPU 进入 idle 时调用（`kernel/time/tick-sched.c:1281`）：

```c
void tick_nohz_idle_enter(void)
{
    struct tick_sched *ts;

    lockdep_assert_irqs_enabled();
    local_irq_disable();                           // 关中断

    ts = this_cpu_ptr(&tick_cpu_sched);

    WARN_ON_ONCE(ts->timer_expires_base);

    tick_sched_flag_set(ts, TS_FLAG_INIDLE);      // 标记进入 idle
    tick_nohz_start_idle(ts);                     // 记录 idle 开始时间

    local_irq_enable();
}
```

完整的 idle 进入流程：

```
CPU idle 流程（NO_HZ_IDLE）：

  cpu_idle_loop()
    │
    ├── tick_nohz_idle_enter()
    │     └── 标记 TS_FLAG_INIDLE，记录 idle 开始时间
    │
    ├── tick_nohz_stop_tick()
    │     │
    │     ├── 查询最近到期事件：
    │     │     hrtimer 最近到期时间
    │     │     timer wheel next_expiry（换算到 ktime）
    │     │     RCU 回调最后期限
    │     │
    │     ├── 计算 delta = min(上述所有时间) - now
    │     │
    │     ├── 若 delta > 1 tick：
    │     │     停止周期 tick
    │     │     将 clockevent 编程为 delta 后触发（oneshot 模式）
    │     │
    │     └── 若 delta <= 1 tick：不值得停止，保持 periodic
    │
    ├── [CPU 进入低功耗状态 halt/mwait]
    │
    ├── [中断或 oneshot 定时器唤醒]
    │
    ├── tick_nohz_idle_exit()
    │     ├── 清除 TS_FLAG_INIDLE
    │     ├── 补偿 jiffies（tick_do_update_jiffies64）
    │     └── 重启周期 tick
    │
    └── 处理待处理事务
```

### 7.3 jiffies 补偿机制

NO_HZ 停止了周期 tick，jiffies 不再每 1/HZ 更新一次。唤醒后需要批量补偿：

```c
// kernel/time/tick-sched.c:57
static void tick_do_update_jiffies64(ktime_t now)
{
    unsigned long ticks = 1;
    ktime_t delta, nextp;
    // ...
    delta = ktime_sub(now, last_jiffies_update);
    // 计算经过了多少个 tick 周期
    // 批量加到 jiffies_64
}
```

这确保了 jiffies 的语义在 NO_HZ 下仍然正确，虽然不再是每 tick 递增，但在唤醒后会"追回"错过的 jiffy 值。

### 7.4 下一个事件计算

NO_HZ 需要精确知道下一个需要处理的事件时间（不能睡过头）：

```
下一个事件来源（取最小值）：

  ┌────────────────────────────────────┐
  │  1. hrtimer 最近到期               │
  │     hrtimer_get_next_event()       │
  │                                    │
  │  2. timer wheel 最近到期            │
  │     base->next_expiry → ktime 换算 │
  │                                    │
  │  3. RCU grace period 截止时间       │
  │     rcu_needs_cpu() / rcu_idle     │
  │                                    │
  │  4. scheduler tick（NO_HZ_FULL）   │
  │     单任务运行时 tick 依赖检查       │
  └────────────────────────────────────┘
         ↓ min(所有来源)
  clockevent 编程为该时刻触发
```

### 7.5 RCU 与调度器 tick offloading（NO_HZ_FULL）

NO_HZ_FULL 引入了复杂的依赖管理机制，通过 `tick_dep_mask` 跟踪各组件对 tick 的依赖（`kernel/time/tick-sched.c`）：

```c
void tick_nohz_dep_set(enum tick_dep_bits bit)
{
    tick_nohz_dep_set_all(&tick_dep_mask, bit);
}

void tick_nohz_dep_clear(enum tick_dep_bits bit)
{
    atomic_andnot(BIT(bit), &tick_dep_mask);
}
```

依赖位包括：
- `TICK_DEP_BIT_POSIX_TIMER`：进程有 POSIX 定时器
- `TICK_DEP_BIT_PERF_EVENTS`：性能事件监控需要 tick
- `TICK_DEP_BIT_SCHED`：调度器需要 tick（多任务）
- `TICK_DEP_BIT_CLOCK_UNSTABLE`：时钟源不稳定

只有当所有依赖都清除时，NO_HZ_FULL CPU 才能停止 tick。

---

## 8. timekeeping 时间维护

timekeeping 是内核时间系统的核心，负责利用 clocksource 持续维护系统的逻辑时间。

### 8.1 `struct timekeeper` 结构体详解

```c
// include/linux/timekeeper_internal.h:140
struct timekeeper {
    // Cache line 0（与 seqcount 共享，热路径）
    struct tk_read_base tkr_mono;      // CLOCK_MONOTONIC 读取基

    // Cache line 1
    u64             xtime_sec;         // CLOCK_REALTIME 整秒部分
    unsigned long   ktime_sec;         // CLOCK_MONOTONIC 整秒部分
    struct timespec64 wall_to_monotonic; // realtime→monotonic 偏移
    ktime_t         offs_real;         // mono→realtime 偏移
    ktime_t         offs_boot;         // mono→boottime 偏移
    union {
        ktime_t     offs_tai;          // mono→TAI 偏移
        ktime_t     offs_aux;          // AUX 时钟偏移
    };
    u32             coarse_nsec;       // 粗粒度时钟纳秒部分
    enum timekeeper_ids id;            // timekeeper ID

    // Cache line 2
    struct tk_read_base tkr_raw;       // CLOCK_MONOTONIC_RAW 读取基
    u64             raw_sec;           // 原始单调时间秒部分

    // Cache line 3,4（内部变量，每 tick 更新一次）
    unsigned int    clock_was_set_seq; // 时钟跳变序列号
    u8              cs_was_changed_seq;// clocksource 切换序列号
    u8              clock_valid;       // 时钟有效性
    union {
        struct timespec64 monotonic_to_boot; // vDSO BOOTTIME 加速
        struct timespec64 monotonic_to_aux;  // vDSO AUX 加速
    };
    u64  cycle_interval;    // 一个 NTP 间隔的周期数
    u64  xtime_interval;    // 一个 NTP 间隔的移位纳秒数
    s64  xtime_remainder;   // xtime_interval 的余数
    u64  raw_interval;      // 原始时间的间隔移位纳秒数
    ktime_t next_leap_ktime;// 下次闰秒的单调时间点
    u64  ntp_tick;          // 当前 NTP tick 长度（缓存值）
    s64  ntp_error;         // NTP 累计误差（移位纳秒）
    u32  ntp_error_shift;   // NTP 误差到移位纳秒的转换
    u32  ntp_err_mult;      // NTP 误差乘法因子
    u32  skip_second_overflow; // 防止重复处理闰秒
    s32  tai_offset;        // UTC→TAI 偏移秒数
};
```

`struct tk_read_base` 是热路径读取的核心（56字节，正好一个 cache line）：

```c
// include/linux/timekeeper_internal.h:50
struct tk_read_base {
    struct clocksource *clock;  // 当前 clocksource
    u64   mask;                 // 计数器掩码
    u64   cycle_last;           // 上次 update_wall_time 时的计数值
    u32   mult;                 // NTP 调整后的乘法因子
    u32   shift;                // 移位因子
    u64   xtime_nsec;           // 移位后的纳秒偏移（高精度）
    ktime_t base;               // CLOCK_MONOTONIC ktime 基值
    u64   base_real;            // CLOCK_REALTIME 基值（NMI 安全访问）
};
```

### 8.2 `struct tk_data` 和 seqlock

```c
// kernel/time/timekeeping.c:52
struct tk_data {
    seqcount_raw_spinlock_t seq;      // 序列锁计数器
    struct timekeeper       timekeeper;
    struct timekeeper       shadow_timekeeper; // 更新时用的影子副本
    raw_spinlock_t          lock;
} ____cacheline_aligned;

static struct tk_data timekeeper_data[TIMEKEEPERS_MAX];
#define tk_core (timekeeper_data[TIMEKEEPER_CORE])
```

seqlock 保证读一致性的原理：

```
seqlock 读写协议：

  写者（update_wall_time）：
    write_seqcount_begin(&tk_core.seq)  // seq 变为奇数（写进行中标志）
    更新 timekeeper 字段
    write_seqcount_end(&tk_core.seq)    // seq 变为偶数（写完成）

  读者（ktime_get）：
    do {
        seq = read_seqcount_begin(&tk_core.seq)  // 读 seq（若为奇数则自旋等待）
        读取 timekeeper 字段
    } while (read_seqcount_retry(&tk_core.seq, seq))
    // 若 seq 在读取过程中发生变化（有写者），重试
```

这保证了读者永远不会读到部分更新的状态，且不需要写锁，读者不会阻塞写者。

### 8.3 `update_wall_time()` 时钟更新

每个 tick 中断后，`update_wall_time()` 被调用更新时间：

```c
// kernel/time/timekeeping.c:2393
void update_wall_time(void)
{
    if (timekeeping_advance(TK_ADV_TICK))
        clock_was_set_delayed();
}
```

`timekeeping_advance()` 的核心逻辑：

```
timekeeping_advance() 流程：

  ├── 1. 读取当前 clocksource 计数：tk_clock_read(&tkr_mono)
  ├── 2. 计算 delta = (cycle_now - cycle_last) & mask
  ├── 3. timekeeping_cycles_to_ns(delta) 转换为纳秒
  │         = (delta * mult) >> shift + xtime_nsec
  ├── 4. 检查 delta 是否超过 max_cycles（溢出保护）
  ├── 5. 累加 xtime_nsec（移位纳秒）
  ├── 6. 当 xtime_nsec 累积满 1 秒：
  │         xtime_sec++，xtime_nsec -= (NSEC_PER_SEC << shift)
  ├── 7. 调用 ntp_update_frequency() NTP 频率微调
  ├── 8. 更新 offs_real/offs_boot/offs_tai 偏移
  ├── 9. 更新 tk_fast_mono/tk_fast_raw（NMI 安全快路径）
  └── 10. 通知 vDSO 更新（update_vsyscall）
```

精度核心（`kernel/time/timekeeping.c:378`）：

```c
static inline u64 timekeeping_cycles_to_ns(const struct tk_read_base *tkr, u64 cycles)
{
    u64 mask = tkr->mask, delta = (cycles - tkr->cycle_last) & mask;

    if (unlikely(delta > tkr->clock->max_cycles)) {
        if (delta & ~(mask >> 1))
            return tkr->xtime_nsec >> tkr->shift;
        return delta_to_ns_safe(tkr, delta);
    }
    return mul_u64_u32_shr(delta, tkr->mult, tkr->shift) + tkr->xtime_nsec;
}
```

这里的负运动检测（`delta & ~(mask >> 1)`）处理了多核 TSC 漂移导致的计数器小幅度回退。

### 8.4 `ktime_get()` 快路径

```c
// kernel/time/timekeeping.c:814
ktime_t ktime_get(void)
{
    struct timekeeper *tk = &tk_core.timekeeper;
    unsigned int seq;
    ktime_t base;
    u64 nsecs;

    WARN_ON(timekeeping_suspended);

    do {
        seq = read_seqcount_begin(&tk_core.seq);
        base = tk->tkr_mono.base;
        nsecs = timekeeping_get_ns(&tk->tkr_mono);
    } while (read_seqcount_retry(&tk_core.seq, seq));

    return ktime_add_ns(base, nsecs);
}
EXPORT_SYMBOL_GPL(ktime_get);
```

这个函数是内核最热的时间读取路径之一：
1. 读取 seqcount（检查是否有写者）
2. 读取 `tkr_mono.base`（上次更新的 ktime 基值）
3. 读取当前 clocksource 计数，计算增量 nsecs
4. 若 seqcount 未变：`base + nsecs` 即为当前时间
5. 若 seqcount 变化（有写者更新 timekeeper）：重试

`ktime_get_real()` 类似，但加上 `offs_real` 偏移得到 REALTIME：

```c
// kernel/time/timekeeping.c:857
ktime_t ktime_get_with_offset(enum tk_offsets offs)
{
    // 在 ktime_get() 基础上加对应的 offs_real/offs_boot/offs_tai
}
```

### 8.5 NMI 安全快路径（tk_fast_mono）

某些上下文（NMI、RCU、perf）需要读取时间，但不能使用 seqlock（seqlock 在 NMI 中可能死锁）。为此内核提供了 `tk_fast_mono`（`kernel/time/timekeeping.c:138`）：

```c
static struct tk_fast tk_fast_mono ____cacheline_aligned = {
    .seq     = SEQCNT_LATCH_ZERO(tk_fast_mono.seq),
    .base[0] = FAST_TK_INIT,
    .base[1] = FAST_TK_INIT,
};
```

`tk_fast` 使用"latch 序列锁"（双缓冲）：seq 的最低位表示当前活跃 buffer 索引（0 或 1）。写者交替更新两个 buffer，读者选择与 seq 一致的 buffer 读取，无需等待。

```
latch seqcount 读取协议：

  读者：
    seq = raw_read_seqcount_latch(&tk_fast_mono.seq)
    base = &tk_fast_mono.base[seq & 1]   // 选当前活跃 buffer
    读取 base 中字段
    // 无需 retry，因为写者不会修改读者正在读的那个 buffer
```

---

## 9. vDSO 用户态加速

vDSO（Virtual Dynamic Shared Object）是内核将一小段代码和数据映射到每个进程地址空间的机制，使 `clock_gettime()` 等频繁调用的函数无需系统调用，直接在用户态完成。

### 9.1 vDSO 内存页映射机制

```
vDSO 内存布局（x86-64 进程地址空间）：

  进程地址空间高端
  ┌──────────────────────────────────┐
  │         内核空间                  │
  ├──────────────────────────────────┤
  │  vDSO 代码页 [只读, 可执行]        │  ← mmap 到用户态
  │  (__vdso_clock_gettime 等函数)    │
  ├──────────────────────────────────┤
  │  vDSO 数据页 [只读]               │  ← 内核写, 用户读
  │  (vdso_time_data: 时钟参数)       │
  ├──────────────────────────────────┤
  │  用户栈                           │
  │  ...                             │
  └──────────────────────────────────┘
```

vDSO 代码页通过 `init_vdso_image()` 初始化（`arch/x86/entry/vdso/vma.c:38`）：

```c
int __init init_vdso_image(const struct vdso_image *image)
{
    BUILD_BUG_ON(VDSO_CLOCKMODE_MAX >= 32);
    BUG_ON(image->size % PAGE_SIZE != 0);

    apply_alternatives(...);  // 应用 CPU 特性相关的代码替换
    return 0;
}
```

vDSO 页面通过 `vdso_fault()` 按需映射（`arch/x86/entry/vdso/vma.c:52`）：

```c
static vm_fault_t vdso_fault(const struct vm_special_mapping *sm,
                              struct vm_area_struct *vma, struct vm_fault *vmf)
{
    const struct vdso_image *image = vma->vm_mm->context.vdso_image;
    vmf->page = virt_to_page(image->data + (vmf->pgoff << PAGE_SHIFT));
    get_page(vmf->page);
    return 0;
}
```

### 9.2 vDSO 数据页共享结构

内核维护一个 `vdso_time_data` 结构，定期（每 tick）更新，用户态的 vDSO 代码直接读取：

```c
// include/vdso/datapage.h（简化）
struct vdso_timestamp {
    u64 sec;    // 秒
    u64 nsec;   // 纳秒
};

struct vdso_clock {
    u32  clock_mode;    // VDSO_CLOCKMODE_*
    u64  cycle_last;    // 上次更新的周期计数
    u64  mask;          // 计数器掩码
    u32  mult;          // 周期→ns 乘法因子
    u32  shift;         // 周期→ns 移位
    u64  max_cycles;    // 溢出保护阈值
    struct vdso_timestamp basetime[VDSO_BASES]; // 各时钟基时间
};

struct vdso_time_data {
    // seqcount 用于读者检测更新
    ...
    struct vdso_clock clocks[CS_BASES];
    // ...
};
```

`clock_mode` 标识用哪种方式读取硬件计数器：
- `VDSO_CLOCKMODE_TSC`：直接用 RDTSC
- `VDSO_CLOCKMODE_PVCLOCK`：半虚拟化时钟（Xen/KVM）
- `VDSO_CLOCKMODE_HVCLOCK`：Hyper-V 时钟
- `VDSO_CLOCKMODE_NONE`：不支持 vDSO，回退到系统调用

### 9.3 `__vdso_clock_gettime()` 用户态实现

vDSO 的 `clock_gettime` 核心计算（`lib/vdso/gettimeofday.c`）：

```c
// lib/vdso/gettimeofday.c:43
static __always_inline u64 vdso_calc_ns(const struct vdso_clock *vc,
                                         u64 cycles, u64 base)
{
    u64 delta = (cycles - vc->cycle_last) & VDSO_DELTA_MASK(vc);

    if (likely(vdso_delta_ok(vc, delta)))
        return vdso_shift_ns((delta * vc->mult) + base, vc->shift);

    // 大 delta 时使用安全的 128 位乘法
    return mul_u64_u32_add_u64_shr(delta, vc->mult, base, vc->shift);
}
```

完整的 `vdso_get_timestamp` 流程（`lib/vdso/gettimeofday.c:92`）：

```
__vdso_clock_gettime(CLOCK_MONOTONIC, &ts) 流程（用户态）：

  1. 获取 vdso_time_data 指针（由内核 ELF 辅助向量提供地址）
  2. do {
       seq = vdso_read_begin(vd)        // 读 seqcount，等待偶数
       vc = &vd->clocks[...]
       if (!vdso_clocksource_ok(vc))   // clock_mode == NONE？
           goto syscall;               // 回退系统调用
       cycles = vdso_read_counter()    // RDTSC 读取当前周期数
       ns = vdso_calc_ns(vc, cycles, basetime.nsec)
       sec = basetime.sec
     } while (vdso_read_retry(vd, seq)) // seqcount 变化则重试
  3. 构造 timespec 并返回
```

性能对比：
- 系统调用 `clock_gettime`：约 200-300ns（含 syscall 开销）
- vDSO `clock_gettime`：约 20-30ns（纯用户态，仅 RDTSC + 计算）

### 9.4 vDSO 数据更新时机

内核在每次 `update_wall_time()` 完成后调用 `update_vsyscall()` 更新 vDSO 数据页：

```c
// include/linux/timekeeper_internal.h:187
extern void update_vsyscall(struct timekeeper *tk);
```

更新过程使用 seqcount 保护，确保用户态读者在更新过程中不会读到不一致状态。由于 vDSO 数据页是只读映射（用户态不能写），内核通过内核虚拟地址写入，用户通过用户虚拟地址只读访问同一物理页。

---

## 10. NTP 与 PTP 时间同步

### 10.1 NTP 架构概述

NTP（Network Time Protocol）通过网络将本地时钟与 UTC 时间服务器同步。内核提供 `adjtimex()` 系统调用支持 NTP 守护进程（ntpd/chronyd）的时间和频率调整。

```
NTP 同步架构：

  NTP 服务器（Stratum 1）
         │
     网络延迟测量
         │
  本地 ntpd/chronyd 进程
    ├── 测量 offset（时间偏差）
    ├── 测量 frequency（频率偏差）
    └── 调用 adjtimex()
               │
               ▼
  内核 NTP 状态机（kernel/time/ntp.c）
    ├── 调整 timekeeper.tkr_mono.mult（频率）
    └── 调整 xtime_nsec（时间）
```

### 10.2 `struct ntp_data` 状态结构

```c
// kernel/time/ntp.c:59
struct ntp_data {
    unsigned long   tick_usec;          // USER_HZ 的微秒周期
    u64             tick_length;        // 调整后的 tick 长度
    u64             tick_length_base;   // tick 长度基值
    int             time_state;         // 时钟同步状态（TIME_OK/INS/DEL/OOP...）
    int             time_status;        // 时钟状态位（STA_PLL/STA_FLL/STA_UNSYNC...）
    s64             time_offset;        // 时间偏差（纳秒）
    long            time_constant;      // PLL 时间常数（环路滤波）
    long            time_maxerror;      // 最大误差（微秒，NTP 同步距离）
    long            time_esterror;      // 估计误差（微秒，NTP 色散）
    s64             time_freq;          // 频率偏差（缩放 ns/s）
    time64_t        time_reftime;       // 上次调整时的秒数
    long            time_adjust;        // 调整值
    s64             ntp_tick_adj;       // 引导时配置的 NTP tick 调整（放大）
    time64_t        ntp_next_leap_sec;  // 下次闰秒的秒数（无则 TIME64_MAX）
    // PPS 相关字段...
};
```

### 10.3 PLL 锁相环算法

NTP 使用 PLL（Phase-Locked Loop，锁相环）算法将本地时钟锁定到参考时间：

```
PLL 算法原理：

  参考时间（NTP 服务器）
         │
         ▼
    phase_error = ref_time - local_time  （相位误差）
         │
         ├── 比例项（P）：直接调整时间
         │     xtime_nsec += phase_error / time_constant
         │
         └── 积分项（I）：调整频率（慢速）
               time_freq += phase_error / (time_constant²)

  调整后频率：mult_adj = mult × (1 + time_freq/NSEC_PER_SEC)
```

`time_constant` 控制 PLL 的响应速度：值越大，收敛越慢但抗抖动越好。NTP 在开始同步时使用小值（快速收敛），稳定后使用大值（平滑跟踪）。

FLL（Frequency-Locked Loop）模式在相位误差非常大时使用，直接根据频率差调整，比 PLL 更适合大偏差纠正。

### 10.4 `adjtimex()` 调用接口

```
adjtimex() 功能：

  用户态 ntpd
    ├── ADJ_OFFSET：设置时间偏差（纳秒），内核用 PLL 逐步消化
    ├── ADJ_FREQUENCY：设置频率偏差（ppm × 2^16 缩放）
    ├── ADJ_MAXERROR：更新最大误差
    ├── ADJ_ESTERROR：更新估计误差
    ├── ADJ_STATUS：设置状态位（STA_PLL 使能 PLL，STA_UNSYNC 标记未同步）
    ├── ADJ_TIMECONST：设置 PLL 时间常数
    └── ADJ_TAI：设置 UTC-TAI 偏移（闰秒处理）
```

内核每个 tick（`ntp_update_frequency()`）根据当前 NTP 状态微调 `timekeeper.tkr_mono.mult`，实现平滑的频率补偿，而不是跳变。

### 10.5 PTP 硬件时间戳

PTP（IEEE 1588 Precision Time Protocol）可以达到亚微秒级精度，依赖网络硬件的时间戳支持：

```
PTP 时间戳流程：

  发送端：
    PTP Sync 报文发送
         │
         ▼
    网卡硬件记录精确发送时间戳 T1
    (PHC: PTP Hardware Clock 在报文离开线缆时打戳)
         │
         ▼
    通过 Follow_Up 报文将 T1 发送给接收端

  接收端：
    接收到 Sync 报文
         │
         ▼
    网卡硬件记录精确接收时间戳 T2
         │
         ▼
    发送 Delay_Req，硬件记录 T3
    接收 Delay_Resp，获取服务端 T4
         │
         ▼
    计算 offset = ((T2-T1) - (T4-T3)) / 2
    计算 delay  = ((T2-T1) + (T4-T3)) / 2
         │
         ▼
    通过 phc_adjust_time() 调整 PHC
    通过 PHC → CLOCK_REALTIME 同步（ptp4l/phc2sys）
```

Linux 内核通过 `drivers/ptp/` 提供 PHC（PTP Hardware Clock）的内核接口，网络驱动通过 `skb_hwtstamps()` 提供硬件时间戳给上层。

### 10.6 TAI 闰秒处理

闰秒是 UTC 与 TAI 逐渐发散后，人为在 UTC 中插入（或删除）的一秒，用于保持 UTC 与天文时间的近似一致。

```
闰秒处理时间线：

  ... 23:59:58 → 23:59:59 → 23:59:60（闰秒）→ 00:00:00 ...
                                    ↑
                                 正闰秒（最常见）
                              tai_offset += 1
```

内核处理流程：

```c
// kernel/time/ntp.c
// ntp_next_leap_sec 记录闰秒时刻
// 在 update_wall_time 时检查：
if (tk->xtime_sec == ntpdata->ntp_next_leap_sec) {
    // 插入闰秒：
    // TIME_OOP 状态下 xtime_sec 不递增（"重播"这一秒）
    // 或 TIME_DEL 状态下跳过这一秒
    tk->tai_offset++;
    tk->offs_tai = ktime_add(tk->offs_real, ktime_set(tk->tai_offset, 0));
}
```

`CLOCK_TAI` 不受闰秒影响，因为 `offs_tai` 直接跟踪两个时钟系统之间的整数秒差。

---

## 11. 延迟函数

内核提供多种延迟/睡眠函数，根据延迟时长、精度要求和是否可睡眠选择适当的实现。

### 11.1 忙等待延迟：`udelay()` / `mdelay()`

```c
// include/linux/delay.h

// udelay - 微秒级忙等待（busy-wait）
// 实现：循环执行 NOP 或简单操作，依赖 loops_per_jiffy 校准值
void udelay(unsigned long usecs);  // 汇编实现（arch/x86/lib/delay.c）

// mdelay - 毫秒级忙等待（mdelay > 5ms 防止 overflow）
#define mdelay(n) (\
    (__builtin_constant_p(n) && (n)<=MAX_UDELAY_MS) ? udelay((n)*1000) : \
    ({unsigned long __ms=(n); while (__ms--) udelay(1000);}))
```

`udelay()` 基于 `loops_per_jiffy`，在系统启动时通过 `calibrate_delay()` 校准：计算 CPU 在一个 jiffy 时间内能执行多少次空循环，从而推算任意 usec 对应的循环次数。

**特点**：
- 不会让出 CPU（忙等待）
- 可在中断上下文、spinlock 持有期间使用
- `udelay` 适合 <= 几百微秒，更长时间应用 `mdelay`
- 阻止其他任务运行，浪费 CPU 时间

```
udelay 实现原理：

  calibrate_delay() 在启动时：
    t1 = jiffies
    count = 0
    while (jiffies == t1) count++;  // 数一个 jiffy 内的循环数
    loops_per_jiffy = count

  udelay(n):
    loops = (n * loops_per_jiffy * HZ) / 1000000
    执行 loops 次空循环
```

### 11.2 睡眠延迟：`msleep()` / `usleep_range()`

```c
// include/linux/delay.h:61
void msleep(unsigned int msecs);              // 毫秒睡眠（不可中断）
unsigned long msleep_interruptible(unsigned int msecs); // 毫秒睡眠（可被信号中断）

// usleep_range - 微秒范围睡眠（[min, max]）
void usleep_range_state(unsigned long min, unsigned long max, unsigned int state);

static inline void usleep_range(unsigned long min, unsigned long max)
{
    usleep_range_state(min, max, TASK_UNINTERRUPTIBLE);
}
```

`msleep()` 底层使用 `schedule_timeout()`，让出 CPU，适合睡眠时间 >= 1 tick（1/HZ 秒）的场景。

`usleep_range()` 基于 hrtimer，精度高于 `msleep()`，提供范围参数允许内核在 `[min, max]` 内选择最佳唤醒时机（与其他到期事件合并，减少中断次数）。

### 11.3 `schedule_timeout()` 实现

```c
// kernel/time/sleep_timeout.c:61
signed long __sched schedule_timeout(signed long timeout)
{
    struct process_timer timer;
    unsigned long expire;

    switch (timeout) {
    case MAX_SCHEDULE_TIMEOUT:
        schedule();       // 无限等待，让出 CPU
        goto out;
    // ...
    }

    expire = timeout + jiffies;  // 计算到期 jiffies
    // 设置进程定时器（timer_list）
    setup_timer(&timer.timer, process_timeout, (unsigned long)current);
    __mod_timer(&timer.timer, expire, false);

    schedule();           // 让出 CPU，进入睡眠

    del_timer_sync(&timer.timer);  // 删除定时器（如果提前被唤醒）
out:
    return max_t(long, jiffies - expire + timeout, 0); // 返回剩余时间
}
```

`process_timeout()` 回调：到期时调用 `wake_up_process(p)` 唤醒进程，进程从 `schedule()` 返回。

变体函数（`kernel/time/sleep_timeout.c`）：

```c
// 设置 TASK_INTERRUPTIBLE 再调用 schedule_timeout
signed long schedule_timeout_interruptible(signed long timeout);

// 设置 TASK_KILLABLE（仅致命信号可打断）
signed long schedule_timeout_killable(signed long timeout);

// 设置 TASK_UNINTERRUPTIBLE（不可中断）
signed long schedule_timeout_uninterruptible(signed long timeout);

// 设置 TASK_IDLE（不计入负载均值）
signed long schedule_timeout_idle(signed long timeout);
```

### 11.4 `fsleep()` 智能延迟选择

内核提供 `fsleep()`（flexible sleep）根据延迟时长自动选择最优机制（`include/linux/delay.h:127`）：

```c
static inline void fsleep(unsigned long usecs)
{
    if (usecs <= 10)
        udelay(usecs);           // <= 10us: 忙等待
    else if (usecs < USLEEP_RANGE_UPPER_BOUND)
        usleep_range(usecs, usecs + (usecs >> max_slack_shift)); // 中等: hrtimer
    else
        msleep(DIV_ROUND_UP(usecs, USEC_PER_MSEC)); // 长时间: schedule_timeout
}
```

`USLEEP_RANGE_UPPER_BOUND = (TICK_NSEC << 2) / NSEC_PER_USEC`，即约 4 个 tick 周期（HZ=1000 时约 4ms）。

### 11.5 延迟函数选择指南

```
延迟函数选择决策树：

  需要延迟
    │
    ├── 可以睡眠（非中断上下文）？
    │     │
    │     ├── 是
    │     │     │
    │     │     ├── 延迟 < 10us  → udelay()（忙等待，hrtimer 开销不值）
    │     │     │
    │     │     ├── 延迟 10us~4ms → usleep_range(min, max)（hrtimer 精确）
    │     │     │                   提供范围以允许内核优化
    │     │     │
    │     │     └── 延迟 >= 4ms → msleep() 或 schedule_timeout()
    │     │                       精度 = 1 tick（1/HZ 秒）
    │     │
    │     └── 否（中断、spinlock）
    │           │
    │           ├── 延迟 <= 5ms → udelay() / mdelay()（忙等待）
    │           └── 延迟 > 5ms → 设计问题，中断处理不应长时间忙等
    │
    └── 需要精确还是可接受误差？
          ├── 精确（测试、硬件协议）→ hrtimer 或 usleep_range
          └── 可接受误差（超时机制）→ schedule_timeout（timer wheel）
```

| 函数                    | 精度        | 可睡眠 | 实现机制          | 适用场景             |
|------------------------|------------|-------|------------------|---------------------|
| `udelay(n)`            | ~1us       | 否    | 忙循环            | 中断上下文，<1ms     |
| `mdelay(n)`            | ~1ms       | 否    | udelay 循环       | 中断上下文，<5ms     |
| `ndelay(n)`            | ~1ns       | 否    | 忙循环            | 极短延迟，硬件协议   |
| `usleep_range(lo,hi)`  | ~1us       | 是    | hrtimer           | 精确微秒睡眠         |
| `msleep(n)`            | ~1 tick    | 是    | schedule_timeout  | 毫秒级粗粒度睡眠     |
| `ssleep(n)`            | ~1 tick    | 是    | msleep(n*1000)    | 秒级睡眠             |
| `schedule_timeout(n)`  | ~1 tick    | 是    | timer wheel       | 超时机制，可提前唤醒 |
| `fsleep(n)`            | 自适应     | 是    | 自动选择           | 通用延迟             |

---

## 12. 总结与性能优化建议

### 12.1 时间子系统整体数据流

```
完整数据流（从硬件到用户态）：

  硬件 TSC 计数器
       │ RDTSC（每 tick 或按需读取）
       ▼
  clocksource.read()
       │ (cycles - cycle_last) × mult >> shift
       ▼
  timekeeping_cycles_to_ns()
       │ 累加到 xtime_nsec（移位纳秒）
       ▼
  update_wall_time()（每 tick 调用）
       │ 更新 timekeeper（seqlock 保护）
       │ 调用 ntp_update_frequency()（NTP 微调 mult）
       ▼
  update_vsyscall()
       │ 将 mult/shift/cycle_last/basetime 写入 vDSO 数据页
       ▼
  用户态 vDSO clock_gettime()
       │ RDTSC + vDSO 参数计算，无系统调用
       ▼
  返回用户态时间戳（~20-30ns 延迟）
```

### 12.2 hrtimer 到 tick 触发流程

```
定时器到期完整路径：

  hrtimer_start(timer, 100ms, MONOTONIC)
       │
       ▼
  插入 per-CPU 红黑树（最左节点更新）
       │
       ▼
  APIC Timer 重编程（set_next_event）
       │
  [100ms 后，硬件中断触发]
       │
       ▼
  hrtimer_interrupt()
       │
       ├── 遍历红黑树，找到 expires <= now 的 timer
       ├── 调用 timer->function(timer)
       └── 重新编程到下一个最近到期时间

  （若为 soft hrtimer）
       │
       ▼
  raise_softirq(HRTIMER_SOFTIRQ)
       │
       ▼
  hrtimer_run_queues()（在 ksoftirqd 或中断返回时执行）
```

### 12.3 关键源文件索引

| 文件                                        | 职责                               |
|--------------------------------------------|------------------------------------|
| `include/linux/clocksource.h`              | clocksource 结构体定义              |
| `include/linux/clockchips.h`               | clock_event_device 结构体定义       |
| `include/linux/hrtimer.h`                  | hrtimer API 声明                   |
| `include/linux/hrtimer_types.h`            | hrtimer 核心结构体定义              |
| `include/linux/timekeeper_internal.h`      | timekeeper/tk_read_base 定义        |
| `include/linux/delay.h`                    | 延迟函数声明                        |
| `kernel/time/timekeeping.c`                | timekeeping 核心实现                |
| `kernel/time/timer.c`                      | timer wheel 实现                   |
| `kernel/time/hrtimer.c`                    | hrtimer 核心实现                   |
| `kernel/time/tick-sched.c`                 | NO_HZ tickless 实现                |
| `kernel/time/ntp.c`                        | NTP PLL 算法实现                   |
| `kernel/time/clocksource.c`                | clocksource 注册/watchdog 实现      |
| `kernel/time/sleep_timeout.c`              | schedule_timeout 实现              |
| `arch/x86/entry/vdso/vma.c`               | x86 vDSO 映射                      |
| `lib/vdso/gettimeofday.c`                  | vDSO clock_gettime 通用实现        |

### 12.4 常见性能问题与优化建议

**问题 1：过度使用 `clock_gettime(CLOCK_REALTIME)` 系统调用**

若未能利用 vDSO（如某些容器环境、禁用了 vDSO 的内核），每次调用约 200-300ns。应确认 vDSO 可用（`/proc/self/maps` 中能看到 `[vdso]` 段），或改用 `CLOCK_MONOTONIC`（同样走 vDSO）。

**问题 2：大量 hrtimer 在同一时刻到期**

导致中断处理时间过长。使用 `hrtimer_start_range_ns()` 提供适当的 range（允许内核批量合并），或在设计上错开到期时间。

**问题 3：高 HZ 值增加系统开销**

HZ=1000 时每秒 1000 次 tick 中断（即使 NO_HZ 下 idle 时停止）。在纯计算类负载中考虑使用 NO_HZ_FULL 减少调度器 tick。

**问题 4：TSC 在虚拟机中不可靠**

虚拟机 vCPU 迁移可能导致 TSC 不一致，watchdog 会将 TSC 标记为不稳定并降级到 HPET/ACPI PM。建议使用半虚拟化时钟（kvm_clock，rating=400）。

**问题 5：`udelay` 在高频率路径中忙等**

驱动程序中频繁的 `udelay()` 会浪费大量 CPU 时间。应分析是否可以改为异步等待（completion、hrtimer）。

### 12.5 调试工具

```bash
# 查看当前 clocksource
cat /sys/devices/system/clocksource/clocksource0/current_clocksource
# tsc

# 查看可用 clocksource
cat /sys/devices/system/clocksource/clocksource0/available_clocksource
# tsc hpet acpi_pm

# 强制切换（测试用）
echo hpet > /sys/devices/system/clocksource/clocksource0/current_clocksource

# 查看 hrtimer 状态
cat /proc/timer_list | head -100

# 查看 timer wheel 状态
cat /proc/timer_stats  # 需要先 echo 1 > /proc/timer_stats

# 查看 NO_HZ 统计
cat /proc/interrupts | grep LOC   # 本地定时中断计数
```

---

*由 Claude Code 分析生成*

# Linux 中断与软中断机制深度解析

> 基于 Linux Kernel 源码深度分析
> 关键源文件：`include/linux/irqdesc.h` | `include/linux/irq.h` | `include/linux/irqdomain.h`
> `include/linux/interrupt.h` | `kernel/softirq.c` | `kernel/workqueue.c`

---

## 目录

1. [中断体系总览](#1-中断体系总览)
2. [硬件中断处理](#2-硬件中断处理)
3. [irq_domain 中断域](#3-irq_domain-中断域)
4. [MSI / MSI-X 机制](#4-msi--msi-x-机制)
5. [softirq 软中断](#5-softirq-软中断)
6. [tasklet](#6-tasklet)
7. [workqueue 工作队列](#7-workqueue-工作队列)
8. [中断线程化（threaded IRQ）](#8-中断线程化threaded-irq)
9. [中断亲和性与负载均衡](#9-中断亲和性与负载均衡)
10. [抢占计数器与上下文语义](#10-抢占计数器与上下文语义)

---

## 1. 中断体系总览

Linux 的中断处理体系从硬件信号到最终执行，跨越多个抽象层次。整体架构如下：

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Linux 中断处理全链路                                │
│                                                                             │
│  ┌──────────┐   电信号    ┌─────────────────────┐                          │
│  │ 硬件设备  │ ─────────► │  中断控制器           │                          │
│  └──────────┘            │  (APIC/GIC/IOAPIC)   │                          │
│                          └──────────┬──────────┘                           │
│                                     │ hwirq → linux IRQ 映射 (irq_domain)  │
│                                     ▼                                       │
│                          ┌──────────────────────┐                          │
│                          │  CPU 响应 INTR 引脚   │                          │
│                          │  保存寄存器/切换内核栈 │                          │
│                          └──────────┬───────────┘                          │
│                                     │                                       │
│                                     ▼ x86: IDT → common_interrupt()        │
│                          ┌──────────────────────┐                          │
│                          │   irq_enter_rcu()     │ ← 进入硬中断上下文       │
│                          │   irq_enter()         │   preempt_count += HARD  │
│                          └──────────┬───────────┘                          │
│                                     │                                       │
│                                     ▼                                       │
│                          ┌──────────────────────┐                          │
│                          │ generic_handle_irq_   │                          │
│                          │   desc(irq_desc)      │                          │
│                          │  desc->handle_irq()   │ ← flow handler           │
│                          └──────────┬───────────┘                          │
│                                     │                                       │
│                                     ▼                                       │
│                          ┌──────────────────────┐                          │
│                          │ handle_irq_event()    │                          │
│                          │  for each irqaction:  │                          │
│                          │    action->handler()  │ ← 驱动 ISR (上半部)      │
│                          └──────────┬───────────┘                          │
│                                     │                                       │
│                                     ▼                                       │
│                          ┌──────────────────────┐                          │
│                          │ irq_exit_rcu()        │ ← 退出硬中断上下文       │
│                          │  preempt_count -= HARD│                          │
│                          │  invoke_softirq()     │                          │
│                          └──────────┬───────────┘                          │
│                                     │                                       │
│              ┌──────────────────────┼───────────────────┐                  │
│              │                      │                    │                  │
│              ▼                      ▼                    ▼                  │
│       __do_softirq()         wakeup_softirqd()     threaded irq             │
│      (irq栈上直接运行)        (唤醒ksoftirqd)       (irq_thread kthread)    │
│              │                                                               │
│    ┌─────────┴──────────┐                                                   │
│    │ NET_TX  NET_RX      │                                                   │
│    │ TIMER   TASKLET     │ ← 10种 softirq                                   │
│    │ SCHED   RCU  ...   │                                                   │
│    └────────────────────┘                                                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

这一链路的关键设计原则是：**上半部（top half）尽量简短，下半部（bottom half）延迟执行**。硬中断处于最高优先级，执行时间过长会导致系统响应延迟。Linux 将耗时操作推入 softirq、tasklet 或 workqueue 中执行。

---

## 2. 硬件中断处理

### 2.1 irq_desc 结构体

每个逻辑中断号（Linux IRQ number）对应一个 `irq_desc` 结构体，它是中断系统的核心数据结构。定义于 `include/linux/irqdesc.h:80`：

```c
struct irq_desc {
    struct irq_common_data  irq_common_data;
    struct irq_data         irq_data;
    struct irqstat __percpu *kstat_irqs;      /* 每CPU中断统计 */
    irq_flow_handler_t      handle_irq;       /* 流控处理函数 */
    struct irqaction        *action;          /* IRQ动作链表 */
    unsigned int            status_use_accessors;
    unsigned int            core_internal_state__do_not_mess_with_it;
    unsigned int            depth;            /* 嵌套 disable 深度 */
    unsigned int            wake_depth;       /* 嵌套 wake 深度 */
    unsigned int            tot_count;
    unsigned int            irq_count;        /* 用于检测卡死IRQ */
    unsigned long           last_unhandled;   /* 未处理计数老化计时器 */
    unsigned int            irqs_unhandled;
    atomic_t                threads_handled;
    int                     threads_handled_last;
    raw_spinlock_t          lock;             /* SMP 保护锁 */
    struct cpumask          *percpu_enabled;
#ifdef CONFIG_SMP
    struct irq_redirect     redirect;         /* 中断重定向（irq_work） */
    const struct cpumask    *affinity_hint;   /* 用户空间亲和性提示 */
    struct irq_affinity_notify *affinity_notify;
#ifdef CONFIG_GENERIC_PENDING_IRQ
    cpumask_var_t           pending_mask;     /* 待重平衡中断 */
#endif
#endif
    unsigned long           threads_oneshot;  /* oneshot线程位域 */
    atomic_t                threads_active;   /* 活跃线程数 */
    wait_queue_head_t       wait_for_threads; /* sync_irq等待队列 */
    ...
    struct mutex            request_mutex;    /* request/free 保护 */
    int                     parent_irq;
    struct module           *owner;
    const char              *name;            /* /proc/interrupts 显示 */
} ____cacheline_internodealigned_in_smp;
```

（`include/linux/irqdesc.h:80-133`）

关键字段说明：

| 字段 | 含义 |
|------|------|
| `handle_irq` | 流控处理函数，区分边沿触发（`handle_edge_irq`）和电平触发（`handle_level_irq`） |
| `action` | `irqaction` 链表头，支持多个驱动共享同一 IRQ（`IRQF_SHARED`） |
| `depth` | 嵌套 `disable_irq()` 计数，只有 depth == 0 才真正开启 |
| `lock` | raw_spinlock，在中断上下文中保护描述符 |
| `kstat_irqs` | per-CPU 中断计数，显示在 `/proc/interrupts` |

`irq_desc` 的存储方式取决于内核配置：
- `CONFIG_SPARSE_IRQ`（默认）：通过 `radix tree` 按需分配，节省内存
- 非 `SPARSE_IRQ`：静态数组 `irq_desc[NR_IRQS]`（`include/linux/irqdesc.h:141`）

#### irq_data 与 irq_common_data

`irq_desc` 内嵌两个 chip 相关结构（`include/linux/irq.h:177-188`）：

```c
struct irq_data {
    u32                 mask;      /* 预计算的寄存器位掩码 */
    unsigned int        irq;       /* Linux 中断号 */
    irq_hw_number_t     hwirq;     /* 硬件中断号（局部于irq_domain） */
    struct irq_common_data *common;
    struct irq_chip     *chip;     /* 指向 irq_chip 操作集 */
    struct irq_domain   *domain;   /* 所属中断域 */
#ifdef CONFIG_IRQ_DOMAIN_HIERARCHY
    struct irq_data     *parent_data; /* 层级域的父节点 */
#endif
    void                *chip_data;  /* chip 私有数据 */
};
```

`irq_common_data` 存放跨 chip 共享的数据（`include/linux/irq.h:145-161`），包括 NUMA 节点编号、亲和性掩码（`affinity`、`effective_affinity`）以及 MSI 描述符指针。

### 2.2 irq_chip 操作集

`irq_chip` 定义了中断控制器（如 APIC、GIC）向 Linux 中断核心暴露的操作接口，定义于 `include/linux/irq.h:494-547`：

```c
struct irq_chip {
    const char  *name;
    /* 生命周期 */
    unsigned int (*irq_startup)(struct irq_data *data);
    void         (*irq_shutdown)(struct irq_data *data);
    void         (*irq_enable)(struct irq_data *data);
    void         (*irq_disable)(struct irq_data *data);
    /* 硬件操作 */
    void         (*irq_ack)(struct irq_data *data);
    void         (*irq_mask)(struct irq_data *data);
    void         (*irq_mask_ack)(struct irq_data *data);
    void         (*irq_unmask)(struct irq_data *data);
    void         (*irq_eoi)(struct irq_data *data);       /* End-Of-Interrupt */
    /* SMP 亲和性 */
    int          (*irq_set_affinity)(struct irq_data *data,
                     const struct cpumask *dest, bool force);
    void         (*irq_pre_redirect)(struct irq_data *data);
    int          (*irq_retrigger)(struct irq_data *data);
    int          (*irq_set_type)(struct irq_data *data, unsigned int flow_type);
    int          (*irq_set_wake)(struct irq_data *data, unsigned int on);
    /* 慢速总线（I2C）支持 */
    void         (*irq_bus_lock)(struct irq_data *data);
    void         (*irq_bus_sync_unlock)(struct irq_data *data);
    /* 电源管理 */
    void         (*irq_suspend)(struct irq_data *data);
    void         (*irq_resume)(struct irq_data *data);
    void         (*irq_pm_shutdown)(struct irq_data *data);
    /* MSI 组合消息 */
    void         (*irq_compose_msi_msg)(struct irq_data *data, struct msi_msg *msg);
    void         (*irq_write_msi_msg)(struct irq_data *data, struct msi_msg *msg);
    /* NMI 支持 */
    int          (*irq_nmi_setup)(struct irq_data *data);
    void         (*irq_nmi_teardown)(struct irq_data *data);
    unsigned long flags;
};
```

（`include/linux/irq.h:494-547`）

`irq_chip` 的 flags 控制特殊行为（`include/linux/irq.h:568-582`）：

```
IRQCHIP_SET_TYPE_MASKED    — 调用 irq_set_type 前先 mask
IRQCHIP_EOI_IF_HANDLED     — 仅在 handler 返回 HANDLED 时发 EOI
IRQCHIP_MASK_ON_SUSPEND    — suspend 时 mask 非 wake 中断
IRQCHIP_ONESHOT_SAFE       — oneshot 不需要 mask/unmask
IRQCHIP_SUPPORTS_NMI       — chip 可以传递 NMI
IRQCHIP_IMMUTABLE          — 不允许修改此 chip
IRQCHIP_MOVE_DEFERRED      — 在实际中断上下文中完成迁移
```

#### 边沿 vs 电平触发的 irq_chip 调用差异

```
边沿触发（handle_edge_irq）：
  CPU 进入 ISR
    → irq_chip.irq_ack()         ← 清除中断源（已记录），线可能再次拉高
    → 执行 irqaction handlers
    → irq_chip.irq_unmask()      ← 重新开放
  （不发 EOI，因为边沿已经捕获）

电平触发（handle_level_irq）：
  CPU 进入 ISR
    → irq_chip.irq_mask_ack()    ← 屏蔽并 ack
    → 执行 irqaction handlers
    → irq_chip.irq_unmask()      ← 设备清除状态后重新开放
```

### 2.3 IDT 与中断向量分配（x86）

x86 使用 IDT（Interrupt Descriptor Table）作为中断向量表，共 256 个条目：

```
向量 0-31：   CPU 异常（#DE #GP #PF 等）
向量 32-127： 外部中断（Legacy PIC 从 IRQ0 映射到向量 32 起）
向量 128：    系统调用（int 0x80 兼容层）
向量 129-238：设备中断（APIC 模式下动态分配）
向量 239-255：APIC 本地向量（定时器、错误、Spurious等）
```

x86 APIC 向量分配优先级（数值越高优先级越高）：

```
┌────────────────────────────────────────┐
│  向量 0xF0-0xFF  最高优先级（Local APIC）│
│  向量 0xE0-0xEF  IPI（处理器间中断）    │
│  向量 0xD0-0xDF  高优先级设备 MSI      │
│  向量 0x20-0xCF  普通设备中断          │
│  向量 0x00-0x1F  CPU 异常（保留）      │
└────────────────────────────────────────┘
```

`CONFIG_SPARSE_IRQ` 使能后，Linux IRQ 号与 x86 向量号之间通过 `vector_irq` per-CPU 数组进行映射，允许超过 224 个 IRQ（向量空间有限，但 Linux IRQ 号可以远超于此）。

IDT 条目类型：
- **Interrupt Gate**：进入处理程序时自动清除 EFLAGS.IF，不可重入
- **Trap Gate**：不清除 IF，用于 #DB 等调试异常

x86_64 的中断入口通过 `DEFINE_IDTENTRY_IRQ` 宏生成，最终汇聚到 `common_interrupt()`，再调用 `handle_irq()`。

### 2.4 do_IRQ → handle_irq → irqaction 调用路径

完整调用链（x86 64位）如下：

```
硬件中断触发
    │
    ▼
[汇编入口: arch/x86/entry/entry_64.S]
    │  idtentry_body
    ▼
common_interrupt()                           [arch/x86/kernel/irq.c]
    │
    ├─ irq_enter_rcu()                       [kernel/softirq.c:662]
    │   ├─ __irq_enter_raw()                 → preempt_count += HARDIRQ_OFFSET
    │   └─ account_hardirq_enter()           → RCU/时钟更新
    │
    ├─ handle_irq()                          [arch/x86/kernel/irq.c]
    │   └─ generic_handle_irq_desc(desc)     [include/linux/irqdesc.h:184]
    │       └─ desc->handle_irq(desc)        → flow handler dispatch
    │
    │  [对于边沿触发: handle_edge_irq]
    │  [对于电平触发: handle_level_irq]
    │  [对于percpu:   handle_percpu_devid_irq]
    │
    ├─ handle_irq_event(desc)               [kernel/irq/handle.c]
    │   └─ __handle_irq_event_percpu(desc)
    │       └─ for_each_action_of_desc(desc, action):
    │               res = action->handler(irq, action->dev_id)
    │               if (res == IRQ_WAKE_THREAD) → wake irq thread
    │
    └─ irq_exit_rcu()                       [kernel/softirq.c:737]
        ├─ preempt_count -= HARDIRQ_OFFSET
        └─ invoke_softirq() 或 wakeup_softirqd()
```

`irqaction` 链表的遍历：当多个驱动以 `IRQF_SHARED` 共享同一 IRQ 时，所有 handler 都会被依次调用，直到某个返回 `IRQ_HANDLED`。若全部返回 `IRQ_NONE`，内核记录为 spurious interrupt，连续发生则通过 `irqs_unhandled` 计数自动禁止该中断。

### 2.5 irqaction 结构体

`irqaction` 是连接内核中断系统与驱动 ISR 的桥梁，定义于 `include/linux/interrupt.h:123-140`：

```c
struct irqaction {
    irq_handler_t       handler;       /* 上半部 handler（hardirq 上下文） */
    union {
        void            *dev_id;       /* 普通设备标识（IRQF_SHARED 唯一性） */
        void __percpu   *percpu_dev_id;/* per-CPU 设备标识 */
    };
    const struct cpumask *affinity;    /* 此 action 的 CPU 亲和性 */
    struct irqaction    *next;         /* 共享中断链表的下一个 */
    irq_handler_t       thread_fn;     /* 线程化中断的下半部 handler */
    struct task_struct  *thread;       /* 线程化中断的内核线程 */
    struct irqaction    *secondary;    /* 强制线程化时的次级 action */
    unsigned int        irq;           /* 中断号 */
    unsigned int        flags;         /* IRQF_* 标志 */
    unsigned long       thread_flags;  /* 线程状态标志 */
    unsigned long       thread_mask;   /* 跟踪线程活动的位域 */
    const char          *name;         /* /proc/interrupts 显示名 */
    struct proc_dir_entry *dir;
} ____cacheline_internodealigned_in_smp;
```

`IRQF_*` 标志含义（`include/linux/interrupt.h:74-90`）：

| 标志 | 值 | 含义 |
|------|-----|------|
| `IRQF_SHARED` | 0x80 | 允许多设备共享此 IRQ |
| `IRQF_TIMER` | 0x200\|... | 定时器中断，含 NO_SUSPEND + NO_THREAD |
| `IRQF_PERCPU` | 0x400 | per-CPU 中断 |
| `IRQF_NOBALANCING` | 0x800 | 排除于 IRQ 负载均衡 |
| `IRQF_ONESHOT` | 0x2000 | 中断线在 threaded handler 完成前保持关闭 |
| `IRQF_NO_SUSPEND` | 0x4000 | suspend 期间不禁用 |
| `IRQF_NO_THREAD` | 0x10000 | 不可线程化 |
| `IRQF_NO_AUTOEN` | 0x80000 | 注册后不自动开启 |

### 2.6 中断嵌套与 IRQF_DISABLED 历史

**历史背景**：早期 Linux（2.6.35 之前）支持通过 `IRQF_DISABLED` 标志请求在 handler 运行期间保持中断全局禁用。2.6.35 之后该标志被废弃，内核强制所有 hardirq handler 运行时屏蔽本地 CPU 中断（通过 IDT 的 Interrupt Gate 机制自动完成）。

**现代内核的中断嵌套规则**：

```
同一 CPU 上的中断处理规则（现代内核）：
┌──────────────────────────────────────────────────────┐
│  硬中断处理期间，EFLAGS.IF = 0（Interrupt Gate 效果） │
│  → 同一 CPU 上的硬中断不能嵌套                        │
│                                                       │
│  例外情况：                                            │
│  1. NMI（Non-Maskable Interrupt）：无视 IF，可抢占任意│
│     上下文，包括普通硬中断处理中                       │
│  2. 极少数老驱动在 handler 内手动调用 local_irq_enable│
│     （不推荐，现代驱动禁止此用法）                    │
└──────────────────────────────────────────────────────┘
```

**preempt_count 硬中断位**：进入硬中断时 `preempt_count += HARDIRQ_OFFSET`（`include/linux/preempt.h:52`），这使得 `in_hardirq()` 返回真，防止调度器在中断上下文中调度。

---

## 3. irq_domain 中断域

### 3.1 irq_domain 结构体

`irq_domain` 解决了"硬件中断号（hwirq）→ Linux 逻辑中断号（virq）"的映射问题，定义于 `include/linux/irqdomain.h:168-197`：

```c
struct irq_domain {
    struct list_head        link;           /* 全局 irq_domain 链表 */
    const char              *name;
    const struct irq_domain_ops *ops;
    void                    *host_data;     /* controller 私有数据 */
    unsigned int            flags;          /* IRQ_DOMAIN_FLAG_* */
    unsigned int            mapcount;       /* 已映射中断数 */
    struct mutex            mutex;
    struct irq_domain       *root;          /* 层级域的根 */

    /* 可选字段 */
    struct fwnode_handle    *fwnode;        /* 固件节点（DT/ACPI） */
    enum irq_domain_bus_token bus_token;
    struct irq_domain_chip_generic *gc;
    struct device           *dev;
    struct device           *pm_dev;
#ifdef CONFIG_IRQ_DOMAIN_HIERARCHY
    struct irq_domain       *parent;        /* 层级域的父节点 */
#endif
#ifdef CONFIG_GENERIC_MSI_IRQ
    const struct msi_parent_ops *msi_parent_ops;
#endif
    void                    (*exit)(struct irq_domain *d);

    /* 反向映射数据 */
    irq_hw_number_t         hwirq_max;     /* HW IRQ 号上限 */
    unsigned int            revmap_size;   /* 线性表大小 */
    struct radix_tree_root  revmap_tree;   /* hwirq > revmap_size 时用 */
    struct irq_data __rcu   *revmap[];     /* 线性映射表（柔性数组） */
};
```

（`include/linux/irqdomain.h:168-197`）

`irq_domain_ops` 定义了 domain 的操作接口（`include/linux/irqdomain.h:99-125`）：

```c
struct irq_domain_ops {
    int  (*match)(struct irq_domain *d, struct device_node *node,
                  enum irq_domain_bus_token bus_token);
    int  (*select)(struct irq_domain *d, struct irq_fwspec *fwspec,
                   enum irq_domain_bus_token bus_token);
    int  (*map)(struct irq_domain *d, unsigned int virq,
                irq_hw_number_t hw);       /* 建立 virq→hwirq 映射 */
    void (*unmap)(struct irq_domain *d, unsigned int virq);
    int  (*xlate)(struct irq_domain *d, struct device_node *node,
                  const u32 *intspec, unsigned int intsize,
                  unsigned long *out_hwirq, unsigned int *out_type);
#ifdef CONFIG_IRQ_DOMAIN_HIERARCHY
    int  (*alloc)(struct irq_domain *d, unsigned int virq,
                  unsigned int nr_irqs, void *arg);
    void (*free)(struct irq_domain *d, unsigned int virq,
                 unsigned int nr_irqs);
    int  (*activate)(struct irq_domain *d, struct irq_data *irqd,
                     bool reserve);
    void (*deactivate)(struct irq_domain *d, struct irq_data *irq_data);
    int  (*translate)(struct irq_domain *d, struct irq_fwspec *fwspec,
                      unsigned long *out_hwirq, unsigned int *out_type);
    int  (*get_fwspec_info)(struct irq_fwspec *fwspec,
                            struct irq_fwspec_info *info);
#endif
};
```

### 3.2 三种 Lookup 策略

`irq_domain` 支持三种反向映射策略，根据 hwirq 数量和分布选择：

```
┌─────────────────────────────────────────────────────────────────┐
│               irq_domain 三种 Lookup 策略                       │
│                                                                  │
│  1. 线性映射（Linear Map）                                        │
│     struct irq_data *revmap[]  ← 柔性数组，以 hwirq 为下标      │
│     适用：hwirq 连续，数量 < revmap_size                          │
│     查找：O(1) 直接数组索引                                       │
│     irq_domain->revmap[hwirq] → irq_data                        │
│                                                                  │
│  2. Radix Tree（稀疏映射）                                        │
│     struct radix_tree_root revmap_tree                           │
│     适用：hwirq 不连续或超过 revmap_size                          │
│     查找：O(log n)  radix tree lookup                            │
│     radix_tree_lookup(&domain->revmap_tree, hwirq)              │
│                                                                  │
│  3. 无映射（No-map）                                              │
│     IRQ_DOMAIN_FLAG_NO_MAP                                       │
│     适用：hwirq 直接就是 virq（如 legacy ISA）                    │
│     查找：hwirq == virq，无需查表                                  │
└─────────────────────────────────────────────────────────────────┘
```

查找逻辑（`kernel/irq/irqdomain.c`，`irq_find_mapping()` 函数）：
1. 先检查 `hwirq < domain->revmap_size`，是则走线性映射
2. 否则用 `radix_tree_lookup()` 查稀疏树
3. 若 `IRQ_DOMAIN_FLAG_NO_MAP` 置位，直接返回 hwirq 作为 virq

### 3.3 irq_domain_alloc_irqs() 流程

```
irq_domain_alloc_irqs(domain, nr_irqs, node, arg)
    │
    ├─ irq_alloc_descs()          ← 分配 nr_irqs 个连续 Linux IRQ 号
    │   └─ bitmap_find_next_zero_area()  ← 在 allocated_irqs bitmap 中找空位
    │
    ├─ irq_domain_alloc_irqs_hierarchy(domain, virq, nr_irqs, arg)
    │   └─ domain->ops->alloc(domain, virq, nr_irqs, arg)
    │       │
    │       │  [对于层级域，递归调用 parent->ops->alloc()]
    │       │
    │       └─ 为每个 irq_data 设置 chip、hwirq、parent_data
    │
    ├─ irq_domain_insert_irq(virq)  ← 插入反向映射
    │   └─ 根据 hwirq 大小选择线性或 radix tree 插入
    │
    └─ irq_domain_activate_irq(irq_data, false)
        └─ domain->ops->activate()  ← 通知 HW 该中断已分配
```

层级 irq_domain 的意义：一个外设中断可能需要经过多级中断控制器（MSI → ITS → GIC → CPU），每级都有独立的 domain，通过 `parent_data` 链接成链，`alloc` 操作从底向上递归完成。

### 3.4 GIC（ARM）与 APIC（x86）实例

**ARM GIC irq_domain**：

```
┌─────────────────────────────────────────────────────────────┐
│              ARM GICv3 irq_domain 层级结构                   │
│                                                              │
│  ┌─────────────┐     ┌──────────────┐    ┌──────────────┐  │
│  │   设备 MSI   │────►│  ITS domain  │───►│  GIC domain  │  │
│  │ (hwirq=事件) │     │(hwirq=INTID) │    │(hwirq=SPI/PPI│  │
│  └─────────────┘     └──────────────┘    └──────────────┘  │
│                                                    │         │
│                                          irq_chip: gic_irq  │
│                                          .irq_mask → GICD   │
│                                          .irq_eoi  → GICR   │
│                                          .irq_set_affinity   │
│                                               → GICR_IROUTER │
└─────────────────────────────────────────────────────────────┘
```

GIC domain 由 `drivers/irqchip/irq-gic-v3.c` 实现：
- `gic_irq_domain_alloc()` 负责将 INTID 映射到 Linux virq
- SPI（Shared Peripheral Interrupt）的 INTID 从 32 开始
- SGI（Software Generated Interrupt）：INTID 0-15，用于 IPI

**x86 APIC irq_domain**：

```
┌─────────────────────────────────────────────────────────────┐
│              x86 APIC irq_domain 层级结构                    │
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌────────────────┐  │
│  │  PCI MSI    │───►│ vector domain│───►│  APIC domain   │  │
│  │  设备       │    │(分配x86向量) │    │ (Local APIC)   │  │
│  └─────────────┘    └─────────────┘    └────────────────┘  │
│                                                              │
│  irq_chip: apic_chip                                        │
│    .irq_set_affinity → 写 Local APIC ICR                    │
│    .irq_ack          → EOI（写 Local APIC EOI 寄存器）       │
└─────────────────────────────────────────────────────────────┘
```

IOAPIC 通过 `irq_domain_add_linear()` 创建线性映射 domain，将 GSI（Global System Interrupt）映射到 Linux IRQ 号，再通过层级 domain 分配 APIC 向量。

---

## 4. MSI / MSI-X 机制

### 4.1 PCI MSI Capability 解析

MSI（Message Signaled Interrupts）通过写 MMIO 地址来"发送"中断，消除了传统引线中断的瓶颈。

```
PCI 配置空间 MSI Capability 结构：
┌───────────────────────────────────────────────────────────┐
│  Offset  │  字段              │  说明                      │
│──────────────────────────────────────────────────────────│
│   00h    │  Cap ID (0x05)     │  MSI capability ID         │
│   01h    │  Next Pointer      │  链到下一个 capability     │
│   02h    │  Message Control   │  MSI 控制寄存器            │
│          │  [2:1] MME         │  当前分配的向量数（log2）   │
│          │  [6:4] MMC         │  设备支持的最大向量数       │
│          │    [8] 64-bit cap  │  是否支持 64bit 地址        │
│   04h    │  Message Address   │  低32位写入地址             │
│   08h    │  Message Upper Addr│  高32位（64bit capable）    │
│   0Ch    │  Message Data      │  写入的数据（中断向量号）   │
│   10h    │  Mask Bits         │  per-vector 屏蔽（可选）    │
│   14h    │  Pending Bits      │  待处理中断位图（可选）     │
└───────────────────────────────────────────────────────────┘
```

x86 上，Message Address = `0xFEExxxxx`（Local APIC 地址范围），Message Data 包含目标向量号和 Delivery Mode。设备通过 PCI 写操作将数据写入该地址，触发目标 CPU 的 APIC 中断，**无需中断线**。

### 4.2 MSI-X Table 映射

MSI-X 相较 MSI 的改进：
- 支持多达 2048 个独立向量（MSI 最多 32 个）
- 每个向量可独立配置 Address 和 Data
- 通过 BAR 映射的 MMIO 区域管理（不在配置空间）

```
MSI-X Table 布局（BAR 中的 MMIO 区域）：
┌──────────────────────────────────────────────────────────┐
│  Entry 0:  Message Address Low  (32bit)                   │
│            Message Address High (32bit)                   │
│            Message Data         (32bit)                   │
│            Vector Control       (32bit) [bit0=mask]       │
│  Entry 1:  ...                                            │
│  ...                                                      │
│  Entry N:  ...                                            │
│                                                           │
│  MSI-X PBA（Pending Bit Array）：                         │
│  每 bit 对应一个 MSI-X 向量的待处理状态                    │
└──────────────────────────────────────────────────────────┘
```

### 4.3 msi_domain_alloc_irqs() 流程

```
msi_domain_alloc_irqs(dev, domain, nvec)
    │
    ├─ msi_setup_msi_desc()       ← 填写 msi_desc（地址、数据、掩码）
    │
    ├─ irq_domain_alloc_irqs(msi_domain, nvec, node, &info)
    │   └─ [层级调用: MSI domain → vector domain → APIC domain]
    │       每层 ops->alloc() 分别：
    │         MSI domain：   irq_chip_compose_msi_msg() 组装消息
    │         vector domain：分配 x86 向量号（apic_get_vector）
    │         APIC domain：  写 Local APIC ICR 激活
    │
    ├─ msi_domain_activate()      ← 将消息写入 PCI 配置空间/BAR
    │   └─ 调用 irq_chip.irq_write_msi_msg()
    │       └─ 写 MSI Capability 的 Address/Data 寄存器
    │
    └─ enable_msi() / pci_enable_msi_range()
        └─ 设置 Message Control 的 MSI Enable 位
```

驱动通过 `pci_alloc_irq_vectors()` 申请 MSI-X 向量，随后对每个向量调用 `request_irq()` 注册 handler，实现多队列网卡、NVMe 等场景下的高性能中断。

---

## 5. softirq 软中断

### 5.1 10 种 softirq 类型

softirq 是 Linux 中断下半部的核心机制，定义于 `include/linux/interrupt.h:550-563`：

```c
enum
{
    HI_SOFTIRQ=0,        /* 高优先级 tasklet */
    TIMER_SOFTIRQ,       /* 定时器轮处理 */
    NET_TX_SOFTIRQ,      /* 网络发送 */
    NET_RX_SOFTIRQ,      /* 网络接收 */
    BLOCK_SOFTIRQ,       /* 块设备 IO 完成 */
    IRQ_POLL_SOFTIRQ,    /* IRQ 轮询 */
    TASKLET_SOFTIRQ,     /* 普通 tasklet */
    SCHED_SOFTIRQ,       /* 调度器（负载均衡） */
    HRTIMER_SOFTIRQ,     /* 高精度定时器 */
    RCU_SOFTIRQ,         /* RCU 回调处理（始终最后） */

    NR_SOFTIRQS          /* = 10 */
};
```

softirq 优先级按编号从小到大降低：HI_SOFTIRQ 最高，RCU_SOFTIRQ 最低。`kernel/softirq.c:64-67` 中定义了名称数组：

```c
const char * const softirq_to_name[NR_SOFTIRQS] = {
    "HI", "TIMER", "NET_TX", "NET_RX", "BLOCK", "IRQ_POLL",
    "TASKLET", "SCHED", "HRTIMER", "RCU"
};
```

这些名称显示在 `/proc/softirqs` 输出中。

各 softirq 的典型使用场景：

| softirq | 注册者 | 触发时机 |
|---------|--------|----------|
| `HI_SOFTIRQ` | tasklet_hi 机制 | `tasklet_hi_schedule()` |
| `TIMER_SOFTIRQ` | timer wheel | 每个 jiffy tick 驱动 |
| `NET_TX_SOFTIRQ` | 网络栈 | `netif_schedule()` 触发 |
| `NET_RX_SOFTIRQ` | NAPI | 网卡中断后 `napi_schedule()` |
| `BLOCK_SOFTIRQ` | 块设备层 | IO 完成回调 |
| `IRQ_POLL_SOFTIRQ` | `irq_poll` 框架 | 块设备轮询 |
| `TASKLET_SOFTIRQ` | tasklet 机制 | `tasklet_schedule()` |
| `SCHED_SOFTIRQ` | 调度器 | SMP 负载均衡 tick |
| `HRTIMER_SOFTIRQ` | hrtimer | 高精度定时器到期 |
| `RCU_SOFTIRQ` | RCU 子系统 | `rcu_sched_qs()` 等 |

### 5.2 softirq_action 数组

全局数组 `softirq_vec` 存放所有 softirq 的 handler，定义于 `kernel/softirq.c:60`：

```c
static struct softirq_action softirq_vec[NR_SOFTIRQS] __cacheline_aligned_in_smp;
```

`softirq_action` 结构极为简洁（`include/linux/interrupt.h:590-593`）：

```c
struct softirq_action
{
    void (*action)(void);
};
```

通过 `open_softirq()` 注册 handler（`kernel/softirq.c:793-796`）：

```c
void open_softirq(int nr, void (*action)(void))
{
    softirq_vec[nr].action = action;
}
```

例如初始化时（`kernel/softirq.c:1046-1047`）：

```c
open_softirq(TASKLET_SOFTIRQ, tasklet_action);
open_softirq(HI_SOFTIRQ, tasklet_hi_action);
```

### 5.3 raise_softirq() → do_softirq() 执行路径

```
raise_softirq(nr)                        [kernel/softirq.c:777]
    │
    ├─ local_irq_save()
    ├─ raise_softirq_irqoff(nr)          [kernel/softirq.c:760]
    │   ├─ __raise_softirq_irqoff(nr)   [kernel/softirq.c:786]
    │   │   └─ or_softirq_pending(1UL << nr)
    │   │       → __this_cpu_or(irq_stat.__softirq_pending, bit)
    │   │
    │   └─ if (!in_interrupt() && should_wake_ksoftirqd())
    │       └─ wakeup_softirqd()
    └─ local_irq_restore()
```

pending 位图的每个 bit 对应一种 softirq，用原子 OR 操作设置，避免了锁的需要（每 CPU 独立）。

**执行时机**：softirq 在以下场合被触发执行：

```
触发 softirq 执行的时机：
┌─────────────────────────────────────────────────────────┐
│  1. 硬中断退出时（最常见）                               │
│     irq_exit_rcu() → __irq_exit_rcu() → invoke_softirq()│
│                                                          │
│  2. local_bh_enable()（重新开启 BH 时）                  │
│     __local_bh_enable_ip() → do_softirq()               │
│                                                          │
│  3. 进程主动调用 do_softirq()（不推荐直接调用）           │
│                                                          │
│  4. ksoftirqd 内核线程（后台处理）                        │
└─────────────────────────────────────────────────────────┘
```

`invoke_softirq()`（非 RT 内核）的逻辑（`kernel/softirq.c:487-508`）：

```c
static inline void invoke_softirq(void)
{
    if (!force_irqthreads() || !__this_cpu_read(ksoftirqd)) {
#ifdef CONFIG_HAVE_IRQ_EXIT_ON_IRQ_STACK
        __do_softirq();        /* 在 IRQ 栈上直接运行 */
#else
        do_softirq_own_stack();/* 切换到独立的 softirq 栈 */
#endif
    } else {
        wakeup_softirqd();     /* 强制线程化时委托给 ksoftirqd */
    }
}
```

`__do_softirq()`（即 `handle_softirqs(false)`）的核心循环（`kernel/softirq.c:579-652`）：

```c
static void handle_softirqs(bool ksirqd)
{
    unsigned long end = jiffies + MAX_SOFTIRQ_TIME;  /* 2ms 超时 */
    int max_restart = MAX_SOFTIRQ_RESTART;           /* 最多重启 10 次 */
    struct softirq_action *h;
    __u32 pending;

    pending = local_softirq_pending();

    softirq_handle_begin();   /* preempt_count += SOFTIRQ_OFFSET */

restart:
    set_softirq_pending(0);   /* 清除 pending bitmap（原子操作后已读出） */
    local_irq_enable();

    h = softirq_vec;
    while ((softirq_bit = ffs(pending))) {  /* 找最低置位的 softirq */
        h += softirq_bit - 1;
        vec_nr = h - softirq_vec;

        kstat_incr_softirqs_this_cpu(vec_nr);
        trace_softirq_entry(vec_nr);
        h->action();            /* 调用实际的 softirq handler */
        trace_softirq_exit(vec_nr);
        h++;
        pending >>= softirq_bit;
    }

    local_irq_disable();
    pending = local_softirq_pending();  /* 检查是否有新的 pending */
    if (pending) {
        if (time_before(jiffies, end) && !need_resched() && --max_restart)
            goto restart;
        wakeup_softirqd();  /* 超时或需要调度：委托给 ksoftirqd */
    }

    softirq_handle_end();   /* preempt_count -= SOFTIRQ_OFFSET */
}
```

两个关键常量（`kernel/softirq.c:543-544`）：
- `MAX_SOFTIRQ_TIME`：2ms（防止过长占用 CPU）
- `MAX_SOFTIRQ_RESTART`：10次（防止 softirq 风暴）

### 5.4 ksoftirqd 线程与执行上限

当 softirq 处理时间超过 2ms 或已有新的 pending softirq 且需要调度时，`handle_softirqs()` 通过 `wakeup_softirqd()` 唤醒 per-CPU 的 `ksoftirqd` 内核线程。

```
ksoftirqd 线程框架（kernel/softirq.c:1103-1108）：

static struct smp_hotplug_thread softirq_threads = {
    .store              = &ksoftirqd,
    .thread_should_run  = ksoftirqd_should_run,
    .thread_fn          = run_ksoftirqd,
    .thread_comm        = "ksoftirqd/%u",
};
```

`run_ksoftirqd()`（`kernel/softirq.c:1055-1069`）：

```c
static void run_ksoftirqd(unsigned int cpu)
{
    ksoftirqd_run_begin();           /* 禁用本地 BH，禁用 IRQ */
    if (local_softirq_pending()) {
        handle_softirqs(true);       /* 与 __do_softirq 相同逻辑 */
        ksoftirqd_run_end();
        cond_resched();              /* 给其他进程机会运行 */
        return;
    }
    ksoftirqd_run_end();
}
```

ksoftirqd 的调度策略是 SCHED_NORMAL（普通优先级），确保它不会完全抢占用户态进程。`cond_resched()` 在每轮处理后检查是否应切换到更高优先级的任务。

```
softirq 执行决策树：
┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  irq_exit() 时检测到 pending softirq                        │
│         │                                                    │
│         ▼                                                    │
│  force_irqthreads() 开启？                                   │
│      YES → wakeup_softirqd()  ← PREEMPT_RT 场景            │
│       NO →                                                   │
│         ▼                                                    │
│  在 IRQ 栈上执行 __do_softirq()                              │
│         │                                                    │
│     处理完所有 pending？ & 未超时? & 未需调度?               │
│      YES → 继续（最多重启 10 次）                            │
│       NO → wakeup_softirqd()  ← 剩余交给 ksoftirqd         │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. tasklet

### 6.1 tasklet_struct 结构体

tasklet 是基于 softirq 实现的轻量级延迟执行机制，提供了 softirq 没有的串行保证（同一 tasklet 不会并发执行）。定义于 `include/linux/interrupt.h:691-702`：

```c
struct tasklet_struct
{
    struct tasklet_struct *next;  /* 链表中的下一个 tasklet */
    unsigned long state;          /* TASKLET_STATE_SCHED / TASKLET_STATE_RUN */
    atomic_t count;               /* 禁用计数，0 表示启用 */
    bool use_callback;            /* true: 使用新式 callback，false: 使用 func */
    union {
        void (*func)(unsigned long data);        /* 旧式接口 */
        void (*callback)(struct tasklet_struct *t); /* 新式接口 */
    };
    unsigned long data;           /* 传递给 func 的参数 */
};
```

状态标志（`include/linux/interrupt.h:733-737`）：

```c
enum
{
    TASKLET_STATE_SCHED, /* 已调度，等待执行 */
    TASKLET_STATE_RUN    /* 正在执行（SMP 上用于防并发） */
};
```

- `TASKLET_STATE_SCHED`：位 0，通过 `test_and_set_bit()` 原子设置，防止重复调度
- `TASKLET_STATE_RUN`：位 1（SMP），通过 `tasklet_trylock()` 保证单核执行
- `count`：引用计数，`tasklet_disable()` 增加，`tasklet_enable()` 减少，非零时不执行

### 6.2 tasklet_schedule() → softirq 调度

```
tasklet_schedule(t)                [include/linux/interrupt.h:758]
    │
    ├─ test_and_set_bit(TASKLET_STATE_SCHED, &t->state)
    │   → 若已调度，直接返回（防重复）
    │
    └─ __tasklet_schedule(t)       [kernel/softirq.c:825]
        └─ __tasklet_schedule_common(t, &tasklet_vec, TASKLET_SOFTIRQ)
            │
            ├─ local_irq_save()
            ├─ head = this_cpu_ptr(&tasklet_vec)
            ├─ t->next = NULL
            ├─ *head->tail = t           ← 追加到链表尾部
            ├─ head->tail = &(t->next)
            ├─ raise_softirq_irqoff(TASKLET_SOFTIRQ)  ← 触发 softirq
            └─ local_irq_restore()
```

tasklet 执行（`kernel/softirq.c:903-947`，`tasklet_action_common()`）：

```c
static void tasklet_action_common(struct tasklet_head *tl_head,
                                  unsigned int softirq_nr)
{
    struct tasklet_struct *list;

    local_irq_disable();
    list = tl_head->head;          /* 原子地摘取链表 */
    tl_head->head = NULL;
    tl_head->tail = &tl_head->head;
    local_irq_enable();

    tasklet_lock_callback();       /* PREEMPT_RT: 持有 spinlock */
    while (list) {
        struct tasklet_struct *t = list;
        list = list->next;

        if (tasklet_trylock(t)) {  /* 尝试获取 RUN 位 */
            if (!atomic_read(&t->count)) {  /* count == 0: 未禁用 */
                if (tasklet_clear_sched(t)) {  /* 清除 SCHED 位 */
                    if (t->use_callback)
                        t->callback(t);        /* 新式接口 */
                    else
                        t->func(t->data);      /* 旧式接口 */
                }
                tasklet_unlock(t);             /* 清除 RUN 位 */
            } else {
                tasklet_unlock(t);
                /* 重新入队，再次触发 softirq */
                local_irq_disable();
                *tl_head->tail = t;
                tl_head->tail = &t->next;
                __raise_softirq_irqoff(softirq_nr);
                local_irq_enable();
            }
        }
    }
}
```

### 6.3 HI_SOFTIRQ vs TASKLET_SOFTIRQ

```
┌─────────────────────────────────────────────────────────────────┐
│           HI_SOFTIRQ vs TASKLET_SOFTIRQ 对比                    │
│                                                                  │
│  特性              HI_SOFTIRQ         TASKLET_SOFTIRQ           │
│  ─────────────────────────────────────────────────────────────  │
│  softirq 编号       0（最高优先级）    6                         │
│  数据结构          tasklet_hi_vec     tasklet_vec                │
│  调度函数          tasklet_hi_schedule tasklet_schedule          │
│  内部handler       tasklet_hi_action  tasklet_action             │
│  执行优先级        先于 NET_TX/RX/... 在 BLOCK/SCHED 之前        │
│  串行保证          同一 tasklet 不并发 同一 tasklet 不并发        │
│  推荐场景          需要极低延迟       通用下半部处理              │
└─────────────────────────────────────────────────────────────────┘
```

注意：内核注释明确提示（`include/linux/interrupt.h:544-548`）：

> "请不要分配新的 softirq，如果不是真正需要高频线程调度的话。对于几乎所有用途，tasklet 已经足够。"

因此 `HI_SOFTIRQ` 在驱动开发中极少使用，主要保留给 tasklet_hi 机制。实践中，新驱动应优先使用 workqueue，其次才是 tasklet。

---

## 7. workqueue 工作队列

### 7.1 核心数据结构

workqueue 提供了在进程上下文（而非中断上下文）中延迟执行工作项的机制，支持睡眠操作。核心结构定义于 `kernel/workqueue.c`：

**worker_pool**（`kernel/workqueue.c:186-235`）：

```c
struct worker_pool {
    raw_spinlock_t      lock;           /* pool 锁 */
    int                 cpu;            /* 关联的 CPU（bound pool） */
    int                 node;           /* NUMA 节点 */
    int                 id;             /* pool ID */
    unsigned int        flags;          /* POOL_BH/MANAGER_ACTIVE/... */

    unsigned long       last_progress_ts;
    bool                cpu_stall;      /* watchdog 检测到 CPU 停滞 */

    int                 nr_running;     /* 正在运行的 worker 数 */

    struct list_head    worklist;       /* 待执行工作项列表 */

    int                 nr_workers;     /* worker 总数 */
    int                 nr_idle;        /* 空闲 worker 数 */

    struct list_head    idle_list;      /* 空闲 worker 链表 */
    struct timer_list   idle_timer;     /* idle 超时定时器 */
    struct work_struct  idle_cull_work; /* 清理多余 idle workers */

    struct timer_list   mayday_timer;   /* 告警定时器（防卡死） */

    DECLARE_HASHTABLE(busy_hash, BUSY_WORKER_HASH_ORDER);  /* 忙碌 worker */

    struct worker       *manager;       /* 当前 manager worker */
    struct list_head    workers;        /* 所有 attached workers */

    struct ida          worker_ida;     /* worker ID 分配器 */
    struct workqueue_attrs *attrs;      /* worker 属性（CPU亲和性等） */
    struct hlist_node   hash_node;      /* unbound_pool_hash 节点 */
    int                 refcnt;         /* unbound pool 引用计数 */

    struct rcu_head     rcu;
};
```

每个 CPU 有两个标准 worker_pool（`kernel/workqueue.c:106`）：

```c
enum wq_internal_consts {
    NR_STD_WORKER_POOLS = 2,  /* 每 CPU 两个标准 pool：normal 和 highpri */
    ...
    IDLE_WORKER_TIMEOUT = 300 * HZ,  /* idle worker 存活 5 分钟 */
    MAX_IDLE_WORKERS_RATIO = 4,       /* idle 数最多为 busy 数的 1/4 */
    ...
};
```

**workqueue_struct**（`kernel/workqueue.c:340-388`）：

```c
struct workqueue_struct {
    struct list_head    pwqs;           /* 所有 pool_workqueue 链表 */
    struct list_head    list;           /* 全局 workqueue 链表 */

    struct mutex        mutex;
    int                 work_color;     /* 当前 work 颜色（flush 用） */
    int                 flush_color;    /* 正在 flush 的颜色 */
    atomic_t            nr_pwqs_to_flush;
    struct wq_flusher   *first_flusher;
    struct list_head    flusher_queue;
    struct list_head    flusher_overflow;

    struct list_head    maydays;        /* 请求 rescue 的 pwqs */
    struct worker       *rescuer;       /* rescue worker */

    int                 nr_drainers;

    int                 max_active;     /* 最大并发工作项数 */
    int                 min_active;
    int                 saved_max_active;
    int                 saved_min_active;

    struct workqueue_attrs *unbound_attrs;
    struct pool_workqueue __rcu *dfl_pwq;

    unsigned int        flags ____cacheline_aligned; /* WQ_* 标志 */
    struct pool_workqueue __rcu * __percpu *cpu_pwq; /* per-CPU pwqs */
    struct wq_node_nr_active *node_nr_active[];      /* per-NUMA node 活跃计数 */
};
```

**pool_workqueue**：连接 workqueue 和 worker_pool 的桥梁，每个 (workqueue, CPU/node) 对应一个 `pool_workqueue`，管理该 CPU 上的活跃工作项数（`kernel/workqueue.c:260-303`）。

### 7.2 有界（per-CPU）vs 无界（unbound）工作队列

```
┌─────────────────────────────────────────────────────────────────────┐
│                有界 vs 无界工作队列对比                               │
│                                                                      │
│  有界工作队列（Bound / per-CPU workqueue）                            │
│  ─────────────────────────────────────────                           │
│  • work 与提交的 CPU 绑定（scheduler 保证同 CPU 执行）                │
│  • worker 设置 CPU affinity 到对应 CPU                                │
│  • 利用 CPU 缓存局部性（cache-friendly）                              │
│  • 全局每 CPU 两个标准 pool（normal/highpri）                         │
│                                                                      │
│  CPU0 worker_pool[0]  CPU1 worker_pool[0]  CPU2 worker_pool[0]     │
│      normal               normal               normal                │
│  CPU0 worker_pool[1]  CPU1 worker_pool[1]  CPU2 worker_pool[1]     │
│      highpri              highpri              highpri               │
│                                                                      │
│  无界工作队列（Unbound workqueue）                                    │
│  ────────────────────────────────                                    │
│  • work 可在任意 CPU 执行（WQ_UNBOUND 标志）                          │
│  • 按 NUMA 拓扑（cache/node/system 等）分组                           │
│  • 适合 IO 密集型、不关心 CPU 局部性的工作                            │
│  • 每组 node/cache 共享一个 unbound worker_pool                      │
│                                                                      │
│  NUMA Node 0:  unbound_pool_A   NUMA Node 1:  unbound_pool_B       │
│     CPUs 0-7   shared workers      CPUs 8-15  shared workers        │
└─────────────────────────────────────────────────────────────────────┘
```

无界 workqueue 的 affinity scope 由 `wq_affn_names` 控制（`kernel/workqueue.c:407-414`）：

```c
static const char *wq_affn_names[WQ_AFFN_NR_TYPES] = {
    [WQ_AFFN_DFL]    = "default",   /* 系统默认（通常是 cache） */
    [WQ_AFFN_CPU]    = "cpu",
    [WQ_AFFN_SMT]    = "smt",       /* Hyper-Thread 兄弟 */
    [WQ_AFFN_CACHE]  = "cache",     /* LLC 共享范围 */
    [WQ_AFFN_NUMA]   = "numa",      /* NUMA 节点 */
    [WQ_AFFN_SYSTEM] = "system",    /* 整个系统 */
};
```

### 7.3 alloc_workqueue() 参数详解

```c
struct workqueue_struct *alloc_workqueue(const char *fmt,
                                          unsigned int flags,
                                          int max_active, ...);
```

核心标志（`include/linux/workqueue.h`）：

| 标志 | 含义 |
|------|------|
| `WQ_UNBOUND` | 无界 workqueue，不绑定 CPU |
| `WQ_FREEZABLE` | 系统 freeze 时暂停（用于 suspend/hibernate） |
| `WQ_MEM_RECLAIM` | 内存回收路径专用（防死锁，保证有 worker 可用） |
| `WQ_HIGHPRI` | 使用 highpri worker pool（nice=-20） |
| `WQ_CPU_INTENSIVE` | 标记为 CPU 密集型，不受并发管理限制 |
| `WQ_SYSFS` | 在 sysfs 中导出 |
| `WQ_POWER_EFFICIENT` | 节能模式（优先使用少数 CPU） |

`max_active` 参数：每个 CPU 上同时运行的最大工作项数：
- `max_active = 0`：使用系统默认（通常为 512 或 256）
- `max_active = 1`：串行执行（类似有序 workqueue）
- 超出限额的工作项排入 `inactive_works` 队列

```c
/* 常见使用示例 */
/* 普通有界 workqueue */
wq = alloc_workqueue("my_wq", 0, 0);

/* 无界高优先级，最多 1 个并发 */
wq = alloc_workqueue("my_ordered_wq", WQ_UNBOUND | WQ_HIGHPRI, 1);

/* 内存回收专用 */
wq = alloc_workqueue("writeback", WQ_MEM_RECLAIM, 1);

/* 节能无界 */
wq = alloc_workqueue("events_power_efficient",
                      WQ_UNBOUND | WQ_POWER_EFFICIENT, 0);
```

### 7.4 schedule_work() → queue_work_on() 路径

```
schedule_work(work)
    └─ queue_work(system_wq, work)
        └─ queue_work_on(WORK_CPU_UNBOUND, wq, work)
            │
            ├─ 确定目标 CPU：对于 bound wq，使用 current CPU
            │
            ├─ pwq = per_cpu_ptr(*wq->cpu_pwq, cpu)
            │
            ├─ 检查 work->data 是否已关联 pwq（防重复入队）
            │
            ├─ insert_work(pwq, work, head, work_flags)
            │   ├─ set_work_pwq(work, pwq, extra_flags)
            │   │   → 原子写 work->data（编码 pwq 指针 + flags）
            │   ├─ list_add_tail(&work->entry, worklist)
            │   └─ wake_up_worker(pool)
            │       └─ 若 pool->nr_idle > 0: wake_up_process(idle_worker)
            │          否则: pool_mayday_timeout → 创建新 worker
            │
            └─ 返回（work 将在 worker 线程中异步执行）
```

### 7.5 worker 线程生命周期

```
worker 生命周期状态机：

  [创建]
    │  kthread_create(worker_thread, pool, "kworker/...")
    ▼
  [PREP] ← WORKER_PREP 标志
    │  attach_worker()：加入 pool->workers 链表
    ▼
  [IDLE] ← WORKER_IDLE 标志，在 pool->idle_list 中
    │  等待 worklist 有任务或超时
    │
    │  有 work 时：
    ▼
  [BUSY] ← 从 idle_list 移出，加入 busy_hash
    │  process_one_work()：执行 work->func()
    │
    │  执行完毕：
    ├──► 若 worklist 非空 → 继续执行下一个 work
    │
    └──► 若 worklist 空 → 回到 IDLE
              │
              │ IDLE_WORKER_TIMEOUT（5分钟）后无 work：
              ▼
           [DYING] ← WORKER_DIE 标志
              │
              ▼
           [退出] kthread_stop() 后线程结束
```

并发管理机制：workqueue 通过 `nr_running` 计数器跟踪当前运行的非阻塞 worker 数。当一个 worker 因 IO 阻塞时（进入 `schedule()`），调度器通过 `wq_worker_sleeping()` 通知 pool，触发唤醒另一个 idle worker 来维持并发度。关键参数（`kernel/workqueue.c:110-118`）：

```c
MAYDAY_INITIAL_TIMEOUT = HZ / 100 >= 2 ? HZ / 100 : 2,  /* 10ms 后告警 */
MAYDAY_INTERVAL        = HZ / 10,                         /* 每 100ms 重复 */
CREATE_COOLDOWN        = HZ,                              /* 创建失败冷却 1s */
RESCUER_BATCH          = 16,                              /* rescue 每轮处理 16 个 */
HIGHPRI_NICE_LEVEL     = MIN_NICE,                        /* highpri = nice -20 */
```

BH（Bottom-Half）worker pool（`kernel/workqueue.c:81-84`）：

```c
POOL_BH         = 1 << 0,  /* BH worker pool（per-CPU, DISASSOCIATED） */
POOL_BH_DRAINING = 1 << 3, /* CPU 离线时的 drain 模式 */
```

BH pool 是 v6.5 引入的特性，允许在 softirq 上下文中执行 work，消除了 tasklet 的一些使用场景（BH worker 直接由 `workqueue_softirq_action()` 驱动，在 `tasklet_action()` 中调用）。

### 7.6 flush_workqueue() 保序机制

`flush_workqueue()` 确保所有已提交的 work 都完成执行，通过"颜色标记"机制实现（无需遍历所有 work）：

```
flush_workqueue(wq) 执行流程：

  1. 当前 work_color = N
  2. flush 前：将所有 pwq 的 work 标记为颜色 N
  3. work_color 前进到 N+1（后续新 work 用新颜色）

  4. 对每个 pwq 注入 wq_barrier（颜色 N 的哨兵）
     → barrier 完成时发出 completion

  5. 等待所有颜色 N 的 barrier 完成
     flush_color 追上 work_color 时：flush 完毕

  flush 进行中（pwq->flush_color == N）：
  ┌────────────────────────────────────────────────┐
  │  work_N_1 → work_N_2 → ... → BARRIER → work_N+1│
  │                                  ↑               │
  │                            completion.done = 1   │
  │                            唤醒 flusher          │
  └────────────────────────────────────────────────┘

  wait_for_completion(&flusher->done);  ← flusher 在此阻塞
```

`wq_flusher` 结构（`kernel/workqueue.c:308-312`）：

```c
struct wq_flusher {
    struct list_head    list;          /* flush 等待链表 */
    int                 flush_color;   /* 等待的目标颜色 */
    struct completion   done;          /* 完成时发出 */
};
```

`flush_work(work)` 是 `flush_workqueue()` 的单 work 版本，插入一个针对特定 work 的 barrier，等待该 work 完成后返回。

---

## 8. 中断线程化（threaded IRQ）

### 8.1 IRQF_ONESHOT 标志

线程化中断（threaded IRQ）是将中断 handler 的下半部放入独立内核线程执行的机制。`IRQF_ONESHOT`（`include/linux/interrupt.h:79`，值 0x2000）是线程化中断的关键标志：

> 中断线在 threaded handler 未完成前保持关闭（masked），防止中断重入。

对比普通中断（电平触发场景）：
```
普通中断（无线程化）：
  hardirq → ack → unmask → handler 执行 → 中断可再次到来

线程化中断（IRQF_ONESHOT）：
  hardirq → ack → [中断保持 masked] → 唤醒 irq_thread
      → irq_thread 执行 thread_fn → unmask → 中断可再次到来
```

### 8.2 irq_thread() 内核线程

`irq_thread()` 是所有线程化 IRQ 的入口函数，定义于 `kernel/irq/manage.c:1244`：

```c
static int irq_thread(void *data)
{
    struct irqaction *action = data;
    struct irq_desc *desc = irq_to_desc(action->irq);
    irqreturn_t (*handler_fn)(struct irq_desc *, struct irqaction *);

    irq_thread_set_ready(desc, action);

    /* 设置调度策略：SCHED_FIFO（实时），低于最高优先级 */
    if (action->handler == irq_forced_secondary_handler)
        sched_set_fifo_secondary(current);
    else
        sched_set_fifo(current);

    if (force_irqthreads() && test_bit(IRQTF_FORCED_THREAD, &action->thread_flags))
        handler_fn = irq_forced_thread_fn;
    else
        handler_fn = irq_thread_fn;

    init_task_work(&on_exit_work, irq_thread_dtor);

    while (!irq_wait_for_interrupt(desc, action)) {  /* 等待中断到来 */
        irqreturn_t action_ret;

        action_ret = handler_fn(desc, action);       /* 调用 thread_fn */
        if (action_ret == IRQ_WAKE_THREAD)
            irq_wake_secondary(desc, action);

        wake_threads_waitq(desc);                    /* 通知 sync_irq 等待者 */
    }

    task_work_cancel_func(current, irq_thread_dtor);
    return 0;
}
```

（`kernel/irq/manage.c:1244-1286`）

线程化 IRQ 的注册流程（`kernel/irq/manage.c:1402-1412`）：

```c
static int setup_irq_thread(struct irqaction *new, unsigned int irq, bool secondary)
{
    struct task_struct *t;
    if (!secondary)
        t = kthread_create(irq_thread, new, "irq/%d-%s", irq, new->name);
    else
        t = kthread_create(irq_thread, new, "irq/%d-s-%s", irq, new->name);
    ...
    new->thread = t;
    ...
}
```

线程名格式：`irq/N-name`（主线程）或 `irq/N-s-name`（次级线程），在 `ps` 或 `top` 中可见。

`request_threaded_irq()` vs `request_irq()`：

```c
/* include/linux/interrupt.h:172-177 */
static inline int request_irq(unsigned int irq, irq_handler_t handler,
                               unsigned long flags, const char *name, void *dev)
{
    /* request_irq 内部调用 request_threaded_irq，thread_fn = NULL */
    return request_threaded_irq(irq, handler, NULL,
                                flags | IRQF_COND_ONESHOT, name, dev);
}
```

当 `thread_fn` 非空时，`handler`（hardirq 上下文）做最小化处理（如禁用 IRQ 线），`thread_fn` 在内核线程中完成实际工作。

### 8.3 与 PREEMPT_RT 的关系

PREEMPT_RT（实时内核补丁）对中断处理有根本性改变：

```
┌─────────────────────────────────────────────────────────────────┐
│        标准内核 vs PREEMPT_RT 中断处理对比                       │
│                                                                  │
│  标准内核：                                                       │
│    硬中断 → hardirq context（不可抢占）                           │
│    softirq → 紧接 hardirq 退出后执行（或 ksoftirqd）             │
│    driver ISR → 在 hardirq context 中完成上半部                   │
│                                                                  │
│  PREEMPT_RT：                                                    │
│    硬中断 → 仍在 hardirq context，但极短                         │
│    force_irqthreads() = true → 所有 softirq 交由 ksoftirqd       │
│    所有可线程化的 IRQ → 强制转为 irq_thread（SCHED_FIFO）         │
│    softirq → 在 ksoftirqd 或 task context 中执行                 │
│    spinlock → 替换为 rt_mutex（可睡眠）                           │
│                                                                  │
│  PREEMPT_RT 的 BH 机制差异（kernel/softirq.c:106-127）：         │
│    struct softirq_ctrl { local_lock_t lock; int cnt; }           │
│    per-task softirq_disable_cnt（而非 preempt_count 位域）        │
│    允许 BH 禁用区间内被抢占                                       │
└─────────────────────────────────────────────────────────────────┘
```

`force_irqthreads()` 宏定义（`include/linux/interrupt.h:511-520`）：

```c
#ifdef CONFIG_IRQ_FORCED_THREADING
# ifdef CONFIG_PREEMPT_RT
#  define force_irqthreads()    (true)   /* RT 内核永远强制线程化 */
# else
DECLARE_STATIC_KEY_FALSE(force_irqthreads_key);
#  define force_irqthreads()    (static_branch_unlikely(&force_irqthreads_key))
# endif
#else
#define force_irqthreads()      (false)
#endif
```

PREEMPT_RT 的 `irq_thread` 以 SCHED_FIFO 优先级运行，结合可睡眠锁，实现了可预测的中断响应延迟（通常 < 100μs）。

---

## 9. 中断亲和性与负载均衡

### 9.1 /proc/irq/N/smp_affinity

每个 IRQ 在 `/proc/irq/` 下有一个目录，包含：

```
/proc/irq/N/
├── smp_affinity           ← 十六进制 CPU 位掩码（可读写）
├── smp_affinity_list      ← 人类可读的 CPU 列表格式（如 "0-3,8"）
├── node                   ← NUMA 节点
├── spurious               ← 伪中断统计
└── affinity_hint          ← 软件提示（irq_set_affinity_hint 设置）
```

写入示例：

```bash
# 将 IRQ 24 的亲和性设置为 CPU 0 和 CPU 1（位掩码 0x3）
echo 3 > /proc/irq/24/smp_affinity

# 使用人类可读格式
echo "0-1" > /proc/irq/24/smp_affinity_list
```

内核读取该文件时调用 `irq_set_affinity()`，最终调用 `irq_chip->irq_set_affinity()`，更新硬件路由（如 APIC ICR 或 GIC IROUTER）。

### 9.2 irq_set_affinity_hint()

`irq_set_affinity_hint()` 为 IRQ 设置亲和性"提示"，供用户空间工具（如 irqbalance）参考（`include/linux/interrupt.h:359-362`）：

```c
static inline int irq_set_affinity_hint(unsigned int irq, const struct cpumask *m)
{
    return irq_set_affinity_and_hint(irq, m);  /* 新版 API */
}
```

注意：`irq_set_affinity_hint()` 已被标记为 deprecated，新代码应使用：
- `irq_update_affinity_hint(irq, m)`：只更新 hint，不修改实际 affinity
- `irq_set_affinity_and_hint(irq, m)`：同时更新 hint 并设置 affinity

`irq_desc->affinity_hint` 存放该提示值，可通过 `/proc/irq/N/affinity_hint` 读取。

### 9.3 IRQ 均衡守护进程

**irqbalance** 是用户空间的 IRQ 负载均衡守护进程，其工作原理：

```
irqbalance 工作流程：
┌──────────────────────────────────────────────────────────────────┐
│                                                                   │
│  1. 定期读取 /proc/interrupts 获取每 CPU 中断计数                 │
│                                                                   │
│  2. 检测系统拓扑（/sys/devices/system/cpu/）                      │
│     识别 NUMA 节点、LLC cache 边界、Hyper-Thread 兄弟             │
│                                                                   │
│  3. 计算每个 IRQ 的负载（中断频率 × 处理开销估算）                │
│                                                                   │
│  4. 按拓扑层次分配（package → cache → core → HT）                 │
│     高负载 IRQ → 单独的核心                                        │
│     低负载 IRQ → 可以共享同一包                                    │
│                                                                   │
│  5. 写入 /proc/irq/N/smp_affinity 完成迁移                       │
│                                                                   │
│  6. 尊重 /proc/irq/N/affinity_hint（驱动/用户的提示）             │
│     和 IRQF_NO_BALANCING（完全跳过均衡）                           │
└──────────────────────────────────────────────────────────────────┘
```

**内核侧 IRQ 迁移**（`CONFIG_GENERIC_PENDING_IRQ`）：

当软件请求将 IRQ 迁移到另一个 CPU 时，内核不能立即修改路由（正在处理中的 IRQ 不能切换目标）。通过 `pending_mask`（`irq_desc` 中的 `cpumask_var_t pending_mask`）缓存目标 CPU，待当前中断完成后再在实际中断上下文中完成迁移（`IRQCHIP_MOVE_DEFERRED` 标志）。

**多队列网卡的 IRQ 亲和性最佳实践**：

```bash
# 查看网卡队列 IRQ
cat /proc/interrupts | grep eth0

# 将队列 N 的 IRQ 绑定到对应 CPU N（RSS 配合）
for i in $(seq 0 $((NQUEUES-1))); do
    irq=$(cat /sys/class/net/eth0/queues/rx-$i/rps_cpus)
    echo $((1 << i)) > /proc/irq/${irq}/smp_affinity
done
```

IRQ 重定向机制（`irq_redirect`，`include/linux/irqdesc.h:39-42`）：

```c
struct irq_redirect {
    struct irq_work work;      /* 在目标 CPU 上执行的 irq_work */
    unsigned int    target_cpu; /* 重定向目标 CPU */
};
```

当中断到达的 CPU 不在 affinity mask 中时，通过 `irq_work` 机制将处理重定向到正确的 CPU。

---

## 10. 抢占计数器与上下文语义

### 10.1 preempt_count 字段编码

`preempt_count` 是 per-task 的 32 位整数（在 `task_struct` 中或 per-CPU 变量），通过位域编码表示当前所处的上下文，定义于 `include/linux/preempt.h:27-41`：

```
preempt_count 位布局（32 位）：

  31  30          24  23      20  19    16  15     8  7      0
  ┌───┬────────────┬───────────┬──────────┬──────────┬─────────┐
  │NRS│  (保留)    │  NMI_MASK │HARDIRQ   │SOFTIRQ   │PREEMPT  │
  └───┴────────────┴───────────┴──────────┴──────────┴─────────┘
   │                  4位(20-23)  4位(16-19)  8位(8-15)  8位(0-7)
   └─ PREEMPT_NEED_RESCHED (bit 31)

  PREEMPT_MASK:  0x000000ff  (bits  0- 7)  抢占计数（最多 256 层嵌套）
  SOFTIRQ_MASK:  0x0000ff00  (bits  8-15)  softirq 计数
  HARDIRQ_MASK:  0x000f0000  (bits 16-19)  hardirq 计数
  NMI_MASK:      0x00f00000  (bits 20-23)  NMI 计数
```

（`include/linux/preempt.h:27-53`）

关键常量（`include/linux/preempt.h:50-55`）：

```c
#define PREEMPT_OFFSET  (1UL << PREEMPT_SHIFT)   /* 1 */
#define SOFTIRQ_OFFSET  (1UL << SOFTIRQ_SHIFT)   /* 256 = 0x100 */
#define HARDIRQ_OFFSET  (1UL << HARDIRQ_SHIFT)   /* 65536 = 0x10000 */
#define NMI_OFFSET      (1UL << NMI_SHIFT)       /* 1048576 = 0x100000 */

#define SOFTIRQ_DISABLE_OFFSET (2 * SOFTIRQ_OFFSET)  /* local_bh_disable 用 */
```

`SOFTIRQ_DISABLE_OFFSET = 2 * SOFTIRQ_OFFSET` 的原因（注释于 `kernel/softirq.c:91-105`）：
- `SOFTIRQ_OFFSET`（=1）：进入 softirq 处理时增加
- `SOFTIRQ_DISABLE_OFFSET`（=2）：`local_bh_disable()` 时增加
- 这样通过检查 `softirq_count() == SOFTIRQ_OFFSET` 可区分"正在处理 softirq"和"仅禁用 BH"

### 10.2 in_interrupt() / in_atomic() 语义

```c
/* include/linux/preempt.h */

/* 检查 NMI/硬中断/软中断任意一种 */
#define in_interrupt()       (irq_count())
/* irq_count = NMI_MASK | HARDIRQ_MASK | SOFTIRQ_MASK 非零 */

/* 检查是否在 NMI 中 */
#define in_nmi()             (nmi_count())

/* 检查是否在硬中断中 */
#define in_hardirq()         (hardirq_count())

/* 检查是否在 serving softirq（SOFTIRQ_OFFSET 位置位） */
#define in_serving_softirq() (softirq_count() & SOFTIRQ_OFFSET)

/* 检查是否在任务上下文（非任何中断/softirq） */
#define in_task()            (!(preempt_count() & (NMI_MASK | HARDIRQ_MASK | SOFTIRQ_OFFSET)))

/* 检查 preempt_count 非零（包括抢占禁用） */
#define in_atomic()          (preempt_count() != 0)

/* 已废弃：包含 BH 禁用的情况 */
#define in_softirq()         (softirq_count())
```

`in_atomic()` 的语义陷阱：它在以下情况均返回 true：
1. 进入硬中断（`HARDIRQ_OFFSET` 非零）
2. 进入软中断（`SOFTIRQ_OFFSET` 非零）
3. 调用 `spin_lock()`（非 RT 内核）增加 `PREEMPT_OFFSET`
4. 调用 `preempt_disable()`

因此驱动代码中不应用 `in_atomic()` 判断是否可以睡眠（它在 `spin_lock()` 后也返回 true，但此时能否睡眠取决于具体情境）。正确用法参见内核注释（`include/linux/preempt.h:183-184`）：

```c
/*
 * Are we running in atomic context?  WARNING: this macro cannot
 * always detect atomic context; in particular, it cannot know about
 * held spinlocks in non-preemptible kernels.  Thus it should not be
 * used in the general case to determine whether sleeping is possible.
 * Do not use in_atomic() in driver code.
 */
#define in_atomic()     (preempt_count() != 0)
```

`interrupt_context_level()` 函数（`include/linux/preempt.h:90-100`）返回 0-3 的整数，提供更精细的上下文判断：

```c
static __always_inline unsigned char interrupt_context_level(void)
{
    unsigned long pc = preempt_count();
    unsigned char level = 0;

    level += !!(pc & (NMI_MASK));
    level += !!(pc & (NMI_MASK | HARDIRQ_MASK));
    level += !!(pc & (NMI_MASK | HARDIRQ_MASK | SOFTIRQ_OFFSET));

    return level;
    /* 0 = 进程上下文，1 = softirq，2 = hardirq，3 = NMI */
}
```

### 10.3 PREEMPT_RT 对中断的影响

PREEMPT_RT 对 `preempt_count` 的使用方式有显著改变：

```
┌─────────────────────────────────────────────────────────────────────┐
│              非RT 内核 vs PREEMPT_RT preempt_count 差异              │
│                                                                      │
│  非 RT 内核：                                                         │
│    所有上下文信息编码在 preempt_count 单一 32 位字段中               │
│    spin_lock() → preempt_disable() → preempt_count += PREEMPT_OFFSET │
│    local_bh_disable() → preempt_count += SOFTIRQ_DISABLE_OFFSET     │
│                                                                      │
│  PREEMPT_RT：                                                        │
│    softirq_count() 从 task->softirq_disable_cnt 读取                 │
│    spin_lock() → 变为 rt_mutex_lock()，不增加 preempt_count         │
│    local_bh_disable() → 增加 per-CPU softirq_ctrl.cnt               │
│                         和 task->softirq_disable_cnt                 │
│    BH 禁用区间可以被抢占（因为不加 preempt 位了）                     │
│                                                                      │
│  include/linux/preempt.h:110-116:                                    │
│  #ifdef CONFIG_PREEMPT_RT                                            │
│  # define softirq_count() (current->softirq_disable_cnt & SOFTIRQ_MASK)│
│  # define irq_count()     ((preempt_count() & (NMI_MASK|HARDIRQ_MASK))│
│  #                         | softirq_count())                        │
│  #else                                                               │
│  # define softirq_count() (preempt_count() & SOFTIRQ_MASK)          │
│  #endif                                                              │
└─────────────────────────────────────────────────────────────────────┘
```

RT 内核的 softirq 控制结构（`kernel/softirq.c:120-127`）：

```c
struct softirq_ctrl {
    local_lock_t    lock;  /* per-CPU 锁，取代 preempt_count 中的 softirq 位 */
    int             cnt;   /* BH 禁用计数 */
};

static DEFINE_PER_CPU(struct softirq_ctrl, softirq_ctrl) = {
    .lock = INIT_LOCAL_LOCK(softirq_ctrl.lock),
};
```

RT 内核中，允许任务在 BH 禁用区间内睡眠（获取 rt_mutex 等），而非 RT 内核的 `spin_lock_bh()` 中任务不可睡眠。

---

## 附录：关键调用关系汇总

### 中断注册全流程

```
request_irq(irq, handler, flags, name, dev)
    └─ request_threaded_irq(irq, handler, NULL, flags|IRQF_COND_ONESHOT, name, dev)
        ├─ 分配 irqaction，填充 handler/thread_fn/flags/name/dev_id
        ├─ 若 thread_fn != NULL：setup_irq_thread()
        │   └─ kthread_create(irq_thread, ...)
        ├─ __setup_irq(irq, desc, action)
        │   ├─ 校验共享/触发类型兼容性
        │   ├─ 将 action 插入 desc->action 链表
        │   ├─ irq_startup(desc, ...)
        │   │   └─ irq_chip->irq_startup() 或 irq_chip->irq_enable()
        │   └─ irq_set_affinity()（若有 action->affinity）
        └─ 返回 0 表示成功
```

### softirq 完整执行链

```
网络接收为例：
  网卡中断 → irq handler → napi_schedule()
      └─ __napi_schedule()
          └─ ____napi_schedule()
              └─ list_add_tail(&napi->poll_list, &sd->poll_list)
              └─ raise_softirq_irqoff(NET_RX_SOFTIRQ)
                  └─ or_softirq_pending(1UL << NET_RX_SOFTIRQ)

  硬中断退出 → irq_exit_rcu() → invoke_softirq() → __do_softirq()
      └─ handle_softirqs()
          └─ h[NET_RX_SOFTIRQ].action()
              └─ net_rx_action()
                  └─ napi_poll() → driver's napi_poll callback
                      └─ netif_receive_skb() → 协议栈
```

### workqueue 提交与执行

```
驱动 → schedule_work(&work)
    └─ queue_work(system_wq, &work)
        └─ queue_work_on(WORK_CPU_UNBOUND, system_wq, &work)
            └─ insert_work(pwq, &work, ...)
                └─ wake_up_worker(pool)
                    └─ wake_up_process(idle_worker)

worker_thread(pool)
    └─ process_one_work(worker, work)
        └─ work->func(work)  ← 在进程上下文中执行
```

---

## 参考文献

- `include/linux/irqdesc.h`：`irq_desc` 结构体定义
- `include/linux/irq.h`：`irq_chip`、`irq_data`、IRQ 标志定义
- `include/linux/irqdomain.h`：`irq_domain` 及操作接口
- `include/linux/interrupt.h`：`irqaction`、`tasklet_struct`、`IRQF_*` 标志、softirq 枚举
- `include/linux/preempt.h`：`preempt_count` 位域定义，`in_interrupt()` 等宏
- `kernel/softirq.c`：softirq 核心实现，ksoftirqd 线程，tasklet 机制
- `kernel/workqueue.c`：workqueue、worker_pool、worker 线程实现
- `kernel/irq/manage.c`：`request_threaded_irq()`、`irq_thread()`、`setup_irq_thread()`
- `kernel/irq/handle.c`：`handle_irq_event()`、irqaction 链遍历
- `Documentation/core-api/irq/irq-domain.rst`：irq_domain 设计文档
- `Documentation/core-api/workqueue.rst`：workqueue 设计文档

---

*由 Claude Code 分析生成*

---

## 11. 硬件中断注册详解：request_irq() 与 irqaction

### 11.1 request_irq() 完整流程

`request_irq()` 是驱动程序注册中断处理函数的标准接口，定义于
`include/linux/interrupt.h`，最终调用 `request_threaded_irq()`：

```c
/* include/linux/interrupt.h */
static inline int __must_check
request_irq(unsigned int irq, irq_handler_t handler, unsigned long flags,
            const char *name, void *dev)
{
    return request_threaded_irq(irq, handler, NULL, flags, name, dev);
}
```

**参数说明**：
- `irq`：Linux 逻辑中断号（非硬件中断号）
- `handler`：上半部处理函数（硬中断上下文执行）
- `flags`：中断标志（`IRQF_*` 宏）
- `name`：出现在 `/proc/interrupts` 中的名称
- `dev`：传递给 handler 的 cookie（通常是设备结构体指针）

**`request_threaded_irq()` 实现**（`kernel/irq/manage.c`）：

```c
int request_threaded_irq(unsigned int irq, irq_handler_t handler,
                          irq_handler_t thread_fn, unsigned long irqflags,
                          const char *devname, void *dev_id)
{
    struct irqaction *action;
    struct irq_desc *desc;
    int retval;

    /* 1. 获取 irq_desc */
    desc = irq_to_desc(irq);
    if (!desc) return -EINVAL;

    /* 2. 分配 irqaction */
    action = kzalloc(sizeof(struct irqaction), GFP_KERNEL);
    action->handler    = handler;
    action->thread_fn  = thread_fn;
    action->flags      = irqflags;
    action->name       = devname;
    action->dev_id     = dev_id;

    /* 3. 如有 thread_fn，创建中断线程 */
    if (thread_fn) {
        action->thread = kthread_create(irq_thread, action,
                                        "irq/%d-%s", irq, devname);
    }

    /* 4. 将 action 加入 desc->action 链表（__setup_irq）*/
    retval = __setup_irq(irq, desc, action);

    /* 5. 启用中断（irq_chip->irq_startup 或 irq_enable）*/
    irq_startup(desc, IRQ_RESEND, IRQ_START_COND);

    return retval;
}
```

### 11.2 irqaction 链表

`struct irqaction` 定义于 `include/linux/interrupt.h`：

```c
struct irqaction {
    irq_handler_t       handler;       /* 上半部 ISR 函数指针 */
    unsigned long       flags;         /* IRQF_* 标志 */
    void               *dev_id;        /* 设备标识（共享中断时区分） */
    void __percpu      *percpu_dev_id; /* per-CPU 设备标识 */
    struct irqaction   *next;          /* 下一个 action（共享中断链表）*/
    irq_handler_t       thread_fn;     /* 线程化中断函数 */
    struct task_struct *thread;        /* 线程化中断的 kthread */
    struct irqaction   *secondary;     /* 次级 action（IRQF_COND_ONESHOT）*/
    unsigned int        irq;           /* 中断号 */
    unsigned int        flags_mask;    /* 掩码（共享中断标志检查）*/
    irq_handler_t       thread_mask;   /* 线程掩码 */
    const char         *name;          /* /proc/interrupts 中的名称 */
    struct proc_dir_entry *dir;        /* /proc/irq/N/name 目录项 */
} ____cacheline_internodealigned_in_smp;
```

**共享中断（IRQF_SHARED）**：

```
irq_desc->action 链表（共享 IRQ 示例）：
  [action1: eth0 driver] -> [action2: storage driver] -> NULL

当中断触发时：
  handle_irq_event() 遍历链表，依次调用每个 handler
  handler 返回 IRQ_HANDLED 表示"是我的中断"
  handler 返回 IRQ_NONE 表示"不是我的，跳过"
```

共享中断要求：
1. 所有使用者必须指定 `IRQF_SHARED`
2. 每个 handler 必须能判断中断是否来自自己的设备（通常通过状态寄存器）
3. 中断号相同的 action 链表中，所有触发类型（边沿/电平）必须一致

### 11.3 IRQF_* 标志详解

```c
/* include/linux/interrupt.h */
#define IRQF_TRIGGER_RISING   0x00000001  /* 上升沿触发 */
#define IRQF_TRIGGER_FALLING  0x00000002  /* 下降沿触发 */
#define IRQF_TRIGGER_HIGH     0x00000004  /* 高电平触发 */
#define IRQF_TRIGGER_LOW      0x00000008  /* 低电平触发 */
#define IRQF_SHARED           0x00000080  /* 允许共享此 IRQ */
#define IRQF_PROBE_SHARED     0x00000100  /* 探测时允许共享 */
#define IRQF_TIMER            0x00000200  /* 定时器中断标志 */
#define IRQF_PERCPU           0x00000400  /* per-CPU 中断 */
#define IRQF_NOBALANCING      0x00000800  /* 不进行 IRQ 负载均衡 */
#define IRQF_IRQPOLL          0x00001000  /* 中断轮询（IRQ 共享时使用）*/
#define IRQF_ONESHOT          0x00002000  /* 线程化中断：执行期间保持 masked */
#define IRQF_NO_SUSPEND       0x00004000  /* 系统 suspend 时不禁用 */
#define IRQF_FORCE_RESUME     0x00008000  /* resume 时强制启用（即使 disabled）*/
#define IRQF_NO_THREAD        0x00010000  /* 不允许线程化 */
#define IRQF_EARLY_RESUME     0x00020000  /* 在系统 resume early 阶段恢复 */
#define IRQF_COND_SUSPEND     0x00040000  /* 条件性 suspend */
```

---

## 12. x86 IDT（中断描述符表）深度解析

### 12.1 IDT 数据结构

x86-64 的 IDT 由 256 个 16 字节的描述符组成（`arch/x86/include/asm/desc_defs.h`）：

```c
/* arch/x86/include/asm/desc_defs.h */
struct gate_struct {
    u16 offset_low;    /* 处理函数地址[15:0] */
    u16 segment;       /* 代码段选择子（__KERNEL_CS）*/
    struct idt_bits {
        u16 ist     : 3;  /* IST（中断栈表）索引，0=不切换 */
        u16 zero    : 5;
        u16 type    : 5;  /* 描述符类型 */
        u16 dpl     : 2;  /* 特权级（0=ring0, 3=ring3）*/
        u16 p       : 1;  /* Present 位 */
    } bits;
    u32 offset_middle; /* 处理函数地址[47:16] */
    u32 offset_high;   /* 处理函数地址[63:32] */
    u32 reserved;
} __attribute__((packed));
```

IDT 描述符类型（`type` 字段）：
- `0xE`（14）= 64-bit Interrupt Gate：自动清除 EFLAGS.IF（禁止硬件中断嵌套）
- `0xF`（15）= 64-bit Trap Gate：不清除 IF（允许嵌套，用于异常）

### 12.2 IST（中断栈表）

x86-64 TSS（Task State Segment）包含 IST，允许中断处理程序切换到专用栈，
防止内核栈溢出导致的 double fault：

```
IST 索引分配（arch/x86/include/asm/irq_vectors.h）：
  IST_INDEX_DF    = 1  /* #DF Double Fault：专用栈 */
  IST_INDEX_NMI   = 2  /* NMI：专用栈（防止重入） */
  IST_INDEX_DB    = 3  /* #DB Debug：专用栈 */
  IST_INDEX_MCE   = 4  /* #MC Machine Check：专用栈 */
  IST_INDEX_VC    = 5  /* #VC VMM Communication（AMD SEV）*/
  IST_INDEX_CP    = 6  /* #CP Control Protection（Intel CET）*/
```

普通硬件中断（向量 32-255）使用 IST=0，即不切换栈，沿用当前内核栈。
这要求内核栈（通常 8 或 16KB）足够深，`CONFIG_THREAD_INFO_IN_TASK` 确保栈顶
保存了 `thread_info`，溢出时 `__stack_chk_guard` 校验可检测。

### 12.3 IDT 初始化

```c
/* arch/x86/kernel/idt.c */
void __init idt_setup_traps(void)
{
    /* 设置 CPU 异常（向量 0-31）*/
    idt_setup_from_table(idt_table, def_idts, ARRAY_SIZE(def_idts), true);
}

void __init idt_setup_apic_and_irq_gates(void)
{
    /* 为向量 32-255 安装通用中断入口 */
    for (i = FIRST_EXTERNAL_VECTOR; i < FIRST_SYSTEM_VECTOR; i++) {
        entry = irq_entries_start + IDT_ALIGN * (i - FIRST_EXTERNAL_VECTOR);
        set_intr_gate(i, entry);
    }
}
```

所有外部中断入口汇聚到 `common_interrupt()`：

```asm
/* arch/x86/entry/entry_64.S */
DECLARE_IDTENTRY_IRQ common_interrupt:
    /* 1. 保存全部寄存器（push rbp, rbx, r12..r15 等）*/
    /* 2. 保存 pt_regs 到栈上 */
    /* 3. call common_interrupt_return */
    /*    -> irq_enter_rcu() */
    /*    -> handle_irq() */
    /*    -> irq_exit_rcu() */
    /* 4. 恢复寄存器，iretq */
```

### 12.4 CPU 异常向量（0-31）说明

```
向量   异常名            助记符   错误码   触发场景
-----  ----------------  ------   ------   ----------------------------------
0      除零异常           #DE      否       DIV/IDIV 除以零
1      调试异常           #DB      否       单步/断点（DR0-DR3 调试寄存器）
2      不可屏蔽中断       NMI      否       硬件 NMI 引脚（内存错误等）
3      断点              #BP      否       INT3 指令（调试器使用）
4      溢出              #OF      否       INTO 指令（已少用）
5      越界              #BR      否       BOUND 指令
6      无效操作码         #UD      否       未定义指令（也用于 BUG() 宏）
7      协处理器不可用     #NM      否       FPU 懒惰切换
8      双重故障           #DF      是(0)    异常处理期间再次异常
9      协处理器段越界      -        否       已过时（486以前）
10     无效TSS           #TS      是       任务切换到无效 TSS
11     段不存在           #NP      是       访问 not-present 段
12     堆栈段故障         #SS      是       堆栈操作越界
13     通用保护故障       #GP      是       最常见：访问权限不足等
14     页故障             #PF      是       虚拟地址无法翻译
15     保留
16     x87浮点异常        #MF      否       FPU 运算错误
17     对齐检查           #AC      是(0)    非对齐内存访问（CR0.AM=1时）
18     机器检查           #MC      否       硬件错误（ECC、总线错误等）
19     SIMD浮点异常       #XF/#XM  否       SSE/AVX 运算错误
20     虚拟化异常         #VE      否       EPT 违例（Intel VMX）
21     控制保护异常       #CP      是       Intel CET（控制流完整性）
30     安全异常           #SX      是       AMD SEV-ES
```

---

## 13. ARM64 GIC（Generic Interrupt Controller）

### 13.1 GIC 架构概述

GIC（Generic Interrupt Controller）是 ARM 架构标准的中断控制器，
当前主流版本为 GICv3/GICv4（ARM Cortex-A 系列），支持：

- 最多 1020 个 SPI（Shared Peripheral Interrupts，共享外设中断）
- 每 CPU 的 PPI（Private Peripheral Interrupts，如本地定时器）
- 每 CPU 的 SGI（Software Generated Interrupts，软件生成，用于 IPI）
- LPI（Locality-specific Peripheral Interrupts，用于 PCIe MSI）

```
GICv3 架构图：

CPU 集群
+--------+  +--------+  +--------+
| Core 0 |  | Core 1 |  | Core N |
| CPU IF |  | CPU IF |  | CPU IF |  <- 每 CPU 的接口（寄存器 ICC_*）
+--------+  +--------+  +--------+
     \           |           /
      +-----------+-----------+
                  |
           +------+------+
           |  Redistributor  |  <- 每 CPU 一个（管理 PPI/SGI/LPI）
           +------+------+
                  |
           +------+------+
           |  Distributor  |    <- 全局（管理 SPI 分发策略）
           +------+------+
                  |
        外设中断信号（SPI 0..1019）
```

### 13.2 GIC 内核驱动

Linux GICv3 驱动位于 `drivers/irqchip/irq-gic-v3.c`，
注册两个 irq_domain：

1. **gic_irq_domain**：处理 SPI/PPI/SGI（通过 MMIO 寄存器控制）
2. **its_domain**：处理 LPI（通过 ITS 表格控制，配合 MSI 使用）

```c
/* drivers/irqchip/irq-gic-v3.c */
static const struct irq_domain_ops gic_irq_domain_ops = {
    .translate  = gic_irq_domain_translate,  /* DT intspec -> hwirq + type */
    .alloc      = gic_irq_domain_alloc,      /* 分配 irq_data，设置 irq_chip */
    .free       = gic_irq_domain_free,
    .select     = gic_irq_domain_select,     /* 选择 domain */
};
```

`gic_irq_domain_translate()` 将 DTS 中的中断描述
（`<SPI_N IRQ_TYPE_LEVEL_HIGH>`）翻译为 hwirq 和触发类型：

```c
/* DTS 中断规格：<GIC_SPI 30 IRQ_TYPE_LEVEL_HIGH>
   cells[0] = GIC_SPI(0) / GIC_PPI(1) / GIC_ESPI(2)
   cells[1] = 中断号（SPI 0 对应硬件 IRQ 32）
   cells[2] = 触发类型
*/
hwirq = intspec[1] + (intspec[0] == GIC_SPI ? 32 : 16);
```

### 13.3 GICv3 寄存器访问

GICv3 使用 System Register 接口（而非纯 MMIO）进行每 CPU 的操作：

```
ICC_IAR1_EL1   中断确认寄存器（读取后 EOI 之前设备无法再发送中断）
ICC_EOIR1_EL1  中断结束寄存器（通知 GIC 中断处理完成）
ICC_PMR_EL1    优先级掩码寄存器（只有高于此优先级的中断才能打断 CPU）
ICC_BPR1_EL1   二进制优先级点（优先级分组，抢占策略）
ICC_SRE_EL1    系统寄存器使能（必须先使能才能使用上述寄存器）
```

中断处理流程（ARM64）：

```
硬件触发 -> CPU IRQ 引脚
    |
    v  arch/arm64/kernel/entry.S: el1_irq / el0_irq
handle_arch_irq()                 <- 由 GIC 驱动设置
    |
    v  gic_handle_irq() [drivers/irqchip/irq-gic-v3.c]
    |   irqnr = gic_read_iar()   <- 读 ICC_IAR1_EL1，获得中断号
    |   if irqnr < 1020:
    |     generic_handle_domain_irq(gic_data.domain, irqnr)
    |   elif irqnr == LPI:
    |     generic_handle_domain_irq(gic_data.lpi_domain, irqnr)
    |
    v  通用 irq_desc 处理...
    |
    v  gic_write_eoir(irqnr)     <- 写 ICC_EOIR1_EL1，EOI
```

### 13.4 GIC 与 IPI（处理器间中断）

ARM64 通过 GIC SGI（Software Generated Interrupt，向量 0-15）实现 IPI：

```c
/* arch/arm64/kernel/smp.c */
static void smp_cross_call(const struct cpumask *target, unsigned int ipinr)
{
    /* 通过 GIC SGI 发送 IPI */
    __ipi_send_mask(ipi_desc[ipinr], target);
}
```

IPI 向量分配（`arch/arm64/kernel/smp.c`）：

```
IPI_RESCHEDULE       = 0  /* 触发 SCHED_SOFTIRQ，让目标 CPU 重新调度 */
IPI_CALL_FUNC        = 1  /* smp_call_function 远程执行函数 */
IPI_CPU_STOP         = 2  /* CPU hotplug 停止 */
IPI_CPU_CRASH_STOP   = 3  /* 崩溃时停止所有 CPU */
IPI_TIMER            = 4  /* 广播定时器（nohz_full 模式）*/
IPI_IRQ_WORK         = 5  /* irq_work 硬中断上下文任务队列 */
IPI_CPU_BACKTRACE    = 6  /* 请求打印 CPU 回溯 */
IPI_KGDB_ROUNDUP     = 7  /* KGDB 集合 */
```

---

## 14. 中断亲和性详解

### 14.1 /proc/irq/N/smp_affinity

每个 IRQ 在 `/proc/irq/N/` 下有多个控制文件：

```
/proc/irq/<N>/
├── smp_affinity          # 允许的 CPU 位图（十六进制，大端序）
├── smp_affinity_list     # 同上，但用 CPU 列表格式（更易读）
├── effective_affinity    # 实际生效的 CPU 位图（可能因 isolated CPU 而收窄）
├── effective_affinity_list
├── spurious              # 虚假中断统计
├── node                  # NUMA 节点
└── affinity_hint         # 驱动建议的亲和性（只读建议，内核可忽略）
```

读写示例：

```bash
# 查看 IRQ 24 的亲和性（十六进制位图）
cat /proc/irq/24/smp_affinity
# 输出：00000003  <- bit 0 和 bit 1，即 CPU 0 和 CPU 1

# 将 IRQ 24 绑定到 CPU 4 和 CPU 5
echo "00000030" > /proc/irq/24/smp_affinity   # bit 4 和 bit 5

# 使用 cpulist 格式（更直观）
echo "4-5" > /proc/irq/24/smp_affinity_list

# 或使用 irqbalance 工具自动均衡
irqbalance --oneshot
```

### 14.2 内核亲和性设置路径

```c
/* kernel/irq/manage.c */
int irq_set_affinity_locked(struct irq_data *data, const struct cpumask *cpumask,
                             bool force)
{
    struct irq_chip *chip = irq_data_get_irq_chip(data);

    /* 1. 调用 irq_chip->irq_set_affinity() 配置硬件 */
    if (chip->irq_set_affinity) {
        ret = chip->irq_set_affinity(data, cpumask, force);
    }

    /* 2. 若中断正在某 CPU 上处理，需迁移（MOVE_PCNTXT）*/
    if (irqd_is_started(data)) {
        /* 延迟迁移，在中断退出时执行 */
        irq_set_pending_move(data, cpumask);
    }

    return ret;
}
```

### 14.3 IRQ 负载均衡

`irqbalance` 用户空间守护进程通过 `/proc/irq/*/smp_affinity` 
自动平衡中断负载。内核也有轻量级的内置均衡。

对于 NUMA 系统，中断应尽量绑定到与设备 DMA 内存同节点的 CPU，
以减少跨 NUMA 节点的内存访问：

```bash
# 查找设备对应的 NUMA 节点
cat /sys/bus/pci/devices/0000:01:00.0/numa_node

# 获取该节点的 CPU 列表
cat /sys/devices/system/node/node0/cpulist

# 将网卡中断绑定到同节点 CPU
for irq in $(grep eth0 /proc/interrupts | awk '{print $1}' | tr -d ':'); do
    echo "node0_cpumask" > /proc/irq/$irq/smp_affinity
done
```

### 14.4 isolcpus 与 nohz_full 对中断的影响

```bash
# 内核参数：隔离 CPU 4-7（不接受普通中断和调度）
isolcpus=4-7 nohz_full=4-7 rcu_nocbs=4-7

# 效果：
# - IRQ 亲和性无法包含 4-7（即使手动设置，内核会拒绝）
# - effective_affinity 会自动排除隔离 CPU
# - 用于 DPDK、RT 等低延迟场景：将专用核心完全交给用户程序
```

---

## 15. softirq 向量全面解析

### 15.1 10 种 softirq 向量

```c
/* include/linux/interrupt.h */
enum {
    HI_SOFTIRQ=0,        /* 高优先级 tasklet */
    TIMER_SOFTIRQ,       /* 定时器回调（hrtimer 到期处理）*/
    NET_TX_SOFTIRQ,      /* 网络发送（net/core/dev.c: net_tx_action）*/
    NET_RX_SOFTIRQ,      /* 网络接收（NAPI poll：net_rx_action）*/
    BLOCK_SOFTIRQ,       /* 块设备 I/O 完成（blk_done_softirq）*/
    IRQ_POLL_SOFTIRQ,    /* 块设备 IRQ poll（blk_iopoll_softirq）*/
    TASKLET_SOFTIRQ,     /* 普通优先级 tasklet */
    SCHED_SOFTIRQ,       /* 调度器负载均衡（run_rebalance_domains）*/
    HRTIMER_SOFTIRQ,     /* 高分辨率定时器（已基本废弃，合并到TIMER_SOFTIRQ）*/
    RCU_SOFTIRQ,         /* RCU 宽限期回调（rcu_core_si）*/
    NR_SOFTIRQS          /* softirq 总数 = 10 */
};
```

### 15.2 NET_RX_SOFTIRQ 深度：NAPI

`NET_RX_SOFTIRQ` 是 Linux 网络性能的核心机制，通过 NAPI（New API）实现批量收包：

```
硬件中断（网卡接收到数据包）：
    |
    v  驱动 ISR（上半部）：
    |   1. 禁用该网卡的中断（napi_schedule_irqoff）
    |   2. 将 napi_struct 加入 per-CPU 的 softnet_data->poll_list
    |   3. raise_softirq_irqoff(NET_RX_SOFTIRQ)
    |
    v  NET_RX_SOFTIRQ handler: net_rx_action() [net/core/dev.c]
    |
    |   while (budget > 0 && time_before(jiffies, time_limit)):
    |     n = list_first_entry(list, struct napi_struct, poll_list)
    |     work = n->poll(n, budget)     <- 驱动的 napi_poll 回调
    |       -> 从 RX ring buffer 取出 sk_buff
    |       -> netif_receive_skb() / napi_gro_receive()
    |       -> 协议栈处理
    |     budget -= work
    |     if work < budget:
    |       napi_complete(n)            <- 重新启用该网卡中断
    |
    v  协议栈（IP/TCP/UDP 处理）
```

**Budget 机制**：`net_rx_action()` 有时间和包数的双重限制（默认 budget=300），
防止一个网卡的数据包"饿死"其他 softirq。

### 15.3 TIMER_SOFTIRQ 与 hrtimer

```c
/* kernel/time/timer.c */
static __latent_entropy void run_timer_softirq(struct softirq_action *h)
{
    struct timer_base *base = this_cpu_ptr(&timer_bases[BASE_STD]);

    /* 处理当前 tick 到期的定时器 */
    if (time_after_eq(jiffies, base->next_expiry))
        __run_timers(base);
}
```

hrtimer（高分辨率定时器）的到期处理在硬中断上下文中直接执行（若精度允许），
或通过 `HRTIMER_SOFTIRQ` 延迟到 softirq。

### 15.4 RCU_SOFTIRQ：RCU 宽限期回调

RCU softirq（`rcu_core_si()`）在每个 CPU 上处理该 CPU 积累的 RCU 回调函数
（`call_rcu()` 注册的回调）。当系统所有 CPU 都经过了一个宽限期（Grace Period）后，
回调函数可以安全执行（因为此时不再有 RCU 读者持有对应数据的引用）。

```
宽限期完成后：
  rcu_do_batch()
    -> for each callback in rcu_data.cblist:
         callback->func(callback)  <- 执行回调（通常是 kfree_rcu）
```

### 15.5 SCHED_SOFTIRQ：负载均衡

```c
/* kernel/sched/fair.c */
static void run_rebalance_domains(struct softirq_action *h)
{
    struct rq *this_rq = this_rq();
    enum cpu_idle_type idle = this_rq->idle_balance ?
        CPU_IDLE : CPU_NOT_IDLE;

    /* 在调度域层次结构中执行负载均衡 */
    rebalance_domains(this_rq, idle);

    /* 如需要，从其他调度域 pull 任务 */
    nohz_idle_balance(this_rq, idle);
}
```

`SCHED_SOFTIRQ` 由 `trigger_load_balance()` 在每个 tick 期间触发，
确保任务在多核之间均匀分布。

---

## 16. workqueue 架构补充

### 16.1 unbound workqueue 与 NUMA 感知

unbounded workqueue（`alloc_workqueue(name, WQ_UNBOUND, max_active)`）的工作项
不绑定到特定 CPU，调度器可以自由迁移 worker 线程。

NUMA 感知调度（`WQ_SYSFS` + NUMA 节点亲和）：

```
unbound worker_pool 组织：
  全局有 N_CPUS * 2 个 unbound worker_pool（普通优先级 + 高优先级）
  外加每 NUMA 节点一对（用于 WQ_NUMA 的 workqueue）

  queue_work() -> 根据 WORK_STRUCT_PENDING_BIT 和 CPU 亲和性
               -> 选择目标 pool
               -> 若 WQ_NUMA，选择当前 CPU 所在 NUMA 节点的 pool
```

### 16.2 ordered workqueue

```c
/* 创建有序 workqueue（串行执行，FIFO 顺序）*/
struct workqueue_struct *wq = alloc_ordered_workqueue("my_ordered_wq", 0);
```

有序 workqueue 本质上是 `max_active=1` 的 workqueue，同一时刻只有一个工作项执行，
保证 FIFO 有序性。常用于需要排队操作的驱动（如 I2C 总线驱动）。

### 16.3 delayed_work

```c
/* 延迟工作项：在指定时间后执行 */
struct delayed_work {
    struct work_struct work;
    struct timer_list timer;  /* 内嵌定时器 */
    struct workqueue_struct *wq;
    int cpu;
};

/* 调度延迟工作（3 秒后执行）*/
schedule_delayed_work(&dwork, msecs_to_jiffies(3000));

/* 也可指定 workqueue */
queue_delayed_work(my_wq, &dwork, msecs_to_jiffies(3000));
```

`delayed_work` 内部通过 hrtimer 在指定时间后调用 `queue_work()`，
因此实际执行时间受 workqueue 队列长度影响（有额外延迟）。

### 16.4 workqueue 调试

```bash
# 查看 workqueue 状态
cat /proc/sys/kernel/workqueue/debug_force_rr_cpu  # RR CPU 分配（调试用）

# 通过 debugfs 查看 workqueue 列表
ls /sys/kernel/debug/workqueue/
cat /sys/kernel/debug/workqueue/system/pool_stats

# 统计 workqueue 使用情况
# （需要 CONFIG_WQ_WATCHDOG）
cat /sys/kernel/debug/workqueue/watchdog
```

当 workqueue 超时（默认 30 秒无进展）时，`wq_watchdog_timer_fn()` 打印
堆栈信息，帮助定位工作项卡死问题。

---

## 17. 线程化中断（threaded IRQ）详解

### 17.1 request_threaded_irq() 使用场景

线程化中断将中断的下半部提升为内核线程执行，适用于：
- 中断处理函数需要睡眠（如 I2C/SPI 通信、等待互斥锁）
- 希望给中断处理赋予 RT 实时优先级
- 避免 softirq 在所有 CPU 上禁止抢占

```c
/* 典型线程化中断使用方式（如触摸屏驱动）*/
ret = request_threaded_irq(irq,
    /* 上半部：仅做最少工作（读状态寄存器，判断是否来自本设备）*/
    ts_irq_handler,
    /* 下半部（线程）：完整处理（读取坐标，上报 input events）*/
    ts_irq_thread,
    IRQF_TRIGGER_FALLING | IRQF_ONESHOT,
    "my_ts", ts);
```

`IRQF_ONESHOT` 是线程化中断的必要标志：它在中断线程执行期间保持
IRQ masked，防止中断在处理完毕前重新触发（避免中断线程与硬中断的竞争）。

### 17.2 irq_thread() 内核线程

线程化中断的内核线程函数（`kernel/irq/manage.c`）：

```c
static int irq_thread(void *data)
{
    struct irqaction *action = data;

    /* 设置 SCHED_FIFO 实时优先级（若驱动申请）*/
    set_current_state(TASK_INTERRUPTIBLE);

    while (!irq_thread_check_affinity(desc, action)) {
        /* 等待硬中断触发 */
        wait_event_interruptible(..., test_thread_flag(TIF_IRQ_DEFERRED));

        /* 执行线程处理函数 */
        action->thread_fn(action->irq, action->dev_id);

        /* 重新启用 IRQ（IRQF_ONESHOT 模式）*/
        irq_finalize_oneshot(desc, action);
    }
    return 0;
}
```

### 17.3 PREEMPT_RT 与线程化中断

在 `CONFIG_PREEMPT_RT`（实时内核）中，**所有**中断（除极少数 nmi/timer 外）
都被强制线程化，以消除不可抢占的硬中断上下文，提升实时响应性。

这是 RT 补丁的核心特性之一，使得 Linux 内核可以满足硬实时要求（如工业控制）。

```
RT 内核中断处理流程：
  硬件中断 -> 最小化 ISR（仅读 ACK 寄存器）
           -> 唤醒 irq_thread（SCHED_FIFO, 优先级 50 默认）
           -> irq_thread 在实时调度下执行完整处理
```

---

## 18. 中断调试参考

### 18.1 /proc/interrupts 解读

```bash
cat /proc/interrupts
#            CPU0       CPU1       CPU2       CPU3
#   0:        138          0          0          0   IO-APIC   2-edge    timer
#   8:          1          0          0          0   IO-APIC   8-edge    rtc0
#  16:          0          0          0          0   IO-APIC  16-fasteoi uhci_hcd
#  24:     132840      45290      67123      89234   PCI-MSI 524288-edge xhci_hcd
# NMI:          5          4          3          2   Non-maskable interrupts
# LOC:     234567     234567     234567     234567   Local timer interrupts
# SPU:          0          0          0          0   Spurious interrupts
# PMI:          0          0          0          0   Performance monitoring interrupts
# IWI:          0          0          0          0   IRQ work interrupts
# RTR:          0          0          0          0   APIC ICR read retries
# RES:       1234       1234       1234       1234   Rescheduling interrupts (IPI)
# CAL:        567        567        567        567   Function call interrupts (IPI)
# TLB:       8901       8901       8901       8901   TLB shootdowns
```

各列含义：
- 第 1 列：Linux IRQ 号
- 中间列：每 CPU 的中断触发次数
- 倒数第 2 列：中断控制器类型和触发方式
- 最后列：IRQ 名称（`irqaction->name`）

### 18.2 ftrace 中断相关追踪点

```bash
# 追踪所有中断的进入/退出
cd /sys/kernel/tracing
echo 1 > events/irq/irq_handler_entry/enable
echo 1 > events/irq/irq_handler_exit/enable
echo 1 > tracing_on

# 追踪 softirq 执行
echo 1 > events/irq/softirq_entry/enable
echo 1 > events/irq/softirq_exit/enable
echo 1 > events/irq/softirq_raise/enable

# 查看结果
cat trace
# 输出格式：
# task-pid  [CPU] flags  timestamp  function
# kworker/0:0-123 [000] d.h.  1234.5678: irq_handler_entry: irq=24 name=xhci_hcd
# kworker/0:0-123 [000] d.h.  1234.5680: irq_handler_exit: irq=24 ret=handled
```

### 18.3 perf 统计中断

```bash
# 统计每秒中断次数（按中断号分组）
perf stat -e irq:irq_handler_entry sleep 1

# 详细采样（记录调用栈）
perf record -e irq:irq_handler_entry -g -- sleep 5
perf report --stdio

# 中断延迟统计（最大延迟、平均延迟）
# 使用 trace-cmd + kernelshark 可视化
trace-cmd record -e irq:irq_handler_entry -e irq:irq_handler_exit
trace-cmd report | awk '/irq_handler/ {print $0}'
```

---

*由 Claude Code 分析生成*

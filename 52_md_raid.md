# Linux 内核 MD（Multiple Devices）软件 RAID 子系统深度分析

## 目录

1. [概述与历史](#1-概述与历史)
2. [整体架构](#2-整体架构)
3. [核心数据结构](#3-核心数据结构)
   - 3.1 [mddev：RAID 阵列描述符](#31-mddev-raid-阵列描述符)
   - 3.2 [md_rdev：成员磁盘描述符](#32-md_rdev-成员磁盘描述符)
   - 3.3 [md_personality：RAID 级别接口](#33-md_personality-raid-级别接口)
4. [磁盘格式：超级块](#4-磁盘格式超级块)
   - 4.1 [v0.90 超级块（mdp_super_t）](#41-v090-超级块mdp_super_t)
   - 4.2 [v1.x 超级块（mdp_superblock_1）](#42-v1x-超级块mdp_superblock_1)
5. [RAID 级别实现详解](#5-raid-级别实现详解)
   - 5.1 [RAID0：条带化](#51-raid0条带化)
   - 5.2 [RAID1：镜像](#52-raid1镜像)
   - 5.3 [RAID5/6：奇偶校验](#53-raid56奇偶校验)
   - 5.4 [RAID10：镜像加条带](#54-raid10镜像加条带)
6. [RAID5/6 条带缓存与异步操作](#6-raid56-条带缓存与异步操作)
   - 6.1 [stripe_head：条带描述符](#61-stripe_head条带描述符)
   - 6.2 [r5conf：RAID5 配置](#62-r5conf-raid5-配置)
   - 6.3 [异步 XOR/Gen-Syndrome（async_tx）](#63-异步-xorgen-syndrometasync_tx)
   - 6.4 [条带状态机](#64-条带状态机)
7. [重建机制：Resync/Recovery](#7-重建机制-resyncrecovery)
   - 7.1 [后台同步线程](#71-后台同步线程)
   - 7.2 [sync_request 接口](#72-sync_request-接口)
   - 7.3 [速度限制](#73-速度限制)
8. [位图（Bitmap）：脏块追踪](#8-位图bitmap脏块追踪)
   - 8.1 [内存位图结构](#81-内存位图结构)
   - 8.2 [位图计数器语义](#82-位图计数器语义)
   - 8.3 [持久化位图](#83-持久化位图)
9. [写意图日志与写洞问题](#9-写意图日志与写洞问题)
   - 9.1 [RAID5 写洞问题](#91-raid5-写洞问题)
   - 9.2 [Journal 设备方案](#92-journal-设备方案)
   - 9.3 [PPL（Partial Parity Log）方案](#93-pplpartial-parity-log方案)
10. [mdadm 与内核交互：ioctl 接口](#10-mdadm-与内核交互ioctl-接口)
11. [/proc/mdstat 状态输出](#11-procmdstat-状态输出)
12. [sysfs 接口](#12-sysfs-接口)
13. [关键流程追踪](#13-关键流程追踪)
14. [性能考量与调优](#14-性能考量与调优)
15. [总结](#15-总结)
16. [深度扩展：MD 框架内部机制](#16-深度扩展md-框架内部机制)
    - 16.1 [mddev 生命周期管理](#161-mddev-生命周期管理)
    - 16.2 [I/O 挂起与恢复机制](#162-io-挂起与恢复机制)
    - 16.3 [工作队列架构](#163-工作队列架构)
    - 16.4 [超级块事件计数器与一致性](#164-超级块事件计数器与一致性)
17. [RAID 级别深度对比](#17-raid-级别深度对比)
    - 17.1 [RAID0 zone 划分算法](#171-raid0-zone-划分算法)
    - 17.2 [RAID1 读均衡与 WriteMostly 详解](#172-raid1-读均衡与-writemostly-详解)
    - 17.3 [RAID5 RMW vs RCW 决策算法](#173-raid5-rmw-vs-rcw-决策算法)
    - 17.4 [RAID6 双奇偶校验：GF(2^8) 有限域](#174-raid6-双奇偶校验gf28-有限域)
    - 17.5 [RAID10 near/far/offset 布局深入](#175-raid10-nearfaroffset-布局深入)
18. [RAID5 条带缓存深度分析](#18-raid5-条带缓存深度分析)
    - 18.1 [stripe_head_state：每次 handle 的瞬态](#181-stripe_head_state每次-handle-的瞬态)
    - 18.2 [条带引用计数协议](#182-条带引用计数协议)
    - 18.3 [条带批处理（Batch）机制](#183-条带批处理batch机制)
    - 18.4 [preread 优化与 plugging 机制](#184-preread-优化与-plugging-机制)
    - 18.5 [NUMA 感知工作线程调度](#185-numa-感知工作线程调度)
19. [RAID5 Reshape（变形）深度分析](#19-raid5-reshape变形深度分析)
    - 19.1 [reshape 进度追踪](#191-reshape-进度追踪)
    - 19.2 [reshape 区域与 I/O 路由](#192-reshape-区域与-io-路由)
    - 19.3 [RAID5 到 RAID6 的在线升级](#193-raid5-到-raid6-的在线升级)
20. [Journal 日志设备深度分析](#20-journal-日志设备深度分析)
    - 20.1 [r5l_log 结构与循环日志](#201-r5l_log-结构与循环日志)
    - 20.2 [r5l_io_unit 状态机](#202-r5l_io_unit-状态机)
    - 20.3 [Write-Back 模式下的 big_stripe_tree](#203-write-back-模式下的-big_stripe_tree)
    - 20.4 [日志恢复流程](#204-日志恢复流程)
21. [PPL 深度分析](#21-ppl-深度分析)
    - 21.1 [ppl_conf 与 ppl_log 结构](#211-ppl_conf-与-ppl_log-结构)
    - 21.2 [PPL 头部格式](#212-ppl-头部格式)
    - 21.3 [PPL io_unit 聚合](#213-ppl-io_unit-聚合)
22. [故障处理与热替换](#22-故障处理与热替换)
    - 22.1 [坏块记录（Bad Blocks）](#221-坏块记录bad-blocks)
    - 22.2 [ReadError 与写回修复](#222-readerror-与写回修复)
    - 22.3 [WantReplacement 与热替换流程](#223-wantreplacement-与热替换流程)
    - 22.4 [FailFast 模式](#224-failfast-模式)
23. [MD 超级块版本详细对比](#23-md-超级块版本详细对比)
    - 23.1 [v0.90 与 v1.x 的本质区别](#231-v090-与-v1x-的本质区别)
    - 23.2 [v1.0 / v1.1 / v1.2 布局差异](#232-v10--v11--v12-布局差异)
    - 23.3 [feature_map 特性位详解](#233-feature_map-特性位详解)
24. [RAID10 near/offset/far 读性能深度分析](#24-raid10-nearoffsetfar-读性能深度分析)
    - 24.1 [near 模式的顺序读优化](#241-near-模式的顺序读优化)
    - 24.2 [far 模式的 stripe 读并行性](#242-far-模式的-stripe-读并行性)
    - 24.3 [offset 模式的特殊优势](#243-offset-模式的特殊优势)
25. [内核模块注册与设备初始化](#25-内核模块注册与设备初始化)
    - 25.1 [md_submodule xarray 注册表](#251-md_submodule-xarray-注册表)
    - 25.2 [mddev 的 kobject 与 sysfs 绑定](#252-mddev-的-kobject-与-sysfs-绑定)
    - 25.3 [块设备 gendisk 注册](#253-块设备-gendisk-注册)
26. [集群 MD（Cluster MD）](#26-集群-mdcluster-md)
27. [关键数据结构关系图](#27-关键数据结构关系图)
28. [内核调试与追踪](#28-内核调试与追踪)

---

## 1. 概述与历史

Linux MD（Multiple Devices）子系统是内核内建的软件 RAID 实现，最早由 Marc Zyngier 编写，后经 Ingo Molnar、Neil Brown 等人大幅重写与扩展。它允许将多块物理磁盘组合成逻辑卷，提供冗余、性能或二者兼顾的存储阵列。

MD 子系统支持以下 RAID 级别（来自 `drivers/md/md.h` 第 36-48 行的 `enum md_submodule_id`）：

```
ID_LINEAR  = LEVEL_LINEAR  // 线性合并（无冗余）
ID_RAID0   = 0             // 条带化
ID_RAID1   = 1             // 镜像
ID_RAID4   = 4             // 固定奇偶校验盘
ID_RAID5   = 5             // 分布式奇偶校验（单冗余）
ID_RAID6   = 6             // 双分布式奇偶校验（双冗余）
ID_RAID10  = 10            // 镜像+条带组合
```

核心源码文件分布：

| 文件 | 内容 |
|------|------|
| `drivers/md/md.c` | MD 框架核心，约 10000+ 行 |
| `drivers/md/md.h` | 核心数据结构定义 |
| `drivers/md/md-bitmap.c` | 位图实现 |
| `drivers/md/raid0.c` | RAID0 实现 |
| `drivers/md/raid1.c` | RAID1 实现 |
| `drivers/md/raid5.c` | RAID4/5/6 实现，约 7000+ 行 |
| `drivers/md/raid5.h` | RAID5 数据结构 |
| `drivers/md/raid10.c` | RAID10 实现 |
| `drivers/md/raid5-cache.c` | RAID5 日志缓存（R5C） |
| `drivers/md/raid5-ppl.c` | 部分奇偶日志（PPL） |
| `include/uapi/linux/raid/md_p.h` | 磁盘布局格式（用户空间可见） |
| `include/uapi/linux/raid/md_u.h` | 用户态 ioctl 接口定义 |

---

## 2. 整体架构

```
用户态工具（mdadm）
        |
        | ioctl (md_u.h: GET_ARRAY_INFO, SET_ARRAY_INFO, ADD_NEW_DISK ...)
        |
        v
+---------------------------+
|   MD 核心层 (md.c)        |
|  md_ioctl() 入口          |
|  md_handle_request()      |   <--- 上层块设备 I/O 入口
|  md_do_sync()             |   <--- 后台重建线程
|  md_new_event()           |   <--- 事件通知 /proc/mdstat poll
+---------------------------+
        |
        | md_personality->make_request()
        | md_personality->sync_request()
        |
   +----+------+--------+----------+
   |    |      |        |          |
   v    v      v        v          v
RAID0 RAID1  RAID5/6  RAID10  LINEAR
        |      |
        |      +----> stripe_head (条带缓存)
        |      |      async_xor / async_gen_syndrome
        |      |      (drivers/dma/... 硬件加速或软件回退)
        |
        +----> r1bio / r1conf
               (镜像读写分发，写后写)

+---------------------------+
|  位图层 (md-bitmap.c)     |
|  bitmap_counter_t (16bit) |
|  写前标记, 写完清除        |
+---------------------------+

+---------------------------+
|  超级块持久化              |
|  v0.90: mdp_super_t       |
|  v1.x:  mdp_superblock_1  |
|  (include/uapi/linux/     |
|   raid/md_p.h)            |
+---------------------------+

+---------------------------+
|  底层块设备（HDD/SSD）     |
+---------------------------+
```

**关键设计原则**：

1. **人格（Personality）插件化**：每种 RAID 级别实现为一个 `md_personality`，通过 `register_md_submodule()` 注册，运行时动态绑定到 `mddev->pers`。
2. **请求路径与重建路径分离**：正常 I/O 走 `make_request()` 快路径；重建/同步走独立的 `sync_thread`。
3. **位图驱动的增量同步**：通过写意图位图（write-intent bitmap）大幅缩短非正常关机后的重建时间。

---

## 3. 核心数据结构

### 3.1 mddev：RAID 阵列描述符

定义于 `drivers/md/md.h` 第 402-629 行，是 MD 子系统最核心的数据结构：

```c
struct mddev {
    void                *private;       // 指向各 RAID 级别私有配置
                                        // (r1conf/r5conf/r0conf/r10conf)
    struct md_personality *pers;        // 当前绑定的 RAID 人格

    dev_t               unit;           // 设备号（mdX）
    int                 md_minor;

    struct list_head    disks;          // 成员磁盘链表（md_rdev 节点）
    unsigned long       flags;          // mddev_flags 位集合
    unsigned long       sb_flags;       // 超级块变更标志

    int                 suspended;      // 是否挂起
    struct percpu_ref   active_io;      // 活跃 I/O 引用计数（用于 suspend）

    struct gendisk      *gendisk;       // 对应的 /dev/mdX 磁盘

    /* 超级块信息 */
    int                 level;          // RAID 级别（0/1/4/5/6/10/-1）
    int                 layout;         // 布局算法（RAID5 奇偶位置策略）
    int                 raid_disks;     // 正常工作所需磁盘数
    int                 chunk_sectors;  // 条带大小（以扇区为单位）
    sector_t            dev_sectors;    // 组件设备使用的大小
    sector_t            array_sectors;  // 导出给上层的阵列大小

    /* 同步/重建 */
    struct md_thread __rcu *thread;        // 管理线程（md_thread）
    struct md_thread __rcu *sync_thread;   // 同步/重建线程

    sector_t            curr_resync;    // 当前重建进度（扇区号）
    sector_t            curr_resync_completed; // 已确认完成的位置
    unsigned long       recovery;       // recovery_flags 位集合

    /* 位图 */
    void                *bitmap;        // 指向 struct bitmap
    struct bitmap_operations *bitmap_ops;
    struct {
        loff_t          offset;         // 位图相对超级块的偏移
        unsigned long   chunksize;      // 每个位图位覆盖的字节数
        unsigned long   daemon_sleep;   // 位图守护进程睡眠时间
        unsigned long   max_write_behind; // 写后写最大延迟
    } bitmap_info;

    /* 速度控制 */
    int                 sync_speed_min; // 重建最小速度（KB/s）
    int                 sync_speed_max; // 重建最大速度（KB/s）
    int                 sync_io_depth;  // 重建并发 I/O 深度

    spinlock_t          lock;           // 保护内部状态
    struct mutex        reconfig_mutex; // 重配置互斥锁
};
```

关键 flag 字段（`enum mddev_flags`，md.h 第 353-369 行）：

| 标志 | 含义 |
|------|------|
| `MD_HAS_JOURNAL` | 阵列配置了 journal 设备（RAID5/6） |
| `MD_JOURNAL_CLEAN` | 有 journal 的 RAID 状态为 clean |
| `MD_HAS_PPL` | 配置了部分奇偶日志（PPL） |
| `MD_HAS_MULTIPLE_PPLS` | 每块磁盘有独立 PPL |
| `MD_BROKEN` | 阵列损坏，停止写入 |
| `MD_ARRAY_FIRST_USE` | 首次使用，需要初始化 |

### 3.2 md_rdev：成员磁盘描述符

定义于 `drivers/md/md.h` 第 135-227 行：

```c
struct md_rdev {
    struct list_head    same_set;       // 链入 mddev->disks

    sector_t            sectors;        // 设备大小（512 字节扇区）
    struct mddev        *mddev;         // 所属阵列

    struct block_device *meta_bdev;     // 独立元数据设备（可选）
    struct block_device *bdev;          // 数据块设备
    struct file         *bdev_file;     // 持有设备打开句柄

    struct page         *sb_page;       // 超级块缓存页
    int                 sb_loaded;
    __u64               sb_events;      // 此设备的事件计数器
    sector_t            data_offset;    // 数据起始扇区（通常为 0）
    sector_t            sb_start;       // 超级块所在扇区

    unsigned long       flags;          // enum flag_bits 位集合
    int                 desc_nr;        // 在超级块中的下标
    int                 raid_disk;      // 在阵列中的角色（slot）
    int                 saved_raid_disk;// 故障前的角色（用于位图恢复）

    union {
        sector_t        recovery_offset;// 部分恢复的完成位置
        sector_t        journal_tail;   // 用作 journal 时的尾指针
    };

    atomic_t            nr_pending;     // 挂起的 I/O 请求数
    atomic_t            read_errors;    // 连续读错误计数
    atomic_t            corrected_errors;// 已纠正读错误数

    struct serial_in_rdev *serial;      // RAID1 序列化 I/O 结构

    struct badblocks    badblocks;      // 坏块记录

    struct {
        short           offset;         // PPL 相对超级块的偏移
        unsigned int    size;           // PPL 大小（扇区）
        sector_t        sector;         // PPL 首扇区
    } ppl;
};
```

**rdev 状态标志**（`enum flag_bits`，md.h 第 228-298 行）：

| 标志 | 含义 |
|------|------|
| `Faulty` | 磁盘故障 |
| `In_sync` | 数据与阵列一致 |
| `WriteMostly` | 优先写、尽量不读（用于慢速磁盘） |
| `Journal` | 该设备用作 RAID5/6 的日志盘 |
| `Replacement` | 热替换磁盘（正在同步） |
| `CollisionCheck` | RAID1 开启 I/O 序列化冲突检测 |
| `Nonrot` | 非旋转介质（SSD） |

### 3.3 md_personality：RAID 级别接口

定义于 `drivers/md/md.h` 第 746-796 行，是所有 RAID 级别必须实现的接口：

```c
struct md_personality {
    struct md_submodule_head head;  // 包含 type/id/name/owner

    // 核心 I/O 路径
    bool __must_check (*make_request)(struct mddev *mddev, struct bio *bio);

    // 生命周期
    int  (*run)(struct mddev *mddev);    // 初始化（不依赖线程的部分）
    int  (*start)(struct mddev *mddev);  // 启动（需要线程的部分）
    void (*free)(struct mddev *mddev, void *priv);

    // 状态输出
    void (*status)(struct seq_file *seq, struct mddev *mddev);

    // 错误处理
    void (*error_handler)(struct mddev *mddev, struct md_rdev *rdev);

    // 热插拔
    int (*hot_add_disk)(struct mddev *mddev, struct md_rdev *rdev);
    int (*hot_remove_disk)(struct mddev *mddev, struct md_rdev *rdev);
    int (*spare_active)(struct mddev *mddev);  // 激活备用盘

    // 同步/重建（可选，NULL 表示无冗余）
    sector_t (*sync_request)(struct mddev *mddev, sector_t sector_nr,
                             sector_t max_sector, int *skipped);

    // 变形（RAID 级别转换/扩容）
    int  (*check_reshape)(struct mddev *mddev);
    int  (*start_reshape)(struct mddev *mddev);
    void (*finish_reshape)(struct mddev *mddev);

    // 挂起/恢复
    void (*quiesce)(struct mddev *mddev, int quiesce);

    // 接管另一种 RAID 级别
    void *(*takeover)(struct mddev *mddev);

    // 一致性策略切换（journal/ppl/none）
    int (*change_consistency_policy)(struct mddev *mddev, const char *buf);

    // 位图扇区映射
    void (*bitmap_sector)(struct mddev *mddev, sector_t *offset,
                          unsigned long *sectors);
};
```

各 RAID 级别通过 `register_md_submodule()` 将其 `md_personality` 结构（包含上述函数指针）注册到全局 `md_submodule` xarray 中。MD 核心根据阵列级别查找并绑定。

---

## 4. 磁盘格式：超级块

### 4.1 v0.90 超级块（mdp_super_t）

定义于 `include/uapi/linux/raid/md_p.h` 第 131-209 行，固定大小 4096 字节，存储在每个成员磁盘末尾的 64KB 保留区内：

```
磁盘布局（v0.90）:
+----------------------------------+
|  数据区域                         |
|  (0 ~ MD_NEW_SIZE_SECTORS - 1)   |
+----------------------------------+
|  超级块 (4096 bytes)              |  <- y = (x & ~(MD_RESERVED_SECTORS-1))
|                                   |             - MD_RESERVED_SECTORS
|  偏移 0  (128B): 常量通用信息      |
|    md_magic = 0xa92b4efc          |
|    major_version, minor_version   |
|    level, size, nr_disks          |
|    set_uuid0/1/2/3 (128位 UUID)   |
|                                   |
|  偏移 32 (128B): 状态信息          |
|    utime, state, active_disks     |
|    events_hi/lo (64位事件计数)     |
|    recovery_cp (重建检查点扇区)    |
|                                   |
|  偏移 64 (256B): 人格信息          |
|    layout, chunk_size             |
|                                   |
|  偏移 128 (864B): 磁盘描述符数组   |
|    mdp_disk_t disks[27]           |
|    (number/major/minor/           |
|     raid_disk/state)              |
|                                   |
|  偏移 992 (128B): 本磁盘描述符     |
|    mdp_disk_t this_disk           |
+----------------------------------+
|  64KB 保留区末尾                   |
+----------------------------------+
```

超级块中 `state` 字段的关键位（md_p.h 第 113-118 行）：

```c
#define MD_SB_CLEAN         0   // 干净，无需重建
#define MD_SB_ERRORS        1   // 有错误
#define MD_SB_CLUSTERED     5   // 集群模式
#define MD_SB_BITMAP_PRESENT 8  // 位图存在（内嵌于超级块附近）
```

### 4.2 v1.x 超级块（mdp_superblock_1）

定义于 `include/uapi/linux/raid/md_p.h` 第 225 行起，小端序，更灵活（可放在磁盘头部）：

```c
struct mdp_superblock_1 {
    /* 常量阵列信息 (128 bytes) */
    __le32  magic;          // 0xa92b4efc
    __le32  major_version;  // 1
    __le32  feature_map;    // bit0: bitmap_offset 有效
                            // bit4: reshape 状态有效
                            // bit5: PPL 特性
    __u8    set_uuid[16];   // 128位 UUID
    char    set_name[32];   // 用户设置的名字
    __le64  ctime;          // 创建时间（低40位=秒，高24位=微秒）
    __le32  level;          // RAID 级别
    __le32  layout;         // 布局（RAID5/RAID10 专用）
    __le64  size;           // 组件设备使用大小（扇区）
    __le32  chunksize;      // 条带大小（扇区）
    __le32  raid_disks;     // 阵列磁盘数
    union {
        __le32 bitmap_offset; // 位图偏移（相对超级块，有符号）
        struct { __le16 offset; __le16 size; } ppl; // PPL 信息
    };

    /* 本设备常量信息 (64 bytes) */
    __le64  data_offset;    // 数据起始扇区
    __le64  data_size;      // 数据区大小
    __le64  super_offset;   // 超级块所在扇区
    union {
        __le64 recovery_offset; // 恢复完成位置
        __le64 journal_tail;    // journal 设备尾指针
    };
    __le32  dev_number;     // 设备永久编号
    __u8    devflags;       // WriteMostly1=1, FailFast1=2
    __u8    bblog_shift;    // 坏块日志块大小的 shift
    __le16  bblog_size;     // 坏块日志大小（扇区）
    __le32  bblog_offset;   // 坏块日志偏移

    /* 阵列状态信息 (64 bytes) */
    __le64  utime;          // 上次更新时间
    __le64  events;         // 事件计数器（关键一致性字段）
    __le64  resync_offset;  // 此偏移前的数据已同步
    __le32  sb_csum;        // 超级块校验和
    __le32  max_dev;        // devs[] 数组有效长度

    /* 设备状态数组 (2 bytes/device) */
    __le16  dev_roles[];    // 每个设备的角色（slot）
                            // 0xffff=spare, 0xfffe=faulty
                            // 0xfffd=journal
};
```

---

## 5. RAID 级别实现详解

### 5.1 RAID0：条带化

实现文件：`drivers/md/raid0.c`

RAID0 核心配置结构（`drivers/md/raid0.h`）：

```c
struct strip_zone {
    sector_t    zone_end;   // 本 zone 结束的阵列扇区
    sector_t    dev_start;  // 本 zone 中各设备的起始偏移
    int         nb_dev;     // 本 zone 涉及的设备数
};

struct r0conf {
    struct strip_zone  *strip_zone;   // zone 数组
    struct md_rdev    **devlist;      // 按 zone 排列的设备列表
    int                nr_strip_zones;// zone 总数
};
```

RAID0 通过 `create_strip_zones()` 处理不同大小磁盘的情况：将磁盘按大小分组，形成多个"zone"，每个 zone 使用相同大小的磁盘段。这允许在不均等磁盘上构建 RAID0，但实践中通常所有磁盘等大（`nr_strip_zones = 1`）。

**数据分布（以 4 块磁盘、chunk_size=64KB 为例）：**

```
阵列逻辑地址:  0        64K      128K     192K     256K
               |        |        |        |        |
              disk0    disk1    disk2    disk3    disk0
              chunk0   chunk0   chunk0   chunk0   chunk1
```

写路径（`raid0_make_request()`）：
1. 将 bio 分割（`bio_split_to_limits`）
2. 计算目标磁盘和偏移：`target_disk = (sector / chunk_sectors) % raid_disks`
3. 直接提交到对应磁盘，**无冗余，无容错**

### 5.2 RAID1：镜像

实现文件：`drivers/md/raid1.c`

核心配置结构（`drivers/md/raid1.h` 第 52-117 行）：

```c
struct r1conf {
    struct mddev        *mddev;
    struct raid1_info   *mirrors;       // 镜像信息数组（大小 raid_disks*2
                                        // 以容纳热替换设备）
    int                 raid_disks;
    int                 nonrot_disks;   // 非旋转磁盘数（SSD 计数）

    spinlock_t          device_lock;
    struct list_head    retry_list;     // 待重试的 r1bio
    struct list_head    bio_end_io_list;// 完成待回调的列表

    struct bio_list     pending_bio_list;// 待提交的写 bio

    /* 写屏障（barrier）：确保重建 IO 与正常 IO 的串行化 */
    wait_queue_head_t   wait_barrier;
    spinlock_t          resync_lock;
    atomic_t            nr_sync_pending;
    atomic_t            *nr_pending;    // 每 barrier_bucket 的挂起 IO 数
    atomic_t            *nr_waiting;    // 等待 barrier 解除的 IO 数
    atomic_t            *nr_queued;     // 队列中的重试 IO 数
    atomic_t            *barrier;       // barrier 计数（>0 表示重建暂停）

    mempool_t           *r1bio_pool;    // r1bio 内存池
    mempool_t           r1buf_pool;     // 重建缓冲池
};
```

`struct r1bio`（raid1.h 第 126-158 行）是 RAID1 的私有 bio 包装：

```c
struct r1bio {
    atomic_t    remaining;          // 待完成的镜像写数量
    atomic_t    behind_remaining;   // 写后写（write-behind）剩余数
    sector_t    sector;             // 请求的起始扇区
    int         sectors;
    unsigned long state;            // r1bio_state 位集合
    struct mddev *mddev;
    struct bio  *master_bio;        // 原始上层 bio
    int         read_disk;          // 读取使用的磁盘（读均衡）
    struct bio  *bios[];            // 每个镜像盘的 bio（动态大小）
};
```

**读均衡策略**（`read_balance()` 函数）：
- 优先使用非 WriteMostly 磁盘
- 对旋转磁盘（HDD），考虑磁头位置的局部性（`next_seq_sect`）
- 对 SSD（`Nonrot` 标志），使用轮询策略
- 始终避开正在重建中的设备

**写路径**：
1. 分配 `r1bio`，`r1bio->remaining` 初始化为镜像数
2. 为每块活跃镜像盘分配 bio
3. 并发提交所有写 bio
4. 每完成一个，`atomic_dec(&r1_bio->remaining)`；减到 0 时回调上层

**写后写（Write-Behind）**：当某镜像盘标记为 `WriteMostly` 时，写操作不等待该盘完成即可向上报告成功（在非 WriteMostly 盘全部完成后），适合将远程或低速盘作为异步副本。

**序列化机制**（针对多队列磁盘的写顺序）：
当 `CollisionCheck` 标志和 `write-behind` 模式同时开启时，通过 `serial_in_rdev`（md.h 第 126-130 行）红黑树追踪并发写入的扇区区间，防止同一区域乱序：

```c
struct serial_in_rdev {
    struct rb_root_cached serial_rb;    // 区间红黑树
    spinlock_t            serial_lock;
    wait_queue_head_t     serial_io_wait;
};
```

**屏障机制（Barrier）**：RAID1 使用分桶（BARRIER_BUCKETS_NR 个桶，每桶 64MB，raid1.h 第 9-27 行）的屏障计数器来协调正常 I/O 与 resync/recovery I/O，避免 resync 时覆盖用户数据。

### 5.3 RAID5/6：奇偶校验

实现文件：`drivers/md/raid5.c`（约 7400 行）

**RAID5 布局算法**（`raid5.h` 第 727-764 行）：

```c
// RAID5 布局（奇偶盘位置策略）
#define ALGORITHM_LEFT_ASYMMETRIC   0  // 旋转奇偶，数据重启  (最常用)
#define ALGORITHM_RIGHT_ASYMMETRIC  1  // 奇偶从右，数据重启
#define ALGORITHM_LEFT_SYMMETRIC    2  // 旋转奇偶，数据连续
#define ALGORITHM_RIGHT_SYMMETRIC   3  // 奇偶从右，数据连续
#define ALGORITHM_PARITY_0          4  // 固定奇偶在 disk0 (RAID4)
#define ALGORITHM_PARITY_N          5  // 固定奇偶在最后

// RAID6 额外布局（除上述外还有）
#define ALGORITHM_ROTATING_ZERO_RESTART  8   // DDF PRL=6 RLQ=1
#define ALGORITHM_ROTATING_N_RESTART     9   // DDF PRL=6 RLQ=2
#define ALGORITHM_ROTATING_N_CONTINUE   10   // DDF PRL=6 RLQ=3
```

**以 ALGORITHM_LEFT_SYMMETRIC（5 盘 RAID5）为例的条带布局**：

```
条带#  disk0  disk1  disk2  disk3  disk4
  0      D0     D1     D2     D3     P
  1      D4     D5     D6     P      D7
  2      D8     D9     P      D10    D11
  3      D12    P      D13    D14    D15
  4      P      D16    D17    D18    D19
                                    (P=奇偶块，循环左移)
```

RAID6 在此基础上额外增加一个 Q 盘（使用 Reed-Solomon 编码，通过 `async_gen_syndrome()` 计算）。

**写路径关键流程（RMW vs RCW）**：

```
用户写请求
     |
     v
raid5_make_request()
     |
     +-- get_active_stripe()  // 查找或分配条带缓存项
     |
     v
add_stripe_bio()  // 将 bio 挂接到 stripe_head
     |
     v
handle_stripe()
     |
     +-- handle_stripe_dirtying()
     |      |
     |      +-- 判断写策略：
     |          RMW (Read-Modify-Write):
     |            读老数据 + 新数据 XOR 老数据 = delta
     |            P_new = P_old XOR delta
     |            读盘数：需要读 (n-1-overwrite_count) 块
     |
     |          RCW (Reconstruct Write):
     |            读所有未被覆盖的数据块
     |            重新计算 P（XOR 所有数据块）
     |            写盘数：需要读 (n-1-overwrite_count) 块
     |
     +-- ops_run_reconstruct5/6()   // 计算奇偶
     |
     v
提交到磁盘
```

`rmw_level` 参数（`r5conf->rmw_level`，raid5.h 中 `PARITY_ENABLE_RMW` 等）控制 RMW 策略偏好。

### 5.4 RAID10：镜像加条带

实现文件：`drivers/md/raid10.c`

RAID10 通过 `near_copies`、`far_copies`、`far_offset` 三个参数灵活组合镜像与条带：

```
near_copies = 2, far_copies = 1, 4 块磁盘：
（标准 RAID10）
disk0  disk1  disk2  disk3
  A      A      B      B      <- chunk 对齐复制（near 副本相邻）
  C      C      D      D
  ...

far_copies = 2, near_copies = 1, 4 块磁盘：
（RAID10 far 模式）
disk0  disk1  disk2  disk3
  A      B      C      D      <- 上半部分
  ...
  C      D      A      B      <- 下半部分（far 副本在磁盘尾部，相距较远）
```

核心配置（`drivers/md/raid10.h`，`struct r10conf`）保存 `r10_geo` 描述几何结构：

```c
struct r10_geo {
    int         raid_disks;
    int         near_copies;   // 同一条带中的副本数
    int         far_copies;    // 跨条带的副本数
    int         far_offset;    // far 副本是否使用偏移（而非远距离）
    int         copies;        // near_copies * far_copies
    sector_t    stride;        // far 副本间的扇区跨度
    int         chunk_shift;
    sector_t    chunk_mask;
};
```

---

## 6. RAID5/6 条带缓存与异步操作

### 6.1 stripe_head：条带描述符

定义于 `drivers/md/raid5.h` 第 200-272 行，是 RAID5/6 的核心缓存单元：

```c
struct stripe_head {
    struct hlist_node   hash;           // 挂入 stripe_hashtbl
    struct list_head    lru;            // inactive/handle/delayed 链表
    struct llist_node   release_list;   // 无锁释放链表

    struct r5conf       *raid_conf;
    sector_t            sector;         // 本条带覆盖的起始扇区
    short               pd_idx;         // P 奇偶盘索引
    short               qd_idx;         // Q 盘索引（RAID6）
    short               ddf_layout;     // 是否使用 DDF 布局顺序

    unsigned long       state;          // STRIPE_* 状态位
    atomic_t            count;          // 引用计数（0 时可放回空闲链表）
    int                 bm_seq;         // 位图批次序号
    int                 disks;          // 条带包含的磁盘数（含 P/Q）

    enum check_states       check_state;     // 校验状态机
    enum reconstruct_states reconstruct_state;// 重建状态机
    spinlock_t          stripe_lock;

    // 日志支持（互斥联合体）
    union {
        struct r5l_io_unit  *log_io;   // 写日志 I/O 单元
        struct ppl_io_unit  *ppl_io;   // PPL I/O 单元
    };
    sector_t            log_start;     // 日志中首个元数据块
    struct page         *ppl_page;     // PPL 部分奇偶页

    // 异步操作目标
    struct stripe_operations {
        int         target, target2;   // 计算目标磁盘
        enum sum_check_flags zero_sum_result; // P/Q 校验结果标志
    } ops;

    // 每磁盘的 r5dev 数组（动态长度）
    struct r5dev {
        struct bio      req, rreq;          // 主/替换设备 bio（嵌入）
        struct bio_vec  vec, rvec;
        struct page     *page, *orig_page;  // 数据页/原始页（prexor 用）
        unsigned int    offset;             // 页内偏移
        struct bio      *toread, *read;     // 待读/已提交读 bio
        struct bio      *towrite, *written; // 待写/已提交写 bio
        sector_t        sector;
        unsigned long   flags;              // R5_UPTODATE/R5_LOCKED 等
        u32             log_checksum;       // 日志数据校验和
    } dev[];  // 数组长度 = disks
};
```

**r5dev 状态标志**（raid5.h 第 300-347 行）：

| 标志 | 含义 |
|------|------|
| `R5_UPTODATE` | 页内含有最新数据 |
| `R5_LOCKED` | 已向磁盘提交 I/O |
| `R5_OVERWRITE` | 本次写覆盖整个页（无需读旧数据）|
| `R5_Wantread` | 需要调度读操作 |
| `R5_Wantwrite` | 需要调度写操作 |
| `R5_Wantcompute` | 需要通过 XOR 计算此块 |
| `R5_InJournal` | 数据已写入 journal 盘 |
| `R5_ReadError` | 最近发生过读错误 |

**条带状态位**（raid5.h 第 352-398 行）：

```
STRIPE_ACTIVE         - 正被处理（持有此标志时禁止其他线程修改状态）
STRIPE_HANDLE         - 需要被 handle_stripe() 处理
STRIPE_SYNC_REQUESTED - 被 resync 请求选中
STRIPE_DELAYED        - 等待预读完成
STRIPE_BIT_DELAY      - 等待位图批次写出
STRIPE_EXPANDING      - 正在 reshape 扩展
STRIPE_LOG_TRAPPED    - 已进入日志（写出或缓存阶段）
STRIPE_R5C_CACHING    - 处于 R5C 缓存阶段（write-back 模式）
STRIPE_R5C_FULL_STRIPE - R5C 缓存了完整条带
STRIPE_R5C_PARTIAL_STRIPE - R5C 缓存了部分条带
```

### 6.2 r5conf：RAID5 配置

定义于 `drivers/md/raid5.h` 第 570-695 行：

```c
struct r5conf {
    struct hlist_head   *stripe_hashtbl;   // 条带哈希表（按扇区查找）
    spinlock_t          hash_locks[NR_STRIPE_HASH_LOCKS]; // 8 个分段锁

    struct mddev        *mddev;
    int                 chunk_sectors;
    int                 level, algorithm, rmw_level;
    int                 max_degraded;   // 最大允许降级磁盘数（RAID5=1,6=2）
    int                 raid_disks;
    int                 max_nr_stripes; // 条带缓存上限
    int                 min_nr_stripes; // 条带缓存下限

    /* 条带队列 */
    struct list_head    handle_list;    // 等待处理的条带
    struct list_head    loprio_list;    // 低优先级（R5C 缓存）条带
    struct list_head    delayed_list;   // 需要预读的条带
    struct list_head    bitmap_list;    // 等待位图刷出的条带

    /* 位图批次同步 */
    int                 seq_flush;      // 最近关闭的批次号
    int                 seq_write;      // 最近成功写出的批次号

    /* 活跃条带计数 */
    atomic_t            active_stripes;
    struct list_head    inactive_list[NR_STRIPE_HASH_LOCKS]; // 空闲池

    /* R5C（write-back 模式）缓存 */
    atomic_t            r5c_cached_full_stripes;
    struct list_head    r5c_full_stripe_list;
    atomic_t            r5c_cached_partial_stripes;
    struct list_head    r5c_partial_stripe_list;

    struct shrinker     *shrinker;      // 内存压力时收缩条带缓存
    spinlock_t          device_lock;    // 全局设备锁

    struct disk_info    *disks;         // 每个 slot 的磁盘信息

    /* 多工作线程 */
    struct r5worker_group *worker_groups;// NUMA 感知工作线程组
    int                 group_cnt;
    int                 worker_cnt_per_group;

    /* 日志 */
    struct r5l_log      *log;           // journal 日志对象（非 NULL 时启用）
    void                *log_private;   // PPL 私有数据

    /* per-CPU 临时缓冲（用于 async_tx 操作） */
    struct raid5_percpu __percpu *percpu;

    /* 待处理 bio 批量分发 */
    struct r5pending_data *pending_data;// 批量 bio 暂存区
};
```

条带哈希采用 8 路分段锁（`NR_STRIPE_HASH_LOCKS = 8`），每个分段锁对应条带哈希表的一个子集，减少全局锁竞争。

工作线程组（`r5worker_group`）按 NUMA 节点划分（`cpu_to_group(cpu) = cpu_to_node(cpu)`），每组内可有多个工作线程并发处理条带，从 raid5.c 第 178-222 行的 `raid5_wakeup_stripe_thread()` 可见动态唤醒机制。

### 6.3 异步 XOR/Gen-Syndrome（async_tx）

RAID5/6 的奇偶计算通过 Linux 异步事务 API（`linux/async_tx.h`）实现，可透明利用硬件 DMA 引擎（如 Intel IOAT、Marvell XOR）或回退到软件实现。

**关键操作函数**（见 raid5.c）：

```
ops_run_compute5()         [raid5.c 1552]
  async_xor_offs()         // XOR 计算恢复数据块（RAID5）
  or async_memcpy()

ops_run_compute6_1()       [raid5.c 1649]
  async_gen_syndrome()     // 生成 P+Q（RAID6，Reed-Solomon）
  async_xor_offs()         // 从 P 恢复单个数据盘

ops_run_reconstruct5()     [raid5.c 2031]
  async_xor_offs()         // 将所有数据 XOR 计算新 P

ops_run_reconstruct6()     [raid5.c 2129]
  async_gen_syndrome()     // 重新计算 P 和 Q

ops_run_check_p()          [raid5.c 2203]
  async_xor_val()          // 校验 P 是否正确（zero_sum 验证）

ops_run_check_pq()         [raid5.c 2244]
  async_syndrome_val()     // 校验 P+Q
```

RAID6 的 Q 综合征（syndrome）使用 `include/linux/raid/pq.h` 中定义的 GF(2^8) 有限域运算，有针对 SSE2/AVX2 等 SIMD 指令的优化实现（`lib/raid6/`）。

**`set_syndrome_sources()`**（raid5.c 第 1603 行）按照 `d0_idx`（通过 `raid6_d0()` 找到数据起始磁盘）和 DDF/md 布局规则，将各 `r5dev` 的页指针按正确顺序填入 `srcs[]` 数组供 `async_gen_syndrome()` 使用。

异步操作通过 `struct dma_async_tx_descriptor` 链成依赖图：例如先 XOR 计算数据块，完成后再触发奇偶计算，完成后再调度写操作。回调函数（如 `ops_complete_compute()`）在操作完成时更新 `stripe_head` 状态位，然后通过 `raid5_wakeup_stripe_thread()` 唤醒处理线程继续推进条带状态机。

### 6.4 条带状态机

`handle_stripe()`（raid5.c，约第 4000 行起）是 RAID5/6 的核心状态机分发函数，每次调用处理一个 `stripe_head` 的当前状态：

```
                 +------------------+
                 |   STRIPE_HANDLE  |
                 +------------------+
                          |
                          v
                   handle_stripe()
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
   handle_stripe_    handle_stripe_  handle_stripe_
   fill()           dirtying()      clean_event()
   (填充读请求)      (处理写请求)    (清理已完成写)
          |               |
          v               v
   fetch_block()   ops_run_prexor()
   (决定读还是      ops_run_reconstruct5/6()
    XOR 计算)       (计算奇偶，提交写)
          |
          v
   raid5_run_ops()
   (实际执行
    async_tx 操作)
```

关键判断逻辑（handle_stripe_dirtying，约第 3267 行）：
- 当写请求覆盖整个条带（`STRIPE_FULL_WRITE`）→ 直接 RCW
- 当 R5C 处于 write-back 模式且 journal 设备尚有空间 → 先写入 journal
- RMW vs RCW 由 `rmw_level` 和脏块数量决定

---

## 7. 重建机制：Resync/Recovery

### 7.1 后台同步线程

MD 为每个需要同步的阵列创建独立的 `sync_thread`（`struct md_thread`），通过 `md_thread.run = md_do_sync` 运行。

同步动作类型（`enum sync_action`，md.h 第 69-121 行）：

| 动作 | 触发条件 | `recovery` 位 |
|------|----------|---------------|
| `ACTION_RESYNC` | 首次使用/扩容后同步 | `MD_RECOVERY_SYNC` |
| `ACTION_RECOVER` | 替换盘同步/降级后恢复 | `MD_RECOVERY_RECOVER` |
| `ACTION_CHECK` | 用户主动触发一致性检查 | `MD_RECOVERY_SYNC \| CHECK` |
| `ACTION_REPAIR` | 用户触发修复 | `MD_RECOVERY_SYNC \| REQUESTED` |
| `ACTION_RESHAPE` | 阵列扩容/级别变换 | `MD_RECOVERY_RESHAPE` |

`md_do_sync()` 主循环（md.c 第 9490 行）：

```c
void md_do_sync(struct md_thread *thread)
{
    // 1. 等待其他阵列不使用相同磁盘的 resync 完成
    //    （避免同一磁盘上两个 resync 竞争）
    do {
        mddev->curr_resync = MD_RESYNC_DELAYED;
        // 扫描 all_mddevs，若有 curr_resync >= 自己的则等待
    } while (冲突);

    // 2. 主循环：逐扇区调用 personality->sync_request()
    j = mddev->curr_resync;
    while (j < max_sectors) {
        // 速度控制
        // 检查是否需要让出 CPU（MD_RECOVERY_INTR）
        io_sectors = mddev->pers->sync_request(mddev, j,
                                               max_sectors, &skipped);
        j += io_sectors;
        // 更新位图进度
        // 定期写超级块（UPDATE_FREQUENCY = 5*60*HZ）
    }
}
```

### 7.2 sync_request 接口

每个有冗余的 RAID 级别实现 `sync_request()`，以扇区为粒度推进同步：

**RAID1 的 `sync_request()`**（raid1.c）：
1. 从所有镜像盘读取数据
2. 比较各副本是否一致
3. 不一致时（`ACTION_REPAIR`）用多数票修复，或仅统计（`ACTION_CHECK`）
4. 对新增磁盘（`ACTION_RECOVER`），从任意好盘读取后写入新盘

**RAID5 的 `sync_request()`**（raid5.c）：
1. 通过 `get_active_stripe()` 找到对应条带
2. 设置 `STRIPE_SYNC_REQUESTED` 标志
3. 让 `handle_stripe()` 处理：
   - 读所有磁盘
   - 重新计算奇偶
   - 如有故障盘，写入重建数据到新盘

### 7.3 速度限制

MD 的同步速度通过 sysctl 全局配置（md.c 第 133-135 行）和 per-array sysfs 接口双重控制：

```c
static int sysctl_speed_limit_min = 1000;    // KB/s，默认下限
static int sysctl_speed_limit_max = 200000;  // KB/s，默认上限（200MB/s）
static int sysctl_sync_io_depth   = 32;      // 并发同步 I/O 深度
```

速度控制逻辑（md.c 第 118-134 行注释）：
- 速度低于 `speed_min`：无限制，全速同步
- 速度在 min-max 之间：
  - 若 mddev 空闲（无正常 I/O）：无限制
  - 若 mddev 繁忙：限制并发同步 I/O 到 `sync_io_depth`
- 速度超过 `speed_max`：暂停同步 I/O

路径：`/proc/sys/dev/raid/speed_limit_min|max|sync_io_depth`
单个阵列：`/sys/block/mdX/md/sync_speed_min|max`

---

## 8. 位图（Bitmap）：脏块追踪

### 8.1 内存位图结构

定义于 `drivers/md/md-bitmap.c` 第 152-216 行：

```c
struct bitmap {
    struct bitmap_counts {
        spinlock_t          lock;
        struct bitmap_page  *bp;            // 页数组（每页 2048 个 16-bit 计数器）
        unsigned long       pages;          // 总页数
        unsigned long       missing_pages;  // 尚未分配的页
        unsigned long       chunkshift;     // chunk 大小的 shift（用于 bit 索引）
        unsigned long       chunks;         // 总 chunk 数
    } counts;

    struct mddev *mddev;

    __u64   events_cleared;     // 清除位图前的事件计数
    int     need_sync;          // 是否需要刷出到磁盘

    struct bitmap_storage {
        struct file     *file;          // 外部位图文件（可选）
        struct page     *sb_page;       // 位图超级块页
        struct page     **filemap;      // 位图数据页缓存
        unsigned long   *filemap_attr;  // 每页的属性（是否脏）
        unsigned long   file_pages;     // 位图文件总页数
        unsigned long   bytes;          // 位图字节数
    } storage;

    unsigned long   flags;              // BITMAP_STALE 等

    atomic_t        behind_writes;      // 写后写计数
    unsigned long   daemon_lastrun;     // 位图守护进程上次运行时间
    unsigned long   last_end_sync;      // 上次 end_sync 的时间

    atomic_t        pending_writes;     // 挂起的位图写 I/O
    wait_queue_head_t write_wait;
    wait_queue_head_t overflow_wait;
    wait_queue_head_t behind_wait;

    int             cluster_slot;       // 集群模式下的插槽偏移
};
```

### 8.2 位图计数器语义

每个 chunk 对应一个 16-bit 计数器（`bitmap_counter_t`），md-bitmap.c 第 99-114 行：

```
位图计数器（16位）布局：
+-------+-------+----------------------------------------+
|  bit15 | bit14 |         bits 13-0                      |
+-------+-------+----------------------------------------+
| NEEDED | RESYNC |         计数器（0-16383）              |
| 重建需 | 重建中 |                                         |
+-------+-------+----------------------------------------+

NEEDED_MASK  = (1 << 15)  // 0x8000 - 需要重建
RESYNC_MASK  = (1 << 14)  // 0x4000 - 正在重建
COUNTER_MAX  = 0x3FFF     // 最大计数值
```

**计数器状态转换**：

```
计数器 = 0, 无标志位
    -> 区块干净，磁盘上位已清除

有写请求到来 (md_bitmap_startwrite):
    计数器从 0 -> 2
    磁盘上位置 1（延迟写出）

写完成 (md_bitmap_endwrite):
    计数器 -= 1（变为 1）

位图守护进程定时扫描:
    发现计数器 == 1 -> 清除磁盘上的位，计数器归 0

写失败 (need_sync):
    设置 NEEDED_MASK
    -> 触发 resync 重建该 chunk
```

这个设计确保：即使系统在写操作中途崩溃，磁盘上的位也始终是"脏"状态（磁盘位 = 1 代表需要重建），重启后可以快速定向重建而非全量同步。

RAID5 位图批次机制（raid5.c 第 13-36 行注释和第 636 行 `seq_flush/seq_write`）：
- 每个条带写操作在 `add_stripe_bio()` 时登记到当前批次（`bm_seq = seq_flush + 1`）
- 批次写出后再允许条带真正发出写 I/O（`STRIPE_BIT_DELAY` 状态）
- 此机制保证位图写先于数据写，防止数据写完但位图未更新的窗口

### 8.3 持久化位图

位图可以存储于：
1. **内嵌模式**：紧随超级块之后（由 `mddev->bitmap_info.offset` 指定，带符号整数，可在超级块前后）
2. **外部文件**：独立文件（`SET_BITMAP_FILE` ioctl 指定路径）
3. **集群模式**：每个节点有独立位图 slot（通过 `cluster_slot` 偏移）

位图超级块（存于 `bitmap->storage.sb_page`）记录 chunk 大小、事件计数等元数据，用于判断重启后位图是否有效。

---

## 9. 写意图日志与写洞问题

### 9.1 RAID5 写洞问题

写洞（Write Hole）是 RAID5/6 的固有问题：

```
正常 RMW 写序列：
  时刻 1: 读旧数据块 D_old
  时刻 2: 读旧奇偶块 P_old
  时刻 3: 计算新奇偶 P_new = P_old XOR D_old XOR D_new
  时刻 4: 写新数据块 D_new  ← 在此时断电
  时刻 5: 写新奇偶块 P_new  ← 未到达

崩溃后状态：
  D_new 已写入（磁盘上是新数据）
  P_old 未更新（磁盘上是旧奇偶）

P_old XOR D0 XOR D1 XOR ... XOR D_new ≠ 0  (奇偶不一致!)

如果此时有磁盘故障，用 P_old 重建得到的是错误数据
```

位图可以将恢复范围限制到受影响的 chunk，但无法消除写洞本身（仍依赖 XOR 奇偶的正确性）。完全消除写洞需要以下方案之一。

### 9.2 Journal 设备方案

通过 `MD_HAS_JOURNAL` 特性标志（mddev_flags，md.h 第 356 行）启用。

实现于 `drivers/md/raid5-cache.c`，接口在 `drivers/md/raid5-log.h`。

核心函数（raid5-log.h 第 5-13 行）：

```c
int  r5l_init_log(struct r5conf *conf, struct md_rdev *rdev); // 初始化日志
void r5l_exit_log(struct r5conf *conf);
int  r5l_write_stripe(struct r5l_log *log, struct stripe_head *sh); // 写条带到日志
void r5l_write_stripe_run(struct r5l_log *log); // 提交日志写
void r5l_stripe_write_finished(struct stripe_head *sh); // 日志写完成回调
```

**Write-Through 模式**（`R5C_JOURNAL_MODE_WRITE_THROUGH`）：

```
写流程：
  1. 将条带数据（含新奇偶）全部写入 journal 设备（顺序写，极快）
  2. Journal 写完成后，再将数据写入 RAID 磁盘阵列
  3. RAID 磁盘写完后，回收 journal 空间

崩溃恢复：
  重启时从 journal 重放未完成的条带写，消除写洞
```

**Write-Back 模式**（`R5C_JOURNAL_MODE_WRITE_BACK`，R5C = RAID5 Cache）：

```
写流程：
  1. 接受写请求 -> 写入 journal（立即报告成功）
  2. 后台异步将 journal 数据落地到 RAID 磁盘
  3. 完全写入 RAID 后，回收 journal 空间

特点：
  - 对单 chunk 写提供接近 sequential I/O 的性能
  - 多个小写合并为完整条带（合并写优化）
  - journal 设备（通常 SSD/NVMe）成为性能关键路径
```

Write-Back 模式下的条带缓存状态（STRIPE_R5C_CACHING/FULL/PARTIAL）由 `r5c_try_caching_write()`（raid5-log.h 第 15 行）管理。

### 9.3 PPL（Partial Parity Log）方案

PPL 是更轻量的写洞解决方案，不需要独立的 journal 设备，而是将"部分奇偶"（Partial Parity）写在每块数据盘的预留空间内。

启用标志：`MD_HAS_PPL`（mddev_flags，md.h 第 360 行）
rdev 中的 PPL 元数据（md.h 第 221-226 行）：

```c
struct {
    short       offset;     // PPL 起始位置（相对超级块的扇区偏移，有符号）
    unsigned int size;      // PPL 大小（扇区）
    sector_t    sector;     // PPL 绝对扇区位置
} ppl;
```

PPL 核心接口（raid5-log.h 第 37-45 行）：

```c
int  ppl_init_log(struct r5conf *conf);
void ppl_exit_log(struct r5conf *conf);
int  ppl_write_stripe(struct r5conf *conf, struct stripe_head *sh);
void ppl_write_stripe_run(struct r5conf *conf);
void ppl_stripe_write_finished(struct stripe_head *sh);
int  ppl_modify_log(struct r5conf *conf, struct md_rdev *rdev, bool add);
```

**PPL 写洞保护原理**：

```
写前：在目标磁盘的 PPL 区域记录旧奇偶的 XOR 增量
     （Partial Parity = D_old XOR D_new XOR P_old，即新旧数据 XOR）

写中断恢复：
  P_new = PPL XOR P_old XOR D_old XOR D_new
        = (D_old XOR D_new XOR P_old) XOR P_old XOR D_old XOR D_new
        = P_old  （恢复到一致状态）

或等价地从 PPL 直接恢复正确的 P_new：
  P_new = PPL XOR D_new_already_written XOR D_not_yet_written_old
```

PPL 与 Journal 的对比：

| 特性 | PPL | Journal |
|------|-----|---------|
| 额外设备 | 不需要 | 需要独立 journal 盘 |
| 存储位置 | 每块数据盘的保留区 | 专用设备（通常 SSD）|
| 写放大 | 低（仅写 PPL 块） | 高（全条带写两次）|
| 性能影响 | 中等 | Write-Through：翻倍；Write-Back：提升|
| 恢复保证 | 消除写洞 | 消除写洞 |
| 多磁盘 PPL | `MD_HAS_MULTIPLE_PPLS` | N/A |

`log_stripe()` 函数（raid5-log.h 第 57-76 行）是写路径的统一入口，根据 `conf->log` 是否非空和 `raid5_has_ppl()` 结果选择不同的日志路径：

```c
static inline int log_stripe(struct stripe_head *sh, struct stripe_head_state *s)
{
    struct r5conf *conf = sh->raid_conf;

    if (conf->log) {
        if (!test_bit(STRIPE_R5C_CACHING, &sh->state))
            return r5l_write_stripe(conf->log, sh);  // write-through 或 write-back 写出
        else if (test_bit(STRIPE_LOG_TRAPPED, &sh->state))
            return r5c_cache_data(conf->log, sh);    // write-back 缓存
    } else if (raid5_has_ppl(conf)) {
        return ppl_write_stripe(conf, sh);           // PPL 路径
    }
    return -EAGAIN;
}
```

---

## 10. mdadm 与内核交互：ioctl 接口

用户态工具 `mdadm` 通过 ioctl 与内核交互，接口定义于 `include/uapi/linux/raid/md_u.h`。

内核入口：`md_ioctl()`（md.c 第 8152 行）。

**权限验证**（md.c 第 8077-8102 行，`md_ioctl_valid()`）：

```
无需 CAP_SYS_ADMIN（任何用户）：
  GET_ARRAY_INFO  (0x11)  - 读取阵列信息
  GET_DISK_INFO   (0x12)  - 读取磁盘信息
  RAID_VERSION    (0x10)  - 读取驱动版本

需要 CAP_SYS_ADMIN：
  SET_ARRAY_INFO  (0x23)  - 配置阵列（创建/更新）
  ADD_NEW_DISK    (0x21)  - 添加磁盘
  HOT_ADD_DISK    (0x28)  - 热添加磁盘
  HOT_REMOVE_DISK (0x22)  - 热移除磁盘
  RUN_ARRAY       (0x30)  - 启动阵列
  STOP_ARRAY      (0x32)  - 停止阵列
  STOP_ARRAY_RO   (0x33)  - 停止并设只读
  RESTART_ARRAY_RW (0x34) - 重启为读写
  SET_BITMAP_FILE (0x2b)  - 设置位图文件
  SET_DISK_FAULTY (0x29)  - 标记磁盘故障
```

**关键数据结构**（md_u.h）：

```c
// 阵列信息（GET/SET_ARRAY_INFO）
typedef struct mdu_array_info_s {
    int major_version;      // 超级块版本
    int minor_version;
    int level;              // RAID 级别
    int size;               // 组件大小（KB）
    int nr_disks;           // 总磁盘数
    int raid_disks;         // 活跃磁盘数
    int layout;             // 布局算法
    int chunk_size;         // 条带大小（字节）
    // 状态字段
    int state;              // MD_SB_CLEAN 等
    int active_disks;
    int working_disks;
    int failed_disks;
    int spare_disks;
} mdu_array_info_t;

// 磁盘信息（GET/ADD_NEW_DISK）
typedef struct mdu_disk_info_s {
    int number;             // 设备号（在超级块中的编号）
    int major;              // 块设备主设备号
    int minor;              // 块设备次设备号
    int raid_disk;          // 在阵列中的角色（slot）
    int state;              // MD_DISK_FAULTY/ACTIVE/SYNC 等
} mdu_disk_info_t;
```

**典型 mdadm 操作序列**：

```
创建 RAID5：
  mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sd{b,c,d}
      |
      v  open(/dev/md0)
         ioctl(SET_ARRAY_INFO, {level=5, raid_disks=3, chunk_size=512KB})
         ioctl(ADD_NEW_DISK, {/dev/sdb, raid_disk=0})
         ioctl(ADD_NEW_DISK, {/dev/sdc, raid_disk=1})
         ioctl(ADD_NEW_DISK, {/dev/sdd, raid_disk=2})
         ioctl(RUN_ARRAY)
            -> md_ioctl() -> do_md_run() -> raid5_run()
               分配 stripe_head 缓存池
               注册管理线程
               启动初始 resync（若需要）

需要挂起阵列的操作（md.c 8104-8116 行，md_ioctl_need_suspend()）：
  ADD_NEW_DISK、HOT_ADD_DISK、HOT_REMOVE_DISK、SET_BITMAP_FILE、SET_ARRAY_INFO
  -> mddev_suspend_and_lock(mddev)
  -> 操作完成后 mddev_unlock_and_resume(mddev)
```

**sysfs 接口**（`/sys/block/mdX/md/`）：

除 ioctl 外，MD 大量使用 sysfs 接口进行运行时控制（通过 `struct md_sysfs_entry`）：

```
/sys/block/mdX/md/
├── array_state          # active/clean/read-auto/resync/repair/inactive
├── sync_action          # 触发/查询 check/repair/resync/reshape/idle
├── sync_speed_min       # per-array 最小同步速度
├── sync_speed_max       # per-array 最大同步速度
├── sync_completed       # 当前同步进度（两个数字）
├── degraded             # 降级磁盘数
├── level                # RAID 级别
├── chunk_size           # 条带大小
├── mismatch_cnt         # check 发现的不一致扇区数
├── bitmap/location      # 位图位置（none 或 偏移）
├── bitmap/chunksize     # 位图 chunk 大小
├── consistency_policy   # none/resync/bitmap/journal/ppl
└── rd{0,1,...}/         # 每个 slot 的磁盘链接
    ├── state            # in_sync/faulty/spare/write_error/...
    └── errors           # 错误计数
```

---

## 11. /proc/mdstat 状态输出

`/proc/mdstat` 由 `md_seq_show()`（md.c 第 8832 行）实现，使用 `seq_file` 接口。

**典型输出解析**：

```
Personalities : [raid1] [raid5] [raid6]
                         ^
                         status_personalities() 输出已注册的 RAID 人格

md1 : active raid1 sdb[0] sdc[1]
      ^         ^     ^     ^
      设备名    人格  磁盘  描述符编号

      104856576 blocks super 1.2 [2/2] [UU]
                  ^           ^     ^
                  总块数   超级块  [总数/活跃数] [U=正常,_=故障]

      bitmap: 3/800 pages [12KB], 65536KB chunk
              ^   ^    ^             ^
              已用/总页 内存占用  每chunk覆盖范围

md0 : active raid5 sde[2] sdd[1] sdc[0]
      1953512448 blocks super 1.2 level 5, 512k chunk, algorithm 2 [3/3] [UUU]
                                                                   ^   ^
                                                     [raid_disks/working_disks]
      [=======>.............]  recovery = 37.0% (240809984/651837440)
       ^                         ^         ^      ^         ^
       进度条                  动作类型   百分比  当前     总量（扇区）
            finish=170.6min speed=38887K/sec
                     ^           ^
                   剩余时间    当前速度

unused devices: <none>
      ^
      status_unused() 输出未加入阵列的磁盘
```

`status_resync()`（md.c 第 8644 行）生成进度条，使用 `per_milli`（千分比）：

```c
// md.c 8723-8730
int i, x = per_milli/50, y = 20-x;
seq_printf(seq, "[");
for (i = 0; i < x; i++)
    seq_printf(seq, "=");    // 已完成部分
seq_printf(seq, ">");
for (i = 0; i < y; i++)
    seq_printf(seq, ".");    // 未完成部分
seq_printf(seq, "] ");
```

`/proc/mdstat` 支持 `poll()`（通过 `mdstat_poll()`，md.c 第 8961 行），当 `md_event_count` 原子计数变化时（`md_new_event()` 调用），`poll` 返回可读事件，允许 `mdadm --monitor` 高效地等待状态变化而非轮询。

---

## 12. sysfs 接口

MD 通过 kobject 体系将每个阵列和成员磁盘暴露到 sysfs。

**sync_action 写入**（`/sys/block/mdX/md/sync_action`）：
用户写入字符串触发对应动作，内核解析后设置 `recovery` 位并唤醒管理线程：

```
echo "check"  -> MD_RECOVERY_SYNC | MD_RECOVERY_CHECK
echo "repair" -> MD_RECOVERY_SYNC | MD_RECOVERY_REQUESTED
echo "resync" -> MD_RECOVERY_SYNC
echo "idle"   -> MD_RECOVERY_INTR（中断当前同步）
```

**consistency_policy**（write-intent 与 journal 的切换）：

```
echo "none"    -> 无写保护
echo "bitmap"  -> write-intent bitmap
echo "journal" -> journal 设备（需先配置 journal 磁盘）
echo "ppl"     -> Partial Parity Log
```

切换通过 `change_consistency_policy()`（md_personality 回调）实现，RAID5 的实现在 `raid5.c`。

---

## 13. 关键流程追踪

### 写 I/O 流程（以 RAID5 为例）

```
应用层 write()
     |
     v
通用块层 bio 提交
     |
     v
md_submit_bio()                [md.c ~431]
     |
     v
md_handle_request()            [md.c 397]
  percpu_ref_tryget_live()     // 持有 active_io 引用
  mddev->pers->make_request()  // 调用 RAID5 的 make_request
     |
     v
raid5_make_request()           [raid5.c]
  bio_split_to_limits()        // 按 chunk_sectors 对齐分割
  get_active_stripe()          // 在哈希表中查找或分配 stripe_head
     |
     | stripe_head 不存在时:
     v
  alloc_stripe()               // 从 slab_cache 分配
  init_stripe()                // 初始化各 r5dev
  insert_hash()                // 插入哈希表
     |
     v
add_stripe_bio()               // 将 bio 挂接到 stripe_head.dev[i].towrite
  md_bitmap_startwrite()       // 通知位图此区域将被写（计数器 +1）
  set STRIPE_BIT_DELAY if      // 等待位图批次写出
    bm_seq > seq_write
     |
     v
release_stripe()               // 设置 STRIPE_HANDLE，放入 handle_list
     |
     v
raid5d() / r5worker            // 工作线程循环
     |
     v
handle_stripe()                // 条带状态机
  handle_stripe_dirtying()
    -> 决定 RMW 或 RCW
    -> 发起必要的读 I/O（R5_Wantread）
     |
   读完成中断回调
     |
     v
handle_stripe() 再次被唤醒
  ops_run_prexor()             // PREXOR（旧数据 XOR）
  ops_run_reconstruct5()       // 计算新奇偶 P
     -> async_xor_offs()       // 调用 async_tx
     |
   async_tx 完成
     |
     v
handle_stripe() 写出阶段
  提交数据写和奇偶写 bio
     |
   写完成中断
     |
     v
handle_stripe_clean_event()
  返还 bio 给上层（bio->bi_end_io）
  md_bitmap_endwrite()         // 位图计数器 -1
  释放 stripe_head（引用计数归零）
```

### RAID1 故障处理流程

```
磁盘读错误
     |
     v
raid1_end_read_request()
  test_bit(R5_ReadError, ...)
     |
     v  错误次数未超限
  reschedule_retry()          // 放入 retry_list
  wake md_thread
     |
     v
raid1d()                      // RAID1 管理线程
  retry_read()
    -> 选择其他镜像盘重试
    -> 若成功，修复坏盘（写回）
     |
     v  错误次数超限
  md_error()
    set_bit(Faulty, &rdev->flags)
    mddev->pers->error_handler()
      raid1_error()
        set_bit(MD_RECOVERY_RECOVER, &mddev->recovery)
        md_wakeup_thread(mddev->thread)  // 触发恢复
```

---

## 14. 性能考量与调优

### 条带缓存大小

```
/sys/block/mdX/md/stripe_cache_size
```

`r5conf->max_nr_stripes`（默认 256，见 raid5.h `NR_STRIPES`）控制条带缓存上限。增大此值可提升随机写性能（更多条带可以合并），但消耗更多内存（每个条带 = `disks * PAGE_SIZE` 字节）。

### 预读优化（Plugging）

RAID5 使用块层的 plugging 机制（`blk_plug`）：在 `md_do_sync()` 中（md.c 第 9504 行），调用 `blk_start_plug(&plug)` 积累多个 I/O 后批量提交，减少底层磁盘的 seek 次数。

### NUMA 感知

RAID5 工作线程组按 NUMA 节点组织（`cpu_to_group() = cpu_to_node()`），条带处理在分配条带的 CPU 所在 NUMA 节点执行，避免跨节点内存访问。

### 写合并（Batch）

RAID5 支持批次写（`STRIPE_BATCH_READY`，`stripe_head->batch_list`），将多个扇区连续的条带合并为一次大写，提升顺序写性能。批次大小上限为 `MAX_STRIPE_BATCH = 8`。

### 关键参数汇总

| 参数 | 路径 | 说明 |
|------|------|------|
| 同步最小速度 | `/proc/sys/dev/raid/speed_limit_min` | 默认 1000 KB/s |
| 同步最大速度 | `/proc/sys/dev/raid/speed_limit_max` | 默认 200000 KB/s |
| 同步 I/O 深度 | `/proc/sys/dev/raid/sync_io_depth` | 默认 32 |
| 条带缓存大小 | `/sys/block/mdX/md/stripe_cache_size` | 默认 256 条带 |
| 位图 chunk 大小 | 创建时 `mdadm --bitmap-chunk=` | 默认 65536 字节 |
| 读错误限制 | `/sys/block/mdX/md/max_read_errors` | 默认 20 次 |

---

## 15. 总结

Linux MD 软件 RAID 子系统经过 20 余年迭代，形成了高度模块化的架构：

1. **核心框架**（`md.c`）提供设备管理、ioctl 接口、同步框架、位图基础设施，与具体 RAID 实现解耦。

2. **RAID 人格**（`struct md_personality`）作为插件接口，使各 RAID 级别可以独立演进。RAID0 追求极简高性能，RAID1 追求简单可靠，RAID5/6 在 `stripe_head` 状态机和 async_tx 框架下实现了复杂的奇偶计算流水线。

3. **条带缓存**是 RAID5/6 性能的核心：以 `stripe_head` 为单位缓存"整条带"，通过 `handle_stripe()` 状态机推进读-修改-写或重建-写流程，并借助 async_tx API 利用 DMA 引擎（或 SIMD 软件实现）加速 XOR/syndrome 计算。

4. **写意图位图**通过 16-bit 引用计数追踪脏 chunk，大幅缩短非正常关机后的重建范围；而 Journal/PPL 机制从根本上消除了 RAID5/6 的写洞（Write Hole）问题，以少量写放大换取崩溃一致性保证。

5. **用户态接口**包含两层：ioctl（`md_u.h` 定义的传统接口，通过 `md_ioctl()` 处理）用于配置管理，sysfs 用于运行时监控和调优，`/proc/mdstat` 提供可 poll 的人类可读状态视图。

```
关键源码文件索引：
drivers/md/md.c        - 框架核心，mddev/md_rdev 操作，ioctl，同步
drivers/md/md.h        - mddev/md_rdev/md_personality 定义
drivers/md/raid5.c     - RAID4/5/6 实现，条带状态机，async_tx
drivers/md/raid5.h     - stripe_head/r5conf/r5dev 定义
drivers/md/raid1.c     - RAID1 实现，写屏障，读均衡
drivers/md/raid1.h     - r1conf/r1bio 定义
drivers/md/raid0.c     - RAID0 实现，zone 分区
drivers/md/raid10.c    - RAID10 near/far/offset 实现
drivers/md/md-bitmap.c - 位图实现，计数器，持久化
drivers/md/raid5-cache.c - R5C journal/write-back 实现
drivers/md/raid5-ppl.c   - Partial Parity Log 实现
include/uapi/linux/raid/md_p.h - 磁盘超级块格式（v0.90/v1.x）
include/uapi/linux/raid/md_u.h - 用户态 ioctl 接口定义
```

---

## 16. 深度扩展：MD 框架内部机制

### 16.1 mddev 生命周期管理

`mddev` 的生命周期由引用计数（通过 `mddev_get()`/`mddev_put()`）和 kobject 管理。

```
创建阶段：
  mddev_alloc()                  [md.c]
    kzalloc(sizeof(*mddev))
    kobject_init(&mddev->kobj, &md_ktype)
    percpu_ref_init(&mddev->active_io)
    spin_lock_init(&mddev->lock)
    mutex_init(&mddev->reconfig_mutex)
    INIT_LIST_HEAD(&mddev->disks)
    list_add(&mddev->all_mddevs, &all_mddevs)

运行阶段（do_md_run）：
  mddev->pers->run(mddev)        // RAID 级别初始化
  mddev->pers->start(mddev)      // 启动线程
  mddev_resume(mddev)            // 解除挂起，开始接受 I/O

停止阶段（do_md_stop）：
  mddev_suspend(mddev)           // 等待所有 active_io 完成
  mddev->pers->free(mddev)       // 释放私有资源
  mddev_detach(mddev)            // 断开块设备
  kobject_put(&mddev->kobj)      // 释放 kobject（引用归零时调用 md_free）
```

**`percpu_ref` 的关键作用**（`mddev->active_io`，md.c 第 416 行）：

每个正在处理的 bio 在 `md_handle_request()` 中持有 `percpu_ref_tryget_live()` 的引用，完成后 `percpu_ref_put()`。`mddev_suspend()` 调用 `percpu_ref_kill()` 将引用计数置为"dying"状态，之后的 `tryget_live` 返回失败（bio 将被挂起等待 suspend 结束），`percpu_ref_wait_for_idle()` 等待所有已进入的 bio 完成：

```c
// md.c 397-428: md_handle_request 的核心逻辑
bool md_handle_request(struct mddev *mddev, struct bio *bio)
{
check_suspended:
    if (is_suspended(mddev, bio)) {
        // 若请求落在挂起区间内，等待 mddev->sb_wait
        for (;;) {
            prepare_to_wait(&mddev->sb_wait, &__wait, TASK_UNINTERRUPTIBLE);
            if (!is_suspended(mddev, bio)) break;
            schedule();
        }
        finish_wait(&mddev->sb_wait, &__wait);
    }
    // 持有引用（若失败则阵列已停止）
    if (!percpu_ref_tryget_live(&mddev->active_io))
        goto check_suspended;

    if (!mddev->pers->make_request(mddev, bio)) {
        percpu_ref_put(&mddev->active_io);
        goto check_suspended;
    }
    percpu_ref_put(&mddev->active_io);
    return true;
}
```

### 16.2 I/O 挂起与恢复机制

`mddev_suspend()` / `mddev_resume()` 实现了对 I/O 的精确控制，广泛用于需要原子性配置变更的操作：

```
mddev_suspend(mddev, interruptible=false)
  mutex_lock(&mddev->suspend_mutex)
  if (mddev->suspended > 0):
    // 嵌套挂起，只增计数
    suspended++
    return

  // 首次挂起：
  // 1. 让 make_request 的新 I/O 等待（通过 suspend_lo/hi 区间或 full suspend）
  percpu_ref_kill(&mddev->active_io)        // 停止接受新 I/O
  percpu_ref_wait_for_idle(&mddev->active_io) // 等待已有 I/O 完成
  mddev->suspended = 1

mddev_resume(mddev)
  WRITE_ONCE(mddev->suspended, 0)
  percpu_ref_resurrect(&mddev->active_io)   // 恢复接受 I/O
  wake_up(&mddev->sb_wait)                  // 唤醒等待的 bio
  mutex_unlock(&mddev->suspend_mutex)
```

部分操作（如热添加磁盘、reshape）不需要全量挂起，而是通过 `mddev->suspend_lo/hi`（`mddev->suspend_lo` 和 `suspend_hi` 字段）仅挂起某个扇区范围内的 I/O，允许阵列其他区域继续服务。

### 16.3 工作队列架构

MD 使用多个工作队列区分不同优先级的任务（md.c 第 86-96 行）：

```c
static struct workqueue_struct *md_wq;      // 通用 MD 任务
static struct workqueue_struct *md_misc_wq; // sync_work、del_work、event_work
```

RAID5 有自己的专用工作队列（raid5.c 第 74 行）：

```c
static struct workqueue_struct *raid5_wq;   // RAID5 条带处理工作线程
```

`r5worker_group` 的工作线程（`struct r5worker`）通过 `queue_work_on(sh->cpu, raid5_wq, &worker->work)` 绑定到特定 CPU，实现 CPU 亲和性：

```c
// raid5.h 第 503-516 行
struct r5worker {
    struct work_struct work;            // 绑定 raid5_do_work()
    struct r5worker_group *group;
    struct list_head temp_inactive_list[NR_STRIPE_HASH_LOCKS];
    bool working;                       // 是否正在执行
};

struct r5worker_group {
    struct list_head handle_list;       // 普通优先级条带队列
    struct list_head loprio_list;       // 低优先级（R5C 缓存）条带队列
    struct r5conf *conf;
    struct r5worker *workers;
    int stripes_cnt;                    // 队列中的条带数（用于唤醒决策）
};
```

`raid5_wakeup_stripe_thread()`（raid5.c 第 178 行）的唤醒策略：
- 始终唤醒 `workers[0]`（保证至少一个工作线程运行，避免竞争）
- 根据 `stripes_cnt / MAX_STRIPE_BATCH` 决定额外唤醒多少线程
- `MAX_STRIPE_BATCH = 8`，即每个额外工作线程负责约 8 个条带

### 16.4 超级块事件计数器与一致性

`events` 计数器（v1.x 超级块的 `__le64 events` 字段，mdp_superblock_1 第 408 行）是 MD 判断磁盘超级块新鲜度的核心机制：

```
事件计数器语义：
  - 每次成功的 I/O 完成（write_completion）且阵列状态有变化时递增
  - 每次阵列重配置（磁盘加入/离开）时递增
  - 每次超级块写出时递增

重组时的一致性判断（md_super_load）：
  rdev->sb_events = superblock->events

  所有设备中 sb_events 最大的为"新鲜"超级块
  sb_events < max_events - 1 的设备视为"过时"（可能丢失了某次写操作）
  sb_events < max_events - 2 的设备被标记为 Faulty

  特例：带有位图的阵列允许 sb_events 差值更大
  （因为位图可以指导增量重同步）
```

超级块写出时序（md.c 中 `md_update_sb()`）：

```
md_update_sb(mddev, force)
  1. 增加 events 计数（若 !force，至少增加 2）
  2. 标记 MD_SB_CHANGE_DEVS（设备变更）或 MD_SB_CHANGE_CLEAN（状态变更）
  3. 对每个 rdev 调用 superblock_operations->sync_super()
     -> 将内存中的超级块写入各磁盘
  4. 若 mddev->safemode，延迟后将阵列设为 clean 状态
```

---

## 17. RAID 级别深度对比

### 17.1 RAID0 zone 划分算法

`create_strip_zones()`（raid0.c 第 65 行）处理不等大磁盘的分区逻辑：

```
示例：3块磁盘，大小分别为 100G / 80G / 60G，chunk=64KB

排序后：60G, 80G, 100G（按大小升序，每个 zone 由最小盘决定）

Zone 0: 3 块磁盘，每盘贡献 60G
         总容量 = 3 * 60G = 180G
         zone_end = 180G / 512 (扇区)

Zone 1: 2 块磁盘（60G 盘已用完），每盘贡献 20G（80G - 60G）
         总容量 = 2 * 20G = 40G
         zone_end = 220G / 512

Zone 2: 1 块磁盘（80G 盘也用完），贡献 20G（100G - 80G）
         总容量 = 1 * 20G = 20G
         zone_end = 240G / 512

总 RAID0 容量 = 60G * 3 + 20G * 2 + 20G * 1 = 240G（实际就是三盘之和）

地址映射：
  逻辑扇区 s 在 zone_end[k-1] <= s < zone_end[k] 的 zone k 内
  设备偏移 = strip_zone[k].dev_start + (s - zone_start) / nb_dev
  目标磁盘 = ((s - zone_start) / chunk_sectors) % nb_dev
```

实际代码逻辑（raid0.c 第 65-200 行 `create_strip_zones`）：
1. 所有磁盘按 `sectors` 降序排列
2. 逐步"切割"最小磁盘，形成等大区段
3. 每个区段构成一个 zone，`nb_dev` 为该 zone 参与的磁盘数
4. `devlist[]` 数组按 zone 索引存储各 zone 对应的 rdev 指针

### 17.2 RAID1 读均衡与 WriteMostly 详解

`read_balance()` 函数（raid1.c）实现多策略读均衡：

```
读均衡决策树：

  候选磁盘 = 所有 In_sync && !Faulty && !WriteMostly 的磁盘
  （如果所有磁盘都是 WriteMostly，则取消限制）

  对 HDD（旋转磁盘）：
    +--> 计算各磁盘的"当前磁头位置"与请求扇区的距离
    |    distance = |rdev->next_seq_sect - sector|
    |
    +--> 选择距离最小的磁盘（局部性最优）
    |
    +--> 若有磁盘刚好在请求扇区附近（distance < 4 * chunk_sectors）
         则直接选择，避免不必要的磁头移动

  对 SSD（Nonrot 标志）：
    使用轮询（round-robin）策略，均摊每个磁盘的负载

  特殊情况：
    +--> 若有正在重建的磁盘（Replacement flag），
    |    优先读替换磁盘（加速数据迁移）
    |
    +--> 若只有 WriteMostly 磁盘可用，选负载最轻的一个
```

**Write-Behind 的内部实现**（raid1.c 第 1219 行 `alloc_behind_master_bio()`）：

当目标磁盘有 `WriteMostly` 标志时，RAID1 为该盘分配独立的 `behind_bio`，复制 bio 数据到私有缓冲区，然后异步提交。非 WriteMostly 盘全部完成时向上层报告成功，WriteMostly 盘的写操作在后台继续进行。这允许使用低速远程磁盘（如 NFS 挂载的镜像）作为异步副本。

关键约束：`bitmap_info.max_write_behind` 限制同时在途的 write-behind bio 数量，防止内存耗尽。超过限制时 `alloc_behind_master_bio()` 会等待 `mddev->bitmap->behind_wait`。

### 17.3 RAID5 RMW vs RCW 决策算法

`handle_stripe_dirtying()`（raid5.c 第 4099 行）实现 RMW/RCW 策略选择：

```c
// 核心决策逻辑（简化）
int rmw = 0, rcw = 0;

for (i = disks; i--; ) {
    dev = &sh->dev[i];

    // 计算 RMW 代价：需要读取几块磁盘（含 P/Q）
    if (需要读此磁盘来执行 RMW) {
        if (dev->In_sync) rmw++;
        else rmw += 2*disks;  // 故障盘：无法读，代价极大
    }

    // 计算 RCW 代价：需要读取几块磁盘（不含要写的数据盘）
    if (需要读此磁盘来执行 RCW) {
        if (dev->In_sync) rcw++;
        else rcw += 2*disks;
    }
}

// 强制 RCW 的特殊情况：
if (conf->rmw_level == PARITY_DISABLE_RMW || 阵列正在 resync 中)
    → 强制 RCW (rmw=2, rcw=1)

// 决策：
if (rmw < rcw || (rmw == rcw && conf->rmw_level == PARITY_PREFER_RMW))
    → 执行 RMW
else
    → 执行 RCW
```

**强制 RCW 的情形**（raid5.c 第 4115 行）：
当 `resync_offset < MaxSector && sh->sector >= resync_offset` 时，即阵列在 resync 过程中且条带位于未同步区域，必须使用 RCW 以确保奇偶一致性（即使出现磁盘故障，RCW 生成的奇偶也可用于正确重建）。

**PARITY_ENABLE_RMW 与 PARITY_DISABLE_RMW 的配置**（raid5.c 第 7636 行）：

```c
// RAID6 的 RMW 需要硬件支持 xor_syndrome（双奇偶更新）
if (conf->level == 6) {
    if (raid6_call.xor_syndrome)
        conf->rmw_level = PARITY_ENABLE_RMW;   // 硬件支持
    else
        conf->rmw_level = PARITY_DISABLE_RMW;  // 纯软件：禁用 RMW
} else {
    conf->rmw_level = PARITY_ENABLE_RMW;  // RAID5 始终启用 RMW
}
```

### 17.4 RAID6 双奇偶校验：GF(2^8) 有限域

RAID6 使用两个奇偶校验盘：
- **P**：与 RAID5 相同，所有数据块的 XOR
- **Q**：使用 Reed-Solomon 编码（GF(2^8) 有限域乘法）

有限域运算的数学基础（`include/linux/raid/pq.h`）：

```
GF(2^8) 域：
  - 基础多项式：x^8 + x^4 + x^3 + x^2 + 1 (0x11d)
  - 乘法元素 g = 0x02（本原元）
  - 对数/反对数表用于将乘法转换为加法：
    gfmul(a, b) = gfexp[gflog[a] + gflog[b]]

Q 的计算：
  Q = g^0 * D[0] XOR g^1 * D[1] XOR g^2 * D[2] XOR ... XOR g^(n-1) * D[n-1]

  其中 g^i * D[j] 是 GF(2^8) 中的标量乘法（等价于字节级的线性变换）

从 P 和 Q 恢复两个损失块（D[x] 和 D[y]）：
  联立方程组：
    P'(缺失 D[x] 和 D[y]) = P XOR D[x] XOR D[y]
    Q'(缺失 D[x] 和 D[y]) = Q XOR g^x*D[x] XOR g^y*D[y]

  解方程：
    D[x] = (Q' XOR g^y * P') / (g^x + g^y)  (GF 域除法)
    D[y] = P' XOR D[x]
```

硬件加速：`lib/raid6/` 目录提供针对 x86 SSE2/SSSE3/AVX2/AVX512、ARM NEON 等的 GF(2^8) 乘法优化实现，通过 `raid6_call` 函数指针在运行时选择最佳实现（`raid6_select_algo()`）。

### 17.5 RAID10 near/far/offset 布局深入

RAID10 的几何布局由 `layout` 字段编码（raid10.c 第 29-68 行）：

```
layout 字段编码：
  bits 0-7:  near_copies
  bits 8-15: far_copies
  bit 16:    far_offset  (使用偏移模式代替远距离模式)
  bit 17:    use_far_sets (将磁盘分组，避免同组内多次故障)
  bit 18:    use_far_sets_bugfixed

near_copies=2, far_copies=1:   标准 RAID10（layout = 0x0102）
near_copies=1, far_copies=2:   RAID10 far 模式（layout = 0x0201）
near_copies=1, far_copies=2, far_offset=1: RAID10 offset 模式（layout = 0x10201）
```

**near 模式数据分布**（4 盘，near_copies=2）：

```
条带 0 (chunk=C):
  disk0: C0    disk1: C0    disk2: C1    disk3: C1
条带 1:
  disk0: C2    disk1: C2    disk2: C3    disk3: C3
...

读时：C0 可以从 disk0 或 disk1 读取，
      磁头位置接近的优先（局部性原理）
```

**far 模式**（4 盘，far_copies=2）：

```
上半部分（offset 0）：          下半部分（offset stride）：
  disk0: A   disk1: B            disk0: C   disk1: D
  disk2: C   disk3: D            disk2: A   disk3: B

stride = dev_sectors / far_copies

读 A：可以从 disk0(上) 或 disk2(下) 读，两者磁头位置差距大，
      适合顺序读时利用两个读头并行
```

---

## 18. RAID5 条带缓存深度分析

### 18.1 stripe_head_state：每次 handle 的瞬态

`struct stripe_head_state`（raid5.h 第 277-297 行）是 `handle_stripe()` 在每次调用时在栈上分配的临时状态，汇总 stripe_head 当前所有 dev 的状态：

```c
struct stripe_head_state {
    int syncing;        // 是否在执行 resync/recovery
    int expanding;      // 是否正在 reshape expand
    int expanded;       // reshape expand 是否已完成
    int replacing;      // 是否在替换磁盘

    // 汇总计数
    int locked;         // 当前 LOCKED（正在 I/O）的磁盘数
    int uptodate;       // 当前 UPTODATE 的磁盘数
    int to_read;        // 待读的磁盘数
    int to_write;       // 待写的磁盘数
    int failed;         // 故障磁盘数
    int written;        // 已提交写的磁盘数
    int to_fill;        // 需要 biofill 的磁盘数
    int compute;        // 需要 XOR 计算的磁盘数
    int req_compute;    // 请求了 compute 的数量
    int non_overwrite;  // 非完整覆盖写的数量
    int injournal;      // 已在 journal 中的磁盘数
    int just_cached;    // 刚写入 R5C cache 的数量

    int failed_num[2];  // 最多两个故障磁盘的索引（RAID6 需要）
    int p_failed;       // P 盘是否故障
    int q_failed;       // Q 盘是否故障

    int dec_preread_active;  // 是否需要减少 preread 计数
    unsigned long ops_request; // 本次需要执行的 async_tx 操作集合

    struct md_rdev *blocked_rdev; // 被阻塞的 rdev（坏块检查）
    int handle_bad_blocks;
    int log_failed;       // journal/PPL 写失败
    int waiting_extra_page; // 等待额外内存页（prexor 用）
};
```

`handle_stripe()` 的工作流程可以简化为：

```
handle_stripe(sh):
  1. 设置 STRIPE_ACTIVE（防止并发处理）
  2. 清除 STRIPE_HANDLE
  3. 初始化 stripe_head_state s
  4. 锁住 stripe_lock，扫描所有 dev，填充 s 的各计数字段
  5. 分发处理：
     a. 若有完成的读（R5_UPTODATE && !LOCKED）-> handle_stripe_fill()
     b. 若有写请求（dev->towrite）-> handle_stripe_dirtying()
     c. 若有完成的写（dev->written）-> handle_stripe_clean_event()
     d. 若需要 check（STRIPE_SYNC_REQUESTED）-> handle_parity_checks5/6()
  6. 若有 async_tx 操作请求（s.ops_request != 0）-> raid5_run_ops()
  7. 清除 STRIPE_ACTIVE
```

### 18.2 条带引用计数协议

`stripe_head->count`（原子计数）遵循严格协议（raid5.h 注释，第 97-128 行）：

```
计数规则：
  count > 0：条带不在任何链表上（active 状态）
  count == 0 && STRIPE_HANDLE：条带在 handle_list
  count == 0 && !STRIPE_HANDLE：条带在 inactive_list

引用获取（get_active_stripe）：
  1. 若在哈希表中找到：lock_device -> if (!count++) unlink from list
  2. 若在 inactive_list：alloc_stripe -> init -> hash_stripe

引用释放（release_stripe / do_release_stripe）：
  if (--count == 0) {
      if (STRIPE_HANDLE):
          -> 放入 handle_list / delayed_list / bitmap_list
      else:
          -> 放入 inactive_list（或 R5C 缓存列表）
  }
```

引用计数的持有者包括：
- `make_request()` 中持有（add_stripe_bio 之前）
- `handle_stripe()` 执行期间
- 每个活跃的 `r5dev->req` bio（读/写 I/O 期间）
- `async_tx` 操作期间（`atomic_inc(&sh->count)` 在 ops_run_* 中）

### 18.3 条带批处理（Batch）机制

RAID5 的批处理（Batch）机制将多个连续扇区的条带合并处理，减少奇偶计算次数：

```
批处理条件（raid5.c）：
  1. 条带扇区连续（sector == prev_sh->sector + STRIPE_SECTORS）
  2. 都有 STRIPE_FULL_WRITE（全覆盖写）
  3. 奇偶盘位置相同（pd_idx 相同）
  4. 批次大小不超过 MAX_STRIPE_BATCH = 8

batch_head 与 batch_list：
  sh->batch_head = 批次中第一个条带
  sh->batch_list = 链接所有批次成员

批处理写时的优化：
  仅为 batch_head 计算一次奇偶（所有成员共用一次 ops_run_reconstruct）
  写出时所有条带并发提交（减少磁盘队列深度）
```

批处理对顺序写性能的影响显著：8 个连续条带批处理将奇偶计算次数从 8 次减少到 1 次，同时减少了位图操作和锁竞争。

`stripe_head->overwrite_disks`（raid5.h 第 216 行）记录批次中完全覆盖写的磁盘数，达到 `(disks - conf->max_degraded)` 时可设置 `STRIPE_FULL_WRITE` 标志。

### 18.4 preread 优化与 plugging 机制

RAID5 的 plugging 机制（raid5.h 注释第 435-457 行）推迟部分 I/O 以积累更多写请求：

```
延迟条件（STRIPE_DELAYED）：
  bio 到达时，若无法立即开始预读（PREREAD_ACTIVE 未设置），
  将条带放入 delayed_list，等待 unplug 触发

PREREAD_ACTIVE 计数（conf->preread_active_stripes）：
  - 当条带从 delayed_list 移入 handle_list 时，设置 PREREAD_ACTIVE 并增计数
  - 计数 < IO_THRESHOLD (=1) 时，批量将 delayed_list 的条带移入 handle_list

plugging 时机：
  raid5_make_request() 中检测到块层 plug 激活时，
  设置 STRIPE_DELAYED，推迟到 unplug 时批量处理
  这给后续 bio 机会与同一条带聚合，减少 RMW 次数
```

`bypass_threshold`（`r5conf->bypass_threshold`，默认 `BYPASS_THRESHOLD=1`）控制"跳过预读"的次数。当阵列负载很高时，`bypass_count` 累积，允许跳过 plugging 直接处理。

### 18.5 NUMA 感知工作线程调度

`raid5_wakeup_stripe_thread()`（raid5.c 第 178 行）的详细调度逻辑：

```c
static void raid5_wakeup_stripe_thread(struct stripe_head *sh)
{
    struct r5conf *conf = sh->raid_conf;
    struct r5worker_group *group;
    int thread_cnt;
    int i, cpu = sh->cpu;

    // 若原 CPU 下线，选任意在线 CPU
    if (!cpu_online(cpu)) {
        cpu = cpumask_any(cpu_online_mask);
        sh->cpu = cpu;
    }

    // 将条带放入对应 NUMA 节点的工作线程组队列
    if (list_empty(&sh->lru)) {
        group = conf->worker_groups + cpu_to_group(cpu);
        if (stripe_is_lowprio(sh))
            list_add_tail(&sh->lru, &group->loprio_list);  // R5C 缓存条带
        else
            list_add_tail(&sh->lru, &group->handle_list);  // 普通条带
        group->stripes_cnt++;
        sh->group = group;
    }

    // 无工作线程时，唤醒 raid5d（单线程模式）
    if (conf->worker_cnt_per_group == 0) {
        md_wakeup_thread(conf->mddev->thread);
        return;
    }

    // 始终唤醒 worker[0]
    group->workers[0].working = true;
    queue_work_on(sh->cpu, raid5_wq, &group->workers[0].work);

    // 按负载决定额外唤醒的工作线程数
    thread_cnt = group->stripes_cnt / MAX_STRIPE_BATCH - 1;
    for (i = 1; i < conf->worker_cnt_per_group && thread_cnt > 0; i++) {
        if (!group->workers[i].working) {
            group->workers[i].working = true;
            queue_work_on(sh->cpu, raid5_wq, &group->workers[i].work);
            thread_cnt--;
        }
    }
}
```

工作线程数由 `worker_cnt_per_group` 控制（可通过 sysfs `group_thread_cnt` 调整），0 表示使用单 `raid5d` 线程（降低并发度，适合低负载场景）。

---

## 19. RAID5 Reshape（变形）深度分析

### 19.1 reshape 进度追踪

RAID5 的 reshape 允许在线更改磁盘数量、chunk 大小或布局算法。进度通过两个指针追踪（raid5.h 第 587-609 行）：

```
conf->reshape_progress  - reshape 的领先边
  delta_disks > 0 时：下一个待处理扇区（正向推进）
  delta_disks < 0 时：上一个完成扇区（反向推进）

conf->reshape_safe      - reshape 的保守安全边
  在 reshape_progress 之前，所有 reshape 已完成

conf->reshape_checkpoint - 上次持久化进度到超级块的时间（jiffies）
```

超级块中的 reshape 状态（v1.x superblock `feature_map` bit 4）：

```c
// md_p.h 中 feature_map 位定义（第 262-273 行）
#define MD_FEATURE_RESHAPE_ACTIVE     4  // reshape 正在进行
#define MD_FEATURE_RESHAPE_BACKWARDS  8  // reshape 反向进行（缩减磁盘）
```

**reshape 时的特殊超级块字段**（在 reshape 期间有效）：

```c
// mdp_superblock_1 中 reshape 专用字段
__le32  new_level;              // reshape 目标级别
__le64  reshape_position;       // 当前进度
__le32  delta_disks;            // 磁盘数变化（正=增加，负=减少）
__le32  new_layout;             // 新布局算法
__le32  new_chunk;              // 新 chunk 大小
__le32  new_raid_disks;         // 新磁盘数
```

### 19.2 reshape 区域与 I/O 路由

reshape 过程中，阵列同时存在"旧布局"和"新布局"两个区域，I/O 需要路由到正确的区域：

```
reshape 区域划分（raid5.c 第 5865-5898 行）：

enum reshape_loc {
    LOC_NO_RESHAPE,         // 无 reshape
    LOC_AHEAD_OF_RESHAPE,   // 在 reshape 领先边之前（旧布局区域）
    LOC_INSIDE_RESHAPE,     // 在 reshape_safe 和 reshape_progress 之间
    LOC_BEHIND_RESHAPE,     // 在 reshape_safe 之后（已完成，新布局）
};

I/O 路由策略：
  LOC_AHEAD_OF_RESHAPE：使用 previous=1 参数（旧磁盘数、旧 chunk 等）
  LOC_INSIDE_RESHAPE：等待（阻塞，直到该扇区 reshape 完成）
  LOC_BEHIND_RESHAPE：使用 previous=0 参数（新配置）
```

`get_reshape_loc()` 函数（raid5.c 第 5872 行）通过比较逻辑扇区与 `reshape_progress`/`reshape_safe` 的位置关系确定路由类别。这需要在 `conf->device_lock` 保护下读取，因为在 32 位平台上 64 位 `reshape_progress` 的读写不是原子的。

### 19.3 RAID5 到 RAID6 的在线升级

RAID5 可以在不停机的情况下升级为 RAID6（增加一个 Q 奇偶盘），实现于 `raid5_takeover_raid6()`（raid5.c 第 8888 行）：

```c
// raid5.c 第 8888-8924 行（简化）
static void *raid5_takeover_raid6(struct mddev *mddev)
{
    int new_layout;

    // 映射布局算法：保持相同的数据布局
    switch(mddev->layout) {
    case ALGORITHM_LEFT_ASYMMETRIC:
        new_layout = ALGORITHM_LEFT_ASYMMETRIC_6;   break;
    case ALGORITHM_RIGHT_ASYMMETRIC:
        new_layout = ALGORITHM_RIGHT_ASYMMETRIC_6;  break;
    case ALGORITHM_LEFT_SYMMETRIC:
        new_layout = ALGORITHM_LEFT_SYMMETRIC_6;    break;
    case ALGORITHM_RIGHT_SYMMETRIC:
        new_layout = ALGORITHM_RIGHT_SYMMETRIC_6;   break;
    // ...
    }

    mddev->new_level = 6;
    mddev->new_layout = new_layout;
    mddev->delta_disks = 1;       // 增加一块盘
    mddev->raid_disks += 1;
    return setup_conf(mddev);     // 重新初始化 r5conf
}
```

升级流程：
1. 添加新磁盘（作为 Q 盘的位置）
2. 触发 `check_reshape()` → `start_reshape()`
3. reshape 过程读取旧条带，计算 Q，写入新条带布局
4. `finish_reshape()` 更新阵列元数据为 RAID6 配置

---

## 20. Journal 日志设备深度分析

### 20.1 r5l_log 结构与循环日志

定义于 `drivers/md/raid5-cache.c` 第 82-155 行，journal 设备以循环日志方式管理：

```c
struct r5l_log {
    struct md_rdev *rdev;       // journal 设备

    u32 uuid_checksum;          // 阵列 UUID 的 CRC32c（用于识别 journal 归属）

    sector_t device_size;       // journal 设备大小（对齐到 BLOCK_SECTORS）
    sector_t max_free_space;    // 触发回收的阈值
                                // = min(device_size / 4, 10G)

    sector_t last_checkpoint;   // 日志尾部（恢复扫描起点）
    u64      last_cp_seq;       // 尾部序列号

    sector_t log_start;         // 日志头部（新数据追加位置）
    u64      seq;               // 头部序列号（单调递增）

    sector_t next_checkpoint;   // 下一个检查点位置

    // I/O 单元管理（raid5-cache.c 第 101-155 行）
    struct mutex         io_mutex;      // 保护 current_io
    struct r5l_io_unit  *current_io;    // 当前接受新数据的 io_unit

    spinlock_t           io_list_lock;
    struct list_head     running_ios;   // 正在写入 journal 的 io_units
    struct list_head     io_end_ios;    // 已写完 journal 但未写 RAID 的 io_units
    struct list_head     flushing_ios;  // 等待 journal 设备 flush 的 io_units
    struct list_head     finished_ios;  // 已在 journal 中稳定的 io_units

    // R5C write-back 专用
    enum r5c_journal_mode r5c_journal_mode;
    struct list_head      stripe_in_journal_list; // journal 中所有条带
    atomic_t              stripe_in_journal_count;
};
```

**循环日志空间管理**：

```
journal 设备物理布局：
+-----------+------------------+------------------+
| last_checkpoint              | log_start        |
|  (尾，回收起点)              | (头，新数据追加) |
+-----------+------------------+------------------+
 <----- 已使用 ---------------><--空闲区域------->

空间回收由 r5l_reclaim_thread（md_thread）执行：
  - 定期唤醒（R5C_RECLAIM_WAKEUP_INTERVAL = 30 * HZ）
  - 当空闲空间 < max_free_space 时触发
  - 将 io_units 从 finished_ios 转为可回收，推进 last_checkpoint
```

### 20.2 r5l_io_unit 状态机

每个 `r5l_io_unit`（raid5-cache.c 第 209-248 行）代表一次完整的 journal 写操作：

```
r5l_io_unit 状态转换：

IO_UNIT_RUNNING (0)
  接受来自 stripe_head 的写请求
  当满了或超时后关闭 -> IO_UNIT_IO_START

IO_UNIT_IO_START (1)
  开始将 meta_page + 数据页写入 journal 设备
  写完成后 -> IO_UNIT_IO_END

IO_UNIT_IO_END (2)
  journal 写成功，开始将数据写入 RAID 磁盘
  所有条带数据写入 RAID 后 -> IO_UNIT_STRIPE_END

IO_UNIT_STRIPE_END (3)
  RAID 磁盘写完，io_unit 可以被回收（space 归还 journal）

状态流转与 I/O 完成回调：
  r5l_io_unit_bio_endio()  // journal bio 完成
    -> IO_UNIT_IO_END
    -> 释放等待的 stripe_head
  r5l_stripe_write_finished() // RAID 写完成
    -> IO_UNIT_STRIPE_END
    -> 回收 journal 空间
```

**io_unit 中的 flush 处理**：

当条带写请求包含 `REQ_PREFLUSH` 标志（FUA 写）时，`io_unit->has_flush = 1`，需要在写 journal 之前先 flush journal 设备的写缓存，确保崩溃后可以从 journal 恢复。这保证了 POSIX 语义中 `fsync()` 的正确性。

### 20.3 Write-Back 模式下的 big_stripe_tree

Write-Back 模式引入了一个特殊优化问题：当读请求到来时，如果目标 chunk 的数据还在 journal 中（尚未写入 RAID 磁盘），chunk-aligned 直接读（`chunk_aligned_read`）会读到错误的旧数据。

解决方案（raid5-cache.c 第 157-200 行）：使用一个 radix tree (`big_stripe_tree`) 追踪哪些 chunk 的数据还在 write-back cache 中：

```c
// 每个 chunk 可能包含多个 stripe，big_stripe 是 chunk 的粒度
// big_stripe_tree 的 key = chunk index
// big_stripe_tree 的 value = 该 chunk 中处于 R5C cache 的 stripe 数量

// chunk_aligned_read() 调用 r5c_big_stripe_cached() 检查：
static bool r5c_big_stripe_cached(struct r5conf *conf, sector_t sect)
{
    sector_t tree_index = r5c_tree_index(conf, sect);
    // 若 tree_index 在 radix tree 中存在，则该 chunk 有数据在缓存中
    // -> 阻止 chunk_aligned_read，改用 stripe 级别的读（可以正确处理缓存）
}
```

### 20.4 日志恢复流程

系统重启后，`r5l_recovery_log()`（raid5-cache.c）执行 journal 恢复：

```
journal 恢复步骤：

1. 从 last_checkpoint 开始扫描 journal 设备
   读取每个 meta block（包含 seq、校验和、条带列表）
   验证 uuid_checksum 和 block 校验和

2. 过滤有效记录：
   - seq > last_cp_seq 的记录是需要重放的
   - 损坏的记录（校验和不匹配）停止扫描

3. 按顺序重放每个条带写：
   - 从 journal 读取数据
   - 重新计算奇偶（或从 journal 直接读取奇偶）
   - 写入 RAID 磁盘

4. 重放完成后，更新 last_checkpoint = log_start（清空 journal）

5. 启动正常 I/O
```

---

## 21. PPL 深度分析

### 21.1 ppl_conf 与 ppl_log 结构

`ppl_conf`（raid5-ppl.c 第 87-103 行）管理整个 PPL 配置：

```c
struct ppl_conf {
    struct mddev *mddev;

    struct ppl_log *child_logs;  // 每个 RAID 磁盘对应一个 ppl_log
    int count;                   // = conf->raid_disks

    int block_size;              // 逻辑块大小（用于 ppl_header_entry 的 data_sector）
    u32 signature;               // 阵列 UUID 的哈希（用于识别 PPL）
    atomic64_t seq;              // 全局写序列号

    struct kmem_cache *io_kc;
    mempool_t io_pool;
    struct bio_set bs;
    struct bio_set flush_bs;
    int max_io_size;             // PPL 写的最大 io_unit 大小

    int entry_space;             // ppl_header 中可用的 entry 空间
};
```

每个 `ppl_log` 对应一块 RAID 磁盘的 PPL 区域（通常在数据磁盘末尾紧跟超级块之后），独立管理该盘的部分奇偶日志。

### 21.2 PPL 头部格式

PPL 的磁盘格式（raid5-ppl.c 第 17-83 行注释）：

```
PPL 磁盘布局：
+---------------------------+
|  ppl_header (4KB)         |
|  +-----------------------+|
|  | signature (4B)        ||  阵列 UUID 哈希
|  | padding (12B)         ||
|  | checksum (4B)         ||  头部 CRC32c
|  | generation (8B)       ||  单调递增序号
|  | size (4B)             ||  此 PPL 的数据大小
|  | entry_count (2B)      ||  条目数量
|  +-----------------------+|
|  | entry[0]              ||
|  |   data_sector (8B)    ||  对应的 RAID 数据起始扇区
|  |   parity_disk (4B)    ||  奇偶盘索引
|  |   data_size (4B)      ||  数据大小
|  |   pp_size (4B)        ||  部分奇偶大小（0=全覆盖写）
|  |   checksum (4B)       ||  此条目的部分奇偶 CRC32c
|  +-----------------------+|
|  | entry[1] ... entry[N] ||
+---------------------------+
|  PP data for entry[0]     |  部分奇偶数据（连续存储）
|  PP data for entry[1]     |
|  ...                      |
+---------------------------+
```

**PPL 空间大小限制**（raid5-ppl.c 第 85 行）：

```c
#define PPL_SPACE_SIZE (128 * 1024)  // 每个磁盘的 PPL 空间 = 128KB
```

### 21.3 PPL io_unit 聚合

PPL 将多个条带的部分奇偶聚合到一个 `ppl_io_unit` 中批量写出：

```
聚合条件（ppl_log_stripe，raid5-ppl.c）：
  若新条带与 io_unit 最后一个 entry 满足以下条件，可追加到同一 entry：
  1. 相邻的 stripe_head（sector 连续）
  2. 写入相同的数据磁盘集合（同一奇偶列）
  3. 未超过 entry 的最大大小

  否则新建一个 entry

提交时序：
  1. ppl_submit_iounit() 计算头部 checksum，提交 bio
     bio 包含：header_page + 各 stripe_head 的 ppl_page
  2. PPL 写完成后，释放 stripe_head 继续 RAID 写
  3. RAID 写完成后，io_unit 释放，PPL 空间可复用

PPL 写与 RAID 写的严格顺序：
  RAID 磁盘写必须在 PPL 写完成后才能开始
  （通过 stripe_head 的 STRIPE_LOG_TRAPPED 标志控制）
```

---

## 22. 故障处理与热替换

### 22.1 坏块记录（Bad Blocks）

MD 通过 `struct badblocks`（定义于 `include/linux/badblocks.h`）追踪每个 rdev 的坏块：

```c
// md.h 第 300-321 行
static inline int is_badblock(struct md_rdev *rdev, sector_t s, sector_t sectors,
                              sector_t *first_bad, sector_t *bad_sectors)
{
    if (unlikely(rdev->badblocks.count)) {
        int rv = badblocks_check(&rdev->badblocks,
                                 rdev->data_offset + s,
                                 sectors,
                                 first_bad, bad_sectors);
        if (rv)
            *first_bad -= rdev->data_offset;
        return rv;
    }
    return 0;
}
```

坏块记录的持久化：v1.x 超级块通过 `bblog_shift/bblog_size/bblog_offset` 字段在磁盘上保留坏块日志区域（通常为 512 字节，记录最多 256 个坏块段）。

**坏块处理流程（RAID5）**：

```
读操作遇到坏块：
  is_badblock() 返回 true
  -> R5_ReadError 标志
  -> 使用奇偶重建（compute）代替读取
  -> 如果 compute 成功，写回修复（将正确数据写入坏块扇区）
  -> 若写回成功，从 badblocks 移除该记录（rdev_clear_badblocks）

写操作遇到坏块：
  write_bio 完成时 bi_status != 0
  -> R5_WriteError 标志
  -> 记录坏块（rdev_set_badblocks）
  -> 后续读该扇区时走 compute 路径
```

### 22.2 ReadError 与写回修复

`read_errors` 计数器（`md_rdev->read_errors`）追踪连续读错误。当超过 `MD_DEFAULT_MAX_CORRECTED_READ_ERRORS = 20` 次时（md.c 第 109 行），触发磁盘 Faulty 处理。

每小时若无读错误，计数器减半（指数衰减，防止偶发错误导致误判）：

```c
// md.c（md_error 附近逻辑）：
// 每 3600 秒，read_errors >>= 1（若无新错误）
// read_errors > max_corrected_read_errors → md_error(mddev, rdev)
```

**RAID1 的读修复**（raid1.c `raid1d()` 中的 `fix_read_error()`）：

```
1. 从其他镜像盘读取相同扇区
2. 若读取成功：
   a. 将正确数据写回故障盘
   b. 若写回成功：corrected_errors++
   c. 清除坏块记录
3. 若所有其他盘也读失败：
   向上层返回 I/O 错误
```

### 22.3 WantReplacement 与热替换流程

当磁盘出现 `WriteErrorSeen` 后，RAID1/RAID10 会设置 `WantReplacement` 标志，提示系统需要替换该盘（raid10.c 第 486 行）：

```
热替换完整流程：

1. 用户添加新磁盘作为 spare:
   mdadm --add /dev/md0 /dev/sde
   -> ioctl(ADD_NEW_DISK) -> md_add_new_disk()
   -> rdev->raid_disk = -1 (spare)

2. MD 发现 WantReplacement 的磁盘，自动配对:
   remove_and_add_spares()  [md.c]
   -> spare->raid_disk = target->raid_disk
   -> set_bit(Replacement, &spare->flags)
   -> MD_RECOVERY_RECOVER 触发 recovery

3. Recovery 阶段:
   sync_request() 将数据从旧盘复制到新盘
   对 RAID5：通过读旧盘 + 奇偶重建写入新盘

4. 替换完成（spare_active）:
   clear_bit(Replacement, &spare->flags)
   set_bit(In_sync, &spare->flags)
   旧盘标记为 Faulty 并逐出

5. 更新超级块
```

RAID10 中还有 `double-replace` 逻辑，允许同时替换多块磁盘（在不同的 mirror 组中），通过 `r10bio->devs[].repl_bio` 向替换盘同时写入。

### 22.4 FailFast 模式

`FailFast` 标志（md.h 第 283 行）允许对某块磁盘使用 `REQ_FAILFAST_DEV | REQ_FAILFAST_TRANSPORT` 标志，遇到错误时立即报错而不重试（适合有冗余的阵列，避免超时拖慢整体）：

```
FailFast 适用场景：
  - RAID1/RAID10 中有多个副本时，某盘失败立即切换到另一盘
  - 避免因一块坏盘的超时重试（默认 30 秒）拖慢整个阵列

LastDev 保护（md.h 第 289 行）：
  若某 rdev 是阵列中最后一块工作的磁盘（LastDev 标志），
  禁止 FailFast（即使设置了 FailFast），因为此时没有其他副本可用
```

---

## 23. MD 超级块版本详细对比

### 23.1 v0.90 与 v1.x 的本质区别

| 特性 | v0.90 | v1.x |
|------|-------|------|
| 存储位置 | 仅在磁盘末尾 | 可在头部(v1.0/v1.1)或尾部(v1.2) |
| 磁盘数上限 | 27 块 | 无实际上限（dev_roles 动态数组） |
| UUID | 4×32bit | 128bit（标准 UUID 格式） |
| 事件计数 | 32bit（events_hi/lo 各 16bit） | 64bit |
| 坏块日志 | 不支持 | 支持（bblog_shift/size/offset） |
| PPL 支持 | 不支持 | feature_map bit5 |
| journal | 不支持 | dev_roles = 0xfffd 标记 |
| reshape 状态 | 不支持 | feature_map bit4 |
| 子名 | 不支持 | set_name[32] |
| 字节序 | 主机序（已废弃） | 小端序 |

### 23.2 v1.0 / v1.1 / v1.2 布局差异

v1.x 三个子版本仅在超级块存放位置上有差异（md_p.h 注释）：

```
v1.0: 超级块放在磁盘末尾（与 v0.90 位置相同，但格式不同）
      super_offset = (device_size - SB_SECTORS) & ~(4096/512 - 1)
      data_offset = 0 (数据从头开始)

v1.1: 超级块放在磁盘开头（偏移 8 个扇区 = 4KB 后，前面留给 MBR 等）
      super_offset = 8
      data_offset  = 264 (位图紧跟超级块之后)

v1.2: 超级块放在磁盘开头（偏移 0 扇区）
      super_offset = 0
      data_offset  = 2048 (1MB 对齐，适合现代磁盘)

使用建议：
  v1.2 是最常用的版本，1MB 对齐对 SSD 和 HDD 都有性能优势
  v1.0 用于从 v0.90 迁移
  v1.1 用于需要前 8 扇区特殊用途的场景
```

### 23.3 feature_map 特性位详解

v1.x 超级块的 `feature_map` 字段（md_p.h 第 262-280 行）记录阵列启用的高级特性：

```c
// md_p.h 中 feature_map 的各位含义
#define MD_FEATURE_BITMAP_OFFSET        1   // bitmap 内嵌，bitmap_offset 有效
#define MD_FEATURE_RECOVERY_OFFSET      2   // recovery_offset 有效（部分恢复）
#define MD_FEATURE_RESHAPE_ACTIVE       4   // reshape 正在进行
#define MD_FEATURE_BAD_BLOCKS           8   // 存在坏块日志
#define MD_FEATURE_REPLACEMENT         16   // 有替换盘
#define MD_FEATURE_RESHAPE_BACKWARDS   32   // reshape 反向推进（缩减磁盘）
#define MD_FEATURE_NEW_OFFSET          64   // new_data_offset 字段有效
#define MD_FEATURE_USE_PPL            256   // 使用 PPL
#define MD_FEATURE_PPL_RESYNCING      512   // PPL 恢复中
#define MD_FEATURE_JOURNAL           1024   // 使用 journal 设备
#define MD_FEATURE_CLUSTERED         4096   // 集群 MD
#define MD_FEATURE_JOURNAL_CLEAN     8192   // journal 已 clean（无需恢复）
```

当 `MD_FEATURE_BITMAP_OFFSET` 置位时，`bitmap_offset` 字段（有符号 32bit，单位扇区）指定位图相对于超级块的位置，正值在超级块之后，负值在超级块之前（用于 v1.2 头部超级块场景，位图放在超级块前方）。

---

## 24. RAID10 near/offset/far 读性能深度分析

### 24.1 near 模式的顺序读优化

near 模式（near_copies > 1）将副本紧紧排列在相邻磁盘上：

```
near_copies=2, 4 块磁盘：
  disk0  disk1  disk2  disk3
  A0     A0     A1     A1     <- stripe 0
  A2     A2     A3     A3     <- stripe 1

顺序读 A0, A1, A2, A3:
  A0 可以读 disk0 或 disk1（两选一，HDD 选磁头近的）
  A1 可以读 disk2 或 disk3
  A2 可以读 disk0 或 disk1
  A3 可以读 disk2 或 disk3

  -> 4 个 I/O 并行到 4 块磁盘，吞吐量接近 4 倍单盘

near 模式读效率：
  吞吐量提升 = raid_disks / near_copies = 4 / 2 = 2x
  （near_copies 越大，可用磁盘数越少，吞吐量越低）
```

### 24.2 far 模式的 stripe 读并行性

far 模式将副本放置在磁盘不同区域（上半和下半），允许同一块磁盘在不同区域提供不同块的副本：

```
far_copies=2, 4 块磁盘：
上半（offset 0）：      下半（offset stride）：
  disk0: A0             disk0: A2（而非 A0 的副本）
  disk1: A1             disk1: A3
  disk2: A2             disk2: A0（A0 的 far 副本）
  disk3: A3             disk3: A1

顺序读 A0, A1, A2, A3（上半先）：
  A0 只能从 disk0 或 disk2(下半) 读
  -> 上半读时，可以同时用 disk0 读 A0 和 disk2 读上半的 A2
  -> 每个磁盘只读自己的条带，4 块磁盘 4 路并行

far 模式读效率：
  吞吐量提升 = raid_disks（因为每块磁盘只含一份某块数据的原始位置）
  但写性能下降：每次写要写 far_copies 个位置（相距甚远，无法 seek 优化）
```

### 24.3 offset 模式的特殊优势

offset 模式（`far_offset=1`）将 far 副本放在紧邻条带（相距 1 个 stripe）而非磁盘另一半：

```
offset_mode, far_copies=2, near_copies=1, 4 块磁盘：
stripe k：    disk0: A_{4k}    disk1: A_{4k+1}  disk2: A_{4k+2}  disk3: A_{4k+3}
stripe k+1：  disk0: A_{4k+2}  disk1: A_{4k+3}  disk2: A_{4k}    disk3: A_{4k+1}
              ^------ offset 副本（与上一条带偏移 2 个磁盘）

stride = 1 stripe（而非 device_size / far_copies）

优势：
  - 副本之间扇区相差仅 1 个 stripe_sectors，HDD seek 开销极小
  - 可以同时用相邻条带的两个磁盘并行读
  - 写性能比 far 模式好（相邻扇区顺序写）

适用场景：
  SSD 阵列（seek 无惩罚），或需要同时获得冗余和较高写性能时
```

---

## 25. 内核模块注册与设备初始化

### 25.1 md_submodule xarray 注册表

MD 使用 xarray（`md_submodule`，md.c 第 82 行）作为插件注册表（替换了早期的链表）：

```c
// md.c 第 82 行
static DEFINE_XARRAY(md_submodule);

// 注册（以 RAID5 为例，raid5.c 末尾的模块初始化）
static int __init raid5_init(void)
{
    int e;
    e = cpuhp_setup_state_multi(...);  // CPU 热插拔处理
    e = register_md_submodule(&raid5_personality.head);
    return e;
}

// register_md_submodule 实现（md.c）：
int register_md_submodule(struct md_submodule_head *msh)
{
    return xa_insert(&md_submodule, msh->id, msh, GFP_KERNEL);
}

// 根据 level 查找 personality（md.c 中 md_lookup_rdev 或 pers_for_level）：
struct md_personality *get_pers(int level)
{
    void *p = xa_load(&md_submodule, (unsigned long)level);
    if (p) return p;
    // 尝试 request_module("md-raid%d", level) 动态加载
    return NULL;
}
```

各 RAID 模块的入口点：

| 模块 | 初始化函数 | 注册的 personality id |
|------|-----------|----------------------|
| `raid0.ko` | `raid0_init()` | `ID_RAID0 = 0` |
| `raid1.ko` | `raid1_init()` | `ID_RAID1 = 1` |
| `raid456.ko` | `raid5_init()` | `ID_RAID4=4, ID_RAID5=5, ID_RAID6=6` |
| `raid10.ko` | `raid10_init()` | `ID_RAID10 = 10` |
| `linear.ko` | `linear_init()` | `ID_LINEAR = -1` |

### 25.2 mddev 的 kobject 与 sysfs 绑定

每个 mddev 通过 kobject 挂入 `/sys/block/mdX/md/` 目录（md.c 中 `md_probe()`）：

```c
// 创建 sysfs 目录层次（简化）：
md_probe(dev_t unit)
  mddev = mddev_alloc(unit)
  alloc_disk(gendisk)
  add_disk(gendisk)       // 创建 /sys/block/mdX/
  kobject_add(&mddev->kobj, &disk_to_dev(gendisk)->kobj, "md")
                          // 创建 /sys/block/mdX/md/

// md_ktype 定义 sysfs 属性（md.c）：
static const struct kobj_type md_ktype = {
    .release       = md_free,
    .sysfs_ops     = &md_sysfs_ops,
    .default_groups = md_attr_groups,  // md_default_attrs[]
};

// 典型 sysfs 属性（md.c 中 struct md_sysfs_entry）：
static struct md_sysfs_entry md_level =
    __ATTR(level, S_IRUGO|S_IWUSR, level_show, level_store);
static struct md_sysfs_entry md_layout =
    __ATTR(layout, S_IRUGO|S_IWUSR, layout_show, layout_store);
static struct md_sysfs_entry md_array_state =
    __ATTR(array_state, S_IRUGO|S_IWUSR, array_state_show, array_state_store);
```

成员磁盘的 sysfs 节点（`/sys/block/mdX/md/rdN/`）通过 `rdev_sysfs_add_work`（md.c）异步创建，以避免在中断上下文操作 sysfs。

### 25.3 块设备 gendisk 注册

`md_alloc()` 和 `md_probe()` 完成 gendisk 注册（md.c 中 `md_alloc_and_init()`）：

```c
mddev->gendisk = blk_alloc_disk(NULL, NUMA_NO_NODE);
// 设置 gendisk 参数
mddev->gendisk->fops = &md_fops;      // 包含 submit_bio = md_submit_bio
mddev->gendisk->private_data = mddev; // md_submit_bio 中获取 mddev
set_capacity(mddev->gendisk, 0);      // 初始大小为 0，run 后更新
add_disk(mddev->gendisk);             // 注册到块层，创建 /dev/mdX
```

`md_fops`（md.c）的关键字段：
- `submit_bio = md_submit_bio`：所有对 `/dev/mdX` 的 I/O 入口
- `open`：引用计数管理
- `ioctl = md_ioctl`：管理命令入口

---

## 26. 集群 MD（Cluster MD）

MD 支持多节点集群场景（通过 `md-cluster.ko` 模块），允许多个节点共享同一 RAID 阵列（通常通过共享存储）。集群 MD 相关代码分布于 `drivers/md/md-cluster.c`。

```
集群 MD 架构：
  +-----------+     +-----------+
  | Node A    |     | Node B    |
  | md0       |     | md0       |
  +-----------+     +-----------+
        |                 |
        +---共享磁盘------+
        (SAN / iSCSI / 共享块设备)

关键特性：
  1. 每个节点有独立的位图 slot（bitmap->cluster_slot）
     -> 各节点独立追踪本地写操作
     -> resync 时合并所有节点的位图

  2. 分布式锁（DLM）：
     resync/recovery 需要集群锁，防止多节点同时 resync
     配置变更（加盘/去盘）需要全局锁

  3. resync 协调：
     MD_CLUSTER_RESYNC_LOCKED flag（mddev_flags）
     通过 mddev->cluster_ops->resync_start/finish 申请/释放全局 resync 锁

  4. fence 机制：
     节点故障时需要 fence 确保故障节点不再写入共享磁盘
```

超级块中集群相关字段：
- `MD_SB_CLUSTERED`（v0.90 state 第 5 位）/ `MD_FEATURE_CLUSTERED`（v1.x feature_map）标记集群模式
- `cluster_name`（v1.x 扩展字段，v1.x 超级块 216 字节处，64 字节集群名称）

---

## 27. 关键数据结构关系图

```
                        mddev
                       /    \
              md_rdev[]     md_personality (pers)
             /   |    \          |
         Faulty  In_sync  Journal  make_request
         rdev    rdev     rdev     sync_request
                                   ...
              |
              v
         (以 RAID5 为例)
          mddev->private = r5conf
                           |
              +------------+------------+
              |                         |
       stripe_hashtbl             disks[]（disk_info）
       (NR_HASH buckets)            rdev/replacement
              |
       stripe_head (per sector)
          /   |   \
       r5dev[0] r5dev[1] ... r5dev[n-1]
        (P盘)  (数据盘)       (Q盘 或 数据盘)
          |
          page (4KB 数据页)
          orig_page (prexor 用的原始页)
          bio req (嵌入式 bio，提交 I/O 用)

                        r5conf
                       /      \
            r5worker_group[]   r5l_log (journal 设备)
            (per-NUMA-node)         \
                |                    r5l_io_unit (循环)
            r5worker[]                   \
            (work_struct)           meta_page (日志元数据)
                                    running_ios / io_end_ios
                                    finished_ios / flushing_ios
```

```
位图结构关系：
  mddev
    |
    bitmap (struct bitmap)
      |
      +-- counts.bp[] (bitmap_page 数组)
      |     每页 2048 个 bitmap_counter_t (16bit)
      |     每个计数器对应 chunksize 字节的数据块
      |
      +-- storage.filemap[] (持久化页缓存)
      |     与 counts.bp 对应，写出到磁盘
      |
      +-- events_cleared (上次清除的事件计数)
            恢复时：若 rdev->sb_events < events_cleared
                   则位图对该设备无效，需要全量同步
```

---

## 28. 内核调试与追踪

### pr_debug 调试输出

MD 子系统大量使用 `pr_debug()`（在 CONFIG_DYNAMIC_DEBUG 编译选项下可动态启用）：

```bash
# 启用 MD 核心调试
echo "module md +p" > /sys/kernel/debug/dynamic_debug/control

# 启用 RAID5 调试（包括条带状态机的每步操作）
echo "module raid456 +p" > /sys/kernel/debug/dynamic_debug/control

# 仅启用特定文件的调试
echo "file drivers/md/raid5.c +p" > /sys/kernel/debug/dynamic_debug/control
```

### tracepoint 追踪

`drivers/md/md.c` 包含 `#include <trace/events/block.h>`，可使用 `blk_add_trace_msg` 在 blktrace 中标注 MD 事件：

```c
// raid5.c 第 4163 行
mddev_add_trace_msg(mddev, "raid5 rmw %llu %d", sh->sector, rmw);

// raid5.c 第 4243 行（RCW）
blk_add_trace_msg(mddev->gendisk->queue,
    "raid5 rcw %llu %d %d %d",
    sh->sector, rcw, qread, test_bit(STRIPE_DELAYED, &sh->state));
```

使用 blktrace 捕获这些事件：

```bash
blktrace -d /dev/md0 -o - | blkparse -i -
```

### /sys/kernel/debug/block/mdX/ 追踪

MD 使用 `bio_add_trace_msg()` 和 `queue_flag_set()` 暴露块层队列统计，可通过以下方式分析：

```bash
# 查看 RAID5 条带缓存命中率（通过自定义统计）
cat /sys/block/md0/md/stripe_cache_size        # 当前条带缓存大小
cat /sys/block/md0/md/preread_bypass_threshold # preread 旁路阈值
```

### 关键的 WARN_ON 和 BUG_ON 位置

理解关键断言有助于诊断 MD 相关 kernel panic：

```c
// raid5.c 第 232 行：stripe 释放时必须从 lru 脱链
BUG_ON(!list_empty(&sh->lru));

// raid5.c 第 233 行：active_stripes 必须 > 0
BUG_ON(atomic_read(&conf->active_stripes)==0);

// raid5.c 第 1566 行：compute 前必须有 Wantcompute 标志
BUG_ON(!test_bit(R5_Wantcompute, &tgt->flags));

// raid5.c 中的 stripe 批处理断言：
BUG_ON(sh->batch_head);  // ops_run_compute5 不允许批次条带
```

---

```
关键源码文件索引（完整版）：

框架核心：
  drivers/md/md.c               - 框架主体（10870 行）
  drivers/md/md.h               - 核心数据结构
  drivers/md/md-bitmap.c        - 写意图位图
  drivers/md/md-bitmap.h        - 位图接口
  drivers/md/md-cluster.c       - 集群 MD 支持
  drivers/md/md-cluster.h

RAID 级别：
  drivers/md/raid0.c            - RAID0（841 行）
  drivers/md/raid0.h
  drivers/md/raid1.c            - RAID1（3500 行）
  drivers/md/raid1.h
  drivers/md/raid1-10.c         - RAID1/RAID10 共享代码
  drivers/md/raid5.c            - RAID4/5/6（9161 行）
  drivers/md/raid5.h
  drivers/md/raid5-cache.c      - R5C journal/write-back
  drivers/md/raid5-ppl.c        - PPL 部分奇偶日志
  drivers/md/raid5-log.h        - R5C/PPL 统一接口
  drivers/md/raid10.c           - RAID10（5088 行）
  drivers/md/raid10.h

RAID6 数学库：
  lib/raid6/                    - GF(2^8) 及 syndrome 计算
  include/linux/raid/pq.h       - RAID6 P/Q 接口
  include/linux/raid/xor.h      - XOR 接口

用户空间接口：
  include/uapi/linux/raid/md_p.h  - 超级块格式（v0.90/v1.x）
  include/uapi/linux/raid/md_u.h  - ioctl 接口定义

异步计算：
  crypto/async_tx/              - async_tx 框架
  include/linux/async_tx.h      - async_tx API
  include/linux/async.h         - 异步提交接口
```

---

*由 Claude Code 分析生成*

# Linux Device Mapper (DM) 框架深度分析

## 目录

1. [DM 框架概述](#1-dm-框架概述)
2. [核心数据结构](#2-核心数据结构)
3. [Bio 映射与 IO 分发机制](#3-bio-映射与-io-分发机制)
4. [IO 聚合与生命周期管理](#4-io-聚合与生命周期管理)
5. [ioctl 接口与 dmsetup 命令](#5-ioctl-接口与-dmsetup-命令)
6. [dm-verity：完整性验证](#6-dm-verity完整性验证)
7. [dm-integrity：数据+Tag 同步写](#7-dm-integrity数据tag-同步写)
8. [dm-cache：SSD 缓存加速](#8-dm-cachessd-缓存加速)
9. [dm-thin：精简配置存储](#9-dm-thin精简配置存储)
10. [模块间关系与整体架构](#10-模块间关系与整体架构)
11. [linear target：线性映射深度分析](#11-linear-target线性映射深度分析)
12. [striped target：条带化映射深度分析](#12-striped-target条带化映射深度分析)
13. [dm-crypt：透明磁盘加密](#13-dm-crypt透明磁盘加密)
14. [multipath target：多路径 IO](#14-multipath-target多路径-io)
15. [dm_table B 树索引深度分析](#15-dm_table-b-树索引深度分析)
16. [ioctl 接口内核实现细节](#16-ioctl-接口内核实现细节)
17. [Bio 拆分与合并机制](#17-bio-拆分与合并机制)
18. [DM 与块层的集成](#18-dm-与块层的集成)
19. [DM 事件与用户空间通知](#19-dm-事件与用户空间通知)
20. [持久化数据结构：B 树与 Space Map](#20-持久化数据结构b-树与-space-map)
21. [调试与故障分析](#21-调试与故障分析)
22. [性能优化总结与对比](#22-性能优化总结与对比)

---

## 1. DM 框架概述

Device Mapper 是 Linux 内核中一个通用的块设备映射框架，它在虚拟块设备与真实块设备之间建立映射关系，是 LVM2、LUKS 磁盘加密、dm-verity 完整性验证等重要功能的基础。

DM 的核心思想是：向上层（文件系统/应用）呈现一个或多个虚拟块设备（`/dev/dm-*`），当对虚拟块设备发起 IO 时，DM 框架通过查找 **mapping table** 将 bio 路由到目标设备的相应位置，由具体的 **target driver** 执行实际操作。

**主要源码文件：**

| 文件 | 作用 |
|------|------|
| `drivers/md/dm.c` | DM 核心框架，bio 映射、IO 分发聚合 |
| `drivers/md/dm-core.h` | 核心内部数据结构定义 |
| `include/linux/device-mapper.h` | DM 公开接口，target type 定义 |
| `drivers/md/dm-table.c` | mapping table 管理 |
| `drivers/md/dm-ioctl.c` | 用户空间 ioctl 接口 |
| `drivers/md/dm-linear.c` | linear target 实现 |
| `drivers/md/dm-stripe.c` | striped target 实现 |
| `drivers/md/dm-crypt.c` | dm-crypt 透明加密目标 |
| `drivers/md/dm-mpath.c` | multipath target 实现 |
| `drivers/md/dm-path-selector.c` | 路径选择器注册框架 |
| `drivers/md/dm-ps-round-robin.c` | 轮询路径选择器 |
| `drivers/md/dm-ps-queue-length.c` | 队列长度路径选择器 |
| `drivers/md/dm-ps-service-time.c` | 服务时间路径选择器 |
| `drivers/md/dm-verity-target.c` | dm-verity 完整性验证目标 |
| `drivers/md/dm-integrity.c` | dm-integrity 数据完整性目标 |
| `drivers/md/dm-cache-target.c` | dm-cache SSD 缓存目标 |
| `drivers/md/dm-thin.c` | dm-thin 精简配置目标 |

**DM 整体架构（ASCII 图）：**

```
  用户空间
  +------------------------------------------+
  |  dmsetup create/load/remove/status ...    |
  |  libdevmapper                             |
  +-------------------+----------------------+
                       | ioctl (DM_IOCTL)
  内核空间             |
  +-------------------v----------------------+
  |           dm-ioctl.c                     |
  |   DM_DEV_CREATE / DM_TABLE_LOAD / ...    |
  +-------------------+----------------------+
                       |
  +-------------------v----------------------+
  |          mapped_device (dm.c)            |
  |  /dev/dm-N  <-->  gendisk + request_queue|
  +-------------------+----------------------+
                       |
  +-------------------v----------------------+
  |            dm_table                      |
  |  btree 索引: sector -> dm_target         |
  +----+-----+-----+-----+------------------+
       |     |     |     |
  +----v-+ +-v---+ +-v-+ +-v----+
  | lin  | |crypt| |ver| |cache |   dm_target
  | ear  | |     | |ity| |      |
  +--+---+ +--+--+ +-+-+ +--+---+
     |         |       |      |
  +---------+---------+---------+--------+
  |         实际块设备（SSD/HDD/...）     |
  +-----------------------------------------+
```

---

## 2. 核心数据结构

### 2.1 mapped_device

`mapped_device` 是 DM 虚拟设备的核心结构，定义在 `drivers/md/dm-core.h` 第 49 行：

```c
// drivers/md/dm-core.h:49
struct mapped_device {
    struct mutex suspend_lock;

    struct mutex table_devices_lock;
    struct list_head table_devices;

    // 当前活跃的 mapping table，使用 SRCU 保护的 RCU 指针
    void __rcu *map;

    unsigned long flags;         // DMF_SUSPENDED / DMF_FROZEN 等标志位

    struct mutex type_lock;
    enum dm_queue_mode type;     // DM_TYPE_BIO_BASED / DM_TYPE_REQUEST_BASED

    int numa_node_id;
    struct request_queue *queue;

    atomic_t holders;            // 引用计数
    atomic_t open_count;

    char name[16];               // 设备名称 (dm-0, dm-1, ...)
    struct gendisk *disk;        // 关联的 gendisk
    struct dax_device *dax_dev;

    wait_queue_head_t wait;
    unsigned long __percpu *pending_io; // 每 CPU 待处理 IO 计数

    struct workqueue_struct *wq;        // flush 工作队列
    struct work_struct work;
    spinlock_t deferred_lock;
    struct bio_list deferred;           // suspend 期间延迟的 bio

    struct dm_md_mempools *mempools;    // bio/io 内存池

    struct srcu_struct io_barrier;      // SRCU：保护 map 指针访问
};
```

**关键设计点：**
- `map` 字段使用 `__rcu` 标注，通过 SRCU（Sleepable RCU）保护，允许 IO 路径在持锁情况下睡眠
- `pending_io` 使用 per-CPU 计数器，避免原子操作的缓存行争用
- `deferred` 链表在 suspend 时缓存进来的 bio，resume 后重新处理

**flags 字段位定义（`drivers/md/dm-core.h` 第 154 行起）：**

```c
#define DMF_BLOCK_IO_FOR_SUSPEND  0   // 正在阻塞 IO 以进行 suspend
#define DMF_SUSPENDED             1   // 设备已 suspend
#define DMF_FROZEN                2   // 设备已冻结
#define DMF_FREEING               3   // 正在释放
#define DMF_DELETING              4   // 正在删除
#define DMF_NOFLUSH_SUSPENDING    5   // noflush suspend 进行中
#define DMF_DEFERRED_REMOVE       6   // 延迟移除
#define DMF_SUSPENDED_INTERNALLY  7   // 内部 suspend
#define DMF_POST_SUSPENDING       8   // post-suspend 阶段
#define DMF_EMULATE_ZONE_APPEND   9   // 模拟 zone append
#define DMF_QUEUE_STOPPED         10  // 队列已停止
```

### 2.2 dm_table

`dm_table` 管理 sector 地址空间到 target 的映射关系，定义在 `drivers/md/dm-core.h` 第 189 行：

```c
// drivers/md/dm-core.h:189
struct dm_table {
    struct mapped_device *md;
    enum dm_queue_mode type;

    // B 树索引结构：最大深度 16 层
    unsigned int depth;
    unsigned int counts[DM_TABLE_MAX_DEPTH];  // 每层节点数
    sector_t *index[DM_TABLE_MAX_DEPTH];      // 每层索引数组

    unsigned int num_targets;
    unsigned int num_allocated;
    sector_t *highs;            // 每个 target 的结束 sector（有序数组）
    struct dm_target *targets;  // target 数组

    struct target_type *immutable_target_type;

    bool integrity_supported:1;
    bool singleton:1;
    bool flush_bypasses_map:1;  // 支持 flush 优化跳过 map 函数

    blk_mode_t mode;
    struct list_head devices;   // 此 table 使用的设备列表

    void (*event_fn)(void *data);
    void *event_context;

    struct dm_md_mempools *mempools;
};
```

**dm_table_find_target 查找算法：** 在 `highs[]` 有序数组上执行二分查找，时间复杂度 O(log n)，定位到包含目标 sector 的 `dm_target`。

**`DM_TABLE_MAX_DEPTH 16`**（dm-core.h 第 187 行）意味着 B 树最多支持 16 层，理论上足以索引 2^16 = 65536 个 target，实际 `DM_MAX_TARGETS` 限制为 1048576（dm-core.h 第 26 行）。

### 2.3 dm_target 与 target_type

`dm_target` 代表映射表中的一个目标区段，`target_type`（即 `struct target_type`）描述目标驱动的能力：

```c
// include/linux/device-mapper.h:312
struct dm_target {
    struct dm_table *table;
    struct target_type *type;   // 指向目标类型（驱动操作集）

    sector_t begin;             // 此 target 负责的起始 sector
    sector_t len;               // sector 长度

    uint32_t max_io_len;        // 单次 IO 最大 sector 数（0=不限制）

    unsigned int num_flush_bios;          // flush bio 数量
    unsigned int num_discard_bios;        // discard bio 数量
    unsigned int num_secure_erase_bios;   // secure erase bio 数量
    unsigned int num_write_zeroes_bios;   // write zeroes bio 数量

    unsigned int per_io_data_size;   // 每个 IO 附加的 target 私有数据大小

    void *private;              // 目标私有数据，如 dm_verity*, struct cache* 等

    char *error;                // 构造器错误信息

    bool flush_supported:1;
    bool discards_supported:1;
    bool accounts_remapped_io:1;
    bool flush_bypasses_map:1;  // linear/stripe 目标支持，绕过 map 直接发 flush
};
```

`target_type` 是目标驱动的操作函数集，定义在 `include/linux/device-mapper.h` 第 198 行：

```c
// include/linux/device-mapper.h:198
struct target_type {
    uint64_t features;      // DM_TARGET_SINGLETON 等特性标志
    const char *name;       // 目标类型名，如 "linear", "verity", "cache"
    struct module *module;
    unsigned int version[3];

    dm_ctr_fn   ctr;        // 构造器：解析参数，初始化私有数据
    dm_dtr_fn   dtr;        // 析构器：释放私有数据

    dm_map_fn   map;        // 核心 bio 映射函数
    dm_endio_fn end_io;     // IO 完成回调

    dm_presuspend_fn   presuspend;   // suspend 前回调
    dm_postsuspend_fn  postsuspend;  // suspend 后回调
    dm_preresume_fn    preresume;    // resume 前回调
    dm_resume_fn       resume;       // resume 后回调

    dm_status_fn  status;   // 状态查询（dmsetup status 使用）
    dm_message_fn message;  // 运行时消息传递

    dm_iterate_devices_fn iterate_devices; // 迭代底层设备
    dm_io_hints_fn        io_hints;        // 提供 IO 限制信息

    struct list_head list;  // 注册的目标类型链表
};
```

**map 函数返回值语义（include/linux/device-mapper.h 第 56-63 行注释）：**

```
< 0              : 错误
DM_MAPIO_SUBMITTED (0) : target 已接管 IO，稍后自行提交
DM_MAPIO_REMAPPED  (1) : bio 已重映射，DM core 负责提交
DM_MAPIO_REQUEUE   (2) : target 请求 push back，稍后重试
DM_MAPIO_KILL      (< 0) : 直接以错误终止 bio
```

**target_type 特性标志（include/linux/device-mapper.h 第 237 行起）：**

```c
#define DM_TARGET_SINGLETON       0x00000001  // table 中只能有一个此类型实例
#define DM_TARGET_ALWAYS_WRITEABLE 0x00000002  // 不支持只读设备
#define DM_TARGET_IMMUTABLE       0x00000004  // 不可替换
#define DM_TARGET_WILDCARD        0x00000008  // 可替换任何 target
#define DM_TARGET_INTEGRITY       0x00000010  // 自实现 bio 数据完整性
#define DM_TARGET_PASSES_INTEGRITY 0x00000020  // 透传完整性数据
#define DM_TARGET_NOWAIT          0x00000080  // 支持 REQ_NOWAIT
#define DM_TARGET_PASSES_CRYPTO   0x00000100  // 支持透传内联加密
#define DM_TARGET_ATOMIC_WRITES   0x00000400  // 支持原子写
```

---

## 3. Bio 映射与 IO 分发机制

### 3.1 顶层入口：dm_submit_bio

当文件系统或应用对 `/dev/dm-N` 发起 IO 时，内核调用 DM 注册的 `submit_bio` 接口。DM 的入口函数是 `dm_submit_bio()`（`drivers/md/dm.c`），它最终调用 `dm_split_and_process_bio()`。

**`dm_split_and_process_bio()`（dm.c 第 1947 行）** 的处理流程：

```
dm_submit_bio(bio)
    |
    +-- alloc_io(md, bio)    // 分配 dm_io，包含嵌入的 dm_target_io
    |
    +-- dm_split_and_process_bio(md, map, bio)
            |
            +-- [如果是 abnormal IO 如 discard]
            |       bio_split_to_limits(bio)
            |
            +-- init_clone_info(ci, io, map, bio, is_abnormal)
            |
            +-- [处理 REQ_PREFLUSH]
            |       __send_empty_flush(ci)
            |
            +-- [循环处理 sector_count > 0]
                    __split_and_process_bio(ci)
                        |
                        +-- dm_table_find_target(map, sector)  // B树查找
                        |
                        +-- len = min(max_io_len(ti, sector), sector_count)
                        |
                        +-- alloc_tio(ci, ti, 0, &len, GFP_NOIO)
                        |       // 分配 dm_target_io 及 clone bio
                        |
                        +-- __map_bio(clone)
                                |
                                +-- ti->type->map(ti, clone)
                                        |
                          DM_MAPIO_REMAPPED --> dm_submit_bio_remap(clone)
                          DM_MAPIO_SUBMITTED --> 记账，target 自行提交
                          DM_MAPIO_KILL      --> 错误终止
```

### 3.2 核心映射函数 __map_bio

`__map_bio()` 是实际调用 target map 函数的地方（`drivers/md/dm.c` 第 1397 行）：

```c
// drivers/md/dm.c:1397
static void __map_bio(struct bio *clone)
{
    struct dm_target_io *tio = clone_to_tio(clone);
    struct dm_target *ti = tio->ti;
    struct dm_io *io = tio->io;
    int r;

    clone->bi_end_io = clone_endio;   // 设置 clone bio 的完成回调
    tio->old_sector = clone->bi_iter.bi_sector;  // 保存原始 sector（用于 trace）

    // 快速路径：linear 和 stripe 通过静态分支直接调用，避免间接调用开销
    if (likely(ti->type->map == linear_map))
        r = linear_map(ti, clone);
    else if (ti->type->map == stripe_map)
        r = stripe_map(ti, clone);
    else
        r = ti->type->map(ti, clone);   // 通用路径：调用 target 的 map 函数

    switch (r) {
    case DM_MAPIO_SUBMITTED:
        if (!ti->accounts_remapped_io)
            dm_start_io_acct(io, clone);  // 记录 IO 统计
        break;
    case DM_MAPIO_REMAPPED:
        dm_submit_bio_remap(clone, NULL); // 提交到真实设备
        break;
    case DM_MAPIO_KILL:
    case DM_MAPIO_REQUEUE:
        free_tio(clone);
        dm_io_dec_pending(io, error_code); // 减少 pending 计数
        break;
    }
}
```

**注意 `linear_map` / `stripe_map` 的快速路径（第 1421-1426 行）**：这是一个显著的性能优化。由于 linear 和 stripe 是使用最频繁的 target 类型，内核使用静态分支（static branch）将间接函数调用转化为直接调用，减少 icache miss 和分支预测失败。

### 3.3 IO 路径全貌（ASCII 时序图）

```
上层应用/文件系统
       |  bio
       v
 generic_make_request()
       |
       v
 dm_submit_bio()          [drivers/md/dm.c]
       |
       | alloc_io() -- 分配 dm_io + 嵌入的 dm_target_io
       |
       v
 dm_split_and_process_bio()
       |
       | 循环: ci.sector_count > 0
       |
       +---> __split_and_process_bio(ci)
       |         |
       |         | dm_table_find_target() [B树二分查找]
       |         |
       |         | alloc_tio() -- clone bio，指向真实设备
       |         |
       |         +---> __map_bio(clone)
       |                   |
       |                   | ti->type->map(ti, clone)  [target 映射函数]
       |                   |
       |                   | [DM_MAPIO_REMAPPED]
       |                   +---> submit_bio_noacct(clone)
       |                              |
       |                              v
       |                         真实块设备 IO 完成
       |                              |
       |                              v
       |                         clone_endio(clone)   [dm.c:1083]
       |                              |
       |                              | ti->type->end_io(ti, bio, &error)
       |                              |
       |                              | free_tio(clone)
       |                              |
       |                              | dm_io_dec_pending(io, error)
       |                                    |
       |                                    | [io_count 减到 0 时]
       |                                    +---> dm_io_complete(io)
       |                                              |
       |                                              v
       |                                         bio_endio(orig_bio)
       v
 上层得到 IO 完成通知
```

---

## 4. IO 聚合与生命周期管理

### 4.1 dm_io：原始 bio 的跟踪结构

每个原始 bio 对应一个 `dm_io` 实例（`drivers/md/dm-core.h` 第 284 行）：

```c
// drivers/md/dm-core.h:284
#define DM_IO_MAGIC 19577
struct dm_io {
    unsigned short magic;       // DM_IO_MAGIC，用于调试时区分类型
    blk_short_t flags;
    spinlock_t lock;
    unsigned long start_time;   // IO 开始时间（用于统计）
    void *data;                 // target 私有数据（REQ_POLLED 时复用为链表指针）
    struct dm_io *next;         // requeue 链表
    struct dm_stats_aux stats_aux;
    blk_status_t status;        // 聚合后的错误状态
    bool requeue_flush_with_data;
    atomic_t io_count;          // 待完成的 clone bio 数量（初始为 2）
    struct mapped_device *md;

    struct bio *orig_bio;       // 指向原始 bio
    unsigned int sector_offset; // WAS_SPLIT 时使用：到 orig_bio 末尾的 sector 数

    struct dm_target_io tio;    // 嵌入的第一个 dm_target_io（节省一次分配）
};
```

**关键设计：`io_count` 引用计数**

`alloc_io()` 初始化 `atomic_set(&io->io_count, 2)`（dm.c 第 591 行）：一个引用给"提交时"，一个给"完成时"。随着原始 bio 被分裂成多个 clone，每分配一个 clone 就 `atomic_add(1, &io->io_count)`，每个 clone 完成时 `atomic_dec_and_test(&io->io_count)`，当计数归零时调用 `dm_io_complete(io)` 唤醒上层。

### 4.2 dm_target_io：clone bio 的包装

每个 clone bio 嵌入了一个 `dm_target_io`（dm-core.h 第 241 行）：

```c
// drivers/md/dm-core.h:241
#define DM_TIO_MAGIC 28714
struct dm_target_io {
    unsigned short magic;       // DM_TIO_MAGIC
    blk_short_t flags;          // DM_TIO_INSIDE_DM_IO / DM_TIO_IS_DUPLICATE_BIO
    unsigned int target_bio_nr; // 同一 target 的第几个 bio（用于 flush 多路）
    struct dm_io *io;           // 指向所属的 dm_io
    struct dm_target *ti;       // 指向所属的 dm_target
    unsigned int *len_ptr;      // dm_accept_partial_bio() 使用
    sector_t old_sector;        // 映射前的 sector（用于 trace_block_bio_remap）
    struct bio clone;           // clone bio 本体（紧随在此之后）
};
```

**`DM_TIO_INSIDE_DM_IO` 标志**：第一个 tio 直接嵌入在 `dm_io.tio` 字段中，节省一次内存分配。后续额外的 tio 通过 `bio_alloc_clone()` 独立分配。

通过 `container_of(clone, struct dm_target_io, clone)` 可以从 clone bio 指针找到对应的 `dm_target_io`，这一操作封装在 `clone_to_tio()` 中（dm.c 第 94 行）。

### 4.3 内存布局示意图

```
  dm_io (首个 clone)
  +--------------------+
  | magic: DM_IO_MAGIC |
  | flags              |
  | lock               |
  | io_count: atomic_t | <-- 引用计数
  | md                 |
  | orig_bio --------> | ---------> 原始 bio
  | ...                |
  | tio: dm_target_io  | <-- 嵌入的第一个 tio（DM_TIO_INSIDE_DM_IO）
  |   magic: TIO_MAGIC |
  |   io -+            | --> 指回 dm_io 自身
  |   ti               |
  |   clone: bio  <--- | ---- 这就是第一个 clone bio
  +--------------------+

  独立分配的 dm_target_io（第2个及之后）
  +--------------------+
  | magic: TIO_MAGIC   |
  | flags: 0           | <-- 不含 DM_TIO_INSIDE_DM_IO
  | io -+--------------| ---------> 指向同一个 dm_io
  | ti                 |
  | clone: bio         | <-- 第 N 个 clone bio
  +--------------------+
```

### 4.4 IO 完成与错误聚合

`clone_endio()`（dm.c 第 1083 行）是所有 clone bio 的完成回调：

```c
// drivers/md/dm.c:1083
static void clone_endio(struct bio *bio)
{
    blk_status_t error = bio->bi_status;
    struct dm_target_io *tio = clone_to_tio(bio);
    struct dm_target *ti = tio->ti;
    dm_endio_fn endio = likely(ti != NULL) ? ti->type->end_io : NULL;
    struct dm_io *io = tio->io;

    // ... 处理 zoned 设备相关逻辑

    if (endio) {
        int r = endio(ti, bio, &error);
        switch (r) {
        case DM_ENDIO_REQUEUE:
            error = BLK_STS_DM_REQUEUE; // target 请求重新排队
            fallthrough;
        case DM_ENDIO_DONE:
            break;
        case DM_ENDIO_INCOMPLETE:
            return;  // target 接管 IO，不递减 io_count
        }
    }

    free_tio(bio);
    dm_io_dec_pending(io, error);  // 递减引用计数，可能触发 dm_io_complete
}
```

**错误传播**：`dm_io_set_error()` 用 `spin_lock` 保护 `io->status` 的更新，确保多个 clone 并发完成时错误状态的一致性。规则是 push-back（`BLK_STS_DM_REQUEUE`）的优先级高于普通 IO 错误。

---

## 5. ioctl 接口与 dmsetup 命令

### 5.1 ioctl 命令集

DM 通过 `/dev/mapper/control` 设备文件（主设备号为 `misc`）接收 ioctl 命令，定义在 `include/uapi/linux/dm-ioctl.h`：

```
DM_VERSION          -- 查询内核 DM 版本
DM_REMOVE_ALL       -- 移除所有 DM 设备
DM_LIST_DEVICES     -- 列举 DM 设备
DM_DEV_CREATE       -- 创建 DM 设备
DM_DEV_REMOVE       -- 删除 DM 设备
DM_DEV_RENAME       -- 重命名
DM_DEV_SUSPEND      -- suspend/resume 设备
DM_DEV_STATUS       -- 查询设备状态
DM_DEV_WAIT         -- 等待事件
DM_TABLE_LOAD       -- 加载 mapping table
DM_TABLE_CLEAR      -- 清除 inactive table
DM_TABLE_DEPS       -- 查询依赖设备
DM_TABLE_STATUS     -- 查询 table 状态（触发 target->status()）
DM_LIST_VERSIONS    -- 列举 target 类型版本
DM_TARGET_MSG       -- 向 target 发送消息（触发 target->message()）
DM_DEV_SET_GEOMETRY -- 设置虚拟设备几何信息
```

### 5.2 ioctl 转发到 target

`dm_blk_ioctl()`（dm.c 第 453 行）处理对 `/dev/dm-N` 的 ioctl 请求，它调用 `ti->type->prepare_ioctl()` 让 target 决定是否转发到底层设备：

```c
// drivers/md/dm.c:453
static int dm_blk_ioctl(struct block_device *bdev, blk_mode_t mode,
                        unsigned int cmd, unsigned long arg)
{
    struct mapped_device *md = bdev->bd_disk->private_data;
    int r, srcu_idx;
    bool forward = true;

    r = dm_prepare_ioctl(md, &srcu_idx, &bdev, cmd, arg, &forward);
    if (!forward || r < 0)
        goto out;

    if (r > 0) {
        // target 指示此 ioctl 是针对子设备的，需要 CAP_SYS_RAWIO
        if (!capable(CAP_SYS_RAWIO)) {
            r = -ENOIOCTLCMD;
            goto out;
        }
    }

    // 转发到底层真实设备的 ioctl
    r = bdev->bd_disk->fops->ioctl(bdev, mode, cmd, arg);
out:
    dm_unprepare_ioctl(md, srcu_idx);
    return r;
}
```

### 5.3 dmsetup 常用命令与内核交互

```
dmsetup create <name> --table "<start> <len> <type> <args...>"
    --> DM_DEV_CREATE + DM_TABLE_LOAD + DM_DEV_SUSPEND(resume)
    --> target->ctr(ti, argc, argv) 被调用

dmsetup suspend <name>
    --> DM_DEV_SUSPEND
    --> target->presuspend() -> target->postsuspend()

dmsetup resume <name>
    --> DM_DEV_SUSPEND(flag=resume)
    --> target->preresume() -> target->resume()

dmsetup status <name>
    --> DM_TABLE_STATUS
    --> target->status(ti, STATUSTYPE_INFO, ...)

dmsetup table <name>
    --> DM_TABLE_STATUS
    --> target->status(ti, STATUSTYPE_TABLE, ...)

dmsetup message <name> <sector> <message>
    --> DM_TARGET_MSG
    --> target->message(ti, argc, argv, result, maxlen)

dmsetup remove <name>
    --> DM_DEV_REMOVE
    --> target->dtr(ti)
```

---

## 6. dm-verity：完整性验证

### 6.1 设计目标与应用场景

dm-verity 为只读块设备提供透明的完整性验证，确保每次读取的数据都与构建时的期望值一致。它最重要的应用是 **Android Verified Boot（AVB）**，用于验证系统分区的完整性，防止未经授权的修改。

ChromeOS 最先在内核中引入了 dm-verity（2011 年），Red Hat 随后完成了内核主线合并（2012 年，Mikulas Patocka 作者，见 `drivers/md/dm-verity-target.c` 第 6-8 行注释）。

### 6.2 Merkle Tree 原理

dm-verity 使用 **Merkle Hash Tree**（默克尔树）组织哈希数据：

```
                   root_digest（根哈希，存储在 bootloader 或 dm 表参数中）
                         |
              [Level N-1: 根哈希块]
             /               \
    [Level N-2]           [Level N-2]
       /   \                 /   \
    ...    ...             ...   ...
     |      |               |     |
  [L0块]  [L0块]  ...   [L0块] [L0块]  <- level 0: 直接覆盖数据块的哈希
     |      |               |     |
  [数据]  [数据]  ...   [数据] [数据]  <- 实际数据块
```

- **每个数据块**（默认 4096 字节）对应 level-0 中的一个哈希值
- **每个哈希块**包含多个下层哈希（`hash_per_block_bits` = log2(block_size / digest_size)）
- **根哈希**直接被 bootloader 或 dmsetup 参数提供，不存储在磁盘上

**验证时**只需验证从目标数据块到根的那条路径，而不需要验证整棵树，大幅减少验证开销。

### 6.3 struct dm_verity 核心结构

定义在 `drivers/md/dm-verity.h` 第 37 行：

```c
// drivers/md/dm-verity.h:37
struct dm_verity {
    struct dm_dev *data_dev;        // 数据设备（只读）
    struct dm_dev *hash_dev;        // 哈希设备（存储 Merkle tree）
    struct dm_target *ti;

    struct dm_bufio_client *bufio;  // 哈希块缓存客户端
    char *alg_name;                 // 哈希算法名，如 "sha256"
    struct crypto_shash *shash_tfm; // 哈希变换句柄

    u8 *root_digest;                // 根哈希值（从 dmsetup 参数读取）
    u8 *salt;                       // salt 值（版本 0 时在末尾，版本 1 时在开头）
    union {
        struct sha256_ctx *sha256;  // 快速路径：预计算的 SHA-256 初始状态
        u8 *shash;                  // 通用路径
    } initial_hashstate;

    u8 *zero_digest;                // 全零块的哈希（用于 ignore_zero_blocks 优化）
    unsigned int salt_size;
    sector_t hash_start;            // 哈希树在哈希设备上的起始块号
    sector_t data_blocks;           // 数据块总数
    sector_t hash_blocks;           // 哈希块总数
    unsigned char data_dev_block_bits;    // log2(数据块大小)
    unsigned char hash_dev_block_bits;    // log2(哈希块大小)
    unsigned char hash_per_block_bits;    // log2(每个哈希块含多少个哈希值)
    unsigned char levels;           // Merkle 树的层数

    bool hash_failed:1;             // 是否发现过哈希不匹配
    bool use_sha256_lib:1;          // 使用 SHA-256 库（快速路径）
    bool use_sha256_finup_2x:1;     // 使用交错哈希优化

    unsigned int digest_size;       // 哈希摘要长度
    enum verity_mode mode;          // 错误处理模式

    struct workqueue_struct *verify_wq;  // 验证工作队列

    sector_t hash_level_block[DM_VERITY_MAX_LEVELS]; // 每层哈希块的起始块号

    struct dm_verity_fec *fec;      // FEC（前向纠错）结构，可选
    unsigned long *validated_blocks; // check_at_most_once 验证位图
};
```

### 6.4 verity_map：bio 映射函数

`verity_map()`（`drivers/md/dm-verity-target.c` 第 785 行）：

```c
// drivers/md/dm-verity-target.c:785
static int verity_map(struct dm_target *ti, struct bio *bio)
{
    struct dm_verity *v = ti->private;
    struct dm_verity_io *io;

    // dm-verity 是只读目标，拒绝写操作
    if (bio_data_dir(bio) == WRITE)
        return DM_MAPIO_KILL;

    // 重映射 bio 到数据设备
    bio_set_dev(bio, v->data_dev->bdev);
    bio->bi_iter.bi_sector = verity_map_sector(v, bio->bi_iter.bi_sector);

    // 获取每 bio 私有数据区域（per_io_data_size 在 ctr 中设置）
    io = dm_per_bio_data(bio, ti->per_io_data_size);
    io->v = v;
    io->orig_bi_end_io = bio->bi_end_io;
    io->block = bio->bi_iter.bi_sector >> (v->data_dev_block_bits - SECTOR_SHIFT);
    io->n_blocks = bio->bi_iter.bi_size >> v->data_dev_block_bits;

    // 替换 end_io 回调，在 IO 完成后触发哈希验证
    bio->bi_end_io = verity_end_io;
    bio->bi_private = io;
    io->iter = bio->bi_iter;

    // 预取哈希块（提升性能）
    verity_submit_prefetch(v, io, bio->bi_ioprio);

    // 提交到真实数据设备
    submit_bio_noacct(bio);

    return DM_MAPIO_SUBMITTED;  // target 已接管，IO 完成后由 verity_end_io 处理
}
```

**验证流程**：`verity_end_io` -> `verity_verify_io` -> `verity_verify_level`

### 6.5 哈希验证：verity_verify_level

`verity_verify_level()`（dm-verity-target.c 第 240 行）验证 Merkle 树某一层的哈希：

```c
// dm-verity-target.c:240
static int verity_verify_level(struct dm_verity *v, struct dm_verity_io *io,
                               sector_t block, int level, bool skip_unverified,
                               u8 *want_digest)
{
    struct dm_buffer *buf;
    struct buffer_aux *aux;
    u8 *data;
    sector_t hash_block;
    unsigned int offset;

    // 计算此 block 在 level 层的哈希块位置和偏移
    verity_hash_at_level(v, block, level, &hash_block, &offset);

    // 从缓存中读取哈希块（dm_bufio 提供缓存）
    if (io->in_bh) {
        data = dm_bufio_get(v->bufio, hash_block, &buf);  // 非阻塞读
        if (IS_ERR_OR_NULL(data))
            return -EAGAIN;  // 未命中缓存，需要在 kworker 中重试
    } else {
        data = dm_bufio_read_with_ioprio(v->bufio, hash_block, &buf, bio->bi_ioprio);
    }

    aux = dm_bufio_get_aux_data(buf);

    if (!aux->hash_verified) {
        // 计算此哈希块的哈希值
        r = verity_hash(v, io, data, 1 << v->hash_dev_block_bits, io->tmp_digest);

        if (likely(memcmp(io->tmp_digest, want_digest, v->digest_size) == 0))
            aux->hash_verified = 1;  // 标记此块已验证，后续命中时跳过验证
        else if (verity_fec_decode(...) == 0)
            aux->hash_verified = 1;  // FEC 纠正成功
        else if (verity_handle_err(...))
            return -EIO;  // 不可恢复的错误
    }

    // 提取下层的期望哈希值（返回给调用者）
    data += offset;
    memcpy(want_digest, data, v->digest_size);
    return 0;
}
```

**`buffer_aux.hash_verified` 字段（dm-verity-target.c 第 84 行）**：附加在每个 dm_bufio 缓冲区上的辅助数据。一旦哈希块被验证，设置此标志，后续对同一哈希块的访问直接跳过验证。由于只有 0->1 的单向转换，且最坏情况是两个线程同时验证同一块并都写入 1，因此无需加锁。

### 6.6 verity_hash_for_block：遍历完整路径

`verity_hash_for_block()`（dm-verity-target.c 第 341 行）从 level-0 向上遍历 Merkle 树：

```c
// dm-verity-target.c:341
int verity_hash_for_block(struct dm_verity *v, struct dm_verity_io *io,
                          sector_t block, u8 *digest, bool *is_zero)
{
    int r = 0, i;

    if (likely(v->levels)) {
        // 快速路径：先尝试 level-0，如果哈希块已验证则直接返回
        r = verity_verify_level(v, io, block, 0, true, digest);
        if (likely(r <= 0))
            goto out;
    }

    // 慢路径：从根开始逐层向下验证完整路径
    memcpy(digest, v->root_digest, v->digest_size);

    for (i = v->levels - 1; i >= 0; i--) {
        r = verity_verify_level(v, io, block, i, false, digest);
        if (unlikely(r))
            goto out;
    }
out:
    // 检查是否为零块（ignore_zero_blocks 优化）
    if (!r && v->zero_digest)
        *is_zero = !memcmp(v->zero_digest, digest, v->digest_size);
    return r;
}
```

### 6.7 错误处理模式

`verity_handle_err()`（dm-verity-target.c 第 176 行）根据配置的模式处理验证失败：

```
DM_VERITY_MODE_EIO     (默认) -- 返回 -EIO，读操作失败
DM_VERITY_MODE_LOGGING         -- 仅记录日志，不中断 IO（适合调试）
DM_VERITY_MODE_RESTART         -- 调用 kernel_restart("dm-verity device corrupted")
DM_VERITY_MODE_PANIC           -- 调用 panic("dm-verity device corrupted")
```

kobject uevent 通知（第 214 行）：
```c
kobject_uevent_env(&disk_to_dev(dm_disk(md))->kobj, KOBJ_CHANGE, envp);
```
上报 `DM_VERITY_ERR_BLOCK_NR=<type>,<block_num>` 给用户空间（Android 使用此机制触发 OTA 修复）。

### 6.8 FEC（前向纠错）

`drivers/md/dm-verity-fec.c` 实现了基于 Reed-Solomon 编码的 FEC。`struct dm_verity_fec` 包含：
- FEC 设备指针和布局参数
- `fec_roots`：奇偶校验块数（RS 编码冗余度）
- `fec_blocks`：FEC 覆盖的块数

当数据块或哈希块验证失败时，`verity_fec_decode()` 尝试用 FEC 数据重建正确内容，允许在一定范围内的磁盘错误被静默修复。

### 6.9 Android Verified Boot (AVB) 应用

```
[ Bootloader ]
    |
    | 从 BootImage 读取 root_digest
    |
    v
[ dmsetup create system --table "0 <size> verity 1 /dev/block/sda /dev/block/sdb
                                  <hash_start> 4096 4096 sha256 <root_digest> <salt>" ]
    |
    v
[ 内核 dm-verity 持续验证每次读取 ]
    |
    | 验证失败
    v
[ kernel_restart / panic --> 触发 Recovery 模式 ]
```

dm-verity 在 Android 中保护 `/system`、`/vendor`、`/product` 等只读分区，结合 AVB 2.0 的链式验证（vbmeta -> 各分区 dm-verity 根哈希），构建从 bootloader 到内核到用户空间的完整信任链。

---

## 7. dm-integrity：数据+Tag 同步写

### 7.1 设计目标

dm-integrity 为每个数据块附加一个完整性 tag（如 HMAC 或校验和），在写入时同步写入数据和 tag，在读取时验证 tag。与 dm-verity 不同，dm-integrity 支持读写操作，是可变数据的完整性保护方案。

### 7.2 磁盘布局

dm-integrity 的磁盘布局使用 **interleave**（交错）方式组织数据与元数据：

```
磁盘布局（interleave 模式）：
+------------------+------------------+------------------+
| Superblock (4KB) |   Journal Area   |   Data+Tags Area  |
+------------------+------------------+------------------+
                                       |
                          每个"meta-run"包含：
                          [Tag区域][数据区域]
                          [Tag区域][数据区域]
                          ...

内联（inline）模式：
+------------------+------------------+------------------+
| Superblock (4KB) |   Journal Area   | Data+Tag交错布局 |
+------------------+------------------+------------------+
                                       |
                          [数据块1][Tag1][数据块2][Tag2]...
```

**superblock 结构**（dm-integrity.c 第 72 行）：

```c
// drivers/md/dm-integrity.c:72
struct superblock {
    __u8  magic[8];              // "integrt\0"
    __u8  version;               // SB_VERSION_1 ~ SB_VERSION_6
    __u8  log2_interleave_sectors;
    __le16 integrity_tag_size;   // 每个数据块的 tag 大小（字节）
    __le32 journal_sections;     // journal 区段数
    __le64 provided_data_sectors; // 用户可见的数据扇区数
    __le32 flags;                 // SB_FLAG_HAVE_JOURNAL_MAC 等
    __u8  log2_sectors_per_block;
    __u8  log2_blocks_per_bitmap_bit;
    __u8  pad[2];
    __le64 recalc_sector;        // 重新计算进度
    __u8  salt[SALT_SIZE];       // 16 字节 salt
};
```

**superblock 版本演进：**
- `SB_VERSION_1`：基础版本
- `SB_VERSION_2`：添加 journal MAC
- `SB_VERSION_3`：修复 padding 对齐
- `SB_VERSION_4`：固定 HMAC 计算
- `SB_VERSION_5`：内联布局支持（`SB_FLAG_INLINE`）
- `SB_VERSION_6`：当前最新

### 7.3 struct dm_integrity_c 核心结构

定义在 `drivers/md/dm-integrity.c` 第 169 行（截选核心字段）：

```c
// drivers/md/dm-integrity.c:169
struct dm_integrity_c {
    struct dm_dev *dev;          // 数据设备（同时存储数据和 tag）
    struct dm_dev *meta_dev;     // 可选的独立元数据设备
    unsigned int tag_size;       // tag 大小（字节）
    __s8 log2_tag_size;          // tag_size 的 log2（-1 表示非 2 的幂）
    unsigned int tuple_size;     // 一个完整条目 = sector_size + tag_size

    struct dm_io_client *io;
    struct dm_bufio_client *bufio;
    struct workqueue_struct *metadata_wq;
    struct superblock *sb;

    // Journal 相关
    struct page_list *journal;       // journal 页面（内存映射）
    struct page_list *journal_io;    // journal IO 缓冲
    struct page_list *journal_xor;   // 加密 journal 的 XOR 密钥页面
    unsigned int journal_pages;
    unsigned int journal_sections;
    unsigned int journal_entries;

    // 加密 journal
    struct crypto_skcipher *journal_crypt;  // journal 加密算法
    struct crypto_shash   *journal_mac;     // journal MAC 算法

    struct journal_node *journal_tree;      // 红黑树索引 journal 中的 sector
    struct rb_root journal_tree_root;

    // 工作队列
    struct workqueue_struct *commit_wq;     // journal commit 队列
    struct work_struct commit_work;
    struct workqueue_struct *writer_wq;     // 写入队列
    struct workqueue_struct *recalc_wq;     // 重新计算队列

    // 内部哈希
    struct crypto_shash *internal_shash;    // 同步哈希（计算 tag）
    struct crypto_ahash *internal_ahash;    // 异步哈希

    // IO 并发控制
    struct rb_root in_progress;     // 进行中的 IO 范围（红黑树）
    struct list_head wait_list;     // 等待队列
    wait_queue_head_t endio_wait;

    atomic64_t number_of_mismatches; // 不匹配计数
    unsigned char mode;              // 工作模式
    int failed;                      // 设备错误状态
};
```

### 7.4 Journal 保护机制

dm-integrity 使用 **write-ahead log（WAL）** 方式的 journal 保护崩溃一致性：

```
写入流程：
                    +------------------------------+
                    | dm_integrity_map()           |
                    |  DIO: dm_integrity_io        |
                    +-------------+----------------+
                                  |
                    +-------------v----------------+
                    | 1. 分配 journal section      |
                    |    写入 journal entry:       |
                    |    [sector | data | tag]     |
                    +-------------+----------------+
                                  |
                    +-------------v----------------+
                    | 2. commit: 写 commit_id      |
                    |    到 journal sector         |
                    |    （barrier 确保顺序）       |
                    +-------------+----------------+
                                  |
                    +-------------v----------------+
                    | 3. 将数据和 tag 写到         |
                    |    真实数据区域               |
                    +-------------+----------------+
                                  |
                    +-------------v----------------+
                    | 4. 清除 journal entry        |
                    +------------------------------+

崩溃恢复：
  重启时检查 journal，重放未完成的写操作，确保数据和 tag 一致。
```

journal entry 结构（dm-integrity.c 第 100 行）：

```c
// drivers/md/dm-integrity.c:100
struct journal_entry {
    union {
        struct { __le32 sector_lo; __le32 sector_hi; } s;
        __le64 sector;
    } u;
    commit_id_t last_bytes[];  // commit 序列号（可变长）
    /* __u8 tag[0]; */         // tag 数据紧随其后
};
```

`N_COMMIT_IDS = 4`（dm-integrity.c 第 141 行）表示 journal 使用 4 个循环 commit 序列号，通过比较序列号判断 journal entry 的有效性。

### 7.5 Bitmap 模式

除 journal 模式外，dm-integrity 还支持 **bitmap 模式**（不使用 journal，用位图记录"脏"块，适用于 SSD 等不需要顺序写保证的场景）：

- `SB_FLAG_DIRTY_BITMAP`：位图模式标志
- 写入时先标记位图中对应位为"脏"，写完后清除
- 崩溃恢复时重新计算脏块的 tag

### 7.6 与 dm-verity 的对比

| 特性 | dm-verity | dm-integrity |
|------|-----------|--------------|
| 访问模式 | 只读 | 读写 |
| 完整性结构 | Merkle 树（哈希树） | 每块单独 tag |
| 崩溃保护 | 不需要（只读） | Journal 或 Bitmap |
| 性能开销 | 读时验证哈希树 | 写时额外写 tag+journal |
| 应用场景 | 系统分区完整性 | 数据库、加密卷完整性 |

---

## 8. dm-cache：SSD 缓存加速

### 8.1 设计目标

dm-cache 将一个快速设备（通常是 SSD）作为慢速设备（通常是 HDD 或远程存储）的缓存层。它对上层完全透明，读写命中率决定实际性能提升效果。

### 8.2 关键术语（来自 dm-cache-target.c 第 32-41 行注释）

```
oblock   : origin block，慢速设备上的块索引
cblock   : cache block，快速设备上的块索引
promotion: 从 origin 移动数据到 cache（缓存填充）
demotion : 从 cache 移动数据到 origin（缓存逐出）
migration: 双向迁移的统称
```

### 8.3 struct cache 核心结构

定义在 `drivers/md/dm-cache-target.c` 第 297 行（截选关键字段）：

```c
// drivers/md/dm-cache-target.c:297
struct cache {
    struct dm_target *ti;
    spinlock_t lock;

    int sectors_per_block_shift;
    sector_t sectors_per_block;

    struct dm_cache_metadata *cmd;   // 元数据管理器（B树存储映射）

    struct dm_dev *metadata_dev;     // 元数据设备
    struct dm_dev *origin_dev;       // 慢速设备（HDD）
    struct dm_dev *cache_dev;        // 快速设备（SSD）

    dm_oblock_t origin_blocks;       // 慢速设备的块总数
    dm_cblock_t cache_size;          // 缓存块总数

    atomic_t nr_allocated_migrations; // 当前进行中的迁移数
    sector_t migration_threshold;     // 迁移阈值

    struct dm_bio_prison_v2 *prison;  // Bio 监狱（防止并发访问同一块）

    unsigned long *dirty_bitset;      // 脏块位图（cache_size 个 bit）
    atomic_t nr_dirty;

    struct dm_cache_policy *policy;   // 缓存策略（smq 等）

    struct cache_features features;   // IO 模式（writeback/writethrough/passthrough）
    struct cache_stats stats;         // 命中/未命中统计

    struct batcher committer;         // 批量提交器
    struct dm_io_tracker tracker;     // IO 追踪（用于策略决策）

    mempool_t migration_pool;         // 迁移结构内存池
};
```

### 8.4 IO 模式

```c
// drivers/md/dm-cache-target.c:253
enum cache_io_mode {
    CM_IO_WRITEBACK,    // 写入 cache，标记 dirty，后台 writeback 到 origin
    CM_IO_WRITETHROUGH, // 同时写入 cache 和 origin，不产生 dirty 块
    CM_IO_PASSTHROUGH   // 透传模式：读写均直接访问 origin，写命中时 invalidate cache 块
};
```

**writeback vs writethrough 对比：**

| 模式 | 写性能 | 读性能 | 数据安全 | 场景 |
|------|--------|--------|---------|------|
| writeback | 高（仅写 SSD） | 高 | 较低（SSD 故障丢数据） | 性能优先 |
| writethrough | 低（写 SSD+HDD） | 高 | 高 | 安全优先 |
| passthrough | 最低 | 无提升 | 最高 | 一致性维护 |

### 8.5 smq（Stochastic Multiqueue）缓存策略

smq 是 dm-cache 的默认缓存替换策略，实现在 `drivers/md/dm-cache-policy-smq.c`。其特点：

**多队列分层：**
```
Hot tier（热数据，SSD 保留）
  L_HOT_BLOCKS = 16 个队列，每个对应一个"热度"级别
  |
  | 访问频率
  v
Warm tier（温数据）
  L_WARM_BLOCKS = 8 个队列
  |
  v
Cold tier（冷数据，优先逐出）
  L_COLD_BLOCKS = 4 个队列
```

**随机性（Stochastic）**：smq 在决策时引入随机因素，避免顺序扫描等特殊访问模式欺骗缓存策略（"污染"缓存）。

**IO tracker 集成**：`struct dm_io_tracker`（`drivers/md/dm-io-tracker.h`）追踪 IO 的顺序性，smq 使用此信息降低顺序 IO 的 promotion 优先级。

### 8.6 Bio Prison（防止并发冲突）

dm-cache 使用 `dm_bio_prison_v2` 实现块级别的并发控制：

```c
// dm-cache-target.c:524
#define WRITE_LOCK_LEVEL      0  // 阻塞写
#define READ_WRITE_LOCK_LEVEL 1  // 阻塞读和写

static bool bio_detain_shared(struct cache *cache, dm_oblock_t oblock, struct bio *bio)
{
    build_key(oblock, end, &key);
    // 尝试对 oblock 加锁（根据 IO 方向选择锁级别）
    r = dm_cell_get_v2(cache->prison, &key, lock_level(bio), bio, ...);
    // 如果获锁失败，bio 被关入"prison"，等待锁释放后重新处理
    ...
}
```

当迁移操作（promotion/demotion）进行时，对应的 oblock 被以更高级别锁住，阻止其他 IO 并发访问。

### 8.7 dm-cache 读写流程（ASCII 图）

```
读 IO（缓存命中）：
  bio --> cache_map()
            |
            | policy->lookup(oblock) --> HIT
            |
            v
          remap bio 到 cache_dev（SSD）
            |
            v
          DM_MAPIO_REMAPPED --> 直接提交到 SSD

读 IO（缓存未命中，writeback 模式）：
  bio --> cache_map()
            |
            | policy->lookup(oblock) --> MISS
            |
            v
          remap bio 到 origin_dev（HDD）
            |
            | 同时触发 promotion：
            | kcopyd 将 oblock 从 HDD 复制到 SSD 的空闲 cblock
            v
          DM_MAPIO_REMAPPED --> 直接提交到 HDD

写 IO（writeback 模式）：
  bio --> cache_map()
            |
            | policy->lookup(oblock) --> HIT 或 MISS（都写 SSD）
            |
            v
          remap bio 到 cache_dev（SSD）
          标记 cblock 为 dirty
            |
            v
          DM_MAPIO_REMAPPED --> 提交到 SSD

  后台 writeback：
          dirty_bitset 中选取 cblock
          kcopyd 将 cblock 从 SSD 复制到 HDD 对应的 oblock
          清除 dirty 标志
```

### 8.8 元数据持久化

dm-cache 的块映射关系（oblock <-> cblock）存储在专用的元数据设备上，使用与 dm-thin 相同的持久化 B 树库（`drivers/md/persistent-data/`）。`struct dm_cache_metadata` 管理此 B 树的读写和崩溃恢复。

---

## 9. dm-thin：精简配置存储

### 9.1 设计目标

dm-thin（thin provisioning）实现了**按需分配**：逻辑设备可以声称拥有远大于物理存储的容量，只有实际写入数据时才分配物理块。支持多个逻辑设备共享同一个物理存储池（pool），并支持快照。

### 9.2 两层设备模型

dm-thin 由两个 target 类型组成：

```
+--------------------------------------------------+
|            thin-pool target                      |
|  管理物理存储池，处理块分配、快照的 CoW           |
|  struct pool { ... }                             |
|    +-- md_dev: 元数据设备（B树存储映射）          |
|    +-- data_dev: 数据设备（存储实际数据）         |
+-------------------+------------------------------+
                    |  多对一
                    |
+-------------------v------------------------------+
|            thin target                           |
|  单个精简设备，将虚拟块映射到 pool 的物理块       |
|  struct thin_c { ... }                           |
|    +-- pool: 指向所属 pool                       |
|    +-- td: dm_thin_device（元数据中的设备描述符） |
+--------------------------------------------------+
```

### 9.3 struct pool 核心结构

定义在 `drivers/md/dm-thin.c` 第 232 行（截选关键字段）：

```c
// drivers/md/dm-thin.c:232
struct pool {
    struct list_head list;           // 全局 pool 链表节点
    struct dm_target *ti;

    struct mapped_device *pool_md;
    struct block_device *data_dev;
    struct block_device *md_dev;
    struct dm_pool_metadata *pmd;    // 元数据管理器（persistent B树）

    dm_block_t low_water_blocks;     // 低水位线（触发 dm 事件通知）
    uint32_t sectors_per_block;      // 数据块大小（扇区数），范围：64KB~1GB
    int sectors_per_block_shift;

    struct pool_features pf;
    bool low_water_triggered:1;
    bool suspended:1;
    bool out_of_data_space:1;

    struct dm_bio_prison *prison;    // Bio 监狱
    struct dm_kcopyd_client *copier; // 块拷贝客户端（CoW 快照用）

    struct work_struct worker;
    struct workqueue_struct *wq;
    struct throttle throttle;

    spinlock_t lock;
    struct bio_list deferred_flush_bios;
    struct list_head prepared_mappings; // 已分配、等待插入 B树的映射
    struct list_head active_thins;      // 活跃的 thin 设备列表

    struct dm_deferred_set *shared_read_ds;  // 用于快照 CoW 的延迟集合
    struct dm_deferred_set *all_io_ds;

    // 可替换的处理函数（根据 pool_mode 切换）
    process_bio_fn process_bio;
    process_bio_fn process_discard;
    process_cell_fn process_cell;
    process_mapping_fn process_prepared_mapping;

    mempool_t mapping_pool;
};
```

### 9.4 struct thin_c：精简设备上下文

```c
// drivers/md/dm-thin.c:339
struct thin_c {
    struct list_head list;
    struct dm_dev *pool_dev;       // pool 设备
    struct dm_dev *origin_dev;     // 快照源设备（可选）
    sector_t origin_size;
    dm_thin_id dev_id;             // 此精简设备在元数据中的 ID（24 位）

    struct pool *pool;
    struct dm_thin_device *td;     // 元数据中的设备节点

    bool requeue_mode:1;
    spinlock_t lock;
    struct list_head deferred_cells;
    struct bio_list deferred_bio_list;
    struct bio_list retry_on_resume_list;
    struct rb_root sort_bio_list;  // 按 sector 排序的延迟 bio（优化元数据访问顺序）

    refcount_t refcount;
    struct completion can_destroy;
};
```

### 9.5 按需分配：写时分配流程

```
写 IO 到未分配的虚拟块：

  thin->map(ti, bio)
       |
       | dm_thin_find_block(td, vblock, 1, &lookup_result)
       |   -> LOOKUP_NOTFOUND（尚未分配）
       |
       v
  pool_process_bio() -> thin_defer_bio_with_throttle()
  [延迟到 worker]
       |
       v
  process_bio() -> provision_block()
                       |
                       | dm_pool_alloc_data_block(pmd, &data_block)
                       |   -> 从 pool 的空闲块列表分配物理块
                       |
                       v
                  准备新映射：dm_thin_new_mapping
                       |
                       | schedule_copy() 或 schedule_zero()
                       |   -> kcopyd 填充物理块（CoW 时需要复制）
                       |
                       v
                  process_prepared_mapping()
                       |
                       | dm_pool_insert_mapping(pmd, td, vblock, data_block)
                       |   -> 写入元数据 B 树
                       |
                       v
                  cell_success() -> 释放 prison cell
                       |
                       v
                  重新提交 bio（现在映射已建立）
```

### 9.6 快照的 Copy-on-Write

dm-thin.c 第 56-108 行有详细注释解释 CoW 机制：

当快照建立后，origin 和 snapshot 共享相同的物理数据块。写入 origin 时：

1. `plug io`：通过 bio_prison 阻塞对该物理块的其他 IO
2. `quiesce`：等待所有对该共享块的读 IO 完成
3. `copy`（可选）：通过 kcopyd 将数据块复制到新分配的物理块（若 IO 覆盖整块则跳过）
4. `insert mapping`：将 origin 的虚拟块 -> 新物理块的映射写入元数据 B 树
5. `unplug`：释放 prison cell，重新处理被阻塞的 IO

由于使用**持久化数据结构（persistent data structures）**，snapshot 的 B 树不受影响，仍然指向原来的物理块。

### 9.7 pool_mode 状态机

```c
// drivers/md/dm-thin.c:203
enum pool_mode {
    PM_WRITE,                    // 正常读写
    PM_OUT_OF_DATA_SPACE,        // 数据设备已满（可排队或报错，可配置）
    PM_OUT_OF_METADATA_SPACE,    // 元数据设备已满（报告为 READ_ONLY）
    PM_READ_ONLY,                // 元数据不可修改
    PM_FAIL,                     // 所有 IO 失败
};
```

pool_mode 影响 `process_bio` / `process_cell` 等函数指针，通过 `notify_of_pool_mode_change()` 发送 dm 事件通知上层（如 LVM2 lvmetad）。

### 9.8 块大小限制

- **最小**：`DATA_DEV_BLOCK_SIZE_MIN_SECTORS = 64 * 1024 >> SECTOR_SHIFT`（64 KB）
- **最大**：`DATA_DEV_BLOCK_SIZE_MAX_SECTORS = 1024 * 1024 * 1024 >> SECTOR_SHIFT`（1 GB）
- 必须是 2 的幂（`sectors_per_block_shift >= 0`）

---

## 10. 模块间关系与整体架构

### 10.1 DM 框架与各 Target 的关系

```
                  [ include/linux/device-mapper.h ]
                  +--------------------------------+
                  | 公共接口：                      |
                  |  struct target_type            |
                  |  struct dm_target              |
                  |  dm_register_target()          |
                  |  dm_get_device() / dm_put_device()|
                  +--------+-----------+----------+
                           |           |
            +--------------+           +--------------+
            |                                          |
  +---------v---------+                    +-----------v----------+
  | drivers/md/dm.c   |                    | drivers/md/dm-ioctl.c|
  | (DM 核心)          |                    | (用户空间接口)        |
  |                   |                    |                      |
  | mapped_device      |                    | /dev/mapper/control  |
  | dm_table           |<------ RCU ------>| DM_TABLE_LOAD 等     |
  | dm_io / dm_tio     |                    +----------------------+
  | __map_bio()        |
  | clone_endio()      |
  +---+---+---+---+---+
      |   |   |   |
      |   |   |   +--------> dm-linear (drivers/md/dm-linear.c)
      |   |   +-----------> dm-stripe  (drivers/md/dm-stripe.c)
      |   +--------------> dm-crypt   (drivers/md/dm-crypt.c)
      +--+--+--+--+--+----> ...
         |     |     |
  +------v--+  |  +--v------+
  |dm-verity|  |  |dm-cache |
  |         |  |  |         |
  | Merkle  |  |  | SSD 缓存|
  | 树验证  |  |  | smq策略 |
  +---------+  |  +---------+
               |
         +-----v------+
         | dm-thin    |
         |            |
         | 精简配置   |
         | 快照 CoW   |
         +------+-----+
                |
         +------v-----+
         | dm-integrity|
         |             |
         |  数据+Tag   |
         |  Journal    |
         +------------+
```

### 10.2 各 Target 注册与发现

每个 target 在模块初始化时调用 `dm_register_target()`，向 DM 核心注册 `struct target_type`：

```c
// 以 dm-verity 为例（dm-verity-target.c 末尾）
static struct target_type verity_target = {
    .name        = "verity",
    .version     = {1, 10, 0},
    .module      = THIS_MODULE,
    .ctr         = verity_ctr,
    .dtr         = verity_dtr,
    .map         = verity_map,
    .status      = verity_status,
    .prepare_ioctl = verity_prepare_ioctl,
    .iterate_devices = verity_iterate_devices,
    .io_hints    = verity_io_hints,
};
```

`dm_register_target()` 将其加入全局链表，`dmsetup` 通过 `DM_TABLE_LOAD` ioctl 在 table 行中指定 target 类型名称（如 `"verity"`），内核查找链表找到对应的 `target_type` 并调用其 `.ctr`。

### 10.3 依赖关系图

```
dm-verity
    |-- dm_bufio (哈希块缓存)
    |-- crypto/hash (sha256 等)
    |-- dm-verity-fec (Reed-Solomon FEC，可选)

dm-integrity
    |-- dm_bufio (元数据缓存)
    |-- crypto/hash (内部哈希)
    |-- crypto/skcipher (journal 加密)
    |-- dm-io (同步 IO)

dm-cache
    |-- dm-cache-metadata (B树持久化)
    |   |-- persistent-data/dm-btree
    |   |-- persistent-data/dm-space-map
    |-- dm-bio-prison-v2 (块级并发控制)
    |-- dm-kcopyd (异步块拷贝)
    |-- dm-cache-policy-smq (缓存策略)

dm-thin
    |-- dm-thin-metadata (B树持久化)
    |   |-- persistent-data/dm-btree
    |   |-- persistent-data/dm-space-map
    |-- dm-bio-prison-v1 (块级并发控制)
    |-- dm-kcopyd (CoW 块拷贝)
    |-- dm-deferred-set (快照 CoW 同步)
```

### 10.4 性能关键路径优化总结

| 优化技术 | 位置 | 说明 |
|---------|------|------|
| SRCU（Sleepable RCU） | dm.c: dm_get_live_table | 允许持锁期间睡眠，避免 classic RCU 的限制 |
| 静态分支（static branch） | dm.c: __map_bio 第 1421 行 | linear/stripe 直接调用，绕过间接函数指针 |
| dm_io 嵌入 tio | dm-core.h: dm_io.tio | 第一个 clone bio 无需额外分配 |
| per-CPU pending_io | dm-core.h: mapped_device | 减少原子操作的 CPU 缓存行竞争 |
| dm_bufio 缓存 | dm-verity | 哈希块缓存，避免重复从磁盘读取哈希树 |
| buffer_aux.hash_verified | dm-verity-target.c:84 | 验证过的哈希块无需重复验证 |
| use_sha256_lib 快速路径 | dm-verity: verity_hash | SHA-256 库直接调用，避免 crypto API 开销 |
| smq 随机化 | dm-cache-policy-smq | 防止扫描污染缓存 |
| bio_prison | dm-cache, dm-thin | 块级别细粒度锁，减少全局锁竞争 |

---

## 11. linear target：线性映射深度分析

### 11.1 概述与参数格式

linear target 是 DM 中最简单、最高效的 target 类型，实现在 `drivers/md/dm-linear.c`。它将虚拟设备上的一段连续 sector 区间映射到底层设备的某个偏移位置，本质上是地址平移。

**dmsetup table 格式：**
```
<起始sector> <长度> linear <设备路径> <设备起始offset>
```

示例：
```
0 2097152 linear /dev/sda 0
```

### 11.2 struct linear_c：最简私有数据

```c
// drivers/md/dm-linear.c:22
struct linear_c {
    struct dm_dev *dev;    // 底层真实设备句柄
    sector_t start;        // 在底层设备上的起始 sector 偏移
};
```

仅两个字段，结构极为简单，体现了 DM 框架的低开销设计。

### 11.3 构造器 linear_ctr

```c
// drivers/md/dm-linear.c:30
static int linear_ctr(struct dm_target *ti, unsigned int argc, char **argv)
{
    struct linear_c *lc;
    unsigned long long tmp;
    char dummy;
    int ret;

    if (argc != 2) {
        ti->error = "Invalid argument count";
        return -EINVAL;
    }

    lc = kmalloc_obj(*lc);
    if (lc == NULL) {
        ti->error = "Cannot allocate linear context";
        return -ENOMEM;
    }

    ret = -EINVAL;
    if (sscanf(argv[1], "%llu%c", &tmp, &dummy) != 1 || tmp != (sector_t)tmp) {
        ti->error = "Invalid device sector";
        goto bad;
    }
    lc->start = tmp;

    ret = dm_get_device(ti, argv[0], dm_table_get_mode(ti->table), &lc->dev);
    if (ret) {
        ti->error = "Device lookup failed";
        goto bad;
    }

    // 声明支持的 abnormal IO 类型：各类型均为 1 路（不拆分）
    ti->num_flush_bios = 1;
    ti->num_discard_bios = 1;
    ti->num_secure_erase_bios = 1;
    ti->num_write_zeroes_bios = 1;
    // flush 可绕过 map()，直接通过 flush_bypasses_map 优化
    ti->flush_bypasses_map = true;
    ti->private = lc;
    return 0;

bad:
    kfree(lc);
    return ret;
}
```

**`flush_bypasses_map = true`** 的含义：对于 PREFLUSH bio，DM core 不调用 `linear_map()`，而是直接向底层设备发送 flush，这优化了每次 fsync 等操作的延迟。

### 11.4 核心映射 linear_map

```c
// drivers/md/dm-linear.c:89
int linear_map(struct dm_target *ti, struct bio *bio)
{
    struct linear_c *lc = ti->private;

    bio_set_dev(bio, lc->dev->bdev);
    bio->bi_iter.bi_sector = linear_map_sector(ti, bio->bi_iter.bi_sector);

    return DM_MAPIO_REMAPPED;
}

static sector_t linear_map_sector(struct dm_target *ti, sector_t bi_sector)
{
    struct linear_c *lc = ti->private;
    // dm_target_offset(): bi_sector - ti->begin（转换为 target 内部偏移）
    return lc->start + dm_target_offset(ti, bi_sector);
}
```

映射公式：`物理sector = lc->start + (虚拟sector - ti->begin)`

整个 `linear_map()` 只做两件事：更换 bdev 指针、计算新的 sector 地址，然后返回 `DM_MAPIO_REMAPPED`，告知 DM core 直接提交这个 bio。代码路径极短，且由 `__map_bio()` 中的快速路径直接调用，是整个 DM 框架中性能最优的 target。

### 11.5 DAX 支持

linear target 支持 DAX（Direct Access），允许文件系统绕过 page cache 直接访问 NVDIMM（持久内存）：

```c
// drivers/md/dm-linear.c:162
static struct dax_device *linear_dax_pgoff(struct dm_target *ti, pgoff_t *pgoff)
{
    struct linear_c *lc = ti->private;
    sector_t sector = linear_map_sector(ti, *pgoff << PAGE_SECTORS_SHIFT);

    *pgoff = (get_start_sect(lc->dev->bdev) + sector) >> PAGE_SECTORS_SHIFT;
    return lc->dev->dax_dev;
}
```

通过转换 pgoff（页帧号）到底层设备的对应页帧，使 DAX 读写可以透过 linear 层直达物理设备。

### 11.6 linear target 完整 target_type 注册

```c
// drivers/md/dm-linear.c:202
static struct target_type linear_target = {
    .name   = "linear",
    .version = {1, 5, 0},
    .features = DM_TARGET_PASSES_INTEGRITY | DM_TARGET_NOWAIT |
                DM_TARGET_ZONED_HM | DM_TARGET_PASSES_CRYPTO |
                DM_TARGET_ATOMIC_WRITES,
    .report_zones = linear_report_zones,
    .module = THIS_MODULE,
    .ctr    = linear_ctr,
    .dtr    = linear_dtr,
    .map    = linear_map,
    .status = linear_status,
    .prepare_ioctl = linear_prepare_ioctl,
    .iterate_devices = linear_iterate_devices,
    .direct_access = linear_dax_direct_access,
    .dax_zero_page_range = linear_dax_zero_page_range,
    .dax_recovery_write = linear_dax_recovery_write,
};
```

**特性标志解析：**
- `DM_TARGET_PASSES_INTEGRITY`：透传块完整性元数据（T10 DIF/DIX）
- `DM_TARGET_NOWAIT`：支持 `REQ_NOWAIT` 标志，即非阻塞 IO
- `DM_TARGET_ZONED_HM`：支持主机管理分区设备（ZBD）
- `DM_TARGET_PASSES_CRYPTO`：支持内联加密透传（用于 Android 文件系统加密）
- `DM_TARGET_ATOMIC_WRITES`：支持原子写操作

### 11.7 ioctl 转发规则

```c
// drivers/md/dm-linear.c:122
static int linear_prepare_ioctl(struct dm_target *ti, struct block_device **bdev,
                                unsigned int cmd, unsigned long arg,
                                bool *forward)
{
    struct linear_c *lc = ti->private;
    struct dm_dev *dev = lc->dev;

    *bdev = dev->bdev;

    // 只有在完整映射整个底层设备（无偏移、长度相同）时才透传 ioctl
    if (lc->start || ti->len != bdev_nr_sectors(dev->bdev))
        return 1;  // 返回 1：需要 CAP_SYS_RAWIO 才能转发
    return 0;      // 返回 0：可以直接转发
}
```

当 linear target 只是底层设备的一个分区（有偏移或不是全设备）时，某些 ioctl（如 `HDIO_GETGEO`）可能返回不正确的结果，因此需要额外的权限检查。

---

## 12. striped target：条带化映射深度分析

### 12.1 概述

striped target（又称 dm-stripe）将数据按固定大小的 chunk 轮流分布到多个设备上，等同于 RAID-0。它提升顺序读写带宽（多设备并行），但不提供冗余保护。

**dmsetup table 格式：**
```
<start> <len> striped <条带数> <chunk_size> <dev1> <offset1> <dev2> <offset2> ...
```

示例（2 路条带，chunk=128 扇区）：
```
0 2097152 striped 2 128 /dev/sda 0 /dev/sdb 0
```

### 12.2 struct stripe_c：核心数据结构

```c
// drivers/md/dm-stripe.c:31
struct stripe_c {
    uint32_t stripes;          // 条带数量（并联设备数）
    int stripes_shift;         // log2(stripes)，若不是 2 的幂则为 -1

    sector_t stripe_width;     // 每个设备上的 sector 宽度（= len / stripes）

    uint32_t chunk_size;       // chunk 大小（扇区数）
    int chunk_size_shift;      // log2(chunk_size)，若不是 2 的幂则为 -1

    struct dm_target *ti;      // 所属 target，用于触发事件

    struct work_struct trigger_event;  // 触发 DM 事件的工作项

    struct stripe stripe[] __counted_by(stripes);  // 各条带设备数组（柔性数组）
};

struct stripe {
    struct dm_dev *dev;           // 该条带对应的块设备
    sector_t physical_start;      // 在该设备上的起始 sector
    atomic_t error_count;         // 累计错误计数
};
```

`stripes_shift` 和 `chunk_size_shift` 的值：
- 若对应值是 2 的幂，存储其 log2 值（用位移代替除法，提升性能）
- 若不是 2 的幂，设为 -1，使用通用的 `sector_div()` 路径

### 12.3 条带计算核心算法 stripe_map_sector

```c
// drivers/md/dm-stripe.c:202
static void stripe_map_sector(struct stripe_c *sc, sector_t sector,
                              uint32_t *stripe, sector_t *result)
{
    sector_t chunk = dm_target_offset(sc->ti, sector);
    sector_t chunk_offset;

    // 步骤 1：计算 chunk 内偏移（sector 在 chunk 内的位置）
    if (sc->chunk_size_shift < 0)
        chunk_offset = sector_div(chunk, sc->chunk_size);
    else {
        chunk_offset = chunk & (sc->chunk_size - 1);  // 位运算快速取模
        chunk >>= sc->chunk_size_shift;               // 位移快速除法
    }

    // 步骤 2：计算目标条带号（chunk 所在的条带）
    if (sc->stripes_shift < 0)
        *stripe = sector_div(chunk, sc->stripes);
    else {
        *stripe = chunk & (sc->stripes - 1);           // 位运算取模
        chunk >>= sc->stripes_shift;                   // 位移除法
    }

    // 步骤 3：计算在目标设备上的 sector 地址
    if (sc->chunk_size_shift < 0)
        chunk *= sc->chunk_size;
    else
        chunk <<= sc->chunk_size_shift;                // 复原为 sector 数

    *result = chunk + chunk_offset;
}
```

**条带映射示意图（2 路条带，chunk=4 扇区）：**

```
虚拟设备 sector 地址：
0  1  2  3  | 4  5  6  7  | 8  9 10 11 | 12 13 14 15 | ...
<-- chunk0 -->  <-- chunk1 -->  <-- chunk2 -->  <-- chunk3 -->

条带分配：
chunk0  --> stripe[0]  (sector 0-3 @ dev0)
chunk1  --> stripe[1]  (sector 0-3 @ dev1)
chunk2  --> stripe[0]  (sector 4-7 @ dev0)
chunk3  --> stripe[1]  (sector 4-7 @ dev1)

物理布局：
dev0: [chunk0][chunk2][chunk4]...  sector: 0  1  2  3  | 4  5  6  7
dev1: [chunk1][chunk3][chunk5]...  sector: 0  1  2  3  | 4  5  6  7
```

### 12.4 stripe_map：bio 映射函数

```c
// drivers/md/dm-stripe.c:272
int stripe_map(struct dm_target *ti, struct bio *bio)
{
    struct stripe_c *sc = ti->private;
    uint32_t stripe;
    unsigned int target_bio_nr;

    // flush bio：轮流发往每个条带设备
    if (bio->bi_opf & REQ_PREFLUSH) {
        target_bio_nr = dm_bio_get_target_bio_nr(bio);
        BUG_ON(target_bio_nr >= sc->stripes);
        bio_set_dev(bio, sc->stripe[target_bio_nr].dev->bdev);
        return DM_MAPIO_REMAPPED;
    }

    // discard/secure_erase/write_zeroes：需要发往所有条带的对应范围
    if (unlikely(bio_op(bio) == REQ_OP_DISCARD) ||
        unlikely(bio_op(bio) == REQ_OP_SECURE_ERASE) ||
        unlikely(bio_op(bio) == REQ_OP_WRITE_ZEROES)) {
        target_bio_nr = dm_bio_get_target_bio_nr(bio);
        BUG_ON(target_bio_nr >= sc->stripes);
        return stripe_map_range(sc, bio, target_bio_nr);
    }

    // 普通读写：计算目标条带和 sector 地址
    stripe_map_sector(sc, bio->bi_iter.bi_sector,
                      &stripe, &bio->bi_iter.bi_sector);

    bio->bi_iter.bi_sector += sc->stripe[stripe].physical_start;
    bio_set_dev(bio, sc->stripe[stripe].dev->bdev);

    return DM_MAPIO_REMAPPED;
}
```

**flush bio 的多路处理**：因为 striped target 在构造时设置了 `ti->num_flush_bios = stripes`，DM core 会自动将一个 flush bio 复制成 `stripes` 份，分别调用 `stripe_map()`，`target_bio_nr` 依次为 0, 1, ..., stripes-1，每路 flush 分别发往对应的条带设备。

### 12.5 max_io_len 与 bio 拆分

```c
// drivers/md/dm-stripe.c:150
r = dm_set_target_max_io_len(ti, chunk_size);
```

设置 `ti->max_io_len = chunk_size` 后，DM core 在 `__split_and_process_bio()` 中会自动确保每个 clone bio 不跨越 chunk 边界，保证 `stripe_map()` 得到的 bio 不需要额外拆分。

### 12.6 错误处理与 trigger_event

当某个条带设备发生 IO 错误时，`stripe_end_io()` 增加对应的 `error_count`，并调度 `trigger_event` 工作项：

```c
// drivers/md/dm-stripe.c:54
static void trigger_event(struct work_struct *work)
{
    struct stripe_c *sc = container_of(work, struct stripe_c, trigger_event);
    dm_table_event(sc->ti->table);  // 触发 DM 事件，通知用户空间
}
```

`dm_table_event()` 会递增 `mapped_device.event_nr` 并唤醒等待 `DM_DEV_WAIT` ioctl 的用户空间进程，使 LVM2 等工具能够得知底层设备状态变化。

---

## 13. dm-crypt：透明磁盘加密

### 13.1 设计目标与应用场景

dm-crypt 对块设备上的所有数据进行透明加解密。典型应用：
- **LUKS（Linux Unified Key Setup）**：Linux 标准磁盘加密，由 cryptsetup 工具管理
- **Android FDE/FBE**：Android 全盘加密（File-Based Encryption 改用 fscrypt，但早期版本使用 dm-crypt）
- **BitLocker 兼容模式**：通过 `tcw`/`eboiv`/`elephant` IV 模式

### 13.2 struct crypt_config：加密配置核心结构

```c
// drivers/md/dm-crypt.c:158
struct crypt_config {
    struct dm_dev *dev;          // 底层加密设备
    sector_t start;              // 在底层设备的起始 sector

    struct percpu_counter n_allocated_pages;  // per-CPU 页面计数

    struct workqueue_struct *io_queue;     // IO 工作队列（提交/完成 bio）
    struct workqueue_struct *crypt_queue;  // 加解密工作队列

    spinlock_t write_thread_lock;
    struct task_struct *write_thread;   // 写入线程（保证写顺序）
    struct rb_root write_tree;          // 按 sector 排序的待写 IO 红黑树

    char *cipher_string;         // 加密算法字符串，如 "aes-xts-plain64"
    char *cipher_auth;           // 认证算法（AEAD 模式使用）
    char *key_string;            // 密钥（十六进制字符串或 keyring 引用）

    const struct crypt_iv_operations *iv_gen_ops;  // IV 生成操作集
    union {
        struct iv_benbi_private benbi;
        struct iv_lmk_private lmk;
        struct iv_tcw_private tcw;
        struct iv_elephant_private elephant;
    } iv_gen_private;
    u64 iv_offset;               // IV 计算的 sector 偏移
    unsigned int iv_size;        // IV 大小（字节）
    unsigned short sector_size;  // 加密块大小（默认 512，可设为 4096）
    unsigned char sector_shift;  // log2(sector_size / 512)

    union {
        struct crypto_skcipher **tfms;   // skcipher 变换数组（多 CPU 并发）
        struct crypto_aead **tfms_aead;  // AEAD 变换数组
    } cipher_tfm;
    unsigned int tfms_count;     // 变换实例数量（= CPU 数）
    unsigned long cipher_flags;  // CRYPT_MODE_INTEGRITY_AEAD 等

    unsigned int dmreq_start;    // dm_crypt_request 在 skcipher_request 中的偏移
    unsigned int per_bio_data_size; // 每个 bio 的私有数据大小

    unsigned long flags;         // DM_CRYPT_SUSPENDED 等运行时标志
    unsigned int key_size;       // 密钥长度（字节）
    unsigned int key_parts;      // 密钥独立分区数
    unsigned int key_extra_size; // 额外密钥长度
    unsigned int key_mac_size;   // MAC 密钥大小（authenc 模式）

    unsigned int integrity_tag_size;  // 完整性 tag 大小
    unsigned int integrity_iv_size;   // 完整性 IV 大小
    unsigned int used_tag_size;
    unsigned int tuple_size;

    unsigned int tag_pool_max_sectors;
    mempool_t tag_pool;   // 完整性 tag 内存池
    mempool_t req_pool;   // 加密请求内存池
    mempool_t page_pool;  // 数据页面内存池

    struct bio_set bs;
    struct mutex bio_alloc_lock;

    u8 *authenc_key;  // authenc() 格式的密钥空间
    u8 key[] __counted_by(key_size);  // 实际密钥数据（柔性数组）
};
```

### 13.3 IV 生成算法详解

IV（Initialization Vector，初始化向量）决定每个扇区的加密独立性：

```
IV 生成模式对比：

plain    : IV = 低32位 sector 号
           代码: *(__le32 *)iv = cpu_to_le32(dmreq->iv_sector & 0xffffffff)
           [dm-crypt.c:362] 简单快速，但 sector >= 2^32 时发生回绕

plain64  : IV = 64位 sector 号（小端）
           代码: *(__le64 *)iv = cpu_to_le64(dmreq->iv_sector)
           [dm-crypt.c:371] 推荐用于大设备

plain64be: IV = 64位 sector 号（大端）
           [dm-crypt.c:379]

essiv    : IV = Encrypt(sector_num, hash(key))
           由 crypto API 处理（已废弃单独实现），现通过 essiv(aes,...) 变换
           [dm-crypt.c:389] 防止 watermarking 攻击

benbi    : IV = big-endian "narrow block count" (for LRW-32-AES)
           [dm-crypt.c:437]

null     : IV = 全零（兼容旧设备，不推荐新设备使用）
           [dm-crypt.c:450]

lmk      : Loop-AES 兼容（version 2/3）
           [dm-crypt.c:466] FIPS 禁用（使用 MD5）

tcw      : TrueCrypt < 4.1 兼容
           [dm-crypt.c:629] 含 XTS whitening，有 watermarking 漏洞

random   : 随机 IV（仅写时使用，需 integrity tag 存储 IV）
           [dm-crypt.c:708]

eboiv    : BitLocker CBC 模式 IV（加密字节偏移）
           代码: Encrypt(sector_byte_offset, key)
           [dm-crypt.c:716]

elephant : BitLocker CBC+Elephant Diffuser
           [dm-crypt.c:774] 含 Diffuser-A 和 Diffuser-B 算法
```

### 13.4 加密请求内存布局

dm-crypt 精心设计了每个加密请求在内存中的布局：

```
  每个 crypt_convert_block 请求的内存分布：
  +----------------------------+
  | skcipher_request / AEAD    |  <- ctx->r.req（从 req_pool 分配）
  |   context                  |
  |   padding (对齐)           |
  +----------------------------+
  | dm_crypt_request           |  <- dmreq_of_req(cc, req)
  |   ctx ptr                  |
  |   sg_in[4]                 |
  |   sg_out[4]                |
  |   iv_sector                |
  |   padding (对齐)           |
  +----------------------------+
  | IV (iv_of_dmreq)           |  <- 加密变换使用的 IV
  +----------------------------+
  | org_iv                     |  <- 原始 IV（post 操作需要）
  +----------------------------+
  | iv_tag                     |  <- 存储在 integrity metadata 中的 IV（可选）
  +----------------------------+
  | sector (8 bytes)           |  <- sector 号（用于 AEAD AAD）
  +----------------------------+
```

`dmreq_start` 字段保存了 `dm_crypt_request` 相对于 `skcipher_request` 开始的偏移，在 ctr 中通过对齐计算确定（dm-crypt.c 第 208 行注释）。

### 13.5 加密转换循环 crypt_convert

```c
// drivers/md/dm-crypt.c:1550
static blk_status_t crypt_convert(struct crypt_config *cc,
                         struct convert_context *ctx, bool atomic, bool reset_pending)
{
    unsigned int sector_step = cc->sector_size >> SECTOR_SHIFT;
    int r;

    if (reset_pending)
        atomic_set(&ctx->cc_pending, 1);

    while (ctx->iter_in.bi_size && ctx->iter_out.bi_size) {
        r = crypt_alloc_req(cc, ctx);
        if (r) {
            complete(&ctx->restart);
            return BLK_STS_DEV_RESOURCE;
        }

        atomic_inc(&ctx->cc_pending);

        if (crypt_integrity_aead(cc))
            r = crypt_convert_block_aead(cc, ctx, ctx->r.req_aead, ctx->tag_offset);
        else
            r = crypt_convert_block_skcipher(cc, ctx, ctx->r.req, ctx->tag_offset);

        switch (r) {
        case -EBUSY:     // crypto 驱动队列满，等待后继续
            wait_for_completion(&ctx->restart);
            reinit_completion(&ctx->restart);
            fallthrough;
        case -EINPROGRESS:  // 异步处理中，继续下一块
            ctx->r.req = NULL;
            ctx->tag_offset++;
            ctx->cc_sector += sector_step;
            continue;
        case 0:          // 同步完成
            atomic_dec(&ctx->cc_pending);
            ctx->cc_sector += sector_step;
            ctx->tag_offset++;
            if (!atomic)
                cond_resched();  // 非中断上下文允许调度
            continue;
        case -EBADMSG:   // AEAD 认证失败（数据被篡改）
            return BLK_STS_PROTECTION;
        default:         // 其他错误
            return BLK_STS_IOERR;
        }
    }
    return 0;
}
```

**多 tfm 实例（`tfms_count`）**：dm-crypt 为每个 CPU 分配一个独立的加密变换实例（`cipher_tfm.tfms[cpu]`），并通过 `key_index = ctx->cc_sector & (cc->tfms_count - 1)` 选择变换，以便多核并行加解密而不产生锁竞争。

### 13.6 写顺序保证

写 IO 需要按 sector 顺序提交到底层设备（否则可能与异步写乱序），dm-crypt 使用一个专用写入线程（`write_thread`）和红黑树（`write_tree`）来保证：

```
写入 IO 流程：
  kcryptd_crypt_write_io_submit()
      |
      | 加密完成后，插入 write_tree（按 sector 排序）
      |
      v
  kcryptd_crypt_write_continue()
      |
      | 检查 write_tree 中是否有连续的（顺序的）条目
      | 找到 -> 取出并提交
      | 有间隙 -> 等待前面的 IO 完成
      v
  submit_bio_noacct(clone)
```

这类似于 TCP 的序列号重排，确保磁盘上的数据不因并行加密导致乱序。

### 13.7 AEAD 模式（认证加密）

当 cipher_string 包含认证算法（如 `authenc(hmac(sha256),aes-cbc-essiv:sha256)`）时，dm-crypt 切换到 AEAD 模式：

- 加密时附加 MAC（消息认证码）到 integrity metadata
- 解密时验证 MAC，失败返回 `-EBADMSG`（映射为 `BLK_STS_PROTECTION`）
- 需要底层设备支持 integrity metadata（如 T10 DIF 或 dm-integrity）

此模式提供加密+认证双重保护，防止密文被静默篡改。

### 13.8 密钥管理

dm-crypt 支持多种密钥来源：
- **直接十六进制**：`:64:<hex_key>` 格式
- **Linux keyring**：`:32:logon:my_key_desc`，从内核 keyring 中读取
- **加密密钥**（encrypted key type）：`:<key_size>:encrypted:<key_desc>`
- **可信密钥**（trusted key type）：由 TPM 保护的密钥

密钥加载通过 `crypt_set_key()` 完成（dm-crypt.c 第 2800 行附近），支持运行时密钥替换（`dmsetup message ... key set <new_key>`）。

---

## 14. multipath target：多路径 IO

### 14.1 设计目标

multipath target 将多条到达同一物理存储的路径（通常是不同 HBA 或网络链路）聚合为一个虚拟设备，提供：
- **高可用**：路径故障时自动切换到其他路径
- **负载均衡**：IO 分散到多条路径并行处理

### 14.2 核心数据结构层次

```
multipath（整个多路径设备）
    |
    +-- priority_groups（优先级组列表）
          |
          +-- priority_group（单个优先级组）
                |
                +-- path_selector（路径选择算法）
                |
                +-- pgpaths（该组内的路径列表）
                      |
                      +-- pgpath（单条路径）
                            |
                            +-- dm_path（路径：设备+统计）
```

### 14.3 struct multipath：多路径设备上下文

```c
// drivers/md/dm-mpath.c:73
struct multipath {
    unsigned long flags;          // MPATHF_QUEUE_IO 等标志位
    spinlock_t lock;
    enum dm_queue_mode queue_mode;

    struct pgpath *current_pgpath;       // 当前正在使用的路径
    struct priority_group *current_pg;   // 当前优先级组
    struct priority_group *next_pg;      // 待切换到的优先级组
    struct priority_group *last_probed_pg;

    atomic_t nr_valid_paths;          // 可用路径总数
    unsigned int nr_priority_groups;
    struct list_head priority_groups;

    const char *hw_handler_name;      // SCSI 设备处理器（如 "alua"）
    char *hw_handler_params;
    wait_queue_head_t pg_init_wait;   // 等待 pg_init 完成
    wait_queue_head_t probe_wait;
    unsigned int pg_init_retries;     // pg_init 重试次数
    unsigned int pg_init_delay_msecs; // pg_init 重试延迟
    atomic_t pg_init_in_progress;
    atomic_t pg_init_count;

    struct mutex work_mutex;
    struct work_struct trigger_event;
    struct dm_target *ti;

    struct work_struct process_queued_bios;
    struct bio_list queued_bios;  // 路径全部不可用时的 bio 队列

    struct timer_list nopath_timer;  // queue_if_no_path 超时定时器
    bool is_suspending;
};
```

### 14.4 路径选择流程

```c
// drivers/md/dm-mpath.c:402
static struct pgpath *choose_pgpath(struct multipath *m, size_t nr_bytes)
{
    // 步骤1：尝试当前优先级组（多数情况下成功）
    pg = READ_ONCE(m->current_pg);
    if (pg) {
        pgpath = choose_path_in_pg(m, pg, nr_bytes);
        if (!IS_ERR_OR_NULL(pgpath))
            return pgpath;
    }

    // 步骤2：检查是否需要切换优先级组（next_pg 已设置）
    if (READ_ONCE(m->next_pg)) {
        pg = m->next_pg;
        m->next_pg = NULL;
        pgpath = choose_path_in_pg(m, pg, nr_bytes);
        if (!IS_ERR_OR_NULL(pgpath))
            return pgpath;
    }

    // 步骤3：遍历所有优先级组
    //   - 第一遍：跳过被 bypass 的组
    //   - 第二遍：仅尝试被 bypass 的组（最后手段）
    do {
        list_for_each_entry(pg, &m->priority_groups, list) {
            if (pg->bypassed == !!bypassed)
                continue;
            pgpath = choose_path_in_pg(m, pg, nr_bytes);
            if (!IS_ERR_OR_NULL(pgpath))
                return pgpath;
        }
    } while (bypassed--);

    return NULL;  // 无可用路径
}
```

`choose_path_in_pg()` 调用 `pg->ps.type->select_path(&pg->ps, nr_bytes)` 委托给具体的路径选择算法。

### 14.5 路径选择算法（Path Selector）

**路径选择器注册框架（`drivers/md/dm-path-selector.c`）：**

```c
// dm-path-selector.c:27
static LIST_HEAD(_path_selectors);  // 全局路径选择器链表
static DECLARE_RWSEM(_ps_lock);     // 读写信号量保护链表

// 注册新的路径选择器类型
int dm_register_path_selector(struct path_selector_type *pst);
// 查找并引用路径选择器（找不到时尝试 request_module("dm-%s", name)）
struct path_selector_type *dm_get_path_selector(const char *name);
```

**内置路径选择算法对比：**

| 选择器 | 文件 | 算法 | 适用场景 |
|--------|------|------|----------|
| round-robin | dm-ps-round-robin.c | 轮询，每路 `repeat_count` 次后切换 | 同质路径，简单均衡 |
| queue-length | dm-ps-queue-length.c | 选择进行中 IO 最少的路径 | 路径延迟相近 |
| service-time | dm-ps-service-time.c | 选择估算完成时间最短的路径 | 路径带宽不同 |
| historical-service-time | dm-ps-historical-service-time.c | 指数移动平均历史服务时间 | 带宽波动大 |
| io-affinity | dm-ps-io-affinity.c | 按 CPU NUMA 节点就近选路径 | NUMA 架构 |

**round-robin 核心数据结构：**
```c
// dm-ps-round-robin.c:29
struct path_info {
    struct list_head list;
    struct dm_path *path;
    unsigned int repeat_count;  // 每条路径连续使用多少次
};

struct selector {
    struct list_head valid_paths;    // 可用路径（循环链表）
    struct list_head invalid_paths;  // 失效路径
    spinlock_t lock;
};
```

**queue-length 核心数据结构：**
```c
// dm-ps-queue-length.c:36
struct path_info {
    struct list_head list;
    struct dm_path *path;
    unsigned int repeat_count;
    atomic_t qlen;  // 该路径上正在进行的 IO 数量（原子计数）
};
```
每次选路时找 `qlen` 最小的路径；IO 完成时 `qlen--`。

**service-time 核心数据结构：**
```c
// dm-ps-service-time.c:32
struct path_info {
    struct list_head list;
    struct dm_path *path;
    unsigned int repeat_count;
    unsigned int relative_throughput;    // 相对吞吐量（1~100）
    atomic_t in_flight_size;             // 正在进行的 IO 总字节数
};
```
选路时估算：`estimated_time = in_flight_size / relative_throughput`，选最小值。

### 14.6 bio-based 映射流程

```c
// drivers/md/dm-mpath.c:638
static int __multipath_map_bio(struct multipath *m, struct bio *bio,
                               struct dm_mpath_io *mpio)
{
    struct pgpath *pgpath = __map_bio(m, bio);

    if (IS_ERR(pgpath))
        return DM_MAPIO_SUBMITTED;  // bio 已入队，等待路径恢复

    if (!pgpath) {
        if (__must_push_back(m))
            return DM_MAPIO_REQUEUE;
        dm_report_EIO(m);
        return DM_MAPIO_KILL;
    }

    mpio->pgpath = pgpath;

    if (dm_ps_use_hr_timer(pgpath->pg->ps.type))
        mpio->start_time_ns = ktime_get_ns();  // 记录开始时间（用于 service-time）

    bio->bi_status = 0;
    bio_set_dev(bio, pgpath->path.dev->bdev);  // 路由到选择的路径设备
    bio->bi_opf |= REQ_FAILFAST_TRANSPORT;     // 路径故障时快速失败

    if (pgpath->pg->ps.type->start_io)
        pgpath->pg->ps.type->start_io(&pgpath->pg->ps, &pgpath->path, mpio->nr_bytes);

    return DM_MAPIO_REMAPPED;
}
```

`REQ_FAILFAST_TRANSPORT` 确保路径故障时 IO 立即以错误完成，而非无限重试，使 multipath 能够快速切换路径。

### 14.7 路径故障与恢复

**路径故障检测：** `multipath_end_io()` 在 IO 完成时检查错误状态，若检测到 `BLK_STS_TRANSPORT` 等错误，调用 `activate_or_offline_path(pgpath)` 触发路径探测。

**pg_init 机制：** 当切换优先级组时，若配置了 `hw_handler`（如 `alua`），需要先对新路径组执行初始化（发送 SCSI 命令切换 Target Port Group 状态）。`__pg_init_all_paths()` 为每条路径调度 `activate_path_work`。

**queue_if_no_path：** 所有路径均不可用时的行为：
```
MPATHF_QUEUE_IF_NO_PATH 置位时：
    bio 入队 m->queued_bios，等待路径恢复

queue_if_no_path_timeout_secs 超时后：
    timer_list 触发 queue_if_no_path_timeout_work()
    关闭排队，所有等待的 bio 以 -EIO 完成
```

### 14.8 request-based vs bio-based 模式

multipath 同时支持两种 IO 模型：

```
request-based（默认，适合 SCSI）：
    dm_queue_mode = DM_TYPE_REQUEST_BASED
    map 函数：multipath_clone_and_map(ti, rq, ...)
    使用 blk-mq 克隆 request，直接发往路径设备的队列
    优点：可以利用 SCSI 层的 TCQ/NCQ 特性

bio-based（较新，更通用）：
    dm_queue_mode = DM_TYPE_BIO_BASED
    map 函数：multipath_map_bio(ti, bio)
    在 bio 层面操作，兼容更多设备类型
```

---

## 15. dm_table B 树索引深度分析

### 15.1 B 树布局

dm_table 使用定制的 B 树索引加速 sector -> target 的查找，定义在 `drivers/md/dm-table.c`：

```c
// drivers/md/dm-table.c:30
#define NODE_SIZE L1_CACHE_BYTES              // 一个节点的大小 = L1 缓存行大小
#define KEYS_PER_NODE (NODE_SIZE / sizeof(sector_t))  // 每个节点的键数
#define CHILDREN_PER_NODE (KEYS_PER_NODE + 1)         // 每个节点的子节点数
```

在典型系统中（64 字节 L1 缓存行，`sector_t` = 8 字节）：
- `KEYS_PER_NODE = 8`
- `CHILDREN_PER_NODE = 9`

**B 树构建（`dm_table_complete()`）：**

```
dm_table 的 B 树是在 table 全部 target 加入后，一次性构建的：

highs[] 数组（有序，每个 target 的结束 sector）：
  [h0][h1][h2]...[hN]     <- 叶子层，直接对应 targets[]

level[depth-2]（倒数第二层索引）：
  每个节点存储 KEYS_PER_NODE 个 high 值，指向下一层

level[0]（根层，depth-1 层的子树根）：
  ...
```

**`setup_btree_index()`（dm-table.c 第 85 行）：** 从下往上逐层构建，每层节点的值是其最右子树的最大 key。

### 15.2 target 查找 dm_table_find_target

```c
// 查找过程（伪代码，实际在 dm-table.c 中内联展开）
struct dm_target *dm_table_find_target(struct dm_table *t, sector_t sector)
{
    unsigned int l, n = 0, k;
    sector_t *node;

    // 逐层向下
    for (l = 0; l < t->depth - 1; l++) {
        n = get_child(n, 0);
        node = get_node(t, l, n);
        // 在节点内线性扫描（节点很小，L1 缓存友好）
        for (k = 0; k < KEYS_PER_NODE; k++)
            if (node[k] >= sector)
                break;
        n = get_child(n, k);
    }

    // 叶子层：在 highs[] 中找到对应 target
    return &t->targets[(highs 中的索引)];
}
```

**性能特点：**
- 每层只需遍历 `KEYS_PER_NODE = 8` 个值（一个缓存行），极度缓存友好
- B 树深度 = `ceil(log_9(num_targets))`，1000 个 target 只需约 3 层
- 实际绝大多数使用场景（1~100 个 target）只需 1~2 层

### 15.3 table 的 active/inactive 切换

dm_ioctl.c 维护每个 `mapped_device` 的双缓冲 table：

```
hash_cell.new_map   <- inactive table（DM_TABLE_LOAD 写入）
mapped_device.map   <- active table（通过 SRCU 保护访问）

DM_TABLE_LOAD：
    解析 target 参数，调用各 target->ctr()
    结果存入 hc->new_map（不影响当前 IO）

DM_DEV_SUSPEND + DM_DEV_RESUME（do_resume）：
    dm_suspend(md)      -- 等待所有进行中的 IO 完成
    dm_swap_table(md, new_map)  -- 原子替换 md->map
    dm_resume(md)       -- 重新允许 IO

    old_map = 原来的 active table
    dm_table_destroy(old_map)  -- 释放旧 table，调用各 target->dtr()
```

`dm_swap_table()` 使用 `srcu_read_lock` / `synchronize_srcu()` 保证：
1. 旧 table 下所有 IO 的 SRCU 读锁都被释放（所有进行中的 IO 已完成）
2. 新 table 对新 IO 立即可见

---

## 16. ioctl 接口内核实现细节

### 16.1 设备名称空间：hash_cell 红黑树

`dm-ioctl.c` 使用两棵红黑树维护设备名称空间（第 64-65 行）：

```c
// drivers/md/dm-ioctl.c:64
static struct rb_root name_rb_tree = RB_ROOT;   // 按名称索引
static struct rb_root uuid_rb_tree = RB_ROOT;   // 按 UUID 索引
```

每个 `mapped_device` 对应一个 `hash_cell`：

```c
// drivers/md/dm-ioctl.c:44
struct hash_cell {
    struct rb_node name_node;  // 名称红黑树节点
    struct rb_node uuid_node;  // UUID 红黑树节点
    bool name_set;
    bool uuid_set;

    char *name;                // 设备名（如 "vg0-lv0"）
    char *uuid;                // UUID（如 "LVM-xxxxxx"）
    struct mapped_device *md;
    struct dm_table *new_map;  // 等待激活的 inactive table
};
```

查找时三种方式任选（`__find_device_hash_cell()`，dm-ioctl.c 第 914 行）：
1. 优先 UUID 精确匹配（`__get_uuid_cell()`）
2. 其次名称精确匹配（`__get_name_cell()`）
3. 最后设备号匹配（`__get_dev_cell()`）

### 16.2 DM_DEV_CREATE 实现

```c
// drivers/md/dm-ioctl.c:879
static int dev_create(struct file *filp, struct dm_ioctl *param, size_t param_size)
{
    int r, m = DM_ANY_MINOR;
    struct mapped_device *md;

    r = check_name(param->name);  // 检查名称合法性（不含'/'，不为"control"/"."/"..""）
    if (r)
        return r;

    if (param->flags & DM_PERSISTENT_DEV_FLAG)
        m = MINOR(huge_decode_dev(param->dev));  // 使用用户指定的设备号

    r = dm_create(m, &md);  // 分配 mapped_device，创建 gendisk
    if (r)
        return r;

    // 注册到名称+UUID 红黑树
    r = dm_hash_insert(param->name, *param->uuid ? param->uuid : NULL, md);
    if (r) {
        dm_put(md);
        dm_destroy(md);
        return r;
    }

    __dev_status(md, param);  // 回填设备状态到 dm_ioctl 结构
    dm_put(md);
    return 0;
}
```

### 16.3 DM_TABLE_LOAD 实现流程

`table_load()`（dm-ioctl.c，位于 dev_create 之后约 100 行）的处理步骤：

```
table_load(filp, param, param_size)
    |
    | 1. find_device() 根据 param 找到 mapped_device
    |
    | 2. dm_table_create(&t, mode, num_targets, md)
    |    分配 dm_table，初始化 highs[]/targets[] 数组
    |
    | 3. 解析 param->data_start 后面的 dm_target_spec 数组
    |    每个 target_spec：
    |      struct dm_target_spec {
    |          __u64 sector_start;
    |          __u64 length;
    |          __s32 status;
    |          __u32 next;        // 下一个 spec 的偏移
    |          char target_type[16];
    |      };
    |      后跟 target 参数字符串（空格分隔）
    |
    | 4. 对每个 target：
    |    dm_get_target_type(target_type_name) --> 找到 target_type
    |    dm_table_add_target(t, type, start, len, params)
    |        --> ti->type->ctr(ti, argc, argv)
    |
    | 5. dm_table_complete(t)
    |    --> 构建 B 树索引
    |    --> 验证 table 完整性（sector 连续、无重叠）
    |
    | 6. 将 t 存入 hc->new_map（不立即激活）
    |
    | 注：激活需要单独的 DM_DEV_SUSPEND(resume flag)
```

### 16.4 DM_DEV_SUSPEND / DM_DEV_RESUME 流程

```c
// drivers/md/dm-ioctl.c:1251
static int dev_suspend(struct file *filp, struct dm_ioctl *param, size_t param_size)
{
    if (param->flags & DM_SUSPEND_FLAG)
        return do_suspend(param);   // suspend: 阻塞 IO，等待完成

    return do_resume(param);        // resume: 可能切换 table，重启 IO
}
```

`do_resume()` 中的关键步骤（dm-ioctl.c 第 1149 行）：
1. 取出 `hc->new_map`（若有）
2. 若设备未 suspend，先 suspend（阻塞新 IO，等待进行中 IO 完成）
3. `dm_swap_table(md, new_map)` 原子替换 table
4. 根据新 table 的 mode 设置磁盘只读/读写属性
5. `dm_resume(md)` 重启 IO 接受
6. 发送 kobject uevent（KOBJ_CHANGE）通知用户空间

### 16.5 ioctl 分发表

dm-ioctl.c 中的 ioctl 分发使用函数指针表：

```c
// drivers/md/dm-ioctl.c（近末尾处）
static const struct {
    const char *name;
    unsigned int cmd;
    ioctl_fn fn;
} _cmd_table[] = {
    { "version",      DM_VERSION_CMD,       NULL        },
    { "remove_all",   DM_REMOVE_ALL_CMD,    remove_all  },
    { "list_devices", DM_LIST_DEVICES_CMD,  list_devices},
    { "dev_create",   DM_DEV_CREATE_CMD,    dev_create  },
    { "dev_remove",   DM_DEV_REMOVE_CMD,    dev_remove  },
    { "dev_rename",   DM_DEV_RENAME_CMD,    dev_rename  },
    { "dev_suspend",  DM_DEV_SUSPEND_CMD,   dev_suspend },
    { "dev_status",   DM_DEV_STATUS_CMD,    dev_status  },
    { "dev_wait",     DM_DEV_WAIT_CMD,      dev_wait    },
    { "table_load",   DM_TABLE_LOAD_CMD,    table_load  },
    { "table_clear",  DM_TABLE_CLEAR_CMD,   table_clear },
    { "table_deps",   DM_TABLE_DEPS_CMD,    table_deps  },
    { "table_status", DM_TABLE_STATUS_CMD,  table_status},
    { "list_versions",DM_LIST_VERSIONS_CMD, list_versions},
    { "target_msg",   DM_TARGET_MSG_CMD,    target_msg  },
    { "dev_set_geometry", DM_DEV_SET_GEOMETRY_CMD, dev_set_geometry},
};
```

---

## 17. Bio 拆分与合并机制

### 17.1 bio 拆分的必要性

DM 框架接受来自文件系统的大 bio，但底层 target 或物理设备可能有约束：
- `max_io_len`：target 要求单次 IO 不超过某个 sector 数（如 stripe 的 chunk_size）
- `bdev_io_min` / `bdev_io_opt`：底层设备的最小/最优 IO 大小
- sector 跨越 target 边界：一个 bio 跨越两个 dm_target 的范围

### 17.2 拆分策略 __split_and_process_bio

```c
// 拆分逻辑（dm.c，__split_and_process_bio 附近）
while (ci->sector_count > 0) {
    ti = dm_table_find_target(map, ci->sector);  // 找到当前 sector 的 target

    // 计算此次可以处理的最大 sector 数
    len = min(ci->sector_count, max_io_len(ti, ci->sector));
    //        ^--- 剩余 sector 数   ^--- target 允许的单次 IO 最大值

    if (len == ci->sector_count) {
        // 不需要拆分，直接创建 clone
        alloc_tio(ci, ti, 0, &len, GFP_NOIO);
    } else {
        // 需要拆分：bio_split 出一个 len 大小的子 bio
        clone = bio_split(bio, len, GFP_NOIO, &ci->io->md->bs);
        bio_chain(clone, bio);  // 建立 chain 关系
    }
    __map_bio(clone);

    ci->sector += len;
    ci->sector_count -= len;
}
```

### 17.3 max_io_len 计算

```c
// dm.c 中的 max_io_len()
static sector_t max_io_len(struct dm_target *ti, sector_t sector)
{
    sector_t len = ti->begin + ti->len - sector;  // target 剩余的 sector 数

    if (ti->max_io_len) {
        sector_t offset = dm_target_offset(ti, sector);
        // 如果 max_io_len 是 2 的幂，用位运算快速计算对齐
        if (likely(is_power_of_2(ti->max_io_len))) {
            sector_t boundary = (ti->max_io_len - (offset & (ti->max_io_len - 1)));
            len = min(len, boundary);
        } else {
            sector_t boundary = ti->max_io_len - sector_div(offset, ti->max_io_len);
            len = min(len, boundary);
        }
    }

    return len;
}
```

### 17.4 abnormal IO（discard/flush/write_zeroes）的特殊处理

对于 discard、flush、secure_erase、write_zeroes 这类特殊 bio，DM 框架会将其克隆成 `ti->num_xxx_bios` 份，每份用 `target_bio_nr` 区分，分别由 target 的 map 函数处理（如 stripe 中每路发一个 discard）。

```
dm_split_and_process_bio()
    |
    | is_abnormal_io(bio) == true
    |
    +-- bio_split_to_limits(bio, &ti->limits)
    |       确保 bio 不超过底层设备限制
    |
    +-- __send_empty_flush(ci)   [flush]
    | 或
    +-- __clone_and_map_data_bio(ci)  [discard 等]
            |
            | ti->num_discard_bios == N
            |
            | for (i = 0; i < N; i++)
            |   alloc_tio(ci, ti, i, ...)
            |   设置 tio->target_bio_nr = i
            |   __map_bio(clone)
```

### 17.5 DM bio pool 与内存池

为避免 IO 路径上的内存分配失败，DM 预先分配 mempool：

```c
// dm-core.h 中的内存池定义
struct dm_md_mempools {
    struct bio_set bs;          // bio 分配集（含 bio + bvec 池）
    struct bio_set io_bs;       // dm_io 内嵌 bio 的分配集
};
```

`bio_set` 包含：
- `bio_slab`：固定大小的 bio 对象池
- `bvec_pool`：bvec（bio vector）分配池
- `rescue_work`：内存不足时的救援工作项

当正常路径分配失败时，从预分配的池中取出已保留的对象，确保关键 IO 路径不因内存压力而死锁。

---

## 18. DM 与块层的集成

### 18.1 gendisk 与 request_queue 创建

`dm_create()` 创建 `mapped_device` 时，同时创建关联的 `gendisk` 和 `request_queue`：

```
dm_create(minor, &md)
    |
    +-- alloc_dev(minor)
            |
            | blk_mq_alloc_disk() 或 blk_alloc_disk()
            |   --> gendisk->disk_name = "dm-<minor>"
            |   --> gendisk->fops = &dm_blk_dops
            |   --> gendisk->private_data = md
            |
            | request_queue->make_request_fn 被设置为 dm_submit_bio
            |
            | add_disk(md->disk)
            |   --> 设备出现在 /dev/dm-<minor>
```

### 18.2 DM 块设备操作集

```c
// dm.c 中的块设备操作
static const struct block_device_operations dm_blk_dops = {
    .submit_bio     = dm_submit_bio,    // IO 提交入口
    .poll_bio       = dm_poll_bio,      // Polling IO 支持
    .open           = dm_blk_open,      // 设备打开
    .release        = dm_blk_close,     // 设备关闭
    .ioctl          = dm_blk_ioctl,     // ioctl 转发
    .getgeo         = dm_blk_getgeo,    // 获取几何信息
    .report_zones   = dm_blk_report_zones,  // ZBD 分区报告
    .owner          = THIS_MODULE,
    .pr_ops         = &dm_pr_ops,       // Persistent Reservation
};
```

### 18.3 IO 限制（blk_queue_limits）

`dm_table_set_restrictions()` 根据所有 target 的 `io_hints` 和底层设备的 limits，计算出 DM 设备整体的 IO 限制：

```
dm 设备的 limits 是所有底层设备 limits 的合并（取最保守值）：
- logical_block_size: 所有设备的最大值（避免 DMA 对齐问题）
- max_sectors: 所有设备的最小值（不超过任何设备的单次 IO 上限）
- max_discard_sectors: 类似
- max_segment_size: 所有设备的最小值
- chunk_sectors: 所有设备的最小公倍数（确保 IO 不跨越任何边界）
```

`dm_calculate_queue_limits()` 在 `dm-table.c` 中实现，通过 `blk_stack_limits()` 逐个合并底层设备的 limits。

### 18.4 REQ_NOWAIT 支持

当 target 声明了 `DM_TARGET_NOWAIT` 特性时，DM core 在 `alloc_io()` 中使用 `GFP_NOWAIT` 分配内存，若分配失败立即返回 `BLK_STS_AGAIN`（而非阻塞等待内存）。这允许高性能 IO 路径在内存不足时快速回退而非挂起。

### 18.5 Zoned Block Device 支持

DM 支持将 ZBD（Zoned Block Device，如 SMR HDD 和 ZNS SSD）透过 linear/stripe 等 target 暴露给文件系统：

- `linear_report_zones()`（dm-linear.c 第 139 行）：转发 `report_zones` 请求，并将结果中的 sector 地址从物理空间转换回虚拟空间
- `dm_blk_report_zones()`：DM 设备统一入口，遍历所有 target 收集分区信息
- `DM_TARGET_ZONED_HM` 特性标志：声明 target 支持主机管理分区

---

## 19. DM 事件与用户空间通知

### 19.1 事件计数器机制

每个 `mapped_device` 有一个单调递增的 `event_nr`：

```c
// dm.c 中的事件触发
void dm_table_event(struct dm_table *t)
{
    struct mapped_device *md = dm_table_get_md(t);
    // 原子递增事件计数
    atomic_inc(&md->event_nr);
    // 唤醒所有等待 DM_DEV_WAIT 的进程
    wake_up(&md->eventq);
    // 发送 kobject uevent（DM_EVENT）
    dm_kobject_uevent(md, KOBJ_CHANGE, ...);
}
```

**触发 dm_table_event 的场景：**
- stripe target：底层设备 IO 错误（`trigger_event` work item）
- thin-pool target：pool_mode 变化（空间不足等）
- multipath target：路径状态变化
- mirror target：同步状态变化

### 19.2 DM_DEV_WAIT ioctl

```c
// dm-ioctl.c 中的 dev_wait()
static int dev_wait(struct file *filp, struct dm_ioctl *param, size_t param_size)
{
    struct mapped_device *md = find_device(param);
    // 等待直到 event_nr > param->event_nr（上次已知的事件号）
    // 或超时（param->flags & DM_WAIT_TIMEOUT）
    wait_event_interruptible(md->eventq,
        (dm_get_event_nr(md) != param->event_nr));
    param->event_nr = dm_get_event_nr(md);
    ...
}
```

用户空间工具（如 LVM2 的 dmeventd 守护进程）通过此 ioctl 监听设备状态变化，实现自动扩容、错误响应等功能。

### 19.3 kobject uevent 与 udev 集成

```c
// dm.c 中的 uevent 发送
int dm_kobject_uevent(struct mapped_device *md, enum kobject_action action,
                      unsigned int cookie, bool need_resize_uevent)
{
    char udev_cookie[DM_COOKIE_LENGTH];
    char *envp[3];
    char *action_string;

    // 附加 DM_COOKIE 环境变量（LVM2 用于区分自己发起的操作与外部事件）
    snprintf(udev_cookie, DM_COOKIE_LENGTH, "%s=%u", DM_COOKIE_ENV_VAR_NAME, cookie);
    envp[0] = udev_cookie;
    envp[1] = need_resize_uevent ? "RESIZE=1" : NULL;
    envp[2] = NULL;

    return kobject_uevent_env(&disk_to_dev(md->disk)->kobj, action, envp);
}
```

udev 规则（`/lib/udev/rules.d/10-dm.rules`）监听这些事件，在 `/dev/mapper/` 下创建/删除符号链接，更新设备节点权限。

---

## 20. 持久化数据结构：B 树与 Space Map

### 20.1 persistent-data 框架概述

dm-thin 和 dm-cache 的元数据都依赖 `drivers/md/persistent-data/` 中的持久化数据结构库。这是一套专为块设备上的事务性元数据设计的框架。

**主要组件：**

```
persistent-data/
    dm-block-manager.c   -- 块缓存+引用计数，类似 buffer_head
    dm-transaction-manager.c  -- 事务管理（CoW 语义）
    dm-btree.c           -- 持久化 B+ 树
    dm-btree-spine.c     -- B 树路径管理
    dm-space-map-disk.c  -- 磁盘空间管理（位图 + 计数）
    dm-space-map-metadata.c  -- 元数据设备的空间管理
```

### 20.2 dm-block-manager

`dm_block_manager` 是最底层的块缓存，管理对元数据块的读写：

```
dm_block_manager
    |
    +-- dm_bufio_client（继承自 dm-bufio）
    |   管理内存中的块缓存（LRU 替换策略）
    |
    +-- 引用计数：每个缓存块有读/写引用计数
    |   读引用：多个并发读者，通过 dm_bm_read_lock() 获取
    |   写引用：独占，通过 dm_bm_write_lock() 获取
    |
    +-- 块大小：通常 4096 字节（与文件系统页面对齐）
```

### 20.3 事务管理器（Copy-on-Write 事务）

`dm_transaction_manager` 提供 CoW 语义的事务：

```
事务生命周期：
    dm_tm_begin()
        |
        | 获取事务 ID，标记事务开始
        |
    读/修改元数据块...
        |
        | dm_tm_shadow_block()
        |   如果要修改某块，先复制到新分配的块（CoW）
        |   返回新块的地址，原块仍然有效（供并发读者使用）
        |
    dm_tm_commit(root_block)
        |
        | 将所有修改的块写入磁盘
        | 更新超级块中的根块地址
        | flush barrier 确保顺序
```

**崩溃恢复：** 由于超级块的更新是最后一步（写入 root_block），崩溃后重启时读取到的 root_block 仍是上次成功提交的版本，所有中间状态被丢弃，保证一致性。

### 20.4 持久化 B+ 树（dm-btree）

dm_btree 是 B+ 树（所有数据存储在叶节点），支持：
- `dm_btree_lookup`：精确查找
- `dm_btree_insert`：插入/更新（触发节点分裂）
- `dm_btree_remove`：删除（触发节点合并）
- `dm_btree_walk`：有序遍历

**B+ 树节点结构：**
```
内部节点：
+--header--+--keys[BTREE_MAX_KEYS]--+--values（子节点块号）--+

叶子节点：
+--header--+--keys[BTREE_MAX_KEYS]--+--values（实际数据）---+

header:
  __le32 flags;          // INTERNAL_NODE / LEAF_NODE
  __le32 nr_entries;     // 当前条目数
  __le32 max_entries;    // 节点容量
  __le32 value_size;     // 值的大小（字节）
```

### 20.5 Space Map：空间分配器

`dm_space_map` 管理元数据/数据设备上的可用块：

- **位图树（bitmap tree）**：B+ 树，每个叶节点存储一块的位图（记录块是否已使用）
- **计数树（count tree）**：B+ 树，记录每个块的引用计数（用于 CoW 共享）
- **`alloc_begin`**：分配搜索的起始位置（顺序分配减少碎片化）

分配逻辑：`dm_sm_new_block()` 在 `alloc_begin` 位置起寻找位图中第一个 0 位，标记为已使用，返回块号。

---

## 21. 调试与故障分析

### 21.1 debugfs 与 tracing

DM 在 debugfs 下暴露了设备信息：
```
/sys/kernel/debug/dm-<minor>/
    uevent_seq_num   -- 最近 uevent 的序号
```

通过 ftrace 可以跟踪 DM 的 IO 路径：
```bash
# 跟踪 bio 重映射事件
echo 1 > /sys/kernel/debug/tracing/events/block/block_bio_remap/enable

# 跟踪 DM IO 完成
echo 1 > /sys/kernel/debug/tracing/events/block/block_dm_*
```

`trace_block_bio_remap()`（dm.c 中调用）记录每个 clone bio 的原始 sector 和映射后 sector，对应 `tio->old_sector` 字段的用途。

### 21.2 dmsetup 调试命令

```bash
# 显示设备的 mapping table（触发 target->status(STATUSTYPE_TABLE)）
dmsetup table <name>

# 显示运行时状态（触发 target->status(STATUSTYPE_INFO)）
dmsetup status <name>

# 显示所有设备的事件号（监控状态变化）
dmsetup info -c --noheadings -o name,event_nr

# 等待事件（阻塞直到事件发生）
dmsetup wait <name> <event_nr>

# 向 target 发送运行时消息
dmsetup message <name> <sector> <message>
# 例：dm-thin pool 空间扩容
dmsetup message mypool 0 "reserve_metadata_snap"
```

### 21.3 常见问题分析

**问题1：dm-thin pool 空间不足，IO 全部挂起**

症状：`dmsetup status mypool` 显示 `out_of_data_space`，大量进程处于 D 状态

原因：thin pool 进入 `PM_OUT_OF_DATA_SPACE` 模式，若配置 `error_if_no_space=0`（默认），IO 会被排队等待空间

解决：
```bash
# 扩展 pool 的数据设备
lvextend -L+10G /dev/vg/thinpool_data
# 通知 pool 刷新元数据
dmsetup message mypool 0 "commit"
```

**问题2：multipath 路径全部失效，IO 超时**

症状：所有路径的 `fail_count > 0`，`nr_valid_paths == 0`

原因：存储控制器故障或 FC 交换机掉线

关键日志：
```
device-mapper: multipath: Failing path sdc.
device-mapper: multipath: queue_if_no_path timeout on dm-0, failing queued IO
```

**问题3：dm-verity 验证失败导致 Android 无法启动**

症状：`kernel_restart("dm-verity device corrupted")` 被调用

调试：在 Android 开发板上，通过 fastboot 命令临时绕过 verity：
```bash
fastboot oem disable-verity   # 仅开发版本
```

或通过 `DM_VERITY_MODE_LOGGING` 模式仅记录日志，继续运行。

### 21.4 /proc/devices 与设备号

```bash
cat /proc/devices | grep device-mapper
# 输出：252 device-mapper
```

所有 dm 设备共享主设备号 252（可能因系统而异），次设备号 0~N 对应 `/dev/dm-0`~`/dev/dm-N`。

---

## 22. 性能优化总结与对比

### 22.1 各 target 性能对比

```
吞吐量（相对于直接访问底层设备）：

linear:
  读写: ~100%（开销极小，仅地址计算）
  延迟增加: < 100ns（无锁，无队列）

striped (N 路):
  顺序读写: ~N * 100%（理想情况）
  随机 IO: 受限于最慢的单设备

dm-crypt:
  读: 受 CPU 加密速度限制（AES-NI 约 4-10 GB/s）
  写: 比读慢（需要先加密，且 IV 生成有额外开销）
  AES-XTS 比 AES-CBC 快（可并行处理 sector）

dm-verity:
  读: 轻微开销（哈希块通常缓存命中，增加 < 5% 延迟）
  写: N/A（只读设备）
  冷读（哈希未缓存）: 增加一次哈希块的额外读 IO

dm-cache（writeback 模式，70% 命中率）:
  混合读: ~70% * SSD + 30% * HDD 速度
  顺序写: 受 HDD 速度限制（writeback 线程追不上）
  随机写: 接近 SSD 速度（命中 cache）

dm-thin:
  首次写（未分配块）: 延迟增加 2-5ms（元数据操作+block 分配）
  已映射块: ~100%（元数据命中缓存后透明）
  快照创建/删除: O(1) 时间（仅操作 B 树根）
```

### 22.2 IO 路径开销分析

```
dm_submit_bio 到 submit_bio_noacct（linear target，无拆分）：

操作                              大约开销
-------------------------------------------------------
alloc_io() + 内存池分配          ~50 ns (命中池)
dm_get_live_table() [SRCU]       ~10 ns
dm_table_find_target() [B树]     ~20 ns (1~2层)
alloc_tio() + bio_alloc_clone()  ~30 ns (命中池)
linear_map_sector() [地址计算]   ~5 ns
DM_MAPIO_REMAPPED 分支           ~5 ns
-------------------------------------------------------
总计                             ~120 ns 额外开销
```

与之对比：NVMe SSD 的延迟约 50-100μs，DM 的 120ns 开销可以忽略不计。

### 22.3 内存使用优化

| 技术 | 位置 | 效果 |
|------|------|------|
| dm_io 嵌入 tio | dm-core.h | 每个 IO 减少一次 kmalloc（约省 128 字节分配开销）|
| per-CPU pending_io | dm-core.h | 避免原子加减造成的 CPU 间缓存行 Ping-Pong |
| bio_set 内存池 | dm-mempools | 预分配保证关键路径不触发内存回收 |
| dm_bufio LRU 缓存 | dm-verity, dm-integrity | 热点哈希/元数据块无需重复读盘 |
| page_pool per-client | dm-crypt.c:245 | 限制每个设备的内存占用（2% 系统内存） |

### 22.4 关键函数速查（完整版）

| 函数 | 文件 | 行号（近似） | 作用 |
|------|------|------|------|
| `dm_split_and_process_bio` | dm.c | 1947 | bio 分裂与分发顶层入口 |
| `__split_and_process_bio` | dm.c | 1721 | 单次 bio 处理（查找 target、分配 clone） |
| `__map_bio` | dm.c | 1397 | 调用 target->map()，处理返回值 |
| `clone_endio` | dm.c | 1083 | clone bio 完成回调，调用 target->end_io() |
| `dm_io_dec_pending` | dm.c | 1061 | 递减 io_count，触发 IO 完成 |
| `alloc_io` | dm.c | 571 | 分配 dm_io + 嵌入的 dm_target_io |
| `alloc_tio` | dm.c | 613 | 分配额外的 dm_target_io + clone bio |
| `dm_get_live_table` | dm.c | 684 | SRCU 保护获取活跃 mapping table |
| `dm_table_find_target` | dm-table.c | ~250 | B 树查找 sector 对应的 dm_target |
| `dm_table_complete` | dm-table.c | ~400 | 构建 B 树索引，验证 table 完整性 |
| `linear_ctr` | dm-linear.c | 30 | linear target 构造器 |
| `linear_map` | dm-linear.c | 89 | linear target 映射函数（2行，极简） |
| `stripe_map_sector` | dm-stripe.c | 202 | 条带化 sector 地址计算核心 |
| `stripe_map` | dm-stripe.c | 272 | striped target 映射函数 |
| `crypt_convert` | dm-crypt.c | 1550 | 加解密转换主循环 |
| `choose_pgpath` | dm-mpath.c | 402 | multipath 路径选择函数 |
| `__multipath_map_bio` | dm-mpath.c | 638 | multipath bio-based 映射函数 |
| `verity_map` | dm-verity-target.c | 785 | dm-verity 的 bio 映射函数 |
| `verity_hash_for_block` | dm-verity-target.c | 341 | 遍历 Merkle 树验证数据块哈希 |
| `verity_verify_level` | dm-verity-target.c | 240 | 验证 Merkle 树某一层的哈希块 |
| `verity_handle_err` | dm-verity-target.c | 176 | 处理哈希验证失败（EIO/restart/panic） |
| `dev_create` | dm-ioctl.c | 879 | DM_DEV_CREATE ioctl 处理 |
| `do_resume` | dm-ioctl.c | 1149 | DM_DEV_RESUME，激活 inactive table |
| `alloc_io` | dm.c | 571 | 分配 dm_io 内存（从 mempools）|
| `dm_register_target` | dm-target.c | ~60 | 注册新的 target 类型 |
| `dm_get_path_selector` | dm-path-selector.c | 55 | 获取路径选择器（支持按需加载模块）|

---

## 附：关键源码文件索引

| 源码文件 | 主要内容 | 关键数据结构 |
|----------|---------|-------------|
| `drivers/md/dm.c` | DM 核心：bio 分发、IO 生命周期 | `dm_io`, `dm_target_io`, `dm_submit_bio` |
| `drivers/md/dm-core.h` | 内部数据结构定义 | `mapped_device`, `dm_table` |
| `drivers/md/dm-table.c` | mapping table 管理、B 树索引 | `dm_table`, `dm_table_find_target` |
| `drivers/md/dm-ioctl.c` | 用户态 ioctl 接口 | `hash_cell`, `dev_create`, `do_resume` |
| `drivers/md/dm-linear.c` | linear target | `linear_c`, `linear_map` |
| `drivers/md/dm-stripe.c` | striped target（RAID-0） | `stripe_c`, `stripe_map_sector` |
| `drivers/md/dm-crypt.c` | 透明磁盘加密 | `crypt_config`, `crypt_convert` |
| `drivers/md/dm-mpath.c` | 多路径 IO | `multipath`, `choose_pgpath` |
| `drivers/md/dm-path-selector.c` | 路径选择器框架 | `path_selector_type` |
| `drivers/md/dm-ps-round-robin.c` | 轮询路径选择 | `selector`, `path_info` |
| `drivers/md/dm-ps-queue-length.c` | 最短队列路径选择 | `path_info.qlen` |
| `drivers/md/dm-ps-service-time.c` | 最短服务时间路径选择 | `path_info.in_flight_size` |
| `drivers/md/dm-verity-target.c` | 完整性验证 | `dm_verity`, `verity_verify_level` |
| `drivers/md/dm-verity-fec.c` | FEC 前向纠错 | `dm_verity_fec` |
| `drivers/md/dm-integrity.c` | 数据+Tag 同步写 | `dm_integrity_c`, `journal_entry` |
| `drivers/md/dm-cache-target.c` | SSD 缓存加速 | `cache`, `bio_detain_shared` |
| `drivers/md/dm-cache-policy-smq.c` | SMQ 缓存策略 | 多队列热/温/冷分层 |
| `drivers/md/dm-thin.c` | 精简配置存储 | `pool`, `thin_c`, `provision_block` |
| `drivers/md/dm-thin-metadata.c` | thin 元数据管理 | B+ 树映射 |
| `drivers/md/dm-bufio.c` | 块设备 IO 缓冲 | `dm_bufio_client` |
| `drivers/md/dm-kcopyd.c` | 异步块拷贝（CoW、migration） | `dm_kcopyd_client` |
| `drivers/md/dm-bio-prison-v1.c` | thin 的块级并发控制 | `dm_cell_key` |
| `drivers/md/dm-bio-prison-v2.c` | cache 的块级并发控制 | 支持读/写分级锁 |
| `drivers/md/persistent-data/dm-btree.c` | 持久化 B+ 树 | thin/cache 元数据基础 |
| `drivers/md/persistent-data/dm-space-map-disk.c` | 磁盘空间分配 | 位图+计数树 |
| `include/linux/device-mapper.h` | DM 公开 API | `target_type`, `dm_target` |
| `include/uapi/linux/dm-ioctl.h` | ioctl 数据结构定义 | `dm_ioctl`, `dm_target_spec` |

---

*由 Claude Code 分析生成*

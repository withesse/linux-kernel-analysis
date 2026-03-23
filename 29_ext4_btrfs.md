# Linux ext4 与 btrfs 文件系统内部深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`fs/ext4/` | `fs/btrfs/` | `fs/jbd2/` | `include/linux/jbd2.h`

---

## 目录

**ext4 部分**
1. ext4 磁盘布局
2. ext4 inode 结构体深度解析
3. Extent 树（三级寻址）
4. jbd2 日志子系统
5. 延迟分配（delalloc）与多块分配器（mballoc）
6. 目录索引（HTree B-tree）
7. 扩展属性、ACL 与 fscrypt
8. Fast Commit（快速提交）

**btrfs 部分**
9. B-tree 基础与 CoW 语义
10. Extent 分配与 backref 引用计数
11. 子卷与快照
12. btrfs 事务机制
13. 数据完整性（checksum / scrub）
14. 压缩（zlib / lzo / zstd）
15. RAID 模式

**对比分析**
16. ext4 vs btrfs 综合对比

---

# Part I — ext4 文件系统

## 1. ext4 磁盘布局

### 1.1 总体结构

ext4 继承自 ext2/ext3，将磁盘划分为固定大小的 **block group（块组）**。每个块组的大小由超级块中的 `s_blocks_per_group` 字段决定，通常为 8192 个 block（默认 4KB block 时约为 32MB）。

```
磁盘设备（物理）
┌──────────────────────────────────────────────────────────────┐
│ 0x0000        │ Padding(1024B) + Superblock(1024B)           │
├───────────────┼──────────────────────────────────────────────┤
│ Block Group 0 │ Superblock副本│GDT│Reserved GDT│BB│IB│IT│Data │
├───────────────┼──────────────────────────────────────────────┤
│ Block Group 1 │ (可能有SB副本)│GDT副本│BB│IB│IT│Data blocks    │
├───────────────┼──────────────────────────────────────────────┤
│ Block Group 2 │                  Data blocks                 │
├───────────────┴──────────────────────────────────────────────┤
│ ...                                                          │
└──────────────────────────────────────────────────────────────┘

BB = Block Bitmap（块位图）
IB = Inode Bitmap（inode位图）
IT = Inode Table（inode表）
GDT = Group Descriptor Table（块组描述符表）
```

### 1.2 Superblock（超级块）

超级块位于偏移 1024 字节处（即 block 0 的后半段或 block 1 的开头，取决于块大小）。它描述整个文件系统的全局参数：块大小、inode 数量、特性标志等。超级块由 `struct ext4_super_block` 表示（定义在 `fs/ext4/ext4.h`）。

关键字段摘要：

| 字段                  | 含义                         |
|-----------------------|------------------------------|
| `s_blocks_count_lo/hi`| 文件系统总块数（64 位）      |
| `s_log_block_size`    | 块大小 = 1024 << 该值        |
| `s_inodes_per_group`  | 每块组 inode 数              |
| `s_blocks_per_group`  | 每块组块数                   |
| `s_feature_incompat`  | 不兼容特性位（如 extents）   |
| `s_journal_inum`      | 日志 inode 号（通常为 8）    |
| `s_uuid`              | 文件系统 UUID                |

超级块副本默认存储在块组 0、1，以及编号为 3/5/7 的整数次方的块组中（sparse_super 特性）。这确保磁盘损坏时可以从副本恢复。

### 1.3 Group Descriptor Table（GDT）

GDT 紧跟在超级块之后，每个条目描述一个块组的元数据位置。结构体定义在 `fs/ext4/ext4.h:403`：

```c
// fs/ext4/ext4.h:403
struct ext4_group_desc
{
    __le32  bg_block_bitmap_lo;     /* 块位图所在块 */
    __le32  bg_inode_bitmap_lo;     /* inode 位图所在块 */
    __le32  bg_inode_table_lo;      /* inode 表起始块 */
    __le16  bg_free_blocks_count_lo;/* 空闲块数 */
    __le16  bg_free_inodes_count_lo;/* 空闲 inode 数 */
    __le16  bg_used_dirs_count_lo;  /* 目录数 */
    __le16  bg_flags;               /* 标志（INODE_UNINIT 等）*/
    __le32  bg_exclude_bitmap_lo;
    __le16  bg_block_bitmap_csum_lo;/* crc32c 校验 */
    __le16  bg_inode_bitmap_csum_lo;
    __le16  bg_itable_unused_lo;
    __le16  bg_checksum;            /* crc16(sb_uuid+group+desc) */
    /* 64-bit 扩展字段 */
    __le32  bg_block_bitmap_hi;
    __le32  bg_inode_bitmap_hi;
    __le32  bg_inode_table_hi;
    ...
};
```

`bg_flags` 中的 `EXT4_BG_INODE_UNINIT`（0x0001）标志表示该块组的 inode 表尚未初始化，这是 ext4 的 **懒初始化（lazy initialization）** 机制——新格式化的文件系统不立即清零所有 inode 表，而是在后台线程中逐步完成，大幅加速 mkfs 速度。

### 1.4 灵活块组（flex_bg）

ext4 支持 `flex_bg` 特性，将多个连续块组聚合为一个 **flex group**。默认每个 flex group 包含 16 个块组（`s_log_groups_per_flex = 4`）。

```
Flex Group 0（包含 Block Group 0~15）
┌─────────────────────────────────────────────────────────┐
│ BG0的superblock/GDT/BB/IB/IT │ BG0 data                │
│ BG1的BB/IB/IT                │ BG1 data                │
│ BG2的BB/IB/IT                │ BG2 data                │
│ ...（所有元数据集中在BG0区域）│ ...                     │
└─────────────────────────────────────────────────────────┘
```

flex_bg 将多个块组的 block bitmap、inode bitmap、inode table 都集中存放在第一个块组的区域，减少了元数据的磁盘寻道，对 SSD 和 HDD 都有明显的 I/O 聚合优化效果。flex_groups 的统计信息由 `struct flex_groups` 维护（`fs/ext4/ext4.h:441`）：

```c
// fs/ext4/ext4.h:441
struct flex_groups {
    atomic64_t  free_clusters;
    atomic_t    free_inodes;
    atomic_t    used_dirs;
};
```

### 1.5 jbd2 日志位置

ext4 的日志（journal）本身作为一个特殊 inode 存储在文件系统中，inode 号固定为 **8**（`EXT4_JOURNAL_INO`，定义在 `fs/ext4/ext4.h:321`）。挂载时内核通过该 inode 找到日志数据块的位置。

```
ext4 磁盘布局（含日志）
┌──────────────────────────────────────────────────────┐
│ Superblock（s_journal_inum = 8）                     │
│   ↓ 指向 inode #8                                    │
│ Inode #8 → journal extent → 物理日志块序列           │
│   ┌─────────────────────────────────────────────┐   │
│   │ jbd2 superblock │ desc block │ data blocks  │   │
│   └─────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────┘
```

也可以使用外部日志设备（`-J device=<dev>`），此时超级块的 `s_journal_dev` 字段指向外部设备。

---

## 2. ext4 inode 结构体深度解析

### 2.1 on-disk 结构：`struct ext4_inode`

定义在 `fs/ext4/ext4.h:795`，这是磁盘上实际存储的 inode 格式：

```c
// fs/ext4/ext4.h:795
struct ext4_inode {
    __le16  i_mode;         /* 文件类型和权限 */
    __le16  i_uid;          /* 属主 UID 低 16 位 */
    __le32  i_size_lo;      /* 文件大小（字节，低 32 位）*/
    __le32  i_atime;        /* 最后访问时间 */
    __le32  i_ctime;        /* inode 修改时间 */
    __le32  i_mtime;        /* 数据修改时间 */
    __le32  i_dtime;        /* 删除时间 */
    __le16  i_gid;          /* 属组 GID 低 16 位 */
    __le16  i_links_count;  /* 硬链接数 */
    __le32  i_blocks_lo;    /* 磁盘块数（512B 扇区为单位）*/
    __le32  i_flags;        /* 文件标志 */
    union { ... } osd1;     /* OS 相关字段 1 */
    __le32  i_block[EXT4_N_BLOCKS]; /* 15 个块指针 */
    __le32  i_generation;   /* 文件版本（NFS 使用）*/
    __le32  i_file_acl_lo;  /* 扩展属性块（低 32 位）*/
    __le32  i_size_high;    /* 文件大小高 32 位 */
    __le32  i_obso_faddr;   /* 废弃的碎片地址 */
    union { ... } osd2;     /* OS 相关字段 2（含 uid_high/gid_high）*/
    __le16  i_extra_isize;  /* 额外 inode 大小 */
    __le16  i_checksum_hi;  /* inode 校验和高位 */
    __le32  i_ctime_extra;  /* ctime 纳秒精度 */
    __le32  i_mtime_extra;  /* mtime 纳秒精度 */
    __le32  i_atime_extra;  /* atime 纳秒精度 */
    __le32  i_crtime;       /* 创建时间 */
    __le32  i_crtime_extra; /* 创建时间纳秒精度 */
    __le32  i_version_hi;   /* 64 位版本高 32 位 */
    __le32  i_projid;       /* 项目 ID */
};
```

`i_block[15]` 是关键字段，其用途根据 `i_flags` 中 `EXT4_EXTENTS_FL`（0x00080000）标志而异：
- 若设置了 `EXT4_EXTENTS_FL`：`i_block` 存储 extent 树的根节点（`ext4_extent_header` + 最多 4 个 `ext4_extent`）
- 若未设置：传统间接块方式（12 直接块 + 1 一级间接 + 1 二级间接 + 1 三级间接）

时间戳采用 **nsec << 2 | epoch** 编码（`i_ctime_extra` 字段），支持 2446 年以内的时间表示，解决了 ext3 的 2038 年问题。

### 2.2 in-memory 结构：`ext4_inode_info`

内核内存中对应 `struct ext4_inode_info`（`fs/ext4/ext4.h:1031`），嵌入在 VFS `struct inode` 内部：

```c
// fs/ext4/ext4.h:1031
struct ext4_inode_info {
    __le32  i_data[15];         /* 未转换的块指针（与磁盘格式一致）*/
    __u32   i_dtime;
    ext4_fsblk_t i_file_acl;
    ext4_group_t i_block_group; /* inode 所在块组 */
    ext4_lblk_t  i_dir_start_lookup;
    unsigned long i_flags;      /* 动态状态标志 */
    ...
};
```

### 2.3 inode 标志（i_flags）

关键标志定义（`fs/ext4/ext4.h:482`）：

| 标志                  | 值         | 含义                       |
|-----------------------|------------|----------------------------|
| `EXT4_EXTENTS_FL`     | 0x00080000 | 使用 extent 树             |
| `EXT4_INLINE_DATA_FL` | 0x10000000 | 数据内联存储在 inode 中    |
| `EXT4_ENCRYPT_FL`     | 0x00000800 | 文件已加密（fscrypt）      |
| `EXT4_INDEX_FL`       | 0x00001000 | 哈希索引目录（HTree）      |
| `EXT4_JOURNAL_DATA_FL`| 0x00004000 | 数据以日志模式写入         |
| `EXT4_COMPR_FL`       | 0x00000004 | 文件启用压缩               |
| `EXT4_DAX_FL`         | 0x02000000 | DAX 直接访问模式           |
| `EXT4_VERITY_FL`      | 0x00100000 | fsverity 保护              |

---

## 3. Extent 树（三级寻址）

ext4 支持三种数据寻址模式，通过 inode 标志选择：

```
┌──────────────────────────────────────────────────────────────┐
│                    寻址模式选择                               │
│                                                              │
│  EXT4_INLINE_DATA_FL 设置？                                  │
│    ├── 是 → 数据直接存储在 i_block[15]（最多 60 字节）       │
│    └── 否                                                    │
│         EXT4_EXTENTS_FL 设置？                               │
│           ├── 是 → Extent 树（现代模式，支持大文件）         │
│           └── 否 → 传统间接块（legacy 模式）                 │
└──────────────────────────────────────────────────────────────┘
```

### 3.1 Inline Data（内联数据）

对于极小的文件（≤ 60 字节），数据直接存储在 inode 的 `i_block` 字段中，无需分配额外数据块。`EXT4_INLINE_DATA_FL`（0x10000000）标志指示此模式。

当文件增长超过 60 字节时，内核将内联数据迁移到普通数据块，同时清除该标志。

### 3.2 Extent 树结构

#### `ext4_extent_header`（每个 extent 树节点的头部）

定义在 `fs/ext4/ext4_extents.h:78`：

```c
// fs/ext4/ext4_extents.h:78
struct ext4_extent_header {
    __le16  eh_magic;       /* 魔数 0xf30a */
    __le16  eh_entries;     /* 有效条目数 */
    __le16  eh_max;         /* 最大条目容量 */
    __le16  eh_depth;       /* 树深度（0 = 叶子节点）*/
    __le32  eh_generation;  /* 树的代次 */
};
```

#### `ext4_extent`（叶子节点条目）

定义在 `fs/ext4/ext4_extents.h:56`：

```c
// fs/ext4/ext4_extents.h:56
struct ext4_extent {
    __le32  ee_block;       /* 该 extent 覆盖的起始逻辑块号 */
    __le16  ee_len;         /* 覆盖的块数（最大 32768）*/
    __le16  ee_start_hi;    /* 物理块号高 16 位 */
    __le32  ee_start_lo;    /* 物理块号低 32 位 */
};
```

`ee_len` 的 MSB（最高位）用于标记 **unwritten extent**：`ee_len > 0x8000` 表示预分配但未写入。

#### `ext4_extent_idx`（中间节点条目）

定义在 `fs/ext4/ext4_extents.h:67`：

```c
// fs/ext4/ext4_extents.h:67
struct ext4_extent_idx {
    __le32  ei_block;       /* 该索引覆盖的逻辑块号起始 */
    __le32  ei_leaf_lo;     /* 子节点物理块号低 32 位 */
    __le16  ei_leaf_hi;     /* 子节点物理块号高 16 位 */
    __u16   ei_unused;
};
```

#### Extent 树层级结构

```
inode.i_block[15]（60 字节 = extent 树根）
┌──────────────────────────────────────────────┐
│ ext4_extent_header (12B)                     │
│   eh_magic=0xf30a, eh_depth=2, eh_entries=N  │
├──────────────────────────────────────────────┤
│ ext4_extent_idx[0]   (12B)                   │
│   ei_block=0, ei_leaf_lo/hi → 物理块 P1      │
├──────────────────────────────────────────────┤
│ ext4_extent_idx[1]   (12B)                   │
│   ei_block=N, ei_leaf_lo/hi → 物理块 P2      │
└──────────────────────────────────────────────┘
         │                         │
         ▼                         ▼
  ┌──────────────┐          ┌──────────────┐
  │ 内部节点（P1）│          │ 内部节点（P2）│
  │  depth=1     │          │  depth=1     │
  │  idx entries │          │  idx entries │
  └──────┬───────┘          └──────┬───────┘
         │                         │
         ▼                         ▼
  ┌──────────────┐          ┌──────────────┐
  │ 叶子节点      │          │ 叶子节点      │
  │  depth=0     │          │  depth=0     │
  │  ext entries │          │  ext entries │
  └──────────────┘          └──────────────┘
  每个 extent 最大覆盖 32768 个连续块（128MB@4K块）
```

**最大树深度**：`EXT4_MAX_EXTENT_DEPTH = 5`（定义在 `fs/ext4/ext4_extents.h:87`），理论上可以管理极大的文件（数 EB 级别）。

根节点（嵌入 inode）可以容纳 4 个 extent 条目（60B / 12B - 1 header = 4）。绝大多数小文件只有 1~4 个 extent，直接在 inode 中存储，无需额外 I/O。

### 3.3 传统间接块模式

当 `EXT4_EXTENTS_FL` 未设置时（兼容 ext2/ext3 格式），`i_block[15]` 按照传统方式使用：

```
i_block[0..11]   → 12 个直接块（直接映射 → 物理块）
i_block[12]      → 一级间接块（指向存有 1024 个块号的块）
i_block[13]      → 二级间接块（两层间接）
i_block[14]      → 三级间接块（三层间接）

以 4K block 为例：
  直接：12 × 4KB = 48KB
  一级：1024 × 4KB = 4MB
  二级：1024² × 4KB = 4GB
  三级：1024³ × 4KB = 4TB
```

相关常量（`fs/ext4/ext4.h:473`）：
```c
// fs/ext4/ext4.h:473
#define EXT4_NDIR_BLOCKS  12
#define EXT4_IND_BLOCK    EXT4_NDIR_BLOCKS      // 12
#define EXT4_DIND_BLOCK   (EXT4_IND_BLOCK + 1)  // 13
#define EXT4_TIND_BLOCK   (EXT4_DIND_BLOCK + 1) // 14
#define EXT4_N_BLOCKS     (EXT4_TIND_BLOCK + 1) // 15
```

---

## 4. jbd2 日志子系统

### 4.1 设计目标

jbd2（Journaling Block Device 2）是 ext4 的专用日志层，从 ext3 的 jbd 演进而来，支持 64 位块地址和更强的校验和。它提供原子性保证：要么所有相关块都更新成功，要么在崩溃后恢复到一致状态。

### 4.2 on-disk 日志格式

日志是一个环形缓冲区（circular log），由以下类型的磁盘块组成：

```
jbd2 日志环形结构
┌───────────┬────────────┬───────────────┬──────────────┬──────────────┐
│ jbd2      │ Descriptor │  Data/Meta    │ Commit Block │ ...循环...   │
│ Superblock│ Block      │  Blocks       │              │              │
└───────────┴────────────┴───────────────┴──────────────┴──────────────┘
  s_first      ↑           ↑                ↑
  指向第一     描述符块     实际被日志的      提交块（标志
  个日志块     (tag列表)    数据或元数据块    事务完成）
```

块类型常量（`include/linux/jbd2.h:122`）：
```c
// include/linux/jbd2.h:122
#define JBD2_DESCRIPTOR_BLOCK  1   /* 描述事务中哪些块被日志 */
#define JBD2_COMMIT_BLOCK      2   /* 事务提交完成标记 */
#define JBD2_SUPERBLOCK_V1     3   /* 日志超级块 v1 */
#define JBD2_SUPERBLOCK_V2     4   /* 日志超级块 v2（当前使用）*/
#define JBD2_REVOKE_BLOCK      5   /* 撤销块（防止 replay 旧数据）*/
```

### 4.3 日志超级块：`journal_superblock_t`

定义在 `include/linux/jbd2.h:226`：

```c
// include/linux/jbd2.h:226
typedef struct journal_superblock_s {
    journal_header_t s_header;      /* 魔数 + 块类型 + 序列号 */
    __be32  s_blocksize;            /* 日志块大小 */
    __be32  s_maxlen;               /* 日志总块数 */
    __be32  s_first;                /* 日志起始块 */
    __be32  s_sequence;             /* 第一个期望的 commit ID */
    __be32  s_start;                /* 日志起始块号 */
    __be32  s_errno;                /* 上次 abort 的错误码 */
    __be32  s_feature_compat;
    __be32  s_feature_incompat;     /* 不兼容特性集 */
    __be32  s_feature_ro_compat;
    __u8    s_uuid[16];             /* 日志 UUID */
    __be32  s_nr_users;             /* 共享此日志的文件系统数 */
    __be32  s_dynsuper;             /* 动态超级块副本块号 */
    __be32  s_max_transaction;      /* 每事务最大日志块数 */
    __be32  s_max_trans_data;       /* 每事务最大数据块数 */
    __u8    s_checksum_type;        /* 校验和类型 */
    __be32  s_num_fc_blks;          /* Fast Commit 块数 */
    __be32  s_head;                 /* 日志头部块号（仅 clean FS 有效）*/
    __be32  s_checksum;             /* crc32c(superblock) */
    __u8    s_users[16*48];         /* 共享日志的文件系统 UUID 列表 */
} journal_superblock_t;
```

不兼容特性标志（`include/linux/jbd2.h:281`）：
```c
// include/linux/jbd2.h:281
#define JBD2_FEATURE_INCOMPAT_REVOKE        0x00000001
#define JBD2_FEATURE_INCOMPAT_64BIT         0x00000002
#define JBD2_FEATURE_INCOMPAT_ASYNC_COMMIT  0x00000004
#define JBD2_FEATURE_INCOMPAT_CSUM_V2       0x00000008
#define JBD2_FEATURE_INCOMPAT_CSUM_V3       0x00000010
#define JBD2_FEATURE_INCOMPAT_FAST_COMMIT   0x00000020
```

### 4.4 内存中的核心结构

#### `journal_t`（即 `struct journal_s`）

定义在 `include/linux/jbd2.h:742`，是日志的控制中枢：

```c
// include/linux/jbd2.h:742
struct journal_s {
    unsigned long       j_flags;            /* 日志状态标志 */
    int                 j_errno;            /* 未清除的错误码 */
    struct mutex        j_abort_mutex;
    struct buffer_head  *j_sb_buffer;       /* 日志超级块缓冲区 */
    journal_superblock_t *j_superblock;
    rwlock_t            j_state_lock;       /* 保护标量字段 */
    int                 j_barrier_count;
    struct mutex        j_barrier;
    transaction_t       *j_running_transaction;  /* 当前运行事务 */
    transaction_t       *j_committing_transaction;/* 正在提交的事务 */
    transaction_t       *j_checkpoint_transactions;/* checkpoint 链表 */
    ...
    unsigned long       j_head;             /* 日志头（最新写入位置）*/
    unsigned long       j_tail;             /* 日志尾（最旧未 checkpoint）*/
    unsigned long       j_free;             /* 日志可用块数 */
    unsigned long       j_first;            /* 日志起始块 */
    unsigned long       j_last;             /* 日志结束块（不含）*/
    ...
    __u32               j_csum_seed;        /* UUID 预计算校验和种子 */
};
```

#### `transaction_t`（即 `struct transaction_s`）

定义在 `include/linux/jbd2.h:549`：

```c
// include/linux/jbd2.h:549
struct transaction_s {
    journal_t           *t_journal;         /* 所属日志 */
    tid_t               t_tid;              /* 事务序列号 */
    enum {
        T_RUNNING,          /* 正在进行中，可以接受新操作 */
        T_LOCKED,           /* 锁定，不再接受新操作 */
        T_SWITCH,           /* 切换到新事务中 */
        T_FLUSH,            /* 正在刷写数据 */
        T_COMMIT,           /* 正在提交 */
        T_COMMIT_DFLUSH,    /* 提交：正在刷写数据块 */
        T_COMMIT_JFLUSH,    /* 提交：正在刷写日志 */
        T_COMMIT_CALLBACK,  /* 提交：执行回调 */
        T_FINISHED          /* 完成 */
    }                   t_state;
    unsigned long       t_log_start;        /* 该事务在日志中的起始位置 */
    int                 t_nr_buffers;       /* 已缓冲的块数 */
    struct journal_head *t_reserved_list;   /* 已预留但未修改的块 */
    struct journal_head *t_buffers;         /* 本事务拥有的元数据块 */
    struct journal_head *t_forget;          /* 已被取代的块（等待 checkpoint）*/
    struct journal_head *t_checkpoint_list; /* 等待 checkpoint 的块 */
    struct journal_head *t_shadow_list;     /* 正在进行影子 IO 的块 */
    struct list_head    t_inode_list;       /* ordered 模式的 inode 链表 */
    ...
};
```

#### `handle_t`（`struct jbd2_journal_handle`）

每个文件系统操作使用 `handle_t` 来标识单次原子更新（`include/linux/jbd2.h:476`）：

```c
// include/linux/jbd2.h:476
struct jbd2_journal_handle {
    union {
        transaction_t   *h_transaction;  /* 归属事务 */
        journal_t       *h_journal;      /* 若为预留 handle */
    };
    handle_t        *h_rsv_handle;       /* 预留的完成句柄 */
    int             h_total_credits;     /* 剩余可用日志块配额 */
    int             h_revoke_credits;    /* 剩余可用 revoke 记录配额 */
    int             h_ref;               /* 引用计数 */
    int             h_err;              /* 错误码 */
    unsigned int    h_sync:1;            /* close 时同步 */
    unsigned int    h_reserved:1;        /* 预留 handle */
    unsigned int    h_aborted:1;         /* 致命错误 */
    ...
};
```

典型的文件系统操作流程：
```
handle = jbd2_journal_start(journal, nblocks);
    ↓
ext4_journal_get_write_access(handle, bh);  // 记录旧值
    ↓
修改 bh->b_data（元数据）
    ↓
ext4_handle_dirty_metadata(handle, inode, bh);  // 标记脏
    ↓
jbd2_journal_stop(handle);  // 减少引用，可能触发提交
```

### 4.5 日志模式

ext4 支持三种日志模式，通过挂载选项 `data=` 指定：

```
┌──────────────────────────────────────────────────────────────────┐
│ 模式          │ 日志内容          │ 性能  │ 崩溃安全性          │
├──────────────────────────────────────────────────────────────────┤
│ writeback     │ 仅元数据          │ 最高  │ 元数据一致，数据可能 │
│               │                   │       │ 暴露旧数据           │
├──────────────────────────────────────────────────────────────────┤
│ ordered       │ 仅元数据，但数据  │ 中等  │ 数据写入先于元数据   │
│ （默认）      │ 在元数据前写盘    │       │ 提交，安全性强       │
├──────────────────────────────────────────────────────────────────┤
│ journal       │ 数据 + 元数据     │ 最低  │ 最强，数据也有原子性 │
└──────────────────────────────────────────────────────────────────┘
```

在 ordered 模式下，`jbd2_journal_inode`（`struct jbd2_inode`）用于追踪需要在提交前刷写数据的 inode（`include/linux/jbd2.h:397`）。

### 4.6 事务提交流程

```
触发条件：
  1. 定时器到期（默认 5 秒，JBD2_DEFAULT_MAX_COMMIT_AGE）
  2. 日志空间不足
  3. fsync() 调用
  4. 显式 jbd2_journal_start_commit()

提交步骤（kjournald2 内核线程执行）：
  ┌─ 1. 锁定事务（T_LOCKED）
  │   2. 切换为新的 running transaction（T_SWITCH）
  │   3. ordered 模式：等待所有 inode 数据写入完成
  │   4. 写出 descriptor block（包含所有日志块的元数据标签）
  │   5. 写出所有脏的元数据块（shadow buffer 机制）
  │   6. 写出 revoke block（若有被撤销的块）
  │   7. 写出 commit block（T_COMMIT_JFLUSH）
  │   8. 等待 commit block 落盘
  │   9. 执行完成回调（T_COMMIT_CALLBACK）
  └─ 10. 推进 checkpoint（T_FINISHED）
```

### 4.7 Checkpoint 机制

Checkpoint 是将已提交事务对应的原始文件系统块（非日志块）写回磁盘、并回收日志空间的过程。

```
日志空间回收流程：
  commit 完成 → transaction 进入 t_checkpoint_list
    ↓
  当 j_free 空间不足时，触发 jbd2_log_do_checkpoint()
    ↓
  遍历 t_checkpoint_list，确认所有块已落盘
    ↓
  推进 j_tail，释放日志空间
    ↓
  更新日志超级块中的 s_sequence 和 s_start
```

`jbd2_journal_begin_ordered_truncate()` 是一个在截断文件前调用的特殊接口，用于确保 ordered 模式下的数据一致性——它会在日志层记录相关 inode，使 kjournald2 在下次提交前完成该 inode 的数据写入。

---

## 5. 延迟分配（delalloc）与多块分配器（mballoc）

### 5.1 延迟分配原理

传统文件系统在 `write()` 调用时立即分配磁盘块，这会导致：
- 小文件写入产生大量碎片
- 无法充分利用多块分配的优势

ext4 的 **delayed allocation（延迟分配）** 推迟块分配到 writeback 时刻，让内核在脏页积累后一次性分配连续块。

```
应用程序 write() 调用路径（delalloc 模式）：
┌────────────────────────────────────────────────────────────┐
│ write() → ext4_file_write_iter()                           │
│   → generic_perform_write()                                │
│     → ext4_da_write_begin()   ← 标记 delayed allocation   │
│       页缓存标记 BH_Delay，不分配物理块                     │
│                                                            │
│ ... 数据在内存页缓存中累积 ...                              │
│                                                            │
│ writeback 触发：                                            │
│   ext4_writepages()                                        │
│     → ext4_map_blocks(..., EXT4_GET_BLOCKS_CREATE)         │
│       → ext4_mb_new_blocks() ← 此时才真正分配物理块        │
└────────────────────────────────────────────────────────────┘
```

`EXT4_MB_DELALLOC_RESERVED`（0x0400，`fs/ext4/ext4.h:201`）标志表示该请求是为 delayed allocation 预留块的分配。

### 5.2 多块分配器（mballoc）

`ext4_mb_new_blocks()`（`fs/ext4/mballoc.c:6235`）是 ext4 的核心块分配入口。mballoc 采用多级策略（`enum criteria`，`fs/ext4/ext4.h:137`）：

```c
// fs/ext4/ext4.h:137
enum criteria {
    CR_POWER2_ALIGNED,   // 申请块数是 2 的幂次，最快（无 IO）
    CR_GOAL_LEN_FAST,    // 查找内存数据结构，匹配目标长度
    CR_BEST_AVAIL_LEN,   // 允许缩短目标长度的快速分配
    CR_GOAL_LEN_SLOW,    // 顺序扫描块组位图（可能有磁盘 IO）
    CR_ANY_FREE,         // 找到任何可用的空闲块（最后手段）
    EXT4_MB_NUM_CRS
};
```

分配流程采用 **先快后慢** 策略，从 `CR_POWER2_ALIGNED` 开始，找不到时逐步降级。mballoc 在内存中维护每个块组的 **预分配（preallocation）** 结构，包括：
- per-inode preallocation（文件级预分配）
- per-locality-group preallocation（局部性分组预分配）

```
mballoc 分配策略示意图：
┌─────────────────────────────────────────────────────┐
│  CR_POWER2_ALIGNED                                  │
│    → 对齐到 2 的幂次边界，利用伙伴系统快速匹配      │
│    → 命中率高，性能最好                             │
├─────────────────────────────────────────────────────┤
│  CR_GOAL_LEN_FAST                                   │
│    → 查询 buddy cache（内存中的空闲块位图）          │
│    → 尝试找到目标大小的连续区域                     │
├─────────────────────────────────────────────────────┤
│  CR_BEST_AVAIL_LEN                                  │
│    → 同上但允许分配比目标更小的块                   │
├─────────────────────────────────────────────────────┤
│  CR_GOAL_LEN_SLOW                                   │
│    → 读取磁盘 block bitmap，全组搜索                │
├─────────────────────────────────────────────────────┤
│  CR_ANY_FREE                                        │
│    → 线性扫描，找到第一个可用区域                   │
└─────────────────────────────────────────────────────┘
```

分配请求参数由 `struct ext4_allocation_request` 描述（`fs/ext4/ext4.h:211`）：
```c
// fs/ext4/ext4.h:211
struct ext4_allocation_request {
    struct inode    *inode;     /* 目标 inode */
    unsigned int    len;        /* 期望分配块数 */
    ext4_lblk_t     logical;    /* 文件逻辑块号 */
    ext4_lblk_t     lleft;      /* 左侧最近已分配块 */
    ext4_lblk_t     lright;     /* 右侧最近已分配块 */
    ext4_fsblk_t    goal;       /* 期望的物理块（hint）*/
    ext4_fsblk_t    pleft;      /* 左侧物理块 */
    ext4_fsblk_t    pright;     /* 右侧物理块 */
    unsigned int    flags;      /* EXT4_MB_HINT_* 标志 */
};
```

---

## 6. 目录索引（HTree B-tree）

### 6.1 传统目录 vs HTree

传统目录（ext2 兼容）按照插入顺序线性存储目录项，查找复杂度为 O(n)。当目录项很多时性能退化严重。

ext4 的 **dir_index** 特性（`EXT4_INDEX_FL`，0x00001000）为目录引入了 **Hash Tree（HTree）**——一种基于文件名哈希值的两级 B-tree 索引，将目录查找降至 O(log n)。

```
HTree 目录结构示意（两级）：
┌────────────────────────────────────────────────────────────┐
│ Block 0（根块）                                             │
│ ┌──────────────────────────────────────────────────────┐   │
│ │ fake dirent（"."）+ dx_root 头 + dx_entry 数组        │   │
│ │   count=N, limit=M                                    │   │
│ │   [hash1 → block_ptr1] [hash2 → block_ptr2] ...      │   │
│ └──────────────────────────────────────────────────────┘   │
│                                                            │
│ Block X（叶子块，由 block_ptr 指向）                        │
│ ┌──────────────────────────────────────────────────────┐   │
│ │ 实际 ext4_dir_entry_2 目录项（按 hash 排序）           │   │
│ └──────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

### 6.2 哈希算法

ext4 支持四种文件名哈希算法（superblock `s_def_hash_version` 字段控制）：
- `DX_HASH_LEGACY`（0）：原始算法（半字节 XOR）
- `DX_HASH_HALF_MD4`（1）：半 MD4 变体
- `DX_HASH_TEA`（2）：Tiny Encryption Algorithm
- `DX_HASH_SIPHASH`（4，加密文件系统专用）

### 6.3 查找流程

```
目录查找 ext4_find_entry(dir, name):
  1. 读取 block 0（根块）
  2. 二分搜索 dx_entry 数组，找到 name_hash 对应的叶子块指针
  3. 读取叶子块
  4. 线性扫描叶子块中的 ext4_dir_entry_2，匹配名称
  5. 最坏情况：2 次 I/O（根块 + 叶子块）
     vs 传统线性目录：O(n) 次 I/O
```

---

## 7. 扩展属性、ACL 与 fscrypt

### 7.1 扩展属性（xattr）

ext4 扩展属性（xattr）存储任意键值对，支持两种存储位置：

1. **inode 内嵌**：当 inode 大小 > 128B 时，额外空间用于存储 xattr（`i_extra_isize` 后的空间）
2. **独立 xattr 块**：由 `i_file_acl_lo/hi` 字段指向一个专用块

xattr 命名空间前缀：`user.`、`trusted.`、`security.`、`system.posix_acl_access`、`system.posix_acl_default`。

### 7.2 POSIX ACL

ACL 作为特殊 xattr 存储：
- `system.posix_acl_access`：文件访问 ACL
- `system.posix_acl_default`：目录默认 ACL（子文件继承）

### 7.3 fscrypt（文件系统级加密）

ext4 支持 fscrypt 加密框架（`include/linux/fscrypt.h`），`EXT4_ENCRYPT_FL`（0x00000800）标志标记已加密的文件或目录。

```
fscrypt 在 ext4 中的集成：
┌─────────────────────────────────────────────────────────┐
│ 目录加密                                                │
│   目录名：明文名 → AES-256-CTS 加密 → 存储加密文件名   │
│   目录项：存储加密名，HTree 索引使用 SipHash           │
│                                                         │
│ 文件内容加密                                            │
│   数据页：明文 → AES-256-XTS（文件级密钥 + 块号 IV）  │
│   密钥：由主密钥派生（HKDF-SHA512），存于 keyring      │
│                                                         │
│ 元数据不加密（inode、extent 树保持明文，防止性能损耗）  │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Fast Commit（快速提交）

### 8.1 问题背景

传统 jbd2 full commit 每次需要写出完整的事务数据，对 `fsync()` 密集型工作负载（如数据库）开销较大。Fast Commit 是 Linux 5.10 引入的优化，仅记录 **增量变更**（delta changes）。

Fast Commit 特性标志：`JBD2_FEATURE_INCOMPAT_FAST_COMMIT`（0x00000020，`include/linux/jbd2.h:286`）。

日志超级块中 `s_num_fc_blks` 字段指定 Fast Commit 专用块数（默认 256，`JBD2_DEFAULT_FAST_COMMIT_BLOCKS`，`include/linux/jbd2.h:70`）。

### 8.2 Fast Commit 记录格式

Fast Commit 将以下信息紧凑地编码在尾部专属块中：
- `EXT4_FC_TAG_INODE`：inode 变更（权限、大小）
- `EXT4_FC_TAG_ADD_RANGE`：新增 extent
- `EXT4_FC_TAG_DEL_RANGE`：删除 extent
- `EXT4_FC_TAG_CREAT`：新建文件/目录
- `EXT4_FC_TAG_UNLINK`：删除目录项
- `EXT4_FC_TAG_LINK`：新建目录项（链接）

### 8.3 性能收益

```
传统 full commit（fsync 场景）：
  write → dirty page → journal commit（写所有脏元数据块）
  延迟：数十毫秒

Fast commit（fsync 场景）：
  write → fast commit block（仅记录增量）
  延迟：< 1ms（对于简单操作）

减少日志写入量：对单文件追加写场景可降低 90%+ 的日志 I/O
```

---

# Part II — btrfs 文件系统

## 9. B-tree 基础与 CoW 语义

### 9.1 设计哲学

btrfs（B-tree File System）由 Oracle 于 2007 年开始开发，核心理念是 **一切皆 B-tree**：元数据、数据索引、校验和、设备信息全部存储在统一的 B-tree 框架中。

与 ext4 使用固定位置元数据（块组、GDT）不同，btrfs 的所有结构都通过 B-tree 键值动态定位，具有极强的灵活性和可扩展性。

### 9.2 `btrfs_key`：B-tree 的寻址核心

`btrfs_key` 是 btrfs 所有 B-tree 项的通用键，定义在 `include/uapi/linux/btrfs_tree.h:479`：

```c
// include/uapi/linux/btrfs_tree.h:479
struct btrfs_key {
    __u64 objectid;  /* 对象ID（inode号、块组起始地址等）*/
    __u8  type;      /* 键类型（决定offset的含义）*/
    __u64 offset;    /* 偏移（含义随type变化）*/
} __attribute__ ((__packed__));
```

键按照 `(objectid, type, offset)` 三元组排序，B-tree 中所有操作（搜索、插入、删除）都通过此键进行。

磁盘格式使用 `btrfs_disk_key`（小端序），内存中转换为 `btrfs_key`（CPU 原生序）。

### 9.3 树节点格式

btrfs B-tree 有两种节点类型：

#### 内部节点（Internal Node / Node）

```
btrfs_node 结构（include/uapi/linux/btrfs_tree.h:583）：
┌─────────────────────────────────────────────────────┐
│ btrfs_header (101 字节)                             │
│   csum[32] + fsid[16] + bytenr[8] + flags[8]       │
│   chunk_tree_uuid[16] + generation[8] + owner[8]   │
│   nritems[4] + level[1]                            │
├─────────────────────────────────────────────────────┤
│ btrfs_key_ptr[0]  (33 字节)                         │
│   key(17B) + blockptr(8B) + generation(8B)          │
├─────────────────────────────────────────────────────┤
│ btrfs_key_ptr[1]                                    │
├─────────────────────────────────────────────────────┤
│ ...（最多 (blocksize - header) / 33 个指针）         │
└─────────────────────────────────────────────────────┘
```

#### 叶子节点（Leaf Node）

```
┌─────────────────────────────────────────────────────┐
│ btrfs_header (101 字节)                             │
├─────────────────────────────────────────────────────┤
│ btrfs_item[0]：key(17B) + offset(4B) + size(4B)    │ ← 固定头部区（从低地址增长）
├─────────────────────────────────────────────────────┤
│ btrfs_item[1]                                       │
├─────────────────────────────────────────────────────┤
│ ...                                                 │
│              [空闲空间]                              │
├─────────────────────────────────────────────────────┤
│ ...item data[1]                                     │ ← 数据区（从高地址增长）
├─────────────────────────────────────────────────────┤
│ item data[0]                                        │
└─────────────────────────────────────────────────────┘
```

叶子节点中，item 头部从块的低地址向高地址增长，item 数据从块的高地址向低地址增长，两者在中间相遇时节点满。

### 9.4 七种树类型

btrfs 维护多棵 B-tree，各司其职（定义在 `include/uapi/linux/btrfs_tree.h:38`）：

```c
// include/uapi/linux/btrfs_tree.h:38
#define BTRFS_ROOT_TREE_OBJECTID       1ULL  /* 根树：指向所有其他树的根 */
#define BTRFS_EXTENT_TREE_OBJECTID     2ULL  /* extent 树：块分配和引用计数 */
#define BTRFS_CHUNK_TREE_OBJECTID      3ULL  /* chunk 树：逻辑地址→物理地址映射 */
#define BTRFS_DEV_TREE_OBJECTID        4ULL  /* 设备树：设备使用情况 */
#define BTRFS_FS_TREE_OBJECTID         5ULL  /* 文件系统树（子卷树）*/
#define BTRFS_CSUM_TREE_OBJECTID       7ULL  /* 校验和树：数据块 checksum */
#define BTRFS_QUOTA_TREE_OBJECTID      8ULL  /* 配额树 */
#define BTRFS_UUID_TREE_OBJECTID       9ULL  /* UUID 树：子卷 UUID 索引 */
#define BTRFS_FREE_SPACE_TREE_OBJECTID 10ULL /* 空闲空间树（v2）*/
```

以及特殊用途树：
```c
#define BTRFS_TREE_LOG_OBJECTID       -6ULL  /* 日志树（fsync 优化）*/
#define BTRFS_TREE_RELOC_OBJECTID     -8ULL  /* 搬迁树（balance 使用）*/
#define BTRFS_DATA_RELOC_TREE_OBJECTID -9ULL /* 数据搬迁树 */
```

```
各树关系示意图：
                      ┌──────────────┐
                      │  Root Tree   │ (objectid=1)
                      │  超级块指向  │
                      └──────┬───────┘
          ┌──────────┬───────┼────────┬─────────┬──────────┐
          ▼          ▼       ▼        ▼         ▼          ▼
     Extent Tree  Chunk   Dev Tree  FS Tree   Csum Tree  UUID Tree
     (块引用计数)  Tree   (设备使用) (文件系统) (数据校验) (UUID索引)
                  (地址映射)
                      │
                      ▼
                  子卷树(snap 1)
                  子卷树(snap 2)
                  ...
```

### 9.5 CoW（写时复制）B-tree 语义

btrfs 的核心机制是 **Copy-on-Write**：当需要修改一个树节点时，不在原地修改，而是分配新块、写入修改后的内容，然后沿树路径向上更新父节点的指针。

```
CoW 修改流程：
  原始树：
    root → [A] → [B] → [leaf L]
                            ↓
  修改 leaf L 中的某个 item：
    1. 分配新块 L'，写入修改后的内容
    2. 需要更新 B 中指向 L 的指针 → B 也触发 CoW → 新块 B'
    3. 需要更新 A 中指向 B 的指针 → A 也触发 CoW → 新块 A'
    4. 更新 root 指针指向 A'

  新树：
    root → [A'] → [B'] → [leaf L']
    旧路径：[A] → [B] → [L] 仍然存在（被快照引用时不释放）
```

这种设计天然支持 **快照**（snapshot）——快照创建时仅需复制树根指针，不需要复制任何数据。

### 9.6 `btrfs_path`：树搜索路径

`struct btrfs_path`（`fs/btrfs/ctree.h:56`）记录从根节点到当前叶子节点的完整路径：

```c
// fs/btrfs/ctree.h:56
struct btrfs_path {
    struct extent_buffer *nodes[BTRFS_MAX_LEVEL]; /* 每层的节点缓冲区 */
    int    slots[BTRFS_MAX_LEVEL];                /* 每层当前 slot 索引 */
    u8     locks[BTRFS_MAX_LEVEL];                /* 每层的锁状态 */
    u8     reada;                                 /* 预读策略 */
    u8     lowest_level;                          /* 搜索停止层级 */
    bool   search_for_split:1;
    bool   keep_locks:1;
    bool   skip_locking:1;
    bool   search_commit_root:1;                  /* 搜索提交根（快照读）*/
    bool   need_commit_sem:1;
    ...
};
```

`BTRFS_MAX_LEVEL = 8`（`include/uapi/linux/btrfs_tree.h:16`），即 B-tree 最多 8 层深。

---

## 10. Extent 分配与 backref 引用计数

### 10.1 `btrfs_extent_item`

定义在 `include/uapi/linux/btrfs_tree.h:792`：

```c
// include/uapi/linux/btrfs_tree.h:792
struct btrfs_extent_item {
    __le64 refs;        /* 该 extent 的引用计数 */
    __le64 generation;  /* 创建时的事务 ID */
    __le64 flags;       /* BTRFS_EXTENT_FLAG_DATA 或 TREE_BLOCK */
} __attribute__ ((__packed__));
```

extent 的键格式：`(bytenr, BTRFS_EXTENT_ITEM_KEY, length)`——即以物理字节地址为 objectid，extent 长度为 offset。

标志位：
```c
// include/uapi/linux/btrfs_tree.h:803
#define BTRFS_EXTENT_FLAG_DATA        (1ULL << 0)  /* 数据 extent */
#define BTRFS_EXTENT_FLAG_TREE_BLOCK  (1ULL << 1)  /* 树节点 extent */
#define BTRFS_BLOCK_FLAG_FULL_BACKREF (1ULL << 8)  /* 使用完整 backref */
```

### 10.2 backref 引用体系

btrfs 使用 **backreference（反向引用）** 追踪每个 extent 的使用者，支持 balance（数据搬迁）和 scrub 等操作。backref 有两种形式：

```
┌─────────────────────────────────────────────────────────────┐
│ Inline backref（内嵌在 extent item 后）                     │
│   - BTRFS_TREE_BLOCK_REF_KEY (176)：树块被哪棵树引用        │
│   - BTRFS_EXTENT_DATA_REF_KEY (178)：数据被哪个文件引用     │
│   - BTRFS_SHARED_BLOCK_REF_KEY (182)：共享树块引用          │
│   - BTRFS_SHARED_DATA_REF_KEY (184)：共享数据引用           │
└─────────────────────────────────────────────────────────────┘
```

当一个 extent 被多个子卷（通过快照或 reflink）共享时，`refs > 1`，写时必须先 CoW。

引用计数的典型生命周期：
```
分配（refs=1）→ 快照创建（refs=2）→ 其中一个子卷删除文件（refs=1）
→ 另一个子卷删除（refs=0）→ 释放 extent
```

### 10.3 关键 item 类型键值

定义在 `include/uapi/linux/btrfs_tree.h`：

| 键类型                       | 值  | 含义                            |
|------------------------------|-----|---------------------------------|
| `BTRFS_INODE_ITEM_KEY`       | 1   | inode 元数据                    |
| `BTRFS_INODE_REF_KEY`        | 12  | 目录到 inode 的反向引用         |
| `BTRFS_XATTR_ITEM_KEY`       | 24  | 扩展属性                        |
| `BTRFS_DIR_ITEM_KEY`         | 84  | 目录项（name → inode 映射）     |
| `BTRFS_DIR_INDEX_KEY`        | 96  | 目录项索引（readdir 顺序）      |
| `BTRFS_EXTENT_DATA_KEY`      | 108 | 文件数据 extent                 |
| `BTRFS_EXTENT_CSUM_KEY`      | 128 | 数据 checksum                   |
| `BTRFS_ROOT_ITEM_KEY`        | 132 | 子卷/快照根                     |
| `BTRFS_EXTENT_ITEM_KEY`      | 168 | extent 引用计数                 |
| `BTRFS_BLOCK_GROUP_ITEM_KEY` | 192 | 块组信息                        |
| `BTRFS_DEV_ITEM_KEY`         | 216 | 设备信息                        |
| `BTRFS_CHUNK_ITEM_KEY`       | 228 | chunk 逻辑→物理映射             |

---

## 11. 子卷与快照

### 11.1 `btrfs_root`：子卷/树的内存表示

定义在 `fs/btrfs/ctree.h:173`：

```c
// fs/btrfs/ctree.h:173
struct btrfs_root {
    struct rb_node          rb_node;
    struct extent_buffer    *node;          /* 当前根节点 */
    struct extent_buffer    *commit_root;   /* 最后一次提交的根 */
    struct btrfs_root       *log_root;      /* 日志树根 */
    struct btrfs_root       *reloc_root;    /* 搬迁树根 */
    unsigned long           state;          /* 状态标志位 */
    struct btrfs_root_item  root_item;      /* 磁盘上的根 item */
    struct btrfs_key        root_key;       /* 该根的键 */
    struct btrfs_fs_info    *fs_info;
    ...
    int     log_transid;              /* 日志事务 ID */
    int     last_log_commit;          /* 最后提交的日志 transid */
    u64     last_trans;               /* 最后修改的事务 ID */
    u64     free_objectid;            /* 下一个可用 objectid */
    ...
    struct list_head delalloc_inodes; /* 有 delalloc 的 inode 链表 */
    struct list_head ordered_extents; /* 有序 extent 链表 */
    ...
    int     send_in_progress;         /* 正在进行 btrfs send 的数量 */
    int     dedupe_in_progress;       /* 正在进行去重的数量 */
    struct btrfs_drew_lock snapshot_lock; /* 快照创建与 nocow 写入的互斥 */
    ...
    refcount_t refs;                  /* 引用计数 */
};
```

根状态标志（`fs/btrfs/ctree.h:99`）：
```c
BTRFS_ROOT_IN_TRANS_SETUP    // 事务注册进行中
BTRFS_ROOT_SHAREABLE         // 可被多棵树共享（子卷树）
BTRFS_ROOT_TRACK_DIRTY       // 追踪脏节点
BTRFS_ROOT_DIRTY             // 根已被修改
BTRFS_ROOT_DELETING          // 正在删除
BTRFS_ROOT_HAS_LOG_TREE      // 有日志树
```

### 11.2 快照创建机制

btrfs 快照创建通过 `btrfs_pending_snapshot`（`fs/btrfs/transaction.h:175`）在事务提交时完成：

```c
// fs/btrfs/transaction.h:175
struct btrfs_pending_snapshot {
    struct dentry           *dentry;     /* 快照目标目录项 */
    struct btrfs_inode      *dir;        /* 父目录 inode */
    struct btrfs_root       *root;       /* 被快照的源子卷 */
    struct btrfs_root_item  *root_item;  /* 新快照的 root item */
    struct btrfs_root       *snap;       /* 创建的新快照根 */
    struct btrfs_qgroup_inherit *inherit;
    struct btrfs_path       *path;
    struct btrfs_block_rsv  block_rsv;   /* 空间预留 */
    int                     error;
    dev_t                   anon_dev;    /* 匿名块设备号 */
    bool                    readonly;    /* 只读快照 */
    struct list_head        list;        /* 挂入 transaction->pending_snapshots */
};
```

快照创建步骤：
```
用户 ioctl(BTRFS_IOC_SNAP_CREATE)
    ↓
btrfs_mksubvol() → 准备 btrfs_pending_snapshot
    ↓
挂入 current transaction 的 pending_snapshots 链表
    ↓
事务提交时：create_pending_snapshot()
    1. 分配新 root objectid
    2. CoW 复制源子卷的根节点（仅引用，不复制数据）
    3. 在父目录中创建目录项
    4. 在 Root Tree 中插入新的 root item
    5. 增加所有共享 extent 的 backref 引用计数

整个过程是 O(1)——与数据量无关，只复制一个树根节点！
```

### 11.3 快照只读与 btrfs send/receive

**只读快照** 通过 `BTRFS_ROOT_SUBVOL_RDONLY` 标志标记。btrfs send/receive 利用只读快照实现增量数据传输：

```
btrfs send 原理（增量发送）：
  btrfs send -p <parent_snapshot> <child_snapshot>
    ↓
  遍历 child_snapshot 与 parent_snapshot 的 B-tree 差异
    ↓
  对每个差异生成 send stream 命令：
    BTRFS_SEND_C_SNAPSHOT  - 创建快照
    BTRFS_SEND_C_MKFILE    - 创建文件
    BTRFS_SEND_C_WRITE     - 写入数据
    BTRFS_SEND_C_CLONE     - reflink 复制（共享 extent）
    BTRFS_SEND_C_UNLINK    - 删除文件
    BTRFS_SEND_C_RENAME    - 重命名
    BTRFS_SEND_C_SET_XATTR - 设置 xattr
    ...
    BTRFS_SEND_C_END       - 结束标志
```

### 11.4 reflink（FICLONERANGE）

btrfs 支持文件级 CoW 克隆（`ioctl(FICLONERANGE)`），允许两个文件共享相同的 extent，只有写入时才触发 CoW 分裂：

```
reflink 操作：
  file A: [extent E1][extent E2][extent E3]
                      ↓
  ioctl(FICLONERANGE, A→B)
  file B: [extent E1][extent E2][extent E3]  (共享 extent，refs=2)
                      ↓
  写入 B 的 extent E2：
  file B: [extent E1][新 extent E2'][extent E3] (E2' 是 CoW 副本)
  file A: [extent E1][extent E2][extent E3]     (E1/E3 仍共享，refs=2)
```

---

## 12. btrfs 事务机制

### 12.1 `btrfs_transaction`

定义在 `fs/btrfs/transaction.h:50`：

```c
// fs/btrfs/transaction.h:50
struct btrfs_transaction {
    u64                 transid;             /* 事务 ID */
    atomic_t            num_extwriters;      /* 外部写者数（需为 0 才能提交）*/
    atomic_t            num_writers;         /* 总写者数 */
    refcount_t          use_count;
    unsigned long       flags;
    enum btrfs_trans_state state;            /* 事务状态 */
    int                 aborted;             /* 中止错误码 */
    struct list_head    list;
    struct extent_io_tree dirty_pages;       /* 脏页追踪 */
    time64_t            start_time;
    wait_queue_head_t   writer_wait;
    wait_queue_head_t   commit_wait;
    struct list_head    pending_snapshots;   /* 待创建快照链表 */
    struct list_head    dev_update_list;
    struct list_head    dirty_bgs;           /* 脏块组链表 */
    struct list_head    io_bgs;
    struct list_head    dropped_roots;       /* 已删除树链表 */
    struct extent_io_tree pinned_extents;    /* 锁定（不可释放）extent */
    ...
};
```

### 12.2 `btrfs_trans_handle`

用户代码通过 `btrfs_trans_handle` 参与事务（`fs/btrfs/transaction.h:138`）：

```c
// fs/btrfs/transaction.h:138
struct btrfs_trans_handle {
    u64                     transid;
    u64                     bytes_reserved;           /* 已预留字节数 */
    u64                     delayed_refs_bytes_reserved;
    u64                     chunk_bytes_reserved;
    unsigned long           delayed_ref_updates;      /* 延迟引用更新数 */
    unsigned long           delayed_ref_csum_deletions;
    struct btrfs_transaction *transaction;            /* 所属事务 */
    struct btrfs_block_rsv  *block_rsv;               /* 当前块预留 */
    struct btrfs_block_rsv  *orig_rsv;
    struct btrfs_pending_snapshot *pending_snapshot;  /* 挂起的快照 */
    refcount_t              use_count;
    unsigned int            type;
    short                   aborted;                  /* 中止状态 */
    bool                    adding_csums;
    bool                    allocating_chunk;
    bool                    removing_chunk;
    bool                    reloc_reserved;
    bool                    in_fsync;
    struct btrfs_fs_info    *fs_info;
    struct list_head        new_bgs;
    struct btrfs_block_rsv  delayed_rsv;
};
```

### 12.3 事务合并与提交

btrfs 的一个重要特性是 **事务合并**：多个并发的文件系统操作共享同一个运行事务，减少提交频率：

```
btrfs 事务生命周期：
┌─────────────────────────────────────────────────────────────┐
│ TRANS_STATE_RUNNING          │ 接受写入，可以加入 handle   │
├─────────────────────────────────────────────────────────────┤
│ TRANS_STATE_COMMIT_PREP      │ 准备提交，不再接受新写入    │
├─────────────────────────────────────────────────────────────┤
│ TRANS_STATE_COMMIT_START     │ 开始提交流程                │
├─────────────────────────────────────────────────────────────┤
│ TRANS_STATE_COMMIT_DOING     │ 提交核心操作（写树/extent） │
├─────────────────────────────────────────────────────────────┤
│ TRANS_STATE_UNBLOCKED        │ 写 extent tree、chunk tree  │
├─────────────────────────────────────────────────────────────┤
│ TRANS_STATE_SUPER_COMMITTED  │ 更新超级块                  │
├─────────────────────────────────────────────────────────────┤
│ TRANS_STATE_COMPLETED        │ 事务完成                    │
└─────────────────────────────────────────────────────────────┘
```

`btrfs_commit_transaction()`（`fs/btrfs/transaction.c:2222`）是提交入口，包含竞争处理逻辑：若多个调用者同时提交同一事务，只有一个会实际执行提交工作，其他等待完成。

### 12.4 日志树（Log Tree）崩溃恢复

btrfs 日志树（`BTRFS_TREE_LOG_OBJECTID = -6`）用于 `fsync()` 操作的快速落盘，类似 ext4 的 jbd2 但更精细：

```
btrfs fsync 路径（有日志树时）：
  fsync(fd)
    ↓
  btrfs_sync_log()
    ↓
  1. 将修改的 inode 及其相关 extent 写入日志树
  2. 写 commit block（log_transid 递增）
  3. 不需要提交完整事务

崩溃恢复时：
  mount → 检查超级块 → 发现 log_transid > last_committed_log
    ↓
  btrfs_recover_log_tree()
    ↓
  回放日志树中记录的操作到主 FS 树
    ↓
  清空日志树
```

每个子卷树都有独立的日志树，`btrfs_root` 结构中的 `log_transid`、`last_log_commit` 字段（`fs/btrfs/ctree.h:210`）用于追踪状态。

---

## 13. 数据完整性

### 13.1 校验和算法

btrfs 对所有数据块和元数据块计算校验和，支持四种算法（可在 `mkfs.btrfs -O` 时选择）：

```
┌────────────────────────────────────────────────────────────┐
│ 算法        │ 大小  │ 特点                                  │
├────────────────────────────────────────────────────────────┤
│ crc32c      │ 4B    │ 默认，硬件加速，速度最快              │
│ xxhash      │ 8B    │ 非加密，碰撞率低于 crc32c             │
│ sha256      │ 32B   │ 加密哈希，可信引导场景                │
│ blake2b     │ 32B   │ 加密哈希，比 sha256 更快              │
└────────────────────────────────────────────────────────────┘
```

元数据块的校验和存储在 `btrfs_header.csum[BTRFS_CSUM_SIZE]` 字段（`include/uapi/linux/btrfs_tree.h:490`）。

数据块的校验和存储在独立的 Checksum Tree（`BTRFS_CSUM_TREE_OBJECTID = 7`）中，键格式为 `(BTRFS_EXTENT_CSUM_OBJECTID, BTRFS_EXTENT_CSUM_KEY, bytenr)`。

### 13.2 Scrub 在线扫描修复

btrfs scrub（`ioctl(BTRFS_IOC_SCRUB)`）在不影响正常 I/O 的情况下，后台遍历所有数据和元数据块，验证校验和并修复损坏：

```
scrub 工作流程：
  遍历 Extent Tree（所有已分配 extent）
    ↓
  对每个 extent：读取物理数据 → 重新计算 checksum → 与存储值比较
    ↓
  若 checksum 不匹配（静默数据损坏）：
    ├── 如有 RAID1/10/DUP 镜像：从镜像读取 → 验证 → 回写修复
    └── 如无镜像：报告错误（无法修复）
    ↓
  更新 scrub 进度统计（/sys/fs/btrfs/UUID/scrub/）
```

`btrfs_scrub_dev()` 是 scrub 的入口函数（`fs/btrfs/scrub.c`）。

### 13.3 数据校验在 I/O 路径中的位置

```
写入路径：
  用户数据 → page cache → btrfs_submit_bio()
    → 计算 checksum（btrfs_csum_one_bio）
    → 写入 Csum Tree
    → 写入数据块

读取路径：
  btrfs_readahead() / btrfs_read_folio()
    → 读取数据块
    → 从 Csum Tree 获取期望 checksum
    → btrfs_check_data_csum()
    → 校验失败：标记错误，尝试从镜像读取
```

---

## 14. 压缩

### 14.1 支持的算法

btrfs 支持三种压缩算法，通过挂载选项 `compress=` 或 `compress-force=` 启用：

```
┌────────────────────────────────────────────────────────────┐
│ 算法   │ 特点                                              │
├────────────────────────────────────────────────────────────┤
│ zlib   │ 默认级别 3，压缩率高，CPU 开销大                  │
│        │ BTRFS_ZLIB_DEFAULT_LEVEL = 3                      │
├────────────────────────────────────────────────────────────┤
│ lzo    │ 速度最快，压缩率低，适合 CPU 密集型场景           │
├────────────────────────────────────────────────────────────┤
│ zstd   │ 压缩率与速度均衡，支持 1~15 级，现代首选          │
└────────────────────────────────────────────────────────────┘
```

### 14.2 压缩实现架构

`struct compressed_bio`（`fs/btrfs/compression.h:44`）是压缩 I/O 的核心结构：

```c
// fs/btrfs/compression.h:44
struct compressed_bio {
    u64          start;             /* 在 inode 中的起始偏移 */
    unsigned int len;               /* 未压缩数据大小 */
    unsigned int compressed_len;    /* 压缩后磁盘大小 */
    u8           compress_type;     /* 压缩算法类型 */
    bool         writeback;         /* 是否为 writeback 写 */
    struct btrfs_bio *orig_bbio;    /* 原始 bio（读取时） */
    struct btrfs_bio bbio;          /* 必须最后，含实际 bio */
};
```

压缩约束（`fs/btrfs/compression.h:35`）：
```c
// fs/btrfs/compression.h:35
#define BTRFS_MAX_COMPRESSED       (SZ_128K)  /* 压缩数据磁盘最大 128KB */
#define BTRFS_MAX_UNCOMPRESSED     (SZ_128K)  /* 待压缩数据最大 128KB */
```

### 14.3 压缩 I/O 路径

```
写入压缩数据路径：
  writepage() → inode compress_type != NONE
    ↓
  btrfs_compress_pages()（各算法实现）
    ├── zlib: deflate
    ├── lzo:  lzo1x_1_compress
    └── zstd: zstd_compress_stream
    ↓
  压缩成功（压缩率 > 阈值）：
    → 分配压缩 extent（长度 = compressed_len）
    → 在 FS Tree 中写入 BTRFS_EXTENT_DATA_KEY（带 BTRFS_FILE_EXTENT_REG 类型）
    → 标记 compression 字段
  压缩无效（数据不可压缩）：
    → 回退到普通写入路径

读取压缩数据路径：
  readpage() → 检测 extent 的 compression 字段
    ↓
  读取压缩块 → btrfs_decompress()
    → 解压到目标页
```

---

## 15. RAID 模式

btrfs 通过 Chunk Tree 实现软件 RAID，不依赖 md-raid。支持以下 RAID 级别：

```
┌────────────────────────────────────────────────────────────────────┐
│ 模式      │ 最少设备 │ 容错       │ 读性能  │ 写性能 │ 空间效率   │
├────────────────────────────────────────────────────────────────────┤
│ single    │ 1        │ 无         │ 1x      │ 1x     │ 100%       │
│ DUP       │ 1        │ 同盘双副本 │ 1x      │ 0.5x   │ 50%        │
│ RAID0     │ 2        │ 无         │ Nx      │ Nx     │ 100%       │
│ RAID1     │ 2        │ 1 盘故障   │ 2x      │ 0.5x   │ 50%        │
│ RAID1C3   │ 3        │ 2 盘故障   │ 3x      │ 0.33x  │ 33%        │
│ RAID1C4   │ 4        │ 3 盘故障   │ 4x      │ 0.25x  │ 25%        │
│ RAID5     │ 3        │ 1 盘故障   │ (N-1)x  │ (N-1)x │ (N-1)/N   │
│ RAID6     │ 4        │ 2 盘故障   │ (N-2)x  │ (N-2)x │ (N-2)/N   │
│ RAID10    │ 4        │ 1 盘故障   │ 2x      │ 1x     │ 50%        │
└────────────────────────────────────────────────────────────────────┘
```

**注意**：btrfs RAID5/6 存在已知的 "write hole" 问题（即崩溃时奇偶校验块与数据块不一致），生产环境应谨慎使用。

Chunk Tree（`BTRFS_CHUNK_TREE_OBJECTID = 3`）负责逻辑地址到物理地址的映射，每个 `btrfs_chunk` item 包含条带信息（stripe count、stripe length、RAID 类型），在挂载时被读入内存的 `fs_info->mapping_tree`，所有 I/O 地址转换都通过此结构完成。

---

# Part III — 综合对比

## 16. ext4 vs btrfs 综合对比

### 16.1 架构对比

```
ext4 架构：
┌──────────────────────────────────────────────────────────┐
│  VFS 层                                                  │
├──────────────────────────────────────────────────────────┤
│  ext4 文件系统层                                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ inode 层 │ │ extent树 │ │ mballoc  │ │ dir/xattr│   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
├──────────────────────────────────────────────────────────┤
│  jbd2 日志层（独立模块）                                  │
├──────────────────────────────────────────────────────────┤
│  块设备层（静态布局：超级块/GDT/块组）                    │
└──────────────────────────────────────────────────────────┘

btrfs 架构：
┌──────────────────────────────────────────────────────────┐
│  VFS 层                                                  │
├──────────────────────────────────────────────────────────┤
│  btrfs 文件系统层                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ 子卷/快照│ │ 事务引擎 │ │ 压缩层   │ │ checksum │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │ CoW B-tree 引擎（统一处理所有树操作）             │   │
│  └──────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────┤
│  软件 RAID 层（Chunk Tree 管理）                         │
├──────────────────────────────────────────────────────────┤
│  物理设备层（动态地址映射，支持多设备）                   │
└──────────────────────────────────────────────────────────┘
```

### 16.2 特性对比表

| 特性                | ext4                           | btrfs                              |
|---------------------|--------------------------------|------------------------------------|
| 初始设计年代         | 2006（ext3 演进）               | 2007（全新设计）                    |
| 元数据结构           | 固定布局（块组/GDT/inode表）   | 全 B-tree 动态布局                 |
| 数据寻址             | extent 树（4 层）               | B-tree 文件 extent 项              |
| 写语义               | in-place（就地覆写）           | CoW（写时复制）                    |
| 日志/一致性          | jbd2（外部日志层）             | 内置事务 + 日志树（fsync 优化）    |
| 快照                 | 不支持                         | 原生 O(1) 快照                     |
| 子卷                 | 不支持                         | 原生支持，独立 B-tree              |
| 多设备/RAID          | 不支持（需外部 md/LVM）        | 原生软件 RAID（RAID0/1/5/6/10）    |
| 校验和               | 元数据 crc32c（可选）          | 数据+元数据 checksum（强制）       |
| 在线 scrub           | 不支持                         | 支持（online 修复）                |
| 压缩                 | 不支持                         | zlib/lzo/zstd（透明压缩）          |
| reflink              | 支持（部分内核版本）            | 完整支持（FICLONERANGE）           |
| 在线增/缩容          | 支持在线扩容，缩容需 offline   | 支持在线增删设备                   |
| 加密                 | fscrypt（文件/目录级）         | fscrypt（文件/目录级）             |
| 最大文件大小          | 16TB（4K block）               | 16EB                               |
| 最大文件系统大小      | 1EB（理论）                    | 16EB                               |
| 最大子目录数          | 65000 个硬链接                 | 65535（BTRFS_LINK_MAX）            |
| Fast Commit          | 支持（Linux 5.10+）            | 日志树（同等作用）                 |
| 成熟度与稳定性        | 极高（生产首选）               | 高（RAID5/6 需谨慎）               |

### 16.3 日志/一致性机制对比

```
ext4 + jbd2 事务流：
  handle_start → 操作元数据 → handle_stop
       ↓
  jbd2 内部：descriptor block + metadata blocks + commit block
       ↓
  日志落盘 → 原始位置更新 → checkpoint

btrfs 事务流：
  trans_start → CoW 修改 B-tree → trans_commit
       ↓
  btrfs 内部：写新 CoW 块 → 更新父节点 → 更新超级块（原子）
       ↓
  无需单独日志（CoW 本身即是原子性保障）
  快速路径：日志树（仅 fsync 场景记录增量）
```

btrfs 的 CoW 语义提供了比 jbd2 更强的原子性保证：超级块更新是最后一步，失败时新数据被丢弃，旧状态完全保留，不需要"undo"日志。

### 16.4 块分配策略对比

```
ext4 mballoc：
  基于块组位图 → 伙伴系统（buddy cache）→ 多级 criteria
  目标：最大化连续块分配，减少碎片
  物理地址与逻辑地址：固定映射（块组编号 × 每组块数 + 偏移）

btrfs extent allocator：
  基于 Extent Tree → Block Group → Free Space Tree
  目标：考虑 RAID stripe 对齐、设备负载均衡
  物理地址通过 Chunk Tree 动态映射，支持动态条带分配
```

### 16.5 适用场景建议

```
推荐使用 ext4 的场景：
  ✓ 生产环境数据库服务器（需要极高稳定性）
  ✓ 对文件系统 bug 容忍度低的关键业务
  ✓ 性能极端敏感、延迟敏感的应用
  ✓ 嵌入式系统（内存受限，需要简单可靠）
  ✓ 旧内核环境（2.6.x 时代）

推荐使用 btrfs 的场景：
  ✓ 需要快照和增量备份（btrfs send/receive）
  ✓ 多设备存储池（原生 RAID，省去 LVM）
  ✓ 对数据静默损坏敏感的场景（checksum + scrub）
  ✓ 大量小文件、需要透明压缩
  ✓ 开发/测试环境（快照便于回滚）
  ✓ OpenSUSE/Fedora 等以 btrfs 为默认 FS 的发行版生态
```

---

## 17. ext4 日志信用（Journal Credits）机制

### 17.1 信用预算模型

jbd2 使用 **信用（credits）** 机制来限制单个事务可以修改的块数，防止日志溢出。每次文件系统操作在调用 `jbd2_journal_start()` 时必须声明所需的最大信用数。

```c
// fs/ext4/ext4_jbd2.h:33
#define EXT4_SINGLEDATA_TRANS_BLOCKS(sb)  \
    (ext4_has_feature_extents(sb) ? 20U : 8U)
```

对于 extent 模式，单次数据修改最多需要 20 个日志块（5 层树节点 × 2（位图+组摘要）+ inode + superblock）。常用宏定义：

```c
// fs/ext4/ext4_jbd2.h:40-75
#define EXT4_XATTR_TRANS_BLOCKS        6U
#define EXT4_DATA_TRANS_BLOCKS(sb)     (EXT4_SINGLEDATA_TRANS_BLOCKS(sb) + \
                                        EXT4_XATTR_TRANS_BLOCKS - 2 + \
                                        EXT4_MAXQUOTAS_TRANS_BLOCKS(sb))
#define EXT4_META_TRANS_BLOCKS(sb)     (EXT4_XATTR_TRANS_BLOCKS + \
                                        EXT4_MAXQUOTAS_TRANS_BLOCKS(sb))
#define EXT4_MAX_TRANS_DATA            64U
#define EXT4_RESERVE_TRANS_BLOCKS      12U
```

### 17.2 信用扩展机制

当长操作（如大文件写入或截断）耗尽信用时，ext4 使用 `ext4_journal_extend()` 尝试扩展当前 handle 的信用，失败则调用 `ext4_journal_restart()` 停止并重启一个新事务：

```
信用管理流程：
  jbd2_journal_start(j, nblocks) → h_total_credits = nblocks
       ↓
  每次 ext4_journal_get_write_access() → credits--
       ↓
  credits < EXT4_RESERVE_TRANS_BLOCKS？
    ├── 是 → ext4_journal_extend() 尝试追加信用
    │         失败 → ext4_journal_restart() 重启事务
    └── 否 → 继续
       ↓
  jbd2_journal_stop() → 剩余 credits 归还给事务
```

这种模型保证了日志永远不会因单个操作而溢出，同时通过精确的信用计算避免过度保留日志空间。

---

## 18. ext4 超级块与特性标志

### 18.1 特性分类体系

ext4 超级块将特性标志分为三类，影响未支持内核的挂载行为：

```
┌─────────────────────────────────────────────────────────────────┐
│ 特性类型           │ 未知特性时的行为                           │
├─────────────────────────────────────────────────────────────────┤
│ s_feature_compat   │ 可以挂载（兼容特性，忽略未知位）           │
│ s_feature_ro_compat│ 只读挂载（如 huge_file、dir_nlink）        │
│ s_feature_incompat │ 拒绝挂载（如 extents、64bit、flex_bg）     │
└─────────────────────────────────────────────────────────────────┘
```

关键不兼容特性（`s_feature_incompat`）：

| 特性标志                         | 含义                              |
|----------------------------------|-----------------------------------|
| `EXT4_FEATURE_INCOMPAT_EXTENTS`  | extent 树（替代间接块）           |
| `EXT4_FEATURE_INCOMPAT_64BIT`    | 64 位块地址支持                   |
| `EXT4_FEATURE_INCOMPAT_FLEX_BG`  | 灵活块组                          |
| `EXT4_FEATURE_INCOMPAT_INLINE_DATA` | inline data 支持               |
| `EXT4_FEATURE_INCOMPAT_ENCRYPT`  | fscrypt 加密                      |
| `EXT4_FEATURE_INCOMPAT_CSUM_SEED`| 校验和种子存于超级块              |
| `EXT4_FEATURE_INCOMPAT_LARGEDIR` | 大目录（>2GB）支持                |

只读兼容特性（`s_feature_ro_compat`）：

| 特性标志                          | 含义                              |
|-----------------------------------|-----------------------------------|
| `EXT4_FEATURE_RO_COMPAT_SPARSE_SUPER` | 稀疏超级块副本                |
| `EXT4_FEATURE_RO_COMPAT_HUGE_FILE`   | 大文件（>2GB）                 |
| `EXT4_FEATURE_RO_COMPAT_DIR_NLINK`   | 目录硬链接数超过 65000         |
| `EXT4_FEATURE_RO_COMPAT_METADATA_CSUM` | 元数据校验和                 |
| `EXT4_FEATURE_RO_COMPAT_QUOTA`       | 配额                           |
| `EXT4_FEATURE_RO_COMPAT_PROJECT`     | 项目配额                       |
| `EXT4_FEATURE_RO_COMPAT_VERITY`      | fsverity                       |

### 18.2 磁盘布局参数计算

以典型 ext4 格式化参数为例（4KB block，inode 大小 256B）：

```
块组参数计算：
  s_blocks_per_group = 32768（4KB块时，默认 = 8 × block_size_bits）
  s_inodes_per_group = 8192（默认，可通过 mke2fs -i 调整）
  s_inode_size       = 256（现代内核默认，含 xattr 空间）

GDT 占用：
  sizeof(ext4_group_desc) = 64B（64位模式）
  每个 4KB 块可存放：4096 / 64 = 64 个组描述符

inode 表占用：
  每块组 inode 表块数 = (8192 × 256) / 4096 = 512 块

每块组开销：
  1（块位图）+ 1（inode位图）+ 512（inode表）= 514 块元数据
  数据块：32768 - 514 = 32254 块
  元数据开销比例：约 1.6%
```

---

## 19. btrfs inode 与文件 extent

### 19.1 `btrfs_inode_item`

btrfs 将 inode 作为普通 B-tree 项存储，定义在 `include/uapi/linux/btrfs_tree.h:881`：

```c
// include/uapi/linux/btrfs_tree.h:881
struct btrfs_inode_item {
    __le64 generation;    /* NFS 风格的 generation */
    __le64 transid;       /* 最后修改此 inode 的事务 ID */
    __le64 size;          /* 文件逻辑大小（字节）*/
    __le64 nbytes;        /* 磁盘占用字节数（含所有 extent）*/
    __le64 block_group;   /* 文件所在块组提示 */
    __le32 nlink;         /* 硬链接数 */
    __le32 uid;
    __le32 gid;
    __le32 mode;
    __le64 rdev;
    __le64 flags;
    __le64 sequence;      /* NFS 修改序列号 */
    __le64 reserved[4];
    struct btrfs_timespec atime;
    struct btrfs_timespec ctime;
    struct btrfs_timespec mtime;
    struct btrfs_timespec otime;  /* 创建时间（origin time）*/
} __attribute__ ((__packed__));
```

与 ext4 的关键区别：btrfs inode item 不包含任何块指针，数据块通过 **BTRFS_EXTENT_DATA_KEY** 类型的独立 B-tree 项表示，允许一个文件的所有 extent 以连续键值范围存储，天然支持高效的范围查询。

键格式：`(ino, BTRFS_INODE_ITEM_KEY=1, 0)`

### 19.2 文件 extent 项

文件数据 extent 使用 `BTRFS_EXTENT_DATA_KEY`（108）类型，键为 `(ino, 108, file_offset)`。其数据体为 `btrfs_file_extent_item`，记录逻辑偏移到物理 extent 的映射：

```
btrfs 文件数据查找流程：
  open(file)
    ↓
  查找 FS Tree 中 (ino, BTRFS_EXTENT_DATA_KEY, offset)
    ↓
  找到 btrfs_file_extent_item：
    type = BTRFS_FILE_EXTENT_REG（普通）
         | BTRFS_FILE_EXTENT_INLINE（内联，数据在叶子节点内）
         | BTRFS_FILE_EXTENT_PREALLOC（预分配）
    compression = 0（无压缩）| 1（zlib）| 2（lzo）| 3（zstd）
    disk_bytenr  = 物理 extent 起始字节地址
    disk_num_bytes = extent 总字节数
    offset       = extent 内偏移（reflink 裁剪时非零）
    num_bytes    = 文件中该 extent 映射的长度
    ↓
  通过 Chunk Tree 将 disk_bytenr（逻辑地址）转换为物理地址
```

### 19.3 btrfs root item

子卷根的 on-disk 表示（`include/uapi/linux/btrfs_tree.h:930`）包含完整的元数据：

```c
// include/uapi/linux/btrfs_tree.h:930（btrfs_root_item 主要字段）
struct btrfs_root_item {
    struct btrfs_inode_item inode;  /* 该子卷的 inode 信息 */
    __le64 generation;
    __le64 root_dirid;              /* 子卷根目录的 inode 号 */
    __le64 bytenr;                  /* 根节点物理块地址 */
    __le64 byte_limit;
    __le64 bytes_used;
    __le64 last_snapshot;           /* 最后一次快照时的 transid */
    __le64 flags;                   /* BTRFS_ROOT_SUBVOL_RDONLY 等 */
    __le32 refs;                    /* 引用计数 */
    ...
    __le64 generation_v2;
    __u8   uuid[BTRFS_UUID_SIZE];          /* 本子卷 UUID */
    __u8   parent_uuid[BTRFS_UUID_SIZE];   /* 父快照 UUID */
    __u8   received_uuid[BTRFS_UUID_SIZE]; /* btrfs receive 时的源 UUID */
    __le64 ctransid;   /* inode 变更时更新 */
    __le64 otransid;   /* 创建时的 transid */
    __le64 stransid;   /* send 时的 transid */
    __le64 rtransid;   /* receive 时的 transid */
    ...
};
```

`stransid` 和 `rtransid` 字段支持 btrfs send/receive 工作流的幂等性检测——接收端可以验证是否已经接收过相同快照，避免重复传输。

---

## 20. btrfs 空间管理深度

### 20.1 Block Group（块组）

btrfs 的块组与 ext4 的块组概念不同——btrfs 块组是动态分配的逻辑地址范围，而非固定位置。每个块组通过 `BTRFS_BLOCK_GROUP_ITEM_KEY`（192）存储在 Extent Tree 中。

```
btrfs 块组类型标志：
  BTRFS_BLOCK_GROUP_DATA     = 0x001  纯数据
  BTRFS_BLOCK_GROUP_SYSTEM   = 0x002  系统元数据（Chunk/Root Tree）
  BTRFS_BLOCK_GROUP_METADATA = 0x004  普通元数据
  BTRFS_BLOCK_GROUP_RAID0    = 0x008  RAID0 条带
  BTRFS_BLOCK_GROUP_RAID1    = 0x010  RAID1 镜像
  BTRFS_BLOCK_GROUP_DUP      = 0x020  同盘双副本
  BTRFS_BLOCK_GROUP_RAID10   = 0x040  RAID10
  BTRFS_BLOCK_GROUP_RAID5    = 0x080  RAID5
  BTRFS_BLOCK_GROUP_RAID6    = 0x100  RAID6
  BTRFS_BLOCK_GROUP_RAID1C3  = 0x200  RAID1 三副本
  BTRFS_BLOCK_GROUP_RAID1C4  = 0x400  RAID1 四副本
```

### 20.2 Free Space Tree（空闲空间树 v2）

btrfs 支持两种空闲空间追踪方式：

1. **Free Space Cache v1**：每个块组有一个专用 inode，将空闲区域存储为文件数据
2. **Free Space Tree v2**（`BTRFS_FREE_SPACE_TREE_OBJECTID = 10`）：所有空闲信息存储在专用 B-tree 中

三种 v2 键类型（`include/uapi/linux/btrfs_tree.h:258`）：
```c
// include/uapi/linux/btrfs_tree.h:266
#define BTRFS_FREE_SPACE_INFO_KEY   198  /* 块组的空闲空间统计 */
// include/uapi/linux/btrfs_tree.h:272
#define BTRFS_FREE_SPACE_EXTENT_KEY 199  /* 记录单个空闲 extent */
// include/uapi/linux/btrfs_tree.h:280
#define BTRFS_FREE_SPACE_BITMAP_KEY 200  /* 高度碎片化时用位图 */
```

当块组碎片化严重（空闲区域数超过阈值）时，btrfs 自动将该块组的空闲空间表示从 extent 列表切换为位图，控制 B-tree 膨胀。

### 20.3 Chunk Tree 地址转换

```
逻辑地址 → 物理地址转换（读/写 I/O 路径）：
  logical_addr（btrfs 内部地址）
      ↓
  btrfs_map_block(fs_info, rw, logical, length, &bbio)
      ↓
  查找 fs_info->mapping_tree（内存中的 chunk 映射）
      ↓
  找到对应 btrfs_chunk：
    type = RAID1：
      stripe[0].dev → devid → dev->bdev, offset
      stripe[1].dev → devid → dev->bdev, offset（镜像）
    type = RAID0：
      stripe_nr = logical / stripe_len
      stripe_offset = logical % stripe_len
      devid = stripe_nr % num_stripes
      physical = stripe[devid].offset + stripe_nr/num_stripes × stripe_len + stripe_offset
      ↓
  提交 bio 到对应物理设备
```

---

## 21. ext4 与 btrfs 性能调优

### 21.1 ext4 挂载选项调优

```
关键挂载选项（/etc/fstab 或 mount -o）：

data=ordered（默认）：
  data=writeback  → 最高性能，崩溃可能暴露旧数据（适合数据库有自己WAL的场景）
  data=journal    → 最安全，性能最低（适合关键元数据）

barrier=0         → 禁用写屏障（SSD 或有 BBU 的 RAID 控制器可考虑）
noatime           → 禁用 atime 更新，减少不必要写入
nodiratime        → 仅禁用目录 atime 更新
delalloc（默认）  → 延迟分配（性能关键）
nodelalloc        → 立即分配（实时性要求高的场景）
journal_async_commit → 异步提交 commit block（降低 fsync 延迟）
commit=N          → 日志提交间隔（默认 5 秒）
stripe=N          → RAID 条带大小提示（影响 mballoc 对齐）
```

### 21.2 btrfs 挂载选项调优

```
关键挂载选项：

compress=zstd:3   → 透明压缩（:N 指定压缩级别，1=最快，15=最强）
compress-force=   → 强制压缩所有文件（包括已判定为不可压缩的）
space_cache=v2    → 使用 Free Space Tree v2（推荐）
noatime           → 禁用 atime
ssd               → 启用 SSD 优化（顺序分配、禁用旋转磁盘优化）
ssd_spread        → 分散写入，避免 SSD 热点
nodatacow         → 禁用数据 CoW（降低随机写碎片，但失去快照对该文件的保护）
nodatasum         → 禁用数据 checksum（配合 nodatacow 使用）
autodefrag        → 自动碎片整理（适合频繁随机小写场景）
discard=async     → 异步 TRIM（推荐替代同步 discard）
thread_pool=N     → 工作线程数
max_inline=N      → inline extent 最大字节数（默认 2048）
```

### 21.3 I/O 路径对比

```
ext4 随机写（4KB，O_SYNC）：
  1. page cache 写入
  2. jbd2: descriptor block → metadata block → commit block（共 3 次 sync I/O）
  延迟：约 2-5ms（NVMe），15-30ms（HDD）

btrfs 随机写（4KB，O_SYNC/fsync）：
  1. page cache 写入
  2. CoW: 分配新块 → 写数据块 → 更新 B-tree 路径（CoW）
  3. 日志树 fast commit（仅写日志树 commit block）
  延迟：约 3-8ms（NVMe），20-40ms（HDD，含 CoW 额外写放大）

ext4 顺序写（大文件，buffered）：
  delalloc 积累 → mballoc 分配大连续区域 → 一次 writeback
  I/O 放大系数：≈ 1.0（几乎无放大）

btrfs 顺序写（大文件，buffered）：
  delalloc 积累 → CoW 分配新块 → 写数据 → 更新 extent tree
  I/O 放大系数：≈ 1.0（无快照时）| ≈ 2.0+（有快照且有覆写时）
```

---

## 22. ext4 fsync 与 btrfs fsync 深度对比

### 22.1 ext4 fsync 实现

```
ext4_sync_file()（fs/ext4/fsync.c）调用链：

  fsync(fd)
    ↓
  ext4_sync_file()
    ├── Fast Commit 路径（ext4_fc_commit_eligible？）：
    │     ext4_fc_commit() → 写 fast commit 块 → 完成
    │     （仅写 1-2 个块，延迟极低）
    └── Full JBD2 路径：
          jbd2_journal_start_commit()
            ↓ 等待当前事务提交
          jbd2_log_wait_commit()
            ↓ 可选：等待 inode 数据写入（ordered 模式）
          sync_blockdev_range()（若需要同步数据块）
```

Fast Commit 路径条件：文件仅有 extent 变化（新增/删除），无目录结构变化，且 Fast Commit 特性已启用。

### 22.2 btrfs fsync 实现

```
btrfs_sync_file()（fs/btrfs/file.c）调用链：

  fsync(fd)
    ↓
  btrfs_sync_file()
    ├── 文件未修改：直接返回
    ├── 日志树快速路径：
    │     btrfs_log_inode_parent() → 将 inode 变更写入日志树
    │       ↓
    │     btrfs_sync_log() → 提交日志树（仅写日志树相关块）
    │       ↓ 完成（无需全量事务提交）
    └── 全事务路径（日志树不适用时）：
          btrfs_commit_transaction()
```

btrfs 日志树对每个子卷独立，多个文件在同一子卷的并发 fsync 可以 **批量提交**（log_batch 机制），进一步提升高并发 fsync 场景的吞吐量。

---

## 23. ext4 在线工具生态

### 23.1 调试与诊断工具

```
工具生态（e2fsprogs 包）：
  tune2fs   - 运行时修改超级块参数（启用/禁用特性）
  dumpe2fs  - 显示超级块和块组描述符详情
  debugfs   - 交互式调试（读取任意 inode/块内容）
  e2fsck    - 文件系统检查与修复（5 个 pass）
  resize2fs - 在线（或 offline）扩缩容
  e2image   - 元数据备份（仅备份元数据，用于故障分析）
  mke2fs    - 格式化（支持 ext2/3/4）
```

`debugfs` 常用命令：
```
debugfs /dev/sdX:
  stat <ino>          - 显示 inode 详情
  dump_extents <ino>  - 打印 extent 树
  htree_dump <dir>    - 打印 HTree 索引结构
  journal             - 进入日志调试模式
  logdump             - 显示日志内容
```

### 23.2 e2fsck 的五个 Pass

e2fsck 按照严格的顺序执行，确保一致性修复不引入新问题：

```
Pass 1：检查 inode、块和大小
  - 验证 inode 表中所有 inode 的合法性
  - 构建 inode 位图（in-memory），用于后续 pass

Pass 2：检查目录结构
  - 验证目录项的格式和 inode 号有效性
  - 检查 . 和 .. 目录项

Pass 3：检查目录连通性
  - 确保所有目录可从根目录达到
  - 将孤立目录移至 lost+found

Pass 4：检查引用计数
  - 对比磁盘 inode 的 i_links_count 与实际链接数
  - 修正不一致的链接计数

Pass 5：检查组摘要信息
  - 对比 block bitmap、inode bitmap 与实际使用情况
  - 修正块组描述符中的统计字段
```

---

## 24. btrfs 在线工具生态

### 24.1 btrfs-progs 工具集

```
btrfs subvolume create <path>    创建新子卷
btrfs subvolume snapshot <src> <dst>  创建快照（默认读写）
btrfs subvolume snapshot -r <src> <dst>  创建只读快照
btrfs subvolume list <mnt>       列出所有子卷/快照
btrfs subvolume delete <path>    删除子卷（异步，后台清理）
btrfs subvolume get-default <mnt> 查看默认挂载子卷

btrfs send -p <parent> <snap> | btrfs receive <dst>  增量备份

btrfs scrub start <mnt>          启动 scrub（后台进行）
btrfs scrub status <mnt>         查看 scrub 进度
btrfs scrub cancel <mnt>         取消 scrub

btrfs balance start <mnt>        平衡数据分布
btrfs balance start -dconvert=raid1 <mnt>  转换 RAID 级别

btrfs device add <dev> <mnt>     添加设备到存储池
btrfs device remove <dev> <mnt>  移除设备
btrfs filesystem resize max <mnt> 扩容到最大

btrfs check <dev>                离线一致性检查
btrfs check --repair <dev>       尝试修复（高风险，需备份）
btrfs restore <dev> <dst>        从损坏文件系统恢复数据
btrfs rescue super-recover <dev> 从超级块备份恢复
```

### 24.2 btrfs 超级块布局

btrfs 有三个固定位置的超级块副本（`fs/btrfs/disk-io.h:26`）：

```c
// fs/btrfs/disk-io.h:26
#define BTRFS_SUPER_MIRROR_MAX    3
#define BTRFS_SUPER_MIRROR_SHIFT  12
// fs/btrfs/disk-io.h:37
static inline u64 btrfs_sb_offset(int mirror)
{
    u64 start = SZ_16K;        // 16KB（mirror 0）
    if (mirror)
        return start << (BTRFS_SUPER_MIRROR_SHIFT * mirror);
    return BTRFS_SUPER_INFO_OFFSET;  // 64KB（主超级块）
}
```

超级块位置：
- Mirror 0：偏移 64KB（`BTRFS_SUPER_INFO_OFFSET = 0x10000`）
- Mirror 1：偏移 64MB
- Mirror 2：偏移 256GB

每次事务提交后，btrfs 原子更新超级块（generation 递增），崩溃时可识别哪个副本最新。

---

## 附录：关键源文件索引

| 文件路径                                        | 内容说明                         |
|-------------------------------------------------|----------------------------------|
| `fs/ext4/ext4.h`                               | ext4 核心数据结构定义            |
| `fs/ext4/ext4_extents.h`                       | extent 树结构体                  |
| `fs/ext4/inode.c`                              | inode 操作实现                   |
| `fs/ext4/extents.c`                            | extent 树操作                    |
| `fs/ext4/mballoc.c`                            | 多块分配器实现                   |
| `fs/ext4/fast_commit.c`                        | Fast Commit 实现                 |
| `fs/ext4/namei.c`                              | HTree 目录索引                   |
| `include/linux/jbd2.h`                         | jbd2 日志核心数据结构            |
| `fs/jbd2/journal.c`                            | jbd2 日志主要逻辑                |
| `fs/jbd2/transaction.c`                        | 事务提交实现                     |
| `include/uapi/linux/btrfs_tree.h`             | btrfs 磁盘数据结构定义           |
| `fs/btrfs/ctree.h`                             | btrfs 内存数据结构（btrfs_root） |
| `fs/btrfs/transaction.h`                       | btrfs 事务结构体                 |
| `fs/btrfs/transaction.c`                       | btrfs 事务提交实现               |
| `fs/btrfs/compression.h`                       | 压缩 I/O 结构体                  |
| `fs/btrfs/compression.c`                       | 压缩算法调度                     |
| `fs/btrfs/scrub.c`                             | scrub 实现                       |
| `fs/btrfs/extent-tree.c`                       | extent 分配与 backref 管理       |

---

*由 Claude Code 分析生成*

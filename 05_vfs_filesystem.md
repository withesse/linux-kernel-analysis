# Linux 虚拟文件系统（VFS）深度解析

> 基于 Linux Kernel 源码深度分析
> 核心文件：`include/linux/fs.h` | `include/linux/dcache.h` | `fs/namei.c` | `fs/mount.h` | `include/linux/fdtable.h` | `mm/filemap.c`

---

## 目录

1. [VFS 概述与设计哲学](#1-vfs-概述与设计哲学)
2. [VFS 四大核心对象](#2-vfs-四大核心对象)
   - 2.1 super_block — 文件系统实例
   - 2.2 inode — 文件元数据
   - 2.3 dentry — 目录项缓存
   - 2.4 file — 进程文件视图
   - 2.5 四者关系全景图
3. [路径查找（namei）深度解析](#3-路径查找namei深度解析)
4. [页缓存（Page Cache）机制](#4-页缓存page-cache机制)
5. [挂载子系统](#5-挂载子系统)
6. [文件描述符管理](#6-文件描述符管理)
7. [文件系统注册与挂载流程](#7-文件系统注册与挂载流程)
8. [特殊文件系统](#8-特殊文件系统)
9. [锁机制与并发控制](#9-锁机制与并发控制)
10. [性能优化与设计权衡](#10-性能优化与设计权衡)

---

## 1. VFS 概述与设计哲学

### 1.1 为什么需要 VFS

Linux 从诞生之初就需要支持多种文件系统。Linus Torvalds 在设计内核时面临一个根本问题：`read()`、`write()`、`open()` 这些系统调用如何做到对 ext2、NFS、proc 文件系统透明？

答案是引入**虚拟文件系统层**（VFS，Virtual File System Switch）。VFS 的本质是**接口与实现的分离**：

```
┌─────────────────────────────────────────────────────────────┐
│                      用户空间程序                            │
│   open("/etc/passwd")   read(fd, buf, n)   write(fd, ...)   │
└──────────────────────────────┬──────────────────────────────┘
                               │  系统调用
┌──────────────────────────────▼──────────────────────────────┐
│                    系统调用层 (syscall layer)                 │
│              sys_open / sys_read / sys_write                 │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                   VFS 抽象层（核心所在）                      │
│                                                              │
│   super_block ──► inode ──► dentry ──► file                 │
│                                                              │
│   inode_operations    file_operations    super_operations    │
└───────┬─────────────────────┬─────────────────────┬─────────┘
        │                     │                     │
┌───────▼──────┐  ┌───────────▼──────┐  ┌──────────▼───────┐
│    ext4      │  │      tmpfs       │  │      procfs       │
│  (磁盘FS)    │  │   (内存FS)       │  │   (伪文件系统)    │
└──────────────┘  └──────────────────┘  └──────────────────┘
        │
┌───────▼──────┐
│  块设备层    │
│  /dev/sda1   │
└──────────────┘
```

### 1.2 设计原则：面向接口而非实现

VFS 采用了 C 语言版本的**策略模式（Strategy Pattern）**：

- 每个文件系统注册一组操作函数指针（`inode_operations`、`file_operations`、`super_operations`）
- VFS 只通过这些函数指针调用具体实现，不关心底层细节
- 这使得 ext4、btrfs、NFS、procfs 可以共存于同一内核

**设计权衡**：函数指针间接调用有一定性能开销，但换来了极强的扩展性。在现代 CPU 上，分支预测器通常能预测间接跳转，实际开销很小。

### 1.3 支持的文件系统类型

| 类别 | 代表文件系统 | 特征 |
|------|------------|------|
| 磁盘文件系统 | ext4, xfs, btrfs, f2fs | 持久化，有块设备后端 |
| 网络文件系统 | nfs, cifs/smb, ceph | 远程存储，协议实现 |
| 内存文件系统 | tmpfs, ramfs | 数据存在内存，重启丢失 |
| 伪文件系统 | proc, sysfs, devtmpfs | 不存储数据，暴露内核状态 |
| 叠加文件系统 | overlayfs | 联合挂载，Docker 核心 |
| 加密文件系统 | ecryptfs, fscrypt | 透明加密层 |

---

## 2. VFS 四大核心对象

VFS 围绕四个核心数据结构构建，理解它们的关系是理解整个 VFS 的关键：

```
文件系统维度                         进程维度
─────────────                       ──────────

super_block                          task_struct
  (FS 实例)                            │
     │                                 │ files
     │ s_root                    files_struct
     ▼                                 │
   inode ◄────── dentry ◄──── file ◄──┘ fd[]
  (文件元数据)  (路径缓存)   (进程文件视图)
     │
     │ i_mapping
     ▼
address_space
  (页缓存)
```

### 2.1 super_block — 文件系统实例

#### 结构体定义

`super_block` 定义于 `include/linux/fs/super_types.h:132`，代表一个**已挂载的文件系统实例**：

```c
// include/linux/fs/super_types.h:132
struct super_block {
    struct list_head    s_list;         // 全局超级块链表，保持在最前
    dev_t               s_dev;          // 设备号，作为查找索引（非 kdev_t）
    unsigned char       s_blocksize_bits;
    unsigned long       s_blocksize;
    loff_t              s_maxbytes;     // 最大文件大小
    struct file_system_type *s_type;    // 文件系统类型
    const struct super_operations *s_op; // 操作函数表
    const struct dquot_operations *dq_op;
    const struct quotactl_ops *s_qcop;
    const struct export_operations *s_export_op;
    unsigned long       s_flags;        // 挂载标志（MS_RDONLY 等）
    unsigned long       s_iflags;       // 内部 SB_I_* 标志
    unsigned long       s_magic;        // 魔数，用于识别文件系统类型
    struct dentry       *s_root;        // 根目录 dentry
    struct rw_semaphore s_umount;       // 卸载时的读写信号量
    int                 s_count;
    atomic_t            s_active;
    // ...（加密、fsnotify、配额等扩展字段）
    void                *s_fs_info;     // 文件系统私有信息（如 ext4_sb_info）
    u32                 s_time_gran;    // 时间戳精度（ns）
    char                s_id[32];       // 可读设备名
    uuid_t              s_uuid;         // 文件系统 UUID
    struct sb_writers   s_writers;      // 写者控制（支持冻结）
    struct mutex        s_vfs_rename_mutex; // 跨目录 rename 全局锁
} __randomize_layout;
```

#### super_operations 操作表

`super_operations` 定义于 `include/linux/fs/super_types.h:83`，是文件系统实现的核心接口：

```c
// include/linux/fs/super_types.h:83
struct super_operations {
    struct inode *(*alloc_inode)(struct super_block *sb);   // 分配 inode
    void (*destroy_inode)(struct inode *inode);              // 销毁 inode
    void (*free_inode)(struct inode *inode);                 // RCU 释放
    void (*dirty_inode)(struct inode *inode, int flags);     // 标记脏
    int (*write_inode)(struct inode *inode,
                       struct writeback_control *wbc);       // 写回元数据
    int (*drop_inode)(struct inode *inode);                  // 引用归零时
    void (*evict_inode)(struct inode *inode);                // 驱逐 inode
    void (*put_super)(struct super_block *sb);               // 释放超级块
    int (*sync_fs)(struct super_block *sb, int wait);        // 同步整个 FS
    int (*statfs)(struct dentry *dentry, struct kstatfs *kstatfs); // df 命令
    void (*umount_begin)(struct super_block *sb);            // 开始卸载
    // ...
};
```

#### 为什么这样设计

**s_magic 字段**：每个文件系统有唯一魔数（ext4 为 `0xEF53`，tmpfs 为 `0x01021994`）。内核在挂载时通过 `fill_super()` 回调验证魔数，防止错误地将非 ext4 分区当作 ext4 挂载。

**s_writers / sb_writers**：文件系统冻结（`freeze_fs`）功能让 LVM 快照成为可能。`percpu_rw_semaphore` 的使用使得正常写操作几乎无竞争开销，只有冻结时才产生全局同步。

**`__randomize_layout`**：内核安全特性，编译时随机化结构体内部字段偏移，防止基于已知偏移的攻击（需配合 `CONFIG_RANDSTRUCT`）。

#### super_block 生命周期

```
文件系统注册
     │
     ▼ mount() 系统调用
alloc_super()           ← slab 分配器
     │
     ▼
init_fs_context()       ← 文件系统初始化上下文
     │
     ▼
fill_super()            ← 文件系统实现填充字段（读磁盘）
  ├─ 设置 s_magic
  ├─ 设置 s_blocksize
  ├─ 分配根 inode
  └─ 创建根 dentry (s_root)
     │
     ▼
超级块挂入全局链表 (super_blocks)
     │
     ▼（卸载时）
put_super()             ← 写回脏数据
     │
     ▼
destroy_super()         ← 释放内存
```

---

### 2.2 inode — 文件元数据

#### 结构体定义

`inode` 定义于 `include/linux/fs.h:766`，是 VFS 中最核心的数据结构之一，代表**一个文件的元数据**（不包含文件名）：

```c
// include/linux/fs.h:766
struct inode {
    // ── RCU 路径查找热路径字段（放在结构体最前面）──
    umode_t             i_mode;     // 文件类型和权限位
    unsigned short      i_opflags;  // IOP_FASTPERM, IOP_LOOKUP 等优化标志
    unsigned int        i_flags;    // 文件系统标志（S_IMMUTABLE 等）
    kuid_t              i_uid;      // 所有者 UID
    kgid_t              i_gid;      // 所有者 GID

    const struct inode_operations *i_op; // inode 操作函数表
    struct super_block  *i_sb;           // 所属超级块
    struct address_space *i_mapping;     // 页缓存（指向 i_data 或覆盖）

    // ── 统计数据（stat 系统调用使用）──
    unsigned long       i_ino;      // inode 编号
    union {
        const unsigned int i_nlink; // 硬链接数
        unsigned int __i_nlink;
    };
    dev_t               i_rdev;     // 设备号（字符/块设备 inode 使用）
    loff_t              i_size;     // 文件大小（字节）
    time64_t            i_atime_sec;  // 最后访问时间
    time64_t            i_mtime_sec;  // 最后修改时间
    time64_t            i_ctime_sec;  // 最后状态变化时间
    u32                 i_atime_nsec;
    u32                 i_mtime_nsec;
    u32                 i_ctime_nsec;
    u32                 i_generation;   // 版本号（NFS 使用）
    spinlock_t          i_lock;
    unsigned short      i_bytes;    // 尾部块使用的字节数
    u8                  i_blkbits;  // 块大小（以位计）
    blkcnt_t            i_blocks;   // 文件占用的 512B 块数

    // ── 生命周期状态 ──
    struct inode_state_flags i_state;
    struct rw_semaphore  i_rwsem;   // 保护 inode 的读写信号量

    // ── 回写相关 ──
    unsigned long       dirtied_when;    // 首次变脏时间（jiffies）
    struct hlist_node   i_hash;          // 全局 inode 哈希表节点
    struct list_head    i_io_list;       // 回写队列
    struct list_head    i_lru;           // LRU 链表
    struct list_head    i_sb_list;       // 超级块 inode 链表

    // ── 与 dentry 的联系 ──
    union {
        struct hlist_head i_dentry;  // 所有指向此 inode 的 dentry 列表
        struct rcu_head   i_rcu;     // RCU 释放回调
    };

    // ── 引用计数 ──
    atomic_t            i_count;        // inode 引用数
    atomic_t            i_dio_count;    // 直接 IO 引用数
    atomic_t            i_writecount;   // 写者数（防止同时 mmap+write）

    // ── 文件操作 ──
    union {
        const struct file_operations *i_fop; // 默认文件操作表
        void (*free_inode)(struct inode *);
    };
    struct address_space i_data;    // 内嵌的地址空间（大多数文件使用这个）

    // ── 特殊文件类型 ──
    union {
        struct pipe_inode_info *i_pipe;  // 管道
        struct cdev            *i_cdev;  // 字符设备
        char                   *i_link;  // 符号链接目标（短链）
        unsigned                i_dir_seq;
    };

    void *i_private; // 文件系统私有数据
} __randomize_layout;
```

#### inode_operations 操作表

`inode_operations` 定义于 `include/linux/fs.h:2001`，是**文件元数据操作**的接口：

```c
// include/linux/fs.h:2001
struct inode_operations {
    // 目录项查找：在目录 inode 中查找 dentry 对应的 inode
    struct dentry * (*lookup)(struct inode *, struct dentry *, unsigned int);

    // 符号链接跟踪：返回链接目标字符串
    const char * (*get_link)(struct dentry *, struct inode *,
                             struct delayed_call *);

    // 权限检查（MAY_READ/MAY_WRITE/MAY_EXEC）
    int (*permission)(struct mnt_idmap *, struct inode *, int);

    // 创建普通文件（open() + O_CREAT）
    int (*create)(struct mnt_idmap *, struct inode *, struct dentry *,
                  umode_t, bool);

    // 创建硬链接
    int (*link)(struct dentry *, struct inode *, struct dentry *);

    // 删除文件（减少 nlink）
    int (*unlink)(struct inode *, struct dentry *);

    // 创建符号链接
    int (*symlink)(struct mnt_idmap *, struct inode *, struct dentry *,
                   const char *);

    // 创建目录
    struct dentry *(*mkdir)(struct mnt_idmap *, struct inode *,
                            struct dentry *, umode_t);

    // 删除目录
    int (*rmdir)(struct inode *, struct dentry *);

    // 创建设备文件、FIFO 等
    int (*mknod)(struct mnt_idmap *, struct inode *, struct dentry *,
                 umode_t, dev_t);

    // 重命名/移动
    int (*rename)(struct mnt_idmap *, struct inode *, struct dentry *,
                  struct inode *, struct dentry *, unsigned int);

    // 设置属性（chmod/chown/truncate）
    int (*setattr)(struct mnt_idmap *, struct dentry *, struct iattr *);

    // 获取属性（stat 系统调用）
    int (*getattr)(struct mnt_idmap *, const struct path *,
                   struct kstat *, u32, unsigned int);

    // 列出扩展属性
    ssize_t (*listxattr)(struct dentry *, char *, size_t);

    // 原子打开（避免竞争：lookup + open 原子化）
    int (*atomic_open)(struct inode *, struct dentry *,
                       struct file *, unsigned open_flag, umode_t);
} ____cacheline_aligned; // 对齐到 cache line，减少 false sharing
```

#### inode 状态位

`include/linux/fs.h:728` 定义了 `inode_state_flags_enum`，这些状态位由 `i_lock` 保护：

| 状态位 | 值 | 含义 |
|--------|----|----|
| `I_NEW` | `1 << 0` | 刚创建，正在初始化（其他进程等待） |
| `I_SYNC` | `1 << 1` | 正在回写，位地址用于等待 |
| `I_DIRTY_SYNC` | `1 << 4` | 有脏数据，但 fdatasync 不需要写 |
| `I_DIRTY_DATASYNC` | `1 << 5` | 有数据相关的脏状态 |
| `I_DIRTY_PAGES` | `1 << 6` | 有脏页（i_data 里有 dirty folio）|
| `I_WILL_FREE` | `1 << 7` | 即将释放，引用计数为 0 |
| `I_FREEING` | `1 << 8` | 正在释放 |
| `I_CLEAR` | `1 << 9` | 已清理完毕，可以销毁 |
| `I_DIRTY_TIME` | `1 << 12` | 懒更新时间戳（lazytime 挂载选项）|

**为什么 `I_SYNC` 和 `I_NEW` 用位地址作为等待队列**：这是内核中一种节省内存的技巧——不需要在 inode 中嵌入 `wait_queue_head_t`（浪费 24 字节），而是用 `wait_var_event(inode_state_wait_address(inode, bit), ...)` 在位地址上等待。

#### inode 与硬链接的关系

```
目录项（文件名）          inode（文件数据）
────────────              ──────────────
  "foo"  ─────────────►  inode #42
                          i_nlink = 2
  "bar"  ─────────────►  inode #42  ← 同一个 inode
                          i_data → [page0, page1, ...]

rm "foo":  i_nlink → 1，数据不删除
rm "bar":  i_nlink → 0，evict_inode() 被调用，数据删除
```

---

### 2.3 dentry — 目录项缓存

#### 结构体定义

`dentry` 定义于 `include/linux/dcache.h:92`，是**路径查找结果的缓存**：

```c
// include/linux/dcache.h:92
struct dentry {
    // ── RCU 路径查找热路径字段（cacheline 0）──
    unsigned int    d_flags;        // DCACHE_* 标志位
    seqcount_spinlock_t d_seq;      // 顺序锁（RCU 下无锁读取）
    struct hlist_bl_node d_hash;    // 全局 dentry 哈希表节点
    struct dentry  *d_parent;       // 父目录 dentry
    union {
        struct qstr __d_name;       // 文件名（哈希 + 长度 + 指针）
        const struct qstr d_name;
    };
    struct inode   *d_inode;        // 对应的 inode（负向 dentry 为 NULL）
    union shortname_store d_shortname; // 内嵌短文件名存储（192 字节）
    // ── cacheline 1 ──
    const struct dentry_operations *d_op;   // dentry 操作函数表
    struct super_block *d_sb;       // 所在文件系统超级块
    unsigned long   d_time;         // 用于 d_revalidate（NFS 缓存超时）
    void           *d_fsdata;       // 文件系统私有数据
    // ── cacheline 2 ──
    struct lockref  d_lockref;      // 自旋锁 + 引用计数（合并为一个字）
    union {
        struct list_head d_lru;     // LRU 链表（未使用时）
        wait_queue_head_t *d_wait;  // 并行查找等待队列
    };
    struct hlist_node   d_sib;      // 兄弟目录项节点
    struct hlist_head   d_children; // 子目录项链表头
    union {
        struct hlist_node d_alias;  // inode 的别名链表（硬链接）
        struct hlist_bl_node d_in_lookup_hash;
        struct rcu_head   d_rcu;    // RCU 释放
    } d_u;
};
```

#### qstr：高效的字符串结构

```c
// include/linux/dcache.h:49
struct qstr {
    union {
        struct {
            HASH_LEN_DECLARE; // u32 hash; u32 len（小端）
        };
        u64 hash_len; // 合并访问，一次原子读取
    };
    const unsigned char *name; // 文件名字符串指针
};
```

`hash_len` 的设计很精妙：在小端系统上，hash 在低 32 位，len 在高 32 位，可以用一次 64 位读取同时获取哈希值和长度，减少缓存访问次数。

#### dentry_operations 操作表

```c
// include/linux/dcache.h:151
struct dentry_operations {
    // 重新验证（网络文件系统检查缓存是否过期）
    int (*d_revalidate)(struct inode *, const struct qstr *,
                        struct dentry *, unsigned int);
    // 弱验证（不要求 inode 锁）
    int (*d_weak_revalidate)(struct dentry *, unsigned int);
    // 自定义哈希（大小写不敏感文件系统）
    int (*d_hash)(const struct dentry *, struct qstr *);
    // 自定义比较（大小写不敏感，如 vfat）
    int (*d_compare)(const struct dentry *,
                     unsigned int, const char *, const struct qstr *);
    // 是否应该删除（引用归零时调用）
    int (*d_delete)(const struct dentry *);
    // dentry 释放时的回调
    void (*d_release)(struct dentry *);
    // inode 被替换时（d_iput）
    void (*d_iput)(struct dentry *, struct inode *);
    // 动态生成路径名（管道、socket：/proc/1234/fd/5 → pipe:[...]）
    char *(*d_dname)(struct dentry *, char *, int);
    // 自动挂载触发器
    struct vfsmount *(*d_automount)(struct path *);
} ____cacheline_aligned;
```

#### 负向 dentry（Negative Dentry）

当查找一个**不存在的文件**时，VFS 会创建一个 `d_inode == NULL` 的 dentry，称为**负向 dentry**。

```
ls /tmp/nonexistent    ← 第一次：lookup() → ENOENT，创建负向 dentry
ls /tmp/nonexistent    ← 第二次：直接从 dcache 得到"不存在"，无需磁盘 IO
```

负向 dentry 的作用：
- 避免重复的磁盘查找（对频繁访问不存在的文件有显著优化）
- 代价：占用内存，需要设置内存上限

负向 dentry 的标识：`d_flags` 中 `DCACHE_MISS_TYPE = (0 << 19)`（`include/linux/dcache.h:215`）

#### dentry 的生命周期与 LRU

```
dentry 创建
    │
    ▼ d_lockref.count > 0（被引用）
  活跃态
    │ 引用计数归零
    ▼
  未使用态（挂入 LRU 链表，d_lru）
    │
    ├── 内存压力（shrinker 回调）
    │       │
    │       ▼
    │    dentry_kill()
    │
    └── 文件系统卸载
            │
            ▼
         shrink_dcache_sb()
```

**`lockref` 的设计**：`d_lockref` 将 spinlock 和引用计数打包到 8 字节：

```c
struct lockref {
    union {
        aligned_u64 lock_count;
        struct {
            spinlock_t lock;    // 4 bytes
            int count;          // 4 bytes
        };
    };
};
```

在支持 cmpxchg 的平台上，引用计数的增减可以完全无锁——直接用 `cmpxchg` 操作 `lock_count` 字段，只有 spinlock 被持有时才会降级到有锁路径。

#### dentry 的父子关系树

```
/                       d_parent → 自身 (IS_ROOT)
├── etc/
│   ├── passwd          d_parent → etc 的 dentry
│   └── hosts           d_parent → etc 的 dentry
└── home/
    └── user/           d_parent → home 的 dentry
        └── .bashrc
```

每个 dentry 通过 `d_sib`（兄弟节点）挂在父 dentry 的 `d_children` 链表上，构成目录树的镜像。

---

### 2.4 file — 进程文件视图

#### 结构体定义

`file` 定义于 `include/linux/fs.h:1259`，是**进程打开文件的视角**，每次 `open()` 都产生一个新的 `file` 对象：

```c
// include/linux/fs.h:1259
struct file {
    // ── cacheline 0（64 字节）──
    spinlock_t          f_lock;     // 保护 f_ep, f_flags
    fmode_t             f_mode;     // FMODE_READ, FMODE_WRITE 等访问模式
    const struct file_operations *f_op;   // 文件操作函数表
    struct address_space *f_mapping;      // 页缓存映射
    void               *private_data;     // 文件系统/驱动私有数据
    struct inode       *f_inode;          // 对应的 inode（缓存）
    unsigned int        f_flags;          // O_RDONLY, O_NONBLOCK 等打开标志
    unsigned int        f_iocb_flags;     // IOCB 相关标志
    const struct cred  *f_cred;           // 打开时的凭证（安全检查用）
    struct fown_struct *f_owner;          // 文件所有者（SIGIO 信号）

    // ── cacheline 1（128 字节）──
    union {
        const struct path f_path;   // { vfsmount*, dentry* } 路径
        struct path __f_path;       // 仅 VFS 核心内部可写
    };
    union {
        struct mutex f_pos_lock;    // 保护 f_pos（普通文件和目录）
        u64 f_pipe;                 // 管道特有字段
    };
    loff_t              f_pos;      // 当前文件偏移量（读写位置）
    errseq_t            f_wb_err;   // 写回错误序列号
    errseq_t            f_sb_err;   // 超级块级写回错误
    struct hlist_head  *f_ep;       // epoll 钩子链表

    // ── cacheline 2（192 字节）──
    union {
        struct callback_head f_task_work;  // 任务工作项
        struct llist_node    f_llist;
        struct file_ra_state f_ra;         // 预读状态
        freeptr_t            f_freeptr;    // SLAB_TYPESAFE_BY_RCU 用
    };
    file_ref_t          f_ref;      // 引用计数（不是简单的 atomic_t）
} __randomize_layout;
```

#### FMODE 访问模式标志

```c
// include/linux/fs.h:110
#define FMODE_READ          (1 << 0)  // 可读
#define FMODE_WRITE         (1 << 1)  // 可写
#define FMODE_LSEEK         (1 << 2)  // 可 seek
#define FMODE_PREAD         (1 << 3)  // 支持 pread
#define FMODE_PWRITE        (1 << 4)  // 支持 pwrite
#define FMODE_EXEC          (1 << 5)  // 执行打开（execve）
#define FMODE_ATOMIC_POS    (1 << 15) // f_pos 需要原子访问
#define FMODE_CAN_READ      (1 << 17) // 有 read 实现
#define FMODE_CAN_WRITE     (1 << 18) // 有 write 实现
#define FMODE_OPENED        (1 << 19) // 已成功打开
#define FMODE_CREATED       (1 << 20) // 通过 open(O_CREAT) 新建
#define FMODE_NOWAIT        (1 << 27) // 支持 -EAGAIN（O_NONBLOCK）
#define FMODE_NOACCOUNT     (1 << 29) // 不计入 nr_files 统计
```

#### file_operations 操作表

`file_operations` 定义于 `include/linux/fs.h:1926`，是**进程与文件交互**的接口：

```c
// include/linux/fs.h:1926
struct file_operations {
    struct module *owner;
    fop_flags_t   fop_flags;        // FOP_BUFFER_RASYNC 等能力标志

    loff_t  (*llseek)(struct file *, loff_t, int);  // lseek

    // 旧式同步读写（不推荐，保留兼容）
    ssize_t (*read)(struct file *, char __user *, size_t, loff_t *);
    ssize_t (*write)(struct file *, const char __user *, size_t, loff_t *);

    // 现代异步向量 IO（主流实现）
    ssize_t (*read_iter)(struct kiocb *, struct iov_iter *);
    ssize_t (*write_iter)(struct kiocb *, struct iov_iter *);

    // io_uring 轮询
    int (*iopoll)(struct kiocb *, struct io_comp_batch *, unsigned int);

    // 目录遍历（readdir）
    int (*iterate_shared)(struct file *, struct dir_context *);

    // poll/select/epoll
    __poll_t (*poll)(struct file *, struct poll_table_struct *);

    // ioctl（不持锁；取代旧的 ioctl）
    long (*unlocked_ioctl)(struct file *, unsigned int, unsigned long);
    // 32位进程在64位内核上的 ioctl 兼容
    long (*compat_ioctl)(struct file *, unsigned int, unsigned long);

    // 内存映射
    int (*mmap)(struct file *, struct vm_area_struct *);

    // 打开/关闭回调
    int (*open)(struct inode *, struct file *);
    int (*flush)(struct file *, fl_owner_t id);     // close() 时（可能有多个引用）
    int (*release)(struct inode *, struct file *);  // 最后一次 close()

    // 同步
    int (*fsync)(struct file *, loff_t, loff_t, int datasync);
    int (*fasync)(int, struct file *, int);  // 异步通知（信号驱动 IO）

    // 零拷贝
    ssize_t (*splice_write)(struct pipe_inode_info *, struct file *,
                            loff_t *, size_t, unsigned int);
    ssize_t (*splice_read)(struct file *, loff_t *,
                           struct pipe_inode_info *, size_t, unsigned int);

    // 文件空间预留/打洞
    long (*fallocate)(struct file *, int mode, loff_t offset, loff_t len);

    // 高效文件复制（sendfile 的后继）
    ssize_t (*copy_file_range)(struct file *, loff_t, struct file *,
                               loff_t, size_t, unsigned int);

    // io_uring 命令扩展
    int (*uring_cmd)(struct io_uring_cmd *, unsigned int);
} __randomize_layout;
```

#### f_pos 与 FMODE_ATOMIC_POS

`f_pos` 是进程内文件偏移量，当设置了 `FMODE_ATOMIC_POS` 时，`f_pos_lock`（互斥锁）保护 `f_pos` 的读写，防止多线程同时 `read()`/`write()` 时的竞争。

**设计权衡**：POSIX 要求多线程共享文件描述符时，读写操作不能互相交织。Linux 用 `f_pos_lock` 来保证这一语义，但 `pread()`/`pwrite()` 不需要更新 `f_pos`，因此可以绕过该锁，实现更高并发。

#### kiocb — 异步 IO 控制块

```c
// include/linux/fs.h:381
struct kiocb {
    struct file *ki_filp;               // 目标文件
    loff_t       ki_pos;                // IO 位置
    void (*ki_complete)(struct kiocb *, long ret);  // 完成回调（异步时非 NULL）
    void        *private;
    int          ki_flags;              // IOCB_DIRECT, IOCB_NOWAIT 等
    u16          ki_ioprio;
    u8           ki_write_stream;
    struct wait_page_queue *ki_waitq;   // IOCB_WAITQ: 等待页面就绪
};
```

`kiocb` 是同步/异步 IO 的统一抽象：当 `ki_complete == NULL` 时为同步 IO；否则为异步（AIO/io_uring）。

---

### 2.5 四者关系全景图

```
task_struct                               文件系统
──────────                               ──────────
   │
   │ files  ┌─────────────────────────────────────────────────┐
   └────────►  files_struct                                    │
              │ fd_array[0] ──► struct file ──────────────────►│ dentry
              │ fd_array[1] ──► struct file    f_path.dentry   │   │ d_inode
              │ fd_array[2] ──► NULL            f_path.mnt     │   │
              │ ...                             f_mapping ─────┤   ▼
              │ fdt ──► fdtable (动态扩展)       f_op           │  inode
              └─────────────────────────────────────────────────►   │ i_op
                                                                 │   │ i_sb
                                                                 │   │ i_mapping ──► address_space
                                                                 │   │                   │ i_pages (XArray)
                                                                 │   │                   │   ├── folio 0
                                                                 │   │                   │   ├── folio 1
                                                                 │   │                   └── ...
                                                                 │   │
                                                                 │   └──► super_block
                                                                 │            │ s_op
                                                                 │            │ s_root ──► 根 dentry
                                                                 │            │ s_type ──► file_system_type
                                                                 │            │ s_bdev ──► 块设备
                                                                 │
                                                              vfsmount
                                                                 │ mnt_root ──► 挂载点根 dentry
                                                                 │ mnt_sb ────► super_block
                                                                 │ mnt_flags
```

**关键映射关系**：

| 关系 | 描述 |
|------|------|
| `file → dentry` | `f_path.dentry`，一个 file 对应一个 dentry |
| `file → inode` | `f_inode`（缓存），等于 `f_path.dentry->d_inode` |
| `dentry → inode` | `d_inode`，多个 dentry 可指向同一 inode（硬链接）|
| `inode → address_space` | `i_mapping`（通常指向 `i_data`）|
| `dentry → super_block` | `d_sb`，所有 dentry 属于某个超级块 |
| `file → vfsmount` | `f_path.mnt`，记录文件所在的挂载点 |

---

## 3. 路径查找（namei）深度解析

路径查找是 VFS 中最复杂也最关键的操作，每次 `open()`、`stat()`、`unlink()` 都涉及路径解析。

### 3.1 整体架构

```
open("/home/user/file.txt", O_RDONLY)
         │
         ▼
sys_openat()
         │
         ▼
do_file_open()          [fs/namei.c:4849]
  │ set_nameidata()     ← 初始化 nameidata 结构
  │
  ▼
path_openat()           [fs/namei.c:4810]
  │ alloc_empty_file()  ← 分配 file 对象
  │ path_init()         ← 确定起点（/ 或 cwd）
  │
  ├──► link_path_walk() ← 逐组件解析路径
  │         │
  │         ├── may_lookup()     ← 检查目录执行权限
  │         ├── hash_name()      ← 计算组件名的哈希
  │         ├── walk_component() ← 查找单个组件
  │         │       │
  │         │       ├── lookup_fast()  ← RCU 无锁 dcache 查找
  │         │       ├── lookup_slow()  ← 有锁 + 磁盘 lookup
  │         │       └── step_into()    ← 进入下一层（处理符号链接）
  │         │
  │         └── （循环直到路径末尾）
  │
  ├──► open_last_lookups()  ← 处理最后一个组件（创建/打开）
  │
  └──► do_open()            ← 最终打开文件
            │
            └── dentry_open() → vfs_open() → file->f_op->open()
```

### 3.2 nameidata — 查找状态机

路径查找的中间状态保存在 `nameidata` 中：

```c
// fs/namei.c（内部结构）
struct nameidata {
    struct path    path;        // 当前位置 {vfsmount*, dentry*}
    struct qstr    last;        // 当前组件名
    struct path    root;        // 根目录（/ 或 chroot 根）
    struct inode   *inode;      // 当前目录 inode（缓存）
    unsigned int   flags;       // LOOKUP_RCU, LOOKUP_FOLLOW 等
    unsigned       seq;         // seqlock 序列号（RCU 模式）
    unsigned       next_seq;
    unsigned       m_seq;       // mount_lock 序列号
    unsigned       r_seq;       // rename_lock 序列号
    int            last_type;   // LAST_NORM / LAST_DOT / LAST_DOTDOT
    unsigned       depth;       // 符号链接嵌套深度
    int            total_link_count;  // 全局符号链接计数（防止循环）
    struct saved {
        struct path link;
        struct delayed_call done;
        const char *name;
        unsigned    seq;
    } *stack, internal[EMBEDDED_LEVELS];  // 符号链接栈
    struct filename *name;      // 原始路径名
    struct nameidata *saved;
    unsigned    root_seq;
    int         dfd;            // 起始文件描述符（*at 系统调用）
    vfsuid_t    dir_vfsuid;
    umode_t     dir_mode;
};
```

### 3.3 RCU 模式 vs 引用计数模式

路径查找有两种模式，这是内核中 RCU 应用的典范：

```
                RCU 模式（乐观）
              ┌─────────────────┐
              │ rcu_read_lock() │
              │                 │
              │  dcache 查找    │  ← 无锁，超快
              │  seqlock 验证   │  ← 检测并发修改
              │                 │
              │ 成功？          │
              └──────┬──────────┘
                     │
          ┌──────────┴──────────┐
         是                    否（-ECHILD）
          │                     │
          ▼                     ▼
     完成查找              引用计数模式（悲观）
                         ┌─────────────────┐
                         │ rcu_read_unlock()│
                         │ 锁住 dentry      │
                         │ 递增引用计数     │
                         │ 重新验证         │
                         └─────────────────┘
```

**RCU 模式的实现细节**（`fs/namei.c:1050`）：

```c
if (nd->flags & LOOKUP_RCU) {
    // 在 RCU 保护下，直接读取 dentry 字段
    // 用 d_seq（seqcount）验证读取一致性
    // 如果检测到并发修改，返回 -ECHILD 触发重试
}
```

**为什么这样设计**：路径查找是内核最高频的操作之一。传统引用计数要求：
1. 对每个路径组件递增 dentry 引用计数
2. 路径查找结束后递减

在多核环境下，这些原子操作会导致严重的 cache line 竞争。RCU 模式几乎完全消除了这种开销，代价是需要在最后验证结果的一致性。

### 3.4 link_path_walk — 核心路径遍历

`link_path_walk()` 定义于 `fs/namei.c:2569`，是路径逐组件解析的核心：

```c
// fs/namei.c:2569
static int link_path_walk(const char *name, struct nameidata *nd)
{
    int depth = 0; // 符号链接嵌套深度
    int err;

    nd->last_type = LAST_ROOT;
    nd->flags |= LOOKUP_PARENT;

    // 跳过前导斜杠
    if (*name == '/') {
        do { name++; } while (unlikely(*name == '/'));
    }
    if (unlikely(!*name)) {
        nd->dir_mode = 0;
        return 0;  // 空路径（仅根目录）
    }

    for(;;) {
        struct mnt_idmap *idmap = mnt_idmap(nd->path.mnt);

        // 1. 检查当前目录的执行权限（x bit）
        err = may_lookup(idmap, nd);
        if (unlikely(err)) return err;

        // 2. 提取下一个路径组件，计算哈希
        nd->last.name = name;
        name = hash_name(nd, name, &lastword);

        // 3. 识别特殊组件
        switch(lastword) {
        case LAST_WORD_IS_DOTDOT:
            nd->last_type = LAST_DOTDOT;  // ".."
            nd->state |= ND_JUMPED;
            break;
        case LAST_WORD_IS_DOT:
            nd->last_type = LAST_DOT;     // "."
            break;
        default:
            nd->last_type = LAST_NORM;    // 普通名称
            // 如果目录有自定义哈希函数（大小写不敏感 FS）
            if (unlikely(parent->d_flags & DCACHE_OP_HASH))
                parent->d_op->d_hash(parent, &nd->last);
        }

        if (!*name) goto OK;  // 到达路径末尾

        // 4. 查找并进入组件
        link = walk_component(nd, WALK_MORE);

        if (unlikely(link)) {
            // 是符号链接，压栈继续
            nd->stack[depth++].name = name;
            name = link;
            continue;
        }
    }
}
```

### 3.5 walk_component — 单组件查找

`walk_component()` 定义于 `fs/namei.c:2262`，处理单个路径组件的查找：

```c
// fs/namei.c:2262
static __always_inline const char *walk_component(struct nameidata *nd, int flags)
{
    struct dentry *dentry;

    // 处理 "." 和 ".."
    if (unlikely(nd->last_type != LAST_NORM)) {
        return handle_dots(nd, nd->last_type);
    }

    // 1. 快速路径：RCU 无锁 dcache 查找
    dentry = lookup_fast(nd);
    if (IS_ERR(dentry))
        return ERR_CAST(dentry);

    if (unlikely(!dentry)) {
        // 2. 慢速路径：加锁 + 调用文件系统 lookup
        dentry = lookup_slow(&nd->last, nd->path.dentry, nd->flags);
        if (IS_ERR(dentry))
            return ERR_CAST(dentry);
    }

    // 3. 进入新的 dentry（可能需要跟踪符号链接）
    return step_into(nd, flags, dentry);
}
```

### 3.6 符号链接跟踪

符号链接处理在 `step_into()` 中触发，使用**迭代**而非递归：

```c
// fs/namei.c:2094（step_into_slowpath）
static noinline const char *step_into_slowpath(struct nameidata *nd, int flags,
                                               struct dentry *dentry)
{
    // 检查是否允许跟踪符号链接
    error = may_follow_link(nd, inode);  // fs/namei.c:1269

    // 获取链接目标字符串
    const char *s = get_link(nd, &nd->stack[nd->depth++]);

    // 返回链接目标路径，由 link_path_walk() 继续处理
    return s;
}
```

**符号链接栈**：`nameidata` 中的 `stack[MAXSYMLINKS]` 保存待处理的链接，`total_link_count` 全局计数防止循环引用（超过 40 个符号链接跳转返回 `ELOOP`）。

### 3.7 挂载点穿越

当路径查找到达一个挂载点时，需要"穿越"到被挂载文件系统的根目录：

```
nd->path = { mnt: /dev/sda1, dentry: /mnt }
                               │
                               │ /mnt 是挂载点（DCACHE_MOUNTED）
                               ▼
                    lookup_mnt(mnt, /mnt 的 dentry)
                               │
                               ▼
nd->path = { mnt: /dev/sdb1, dentry: /（新 FS 的根）}
```

实现位于 `fs/namei.c` 的 `follow_managed()` / `traverse_mounts()` 中：

```
traverse_mounts():
  while (dentry 是挂载点) {
      new_mnt = lookup_mnt(current_mnt, dentry)
      dentry = new_mnt->mnt_root
      mnt = new_mnt
  }
```

**反向穿越（".."）**：当 `cd ..` 越过根目录时，需要回溯到父挂载点：

```
当前：{ mnt: /dev/sdb1, dentry: /（根）}
cd ..
新：  { mnt: /dev/sda1, dentry: /mnt 的父目录 }
```

`handle_dots()` 中的逻辑会检查是否到达挂载根（`dentry == nd->path.mnt->mnt_root`），如果是则切换到父挂载点。

### 3.8 RCU 模式的三次重试策略

`do_file_open()` 定义于 `fs/namei.c:4849`，展示了三级退化策略：

```c
// fs/namei.c:4859
filp = path_openat(&nd, op, flags | LOOKUP_RCU);
if (unlikely(filp == ERR_PTR(-ECHILD)))
    // RCU 验证失败，降级到引用计数模式
    filp = path_openat(&nd, op, flags);
if (unlikely(filp == ERR_PTR(-ESTALE)))
    // NFS 缓存过期，强制重新验证
    filp = path_openat(&nd, op, flags | LOOKUP_REVAL);
```

| 模式 | 锁策略 | 适用场景 |
|------|--------|--------|
| `LOOKUP_RCU` | 无锁（seqlock 验证）| 正常情况（90%+ 的请求）|
| 无标志 | 引用计数 | dcache 竞争、复杂场景 |
| `LOOKUP_REVAL` | 引用计数 + 重验证 | NFS 缓存失效 |

---

## 4. 页缓存（Page Cache）机制

### 4.1 address_space — 页缓存的锚点

`address_space` 定义于 `include/linux/fs.h:470`，是**文件数据缓存**的核心结构：

```c
// include/linux/fs.h:470
struct address_space {
    struct inode        *host;          // 所属 inode（或块设备）
    struct xarray        i_pages;       // XArray 存储所有 folio
    struct rw_semaphore  invalidate_lock; // 保护页缓存与磁盘映射的一致性
    gfp_t                gfp_mask;      // 分配 folio 时的内存标志
    atomic_t             i_mmap_writable; // VM_SHARED + VM_MAYWRITE 映射数
    struct rb_root_cached i_mmap;       // 私有/共享 VMA 红黑树
    unsigned long        nrpages;       // 缓存的页面数
    pgoff_t              writeback_index; // 下次回写从此位置开始
    const struct address_space_operations *a_ops; // 操作函数表
    unsigned long        flags;         // AS_EIO 等错误标志
    errseq_t             wb_err;        // 写回错误序列号
    spinlock_t           i_private_lock;
    struct rw_semaphore  i_mmap_rwsem;  // 保护 i_mmap 红黑树
} __attribute__((aligned(sizeof(long)))) __randomize_layout;
```

**为什么地址空间对齐**：`address_space` 要求按 `sizeof(long)` 对齐。原因是 `folio->mapping` 字段的最低有效位用于区分匿名页（`FOLIO_MAPPING_ANON`），必须确保 `address_space` 地址的最低位始终为 0。

#### address_space_operations — 操作函数表

```c
// include/linux/fs.h:403
struct address_space_operations {
    // 读取单个 folio（发起 IO）
    int (*read_folio)(struct file *, struct folio *);

    // 批量写回脏页
    int (*writepages)(struct address_space *, struct writeback_control *);

    // 标记 folio 为脏
    bool (*dirty_folio)(struct address_space *, struct folio *);

    // 预读控制
    void (*readahead)(struct readahead_control *);

    // 写前准备（分配/锁定 folio）
    int (*write_begin)(const struct kiocb *, struct address_space *mapping,
                       loff_t pos, unsigned len,
                       struct folio **foliop, void **fsdata);

    // 写后提交（解锁 folio，标记脏）
    int (*write_end)(const struct kiocb *, struct address_space *mapping,
                     loff_t pos, unsigned len, unsigned copied,
                     struct folio *folio, void *fsdata);

    // 块映射（FIBMAP ioctl，已过时）
    sector_t (*bmap)(struct address_space *, sector_t);

    // 截断/删除部分 folio 内容
    void (*invalidate_folio)(struct folio *, size_t offset, size_t len);

    // 尝试释放 folio（内存压力时）
    bool (*release_folio)(struct folio *, gfp_t);

    // 直接 IO（绕过页缓存）
    ssize_t (*direct_IO)(struct kiocb *, struct iov_iter *iter);

    // Swap 支持
    int (*swap_activate)(struct swap_info_struct *, struct file *, sector_t *);
    void (*swap_deactivate)(struct file *);
};
```

#### XArray 存储 Folio

`i_pages` 是一个 XArray（扩展数组），以**页面索引**（`pgoff_t`，即文件偏移 / 页大小）为键，存储 `folio` 指针：

```
XArray（i_pages）
index:   0      1      2      3      4      ...
         │      │      │      │      │
         ▼      ▼      ▼      ▼      ▼
      folio0  folio1  (hole) folio3 folio4
      [4KB]  [4KB]    NULL  [4KB]  [4KB]

XArray 标签（marks）：
  XA_MARK_0 (PAGECACHE_TAG_DIRTY)     → 脏页集合
  XA_MARK_1 (PAGECACHE_TAG_WRITEBACK) → 正在回写的页
  XA_MARK_2 (PAGECACHE_TAG_TOWRITE)   → 本次回写的目标页
```

相比旧的 radix tree，XArray 的优势：
- 更简洁的 API（无需手动处理 RCU）
- 内置的多值存储（folio、exceptional entries）
- 原子标签操作（`xa_set_mark`）

### 4.2 读路径：filemap_read()

`filemap_read()` 定义于 `mm/filemap.c:2768`，是通用文件读取的核心：

```c
// mm/filemap.c:2768
ssize_t filemap_read(struct kiocb *iocb, struct iov_iter *iter,
                     ssize_t already_read)
{
    struct file *filp = iocb->ki_filp;
    struct file_ra_state *ra = &filp->f_ra;        // 预读状态
    struct address_space *mapping = filp->f_mapping;
    struct inode *inode = mapping->host;
    struct folio_batch fbatch;
    loff_t last_pos = ra->prev_pos;

    folio_batch_init(&fbatch);

    do {
        // 1. 边界检查
        if (unlikely(iocb->ki_pos >= i_size_read(inode)))
            break;

        // 2. 批量获取页面（可能触发预读）
        error = filemap_get_pages(iocb, iter->count, &fbatch, false);

        // 3. 按 folio 复制数据到用户空间
        for (i = 0; i < folio_batch_count(&fbatch); i++) {
            struct folio *folio = fbatch.folios[i];
            size_t fsize = folio_size(folio);
            size_t offset = iocb->ki_pos & (fsize - 1);
            size_t bytes = min_t(loff_t, end_offset - iocb->ki_pos,
                                 fsize - offset);

            // 若有 mmap 写者，需要 flush dcache（cache 一致性）
            if (writably_mapped)
                flush_dcache_folio(folio);

            // 零拷贝复制到用户空间
            copied = copy_folio_to_iter(folio, offset, bytes, iter);
            iocb->ki_pos += copied;
        }

        // 4. 释放 folio 批次
        for (i = 0; i < folio_batch_count(&fbatch); i++) {
            filemap_end_dropbehind_read(fbatch.folios[i]);
            folio_put(fbatch.folios[i]);
        }
        folio_batch_init(&fbatch);

    } while (iov_iter_count(iter) && iocb->ki_pos < isize && !error);

    file_accessed(filp);  // 更新 atime
    ra->prev_pos = last_pos;
    return already_read ? already_read : error;
}
```

#### 读路径状态机

```
filemap_read()
     │
     ▼
filemap_get_pages()
     │
     ├── 查找 XArray（filemap_get_folios()）
     │         │
     │    命中（Cache Hit）──────────────► 直接复制到用户空间
     │         │
     │    未命中（Cache Miss）
     │         │
     │         ├──► 同步预读（page_cache_sync_readahead）
     │         │         │
     │         │         ▼
     │         │    readahead_control → a_ops->readahead()
     │         │         │
     │         │         ▼
     │         │    a_ops->read_folio() → 发起块 IO
     │         │         │
     │         │         ▼
     │         │    等待 IO 完成（folio_wait_locked）
     │         │
     │         └──► 异步预读（filemap_readahead）
     │                   │
     │                   ▼
     │              后台预读线程提前读取
     │
     └── 返回 folio 批次
```

#### 预读机制（Readahead）

`file_ra_state` 保存预读状态（`include/linux/fs.h:1212`）：

```c
// include/linux/fs.h:1212
struct file_ra_state {
    pgoff_t  start;       // 预读窗口起始页索引
    unsigned int size;    // 当前预读窗口大小（页数）
    unsigned int async_size; // 异步预读的页数
    unsigned int ra_pages;   // 最大预读大小（来自 bdi）
    unsigned short order;    // 推荐的 folio 阶数（大页）
    unsigned short mmap_miss; // mmap 缺失计数
    loff_t   prev_pos;    // 上次读取的末尾位置
};
```

预读自适应算法：
1. 顺序读 → 指数增大预读窗口（2 → 4 → 8 → ... → ra_pages）
2. 随机读（`prev_pos` 跳跃）→ 缩小预读窗口，甚至禁用

### 4.3 写路径：generic_file_write_iter()

`generic_file_write_iter()` 定义于 `mm/filemap.c:4453`：

```c
// mm/filemap.c:4453
ssize_t generic_file_write_iter(struct kiocb *iocb, struct iov_iter *from)
{
    struct file *file = iocb->ki_filp;
    struct inode *inode = file->f_mapping->host;
    ssize_t ret;

    // 持 inode 写锁（排除其他写者）
    inode_lock(inode);

    ret = generic_write_checks(iocb, from);  // 检查偏移、大小、权限
    if (ret > 0)
        ret = __generic_file_write_iter(iocb, from);

    inode_unlock(inode);

    // O_SYNC / O_DSYNC：等待数据写入磁盘
    if (ret > 0)
        ret = generic_write_sync(iocb, ret);
    return ret;
}
```

`__generic_file_write_iter()` 定义于 `mm/filemap.c:4406`：

```c
// mm/filemap.c:4406
ssize_t __generic_file_write_iter(struct kiocb *iocb, struct iov_iter *from)
{
    // 1. 清除 SUID/SGID 位（安全措施）
    ret = file_remove_privs(file);

    // 2. 更新 mtime/ctime
    ret = file_update_time(file);

    // 3. 直接 IO 路径（O_DIRECT）
    if (iocb->ki_flags & IOCB_DIRECT) {
        ret = generic_file_direct_write(iocb, from);
        // DIO 后可能降级到缓冲写（对空洞的写入）
        if (ret < 0 || !iov_iter_count(from) || IS_DAX(inode))
            return ret;
        return direct_write_fallback(iocb, from, ret,
                generic_perform_write(iocb, from));
    }

    // 4. 缓冲写路径
    return generic_perform_write(iocb, from);
}
```

`generic_perform_write()` 中的 `write_begin/write_end` 循环：

```
generic_perform_write():
  while (还有数据要写) {
      // 1. 分配/获取目标 folio
      a_ops->write_begin(iocb, mapping, pos, len, &folio, &fsdata)
          ├── 从 XArray 获取或分配 folio
          └── 锁定 folio，准备好缓冲区

      // 2. 从用户空间复制数据
      copied = copy_page_from_iter_atomic(folio, offset, bytes, from)

      // 3. 提交写入，标记脏页
      a_ops->write_end(iocb, mapping, pos, len, copied, folio, fsdata)
          ├── 解锁 folio
          └── mark_page_accessed + set_page_dirty

      // 4. 可能触发回写（防止内存溢出）
      balance_dirty_pages_ratelimited(mapping)
  }
```

### 4.4 脏页回写：writeback_single_inode()

脏页回写是保证数据持久性的关键机制，`__writeback_single_inode()` 定义于 `fs/fs-writeback.c:1739`：

```c
// fs/fs-writeback.c:1739
__writeback_single_inode(struct inode *inode, struct writeback_control *wbc)
{
    struct address_space *mapping = inode->i_mapping;

    // 1. 写回脏页数据（调用 a_ops->writepages）
    ret = do_writepages(mapping, wbc);

    // 2. 数据完整性同步：等待所有 IO 完成
    if (wbc->sync_mode == WB_SYNC_ALL && !wbc->for_sync) {
        int err = filemap_fdatawait(mapping);
    }

    // 3. 处理懒更新时间戳（lazytime 挂载选项）
    if ((inode_state_read_once(inode) & I_DIRTY_TIME) &&
        (wbc->sync_mode == WB_SYNC_ALL ||
         time_after(jiffies, inode->dirtied_time_when +
                    dirtytime_expire_interval * HZ)))
        sync_lazytime(inode);

    // 4. 清除 I_DIRTY 标志
    spin_lock(&inode->i_lock);
    dirty = inode_state_read(inode) & I_DIRTY;
    inode_state_clear(inode, dirty);

    // 5. memory barrier（配合 __mark_inode_dirty 的 smp_mb）
    smp_mb();

    // 6. 若还有脏页，重新设置 I_DIRTY_PAGES
    if (mapping_tagged(mapping, PAGECACHE_TAG_DIRTY))
        inode_state_set(inode, I_DIRTY_PAGES);

    spin_unlock(&inode->i_lock);

    // 7. 写回 inode 元数据（非仅页面脏时）
    if (dirty & ~I_DIRTY_PAGES)
        write_inode(inode, wbc);
}
```

#### bdi_writeback 后台回写机制

```
内核线程（kworker）
     │
     ▼
wb_writeback()
     │
     ├── 从 b_io 链表取脏 inode
     │
     ├── writeback_sb_inodes()
     │       │
     │       └── __writeback_single_inode() ← 每个 inode
     │
     └── 触发条件：
         ├── 脏页比例超过阈值（dirty_ratio）
         ├── 定时器（dirty_writeback_interval，默认 5 秒）
         └── sync() / fsync() 系统调用
```

**pdflush 的历史**：Linux 2.6.32 之前用 `pdflush` 全局内核线程写回；之后改为每个 backing device 有自己的 `bdi_writeback`（`wb`），避免慢速设备阻塞快速设备。

---

## 5. 挂载子系统

### 5.1 vfsmount 与 mount 结构体

`vfsmount` 是对外暴露的挂载点表示（`include/linux/mount.h:58`）：

```c
// include/linux/mount.h:58
struct vfsmount {
    struct dentry      *mnt_root;   // 挂载树的根 dentry
    struct super_block *mnt_sb;     // 对应的超级块
    int                 mnt_flags;  // MNT_NOSUID, MNT_NOEXEC 等标志
    struct mnt_idmap   *mnt_idmap;  // ID 映射（用户命名空间）
} __randomize_layout;
```

`mount` 是内核内部完整的挂载记录（`fs/mount.h:45`），通过 `real_mount()` 从 `vfsmount` 获取：

```c
// fs/mount.h:45
struct mount {
    struct hlist_node   mnt_hash;       // 全局挂载哈希表
    struct mount       *mnt_parent;     // 父挂载点
    struct dentry      *mnt_mountpoint; // 挂载在父 FS 的哪个 dentry 上
    struct vfsmount     mnt;            // 内嵌的 vfsmount（公共视图）
    union {
        struct rb_node  mnt_node;       // mount namespace 的红黑树节点
        struct rcu_head mnt_rcu;
        struct llist_node mnt_llist;
    };
    struct mnt_pcp __percpu *mnt_pcp;   // per-CPU 引用计数（SMP 优化）
    struct list_head mnt_mounts;        // 子挂载点链表
    struct list_head mnt_child;         // 在父挂载点的子链表节点
    const char  *mnt_devname;           // 设备名（如 "/dev/sda1"）
    struct list_head mnt_share;         // 共享挂载环形链表
    struct hlist_head mnt_slave_list;   // 从属挂载链表
    struct hlist_node mnt_slave;
    struct mount      *mnt_master;      // 主挂载（slave→master）
    struct mnt_namespace *mnt_ns;       // 所属 mount namespace
    struct mountpoint *mnt_mp;          // 挂载点对象
    int     mnt_id;                     // 挂载 ID（/proc/self/mountinfo）
    u64     mnt_id_unique;              // 唯一 ID（系统重启前不重复）
    int     mnt_group_id;               // peer group ID（共享传播）
    int     mnt_t_flags;                // T_SHARED, T_UNBINDABLE 等传播标志
    struct mount *overmount;            // 覆盖挂载（overlayfs）
} __randomize_layout;
```

`real_mount()` 是获取完整 `mount` 的关键宏（`fs/mount.h:114`）：

```c
// fs/mount.h:114
static inline struct mount *real_mount(struct vfsmount *mnt)
{
    return container_of(mnt, struct mount, mnt);
}
```

### 5.2 mount namespace

`mnt_namespace` 定义于 `fs/mount.h:11`：

```c
// fs/mount.h:11
struct mnt_namespace {
    struct ns_common    ns;         // 命名空间公共头
    struct mount       *root;       // 此命名空间的根挂载
    struct {
        struct rb_root  mounts;     // 红黑树（按 mnt_id 排序）
        struct rb_node *mnt_last_node;
        struct rb_node *mnt_first_node;
    };
    struct user_namespace *user_ns;
    wait_queue_head_t   poll;       // 用于 /proc/self/mounts 监听变化
    u64                 seq_origin;
    u64                 event;      // 挂载事件序列号
    unsigned int        nr_mounts;  // 此命名空间中的挂载数量
    unsigned int        pending_mounts;
    refcount_t          passive;    // 不持有 @mounts 的引用数
} __randomize_layout;
```

每个进程的 `task_struct->nsproxy->mnt_ns` 指向当前 mount namespace，这使得容器（如 Docker）能拥有独立的挂载视图。

### 5.3 mount() 系统调用流程

```
mount("/dev/sdb1", "/mnt/data", "ext4", MS_RDONLY, NULL)
         │
         ▼ SYSCALL_DEFINE5(mount, ...)
sys_mount()
         │
         ▼
do_mount()              [fs/namespace.c:4163]
  │ user_path_at()      ← 解析挂载点路径 "/mnt/data"
  │
  ▼
path_mount()            [fs/namespace.c]
  │
  ├── MS_BIND?  → do_loopback()   ← bind mount
  ├── MS_MOVE?  → do_move_mount() ← 移动挂载
  ├── MS_REMOUNT? → do_remount()  ← 重挂载（改标志）
  └── 普通挂载 → do_new_mount()   [fs/namespace.c:3792]
                     │
                     ▼
               get_fs_type("ext4")  ← 在全局链表查找
                     │
                     ▼
               fs_context_for_mount() ← 创建挂载上下文
                     │
                     ▼
               parse_monolithic_mount_data() ← 解析挂载选项
                     │
                     ▼
               do_new_mount_fc()     [fs/namespace.c:3759]
                     │
                     ├── vfs_get_tree()  ← 调用 init_fs_context()
                     │       │
                     │       └── ext4_fill_super()  ← 读磁盘超级块
                     │
                     └── do_new_mount_fc():
                             attach_recursive_mnt()  ← 连接到挂载树
```

### 5.4 挂载传播模型

Linux 支持 4 种挂载传播类型（mount propagation），通过 `mnt_t_flags` 控制：

```c
// fs/mount.h:96
enum {
    T_SHARED      = 1,  // 共享挂载：子挂载传播到所有 peer
    T_UNBINDABLE  = 2,  // 不可绑定：不参与 bind mount 传播
    // T_SLAVE 通过 mnt_master 关系表示
};
```

```
┌─────────────────────────────────────────────────────────────┐
│                  挂载传播模型                                 │
│                                                              │
│  SHARED（共享）                                              │
│  ──────────────                                              │
│  A ←──── peer group ────► B                                  │
│  │  mount /dev/sdc → /mnt │                                  │
│  └── /mnt 也出现在 B 中 ──┘                                  │
│                                                              │
│  SLAVE（从属）                                               │
│  ──────────────                                              │
│  master                  slave                               │
│    A ──── 传播 ──────────► B                                  │
│    │  A mount 的传到 B     │                                  │
│    └── B mount 不传到 A ──┘                                  │
│                                                              │
│  PRIVATE（私有，默认）                                       │
│  ──────────────────────                                      │
│    A       B                                                 │
│    │       │   完全隔离，互不影响                             │
│                                                              │
│  UNBINDABLE（不可绑定）                                      │
│  ──────────────────────                                      │
│    无法被 bind mount，防止递归挂载导致的循环                   │
└─────────────────────────────────────────────────────────────┘
```

**Docker 的应用**：容器使用 `MS_SLAVE` + `MS_REC` 将主机的挂载传播单向流入容器，容器内的挂载操作不会影响主机。

### 5.5 /proc/self/mountinfo 格式

```
36 35 98:0 /mnt1 /mnt2 rw,noatime master:1 - ext4 /dev/sda1 rw,errors=continue
│  │  │    │     │     │           │         │     │         │
│  │  │    │     │     │           │         │     │         └─ 超级块选项
│  │  │    │     │     │           │         │     └─ 文件系统类型
│  │  │    │     │     │           │         └─ 分隔符
│  │  │    │     │     │           └─ peer group / master / unbindable
│  │  │    │     │     └─ 挂载选项
│  │  │    │     └─ 挂载点
│  │  │    └─ FS 内根目录（bind mount 时不为 /）
│  │  └─ 主:次设备号
│  └─ 父 mount ID
└─ mount ID
```

---

## 6. 文件描述符管理

### 6.1 files_struct 与 fdtable

`files_struct` 定义于 `include/linux/fdtable.h:38`，是进程打开文件表：

```c
// include/linux/fdtable.h:38
struct files_struct {
    // ── 读多写少字段（热读路径）──
    atomic_t    count;              // 引用计数（clone() 共享时 > 1）
    bool        resize_in_progress; // 正在扩展 fdtable
    wait_queue_head_t resize_wait;

    struct fdtable __rcu *fdt;      // 当前 fdtable（RCU 访问）
    struct fdtable  fdtab;          // 内嵌的小 fdtable（避免初始分配）

    // ── 写多的字段（单独 cache line）──
    spinlock_t  file_lock ____cacheline_aligned_in_smp;
    unsigned int next_fd;           // 下次从此 fd 号开始搜索空闲槽
    unsigned long close_on_exec_init[1];  // 内嵌 close-on-exec 位图
    unsigned long open_fds_init[1];       // 内嵌已开放 fd 位图
    unsigned long full_fds_bits_init[1];  // 内嵌"全满"位图（加速搜索）
    struct file __rcu *fd_array[NR_OPEN_DEFAULT]; // 内嵌 fd 数组
    // NR_OPEN_DEFAULT = BITS_PER_LONG（32 或 64）
};
```

`fdtable` 定义于 `include/linux/fdtable.h:26`：

```c
// include/linux/fdtable.h:26
struct fdtable {
    unsigned int max_fds;           // 当前最大 fd 数量
    struct file __rcu **fd;         // fd 指针数组（指向 files_struct.fd_array 或堆分配）
    unsigned long *close_on_exec;   // close-on-exec 位图
    unsigned long *open_fds;        // 已打开 fd 位图
    unsigned long *full_fds_bits;   // 加速位图（每 BITS_PER_LONG 个 fd 一位）
    struct rcu_head rcu;            // RCU 回调（扩展时释放旧表）
};
```

#### fd 查找的快速路径

`files_lookup_fd_raw()` 定义于 `include/linux/fdtable.h:72`，展示了安全的无锁 fd 查找：

```c
// include/linux/fdtable.h:72
static inline struct file *files_lookup_fd_raw(struct files_struct *files,
                                               unsigned int fd)
{
    struct fdtable *fdt = rcu_dereference_raw(files->fdt);
    // Spectre v1 缓解：array_index_mask_nospec 确保越界时返回 0
    unsigned long mask = array_index_mask_nospec(fd, fdt->max_fds);
    struct file *needs_masking;

    needs_masking = rcu_dereference_raw(fdt->fd[fd & mask]);
    // mask 为全 1（合法 fd）或全 0（越界 fd）
    return (struct file *)(mask & (unsigned long)needs_masking);
}
```

**Spectre v1 防御**：若 fd 越界，`mask` 为 0，无论 `fdt->fd[0]` 是什么都会被掩码为 NULL，防止推测执行泄露数据。

### 6.2 fd_array 小表 + 动态扩展

```
进程初始状态：
  files_struct
  ├── fdtab.fd = &fd_array[0]   ← 指向内嵌数组
  ├── fdtab.max_fds = 64        ← BITS_PER_LONG（64 位系统）
  └── fd_array[64]              ← 内嵌 64 个槽

当 fd >= 64 时（expand_files()）：
  ┌── 分配新的 fdtable
  │     ├── kmalloc fd 指针数组（更大）
  │     ├── kmalloc 位图
  │     └── max_fds 翻倍（对齐到 BITS_PER_LONG 的倍数）
  │
  ├── 复制旧数据到新表
  │
  ├── rcu_assign_pointer(files->fdt, new_fdt)  ← 原子切换
  │
  └── kfree_rcu(old_fdt, rcu)  ← RCU 安全释放旧表
```

**为什么内嵌 64 个槽**：大多数进程打开的文件数不超过 64（stdin/stdout/stderr + 一些库的 fd）。内嵌避免了初始的动态分配，节省内存和时间。

### 6.3 alloc_fd() — fd 分配策略

`alloc_fd()` 定义于 `fs/file.c:570`：

```c
// fs/file.c:570
static int alloc_fd(unsigned start, unsigned end, unsigned flags)
{
    struct files_struct *files = current->files;
    struct fdtable *fdt;
    unsigned int fd;

    spin_lock(&files->file_lock);
repeat:
    fdt = files_fdtable(files);
    fd = start;

    // 从 next_fd 开始搜索（避免从 0 线性扫描）
    if (fd < files->next_fd)
        fd = files->next_fd;

    // 在位图中找下一个空闲位
    if (likely(fd < fdt->max_fds))
        fd = find_next_fd(fdt, fd);

    // 超出进程限制
    if (unlikely(fd >= end)) { error = -EMFILE; goto out; }

    // 需要扩展 fdtable
    if (unlikely(fd >= fdt->max_fds)) {
        error = expand_files(files, fd);
        goto repeat;  // 扩展后重新搜索
    }

    // 更新 next_fd 提示（下次从 fd+1 开始）
    if (start <= files->next_fd)
        files->next_fd = fd + 1;

    // 在位图中标记此 fd 已开放
    __set_open_fd(fd, fdt, flags & O_CLOEXEC);
    error = fd;
    // 验证：新分配的 fd 槽必须为 NULL
    VFS_BUG_ON(rcu_access_pointer(fdt->fd[fd]) != NULL);

out:
    spin_unlock(&files->file_lock);
    return error;
}
```

`get_unused_fd_flags()` 是对外 API（`fs/file.c:620`）：

```c
// fs/file.c:620
int get_unused_fd_flags(unsigned flags)
{
    return __get_unused_fd_flags(flags, rlimit(RLIMIT_NOFILE));
}

int __get_unused_fd_flags(unsigned flags, unsigned long nofile)
{
    return alloc_fd(0, nofile, flags);
}
```

`rlimit(RLIMIT_NOFILE)` 获取进程的最大打开文件数限制（默认 1024，可通过 `ulimit -n` 修改）。

### 6.4 dup()/dup2() 实现

`do_dup2()` 定义于 `fs/file.c:1294`：

```c
// fs/file.c:1294
static int do_dup2(struct files_struct *files,
                   struct file *file, unsigned fd, unsigned flags)
{
    struct file *tofree;
    struct fdtable *fdt;

    fdt = files_fdtable(files);
    fd = array_index_nospec(fd, fdt->max_fds);

    // 获取旧 file（可能为 NULL，若 fd 未使用）
    tofree = rcu_dereference_raw(fdt->fd[fd]);

    // 竞态检查：fd 槽已预留但未填充（fd_is_open 为真但 fd[fd] == NULL）
    if (!tofree && fd_is_open(fd, fdt))
        goto Ebusy;  // 返回 -EBUSY

    // 递增新 file 的引用计数
    get_file(file);

    // 原子安装新 file
    rcu_assign_pointer(fdt->fd[fd], file);
    __set_open_fd(fd, fdt, flags & O_CLOEXEC);
    spin_unlock(&files->file_lock);

    // 关闭旧 file（若存在）
    if (tofree)
        filp_close(tofree, files);

    return fd;
}
```

```
dup(oldfd):
  1. get_unused_fd_flags(0) → newfd
  2. get_file(files->fd[oldfd]) ← 递增引用
  3. fd_install(newfd, file) ← 安装到新槽

dup2(oldfd, newfd):
  1. do_dup2(files, file, newfd, 0)
     ├── 关闭 newfd 原有的 file
     └── 安装 oldfd 的 file 到 newfd

结果：oldfd 和 newfd 指向同一个 struct file
      f_pos 共享（同一个文件对象）
```

**重要语义**：`dup()` 的 newfd 和 oldfd 共享同一个 `struct file`，因此共享文件偏移量 `f_pos`。这与通过 `open()` 两次打开同一文件不同（后者有两个独立的 `struct file`）。

---

## 7. 文件系统注册与挂载流程

### 7.1 file_system_type 注册

`file_system_type` 定义于 `include/linux/fs.h:2271`，是文件系统的全局注册信息：

```c
// include/linux/fs.h:2271
struct file_system_type {
    const char *name;           // 文件系统名称（如 "ext4", "tmpfs"）
    int fs_flags;               // 特性标志
    // FS_REQUIRES_DEV = 1      需要块设备
    // FS_USERNS_MOUNT = 8      普通用户可挂载（如 fuse）
    // FS_ALLOW_IDMAP = 32      支持 ID 映射（idmapped mount）
    // FS_MGTIME = 64           支持多粒度时间戳

    // 现代挂载接口（取代旧的 get_sb）
    int (*init_fs_context)(struct fs_context *);
    const struct fs_parameter_spec *parameters; // 挂载参数规范

    void (*kill_sb)(struct super_block *);  // 卸载时调用
    struct module *owner;
    struct file_system_type *next;   // 全局链表
    struct hlist_head fs_supers;     // 此类型的所有超级块实例

    // Lockdep 类（用于死锁检测）
    struct lock_class_key s_lock_key;
    struct lock_class_key s_umount_key;
    struct lock_class_key i_lock_key;
    struct lock_class_key i_mutex_key;
};
```

注册函数 `register_filesystem()` 定义于 `include/linux/fs.h:2359`：

```c
extern int register_filesystem(struct file_system_type *);
extern int unregister_filesystem(struct file_system_type *);
```

**ext4 注册示例**：

```c
// fs/ext4/super.c
static struct file_system_type ext4_fs_type = {
    .owner          = THIS_MODULE,
    .name           = "ext4",
    .init_fs_context = ext4_init_fs_context,
    .parameters     = ext4_param_specs,
    .kill_sb        = kill_block_super,
    .fs_flags       = FS_REQUIRES_DEV | FS_ALLOW_IDMAP,
};

static int __init ext4_init_fs(void)
{
    // ...
    err = register_filesystem(&ext4_fs_type);
    // ...
}
```

### 7.2 fs_context — 现代挂载上下文

从 Linux 5.1 开始，内核引入 `fs_context` 取代旧的 `get_sb()` 接口，将挂载分为多个阶段：

```
挂载流程（新接口）：

fs_context_for_mount(type, sb_flags)
         │
         ▼
init_fs_context()        ← 文件系统初始化上下文
  └── 设置 fc->ops（包含 get_tree/free 等回调）

parse_monolithic_mount_data(fc, data)
         │
         ▼
fc->ops->parse_monolithic()  ← 解析挂载选项字符串

do_new_mount_fc(fc, path, mnt_flags)
         │
         ├── vfs_get_tree(fc)
         │       │
         │       └── fc->ops->get_tree(fc)
         │               └── ext4_get_tree()
         │                       └── get_tree_bdev()
         │                               └── fill_super = ext4_fill_super()
         │
         └── vfs_create_mount(fc)  ← 创建 vfsmount
```

### 7.3 fill_super() — 超级块初始化

以 ext4 为例，`ext4_fill_super()` 完成以下工作：

```
ext4_fill_super():
  1. 读取磁盘超级块（ext4_read_superblock）
     └── 读取 block 1（2KB 偏移）→ struct ext4_super_block

  2. 验证魔数（s_magic == 0xEF53）

  3. 设置 VFS 超级块字段：
     sb->s_magic = EXT4_SUPER_MAGIC
     sb->s_blocksize = 4096
     sb->s_maxbytes = EXT4_MAXBYTES
     sb->s_op = &ext4_sops

  4. 初始化 ext4 私有结构（ext4_sb_info）
     sb->s_fs_info = sbi

  5. 读取块组描述符（ext4_read_group_descriptors）

  6. 分配并读取根 inode（iget_locked(sb, EXT4_ROOT_INO=2)）

  7. 创建根 dentry（d_make_root(root_inode)）
     sb->s_root = root_dentry
```

---

## 8. 特殊文件系统

### 8.1 procfs — 进程信息的文件系统接口

procfs 是一个**纯内存的伪文件系统**，不对应任何块设备，其目的是将内核内部状态通过文件接口暴露给用户空间。

#### proc_create() 注册接口

```c
// fs/proc/generic.c:600
struct proc_dir_entry *proc_create(const char *name, umode_t mode,
                                   struct proc_dir_entry *parent,
                                   const struct proc_ops *proc_ops)
{
    return proc_create_data(name, mode, parent, proc_ops, NULL);
}
```

#### seq_file — 大输出的标准化接口

直接返回大量数据的 proc 文件使用 `seq_file` 框架，它将数据生成与用户空间读取解耦：

```c
// 典型使用模式
static int my_proc_show(struct seq_file *m, void *v)
{
    seq_printf(m, "key: %d\n", some_value);
    return 0;
}

static int my_proc_open(struct inode *inode, struct file *file)
{
    return single_open(file, my_proc_show, NULL);
}

static const struct proc_ops my_proc_ops = {
    .proc_open    = my_proc_open,
    .proc_read    = seq_read,
    .proc_lseek   = seq_lseek,
    .proc_release = single_release,
};
```

`seq_file` 的工作原理：

```
用户: read(fd, buf, 4096)
         │
         ▼
seq_read()
  ├── 若内部缓冲区为空，调用 ->show()
  ├── ->show() 将数据写入 seq_file 内部缓冲区
  ├── 从缓冲区复制到用户空间
  └── 若缓冲区满，下次 read() 继续
```

#### /proc 的目录结构

```
/proc/
├── 1/                      ← init 进程（task_struct）
│   ├── cmdline             ← 命令行参数
│   ├── maps                ← 内存映射（seq_file）
│   ├── fd/                 ← 文件描述符（符号链接）
│   │   ├── 0 -> /dev/pts/0
│   │   └── ...
│   ├── status              ← 进程状态摘要
│   └── mem                 ← 进程内存访问（特殊 file_operations）
├── cpuinfo                 ← CPU 信息（seq_file）
├── meminfo                 ← 内存信息
├── mounts                  ← 等同于 /proc/self/mounts
└── sys/                    ← sysctl 接口（proc_sysctl.c）
```

`/proc/PID/fd/` 中的符号链接通过 `d_dname` 操作动态生成路径名，格式为 `pipe:[12345]`、`socket:[67890]`（`include/linux/dcache.h:163`）。

### 8.2 sysfs — kobject 树的文件系统映射

sysfs 将内核的 `kobject` 层级结构映射到 `/sys/` 目录树，每个 `kobject` 对应一个目录，其属性（`kobj_attribute`）对应文件。

```
kobject 层级                    /sys/ 目录

bus_type (USB)                /sys/bus/usb/
  └── device (USB Mouse)      /sys/bus/usb/devices/1-1/
       ├── attribute (power)  /sys/bus/usb/devices/1-1/power/
       └── attribute (speed)  /sys/bus/usb/devices/1-1/speed
```

**kobject 与 sysfs 的连接**：

```c
// 简化的 kobject 属性读写
static ssize_t my_attr_show(struct kobject *kobj,
                             struct kobj_attribute *attr, char *buf)
{
    return sprintf(buf, "%d\n", my_value);
}

static struct kobj_attribute my_attribute =
    __ATTR(name, 0644, my_attr_show, my_attr_store);
```

**设计哲学**：sysfs 强制每个文件只存储**一个值**（"one value per file"），便于脚本化处理，避免像 `/proc/net/dev` 那样需要解析复杂格式。

### 8.3 tmpfs — 基于内存的完整文件系统

tmpfs 不同于 ramfs，它支持：
- **swap**：内存压力时，tmpfs 的页面可以被换出到 swap
- **大小限制**：挂载时可设置 `size=` 上限
- **完整的 POSIX 语义**：支持文件锁、符号链接、扩展属性等

```c
// fs/tmpfs.c - 简化的超级块初始化
static int shmem_fill_super(struct super_block *sb, struct fs_context *fc)
{
    struct shmem_sb_info *sbinfo = kmalloc(sizeof(*sbinfo), GFP_KERNEL);
    sb->s_fs_info = sbinfo;
    sb->s_op = &shmem_ops;

    // tmpfs 的 inode 操作直接操作内存中的 address_space
    inode = shmem_get_inode(&nop_mnt_idmap, sb, NULL,
                            S_IFDIR | sbinfo->mode, 0, VM_NORESERVE);
    sb->s_root = d_make_root(inode);
    return 0;
}
```

**tmpfs 写路径的特殊之处**：tmpfs 不需要调用块设备驱动，`write_begin`/`write_end` 直接操作 `address_space` 中的 folio，数据保存在内存。回收时通过 `shmem_writepage()` 将 folio 换出到 swap。

```
tmpfs 读写：
  write() → generic_perform_write()
    → shmem_write_begin()   ← 分配内存页面
    → copy_page_from_iter() ← 复制数据
    → shmem_write_end()     ← 标记脏（无磁盘 IO）

内存压力时：
  页面回收 → shmem_writepage()
    → swap_writepage()  ← 写入 swap
    → 页面从内存释放

下次访问：
  page fault → shmem_fault()
    → shmem_swapin_folio()  ← 从 swap 读回
```

---

## 9. 锁机制与并发控制

### 9.1 VFS 中的锁层次

VFS 涉及多层嵌套的锁，必须按固定顺序获取以防止死锁：

```
锁顺序（从外到内）：

1. rename_lock (seqlock)    ← 路径查找时保护目录树结构
2. mount_lock (seqlock)     ← 保护挂载树
3. i_rwsem (per-inode)      ← 保护 inode 元数据（I_MUTEX_PARENT > I_MUTEX_CHILD）
4. i_mmap_rwsem             ← 保护 VMA 红黑树
5. i_pages lock (XArray)    ← 保护页缓存
6. i_lock (spinlock)        ← 保护 inode 状态标志
7. d_lock (spinlock)        ← 保护单个 dentry 的字段

注：i_rwsem 嵌套规则（include/linux/fs.h:1016）：
  parent[2] → child → grandchild → normal → xattr → second non-directory
```

### 9.2 dentry seqlock 与 RCU

`d_seq`（`seqcount_spinlock_t`）是 dentry 的版本计数器，用于 RCU 路径查找的一致性验证：

```c
// 写者（修改 dentry 时）：
write_seqcount_begin(&dentry->d_seq);
// 修改 dentry 字段
write_seqcount_end(&dentry->d_seq);

// RCU 读者：
unsigned seq = read_seqcount_begin(&dentry->d_seq);
// 读取 dentry 字段
if (read_seqcount_retry(&dentry->d_seq, seq))
    goto restart; // 有并发修改，重试
```

### 9.3 mount_lock 与 vfsmount 的 RCU

挂载树的修改（mount/umount）需要 `mount_lock`（seqlock），路径查找时以 RCU 读取：

```c
// fs/namei.c:2687
nd->m_seq = __read_seqcount_begin(&mount_lock.seqcount);
nd->r_seq = __read_seqcount_begin(&rename_lock.seqcount);
```

路径查找结束时验证这两个序列号没有变化：若变化，说明中间发生了 mount/umount 或 rename，需要重试。

### 9.4 inode_lock 嵌套规则

创建/删除文件时，需要对父目录 inode 加写锁，rename 时需要对源/目标目录的两个 inode 加锁：

```c
// 锁顺序的 lockdep 类（include/linux/fs.h:1016）
enum inode_i_mutex_lock_class {
    I_MUTEX_NORMAL,   // 普通锁
    I_MUTEX_PARENT,   // 父目录
    I_MUTEX_CHILD,    // 子目录/目标
    I_MUTEX_XATTR,    // xattr
    I_MUTEX_NONDIR2,  // rename 时的第二个非目录
    I_MUTEX_PARENT2,  // rename 时的第二个父目录
};
```

**rename 两个目录的锁顺序**：按 inode 编号排序获取锁，避免 AB-BA 死锁：

```c
if (old_dir->i_ino < new_dir->i_ino) {
    inode_lock(old_dir);
    inode_lock(new_dir);
} else {
    inode_lock(new_dir);
    inode_lock(old_dir);
}
```

---

## 10. 性能优化与设计权衡

### 10.1 dcache 对性能的影响

dentry 缓存是 VFS 性能的核心。以下是一次路径查找的时间分布（典型情况）：

```
open("/home/user/documents/file.txt")

组件      缓存状态    延迟
───────   ──────────  ────────
"home"    L1 命中     ~1 ns
"user"    L2 命中     ~5 ns
"documents" L3 命中  ~20 ns
"file.txt"  内存命中  ~100 ns（加载 dentry）
           磁盘缺失  ~100μs+（磁盘 IO）
```

dcache 的**内存管理**：`shrinker` 接口允许内存压力时回收未使用的 dentry，通过 LRU 链表管理（`d_lru`）。

### 10.2 大页（Huge Page）在页缓存中的应用

现代内核支持页缓存使用 Transparent Huge Pages（THP）：

```
普通页模式：  [4KB][4KB][4KB][4KB]  ← 4次 TLB 条目
THP 模式：    [        2MB        ]  ← 1次 TLB 条目，更高效
```

`folio` 设计的核心价值：`folio` 是页缓存的抽象单元，可以代表任意大小（1 页 ~ 数百页的大页），统一了单页和大页的接口。

### 10.3 Direct IO vs 缓冲 IO

```
缓冲 IO 路径：                    Direct IO 路径（O_DIRECT）：
──────────────                    ─────────────────────────
用户空间 buf                      用户空间 buf
     │                                 │
     ▼ copy                            │（DMA，零拷贝）
页缓存（4KB 对齐）                      │
     │                                 ▼
     ▼ writeback                   块设备驱动
  磁盘                             （绕过页缓存）
                                        │
                                        ▼
                                      磁盘

优点：缓存加速，预读                优点：低延迟，无缓存污染
缺点：有内存拷贝，缓存可能浪费      缺点：需要对齐（512B/4KB），无缓存加速
适用：通用场景、小文件             适用：数据库（如 MySQL innodb_flush_method=O_DIRECT）
```

### 10.4 io_uring 与 VFS

`io_uring` 通过 `kiocb.ki_complete` 回调实现真正的异步 IO，与 VFS 的接口点是 `file_operations.uring_cmd`（`include/linux/fs.h:1966`）：

```
io_uring 提交队列（SQ）
     │
     ▼
io_uring_enter() → io_submit_sqes()
     │
     ▼
io_issue_sqe() → io_read() / io_write()
     │
     ▼
call_read_iter(file, kiocb, iter)
  └── file->f_op->read_iter(kiocb, iter)
          └── 若支持异步（IOCB_NOWAIT），立即返回 -EAGAIN
                  │
                  ▼
            io_uring 注册等待队列，等待就绪
                  │
                  ▼
            就绪时：kiocb->ki_complete() → 写入完成队列（CQ）
```

`FOP_BUFFER_RASYNC`/`FOP_BUFFER_WASYNC` 标志（`include/linux/fs.h:1973`）表示文件系统支持异步缓冲 IO。

### 10.5 VFS 中的 cache line 优化

内核开发者对热路径中的数据结构做了精心的 cache line 布局：

- `struct file` 的注释明确标出 `cacheline 0/1/2 boundary`（`include/linux/fs.h:1270`），确保最常用字段（`f_mode`、`f_op`、`f_mapping`）在同一 cache line
- `struct dentry` 的 `d_flags`、`d_seq`、`d_hash`、`d_parent`、`d_name` 在 cacheline 0，这些都是 RCU 路径查找的热点字段
- `struct inode` 将 `i_mode`、`i_uid`、`i_gid`、`i_op` 放在最前面，因为这些是 `permission()` 检查的必读字段

---

## 总结

Linux VFS 是内核中设计最精妙的子系统之一，其核心设计理念可归纳为：

```
┌─────────────────────────────────────────────────────────────┐
│                   VFS 设计总结                               │
│                                                              │
│  1. 抽象分层                                                 │
│     四大对象（super_block/inode/dentry/file）各司其职        │
│     通过操作函数表实现多态                                   │
│                                                              │
│  2. 缓存驱动                                                 │
│     dcache（dentry 缓存）消除重复路径查找的磁盘 IO           │
│     page cache（页缓存）消除重复数据读取的磁盘 IO            │
│                                                              │
│  3. 延迟写回                                                 │
│     脏页延迟写回（bdi_writeback）提高写入吞吐               │
│     fsync/O_SYNC 提供显式同步点                             │
│                                                              │
│  4. 无锁优化                                                 │
│     RCU 路径查找（~90% 的情况无需任何锁）                    │
│     lockref 将锁与引用计数合并，支持无锁引用计数            │
│     per-CPU mnt_count 消除挂载点引用计数竞争                │
│                                                              │
│  5. 命名空间隔离                                             │
│     mount namespace 支持每个容器独立的文件系统视图           │
│     ID mapping（idmapped mount）支持跨 UID 命名空间挂载     │
│                                                              │
│  6. 现代扩展                                                 │
│     folio 取代 page（统一大小页）                            │
│     io_uring 提供真正的异步 IO                               │
│     fs_context 使挂载流程更清晰可扩展                        │
└─────────────────────────────────────────────────────────────┘
```

### 关键源文件索引

| 文件 | 核心内容 |
|------|---------|
| `include/linux/fs.h` | inode, file, file_operations, inode_operations, address_space |
| `include/linux/fs/super_types.h` | super_block, super_operations |
| `include/linux/dcache.h` | dentry, dentry_operations, qstr |
| `include/linux/fdtable.h` | files_struct, fdtable |
| `include/linux/mount.h` | vfsmount |
| `fs/mount.h` | mount, mnt_namespace |
| `fs/namei.c` | 路径查找（link_path_walk, path_openat）|
| `fs/file.c` | fd 分配（alloc_fd, do_dup2）|
| `fs/namespace.c` | 挂载子系统（do_mount, do_new_mount）|
| `mm/filemap.c` | 页缓存（filemap_read, generic_file_write_iter）|
| `fs/fs-writeback.c` | 回写（writeback_single_inode, bdi_writeback）|
| `fs/proc/generic.c` | procfs（proc_create）|

---

*由 Claude Code 分析生成*

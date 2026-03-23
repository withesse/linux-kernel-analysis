# Linux 命名空间深度分析

> 本文基于 Linux 内核主线源码（截至 2026-03），深入剖析全部八种命名空间的内核实现，所有引用均指向真实文件路径与行号。

---

## 目录

1. [命名空间概述与内核抽象层](#1-命名空间概述与内核抽象层)
2. [nsproxy：进程命名空间代理结构](#2-nsproxy进程命名空间代理结构)
3. [struct net 的结构与生命周期](#3-struct-net-的结构与生命周期)
4. [网络命名空间创建：copy_net_ns](#4-网络命名空间创建copy_net_ns)
5. [pernet_operations：每 net 子系统初始化框架](#5-pernet_operations每-net-子系统初始化框架)
6. [PID 命名空间：深度解析](#6-pid-命名空间深度解析)
7. [Mount 命名空间：vfsmount 与 mount 结构体](#7-mount-命名空间vfsmount-与-mount-结构体)
8. [用户命名空间：struct user_namespace 与 uid/gid 映射](#8-用户命名空间struct-user_namespace-与-uidgid-映射)
9. [UTS 命名空间](#9-uts-命名空间)
10. [IPC 命名空间](#10-ipc-命名空间)
11. [Time 命名空间](#11-time-命名空间)
12. [capability 在 user_ns 中的语义变化](#12-capability-在-user_ns-中的语义变化)
13. [命名空间嵌套关系：parent/child 树结构](#13-命名空间嵌套关系parentchild-树结构)
14. [/proc/pid/ns/ 文件绑定机制与 nsfs](#14-procpidns-文件绑定机制与-nsfs)
15. [unshare 与 setns 系统调用实现](#15-unshare-与-setns-系统调用实现)
16. [veth pair 跨 netns 通信机制](#16-veth-pair-跨-netns-通信机制)
17. [容器运行时如何使用命名空间](#17-容器运行时如何使用命名空间)
18. [命名空间安全边界与攻击面分析](#18-命名空间安全边界与攻击面分析)
19. [综合示例：容器网络栈的建立过程](#19-综合示例容器网络栈的建立过程)

---

## 1. 命名空间概述与内核抽象层

Linux 命名空间（Namespace）是内核提供的资源隔离机制，每种命名空间对应一种全局资源的私有视图。当前内核支持八种命名空间类型：

```
CLONE_NEWNS    (0x00020000) - 挂载命名空间（Mount NS）
CLONE_NEWUTS   (0x04000000) - UTS（主机名）命名空间
CLONE_NEWIPC   (0x08000000) - IPC 命名空间
CLONE_NEWUSER  (0x10000000) - 用户命名空间
CLONE_NEWPID   (0x20000000) - PID 命名空间
CLONE_NEWNET   (0x40000000) - 网络命名空间
CLONE_NEWCGROUP (0x02000000)- Cgroup 命名空间
CLONE_NEWTIME  (0x00000080) - 时间命名空间（Linux 5.6+）
```

所有命名空间共享一个公共头部结构 `struct ns_common`，定义在 `include/linux/ns_common.h`：

```c
// include/linux/ns_common.h
struct ns_common {
    atomic_long_t stashed;        // 用于 nsfs stash 路径缓存的引用
    const struct proc_ns_operations *ops; // 操作函数表（get/put/install 等）
    unsigned int  inum;           // proc inode 编号，唯一标识该 ns 实例
    refcount_t    __ns_ref;       // 非激活引用计数（决定何时释放内存）
    atomic_t      __ns_ref_active;// 激活引用计数（决定何时触发销毁流程）
    struct rcu_head ns_rcu;       // RCU 延迟释放头
};
```

`ns_common` 有两套引用计数：

- `__ns_ref`（非激活引用）：任何持有命名空间指针的代码都需要增加它，归零时才真正 `kfree`。
- `__ns_ref_active`（激活引用）：进程"活跃使用"该命名空间时持有，归零时触发命名空间的销毁（cleanup/exit 回调链），但不一定立即释放内存。

每种命名空间通过 `container_of()` 将 `ns_common` 嵌入到自身结构体中，例如网络命名空间：

```c
// include/net/net_namespace.h:97（嵌在 struct net 内）
struct ns_common    ns;
```

`proc_ns_operations` 定义了命名空间的统一接口，声明于 `include/linux/proc_ns.h:17`：

```c
// include/linux/proc_ns.h:17
struct proc_ns_operations {
    const char *name;           // 用于 /proc/pid/ns/ 的符号链接名称
    const char *real_ns_name;   // 真实的 ns 类型名（pid_for_children 对应 "pid"）
    struct ns_common *(*get)(struct task_struct *task);
                                // 获取该任务对应的 ns_common 引用
    void (*put)(struct ns_common *ns);
                                // 释放一个 ns_common 引用
    int (*install)(struct nsset *nsset, struct ns_common *ns);
                                // setns 时将命名空间安装到目标 nsset
    struct user_namespace *(*owner)(struct ns_common *ns);
                                // 返回拥有该命名空间的 user_namespace
    struct ns_common *(*get_parent)(struct ns_common *ns);
                                // 返回父命名空间（用于 /proc/pid/ns 的层次结构）
} __randomize_layout;
```

所有已注册的命名空间操作结构以 `extern` 形式导出，例如：

```c
// include/linux/proc_ns.h:27
extern const struct proc_ns_operations netns_operations;
extern const struct proc_ns_operations userns_operations;
extern const struct proc_ns_operations pidns_operations;
extern const struct proc_ns_operations pidns_for_children_operations;
extern const struct proc_ns_operations mntns_operations;
```

### 命名空间的公共初始化：ns_common_init

每个命名空间在创建时都要调用 `ns_common_init()`，其核心工作是分配全局唯一的 `inum`：

```c
// include/linux/proc_ns.h（通过 ns_common_init 系列宏实现）
// 内部调用 proc_alloc_inum() 从全局 IDR 分配一个 inode 编号
// 并将 ops 指针绑定到对应的 proc_ns_operations
```

`inum` 是判断两个进程是否共享同一命名空间的依据：若两个进程的 `/proc/<pid>/ns/net` 符号链接指向相同 inode 编号，则它们共享同一网络命名空间。

---

## 2. nsproxy：进程命名空间代理结构

### 2.1 struct nsproxy 定义

每个进程通过 `task_struct->nsproxy` 持有一组命名空间的引用。`nsproxy` 结构定义于 `include/linux/nsproxy.h:32`：

```c
// include/linux/nsproxy.h:32
struct nsproxy {
    refcount_t count;                     // 共享该 nsproxy 的任务数量
    struct uts_namespace *uts_ns;         // UTS 命名空间
    struct ipc_namespace *ipc_ns;         // IPC 命名空间
    struct mnt_namespace *mnt_ns;         // Mount 命名空间
    struct pid_namespace *pid_ns_for_children; // 子进程使用的 PID ns
                                               // （注意：不是当前进程的活跃 PID ns）
    struct net           *net_ns;         // 网络命名空间
    struct time_namespace *time_ns;       // 当前进程的时间命名空间
    struct time_namespace *time_ns_for_children; // 子进程的时间命名空间
    struct cgroup_namespace *cgroup_ns;   // Cgroup 命名空间
};
extern struct nsproxy init_nsproxy;
```

注意 `pid_ns_for_children` 与 `time_ns_for_children` 的特殊语义：`nsproxy` 中存储的是"子进程创建时将使用的命名空间"，而进程自身当前活跃的 PID 命名空间通过 `task_active_pid_ns(task)` 获取（沿 `task->thread_pid->numbers[level].ns` 路径）。

### 2.2 init_nsproxy：系统初始命名空间组

```c
// kernel/nsproxy.c:33
struct nsproxy init_nsproxy = {
    .count                  = REFCOUNT_INIT(1),
    .uts_ns                 = &init_uts_ns,
#if defined(CONFIG_POSIX_MQUEUE) || defined(CONFIG_SYSVIPC)
    .ipc_ns                 = &init_ipc_ns,
#endif
    .mnt_ns                 = NULL,          // 挂载命名空间在 rootfs 挂载后才设置
    .pid_ns_for_children    = &init_pid_ns,
#ifdef CONFIG_NET
    .net_ns                 = &init_net,
#endif
#ifdef CONFIG_CGROUPS
    .cgroup_ns              = &init_cgroup_ns,
#endif
#ifdef CONFIG_TIME_NS
    .time_ns                = &init_time_ns,
    .time_ns_for_children   = &init_time_ns,
#endif
};
```

### 2.3 nsproxy 的 COW（写时复制）语义

`nsproxy` 采用写时复制语义：多个进程可以共享同一个 `nsproxy` 对象。只有在需要创建新命名空间时才复制 `nsproxy`。

```
task_struct A                     nsproxy (refcount=3)
+------------------+              +---------------------------+
| nsproxy  ------> |------------> | count = 3                 |
+------------------+              | uts_ns   ----> init_uts   |
                                  | ipc_ns   ----> init_ipc   |
task_struct B                     | mnt_ns   ----> init_mnt   |
+------------------+              | pid_ns   ----> init_pid   |
| nsproxy  ------> |--+---------> | net_ns   ----> init_net   |
+------------------+  |           | cgroup_ns---> init_cgroup |
                       |           +---------------------------+
task_struct C          |
+------------------+   |
| nsproxy  ------> |---+
+------------------+
```

当 task A 调用 `unshare(CLONE_NEWNET)` 时：

```
1. copy_namespaces() 检查到有 CLONE_NEWNET 标志
2. create_new_namespaces() 分配新的 nsproxy（refcount=1）
3. 新 nsproxy 的其他字段复制旧值（共享同一批命名空间指针，各自增加引用计数）
4. 新 nsproxy 的 net_ns 指向新创建的网络命名空间
5. switch_task_namespaces(task A, new_nsproxy)
6. 旧 nsproxy 的 refcount 从 3 减为 2（B、C 仍共享旧 nsproxy）
```

### 2.4 nsproxy 的访问规则

`include/linux/nsproxy.h:69` 中注释明确规定了命名空间的访问规则：

1. 只有 `current` 任务可以修改 `tsk->nsproxy` 指针，修改时必须持有 `task_lock`。
2. 访问 `current` 自身的命名空间时无需加锁，直接解引用指针即可。
3. 访问其他任务的命名空间时，必须先调用 `task_lock(task)`，获取 `nsproxy` 指针并增加引用，然后释放锁。

### 2.5 关键辅助函数

```c
// include/linux/nsproxy.h:107
static inline void put_nsproxy(struct nsproxy *ns)
{
    if (refcount_dec_and_test(&ns->count))
        deactivate_nsproxy(ns);    // 引用归零时触发销毁
}

static inline void get_nsproxy(struct nsproxy *ns)
{
    refcount_inc(&ns->count);
}
```

`deactivate_nsproxy()`（`kernel/nsproxy.c:76`）先递减各命名空间的激活引用计数（`nsproxy_ns_active_put`），再调用 `nsproxy_free()` 逐一释放各命名空间引用：

```c
// kernel/nsproxy.c:63
static inline void nsproxy_free(struct nsproxy *ns)
{
    put_mnt_ns(ns->mnt_ns);
    put_uts_ns(ns->uts_ns);
    put_ipc_ns(ns->ipc_ns);
    put_pid_ns(ns->pid_ns_for_children);
    put_time_ns(ns->time_ns);
    put_time_ns(ns->time_ns_for_children);
    put_cgroup_ns(ns->cgroup_ns);
    put_net(ns->net_ns);           // 递减网络命名空间引用计数
    kmem_cache_free(nsproxy_cachep, ns);
}
```

### 2.6 nsset：setns 的临时命名空间集合

`struct nsset`（`include/linux/nsproxy.h:54`）是 `setns` 系统调用在安装新命名空间时使用的临时容器：

```c
// include/linux/nsproxy.h:54
struct nsset {
    unsigned flags;           // 要修改的命名空间类型标志
    struct nsproxy *nsproxy;  // 指向新分配的 nsproxy（待提交）
    struct fs_struct *fs;     // 文件系统状态（CLONE_NEWNS 时需要）
    const struct cred *cred;  // 凭证（CLONE_NEWUSER 时需要）
};
```

`nsset_cred()` 辅助函数仅在有 `CLONE_NEWUSER` 标志时才返回可写凭证指针：

```c
// include/linux/nsproxy.h:61
static inline struct cred *nsset_cred(struct nsset *set)
{
    if (set->flags & CLONE_NEWUSER)
        return (struct cred *)set->cred;
    return NULL;
}
```

---

## 3. struct net 的结构与生命周期

### 3.1 struct net 核心字段

`struct net` 是网络命名空间的顶层容器，定义于 `include/net/net_namespace.h:62`。由于其体积庞大（涵盖所有协议族的 per-net 状态），内核使用 `__randomize_layout` 属性防止结构体布局被攻击者预测：

```c
// include/net/net_namespace.h:62
struct net {
    /* 第一缓存行：经常被修改，避免放只读字段 */
    refcount_t      passive;        // 被动引用计数，归零时触发释放
    spinlock_t      rules_mod_lock;

    unsigned int    dev_base_seq;   // 设备列表版本序号（由 rtnl_mutex 保护）
    u32             ifindex;        // 下一个可用的接口索引

    spinlock_t      nsid_lock;
    atomic_t        fnhe_genid;

    struct list_head    list;       // 全局 net_namespace_list 链表节点
    struct list_head    exit_list;  // 销毁时的退出链表节点

    struct user_namespace *user_ns; // 所属用户命名空间（决定权限边界）
    struct ucounts        *ucounts; // 资源计数（防止命名空间泛滥）
    struct idr            netns_ids;// peer netns ID 映射表

    struct ns_common    ns;         // 公共命名空间头（含 inum、ops 等）

    struct net_device   *loopback_dev; // loopback 设备 (lo)

    struct sock         *rtnl;     // rtnetlink 套接字
    struct sock         *genl_sock;// genetlink 套接字

    /* per-netns 协议子系统状态 */
    struct netns_ipv4   ipv4;
    struct netns_ipv6   ipv6;
    struct netns_nf     nf;        // netfilter 状态
    struct net_generic __rcu *gen; // 动态扩展数据指针数组

    u64     net_cookie;            // 唯一标识 cookie（只写一次）
    bool    is_dying;              // 标记是否正在销毁
    ...
} __randomize_layout;
```

关键字段说明：

- `passive`（`include/net/net_namespace.h:66`）：被动引用计数，与 `ns.__ns_ref`（主动引用）不同。主动引用归零时触发 `cleanup_net()` 工作队列任务；被动引用归零时才真正释放内存。
- `user_ns`（`include/net/net_namespace.h:93`）：网络命名空间归属的用户命名空间，决定了 CAP_NET_ADMIN 等能力的有效范围。
- `gen`（`include/net/net_namespace.h:163`）：指向 `net_generic` 结构的 RCU 指针，提供动态扩展槽位，各子系统通过 `register_pernet_subsys()` 申请私有数据槽。

### 3.2 生命周期状态机

```
                  clone(CLONE_NEWNET) 或 unshare(CLONE_NEWNET)
                            |
                            v
                      copy_net_ns()
                      net/core/net_namespace.c:551
                            |
               +------------+-------------+
               |                          |
          net_alloc()              inc_net_namespaces()
          (kmem_cache)             (ucounts 检查上限)
               |
               v
          preinit_net()           <- refcount_set(&net->passive, 1)
          :402                    <- net->user_ns = user_ns
               |
               v
          setup_net()             <- 遍历 pernet_list，依次调用 ops->init()
          :436                    <- 加入 net_namespace_list
               |
               v
         [运行中的命名空间]
               |
          所有引用释放
               |
               v
          __put_net()             <- 加入 cleanup_list llist
          :747                    <- 触发 netns_wq 工作队列
               |
               v
          cleanup_net()           <- 从 net_namespace_list 删除
          :664                    <- 设置 net->is_dying = true
                                  <- 调用 ops_undo_list()（逆序调用所有 exit）
                                  <- rcu_barrier() 等待 RCU 宽限期
                                  <- 释放 ucounts、user_ns
                                  <- net_passive_dec()
               |
               v
          net_passive_dec()       <- passive 归零
          :530                    <- kfree(net->gen)
                                  <- 将 net 加入 defer_free_list
               |
               v
          net_complete_free()     <- kmem_cache_free(net_cachep, net)
          :517
```

### 3.3 全局链表与 RCU 保护

所有存活的网络命名空间都链入全局链表：

```c
// net/core/net_namespace.c:38
LIST_HEAD(net_namespace_list);
EXPORT_SYMBOL_GPL(net_namespace_list);

// 保护该链表的读写锁（嵌套在 rtnl_lock 内部）
DECLARE_RWSEM(net_rwsem);
```

遍历宏 `for_each_net()` 在持有 `net_rwsem` 读锁时使用，`for_each_net_rcu()` 在 RCU 读临界区中使用。

---

## 4. 网络命名空间创建：copy_net_ns

当用户调用 `clone(CLONE_NEWNET)` 或 `unshare(CLONE_NEWNET)` 时，内核路径如下：

```
sys_clone / sys_unshare
  -> copy_namespaces()           kernel/nsproxy.c:167
     -> create_new_namespaces()  kernel/nsproxy.c:87
        -> copy_net_ns()         net/core/net_namespace.c:551
```

`create_new_namespaces()` 按照固定顺序创建各类命名空间，网络命名空间在最后创建（`kernel/nsproxy.c:130`）：

```c
new_nsp->net_ns = copy_net_ns(flags, user_ns, tsk->nsproxy->net_ns);
```

### copy_net_ns 详解

```c
// net/core/net_namespace.c:551
struct net *copy_net_ns(u64 flags,
        struct user_namespace *user_ns, struct net *old_net)
{
    struct ucounts *ucounts;
    struct net *net;
    int rv;

    // 如果没有设置 CLONE_NEWNET，直接返回旧命名空间（增加引用计数）
    if (!(flags & CLONE_NEWNET))
        return get_net(old_net);

    // 检查并增加用户命名空间下的 net 命名空间计数
    // 防止单个 user_ns 创建过多 netns（默认上限 /proc/sys/user/max_net_namespaces）
    ucounts = inc_net_namespaces(user_ns);
    if (!ucounts)
        return ERR_PTR(-ENOSPC);

    // 从 net_cachep slab 分配 struct net（包含 net_generic）
    net = net_alloc();
    if (!net) {
        rv = -ENOMEM;
        goto dec_ucounts;
    }

    // 预初始化：设置 passive 引用计数、user_ns 指针、各种锁
    rv = preinit_net(net, user_ns);
    if (rv < 0)
        goto dec_ucounts;
    net->ucounts = ucounts;
    get_user_ns(user_ns);   // 增加 user_ns 引用计数

    // 持有 pernet_ops_rwsem 读锁，防止 pernet_operations 列表在初始化期间变动
    rv = down_read_killable(&pernet_ops_rwsem);
    if (rv < 0)
        goto put_userns;

    // 遍历 pernet_list，依次调用每个子系统的 init 回调
    rv = setup_net(net);

    up_read(&pernet_ops_rwsem);

    if (rv < 0) {
        // 初始化失败时回滚
        ns_common_free(net);
        put_user_ns(user_ns);
        net_passive_dec(net);
        dec_net_namespaces(ucounts);
        return ERR_PTR(rv);
    }
    return net;
}
```

### preinit_net：最基础的字段初始化

```c
// net/core/net_namespace.c:402
static __net_init int preinit_net(struct net *net, struct user_namespace *user_ns)
{
    int ret;

    ret = ns_common_init(net);      // 分配 inum、关联 netns_operations
    if (ret)
        return ret;

    refcount_set(&net->passive, 1); // 被动引用计数初始为 1
    ref_tracker_dir_init(&net->refcnt_tracker, 128, "net_refcnt");
    ref_tracker_dir_init(&net->notrefcnt_tracker, 128, "net_notrefcnt");

    get_random_bytes(&net->hash_mix, sizeof(u32)); // 随机 hash 盐值
    net->dev_base_seq = 1;
    net->user_ns = user_ns;         // 绑定所属用户命名空间

    idr_init(&net->netns_ids);      // 初始化 peer netns ID 映射
    spin_lock_init(&net->nsid_lock);
    mutex_init(&net->ipv4.ra_mutex);

    INIT_LIST_HEAD(&net->ptype_all);
    INIT_LIST_HEAD(&net->ptype_specific);
    preinit_net_sysctl(net);        // 初始化默认 sysctl 值（如 somaxconn=4096）
    return 0;
}
```

### setup_net：子系统回调链

```c
// net/core/net_namespace.c:436
static __net_init int setup_net(struct net *net)
{
    const struct pernet_operations *ops;
    LIST_HEAD(net_exit_list);
    int error = 0;

    // 为该 netns 分配全局唯一的 cookie（基于 ns_tree 生成 ID）
    net->net_cookie = ns_tree_gen_id(net);

    // 按注册顺序遍历 pernet_list，依次初始化各子系统
    list_for_each_entry(ops, &pernet_list, list) {
        error = ops_init(ops, net);
        if (error < 0)
            goto out_undo;
    }

    // 初始化成功后，将新命名空间加入全局链表（RCU 安全）
    down_write(&net_rwsem);
    list_add_tail_rcu(&net->list, &net_namespace_list);
    up_write(&net_rwsem);
    ns_tree_add_raw(net);   // 加入命名空间树（用于 /proc/ns 层次结构）
    return error;

out_undo:
    // 按逆序调用已成功初始化的子系统的 exit 回调
    list_add(&net->exit_list, &net_exit_list);
    ops_undo_list(&pernet_list, ops, &net_exit_list, false);
    rcu_barrier();
    return error;
}
```

### cleanup_net：销毁流程

当网络命名空间的所有主动引用归零时，`__put_net()` 被调用（`net/core/net_namespace.c:747`），它将 `net` 加入 `cleanup_list` 无锁链表，并唤醒专用工作队列线程 `netns_wq`：

```c
// net/core/net_namespace.c:747
void __put_net(struct net *net)
{
    ref_tracker_dir_exit(&net->refcnt_tracker);
    // 添加到清理链表，触发工作队列
    if (llist_add(&net->cleanup_list, &cleanup_list))
        queue_work(netns_wq, &net_cleanup_work);
}
```

`cleanup_net()` 工作函数（`net/core/net_namespace.c:664`）执行：

1. 从全局 `net_namespace_list` 删除，设置 `is_dying = true`
2. 调用 `unhash_nsid()` 清理 peer netns ID 映射
3. 调用 `ops_undo_list()` 按逆序执行所有子系统的 `pre_exit -> exit_rtnl -> exit -> free` 回调
4. `rcu_barrier()` 等待所有 RCU 回调完成
5. 释放 `ucounts`、`user_ns`、`net` 内存

---

## 5. pernet_operations：每 net 子系统初始化框架

### 5.1 接口定义

`pernet_operations` 是各网络子系统向命名空间框架注册回调的接口：

```c
// include/net/net_namespace.h（间接通过 net_namespace.c 可见）
struct pernet_operations {
    struct list_head list;
    int  (*init)(struct net *net);
    void (*pre_exit)(struct net *net);
    void (*exit)(struct net *net);
    void (*exit_rtnl)(struct net *net, struct list_head *dev_kill_list);
    void (*exit_batch)(struct list_head *net_exit_list);
    void (*exit_batch_rtnl)(struct list_head *net_exit_list,
                            struct list_head *dev_kill_list);
    unsigned int *id;
    size_t size;
};
```

- `init`：命名空间创建时调用，负责分配和初始化子系统的 per-net 私有数据
- `pre_exit`：在 RCU 宽限期之前调用，用于停止新引用的产生
- `exit_rtnl`：在 `rtnl_lock` 保护下调用，用于注销网络设备
- `exit`：普通的清理回调
- `id`/`size`：若指定，框架自动分配大小为 `size` 的私有数据并存入 `net->gen->ptr[*id]`

### 5.2 两种注册方式

```
register_pernet_subsys()     net/core/net_namespace.c:1434
  -> 插入到 pernet_list 的头部（first_device 之前）
  -> 适用于基础子系统（如路由、ARP），必须在设备之前初始化

register_pernet_device()     net/core/net_namespace.c:1480
  -> 插入到 pernet_list 尾部
  -> 适用于网络设备驱动（如 loopback）
```

```c
// net/core/net_namespace.c:1434
int register_pernet_subsys(struct pernet_operations *ops)
{
    int error;
    down_write(&pernet_ops_rwsem);
    error = register_pernet_operations(first_device, ops);
    up_write(&pernet_ops_rwsem);
    return error;
}

// net/core/net_namespace.c:1480
int register_pernet_device(struct pernet_operations *ops)
{
    int error;
    down_write(&pernet_ops_rwsem);
    error = register_pernet_operations(&pernet_list, ops);
    if (!error && (first_device == &pernet_list))
        first_device = &ops->list;
    up_write(&pernet_ops_rwsem);
    return error;
}
```

### 5.3 ops_init 内部机制

```c
// net/core/net_namespace.c:120
static int ops_init(const struct pernet_operations *ops, struct net *net)
{
    struct net_generic *ng;
    int err = -ENOMEM;
    void *data = NULL;

    if (ops->id) {
        // 若 ops 声明了 id 和 size，自动分配私有数据
        data = kzalloc(ops->size, GFP_KERNEL);
        if (!data)
            goto out;

        // 将数据指针存入 net->gen->ptr[*ops->id]
        err = net_assign_generic(net, *ops->id, data);
        if (err)
            goto cleanup;
    }
    err = 0;
    if (ops->init)
        err = ops->init(net);   // 调用子系统的实际初始化函数
    if (!err)
        return 0;
    ...
}
```

`net_assign_generic()` 在需要时会动态扩展 `net->gen` 数组，通过 RCU 替换旧指针并延迟释放：

```c
// net/core/net_namespace.c:83
// 若现有数组不够大，分配新的 net_generic，复制旧数据，RCU 替换
rcu_assign_pointer(net->gen, ng);
kfree_rcu(old_ng, s.rcu);
```

### 5.4 pernet_list 的整体结构

```
pernet_list (全局链表)
  |
  +--> net_ns_ops         (net/core/net_namespace.c:842)
  |    .init = net_ns_net_init
  |
  +--> ipv4_net_ops       (net/ipv4/af_inet.c)
  |    .init = inet_init_net
  |
  +--> tcp_sk_ops         (net/ipv4/tcp.c)
  |    .init = tcp_sk_init
  |
  +--> lo_net_ops         (net/core/dev.c)
  |    .init = loopback_net_init    <-- 创建 lo 设备
  |
  +--> ... (数十个子系统)
```

---

## 6. PID 命名空间：深度解析

PID 命名空间允许不同的进程树拥有独立的 PID 编号空间。容器内的 PID 1 进程（init）只是在宿主机中的一个普通进程。

### 6.1 struct pid_namespace 结构

```c
// include/linux/pid_namespace.h:26
struct pid_namespace {
    struct idr  idr;              // IDR（整数描述符树），存储 upid -> pid 映射
    struct rcu_head rcu;          // RCU 释放头
    unsigned int pid_allocated;   // 已分配的 PID 计数（PIDNS_ADDING 是特殊哨兵值）
    struct task_struct *child_reaper; // 该 ns 的 init 进程（接管孤儿进程）
    struct kmem_cache *pid_cachep;// per-level 的 struct pid slab 缓存
    unsigned int level;           // 嵌套深度（init_pid_ns = 0）
    int pid_max;                  // 该 ns 内的 PID 上限
    struct pid_namespace *parent; // 父 PID 命名空间
    struct user_namespace *user_ns; // 归属的用户命名空间
    struct ucounts *ucounts;      // 资源计数器
    int reboot;                   // 命名空间 reboot 时的退出信号码
    struct ns_common ns;          // 公共命名空间头
    struct work_struct work;      // 异步销毁工作队列项
} __randomize_layout;
```

关键字段：

- `idr`：使用 Linux IDR（整数描述符）机制管理 PID 到 `struct pid` 的映射，替代了旧版的 `pidmap` 位图方案，支持高效的 O(log n) 查找与分配。
- `child_reaper`：指向该命名空间的 "init" 进程。当孤儿进程（父进程先于子进程退出）出现时，它们会被重新归属（reparented）到 `child_reaper`，由其负责调用 `wait()` 回收僵尸状态。
- `pid_allocated`：跟踪命名空间内存活的 PID 数量。特殊值 `PIDNS_ADDING`（`1U << 31`）表示命名空间处于初始化阶段，第一个进程尚未完全创建。

### 6.2 init_pid_ns：初始 PID 命名空间

```c
// kernel/pid.c:72
struct pid_namespace init_pid_ns = {
    .ns = NS_COMMON_INIT(init_pid_ns),
    .idr = IDR_INIT(init_pid_ns.idr),
    .pid_allocated = PIDNS_ADDING,   // 初始化阶段的哨兵值
    .level = 0,                       // 根命名空间，深度为 0
    .child_reaper = &init_task,       // PID 1 (systemd/init) 是孤儿收割者
    .user_ns = &init_user_ns,
    .pid_max = PID_MAX_DEFAULT,       // 通常为 32768
};
EXPORT_SYMBOL_GPL(init_pid_ns);
```

### 6.3 create_pid_namespace：创建新 PID 命名空间

```c
// kernel/pid_namespace.c:76
static struct pid_namespace *create_pid_namespace(struct user_namespace *user_ns,
    struct pid_namespace *parent_pid_ns)
{
    struct pid_namespace *ns;
    unsigned int level = parent_pid_ns->level + 1;
    struct ucounts *ucounts;
    int err;

    // 安全检查：新 ns 的 user_ns 必须是父 pid_ns 的 user_ns 的子孙
    err = -EINVAL;
    if (!in_userns(parent_pid_ns->user_ns, user_ns))
        goto out;

    // 检查 PID 命名空间嵌套深度上限（MAX_PID_NS_LEVEL = 32）
    err = -ENOSPC;
    if (level > MAX_PID_NS_LEVEL)
        goto out;

    ucounts = inc_pid_namespaces(user_ns);
    if (!ucounts)
        goto out;

    err = -ENOMEM;
    ns = kmem_cache_zalloc(pid_ns_cachep, GFP_KERNEL);
    if (ns == NULL)
        goto out_dec;

    idr_init(&ns->idr);

    // 为该 level 获取（或创建）对应大小的 pid slab 缓存
    // struct pid 的大小随 level 增加（包含每个 level 的 upid 数组）
    ns->pid_cachep = create_pid_cachep(level);
    if (ns->pid_cachep == NULL)
        goto out_free_idr;

    err = ns_common_init(ns);
    if (err)
        goto out_free_idr;

    ns->pid_max = PID_MAX_LIMIT;
    err = register_pidns_sysctls(ns);   // 注册 /proc/sys/kernel/ns_last_pid 等
    if (err)
        goto out_free_inum;

    ns->level = level;
    ns->parent = get_pid_ns(parent_pid_ns);
    ns->user_ns = get_user_ns(user_ns);
    ns->ucounts = ucounts;
    ns->pid_allocated = PIDNS_ADDING;   // 标记为初始化中
    INIT_WORK(&ns->work, destroy_pid_namespace_work);

    ns_tree_add(ns);
    return ns;
    ...
}
```

### 6.4 struct pid 的多层编号机制

`struct pid` 是内核内部统一的进程标识结构，定义于 `include/linux/pid.h`：

```c
// include/linux/pid.h
struct upid {
    int nr;                    // 该 PID 命名空间中可见的 PID 值
    struct pid_namespace *ns;  // 对应的 PID 命名空间
};

struct pid {
    refcount_t count;
    unsigned int level;        // 该 pid 在多少个命名空间中有 upid
    spinlock_t lock;
    struct hlist_head tasks[PIDTYPE_MAX]; // 持有该 pid 的任务链表
    struct hlist_head inodes; // 关联的 pidfs/procfs inode
    wait_queue_head_t wait_pidfd; // 等待该 pid 的文件描述符
    struct rcu_head rcu;
    struct upid numbers[];    // 变长数组，每个命名空间层级一个 upid
                               // numbers[0] 对应最深层（创建 pid 的 ns）
                               // numbers[level] 对应 init_pid_ns
};
```

PID 多层编号示例：

```
命名空间层次:
  init_pid_ns (level=0)
    +-- container_pid_ns (level=1)

容器内进程在 init_pid_ns 中的 PID = 1234
容器内进程在 container_pid_ns 中的 PID = 7

struct pid:
  .level = 1
  .numbers[0] = { .nr = 7,    .ns = container_pid_ns }
  .numbers[1] = { .nr = 1234, .ns = init_pid_ns      }

宿主机看到 PID 1234，容器内看到 PID 7。
```

### 6.5 僵尸进程处理与 zap_pid_ns_processes

当 PID 命名空间的 init 进程（child_reaper）退出时，整个命名空间必须被销毁。内核通过 `zap_pid_ns_processes()`（`kernel/pid_namespace.c:192`）完成这个过程：

```c
// kernel/pid_namespace.c:192
void zap_pid_ns_processes(struct pid_namespace *pid_ns)
{
    int nr;
    int rc;
    struct task_struct *task, *me = current;
    int init_pids = thread_group_leader(me) ? 1 : 2;
    struct pid *pid;

    // 1. 禁止再向该 pid_ns 分配新 PID
    disable_pid_allocation(pid_ns);

    // 2. 忽略 SIGCHLD，让已终止的子进程自动被回收（变为 EXIT_DEAD）
    //    这避免了 init 进程收到大量 SIGCHLD 而阻塞
    spin_lock_irq(&me->sighand->siglock);
    me->sighand->action[SIGCHLD - 1].sa.sa_handler = SIG_IGN;
    spin_unlock_irq(&me->sighand->siglock);

    // 3. 向该命名空间内所有剩余进程发送 SIGKILL
    rcu_read_lock();
    read_lock(&tasklist_lock);
    nr = 2;
    idr_for_each_entry_continue(&pid_ns->idr, pid, nr) {
        task = pid_task(pid, PIDTYPE_PID);
        if (task && !__fatal_signal_pending(task))
            group_send_sig_info(SIGKILL, SEND_SIG_PRIV, task, PIDTYPE_MAX);
    }
    read_unlock(&tasklist_lock);
    rcu_read_unlock();

    // 4. 等待所有子进程退出（kernel_wait4 循环）
    do {
        clear_thread_flag(TIF_SIGPENDING);
        clear_thread_flag(TIF_NOTIFY_SIGNAL);
        rc = kernel_wait4(-1, NULL, __WALL, NULL);
    } while (rc != -ECHILD);

    // 5. 等待 EXIT_ZOMBIE 进程（父进程在命名空间外部的情况）
    //    这些进程会被重新归属给 pid_ns->child_reaper，并因为
    //    SIG_IGN(SIGCHLD) 而自动变为 EXIT_DEAD
    for (;;) {
        set_current_state(TASK_INTERRUPTIBLE);
        if (pid_ns->pid_allocated == init_pids)
            break;
        schedule();       // 睡眠等待 free_pid() 唤醒
    }
    __set_current_state(TASK_RUNNING);
    ...
}
```

`free_pid()`（`kernel/pid.c:131`）在最后一个进程的 PID 被释放时，如果 `pid_allocated` 降到等于 `init_pids`，就会调用 `wake_up_process(ns->child_reaper)` 唤醒等待在 `zap_pid_ns_processes()` 中的 init 进程，使整个命名空间销毁流程得以继续。

### 6.6 PID 命名空间与 reboot

PID 命名空间支持内部 reboot 语义（`kernel/pid_namespace.c:319`）：

```c
// kernel/pid_namespace.c:319
int reboot_pid_ns(struct pid_namespace *pid_ns, int cmd)
{
    if (pid_ns == &init_pid_ns)
        return 0;    // 不允许容器 reboot 真正重启系统

    switch (cmd) {
    case LINUX_REBOOT_CMD_RESTART2:
    case LINUX_REBOOT_CMD_RESTART:
        pid_ns->reboot = SIGHUP;   // 容器 reboot 转换为向 init 发 SIGHUP
        break;
    case LINUX_REBOOT_CMD_POWER_OFF:
    case LINUX_REBOOT_CMD_HALT:
        pid_ns->reboot = SIGINT;   // 容器 halt/poweroff 转换为 SIGINT
        break;
    default:
        return -EINVAL;
    }

    read_lock(&tasklist_lock);
    send_sig(SIGKILL, pid_ns->child_reaper, 1);
    read_unlock(&tasklist_lock);

    do_exit(0);    // 调用者（容器的 init 进程）退出
    return 0;
}
```

容器内调用 `reboot()` 系统调用不会真正重启主机，而是向该 PID 命名空间的 init 进程发送 SIGKILL，并在 `zap_pid_ns_processes()` 结束后将 `pid_ns->reboot` 信号传递给父命名空间中的 init 进程，通知其容器已"重启"。

### 6.7 pidns_is_ancestor：祖先关系判断

```c
// kernel/pid_namespace.c:389
bool pidns_is_ancestor(struct pid_namespace *child,
                       struct pid_namespace *ancestor)
{
    struct pid_namespace *ns;

    if (child->level < ancestor->level)
        return false;
    // 从 child 向上遍历，直到 level 与 ancestor 相同
    for (ns = child; ns->level > ancestor->level; ns = ns->parent)
        ;
    return ns == ancestor;
}
```

`pidns_install()`（`setns` 的 PID ns 安装函数）使用此函数限制只能进入"当前活跃 PID ns 或其子孙 ns"，防止进程通过 `setns` 逃离自己的 PID 命名空间。

---

## 7. Mount 命名空间：vfsmount 与 mount 结构体

Mount 命名空间（CLONE_NEWNS，最早于 Linux 2.4.19 引入，也是第一种命名空间）控制进程能看到的文件系统挂载树。

### 7.1 struct vfsmount：公开的挂载视图

```c
// include/linux/mount.h:58
struct vfsmount {
    struct dentry    *mnt_root;   // 挂载树的根 dentry
    struct super_block *mnt_sb;   // 对应的超级块（文件系统实例）
    int              mnt_flags;   // MNT_NOSUID、MNT_NODEV、MNT_READONLY 等
    struct mnt_idmap *mnt_idmap;  // ID 映射（用于 idmapped mount，Linux 5.12+）
} __randomize_layout;
```

`vfsmount` 是公开暴露给各子系统的简洁视图，通过 `real_mount()` 宏（`fs/mount.h:114`）可以从 `vfsmount` 获取完整的内核内部 `mount` 结构：

```c
// fs/mount.h:114
static inline struct mount *real_mount(struct vfsmount *mnt)
{
    return container_of(mnt, struct mount, mnt);
}
```

### 7.2 struct mount：内核内部的完整挂载对象

```c
// fs/mount.h:45
struct mount {
    struct hlist_node mnt_hash;       // 全局挂载哈希表节点（mount_hashtable）
    struct mount *mnt_parent;         // 父挂载点（形成挂载树）
    struct dentry *mnt_mountpoint;    // 父文件系统中的挂载点 dentry
    struct vfsmount mnt;              // 嵌入的 vfsmount（公开视图）
    union {
        struct rb_node mnt_node;      // 在所属 mnt_namespace->mounts 红黑树中的节点
        struct rcu_head mnt_rcu;
        struct llist_node mnt_llist;
    };
#ifdef CONFIG_SMP
    struct mnt_pcp __percpu *mnt_pcp; // per-CPU 引用计数（避免缓存行争用）
#else
    int mnt_count;
    int mnt_writers;
#endif
    struct list_head mnt_mounts;      // 子挂载链表（该挂载点下的所有子挂载）
    struct list_head mnt_child;       // 在父挂载的 mnt_mounts 中的节点
    const char *mnt_devname;          // 设备名称（如 "/dev/sda1"）
    struct list_head mnt_expire;      // 超时自动卸载链表节点
    struct list_head mnt_share;       // 共享挂载的循环链表（peer group）
    struct hlist_head mnt_slave_list; // 从属挂载链表
    struct hlist_node mnt_slave;      // 在主挂载的 slave_list 中的节点
    struct mount *mnt_master;         // 主挂载（从属挂载指向其主挂载）
    struct mnt_namespace *mnt_ns;     // 所属的挂载命名空间
    struct mountpoint *mnt_mp;        // 指向 mountpoint 对象
    int mnt_t_flags;                  // T_SHARED、T_UNBINDABLE 等传播标志
    int mnt_id;                       // 挂载 ID（在 /proc/self/mountinfo 中可见）
    u64 mnt_id_unique;                // 重启前唯一的挂载 ID
    int mnt_group_id;                 // peer group ID（用于共享挂载）
    ...
} __randomize_layout;
```

挂载传播标志（`fs/mount.h:97`）：

```c
enum {
    T_SHARED      = 1,  // 共享挂载：挂载/卸载事件在 peer group 内传播
    T_UNBINDABLE  = 2,  // 不可绑定挂载：不能被 bind mount 到其他位置
    T_MARKED      = 4,  // 内部标记（propagate_* 函数使用）
    T_UMOUNT_CANDIDATE = 8, // propagate_umount 候选
};
```

### 7.3 struct mnt_namespace

```c
// fs/mount.h:11
struct mnt_namespace {
    struct ns_common    ns;           // 公共命名空间头
    struct mount       *root;         // 该命名空间的根挂载
    struct {
        struct rb_root  mounts;       // 该 ns 中所有挂载的红黑树（按 ID 排序）
        struct rb_node *mnt_last_node; // 红黑树最右节点（最大 ID）
        struct rb_node *mnt_first_node;// 红黑树最左节点（最小 ID）
    };
    struct user_namespace *user_ns;   // 归属的用户命名空间
    struct ucounts        *ucounts;   // 资源计数器
    wait_queue_head_t     poll;       // 等待队列（/proc/mounts 的 poll 支持）
    u64                   seq_origin; // 源命名空间的序列号（COW 后标记差异）
    u64                   event;      // 挂载事件版本号
    unsigned int          nr_mounts;  // 该命名空间中的挂载数量
    unsigned int          pending_mounts; // 待处理的挂载操作数
    refcount_t            passive;    // 被动引用计数
    bool                  is_anon;    // 是否是匿名命名空间（listmount/statmount 使用）
} __randomize_layout;
```

挂载数量限制通过 `sysctl_mount_max`（`fs/namespace.c:42`）控制，默认 100000：

```c
// fs/namespace.c:42
static unsigned int sysctl_mount_max __read_mostly = 100000;
```

### 7.4 copy_mnt_ns：挂载命名空间复制

```c
// fs/namespace.c:4230
__latent_entropy
struct mnt_namespace *copy_mnt_ns(u64 flags, struct mnt_namespace *ns,
        struct user_namespace *user_ns, struct fs_struct *new_fs)
{
    struct mnt_namespace *new_ns;
    struct mount *old, *new;
    int copy_flags;

    BUG_ON(!ns);

    // 若未设置 CLONE_NEWNS，直接共享（增加引用计数）
    if (likely(!(flags & CLONE_NEWNS))) {
        get_mnt_ns(ns);
        return ns;
    }

    old = ns->root;

    new_ns = alloc_mnt_ns(user_ns, false);
    if (IS_ERR(new_ns))
        return new_ns;

    guard(namespace_excl)();    // 持有 namespace_sem 写锁

    // 第一步：深度复制挂载树拓扑结构
    copy_flags = CL_COPY_UNBINDABLE | CL_EXPIRE;
    // 若 user_ns 不同（非特权用户的新挂载 ns），将所有挂载设为从属（slave）模式
    // 防止非特权用户的挂载事件传播回宿主机
    if (user_ns != ns->user_ns)
        copy_flags |= CL_SLAVE;
    new = copy_tree(old, old->mnt.mnt_root, copy_flags);
    if (IS_ERR(new)) {
        emptied_ns = new_ns;
        return ERR_CAST(new);
    }
    if (user_ns != ns->user_ns) {
        guard(mount_writer)();
        lock_mnt_tree(new);    // 加锁整个挂载树（防止写入）
    }
    new_ns->root = new;

    // 第二步：将所有新挂载的 mnt_ns 指向新命名空间
    // 并更新 tsk->fs 的 root/pwd 指针指向新挂载树中的对应项
    ...
    return new_ns;
}
```

关键设计：当非特权用户（通过 `CLONE_NEWUSER` 后再 `CLONE_NEWNS`）创建挂载命名空间时，新命名空间中的所有挂载都被设置为从属（slave）模式。这意味着：宿主机挂载事件会传播到容器内，但容器内的挂载事件不会传播回宿主机。这是容器安全隔离的重要机制。

### 7.5 挂载传播模式

```
MS_SHARED（共享挂载）：
  新挂载/卸载事件在 peer group 内的所有成员间传播
  使用场景：宿主机挂载点同步到容器

MS_SLAVE（从属挂载）：
  只接收来自 master 的传播事件，不向外传播
  使用场景：容器挂载不影响宿主机

MS_PRIVATE（私有挂载）：
  完全隔离，不参与任何传播
  使用场景：完全隔离的临时挂载点

MS_UNBINDABLE（不可绑定挂载）：
  私有挂载的扩展，还不能被 bind mount
  使用场景：防止挂载树被意外复制

mnt_t_flags 枚举（fs/mount.h:97）存储每个挂载的传播模式。
```

### 7.6 全局挂载哈希表

```c
// fs/namespace.c:80
static struct hlist_head *mount_hashtable __ro_after_init;    // (vfsmount, dentry) -> mount
static struct hlist_head *mountpoint_hashtable __ro_after_init; // dentry -> mountpoint
static struct kmem_cache *mnt_cache __ro_after_init;          // mount 对象的 slab 缓存
```

`mount_hashtable` 是按 `(父 vfsmount, 挂载点 dentry)` 哈希的表，用于路径解析时快速找到覆盖在某个 dentry 上的挂载（`__lookup_mnt()`）。`seqlock mount_lock`（`fs/namespace.c:127`）保护这个哈希表，使用序列锁允许无锁读取。

---

## 8. 用户命名空间：struct user_namespace 与 uid/gid 映射

### 8.1 struct user_namespace 核心字段

```c
// include/linux/user_namespace.h:76
struct user_namespace {
    struct uid_gid_map  uid_map;    // UID 映射表（最多 340 个 extent）
    struct uid_gid_map  gid_map;    // GID 映射表
    struct uid_gid_map  projid_map; // 项目 ID 映射表（用于配额）

    struct user_namespace *parent;  // 父命名空间指针（形成树状结构）
    int                   level;    // 嵌套深度（最大 32）
    kuid_t                owner;    // 创建者在内核中的 UID（来自父 ns）
    kgid_t                group;    // 创建者在内核中的 GID
    struct ns_common      ns;       // 公共头部（含引用计数）
    unsigned long         flags;    // USERNS_SETGROUPS_ALLOWED 等标志

    bool    parent_could_setfcap;   // 创建时父 ns 是否有 CAP_SETFCAP
                                    // 影响文件 capability 的继承行为

    struct ucounts *ucounts;        // 资源计数器
    long ucount_max[UCOUNT_COUNTS]; // 各类型命名空间数量上限
    long rlimit_max[UCOUNT_RLIMIT_COUNTS]; // rlimit 上限
} __randomize_layout;
```

### 8.2 uid_gid_map 的存储结构

`uid_gid_map` 使用 `uid_gid_extent` 数组记录映射关系：

```c
// include/linux/user_namespace.h:19
struct uid_gid_extent {
    u32 first;        // 命名空间内的起始 UID/GID
    u32 lower_first;  // 父命名空间（或内核空间）中的起始 UID/GID
    u32 count;        // 映射的连续 ID 数量
};

// include/linux/user_namespace.h:25
struct uid_gid_map { /* 64 字节，恰好一个缓存行 */
    union {
        struct {
            // 少于等于 5 个 extent 时使用内联数组（无需额外分配）
            struct uid_gid_extent extent[UID_GID_MAP_MAX_BASE_EXTENTS]; // 5
            u32 nr_extents;
        };
        struct {
            // 超过 5 个 extent 时切换为动态分配的有序数组（支持二分查找）
            struct uid_gid_extent *forward;  // 按 first 排序，用于 down 映射
            struct uid_gid_extent *reverse;  // 按 lower_first 排序，用于 up 映射
        };
    };
};
```

最大 extent 数量：

```c
// include/linux/user_namespace.h:16
#define UID_GID_MAP_MAX_BASE_EXTENTS 5    // 内联模式上限
#define UID_GID_MAP_MAX_EXTENTS      340  // 动态模式上限
```

### 8.3 UID 映射的双向查找

内核维护两个方向的映射：

**向下映射（namespace -> kernel）**：`make_kuid()` / `map_id_down()`

```c
// kernel/user_namespace.c:422
kuid_t make_kuid(struct user_namespace *ns, uid_t uid)
{
    // 在 uid_map 中找到包含 uid 的 extent
    // 转换公式：kuid = lower_first + (uid - first)
    return KUIDT_INIT(map_id_down(&ns->uid_map, uid));
}
```

**向上映射（kernel -> namespace）**：`from_kuid()` / `map_id_up()`

```c
// kernel/user_namespace.c:441
uid_t from_kuid(struct user_namespace *targ, kuid_t kuid)
{
    // 在 uid_map 中找到包含 kuid 的 extent
    // 转换公式：uid = first + (kuid - lower_first)
    return map_id_up(&targ->uid_map, __kuid_val(kuid));
}
```

当映射不存在时，`make_kuid()` 返回 `INVALID_UID`（`(uid_t)-1`），内核拒绝该操作。

**映射查找算法**：

- `nr_extents <= 5`：线性扫描内联数组（`map_id_range_down_base` / `map_id_range_up_base`）
- `nr_extents > 5`：在有序的 `forward`/`reverse` 数组上执行二分查找（使用内核 `bsearch()` 函数，`kernel/user_namespace.c:281`）

映射示例（写入 `/proc/<pid>/uid_map`）：

```
# 将容器内 UID 0..999 映射到宿主机 UID 100000..100999
# 格式：<ns内起始> <宿主机起始> <数量>
0  100000  1000

# extent 结构：
# extent[0] = { .first=0, .lower_first=100000, .count=1000 }
# make_kuid(ns, 0)   -> kuid_t(100000)
# make_kuid(ns, 999) -> kuid_t(100999)
# from_kuid(ns, kuid_t(100500)) -> 500
```

### 8.4 创建用户命名空间：create_user_ns

```c
// kernel/user_namespace.c:83
int create_user_ns(struct cred *new)
{
    struct user_namespace *ns, *parent_ns = new->user_ns;
    kuid_t owner = new->euid;
    kgid_t group = new->egid;
    struct ucounts *ucounts;
    int ret, i;

    // 检查嵌套深度限制（最大 32 层）
    ret = -ENOSPC;
    if (parent_ns->level > 32)
        goto fail;

    // 增加父 ns 下的 user_ns 计数
    ucounts = inc_user_namespaces(parent_ns, owner);
    if (!ucounts)
        goto fail;

    // 安全检查：创建者不能处于 chroot 状态
    ret = -EPERM;
    if (current_chrooted())
        goto fail_dec;

    // 确保创建者的 euid/egid 在父 ns 中有映射
    if (!kuid_has_mapping(parent_ns, owner) ||
        !kgid_has_mapping(parent_ns, group))
        goto fail_dec;

    ret = security_create_user_ns(new);
    if (ret < 0)
        goto fail_dec;

    // 从 slab 缓存分配 user_namespace 对象
    ret = -ENOMEM;
    ns = kmem_cache_zalloc(user_ns_cachep, GFP_KERNEL);
    if (!ns)
        goto fail_dec;

    // 记录父 ns 创建时是否具有 CAP_SETFCAP（影响文件 capability 行为）
    ns->parent_could_setfcap = cap_raised(new->cap_effective, CAP_SETFCAP);

    ret = ns_common_init(ns);
    if (ret)
        goto fail_free;

    ns->parent = parent_ns;           // 建立父子关系
    ns->level = parent_ns->level + 1; // 嵌套层级递增
    ns->owner = owner;
    ns->group = group;

    // 继承父 ns 的 USERNS_SETGROUPS_ALLOWED 标志
    mutex_lock(&userns_state_mutex);
    ns->flags = parent_ns->flags;
    mutex_unlock(&userns_state_mutex);

    // 新 user_ns 的创建者在新 ns 中获得完整的 capability 集合
    set_cred_user_ns(new, ns);
    ns_tree_add(ns);                  // 加入命名空间树
    return 0;
    ...
}
```

### 8.5 set_cred_user_ns：新 ns 中的特权提升

```c
// kernel/user_namespace.c:44
static void set_cred_user_ns(struct cred *cred, struct user_namespace *user_ns)
{
    cred->securebits = SECUREBITS_DEFAULT;
    cred->cap_inheritable = CAP_EMPTY_SET;
    cred->cap_permitted   = CAP_FULL_SET;  // 新 ns 中拥有全部许可 capability
    cred->cap_effective   = CAP_FULL_SET;  // 新 ns 中拥有全部有效 capability
    cred->cap_ambient     = CAP_EMPTY_SET;
    cred->cap_bset        = CAP_FULL_SET;
    cred->user_ns = user_ns;
}
```

这一机制使得非特权用户可以在自己创建的用户命名空间中成为"root"，但该 root 的能力被限定在用户命名空间的范围内。

### 8.6 user_ns 的释放：free_user_ns

```c
// kernel/user_namespace.c:197
static void free_user_ns(struct work_struct *work)
{
    struct user_namespace *parent, *ns =
        container_of(work, struct user_namespace, work);

    do {
        struct ucounts *ucounts = ns->ucounts;
        parent = ns->parent;
        ns_tree_remove(ns);
        // 释放动态分配的 extent 数组
        if (ns->gid_map.nr_extents > UID_GID_MAP_MAX_BASE_EXTENTS) {
            kfree(ns->gid_map.forward);
            kfree(ns->gid_map.reverse);
        }
        if (ns->uid_map.nr_extents > UID_GID_MAP_MAX_BASE_EXTENTS) {
            kfree(ns->uid_map.forward);
            kfree(ns->uid_map.reverse);
        }
        retire_userns_sysctls(ns);
        key_free_user_ns(ns);
        ns_common_free(ns);
        kfree_rcu(ns, ns.ns_rcu);   // RCU 延迟释放
        dec_user_namespaces(ucounts);
        ns = parent;
    } while (ns_ref_put(parent));  // 沿父链逐级递减引用计数
}
```

---

## 9. UTS 命名空间

UTS（UNIX Time-sharing System）命名空间隔离主机名（hostname）和 NIS 域名（domainname），使容器可以拥有独立的主机名而不影响宿主机。

### 9.1 struct uts_namespace 结构

```c
// include/linux/uts_namespace.h:11
struct uts_namespace {
    struct new_utsname name;      // 包含 6 个字段的 UTS 信息结构
    struct user_namespace *user_ns; // 归属的用户命名空间
    struct ucounts *ucounts;      // 资源计数器
    struct ns_common ns;          // 公共命名空间头
} __randomize_layout;
```

`struct new_utsname`（`include/uapi/linux/utsname.h`）包含：

```c
// include/uapi/linux/utsname.h
struct new_utsname {
    char sysname[65];     // "Linux"
    char nodename[65];    // 主机名（hostname）
    char release[65];     // 内核版本（如 "6.8.0"）
    char version[65];     // 内核构建版本
    char machine[65];     // CPU 架构（如 "x86_64"）
    char domainname[65];  // NIS 域名
};
```

### 9.2 访问 UTS 信息

通过 `utsname()` 宏获取当前进程的 UTS 信息：

```c
// include/linux/utsname.h:29
static inline struct new_utsname *utsname(void)
{
    return &current->nsproxy->uts_ns->name;
}
```

`sethostname(2)` 系统调用实际上修改的是 `current->nsproxy->uts_ns->name.nodename`，在容器内只影响该命名空间，不影响宿主机。

### 9.3 UTS 命名空间的创建

```c
// kernel/utsname.c（copy_utsname 实现）
struct uts_namespace *copy_utsname(u64 flags,
    struct user_namespace *user_ns, struct uts_namespace *old_ns)
{
    struct uts_namespace *new_ns;

    // 没有 CLONE_NEWUTS 标志时直接共享
    if (!(flags & CLONE_NEWUTS)) {
        get_uts_ns(old_ns);
        return old_ns;
    }

    // 分配新的 UTS 命名空间并深拷贝 new_utsname 结构
    new_ns = clone_uts_ns(user_ns, old_ns);
    return new_ns;
}
```

UTS 命名空间的修改由 `uts_sem` 读写信号量（`include/linux/utsname.h:39`）保护，写操作（如 `sethostname`）持有写锁，读操作（如 `uname(2)`）持有读锁。

---

## 10. IPC 命名空间

IPC 命名空间隔离 System V IPC 对象（消息队列、共享内存、信号量）和 POSIX 消息队列，使容器间的 IPC 资源完全独立。

### 10.1 struct ipc_namespace 结构

```c
// include/linux/ipc_namespace.h:31
struct ipc_namespace {
    struct ipc_ids  ids[3];         // ids[0]=信号量, ids[1]=消息队列, ids[2]=共享内存

    // System V 信号量参数
    int     sem_ctls[4];            // SEMMSL, SEMMNS, SEMOPM, SEMMNI
    int     used_sems;

    // System V 消息队列参数
    unsigned int msg_ctlmax;        // 单条消息最大字节数
    unsigned int msg_ctlmnb;        // 单个队列最大字节数
    unsigned int msg_ctlmni;        // 最大消息队列数量
    struct percpu_counter percpu_msg_bytes;
    struct percpu_counter percpu_msg_hdrs;

    // System V 共享内存参数
    size_t  shm_ctlmax;             // 单个共享内存段最大字节数
    size_t  shm_ctlall;             // 所有共享内存段总字节上限
    unsigned long shm_tot;          // 当前共享内存页数
    int     shm_ctlmni;             // 最大共享内存段数量
    int     shm_rmid_forced;        // 是否强制 IPC_RMID

    // POSIX 消息队列
    struct vfsmount *mq_mnt;        // mqueuefs 的内部挂载点
    unsigned int mq_queues_count;   // 当前队列数量
    unsigned int mq_queues_max;     // 最大队列数量上限
    unsigned int mq_msg_max;        // 队列中消息数量上限
    unsigned int mq_msgsize_max;    // 单条消息大小上限
    ...

    struct user_namespace *user_ns; // 归属的用户命名空间
    struct ucounts *ucounts;        // 资源计数器
    struct ns_common ns;            // 公共命名空间头
} __randomize_layout;
```

`ids[3]` 数组中每个 `struct ipc_ids` 内含一个 `struct idr` 和 RCU 保护的哈希表（`rhashtable key_ht`），提供 O(1) 的 key -> IPC 对象查找。

### 10.2 IPC 命名空间的约束

```c
// kernel/nsproxy.c:191
// CLONE_NEWIPC 与 CLONE_SYSVSEM 不能同时使用
if ((flags & (CLONE_NEWIPC | CLONE_SYSVSEM)) ==
        (CLONE_NEWIPC | CLONE_SYSVSEM))
    return -EINVAL;
```

这是因为 `CLONE_SYSVSEM` 表示与父进程共享 SysV 信号量 undo 列表（undolist），而 `CLONE_NEWIPC` 会切换到新的 IPC 命名空间，两者语义冲突：新命名空间中的信号量 undolist 来自父进程的旧命名空间，数据无法访问，因此内核直接拒绝这个组合。

### 10.3 POSIX 消息队列与 mqueuefs

每个 IPC 命名空间都会在内部挂载一个 `mqueuefs` 实例（`ipc_ns->mq_mnt`）。这是一个伪文件系统，POSIX 消息队列对象以文件形式存在其中。每创建一个新的 IPC 命名空间，就会有一个新的 `mqueuefs` 内部挂载点被创建（`ipc/mqueue.c:mq_init_ns()`）。

---

## 11. Time 命名空间

Time 命名空间（Linux 5.6 引入，`CLONE_NEWTIME`）允许每个命名空间拥有独立的单调时钟（CLOCK_MONOTONIC）和启动时间（CLOCK_BOOTTIME）偏移量。这使得容器可以拥有"独立的开机时间"，对于检查点/恢复（checkpoint/restore）场景尤为重要。

### 11.1 struct time_namespace 结构

```c
// include/linux/time_namespace.h:23
struct time_namespace {
    struct user_namespace    *user_ns;       // 归属的用户命名空间
    struct ucounts           *ucounts;       // 资源计数器
    struct ns_common         ns;             // 公共命名空间头
    struct timens_offsets    offsets;        // 时钟偏移量
    struct page             *vvar_page;      // VDSO 数据页（vvar 映射）
    bool                     frozen_offsets; // 偏移量是否已被冻结（有进程加入后不可修改）
} __randomize_layout;
```

`timens_offsets` 结构存储两个时钟的偏移量：

```c
// include/linux/time_namespace.h:18
struct timens_offsets {
    struct timespec64 monotonic; // CLOCK_MONOTONIC 相对于系统单调时钟的偏移
    struct timespec64 boottime;  // CLOCK_BOOTTIME 相对于系统启动时间的偏移
};
```

### 11.2 vvar_page：VDSO 的时间命名空间支持

时间命名空间的核心性能优化是 `vvar_page`。VDSO（Virtual Dynamic Shared Object）允许用户空间直接读取时钟而不陷入内核。当进程处于非 init_time_ns 的时间命名空间时，内核会为该命名空间分配一个专用的 vvar 数据页：

```c
// kernel/time/namespace.c:96
ns->vvar_page = alloc_page(GFP_KERNEL_ACCOUNT | __GFP_ZERO);
```

这个页面被映射到进程的用户空间地址，VDSO 代码读取此页中的时钟数据并加上 `timens_offsets` 中的偏移，从而在用户空间完成时间偏移的计算，无需陷入内核。

### 11.3 copy_time_ns：Time 命名空间的 COW 语义

```c
// kernel/time/namespace.c:132
struct time_namespace *copy_time_ns(u64 flags,
    struct user_namespace *user_ns, struct time_namespace *old_ns)
{
    if (!(flags & CLONE_NEWTIME))
        return get_time_ns(old_ns);

    // 创建新的时间命名空间（初始偏移量为 0，继承父 ns 的时钟）
    return clone_time_ns(user_ns, old_ns);
}
```

Time 命名空间有一个独特的延迟提交机制：`nsproxy` 中同时存在 `time_ns` 和 `time_ns_for_children`。创建新 Time 命名空间时，只有 `time_ns_for_children` 被更新；只有当该命名空间内的第一个进程通过 `exec` 执行新程序时（`exec_task_namespaces()`），才正式提交（`timens_commit()`），并将当前的时间偏移量写入 vvar_page。

### 11.4 时间偏移的内核路径

用户空间调用 `clock_gettime(CLOCK_MONOTONIC)` 时，如果进程处于非 init_time_ns：

```c
// include/linux/time_namespace.h:74
static inline void timens_add_monotonic(struct timespec64 *ts)
{
    struct timens_offsets *ns_offsets = &current->nsproxy->time_ns->offsets;
    *ts = timespec64_add(*ts, ns_offsets->monotonic);
}
```

VDSO 路径下，直接在用户空间通过映射的 vvar_page 完成偏移计算，不陷入内核，延迟极低。内核路径（慢路径）则通过 `do_timens_ktime_to_host()` 处理。

---

## 12. capability 在 user_ns 中的语义变化

### 12.1 能力检查的 user_ns 感知

Linux 内核的能力检查函数 `capable()` 和 `ns_capable()` 是理解用户命名空间特权的核心：

```
capable(CAP_X)
  -> security_capable(current_cred(), &init_user_ns, CAP_X)
  -> 仅在进程的 capability 对 init_user_ns 有效时返回 true
  -> 即全局特权，容器内通常为 false

ns_capable(ns->user_ns, CAP_X)
  -> 检查进程的 capability 是否对 ns->user_ns 有效
  -> 进程的 user_ns 必须是 ns->user_ns 或其祖先
  -> 容器内进程对其自己的 user_ns 及子 ns 有特权
```

实际判断规则：

```
进程 P 对目标 user_namespace T 具有 capability C，当且仅当：
  1. P 的 user_ns 等于 T，且 P 的 cap_effective 中 C 位置位；或
  2. P 的 user_ns 是 T 的祖先，且 P 在其 user_ns 中具有 C；且
     T 由 P 的 user_ns 创建（即 T 的 owner 在 P 的 user_ns 中有映射）
```

### 12.2 网络命名空间操作的能力要求

网络命名空间的创建需要满足以下条件之一：

- 进程在 `init_user_ns` 中具有 `CAP_NET_ADMIN`（全局 root）
- 进程拥有自己的用户命名空间（即非特权用户 `unshare(CLONE_NEWUSER | CLONE_NEWNET)`）

在容器内部，`CAP_NET_ADMIN` 允许：

- 修改网络接口（`ip link set`）
- 配置路由表（`ip route add`）
- 配置 iptables/nftables 规则
- 绑定特权端口（`<1024`，需配合 `CAP_NET_BIND_SERVICE`）

但这些能力的作用域被限制在该用户命名空间拥有的网络命名空间中：

```c
// 典型的能力检查模式
// 检查是否对 dev 所在 netns 的 user_ns 具有 CAP_NET_ADMIN
if (!ns_capable(dev_net(dev)->user_ns, CAP_NET_ADMIN))
    return -EPERM;
```

### 12.3 ucount：防止命名空间资源耗尽

用户命名空间通过 `ucounts` 机制限制每个用户可以创建的各类命名空间数量：

```c
// include/linux/user_namespace.h:44
enum ucount_type {
    UCOUNT_USER_NAMESPACES,   // /proc/sys/user/max_user_namespaces
    UCOUNT_PID_NAMESPACES,    // /proc/sys/user/max_pid_namespaces
    UCOUNT_UTS_NAMESPACES,    // /proc/sys/user/max_uts_namespaces
    UCOUNT_IPC_NAMESPACES,    // /proc/sys/user/max_ipc_namespaces
    UCOUNT_NET_NAMESPACES,    // /proc/sys/user/max_net_namespaces
    UCOUNT_MNT_NAMESPACES,    // /proc/sys/user/max_mnt_namespaces
    UCOUNT_CGROUP_NAMESPACES, // /proc/sys/user/max_cgroup_namespaces
    UCOUNT_TIME_NAMESPACES,   // /proc/sys/user/max_time_namespaces
    UCOUNT_INOTIFY_INSTANCES,
    UCOUNT_INOTIFY_WATCHES,
    UCOUNT_FANOTIFY_GROUPS,
    UCOUNT_FANOTIFY_MARKS,
    UCOUNT_COUNTS,
};
```

`inc_ucount()` 会沿着 user_ns 父子链逐级递增计数，任何一级超限都会返回 `NULL` 导致创建失败（`-ENOSPC`）。

### 12.4 能力的继承规则

```
父进程在 user_ns_A 中具有 cap_effective = {CAP_NET_ADMIN}
  fork() / clone()
    -> 子进程继承相同的 cap_effective 集合
    -> 若子进程 execve() 一个 setuid-root 程序：
       在 user_ns_A 范围内有效，对 init_user_ns 无效

非特权用户 unshare(CLONE_NEWUSER)
  -> create_user_ns()
  -> set_cred_user_ns(): cap_effective = CAP_FULL_SET
     但 "有效" 仅对新创建的 user_ns 及其子孙成立
  -> 若想在新 user_ns 中有 CAP_NET_ADMIN：
     需要先写入 uid_map / gid_map，建立 UID 映射
```

---

## 13. 命名空间嵌套关系：parent/child 树结构

### 13.1 用户命名空间的树形层次

用户命名空间形成一棵树，根节点是 `init_user_ns`：

```
init_user_ns (level=0)
  |
  +-- user_ns_A (level=1)  由非特权用户 alice(uid=1000) 创建
  |     uid_map: [ns:0 -> kernel:1000]
  |     owner: kuid_t(1000)
  |     |
  |     +-- user_ns_A1 (level=2)  由 A 中的"root"(kuid=1000) 创建
  |
  +-- user_ns_B (level=1)  由非特权用户 bob(uid=2000) 创建
        uid_map: [ns:0 -> kernel:2000]
        owner: kuid_t(2000)
```

每个 `user_namespace` 的 `parent` 字段指向父节点（`include/linux/user_namespace.h:80`），`level` 记录深度，最大允许 32 层（`kernel/user_namespace.c:92`）。

### 13.2 PID 命名空间的嵌套

PID 命名空间同样形成树状结构（最大 32 层，`MAX_PID_NS_LEVEL`）：

```
init_pid_ns (level=0)
  child_reaper = init_task (PID 1 in this ns)
  |
  +-- container_pid_ns (level=1)
  |     child_reaper = container_init (PID 1 in container)
  |     在 init_pid_ns 中的 PID = 例如 5678
  |     |
  |     +-- nested_pid_ns (level=2)
  |           child_reaper = nested_init (PID 1 in nested)
  |           在 container_pid_ns 中的 PID = 例如 100
  |           在 init_pid_ns 中的 PID = 例如 9012
```

PID 嵌套的关键约束（`kernel/pid_namespace.c:401`）：进入 PID 命名空间（通过 `setns`）只能进入"当前活跃 PID 命名空间的子孙命名空间"，不能横向移动到无关命名空间。

### 13.3 命名空间完整嵌套图

```
init_user_ns (level=0)
  |
  +---- 拥有（owns） ----> init_net
  |                          |-- lo (loopback)
  |                          |-- eth0 (物理网卡)
  |                          +-- veth0 <----+  (peer 指针跨命名空间)
  |
  +-- container_user_ns (level=1, owner=kuid(1000))
        uid_map: [ns:0 -> kernel:1000]
        gid_map: [ns:0 -> kernel:1000]
        cap_effective: ALL（仅在此 user_ns 范围内有效）
        |
        +---- 拥有（owns） ----> container_net
        |                          |-- lo (loopback，由 setup_net 创建)
        |                          +-- eth0 <----+  (peer 指针指向 veth0)
        |
        +-- container_pid_ns (level=1)
        |     child_reaper: 容器的 PID 1 进程
        |
        +-- container_mnt_ns
        |     root: 容器的根文件系统挂载
        |     （所有挂载为 slave 模式，宿主机变更传入，容器挂载不传出）
        |
        +-- container_uts_ns
              nodename: "my-container"
```

### 13.4 in_userns 与 current_in_userns

内核提供辅助函数来判断用户命名空间的包含关系：

```c
// include/linux/user_namespace.h:203
extern bool in_userns(const struct user_namespace *ancestor,
                      const struct user_namespace *child);
extern bool current_in_userns(const struct user_namespace *target_ns);
```

`in_userns(ancestor, child)` 从 `child` 沿 `parent` 链向上遍历，检查是否能到达 `ancestor`，用于判断进程是否对某个命名空间有控制权。

### 13.5 nsproxy 的共享与 COW 语义

当 `copy_namespaces()` 发现没有任何命名空间标志被设置时（`kernel/nsproxy.c:173`），直接增加当前 `nsproxy` 的引用计数，无需复制：

```c
// kernel/nsproxy.c:173
if (likely(!(flags & (CLONE_NEWNS | CLONE_NEWUTS | CLONE_NEWIPC |
                      CLONE_NEWPID | CLONE_NEWNET |
                      CLONE_NEWCGROUP | CLONE_NEWTIME)))) {
    if ((flags & CLONE_VM) ||
        likely(old_ns->time_ns_for_children == old_ns->time_ns)) {
        get_nsproxy(old_ns);
        return 0;
    }
}
```

只有需要创建新命名空间时，才通过 `create_new_namespaces()` 分配新的 `nsproxy` 并复制各字段。

---

## 14. /proc/pid/ns/ 文件绑定机制与 nsfs

### 14.1 proc 命名空间文件的数据结构

每个进程在 `/proc/<pid>/ns/` 目录下拥有一系列符号链接，每个链接对应一种命名空间：

```
/proc/1234/ns/
  net            -> net:[4026531992]
  user           -> user:[4026531837]
  pid            -> pid:[4026531836]
  pid_for_children -> pid:[4026531836]
  mnt            -> mnt:[4026531840]
  uts            -> uts:[4026531838]
  ipc            -> ipc:[4026531839]
  cgroup         -> cgroup:[4026531835]
  time           -> time:[4026531834]
  time_for_children -> time:[4026531834]
```

方括号内的数字是该命名空间的 inode 编号（即 `ns_common.inum`）。相同 inode 编号意味着两个进程共享同一命名空间。

### 14.2 nsfs：命名空间文件系统

命名空间文件系统（nsfs）是内核实现的一个伪文件系统，专门用于暴露命名空间对象。其实现位于 `fs/nsfs.c`：

```c
// fs/nsfs.c:26
static struct vfsmount *nsfs_mnt;   // nsfs 的全局挂载点（内核内部使用）

// ns_dname 生成符号链接目标字符串（如 "net:[4026531992]"）
// fs/nsfs.c:43
static char *ns_dname(struct dentry *dentry, char *buffer, int buflen)
{
    struct inode *inode = d_inode(dentry);
    struct ns_common *ns = inode->i_private;    // inode 的私有数据指向 ns_common
    const struct proc_ns_operations *ns_ops = ns->ops;

    return dynamic_dname(buffer, buflen, "%s:[%lu]",
        ns_ops->name, inode->i_ino);    // 格式：类型名:[inode编号]
}
```

`nsfs_evict()` 在 inode 被驱逐时释放命名空间引用：

```c
// fs/nsfs.c:58
static void nsfs_evict(struct inode *inode)
{
    struct ns_common *ns = inode->i_private;
    __ns_ref_active_put(ns);    // 减少激活引用
    clear_inode(inode);
    ns->ops->put(ns);           // 调用命名空间特定的 put 函数（如 put_net）
}
```

### 14.3 inode 与 ns_common 的绑定

`get_proc_ns()` 宏从 inode 的 `i_private` 字段提取 `ns_common` 指针：

```c
// include/linux/proc_ns.h:68
#define get_proc_ns(inode) ((struct ns_common *)(inode)->i_private)
```

当用户打开 `/proc/<pid>/ns/net` 时，`ns_get_path()` 通过 `path_from_stashed()` 创建一个与该 `ns_common` 关联的 nsfs 路径：

```c
// fs/nsfs.c:91
int ns_get_path(struct path *path, struct task_struct *task,
                const struct proc_ns_operations *ns_ops)
{
    struct ns_get_path_task_args args = {
        .ns_ops = ns_ops,
        .task   = task,
    };
    return ns_get_path_cb(path, ns_get_path_task, &args);
}
```

`path_from_stashed()` 利用 `ns_common.stashed` 字段缓存已创建的 dentry，避免为同一命名空间重复创建 inode。

### 14.4 通过 fd 获取命名空间

`get_net_ns_by_fd()`（`net/core/net_namespace.c:773`）是通过文件描述符获取网络命名空间的标准接口：

```c
// net/core/net_namespace.c:773
struct net *get_net_ns_by_fd(int fd)
{
    CLASS(fd, f)(fd);
    if (fd_empty(f))
        return ERR_PTR(-EBADF);
    if (proc_ns_file(fd_file(f))) {
        struct ns_common *ns = get_proc_ns(file_inode(fd_file(f)));
        if (ns->ops == &netns_operations)
            return get_net(container_of(ns, struct net, ns));
    }
    return ERR_PTR(-EINVAL);
}
```

### 14.5 命名空间文件的持久化（bind mount）

用户可以通过 bind mount 将命名空间文件绑定到文件系统上的持久路径：

```bash
# 持久化网络命名空间，即使创建进程退出，netns 也不会被销毁
mount --bind /proc/1234/ns/net /var/run/netns/my-ns
```

这种做法会增加 `ns_common.__ns_ref` 引用计数。只要该文件存在，命名空间就不会被回收。这正是 `ip netns add` 命令（iproute2）的实现原理——它在 `/run/netns/` 下创建一个 bind mount 点，并在该点上绑定一个匿名文件。

```
ip netns add foo
  -> open("/run/netns/foo", O_RDONLY|O_CREAT|O_EXCL, 0)  创建空文件
  -> mount("", "/run/netns/foo", "none", MS_BIND, "")     bind mount
  -> unshare(CLONE_NEWNET)                                  在子进程中创建新 netns
  -> 将 /proc/self/ns/net bind mount 到 /run/netns/foo     持久化命名空间
```

### 14.6 /proc 中命名空间的其他视图

除 `ns/` 目录外，`/proc` 还暴露命名空间的其他信息：

```
/proc/<pid>/status
  NStgid: <pid在各pid_ns中的tid>      # 嵌套 PID 命名空间中的 TID
  NSpid:  <pid在各pid_ns中的pid>       # 嵌套 PID 命名空间中的 PID
  NSpgid: <pgid>                       # 进程组 ID（各命名空间）
  NSsid:  <sid>                        # 会话 ID（各命名空间）

/proc/<pid>/mountinfo                  # 当前挂载命名空间中的挂载表
/proc/<pid>/net/                       # 当前网络命名空间的网络信息
  /proc/<pid>/net/dev                  # 网络接口统计
  /proc/<pid>/net/route                # 路由表
  /proc/<pid>/net/tcp                  # TCP 连接表
```

`/proc/sys/user/` 目录下的 `max_*_namespaces` 文件控制各类命名空间的创建上限，可由 root 动态调整。

---

## 15. unshare 与 setns 系统调用实现

### 15.1 unshare 系统调用

`unshare(2)` 允许进程脱离当前命名空间，进入新创建的命名空间，而不需要 `fork`：

```c
// kernel/fork.c:3242
SYSCALL_DEFINE1(unshare, unsigned long, unshare_flags)
{
    return ksys_unshare(unshare_flags);
}
```

`ksys_unshare()` 的主要流程：

```
ksys_unshare(unshare_flags)
  1. 参数检查与标志规范化
     - CLONE_THREAD/CLONE_SIGHAND/CLONE_VM 隐含 CLONE_FS 等
  2. 若包含 CLONE_NEWUSER（kernel/user_namespace.c:177）：
       unshare_userns()
         -> prepare_creds()
         -> create_user_ns(cred)
  3. 若包含其他命名空间标志：
       unshare_nsproxy_namespaces()
         -> create_new_namespaces()
            -> copy_mnt_ns()  （若有 CLONE_NEWNS）
            -> copy_utsname() （若有 CLONE_NEWUTS）
            -> copy_ipcs()    （若有 CLONE_NEWIPC）
            -> copy_pid_ns()  （若有 CLONE_NEWPID）
            -> copy_cgroup_ns()（若有 CLONE_NEWCGROUP）
            -> copy_net_ns()  （若有 CLONE_NEWNET）
            -> copy_time_ns() （若有 CLONE_NEWTIME）
  4. 提交新凭证（新 user_ns）：
       commit_creds(new_cred)    （kernel/fork.c:3218）
  5. 切换命名空间代理：
       switch_task_namespaces(current, new_nsproxy)  （kernel/fork.c:3198）
```

`switch_task_namespaces()`（`kernel/nsproxy.c:237`）：

```c
// kernel/nsproxy.c:237
void switch_task_namespaces(struct task_struct *p, struct nsproxy *new)
{
    struct nsproxy *ns;

    might_sleep();

    if (new)
        nsproxy_ns_active_get(new);

    task_lock(p);        // 持有 task_lock 以安全修改 nsproxy 指针
    ns = p->nsproxy;
    p->nsproxy = new;
    task_unlock(p);

    if (ns)
        put_nsproxy(ns); // 释放旧 nsproxy（可能触发命名空间销毁）
}
```

**重要约束**：`CLONE_NEWUSER` 必须在其他命名空间之前处理，因为创建 `CLONE_NEWNET` 等命名空间时需要当前进程在 user_ns 中具有相应权限。

### 15.2 setns 系统调用

`setns(2)` 允许进程加入已有的命名空间（通过文件描述符）：

```c
// kernel/nsproxy.c:563（实际位置）
SYSCALL_DEFINE2(setns, int, fd, int, flags)
{
    CLASS(fd, f)(fd);
    struct ns_common *ns = NULL;
    struct nsset nsset = {};
    int err = 0;

    if (fd_empty(f))
        return -EBADF;

    if (proc_ns_file(fd_file(f))) {
        // fd 是 /proc/pid/ns/xxx 类型的文件
        ns = get_proc_ns(file_inode(fd_file(f)));
        if (flags && (ns->ns_type != flags))
            err = -EINVAL;       // 指定的 flags 与 fd 类型不符
        flags = ns->ns_type;
    } else if (!IS_ERR(pidfd_pid(fd_file(f)))) {
        // fd 是 pidfd，加入该进程的一组命名空间（Linux 5.8+）
        err = check_setns_flags(flags);
    } else {
        err = -EINVAL;
    }
    if (err)
        goto out;

    // 准备目标命名空间集合（分配新 nsproxy）
    err = prepare_nsset(flags, &nsset);
    if (err)
        goto out;

    // 验证并安装目标命名空间
    if (proc_ns_file(fd_file(f)))
        err = validate_ns(&nsset, ns);
    else
        err = validate_nsset(&nsset, pidfd_pid(fd_file(f)));

    if (!err) {
        commit_nsset(&nsset);   // 提交：切换 current 的命名空间
        perf_event_namespaces(current);
    }
    put_nsset(&nsset);
out:
    return err;
}
```

`netns_install()`（`netns_operations.install`）负责将新的网络命名空间安装到进程：

```
netns_install(nsset, ns)
  -> 检查调用者是否对目标 netns 有权限
     (ns_capable(net->user_ns, CAP_SYS_ADMIN))
  -> 将 ns 对应的 struct net 放入 nsset->nsproxy->net_ns
  -> commit_nsset 时 task->nsproxy 被替换
```

PID 命名空间的安装有额外限制（`kernel/pid_namespace.c:401`）：

```c
// kernel/pid_namespace.c:401
static int pidns_install(struct nsset *nsset, struct ns_common *ns)
{
    struct pid_namespace *active = task_active_pid_ns(current);
    struct pid_namespace *new = to_pid_ns(ns);

    // 双重 CAP_SYS_ADMIN 检查：对目标 ns 的 user_ns 和当前 cred 的 user_ns
    if (!ns_capable(new->user_ns, CAP_SYS_ADMIN) ||
        !ns_capable(nsset->cred->user_ns, CAP_SYS_ADMIN))
        return -EPERM;

    // 只允许进入当前活跃 PID ns 或其子孙（不允许逃离 PID ns）
    if (!pidns_is_ancestor(new, active))
        return -EINVAL;

    put_pid_ns(nsproxy->pid_ns_for_children);
    nsproxy->pid_ns_for_children = get_pid_ns(new);
    return 0;
}
```

### 15.3 unshare 与 setns 的权限比较

| 操作 | 所需权限 | 效果 |
|------|----------|------|
| `unshare(CLONE_NEWUSER)` | 无需特权（非特权用户可用） | 创建新 user_ns，成为其中的 root |
| `unshare(CLONE_NEWNET)` | 需要 `CAP_SYS_ADMIN`（或先 NEWUSER） | 创建新 netns |
| `unshare(CLONE_NEWPID)` | 需要 `CAP_SYS_ADMIN` | 创建新 pid_ns（子进程使用） |
| `unshare(CLONE_NEWNS)` | 需要 `CAP_SYS_ADMIN` | 创建新挂载 ns |
| `setns(fd, CLONE_NEWNET)` | 需要 `CAP_SYS_ADMIN`（在目标 netns 的 user_ns 中） | 加入已有 netns |
| `setns(fd, CLONE_NEWPID)` | 需要 `CAP_SYS_ADMIN`，且目标 ns 为当前 PID ns 的子孙 | 子进程将在目标 PID ns 中 |
| `unshare(CLONE_NEWUSER \| CLONE_NEWNET)` | 非特权用户可用 | 创建 user_ns 后立即创建 netns |

### 15.4 create_new_namespaces 的顺序约束

`create_new_namespaces()`（`kernel/nsproxy.c:87`）按固定顺序创建命名空间：

```
1. copy_mnt_ns()   -- 挂载命名空间（最先，依赖 fs_struct）
2. copy_utsname()  -- UTS 命名空间（简单，无依赖）
3. copy_ipcs()     -- IPC 命名空间（简单，无依赖）
4. copy_pid_ns()   -- PID 命名空间（依赖 user_ns 的层次关系）
5. copy_cgroup_ns()-- Cgroup 命名空间
6. copy_net_ns()   -- 网络命名空间（最后，需要完整的 user_ns）
7. copy_time_ns()  -- 时间命名空间（为 children，延迟提交）
```

若某一步失败，按逆序调用已成功创建的命名空间的 `put_*` 函数，确保不泄漏资源。

### 15.5 pidfd 与 setns 的结合

Linux 5.8 以后，`setns(2)` 支持以 pidfd 作为参数，一次性加入某进程的多个命名空间：

```c
// kernel/nsproxy.c（check_setns_flags 之后）
err = validate_nsset(&nsset, pidfd_pid(fd_file(f)));
```

这允许 `setns(pidfd, CLONE_NEWNET | CLONE_NEWUTS)` 一次性加入目标进程的网络命名空间和 UTS 命名空间，避免了依次调用多次 `setns` 的中间状态问题。

---

## 16. veth pair 跨 netns 通信机制

### 16.1 veth 的本质

`veth`（virtual Ethernet）是成对出现的虚拟网络设备，从一端发出的数据包直接在内核中传递到另一端，无需经过物理介质。两端可以分属不同的网络命名空间，这使得 veth pair 成为容器网络的基石。

### 16.2 私有数据结构

```c
// drivers/net/veth.c:74
struct veth_priv {
    struct net_device __rcu *peer;  // RCU 保护的对端设备指针（可跨 netns）
    atomic64_t               dropped;
    struct bpf_prog         *_xdp_prog;
    struct veth_rq          *rq;
    unsigned int             requested_headroom;
};
```

关键点：`peer` 字段是一个指向对端 `net_device` 的 RCU 指针。两个 `veth_priv` 通过 `peer` 互相指向，形成双向绑定：

```
netns A                        netns B
+------------------+          +------------------+
| net_device: veth0|          | net_device: veth1|
| veth_priv:       |          | veth_priv:       |
|   peer --------> |--------> |   peer           |
|                  |          |      |            |
+------------------+          +------|------------+
                               (peer 指回 veth0)
                                     |
                                     v
                               net_device: veth0 (in netns A)
```

### 16.3 创建 veth pair：veth_newlink

用户空间通过 `ip link add veth0 type veth peer name veth1 netns <pid>` 触发内核 `veth_newlink()`（`drivers/net/veth.c:1810`）：

```c
// drivers/net/veth.c:1810
static int veth_newlink(struct net_device *dev,
        struct rtnl_newlink_params *params,
        struct netlink_ext_ack *extack)
{
    struct net *peer_net = rtnl_newlink_peer_net(params); // 对端所在的 netns
    ...
    // 在 peer_net 中分配对端设备
    peer = rtnl_create_link(peer_net, ifname, name_assign_type,
                    &veth_link_ops, tbp, extack);
    ...
    // 在 peer_net 中注册对端设备（drivers/net/veth.c:1860）
    err = register_netdevice(peer);
    ...
    // 在当前 netns 中注册本端设备（drivers/net/veth.c:1889）
    err = register_netdevice(dev);
    ...
    // 建立双向 peer 绑定（RCU 安全写入）（drivers/net/veth.c:1900-1906）
    priv = netdev_priv(dev);
    rcu_assign_pointer(priv->peer, peer);   // dev -> peer

    priv = netdev_priv(peer);
    rcu_assign_pointer(priv->peer, dev);    // peer -> dev
    ...
}
```

两端设备分别注册到各自的 netns，但 `peer` 指针跨越了命名空间边界——这是 Linux 内核中少数允许跨 netns 持有对象引用的场景之一。

### 16.4 数据包传输路径：veth_xmit

```c
// drivers/net/veth.c:347
static netdev_tx_t veth_xmit(struct sk_buff *skb, struct net_device *dev)
{
    struct veth_priv *rcv_priv, *priv = netdev_priv(dev);
    struct veth_rq *rq = NULL;
    struct net_device *rcv;
    int length = skb->len;
    bool use_napi = false;
    int ret, rxq;

    rcu_read_lock();
    // RCU 读临界区内获取对端设备
    rcv = rcu_dereference(priv->peer);
    if (unlikely(!rcv) || !pskb_may_pull(skb, ETH_HLEN)) {
        kfree_skb(skb);
        goto drop;
    }

    rcv_priv = netdev_priv(rcv);
    rxq = skb_get_queue_mapping(skb);
    if (rxq < rcv->real_num_rx_queues) {
        rq = &rcv_priv->rq[rxq];
        use_napi = rcu_access_pointer(rq->napi) &&
               veth_skb_is_eligible_for_gro(dev, rcv, skb);
    }

    skb_tx_timestamp(skb);

    // 核心转发：将 skb 注入对端设备的接收队列
    ret = veth_forward_skb(rcv, skb, rq, use_napi);
    ...
    rcu_read_unlock();
    return ret;
}
```

`veth_forward_skb()` 最终调用 `__dev_forward_skb()` + `__netif_rx()`：

```c
// drivers/net/veth.c:320
static int veth_forward_skb(struct net_device *dev, struct sk_buff *skb,
                struct veth_rq *rq, bool xdp)
{
    // __dev_forward_skb 修正 skb->dev 为对端设备，处理 L2 头部
    return __dev_forward_skb(dev, skb) ?: xdp ?
        veth_xdp_rx(rq, skb) :
        __netif_rx(skb);   // 注入对端 netns 的软中断接收队列
}
```

整个传输过程完全在内核内存中完成，不经过任何驱动或硬件，性能极高。

### 16.5 跨 netns 的完整数据流

```
netns A                                      netns B
--------                                     --------
应用程序 write()
  -> socket sendmsg
     -> ip_output()
        -> dev_queue_xmit()
           -> veth_xmit()           ----->   __dev_forward_skb()
              rcu_dereference(peer)           修正 skb->dev = veth1
                                              __netif_rx(skb)
                                                 -> 软中断 NET_RX_SOFTIRQ
                                                    -> netif_receive_skb()
                                                       -> ip_rcv()
                                                          -> 应用程序 read()
```

整个路径中没有额外的内存复制，`skb` 所有权从 netns A 的发送路径直接移交给 netns B 的接收路径。

### 16.6 veth 的设备操作表

```c
// drivers/net/veth.c:1700
static const struct net_device_ops veth_netdev_ops = {
    .ndo_init            = veth_dev_init,
    .ndo_open            = veth_open,
    .ndo_stop            = veth_close,
    .ndo_start_xmit      = veth_xmit,      // 发包入口
    .ndo_get_stats64     = veth_get_stats64,
    .ndo_set_rx_mode     = veth_set_multicast_list,
    .ndo_set_mac_address = eth_mac_addr,
    .ndo_get_iflink      = veth_get_iflink, // 返回 peer 的 ifindex
    .ndo_fix_features    = veth_fix_features,
    .ndo_bpf             = veth_xdp,        // XDP 程序挂载
    .ndo_xdp_xmit        = veth_ndo_xdp_xmit,
    .ndo_get_peer_dev    = veth_peer_dev,   // 获取 peer net_device
};
```

### 16.7 删除 veth pair：veth_dellink

当任一端被删除时，另一端的 `peer` 指针被清空：

```c
// drivers/net/veth.c:1931
static void veth_dellink(struct net_device *dev, struct list_head *head)
{
    struct veth_priv *priv;
    struct net_device *peer;

    priv = netdev_priv(dev);
    peer = rtnl_dereference(priv->peer);

    RCU_INIT_POINTER(priv->peer, NULL);     // 清空本端 peer 指针
    unregister_netdevice_queue(dev, head);

    if (peer) {
        priv = netdev_priv(peer);
        RCU_INIT_POINTER(priv->peer, NULL); // 清空对端 peer 指针
        unregister_netdevice_queue(peer, head);
    }
}
```

RCU 宽限期保证了在 `rcu_read_lock()` 持有期间，即使 `veth_dellink()` 已经清空了 `peer` 指针，正在进行的 `veth_xmit()` 仍可安全访问对端设备。

---

## 17. 容器运行时如何使用命名空间

容器运行时（containerd、runc 等）是命名空间 API 的主要用户。下面从源码层面分析 OCI 标准运行时 runc 的命名空间操作模式。

### 17.1 OCI 容器规范与命名空间配置

OCI 容器规范（config.json）中的命名空间配置：

```json
{
  "linux": {
    "namespaces": [
      {"type": "pid"},      // CLONE_NEWPID：新建 PID 命名空间
      {"type": "network"},  // CLONE_NEWNET：新建网络命名空间
      {"type": "ipc"},      // CLONE_NEWIPC：新建 IPC 命名空间
      {"type": "uts"},      // CLONE_NEWUTS：新建 UTS 命名空间
      {"type": "mount"},    // CLONE_NEWNS：新建挂载命名空间
      {"type": "user"},     // CLONE_NEWUSER：新建用户命名空间（rootless 模式）
      {
        "type": "network",
        "path": "/var/run/netns/my-ns"  // 加入已有命名空间（而非新建）
      }
    ],
    "uidMappings": [
      { "containerID": 0, "hostID": 100000, "size": 65536 }
    ],
    "gidMappings": [
      { "containerID": 0, "hostID": 100000, "size": 65536 }
    ]
  }
}
```

### 17.2 runc 的命名空间创建流程

runc 采用三进程模型（runc-init、runc-create、container-init）来解决命名空间切换的时序问题：

```
宿主机进程（runc）
  |
  | fork()
  |
  +-- runc-init 进程（C 语言实现，在 Go runtime 启动前执行）
        |
        | 1. 读取父进程通过管道传来的命名空间配置
        |
        | 2. 若需要新建 user namespace：
        |    unshare(CLONE_NEWUSER)
        |    等待父进程写入 uid_map 和 gid_map
        |
        | 3. 新建其他命名空间：
        |    unshare(CLONE_NEWPID | CLONE_NEWNS | CLONE_NEWNET |
        |             CLONE_NEWUTS | CLONE_NEWIPC)
        |
        | 4. fork() 一个子进程（真正的容器 init 进程）
        |    此时子进程 PID 在新 PID ns 中为 1
        |
        | 5. 父进程（runc-init）通知 runc 父进程已就绪
        |    runc 父进程配置网络（veth pair、IP 地址、路由）
        |
        | 6. 子进程（容器 init）执行容器内的 init 程序
        |    execve(container_entrypoint, args, env)
```

### 17.3 uid_map 写入时序

UID 映射的写入有严格的时序要求，这是 runc 设计中最复杂的部分之一：

```
宿主机 runc 进程               runc-init 子进程（已进入新 user_ns）
------------------             ----------------------------------
                               unshare(CLONE_NEWUSER)
                               (向宿主机发送信号：user_ns 已创建)
                               (阻塞等待宿主机写入映射)
                                              |
写 /proc/<child_pid>/uid_map:  <--------------+
"0 100000 65536\n"
写 /proc/<child_pid>/gid_map:
"0 100000 65536\n"
写 /proc/<child_pid>/setgroups:
"deny\n"                       (必须先写 setgroups=deny 才能写 gid_map，
                                若不写 deny，写 gid_map 需要 CAP_SETGID)
                               (收到宿主机完成信号)
                               继续执行：unshare 其他命名空间...
```

这一机制通过 `kernel/user_namespace.c` 中的 `proc_uid_map_write()`（写入 `/proc/<pid>/uid_map` 的处理函数）实现，内核严格校验调用者权限：

- 只有 `user_ns->parent` 中的特权进程（或 `init_user_ns` 中的 root）才能写入映射。
- 一旦有进程加入该 user_ns（调用 `setns` 或 fork），映射就不能再修改。
- `setgroups` 文件必须在写入 `gid_map` 之前处理（防止权限绕过）。

### 17.4 containerd 的命名空间管理

containerd 在容器生命周期管理中大量使用 `/proc/<pid>/ns/` 文件和 `setns`：

```
containerd-shim 进程（每个容器一个）
  |
  | 执行：
  | 1. 创建 OCI bundle（rootfs + config.json）
  |
  | 2. 调用 runc create 创建容器（上述流程）
  |
  | 3. 容器运行期间：
  |    exec 操作（docker exec）：
  |      -> 读取 /proc/<container_init_pid>/ns/pid
  |      -> 读取 /proc/<container_init_pid>/ns/mnt
  |      -> 读取 /proc/<container_init_pid>/ns/net
  |      -> 读取 /proc/<container_init_pid>/ns/uts
  |      -> 读取 /proc/<container_init_pid>/ns/ipc
  |      -> 新进程：setns(pid_fd, CLONE_NEWPID)
  |               setns(mnt_fd, CLONE_NEWNS)
  |               setns(net_fd, CLONE_NEWNET)
  |               setns(uts_fd, CLONE_NEWUTS)
  |               setns(ipc_fd, CLONE_NEWIPC)
  |      -> execve(command, args, env)（在容器命名空间中执行）
```

### 17.5 网络插件（CNI）与命名空间

CNI（Container Network Interface）插件负责在容器网络命名空间中配置网络：

```
CNI 插件执行流程（以 bridge 插件为例）：

宿主机命名空间                        容器网络命名空间
------------------                   ------------------
1. 读取 /proc/<container_pid>/ns/net
   (fd = open("/proc/<pid>/ns/net", O_RDONLY))

2. 创建 veth pair：
   ip link add veth_host type veth peer name eth0
   （此时 eth0 在宿主机命名空间）

3. 将 eth0 移入容器命名空间：
   ip link set eth0 netns <fd>         eth0 出现在容器 netns
                                          |
4. 配置宿主机侧 veth：                    v
   ip link set veth_host up           ip link set eth0 up
   ip link set veth_host master br0   ip addr add 10.0.0.2/24 dev eth0
                                      ip route add default via 10.0.0.1

5. 配置 NAT（iptables）：
   iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -j MASQUERADE
```

`ip link set <dev> netns <fd>` 命令通过 `rtnetlink` 消息（`RTM_SETLINK` + `IFLA_NET_NS_FD` 属性）触发内核 `do_setlink()`，将网络设备从当前命名空间移动到目标命名空间。

### 17.6 Rootless 容器的特殊处理

Rootless 容器（以非 root 用户身份运行容器）需要先创建 user namespace 再创建其他命名空间：

```
非特权用户运行 rootless 容器：

unshare(CLONE_NEWUSER)
  -> create_user_ns()                // 非特权操作，无需能力
  -> 在新 user_ns 中获得 CAP_FULL_SET

（写入 uid_map / gid_map）

unshare(CLONE_NEWNET | CLONE_NEWNS | CLONE_NEWPID | ...)
  -> 现在具有所需能力（在 user_ns 范围内）

挂载限制：
  - 只能挂载不需要特权的文件系统（tmpfs、proc 等）
  - bind mount 需要目标路径可写
  - 不能挂载块设备（需要 CAP_SYS_ADMIN in init_user_ns）

网络限制：
  - 不能配置物理网络接口（这些属于宿主机的 init_user_ns）
  - 只能使用 slirp4netns 或 pasta 等用户态网络实现
  - 或者宿主机帮助创建 veth pair 并移入容器 netns
```

---

## 18. 命名空间安全边界与攻击面分析

### 18.1 命名空间隔离的范围与局限

命名空间提供的是视图隔离，而非资源隔离。理解这一区别对安全评估至关重要：

```
命名空间隔离（视图隔离）：
  PID ns：  容器内看到独立的 PID 空间
  Net ns：  容器有独立的网络栈
  Mnt ns：  容器有独立的文件系统视图
  ...

不隔离的资源（需要 cgroups 配合）：
  CPU 时间：无配额则可 100% 占用宿主机 CPU
  内存：    无限制则可耗尽宿主机物理内存
  磁盘 I/O：无限制则可影响宿主机 I/O 性能
  系统调用：默认可使用全部系统调用（需 seccomp 限制）
```

### 18.2 用户命名空间的安全风险

用户命名空间（`CLONE_NEWUSER`）是非特权用户获得"伪 root"能力的途径，也是最大的攻击面扩展点：

**历史漏洞案例**：

1. **CVE-2022-0847（Dirty Pipe）**：利用 `page cache` 写入漏洞，可在非特权用户命名空间中覆盖只读文件。
2. **CVE-2021-4154（cgroup_write）**：通过非特权用户命名空间中的 cgroup 操作触发越界写。
3. **CVE-2018-18955（newuidmap bypass）**：嵌套用户命名空间中的 UID 映射绕过。

**内核的防御措施**：

```c
// 限制用户命名空间的嵌套深度（kernel/user_namespace.c:92）
if (parent_ns->level > 32)
    goto fail;

// 防止处于 chroot 的进程创建用户命名空间（kernel/user_namespace.c:102）
if (current_chrooted())
    goto fail_dec;

// sysctl 关闭非特权用户命名空间创建（部分发行版默认）
// /proc/sys/kernel/unprivileged_userns_clone = 0（Debian/Ubuntu 选项）
// /proc/sys/user/max_user_namespaces = 0（完全禁用）
```

### 18.3 挂载命名空间的安全边界

挂载命名空间的安全关键点在于传播模式：

```
宿主机挂载 (shared 模式)
  |
  | 传播 (propagate)
  |
  v
容器挂载命名空间 (slave 模式)
  |
  | 不向上传播
  |
  v
容器内可见宿主机新挂载，但容器挂载不影响宿主机
```

非特权用户创建挂载命名空间后，`copy_mnt_ns()` 自动将所有挂载设为 slave（`CL_SLAVE`），防止容器挂载事件泄漏到宿主机。

### 18.4 PID 命名空间的信号边界

父命名空间的进程可以向子命名空间的进程发送信号，但反过来不行：

```c
// 宿主机进程 kill(container_pid_in_host, SIGKILL)：有效
// 容器进程 kill(host_pid_visible_in_container, SIGKILL)：
//   -> 容器内看不到宿主机其他进程的 PID，kill(-1, SIGKILL) 只影响容器内进程
```

### 18.5 网络命名空间的隔离强度

网络命名空间提供了接近物理隔离的网络隔离：

- 容器内的 iptables 规则不影响宿主机
- 容器内的 socket 绑定不与宿主机冲突（完全独立的端口空间）
- 容器无法嗅探宿主机或其他容器的网络流量

但需注意：

- 物理网卡可以被移入容器命名空间，此时宿主机失去该网卡的访问权
- `SO_BINDTODEVICE` + veth 可以实现受控的跨命名空间通信

### 18.6 命名空间与 LSM（Linux 安全模块）

SELinux 和 AppArmor 在命名空间中的行为：

```
SELinux：
  - 命名空间不改变 SELinux 安全上下文（context）
  - 容器进程仍受 SELinux 策略约束
  - 典型策略：container_t 类型的进程只能访问特定标签的文件

AppArmor：
  - 每个容器可有独立的 AppArmor profile
  - profile 在 clone() 时继承，可通过 aa_change_profile() 切换
  - containerd 默认为容器应用 "docker-default" profile
```

---

## 19. 综合示例：容器网络栈的建立过程

以 `runc`（OCI 容器运行时）启动容器为例，梳理完整的命名空间建立顺序：

```
用户空间                         内核
--------                         ------
runc create
  fork()
    子进程: unshare(CLONE_NEWUSER)
                              -> create_user_ns()
                                   kernel/user_namespace.c:83
                                   parent = init_user_ns
                                   level = 1
                                   cap_permitted = CAP_FULL_SET
                              (用户空间写入映射)
                                   写 uid_map: "0 1000 1"
                                   写 gid_map: "0 1000 1"

    子进程: unshare(CLONE_NEWNET)
                              -> copy_net_ns()
                                   net/core/net_namespace.c:551
                                   user_ns = 刚创建的 user_ns
                                   inc_net_namespaces()
                                   net_alloc() -> kmem_cache_zalloc
                                   preinit_net(): passive=1, user_ns 绑定
                                   setup_net(): 调用所有 pernet init
                                     loopback_net_init() 创建 lo 设备

    子进程: unshare(CLONE_NEWPID)
                              -> copy_pid_ns()
                                   kernel/pid_namespace.c:175
                                   create_pid_namespace()
                                     level = 1
                                     create_pid_cachep(1)
                                     child_reaper = NULL (待 fork 后设置)

    子进程: fork()
                              -> 子子进程在新 PID ns 中 PID = 1
                                   该进程成为 child_reaper
                                   执行容器的 init 程序

    父进程（runc/容器管理器）:
      ip link add veth0 type veth peer name eth0 netns <container_pid>
                              -> veth_newlink()
                                   drivers/net/veth.c:1810
                                   peer_net = 容器的 netns
                                   rtnl_create_link(peer_net, "eth0", ...)
                                   register_netdevice(peer) 在容器 netns 注册
                                   register_netdevice(dev) 在宿主 netns 注册
                                   rcu_assign_pointer(priv->peer, peer) 双向绑定
                                   rcu_assign_pointer(priv->peer, dev)

      ip link set veth0 up
      ip addr add 172.17.0.1/16 dev veth0

    容器进程（在新 netns 中）:
      ip link set lo up
      ip link set eth0 up
      ip addr add 172.17.0.2/16 dev eth0
      ip route add default via 172.17.0.1

    容器进程发送数据包:
      send() -> ip_output() -> dev_queue_xmit()
                              -> veth_xmit()
                                   drivers/net/veth.c:347
                                   rcu_read_lock()
                                   rcv = rcu_dereference(priv->peer)  // veth0
                                   veth_forward_skb(rcv, skb, rq, use_napi)
                                     __dev_forward_skb()  // 修正 skb->dev
                                     __netif_rx(skb)      // 注入宿主 netns
                                   rcu_read_unlock()
                              -> 宿主机路由处理 / NAT / 转发
```

### 命名空间层次关系总图

```
init_user_ns (level=0)
  |
  +-- owns --> init_net
  |              |-- lo (loopback)
  |              |-- eth0 (物理网卡)
  |              +-- veth0 <----+  (peer 指针跨命名空间)
  |                             |
  +-- container_user_ns (level=1, owner=kuid(1000))
        uid_map: [ns:0 -> kernel:1000]
        gid_map: [ns:0 -> kernel:1000]
        cap_effective: ALL (仅在此 user_ns 范围内有效)
        |
        +-- owns --> container_net
        |              |-- lo (loopback，由 setup_net 创建)
        |              +-- eth0 <----+  (peer 指针指向 veth0)
        |
        +-- container_pid_ns (level=1)
        |     child_reaper: container_init (在 init_pid_ns 中 PID = 5678)
        |
        +-- container_mnt_ns
        |     root: 容器 rootfs 挂载
        |     所有挂载: slave 模式（宿主机变更传入，容器挂载不传出）
        |
        +-- container_uts_ns
              nodename: "my-container"
              domainname: "(none)"
```

### 关键锁依赖关系与顺序

在命名空间操作中，必须遵守以下锁顺序以避免死锁：

```
pernet_ops_rwsem (读写信号量)
  -> rtnl_lock (RTNL 互斥锁)
     -> net_rwsem (读写信号量)
        -> nsid_lock (自旋锁，per-net)

namespace_sem (读写信号量，保护挂载树)
  -> mount_lock (seqlock，保护挂载哈希表)

userns_state_mutex (互斥锁，保护 user_ns flags 修改)

tasklist_lock (读写锁，保护进程列表)
  -> sighand->siglock (自旋锁，保护信号处理)
```

- `pernet_ops_rwsem`（`net/core/net_namespace.c:59`）：保护 `pernet_list` 和 `setup_net()`/`cleanup_net()` 的并发
- `net_rwsem`（`net/core/net_namespace.c:42`）：保护 `net_namespace_list` 的遍历
- `rtnl_lock`：保护网络设备注册/注销操作
- `namespace_sem`（`fs/namespace.c:83`）：保护挂载树的读写，是挂载命名空间操作的核心锁
- `mount_lock`（`fs/namespace.c:127`）：序列锁，保护挂载哈希表

### 性能关键路径分析

veth 的数据路径性能分析：

```
veth_xmit() 热路径的关键操作：
  1. rcu_read_lock()          -- 无锁，仅禁止抢占
  2. rcu_dereference(peer)    -- 单次内存读取（有 barrier）
  3. pskb_may_pull(skb, ETH_HLEN) -- 确保以太网头部连续
  4. skb_get_queue_mapping()  -- 读取队列映射（通常为缓存命中）
  5. rcu_access_pointer(rq->napi) -- 检查 NAPI/XDP 路径
  6. veth_forward_skb()       -- 核心转发
     -> __dev_forward_skb()   -- 修正 skb->dev，nf_reset_ct()
     -> __netif_rx()          -- 入队列，触发软中断
  7. rcu_read_unlock()        -- 恢复抢占

整个路径：无内存分配，无锁竞争（仅 RCU 读），无 IOMMU 操作
典型延迟：<1μs（同核），<5μs（跨 NUMA 节点）
```

---

## 参考文件索引

| 文件 | 主要内容 |
|------|---------|
| `include/linux/nsproxy.h` | struct nsproxy（:32）、struct nsset（:54）、put_nsproxy/get_nsproxy 内联函数（:107） |
| `kernel/nsproxy.c` | init_nsproxy（:33）、create_new_namespaces（:87）、copy_namespaces（:167）、switch_task_namespaces（:237）、setns 系统调用（:563） |
| `kernel/pid_namespace.c` | create_pid_namespace（:76）、copy_pid_ns（:175）、zap_pid_ns_processes（:192）、reboot_pid_ns（:319）、pidns_install（:401） |
| `kernel/pid.c` | init_pid_ns（:72）、free_pid（:110）、struct upid 与 struct pid 操作 |
| `include/linux/pid_namespace.h` | struct pid_namespace（:26）、MAX_PID_NS_LEVEL（:15）、pidns_is_ancestor 声明（:91） |
| `fs/namespace.c` | copy_mnt_ns（:4230）、alloc_mnt_ns（:4193）、sysctl_mount_max（:42）、namespace_sem（:83） |
| `fs/mount.h` | struct mnt_namespace（:11）、struct mount（:45）、struct vfsmount 关联（:114）、挂载传播枚举（:97） |
| `include/linux/mount.h` | struct vfsmount（:58）、MNT_* 标志枚举（:25）、mnt_idmap 访问函数（:65） |
| `fs/nsfs.c` | ns_dname（:43）、nsfs_evict（:58）、ns_get_path（:91）、open_namespace_file（:102） |
| `net/core/net_namespace.c` | copy_net_ns（:551）、setup_net（:436）、cleanup_net（:664）、pernet_operations 注册（:1434/1480） |
| `kernel/user_namespace.c` | create_user_ns（:83）、set_cred_user_ns（:44）、free_user_ns（:197）、make_kuid/from_kuid（:422/441） |
| `include/linux/user_namespace.h` | struct user_namespace（:76）、uid_gid_map（:25）、uid_gid_extent（:19）、ucount_type 枚举（:44） |
| `include/linux/uts_namespace.h` | struct uts_namespace（:11）、copy_utsname 声明（:31） |
| `include/linux/ipc_namespace.h` | struct ipc_namespace（:31）、struct ipc_ids（:18）、mq_init_ns 声明（:93） |
| `include/linux/time_namespace.h` | struct time_namespace（:23）、struct timens_offsets（:18）、timens_add_monotonic（:74） |
| `kernel/time/namespace.c` | copy_time_ns（:132）、vvar_page 分配（:96）、do_timens_ktime_to_host（:24） |
| `include/net/net_namespace.h` | struct net 定义（:62）、copy_net_ns 声明、get_net/put_net 内联函数 |
| `include/linux/ns_common.h` | struct ns_common（ns_ref/stashed/ops/inum 字段）、NS_COMMON_INIT 宏 |
| `include/linux/proc_ns.h` | struct proc_ns_operations 接口（:17）、get_proc_ns 宏（:68）、各命名空间 ops 声明（:27） |
| `kernel/fork.c` | unshare 系统调用（:3242）、ksys_unshare 实现 |
| `drivers/net/veth.c` | veth_newlink（:1810）、veth_xmit（:347）、veth_forward_skb（:320）、veth_dellink（:1931）、veth_netdev_ops（:1700） |

---

*由 Claude Code 分析生成*

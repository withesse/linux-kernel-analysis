# Linux 内核 Key Management 与 TPM 子系统深度分析

## 目录

1. [总体架构概览](#1-总体架构概览)
2. [Key Management 基础](#2-key-management-基础)
   - 2.1 [struct key：内核密钥对象](#21-struct-key内核密钥对象)
   - 2.2 [key_type：密钥类型系统](#22-key_type密钥类型系统)
   - 2.3 [key_user：配额管理](#23-key_user配额管理)
   - 2.4 [密钥的生命周期](#24-密钥的生命周期)
3. [Keyring：密钥环机制](#3-keyring密钥环机制)
   - 3.1 [Keyring 的本质](#31-keyring-的本质)
   - 3.2 [关联数组索引结构](#32-关联数组索引结构)
   - 3.3 [预定义密钥环体系](#33-预定义密钥环体系)
   - 3.4 [进程密钥环的创建与安装](#34-进程密钥环的创建与安装)
4. [keyctl 系统调用](#4-keyctl-系统调用)
   - 4.1 [基础系统调用：add_key / request_key / keyctl](#41-基础系统调用add_key--request_key--keyctl)
   - 4.2 [keyctl 命令详解](#42-keyctl-命令详解)
   - 4.3 [特殊 keyring ID 快捷方式](#43-特殊-keyring-id-快捷方式)
5. [Key 类型详解](#5-key-类型详解)
   - 5.1 [user / logon 类型](#51-user--logon-类型)
   - 5.2 [asymmetric 类型（X.509 证书）](#52-asymmetric-类型x509-证书)
   - 5.3 [trusted 类型（TPM 封装）](#53-trusted-类型tpm-封装)
   - 5.4 [encrypted 类型](#54-encrypted-类型)
6. [request_key 按需加载机制](#6-request_key-按需加载机制)
   - 6.1 [内核侧 request_key()](#61-内核侧-request_key)
   - 6.2 [用户态 /sbin/request-key 流程](#62-用户态-sbinrequest-key-流程)
   - 6.3 [授权密钥（auth key）机制](#63-授权密钥auth-key机制)
7. [系统密钥环与 IMA/EVM 集成](#7-系统密钥环与-imaevm-集成)
   - 7.1 [系统级密钥环层次](#71-系统级密钥环层次)
   - 7.2 [IMA 对 Keyring 的使用](#72-ima-对-keyring-的使用)
   - 7.3 [密钥环限制机制（restrict_link）](#73-密钥环限制机制restrict_link)
8. [TPM 子系统架构](#8-tpm-子系统架构)
   - 8.1 [TPM 1.2 vs TPM 2.0 架构差异](#81-tpm-12-vs-tpm-20-架构差异)
   - 8.2 [tpm_chip：设备抽象](#82-tpm_chip设备抽象)
   - 8.3 [tpm_class_ops：驱动操作集](#83-tpm_class_ops驱动操作集)
9. [PCR（平台配置寄存器）](#9-pcr平台配置寄存器)
   - 9.1 [PCR 语义与度量链](#91-pcr-语义与度量链)
   - 9.2 [tpm2_pcr_extend() 实现](#92-tpm2_pcr_extend-实现)
   - 9.3 [tpm2_pcr_read() 实现](#93-tpm2_pcr_read-实现)
10. [TPM2 核心命令详解](#10-tpm2-核心命令详解)
    - 10.1 [命令结构与 tpm_buf](#101-命令结构与-tpm_buf)
    - 10.2 [HMAC 会话与完整性保护](#102-hmac-会话与完整性保护)
    - 10.3 [命令代码枚举（tpm2_command_codes）](#103-命令代码枚举tpm2_command_codes)
11. [Trusted Key：TPM 封装密钥](#11-trusted-keytpm-封装密钥)
    - 11.1 [trusted_key_payload 与 trusted_key_options](#111-trusted_key_payload-与-trusted_key_options)
    - 11.2 [tpm2_seal_trusted() 封装流程](#112-tpm2_seal_trusted-封装流程)
    - 11.3 [tpm2_unseal_trusted() 解封流程](#113-tpm2_unseal_trusted-解封流程)
    - 11.4 [TPM2 key ASN.1 编码格式](#114-tpm2-key-asn1-编码格式)
    - 11.5 [多后端支持架构（TPM/TEE/CAAM/DCP）](#115-多后端支持架构tpmteecaamdcp)
12. [tpm_vtpm_proxy：虚拟 TPM](#12-tpm_vtpm_proxy虚拟-tpm)
    - 12.1 [vTPM 架构](#121-vtpm-架构)
    - 12.2 [proxy_dev 结构体](#122-proxy_dev-结构体)
    - 12.3 [通信协议](#123-通信协议)
13. [安全属性与权限控制](#13-安全属性与权限控制)
14. [调试与可观测性](#14-调试与可观测性)
15. [关键路径总结](#15-关键路径总结)
16. [search_nested_keyrings() 深度剖析](#16-search_nested_keyrings-深度剖析)
    - 16.1 [搜索上下文结构](#161-搜索上下文结构)
    - 16.2 [搜索算法的广度优先策略](#162-搜索算法的广度优先策略)
    - 16.3 [关联数组遍历机制](#163-关联数组遍历机制)
    - 16.4 [搜索迭代器与状态检查](#164-搜索迭代器与状态检查)
17. [密钥权限模型深度分析](#17-密钥权限模型深度分析)
    - 17.1 [key_perm_t 的 32 位结构](#171-key_perm_t-的-32-位结构)
    - 17.2 [key_task_permission() 实现细节](#172-key_task_permission-实现细节)
    - 17.3 [possessor 权限的特殊性](#173-possessor-权限的特殊性)
    - 17.4 [key_validate() 有效性检查](#174-key_validate-有效性检查)
18. [encrypted key 深度分析](#18-encrypted-key-深度分析)
    - 18.1 [encrypted_key_payload 结构](#181-encrypted_key_payload-结构)
    - 18.2 [datablob 格式解析](#182-datablob-格式解析)
    - 18.3 [加密与解密流程](#183-加密与解密流程)
    - 18.4 [HMAC 完整性保护](#184-hmac-完整性保护)
    - 18.5 [ecryptfs / enc32 格式扩展](#185-ecryptfs--enc32-格式扩展)
19. [TPM 1.2 trusted key 深度分析](#19-tpm-12-trusted-key-深度分析)
    - 19.1 [OSAP 会话机制](#191-osap-会话机制)
    - 19.2 [TSS_authhmac / TSS_rawhmac 实现](#192-tss_authhmac--tss_rawhmac-实现)
    - 19.3 [TPM 1.2 seal/unseal 流程](#193-tpm-12-sealunseal-流程)
20. [TPM 硬件接口：TIS 与 CRB](#20-tpm-硬件接口tis-与-crb)
    - 20.1 [TIS（TPM Interface Specification）](#201-tistpm-interface-specification)
    - 20.2 [CRB（Command Response Buffer）接口](#202-crbcommand-response-buffer接口)
    - 20.3 [两种接口的对比](#203-两种接口的对比)
21. [TPM2 HMAC 会话安全机制深度分析](#21-tpm2-hmac-会话安全机制深度分析)
    - 21.1 [tpm2_auth 结构体详解](#211-tpm2_auth-结构体详解)
    - 21.2 [NULL seed 主密钥派生](#212-null-seed-主密钥派生)
    - 21.3 [ECDH 盐加密密钥协商](#213-ecdh-盐加密密钥协商)
    - 21.4 [会话 HMAC 计算流程](#214-会话-hmac-计算流程)
22. [持久化密钥环（persistent keyring）](#22-持久化密钥环persistent-keyring)
    - 22.1 [persistent keyring 与 user keyring 的区别](#221-persistent-keyring-与-user-keyring-的区别)
    - 22.2 [keyctl_get_persistent() 实现](#222-keyctl_get_persistent-实现)
23. [密钥环垃圾回收机制](#23-密钥环垃圾回收机制)
    - 23.1 [GC 触发条件](#231-gc-触发条件)
    - 23.2 [key_garbage_collector() 工作流程](#232-key_garbage_collector-工作流程)
24. [KEYCTL_DH_COMPUTE：密钥内 DH 运算](#24-keyctl_dh_compute密钥内-dh-运算)
25. [安全启动与密钥撤销](#25-安全启动与密钥撤销)
    - 25.1 [Secure Boot 密钥链](#251-secure-boot-密钥链)
    - 25.2 [UEFI 密钥数据库与 MOK](#252-uefi-密钥数据库与-mok)
    - 25.3 [密钥撤销（revocation）机制](#253-密钥撤销revocation机制)
    - 25.4 [IMA 黑名单与证书吊销](#254-ima-黑名单与证书吊销)
26. [TPM PCR Policy 绑定机制](#26-tpm-pcr-policy-绑定机制)
    - 26.1 [PolicyPCR 原理](#261-policypcr-原理)
    - 26.2 [内核中 policy 的传递方式](#262-内核中-policy-的传递方式)
    - 26.3 [与 trusted key 的结合](#263-与-trusted-key-的结合)
27. [TPM 设备节点与 Resource Manager](#27-tpm-设备节点与-resource-manager)
    - 27.1 [/dev/tpm0 与 /dev/tpmrm0](#271-devtpm0-与-devtpmrm0)
    - 27.2 [TPM2 上下文管理（tpm2-space）](#272-tpm2-上下文管理tpm2-space)
28. [TPM sysfs 接口](#28-tpm-sysfs-接口)
29. [PKCS#11 与内核密钥链集成](#29-pkcs11-与内核密钥链集成)
    - 29.1 [内核侧非对称密钥操作接口](#291-内核侧非对称密钥操作接口)
    - 29.2 [keyctl_pkey_* 系列操作](#292-keyctl_pkey_-系列操作)
    - 29.3 [TPM 密钥与 PKCS#11 的映射](#293-tpm-密钥与-pkcs11-的映射)
30. [网络命名空间与密钥隔离](#30-网络命名空间与密钥隔离)
31. [关键路径总结（扩展）](#31-关键路径总结扩展)
32. [附录：关键文件索引（完整版）](#32-附录关键文件索引完整版)

---

## 1. 总体架构概览

Linux 内核 Key Management（密钥管理）子系统由 David Howells（Red Hat）设计，提供内核内部及用户态程序访问的通用密钥存储与检索机制。TPM（Trusted Platform Module，可信平台模块）子系统则为系统提供硬件级别的信任根（Root of Trust）。两者通过 Trusted Key 类型深度集成。

```
  用户态                                    内核态
  =========================================  ====================================
  keyctl(2) / add_key(2) / request_key(2)  -->  security/keys/keyctl.c
                                                 security/keys/key.c
  /sbin/request-key (upcall)               -->  security/keys/request_key.c
                                                 security/keys/process_keys.c

  密钥环层次（由内核维护）:
  +----------------------------------------------------------+
  |  .builtin_trusted_keys  [内核编译嵌入的 CA 证书]           |
  |  .secondary_trusted_keys [运行时信任链扩展]                |
  |  .machine (MokList / UEFI DB)                             |
  |  .platform [平台固件密钥]                                  |
  |  .ima / .ima_blacklist  [IMA/EVM 策略验证]                 |
  |                                                           |
  |  _uid.1000      [用户 UID 密钥环]                          |
  |    _uid_ses.1000 [用户会话密钥环]                          |
  |      thread_keyring (_tid)  [线程级]                       |
  |      process_keyring (_pid) [进程级]                       |
  |      session_keyring        [会话级]                       |
  +----------------------------------------------------------+

  TPM 子系统架构:
  +-----------------------------------------------------+
  |  drivers/char/tpm/                                   |
  |    tpm-chip.c       设备注册/注销                    |
  |    tpm-interface.c  传输层抽象                       |
  |    tpm1-cmd.c       TPM 1.2 命令集                   |
  |    tpm2-cmd.c       TPM 2.0 命令集 (PCR/随机数等)   |
  |    tpm2-sessions.c  HMAC/Policy 会话管理             |
  |    tpm_vtpm_proxy.c 虚拟 TPM 代理                    |
  |    tpm_tis_core.c   TIS 接口驱动 (物理 TPM)          |
  |    tpm_crb.c        CRB 接口驱动 (TPM 2.0 新接口)   |
  |                                                      |
  |  security/keys/trusted-keys/                         |
  |    trusted_core.c   trusted key 类型注册入口         |
  |    trusted_tpm2.c   TPM2 seal/unseal 实现            |
  |    trusted_tpm1.c   TPM1 seal/unseal 实现            |
  |    trusted_tee.c    TEE 后端                         |
  |    trusted_caam.c   CAAM (NXP) 后端                  |
  +-----------------------------------------------------+
```

---

## 2. Key Management 基础

### 2.1 struct key：内核密钥对象

核心数据结构定义在 `include/linux/key.h`，第 195 行起：

```c
struct key {
    refcount_t      usage;          /* 引用计数 */
    key_serial_t    serial;         /* 唯一序列号 (int32_t，随机分配) */
    union {
        struct list_head graveyard_link;
        struct rb_node   serial_node; /* 挂入 key_serial_tree 红黑树 */
    };
    struct rw_semaphore sem;        /* 并发控制：change vs change */
    struct key_user    *user;       /* 所属用户的配额记录 */
    void               *security;  /* LSM 安全数据 (SELinux label 等) */
    union {
        time64_t expiry;            /* 过期时间 (0 = 永不过期) */
        time64_t revoked_at;        /* 撤销时间 */
    };
    time64_t    last_used_at;       /* LRU 驱逐使用时间 */
    kuid_t      uid;
    kgid_t      gid;
    key_perm_t  perm;               /* 32-bit 权限掩码 */
    unsigned short quotalen;        /* 占用配额字节数 */
    unsigned short datalen;         /* 实际 payload 长度 */
    short       state;              /* KEY_IS_UNINSTANTIATED / KEY_IS_POSITIVE / 负值=拒绝 */
    unsigned long flags;            /* 状态位标志 */

    union {
        struct keyring_index_key index_key; /* 用于 keyring 搜索的索引键 */
        struct {
            unsigned long   hash;
            unsigned long   len_desc;
            struct key_type *type;          /* 指向 key_type 注册实例 */
            struct key_tag  *domain_tag;
            char            *description;  /* 人类可读描述字符串 */
        };
    };

    union {
        union key_payload payload;          /* 普通 key 的 payload */
        struct {
            struct list_head  name_link;    /* keyring 的命名链表节点 */
            struct assoc_array keys;        /* keyring 存储其他 key 的关联数组 */
        };
    };

    struct key_restriction *restrict_link;  /* 仅 keyring 有效：限制链接规则 */
};
```

**flags 位含义**（`include/linux/key.h`，第 229-239 行）：

| 位 | 宏名 | 含义 |
|----|------|------|
| 0  | KEY_FLAG_DEAD | key type 已被删除（模块卸载时设置） |
| 1  | KEY_FLAG_REVOKED | 密钥已被撤销 |
| 2  | KEY_FLAG_IN_QUOTA | 该 key 计入用户配额 |
| 3  | KEY_FLAG_USER_CONSTRUCT | 正在用户态构造中 |
| 5  | KEY_FLAG_INVALIDATED | 已被强制失效 |
| 6  | KEY_FLAG_BUILTIN | 内核内置（不受配额限制） |
| 8  | KEY_FLAG_KEEP | 不得被 GC 回收 |
| 9  | KEY_FLAG_UID_KEYRING | 用户/用户会话密钥环标记 |

**权限掩码（key_perm_t，32位）**结构（`include/linux/key.h`，第 40-70 行）：

```
  位 31-24: possessor 权限   (KEY_POS_VIEW/READ/WRITE/SEARCH/LINK/SETATTR)
  位 23-16: user 权限        (KEY_USR_VIEW/READ/WRITE/SEARCH/LINK/SETATTR)
  位 15-8:  group 权限       (KEY_GRP_VIEW/READ/WRITE/SEARCH/LINK/SETATTR)
  位  7-0:  other 权限       (KEY_OTH_VIEW/READ/WRITE/SEARCH/LINK/SETATTR)
```

每个权限组内含6种操作：VIEW（查看属性）、READ（读取内容）、WRITE（更新/添加）、SEARCH（搜索）、LINK（链接引用）、SETATTR（修改属性）。

### 2.2 key_type：密钥类型系统

`key_type` 是面向对象设计的类型系统核心，每种 key 类型向内核注册一个 `struct key_type` 实例。定义在 `include/linux/key-type.h`。

keyring 类型本身即通过此机制实现，位于 `security/keys/keyring.c`，第 84 行：

```c
struct key_type key_type_keyring = {
    .name       = "keyring",
    .def_datalen = 0,
    .preparse   = keyring_preparse,
    .free_preparse = keyring_free_preparse,
    .instantiate = keyring_instantiate,
    .revoke     = keyring_revoke,
    .destroy    = keyring_destroy,
    .describe   = keyring_describe,
    .read       = keyring_read,
};
```

所有已注册的 key type 挂在全局链表 `key_types_list`（`security/keys/key.c`，第 31 行），由读写信号量 `key_types_sem` 保护。

### 2.3 key_user：配额管理

`key_user` 记录每个 UID 的密钥使用情况，挂在全局红黑树 `key_user_tree`（`security/keys/key.c`，第 23 行）。

配额限制（`security/keys/key.c`，第 26-29 行）：

```c
unsigned int key_quota_root_maxkeys  = 1000000;  /* root 最多密钥数 */
unsigned int key_quota_root_maxbytes = 25000000; /* root 最大 payload 字节 */
unsigned int key_quota_maxkeys       = 200;      /* 普通用户最多密钥数 */
unsigned int key_quota_maxbytes      = 20000;    /* 普通用户最大 payload 字节 */
```

`key_user_lookup()` 函数（第 50 行）在红黑树中查找或新建某 UID 的 `key_user` 记录，采用分两趟的算法避免锁持有期间分配内存。

### 2.4 密钥的生命周期

```
  key_alloc()          分配 struct key，分配序列号，LSM hook
       |
  key_instantiate()    填充 payload，设置 KEY_IS_POSITIVE 状态
  或 key_reject()      设置为负值状态（拒绝状态，默认 60 秒超时）
       |
  [正常使用中]
  key_get() / key_put()  引用计数管理
       |
  key_revoke()         标记 KEY_FLAG_REVOKED，立即停止授权
  或 key_invalidate()  标记 KEY_FLAG_INVALIDATED，GC 立即回收
       |
  key_put() 引用降至 0 --> GC --> key type .destroy() --> kfree
```

关键实现：`security/keys/key.c`，`key_alloc()` 函数第 224 行使用 `kmem_cache_zalloc(key_jar, ...)` 从专用 slab 缓存分配，`key_alloc_serial()` 在第 133 行通过 `get_random_bytes()` 随机分配序列号后插入 `key_serial_tree`。

---

## 3. Keyring：密钥环机制

### 3.1 Keyring 的本质

Keyring 是一种特殊的密钥（type = "keyring"），其 payload 区域存储的是一个 `assoc_array`（关联数组）而非普通数据。通过 `struct key` 中的联合体实现：

```c
/* include/linux/key.h，第 261-268 行 */
union {
    union key_payload payload;          /* 普通 key 的数据载荷 */
    struct {
        struct list_head  name_link;    /* keyring 命名链表 */
        struct assoc_array keys;        /* <-- 这就是 keyring 的存储结构 */
    };
};
```

区分 keyring 与普通 key 的标记位在关联数组指针的最低位（`security/keys/keyring.c`，第 34 行）：

```c
#define KEYRING_PTR_SUBTYPE  0x2UL
```

若指针 bit1 置位，则该节点是一个嵌套 keyring；否则是普通 key。这两个辅助函数封装了该转换（`security/keys/keyring.c`，第 36-50 行）：

```c
static inline bool keyring_ptr_is_keyring(const struct assoc_array_ptr *x)
{
    return (unsigned long)x & KEYRING_PTR_SUBTYPE;
}
static inline struct key *keyring_ptr_to_key(const struct assoc_array_ptr *x)
{
    void *object = assoc_array_ptr_to_leaf(x);
    return (struct key *)((unsigned long)object & ~KEYRING_PTR_SUBTYPE);
}
static inline void *keyring_key_to_ptr(struct key *key)
{
    if (key->type == &key_type_keyring)
        return (void *)((unsigned long)key | KEYRING_PTR_SUBTYPE);
    return key;
}
```

**命名与发布**：keyring 名称不以 `.` 开头时会被发布到 `user_namespace->keyring_name_list`（`security/keys/keyring.c`，第 107-118 行），允许通过 `KEYCTL_JOIN_SESSION_KEYRING` 按名称查找。以 `.` 开头的 keyring（如 `.builtin_trusted_keys`）是私有系统密钥环，不发布到命名空间列表，无法通过名称搜索到。

### 3.2 关联数组索引结构

Keyring 内部使用 `assoc_array` 实现快速查找，索引键由 `struct keyring_index_key` 定义（`include/linux/key.h`，第 114-132 行）：

```c
struct keyring_index_key {
    unsigned long   hash;         /* 预计算的哈希值 */
    union {
        struct {
            u16  desc_len;
            char desc[sizeof(long) - 2]; /* 描述的前几个字符（快速比较用） */
        };
        unsigned long x;
    };
    struct key_type   *type;          /* key 类型指针 */
    struct key_tag    *domain_tag;    /* 网络命名空间隔离域 */
    const char        *description;  /* 完整描述字符串 */
};
```

**哈希函数实现**（`security/keys/keyring.c`，第 163-208 行）：

`hash_key_type_and_desc()` 使用 `mult_64x32_and_fold()` 辅助函数实现哈希计算：

```c
static u64 mult_64x32_and_fold(u64 x, u32 y)
{
    u64 hi = (u64)(u32)(x >> 32) * y;
    u64 lo = (u64)(u32)(x) * y;
    return lo + ((u64)(u32)hi << 32) + (u32)(hi >> 32);
}
```

哈希计算过程：
1. 以 type 指针为种子，乘以 `(desc_len + 13)`，再乘以魔数 9207
2. 将 domain_tag 指针折叠进去，再乘以 9207
3. 对 description 字节按 4 字节一组循环折叠（乘以 9207）

**关键设计约束**：keyring 类型的 key 与非 keyring 类型的 key 在关联数组的哈希分布上刻意分离（第 203-206 行）——所有 keyring 的哈希值的最低 4 位强制为 0，所有非 keyring 的最低 4 位保证非 0。这使得搜索嵌套 keyring 时，只需遍历关联数组根节点的 slot[0]（最低位 = 0 的分支），无需全树扫描。

**深度限制**（`security/keys/keyring.c`，第 28 行）：

```c
#define KEYRING_SEARCH_MAX_DEPTH 6
```

搜索时最多遍历 6 层嵌套 keyring，防止循环引用导致无限递归。

**关联数组操作回调表**（第 395-401 行）：

```c
static const struct assoc_array_ops keyring_assoc_array_ops = {
    .get_key_chunk        = keyring_get_key_chunk,
    .get_object_key_chunk = keyring_get_object_key_chunk,
    .compare_object       = keyring_compare_object,
    .diff_objects         = keyring_diff_objects,
    .free_object          = keyring_free_object,
};
```

`keyring_get_key_chunk()` 函数（第 268-301 行）将索引键分解为 machine word 大小的块，按 level 返回不同字段：level 0 返回哈希值，level 1 返回 x 字段（含 desc_len 和 desc 前缀），level 2 返回 type 指针，level 3 返回 domain_tag 指针，level 4 以上依次返回 description 的后续字节。

`keyring_diff_objects()` 函数（第 325-382 行）逐字段比较两个索引键，返回第一个不同位的位置编号，用于在关联数组中定位插入点。

### 3.3 预定义密钥环体系

Linux 提供多个预定义密钥环，通过负数 ID 作为特殊快捷方式（`include/uapi/linux/keyctl.h`，第 19-26 行）：

```
KEY_SPEC_THREAD_KEYRING       (-1)  : 线程独占，fork/exec 不继承
KEY_SPEC_PROCESS_KEYRING      (-2)  : 同进程所有线程共享
KEY_SPEC_SESSION_KEYRING      (-3)  : 登录会话内所有进程共享
KEY_SPEC_USER_KEYRING         (-4)  : UID 级别持久化密钥环 (_uid.UID)
KEY_SPEC_USER_SESSION_KEYRING (-5)  : UID 默认会话密钥环 (_uid_ses.UID)
KEY_SPEC_GROUP_KEYRING        (-6)  : GID 级别（目前未全实现）
KEY_SPEC_REQKEY_AUTH_KEY      (-7)  : request_key 授权密钥
KEY_SPEC_REQUESTOR_KEYRING    (-8)  : request_key 目标密钥环
```

系统级密钥环（不挂载于进程，而是全局变量，位于 `certs/system_keyring.c`）：

```
.builtin_trusted_keys    : 内核编译时嵌入的根 CA 证书
.secondary_trusted_keys  : 运行时可追加的信任链
.machine                 : MOK (Machine Owner Key) 来自 UEFI
.platform                : 平台固件密钥（UEFI DB）
```

IMA/EVM 专用密钥环（`security/integrity/ima/ima_mok.c`，第 36 行）：

```
.ima_blacklist           : IMA 黑名单密钥环（拒绝被吊销的证书）
```

### 3.4 进程密钥环的创建与安装

线程密钥环（`_tid`）的安装，`security/keys/process_keys.c`，第 221 行：

```c
int install_thread_keyring_to_cred(struct cred *new)
{
    struct key *keyring;

    if (new->thread_keyring)   /* 已存在则复用 */
        return 0;

    keyring = keyring_alloc("_tid", new->uid, new->gid, new,
                            KEY_POS_ALL | KEY_USR_VIEW,
                            KEY_ALLOC_QUOTA_OVERRUN,   /* 允许超配额 */
                            NULL, NULL);
    ...
    new->thread_keyring = keyring;
    return 0;
}
```

用户/用户会话密钥环的查找与创建（`security/keys/process_keys.c`，第 74 行）：

- 用户密钥环名称格式：`_uid.UID`（如 `_uid.1000`）
- 用户会话密钥环名称格式：`_uid_ses.UID`（如 `_uid_ses.1000`）
- 两者都挂在全局 `.user_reg` 注册表下
- user_session keyring 链接到 uid keyring（第 141 行：`key_link(session_keyring, uid_keyring)`）

密钥环搜索顺序（由外到内）：
```
thread_keyring --> process_keyring --> session_keyring --> user_keyring
```

---

## 4. keyctl 系统调用

### 4.1 基础系统调用：add_key / request_key / keyctl

内核提供三个密钥管理系统调用，均实现于 `security/keys/keyctl.c`：

**add_key(2)**（第 74 行）：

```c
SYSCALL_DEFINE5(add_key,
    const char __user *, _type,        /* key 类型名称 */
    const char __user *, _description, /* key 描述字符串 */
    const void __user *, _payload,     /* payload 数据 */
    size_t, plen,                      /* payload 长度 */
    key_serial_t, ringid)              /* 目标 keyring ID */
```

核心逻辑：
1. 从用户态复制 type/description/payload 数据
2. 通过 `lookup_user_key(ringid, KEY_LOOKUP_CREATE, KEY_NEED_WRITE)` 找到目标 keyring
3. 调用 `key_create_or_update()` 创建或更新密钥
4. 返回新 key 的序列号

**keyctl(2)**：根据 `option` 参数分发到各子功能。

### 4.2 keyctl 命令详解

所有命令定义在 `include/uapi/linux/keyctl.h`，第 39-72 行：

| 命令值 | 宏名 | 功能描述 |
|--------|------|----------|
| 0  | KEYCTL_GET_KEYRING_ID | 获取特殊 keyring 的序列号，可触发自动创建 |
| 1  | KEYCTL_JOIN_SESSION_KEYRING | 加入或创建命名的会话密钥环 |
| 2  | KEYCTL_UPDATE | 更新 key 的 payload |
| 3  | KEYCTL_REVOKE | 撤销 key（设置 KEY_FLAG_REVOKED） |
| 4  | KEYCTL_CHOWN | 修改 key 的 UID/GID |
| 5  | KEYCTL_SETPERM | 设置 key 的权限掩码 |
| 6  | KEYCTL_DESCRIBE | 获取 key 的描述信息（返回格式化字符串） |
| 7  | KEYCTL_CLEAR | 清空 keyring 内容 |
| 8  | KEYCTL_LINK | 将 key 链接到 keyring |
| 9  | KEYCTL_UNLINK | 从 keyring 中移除 key |
| 10 | KEYCTL_SEARCH | 在 keyring 树中搜索 key |
| 11 | KEYCTL_READ | 读取 key 的 payload 或 keyring 内容 |
| 12 | KEYCTL_INSTANTIATE | 完成 key 的构造（userspace 实例化） |
| 13 | KEYCTL_NEGATE | 将 key 标记为否定（key 不存在） |
| 14 | KEYCTL_SET_REQKEY_KEYRING | 设置 request_key 的默认目标 keyring |
| 15 | KEYCTL_SET_TIMEOUT | 设置 key 的生存时间 |
| 16 | KEYCTL_ASSUME_AUTHORITY | 获取 request_key 的构造权限 |
| 17 | KEYCTL_GET_SECURITY | 获取 LSM 安全标签 |
| 18 | KEYCTL_SESSION_TO_PARENT | 将当前会话密钥环传递给父进程 |
| 19 | KEYCTL_REJECT | 拒绝 key 的构造请求 |
| 21 | KEYCTL_INVALIDATE | 立即使 key 失效（比 REVOKE 更彻底） |
| 22 | KEYCTL_GET_PERSISTENT | 获取用户的持久化密钥环 |
| 23 | KEYCTL_DH_COMPUTE | 计算 Diffie-Hellman 共享密钥 |
| 24-28 | KEYCTL_PKEY_* | 非对称密钥操作（加密/解密/签名/验证） |
| 29 | KEYCTL_RESTRICT_KEYRING | 对 keyring 应用链接限制策略 |
| 32 | KEYCTL_WATCH_KEY | 监视 key/keyring 的变化事件 |

### 4.3 特殊 keyring ID 快捷方式

```
KEYCTL_GET_KEYRING_ID 的典型用法：
  keyctl(KEYCTL_GET_KEYRING_ID, KEY_SPEC_SESSION_KEYRING, 1)
                                                          ^
                                                          create=1 表示不存在时自动创建
```

传入负值 ID（如 `KEY_SPEC_THREAD_KEYRING = -1`）时，内核在 `lookup_user_key()` 中通过 `key_get_*_keyring()` 系列函数解析到实际的 `struct key *`。

---

## 5. Key 类型详解

### 5.1 user / logon 类型

- **user**：最基本的 key 类型，payload 为任意二进制数据（最大 32767 字节）。可被 `keyctl read` 读回到用户态。实现于 `security/keys/user_defined.c`。
- **logon**：与 `user` 相同的 payload 格式，但**不允许** `keyctl read`（payload 只写不读），用于存储密码等敏感数据，防止用户态泄露。

`key_type_user` 定义（`security/keys/user_defined.c`，第 23-33 行）：

```c
struct key_type key_type_user = {
    .name           = "user",
    .preparse       = user_preparse,
    .free_preparse  = user_free_preparse,
    .instantiate    = generic_key_instantiate,
    .update         = user_update,
    .revoke         = user_revoke,
    .destroy        = user_destroy,
    .describe       = user_describe,
    .read           = user_read,    /* user 类型有 read 操作 */
};
```

`key_type_logon` 定义（第 43-53 行）与 user 唯一区别是没有 `.read` 成员，并增加了 `vet_description` 钩子，强制描述字符串必须包含冒号（`:`），如 `logon:password` 格式。

**user_preparse() 的配额处理**（第 59-77 行）：

```c
int user_preparse(struct key_preparsed_payload *prep)
{
    struct user_key_payload *upayload;
    size_t datalen = prep->datalen;

    if (datalen == 0 || datalen > 32767 || !prep->data)
        return -EINVAL;

    upayload = kmalloc(sizeof(*upayload) + datalen, GFP_KERNEL);
    ...
    prep->quotalen = datalen;   /* 向配额系统声明占用字节数 */
    prep->payload.data[0] = upayload;
    upayload->datalen = datalen;
    memcpy(upayload->data, prep->data, datalen);
    return 0;
}
```

**user_update() 的 RCU 安全更新**（第 101-121 行）：旧的 payload 通过 `call_rcu(&zap->rcu, user_free_payload_rcu)` 延迟释放，使用 `kfree_sensitive()` 确保包含密钥材料的内存在释放前被安全清零。

用途区别：
```
  user    适合：TLS 会话密钥、Kerberos ticket 临时缓存
  logon   适合：文件系统加密密钥（如 ecryptfs/ext4 fscrypt）
```

### 5.2 asymmetric 类型（X.509 证书）

非对称密钥类型用于存储公钥或 X.509 证书。实现于 `crypto/asymmetric_keys/asymmetric_type.c`，由 `key_type_asymmetric` 注册。

关键特性：
- payload 通过 X.509 DER 格式数据实例化
- 支持 KEYCTL_PKEY_SIGN / KEYCTL_PKEY_VERIFY 操作
- description 自动设置为证书的 Subject Key Identifier（SKID）或 subject 哈希
- IMA 使用 `key_type_asymmetric` 来测量加入密钥环的证书（`security/integrity/ima/ima_asymmetric_keys.c`，第 36 行）

`ima_post_key_create_or_update()` 钩子（第 29 行）在 asymmetric key 加入任意 keyring 时自动触发 IMA 度量：

```c
void ima_post_key_create_or_update(struct key *keyring, struct key *key,
                                   const void *payload, size_t payload_len,
                                   unsigned long flags, bool create)
{
    if (key->type != &key_type_asymmetric)
        return;
    /* ... 触发 IMA buffer measurement ... */
    process_buffer_measurement(&nop_mnt_idmap, NULL, payload, payload_len,
                               keyring->description, KEY_CHECK, ...);
}
```

### 5.3 trusted 类型（TPM 封装）

Trusted key 由硬件（TPM 或 TEE 等）封装保护，实现于 `security/keys/trusted-keys/`。key 的明文材料**只在 TPM 内部存在**，内核只持有加密后的 blob。

详细内容见第 11 节。

### 5.4 encrypted 类型

`encrypted` key 用于在用户空间不可见的情况下加密存储任意内容，其加密密钥来自 `trusted` key 或 `user` key。实现于 `security/keys/encrypted-keys/`。

典型用途：dm-crypt/LUKS2 使用 encrypted key，其 master key 由 trusted key（TPM 封装）保护，形成密钥层次链：

```
  TPM sealed blob
       |
  trusted key (内存中的明文)
       |
  encrypted key master  (用 trusted key 加密)
       |
  encrypted key data  (dm-crypt volume key)
```

---

## 6. request_key 按需加载机制

### 6.1 内核侧 request_key()

`request_key()` 是内核其他子系统（如网络、文件系统）按需索取密钥的接口，定义于 `include/linux/key.h`，第 347 行：

```c
static inline struct key *request_key(struct key_type *type,
                                      const char *description,
                                      const char *callout_info)
{
    return request_key_tag(type, description, NULL, callout_info);
}
```

`callout_info` 若非 NULL，则在 keyring 中找不到密钥时触发 upcall（调用 `/sbin/request-key`）。

网络命名空间感知版本（`include/linux/key.h`，第 370 行）：

```c
#define request_key_net(type, description, net, callout_info) \
    request_key_tag(type, description, net->key_domain, callout_info)
```

不同命名空间的 key 通过 `domain_tag` 区隔，同一 description 在不同 net namespace 中可存储不同内容的 key。

### 6.2 用户态 /sbin/request-key 流程

当内核在 keyring 树中找不到目标密钥时，触发 upcall（`security/keys/request_key.c`，第 118 行）：

```c
static int call_sbin_request_key(struct key *authkey, void *aux)
{
    static char const request_key[] = "/sbin/request-key";
    /* 命令行格式：
     *   /sbin/request-key <operation> <key> <uid> <gid>
     *                     <keyring> <keyring> <keyring>
     */
    argv[0] = (char *)request_key;
    argv[1] = (char *)rka->op;           /* "create" / "instantiate" 等 */
    argv[2] = key_str;                   /* 目标 key 序列号 */
    argv[3] = uid_str;
    argv[4] = gid_str;
    argv[5] = keyring_str[0];            /* thread keyring */
    argv[6] = keyring_str[1];            /* process keyring */
    argv[7] = keyring_str[2];            /* session keyring */
    argv[8] = NULL;

    return call_usermodehelper_keys(request_key, argv, envp,
                                    keyring, UMH_WAIT_PROC);
}
```

`call_usermodehelper_keys()` 在 fork 出的内核线程执行 `execve` 前，通过 `umh_keys_init()` 将指定的会话密钥环安装到新进程的 cred 中，使 `/sbin/request-key` 进程能访问到授权密钥。

### 6.3 授权密钥（auth key）机制

为了让 `/sbin/request-key` 能安全地实例化密钥，内核创建一个临时的 `request_key_auth` 类型的**授权密钥**。此机制防止授权令牌被其他进程滥用：

```
内核:  create auth_key --> 放入 keyring --> fork /sbin/request-key
            |
用户态: /sbin/request-key 使用 KEYCTL_ASSUME_AUTHORITY(auth_key_serial)
              获得构造权限 --> 调用 KEYCTL_INSTANTIATE 填充 payload
            |
内核:  key_instantiate_and_link() --> 撤销 auth_key --> 唤醒等待者
```

`complete_request_key()` 函数（`security/keys/request_key.c`，第 59 行）在构造完成后调用 `key_revoke(authkey)` 立即撤销授权密钥。

缓存机制（`CONFIG_KEYS_REQUEST_CACHE`）：每个任务结构体（`struct task_struct`）中有 `cached_requested_key` 字段，缓存最近一次 `request_key` 的结果，通过 `TIF_NOTIFY_RESUME` 标志在进程返回用户态时清除。

---

## 7. 系统密钥环与 IMA/EVM 集成

### 7.1 系统级密钥环层次

`certs/system_keyring.c` 管理系统级密钥环。这些密钥环在内核启动时初始化，不属于任何进程：

```c
/* certs/system_keyring.c，第 20-29 行 */
static struct key *builtin_trusted_keys;       /* 编译嵌入 CA */
#ifdef CONFIG_SECONDARY_TRUSTED_KEYRING
static struct key *secondary_trusted_keys;     /* 运行时信任链 */
#endif
#ifdef CONFIG_INTEGRITY_MACHINE_KEYRING
static struct key *machine_trusted_keys;       /* MOK 机器主人密钥 */
#endif
#ifdef CONFIG_INTEGRITY_PLATFORM_KEYRING
static struct key *platform_trusted_keys;      /* 平台固件密钥 */
#endif
```

密钥环信任层次（箭头表示"可以为其签名/授权"）：

```
  .builtin_trusted_keys
         |
         +---> .secondary_trusted_keys  <--- .machine (MOK)
                       |
                       +---> 用户追加的受信任证书（add_to_secondary_keyring）

  验证时检查顺序：builtin --> secondary --> machine --> platform
```

`restrict_link_by_builtin_trusted()`（第 45 行）确保只有被内置 CA 签名的密钥才能加入 `.secondary_trusted_keys`。

`add_to_secondary_keyring()` 函数（第 165 行）是追加证书到 secondary keyring 的接口：

```c
void __init add_to_secondary_keyring(const char *source,
                                     const void *data, size_t len)
{
    key = key_create_or_update(make_key_ref(secondary_trusted_keys, 1),
                               "asymmetric",
                               NULL, data, len, perm,
                               KEY_ALLOC_NOT_IN_QUOTA);
}
```

### 7.2 IMA 对 Keyring 的使用

IMA（Integrity Measurement Architecture）通过以下两种方式与 keyring 集成：

**1. 密钥度量（Key Measurement）**：

`ima_post_key_create_or_update()`（`security/integrity/ima/ima_asymmetric_keys.c`，第 29 行）在每次 asymmetric key 加入任意 keyring 时被 LSM hook 触发，将公钥数据本身作为测量事件记录进 IMA 测量日志。

这确保 TPM PCR 中可以反映哪些密钥进入了哪些密钥环，形成完整的可信度量链。

**2. IMA 黑名单密钥环**：

`ima_mok.c`（第 36 行）创建 `.ima_blacklist` 密钥环：

```c
ima_blacklist_keyring = keyring_alloc(".ima_blacklist",
    KUIDT_INIT(0), KGIDT_INIT(0), current_cred(),
    (KEY_POS_ALL & ~KEY_POS_SETATTR) |
    KEY_USR_VIEW | KEY_USR_READ | KEY_USR_WRITE | KEY_USR_SEARCH,
    KEY_ALLOC_NOT_IN_QUOTA | KEY_ALLOC_SET_KEEP,
    restriction, NULL);
```

其限制函数为 `restrict_link_by_builtin_trusted`，只有被内置 CA 签名的证书才能加入黑名单，防止攻击者伪造吊销记录。

### 7.3 密钥环限制机制（restrict_link）

`struct key_restriction`（`include/linux/key.h`，第 176-180 行）定义密钥环的访问控制策略：

```c
struct key_restriction {
    key_restrict_link_func_t check;   /* 检查函数指针 */
    struct key *key;                  /* 可选：限制相关的 key（如签名密钥） */
    struct key_type *keytype;
};
```

典型限制函数：

| 函数 | 作用 |
|------|------|
| `restrict_link_by_builtin_trusted` | 只允许被内置 CA 签名的 key |
| `restrict_link_by_signature` | 只允许被指定 keyring 中的 key 签名的 key |
| `restrict_link_by_builtin_and_secondary_trusted` | 允许内置或 secondary 签名 |
| `restrict_link_by_builtin_secondary_and_machine` | 额外允许 MOK 密钥签名 |
| `restrict_link_by_digsig_builtin` | 要求证书含有 digitalSignature 用途扩展 |
| `restrict_link_reject` | 拒绝所有链接（`security/keys/keyring.c`，第 554 行） |

`restrict_link_reject()` 的实现极简，始终返回 `-EPERM`，用于创建只读密钥环（不允许追加任何新密钥）。

---

## 8. TPM 子系统架构

### 8.1 TPM 1.2 vs TPM 2.0 架构差异

| 特性 | TPM 1.2 | TPM 2.0 |
|------|---------|---------|
| 命令格式 | 固定头部（tag + size + ordinal） | 扩展头部（增加 return_code 联合体） |
| 哈希算法 | 仅 SHA-1 | SHA-1/SHA-256/SHA-384/SHA-512/SM3 |
| PCR 数量 | 24 个 | 24 个（TPM2_PLATFORM_PCR = 24）|
| PCR 组织 | 单 Bank（SHA-1） | 多 Bank（每种 hash 一个 Bank）|
| 密钥层次 | 单一 SRK（Storage Root Key） | 多层级 Hierarchy（Owner/Platform/Endorsement/Null） |
| 会话 | OIAP/OSAP | HMAC session / Policy session / Trial session |
| 授权 | 密码或 HMAC（PCR 绑定） | 策略（PolicyPCR/PolicySigned/PolicyNV 等） |
| EK 证书 | RSA-2048 | RSA-2048 或 ECC P-256 |
| 内核驱动 | `drivers/char/tpm/tpm1-cmd.c` | `drivers/char/tpm/tpm2-cmd.c` |

TPM 1.2 命令处理通过 `tpm1_ordinal_duration[]`（`drivers/char/tpm/tpm1-cmd.c`，第 35 行）控制最大等待时间，共有 243 个命令条目，按 SHORT/MEDIUM/LONG 分级。

TPM 2.0 超时通过 `tpm2_ordinal_duration_map[]`（`drivers/char/tpm/tpm2-cmd.c`，第 57 行）维护，条目较少但精确：

```c
static const struct {
    unsigned long ordinal;
    unsigned long duration;
} tpm2_ordinal_duration_map[] = {
    {TPM2_CC_STARTUP,    750},
    {TPM2_CC_SELF_TEST,  3000},
    {TPM2_CC_PCR_EXTEND, 750},
    {TPM2_CC_CREATE,     30000},   /* Create 命令较慢 */
    ...
};
```

### 8.2 tpm_chip：设备抽象

`struct tpm_chip`（`include/linux/tpm.h`，第 153 行）是所有 TPM 设备的核心描述符：

```c
struct tpm_chip {
    struct device dev;          /* sysfs 设备节点 /sys/class/tpm/tpm0 */
    struct device devs;         /* resource manager 设备 /dev/tpmrm0 */
    struct cdev cdev;           /* 字符设备 /dev/tpm0 */
    struct cdev cdevs;          /* resource manager 字符设备 */

    struct rw_semaphore ops_sem;         /* 驱动卸载保护 */
    const struct tpm_class_ops *ops;     /* 驱动操作集 */

    struct tpm_bios_log log;             /* BIOS event log */
    unsigned int flags;                  /* TPM_CHIP_FLAG_* 标志集合 */
    int dev_num;                         /* /dev/tpm# 的编号 */

    struct mutex tpm_mutex;              /* 命令串行化互斥锁 */

    /* 超时配置（jiffies）*/
    unsigned long timeout_a;  /* 命令发送完成超时 */
    unsigned long timeout_b;  /* 命令响应超时（最长） */
    unsigned long timeout_c;  /* 状态查询超时 */
    unsigned long timeout_d;  /* 取消操作超时 */
    unsigned long duration[TPM_NUM_DURATIONS]; /* SHORT/MEDIUM/LONG/LONG_LONG */

    u32 nr_allocated_banks;
    struct tpm_bank_info allocated_banks[TPM2_MAX_PCR_BANKS]; /* PCR bank 信息 */

    struct tpm_space work_space;   /* TPM2 上下文空间管理 */
    u32 last_cc;                   /* 最近执行的命令码 */

#ifdef CONFIG_TCG_TPM2_HMAC
    /* HMAC 会话安全通信所需数据 */
    u8 null_key_context[TPM2_MAX_CONTEXT_SIZE];
    u8 null_key_name[TPM2_NAME_SIZE];
    u8 null_ec_key_x[EC_PT_SZ];
    u8 null_ec_key_y[EC_PT_SZ];
    struct tpm2_auth *auth;      /* 当前 HMAC 会话上下文 */
#endif
};
```

`tpm_bank_info`（第 76 行）描述每个 PCR Bank：

```c
struct tpm_bank_info {
    u16 alg_id;      /* TPM 算法 ID（如 TPM_ALG_SHA256 = 0x000B）*/
    u16 digest_size; /* 摘要大小（字节）*/
    u16 crypto_id;   /* Linux crypto 子系统 hash ID */
};
```

**TPM_CHIP_FLAG 标志位**（`include/linux/tpm.h`，第 345-358 行）：

| 标志 | 含义 |
|------|------|
| TPM_CHIP_FLAG_BOOTSTRAPPED | 初始化完成 |
| TPM_CHIP_FLAG_TPM2 | TPM 2.0 设备 |
| TPM_CHIP_FLAG_IRQ | 支持中断模式 |
| TPM_CHIP_FLAG_VIRTUAL | 虚拟 TPM |
| TPM_CHIP_FLAG_ALWAYS_POWERED | 始终在线（无空闲状态） |
| TPM_CHIP_FLAG_FIRMWARE_UPGRADE | 固件升级模式 |
| TPM_CHIP_FLAG_SUSPENDED | 已挂起 |
| TPM_CHIP_FLAG_HWRNG_DISABLED | 禁用硬件随机数 |
| TPM_CHIP_FLAG_SYNC | 同步模式（无中断，轮询） |

### 8.3 tpm_class_ops：驱动操作集

`struct tpm_class_ops`（`include/linux/tpm.h`，第 86 行）定义硬件无关的驱动抽象接口：

```c
struct tpm_class_ops {
    unsigned int flags;
    const u8 req_complete_mask;    /* 状态寄存器完成掩码 */
    const u8 req_complete_val;     /* 状态寄存器完成值 */
    bool (*req_canceled)(struct tpm_chip *chip, u8 status);
    int  (*recv)(struct tpm_chip *chip, u8 *buf, size_t len);       /* 接收响应 */
    int  (*send)(struct tpm_chip *chip, u8 *buf, size_t bufsiz,
                 size_t cmd_len);                                    /* 发送命令 */
    void (*cancel)(struct tpm_chip *chip);                          /* 取消当前操作 */
    u8   (*status)(struct tpm_chip *chip);                          /* 读取状态 */
    void (*update_timeouts)(struct tpm_chip *chip,
                            unsigned long *timeout_cap);
    void (*update_durations)(struct tpm_chip *chip,
                             unsigned long *duration_cap);
    int  (*go_idle)(struct tpm_chip *chip);                         /* 进入空闲态 */
    int  (*cmd_ready)(struct tpm_chip *chip);                       /* 准备发送 */
    int  (*request_locality)(struct tpm_chip *chip, int loc);       /* 申请 Locality */
    int  (*relinquish_locality)(struct tpm_chip *chip, int loc);    /* 释放 Locality */
    void (*clk_enable)(struct tpm_chip *chip, bool value);          /* 时钟控制 */
};
```

**Locality** 是 TCG 安全级别概念（0-4），值越高权限越大。Locality 4 仅 CPU microcode 可用，Locality 3 给 SINIT（Intel TXT），通常用户态驱动工作在 Locality 0。

TPM 命令发送流程（`drivers/char/tpm/tpm-chip.c`）：

```
tpm_transmit_cmd()
  --> tpm_try_get_ops()          获取 ops_sem 读锁
  --> tpm_request_locality()     调用 ops->request_locality()
  --> tpm_cmd_ready()            调用 ops->cmd_ready()
  --> ops->send()                发送 TPM 命令
  --> 等待响应（轮询或中断）
  --> ops->recv()                接收响应
  --> tpm_relinquish_locality()  释放 locality
  --> tpm_put_ops()              释放 ops_sem
```

---

## 9. PCR（平台配置寄存器）

### 9.1 PCR 语义与度量链

PCR（Platform Configuration Register）是 TPM 内部的特殊寄存器，共 24 个（PCR[0]–PCR[23]）。其核心设计特性：

- **只能扩展（Extend），不能直接写入**：PCR 新值 = Hash(PCR 旧值 || 新数据)
- **启动时清零**：TPM 加电后 PCR 清零，重启后自动恢复
- **不可伪造**：一旦扩展操作发生，任何人都无法还原历史状态

**度量链（Measurement Chain）**的形成过程：

```
  上电 --> PCR[N] = 0x000...0
                     |
         TPM_PCR_Extend(N, Hash(BIOS_code))
                     |
         PCR[N] = SHA256(0x000...0 || Hash(BIOS_code))
                     |
         TPM_PCR_Extend(N, Hash(bootloader))
                     |
         PCR[N] = SHA256(prev_PCR || Hash(bootloader))
                     |
         TPM_PCR_Extend(N, Hash(kernel_cmdline))
                     |
         PCR[N] = ... （不可逆累积）
```

TCG 规范定义的标准 PCR 用途：

| PCR | 用途 |
|-----|------|
| 0   | UEFI 固件代码 |
| 1   | UEFI 固件配置 |
| 2   | 可选 ROM 代码 |
| 3   | 可选 ROM 配置 |
| 4   | 引导程序代码（MBR/GPT） |
| 5   | 引导程序配置 |
| 6   | 唤醒事件 |
| 7   | Secure Boot 状态 |
| 8-9 | GRUB 命令行、内核 |
| 10  | IMA 度量日志 |
| 14  | MOK 数据库 |

内核 IMA 会通过 `tpm2_pcr_extend()` 将每次文件访问的哈希扩展到 PCR[10]，形成完整的运行时度量日志。

### 9.2 tpm2_pcr_extend() 实现

`drivers/char/tpm/tpm2-cmd.c`，第 184 行：

```c
int tpm2_pcr_extend(struct tpm_chip *chip, u32 pcr_idx,
                    struct tpm_digest *digests)
{
    struct tpm_buf buf;
    int rc;

    if (!disable_pcr_integrity) {
        rc = tpm2_start_auth_session(chip);   /* 建立 HMAC 保护会话 */
        ...
    }

    /* 构造 TPM2_CC_PCR_EXTEND 命令 (0x0182) */
    rc = tpm_buf_init(&buf, TPM2_ST_SESSIONS, TPM2_CC_PCR_EXTEND);

    if (!disable_pcr_integrity) {
        rc = tpm_buf_append_name(chip, &buf, pcr_idx, NULL);
        tpm_buf_append_hmac_session(chip, &buf, 0, NULL, 0);
    } else {
        tpm_buf_append_handle(chip, &buf, pcr_idx);
        tpm_buf_append_auth(chip, &buf, NULL, 0);
    }

    /* 追加所有 bank 的摘要值 */
    tpm_buf_append_u32(&buf, chip->nr_allocated_banks);
    for (i = 0; i < chip->nr_allocated_banks; i++) {
        tpm_buf_append_u16(&buf, digests[i].alg_id);
        tpm_buf_append(&buf, (const unsigned char *)&digests[i].digest,
                       chip->allocated_banks[i].digest_size);
    }

    if (!disable_pcr_integrity) {
        rc = tpm_buf_fill_hmac_session(chip, &buf);
    }

    rc = tpm_transmit_cmd(chip, &buf, 0, "attempting extend a PCR value");
    if (!disable_pcr_integrity)
        rc = tpm_buf_check_hmac_response(chip, &buf, rc);
    ...
}
```

**完整性保护**：默认启用 `CONFIG_TCG_TPM2_HMAC` 时，PCR Extend 操作通过 HMAC 会话保护，防止中间人攻击。模块参数 `disable_pcr_integrity=1` 可在调试时关闭此保护。

### 9.3 tpm2_pcr_read() 实现

读取 PCR 值通过 `TPM2_CC_PCR_READ`（0x017E）命令，响应包含 `tpm2_pcr_read_out` 结构体（第 97 行）：

```c
struct tpm2_pcr_read_out {
    __be32  update_cnt;          /* PCR 更新计数器 */
    __be32  pcr_selects_cnt;
    __be16  hash_alg;
    u8      pcr_select_size;
    u8      pcr_select[TPM2_PCR_SELECT_MIN]; /* PCR 选择位图（3字节=24位） */
    __be32  digests_cnt;
    __be16  digest_size;
    u8      digest[];            /* 实际摘要数据 */
} __packed;
```

PCR 位图编码：`pcr_select[pcr_idx >> 3] = 1 << (pcr_idx & 0x7)`，使用字节位图表示选择哪些 PCR。

---

## 10. TPM2 核心命令详解

### 10.1 命令结构与 tpm_buf

所有 TPM2 命令通过 `struct tpm_buf` 构建（`include/linux/tpm.h`，第 383 行）：

```c
struct tpm_buf {
    u32 flags;    /* TPM_BUF_OVERFLOW / TPM_BUF_TPM2B / TPM_BUF_BOUNDARY_ERROR */
    u32 length;   /* 当前已写入的字节数 */
    u8 *data;     /* 数据缓冲区 */
    u8 handles;   /* 已追加的 handle 数量 */
};
```

TPM 命令头格式（`struct tpm_header`，第 362 行）：

```
  偏移  大小  含义
  ----  ----  ------
  0     2     tag（TPM2_ST_NO_SESSIONS=0x8001 或 TPM2_ST_SESSIONS=0x8002）
  2     4     length（整个命令总字节数，big-endian）
  6     4     ordinal/return_code（命令码，big-endian）
```

`TPM_HEADER_SIZE = 10`（第 221 行）。

### 10.2 HMAC 会话与完整性保护

TPM 2.0 的 HMAC 会话（`TPM2_SE_HMAC = 0x00`）基于 Diffie-Hellman 密钥交换建立共享密钥。

`tpm_chip` 中存储 NULL key 的 EC 公钥信息（第 213-216 行）：

```c
u8 null_key_context[TPM2_MAX_CONTEXT_SIZE]; /* NULL seed 保存的上下文 */
u8 null_key_name[TPM2_NAME_SIZE];            /* NULL seed 的 name */
u8 null_ec_key_x[EC_PT_SZ];                 /* EC P-256 公钥 X 坐标 */
u8 null_ec_key_y[EC_PT_SZ];                 /* EC P-256 公钥 Y 坐标 */
```

会话协商流程：
```
  内核           TPM
  ------         ---
  TPM2_CC_START_AUTH_SESS (0x0176)
  ------------------------------------------------->
                 生成 TPM nonce + 派生 sessionKey
  <-------------------------------------------------
  使用 sessionKey 计算 HMAC
  命令 + HMAC
  ------------------------------------------------->
                 验证 HMAC + 执行命令
                 响应 + 响应 HMAC
  <-------------------------------------------------
  验证响应 HMAC
```

### 10.3 命令代码枚举（tpm2_command_codes）

完整枚举定义在 `include/linux/tpm.h`，第 267-294 行：

```c
enum tpm2_command_codes {
    TPM2_CC_FIRST                   = 0x011F,
    TPM2_CC_HIERARCHY_CONTROL       = 0x0121,
    TPM2_CC_CREATE_PRIMARY          = 0x0131,
    TPM2_CC_SELF_TEST               = 0x0143,
    TPM2_CC_STARTUP                 = 0x0144,
    TPM2_CC_SHUTDOWN                = 0x0145,
    TPM2_CC_NV_READ                 = 0x014E,
    TPM2_CC_CREATE                  = 0x0153,  /* 创建 key object */
    TPM2_CC_LOAD                    = 0x0157,  /* 加载 key blob */
    TPM2_CC_UNSEAL                  = 0x015E,  /* 解封 */
    TPM2_CC_CONTEXT_SAVE            = 0x0162,  /* 保存对象上下文 */
    TPM2_CC_FLUSH_CONTEXT           = 0x0165,  /* 刷出对象 */
    TPM2_CC_READ_PUBLIC             = 0x0173,  /* 读取公钥部分 */
    TPM2_CC_START_AUTH_SESS         = 0x0176,  /* 开始认证会话 */
    TPM2_CC_VERIFY_SIGNATURE        = 0x0177,
    TPM2_CC_GET_CAPABILITY          = 0x017A,
    TPM2_CC_GET_RANDOM              = 0x017B,  /* 获取随机数 */
    TPM2_CC_PCR_READ                = 0x017E,
    TPM2_CC_PCR_EXTEND              = 0x0182,
    TPM2_CC_CREATE_LOADED           = 0x0191,
    TPM2_CC_LAST                    = 0x0193,
};
```

永久句柄（`tpm2_permanent_handles`，第 297 行）：

```c
TPM2_RH_NULL = 0x40000007,   /* NULL 层次（临时对象父）*/
TPM2_RS_PW   = 0x40000009,   /* 密码授权的伪会话句柄 */
```

---

## 11. Trusted Key：TPM 封装密钥

### 11.1 trusted_key_payload 与 trusted_key_options

`include/keys/trusted-type.h`，第 30 行：

```c
struct trusted_key_payload {
    struct rcu_head rcu;
    unsigned int  key_len;           /* 明文密钥长度（32-128 字节）*/
    unsigned int  blob_len;          /* 加密 blob 长度 */
    unsigned char migratable;        /* 1=可迁移到其他 TPM，0=绑定到本 TPM */
    unsigned char old_format;        /* 1=使用旧格式（无 ASN.1 包装）*/
    unsigned char key[MAX_KEY_SIZE + 1];  /* MAX_KEY_SIZE=128：明文密钥 */
    unsigned char blob[MAX_BLOB_SIZE];    /* MAX_BLOB_SIZE=512：加密 blob */
};

struct trusted_key_options {
    uint16_t keytype;
    uint32_t keyhandle;          /* 父密钥 handle（如 0x81000001 SRK）*/
    unsigned char keyauth[TPM_DIGEST_SIZE];   /* 父密钥认证值（20字节）*/
    uint32_t blobauth_len;
    unsigned char blobauth[TPM_DIGEST_SIZE];  /* blob 认证值 */
    uint32_t pcrinfo_len;
    unsigned char pcrinfo[MAX_PCRINFO_SIZE];  /* PCR 绑定信息 */
    int pcrlock;                 /* 要锁定的 PCR 编号 */
    uint32_t hash;               /* 使用的哈希算法（crypto 子系统 ID）*/
    uint32_t policydigest_len;
    unsigned char policydigest[MAX_DIGEST_SIZE]; /* Policy 摘要（可选）*/
    uint32_t policyhandle;       /* 外部 Policy session handle（可选）*/
    void *private;               /* 后端私有数据 */
};
```

### 11.2 tpm2_seal_trusted() 封装流程

`security/keys/trusted-keys/trusted_tpm2.c`，第 232 行。封装过程构造 `TPM2_CC_CREATE`（0x0153）命令：

```
tpm2_seal_trusted()
  |
  +-- tpm_try_get_ops()            获取 TPM 操作锁
  +-- tpm2_start_auth_session()    建立 HMAC 保护会话
  |
  +-- 构造 TPM2_CC_CREATE 命令:
  |   +-- parent handle (options->keyhandle)
  |   +-- TPMS_AUTH_COMMAND (HMAC session + TPM2_SA_DECRYPT)
  |   |
  |   +-- inSensitive (TPM2B_SENSITIVE_CREATE):
  |   |   +-- userAuth: blobauth（用于后续 unseal 的密码）
  |   |   +-- data: payload->key（明文密钥材料）
  |   |
  |   +-- inPublic (TPMT_PUBLIC):
  |       +-- type: TPM_ALG_KEYEDHASH (0x0008)  <- 数据封装对象
  |       +-- nameAlg: hash（如 SHA256）
  |       +-- objectAttributes:
  |       |   +-- TPM2_OA_USER_WITH_AUTH  (若无 policy)
  |       |   +-- TPM2_OA_FIXED_TPM       (若非 migratable)
  |       |   +-- TPM2_OA_FIXED_PARENT    (若非 migratable)
  |       +-- authPolicy: policydigest（可选）
  |       +-- parameters: TPM_ALG_NULL（keyed hash）
  |
  +-- tpm_buf_fill_hmac_session()  HMAC 完整性保护
  +-- tpm_transmit_cmd()           发送命令
  +-- tpm_buf_check_hmac_response() 验证响应 HMAC
  |
  +-- tpm2_key_encode()            将 priv+pub blob 编码为 ASN.1
         --> payload->blob = ASN.1 DER 编码的 TPM2 key
```

**可迁移性控制**（第 296 行）：

```c
flags |= options->policydigest_len ? 0 : TPM2_OA_USER_WITH_AUTH;
flags |= payload->migratable ? 0 : (TPM2_OA_FIXED_TPM | TPM2_OA_FIXED_PARENT);
```

- `TPM2_OA_FIXED_TPM`：key 不能被导出到另一 TPM
- `TPM2_OA_FIXED_PARENT`：key 不能被重新父化

两者同时设置表示 key 完全绑定到当前 TPM 及其父密钥层次，是最强的不可迁移约束。

### 11.3 tpm2_unseal_trusted() 解封流程

`security/keys/trusted-keys/trusted_tpm2.c`，第 584 行：

```
tpm2_unseal_trusted()
  |
  +-- tpm2_load_cmd()              TPM2_CC_LOAD (0x0157)
  |   +-- tpm2_key_decode()        ASN.1 解码 blob --> priv/pub 分离
  |   +-- 构造 TPM2_CC_LOAD:
  |   |   +-- parent handle
  |   |   +-- HMAC session
  |   |   +-- private 部分（加密的敏感数据）
  |   |   +-- public 部分（公开属性）
  |   +-- 返回 blob_handle（临时 object handle）
  |
  +-- tpm2_unseal_cmd()            TPM2_CC_UNSEAL (0x015E)
  |   +-- 构造 TPM2_CC_UNSEAL:
  |   |   +-- blob_handle
  |   |   +-- HMAC session + SA_ENCRYPT（加密返回数据）
  |   |   +-- [可选] policyhandle（外部 Policy 授权）
  |   +-- 发送并验证 HMAC 响应
  |   +-- 解析响应中的明文数据 --> payload->key
  |
  +-- tpm2_flush_context()         TPM2_CC_FLUSH_CONTEXT 释放 blob_handle
```

`SA_ENCRYPT` 会话属性（`TPM2_SA_ENCRYPT = BIT(5)`，`include/linux/tpm.h`，第 409 行）确保解封出的明文数据在传输过程中由 HMAC 会话密钥加密，防止总线嗅探攻击。

### 11.4 TPM2 key ASN.1 编码格式

sealed blob 以 ASN.1 DER 格式存储，OID 为 `2.23.133.10.1.5`（TPMSealedData），实现于 `tpm2_key_encode()`（第 23 行）：

```
SEQUENCE {
    OID  2.23.133.10.1.5           -- TPMSealedData OID
    [0] BOOLEAN TRUE               -- emptyAuth（若无 blobauth）
    INTEGER  <keyhandle>           -- 父密钥 handle
    OCTET STRING  <public>         -- TPMT_PUBLIC 结构
    OCTET STRING  <private>        -- TPM2B_PRIVATE 结构（加密的 key 材料）
}
```

结构体 `tpm2_key_context`（第 93 行）用于解码时的上下文：

```c
struct tpm2_key_context {
    u32       parent;
    const u8 *pub;
    u32       pub_len;
    const u8 *priv;
    u32       priv_len;
};
```

### 11.5 多后端支持架构（TPM/TEE/CAAM/DCP）

`security/keys/trusted-keys/trusted_core.c` 提供统一的 trusted key 框架，通过 `trusted_key_ops` 接口支持多种硬件后端：

```c
static const struct trusted_key_source trusted_key_sources[] = {
#if defined(CONFIG_TRUSTED_KEYS_TPM)
    { "tpm",  &trusted_key_tpm_ops  },   /* TPM 1.2 / 2.0 */
#endif
#if defined(CONFIG_TRUSTED_KEYS_TEE)
    { "tee",  &trusted_key_tee_ops  },   /* ARM TrustZone TEE */
#endif
#if defined(CONFIG_TRUSTED_KEYS_CAAM)
    { "caam", &trusted_key_caam_ops },   /* NXP CAAM 安全处理器 */
#endif
#if defined(CONFIG_TRUSTED_KEYS_DCP)
    { "dcp",  &dcp_trusted_key_ops  },   /* NXP DCP（Data Co-Processor）*/
#endif
#if defined(CONFIG_TRUSTED_KEYS_PKWM)
    { "pkwm", &pkwm_trusted_key_ops },   /* Packet Key Wrap Mode */
#endif
};
```

`trusted_key_ops` 接口（`include/keys/trusted-type.h`，第 56 行）：

```c
struct trusted_key_ops {
    unsigned char migratable;   /* 该后端是否支持 key 迁移 */
    int (*init)(void);          /* 后端初始化 */
    int (*seal)(struct trusted_key_payload *p, char *datablob);   /* 封装 */
    int (*unseal)(struct trusted_key_payload *p, char *datablob); /* 解封 */
    int (*get_random)(unsigned char *key, size_t key_len);         /* 随机数 */
    void (*exit)(void);         /* 后端清理 */
};
```

静态调用（`DEFINE_STATIC_CALL_NULL`，第 56 行）用于最终选定的后端，避免运行时间接调用开销。通过内核模块参数 `trusted.source=tpm`（或 `tee`/`caam`）选择后端。

---

## 12. tpm_vtpm_proxy：虚拟 TPM

### 12.1 vTPM 架构

`drivers/char/tpm/tpm_vtpm_proxy.c` 实现了一个软件 vTPM 代理，允许用户态 TPM 仿真器（如 swtpm）通过 `/dev/vtpmX` 以 TPM 设备形式暴露给内核其他子系统。

```
  内核 TPM 子系统                                   用户态 TPM 仿真器
  ========================                         =====================
  tpm-core                                         swtpm / libtpms
  (tpm_transmit_cmd)
        |                                                  |
        v                                                  v
  vtpm_proxy_tpm_op_send()  -----fd(anon inode)----->  read(fd)
                                                       process
  vtpm_proxy_tpm_op_recv()  <----fd(anon inode)------  write(fd)
```

vTPM 通过 ioctl `VTPM_PROXY_IOC_NEW_DEV`（定义在 `include/linux/vtpm_proxy.h`）创建，返回一个 file descriptor 作为"服务端"接口，同时在内核注册一个 `/dev/tpmX` 字符设备作为"客户端"接口。

### 12.2 proxy_dev 结构体

`drivers/char/tpm/tpm_vtpm_proxy.c`，第 28 行：

```c
struct proxy_dev {
    struct tpm_chip *chip;    /* 关联的 tpm_chip 实例 */
    u32 flags;                /* VTPM_PROXY_FLAG_TPM2 等公开标志 */
    wait_queue_head_t wq;     /* 命令/响应同步等待队列 */
    struct mutex buf_lock;    /* 保护 buffer 和 state 的互斥锁 */

    long state;               /* 内部状态机 */
    /* 状态位：
     *   STATE_OPENED_FLAG        BIT(0)  服务端已连接
     *   STATE_WAIT_RESPONSE_FLAG BIT(1)  等待仿真器响应
     *   STATE_REGISTERED_FLAG    BIT(2)  tpm_chip 已注册
     *   STATE_DRIVER_COMMAND     BIT(3)  驱动内部命令
     */

    size_t req_len;           /* 待处理 TPM 命令长度 */
    size_t resp_len;          /* 仿真器响应长度 */
    u8 buffer[TPM_BUFSIZE];   /* 请求/响应共用缓冲区 */

    struct work_struct work;  /* 异步获取 TPM 超时参数的工作队列项 */
};
```

### 12.3 通信协议

**命令发送**（vtpm_proxy_tpm_op_send）：
1. 将 TPM 命令写入 `proxy_dev->buffer`
2. 设置 `req_len`，清除 resp_len
3. `wake_up_interruptible(&proxy_dev->wq)` 唤醒用户态读等待

**仿真器读取命令**（vtpm_proxy_fops_read，第 72 行）：
1. `wait_event_interruptible()` 等待 `req_len != 0`
2. `copy_to_user()` 复制命令到用户缓冲区
3. 设置 `STATE_WAIT_RESPONSE_FLAG`

**仿真器写入响应**（vtpm_proxy_fops_write，第 127 行）：
1. 检查 `STATE_WAIT_RESPONSE_FLAG`
2. `copy_from_user()` 复制响应到内核缓冲区
3. `wake_up_interruptible()` 通知 TPM 核心层

---

## 13. 安全属性与权限控制

### 权限检查路径

```
用户态 keyctl() 调用
      |
  lookup_user_key(keyid, flags, need_perm)
      |
  key_task_permission(key_ref, cred, need_perm)
      |
  +-- 检查 possessor 权限（key 在调用者的 keyring 中）
  +-- 检查 owner (uid) 权限
  +-- 检查 group (gid) 权限
  +-- 检查 other 权限
      |
  security_key_permission()   <- LSM hook（SELinux/AppArmor）
```

**特殊覆盖**（`include/linux/key.h`，第 86-88 行）：

- `KEY_SYSADMIN_OVERRIDE`：拥有 `CAP_SYS_ADMIN` 能力时绕过权限检查
- `KEY_AUTHTOKEN_OVERRIDE`：持有构造认证令牌时绕过（用于 request_key）
- `KEY_DEFER_PERM_CHECK`：延迟权限检查（用于 asymmetric key 查找）

### key_ref_t 的 possession 标记

`key_ref_t` 是带属性的指针类型（`include/linux/key.h`，第 153 行），最低位标记"持有者"属性：

```c
typedef struct __key_reference_with_attributes *key_ref_t;

static inline key_ref_t make_key_ref(const struct key *key, bool possession)
{
    return (key_ref_t) ((unsigned long) key | possession);
}
```

当 key 通过 keyring 搜索被找到时（即调用者的 keyring 中有指向该 key 的链接），possession 位置 1，赋予调用者 `KEY_POS_*` 权限。这是"持有者（possessor）权限"高于普通用户权限的实现机制。

### SELinux 集成

SELinux 通过 `security_key_alloc()`、`security_key_free()`、`security_key_permission()` 等 LSM hook 对密钥操作进行强制访问控制。密钥的 SELinux 标签存储在 `struct key` 的 `security` 字段中。

---

## 14. 调试与可观测性

### /proc/keys 和 /proc/key-users

- `/proc/keys`：列出当前进程可见的所有 key（需要 `CONFIG_KEYS`）
- `/proc/key-users`：列出各 UID 的 key 配额使用情况

输出格式（`/proc/keys`）：
```
serial  flags  usage  expiry  perm      uid  gid  type  description: summary
009a4a72 I--Q---   1 perm 1f3f0000     0     0  keyring  _ses: empty
```

### TPM 事件日志

TPM event log 通过 securityfs 挂载在：
- `/sys/kernel/security/tpm0/binary_bios_measurements`（二进制格式）
- `/sys/kernel/security/tpm0/ascii_bios_measurements`（ASCII 格式）

内核通过 `struct tpm_bios_log`（`include/linux/tpm.h`，第 129 行）维护事件日志的起始和结束地址：

```c
struct tpm_bios_log {
    void *bios_event_log;
    void *bios_event_log_end;
};
```

### PCR 读取接口

TPM PCR 值可通过 sysfs 读取：
```
/sys/class/tpm/tpm0/pcr-sha256/0
/sys/class/tpm/tpm0/pcr-sha256/10    <- IMA PCR
```

### 密钥环审计

`KEYCTL_WATCH_KEY`（命令 32，`include/uapi/linux/keyctl.h`，第 72 行）在 `CONFIG_KEY_NOTIFICATIONS` 启用时允许监视单个 key 或整个 keyring 的变更事件（创建、更新、撤销等）。

---

## 15. 关键路径总结

### 创建 TPM sealed trusted key 的完整路径

```
用户态:
  keyctl add trusted my_key "new 32 keyhandle=0x81000001" @s

内核:
  sys_add_key()                              keyctl.c:74
    key_create_or_update()                   key.c
      key_alloc("trusted", ...)              key.c:224
        key_user_lookup(uid)                 key.c:50
        kmem_cache_zalloc(key_jar)           key.c:277
        key_alloc_serial(key)                key.c:133
        security_key_alloc()                 LSM hook
      trusted_instantiate()                  trusted_core.c
        datablob_parse("new 32 ...")         trusted_core.c:82
        trusted_payload_alloc()              trusted_core.c:129
        trusted_key_seal()                   静态调用 --> trusted_tpm2.c
          tpm2_seal_trusted()                trusted_tpm2.c:232
            tpm_try_get_ops(chip)
            tpm2_start_auth_session(chip)    建立 HMAC 会话
            tpm_buf_init(TPM2_CC_CREATE)
            tpm_buf_append_name(keyhandle)
            tpm_buf_append_hmac_session()
            [写入 sensitive/public 数据]
            tpm_buf_fill_hmac_session()
            tpm_transmit_cmd()               发送到物理/虚拟 TPM
            tpm_buf_check_hmac_response()
            tpm2_key_encode()                ASN.1 编码 blob
      key_instantiate_and_link()             key.c:427
        mark_key_instantiated(KEY_IS_POSITIVE)
        assoc_array_insert(keyring, key)     插入 session keyring
```

### IMA 文件度量的密钥验证路径

```
文件访问 --> ima_file_check()
    --> ima_appraise_measurement()
    --> verify_digsig()
        --> keyring_search(.ima keyring)       寻找签名证书
        --> asymmetric_key_verify_signature()
            --> 使用 X.509 公钥验证 IMA 签名
```

### TPM PCR 扩展路径（IMA 度量）

```
ima_pcr_extend()
  --> tpm_pcr_extend(chip, PCR_10, digests)
      --> tpm2_pcr_extend()                   tpm2-cmd.c:184
          --> tpm2_start_auth_session()        HMAC 保护
          --> tpm_buf_init(TPM2_CC_PCR_EXTEND)
          --> tpm_buf_append_name(pcr_idx)
          --> [遍历 allocated_banks，追加每个 bank 的摘要]
          --> tpm_buf_fill_hmac_session()
          --> tpm_transmit_cmd()
          --> tpm_buf_check_hmac_response()
```

---

## 16. search_nested_keyrings() 深度剖析

### 16.1 搜索上下文结构

`search_nested_keyrings()` 是整个 keyring 搜索系统的核心算法，实现在 `security/keys/keyring.c`，第 663 行。在分析算法前，需了解其搜索上下文结构 `keyring_search_context`（`security/keys/internal.h`）：

```
struct keyring_search_context {
    struct keyring_index_key index_key;   /* 搜索目标的索引键 */
    const struct cred *cred;              /* 调用者凭证 */
    struct key_match_data match_data;     /* 匹配数据（含比较函数和原始数据） */
    keyring_iterator_t iterator;          /* 叶节点迭代回调 */
    int (*found)(const void *object,      /* 找到匹配时的回调 */
                 void *iterator_data);
    unsigned flags;                       /* KEYRING_SEARCH_* 标志集合 */
    int skipped_ret;                      /* 跳过时的返回值 */
    bool possessed;                       /* 调用者是否持有顶层 keyring */
    key_ref_t result;                     /* 搜索结果 */
    time64_t now;                         /* 当前时间（过期判断用）*/
};
```

`flags` 字段的重要标志：

| 标志 | 含义 |
|------|------|
| `KEYRING_SEARCH_DO_STATE_CHECK` | 跳过撤销/失效/过期的 key |
| `KEYRING_SEARCH_NO_STATE_CHECK` | 不检查 key 状态 |
| `KEYRING_SEARCH_RECURSE` | 递归搜索嵌套 keyring |
| `KEYRING_SEARCH_NO_CHECK_PERM` | 不检查搜索权限 |
| `KEYRING_SEARCH_NO_UPDATE_TIME` | 不更新 last_used_at |
| `KEYRING_SEARCH_SKIP_EXPIRED` | 跳过而非报告过期 key |
| `KEYRING_SEARCH_DETECT_TOO_DEEP` | 检测深度超限（返回 -ELOOP）|

### 16.2 搜索算法的广度优先策略

`search_nested_keyrings()` 使用一个固定深度（6 层）的显式栈（`stack` 数组），实现深度优先的迭代遍历，但关联数组树的结构使得 keyring 节点总是聚集在哈希树的最左侧分支（slot[0]），非 keyring 的普通 key 节点位于 slot[1-15]。

这个算法的精妙之处在于（`security/keys/keyring.c`，第 663-866 行）：

**阶段 1：检查顶层 keyring 本身**

```c
/* 先检查当前 keyring 是否就是搜索目标（用于 keyring 类型的搜索）*/
if (ctx->match_data.lookup_type == KEYRING_SEARCH_LOOKUP_ITERATE ||
    keyring_compare_object(keyring, &ctx->index_key)) {
    ctx->skipped_ret = 2;   /* 返回 2 表示"不再继续搜索此子树" */
    switch (ctx->iterator(keyring_key_to_ptr(keyring), ctx)) {
    case 1:
        goto found;
    case 2:
        return false;
    default:
        break;
    }
}
```

**阶段 2：在当前 keyring 内搜索叶节点**

```c
if (search_keyring(keyring, ctx))
    goto found;
```

`search_keyring()` 根据 `lookup_type` 选择直接哈希定位（`DIRECT` 模式）或完整树遍历（`ITERATE` 模式）。

**阶段 3：递归遍历嵌套 keyring**

利用哈希树结构，只需检查 slot[0]（keyring 聚集在此）：

```c
ptr = READ_ONCE(keyring->keys.root);
...
/* 只有 slot[0] 方向可能有嵌套 keyring */
node = assoc_array_ptr_to_node(ptr);
ptr = node->slots[0];
```

**栈管理**：压栈记录当前位置，进入嵌套 keyring：

```c
stack[sp].keyring = keyring;
stack[sp].node = node;
stack[sp].slot = slot;
sp++;
keyring = key;  /* 切换到嵌套 keyring */
goto descend_to_keyring;
```

**回溯**：完成嵌套 keyring 后弹栈恢复父 keyring 状态：

```c
not_this_keyring:
    if (sp <= 0) {
        return false;
    }
    sp--;
    keyring = stack[sp].keyring;
    node = stack[sp].node;
    slot = stack[sp].slot + 1;  /* 继续下一个 slot */
    goto ascend_to_node;
```

**找到后更新时间戳**（第 858-862 行）：

```c
found:
    key = key_ref_to_ptr(ctx->result);
    if (!(ctx->flags & KEYRING_SEARCH_NO_UPDATE_TIME)) {
        key->last_used_at = ctx->now;
        keyring->last_used_at = ctx->now;
        while (sp > 0)
            stack[--sp].keyring->last_used_at = ctx->now;
    }
```

这确保搜索路径上所有密钥环的 `last_used_at` 都被更新，用于 LRU 驱逐策略。

### 16.3 关联数组遍历机制

关联数组（`lib/assoc_array.c`）是一棵多路基数树，每个内部节点（`assoc_array_node`）有 `ASSOC_ARRAY_FAN_OUT`（通常为 16）个槽位。`keyring_get_key_chunk()` 将索引键分层拆解，在树的不同深度使用不同字段作为路由键：

```
深度 level 0:  使用 hash 字段（最重要的路由依据）
深度 level 1:  使用 x 字段（含 desc_len 和前缀）
深度 level 2:  使用 type 指针
深度 level 3:  使用 domain_tag 指针
深度 level 4+: 使用 description 的更多字节
```

每次取 `ASSOC_ARRAY_KEY_CHUNK_SIZE`（通常 32 或 64 位）中的 `ASSOC_ARRAY_LEVEL_STEP`（通常 4 位）作为下一级路由，对应 16 个 slot。

### 16.4 搜索迭代器与状态检查

`keyring_search_iterator()` 函数（`security/keys/keyring.c`，第 574-639 行）是每个叶节点的处理回调：

1. **类型过滤**：`key->type != ctx->index_key.type` 时跳过（不同类型的 key 共存于同一 keyring）
2. **状态检查**：跳过 `KEY_FLAG_INVALIDATED` 或 `KEY_FLAG_REVOKED` 的 key，记录相应错误码
3. **过期检查**：若 `key->expiry <= ctx->now` 则标记 `-EKEYEXPIRED`
4. **匹配比较**：调用 `ctx->match_data.cmp(key, &ctx->match_data)` 执行类型特定的匹配
5. **权限检查**：`key_task_permission(make_key_ref(key, ctx->possessed), ctx->cred, KEY_NEED_SEARCH)`
6. **负值 key 检查**：`state < 0` 表示构造失败的 key，报告 `-ENOKEY`

`keyring_search_rcu()`（第 902 行）在调用 `search_nested_keyrings()` 前后分别持有 RCU 读锁，确保遍历过程中 keyring 结构不被破坏：

```c
key_ref_t keyring_search_rcu(key_ref_t keyring_ref,
                             struct keyring_search_context *ctx)
{
    ctx->iterator = keyring_search_iterator;
    ctx->possessed = is_key_possessed(keyring_ref);
    ctx->result = ERR_PTR(-EAGAIN);
    ctx->now = ktime_get_real_seconds();

    if (search_nested_keyrings(keyring, ctx))
        __key_get(key_ref_to_ptr(ctx->result));
    return ctx->result;
}
```

---

## 17. 密钥权限模型深度分析

### 17.1 key_perm_t 的 32 位结构

Linux 密钥权限模型在一个 32 位整数中编码了 4 个主体（possessor、user、group、other）对 6 种操作的权限，共使用低 24 位，最高 8 位给 possessor 权限：

```
  bit 31  30  29  28  27  26  25  24  |  23..16  |  15..8  |  7..0
        possessor 权限（8 位）         |  user    |  group  | other

  各 8 位内部布局（以 other 为例）：
  bit 7  bit 6  bit 5  bit 4  bit 3  bit 2  bit 1  bit 0
  (未用) SETATTR LINK  SEARCH WRITE  READ   VIEW  (未用)
```

具体宏定义：

```c
/* include/linux/key.h，第 46-52 行 */
#define KEY_OTH_VIEW    0x00000001
#define KEY_OTH_READ    0x00000002
#define KEY_OTH_WRITE   0x00000004
#define KEY_OTH_SEARCH  0x00000008
#define KEY_OTH_LINK    0x00000010
#define KEY_OTH_SETATTR 0x00000020
#define KEY_OTH_ALL     0x0000003f

#define KEY_GRP_VIEW    0x00000100  /* group 权限是 other 左移 8 位 */
...
#define KEY_USR_VIEW    0x00010000  /* user 权限是 other 左移 16 位 */
...
#define KEY_POS_VIEW    0x01000000  /* possessor 权限是 other 左移 24 位 */
```

### 17.2 key_task_permission() 实现细节

`security/keys/permission.c`，第 26-91 行，完整实现了分层权限检查：

```c
int key_task_permission(const key_ref_t key_ref, const struct cred *cred,
                        enum key_need_perm need_perm)
{
    struct key *key;
    key_perm_t kperm, mask;
    int ret;

    /* 特殊情况：直接跳转到 LSM */
    switch (need_perm) {
    case KEY_NEED_UNLINK:
    case KEY_SYSADMIN_OVERRIDE:
    case KEY_AUTHTOKEN_OVERRIDE:
    case KEY_DEFER_PERM_CHECK:
        goto lsm;
    /* 普通操作：设置掩码 */
    case KEY_NEED_VIEW:    mask = KEY_OTH_VIEW;    break;
    case KEY_NEED_READ:    mask = KEY_OTH_READ;    break;
    case KEY_NEED_WRITE:   mask = KEY_OTH_WRITE;   break;
    case KEY_NEED_SEARCH:  mask = KEY_OTH_SEARCH;  break;
    case KEY_NEED_LINK:    mask = KEY_OTH_LINK;    break;
    case KEY_NEED_SETATTR: mask = KEY_OTH_SETATTR; break;
    }

    key = key_ref_to_ptr(key_ref);

    /* 1. 检查 user 权限（fsuid 匹配）*/
    if (uid_eq(key->uid, cred->fsuid)) {
        kperm = key->perm >> 16;  /* 提取 user 位 */
        goto use_these_perms;
    }

    /* 2. 检查 group 权限（fsgid 或补充组匹配）*/
    if (gid_valid(key->gid) && key->perm & KEY_GRP_ALL) {
        if (gid_eq(key->gid, cred->fsgid) ||
            groups_search(cred->group_info, key->gid)) {
            kperm = key->perm >> 8;  /* 提取 group 位 */
            goto use_these_perms;
        }
    }

    /* 3. 使用 other 权限 */
    kperm = key->perm;

use_these_perms:
    /* 4. possessor 权限叠加（可加分，不可减分）*/
    if (is_key_possessed(key_ref))
        kperm |= key->perm >> 24;  /* 提取 possessor 位，按位 OR */

    if ((kperm & mask) != mask)
        return -EACCES;

lsm:
    /* 5. LSM 最终裁决 */
    return security_key_permission(key_ref, cred, need_perm);
}
```

注意 possessor 权限用 `|=` 叠加而非替换，这意味着 possessor 权限只能额外增加，不能覆盖已有的 user/group/other 权限。

### 17.3 possessor 权限的特殊性

Possessor（持有者）权限是 Linux 密钥系统独有的概念，没有直接对应的 Unix 文件权限模型中的概念：

- **什么是 possessor**：调用者的某个 keyring 链接到了该 key，即调用者"持有"该 key 的引用
- **检测方式**：`is_key_possessed(key_ref)` 检查 `key_ref_t` 的最低位（possession bit）
- **设置时机**：在 `keyring_search_rcu()` 中，从调用者 keyring 出发搜索到的 key 会带有 possession 标记
- **典型用途**：session_keyring 中的 key 对 session 内所有进程都是 possessor，可赋予比 other 更多的权限

例如内核创建的系统 keyring 权限设置：

```c
/* KEY_POS_ALL | KEY_USR_VIEW：
 * possessor（内核自身）有全部权限，普通用户只能 VIEW */
keyring_alloc(".builtin_trusted_keys", ...,
              KEY_POS_ALL | KEY_USR_VIEW | KEY_USR_READ | KEY_USR_SEARCH,
              ...);
```

### 17.4 key_validate() 有效性检查

`security/keys/permission.c`，第 102-123 行，`key_validate()` 是一个轻量级检查函数，在每次使用 key 前调用：

```c
int key_validate(const struct key *key)
{
    unsigned long flags = READ_ONCE(key->flags);
    time64_t expiry = READ_ONCE(key->expiry);

    if (flags & (1 << KEY_FLAG_INVALIDATED))
        return -ENOKEY;       /* 已失效 */

    if (flags & ((1 << KEY_FLAG_REVOKED) | (1 << KEY_FLAG_DEAD)))
        return -EKEYREVOKED;  /* 已撤销或类型已卸载 */

    if (expiry) {
        if (ktime_get_real_seconds() >= expiry)
            return -EKEYEXPIRED;  /* 已过期 */
    }
    return 0;
}
```

注意使用 `READ_ONCE()` 读取 flags 和 expiry，防止编译器将读操作合并或重排。这很重要，因为 key 的撤销可以来自另一个 CPU。

---

## 18. encrypted key 深度分析

### 18.1 encrypted_key_payload 结构

加密密钥（encrypted key）的 payload 结构定义在 `include/keys/encrypted-type.h`：

```c
struct encrypted_key_payload {
    struct rcu_head rcu;
    char *format;            /* 格式字符串指针（指向 buf 内的偏移） */
    char *master_desc;       /* master key 描述（如 "trusted:my_key"）*/
    char *datalen;           /* 十进制数据长度字符串 */
    u8   *iv;                /* AES-CBC IV（16字节） */
    u8   *encrypted_data;    /* AES-CBC 加密后的数据 */
    unsigned short datablob_len;      /* datablob 部分的总长度 */
    unsigned short decrypted_datalen; /* 解密后数据的长度（字节）*/
    unsigned short payload_datalen;   /* payload 实际使用字节 */
    unsigned short encrypted_key_format; /* 格式枚举值 */
    u8   *decrypted_data;   /* 解密后的明文数据（仅在内存中，不持久化）*/
    u8    buf[];             /* 可变长缓冲区：format + master_desc + ... + HMAC */
};
```

内存布局（`buf[]` 数组内容）：

```
buf:
  [format_string "\0" master_desc "\0" datalen_string "\0"]  <- datablob 部分
  [iv_bytes (16)]
  [encrypted_data_bytes (roundup(decrypted_datalen, 16))]
  [hmac_bytes (32)]                                          <- SHA-256 HMAC
```

### 18.2 datablob 格式解析

`datablob_parse()` 函数（`security/keys/encrypted-keys/encrypted.c`，第 172 行）解析用户传入的字符串，支持三种操作命令：

```
new [<format>] <master-key name> <decrypted data length> [<decrypted data>]
load [<format>] <master-key name> <decrypted data length> <hex_encoded_iv+data>
update <new-master-key name>
```

其中 `<format>` 可选值：
- `default`：标准格式，最多 4096 字节数据
- `ecryptfs`：与 eCryptfs 文件系统兼容，描述字符串必须是 16 位十六进制
- `enc32`：固定 32 字节数据长度

`master-key name` 支持两种前缀：
- `trusted:<desc>`：使用 trusted key 作为 master key
- `user:<desc>`：使用 user key 作为 master key（安全性较低，密钥材料在用户态可读）

### 18.3 加密与解密流程

**加密（存储）流程**（`derived_key_encrypt()`，第 426 行）：

```
1. request_master_key() --> 找到 trusted/user master key
2. get_derived_key(ENC_KEY, master_key, ...) --> SHA-256("ENC_KEY\0" || master_key) --> enc_key
3. init_skcipher_req(enc_key, ...) --> AES-CBC 加密器
4. get_random_bytes(iv, AES_BLOCK_SIZE) --> 随机 IV
5. crypto_skcipher_encrypt(decrypted_data --> encrypted_data)
```

**解密（加载）流程**（`derived_key_decrypt()`，第 527 行）：

```
1. request_master_key() --> 重新找到 master key
2. get_derived_key(ENC_KEY, master_key, ...) --> 重新派生 enc_key
3. 使用存储的 IV + enc_key 解密 --> decrypted_data
```

派生密钥算法（第 331-355 行）：

```c
static int get_derived_key(u8 *derived_key, enum derived_key_type key_type,
                           const u8 *master_key, size_t master_keylen)
{
    u8 *derived_buf;
    derived_buf_len = strlen("AUTH_KEY") + 1 + master_keylen;
    ...
    if (key_type == AUTH_KEY)
        strcpy(derived_buf, "AUTH_KEY");  /* 用于 HMAC 验证 */
    else
        strcpy(derived_buf, "ENC_KEY");   /* 用于数据加密 */

    memcpy(derived_buf + strlen(derived_buf) + 1, master_key, master_keylen);
    sha256(derived_buf, derived_buf_len, derived_key);  /* SHA-256 KDF */
    kfree_sensitive(derived_buf);
    return 0;
}
```

这是一个简单的基于 SHA-256 的密钥派生函数：从同一个 master key 派生出两个不同用途的子密钥（一个用于加密，一个用于 HMAC），两者通过字符串前缀区分，防止加密密钥与认证密钥混用。

### 18.4 HMAC 完整性保护

encrypted key 使用 HMAC-SHA256 保护持久化的 datablob，防止篡改：

**生成 HMAC**（`datablob_hmac_append()`，第 468 行）：

```c
ret = get_derived_key(derived_key, AUTH_KEY, master_key, master_keylen);
/* 计算 HMAC(AUTH_KEY || datablob) 并追加到 buf 末尾 */
hmac_sha256_usingrawkey(derived_key, sizeof(derived_key),
                        epayload->format, epayload->datablob_len, digest);
```

**验证 HMAC**（`datablob_hmac_verify()`，第 489 行）：

```c
hmac_sha256_usingrawkey(derived_key, sizeof(derived_key), p, len, digest);
ret = crypto_memneq(digest, epayload->format + epayload->datablob_len, HASH_SIZE);
```

使用 `crypto_memneq()` 进行常量时间比较，防止时序侧信道攻击。

### 18.5 ecryptfs / enc32 格式扩展

- **ecryptfs 格式**：描述字符串必须是 16 位十六进制字符（`valid_ecryptfs_desc()`，第 105 行），与 eCryptfs 文件系统的密钥描述符格式兼容
- **enc32 格式**：固定 32 字节的加密密钥，用于特定硬件模块（如 CAAM）

---

## 19. TPM 1.2 trusted key 深度分析

### 19.1 OSAP 会话机制

TPM 1.2 使用 OSAP（Object-Specific Authorization Protocol）会话来保护 seal/unseal 操作的认证，实现于 `security/keys/trusted-keys/trusted_tpm1.c`：

OSAP 会话建立过程：
1. 客户端发送 `TPM_OSAP` 命令，包含 entityType（SRK 或 key）和 entityValue（handle）
2. TPM 返回 `authHandle`（会话句柄）和 `nonceEven`（TPM 随机数）
3. 客户端生成 `nonceOddOSAP`
4. 双方计算共享密钥：`sharedSecret = HMAC_SHA1(entityAuth, nonceEvenOSAP || nonceOddOSAP)`

`struct osapsess` 封装了 OSAP 会话状态（第 37-41 行）：

```c
struct osapsess {
    uint32_t handle;
    unsigned char secret[SHA1_DIGEST_SIZE];  /* 共享密钥 */
    unsigned char enonce[TPM_NONCE_SIZE];    /* TPM nonce */
};
```

### 19.2 TSS_authhmac / TSS_rawhmac 实现

TPM 1.2 的授权 HMAC 计算（`TSS_authhmac()`，第 128-165 行）遵循 TPM 1.2 规范 Part 1 的授权协议：

```
paramDigest = SHA1(ordinal || param1 || param2 || ...)
authMAC = HMAC_SHA1(sharedSecret,
                    paramDigest || nonceEven || nonceOdd || continueFlag)
```

`TSS_checkhmac1()` 和 `TSS_checkhmac2()` 分别验证单授权（AUTH1）和双授权（AUTH2）命令的响应 HMAC。AUTH2 用于 unseal 命令，因为需要同时授权父密钥（SRK）和数据 blob 本身。

### 19.3 TPM 1.2 seal/unseal 流程

**seal 流程**：

```
1. 获取 TPM 随机字节作为密钥材料
2. OSAP 会话 --> 建立与 SRK 的共享密钥
3. 构造 PCRInfo（可选，绑定到特定 PCR 值）
4. 发送 TPM_Seal 命令：
     TPM_TAG_RQU_AUTH1_COMMAND | ordinal=0x17 |
     keyHandle=SRK | encAuth | PCRInfo | inData(密钥材料)
     [authData: HMAC of above with OSAP session key]
5. 返回 sealed_blob（含公开部分+加密部分）
```

**unseal 流程**：

```
1. 恢复 OSAP 会话（使用 SRK 密钥）
2. 额外建立 OSAP 会话（使用 data blob 的授权值）
3. 发送 TPM_Unseal 命令：
     TPM_TAG_RQU_AUTH2_COMMAND | ordinal=0x18 |
     parentHandle=SRK | inData(sealed_blob)
     [authData1: HMAC with SRK session key]
     [authData2: HMAC with blob session key]
4. 返回明文密钥材料
```

PCR 锁定（`pcrlock` 选项）：若指定 `pcrlock=<n>`，TPM 1.2 会在 seal 后立即 extend 该 PCR，使得该 PCR 的当前值不再与 seal 时相同，从而阻止在当前系统状态下再次 unseal（只有重启到特定软件栈才能 unseal）。

---

## 20. TPM 硬件接口：TIS 与 CRB

### 20.1 TIS（TPM Interface Specification）

TIS（TPM Interface Specification）是 TPM 1.2 定义的标准 LPC/SPI 接口，也被 TPM 2.0 继续支持。驱动实现于 `drivers/char/tpm/tpm_tis_core.c`。

**TIS 寄存器空间**（基地址 `0xFED40000`，Locality 0）：

```
偏移    大小  寄存器名              含义
0x00    1     TPM_ACCESS           Locality 控制和状态
0x08    4     TPM_INT_ENABLE       中断使能
0x0C    1     TPM_INT_VECTOR       中断向量
0x10    4     TPM_INT_STATUS       中断状态
0x14    4     TPM_INTF_CAPS        接口能力（中断/DMA 支持等）
0x18    1     TPM_STS              状态寄存器（命令就绪/数据可用等）
0x19    2     TPM_STS.burstCount   可写入/可读取的突发字节数
0x24    4     TPM_DATA_FIFO        命令/响应数据 FIFO
0x80    4     TPM_DID_VID          设备ID/厂商ID
0x90    1     TPM_RID              芯片版本号
```

**`wait_for_tpm_stat()` 状态等待函数**（`tpm_tis_core.c`，第 64 行）同时支持中断和轮询两种模式：

```c
static int wait_for_tpm_stat(struct tpm_chip *chip, u8 mask,
        unsigned long timeout, wait_queue_head_t *queue,
        bool check_cancel)
{
    /* 先检查当前状态 */
    status = chip->ops->status(chip);
    if ((status & mask) == mask)
        return 0;

    /* 过滤掉不支持中断的状态位 */
    sts_mask = tpm_tis_filter_sts_mask(priv->int_mask, sts_mask);

    /* 如果有可通过中断检测的状态：使用 wait_event_interruptible_timeout */
    if (sts_mask) {
        rc = wait_event_interruptible_timeout(*queue,
            wait_for_tpm_stat_cond(chip, sts_mask, ...), timeout);
        ...
    }
    /* 其余状态通过轮询检查 */
    stop = jiffies + timeout;
    do {
        msleep(TPM_TIMEOUT);
        status = chip->ops->status(chip);
        if ((status & mask) == mask)
            return 0;
    } while (time_before(jiffies, stop));
    return -ETIME;
}
```

TPM TIS 中断处理（当 `TPM_CHIP_FLAG_IRQ` 设置时）：IRQ 在 `TPM_INT_STATUS` 寄存器清零后自动发出，由 `tpm_tis_interrupt()` 处理并唤醒对应等待队列。

### 20.2 CRB（Command Response Buffer）接口

CRB 是 TPM 2.0 引入的新接口规范，通过直接内存映射的命令/响应缓冲区操作 TPM，无需 FIFO 传输。驱动实现于 `drivers/char/tpm/tpm_crb.c`。

**CRB 寄存器结构**（`drivers/char/tpm/tpm_crb.c`，第 65-87 行）：

```c
struct crb_regs_head {
    u32 loc_state;    /* Locality 状态 */
    u32 reserved1;
    u32 loc_ctrl;     /* Locality 控制（请求/释放 Locality）*/
    u32 loc_sts;      /* Locality 状态（已分配/有效）*/
    u8  reserved2[32];
    u64 intf_id;      /* 接口能力标识 */
    u64 ctrl_ext;     /* 扩展控制 */
} __packed;

struct crb_regs_tail {
    u32 ctrl_req;     /* 命令请求（CMD_READY / GO_IDLE）*/
    u32 ctrl_sts;     /* 状态（TPM_IDLE 标志）*/
    u32 ctrl_cancel;  /* 命令取消 */
    u32 ctrl_start;   /* 命令启动 */
    u32 ctrl_int_enable;
    u32 ctrl_int_sts;
    u32 ctrl_cmd_size;     /* 命令缓冲区大小 */
    u32 ctrl_cmd_pa_low;   /* 命令缓冲区物理地址低 32 位 */
    u32 ctrl_cmd_pa_high;  /* 命令缓冲区物理地址高 32 位 */
    u32 ctrl_rsp_size;     /* 响应缓冲区大小 */
    u64 ctrl_rsp_pa;       /* 响应缓冲区物理地址 */
} __packed;
```

**CRB 命令发送流程**：
1. 写入命令到 `crb_priv->cmd`（内存映射的命令缓冲区）
2. 向 `ctrl_req` 写 `CRB_CTRL_REQ_CMD_READY` 通知 TPM 就绪
3. 向 `ctrl_start` 写 1 触发命令执行（或通过 SMC/ACPI-Start 方式）
4. 等待 `ctrl_start` 清零（表示命令完成）
5. 从 `crb_priv->rsp`（响应缓冲区）读取响应

**Pluton 变体**（Microsoft Pluton 安全处理器，第 124-127 行）：

```c
struct tpm2_crb_pluton {
    u64 start_addr;   /* Pluton 启动信号寄存器地址 */
    u64 reply_addr;   /* Pluton 响应信号寄存器地址 */
};
```

Pluton 是 Intel/AMD/Qualcomm 与 Microsoft 合作的集成 TPM 实现，使用 CRB 接口但通过专有的 Doorbell 机制触发命令。

### 20.3 两种接口的对比

```
           TIS                          CRB
           ---                          ---
传输方式   FIFO 逐字节写/读             直接写内存缓冲区，一次性发送
兼容性     TPM 1.2/2.0 均支持           仅 TPM 2.0
性能       较低（字节级 I/O）            较高（DMA 级别）
中断支持   有完整中断支持                有（通过 ctrl_int_enable）
挂起恢复   需要 go_idle/cmd_ready        由 tpm_crb_has_idle() 控制
虚拟化     swtpm 通常实现 TIS            Azure vTPM 使用 CRB
```

---

## 21. TPM2 HMAC 会话安全机制深度分析

### 21.1 tpm2_auth 结构体详解

`struct tpm2_auth` 是 HMAC 会话的核心状态容器（`drivers/char/tpm/tpm2-sessions.c`，第 86-141 行）：

```c
struct tpm2_auth {
    u32 handle;          /* 会话 handle（TPM 内部标识）*/
    u32 session;         /* 会话编号（在命令缓冲区中的位置）*/
    u8 our_nonce[SHA256_DIGEST_SIZE];  /* 内核侧 nonce（防重放）*/
    u8 tpm_nonce[SHA256_DIGEST_SIZE];  /* TPM 侧 nonce */
    union {
        u8 salt[EC_PT_SZ];             /* ECDH 共享密钥（会话建立时用）*/
        u8 scratch[AES_KEY_BYTES + AES_BLOCK_SIZE]; /* AES 密钥+IV 暂存 */
    };
    u8 session_key[SHA256_DIGEST_SIZE]; /* 派生的会话密钥 */
    u8 passphrase[SHA256_DIGEST_SIZE];  /* 对象授权密码（与 session_key 相邻）*/
    int passphrase_len;
    struct aes_enckey aes_key;   /* AES-128 加密密钥（用于响应解密）*/
    u8 attrs;                    /* 会话属性（SA_CONTINUE 等）*/
    __be32 ordinal;              /* 当前命令的命令码（HMAC 计算需要）*/
    u32 name_h[AUTH_MAX_NAMES];  /* 被引用对象的 handle（最多 3 个）*/
    u8 name[AUTH_MAX_NAMES][2 + SHA512_DIGEST_SIZE]; /* 对象 name（hash）*/
};
```

**AES_KEY_BYTES = 16**（AES-128），HMAC 和会话密钥都基于 SHA-256（32 字节）。`session_key` 和 `passphrase` 在内存中相邻是有意为之的——某些 HMAC/KDF 方案需要将两者作为连续缓冲区处理。

### 21.2 NULL seed 主密钥派生

HMAC 会话建立的前提是获取 TPM 的 NULL Primary Key 公钥，用于 ECDH 密钥交换。这个过程在 `tpm2_sessions_init()` 中完成（位于 `tpm2-sessions.c` 后半部分）：

```
tpm2_sessions_init(chip)
  |
  +-- TPM2_CC_CREATE_PRIMARY (NULL hierarchy, ECC P-256)
  |     创建一个临时的 EC 主密钥
  |     params: NIST_P256 curve, SHA-256 name algorithm
  |
  +-- 从响应中提取公钥 (x, y 坐标)，存入 chip->null_ec_key_x/y
  |
  +-- TPM2_CC_CONTEXT_SAVE  保存主密钥上下文
  |     存入 chip->null_key_context
  |
  +-- TPM2_CC_FLUSH_CONTEXT  释放临时 handle
  |
  +-- TPM2_CC_READ_PUBLIC   读取 NULL 主密钥的 name
        存入 chip->null_key_name（用于后续 HMAC 计算）
```

**安全威胁注意**（`tpm2-sessions.c`，第 23-31 行）：由于 `TPM2_CC_CREATE_PRIMARY` 命令本身不能被 HMAC 会话保护（鸡生蛋问题），理论上存在中间人攻击风险（攻击者可替换 NULL key 公钥）。内核的缓解措施是将 NULL key name 暴露在 sysfs 中，供用户态通过 EK 证书链验证其真实性。

### 21.3 ECDH 盐加密密钥协商

每次建立新 HMAC 会话时（`tpm2_start_auth_session()`），内核使用 ECDH（NIST P-256）生成会话盐（salt）：

```
1. 内核生成临时 ECDH 密钥对 (our_priv, our_pub)
2. 使用 chip->null_ec_key (TPM 的 NULL seed 公钥) 计算 ECDH 共享点
3. 共享点 x 坐标 = salt (32 字节)
4. 用 chip->null_ec_key 公钥加密 salt（TPM2B_ENCRYPTED_SECRET 格式）
5. 将加密后的 salt 放入 TPM2_CC_START_AUTH_SESS 命令的 encryptedSalt 字段
6. TPM 内部解密 salt，与内核共享同一个 salt 值
```

`sessionKey` 派生（KDFa，SP800-108 计数器模式 KDF）：

```
sessionKey = KDFa(hashAlg=SHA256,
                  key = salt || authValue,
                  label = "ATH",
                  contextU = tpm_nonce,
                  contextV = our_nonce,
                  bits = 256)
```

`tpm2_auth->session_key` 即为这个 `sessionKey`，后续所有 HMAC 都基于它计算。

### 21.4 会话 HMAC 计算流程

**命令 HMAC**（`tpm_buf_fill_hmac_session()`）：

```
hmacKey = session_key || passphrase  (passphrase_len 可以为 0)

cpHash = SHA256(commandCode || name_1 || name_2 || name_3 || parameters...)
hmac = HMAC_SHA256(hmacKey,
                   cpHash || our_nonce || tpm_nonce || sessionAttrs)
```

**响应 HMAC 验证**（`tpm_buf_check_hmac_response()`）：

```
rpHash = SHA256(responseCode || commandCode || parameters...)
expected_hmac = HMAC_SHA256(hmacKey,
                            rpHash || tpm_nonce || our_nonce || sessionAttrs)
/* 与响应中的 HMAC 比较 */
```

**响应参数解密**（当 `TPM2_SA_ENCRYPT` 标志设置时）：

TPM 用会话密钥加密响应参数，内核用相同密钥解密。加密密钥由 `session_key || passphrase` 通过 KDFa 派生出 AES-128 密钥和 IV，使用 CFB 模式。

---

## 22. 持久化密钥环（persistent keyring）

### 22.1 persistent keyring 与 user keyring 的区别

Linux 提供两种 UID 级别的密钥环，它们的生命周期不同：

| 特性 | user keyring (_uid.X) | persistent keyring (_persistent.X) |
|------|----------------------|-------------------------------------|
| 创建时机 | 用户首次登录时 | `KEYCTL_GET_PERSISTENT` 第一次调用时 |
| 生命周期 | 与用户会话绑定 | 独立于会话，跨登录持久存在 |
| 超时 | 无（会话结束时销毁） | 默认 3 天不访问后自动过期 |
| 存储位置 | 挂在 .user_reg | 挂在 .persistent_register |
| 典型用途 | 临时密钥缓存 | Kerberos ticket、GSSAPI 凭据 |

持久化密钥环的超时值（`security/keys/persistent.c`，第 13 行）：

```c
unsigned persistent_keyring_expiry = 3 * 24 * 3600; /* 3 days */
```

每次通过 `KEYCTL_GET_PERSISTENT` 访问时，`key_set_timeout()` 会重置倒计时（`security/keys/persistent.c`，第 116 行）：

```c
key_set_timeout(persistent, persistent_keyring_expiry);
```

### 22.2 keyctl_get_persistent() 实现

`security/keys/persistent.c`，第 129-167 行：

```c
long keyctl_get_persistent(uid_t _uid, key_serial_t destid)
{
    /* 1. 确定目标 UID（-1 表示当前用户）*/
    if (_uid == (uid_t)-1) {
        uid = current_uid();
    } else {
        /* 非 root 只能访问自己的持久化密钥环 */
        if (!uid_eq(uid, current_uid()) &&
            !uid_eq(uid, current_euid()) &&
            !ns_capable(ns, CAP_SETUID))
            return -EPERM;
    }

    /* 2. 构造 "_persistent.UID" 格式的索引键 */
    index_key.desc_len = sprintf(buf, "_persistent.%u", from_kuid(ns, uid));

    /* 3. 在 .persistent_register 中查找或创建 */
    persistent_ref = key_create_persistent(ns, uid, &index_key);

    /* 4. 链接到目标 keyring 并刷新超时 */
    ret = key_link(key_ref_to_ptr(dest_ref), persistent);
    key_set_timeout(persistent, persistent_keyring_expiry);
    return persistent->serial;
}
```

持久化密钥环通过 `user_namespace->persistent_keyring_register`（`.persistent_register`）统一管理，与普通 user keyring 的 `.user_reg` 分开存储，确保即使用户注销、`.user_reg` 被清理，持久化密钥环依然存在于命名空间级别。

---

## 23. 密钥环垃圾回收机制

### 23.1 GC 触发条件

内核密钥 GC（Garbage Collector）由 workqueue 驱动，使用定时器实现延迟回收（`security/keys/gc.c`）：

```c
unsigned key_gc_delay = 5 * 60;  /* 默认 5 分钟延迟（第 16 行）*/

static DEFINE_TIMER(key_gc_timer, key_gc_timer_func);
DECLARE_WORK(key_gc_work, key_garbage_collector);
```

**触发来源**：

1. **key_schedule_gc(gc_at)**：密钥设置了过期时间时，在过期时间 + `key_gc_delay` 后触发
2. **key_schedule_gc_links()**：有 key_type 被注销时立即触发
3. **key_set_expiry()**（第 72 行）：设置过期时间时调度 GC

```c
void key_set_expiry(struct key *key, time64_t expiry)
{
    key->expiry = expiry;
    if (expiry != TIME64_MAX) {
        if (!(key->type->flags & KEY_TYPE_INSTANT_REAP))
            expiry += key_gc_delay;  /* 加上延迟再触发 GC */
        key_schedule_gc(expiry);
    }
}
```

`KEY_TYPE_INSTANT_REAP` 标志（如 `request_key_auth` 类型）不加延迟，过期后立即回收。

**GC 标志位**（第 34-36 行）：

```c
#define KEY_GC_KEY_EXPIRED   0  /* 有 key 过期，需要从 keyring 中解除链接 */
#define KEY_GC_REAP_KEYTYPE  1  /* 有 key_type 正在注销 */
#define KEY_GC_REAPING_KEYTYPE 2 /* keytype 已被回收（用于同步）*/
```

### 23.2 key_garbage_collector() 工作流程

GC 工作函数分两趟扫描：

**第一趟（key_gc_unused_keys()）**：扫描 `key_serial_tree`（全局红黑树），回收引用计数为 0 且满足以下条件之一的 key：
- 已失效（`KEY_FLAG_INVALIDATED`）
- 已过期（`key->expiry <= now`）
- key_type 已被注销（`key->type == &key_type_dead`）

**第二趟（遍历所有 keyring）**：从 keyring 中解除对过期/失效 key 的链接：
- 对每个 keyring 调用 `keyring_gc_check_iterator()`
- 如果 key 仍然有引用（被其他代码持有），不能立即 kfree，只是从 keyring 链接中移除
- 使用 `assoc_array_gc()` 安全删除关联数组中的条目

**特殊类型即时回收**：通过 `KEY_TYPE_INSTANT_REAP`（如 auth key）过期后绕过 5 分钟延迟窗口，立即触发 GC。这对 `request_key_auth` 类型很重要，因为授权密钥需要在请求完成后尽快清除。

---

## 24. KEYCTL_DH_COMPUTE：密钥内 DH 运算

`KEYCTL_DH_COMPUTE`（命令 23）是密钥系统的一个特殊功能，允许利用存储在 user key 中的 DH 参数直接在内核态计算 Diffie-Hellman 共享密钥，无需将私钥暴露到用户态。实现于 `security/keys/dh.c`。

操作步骤：
1. 将 DH 私钥（`dh_key`）存入一个 `user` type key
2. 将 DH 公开参数（`dh_prime`、`dh_base`）存入另外两个 `user` type key
3. 调用 `keyctl(KEYCTL_DH_COMPUTE, private_key_id, prime_id, base_id, kdf_params, output)`

内核实现（`security/keys/dh.c`）：

```c
static ssize_t dh_data_from_key(key_serial_t keyid, const void **data)
{
    key_ref = lookup_user_key(keyid, 0, KEY_NEED_READ);
    ...
    /* 只接受 user type key */
    if (key->type == &key_type_user) {
        down_read(&key->sem);
        status = key_validate(key);
        if (status == 0) {
            payload = user_key_payload_locked(key);
            duplicate = kmemdup(payload->data, payload->datalen, GFP_KERNEL);
            /* ... */
        }
        up_read(&key->sem);
    }
}
```

DH 计算完成后，结果可通过 KDF（`crypto/kdf_sp800108.c`，基于 SP800-108 计数器模式）进一步派生，最终结果写入用户态缓冲区，私钥始终留在内核密钥系统中。

---

## 25. 安全启动与密钥撤销

### 25.1 Secure Boot 密钥链

Linux 内核的 Secure Boot 机制依赖密钥环体系建立从固件到内核再到模块的信任链：

```
UEFI Secure Boot DB (签名数据库)
         |
         v
.platform keyring (平台厂商密钥，只读，不可扩展)
         |
         v
.builtin_trusted_keys (编译进内核的根 CA，如 Red Hat/Canonical 证书)
         |
         v
.machine keyring (MOK - Machine Owner Key，用户可控)
         |
         v
.secondary_trusted_keys (运行时添加的信任证书)
         |
         v
内核模块签名验证 / kexec 内核签名验证
```

**模块签名验证**（`kernel/module/signing.c`）：内核模块加载时调用 `verify_pkcs7_signature()`，使用 `.builtin_trusted_keys` 或 `.secondary_trusted_keys` 中的证书验证模块签名。`CONFIG_MODULE_SIG_FORCE` 开启时，未签名模块直接拒绝加载。

### 25.2 UEFI 密钥数据库与 MOK

**UEFI DB 导入**（`drivers/firmware/efi/mokvar-table.c` 和 `security/integrity/platform_certs/`）：

系统启动时，`load_uefi_certs()` 从 UEFI 变量中读取 Secure Boot 数据库：
- `db`：允许的签名列表
- `dbx`：禁止的签名列表（黑名单）
- `MokListRT`：机器主人密钥列表

导入流程：
```
load_uefi_certs()
  --> get_cert_list("db", ...)    读取 UEFI DB
  --> load_certificate()          解析 EFI_CERT_X509_GUID 条目
  --> add_to_platform_keyring()   加入 .platform keyring
```

**MOK（Machine Owner Key）**：由 `shim` 引导加载程序管理，存储在 `MokList` UEFI 变量中。Linux 通过 `load_moklist_certs()` 将 MOK 导入 `.machine` keyring，允许用户在不修改厂商固件的情况下签署自己的内核模块。

`restrict_link_by_builtin_secondary_and_machine()` 使得 `.secondary_trusted_keys` 可以接受被 `.machine` keyring 中 MOK 签名的证书，形成完整的信任扩展链。

### 25.3 密钥撤销（revocation）机制

**KEYCTL_REVOKE**（命令 3）：立即标记 key 为已撤销：

```c
/* security/keys/keyctl.c */
long keyctl_revoke_key(key_serial_t id)
{
    key_ref = lookup_user_key(id, 0, KEY_NEED_WRITE);
    key_revoke(key_ref_to_ptr(key_ref));
    return 0;
}
```

`key_revoke()` 的效果：
- 设置 `KEY_FLAG_REVOKED` 标志
- 调用 key type 的 `.revoke` 钩子（如 keyring type 清空其内容）
- 清除 payload（通过 RCU 安全更新）
- **不**立即释放内存（仍保留 `struct key`，返回 `-EKEYREVOKED` 错误）

**KEYCTL_INVALIDATE**（命令 21）更彻底：设置 `KEY_FLAG_INVALIDATED`，立即触发 GC 调度（`key_schedule_gc_links()`），且从搜索结果中完全消失（`key_validate()` 返回 `-ENOKEY`）。

两者区别：

| 操作 | 错误码 | GC 触发 | 可被 keyring 找到 |
|------|--------|---------|-------------------|
| revoke | -EKEYREVOKED | 延迟（5 分钟）| 否（搜索跳过） |
| invalidate | -ENOKEY | 立即 | 否（搜索跳过） |

### 25.4 IMA 黑名单与证书吊销

当需要吊销一个已信任证书时（如私钥泄露），IMA 提供黑名单机制：

1. 将被吊销证书的哈希加入 `.ima_blacklist` 密钥环
2. IMA appraise 时检查签名证书是否在黑名单中
3. 黑名单检查先于证书链验证，即使证书本身有效也拒绝

黑名单密钥环的 restrict_link 确保只有被内置 CA 签名的黑名单条目才能加入，防止攻击者通过加入假黑名单来阻止合法证书的使用。

---

## 26. TPM PCR Policy 绑定机制

### 26.1 PolicyPCR 原理

TPM 2.0 的 Policy 系统允许定义复杂的授权策略，`PolicyPCR` 是最常用的一种，将密钥解封绑定到特定的 PCR 值组合：

```
PolicyPCR 过程：
1. 创建 Trial Policy Session（不执行实际命令，只计算 policyDigest）
2. 向 Trial Session 发送 TPM2_CC_POLICY_PCR：
     policySession = trial_session_handle
     pcrDigest = SHA256(PCR[7] || PCR[11] || ...)  <- 期望的 PCR 值
     pcrs = {7, 11, ...}                            <- 绑定的 PCR 编号
3. 读取 Trial Session 的 policyDigest（32 字节）
4. 用此 policyDigest 创建 trusted key（options.policydigest）
5. 解封时：需要真实 Policy Session 满足 PCR 条件才能 unseal
```

这样，只有在系统 PCR 值与创建时匹配的情况下才能解封密钥，即只有以相同的固件/引导配置启动才能访问数据。

### 26.2 内核中 policy 的传递方式

trusted key 的 `policydigest` 和 `policyhandle` 参数通过 keyctl datablob 传递：

```
keyctl add trusted mykey "new 32 keyhandle=0x81000001 \
    policydigest=<hex_digest> hash=sha256" @s
```

在代码中（`security/keys/trusted-keys/trusted_tpm2.c`，第 295-297 行）：

```c
flags |= options->policydigest_len ? 0 : TPM2_OA_USER_WITH_AUTH;
tpm_buf_append_u16(&sized, options->policydigest_len);
if (options->policydigest_len)
    tpm_buf_append(&sized, options->policydigest, options->policydigest_len);
```

注意：当 `policydigest_len > 0` 时，`TPM2_OA_USER_WITH_AUTH` 标志被清除，意味着不能用密码授权解封，必须通过 Policy 授权。这强制使用 PCR Policy，防止绕过。

### 26.3 与 trusted key 的结合

典型的 FDE（全盘加密）使用场景：

```
系统初始化阶段（工厂/首次部署）：
  1. 度量启动链：PCR[0-7] 记录固件，PCR[8-9] 记录 GRUB，PCR[11] 记录内核
  2. 创建 Trial Session，计算 PolicyPCR(PCR[7,11]) 的 policyDigest
  3. keyctl add trusted sealedFDEKey "new 32 keyhandle=0x81000001 \
         policydigest=<digest>" @s
  4. 将 sealed blob 保存到磁盘（/etc/security/fde.blob）
  5. 创建 encrypted key，用 trusted key 加密卷密钥

运行时解封：
  1. 启动时加载 sealed blob：
     keyctl add trusted sealedFDEKey "load <hex_blob>" @s
     （此时内核向 TPM 发送 Unseal 命令）
  2. TPM 执行 PolicyPCR 检查当前 PCR[7,11] 是否匹配
  3. 如果固件/内核未被篡改（PCR 值匹配）-> 解封成功 -> 获得卷密钥
  4. 如果 PCR 值不匹配（系统被篡改）-> TPM 拒绝解封 -> 无法访问数据
```

---

## 27. TPM 设备节点与 Resource Manager

### 27.1 /dev/tpm0 与 /dev/tpmrm0

Linux TPM 子系统提供两个字符设备：

**`/dev/tpm0`**（无资源管理器）：
- 直接访问 TPM，一次只允许一个进程打开
- 通过 `struct mutex tpm_mutex` 串行化所有命令
- 用于需要持久会话的场景（如 tpm2-tools 的 `tpm2_pcrread`）

**`/dev/tpmrm0`**（带资源管理器，TPM 2.0 专有）：
- 允许多个进程同时打开，内核负责上下文切换
- 通过 `drivers/char/tpm/tpmrm-dev.c` 实现
- 每个文件描述符拥有独立的 `tpm_space`，内核在命令发送前后自动 save/restore TPM 对象上下文
- 推荐用于所有用户态 TPM 2.0 应用

### 27.2 TPM2 上下文管理（tpm2-space）

`struct tpm_space`（`drivers/char/tpm/tpm2-space.c`）跟踪每个进程（或文件描述符）正在使用的 TPM volatile object handle：

```
tpm2_prepare_space():
  - 遍历命令缓冲区中的所有 handle
  - 对于属于本进程的 volatile objects（句柄 0x80xxxxxx 范围）：
    - 调用 TPM2_CC_CONTEXT_LOAD 将保存的上下文恢复到 TPM
    - 记录 (saved_handle, flushed_handle) 映射关系

tpm2_commit_space():
  - 命令完成后，保存新创建的 volatile objects：
    - 调用 TPM2_CC_CONTEXT_SAVE 保存对象上下文
    - 调用 TPM2_CC_FLUSH_CONTEXT 从 TPM 中刷出
    - 更新映射表
```

这使得即使 TPM 的 volatile object slot 数量有限（通常 3-5 个），多个进程也能"同时"持有很多 volatile object。

---

## 28. TPM sysfs 接口

TPM 驱动通过 sysfs 暴露设备信息（`drivers/char/tpm/tpm-sysfs.c`）：

```
/sys/class/tpm/tpm0/
  ├── device/           设备总线信息
  ├── firmware_version  固件版本
  ├── pcr-sha1/         SHA-1 bank PCR 值（PCR[0]-PCR[23]）
  │   ├── 0             PCR 0 的 SHA-1 值（40 hex chars）
  │   ├── 7             PCR 7（Secure Boot 状态）
  │   └── 10            PCR 10（IMA 度量）
  ├── pcr-sha256/       SHA-256 bank PCR 值
  │   ├── 0
  │   ├── 7
  │   └── 10
  ├── tpm_version_major 主版本号（1 或 2）
  ├── tpm_version_minor 次版本号
  └── null_key_digest   NULL seed 主密钥的 name digest（用于验证会话完整性）
```

`/sys/class/tpm/tpm0/null_key_digest` 文件（由 `tpm2-sessions.c` 填充）包含 NULL 主密钥的 name（`hash_alg || SHA256(TPMT_PUBLIC)`），用户态工具可以：
1. 读取此值
2. 通过 `tpm2_tools` 让 TPM 对 NULL 主密钥进行 EK 认证
3. 验证 name 与认证结果匹配，确认 NULL 密钥未被中间人替换

---

## 29. PKCS#11 与内核密钥链集成

### 29.1 内核侧非对称密钥操作接口

Linux 内核提供了 `KEYCTL_PKEY_*` 系列操作（命令 24-28），允许用户态通过内核直接使用存储在 asymmetric key 中的私钥进行密码学操作，无需将私钥材料导出到用户态。

这些操作由 `security/keys/keyctl_pkey.c` 实现：

```c
/* KEYCTL_PKEY_QUERY：查询密钥能力 */
long keyctl_pkey_query(key_serial_t id, ...);

/* KEYCTL_PKEY_ENCRYPT：使用公钥加密数据 */
long keyctl_pkey_encrypt(const struct keyctl_pkey_params __user *params, ...);

/* KEYCTL_PKEY_DECRYPT：使用私钥解密数据 */
long keyctl_pkey_decrypt(const struct keyctl_pkey_params __user *params, ...);

/* KEYCTL_PKEY_SIGN：使用私钥签名 */
long keyctl_pkey_sign(const struct keyctl_pkey_params __user *params, ...);

/* KEYCTL_PKEY_VERIFY：使用公钥验证签名 */
long keyctl_pkey_verify(const struct keyctl_pkey_params __user *params, ...);
```

### 29.2 keyctl_pkey_* 系列操作

`struct keyctl_pkey_params` 参数结构：

```c
struct keyctl_pkey_params {
    __s32           key_id;     /* asymmetric key 序列号 */
    __u32           in_len;     /* 输入数据长度 */
    union {
        __u32       out_len;    /* 输出缓冲区长度 */
        __u32       in2_len;    /* 签名验证时第二个输入长度 */
    };
    __u32           __spare[7]; /* 预留 */
};
```

这些操作最终调用 `asymmetric_key_eds_op()` 和 `asymmetric_key_verify_signature()`，由具体的非对称密钥算法（RSA/EC）实现。密钥材料始终留在内核中，用户态只能使用结果。

### 29.3 TPM 密钥与 PKCS#11 的映射

虽然 Linux 内核密钥系统不直接实现 PKCS#11 接口，但 `openssl-tpm2-engine`、`tpm2-pkcs11` 等用户态库通过以下方式将 TPM 密钥桥接到 PKCS#11：

```
PKCS#11 应用
    |
    v
pkcs11-provider / tpm2-pkcs11
    |
    +-- C_Sign()   --> keyctl(KEYCTL_PKEY_SIGN, tpm_key_id, ...) 或
    |                   直接调用 tpm2-tss 库 --> /dev/tpmrm0
    |
    +-- C_Decrypt() --> 类似
    |
    +-- C_GenerateKeyPair() --> keyctl add trusted ... / tpm2_createprimary
```

通过 trusted key 机制，TPM 内的非对称密钥（如 EK 或 AIK）可以通过 PKCS#11 接口暴露给 OpenSSL/GnuTLS，实现 TLS 服务端使用 TPM 私钥而私钥永不离开 TPM 的目标。

---

## 30. 网络命名空间与密钥隔离

Linux 密钥系统通过 `key_tag` 实现网络命名空间级别的密钥隔离（`include/linux/key.h` 中的 `key_tag`）：

**设计目标**：不同 network namespace 中的相同 key description 应该能存储不同的密钥（例如，每个容器有自己的 TLS 密钥缓存，互不干扰）。

**实现机制**：

1. 具有 `KEY_TYPE_NET_DOMAIN` 标志的 key type（如 DNS resolver 使用的 `dns_resolver`）在构建索引键时使用当前 net namespace 的 `key_domain`
2. `key_set_index_key()` 函数（`security/keys/keyring.c`，第 214-229 行）：

```c
void key_set_index_key(struct keyring_index_key *index_key)
{
    if (!index_key->domain_tag) {
        if (index_key->type->flags & KEY_TYPE_NET_DOMAIN)
            index_key->domain_tag = current->nsproxy->net_ns->key_domain;
        else
            index_key->domain_tag = &default_domain_tag; /* 共享域 */
    }
    hash_key_type_and_desc(index_key);
}
```

3. 当 network namespace 销毁时，`key_remove_domain()` 标记该域为 dead，并触发 GC 清理所有属于该 namespace 的密钥

这样，两个容器使用相同 description 的 `dns_resolver` key 不会互相冲突，因为它们的 `domain_tag` 指向不同的 net namespace `key_domain` 对象。

**用户态密钥不隔离**：普通的 `user`、`trusted`、`encrypted` 类型密钥没有 `KEY_TYPE_NET_DOMAIN` 标志，使用 `default_domain_tag`，在所有命名空间中共享命名空间（但受 UID/权限保护）。

---

## 31. 关键路径总结（扩展）

### 31.1 创建 TPM sealed trusted key 的完整路径

```
用户态:
  keyctl add trusted my_key "new 32 keyhandle=0x81000001" @s

内核:
  sys_add_key()                              keyctl.c:74
    key_create_or_update()                   key.c
      key_alloc("trusted", ...)              key.c:224
        key_user_lookup(uid)                 key.c:50
        kmem_cache_zalloc(key_jar)           key.c:277
        key_alloc_serial(key)                key.c:133
        security_key_alloc()                 LSM hook
      trusted_instantiate()                  trusted_core.c
        datablob_parse("new 32 ...")         trusted_core.c:82
        trusted_payload_alloc()              trusted_core.c:129
        trusted_key_seal()                   静态调用 --> trusted_tpm2.c
          tpm2_seal_trusted()                trusted_tpm2.c:232
            tpm_try_get_ops(chip)
            tpm2_start_auth_session(chip)    建立 HMAC 会话
            tpm_buf_init(TPM2_CC_CREATE)
            tpm_buf_append_name(keyhandle)
            tpm_buf_append_hmac_session()
            [写入 sensitive/public 数据]
            tpm_buf_fill_hmac_session()
            tpm_transmit_cmd()               发送到物理/虚拟 TPM
            tpm_buf_check_hmac_response()
            tpm2_key_encode()                ASN.1 编码 blob
      key_instantiate_and_link()             key.c:427
        mark_key_instantiated(KEY_IS_POSITIVE)
        assoc_array_insert(keyring, key)     插入 session keyring
```

### 31.2 encrypted key 创建完整路径

```
用户态:
  keyctl add encrypted vol_key "new trusted:my_key 64" @s

内核:
  sys_add_key("encrypted", "vol_key", "new trusted:my_key 64", ...)
    encrypted_instantiate()                  encrypted.c
      datablob_parse("new trusted:my_key 64", ...)
      encrypted_key_alloc()                  分配 encrypted_key_payload
      request_master_key("trusted:my_key")   查找 master trusted key
        request_key(&key_type_trusted, "my_key", NULL)
          --> 在 keyring 中找到之前创建的 trusted key
          --> 返回 key 引用（此时 payload->key 是明文密钥）
      get_random_bytes(iv, AES_BLOCK_SIZE)   生成随机 IV
      get_derived_key(ENC_KEY, master_key, ...)  派生加密密钥
      crypto_skcipher_encrypt(decrypted --> encrypted)  CBC-AES 加密
      datablob_hmac_append()                 计算并追加 HMAC
```

### 31.3 keyring 搜索完整路径

```
keyring_search(keyring, type, description, recurse=true)
  |
  +-- 构造 keyring_search_context:
  |     index_key.type = type
  |     index_key.description = description
  |     match_data.cmp = key_default_cmp (strcmp)
  |     match_data.lookup_type = DIRECT
  |     flags = KEYRING_SEARCH_DO_STATE_CHECK | KEYRING_SEARCH_RECURSE
  |
  +-- type->match_preparse(&ctx.match_data)  (如有特殊匹配)
  |
  +-- rcu_read_lock()
  +-- keyring_search_rcu(keyring_ref, &ctx)
  |     +-- search_nested_keyrings(keyring, ctx)
  |           +-- 检查顶层 keyring 本身是否匹配
  |           +-- search_keyring(keyring, ctx)
  |           |     assoc_array_find(&keyring->keys, ..., &index_key)
  |           |       --> keyring_search_iterator(object, ctx)
  |           |             --> key_default_cmp(key, &match_data)
  |           |             --> key_task_permission(...)
  |           +-- [递归遍历嵌套 keyring，深度 <= 6]
  |           +-- 找到时：设置 ctx->result，更新 last_used_at
  |
  +-- rcu_read_unlock()
  +-- type->match_free(&ctx.match_data)
  +-- return key_ref (带 possession 标记)
```

### 31.4 IMA 文件度量的密钥验证路径

```
文件访问 --> ima_file_check()
    --> ima_appraise_measurement()
    --> verify_digsig()
        --> keyring_search(.ima keyring)       寻找签名证书
        --> asymmetric_key_verify_signature()
            --> 使用 X.509 公钥验证 IMA 签名
```

### 31.5 TPM PCR 扩展路径（IMA 度量）

```
ima_pcr_extend()
  --> tpm_pcr_extend(chip, PCR_10, digests)
      --> tpm2_pcr_extend()                   tpm2-cmd.c:184
          --> tpm2_start_auth_session()        HMAC 保护
          --> tpm_buf_init(TPM2_CC_PCR_EXTEND)
          --> tpm_buf_append_name(pcr_idx)
          --> [遍历 allocated_banks，追加每个 bank 的摘要]
          --> tpm_buf_fill_hmac_session()
          --> tpm_transmit_cmd()
          --> tpm_buf_check_hmac_response()
```

### 31.6 系统启动时密钥环初始化顺序

```
内核启动（init/main.c）
  |
  +-- security_init()                 LSM 框架初始化
  +-- keys_init()                     密钥系统初始化
  |     key_jar = kmem_cache_create()  创建 key slab 缓存
  |     key_init_acls()               初始化 ACL 系统
  +-- ima_init()                      IMA 初始化
  |     ima_init_keyring()            创建 .ima keyring（限制只读）
  +-- ima_mok_init()                  创建 .ima_blacklist keyring
  +-- load_system_certificate_list()  将内核编译时嵌入的证书加载到 .builtin_trusted_keys
  +-- load_secondary_trusted_keys()   （如果配置）
  +-- tpm_init()                      TPM 子系统初始化
  |     tpm_chip_alloc()              分配 tpm_chip 结构
  |     tpm2_sessions_init()          建立 NULL seed 会话
  +-- tpm_key_init()                  trusted key 类型注册（若配置了 TPM 后端）
  +-- encrypted_key_init()            encrypted key 类型注册
```

---

## 32. 附录：关键文件索引（完整版）

### 内核密钥子系统

| 文件路径 | 功能 |
|---------|------|
| `include/linux/key.h` | `struct key`、权限常量、`key_ref_t`、API 声明 |
| `include/linux/key-type.h` | `struct key_type` 接口定义 |
| `include/uapi/linux/keyctl.h` | `KEYCTL_*` 命令常量、特殊 keyring ID |
| `include/keys/user-type.h` | `user_key_payload` 结构、API |
| `include/keys/encrypted-type.h` | `encrypted_key_payload` 结构 |
| `include/keys/trusted-type.h` | `trusted_key_payload`、`trusted_key_ops` |
| `security/keys/key.c` | `key_alloc()`、`key_user_lookup()`、序列号分配 |
| `security/keys/keyring.c` | `key_type_keyring`、`search_nested_keyrings()`、哈希函数 |
| `security/keys/keyctl.c` | `sys_add_key()`、keyctl 系统调用分发 |
| `security/keys/permission.c` | `key_task_permission()`、`key_validate()` |
| `security/keys/process_keys.c` | 进程密钥环管理、`install_thread_keyring_to_cred()` |
| `security/keys/request_key.c` | `call_sbin_request_key()`、授权密钥机制 |
| `security/keys/request_key_auth.c` | `request_key_auth` 类型实现 |
| `security/keys/gc.c` | 密钥 GC：`key_garbage_collector()`、`key_set_expiry()` |
| `security/keys/persistent.c` | 持久化密钥环：`keyctl_get_persistent()` |
| `security/keys/dh.c` | `KEYCTL_DH_COMPUTE` 实现 |
| `security/keys/user_defined.c` | `key_type_user`、`key_type_logon` 实现 |
| `security/keys/big_key.c` | 大 key 类型（>1KB payload 使用文件存储） |
| `security/keys/proc.c` | `/proc/keys`、`/proc/key-users` 实现 |
| `security/keys/sysctl.c` | `/proc/sys/kernel/keys/` sysctl 接口 |

### encrypted key 子系统

| 文件路径 | 功能 |
|---------|------|
| `security/keys/encrypted-keys/encrypted.c` | encrypted key 类型主实现 |
| `security/keys/encrypted-keys/masterkey_trusted.c` | 使用 trusted key 作为 master key 的辅助 |
| `security/keys/encrypted-keys/ecryptfs_format.c` | ecryptfs 格式兼容处理 |

### trusted key 子系统

| 文件路径 | 功能 |
|---------|------|
| `security/keys/trusted-keys/trusted_core.c` | trusted key 类型注册、多后端框架、datablob 解析 |
| `security/keys/trusted-keys/trusted_tpm2.c` | `tpm2_seal_trusted()`、`tpm2_unseal_trusted()`、ASN.1 编解码 |
| `security/keys/trusted-keys/trusted_tpm1.c` | TPM 1.2 seal/unseal、OSAP 会话、HMAC 验证 |
| `security/keys/trusted-keys/trusted_tee.c` | ARM TrustZone TEE 后端 |
| `security/keys/trusted-keys/trusted_caam.c` | NXP CAAM 加密处理器后端 |
| `security/keys/trusted-keys/trusted_dcp.c` | NXP DCP 协处理器后端 |
| `security/keys/trusted-keys/trusted_pkwm.c` | Packet Key Wrap Mode 后端 |

### 系统密钥环与完整性

| 文件路径 | 功能 |
|---------|------|
| `certs/system_keyring.c` | 系统级密钥环、`builtin_trusted_keys`、`secondary_trusted_keys` |
| `security/integrity/ima/ima_mok.c` | `.ima_blacklist` 密钥环 |
| `security/integrity/ima/ima_asymmetric_keys.c` | IMA key 度量 hook |
| `security/integrity/platform_certs/` | 平台固件证书加载（UEFI DB、MOK） |

### TPM 核心驱动

| 文件路径 | 功能 |
|---------|------|
| `include/linux/tpm.h` | `struct tpm_chip`、`struct tpm_class_ops`、TPM2 枚举 |
| `drivers/char/tpm/tpm-chip.c` | TPM 设备注册、`tpm_class`、局部性管理 |
| `drivers/char/tpm/tpm-interface.c` | `tpm_transmit_cmd()`、`tpm_try_transmit()`、命令计时 |
| `drivers/char/tpm/tpm-buf.c` | `tpm_buf_*` 系列操作 |
| `drivers/char/tpm/tpm2-cmd.c` | `tpm2_pcr_extend()`、`tpm2_pcr_read()`、哈希映射 |
| `drivers/char/tpm/tpm2-sessions.c` | HMAC 会话：`tpm2_auth`、NULL seed 管理、ECDH 协商 |
| `drivers/char/tpm/tpm2-space.c` | TPM2 上下文空间管理（Resource Manager 核心） |
| `drivers/char/tpm/tpm1-cmd.c` | TPM 1.2 命令时序表、`tpm1_calc_ordinal_duration()` |
| `drivers/char/tpm/tpm-dev.c` | `/dev/tpm0` 文件操作 |
| `drivers/char/tpm/tpmrm-dev.c` | `/dev/tpmrm0` Resource Manager 文件操作 |
| `drivers/char/tpm/tpm-dev-common.c` | tpm0/tpmrm0 共享读写逻辑 |
| `drivers/char/tpm/tpm-sysfs.c` | TPM sysfs 属性（PCR 值、版本、null_key_digest 等）|
| `drivers/char/tpm/tpm_vtpm_proxy.c` | 虚拟 TPM 代理驱动 |
| `drivers/char/tpm/tpm_tis_core.c` | TIS 接口核心（LPC/SPI 物理 TPM）|
| `drivers/char/tpm/tpm_tis.c` | TIS LPC 总线绑定 |
| `drivers/char/tpm/tpm_tis_spi_main.c` | TIS SPI 总线绑定 |
| `drivers/char/tpm/tpm_crb.c` | CRB 接口驱动（TPM 2.0 新接口，含 Pluton）|
| `drivers/char/tpm/tpm_ftpm_tee.c` | TEE 内固件 TPM 驱动（fTPM）|
| `drivers/char/tpm/tpm_ibmvtpm.c` | IBM 虚拟 TPM（PowerVM）驱动 |

### 非对称密钥与 PKCS#11

| 文件路径 | 功能 |
|---------|------|
| `crypto/asymmetric_keys/asymmetric_type.c` | asymmetric key 类型主实现 |
| `crypto/asymmetric_keys/x509_public_key.c` | X.509 证书解析与密钥实例化 |
| `security/keys/keyctl_pkey.c` | `KEYCTL_PKEY_*` 操作实现 |

---

*由 Claude Code 分析生成*

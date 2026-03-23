# Linux 内核加密框架深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`crypto/` | `include/linux/crypto.h` | `include/crypto/`

---

## 目录

1. [内核加密框架概述](#1-内核加密框架概述)
2. [Crypto API 框架核心](#2-crypto-api-框架核心)
3. [对称加密（SKCIPHER）](#3-对称加密skcipher)
4. [AEAD 认证加密](#4-aead-认证加密)
5. [哈希算法（HASH / SHASH / AHASH）](#5-哈希算法hash--shash--ahash)
6. [公钥加密（AKCIPHER / KPP）](#6-公钥加密akcipher--kpp)
7. [随机数生成器（RNG）](#7-随机数生成器rng)
8. [压缩算法](#8-压缩算法)
9. [实际应用层](#9-实际应用层)
10. [加密测试框架](#10-加密测试框架)

---

## 1. 内核加密框架概述

### 1.1 为什么内核需要加密

Linux 内核加密框架（Crypto API，也称 Scatterlist Cryptographic API）诞生于 2002 年，由 James Morris 和 David S. Miller 最初提交，后由 Herbert Xu 持续维护演进。其核心动机是：**内核自身的多个子系统需要加密能力，但不应各自为战、重复造轮子**。

主要使用场景如下：

```
+------------------+        +------------------+        +------------------+
|    dm-crypt      |        |   IPsec / ESP    |        |   kTLS offload   |
|  (磁盘全盘加密)  |        |  (网络层加密)    |        |  (内核 TLS)      |
+--------+---------+        +--------+---------+        +--------+---------+
         |                           |                           |
         v                           v                           v
+------------------------------------------------------------+
|                   Linux Crypto API                         |
|  (统一的算法注册、查找、调度、硬件加速接口)                 |
+------------------------------------------------------------+
         |                           |                           |
         v                           v                           v
+------------------+        +------------------+        +------------------+
|  软件实现        |        |  AES-NI 指令集   |        |  硬件加密引擎    |
|  (纯 C/汇编)     |        |  (x86 加速)      |        |  (QCE, CAAM...)  |
+------------------+        +------------------+        +------------------+
```

**主要调用方**：

| 子系统 | 位置 | 使用的算法 |
|--------|------|-----------|
| dm-crypt | `drivers/md/dm-crypt.c` | AES-CBC, AES-XTS, ChaCha20 |
| IPsec | `net/xfrm/`, `net/ipv4/esp4.c` | AES-GCM, AES-CBC, SHA-256 |
| TLS offload | `net/tls/` | AES-GCM, ChaCha20-Poly1305 |
| eCryptfs | `fs/ecryptfs/` | AES, MD5, SHA-1 |
| WireGuard | `drivers/net/wireguard/` | ChaCha20-Poly1305, BLAKE2s, Curve25519 |
| fscrypt | `fs/crypto/` | AES-256-XTS, AES-256-CTS-CBC |
| AF_ALG | `crypto/af_alg.c` | 暴露给用户态的 socket 接口 |

### 1.2 设计原则

Crypto API 遵循以下设计原则：

- **算法与使用者解耦**：调用方只需指定算法名（如 `"cbc(aes)"`），框架自动选择最高优先级的实现（软件或硬件加速）
- **分层抽象**：区分原语层（单块加密）和模式层（CBC/GCM 等）
- **异步支持**：通过 `crypto_async_request` + 完成回调，支持硬件加速的异步操作
- **scatterlist 接口**：数据以 scatter/gather list 形式传递，避免不必要的内存拷贝
- **优先级仲裁**：多个同名算法通过 `cra_priority` 竞争，内核自动选高优先级实现

---

## 2. Crypto API 框架核心

### 2.1 `crypto_alg` 基础结构体

所有加密算法的根结构体定义于 `include/linux/crypto.h`：

```c
// include/linux/crypto.h:332
struct crypto_alg {
    struct list_head cra_list;       // 全局算法链表节点
    struct list_head cra_users;      // 使用此算法的 spawn 列表

    u32 cra_flags;                   // 算法类型与属性标志
    unsigned int cra_blocksize;      // 最小块大小（字节）
    unsigned int cra_ctxsize;        // 算法上下文内存大小
    unsigned int cra_alignmask;      // 对齐掩码（输入/输出缓冲区）
    unsigned int cra_reqsize;        // 请求上下文大小

    int cra_priority;                // 优先级（越高越优先被选中）
    refcount_t cra_refcnt;           // 引用计数

    char cra_name[CRYPTO_MAX_ALG_NAME];        // 通用算法名，如 "cbc(aes)"
    char cra_driver_name[CRYPTO_MAX_ALG_NAME]; // 驱动唯一名，如 "cbc-aes-aesni"

    const struct crypto_type *cra_type;  // 算法类型操作集

    union {
        struct cipher_alg cipher;    // 单块密码操作集
    } cra_u;

    int (*cra_init)(struct crypto_tfm *tfm);   // 废弃，不再使用
    void (*cra_exit)(struct crypto_tfm *tfm);  // 废弃，不再使用
    void (*cra_destroy)(struct crypto_alg *alg);

    struct module *cra_module;       // 所属模块（THIS_MODULE）
} CRYPTO_MINALIGN_ATTR;
```

`CRYPTO_MINALIGN_ATTR` 确保结构体按照 DMA 安全对齐，在 ARM/ARM64 上避免 cache 行共享问题（`include/linux/crypto.h:173`）。

`CRYPTO_MAX_ALG_NAME` 为 128 字节（`include/linux/crypto.h:158`），足以容纳嵌套算法名如 `"authenc(hmac(sha256),cbc(aes))"`.

### 2.2 算法类型枚举

算法类型通过 `cra_flags` 的低 4 位指定，定义于 `include/linux/crypto.h:24`：

```
算法类型常量（cra_flags & CRYPTO_ALG_TYPE_MASK）
────────────────────────────────────────────────────
CRYPTO_ALG_TYPE_CIPHER    = 0x01  单块对称密码（如 aes, des3_ede）
CRYPTO_ALG_TYPE_AEAD      = 0x03  认证加密（GCM, CCM）
CRYPTO_ALG_TYPE_LSKCIPHER = 0x04  线性对称密钥密码（新 API）
CRYPTO_ALG_TYPE_SKCIPHER  = 0x05  对称密钥密码（CBC, CTR 等模式）
CRYPTO_ALG_TYPE_AKCIPHER  = 0x06  非对称加密（RSA）
CRYPTO_ALG_TYPE_SIG       = 0x07  数字签名
CRYPTO_ALG_TYPE_KPP       = 0x08  密钥协商（ECDH, DH）
CRYPTO_ALG_TYPE_ACOMPRESS = 0x0a  异步压缩
CRYPTO_ALG_TYPE_SCOMPRESS = 0x0b  同步压缩
CRYPTO_ALG_TYPE_RNG       = 0x0c  随机数生成器
CRYPTO_ALG_TYPE_SHASH     = 0x0e  同步哈希
CRYPTO_ALG_TYPE_AHASH     = 0x0f  异步哈希
```

高位标志控制算法行为（`include/linux/crypto.h:41`）：

```c
#define CRYPTO_ALG_LARVAL           0x00000010  // 正在测试中，尚未就绪
#define CRYPTO_ALG_DEAD             0x00000020  // 已被注销
#define CRYPTO_ALG_ASYNC            0x00000080  // 异步算法
#define CRYPTO_ALG_NEED_FALLBACK    0x00000100  // 需要软件回退
#define CRYPTO_ALG_TESTED           0x00000400  // 已通过运行时测试
#define CRYPTO_ALG_INSTANCE         0x00000800  // 由模板实例化
#define CRYPTO_ALG_KERN_DRIVER_ONLY 0x00001000  // 仅内核驱动可用
#define CRYPTO_ALG_INTERNAL         0x00002000  // 仅供其他密码内部使用
#define CRYPTO_ALG_FIPS_INTERNAL    0x00020000  // FIPS 内部组件
#define CRYPTO_ALG_ALLOCATES_MEMORY 0x00010000  // 处理过程可能分配内存
```

### 2.3 算法注册与注销

算法注册的核心函数定义于 `crypto/algapi.c`：

```c
// crypto/algapi.c:431
int crypto_register_alg(struct crypto_alg *alg)
{
    struct crypto_larval *larval;
    bool test_started = false;
    LIST_HEAD(algs_to_put);
    int err;

    alg->cra_flags &= ~CRYPTO_ALG_DEAD;
    err = crypto_check_alg(alg);      // 检查算法合法性
    if (err)
        return err;

    if (alg->cra_flags & CRYPTO_ALG_DUP_FIRST && ...) {
        // 为可热拔插硬件复制算法描述符到 kmalloc 内存
        p = kmemdup(p, algsize + sizeof(*alg), GFP_KERNEL);
        ...
    }

    down_write(&crypto_alg_sem);      // 持有全局算法读写锁
    larval = __crypto_register_alg(alg, &algs_to_put);
    if (!IS_ERR_OR_NULL(larval)) {
        test_started = crypto_boot_test_finished();
        larval->test_started = test_started;
    }
    up_write(&crypto_alg_sem);

    if (test_started)
        crypto_schedule_test(larval); // 调度异步 KAT 测试
    ...
    return 0;
}
EXPORT_SYMBOL_GPL(crypto_register_alg);
```

注销函数 `crypto_unregister_alg()` 会设置 `CRYPTO_ALG_DEAD` 标志，并通知所有依赖该算法的模板实例（通过 `crypto_remove_spawns()`）。

注册流程如下：

```
driver init
    │
    ▼
crypto_register_alg()
    │
    ├─ crypto_check_alg()     ← 参数合法性校验
    │
    ├─ down_write(&crypto_alg_sem)
    │
    ├─ __crypto_register_alg()
    │       ├─ 检查是否已存在同名算法
    │       ├─ 创建 crypto_larval（占位符）
    │       └─ list_add() 加入全局算法链表
    │
    ├─ up_write(&crypto_alg_sem)
    │
    └─ crypto_schedule_test()  ← 触发 KAT 自测
           │
           └─ crypto_alg_tested()  ← 测试通过后激活算法
                  └─ 唤醒等待此算法的 crypto_larval
```

### 2.4 模板（Template）机制

Crypto API 的模板机制允许将简单算法组合成复合算法，如 `cbc(aes)`、`hmac(sha256)`、`authenc(hmac(sha256),cbc(aes))`。

模板结构体定义于 `include/crypto/algapi.h:74`：

```c
struct crypto_template {
    struct list_head list;
    struct hlist_head instances;  // 此模板创建的所有实例
    struct hlist_head dead;
    struct module *module;

    struct work_struct free_work;

    int (*create)(struct crypto_template *tmpl, struct rtattr **tb);
    // create 回调解析参数并实例化组合算法

    char name[CRYPTO_MAX_ALG_NAME];
};
```

模板的工作原理：

```
用户请求 "cbc(aes)"
       │
       ▼
crypto_find_alg("cbc(aes)")
       │
       ├─ 查找全局算法链表，未找到直接匹配
       │
       ├─ 解析模板名 "cbc"，子算法 "aes"
       │
       └─ crypto_template->create()    ← cbc 模板的 create 回调
              ├─ 查找 "aes" 的 CRYPTO_ALG_TYPE_CIPHER 实现
              ├─ 分配 crypto_instance
              ├─ 注册新实例到全局算法链表
              │   cra_flags |= CRYPTO_ALG_INSTANCE
              └─ 返回组合后的 skcipher_alg
```

典型模板注册示例（以 CBC 模板为例）：

```c
// crypto/cbc.c
static struct crypto_template crypto_cbc_tmpl = {
    .name   = "cbc",
    .create = crypto_cbc_create,
    .module = THIS_MODULE,
};
```

内核启动时通过 `crypto_register_template()` 注册所有内置模板。

### 2.5 `crypto_alloc_*()` 使用者 API

使用者通过 `crypto_alloc_*()` 系列函数获取算法句柄（transform handle, tfm）：

```
crypto_alloc_skcipher("cbc(aes)", 0, 0)
       │
       ▼
crypto_find_alg()           ← 在全局链表中查找，必要时触发模块加载
       │
       ▼
alg->cra_type->alloc(alg)   ← 分配 tfm，执行 init
       │
       ▼
返回 struct crypto_skcipher *   ← 调用方持有，直到 crypto_free_skcipher()
```

`crypto_wait` 结构体用于将异步操作转为同步等待（`include/linux/crypto.h:364`）：

```c
struct crypto_wait {
    struct completion completion;
    int err;
};

// 辅助宏在栈上声明等待对象
#define DECLARE_CRYPTO_WAIT(_wait) \
    struct crypto_wait _wait = { \
        COMPLETION_INITIALIZER_ONSTACK((_wait).completion), 0 }

// 等待异步操作完成
static inline int crypto_wait_req(int err, struct crypto_wait *wait)
{
    switch (err) {
    case -EINPROGRESS:
    case -EBUSY:
        wait_for_completion(&wait->completion);
        reinit_completion(&wait->completion);
        err = wait->err;
        break;
    }
    return err;
}
```

---

## 3. 对称加密（SKCIPHER）

### 3.1 核心数据结构

#### `struct crypto_skcipher` — 变换句柄

```c
// include/crypto/skcipher.h:53
struct crypto_skcipher {
    unsigned int reqsize;   // 请求上下文大小（算法私有状态）
    struct crypto_tfm base; // 嵌入的通用 tfm
};
```

#### `struct skcipher_request` — 加解密请求

```c
// include/crypto/skcipher.h:40
struct skcipher_request {
    unsigned int cryptlen;              // 待加密/解密字节数

    u8 *iv;                             // 初始化向量指针

    struct scatterlist *src;            // 输入散列表
    struct scatterlist *dst;            // 输出散列表

    struct crypto_async_request base;   // 嵌入的异步请求（含回调）

    void *__ctx[] CRYPTO_MINALIGN_ATTR; // 算法私有上下文（变长）
};
```

#### `struct skcipher_alg` — 算法定义

```c
// include/crypto/skcipher.h:151
struct skcipher_alg {
    int (*setkey)(struct crypto_skcipher *tfm, const u8 *key,
                  unsigned int keylen);
    int (*encrypt)(struct skcipher_request *req);
    int (*decrypt)(struct skcipher_request *req);
    int (*export)(struct skcipher_request *req, void *out);
    int (*import)(struct skcipher_request *req, const void *in);
    int (*init)(struct crypto_skcipher *tfm);
    void (*exit)(struct crypto_skcipher *tfm);

    unsigned int walksize;   // 一次处理的最优块倍数（SIMD 批量处理）

    union {
        struct SKCIPHER_ALG_COMMON;   // min_keysize, max_keysize, ivsize, chunksize...
        struct skcipher_alg_common co;
    };
};
```

`SKCIPHER_ALG_COMMON` 宏（`include/crypto/skcipher.h:86`）展开为：
- `min_keysize` / `max_keysize`：密钥长度范围
- `ivsize`：IV 大小（ECB 为 0，CBC/CTR/XTS 各不同）
- `chunksize`：流密码（CTR）的块边界大小
- `statesize`：可导出的内部状态大小

#### `struct lskcipher_alg` — 线性 SKCIPHER（新 API）

```c
// include/crypto/skcipher.h:202
struct lskcipher_alg {
    int (*setkey)(struct crypto_lskcipher *tfm, const u8 *key,
                  unsigned int keylen);
    int (*encrypt)(struct crypto_lskcipher *tfm, const u8 *src,
                   u8 *dst, unsigned len, u8 *siv, u32 flags);
    int (*decrypt)(struct crypto_lskcipher *tfm, const u8 *src,
                   u8 *dst, unsigned len, u8 *siv, u32 flags);
    int (*init)(struct crypto_lskcipher *tfm);
    void (*exit)(struct crypto_lskcipher *tfm);

    struct skcipher_alg_common co;
};
```

lskcipher（线性 skcipher）是 6.x 引入的新 API，直接使用虚拟地址而非 scatterlist，减少了 sg 操作开销，适合 CPU 端软件实现。

### 3.2 `skcipher_walk` 迭代器

`skcipher_walk` 是遍历 scatterlist 的迭代辅助结构，由 `skcipher_walk_virt()` 初始化：

```
skcipher_walk_virt(walk, req, atomic)
       │
       ├─ 解析 src/dst scatterlist
       ├─ 处理跨页边界、对齐问题
       └─ 设置 walk->src.virt.addr / walk->dst.virt.addr

while ((nbytes = walk.nbytes)) {
    // 处理当前片段
    aesni_ecb_enc(ctx, walk.dst.virt.addr,
                  walk.src.virt.addr, nbytes & mask);
    skcipher_walk_done(&walk, nbytes_left);  // 前进游标
}
```

`walk.nbytes` 为零时循环结束。对于跨越不连续内存的情况，walk 会自动分配临时缓冲区并进行数据搬移。

### 3.3 操作模式

#### ECB（电子密码本模式）

最简单的模式，每块独立加密，无 IV，无块间依赖：

```
明文: [B0][B1][B2][B3]
       │   │   │   │
      AES AES AES AES  （独立加密，密钥相同）
       │   │   │   │
密文: [C0][C1][C2][C3]
```

安全性最差（相同明文块产生相同密文块），实际中仅作为底层原语使用。

#### CBC（密码块链接模式）

```
IV ──┐
     XOR ──► AES ──► C0 ──┐
B0 ──┘                     XOR ──► AES ──► C1 ──┐
                      B1 ──┘                     XOR ──► AES ──► C2
                                            B2 ──┘
```

- IV 大小：16 字节（AES 块大小）
- 解密可并行，加密必须串行
- dm-crypt 默认模式（逐扇区 CBC with ESSIV）

#### CTR（计数器模式）

```
Counter[0] ──► AES ──► keystream[0] ──XOR──► C0
Counter[1] ──► AES ──► keystream[1] ──XOR──► C1
Counter[2] ──► AES ──► keystream[2] ──XOR──► C2
```

- 将块密码转化为流密码，`blocksize` 为 1（按字节粒度），`chunksize` 为 16
- 加解密完全对称，均为 XOR
- 支持随机访问（预计算任意位置 keystream）

#### XTS（XEX Tweakable Block Cipher + Stealing）

```
Tweak = AES_K2(IV ⊕ sector_number)
C_i = AES_K1(P_i ⊕ Tweak_i) ⊕ Tweak_i
Tweak_i+1 = GF(2^128) 乘法旋转 Tweak_i
```

- 专为磁盘加密设计，每个 512 字节扇区独立加密
- 需要两个 AES 密钥（总密钥长度 256 或 512 位）
- fscrypt 和 dm-crypt 磁盘加密的标准模式
- `ivsize` = 16（存储扇区偏移）

### 3.4 AES-NI 硬件加速

x86 平台的 AES-NI 实现位于 `arch/x86/crypto/aesni-intel_glue.c`，关键代码：

```c
// arch/x86/crypto/aesni-intel_glue.c:97
static int aes_set_key_common(struct crypto_aes_ctx *ctx,
                               const u8 *in_key, unsigned int key_len)
{
    int err;

    if (!crypto_simd_usable())
        return aes_expandkey(ctx, in_key, key_len);  // 软件回退

    err = aes_check_keylen(key_len);
    if (err)
        return err;

    kernel_fpu_begin();         // 保存 FPU/SIMD 上下文
    aesni_set_key(ctx, in_key, key_len);  // 调用汇编实现密钥扩展
    kernel_fpu_end();           // 恢复 FPU/SIMD 上下文
    return 0;
}
```

ECB 加密循环（`arch/x86/crypto/aesni-intel_glue.c:121`）：

```c
static int ecb_encrypt(struct skcipher_request *req)
{
    struct crypto_skcipher *tfm = crypto_skcipher_reqtfm(req);
    struct crypto_aes_ctx *ctx = aes_ctx(crypto_skcipher_ctx(tfm));
    struct skcipher_walk walk;
    unsigned int nbytes;
    int err;

    err = skcipher_walk_virt(&walk, req, false);

    while ((nbytes = walk.nbytes)) {
        kernel_fpu_begin();
        aesni_ecb_enc(ctx, walk.dst.virt.addr, walk.src.virt.addr,
                      nbytes & AES_BLOCK_MASK);
        kernel_fpu_end();
        nbytes &= AES_BLOCK_SIZE - 1;
        err = skcipher_walk_done(&walk, nbytes);
    }
    return err;
}
```

### 3.5 `crypto_simd_usable()` 上下文保护

`crypto_simd_usable()` 检查当前上下文是否可以使用 SIMD 指令（`include/crypto/internal/simd.h`）：

```c
static inline bool crypto_simd_usable(void)
{
    return may_use_simd();
}
```

`may_use_simd()` 在以下情况返回 false：
- 当前处于硬件中断（hard IRQ）上下文
- 当前处于不可抢占的 NMI 上下文
- 当前 task 的 FPU 上下文尚未保存（`preempt_count() > 0` 且未持有 FPU）

`kernel_fpu_begin()` / `kernel_fpu_end()` 成对调用，使用 `XSAVE`/`XRSTOR` 指令保存和恢复 XMM/YMM/ZMM 寄存器，确保不破坏用户态的 FPU 状态：

```
内核代码                         FPU 状态
────────────────────────────────────────────────────
kernel_fpu_begin()  ─────────►  保存当前 xstate 到 fpu_state
                                 开启 CR0.TS = 0 允许 FP 访问
AES-NI 指令集运算               使用 XMM 寄存器
kernel_fpu_end()    ─────────►  恢复 xstate 从 fpu_state
                                 或标记 FPU 上下文脏位
```

若 `crypto_simd_usable()` 返回 false，则自动回退到纯 C/汇编软件实现（如 `aes-generic` 或 `aes_expandkey()`），`cra_priority` 较低，确保硬件加速优先。

### 3.6 SKCIPHER API 使用示例

```c
// 1. 分配 tfm 句柄
struct crypto_skcipher *tfm = crypto_alloc_skcipher("cbc(aes)", 0, 0);
if (IS_ERR(tfm))
    return PTR_ERR(tfm);

// 2. 设置密钥（AES-128 使用 16 字节，AES-256 使用 32 字节）
ret = crypto_skcipher_setkey(tfm, key, key_len);

// 3. 分配请求对象
struct skcipher_request *req = skcipher_request_alloc(tfm, GFP_KERNEL);

// 4. 设置异步回调（同步场景用 crypto_wait）
DECLARE_CRYPTO_WAIT(wait);
skcipher_request_set_callback(req, CRYPTO_TFM_REQ_MAY_BACKLOG,
                              crypto_req_done, &wait);

// 5. 设置数据缓冲区
skcipher_request_set_crypt(req, src_sg, dst_sg, nbytes, iv);

// 6. 执行加密（同步等待）
ret = crypto_wait_req(crypto_skcipher_encrypt(req), &wait);

// 7. 清理
skcipher_request_free(req);
crypto_free_skcipher(tfm);
```

---

## 4. AEAD 认证加密

### 4.1 AEAD 概念与内存布局

AEAD（Authenticated Encryption with Associated Data）同时提供数据保密性和完整性。GCM 是最常见的 AEAD 模式。

内存布局（`include/crypto/aead.h:44`）：

```
加密输入 scatterlist:
┌──────────────────┬─────────────────────────────┐
│  Associated Data │       Plaintext              │
│  (assoclen 字节) │       (cryptlen 字节)        │
└──────────────────┴─────────────────────────────┘

加密输出 scatterlist:
┌──────────────────┬─────────────────────────────┬──────────┐
│  Associated Data │       Ciphertext             │ Auth Tag │
│  (assoclen 字节) │       (cryptlen 字节)        │(authsize)│
└──────────────────┴─────────────────────────────┴──────────┘

解密时 -EBADMSG 表示认证失败（完整性被破坏）
```

### 4.2 核心数据结构

#### `struct crypto_aead` — AEAD 句柄

```c
// include/crypto/aead.h:155
struct crypto_aead {
    unsigned int authsize;  // 当前认证标签大小（可通过 setauthsize 调整）
    unsigned int reqsize;   // 请求上下文大小

    struct crypto_tfm base;
};
```

#### `struct aead_request` — AEAD 请求

```c
// include/crypto/aead.h:90
struct aead_request {
    struct crypto_async_request base;

    unsigned int assoclen;   // 附加认证数据（AAD）长度
    unsigned int cryptlen;   // 待加/解密数据长度

    u8 *iv;                  // IV（GCM 通常 12 字节）

    struct scatterlist *src;
    struct scatterlist *dst;

    void *__ctx[] CRYPTO_MINALIGN_ATTR;
};
```

#### `struct aead_alg` — 算法定义

```c
// include/crypto/aead.h:139
struct aead_alg {
    int (*setkey)(struct crypto_aead *tfm, const u8 *key,
                  unsigned int keylen);
    int (*setauthsize)(struct crypto_aead *tfm, unsigned int authsize);
    int (*encrypt)(struct aead_request *req);
    int (*decrypt)(struct aead_request *req);
    int (*init)(struct crypto_aead *tfm);
    void (*exit)(struct crypto_aead *tfm);

    unsigned int ivsize;         // IV 大小（GCM=12, CCM=11-13）
    unsigned int maxauthsize;    // 最大认证标签大小（通常 16）
    unsigned int chunksize;

    struct crypto_alg base;
};
```

### 4.3 AES-GCM 工作原理

GCM（Galois/Counter Mode）组合了 CTR 加密和 GHASH 认证：

```
                         密钥 K
                           │
               ┌───────────┴───────────┐
               │                       │
    IV(96位) + 计数器                  H = AES_K(0)（哈希子密钥）
               │                       │
    ┌──────────▼──────────┐  ┌─────────▼──────────┐
    │   CTR 模式加密      │  │   GHASH 认证        │
    │  P ──XOR──► C       │  │  AAD || C ──GF乘──► T│
    └─────────────────────┘  └───────────────────────┘
               │                       │
           密文 C                  认证标签 T
```

GCM 的 AAD 处理：
- `assoclen` 字段指明 scatterlist 前多少字节是 AAD（附加认证数据）
- AAD 参与 GHASH 计算但不被加密
- 典型 AAD：TLS 记录头（5字节）、IPsec SPI+序号（8字节）

### 4.4 CCM 模式

CCM（Counter with CBC-MAC）是另一个 AEAD 模式，常用于 802.11i（WPA2）和 Bluetooth：

```
CCM IV 结构（TLS，include/net/tls.h:74）:
IV[16] = b0[1] || implicit_nonce[4] || explicit_nonce[8] || length[3]
b0 = TLS_AES_CCM_IV_B0_BYTE = 2  （表示 length 字段宽度为 3 字节 - 1）
```

CCM 与 GCM 对比：
- CCM：先 CBC-MAC 再 CTR，两次遍历数据，不支持并行
- GCM：GHASH（GF 乘法）+ CTR，单次遍历，支持 PCLMULQDQ 硬件加速

### 4.5 ChaCha20-Poly1305

ChaCha20-Poly1305 是 TLS 1.3 和 WireGuard 使用的 AEAD 方案：

```
              密钥(256位) + 随机 nonce(96位)
                           │
              ┌────────────┴────────────┐
              │                         │
   ChaCha20(counter=0) ─────────────► Poly1305 密钥（32字节）
   ChaCha20(counter=1..n) ──XOR──► 密文
              │                         │
         密文 C                  Poly1305(AAD || C || lengths)
                                         │
                                    认证标签 T（16字节）
```

特点：
- 纯软件实现性能优于 AES-GCM（无需 AES-NI）
- 对旁路攻击天然抵抗（无查表操作）
- WireGuard 在所有平台统一使用此算法

### 4.6 AEAD API 使用示例

```c
// 1. 分配 AES-GCM 句柄
struct crypto_aead *tfm = crypto_alloc_aead("gcm(aes)", 0, 0);

// 2. 设置认证标签大小（16 字节 = 128 位）
crypto_aead_setauthsize(tfm, 16);

// 3. 设置密钥（AES-128-GCM 用 16 字节）
crypto_aead_setkey(tfm, key, 16);

// 4. 分配请求
struct aead_request *req = aead_request_alloc(tfm, GFP_KERNEL);

// 5. 设置 AAD、密文/明文数据
aead_request_set_crypt(req, src_sg, dst_sg, plaintext_len, iv);
aead_request_set_ad(req, aad_len);    // 设置 AAD 长度

// 6. 加密（输出 = AAD || 密文 || 认证标签）
ret = crypto_aead_encrypt(req);

// 7. 解密：-EBADMSG 表示认证失败
ret = crypto_aead_decrypt(req);
if (ret == -EBADMSG)
    return -EACCES;  // 数据被篡改
```

---

## 5. 哈希算法（HASH / SHASH / AHASH）

### 5.1 SHASH vs AHASH 设计决策

内核提供两套哈希 API：

| 特性 | SHASH（同步） | AHASH（异步） |
|------|-------------|-------------|
| 执行上下文 | 软中断/进程上下文 | 进程上下文或内核线程 |
| 硬件加速 | 可能，但需同步等待 | 支持真正异步（DMA） |
| 状态描述符 | 栈上的 `shash_desc` | 动态分配的 `ahash_request` |
| 常见用途 | 文件系统校验、IPsec | 硬件加速哈希引擎 |

`struct crypto_ahash` 透明支持两种后端（`include/crypto/hash.h:277`）：

```c
struct crypto_ahash {
    bool using_shash; // 底层实现是 shash 还是真 ahash
    unsigned int statesize;
    unsigned int reqsize;
    struct crypto_tfm base;
};
```

### 5.2 SHASH 核心结构

#### `struct shash_desc` — 操作状态句柄

```c
// include/crypto/hash.h:173
struct shash_desc {
    struct crypto_shash *tfm;    // 所关联的 shash tfm
    void *__ctx[] __aligned(ARCH_SLAB_MINALIGN);  // 算法私有状态
};
```

栈上分配辅助宏（`include/crypto/hash.h:203`）：

```c
#define SHASH_DESC_ON_STACK(shash, ctx)                              \
    char __##shash##_desc[sizeof(struct shash_desc) + HASH_MAX_DESCSIZE] \
        __aligned(__alignof__(struct shash_desc));                   \
    struct shash_desc *shash = (struct shash_desc *)__##shash##_desc
```

`HASH_MAX_DESCSIZE` 考虑了最坏情况 `hmac(sha3-224-s390)`（`include/crypto/hash.h:198`）。

#### `struct shash_alg` — 同步哈希算法定义

```c
// include/crypto/hash.h:249
struct shash_alg {
    int (*init)(struct shash_desc *desc);
    int (*update)(struct shash_desc *desc, const u8 *data, unsigned int len);
    int (*final)(struct shash_desc *desc, u8 *out);
    int (*finup)(struct shash_desc *desc, const u8 *data,
                 unsigned int len, u8 *out);
    int (*digest)(struct shash_desc *desc, const u8 *data,
                  unsigned int len, u8 *out);
    int (*export)(struct shash_desc *desc, void *out);
    int (*import)(struct shash_desc *desc, const void *in);
    int (*setkey)(struct crypto_shash *tfm, const u8 *key,
                  unsigned int keylen);
    int (*init_tfm)(struct crypto_shash *tfm);
    void (*exit_tfm)(struct crypto_shash *tfm);
    int (*clone_tfm)(struct crypto_shash *dst, struct crypto_shash *src);

    unsigned int descsize;   // shash_desc.__ctx 的大小

    union {
        struct HASH_ALG_COMMON;   // digestsize, statesize, base
        struct hash_alg_common halg;
    };
};
```

`crypto_shash_update()` 内部实现为 `finup` 的前缀调用（`include/crypto/hash.h:1003`）：

```c
static inline int crypto_shash_update(struct shash_desc *desc,
                                      const u8 *data, unsigned int len)
{
    return crypto_shash_finup(desc, data, len, NULL);  // out=NULL 表示不最终化
}
```

### 5.3 AHASH 核心结构

```c
// include/crypto/hash.h:58
struct ahash_request {
    struct crypto_async_request base;

    unsigned int nbytes;
    union {
        struct scatterlist *src;  // 基于 SG 的输入
        const u8 *svirt;          // 基于虚拟地址的输入
    };
    u8 *result;    // 摘要输出缓冲区

    struct scatterlist sg_head[2];
    crypto_completion_t saved_complete;
    void *saved_data;

    void *__ctx[] CRYPTO_MINALIGN_ATTR;
};
```

`CRYPTO_AHASH_REQ_VIRT` 标志（`include/crypto/hash.h:17`）决定使用 `src` 还是 `svirt`，避免为虚拟地址输入分配 scatterlist。

### 5.4 主要哈希算法

#### SHA 家族

| 算法 | 摘要大小 | 状态大小 | 块大小 | 位置 |
|------|---------|---------|--------|------|
| SHA-1 | 20 字节 | 20 字节 | 64 字节 | `crypto/sha1_generic.c` |
| SHA-224 | 28 字节 | 32 字节 | 64 字节 | `crypto/sha256_generic.c` |
| SHA-256 | 32 字节 | 32 字节 | 64 字节 | `crypto/sha256_generic.c` |
| SHA-384 | 48 字节 | 64 字节 | 128 字节 | `crypto/sha512_generic.c` |
| SHA-512 | 64 字节 | 64 字节 | 128 字节 | `crypto/sha512_generic.c` |
| SHA3-256 | 32 字节 | 200 字节 | 136 字节 | `crypto/sha3_generic.c` |

`HASH_MAX_DIGESTSIZE` = 64 字节（`include/crypto/hash.h:178`），足以存储 SHA-512 的摘要。

SHA-256 的 x86 加速实现在 `arch/x86/crypto/sha256-avx2-asm.S` 中，利用 AVX2 指令集实现 8 路并行。

#### BLAKE2

BLAKE2b/BLAKE2s 是 SHA-3 竞争者，速度快于 MD5/SHA-1：

```
BLAKE2b: 摘要 1-64 字节，块 128 字节，64 位字运算
BLAKE2s: 摘要 1-32 字节，块 64 字节，32 位字运算（嵌入式/32位优化）
```

WireGuard 使用 BLAKE2s-256 作为 PRF（伪随机函数），位于 `lib/crypto/blake2s.c`。

#### SM3（国密哈希）

SM3 是中国国家标准哈希算法（GB/T 32905-2016）：
- 摘要大小：32 字节
- 块大小：64 字节
- 实现：`crypto/sm3_generic.c`
- 结构上类似 SHA-256，但 S-box 和常数不同

### 5.5 HMAC 模板

HMAC 通过模板机制将 MAC（消息认证码）功能叠加到任意哈希算法上：

```
HMAC(K, m) = H((K ⊕ opad) || H((K ⊕ ipad) || m))

其中 opad = 0x5c 重复块大小次，ipad = 0x36 重复块大小次
```

内核中 HMAC 注册为 `"hmac(sha256)"` 这样的组合名称：

```c
// crypto/hmac.c
static struct crypto_template hmac_tmpl = {
    .name   = "hmac",
    .create = hmac_create,
    .module = THIS_MODULE,
};
```

`hmac_create()` 通过 `crypto_spawn` 持有对内部哈希算法的引用，构成算法依赖图。

### 5.6 SHASH API 使用示例

```c
// 简便方式（不需要手动管理 shash_desc）
struct crypto_shash *tfm = crypto_alloc_shash("sha256", 0, 0);

// 一次性计算摘要
u8 digest[32];
crypto_shash_tfm_digest(tfm, data, data_len, digest);

// 增量计算（手动管理状态）
SHASH_DESC_ON_STACK(desc, tfm);
desc->tfm = tfm;

crypto_shash_init(desc);
crypto_shash_update(desc, data1, len1);
crypto_shash_update(desc, data2, len2);
crypto_shash_final(desc, digest);

shash_desc_zero(desc);  // 清零栈上状态（安全）
crypto_free_shash(tfm);
```

---

## 6. 公钥加密（AKCIPHER / KPP）

### 6.1 `crypto_akcipher` RSA 接口

非对称加密 API 定义于 `include/crypto/akcipher.h`：

#### `struct crypto_akcipher` — 句柄

```c
// include/crypto/akcipher.h:46
struct crypto_akcipher {
    unsigned int reqsize;
    struct crypto_tfm base;
};
```

#### `struct akcipher_request` — 操作请求

```c
// include/crypto/akcipher.h:30
struct akcipher_request {
    struct crypto_async_request base;
    struct scatterlist *src;    // 输入（明文或密文）
    struct scatterlist *dst;    // 输出
    unsigned int src_len;
    unsigned int dst_len;       // 输出后更新为实际长度
    void *__ctx[] CRYPTO_MINALIGN_ATTR;
};
```

#### `struct akcipher_alg` — 算法操作集

```c
// include/crypto/akcipher.h:84
struct akcipher_alg {
    int (*encrypt)(struct akcipher_request *req);
    int (*decrypt)(struct akcipher_request *req);
    int (*set_pub_key)(struct crypto_akcipher *tfm, const void *key,
                       unsigned int keylen);
    int (*set_priv_key)(struct crypto_akcipher *tfm, const void *key,
                        unsigned int keylen);
    unsigned int (*max_size)(struct crypto_akcipher *tfm);
    int (*init)(struct crypto_akcipher *tfm);
    void (*exit)(struct crypto_akcipher *tfm);

    struct crypto_alg base;
};
```

RSA 的密钥以 DER/BER 格式的 ASN.1 编码传入：

```
RSA 公钥（set_pub_key 参数格式）:
SEQUENCE {
  INTEGER n  -- 模数（模长决定安全强度）
  INTEGER e  -- 公钥指数（通常 65537）
}

RSA 私钥（set_priv_key 参数格式）:
SEQUENCE {
  INTEGER 0  -- 版本
  INTEGER n  -- 模数
  INTEGER e  -- 公钥指数
  INTEGER d  -- 私钥指数
  INTEGER p, q, dp, dq, qInv  -- CRT 参数
}
```

RSA 实现位于 `crypto/rsa.c`，RSA-PSS/PKCS#1 签名格式由上层（如 `crypto/rsassa-pkcs1.c`）封装。

### 6.2 密钥协商（KPP — Key-agreement Protocol Primitives）

KPP 接口定义于 `include/crypto/kpp.h`，用于 Diffie-Hellman 和 ECDH 密钥协商：

#### `struct kpp_alg` — KPP 算法操作集

```c
// include/crypto/kpp.h:77
struct kpp_alg {
    int (*set_secret)(struct crypto_kpp *tfm, const void *buffer,
                      unsigned int len);
    int (*generate_public_key)(struct kpp_request *req);
    int (*compute_shared_secret)(struct kpp_request *req);

    unsigned int (*max_size)(struct crypto_kpp *tfm);

    int (*init)(struct crypto_kpp *tfm);
    void (*exit)(struct crypto_kpp *tfm);

    struct crypto_alg base;
};
```

KPP 操作流程（以 ECDH 为例）：

```
参与方 A                                    参与方 B
─────────────────────────────────────────────────────
set_secret(私钥_A)                    set_secret(私钥_B)
generate_public_key() ──────────────► 公钥_A
                      ◄──────────────  generate_public_key()
                                              公钥_B
compute_shared_secret(公钥_B)         compute_shared_secret(公钥_A)
      ↓                                       ↓
   SharedSecret_A       ==           SharedSecret_B
```

`set_secret()` 接受编码后的私钥参数（DH 用 `struct dh`，ECDH 用 `struct ecdh`）：

```c
// include/crypto/dh.h
struct dh {
    const void *key;    // 私钥
    const void *p;      // 素数 p
    const void *g;      // 生成元 g
    unsigned int key_size;
    unsigned int p_size;
    unsigned int g_size;
};
```

内核提供 `ffdhe2048(dh)`、`ffdhe3072(dh)` 等预定义 FIPS-approved DH 组（命名空间 `CRYPTO_ALG_FIPS_INTERNAL`）。

### 6.3 ECDH 与 Curve25519

WireGuard 使用的 Curve25519 不走 KPP 接口，而是直接使用 `lib/crypto/curve25519.c` 中的底层函数：

```c
// lib/crypto/curve25519.c
void curve25519_generic(u8 mypublic[CURVE25519_KEY_SIZE],
                        const u8 secret[CURVE25519_KEY_SIZE],
                        const u8 basepoint[CURVE25519_KEY_SIZE]);
```

x86 平台的 AVX2 加速版本在 `arch/x86/crypto/curve25519-x86_64.c`，利用 5 个 51 位肢元的 Montgomery 乘法实现，比传统 32 位肢元快 2-3 倍。

---

## 7. 随机数生成器（RNG）

### 7.1 内核随机数层次结构

```
外部熵源
 ├─ 硬件（RDRAND/RDSEED, TPM, hwrng 驱动）
 ├─ 中断时序（irq_randomness_add）
 ├─ 磁盘 I/O 时序
 └─ 网络包时序
         │
         ▼
  input_pool（熵池，SHA-1 折叠）
         │
         ├──── /dev/random（阻塞，等待足够熵）
         │
         └──── /dev/urandom（非阻塞）
                     │
                     └── CRNG（ChaCha20 流密码 PRNG）
                               │
                               ▼
                    get_random_bytes()
                    get_random_u32()
                    get_random_u64()
```

现代内核（5.17+ 经 Jason Donenfeld 重构）使用 ChaCha20 CRNG，删除了 `/dev/random` 阻塞行为（两者行为等同）。

### 7.2 `crypto_rng` 接口

Crypto API 的 RNG 接口定义于 `include/crypto/rng.h`：

```c
// include/crypto/rng.h:43
struct rng_alg {
    int (*generate)(struct crypto_rng *tfm,
                    const u8 *src, unsigned int slen,
                    u8 *dst, unsigned int dlen);
    int (*seed)(struct crypto_rng *tfm, const u8 *seed, unsigned int slen);
    void (*set_ent)(struct crypto_rng *tfm, const u8 *data,
                    unsigned int len);

    unsigned int seedsize;   // 0 表示内部自动播种

    struct crypto_alg base;
};
```

全局默认 RNG（`include/crypto/rng.h:60`）：

```c
extern struct crypto_rng *crypto_default_rng;

int crypto_get_default_rng(void);   // 增加引用计数
void crypto_put_default_rng(void);  // 减少引用计数
```

### 7.3 DRBG（确定性随机比特生成器）

DRBG 是 NIST SP 800-90A 定义的确定性 RNG，内核实现于 `crypto/drbg.c`：

```
DRBG 变体（algo_name）：
 ├─ "drbg_nopr_hmac_sha256"   HMAC_DRBG（SHA-256，无预测抵抗）
 ├─ "drbg_pr_hmac_sha256"     HMAC_DRBG（SHA-256，有预测抵抗）
 ├─ "drbg_nopr_ctr_aes256"    CTR_DRBG（AES-256）
 └─ "drbg_nopr_hash_sha512"   Hash_DRBG（SHA-512）
```

DRBG 内部状态机：

```
instantiate(entropy, nonce, personalization)
       │
       ▼
  内部状态 V, C（或 K, V）
       │
       ├──── generate(additional_input) ──► 输出伪随机字节
       │
       └──── reseed(entropy, additional_input)  ← 定期重新播种
```

FIPS 模式下强制使用 DRBG，且要求预测抵抗（`drbg_pr_*`），每次 generate 前重新从熵源获取熵。

### 7.4 Jitter RNG

`crypto/jitterentropy.c` 实现了基于 CPU 执行时间抖动的熵源，无需硬件 TRNG：

```
                    ┌──────────────────────────────┐
                    │  内存访问 + 循环运算           │
                    │  测量纳秒级执行时间           │
                    │  (rdtsc/clock_gettime)        │
                    └─────────────┬────────────────┘
                                  │ 时间抖动（受 CPU 流水线、
                                  │ 缓存状态、温度等影响）
                                  ▼
                           SHA-256 折叠
                                  │
                              熵输出
```

jitter RNG 不依赖任何外部熵源，但熵率较低，通常作为辅助熵源或系统启动初期的种子源。

### 7.5 hwrng 子系统

硬件 RNG 驱动通过 `drivers/char/hw_random/` 接口注册：

```c
struct hwrng {
    const char *name;
    int (*init)(struct hwrng *rng);
    void (*cleanup)(struct hwrng *rng);
    int (*data_present)(struct hwrng *rng, int wait);
    int (*data_read)(struct hwrng *rng, u32 *data);
    int (*read)(struct hwrng *rng, void *data, size_t max, bool wait);
    unsigned long priv;
    unsigned short quality;   // 熵质量（0-1024 bit/bit）
};
```

注册后 `hwrng` 守护线程自动将硬件熵输送到内核熵池。典型实现：
- `intel-rng`：Intel FWRNG
- `virtio-rng`：QEMU/KVM 虚拟化 RNG
- `tpm-rng`：TPM 芯片 RNG

---

## 8. 压缩算法

### 8.1 `crypto_comp` 接口

内核压缩算法通过 `CRYPTO_ALG_TYPE_ACOMPRESS`（异步）和 `CRYPTO_ALG_TYPE_SCOMPRESS`（同步）区分：

同步压缩操作集（`include/crypto/compress.h`）：

```c
struct scomp_alg {
    void *(*alloc_ctx)(struct crypto_scomp *tfm);
    void (*free_ctx)(struct crypto_scomp *tfm, void *ctx);
    int (*compress)(struct crypto_scomp *tfm, const u8 *src,
                    unsigned int slen, u8 *dst, unsigned int *dlen,
                    void *ctx);
    int (*decompress)(struct crypto_scomp *tfm, const u8 *src,
                      unsigned int slen, u8 *dst, unsigned int *dlen,
                      void *ctx);
    struct crypto_alg base;
};
```

### 8.2 内核中的压缩算法使用

#### Deflate（zlib）

位于 `crypto/deflate.c`，封装 `lib/zlib_deflate`：
- 使用场景：IPComp（网络层压缩，`net/ipv4/ipcomp.c`）
- cramfs 压缩根文件系统
- `CRYPTO_ALG_TYPE_SCOMPRESS`

#### LZ4

位于 `crypto/lz4.c`，封装 `lib/lz4/`：
- 极高解压速度（内存带宽限制而非 CPU 限制）
- Btrfs 透明压缩（`BTRFS_COMPRESS_LZ4`）
- F2FS 文件系统压缩
- zram 内存压缩驱动

#### Zstandard（zstd）

位于 `crypto/zstd.c`，封装 `lib/zstd/`：
- 压缩率接近 zlib，速度远快于 zlib
- Btrfs 压缩（`BTRFS_COMPRESS_ZSTD`，内核 4.14+）
- SquashFS 压缩（内核 5.17+）
- 内核模块压缩（`CONFIG_MODULE_COMPRESS_ZSTD`）

#### LZO

位于 `crypto/lzo.c`：
- 历史悠久的轻量级压缩算法
- zram 早期默认算法
- 嵌入式系统 kernel/initramfs 压缩

### 8.3 压缩与加密的结合

dm-crypt 与 dm-compress 可以叠层使用，但更常见的是 Btrfs 在文件系统层先压缩再使用 fscrypt 加密：

```
用户数据
   │
   ▼
[Btrfs 压缩层] ─── LZ4/Zstd 压缩
   │
   ▼
[fscrypt 加密层] ── AES-256-XTS
   │
   ▼
物理存储
```

---

## 9. 实际应用层

### 9.1 dm-crypt：块设备加密

dm-crypt 是 Linux 全磁盘加密的基础，实现于 `drivers/md/dm-crypt.c`。

#### 核心数据结构

`struct crypt_config`（`drivers/md/dm-crypt.c:158`）是每个加密设备的配置：

```c
struct crypt_config {
    struct dm_dev *dev;           // 底层块设备
    sector_t start;               // 起始扇区

    struct percpu_counter n_allocated_pages;

    struct workqueue_struct *io_queue;    // I/O 提交工作队列
    struct workqueue_struct *crypt_queue; // 加解密工作队列

    spinlock_t write_thread_lock;
    struct task_struct *write_thread;    // 写线程（有序写入）
    struct rb_root write_tree;           // 按扇区排序的写 I/O 树

    const struct crypt_iv_operations *iv_gen_ops;  // IV 生成策略
    union {
        struct iv_benbi_private benbi;
        struct iv_lmk_private lmk;
        struct iv_tcw_private tcw;
        struct iv_elephant_private elephant;
    } iv_gen_private;

    union {
        struct crypto_skcipher **tfms;     // per-CPU skcipher 句柄数组
        struct crypto_aead **tfms_aead;    // per-CPU AEAD 句柄数组
    } cipher_tfm;
    unsigned int tfms_count;     // CPU 数量
    ...
};
```

`struct dm_crypt_io`（`drivers/md/dm-crypt.c:79`）是每个 bio 请求的 I/O 状态：

```c
struct dm_crypt_io {
    struct crypt_config *cc;
    struct bio *base_bio;               // 原始 bio 请求
    u8 *integrity_metadata;

    struct work_struct work;            // 工作队列任务

    struct convert_context ctx;        // 加解密上下文

    atomic_t io_pending;               // 待完成操作计数
    blk_status_t error;
    sector_t sector;

    struct bvec_iter saved_bi_iter;
    struct rb_node rb_node;            // 写树节点
} CRYPTO_MINALIGN_ATTR;
```

#### per-CPU 并行加密架构

```
   bio 到来
      │
      ▼
crypt_map()
      │
      ├─ READ：提交到 io_queue → 读完数据后入 crypt_queue 解密
      │
      └─ WRITE：入 crypt_queue 加密 → 加密完成后写入底层设备
                    │
                    ▼
           kcryptd_crypt()
                    │
                    ├─ 获取 per-CPU tfm: any_tfm(cc)
                    │   cc->cipher_tfm.tfms[cpu_id]
                    │
                    ├─ 为每个 sector 分配 skcipher_request
                    │
                    ├─ crypt_convert() 循环处理各 segment
                    │
                    └─ 异步完成 → kcryptd_async_done()
                                   │
                                   └─ crypt_dec_pending() → bio_endio()
```

per-CPU tfm 设计的原因：`crypto_skcipher` 内部状态是非线程安全的，为每个 CPU 分配独立 tfm，避免锁竞争。

IV 生成策略（`iv_gen_ops`）：
- `plain`：扇区号低 32 位直接作为 IV（最简单，安全性低）
- `plain64`：扇区号 64 位作为 IV
- `essiv`：`E(salt, sector_num)` 防止 watermarking 攻击（`salt = SHA256(data_key)`）
- `tcw`：TrueCrypt 兼容模式
- `elephant`：Adiantum 模式（ARM 无 AES-NI 时使用，`CONFIG_DM_CRYPT_ADIANTUM`）

### 9.2 TLS：kTLS 内核 TLS 卸载

kTLS（Kernel TLS）将 TLS 记录层的加解密下沉到内核，实现于 `net/tls/`。

#### `tls_context` 核心结构

```c
// include/net/tls.h:223
struct tls_context {
    struct tls_prot_info prot_info;  // 协议参数（版本、密码套件、标签大小等）

    u8 tx_conf:3;    // 发送方配置：TLS_BASE/TLS_SW/TLS_HW
    u8 rx_conf:3;    // 接收方配置：TLS_BASE/TLS_SW/TLS_HW

    int (*push_pending_record)(struct sock *sk, int flags);
    void (*sk_write_space)(struct sock *sk);

    void *priv_ctx_tx;   // 发送侧私有上下文（指向 tls_sw_context_tx）
    void *priv_ctx_rx;   // 接收侧私有上下文（指向 tls_sw_context_rx）

    struct net_device __rcu *netdev;  // 硬件卸载时的网卡设备

    struct cipher_context tx;   // IV + 序号（发送方）
    struct cipher_context rx;   // IV + 序号（接收方）

    union tls_crypto_context crypto_send;  // 发送密钥材料
    union tls_crypto_context crypto_recv;  // 接收密钥材料

    struct list_head list;
    refcount_t refcount;
    struct rcu_head rcu;
};
```

`tls_sw_context_tx`（`include/net/tls.h:97`）软件发送侧：

```c
struct tls_sw_context_tx {
    struct crypto_aead *aead_send;   // AEAD 加密句柄（AES-GCM 或 ChaCha20-Poly1305）
    struct crypto_wait async_wait;
    struct tx_work tx_work;          // 延迟发送工作
    struct tls_rec *open_rec;
    struct list_head tx_list;
    atomic_t encrypt_pending;
    u8 async_capable:1;
    unsigned long tx_bitmask;
};
```

#### TLS 记录加密流程

```
用户态 write() 系统调用
       │
       ▼
tls_push_record()
       │
       ├─ 构造 TLS 记录头（5字节）
       │  type(1) + version(2) + length(2)
       │
       ├─ 设置 AAD（13字节）
       │  seq_num(8) + type(1) + version(2) + length(2)
       │
       ├─ aead_request_set_ad(req, TLS_AAD_SPACE_SIZE)
       │
       ├─ aead_request_set_crypt(req, ..., iv)
       │  IV = salt(4) || explicit_nonce(8)  [TLS 1.2]
       │  IV = nonce(12) XOR seq_num         [TLS 1.3]
       │
       └─ crypto_aead_encrypt() → sendmsg()
```

#### kTLS 硬件卸载（TLS_HW）

当 `rx_conf/tx_conf = TLS_HW` 时，加解密由网卡硬件完成：

```c
// include/net/tls.h:275
struct tlsdev_ops {
    int (*tls_dev_add)(struct net_device *netdev, struct sock *sk,
                       enum tls_offload_ctx_dir direction,
                       struct tls_crypto_info *crypto_info,
                       u32 start_offload_tcp_sn);
    void (*tls_dev_del)(struct net_device *netdev,
                        struct tls_context *ctx,
                        enum tls_offload_ctx_dir direction);
    int (*tls_dev_resync)(struct net_device *netdev, struct sock *sk,
                          u32 seq, u8 *rcd_sn,
                          enum tls_offload_ctx_dir direction);
};
```

支持 kTLS 卸载的网卡（如 Mellanox ConnectX-6）在 `tls_dev_add()` 中将密钥材料下发到硬件，此后数据包在 DMA 路径上直接加解密，CPU 只处理控制面。

当发生 TCP 重传等同步问题时，`tls_dev_resync()` 触发重新同步序号。

`union tls_crypto_context`（`include/net/tls.h:199`）统一多种密码套件的密钥存储：

```c
union tls_crypto_context {
    struct tls_crypto_info info;
    union {
        struct tls12_crypto_info_aes_gcm_128 aes_gcm_128;
        struct tls12_crypto_info_aes_gcm_256 aes_gcm_256;
        struct tls12_crypto_info_chacha20_poly1305 chacha20_poly1305;
        struct tls12_crypto_info_sm4_gcm sm4_gcm;
        struct tls12_crypto_info_sm4_ccm sm4_ccm;
    };
};
```

### 9.3 WireGuard：现代 VPN 的加密实现

WireGuard 实现于 `drivers/net/wireguard/`，以其简洁（~4000 行代码）和现代密码学设计著称。

#### Noise 协议框架

WireGuard 使用 Noise_IKpsk2 握手协议，核心状态定义于 `drivers/net/wireguard/noise.h`：

```c
// drivers/net/wireguard/noise.h:65
struct noise_handshake {
    struct index_hashtable_entry entry;

    enum noise_handshake_state state;
    u64 last_initiation_consumption;

    struct noise_static_identity *static_identity;

    u8 ephemeral_private[NOISE_PUBLIC_KEY_LEN];  // 临时私钥（每次握手随机生成）
    u8 remote_static[NOISE_PUBLIC_KEY_LEN];      // 对端静态公钥
    u8 remote_ephemeral[NOISE_PUBLIC_KEY_LEN];   // 对端临时公钥
    u8 precomputed_static_static[NOISE_PUBLIC_KEY_LEN]; // 预计算的静态-静态 DH 结果

    u8 preshared_key[NOISE_SYMMETRIC_KEY_LEN];   // 可选预共享密钥

    u8 hash[NOISE_HASH_LEN];         // 握手哈希（BLAKE2s）
    u8 chaining_key[NOISE_HASH_LEN]; // 链式密钥（BLAKE2s）

    u8 latest_timestamp[NOISE_TIMESTAMP_LEN];
    __le32 remote_index;

    struct rw_semaphore lock;
};
```

#### WireGuard 密钥协商流程

```
发起方（Initiator）                    响应方（Responder）
─────────────────────────────────────────────────────────────
生成临时密钥对 (e_priv, E_pub)
计算 ss_ei = DH(e_priv, R_pub)    ← 临时-静态 DH
计算 ss_es = DH(s_priv, R_pub)    ← 静态-静态 DH（预计算）
hash = BLAKE2s(hash || E_pub || ss_ei || ss_es)
chaining_key 更新

发送 Handshake_Initiation:
 [sender_index, E_pub, encrypted_static_pub,
  encrypted_timestamp, MAC1, MAC2]
                               ─────────────────────────────►
                                生成临时密钥对 (f_priv, F_pub)
                                计算 ss_fe = DH(f_priv, E_pub)
                                计算 ss_fs = DH(f_priv, S_pub)
                                hash, chaining_key 更新
                               ◄─────────────────────────────
                发送 Handshake_Response:
                [sender_index, receiver_index, F_pub,
                 encrypted_empty, MAC1, MAC2]

从 chaining_key 派生会话密钥:
  sending_key = HKDF(chaining_key)[0]
  receiving_key = HKDF(chaining_key)[1]
                                等效密钥派生（Initiator/Responder 方向互换）
```

密钥对生命周期：
- 单个 keypair 最多使用 `REKEY_AFTER_MESSAGES`（2^60 个包）或 `REKEY_AFTER_TIME`（180 秒）
- 到期后自动重新握手，保证前向保密

#### 数据包加密

会话建立后，数据包使用 ChaCha20-Poly1305 加密（`drivers/net/wireguard/send.c`）：

```c
// WireGuard 数据包格式
struct message_data {
    struct message_header header;  // type = MESSAGE_DATA
    __le32 key_idx;                // 接收方使用哪个 keypair
    __le64 counter;                // 防重放计数器（单调递增）
    u8 encrypted_data[];           // ChaCha20-Poly1305 密文 + 16字节 tag
};
```

AAD 为空（`assoclen = 0`）——完整性由 Poly1305 tag 保证，但 WireGuard 在握手阶段已绑定了身份。

`noise_keypair`（`drivers/net/wireguard/noise.h:30`）存储单方向密钥：

```c
struct noise_keypair {
    struct index_hashtable_entry entry;
    struct noise_symmetric_key sending;    // 发送密钥 + 生日/有效标志
    atomic64_t sending_counter;            // 原子计数器（防重放）
    struct noise_symmetric_key receiving;  // 接收密钥
    struct noise_replay_counter receiving_counter;  // 接收防重放窗口
    __le32 remote_index;
    bool i_am_the_initiator;
    struct kref refcount;
    struct rcu_head rcu;
    u64 internal_id;
};
```

防重放窗口（`noise_replay_counter`）使用 bitmap 实现滑动窗口：

```c
struct noise_replay_counter {
    u64 counter;
    spinlock_t lock;
    unsigned long backtrack[COUNTER_BITS_TOTAL / BITS_PER_LONG];
};
```

### 9.4 fscrypt：文件系统透明加密

fscrypt 为 ext4、F2FS、UBIFS 提供透明的文件系统级加密，实现于 `fs/crypto/`。

#### 设计特点

```
用户空间                    内核空间
────────────────────────────────────────────────────
open("/data/secret.txt")
       │
       ▼
  dentry lookup
       │
       ▼
fscrypt_get_encryption_info()
       │
       ├─ 查找 fscrypt_master_key（按 key_spec 查找）
       │  密钥由用户态通过 FS_IOC_ADD_ENCRYPTION_KEY 添加
       │
       ├─ 从 master_key 派生 per-inode 密钥
       │  HKDF-SHA512(master_key, context, inode_id)
       │
       └─ 初始化 fscrypt_info（挂载到 inode->i_crypt_info）
              包含 crypto_skcipher *ctfm（AES-256-XTS）
              或  crypto_cipher  *ci   （AES-256-CBC-CTS）
```

数据加密：
- 文件内容：AES-256-XTS（或 AES-128-XTS），每个文件块独立加密，IV = 文件逻辑块号
- 文件名：AES-256-CTS-CBC，IV = 目录的文件 nonce

```
fscrypt 密钥层次:
   Master Key（用户提供，512位）
         │
         ├── HKDF 派生（with file nonce）
         │        ├── 内容加密密钥（per-inode）
         │        └── 文件名加密密钥（per-directory）
         │
         └── Identifier（用于 key_spec，方便定位密钥）
```

密钥结构体（`include/uapi/linux/fscrypt.h:58`）：

```c
struct fscrypt_key {
    __u32 mode;          // 加密模式
    __u8 raw[FSCRYPT_MAX_KEY_SIZE];  // 原始密钥材料
    __u32 size;
};
```

性能优化：
- Inline 加密（`CONFIG_FS_ENCRYPTION_INLINE_CRYPT`）：将加密推到块层，利用 blk-crypto 在 DMA 时加密，CPU 零参与
- 密钥缓存：`fscrypt_info` 和 `fscrypt_master_key` 均带引用计数，避免重复派生
- SIMD 批量处理：XTS 实现利用 AES-NI + AVX，每次处理 8 个块

---

## 10. 加密测试框架

### 10.1 tcrypt 模块

`crypto/tcrypt.c` 是内核内置的加密性能测试和功能测试模块：

```bash
# 测试 AES-CBC 性能
modprobe tcrypt mode=10

# 测试所有算法功能正确性
modprobe tcrypt mode=1

# 测试特定算法（如 sha256）
modprobe tcrypt mode=400
```

tcrypt 模式对照表（部分）：

| mode | 测试内容 |
|------|---------|
| 1 | 速度测试：所有对称密码 |
| 2 | 速度测试：所有哈希 |
| 10 | 速度测试：AES |
| 15 | 速度测试：AES-GCM |
| 16 | 速度测试：ChaCha20-Poly1305 |
| 200 | 功能测试：RSA |
| 400 | 速度测试：SHA-256 |
| 500 | 速度测试：BLAKE2b |

测试输出格式：

```
testing speed of cbc(aes) (cbc-aes-aesni) encryption
test  0 (  128 bit key,  16 byte blocks): 1 operation in 210ns (7619047 bytes/s)
test  1 (  128 bit key,  64 byte blocks): 1 operation in 235ns (272340425 bytes/s)
test  2 (  128 bit key, 256 byte blocks): 1 operation in 280ns (914285714 bytes/s)
```

### 10.2 `alg_test()` 已知答案测试（KAT）

内核在算法注册时（或启动时）自动运行 KAT，实现于 `crypto/testmgr.c`：

```
crypto_register_alg()
       │
       └─ crypto_schedule_test(larval)
                  │
                  ▼
         crypto_alg_tested(larval)
                  │
                  ├─ alg_test(alg_name, driver_name, type, mask)
                  │
                  ├─ 查找 alg_test_descs[] 中的测试向量
                  │
                  ├─ 对每个测试向量执行加解密/哈希
                  │
                  └─ 比较结果与预期值
                        │
                        ├─ 成功：设置 CRYPTO_ALG_TESTED，唤醒等待者
                        └─ 失败：FIPS 模式下 panic，普通模式下 warn
```

`alg_test_descs[]` 数组（`crypto/testmgr.c`）包含数千条 NIST/RFC 标准测试向量：

```c
static const struct alg_test_desc alg_test_descs[] = {
    {
        .alg = "cbc(aes)",
        .test = alg_test_skcipher,
        .suite = {
            .cipher = {
                .enc.vecs = aes_cbc_enc_tv_template,
                .enc.count = AES_CBC_ENC_TEST_VECTORS,
                .dec.vecs = aes_cbc_dec_tv_template,
                .dec.count = AES_CBC_DEC_TEST_VECTORS,
            }
        }
    },
    {
        .alg = "gcm(aes)",
        .test = alg_test_aead,
        ...
    },
    ...
};
```

### 10.3 FIPS 140 合规模式

FIPS 140-3 是美国联邦政府对密码模块的安全标准，内核通过 `fips=1` 引导参数启用：

```c
// crypto/fips.c:18
int fips_enabled;
EXPORT_SYMBOL_GPL(fips_enabled);
```

FIPS 模式下的限制：

```
启用 fips=1 后的行为变化
─────────────────────────────────────────────────
1. 启动时强制执行所有 KAT（已知答案测试）
   失败则立即 panic（不允许继续运行）

2. 禁止使用非 FIPS 认可算法
   MD5、RC4、DES（非 3DES）等被禁止

3. 强制使用 DRBG 作为 RNG
   使用 NIST SP 800-90A 认可的 DRBG 算法

4. 密钥长度限制
   RSA < 2048 位被拒绝
   EC < 224 位被拒绝

5. 完整性自检（Module Integrity Check）
   HMAC-SHA256 验证内核模块 .text 和 .rodata 段
```

FIPS 内部算法标志（`include/linux/crypto.h:134`）：

```c
#define CRYPTO_ALG_FIPS_INTERNAL 0x00020000
```

该标志标记那些本身不是 FIPS 认证但作为 FIPS 认证算法内部组件使用的算法（如 raw `dh` 不是 FIPS 认证的，但 `ffdhe2048(dh)` 是）。

### 10.4 `/proc/crypto` 接口

通过 `/proc/crypto` 可以查看当前系统所有已注册的加密算法：

```
name         : cbc(aes)
driver       : cbc-aes-aesni
module       : kernel
priority     : 400
refcnt       : 7
selftest     : passed
internal     : no
fips_allowed : yes
type         : skcipher
async        : no
blocksize    : 16
min keysize  : 16
max keysize  : 32
ivsize       : 16
chunksize    : 16
walksize     : 16

name         : sha256
driver       : sha256-avx2
module       : kernel
priority     : 170
refcnt       : 5
selftest     : passed
type         : shash
blocksize    : 64
digestsize   : 32
```

`priority` 决定算法竞争结果：AES-NI 实现（priority=400）优先于软件实现（priority=100）。

### 10.5 AF_ALG：暴露给用户态的 socket 接口

`AF_ALG`（`crypto/af_alg.c`）允许用户态程序通过 socket API 使用内核加密：

```c
// 用户态示例（伪代码）
int sock = socket(AF_ALG, SOCK_SEQPACKET, 0);

struct sockaddr_alg sa = {
    .salg_family = AF_ALG,
    .salg_type   = "skcipher",
    .salg_name   = "cbc(aes)",
};
bind(sock, (struct sockaddr *)&sa, sizeof(sa));

// 设置密钥
setsockopt(sock, SOL_ALG, ALG_SET_KEY, key, 16);

// 建立数据连接
int fd = accept(sock, NULL, 0);

// 发送 IV 和数据（控制消息携带 IV）
sendmsg(fd, &msg, 0);

// 接收加密结果
read(fd, out, len);
```

AF_ALG 通过 `sendmsg`/`recvmsg` 的 ancillary data（`CMSG`）传递 IV、操作类型（加密/解密）等控制信息，数据本身通过 scatter/gather splice 零拷贝传递到内核 Crypto API。

---

## 总结

Linux Crypto API 是内核中设计最精良的子系统之一，其分层架构支持了从嵌入式 IoT 设备到高性能数据中心的广泛场景：

```
用户态应用
    │ AF_ALG socket
    ▼
内核使用者（dm-crypt / kTLS / WireGuard / fscrypt / IPsec）
    │ crypto_alloc_skcipher / crypto_alloc_aead / ...
    ▼
Crypto API 抽象层
  ├─ 算法查找与模板实例化（algapi.c）
  ├─ 异步操作调度（crypto_engine）
  └─ FIPS / KAT 测试框架（testmgr.c / fips.c）
    │
    ├─ 软件实现（crypto/*.c）
    │   SHA-256 / AES / RSA / ECDH / ...
    │
    ├─ x86 SIMD 加速（arch/x86/crypto/）
    │   AES-NI / AVX2 / VAES / VPCLMULQDQ
    │
    ├─ ARM 硬件加速（arch/arm64/crypto/）
    │   ARMv8 Cryptography Extension
    │
    └─ 专用硬件引擎（drivers/crypto/）
        Qualcomm QCE / NXP CAAM / Intel QAT / ...
```

关键源文件速查：

| 文件 | 内容 |
|------|------|
| `include/linux/crypto.h` | 核心结构体（`crypto_alg`、类型标志、`crypto_wait`） |
| `include/crypto/skcipher.h` | SKCIPHER API |
| `include/crypto/aead.h` | AEAD API |
| `include/crypto/hash.h` | SHASH/AHASH API |
| `include/crypto/akcipher.h` | 非对称加密 API |
| `include/crypto/kpp.h` | 密钥协商 API |
| `include/crypto/rng.h` | RNG API |
| `crypto/algapi.c` | 算法注册/注销核心 |
| `crypto/testmgr.c` | KAT 测试框架 |
| `arch/x86/crypto/aesni-intel_glue.c` | AES-NI 加速实现 |
| `drivers/md/dm-crypt.c` | 磁盘加密 |
| `net/tls/` | kTLS 内核 TLS |
| `drivers/net/wireguard/noise.c` | WireGuard Noise 握手 |
| `fs/crypto/` | fscrypt 文件系统加密 |

---

*由 Claude Code 分析生成*

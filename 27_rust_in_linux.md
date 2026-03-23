# Rust in Linux：内核 Rust 支持深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`rust/` | `samples/rust/` | `Documentation/rust/`

---

## 目录

1. [背景：为什么内核引入 Rust](#1-背景为什么内核引入-rust)
2. [引入时间线](#2-引入时间线)
3. [构建系统集成：Kbuild 与 bindgen](#3-构建系统集成kbuild-与-bindgen)
4. [内核 Rust 抽象层 `rust/kernel/`](#4-内核-rust-抽象层-rustkernel)
5. [安全抽象设计](#5-安全抽象设计)
6. [同步原语抽象](#6-同步原语抽象)
7. [错误处理](#7-错误处理)
8. [示例驱动分析](#8-示例驱动分析)
9. [现有 Rust 驱动：Nova / Tyr GPU 驱动](#9-现有-rust-驱动nova--tyr-gpu-驱动)
10. [限制与挑战](#10-限制与挑战)
11. [未来路线图](#11-未来路线图)
12. [`rust/` 目录主要文件一览](#12-rust-目录主要文件一览)
13. [Rust 内核模块架构深度解析](#13-rust-内核模块架构深度解析)
14. [kernel crate 核心抽象详解](#14-kernel-crate-核心抽象详解)
15. [安全抽象（Safe Abstractions）实现原理](#15-安全抽象safe-abstractions实现原理)
16. [Rust 内存管理抽象](#16-rust-内存管理抽象)
17. [锁和同步原语深度分析](#17-锁和同步原语深度分析)
18. [设备驱动 Rust 框架](#18-设备驱动-rust-框架)
19. [Misc Device 驱动框架详解](#19-misc-device-驱动框架详解)
20. [与 C 代码互操作：bindgen 与 FFI](#20-与-c-代码互操作bindgen-与-ffi)
21. [`module!` 宏与模块生命周期](#21-module-宏与模块生命周期)
22. [pin-init 框架：内核原地初始化](#22-pin-init-框架内核原地初始化)
23. [用户空间交互：uaccess 抽象](#23-用户空间交互uaccess-抽象)
24. [工作队列（Workqueue）Rust 抽象](#24-工作队列workqueue-rust-抽象)
25. [条件变量（CondVar）与等待队列](#25-条件变量condvar与等待队列)
26. [ForeignOwnable trait：跨语言所有权转移](#26-foreignownable-traitvtable跨语言所有权转移)
27. [ScopeGuard：通用 RAII 清理工具](#27-scopeguard通用-raii-清理工具)
28. [完整示例驱动分析：rust_misc_device](#28-完整示例驱动分析rust_misc_device)
29. [内核 Rust 测试框架（KUnit）](#29-内核-rust-测试框架kunit)
30. [综合架构图与总结](#30-综合架构图与总结)

---

## 1. 背景：为什么内核引入 Rust

### 1.1 C 语言的历史痛点

Linux 内核自 1991 年以来完全用 C 语言编写。C 是一门极度灵活但缺乏安全保障的语言——编译器对内存访问几乎没有静态检查，程序员需要手动管理所有资源的生命周期。这导致了以下长期存在的问题：

- **Use-After-Free (UAF)**：释放内存后继续通过旧指针访问，是内核安全漏洞中最常见的类型之一。
- **空指针解引用**：在未经检查的情况下对 NULL 指针解引用，导致内核崩溃（oops/panic）。
- **数据竞争（Data Race）**：在多处理器系统上，两个线程/CPU 并发读写同一内存区域而没有正确加锁，产生未定义行为。
- **缓冲区溢出**：数组越界写入，覆盖相邻内存，是历史上大量提权漏洞的根源。
- **双重释放（Double Free）**：对同一内存地址调用两次 `kfree()`，导致堆元数据损坏。

据 Google Project Zero 等安全团队的统计，约 **70% 的内核安全漏洞** 来源于内存安全问题。即便是经验丰富的内核开发者，在 C 代码中也无法完全规避这类错误，因为 C 编译器本身就不提供这类保证。

### 1.2 Rust 的内存安全保证

Rust 通过编译期的**所有权（Ownership）**、**借用（Borrowing）**和**生命周期（Lifetime）**系统，在**零运行时开销**的前提下消除了上述整类问题：

- 每个值有且只有一个所有者，所有者离开作用域时资源自动释放（`Drop` trait），无需 GC。
- 编译器在编译时检查所有引用是否合法，不允许悬空引用（dangling reference）。
- 在任意时刻，对同一数据只允许存在一个可变引用 **或** 任意数量的不可变引用，两者不能共存，从根本上消除数据竞争。
- `unsafe` 关键字将不安全操作明确标注并隔离，使安全审计范围大幅缩小。

### 1.3 Linus 的态度转变

Linus Torvalds 历史上以"偏爱 C、不喜欢 C++"著称。但在 2020—2021 年间，面对来自 Google、Microsoft 等工业界对内核内存安全的持续关注，以及 Rust for Linux 项目（由 Miguel Ojeda 主导）的具体技术方案，Linus 的态度逐渐从审慎转向支持。

在 2022 年 Linux Plumbers Conference 上，Linus 公开表示 Rust 是"kernel 的第二语言"，并强调这是一个必要的实验——不是要用 Rust 重写内核，而是让新编写的驱动和子系统可以用 Rust 实现，从而在新代码中消除内存安全漏洞。

---

## 2. 引入时间线

```
2019        2020        2021        2022        2023        2024        2025
  |           |           |           |           |           |           |
  |  Rust for Linux       |           |           |           |           |
  |  项目启动（非官方）    |           |           |           |           |
  |           |           |           |           |           |           |
  |           |  Miguel Ojeda         |           |           |           |
  |           |  开始正式提交 RFC      |           |           |           |
  |           |           |           |           |           |           |
  |           |           |  2021-12  |           |           |           |
  |           |           |  首个 RFC  |           |           |           |
  |           |           |  补丁发送  |           |           |           |
  |           |           |  到 LKML  |           |           |           |
  |           |           |           |           |           |           |
  |           |           |           | 2022-10   |           |           |
  |           |           |           | Linux 6.1 |           |           |
  |           |           |           | Rust 首次 |           |           |
  |           |           |           | 合并主线  |           |           |
  |           |           |           |           |           |           |
  |           |           |           |           | 2023      |           |
  |           |           |           |           | 6.2-6.7   |           |
  |           |           |           |           | 驱动抽象  |           |
  |           |           |           |           | 持续扩展  |           |
  |           |           |           |           |           |           |
  |           |           |           |           |           | 2024      |
  |           |           |           |           |           | Nova GPU  |
  |           |           |           |           |           | 驱动合并  |
  |           |           |           |           |           |           |
  |           |           |           |           |           |           | 2025+
  |           |           |           |           |           |           | Tyr GPU
  |           |           |           |           |           |           | 驱动，
  |           |           |           |           |           |           | 文件系统
  |           |           |           |           |           |           | 抽象扩展
```

**关键里程碑：**

| 版本       | 时间      | 主要变化                                                              |
|-----------|-----------|----------------------------------------------------------------------|
| Linux 6.1 | 2022-12   | Rust 基础设施合并：`rust/kernel/`、`samples/rust/`、bindgen 集成    |
| Linux 6.2 | 2023-02   | 第一个真实驱动 `drivers/gpu/drm/` 开始用 Rust 编写                  |
| Linux 6.4 | 2023-06   | `net/`, `block/` 的 Rust 抽象层初步引入                              |
| Linux 6.8 | 2024-03   | Nova（NVIDIA）DRM 驱动（`drivers/gpu/drm/nova/`）合并               |
| Linux 6.x | 2024+     | `pin-init` 从内核分离为独立 crate；Tyr GPU 驱动加入；fs 抽象扩展   |

---

## 3. 构建系统集成：Kbuild 与 bindgen

### 3.1 整体构建流程

内核通过 Kbuild 系统将 Rust 代码无缝集成到现有的 C 构建流程中。核心逻辑集中在 `rust/Makefile`。

```
+---------------------------+     +----------------------------+
|  C 头文件                 |     |  rust/bindings/            |
|  include/linux/*.h        |---->|  bindings_helper.h         |
|  include/uapi/*.h         |     +----------------------------+
+---------------------------+              |
                                           | bindgen 工具
                                           v
                              +----------------------------+
                              |  bindings_generated.rs     |
                              |  uapi_generated.rs         |
                              |  (自动生成的 FFI 绑定)     |
                              +----------------------------+
                                           |
                    +----------------------+---------------------+
                    |                      |                     |
                    v                      v                     v
           +--------------+    +------------------+    +---------------+
           |  ffi.o       |    |  bindings.o      |    |  uapi.o       |
           |  (C 类型基础) |    |  (内核 C API 绑定)|    |  (UAPI 绑定)  |
           +--------------+    +------------------+    +---------------+
                    |                      |                     |
                    +----------------------+---------------------+
                                           |
                                           v
                              +----------------------------+
                              |  kernel.o                  |
                              |  rust/kernel/ crate        |
                              |  (安全抽象层)              |
                              +----------------------------+
                                           |
                                           v
                              +----------------------------+
                              |  驱动模块 (*.ko)           |
                              |  samples/rust/             |
                              |  drivers/**/              |
                              +----------------------------+
```

### 3.2 Kbuild 编译 Rust 代码

`rust/Makefile` 第 6 行开始定义了 Rust 目标：

```makefile
# rust/Makefile:6
obj-$(CONFIG_RUST) += core.o compiler_builtins.o ffi.o
obj-$(CONFIG_RUST) += bindings.o pin_init.o kernel.o
obj-$(CONFIG_RUST) += exports.o
```

只有当 `CONFIG_RUST=y` 时，这些 Rust 对象才会被编译。每个 `.rs` 文件通过 `cmd_rustc_library` 规则编译：

```makefile
# rust/Makefile:574
quiet_cmd_rustc_library = $(RUSTC_OR_CLIPPY_QUIET) L $@
      cmd_rustc_library = \
    OBJTREE=$(abspath $(objtree)) \
    $(RUSTC_OR_CLIPPY) \
        $(rust_flags) $(rustc_target_flags) \
        --emit=obj=$@ \
        --crate-type rlib \
        --sysroot=/dev/null \
        -Zunstable-options \
        ...
```

**关键点：**
- `--sysroot=/dev/null`：禁用标准库，确保 `no_std` 环境。
- `--crate-type rlib`：编译为可重定位的库（与 C 目标文件链接格式兼容）。
- `--emit=obj`：直接产出 `.o` 对象文件，可被 ld 链接。

### 3.3 bindgen：C 到 Rust 的自动绑定生成

`bindgen` 是 Rust for Linux 的核心工具，负责解析 C 头文件并自动生成对应的 Rust FFI 声明。

```makefile
# rust/Makefile:463
quiet_cmd_bindgen = BINDGEN $@
      cmd_bindgen = \
    $(BINDGEN) $< $(bindgen_target_flags) --rust-target 1.68 \
        --use-core --with-derive-default --ctypes-prefix ffi \
        --no-layout-tests --no-debug '.*' \
        -o $@ -- $(bindgen_c_flags_final) -DMODULE
```

关键参数解析：
- `--use-core`：使用 `core::` 而非 `std::`（内核是 `no_std` 环境）。
- `--ctypes-prefix ffi`：C 类型前缀改为 `ffi::c_int` 而非 `std::ffi::c_int`。
- `--rust-target 1.68`：固定目标 Rust 版本，防止 bindgen 升级时生成不兼容代码。

对于 C 内联函数和复杂宏（bindgen 无法自动处理），通过 `rust/helpers/` 目录中的 C 包装函数暴露：

```c
// rust/helpers/spinlock.c:5
__rust_helper void rust_helper___spin_lock_init(spinlock_t *lock,
                        const char *name,
                        struct lock_class_key *key)
{
    // 将内联宏包装成普通函数，bindgen 可生成绑定
    spin_lock_init(lock);
}
```

生成结果示例（`bindings_helpers_generated.rs`，构建产物）：

```rust
// bindgen 对 rust_helper_spin_lock 自动重命名为 spin_lock：
#[link_name="rust_helper_spin_lock"]
pub fn spin_lock(lock: *mut spinlock_t);
```

### 3.4 条件编译与 Kconfig

Rust 代码通过 `#[cfg(CONFIG_*)]` 属性与内核配置完全集成：

```rust
// rust/kernel/lib.rs:73
#[cfg(CONFIG_AUXILIARY_BUS)]
pub mod auxiliary;

#[cfg(CONFIG_DRM = "y")]
pub mod drm;

#[cfg(CONFIG_RUST_FW_LOADER_ABSTRACTIONS)]
pub mod firmware;
```

这与 C 中的 `#ifdef CONFIG_*` 完全对应，确保未启用的功能不会占用编译时间和二进制空间。

---

## 4. 内核 Rust 抽象层 `rust/kernel/`

### 4.1 核心模块组织

`rust/kernel/lib.rs` 是整个内核 Rust 抽象层的根模块，声明了 165 行的模块列表（截至本分析）：

```
rust/kernel/
|
+-- lib.rs            <- 根 crate，声明所有子模块
+-- prelude.rs        <- 常用类型的统一导出（类似 std::prelude）
+-- error.rs          <- Error 类型与 Result 类型别名
+-- print.rs          <- pr_info!/pr_err! 等内核日志宏
+-- types.rs          <- Opaque<T>、ForeignOwnable 等基础类型
|
+-- sync/             <- 同步原语
|   +-- lock/
|   |   +-- mutex.rs  <- Mutex<T>
|   |   +-- spinlock.rs <- SpinLock<T>
|   +-- arc.rs        <- Arc<T>（内核 refcount 实现）
|   +-- condvar.rs    <- 条件变量
|
+-- alloc/            <- 内存分配
|   +-- allocator.rs  <- Kmalloc/Vmalloc/KVmalloc 实现
|   +-- kbox.rs       <- Box<T, A>（GFP_*感知）
|   +-- kvec.rs       <- Vec<T, A>（GFP_*感知）
|
+-- device/           <- 设备模型抽象
+-- driver.rs         <- 驱动注册框架
+-- pci/              <- PCI 驱动抽象
+-- platform.rs       <- Platform 驱动抽象
+-- i2c.rs            <- I2C 驱动抽象
+-- usb.rs            <- USB 驱动抽象
+-- drm/              <- DRM 图形驱动抽象
+-- fs/               <- 文件系统抽象
+-- net/              <- 网络抽象
+-- mm/               <- 内存管理
+-- workqueue.rs      <- 工作队列
+-- irq/              <- 中断处理
+-- io/               <- I/O 内存映射
```

整个 `kernel` crate 总计约 **28,000 行** Rust 代码（`rust/kernel/` 目录），涵盖内核主要子系统的安全抽象。

### 4.2 `#![no_std]` 声明

内核 Rust 代码必须声明 `#![no_std]`，禁止链接 Rust 标准库：

```rust
// rust/kernel/lib.rs:14
#![no_std]
```

这意味着：
- 没有 `std::collections`，没有 `std::thread`，没有标准 `alloc`。
- 所有功能均通过 `core::` crate（语言核心，无需 OS）和内核自定义实现提供。
- 格式化、panic 处理、内存分配等都有专门的内核适配版本。

### 4.3 `ThisModule`：模块注册抽象

`ThisModule` 是对 C 侧 `THIS_MODULE` 宏（`struct module *`）的 Rust 封装：

```rust
// rust/kernel/lib.rs:220
pub struct ThisModule(*mut bindings::module);

// SAFETY: `THIS_MODULE` may be used from all threads within a module.
unsafe impl Sync for ThisModule {}

impl ThisModule {
    pub const unsafe fn from_ptr(ptr: *mut bindings::module) -> ThisModule {
        ThisModule(ptr)
    }

    pub const fn as_ptr(&self) -> *mut bindings::module {
        self.0
    }
}
```

`module!` 宏（过程宏）在展开时自动生成 `THIS_MODULE` 的静态实例，并在 `init(module: &'static ThisModule)` 中传递给模块初始化函数。这与 C 的 `module_init()` / `module_exit()` 宏完全对应，但通过 Rust 的类型系统确保模块指针的安全传递。

### 4.4 `Module` 与 `InPlaceModule` trait

```rust
// rust/kernel/lib.rs:178
pub trait Module: Sized + Sync + Send {
    fn init(module: &'static ThisModule) -> error::Result<Self>;
}

pub trait InPlaceModule: Sync + Send {
    fn init(module: &'static ThisModule) -> impl pin_init::PinInit<Self, error::Error>;
}
```

- `Module`：简单模块，`init()` 返回 `Result<Self>`，模块结构体被移动到堆上存储。
- `InPlaceModule`：支持 **原地初始化（in-place initialization）** 的模块，用于包含 `SpinLock`、`Mutex` 等必须 pin 的类型。

`InPlaceModule` 的引入解决了内核中一个关键问题：许多 C 结构体（如 `mutex`、`spinlock_t`）在初始化后不能被移动（内部可能含有自引用指针，或被 lockdep 注册了地址）。Rust 的 `Pin<T>` 和 `pin-init` crate 为此提供了编译期保证。

### 4.5 `prelude`：统一导出

```rust
// rust/kernel/prelude.rs（精简版）
pub use crate::alloc::{flags::*, Box, KBox, KVBox, KVVec, KVec, VBox, VVec, Vec};
pub use macros::{export, fmt, kunit_tests, module, vtable};
pub use super::error::{code::*, Error, Result};
pub use super::{pr_alert, pr_crit, pr_debug, pr_emerg, pr_err, pr_info, pr_notice, pr_warn};
pub use super::{ThisModule};
```

驱动代码通过一行 `use kernel::prelude::*` 即可获得所有常用类型，与 Rust 标准库的 `prelude` 设计理念一致。

---

## 5. 安全抽象设计

### 5.1 分层架构：从 C 到安全 Rust

内核 Rust 安全架构遵循严格的三层设计，每层都有明确的职责边界：

```
+--------------------------------------------------+
|            用户层（驱动 / 文件系统）              |
|  drivers/gpu/drm/nova/   samples/rust/           |
|  仅使用 Safe API，绝不直接调用 bindings          |
+--------------------------------------------------+
                       |  Safe API
                       v
+--------------------------------------------------+
|            抽象层  rust/kernel/                  |
|  Mutex<T>, SpinLock<T>, KBox<T>, KVec<T>        |
|  将 unsafe 封装在经过审计的安全接口内            |
|  * unsafe 块集中、最小化、有注释说明             |
+--------------------------------------------------+
                       |  unsafe FFI
                       v
+--------------------------------------------------+
|            绑定层  rust/bindings/                |
|  bindings_generated.rs (bindgen 自动生成)        |
|  bindings_helpers_generated.rs                   |
|  原始 C 函数签名，无任何安全保证                 |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
|            C 内核代码  include/ / kernel/ 等     |
+--------------------------------------------------+
```

驱动代码**禁止**跨越两层直接访问绑定层（`FORBIDDEN` 路径）。官方文档（`Documentation/rust/general-information.rst:103`）明确标注：

```
     |                                                               |
     +------------------# FORBIDDEN #--------------------------------+
```

### 5.2 所有权与借用在内核中的应用

**示例：Guard 模式防止忘记解锁**

C 代码中开发者可能写出：

```c
// C 中的危险写法：错误路径可能忘记 unlock
spin_lock(&my_lock);
if (some_error) {
    return -EINVAL;  // 忘记 spin_unlock，锁永远不会释放！
}
spin_unlock(&my_lock);
```

Rust 的 `Guard<'a, T, B>` 类型通过 `Drop` trait 自动解决这个问题：

```rust
// rust/kernel/sync/lock.rs:299
impl<T: ?Sized, B: Backend> Drop for Guard<'_, T, B> {
    #[inline]
    fn drop(&mut self) {
        // SAFETY: 调用者持有锁，因此可以安全解锁
        unsafe { B::unlock(self.lock.state.get(), &self.state) };
    }
}
```

当 `Guard` 离开作用域（包括 `return`、`?` 操作符、panic），`drop()` 自动调用，锁一定会被释放。编译器**静态保证**不会忘记解锁。

### 5.3 `unsafe` 块的使用原则

内核 Rust 代码中每个 `unsafe` 块都必须配有 `// SAFETY:` 注释，解释为什么此处调用是安全的：

```rust
// rust/kernel/sync/lock.rs:177
pub fn lock(&self) -> Guard<'_, T, B> {
    // SAFETY: 构造函数已调用 `init`，因此对象的存在证明
    // `init` 已被调用。
    let state = unsafe { B::lock(self.state.get()) };
    // SAFETY: 锁刚刚被获取。
    unsafe { Guard::new(self, state) }
}
```

这种强制注释文化使得：
1. 安全审计只需关注 `unsafe` 块。
2. 每个 `unsafe` 块都有清晰的安全论证，便于代码审查。
3. 当底层实现改变时，注释可以提示审查者重新验证安全性。

### 5.4 与 C 代码的 FFI 边界

`Opaque<T>` 是处理 C 侧不透明结构体的核心工具：

```rust
// rust/kernel/sync/lock.rs:108
#[repr(C)]
#[pin_data]
pub struct Lock<T: ?Sized, B: Backend> {
    /// 内核锁对象（C 结构体，不透明）
    #[pin]
    state: Opaque<B::State>,   // B::State 可以是 bindings::mutex 或 bindings::spinlock_t

    /// 防止移动（某些架构的自引用实现）
    #[pin]
    _pin: PhantomPinned,

    /// 被锁保护的 Rust 数据
    #[pin]
    pub(crate) data: UnsafeCell<T>,
}
```

- `Opaque<T>` 包装 C 结构体，表示"Rust 不理解其内部布局，不应该直接访问字段"。
- `#[repr(C)]` 保证 Rust 结构体的内存布局与 C 兼容。
- `PhantomPinned` 标记该类型不可移动，防止编译器在优化时移动包含自引用的 C 结构体。

**`from_result` 辅助函数**用于在 C 回调中安全地调用 Rust 代码：

```rust
// rust/kernel/error.rs:509
pub fn from_result<T, F>(f: F) -> T
where
    T: From<i16>,
    F: FnOnce() -> Result<T>,
{
    match f() {
        Ok(v) => v,
        Err(e) => T::from(e.to_errno() as i16),
    }
}
```

这将 Rust 的 `Result<T>` 自动转换为 C 风格的整数错误码，用于 `extern "C"` 回调函数。

---

## 6. 同步原语抽象

### 6.1 泛型锁框架

内核 Rust 同步原语的核心是 `Lock<T, B>` 泛型结构体和 `Backend` trait，两者共同实现了**类型参数化的守卫模式**：

```
+------------------------+
|  pub trait Backend     |
|  +--------------------+|
|  | type State         ||  <- C 锁状态（如 mutex, spinlock_t）
|  | type GuardState    ||  <- 持锁状态（用于中断标志等）
|  | unsafe fn init()   ||
|  | unsafe fn lock()   ||
|  | unsafe fn unlock() ||
|  | unsafe fn try_lock()||
|  +--------------------+|
+------------------------+
            ^
            | impl
            |
+-----------+----------+
|                      |
+---------------+  +------------------+
| MutexBackend  |  | SpinLockBackend  |
| (struct mutex)|  | (spinlock_t)     |
+---------------+  +------------------+
            |
            | 作为泛型参数
            v
+------------------------------+
|  Lock<T, B: Backend>         |
|  - state: Opaque<B::State>   |
|  - data: UnsafeCell<T>       |
|  + fn lock() -> Guard<T, B>  |
|  + fn try_lock() -> Option<> |
+------------------------------+
```

**类型别名简化使用：**

```rust
// rust/kernel/sync/lock/mutex.rs:87
pub type Mutex<T> = super::Lock<T, MutexBackend>;
pub type MutexGuard<'a, T> = super::Guard<'a, T, MutexBackend>;

// rust/kernel/sync/lock/spinlock.rs:85
pub type SpinLock<T> = super::Lock<T, SpinLockBackend>;
pub type SpinLockGuard<'a, T> = super::Guard<'a, T, SpinLockBackend>;
```

### 6.2 `MutexBackend` 实现

```rust
// rust/kernel/sync/lock/mutex.rs:101
unsafe impl super::Backend for MutexBackend {
    type State = bindings::mutex;      // 直接包含 C 的 struct mutex
    type GuardState = ();              // mutex 无需额外持锁状态

    unsafe fn init(ptr: *mut Self::State, name: *const c_char, key: *mut lock_class_key) {
        // SAFETY: 安全要求确保 ptr 对写入有效，name 和 key 无限期有效。
        unsafe { bindings::__mutex_init(ptr, name, key) }
    }

    unsafe fn lock(ptr: *mut Self::State) -> Self::GuardState {
        // SAFETY: ptr 指向有效的已初始化内存。
        unsafe { bindings::mutex_lock(ptr) };
    }

    unsafe fn unlock(ptr: *mut Self::State, _guard_state: &Self::GuardState) {
        unsafe { bindings::mutex_unlock(ptr) };
    }
    // ...
}
```

### 6.3 `SpinLockBackend` 与 C spinlock 对比

```rust
// rust/kernel/sync/lock/spinlock.rs:100
unsafe impl super::Backend for SpinLockBackend {
    type State = bindings::spinlock_t;
    type GuardState = ();

    unsafe fn lock(ptr: *mut Self::State) -> Self::GuardState {
        unsafe { bindings::spin_lock(ptr) }
    }
    // ...
}
```

对比 C 与 Rust 的 spinlock 使用：

```c
// C 语言（手动管理，可能遗漏 unlock）
spinlock_t my_lock;
spin_lock_init(&my_lock);

unsigned long flags;
spin_lock_irqsave(&my_lock, flags);
// ... 临界区 ...
spin_unlock_irqrestore(&my_lock, flags);
```

```rust
// Rust（RAII 自动解锁，类型安全）
#[pin_data]
struct Example {
    #[pin]
    lock: SpinLock<u32>,
}

let e = KBox::pin_init(pin_init!(Example {
    lock <- new_spinlock!(42),
}), GFP_KERNEL)?;

{
    let mut guard = e.lock.lock();  // 获取锁
    *guard += 1;                    // 访问保护数据
}   // guard 离开作用域，自动调用 spin_unlock
```

**关键差异：**

| 特性                | C spinlock              | Rust SpinLock<T>          |
|--------------------|-------------------------|---------------------------|
| 解锁               | 手动，可能遗漏           | RAII，自动                |
| 数据关联           | 无类型约束，任意数据可访问 | 数据封装在 `Lock<T>` 中   |
| 编译期检查         | 无                       | 借用检查器防止并发访问    |
| 跨线程 Send/Sync   | 无静态验证               | `Send + Sync` trait 静态验证 |

### 6.4 `Arc<T>`：内核引用计数指针

```rust
// rust/kernel/sync/arc.rs
pub struct Arc<T: ?Sized> {
    ptr: NonNull<ArcInner<T>>,
    _p: PhantomData<ArcInner<T>>,
}

struct ArcInner<T: ?Sized> {
    refcount: Refcount,    // 包装内核的 refcount_t（而非 std 的 AtomicUsize）
    data: T,
}
```

与标准库 `std::sync::Arc` 的差异：
1. 使用内核的 `refcount_t`（有溢出检测），而非原子整数。
2. 不支持弱引用（`Weak`），节省一半内存。
3. 引用计数饱和而非溢出（防止计数回绕漏洞）。
4. 内部数据自动 pin，无法移出 `Arc`。

---

## 7. 错误处理

### 7.1 `Error` 类型设计

```rust
// rust/kernel/error.rs:101
#[derive(Clone, Copy, PartialEq, Eq)]
pub struct Error(NonZeroI32);
// 不变量：值为有效 errno（>= -MAX_ERRNO 且 < 0）
```

`Error` 内部存储一个**非零负整数**，直接对应 Linux errno 值（如 `-EINVAL = -22`）。使用 `NonZeroI32` 而非普通 `i32` 有两个好处：
1. 编译器可以将 `Option<Error>` 优化为与 `Error` 相同大小（空指针优化）。
2. 静态保证不会误用 `0`（成功）作为错误码。

### 7.2 错误码常量

```rust
// rust/kernel/error.rs:22
pub mod code {
    macro_rules! declare_err {
        ($err:tt $(,)? $($doc:expr),+) => {
            pub const $err: super::Error =
                match super::Error::try_from_errno(-(crate::bindings::$err as i32)) {
                    Some(err) => err,
                    None => panic!("Invalid errno in `declare_err!`"),
                };
        };
    }

    declare_err!(EPERM, "Operation not permitted.");
    declare_err!(ENOMEM, "Out of memory.");
    declare_err!(EINVAL, "Invalid argument.");
    declare_err!(ENODEV, "No such device.");
    // ... 共 50+ 个错误码
}
```

这些常量在 `prelude` 中导出，驱动代码可以直接写 `return Err(EINVAL)`。

### 7.3 `Result<T, Error>` 类型别名

```rust
// rust/kernel/error.rs:395
pub type Result<T = (), E = Error> = core::result::Result<T, E>;
```

这是对标准 `core::result::Result` 的类型别名，默认错误类型固定为内核 `Error`。

### 7.4 C ↔ Rust 错误转换

**C 返回值 → Rust Result：**

```rust
// rust/kernel/error.rs:434
pub fn to_result(err: crate::ffi::c_int) -> Result {
    if err < 0 {
        Err(Error::from_errno(err))   // 负整数 → Rust Error
    } else {
        Ok(())                         // 0 或正数 → 成功
    }
}

// 使用示例（rust/kernel/sync/lock/mutex.rs 中）：
to_result(unsafe { bindings::some_c_function() })?;
```

**Rust Result → C 返回值：**

```rust
// rust/kernel/error.rs:509
pub fn from_result<T: From<i16>, F: FnOnce() -> Result<T>>(f: F) -> T {
    match f() {
        Ok(v) => v,
        Err(e) => T::from(e.to_errno() as i16),
    }
}

// 在 extern "C" 回调中使用：
unsafe extern "C" fn probe_callback(pdev: *mut bindings::platform_device) -> c_int {
    from_result(|| {
        let dev = PlatformDevice::from_ptr(pdev)?;
        // ... Rust 代码可以使用 ? 操作符 ...
        Ok(0)
    })
}
```

**错误类型自动转换（`From` trait）：**

```rust
// rust/kernel/error.rs:218
impl From<AllocError> for Error {
    fn from(_: AllocError) -> Error { code::ENOMEM }
}

impl From<TryFromIntError> for Error {
    fn from(_: TryFromIntError) -> Error { code::EINVAL }
}

impl From<Utf8Error> for Error {
    fn from(_: Utf8Error) -> Error { code::EINVAL }
}
```

这使得 `?` 操作符可以自动将各类 Rust 错误转换为对应的内核 errno，无需手动转换。

---

## 8. 示例驱动分析

### 8.1 `rust_minimal`：最简 Rust 内核模块

**文件路径：** `samples/rust/rust_minimal.rs`

```rust
// samples/rust/rust_minimal.rs:7
use kernel::prelude::*;

module! {
    type: RustMinimal,
    name: "rust_minimal",
    authors: ["Rust for Linux Contributors"],
    description: "Rust minimal sample",
    license: "GPL",
    params: {
        test_parameter: i64 {
            default: 1,
            description: "This parameter has a default of 1",
        },
    },
}

struct RustMinimal {
    numbers: KVec<i32>,   // 内核感知的动态数组，带 GFP_* 标志
}

impl kernel::Module for RustMinimal {
    fn init(_module: &'static ThisModule) -> Result<Self> {
        pr_info!("Rust minimal sample (init)\n");
        let mut numbers = KVec::new();
        numbers.push(72, GFP_KERNEL)?;    // GFP_KERNEL 标志，可睡眠
        numbers.push(108, GFP_KERNEL)?;
        numbers.push(200, GFP_KERNEL)?;
        Ok(RustMinimal { numbers })
    }
}

impl Drop for RustMinimal {
    fn drop(&mut self) {
        pr_info!("My numbers are {:?}\n", self.numbers);
        pr_info!("Rust minimal sample (exit)\n");
        // KVec 自动释放，无需手动调用 kfree
    }
}
```

**`module!` 宏展开分析：**

`module!` 是一个过程宏（`rust/macros/module.rs`），展开后生成：
1. `__LOG_PREFIX`：模块名的 C 字符串，用于 `pr_info!` 等宏。
2. `THIS_MODULE` 静态变量：包装 `__this_module` 符号。
3. `init_module()` / `cleanup_module()` 函数：C 侧调用点，链接到 `.init.text` / `.exit.text` 段。
4. `modinfo` 字符串：模块元数据，放入 `.modinfo` 段（`modinfo` 命令读取）。
5. 模块参数的 `kernel_param` 结构体，放入 `__param` 段。

```
module! 宏展开结构：

module! { type: RustMinimal, name: "rust_minimal", ... }
                    |
                    v
+-------------------------------------------+
|  const __LOG_PREFIX: &[u8] = b"rust_minimal\0";
|
|  static THIS_MODULE: ThisModule = unsafe { ... };
|
|  // 可加载模块入口（.init.text）
|  #[no_mangle]
|  pub unsafe extern "C" fn init_module() -> c_int { ... }
|
|  // 模块退出（.exit.text）
|  pub extern "C" fn cleanup_module() { ... }
|
|  // 模块参数
|  mod module_parameters {
|      pub(crate) static test_parameter: ModuleParamAccess<i64> = ...;
|      static __rust_minimal_test_parameter_struct: KernelParam = ...;
|  }
+-------------------------------------------+
```

### 8.2 `rust_print`：日志宏与 Arc 使用

**文件路径：** `samples/rust/rust_print_main.rs`

此示例展示了：
- 所有内核日志级别的 Rust 宏（`pr_emerg!` 到 `pr_info!`）。
- `Arc<T>` 的创建、克隆、动态分发（`Arc<dyn Display>`）。
- `tracepoint` 的 Rust 封装（`kernel::declare_trace!`）。

```rust
// samples/rust/rust_print_main.rs:22
fn arc_print() -> Result {
    use kernel::sync::*;

    let a = Arc::new(1, GFP_KERNEL)?;
    let b = UniqueArc::new("hello, world", GFP_KERNEL)?;

    // 动态分发：Arc<dyn Display>
    let a_i32_display: Arc<dyn Display> = Arc::new(42i32, GFP_KERNEL)?;
    arc_dyn_print(&a_i32_display);

    Ok(())
}

mod trace {
    kernel::declare_trace! {
        unsafe fn rust_sample_loaded(magic: c_int);
    }
}
```

### 8.3 其他示例驱动概览

| 文件                        | 描述                                 |
|-----------------------------|--------------------------------------|
| `rust_driver_pci.rs`        | PCI 驱动框架 Rust 实现示例           |
| `rust_driver_platform.rs`   | Platform 驱动 Rust 实现示例          |
| `rust_driver_i2c.rs`        | I2C 驱动 Rust 实现示例               |
| `rust_driver_usb.rs`        | USB 驱动 Rust 实现示例               |
| `rust_driver_auxiliary.rs`  | Auxiliary bus 驱动示例               |
| `rust_misc_device.rs`       | Misc device (字符设备)示例           |
| `rust_dma.rs`               | DMA 内存分配示例                     |
| `rust_configfs.rs`          | ConfigFS 接口示例                    |
| `rust_debugfs.rs`           | DebugFS 接口示例                     |
| `rust_soc.rs`               | SoC 驱动框架示例                     |

---

## 9. 现有 Rust 驱动：Nova / Tyr GPU 驱动

### 9.1 Nova：NVIDIA GPU 驱动（开源）

**路径：** `drivers/gpu/drm/nova/` + `drivers/gpu/nova-core/`

Nova 是第一个合并到 Linux 主线的**真实 Rust GPU 驱动**，分为两个模块：

```
nova-core (PCI 驱动层)                   nova (DRM 用户空间接口层)
+--------------------------------+       +--------------------------------+
| NovaCore (PCI Driver)          |       | NovaDriver (Auxiliary Driver)  |
|                                |       |                                |
| - 枚举 NVIDIA GPU（PCI 扫描）   |       | - 注册 DRM 设备                |
| - 初始化 BAR0 内存映射          | ----> | - 处理 ioctls                  |
| - 加载 GSP 固件                |       | - GEM 对象管理                 |
| - 注册 Auxiliary Bus 设备       |       | - 文件操作                     |
+--------------------------------+       +--------------------------------+
```

```rust
// drivers/gpu/nova-core/driver.rs:42
kernel::pci_device_table!(
    PCI_TABLE,
    MODULE_PCI_TABLE,
    <NovaCore as pci::Driver>::IdInfo,
    [
        (pci::DeviceId::from_class_and_vendor(
            Class::DISPLAY_VGA, ClassMask::ClassSubclass, Vendor::NVIDIA), ()),
        (pci::DeviceId::from_class_and_vendor(
            Class::DISPLAY_3D, ClassMask::ClassSubclass, Vendor::NVIDIA), ()),
    ]
);
```

```rust
// drivers/gpu/drm/nova/driver.rs:66
#[vtable]
impl drm::Driver for NovaDriver {
    type Data = NovaData;
    type File = File;
    type Object = gem::Object<NovaObject>;
    const INFO: drm::DriverInfo = INFO;

    kernel::declare_drm_ioctls! {
        (NOVA_GETPARAM,    drm_nova_getparam,  ioctl::RENDER_ALLOW,               File::get_param),
        (NOVA_GEM_CREATE,  drm_nova_gem_create, ioctl::AUTH | ioctl::RENDER_ALLOW, File::gem_create),
        (NOVA_GEM_INFO,    drm_nova_gem_info,   ioctl::AUTH | ioctl::RENDER_ALLOW, File::gem_info),
    }
}
```

`#[vtable]` 是 Rust for Linux 的自定义过程宏，用于生成与 C `vtable`（函数指针表）兼容的代码，允许可选方法（未实现的方法填充默认错误处理函数）。

### 9.2 Tyr：新一代 GPU 驱动框架

**路径：** `drivers/gpu/drm/tyr/`

Tyr 是更新的 GPU 驱动实现，展示了更成熟的 Rust 驱动写法，大量使用：
- `kernel::clk::Clk`（时钟管理）
- `kernel::regulator::Regulator`（电源管理）
- `kernel::of`（设备树解析）
- `kernel::sync::Mutex<T>`（守卫模式）

```rust
// drivers/gpu/drm/tyr/driver.rs（节选）
use kernel::sync::Mutex;
use kernel::clk::Clk;
use kernel::regulator::Regulator;
use kernel::platform;
use kernel::of;
```

这表明 Rust 内核驱动已经可以覆盖电源管理、时钟控制、设备树等复杂子系统交互。

### 9.3 DRM Panic QR 码生成器

**路径：** `drivers/gpu/drm/drm_panic_qr.rs`

这是一个纯计算模块，将内核 panic 信息编码为 QR 码显示在屏幕上。这个模块没有任何 `unsafe` 代码，完全是安全 Rust，展示了 Rust 在处理复杂算法（Reed-Solomon 纠错码、QR 码矩阵生成）时的能力。

---

## 10. 限制与挑战

### 10.1 编译时间

Rust 编译器（`rustc`）的编译速度显著慢于 `gcc`：

```
典型编译时间对比（全量构建，x86_64，8核机器）：

  C 内核（无 Rust）:  约 5 分钟
  启用 CONFIG_RUST:   约 增加 2-3 分钟（rust/kernel/ crate 本身）
  每个 Rust 驱动:     比同等 C 驱动慢 2-5 倍
```

增量编译情况相对好转，但对于大规模构建仍然是瓶颈。Rust 编译器的单态化（monomorphization）——每个泛型实例化都生成独立代码——是主要原因。

### 10.2 工具链依赖

内核现在需要：
- 特定版本的 `rustc`（最低版本随内核版本提升）
- `bindgen` 工具（依赖 LLVM/libclang）
- `rust-src` 组件（重新编译 `core` crate）

这给发行版打包和嵌入式系统构建带来额外复杂度。特别是：
- 不能使用 GCC 编译 Rust 代码（`gccrs` 尚不成熟）。
- `bindgen` 强依赖 Clang/LLVM，即使内核用 GCC 编译 C 代码也需要安装 Clang。

### 10.3 语言特性限制（`no_std` 环境）

内核是 `no_std` 环境，许多标准库功能不可用：

| 功能               | 标准 Rust        | 内核 Rust                           |
|-------------------|-----------------|-------------------------------------|
| 堆分配             | `Box::new(x)`   | `KBox::new(x, GFP_KERNEL)?`         |
| 动态数组           | `Vec::push(x)`  | `KVec::push(x, GFP_KERNEL)?`        |
| 错误处理           | `std::error::Error` | 自定义 `kernel::error::Error`   |
| 线程               | `std::thread`   | 内核线程（尚无完整 Rust 抽象）       |
| 互斥锁             | `std::sync::Mutex` | `kernel::sync::Mutex`（pin 语义）|
| 打印调试           | `println!`      | `pr_info!`                          |
| 文件 I/O           | `std::fs`       | 内核 VFS 抽象（部分实现）            |

### 10.4 Unstable 特性依赖

`rust/kernel/lib.rs` 使用了多个 Rust nightly 特性：

```rust
// rust/kernel/lib.rs:20
#![feature(generic_nonzero)]
#![feature(arbitrary_self_types)]
#![feature(used_with_arg)]
#![feature(derive_coerce_pointee)]  // 或替代品
```

这些特性尚未稳定，可能随 Rust 版本变化而需要更新。每次最低 Rust 版本提升，内核维护者都需要评估这些特性是否已稳定或需要改写。

### 10.5 社区阻力与文化差异

部分内核维护者对引入 Rust 持保守态度：
- **"两套语言的维护负担"**：子系统维护者需要同时审查 C 和 Rust 代码。
- **"Rust 开发者不了解内核约定"**：内核有大量隐式规则（如哪些函数可睡眠、哪些不可）。
- **学习曲线**：资深 C 内核开发者需要学习全新的 Rust 概念（所有权、生命周期、trait）。

有些子系统维护者（如 VFS、调度器）明确表示在其子系统准备好之前不接受 Rust 绑定。

---

## 11. 未来路线图

### 11.1 已知计划

根据源码现状和社区讨论，以下方向正在推进中：

```
短期（已在 linux-next 或接近合并）：
  - 文件系统（fs/）Rust 抽象完善
  - 网络驱动（net/）Rust 抽象扩展
  - cpufreq Rust 驱动（drivers/cpufreq/rcpufreq_dt.rs 已存在）
  - 中断处理（irq/）完整抽象

中期：
  - 调度器（sched/）部分 Rust 化（讨论中）
  - 内存管理子系统辅助代码 Rust 化
  - 更多 DRM 驱动（已有 Nova、Tyr 先例）
  - 字符设备框架完整 Rust 抽象

长期：
  - Rust 驱动与 C 驱动在主要子系统的对等覆盖
  - 工具链稳定化（减少 nightly 特性依赖）
  - gccrs（GCC Rust 前端）成熟后多编译器支持
```

### 11.2 `pin-init` crate 独立化

`pin-init` 已从内核 Rust 代码中分离为独立 crate（在 `rust/pin-init/` 目录），可以在普通 Rust 项目中使用。这有助于：
1. 在用户态测试 pin-init 逻辑（不需要内核环境）。
2. 社区维护和改进。
3. 可能最终进入标准库或广泛采用的生态。

### 11.3 架构支持扩展

当前支持的架构（`Documentation/rust/arch-support.rst`）：

```
Architecture   Level of support   Constraints
arm            Maintained         ARMv7 Little Endian only
arm64          Maintained         Little Endian only
loongarch      Maintained         -
riscv          Maintained         riscv64 + LLVM/Clang only
um             Maintained         -
x86            Maintained         x86_64 only
```

RISC-V 32位、PowerPC、MIPS 等架构的支持正在讨论或开发中，但受制于 LLVM 对这些架构的支持质量。

---

## 12. `rust/` 目录主要文件一览

```
rust/
|
+-- Makefile                    构建系统核心，定义编译规则和 bindgen 调用
+-- bindgen_parameters          bindgen 调用参数（--allowlist/--blocklist）
+-- ffi.rs                      C FFI 基础类型（c_int, c_void 等）
+-- compiler_builtins.rs        编译器内建函数重定向（__rust_alloc 等）
+-- build_error.rs              编译期错误辅助
+-- exports.c                   Rust 符号导出给 C 侧的接口
|
+-- bindings/
|   +-- lib.rs                  绑定 crate 根
|   +-- bindings_helper.h       包含 C 头文件的入口（触发 bindgen）
|   bindings_generated.rs       [构建产物] bindgen 自动生成的 C API 绑定
|   bindings_helpers_generated.rs [构建产物] helpers 函数绑定
|
+-- uapi/
|   +-- lib.rs                  UAPI 绑定 crate 根
|   +-- uapi_helper.h           UAPI 头文件入口
|   uapi_generated.rs           [构建产物] UAPI 自动绑定
|
+-- helpers/
|   +-- helpers.c               所有 helper 函数的入口（包含其他 .c 文件）
|   +-- spinlock.c              spinlock 内联函数包装
|   +-- mutex.c                 mutex 内联函数包装
|   +-- vmalloc.c               vmalloc 包装
|   +-- ...（60+ 个 .c 文件）
|
+-- kernel/                     内核 Rust 抽象层主体（~28000 行）
|   +-- lib.rs                  crate 根，声明所有模块，定义 Module trait
|   +-- prelude.rs              常用类型统一导出
|   +-- error.rs                Error/Result 类型，errno 映射
|   +-- print.rs                pr_info!/pr_err! 等日志宏
|   +-- types.rs                Opaque<T>, ForeignOwnable, ScopeGuard 等
|   +-- safety.rs               #[doc(alias)] 安全相关工具
|   +-- init.rs                 InPlaceInit trait（pin-init 集成）
|   |
|   +-- sync/                   同步原语
|   |   +-- sync.rs / mod       模块声明，LockClassKey
|   |   +-- arc.rs              Arc<T>（内核 refcount 实现）
|   |   +-- lock/lock.rs        Lock<T,B> 泛型框架 + Guard<T,B>
|   |   +-- lock/mutex.rs       Mutex<T> = Lock<T, MutexBackend>
|   |   +-- lock/spinlock.rs    SpinLock<T> = Lock<T, SpinLockBackend>
|   |   +-- condvar.rs          CondVar（条件变量）
|   |   +-- completion.rs       Completion（等待完成量）
|   |   +-- rcu.rs              RCU 读侧锁保护
|   |
|   +-- alloc/                  内存分配
|   |   +-- allocator.rs        Kmalloc / Vmalloc / KVmalloc
|   |   +-- kbox.rs             Box<T,A>，KBox<T>，VBox<T>，KVBox<T>
|   |   +-- kvec.rs             Vec<T,A>，KVec<T>，VVec<T>，KVVec<T>
|   |
|   +-- device/                 设备模型（Device, Bound, Core 状态机）
|   +-- driver.rs               驱动注册框架基础 trait
|   +-- pci/                    PCI 驱动抽象（pci_device_table! 等）
|   +-- platform.rs             Platform 驱动抽象
|   +-- i2c.rs                  I2C 驱动抽象（595 行）
|   +-- usb.rs                  USB 驱动抽象
|   +-- drm/                    DRM 图形驱动抽象
|   +-- fs/                     文件系统抽象（部分）
|   +-- net/                    网络驱动抽象（部分）
|   +-- workqueue.rs            工作队列（1024 行）
|   +-- irq/                    中断处理抽象
|   +-- io/                     I/O 内存映射（ioremap 等）
|   +-- mm/                     内存管理（页面操作等）
|   +-- str.rs                  内核字符串类型（CStr, BStr）（885 行）
|   +-- rbtree.rs               红黑树（1433 行，最大单文件）
|   +-- list.rs                 链表（1206 行）
|   +-- maple_tree.rs           Maple Tree（656 行）
|   +-- xarray.rs               XArray 抽象
|   +-- task.rs                 current_task() 等任务访问
|   +-- cpufreq.rs              CPU 频率抽象（1399 行）
|   +-- dma.rs                  DMA 内存分配（750 行）
|
+-- macros/                     过程宏（proc-macro crate）
|   +-- lib.rs                  宏注册
|   +-- module.rs               module! 宏实现（生成模块框架代码）
|   +-- vtable.rs               #[vtable] 宏（C vtable 兼容实现）
|   +-- fmt.rs                  内核格式化宏
|   +-- kunit.rs                KUnit 测试宏
|
+-- pin-init/                   pin 初始化框架（已独立 crate）
|   +-- src/lib.rs              pin_init!, try_pin_init!, PinInit trait
|   +-- internal/               过程宏内部实现
|
+-- proc-macro2/ quote/ syn/   vendored 的过程宏依赖库（宏编写辅助）
```

---

## 13. Rust 内核模块架构深度解析

### 13.1 模块的完整生命周期

一个 Rust 内核模块从源码到运行，经历以下完整生命周期：

```
  源码阶段
  +--------------------------+
  | module! { ... }          |  <- 过程宏处理
  | impl Module for MyMod {} |
  +--------------------------+
              |
              | rustc 编译 + proc-macro 展开
              v
  编译产物
  +--------------------------+
  | my_module.o              |
  | - .init.text             |  <- init_module() 函数
  | - .exit.text             |  <- cleanup_module() 函数
  | - .modinfo               |  <- author/license/description 字符串
  | - __param                |  <- 模块参数表
  | - __IS_RUST_MODULE       |  <- Rust 模块标记（防止 C 工具误处理）
  +--------------------------+
              |
              | modpost 处理 + 链接为 .ko
              v
  加载阶段（insmod/modprobe）
  +--------------------------+
  | 内核加载器               |
  | 1. 解析 ELF 节           |
  | 2. 分配模块内存          |
  | 3. 重定位符号            |
  | 4. 注册模块参数          |
  | 5. 调用 init_module()    |
  |    -> __init()           |
  |    -> InPlaceModule::init|
  |    -> __MOD 初始化完成   |
  +--------------------------+
              |
              | 模块运行中
              v
  卸载阶段（rmmod）
  +--------------------------+
  | 1. 调用 cleanup_module() |
  | 2. -> __exit()           |
  | 3. -> __MOD.assume_init_drop() |
  | 4. -> Drop::drop() 调用  |
  | 5. 释放所有资源          |
  +--------------------------+
```

### 13.2 模块参数系统

模块参数通过 `module!` 宏的 `params:` 块声明，内部使用 `kernel_param` 结构体注册到 `__param` 段：

```rust
// rust/macros/module.rs:151
// 在 __param 段中生成 kernel_param 结构体
#[link_section = "__param"]
#[used(compiler)]
static __rust_minimal_test_parameter_struct: ::kernel::module_param::KernelParam =
    ::kernel::module_param::KernelParam::new(
        ::kernel::bindings::kernel_param {
            name: ...,        // 参数名称
            ops: &PARAM_OPS_I64, // 类型操作函数（读写/字符串化）
            perm: 0,          // sysfs 权限（0 = 不在 sysfs 中显示）
            ...
        }
    );
```

参数读取是线程安全的，`ModuleParamAccess<T>` 内部通过原子操作或锁保护：

```rust
// 驱动代码中读取参数：
let val = *module_parameters::test_parameter.value();
```

### 13.3 `__IS_RUST_MODULE` 标记

`module!` 宏为每个 Rust 模块生成一个特殊符号：

```rust
// rust/macros/module.rs:541
#[cfg(MODULE)]
#[used(compiler)]
static __IS_RUST_MODULE: () = ();
```

这个零大小的静态变量使得内核工具链（如 `modpost`、`depmod`）和运行时加载器可以识别该模块为 Rust 模块，从而执行不同的处理逻辑（例如，在 panic 时打印 Rust 格式的回溯）。

### 13.4 内置模块（Built-in）与可加载模块的差异

当 `CONFIG_<MODULE>=y`（内置）时，模块不生成 `init_module/cleanup_module`，而是通过 initcall 机制：

```rust
// rust/macros/module.rs:588
// 内置模块通过 initcall 段中的函数指针调用
#[cfg(not(MODULE))]
#[link_section = ".initcall6.init"]  // device_initcall 级别
#[used(compiler)]
pub static __rust_minimal_initcall: extern "C" fn() -> c_int = __rust_minimal_init;
```

`.initcall6.init` 对应 `device_initcall()`，在内核启动时由 `do_initcalls()` 按顺序调用。

---

## 14. kernel crate 核心抽象详解

### 14.1 `lib.rs` 中的 Unstable Features

`rust/kernel/lib.rs` 中声明的 unstable 特性按稳定时间分组注释，便于跟踪：

```rust
// rust/kernel/lib.rs:19-59（精简）

// Stable since Rust 1.79.0.
#![feature(generic_nonzero)]       // NonZeroI32 等泛型化
#![feature(pointer_is_aligned)]    // 指针对齐检查

// Stable since Rust 1.82.0.
#![feature(raw_ref_op)]            // &raw const/mut 操作符

// Stable since Rust 1.83.0.
#![feature(const_maybe_uninit_as_mut_ptr)]  // const 上下文的 MaybeUninit

// Stable since Rust 1.84.0.
#![feature(strict_provenance)]     // 严格的指针溯源模型

// Expected to become stable.
#![feature(arbitrary_self_types)]  // Arc<Self> 作为方法接收者

// To be determined.
#![feature(used_with_arg)]         // #[used(compiler)] 属性
```

这些特性是内核 Rust 代码正确运行所必需的，部分已在新版 Rust 中稳定，内核工具链随之更新。

### 14.2 `ModuleMetadata` trait

```rust
// rust/kernel/lib.rs:211
pub trait ModuleMetadata {
    /// 模块名称（module! 宏中的 name 字段）
    const NAME: &'static crate::str::CStr;
}
```

每个模块类型自动实现此 trait，提供编译期常量的模块名称。这用于日志前缀、sysfs 路径等需要模块名的场合，且在编译期解析，零运行时开销。

### 14.3 `InPlaceModule` 与 `Module` 的关系

`rust/kernel/lib.rs:196` 提供了一个重要的blanket impl：

```rust
// rust/kernel/lib.rs:196
impl<T: Module> InPlaceModule for T {
    fn init(module: &'static ThisModule) -> impl pin_init::PinInit<Self, error::Error> {
        let initer = move |slot: *mut Self| {
            let m = <Self as Module>::init(module)?;
            // SAFETY: `slot` is valid for write per the contract with `pin_init_from_closure`.
            unsafe { slot.write(m) };
            Ok(())
        };
        // SAFETY: On success, `initer` always fully initialises an instance of `Self`.
        unsafe { pin_init::pin_init_from_closure(initer) }
    }
}
```

这个 blanket impl 的意义在于：实现了简单 `Module` trait 的模块自动获得 `InPlaceModule` 的能力，内核加载器统一只调用 `InPlaceModule::init`，无需区分两种模块类型。

### 14.4 `print.rs` 中的日志宏机制

`pr_info!` 等宏的工作原理涉及内核的 `%pA` 格式说明符：

```rust
// rust/kernel/print.rs:24
// 注册给 vsprintf 的格式化回调
#[export]
unsafe extern "C" fn rust_fmt_argument(
    buf: *mut c_char,
    end: *mut c_char,
    ptr: *const c_void,
) -> *mut c_char {
    use fmt::Write;
    // 将 Rust 的 fmt::Arguments 写入内核提供的缓冲区
    let mut w = unsafe { RawFormatter::from_ptrs(buf.cast(), end.cast()) };
    let _ = w.write_fmt(unsafe { *ptr.cast::<fmt::Arguments<'_>>() });
    w.pos().cast()
}
```

这个函数由 C 侧的 `vsprintf` 在遇到 `%pA` 格式说明符时调用。`pr_info!("{}", value)` 实际上：
1. 在栈上构造 `fmt::Arguments` 对象。
2. 调用 `_printk(format_string, &fmt_args)` 其中 format_string 包含 `%s: %pA`。
3. C 侧 `printk` 调用 `rust_fmt_argument` 来格式化 `%pA`。
4. 最终输出到内核日志。

```
pr_info!("Hello {}\n", name)
     |
     v
_printk(b"\x011\0%s: %pA\0", module_name_ptr, &fmt_arguments)
     |
     v (C 侧 vsprintf 处理 %pA)
rust_fmt_argument(buf, end, &fmt_arguments)
     |
     v
将 "Hello <name>\n" 写入 buf
```

---

## 15. 安全抽象（Safe Abstractions）实现原理

### 15.1 `Opaque<T>` 的设计

`Opaque<T>` 是内核 Rust 中处理 C 结构体的核心工具，定义在 `rust/kernel/types.rs`：

```
Opaque<T> 内存布局：

+---------------------------------------------+
|  MaybeUninit<T>                             |
|  - 可以容纳 T 的原始字节                    |
|  - 不保证已初始化                           |
|  - 不允许 Rust 直接读取字段（避免 UB）      |
+---------------------------------------------+
             |
             | .get() 方法返回 *mut T
             v
+---------------------------------------------+
|  *mut T -> 传给 C 函数（正确的 C 布局）     |
+---------------------------------------------+
```

`Opaque<T>` 的关键特性：
- 内部是 `MaybeUninit<T>`，告知 Rust 编译器该内存可能未初始化。
- 不实现 `Deref`，无法直接访问 `T` 的字段（防止 Rust 对未初始化数据的 UB）。
- 通过 `get()` 方法返回原始指针，交给 C 函数使用。
- `ffi_init` 方法提供安全的初始化接口，接受一个初始化闭包。

```rust
// rust/kernel/types.rs（简化展示 Opaque 接口）
impl<T> Opaque<T> {
    // 获取指向 T 的可变原始指针（用于传给 C 函数）
    pub fn get(&self) -> *mut T { ... }

    // 安全初始化：接受闭包执行 C 侧初始化
    pub fn ffi_init(init_func: impl FnOnce(*mut T)) -> impl PinInit<Self> { ... }

    // 可失败的初始化版本
    pub fn try_ffi_init<E>(
        init_func: impl FnOnce(*mut T) -> Result<(), E>
    ) -> impl PinInit<Self, E> { ... }
}
```

### 15.2 `#[repr(C)]` 与内存布局兼容性

Rust 内核中凡是要与 C 结构体交互的类型，必须使用 `#[repr(C)]`：

```rust
// rust/kernel/sync/lock.rs:104
#[repr(C)]   // 保证内存布局与 C 中的对应结构体一致
#[pin_data]
pub struct Lock<T: ?Sized, B: Backend> {
    #[pin]
    state: Opaque<B::State>,  // 第一个字段 = C 锁结构体
    #[pin]
    _pin: PhantomPinned,
    #[pin]
    pub(crate) data: UnsafeCell<T>,
}
```

`#[repr(C)]` 保证：
1. 字段按声明顺序排列（C 规则）。
2. 对齐按 C ABI 规则（与内核 C 代码兼容）。
3. 没有 Rust 默认的字段重排优化。

这样，`Lock<(), B>` 的起始字节就是 `B::State`（C 锁），可以安全地将 `&Lock<(), B>` 转换为 `&B::State` 传给 C 函数。

### 15.3 `AlwaysRefCounted` trait：设备引用计数

设备对象在内核中通过引用计数管理生命周期，Rust 通过 `AlwaysRefCounted` trait 封装：

```rust
// rust/kernel/types.rs（AlwaysRefCounted 概念展示）
/// 实现此 trait 表示类型通过内核引用计数管理生命周期
pub unsafe trait AlwaysRefCounted {
    /// 增加引用计数
    fn inc_ref(&self);
    /// 减少引用计数，归零时释放
    unsafe fn dec_ref(obj: NonNull<Self>);
}
```

`ARef<T>` 是配合 `AlwaysRefCounted` 使用的智能指针，类似于 `Arc<T>` 但使用 C 内核的引用计数机制（`get_device()`/`put_device()` 等）：

```
ARef<Device> 生命周期：

  ARef::from(&device)       -> device.inc_ref() (get_device)
       |
       | 持有 ARef<Device>，可安全使用 &Device
       |
  drop(aref)                -> device.dec_ref() (put_device)
                            -> 若计数归零，device 被释放
```

---

## 16. Rust 内存管理抽象

### 16.1 分配器层次结构

内核提供三种内存分配器，每种都实现了 `Allocator` trait：

```
+--------------------------------------------------+
|              Allocator trait                     |
|  unsafe fn realloc(ptr, layout, old, flags, nid) |
|      -> Result<NonNull<[u8]>, AllocError>        |
+--------------------------------------------------+
           /            |            \
          /             |             \
+--------+------+ +-----+------+ +----+--------+
|   Kmalloc     | |  Vmalloc   | |  KVmalloc   |
|               | |            | |             |
| kmalloc/kfree | | vmalloc/   | | 先尝试      |
| 物理连续      | | vfree      | | Kmalloc     |
| 最大 ~4MB     | | 虚拟连续   | | 失败则用    |
| 适合小对象    | | 大对象     | | Vmalloc     |
+---------------+ +------------+ +-------------+

对应 C 函数：
Kmalloc  -> krealloc_node_align()
Vmalloc  -> vrealloc_node_align()
KVmalloc -> kvrealloc_node_align()
```

这三种分配器在 `rust/kernel/alloc/allocator.rs` 中实现，共用同一个 `ReallocFunc` 包装结构：

```rust
// rust/kernel/alloc/allocator.rs:54
struct ReallocFunc(
    unsafe extern "C" fn(
        *const c_void,  // 旧指针
        usize,          // 新大小
        c_ulong,        // 对齐
        u32,            // GFP 标志
        c_int,          // NUMA 节点
    ) -> *mut c_void,
);

impl ReallocFunc {
    const KREALLOC:  Self = Self(bindings::krealloc_node_align);
    const VREALLOC:  Self = Self(bindings::vrealloc_node_align);
    const KVREALLOC: Self = Self(bindings::kvrealloc_node_align);
}
```

### 16.2 GFP 标志的 Rust 表示

内核内存分配必须指定 GFP（Get Free Pages）标志，Rust 通过类型安全的 `Flags` 包装：

```
GFP 标志体系：

常用标志（rust/kernel/alloc/flags.rs）：
  GFP_KERNEL    - 普通内核分配，可睡眠，适合进程上下文
  GFP_ATOMIC    - 原子上下文，不可睡眠（中断处理器中使用）
  GFP_NOWAIT    - 不等待内存，立即返回失败
  GFP_NOFS      - 不允许触发文件系统操作（防止死锁）
  __GFP_ZERO    - 分配后清零
  __GFP_NOWARN  - 分配失败时不打印警告

使用示例：
  KBox::new(42_u64, GFP_KERNEL)?       // 进程上下文，可睡眠
  KBox::new(42_u64, GFP_ATOMIC)?       // 中断上下文，不可睡眠
  KBox::new_uninit(GFP_KERNEL | __GFP_NOWARN)?  // 失败时静默
```

### 16.3 `Box<T, A>` 实现解析

内核 `Box` 与标准库的差异体现在构造方式上（`rust/kernel/alloc/kbox.rs:81`）：

```rust
// rust/kernel/alloc/kbox.rs:81
#[repr(transparent)]  // 与 NonNull<T> 布局相同（优化 Option<Box<T>> 等）
pub struct Box<T: ?Sized, A: Allocator>(
    NonNull<T>,
    PhantomData<A>,   // 标记使用哪个分配器（影响 Drop 行为）
);

// 类型别名
pub type KBox<T>  = Box<T, Kmalloc>;   // kmalloc 分配
pub type VBox<T>  = Box<T, Vmalloc>;   // vmalloc 分配
pub type KVBox<T> = Box<T, KVmalloc>;  // kvmalloc 分配
```

`Drop` 时根据 `PhantomData<A>` 知道用哪个分配器释放，防止错误释放（如用 `kfree` 释放 `vmalloc` 分配的内存）。

**创建方式与 C 对比：**

```c
// C 语言
struct my_struct *p = kmalloc(sizeof(*p), GFP_KERNEL);
if (!p) return -ENOMEM;
p->value = 42;
// ... 使用 ...
kfree(p);
```

```rust
// Rust（自动管理，类型安全）
let p = KBox::new(MyStruct { value: 42 }, GFP_KERNEL)?;
// 直接使用，? 操作符处理分配失败
// ... 使用 ...
// p 离开作用域时自动调用 kfree
```

### 16.4 `Vec<T, A>`（KVec）：动态数组

`rust/kernel/alloc/kvec.rs` 实现了内核版动态数组，与标准 `Vec<T>` 类似但必须显式传递 GFP 标志：

```rust
// 使用示例（来自 rust/kernel/alloc/kvec.rs 文档）
let mut v = KVec::new();
v.push(1, GFP_KERNEL)?;    // 每次可能分配的操作都需要 GFP 标志
v.push(2, GFP_KERNEL)?;
assert_eq!(v, [1, 2]);

// kvec! 宏简化创建
let mut v = kernel::kvec![1, 2, 3]?;
v.push(4, GFP_KERNEL)?;
assert_eq!(v, [1, 2, 3, 4]);
```

类型别名系列：
```
Vec<T, Kmalloc>  = KVec<T>    （最常用）
Vec<T, Vmalloc>  = VVec<T>    （大数组）
Vec<T, KVmalloc> = KVVec<T>   （自动选择）
```

### 16.5 NUMA 感知分配

`Allocator::realloc` 接受 `NumaNode` 参数，支持 NUMA 感知分配：

```rust
// rust/kernel/alloc/mod.rs
pub struct NumaNode(i32);

impl NumaNode {
    pub const THIS_NODE: Self = Self(-1);  // NUMA_NO_NODE，分配到最近节点
}
```

默认情况下使用 `NUMA_NO_NODE`（让内核选择最优 NUMA 节点）。性能敏感的驱动可以指定特定节点。

---

## 17. 锁和同步原语深度分析

### 17.1 `Lock<T, B>` 泛型框架的完整实现

`rust/kernel/sync/lock.rs` 中 `Lock<T, B>` 的完整关键代码：

```rust
// rust/kernel/sync/lock.rs:100-200（关键部分）
#[repr(C)]
#[pin_data]
pub struct Lock<T: ?Sized, B: Backend> {
    #[pin]
    state: Opaque<B::State>,   // C 锁结构体
    #[pin]
    _pin: PhantomPinned,       // 防止移动
    #[pin]
    pub(crate) data: UnsafeCell<T>,  // 受保护数据
}

// Lock 本身可以跨线程发送（如果 T: Send）
unsafe impl<T: ?Sized + Send, B: Backend> Send for Lock<T, B> {}
// Lock 可以被多个线程共享（提供内部可变性）
unsafe impl<T: ?Sized + Send, B: Backend> Sync for Lock<T, B> {}

impl<T: ?Sized, B: Backend> Lock<T, B> {
    pub fn lock(&self) -> Guard<'_, T, B> {
        // SAFETY: 构造函数调用了 init，对象存在即证明已初始化
        let state = unsafe { B::lock(self.state.get()) };
        // SAFETY: 锁刚被获取
        unsafe { Guard::new(self, state) }
    }

    pub fn try_lock(&self) -> Option<Guard<'_, T, B>> {
        // SAFETY: 同上
        unsafe { B::try_lock(self.state.get()).map(|state| Guard::new(self, state)) }
    }
}
```

**Guard 的借用语义：**

```
Guard<'_, T, B> 的生命周期约束：

  Lock<T, B>
     |
     |.lock() 返回 Guard<'lock_lifetime, T, B>
     |
  Guard 持有对 Lock 的引用（生命周期 'lock_lifetime）
     |
     | Guard 存在期间：
     | - 可以通过 Deref 获取 &T（不可变访问）
     | - 可以通过 DerefMut 获取 &mut T（可变访问）
     | - 编译器保证 Lock 不会被 drop（借用规则）
     |
  Guard 被 drop：
     -> B::unlock() 自动调用
     -> T 的 &mut 引用失效
```

### 17.2 `Backend` trait 完整接口

```rust
// rust/kernel/sync/lock.rs:37
pub unsafe trait Backend {
    type State;       // C 锁类型（如 bindings::mutex）
    type GuardState;  // 持锁附加状态（如中断前的 flags）

    // 初始化锁（构造时调用一次）
    unsafe fn init(
        ptr: *mut Self::State,
        name: *const c_char,
        key: *mut bindings::lock_class_key,
    );

    // 获取锁（阻塞直到成功）
    #[must_use]
    unsafe fn lock(ptr: *mut Self::State) -> Self::GuardState;

    // 尝试获取锁（非阻塞）
    unsafe fn try_lock(ptr: *mut Self::State) -> Option<Self::GuardState>;

    // 释放锁
    unsafe fn unlock(ptr: *mut Self::State, guard_state: &Self::GuardState);

    // 重新获取锁（用于 CondVar::wait 内部）
    unsafe fn relock(ptr: *mut Self::State, guard_state: &mut Self::GuardState) {
        *guard_state = unsafe { Self::lock(ptr) };
    }

    // lockdep 断言（调试用）
    unsafe fn assert_is_held(ptr: *mut Self::State);
}
```

### 17.3 helpers/spinlock.c：解决内联函数问题

`bindgen` 无法为 C 内联函数（`static inline`）或复杂宏生成绑定，`rust/helpers/spinlock.c` 提供了 C 包装层：

```c
// rust/helpers/spinlock.c:5-38
__rust_helper void rust_helper___spin_lock_init(spinlock_t *lock,
                    const char *name,
                    struct lock_class_key *key)
{
#ifdef CONFIG_DEBUG_SPINLOCK
# if defined(CONFIG_PREEMPT_RT)
    __spin_lock_init(lock, name, key, false);
# else
    __raw_spin_lock_init(spinlock_check(lock), name, key, LD_WAIT_CONFIG);
# endif
#else
    spin_lock_init(lock);
#endif
}

__rust_helper void rust_helper_spin_lock(spinlock_t *lock)
{
    spin_lock(lock);  // 包装内联函数
}

__rust_helper void rust_helper_spin_unlock(spinlock_t *lock)
{
    spin_unlock(lock);
}

__rust_helper int rust_helper_spin_trylock(spinlock_t *lock)
{
    return spin_trylock(lock);
}

__rust_helper void rust_helper_spin_assert_is_held(spinlock_t *lock)
{
    lockdep_assert_held(lock);  // lockdep 集成
}
```

`__rust_helper` 宏将前缀去掉，bindgen 生成的 Rust 函数名与 C 函数名完全一致（`spin_lock`、`spin_unlock`等），保持 API 一致性。

### 17.4 `new_spinlock!` 与 `new_mutex!` 宏

这两个宏简化了带 lockdep 支持的锁初始化：

```rust
// rust/kernel/sync/lock/spinlock.rs:12
#[macro_export]
macro_rules! new_spinlock {
    ($inner:expr $(, $name:literal)? $(,)?) => {
        $crate::sync::SpinLock::new(
            $inner,
            $crate::optional_name!($($name)?),  // 使用给定名称或生成基于文件行号的名称
            $crate::static_lock_class!()        // 静态 lockdep 锁类
        )
    };
}
```

`static_lock_class!()` 宏在调用位置生成一个 `static LockClassKey`，对应 C 的 `DEFINE_SPINLOCK`，供 lockdep 追踪锁的使用模式（死锁检测）。

### 17.5 lockdep 集成

Rust 锁与 C 的 lockdep 工具完全集成：

```
Rust SpinLock / Mutex 使用 lockdep 的流程：

init() 时：
  bindings::__spin_lock_init(ptr, name, lock_class_key)
      -> lockdep 记录锁类（lock class），建立加锁顺序图

lock() 时：
  bindings::spin_lock(ptr)
      -> lockdep 检查：
         1. 该锁是否已被当前线程持有（检测自死锁）
         2. 当前线程持有的锁集合是否会导致死锁
         3. 记录到加锁依赖图

unlock() 时：
  bindings::spin_unlock(ptr)
      -> lockdep 更新持锁状态

assert_is_held() 时：
  lockdep_assert_held(ptr)
      -> 验证当前线程确实持有该锁（调试断言）
```

---

## 18. 设备驱动 Rust 框架

### 18.1 `Device` 类型与 `DeviceContext`

`rust/kernel/device.rs` 中的 `Device` 类型使用类型状态模式，通过泛型参数 `DeviceContext` 区分不同使用场景：

```
DeviceContext 状态机：

  Normal          - 普通引用，无额外约束
  Bound           - 驱动绑定期间的设备（保证驱动一直存在）
  Core            - 核心驱动回调中的设备
  CoreInternal    - 内部使用（不对外暴露）

Device<Normal>  = Device    (默认，最常用)
Device<Bound>   = 驱动 probe/remove 期间的设备
Device<Core>    = 内核核心操作期间的设备
```

这种设计防止了在错误的上下文中使用设备引用（例如，在驱动未绑定时尝试访问 `Device<Bound>` 特有的 API）。

### 18.2 Bus Device 实现模式

以 PCI 驱动为例，展示 Rust 驱动框架的典型模式：

```
PCI 驱动注册流程（rust/kernel/pci.rs）：

1. 定义设备 ID 表（pci_device_table! 宏）
2. 实现 pci::Driver trait
   - type IdInfo = ()  （或自定义数据类型）
   - fn probe(dev: &Device<Bound>, id: &IdInfo) -> Result<Self::Data>
   - fn remove(data: &Self::Data)
3. module_pci_driver! 宏注册驱动

```

```rust
// 典型 PCI 驱动骨架
kernel::pci_device_table!(
    MY_PCI_TABLE,
    MODULE_PCI_TABLE,
    <MyDriver as pci::Driver>::IdInfo,
    [
        (pci::DeviceId::new(VENDOR_ID, DEVICE_ID), ()),
    ]
);

struct MyDriver;

#[vtable]
impl pci::Driver for MyDriver {
    type Data = KBox<MyDriverData>;
    type IdInfo = ();

    fn probe(dev: &pci::Device<device::Bound>, _id: &()) -> Result<Self::Data> {
        dev_info!(dev, "Device probed!\n");
        let bar = dev.iomap_region(0, c"my-bar")?;
        Ok(KBox::new(MyDriverData { bar }, GFP_KERNEL)?)
    }
    // remove 默认实现：drop Data（RAII 清理）
}
```

### 18.3 `devres`：设备资源管理

`rust/kernel/devres.rs` 实现了与 C 侧 `devm_*` 函数等价的 Rust 资源管理：

```
devres 工作原理：

  Devres<T>
    |
    | 与 Device 绑定，在 Device 释放时自动释放
    |
    +-- 类似 C 的 devm_kmalloc（设备管理内存）
    +-- 类似 devm_iomap（设备管理 I/O 内存映射）
    +-- 类似 devm_request_irq（设备管理中断）
```

---

## 19. Misc Device 驱动框架详解

### 19.1 MiscDevice 抽象层设计

`rust/kernel/miscdevice.rs` 提供了完整的 Misc 字符设备驱动抽象，核心是 `MiscDevice` trait：

```
MiscDevice 调用链：

用户空间 open("/dev/my-device")
    |
    v
内核 VFS -> misc_open()（C 函数）
    |
    v
MiscdeviceVTable::<T>::open()（Rust extern "C" 函数）
    |
    v
T::open(file, misc_registration)（用户实现的 Rust 函数）
    |
    v (返回 T::Ptr)
raw_file->private_data = ptr.into_foreign()（存储 Rust 对象指针）
    |
    v
返回 0（成功）给 VFS
```

```
用户空间 ioctl(fd, cmd, arg)
    |
    v
内核 VFS -> vfs_ioctl()
    |
    v
MiscdeviceVTable::<T>::ioctl()（Rust extern "C" 函数）
    |
    v
T::Ptr::borrow(raw_file->private_data)（获取 Rust 对象借用）
    |
    v
T::ioctl(device, file, cmd, arg)（用户实现的 Rust 函数）
    |
    v
Ok(result) / Err(errno) 转换为 c_long 返回值
```

### 19.2 `MiscDevice` trait 完整接口

```rust
// rust/kernel/miscdevice.rs:113
#[vtable]
pub trait MiscDevice: Sized {
    // 关联的私有数据指针类型（必须是 ForeignOwnable + Send + Sync）
    type Ptr: ForeignOwnable + Send + Sync;

    // 设备打开（必须实现）
    fn open(_file: &File, _misc: &MiscDeviceRegistration<Self>) -> Result<Self::Ptr>;

    // 设备关闭（有默认实现：drop Self::Ptr）
    fn release(device: Self::Ptr, _file: &File) { drop(device); }

    // 以下为可选实现（使用 build_error! 作为默认实现，
    // 若未实现则函数指针为 NULL，内核处理为 EOPNOTSUPP）
    fn mmap(...) -> Result { build_error!(VTABLE_DEFAULT_ERROR) }
    fn read_iter(...) -> Result<usize> { build_error!(VTABLE_DEFAULT_ERROR) }
    fn write_iter(...) -> Result<usize> { build_error!(VTABLE_DEFAULT_ERROR) }
    fn ioctl(...) -> Result<isize> { build_error!(VTABLE_DEFAULT_ERROR) }
    fn show_fdinfo(...) { build_error!(VTABLE_DEFAULT_ERROR) }
}
```

`build_error!` 是一个编译期断言宏——如果某个方法被实现了但对应的 `HAS_*` 常量为 `false`，则编译报错；若未实现，对应函数指针填 `NULL`，内核自动返回 `EOPNOTSUPP`（不支持的操作）。

### 19.3 `MiscDeviceRegistration` 的 PinnedDrop

```rust
// rust/kernel/miscdevice.rs:104
#[pinned_drop]
impl<T> PinnedDrop for MiscDeviceRegistration<T> {
    fn drop(self: Pin<&mut Self>) {
        // SAFETY: 类型不变量保证 misc 设备已注册
        unsafe { bindings::misc_deregister(self.inner.get()) };
    }
}
```

`PinnedDrop` 是 `pin-init` crate 提供的特殊 Drop 变体，在类型被 pin 时使用。这确保了：
1. 注册和注销严格配对（RAII）。
2. 不可能忘记注销设备。
3. 注销只在真正释放时发生，不会提前。

---

## 20. 与 C 代码互操作：bindgen 与 FFI

### 20.1 bindgen 生成的绑定结构

bindgen 解析 `rust/bindings/bindings_helper.h`（该文件 include 了数百个内核头文件），生成 `bindings_generated.rs`：

```
bindings_helper.h 包含的头文件类别：

  核心类型：
    include/linux/types.h      -> u8, u16, u32, u64 等类型映射
    include/linux/kernel.h     -> 基础内核类型

  锁相关：
    include/linux/mutex.h      -> struct mutex
    include/linux/spinlock.h   -> spinlock_t（通过 helpers 包装）

  内存管理：
    include/linux/slab.h       -> kmalloc/kfree 等

  设备模型：
    include/linux/device.h     -> struct device
    include/linux/miscdevice.h -> struct miscdevice

  文件操作：
    include/linux/fs.h         -> struct file, struct inode
    include/linux/file.h       -> file_operations
```

生成的绑定示例：

```rust
// bindings_generated.rs（自动生成，不要手动修改）
#[repr(C)]
pub struct mutex {
    pub owner: atomic_long_t,
    pub wait_lock: raw_spinlock_t,
    pub wait_list: list_head,
    // ... (其他字段可能因内核配置而异)
}

pub unsafe extern "C" fn mutex_lock(lock: *mut mutex);
pub unsafe extern "C" fn mutex_unlock(lock: *mut mutex);
pub unsafe extern "C" fn __mutex_init(
    mutex: *mut mutex,
    name: *const c_char,
    key: *mut lock_class_key,
);
```

### 20.2 `ffi.rs`：C 基础类型映射

`rust/ffi.rs` 定义了 C 语言基础类型的 Rust 别名：

```rust
// rust/ffi.rs（概念性展示）
// 注意：内核不使用 core::ffi，而是自定义 ffi 模块以精确控制类型

pub type c_int    = i32;    // 几乎所有平台上 int = 32 位
pub type c_uint   = u32;
pub type c_long   = isize;  // 平台相关（32/64位）
pub type c_ulong  = usize;
pub type c_char   = u8;     // 内核中 char 为无符号
pub type c_void   = core::ffi::c_void;
pub type c_size_t = usize;
```

### 20.3 `extern "C"` 回调中的安全处理

当 Rust 函数需要作为 C 回调（如 `file_operations.read`）时，需要使用 `unsafe extern "C"` 并在内部安全处理：

```rust
// rust/kernel/miscdevice.rs:203（简化）
unsafe extern "C" fn open(inode: *mut bindings::inode,
                           raw_file: *mut bindings::file) -> c_int {
    // 1. 调用 C 的 generic_file_open（基础处理）
    let ret = unsafe { bindings::generic_file_open(inode, raw_file) };
    if ret != 0 { return ret; }

    // 2. 从 private_data 获取 MiscDeviceRegistration 指针
    let misc_ptr = unsafe { (*raw_file).private_data };
    let misc = unsafe { &*misc_ptr.cast::<MiscDeviceRegistration<T>>() };

    // 3. 构造安全的 File 引用
    let file = unsafe { File::from_raw_file(raw_file) };

    // 4. 调用 Rust 用户实现（安全代码）
    let ptr = match T::open(file, misc) {
        Ok(ptr) => ptr,
        Err(err) => return err.to_errno(),
    };

    // 5. 存储 Rust 对象到 private_data（跨越 FFI 边界）
    unsafe { (*raw_file).private_data = ptr.into_foreign() };

    0  // 成功
}
```

这段代码体现了 FFI 边界处理的标准模式：
- 所有 unsafe 操作有 SAFETY 注释说明。
- 尽早转换为安全 Rust 类型。
- 错误通过 `to_errno()` 转回 C 风格整数。
- 对象所有权通过 `into_foreign()` / `from_foreign()` 明确转移。

### 20.4 符号导出机制

`rust/exports.c` 将 Rust 符号通过 `EXPORT_SYMBOL_GPL` 导出给其他 C 模块使用：

```c
// rust/exports.c（概念性展示）
// Rust 符号通过 extern 声明引入 C 空间
extern void rust_fmt_argument(...);
EXPORT_SYMBOL_GPL(rust_fmt_argument);  // 导出给内核其他部分使用
```

反方向，Rust 代码通过 `#[export]` 属性标记需要导出的函数：

```rust
// rust/kernel/print.rs:23
#[export]  // 展开为 EXPORT_SYMBOL_GPL
unsafe extern "C" fn rust_fmt_argument(...) -> *mut c_char { ... }
```

---

## 21. `module!` 宏与模块生命周期

### 21.1 宏的完整展开结构

`rust/macros/module.rs` 中的 `module()` 函数生成完整的模块框架代码：

```rust
// 以 rust_minimal 为例，module! 宏展开的完整结构：

// 1. 模块名前缀（用于日志）
const __LOG_PREFIX: &[u8] = b"rust_minimal\0";

// 2. THIS_MODULE 静态变量
#[cfg(MODULE)]
static THIS_MODULE: ::kernel::ThisModule = unsafe {
    extern "C" { static __this_module: Opaque<bindings::module>; }
    ::kernel::ThisModule::from_ptr(__this_module.get())
};

// 3. 类型别名
type LocalModule = RustMinimal;

// 4. ModuleMetadata 实现
impl ::kernel::ModuleMetadata for RustMinimal {
    const NAME: &'static CStr = c"rust_minimal";
}

// 5. 模块初始化/退出代码（双重嵌套 mod 隐藏实现细节）
#[doc(hidden)]
mod __module_init {
    mod __module_init {
        // Rust 模块标记
        #[cfg(MODULE)]
        #[used(compiler)]
        static __IS_RUST_MODULE: () = ();

        // 模块实例存储（MaybeUninit 避免在未初始化时 drop）
        static mut __MOD: MaybeUninit<LocalModule> = MaybeUninit::uninit();

        // 可加载模块入口
        #[cfg(MODULE)]
        #[no_mangle]
        #[link_section = ".init.text"]
        pub unsafe extern "C" fn init_module() -> c_int {
            unsafe { __init() }
        }

        #[cfg(MODULE)]
        #[no_mangle]
        #[link_section = ".exit.text"]
        pub extern "C" fn cleanup_module() {
            unsafe { __exit() }
        }

        // 核心初始化逻辑
        unsafe fn __init() -> c_int {
            let initer = <LocalModule as InPlaceModule>::init(&THIS_MODULE);
            match unsafe { initer.__pinned_init(__MOD.as_mut_ptr()) } {
                Ok(_) => 0,
                Err(e) => e.to_errno(),
            }
        }

        // 核心退出逻辑
        unsafe fn __exit() {
            unsafe { __MOD.assume_init_drop() };  // 调用 Drop::drop
        }

        // modinfo 字符串（放入 .modinfo 段）
        #[cfg(MODULE)]
        #[link_section = ".modinfo"]
        #[used(compiler)]
        static __RUST_MINIMAL_0: [u8; N] = *b"license=GPL\0";
        // ... 其他 modinfo 字符串
    }
}

// 6. 模块参数（放入 __param 段）
mod module_parameters {
    pub(crate) static test_parameter: ModuleParamAccess<i64> = ...;
    #[link_section = "__param"]
    static __rust_minimal_test_parameter_struct: KernelParam = ...;
}
```

### 21.2 内置模块的 initcall 机制

当 `CONFIG_RUST_MINIMAL=y`（内置而非模块）时，使用不同的入口机制：

```rust
// rust/macros/module.rs:587-596
// 对于支持 PC 相对 32 位重定位的架构（如 x86_64、arm64）
#[cfg(not(MODULE))]
#[cfg(CONFIG_HAVE_ARCH_PREL32_RELOCATIONS)]
::core::arch::global_asm!(r#"
    .section ".initcall6.init", "a"
    __rust_minimal_initcall:
        .long __rust_minimal_init - .    <- PC 相对偏移（节省空间）
    .previous
"#);

// 对于不支持 PC 相对重定位的架构
#[cfg(not(MODULE))]
#[cfg(not(CONFIG_HAVE_ARCH_PREL32_RELOCATIONS))]
#[link_section = ".initcall6.init"]
#[used(compiler)]
pub static __rust_minimal_initcall: extern "C" fn() -> c_int
    = __rust_minimal_init;
```

`.initcall6.init` 对应 `device_initcall()` 优先级（级别 6），在内核启动序列中的设备初始化阶段调用。

---

## 22. pin-init 框架：内核原地初始化

### 22.1 为什么需要原地初始化

内核中许多结构体包含的 C 数据结构不能移动，例如：
- `struct mutex`：内部含有 `wait_list`（链表），链表节点包含自引用指针。
- `spinlock_t`：lockdep 追踪锁的地址，移动后地址改变会破坏 lockdep 状态。
- `struct list_head`：链表头节点包含指向自身的指针。

标准 Rust 中 `Box::new(x)` 先在栈上创建 `x`，再移动到堆上。对于上述类型，这种移动是危险的。

`pin-init` 框架提供**原地初始化**——直接在最终位置（如堆内存）初始化，不发生移动：

```
标准 Rust Box::new(x) 流程：

  栈: ┌──────────┐
      │  Value x │  <- 先在栈上初始化
      └────┬─────┘
           │ move（复制字节）
           v
  堆: ┌──────────┐
      │  Value x │  <- 再移动到堆
      └──────────┘

  问题：如果 x 含自引用，移动后旧指针失效！

pin-init 原地初始化流程：

  堆: ┌──────────┐
      │ 未初始化 │  <- 先分配内存
      └────┬─────┘
           │ 在原地初始化（不移动）
           v
  堆: ┌──────────┐
      │  Value x │  <- 直接在堆上初始化完毕
      └──────────┘

  Pin<Box<x>> -> 编译器保证 x 不会再被移动
```

### 22.2 `pin_init!` 宏语法

```rust
// 使用 pin_init! 创建原地初始化器
let init = pin_init!(Example {
    // 普通字段用 = 赋值
    c: 10,
    // pin 字段用 <- 表示需要原地初始化
    d <- new_mutex!(Inner { a: 20, b: 30 }),
    e <- new_condvar!(),
});

// 实际分配并初始化
let boxed = KBox::pin_init(init, GFP_KERNEL)?;
```

`<-` 语法表示该字段的初始化器返回 `impl PinInit<FieldType>`，框架会在分配的内存中原地执行初始化。

### 22.3 `PinInit<T, E>` trait

```rust
// pin-init crate（rust/pin-init/src/lib.rs 概念性展示）
pub unsafe trait PinInit<T: ?Sized, E = core::convert::Infallible> {
    /// 在 slot 指向的内存中原地初始化 T
    /// 成功时 slot 中包含有效的 T，失败时内存保持未初始化
    unsafe fn __pinned_init(self, slot: *mut T) -> Result<(), E>;
}
```

`try_pin_init!` 是可失败版本，用于需要处理初始化错误的场景（如内存分配失败）：

```rust
// rust/kernel/miscdevice.rs:72
pub fn register(opts: MiscDeviceOptions) -> impl PinInit<Self, Error> {
    try_pin_init!(Self {
        inner <- Opaque::try_ffi_init(move |slot| {
            unsafe { slot.write(opts.into_raw::<T>()) };
            // to_result 将 C 的整数返回值转为 Rust Result
            to_result(unsafe { bindings::misc_register(slot) })
        }),
        _t: PhantomData,
    })
}
```

### 22.4 `#[pin_data]` 与 `#[pin]` 属性

```rust
// #[pin_data] 为结构体生成原地初始化支持
#[pin_data]
struct Example {
    c: u32,           // 普通字段，可以移动
    #[pin]
    d: Mutex<Inner>,  // pin 字段，必须原地初始化，不可移动
    #[pin]
    e: CondVar,       // 同上
}
```

`#[pin_data]` 过程宏在展开时：
1. 为结构体生成 `__pin_data` 辅助类型。
2. 为每个 `#[pin]` 字段生成只在原地初始化场景中使用的投影方法。
3. 为普通字段生成普通的赋值方法。

---

## 23. 用户空间交互：uaccess 抽象

### 23.1 `UserSlice`：安全的用户空间内存访问

`rust/kernel/uaccess.rs` 提供了安全的用户空间内存访问接口，防止 TOCTOU 漏洞：

```
UserSlice 的安全设计：

  UserSlice::new(user_ptr, size)
       |
       | 消费 UserSlice，生成 reader 或 writer（不能同时有两个）
       |
  +----+----+
  |         |
  v         v
UserSlice  UserSlice
Reader     Writer
  |         |
  | 每次读写后位置自动前进（防止重复读同一位置）
  |
  | 失败时返回 EFAULT（地址无效或未映射）
```

### 23.2 `UserPtr` 类型

```rust
// rust/kernel/uaccess.rs:22
#[repr(transparent)]
#[derive(Copy, Clone)]
pub struct UserPtr(*mut c_void);
```

`UserPtr` 是对用户空间指针的类型包装，等价于 C 中的 `__user` 标注。Rust 类型系统强制开发者通过 `UserSlice` API 访问用户内存，而不是直接解引用指针（直接解引用是 `unsafe` 的，且违反内核规范）。

### 23.3 读写操作

```rust
// rust/kernel/miscdevice.rs（rust_misc_device.rs 中的使用）
fn set_value(&self, mut reader: UserSliceReader) -> Result<isize> {
    // 从用户空间读取 i32，自动处理 EFAULT
    let new_value = reader.read::<i32>()?;
    let mut guard = self.inner.lock();
    guard.value = new_value;
    Ok(0)
}

fn get_value(&self, mut writer: UserSliceWriter) -> Result<isize> {
    let guard = self.inner.lock();
    let value = guard.value;
    drop(guard);  // 释放锁后再写用户空间（最小化持锁时间）
    // 向用户空间写入 i32
    writer.write::<i32>(&value)?;
    Ok(0)
}
```

`read::<T>()` / `write::<T>()` 会调用底层的 `copy_from_user` / `copy_to_user`，并自动处理：
- 地址验证（是否在用户空间范围内）
- 页面错误（自动触发缺页处理）
- 失败时返回 `EFAULT`

---

## 24. 工作队列（Workqueue）Rust 抽象

### 24.1 工作队列核心概念

`rust/kernel/workqueue.rs` 提供了内核工作队列的 Rust 安全封装。工作队列允许在进程上下文中异步执行任务（从中断上下文延迟处理耗时操作）：

```
工作队列数据流：

  中断处理器 / 其他上下文
       |
       | enqueue(arc_item)    <- 将工作项入队
       v
  +------------------+
  |   系统工作队列   |        <- system_wq / system_highpri_wq 等
  |  (内核线程池)    |
  +------------------+
       |
       | 工作线程调度
       v
  WorkItem::run(this: Arc<MyStruct>)  <- 在进程上下文中执行
```

### 24.2 `Work<T, ID>` 结构体与泛型 ID

工作队列使用 `ID` const 泛型参数支持同一结构体中的多个工作项：

```rust
// rust/kernel/workqueue.rs（文档示例）
#[pin_data]
struct MyStruct {
    value_1: i32,
    value_2: i32,
    #[pin]
    work_1: Work<MyStruct, 1>,  // ID=1：第一个工作项
    #[pin]
    work_2: Work<MyStruct, 2>,  // ID=2：第二个工作项
}

impl_has_work! {
    impl HasWork<Self, 1> for MyStruct { self.work_1 }
    impl HasWork<Self, 2> for MyStruct { self.work_2 }
}
```

这种设计解决了 C 中通过 `container_of` 宏从 `work_struct *` 还原外层结构体指针的问题——在 Rust 中，通过泛型 ID 在编译期确定偏移量，安全性得到保证。

### 24.3 `WorkItem` trait

```rust
// rust/kernel/workqueue.rs（WorkItem trait）
pub trait WorkItem {
    /// 拥有该工作项的指针类型（通常是 Arc<Self>）
    type Pointer: WorkItemPointer<Self>;

    /// 工作项的执行函数（在工作队列线程中调用）
    fn run(this: Self::Pointer);
}

// 使用系统工作队列
fn schedule_work(item: Arc<MyStruct>) {
    let _ = workqueue::system().enqueue(item);
    // item 的所有权转移给工作队列
    // 工作完成后，Arc 引用计数减少
}
```

---

## 25. 条件变量（CondVar）与等待队列

### 25.1 `CondVar` 的实现

`rust/kernel/sync/condvar.rs` 封装了内核的 `wait_queue_head`：

```rust
// rust/kernel/sync/condvar.rs:82
#[pin_data]
pub struct CondVar {
    #[pin]
    pub(crate) wait_queue_head: Opaque<bindings::wait_queue_head>,
    #[pin]
    _pin: PhantomPinned,  // wait_queue_head 含自引用，不可移动
}
```

`CondVar` 包含 `PhantomPinned` 的原因：内核 `wait_queue_head` 内部的 `list_head` 含有指向自身的指针（当没有等待者时，`next = prev = &head`），移动后该指针失效，因此必须 pin。

### 25.2 等待与通知

```rust
// rust/kernel/sync/condvar.rs（wait/notify 接口）

// 等待：原子地释放锁并等待通知
// 类似 C 的 wait_event(wq, condition)
pub fn wait<T: ?Sized, B: Backend>(&self, guard: &mut Guard<'_, T, B>) {
    // 等待直到被 notify_one/notify_all 唤醒，或收到信号
    self.wait_internal(TASK_INTERRUPTIBLE, guard, MAX_SCHEDULE_TIMEOUT);
}

// 等待（不可中断版本）
pub fn wait_uninterruptible<T: ?Sized, B: Backend>(
    &self, guard: &mut Guard<'_, T, B>
) {
    self.wait_internal(TASK_UNINTERRUPTIBLE, guard, MAX_SCHEDULE_TIMEOUT);
}

// 通知单个等待者
pub fn notify_one(&self) {
    // SAFETY: wait_queue_head 已在 new() 中初始化
    unsafe { bindings::wake_up(self.wait_queue_head.get()) };
}

// 通知所有等待者
pub fn notify_all(&self) {
    unsafe { bindings::wake_up_all(self.wait_queue_head.get()) };
}
```

### 25.3 典型使用模式

```rust
// 经典生产者-消费者模式（来自 condvar.rs 文档）
#[pin_data]
pub struct SharedQueue {
    #[pin]
    items: Mutex<KVec<u32>>,
    #[pin]
    not_empty: CondVar,
}

fn consumer(q: &SharedQueue) -> u32 {
    let mut guard = q.items.lock();
    // 等待队列非空
    while guard.is_empty() {
        q.not_empty.wait(&mut guard);
        // wait() 内部：
        // 1. 将当前任务加入等待队列
        // 2. 释放 guard（unlock mutex）
        // 3. 睡眠，让出 CPU
        // 4. 被唤醒后重新获取 mutex
        // 5. 重新检查条件（while 循环处理虚假唤醒）
    }
    guard.pop().unwrap()
}

fn producer(q: &SharedQueue, item: u32) -> Result {
    q.items.lock().push(item, GFP_KERNEL)?;
    q.not_empty.notify_one();  // 唤醒一个消费者
    Ok(())
}
```

---

## 26. ForeignOwnable trait：跨语言所有权转移

### 26.1 设计动机

当 Rust 对象需要存储在 C 结构体中（如 `file->private_data`），需要将所有权"越过" FFI 边界传递：

```
ForeignOwnable 的所有权转移模型：

  Rust 拥有对象
  Pin<KBox<RustMiscDevice>>
       |
       | into_foreign() -> 将所有权转为原始指针
       v
  *mut c_void  <- 可以安全存储在 C 结构体中
  file->private_data = ptr

  ... C 代码持有指针，不访问对象内容 ...

  从 C 取回对象
  ptr = file->private_data
       |
       | from_foreign(ptr) -> 恢复 Rust 所有权
       v
  Pin<KBox<RustMiscDevice>>  <- Rust 重新拥有，Drop 可以正常运行
       |
       | drop(ptr) -> 析构函数运行，释放内存
```

### 26.2 `ForeignOwnable` 的安全保证

```rust
// rust/kernel/types.rs:27
pub unsafe trait ForeignOwnable: Sized {
    // 对齐要求（防止地址低位被用于标记位时冲突）
    const FOREIGN_ALIGN: usize;

    // 借用类型（持有原始指针时的借用方式）
    type Borrowed<'a>;
    type BorrowedMut<'a>;

    // 所有权转出（Rust -> C）
    fn into_foreign(self) -> *mut c_void;

    // 所有权转回（C -> Rust，必须与 into_foreign 配对）
    unsafe fn from_foreign(ptr: *mut c_void) -> Self;

    // 借用（不获取所有权，仅临时访问）
    unsafe fn borrow<'a>(ptr: *mut c_void) -> Self::Borrowed<'a>;
    unsafe fn borrow_mut<'a>(ptr: *mut c_void) -> Self::BorrowedMut<'a>;
}
```

标准实现：
- `Pin<KBox<T>>` 实现 `ForeignOwnable`：`into_foreign` 将 `KBox` 泄漏为原始指针，`from_foreign` 重建 `KBox`（恢复 Drop 职责）。
- `Arc<T>` 实现 `ForeignOwnable`：`into_foreign` 通过 `Arc::into_raw`，`from_foreign` 通过 `Arc::from_raw`。

---

## 27. ScopeGuard：通用 RAII 清理工具

### 27.1 设计与用途

`rust/kernel/types.rs` 中的 `ScopeGuard<T, F>` 是一个通用 RAII 工具，类似于 C++ 的 `BOOST_SCOPE_EXIT` 或 Go 的 `defer`：

```rust
// rust/kernel/types.rs:220
pub struct ScopeGuard<T, F: FnOnce(T)>(Option<(T, F)>);
```

典型用途：在复杂初始化过程中，确保部分失败时已完成的操作能够回滚：

```rust
// 使用 ScopeGuard 实现"成功才不回滚"的模式
fn complex_init() -> Result<SomeResource> {
    let res1 = allocate_resource_1()?;

    // 如果后续失败，自动释放 res1
    let _guard = ScopeGuard::new(|| release_resource_1(&res1));

    let res2 = allocate_resource_2()?;  // 若失败，guard 释放 res1

    // 成功！取消 guard 的清理
    _guard.dismiss();
    Ok(SomeResource { res1, res2 })
}
```

### 27.2 `ScopeGuard::dismiss`

```rust
// rust/kernel/types.rs:230
impl<T, F: FnOnce(T)> ScopeGuard<T, F> {
    pub fn dismiss(mut self) -> T {
        // 取出数据，不运行清理函数
        self.0.take().unwrap().0
    }
}

impl<T, F: FnOnce(T)> Drop for ScopeGuard<T, F> {
    fn drop(&mut self) {
        // 如果未 dismiss，运行清理函数
        if let Some((data, cleanup)) = self.0.take() {
            cleanup(data)
        }
    }
}
```

---

## 28. 完整示例驱动分析：rust_misc_device

### 28.1 驱动结构概览

`samples/rust/rust_misc_device.rs` 是一个功能完整的字符设备驱动示例，展示了内核 Rust 驱动的最佳实践：

```
rust_misc_device 结构层次：

RustMiscDeviceModule (InPlaceModule)
    |
    +-- _miscdev: MiscDeviceRegistration<RustMiscDevice>
            |
            | 每次 open 创建一个 RustMiscDevice 实例
            v
    RustMiscDevice (MiscDevice)
        |
        +-- inner: Mutex<Inner>  <- pin，保护共享状态
        |     +-- value: i32
        |     +-- buffer: KVVec<u8>
        |
        +-- dev: ARef<Device>    <- 设备引用（引用计数）
```

### 28.2 模块初始化

```rust
// samples/rust/rust_misc_device.rs:128
impl kernel::InPlaceModule for RustMiscDeviceModule {
    fn init(_module: &'static ThisModule) -> impl PinInit<Self, Error> {
        pr_info!("Initialising Rust Misc Device Sample\n");

        let options = MiscDeviceOptions {
            name: c"rust-misc-device",  // 设备名称（/dev/rust-misc-device）
        };

        // try_pin_init! 将 MiscDeviceRegistration::register 的初始化器
        // 组合为 Self 的初始化器
        try_pin_init!(Self {
            _miscdev <- MiscDeviceRegistration::register(options),
        })
    }
}
```

`InPlaceModule` 而非 `Module` 的选择是因为 `MiscDeviceRegistration` 包含 `Opaque<miscdevice>`，需要 pin 保证地址稳定（`misc_register` 后内核持有指针）。

### 28.3 设备打开（open）

```rust
// samples/rust/rust_misc_device.rs:158
fn open(_file: &File, misc: &MiscDeviceRegistration<Self>) -> Result<Pin<KBox<Self>>> {
    let dev = ARef::from(misc.device());  // 获取设备引用（增加引用计数）

    dev_info!(dev, "Opening Rust Misc Device Sample\n");

    // 原地初始化 RustMiscDevice，包含 Mutex（必须 pin）
    KBox::try_pin_init(
        try_pin_init! {
            RustMiscDevice {
                inner <- new_mutex!(Inner {
                    value: 0_i32,
                    buffer: KVVec::new(),
                }),
                dev: dev,
            }
        },
        GFP_KERNEL,
    )
}
```

每个 `open` 调用创建独立的 `RustMiscDevice` 实例，实现文件级别的状态隔离（不同进程打开同一设备各自独立）。

### 28.4 ioctl 处理

```rust
// samples/rust/rust_misc_device.rs:204
fn ioctl(me: Pin<&RustMiscDevice>, _file: &File, cmd: u32, arg: usize) -> Result<isize> {
    dev_info!(me.dev, "IOCTLing Rust Misc Device Sample\n");

    let arg = UserPtr::from_addr(arg);  // 将 usize 转为类型安全的用户指针
    let size = _IOC_SIZE(cmd);          // 从 ioctl 命令字提取参数大小

    match cmd {
        RUST_MISC_DEV_GET_VALUE =>
            me.get_value(UserSlice::new(arg, size).writer())?,
        RUST_MISC_DEV_SET_VALUE =>
            me.set_value(UserSlice::new(arg, size).reader())?,
        RUST_MISC_DEV_HELLO =>
            me.hello()?,
        _ => {
            dev_err!(me.dev, "-> IOCTL not recognised: {}\n", cmd);
            return Err(ENOTTY);  // 不支持的命令返回 ENOTTY
        }
    };

    Ok(0)
}
```

### 28.5 读写操作

```rust
// samples/rust/rust_misc_device.rs:177
fn read_iter(mut kiocb: Kiocb<'_, Self::Ptr>, iov: &mut IovIterDest<'_>) -> Result<usize> {
    let me = kiocb.file();
    dev_info!(me.dev, "Reading from Rust Misc Device Sample\n");

    let inner = me.inner.lock();
    // simple_read_from_buffer 考虑文件位置（ki_pos），类似 C 的同名函数
    let read = iov.simple_read_from_buffer(kiocb.ki_pos_mut(), &inner.buffer)?;
    Ok(read)
}

fn write_iter(mut kiocb: Kiocb<'_, Self::Ptr>, iov: &mut IovIterSource<'_>) -> Result<usize> {
    let me = kiocb.file();
    dev_info!(me.dev, "Writing to Rust Misc Device Sample\n");

    let mut inner = me.inner.lock();
    inner.buffer.clear();  // 覆盖写（类似文件截断后写入）
    // copy_from_iter_vec 从用户 iov 读取数据到内核 KVVec
    let len = iov.copy_from_iter_vec(&mut inner.buffer, GFP_KERNEL)?;
    *kiocb.ki_pos_mut() = 0;  // 重置位置，下次 read 从头读
    Ok(len)
}
```

### 28.6 设备关闭（PinnedDrop）

```rust
// samples/rust/rust_misc_device.rs:226
#[pinned_drop]
impl PinnedDrop for RustMiscDevice {
    fn drop(self: Pin<&mut Self>) {
        dev_info!(self.dev, "Exiting the Rust Misc Device Sample\n");
        // inner（Mutex<Inner>）自动 drop：
        //   - KVVec<u8> 的内存自动释放（kvfree）
        // dev（ARef<Device>）自动 drop：
        //   - put_device() 减少设备引用计数
    }
}
```

`PinnedDrop` 而非普通 `Drop` 的原因：`RustMiscDevice` 包含 `#[pin]` 的 `Mutex<Inner>`，只能在 pin 上下文中 drop。

---

## 29. 内核 Rust 测试框架（KUnit）

### 29.1 KUnit 在 Rust 中的集成

KUnit 是内核原生的单元测试框架，Rust 通过 `kunit_tests!` 宏提供集成：

```rust
// rust/kernel/alloc/allocator.rs:254
#[macros::kunit_tests(rust_allocator)]
mod tests {
    use super::*;
    use core::mem::MaybeUninit;
    use kernel::prelude::*;

    #[test]
    fn test_alignment() -> Result {
        const TEST_SIZE: usize = 1024;

        // 测试 Kmalloc 对齐
        #[repr(align(128))]
        struct Blob([u8; TEST_SIZE]);

        let ta = TestAlign::<Blob, Kmalloc>::new()?;
        assert!(ta.is_aligned_to(128));  // 断言对齐正确

        // 测试 Vmalloc 对齐
        let ta = TestAlign::<Blob, Vmalloc>::new()?;
        assert!(ta.is_aligned_to(128));

        Ok(())
    }
}
```

### 29.2 文档测试（doc tests）

Rust 的文档注释中的代码示例（`///` 中的 ` ```rust `）可以作为测试运行：

```rust
// rust/kernel/sync/arc.rs:52（文档测试示例）
/// ```
/// use kernel::sync::Arc;
///
/// // 创建引用计数对象
/// let obj = Arc::new(Example { a: 10, b: 20 }, GFP_KERNEL)?;
///
/// // 克隆获取新指针
/// let cloned = obj.clone();
///
/// // 验证两者指向同一对象
/// assert!(core::ptr::eq(&*obj, &*cloned));
///
/// // 丢弃 obj，cloned 仍有效
/// drop(obj);
/// assert_eq!(cloned.a, 10);
/// # Ok::<(), Error>(())
/// ```
```

文档测试在 `rustdoc --test` 模式下执行，确保文档代码与实现保持同步。

### 29.3 KUnit 测试的执行

通过内核配置 `CONFIG_KUNIT=y` 和 `CONFIG_RUST_KERNEL_DOCTESTS` 启用测试，在内核启动时或通过 debugfs 按需运行：

```
测试执行流程：

  CONFIG_KUNIT=y + CONFIG_RUST_KERNEL_DOCTESTS=y
       |
       v
  kunit_test_suite 注册（编译进内核）
       |
       v
  内核启动 -> kunit_run_all_tests()
       |       OR
       v
  echo "1" > /sys/kernel/debug/kunit/run  （运行时触发）
       |
       v
  测试结果：PASSED / FAILED 打印到内核日志
```

---

## 30. 综合架构图与总结

### 30.1 内核 Rust 完整技术栈

```
+=============================================================+
|                   Linux 内核 Rust 技术栈                    |
+=============================================================+

  [工具链层]
  +----------------------------------------------------------+
  | rustc (特定最低版本)  bindgen  rust-src  proc-macro 工具 |
  +----------------------------------------------------------+

  [构建层]
  +----------------------------------------------------------+
  | rust/Makefile:                                           |
  |   C headers -> bindgen -> bindings_generated.rs          |
  |   rustc (--no-std, --crate-type rlib) -> *.o             |
  |   Kbuild 集成：CONFIG_RUST 控制整体开关                  |
  +----------------------------------------------------------+

  [FFI 层]
  +--------------------+  +------------------+  +-----------+
  | rust/bindings/     |  | rust/helpers/    |  | rust/ffi/ |
  | 自动生成 C API 绑定 |  | 内联函数 C 包装  |  | 基础 C 类型|
  +--------------------+  +------------------+  +-----------+

  [核心抽象层]  rust/kernel/ (~28k 行)
  +----------------------------------------------------------+
  |  内存:  KBox<T>  KVec<T>  Arc<T>  Kmalloc  Vmalloc     |
  |  同步:  Mutex<T>  SpinLock<T>  CondVar  Completion      |
  |  错误:  Error  Result  errno 常量  to_result/from_result |
  |  类型:  Opaque<T>  ForeignOwnable  ScopeGuard  ARef<T>  |
  |  设备:  Device<Ctx>  DeviceContext  devres               |
  |  驱动:  pci::Driver  platform::Driver  i2c  usb          |
  |  字符:  MiscDevice  MiscDeviceRegistration               |
  |  文件:  File  Kiocb  uaccess                             |
  |  数据:  RBTree  LinkedList  XArray  MapleTree            |
  |  时间:  Jiffies  CondVar timeout                         |
  |  异步:  workqueue::WorkItem  Work<T,ID>                  |
  +----------------------------------------------------------+

  [宏层]  rust/macros/ + pin-init/
  +----------------------------------------------------------+
  |  module!     -> 生成 init_module/cleanup_module 框架     |
  |  #[vtable]   -> 生成 C vtable 兼容的 HAS_* 常量          |
  |  pin_init!   -> 原地初始化语法糖                         |
  |  new_mutex!  -> 带 lockdep 的锁初始化                    |
  |  kunit_tests! -> 内核单元测试                            |
  +----------------------------------------------------------+

  [驱动层]  samples/rust/ + drivers/**/*.rs
  +----------------------------------------------------------+
  |  rust_minimal         <- 最小模块示例                    |
  |  rust_misc_device     <- 字符设备完整示例                |
  |  rust_driver_pci/i2c/usb/platform <- 各总线驱动示例     |
  |  nova-core + nova     <- 真实 NVIDIA GPU 驱动            |
  |  drm/tyr/             <- 新一代 GPU 驱动框架             |
  |  drm_panic_qr.rs      <- 纯安全 Rust，QR 码生成          |
  +----------------------------------------------------------+
```

### 30.2 核心设计原则总结

**原则一：安全边界明确**

所有 `unsafe` 操作集中在 `rust/kernel/` 的抽象层内，配有 `// SAFETY:` 注释。驱动代码应该是 100% 安全 Rust（除非有特殊需要）。

**原则二：零成本抽象**

- `Lock<T, B>` 的泛型参数在编译期单态化，与手写 C 代码等价。
- `ForeignOwnable` 的 `into_foreign`/`from_foreign` 在大多数情况下被优化掉。
- `ScopeGuard`、`Guard` 等 RAII 类型在优化后不产生运行时开销。

**原则三：GFP 标志显式化**

所有内存分配操作都需要显式传递 `GFP_*` 标志，防止在不可睡眠上下文中使用 `GFP_KERNEL`。

**原则四：Pin 语义保护不可移动类型**

包含 C 自引用结构体的 Rust 类型必须使用 `Pin<T>` 包装，`pin-init` 框架确保原地初始化，`PhantomPinned` 标记不可移动。

**原则五：RAII 资源管理**

通过 `Drop` trait 自动释放所有资源：锁解锁、内存释放、设备注销、引用计数减少等。不需要 `goto err_cleanup` 模式。

### 30.3 Rust vs C 内核代码对比矩阵

```
功能                  | C 内核代码           | Rust 内核代码
----------------------|---------------------|---------------------------
内存分配              | kmalloc + 手动 kfree | KBox::new() + 自动 Drop
动态数组              | 手动管理 + 扩容      | KVec<T> + push(GFP_KERNEL)
引用计数              | kref + 手动 get/put  | Arc<T> + 自动 Clone/Drop
互斥锁                | mutex_lock + 手动解锁| Mutex<T>.lock() + RAII Guard
自旋锁                | spin_lock + 手动解锁 | SpinLock<T>.lock() + RAII
错误处理              | goto + errno         | ? 操作符 + Result<T>
回调注册              | 手动 vtable 结构体   | #[vtable] trait
设备注销              | 手动 unregister      | MiscDeviceRegistration Drop
用户空间访问          | copy_from/to_user    | UserSlice reader/writer
NULL 检查             | if (!ptr) return ERR | Option<NonNull<T>>
数据竞争防护          | 无静态保证           | Send/Sync + 借用检查
```

### 30.4 关键文件索引

| 功能领域     | 关键文件路径                                         |
|------------|-----------------------------------------------------|
| 构建系统     | `rust/Makefile`                                     |
| 绑定生成     | `rust/bindings/bindings_helper.h`                   |
| C 包装函数   | `rust/helpers/spinlock.c`, `rust/helpers/mutex.c`   |
| 模块 trait   | `rust/kernel/lib.rs:178`                            |
| 错误处理     | `rust/kernel/error.rs`                              |
| 锁框架       | `rust/kernel/sync/lock.rs`                          |
| Mutex        | `rust/kernel/sync/lock/mutex.rs`                    |
| SpinLock     | `rust/kernel/sync/lock/spinlock.rs`                 |
| CondVar      | `rust/kernel/sync/condvar.rs`                       |
| Arc<T>       | `rust/kernel/sync/arc.rs`                           |
| 内存分配     | `rust/kernel/alloc/allocator.rs`                    |
| Box<T,A>     | `rust/kernel/alloc/kbox.rs`                         |
| Vec<T,A>     | `rust/kernel/alloc/kvec.rs`                         |
| 设备模型     | `rust/kernel/device.rs`                             |
| Misc设备     | `rust/kernel/miscdevice.rs`                         |
| 用户空间     | `rust/kernel/uaccess.rs`                            |
| 工作队列     | `rust/kernel/workqueue.rs`                          |
| module! 宏   | `rust/macros/module.rs`                             |
| vtable 宏    | `rust/macros/vtable.rs`                             |
| pin-init     | `rust/pin-init/src/lib.rs`                          |
| 最小示例     | `samples/rust/rust_minimal.rs`                      |
| 完整示例     | `samples/rust/rust_misc_device.rs`                  |
| Nova 驱动    | `drivers/gpu/nova-core/driver.rs`                   |

---

## 综合架构图

```
+========================================================+
|                   内核 Rust 生态全景                   |
+========================================================+

  配置层
  +---------------------+
  | Kconfig             |
  | CONFIG_RUST=y       |
  | CONFIG_RUST_*       |
  +---------------------+
           |
           v
  构建层
  +------------------------------------------------+
  |  rust/Makefile                                 |
  |                                                |
  |  C headers --> bindgen --> *_generated.rs      |
  |                                                |
  |  rustc (--sysroot=/dev/null, --crate-type rlib)|
  |  --> core.o, bindings.o, kernel.o, ...         |
  +------------------------------------------------+
           |
           v
  抽象层
  +-------------------------------+
  |  rust/kernel/  (~28k 行)      |
  |                               |
  |  error    alloc   sync        |
  |  device   driver  pci         |
  |  i2c      usb     drm         |
  |  fs       net     workqueue   |
  +-------------------------------+
           |  Safe API
           v
  驱动层
  +----------------------------------------------+
  |  samples/rust/           drivers/**/*.rs     |
  |                                              |
  |  rust_minimal            nova/ (NVIDIA GPU)  |
  |  rust_print              tyr/ (GPU)          |
  |  rust_driver_pci         drm_panic_qr.rs     |
  |  rust_driver_platform    rcpufreq_dt.rs      |
  |  rust_misc_device        ...                 |
  +----------------------------------------------+
```

---

*由 Claude Code 分析生成*

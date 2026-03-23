# Linux 内核固件加载（Firmware Loading）子系统深度分析

> 基于 Linux kernel master 分支（commit 8a30aeb0d）源码分析

---

## 目录

1. [子系统概述](#1-子系统概述)
2. [源码目录结构](#2-源码目录结构)
3. [核心数据结构](#3-核心数据结构)
4. [公共 API 层](#4-公共-api-层)
5. [固件搜索路径与直接文件系统加载](#5-固件搜索路径与直接文件系统加载)
6. [udev 触发机制与 sysfs 回退](#6-udev-触发机制与-sysfs-回退)
7. [sysfs 接口详解](#7-sysfs-接口详解)
8. [内核内置固件（built-in firmware）](#8-内核内置固件built-in-firmware)
9. [EFI 嵌入式固件](#9-efi-嵌入式固件)
10. [固件缓存机制（firmware_cache）](#10-固件缓存机制firmware_cache)
11. [压缩固件支持](#11-压缩固件支持)
12. [安全验证：IMA 与 LSM](#12-安全验证ima-与-lsm)
13. [设备上下文绑定（devres 集成）](#13-设备上下文绑定devres-集成)
14. [固件上传接口（FW_UPLOAD）](#14-固件上传接口fw_upload)
15. [完整加载流程追踪](#15-完整加载流程追踪)
16. [关键配置选项](#16-关键配置选项)
17. [调试与监控](#17-调试与监控)
18. [总结](#18-总结)
19. [request_firmware() 调用链深度解析](#19-request_firmware-调用链深度解析)
20. [固件加载框架内部机制补充](#20-固件加载框架内部机制补充)
21. [EFI/UEFI 固件更新机制深度分析](#21-efiuefi-固件更新机制深度分析)
22. [EFI 系统资源表（ESRT）与回滚保护](#22-efi-系统资源表esrt与回滚保护)
23. [Secure Boot 下的固件签名验证](#23-secure-boot-下的固件签名验证)
24. [x86 CPU Microcode 更新机制深度分析](#24-x86-cpu-microcode-更新机制深度分析)
25. [AMD Microcode 更新机制](#25-amd-microcode-更新机制)
26. [Intel Microcode 暂存邮箱接口](#26-intel-microcode-暂存邮箱接口)
27. [PSCI 与固件调用接口（ARM）](#27-psci-与固件调用接口arm)
28. [固件版本管理与回滚保护策略](#28-固件版本管理与回滚保护策略)
29. [固件加载性能优化与实践](#29-固件加载性能优化与实践)
30. [子系统整体架构与演进总结](#30-子系统整体架构与演进总结)

---

## 1. 子系统概述

固件加载子系统（firmware loader）是 Linux 内核设备驱动框架的核心组件之一，负责将存放在用户空间文件系统上的二进制固件镜像安全地传递给内核驱动程序。典型使用场景包括：

- 无线网卡（Intel iwlwifi、Qualcomm ath10k 等）在 `probe()` 时加载射频固件
- GPU 驱动（amdgpu、i915）加载微码与渲染引擎固件
- 蓝牙控制器固件
- 触摸屏固件（某些平板设备将固件嵌入 EFI 固件卷中）
- CPU 微码（x86 microcode_intel 使用内核内置固件路径）

子系统的设计目标：

1. **多来源支持**：文件系统直接加载、sysfs 用户空间注入、平台（EFI）嵌入固件、内核内置四条路径。
2. **缓存与休眠安全**：系统进入 S3/S4 前将已使用的固件缓存到内核内存，恢复后无需重新访问存储设备。
3. **安全校验**：与 IMA（Integrity Measurement Architecture）和 LSM 框架集成，对加载的固件数据进行完整性度量。
4. **请求合并**：同名固件的并发请求复用同一个 `fw_priv`，避免重复 I/O。

---

## 2. 源码目录结构

```
drivers/base/firmware_loader/
├── main.c               # 核心逻辑：API 实现、缓存、压缩解压
├── firmware.h           # 内部数据结构定义（fw_priv、fw_state、fw_opt 等）
├── fallback.c           # sysfs 回退机制的状态机
├── fallback.h           # fallback 函数声明
├── fallback_platform.c  # EFI 嵌入式固件回退路径
├── fallback_table.c     # sysctl 配置节点注册
├── sysfs.c              # /sys/class/firmware/ 节点实现
├── sysfs.h              # fw_sysfs 结构体与辅助函数
├── sysfs_upload.c       # 固件上传（FW_UPLOAD）功能
├── sysfs_upload.h
└── builtin/
    └── main.c           # 内核内置固件查找逻辑

include/linux/firmware.h         # 驱动可见的公共 API
include/linux/efi_embedded_fw.h  # EFI 嵌入固件描述符
```

---

## 3. 核心数据结构

### 3.1 整体结构关系

```
                   ┌─────────────────────────────────┐
                   │         struct firmware          │
                   │  size_t  size                    │
                   │  const u8 *data                  │
                   │  void   *priv  ──────────────────┼──────┐
                   └─────────────────────────────────┘       │
                         (include/linux/firmware.h:13)        │
                                                              v
          ┌────────────────────────────────────────────────────────────┐
          │                    struct fw_priv                          │
          │  struct kref            ref           (引用计数)           │
          │  struct list_head       list          (挂入缓存链)         │
          │  struct firmware_cache  *fwc          (全局缓存指针)       │
          │  struct fw_state        fw_st         (状态机)             │
          │  void                   *data         (固件数据缓冲区)     │
          │  size_t                 size          (已加载字节数)       │
          │  size_t                 allocated_size(预分配大小)         │
          │  size_t                 offset        (分段读偏移)         │
          │  u32                    opt_flags     (FW_OPT_* 掩码)      │
          │  const char             *fw_name      (固件文件名)         │
          │  [paged buf: is_paged_buf/pages/nr_pages/page_array_size]  │
          │  [user helper: need_uevent/pending_list]                   │
          └────────────────────────────────────────────────────────────┘
                   (drivers/base/firmware_loader/firmware.h:64)

          ┌──────────────────────────────────────────┐
          │         struct firmware_cache            │
          │  spinlock_t       lock                   │
          │  struct list_head head   (fw_priv 链表)  │
          │  int              state  (0=NO/1=START)  │
          │  [CONFIG_FW_CACHE:]                      │
          │    spinlock_t       name_lock            │
          │    struct list_head fw_names             │
          │    struct delayed_work work              │
          │    struct notifier_block  pm_notify      │
          └──────────────────────────────────────────┘
                   (drivers/base/firmware_loader/main.c:51)
```

### 3.2 `struct firmware`（公共结构体）

定义于 `include/linux/firmware.h:13`：

```c
struct firmware {
    size_t size;      // 固件数据字节数
    const u8 *data;   // 指向固件内容的只读指针
    void *priv;       // 内部私有指针，指向 fw_priv（驱动不应访问）
};
```

驱动程序只应访问 `size` 和 `data`，`priv` 由固件子系统内部管理。对于内核内置固件（builtin firmware），`priv` 为 NULL，`data` 直接指向链接到内核镜像的静态数据段。

另外，`include/linux/firmware.h:214` 定义了 cleanup 宏：

```c
DEFINE_FREE(firmware, struct firmware *, release_firmware(_T))
```

允许使用 `__free(firmware)` 属性实现自动释放，配合 C cleanup 扩展使用。

### 3.3 `struct fw_priv`（内部私有结构体）

定义于 `drivers/base/firmware_loader/firmware.h:64`，是固件加载过程的核心载体：

| 字段 | 类型 | 说明 |
|------|------|------|
| `ref` | `struct kref` | 引用计数，并发请求安全释放 |
| `list` | `struct list_head` | 挂入全局 `fw_cache.head` 链表 |
| `fwc` | `struct firmware_cache *` | 指向全局 `fw_cache` 实例 |
| `fw_st` | `struct fw_state` | 状态机（含 completion 和状态枚举） |
| `data` | `void *` | 实际固件数据缓冲区（vmalloc 或分页映射） |
| `size` | `size_t` | 已加载的数据大小 |
| `allocated_size` | `size_t` | 预分配缓冲区大小（`request_firmware_into_buf` 使用） |
| `offset` | `size_t` | 分段读起始偏移（`FW_OPT_PARTIAL`） |
| `opt_flags` | `u32` | 加载选项位掩码（`enum fw_opt`） |
| `fw_name` | `const char *` | 固件文件名（kstrdup_const 分配） |
| `is_paged_buf` | `bool` | 是否使用分页缓冲区（sysfs 回退写入路径） |
| `pages` / `nr_pages` | 指针/整型 | 分页缓冲区页面数组 |
| `need_uevent` | `bool` | 是否已发送 uevent 等待用户空间响应 |
| `pending_list` | `struct list_head` | 挂入 `pending_fw_head` 等待 sysfs 回退完成 |

### 3.4 `enum fw_opt`（加载选项）

定义于 `drivers/base/firmware_loader/firmware.h:36`：

```
FW_OPT_UEVENT          (BIT 0)  发送 kobject uevent，触发 udev 加载
FW_OPT_NOWAIT          (BIT 1)  异步加载（request_firmware_nowait）
FW_OPT_USERHELPER      (BIT 2)  启用 sysfs 回退机制
FW_OPT_NO_WARN         (BIT 3)  找不到时不打印 WARN 日志
FW_OPT_NOCACHE         (BIT 4)  禁用缓存（into_buf 路径使用）
FW_OPT_NOFALLBACK_SYSFS(BIT 5)  禁止 sysfs 回退
FW_OPT_FALLBACK_PLATFORM(BIT 6) 启用 EFI 平台固件回退
FW_OPT_PARTIAL         (BIT 7)  只读取文件的部分数据
```

### 3.5 `enum fw_status` 与 `struct fw_state`（状态机）

定义于 `drivers/base/firmware_loader/firmware.h:47-62`：

```c
enum fw_status {
    FW_STATUS_UNKNOWN,    // 初始状态
    FW_STATUS_LOADING,    // 正在加载（sysfs 回退等待写入）
    FW_STATUS_DONE,       // 加载完成，数据可用
    FW_STATUS_ABORTED,    // 超时或错误终止
};

struct fw_state {
    struct completion completion;  // 等待同步点
    enum fw_status status;
};
```

状态转换由 `__fw_state_set()` 完成（`firmware.h:113`），使用 `WRITE_ONCE` 保证可见性；`FW_STATUS_DONE` 和 `FW_STATUS_ABORTED` 时调用 `complete_all()` 唤醒所有等待者（`firmware.h:120-128`）。

等待函数 `__fw_state_wait_common()`（`firmware.h:99`）使用 `wait_for_completion_killable_timeout()`，可被信号中断。

### 3.6 `struct fw_sysfs` 与 `struct firmware_fallback_config`

`struct fw_sysfs` 定义于 `drivers/base/firmware_loader/sysfs.h:76`：

```c
struct fw_sysfs {
    bool           nowait;        // 是否异步请求（uevent ASYNC 字段）
    struct device  dev;           // 嵌入的设备对象（挂入 firmware_class）
    struct fw_priv *fw_priv;      // 关联的加载私有数据
    struct firmware *fw;          // 关联的公共固件结构
    void           *fw_upload_priv; // 上传功能私有数据
};
```

`struct firmware_fallback_config` 定义于 `drivers/base/firmware_loader/sysfs.h:31`：

```c
struct firmware_fallback_config {
    unsigned int force_sysfs_fallback;   // 强制启用 sysfs 回退
    unsigned int ignore_sysfs_fallback;  // 强制禁用 sysfs 回退
    int old_timeout;                     // 内部用：保存 suspend 前超时值
    int loading_timeout;                 // 等待用户空间的超时秒数
};
```

---

## 4. 公共 API 层

所有公共函数声明于 `include/linux/firmware.h:98-119`，实现于 `drivers/base/firmware_loader/main.c`。

### 4.1 API 一览表

| 函数 | 选项标志 | 阻塞 | 说明 |
|------|----------|------|------|
| `request_firmware` | `FW_OPT_UEVENT` | 是 | 标准同步加载 |
| `firmware_request_nowarn` | `UEVENT\|NO_WARN` | 是 | 静默同步加载 |
| `request_firmware_direct` | `UEVENT\|NO_WARN\|NOFALLBACK_SYSFS` | 是 | 不触发 sysfs 回退 |
| `firmware_request_platform` | `UEVENT\|FALLBACK_PLATFORM` | 是 | 允许 EFI 固件回退 |
| `request_firmware_into_buf` | `UEVENT\|NOCACHE` | 是 | 加载到预分配缓冲区 |
| `request_partial_firmware_into_buf` | `UEVENT\|NOCACHE\|PARTIAL` | 是 | 分段读取 |
| `request_firmware_nowait` | `NOWAIT\|(UEVENT\|USERHELPER)` | 否 | 异步回调 |
| `firmware_request_nowait_nowarn` | `NOWAIT\|UEVENT\|NO_WARN` | 否 | 异步静默 |

### 4.2 `request_firmware`（同步阻塞）

实现于 `main.c:940-952`：

```c
int request_firmware(const struct firmware **firmware_p,
                     const char *name, struct device *device)
{
    int ret;
    __module_get(THIS_MODULE);
    ret = _request_firmware(firmware_p, name, device, NULL, 0, 0,
                            FW_OPT_UEVENT);
    module_put(THIS_MODULE);
    return ret;
}
EXPORT_SYMBOL(request_firmware);
```

- 在调用线程上下文**同步阻塞**，直到固件加载完成或超时。
- 适合驱动 `probe()` 函数中调用（允许睡眠的用户上下文）。
- 名称中不能包含 `..` 路径组件（`main.c:854`，防止路径穿越攻击）。

### 4.3 `request_firmware_nowait`（异步非阻塞）

实现于 `main.c:1226-1235`，内部调用 `_request_firmware_nowait()`（`main.c:1161`）：

```
调用方 (probe)
    |
    +-- request_firmware_nowait(module, uevent, name, dev, gfp, ctx, cont)
    |       |
    |       +-- 分配 struct firmware_work
    |       +-- INIT_WORK(&fw_work->work, request_firmware_work_func)
    |       +-- get_device(fw_work->device)       // 持有设备引用
    |       +-- schedule_work(&fw_work->work)
    |
    +-- 立即返回 0（不等待）

[工作队列线程]:
    request_firmware_work_func()      [main.c:1143]
        +-- _request_firmware(...)    // 完整加载流程
        +-- fw_work->cont(fw, ctx)    // 用户回调（fw 可能为 NULL）
        +-- put_device(fw_work->device)
        +-- module_put(fw_work->module)
        +-- kfree(fw_work)
```

- `firmware_work` 结构包含 `module`、`name`、`device`、`context`、`cont`、`opt_flags` 字段（`main.c:1133-1141`）。
- 若 `uevent=false` 且该设备已注册缓存条目（`fw_cache_is_setup()`），返回 `-EOPNOTSUPP`（`main.c:1185-1188`）。

### 4.4 `firmware_request_platform`

实现于 `main.c:1017-1029`，使用 `FW_OPT_UEVENT | FW_OPT_FALLBACK_PLATFORM`：

文件系统查找失败后，额外尝试从 EFI 固件卷中提取固件（`FW_OPT_FALLBACK_PLATFORM` 标志激活 `firmware_fallback_platform()` 路径，`main.c:889-890`）。

### 4.5 `request_firmware_into_buf`

实现于 `main.c:1070-1085`，使用 `FW_OPT_UEVENT | FW_OPT_NOCACHE`：

- 将固件直接加载到调用方预分配的缓冲区 `buf` 中，不分配新内存。
- `FW_OPT_NOCACHE` 表示不进入全局 `fw_priv` 缓存，不支持与已有请求合并。
- 如果已为该设备设置了缓存条目（`fw_cache_is_setup()`），返回 `-EOPNOTSUPP`（`main.c:1076-1077`）。

### 4.6 `firmware_request_cache`

实现于 `main.c:1043-1053`：

```c
int firmware_request_cache(struct device *device, const char *name)
{
    int ret;
    mutex_lock(&fw_lock);
    ret = fw_add_devm_name(device, name);
    mutex_unlock(&fw_lock);
    return ret;
}
EXPORT_SYMBOL_GPL(firmware_request_cache);
```

适用于设备有自己的固件持久化机制（如 FPGA 的 bitstream 已烧录），驱动不加载固件，但 suspend 前内核仍需固件副本。底层调用 `fw_add_devm_name()` 将名称绑定到设备 devres 链表。

### 4.7 `release_firmware`

实现于 `main.c:1122-1130`：

```c
void release_firmware(const struct firmware *fw)
{
    if (fw) {
        if (!firmware_is_builtin(fw))
            firmware_free_data(fw);  // 递减 fw_priv 引用计数
        kfree(fw);                   // 释放 firmware 结构本身
    }
}
```

内核内置固件（`firmware_is_builtin()` 返回 true）不需要释放数据，因为数据位于内核 `.rodata` 节中。`firmware_free_data()` 内部调用 `free_fw_priv()` → `kref_put()` → `__free_fw_priv()`（`main.c:203`），最终 `vfree(fw_priv->data)` 并 `kfree(fw_priv)`。

---

## 5. 固件搜索路径与直接文件系统加载

### 5.1 搜索路径定义

`main.c:471-478` 定义了固件文件的搜索目录数组：

```c
static char fw_path_para[256];            // 内核命令行参数自定义路径
static const char * const fw_path[] = {
    fw_path_para,                         // [0] 优先级最高：用户自定义
    "/lib/firmware/updates/" UTS_RELEASE, // [1] 内核版本特定更新目录
    "/lib/firmware/updates",              // [2] 通用更新目录
    "/lib/firmware/" UTS_RELEASE,         // [3] 内核版本特定目录
    "/lib/firmware"                       // [4] 标准路径
};
```

通过内核模块参数可在运行时修改自定义路径（`main.c:485`）：

```
firmware_class.path=/custom/firmware/path
```

搜索顺序从索引 0 到 4，第一个成功读取的路径即为结果。`UTS_RELEASE` 在 `generated/utsrelease.h` 中定义为当前内核版本字符串。

### 5.2 文件系统读取实现

核心函数 `fw_get_filesystem_firmware()`（`main.c:488-594`）执行流程：

```
fw_get_filesystem_firmware(device, fw_priv, suffix, decompress)
    |
    +-- wait_for_initramfs()         [main.c:513]
    |   等待 initramfs 挂载，确保 /lib/firmware 可访问
    |
    +-- for i in [0..4]:
    |       若 fw_path[i] 为空，跳过
    |       path = snprintf("%s/%s%s", fw_path[i], fw_priv->fw_name, suffix)
    |
    |       rc = kernel_read_file_from_path_initns(
    |                path,
    |                fw_priv->offset,    // 分段读偏移
    |                &buffer,
    |                msize,
    |                file_size_ptr,
    |                READING_FIRMWARE    // 触发 LSM/IMA 钩子
    |           )                        [main.c:549]
    |
    |       rc == ENOENT -> continue（尝试下一路径）
    |       rc < 0 -> dev_warn + continue
    |
    |       [decompress != NULL]:
    |           decompress(device, fw_priv, size, buffer)
    |           vfree(buffer)  // 释放压缩数据
    |       [decompress == NULL]:
    |           fw_priv->data = buffer
    |           fw_priv->size = size
    |
    +-- fw_state_done(fw_priv)   -> complete_all()
```

关键设计点：

- `kernel_read_file_from_path_initns()` 在 **init 进程的挂载命名空间**中查找文件（`main.c:549`），避免容器环境中的命名空间隔离问题。
- 整个文件读取过程在 `scoped_with_kernel_creds()` 作用域内执行（`main.c:872`），切换到内核凭证，防止调用者权限不足导致读取失败。
- `READING_FIRMWARE` 标识符传递给 `security_kernel_read_file()` 钩子，允许 IMA/LSM 在文件打开时进行策略检查。

### 5.3 完整直接加载决策树

```
_request_firmware()                      [main.c:827]
    |
    +-- 校验 name 非空、不含 ".."        [main.c:835-860]
    |
    +-- _request_firmware_prepare()      [main.c:742]
    |       +-- kzalloc firmware 结构    [main.c:750]
    |       +-- firmware_request_builtin_buf()
    |       |   遍历 __start_builtin_fw..__end_builtin_fw
    |       |   命中 -> return 0 (assigned, 跳过 I/O)
    |       |
    |       +-- alloc_lookup_fw_priv()   [main.c:762]
    |               +-- 查找已有同名 fw_priv
    |               |   命中 -> kref_get, return 1 (batching)
    |               |   等待 fw_state_wait() 后直接返回
    |               +-- 分配新 fw_priv -> return 1 (need to load)
    |
    +-- scoped_with_kernel_creds():
            +-- fw_get_filesystem_firmware(dev, fw->priv, "", NULL)
            |   尝试原始文件名
            |   失败(ENOENT)?
            +-- [ZSTD] fw_get_filesystem_firmware(..., ".zst", decompress_zstd)
            |   失败?
            +-- [XZ]   fw_get_filesystem_firmware(..., ".xz",  decompress_xz)
            |   失败?
            +-- firmware_fallback_platform()   EFI 嵌入固件
            |   失败?
            +-- firmware_fallback_sysfs()      udev/sysfs 回退
```

---

## 6. udev 触发机制与 sysfs 回退

### 6.1 触发判定

`firmware_fallback_sysfs()`（`fallback.c:224`）是入口，内部先调用 `fw_run_sysfs_fallback()`（`fallback.c:182`）进行资格检查：

```c
static bool fw_run_sysfs_fallback(u32 opt_flags)
{
    if (fw_fallback_config.ignore_sysfs_fallback) {
        pr_info_once("Ignoring firmware sysfs fallback...\n");
        return false;
    }
    if ((opt_flags & FW_OPT_NOFALLBACK_SYSFS))
        return false;

    // 允许 LSM 和 IMA 拒绝 sysfs 回退
    ret = security_kernel_load_data(LOADING_FIRMWARE, true);
    if (ret < 0)
        return false;

    return fw_force_sysfs_fallback(opt_flags);
}
```

`fw_force_sysfs_fallback()`（`fallback.c:173`）：若 `force_sysfs_fallback` 全局开关开启，无条件返回 true；否则检查 `FW_OPT_USERHELPER` 标志。

### 6.2 sysfs 回退完整流程

```
firmware_fallback_sysfs(fw, name, device, opt_flags, ret)
    |                                          [fallback.c:224]
    +-- fw_run_sysfs_fallback()  -> 通过?
    |
    +-- dev_warn/dev_dbg "Falling back to sysfs fallback for: %s"
    |
    +-- fw_load_from_user_helper(fw, name, device, opt_flags)
            |                                  [fallback.c:130]
            +-- firmware_loading_timeout()     计算超时 jiffies
            |
            +-- [FW_OPT_NOWAIT]:
            |       usermodehelper_read_lock_wait(timeout)
            |       等待 usermode_lock 可用（避免在 exec 路径中加锁）
            +-- [同步]:
            |       usermodehelper_read_trylock()
            |
            +-- fw_create_instance(fw, name, device, opt_flags)
            |       [sysfs.c:401]
            |       +-- kzalloc(fw_sysfs)
            |       +-- device_initialize(f_dev)
            |       +-- dev_set_name(f_dev, "%s", fw_name)
            |       +-- f_dev->parent = device
            |       +-- f_dev->class = &firmware_class
            |       +-- f_dev->groups = fw_dev_attr_groups
            |
            +-- fw_sysfs->fw_priv = firmware->priv
            |
            +-- fw_load_sysfs_fallback(fw_sysfs, timeout)
            |       [fallback.c:74]
            |       +-- [无预分配缓冲区] fw_priv->is_paged_buf = true
            |       +-- device_add(f_dev)   // 创建 /sys/class/firmware/<name>/
            |       +-- list_add(fw_priv->pending_list, &pending_fw_head)
            |       |
            |       +-- [FW_OPT_UEVENT]:
            |       |       fw_priv->need_uevent = true
            |       |       dev_set_uevent_suppress(f_dev, false)
            |       |       kobject_uevent(&fw_sysfs->dev.kobj, KOBJ_ADD)
            |       |       // uevent 环境变量: FIRMWARE=<name>, TIMEOUT=<n>, ASYNC=<0|1>
            |       +-- [无 UEVENT]: timeout = MAX_JIFFY_OFFSET (永久等待)
            |       |
            |       +-- fw_sysfs_wait_timeout(fw_priv, timeout)
            |       |       -> wait_for_completion_killable_timeout()
            |       |
            |       +-- 超时/信号 -> fw_load_abort() -> fw_state_aborted()
            |       +-- device_del(f_dev)   // 清除 sysfs 节点
            |
            +-- assign_fw(firmware, device)  // 成功时绑定 devres
            +-- usermodehelper_read_unlock()
```

### 6.3 挂起加载请求的管理

全局链表 `pending_fw_head`（`fallback.c:47`）维护所有等待 sysfs 回退的 `fw_priv`。

`kill_pending_fw_fallback_reqs()`（`fallback.c:49`）：
- `kill_all=false`：仅终止无 uevent 的请求（`!fw_priv->need_uevent`），用于 suspend 前清理。
- `kill_all=true`：终止所有并设置 `fw_load_abort_all=true`，用于系统关机（`main.c:1645`）。

---

## 7. sysfs 接口详解

### 7.1 固件类注册

`sysfs.c:105-112` 注册 `firmware_class`：

```c
static struct class firmware_class = {
    .name           = "firmware",
    .class_groups   = firmware_class_groups,  // 包含 timeout 属性
    .dev_uevent     = firmware_uevent,         // 添加 FIRMWARE/TIMEOUT/ASYNC 变量
    .dev_release    = fw_dev_release,
};
```

`/sys/class/firmware/timeout`（仅 `CONFIG_FW_LOADER_USER_HELPER`）：读写等待超时秒数（`sysfs.c:28-62`），0 表示永不超时。

### 7.2 每个固件实例的 sysfs 节点

每次 sysfs 回退请求在 `/sys/class/firmware/<fw_name>/` 下创建节点，属性组定义于 `sysfs.c:388-399`：

```
/sys/class/firmware/<fw_name>/
    ├── loading    (0644, DEVICE_ATTR)   控制加载状态
    └── data       (0644, bin_attribute) 固件数据写入点
```

#### `loading` 属性语义（`sysfs.c:156-235`）

写入值的处理逻辑（`firmware_loading_store()`）：

| 写入值 | 效果 |
|--------|------|
| `1` | 清空已有分页缓冲区（`fw_free_paged_buf`），状态置 `FW_STATUS_LOADING` |
| `0` | 调用 `fw_map_paged_buf()` 映射分页为连续内存，调用 `security_kernel_post_load_data(LOADING_FIRMWARE, "blob")`，状态置 `FW_STATUS_DONE`，触发 `complete_all()` |
| `-1` | 调用 `fw_load_abort()`，状态置 `FW_STATUS_ABORTED` |

当 `loading=0` 且 `CONFIG_FW_UPLOAD` 时，还会触发 `fw_upload_start()`（`sysfs.c:213`），在工作线程中执行固件写入硬件的操作。

标准用户空间操作顺序：

```bash
echo 1 > /sys/class/firmware/<name>/loading
cat /lib/firmware/<name> > /sys/class/firmware/<name>/data
echo 0 > /sys/class/firmware/<name>/loading
```

#### `data` 属性写入实现（`sysfs.c:324-363`）

`firmware_data_write()` 的关键逻辑：

1. 检查 `CAP_SYS_RAWIO` 权限（`sysfs.c:333`）
2. 若 `fw_priv->data` 已预分配（`FW_OPT_PARTIAL` 等路径）：直接 `memcpy` 到预分配缓冲区，偏移超出则返回 `-ENOMEM`
3. 否则调用 `fw_realloc_pages()` → `fw_grow_paged_buf()` 按需扩展分页缓冲区
4. `fw_priv->size = max(offset + count, fw_priv->size)` 支持乱序写入

分页读写路径（`sysfs.c:246-265`）通过 `memcpy_from_page()` / `memcpy_to_page()` 逐页操作，避免 vmap 后的大块映射。

### 7.3 uevent 环境变量

`do_firmware_uevent()`（`sysfs.c:70-80`）将以下环境变量注入 uevent：

```c
add_uevent_var(env, "FIRMWARE=%s", fw_sysfs->fw_priv->fw_name);
add_uevent_var(env, "TIMEOUT=%i", __firmware_loading_timeout());
add_uevent_var(env, "ASYNC=%d", fw_sysfs->nowait);
```

udev 规则通过匹配 `SUBSYSTEM=="firmware"` 和 `ACTION=="add"` 来处理这些事件。

---

## 8. 内核内置固件（built-in firmware）

### 8.1 机制原理

通过 Kconfig 选项 `CONFIG_EXTRA_FIRMWARE` 在内核编译时将固件文件嵌入内核镜像，链接到专用 ELF 段。

数据结构定义于 `drivers/base/firmware_loader/builtin/main.c:10-18`：

```c
struct builtin_fw {
    char *name;
    void *data;           // 指向 .rodata 段中的固件数据
    unsigned long size;
};

extern struct builtin_fw __start_builtin_fw[];
extern struct builtin_fw __end_builtin_fw[];
```

链接脚本将所有内置固件描述符放置在 `__start_builtin_fw` 与 `__end_builtin_fw` 之间的连续段中。

### 8.2 查找与使用

`firmware_request_builtin()`（`builtin/main.c:47-63`）：

```c
bool firmware_request_builtin(struct firmware *fw, const char *name)
{
    struct builtin_fw *b_fw;
    for (b_fw = __start_builtin_fw; b_fw != __end_builtin_fw; b_fw++) {
        if (strcmp(name, b_fw->name) == 0) {
            fw->size = b_fw->size;
            fw->data = b_fw->data;  // 直接指向只读内核内存
            return true;
        }
    }
    return false;
}
```

找到后 `fw->data` 直接指向内核 `.rodata` 节，**无需额外分配内存，也无需 `release_firmware()`** 释放（`release_firmware()` 通过 `firmware_is_builtin()` 检测后跳过释放，`main.c:1125`）。

`firmware_request_builtin_buf()`（`builtin/main.c:86`）供 `_request_firmware_prepare()` 内部调用（`main.c:757`），若调用方提供了预分配缓冲区则先 `memcpy` 复制。

`firmware_is_builtin()`（`builtin/main.c:95-104`）：通过比较 `fw->data` 与所有内置固件的 `data` 字段指针来判断，指针相等即为内置固件。

### 8.3 在主流程中的优先级

`_request_firmware_prepare()` 第一步检查内置固件（`main.c:757-759`）：

```c
if (firmware_request_builtin_buf(firmware, name, dbuf, size)) {
    dev_dbg(device, "using built-in %s\n", name);
    return 0; /* assigned，跳过所有 I/O 路径 */
}
```

内置固件优先级最高，适合早期启动（如 x86 CPU 微码加载器在 `subsys_initcall` 前运行）。

---

## 9. EFI 嵌入式固件

### 9.1 背景

某些 x86 设备（尤其是平板、二合一设备）的触摸屏等外设固件被 OEM 嵌入到 UEFI 固件体积（Firmware Volume）中，而非存放于文件系统。这些固件受版权限制无法单独分发，`CONFIG_EFI_EMBEDDED_FIRMWARE` 功能可在 EFI 引导时扫描并提取。

### 9.2 核心数据结构

定义于 `include/linux/efi_embedded_fw.h:14-35`：

```c
struct efi_embedded_fw {
    struct list_head list;
    const char *name;   // 注册给固件加载器的名称
    const u8 *data;     // 指向从 EFI 内存复制出的固件数据
    size_t length;
};

struct efi_embedded_fw_desc {
    const char *name;                        // 注册固件名
    u8 prefix[EFI_EMBEDDED_FW_PREFIX_LEN];  // 固件前 8 字节特征（magic）
    u32 length;                             // 固件总长度
    u8 sha256[32];                          // SHA256 校验值
};
```

驱动通过 `EFI_EMBEDDED_FW_PREFIX_LEN = 8` 字节的前缀特征（magic bytes）和 SHA256 哈希双重校验，确保正确识别 EFI 内存中的固件。

`efi_get_embedded_fw()` 接口（`efi_embedded_fw.h:39`）：

```c
int efi_get_embedded_fw(const char *name, const u8 **dat, size_t *sz);
```

### 9.3 `firmware_fallback_platform()` 实现

定义于 `drivers/base/firmware_loader/fallback_platform.c:11-45`：

```
firmware_fallback_platform(fw_priv)
    |
    +-- 检查 FW_OPT_FALLBACK_PLATFORM 标志
    |   未设置 -> return -ENOENT (静默跳过)
    |
    +-- security_kernel_load_data(LOADING_FIRMWARE, true)
    |   [fallback_platform.c:20]
    |   LSM/IMA 拒绝 -> 提前返回错误
    |
    +-- efi_get_embedded_fw(fw_priv->fw_name, &data, &size)
    |   未找到 -> return -ENOENT
    |
    +-- 大小检查（预分配缓冲区不足 -> -ENOMEM）
    |
    +-- security_kernel_post_load_data(data, size, LOADING_FIRMWARE, "platform")
    |   [fallback_platform.c:31]
    |   校验失败 -> 返回错误
    |
    +-- [无预分配] fw_priv->data = vmalloc(size)
    +-- memcpy(fw_priv->data, data, size)
    +-- fw_priv->size = size
    +-- fw_state_done(fw_priv)
```

在 `_request_firmware()` 中的调用时机（`main.c:889-890`）：文件系统和压缩文件查找失败后、sysfs 回退之前。

### 9.4 EFI 固件扫描时机

EFI 嵌入固件扫描发生在早期引导阶段（`efi_check_for_embedded_firmwares()`），遍历 EFI 内存映射中 `EFI_BOOT_SERVICES_CODE` 类型的内存段，对每个内存区域每 8 字节对齐搜索已注册的 `efi_embedded_fw_desc` 前缀特征，匹配后验证 SHA256，通过则将固件地址复制到全局 `efi_embedded_fw_list` 链表。

---

## 10. 固件缓存机制（firmware_cache）

固件缓存（`CONFIG_FW_CACHE`）的核心目标：在系统进入 S3 睡眠或 S4 休眠之前，将设备已加载过的固件复制到内核内存，确保恢复时驱动在文件系统尚未挂载的窗口期内仍能获取固件。

### 10.1 全局缓存结构

全局单例 `fw_cache`（`main.c:95`）包含两个独立链表：

```
fw_cache.head       - 存放 fw_priv 指针（活跃或缓存中的固件数据）
fw_cache.fw_names   - 存放 fw_cache_entry（已缓存固件的名称记录）
fw_cache.state      - FW_LOADER_NO_CACHE(0) / FW_LOADER_START_CACHE(1)
```

两个 spinlock 分别保护各自链表：
- `fw_cache.lock`：保护 `head` 链表（`fw_priv` 的增删，`main.c:53`）
- `fw_cache.name_lock`：保护 `fw_names` 链表（缓存名称的增删，`main.c:64`）

全局互斥锁 `fw_lock`（`main.c:93`）保护状态机转换和 sysfs 操作的串行化。

### 10.2 请求合并（fw_priv 复用）

`alloc_lookup_fw_priv()`（`main.c:168-200`）是并发安全的核心：

```c
spin_lock(&fwc->lock);
// 若非 NOCACHE 且非 PARTIAL，检查同名 fw_priv 是否已存在
if (!(opt_flags & (FW_OPT_NOCACHE | FW_OPT_PARTIAL))) {
    tmp = __lookup_fw_priv(fw_name);
    if (tmp) {
        kref_get(&tmp->ref);    // 增加引用计数
        spin_unlock(&fwc->lock);
        *fw_priv = tmp;
        // 调用方调用 fw_state_wait() 等待已有加载请求的 completion
        return 1;  // "batched request"
    }
}
// 否则分配新的 fw_priv 并加入 head 链表
tmp = __allocate_fw_priv(fw_name, fwc, dbuf, size, offset, opt_flags);
if (tmp) {
    INIT_LIST_HEAD(&tmp->list);
    if (!(opt_flags & FW_OPT_NOCACHE))
        list_add(&tmp->list, &fwc->head);
}
```

并发的 `request_firmware()` 对同名固件共享同一个 `fw_priv`，只有第一个请求真正执行 I/O，后续请求等待 `fw_st.completion`（`main.c:771-776`）。

### 10.3 PM 通知链与缓存触发

PM 通知回调 `fw_pm_notify()`（`main.c:1545-1576`）：

```
PM_HIBERNATION_PREPARE / PM_SUSPEND_PREPARE / PM_RESTORE_PREPARE:
    +-- kill_pending_fw_fallback_reqs(false)
    |   终止非 uevent 的挂起请求（避免 suspend 卡住）
    |
    +-- device_cache_fw_images()              [main.c:1492]
            +-- cancel_delayed_work_sync(&fwc->work)
            +-- fw_fallback_set_cache_timeout()    // 临时改为 10s 超时
            +-- fwc->state = FW_LOADER_START_CACHE [main.c:1505]
            +-- dpm_for_each_dev(NULL, dev_cache_fw_image)
            |       对每个设备遍历 devres 中的 fw_name_devm 条目
            |       -> 构建 fw_cache_entry 列表
            |       -> async_schedule_domain(__async_dev_cache_fw_image, ...)
            |               -> cache_firmware(fce->name)
            |                   -> request_firmware() 重新加载到内核内存
            |                   (fw_priv 已在 fw_cache.head 中，直接复用)
            +-- async_synchronize_full_domain(&fw_cache_domain)
            +-- fw_fallback_set_default_timeout()   // 恢复默认超时

PM_POST_SUSPEND / PM_POST_HIBERNATION / PM_POST_RESTORE:
    +-- fwc->state = FW_LOADER_NO_CACHE
    +-- device_uncache_fw_images_delay(10 * MSEC_PER_SEC)
            -> 10s 后 __device_uncache_fw_images()
                -> 遍历 fw_names，free_fw_priv() 释放每个缓存固件
```

### 10.4 syscore 钩子

`fw_suspend()`（`main.c:1579-1583`）注册为 syscore_ops（`main.c:1585-1591`），在 `syscore_suspend()` 阶段（比 PM notifier 更晚）将 `fw_cache.state` 重置为 `FW_LOADER_NO_CACHE`，停止新的 piggyback 缓存请求。

### 10.5 piggyback 缓存机制

`fw_cache_piggyback_on_request()`（`main.c:1367-1385`）：

在 `assign_fw()` 中被调用（`main.c:727-729`）。当 `fwc->state == FW_LOADER_START_CACHE` 时，每一个成功完成的固件请求都会自动将固件名加入 `fwc->fw_names` 缓存记录链表：

```c
static void fw_cache_piggyback_on_request(struct fw_priv *fw_priv)
{
    spin_lock(&fwc->name_lock);
    if (__fw_entry_found(name))
        goto found;
    fce = alloc_fw_cache_entry(name);
    if (fce) {
        list_add(&fce->list, &fwc->fw_names);
        kref_get(&fw_priv->ref);   // 持有引用，防止过早释放
    }
found:
    spin_unlock(&fwc->name_lock);
}
```

这是"懒缓存"设计：驱动加载固件时隐式注册了缓存意图，suspend 时统一批量重载。

### 10.6 缓存状态转换图

```
                        系统正常运行
                             |
                             v
                ┌─────────────────────────┐
                │   FW_LOADER_NO_CACHE    │ <---- PM_POST_* 后 10s 延迟释放
                └────────────┬────────────┘
                             |  PM_SUSPEND_PREPARE
                             |  PM_HIBERNATION_PREPARE
                             v
                ┌─────────────────────────┐
                │  FW_LOADER_START_CACHE  │ -- piggyback 生效
                └────────────┬────────────┘
                             |  syscore_suspend()
                             v
                ┌─────────────────────────┐
                │   FW_LOADER_NO_CACHE    │ (停止新缓存，已缓存数据继续存在)
                └────────────┬────────────┘
                             |  PM_POST_*
                             v
                     延迟释放 (10s 后)
```

---

## 11. 压缩固件支持

### 11.1 ZSTD 压缩固件

编译选项 `CONFIG_FW_LOADER_COMPRESS_ZSTD` 启用，解压函数 `fw_decompress_zstd()`（`main.c:311-368`）：

- 若 `fw_priv->allocated_size` 非零（预分配缓冲区），直接解压到已有缓冲区。
- 否则通过 `zstd_get_frame_header()` 获取解压后大小，`vzalloc()` 分配输出缓冲区。
- 使用 `zstd_init_dctx()` 初始化解压上下文（workspace 通过 `kvzalloc` 分配）。
- 解压完成后设置 `fw_priv->data` 和 `fw_priv->size`（`main.c:358-360`）。

### 11.2 XZ 压缩固件

编译选项 `CONFIG_FW_LOADER_COMPRESS_XZ` 启用，根据是否有预分配缓冲区采用两种策略（`main.c:459-467`）：

**单次解压**（`fw_decompress_xz_single`，`main.c:386-409`）：
- `XZ_SINGLE` 模式，适用于预分配缓冲区场景。
- `xz_dec_init(XZ_SINGLE, (u32)-1)` → `xz_dec_run()` 一次完成。

**分页解压**（`fw_decompress_xz_pages`，`main.c:411-457`）：
- `XZ_DYNALLOC` 模式，逐页分配输出页面（`alloc_page(GFP_KERNEL | __GFP_HIGHMEM)`）。
- 每次解压 `PAGE_SIZE` 字节，不断调用 `fw_grow_paged_buf()` 扩展。
- 最后通过 `fw_map_paged_buf()` 将页面 `vmap()` 映射为连续虚拟地址（`main.c:298-303`）。

映射函数 `fw_map_paged_buf()`（`main.c:291-304`）：

```c
int fw_map_paged_buf(struct fw_priv *fw_priv)
{
    if (!fw_priv->pages)
        return 0;
    vunmap(fw_priv->data);
    fw_priv->data = vmap(fw_priv->pages, fw_priv->nr_pages, 0,
                         PAGE_KERNEL_RO);  // 只读映射
    if (!fw_priv->data)
        return -ENOMEM;
    return 0;
}
```

压缩固件搜索顺序（`main.c:879-888`）：

```
原始文件（无后缀）  --> fw_get_filesystem_firmware(..., "",     NULL)
.zst 后缀          --> fw_get_filesystem_firmware(..., ".zst", fw_decompress_zstd)
.xz  后缀          --> fw_get_filesystem_firmware(..., ".xz",  fw_decompress_xz)
```

---

## 12. 安全验证：IMA 与 LSM

### 12.1 安全钩子调用点总览

固件加载路径在多处调用 LSM/IMA 安全钩子：

| 钩子函数 | 调用位置 | 时机 |
|----------|----------|------|
| `security_kernel_read_file(READING_FIRMWARE)` | `kernel_read_file_from_path_initns()` 内部 | 文件打开后、读取前 |
| `security_kernel_post_read_file(READING_FIRMWARE)` | `kernel_read_file_from_path_initns()` 内部 | 文件读取完成后 |
| `security_kernel_load_data(LOADING_FIRMWARE, true)` | `fallback.c:195` | sysfs 回退启动前 |
| `security_kernel_load_data(LOADING_FIRMWARE, true)` | `fallback_platform.c:20` | EFI 固件加载前 |
| `security_kernel_post_load_data(..., LOADING_FIRMWARE, "blob")` | `sysfs.c:194` | sysfs 用户写入完成后 |
| `security_kernel_post_load_data(..., LOADING_FIRMWARE, "platform")` | `fallback_platform.c:31` | EFI 固件加载后 |

### 12.2 sysfs 回退的 LSM 拦截

`fw_run_sysfs_fallback()` 中（`fallback.c:194-197`）：

```c
/* Also permit LSMs and IMA to fail firmware sysfs fallback */
ret = security_kernel_load_data(LOADING_FIRMWARE, true);
if (ret < 0)
    return false;
```

`security_kernel_load_data()` 的第二个参数 `true` 表示"来自用户空间的数据"（非直接文件系统），LSM 可基于此决策是否允许。

### 12.3 IMA 策略与固件验证

IMA 在 `security/integrity/ima/ima_main.c` 中处理 `LOADING_FIRMWARE` 事件。典型策略：

```
# 对所有固件文件进行度量（测量哈希并记录到 IMA 日志）
measure func=FIRMWARE_CHECK

# 要求固件文件具有有效 IMA 签名才允许加载
appraise func=FIRMWARE_CHECK appraise_type=imasig
```

当 `IMA_APPRAISE_FIRMWARE` 启用且 `ima_enforce=1` 时，若固件通过 sysfs 回退加载（`contents=false`，无文件描述符），IMA 会拒绝加载：

```c
case LOADING_FIRMWARE:
    if (ima_enforce && (ima_appraise & IMA_APPRAISE_FIRMWARE) && !contents) {
        pr_err("Prevent firmware sysfs fallback loading.\n");
        return -EACCES;
    }
```

这意味着**开启 IMA 固件验证后，sysfs fallback 机制会被完全禁用**，只有直接文件系统加载（具有完整 IMA 签名的固件文件）才被允许。

### 12.4 路径安全检查

`_request_firmware()` 在读取前明确拒绝含 `..` 的固件名（`main.c:854-860`）：

```c
if (name_contains_dotdot(name)) {
    dev_warn(device,
             "Firmware load for '%s' refused, path contains '..' component\n",
             name);
    ret = -EINVAL;
    goto out;
}
```

防止恶意驱动通过路径穿越读取任意系统文件（如某设备驱动从设备配置中获取固件名时存在注入风险）。

### 12.5 内核凭据隔离

`main.c:872` 使用 `scoped_with_kernel_creds()` 宏确保以内核 root 凭据读取固件文件，避免因调用者是低权限用户进程（响应某个用户请求）而无法访问 `/lib/firmware/` 目录。

---

## 13. 设备上下文绑定（devres 集成）

### 13.1 `fw_name_devm` 结构体

定义于 `main.c:78-81`：

```c
struct fw_name_devm {
    unsigned long magic;  // 设置为 (unsigned long)&fw_cache，用作类型标识
    const char *name;     // 固件名（kstrdup_const 分配）
};
```

当 `assign_fw()` 成功且满足条件（`FW_OPT_UEVENT` 设置且 `FW_OPT_NOCACHE` 未设置）时，调用 `fw_add_devm_name(device, name)`（`main.c:716`）：

```c
static int fw_add_devm_name(struct device *dev, const char *name)
{
    if (fw_cache_is_setup(dev, name))
        return 0;  // 已注册，去重

    fwn = devres_alloc(fw_name_devm_release, sizeof(*fwn), GFP_KERNEL);
    fwn->name = kstrdup_const(name, GFP_KERNEL);
    fwn->magic = (unsigned long)&fw_cache;  // 类型标识
    devres_add(dev, fwn);
    return 0;
}
```

设备销毁时 `fw_name_devm_release()` 自动调用 `kfree_const(fwn->name)` 清理（`main.c:620-628`）。

### 13.2 devres 遍历机制

`dev_cache_fw_image()`（`main.c:1431-1460`）在 suspend 前被 `dpm_for_each_dev()` 对每个设备调用：

```c
devres_for_each_res(dev, fw_name_devm_release,
                    devm_name_match, &fw_cache,
                    dev_create_fw_entry, &todo);
```

- `devm_name_match()`（`main.c:1424`）用 `magic == (unsigned long)&fw_cache` 过滤，只匹配固件名 devres 条目。
- `dev_create_fw_entry()` 将每个固件名构建成 `fw_cache_entry` 加入 `todo` 临时链表。
- 之后通过 `async_schedule_domain()` 并行执行 `cache_firmware()`。

### 13.3 重复注册保护

`fw_cache_is_setup()`（`main.c:649-658`）通过 `devres_find()` 检查是否已注册，防止重复缓存记录：

```c
static bool fw_cache_is_setup(struct device *dev, const char *name)
{
    fwn = devres_find(dev, fw_name_devm_release,
                      fw_devm_match, (void *)name);
    return fwn != NULL;
}
```

`request_firmware_into_buf()` 和 `request_firmware_nowait()`（无 uevent 时）均在开始前检查此状态（`main.c:1076, 1185`），若已注册缓存则返回 `-EOPNOTSUPP`，避免两种机制冲突。

---

## 14. 固件上传接口（FW_UPLOAD）

`CONFIG_FW_UPLOAD` 提供反向通道：允许用户空间将固件**上传**到硬件设备（如 FPGA 重新编程、网卡固件刷新）。

### 14.1 公共操作集

声明于 `include/linux/firmware.h:70-79`：

```c
struct fw_upload_ops {
    enum fw_upload_err (*prepare)(struct fw_upload *, const u8 *data, u32 size);
    enum fw_upload_err (*write)(struct fw_upload *, const u8 *data,
                                u32 offset, u32 size, u32 *written);
    enum fw_upload_err (*poll_complete)(struct fw_upload *);
    void (*cancel)(struct fw_upload *);
    void (*cleanup)(struct fw_upload *);  // 可选
};
```

注册/注销接口（`firmware.h:191-194`）：

```c
struct fw_upload *firmware_upload_register(struct module *module,
    struct device *parent, const char *name,
    const struct fw_upload_ops *ops, void *dd_handle);
void firmware_upload_unregister(struct fw_upload *fw_upload);
```

### 14.2 sysfs 属性扩展

启用后 `/sys/class/firmware/<name>/` 增加（`sysfs.c:373-381`）：

| 属性 | 方向 | 说明 |
|------|------|------|
| `cancel` | 写 | 触发取消当前上传 |
| `status` | 读 | 当前上传状态 |
| `error` | 读 | 最近错误码 |
| `remaining_size` | 读 | 剩余待写入字节数 |

### 14.3 上传流程

`firmware_loading_store(loading=0)` 时调用 `fw_upload_start()`（`sysfs.c:213`），在独立工作线程中执行：

```
prepare() -> write()循环(直到所有数据写完) -> poll_complete() -> cleanup()
```

`cancel()` 可从不同内核线程调用，需要驱动实现线程安全。

---

## 15. 完整加载流程追踪

以 `request_firmware("driver/fw.bin", dev)` 为例，追踪完整调用链：

```
request_firmware("driver/fw.bin", dev)        [main.c:940]
    |
    +-- __module_get(THIS_MODULE)
    |
    +-- _request_firmware(firmware_p, "driver/fw.bin", dev,
    |                     NULL, 0, 0, FW_OPT_UEVENT)  [main.c:948]
        |
        +-- [安全] name 不含 ".."              [main.c:854]
        |
        +-- _request_firmware_prepare()        [main.c:742]
        |   +-- kzalloc(*firmware)             [main.c:750]
        |   +-- firmware_request_builtin_buf() -> 未命中，继续
        |   +-- alloc_lookup_fw_priv()         [main.c:762]
        |       spin_lock(&fwc->lock)
        |       __lookup_fw_priv() -> 未命中
        |       __allocate_fw_priv()           [main.c:113]
        |           kzalloc_obj(*fw_priv)
        |           fw_priv->fw_name = kstrdup_const("driver/fw.bin")
        |           kref_init(&fw_priv->ref)
        |           fw_state_init()  init_completion + status=UNKNOWN
        |       list_add(fw_priv, &fwc->head)
        |       spin_unlock(&fwc->lock)
        |       return 1 (需要加载)
        |   firmware->priv = fw_priv
        |
        +-- scoped_with_kernel_creds():
        |
        +-- fw_get_filesystem_firmware(dev, fw->priv, "", NULL)
        |       wait_for_initramfs()
        |       path = "/lib/firmware/driver/fw.bin"
        |       kernel_read_file_from_path_initns(path, 0, &buffer,
        |                                          INT_MAX, NULL,
        |                                          READING_FIRMWARE)
        |           security_kernel_read_file(READING_FIRMWARE)
        |           vfs_read() ...
        |           security_kernel_post_read_file(READING_FIRMWARE)
        |       fw_priv->data = buffer (vmalloc)
        |       fw_priv->size = file_size
        |       fw_state_done(fw_priv)
        |           WRITE_ONCE(fw_st->status, FW_STATUS_DONE)
        |           complete_all(&fw_st->completion)
        |
        +-- assign_fw(fw, device)              [main.c:695]
        |   +-- fw_add_devm_name(device, "driver/fw.bin")
        |   |   devres_alloc(fw_name_devm_release, sizeof(fw_name_devm))
        |   |   fwn->magic = (unsigned long)&fw_cache
        |   |   devres_add(dev, fwn)
        |   +-- [fwc->state==START_CACHE] fw_cache_piggyback_on_request()
        |   +-- fw_set_page_data(fw_priv, fw)
        |       fw->priv = fw_priv
        |       fw->size = fw_priv->size
        |       fw->data = fw_priv->data
        |
        +-- fw_log_firmware_info()             [main.c:811, CONFIG_FW_LOADER_DEBUG]
        |   sha256(fw->data, fw->size, digest)
        |   dev_dbg("Loaded FW: driver/fw.bin, sha256: ...")
        |
        +-- *firmware_p = fw
        +-- return 0

    +-- module_put(THIS_MODULE)
    +-- return 0
```

若文件系统查找失败，在 `firmware_fallback_sysfs()` 中：

```
kobject_uevent(KOBJ_ADD)  ->  udevd 收到事件
                               FIRMWARE=driver/fw.bin
                               TIMEOUT=60
                               ASYNC=0

udev handler:
    echo 1 > /sys/class/firmware/driver%2Ffw.bin/loading
    cat /lib/firmware/driver/fw.bin > .../data
    echo 0 > /sys/class/firmware/driver%2Ffw.bin/loading
        -> firmware_loading_store(loading=0)
        -> fw_map_paged_buf()
        -> security_kernel_post_load_data(..., "blob")
        -> fw_state_done()  ->  complete_all()

内核侧 fw_sysfs_wait_timeout() 返回
    -> assign_fw(firmware, device)
    -> device_del(f_dev)  清除 sysfs 节点
```

---

## 16. 关键配置选项

| 配置项 | 说明 |
|--------|------|
| `CONFIG_FW_LOADER` | 固件加载子系统总开关（y/m） |
| `CONFIG_FW_LOADER_USER_HELPER` | 启用 sysfs 回退机制和 udev 触发 |
| `CONFIG_FW_LOADER_USER_HELPER_FALLBACK` | 默认强制启用 sysfs 回退（编译时等效于 force_sysfs_fallback=1） |
| `CONFIG_FW_LOADER_SYSFS` | 编译 sysfs 接口支持 |
| `CONFIG_FW_LOADER_PAGED_BUF` | sysfs 回退使用分页缓冲区（避免大块 vmalloc） |
| `CONFIG_FW_CACHE` | 固件缓存（suspend/resume 安全），启用 PM notifier |
| `CONFIG_FW_LOADER_COMPRESS_ZSTD` | 支持 .zst 压缩固件（更快解压） |
| `CONFIG_FW_LOADER_COMPRESS_XZ` | 支持 .xz 压缩固件 |
| `CONFIG_FW_LOADER_DEBUG` | 每次加载打印 SHA256 调试信息 |
| `CONFIG_EFI_EMBEDDED_FIRMWARE` | EFI 嵌入式固件支持（x86 触摸屏等） |
| `CONFIG_FW_UPLOAD` | 固件上传功能（FPGA、网卡固件刷新） |
| `CONFIG_EXTRA_FIRMWARE` | 指定编译时内置的固件文件列表 |
| `CONFIG_EXTRA_FIRMWARE_DIR` | 内置固件的源目录 |

---

## 17. 调试与监控

### 17.1 动态调试

通过 `dyndbg` 开启固件加载的 `pr_debug` 输出：

```bash
echo "module firmware_class +p" > /sys/kernel/debug/dynamic_debug/control
# 或针对特定文件
echo "file drivers/base/firmware_loader/main.c +p" > \
    /sys/kernel/debug/dynamic_debug/control
```

关键调试信息：
- `alloc_lookup_fw_priv`：固件请求分配/复用（batching）
- `fw_cache_piggyback_on_request`：缓存 piggyback 触发
- `device_cache_fw_images`：suspend 前缓存开始
- `__free_fw_priv`：固件数据释放（含 data 指针和大小）

### 17.2 SHA256 调试模式

启用 `CONFIG_FW_LOADER_DEBUG` 后（`main.c:808-818`）：

```c
static void fw_log_firmware_info(const struct firmware *fw,
                                  const char *name, struct device *device)
{
    u8 digest[SHA256_DIGEST_SIZE];
    sha256(fw->data, fw->size, digest);
    dev_dbg(device, "Loaded FW: %s, sha256: %*phN\n",
            name, SHA256_DIGEST_SIZE, digest);
}
```

每次成功加载在内核日志中打印：

```
firmware_class: Loaded FW: rtl_nic/rtl8168h-2.fw, sha256: a3f2c1...
```

### 17.3 sysfs/proc 运行时调控

```bash
# 查看/修改加载超时（秒，0=永不超时）
cat /sys/class/firmware/timeout
echo 120 > /sys/class/firmware/timeout

# 查看当前挂起的固件请求（sysfs 回退中）
ls /sys/class/firmware/

# 监控 uevent
udevadm monitor --kernel --subsystem-match=firmware

# 强制启用 sysfs 回退（需要 CONFIG_SYSCTL）
echo 1 > /proc/sys/kernel/firmware_config/force_sysfs_fallback

# 完全禁用 sysfs 回退
echo 1 > /proc/sys/kernel/firmware_config/ignore_sysfs_fallback
```

### 17.4 固件加载失败诊断

常见错误和原因：

| 错误码 | 含义 | 常见原因 |
|--------|------|----------|
| `-ENOENT` | 找不到固件 | 固件包未安装、路径错误 |
| `-ETIMEDOUT` | sysfs 回退超时 | udevd 未运行或规则缺失 |
| `-EINVAL` | 名称包含 `..` | 驱动固件名构造错误 |
| `-ENODEV` | 加载后状态异常 | `fw_priv->size == 0`（加载中止） |
| `-EACCES` | IMA 策略拒绝 | `appraise func=FIRMWARE_CHECK` 签名验证失败 |
| `-ENOMEM` | 内存不足 | vmalloc 区域耗尽，固件过大 |
| `-EOPNOTSUPP` | 不支持该模式 | `into_buf` 与缓存注册冲突 |

---

## 18. 总结

### 18.1 四层加载路径优先级

```
优先级（高 -> 低）：

1. 内核内置固件（Built-in）
   - firmware_request_builtin_buf()
   - 数据在内核 .rodata 段，零 I/O，零内存分配
   - 仅适用于 CONFIG_FW_LOADER=y（非模块）

2. 直接文件系统
   - fw_get_filesystem_firmware()
   - 搜索：cmdline path > /lib/firmware/updates/<ver>
            > /lib/firmware/updates > /lib/firmware/<ver>
            > /lib/firmware
   - 透明支持 .zst / .xz 压缩固件

3. EFI 嵌入式固件（需 FW_OPT_FALLBACK_PLATFORM）
   - firmware_fallback_platform()
   - 从 UEFI Boot Services 内存扫描提取
   - 前缀特征 + SHA256 双重校验

4. sysfs Fallback（需 FW_OPT_USERHELPER）
   - firmware_fallback_sysfs()
   - /sys/class/firmware/<name>/{loading, data}
   - 依赖 udevd，有超时（默认 60s）
   - IMA_APPRAISE_FIRMWARE 可完全禁用此路径
```

### 18.2 关键设计模式总结

| 特性 | 机制 | 核心位置 |
|------|------|----------|
| 并发请求合并 | kref + completion batching | `alloc_lookup_fw_priv()` main.c:168 |
| 休眠前预缓存 | PM notifier + devres 名称列表 | `fw_pm_notify()` main.c:1545 |
| 懒缓存 piggyback | `fw_cache.state` 判断 | `assign_fw()` main.c:727 |
| 内核凭据隔离 | `scoped_with_kernel_creds()` | `_request_firmware()` main.c:872 |
| 分页缓冲区 | `fw_grow_paged_buf()` + `vmap()` | sysfs.c + main.c:291 |
| 状态机序列化 | `struct fw_state` + completion | firmware.h:59 |
| 路径安全 | `name_contains_dotdot()` | `_request_firmware()` main.c:854 |
| LSM 全程集成 | `security_kernel_load_data/post_load_data` | fallback.c:195, sysfs.c:194 |
| IMA 固件验证 | `IMA_APPRAISE_FIRMWARE` | ima_main.c |
| 自动释放 | `DEFINE_FREE(firmware, ...)` | firmware.h:214 |

### 18.3 子系统初始化

`firmware_class_init()`（`main.c:1654`）通过 `fs_initcall()` 注册（`main.c:1683`），在文件系统初始化阶段执行：

```
firmware_class_init()
    +-- fw_cache_init()              // 初始化全局 fw_cache 结构
    +-- register_fw_pm_ops()         // PM notifier + syscore + delayed_work
    +-- register_reboot_notifier()   // 关机时终止挂起请求
    +-- register_sysfs_loader()      // 注册 /sys/class/firmware 类
```

`fs_initcall` 优先级确保在大多数驱动 `probe()` 之前完成初始化，驱动在任何时候调用 `request_firmware()` 都是安全的。

---

## 19. request_firmware() 调用链深度解析

### 19.1 fallback 机制的完整状态机

sysfs fallback 机制是固件加载子系统中最复杂的部分，涉及内核与用户空间之间的协同。以下展示完整状态转换：

```
                     [内核侧]                          [用户空间侧]
                        |
                        | fw_load_sysfs_fallback()
                        |  device_add(f_dev)
                        |  list_add(pending_list)
                        |                                    .
     FW_STATUS_UNKNOWN  |                                    .
           |            |  kobject_uevent(KOBJ_ADD)  ------> udevd 收到 SUBSYSTEM=firmware
           |            |                                    |
           |            |  fw_sysfs_wait_timeout() -----\   | 匹配 ACTION==add
           |            |    wait_for_completion...      |   |
           |            |                                |   v
           |            |                                |  /lib/udev/firmware.agent (或规则)
           |            |                                |   |
           v            |                                |   | echo 1 > loading
     FW_STATUS_LOADING  | <-- firmware_loading_store(1) -+<--+
           |            |    fw_state_start()             |   | write data...
           |            |    fw_free_paged_buf()          |   |
           |            |                                 |   | echo 0 > loading
           v            |                                 |   |
      FW_STATUS_DONE    | <-- firmware_loading_store(0) --+<--+
      或                |    fw_map_paged_buf()           |
      FW_STATUS_ABORTED | <-- firmware_loading_store(-1) -+
                        |    fw_load_abort()
                        |
                        |  complete_all(&fw_st->completion)
                        |                                    .
                        | fw_sysfs_wait_timeout() 返回
                        |  device_del(f_dev)   清理 sysfs 节点
```

### 19.2 `fallback.c` 中的超时管理

超时配置（`fallback.c:36-40`）：

```c
/* fallback_table.c 中注册的 sysctl 节点 */
static struct ctl_table firmware_config_table[] = {
    {
        .procname = "force_sysfs_fallback",
        .data     = &fw_fallback_config.force_sysfs_fallback,
        ...
    },
    {
        .procname = "loading_timeout",
        .data     = &fw_fallback_config.loading_timeout,
        ...
    },
};
```

`fw_fallback_set_cache_timeout()`（`fallback.c:24-28`）在 suspend 前将超时改为 10s，因为所有固件都已成功加载过一次，正常情况下 10s 内必定能重新加载：

```c
void fw_fallback_set_cache_timeout(void)
{
    fw_fallback_config.old_timeout = __firmware_loading_timeout();
    __fw_fallback_set_timeout(10);  // 10 秒足够
}
```

### 19.3 并发安全模型

固件加载子系统通过三层锁保护并发访问：

```
锁层级（从粗到细）：
┌──────────────────────────────────────────────────────────┐
│  fw_lock (mutex)                                         │
│  作用范围：                                               │
│    - 状态机切换（assign_fw, alloc_lookup_fw_priv）        │
│    - pending_list 修改                                    │
│    - sysfs 属性读写序列化                                 │
└──────────────────────────────────────────────────────────┘
        |
        v
┌──────────────────────────────────────────────────────────┐
│  fw_cache.lock (spinlock)                                │
│  作用范围：                                               │
│    - fw_cache.head 链表的增删操作                         │
│    - __lookup_fw_priv / __allocate_fw_priv               │
└──────────────────────────────────────────────────────────┘
        |
        v
┌──────────────────────────────────────────────────────────┐
│  fw_cache.name_lock (spinlock)                           │
│  作用范围：                                               │
│    - fw_cache.fw_names 缓存名称链表                       │
│    - fw_cache_piggyback_on_request                       │
└──────────────────────────────────────────────────────────┘
```

状态机本身的读操作使用 `READ_ONCE` / `WRITE_ONCE`（`firmware.h:118`），无需持有 `fw_lock`，减少锁竞争。

### 19.4 `FW_OPT_PARTIAL` 分段读取机制

`request_partial_firmware_into_buf()` 允许只读取固件的一个片段，适合需要读取固件头部信息或分批传输固件的场景：

```
request_partial_firmware_into_buf(fw_p, name, dev, buf, size, offset)
    |
    +-- opt_flags = FW_OPT_UEVENT | FW_OPT_NOCACHE | FW_OPT_PARTIAL
    |
    +-- _request_firmware(..., buf, size, offset, opt_flags)
            |
            +-- fw_priv->allocated_size = size     // 最大读取字节数
            +-- fw_priv->offset = offset           // 文件内偏移
            +-- fw_priv->data = buf                // 预分配目标缓冲区
            |
            +-- kernel_read_file_from_path_initns(path, offset, &buf, size,
            |                                     &file_size, READING_FIRMWARE)
            |   // 只从 offset 处读取最多 size 字节
            |
            +-- fw_priv->size = 实际读取字节数
```

注意：`FW_OPT_PARTIAL` 与 `FW_OPT_NOCACHE` 同时使用，不会加入全局 `fw_cache.head`，每次调用都是独立的文件 I/O。

---

## 20. 固件加载框架内部机制补充

### 20.1 `__free_fw_priv()` 释放路径

当 `fw_priv` 引用计数降至零时，`__free_fw_priv()`（`main.c:203-228`）依序清理：

```
__free_fw_priv(fw_priv)
    |
    +-- spin_lock(&fwc->lock)
    |   list_del(&fw_priv->list)   // 从 fw_cache.head 摘除
    |   spin_unlock(&fwc->lock)
    |
    +-- [CONFIG_FW_LOADER_PAGED_BUF]:
    |       fw_free_paged_buf(fw_priv)   // 释放分页缓冲区
    |           vunmap(fw_priv->data)    // 解除 vmap 映射
    |           for i in nr_pages:
    |               __free_page(pages[i])
    |           kfree(fw_priv->pages)
    |
    +-- [非分页 & 非预分配缓冲区]:
    |       vfree(fw_priv->data)         // 释放 vmalloc 数据块
    |
    +-- kfree_const(fw_priv->fw_name)
    +-- kfree_obj(fw_priv)
```

关键：分页缓冲区（`is_paged_buf = true`，即 sysfs 回退路径）和 vmalloc 缓冲区（文件系统读取路径）的释放路径是不同的，由 `is_paged_buf` 标志区分。

### 20.2 `fw_state_init()` 与 completion 生命周期

```c
void fw_state_init(struct fw_priv *fw_priv)
{
    struct fw_state *fw_st = &fw_priv->fw_st;
    init_completion(&fw_st->completion);
    fw_st->status = FW_STATUS_UNKNOWN;
}
```

completion 在 `fw_priv` 分配时初始化（`main.c:131`），一旦 `__fw_state_set()` 将状态设为 `DONE` 或 `ABORTED`，`complete_all()` 会唤醒所有通过 `fw_state_wait()` 等待的并发请求。这是一个"一次性"完成量——使用 `complete_all` 而非 `complete`，保证所有 batch 中的等待者都被唤醒。

### 20.3 `wait_for_initramfs()` 与早期加载窗口

在内核启动序列中，`/lib/firmware` 位于 initramfs 中或 rootfs 上，只有在 initramfs 解压完成后才可访问。`wait_for_initramfs()`（`init/initramfs.c`）通过 completion 等待 initramfs 准备就绪。

对于在 `initramfs` 解压完成前就调用 `request_firmware()` 的驱动（如某些早期初始化的控制器驱动），内核会阻塞在此处直到 initramfs 可用：

```
fw_get_filesystem_firmware()
    |
    +-- wait_for_initramfs()   // 等待 initramfs 解压完成
    |   如果 initramfs 尚未就绪，在此睡眠
    |   initramfs 完成后被唤醒继续执行
    |
    +-- 正常的文件系统路径搜索
```

这是固件加载框架与内核启动序列之间的关键同步点，避免在文件系统不可用时出现静默失败。

### 20.4 `firmware_class` 模块与内置的关系

当 `CONFIG_FW_LOADER=m`（固件加载框架编译为模块）时：
- `firmware_is_builtin()` 在内置路径中始终返回 `false`（`firmware.h:174`）
- `firmware_request_builtin_buf()` 也返回 `false`（`firmware.h:178`）
- 内置固件功能（`__start_builtin_fw` 段）仅在 `CONFIG_FW_LOADER=y` 时有效

这意味着：若驱动需要从内置固件加载（如早期 initcall 阶段），必须将固件加载框架编译进内核，而不是作为模块。

---

## 21. EFI/UEFI 固件更新机制深度分析

### 21.1 EFI Capsule 更新架构概述

UEFI 固件更新通过"胶囊（Capsule）"机制实现，由 `drivers/firmware/efi/` 下的代码支持。胶囊是一段包含固件更新数据的内存区域，通过 `UpdateCapsule()` UEFI 运行时服务传递给固件，在重启后由 UEFI 固件执行更新。

```
Linux 用户空间
    |
    | write() 到 /dev/efi_capsule_loader
    |           (misc 设备，主设备号 MISC_MAJOR)
    v
efi_capsule_write()        [capsule-loader.c:168]
    |
    +-- 解析 efi_capsule_header_t（首 28 字节）
    |   - guid:       标识固件目标组件
    |   - flags:      EFI_CAPSULE_PERSIST_ACROSS_RESET 等
    |   - headersize: 胶囊头大小
    |   - imagesize:  整个胶囊大小（含头）
    |
    +-- efi_capsule_setup_info()  验证并分配页面数组
    |   [capsule-loader.c:91]
    |   - efi_capsule_supported() 查询固件是否支持该 GUID
    |   - 分配 cap_info->pages[] 和 cap_info->phys[] 数组
    |
    +-- 逐页接收数据（每次 write() 调用）
    |   alloc_page(GFP_KERNEL)
    |   copy_from_user()
    |
    +-- 数据接收完毕 -> efi_capsule_submit_update()
            [capsule-loader.c:109]
            |
            +-- vmap(pages, count, VM_MAP, PAGE_KERNEL)
            +-- efi_capsule_update(capsule, phys)
            |   [capsule.c:216]
            |   +-- 构建散布聚集列表（SGL）
            |   +-- efi.update_capsule(&capsule, 1, sglist_phys)
            |       -> UEFI UpdateCapsule() 运行时服务
            +-- vunmap()
            +-- 标记 capsule_pending = true
```

### 21.2 EFI Capsule 散布聚集列表（SGL）构建

UEFI `UpdateCapsule()` 需要通过物理地址链式描述符（`efi_capsule_block_desc_t`）来定位分散存储的胶囊数据：

```
每个 SGL 页面结构（capsule.c:116）：

  SGL 页面 0:                SGL 页面 1:
  ┌──────────────────┐       ┌──────────────────┐
  │ block_desc[0]    │       │ block_desc[N]    │
  │  .length = SIZE  │       │  .length = SIZE  │
  │  .data   = phys0 │       │  .data   = physN │
  ├──────────────────┤       ├──────────────────┤
  │ block_desc[1]    │  ...  │ block_desc[N+1]  │
  │  ...             │       │  ...             │
  ├──────────────────┤       ├──────────────────┤
  │ continuation ptr │       │ continuation ptr │
  │  = phys(SGL页1)  │       │  = 0 (结束标记)  │
  └──────────────────┘       └──────────────────┘

每页可容纳 SGLIST_PER_PAGE = (PAGE_SIZE / 16) - 1 个描述符
```

关键实现（`capsule.c:245-285`）：
- 每个 SGL 页面最后一个 `efi_capsule_block_desc_t` 为延续指针
- 指向下一个 SGL 页面的物理地址
- 最后一个 SGL 页面的延续指针设为 0，标记链表结束

### 21.3 `efi_capsule_supported()` 验证

在提交胶囊前，`efi_capsule_supported()`（`capsule.c:86-108`）调用 UEFI `QueryCapsuleCapabilities()` 运行时服务：

```c
int efi_capsule_supported(efi_guid_t guid, u32 flags, size_t size, int *reset)
{
    // 仅支持白名单标志
    if (flags & ~EFI_CAPSULE_SUPPORTED_FLAG_MASK)
        return -EINVAL;

    // 构造一个最小胶囊用于查询
    capsule.headersize = capsule.imagesize = sizeof(capsule);
    memcpy(&capsule.guid, &guid, sizeof(efi_guid_t));
    capsule.flags = flags;

    // 调用 UEFI 运行时服务
    status = efi.query_capsule_caps(cap_list, 1, &max_size, reset);
    if (size > max_size)
        return -ENOSPC;
    return 0;
}
```

支持的标志白名单（`capsule.c:70-71`）：
- `EFI_CAPSULE_PERSIST_ACROSS_RESET`：重启后由固件处理，需要冷重启
- `EFI_CAPSULE_POPULATE_SYSTEM_TABLE`：立即处理，不需要重启

### 21.4 冲突检测与重启类型管理

多个胶囊可以排队等待处理，但**所有胶囊必须要求相同的重启类型**。`efi_capsule_update_locked()` 实现了冲突检测（`capsule.c:142-181`）：

```c
// 若已有一个胶囊要求不同的重启类型，拒绝新胶囊
if (efi_reset_type >= 0 && efi_reset_type != reset) {
    pr_err("Conflicting capsule reset type %d (%d).\n", reset, efi_reset_type);
    return -EINVAL;
}

// 防止在系统重启过程中提交新胶囊（竞态）
if (unlikely(stop_capsules)) {
    pr_warn("Capsule update raced with reboot, aborting.\n");
    return -EINVAL;
}
```

重启类型含义：
- `RESET_COLD (0)`：冷重启（断电重启）
- `RESET_WARM (1)`：热重启（软件重启）
- `RESET_SHUTDOWN (2)`：关机

### 21.5 用户空间工具链

```
/dev/efi_capsule_loader   <- misc 设备（主 10，次动态分配）
                              由 drivers/firmware/efi/capsule-loader.c 注册

工具链：
  fwupd (https://fwupd.org/)
    |
    +-- 读取 /sys/firmware/efi/esrt/ 确定可更新组件
    +-- 下载对应胶囊文件（.cab 格式，内含 .bin 胶囊）
    +-- write() 胶囊数据到 /dev/efi_capsule_loader
    +-- 触发系统重启（若需要）
    +-- 重启后 UEFI 执行更新
    +-- Linux 重启后读取 /sys/firmware/efi/esrt/ 验证更新结果
```

---

## 22. EFI 系统资源表（ESRT）与回滚保护

### 22.1 ESRT 概述

EFI 系统资源表（ESRT，EFI System Resource Table）由 UEFI 固件在启动时提供，描述系统中所有可通过 Capsule 方式更新的固件组件。Linux 通过 `drivers/firmware/efi/esrt.c` 将其暴露于 sysfs。

### 22.2 ESRT 数据结构

`esrt.c:31-55` 定义了 ESRT 相关结构：

```c
/* 每个固件组件的 ESRT 条目（版本 1）*/
struct efi_system_resource_entry_v1 {
    efi_guid_t fw_class;               // 固件组件的唯一标识 GUID
    u32        fw_type;                // 固件类型（系统固件、驱动、UEFI 应用等）
    u32        fw_version;             // 当前安装的固件版本号
    u32        lowest_supported_fw_version; // 最低支持版本（回滚保护）
    u32        capsule_flags;          // 更新所需的胶囊标志
    u32        last_attempt_version;   // 最近一次尝试更新的版本号
    u32        last_attempt_status;    // 最近一次更新结果（0=成功）
};
```

固件类型（`fw_type`）定义：

| 值 | 含义 |
|----|------|
| `0` | 未知 |
| `1` | 系统固件（主板 BIOS/UEFI） |
| `2` | 设备固件（UEFI 驱动管理的设备） |
| `3` | UEFI 驱动 |

### 22.3 sysfs 暴露路径

每个 ESRT 条目在 `/sys/firmware/efi/esrt/entries/entry<N>/` 下创建（`esrt.c:163-178`）：

```
/sys/firmware/efi/esrt/
    ├── fw_resource_count          # ESRT 中的条目数
    ├── fw_resource_count_max      # 最大条目数（固件内部用）
    ├── fw_resource_version        # ESRT 版本（目前为 1）
    └── entries/
        ├── entry0/
        │   ├── fw_class                     # 固件 GUID
        │   ├── fw_type                      # 固件类型
        │   ├── fw_version                   # 当前版本
        │   ├── lowest_supported_fw_version  # 最低支持版本
        │   ├── capsule_flags                # 胶囊标志
        │   ├── last_attempt_version         # 最近尝试更新版本
        │   └── last_attempt_status          # 最近更新状态
        ├── entry1/
        │   └── ...
```

### 22.4 回滚保护机制

`lowest_supported_fw_version` 字段是 UEFI 规范定义的**回滚保护**机制：固件在接收胶囊更新时，若目标版本低于此值，则拒绝更新。

回滚保护层级：

```
UEFI 固件层（硬件强制）：
  - UpdateCapsule() 中验证目标版本 >= lowest_supported_fw_version
  - 若验证失败，固件拒绝更新并返回错误

Linux 内核层（软件辅助）：
  - ESRT 中的 lowest_supported_fw_version 由 sysfs 暴露给用户空间
  - fwupd 等工具读取该值，在发起更新前进行软件层面的版本检查
  - 防止用户意外降级到不安全版本

记录层：
  - last_attempt_version: 最近一次尝试的版本
  - last_attempt_status:  0=成功, 1=错误-无效的镜像格式
                         2=认证错误, 3=停电, 4=未能创建分区
```

### 22.5 ESRT 与 Secure Boot 联动

在 Secure Boot 启用的系统上，UEFI 固件更新必须携带有效的数字签名。ESRT 中的 `last_attempt_status == 2`（认证失败）通常意味着胶囊未经正确签名或 Secure Boot 密钥不匹配。

---

## 23. Secure Boot 下的固件签名验证

### 23.1 Secure Boot 对固件加载的影响层次

```
Secure Boot 启用时的多层验证：

┌─────────────────────────────────────────────────────────┐
│  UEFI 层（硬件/固件强制）                                │
│  - 验证引导加载程序（grub2、systemd-boot）的签名         │
│  - 验证内核 EFI 存根的签名（或 shim 中转）              │
│  - 任何未签名的 EFI 镜像无法从 UEFI 启动                │
└───────────────────┬─────────────────────────────────────┘
                    |
┌───────────────────v─────────────────────────────────────┐
│  内核模块层（Linux 执行）                                │
│  - CONFIG_MODULE_SIG_FORCE: 强制内核模块必须有签名       │
│  - 未签名模块加载失败（-EKEYREJECTED）                   │
└───────────────────┬─────────────────────────────────────┘
                    |
┌───────────────────v─────────────────────────────────────┐
│  固件加载层（firmware_loader 子系统）                    │
│  - IMA FIRMWARE_CHECK 策略：对固件文件计算哈希、验证签名 │
│  - appraise_type=imasig：要求固件文件具有 IMA 签名       │
│  - sysfs fallback 被 IMA 阻断（无文件描述符路径）        │
└─────────────────────────────────────────────────────────┘
```

### 23.2 IMA 策略与 Secure Boot 联动

IMA 框架（`security/integrity/ima/`）在 Secure Boot 模式下会自动应用更严格的固件验证策略。`ima_policy.c` 中定义了内置的默认策略：

```c
/* DEFAULT_TCB 策略包含对固件的度量规则 */
static struct ima_rule_entry default_measurement_rules[] = {
    ...
    { .action = MEASURE, .func = FIRMWARE_CHECK, .flags = IMA_FUNC },
    ...
};
```

`FIRMWARE_CHECK` 对应 `kernel_read_file_id` 中的 `READING_FIRMWARE`，在固件文件读取时触发：
- **度量（measure）**：计算固件哈希并记录到 IMA 度量日志（可用 TPM PCR 封存）
- **评估（appraise）**：验证固件文件的 IMA 扩展属性签名（`security.ima`）

### 23.3 IMA 签名的工作原理

IMA 评估模式下，每个固件文件需要在 `security.ima` 扩展属性中存储签名：

```
固件文件：/lib/firmware/iwlwifi-9260-th-b0-jf-b0-34.ucode
    |
    +-- 文件内容（哈希：SHA256）
    |
    +-- 扩展属性 security.ima：
        ├── 版本字节 (0x03)
        ├── 哈希算法 (SHA256 = 0x04)
        ├── 签名算法 (RSA-2048)
        ├── 密钥标识符（公钥指纹后 4 字节）
        └── RSA 签名数据
```

签名验证流程（`security/integrity/digsig.c`）：
1. 从 `security.ima` 读取签名元数据
2. 用已信任密钥环（`.ima` keyring）中的公钥验证签名
3. 验证文件内容哈希与签名一致
4. 失败则 `security_kernel_post_read_file()` 返回 `-EACCES`

### 23.4 签名密钥管理

Linux 使用内核密钥环（kernel keyring）管理可信公钥：

```bash
# 查看 IMA 密钥环中的公钥
keyctl show %:.ima

# 查看系统可信密钥
keyctl show %:.builtin_trusted_keys

# 在 Secure Boot 下，/proc/sys/kernel/ima_appraise 通常为 "enforce"
cat /proc/sys/kernel/ima_appraise
```

对于发行版来说，固件包（如 linux-firmware）需要使用发行版私钥签名，对应的公钥通过 `CONFIG_SYSTEM_TRUSTED_KEYS` 编译进内核，或通过 MOK（Machine Owner Key）机制注入。

### 23.5 Lockdown 模式下的固件限制

Linux 内核 lockdown 机制（`security/lockdown/`）在 Secure Boot 启用时自动激活 `LOCKDOWN_INTEGRITY_MAX` 或更严格的级别，进一步限制固件加载：

- `LOCKDOWN_CONFIDENTIALITY_MAX`：禁止从 sysfs 加载固件（`/sys/class/firmware/<name>/data` 写入被拒绝）
- `LOCKDOWN_INTEGRITY_MAX`：禁止修改内核内存（包括通过固件上传路径覆盖内核数据）

---

## 24. x86 CPU Microcode 更新机制深度分析

### 24.1 Microcode 更新的必要性

CPU 微码（Microcode）是 CPU 内部的微指令集，由 CPU 制造商提供更新以修复硬件错误（errata）和安全漏洞（如 Spectre、Meltdown、MDS 等）。与 BIOS 更新不同，Linux 内核可以在启动过程中直接更新 CPU 微码，无需修改固件。

x86 微码更新相关代码位于：
- `arch/x86/kernel/cpu/microcode/core.c`：公共框架、late loading、sysfs 接口
- `arch/x86/kernel/cpu/microcode/intel.c`：Intel CPU 微码处理
- `arch/x86/kernel/cpu/microcode/amd.c`：AMD CPU 微码处理
- `arch/x86/kernel/cpu/microcode/internal.h`：内部数据结构

### 24.2 Microcode 更新时机

Linux 支持两种微码更新时机：

```
┌─────────────────────────────────────────────────────────┐
│  早期加载（Early Loading）                               │
│  时机：在 CPU 首次初始化完成之前（start_kernel 之前）   │
│                                                          │
│  BSP (Boot Strap Processor):                            │
│    load_ucode_bsp()  [core.c:175]                       │
│    -> 从 initrd 中读取微码（find_microcode_in_initrd）  │
│    -> load_ucode_intel_bsp() / load_ucode_amd_bsp()    │
│                                                          │
│  AP (Application Processor):                            │
│    load_ucode_ap()   [core.c:209]                       │
│    -> 每个 CPU 核心上线时应用相同的微码补丁             │
│                                                          │
│  优点：CPU 在执行任何内核代码前就已打好补丁，最安全     │
└─────────────────────────────────────────────────────────┘
                            |
┌───────────────────────────v─────────────────────────────┐
│  晚期加载（Late Loading）                                │
│  时机：系统完全启动后，通过 sysfs 触发                  │
│                                                          │
│  触发方式：                                              │
│    echo 1 > /sys/devices/system/cpu/microcode/reload     │
│                                                          │
│  处理函数：reload_store() [core.c:763]                  │
│    -> load_late_locked()                                │
│    -> stop_machine_cpuslocked()  停止所有 CPU           │
│    -> 每个 CPU 应用微码更新                             │
│                                                          │
│  风险：更新过程中 CPU 执行停止，潜在的不稳定性          │
└─────────────────────────────────────────────────────────┘
```

### 24.3 Early Loading：从 initrd 提取微码

早期微码加载通过 cpio 格式的 initrd 提取，`find_microcode_in_initrd()`（`core.c:237-273`）：

```c
struct cpio_data __init find_microcode_in_initrd(const char *path)
{
#ifdef CONFIG_BLK_DEV_INITRD
    unsigned long start = 0;
    size_t size;

    /* x86_64: 从 boot_params 读取 initrd 地址和大小 */
    size  = (unsigned long)boot_params.ext_ramdisk_size << 32;
    size |= boot_params.hdr.ramdisk_size;
    if (size) {
        start  = (unsigned long)boot_params.ext_ramdisk_image << 32;
        start |= boot_params.hdr.ramdisk_image;
        start += PAGE_OFFSET;
    }

    /* 若 initrd 已重定位，使用新地址 */
    if (initrd_start)
        start = initrd_start;

    /* 在 cpio 归档中搜索微码文件 */
    return find_cpio_data(path, (void *)start, size, NULL);
#endif
}
```

微码在 initrd 中的标准路径：
- Intel：`kernel/x86/microcode/GenuineIntel.bin`（`intel.c:35`）
- AMD：`kernel/x86/microcode/AuthenticAMD.bin`（`amd.c:139`）

这些路径通过特殊的 **早期 cpio 归档** 在标准 initrd 前面追加：

```bash
# 构建包含微码的早期 cpio（Debian/Ubuntu 方式）
# Intel 微码
mkdir -p kernel/x86/microcode
cp /lib/firmware/intel-ucode/* kernel/x86/microcode/
cat $(ls /lib/firmware/intel-ucode/*) > kernel/x86/microcode/GenuineIntel.bin
find kernel | cpio -o -H newc > /boot/microcode_intel.img

# 在 GRUB 中配置两个 initrd：微码在前，系统 initrd 在后
# GRUB_CMDLINE_LINUX="..."
# initrd /boot/microcode_intel.img /boot/initrd.img-$(uname -r)
```

### 24.4 Late Loading：stop_machine 机制

晚期微码加载是最复杂的操作之一，需要在**所有 CPU 核心同时停止执行的原子窗口**内完成（`core.c:588-671`）：

```
load_late_stop_cpus(is_safe)     [core.c:588]
    |
    +-- [use_staging] microcode_ops->stage_microcode()
    |   预加载微码到暂存硬件（减少实际停止时间）
    |
    +-- atomic_set(&late_cpus_in, num_online_cpus())
    |   设置同步屏障计数器
    |
    +-- store_cpu_caps(&prev_info)
    |   保存更新前的 CPU 能力快照（用于后续比较）
    |
    +-- [use_nmi] 启用 NMI 处理器
    |   static_branch_enable_cpuslocked(&microcode_nmi_handler_enable)
    |
    +-- stop_machine_cpuslocked(load_cpus_stopped, NULL, cpu_online_mask)
    |   停止所有 CPU，在各 CPU 上并发执行 load_cpus_stopped()
    |       |
    |       +-- 每个 CPU:
    |           microcode_update_handler()   [core.c:535]
    |               |
    |               +-- [主线程(ctrl_cpu)]:
    |               |   load_primary(cpu)
    |               |       wait_for_cpus()  等待所有 CPU 到达屏障
    |               |       microcode_ops->apply_microcode(cpu)
    |               |       通知兄弟线程（SCTRL_APPLY / SCTRL_DONE）
    |               |
    |               +-- [次级线程(sibling)]:
    |                   load_secondary(cpu)
    |                       load_secondary_wait()  等待主线程完成
    |                       根据主线程结果决定是否 apply_microcode()
    |
    +-- microcode_check(&prev_info)
    |   比较更新前后的 CPU 能力（CPUID 位），记录差异
    |
    +-- 统计结果：updated/failed/timedout/offline
    +-- pr_info("revision: 0x%x -> 0x%x\n", old_rev, new_rev)
```

### 24.5 SMT 兄弟线程同步

多核 CPU 中，同一物理核心的超线程（SMT 兄弟线程）必须协同进行微码更新。核心协议（`core.c:320-472`）：

```
enum sibling_ctrl 控制流（core.c:311-318）：
  SCTRL_WAIT  - 自旋等待主线程指令
  SCTRL_APPLY - 主线程已成功，请执行 apply_microcode()
  SCTRL_DONE  - 主线程失败或不需要 SMT 级别更新，直接结束

rendezvous 超时：每个 CPU 最多等待 1 秒（1,000,000 usec）
超时后 UCODE_TIMEOUT -> panic("Microcode load: Primary CPU %d timed out\n")
  （因为 CPU 持有锁资源，超时无法安全恢复，只能 panic）
```

### 24.6 offline CPU 处理

软离线（soft-offline）状态的 CPU（通过 `echo 0 > /sys/devices/system/cpu/cpuN/online` 离线）仍可接收 NMI，需要特殊处理（`core.c:474-533`）：

```c
/* CPU 软离线后停在 play_dead() 中，但 NMI 仍可打断 */
static bool kick_offline_cpus(unsigned int nr_offl)
{
    for_each_cpu(cpu, &cpu_offline_mask) {
        per_cpu(ucode_ctrl.nmi_enabled, cpu) = true;
        apic_send_nmi_to_offline_cpu(cpu);  // 通过 APIC 发送 NMI
    }
    // 等待离线 CPU 进入 NMI 处理器（最多 500ms）
    for (timeout = 0; timeout < (USEC_PER_SEC / 2); timeout++) {
        if (atomic_read(&offline_in_nmi) == nr_offl)
            return true;
        udelay(1);
    }
    return false;
}
```

离线 CPU 的 NMI 处理器（`microcode_offline_nmi_handler()`，`core.c:525`）：
- 等待主线程发出 `SCTRL_DONE` 信号
- 不执行 `apply_microcode()`（离线 CPU 状态未知）
- 确保不在微码更新进行中执行其他代码

### 24.7 sysfs 接口

微码更新相关的 sysfs 节点（`core.c:784-812`）：

```
/sys/devices/system/cpu/
    └── microcode/
        └── reload      (write-only) echo 1 触发晚期加载

/sys/devices/system/cpu/cpu<N>/
    └── microcode/
        ├── version            当前微码版本（十六进制）
        └── processor_flags    处理器标志字段（Intel 专用）
```

恢复时重新应用（`core.c:823-831`）：

```c
void microcode_bsp_resume(void)
{
    int cpu = smp_processor_id();
    struct ucode_cpu_info *uci = ucode_cpu_info + cpu;

    // 若已有加载的微码，直接应用
    if (uci->mc)
        microcode_ops->apply_microcode(cpu);
    else
        reload_early_microcode(cpu);  // 否则从 initrd 重新加载
}
```

这通过 syscore_ops 在 S3/S4 恢复时自动触发（`mc_syscore_ops`，`core.c:839-841`）。

---

## 25. AMD Microcode 更新机制

### 25.1 AMD 微码容器格式

AMD 微码以容器（Container）格式组织（`amd.c:55-68`）：

```
AMD 微码容器文件布局：

┌─────────────────────────────────────┐
│  容器头部（12 字节）                 │
│  magic: 0x00414d44 ("AMD\0")        │
│  type:  0x00000000 (等效 CPU 表)    │
│  size:  等效 CPU 表字节数           │
├─────────────────────────────────────┤
│  等效 CPU 表（equiv_cpu_entry 数组）│
│  每项：installed_cpu / equiv_cpu    │
│        fixed_errata_mask            │
├─────────────────────────────────────┤
│  节头部（8 字节）                   │
│  type:  0x00000001 (微码类型)       │
│  size:  此微码补丁字节数            │
├─────────────────────────────────────┤
│  microcode_header_amd               │
│  + 微码数据（mpb[]）                │
├─────────────────────────────────────┤
│  ... 更多节头部和补丁 ...           │
└─────────────────────────────────────┘
```

### 25.2 Zen 架构 SHA256 校验

AMD 在 Zen 架构微码中引入了 SHA256 完整性校验，通过 `amd.c:152-248` 中的 `sha_check` 机制实现：

```c
/* patch_digest 数组定义于 amd_shas.c（自动生成） */
struct patch_digest {
    u32 patch_id;
    u8 sha256[SHA256_DIGEST_SIZE];
};

/* 基于 patch_id 和已知 SHA256 列表验证补丁完整性 */
static bool need_sha_check(u32 cur_rev)
{
    u32 cutoff = get_cutoff_revision(cur_rev);
    if (cutoff)
        return cur_rev <= cutoff;  // 低于截止版本才需要 SHA 校验
    return true;
}
```

SHA256 校验的目的：防止应用伪造或损坏的微码补丁，确保微码来自 AMD 官方渠道。`amd_shas.c` 文件包含大量已知合法补丁的 `(patch_id, sha256)` 对，在编译时包含进内核。

### 25.3 等效 CPU 表（Equivalence Table）

AMD 使用等效 CPU 表将实际 CPU 型号映射到兼容的微码补丁版本（`amd.c:62-68`）：

```c
struct equiv_cpu_entry {
    u32 installed_cpu;         // CPUID(1).EAX 值（当前 CPU 型号标识）
    u32 fixed_errata_mask;     // 已修复错误掩码
    u32 fixed_errata_compare;  // 错误比较值
    u16 equiv_cpu;             // 等效 CPU ID（用于匹配微码补丁）
    u16 res;                   // 保留
} __packed;
```

对于 Zen1 及更新架构，直接从 `CPUID(1).EAX` 提取 f/m/s（family/model/stepping）来匹配补丁，不再依赖等效表（`amd.c:142-150`）。

---

## 26. Intel Microcode 暂存邮箱接口

### 26.1 暂存接口背景

Intel 在新一代处理器中引入了**微码暂存接口（Staging Mailbox Interface）**，允许在不立即应用的情况下将微码数据预加载到处理器内部的暂存区，从而大幅减少实际应用时所需的 stop_machine 时间。

### 26.2 暂存邮箱数据结构

定义于 `intel.c:39-107`：

```c
/* MMIO 寄存器偏移 */
#define MBOX_CONTROL_OFFSET   0x0    // 控制寄存器
#define MBOX_STATUS_OFFSET    0x4    // 状态寄存器
#define MBOX_WRDATA_OFFSET    0x8    // 写数据寄存器
#define MBOX_RDDATA_OFFSET    0xc    // 读数据寄存器

/* 控制位 */
#define MASK_MBOX_CTRL_ABORT  BIT(0)  // 中止当前操作
#define MASK_MBOX_CTRL_GO     BIT(31) // 触发传输

/* 状态位 */
#define MASK_MBOX_STATUS_ERROR BIT(2)  // 操作出错
#define MASK_MBOX_STATUS_READY BIT(31) // 就绪（可接收新数据）

struct staging_state {
    void __iomem  *mmio_base;   // MMIO 映射基地址
    unsigned int   ucode_len;   // 微码总字节数
    unsigned int   chunk_size;  // 每次传输的块大小
    unsigned int   bytes_sent;  // 已传输字节数
    unsigned int   offset;      // 当前微码偏移
};
```

### 26.3 暂存传输流程

```
microcode_ops->stage_microcode()     [intel.c 中实现]
    |
    +-- 通过 MMIO 发送邮箱头部（MBOX_HEADER）
    |   header = vendor_id | (MBOX_OBJ_STAGING << 16) | (size/4 << 32)
    |
    +-- 等待邮箱就绪（MASK_MBOX_STATUS_READY，超时 10s）
    |
    +-- 分块传输微码数据：
    |   while (bytes_sent < ucode_len):
    |       chunk = min(chunk_size, remaining)
    |       writel(data[offset..offset+chunk], MBOX_WRDATA)
    |       writel(MASK_MBOX_CTRL_GO, MBOX_CONTROL)
    |       等待状态就绪
    |
    +-- 发送 MBOX_CMD_LOAD 命令触发暂存
    |
    +-- 实际 apply_microcode() 时：
        从暂存区加载（无需再次传输数据，显著减少停机时间）
```

超时常量 `MBOX_XACTION_TIMEOUT_MS = 10000ms`（`intel.c:69`），防止硬件无响应导致挂起。

---

## 27. PSCI 与固件调用接口（ARM）

### 27.1 PSCI 概述

PSCI（Power State Coordination Interface，电源状态协调接口）是 ARM 架构的固件调用标准，定义了操作系统与底层固件（TrustZone/EL3 安全监视器、Hypervisor）之间的标准化接口，用于 CPU 电源管理操作。

PSCI 实现位于 `drivers/firmware/psci/psci.c`，通过 SMC（Secure Monitor Call）或 HVC（Hypervisor Call）指令与固件通信。

### 27.2 PSCI 调用机制

```c
/* 两种调用方式，根据固件配置选择（psci.c:52）*/
typedef unsigned long (psci_fn)(unsigned long, unsigned long,
                                unsigned long, unsigned long);
static psci_fn *invoke_psci_fn;

/* HVC 调用（Hypervisor Call，EL2 级别）*/
static __always_inline unsigned long
__invoke_psci_fn_hvc(unsigned long function_id,
                     unsigned long arg0, unsigned long arg1,
                     unsigned long arg2)
{
    struct arm_smccc_res res;
    arm_smccc_hvc(function_id, arg0, arg1, arg2, 0, 0, 0, 0, &res);
    return res.a0;
}

/* SMC 调用（Secure Monitor Call，EL3 级别）*/
static __always_inline unsigned long
__invoke_psci_fn_smc(unsigned long function_id,
                     unsigned long arg0, unsigned long arg1,
                     unsigned long arg2)
{
    struct arm_smccc_res res;
    arm_smccc_smc(function_id, arg0, arg1, arg2, 0, 0, 0, 0, &res);
    return res.a0;
}
```

### 27.3 PSCI 功能码

标准 PSCI 功能（从 `include/uapi/linux/psci.h` 衍生）：

```
PSCI 0.2 核心功能：
  PSCI_0_2_FN_PSCI_VERSION    = 0x84000000  查询 PSCI 版本
  PSCI_0_2_FN_CPU_SUSPEND     = 0x84000001  CPU 暂停（进入低功耗）
  PSCI_0_2_FN_CPU_OFF         = 0x84000002  CPU 下线
  PSCI_0_2_FN_CPU_ON          = 0x84000003  CPU 上线
  PSCI_0_2_FN_AFFINITY_INFO   = 0x84000004  查询亲和性级别状态
  PSCI_0_2_FN_SYSTEM_OFF      = 0x84000008  系统关机
  PSCI_0_2_FN_SYSTEM_RESET    = 0x84000009  系统复位

PSCI 1.0 新增功能：
  PSCI_1_0_FN_PSCI_FEATURES   = 0x8400000A  查询特性支持
  PSCI_1_0_FN_SET_SUSPEND_MODE= 0x8400000F  设置暂停模式（PC/OSI）
  PSCI_1_0_FN_STAT_RESIDENCY  = 0x84000010  统计驻留时间
  PSCI_1_0_FN_STAT_COUNT      = 0x84000011  统计进入次数
```

### 27.4 PSCI 与固件加载的关系

PSCI 本身不涉及传统意义上的固件文件加载，但在 ARM 系统的固件生态中占有重要位置：

```
ARM 固件层次结构与 Linux 交互：

  ┌──────────────────────────────────────────────────────┐
  │  EL3 安全监视器（ATF/OP-TEE）                        │
  │  - 处理 PSCI SMC 调用                                │
  │  - 管理 TrustZone 安全世界                            │
  │  - 固件由 U-Boot/UEFI 在引导时加载，不经 Linux 加载  │
  └──────────────────────────────────────────────────────┘
            ^
            | SMC 指令（PSCI 调用）
            |
  ┌─────────┴────────────────────────────────────────────┐
  │  Linux 内核 EL1                                      │
  │  - psci.c: invoke_psci_fn() 发起 PSCI 调用           │
  │  - ARM CPU 热插拔通过 PSCI CPU_ON/CPU_OFF 实现       │
  │  - 系统挂起/恢复通过 PSCI CPU_SUSPEND 实现           │
  └──────────────────────────────────────────────────────┘
```

PSCI 对 Linux 固件加载子系统的间接影响：
- ARM 平台的 SoC 固件（如 Mali GPU 固件、WiFi 固件）通过标准 `request_firmware()` 加载
- PSCI CPU_ON 调用会触发 AP CPU 上线流程，进而触发相应驱动的 `probe()` 和固件请求

### 27.5 OSI（OS-Initiated）模式

PSCI 1.0 引入了 OSI（OS-Initiated suspend）模式，允许操作系统直接管理多核系统的电源状态，不需要固件协调（`psci.c:161-174`）：

```c
int psci_set_osi_mode(bool enable)
{
    unsigned long suspend_mode;
    int err;

    suspend_mode = enable ? PSCI_1_0_SUSPEND_MODE_OSI :
                    PSCI_1_0_SUSPEND_MODE_PC;

    err = invoke_psci_fn(PSCI_1_0_FN_SET_SUSPEND_MODE,
                         suspend_mode, 0, 0);
    return psci_to_linux_errno(err);
}
```

OSI 模式与固件加载的关联：在 OSI 模式下，Linux 可以更精细地控制核心下线时机，避免固件加载被意外的核心掉线打断。

---

## 28. 固件版本管理与回滚保护策略

### 28.1 多层次版本管理体系

Linux 固件生态中的版本管理横跨多个层次，各层次相互配合：

```
版本管理层次（由底到上）：

┌──────────────────────────────────────────────────────────┐
│  硬件层：处理器内置版本控制                              │
│  - x86 CPU: MSR_IA32_UCODE_REV (MSR 0x8B)               │
│    rdmsr 0x8b -> 高 32 位为当前微码版本                  │
│  - UEFI 固件: ESRT lowest_supported_fw_version           │
│    UpdateCapsule() 拒绝降级到此版本以下                  │
└──────────────────────────────────────────────────────────┘
                    |
┌───────────────────v──────────────────────────────────────┐
│  内核层：microcode 版本追踪                              │
│  - boot_cpu_data.microcode: 当前 BSP 微码版本             │
│  - cpu_data(cpu).microcode: 每个 CPU 的版本              │
│  - ucode_cpu_info[cpu].cpu_sig.rev: 详细签名信息         │
│                                                          │
│  AMD 特殊截止版本（get_cutoff_revision(), amd.c:189）：  │
│    某些型号的处理器不允许降级到特定版本以下（final_levels）│
└──────────────────────────────────────────────────────────┘
                    |
┌───────────────────v──────────────────────────────────────┐
│  文件系统层：linux-firmware 包版本管理                    │
│  /lib/firmware/：固件文件的文件系统版本控制              │
│  /lib/firmware/updates/：优先级更高的更新目录            │
│  /lib/firmware/<kernel-version>/：内核版本特定固件       │
└──────────────────────────────────────────────────────────┘
                    |
┌───────────────────v──────────────────────────────────────┐
│  用户空间层：包管理器版本约束                             │
│  - dpkg/rpm 追踪 linux-firmware 包版本                   │
│  - fwupd 管理 UEFI Capsule 更新历史                      │
│  - /sys/firmware/efi/esrt/ 提供版本查询接口              │
└──────────────────────────────────────────────────────────┘
```

### 28.2 AMD 微码的 final_levels 机制

某些 AMD CPU 型号存在已知的"终态"微码版本——该版本之后的微码会引发兼容性问题，因此被列为禁止更新的最终版本（`core.c:78-83`）：

```c
/* 这些版本号不允许被更新覆盖 */
static u32 final_levels[] = {
    0x01000098,
    0x0100009f,
    0x010000af,
    0,  /* T-101 terminator: 零值结束标记 */
};
```

在 `microcode_loader_disabled()` 中检查（`core.c:94-111`）：
```c
static bool amd_check_current_patch_level(void)
{
    u32 lvl, dummy;
    native_rdmsr(MSR_AMD64_PATCH_LEVEL, lvl, dummy);

    for (i = 0; final_levels[i]; i++) {
        if (lvl == final_levels[i])
            return true;  // 当前版本是终态版本，禁止更新
    }
    return false;
}
```

### 28.3 Intel 微码的版本比较

Intel 微码版本比较在扫描过程中进行（`intel.c:312-360`）：

```
scan_microcode(data, size, uci, save)
    |
    +-- 遍历容器中所有微码补丁：
    |   for each mc_header in data:
    |       intel_microcode_sanity_check(mc_header)  // 完整性检查
    |       intel_find_matching_signature(mc, &uci->cpu_sig)  // 签名匹配
    |       |
    |       +-- 版本比较：
    |           mc_header->rev > cur_rev ?  选用更新版本
    |           mc_header->rev < min_rev ?  若 force_minrev，拒绝过低版本
    |           mc_header->rev == cur_rev ? 已是最新，跳过
    |
    +-- 返回最优匹配的补丁指针
```

`force_minrev` 全局变量（`core.c:48`）：若启用，拒绝加载低于最小安全版本的微码，防止系统因降级而暴露已知漏洞。可通过内核命令行 `microcode=force_minrev` 开启。

### 28.4 固件 ABI 版本与驱动兼容性

除了安全版本管理外，驱动与固件之间还存在 ABI 兼容性问题。常见模式：

```c
/* 驱动检查固件 API 版本（以 iwlwifi 为例概念）*/
static int driver_check_fw_version(const struct firmware *fw)
{
    struct fw_header *hdr = (void *)fw->data;

    /* 检查魔数 */
    if (le32_to_cpu(hdr->magic) != DRIVER_FW_MAGIC)
        return -EINVAL;

    /* 检查 API 版本范围 */
    if (le32_to_cpu(hdr->api_version) < DRIVER_MIN_API_VERSION) {
        dev_err(dev, "firmware API too old (%d < %d)\n",
                le32_to_cpu(hdr->api_version),
                DRIVER_MIN_API_VERSION);
        return -EINVAL;
    }

    if (le32_to_cpu(hdr->api_version) > DRIVER_MAX_API_VERSION) {
        dev_warn(dev, "firmware API newer than driver (%d > %d)\n",
                 le32_to_cpu(hdr->api_version),
                 DRIVER_MAX_API_VERSION);
        /* 通常允许向前兼容 */
    }

    return 0;
}
```

这种版本协商完全由驱动自己处理，固件加载子系统不介入业务逻辑层的版本管理。

---

## 29. 固件加载性能优化与实践

### 29.1 并发加载的性能分析

`request_firmware_nowait()` 结合内核异步机制可实现真正的并发加载：

```
多设备并发固件加载场景：

设备 A (iwlwifi)                 设备 B (amdgpu)
    |                                 |
    | request_firmware_nowait()       | request_firmware_nowait()
    |   schedule_work(&fw_work_A)     |   schedule_work(&fw_work_B)
    |                                 |
    v                                 v
[工作队列线程 1]               [工作队列线程 2]
  _request_firmware(fw_A.bin)    _request_firmware(gpu.bin)
  alloc_lookup_fw_priv()         alloc_lookup_fw_priv()
  fw_get_filesystem_firmware()   fw_get_filesystem_firmware()
  (I/O 并行进行)                 (I/O 并行进行)
    |                                 |
    v                                 v
  cont_A(fw, ctx_A)              cont_B(fw, ctx_B)
  驱动初始化                     驱动初始化
```

关键：两个不同名称的固件请求完全并行，互不阻塞。只有请求**相同名称**固件时才会 batching（共享 `fw_priv`）。

### 29.2 固件预加载模式

部分子系统（如无线网络）在用户注册前就预先加载固件：

```c
/* 预取固件的典型模式 */
static int driver_probe(struct device *dev)
{
    /* 方式 1：异步预加载，不阻塞 probe */
    request_firmware_nowait(THIS_MODULE, true,
                            "device/firmware.bin", dev,
                            GFP_KERNEL, drv_data,
                            firmware_load_complete);
    return 0;  // probe 立即返回，设备注册继续

    /* 方式 2：同步等待（如果 probe 中必须使用固件） */
    ret = request_firmware(&fw, "device/firmware.bin", dev);
    if (ret < 0)
        return ret;
    /* ... 使用固件初始化硬件 ... */
    release_firmware(fw);
    return 0;
}
```

### 29.3 `firmware_request_cache()` 的最佳实践

对于 FPGA 等设备，固件一旦烧录就驻留在硬件中，但 Linux 仍需在 suspend 时保留固件副本（用于 resume 时验证或重新烧录）：

```c
/* FPGA 驱动注册固件缓存而不实际加载 */
static int fpga_driver_probe(struct device *dev)
{
    int ret;

    /* 烧录固件（由平台固件完成，驱动只验证状态）*/
    if (!fpga_is_programmed(dev))
        return -ENODEV;  // 固件未烧录，无法工作

    /* 告知内核：如果 suspend，需要缓存这个固件 */
    ret = firmware_request_cache(dev, "fpga/bitstream.bit");
    if (ret)
        dev_warn(dev, "failed to register firmware cache: %d\n", ret);

    return 0;
}
```

### 29.4 大固件的内存优化策略

对于超大固件文件（如 GPU 固件动辄数十 MB），应考虑内存效率：

```
策略对比：

1. 标准 request_firmware()：
   - vmalloc 连续虚拟内存
   - 整个固件常驻内核内存（直到 release_firmware）
   - 适合频繁访问的小固件

2. request_firmware_into_buf()：
   - 使用驱动预分配的 DMA 缓冲区
   - 适合需要 DMA 传输的场景
   - 不进入 fw_cache，节省内存

3. 分段加载 request_partial_firmware_into_buf()：
   - 每次只加载固件的一个片段
   - 适合超大固件的流式写入硬件
   - 减少峰值内存使用

4. CONFIG_FW_LOADER_COMPRESS_ZSTD：
   - 压缩比通常 30-50%
   - 存储和传输带宽减少
   - 解压速度快（比 XZ 快数倍）
   - 适合嵌入式系统磁盘空间受限场景
```

---

## 30. 子系统整体架构与演进总结

### 30.1 固件加载全景图

```
                        固件来源
                           |
   ┌───────────────────────┼──────────────────────────┐
   |                       |                          |
   v                       v                          v
内核内置固件            文件系统                  EFI 嵌入固件
(builtin/main.c)    /lib/firmware/             (embedded-firmware.c)
   |                (main.c:488)                (fallback_platform.c)
   |                    |                           |
   |              ┌─────┴──────┐                   |
   |              |            |                   |
   |            原始         压缩(.zst/.xz)         |
   |         (直接读取)     (解压后使用)            |
   |                                               |
   └──────────────────┬────────────────────────────┘
                      |
                      v
              fw_priv（数据缓冲区）
              fw_state（状态机）
              fw_cache（全局缓存）
                      |
         ┌────────────┴──────────────────────┐
         |                                   |
    文件系统加载失败                         加载成功
         |                                   |
         v                                   v
  sysfs fallback                      assign_fw()
  (fallback.c)                        devres 绑定
         |                            fw_cache 登记
         | uevent                           |
         v                                  v
      udevd                          struct firmware
   echo 1 > loading                  .data / .size
   write data                        返回给驱动
   echo 0 > loading
         |
         v
   fw_state_done()


                       电源管理路径
                            |
              PM_SUSPEND_PREPARE / PM_HIBERNATION_PREPARE
                            |
                   device_cache_fw_images()
                            |
               对每个注册了 devres 的设备
               并行 cache_firmware()
               将固件保留在内核内存中
                            |
                       syscore_suspend()
                            |
                     suspend/hibernate
                            |
                       PM_POST_*
                            |
                   10s 延迟释放缓存
```

### 30.2 关键设计决策回顾

| 设计决策 | 理由 | 代价 |
|----------|------|------|
| `vmalloc` 而非 `kmalloc` | 固件通常数 MB，vmalloc 无连续物理内存要求 | 内核虚拟地址空间消耗 |
| 分页缓冲区（sysfs 路径） | 避免大块 vmalloc，逐页增长 | 最终需 vmap 映射，TLB 压力 |
| PM notifier + 10s 延迟释放 | 允许快速连续的 suspend/resume 不需重新加载 | suspend 前额外内存占用 |
| async_schedule_domain 并行缓存 | 多设备固件并行缓存，减少 suspend 延迟 | 需要正确同步域管理 |
| init_mount_ns 读取固件 | 容器化环境中固件仍从宿主机目录加载 | 不适用容器内独立固件库 |
| `scoped_with_kernel_creds()` | 驱动 probe 可能在用户上下文中被调用 | 临时提升权限的安全风险（已通过路径检查缓解） |
| `complete_all()` 而非 `complete()` | 支持 batching 中多个等待者同时唤醒 | 所有等待者在同一时刻竞争后续处理 |

### 30.3 子系统与其他内核子系统的依赖关系

```
固件加载子系统依赖：

  VFS 层
    kernel_read_file_from_path_initns()
    -> 依赖 VFS/挂载命名空间

  安全框架
    security_kernel_read_file()
    security_kernel_load_data()
    -> 依赖 LSM 框架（SELinux、AppArmor、IMA）

  电源管理
    register_pm_notifier()
    register_syscore_ops()
    dpm_for_each_dev()
    -> 依赖 PM 核心框架

  设备模型
    devres_alloc/add/find/for_each_res()
    device_add/del()
    kobject_uevent()
    -> 依赖设备模型和 kobject 框架

  内存管理
    vmalloc/vfree/vmap/vunmap
    alloc_page/free_page
    kzalloc/kfree
    -> 依赖 MM 子系统

  压缩库
    zstd_*, xz_dec_*
    -> 依赖 lib/zstd, lib/xz

  异步执行
    async_schedule_domain()
    async_synchronize_full_domain()
    -> 依赖 async.h 异步执行框架
```

### 30.4 历史演进与未来展望

固件加载子系统从最初的简单文件读取，经历了多个重要演进阶段：

1. **早期（2.6 时代）**：仅支持 sysfs fallback，需要 udev 参与所有固件加载
2. **直接文件系统加载（3.x）**：引入 `kernel_read_file_from_path_initns()`，大多数情况下无需 udev
3. **压缩固件支持（5.x）**：XZ 和 ZSTD 支持，节省磁盘空间
4. **EFI 嵌入固件（5.4+）**：支持从 UEFI 固件体积提取设备固件
5. **固件上传接口（5.16+）**：`CONFIG_FW_UPLOAD`，支持向硬件写入固件
6. **ZSTD 优先（6.x）**：ZSTD 解压速度远超 XZ，逐渐成为首选压缩格式

未来可能的演进方向：
- 固件数字签名验证与 IMA 更紧密集成
- 基于 io_uring 的异步固件 I/O
- 固件版本数据库与自动兼容性检查
- 更细粒度的固件访问控制（per-device 策略）

---

*由 Claude Code 分析生成*

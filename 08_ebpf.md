# Linux eBPF 子系统深度解析

> 基于 Linux Kernel 源码深度分析
> 路径：`kernel/bpf/` | `include/linux/bpf.h` | `include/uapi/linux/bpf.h`
> 内核版本：Linux 7.0-rc（master 分支，2026年）

---

## 目录

1. [历史演进与架构概览](#1-历史演进与架构概览)
2. [BPF 指令集与虚拟机](#2-bpf-指令集与虚拟机)
3. [Verifier 安全验证器](#3-verifier-安全验证器)
4. [JIT 编译器](#4-jit-编译器)
5. [Map 类型深度解析](#5-map-类型深度解析)
6. [BTF 与 CO-RE](#6-btf-与-co-re)
7. [程序类型全景](#7-程序类型全景)
8. [Helper 函数体系](#8-helper-函数体系)
9. [BPF 程序生命周期](#9-bpf-程序生命周期)
10. [安全模型](#10-安全模型)

---

## 1. 历史演进与架构概览

### 1.1 从 cBPF 到 eBPF

**经典 BPF（cBPF）** 诞生于 1992 年，由 McCanne 和 Jacobson 在 BSD 系统中提出，核心思想是将用户定义的过滤规则直接在内核执行，避免将所有数据包拷贝到用户态。Linux 2.1.75（1997年）引入了 cBPF 实现，用于 `tcpdump`、`iptables` 中的 socket filter。

cBPF 是精简虚拟机：只有 2 个寄存器（A 累加器、X 辅助寄存器），32 位指令，固定用于网络过滤。

**2014 年，Alexei Starovoitov 提出 eBPF**，彻底重新设计内部表示：

```
cBPF (经典)                     eBPF (扩展)
+----------------------+         +----------------------------------+
| 2 个寄存器            |  --->   | 11 个 64 位寄存器 (r0-r10)       |
| 32 位指令宽            |         | 64 位固定宽度指令（8 字节）        |
| 仅网络过滤             |         | 通用（网络/追踪/安全/调度）         |
| 无 Map 支持            |         | 30+ Map 类型的丰富数据结构         |
| 解释器执行             |         | JIT 编译为本机机器码               |
| 无 Helper 函数         |         | 200+ Helper 函数接口               |
+----------------------+         +----------------------------------+
```

关键里程碑：

| 年份 | 内核版本 | 事件 |
|------|---------|------|
| 2014 | 3.18 | eBPF 基础架构：Map、socket filter |
| 2015 | 4.1  | perf event、kprobe BPF 支持 |
| 2016 | 4.8  | XDP（eXpress Data Path）引入 |
| 2018 | 4.18 | BTF（BPF Type Format）类型信息 |
| 2019 | 5.2  | BPF trampolines、fentry/fexit |
| 2020 | 5.7  | BPF LSM、CAP_BPF 独立 capability |
| 2021 | 5.13 | CO-RE 成熟、BPF skeleton |
| 2022 | 5.17 | 可睡眠 BPF 程序（sleepable） |
| 2023 | 6.4  | BPF arena、sched_ext 调度器 |

### 1.2 整体架构

```
用户空间                              内核空间
============                         =================

  BPF 程序源码 (C)
       |
   Clang/LLVM                        +-----------------+
   编译为 BPF 字节码                  |  BPF 子系统      |
       |                             |                 |
  bpf(2) 系统调用  ------BPF_PROG_LOAD---->  Verifier  |
       |                             |      安全验证    |
  libbpf/ebpf-go                     |        |        |
  高层封装库                          |     JIT 编译    |
       |                             |        |        |
  Map FD / Prog FD                   |  本机机器码运行  |
       |                             |        |        |
   BPF FS 挂载                        |  事件触发执行   |
  /sys/fs/bpf/                       +-----------------+
                                          |
                                    +-----+------+
                                    | Hook 点     |
                                    | XDP/TC/     |
                                    | kprobe/lsm/ |
                                    | tracepoint  |
                                    +-----------+
```

---

## 2. BPF 指令集与虚拟机

### 2.1 寄存器架构

eBPF 拥有 11 个 64 位寄存器，定义在 `include/uapi/linux/bpf.h:62`：

```c
/* include/uapi/linux/bpf.h:62 */
enum {
    BPF_REG_0 = 0,   /* r0  - 返回值寄存器 */
    BPF_REG_1,        /* r1  - 第 1 个参数 */
    BPF_REG_2,        /* r2  - 第 2 个参数 */
    BPF_REG_3,        /* r3  - 第 3 个参数 */
    BPF_REG_4,        /* r4  - 第 4 个参数 */
    BPF_REG_5,        /* r5  - 第 5 个参数 */
    BPF_REG_6,        /* r6  - callee-saved */
    BPF_REG_7,        /* r7  - callee-saved */
    BPF_REG_8,        /* r8  - callee-saved */
    BPF_REG_9,        /* r9  - callee-saved */
    BPF_REG_10,       /* r10 - 只读帧指针（栈顶） */
    __MAX_BPF_REG,
};
#define MAX_BPF_REG __MAX_BPF_REG   /* = 11 */
```

调用约定详解（verifier.c:78-81 注释）：

```
寄存器     x86-64 映射   角色
------     ---------    ----
r0         rax          程序返回值 / Helper 返回值
r1         rdi          参数1（程序入口：ctx 指针，类型 PTR_TO_CTX）
r2         rsi          参数2
r3         rdx          参数3
r4         rcx          参数4
r5         r8           参数5
r6         rbx          callee-saved（子调用后保留）
r7         r13          callee-saved
r8         r14          callee-saved
r9         r15          callee-saved
r10        rbp          只读栈帧指针（BPF 栈基址）
```

**调用约定规则**：
- 调用 Helper 函数之前，参数放入 r1-r5
- Helper 调用返回后，r0 含返回值，r1-r5 被视为已破坏（NOT_INIT）
- r6-r9 跨 Helper 调用保留
- r10 指向 BPF 栈顶，只读，最大 512 字节栈空间

```
BPF 栈帧结构（最大 512 字节）
r10 (rbp)
   |
   +------+  <- r10 + 0   （栈顶，不可访问）
   |      |
   | 512B |  BPF_STACK（MAX_BPF_STACK = 512 字节）
   |      |
   +------+  <- r10 - 512  （栈底）
```

### 2.2 bpf_insn 指令结构

每条 BPF 指令固定 8 字节，定义在 `include/uapi/linux/bpf.h:80`：

```c
/* include/uapi/linux/bpf.h:80 */
struct bpf_insn {
    __u8  code;        /* 操作码（8位） */
    __u8  dst_reg:4;   /* 目标寄存器（4位，0-10） */
    __u8  src_reg:4;   /* 源寄存器（4位，0-10） */
    __s16 off;         /* 有符号偏移（16位，用于内存访问/跳转） */
    __s32 imm;         /* 有符号立即数（32位） */
};
```

指令编码的 `code` 字段分为三个子字段：

```
code 字节位域分解（8位）
+-------+----+---+
| op(4) |src |cls|
+-------+----+---+
  7:4     3   2:0

cls（指令类别，低3位）:
  0x00 = BPF_LD     加载（宽加载）
  0x01 = BPF_LDX    从寄存器加载
  0x02 = BPF_ST     存储立即数
  0x03 = BPF_STX    存储寄存器值
  0x04 = BPF_ALU    32位算术/逻辑
  0x05 = BPF_JMP    跳转（64位比较）
  0x06 = BPF_JMP32  跳转（32位比较）
  0x07 = BPF_ALU64  64位算术/逻辑

src（来源位，第3位）:
  0 = BPF_K  立即数模式
  1 = BPF_X  寄存器模式

op（操作码，高4位）: 随 cls 不同而异
```

64 位宽加载（BPF_LD_IMM64）是特殊的 16 字节双字指令，用于加载 64 位立即数或 Map FD：

```
指令[0]: code=0x18, dst_reg=N, src_reg=BPF_PSEUDO_MAP_FD, off=0, imm=map_fd_lo
指令[1]: code=0x00, dst_reg=0, src_reg=0,                  off=0, imm=map_fd_hi
```

### 2.3 指令分类详解

#### 2.3.1 ALU 指令

64 位 ALU（BPF_ALU64 = 0x07）和 32 位 ALU（BPF_ALU = 0x04），op 字段定义在 `include/uapi/linux/bpf_common.h`：

```
BPF_ADD  = 0x00   dst += src/imm
BPF_SUB  = 0x10   dst -= src/imm
BPF_MUL  = 0x20   dst *= src/imm
BPF_DIV  = 0x30   dst /= src/imm（有符号除零：结果 0）
BPF_OR   = 0x40   dst |= src/imm
BPF_AND  = 0x50   dst &= src/imm
BPF_LSH  = 0x60   dst <<= src/imm
BPF_RSH  = 0x70   dst >>= src/imm（逻辑右移）
BPF_NEG  = 0x80   dst = -dst
BPF_MOD  = 0x90   dst %= src/imm
BPF_XOR  = 0xa0   dst ^= src/imm
BPF_MOV  = 0xb0   dst = src/imm（eBPF 扩展）
BPF_ARSH = 0xc0   dst >>= src/imm（算术右移，符号位扩展）
BPF_END  = 0xd0   字节序转换（BPF_TO_LE / BPF_TO_BE）
```

代码定义（`include/uapi/linux/bpf.h:27-35`）：

```c
/* include/uapi/linux/bpf.h:27 */
#define BPF_MOV   0xb0    /* mov reg to reg */
#define BPF_ARSH  0xc0    /* sign extending arithmetic shift right */
#define BPF_END   0xd0    /* flags for endianness conversion: */
#define BPF_TO_LE 0x00    /* convert to little-endian */
#define BPF_TO_BE 0x08    /* convert to big-endian */
```

#### 2.3.2 跳转指令

跳转指令（BPF_JMP = 0x05，BPF_JMP32 = 0x06）：

```c
/* include/uapi/linux/bpf.h:37-47 */
#define BPF_JNE   0x50    /* jump != */
#define BPF_JLT   0xa0    /* LT is unsigned, '<' */
#define BPF_JLE   0xb0    /* LE is unsigned, '<=' */
#define BPF_JSGT  0x60    /* SGT is signed '>', GT in x86 */
#define BPF_JSGE  0x70    /* SGE is signed '>=', GE in x86 */
#define BPF_JSLT  0xc0    /* SLT is signed, '<' */
#define BPF_JSLE  0xd0    /* SLE is signed, '<=' */
#define BPF_JCOND 0xe0    /* conditional pseudo jumps: may_goto, goto_or_nop */
#define BPF_CALL  0x80    /* function call */
#define BPF_EXIT  0x90    /* function return */
```

跳转格式：`if dst op src/imm goto pc+off`，其中 `off` 为 16 位有符号偏移（相对于下一条指令的偏移指令数）。

`BPF_JA`（无条件跳转）是特殊情况：`off` 为偏移，`imm` 为 0。

#### 2.3.3 内存访问指令

内存加载（BPF_LDX）和存储（BPF_STX/BPF_ST）：

```
大小修饰符（BPF_SIZE，位 4:3）:
  BPF_W  = 0x00   32位 word
  BPF_H  = 0x08   16位 half-word
  BPF_B  = 0x10   8位  byte
  BPF_DW = 0x18   64位 double-word（eBPF 扩展）

模式修饰符（BPF_MODE，位 7:5）:
  BPF_IMM = 0x00  立即数
  BPF_ABS = 0x20  绝对偏移（cBPF 兼容）
  BPF_IND = 0x40  间接偏移（cBPF 兼容）
  BPF_MEM = 0x60  内存访问（常规 load/store）
  BPF_MEMSX = 0x80  符号扩展 load（新增）
  BPF_ATOMIC = 0xc0 原子操作
```

典型指令示例：
```
BPF_LDX_MEM(BPF_W, r2, r1, 4)
  → code=0x61 (BPF_LDX|BPF_W|BPF_MEM), dst=r2, src=r1, off=4
  → r2 = *(u32*)(r1 + 4)

BPF_STX_MEM(BPF_DW, r10, r0, -8)
  → code=0x7b, dst=r10, src=r0, off=-8
  → *(u64*)(r10 - 8) = r0
```

#### 2.3.4 原子操作指令

原子操作通过 `BPF_ATOMIC = 0xc0` 模式实现，`imm` 字段指示操作类型：

```c
/* include/uapi/linux/bpf.h:49-55 */
#define BPF_FETCH    0x01   /* 获取操作（配合其他操作） */
#define BPF_XCHG     (0xe0 | BPF_FETCH)   /* 原子交换 */
#define BPF_CMPXCHG  (0xf0 | BPF_FETCH)   /* compare-and-exchange */
#define BPF_LOAD_ACQ  0x100  /* load-acquire（带 acquire 语义的加载） */
#define BPF_STORE_REL 0x110  /* store-release（带 release 语义的存储） */
```

支持的原子操作：
- `BPF_ADD`：原子加（`atomic_add`）
- `BPF_AND`：原子与
- `BPF_OR`：原子或
- `BPF_XOR`：原子异或
- `BPF_ADD | BPF_FETCH`：原子加并获取旧值（`atomic_fetch_add`）
- `BPF_XCHG`：原子交换（`atomic_xchg`）
- `BPF_CMPXCHG`：比较并交换（`atomic_cmpxchg`），使用 r0 作为期望值
- `BPF_LOAD_ACQ`：带 acquire 语义的 load（最新引入，用于内存顺序保证）
- `BPF_STORE_REL`：带 release 语义的 store

#### 2.3.5 BPF CALL 指令

调用指令分为两种：

**Helper 调用**：`src_reg = BPF_PSEUDO_CALL = 0`，`imm = helper_func_id`
```
BPF_CALL_INSN(BPF_FUNC_map_lookup_elem)
→ code=0x85, src=0, off=0, imm=BPF_FUNC_map_lookup_elem(1)
```

**子程序调用（BPF-to-BPF）**：`src_reg = BPF_PSEUDO_CALL = 1`（注意不同定义），`imm = 目标偏移`

**尾调用**：使用 `bpf_tail_call()` helper，对应 `prog_array_map[index]` 中存储的程序，不消耗额外的调用栈帧，最多允许 33 次链式尾调用。

```
BPF 调用栈限制（MAX_CALL_FRAMES = 8）：
BPF 程序（主）
  └── BPF 子函数 1
        └── BPF 子函数 2
              └── ...（最深 8 层）
                    ↓ 超过 8 层 → verifier 拒绝
```

### 2.4 指令编码总结图

```
BPF 指令（8 字节）
+--------+----+----+--------+----------------+
|  code  |dst |src |  off   |      imm       |
| 8 bits | 4b | 4b | 16 bits|   32 bits      |
+--------+----+----+--------+----------------+

code 解码树：
  cls[2:0] ──┬── 0x04/0x07 (ALU/ALU64)
              │     └── op[7:4]: ADD/SUB/MUL/DIV/OR/AND/MOV/...
              │
              ├── 0x05/0x06 (JMP/JMP32)
              │     └── op[7:4]: JEQ/JNE/JLT/JGT/CALL/EXIT/...
              │
              ├── 0x01 (LDX) → code=BPF_LDX|size|BPF_MEM
              │     r[dst] = *(size*)(r[src] + off)
              │
              ├── 0x02/0x03 (ST/STX) → code=BPF_ST|size|BPF_MEM
              │     *(size*)(r[dst] + off) = imm/r[src]
              │
              └── 0x00 (LD) → BPF_LD|BPF_DW|BPF_IMM
                    64 位立即数加载（双指令）
```

---

## 3. Verifier 安全验证器

Verifier 是 eBPF 安全的核心屏障。每次 `BPF_PROG_LOAD` 都必须通过 verifier 的静态分析，才能进入 JIT 或解释器执行。

### 3.1 验证器架构与两遍扫描

主入口在 `kernel/bpf/verifier.c` 的 `bpf_check()` 函数（syscall.c:3089 调用）。

verifier.c 开头注释（:56-179）详述了整个流程：

```
第一遍（DFS 拓扑排序检查）：
  ┌─────────────────────────────────────────────────┐
  │ 1. 程序长度 ≤ BPF_MAXINSNS (1M 指令)           │
  │ 2. 检测后向边（back-edge）→ 拒绝循环            │
  │    （新版：有界循环通过 may_goto 支持）           │
  │ 3. 所有指令可达（无 dead code）                 │
  │ 4. 跳转目标合法（在指令范围内）                 │
  └─────────────────────────────────────────────────┘
                        |
第二遍（路径状态跟踪）：
  ┌─────────────────────────────────────────────────┐
  │ 从第 0 条指令出发，DFS 遍历所有可能路径         │
  │ 每条指令更新寄存器/栈状态                       │
  │ 分支点：两个分支均压入工作栈                    │
  │ 限制：分析路径总数 ≤ 64K 状态                   │
  └─────────────────────────────────────────────────┘
```

关键复杂度常量（verifier.c:195-196）：
```c
#define BPF_COMPLEXITY_LIMIT_JMP_SEQ  8192
#define BPF_COMPLEXITY_LIMIT_STATES   64
```

### 3.2 bpf_verifier_state 结构

验证器核心状态，定义在 `include/linux/bpf_verifier.h:362`：

```c
/* include/linux/bpf_verifier.h:362 */
struct bpf_verifier_state {
    /* 调用栈追踪：每个 frame 对应一个函数调用帧 */
    struct bpf_func_state *frame[MAX_CALL_FRAMES];  /* 最多 8 层 */
    struct bpf_verifier_state *parent;   /* 父状态（构成树形结构） */

    /* 引用状态（socket、kptr 等需要显式释放的资源） */
    struct bpf_reference_state *refs;
    u32 acquired_refs;       /* 已获取但未释放的引用数 */
    u32 active_locks;        /* 持有的自旋锁数 */
    u32 active_preempt_locks;
    u32 active_irq_id;
    u32 active_rcu_locks;

    u32 branches;            /* 剩余待探索的分支数 */
    u32 insn_idx;            /* 当前指令索引 */
    u32 curframe;            /* 当前活跃帧编号 */

    bool speculative;        /* 是否在推测执行路径中（Spectre 缓解） */
    bool in_sleepable;       /* 程序是否可睡眠 */

    /* 跳转历史（用于回溯精确追踪） */
    struct bpf_jmp_history_entry *jmp_history;
    u32 jmp_history_cnt;
    u32 dfs_depth;
    u32 may_goto_depth;      /* 有界循环计数 */
    struct bpf_verifier_state *equal_state; /* 状态剪枝缓存 */
};
```

每个调用帧（`struct bpf_func_state`，bpf_verifier.h:274）持有：

```c
struct bpf_func_state {
    struct bpf_reg_state regs[MAX_BPF_REG];  /* 11 个寄存器的状态 */
    int callsite;           /* 调用该函数的指令索引 */
    u32 frameno;            /* 帧编号 */
    u32 subprogno;          /* 子程序编号 */
    /* 栈状态：512字节 / 8 = 64 个 slot */
    struct bpf_stack_state *stack;
    int allocated_stack;    /* 已分配栈大小（字节） */
    /* ... */
};
```

### 3.3 寄存器状态与类型系统

每个寄存器的完整状态（`struct bpf_reg_state`）：

```c
/* include/linux/bpf_verifier.h（简化） */
struct bpf_reg_state {
    enum bpf_reg_type type;  /* 类型（见下方枚举） */

    union {
        /* PTR_TO_MAP_VALUE */
        struct {
            struct bpf_map *map_ptr;
            bool map_uid;
        };
        /* PTR_TO_BTF_ID */
        struct {
            struct btf *btf;
            u32 btf_id;
        };
        /* PTR_TO_MEM */
        struct {
            u32 mem_size;
            u32 dynptr_id;
        };
        /* ... */
    };

    struct tnum var_off;    /* 三态数：变量部分的已知位 */
    s64 smin_value;         /* 有符号最小值 */
    s64 smax_value;         /* 有符号最大值 */
    u64 umin_value;         /* 无符号最小值 */
    u64 umax_value;         /* 无符号最大值 */
    s32 s32_min_value;
    s32 s32_max_value;
    u32 u32_min_value;
    u32 u32_max_value;
    u32 id;                 /* 指针 ID（用于别名分析） */
    s32 off;                /* 常量偏移 */
    bool precise;           /* 是否需要精确追踪（用于回溯） */
};
```

**类型枚举**（`include/linux/bpf.h:989`）：

```c
/* include/linux/bpf.h:989 */
enum bpf_reg_type {
    NOT_INIT = 0,        /* 寄存器未初始化（读取→拒绝） */
    SCALAR_VALUE,        /* 标量值（无效指针，可自由算术） */
    PTR_TO_CTX,          /* BPF 程序 context 指针（r1 初始值） */
    CONST_PTR_TO_MAP,    /* 指向 struct bpf_map 的常量指针 */
    PTR_TO_MAP_VALUE,    /* 指向 map 元素值的指针 */
    PTR_TO_MAP_KEY,      /* 指向 map 键的指针 */
    PTR_TO_STACK,        /* 指向栈帧的指针（= r10 + off） */
    PTR_TO_PACKET_META,  /* skb->data - meta_len */
    PTR_TO_PACKET,       /* skb->data（网络数据包指针） */
    PTR_TO_PACKET_END,   /* skb->data + headlen（边界哨兵） */
    PTR_TO_FLOW_KEYS,    /* bpf_flow_keys 结构指针 */
    PTR_TO_SOCKET,       /* struct bpf_sock 指针 */
    PTR_TO_SOCK_COMMON,  /* sock_common 指针 */
    PTR_TO_TCP_SOCK,     /* tcp_sock 指针 */
    PTR_TO_TP_BUFFER,    /* 可写 raw tracepoint 缓冲区 */
    PTR_TO_XDP_SOCK,     /* xdp_sock 结构指针 */
    PTR_TO_BTF_ID,       /* 指向内核 BTF 结构的指针 */
    PTR_TO_MEM,          /* 有效内存区域指针 */
    PTR_TO_ARENA,        /* BPF arena 指针 */
    PTR_TO_BUF,          /* 通用读写缓冲区 */
    PTR_TO_FUNC,         /* BPF 程序函数指针 */
    PTR_TO_INSN,         /* BPF 程序指令指针 */
    CONST_PTR_TO_DYNPTR, /* bpf_dynptr 常量指针 */
    __BPF_REG_TYPE_MAX,
    /* 扩展类型（组合类型标志位） */
    PTR_TO_MAP_VALUE_OR_NULL = PTR_MAYBE_NULL | PTR_TO_MAP_VALUE,
    PTR_TO_SOCKET_OR_NULL    = PTR_MAYBE_NULL | PTR_TO_SOCKET,
    PTR_TO_BTF_ID_OR_NULL    = PTR_MAYBE_NULL | PTR_TO_BTF_ID,
};
```

**类型标志位**（`include/linux/bpf.h:705`）提供更细粒度修饰：

```c
/* include/linux/bpf.h:705 */
enum bpf_type_flag {
    PTR_MAYBE_NULL  = BIT(0 + BPF_BASE_TYPE_BITS),  /* 指针可能为 NULL */
    MEM_RDONLY      = BIT(1 + BPF_BASE_TYPE_BITS),  /* 内存只读 */
    MEM_RINGBUF     = BIT(2 + BPF_BASE_TYPE_BITS),  /* ring buffer 预留内存 */
    MEM_USER        = BIT(3 + BPF_BASE_TYPE_BITS),  /* 用户空间内存 */
    MEM_PERCPU      = BIT(4 + BPF_BASE_TYPE_BITS),  /* per-CPU 内存 */
    OBJ_RELEASE     = BIT(5 + BPF_BASE_TYPE_BITS),  /* 参数将被释放 */
    PTR_UNTRUSTED   = BIT(6 + BPF_BASE_TYPE_BITS),  /* 不可信指针 */
    MEM_UNINIT      = BIT(7 + BPF_BASE_TYPE_BITS),  /* 内存未初始化（输出参数） */
    PTR_TRUSTED     = BIT(12 + BPF_BASE_TYPE_BITS), /* 内核保证有效的指针 */
    MEM_RCU         = BIT(13 + BPF_BASE_TYPE_BITS), /* 需要 RCU 读锁保护 */
    NON_OWN_REF    = BIT(14 + BPF_BASE_TYPE_BITS), /* 非所有权引用 */
    MEM_WRITE       = BIT(18 + BPF_BASE_TYPE_BITS), /* 内存将被写入 */
};
```

### 3.4 值范围追踪（tnum 与 scalar range）

verifier 对每个 `SCALAR_VALUE` 寄存器同时维护两套信息：

**tnum（三态数）**，定义在 `include/linux/tnum.h:14`：

```c
/* include/linux/tnum.h:14 */
struct tnum {
    u64 value;  /* 已知位的值 */
    u64 mask;   /* mask=1 表示该位未知（=0 表示该位已知） */
};
/*
 * 例：value=0b10xx, mask=0b0011
 *   → 该寄存器可能是 8(0b1000), 9(0b1001), 10(0b1010), 11(0b1011)
 *   → 确定已知：bit3=1, bit2=0；未知：bit1, bit0
 */
```

tnum 运算（`include/linux/tnum.h:34-52`）：
```c
struct tnum tnum_add(struct tnum a, struct tnum b);    /* 加法，未知位传播 */
struct tnum tnum_and(struct tnum a, struct tnum b);    /* 位与 */
struct tnum tnum_or(struct tnum a, struct tnum b);     /* 位或 */
struct tnum tnum_lshift(struct tnum a, u8 shift);      /* 左移 */
struct tnum tnum_range(u64 min, u64 max);              /* 范围转 tnum */
bool        tnum_in(struct tnum a, struct tnum b);     /* b 是否是 a 的子集 */
```

**scalar range**：同时追踪有符号/无符号的 32/64 位范围：

```
bpf_reg_state 中的范围字段：
  smin_value / smax_value  → s64 有符号范围
  umin_value / umax_value  → u64 无符号范围
  s32_min_value / s32_max_value → s32 子寄存器有符号范围
  u32_min_value / u32_max_value → u32 子寄存器无符号范围
```

**范围精化示例**：当 verifier 遇到条件跳转 `if r1 < 100 goto +5`：
- true 分支（跳转成立）：`r1.umax_value = min(r1.umax_value, 99)`
- false 分支（不跳转）：`r1.umin_value = max(r1.umin_value, 100)`

### 3.5 栈深度与循环有界性验证

**栈深度**：verifier 跟踪 `bpf_func_state->allocated_stack`，确保不超过 MAX_BPF_STACK（512 字节）。子函数调用不共享栈空间，每个 frame 各自计算。

**循环验证**：传统 eBPF 拒绝所有循环（要求 DAG）。现代内核引入了有界循环支持机制：

```
方法1：有界循环（bounded loops，Linux 5.3+）
  → verifier 通过状态等价检测（states_equal）检测循环
  → 如果当前状态是之前状态的子集，则循环终止
  → 使用 BPF_COMPLEXITY_LIMIT_STATES 防止状态爆炸

方法2：may_goto 指令（Linux 6.x+）
  → BPF_JCOND + BPF_MAY_GOTO（include/uapi/linux/bpf.h:57）
  → verifier 追踪 may_goto_depth，确保有界
  → bpf_verifier_state.may_goto_depth 字段记录深度

方法3：bpf_loop() helper
  → 通过 helper 调用内联的回调函数
  → verifier 追踪 callback_unroll_depth
```

### 3.6 Helper 调用验证

Helper 调用通过 `struct bpf_func_proto` 声明参数约束。验证流程：

```
BPF_CALL insn 遇到时（verifier 内 check_helper_call()）：

1. 查找 proto：
   prog->aux->ops->get_func_proto(func_id, prog)
       ↓
   返回 const struct bpf_func_proto *proto

2. 检查 gpl_only：
   若 proto->gpl_only && !prog 为 GPL 兼容 → 拒绝

3. 逐参数检查（arg1_type ... arg5_type）：
   ARG_CONST_MAP_PTR  → r[i].type == CONST_PTR_TO_MAP
   ARG_PTR_TO_MAP_KEY → r[i].type == PTR_TO_STACK，并检查 [ptr, ptr+key_size) 已初始化
   ARG_PTR_TO_MEM     → 可访问内存（STACK/MAP_VALUE/PACKET 均可）
   ARG_ANYTHING       → 任何已初始化值均可

4. 设置返回类型：
   r0.type = proto->ret_type 对应的 bpf_reg_type
   r1~r5 设为 NOT_INIT（被调用者破坏）
```

verifier.c:115-135 中的注释详细说明了 `bpf_map_lookup_elem` 的验证过程：

```
proto.arg1_type = ARG_CONST_MAP_PTR    → R1 必须是 CONST_PTR_TO_MAP
proto.arg2_type = ARG_PTR_TO_MAP_KEY   → R2 必须是 PTR_TO_STACK，
                                          且 [R2, R2+key_size) 已初始化
proto.ret_type  = RET_PTR_TO_MAP_VALUE_OR_NULL
                                       → 调用后 R0 = PTR_TO_MAP_VALUE_OR_NULL
```

### 3.7 引用追踪与资源管理

verifier 使用 `bpf_reference_state`（bpf_verifier.h:240）追踪需要显式释放的资源：

```c
struct bpf_reference_state {
    enum ref_state_type {
        REF_TYPE_PTR          = (1 << 1),  /* 指针引用（socket/ringbuf 等） */
        REF_TYPE_IRQ          = (1 << 2),  /* 中断禁止状态 */
        REF_TYPE_LOCK         = (1 << 3),  /* 自旋锁 */
        REF_TYPE_RES_LOCK     = (1 << 4),  /* 可恢复锁 */
    } type;
    int id;        /* 唯一引用 ID */
    int insn_idx;  /* 分配指令位置（报错时提示） */
    void *ptr;     /* 锁对象指针（用于匹配 unlock） */
};
```

规则：
- 程序退出时，`acquired_refs` 必须为 0（所有引用已释放）
- `active_locks` 必须为 0（所有锁已解锁）
- `PTR_TO_SOCKET_OR_NULL` 经过 NULL 检查后变为 `PTR_TO_SOCKET`
- 未释放的 socket 引用 → verifier 报错

---

## 4. JIT 编译器

### 4.1 JIT 选择与入口

在 verifier 通过后，`kernel/bpf/syscall.c:3093` 调用：

```c
/* kernel/bpf/syscall.c:3093（bpf_prog_load 内部） */
prog = bpf_prog_select_runtime(prog, &err);
```

`bpf_prog_select_runtime()` 定义在 `kernel/bpf/core.c`，决策逻辑：

```
bpf_prog_select_runtime(prog)
    |
    ├── CONFIG_BPF_JIT_ALWAYS_ON || bpf_jit_enable != 0
    │       ↓
    │   bpf_int_jit_compile(prog)
    │       ↓ 架构相关实现：
    │       arch/x86/net/bpf_jit_comp.c     (x86-64)
    │       arch/arm64/net/bpf_jit_comp.c   (ARM64)
    │       arch/s390/net/bpf_jit_comp.c    (s390)
    │       ...
    │
    └── 无 JIT 支持 → 解释器执行（bpf_prog_run_interpreter）
```

### 4.2 x86-64 JIT 核心逻辑

x86-64 JIT 位于 `arch/x86/net/bpf_jit_comp.c`，核心函数 `bpf_int_jit_compile()`：

```
BPF 字节码 → x86-64 机器码映射（主要规则）：

BPF 寄存器 → x86-64 寄存器映射：
  r0  →  rax    (返回值)
  r1  →  rdi    (arg1)
  r2  →  rsi    (arg2)
  r3  →  rdx    (arg3)
  r4  →  rcx    (arg4)
  r5  →  r8     (arg5)
  r6  →  rbx    (callee-saved)
  r7  →  r13    (callee-saved)
  r8  →  r14    (callee-saved)
  r9  →  r15    (callee-saved)
  r10 →  rbp    (frame pointer)

典型指令翻译：
  BPF_ALU64_REG(BPF_ADD, r1, r2)  →  addq %rsi, %rdi
  BPF_JMP_IMM(BPF_JGT, r0, 100)   →  cmpq $100, %rax; jg +off
  BPF_LDX_MEM(BPF_W, r1, r10, -4) →  movl -4(%rbp), %edi
  BPF_CALL_INSN(helper_id)         →  callq helper_addr
```

**函数序言/尾声（prologue/epilogue）**：

```asm
; BPF JIT 生成的 x86-64 函数序言：
push rbp
mov  rbp, rsp
push r15          ; 保存 callee-saved（对应 r9）
push r14          ; 保存 callee-saved（对应 r8）
push r13          ; 保存 callee-saved（对应 r7）
push rbx          ; 保存 callee-saved（对应 r6）
sub  rsp, <stack_depth>   ; 分配 BPF 栈空间

; 尾声（BPF_EXIT）：
add  rsp, <stack_depth>
pop  rbx
pop  r13
pop  r14
pop  r15
pop  rbp
ret
```

### 4.3 两遍 JIT（dry run + emit）

x86-64 JIT 采用两遍策略处理跳转目标：

```
第一遍（dry run）：
  → 不实际发射机器码
  → 计算每条 BPF 指令对应的机器码偏移（offsets[] 数组）
  → 确定所有跳转目标的绝对地址

第二遍（emit）：
  → 实际将机器码写入可执行内存
  → 使用第一遍计算的 offsets[] 填充跳转偏移
  → 多次迭代直到 offsets[] 稳定（最多 16 次）
```

生成的机器码最终通过 `bpf_jit_binary_alloc()` 分配在模块内存区域（`vmalloc` 空间），并调用 `set_memory_ro()`、`set_memory_x()` 设置权限。

### 4.4 尾调用优化（Tail Call）

尾调用允许 BPF 程序切换到另一个程序执行，不返回原程序，因此不消耗额外栈帧。

```
尾调用机制：
  bpf_tail_call(ctx, prog_array_map, index)
        ↓
  从 prog_array_map 取出 prog_array[index]
        ↓
  JIT 代码中将 return address 保持不变
  直接 jmp 到目标程序 JIT 代码入口
        ↓
  目标程序执行完后直接 ret → 返回原始调用者

约束：
  - 最多允许 33 次（MAX_TAIL_CALL_CNT）连续尾调用
  - 超过限制：丢包/返回错误（避免无限链）
  - 需要通过 BPF_MAP_TYPE_PROG_ARRAY 存储目标程序 FD
  - 尾调用链的每个程序类型必须一致
```

**JIT 中 tail call 实现**（x86-64）：
```asm
; 检查尾调用计数（存于栈偏移处）
mov  eax, [rbp - tail_call_cnt_off]
cmp  eax, MAX_TAIL_CALL_CNT      ; = 33
jae  out                          ; 超限则退出
inc  eax
mov  [rbp - tail_call_cnt_off], eax

; 从 prog_array 读取目标程序 JIT 地址
mov  rax, [prog_array + index*8]  ; 取 bpf_prog 指针
test rax, rax
jz   out                          ; 无程序则退出
mov  rax, [rax + bpf_prog.bpf_func]  ; JIT 入口

; 恢复 callee-saved 寄存器（目标程序会重新保存）
pop  rbx; pop r13; pop r14; pop r15; pop rbp

; 尾调用跳转
add  rsp, <epilogue_offset>
jmp  rax
```

### 4.5 延迟绑定与 prog_array 热更新

`BPF_MAP_TYPE_PROG_ARRAY` 是尾调用的载体，其更新通过 poke 机制实现：

```c
/* include/linux/bpf.h:133 */
/* Prog poke tracking helpers */
int  (*map_poke_track)(struct bpf_map *map, struct bpf_prog_aux *aux);
void (*map_poke_untrack)(struct bpf_map *map, struct bpf_prog_aux *aux);
void (*map_poke_run)(struct bpf_map *map, u32 key,
                    struct bpf_prog *old, struct bpf_prog *new);
```

当 `prog_array[index]` 更新时，`map_poke_run` 遍历所有引用该 map 的 JIT 程序，原地修改其机器码中的跳转目标地址（类似 ftrace 的文本补丁）。

---

## 5. Map 类型深度解析

### 5.1 bpf_map_ops 操作表

所有 BPF Map 通过 `struct bpf_map_ops`（`include/linux/bpf.h:83`）提供统一接口：

```c
/* include/linux/bpf.h:83 */
struct bpf_map_ops {
    /* 用户空间（通过系统调用）可调用 */
    int  (*map_alloc_check)(union bpf_attr *attr);
    struct bpf_map *(*map_alloc)(union bpf_attr *attr);
    void (*map_release)(struct bpf_map *map, struct file *map_file);
    void (*map_free)(struct bpf_map *map);
    int  (*map_get_next_key)(struct bpf_map *map, void *key, void *next_key);

    /* 批量操作 */
    int  (*map_lookup_batch)(...);
    int  (*map_update_batch)(...);
    int  (*map_delete_batch)(...);

    /* BPF 程序和用户空间均可调用 */
    void *(*map_lookup_elem)(struct bpf_map *map, void *key);
    long  (*map_update_elem)(struct bpf_map *map, void *key, void *value, u64 flags);
    long  (*map_delete_elem)(struct bpf_map *map, void *key);
    long  (*map_push_elem)(struct bpf_map *map, void *value, u64 flags);
    long  (*map_pop_elem)(struct bpf_map *map, void *value);
    long  (*map_peek_elem)(struct bpf_map *map, void *value);
    void *(*map_lookup_percpu_elem)(struct bpf_map *map, void *key, u32 cpu);

    /* 直接值访问（用于 JIT inline 优化） */
    int  (*map_direct_value_addr)(const struct bpf_map *map, u64 *imm, u32 off);
    int  (*map_direct_value_meta)(const struct bpf_map *map, u64 imm, u32 *off);

    /* JIT 内联 lookup（map_gen_lookup）*/
    int  (*map_gen_lookup)(struct bpf_map *map, struct bpf_insn *insn_buf);

    /* mmap 支持（ringbuf 等使用）*/
    int  (*map_mmap)(struct bpf_map *map, struct vm_area_struct *vma);

    /* 迭代器支持 */
    const struct bpf_iter_seq_info *iter_seq_info;

    /* BTF 相关 */
    int  (*map_check_btf)(struct bpf_map *map, const struct btf *btf,
                           const struct btf_type *key_type,
                           const struct btf_type *value_type);
    bool (*map_meta_equal)(const struct bpf_map *meta0,
                            const struct bpf_map *meta1);

    u64  (*map_mem_usage)(const struct bpf_map *map);
    int  *map_btf_id;
};
```

### 5.2 struct bpf_map 核心结构

```c
/* include/linux/bpf.h:296 */
struct bpf_map {
    u8 sha[SHA256_DIGEST_SIZE];     /* map 内容哈希（用于验证） */
    const struct bpf_map_ops *ops;  /* 操作函数表 */
    struct bpf_map *inner_map_meta; /* map-in-map 的内层 map 元数据 */

    enum bpf_map_type map_type;     /* map 类型 */
    u32 key_size;                   /* 键大小（字节） */
    u32 value_size;                 /* 值大小（字节） */
    u32 max_entries;                /* 最大元素数 */
    u64 map_extra;                  /* 类型特定额外字段 */
    u32 map_flags;                  /* 创建标志 */
    u32 id;                         /* 全局唯一 ID */
    struct btf_record *record;      /* BTF 字段记录（spin_lock/kptr 等） */
    struct btf *btf;                /* 关联的 BTF 对象 */
    char name[BPF_OBJ_NAME_LEN];   /* map 名称 */
    atomic64_t refcnt;              /* 引用计数 */
    atomic64_t usercnt;             /* 用户空间引用计数 */
    atomic64_t writecnt;            /* 写入计数（并发保护） */
    bool frozen;                    /* 是否冻结（只读）*/
    u64 cookie;                     /* 唯一 cookie */
};
```

### 5.3 完整 Map 类型枚举

来自 `include/uapi/linux/bpf.h:999`：

```c
enum bpf_map_type {
    BPF_MAP_TYPE_UNSPEC,             /* 0: 未指定 */
    BPF_MAP_TYPE_HASH,               /* 通用哈希表 */
    BPF_MAP_TYPE_ARRAY,              /* 数组（索引为键） */
    BPF_MAP_TYPE_PROG_ARRAY,         /* 程序数组（尾调用） */
    BPF_MAP_TYPE_PERF_EVENT_ARRAY,   /* perf event 输出 */
    BPF_MAP_TYPE_PERCPU_HASH,        /* per-CPU 哈希表 */
    BPF_MAP_TYPE_PERCPU_ARRAY,       /* per-CPU 数组 */
    BPF_MAP_TYPE_STACK_TRACE,        /* 调用栈追踪 */
    BPF_MAP_TYPE_CGROUP_ARRAY,       /* cgroup 数组 */
    BPF_MAP_TYPE_LRU_HASH,           /* LRU 哈希表 */
    BPF_MAP_TYPE_LRU_PERCPU_HASH,    /* per-CPU LRU 哈希表 */
    BPF_MAP_TYPE_LPM_TRIE,           /* 最长前缀匹配 Trie（路由表） */
    BPF_MAP_TYPE_ARRAY_OF_MAPS,      /* 内层是数组的 map-in-map */
    BPF_MAP_TYPE_HASH_OF_MAPS,       /* 内层是哈希的 map-in-map */
    BPF_MAP_TYPE_DEVMAP,             /* XDP 设备重定向表 */
    BPF_MAP_TYPE_SOCKMAP,            /* socket 重定向（顺序键） */
    BPF_MAP_TYPE_CPUMAP,             /* CPU 重定向（XDP） */
    BPF_MAP_TYPE_XSKMAP,             /* AF_XDP socket 映射 */
    BPF_MAP_TYPE_SOCKHASH,           /* socket 重定向（哈希键） */
    BPF_MAP_TYPE_CGROUP_STORAGE,     /* cgroup 本地存储 */
    BPF_MAP_TYPE_REUSEPORT_SOCKARRAY,/* SO_REUSEPORT 选择 */
    BPF_MAP_TYPE_PERCPU_CGROUP_STORAGE,
    BPF_MAP_TYPE_QUEUE,              /* FIFO 队列 */
    BPF_MAP_TYPE_STACK,              /* LIFO 栈 */
    BPF_MAP_TYPE_SK_STORAGE,         /* socket 本地存储 */
    BPF_MAP_TYPE_DEVMAP_HASH,        /* 哈希键 devmap */
    BPF_MAP_TYPE_STRUCT_OPS,         /* 结构体操作替换（sched/tcp 等） */
    BPF_MAP_TYPE_RINGBUF,            /* 内核→用户的 ring buffer */
    BPF_MAP_TYPE_INODE_STORAGE,      /* inode 本地存储 */
    BPF_MAP_TYPE_TASK_STORAGE,       /* task_struct 本地存储 */
    BPF_MAP_TYPE_BLOOM_FILTER,       /* 布隆过滤器 */
    BPF_MAP_TYPE_USER_RINGBUF,       /* 用户→内核的 ring buffer */
    BPF_MAP_TYPE_CGRP_STORAGE,       /* cgroup 本地存储（新版） */
    BPF_MAP_TYPE_ARENA,              /* 大块共享内存 arena */
    BPF_MAP_TYPE_INSN_ARRAY,         /* BPF 指令数组（运行时 patch） */
    __MAX_BPF_MAP_TYPE
};
```

### 5.4 Hash Map 实现

实现文件：`kernel/bpf/hashtab.c`

```
BPF_MAP_TYPE_HASH 内部结构：

bpf_htab
  ├── buckets[]          哈希桶数组（2^n 个）
  │     └── hlist_nulls_head   每桶一个链表
  ├── n_buckets           桶数（power of 2）
  ├── elem_size           每个元素大小
  └── htab_elem（每个元素）：
        ├── hash           预计算的哈希值
        ├── key[]          键数据
        └── value[]        值数据

哈希函数：jhash（Jenkins Hash），对 key_size 字节的键计算

查找路径（map_lookup_elem）：
  1. hash = jhash(key, key_size, htab->hashrnd)
  2. bucket = &htab->buckets[hash & (n_buckets - 1)]
  3. RCU 读锁保护：rcu_read_lock()
  4. hlist_nulls_for_each_entry_rcu() 遍历链表
  5. memcmp(elem->key, key, key_size) == 0 → 找到
  6. 返回 elem->value 指针
```

**并发保护**：
- BPF 程序侧：RCU（无锁读，写时加桶锁）
- 用户空间侧：per-bucket spinlock（`htab->buckets[i].lock`）
- 更新操作：先查找，找到则原地更新；未找到则 kmalloc 新元素

### 5.5 Array Map 实现

实现文件：`kernel/bpf/arraymap.c`

```
BPF_MAP_TYPE_ARRAY 内部结构：

bpf_array
  ├── map                  struct bpf_map（通用头）
  ├── elem_size            对齐后的元素大小
  ├── index_mask           n_buckets - 1（用于快速模运算）
  └── value[]              值数组（连续内存，GFP_KERNEL 或预分配）

查找路径（map_lookup_elem）：
  1. index = *(u32*)key
  2. if (index >= map->max_entries) return NULL
  3. return array->value + array->elem_size * index

特性：
  - 无锁：array 访问天然原子（对齐的 word/DWord 操作）
  - JIT 内联优化：map_gen_lookup() 可直接内联查找逻辑，
    避免 helper 调用开销（对常量 index 尤其有效）
  - 不能删除元素（只能将值清零）
  - 遍历：map_get_next_key() 顺序递增 index
```

**Array map 的 JIT 内联**：当 verifier 确认 key 为编译时常量时，JIT 可将 `bpf_map_lookup_elem()` 替换为直接内存访问，消除函数调用开销。

### 5.6 LRU Hash Map

```
BPF_MAP_TYPE_LRU_HASH 内部结构（kernel/bpf/hashtab.c）：

在普通 HASH 基础上添加 LRU 驱逐机制：

htab_lru（包含 bpf_htab）
  ├── common_lru            LRU 链表头（全局）
  │     └── bpf_lru_list    双向链表（MRU 在头，LRU 在尾）
  ├── per_cpu_lru           per-CPU LRU 列表（降低争用）
  └── bpf_lru_node          每个元素附带 LRU 节点

驱逐策略：
  1. 插入时若已满（max_entries）：
     先尝试 per-CPU 的空闲列表
     → 再全局 LRU 尾部驱逐最旧元素
     → 再全局扫描找 unreferenced 元素
  2. 访问时：将元素移动到 LRU 链表头（MRU 端）

per-CPU LRU 减少锁竞争：
  每个 CPU 维护本地小缓存（默认 128 个）
  → 本地 alloc/free 无需全局锁
  → 批量补充/归还到全局列表
```

### 5.7 Ring Buffer Map

```
BPF_MAP_TYPE_RINGBUF（Linux 5.8+，kernel/bpf/ringbuf.c）：

内存布局（一块连续内存，大小为 2^n 页）：
  ┌─────────────────────────────────┐
  │  struct bpf_ringbuf_hdr         │
  │    consumer_pos（用户空间更新）   │
  │    producer_pos（内核更新）       │
  ├─────────────────────────────────┤
  │  data[]（环形缓冲区）             │
  │  容量 = map->max_entries（字节）  │
  └─────────────────────────────────┘
      ↑                   ↑
   consumer_pos        producer_pos
   （用户空间读取位置） （内核写入位置）

写入流程（BPF 程序侧）：
  1. bpf_ringbuf_reserve(map, size, flags)
     → 原子地推进 producer_pos（保留空间）
     → 返回指向预留区域的指针（PTR_TO_MEM | MEM_RINGBUF）
  2. 写入数据到预留区域
  3. bpf_ringbuf_submit(data, flags)
     → 设置记录头的 BPF_RINGBUF_BUSY_BIT 为 0
     → epoll/poll 通知用户空间

读取流程（用户空间）：
  → mmap 映射 data 区域（只读）
  → mmap 映射 consumer_pos 和 producer_pos 页
  → 轮询 producer_pos != consumer_pos
  → 读取记录头（含 length、flags）
  → 更新 consumer_pos

优势：
  - 零拷贝：内核直接写入，用户空间 mmap 读取
  - 无锁预留：原子 CAS 推进 producer_pos
  - 有序：多个并发 reserve 的乱序提交，消费者看到有序数据
```

**对比 perf_event_array**：
```
维度              ringbuf                perf_event_array
------            -------                ----------------
每条目大小        可变                    固定（PAGE_SIZE）
内存拷贝          零拷贝                  一次拷贝
有序保证          全局有序                per-CPU 有序
消费者            单一（用户态进程）       per-CPU（perf）
API               reserve/submit/discard  output（一步）
```

### 5.8 Per-CPU Map

```
BPF_MAP_TYPE_PERCPU_HASH / BPF_MAP_TYPE_PERCPU_ARRAY

每个元素值扩展为 num_possible_cpus() 份：
  value_size 在用户空间看到的是：
    round_up(map->value_size, 8) * num_possible_cpus()

BPF 程序访问（kernel/bpf/syscall.c:141-146）：
  bpf_map_value_size() 函数处理：
    if map->map_type == PERCPU_HASH/ARRAY:
        return round_up(value_size, 8) * num_possible_cpus()

BPF 程序侧访问：
  map_lookup_percpu_elem(map, key, cpu)
    → 返回 cpu 号对应的值指针
  BPF 程序通过 THIS_CPU（隐式当前 CPU）访问，无需锁：
    map_lookup_elem(map, key) → 当前 CPU 的 slot
```

用户空间更新时，`bpf_percpu_hash_update()`（`include/linux/bpf.h:2898`）需要通过 `smp_call_function_single()` 在目标 CPU 执行更新，或通过批量操作。

### 5.9 Map-in-Map

```
BPF_MAP_TYPE_ARRAY_OF_MAPS / BPF_MAP_TYPE_HASH_OF_MAPS

外层 map 的 value 是内层 map 的 FD（存储时转换为指针）：

外层 map（outer）：
  key   → 用户定义的键
  value → struct bpf_map * （内层 map 指针）

使用场景：
  - 动态替换内层 map（无需修改 BPF 程序）
  - 每个网络命名空间一个 map 实例

操作约束（include/linux/bpf.h:161-170）：
  map_meta_equal()：插入内层 map 时，
    verifier 在编译时检查了内层 map 的 key_size/value_size/type
    运行时 map_meta_equal() 确保实际插入的 map 属性一致

  /* include/linux/bpf.h:161 */
  /* map_meta_equal must be implemented for maps that can be
   * used as an inner map. It is a runtime check to ensure
   * an inner map can be inserted to an outer map. */
  bool (*map_meta_equal)(const struct bpf_map *meta0,
                          const struct bpf_map *meta1);
```

### 5.10 bpf_map_update_elem 路径

用户空间调用 `bpf(BPF_MAP_UPDATE_ELEM, ...)` 的完整路径：

```
syscall bpf(BPF_MAP_UPDATE_ELEM)
    ↓
SYSCALL_DEFINE3(bpf) in kernel/bpf/syscall.c
    ↓
map_update_elem(&attr)
    ↓
1. fdget(attr->map_fd) → 获取 map 文件描述符
2. copy_from_user(key, attr->key, map->key_size)
3. copy_from_user(value, attr->value, value_size)
4. bpf_map_write_active_inc(map)   // 标记有写操作
5. bpf_map_is_blocked(map)         // 检查是否冻结
6. map->ops->map_update_elem(map, key, value, attr->flags)
   ↓ 以 HASH 为例：
   htab_map_update_elem()
     ├── hash = jhash(key)
     ├── bucket = &htab->buckets[hash % n]
     ├── spin_lock(&bucket->lock)
     ├── lookup_elem_raw() 查找已有元素
     ├── 若找到 && flags!=BPF_NOEXIST：
     │     copy_map_value(map, elem->value, value)
     ├── 若未找到 && flags!=BPF_EXIST：
     │     alloc_htab_elem() → kmalloc/slab
     │     hlist_nulls_add_head_rcu(&new_elem->hash_node, head)
     └── spin_unlock(&bucket->lock)
7. bpf_map_write_active_dec(map)
```

---

## 6. BTF 与 CO-RE

### 6.1 BTF（BPF Type Format）概述

BTF 是 eBPF 的类型信息系统，相当于精简版的 DWARF，用于在内核中描述数据结构的布局。

BTF 文件格式（`include/uapi/linux/btf.h:11`）：

```c
/* include/uapi/linux/btf.h:11 */
struct btf_header {
    __u16 magic;      /* 0xeB9F：魔数 */
    __u8  version;    /* 版本号（当前 = 1）*/
    __u8  flags;
    __u32 hdr_len;    /* header 长度 */
    /* 以下偏移相对于 header 末尾 */
    __u32 type_off;   /* 类型段偏移 */
    __u32 type_len;   /* 类型段长度 */
    __u32 str_off;    /* 字符串段偏移 */
    __u32 str_len;    /* 字符串段长度 */
};
```

BTF 数据分为三段：
```
+------------------+
|  btf_header      |  固定头部
+------------------+
|  type section    |  类型描述（btf_type 序列）
+------------------+
|  string section  |  所有名称的字符串池
+------------------+
```

### 6.2 btf_type 结构

每个类型条目（`include/uapi/linux/btf.h:31`）：

```c
/* include/uapi/linux/btf.h:31 */
struct btf_type {
    __u32 name_off;  /* 名称在 string section 中的偏移 */
    /* info 字段位域：
     * bits  0-15: vlen（成员数量，如 struct 的 field 数）
     * bits 16-23: 未使用
     * bits 24-28: kind（类型种类，如 int/ptr/struct/enum...）
     * bits 29-30: 未使用
     * bit     31: kind_flag（bitfield、enum 有符号性等）
     */
    __u32 info;
    union {
        __u32 size;  /* INT/ENUM/STRUCT/UNION/DATASEC 的大小（字节） */
        __u32 type;  /* PTR/TYPEDEF/VOLATILE/CONST/RESTRICT/
                       * FUNC/FUNC_PROTO/VAR/DECL_TAG/TYPE_TAG
                       * 引用的 type_id */
    };
};

/* 解码宏 */
#define BTF_INFO_KIND(info)  (((info) >> 24) & 0x1f)   /* 取 kind */
#define BTF_INFO_VLEN(info)  ((info) & 0xffff)           /* 取 vlen */
#define BTF_INFO_KFLAG(info) ((info) >> 31)              /* 取 kind_flag */
```

BTF kind 完整枚举（`include/uapi/linux/btf.h:60`）：

```c
enum {
    BTF_KIND_UNKN      = 0,   /* 未知 */
    BTF_KIND_INT       = 1,   /* 整数（后跟 u32 encoding 字段）*/
    BTF_KIND_PTR       = 2,   /* 指针 */
    BTF_KIND_ARRAY     = 3,   /* 数组（后跟 btf_array）*/
    BTF_KIND_STRUCT    = 4,   /* 结构体（后跟 N 个 btf_member）*/
    BTF_KIND_UNION     = 5,   /* 联合体（后跟 N 个 btf_member）*/
    BTF_KIND_ENUM      = 6,   /* 32位枚举（后跟 N 个 btf_enum）*/
    BTF_KIND_FWD       = 7,   /* 前向声明 */
    BTF_KIND_TYPEDEF   = 8,   /* typedef（type 引用目标）*/
    BTF_KIND_VOLATILE  = 9,   /* volatile 修饰符 */
    BTF_KIND_CONST     = 10,  /* const 修饰符 */
    BTF_KIND_RESTRICT  = 11,  /* restrict 修饰符 */
    BTF_KIND_FUNC      = 12,  /* 函数 */
    BTF_KIND_FUNC_PROTO= 13,  /* 函数原型（后跟 N 个 btf_param）*/
    BTF_KIND_VAR       = 14,  /* 变量（后跟 btf_var）*/
    BTF_KIND_DATASEC   = 15,  /* 数据段（后跟 N 个 btf_var_secinfo）*/
    BTF_KIND_FLOAT     = 16,  /* 浮点数 */
    BTF_KIND_DECL_TAG  = 17,  /* 声明标注（后跟 btf_decl_tag）*/
    BTF_KIND_TYPE_TAG  = 18,  /* 类型标注 */
    BTF_KIND_ENUM64    = 19,  /* 64位枚举 */
    NR_BTF_KINDS,
};
```

### 6.3 struct 成员描述

```c
/* include/uapi/linux/btf.h:123 */
struct btf_member {
    __u32 name_off;  /* 成员名称偏移 */
    __u32 type;      /* 成员类型的 type_id */
    __u32 offset;    /* 位偏移（当 kind_flag=0），或：
                       * 高 8 位 = bitfield 大小，低 24 位 = 位偏移
                       *（当 kind_flag=1，用于 bitfield）*/
};

/* 宏：从 kind_flag=1 的 offset 中提取 bitfield 信息 */
#define BTF_MEMBER_BITFIELD_SIZE(val) ((val) >> 24)
#define BTF_MEMBER_BIT_OFFSET(val)    ((val) & 0xffffff)
```

BTF 类型描述示例（`struct task_struct` 的 `pid` 字段）：
```
type_id=1: BTF_KIND_INT  "int" size=4
type_id=2: BTF_KIND_INT  "pid_t" size=4 (实际是 typedef)
type_id=3: BTF_KIND_STRUCT "task_struct" size=9984
  members:
    [0] name="state"     type=BTF_KIND_LONG  offset=0
    [1] name="pid"       type=type_id(pid_t) offset=2048 (=256 bytes)
    ...
```

### 6.4 CO-RE（Compile Once, Run Everywhere）

CO-RE 解决的问题：同一个 BPF 程序需要在不同内核版本上运行，而内核结构体字段偏移会随版本变化。

```
传统方式（无 CO-RE）：
  BPF 程序硬编码字段偏移
  → 换一个内核版本可能偏移不同 → 读错数据 / 崩溃

CO-RE 方式：
  编译时：Clang 生成 .BTF.ext 段，记录所有字段访问的重定位信息
  加载时：libbpf 读取运行内核的 BTF（/sys/kernel/btf/vmlinux）
           对比编译时 BTF 和运行时 BTF，计算字段偏移差值
           修正 BPF 指令中的偏移立即数
```

**CO-RE 重定位类型**（`libbpf` 端处理）：

```
重定位类型（bpf_core_relo_kind）：
  BYTE_OFFSET    → 字段字节偏移（最常见）
  BYTE_SIZE      → 字段大小（字节）
  FIELD_EXISTS   → 字段是否存在（0/1）
  SIGNED         → 字段是否有符号
  BITFIELD_WIDTH → 位域宽度
  BITFIELD_SHIFT → 位域移位量
  LOCAL_TYPE_ID  → 类型 ID（重定位到目标内核类型）
  TYPE_EXISTS    → 类型是否存在
```

**CO-RE 读取宏**（libbpf 实现的 C 侧）：

```c
/* tools/lib/bpf/bpf_core_read.h */

/* bpf_core_read() - CO-RE 感知的内存读取 */
#define bpf_core_read(dst, sz, src)                          \
    bpf_probe_read_kernel(dst, sz,                           \
        (const void *)__builtin_preserve_access_index(src))

/* bpf_core_field_offset() - 获取字段偏移（运行时 CO-RE 修正） */
#define bpf_core_field_offset(field_spec...)                 \
    __builtin_preserve_field_info(field_spec, BPF_FIELD_BYTE_OFFSET)
```

Clang 的 `__builtin_preserve_access_index()` 和 `__builtin_preserve_field_info()` 会生成 BTF 重定位条目，libbpf 在加载时执行实际的重定位计算。

### 6.5 BTF 在内核中的作用

1. **Map 值结构验证**（`map->ops->map_check_btf()`）：
   - 确保 map value 中的 `bpf_spin_lock`、`bpf_timer`、`kptr` 字段位置正确

2. **kfunc 参数类型检查**：
   - verifier 通过 BTF 验证 kfunc 参数是否匹配

3. **BPF 迭代器**：
   - `BPF_PROG_TYPE_TRACING` 程序通过 BTF 自动获取 tracepoint 参数类型

4. **BPF skeleton 生成**：
   - bpftool 读取程序的 BTF，生成 C 头文件（`xxx.skel.h`），提供类型安全的用户空间接口

---

## 7. 程序类型全景

### 7.1 bpf_prog_type 枚举

来自 `include/uapi/linux/bpf.h:1060`：

```c
/* include/uapi/linux/bpf.h:1060 */
enum bpf_prog_type {
    BPF_PROG_TYPE_UNSPEC,
    BPF_PROG_TYPE_SOCKET_FILTER,      /* 1: socket 过滤器（cBPF 替代品） */
    BPF_PROG_TYPE_KPROBE,             /* 2: kprobe/kretprobe 追踪 */
    BPF_PROG_TYPE_SCHED_CLS,          /* 3: tc clsact（流量分类器） */
    BPF_PROG_TYPE_SCHED_ACT,          /* 4: tc action */
    BPF_PROG_TYPE_TRACEPOINT,         /* 5: 静态 tracepoint */
    BPF_PROG_TYPE_XDP,                /* 6: eXpress Data Path */
    BPF_PROG_TYPE_PERF_EVENT,         /* 7: perf event 采样 */
    BPF_PROG_TYPE_CGROUP_SKB,         /* 8: cgroup 网络包过滤 */
    BPF_PROG_TYPE_CGROUP_SOCK,        /* 9: cgroup socket 操作 */
    BPF_PROG_TYPE_LWT_IN,             /* 10: 轻量级隧道（入站） */
    BPF_PROG_TYPE_LWT_OUT,            /* 11: 轻量级隧道（出站） */
    BPF_PROG_TYPE_LWT_XMIT,          /* 12: 轻量级隧道（发送） */
    BPF_PROG_TYPE_SOCK_OPS,           /* 13: socket 操作事件钩子 */
    BPF_PROG_TYPE_SK_SKB,             /* 14: socket → socket 数据流 */
    BPF_PROG_TYPE_CGROUP_DEVICE,      /* 15: cgroup 设备访问控制 */
    BPF_PROG_TYPE_SK_MSG,             /* 16: sendmsg 数据重定向 */
    BPF_PROG_TYPE_RAW_TRACEPOINT,     /* 17: raw tracepoint（无参数处理） */
    BPF_PROG_TYPE_CGROUP_SOCK_ADDR,   /* 18: cgroup bind/connect 地址修改 */
    BPF_PROG_TYPE_LWT_SEG6LOCAL,      /* 19: SRv6 本地段处理 */
    BPF_PROG_TYPE_LIRC_MODE2,         /* 20: 红外遥控解码 */
    BPF_PROG_TYPE_SK_REUSEPORT,       /* 21: SO_REUSEPORT 负载均衡 */
    BPF_PROG_TYPE_FLOW_DISSECTOR,     /* 22: 流解析器 */
    BPF_PROG_TYPE_CGROUP_SYSCTL,      /* 23: sysctl 读写控制 */
    BPF_PROG_TYPE_RAW_TRACEPOINT_WRITABLE, /* 24: 可写 raw tracepoint */
    BPF_PROG_TYPE_CGROUP_SOCKOPT,     /* 25: setsockopt/getsockopt */
    BPF_PROG_TYPE_TRACING,            /* 26: fentry/fexit/fmod_ret/iter */
    BPF_PROG_TYPE_STRUCT_OPS,         /* 27: 替换内核结构体函数指针 */
    BPF_PROG_TYPE_EXT,                /* 28: BPF 程序扩展替换 */
    BPF_PROG_TYPE_LSM,                /* 29: Linux Security Module 钩子 */
    BPF_PROG_TYPE_SK_LOOKUP,          /* 30: socket 查找 */
    BPF_PROG_TYPE_SYSCALL,            /* 31: 可执行系统调用的 BPF 程序 */
    BPF_PROG_TYPE_NETFILTER,          /* 32: netfilter 钩子 */
    __MAX_BPF_PROG_TYPE                /* 33 */
};
```

### 7.2 XDP 程序

**attach 点**：网卡 RX 驱动层（比 TC 更早），三种模式：
```
XDP_DRV：驱动原生模式（最快，需驱动支持）
XDP_SKB：通用模式（skb 已分配，慢）
XDP_HW ：硬件卸载模式（SmartNIC）
```

**context 结构**：`struct xdp_md`（uapi 侧）/ `struct xdp_buff`（内核侧）：
```c
struct xdp_md {
    __u32 data;          /* 数据起始地址 */
    __u32 data_end;      /* 数据结束地址 */
    __u32 data_meta;     /* 元数据区域（data_meta..data 之间）*/
    __u32 ingress_ifindex;  /* 入口网卡 ifindex */
    __u32 rx_queue_index;   /* RX 队列索引 */
    __u32 egress_ifindex;   /* 出口网卡（重定向用）*/
};
```

**返回值**：
```
XDP_ABORTED = 0   异常退出（触发 xdp_exception 追踪点）
XDP_DROP    = 1   丢包
XDP_PASS    = 2   传递到内核网络栈
XDP_TX      = 3   从同一网卡发送（原路返回）
XDP_REDIRECT = 4  重定向（到另一网卡/CPU/AF_XDP socket）
```

**attach 机制**：通过 `BPF_LINK_CREATE` 或 `bpf(BPF_PROG_ATTACH)` 与网卡关联，内核通过 `dev->xdp_prog` 或 link 机制管理。

### 7.3 TC/cls_bpf 程序

**attach 点**：`BPF_PROG_TYPE_SCHED_CLS`（分类器）和 `BPF_PROG_TYPE_SCHED_ACT`（动作）

**context 结构**：`struct __sk_buff`（对内核 `struct sk_buff` 的 BPF 视图）：
```c
struct __sk_buff {
    __u32 len;          /* 数据包总长度 */
    __u32 pkt_type;     /* 数据包类型（PACKET_HOST 等）*/
    __u32 mark;         /* skb->mark */
    __u32 queue_mapping;
    __u32 protocol;     /* 以太网协议 */
    __u32 vlan_present;
    __u32 vlan_tci;
    __u32 vlan_proto;
    __u32 priority;
    __u32 ingress_ifindex;
    __u32 ifindex;
    __u32 tc_index;
    __u32 cb[5];        /* 控制缓冲区 */
    __u32 hash;
    __u32 tc_classid;
    /* ... 更多字段 */
};
```

**TCX（新一代 TC BPF，Linux 6.4+）**：通过 link 机制管理，支持多程序有序链：
```
attach_type: BPF_TCX_INGRESS / BPF_TCX_EGRESS
可以在同一 hook 点 attach 多个程序（有序链，每个可 PASS/DROP/NEXT）
```

### 7.4 kprobe/tracepoint 程序

**kprobe（BPF_PROG_TYPE_KPROBE）**：
```
attach 点：内核任意函数入口/出口（通过 uprobe 可追踪用户态）
context：struct pt_regs *（寄存器状态快照）

访问函数参数：
  BPF_KPROBE(sys_write, int fd, const char *buf, size_t count)
  → 通过 PT_REGS_PARM1(ctx), PT_REGS_PARM2(ctx), ... 读取
```

**fentry/fexit（BPF_PROG_TYPE_TRACING，Linux 5.5+）**：
```
使用 BPF trampoline 机制，比 kprobe 开销更低：
  - fentry: 函数入口前（可访问参数，类型安全）
  - fexit:  函数返回后（可访问参数 + 返回值）
  - fmod_ret: 可修改返回值（需声明 __attribute__((noinline))）

attach 类型：BPF_TRACE_FENTRY / BPF_TRACE_FEXIT
context：由 BTF 自动推导，参数类型安全
```

**tracepoint（BPF_PROG_TYPE_TRACEPOINT）**：
```
attach 点：内核静态 tracepoint（如 sched:sched_switch）
context：tracepoint 特定的结构体（由 BTF 描述）

RAW_TRACEPOINT（BPF_PROG_TYPE_RAW_TRACEPOINT）：
  → 不经过参数处理，直接获取原始参数
  → 参数为 u64 数组（需手动解释类型）
  → 性能比普通 tracepoint 更高
```

### 7.5 LSM 程序

**BPF LSM（BPF_PROG_TYPE_LSM，Linux 5.7+）**：

```
attach 类型：BPF_LSM_MAC（强制访问控制）/ BPF_LSM_CGROUP

attach 点：LSM hook（security_*.h 中定义的所有 hook 点）
  例：file_open, bprm_check_security, socket_connect, ...

返回值：
  0    → 允许操作（LSM 约定）
  负数 → 拒绝操作（如 -EPERM）

特性：
  - sleepable LSM：BPF_F_SLEEPABLE 标志允许调用可睡眠 helper
  - 多个 LSM 程序通过 link 链叠加：所有程序都被调用，任意一个返回错误则拒绝
```

### 7.6 sched_ext（BPF 调度器，Linux 6.12+）

`BPF_PROG_TYPE_STRUCT_OPS` 的特殊用法，通过替换 `sched_ext_ops` 结构体实现完整的 CPU 调度器：

```
sched_ext_ops 关键回调：
  .enqueue()    → 任务进入就绪队列
  .dispatch()   → 选择下一个运行任务
  .runnable()   → 任务变为可运行状态
  .running()    → 任务开始在 CPU 上运行
  .stopping()   → 任务被调度出 CPU
  .quiescent()  → 任务进入睡眠
  .select_cpu() → 选择运行任务的 CPU

使用场景：
  - 游戏/实时系统的自定义调度策略
  - 机器学习负载的局部性优化
  - 研究性调度算法实验（无需重编译内核）
```

### 7.7 程序类型总览图

```
BPF 程序类型按领域分类：

网络
├── SOCKET_FILTER     socket 过滤
├── SCHED_CLS/ACT     TC 流量控制
├── XDP               数据路径加速
├── SK_SKB            socket 流处理
├── SK_MSG            消息处理
├── SK_REUSEPORT      端口复用负载均衡
├── SK_LOOKUP         socket 查找
├── FLOW_DISSECTOR    流解析
└── NETFILTER         netfilter 集成

cgroup
├── CGROUP_SKB        包过滤
├── CGROUP_SOCK       socket 创建控制
├── CGROUP_SOCK_ADDR  地址修改
├── CGROUP_DEVICE     设备访问
├── CGROUP_SYSCTL     sysctl 控制
└── CGROUP_SOCKOPT    socket 选项

追踪 & 可观测性
├── KPROBE            kprobe/kretprobe
├── TRACEPOINT        静态 tracepoint
├── PERF_EVENT        perf 采样
├── RAW_TRACEPOINT    原始 tracepoint
├── TRACING           fentry/fexit/iter
└── STRUCT_OPS        结构体替换

安全
├── LSM               Linux Security Module
└── SYSCALL           系统调用级别

轻量级隧道（LWT）
├── LWT_IN/OUT/XMIT   隧道封装/解封
└── LWT_SEG6LOCAL     SRv6

其他
├── LIRC_MODE2        红外遥控
└── EXT               BPF 程序扩展替换
```

---

## 8. Helper 函数体系

### 8.1 bpf_func_proto 结构

每个 Helper 函数通过 `struct bpf_func_proto` 声明其接口（`include/linux/bpf.h:924`）：

```c
/* include/linux/bpf.h:924 */
struct bpf_func_proto {
    u64 (*func)(u64 r1, u64 r2, u64 r3, u64 r4, u64 r5);
    bool gpl_only;        /* 是否只允许 GPL 兼容程序使用 */
    bool pkt_access;      /* 是否访问数据包（用于包权限检查）*/
    bool might_sleep;     /* 是否可能睡眠 */
    bool allow_fastcall;  /* 是否支持 bpf_fastcall 约定（不破坏寄存器）*/
    enum bpf_return_type ret_type;  /* 返回值类型 */
    union {
        struct {
            enum bpf_arg_type arg1_type;
            enum bpf_arg_type arg2_type;
            enum bpf_arg_type arg3_type;
            enum bpf_arg_type arg4_type;
            enum bpf_arg_type arg5_type;
        };
        enum bpf_arg_type arg_type[5];
    };
    union {
        struct {
            u32 *arg1_btf_id;
            /* ... arg2-5 */
        };
        u32 *arg_btf_id[5];         /* 各参数的 BTF ID（用于 PTR_TO_BTF_ID 参数）*/
        size_t arg_size[5];         /* 固定大小内存参数的大小 */
    };
    int *ret_btf_id;                 /* 返回值的 BTF ID */
    bool (*allowed)(const struct bpf_prog *prog);  /* 程序类型白名单检查 */
};
```

### 8.2 bpf_map_lookup_elem

```c
/* kernel/bpf/helpers.c（声明在 include/linux/bpf.h:3652） */
extern const struct bpf_func_proto bpf_map_lookup_elem_proto;

/* 运行时实现（以 hash map 为例）：*/
static void *htab_map_lookup_elem(struct bpf_map *map, void *key)
{
    struct htab_elem *l = __htab_map_lookup_elem(map, key);
    if (l)
        return l->key + round_up(map->key_size, 8);
    return NULL;
}

/* proto 定义（伪代码）：*/
const struct bpf_func_proto bpf_map_lookup_elem_proto = {
    .func        = bpf_map_lookup_elem,
    .gpl_only    = false,
    .pkt_access  = false,
    .ret_type    = RET_PTR_TO_MAP_VALUE_OR_NULL,
    .arg1_type   = ARG_CONST_MAP_PTR,     /* r1: 指向 map 的常量指针 */
    .arg2_type   = ARG_PTR_TO_MAP_KEY,    /* r2: 指向键的栈指针 */
};
```

调用路径（BPF 程序中）：
```
BPF 程序执行 BPF_CALL → bpf_map_lookup_elem()
  ↓
map->ops->map_lookup_elem(map, key)  [函数指针分发]
  ↓（HASH map）
__htab_map_lookup_elem() → jhash → 桶遍历 → memcmp
  ↓
返回 elem->value 指针（在 BPF 程序 r0 中）
  ↓
BPF 程序使用 PTR_TO_MAP_VALUE 指针访问数据
```

### 8.3 bpf_perf_event_output

```c
/* 声明：include/linux/bpf.h:3695 */
extern const struct bpf_func_proto bpf_event_output_data_proto;

/* proto：*/
const struct bpf_func_proto bpf_perf_event_output_proto = {
    .func       = bpf_perf_event_output,
    .gpl_only   = true,
    .ret_type   = RET_INTEGER,
    .arg1_type  = ARG_PTR_TO_CTX,
    .arg2_type  = ARG_CONST_MAP_PTR,     /* PERF_EVENT_ARRAY map */
    .arg3_type  = ARG_ANYTHING,           /* flags（BPF_F_CURRENT_CPU 等）*/
    .arg4_type  = ARG_PTR_TO_MEM | MEM_RDONLY,  /* 数据指针 */
    .arg5_type  = ARG_CONST_SIZE_OR_ZERO,        /* 数据大小 */
};

/* 实现要点（kernel/bpf/core.c 中的 bpf_event_output()）：*/
/* 1. 从 PERF_EVENT_ARRAY 获取对应 CPU 的 perf_event */
/* 2. 构造 perf_raw_record，调用 perf_event_output() */
/* 3. 用户态通过 perf_event mmap 环形缓冲区读取 */
```

**vs ringbuf**：`bpf_perf_event_output` 需要 per-CPU perf_event，每条记录经历一次内存拷贝；`bpf_ringbuf_output` 使用 ringbuf map，零拷贝，更适合高频事件。

### 8.4 bpf_probe_read_kernel

```c
/* kernel/trace/bpf_trace.c */
const struct bpf_func_proto bpf_probe_read_kernel_proto = {
    .func       = bpf_probe_read_kernel,
    .gpl_only   = true,
    .ret_type   = RET_INTEGER,
    .arg1_type  = ARG_PTR_TO_UNINIT_MEM,   /* 目标缓冲区（将被写入）*/
    .arg2_type  = ARG_CONST_SIZE_OR_ZERO,  /* 读取字节数 */
    .arg3_type  = ARG_ANYTHING,             /* 内核源地址 */
};

/* 实现：*/
BPF_CALL_3(bpf_probe_read_kernel, void *, dst, u32, size, const void *, unsafe_ptr)
{
    return bpf_probe_read_kernel_common(dst, size, unsafe_ptr);
}
/* 内部使用 copy_from_kernel_nofault()，
   在不触发 page fault 的情况下安全读取内核内存 */
```

**相关 helper 家族**：
```
bpf_probe_read_kernel()        读取内核内存
bpf_probe_read_user()          读取用户空间内存（uprobe 场景）
bpf_probe_read_kernel_str()    读取内核字符串（以 \0 结尾）
bpf_probe_read_user_str()      读取用户空间字符串
bpf_copy_from_user()           可睡眠版本的用户空间读取
bpf_copy_from_user_task()      从特定 task 读取用户空间内存
```

### 8.5 关键 Helper 分类总览

```
Map 操作：
  bpf_map_lookup_elem()         查找
  bpf_map_update_elem()         更新/插入
  bpf_map_delete_elem()         删除
  bpf_map_lookup_and_delete_elem() 原子查删
  bpf_for_each_map_elem()       遍历（回调模式）

时间/系统：
  bpf_ktime_get_ns()            获取 CLOCK_MONOTONIC（纳秒）
  bpf_ktime_get_boot_ns()       获取 CLOCK_BOOTTIME
  bpf_ktime_get_tai_ns()        获取 TAI 时间
  bpf_get_prandom_u32()         伪随机数
  bpf_jiffies64()               获取 jiffies

进程/任务：
  bpf_get_current_pid_tgid()    获取当前 pid/tgid（64位）
  bpf_get_current_uid_gid()     获取当前 uid/gid
  bpf_get_current_comm()        获取进程名（最多 16 字节）
  bpf_get_current_cgroup_id()   获取当前 cgroup v2 ID
  bpf_get_ns_current_pid_tgid() 获取指定 ns 的 pid/tgid

追踪/输出：
  bpf_trace_printk()            调试输出（到 tracefs）
  bpf_perf_event_output()       写入 perf_event ring buffer
  bpf_ringbuf_reserve()         ringbuf 预留空间
  bpf_ringbuf_submit()          ringbuf 提交记录
  bpf_ringbuf_output()          一步写入 ringbuf
  bpf_get_stackid()             获取调用栈 ID
  bpf_get_stack()               获取调用栈详情

网络：
  bpf_skb_load_bytes()          从 skb 读取数据
  bpf_skb_store_bytes()         向 skb 写入数据
  bpf_l3_csum_replace()         更新 L3 校验和
  bpf_l4_csum_replace()         更新 L4 校验和
  bpf_redirect()                重定向数据包
  bpf_redirect_map()            通过 map 重定向（devmap/cpumap）
  bpf_xdp_adjust_head()         调整 XDP headroom
  bpf_skb_pull_data()           拉取 skb 非线性数据

内存/安全：
  bpf_probe_read_kernel()       安全读取内核内存
  bpf_probe_read_user()         安全读取用户内存
  bpf_spin_lock() / unlock()    BPF 自旋锁
  bpf_tail_call()               尾调用
  bpf_loop()                    有界循环（回调）

socket：
  bpf_sk_lookup_tcp()           TCP socket 查找
  bpf_sk_release()              释放 socket 引用
  bpf_sk_fullsock()             获取完整 socket
  bpf_skc_to_tcp_sock()         类型转换（sock_common → tcp_sock）
```

### 8.6 Helper 权限控制

```
权限分为三层：
1. gpl_only = true → 程序必须有 GPL 兼容 license（MODULE_LICENSE）
2. .allowed() 回调 → 程序类型白名单
   例：bpf_probe_read_kernel 只允许 KPROBE/TRACEPOINT/PERF 等
3. CAP_BPF / CAP_SYS_ADMIN → 系统级别权限

helper 与程序类型匹配在 verifier 中：
  ops->get_func_proto(func_id, prog)
  → 根据 prog->type 返回对应 proto 或 NULL
  → NULL → verifier 拒绝
```

---

## 9. BPF 程序生命周期

### 9.1 bpf_prog_load() 完整流程

`kernel/bpf/syscall.c:2871`：

```
用户空间调用：
  bpf(BPF_PROG_LOAD, &attr, sizeof(attr))
         ↓
SYSCALL_DEFINE3(bpf) → __sys_bpf() → bpf_prog_load()
         ↓
1. 权限检查（kernel/bpf/syscall.c:2871 ff.）
   ├── bpf_token_capable() / capable(CAP_BPF)
   └── 检查 prog_type 是否允许

2. 分配 struct bpf_prog
   ├── bpf_prog_alloc(insns_size)
   └── copy_from_user(prog->insns, attr->insns)

3. 设置程序元数据
   ├── prog->type = attr->prog_type
   ├── prog->expected_attach_type = attr->expected_attach_type
   └── bpf_obj_name_cpy(prog->aux->name, attr->prog_name)

4. 安全检查
   └── security_bpf_prog_load() [LSM hook]

5. Verifier（kernel/bpf/syscall.c:3089）
   └── bpf_check(&prog, attr, uattr, uattr_size)
       ├── 第一遍：DAG 检查（DFS）
       ├── 第二遍：状态追踪（所有路径）
       └── Helper 调用验证

6. JIT 编译（syscall.c:3093）
   └── bpf_prog_select_runtime(prog, &err)
       ├── bpf_int_jit_compile(prog) [架构 JIT]
       └── 或 bpf_prog_run_interpreter [解释器]

7. 标记 insn_arrays ready（可运行时 patch 的指令数组）
   └── bpf_prog_mark_insn_arrays_ready()

8. 分配 FD，加入 IDR
   └── bpf_prog_new_fd(prog) → anon_inode_getfd()

9. 返回 FD 给用户空间
```

**verifier 调用路径**（bpf_check 内部主循环）：

```
bpf_check(prog)
  ├── init_reg_state()        初始化 R1=PTR_TO_CTX，R0/R2-R10=NOT_INIT
  ├── do_check_main()
  │     └── do_check()        逐指令处理
  │           ├── check_ld_imm()
  │           ├── check_alu_op()
  │           ├── check_mem_access()  内存访问安全性
  │           ├── check_helper_call() Helper 参数验证
  │           ├── check_cond_jmp_op() 条件跳转，分叉状态
  │           └── push_stack()        新分支压入工作栈
  └── check_subprogs()        子程序验证
```

### 9.2 pin 到 BPF FS

将 BPF 对象（程序或 map）pin 到 `/sys/fs/bpf/` 可以使其生命周期超越创建进程：

```
bpf(BPF_OBJ_PIN, &attr, sizeof(attr))
  attr.bpf_fd   = prog_fd 或 map_fd
  attr.pathname = "/sys/fs/bpf/my_prog"
         ↓
bpf_obj_pin()
  ├── 验证路径在 BPF FS（BPFFS_MAGIC）
  ├── 创建 dentry
  └── 将 bpf_prog/bpf_map 指针存入 dentry->d_fsdata

获取 pin 的对象：
bpf(BPF_OBJ_GET, &attr)
  attr.pathname = "/sys/fs/bpf/my_prog"
         ↓
bpf_obj_get()
  └── 从 BPFFS dentry 读取指针，分配新 FD
```

BPFFS 挂载（通常在 systemd 中完成）：
```bash
mount -t bpf bpffs /sys/fs/bpf
```

**引用计数机制**：
```
bpf_prog 的引用：
  prog->aux->refcnt（percpu_ref）
  ├── 每个打开的 FD 持有一个引用
  ├── 每个 pin 持有一个引用
  ├── 每个 link 持有一个引用
  └── refcnt → 0：bpf_prog_put() → bpf_prog_free()
```

### 9.3 attach/detach 机制

**BPF Link（Linux 5.7+ 推荐方式）**：

```
BPF_LINK_CREATE：
  bpf(BPF_LINK_CREATE, &attr)
  attr.prog_fd      = 程序 FD
  attr.target_fd    = 目标对象 FD（网卡/cgroup/等）
  attr.attach_type  = BPF_XDP / BPF_TCX_INGRESS / ...
         ↓
  返回 link_fd（代表 attach 关系的 FD）

  link_fd 关闭 → 自动 detach
  或 bpf(BPF_LINK_DETACH) 显式 detach

BPF_LINK_UPDATE：
  无需重新 attach，原地替换 link 中的程序（原子操作）
```

**传统 attach 方式（BPF_PROG_ATTACH）**：

```
适用类型：cgroup BPF、flow dissector、sk_lookup 等
bpf(BPF_PROG_ATTACH, &attr)
  attr.target_fd  = cgroup FD
  attr.attach_bpf_fd = prog_fd
  attr.attach_type = BPF_CGROUP_INET_INGRESS
  attr.attach_flags = BPF_F_ALLOW_OVERRIDE 等
```

### 9.4 bpf_prog_put() 与资源清理

```
bpf_prog_put(prog)
  ├── percpu_ref_put(&prog->aux->refcnt)
  └── 当 refcnt 降为 0：
        ↓
      bpf_prog_free_deferred() (在 work queue 中执行)
        ├── bpf_jit_free(prog)         释放 JIT 机器码内存
        ├── bpf_prog_uncharge_memlock() 归还内存限额
        ├── 释放所有 used_maps（bpf_map_put）
        └── kfree(prog)
```

### 9.5 程序生命周期状态机

```
    [用户空间 bpf(BPF_PROG_LOAD)]
              |
              v
    [Verifier 验证中] ──失败──> [拒绝，errno=-EINVAL]
              |
              |成功
              v
    [JIT 编译完成，FD 返回]
              |
              +──────────────────────────+
              |                          |
    [FD 保持打开]                [bpf_obj_pin 到 BPFFS]
              |                          |
    [bpf_link_create attach]     [FD 关闭，pin 维持引用]
              |                          |
    [程序运行中（事件触发执行）]           |
              |                          |
    [link_fd 关闭 → detach]     [BPFFS unlink → 引用释放]
              |                          |
              +──────────────────────────+
              |
              v（引用计数 → 0）
    [bpf_prog_free，资源全部释放]
```

---

## 10. 安全模型

### 10.1 CAP_BPF capability

Linux 5.8 引入了独立的 `CAP_BPF`（capability 39），之前需要 `CAP_SYS_ADMIN`：

```
操作                              所需 capability
-----------------------------------------
BPF_PROG_LOAD（特权程序类型）      CAP_BPF
BPF_MAP_CREATE（特权 map 类型）    CAP_BPF
perf event 采样                   CAP_BPF + CAP_PERFMON
网络管理（XDP/TC）                 CAP_BPF + CAP_NET_ADMIN
kprobe/tracepoint                  CAP_BPF + CAP_PERFMON
socket filter（非特权）            无需特殊 capability

CAP_SYS_ADMIN：
  - 旧内核的后备（同时具有 CAP_BPF 所有权限）
  - 特殊操作：覆盖 verifier 限制（allow_ptr_leaks 等）
```

### 10.2 unprivileged BPF 限制

```c
/* kernel/bpf/syscall.c:68 */
int sysctl_unprivileged_bpf_disabled __read_mostly =
    IS_BUILTIN(CONFIG_BPF_UNPRIV_DEFAULT_OFF) ? 2 : 0;
```

| 值 | 含义 |
|----|------|
| 0  | 允许非特权 BPF（socket filter 类型，受限制） |
| 1  | 禁止非特权 BPF（可通过 sysctl 改回 0） |
| 2  | 永久禁止非特权 BPF（不可逆，内核编译时设置） |

**非特权 BPF 的附加限制**（verifier 强制）：

```
1. 指针泄漏防止：
   - 不允许将指针值暴露为整数（可被用户态读取）
   - bpf_verifier_env->allow_ptr_leaks = false
   - 任何将指针写入 map/perf 的操作 → 拒绝

2. Spectre v1/v4 缓解：
   - bypass_spec_v1 = false → 每个条件跳转后对指针做边界遮蔽
   - bypass_spec_v4 = false → 防止 store-to-load 转发攻击

3. 仅允许特定程序类型：
   - SOCKET_FILTER、CGROUP_SKB 等网络类型
   - 不允许：KPROBE、TRACEPOINT、XDP 等

4. 不允许访问任意内核内存：
   - bpf_probe_read_kernel() 不可用
   - 仅可访问 ctx 和 map value
```

### 10.3 Spectre 缓解

eBPF 是 Spectre 攻击的主要目标（可以用于侧信道读取内核内存）。内核采用多层缓解：

**Spectre v1（边界检查绕过）**：

```
问题：CPU 推测执行越界的数组访问，泄漏数据到缓存

BPF 缓解：
  非特权 BPF：verifier 在每次指针访问前插入"消毒"指令：
    jmp_insn: if r0 > map_value_size goto out
    → 转化为：r0 &= (map_value_size - 1)  // 位遮蔽

  即使推测路径越界，遮蔽后的地址也在安全范围内
```

**Spectre v4（存储转发绕过）**：

```
问题：CPU 推测使用过期的 load 值（store-to-load 转发）

BPF 缓解（特权程序）：
  bypass_spec_v4 = false → verifier 禁止以下模式：
    存储到栈后立即读取（可能被推测绕过）
  若检测到可疑模式 → 拒绝程序
```

### 10.4 seccomp-bpf

seccomp-bpf 使用 **cBPF**（经典 BPF）而非 eBPF，工作在系统调用层面：

```
seccomp 过滤工作流：
  prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, &prog)
         ↓
  内核验证 cBPF 程序（seccomp 专用验证）
         ↓
  进程执行 syscall
         ↓
  seccomp_run_filters(syscall_args)
    → 运行所有已安装的 cBPF 过滤器
    → 返回动作（ALLOW/ERRNO/KILL/TRAP/TRACE）
         ↓
  根据动作决定是否允许 syscall 执行
```

**seccomp 过滤 context**（`struct seccomp_data`）：
```c
struct seccomp_data {
    int   nr;                  /* 系统调用号 */
    __u32 arch;                /* AUDIT_ARCH_xxx（防止 32/64 位绕过）*/
    __u64 instruction_pointer; /* 系统调用指令地址 */
    __u64 args[6];             /* 系统调用参数 */
};
```

**seccomp 返回值**：
```
SECCOMP_RET_KILL_PROCESS  = 0x80000000  立即杀死进程（SIGSYS→不可捕获）
SECCOMP_RET_KILL_THREAD   = 0x00000000  立即杀死线程
SECCOMP_RET_TRAP          = 0x00030000  发送 SIGSYS 信号
SECCOMP_RET_ERRNO         = 0x00050000  返回指定 errno
SECCOMP_RET_USER_NOTIF    = 0x7fc00000  通知 supervisord
SECCOMP_RET_TRACE         = 0x7ff00000  通知 ptracer
SECCOMP_RET_LOG           = 0x7ffc0000  记录日志但允许
SECCOMP_RET_ALLOW         = 0x7fff0000  允许执行
```

**seccomp-bpf 与 eBPF 的区别**：
```
特性              seccomp-bpf           eBPF
----              -----------           ----
指令集            cBPF (经典)           eBPF (扩展)
验证器            seccomp 专用          通用 bpf_check
执行时机          系统调用前            事件触发
capability        PR_SET_SECCOMP        CAP_BPF
Map 支持          无                    有
Helper 函数       无                    丰富
JIT               是                    是
```

### 10.5 BPF Token（Linux 6.9+）

BPF Token 允许将部分 BPF 权限委托给无特权进程，无需授予完整 `CAP_BPF`：

```c
/* include/uapi/linux/bpf.h:888 */
/* BPF_TOKEN_CREATE：从 BPF FS 实例创建 token
 * token 继承 BPF FS 挂载时的 delegation 选项：
 *   delegate_cmds    → 允许哪些 bpf() 命令
 *   delegate_maps    → 允许哪些 map 类型
 *   delegate_progs   → 允许哪些程序类型
 *   delegate_attachs → 允许哪些 attach 类型
 */
```

使用流程：
```
1. 管理员挂载 BPF FS（带 delegation 选项）：
   mount -t bpf none /sys/fs/bpf \
     -o delegate_cmds=BPF_PROG_LOAD \
     -o delegate_progs=BPF_PROG_TYPE_XDP

2. 将挂载点 FD 传给容器/用户进程

3. 用户进程创建 token：
   token_fd = bpf(BPF_TOKEN_CREATE, {bpffs_fd: mount_fd})

4. 后续操作携带 token：
   bpf(BPF_PROG_LOAD, {token_fd: token_fd, ...})
```

Token 的 capability 检查在 token 关联的 **user namespace** 内执行，使 BPF 与容器化环境更友好。

### 10.6 安全加固总结

```
eBPF 安全防护体系：

        用户空间
            |
    [CAP_BPF / CAP_SYS_ADMIN 检查]
            |
    [LSM hook: security_bpf() 等]
            |
    [BPF Token 委托机制]
            |
    ┌───────────────────────────┐
    │       Verifier             │
    │  ├── 类型系统              │
    │  ├── 范围追踪              │
    │  ├── 引用追踪              │
    │  ├── Spectre 缓解插桩      │
    │  └── Helper 权限验证       │
    └───────────────────────────┘
            |（通过 verifier）
    ┌───────────────────────────┐
    │      JIT 执行              │
    │  ├── 只读只执行内存         │
    │  ├── retpoline（推测防护）  │
    │  └── CFI（控制流完整性）    │
    └───────────────────────────┘
            |
    [内核执行，严格沙箱]
```

---

## 附录A：关键源文件速查

| 文件路径 | 说明 |
|---------|------|
| `include/uapi/linux/bpf.h` | BPF UAPI：寄存器、指令、cmd、map/prog 类型枚举 |
| `include/uapi/linux/btf.h` | BTF UAPI：btf_header、btf_type、kind 枚举 |
| `include/linux/bpf.h` | BPF 内核接口：bpf_map_ops、bpf_func_proto、bpf_reg_type |
| `include/linux/bpf_verifier.h` | Verifier 数据结构：bpf_verifier_state、bpf_reg_state |
| `include/linux/tnum.h` | 三态数（tnum）定义与操作 |
| `kernel/bpf/verifier.c` | Verifier 核心实现（最大单文件，约 2 万行）|
| `kernel/bpf/syscall.c` | BPF 系统调用入口（bpf_prog_load、map_create 等）|
| `kernel/bpf/core.c` | BPF 解释器、JIT 选择、prog 管理 |
| `kernel/bpf/hashtab.c` | Hash/LRU Hash map 实现 |
| `kernel/bpf/arraymap.c` | Array/ProgArray map 实现 |
| `kernel/bpf/ringbuf.c` | Ring buffer map 实现 |
| `arch/x86/net/bpf_jit_comp.c` | x86-64 JIT 编译器 |
| `arch/arm64/net/bpf_jit_comp.c` | ARM64 JIT 编译器 |
| `kernel/bpf/helpers.c` | 通用 helper 函数实现 |
| `kernel/trace/bpf_trace.c` | 追踪相关 helper（probe_read 等）|
| `net/core/filter.c` | 网络相关 helper 和 socket filter |

---

## 附录B：BPF 系统调用命令速查

来自 `include/uapi/linux/bpf.h:955`，完整 `enum bpf_cmd`：

```
BPF_MAP_CREATE              创建 map，返回 FD
BPF_MAP_LOOKUP_ELEM         查找 map 元素
BPF_MAP_UPDATE_ELEM         更新/插入 map 元素
BPF_MAP_DELETE_ELEM         删除 map 元素
BPF_MAP_GET_NEXT_KEY        获取下一个键（遍历）
BPF_PROG_LOAD               加载并验证程序，返回 FD
BPF_OBJ_PIN                 将对象 pin 到 BPFFS
BPF_OBJ_GET                 从 BPFFS 路径获取对象 FD
BPF_PROG_ATTACH             传统方式 attach 程序
BPF_PROG_DETACH             传统方式 detach 程序
BPF_PROG_TEST_RUN           测试运行 BPF 程序（不 attach）
BPF_PROG_GET_NEXT_ID        遍历系统中所有程序
BPF_MAP_GET_NEXT_ID         遍历系统中所有 map
BPF_PROG_GET_FD_BY_ID       通过 ID 获取程序 FD
BPF_MAP_GET_FD_BY_ID        通过 ID 获取 map FD
BPF_OBJ_GET_INFO_BY_FD     获取对象详细信息
BPF_PROG_QUERY              查询 cgroup 等 attach 的程序
BPF_RAW_TRACEPOINT_OPEN     打开 raw tracepoint
BPF_BTF_LOAD                加载 BTF 数据
BPF_BTF_GET_FD_BY_ID        通过 ID 获取 BTF FD
BPF_TASK_FD_QUERY           查询 task 的 BPF FD
BPF_MAP_LOOKUP_AND_DELETE_ELEM  原子查找并删除
BPF_MAP_FREEZE              冻结 map（设为只读）
BPF_BTF_GET_NEXT_ID         遍历 BTF 对象
BPF_MAP_LOOKUP_BATCH        批量查找
BPF_MAP_LOOKUP_AND_DELETE_BATCH 批量查找并删除
BPF_MAP_UPDATE_BATCH        批量更新
BPF_MAP_DELETE_BATCH        批量删除
BPF_LINK_CREATE             创建 BPF link（attach）
BPF_LINK_UPDATE             更新 link 中的程序
BPF_LINK_GET_FD_BY_ID       通过 ID 获取 link FD
BPF_LINK_GET_NEXT_ID        遍历 link
BPF_ENABLE_STATS            启用 BPF 运行时统计
BPF_ITER_CREATE             创建 BPF 迭代器
BPF_LINK_DETACH             强制 detach link
BPF_PROG_BIND_MAP           将 map 绑定到程序生命周期
BPF_TOKEN_CREATE            创建 BPF token（权限委托）
BPF_PROG_STREAM_READ_BY_FD  读取程序 BPF stream 数据
BPF_PROG_ASSOC_STRUCT_OPS   关联 BPF 程序与 struct_ops map
```

---

## 附录C：核心数据结构关系图

```
                    bpf_prog
                   /    |    \
              JIT码  insns[]  bpf_prog_aux
                              /      |      \
                        used_maps[] btf  subprog_info[]
                           |
                        bpf_map
                        /      \
                  bpf_map_ops  bpf_map (inner_map_meta)
                      |
            +---------+---------+
            |                   |
      map_lookup_elem    map_update_elem
      (htab/array/etc)  (htab/array/etc)

                    bpf_verifier_env
                         |
                    cur_state ──→ bpf_verifier_state
                                        |
                                  frame[0..7] ──→ bpf_func_state
                                                       |
                                                  regs[0..10] ──→ bpf_reg_state
                                                       |                |
                                                  stack[]         type/tnum/range
                                                  (512B/8)
```

---

*由 Claude Code 分析生成*

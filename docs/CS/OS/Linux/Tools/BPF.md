## Introduction

版本基线 **v7.2.7**。

**BPF**（Berkeley Packet Filter）最早是 1992 年 Steven McCanne 与 Van Jacobson 在论文 *The BSD Packet Filter* 中提出的、运行在内核里的一个**小型寄存器虚拟机 + 包捕获过滤架构**。用户态用一个表达式描述"只收我关心的包"（如 `tcp port 80 and host 10.0.0.1`），经 libpcap 编译成一段字节码下推到内核；内核对每个经过 socket 的数据包执行这段程序，只有命中的包才被拷贝到用户态。

这一"**把过滤逻辑下推到事件源、在内核里安全执行**"的设计是 BPF 的核心思想。它后来被 Linux 吸收并极大扩展：2014 年 Alexei Starovoitov 引入 **extended BPF（eBPF）**，把这个虚拟机从网络包过滤推广到可挂到内核几乎任意事件点的通用可编程引擎。今天说的"BPF"通常泛指这一整套技术，而原始的包过滤字节码被称为 **classic BPF（cBPF）**。

本笔记聚焦 cBPF 的原始模型与 cBPF→eBPF 的演进；eBPF 的指令集、map、verifier、CO-RE、各类 hook 与工具链见 [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)。


<div style="text-align: center;">

![BPF：从 cBPF 包过滤到 eBPF 通用引擎](../img/linux-bpf.svg)

</div>

<p style="text-align: center;">图 1. BPF：从 cBPF 包过滤到 eBPF 通用引擎：左列是 cBPF 的虚拟机与零拷贝数据通路，中列是 eBPF 寄存器、verifier 与 BTF，右列是 hook 点、map 与工具链；底部是 verifier 排障与权限边界。</p>

## Classic BPF Architecture

cBPF 的目标是用最小代价在内核里做包过滤，两大设计要点：

### Packet Filter VM

一个极简的、无副作用的寄存器虚拟机：

- 1 个 32 位累加寄存器 `A`、1 个索引寄存器 `X`；
- 一块临时 scratch memory（`M[0..15]`，每个 32 位）；
- 程序是定长 64 位指令 `struct sock_filter`（`op/jt/jf/k`）：操作码 + 两个跳转偏移（true/false）+ 通用字段 `k`；
- 只能**读**包数据（通过包起始相对偏移），不能写、不能循环、指令条数有上限，保证终止与安全；
- 返回值是"放行多少字节"（`return 0xffffffff` 放行整个包，`return 0` 丢弃）。

补充几条指令集细节，读 libpcap 反汇编或 `tcpdump -d` 输出时会遇到：

- 指令的 `jt`/`jf` 是**相对下一条指令**的 8 位无符号偏移，所以单条跳转跨度最多 255 条；长跳转需要 libpcap 插入辅助 `jmp`；
- 包访问通过 `BPF_LD | BPF_ABS` 等寻址指令完成，越界时内核直接返回 0（丢包）而不是让程序读坏内存——这是"只读 + 边界安全"的最初形态；
- 取协议头依赖"锚定加载" `BPF_LD | BPF_H | BPF_IND`：如先读 Ethernet 类型，再按 IP 头长度跳过变长字段；
- 程序尾部必须 `BPF_RET` 返回一个值，语义是"从包开头截取这么多字节给接收方"（tcpdump 的 snaplen 就来自这里），0 表示不接受；
- 常见编程方式有三种：libpcap 的 `pcap_compile()` 从表达式编译（最常用）、直接手写 `struct sock_filter` 数组 + `SO_ATTACH_FILTER`、用 `seccomp` 复用同一套 cBPF 指令集做系统调用过滤（见 [seccomp](/docs/CS/OS/Linux/Security/seccomp.md)）。

这种"受限指令集 + 保证终止 + 只读取证数据"的沙箱模型，正是后来 eBPF verifier 安全模型的雏形。

### Memory-mapped Filter

论文的另一贡献是包捕获的数据通路：内核把抓包缓冲通过 mmap 暴露给用户态，命中的包直接写入共享环形缓冲，**避免每个包两次系统调用与两次拷贝**。这是 libpcap/[tcpdump](/docs/CS/CN/Tools/tcpdump.md) 高效抓包的基础。

## From cBPF to eBPF

| 维度 | classic BPF (cBPF) | extended BPF (eBPF) |
| --- | --- | --- |
| 年代 | 1992，BSD；Linux 1997（socket filter） | 2014 合入 Linux 3.18 |
| 寄存器 | A + X（2 个） | 10 个 64 位通用寄存器 R0–R9 + 栈 |
| 用途 | 网络包过滤 | tracing、网络、安全、可观测性、调度等通用编程 |
| 附加点 | `SO_ATTACH_FILTER`（socket） | kprobe、tracepoint、perf event、XDP、TC、cgroup、LSM、struct_ops 等 |
| 状态 | 无（纯过滤） | **map** 在程序/内核/用户态间共享状态 |
| 数据 | 只读包 | 可读上下文，部分 hook 可改写/重定向 |
| 安全 | 指令数上限、无循环 | verifier 做可达性/边界/类型检查，有界循环（5.3+） |
| 编译 | libpcap 表达式 → 字节码 | C/BTF，Clang/LLVM → 字节码，CO-RE 可移植 |

在内核里，挂到 socket 的 cBPF 程序会在加载时被**透明翻译成 eBPF**（`bpf_migrate_filter`），因此现代内核实际只有一个 eBPF 执行引擎，cBPF 主要作为兼容接口存在。

迁移（`net/core/filter.c` 的 `bpf_migrate_filter()` / `bpf_convert_filter()`）把 `struct sock_filter` 逐条改写成 eBPF 指令：A/X 映射到 eBPF 寄存器、`BPF_LD ABS` 变成借助 `BPF_LD_ABS` 或辅助函数的上下文访问、返回长度语义保持；之后走标准的 verifier 与 JIT。所以今天内核里**没有两套执行引擎**，cBPF 只是加载接口与语义兼容层——这也是为什么 `seccomp` 虽然历史上用 cBPF，现代实现也复用同一套前/后端。

### Verifier: What It Actually Checks

verifier 不是解释执行器，而是加载前的**静态分析器**，对程序做抽象解释（abstract interpretation）并跟踪每个寄存器的类型与范围：

| 检查 | 典型拒绝原因 |
| :-- | :-- |
| 可达性与终止 | 存在不可达指令、循环无有界证明（5.3+ 支持有界循环，需能证明迭代上限） |
| 寄存器初始化 | 读未初始化寄存器或栈槽 |
| 指针算术 / 边界 | 把标量加到指针超出已知对象边界、直接解引用不可信指针 |
| 上下文访问 | 访问当前程序类型的 `sk_buff`/`xdp_md` 等不允许的字段，或调用不属于该程序类型的 helper |
| 内核写 | 试图写内核内存、修改未授权结构 |
| 调用约定 | 违反 helper 参数类型/被调用者保存寄存器约定、`bpf-to-bpf` 函数调用缺 BTF 签名 |

失败时 `bpf(BPF_PROG_LOAD)` 返回 `EACCES`/`EINVAL`，`log_buf` 里是逐指令的验证轨迹（`bpftool prog load ... 2>&1` 或 libbpf 的 `libbpf_set_print` 可看到）。现代程序几乎都用 BTF + CO-RE，在可移植性与 verifier 可验证性之间取得平衡：结构字段访问由 `__builtin_preserve_access_index` 生成重定位，运行时按目标内核 BTF 修正偏移，无需为每个内核版本重编译。

## Hook Points

从"只能挂 socket"到"无处不在"是 eBPF 的关键扩展，常见事件源：

- **网络**：XDP（驱动层最早处理点）、TC ingress/egress、socket、cgroup sock_ops；
- **tracing**：kprobe/kretprobe（动态函数）、tracepoint（静态稳定点）、fentry/fexit（基于 BTF、低开销）、perf event、USDT（用户态静态探针）；
- **安全 / 控制**：LSM 钩子、cgroup 设备/网络策略、`sched_ext` 调度类（可向 [调度器](/docs/CS/OS/Linux/proc/sche.md)挂载自定义 BPF 调度策略）。

这使得 eBPF 与传统追踪工具高度重叠又彼此协作：

- [ftrace](/docs/CS/OS/Linux/Tools/ftrace.md) 提供 tracepoint/函数钩子基础设施，eBPF 可挂在其上（`bpf_trace_*`）；
- [perf](/docs/CS/OS/Linux/Tools/Perf.md) 的 `perf_event` 是 eBPF 程序的重要触发载体，map 与 sample 通过 perf ring buffer 输出；
- [strace](/docs/CS/OS/Linux/Tools/strace.md) 跟踪系统调用，等价能力可用 eBPF 在 tracepoint:raw_syscalls 上更低开销实现；
- 旧的 DTrace/SystemTap 脚本化内核观测场景，在 Linux 上越来越多被 BCC/bpftrace 取代。

## Toolchain

| 层 | 代表 |
| --- | --- |
| 内核接口 | `bpf(2)` 系统调用、`bpf()` helper、BTF（BPF Type Format） |
| 编译 | Clang/LLVM（`-target bpf`）、libbpf、CO-RE |
| 开发框架 | BCC（Python/Lua 前端）、libbpf-bootstrap |
| 高阶脚本 | bpftrace（awk 风格的一行式追踪） |
| 产品化工具 | BPFtrace、bcc tools、Cilium（网络/安全）、Pixie、Falco 等 |

一个最小可观测例子（bpftrace，一行脚本挂 kprobe 统计 openat 延迟）：

```bash
# 统计 do_sys_openat2 耗时分布（us）
bpftrace -e 'kprobe:do_sys_openat2 { @start[tid] = nsecs; }
             kretprobe:do_sys_openat2 /@start[tid]/ {
                 @us = hist((nsecs - @start[tid]) / 1000); delete(@start[tid]); }'
```

eBPF 程序本身由 `bpf(2)` 的 `BPF_PROG_LOAD` 加载（程序类型 + 指令 + license + 可选 BTF/line_info），map 用 `BPF_MAP_CREATE` 创建；libbpf 把这些封装为 `SEC("kprobe/...")` 段与 skeleton，BCC/bpftrace 则内嵌编译或预编译字节码。容器/生产环境建议用预编译 CO-RE 对象（`cilium/ebpf`、libbpf-bootstrap）而不是运行时现场编译（需要内核头文件与 clang）。

典型的 cBPF 用法（tcpdump 背后）：

```bash
# libpcap 把表达式编译为 cBPF 字节码，挂到抓包 socket
tcpdump -d 'tcp port 80'      # -d 打印汇编形态的过滤程序
tcpdump -dd 'tcp port 80'     # -dd 打印 C 数组形态的 sock_filter
```

## Troubleshooting

| 症状 | 常见根因 | 排查方式 |
| :-- | :-- | :-- |
| `BPF_PROG_LOAD` 失败并提示 permission | 无 `CAP_BPF`/`CAP_SYS_ADMIN`，或 `kernel.unprivileged_bpf_disabled=1/2` | 用 root/带 capability 运行；容器里检查 seccomp 是否允许 `bpf` 系统调用 |
| verifier 报 `R1 invalid mem access` / `invalid stack offset` | 指针未做边界检查、读取未初始化栈、结构体偏移与目标内核 BTF 不符 | 打开 verifier log（`log_level=2`/`bpftool -d`），用 `bpf_probe_read_kernel*`/`BPF_CORE_READ` 读内核结构 |
| 程序加载成功但没数据 | hook 点拼写/程序类型不匹配，或 map 未被读取/ringbuf 未 poll | `bpftool prog list`、`bpftool link list`，确认 attach 成功；ringbuf 用 `bpftool map dump` 或用户态 poll |
| 挂到 kprobe 后机器变慢 | kprobe 触发频率高、每事件拷贝/打印过多 | 改用 fentry/tracepoint 或 `bpf_loop` 聚合；使用 ringbuf 并做采样/过滤 |
| XDP 不生效 | 驱动不支持 native XDP 或接口处于 generic 模式 | `ip link show dev eth0` 查 xdp 状态，`bpftool net show` 看 attach 模式 |
| CO-RE 加载失败找不到 BTF | 内核未开 `CONFIG_DEBUG_INFO_BTF` 或 `/sys/kernel/btf/vmlinux` 缺失 | 查内核配置；无 BTF 时退化为非 CO-RE 或使用带 BTF 的内核 |
| 超过 map 上限 | `RLIMIT_MEMLOCK`（旧内核对 map 内存计入 locked memory）或 map 大小设太大 | `ulimit -l unlimited` 或 map 使用 `BPF_F_MMAPABLE`/memcg 记账；检查 `max_entries` |

## Links

- [Tools](/docs/CS/OS/Linux/Tools/Tools.md)
- [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)
- [ftrace](/docs/CS/OS/Linux/Tools/ftrace.md)
- [perf](/docs/CS/OS/Linux/Tools/Perf.md)
- [strace](/docs/CS/OS/Linux/Tools/strace.md)
- [tcpdump](/docs/CS/CN/Tools/tcpdump.md)
- [DTrace](/docs/CS/OS/Tools/DTrace.md)

## References

1. [The BSD Packet Filter: A New Architecture for User-level Packet Capture](https://www.tcpdump.org/papers/bpf-usenix93.pdf)
2. [Kernel Documentation: BPF Design Q&A](https://docs.kernel.org/bpf/qa.html)
3. [A thorough introduction to eBPF (LWN)](https://lwn.net/Articles/740157/)
4. [Classic BPF (libpcap filter) to extended BPF — kernel docs](https://docs.kernel.org/bpf/classic_vs_extended.html)

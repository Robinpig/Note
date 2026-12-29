## Introduction

内核除了"管资源"，还要能**说清自己发生了什么**、能**在不重编译内核的情况下观察任意函数**、能让**新代码用更安全的语言写**。本页按 Linux 7.2.7 源码讲四块基础设施：**printk**（日志从写到控制台）、**kprobes**（断点式动态插桩）、**ftrace**（函数跟踪与 fentry 框架）、**Rust for Linux**（用 Rust 写内核模块与驱动的最小骨架）。

它们之间不是并列关系：ftrace 是动态追踪的底座，kprobe 在 ftrace 不可用时用断点兜底，BPF trampoline 建立在 ftrace 的 fentry 之上（见 [eBPF](/docs/CS/OS/Linux/eBPF.md)），printk 则是所有路径最后都会用到的"输出通道"。

<div style="text-align: center;">

![内核基础设施](./img/linux-kernel-infra.svg)

</div>

<p style="text-align: center;">图 1. 内核基础设施：四列分别是 printk、kprobes、ftrace 与 Rust for Linux；下方四条线说明它们如何连成观测与扩展底座。</p>

## printk

`printk()` 不是直接写串口，而是三阶段：**记录 → 环形缓冲 → 控制台输出**。

- **记录**：`vprintk_store()` 把格式化后的文本写进 per-cpu 的 `printk_ringbuffer`，每条记录带 `seq`、时间戳、级别（`KERN_*`）与调用者 ID；写者先 `prb_reserve()` 锁定一段，提交后对读者可见。`struct printk_ringbuffer` 由描述符环与文本数据环组成：

```c
struct printk_ringbuffer {
	struct prb_desc_ring	desc_ring;
	struct prb_data_ring	text_data_ring;
	atomic_long_t		fail;
};
```

- **索引**：`/dev/kmsg`、`/proc/kmsg`、`syslog(2)` 从缓冲读；`dmesg` 只是 `syslog` 的封装。缓冲大小由 `CONFIG_LOG_BUF_SHIFT` 与 `log_buf_len=` 决定；
- **控制台**：`console_unlock()` 把还没输出给控制台的记录依次交给已注册的 `struct console::write()`。`console` 结构里除了传统 `write`，7.2.7 还有 **nbcon（non-blocking console）** 回调 `write_atomic` 等：在 panic、NMI、早期启动等不能睡眠的上下文里，通过锁转移与原子写保证日志仍能输出到串口/图形控制台。

关键细节：

- `printk_deferred()` / `printk_ratelimited()`：前者把输出推迟到 safe 上下文，后者限流防日志风暴；
- `console_loglevel`（`/proc/sys/kernel/printk` 第一个数）过滤低于级别（默认 7 以下）的消息；
- `console_flush_on_panic()` 在 panic 时强制 flush，`panic_timeout` 决定是否重启；
- `pstore` / `ramoops` 在重启后保留上次 panic 日志，是嵌入式与服务器崩溃分析的最后手段。

## kprobes

kprobe 允许在任意内核函数/指令地址插入探针。基本机制是 **断点替换**：`register_kprobe()` 把目标地址的首字节保存到 `kprobe->opcode`，写入 `int3`（x86 的 `0xcc`）；CPU 执行到此处触发 `#BP`，`kprobe_int3_handler()` 找到对应 `struct kprobe`，先调 `pre_handler`，再把原指令临时换回并单步执行，最后调 `post_handler`，然后恢复 `int3`。

```c
struct kprobe {
	struct hlist_node hlist;

	/* list of kprobes for multi-handler support */
	struct list_head list;

	/*count the number of times the probe was temporarily disarmed */
	unsigned long nmissed;

	/* location of the probe point */
	kprobe_opcode_t *addr;

	/* Allow user to indicate symbol name of the probe point */
	const char *symbol_name;

	/* Offset into the symbol */
	unsigned int offset;

	/* Called before addr is executed. */
	kprobe_pre_handler_t pre_handler;

	/* Called after addr is executed, unless... */
	kprobe_post_handler_t post_handler;

	/* Saved opcode (which has been replaced with breakpoint) */
	kprobe_opcode_t opcode;
```

**优化 kprobe**：如果目标函数在 `__kprobes_text_start..end` 之外且首指令可被 ftrace 改写，`optimize_kprobe()` 会把它换成 `jmp` 到 trampoline，避免每次 `#BP` 异常与单步开销；只有无法优化时才退回断点模式。`kretprobe` 在函数入口替换返回地址为 `kretprobe_trampoline`，返回时调用 `handler`：

```c
struct kretprobe {
	struct kprobe kp;
	kretprobe_handler_t handler;
	kretprobe_handler_t entry_handler;
	int maxactive;
	int nmissed;
	size_t data_size;
```

限制：kprobe 的 `pre_handler` 运行在禁止抢占/部分中断关闭的上下文，不能睡眠、不能直接访问用户态内存；`kprobe_events` 接口把它暴露成 tracefs 事件，`perf probe` 与 `bpftrace` 的 kprobe 底层都走这里。

## ftrace

ftrace 是内核函数跟踪的框架，核心是把函数入口的 `call __fentry__`（旧称 `mcount`）改写为 `nop` 或跳到 `ftrace_caller`。动态开启时 `ftrace_ops` 注册回调，`ftrace_set_filter_ip()`/`set_ftrace_filter` 选择要跟踪的函数，`register_ftrace_function()` 把回调挂进 `ftrace_ops_list`。

```c
struct ftrace_ops {
	ftrace_func_t			func;
	struct ftrace_ops __rcu		*next;
	unsigned long			flags;
	void				*private;
	ftrace_func_t			saved_func;
#ifdef CONFIG_DYNAMIC_FTRACE
	struct ftrace_ops_hash		local_hash;
	struct ftrace_ops_hash		*func_hash;
	struct ftrace_ops_hash		old_hash;
	unsigned long			trampoline;
	unsigned long			trampoline_size;
	struct list_head		list;
	struct list_head		subop_list;
	ftrace_ops_func_t		ops_func;
	struct ftrace_ops		*managed;
#ifdef CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS
	unsigned long			direct_call;
#endif
#endif
};
```

`ftrace_caller` 保存被跟踪函数的参数与返回地址，调 `ftrace_ops_list_func()`（或直接调单个 `ops->func`），把 `ip`、`parent_ip`、`regs` 交给回调；`function` tracer 把事件写进 per-cpu ring buffer，`function_graph` tracer 用 `return` hook 记录函数耗时。`tracefs`（`/sys/kernel/tracing/`）把 `current_tracer`、`set_ftrace_filter`、`events/`、`trace_pipe` 暴露给用户；`tools/ftrace.md` 是工具视角。

三类常见用法：

- **function tracer**：`set_ftrace_filter` 选函数，`current_tracer=function`，看调用时序；
- **event tracer**：tracepoint/kprobe/uprobe 事件写 trace buffer，`perf`/`trace-cmd` 读取；
- **fentry/fexit**：BPF 程序直接挂到函数入口/出口（基于 ftrace 的 direct call），比 kprobe 少一次断点异常，见 [eBPF](/docs/CS/OS/Linux/eBPF.md)。

注意：`CONFIG_DYNAMIC_FTRACE_WITH_REGS` 决定能否拿到完整寄存器；`CONFIG_FUNCTION_TRACER` 关闭时 `ftrace_ops` 的部分字段不可用；ftrace 回调同样不能睡眠。

## Rust for Linux

Rust for Linux 不是"用 Rust 重写内核"，而是给内核模块与驱动提供一套**受约束的 Rust 抽象**：`kernel` crate 封装 `alloc`、`Arc`、`Mutex`、`Device`、`PlatformDriver`、`PciDriver` 等类型，用 Rust 的所有权/借用检查在编译期消除 use-after-free、数据竞争与空指针解引用；和 C 代码通过 `extern "C"`、`#[no_mangle]`、bindgen 生成的绑定交互；每个 unsafe 抽象都要求写明安全前提。

入口是 `Module` trait：

```rust
pub trait Module: Sized + Sync + Send {
    /// Called at module initialization time.
    ///
    /// Use this method to perform whatever setup or registration your module
    /// should do.
    ///
    /// Equivalent to the `module_init` macro in the C API.
    fn init(module: &'static ThisModule) -> error::Result<Self>;
}
```

配套的 `module!` 宏声明模块名、作者、描述、许可证与参数；`InPlaceModule` 支持就地构造（pin-init），适合包含自引用或需要固定地址的设备结构；`Drop` 实现负责卸载清理。7.2.7 的 `rust/kernel/` 已覆盖 `device`、`platform`、`pci`、`usb`、`block`、`fs`、`net`、`workqueue`、`sync`（Mutex/RwLock/Arc）、`dma`、`io` 等模块，`samples/rust/` 提供最小示例（如 `rust_minimal`、`rust_print`）。

构建链路：`rustc`（LLVM 后端）编出 `.o`，`rust-objcopy` 处理元数据，最终仍由 Kbuild 链接成 `.ko`；必须用内核 `scripts/min-tool-version.sh` 要求的 `rustc`/`bindgen` 版本，并开启 `CONFIG_RUST`。Rust 模块与 C 模块在 ABI 上完全互操作（同样的 `module_init`/`module_exit` 与符号导出），但 Rust 侧只能调用被标记为安全的封装，绕过封装直接调 C 函数需要 `unsafe` 并自行保证不变量。

## Reading Order

1. 日志：`kernel/printk/printk.c` 的 `vprintk_store()`、`console_unlock()`，以及 `kernel/printk/nbcon.c`；
2. kprobe：`kernel/kprobes.c` 的 `register_kprobe()`、`kprobe_int3_handler()`、`optimize_kprobe()`；
3. ftrace：`kernel/trace/ftrace.c` 的 `register_ftrace_function()` 与 `arch/x86/kernel/ftrace.c` 的 `ftrace_caller`；
4. Rust：`rust/kernel/lib.rs` 的 `Module` trait、`rust/kernel/device.rs`，以及 `samples/rust/`；
5. 追踪工具侧再读 [Tools/ftrace](/docs/CS/OS/Linux/Tools/ftrace.md) 与 [Tools/eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [eBPF](/docs/CS/OS/Linux/eBPF.md)
- [Tools/ftrace](/docs/CS/OS/Linux/Tools/ftrace.md)
- [模块](/docs/CS/OS/Linux/module/README.md)
- [Virtualization](/docs/CS/OS/Linux/Virt/README.md)
- [KVM](/docs/CS/OS/Linux/KVM.md)

## References

1. [printk documentation](https://docs.kernel.org/core-api/printk-basics.html)
2. [kprobes](https://docs.kernel.org/trace/kprobes.html)
3. [ftrace](https://docs.kernel.org/trace/ftrace.html)
4. [Rust for Linux](https://docs.kernel.org/rust/index.html)
5. [Linux 7.2.7 kernel/printk/printk_ringbuffer.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/printk/printk_ringbuffer.h?h=v7.2.7)
## Introduction

版本基线 **v7.2.7**。

**seccomp（secure computing mode）在系统调用入口装了一道可编程过滤器**：进程可以把自己的系统调用集合限制成一个 cBPF（classic BPF）程序，内核在每次 syscall 进入时把"系统调用号、架构、指令指针、六个参数值"打包成 `seccomp_data` 交给过滤器，按返回值决定放行、返回错误、发信号、杀线程或交给用户态监听者。

它的设计目标是**缩小攻击面**：容器里一个本不该调用 `mount`、`kexec_load`、`ptrace`、`bpf` 的进程，即使被攻破也调不动这些 syscall。理解 seccomp 要抓住三层：

- **数据层**：`struct seccomp_filter` 链 + `seccomp_data` + 32 位返回值编码；
- **安装层**：谁有权限装（`no_new_privs` 或 `CAP_SYS_ADMIN`）、如何校验 BPF、如何同步到线程组（TSYNC）；
- **执行层**：系统调用入口如何遍历 filter 链取最严格动作，各动作如何落地，以及 user notification 的慢路径。

更偏"capability 与容器默认策略"的概览见 [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)；本篇按 7.2.7 `kernel/seccomp.c` 的实现展开。

<div style="text-align: center;">

![seccomp 过滤与动作](../img/linux-seccomp.svg)

</div>

<p style="text-align: center;">图 1. seccomp 过滤与动作：左列是 seccomp_data 能看到的输入，中列是 filter 链遍历与"最小返回值优先"，右列是八种动作值；下方是安装、TSYNC 与 user notification 的边界。</p>

## Data Model: seccomp_data and Return Value Encoding

过滤器程序的输入由 `populate_seccomp_data()` 构造（`include/uapi/linux/seccomp.h`）：

```c
struct seccomp_data {
	int nr;
	__u32 arch;
	__u64 instruction_pointer;
	__u64 args[6];
};
```

关键限制：**过滤器只能看到参数的值，不能解引用用户指针**。想检查 `openat()` 的路径字符串、`ioctl()` 的第三参数结构体内容，seccomp 本身做不到——它只能比较参数数值（如 fd、flags、长度上限），需要看指针内容时要用 `SECCOMP_RET_USER_NOTIF` 把调用交给用户态 supervisor，或改用 LSM/eBPF（见 [LSM](/docs/CS/OS/Linux/Security/LSM.md)）。这也是为什么 seccomp 适合做"syscall 号白名单/黑名单"，不适合做细粒度路径策略。

返回值高 16 位是动作，低 16 位是可选数据（`SECCOMP_RET_DATA`）。动作值按**从最严格到最宽松**递增：

| 动作 | 值 | 语义 | 典型用途 |
| :-- | :-- | :-- | :-- |
| `SECCOMP_RET_KILL_PROCESS` | `0x80000000` | 杀整个线程组 | 明确禁止的高危 syscall |
| `SECCOMP_RET_KILL_THREAD` | `0x00000000` | 只杀当前线程（`KILL` 是它的别名） | 历史兼容语义 |
| `SECCOMP_RET_TRAP` | `0x00030000` | 回滚寄存器并发 `SIGSYS`，DATA 进 `si_errno` | 自行接管信号做诊断 |
| `SECCOMP_RET_ERRNO` | `0x00050000` | syscall 返回 `-DATA`（截到 `MAX_ERRNO`） | 容器默认 profile 拒绝 |
| `SECCOMP_RET_USER_NOTIF` | `0x7fc00000` | 睡眠等待用户态监听者响应 | runc、gVisor、云函数运行时 |
| `SECCOMP_RET_TRACE` | `0x7ff00000` | 通知 ptracer；无 tracer 返回 `-ENOSYS` | strace/调试 |
| `SECCOMP_RET_LOG` | `0x7ffc0000` | 只记录不拦截 | 灰度审计 |
| `SECCOMP_RET_ALLOW` | `0x7fff0000` | 放行 | 白名单默认项 |

**数值顺序本身就是语义**：`seccomp_run_filters()` 对所有 filter 的返回值取 `ACTION_ONLY(cur_ret) < ACTION_ONLY(ret)` 的最小值，所以"新增过滤器只能更严格，不能放宽旧过滤器"。`SECCOMP_RET_KILL_PROCESS` 的最高位是 1，按有符号 32 位比较是负数，因此排在最严格一端。

## Filter Object, Sharing and Cache

每个已安装的过滤器是 `struct seccomp_filter`：

```c
struct seccomp_filter {
	refcount_t refs;
	refcount_t users;
	bool log;
	bool wait_killable_recv;
	struct action_cache cache;
	struct seccomp_filter *prev;
	struct bpf_prog *prog;
	struct notification *notif;
	struct mutex notify_lock;
	wait_queue_head_t wqh;
};
```

- `prev` 指向**更早安装或继承**的过滤器，形成从新到旧的单链表；
- `refs`/`users` 双引用计数：`fork()` 共享同一个 filter 节点，`seccomp_sync_threads()` 让同组线程指向同一棵 filter 树，多个 filter 可共享 `prev` 节点，构成一棵树；
- `log`：安装时带 `SECCOMP_FILTER_FLAG_LOG` 置位，表示**除 `ALLOW` 外所有动作都记录**（不改变动作本身）；
- `wait_killable_recv`：安装时带 `SECCOMP_FILTER_FLAG_WAIT_KILLABLE_RECV` 置位，使通知线程在监听者已读走通知后进入可被致命信号杀死的等待；
- `cache`：`action_cache` 把"只按 arch/syscall 号判定"的 filter 提前算成位图。`seccomp_cache_check_allow()` 在遍历前命中就直接返回 `ALLOW`，避免每次系统调用都跑完整 BPF 程序。当 filter 依赖参数内容、或存在 `USER_NOTIF`/`TRACE` 等动态动作时，cache 相应失效或保守处理。

`seccomp_filter` 树有一个严格约束（源码注释）：**一旦挂到 task 上就不能再修改**（除 `refs`）；新安装的 filter 是"不可变"的。

## Install Path: Permission, Verify, Attach

### Who Can Install

入口是 `seccomp(SECCOMP_SET_MODE_FILTER, flags, &prog)`，也可经 `prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, &prog)`。权限检查在 `seccomp_prepare_filter()` 最前面：

```c
	/*
	 * Installing a seccomp filter requires that the task has
	 * CAP_SYS_ADMIN in its namespace or be running with no_new_privs.
	 * This avoids scenarios where unprivileged tasks can affect the
	 * behavior of privileged children.
	 */
	if (!task_no_new_privs(current) &&
			!ns_capable_noaudit(current_user_ns(), CAP_SYS_ADMIN))
		return ERR_PTR(-EACCES);
```

为什么要求 `no_new_privs` 或 `CAP_SYS_ADMIN`？seccomp 过滤器会**跨 `execve()` 继承**，而 `no_new_privs` 的语义是承诺"后续 execve 不增加权限"。内核要求装过滤器前先进入这个不可逆的降权状态，避免无特权进程借过滤器改变自身执行环境后去执行 setuid/带 file capabilities 的程序，从而绕开内核对"提权 exec"的安全假设。容器 runtime 在装过滤器前总会先 `prctl(PR_SET_NO_NEW_PRIVS, 1)`。

### Verify and Compile

权限通过后：

- 检查 `fprog->len` 非 0 且不超过 `BPF_MAXINSNS`（4096）；
- `bpf_prog_create_from_user(&sfilter->prog, fprog, seccomp_check_filter, save_orig)`：把用户传入的 `struct sock_filter[]` 复制进内核，经 `seccomp_check_filter()` 校验（禁止越界加载、禁止内核指针访问、检查指令合法性），再交给 BPF verifier/JIT 编译成 `bpf_prog`；
- 初始化 `notif` 锁与等待队列 `wqh`。

`seccomp_check_filter()` 的约束比 eBPF 严格得多：只允许经典的 BPF 指令子集，禁止访问内核内存、只能读 `seccomp_data` 的范围。校验失败返回 `-EINVAL`，不会留下半安装状态。

### Attach, Limit and TSYNC

`seccomp_attach_filter(flags, filter)` 在持有 `current->sighand->siglock` 下执行：

1. **检查总长度**：新 filter 的指令数加上链上每个旧 filter 的 `len + 4`，超过 `MAX_INSNS_PER_PATH`（256 KiB 指令）返回 `-ENOMEM`。这防止无限叠加 filter 拖慢每次系统调用；
2. **TSYNC 可行性**：若带 `SECCOMP_FILTER_FLAG_TSYNC`，先调 `seccomp_can_sync_threads()` 检查线程组里每个线程是否都处于同一 seccomp 模式、且其 filter 链是当前任务 filter 树的后代/祖先关系。不满足时返回出错线程的 pid（带 `TSYNC_ESRCH` 时统一返回 `-ESRCH`）；
3. **头插**：`filter->prev = current->seccomp.filter; current->seccomp.filter = filter`；
4. **同步**：若带 TSYNC，调 `seccomp_sync_threads()` 把每个线程的 `seccomp.filter` 指向当前任务的 filter，并调整引用计数，丢弃旧树引用。

`seccomp_set_mode_filter()` 在调用 attach 前还有几个关键检查：

- **flags 必须合法**（只允许 `TSYNC/TSYNC_ESRCH/LOG/SPEC_ALLOW/NEW_LISTENER/WAIT_KILLABLE_RECV`）；
- **`TSYNC | NEW_LISTENER` 不能单独组合**：成功时 `NEW_LISTENER` 返回 fd，失败时 `TSYNC` 返回出错线程 pid，两个返回值都放在同一个返回值里无法区分；必须同时带 `TSYNC_ESRCH` 才允许；
- **`WAIT_KILLABLE_RECV` 必须配合 `NEW_LISTENER`**；
- **持锁顺序**：TSYNC 先 `mutex_lock_killable(&current->signal->cred_guard_mutex)` 再 `spin_lock_irq(&current->sighand->siglock)`，防止与 `execve()` 改变凭证/seccomp 状态并发；
- **`has_duplicate_listener()`**：防止同一个 filter 被重复关联 listener；
- 安装成功后 `seccomp_assign_mode()` 设置 `task->seccomp.mode = SECCOMP_MODE_FILTER`，并在未指定 `SPEC_ALLOW` 时调用 `arch_seccomp_spec_mitigate()`（降低 Spectre 类投机执行风险），最后打上 `SYSCALL_WORK_SECCOMP` 标记，**之后每个系统调用入口都会走 seccomp**。

`NEW_LISTENER` 会额外创建一个匿名 fd（`init_listener(prepared)`），调用者拿这个 fd `read()`/`ioctl()` 接收通知；安装失败时清理 fd 与 listener。

## Run Path: seccomp_run_filters and __seccomp_filter

系统调用入口（x86 的 `entry_SYSCALL_64` 调 `do_syscall_64` 前）检查 `SYSCALL_WORK_SECCOMP`，进入 `__secure_computing()` → `__seccomp_filter(this_syscall, false)`。执行核心：

```c
static u32 seccomp_run_filters(const struct seccomp_data *sd,
			       struct seccomp_filter **match)
{
	u32 ret = SECCOMP_RET_ALLOW;
	/* Make sure cross-thread synced filter points somewhere sane. */
	struct seccomp_filter *f =
			READ_ONCE(current->seccomp.filter);

	/* Ensure unexpected behavior doesn't result in failing open. */
	if (WARN_ON(f == NULL))
		return SECCOMP_RET_KILL_PROCESS;

	if (seccomp_cache_check_allow(f, sd))
		return SECCOMP_RET_ALLOW;

	/*
	 * All filters in the list are evaluated and the lowest BPF return
	 * value always takes priority (ignoring the DATA).
	 */
	for (; f; f = f->prev) {
		u32 cur_ret = bpf_prog_run_pin_on_cpu(f->prog, sd);

		if (ACTION_ONLY(cur_ret) < ACTION_ONLY(ret)) {
			ret = cur_ret;
			*match = f;
		}
	}
	return ret;
}
```

几个容易踩的细节：

- **所有 filter 都会跑完**（除非 cache 命中直接放行），不是遇到第一个拒绝就停；`bpf_prog_run_pin_on_cpu()` 把执行钉在当前 CPU，减少迁移带来的 cache 失效与 per-cpu 状态问题；
- `match` 指向返回值最严格的那个 filter，日志时用它的 `log` 标志；初始值 `ALLOW`，所以 `ALLOW` 时 `match` 为 NULL；
- 如果 `current->seccomp.filter` 为 NULL 但任务却被标记为 seccomp（同步竞争等异常），返回 `KILL_PROCESS` 而不是放行（fail closed）；
- `WARN_ON(f == NULL)` 表明这是一个内核不变量被破坏的 bug 信号，生产内核若看到这个警告应优先排查 TSYNC 与 `seccomp_filter_release()` 的并发。

随后 `__seccomp_filter()` 按动作分派：

- **`ERRNO`**：`syscall_set_return_value(current, regs, -data, 0)`，`data > MAX_ERRNO` 截断；`goto skip` 跳过 syscall 本体；
- **`TRAP`**：`syscall_rollback()` 恢复进入时的寄存器，`force_sig_seccomp(this_syscall, data, false)` 发 `SIGSYS`，sigaction 的 `sa_sigaction` 能拿到 `si_syscall`/`si_arch`/`si_errno`；
- **`TRACE`**：若已有 ptracer（`ptrace_event_enabled(current, PTRACE_EVENT_SECCOMP)`），发 `PTRACE_EVENT_SECCOMP` 并允许 tracer 改 syscall 号/寄存器；改完后再递归 `__seccomp_filter(this_syscall, true)` 重新检查新 syscall（防止 tracer 把被禁 syscall 换成允许的绕过策略）；无 tracer 返回 `-ENOSYS`；
- **`USER_NOTIF`**：`seccomp_do_user_notification()` 阻塞当前线程直到 listener 响应。返回非 0（syscall 被跳过）时 `goto skip`，返回 0 则继续执行 syscall；
- **`LOG`**：`seccomp_log()` 记录审计事件后返回 0 放行；
- **`ALLOW`**：直接返回 0；
- **`KILL_THREAD`/`KILL_PROCESS`/默认**：先把 `current->seccomp.mode = SECCOMP_MODE_DEAD`（防止后续 syscall 再执行），记审计，若为整进程杀且是最后一个线程则回滚寄存器、发 `SIGSYS` 触发生成 core，否则 `do_exit(SIGSYS)`。

`KILL_THREAD` 与 `KILL_PROCESS` 的差别只在多线程进程：`KILL_THREAD` 若还有别的线程存活就直接 `do_exit()` 不生成 core；`KILL_PROCESS` 总会发 `SIGSYS` 给整个线程组。

## User Notification: The Slow Path

`SECCOMP_RET_USER_NOTIF` 把系统调用决策权交给一个拥有 listener fd 的 supervisor。典型流程：

1. supervisor 安装带 `SECCOMP_FILTER_FLAG_NEW_LISTENER` 的 filter，拿到 listener fd；
2. 目标线程调用被拦截 syscall，`seccomp_do_user_notification()` 分配 `seccomp_knotif`（含唯一 `id`、`pid`、`seccomp_data`），挂到 listener 的通知队列，目标线程睡眠；
3. supervisor 通过 `SECCOMP_IOCTL_NOTIF_RECV` 收到 `struct seccomp_notif`（`id`、`pid`、`flags`、`data`）；
4. supervisor 可以检查目标进程内存（`process_vm_readv`）、做路径/权限判断，然后 `SECCOMP_IOCTL_NOTIF_SEND` 回 `struct seccomp_notif_resp`：设置 `error` 返回错误、设置 `val` 伪造返回值、或带 `SECCOMP_USER_NOTIF_FLAG_CONTINUE` 让 syscall 继续执行；
5. 目标线程被唤醒，按响应返回或继续。

注意 UAPI 源码里一段罕见的长警告：

> `SECCOMP_USER_NOTIF_FLAG_CONTINUE` 存在固有的 TOCTOU：目标进程等待 supervisor 响应期间，可以改写被拦截系统调用的指针参数所指向的内存；因此 **seccomp notification 不能用于实现安全策略**，只能用于"更高权限进程监督低权限进程、并在确认安全后放行"的场景。

所以 gVisor、容器运行时用它做"拦截后重定向/模拟"（设置 `val`/`error` 而不 CONTINUE），而不是"检查参数后原样放行"。此外还有：

- `SECCOMP_IOCTL_NOTIF_ID_VALID`：supervisor 在操作目标内存前确认 `id` 仍有效（目标进程没被信号杀死或重执行）；
- `SECCOMP_IOCTL_NOTIF_ADDFD`：supervisor 向目标进程注入/替换 fd（配合 `SECCOMP_ADDFD_FLAG_SETFD`）；
- `SECCOMP_FILTER_FLAG_WAIT_KILLABLE_RECV`：使目标线程在通知被读走后只响应致命信号，避免普通信号打断等待造成 supervisor 状态不一致；
- `SECCOMP_USER_NOTIF_FD_SYNC_WAKE_UP`：listener fd 的同步唤醒模式，降低唤醒延迟。

性能上，每次被拦截 syscall 至少两次上下文切换 + supervisor 读取/响应，开销在微秒到毫秒级，只适合低频且价值高的调用（如容器启动、敏感文件打开），不适合高频路径。

## Container Runtime and Real-World Profiles

容器 runtime（runc/containerd/CRI-O）安装 seccomp 的典型步骤：

1. 解析 OCI `linux.seccomp` 配置（`defaultAction`、`architectures`、`syscalls[]`）；
2. 生成 cBPF 程序（libseccomp 或 runtime 自带编译器），默认动作常为 `SCMP_ACT_ERRNO`，对允许列表中的 syscall 返回 `ALLOW`；对带参数的 syscall（`clone`、`socket`、`ioctl`）按参数值分支；
3. 在创建容器进程时 `prctl(PR_SET_NO_NEW_PRIVS, 1)`，再 `seccomp(SECCOMP_SET_MODE_FILTER, SECCOMP_FILTER_FLAG_TSYNC, &prog)`；
4. 失败要能回滚到不启用 seccomp（`seccomp=unconfined` 或 runtime 报错退出），避免"还以为拦住了"。

Kubernetes 的 `securityContext.seccompProfile`（`RuntimeDefault`/`Localhost`/`Unconfined`）最终就是传给 runtime 的 OCI 字段。排查容器里 syscall 被拒：

- 看 `/proc/<pid>/status` 的 `Seccomp:`（`0` disabled、`1` strict、`2` filter）与 `Seccomp_filters:` 个数、`NoNewPrivs`；
- 看 `dmesg` 或 audit 日志里的 `type=SECCOMP` 记录（`syscall=`、`arch=`、`code=` 对应动作与 errno）；
- 临时以 `--security-opt seccomp=unconfined`（Docker）复现，确认是否 seccomp 导致；
- 若动作是 `ERRNO`，应用看到的是普通 errno（如 `EPERM`），很容易被误判为权限/capability 问题——先看 `/proc/<pid>/status` 的 Seccomp 值再查 capability。

## Debugging and Tooling

- **`seccomp-tools` / `strace`**：`strace -f -e trace=seccomp` 或 `seccomp-tools dump ./prog` 可直接把安装的 cBPF 反汇编成人类可读规则；
- **`/proc/<pid>/status`**：`Seccomp`、`Seccomp_filters`、`NoNewPrivs`、`Speculation_Store_Bypass` 等字段快速确认状态；
- **audit**：`auditctl -a always,exit -F arch=b64 -S all` 配合 seccomp 日志（`CONFIG_SECURITY_DMESG_RESTRICT` 下可能受限制）可看被拦截 syscall 与动作；`SECCOMP_RET_LOG` 特别适合"先观察后收紧"；
- **`SECCOMP_GET_ACTION_AVAIL`**：`seccomp(SECCOMP_GET_ACTION_AVAIL, 0, &action)` 探测当前内核对某动作的支持，写跨版本工具时用；
- **`SECCOMP_GET_NOTIF_SIZES`**：查询 `seccomp_notif`/`seccomp_notif_resp`/`seccomp_data` 结构大小，避免用户态头文件与内核不一致导致 ioctl 错位；
- **`CONFIG_SECCOMP`、`CONFIG_SECCOMP_FILTER`**：最小内核没开 filter 时 `prctl`/`seccomp` 返回 `-EINVAL` 或被忽略（取决于配置），嵌入式场景要检查 `/proc/config.gz`。

一个经典排障案例：某服务从旧内核迁到 7.x 后，启动时 `clone3()` 返回 `ENOSYS`（不是 `EPERM`），应用误以为不支持 clone3 而回退 clone；实际是旧版 Docker 默认 seccomp profile 对 `clone3` 返回 `ERRNO(ENOSYS)`。升级 runtime 的 profile 或显式允许 `clone3` 后恢复。这类"errno 伪装"正是 seccomp `ERRNO` 动作的常见副作用：**应用最好把 `ENOSYS` 当作"可能被 seccomp 拒绝"并打印 `/proc/self/status` 的 Seccomp 值**。

## Links

- [Security 总览](/docs/CS/OS/Linux/Security/README.md)
- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)
- [LSM](/docs/CS/OS/Linux/Security/LSM.md)
- [hardening](/docs/CS/OS/Linux/Security/hardening.md)
- [eBPF 内核实现](/docs/CS/OS/Linux/eBPF.md)
- [Container 总览](/docs/CS/OS/Linux/Container/README.md)

## References

1. [Linux 7.2.7 kernel/seccomp.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/seccomp.c?h=v7.2.7)
2. [Linux 7.2.7 include/uapi/linux/seccomp.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/seccomp.h?h=v7.2.7)
3. [Linux 7.2.7 include/linux/seccomp.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/seccomp.h?h=v7.2.7)
4. [seccomp(2) man page](https://man7.org/linux/man-pages/man2/seccomp.2.html)
5. [seccomp_unotify(2) man page](https://man7.org/linux/man-pages/man2/seccomp_unotify.2.html)
6. [Seccomp Documentation](https://docs.kernel.org/userspace-api/seccomp_filter.html)

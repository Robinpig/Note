## Introduction

Linux 的权限模型有两层常被混淆的东西：**capability** 决定"一个进程能行使哪些特权"，**seccomp** 决定"一个进程能调用哪些系统调用"。前者是凭证上的位图，后者是系统调用入口上的过滤器；容器安全基线几乎总是两者一起用——先丢掉不需要的 capability，再用 seccomp 白名单砍掉不需要的 syscall。

本页按 7.2.7 源码讲清两组原语的数据结构、检查路径与边界。LSM 框架见 [LSM](/docs/CS/OS/Linux/Security/LSM.md)，SELinux 的标签策略见 [SELinux](/docs/CS/OS/Linux/SELinux.md)。

## Credentials and Capability Sets

每个任务通过 `current->cred` 指向一份不可变的 `struct cred`；改权限时先 `prepare_creds()` 复制一份，再 `commit_creds()` 原子替换。凭证里与权限直接相关的是五组 `kernel_cap_t`：

```c
struct cred {
	atomic_long_t	usage;
	kuid_t		uid;		/* real UID of the task */
	kgid_t		gid;		/* real GID of the task */
	kuid_t		suid;		/* saved UID of the task */
	kgid_t		sgid;		/* saved GID of the task */
	kuid_t		euid;		/* effective UID of the task */
	kgid_t		egid;		/* effective GID of the task */
	kuid_t		fsuid;		/* UID for VFS ops */
	kgid_t		fsgid;		/* GID for VFS ops */
	unsigned	securebits;	/* SUID-less security management */
	kernel_cap_t	cap_inheritable; /* caps our children can inherit */
	kernel_cap_t	cap_permitted;	/* caps we're permitted */
	kernel_cap_t	cap_effective;	/* caps we can actually use */
	kernel_cap_t	cap_bset;	/* capability bounding set */
	kernel_cap_t	cap_ambient;	/* Ambient capability set */
```

五组集合的分工：

| 集合 | 含义 | 变化时机 |
| :-- | :-- | :-- |
| permitted | 进程**最多允许持有**的能力 | `capset()`、exec 时按文件 capability 计算 |
| effective | 进程**当前真正可用**的能力 | `capset()`、exec 时可自动生效 |
| inheritable | 可被 exec 继承、再与文件 inheritable 组合的能力 | `capset()`、fork 继承 |
| bounding | 能力上限：即使 setuid root，也不能获得集合外的能力 | 默认继承，写入后不可加回（有特例） |
| ambient | 非特权 exec 也能保留的能力，受 permitted + inheritable 限制 | `prctl(PR_CAP_AMBIENT)` |

`root` 在传统 DAC 里拥有全部权限，但内核里"是不是 root"早已被翻译成"有没有对应 capability"：`CAP_SYS_ADMIN` 管挂载/命名空间/大量管理操作，`CAP_NET_ADMIN` 管网卡路由防火墙，`CAP_BPF` 与 `CAP_PERFMON` 管 eBPF 与性能事件，`CAP_SYS_PTRACE` 管进程调试。为了兼容旧程序，root 通常默认持有全部能力；容器运行时通过 drop capabilities 把它缩减到最小集合。

### Checking a Capability

`cap_capable()` 是 capability LSM 的钩子，也是 `ns_capable()` 的最终落点。它不只看 `cap_effective` 位，还要处理 **user namespace 的层级**：

```c
static inline int cap_capable_helper(const struct cred *cred,
				     struct user_namespace *target_ns,
				     const struct user_namespace *cred_ns,
				     int cap)
{
	struct user_namespace *ns = target_ns;

	/* See if cred has the capability in the target user namespace
	 * by examining the target user namespace and all of the target
	 * user namespace's parents.
	 */
	for (;;) {
		/* Do we have the necessary capabilities? */
		if (likely(ns == cred_ns))
			return cap_raised(cred->cap_effective, cap) ? 0 : -EPERM;

		/*
		 * If we're already at a lower level than we're looking for,
		 * we're done searching.
		 */
		if (ns->level <= cred_ns->level)
			return -EPERM;

		/* 
		 * The owner of the user namespace in the parent of the
		 * user namespace has all caps.
		 */
		if ((ns->parent == cred_ns) && uid_eq(ns->owner, cred->euid))
			return 0;

		/*
		 * If you have a capability in a parent user ns, then you have
		 * it over all children user namespaces as well.
		 */
		ns = ns->parent;
	}
}
```

这段循环把规则说得很清楚：

1. 目标资源属于哪个 `user_namespace`，就从它开始往父命名空间找；
2. 找到与 cred 相同的 `cred_ns` 时，直接检查 `cap_effective` 对应位；
3. **父命名空间的属主 `euid` 对子命名空间拥有全部 capability**；
4. **在父命名空间拥有的能力覆盖所有子命名空间**，反之不成立。

因此一个普通用户在新建 user namespace 里可以成为 "root"、拥有 `CAP_SYS_ADMIN`，但该能力只对这个子命名空间里的资源有效；他无法凭此修改宿主机上的网络或挂载。这就是无特权容器（rootless container）的安全基石，也是它无法直接执行某些需要宿主命名空间特权的操作的原因。

## Seccomp

> 本节保留 seccomp 与 capability 的概览；按 7.2.7 源码展开的 filter 链、TSYNC、user notification 与容器落点见独立专题 [seccomp](/docs/CS/OS/Linux/Security/seccomp.md)。

### Data Model

seccomp 把一个 cBPF 程序编译成内核里的 `struct bpf_prog`，输入是 `struct seccomp_data`（syscall 号、架构、指令指针、6 个参数），输出是一个 32 位动作值。过滤器可以叠加，每个任务用链表保存：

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

`prev` 指向更早安装的过滤器，形成一条从新到旧的链。`action_cache` 是优化：对"只按 syscall 号拒绝"的简单过滤器，提前算好每个 syscall 的结果，避免每次都跑完整 BPF 程序。`notif` 是 `SECCOMP_RET_USER_NOTIF` 的通知通道，`wqh` 是等待队列。

### Installing and Running

安装入口是 `seccomp(SECCOMP_SET_MODE_FILTER, flags, &prog)`。7.2.7 的 `seccomp_prepare_filter()` 在编译前先查权限：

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

过滤器的执行顺序与"最小值优先"规则在 `seccomp_run_filters()` 里：

```c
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
```

注意两个反直觉点：

- **不是遇到第一个拒绝就停止**：所有过滤器都会跑完，取动作值最小的那个（忽略低 16 位 DATA）；
- 动作值编码本身按"越危险越小"排列：`KILL_PROCESS` (0x80000000) 与 `KILL_THREAD` (0x00000000) 最小，接着是 `TRAP`、`ERRNO`、`USER_NOTIF`、`TRACE`、`LOG`，最后 `ALLOW` (0x7fff0000) 最大。所以"叠加多层过滤器"等于"取最严结果"，旧过滤器无法把新过滤器的拒绝放宽。

常用动作与语义：

| 动作 | 效果 | 典型用途 |
| :-- | :-- | :-- |
| `SECCOMP_RET_KILL_PROCESS` | 杀掉整个线程组 | 高风险 syscall 的最终拒绝 |
| `SECCOMP_RET_KILL_THREAD` | 只杀当前线程 | 兼容旧内核语义 |
| `SECCOMP_RET_TRAP` | 向调用者发 `SIGSYS`，附带 DATA | 自己接信号做诊断 |
| `SECCOMP_RET_ERRNO` | 让 syscall 返回 `-DATA`（封顶 `MAX_ERRNO`） | 容器 default profile 的常见拒绝方式 |
| `SECCOMP_RET_USER_NOTIF` | 交给用户态 supervisor 决定 | runc、gVisor 等运行时拦截 |
| `SECCOMP_RET_TRACE` | 通知 ptracer，无 tracer 时返回 `-ENOSYS` | strace / 调试 |
| `SECCOMP_RET_LOG` | 记录后放行 | 先审计不拦截 |
| `SECCOMP_RET_ALLOW` | 放行 | 白名单默认项 |

`__secure_computing()` 在系统调用入口按 `current->seccomp.mode` 分派：`SECCOMP_MODE_STRICT` 只允许极少数 syscall，`SECCOMP_MODE_FILTER` 走上面的过滤链，`SECCOMP_MODE_DEAD` 只用于等待被杀的任务。`SECCOMP_FILTER_FLAG_TSYNC` 可以把过滤器同步到线程组其他线程（失败则回滚），这也是容器 runtime 能在多线程进程上安全安装 seccomp 的前提。

## Container Implications

在容器里，capability 与 seccomp 通常这样组合：

1. **user namespace 映射**：容器内 `uid 0` 映射到宿主机普通 uid；容器内的 `CAP_SYS_ADMIN` 仅对容器 user ns 有效，见 [Container](/docs/CS/OS/Linux/Container/README.md)；
2. **丢弃 capability**：OCI runtime 默认只保留约十几个 capability（`chown`、`dac_override`、`kill`、`net_bind_service`、`setuid` 等），其余从 bounding/effective/permitted 中移除；
3. **seccomp 白名单/黑名单**：Docker/containerd 默认 profile 用 `ERRNO` 拒绝 `mount`、`reboot`、`kexec_load`、`bpf` 等大量 syscall，并为 `clone`/`unshare` 等带参数的调用做条件放行；
4. **`no_new_privs=1`**：安装 seccomp 前设置，防止 setuid 程序在过滤后获得新权限；7.2.7 的 `CLONE_NNP` 允许在 `clone3()` 创建时直接带上；
5. **LSM profile**：AppArmor/SELinux 再限制文件、网络、信号等对象访问，见 [LSM](/docs/CS/OS/Linux/Security/LSM.md)。

排障时先看 `/proc/<pid>/status` 的 `CapEff`、`CapBnd`、`NoNewPrivs`、`Seccomp` 四个字段：前两个回答"有没有能力"，后两个回答"装没装过滤器、是否需要 no_new_privs"。

## Links

- [Security](/docs/CS/OS/Linux/Security/README.md)
- [LSM](/docs/CS/OS/Linux/Security/LSM.md)
- [SELinux](/docs/CS/OS/Linux/SELinux.md)
- [hardening](/docs/CS/OS/Linux/Security/hardening.md)
- [Container](/docs/CS/OS/Linux/Container/README.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html)
2. [seccomp(2)](https://man7.org/linux/man-pages/man2/seccomp.2.html)
3. [Seccomp filters](https://docs.kernel.org/userspace-api/seccomp_filter.html)
4. [Linux 7.2.7 kernel/seccomp.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/seccomp.c?h=v7.2.7)
5. [Linux 7.2.7 security/commoncap.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/security/commoncap.c?h=v7.2.7)
## Introduction

DAC（自主访问控制）看的是 UID/GID 与文件权限位，问题是：进程一旦拿到某文件的属主身份或 root，就能按自己的意愿授权；而且 DAC 只管文件，不管"能不能 ptrace 另一个进程""能不能挂载""能不能加载 BPF 程序"。

LSM（Linux Security Modules）是内核的**安全钩子框架**：它把"访问某个对象之前应该检查什么"抽象成一张覆盖内核各处的钩子表，让 SELinux、AppArmor、Landlock、Yama、BPF LSM 等模块按需挂接。框架本身不制定策略，只负责**在正确的位置调用正确的模块**；策略由各 LSM 决定。7.2.7 的框架有一个重要变化：钩子调用从"遍历链表"改成了**按钩子展开的 static call**。

## Hook Framework

### Registration and Ordering

每个 LSM 用一个 `struct lsm_info` 描述自己，通过 `DEFINE_LSM(name)` 放进 `.lsm_info.init` 段：

```c
struct lsm_info {
	const struct lsm_id *id;
	enum lsm_order order;
	unsigned long flags;
	struct lsm_blob_sizes *blobs;
	int *enabled;
	int (*init)(void);
	int (*initcall_pure)(void);
	int (*initcall_early)(void);
	int (*initcall_core)(void);
	int (*initcall_subsys)(void);
	int (*initcall_fs)(void);
	int (*initcall_device)(void);
	int (*initcall_late)(void);
};

#define DEFINE_LSM(lsm)							\
	static struct lsm_info __lsm_##lsm				\
		__used __section(".lsm_info.init")			\
		__aligned(sizeof(unsigned long))
```

启动时 `security/lsm_init.c` 决定启用哪些 LSM、按什么顺序初始化，优先级从高到低：

1. 编译期 `CONFIG_LSM="……"` 给出的内置顺序；
2. 命令行 `lsm=……`（新接口）；
3. 命令行 `security=……`（旧接口，只能选一个 legacy major）。

`LSM_FLAG_LEGACY_MAJOR` 与 `LSM_FLAG_EXCLUSIVE` 会限制组合：SELinux、AppArmor、Smack 这类"主 MAC 模块"标了 `LEGACY_MAJOR | EXCLUSIVE`，同一时间只能启用一个；Landlock、Yama、LoadPin、Lockdown、BPF LSM 这类可叠加模块可以和主模块同时生效。`lsm_order_append()` 遇到第二个 `LSM_FLAG_EXCLUSIVE` 模块会直接跳过并把它标记为 disabled。

`lsm_blob_sizes` 负责"私有数据怎么放"：各 LSM 声明自己需要多少字节的 cred、file、inode、sock、bpf_prog 等块，框架把所有模块的需求**加起来**放进复合 blob，运行时每个对象末尾是一段连续内存，各 LSM 用偏移取自己的那一段，避免在热路径上多一次指针跳转。

### Static Call Dispatch

7.2.7 的 `security/security.c` 不再用一个通用链表遍历所有 LSM。它按 `include/linux/lsm_hook_defs.h` 里的每个钩子展开出最多 `MAX_LSM_COUNT` 个 static call key，并用一个 static branch 标记该槽位是否真的有模块挂上：

```c
#define __CALL_STATIC_INT(NUM, R, HOOK, LABEL, ...)			     \
do {									     \
	if (static_branch_unlikely(&SECURITY_HOOK_ACTIVE_KEY(HOOK, NUM))) {  \
		R = static_call(LSM_STATIC_CALL(HOOK, NUM))(__VA_ARGS__);    \
		if (R != LSM_RET_DEFAULT(HOOK))				     \
			goto LABEL;					     \
	}								     \
} while (0);

#define call_int_hook(HOOK, ...)					\
({									\
	__label__ OUT;							\
	int RC = LSM_RET_DEFAULT(HOOK);					\
									\
	LSM_LOOP_UNROLL(__CALL_STATIC_INT, RC, HOOK, OUT, __VA_ARGS__);	\
OUT:									\
	RC;								\
})
```

这段宏包含三个关键语义：

- **无模块即零成本**：没启用的槽位 static key 为假，分支预测直接跳过；
- **有模块即直接调用**：static call 把间接调用点改写成直接跳转，避免链表遍历和 retpoline 开销；
- **默认值短路**：`call_int_hook` 只要某个 LSM 返回值不是默认值（通常是 0），就跳到 `OUT`，后续 LSM 不再执行——所以**顺序有语义**：拒绝要尽早，后置清理类钩子（如 `*_free`）走 `call_void_hook`，不短路。

钩子定义长这样（`include/linux/lsm_hook_defs.h` 节选）：

```c
LSM_HOOK(int, 0, bprm_check_security, struct linux_binprm *bprm)
LSM_HOOK(int, 0, file_open, struct file *file)
LSM_HOOK(int, 0, bpf_prog_load, struct bpf_prog *prog, union bpf_attr *attr,
	  struct bpf_token *token)
```

例如 `security_file_open()` 就是对 `call_int_hook(file_open, file)` 的一层封装：VFS 在打开文件前调用它，SELinux 判标签、AppArmor 判路径 profile、Landlock 判规则集，谁先拒绝就返回谁的 errno。

## Stackable LSMs in 7.2.7

| 模块 | 策略模型 | 典型场景 | 7.2.7 锚点 |
| :-- | :-- | :-- | :-- |
| capability (`commoncap`) | 能力位图 + user_ns 层级 | 所有系统的基础权限检查 | `security/commoncap.c` |
| SELinux | 类型强制（TE）+ 角色 + MLS，标签存 inode/cred | 企业主机、Android | 见 [SELinux](/docs/CS/OS/Linux/SELinux.md) |
| AppArmor | 路径名 profile，基于路径与规则 | Ubuntu / SUSE 默认 | `security/apparmor/lsm.c` |
| Smack | 简化标签（label）模型 | 嵌入式、Tizen | `security/smack/` |
| TOMOYO | 基于路径的 MAC，策略由用户态生成 | 部分发行版 | `security/tomoyo/` |
| Yama | ptrace_scope 限制跨进程调试 | 桌面与容器宿主 | `security/yama/` |
| LoadPin | 强制内核模块/固件从固定来源加载 | ChromeOS、加固系统 | `security/loadpin/` |
| Lockdown | 完整性/机密性级别，禁止 kexec、/dev/mem 等 | Secure Boot 场景 | `security/lockdown/` |
| Landlock | 无特权文件系统/网络规则集 | 沙箱化不可信应用 | `security/landlock/` |
| BPF LSM | 用 eBPF 程序动态实现钩子 | 可编程安全策略、观测 | `kernel/bpf/bpf_lsm.c` |

### AppArmor

AppArmor 用"可读的路径规则"描述一个程序能访问哪些文件、网络与能力，较 SELinux 的标签模型更容易按应用写策略。它在 `security/apparmor/lsm.c` 里声明：

```c
DEFINE_LSM(apparmor) = {
	.id = &apparmor_lsmid,
	.flags = LSM_FLAG_LEGACY_MAJOR | LSM_FLAG_EXCLUSIVE,
	.enabled = &apparmor_enabled,
	.blobs = &apparmor_blob_sizes,
	.init = apparmor_init,
	.initcall_fs = aa_create_aafs,
```

`LEGACY_MAJOR | EXCLUSIVE` 意味着它和 SELinux/Smack 互斥；`enabled = &apparmor_enabled` 允许用 `apparmor=0`（或 `lsm=` 未包含 apparmor）禁用。策略以 profile 为单位挂在任务上，路径解析结果与 profile 规则匹配；因为策略基于路径，`/proc/self/attr/current` 里的 `profile (enforce)` 状态就是排障第一站。

### Landlock

Landlock 的定位是**无特权进程自己给自己上沙箱**：不需要 root，也不依赖系统预装策略，程序创建规则集、限制自己后，子进程继承且不能放宽。系统调用入口在 `security/landlock/syscalls.c`：

- `landlock_create_ruleset(attr, size, flags)`：创建规则集 fd，声明要限制的访问类别；
- `landlock_add_rule(ruleset_fd, rule_type, rule_attr, flags)`：给规则集添加路径/端口规则；
- `landlock_restrict_self(ruleset_fd, flags)`：把当前线程（及其未来子进程）绑定到规则集，要求先 `prctl(PR_SET_NO_NEW_PRIVS, 1)`。

规则集的数据结构是两棵红黑树：

```c
struct landlock_ruleset {
	/**
	 * @root_inode: Root of a red-black tree containing &struct
	 * landlock_rule nodes with inode object.  Once a ruleset is tied to a
	 * process (i.e. as a domain), this tree is immutable until @usage
	 * reaches zero.
	 */
	struct rb_root root_inode;

#if IS_ENABLED(CONFIG_INET)
	/**
	 * @root_net_port: Root of a red-black tree containing &struct
	 * landlock_rule nodes with network port. Once a ruleset is tied to a
	 * process (i.e. as a domain), this tree is immutable until @usage
	 * reaches zero.
	 */
	struct rb_root root_net_port;
#endif /* IS_ENABLED(CONFIG_INET) */
```

"域"绑定后规则集不可变，多个 `landlock_restrict_self()` 叠加时取最严格交集；`landlock_hierarchy` 记录域父子关系，用于 ptrace 保护与规则继承。访问位定义在 `include/uapi/linux/landlock.h`，文件系统侧覆盖 `EXECUTE`、`READ_FILE`、`WRITE_FILE`、`TRUNCATE`、`IOCTL_DEV`、`READ_DIR`、`REMOVE_DIR`、`REMOVE_FILE`、`MAKE_*`、`REFER`、`RESOLVE_UNIX` 等，网络侧当前主要限制端口绑定/连接。

### BPF LSM

BPF LSM 把 LSM 钩子变成可编程点：`kernel/bpf/bpf_lsm.c` 为每个 hook 生成 `bpf_lsm_<hook>` 弱函数，使用 BTF ID 集合 `bpf_lsm_hooks` 告诉 verifier "哪些钩子能被 BPF 程序挂"。挂载时程序类型是 `BPF_PROG_TYPE_LSM`，通过 trampoline 挂到弱函数上；未挂程序时弱函数直接返回默认值，挂上后才执行 BPF 程序。它和传统 LSM 的区别是**策略不写在内核里，而由用户态加载 BPF 字节码**，适合按租户/业务动态生成的检查逻辑；代价是必须信任加载者，并受 `CAP_BPF` / bpf token 约束。机制细节见 [eBPF](/docs/CS/OS/Linux/eBPF.md)。

## Choosing a Mechanism

- **要按进程限制系统调用**：seccomp，而不是 LSM；
- **要把一个程序的权限从 root 缩到几个能力**：capability，见 [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)；
- **要按标签做强制访问控制**：SELinux/Smack；
- **要按应用路径写可读策略**：AppArmor；
- **要让程序自己给自己上文件系统沙箱**：Landlock；
- **要限制 ptrace、模块加载来源、内核调试接口**：Yama、LoadPin、Lockdown；
- **要按业务动态生成策略**：BPF LSM，但先评估权限与性能。

## Links

- [Security](/docs/CS/OS/Linux/Security/README.md)
- [SELinux](/docs/CS/OS/Linux/SELinux.md)
- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)
- [hardening](/docs/CS/OS/Linux/Security/hardening.md)
- [eBPF](/docs/CS/OS/Linux/eBPF.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [Linux Security Module Development](https://docs.kernel.org/security/lsm-development.html)
2. [Landlock Documentation](https://docs.kernel.org/userspace-api/landlock.html)
3. [AppArmor](https://docs.kernel.org/admin-guide/LSM/apparmor.html)
4. [Linux 7.2.7 security/lsm_init.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/security/lsm_init.c?h=v7.2.7)
5. [Linux 7.2.7 security/landlock/ruleset.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/security/landlock/ruleset.h?h=v7.2.7)
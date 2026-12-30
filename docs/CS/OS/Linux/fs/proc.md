## Introduction

版本基线 **v7.2.7**。

**procfs 是内核面向进程与系统管理的第一张“实时报表”**：它挂在 `/proc`，不占磁盘、不缓存真实文件内容，而是在用户 `read`/`readdir` 的那一刻调用内核注册的 `proc_ops` 回调现场生成文本。最初它只提供 `/proc/<pid>/...` 进程信息，后来逐渐成为内核模块、网络协议栈、驱动、电源管理暴露**状态与运行期参数**的通用窗口，`/proc/sys` 下的 sysctl 更是大量系统调优项的入口。

它和 [sysfs](/docs/CS/OS/Linux/fs/sysfs.md) 是两种设计哲学：procfs 是“**按名字查找 + 回调生成**”，目录树由 `proc_dir_entry`（简称 pde）红黑树维护，条目由内核代码在初始化或模块加载时创建；sysfs 是“**按内核对象建模**”，由 kobject 生命周期驱动目录增删，底层是 kernfs。二者都不允许用户 `mkdir`/`create` 新条目，能写哪些文件完全由内核注册决定；通用 VFS 接口见 [fs](/docs/CS/OS/Linux/fs/fs.md)。

<div style="text-align: center;">

![procfs 注册、挂载与读取](../img/linux-proc.svg)

</div>

<p style="text-align: center;">图 1. procfs 注册、挂载与读取：左卡是内核模块通过 `proc_create_data` 把 pde 插入父目录红黑树；中卡是每个挂载实例独立的 `proc_fs_info`（pid namespace、hidepid、subset）；右卡是根目录两路 lookup 与 `proc_reg_read` 到 `proc_ops` 的转发；下方是 pde 生命周期与 `/proc/sys` 的 sysctl 路径。</p>

## Mounting: One Superblock, Per-Instance Policy

procfs 的挂载走现代 `fs_context` 路径（`fs/proc/root.c`）。`proc_fs_context` 保存四个可配置项：`gid`、`hidepid`、`subset`、`pidns`；解析选项后由 `proc_fill_super()` 创建 `struct proc_fs_info` 存到 `sb->s_fs_info`，其中关键字段是：

- **`pid_ns`**：这个 proc 视图按哪个 pid namespace 解释进程号，默认是当前任务的 `task_active_pid_ns(current)`，也可通过 `pidns=<fd>` 指定（需要 `CONFIG_PID_NS`）。`proc_pid_ns(sb)` 后续 lookup、readdir、hidepid 判断都使用它，所以容器里挂一份自己的 `/proc` 时，看到的 pid 编号与宿主机不同；
- **`hide_pid`**：`enum proc_hidepid` 取 `HIDEPID_OFF=0`、`NO_ACCESS=1`、`INVISIBLE=2`、`NOT_PTRACEABLE=4`，挂载时字符串 `off/noaccess/invisible/ptraceable` 或数字都可以（`proc_parse_hidepid_param()`）；
- **`pidonly`**：`subset=pid` 时置 `PROC_PIDONLY_ON`，`sb->s_iflags |= SB_I_RESTRICTED_VARIANT`；此时 `proc_lookup()`/`proc_readdir()` 遇到非 pid 条目直接返回 `ENOENT`/结束，只暴露 `/proc/<pid>` 树，供沙箱隐藏 `/proc/sys` 等全局信息；
- **`mounter_cred`**：记录挂载者的 cred，用于后续权限判断。

`proc_fill_super()` 还强制设置 `SB_I_NOEXEC | SB_I_NODEV` 以及 `SB_NODIRATIME | SB_NOSUID | SB_NOEXEC`，并把 `s_stack_depth` 设成最深层级——注释写得很直白：procfs 内部“魔法太多”，不允许其它文件系统叠加在它上面。`reconfigure` 时 `subset=pid` 与 `pidns` 都禁止修改（`-EBUSY`/`EINVAL`），因为 inode 与 dentry 缓存已经按旧的策略生成。

根目录 `proc_root` 是一个静态 `proc_dir_entry`：`proc_root_inode_operations` 只定义了 `lookup`（`proc_root_lookup`）与 `getattr`（nlink 动态加上 `nr_processes()`），`proc_root_operations` 的 readdir（`proc_root_readdir`）先列出根下的静态条目，再交给 `proc_pid_readdir()` 按数字 tgid 遍历进程。

## Registration: pde Tree Is the Directory Tree

`struct proc_dir_entry`（`fs/proc/internal.h`，`__randomize_layout`）是 procfs 的索引节点：

```c
struct proc_dir_entry {
	atomic_t in_use;
	refcount_t refcnt;
	struct list_head pde_openers;
	spinlock_t pde_unload_lock;
	struct completion *pde_unload_completion;
	const struct inode_operations *proc_iops;
	union {
		const struct proc_ops *proc_ops;
		const struct file_operations *proc_dir_ops;
	};
	union {
		const struct seq_operations *seq_ops;
		int (*single_show)(struct seq_file *, void *);
	};
	proc_write_t write;
	void *data;
	unsigned int state_size;
	unsigned int low_ino;
	nlink_t nlink;
	kuid_t uid;
	kgid_t gid;
	loff_t size;
	struct proc_dir_entry *parent;
	struct rb_root subdir;
	struct rb_node subdir_node;
	char *name;
	umode_t mode;
	u8 flags;
	u8 namelen;
	char inline_name[];
} __randomize_layout;
```

几个设计细节：

- **`subdir` 是红黑树**而不是哈希表或链表：`proc_lookup_de()` 在 `proc_subdir_lock` 读锁下按名字查找，`proc_readdir_de()` 按中序遍历按位置输出；名字短时 `name` 指向结构体尾部的 `inline_name`，省一次分配；
- **pde 自己带 `low_ino`**：`proc_register()` 调用 `proc_alloc_inum()` 为每个条目分配全局唯一的 proc inode 号，后续 `proc_get_inode()` 直接把它赋给 `inode->i_ino`；
- **创建入口**：驱动/子系统用 `proc_create_data(name, mode, parent, proc_ops, data)`，内部 `__proc_create()` 校验名字（非空、不含 `.`/`..`、不是根下的纯数字——防止手工造 `/proc/<pid>` 冲突），分配 pde 并继承父目录 uid/gid；`proc_mkdir`、`proc_symlink`、`proc_create_seq*`、`proc_create_single*` 都是它的变体；
- **只读目录的限制来自根 `i_op`**：根 inode 的 `inode_operations` 没有 `create`/`mkdir`/`unlink`，用户态无法在 `/proc` 下新建任何东西。模块想在 `/proc` 下暴露接口，只能加载时调 `proc_create*`。

```c
struct proc_dir_entry *proc_register(struct proc_dir_entry *dir,
		struct proc_dir_entry *dp)
{
	if (proc_alloc_inum(&dp->low_ino))
		goto out_free_entry;

	if (!S_ISDIR(dp->mode))
		pde_set_flags(dp);

	write_lock(&proc_subdir_lock);
	dp->parent = dir;
	if (pde_subdir_insert(dir, dp) == false) {
		WARN(1, "proc_dir_entry '%s/%s' already registered\n",
		     dir->name, dp->name);
		write_unlock(&proc_subdir_lock);
		goto out_free_inum;
	}
	write_unlock(&proc_subdir_lock);
	return dp;
	...
}
```

`pde_set_flags()` 根据 `proc_ops` 里哪些回调非空，记录 `PROC_ENTRY_proc_read_iter`、`PROC_ENTRY_proc_compat_ioctl`、`PROC_ENTRY_proc_lseek` 等位——`proc_get_inode()` 据此决定给 inode 挂 `proc_reg_file_ops` 还是 `proc_iter_file_ops`，以及是否允许 `lseek`。

## Lookup and Readdir: Static Entries vs Dynamic PIDs

根目录的查找分两路（`proc_root_lookup`）：

```c
static struct dentry *proc_root_lookup(struct inode * dir, struct dentry * dentry, unsigned int flags)
{
	if (!proc_pid_lookup(dentry, flags))
		return NULL;

	return proc_lookup(dir, dentry, flags);
}
```

1. **`proc_pid_lookup()`**：把 dentry 名字用 `name_to_int()` 解析成数字（不是数字或超出范围就跳过），在挂载对应的 `pid_ns` 里 `find_task_by_pid_ns(tgid, ns)`；`hidepid=HIDEPID_NOT_PTRACEABLE` 时还要过 `has_pid_permissions()`，失败返回 `ENOENT` 而不是 `EPERM`，避免泄露 pid 是否存在；找到任务后 `proc_pid_instantiate()` → `proc_pid_make_inode()` 生成 `S_IFDIR` 的 pid 目录 inode，并把 pid 的引用存到 `PROC_I(inode)->pid`、把目录 inode 挂进 `pid->inodes` 链表，线程退出时 `proc_flush_pid()` 能快速失效对应 dentry；
2. **`proc_lookup()`**：先检查 `subset=pid`（命中直接 `ENOENT`），再 `proc_lookup_de()` 在父 pde 的 `subdir` 红黑树里按名字找条目；命中后 `pde_get()`、`proc_get_inode()` 构造 inode，未命中返回 `ENOENT`，**并且不创建负 dentry**（`proc_lookup_de()` 的注释：避免 `/proc` 下越积越多的负缓存）。

pid 目录下的文件（`status`、`stat`、`maps`、`fd/` 等）由 `proc_pid_make_inode()` 按 `proc_pid_setattr`/`proc_pid_get_link` 等操作集动态装配：`inode->i_op = &proc_def_inode_operations`，具体文件通过父 inode 的固定文件表（`tgid_base_stuff[]`、`tid_base_stuff[]`）在 `proc_pid_lookup` 的目录项里生成，内容则在每次读时从 `task_struct`、`mm_struct` 现场取。因此你 `cat /proc/1234/status` 读到的是**那一刻**的内核状态，两次读取之间进程可能已经变了或退出（返回 `ESRCH`/空）。

readdir 侧同理：`proc_root_readdir()` 在 `ctx->pos < FIRST_PROCESS_ENTRY` 时走静态条目，到 `FIRST_PROCESS_ENTRY` 后切到 `proc_pid_readdir()`，它按 `pid_ns` 的 idr 递增遍历线程组，先用 `has_pid_permissions(fs_info, task, HIDEPID_INVISIBLE)` 过滤（`invisible` 模式下没权限的进程根本不出现），再 `proc_fill_cache()` 逐个向目录上下文输出。

## Reading and Writing: proc_ops Through a Thin Wrapper

`proc_get_inode()` 为普通文件设置的 `i_fop` 是 `proc_reg_file_ops`（支持 `read_iter` 回调的条目则是 `proc_iter_file_ops`）。这一层 wrapper 的作用是**在调用具体 `proc_ops` 前后保护 pde 不被模块卸载释放**：

```c
static ssize_t proc_reg_read(struct file *file, char __user *buf, size_t count, loff_t *ppos)
{
	struct proc_dir_entry *pde = PDE(file_inode(file));
	ssize_t rv = -EIO;

	if (pde_is_permanent(pde)) {
		return pde_read(pde, file, buf, count, ppos);
	} else if (use_pde(pde)) {
		rv = pde_read(pde, file, buf, count, ppos);
		unuse_pde(pde);
	}
	return rv;
}
```

- **`PROC_ENTRY_PERMANENT`**：内置代码标记为永久的条目（如 `proc_root`）跳过 `in_use` 计数，直接调用回调；
- **`use_pde()`**：`atomic_inc_not_zero(&pde->in_use)`，失败说明条目正在被移除，返回 `-EIO`；`unuse_pde()` 递减并在归零时 `complete()`，唤醒等待卸载完成的 `remove_proc_entry()`/`remove_proc_subtree()`；
- **`proc_reg_open()`**：如果 `proc_ops->proc_release` 非空，会分配一个 `struct pde_opener` 记录打开的 `struct file`，链入 `pde->pde_openers`；模块卸载走 `close_pdeo()` 对所有仍打开的 file **强制调用 release**，并防止“用户还开着 `/proc/foo` 导致 `rmmod` 永远卡住”；
- **`proc_reg_write()`、`proc_reg_poll()`、`proc_reg_ioctl()`、`proc_reg_mmap()`** 等同样用 `use_pde()` 包裹；`proc_reg_release()` 在 file 关闭时从 `pde_openers` 找到对应 pdeo 再调回调并释放。

`struct proc_ops` 的布局本身就是“别把内核指针裸露给用户态”的适配器：`proc_open`、`proc_read`、`proc_read_iter`、`proc_write`、`proc_lseek`、`proc_release`、`proc_poll`、`proc_ioctl`、`proc_mmap`。最常见的几条路径：

- **seq_file 系**：`proc_create_seq_private()` / `proc_create_single_data()` 把 `seq_operations` 藏在 pde 里，`proc_get_inode()` 会挂 `proc_seq_ops` 之类的 fops，读时走 `seq_read()` → `seq_operations.start/next/stop/show`；`/proc/meminfo`、`/proc/cpuinfo`、`/proc/stat`、`/proc/<pid>/maps` 都是这种“逐行生成”的典型；
- **普通 read/write 系**：`proc_create_data()` 直接传 `proc_ops`，自己处理用户缓冲区与 `*ppos`；
- **目录与符号链接**：`proc_mkdir()` 设置 `proc_dir_ops`，`proc_symlink()` 把目标路径存进 `pde->data`，`proc_pid_get_link()` 等 `get_link` 回调在查找时动态解析（`/proc/self`、`/proc/thread-self` 就是挂载时 `proc_setup_self()`/`proc_setup_thread_self()` 创建的动态符号链接）。

## /proc/sys: sysctl Tables Behind procfs

`/proc/sys` 不是用 `proc_create_data()` 一个个注册的，而是由 **sysctl 子系统**统一管理（`fs/proc/proc_sysctl.c`）：

- 内核代码（网络协议栈、内存、VFS 等）用 `register_sysctl()`/`register_sysctl_sz()` 注册一张 `struct ctl_table` 数组，表项包含名称、数据指针、最大长度、`mode` 与 `proc_handler`；sysctl 核心维护一棵 `ctl_dir`/`ctl_table_header` 目录树，同一路径可以由多个子系统分别注册表项（例如 `net/ipv4` 下不同模块的表）；
- **lookup 时动态建 inode**：`proc_sys_lookup()` 从父目录的 `ctl_dir` 树里找 `ctl_table`，`S_ISLNK()` 时 `sysctl_follow_link()` 解析符号链接（兼容旧的 `/proc/sys/net/ipv4/conf/all/...` 之类别名），然后 `proc_sys_make_inode()` 分配带 `sysctl_entry` 的 inode；
- **读写统一入口 `proc_sys_call_handler()`**：先 `grab_header()` 固定 header（防止表在读写中途被注销），`sysctl_perm()` 按 `table->mode` 检查权限，然后按请求大小 `kvzalloc(count + 1)` 分配内核缓冲：写路径 `copy_from_iter_full()` 拷入并补 NUL，读路径先留空给 handler 填；接着调用 **`BPF_CGROUP_RUN_PROG_SYSCTL()`** 允许 cgroup 级 eBPF 程序拦截/改写 sysctl 访问（容器安全策略常用），最后才 `table->proc_handler(table, write, kbuf, &count, &pos)`，读路径再把结果 `copy_to_iter()` 回用户态；
- **权限**：`proc_sys_permission()` 不直接用 inode mode，而是调用 `sysctl_perm()` 按 `ctl_table` 的权限位（或 `ctl_table_root->permissions` 回调）检查；源码注释明确写着“不要给 superuser 自动放行所有权限”，因为有些 sysctl 对 root 也是只读的。

排障时注意 `/proc/sys` 的写入语义：`proc_handler` 自己决定接受几字节、是否要求结尾换行、越界返回 `EINVAL`；`echo 1 > /proc/sys/...` 只是把 `"1\n"` 写进去，handler 往往只取前几个字符。批量写脚本应逐项检查退出码，而不是假设一次成功。

## hidepid, Namespaces and Mount Options

`hidepid` 的四种取值对应三档过滤强度：

| 取值 | 常量 | 行为 |
| :-- | :-- | :-- |
| `0`/`off` | `HIDEPID_OFF` | 不做额外过滤，按常规 DAC 判断 |
| `1`/`noaccess` | `HIDEPID_NO_ACCESS` | 对没有 ptrace 权限的进程，`/proc/<pid>` 目录本身返回 `EPERM`（`proc_pid_permission()`），但 readdir 仍列出 pid |
| `2`/`invisible` | `HIDEPID_INVISIBLE` | `proc_pid_readdir()` 直接跳过不可见进程；`proc_pid_permission()` 返回 `ENOENT`，让 `stat()`/`open()`/`getdents()` 表现一致 |
| `4`/`ptraceable` | `HIDEPID_NOT_PTRACEABLE` | `proc_pid_lookup()` 只允许查找可 ptrace 的进程，`has_pid_permissions()` 用 `ptrace_may_access(task, PTRACE_MODE_READ_FSCREDS)` 判断 |

`has_pid_permissions()` 的规则是：`hide_pid < hide_pid_min` 直接放行；否则 `in_group_p(fs_info->pid_gid)`（挂载 `gid=` 指定的“特权组”）放行；再否则要求 `ptrace_may_access()`。因此容器/多租户场景常挂：

```bash
# 只暴露本 pid namespace 的 pid 树，隐藏 /proc/sys 等全局条目
mount -t proc -o subset=pid,hidepid=2,gid=100 proc /proc
```

配合 pid namespace，`/proc/self`、`/proc/thread-self` 由 `proc_setup_self()`/`proc_setup_thread_self()` 以动态符号链接创建，其 inode 缓存按 namespace 管理，进程在别的 namespace 中看到的编号互不影响。容器内 `ps` 看不到宿主机进程、`/proc/1` 指向容器 init 进程，都是 `pid_ns` + `hidepid` + `subset=pid` 共同作用的结果。

## Observability, Debugging and Pitfalls

- **看清是哪个 proc 文件在拖慢系统**：`perf trace -e openat,read` 或 `strace -e trace=file,read` 抓频繁读取；`/proc/<pid>/io`、`/proc/<pid>/syscall`、`/proc/<pid>/stack` 是调试常见入口；`/proc/self/fd/` 指向打开的文件，`ls -l` 可看 fd 对应真实对象（socket/pipe/anon_inode 也有对应链接）；
- **读 `/proc/<pid>/maps`、`smaps_rollup` 注意进程状态**：读取持有 `mmap_lock` 或任务引用，目标进程正在 `execve`/退出时可能返回 `ESRCH` 或读到不完整；smaps 会触发页表遍历，体积大且慢，生产环境用 `smaps_rollup`；
- **`/proc/kallsyms`**：需要 `kptr_restrict` 权限与 `CAP_SYSLOG`，否则地址显示为全 0；`/proc/kcore` 同样受权限与 `CONFIG_PROC_KCORE` 控制；
- **`/proc/sys` 写失败**：常见是权限不足（`EACCES`）、表不存在（`ENOENT`）、handler 校验失败（`EINVAL`）；在 namespace 里还要确认该 sysctl 是否 `netns` 隔离（如 `net.ipv4.ip_forward` 属于 netns，`kernel.hostname` 属于 utsns）；
- **模块卸载与 proc 文件的竞态**：看到 `rmmod` 卡住，先查 `/proc/<mod>/...` 是否被其它进程持续打开或 mmap；驱动侧应确保 `proc_remove()`/`remove_proc_subtree()` 的清理顺序在设备/数据释放之后，且 `proc_ops->proc_release` 正确释放 pde 私有数据；
- **不要用 procfs 造复杂 ABI**：单文件只适合按行输出的状态快照或简单的单值调优；结构化、多字段交互应走 sysfs/netlink/ioctl；`/proc` 的旧接口（`/proc/acpi`、`/proc/scsi` 等）正在被 sysfs 取代；
- **隐藏 vs 安全**：只靠 `hidepid=2` 并不能阻止同 namespace 内 root 或拥有 `CAP_SYS_PTRACE` 的进程；生产隔离要结合 pid namespace、user namespace、seccomp 与只挂载 `subset=pid` 的 procfs。

## Links

- [fs (VFS)](/docs/CS/OS/Linux/fs/fs.md)
- [sysfs](/docs/CS/OS/Linux/fs/sysfs.md)
- [kernfs](/docs/CS/OS/Linux/fs/kernfs.md)
- [进程管理](/docs/CS/OS/Linux/proc/README.md)
- [namespace](/docs/CS/OS/Linux/namespace.md)

## References

1. [Linux 7.2.7 fs/proc/root.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/proc/root.c?h=v7.2.7)
2. [Linux 7.2.7 fs/proc/inode.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/proc/inode.c?h=v7.2.7)
3. [Linux 7.2.7 fs/proc/generic.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/proc/generic.c?h=v7.2.7)
4. [Linux 7.2.7 fs/proc/base.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/proc/base.c?h=v7.2.7)
5. [Linux 7.2.7 fs/proc/proc_sysctl.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/proc/proc_sysctl.c?h=v7.2.7)
6. [Linux kernel docs: procfs](https://docs.kernel.org/filesystems/proc.html)
## Introduction

namespace 是内核给"全局资源"套的一层视图：每个 namespace 里有一份自己的实例，里面的进程看到的是这份实例，外面看不到里面的变化。它解决的是**隔离**而不是**限额**——限额是 [cgroup](/docs/CS/OS/Linux/cgroup/README.md) 的事，强制访问控制是 [LSM](/docs/CS/OS/Linux/Security/LSM.md) 的事。

Linux 7.2.7 里 namespace 的类型、flag 与内核对象如下：

| Namespace | Flag | 内核对象 | 隔离的资源 |
| :-- | :-- | :-- | :-- |
| Mount | `CLONE_NEWNS` | `struct mnt_namespace` | 挂载点、挂载传播、根目录 |
| UTS | `CLONE_NEWUTS` | `struct uts_namespace` | hostname、domainname |
| IPC | `CLONE_NEWIPC` | `struct ipc_namespace` | System V IPC、POSIX 消息队列 |
| PID | `CLONE_NEWPID` | `struct pid_namespace` | PID 编号空间、PID 1 回收者 |
| Network | `CLONE_NEWNET` | `struct net` | 网卡、路由、端口、conntrack |
| User | `CLONE_NEWUSER` | `struct user_namespace` | UID/GID 映射、capability 作用域 |
| Cgroup | `CLONE_NEWCGROUP` | `struct cgroup_namespace` | cgroup 根目录视图 |
| Time | `CLONE_NEWTIME` | `struct time_namespace` | boottime / monotonic 时钟偏移 |

`CLONE_NEWTIME` 比较特殊：它只对 `clone3()` 与 `unshare()` 有效，传入旧 `clone()` 会报错。8 种 namespace 可以任意组合，容器运行时通常一次创建其中 6 到 7 种。整体关系见 [Container 总览](/docs/CS/OS/Linux/Container/README.md) 的图 1。

## Kernel Data Model

每个任务不直接保存 8 个 namespace 指针，而是通过 `task_struct->nsproxy` 指向一个引用计数的 `struct nsproxy`：

```c
struct nsproxy {
	refcount_t count;
	struct uts_namespace *uts_ns;
	struct ipc_namespace *ipc_ns;
	struct mnt_namespace *mnt_ns;
	struct pid_namespace *pid_ns_for_children;
	struct net 	     *net_ns;
	struct time_namespace *time_ns;
	struct time_namespace *time_ns_for_children;
	struct cgroup_namespace *cgroup_ns;
};
```

注意两个细节：

- 字段名是 `pid_ns_for_children`，不是 `pid_ns`：一个进程自身所在的 PID namespace 由它自己的 `struct pid` 决定，`nsproxy` 里存的是**下一次 fork 的子进程会进入哪个 PID namespace**；
- `time_ns` 与 `time_ns_for_children` 分开：`unshare(CLONE_NEWTIME)` 先影响子进程，进程自己仍留在旧 time namespace，直到再 `setns()` 或 fork。

`copy_namespaces()` 在 `kernel/nsproxy.c` 里决定 fork 时是共享还是新建：

```c
int copy_namespaces(u64 flags, struct task_struct *tsk)
{
	struct nsproxy *old_ns = tsk->nsproxy;
	struct user_namespace *user_ns = task_cred_xxx(tsk, user_ns);
	struct nsproxy *new_ns;

	if (likely(!(flags & (CLONE_NS_ALL & ~CLONE_NEWUSER)))) {
		if ((flags & CLONE_VM) ||
		    likely(old_ns->time_ns_for_children == old_ns->time_ns)) {
			get_nsproxy(old_ns);
			return 0;
		}
	} else if (!ns_capable(user_ns, CAP_SYS_ADMIN))
		return -EPERM;

	/*
	 * CLONE_NEWIPC must detach from the undolist: after switching
	 * to a new ipc namespace, the semaphore arrays from the old
	 * namespace are unreachable.  In clone parlance, CLONE_SYSVSEM
	 * means share undolist with parent, so we must forbid using
	 * it along with CLONE_NEWIPC.
	 */
```

没有 `CLONE_NEW*`（除 `CLONE_NEWUSER`）时直接 `get_nsproxy(old_ns)` 共享；只要请求了任意一个新 namespace，就要求当前 user namespace 的 `CAP_SYS_ADMIN`，然后走 `create_new_namespaces()` 逐项创建/复制。`CLONE_NEWIPC` 与 `CLONE_SYSVSEM` 不能同时用，因为 SysV 信号量的 undo 列表跨 namespace 就会失效。

`init_nsproxy` 是 0 号进程的初始视图：`uts_ns = &init_uts_ns`、`pid_ns_for_children = &init_pid_ns`、`net_ns = &init_net` 等；`mnt_ns` 初始为 `NULL`，由后续 `init_mount_tree()` 安装。后来创建的所有 namespace 都从这些根对象派生或引用。

## User Namespace

user namespace 是最特殊的一个：它**不需要 CAP_SYS_ADMIN** 就能由普通用户创建（`unshare(CLONE_NEWUSER)` 或 `clone`），创建者在该 namespace 内自动成为 `uid 0` 并拥有全部 capability，但这些 capability 只对子命名空间管辖的资源有效。

```c
struct user_namespace {
	struct uid_gid_map	uid_map;
	struct uid_gid_map	gid_map;
	struct uid_gid_map	projid_map;
	struct user_namespace	*parent;
	int			level;
	kuid_t			owner;
	kgid_t			group;
	struct ns_common	ns;
	unsigned long		flags;
	/* parent_could_setfcap: true if the creator if this ns had CAP_SETFCAP
	 * in its effective capability set at the child ns creation time. */
	bool			parent_could_setfcap;
```

ID 映射由 `struct uid_gid_map` 表示，最多 5 段基础映射直接内联，超过后改为指针数组；每段是 `(first, lower_first, count)`：

```c
struct uid_gid_extent {
	u32 first;
	u32 lower_first;
	u32 count;
};

struct uid_gid_map { /* 64 bytes -- 1 cache line */
	union {
		struct {
			struct uid_gid_extent extent[UID_GID_MAP_MAX_BASE_EXTENTS];
			u32 nr_extents;
		};
		struct {
			struct uid_gid_extent *forward;
			struct uid_gid_extent *reverse;
		};
	};
};
```

`map_write()` 写入 `/proc/<pid>/uid_map`、`/proc/<pid>/gid_map`、`/proc/<pid>/projid_map`：每个 map **只能写一次**，长度小于一页，写入前要过 `new_idmap_permitted()` 的权限检查（写自己的 map 时通常要求单行映射自身 euid，或拥有父 user namespace 的 CAP_SETUID）。查映射时走到 `map_id_range_down()`：

```c
static u32 map_id_range_down(struct uid_gid_map *map, u32 id, u32 count)
{
	struct uid_gid_extent *extent;
	unsigned extents = map->nr_extents;
	smp_rmb();

	if (extents <= UID_GID_MAP_MAX_BASE_EXTENTS)
		extent = map_id_range_down_base(extents, map, id, count);
	else
		extent = map_id_range_down_max(extents, map, id, count);

	/* Map the id or note failure */
	if (extent)
		id = (id - extent->first) + extent->lower_first;
	else
		id = (u32) -1;

	return id;
}
```

映射失败返回 `(u32)-1`，显示给用户态时变成 `overflowuid` / `overflowgid`（通常是 65534）。能力检查则按 [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md) 里的 `cap_capable_helper()` 沿 `user_namespace->parent` 向上走：父命名空间有能力，就对所有子命名空间有能力；反过来不成立。容器运行时因此能在不赋宿主 root 的情况下，让容器内 `uid 0` 管理容器自己的挂载、网络和进程。

## PID Namespace

PID namespace 让同一个进程在不同层级看到不同 PID。`struct pid` 的末尾是一个柔性数组 `numbers[]`，每一层 PID namespace 对应一个 `struct upid`：

```c
struct pid {
	refcount_t count;
	unsigned int level;
	spinlock_t lock;
	struct {
		u64 ino;
		struct rhash_head pidfs_hash;
		struct dentry *stashed;
		struct pidfs_attr *attr;
	};
	/* lists of tasks that use this pid */
	struct hlist_head tasks[PIDTYPE_MAX];
	struct hlist_head inodes;
	/* wait queue for pidfd notifications */
	wait_queue_head_t wait_pidfd;
	struct rcu_head rcu;
	struct upid numbers[];
};
```

`struct pid_namespace` 保存该层的 `idr`（PID 分配表）、`level`、`parent`、`child_reaper` 与 `pid_max`：

```c
struct pid_namespace {
	struct idr idr;
	struct rcu_head rcu;
	unsigned int pid_allocated;
	struct task_struct *child_reaper;
	struct kmem_cache *pid_cachep;
	unsigned int level;
	int pid_max;
	struct pid_namespace *parent;
	struct user_namespace *user_ns;
	struct ucounts *ucounts;
	int reboot;	/* group exit code if this pidns was rebooted */
	struct ns_common ns;
	struct work_struct	work;
} __randomize_layout;
```

`create_pid_namespace()` 在 `kernel/pid_namespace.c` 里检查 `in_userns(parent_pid_ns->user_ns, user_ns)` 与嵌套层数上限，再分配 `idr`、对应层级的 `pid_cachep` 和 sysctl。`child_reaper` 指向该 namespace 的 PID 1：它退出时，内核会向 namespace 内所有进程发 SIGKILL，再由上一层回收。PID 1 还有一个特殊规则：只有自己显式安装了 handler 的信号才能杀死它，所以容器 init 必须负责 reap 孤儿，否则僵尸会堆积。

### PIDFD

PID 会被复用，单靠数字等一个进程退出有竞态；**pidfd** 是一个指向 `struct pid` 的文件描述符，进程退出后 fd 仍可读事件、发送信号，不担心 PID reuse。7.2.7 的 pidfd 相关接口在 `kernel/pid.c` 与 `kernel/fork.c`：

```c
SYSCALL_DEFINE2(pidfd_open, pid_t, pid, unsigned int, flags)
{
	int fd;
	struct pid *p;

	if (flags & ~(PIDFD_NONBLOCK | PIDFD_THREAD))
		return -EINVAL;

	if (pid <= 0)
		return -EINVAL;

	p = find_get_pid(pid);
	if (!p)
		return -ESRCH;

	fd = pidfd_create(p, flags);

	put_pid(p);
	return fd;
}
```

`pidfd_open()` 默认只能打开线程组 leader；7.2.7 支持 `PIDFD_THREAD` 打开任意线程。`pidfd_send_signal()` 通过 pidfd 发信号，`poll()`/`epoll()` 可等待进程退出；`CLONE_PIDFD` 在 fork 时直接返回 pidfd，7.2.7 新增的 `CLONE_PIDFD_AUTOKILL` 更允许"关闭 pidfd 即杀掉子进程"。`/proc/<pid>/ns/pid` 与 pidfd 的 inode 都是 `pidfs` 视图的一部分，容器运行时常用 pidfd 避免"检查时进程还在、操作时已被替换"的 TOCTOU。

## Network Namespace

`struct net` 是每个 network namespace 的根对象，包含网卡列表、路由表、socket 集合、netfilter/conntrack、sysctl 表等：

```c
struct net {
	refcount_t		passive;	/* To decide when the network
						 * namespace should be freed.
						 */
	spinlock_t		rules_mod_lock;
	unsigned int		dev_base_seq;	/* protected by rtnl_mutex */
	u32			ifindex;
	spinlock_t		nsid_lock;
	struct list_head	list;		/* list of network namespaces */
	struct list_head	exit_list;	/* To linked to call pernet exit */
	struct list_head	ptype_all;
	struct list_head	ptype_specific;
	struct user_namespace   *user_ns;	/* Owning user namespace */
	struct ucounts		*ucounts;
	struct idr		netns_ids;
	struct ns_common	ns;
```

`copy_net_ns()` 在 `CLONE_NEWNET` 时分配新 `net`，然后依赖 `pernet_operations` 机制让每个网络子系统注册 `init`/`exit`/`exit_batch` 回调：协议栈、netlink、路由、conntrack、sysctl 都在这套框架里按顺序初始化或销毁。新建 netns 时默认只有 loopback 设备（且处于 down 状态），所以容器网络必须由运行时把它 up 起来，再创建 veth 对。

veth 是成对的虚拟以太网设备，两端分别放在两个 netns 里，A 端发送的 skb 直接送到 B 端的接收路径。`drivers/net/veth.c` 里 `struct veth_priv` 保存对端指针：

```c
struct veth_priv {
	struct net_device __rcu	*peer;
	atomic64_t		dropped;
	struct bpf_prog		*_xdp_prog;
	struct veth_rq		*rq;
	unsigned int		requested_headroom;
};
```

`veth_xmit()` 在发送时 `rcu_dereference(priv->peer)` 找对端设备，再走对端的接收逻辑（必要时启用 NAPI/GRO）；因此 veth 不是"模拟网线"，而是**内核内直接转交 skb**。典型的容器网络是：宿主 netns 的 `veth0` ↔ 容器 netns 的 `eth0`，宿主把 `veth0` 放进 bridge 或 OVS，容器默认路由指向 bridge 网关。端口、路由、conntrack 表都随 netns 隔离，所以两个容器可以同时监听 80 端口。

## Mount Namespace

`struct mnt_namespace` 持有该 namespace 的挂载树根与红黑树索引：

```c
struct mnt_namespace {
	struct ns_common	ns;
	struct mount *	root;
	struct {
		struct rb_root	mounts;		 /* Protected by namespace_sem */
		struct rb_node	*mnt_last_node;	 /* last (rightmost) mount in the rbtree */
		struct rb_node	*mnt_first_node; /* first (leftmost) mount in the rbtree */
	};
	struct user_namespace	*user_ns;
	struct ucounts		*ucounts;
	wait_queue_head_t	poll;
	u64			seq_origin; /* Sequence number of origin mount namespace */
	u64			event;
	unsigned int		nr_mounts; /* # of mounts in the namespace */
	unsigned int		pending_mounts;
	refcount_t		passive; /* number references not pinning @mounts */
	bool			is_anon;
} __randomize_layout;
```

`copy_mnt_ns()` 在 fork/clone 时决定共享还是复制整棵挂载树；7.2.7 新增 `CLONE_EMPTY_MNTNS` 时直接建一棵空树，不再继承父命名空间的挂载点：

```c
struct mnt_namespace *copy_mnt_ns(u64 flags, struct mnt_namespace *ns,
		struct user_namespace *user_ns, struct fs_struct *new_fs)
{
	struct mnt_namespace *new_ns;
	struct path old_root __free(path_put) = {};
	struct path old_pwd __free(path_put) = {};
	struct mount *p, *q;
	struct mount *old;
	struct mount *new;
	int copy_flags;

	BUG_ON(!ns);

	if (likely(!(flags & CLONE_NEWNS))) {
		get_mnt_ns(ns);
		return ns;
	}

	old = ns->root;

	new_ns = alloc_mnt_ns(user_ns, false);
	if (IS_ERR(new_ns))
		return new_ns;

	guard(namespace_excl)();

	if (flags & CLONE_EMPTY_MNTNS)
		copy_flags = 0;
	else
		copy_flags = CL_COPY_UNBINDABLE | CL_EXPIRE;
	if (user_ns != ns->user_ns)
		copy_flags |= CL_SLAVE;
```

其中 `CL_SLAVE` 很关键：当新挂载命名空间属于不同的 user namespace 时，自动把新树标成 slave，防止容器通过挂载传播影响宿主。

### Propagation

挂载传播决定了"在 A 处 mount/umount，是否以及如何传播到同一 peer group 或其他挂载点"。7.2.7 的实现比旧资料简化了：共享用 `T_SHARED` + `mnt_group_id` 表示，slave 用 `mnt_master` 指针表示，unbindable 用 `T_UNBINDABLE` 位表示，private 则是既非 shared 也无 master：

```c
void change_mnt_propagation(struct mount *mnt, int type)
{
	struct mount *m = mnt->mnt_master;

	if (type == MS_SHARED) {
		set_mnt_shared(mnt);
		return;
	}
	if (IS_MNT_SHARED(mnt)) {
		if (list_empty(&mnt->mnt_share)) {
			mnt_release_group_id(mnt);
		} else {
			m = next_peer(mnt);
			list_del_init(&mnt->mnt_share);
			mnt->mnt_group_id = 0;
		}
		CLEAR_MNT_SHARED(mnt);
		transfer_propagation(mnt, m);
	}
	hlist_del_init(&mnt->mnt_slave);
	if (type == MS_SLAVE) {
		mnt->mnt_master = m;
		if (m)
			hlist_add_head(&mnt->mnt_slave, &m->mnt_slave_list);
	} else {
		mnt->mnt_master = NULL;
		if (type == MS_UNBINDABLE)
			mnt->mnt_t_flags |= T_UNBINDABLE;
		else
			mnt->mnt_t_flags &= ~T_UNBINDABLE;
	}
}
```

传播规则可以这样记：

- **shared**：同一 peer group 内的挂载/卸载事件双向复制，`propagate_mnt()` 沿 `mnt_share` 与 `mnt_slave` 树递归；
- **slave**：只从 master 接收事件，不向 master 回传；
- **private**：不接收也不向外传播，是容器挂载树最安全的默认；
- **unbindable**：不能被 bind mount，防止把挂载点复制出去。

容器运行时通常先对宿主机挂载树执行 `mount --make-rprivate /`（或只对容器根路径做 private），在容器 mount namespace 内再把接收挂载点设为 rslave；否则容器里的 `mount()` 可能沿共享 peer group 传回宿主，这是早期容器逃逸的根源之一。

### pivot_root

`chroot()` 只改 `fs->root`，进程若持有旧 root 的 fd 或通过 `..` 仍可能逃逸；容器切换根目录用 `pivot_root(new_root, put_old)`，它要求 `new_root` 与 `put_old` 都是挂载点、`new_root` 在当前 mount namespace 的根下面且不是共享挂载。核心系统调用只是路径解析与 `path_pivot_root()`：

```c
SYSCALL_DEFINE2(pivot_root, const char __user *, new_root,
		const char __user *, put_old)
{
	struct path new __free(path_put) = {};
	struct path old __free(path_put) = {};
	int error;

	error = user_path_at(AT_FDCWD, new_root,
			LOOKUP_FOLLOW | LOOKUP_DIRECTORY, &new);
	if (error)
		return error;

	error = user_path_at(AT_FDCWD, put_old,
			LOOKUP_FOLLOW | LOOKUP_DIRECTORY, &old);
	if (error)
		return error;

	return path_pivot_root(&new, &old);
}
```

pivot_root 会把旧根移动到 `put_old` 并切换根目录；调用者随后应 `chdir("/")`、卸载旧根（`umount2("/.oldroot", MNT_DETACH)`）并删掉挂载点。LXC/runc 的实际步骤与 rootfs 准备见 [LXC](/docs/CS/OS/Linux/LXC.md)。

## Other Namespaces

- **UTS**：`struct uts_namespace` 里有 `new_utsname`（`sysname`、`nodename`、`release`、`version`、`machine`、`domainname`）；`sethostname()` 只改当前 UTS namespace 的 `nodename`。
- **IPC**：`struct ipc_namespace` 管 System V 消息队列、信号量、共享内存与 POSIX 消息队列；挂载 `proc` 时 `/proc/sysvipc` 显示当前 IPC namespace 的对象。
- **Cgroup**：`struct cgroup_namespace` 记录一个 `cgroup_root` 与 `user_ns`；它只改变进程看到的 cgroup 根目录视图，不改变任务实际所在的 cgroup，资源控制以 [cgroup v2](/docs/CS/OS/Linux/cgroup/README.md) 的层级为准。
- **Time**：`struct time_namespace` 保存 `vvar_page` 与 boottime/monotonic 偏移；`time_ns_for_children` 允许只让子进程进入新时间视图，容器常用它启动独立的时间基准。

## API and Lifecycle

namespace 的用户态 API 主要有四个：

- `clone()` / `clone3()`：创建新进程并同时创建新 namespace；`clone3()` 支持 `CLONE_NEWTIME`、`CLONE_INTO_CGROUP`、`CLONE_NNP`、`CLONE_AUTOREAP`、`CLONE_PIDFD_AUTOKILL`、`CLONE_EMPTY_MNTNS` 等新 flags；
- `unshare()`：把调用者移入新 namespace（`UNSHARE_EMPTY_MNTNS` 可建空挂载树）；多线程进程涉及 `CLONE_VM`/`CLONE_FS` 等共享项时有额外限制；
- `setns()`：加入已有 namespace；`fd` 可以是 `/proc/<pid>/ns/<type>`，也可以是 pidfd。7.2.7 的 `setns()` 在 `kernel/nsproxy.c` 里先 `prepare_nsset()` 准备临时 `nsproxy`，再 `validate_nsset()` 逐项检查目标进程的 namespace 并安装，最后 `commit_nsset()` 一次性切换——失败不会留下"切了一半"的状态；
- `ioctl()` 于 nsfs fd：`NS_GET_USERNS` 取所属 user namespace fd、`NS_GET_PARENT` 取父 namespace、`NS_GET_NSTYPE` 取类型，以及 7.2.7 新增的 `NS_GET_PID_FROM_PIDNS` / `NS_GET_TGID_FROM_PIDNS`、`NS_MNT_GET_INFO` 等查询接口。

```c
SYSCALL_DEFINE2(setns, int, fd, int, flags)
{
	CLASS(fd, f)(fd);
	struct ns_common *ns = NULL;
	struct nsset nsset = {};
	int err = 0;

	if (fd_empty(f))
		return -EBADF;

	if (proc_ns_file(fd_file(f))) {
		ns = get_proc_ns(file_inode(fd_file(f)));
		if (flags && (ns->ns_type != flags))
			err = -EINVAL;
		flags = ns->ns_type;
	} else if (!IS_ERR(pidfd_pid(fd_file(f)))) {
		err = check_setns_flags(flags);
	} else {
		err = -EINVAL;
	}
	if (err)
		goto out;

	err = prepare_nsset(flags, &nsset);
	if (err)
		goto out;
```

每个 namespace 都有 `struct ns_common`（`ns_type`、`inum`、`ops`、`refcnt`）；最后一个引用释放后，大多数 namespace 通过 `work_struct` 延迟清理，避免在 RCU 读侧临界区里释放。用户态观察用：

```bash
ls -l /proc/$$/ns/              # 每项链接目标的 inode 号相同即共享同一 namespace
readlink /proc/<pid>/ns/pid     # pid:[4026531836] 这类格式
nsenter -t <pid> -m -p -n -u -i -U   # 进入目标进程的多个 namespace
```

### setns 的坑

1. **加入 PID namespace 只影响之后 fork 的子进程**：`setns` 改的是 `pid_ns_for_children`，当前进程不会突然变成新 namespace 里的 PID；要看到效果必须再 `fork()`/`exec()`；
2. **加入 mount namespace 会改调用者的 root/cwd**：如果进程共享 `fs_struct`（多线程），`setns` 会失败或需要先 `unshare(CLONE_FS)`；
3. **权限由目标 namespace 的 `user_ns` 决定**：要加入一个 namespace，调用者在拥有它的 user namespace（或父命名空间）里必须有 `CAP_SYS_ADMIN`；加入 user namespace 本身还受 `user.max_user_namespaces` 等限制；
4. **只加入 user namespace 不会自动给你新 capability**：capability 是与 cred 绑定的，`setns(CLONE_NEWUSER)` 会改 `user_ns` 但不会凭空把 `CapEff` 置满，除非走 `clone`/`unshare` 创建路径或显式 `capset`。

## How Containers Use Namespaces

容器 = 一组 namespace + 一个 rootfs + 一套 cgroup 限额 + 安全策略。以 `docker run` 为例，runc 的启动路径是：

1. **clone3 创建容器主进程**：`CLONE_NEWPID | CLONE_NEWNS | CLONE_NEWUSER | CLONE_NEWNET | CLONE_NEWIPC | CLONE_NEWUTS` 一并指定，子进程一出生就活在全新的视图里（clone 的共享机制见 [pthread](/docs/CS/OS/Linux/proc/pthread.md)）；
2. **pivot_root 切换根文件系统**：把 overlayfs 挂好的容器 rootfs 变成新的 `/`，配合 `chdir("/")`，进程从此"看不见"宿主机文件系统；
3. **exec 用户指定的入口程序**：映像替换后成为容器内的 PID 1。

各 namespace 在容器里的可观察现象：PID ns 让容器内 `ps` 只看到自己；NET ns 给容器独立的网卡与端口空间（veth 怎么接进来见 [Docker 网络](/docs/CS/Container/Docker/net.md) 与 [Virtual](/docs/CS/OS/Linux/net/Virtual.md)）；UTS ns 让每个容器有自己的 hostname；user ns 让容器内 root 映射到宿主普通 uid；mnt ns 让容器有独立 rootfs 与挂载树。

### setns 如何加入 namespace

`docker exec` / `kubectl exec` / `nsenter` 的底层都是 `setns(2)`：打开目标进程的 `/proc/PID/ns/xxx` 拿到 namespace 句柄，再 `setns` 把当前线程"搬"进去。7.2.7 起也可以直接传目标进程的 pidfd，一次加入多个 namespace，减少多次 `setns` 之间目标退出或被替换的竞态。

这也是 [Pod 的 pause 容器](/docs/CS/Container/k8s/Pod.md?id=sandbox-and-the-pause-container) 的实现机制：pause 先创建并持有 Network/IPC/UTS namespace，业务容器逐项 `setns` 加入——因此业务容器崩溃重建不影响 Pod IP，只有 pause 重建才会。

`setns` 需要一个宿主 PID 才能拿到 `/proc/PID/ns/*` 句柄，所以"先找到容器对应的进程"是 `nsenter` 的前置步骤；反过来从某个 PID 反查它属于哪个容器要靠 `/proc/PID/cgroup`，两侧的完整命令见 [容器定位](/docs/CS/Container/locate.md)。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [Container](/docs/CS/OS/Linux/Container/README.md)
- [LXC](/docs/CS/OS/Linux/LXC.md)
- [cgroup](/docs/CS/OS/Linux/cgroup/README.md)
- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)
- [Docker 网络](/docs/CS/Container/Docker/net.md)

## References

1. [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html)
2. [pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)
3. [user_namespaces(7)](https://man7.org/linux/man-pages/man7/user_namespaces.7.html)
4. [mount_namespaces(7)](https://man7.org/linux/man-pages/man7/mount_namespaces.7.html)
5. [network_namespaces(7)](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
6. [Linux 7.2.7 kernel/nsproxy.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/nsproxy.c?h=v7.2.7)
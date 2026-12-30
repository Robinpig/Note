## Introduction

版本基线 **v7.2.7**。

**kernfs（kernel object filesystem）是内核对象导出到用户态的通用文件系统骨架**：它把内存里的一棵树（每个节点一个 `struct kernfs_node`）安全地映射成 VFS 的目录、文件和符号链接，并处理“对象随时可能被销毁”与“用户态可能正打开着文件”之间的竞态。sysfs 是它最广为人知的用户——每个 `kobject` 目录、每个 `attribute` 文件都是 kernfs 节点；**cgroup v2 的统一层级**同样建在一棵 kernfs 树上（`kernel/cgroup/cgroup.c` 里的 `kernfs_root` 与 `cgroup_root`）。理解 kernfs，就理解了为什么删掉一个设备或一个 cgroup 时，已经打开的 fd 不会读到崩溃的数据，新的 `open` 会得到 `-ENODEV`。

它的源码在 `fs/kernfs/`（`dir.c`、`file.c`、`inode.c`、`mount.c`）与 `include/linux/kernfs.h`；sysfs 的包装在 `fs/sysfs/`（见 [sysfs](/docs/CS/OS/Linux/fs/sysfs.md)），cgroup 的用法见 [cgroup](/docs/CS/OS/Linux/cgroup/README.md)。与 [procfs](/docs/CS/OS/Linux/fs/proc.md) 相比，kernfs 不提供“按名字挂全局 pde 树 + 每次 read 现算”的模型，而是要求调用者为每个目录/文件节点明确指定 `kernfs_ops`，由 kernfs 统一完成 VFS 缓存、权限、poll 与生命周期管理。

<div style="text-align: center;">

![kernfs 节点树、active 引用与删除](../img/linux-kernfs.svg)

</div>

<p style="text-align: center;">图 1. kernfs 节点树、active 引用与删除：左卡是 `kernfs_node` 的字段与三种节点类型；中卡是 lookup/回调前必须先拿 active 引用，否则返回 `-ENODEV`；右卡是 `kernfs_remove()` 先打标记、再 `kernfs_drain()` 等正在进行的回调退出、最后 RCU 释放；下方对照 sysfs 与 cgroup 两种用法。</p>

## Data Model: kernfs_node and kernfs_root

`struct kernfs_node`（`include/linux/kernfs.h`）的字段不多，但每个都对应一条生命线：

```c
struct kernfs_node {
	atomic_t		count;
	atomic_t		active;
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map	dep_map;
#endif
	struct kernfs_node	__rcu *__parent;
	const char		__rcu *name;

	struct rb_node		rb;

	const struct ns_common	*ns;	/* namespace tag */
	unsigned int		hash;	/* ns + name hash */
	unsigned short		flags;
	umode_t			mode;

	union {
		struct kernfs_elem_dir		dir;
		struct kernfs_elem_symlink	symlink;
		struct kernfs_elem_attr		attr;
	};

	u64			id;
	void			*priv;
	struct kernfs_iattrs	*iattr;
	struct rcu_head		rcu;
};
```

- **`count` 与 `active` 分离**：注释写明“只要持有 count 引用，节点内存本身可访问；要解引用节点承载的外层对象（如 kobject）必须持有 active 引用”。`count` 是对象生命期引用；`active` 用 `KN_DEACTIVATED_BIAS`（`INT_MIN + 1`）作为“已停用”偏置——正常激活节点时 `active > 0`，删除时把偏置加进去使其变为负数，新来的 `kernfs_get_active()` 失败；
- **`__parent` / `name` 用 `__rcu` 标注**：节点可能被 rename 或移动，读它们要走 `kernfs_parent()`/`kernfs_name()` 等 RCU 安全接口；`__parent`、`name` 的修改由 `kernfs_rwsem` 与 `kernfs_rename_lock` 协同；
- **三种节点类型**由 `flags & KERNFS_TYPE_MASK` 区分：`KERNFS_DIR`（`dir` 里有 `children` 红黑树、`subdirs` 计数、`root`、用于负 dentry 重验证的 `rev` 以及 `kernfs_syscall_ops`）、`KERNFS_FILE`（`attr` 里有 `ops`、`size`、`open` 环形/共享状态）、`KERNFS_LINK`（`symlink.target_kn` 直接指向目标节点）；
- **`id` 与 inode 号**：64 位 inode 系统上 `id` 直接就是 inode 号；32 位系统上低 32 位作 ino、高位作 generation，避免 inode 号回收后被旧 fd 误用；`id` 由每个 `kernfs_root` 的 `ino_idr` 分配；
- **`iattr`** 存独立于节点的 inode 属性（uid/gid/mode/时间戳/xattr），不随节点基础字段一起暴露；
- **`priv`** 留给使用方：sysfs 目录存 `kobject`，属性文件存 `attribute`，cgroup 目录存 `cgroup`。

每个 kernfs 层级有一个 `struct kernfs_root`（`fs/kernfs/kernfs-internal.h`）：包含根节点 `kn`、根标志 `flags`、inode 号分配器 `ino_idr`、可选的 `syscall_ops`、所有挂载它的 superblock 链表 `supers`、`deactivate_waitq`，以及三把读写信号量——`kernfs_rwsem`（保护节点树与 active/删除）、`kernfs_iattr_rwsem`（保护属性与 iattr）、`kernfs_supers_rwsem`（保护挂载/卸载）。

## Creation, Namespaces and Activation

使用方通过一组 `kernfs_create_*` 接口建节点（以 `dir.c` 为多数）：

- `kernfs_create_root(syscall_ops, flags, priv)`：建一棵树并返回 `kernfs_root *`；若带 `KERNFS_ROOT_CREATE_DEACTIVATED`，根及其下节点初始不可见，需要显式 `kernfs_activate()` 才整体对外可见，便于“先把一整组节点建好，再原子地一起亮相”；
- `kernfs_create_dir_ns(parent, name, mode, uid, gid, priv, ns)`：在父目录红黑树中按 `(hash, name, ns)` 插入新目录；带 namespace 的节点在查找时要求挂载带匹配的 `ns_tag`（sysfs 用 net namespace 让每个容器只看到自己的网卡等对象）；重名会返回 `-EEXIST`；
- `__kernfs_create_file(parent, name, mode, uid, gid, size, ops, priv, ns, key)`：建属性文件；`ops` 为 `kernfs_ops`，决定该文件支持 seq 读/原始读写/poll/mmap 中的哪些能力；
- `kernfs_create_link(parent, name, target)`：建指向另一个 kernfs 节点的符号链接，`target` 是 `kernfs_node` 而非路径字符串，因此重命名目标不影响链接；
- `kernfs_activate(kn)`：递归把子树节点标记为激活（`KERNFS_ACTIVATED` 位），使其对 lookup 可见；在建节点流程末尾若根未设置 `CREATE_DEACTIVATED` 会自动调用。

节点的创建/删除/改名都在 `kernfs_rwsem` 写锁下完成；查找在读锁下通过 `kernfs_find_ns()` 用 `hash` 定位红黑树节点。

## Lookup, Inode and dentry

VFS 侧对目录的 `lookup` 落到 `kernfs_iop_lookup()`：

```c
struct dentry *kernfs_iop_lookup(struct inode *dir, struct dentry *dentry, unsigned int flags)
{
	struct kernfs_node *parent = dir->i_private;
	struct kernfs_node *kn;
	struct kernfs_root *root;
	struct inode *inode = NULL;
	const struct ns_common *ns = NULL;

	root = kernfs_root(parent);
	down_read(&root->kernfs_rwsem);
	if (kernfs_ns_enabled(parent))
		ns = kernfs_info(dir->i_sb)->ns;

	kn = kernfs_find_ns(parent, dentry->d_name.name, ns);
	if (kn) {
		if (!kernfs_active(kn)) {
			up_read(&root->kernfs_rwsem);
			return NULL;
		}
		inode = kernfs_get_inode(dir->i_sb, kn);
		...
	}
	if (!IS_ERR(inode))
		kernfs_set_rev(parent, dentry);
	up_read(&root->kernfs_rwsem);
	return d_splice_alias(inode, dentry);
}
```

要点：

- **inode 的 `i_private` 直接指向 `kernfs_node`**，所以目录 lookup 拿父 inode 就能还原父节点；
- **未激活节点对 VFS 不可见**：`!kernfs_active(kn)` 时返回 `NULL`，`lookup` 不创建对应的 inode，用户态表现为不存在；
- **负 dentry 重验证**：父目录有 `rev` 修订号，节点增删改会增长 `rev`；dentry 重验证（`kernfs_dop_revalidate()`）发现 `rev` 变化就丢弃缓存的负项，避免“刚创建的文件一直 ENOENT”；
- **inode 复用与生命周期**：`kernfs_get_inode()` 把 `kn->id` 作为 inode 号，`i_private = kn` 并增加节点 `count`；`super_operations` 的 `evict_inode`（`kernfs_evict_inode`）在 inode 释放时 `kernfs_put(kn)`，因此 inode 缓存与节点引用是配平的。`super_operations` 由通用的 `kernfs_sops` 提供，包含 `statfs`、`show_options`、`show_path` 与 `drop_inode`/`evict_inode`。

符号链接节点在 `get_link` 时由 `kernfs_iop_get_link()` 直接用 `target_kn` 拼出路径或返回节点引用，不依赖之前解析的字符串，所以重命名目标后链接仍然有效。

## Read, Write, Poll and mmap

每个文件节点携带 `const struct kernfs_ops *ops`，其成员按能力组合：

- **seq 读**：提供 `seq_show` 时读取走 `seq_file`，`seq_start/seq_next/seq_stop` 可省略（等价单条记录）；`kernfs_fop_read_iter` → `seq_read`，`seq_file->private` 指向该次 open 的 `kernfs_open_file`；
- **原始读写**：提供 `read`/`write` 时数据经内核缓冲中转；读大于 `PAGE_SIZE` 会被拆成多次 `PAGE_SIZE` 操作；写默认也按 `PAGE_SIZE` 分块，若设置了 `atomic_write_len`，不超过该长度的写原子执行、超过则返回 `-E2BIG`；
- **`prealloc`**：在 open 时为读写预分配缓冲（`of->prealloc_buf`）；注释约束 `seq_show` 自己用 seq_read 分配缓冲，不能与 `prealloc` 同时用；
- **`poll`/`mmap`/`llseek`**：由 `kernfs_open_file` 转发；`mmap` 要求节点有 `KERNFS_HAS_MMAP` 标志，打开文件时记录 `of->mmapped` 与 `of->vm_ops`，删除节点时 `kernfs_drain_open_files()` 会 unmap 正在映射的 vma 并等待相关操作完成。

每次 `open` 会创建 `struct kernfs_open_file`（`kn`、`file`、`seq_file`、`priv`、`mutex`、`prealloc_buf`、`atomic_write_len` 等），实现“每个打开实例独立状态”：同一个属性文件被多个进程同时打开，各自有独立的 `seq_file` 位置与缓冲，互不串扰。

`kernfs_fop_open()` 的第一件事就是 `kernfs_get_active(kn)`，失败返回 `-ENODEV`；随后根据 `ops` 初始化 `seq_file` 或预分配缓冲、递增节点的 open 计数（`kernfs_get_open_node()` 按节点维护 `kernfs_open_node` 与 event 计数），再调 `ops->open(of)`。`release` 反向调用 `ops->release()`、递减 open 计数并 `kernfs_put_active(kn)`。

## Removal: Mark, Deactivate, Drain, Free

kernfs 最精华的部分是**删除与并发读写的协调**。`kernfs_remove(kn)` 进入 `__kernfs_remove()`：

1. **先阻断新使用**：在 `kernfs_rwsem` 写锁下，对整个子树（包括自身）遍历：
   - `pos->flags |= KERNFS_REMOVING`；
   - 若节点处于激活状态（`kernfs_active(pos)`），给 `pos->active` 加上 `KN_DEACTIVATED_BIAS`，使 `active` 变为负数。`kernfs_get_active()` 用 `atomic_inc_not_zero()` 的变体检查 `__kernfs_active()`，从此失败；
2. **逐节点 `kernfs_drain(pos, true)`**：等待 `root->deactivate_waitq` 直到 `atomic_read(&kn->active) == KN_DEACTIVATED_BIAS`，即所有已经拿到 active 引用的回调（正在执行的 show/store、open、lookup、mmap）全部 `kernfs_put_active()` 退出。注意 `kernfs_drain()` 在等待前会**主动释放 `kernfs_rwsem` 写锁**（必要时也释放 `kernfs_supers_rwsem` 读锁），否则正在进行的回调若需要拿 `kernfs_rwsem` 读锁就会死锁；等完后重新获取；
3. **处理打开文件**：若节点需要 drain open files，`kernfs_drain_open_files()` 遍历 `kernfs_open_node->files`，对映射中的文件 `unmap_mapping_range()` 解除 vma，对声明了 `KERNFS_HAS_RELEASE` 的文件强制 `kernfs_release_file()`；
4. **摘除并释放**：`kernfs_unlink_sibling(pos)` 从父节点红黑树摘除，更新父目录的 `iattr` 时间；随后 `kernfs_put(pos)`。当 `count` 归零时，节点通过 `kernfs_free_rcu()` 在 RCU 宽限期后释放，保证并发查找/路径遍历者不会踩到刚释放的内存。

这套机制解释了驱动侧的一条硬规则：**在 `kernfs_remove()` 返回之前，所有已经在执行的 `show()`/`store()`/`open()` 回调都会被执行完**。所以，驱动可以在 `remove` 之后释放私有数据；反过来，**回调里绝对不能阻塞等待“删除完成”**（例如自己等一个只有 `kernfs_remove()` 返回后才释放的资源），否则 `kernfs_drain()` 会一直等到超时/死锁。

## Mounting and Superblock Sharing

`kernfs_get_tree()` 是 `fs_context` 的 `get_tree` 入口，供 sysfs、cgroup 等在其上构建自己的文件系统：

- 用 `sget_fc(fc, kernfs_test_super, kernfs_set_super)` 按“同一个 `kernfs_root` + 同一个 `ns_tag`”复用已有 `super_block`：`kernfs_test_super()` 比较 `kernfs_super_info` 的 root 与 ns 指针；这样多个挂载点（例如不同 mount namespace 里的 `/sys`）共享同一套 dentry/inode 缓存与节点树；
- `kernfs_fill_super()` 设置 `sb->s_op = &kernfs_sops`、`s_time_gran = 1`、根 dentry 由 `kernfs_root_to_node(root)` 生成；`kill_sb` 里把 `super_block` 从 root 的 `supers` 链表摘除并释放 `kernfs_super_info`；
- 挂载项 `KERNFS_ROOT_SUPPORT_EXPORTOP` 时支持 `exportfs`（NFS export 可读 `fhandle`，`kernfs_encode_fh()` 直接把 `kn->id` 写进 file handle）；`KERNFS_ROOT_SUPPORT_USER_XATTR` 打开用户 xattr 写入；
- `KERNFS_ROOT_EXTRA_OPEN_PERM_CHECK` 是给 sysfs 用的兼容开关：普通文件若连 `S_IRUGO`/`S_IWUGO` 对应位都没有，即使打开者拥有 `CAP_DAC_OVERRIDE` 也返回 `-EACCES`。cgroup 与 sysfs 的权限模型不同，因此是否启用由各自的 `kernfs_create_root()` 标志决定。

## Two Users: sysfs and cgroup v2

- **sysfs**：`sysfs_init()` 在启动时调用 `kernfs_create_root(NULL, KERNFS_ROOT_EXTRA_OPEN_PERM_CHECK, NULL)` 建立全局 `sysfs_root`，然后注册 `sysfs` 文件系统。`fs/sysfs/dir.c` 的 `sysfs_create_dir_ns()` 调 `kernfs_create_dir_ns()`，`fs/sysfs/file.c` 的 `sysfs_add_file_mode_ns()` 根据 `sysfs_ops` 选择 `sysfs_file_kfops_rw/ro/wo/empty` 并调 `__kernfs_create_file()`；删除走 `kernfs_remove()`。sysfs 的 `kernfs_ops` 即 `sysfs_kf_seq_show`/`sysfs_kf_write`，它们再把请求转给 `attribute` 所属的驱动 `show/store`；
- **cgroup v2**：`cgroup_root` 内嵌一个 `kernfs_root`，每个 `cgroup` 内嵌 `kernfs_node`；`cgroup_mkdir()`/`cgroup_rmdir()`/`cgroup_rename()` 由 `kernfs_syscall_ops` 暴露给 VFS 的 `mkdir`/`rmdir`/`rename`（用户态 `mkdir /sys/fs/cgroup/foo` 实际走 kernfs 的 `kernfs_iop_mkdir` → `cgroup_mkdir`）。控制器接口文件不是每个 cgroup 手工建属性，而是由 `cftype` 表在创建 cgroup 时批量生成，读写走 cgroup 的 `kernfs_ops` → `cftype->seq_show`/`write`。cgroup 的 `kernfs_root` 通常设置 `KERNFS_ROOT_SUPPORT_EXPORTOP` 与 `SUPPORT_USER_XATTR`，并通过 `kernfs_get_tree()` 与 sysfs 一样按 root 共享 superblock。

调试时可以在 `/sys/kernel/debug/kernfs`（`CONFIG_DEBUG_FS` 且内核开启调试项时）查看树，或用 `bpftrace`/kprobe 挂 `kernfs_remove`、`kernfs_drain`、`kernfs_drain_open_files` 观察删除等待；用户态 `strace` 看到删除后的 `open`/`read` 返回 `-ENODEV`、`-EIO` 或 `-ENOENT` 都属于预期路径，关键是驱动不要在回调里长时间阻塞，否则删除会卡在 drain。

## Links

- [fs (VFS)](/docs/CS/OS/Linux/fs/fs.md)
- [sysfs](/docs/CS/OS/Linux/fs/sysfs.md)
- [procfs](/docs/CS/OS/Linux/fs/proc.md)
- [cgroup 总览](/docs/CS/OS/Linux/cgroup/README.md)
- [udev](/docs/CS/OS/Linux/dev/udev.md)

## References

1. [Linux 7.2.7 include/linux/kernfs.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/kernfs.h?h=v7.2.7)
2. [Linux 7.2.7 fs/kernfs/dir.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/kernfs/dir.c?h=v7.2.7)
3. [Linux 7.2.7 fs/kernfs/file.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/kernfs/file.c?h=v7.2.7)
4. [Linux 7.2.7 fs/kernfs/inode.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/kernfs/inode.c?h=v7.2.7)
5. [Linux 7.2.7 fs/kernfs/mount.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/kernfs/mount.c?h=v7.2.7)
6. [Linux 7.2.7 fs/kernfs/kernfs-internal.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/kernfs/kernfs-internal.h?h=v7.2.7)
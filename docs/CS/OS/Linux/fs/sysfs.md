## Introduction

版本基线 **v7.2.7**。

**sysfs 是 Linux 统一设备模型（device model）的文件系统视图**，通常挂载在 `/sys`，自 2.6 引入。它把内核里的对象层级——总线、设备、驱动、类（class）、电源域、模块参数——导出成目录与文件：目录对应 `kobject`，属性文件对应 `attribute` 或 `bin_attribute`，文件内容是内核在读写时调用 `show()`/`store()` 现场生成或解析的。用户态通过读这些文件获取拓扑与状态，在权限允许时写文件触发动作，也可以用 `poll`/`inotify`/netlink 监听热插拔与状态变化。

sysfs 的底层不是从零写的独立文件系统，而是建立在 [kernfs](/docs/CS/OS/Linux/fs/kernfs.md) 之上：kernfs 提供目录树、inode/dentry 映射、`kernfs_ops` 读写回调、active 引用与删除时的 drain 机制，sysfs 只负责把 `kobject`/`attribute` 翻译成 kernfs 节点。与 [procfs](/docs/CS/OS/Linux/fs/proc.md) 的“按名字注册 + 回调生成”不同，sysfs 的结构由**内核对象生命周期自动驱动**：设备注册时目录出现，设备热拔掉时目录消失，目录的父子关系就是 kobject 的父子关系。通用 VFS 抽象见 [fs](/docs/CS/OS/Linux/fs/fs.md)，之上由 [udev](/docs/CS/OS/Linux/dev/udev.md) 把设备事件转成 `/dev` 节点与稳定命名。

<div style="text-align: center;">

![sysfs 对象模型与读写路径](../img/linux-sysfs.svg)

</div>

<p style="text-align: center;">图 1. sysfs 对象模型与读写路径：左卡是 `kobject` 注册目录、属性文件挂入 kernfs 节点；中卡是读经 seq_file 调 `sysfs_ops->show`、写经 `sysfs_kf_write` 调 `store`；右卡是 sysfs 只导出状态、热插拔事件由 `kobject_uevent` 广播给 udev；下方是单值/ABI/动作型写入等约定与坑。</p>

## Layout: Views Over One Device Tree

`/sys` 下的主要子目录：

| 路径 | 内容 |
| --- | --- |
| `/sys/devices` | 设备树的**真身**，按内核发现设备的拓扑（平台总线、PCI、USB 等）组织，所有其他视图多是指向它的符号链接 |
| `/sys/bus` | 按总线类型（pci、usb、platform、net…）分类，下有 `devices/` 与 `drivers/` |
| `/sys/class` | 按**功能类**组织：net、block、tty、input、power_supply、gpio… |
| `/sys/block` | 块设备符号链接（历史保留，新结构在 class/block） |
| `/sys/module` | 每个已装载[内核模块](/docs/CS/OS/Linux/module/LKM.md)的参数、引用计数、持有者 |
| `/sys/fs` | 各文件系统自身的控制项（cgroup、fuse、btrfs 等） |
| `/sys/kernel` | 内核全局对象，如 kobject、调试与安全相关条目、mm 大页参数 |
| `/sys/power`、`/sys/dev/.../power` | 电源管理、运行时 PM、唤醒控制 |
| `/sys/dev/char`、`/sys/dev/block` | 主/次设备号到真实设备的索引，udev 建 `/dev` 节点时用 |

同一个设备常同时出现在拓扑视图与功能视图：`/sys/devices/pci0000:00/0000:00:1f.2/ata1/host0/.../block/sda` 是真身，`/sys/class/block/sda`、`/sys/block/sda` 是指向它的符号链接。**符号链接不是复制**：通过任一路径读写属性，实际落到同一个 kernfs 节点，内核对象也只有一份。

## kobject to kernfs: How Objects Become Directories

sysfs 的内部基础是统一设备模型的核心对象 **kobject**：

- 每个 `struct kobject` 有引用计数（`kref`）、名字、`parent` 指针、`ktype`（含 `release` 回调与 `sysfs_ops`）、以及一个指向 sysfs 目录节点的 `struct kernfs_node *sd`；
- `kobject_add()` → `kobject_add_internal()` 建立父子关系并调用 `sysfs_create_dir_ns(kobj, ns)`；后者找到父 kobject 的 `sd`（没有父则用 `sysfs_root_kn`），调用 `kernfs_create_dir_ns(parent, kobject_name(kobj), 0755, uid, gid, kobj, ns)`，把返回的节点存进 `kobj->sd`。**目录的私有数据 `kn->priv` 就是 kobject**；
- 属性文件通过 `sysfs_create_file_ns(kobj, attr, ns)` → `sysfs_add_file_mode_ns()` 创建，最终调用 `__kernfs_create_file(parent, attr->name, mode, uid, gid, PAGE_SIZE, ops, attr, ns, key)`；**文件的 `kn->priv` 就是 `struct attribute`**（二进制属性则是 `bin_attribute`），属性所属的 kobject 通过节点的父目录回溯 `sysfs_file_kobj()` 得到；
- **属性组（attribute_group）** 与 `DEVICE_ATTR_RO/RW/WO` 宏是批量创建属性的便利层：设备驱动在 `probe()` 里 `device_create_file()` 或 `sysfs_create_group()`，卸载/`remove()` 时反向删除；属性文件的存在时间必须短于 kobject 的生命周期，否则 `show()` 会踩到已释放的私有数据。

设备模型里 `struct device`、`struct device_driver`、`struct class`、`struct bus_type` 等都**内嵌一个 kobject**，因此自动获得 sysfs 表示。层级关系由 `device_add()` 时 `dev->kobj.parent` 指向总线/父设备决定；`class_compat`/`class` 视图则通过 `sysfs_create_link()` 创建跨目录的符号链接，这就是 `/sys/class/net/eth0` 与 `/sys/devices/.../net/eth0` 并存的来源。

一个容易忽略的细节：sysfs 目录/文件的 uid/gid 默认从父 kobject 继承（`kobject_get_ownership()`，网卡等可按 namespace 改写），不是简单等于 root；命名空间（网络 namespace 等）下同一设备可能在每个 netns 的 sysfs 视图里有对应的 `ns` 标签，`kernfs_node->ns` 与 `hash` 参与查找，`/sys/class/net` 在容器里只显示本 netns 的网卡。

## Attributes and Read/Write Path

`attribute` 只有名字、权限位；真正做事的是 `sysfs_ops`（通常挂在 `ktype` 或 `attribute_group` 里）：

```c
struct attribute {
	const char		*name;
	umode_t			mode;
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	bool			ignore_lockdep:1;
	struct lock_class_key	*key;
	struct lock_class_key	skey;
#endif
};

struct sysfs_ops {
	ssize_t	(*show)(struct kobject *, struct attribute *, char *);
	ssize_t	(*store)(struct kobject *, struct attribute *, const char *, size_t);
};
```

sysfs 根据 `sysfs_ops` 的 `show`/`store` 是否为空选择 `sysfs_file_kfops_rw/ro/wo/empty` 这组 `kernfs_ops`，再把 attr 存在 `kn->priv`。读写路径（`fs/sysfs/file.c`）：

- **读**：`open` 后走 kernfs 的 `seq_file` 机制，`sysfs_kf_seq_show()` 用 `seq_get_buf()` 拿到至少 `PAGE_SIZE` 的缓冲并清零，调用 `ops->show(kobj, kn->priv, buf)`，检查返回值 `count >= PAGE_SIZE` 时打印 `WARN`（“OOB write or bad count”）并截断到 `PAGE_SIZE-1`，最后 `seq_commit(sf, count)`。因此 **show 必须把内容写进传入的 `buf`、返回写入的字节数，不能超过一页**；
- **写**：`sysfs_kf_write()` 不经过 seq_file，直接把内核缓冲（已经 `copy_from_user` 过的数据）与 `count` 交给 `ops->store(kobj, kn->priv, buf, count)`；**store 返回的值必须等于 `count` 才算整个写成功**，返回 0/小于 count/负数分别会被用户态看到短写或错误。kernfs 的写缓冲大小是 `PAGE_SIZE`，一次写入超过一页会被拆分或拒绝——大块配置要走 `bin_attribute`、netlink 或 ioctl；
- **无 mmap 的普通属性**：`size` 在 `__kernfs_create_file()` 时传 `PAGE_SIZE`，所以 `stat` 看到的文件大小固定为 4096，实际读到的长度由 `show()` 决定；
- **`bin_attribute`**：用于固件、EEPROM、大块二进制数据，`read`/`write` 带 `loff_t pos` 与 `size_t count`，可以指定真实 `size`、支持 `llseek` 与 `mmap`；`sysfs_add_bin_file_mode_ns()` 根据 `read`/`write`/`mmap` 是否为空选择 `sysfs_bin_kfops_*`，不支持二进制数据的属性不要用 `bin_attribute`（会触发 `WARN_ON`）。

**属性函数不是“存值”而是“执行语义”**：`show()` 应返回当前硬件/内核状态，`store()` 解析字符串并调用驱动操作；返回成功前要确保操作真的生效，否则用户态脚本会在失败时继续往下走。sysfs 约定**一个属性只表达一个值**（单行文本，读回能再写回），多值请拆成多个属性；属性格式是对用户态的 ABI，稳定后不能随意改单位、分隔符或字段顺序，内核文档要求新增/变更属性时同步更新 `Documentation/ABI/`。

## uevent, udev and Hotplug

sysfs 本身只提供**状态与属性文件**，热插拔事件是另一条通道 `kobject_uevent()`：

1. 设备添加/删除/状态变化时，内核组装环境变量 `ACTION`（add/remove/change 等）、`DEVPATH`、`SUBSYSTEM`、`MAJOR`/`MINOR`、`DEVNAME`、`MODALIAS` 等；
2. 通过 netlink 套接字（`NETLINK_KOBJECT_UEVENT`）向用户态广播，同时兼容写 `/sys/.../uevent` 文件触发同一路径；挂载时 `CONFIG_UEVENT_HELPER` 的旧 `/proc/sys/kernel/hotplug` 机制已基本被 netlink 取代；
3. 用户态 [udev](/docs/CS/OS/Linux/dev/udev.md) 监听 netlink：在 `/dev`（devtmpfs 已由内核建好基础节点）上调整权限、建 `/dev/disk/by-id`、`by-uuid` 等稳定符号链接、按 `MODALIAS` 调 `modprobe`、执行规则里的 `RUN` 程序；设备属性也能从 sysfs 再读（规则里的 `ATTR{}`/`ATTRS{}`）。

调试热插拔常用：

```bash
# 查看某设备全部 sysfs 属性，用于写 udev 规则
udevadm info -a -n /dev/sdb
udevadm info -q property -n /dev/sdb

# 实时监听内核与 udev 事件
udevadm monitor --kernel --udev

# 改完规则后重放设备事件、等待队列处理完
echo add > /sys/class/net/eth0/uevent
udevadm trigger --subsystem-match=usb --action=add
udevadm settle
```

注意 `echo add > /sys/.../uevent` 只是**重放事件**，不会重新枚举硬件；真正驱动重加载需走 `driver_override` + `unbind`/`bind` 或 `/sys/bus/pci/devices/.../remove` 再 rescan。

## sysfs vs procfs vs debugfs vs configfs

| 文件系统 | 挂载点 | 定位 | 数据来源 | 稳定性 |
| :-- | :-- | :-- | :-- | :-- |
| sysfs | `/sys` | 统一设备模型、kobject 属性 | 内核对象属性，随对象生命周期增删 | ABI 较稳定，面向用户程序 |
| procfs | `/proc` | 进程信息 + `/proc/sys` 调优 | pde 树 + proc_ops 现场生成 | 大部分稳定，历史条目混杂 |
| debugfs | `/sys/kernel/debug` | 开发者调试信息 | 驱动调试回调，常直接暴露内部状态 | **不稳定**，不应用于生产逻辑 |
| configfs | `/sys/kernel/config` | 从用户态“创建对象/配置” | 目录操作触发 `config_item` 创建/销毁 | 较稳定，适合可组合的内核子系统（USB gadget、nvmet 等） |

选择原则：**设备拓扑与硬件状态放 sysfs；进程/全局 sysctl 放 procfs；需要用户态主导创建对象的配置放 configfs；调试放 debugfs**。把大段文本、复杂策略配置塞进 sysfs 会破坏“单值 ABI”约定；反过来，在 `/proc` 里按设备层级建目录又不如 sysfs 的 kobject 生命周期自动管理可靠。

## Observability and Common Pitfalls

- **读 sysfs 的典型错误**：`open` 成功但 `read` 返回 `-ENODEV`/`-ENOENT`——设备在打开后被热拔，kernfs 的 active 引用会让 `get_active()` 失败并返回 `-ENODEV`；脚本应重试或重新枚举，而不是把 0 当作真实值；
- **写属性只写一半**：`store()` 返回短写或 `-EINVAL` 时 `echo` 可能已经触发部分副作用（尤其是包含多个字段的命令型属性）；驱动应尽量先完整解析再执行，用户态用 `cat` 读回验证；
- **数值格式与权限**：十六进制/十进制、带不带 `0x`、单位（毫秒/字节）因属性而异；权限位在 `DEVICE_ATTR_RW` 的 `mode` 里声明，open 时由 kernfs/sysfs 按节点模式与 `sysfs_ops` 检查；不要依赖 `chmod` 改内核导出的属性权限，重新注册或重启后不会保留，且是否允许改由 kernfs 的 setattr 策略决定；
- **不要直接改 `/sys/class/...` 的 symlink 或手建目录**：`/sys` 是内核导出的视图，目录由 `kobject_add` 创建，手工改动不会持久也无效；正确的做法是写驱动提供的属性或通过 uevent/udev 规则；
- **uevent 风暴**：设备频繁 `kobject_uevent()` 会刷爆 udev 队列、拖慢启动；驱动只在状态真正变化时发 `change` 事件，`uevent` 环境变量别塞大字符串；
- **排查设备路径**：`udevadm info -a -n /dev/sdX` 看父链与属性；`ls -l /sys/class/block/sda` 看 symlink 指向真身；`readlink -f /sys/class/net/eth0`；`/sys/kernel/debug/devices_deferred`（或 `dmesg | grep deferred`）看 probe 失败的驱动；
- **看 sysfs 属性对应的实现**：`grep -rn "DEVICE_ATTR_RW(name)" drivers/` 找 `show_name`/`store_name`；`bpftrace`/kprobe 挂 `sysfs_kf_seq_show`、`sysfs_kf_write` 或具体驱动回调，可统计哪个属性被频繁读写；
- **并发与锁**：`show()`/`store()` 在进程上下文执行、可以睡眠；但同一属性的多次写可能并发进入（不同 fd/CPU），驱动需要用自己的 mutex 保护共享状态；sysfs 本身不提供跨属性的原子事务。

## Links

- [fs (VFS)](/docs/CS/OS/Linux/fs/fs.md)
- [kernfs](/docs/CS/OS/Linux/fs/kernfs.md)
- [procfs](/docs/CS/OS/Linux/fs/proc.md)
- [udev](/docs/CS/OS/Linux/dev/udev.md)
- [device model](/docs/CS/OS/Linux/dev/device.md)
- [LKM](/docs/CS/OS/Linux/module/LKM.md)

## References

1. [Linux 7.2.7 fs/sysfs/file.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/sysfs/file.c?h=v7.2.7)
2. [Linux 7.2.7 fs/sysfs/dir.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/sysfs/dir.c?h=v7.2.7)
3. [Linux 7.2.7 fs/sysfs/mount.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/sysfs/mount.c?h=v7.2.7)
4. [Linux 7.2.7 include/linux/sysfs.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/sysfs.h?h=v7.2.7)
5. [Kernel Documentation: sysfs — The filesystem for exporting objects](https://docs.kernel.org/filesystems/sysfs.html)
6. [sysfs rules and conventions](https://www.kernel.org/doc/Documentation/filesystems/sysfs-rules.txt)
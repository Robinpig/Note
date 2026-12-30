## Introduction

版本基线 **v7.2.7**。

这一页是**开发视角**的模块笔记：怎么写出一个能编译、能加载、能在运行期观察和调参的 `.ko`。内核如何验签、分节、解析符号、布局七类内存、维护引用计数与卸载状态机，属于 [LKM](/docs/CS/OS/Linux/module/LKM.md) 的机制部分。先用一张图把“写模块要碰到的五个接口”和内核加载器对齐：

<div style="text-align: center;">

![模块开发骨架与加载对应关系](../img/linux-module-dev.svg)

</div>

<p style="text-align: center;">图 1. 模块开发骨架：左侧是一个 .ko 从源码到 insmod 的步骤；中间是源码骨架里 module_init/module_exit、MODULE_LICENSE、MODULE_DEVICE_TABLE、module_param 与内核入口的对应；右侧是 Kbuild 规则、交叉编译变量与 initcall 级别速查。</p>

## Minimal Module Skeleton

一个最小模块只需要四样东西：**入口、出口、许可证、元信息**。

```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>

static int __init my_test_init(void)
{
	pr_info("my first kernel module init\n");
	return 0;
}

static void __exit my_test_exit(void)
{
	pr_info("goodbye\n");
}

module_init(my_test_init);
module_exit(my_test_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("robin");
MODULE_DESCRIPTION("my test kernel module");
MODULE_ALIAS("my-test");
```

逐行看几个容易写错的地方：

- **`__init` / `__exit`**：`__init` 把函数放进 `.init.text`，模块 init 成功后这段内存会被释放，所以 `__init` 函数里不能注册之后还会回调的函数；`__exit` 放进 `.exit.text`，只在卸载时调用，编进内核（`!MODULE`）时被丢弃。
- **返回值**：init 返回 `0` 成功；失败返回**负的 errno**（`-ENOMEM`、`-ENODEV` 等），内核据此回滚整个加载。返回正数只会触发告警，模块仍被视为加载成功。
- **`MODULE_LICENSE("GPL")`**：不只是声明。许可证影响能否使用 `EXPORT_SYMBOL_GPL()` 导出的符号；非 GPL 兼容许可证会打上 taint，并在依赖 GPL-only 符号时失败。内核文档把 `"Dual BSD/GPL"`、`"Dual MIT/GPL"` 等视为 GPL 兼容，空许可证按 proprietary 处理。
- **`pr_info` 而不是 `printk(KERN_INFO ...)`**：效果相同，前者级别语义更清楚。模块日志会带 `模块名:` 前缀，别自己再加一遍。
- **`MODULE_ALIAS`**：告诉 `modprobe`/`udev` 一种“按别名找模块”的方式；驱动类模块更常用 `MODULE_DEVICE_TABLE`，由 Kbuild 在编译期生成 alias。
- **初始化失败要反注册**：init 里若已注册字符设备/`proc` 节点/miscdevice，后续步骤失败必须倒序撤销再返回错误，否则模块被回滚卸载后留下悬空注册。

### module_init / module_exit 宏的两副面孔

`include/linux/module.h` 里这对宏在“编成模块”和“编进内核”两种情况下展开不同：

```c
#ifndef MODULE
...
#define module_init(x)	__initcall(x);
#define module_exit(x)	__exitcall(x);

#else /* MODULE */
...
#define module_init(initfn)					\
	static inline initcall_t __inittest(void)		\
	{ return initfn; }					\
	int init_module(void) __copy(initfn) __attribute__((alias(#initfn)));

#define module_exit(exitfn)					\
	static inline exitcall_t __exittest(void)		\
	{ return exitfn; }					\
	void cleanup_module(void) __copy(exitfn) __attribute__((alias(#exitfn)));
```

- **模块模式（`MODULE` 已定义）**：`module_init(my_test_init)` 实际是把 `init_module` 符号做成 `my_test_init` 的别名，并把 `init_module` 的类型检查塞进一个内联函数里——写错函数签名（参数或返回值不符合 `int (*)(void)`）会编译报错。这也是为什么内核加载器只需找 `init_module`/`cleanup_module` 符号（更准确地说，是加载器从 ELF 的 `.gnu.linkonce.this_module` 段读出 `struct module` 的 `init`/`exit` 字段，这些字段由模块里的 `struct module __this_module` 按 `init_module`/`cleanup_module` 初始化）。
- **内建模式（`MODULE` 未定义）**：退化成一个 initcall 调用，按宏的种类决定优先级。`module_init` 等价于 `device_initcall`（级别 6，`.initcall6.init`）。

因此同一个驱动，编成 `=m` 时在 `insmod` 那一刻执行 init；编成 `=y` 时在启动阶段 `do_initcalls()` 里执行。初始化依赖别人（例如先得有总线、class、misc 子系统）时，模块靠 `MODULE_SOFTDEP`/`depends` 限制先后，内建则靠 initcall 级别——选错级别的典型症状是 init 里 `misc_register()`/`class_create()` 返回空指针或 `-ENODEV`。

| 宏 | initcall 级别 | 典型用途 |
| --- | --- | --- |
| `early_initcall` | 0 | 极早期、依赖很少的架构准备 |
| `pure_initcall` | 0 | 只写静态数据，顺序无关 |
| `core_initcall` | 1 | 核心子系统、总线 |
| `postcore_initcall` | 2 | 核心之后、设备模型之前 |
| `arch_initcall` | 3 | 架构相关平台代码 |
| `subsys_initcall` | 4 | 子系统初始化（如文件系统、class） |
| `fs_initcall` | 5 | 文件系统与相关基础件 |
| `device_initcall` / `module_init` | 6 | 设备驱动、绝大多数模块 |
| `late_initcall` | 7 | 需要其他设备都就绪的收尾工作 |

这些级别也解释了 [启动流程](/docs/CS/OS/Linux/boot/README.md?id=initcall-why-initialization-order-is-a-hard-constraint) 里 initcall 顺序是硬约束的原因：级别决定的是“同一镜像内所有内建驱动”的顺序；模块化虽然避开了镜像内的严格顺序，却把顺序交给了 `modprobe` 依赖和运行期设备探测，两者各有代价。

## Kbuild: Building an Out-of-Tree Module

模块必须**面向目标内核的 build 目录**编译，不能拿当前内核的头文件自己 `gcc`。标准的树外模块 `Makefile` 如下：

```makefile
obj-m := mytest.o

KDIR ?= /lib/modules/$(shell uname -r)/build
PWD  := $(shell pwd)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean

install:
	$(MAKE) -C $(KDIR) M=$(PWD) modules_install
```

- `KDIR` 指向内核 build 目录（`/lib/modules/$(uname -r)/build` 通常软链到 `/usr/src/linux-headers-$(uname -r)` 或编译输出目录），里面要有 `Module.symvers`、`vmlinux`/`System.map`、配置与生成的头文件。
- `M=$(PWD)` 告诉内核的 kbuild 框架“只编译这个外部目录”，`obj-m := mytest.o` 声明产物是模块；多个源文件用 `mytest-objs := main.o helper.o`。
- 目标内核的 `CONFIG_MODULES`、`CONFIG_MODVERSIONS` 必须与 `KDIR` 的 `.config` 一致；否则编译出的模块加载时肉眼可见地报 vermagic 或 CRC 错误。
- 内核树内编译只需在对应 `Kconfig` 定义配置项、`Makefile` 加 `obj-$(CONFIG_FOO) += foo.o`，由顶层 `make M=` 之外的标准流程处理。

交叉编译时不能覆盖内核自己的 `ARCH`/`CROSS_COMPILE` 约定，常见写法：

```makefile
ARCH ?= arm64
CROSS_COMPILE ?= aarch64-linux-gnu-
KDIR ?= /path/to/linux-7.2.7/build

all:
	$(MAKE) ARCH=$(ARCH) CROSS_COMPILE=$(CROSS_COMPILE) -C $(KDIR) M=$(PWD) modules
```

注意 `ARCH`/`CROSS_COMPILE` 要在 `$(MAKE) -C $(KDIR)` 的环境里生效（或在内核树先 `export`），只在外部 Makefile 里设变量对子 make 无效；内核树内建的 `.ko` 与树外编的 `.ko` 使用同一套 Kbuild，产出的段布局、`.modinfo` 和 `modpost` 阶段生成的 `Module.symvers` 校验保持一致。

### 编译产物与加载

`make` 之后目录里会出现：

| 文件 | 作用 |
| --- | --- |
| `mytest.ko` | 最终可加载模块（ELF relocatable） |
| `mytest.mod.o` | 包含 `.gnu.linkonce.this_module` 与 `.modinfo` 的中间对象 |
| `mytest.mod.c` | 由 `modpost` 生成的模块元信息 C 文件：`__this_module`、`vermagic`、`depends`、`srcversion`、`__versions` |
| `Module.symvers` | 本模块导出符号的 CRC 表，供后续模块依赖编译 |
| `modules.order` | 编译顺序记录 |

手工加载：`sudo insmod mytest.ko`（可带参数 `sudo insmod mytest.ko verbose=1`）；`lsmod`、`modinfo mytest.ko`、`dmesg | tail`、`sudo rmmod mytest`。正式部署用 `modules_install` 把 `.ko`、`modules.dep`、`modules.alias` 装到 `/lib/modules/$(uname -r)/` 再由 [udev](/docs/CS/OS/Linux/dev/udev.md)/`modprobe` 自动加载。

## Module Parameters: Runtime Knobs

模块参数通过 `module_param()` 系列宏声明，编译后自动出现在 `/sys/module/<name>/parameters/` 与 `modinfo -p` 中；加载时通过 `insmod/modprobe` 传值，加载后可通过 sysfs 读写（权限允许时）。

```c
static bool verbose;
module_param(verbose, bool, 0644);
MODULE_PARM_DESC(verbose, "Print extra debug information");

static int max_retries = 3;
module_param(max_retries, int, 0444);
MODULE_PARM_DESC(max_retries, "Maximum retry count");

static char *dev_name = "demo0";
module_param(dev_name, charp, 0444);
MODULE_PARM_DESC(dev_name, "Device name");

static int irq_list[4] = { 0, 0, 0, 0 };
static int num_irqs;
module_param_array(irq_list, int, &num_irqs, 0444);
MODULE_PARM_DESC(irq_list, "IRQ numbers");
```

`include/linux/moduleparam.h` 里 `module_param` 最终展开为 `module_param_named(name, name, type, perm)`，核心数据结构是：

```c
struct kernel_param {
	const char *name;
	struct module *mod;
	const struct kernel_param_ops *ops;
	u16 perm;
	s8 level;
	u8 flags;
	union {
		void   *arg;
		const struct kparam_string  *str;
		const struct kparam_array   *arr;
	};
};
```

要点：

- **`type`** 有标准集合：`bool`、`charp`（字符串指针）、`int`、`uint`、`long`、`ulong`、`short`、`ushort`、`byte`、`char`（单字符）、`array`（用 `module_param_array`）；扩展的有 `invbool`、`bint`（16 进制 int）等。类型决定 `ops` 指向哪张 `param_ops_*` 表，也决定 sysfs 中的解析/打印方式。
- **`perm`**：sysfs 权限位。`0` 表示完全不建 sysfs 节点（参数只能在加载时传）；`0444` 只读；`0644` root 可写。写操作经过 `param_lock` 与 `ops->set()` 校验；带 `S_IRUGO|S_IWUSR` 的参数才允许运行期修改。`perms` 还受 `CONFIG_MODULE_PARAM_READONLY` 类安全策略影响（安全锁下可能变只读）。
- **不要在参数上做权限省略的安全假设**：即使 `0444`，值也只在加载期设定，运行期不可改；`0644` 则是给运维留的调参入口，要自己校验范围。
- **数组参数**：`module_param_array(name, type, nump, perm)` 中 `nump` 指向一个 int，内核填实际传入个数；模块里必须预留足够大数组，超出会 `-EINVAL`。
- **`MODULE_PARM_DESC`**：只写描述字符串进 `.modinfo` 的 `parm:` 项，`modinfo -p` 和文档工具会读它。没有它功能不受影响，但可维护性差。
- **自定义 setter/getter**：`module_param_cb(name, &ops, arg, perm)` 可绑定自己的 `kernel_param_ops`，适合“赋值时必须做校验/触发重配置”的参数（如更改日志级别、限流阈值时立刻生效）；`module_param_string` / `module_param_unsafe` 是配套变体，后者使用非标准解析器并会污染内核 taint。

参数解析发生在 LKM 加载流水线的 `parse_args()` 阶段：位于 `complete_formation()` 之后、`do_init_module()` 之前。所以 init 函数里可以直接读参数，而且可以在 init 里对参数做最终校验、不合法就返回 `-EINVAL` 让加载失败。注意参数类型与默认值必须在声明时匹配，`module_param` 用 `int` 却赋 `char *` 会在编译期告警、运行期把指针当整数写坏 sysfs 输出。

## Device Table and Auto-loading

字符设备模块注册完 `cdev`/`miscdevice` 只是内核内部有了入口，用户态怎么知道“插了这个硬件该加载哪个模块”？靠 alias 与 [udev](/docs/CS/OS/Linux/dev/udev.md)：

```c
static const struct of_device_id demo_of_match[] = {
	{ .compatible = "vendor,demo" },
	{ }
};
MODULE_DEVICE_TABLE(of, demo_of_match);

static const struct pci_device_id demo_pci_ids[] = {
	{ PCI_DEVICE(0x1234, 0x5678) },
	{ }
};
MODULE_DEVICE_TABLE(pci, demo_pci_ids);
```

`MODULE_DEVICE_TABLE(type, name)` 本身在源码里只是一个指向表的哨兵符号；**真正生成 alias 的是 Kbuild 的 `file2alias` 工具**（`scripts/mod/file2alias.c`）：`modpost` 扫描模块 ELF 中的该符号与对应的 id 表，把每个表项翻译成 `of:N...`、`pci:v00001234d00005678...` 之类字符串写入 `.modinfo` 的 `alias=` 行，再由 `depmod` 汇总到 `/lib/modules/$(uname -r)/modules.alias`。

完整链路：硬件/设备树枚举 → 内核 `kobject_uevent()` 发 `MODALIAS=...` → udev 读 `MODALIAS` → `modprobe of:N...` → modprobe 在 `modules.alias` 中反查 `.ko` 并加载。如果驱动编成 `=y` 则不需要这条链路，设备探测时直接调用驱动注册的 `probe`。

测试自动加载可手动模拟：

```bash
modprobe of:N\*T\*Cvendor\,demo
udevadm trigger --action=add /sys/bus/.../devices/...
cat /lib/modules/$(uname -r)/modules.alias | grep vendor
```

`MODULE_FIRMWARE("demo.bin")` 是另一种元信息：告诉 initramfs 构建工具把固件文件打进早期镜像；它不影响加载校验，但缺固件时驱动 `request_firmware()` 会失败。`MODULE_SOFTDEP("pre: foo")` 则给 `modprobe` 一个软依赖提示（不阻塞加载，只影响顺序）。

## Common Pitfalls

写模块踩坑多数集中在“生命周期”和“上下文”两类：

| 症状 | 根因 | 正确做法 |
| --- | --- | --- |
| 加载后访问已释放函数 | 回调/定时器里用了 `__init` 函数 | 只把纯 init 期资源标 `__init`；回调函数放在普通 `.text` |
| `Unknown symbol foo` | 引用了未 `EXPORT_SYMBOL` 的内核函数，或 GPL-only 符号用了非 GPL 许可 | 用导出接口，或把依赖模块一起装载并按依赖顺序 `depends` |
| `disagrees about version of symbol` | 用别的内核 build 的 `Module.symvers`/头文件 | 指向目标内核 `KDIR` 重新编译；不要手改 `.mod.c` |
| `version magic ... should be ...` | `CONFIG_MODVERSIONS`/SMP/抢占等配置不一致 | 核对 `CONFIG_*`，目标内核配置下重编 |
| `rmmod: Resource temporarily unavailable` | 引用计数 >0（被打开、被其他模块依赖、或持有初始引用） | 查 `/sys/module/<name>/refcnt`、`holders/`、`lsof`；不要用 `rmmod -f` 掩盖 |
| 模块 init 卡住/加载后系统挂起 | 在 atomic/中断上下文睡眠、`mutex_lock` 死锁、`msleep` 过长、异步 probe 与模块 init 互相等待 | 用 `initcall_debug`、`sysrq-t` 栈、`async_probe` 排查 |
| `-EBUSY`/`-EEXIST` | 同名模块已加载（重复加载失败）；或另一加载正在进行 | `lsmod`/`/proc/modules` 确认；并发 `modprobe` 由幂等加载去重 |
| 卸载后 oops、UAF | `module_exit` 没停掉定时器/工作队列/中断/释放设备，或引用计数的 `owner` 没设对 | 按 init 逆序撤销；字符设备 `file_operations.owner = THIS_MODULE`；`free_irq`、`cancel_work_sync`、`del_timer_sync` |

关于 `file_operations.owner`：打开设备时 `chrdev_open()` 若 `fops->owner` 非空会 `try_module_get()`，关闭时 `module_put()`，这是“设备正在使用就不允许卸载”的内核标准实现。自己实现子系统/文件系统的 `struct file_operations` 时同理要给 `.owner`。

上下文规则也要牢记：模块 init 运行在进程上下文（`modprobe`/`insmod` 的进程），**可以睡眠**，所以能调需要睡眠的分配/注册函数；但中断处理、软中断、RCU 读侧、spinlock 临界区不能睡眠。用 `GFP_KERNEL` 分配内存只在可睡眠上下文合法，中断里必须用 `GFP_ATOMIC`。

## Debugging a Module

常用观测入口：

```bash
modinfo mytest.ko                   # 查看 license/vermagic/depends/parm/alias
cat /proc/modules                   # 模块列表、大小、引用计数、状态、地址
ls -l /sys/module/mytest/           # parameters/、holders/、sections/、refcnt
cat /sys/module/mytest/parameters/verbose
dmesg | tail -50                    # 加载失败或模块日志
grep mytest /proc/kallsyms          # 模块符号是否导出/可见
```

加载失败时先区分是**用户态错误还是内核拒绝**：`insmod` 的返回码 `-1` 看 `errno`，`dmesg` 里会有内核侧 `pr_err` 的具体原因。若 `insmod` 成功但设备没出现，`dmesg` 看 probe 或 `register_*` 的返回；若系统不响应，串口/netconsole 或 `sysrq-t` 看栈。

动态调试不依赖重新编译的方式：`dynamic_debug`（`echo 'module mytest +p' > /sys/kernel/debug/dynamic_debug/control` 打开 `pr_debug`）、ftrace 函数/事件追踪（`/sys/kernel/tracing`）、kprobe_events 在函数入口打点、`perf probe`。这些工具和 [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md) 一起构成内核可观测性的两条腿：前者改日志/追踪，后者在不改源码的前提下看运行期行为。

## Summary

| 开发要素 | 关键写法 | 运行期对应 |
| --- | --- | --- |
| 入口/出口 | `module_init(fn)`、`module_exit(fn)` | 模块模式生成 `init_module`/`cleanup_module` 别名；内建退化为 `device_initcall` |
| 许可证/元信息 | `MODULE_LICENSE`、`AUTHOR`、`DESCRIPTION`、`ALIAS` | `.modinfo` 段、taint 判定、`modprobe` 匹配 |
| 编译 | `obj-m` + `make -C $(KDIR) M=$(PWD) modules` | 指向目标内核 build 目录与配置 |
| 参数 | `module_param(name, type, perm)` | 加载参数 `parse_args()`；sysfs `parameters/` |
| 自动加载 | `MODULE_DEVICE_TABLE`、`MODULE_ALIAS` | `modules.alias` + uevent + `modprobe` |
| 安全卸载 | `fops.owner = THIS_MODULE`、正确撤销资源 | `try_module_get()`/`module_put()` 引用计数 |

## Links

- [LKM](/docs/CS/OS/Linux/module/LKM.md)
- [module 目录枢纽](/docs/CS/OS/Linux/module/README.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)
- [sysfs](/docs/CS/OS/Linux/fs/sysfs.md)
- [udev](/docs/CS/OS/Linux/dev/udev.md)
- [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)

## References

1. [Kernel source: include/linux/module.h (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/module.h?h=v7.2.7)
2. [Kernel source: include/linux/moduleparam.h (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/moduleparam.h?h=v7.2.7)
3. [Kernel documentation: The Linux Kernel Module Programming Guide](https://docs.kernel.org/)
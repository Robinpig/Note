## Introduction

版本基线 **v7.2.7**。

内核模块（Loadable Kernel Module，LKM）让内核在运行时动态扩展功能。它的存在理由很实际：内核集成编译时不可能把每个驱动、每种文件系统都塞进去——那样镜像会大到影响启动，而绝大多数硬件你根本不会插。模块机制把“编译期决定一切”变成“用到再加载”。

这个目录收两篇，分工是**机制**与**实践**：

- [LKM](/docs/CS/OS/Linux/module/LKM.md)：模块在原理上是什么，内核怎么把它接进来——入口系统调用、`load_module()` 事务流水线、七类内存布局与 Strict RWX、符号解析与重定位、引用计数与卸载、自动加载、版本/签名/taint、procfs/sysfs 观测，配两张手绘图（加载卸载流水线、内存布局与权限）。
- [module](/docs/CS/OS/Linux/module/module.md)：怎么写出一个模块——最小骨架、`module_init` 宏的两种展开与 initcall 级别、Kbuild 树外/交叉编译、`module_param` 参数、`MODULE_DEVICE_TABLE` 自动加载、常见踩坑与调试命令，配一张开发骨架手绘图。

理解模块有个关键前提：**`.ko` 不是可执行文件，而是一个 ELF 目标文件**。它不能自己运行，也没有 `main()`——内核把它当共享库一样加载、重定位、解析未定义符号，然后调用其中被 `module_init()` 标记的那个函数。这个视角一旦建立，模块的诸多限制（为什么要版本校验、为什么符号必须 `EXPORT_SYMBOL`、为什么 `__init` 会消失）就都顺理成章了。

## How a Module Is Plugged into the Kernel

普通 ELF 可执行文件靠**动态链接器**在运行时解析对 `libc` 的引用；内核模块没有这个中间人，解析工作由**内核自己**完成。内核维护一张导出符号表——只有用 `EXPORT_SYMBOL()` / `EXPORT_SYMBOL_GPL()` 显式标记的符号才对外可见，其余的内部函数和数据模块根本无法引用。这既是封装手段，也是稳定 ABI 的边界所在。

模块里能调用 `printk`、`kmalloc`、`register_chrdev` 等等，靠的就是它们在导出表里。[LKM](/docs/CS/OS/Linux/module/LKM.md) 顺着 ELF 对象的结构把这条加载链路讲清了：`finit_module()` 验签、检查 vermagic/重名，按段权限把代码/只读/可写/init 分进七类内存，解析导出符号并重定位，收紧 RO/NX/ROX 后才置 `COMING` 执行 init——任何一步失败都走回滚阶梯释放到临时副本为止。

## Lifecycle and Initialization Order

模块的一生很短：`insmod` 触发 `init_module` 系统调用（或 `finit_module` 从文件描述符加载），内核完成重定位后调用模块的 `init` 函数；卸载时调 `exit` 函数并释放。这一对函数由 `module_init()` / `module_exit()` 注册，[module](/docs/CS/OS/Linux/module/module.md) 给出了最小可编译的例子并拆解了宏的两种展开。

有一处容易忽略的约定：**同一套 `module_init` 宏，编成模块时在加载那一刻执行，编进内核时则退化为启动过程中的一次 initcall 调用**——具体落在 `device_initcall` 这一级（级别 6，见 `include/linux/module.h` 的 `#ifndef MODULE` 分支）。这意味着初始化顺序不只是“谁先 insmod”的问题，在集成编译场景下它由 [initcall 分级](/docs/CS/OS/Linux/boot/README.md?id=initcall-why-initialization-order-is-a-hard-constraint) 决定；模块之间若存在依赖，内建时要选对 level，模块化时则靠 `MODULE_SOFTDEP`/`depends` 与 `modprobe` 顺序。

## Auto-loading and Visibility

手写 `insmod` 只是开发期的用法。生产环境靠自动加载：设备出现时内核发出 uevent，用户态 [udev](/docs/CS/OS/Linux/dev/udev.md) 根据 `MODALIAS` 匹配 `MODULE_DEVICE_TABLE` 生成、由 `depmod` 汇总进 `modules.alias` 的别名，再调用 `modprobe` 把对应模块拉起来；内核内部需要未编入的功能时也会通过 [request_module](/docs/CS/OS/Linux/module/LKM.md) 触发 `modprobe`。

模块在 [sysfs](/docs/CS/OS/Linux/fs/sysfs.md) 下有 `/sys/module/<name>/` 节点：`parameters/` 暴露 `module_param` 声明的参数，`holders/` 显示依赖自己的模块，`sections/` 列出各段最终地址，`refcnt` 是引用计数。这给了运行时调参和观察一条不需要重新编译的路径。

版本与签名是加载前的最后一道关。模块携带编译时记录的 `vermagic`（内核版本、编译选项等摘要）和可选的符号 CRC（`CONFIG_MODVERSIONS`），签名则验证“模块是否来自可信构建并被完整传输”。版本不匹配会直接拒绝加载，避免结构体布局差异导致的内存破坏；签名未通过是否放行由 `MODULE_SIG_FORCE` 与 lockdown 策略决定。

## When Not to Use Modules

模块并非所有场景的最优解。[LKM](/docs/CS/OS/Linux/module/LKM.md) 里有一节专门对比三种扩展方式：

- **built-in**——启动就要用的东西（根文件系统驱动、早期控制台、核心调度器）必须编进内核，否则根本无法挂载根分区；代价是改一行要重编、镜像变大。
- **LKM**——功能完整、需要访问内核数据结构、写起来是标准内核代码，代价是每次内核升级都要重新编译，且能加载模块等同于拥有完整内核权限，需 root/签名管控。
- **eBPF**——加载期经 verifier 静态证明、运行期受 helper/hook 约束，不需要重新编译模块、CO-RE 可跨版本，但只能做“观测与受限干预”，改不了任意内核行为。见 [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)。

选择的分界线大致是：**要新增驱动、文件系统或深度改内核行为就用 LKM；只想观察、过滤或做轻量策略就用 eBPF；启动必需件必须内建**。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [LKM](/docs/CS/OS/Linux/module/LKM.md)
- [module (development)](/docs/CS/OS/Linux/module/module.md)
- [sysfs](/docs/CS/OS/Linux/fs/sysfs.md)
- [udev](/docs/CS/OS/Linux/dev/udev.md)
- [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)
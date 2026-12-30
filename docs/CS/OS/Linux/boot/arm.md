## Introduction

版本基线 **v7.2.7**。

本页讲 **ARM64（AArch64）Linux 从引导器跳入到第一个用户进程** 的完整启动链：汇编入口 `arch/arm64/kernel/head.S` 如何在无 C 环境、无完整页表的情况下打开 MMU 并跳进 `start_kernel()`；`setup_arch()` 如何接收引导器传来的设备树并展开成内核的 `device_node` 树；`kernel_init()` 如何拉起其他 CPU、执行各级 initcall、解压 initramfs，最后 `exec` 出 PID 1。x86 的启动入口与早期页表是另一套实现，但进入 `start_kernel()` 之后的主线是共用的；板级引导器（U-Boot/ATF）见 [U-Boot](/docs/CS/OS/Linux/boot/U-Boot.md)，通用启动主线见 [Start](/docs/CS/OS/Linux/boot/Start.md)。

<div style="text-align: center;">

![ARM64 Linux 启动：从 head.S 到第一个用户进程](../img/linux-boot-arm64.svg)

</div>

<p style="text-align: center;">图 1. ARM64 Linux 启动：左卡是 head.S 汇编阶段（x21 保存 DTB、__primary_switch 开 MMU、跳 start_kernel）；中卡是 setup_arch 解析 DTB 并建立 device_node 树；右卡是 kernel_init 的 smp_init、do_initcalls 与 run_init_process；下方是易错点。</p>

## Entry Contract: x0 Carries the DTB

ARM64 的启动协议（`Documentation/arch/arm64/booting.rst`）规定，引导器跳到内核 `Image` 入口时：

- CPU 处于 EL1（若从 EL2 进入，需按协议配置或由 EL3 固件降权）；
- MMU 关闭、中断关闭、D-cache 处于协议允许状态（镜像与 DTB 已清理到 PoC）；
- **`x0` = 设备树（DTB）在物理内存中的地址**，DTB 需 8 字节对齐、魔数 `0xd00dfeed` 合法，且所在区域不被内核镜像/initrd 覆盖；
- 内核 `Image` 按 2 MiB 对齐加载，镜像头含 `text_offset`、`image_size`、`flags`、`magic`（`ARM\x64`）等字段，用于引导器做重定位与校验。

`arch/arm64/kernel/head.S` 的 `__HEAD` 入口首先做的事情之一，就是把 `x0` 挪到 `x21` 保存起来：

```asm
SYM_CODE_START_LOCAL(primary_entry)
	...
	mov	x21, x0				// preserve dtb address
	...
```

为什么不能直接写全局变量 `__fdt_pointer`？因为此时**内核可能还在物理地址上运行、链接地址是虚拟地址，页表与重定位尚未建立**，访问一个链接期全局变量的绝对地址会算错。把 DTB 地址先放在调用约定保留的寄存器 `x21` 里，等 `__primary_switched` 建立了最终映射、能按虚拟地址访问内核数据后，再写入 `__fdt_pointer`：

```asm
SYM_CODE_START_LOCAL(__primary_switched)
	...
	adrp	x4, init_thread_union
	add	sp, x4, #THREAD_SIZE
	msr	sp_el0, x4			// save thread_info
	...
	adr_l	x8, kimage_vaddr		// Save the offset between
	sub	x8, x8, x0, lsr #PAGE_SHIFT	// the kernel virtual and
	str_l	x8, kimage_voffset, x5		// physical mappings
	...
	adr_l	x8, __fdt_pointer		// Set the FDT pointer
	str	x21, [x8]
	...
	b	start_kernel
```

这段代码带出几个重要概念：

- **`init_task` 与启动栈**：内核第一个任务 `init_task` 是静态定义的（`init/init_task.c`），`__primary_switched` 把栈指针 `sp` 指向它的栈 `init_thread_union + THREAD_SIZE`，从此汇编阶段有了可用的栈与 C 调用条件。
- **`kimage_voffset`**：内核链接在虚拟地址（`PAGE_OFFSET` 起始的内核线性映射区），而运行时可能被 KASLR 放到物理内存的另一个位置，两者差一个固定偏移。`kimage_voffset` 保存“内核虚拟地址 − 物理地址”的偏移，后续 `virt_to_phys`/`__pa`/`__va` 依此换算。注意它不是简单的 `PAGE_OFFSET`，而是包含镜像实际物理基址与 KASLR 偏移。
- **异常向量**：`__primary_switched` 还会把异常向量表 `__exception_vectors` 安装到 `VBAR_EL1`，从此任何异常/中断都有内核入口可走。
- **恒等映射到真映射的过渡**：`__primary_switch` 调用 `__enable_mmu`，先启用包含恒等映射（identity map）与内核映射的早期页表，执行流搬移到链接虚拟地址后通过 `__primary_switched` 处的地址重定位，后续再把恒等映射清掉。整个过程是 ARM64 启动最容易踩坑的地方：页表权限、ASID、TCR、MAIR（内存属性）任何一个配置错误都会表现为“开 MMU 那一瞬间挂死”。

`head.S` 里还有两条路径：

- **`secondary_entry`**：其他 CPU 被 PSCI 唤醒后从这里进入，走 `__secondary_switch` → 启用 MMU → `secondary_start_kernel()`（C 函数），初始化该 CPU 的 per-cpu 数据、加入调度器，最终跑该 CPU 的 idle 线程。
- **热插拔 CPU 入口**：与 `secondary_entry` 共用或类似的次核启动路径，用于运行期 CPU hotplug。

## start_kernel and setup_arch: Turning DTB into Device Tree

进入 C 世界后，第一个函数是 `start_kernel()`（`init/main.c`）。它按固定顺序初始化全局状态，其中与架构最相关的是 `setup_arch(&command_line)`，而 ARM64 的 `setup_arch()` 实现在 `arch/arm64/kernel/setup.c`，核心动作包括：

1. **解析设备树**：`setup_machine_fdt(__fdt_pointer)`（`arch/arm64/kernel/setup.c`）把引导器传来的 DTB 交给 `early_fdt_scan_memory()` 等早期扫描函数，完成内存大小、reserved-memory、`/chosen` 等的初步摸底，并把 DTB 地址保存到 `initial_boot_params`。随后 `unflatten_device_tree()` 把扁平二进制 DTB 解析成由 `struct device_node` 组成的树。
2. **早期内存与内存映射**：ARM64 用 `early_fdt_scan_memory()` 得到物理内存范围后，建立线性映射（linear map）、修复 memblock 预留、设置 `memstart_addr`/`kimage_voffset` 等。`setup_arch()` 还会处理 CPU 特性（`cpus_read_lock`、`smp_prepare_boot_cpu`）、crashkernel、KASLR、cache 拓扑等。
3. **命令行拆分**：`setup_command_line()` 把 bootloader 给的 `boot_command_line` 拆成 `early_command_line`、`saved_command_line` 等；`parse_early_param()` 解析 `earlycon=`、`earlyprintk=`、`mem=` 等必须尽早生效的参数。

设备树相关名词的对应关系：

| 形态 | 文件/结构 | 产生方式 | 使用者 |
| --- | --- | --- | --- |
| dts | `*.dts` / `*.dtsi` 源码 | 人写 | 编译为 dtb |
| dtb（FDT） | `*.dtb` 二进制 | `dtc -I dts -O dtb` 或内核 `make dtbs` | 引导器加载、通过 x0 传递 |
| `device_node` 树 | `struct device_node` 内存树 | 内核 `unflatten_device_tree()` 展开 | `of_*` 接口、driver probe |
| `platform_device` 等 | 设备实例 | `of_platform_populate()` 扫描 | `platform_bus_type` 匹配驱动 |

两个容易混淆的前缀：**`of_` 不是 file operations，而是 Open Firmware**（设备树的规范来源）；`dts`/`dtb`/`fdt` 是同一份硬件描述在不同阶段的形态。`/proc/device-tree` 就是内核里那棵 `device_node` 树在 procfs/sysfs 侧的映射，运行期可以直接 `ls /proc/device-tree/soc/`、`cat /proc/device-tree/chosen/bootargs` 查看。

## From rest_init to PID 1: SMP, Initcalls, Rootfs

`start_kernel()` 的最后调用 `rest_init()`，由它创建两个关键线程并进入 idle：

- `kernel_thread(kernel_init, NULL, CLONE_FS)` 创建 `kernel_init`（未来的 PID 1）；
- `kernel_thread(kthreadd, NULL, CLONE_FS | CLONE_FILES)` 创建 `kthreadd`（PID 2），负责为内核其他模块创建内核线程；
- 当前上下文退化为 CPU 0 的 idle 线程（`init_task` 此时已被 `rest_init` 用过）。

因此系统刚启动时会有 **CPU 数个 idle 线程 + init + kthreadd** 这几个 task。`kernel_init()` 随后跑 `kernel_init_freeable()`，里面依次做：

1. **`smp_init()`**：通过 PSCI（或其他 `enable-method`）唤醒其他 CPU，让它们从 `secondary_entry` 进来；每个 CPU 创建自己的 idle 线程并进入调度。此时系统才真正多核运行。
2. **`do_basic_setup()` → `do_initcalls()`**：按 `initcall` 级别依次调用所有 `xxx_initcall`，这是内核启动最耗时的阶段，也决定了驱动/子系统初始化顺序：

| 级别 | 符号段 | 典型使用者 |
| --- | --- | --- |
| 0 | `.initcall0.init` | `pure_initcall`、`early_initcall`（极早期） |
| 1 | `.initcall1.init` | `core_initcall`（核心子系统） |
| 2 | `.initcall2.init` | `postcore_initcall` |
| 3 | `.initcall3.init` | `arch_initcall`（平台设备创建，含 `of_platform_default_populate_init`） |
| 4 | `.initcall4.init` | `subsys_initcall`（I2C/SPI 控制器等子系统） |
| 5 | `.initcall5.init` | `fs_initcall`（文件系统相关） |
| 5s | `.initcall5s.init` | `rootfs_initcall`（initramfs 相关） |
| 6 | `.initcall6.init` | `device_initcall`（**`module_init` 内建时等价于此**） |
| 7 | `.initcall7.init` | `late_initcall` |

需要强调：**`initcall3s`/`arch_initcall_sync`** 这类带 `s` 的级别排在对应常规级别之后（同步点），例如 `of_platform_default_populate_init` 属于 `arch_initcall_sync`，它扫描 device tree 创建 `platform_device`；之后 `subsys_initcall` 里的 I2C/SPI 控制器驱动才能注册并 probe，再在 `device_initcall` 里 probe 挂在总线上的 client 设备（如触摸屏、传感器）。如果设备驱动与它依赖的 provider 驱动在**同一级别**，谁先执行由链接顺序决定，就可能出现 `-EPROBE_DEFER`——驱动返回“稍后再试”，内核把它挂到延迟 probe 列表，等 provider 注册后再重试。这就是为什么内核驱动初始化顺序既不能随便选级别，也不能假设同一级别内一定先 provider 后 consumer。

3. **`prepare_namespace()` / initramfs**：`populate_rootfs()` 由 `rootfs_initcall` 注册，负责解压并挂载早期 initramfs（内置或引导器传入的 `initrd`）。早期用户态 `/init` 可以在这时挂载真正的根文件系统、加载模块、切根（`mount --move`/`pivot_root`）；如果没有 initramfs，则内核继续挂 `root=` 指定的根设备。
4. **`run_init_process()`**：`kernel_init()` 按顺序尝试 `ramdisk_execute_command`（如 `init=/init`）、`execute_command`（`init=` 参数）、`/sbin/init`、`/etc/init`、`/bin/init`、`/bin/sh`。第一个 `execve` 成功的进程就成为 **PID 1**，失败则 panic。

## device_node, provider and consumer

启动到 initcall 阶段后，设备树与驱动模型的配合是理解 ARM 嵌入式 Linux 的主线：

- **DTB 描述硬件拓扑**：`soc`、`i2c@...`、`i2c` 下的 `touchscreen@...`、`reg`/`interrupts`/`clocks`/`gpios`/`compatible` 等属性。
- **`of_platform_default_populate_init`**：扫描根节点及其子节点，凡带 `compatible` 且 bus 匹配默认表的节点，递归创建 `platform_device` 并注册到 `platform_bus_type`。I2C/SPI 控制器本身是 `platform_device`，由对应 `platform_driver`（`i2c-imx`、`spi-pl022` 等）probe。
- **总线控制器创建 client**：I2C 控制器 probe 后调用 `i2c_add_adapter()`，I2C 核心再扫描其设备树子节点，为每个 child 创建 `i2c_client` 并注册到 `i2c_bus_type`；之后对应的 `i2c_driver` 匹配 `compatible` 并 probe。
- **provider/consumer 抽象**：驱动 probe 时拿到的是 `device_node`，它可能通过 `clocks = <&clk_controller 3>`、`interrupts = <...>`、`gpios = <&gpio 5 ...>` 引用别的节点。内核用 `of_parse_phandle()`/`of_find_property()` 解析引用，再通过 `clk_get()`、`platform_get_irq()`、`gpiod_get()` 等拿到 provider 的抽象对象（`struct clk`、`struct irq_desc`、`gpio_desc`）。**consumer 不直接操作 provider 驱动寄存器**，这样同一驱动换一个 SoC 只要换设备树里的引用即可。

调试设备树与 probe 的常用手段：

- 设备树反编译：`dtc -I dtb -O dts board.dtb` 检查实际二进制内容（尤其确认引导器加载的是你改过的那个 DTB）。
- 运行期 `/proc/device-tree/`、`/sys/firmware/devicetree/base/` 查看内核解析结果；
- `dmesg | grep -i -E "of:|probe|defer"` 看设备创建与延迟 probe；
- `/sys/kernel/debug/devices_deferred` 看哪些设备还在等 provider；`cat /sys/bus/platform/devices/*/driver` 核对绑定。

## Secondary CPUs and CPU Hotplug

ARM64 的次核启动与 boot CPU 不同，入口是 `secondary_entry`：

1. 引导 CPU 在 `smp_init()` 中通过 PSCI `CPU_ON` 调用（进入 EL3 或固件的 handler）让目标 CPU 上电并从预定入口开始执行；
2. 目标 CPU 从 `secondary_entry` 进入，`__secondary_switch` 时它已经在和 boot CPU 共享同一份页表（MMU 打开的页表基址由 `TTBR1_EL1`/`TTBR0_EL1` 指向内核页表），因此可以立刻运行在虚拟地址；
3. `secondary_start_kernel()` 初始化 CPU 本地数据（`__per_cpu_offset`、当前 task、preempt_count、IRQ），注册进调度器，最后 `cpu_startup_entry()` 进入 idle loop。

这也是为什么 per-CPU 变量（见 [percpu](/docs/CS/OS/Linux/Lock/percpu.md)）依赖 `__per_cpu_offset` 在次核起来前就绪；以及在 boot CPU 上很早就调用 `setup_per_cpu_areas()` 分配每个 CPU 的副本、`smp_prepare_boot_cpu()` 设置 boot CPU 的 `__per_cpu_offset[0]`。

## Enabling Early Boot Logs

启动早期（尚未有 platform driver、serial 驱动尚未 probe）串口输出容易沉默，ARM64 用 `earlycon` 在 `setup_arch()` 早期就打通最原始的串口：

- 命令行 `earlycon` 无参数时依赖设备树 `/chosen/stdout-path`（内核自动解析该节点作为早期控制台）；
- 或显式指定 `earlycon=pl011,0x9000000,115200`（驱动类型,物理地址,波特率）绕过设备树并直接操作 UART 寄存器；
- 打开 `earlycon` 后，`setup_arch()` 里的 `parse_early_param()` 会调用 `early_initcall` 里的 `setup_earlycon()` 注册，`pr_info` 就能打到串口；日志打印级别还受 `loglevel=` 影响；
- 更晚一点，真正的 serial 驱动 probe 后通过 `console=ttyS0,115200`（或 `ttyAMA0`）接管控制台；`console=` 可写多个，最终 `/proc/cmdline` 里最后一个可用者为主控制台。

## Common Pitfalls on ARM64 Boot

| 阶段 | 典型现象 | 根因与排查 |
| --- | --- | --- |
| 跳转内核入口 | 完全无输出、直接重启 | DTB 地址/魔数错误（x0 未被引导器正确设置）、Image 非 ARM64 或未对齐、MMU/cache 状态不符合协议 |
| `__enable_mmu` | 刚开 MMU 就挂住 | 早期页表配置错误、TCR/MAIR 非法、物理地址与链接地址映射不匹配；检查 KASLR/启动地址 |
| `setup_arch` | 内存大小识别错误/没有内存 | DTB `memory`/`reserved-memory` 节点不对；`early_fdt_scan_memory` 没拿到合法 DTB；DTB 与内核重叠被覆盖 |
| 设备初始化 | 串口无输出但 `earlycon` 有日志 | `console=` 写错 UART 类型/基址；串口驱动没编译进内核；设备树 `status = "disabled"` |
| 驱动 probe | 设备不工作，`dmesg` 有 `-EPROBE_DEFER` | provider（clock/pinctrl/regulator/IRQ）级别晚于 consumer；检查 initcall 级别或改为模块加载 |
| 根文件系统 | `Unable to mount root fs`、kernel panic | `root=` 设备名与实际枚举不符；块设备/文件系统驱动没编进去；缺 `rootwait`；initramfs 缺失 |
| 多核 | `/proc/cpuinfo` 只有 1 个 CPU | PSCI 不可用、ATF 缺失/版本不对、DTB CPU 节点与 `enable-method` 不匹配、`nosmp` 参数 |
| PID 1 | 启动后 panic `Attempted to kill init!` | init 进程路径错误/动态库缺失/权限/架构不对；`init=` 指定了不存在的程序 |

排障的黄金顺序：**先让早日志出来（earlycon + console + loglevel=7），再确认 DTB 与驱动的匹配（/proc/device-tree、dmesg probe/defer），最后查根文件系统与 init**。启动时间优化则打开 `initcall_debug` 打印每个 initcall 耗时，定位长耗时驱动或异步解压；大耗时项通常来自存储/网络驱动 probe、挂载根文件系统、以及未异步化的驱动初始化。

## Summary

| 阶段 | 关键路径 | 要点 |
| --- | --- | --- |
| 汇编入口 | `arch/arm64/kernel/head.S` | `x0`/`x21` 保存 DTB；建早期页表；`__primary_switch` 开 MMU；`__primary_switched` 设栈/向量/`__fdt_pointer`/`kimage_voffset` 后跳 `start_kernel` |
| 架构初始化 | `setup_arch()` → `setup_machine_fdt()` | 解析 DTB、扫描内存、展开 `device_node` 树、处理 early 参数 |
| 主线初始化 | `start_kernel()` → `rest_init()` | 创建 `kernel_init` 与 `kthreadd`，boot CPU 转 idle |
| 多核与驱动 | `kernel_init_freeable()` → `smp_init()` → `do_initcalls()` | 次核经 `secondary_entry` 进入；initcall 按 level 依次执行，module_init=level 6 |
| 用户态起点 | `kernel_init()` → `run_init_process()` | 解压/挂载 initramfs、尝试 init 路径，成功者成为 PID 1 |
| 设备模型 | `of_platform_default_populate_init` → bus probe | DTB 生成 `device_node`→`platform_device`→匹配 driver，provider/consumer 通过 phandle 解引用 |

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [U-Boot](/docs/CS/OS/Linux/boot/U-Boot.md)
- [启动流程概览](/docs/CS/OS/Linux/boot/README.md)
- [Start](/docs/CS/OS/Linux/boot/Start.md)
- [init 进程](/docs/CS/OS/Linux/boot/init.md)
- [percpu](/docs/CS/OS/Linux/Lock/percpu.md)

## References

1. [Kernel source: arch/arm64/kernel/head.S (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/arch/arm64/kernel/head.S?h=v7.2.7)
2. [Kernel source: arch/arm64/kernel/setup.c (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/arch/arm64/kernel/setup.c?h=v7.2.7)
3. [Kernel source: init/main.c (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/init/main.c?h=v7.2.7)
4. [Linux kernel documentation: ARM64 booting protocol](https://docs.kernel.org/arch/arm64/booting.html)
5. [Linux kernel documentation: Kernel initcall mechanism](https://docs.kernel.org/core-api/kernel-api.html)
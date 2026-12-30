## Introduction

内核侧版本基线 **v7.2.7**；U-Boot 为通用引导加载器，具体命令与板级配置以所用 U-Boot 版本与板级源码为准。

U-Boot（Universal Boot Loader，源码托管在 `source.denx.de/u-boot/u-boot`）是嵌入式系统里最常用的引导加载程序：SoC 上电后先执行芯片固化的 BootROM，BootROM 只认识最简单的启动介质格式与很小一段 SRAM，真正的 DRAM 初始化、镜像加载、设备树准备、启动参数拼装，多数板子交给 U-Boot 完成。它的职责可以一句话概括：**把内核镜像、设备树（DTB）、可能的 initrd 放到 DRAM 的正确位置，设置好启动参数，然后跳转到内核入口**。Linux 内部怎么启动见同目录的 [arm](/docs/CS/OS/Linux/boot/arm.md) 与 [Start](/docs/CS/OS/Linux/boot/Start.md)。

U-Boot 不只引导 Linux，还支持 NetBSD、VxWorks、QNX、RTEMS、Android 等；它的价值不只在“能引导”，还在于**开放的驱动模型与海量板级支持**：串口、MMC、NAND/SPI NOR、以太网、USB、LCD、PMIC 等驱动大量复用，用户可以在 U-Boot 命令行里直接 `mmc`、`tftp`、`ping`、`fdt` 做板级调试。

<div style="text-align: center;">

![U-Boot 启动链路：从 BootROM 到交出控制权给内核](../img/linux-boot-uboot.svg)

</div>

<p style="text-align: center;">图 1. U-Boot 启动链路：左卡是上电到 U-Boot proper（BootROM→SPL→proper、环境变量、distro boot）；中卡是内核/设备树镜像格式与 booti/bootm 加载；右卡是 bootargs 与常用环境变量；下方汇总 ARM64 跳转约定与排查顺序。</p>

## From Power-On to U-Boot Proper

典型 ARM SoC 的启动分层是 **BootROM → SPL（可能还有 TPL）→ U-Boot proper → ATF/TEE → 内核**，理解每一层“手里有多少内存”是关键：

1. **BootROM**：芯片固化代码，按启动引脚或熔丝顺序扫描启动介质（eMMC/SD、NAND、SPI NOR、USB、网口等），从固定偏移读取头部（如 i.MX 的 IVT、全志的 eGON、瑞芯微的 boot header），验证完整性后把下一级镜像搬进片内 SRAM 运行。它只认识极小的 SRAM（几十 KB 到几百 KB），不认识 DRAM。
2. **SPL/TPL**：当 U-Boot proper 超过 SRAM 容量时，先运行精简的 SPL（Secondary Program Loader）。SPL 的活很少：初始化最小时钟、串口（为了打印）、**初始化 DRAM 控制器**，然后从启动介质把 U-Boot proper 搬到 DRAM 并跳过去。部分平台还有 TPL（Tertiary Program Loader）专门负责更早的时钟/DRAM 摸底。
3. **U-Boot proper**：在 DRAM 中完成重定位，初始化驱动模型（DM）、串口、MMC/网络等，读环境变量（env），最终执行 `bootcmd`。此时分区、文件系统、网络、USB 都能用，可以交互式调试。
4. **ATF/TEE（secure monitor）**：很多 ARM64 平台在内核之前还有一层运行在 EL3 的 ARM Trusted Firmware。U-Boot 通过 `SMC` 指令陷入 EL3，由 ATF 初始化 PSCI、配置安全世界，再把 CPU 降权到 EL1 跳转内核。U-Boot 可以运行在 EL2（配合 `booti`/`bootm` 走 ATF）或直接 EL1，具体看板级“启动路径”设计与 `SCI`/`PSCI` 配置。

在 QEMU 等虚拟平台没有 SPL 阶段，BootROM 直接加载 U-Boot 或甚至直接 `-kernel` 启动 Linux；真实板子上最常见的问题恰恰是 **SPL 没起来（无串口输出）** 或 **SPL 起来了但 DRAM 初始化参数不对（proper 加载后跑飞）**。

## Work Modes and Boot Flow

U-Boot 的工作模式大致分两类：

- **启动加载模式（正常模式）**：上电后自动倒计时执行 `bootcmd`，从 Flash/存储/网络把操作系统加载到 SDRAM 并启动；产品设备通常只走这条路径，且倒计时为 0 或按键进入下载模式。
- **下载/交互模式**：停在 U-Boot 命令行（`=>`），通过串口/USB/网口从 PC 下载内核、设备树、文件系统镜像到 RAM 或烧写 Flash（`loadb`、`loady`、`tftp`、`fastboot`、`ums` 等），用于开发、量产烧录与救砖。

现代 U-Boot 的默认启动流程大多交给 **distro boot** 脚本，而不是单一写死的 `bootcmd`：

1. 依次扫描 `boot_targets` 列出的介质（例如 `mmc0 mmc1 usb0 pxe`）；
2. 每个介质上按约定找启动配置：`/extlinux/extlinux.conf`、`/boot/extlinux/extlinux.conf`、`boot.scr`（`mkimage -T script` 编译的脚本）、EFI 分区（`EFI/BOOT/BOOTAA64.EFI`）、网络 PXE/TFTP；
3. 从配置里取 `kernel`、`fdt`、`initrd` 路径和 `append` 命令行，加载并执行 `booti`/`bootm`/`bootefi`。

优势是把“板级启动脚本”变成“发行版镜像里的标准配置”：同一个 U-Boot 能启动不同的发行版镜像，而不用为每台板子在 U-Boot 里烧死一堆地址。

## Images, FIT, and Distro Boot

嵌入式启动镜像的几种常见格式：

| 格式 | 内容 | 加载命令 | 特点 |
| --- | --- | --- | --- |
| `Image` / `Image.gz` | ARM64 内核原始映像（带 64 字节头） | `booti` | 简单；`Image.gz` 需内核自带解压支持或 U-Boot 先解压 |
| `zImage` | ARM32 压缩内核 | `bootz` | 传统 ARM32 用法 |
| `uImage` | `zImage`/内核 + 64 字节 legacy 头（魔数 `0x27051956`） | `bootm` | 老式 `mkimage` 格式，能力有限 |
| **FIT image（`.itb`）** | 一个被 U-Boot 树结构打包的容器，可同时含内核、DTB、initrd、FPGA、固件、配置节点、hash 与 RSA 签名 | `bootm` | 支持多配置、校验、签名，现代推荐 |
| `extlinux.conf` | 文本配置，不是镜像 | distro boot | 标准发行版镜像布局 |
| `boot.scr` | `mkimage -T script` 生成的 U-Boot 脚本 | `source` | 板厂自定义逻辑常用 |

`booti <kernel_addr> [initrd_addr] <dtb_addr>` 是 ARM64 最直接的加载方式；`-` 表示没有 initrd。`bootm <fit_addr>`（或 `bootm <fit_addr>#<config>`）会解析 FIT 里的 `/configurations` 节点，挑选对应的 kernel/fdt/ramdisk 组合，按节点里的 `hash`/`signature` 校验，不通过则拒绝启动。

FIT 镜像由 U-Boot 源码里的 `tools/mkimage`（`-f image.its`）生成，一个常见的 `.its` 结构如下（属性名以 U-Boot 文档为准）：

```dts
/ {
    descriptions = "demo kernel";
    images {
        kernel-1 {
            description = "Linux kernel";
            data = /incbin/("Image");
            type = "kernel";
            arch = "arm64";
            os = "linux";
            compression = "none";
            load = <0x48080000>;
            entry = <0x48080000>;
            hash-1 { algo = "sha256"; };
        };
        fdt-1 {
            description = "Demo devicetree";
            data = /incbin/("board.dtb");
            type = "flat_dt";
            arch = "arm64";
            compression = "none";
            hash-1 { algo = "sha256"; };
        };
        ramdisk-1 {
            type = "ramdisk";
            arch = "arm64";
            os = "linux";
            compression = "gzip";
            data = /incbin/("rootfs.cpio.gz");
            hash-1 { algo = "sha256"; };
        };
    };
    configurations {
        default = "conf-1";
        conf-1 {
            description = "Demo config";
            kernel = "kernel-1";
            fdt = "fdt-1";
            ramdisk = "ramdisk-1";
        };
    };
};
```

## Environment Variables and bootargs

U-Boot 环境（environment）是一组键值对，存在 Flash/EEPROM/MMC 的 env 分区（常为冗余两份，带 CRC 校验），也可编译进默认环境（`CONFIG_EXTRA_ENV_SETTINGS` / `.env` 文本）。运行时可用 `printenv`、`setenv`、`saveenv` 查看/修改/保存；`env default -a` 恢复默认。

最关键的变量：

- **`bootcmd`**：倒计时结束自动执行的命令（可以是多条以 `;`/`&&` 连接，或 `run bootcmd_mmc0`）。
- **`bootargs`**：传给内核的命令行，最终会出现在内核 `/proc/cmdline` 与 `/chosen/bootargs`。常用项：
  - `console=ttyS0,115200 earlycon`：控制台与早期调试输出；`earlycon` 可在完整驱动就绪前打印早期日志；
  - `root=/dev/mmcblk0p2 rootwait rw rootfstype=ext4`：根设备及等待/类型；
  - `init=/sbin/init`：覆盖默认 init 程序（救援、调试系统）；
  - `loglevel=7 initcall_debug`：调高日志、打印每个 initcall 耗时；
  - `mem=...`、`cma=...`、`crashkernel=...`、`audit=0`、`systemd.unit=...`；容器/镜像常用参数按需追加。
- **`fdtfile`**：设备树文件名，distro boot 通常按板名拼成 `${fdtfile}`；多板共用镜像时用它选择正确 DTB。
- **`kernel_addr_r` / `ramdisk_addr_r` / `fdt_addr_r`**：加载地址环境。**这些地址必须落在 DRAM 可用区间且互不重叠**，也不能覆盖 U-Boot 重定位后的自身区域和正在执行的 SPL/ATF 保留区。地址错误是“内核 image 加载成功但 `booti` 后无输出/跑飞”的头号原因。
- **`kernel_comp_addr_r` / `kernel_comp_size`**：当使用 `Image.gz` 或压缩 FIT 时，U-Boot 需要一块解压缓冲。

典型手工启动（仅示意，地址按板子修改）：

```bash
=> setenv bootargs "console=ttyS0,115200 earlycon root=/dev/mmcblk0p2 rootwait rw"
=> load mmc 0:1 ${kernel_addr_r} Image
=> load mmc 0:1 ${fdt_addr_r} board.dtb
=> load mmc 0:1 ${ramdisk_addr_r} rootfs.cpio.gz
=> booti ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdt_addr_r}
```

`load mmc <dev>:<part> <addr> <file>` 从分区读文件到内存；`fatload`/`ext4load` 是更明确指定文件系统的形式；网络启动用 `tftp ${kernel_addr_r} Image`、`dhcp`、`pxe get`。串口被重定向到控制台的命令 `console=ttyS0,115200` 必须与 U-Boot 输出的串口一致，否则看起来就是“U-Boot 有输出，内核没输出”。

## ARM64 Handoff: What the Kernel Expects

U-Boot 跳转内核前需要满足 ARM64 Linux 启动协议（`Documentation/arch/arm64/booting.rst`）：

1. **CPU 状态**：MMU 关闭、数据缓存关闭（或符合协议要求）、D-cache 清理到 PoC；所有 CPU 处于 EL1（如果走 EL2，需要配置 `HCR_EL2.RW` 与 `SCTLR_EL1` 等，或由 ATF 处理）；中断关闭；只有一个 boot CPU 进入内核，其余 CPU 由 PSCI 在后续唤醒。
2. **映像位置**：内核 `Image` 被加载到 RAM 中、按 2 MiB 对齐（KASLR 开启时有随机偏移要求）；`Image` 头里的 `text_offset`、`image_size`、`flags`、`magic`（`ARM\x64`）被 U-Boot 读取用于重定位/校验。
3. **参数传递**：**DTB 的物理地址放在 `x0` 寄存器**，不是压栈也不是 ABI 参数。内核 `arch/arm64/kernel/head.S` 在入口把 `x0` 暂存到 `x21`，随后保存到全局 `__fdt_pointer`，`setup_arch()` 再交给 `setup_machine_fdt()`。DTB 必须放在不会被内核镜像/initrd 覆盖的内存里，校验魔数 `0xd00dfeed` 与 8 字节对齐。
4. **initrd**：`booti` 会把 initrd 的起始/结束地址或大小按启动协议放进 DTB 的 `/chosen`（`linux,initrd-start`/`linux,initrd-end`）或由内核从 boot params 读取；没有 initrd 就传 `-`。
5. **PSCI**：SMP 启动其他 CPU、关机/重启通过 PSCI 调用（通常由 ATF 提供），DTB 的 `/psci` 节点与 `enable-method = "psci"` 必须匹配，否则只有 boot CPU 能跑。

U-Boot 里 `booti` 负责检查内核 Image 头、清理 cache、设置好 `x0` 并跳转；如果前面有 ATF，U-Boot 实际是 `SMC` 进 EL3，把内核入口、DTB 地址等放进约定寄存器，再由 ATF 做最后的降权跳转。

## Building and Debugging U-Boot

以 ARM 为例，交叉编译的典型命令（注意 `CROSS_COMPILE` 拼写与工具链前缀）：

```bash
export ARCH=arm
export CROSS_COMPILE=arm-linux-gnueabihf-

make distclean
make colibri-imx6ull_defconfig
make -j$(nproc)
# 产物：u-boot.bin / u-boot.imx / u-boot-dtb.imx（按板级配置）
```

板级配置位于 `configs/<board>_defconfig` 和 `include/configs/<board>.h`；设备树在 `arch/arm/dts/<board>.dts`，与内核 DTB 是两份独立文件（U-Boot 自己也需要设备树描述硬件，尤其在驱动模型下）。要点：

- `make menuconfig` 可调 `CONFIG_BOOTDELAY`、`CONFIG_DEFAULT_DEVICE_TREE`、`CONFIG_CMD_*` 等；生成的 `.config` 可查看最终开关。
- SPL 构建通常由 `CONFIG_SPL=y` 自动生成 `spl/u-boot-spl.bin`，烧写位置与镜像格式由板级 flash layout 决定（如 `imx` 的 `u-boot-with-spl.imx`）。
- 常用调试手段：串口输出（`CONFIG_DEBUG_UART` 早期串口）、`DEBUG` 编译选项、`bootstage` 时间戳、`md`/`mm` 读写内存、`fdt print` 查看设备树、`mmc list`/`mmc dev` 检查介质、`tftp`/`dhcp` 检查网络。救砖通常靠 USB download 模式（`fastboot`/`ums`/SoC ROM 下载工具）或 JTAG。

## Common Failure Modes

| 现象 | 可能原因 | 排查 |
| --- | --- | --- |
| 上电完全无串口输出 | BootROM 没找到启动介质；SPL 未加载；串口引脚/波特率不对；DRAM 初始化失败 | 检查启动拨码/介质格式、BootROM 日志（部分 SoC 可从 USB 看）、SPL 串口配置 |
| SPL 有输出，proper 没起来 | SPL 加载地址/大小超过 SRAM；DRAM 参数错误；proper 校验失败 | SPL 里打印 DRAM 容量、检查 `CONFIG_SPL_TEXT_BASE` 与加载偏移 |
| U-Boot 起来但 `bootcmd` 找不到文件 | 分区号/文件路径错；文件系统类型未编译（`CONFIG_CMD_EXT4`/`FAT`）；`boot_targets` 不对 | `ls mmc 0:1 /`、`printenv bootcmd`、`run bootcmd` 手动看报错 |
| `booti` 报 `Bad Linux ARM64 Image magic` | 加载的不是 ARM64 Image（拿成 zImage/uImage）；文件截断/地址重叠 | `file Image`、`md ${kernel_addr_r}` 看头，核对地址 |
| 内核完全无输出 | DTB 错/没传；UART 不是 `ttyS0` 或没设 `console`；`earlycon` 缺地址；Image 与 DTB 重叠 | 加 `earlycon=pl011,0x...`、换 `console=ttyAMA0`、确认 DTB 地址与内容 |
| 内核启动到一半 panic `VFS: Unable to mount root fs` | `root=` 设备名不对、驱动未编入、initramfs 缺模块、`rootwait` 缺失 | 看内核日志里的块设备枚举，进 initramfs shell 检查 `/dev` |
| 多核只起来 1 个 CPU | PSCI/ATF 未配置、DTB 缺 `cpu` 节点或 `enable-method`、`nosmp` | `cat /proc/cpuinfo`、dmesg 中 PSCI 初始化日志 |
| 改完 env 重启又变回去 | 没 `saveenv`；env 分区只读/偏移错/冗余损坏 | `saveenv` 是否报错、`CONFIG_ENV_OFFSET` 与分区表核对 |

更系统的内核侧启动流程、设备树如何变成 `device_node` 以及 driver 如何 probe，见 [ARM64 Linux 启动](/docs/CS/OS/Linux/boot/arm.md) 与 [Start](/docs/CS/OS/Linux/boot/Start.md)；驱动模型入口见 [dev](/docs/CS/OS/Linux/dev/README.md)。

## Summary

| 阶段/概念 | 关键点 |
| --- | --- |
| BootROM → SPL → proper | 逐级解决“内存太小→初始化 DRAM→加载完整引导器”的问题 |
| 工作模式 | 启动加载（自动 `bootcmd`）与下载/交互（命令行、烧写、救砖） |
| 镜像格式 | `Image` + DTB 最直接；FIT（`.itb`）支持多配置、hash、签名，推荐用于生产 |
| 环境变量 | `bootcmd`/`bootargs`/`fdtfile`/`*_addr_r`；`saveenv` 持久化，地址不能重叠 |
| ARM64 交接 | x0 传 DTB、MMU/缓存/中断状态满足协议、PSCI 唤醒其他核，可能经 ATF/EL3 降权 |
| 调试 | 串口与 earlycon、`fdt print`、`md`、`bootstage`、initcall_debug |

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [ARM64 Linux 启动](/docs/CS/OS/Linux/boot/arm.md)
- [启动流程概览](/docs/CS/OS/Linux/boot/README.md)
- [Start](/docs/CS/OS/Linux/boot/Start.md)
- [U-Boot 官方源码](https://source.denx.de/u-boot/u-boot)
- [U-Boot 官方文档](https://docs.u-boot.org/)

## References

1. [U-Boot source](https://source.denx.de/u-boot/u-boot)
2. [U-Boot documentation: FIT images](https://docs.u-boot.org/en/latest/usage/fit/index.html)
3. [Linux kernel documentation: ARM64 booting protocol](https://docs.kernel.org/arch/arm64/booting.html)
4. [Linux kernel documentation: ARM64 memory layout](https://docs.kernel.org/arch/arm64/memory.html)
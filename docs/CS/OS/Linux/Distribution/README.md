## Introduction

发行版（Distribution）= **Linux 内核 + userland/libc + 包管理器 + 发布与维护模型** 的完整打包。内核本身只是操作系统的核心（见 [Linux 内核笔记](/docs/CS/OS/Linux/Linux.md)）；发行版决定的是：你拿到的内核是什么版本、用什么工具装软件、系统多久升级一次、能获得多久的安全更新，以及出问题时谁来兜底。

所以选发行版不要先问“哪个最好”，而要先拆开看四个轴：**包管理、libc 与 init、发布模型、支持期与商业模式**。这四轴相同的内核也可以长出完全不同的系统——Ubuntu 和 Arch 都跑 Linux，但日常维护方式几乎相反。

![Linux 发行版地图：同一内核，四处分叉](../img/linux-distro-map.svg)

<p style="text-align: center;">图 1. Linux 发行版地图：同一内核，四处分叉：先看一个发行版的组成，再认母发行版与包管理，最后按场景和约束选型。</p>

## Four Axes of a Distribution

| 轴 | 看什么 | 典型分叉 |
| :-- | :-- | :-- |
| 包管理 | 包格式、高层工具、依赖求解、回滚能力 | `apt/dpkg`、`dnf/rpm`、`pacman`、`apk`、`nix` |
| libc 与 init | 二进制兼容性与系统启动/服务管理 | glibc + systemd；Alpine 是 musl + BusyBox + OpenRC |
| 发布模型 | 固定版本、LTS、滚动、声明式 | Debian 固定 + LTS；Arch 滚动；NixOS 声明式可复现 |
| 支持期与商业 | 安全更新多久、是否要订阅、硬件基线 | RHEL 10 年商业订阅；Ubuntu LTS 5 年 + Pro；Fedora 约 13 个月 |

**包管理决定日常手感，libc 决定二进制兼容，发布模型决定升级节奏，支持期决定生产能不能托付。** 四轴里任何一轴选错，后面靠“调优”都补不回来：例如把 rolling 发行版当无人值守服务器，或把 glibc 程序直接丢进 Alpine 镜像，问题都不是配置层面的。

## Lineage and Map

按“母发行版 → 派生分支”记谱系，比按字母顺序背名字有效：

- **Debian 系（apt/dpkg）**：Debian 是母体；Ubuntu 从 unstable/testing 冻结快照加工，Kali 基于 testing 做安全滚动，Raspberry Pi OS 是 Debian 的 ARM 定制。Deepin / UOS 也属这一支。
- **Red Hat 系（dnf/rpm）**：Fedora 是上游试验田；RHEL 在其上做企业化与 ABI 冻结；CentOS Stream 是 RHEL 的滚动预览；Rocky 与 AlmaLinux 是下游兼容重建（Alma 另有 x86-64-v2 变体）。
- **独立与滚动系**：Arch 走 KISS + 滚动，Omarchy 是 Arch 的成品桌面；Alpine 走 musl + BusyBox + OpenRC；NixOS 走函数式声明式。
- **国产企业路线**：openEuler 与 Anolis OS 都常对齐 RHEL 生态，但带有各自的内核增强与迁移工具，不能直接当成“RHEL 克隆”理解。

| 想知道什么 | 去哪读 | 包管理 / 关键差异 |
| :-- | :-- | :-- |
| Debian 的三分支、LTS 交接与架构变化 | [Debian](/docs/CS/OS/Linux/Distribution/Debian.md) | apt / dpkg，稳定优先 |
| Ubuntu 的 LTS、apt/snap、HWE 与云镜像 | [Ubuntu](/docs/CS/OS/Linux/Distribution/Ubuntu.md) | apt / dpkg + snap，桌面与云生态 |
| 安全测试、滚动更新与 Kali 工具链 | [Kali](/docs/CS/OS/Linux/Distribution/Kali.md) | apt / dpkg，`kali-rolling` |
| 树莓派官方系统与 32/64 位仓库差异 | [Raspberry Pi OS](/docs/CS/OS/Linux/Distribution/Rasp.md) | apt / dpkg，ARM 定制 |
| 红帽上游、半年节奏与新特性 | [Fedora](/docs/CS/OS/Linux/Distribution/Fedora.md) | dnf / rpm |
| 企业订阅、10 年支持与 x86-64-v3 基线 | [RHEL](/docs/CS/OS/Linux/Distribution/RHEL.md) | dnf / rpm，商业支持 |
| CentOS 停服后的 Stream / Rocky 路线 | [CentOS](/docs/CS/OS/Linux/Distribution/CentOS.md)、[Rocky](/docs/CS/OS/Linux/Distribution/Rocky.md) | dnf / rpm，RHEL 兼容重建 |
| 国产化、内核增强与多架构 | [openEuler](/docs/CS/OS/Linux/Distribution/openEuler.md)、[Anolis](/docs/CS/OS/Linux/Distribution/Anolis.md) | dnf / rpm，自研内核增强 |
| 完全手动掌控、滚动发行 | [Arch](/docs/CS/OS/Linux/Distribution/Arch.md) | pacman + AUR |
| 开箱即用的平铺 Wayland 桌面 | [Omarchy](/docs/CS/OS/Linux/Distribution/Omarchy.md) | 基于 Arch，pacman + AUR |
| 声明式配置、可复现构建与整机回滚 | [NixOS](/docs/CS/OS/Linux/Distribution/NixOS.md) | nix store、generation |
| 极小容器镜像、musl 与 apk | [Alpine](/docs/CS/OS/Linux/Distribution/Alpine.md) | apk，musl + BusyBox + OpenRC |

## Package Management Comparison

| | Debian 系 | Red Hat 系 | Arch | Alpine | NixOS |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 低层包格式 | `.deb`（dpkg） | `.rpm`（rpm） | `.pkg.tar.zst`（pacman） | `.apk` | Nix store 路径（无传统包格式） |
| 高层工具 | `apt` | `dnf`（原 yum） | `pacman` + AUR（yay/paru） | `apk` | `nix` / `nixos-rebuild` |
| 安装本地包 | `dpkg -i ./x.deb` | `dnf install ./x.rpm` | `pacman -U ./x.pkg.tar.zst` | `apk add --allow-untrusted ./x.apk` | `nix profile install ./path` |
| 更新全系统 | `apt update && apt upgrade` | `dnf upgrade` | `pacman -Syu` | `apk update && apk upgrade` | 改声明后 `nixos-rebuild switch` |
| 查文件属哪个包 | `dpkg -S` | `rpm -qf` | `pacman -Qo` | `apk info -W` | `nix-store -q --references` |
| 事务回滚 | 无内建整体回滚 | `dnf history undo` | 无内建整体回滚 | 无内建整体回滚 | generation 整体回退 |
| init | systemd | systemd | systemd | OpenRC | systemd（可配置其他） |

注意两个容易混的点：**`apt upgrade` 不删包，`apt full-upgrade` 才允许为升级移除冲突包**；**`dnf history undo` 只能回退事务，不等于系统级快照**，真正可靠的回滚仍靠快照/镜像/代际机制。

## Release Models

不同发行版的“版本号”含义完全不同：滚动版没有固定大版本；半年版每版只活约一年；LTS 活 5 到 10 年；Debian 的 5 年还分成 3 年 full + 2 年 LTS。把它们放在同一根时间轴上：

![发行版生命周期：版本新不等于支持久](../img/linux-distro-lifecycle.svg)

<p style="text-align: center;">图 2. 发行版生命周期：版本新不等于支持久：统一按“从发布起算的年数”比较滚动、半年版、LTS 与企业版的维护窗口。</p>

由此得到三条维护判断：

1. **滚动版最省“跨版本升级”的动作，但要求持续维护**：Arch / Omarchy 靠频繁小步更新，不能半年不 `pacman -Syu` 再指望一次升完。
2. **固定版必须按支持窗口规划升级**：Ubuntu 非 LTS 只有 9 个月，Fedora 约 13 个月，NixOS 约 7 个月；到期不是“旧一点也能用”，而是停止安全更新。
3. **LTS 的年限要看清口径**：Ubuntu 26.04 LTS 标准支持 5 年，Pro/ESM 可延长；Debian 的 LTS 只覆盖仍有赞助的包且架构范围会收窄；RHEL 的 10 年对应订阅与生命周期策略。

## Current Versions

> [!NOTE]
>
> 版本以各发行版官方发布页为准；下表为 2026-12 的速查快照，细节与注意事项见各自子页。

| 发行版 | 当前版本 | 内核 | 支持期 | 备注 |
| :-- | :-- | :-- | :-- | :-- |
| Debian | 13 "trixie"（13.7） | 6.12 LTS | 3 年 + 2 年 LTS | riscv64 首次官方支持 |
| Ubuntu | 26.04 LTS "Resolute Raccoon" | 7.0 | 5 年（Pro 可到 10 年） | 桌面推荐 6 GB 内存；Server 最低 1.5 GB |
| Fedora | 45 | 7.2 系列（仓库已到 7.3.x） | 约 13 个月 | 无 LTS；半年一版 |
| RHEL | 10 | 6.12 | 10 年（至 2035-05） | x86-64-v3 基线；image mode |
| CentOS Stream | 10 | 跟随 RHEL | 5 年 | RHEL 的上游预览，不是生产克隆 |
| Rocky Linux | 10 | 6.12 | 10 年 | 1:1 兼容重建；v3 基线 |
| AlmaLinux | 10 | 6.12 | 10 年 | ABI 兼容；另有 x86-64-v2 变体 |
| openEuler | 24.03 LTS SP4 | 6.6 | LTS | 6 架构；内核增强 + AI 定位 |
| Anolis OS | 23.x / 8.10 / 7 | 6.6 / 4.19+5.10 | 10 年 | 兼容 RHEL/CentOS ABI |
| Kali | 2026.4 | 7.2（滚动仓库） | 滚动 | 季度镜像点，不是 LTS |
| Raspberry Pi OS | trixie 系 | 6.18 | 随 Debian | 32/64 位使用不同 APT 仓库 |
| Alpine | 3.24.x | 6.18 | 约 2 年（每年 5/11 月） | musl + BusyBox + OpenRC |
| Arch | 滚动 | 7.3.x | 滚动 | `linux` / `linux-lts` 等内核包可选 |
| Omarchy | 4.0 系列 | 随 Arch | 滚动 | Hyprland + Quickshell 成品桌面 |
| NixOS | 26.11 "Zokor" | 随 Nixpkgs | 约 7 个月（至 2027-06-30） | 26.05 于 2026-12-31 EOL |

## x86-64 Microarchitecture Baseline

发行版用 `-march=x86-64-vN` 编译整个包集合，**基线一上移，一批老 CPU 就被排除**。这是升级企业版时最容易被忽略的硬门槛：

| 级别 | 关键指令 | 大致硬件 |
| :-- | :-- | :-- |
| v1 | SSE2（2003 年基线） | 所有 x86-64 |
| v2 | SSE4.2、POPCNT | Nehalem（2008）+ |
| v3 | AVX2、BMI2、FMA | Haswell（2013）+ / Zen（2017）+ |
| v4 | AVX-512 系列 | Skylake-SP / Zen 4 |

RHEL 10 / CentOS Stream 10 / Rocky 10 的默认基线是 **v3**，RHEL 9 是 v2，RHEL 8 是 v1；AlmaLinux 10 另提供 v2 构建。Debian、Ubuntu、Fedora、Alpine 等仍以 v1 为基线。**虚拟 CPU 可能屏蔽宿主指令集**：VMware 看 EVC、KVM/QEMU 看 CPU model，不能只看物理机 `lscpu`。

基线的完整对照、CERN 迁移案例与批量审计脚本见 [RHEL](/docs/CS/OS/Linux/Distribution/RHEL.md) 与 [CentOS](/docs/CS/OS/Linux/Distribution/CentOS.md)；CentOS 页面还有 Rocky / Alma / Stream 三方对照。

## Kernel Configuration Orientations

发行版差异大多在用户态，但内核配置取向决定了“哪些特性现在就能用”：

| 取向 | 代表 | 做法 | 代价 |
| :-- | :-- | :-- | :-- |
| 激进上游 | Fedora / Arch | 启用新上游 `CONFIG_*`，少量 backport | 特性新，回归风险高 |
| LTS 保守 | Debian | 选长支持内核分支，按稳定节奏回合 | 新特性要等 |
| ABI 冻结 | RHEL 系 | 冻结 `CONFIG_*` + 大量 backport，驱动单独打包 | 升级平滑，但内核版本显得旧 |
| 内核增强 | openEuler / Anolis | 在上游基线上叠加自研调度/内存/混部特性 | 特性早于上游，但引用时必须标明“非上游原生” |
| libc 受限 | Alpine | musl + 精简配置 | 镜像极小，glibc 二进制不能直接跑 |

引用 openEuler / Anolis 的增强特性时，务必区分“Linux 通用机制”和“发行版补丁”；否则会把发行版能力误当成内核主线。

## Choosing a Distribution

- **生产服务器、要长期补丁与认证**：RHEL（付费支持/认证）或 Ubuntu LTS；需要免费 RHEL 兼容选 Rocky / Alma。
- **桌面/学习、想省心**：Ubuntu LTS 或 Fedora；想理解系统每一层选 Arch；想直接要一套平铺 Wayland 桌面选 Omarchy。
- **要最新内核特性**：Fedora 或 Arch，配合 [Linux 内核笔记](/docs/CS/OS/Linux/Linux.md) 的版本地图。
- **信创/国产化与内核增强**：openEuler 或 Anolis，注意核对架构与硬件兼容清单。
- **可复现基础设施、整机回滚**：NixOS；只想在现有发行版上获得可复现开发环境，可单独装 [Nix](/docs/CS/OS/Linux/Tools/Nix.md)。
- **容器基础镜像**：优先看最小静态镜像（scratch/distroless）；需要包管理时 Alpine 很常见，但要检查 `musllinux` wheel、DNS/tzdata 与构建依赖，详见 [Alpine](/docs/CS/OS/Linux/Distribution/Alpine.md)。
- **老硬件**：先查 x86-64 基线，别直接上 RHEL 10 / Rocky 10；Debian、Ubuntu、Alpine 的 v1 基线更友好。
- **嵌入式/开发板**：Raspberry Pi OS（树莓派）或 Buildroot / Yocto。

发行版差异之上，内核提供的能力仍然一视同仁：`uname -r` 背后都是 Linux 的调度、内存管理、VFS 与网络协议栈——**但内核版本决定了这些机制是否存在**。读内核机制回到 [Linux 枢纽](/docs/CS/OS/Linux/Linux.md)，读发行版差异留在本目录。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [Operating Systems](/docs/CS/OS/OS.md)
- [systemd](/docs/CS/OS/Linux/Tools/systemd.md)
- [Nix](/docs/CS/OS/Linux/Tools/Nix.md)
- [CS 总目录](/docs/CS/CS.md)

## References

1. [DistroWatch](https://distrowatch.com/)
2. [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/)
3. [NixOS 26.11 release announcement](https://nixos.org/blog/announcements/2026/nixos-2611/)
4. [Fedora Linux 45 release](https://fedoramagazine.org/)
5. [Kali Linux 2026.4 release](https://www.kali.org/blog/kali-linux-2026.4-release/)
6. [Arch Linux release notes](https://archlinux.org/news/)
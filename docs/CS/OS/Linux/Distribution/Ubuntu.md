## Introduction

Ubuntu 由 Canonical 赞助、社区参与开发，以 [Debian](/docs/CS/OS/Linux/Distribution/Debian.md) 为母体，是桌面、云服务器和容器镜像里最常见的 Linux 发行版之一。它的核心承诺不是“最新”，而是**可预期的发布节奏和长期支持**：桌面默认 GNOME、服务器默认云镜像与 LTS，企业可按订阅获得 Ubuntu Pro / ESM。

版本事实（2026-12 核实）：

| 项 | 值 |
| :-- | :-- |
| 当前 LTS | **Ubuntu 26.04 LTS "Resolute Raccoon"**（2026-04 发布） |
| 当前非 LTS | 26.10（2026-10 发布，标准支持 9 个月） |
| LTS 内核 | **Linux 7.0**（GA） |
| 桌面 | GNOME 50，Wayland-only 会话 |
| init / 基础组件 | systemd 259、APT 3.2；Dracut 取代 initramfs-tools；`/tmp` 默认 tmpfs |
| 硬件建议 | Desktop 6 GB RAM / 25 GB 磁盘；Server 最低约 1.5 GB RAM |

## Release Cadence and Support

Ubuntu 的版本号是“年份.月份”：每年 4 月和 10 月发布，**偶数年 4 月为 LTS**。

| 类型 | 发布间隔 | 标准支持 | 延长支持 |
| :-- | :-- | :-- | :-- |
| LTS | 每 2 年（如 24.04、26.04） | **5 年** | Ubuntu Pro / ESM 可延长到 **10 年** |
| 非 LTS | 每 6 个月 | **9 个月** | 无长期支持 |

两个常见误区：

- **“LTS 支持 4 年”是错的**：标准支持就是 5 年；只有极老的非 LTS 或特定产品才有别的口径。
- **ESM 不是默认生效**：它需要启用 Ubuntu Pro 订阅（个人/小规模可免费覆盖一定机器数），并且主仓库与 universe 的覆盖范围要分别确认。

LTS 的生命周期管理在 `ubuntu-advantage-tools` / `pro`：

```shell
pro status                    # 看 ESM / livepatch 等是否启用
sudo pro attach <token>       # 绑定 Ubuntu Pro
sudo pro enable esm-infra     # 启用基础设施扩展安全维护
```

## Package Management: APT, dpkg and Snap

Ubuntu 同时存在两套软件分发体系：**deb/apt** 是系统与传统服务器的核心，**snap** 是 Canonical 推动的跨发行版打包格式。

```shell
# APT 日常
sudo apt update                 # 刷新索引
sudo apt upgrade                # 升级已装包（不删包）
sudo apt full-upgrade           # 允许为升级移除冲突包
sudo apt install nginx
sudo apt remove nginx           # 保留配置
sudo apt purge nginx            # 连配置一起删
apt search <keyword>
apt-cache policy <pkg>          # 候选版本与优先级
dpkg -l | grep <pkg>            # 已安装列表
dpkg -S /usr/bin/foo            # 文件属于哪个包
```

| 维度 | deb + apt | snap |
| :-- | :-- | :-- |
| 来源 | Ubuntu 主仓库、PPA、本地 deb | Snap Store / 本地 snap |
| 运行时依赖 | 共享系统库，可能受版本影响 | 自带依赖与运行时（base snap） |
| 更新粒度 | 包级升级 | 事务式刷新，可回滚到上一 revision |
| 隔离 | 默认跟随系统权限模型 | AppArmor 约束，可加接口插拔 |
| 适合 | 服务器组件、系统库、常规软件 | 桌面应用、需要独立运行时的工具 |

```shell
snap list                        # 已装 snap
snap refresh                     # 检查并刷新
snap info <pkg>                  # 看 channel 与 revision
snap connections <pkg>           # 看接口连接与权限
```

**不要混用来源覆盖同一个软件**：例如系统已用 apt 装了某个服务，又手动解压二进制到 `/usr/local/bin`，升级后很容易出现“命令版本和 systemd 启动的版本不是同一个”。排障第一步往往是 `which`、`systemctl cat` 和 `dpkg -S` 对齐来源。

PPA 只建议在桌面/测试环境使用；生产服务器尽量只用 Ubuntu 主仓库与明确审核过的内部源。

## Kernel and Hardware Enablement

Ubuntu 的内核包按用途分：

- **GA 内核**：随 LTS 发布，追求稳定；
- **HWE（Hardware Enablement）**：桌面 LTS 后续通过 `linux-generic-hwe-*` 获得较新内核，以支持新硬件；
- **Server 场景**：默认偏保守，但也可以显式选择 HWE 或启用 Livepatch（无需重启修复部分内核安全漏洞）。

```shell
uname -r
dpkg -l | grep '^ii  linux-image'
apt-cache policy linux-generic linux-generic-hwe-24.04
```

26.04 LTS 的变化还包括：Dracut 取代 `initramfs-tools`、`/tmp` 默认使用 tmpfs、`rust-coreutils` 与 `sudo-rs` 成为默认组件。这些改动会影响自定义 initramfs 脚本、读 `/tmp` 持久化数据的旧脚本与依赖 sudo 行为细节的自动化，升级前需要核对。

## Networking and System Services

Ubuntu 用 **netplan** 做声明式网络配置，再渲染给 `systemd-networkd` 或 `NetworkManager`：

```yaml
# /etc/netplan/01-static.yaml
network:
  version: 2
  ethernets:
    ens3:
      addresses:
        - 192.0.2.10/24
      routes:
        - to: default
          via: 192.0.2.1
      nameservers:
        addresses: [192.0.2.53]
```

```shell
sudo netplan generate
sudo netplan try        # 有回滚计时，远程改网络先用它
sudo netplan apply
```

桌面默认用 NetworkManager，服务器云镜像常用 systemd-networkd；**先用 `renderer:` 或系统角色确认谁在渲染，再改配置**，不要直接改 `/etc/network/interfaces`（Ubuntu 默认不读它）。

系统服务与日志走 systemd：

```shell
systemctl status <unit>
journalctl -u <unit> --since "10 min ago"
systemctl list-units --failed
```

## Release Upgrade

Ubuntu 的升级路径是**按版本逐级转**，不是下载一个新 ISO 覆盖：

```shell
sudo do-release-upgrade
```

- 默认策略是 LTS → 下一 LTS；要升到非 LTS 需在 `/etc/update-manager/release-upgrades` 设 `Prompt=normal` 或显式 `-d`；
- 生产升级前：做快照/备份、检查第三方 PPA 与本地 deb、确认内核模块（尤其 NVIDIA/ZFS）有目标版本；
- `do-release-upgrade` 期间不要用 `apt full-upgrade` 强杀或手工删锁；
- 云实例优先确认云厂商镜像是否已支持目标版本，再决定原地升级或重建。

## Images and Cloud

| 形态 | 用途 | 注意 |
| :-- | :-- | :-- |
| Desktop ISO | 个人桌面/开发机 | 自带 GNOME，体积大 |
| Server ISO / live-server | 服务器最小安装 | 安装期可选择服务与镜像源 |
| Cloud image | AWS/GCP/Azure/OpenStack 等 | 配合 **cloud-init** 做首次初始化 |
| Minimal / Container image | 小体积容器与云原生 | 包少，需自己补 shell/诊断工具 |
| Ubuntu Core | snap 驱动的不可变系统 | 面向 IoT/边缘，和传统 apt 系统不同 |

cloud-init 在云上负责主机名、SSH key、用户、网络与 user-data 脚本；排障入口是 `/var/lib/cloud/` 和 `cloud-init status --long`。不要把 cloud-init 只跑一次的状态文件删掉就指望“重新初始化”，先看它处于哪个 stage。

## Container and Development Notes

Ubuntu 容器镜像通常带 `apt`，适合需要 glibc 的运行环境；若追求极小体积，可考虑 `debian:*-slim`、distroless 或 [Alpine](/docs/CS/OS/Linux/Distribution/Alpine.md)，但要权衡构建依赖与兼容性。开发环境不建议把输入法、代理客户端等桌面工具混进发行版基础设施笔记，按“系统镜像/包来源/升级策略”维护即可。

## Troubleshooting Quick Reference

```shell
# 版本与来源
lsb_release -a
cat /etc/os-release
uname -r
apt-cache policy <pkg>

# 包锁与未完成升级
sudo lsof /var/lib/dpkg/lock-frontend   # 看谁持有锁；确认进程结束后再等它完成
sudo dpkg --configure -a                # 处理被中断的配置

# 自动更新
systemctl status unattended-upgrades apt-daily.timer apt-daily-upgrade.timer
cat /etc/apt/apt.conf.d/20auto-upgrades

# 服务与日志
systemctl --failed
journalctl -p err --since today

# snap
snap list --all             # 查看当前与旧 revision
snap revert <pkg>           # 回退到上一 revision

# 网络
ip addr && ip route
networkctl status
```

## Interfaces with Other Subsystems

- Ubuntu 26.04 LTS 的 kernel 7.0 包含 EEVDF、sched_ext、io_uring 等新特性，但具体是否启用要看配置，见 [Linux 内核笔记](/docs/CS/OS/Linux/Linux.md) 与 [sche](/docs/CS/OS/Linux/proc/sche.md)。
- `systemd` 单元与 cgroup 委派见 [systemd](/docs/CS/OS/Linux/Tools/systemd.md)；容器运行时的内核依赖见 [Container 枢纽](/docs/CS/Container/Container.md)。
- 与 [Debian](/docs/CS/OS/Linux/Distribution/Debian.md) 的关系：Ubuntu 每 6 个月从 Debian unstable/testing 冻结快照再加工，但包的版本、补丁和默认配置由 Ubuntu 自己维护。

## Links

- [发行版知识地图](/docs/CS/OS/Linux/Distribution/README.md)
- [Debian](/docs/CS/OS/Linux/Distribution/Debian.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)
- [systemd](/docs/CS/OS/Linux/Tools/systemd.md)
- [Container](/docs/CS/Container/Container.md)

## References

1. [Ubuntu 官网](https://ubuntu.com/)
2. [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/)
3. [Ubuntu release cycle](https://ubuntu.com/about/release-cycle)
4. [Ubuntu Pro](https://ubuntu.com/pro)
5. [Netplan documentation](https://netplan.io/)
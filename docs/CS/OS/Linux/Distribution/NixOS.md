## Introduction

NixOS 是基于 [Nix](/docs/CS/OS/Linux/Tools/Nix.md) 函数式包管理器的 Linux 发行版，最大特点是**整系统声明式配置 + 可复现构建**。它把 Nix 的“包可复现”能力上升到“整个操作系统可复现”：不仅软件包，连服务、用户、内核参数、网络配置都写进同一份声明式描述。

与传统的 FHS 发行版（全局共享 `/usr`、`/lib`）不同，NixOS 的软件来自 `/nix/store`，系统状态由 `/etc/nixos/configuration.nix` 这一份文件推导出来。

核心思想：

- **声明式系统**：系统该长什么样写在一个文件里，执行 `nixos-rebuild switch` 让它“变成”那个状态；
- **可复现**：相同配置和同一 nixpkgs 输入在任何机器上构建出相同系统；
- **原子升级与回滚**：每次 `nixos-rebuild` 生成一个新“代际（generation）”，出问题时整体回退。

## System Configuration and Generation

（Nix 包管理器本身的 store、flakes、home-manager 等概念见 [Nix](/docs/CS/OS/Linux/Tools/Nix.md)。）

```shell
# 编辑声明式配置后应用
nixos-rebuild switch             # 立即切换到新配置并设为默认启动项（生成新代际）
nixos-rebuild boot               # 生成新代际，下次启动生效
nixos-rebuild test               # 仅当前运行环境生效，不写入默认启动项
nixos-rebuild switch --rollback  # 回退到上一可用代际
```

- 配置入口 `/etc/nixos/configuration.nix`：声明要装哪些包、开哪些服务、设哪些选项；
- 模块化：大量 `services.*` / `programs.*` / `boot.*` 选项开箱即用，社区模块可扩展；
- 代际：每次切换写入一个生成项，`/run/current-system` 指向当前代际，启动菜单可选旧代际整体回退；
- `test` 不会自动定时回滚，它只是不把新代际设为默认启动项；需要回退仍要显式 `--rollback` 或重启选旧代际。

## Release Cadence

两个 channel：**stable**（每半年一个版本，版本号 `年份.05` / `年份.11`，代号通常取自动物/植物名）与 **unstable**（跟随 master，滚动更新）。

支持期**只有约 7 个月**（稳定版发布后维护到下一版的当年 6 月或 12 月底）：

| 版本 | 代号 | 发布 | 支持至 |
| :-- | :-- | :-- | :-- |
| NixOS 25.11 | Xantusia | 2025-11 | 2026-06-30（已 EOL） |
| NixOS 26.05 | Yarara | 2026-05-30 | 2026-12-31（即将 EOL） |
| **NixOS 26.11** | **Zokor** | **2026-12-03** | **2027-06-30** |
| NixOS 27.05 | Axolotl | 预计 2027-05 | 待定 |

**NixOS 稳定版的支持期比固定版发行版短得多**（约 7 个月），因为它靠“可复现构建 + 声明式升级”而非长期维护某一代来保证可靠性——需要长期稳定运行，得锁定 nixpkgs 版本、自己做镜像/缓存，或用 NixOps / **colmena** 这类部署工具管理多机代际（注意拼写是 `colmena`，不是 `colmq`）。

### Changes in 26.05 and 26.11

- **initrd 默认基于 systemd**：旧脚本式 initrd 实现已废弃并在 26.11 移除，自定义 initrd 的做法要跟着改；
- **弃用 x86-darwin**：26.05 是最后一个支持版本，26.11 起不再构建（Nixpkgs 本身仍可单独用于其他 Linux 与 macOS，这与 NixOS 发行版是两件事）；
- **26.11（Zokor）**：默认内核与桌面组件随 nixpkgs 更新；升级后先看发布说明中的 `stateVersion` / 模块重命名 / 缓存签名，再 `nixos-rebuild switch`。

`stateVersion` 表示“系统初始安装时的状态版本”，**不要随升级随手改大**：它用于兼容旧目录布局与默认值迁移，改了可能让已有数据目录语义变化。

## Channels and Flakes

```shell
# 传统 channel：查看并切换到 26.11
nix-channel --list
sudo nix-channel --add https://channels.nixos.org/nixos-26.11 nixpkgs
sudo nix-channel --update

# 升级系统（使用当前 channel 的 nixpkgs）
sudo nixos-rebuild switch --upgrade

# 推荐：flake 固定输入
# /etc/nixos/flake.nix 里锁定 nixpkgs 的 commit 或 tag
sudo nixos-rebuild switch --flake /etc/nixos#hostname
```

`nix-channel` 的常用子命令是 `--add` / `--remove` / `--list` / `--update`；没有 `--set`。切版本时用 `--add` 覆盖同名 channel 的 URL，再 `--update`。

## Use Cases

- 需要可复现、可版本化基础设施的服务器 / 集群；
- 开发环境：用 [Nix](/docs/CS/OS/Linux/Tools/Nix.md) 的 `nix-shell` / `flake.nix` 一键还原项目依赖，新人免配环境；
- 与 [容器](/docs/CS/Container/Container.md) 互补：Nix 可导出确定性镜像，但粒度在“包 / 配置”层而非“整机快照”层。

## Troubleshooting Quick Reference

```shell
# 当前代际
nixos-version
readlink /run/current-system
nix-env -q --installed             # 当前环境的包
nix-store -q --references /run/current-system

# 代际管理
nixos-rebuild list-generations
nix profile list                  # profile 世代
# 回滚：启动时选旧代际，或
sudo nixos-rebuild switch --rollback

# 搜索包
nix search nixpkgs chromium
nix search nixpkgs '^firefox$' --regex

# GC（NixOS 的磁盘杀手）
nix-store --gc --print-dead       # 先看会删什么
nix-collect-garbage -d            # 删不可达路径；会一并清理代际引用，先确认保留项
```

GC 会清理没有被任何代际引用的 store 路径；如果连旧代际一起删，回滚能力也会消失。现在不少配置通过 `nix.gc.automatic = true;` 和 `nix.gc.options = "--delete-older-than 14d";` 自动做，比手工 `nix-collect-garbage -d` 更可控。

## Interfaces with Other Subsystems

- Nix 的 store 与 flakes 见 [Nix](/docs/CS/OS/Linux/Tools/Nix.md)；
- NixOS 的 systemd 服务管理与 cgroup 委派见 [systemd](/docs/CS/OS/Linux/Tools/systemd.md) 与 [cgroup 委派实践](/docs/CS/OS/Linux/cgroup/delegation.md)；
- 声明式配置思想与 [btrfs 快照](/docs/CS/OS/Linux/fs/btrfs.md) 的“可回退”是同一类问题的两种解法。

## Links

- [发行版知识地图](/docs/CS/OS/Linux/Distribution/README.md)
- [Nix（包管理器）](/docs/CS/OS/Linux/Tools/Nix.md)
- [Arch（理念相反的独立系）](/docs/CS/OS/Linux/Distribution/Arch.md)
- [systemd](/docs/CS/OS/Linux/Tools/systemd.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [NixOS 官网](https://nixos.org/)
2. [NixOS 26.11 release announcement](https://nixos.org/blog/announcements/2026/nixos-2611/)
3. [NixOS release channels](https://nixos.org/channels)
4. [Nix 手册 — Package management](https://nix.dev/manual/nix/stable/package-management)
5. [NixOS Wiki — Release channels](https://nixos.wiki/wiki/NixOS/Release)
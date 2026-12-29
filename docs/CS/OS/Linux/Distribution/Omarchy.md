## Introduction

Omarchy 是一个 **omakase（主厨定食）风格**的桌面 Linux 发行版，由 DHH（David Heinemeier Hansson，Ruby on Rails / 37signals 创始人）发起。它以 **Arch Linux 为底 + Hyprland 平铺式 Wayland 合成器 + Quickshell 桌面壳**为核心，开箱即带一套精心挑选、键盘驱动的完整开发桌面，让用户省去自己拼装 dotfile 的时间。

- 首发：2025 年 6 月 26 日，最初是 Arch + Hyprland 的“安装后配置”，后演进为自带安装镜像的完整发行版；
- 治理：早期由 Basecamp 孵化，2026 年 8 月成立非营利 **Omacom Foundation**，源码迁到该基金会的 GitHub 组织；
- 定位：不是追求“像 Windows / macOS 一样熟悉”，而是追求美观、高效、TUI 与平铺窗口重度结合的工作方式；
- 版本：主线 **4.0 “Quattro”**（2026-08-14 发布），后续为 4.0.x 维护更新；包管理沿用 Arch 的 `pacman` + AUR。

“omakase”与 [Arch](/docs/CS/OS/Linux/Distribution/Arch.md) 原生 KISS/手动装配哲学恰好互补：Arch 给你最小底座自己拼，Omarchy 直接端上一套作者本人每天在用的成品配置。

## Base and Package Model

| 层 | 做法 | 对使用者的含义 |
| :-- | :-- | :-- |
| 基座 | Arch Linux，滚动更新 | 软件版本跟 Arch 仓库走，没有固定大版本生命周期 |
| 系统升级 | **`omarchy update`**（菜单：`Super + Space` → Update → Omarchy） | 把系统包、Omarchy 迁移脚本和升级前快照串在一起 |
| 包管理 | `pacman` + AUR | 装单个软件仍可用 pacman/AUR；但**不要用 `pacman -Syu` 替代系统更新** |
| 文件系统 / 回滚 | Btrfs + Snapper 快照，配 Limine 引导 | 升级前有快照，坏更新可从 Limine 选旧快照或旧内核 |
| 桌面配置 | 第一方插件随系统更新；第三方插件放 `~/.config/omarchy/plugins/` | 用户插件不随系统更新被覆盖 |

Omarchy 默认会拦截直接 `pacman -Syu`：直接升级绕过了它的快照与迁移流程，可能导致桌面组件与配置版本错位。**单个包安装**（如 `pacman -S foo`）和**系统整体升级**（`omarchy update`）是两件事。

## Desktop Stack: Hyprland + Quickshell

4.0 “Quattro” 的最大变化是把原先分散的多个桌面组件统一进 **Omarchy Shell**——一个常驻的 Quickshell（QML）进程：

| 组件 | 4.0 之前 | 4.0 之后 |
| :-- | :-- | :-- |
| 状态栏 / 启动器 / 通知 / OSD / 锁屏 / 空闲管理 / 壁纸 | Waybar、Walker、Mako、SwayOSD、hyprlock、hypridle、swaybg 等各自独立 | 由 `omarchy-shell` 统一承担 |
| 主题 | 独立组件各自配色 | 统一主题系统，扩展到 24 色语义色板 |
| 扩展方式 | 改各组件配置或 fork | **Shell 插件** + IPC，支持启用/禁用与第三方插件 |
| 网络 | 依赖外部工具面板 | 内置 NetworkManager 网络面板 |

插件与主题管理：

```shell
omarchy plugin list                         # 已发现插件
omarchy plugin enable omarchy.tailscale     # 启用第一方插件
omarchy plugin disable omarchy.weather      # 禁用
omarchy plugin validate ~/.config/omarchy/plugins/foo/manifest.json
omarchy restart shell                       # 插件/布局改动后，热重载不够时重启 Shell
```

插件 ID 带命名空间：内置插件以 `omarchy.` 开头（如 `omarchy.clock`、`omarchy.network`、`omarchy.notifications`），第三方不能占用该前缀。启用状态记录在 `~/.config/omarchy/shell.json`，这个文件是**生成物**，不要手改；通过 `omarchy plugin` 或 Setup → Plugins 菜单改。

## Release, Update and Rollback

1. **更新前**：保证根分区有足够空间；Omarchy 更新会自动做 Btrfs 快照，但 `/home` 里的个人数据不在快照保护范围，重要文件仍要单独备份。
2. **执行更新**：用 `omarchy update`，不要绕过它直接 `pacman -Syu`。
3. **内核/引导相关更新**：4.0.x 曾调整默认内核包（`linux-omarchy`）与 Limine 引导项；更新后若桌面异常或报警，重启前先确认 Limine 菜单里旧内核与快照都还在。
4. **回滚**：重启进 Limine，选择升级前快照或旧内核；系统代际之外，Omarchy 的 dotfiles 也由仓库/脚本管理，回到旧快照时一并恢复。
5. **故障排查**：黑屏/桌面起不来先看 `journalctl -b -p err`、`systemctl --user status` 与 `hyprland` 日志；Shell 崩溃可试 `omarchy restart shell` 或从 TTY 重启显示管理器。

## Use Cases

- 想要 Hyprland 平铺桌面、又不想花时间手动调 dotfile 的开发者；
- 偏好键盘驱动、终端重度、主题统一的工作流；
- 当作“带观点的 Arch 成品”快速体验现代 Wayland 桌面；
- 需要 Arch 的滚动软件版本，但希望升级和回滚有统一入口的个人工作站。

**不适合**：需要长期固定版本支持、严格变更审计或无人值守的服务器；需要企业认证与 10 年补丁窗口的场景请选 [RHEL](/docs/CS/OS/Linux/Distribution/RHEL.md) / [Ubuntu LTS](/docs/CS/OS/Linux/Distribution/Ubuntu.md)。

## Links

- [发行版知识地图](/docs/CS/OS/Linux/Distribution/README.md)
- [Arch](/docs/CS/OS/Linux/Distribution/Arch.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)
- [systemd](/docs/CS/OS/Linux/Tools/systemd.md)

## References

1. [Omarchy 官网](https://omarchy.org/)
2. [Omarchy 手册](https://omarchy.org/manual/)
3. [Shell Plugins](https://omarchy.org/manual/shell-plugins/)
4. [Omarchy GitHub](https://github.com/omacom/omarchy)
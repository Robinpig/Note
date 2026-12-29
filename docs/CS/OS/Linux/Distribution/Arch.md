## Introduction

Arch Linux 是独立开发、遵循 **KISS + 滚动发布** 的 x86-64 发行版：基础安装只给一个最小可用系统，桌面、服务、驱动由用户自己挑。它不承诺“开箱即用”，承诺的是**软件尽量贴近上游、包管理透明、系统结构容易理解**。

版本事实（2026-12 核实）：

| 项 | 值 |
| :-- | :-- |
| 发布模型 | 滚动发布（rolling），没有固定大版本 |
| 安装 ISO | 每月月初刷新；2026.12.01 ISO 搭载 Linux 7.3.6 |
| 仓库内核 | `linux` 包已更新到 7.3.11（2026-12） |
| 包管理 | **pacman** + 官方仓库；**AUR** 是社区非官方仓库 |
| 官方仓库 | `core`、`extra`（`multilib` 按需启用） |
| init / libc | systemd / glibc |
| 默认桌面 | **无**；由用户选择 GNOME、KDE、Hyprland 等 |

**ISO 内核不等于装好的系统内核**：ISO 只是安装时的 Live 环境，装完后的版本由 `linux`（或 `linux-lts` 等）包和 `pacman -Syu` 决定，不需要为了追新内核而每月重装。

## How Rolling Release Actually Works

Arch 把“版本升级”拆成每天的小步更新：没有 26.04 这种大版本升级动作，也没有单独的“升级到下一版”命令。代价是两条纪律：

1. **定期 `pacman -Syu`**：官方只支持“整系统同步升级”，不支持只升单个包而长期不升其余部分（partial upgrade）。
2. **升级前看新闻**：<https://archlinux.org/news/> 会提前公告需要手工干预的变更（例如基础包合并、配置格式迁移）。

```shell
# 标准全系统升级：刷新数据库后整体升级
sudo pacman -Syu

# 仅当镜像元数据损坏/明显过期时才强制刷新两次，不要日常使用
sudo pacman -Syyu
```

“我现在只装一个包，能不能先 `pacman -Sy` 再 `pacman -S foo`？”——**不能**。`-Sy` 只刷新数据库但不升级系统，随后装包可能把新库配旧程序，造成链接错误；要么直接 `pacman -Syu foo`（同步升级并安装），要么先完成完整 `-Syu`。

## Package Management

### pacman Basics

```shell
sudo pacman -S <pkg>             # 安装（及依赖）
sudo pacman -R <pkg>             # 仅删包
sudo pacman -Rns <pkg>           # 删包 + 不再被依赖的依赖 + 配置
pacman -Ss <keyword>             # 搜索仓库
pacman -Q                        # 已装包
pacman -Qo /usr/bin/foo          # 文件属于哪个包
pacman -Ql <pkg>                 # 包内文件列表
pacman -Qkk <pkg>                # 校验已安装文件是否被改动
pacman -Qdtq                     # 列出孤儿包（不再被依赖）
```

| 文件 | 作用 |
| :-- | :-- |
| `/etc/pacman.conf` | 仓库、`ParallelDownloads`、`Color`、`[multilib]` 等全局配置 |
| `/etc/pacman.d/mirrorlist` | 镜像站优先级列表 |
| `/var/lib/pacman/db.lck` | pacman 运行锁；**不要手工删除正在使用的锁** |

镜像站可用 `reflector` 按国家/延迟重排：

```shell
sudo pacman -S reflector
sudo reflector --country China --protocol https --latest 20 --sort rate \
  --save /etc/pacman.d/mirrorlist
```

### AUR

AUR（Arch User Repository）只存 **PKGBUILD 构建脚本**，不是二进制仓库。常用方式是用 `yay` 或 `paru` 这类 AUR helper，但原理要清楚：

```shell
git clone https://aur.archlinux.org/<pkg>.git
cd <pkg>
less PKGBUILD                    # 先读构建脚本，确认来源与安装动作
makepkg -si                      # 以普通用户构建并安装（不要用 root 跑 makepkg）
```

AUR 包质量由社区维护者负责，**没有官方审核**；生产环境或涉及内核模块、认证、网络服务的包，优先找官方仓库或自己维护 PKGBUILD。

## Installation Outline

下面只保留主线骨架，完整分区/加密/双系统方案以 [Arch Wiki 安装指南](https://wiki.archlinux.org/title/Installation_guide) 为准。

### 1. 启动 Live 环境并确认模式

```sh
ls /sys/firmware/efi/efivars    # 有输出 = UEFI 启动；报错 = 传统 BIOS
ip link                          # 看网卡
iwctl                            # Wi-Fi：station wlan0 connect <SSID>
timedatectl                      # 确认时间正确，否则签名校验会失败
```

### 2. 分区、格式化、挂载

```sh
lsblk
fdisk /dev/nvme0n1              # 示例：p1 EFI 1G，p2 root 剩余空间
mkfs.fat -F 32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2
mount /dev/nvme0n1p2 /mnt
mount --mkdir /dev/nvme0n1p1 /mnt/boot
```

### 3. 安装基础系统

```sh
pacstrap -K /mnt base linux linux-firmware vim sudo networkmanager
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```

需要长期稳定内核可装 `linux-lts`；CPU 微码按厂商装 `intel-ucode` 或 `amd-ucode`。

### 4. chroot 内配置

```sh
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
hwclock --systohc

sed -i 's/^#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
locale-gen
echo 'LANG=en_US.UTF-8' > /etc/locale.conf

echo 'arch' > /etc/hostname
passwd
useradd -m -G wheel -s /bin/bash robin
passwd robin
EDITOR=vim visudo               # 取消 %wheel ALL=(ALL:ALL) ALL 的注释
```

注意 `visudo` 是命令，不是文件：`vim visudo` 只会打开一个名为 `visudo` 的普通文件，改它不会生效。

### 5. 引导器与网络

```sh
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg

systemctl enable NetworkManager
mkinitcpio -P                   # 生成 initramfs；内核/微码/加密配置变化后都要重新生成
exit
umount -R /mnt
reboot
```

## Desktop and Wayland

Arch 不预装桌面。装完基础系统后，按需安装：

```shell
sudo pacman -S hyprland kitty               # 极简 Wayland 组合
sudo pacman -S pipewire pipewire-pulse wireplumber   # 音频
sudo pacman -S ttf-dejavu noto-fonts noto-fonts-cjk   # 字体
```

显示管理器（GDM/SDDM）与桌面环境（GNOME/KDE）由用户自行组合；装完先确认 `graphical.target`、会话文件和显卡驱动，再启用显示管理器。想跳过手工拼桌面，直接用 Arch 派生发行版 [Omarchy](/docs/CS/OS/Linux/Distribution/Omarchy.md) 也可以。

## Maintenance and Rollback

Arch 的维护重点是“小步更新 + 可回退”：

- **升级前**：看 archlinux.org/news；数据库/内核/显卡驱动大版本更新前做快照；
- **配置变更**：升级可能生成 `.pacnew` / `.pacsave`，用 `pacdiff` 合并；长期忽略会让配置与新默认行为脱节；
- **孤儿清理**：`pacman -Qdtq` 查，确认后 `pacman -Rns` 删除；
- **日志与缓存**：`journalctl --disk-usage`、`paccache -r` 管理体积；不要直接清空 `/var/cache/pacman/pkg` 中所有版本，保留当前与上一版便于降级；
- **降级**：包仍在缓存时 `pacman -U /var/cache/pacman/pkg/<old>.pkg.tar.zst`；已清理则从 Arch Linux Archive 取回旧包；
- **快照**：Btrfs + Snapper 可在升级前打快照；快照不是备份，`/home` 与数据盘仍要单独备份。

## Troubleshooting

```shell
# pacman 被锁 / 数据库损坏
fuser /var/lib/pacman/db.lck      # 先确认是否还有 pacman 在跑
sudo pacman -Dk                   # 检查本地数据库一致性

# 签名/密钥错误（常见于长时间未升级）
sudo pacman -Sy --needed archlinux-keyring
sudo pacman -Su

# 升级后某命令找不到或共享库缺失
pacman -Qo <文件>                  # 是否被包接管
pacman -Qkk <包>                   # 校验文件完整性
ldd <二进制> | grep 'not found'

# 部分升级出错后的补救
# 不要在 -Sy 之后单独升级出问题的库；先做完整 -Syu，再排查
```

## Links

- [发行版知识地图](/docs/CS/OS/Linux/Distribution/README.md)
- [Omarchy](/docs/CS/OS/Linux/Distribution/Omarchy.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)
- [systemd](/docs/CS/OS/Linux/Tools/systemd.md)
- [Nix](/docs/CS/OS/Linux/Tools/Nix.md)

## References

1. [Arch Linux 官网](https://archlinux.org/)
2. [Installation guide (Arch Wiki)](https://wiki.archlinux.org/title/Installation_guide)
3. [pacman (Arch Wiki)](https://wiki.archlinux.org/title/Pacman)
4. [System maintenance (Arch Wiki)](https://wiki.archlinux.org/title/System_maintenance)
5. [Arch Linux Release Engineering](https://archlinux.org/releng/)
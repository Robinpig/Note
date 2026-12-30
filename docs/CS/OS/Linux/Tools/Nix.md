## Introduction

版本基线 **v7.2.7**。

Nix 是一个**函数式、声明式、可复现**的包管理器。它把"软件包如何构建"建模为纯函数：输入（源码、依赖、构建脚本、编译器版本）相同，输出（构建产物）必然相同。与 `apt`/`dnf`/`pacman` 等命令式包管理器（现场修改全局 `/usr`）不同，Nix 把一切装进内容寻址的 `/nix/store`，并让**每个包只引用它依赖的确切路径**。

核心特性：

- **内容寻址 store**：`/nix/store/<hash>-<name>-<version>`，哈希由所有依赖与构建参数算出，哈希相同即内容相同；
- **依赖隔离**：每个包的依赖各自独立存放，升级库不会破坏依赖旧版的程序，从根上消除"DLL 地狱"；
- **可复现构建**：同一份描述在任何机器、任何时间构建结果一致；
- **事务式**：安装 / 升级先写新路径再切换符号链接（用户 profile / 系统 `current-system`），失败可整体回退；
- **多用户共享**：同一台机器上所有用户共享 `/nix/store`，靠 `nix-daemon` 统一派发构建与权限。

对 Linux 使用者来说，它既是包管理器，也是**开发环境与系统配置的声明式方案**：Flake 锁版本、devShell 复现工具链、NixOS 描述整机。代价是学习曲线与磁盘占用，理解 store / derivation / profile / GC 这几个概念后，多数困惑会消失。

<div style="text-align: center;">

![Nix：内容寻址 store 与可复现构建](../img/linux-nix.svg)

</div>

<p style="text-align: center;">图 1. Nix：内容寻址 store 与可复现构建：左侧是 store 与 derivation，中间是 profile、GC 与二进制缓存，右侧是 Flakes/开发环境/系统配置，底部是常见易错点。</p>

## Store and Derivations

`/nix/store` 是一个**只读、哈希命名**的目录，所有软件（包括编译器、库、配置文件、系统代际）都落在这里：

```shell
ls /nix/store/ | head
# 9a3...-coreutils-9.5         —— 哈希前缀 + 名字 + 版本
# 0d4...-glibc-2.40-66         —— 同一个包不同输入 = 不同路径
```

- **Store path**：由输入计算的哈希前缀（默认是截断的 SHA-256 base32）与名字组成；写入后权限为只读，构建产物不可变；
- **Derivation（`.drv`）**：构建的"菜谱"，记录输入源码、依赖 store path、`builder`、`args`、环境变量、输出路径。`nix derivation show`（旧 `nix show-derivation`）可以把它打印出来；
- **Sandbox**：构建默认在隔离环境里执行（Linux 用 user namespace/bubblewrap 或 chroot），**无网络、只见声明的输入**，保证"输入相同则输出相同"，并防止构建过程读取宿主污染结果；
- **多用户**：非 root 用户通过 `nix-daemon`（unix socket）提交构建；daemon 以 `nixbld*` 组用户身份执行构建，产物归 root 所有但全局可读，因此所有用户共享同一 store；
- **引用（references）**：store 路径内部会引用其它 store 路径（如 `glibc` 的绝对路径）。GC 正是沿着这些引用判断"活不活"，而不是看包名。

> 背景：输入寻址（input-addressed）是默认方式；实验性的 content-addressed derivation（`--ca-derivations`）让哈希直接由输出内容决定，可在源码仅改注释时避免级联重建。日常使用不必关心，但看到"改了源码 hash 变了整条依赖链重建"就是输入寻址的代价。

## Profiles, Generations and GC

**Profile** 是一组指向 store path 的符号链接，代表"当前使用的那套环境"：

```shell
readlink -f ~/.nix-profile            # 用户 profile 当前代际
ls -l /nix/var/nix/profiles/          # 每个 profile 的历史代际
nix profile install nixpkgs#ripgrep   # 新式命令，写入 ~/.nix-profile
nix-env -iA nixpkgs.vim               # 旧式命令，仍广泛存在
```

每次安装/升级/切换会生成新代际（generation），旧代际仍指向旧 store 路径，所以可以回滚（`nix profile rollback`、`nix-env --rollback`）。NixOS 上系统 profile 是 `/run/current-system`，回滚用 `nixos-rebuild switch --rollback`。

**垃圾回收**只回收"没有任何 GC root 引用"的 store 路径。root 包括：profile 的当前与历史代际、正在运行的进程的映射、systemd unit 里引用的路径、`nix develop` 生成的 `.gc-root`、`/proc` 中打开的文件等。常用操作：

```shell
nix-collect-garbage --dry-run   # 干跑，看能删多少
nix-collect-garbage -d          # 删除旧代际再回收
nix store gc                    # 等价于回收未被引用的路径
nix store optimise              # 硬链接去重重复文件，省磁盘
```

**Binary cache（substituter）**：如果构建产物已有别人建好并上传的缓存，Nix 直接下载而不本地构建。默认 `https://cache.nixos.org`，由官方签名；`nix.conf` 里可加自建缓存：

```conf
substituters = https://cache.nixos.org https://cache.example.com
trusted-public-keys = cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY= cache.example.com-1:...
```

自建缓存（`nix copy --to s3://bucket`、`nix-serve`、Attic）是内网/离线环境落地的关键：没有缓存时每台机器都要从源码重编整套工具链。

## Flakes and Development Environments

Flake 把"输入版本 + 输出构建"用一份 `flake.nix` 固定下来，并用 `flake.lock` 锁定每个输入的确切 revision 与 narHash，成为现代 Nix 的推荐入口：

```nix
# flake.nix（节选）
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";
  outputs = { self, nixpkgs }:
    let pkgs = nixpkgs.legacyPackages.x86_64-linux; in {
      packages.default = pkgs.hello;
      devShells.default = pkgs.mkShell {
        packages = [ pkgs.go pkgs.gopls pkgs.jq ];
      };
    };
}
```

```shell
nix build .#default              # 构建，结果链接到 ./result
nix run nixpkgs#htop             # 临时运行，不安装
nix shell nixpkgs#jq -c jq --version   # 临时把包加入 PATH
nix develop                      # 进入 devShell，代替 venv/asdf
nix flake update                 # 更新 flake.lock 中所有输入
```

开发环境的典型用法：仓库里放 `flake.nix` + `flake.lock`，CI 与开发者执行 `nix develop` 得到完全一致的编译器、linter、脚本版本；产物用 `nix build` 后是 store 里的只读路径，天然可做内容寻址缓存。需要多语言时 `mkShell` 里组合 `pkgs.python3.withPackages`、`pkgs.nodejs` 等即可。

## NixOS and home-manager

- **[NixOS](/docs/CS/OS/Linux/Distribution/NixOS.md)**：整机（内核、systemd 服务、用户、防火墙、软件包）都由 `configuration.nix` 声明，`nixos-rebuild switch` 构建新系统代际并切换 `/run/current-system`；启动项里保留旧代际，可回滚。配置即代码、可 diff、可复用模块。
- **home-manager**：把用户级配置（包、shell、编辑器、dotfiles）也写成 Nix 表达式，与系统配置同源、可版本化、可在任意 Linux/macOS 上单独使用：

```nix
# home.nix（节选）
{ pkgs, ... }: {
  home.packages = [ pkgs.git pkgs.neovim ];
  programs.zsh.enable = true;
}
```

- **Runtime platform**：Nix 不绑定 NixOS——可在 Ubuntu/Fedora/Rocky 乃至 macOS 上安装（多用户安装会创建 `/nix`、daemon 与 `nixbld` 组），用于可复现开发环境、CI 依赖与缓存；真正的"整系统声明式"才由 NixOS 在它之上实现。与[容器](/docs/CS/Container/Container.md)互补：Nix 管包/配置层的确定性，容器管进程与隔离，两者组合能做出极简可复现镜像。

## Troubleshooting and Caveats

| 现象 | 原因 | 处置 |
| :-- | :-- | :-- |
| 磁盘被 `/nix/store` 撑满 | 旧代际、旧 GC root、构建缓存未清理 | `nix-collect-garbage -d`、`nix store gc --dry-run`、`nix store optimise` |
| `hash mismatch` / 下载 403 | substituter 缺该路径或签名不受信、`flake.lock` 过期 | 检查 `nix.conf` 的 `substituters`/`trusted-public-keys`，`nix flake update` |
| 构建里 `curl` 失败 | sandbox 无网络 | 在 derivation 里用 `fetchurl`/`fetchgit` 固定源码与 hash，不在 builder 中联网 |
| 手改 store 文件后报错 | store 只读且内容与哈希绑定 | 不要手改 `/nix/store`；改用 overlay 或新 derivation |
| `experimental-features` 报错 | 未启用 flakes / nix-command | `nix.conf` 加 `experimental-features = nix-command flakes` |
| 权限错误、多用户不可用 | daemon 未运行或用户不在可信组 | `systemctl status nix-daemon`，检查 `trusted-users` 配置 |
| macOS 上构建 Linux 包失败 | 平台不匹配 | 用 `nix build .#packages.x86_64-linux.xxx` 配合远程 builder 或 Linux 机器 |

## Links

- [NixOS](/docs/CS/OS/Linux/Distribution/NixOS.md)
- [Tools](/docs/CS/OS/Linux/Tools/README.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [Nix 手册](https://nixos.org/manual/nix/stable/)
2. [NixOS 官网](https://nixos.org/)
3. [Nix Pills（深入 derivation 与 store）](https://nixos.org/guides/nix-pills/)
## Introduction

版本基线 **v7.2.7**。

VNC（Virtual Network Computing）是一套**远程桌面协议 + 服务端/客户端实现**：服务端维护一块帧缓冲（当前屏幕的像素），客户端通过 RFB 协议订阅"哪些矩形区域脏了"，服务端只把变化区域按选定编码压缩后发过去，客户端解码画到本地窗口；反向的键盘鼠标事件由客户端发给服务端注入。它和 RDP 的差别是：RFB 协议极简（不绑定 Windows 会话模型、不做应用级重定向），传输的就是像素和输入事件，因此跨平台、实现轻，但带宽与延迟高度依赖编码选择与网络质量。

Linux 上要分清三个层次：**谁提供帧缓冲**（Xvnc / x11vnc / wayvnc）、**谁负责会话**（display、window manager、desktop environment、dbus）、**谁保护传输**（VNC Auth / VeNCrypt TLS / SSH 隧道）。绝大多数"连上去黑屏/闪退/被扫描"的问题，都出在这三层没对齐。

<div style="text-align: center;">

![VNC 远程桌面：RFB 协议与 Linux 服务端架构](../img/linux-vnc.svg)

</div>

<p style="text-align: center;">图 1. VNC 远程桌面：RFB 协议与 Linux 服务端架构：左侧是握手与消息格式，中间是编码取舍，右侧是 Linux 侧三种服务端形态；底部列出安全与排障要点。</p>

## RFB Protocol Walkthrough

RFB 是典型的一次握手 + 长连接消息循环（规范见 RFC 6143）。连接以 TCP 建立，默认端口 `5900 + display`（`:0` 为 5900、`:1` 为 5901）。

1. **协议版本**：服务端先发 `RFB 003.008\n` 之类的版本串，客户端回一个不高于自己的版本；3.3 与 3.7/3.8 的后续握手结构不同（3.3 由服务端直接指定安全类型，3.7+ 列表协商）。
2. **安全类型协商**：服务端列出支持的 Security Types，客户端选一种。常见的有：
   - `None`（1）：无认证，仅适合 SSH 隧道或隔离网；
   - `VNC Auth`（2）：8 字节随机挑战，客户端用密码（截断/补齐到 8 字节）做 DES 加密后回传，服务端比对——这就是常被诟病的老式口令认证，DES 与 8 字节上限都不适合暴露公网；
   - `VeNCrypt`（TLS 扩展）：先做 TLS 握手校验证书，再在 TLS 内选择子类型（可叠加用户名密码或 VNC Auth），现代客户端/服务端优先用它；
   - `Tight` 等扩展提供更细的认证与压缩协商。
3. **ClientInit**：客户端发 1 字节 `shared` 标志，决定"允许与其他客户端共享同一桌面"还是"独占（把已有连接踢掉，部分服务端支持）"。
4. **ServerInit**：服务端返回帧缓冲宽高、名字以及**像素格式**（bpp、色深、红绿蓝位移、字节序）。客户端可随后发 `SetPixelFormat` 改成自己渲染最顺手的格式（例如统一转 32bpp），服务端从此按新格式编码。
5. **消息循环**：客户端主要发这几类：
   - `SetEncodings`：声明自己支持的编码列表（按偏好排序）；
   - `FramebufferUpdateRequest`：请求某块区域，带 `incremental` 标志——非增量要求全量重绘（首次连接/窗口暴露/重绘），增量表示"有变化再发"；
   - `KeyEvent` / `PointerEvent`：键值（X11 keysym）与指针位置/按键；
   - `ClientCutText`：本机剪贴板文本发给远端。
6. **FramebufferUpdate**：服务端把脏区域切成矩形，每个矩形带编码类型与数据；客户端解码后放入本地帧缓冲并刷新。请求是"拉"模型：客户端没请求的区域服务端不会主动推（除非扩展支持），所以高延迟链路上要调大请求节奏避免"请求-等待"往返叠加。

## Encodings: Bandwidth vs CPU

同一张桌面可以按编码剧烈改变流量与延迟，理解每种编码的取舍比记命令更有用：

| 编码 | 思路 | 适合 | 代价 |
| :-- | :-- | :-- | :-- |
| Raw | 直接发未压缩像素 | 局域网、调试 | 流量 = 宽×高×字节数，广域网不可用 |
| CopyRect | 只发"从客户端某区域复制到另一区域" | 滚动、窗口拖动 | 依赖客户端保留未变的帧缓冲 |
| RRE | 把矩形切成若干纯色子矩形 + 像素 | 纯色 UI | 复杂纹理下反而不省 |
| Hextile | 16×16 瓦片，每片选纯色/前景背景/原始 | 通用、低 CPU | 压缩率一般 |
| ZRLE | 瓦片游程编码 + zlib | 广域网通用 | 两端 CPU 略高 |
| Tight / TightPNG | 按区域内容在 zlib/JPEG/调色板间切换 | 混合内容（文字+图片） | 实现复杂，JPEG 会让文字发虚 |
| JPEG / H.264 | 有损/视频帧间编码扩展 | 高动态桌面、视频播放 | 文字锐度下降，需要足够带宽与解码能力 |

实践策略：

- **局域网/低延迟优先**：Tight 或 Raw + 低压缩等级，减少两端 CPU 带来的输入延迟。
- **广域网/带宽优先**：ZRLE 或 Tight 高压缩等级，配合 `-depth 16` 降色深（带宽约减半）。
- **编码是协商出来的**：客户端在 `SetEncodings` 里给出一串支持项，服务端对每个矩形挑其一；所以"某编码不生效"通常是客户端没声明或服务端不支持，抓包/日志里能看到实际使用的编码。
- 有损编码（JPEG/H.264）适合看视频/图形，**不适合终端与代码**，文字边缘的振铃会让人眼疲劳。

## Linux Server Side

X11 时代的 X 协议本身就可远程（`DISPLAY=host:1`），VNC 在 Linux 上衍生出两种截然不同的用法。

### Xvnc / TigerVNC：自带虚拟显示

`Xvnc` 是一个**同时充当 X server 和 VNC server** 的程序：它创建一块不与物理显卡绑定的虚拟帧缓冲，作为某个 display（如 `:1`）的 X server，再通过 RFB 把这块帧缓冲暴露出去。启动时它并不会自动跑桌面，而是执行 `~/.vnc/xstartup` 来拉起窗口管理器与桌面环境：

```shell
# ~/.vnc/xstartup（必须可执行）
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec dbus-run-session startxfce4
```

要点：

- `xstartup` **必须有可执行权限**（`chmod +x`），否则连接后黑屏、日志里是 permission denied。
- 现代桌面环境依赖 session bus 与 `XDG_RUNTIME_DIR`，脚本里要 `exec dbus-run-session ...` 或让 systemd 用户会话提供总线，否则设置面板、通知、输入法会异常。
- GNOME 这类依赖合成与系统服务的桌面在无头 VNC 里需要 `gnome-session --session=gnome-flashback-metacity --disable-acceleration-check` 这类兼容会话（并设置 `XDG_CURRENT_DESKTOP=GNOME-Flashback:GNOME`），不如直接上轻量 WM 省心。
- 常用选项：`-geometry 1920x1080`、`-depth 24`、`-localhost yes`、`-rfbauth ~/.vnc/passwd`、`-SecurityTypes VeNCrypt,TLSVnc`。密码文件用 `vncpasswd` 生成（`~/.vnc/passwd`，权限 600）。

```shell
# 常见安装与启动（TigerVNC standalone server）
sudo apt install tigervnc-standalone-server tigervnc-common
vncpasswd
tigervncserver :1 -geometry 1920x1080 -depth 24 -localhost yes
# 或指定自定义启动脚本，只起一个桌面会话
tigervncserver :1 -xstartup /usr/bin/gnome-session -localhost yes
```

发行版常提供 systemd 模板（如 `vncserver@.service` 或 `xvnc@:1.service`），本质就是带参数调用 `Xvnc` 并管理进程；用 `systemctl --user status` / `journalctl --user -u ...` 看日志比手工在终端里跑更可靠。

### x11vnc：附着到已有 X 显示

`x11vnc -display :0 -localhost` 不创建虚拟显示，而是**抓取现有 X server 的帧缓冲并注入输入**，用于"人已经在物理屏/本地登录，想远程看一眼"的场景。它依赖 X11 的 `XDamage`/`MIT-SHM` 等扩展，所以：

- 只能用于 X11 会话，**Wayland 下抓不到屏幕**（Wayland 合成器不允许客户端读别人窗口）；
- 需要能访问该 display 的 `XAUTHORITY`（以同一用户或正确授权运行）；
- 物理屏锁屏后抓到的是锁屏画面，要解锁仍需在该会话内操作。

### Wayland 与新方案

Wayland 架构下由**合成器**独占输入与输出，远程桌面必须由合成器自身或专门的 portal 实现：

- `wayvnc`：面向 wlroots 系合成器（Sway/Hyprland 等），通过 screencopy/virtual-pointer 协议抓帧与注入；
- `gnome-remote-desktop`：GNOME 内置，同时提供 VNC 与 RDP，由 GNOME 设置→共享启用，认证走系统账户；
- KDE 的 `krfb`（X11/Wayland 均有支持）。

选型一句话：**要独立会话（无物理屏、多人各自桌面）用 Xvnc；要看已有 X11 屏用 x11vnc；Wayland 必须用对应合成器的方案**。

## Security: Never Expose 5900 Directly

VNC 的默认姿态非常不安全，上线前务必处理：

1. **监听地址最小化**：`Xvnc -localhost yes` 或 `x11vnc -localhost`，只绑 `127.0.0.1`；
2. **用 SSH 隧道**：`ssh -L 5901:127.0.0.1:5901 user@host` 后本机客户端连 `localhost:5901`，认证与加密交给 SSH；
3. **或者上 TLS**：服务端启用 `VeNCrypt`/`TLSVnc`（配证书），客户端要求校验证书；纯 `VNC Auth` 的 DES 挑战不应直接过公网，并且 VNC 密码常被截断为 8 字符、强度有限；
4. **防火墙/安全组**：绝不把 5900-5910 对 0.0.0.0/0 放开；即使临时开放也要限源 IP 并设强口令；
5. **会话锁屏**：共享物理屏（x11vnc）时，远程断开不等于锁屏，要配合桌面锁屏策略；
6. 多用户机器上每个用户的 VNC 进程应以该用户身份运行，密码文件权限 600，避免 display 号被他人复用。

## Troubleshooting Playbook

排障顺序固定为：**端口在不在 → 握手到哪一步 → 会话起没起 → 渲染/带宽**。

```shell
# 1. 谁在监听、哪个进程
ss -lntp | grep -E '590[0-9]'

# 2. 看服务端日志（Xvnc 默认在 ~/.vnc/*.log，systemd 用 journalctl）
journalctl --user -u xvnc@:1 -n 100 --no-pager
tail -f ~/.vnc/*.log

# 3. 连上后黑屏：确认 xstartup 可执行且真的跑起了 WM
ls -l ~/.vnc/xstartup
ps -u "$USER" -o pid,cmd | grep -E 'Xvnc|xfce|openbox|gnome'

# 4. 认证失败：确认密码文件由 vncpasswd 生成、权限 600、SecurityTypes 与客户端匹配
# 5. 只在本机测协议：vncviewer -SecurityTypes NONE 127.0.0.1:5901（仅调试）
```

| 症状 | 常见原因 | 处置 |
| :-- | :-- | :-- |
| 连接被拒 | 没监听；只监听 127.0.0.1 却连了公网地址；防火墙/安全组 | `ss -lntp`、检查 `-localhost` 与安全组；改用 SSH 隧道 |
| 连上后立即断开 | 认证失败（密码错/长度被截断）、SecurityTypes 不匹配 | 重设 `vncpasswd`，核对两端安全类型，看服务端日志 |
| 连上黑屏/灰屏 | `xstartup` 无执行权限、没启动 WM、缺 dbus/XDG_RUNTIME_DIR | `chmod +x`、补 `dbus-run-session`、看 `~/.vnc/*.log` |
| 桌面出来了但窗口不刷新 | 合成器/驱动不支持、编码不兼容 | 换客户端编码（关 H.264/ZRLE 试 Tight/Raw）、降色深 |
| 输入法/设置打不开 | 桌面组件连不上 session bus | 用 `dbus-run-session` 启动会话，检查 `DBUS_SESSION_BUS_ADDRESS` |
| 卡顿、输入延迟大 | 广域网用了 Raw/低压缩或高色深，CPU 抢占 | 换 ZRLE/Tight、`-depth 16`、关壁纸动画；确认链路丢包/MTU |
| Wayland 黑屏 | 用了 x11vnc 抓 Wayland 合成器 | 改用 wayvnc / gnome-remote-desktop |
| 多客户端互相踢 | `shared=0` 或服务端配置独占 | 客户端勾"共享"，或配置允许共享连接 |

与其它远程方案的比较：RDP（GNOME 的 `gnome-remote-desktop`、`xrdp`）在 Windows 生态里体验更完整、支持剪贴板/音频/驱动重定向；VNC 胜在协议简单、跨平台、Linux 上几乎任何景象都能找到服务端。需要浏览器直连时可在服务端前面加 `noVNC`/`websockify`（RFB 转 WebSocket），这条链路同样应放在 TLS 反向代理之后。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [Tools](/docs/CS/OS/Linux/Tools/README.md)
- [systemd](/docs/CS/OS/Linux/Tools/systemd.md)
- [shell](/docs/CS/OS/Linux/Tools/shell.md)
- [network](/docs/CS/OS/Linux/Tools/network.md)

## References

- [RFC 6143: The Remote Framebuffer Protocol](https://datatracker.ietf.org/doc/html/rfc6143)
- [TigerVNC 文档](https://tigervnc.org/)
- [x11vnc 手册](https://github.com/LibVNC/x11vnc)
- [wayvnc 仓库](https://github.com/any1/wayvnc)
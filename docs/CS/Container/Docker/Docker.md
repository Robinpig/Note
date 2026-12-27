> [!IMPORTANT]
> 基线：Docker Engine **29**（29.10.2）；BuildKit **v0.35.2**；containerd **v2.4.2**；OCI image-spec v1.1.1 / runtime-spec v1.3.0 / distribution-spec v1.1.1。

## Introduction

在 Docker 出现之前，Cloud Foundry 这类 PaaS 项目最核心的组件就是一套应用的打包和分发机制。Docker 项目与 Cloud Foundry 的容器在大部分功能和实现原理上其实是一样的，差别在于**打包的粒度**。

使用 PaaS，用户必须为每种语言、每种框架、甚至每个版本的应用维护一个打好的包，这个打包过程没有任何章法可循。更麻烦的是，明明在本地运行得好好的应用，需要做大量修改和配置才能在 PaaS 里跑起来，而这些修改基本只能靠试错去"摸清脾气"。

Docker 带来的"降维打击"，是提供了一种**直接打包整个操作系统**的机制：应用运行所需的 rootfs 全部封进镜像，从而保证本地环境与云端环境的高度一致，消除了两头试错的成本。

> 2013 年 3 月 15 日 PyCon，Solomon Hykes 的演讲 [The future of Linux Containers](https://www.youtube.com/watch?v=wW9CAH9nSLs) 通常被视为这条路的起点。

**Container images** become containers at runtime：镜像在运行于 Docker Engine 之上时才变成容器。容器把软件与环境隔离，使它无视开发、预发、生产之间的差异，始终保持一致。

Docker 容器的三个卖点：

- **Standard**：Docker 定义了容器的事实标准，镜像可以到处移植
- **Lightweight**：容器共享宿主机内核，不需要每个应用带一个 OS，服务器利用率更高
- **Secure**：容器内的应用被隔离，Docker 提供行业里较强的默认隔离能力（注意：隔离不等于安全沙箱，见 [Docker 安全](/docs/CS/Container/Docker/security.md)）

> 日常使用 Docker 有两个入口：**Docker Desktop** 和 **Docker Engine**
>
> - Docker Desktop 面向开发机，Mac / Windows 一键安装、自带虚拟机与 GUI，底层仍是 Linux 的 dockerd
> - Docker Engine 面向 Linux 服务器，纯命令行，可加集群与商业支持

### Moby

Moby is an open framework created by Docker to assemble specialized container systems without reinventing the wheel. It provides a "lego set" of dozens of standard components and a framework for assembling them into custom platforms.

> [A new upstream project to break up Docker into independent components](https://github.com/moby/moby/pull/32691)

`moby/moby` 是 Engine 的上游仓库，Docker 公司发行的 Docker Engine 就是它加上品牌、打包与支持服务的产物。日常说的"Docker 源码"基本就是 Moby。

### Ecosystem Versions

容器生态是多个独立项目拼起来的，版本号互不绑定。写笔记时按下面的分工理解：

| 组件 | 角色 | 当前线（2026-12 核实） |
| :-- | :-- | :-- |
| Docker Engine | CLI + daemon，用户直接打交道的那层 | 29.x（29.0.0 于 2025-11-10，最新 29.10.2 于 2026-12-10） |
| containerd | 高级运行时：镜像/内容/快照/生命周期 | 2.3 为 LTS（2026-04-30，支持至 2028-04-30），2.4 为最新特性线 |
| runc | 低级运行时：真正创建容器进程 | 1.5 系列（1.5.0 于 2026-06-19），实现 OCI Runtime Spec v1.3.0 |
| BuildKit | 构建引擎 | 上游 v0.35.2（2026-12）；随 Engine 29 的 patch 递增：29.7.2 → v0.32.2、29.9.0 → v0.34.0、29.9.3 → v0.34.2、29.10.2 → v0.35.2 |
| Docker Compose | 多容器编排 CLI | v2 插件（`docker compose`），v5 线（最新 5.6.0 于 2026-10-02）；v1（Python）已 EOL |

Engine 29 是一次"打地基"的发布，几个影响日常运维的变化：

- **containerd image store 成为新装默认**，老的 graph driver（storage driver）转为 deprecated，未来版本会移除；
- 最小 API 版本提升到 1.44（对应 Moby v25），老客户端会被拒绝；
- cgroup v1 支持进入 deprecated（延续支持到 2029-05）；
- Docker Content Trust（`DOCKER_CONTENT_TRUST`）已从 CLI 移除，签名改用 cosign 之类的外部工具；
- nftables 防火墙后端为实验特性；29.7.0 起提供实验性的 embedded containerd（把 containerd 跑进 daemon 进程）。

## Mental Model

Docker 里没有太多概念：**不可变的镜像、有状态的容器、一直在的守护进程**。所有命令做的都是让 daemon 在"内容（镜像/卷）"和"进程（容器）"之间搬运，外加一层客户端把意图翻译成 REST 请求。

| 层 | 回答什么 | 代表对象 | 坏了先看 | 深挖 |
| :-- | :-- | :-- | :-- | :-- |
| 客户端层 | 意图怎么变成 API 请求 | `docker` CLI、compose、buildx 插件 | 连不上 daemon、context 指错 | [Docker CLI](/docs/CS/Container/Docker/cli.md) |
| daemon 对象层 | 期望状态与配置放哪 | container / image / volume / network | `docker inspect`、daemon 日志 | [运行时](/docs/CS/Container/Docker/runtime.md)、[网络](/docs/CS/Container/Docker/net.md)、[存储](/docs/CS/Container/Docker/storage.md) |
| 运行时执行层 | rootfs 怎么被起成进程 | containerd、shim、runc | shim/runc 状态、OCI spec | [Docker 运行时](/docs/CS/Container/Docker/runtime.md) |
| 内容与镜像层 | 镜像从哪来、层怎么复用 | manifest / config / layer、registry | digest 对不上、pull 失败 | [镜像](/docs/CS/Container/Docker/image.md)、[BuildKit](/docs/CS/Container/Docker/buildkit.md)、[Registry](/docs/CS/Container/Docker/registry.md) |

![Docker 架构：客户端、守护进程与运行时分层](img/docker-architecture.svg)

<p style="text-align: center;">图 1. 从左到右：CLI 只发请求 → dockerd 管对象与 API → containerd/shim/runc 真正起进程 → Registry 与本地存储提供镜像和数据。</p>

怎么读这张图：**请求从上往下**（CLI → dockerd → containerd → shim → runc），**镜像从右往左**（registry 按层下载，digest 校验后进本地内容存储）。每条命令只触达其中一段：`pull` 停在内容层，`run` 一路到底，`exec` 进的是 shim 正在管的那个已存在任务。排障时方向反过来，从最外层症状往内收：

| 症状 | 先定位哪一层 | 入口 |
| :-- | :-- | :-- |
| `Cannot connect to the Docker daemon` | 客户端层：socket、`DOCKER_HOST`、context | [CLI](/docs/CS/Container/Docker/cli.md) |
| 容器在跑但外部访问不到 | daemon 对象层：端口发布、网络模式、DNS | [网络](/docs/CS/Container/Docker/net.md) |
| 退出码 137 / 被 OOMKill | 运行时执行层与内核限额 | [性能](/docs/CS/Container/Docker/performance.md)、[生命周期](/docs/CS/Container/Docker/lifecycle.md) |
| pull 慢、镜像 digest 不符 | 内容与镜像层 | [镜像](/docs/CS/Container/Docker/image.md)、[Registry](/docs/CS/Container/Docker/registry.md) |

内核层的隔离与限额（namespace / cgroup）不在 Docker 这一层实现，Docker 只是调用方，见 [容器化枢纽页](/docs/CS/Container/Container.md) 的 Core Mechanism 与 Under the Hood 一节。

## Architecture

Docker uses a client-server architecture. The Docker client talks to the Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers. The client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. They communicate using a REST API, over UNIX sockets or a network interface.

- **Docker client**：`docker` CLI（以及 `docker compose`、buildx 等插件），只做参数解析与 HTTP 调用
- **Docker daemon**（dockerd）：接收 API 请求，管镜像、容器、网络、卷；对象元数据落本地，daemon 重启不丢对象
- **Registry**：镜像仓库，按 OCI Distribution Spec 提供 HTTP API
- **Image store**：镜像与层的本地存储（Engine 29 起新装默认 containerd image store；老模式是 graphdriver overlay2）
- **Driver**：image store / graphdriver、network driver（libnetwork）、logging driver 等可插拔实现
- **containerd / shim / runc**：daemon 之下真正执行的一层；dockerd 调 [containerd](/docs/CS/Container/k8s/containerd.md)，containerd 拉起 shim，再由 shim fork/exec 一次性的 runc
- **Container**：最终那个被隔离的进程，宿主上是一个普通进程 + namespace 成员身份 + cgroup 归属

完整分层与启动时序见 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)。

## Under the Hood

Docker 底层技术主要包括 Namespaces、Cgroups 和 rootfs，三者都是内核机制，Docker 只是把它们组装起来：

| 机制 | 作用 | 内核笔记 |
| :-- | :-- | :-- |
| Namespace | 访问隔离：PID/NET/MNT/IPC/UTS/USER 等视图隔离 | [namespace](/docs/CS/OS/Linux/namespace.md?id=how-containers-use-namespace) |
| Cgroups | 资源限额：CPU/MEM/IO 配额与记账 | [cgroup](/docs/CS/OS/Linux/cgroup.md?id=how-cpu-limit-reaches-the-scheduler) |
| rootfs（overlayfs） | 文件系统隔离与分层镜像 | [LXC](/docs/CS/OS/Linux/LXC.md)（clone + pivot_root 伪代码） |

Docker builds containers using 10 major system features：

- PID namespace — 进程标识符与能力
- UTS namespace — 主机名与域名
- MNT namespace — 文件系统访问与结构
- IPC namespace — 共享内存通信
- NET namespace — 网络访问与结构
- USR namespace — 用户名与标识符
- `chroot` syscall — 文件系统根位置
- cgroups — 资源保护
- CAP drop — 操作系统特性限制
- Security modules — 强制访问控制（AppArmor / SELinux）

一条 `docker run` 在内核层面发生的事：`clone(CLONE_NEW*)` 创建隔离视图 → `pivot_root` 切换 rootfs → 把 PID 写入 `cgroup.procs` 纳入限额 → `exec` 入口程序。完整路径见 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)，网络的 veth/bridge/NAT 细节见 [Docker 网络](/docs/CS/Container/Docker/net.md)。

## Installing Docker

Linux 服务器装 Docker Engine，macOS / Windows 开发机装 Docker Desktop：

> IDEA 和 VS Code 的 Docker 插件非常实用，装完 Docker 后建议一并启用

<!-- tabs:start -->

##### **Ubuntu**

```shell
# 官方仓库（docker.io 是发行版打包，版本通常滞后）
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

##### **Fedora**

```shell
# Uninstall old versions
sudo dnf remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine

sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo

sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl start docker
```

##### **Mac**

ARM mac 最好使用 ARM 版本 Homebrew 来安装 Docker

```shell
brew install --cask docker
brew install docker

#rm files if has installed docker
brew uninstall  docker
brew uninstall  --cask docker
rm -rf /usr/local/bin/docker
rm -rf /usr/local/etc/bash_completion.d/docker
rm -rf /usr/local/share/zsh/site-functions/_docker
rm -rf /usr/local/share/fish/vendor_completions.d/docker.fish
```

<!-- tabs:end -->

安装后把当前用户加进 `docker` 组，避免每条命令都加 sudo；但要清楚**这等价于给了该用户 root 权限**（能通过挂载宿主机任意目录拿到宿主 root），见 [Docker 安全](/docs/CS/Container/Docker/security.md)。

```shell
sudo systemctl enable --now docker   # 启动并开机自启 dockerd
sudo usermod -aG docker ${USER}      # 加入 docker 组，重新登录后生效
```

### Registry Mirrors

国内拉 Docker Hub 常配镜像加速器，在 Docker Desktop 的 Settings → Docker Engine 或 Linux 的 `/etc/docker/daemon.json` 中写 `registry-mirrors`：

```json
{
  "registry-mirrors": [
    "https://<你的加速器地址>"
  ]
}
```

多家公共加速器（ustc、docker-cn、网易、腾讯云等）近年已陆续限流或停服，配置前先确认可用性；企业环境更稳的做法是自建 [Harbor](/docs/CS/Container/Harbor.md) 做代理缓存。改完执行 `sudo systemctl reload docker`，用 `docker info` 看 `Registry Mirrors` 是否生效。

### Exposing the Daemon (Debug Only)

Docker 默认只监听本地 unix socket；调试时有人会把它暴露成 TCP 2375 端口：

<!-- tabs:start -->

##### **Mac**

```shell
docker run -it -d --name=socat \
  -p 2375:2375 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  alpine/socat \
  TCP4-LISTEN:2375,fork,reuseaddr UNIX-CONNECT:/var/run/docker.sock
```

##### **Windows**

Windows 较为复杂，`netstat -ano | findstr :2375` 发现没有进程时见 [Port 2375 not listening](https://github.com/docker/for-win/issues/3546)：

```shell
netsh interface ipv4 show excludedportrange protocol=tcp
```

停止 winnat 服务：

```shell
net stop winnat
dism.exe /Online /Disable-Feature:Microsoft-Hyper-V
```

```shell
netsh int ipv4 add excludedportrange protocol=tcp startport=2375 numberofports=1
```

reset 后重启：

```shell
netsh int ip reset
```

<!-- tabs:end -->

> [!WARNING]
> 2375 是**无认证无加密**的明文端口，一旦监听在 `0.0.0.0` 上等于把宿主机 root 交给网络里的任何人（Docker 官方有专门的蠕虫案例）。仅在本机或隔离网络内做调试用，生产环境走 2376 + TLS，或用 SSH 隧道 `docker -H ssh://user@host`。

## Subtree Guide

Docker 的分册按"一条 `docker run` 从哪来到哪去"串起来，每篇只展开自己那一段，机制细节不在本页重复。

### Where to Start: Commands and Container Objects

读 Docker 先要能把"命令行说了什么"翻译成"daemon 做了什么"。[Docker CLI](/docs/CS/Container/Docker/cli.md) 讲每个子命令落在哪个 API、`inspect` 模板与排障主线；它产出的容器对象不是凭空出现的，而是由 [Docker 镜像](/docs/CS/Container/Docker/image.md) 的 manifest/config/layer 经 [Docker 存储](/docs/CS/Container/Docker/storage.md) 解到本地快照后，由 [Docker 运行时](/docs/CS/Container/Docker/runtime.md) 交给 containerd、shim 与 runc 变成进程。这四篇构成主干：命令 → 镜像 → 落盘 → 起进程。

### Interface Layer: Engine API and Plugins

CLI 发出的请求进入 daemon 后的第一站是接口层。[Docker Engine API](/docs/CS/Container/Docker/api.md) 讲请求如何经路由、版本协商与中间件进入处理函数，attach/exec 如何劫持连接，events 与 stats 为何是"有界缓冲 + 按需采样"，并解释版本裁剪、老客户端被拒与反向代理下断连等现象。daemon 把内置能力之外的部分交给插件：[Docker 插件](/docs/CS/Container/Docker/plugins.md) 讲 v1/v2 的发现与握手、VolumeDriver/NetworkDriver/LogDriver 的调用契约，以及拦截每个 API 请求的授权插件与其宿主级权限模型。

### Build Chain: How Images Are Made

镜像不会凭空存在，它的上游是 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md) 的每条指令与上下文，编译成 LLB 后由 [BuildKit](/docs/CS/Container/Docker/buildkit.md) 执行（并发求解、缓存挂载、缓存导出、secret 挂载都在这里）；需要多架构或远程构建器时往上再接 [Buildx](/docs/CS/Container/Docker/buildx.md)。镜像造好要分发，于是有 [Docker Registry](/docs/CS/Container/Docker/registry.md) 讲 OCI Distribution、鉴权、GC 与加速器。构建链的每一环都直接决定拉取与构建速度，所以排在运行时之后、运行约束之前读。

### Runtime Environment: Network, Data, and Logs

进程起来之后要解决"怎么连、写哪儿、输出到哪"。[Docker 网络](/docs/CS/Container/Docker/net.md) 讲 bridge/host/container/none/overlay 与端口发布、内嵌 DNS；[Docker 存储](/docs/CS/Container/Docker/storage.md)（与起点部分互为索引）讲 volume/bind/tmpfs 与 overlay2→snapshotter 的迁移；[Docker 日志](/docs/CS/Container/Docker/logging.md) 讲两层日志模型、driver 选择与轮转。三者共同决定容器在宿主上的"落点"。

### Constraints: Security, Resources, Lifecycle

同一份镜像在不同宿主上行为不同，差别来自隔离与限额。[Docker 安全](/docs/CS/Container/Docker/security.md) 讲 capabilities、非 root、seccomp/AppArmor/SELinux、secret；[Docker 性能](/docs/CS/Container/Docker/performance.md) 讲 CPU/内存/IO 限额如何映射到 cgroup v2、OOM 与观测；[容器生命周期](/docs/CS/Container/Docker/lifecycle.md) 讲 PID 1、信号、退出码、重启策略与健康检查。把权限收得更紧是 [Docker rootless](/docs/CS/Container/Docker/rootless.md)：dockerd 本身以普通用户运行，代价是网络、端口与 cgroup 限制。

### Host Platforms: Docker Desktop and Windows Containers

到了 macOS / Windows，Docker 的边界从 namespace 换成虚拟化：[Docker Desktop 与 Windows 容器](/docs/CS/Container/Docker/desktop.md) 讲 Docker Desktop 如何把 dockerd 放进 Linux VM（WSL 2、Hyper-V、Docker VMM 三种后端，宿主 backend 进程如何转发端口与文件共享，context 如何决定连哪个 daemon），ECI 如何用 Sysbox + user namespace 包住每个容器；再讲 Windows 原生容器的 process / Hyper-V 隔离、OCI spec 的 `windows` 字段与凭据规范、HCS 的资源限制和 HNS 网络。

### Orchestration and Troubleshooting

单机多容器用 [Docker Compose](/docs/CS/Container/Docker/compose.md)（project → service → container）；跨机集群用 [Docker Swarm](/docs/CS/Container/Docker/swarm.md)（manager/worker、service/task、overlay + routing mesh），并与 [Kubernetes](/docs/CS/Container/k8s/K8s.md) 对照。出了问题先回到 [容器定位](/docs/CS/Container/locate.md) 做容器 ID ↔ 宿主 PID 的换算，再用 [Docker 工具](/docs/CS/Container/Docker/tools.md) 里的 `dive`、`skopeo`、`crane`、`trivy`、`hadolint` 等从镜像或容器反推来源。

### Looking Up: The Wider Container Map

Docker 只是 [容器化枢纽页](/docs/CS/Container/Container.md) 里的一个分支：容器运行时本身的知识在 [containerd](/docs/CS/Container/k8s/containerd.md)，隔离级别的谱系在 [沙箱运行时](/docs/CS/Container/Sandboxes.md)，镜像供应链在 [SupplyChain](/docs/CS/Container/SupplyChain.md)，无 daemon 的替代品在 [Podman](/docs/CS/Container/Podman/Podman.md)。

## Links

- [Container](/docs/CS/Container/Container.md)
- [Kubernetes](/docs/CS/Container/k8s/K8s.md)
- [containerd](/docs/CS/Container/k8s/containerd.md)
- [Podman](/docs/CS/Container/Podman/Podman.md)
- [沙箱运行时](/docs/CS/Container/Sandboxes.md)
- [容器知识地图](/docs/CS/Container/README.md)

## References

1. [Moby](https://github.com/moby/moby)
2. [Docker Engine release notes](https://docs.docker.com/engine/release-notes/)
3. [Docker Engine v29: Foundational Updates for the Future](https://www.docker.com/blog/docker-engine-v29-foundational-updates-for-the-future/)
4. [Install Docker Engine — Docker Docs](https://docs.docker.com/engine/install/)
5. [Docker Architecture — Docker Docs](https://docs.docker.com/get-started/docker-overview/)
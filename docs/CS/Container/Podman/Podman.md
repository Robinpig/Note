## Introduction

Podman（Pod Manager）是 Red Hat 主导的无守护进程容器引擎：没有 dockerd 那样的常驻进程，`podman run` 自己 fork 出容器进程后退出，容器由每容器一个的 `conmon` 托管；默认 rootless，并把 Kubernetes 的 Pod 概念做成一等公民。它和 Docker 在 OCI 镜像、runc/crun 运行时、Buildah/Skopeo 工具链上是同一套标准，差别集中在**谁常驻、谁持有 root、集群怎么接**这三件事。

> [!NOTE]
> 版本基线：**Podman v6.2.1**（podman.io/downloads；6.2 于 2026-11-11 发布，Kubeconfig 支持增强、Quadlet 新配置项、WSL 机器原生 systemd、若干安全修复）。`podman generate systemd` 已 deprecated，systemd 集成以 **Quadlet** 为准。

## Architecture: No Daemon, One conmon per Container

![Podman：没有常驻 daemon，每个容器一个 conmon](img/podman-stack.svg)

<p style="text-align: center;">图 1. 从左到右：入口（CLI / Quadlet）→ 一次性命令进程 → 每容器一个 conmon → runc/crun 与 containers/storage → Netavark 网络；中间没有 dockerd 这一层。</p>

- **一次性命令进程**：每条 `podman` 命令是一个短命进程，读 `containers.conf` 与数据库（`containers/storage` 的元数据），fork/exec 完成动作即退出。没有需要保活的 daemon，也就没有"重启 dockerd 导致所有容器停摆"的问题。
- **conmon**：每个容器一个的守护进程（注意是"每容器一个"，不是每主机一个）。它接管容器的 stdout/stderr（落盘或交给 journald）、维护 PTY、记录退出码、上报 OOM 与重启；容器主进程的父进程是 conmon，而不是某个全局 daemon。
- **runc / crun**：按 OCI runtime-spec 起进程、设 namespace 与 cgroup。crun（C 实现）更轻，在多数发行版上是 Podman 的默认运行时。
- **containers/storage**：镜像层与容器可写层；rootless 下 overlay 可能退化为 `fuse-overlayfs`（取决于内核是否允许非特权 overlay）。
- **网络**：默认 **Netavark**（配 Aardvark DNS）；rootless 时由 `pasta`（passt）或 `slirp4netns` 做用户态转发，端口转发、DNS 解析都在这层。早期基于 CNI 的路径已不是默认。
- **rootless**：靠 `/etc/subuid`、`/etc/subgid` 给普通用户分配用户/组 ID 区间，容器内 root 映射为宿主普通用户；cgroup v2 下需启用 delegate 才能管资源限额。

## Pods and Kubernetes YAML

- **Pod**：`podman pod create` 建的是和 Kubernetes 同构的 Pod（共享 network、IPC、UTS 的 infra 容器 + 若干业务容器），`podman pod ps` 查看。
- **双向转换**：`podman kube play` 直接吃 Kubernetes Pod/Deployment YAML 起容器；`podman kube generate` 把本地 Pod/容器导成 K8s YAML。这是"本地验证完再上集群"的工作流，不涉及 API Server。
- **Quadlet**：把 `.container` / `.pod` / `.volume` / `.network` / `.image` 文件放到 `/etc/containers/systemd` 或 `~/.config/containers/systemd`，由 Podman 提供的 systemd 生成器转成 unit，之后用 `systemctl --user start foo.service` 管理。它取代了已弃用的 `podman generate systemd`；6.2 又加了若干 Quadlet 配置项。
- **Podman machine**（macOS/Windows）：在虚拟机（macOS 上是 QEMU/Apple Virtualization，Windows 上用 WSL2）里跑 Linux 容器引擎，`podman machine init/start/ssh` 管理；Windows 上 6.2 起支持在 WSL 机器里用原生 systemd。桌面侧配 Podman Desktop。

```bash
# rootless 起一个 Pod，并导出成 Kubernetes YAML
podman pod create --name demo -p 8080:80
podman run -d --pod demo --name web docker.io/library/nginx:stable
podman kube generate demo -f demo.yaml
# 反向：直接把 K8s YAML 跑在本地
podman kube play demo.yaml
```

## Relation to Docker and the OCI Toolchain

| 维度 | Docker（Engine） | Podman |
| :-- | :-- | :-- |
| 常驻进程 | dockerd 常驻，客户端经 socket 通信 | 无全局 daemon；每容器一个 conmon |
| 权限面 | 默认 root daemon，`docker` 组等价 root | 默认 rootless；需要时才开 `podman.socket` |
| 构建 | 内嵌 BuildKit（`docker build`） | 交给 Buildah（`podman build` / `buildah bud`） |
| 镜像搬运 | `docker push/save` | Skopeo（`skopeo copy/inspect/delete`） |
| 编排 | Docker Compose / Swarm（已边缘化） | Pods + K8s YAML；Compose 经 `podman-compose` 或 Docker 兼容提供者 |
| 日志 | json-file 等可配 | 默认 journald（也能换） |
| 集群 | Swarm 或自建 | 本身单机；集群交给 Kubernetes |
| 桌面 | Docker Desktop | Podman Desktop + Podman machine |

兼容性要分清两层：

- **CLI 兼容**：多数 `docker` 命令有同名 `podman` 子命令；`podman system service`（别名 `podman.socket`）可以按需暴露 Docker 兼容 API，让依赖 Docker socket 的工具工作——注意一旦开了这个 socket，就又出现了一个有权限的常驻面。
- **语义不兼容**：依赖 dockerd 内部行为的东西（如某些日志驱动、构建缓存布局、Swarm）不能照搬；`--restart` 策略在 systemd 管理下与 Quadlet 的 `Restart=` 不是一回事。

## Rootless Details and Pitfalls

- **`/etc/subuid` 与 `/etc/subgid`**：没分配区间时 rootless 起不来；多用户机器上别让区间重叠。
- **端口 <1024**：rootless 下靠 `net.ipv4.ip_unprivileged_port_start` 或端口转发（pasta/rootlessport）绑定低位端口。
- **网络行为**：rootless 的 DNS 与端口转发由 pasta/slirp4netns 模拟，和 rootful 的 Netavark 路径不同；排查不通先确认 `podman info` 里的网络后端。
- **cgroup v2**：`podman info` 看 cgroup 版本与 delegate；不 delegate 时 `--memory`、`--cpus` 会静默不生效。
- **存储驱动**：overlay 不可用时退回 fuse-overlayfs，性能明显下降；镜像占空间用 `podman system df` 看，清理用 `podman system prune`。
- **systemd 用户实例**：退出登录会被回收，需要 `loginctl enable-linger`；Quadlet unit 要 `systemctl --daemon-reload` 后再 `start`。

## Reading Order

- 想先建立容器整体模型：读 [容器化枢纽页](/docs/CS/Container/Container.md) 的 Mental Model，再回来读本页的"无 daemon"设计。
- 想对比运行时与构建：读 [Docker](/docs/CS/Container/Docker/Docker.md)、[Docker 运行时](/docs/CS/Container/Docker/runtime.md)（runc/conmon 的角色）、[Docker 镜像](/docs/CS/Container/Docker/image.md)（镜像层与 OCI 布局）。
- 想用于 CI 或镜像搬运：读 [供应链安全](/docs/CS/Container/SupplyChain.md)（Skopeo/Buildah 产出的 digest 如何进入验签）与 [沙箱运行时](/docs/CS/Container/Sandboxes.md)（隔离需求升级时往哪走）。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker](/docs/CS/Container/Docker/Docker.md)
- [Docker 运行时](/docs/CS/Container/Docker/runtime.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)
- [沙箱运行时](/docs/CS/Container/Sandboxes.md)

## References

1. [Podman Documentation](https://docs.podman.io/en/latest/)
2. [Podman Downloads and Releases](https://podman.io/downloads)
3. [Podman 6.2 Released with Security Fixes, Kubernetes Improvements — Linuxiac](https://linuxiac.com/podman-6-2-released-with-security-fixes-kubernetes-improvements/)
4. [Buildah — GitHub](https://github.com/containers/buildah)
5. [Skopeo — GitHub](https://github.com/containers/skopeo)
6. [Quadlet — Podman Docs](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
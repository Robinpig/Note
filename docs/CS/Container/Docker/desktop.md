## Introduction

Docker 在 Linux 上直接由宿主内核承载容器；到了 macOS / Windows 桌面，或者 Windows 原生环境，运行边界分成两条完全不同的路线：

- **Docker Desktop**：先在宿主机上起一台托管 Linux 虚拟机，dockerd 与 containerd 都跑在 VM 里，CLI 在宿主机通过 context 连过去。隔离边界是虚拟化，不是 namespace。
- **Windows 容器**：daemon 原生运行在 Windows 上，容器由 Host Compute Service（HCS）创建，网络交给 Host Network Service（HNS）编程；隔离方式分 **process isolation**（容器共享 Windows 内核）与 **Hyper-V isolation**（每个容器一个小 utility VM、自带内核）。

这两条路线都表现为"在 Windows 上执行 `docker`"，但镜像格式、隔离原语、网络实现、限制项完全不同。本篇按 **Docker Desktop 的 VM 边界 → WSL 2 与 context → Windows 容器的隔离与 OCI spec → HNS 网络 → 生产取舍** 展开。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；Windows 专属代码取自 moby 模块快照 `v2.0.0-beta.31`（`daemon/daemon_windows.go`、`daemon/oci_windows.go`、`daemon/libnetwork/drivers/windows/`）。Docker Desktop 本身闭源，其 VMM、WSL 2 与网络行为以 2026-12 官方文档为准（Docker VMM 自 Desktop 4.86 起提供，并于 2026-12 GA）。

![Docker Desktop 与 Windows 容器：两条运行路线](img/desktop-windows.svg)

<p style="text-align: center;">图 1. 从左到右：宿主 CLI 经 context → Docker Desktop 的 Linux VM → 宿主侧转发与文件共享 → Windows 原生容器（HCS/HNS）→ HNS 网络与 windowsfilter 层；下方是三个最容易混的边界。</p>

## Docker Desktop: The Linux VM Boundary

Docker Desktop 把 Docker Engine 放进一台 Linux 虚拟机，宿主上只留 CLI、Docker Desktop 界面和后台进程：

- **CLI 与 context**：宿主机的 `docker` / `docker compose` 只是客户端，按 context 决定连哪个 daemon；Windows 上是命名管道，macOS / Linux 上是每用户 unix socket。
- **Linux VM**：里面是普通 Linux dockerd + containerd（以及可选的 Kubernetes），镜像、快照、容器可写层全在 VM 的磁盘里。
- **宿主侧 backend**：官方文档把 `com.docker.backend`（Windows 为 `com.docker.backend.exe`）描述为三合一角色——网络代理、文件服务器与控制面（API 转发、端口转发、代理配置）。Linux 桌面版没有这个进程，对应角色由 `qemu` 进程承担。

### Networking from the VM to the Host

Docker Desktop 的网络不是 Linux 上的"docker0 + iptables DNAT"，而是 **VM 内虚拟网络 + 宿主进程转发**：

- **容器出网**：容器仍接在 VM 内的 `docker0` 网桥上，经 NAT 发到虚拟网卡（常见内部地址如 `192.168.65.3`），再经共享内存通道交给宿主上的 backend 进程，由后者用普通宿主 socket 建立连接。这样不依赖宿主网卡与路由，也不会和宿主防火墙冲突；防火墙与 EDR 看到的出站流量来源是 `com.docker.backend`。
- **端口发布**：`docker run -p 8080:80` 由 backend 在宿主机监听 `8080`，收到连接后经共享内存通道转进 VM，再由 VM 内转发到容器 IP（如 `172.17.0.2:80`）。默认监听所有网卡（`0.0.0.0`），可用 `-p 127.0.0.1:8080:80` 或 Docker Desktop 网络设置收窄到 localhost；宿主防火墙同样按 backend 进程过滤。
- **文件共享**：容器读写宿主目录要经过文件共享层。用 gRPC FUSE 时由 backend 进程代劳，宿主 EDR 能看到这些访问；用 `virtiofs` 时由虚拟化框架的守护进程处理，宿主侧看不到文件访问细节；容器读自己的镜像层只发生在 VM 内，宿主完全不可见。
- **容器访问宿主**：用特殊域名 `host.docker.internal`（解析到宿主在 VM 视角的内部地址）或 `gateway.docker.internal`（VM 的网关地址），例如 `curl http://host.docker.internal:8000`。用 `--add-host foo:host-gateway` 时，macOS / Windows 上 `host-gateway` 与 `host.docker.internal` 指向同一地址；Linux 原生 Docker 上没有这个自动域名，需要显式加 `extra_hosts` 或改用宿主 IP。

> [!WARNING]
> 排查网络时先分清"哪一侧"：Docker Desktop 的发布端口由**宿主上的 backend 进程**监听，所以宿主防火墙、VPN、EDR 规则要针对 backend（Windows 为 `com.docker.backend.exe`），而不是某个容器进程或 VM 虚拟网卡。

### Virtual Machine Managers

不同平台的 VMM 选项不一样，选型直接决定隔离边界、资源归属和 WSL 集成方式。截至 2026-12 官方文档的口径：

| 维度 | WSL 2 | Hyper-V | Docker VMM |
| :-- | :-- | :-- | :-- |
| 安装模式 | 每用户或全用户 | 仅全用户 | 每用户或全用户 |
| Windows 家庭版 | 支持 | 不支持 | 支持 |
| Linux VM 由谁承载 | WSL 2 utility VM | Hyper-V | Windows Hypervisor Platform |
| CPU / 内存 / 交换限制 | `.wslconfig` | Desktop → Resources | Desktop → Resources |
| 在 WSL 发行版内使用 Docker | 完整 WSL 集成 | 不可用 | 仅 Docker CLI（WSL interop） |
| GPU 直通（`--gpus`） | 支持（NVIDIA） | 不支持 | 不支持 |
| 默认数据位置 | `%LOCALAPPDATA%\Docker\wsl` | 由 Desktop 磁盘设置决定 | `%LOCALAPPDATA%\Docker\vm-data` |
| 最低版本 | 默认后端（WSL 2.1.5+） | 既有选项 | Docker Desktop 4.86+ |

- **WSL 2** 是 Windows 上的默认后端：所有 WSL 2 发行版与 Docker Desktop 共用一个 utility VM 和内核，内存/CPU 上限由 `.wslconfig` 统一决定，发行版内的 `docker` 能直连 Desktop 的 daemon。
- **Hyper-V** 只支持全用户安装、需要管理员权限，Linux VM 是完整隔离的虚拟机；GPU 直通不可用。
- **Docker VMM** 是 Docker 自研 VMM（Desktop 4.86+；4.35–4.85 在 Mac 上用的是 `libkrun`，4.86 起换成自有实现）。Windows 上要求 x86_64、开启 Hypervisor Platform 与 Virtual Machine Platform（全用户安装会自动开启，每用户安装需要管理员预先打开这两项功能）；运行时不依赖管理员权限、特权 helper 服务或 `docker-users` 组，因此支持 Windows 家庭版与每用户安装。它独立于 WSL 运行，空闲时会把内存还给宿主；代价是 GPU 不可用、文件共享默认列表为空、WSL 发行版内只有 CLI 没有 socket。最低给 VM 分配 4 GB 内存。
- **macOS** 上还有 Apple Virtualization framework（稳定选项）与已弃用的 HyperKit（Intel 老机型）；**Linux** 上默认是 QEMU（KVM），Docker VMM 自 Desktop 4.98 起也可用。

> [!IMPORTANT]
> 每个 VMM 的数据存各自的磁盘镜像里。**切换 VMM 不会迁移镜像、容器和卷**：新 VMM 启动后看起来"全没了"，切回原 VMM 数据仍在。需要迁移时用 `docker save` / `docker image load`、卷备份或 registry 中转，而不是在设置里换 VMM。

### Enhanced Container Isolation

Docker Desktop 默认把所有容器放在同一台 Linux VM 里，容器内的 root 在 VM 里是真 root；`--privileged` 容器足以控制这台 VM（进而改 Desktop 的代理、registry 访问策略）。**Enhanced Container Isolation（ECI）** 是 Business 订阅的加固选项，做法不是换 VM，而是把每个用户容器交给 Sysbox 运行时：

- 开启后，`docker run` / `docker create` 创建的容器自动使用 Sysbox 而非 runc，`--runtime` 参数被忽略，用户无需改镜像或命令。
- 每个容器获得独立的 Linux user namespace 映射（如容器 root 映射到 VM 里的 uid 100000，范围 64K）；容器进程在 VM 中从不以有效特权 uid 运行。
- 禁止与 VM 共享命名空间：`--pid=host`、`--network=host` 被拒绝，`--userns=host` 被忽略；`--privileged` 容器仍可运行，但不能改全局内核参数、加载模块或访问 Desktop 的网络配置。
- 限制敏感 bind mount：`/etc/docker/daemon.json` 等 VM 配置文件被拒绝挂载，`/var/run/docker.sock` 默认也禁止挂入（管理员可对受信任镜像开例外）；BuildKit 的 `network.host`、`security.insecure` entitlement 一并禁用。
- WSL 2 后端开启 ECI 需要 WSL 2.6+（内核 6.3+，WSL 2.6 自带 6.6）；旧版 WSL 能跑 Desktop 但开不了 ECI。

ECI 与 [rootless](/docs/CS/Container/Docker/rootless.md) 是两条不同的路：rootless 把 **daemon 本身**降权到普通用户；ECI 让 daemon 继续在 VM 里以 root 运行，但给**每个容器**套上独立的 user namespace 与受限运行时，主要防"不可信镜像把开发机上的 Desktop VM 打穿"。

## WSL2 Backend and Docker Contexts

### How WSL 2 Shares the VM

WSL 2 用一个轻量 utility VM 跑完整的 Linux 内核，多个发行版共享这一个内核。Docker Desktop 的 WSL 2 后端会创建并运行自己的 `docker-desktop` 发行版，daemon 就在其中：

- Docker Desktop 与其它 WSL 2 发行版**共享同一台 utility VM**，因此共享 `.wslconfig` 里设置的内存、CPU 与 swap 上限；WSL 2 的动态内存让 Desktop 按需取用，但大构建把页缓存顶满后，宿主内存不会立刻回来。WSL 1.3.10+ 可在 `.wslconfig` 开启 `autoMemoryReclaim`（实验项），让 Windows 回收空闲内存。
- 前置条件：WSL 2.1.5+（ECI 需 2.6+）；目标发行版必须是 WSL 2 模式（`wsl.exe -l -v` 查看，`wsl.exe --set-version <distro> 2` 升级）。安装 Desktop 前应卸载直接装在 WSL 发行版里的 Docker Engine / CLI，避免两套 daemon 抢 socket。
- **WSL Integration**（Settings → Resources → WSL Integration）按发行版开启，默认对默认发行版（通常是 Ubuntu）启用。开启后发行版里直接有 `docker` 命令和 Docker socket，SDK、Testcontainers、VS Code Dev Containers 这类"直连 Engine API"的工具才能工作。设置里找不到 WSL Integration，通常说明 Docker Desktop 正处在 Windows 容器模式。

使用 Docker VMM 时没有完整集成：WSL 发行版里的 `docker` 实际是通过 WSL interop 调用的 Windows `docker.exe`，发行版内没有 Docker socket，因此 SDK / Testcontainers / Dev Containers 连不上；只透传 `DOCKER_CONTEXT`、`DOCKER_BUILDKIT`、`DOCKER_DEFAULT_PLATFORM`、`BUILDKIT_PROGRESS`、`COMPOSE_PROJECT_NAME`、`COMPOSE_PROFILES` 等变量，`DOCKER_HOST`、`DOCKER_CONFIG`、TLS 变量不会透传。绑定挂载也只能用 Windows 盘上的路径（把 `/mnt/c/projects/app` 翻成 `C:\projects\app`），`/home`、`/tmp` 里的目录会被拒绝。项目需要 bind mount 时，WSL 2 后端放在 Linux 文件系统里性能最好，Docker VMM / Hyper-V 则必须放在 Windows 盘并加入 File sharing 列表。

### Contexts and Multiple Daemons

Docker CLI 连哪个 daemon 由 **context** 决定，而不是由 `docker` 二进制所在位置决定：

- `docker context ls` 列出所有 context（当前 context 带 `*`），`docker context use <name>` 切换；`--context` 与 `DOCKER_CONTEXT` 可对单条命令覆盖当前 context；`-H` / `DOCKER_HOST` 则直接指定端点，绕过 context。
- 现代 Docker Desktop 安装通常创建名为 `desktop-linux` 的 context：Windows 上的端点形如 `npipe:////./pipe/docker_engine`，macOS / Linux 上是每用户 unix socket（以 `docker context inspect` 输出为准）。开启 WSL Integration 后，发行版里的 `docker` 也指向这个 context。
- 常见混淆是**同一台机器上有两个 daemon**：WSL 发行版里自己装了 dockerd，同时 Windows 侧 Docker Desktop 也在跑。此时发行版里的 `/var/run/docker.sock` 属于本地 dockerd，Desktop 的 socket 是另一条路径；在两者之间切 `docker context` 或 `DOCKER_HOST` 时，镜像、网络、卷都各管各的。永远不要让两个 daemon 共用同一个 data-root。

```bash
# 当前 CLI 连的是哪个 daemon
docker context ls
docker context inspect desktop-linux --format '{{.Endpoints.docker.Host}}'
docker info --format '{{.OSType}} | {{.DockerRootDir}} | {{.ServerVersion}}'

# 临时切到另一个 context（只影响当前命令）
DOCKER_CONTEXT=default docker info

# Windows 侧核对 WSL 发行版与版本
wsl.exe -l -v
```

## Windows Containers: Isolation Modes and the OCI Spec

Windows 容器不是 Linux 容器：它由 Windows 的容器栈（HCS）创建，镜像里是 Windows 的层（`windowsfilter` 或 Windows 版 containerd snapshotter），daemon 的 `OSType` 必须是 `windows`。Windows Server 上直接装 Docker Engine / containerd；Windows 10/11 的 Docker Desktop 可以在菜单里切换"Linux containers / Windows containers"，切换会重启引擎模式——同一时刻一个 daemon 只能跑一种 OS 的容器。

Windows 镜像常见基础层是 `mcr.microsoft.com/windows/servercore`、`nanoserver` 与 `windows`，标签按宿主版本区分（如 `ltsc2019`、`ltsc2022`、`ltsc2025`）。跑 Linux 镜像会报 manifest 不匹配或 "no matching manifest for linux/amd64"，根因是当前 daemon 是 Windows 容器模式，而不是网络问题。

### Process Isolation versus Hyper-V Isolation

| 维度 | process isolation | Hyper-V isolation |
| :-- | :-- | :-- |
| 内核 | 容器与宿主共享同一个 Windows 内核 | 每个容器一个 utility VM，自带独立内核 |
| 隔离边界 | 命名空间/对象隔离 + 进程与作业对象限制 | 硬件虚拟化边界 |
| 启动与开销 | 轻量、密度高 | 多一层 VM，启动慢、内存占用高 |
| 版本兼容 | 宿主与镜像的 OS build 必须匹配 | 允许不同 OS 版本，宽得多 |
| 默认场景 | Windows Server 默认；客户端 SKU 需显式 `--isolation=process` | Windows 客户端 SKU 默认；多租户/混合版本场景 |
| 典型用途 | 受控节点上的高密度服务 | 不可信负载、跨版本镜像、开发机 |

- Microsoft 的默认值由 SKU 决定：Windows Server 默认 process，Windows 10/11 客户端默认 Hyper-V；客户端上的 process isolation 官方定位为开发/测试（1809 起可用 `--isolation=process` 请求）。
- 每个容器可以通过 `--isolation=process|hyperv` 覆盖默认值；daemon 级别则用 `--exec-opt isolation=...`（或 `daemon.json` 的 `exec-opts`）。**优先级：容器 `HostConfig.Isolation`（非 default）> daemon 默认隔离 > SKU 默认**。

### Resolving Isolation in moby

moby 里默认隔离模式就是这样定下来的：

```go
// moby daemon/daemon_windows.go
// setDefaultIsolation determine the default isolation mode for the
// daemon to run in. This is only applicable on Windows
func (daemon *Daemon) setDefaultIsolation(config *config.Config) error {
	// On client SKUs, default to Hyper-V. @engine maintainers. This
	// should not be removed. Ping Microsoft folks is there are PRs to
	// to change this.
	if operatingsystem.IsWindowsClient() {
		daemon.defaultIsolation = containertypes.IsolationHyperV
	} else {
		daemon.defaultIsolation = containertypes.IsolationProcess
	}
	val, ok, err := config.GetExecOpt("isolation")
	if err != nil {
		return err
	}
	if ok {
		isolation := containertypes.Isolation(strings.ToLower(val))
		if !isolation.IsValid() {
			return fmt.Errorf("invalid exec-opt value for 'isolation':'%s'", val)
		}
		if isolation.IsHyperV() {
			daemon.defaultIsolation = containertypes.IsolationHyperV
		}
		if isolation.IsProcess() {
			daemon.defaultIsolation = containertypes.IsolationProcess
		}
	}

	log.G(context.TODO()).Infof("Windows default isolation mode: %s", daemon.defaultIsolation)
	return nil
}
```

拿到每个容器最终的隔离模式后，daemon 在挂载、资源校验与 OCI spec 生成时都走同一个判断：

```go
// moby daemon/daemon_windows.go
// runasHyperVContainer returns true if we are going to run as a Hyper-V container
func (daemon *Daemon) runAsHyperVContainer(hostConfig *containertypes.HostConfig) bool {
	if hostConfig.Isolation.IsDefault() {
		// Container is set to use the default, so take the default from the daemon configuration
		return daemon.defaultIsolation.IsHyperV()
	}

	// Container is requesting an isolation mode. Honour it.
	return hostConfig.Isolation.IsHyperV()
}

// conditionalMountOnStart is a platform specific helper function during the
// container start to call mount.
func (daemon *Daemon) conditionalMountOnStart(container *container.Container) error {
	if daemon.runAsHyperVContainer(container.HostConfig) {
		// We do not mount if a Hyper-V container as it needs to be mounted inside the
		// utility VM, not the host.
		return nil
	}
	return daemon.Mount(container)
}

// conditionalUnmountOnCleanup is a platform specific helper function called
// during the cleanup of a container to unmount.
func (daemon *Daemon) conditionalUnmountOnCleanup(container *container.Container) error {
	if daemon.runAsHyperVContainer(container.HostConfig) {
		// We do not unmount if a Hyper-V container
		return nil
	}
	return daemon.Unmount(container)
}
```

这段代码有两个直接影响排障的行为：

- `runAsHyperVContainer` 在 `HostConfig.Isolation` 为 default 时取 `daemon.defaultIsolation`，否则完全听容器请求。`oci_windows.go` 里的 `isHyperV` 是同一套判断，供 spec 生成使用。
- **Hyper-V 容器的层不在宿主挂载**：`conditionalMountOnStart` 对 Hyper-V 容器直接返回 `nil`，由 HCS 在 utility VM 内部挂载；process 容器才在宿主调用 `daemon.Mount`。所以排查 Hyper-V 容器的文件系统问题时，在宿主上找不到已挂载的层目录是正常的。

`setupContainerDirs` 也体现了同一原则：只有**首次启动前**且容器有 secret/config 引用时，才临时挂载 Hyper-V 容器的层来创建符号链接，随后立刻卸载——注释写得很直白：避免宿主被容器内对 NTFS 结构的恶意修改攻击。

### The Windows OCI Spec

Windows 容器的 OCI spec 与 Linux 差别很大：没有 namespace / cgroup 字段，取而代之的是 `windows` 段。`createSpec` 先决定是否填 `HyperV`，再给出层目录，最后填网络端点与 Windows 专属字段：

```go
// moby daemon/oci_windows.go
	isHyperV := daemon.isHyperV(c)
	if isHyperV {
		s.Windows.HyperV = &specs.WindowsHyperV{}
	}

	// In s.Process
	s.Process.Cwd = c.Config.WorkingDir
	s.Process.Env = c.CreateDaemonEnvironment(c.Config.Tty, linkedEnv)
	s.Process.Terminal = c.Config.Tty

	if c.Config.Tty {
		s.Process.ConsoleSize = &specs.Box{
			Height: c.HostConfig.ConsoleSize[0],
			Width:  c.HostConfig.ConsoleSize[1],
		}
	}
	s.Process.User.Username = c.Config.User
	s.Windows.LayerFolders, err = daemon.imageService.GetLayerFolders(img, c.RWLayer, c.ID)
	if err != nil {
		return nil, errors.Wrapf(err, "GetLayerFolders failed: container %s", c.ID)
	}
```

- `s.Windows.HyperV = &specs.WindowsHyperV{}`：非空即指示 HCS 创建 utility VM 来跑这个容器；process 容器保持为 nil。
- `s.Windows.LayerFolders`：按基础镜像只读层 → 容器可写层（`c.RWLayer`）的顺序给出层目录，由 HCS 在容器命名空间内组合成 rootfs；镜像是分层复用的，不复制整份文件系统。
- 网络端点列表来自 libnetwork 分配的 endpoint 的 `hnsid`（以及共享网络容器、网关端点），填进 `s.Windows.Network.EndpointList`，HCS 再拿这些 ID 把容器接进对应的 HNS 网络。

Windows 专属字段在 `createSpecWindowsFields` 里补齐，其中几条最容易踩坑：

```go
// moby daemon/oci_windows.go
	s.Root.Readonly = false // Windows does not support a read-only root filesystem
	if !isHyperV {
		if c.BaseFS == "" {
			return errors.New("createSpecWindowsFields: BaseFS of container " + c.ID + " is unexpectedly empty")
		}

		if daemon.UsesSnapshotter() {
			// daemon.Mount() for the snapshotters actually mounts the filesystem to the host
			// using containerd/mount.All and BaseFS is the directory where this is mounted.
			// This is consistent with Linux-based graphdriver implementations.
			// For the windowsfilter graphdriver, the underlying Get() call does not actually mount
			// the filesystem to a path, and BaseFS is the Volume GUID of the prepared/activated
			// filesystem.

			// The spec for Root.Path for Windows specifies that for Process-isolated containers,
			// it must be in the Volume GUID (\\?\\Volume{GUID} style), not a host-mounted directory.
			backingDevicePath, err := getBackingDeviceForContainerdMount(c.BaseFS)
			if err != nil {
				return errors.Wrapf(err, "createSpecWindowsFields: Failed to get backing device of BaseFS of container %s", c.ID)
			}
			s.Root.Path = backingDevicePath
		} else {
			s.Root.Path = c.BaseFS // This is not set for Hyper-V containers
		}
		if !strings.HasSuffix(s.Root.Path, `\`) {
			s.Root.Path = s.Root.Path + `\` // Ensure a correctly formatted volume GUID path \\?\Volume{GUID}\
		}
	}

	// First boot optimization
	s.Windows.IgnoreFlushesDuringBoot = !c.HasBeenStartedBefore

	setResourcesInSpec(c, s, isHyperV)

	// Read and add credentials from the security options if a credential spec has been provided.
	if err := daemon.setWindowsCredentialSpec(c, s); err != nil {
		return err
	}

	devices, err := setupWindowsDevices(c.HostConfig.Devices)
	if err != nil {
		return err
	}

	s.Windows.Devices = append(s.Windows.Devices, devices...)

	return nil
}
```

- **只读根文件系统不支持**：`s.Root.Readonly` 恒为 false，Windows 容器没有 Linux 那种 `--read-only` 根。
- **process 容器的 `Root.Path` 必须是卷 GUID**：格式为 `\\?\Volume{GUID}\`，指向已挂载/激活的卷，而不是某个宿主目录。用 `windowsfilter` 驱动时 `BaseFS` 本身就是卷 GUID；用 containerd snapshotter 时 `BaseFS` 是宿主挂载点，需要 `getBackingDeviceForContainerdMount` 反查底层卷再填进去。Hyper-V 容器不需要在宿主设置 `Root.Path`，层路径经 `LayerFolders` 交给 utility VM。
- **首次启动优化**：`IgnoreFlushesDuringBoot = !c.HasBeenStartedBefore`，容器第一次启动时让 HCS 忽略启动阶段的刷盘以加快启动，第二次启动起恢复正常。
- **资源、凭据与设备**：`setResourcesInSpec` 把 CPU/内存写进 `s.Windows.Resources`；`setWindowsCredentialSpec` 写 `s.Windows.CredentialSpec`；`setupWindowsDevices` 把 `--device` 映射成 `specs.WindowsDevice` 列表，全部交给 HCS。

凭据规范（Credential Spec，常用于 gMSA 域账号）来自 `--security-opt credentialspec=...`，支持四种前缀：`file://` 读本地 JSON 文件、`registry://<name>` 从注册表 `SOFTWARE\Microsoft\Windows NT\CurrentVersion\Virtualization\Containers\CredentialSpecs` 读取、`raw://` 直接内联、`config://` 取 Swarm config（仅由 swarmkit 管理的容器可用，普通容器会报非法参数）。security-opt 里出现 `credentialspec` 之外的键会直接报错；多个值只取最后一个。

### Resource Limits and Version Compatibility

Windows 的资源限额由 HCS 执行，不是 cgroup。daemon 在创建前会用 `verifyPlatformContainerResources` 拒绝一批 Linux 专有参数，避免"设了但没效果"：

| 类别 | Windows 上的行为 |
| :-- | :-- |
| 完全不支持 | `BlkioDeviceReadBps/ReadIOps/WriteBps/WriteIOps`、`BlkioWeight`、`BlkioWeightDevice`、`CgroupParent`、`CPUPeriod`、`CpusetCpus/Mems`、`MemoryReservation`、`MemorySwap`、`MemorySwappiness`、`OomKillDisable`、`PidsLimit`、`Ulimits`、`Umask`（直接报错） |
| CPU（process 容器） | `CPUCount`、`CPUShares`、`CPUPercent` 互斥，优先级 `CPUCount > CPUShares > CPUPercent`，冲突项给出 warning 并丢弃低优先级项 |
| CPU（通用） | `NanoCPUs` 与 `CPUPercent`/`CPUShares` 互斥；进程容器换算成 CPU 百分比（精度 0.01），Hyper-V 容器换算成 CPU 核数 + 最大值 |
| 内存 | `Memory` 映射为 `Windows.Resources.Memory.Limit`；没有 swap、内存预留、swappiness 概念 |

版本兼容是 Windows 容器生产部署的头号问题：

- **process isolation 要求宿主与镜像的 OS build number 一致**；仅少数组合例外（如 Windows 11 24H2 起可运行 Windows Server 2025 镜像，Windows Server 2022 宿主 + Windows 11 客户端有特殊处理）。Windows Server 2016 时代还要求 revision 号一致，1809 之后宿主与镜像的补丁 revision 不必相同。build 不匹配时 HCS 返回版本不兼容错误，容器起不来；解决办法只有三个：换与宿主匹配的基础镜像标签、用 `--isolation=hyperv`，或换到同版本宿主。
- **Hyper-V isolation 自带内核**，宿主与镜像可以是不同 OS 版本，兼容矩阵宽得多；但新镜像仍要求足够新的宿主（如 Windows 10 只能以 Hyper-V 隔离运行 Server 2019/2016 镜像，跑不了 2022/2025）。
- **Swarm 不会自动匹配 Windows 版本**：服务滚动更新到新镜像后可能被调度到版本不匹配的节点。两种做法：在 `daemon.json` 设 `"exec-opts":["isolation=hyperv"]` 让所有容器走 Hyper-V 隔离；或用节点标签 + 约束（`node.labels.osversion` 等）把镜像版本钉到匹配节点。

## Networking on Windows: HNS Instead of Linux Bridge

Windows 没有 Linux bridge / netfilter 那一套。moby 的 `daemon/libnetwork/drivers/windows` 是一个 **HNS shim**：所有网络创建、端点加入、策略设置都通过 `hcsshim` 调 HNS 完成，Docker 的网络存储在这里更像缓存。

支持的本地网络类型由内置驱动表决定：

```go
// moby daemon/libnetwork/drivers/windows/windows.go
var builtinLocalDrivers = map[string]struct{}{
	"transparent": {},
	"l2bridge":    {},
	"l2tunnel":    {},
	"nat":         {},
	"internal":    {},
	"private":     {},
	"ics":         {},
}
```

- `nat`：daemon 启动时默认创建的网络，容器拿内网 IP，出网由宿主 NAT；外部访问需要发布端口。
- `transparent`：容器直接接物理网络，从外部 DHCP 或静态配置拿与宿主同网段的 IP，适合需要被局域网直接访问的场景。
- `l2bridge`：容器与宿主共享二层网络（MAC 地址重写），同子网通信；Kubernetes / SDN 场景常用。
- `l2tunnel`：面向 SDN（如 Azure 网络策略）的 l2bridge 变体，策略由宿主执行。
- `internal` / `private` / `ics`：也是 HNS 认识的内置类型，可以创建，但 daemon 启动时不会自动收编宿主机上已存在的 `internal` / `private` / `mirrored` 网络（`unadoptableNetworkTypes`），避免把宿主或外部工具创建的网络混进 Docker 网络列表、拖慢启动。
- `overlay`：Windows 的 overlay 走独立的 `drivers/windows/overlay` 实现，基于 VXLAN、VSID 与 networkdb，与 Linux overlay 是同名不同实现。

**HNS 是网络的唯一事实来源**。daemon 启动的 `initNetworkController` 会先列举 HNS 网络：Docker 里有、HNS 里已不存在的本地网络会被删除（非默认 `nat` 网络除外，它们会被重建）；HNS 里有、Docker 不认识的网络则被收编为 Docker 网络。创建网络的代码最终把 `hcsshim.HNSNetwork` 序列化成 JSON POST 给 HNS，并把返回的 ID 存进网络的 `HNSID` 驱动选项：

```go
// moby daemon/libnetwork/drivers/windows/windows.go
		configurationb, err := json.Marshal(network)
		if err != nil {
			return err
		}

		configuration := string(configurationb)
		log.G(ctx).Debugf("HNSNetwork Request =%v Address Space=%v", configuration, subnets)

		hnsresponse, err := hcsshim.HNSNetworkRequest(http.MethodPost, "", configuration)
		if err != nil {
			return err
		}

		config.HnsID = hnsresponse.Id
```

创建前 `CreateNetwork` 会把网络名、类型、子网与网关、DNS、MAC 池、VLAN/VSID 策略装进 `HNSNetwork` 结构；拿到 `HnsID` 后写入 `genData[HNSID]`，`docker network inspect nat` 里的这个字段就是排查 HNS 对应关系的入口。在装有容器功能的 Windows 节点上，也可以用 HNS 自带的 PowerShell 命令（如 `Get-HnsNetwork`、`Get-HnsEndpoint`）直接核对 HNS 对象。

**端口发布**不走 iptables DNAT，而是把端口绑定转成 HNS 的 `NAT` 策略下发到端点：

```go
// moby daemon/libnetwork/drivers/windows/windows.go
// ConvertPortBindings converts PortBindings to JSON for HNS request
func ConvertPortBindings(portBindings []types.PortBinding) ([]json.RawMessage, error) {
	var pbs []json.RawMessage

	// Enumerate through the port bindings specified by the user and convert
	// them into the internal structure matching the JSON blob that can be
	// understood by the HCS.
	for _, elem := range portBindings {
		proto := strings.ToUpper(elem.Proto.String())
		if proto != "TCP" && proto != "UDP" {
			return nil, fmt.Errorf("invalid protocol %s", elem.Proto.String())
		}

		if elem.HostPort != elem.HostPortEnd {
			return nil, fmt.Errorf("Windows does not support more than one host port in NAT settings")
		}

		if len(elem.HostIP) != 0 && !elem.HostIP.IsUnspecified() {
			return nil, fmt.Errorf("Windows does not support host IP addresses in NAT settings")
		}

		encodedPolicy, err := json.Marshal(hcsshim.NatPolicy{
			Type:                 "NAT",
			ExternalPort:         elem.HostPort,
			InternalPort:         elem.Port,
			Protocol:             elem.Proto.String(),
			ExternalPortReserved: true,
		})
		if err != nil {
			return nil, err
		}
		pbs = append(pbs, encodedPolicy)
	}
	return pbs, nil
}
```

这段校验说明 Windows `nat` 网络上的端口发布有三个硬限制：只支持 TCP/UDP；一个映射只能对应一个宿主端口（不支持端口范围）；**NAT 设置里不支持指定宿主 IP**，所以 `-p 127.0.0.1:8080:80` 这类绑定在 Windows 容器上会直接报错。需要仅本机访问时，通常靠宿主防火墙限制入站，或改用其他网络类型。这和 Docker Desktop 的 Linux VM（宿主侧由 backend 监听任意地址端口）是两套机制，不要互相套用。

## Production Practices

**Docker Desktop（开发机 / 个人工作站）**：

- **按需求选 VMM**：需要 GPU、Dev Containers / Testcontainers / SDK 直连、最顺的 WSL 工作流 → WSL 2；需要与 WSL 发行版隔离、空闲内存可回收、Windows 家庭版或受限权限（非管理员、无 `docker-users` 组）→ Docker VMM；企业统一要求全用户安装与硬 VM 边界 → Hyper-V。GPU 只在 WSL 2 后端可用，选 Docker VMM / Hyper-V 前确认工作负载不需要 CUDA。
- **文件位置跟着后端走**：WSL 2 后端下把常改的源码放在 WSL 发行版自己的 Linux 文件系统里（如 `~/src`），比绑定挂载 Windows 盘 `/mnt/c/...` 快一个量级；Docker VMM / Hyper-V 则只能绑定 Windows 盘目录，并需在 File sharing 里加入共享列表（Docker VMM 默认列表为空，WSL 发行版内 `/home` 路径不允许绑定）。不要用大量小文件跨 VM 边界做构建上下文，必要时启用 Synchronized file shares 或把依赖缓存放进命名卷。
- **资源与内存**：WSL 2 后端的 CPU/内存/swap 改 `.wslconfig`，并考虑开启 `autoMemoryReclaim` 回收页面缓存；Docker VMM / Hyper-V 在 Desktop → Resources 设置。WSL 2 与其它发行版共享上限，Docker VMM / Hyper-V 则与 WSL 各占一份额度，设限时给两边和 Windows 留余量。
- **网络与代理**：容器出网、端口转发都经 `com.docker.backend`（Windows 为 `com.docker.backend.exe`），宿主防火墙 / VPN / EDR 规则按该进程配置；Desktop 的代理设置作用于 Desktop 自身、CLI 与镜像拉取，SDK 或自写脚本要单独配 `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`。发布端口默认监听 `0.0.0.0`，公共网络上应显式绑 `127.0.0.1` 或在设置里改默认绑定地址。
- **安全**：不要为了"图方便"把宿主 `docker.sock` 挂进容器；团队需要跑不可信镜像时启用 ECI（Business 订阅，WSL 2 后端需 WSL 2.6+），并保持 Docker Desktop 升级；Desktop 是开发工具，不部署在生产服务器上，生产用原生 Docker Engine / containerd。
- **数据与升级**：切换 VMM 不会迁移镜像与卷；升级 Desktop 前确认当前 VMM 的数据盘位置并做好 `docker save` 与卷备份。WSL 2 后端默认数据在 `%LOCALAPPDATA%\Docker\wsl`，Docker VMM 的磁盘在 `%LOCALAPPDATA%\Docker\vm-data`，磁盘紧张时在 Desktop 设置里迁移磁盘位置而不是手工移动目录。

**Windows 容器节点（Windows Server / 受控集群）**：

- **固定宿主与镜像版本**：把基础镜像标签钉到与节点一致的 LTSC 版本（如 `servercore:ltsc2022`），节点与镜像一起打补丁；混跑多代 Windows 时拆节点池，或统一用 Hyper-V 隔离换取版本兼容。滚动更新前先用兼容矩阵核对目标节点。
- **隔离模式按信任级别选**：同一租户的高密度服务用 process isolation（开销小）；多租户、跑第三方镜像或宿主版本不齐时用 Hyper-V isolation（每容器独立内核），代价是启动慢、内存开销高、在 VM 内再套容器时资源要重新核算。
- **不要混跑两种 OS 的容器**：一个 daemon 要么 Linux 要么 Windows；需要同时跑就在不同宿主/节点池，或分别建 Linux 与 Windows 的 Kubernetes 节点池并匹配 `kubernetes.io/os` 与 `os.version` 约束。Windows 节点的 CNI 需选择支持 HNS 的网络插件（l2bridge/overlay 数据面），不要套用 Linux iptables 的排障思路。
- **限额按 Windows 能力设计**：没有 blkio IOPS/带宽限额、没有 `PidsLimit`、没有 ulimit；CPU 用 `CPUCount` / `CPUPercent` 的互斥语义并留意进程容器上的优先级覆盖；内存限额有效但 Hyper-V 容器还要算上 utility VM 自身开销。靠节点容量规划、准入控制与进程级监控兜底。
- **日志**：Windows daemon 注册的日志驱动与 Linux 不同：有 `json-file`、`etwlogs`、`awslogs`、`fluentd`、`gcplogs`、`gelf`、`splunk`、`syslog`，没有 `local` 与 `journald`。`etwlogs` 把每条容器日志作为 ETW 事件发出（provider GUID `a3693192-9ed6-46d2-a981-f8226c8363bd`，可用 `logman` 捕获、`tracerpt` 转 XML），它不实现日志读取，不能用 `docker logs` 回看；需要 `docker logs` 时用 `json-file`（配轮转）或转发类 driver。
- **凭据**：域环境认证优先用 Credential Spec（gMSA），通过 `--security-opt credentialspec=file://...` 或 `registry://...` 注入，而不是把口令放进环境变量或镜像层；Swarm 场景可用 `config://` 由 swarmkit 下发。
- **Swarm 与版本**：Swarm 不校验 Windows 版本，服务更新前确认每个节点的基础镜像版本；全量 uniform 的方案是在 `daemon.json` 配 `"exec-opts":["isolation=hyperv"]`，或给节点打版本标签并在服务里加约束。

## Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| `FROM alpine` 构建报 no matching manifest | 当前 daemon 是 Windows 容器模式，`OSType=windows` | 用 `docker info` 确认 `OSType`；切回 Linux 容器模式，或换成 Windows 基础镜像 |
| 换 VMM 后镜像、卷"全没了" | 每个 VMM 用独立磁盘镜像，切换不迁移数据 | 切回原 VMM；迁移用 save/load 或 registry |
| WSL 发行版里 `docker` 看到的镜像和 Windows 终端不一致 | 发行版内有自己的 dockerd，连到了本地 `/var/run/docker.sock` | `docker context ls` / `DOCKER_HOST` 核对端点，只保留一个 daemon |
| WSL Integration 选项消失 | Docker Desktop 处于 Windows 容器模式 | 切回 Linux 容器模式后再看 Settings → Resources |
| Windows 容器 `-p 127.0.0.1:8080:80` 报错 | HNS NAT 不支持指定宿主 IP，也不支持端口范围 | 绑定全部网卡并用宿主防火墙限制来源，或改用其它网络类型 |
| process 容器起不来，报版本不兼容 | 宿主与镜像 OS build 不一致 | 换匹配标签的镜像，或加 `--isolation=hyperv` |
| Hyper-V 容器启动报找不到层目录 | Hyper-V 容器层只在 utility VM 内挂载，宿主不挂 | 属正常行为；需要在宿主检查层用 `wsl`/HCS 调试手段或在容器内看 |
| `docker logs` 对某容器不可用 | 用了 `etwlogs`，该 driver 不实现读取 | 换 `json-file` 或转发型 driver |
| 宿主机上抓不到容器出站流量 | Docker Desktop 流量走 backend 进程转发 | 在宿主防火墙/抓包时按 `com.docker.backend` 过滤 |
| 在 Windows 容器上设 `--pids-limit`、`--memory-swap` 报错 | HCS 不支持对应 Linux 参数 | 去掉这些参数，改用 Windows 支持的 CPU/内存字段 |

- **不要把 Docker Desktop 的 WSL 2 集成与 WSL 2 里自装 Docker Engine 混用**：两者都能提供 `/var/run/docker.sock`，但只有一个是真正在跑的 daemon。
- **不要直接改 HNS 网络后指望 Docker 无感**：HNS 是事实来源，daemon 重启时会按 HNS 对齐网络列表；改坏了 `nat` 网络会导致容器网络异常。
- **`docker-desktop` 发行版不是工作区**：不要往里塞项目文件、不要把数据卷理解成放在发行版 `/home` 里；数据在 Desktop 管理的 VM 磁盘或 Docker data-root 中，按官方备份方式处理。

## Reading Order

- 隔离与安全：先读 [Docker 安全](/docs/CS/Container/Docker/security.md) 与 [Docker rootless](/docs/CS/Container/Docker/rootless.md)，再看本篇的 ECI 与 Windows 隔离模式，能分清 user namespace、VM 边界与进程隔离三层。
- 运行时与镜像：Windows OCI spec 的 `LayerFolders` / `Root.Path` 对照 [Docker 运行时](/docs/CS/Container/Docker/runtime.md) 与 [Docker 存储](/docs/CS/Container/Docker/storage.md) 的 Linux 版（overlay2 / snapshotter）一起读。
- 网络：HNS 的 nat / l2bridge / overlay 与 [Docker 网络](/docs/CS/Container/Docker/net.md) 的 bridge / overlay 对照，注意同名模式背后是两套实现。
- 桌面环境：WSL 2 与 rootless 的差别见 [Docker rootless](/docs/CS/Container/Docker/rootless.md)；多 daemon 切换用 context，与 [Docker CLI](/docs/CS/Container/Docker/cli.md) 的上下文用法一致。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 枢纽页](/docs/CS/Container/Docker/Docker.md)
- [Docker rootless](/docs/CS/Container/Docker/rootless.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)
- [Docker 网络](/docs/CS/Container/Docker/net.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)

## References

1. [Virtual Machine Manager — Docker Docs](https://docs.docker.com/desktop/features/vmm/)
2. [Docker Desktop WSL 2 backend on Windows — Docker Docs](https://docs.docker.com/desktop/features/wsl/)
3. [Networking on Docker Desktop — Docker Docs](https://docs.docker.com/desktop/features/networking/)
4. [Explore networking how-tos on Docker Desktop — Docker Docs](https://docs.docker.com/desktop/features/networking/networking-how-tos)
5. [Enhanced Container Isolation — Docker Docs](https://docs.docker.com/desktop/enterprise/hardened-desktop/enhanced-container-isolation/)
6. [Isolation modes — Microsoft Learn](https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/hyperv-container)
7. [Windows container version compatibility — Microsoft Learn](https://learn.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility)
8. [Docker VMM GA announcement — Docker Blog](https://www.docker.com/blog/announcing-docker-vmm-ga/)
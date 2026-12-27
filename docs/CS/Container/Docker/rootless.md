## Introduction

rootless 模式的目标不是"给容器降权"，而是**把 daemon 本身也放进非特权用户命名空间**：dockerd 以普通用户身份运行，RootlessKit 创建 user namespace 与 mount namespace，再由 `newuidmap`/`newgidmap` 把容器里的 uid 0 映射到 `/etc/subuid`、`/etc/subgid` 分配给该用户的普通 uid 区间。Engine 29 的启动脚本默认打开 RootlessKit 的 `--detach-netns`，进一步把容器网络所在的 netns 与 dockerd 主进程拆开。

这样做的直接收益是把"容器逃逸 = 宿主 root"降级为"容器逃逸 = 宿主普通用户"；代价集中在四处：宿主低端口发布、用户态网络吞吐、存储驱动回退、cgroup 委派与部分内核命名空间/挂载语义。理解 rootless 的关键是分清三层：**进程身份（userns + subuid 映射）**、**网络命名空间（detach-netns 与 RootlessKit port driver）**、**daemon 对 OCI spec 的裁剪**。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；`dockerd-rootless.sh` 与 `dockerd-rootless-setuptool.sh` 在 `contrib/` 下；源码片段取自 moby 模块快照 `v2.0.0-beta.31`（Engine 29 线），其中 `go.mod` 依赖 `rootlesskit/v3 v3.3.0`。

## How It Works

![rootless Docker：把 dockerd 也塞进用户命名空间](img/rootless-flow.svg)

<p style="text-align: center;">图 1. 从左到右：普通用户启动脚本 → RootlessKit 建 userns/netns 并做端口转发 → uid 映射与存储 → 能力边界。</p>

### 启动链：从 setuptool 到 RootlessKit re-exec

`dockerd-rootless-setuptool.sh install` 先做依赖检查（`newuidmap`、`/etc/subuid`、`/etc/subgid`、iptables/nf_tables 模块、`rootlesskit true` 冒烟测试），随后在 systemd 用户会话可用时写入 `~/.config/systemd/user/docker.service`，并创建名为 `rootless` 的 CLI context 指向 `unix://$XDG_RUNTIME_DIR/docker.sock`，再把它设为当前 context：

```sh
# moby contrib/dockerd-rootless-setuptool.sh
[Unit]
Description=Docker Application Container Engine (Rootless)
Documentation=https://docs.docker.com/go/rootless/
Requires=dbus.socket

[Service]
Environment=PATH=$BIN:/sbin:/usr/sbin:$PATH
ExecStart=$BIN/dockerd-rootless.sh $DOCKERD_ROOTLESS_SH_FLAGS
ExecReload=/bin/kill -s HUP \$MAINPID
TimeoutSec=0
RestartSec=2
Restart=always
StartLimitBurst=3
StartLimitInterval=60s
LimitNOFILE=infinity
LimitNPROC=infinity
LimitCORE=infinity
TasksMax=infinity
Delegate=yes
Type=notify
NotifyAccess=all
KillMode=mixed

[Install]
WantedBy=default.target
```

这个 unit 里有两行与 rootless 能力直接相关：`Delegate=yes` 让用户级 systemd 把该服务的 cgroup 子树委托给 dockerd，`Requires=dbus.socket` 保证用户会话总线可用；`Type=notify` 与 `NotifyAccess=all` 则让 `dockerd-rootless.sh` 的子进程可以通知 systemd 就绪。脚本还说明，如果系统里已经有一个可访问的 rootful `/var/run/docker.sock`，安装会直接中止，除非显式加 `--force`；如果 `$XDG_RUNTIME_DIR/containerd-rootless` 已存在，也会因与 `containerd-rootless.sh` 冲突而退出（moby#52171）。

真正的命名空间创建发生在 `dockerd-rootless.sh`。脚本先校验当前不是 uid 0、`$XDG_RUNTIME_DIR` 可写、`$HOME` 存在，然后选出 `rootlesskit` 可执行文件，并以 `_DOCKERD_ROOTLESS_CHILD=1` 标记 re-exec 到子阶段。默认值由脚本按环境探测：网络驱动依次尝试 `slirp4netns`（要求 `--netns-type` 在帮助里出现，即 >= v0.4.0）→ `pasta` → `vpnkit` → `gvisor-tap-vsock`；前三者之外 MTU 默认 1500，`slirp4netns`/`pasta`/`gvisor-tap-vsock` 默认 65520；端口驱动对 `pasta` 默认 `implicit`，其余默认 `builtin`；`--disable-host-loopback` 默认开启；`--detach-netns` 默认开启，可用 `DOCKERD_ROOTLESS_ROOTLESSKIT_DETACH_NETNS=false` 退回旧行为：

```sh
# moby contrib/dockerd-rootless.sh
case "$DOCKERD_ROOTLESS_ROOTLESSKIT_DETACH_NETNS" in
	1 | true)
		DOCKERD_ROOTLESS_ROOTLESSKIT_FLAGS="--detach-netns $DOCKERD_ROOTLESS_ROOTLESSKIT_FLAGS"
		;;
	0 | false)
		# NOP
		;;
	*)
		echo "Unknown DOCKERD_ROOTLESS_ROOTLESSKIT_DETACH_NETNS value: $DOCKERD_ROOTLESS_ROOTLESSKIT_DETACH_NETNS"
		exit 1
		;;
esac

# Re-exec the script via RootlessKit, so as to create unprivileged {user,mount,network} namespaces.
#
# --copy-up allows removing/creating files in the directories by creating tmpfs and symlinks
# * /etc: copy-up is required so as to prevent `/etc/resolv.conf` in the
#         namespace from being unexpectedly unmounted when `/etc/resolv.conf` is recreated on the host
#         (by either systemd-networkd or NetworkManager)
# * /run: copy-up is required so that we can create /run/docker (hardcoded for plugins) in our namespace
exec $rootlesskit \
	--state-dir=$DOCKERD_ROOTLESS_ROOTLESSKIT_STATE_DIR \
	--net=$net --mtu=$mtu \
	--slirp4netns-sandbox=$DOCKERD_ROOTLESS_ROOTLESSKIT_SLIRP4NETNS_SANDBOX \
	--slirp4netns-seccomp=$DOCKERD_ROOTLESS_ROOTLESSKIT_SLIRP4NETNS_SECCOMP \
	$host_loopback --port-driver=$port_driver \
	--copy-up=/etc --copy-up=/run \
	--propagation=rslave \
	$DOCKERD_ROOTLESS_ROOTLESSKIT_FLAGS \
	"$0" "$@"
```

`--copy-up=/etc --copy-up=/run` 不是可有可无的修饰：它让子命名空间里的 `/etc`、`/run` 可以写，才能创建自己的 `/run/docker`、`/run/xtables.lock`，也避免宿主重建 `/etc/resolv.conf` 时把命名空间里的挂载冲掉；`--propagation=rslave` 让挂载传播只从宿主流向子命名空间。进入子阶段后，脚本会删掉 `/run/docker`、`/run/containerd`、`/run/xtables.lock` 这些指向宿主的符号链接（必要时给 `/run` 做 SELinux 重标），再用 `nsenter -n` 到目标 netns 打开 IPv4/IPv6 forwarding，最后 `exec dockerd`。注意这里打开 forwarding 是为了 `--firewall-backend=nftables`：rootless daemon 不会去改宿主 sysctl，转发开关只在它自己的 netns 里生效。

### XDG 目录与 rootless 判定

moby 判断"是否处于 RootlessKit 环境"只看一个环境变量；这决定了 daemon 的 root、exec-root、pidfile、socket 与配置目录全部迁到 XDG 路径：

```go
// moby daemon/internal/rootless/rootless.go
// RunningWithRootlessKit returns true if running under RootlessKit namespaces.
func RunningWithRootlessKit() bool {
	return os.Getenv("ROOTLESSKIT_STATE_DIR") != ""
}
```

`daemon/config/config_linux.go` 在设置平台默认值时会检查这个变量：一旦处于 RootlessKit 环境就强制 `cfg.Rootless = true`，并把数据目录、运行目录与 pidfile 从 `/var/lib/docker`、`/var/run/docker`、`/var/run/docker.pid` 改到 XDG 目录：

```go
// moby daemon/config/config_linux.go
if rootless.RunningWithRootlessKit() {
	cfg.Rootless = true

	dataHome, err := homedir.GetDataHome()
	if err != nil {
		return err
	}
	runtimeDir, err := homedir.GetRuntimeDir()
	if err != nil {
		return err
	}

	cfg.Root = filepath.Join(dataHome, "docker")
	cfg.ExecRoot = filepath.Join(runtimeDir, "docker")
	cfg.Pidfile = filepath.Join(runtimeDir, "docker.pid")
} else {
	cfg.Root = "/var/lib/docker"
	cfg.ExecRoot = "/var/run/docker"
	cfg.Pidfile = "/var/run/docker.pid"
}
```

默认情况下 `Root` 是 `$XDG_DATA_HOME/docker`（未设置时即 `~/.local/share/docker`），`ExecRoot` 是 `$XDG_RUNTIME_DIR/docker`，API socket 是 `$XDG_RUNTIME_DIR/docker.sock`。另外两处容易混淆的开关：`daemon/command/config_unix.go` 的注释明确说 userland-proxy 路径与 `honorXDG` 由 `RunningWithRootlessKit()` 决定，而不是由 `--rootless` 决定；`--rootless` 主要用于"rootful dockerd 跑在 rootless dockerd 里"这类嵌套场景（moby#38702）。daemon 启动入口还会校验：处在 RootlessKit 环境中却没有启用 rootless 模式时直接报错退出（`daemon/command/daemon.go`）。

### Detached Network Namespace（Engine 29 默认）

`--detach-netns` 的含义是：RootlessKit 仍创建容器网络用的 netns，但**不把 dockerd 子进程放进去**，而是把该 netns 留在 `$ROOTLESSKIT_STATE_DIR/netns`，让 dockerd 主进程留在原网络命名空间。moby 用 `DetachedNetNS` 判断这个模式是否生效：

```go
// moby daemon/internal/rootless/rootless_linux.go
// DetachedNetNS returns non-empty netns path if RootlessKit is running with --detach-netns mode.
// Otherwise returns "" without an error.
var DetachedNetNS = sync.OnceValues(detachedNetNS)

func detachedNetNS() (string, error) {
	stateDir := os.Getenv("ROOTLESSKIT_STATE_DIR")
	if stateDir == "" {
		return "", nil
	}
	p := filepath.Join(stateDir, "netns")
	if _, err := os.Stat(p); err != nil { // #nosec G703 -- trusted as the configured RootlessKit state directory
		if errors.Is(err, os.ErrNotExist) {
			return "", nil
		}
		return "", err
	}
	return p, nil
}
```

这一模式把 daemon 的网络职责拆成两半：

- **dockerd 主进程留在宿主 netns**：镜像 pull/push、BuildKit 构建与 daemon 自身的出站连接直接走宿主网络栈，不再绕 slirp4netns 的用户态协议栈，所以脚本注释说它加速 `docker pull|push|build`，并让 `docker run --net=host` 重新可用。
- **容器网络在独立 netns**：bridge 驱动注册时用 `rootless.RunInNetNS(detachedNetNS, ...)` 临时切进去初始化；iptables/nftables 包装器在命令前拼 `nsenter -n <netns> -F --`（除非当前线程已经标记在沙箱 netns 内）；`docker-proxy` 启动时同样被 `nsenter -n <netns> -F --` 包一层；libnetwork 的初始 netlink handle 也直接开在这个 detached netns 上（`daemon/libnetwork/ns/init_linux.go`）。

`RunInNetNS` 的实现值得多看一眼：它把工作放到一个 `runtime.LockOSThread()` 的 goroutine 里，`setns` 进 detached netns 执行回调，结束后再尝试切回原 netns；如果切回失败（常见 EPERM：原 netns 属于初始 user namespace，rootless daemon 在那边没有 `CAP_SYS_ADMIN`），函数直接返回并把这个 OS 线程锁死，让 Go runtime 丢弃它，避免把"网络命名空间被污染"的线程放回线程池。这解释了为什么每次网络操作都新建一个临时线程，而不是在 daemon 线程里随便切换。

![rootless Docker 的 detach-netns 拓扑](img/rootless-netns.svg)

<p style="text-align: center;">图 2. Engine 29 默认 detach-netns：dockerd 主进程留在宿主 netns 负责拉镜像与构建，bridge/iptables/docker-proxy 在独立 netns 里，宿主侧由 RootlessKit 监听端口并转发。</p>

需要回退时把 `DOCKERD_ROOTLESS_ROOTLESSKIT_DETACH_NETNS=false` 写进 systemd override 或环境：此时 `$ROOTLESSKIT_STATE_DIR/netns` 不存在，`DetachedNetNS` 返回空串，dockerd 与容器网络共享 RootlessKit 的子 netns，行为回到旧版本（但 pull/push/build 与 `--net=host` 也会失去这条快路径）。

### Port Publishing：从 `ChildHostIP` 到 RootlessKit PortManager

rootless 下 `-p 8080:80` 并不是在宿主 netns 里写一条宿主可见的 DNAT 规则就结束。`portmapperapi.PortBinding` 的注释把核心约束说得很清楚：`HostIP` 仍然是用户配置的宿主地址，但真正用于绑定、DNAT 与 proxy 的是 `ChildHostIP`——一个在 rootless/detached netns 里可见的地址；RootlessKit 负责在真实宿主地址上监听同一端口，再转到子命名空间里的这个地址：

```go
// moby daemon/libnetwork/portmapperapi/api.go
// ChildHostIP is the host IP address, as seen from the daemon. This
// is normally the same as PortBinding.HostIP but, in rootless mode, it
// will be an address in the rootless network namespace. RootlessKit
// binds the port on the real (parent) host address and maps it to the
// same port number on the address dockerd sees in the child namespace.
// So, for example, docker-proxy and DNAT rules need to use the child
// namespace's host address. (PortBinding.HostIP isn't replaced by the
// child address, because it's stored as user-config and the child
// address may change if RootlessKit is configured differently.)
ChildHostIP net.IP `json:"-"`
// PortDriverRemove is a function that will inform the RootlessKit
// port driver about removal of a port binding, or nil.
PortDriverRemove func() error `json:"-"`
// StopProxy is a function to stop the userland proxy for this binding,
// if a proxy has been started - else nil.
StopProxy func() error `json:"-"`
// RootlesskitUnsupported is set to true when the port binding is not
// supported by the port driver of RootlessKit.
RootlesskitUnsupported bool `json:"-"`
```

`daemon/libnetwork/internal/rlkclient` 通过 `$ROOTLESSKIT_STATE_DIR/api.sock` 连接 RootlessKit，先调 `Info`（要求 RootlessKit >= v0.14.0 的 API），拿到 port driver 名称、支持的协议列表与网络驱动的 `ChildIP`。端口驱动为 `none` 或 `implicit` 时不创建客户端（例如 pasta + implicit 由 pasta 自己处理端口）；若端口驱动是 `slirp4netns`（`DisallowLoopbackChildIP=true`），则必须从网络驱动拿到一个非回环 `ChildIP`。`ChildHostIP` 的选值逻辑如下：

```go
// moby daemon/libnetwork/internal/rlkclient/rootlesskit_client_linux.go
func (c *PortDriverClient) ChildHostIP(proto string, hostIP netip.Addr) netip.Addr {
	if c == nil {
		return hostIP
	}
	if _, ok := c.protos[c.proto(proto, hostIP)]; !ok {
		// This happens when apiProto="tcp6", portDriverName="slirp4netns",
		// because "slirp4netns" port driver does not support listening on IPv6 yet.
		return netip.Addr{}
	}
	if c.childIP.IsValid() {
		return c.childIP
	}
	// Child namespaces only listen on loopback addresses. Preserve requested
	// loopback addresses (the child namespace's lo covers all of 127.0.0.0/8,
	// and collapsing them makes bindings on the same port but distinct
	// loopback addresses collide); otherwise use the canonical loopback
	// address for the family.
	if hostIP.IsLoopback() {
		return hostIP
	}
	if hostIP.Is6() {
		return netip.IPv6Loopback()
	}
	return netip.MustParseAddr("127.0.0.1")
}
```

几个边界都落在这段代码里：协议会从 `tcp` 规范化为 `tcp4`/`tcp6`，端口驱动不支持该协议时返回无效地址，调用方会把对应绑定丢弃（典型是 `slirp4netns` 端口驱动不支持 IPv6 的 `tcp6`）；若端口驱动给了非回环 `childIP`（如 slirp4netns）就直接用它，否则保留用户显式请求的回环地址、把非回环宿主地址折叠成该地址族的规范回环地址（`127.0.0.1` 或 `::1`）。`AddPort` 随后构造 `ParentIP:hostPort -> ChildIP:hostPort` 的映射并调用 RootlessKit 的 PortManager；返回的清理函数会在解绑时调用 `RemovePort`。

nat port mapper 把这些能力串成 `MapPorts` 的固定顺序：先用 `setChildHostIP` 过滤掉不支持的绑定，再用 `portallocator.RequestPortsInRange` 在 `ChildHostIP` 上预留并绑定 socket，最后调 `configPortDriver` 把每条 `HostPort != 0` 的绑定注册给 RootlessKit；注册失败若是"协议不支持"就记 warning 并打上 `RootlesskitUnsupported`，其余错误直接回滚：

```go
// moby daemon/libnetwork/portmappers/nat/mapper_linux.go
// configPortDriver passes the port binding's details to rootlesskit, and updates the
// port binding with callbacks to remove the rootlesskit config (or marks the binding as
// unsupported by rootlesskit).
func configPortDriver(ctx context.Context, pbs []portmapperapi.PortBinding, pdc PortDriverClient) error {
	for i := range pbs {
		b := pbs[i]
		if pdc != nil && b.HostPort != 0 {
			var err error
			hip, ok := netip.AddrFromSlice(b.HostIP)
			if !ok {
				return fmt.Errorf("invalid host IP address in %s", b)
			}
			chip, ok := netip.AddrFromSlice(b.ChildHostIP)
			if !ok {
				return fmt.Errorf("invalid child host IP address %s in %s", b.ChildHostIP, b)
			}
			pbs[i].PortDriverRemove, err = pdc.AddPort(ctx, b.Proto.String(), hip.Unmap(), chip.Unmap(), int(b.HostPort))
			if err != nil {
				var pErr *rlkclient.ProtocolUnsupportedError
				if errors.As(err, &pErr) {
					log.G(ctx).WithFields(log.Fields{
						"error": pErr,
					}).Warnf("discarding request for %q", net.JoinHostPort(hip.String(), strconv.Itoa(int(b.HostPort))))
					pbs[i].RootlesskitUnsupported = true
					continue
				}
				return err
			}
		}
	}
	return nil
}
```

后续 `daemon/libnetwork/drivers/bridge/port_mapping_linux.go` 会跳过带 `RootlesskitUnsupported` 的绑定（不启动 userland proxy），`UnmapPorts` 则依次关闭绑定 socket、调用 `PortDriverRemove`、释放端口。由此可以推出三条排障结论：

- 宿主 `iptables -t nat -L` 看不到 Docker 链是正常的：规则在 detached netns 里；要看规则得先用 `dockerd-rootless-setuptool.sh nsenter` 进入 RootlessKit 命名空间，再进 `$XDG_RUNTIME_DIR/dockerd-rootless/netns`。
- 宿主侧监听由 RootlessKit 的端口驱动完成（`pasta` + `implicit` 时由 pasta 承担），因此**宿主低端口（<1024）**受宿主 `net.ipv4.ip_unprivileged_port_start` 约束；容器内进程在自身 userns 里通常可以监听 80，但把宿主 80 发布出来仍要宿主放开低端口。
- `--disable-host-loopback` 默认开启，slirp4netns/pasta 网络里的容器不能借 `10.0.2.2` 访问宿主 `127.0.0.1`；要访问宿主服务应让它监听非回环地址，或显式把该开关设为 `false`（会扩大隔离面）。

### OCI Spec Adaptation：Cgroups、OOMScoreAdj 与宿主命名空间

容器运行时拿到的 OCI spec 在 rootless 下会先经过 `specconv.ToRootless` 改写。最核心的是 cgroup 资源：如果 daemon 没有拿到任何 v2 controller 委托，`Linux.Resources` 与 `Linux.CgroupsPath` 会被整个清空；如果有委托，则按实际可用的 controller 逐项裁剪，并且无论哪些 controller 可用，`Devices`、`HugepageLimits`、`Network` 都会被移除（`Devices` 是 crun 在 rootless 下的限制）。同时把 `OOMScoreAdj` 抬到不低于当前进程的值——systemd v250 之后 rootless 进程不能把 OOM 分数往下调（moby#46563）：

```go
// moby daemon/internal/rootless/specconv/specconv_linux.go
func toRootless(spec *specs.Spec, v2Controllers []string, currentOOMScoreAdj int) error {
	if len(v2Controllers) == 0 {
		if spec.Linux != nil {
			// Remove cgroup settings.
			spec.Linux.Resources = nil
			spec.Linux.CgroupsPath = ""
		}
	} else {
		if spec.Linux != nil && spec.Linux.Resources != nil {
			m := make(map[string]struct{})
			for _, s := range v2Controllers {
				m[s] = struct{}{}
			}
			// Remove devices: https://github.com/containers/crun/issues/255
			spec.Linux.Resources.Devices = nil
			if _, ok := m["memory"]; !ok {
				spec.Linux.Resources.Memory = nil
			}
			if _, ok := m["cpu"]; !ok {
				spec.Linux.Resources.CPU = nil
			}
			if _, ok := m["cpuset"]; !ok {
				if spec.Linux.Resources.CPU != nil {
					spec.Linux.Resources.CPU.Cpus = ""
					spec.Linux.Resources.CPU.Mems = ""
				}
			}
			if _, ok := m["pids"]; !ok {
				spec.Linux.Resources.Pids = nil
			}
			if _, ok := m["io"]; !ok {
				spec.Linux.Resources.BlockIO = nil
			}
			if _, ok := m["rdma"]; !ok {
				spec.Linux.Resources.Rdma = nil
			}
			spec.Linux.Resources.HugepageLimits = nil
			spec.Linux.Resources.Network = nil
		}
	}

	if spec.Process != nil && spec.Process.OOMScoreAdj != nil && *spec.Process.OOMScoreAdj < currentOOMScoreAdj {
		*spec.Process.OOMScoreAdj = currentOOMScoreAdj
	}
```

同文件后面还处理宿主命名空间组合：`--pid=host` 时把 `/proc` 从 procfs 改成 `rbind`，并去掉 `/proc/*` 的只读路径；`--ipc=host` 时把 `/dev/shm` 与 `/dev/mqueue` 改成 `rbind`；在 detached-netns 模式下 `--net=host` 会把 sysfs 挂载全部移除（host netns 不属于本 userns，sysfs 不能挂），但 cgroup v2 下会保留 `/sys/fs/cgroup`，这样容器仍能看到自己的 `pids.max` 等限额文件（moby#44084）。

cgroup 驱动选择决定了上面的"有没有 v2 controller 委托"：

```go
// moby daemon/daemon_unix.go
func cgroupDriver(cfg *config.Config) string {
	if UsingSystemd(cfg) {
		return cgroupSystemdDriver
	}
	if cfg.Rootless {
		return cgroupNoneDriver
	}
	return cgroupFsDriver
}
```

只有显式配置 `native.cgroupdriver=systemd`，`UsingSystemd(cfg)` 才为真，rootless 才会走 systemd cgroup 驱动；否则 rootless 一律落到 `none`（非 rootless 才落 `cgroupfs`）。校验代码还要求 rootless + systemd 驱动必须运行在 cgroup v2（`cgroups.Unified`），否则启动报错；而 `getSysInfo` 在 systemd 驱动下会读取环境变量 `ROOTLESSKIT_PARENT_EUID`，把 cgroup 根定位到 `/user.slice/user-<uid>.slice`，配合 systemd unit 的 `Delegate=yes` 才能在用户 slice 下创建容器子 cgroup。若驱动是 `none`，`docker info` 会给出 `WARNING: Running in rootless-mode without cgroups...`，此时 `--memory`、`--cpus` 等限额会被 spec 裁剪掉，**不会生效**。

### Storage 与网络驱动选型

Linux 上 graphdriver 的候选优先级是 `overlay2` → `fuse-overlayfs` → `btrfs` → `zfs` → `vfs`（`daemon/graphdriver/driver_linux.go`）。rootless 数据目录在 `$XDG_DATA_HOME/docker`：较新内核允许非特权 userns 挂 overlay，`overlay2` 可直接使用；不允许时驱动初始化返回不支持，daemon 按优先级退到 `fuse-overlayfs`（需要 `/dev/fuse` 与 `fuse-overlayfs` 二进制，IO 经 FUSE 有额外开销），再不行才落到 `vfs`。生产上不要把高 IO 数据库放到 rootless + fuse-overlayfs 的数据目录里。

RootlessKit 的网络驱动与端口驱动在脚本注释里有一张明确的组合表（脚本本身会按已安装组件自动选第一项）：

| 网络驱动 | 端口驱动 | 说明 |
| :-- | :-- | :-- |
| `slirp4netns` | `builtin` | 已安装 slirp4netns >= v0.4.0 时的默认组合；出网慢、端口转发快 |
| `pasta` | `implicit` | 未装 slirp4netns 时优先；实验特性，需较新 pasta；端口由 pasta 自行处理，moby 侧不建 RootlessKit 端口客户端 |
| `pasta` | `pesto` | 实验，仅 IPv4，需 2026_05_07 版或更新的 pasta |
| `gvisor-tap-vsock` | `builtin` | 最后的无 SUID 回退 |
| `vpnkit` | `builtin` | 旧式组合，保留兼容 |
| `slirp4netns` | `slirp4netns` | 端口也经 slirp4netns，端口吞吐慢，脚本标注不推荐 |
| `lxc-user-nic` | `builtin` | 吞吐快，但依赖 SUID helper，实验特性 |

脚本表格还有一条脚注：`builtin` 端口驱动对源 IP 的保留能力自 RootlessKit v3.0 起可用，且要求关闭 `userland-proxy`。MTU 默认为 `slirp4netns`/`pasta`/`gvisor-tap-vsock` 65520，其余 1500；需要覆盖时设置 `DOCKERD_ROOTLESS_ROOTLESSKIT_NET`、`DOCKERD_ROOTLESS_ROOTLESSKIT_PORT_DRIVER`、`DOCKERD_ROOTLESS_ROOTLESSKIT_MTU` 等环境变量。

## Running Rootless Docker

```bash
# 1. 依赖：uidmap 提供 newuidmap/newgidmap；dbus-user-session 支撑 systemd --user；fuse-overlayfs、passt 按需
sudo apt-get install -y uidmap dbus-user-session fuse-overlayfs passt

# 2. 预检与安装：失败时按脚本提示补 /etc/subuid、/etc/subgid 或 iptables 模块
dockerd-rootless-setuptool.sh check
dockerd-rootless-setuptool.sh install

# 3. install 已创建并切换到 rootless context，直接验证
docker context ls
docker info --format '{{json .SecurityOptions}} {{.CgroupDriver}} {{.Driver}}'
systemctl --user status docker
```

- `install` 的行为取决于环境：有 `systemctl --user` 时写 user unit 并启动；没有 systemd 时只打印手动启动命令（并警告 `$XDG_RUNTIME_DIR` 需要在每次注销后手动清理）。非交互 SSH、cron 里 `XDG_RUNTIME_DIR` 常为空，需要显式 `export XDG_RUNTIME_DIR=/run/user/$(id -u)`。
- 脚本会先运行 `rootlesskit true` 做冒烟测试；Ubuntu 24.04 一类默认限制非特权 userns 的发行版（AppArmor 的 `kernel.apparmor_restrict_unprivileged_userns`）会在这里失败，需要按发行版方式放行 AppArmor profile 或调整 sysctl，`--force` 只跳过检查、不会让后续运行成功。
- 需要保持开机/无人值守运行：`sudo loginctl enable-linger "$USER"`，否则用户级 systemd 与 docker 服务会随会话退出被回收。
- 卸载用 `dockerd-rootless-setuptool.sh uninstall`，它会停用并删除 user unit、删除 `rootless` context 并切回 `default`；数据目录不会自动删除，脚本提示用 `rootlesskit rm -rf "$HOME/.local/share/docker"` 清理。

## Limitations

| 限制 | 表现 | 根因与处理 |
| :-- | :-- | :-- |
| 宿主低端口 | 发布 <1024 端口失败 | RootlessKit 以普通用户在宿主绑定，受 `net.ipv4.ip_unprivileged_port_start` 约束；用高位端口 + 反代，或在宿主调低该 sysctl |
| 网络吞吐 | 出网延迟高、吞吐低于 rootful | 容器流量经 slirp4netns/pasta 用户态协议栈；pasta 通常优于 slirp4netns，gvisor-tap-vsock 更慢 |
| 宿主回环访问 | 容器访问 `10.0.2.2:port` 不通 | `--disable-host-loopback` 默认开启；让宿主服务监听非回环地址，或显式关闭该开关并接受风险 |
| 存储回退 | overlay2 不可用，退回 fuse-overlayfs | 内核不允许非特权 userns overlay；需要 `/dev/fuse`，IO 路径多一层 FUSE，高 IO 负载性能下降 |
| cgroup 限额 | `--memory`/`--cpus` 不生效，`docker info` 提示无 cgroups | 默认 cgroup 驱动为 `none`；需 cgroup v2 + systemd 用户会话 + `native.cgroupdriver=systemd` + unit 的 `Delegate=yes` |
| 宿主命名空间 | `--pid=host`/`--ipc=host` 挂载方式不同；`--net=host` 下 `/sys` 被移除 | userns 能力限制下的 spec 改写；依赖 `/sys/class/net` 等路径的程序会受影响 |
| 特权容器与设备 | `--privileged` 也拿不到宿主 root 能力 | 容器 root 只在本 userns 内有 caps；设备 cgroup、挂载类型、内核模块仍受限 |
| host 侧可观测性 | 宿主 `iptables`/`ip` 看不到容器网络与 Docker 链 | 规则和 bridge 在 detached netns 里；需进入 RootlessKit 命名空间排查 |
| userns 限制 | 启动或 `rootlesskit true` 失败 | 发行版可能限制非特权 userns（AppArmor、sysctl）；CI 环境尤其常见 |

## Docker Desktop and WSL2

Docker Desktop 不是 rootless：它在宿主机上起一台 Linux VM，普通 dockerd 跑在 VM 里，隔离边界是 VM 而不是 user namespace。WSL 2 后端下 Desktop 与其它发行版共用同一台 utility VM；Windows 原生容器则走另一套 HCS/HNS 栈。三种 VMM 的对比、WSL 集成与 context、Windows 容器的 process / Hyper-V 隔离和 HNS 网络见 [Docker Desktop 与 Windows 容器](/docs/CS/Container/Docker/desktop.md)。

## Rootless in Kubernetes

- K8s 节点上并不用 rootless Docker 跑工作负载；需要更低权限时通常是 containerd/CRI-O 的 user namespace 或 rootless containerd 路径，限制与上面类似：网络插件、cgroup 委托、低端口都需要单独配置。
- 如果只是想让 rootful daemon 的容器进程不以宿主 root 身份运行，Docker 自带的是 **userns-remap** 模式，而不是 rootless daemon；两者区别与配置见 [Docker 安全](/docs/CS/Container/Docker/security.md)。需要更强隔离边界时用 [沙箱运行时](/docs/CS/Container/Sandboxes.md)。

## Production Practices

**systemd override 与网络驱动**：`dockerd-rootless-setuptool.sh` 生成的是用户级 `docker.service`，要改 RootlessKit 参数不要直接编辑 unit 文件，而是放 drop-in（脚本头部给出的示例）：

```ini
# ~/.config/systemd/user/docker.service.d/override.conf
[Service]
Environment="DOCKERD_ROOTLESS_ROOTLESSKIT_NET=pasta"
Environment="DOCKERD_ROOTLESS_ROOTLESSKIT_PORT_DRIVER=implicit"
```

改完执行 `systemctl --user daemon-reload && systemctl --user restart docker`。只有需要固定组合时才写 override：脚本默认会按环境自动选 `slirp4netns`/`pasta` 和 `builtin`/`implicit`；手动把 `pasta` 与 `builtin` 组合、或把 `slirp4netns` 与其同名端口驱动组合，都可能丢吞吐或 IPv6 支持。

**打开 cgroup 限额**：在 `~/.config/docker/daemon.json` 加：

```json
{
  "exec-opts": ["native.cgroupdriver=systemd"]
}
```

前提是系统以 cgroup v2 启动、用户级 systemd 在跑、unit 带 `Delegate=yes`。重启后 `docker info --format '{{.CgroupDriver}}'` 应显示 `systemd`，且 `docker info` 不再出现 "Running in rootless-mode without cgroups" 警告；否则 `--memory`、`--cpus`、`--pids-limit` 等限额会被 `ToRootless` 裁掉。

**标准化安装与巡检（单用户开发机 / CI runner）**：

```bash
sudo apt-get install -y uidmap dbus-user-session fuse-overlayfs passt
grep "$USER" /etc/subuid /etc/subgid          # 确认区间存在且不与其他用户重叠
dockerd-rootless-setuptool.sh check
dockerd-rootless-setuptool.sh install
sudo loginctl enable-linger "$USER"
docker info | grep -i rootless                # SecurityOptions 应包含 rootless
docker info --format '{{.Driver}} {{.CgroupDriver}}'
systemctl --user show docker -p Delegate      # Delegate=yes
journalctl --user -u docker -n 80 --no-pager  # 启动日志：应看到 Running with RootlessKit integration
```

- `XDG_RUNTIME_DIR` 必须存在且可写；systemd 用户会话会自动创建，SSH 非交互、cron、CI 容器里要显式导出或由 runner 注入。
- 排查 detached netns：`dockerd-rootless-setuptool.sh nsenter` 会进入 RootlessKit 子进程的 mount+user namespace，但脚本刻意不替你进 detached netns（它会检查 `$XDG_RUNTIME_DIR/dockerd-rootless/netns` 是否存在来决定是否加 `-n`）；要查看里面的规则，先进入 RootlessKit 命名空间，再进入该 netns 路径执行 `iptables -t nat -L` / `ip addr`。
- 升级 rootlesskit、slirp4netns/passt、dockerd 后执行 `systemctl --user daemon-reload && systemctl --user restart docker`；变更 `daemon.json` 或 override 后同样要重启并检查 `docker info` 的 warning。

**CI 中运行**：GitLab Runner / GitHub Actions 的 unprivileged job 里跑 rootless docker 至少需要三件事：允许非特权 userns（宿主的 AppArmor/sysctl 放行）、给 runner 用户分配 subuid/subgid 区间、`/dev/fuse` 可用。作业容器里再套一层 rootless（rootless Docker-in-Docker）还要额外 userns 嵌套与权限，门槛更高；很多 CI 直接用受控节点上的 rootful dockerd，或改用 Buildah / kaniko 这类无 daemon 构建。给 CI 的 runner 用户不要复用开发账号。

**安全边界**：rootless 把"容器逃逸 = 宿主 root"降为"= 宿主普通用户"，但仍共享内核攻击面；rootless 的 docker socket 归该用户所有，能访问它就能以该用户身份操作 Docker（等价于该用户的文件权限），不要把它挂进不可信容器，也不要因为 rootless 就允许 `--privileged` 或任意挂载 `~`、`.ssh`。需要更强隔离时上 [沙箱运行时](/docs/CS/Container/Sandboxes.md)。

**不适合 rootless 的场景**：需要真实宿主 root 能力（发布低端口、设备直通、内核模块）、高 IO 数据库、依赖 cgroup v1、或运行环境禁止非特权 userns。遇到这些用 rootful daemon + userns-remap（见 [Docker 安全](/docs/CS/Container/Docker/security.md)）或独立沙箱/VM。

## Pitfalls

- **找不到 socket**：rootless 的 socket 在 `$XDG_RUNTIME_DIR/docker.sock`；`install` 会创建并切换到 `rootless` context，但环境变量 `DOCKER_HOST` 优先级高于 context，残留的 `DOCKER_HOST` 会让你连到旧的 rootful/其它 daemon。
- **`docker info` 没写 rootless**：先确认 `DOCKER_HOST`/context 指向的是不是 `$XDG_RUNTIME_DIR/docker.sock` 对应的 daemon。
- **install 中止**：见到 `Aborting because rootful Docker (/var/run/docker.sock) is running and accessible` 说明宿主已有 rootful daemon 在跑，确认要并存再加 `--force`；见到与 `containerd-rootless.sh` 冲突则先停掉另一个 rootless 守护进程并清理 `$XDG_RUNTIME_DIR/containerd-rootless`。
- **subuid 区间冲突**：多用户机器上 `/etc/subuid` 区间重叠会让 `newuidmap`/`newgidmap` 失败；`grep $USER /etc/subuid /etc/subgid` 核对，区间要唯一且足够覆盖容器内需要映射的 uid。
- **端口发布了却访问不到**：先在 detached netns 里确认 DNAT/代理，再查宿主侧 RootlessKit 监听；低端口失败看宿主 `net.ipv4.ip_unprivileged_port_start`；访问宿主回环失败看 `--disable-host-loopback`。
- **cgroup 限额不生效**：看 `docker info` 的 cgroup 警告与 `.CgroupDriver`；只改 `daemon.json` 不重启、或系统仍是 cgroup v1，都不会生效。
- **CI 里用 rootless**：容器内再跑 rootless docker 需要嵌套 userns 与 `/dev/fuse`，很多 CI 直接用宿主 rootful dockerd 或改为无 docker 构建（Buildah/kaniko），工程量更小。
- **把 rootless 当安全银弹**：rootless 不替代 seccomp、AppArmor、只读挂载与最小权限；用户命名空间本身仍是内核攻击面，敏感宿主目录不要挂进容器。

## Reading Order

- 映射与命名空间原理：读 [Namespace](/docs/CS/OS/Linux/namespace.md)、[Docker 安全](/docs/CS/Container/Docker/security.md)。
- 运行时链路与 rootless 路径：读 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)。
- 端口、bridge 与防火墙规则：读 [Docker 网络](/docs/CS/Container/Docker/net.md)。
- 存储驱动回退与数据目录：读 [Docker 存储](/docs/CS/Container/Docker/storage.md)。
- 对比无 daemon 的 rootless 实现：读 [Podman](/docs/CS/Container/Podman/Podman.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)
- [Docker 运行时](/docs/CS/Container/Docker/runtime.md)
- [Docker 网络](/docs/CS/Container/Docker/net.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [Podman](/docs/CS/Container/Podman/Podman.md)

## References

1. [Rootless mode — Docker Docs](https://docs.docker.com/engine/security/rootless/)
2. [RootlessKit — GitHub](https://github.com/rootless-containers/rootlesskit)
3. [slirp4netns — GitHub](https://github.com/rootless-containers/slirp4netns)
4. [passt / pasta — Official site](https://passt.top/)
5. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)
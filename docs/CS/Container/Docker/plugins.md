## Introduction

插件（plugin）是 dockerd 的扩展点：当内置驱动覆盖不了需求时，daemon 把某一类能力（卷挂载、网络、日志、API 鉴权）委托给一个**由HTTP/JSON over unix socket** 通信的外部组件。关键约束是**同步调用**：容器创建、卷挂载、写一条日志、过一个 API 请求都会在关键路径上等插件返回，所以插件慢、挂或配错，表现出来往往不是"插件坏了"，而是容器起不来、日志写不进、API 很慢。

插件有两代：**v1** 是管理员在宿主机上自行部署的独立进程（监听 socket 或写一个 spec 文件声明地址）；**v2** 以镜像形式分发，由 daemon 解包到 `<data-root>/plugins/<id>/rootfs`，以容器方式托管运行（containerd 的 `plugins.moby` namespace），安装时逐项确认所需权限。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；源码片段取自 moby 模块快照 `v2.0.0-beta.31`（Engine 29 线）。v2 插件通过 containerd 启动，containerd 基线 v2.4.2。v1 插件接口与报文格式沿用多年，未随 Engine 大版本变化。

![Docker 插件：从安装到被 daemon 调用](img/plugins-flow.svg)

<p style="text-align: center;">图 1. 从左到右：发布物 → 安装与启用 → 运行形态 → daemon 侧发现 → 四类接入点；下方是 v1 与 v2 的分野及共同约束。</p>

## The Four Extension Points

| 插件类型 | 实现名（Implements） | 被谁调用 | 典型用途 | 失败时的影响 |
| :-- | :-- | :-- | :-- | :-- |
| **Volume** | `VolumeDriver` | daemon/volume/drivers | NFS、云盘、共享存储、加密卷 | `docker run` 建卷/挂卷失败；已运行容器 IO 报错 |
| **Network** | `NetworkDriver` | libnetwork | 自定义网络（SDN、多宿主、特殊 ACL） | 网络/端点创建失败，容器启动失败 |
| **Logging** | `LogDriver` | daemon/logger | 远端日志（Splunk、S3、自定义采集） | 日志 FIFO 写满后容器写入阻塞 |
| **Authorization** | `authz` | pkg/authorization 中间件 | 细粒度鉴权、审计、拒绝越权请求 | 每个 API 请求被拒（fail-closed）或延迟 |

构建、镜像分发不是插件点：BuildKit 前端、Buildx 与 registry 属于引擎外部或独立进程。

## Discovery and Handshake

v1 插件不需要注册，daemon 按名字在固定的几个位置查找：unix socket 必须在 `/run/docker/plugins/` 下，声明地址的 spec 文件在 `/etc/docker/plugins/` 或 `/usr/lib/docker/plugins/`。找到后客户端调用 `Plugin.Activate` 做握手，插件返回它实现的子系统列表：

```go
// moby pkg/plugins/plugins.go
func (p *Plugin) activateWithLock() error {
	c, err := NewClient(p.Addr, p.TLSConfig)
	if err != nil {
		return err
	}
	p.client = c

	m := new(Manifest)
	if err = p.client.Call("Plugin.Activate", nil, m); err != nil {
		return err
	}

	p.Manifest = m
	return nil
}
```

`Get(name, imp)` 再检查插件声明的 `Manifest.Implements` 是否包含请求的类型，不匹配就返回 `ErrNotImplements`：

```go
// moby pkg/plugins/plugins.go
// Get returns the plugin given the specified name and requested implementation.
func Get(name, imp string) (*Plugin, error) {
	if name == "" {
		return nil, errors.New("Unable to find plugin without name")
	}
	pl, err := get(name)
	if err != nil {
		return nil, err
	}
	if err := pl.waitActive(); err == nil && pl.implements(imp) {
		log.G(context.TODO()).Debugf("%s implements: %s", name, imp)
		return pl, nil
	}
	return nil, fmt.Errorf("%w: plugin=%q, requested implementation=%q", ErrNotImplements, name, imp)
}
```

- 插件查找失败会退避重试（`loadWithRetry` 带指数退避），因为插件进程可能与 daemon 并行启动，socket 还没就绪。
- 同一个进程可以同时实现多个子系统，靠 `Manifest.Implements` 里的多个名字声明；`Storage` 这一层按名字缓存已激活插件，避免每次调用都重新握手。
- 握手走的是 HTTP 承载的 JSON-RPC 风格报文：`POST /Plugin.Activate`，之后每个方法就是一个 `POST /<Implements>.<Method>`，地址是 unix socket 或 spec 里写的地址。daemon 侧可以用 `docker info` 的 `Plugins` 一节查看已发现的 Volume/Network/Log/Authorization 插件。

## Volume Plugins: The VolumeDriver Contract

卷插件需要实现七个方法，接口定义同时是生成代理代码的输入：

```go
// moby daemon/volume/drivers/extpoint.go
type volumeDriver interface {
	// Create a volume with the given name
	// pluginrpc-gen:timeout-type=long
	Create(name string, opts map[string]string) (err error)
	// Remove the volume with the given name
	// pluginrpc-gen:timeout-type=short
	Remove(name string) (err error)
	// Path returns the mountpoint of the given volume.
	// pluginrpc-gen:timeout-type=short
	Path(name string) (mountpoint string, err error)
	// Mount the given volume and return the mountpoint
	// pluginrpc-gen:timeout-type=long
	Mount(name, id string) (mountpoint string, err error)
	// Unmount the given volume
	// pluginrpc-gen:timeout-type=short
	Unmount(name, id string) (err error)
	// List lists all the volumes known to the driver
	// pluginrpc-gen:timeout-type=short
	List() (volumes []*proxyVolume, err error)
	// Get retrieves the volume with the requested name
	// pluginrpc-gen:timeout-type=short
	Get(name string) (volume *proxyVolume, err error)
	// Capabilities gets the list of capabilities of the driver
	// pluginrpc-gen:timeout-type=short
	Capabilities() (capabilities volume.Capability, err error)
}
```

每个方法都被生成成一次带超时的 RPC 调用：`Create`/`Mount` 是 slow 调用（2 分钟），其余是短调用（1 分钟）；插件返回结构里的 `Err` 字符串会转成 Go error：

```go
// moby daemon/volume/drivers/proxy.go
// Create a volume with the given name
func (pp *volumeDriverProxy) Create(name string, opts map[string]string) (err error) {
	var (
		req volumeDriverProxyCreateRequest
		ret volumeDriverProxyCreateResponse
	)

	req.Name = name
	req.Opts = opts

	if err = pp.CallWithOptions("VolumeDriver.Create", req, &ret, plugins.WithRequestTimeout(longTimeout)); err != nil {
		return
	}

	if ret.Err != "" {
		err = errors.New(ret.Err)
	}

	return
}
```

- **调用时机**：`docker volume create --driver <插件名>` 触发 `Create`；容器启动时 `Mount(name, id)` 拿到宿主挂载点，daemon 再把它作为 bind/volume 挂进容器；容器停止时 `Unmount`。插件需要把挂载点放在 daemon 与容器都能访问的宿主路径上。
- **零值与空名**：卷名在 daemon 侧唯一，`Mount` 的第二个参数是容器 ID，插件应保证同一卷可以被多个容器以不同挂载点挂载或明确拒绝；`Capabilities` 里可声明 `Scope` 等能力。
- **v2 卷插件的特殊点**：插件容器使用 `PropagatedMount` 时，daemon 用 `rbind,rshared` 把插件的挂载传播回宿主，挂载点才能被容器看到；这也是 v2 卷插件权限里最需要盯的一项。

## Network and Logging Drivers

**网络插件**由 libnetwork 的 remote driver 适配：插件激活后，daemon 调用 `GetCapabilities` 协商能力（尤其 `DataScope` 是 local 还是 global，global 才注册网络分配器），之后把 `CreateNetwork`/`CreateEndpoint`/`Join`/`Leave`/`DeleteEndpoint` 等方法转成对插件的 RPC。插件只处理网络操作，veth、Namespace 之类的数据面由插件自己或 libnetwork 准备好。

**日志插件**的协议与卷不同：daemon 不为每条日志发一次 RPC，而是创建一条 FIFO，把 FIFO 的路径（宿主视角 `/run/docker/logging/<id>`）传给插件的 `StartLogging`，之后 daemon 把日志条目编码后写入 FIFO，插件从 FIFO 读：

```go
// moby daemon/logger/plugin_unix.go
func openPluginStream(a *pluginAdapter) (io.WriteCloser, error) {
	// Make sure to also open with read (in addition to write) to avoid broken pipe errors on plugin failure.
	// It is up to the plugin to keep track of pipes that it should re-attach to, however.
	// If the plugin doesn't open for reads, then the container will block once the pipe is full.
	f, err := fifo.OpenFifo(context.Background(), a.fifoPath, unix.O_RDWR|unix.O_CREAT|unix.O_NONBLOCK, 0o700)
	if err != nil {
		return nil, errors.Wrapf(err, "error creating i/o pipe for log plugin: %s", a.Name())
	}
	return f, nil
}
```

这个实现里有两个生产上很关键的点：

- daemon 以 `O_RDWR|O_NONBLOCK` 打开 FIFO，插件进程重启或短暂故障时写端不会立刻 `EPIPE`，但**插件不读，FIFO 写满后容器写 stdout/stderr 就会阻塞**——日志驱动插件的可用性直接等于业务容器写日志的可用性。
- 条目编码由 `logdriver.NewLogEntryEncoder` 完成；插件若声明支持 `ReadLogs`（`Capabilities`），`docker logs` 才会走插件读日志，否则 `docker logs` 不可用，与内置远端驱动的边界一致。

## Authorization Plugins: Intercepting the API

授权插件挂在 API 中间件链的**最外层**（`--authorization-plugin` 配置；Engine 的中间件注册顺序使最后注册的 authz 最先执行，见 [Docker Engine API](/docs/CS/Container/Docker/api.md)）。它接收每个 HTTP 请求的描述并可在请求前后两次决策：

```go
// moby pkg/authorization/middleware.go
// WrapHandler returns a new handler function wrapping the previous one in the request chain.
func (m *Middleware) WrapHandler(handler func(ctx context.Context, w http.ResponseWriter, r *http.Request, vars map[string]string) error) func(ctx context.Context, w http.ResponseWriter, r *http.Request, vars map[string]string) error {
	return func(ctx context.Context, w http.ResponseWriter, r *http.Request, vars map[string]string) error {
		plugins := m.getAuthzPlugins()
		if len(plugins) == 0 {
			return handler(ctx, w, r, vars)
		}

		user := ""
		userAuthNMethod := ""

		// Default authorization using existing TLS connection credentials
		// FIXME: Non trivial authorization mechanisms (such as advanced certificate validations, kerberos support
		// and ldap) will be extracted using AuthN feature, which is tracked under:
		// https://github.com/moby/moby/pull/20883
		if r.TLS != nil && len(r.TLS.PeerCertificates) > 0 {
			user = r.TLS.PeerCertificates[0].Subject.CommonName
			userAuthNMethod = "TLS"
		}

		authCtx := NewCtx(plugins, user, userAuthNMethod, r.Method, r.RequestURI)

		if err := authCtx.AuthZRequest(w, r); err != nil {
			log.G(ctx).Errorf("AuthZRequest for %s %s returned error: %s", r.Method, r.RequestURI, err)
			return err
		}

		rw := NewResponseModifier(w)

		var errD error

		if errD = handler(ctx, rw, r, vars); errD != nil {
			log.G(ctx).Errorf("Handler for %s %s returned error: %s", r.Method, r.RequestURI, errD)
		}

		// There's a chance that the authCtx.plugins was updated. One of the reasons
		// this can happen is when an authzplugin is disabled.
		plugins = m.getAuthzPlugins()
		if len(plugins) == 0 {
			log.G(ctx).Debug("There are no authz plugins in the chain")
			return nil
		}

		authCtx.plugins = plugins

		if err := authCtx.AuthZResponse(rw, r); errD == nil && err != nil {
			log.G(ctx).Errorf("AuthZResponse for %s %s returned error: %s", r.Method, r.RequestURI, err)
			return err
		}

		if errD != nil {
			return errD
		}

		return nil
	}
}
```

- **请求阶段**：中间件把 `User`（TLS 客户端证书的 CN）、`UserAuthNMethod`、`RequestMethod`、`RequestURI` 以及原始请求体（`RequestBody`）打包，调用插件的 `AuthZPlugin.AuthZReq`；插件返回非空 `Err` 或 `Allow=false` 时请求直接失败，处理函数根本不会执行。
- **响应阶段**：处理函数写入的不是原始 `ResponseWriter`，而是 `NewResponseModifier(w)` 包装过的版本；处理完成后把状态码、响应头、响应体交给 `AuthZPlugin.AuthZRes`，插件可以再拒绝或调整，最后才真正写给客户端。
- **动态生效**：daemon reload 时授权插件列表可以热更新（`SetPlugins`），正在处理中的请求也会在下一次读取插件列表时看到新值；插件数量为零时中间件直接透传，不产生额外开销。
- **fail-closed**：插件不可用、超时或返回错误，请求直接失败——这是安全语义，但也意味着授权插件是 API 可用性的单点，必须多副本或带本地缓存/超时设计。

## Managed Plugins (v2): Rootfs, OCI Spec and Privileges

v2 插件把插件本体做成一个镜像推到 registry，安装时 daemon 拉取并解开：`<data-root>/plugins/<id>/config.json` 记录插件配置与启用状态，`<data-root>/plugins/<id>/rootfs` 是插件文件系统；启用后由 daemon 生成一份 OCI spec，交给 containerd 在 `plugins.moby` namespace 里作为容器运行。生成 spec 的入口是 `InitSpec`，其中一段揭示了插件运行时目录是怎么暴露给插件的：

```go
// moby daemon/pkg/plugin/v2/plugin_linux.go
	execRoot = filepath.Join(execRoot, p.PluginObj.ID)
	if err := os.MkdirAll(execRoot, 0o700); err != nil {
		return nil, errors.WithStack(err)
	}

	if p.PluginObj.Config.PropagatedMount != "" {
		pRoot := filepath.Join(filepath.Dir(p.Rootfs), "propagated-mount")
		s.Mounts = append(s.Mounts, specs.Mount{
			Source:      pRoot,
			Destination: p.PluginObj.Config.PropagatedMount,
			Type:        "bind",
			Options:     []string{"rbind", "rw", "rshared"},
		})
		s.Linux.RootfsPropagation = "rshared"
	}

	mounts := append(p.PluginObj.Config.Mounts, plugin.Mount{
		Source:      &execRoot,
		Destination: defaultPluginRuntimeDestination,
		Type:        "bind",
		Options:     []string{"rbind", "rshared"},
	})
```

- 每插件独立的 `execRoot` 以 `rbind,rshared` 挂到插件内的 `/run/docker/plugins`（`defaultPluginRuntimeDestination`），插件把 socket 监听在这个目录下；daemon 之后连的就是该目录里的 socket 文件，由插件配置里的 `Interface.Socket` 指定文件名。
- `PropagatedMount` 非空时，daemon 额外把 `<rootfs 上级>/propagated-mount` 以 `rbind,rw,rshared` 挂进插件，并把 rootfs propagation 设为 `rshared`，这样插件在容器内做 mount 能传播回宿主。卷插件需要这个能力，也意味着它拿到了宿主挂载传播权。
- 其余 spec 字段来自插件配置：`Network.Type == "host"` 时移除 network namespace、`PidHost`/`IpcHost` 移除对应 namespace、设备与 capabilities 按配置追加；`AllowAllDevices` 直接给 `rwm` 的设备 cgroup 放行；rootless 下还会改写挂载标志与 rootless spec。daemon 侧还会用 `modifyRuntimeSpec` 钩子补平台差异。

安装 v2 插件时 `docker plugin install` 会把插件请求的权限逐项列出来让用户确认，这份清单正是由 `computePrivileges` 从插件配置推导的：

```go
// moby daemon/pkg/plugin/backend_linux.go
func computePrivileges(c plugin.Config) plugin.Privileges {
	var privileges plugin.Privileges
	if c.Network.Type != "null" && c.Network.Type != "bridge" && c.Network.Type != "" {
		privileges = append(privileges, plugin.Privilege{
			Name:        "network",
			Description: "permissions to access a network",
			Value:       []string{c.Network.Type},
		})
	}
	if c.IpcHost {
		privileges = append(privileges, plugin.Privilege{
			Name:        "host ipc namespace",
			Description: "allow access to host ipc namespace",
			Value:       []string{"true"},
		})
	}
	if c.PidHost {
		privileges = append(privileges, plugin.Privilege{
			Name:        "host pid namespace",
			Description: "allow access to host pid namespace",
			Value:       []string{"true"},
		})
	}
	for _, mnt := range c.Mounts {
		if mnt.Source != nil {
			privileges = append(privileges, plugin.Privilege{
				Name:        "mount",
				Description: "host path to mount",
				Value:       []string{*mnt.Source},
			})
		}
	}
	for _, device := range c.Linux.Devices {
		if device.Path != nil {
			privileges = append(privileges, plugin.Privilege{
				Name:        "device",
				Description: "host device to access",
				Value:       []string{*device.Path},
			})
		}
	}
	if c.Linux.AllowAllDevices {
		privileges = append(privileges, plugin.Privilege{
			Name:        "allow-all-devices",
			Description: "allow 'rwm' access to all devices",
			Value:       []string{"true"},
		})
	}
	if len(c.Linux.Capabilities) > 0 {
		privileges = append(privileges, plugin.Privilege{
			Name:        "capabilities",
			Description: "list of additional capabilities required",
			Value:       c.Linux.Capabilities,
		})
	}

	return privileges
}
```

- 清单只覆盖六类：非默认网络、host IPC、host PID、宿主路径挂载、指定设备、全部设备、额外 capabilities。它们都是**宿主级**权限，插件本质上是以 root 运行的宿主组件，不是沙箱里的应用。
- 安装后用 `docker plugin ls` / `docker plugin inspect` 看 `Enabled` 与 `Settings`；改参数在 `disable` 之后用 `docker plugin set`，再 `enable`。插件被容器/卷引用时引用计数非零，`disable`/`remove` 会被拒绝，先清理引用再下线。

## Plugin Boundaries and Alternatives

| 需求 | 插件方案 | 不写插件的替代 |
| :-- | :-- | :-- |
| 共享存储卷 | VolumeDriver 插件（NFS/云盘/CSI 适配） | 宿主机预挂载后用 bind 或 `local` 驱动的 volume 选项；K8s 场景用 CSI |
| 自定义网络 | NetworkDriver 插件 | 用内置 bridge/macvlan/ipvlan/overlay 组合；跨节点网络交给编排器 |
| 远端日志 | LogDriver 插件 | json-file/local + 节点采集器（Fluent Bit/Vector/Promtail）读文件或 journald |
| API 鉴权审计 | authz 插件 | 不直接暴露 socket，前置 socket proxy/网关做白名单与审计 |
| 构建与分发 | 不是插件点 | BuildKit 前端、Buildx builder、registry 中间件（见构建链分册） |

选择顺序：**能用内置驱动加外部采集/代理解决就不写插件**；确实需要插件时优先 volume 与 authz，网络与日志插件对数据面可用性影响最大，要按核心组件标准运维。

## Production Practices

**选型与权限**：

- 安装前逐项审 `computePrivileges` 清单：拒绝 `allow-all-devices`、host PID/IPC 网络，只给必须的宿主路径与 capability；用一个专用低权限账号与最小配置，不把插件当"免检扩展"。
- v2 插件按 digest 固定镜像与版本，升级前在预发验证 `disable → upgrade → enable` 与数据兼容；升级卷插件前先做卷备份，避免新版本挂载语义变化导致数据不可读。
- v1 插件由宿主管理员部署：socket 放在 `/run/docker/plugins/`，权限只允许 root 访问；用 systemd 管理、设置 `Restart=always`，并把插件日志接入现有采集。

**可用性与容量**：

- 卷插件在 `Create`/`Mount` 路径上设监控与超时预算（slow 调用 2 分钟才超时，业务会长时间卡在容器创建）；`docker run` 卡在 `Creating` 先 `docker plugin ls` 与插件日志。
- 日志插件：确保插件消费速度跟得上，FIFO 满会反压到业务容器；对吞吐大的节点优先用「json-file/local + 采集器」而不是日志插件直连；插件重启窗口内的日志可能丢失，关键合规日志双写或落盘。
- 授权插件：按 API 延迟预算控制插件耗时（每次请求一次或两次 RPC），插件自身要做高可用与超时降级；不要把需要读大请求体的插件放在高吞吐 API 路径上。变更插件配置用 reload 并先在预发验证 `docker info` 与关键 API。
- 网络插件：只给需要的网络使用，节点升级/重启后确认插件先于容器恢复；监控插件控制面的延迟与错误率。

**变更与下线**：

- 下线插件前 `docker plugin ls`、`docker volume ls -f driver=<名>`、`docker network ls -f driver=<名>` 确认无引用；`disable` 观察一个维护窗口再 `remove`。
- 记录每个插件负责的对象与负责人；节点重建时 v2 插件 rootfs 与配置在 `<data-root>/plugins`，迁移数据目录时一并保留或在节点上重新 `docker plugin install`。
- 不使用插件时不要保留在 `--authorization-plugin`、daemon.json 或默认日志驱动配置里，避免隐式依赖。

## Pitfalls

- **插件未激活就调用**：`Plugin.Activate` 握手失败或未声明对应子系统，报 `Plugin does not implement the requested driver`；先确认插件进程/socket 与 `Implements` 名字。
- **v2 插件不是沙箱**：它运行在宿主级权限下，配置了 host PID/IPC、宿主挂载或额外 capabilities 后，等于把对应宿主能力交给插件；权限清单要逐项看。
- **v2 rootfs 与配置在 `/var/lib/docker/plugins`**：清理 data-root、迁移宿主时漏掉它，插件需要重新安装；直接删目录不是卸载插件的正确方式（先 `docker plugin disable && docker plugin rm`）。
- **日志 FIFO 反压**：插件不读或读得慢，FIFO 写满后容器写日志阻塞；`O_NONBLOCK` 打开只是避免插件退出瞬间的 `EPIPE`，不是不阻塞的保证。
- **卷插件挂载点权限与 SELinux**：插件返回的宿主路径需要容器可访问，SELinux 宿主还要正确的 `:z`/`:Z` 标签，否则容器报 `Permission denied`。
- **授权插件的顺序与 fail-closed**：authz 在最外层，插件错误或不可用会直接拒绝请求（包括版本校验都不会走到）；生产要先做容量与故障演练。
- **引用计数阻止下线**：仍有容器/卷/网络引用时 `docker plugin disable` 会失败，这是保护不是 bug；先清理引用。

## Reading Order

- 插件挂在哪些 API 与请求链路上：读 [Docker Engine API](/docs/CS/Container/Docker/api.md)。
- 卷的使用与排障：读 [Docker 存储](/docs/CS/Container/Docker/storage.md)；日志驱动选型与轮转：读 [Docker 日志](/docs/CS/Container/Docker/logging.md)；网络模式：读 [Docker 网络](/docs/CS/Container/Docker/net.md)。
- 插件权限与容器权限的对应关系：读 [Docker 安全](/docs/CS/Container/Docker/security.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker Engine API](/docs/CS/Container/Docker/api.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [Docker 日志](/docs/CS/Container/Docker/logging.md)
- [Docker 网络](/docs/CS/Container/Docker/net.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)

## References

1. [Docker Engine: Plugins — Docker Docs](https://docs.docker.com/engine/extend/)
2. [Authorization plugins — Docker Docs](https://docs.docker.com/engine/extend/plugins_authorization/)
3. [Volume plugins — Docker Docs](https://docs.docker.com/engine/extend/plugins_volume/)
4. [Logging plugins — Docker Docs](https://docs.docker.com/engine/extend/plugins_logging/)
5. [Network plugins — Docker Docs](https://docs.docker.com/engine/extend/plugins_network/)
6. [moby/pkg/plugins — GitHub](https://github.com/moby/moby/tree/master/pkg/plugins)
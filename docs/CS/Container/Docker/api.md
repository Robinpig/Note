## Introduction

Docker 对外的契约不是一个 Go 库，而是 dockerd 监听的 **HTTP API（Engine API）**：`docker` CLI、Compose、buildx 与各语言 SDK 都是它的客户端。理解这一层，才能解释三件事：为什么客户端版本过旧会被直接拒绝、为什么 `exec -it` 经过某些代理会断开、为什么 `docker events` 会漏掉较早的事件而 `docker stats` 只在有人订阅时才采样。

一次 API 请求在 daemon 内的固定路线是：**listener → 全局中间件（授权插件 → API 版本校验 → experimental）→ gorilla/mux 路由 → 路由处理器 → backend 接口 → daemon 对象**。返回形态只有三类：一次性 JSON、保持连接的流（events / logs / stats）、以及把连接劫持后的原始字节流（attach / exec）。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；API 最低版本 **1.44**（Moby v25 起移除更老版本），最高版本随 daemon 发布；源码片段取自 moby 模块快照 `v2.0.0-beta.31`（Engine 29 线）。低于最低版本或高于 daemon 支持上限的请求会被中间件拒绝。

![Engine API 请求路径：路由、中间件、处理器与三类响应](img/api-flow.svg)

<p style="text-align: center;">图 1. 从左到右：客户端 → 监听与路由 → 中间件链 → 路由处理器 → daemon 后端；下方是三种响应形态。</p>

## Transport: Socket, TCP and h2c

守护进程默认只监听本地 unix socket（`/var/run/docker.sock`），也可以监听 TCP 或经 `ssh://` 隧道访问；客户端的 `-H`、`DOCKER_HOST`、`docker context` 决定连哪个端点，排障入口见 [Docker CLI](/docs/CS/Container/Docker/cli.md)。Engine 29 的 API server 同时打开 HTTP/1、HTTP/2 与 h2c（非 TLS 的 HTTP/2），并把 mux 挂在同一个 `http.Server` 上：

```go
// moby daemon/command/daemon.go
	// Enable HTTP/1, HTTP/2 and h2c on the HTTP server. h2c won't be used for *tls.Conn listeners, and HTTP/2 won't be
	// used for non-TLS connections.
	var p http.Protocols
	p.SetHTTP1(true)
	p.SetHTTP2(true)
	p.SetUnencryptedHTTP2(true)

	routers := buildRouters(routerOptions{
		features: d.Features,
		daemon:   d,
		cluster:  c,
		builder:  b,
	})
	gs := newGRPCServer(ctx)
	b.backend.RegisterGRPC(gs)
	// Publish extension gRPC services on the API socket.
	extProxy, err := d.ExposeExtensionServices(gs)
	if err != nil {
		return err
	}
	httpServer.Protocols = &p
	handler := newHTTPHandler(ctx, gs, extProxy, apiServer.CreateMux(ctx, routers...))
	httpServer.Handler = handler
```

注意最后一行：同一个 handler 既服务 REST 路由，也服务挂在同一 socket 上的扩展 gRPC 服务。socket 文件属主是 root，所以能连上 socket 就等同于拥有宿主 root 权限——这个边界见 [Docker 安全](/docs/CS/Container/Docker/security.md)。

## Routing: One Route Table, Two Path Prefixes

路由声明由三样东西组成：`Router` 返回一组 `Route`，每条 `Route` 提供 HTTP 方法、路径与一个统一签名的处理函数 `httputils.APIFunc`。`CreateMux` 把每个 router 的每条路由**注册两次**：一次带 `/v{version:[0-9.]+}` 前缀，一次不带：

```go
// moby daemon/server/server.go
// CreateMux returns a new mux with all the routers registered.
func (s *Server) CreateMux(ctx context.Context, routers ...router.Router) *mux.Router {
	log.G(ctx).Debug("Registering routers")
	m := mux.NewRouter()
	for _, apiRouter := range routers {
		for _, r := range apiRouter.Routes() {
			if ctx.Err() != nil {
				return m
			}
			log.G(ctx).WithFields(log.Fields{"method": r.Method(), "path": r.Path()}).Debug("Registering route")
			f := s.makeHTTPHandler(r)
			m.Path(versionMatcher + r.Path()).Methods(r.Method()).Handler(f)
			m.Path(r.Path()).Methods(r.Method()).Handler(f)
		}
	}

	// Setup handlers for undefined paths and methods
	notFoundHandler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		_ = httputils.WriteJSON(w, http.StatusNotFound, &common.ErrorResponse{
			Message: "page not found",
		})
	})

	m.HandleFunc(versionMatcher+"/{path:.*}", notFoundHandler)
	m.NotFoundHandler = notFoundHandler
	m.MethodNotAllowedHandler = notFoundHandler

	return m
}
```

- 带版本前缀的请求，`vars["version"]` 就是客户端选择的 API 版本；不带前缀的请求在版本中间件里按 `defaultAPIVersion`（daemon 支持的最高版本）处理，不是"永远用最新语义"的模糊地带。
- 路径里的具名变量由 gorilla/mux 解析（例如 `/containers/{name:.*}/json` 的 `name`），处理函数通过 `vars` 拿到。
- 路由按资源域拆分：container、image、network、volume、system、swarm、plugin、checkpoint、build、distribution、session、debug、grpc，各自在 `daemon/server/router/<域>/` 下实现 `Routes()`；新增接口就是在对应 router 里加一条路由与处理函数。
- 未匹配的路径与不允许的方法都返回统一的 JSON 404（`page not found`），而不是默认的纯文本。

## Version Negotiation: Middleware and Compatibility Shaping

`VersionMiddleware.WrapHandler` 在进入路由处理函数之前做四件事：写响应头、取版本、校验区间、把版本塞进 `context`：

```go
// moby daemon/server/middleware/version.go
// WrapHandler returns a new handler function wrapping the previous one in the request chain.
func (v VersionMiddleware) WrapHandler(handler func(ctx context.Context, w http.ResponseWriter, r *http.Request, vars map[string]string) error) func(ctx context.Context, w http.ResponseWriter, r *http.Request, vars map[string]string) error {
	return func(ctx context.Context, w http.ResponseWriter, r *http.Request, vars map[string]string) error {
		w.Header().Set("Server", fmt.Sprintf("Docker/%s (%s)", v.serverVersion, runtime.GOOS))
		w.Header().Set("Api-Version", v.defaultAPIVersion)
		w.Header().Set("Ostype", runtime.GOOS)

		apiVersion := vars["version"]
		if apiVersion == "" {
			apiVersion = v.defaultAPIVersion
		}
		if versions.LessThan(apiVersion, v.minAPIVersion) {
			return versionUnsupportedError{version: apiVersion, minVersion: v.minAPIVersion}
		}
		if versions.GreaterThan(apiVersion, v.defaultAPIVersion) {
			return versionUnsupportedError{version: apiVersion, maxVersion: v.defaultAPIVersion}
		}
		ctx = context.WithValue(ctx, httputils.APIVersionKey{}, apiVersion)
		return handler(ctx, w, r, vars)
	}
}
```

- **响应头**：每个响应都带 `Server: Docker/<版本> (<OS>)`、`Api-Version`（daemon 默认版本）与 `Ostype`。客户端先 `/_ping` 读这些头，再决定用哪个版本前缀发后续请求，这就是 `docker version` 里 Client/Server API version 的来源。
- **区间校验**：低于 `minAPIVersion` 返回 `client version X is too old. Minimum supported API version is Y`；高于默认版本返回 `client version X is too new. Maximum supported API version is Z`。Engine 29 的最低版本是 1.44，老 SDK 或钉死 `DOCKER_API_VERSION` 的工具会在这里被拦下。
- **版本感知的响应**：处理函数用 `httputils.VersionFromContext(ctx)` 判断客户端版本，把新字段裁掉再返回。`/info` 就是典型：低于 1.44 去掉 `Runtime.Status`、低于 1.46 去掉 `Containerd`、低于 1.49 去掉 `FirewallBackend`、低于 1.53 去掉 `NRI`；`/events` 的 Content-Type 在 1.52 之前报 `application/json`、之后改为 JSON Lines。同一个对象对老客户端呈现不同 JSON，是刻意的兼容层。

中间件的执行顺序容易看反：`initMiddlewares` 按 `experimental → version → authz` 的顺序调用 `UseMiddleware`，而 `handlerWithGlobalMiddlewares` 按列表顺序逐个包装，**最后注册的在最外层**。因此请求先进入授权插件，再经过版本校验与 experimental 检查，最后才到路由处理函数；授权插件拒绝的请求甚至不会走到版本校验。

`/_ping` 是最轻量的探活端点，它的处理函数只管自身字段，其余头由中间件补上：

```go
// moby daemon/server/router/system/system_routes.go
func (s *systemRouter) pingHandler(ctx context.Context, w http.ResponseWriter, r *http.Request, vars map[string]string) error {
	w.Header().Add("Cache-Control", "no-cache, no-store, must-revalidate")
	w.Header().Add("Pragma", "no-cache")

	builderVersion := build.BuilderVersion(s.features())
	if bv := builderVersion; bv != "" {
		w.Header().Set("Builder-Version", string(bv))
	}

	w.Header().Set("Swarm", s.swarmStatus())

	if r.Method == http.MethodHead {
		w.Header().Set("Content-Type", "text/plain; charset=utf-8")
		w.Header().Set("Content-Length", "0")
		return nil
	}
	_, err := w.Write([]byte{'O', 'K'})
	return err
}
```

其中 `Swarm` 头取自 cluster 的节点状态（未加入集群时为 `inactive`），`Builder-Version` 表示 daemon 支持的构建前端版本；`HEAD` 请求只回头不返回 `OK`。

## Hijack: Attach, Exec and Raw Streams

普通处理函数返回 `error`，由 server 统一写成 JSON；但 `docker run -it`、`docker attach`、`docker exec -it` 需要一条双向原始字节流。做法是把 HTTP/REST 的请求-响应模式就地升级为裸 TCP：处理函数断言 `http.Hijacker`，调用 `Hijack()` 拿到连接，此后绕过 `net/http` 与所有中间件自己写协议：

```go
// moby daemon/server/httputils/httputils.go
// HijackConnection interrupts the http response writer to get the
// underlying connection and operate with it.
func HijackConnection(w http.ResponseWriter) (io.ReadCloser, io.Writer, error) {
	conn, _, err := w.(http.Hijacker).Hijack()
	if err != nil {
		return nil, nil, err
	}
	// Flush the options to make sure the client sets the raw mode
	_, _ = conn.Write([]byte{})
	return conn, conn, nil
}
```

attach 处理器建立流的闭包把"握手"写得很直白：

```go
// moby daemon/server/router/container/container_routes.go
func (c *containerRouter) postContainersAttach(ctx context.Context, w http.ResponseWriter, r *http.Request, vars map[string]string) error {
	if err := httputils.ParseForm(r); err != nil {
		return err
	}
	containerName := vars["name"]
	hijacker, ok := w.(http.Hijacker)
	if !ok {
		return errdefs.InvalidParameter(errors.Errorf("error attaching to container %s, hijack connection missing", containerName))
	}

	contentType := types.MediaTypeRawStream
	_, upgrade := r.Header["Upgrade"]
	setupStreams := func(multiplexed bool, cancel func()) (io.ReadCloser, io.Writer, io.Writer, error) {
		conn, _, err := hijacker.Hijack()
		if err != nil {
			return nil, nil, nil, err
		}

		// set raw mode
		conn.Write([]byte{})

		if upgrade {
			if multiplexed && versions.GreaterThanOrEqualTo(httputils.VersionFromContext(ctx), "1.42") {
				contentType = types.MediaTypeMultiplexedStream
			}
			// FIXME(thaJeztah): we should not ignore errors here; see https://github.com/moby/moby/pull/48359#discussion_r1725562802
			fmt.Fprintf(conn, "HTTP/1.1 101 UPGRADED\r\nContent-Type: %v\r\nConnection: Upgrade\r\nUpgrade: tcp\r\n\r\n", contentType)
		} else {
			// FIXME(thaJeztah): we should not ignore errors here; see https://github.com/moby/moby/pull/48359#discussion_r1725562802
			fmt.Fprint(conn, "HTTP/1.1 200 OK\r\nContent-Type: application/vnd.docker.raw-stream\r\n\r\n")
		}

		go notifyClosed(ctx, conn, cancel)

		closer := func() error {
			httputils.CloseStreams(conn)
			return nil
		}
		return ioutils.NewReadCloserWrapper(conn, closer), conn, conn, nil
	}
```

- 客户端带了 `Upgrade` 头：服务端回 `HTTP/1.1 101 UPGRADED`，`Content-Type` 在 API ≥ 1.42 且需要复用多路时是 `application/vnd.docker.multiplexed-stream`，否则是 `raw-stream`。
- 没有 `Upgrade` 头：回 `HTTP/1.1 200 OK` + `application/vnd.docker.raw-stream`。两种情况下响应都是手写字符串，`Content-Length` 不存在，连接一直持续到容器退出或客户端断开。
- 之后的字节流通常按 8 字节帧头复用 stdout/stderr/stdin：1 字节流类型（0 stdin、1 stdout、2 stderr）、3 字节保留、4 字节大端长度，再跟载荷；`docker` CLI 的 demux 逻辑就按这个帧头切分。`/attach/ws` 是同一能力的 WebSocket 变体，用二进制帧承载并关闭多路复用。
- `notifyClosed` 协程监听连接关闭并取消 attach；如果 `ContainerAttach` 在劫持之前/之后报错，处理器只能在劫持后的连接上手写一个 HTTP 错误响应再关闭（`postContainersAttach` 的错误分支），此时客户端看到的可能只是连接断开。

`logs` 与 `stats` 不需要劫持：它们仍走普通 HTTP 响应，只是用 `WriteFlusher` 分块 flush 持续输出；`docker events` 同理。

## Events: A Bounded Ring Buffer plus Pub/Sub

事件总线在 `daemon/events` 里只有两块：一个保存最近事件的定长切片，加一个 pubsub 广播器：

```go
// moby daemon/events/events.go
const (
	eventsLimit = 256
	bufferSize  = 1024
)

// Events is pubsub channel for events generated by the engine.
type Events struct {
	mu     sync.Mutex
	events []eventtypes.Message
	pub    *pubsub.Publisher
}

// New returns new *Events instance
func New() *Events {
	return &Events{
		events: make([]eventtypes.Message, 0, eventsLimit),
		pub:    pubsub.NewPublisher(100*time.Millisecond, bufferSize),
	}
}
```

发布时先写环形缓冲（满了就整体左移丢弃最旧一条），再广播给订阅者：

```go
// moby daemon/events/events.go
// PublishMessage broadcasts event to listeners. Each listener has 100 milliseconds to
// receive the event or it will be skipped.
func (e *Events) PublishMessage(jm eventtypes.Message) {
	metrics.EventsCounter.Inc()

	e.mu.Lock()
	if len(e.events) == cap(e.events) {
		// discard oldest event
		copy(e.events, e.events[1:])
		e.events[len(e.events)-1] = jm
	} else {
		e.events = append(e.events, jm)
	}
	e.mu.Unlock()
	e.pub.Publish(jm)
}
```

- **缓冲只有 256 条**：`docker events --since` 能从缓冲回放的前提是事件还在环里；超过 256 条之前的只能靠订阅方持续消费或外部日志补齐。
- **发布不阻塞**：pubsub 给每个订阅者 100ms 的投递窗口与 1024 的队列，慢订阅者会被跳过而不是拖住 daemon；订阅数、发布数各有 metrics 计数。
- **订阅与回放原子衔接**：`SubscribeTopic` 在持有 `e.mu` 期间完成"克隆缓冲 + 注册订阅"，因此不会出现事件落在快照与实时流之间的缝隙；`filters` 被编译成 topic 函数，只对声明的事件类型/actor/标签回调。
- **HTTP 形态**：`GET /events` 先校验 `since`/`until`（`until` 早于 `since` 直接报错，`until` 在未来则挂一个定时器到点结束），设置 JSON Lines（API ≥ 1.52）或 JSON 的 Content-Type，`WriteFlusher` 首包立即 flush，再逐条编码已缓冲事件与实时事件。事件字段包括 `Type`、`Action`、`Actor`、`Scope`、`Time`/`TimeNano`；`Scope` 区分 `local`（普通容器）与 `swarm`（集群对象）。

## Stats: On-Demand Sampling

`docker stats` 的数据不是 daemon 持续采集的，而是**有订阅者才采样**。`Collector` 维护 `container → publisher` 的映射，后台只有一个 `Run` 循环，采样间隔由 daemon 启动时传入（`newStatsCollector(1 * time.Second)`，即默认 1 秒）：

```go
// moby daemon/stats/collector.go
// Run starts the collectors and will indefinitely collect stats from the supervisor
func (s *Collector) Run() {
	type publishersPair struct {
		container *container.Container
		publisher *pubsub.Publisher
	}
	// we cannot determine the capacity here.
	// it will grow enough in first iteration
	var pairs []publishersPair

	for {
		s.cond.L.Lock()
		for len(s.publishers) == 0 {
			s.cond.Wait()
		}

		// it does not make sense in the first iteration,
		// but saves allocations in further iterations
		pairs = pairs[:0]

		for ctr, publisher := range s.publishers {
			// copy pointers here to release the lock ASAP
			pairs = append(pairs, publishersPair{
				container: ctr,
				publisher: publisher,
			})
		}

		s.cond.L.Unlock()

		for _, pair := range pairs {
			stats, err := s.supervisor.GetContainerStats(pair.container)
			if err != nil {
				stats = &containertypes.StatsResponse{
					ID:     pair.container.ID,
					Name:   pair.container.Name,
					OSType: runtime.GOOS,
				}
			}
			pair.publisher.Publish(*stats)
		}

		time.Sleep(s.interval)
	}
}
```

- 第一个订阅者调用 `Collect(c)` 时才为该容器创建 publisher 并唤醒循环；没有订阅者时循环停在条件变量上，不读任何 cgroup 文件。
- 每个周期对每个容器调 `supervisor.GetContainerStats`（读 cgroup 与网络计数），成功就发布；**失败也发布**一个只带 ID/Name/OSType 的空结构，避免客户端一直等。
- 返回的是累积计数器（CPU 总纳秒、内存字节、网络包与字节、块 IO 等），`docker stats` 里的 CPU%、内存占比、网络速率是 CLI 侧用相邻两次采样做差算出来的；`?stream=false` 要一次快照，API ≥ 1.41 还有 `one-shot` 参数控制只取一帧。
- 端点本身用 `WriteFlusher` 持续写 JSON（或单次 `WriteJSON`）；`ContainerStats` 直到第一份采样能写出时才写 `200 OK`，所以容器不存在/参数错误还能正常报状态码。

## Route Map: Where Each Capability Lives

| 域 | 代表性端点 | 说明 |
| :-- | :-- | :-- |
| system | `/_ping`、`/version`、`/info`、`/events`、`/system/df` | 探活、版本协商、系统信息与事件流；`/info` 做版本裁剪 |
| container | `/containers/json`、`/containers/create`、`/start`、`/stop`、`/json`、`/logs`、`/stats`、`/attach`、`/exec` | 生命周期、inspect、日志/统计流与劫持连接 |
| image | `/images/json`、`/images/create`（pull）、`/images/{name}/push`、`/build`、`/commit`、`/images/prune` | 镜像与构建入口（BuildKit 会话挂在 build/router） |
| network / volume | `/networks/*`、`/volumes/*` | 对象 CRUD 与 prune |
| swarm | `/swarm/*`、`/services/*`、`/nodes/*`、`/tasks/*`、`/secrets/*`、`/configs/*` | 集群对象，语义见 [Docker Swarm](/docs/CS/Container/Docker/swarm.md) |
| plugin | `/plugins/*` | 插件安装、启停、权限查询，机制见 [Docker 插件](/docs/CS/Container/Docker/plugins.md) |
| distribution / session / debug | `/distribution/{name}/json`、`/_ping` 之外的会话与调试端点 | 镜像分发信息与内部调试 |

## What the API Explains: Symptoms to Mechanisms

| 现象 | 机制 |
| :-- | :-- |
| `client version 1.xx is too old. Minimum supported API version is 1.44` | 版本中间件拒绝低于下限的请求；升级客户端或不要钉死 `DOCKER_API_VERSION` |
| `docker exec -it` 经反向代理后卡住或 `unable to upgrade connection` | attach/exec 依赖 `Hijack` + `Upgrade`；代理必须放行 `Connection: Upgrade`、关闭请求/响应缓冲并给足超时，普通 HTTP/2 终结代理不适用 |
| `docker events --since` 少事件 | daemon 只缓冲最近 256 条；更早的历史需要外部事件日志 |
| `docker stats` 第一次采样 CPU 为 0 或延迟约 1 秒 | 有订阅才开始采样，默认 1 秒一次；速率需要两次采样做差 |
| 老 SDK 看到的 `/info` 字段"缺了" | 版本裁剪的兼容层，按请求版本去掉新字段；升级客户端 SDK 才看得到 |
| 同样的镜像/容器，不同客户端看到的 JSON 不一样 | 同上：响应按 `version` 生成，不是 daemon 数据不同 |
| `docker version` 里 Client 与 Server 的 API version 不一致 | 客户端按自己最高版本发请求，服务端回 `Api-Version` 头表示自己的默认/上限版本 |

## Production Practices

**暴露面与认证**：

- 永远不要监听 `0.0.0.0:2375`；远程访问用 `ssh://` context 或 `2376` + TLS（`--tlsverify`），并只对受信内网与证书开放。
- 需要把 Docker 能力暴露给上层平台时，不要直接透传 `/var/run/docker.sock`，而是放一个 socket proxy：只转发白名单端点（如 `/containers/json`、`/events`、`/containers/{id}/logs`），拒绝 `/containers/create` 里带 host 挂载、privileged 的请求。加入 `docker` 组等于给 root 权限，见 [Docker 安全](/docs/CS/Container/Docker/security.md)。
- 多租户或强合规环境用 `--authorization-plugin` 给每个 API 请求做鉴权（机制见 [Docker 插件](/docs/CS/Container/Docker/plugins.md)），并把 TLS 客户端证书 CN 作为用户身份；插件拒绝即 fail-closed。

**版本与兼容**：

- CI/SDK 里显式设置 `DOCKER_API_VERSION` 时要和 daemon 升级一起评审：daemon 29 的最低 API 是 1.44，低于它的客户端直接失败。
- 升级 daemon 前在预发跑一次 `docker version` 与关键 SDK 调用的冒烟，确认客户端版本在 `[min, max]` 区间内。
- 依赖响应字段的脚本先在自己的 SDK 版本上验证字段存在；`/info`、`/events` 这类做版本裁剪的端点最容易在跨版本时出现"字段消失"。

**事件与监控消费**：

- 审计/告警消费 `/events` 时要持续订阅、自动重连，并在重连后用本地游标补齐缺口——不要假设 `--since` 永远能回放到任意时间，daemon 只保留 256 条。
- 慢消费会丢事件（100ms 投递窗口），消费者应写盘/转发而不是在回调里做重活；`type`、`container`、`label` 过滤器在服务端做，减少传输。
- 指标类观测优先看 cgroup 与 `docker stats` 单帧，不要秒级轮询全量 `/containers/json`、`/info` 或 `/system/df`；这些端点每次都会扫描对象与磁盘。容器 cgroup 指标见 [Docker 性能](/docs/CS/Container/Docker/performance.md)，日志流见 [Docker 日志](/docs/CS/Container/Docker/logging.md)。

**流式连接与中间层**：

- 在 daemon 前面放代理时，对 `/events`、`/containers/*/logs`、`/containers/*/stats` 关闭响应缓冲并放大超时；对 `/attach`、`/exec/start` 必须支持协议升级与 TCP 透传。
- 容器日志/exec 流断开后客户端会重连；服务端没有会话状态可恢复，超多长连接要设连接数与带宽上限。
- 不要用 `HEAD /_ping` 之外的方式做高频探活；健康检查用 `/_ping`（`docker version --format` 亦可），不要用 `/info` 当 L7 探活。

## Pitfalls

- **不带版本前缀的路径**用的是 daemon 默认（最高）版本，不是"客户端想要的版本"；升级 daemon 后同一个裸路径请求的语义可能变化。
- **最低 API 版本提升是硬门槛**：Engine 29 直接拒绝 < 1.44 的请求，没有降级。
- **`/events` 只保留 256 条**，`--since` 只能回放环内事件；`--until` 在未来时请求会保持打开直到该时刻。
- **慢订阅者丢事件**：pubsub 超时后跳过投递，不阻塞 daemon，也不重试。
- **`stats` 是一次采样流**：没有订阅者不采样；`stream=false` 只返回一份累计计数快照，速率要客户端自己算两次。
- **Hijack 之后没有统一错误通道**：`attach`/`exec` 建立流后再出错，客户端多半只看到连接关闭；区分"容器退出"与"连接被代理断开"要看容器 `State` 与 `inspect`。
- **中间件顺序是反的**：authz 在最外层，被拒绝的请求不会命中版本校验；调 authz 插件时不要把版本校验当成前置条件。
- **`Api-Version`/`Server` 响应头**来自中间件，所有响应都有；不要拿它做鉴权或判断某个字段一定存在（字段还受端点裁剪与版本影响）。

## Reading Order

- 命令如何映射到端点、各对象字段怎么读：读 [Docker CLI](/docs/CS/Container/Docker/cli.md)。
- 端点背后的对象语义：request create 与 OCI spec 读 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)；pull/push 读 [Docker 镜像](/docs/CS/Container/Docker/image.md) 与 [Docker Registry](/docs/CS/Container/Docker/registry.md)。
- 事件/统计/日志流的观测面：读 [Docker 性能](/docs/CS/Container/Docker/performance.md)、[Docker 日志](/docs/CS/Container/Docker/logging.md)；请求拦截与鉴权扩展读 [Docker 插件](/docs/CS/Container/Docker/plugins.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker CLI](/docs/CS/Container/Docker/cli.md)
- [Docker 运行时](/docs/CS/Container/Docker/runtime.md)
- [Docker 性能](/docs/CS/Container/Docker/performance.md)
- [Docker 日志](/docs/CS/Container/Docker/logging.md)
- [Docker 插件](/docs/CS/Container/Docker/plugins.md)

## References

1. [Docker Engine API — Docker Docs](https://docs.docker.com/reference/api/engine/)
2. [Docker Engine API version history — Docker Docs](https://docs.docker.com/reference/api/engine/version-history/)
3. [moby/daemon/server — GitHub](https://github.com/moby/moby/tree/master/daemon/server)
4. [moby/pubsub — GitHub](https://github.com/moby/pubsub)
5. [Docker Engine 29 release notes — Docker Docs](https://docs.docker.com/engine/release-notes/29/)
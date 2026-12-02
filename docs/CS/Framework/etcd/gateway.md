# etcd Gateways and Proxies: TCP, gRPC and REST

## Introduction

`etcd` 这个二进制除了启动 server，还带三个与"对外网络"有关的东西。它们的层级、协议、启动方式各不相同，而**最常被搞混的是前两者**：

| 名称 | 层级 | 协议 | 启动方式 | 一句话定位 |
| :--- | :--- | :--- | :--- | :--- |
| `etcd gateway start` | **L4** | 纯 TCP 转发 | 子命令 | TCP 负载均衡器，**不解析任何 etcd 语义** |
| `etcd grpc-proxy start` | **L7** | gRPC | 子命令 | 不是 Raft 成员、无持久集群状态角色；维护 watch / lease / cache / discovery 运行时状态 |
| `--enable-grpc-gateway` | **L7** | HTTP/JSON → gRPC | **server 启动 flag** | 把 REST/JSON 请求翻译成本机 gRPC 调用 |

三点反直觉，均为源码核验所得：

- **`etcd gateway` 是 L4，不是 L7。** `startGateway` 直接构造 `tcpproxy.TCPProxy`，`tcpproxy` 包注释写得很明确——`// Package tcpproxy is an OSI level 4 proxy for routing etcd clients to etcd servers.`。它**不做** namespace 隔离、**不做** watch / lease 合并、**不理解**任何 gRPC 或 Raft 消息。
- **`etcd grpc-gateway` 这个子命令不存在。** 分发逻辑的 switch 只认两个值——`case "gateway", "grpc-proxy":`，两者都交给同一个 cobra `rootCmd`。REST 网关是 etcd server 进程内的启动开关 `--enable-grpc-gateway`，不是第三个常驻代理进程。
- **grpc-proxy 仍在 `server/v3` module。** 代码在 `server/proxy/grpcproxy/`，其中的 `cache/` 只是普通包；只有顶层 `cache/` 是独立 module `go.etcd.io/etcd/cache/v3`。不要把历史上的顶层 `grpc-proxy` module 布局套到 v3.7.4。

> 版本基线：etcd v3.7.4（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`，Go 1.26.0）。以下源码片段均取自该 tag。

三者都不参与 Raft，也不是 quorum 成员，但运行状态并不相同：TCP gateway 保留连接与 endpoint 活跃状态；grpc-proxy 保留 watch 合并表、lease keepalive 复用状态、Range 缓存和 proxy endpoint 发现状态；grpc-gateway 只是 server 进程内的 handler。gateway/proxy 重启不会改变 etcd 集群成员状态，但依赖它们的客户端需要重连、重建 watch 和缓存；server 退出时，内嵌的 grpc-gateway 也随之退出。[etcd](/docs/CS/Framework/etcd/etcd.md) 的启动流程只把 server 本身讲完了，这三个入口在这里补全。

## etcd gateway: L4 TCP Proxy

### Commands and Flags

命令注册在 `server/etcdmain/gateway.go`：`newGatewayCommand()`（`Use: "gateway <subcommand>"`）→ `newGatewayStartCommand()`（`Short: "start the gateway"`），由 `init()` 挂到 `rootCmd`。唯一子命令是 `start`。

flag 只有 7 个，**没有任何 L7 语义相关的选项**：

| flag | 默认值 | 说明 |
| :--- | :--- | :--- |
| `--listen-addr` | `127.0.0.1:23790` | 监听地址 |
| `--endpoints` | `127.0.0.1:2379` | 后端 etcd 端点，逗号分隔 |
| `--retry-delay` | `1m` | 端点重试间隔（同时是 monitor 周期） |
| `--discovery-srv` | 空 | 用 DNS SRV 记录引导初始端点 |
| `--discovery-srv-name` | 空 | SRV 查询的服务名 |
| `--insecure-discovery` | `false` | 接受不安全 SRV 记录 |
| `--trusted-ca-file` | 空 | 校验发现到的端点时用的 CA |

```bash
etcd gateway start \
  --endpoints=infra0.example.com:2379,infra1.example.com:2379 \
  --listen-addr=0.0.0.0:23790
```

没有 `--namespace`、没有 `--resolver-prefix`——**那些是 grpc-proxy 的 flag，不是 gateway 的**。

### Implementation: Pure TCP Forwarding

`startGateway` 的流程是：DNS 发现端点 → `stripSchema` 去掉 URL scheme → 把 `host:port` 拼成 `net.SRV` → `net.Listen` → 构造 `tcpproxy.TCPProxy` → `tp.Run()`。监听器创建与代理启动是连续的：

```go
// server/etcdmain/gateway.go
	var l net.Listener
	l, err = net.Listen("tcp", gatewayListenAddr)
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}

	tp := tcpproxy.TCPProxy{
		Logger:          lg,
		Listener:        l,
		Endpoints:       srvs.SRVs,
		MonitorInterval: gatewayRetryDelay,
	}

	// At this point, etcd gateway listener is initialized
	notifySystemd(lg)

	tp.Run()
```

`tcpproxy` 的说明在 `doc.go`，转发实现和测试在 `userspace.go`、`userspace_test.go`。`Run()` 为每个 endpoint 建一个 `remote`，起一个 `runMonitor()` 定期尝试重新激活失效端点，然后 `Accept` 循环里每来一个连接 `go tp.serve(in)`。`serve` 在连接建立时只挑一次活跃 remote，`net.Dial("tcp", remote.addr)` 后双向搬运字节；之后即使其他后端更空闲，这条 TCP 连接也不会重新选择。因此它是**连接级**均衡，长连接 gRPC 客户端会保持后端亲和性，而不是每个 RPC 重新负载均衡。

`pick()` 实现 SRV 的**优先级 + 权重**语义：先过滤失效 remote，再选最低数值优先级组；组内存在正权重时按权重随机选择。正权重与零权重记录共存时，零权重记录整体约有 1% 的选择机会，再在零权重记录间轮询；不存在正权重时则在活跃记录间轮询。全部不可用时返回 `nil`，连接直接被关掉。

```go
// server/proxy/tcpproxy/userspace.go
func (tp *TCPProxy) pick() *remote {
	var weighted []*remote
	var unweighted []*remote

	bestPr := uint16(65535)
	w := 0
	// find best priority class
	for _, r := range tp.remotes {
		switch {
		case !r.isActive():
		case r.srv.Priority < bestPr:
			bestPr = r.srv.Priority
			w = 0
			weighted = nil
			unweighted = nil
			fallthrough
		case r.srv.Priority == bestPr:
			if r.srv.Weight > 0 {
				weighted = append(weighted, r)
				w += int(r.srv.Weight)
			} else {
				unweighted = append(unweighted, r)
			}
		}
	}
	if weighted != nil {
		if len(unweighted) > 0 && rand.Intn(100) == 1 {
			// In the presence of records containing weights greater
			// than 0, records with weight 0 should have a very small
			// chance of being selected.
			r := unweighted[tp.pickCount%len(unweighted)]
			tp.pickCount++
			return r
		}
		// choose a uniform random number between 0 and the sum computed
		// (inclusive), and select the RR whose running sum value is the
		// first in the selected order
		choose := rand.Intn(w)
		for i := 0; i < len(weighted); i++ {
			choose -= int(weighted[i].srv.Weight)
			if choose <= 0 {
				return weighted[i]
			}
		}
	}
	if unweighted != nil {
		for i := 0; i < len(tp.remotes); i++ {
			picked := tp.remotes[tp.pickCount%len(tp.remotes)]
			tp.pickCount++
			if picked.isActive() {
				return picked
			}
		}
	}
	return nil
}
```

> [!WARNING]
> **这就是"纯 TCP"的全部含义。** 因为不解析 gRPC 帧，gateway **无法**做 watch 合并、lease 合并、namespace 隔离。它的存活判断也只覆盖 TCP 可达性：`tryReactivate` 直接 `net.Dial` 一次再关掉，不检查 etcd API 是否就绪、是否拥有 leader、集群是否满足 quorum。同时它对**所有**流量一视同仁，包括 etcd 自己的 peer 流量（2380）与客户端流量（2379）——虽然实际部署不会这么用，但架构上并不区分。把 L7 能力或 etcd 健康检查指望在它身上是最常见的误判。

## etcd grpc-proxy start: L7 Gateway

### Code Location

不在顶层 `grpc-proxy/`——实际位置是 `server/proxy/grpcproxy/`，属于 `go.etcd.io/etcd/server/v3` module，包注释自报家门：`// Package grpcproxy is an OSI level 7 proxy for etcd v3 API requests.`

四项核心能力各对应一批文件：

| 能力 | 文件 |
| :--- | :--- |
| watch 合并 | `watch.go`、`watch_ranges.go`、`watch_broadcast.go`、`watch_broadcasts.go`、`watcher.go`、`server/proxy/grpcproxy/adapter/watch_client_adapter.go` |
| lease 合并 | `lease.go`、`server/proxy/grpcproxy/adapter/lease_client_adapter.go` |
| key-range 缓存 | `cache/store.go`、`kv.go` |
| 端点发现 / 成员过滤 | `cluster.go`、`leader.go`、`register.go`、`auth.go` |

另有 `election.go`、`lock.go`、`maintenance.go`、`metrics.go`、`health.go`、`util.go` 与 `adapter/` 子包（含 `chan_stream.go` 这个把 client 侧流"拍平"成 channel 的工具）。

命令注册：`newGRPCProxyCommand`（`Use: "grpc-proxy <subcommand>"`）→ `newGRPCProxyStartCommand`（`Run: startGRPCProxy`），同样由 `init()` 挂到 `rootCmd`。

```bash
etcd grpc-proxy start \
  --endpoints=infra0.example.com:2379,infra1.example.com:2379,infra2.example.com:2379 \
  --listen-addr=127.0.0.1:2379
```

客户端此后把请求打给 proxy 的 `--listen-addr`，proxy 通过客户端侧 endpoint 选择与重试逻辑转发到可用后端，而不是永久绑定某一台 etcd。

### Four Capabilities

**1. Scalable watch（watch 合并）**

`watchRanges` 按精确的 `watchRange{key, end}` 分组；`watchBroadcasts.add` 为兼容的客户端 watcher 复用同一 upstream broadcast，否则新建一个。upstream watch 使用 `WithRange`、`WithRev`、`WithPrevKV`、`WithCreatedNotify` 和 `WithProgressNotify`，广播后由每个客户端 watcher 自行应用过滤器与 `PrevKv` 偏好。只有 revision 边界安全时才继续合并，且已有接收者达到上限的 broadcast 不再参与合并：

```go
// server/proxy/grpcproxy/watch_broadcasts.go
func (wbs *watchBroadcasts) coalesce(wb *watchBroadcast) {
	if wb.size() >= maxCoalesceReceivers {
		return
	}
	wbs.mu.Lock()
	for wbswb := range wbs.bcasts {
		if wbswb == wb {
			continue
		}
		wb.mu.Lock()
		wbswb.mu.Lock()
		// 1. check if wbswb is behind wb so it won't skip any events in wb
		// 2. ensure wbswb started; nextrev == 0 may mean wbswb is waiting
		// for a current watcher and expects a create event from the server.
		if wb.nextrev >= wbswb.nextrev && wbswb.responses > 0 {
			for w := range wb.receivers {
				wbswb.receivers[w] = struct{}{}
				wbs.watchers[w] = wbswb
			}
			wb.receivers = nil
		}
		wbswb.mu.Unlock()
		wb.mu.Unlock()
		if wb.empty() {
			delete(wbs.bcasts, wb)
			wb.stop()
			break
		}
	}
	wbs.mu.Unlock()
}
```

因此，“相同 key 的 N 个客户端 watch 必然永远只有一个 upstream watch”并不准确；合并取决于请求兼容性、revision 状态和并发合并窗口。多布几个 proxy 也只会各自合并经过该 proxy 的 watcher。

> [!WARNING]
> watch 的 revision 注意事项要限定范围：**未指定 `StartRevision`** 时，客户端 watcher 可能加入一个已经开始的 current-watch upstream；其 create/header 边界可能早于客户端加入时集群的最新 store revision。指定明确 start revision 时，`watcher.send` 会用 `nextrev` 丢弃早于请求起点的重复事件。另一个独立现象是取消响应：`delete` 克隆的是该 watcher 最后一次已发送的 `lastHeader`，所以取消响应的 revision 可能滞后于当前 store revision。这两点不等于普遍的事件丢失，也不意味着所有精确 revision 的 watch 都必须绕过 proxy。

```go
// server/proxy/grpcproxy/watch.go
func (wps *watchProxyStream) delete(id int64) {
	wps.mu.Lock()
	defer wps.mu.Unlock()

	w, ok := wps.watchers[id]
	if !ok {
		return
	}
	wps.ranges.delete(w)
	delete(wps.watchers, id)
	resp := &pb.WatchResponse{
		Header:   w.lastHeader.Clone(),
		WatchId:  id,
		Canceled: true,
	}
	wps.watchCh <- resp
}
```

**2. Scalable lease（lease 流复用与合并）**

`LeaseKeepAlive` 确实有合并，但作用域不是“任意 N 条客户端流必定变成一条 upstream 流”。在**同一条 proxy stream** 内，`keepAliveLeases` 以 lease ID 为键：同一 lease 的重复请求复用已有 `keepAliveLoop`，只增加待响应计数；不同 lease 各自启动 loop。再往下，proxy 共用的 `clientv3.Lease` lessor 会把多个调用复用到自己的 gRPC stream 上，并对同一 lease 的多个 `KeepAlive` 调用做多路复用。

```go
// server/proxy/grpcproxy/lease.go
func (lps *leaseProxyStream) recvLoop() error {
	for {
		rr, err := lps.stream.Recv()
		if errors.Is(err, io.EOF) {
			return nil
		}
		if err != nil {
			return err
		}
		lps.mu.Lock()
		neededResps, ok := lps.keepAliveLeases[rr.ID]
		if !ok {
			neededResps = &atomicCounter{}
			lps.keepAliveLeases[rr.ID] = neededResps
			lps.wg.Add(1)
			go func() {
				defer lps.wg.Done()
				if err := lps.keepAliveLoop(rr.ID, neededResps); err != nil {
					lps.cancel()
				}
			}()
		}
		neededResps.add(1)
		lps.mu.Unlock()
	}
}
```

**3. 防虐待缓存（key-range cache）**

`kvProxy.Range` 只让 **serializable 请求查询缓存**；未命中就访问后端。容易漏掉的是：**线性读虽然不读缓存，成功后仍会把结果以 `Serializable = true` 的克隆请求写入缓存**，后续 serializable 请求可以命中这份由线性读得到的数据。写操作和 compaction 会失效或推进缓存，缓存本身按完整请求的 protobuf 序列化做 key，并采用 LRU 加区间树反向索引；`DefaultMaxEntries = 2048`。

```go
// server/proxy/grpcproxy/kv.go
func (p *kvProxy) Range(ctx context.Context, r *pb.RangeRequest) (*pb.RangeResponse, error) {
	if r.Serializable {
		resp, err := p.cache.Get(r)
		switch {
		case err == nil:
			cacheHits.Inc()
			return resp, nil
		case errors.Is(err, cache.ErrCompacted):
			cacheHits.Inc()
			return nil, err
		}

		cachedMisses.Inc()
	}

	resp, err := p.kv.Do(ctx, RangeRequestToOp(r))
	if err != nil {
		return nil, err
	}

	// cache linearizable as serializable
	// TODO(fuweid): consider using shadow copy here
	req := proto.Clone(r).(*pb.RangeRequest)
	req.Serializable = true
	gresp := (*pb.RangeResponse)(resp.Get())
	p.cache.Add(req, gresp)
	cacheKeys.Set(float64(p.cache.Size()))

	return gresp, nil
}

func (p *kvProxy) RangeStream(r *pb.RangeRequest, rs pb.KV_RangeStreamServer) error {
	return status.Error(codes.Unimplemented, "RangeStream is not supported by the gRPC proxy")
}
```

> [!TIP]
> `RangeStream` 在 grpc-proxy 中明确返回 `codes.Unimplemented`；这与 grpc-gateway 的情况不同——proto 根本没有为它生成 REST/JSON 映射，详见后文。缓存响应直接返回共享对象的问题也仍在，`kv.go` 的 TODO 明确提到 shadow copy。

**4. Namespacing（keyspace 隔离）**

`--namespace=my-prefix/` 不会给“所有 API”统一加前缀。启动代码只替换 `client.KV`、`client.Watcher`、`client.Lease` 三个接口：

```go
// server/etcdmain/grpc_proxy.go
	if len(grpcProxyNamespace) > 0 {
		client.KV = namespace.NewKV(client.KV, grpcProxyNamespace)
		client.Watcher = namespace.NewWatcher(client.Watcher, grpcProxyNamespace)
		client.Lease = namespace.NewLease(client.Lease, grpcProxyNamespace)
	}
```

`NewKV` 为普通 key、range、compare 和事务中的 key 加前缀，并从返回 key / previous KV 剥掉；`NewWatcher` 对 watch range 同样处理；`NewLease` **不命名空间化 lease ID**，只在 `TimeToLive(..., WithAttachedKeys())` 返回 attached keys 时按前缀过滤并剥前缀。因此它是这三个接口范围内的 keyspace 视图，不是覆盖 Auth、Cluster、Maintenance 等所有 RPC 的全局隔离层。

```bash
etcd grpc-proxy start --endpoints=localhost:2379 \
  --listen-addr=127.0.0.1:23790 --namespace=my-prefix/
# 客户端无感：
etcdctl --endpoints=127.0.0.1:23790 put my-key abc   # 集群里实为 my-prefix/my-key
```

### Service Discovery and Observability

proxy 可以把自己注册进 etcd 供其他客户端或 proxy 发现，机制与 [naming](/docs/CS/Framework/etcd/naming.md) 同源，但**注册和发现的是 proxy endpoints，不是 etcd 集群成员**。provider 侧创建带 TTL 的 `concurrency.Session`，把 `prefix + "/" + addr` 写为 endpoint key，并让该 key 跟随 session 的 lease：

```bash
etcd grpc-proxy start --endpoints=localhost:2379 \
  --listen-addr=127.0.0.1:23790 \
  --advertise-client-url=127.0.0.1:23790 \
  --resolver-prefix="___grpc_proxy_endpoint" --resolver-ttl=60
```

```go
// server/proxy/grpcproxy/register.go
func registerSession(lg *zap.Logger, c *clientv3.Client, prefix string, addr string, ttl int) (*concurrency.Session, error) {
	ss, err := concurrency.NewSession(c, concurrency.WithTTL(ttl))
	if err != nil {
		return nil, err
	}

	em, err := endpoints.NewManager(c, prefix)
	if err != nil {
		ss.Close()
		return nil, err
	}
	endpoint := endpoints.Endpoint{Addr: addr, Metadata: getMeta()}
	if err = em.AddEndpoint(c.Ctx(), prefix+"/"+addr, endpoint, clientv3.WithLease(ss.Lease())); err != nil {
		ss.Close()
		return nil, err
	}

	lg.Info(
		"registered session with lease",
		zap.String("addr", addr),
		zap.Int("lease-ttl", ttl),
	)
	return ss, nil
}
```

consumer 侧只有在 `advaddr` 与 `prefix` 都非空时才创建 endpoint manager 并 watch 该 prefix。watch 到的 endpoint 会被投影为 `pb.Member{Name: metadata.name, ClientURLs: []string{Addr}}`，用于兼容 etcd 的 member-list 形状，但这不是 Raft membership。`MemberList` 的三种行为必须分开看：

| 配置 | 返回行为 |
| :--- | :--- |
| advertise URL + prefix | 若已从 prefix watch 到 endpoint，返回这些 **proxy endpoint 投影**；若尚未拉到任何 endpoint，只返回自身 hostname 与 advertise URL |
| advertise URL，无 prefix | 只返回自身 hostname 与 advertise URL；不会通过 resolver 注册 |
| 无 advertise URL | 透传到后端真实 etcd 的 `MemberList` |

CLI 的 advertise URL 默认非空，所以要走第三种透传分支，必须显式设置 `--advertise-client-url=""`。

```go
// server/proxy/grpcproxy/cluster.go
func (cp *clusterProxy) MemberList(ctx context.Context, r *pb.MemberListRequest) (*pb.MemberListResponse, error) {
	if cp.advaddr != "" {
		if cp.prefix != "" {
			mbs, err := cp.membersFromUpdates()
			if err != nil {
				return nil, err
			}
			if len(mbs) > 0 {
				return &pb.MemberListResponse{Members: mbs}, nil
			}
		}
		// prefix is empty or no grpc-proxy members haven't been registered
		hostname, _ := os.Hostname()
		return &pb.MemberListResponse{Members: []*pb.Member{{Name: hostname, ClientURLs: []string{cp.advaddr}}}}, nil
	}
	return cp.clus.MemberList(ctx, r)
}
```

`--resolver-prefix` 非空要求 `--resolver-ttl >= 1`；TTL 大于 0 又要求 prefix 非空，且此时 advertise URL 不能为空。endpoint 的 metadata 保存 hostname，但 naming resolver 后续只会使用其中的 `Addr`。

两组 TLS flag 别搞混：`--cert-file` / `--key-file` / `--trusted-ca-file` / `--auto-tls` 是**对客户端**的，`--cert` / `--key` / `--cacert` 是**对 etcd** 的；另有 `--insecure-skip-tls-verify`，仅应用于测试。`--metrics-addr` 起独立接口同时服务 `/health` 与 `/metrics`。

> [!WARNING]
> 主接口同时服务 HTTP/2 与 HTTP/1.1。若按上面例子配了 TLS，用 `curl` 打 `/metrics`、`/health` 时需显式 `--http1.1`，否则协议协商失败拿不到响应。改用 `--metrics-addr` 起的独立接口则无此限制。

### Selected Flags and Defaults

| flag | 默认值 | 作用 |
| :--- | :--- | :--- |
| `--experimental-serializable-ordering` | `false` | 保证 serializable 读在各 endpoint 上的 store revision 单调递增 |
| `--experimental-leasing-prefix` | 空 | 断连线性读所用的 leasing 元数据前缀 |
| `--experimental-enable-grpc-logging` | `false` | 打印所有 gRPC 请求与响应 |
| `--max-send-bytes` | `1.5 * 1024 * 1024` | 发送消息上限（`defaultGRPCMaxCallSendMsgSize`） |
| `--max-recv-bytes` | `math.MaxInt32` | 接收消息上限 |
| `--data-dir` | `default.proxy` | proxy 数据目录参数；不使其成为 Raft 成员 |

前两个带 `experimental` 前缀的选项默认**关闭**，语义随版本变，别写死在运维脚本里当稳定契约。

### Relationship with Cluster Operations

proxy **不是 Raft 成员、不承担持久集群状态角色，因此不计入 quorum**；它的 watch 表、lease 复用状态、Range 缓存和 discovery 状态都是从后端派生或用于转发的运行时状态。某个 proxy 挂掉不会改变 etcd 集群成员状态，但会中断依赖它的客户端，所以生产部署应避免让单个 proxy 成为唯一入口。

proxy 也不是天然的单点：`clientv3.Client` 可以配置多个 etcd endpoint，请求由客户端侧 endpoint 选择与重试逻辑处理，并非所有流量永久收敛到某一台 member；部署多个 proxy 还能分摊客户端连接和 watch / lease 合并压力。proxy 更适合大量 watch / lease、读多写少且希望屏蔽后端拓扑变化的场景，但不是后端高可用的替代品。成员变更、配额、备份恢复仍见 [cluster](/docs/CS/Framework/etcd/cluster.md)，客户端侧重试与一致性读语义见 [client](/docs/CS/Framework/etcd/client.md)。

## grpc-gateway (REST Gateway) Changed to Flag

### Subcommand Form No Longer Exists

`server/etcdmain/` 没有 `grpc_gateway.go`。分发逻辑在 `main.go`：

```go
// server/etcdmain/main.go
func Main(args []string) {
	checkSupportArch()

	if len(args) > 1 {
		cmd := args[1]
		switch cmd {
		case "gateway", "grpc-proxy":
			if err := rootCmd.Execute(); err != nil {
				fmt.Fprint(os.Stderr, err)
				os.Exit(1)
			}
			return
		}
	}

	startEtcdOrProxyV2(args)
}
```

`grpc-gateway` 不在 case 列表里，会掉到 `startEtcdOrProxyV2`——被当成启动 server 的参数解析，结果是启动失败或报未知 flag，不会启动任何网关。

### Current Form: etcd server Startup Flags

配置字段在 `server/embed/config.go`：

```go
// server/embed/config.go
	// EnableGRPCGateway enables grpc gateway.
	// The gateway translates a RESTful HTTP API into gRPC.
	EnableGRPCGateway bool `json:"enable-grpc-gateway"`
```

v3.7.4 的 `NewConfig` 已把该字段设为 `true`，所以 grpc-gateway **默认启用**；要关闭用 `--enable-grpc-gateway=false`。默认情况下 HTTP 与 gRPC 共用 `--listen-client-urls`，但这不是硬限制：设置 `--listen-client-http-urls` 后会创建 HTTP-only listener，并从 `--listen-client-urls` 对应的 listener 上移除 HTTP service。

```bash
# 默认启用，HTTP 与 gRPC 共用 2379
etcd \
  --listen-client-urls=http://127.0.0.1:2379 \
  --advertise-client-urls=http://127.0.0.1:2379

# 显式关闭 REST gateway
etcd --enable-grpc-gateway=false \
  --listen-client-urls=http://127.0.0.1:2379 \
  --advertise-client-urls=http://127.0.0.1:2379

# 可选：把 HTTP 拆到独立监听地址
etcd \
  --listen-client-urls=http://127.0.0.1:2379 \
  --listen-client-http-urls=http://127.0.0.1:2378 \
  --advertise-client-urls=http://127.0.0.1:2379
```

运行时实现在 `server/embed/serve.go` 的 `registerGateway`，由 `serve()` 按 `s.Cfg.EnableGRPCGateway` 决定是否装配。它先通过连接工厂反连本机一个能提供 gRPC 的 listener，再把 KV、Watch、Lease、Cluster、Maintenance、Auth、Lock、Election 的生成 handler 注册到 `gw.NewServeMux`：

```go
// server/embed/serve.go
type registerHandlerFunc func(context.Context, *gw.ServeMux, *grpc.ClientConn) error

func (sctx *serveCtx) registerGateway(dial func(ctx context.Context) (*grpc.ClientConn, error)) (*gw.ServeMux, error) {
	ctx := sctx.ctx

	conn, err := dial(ctx)
	if err != nil {
		return nil, err
	}

	// Refer to https://grpc-ecosystem.github.io/grpc-gateway/docs/mapping/customizing_your_gateway/
	gwmux := gw.NewServeMux(
		gw.WithMarshalerOption(gw.MIMEWildcard,
			&gw.HTTPBodyMarshaler{
				Marshaler: &gw.JSONPb{
					MarshalOptions: protojson.MarshalOptions{
						UseProtoNames:   true,
						EmitUnpopulated: false,
					},
					UnmarshalOptions: protojson.UnmarshalOptions{
						DiscardUnknown: true,
					},
				},
			},
		),
	)

	handlers := []registerHandlerFunc{
		etcdservergw.RegisterKVHandler,
		etcdservergw.RegisterWatchHandler,
		etcdservergw.RegisterLeaseHandler,
		etcdservergw.RegisterClusterHandler,
		etcdservergw.RegisterMaintenanceHandler,
		etcdservergw.RegisterAuthHandler,
		v3lockgw.RegisterLockHandler,
		v3electiongw.RegisterElectionHandler,
	}
	for _, h := range handlers {
		if err := h(ctx, gwmux, conn); err != nil {
			return nil, err
		}
	}
	sctx.startHandler(nil, func() error {
		<-ctx.Done()
		if cerr := conn.Close(); cerr != nil {
			sctx.lg.Warn(
				"failed to close connection",
				zap.String("address", sctx.l.Addr().String()),
				zap.Error(cerr),
			)
		}
		return nil
	})

	return gwmux, nil
}
```

这些 handler 来自对应 protobuf 包中由 `google.api.http` 注解生成的 `gw` 代码，例如 `api/v3/etcdserverpb/gw`、`server/etcdserver/api/v3lock/v3lockpb/gw` 和 `server/etcdserver/api/v3election/v3electionpb/gw`。`createMux` 把 gateway 挂在 `/v3/`，并用 `wsproxy.WebsocketProxy` 包装以支持 watch 流。

marshaler 的选项值得注意：`UseProtoNames: true` + `EmitUnpopulated: false` + `DiscardUnknown: true`。也就是 **JSON 字段名用 proto 的原始下划线命名**（`range_end` 而非 `rangeEnd`），未知字段静默忽略。`Etcd.grpcGatewayDial` 在拆分 HTTP 时会避开 `httpOnly` context，使用 `grpc.NewClient` 反连本机 gRPC listener；TLS 场景信任本地 server 证书，server 关闭时取消 context 并关闭这条内部连接。

### REST Path

路径前缀 `/v3/`，仅对应 proto 中显式声明了 `google.api.http` 的 RPC：

| gRPC method | REST 路径 |
| :--- | :--- |
| `KV.Range` | `POST /v3/kv/range` |
| `KV.Put` | `POST /v3/kv/put` |
| `KV.Txn` | `POST /v3/kv/txn` |
| `KV.DeleteRange` | `POST /v3/kv/deleterange` |
| `Watch.Watch` | `POST /v3/watch` |
| `Lease.LeaseGrant` | `POST /v3/lease/grant` |
| `Cluster.MemberList` | `POST /v3/cluster/member/list` |
| `Auth.Authenticate` | `POST /v3/auth/authenticate` |

`KV.RangeStream` 是刻意只保留在 gRPC 的 streaming RPC。grpc-proxy 的实现返回 `Unimplemented`；grpc-gateway 则**没有生成 REST handler，也没有对应的 HTTP 路径**，不能把这两件事混为一谈：

```proto
// api/etcdserverpb/rpc.proto
  // RangeStream gets the keys in the range from the key-value store.
  //
  // This RPC is intentionally gRPC-only and does not provide a
  // grpc-gateway REST mapping, because streaming chunked responses
  // are not a good fit for standard JSON/REST semantics.
  rpc RangeStream(RangeRequest) returns (stream RangeStreamResponse) {
  }
```

字节字段（`key`、`value`、`range_end`）用 **base64**：

```bash
# "foo" 的 base64 是 "Zm9v"
curl -L http://localhost:2379/v3/kv/range \
  -X POST -d '{"key":"Zm9v","range_end":"","limit":10}'
```

> [!WARNING]
> 走网关的写请求与直连 gRPC 走**同一条 Raft 链路**，一致性语义不变；但多一跳序列化，且 JSON 的 base64 心智负担大（做前缀扫描要自己算 `range_end` 的 base64）。**生产路径仍推荐直连 gRPC 客户端**。网关更适合调试与异构客户端接入。

## Tension Between the cache Module and This Narrative

v3.7.4 源码包含独立的 Go module `cache/`（`cache/go.mod` 声明 `module go.etcd.io/etcd/cache/v3`，并登记在 `go.work` 的 `use` 列表里）。它是一个**客户端侧**的实验性缓存库：`Cache` 类型为某个 key-prefix 维护一份 watch，把事件通过 `demux` 扇出给本地多个 watcher，并维护最近一次观测到的快照。

按第一直觉，它看起来像是"客户端版的小型 proxy"，甚至像能替代 grpc-proxy 的 watch 合并。**但当前源码明确不支持把它与 grpc-proxy 配合使用**，这句话写在 `Cache` 类型与 `New` 构造函数的注释里：

```go
// cache/cache.go
// Cache buffers a single etcd Watch for a given key‐prefix and fan‐outs local watchers.
//
// Note: gRPC proxy is not supported. Cache relies on RequestProgress RPCs,
// which the gRPC proxy does not forward.
```

更精确的机制是：`clientv3.Watcher.RequestProgress` 在**已有 watch stream** 中发送 `WatchProgressRequest`，`progress_requestor.go` 在有等待者时周期性触发它。grpc-proxy 的 `watchProxyStream.recvLoop` 只处理 create / cancel，其他请求类型走 unsupported 分支，不会把 progress request 转发给后端。于是依赖 progress 来判断是否已追到目标 revision 的等待可能超时。

但不能据此断言 cache 永远无法 ready：`watchEvents` 在收到首个 watch response 时就会把 ready 置位；真正没有保障的是 progress-driven 的追平等待。选型时，`cache/` 用于**客户端进程内**复用 prefix watch 和快照，`etcd grpc-proxy start` 用于**网络层**多客户端 watch / lease 合并与 namespace 视图；按当前实现，两者不应叠加使用。

## Pitfall List

> [!WARNING]
> 每一条都对应"按旧版印象操作 v3.7.4 会踩的坑"。

1. **`etcd gateway` 是 L4 TCP 代理，没有任何 L7 能力。** 别指望它做 namespace 隔离、watch 合并或 lease 合并；它对后端的判断也只是 TCP 可达性，不是 etcd API / quorum 健康检查。
2. **`etcd gateway` 与 `etcd grpc-proxy` 是两个并存的子命令，不是替代关系。** 前者转发 TCP 字节，后者解析 etcd v3 gRPC API 并维护自己的运行时状态。
3. **`etcd grpc-gateway` 子命令不存在。** switch 只认 `"gateway"` 与 `"grpc-proxy"`。REST 网关是 etcd server 进程内的 flag。
4. **REST gateway 在 v3.7.4 默认启用。** 关闭用 `--enable-grpc-gateway=false`；默认与 gRPC 共用 client listener，但 `--listen-client-http-urls` 可以拆出 HTTP-only listener。
5. **grpc-proxy 仍在 `server/v3` module。** 代码在 `server/proxy/grpcproxy/`；只有顶层 `cache/` 是独立 module `go.etcd.io/etcd/cache/v3`。
6. **别把 grpc-proxy 的 flag 套到 gateway 上。** `--namespace`、`--resolver-prefix`、`--resolver-ttl`、`--advertise-client-url`、`--metrics-addr` 都是 grpc-proxy 的；TCP gateway 只接受自己的端点、监听与发现选项。
7. **grpc-proxy 的两组 TLS flag 方向相反。** `--cert-file` / `--key-file` / `--trusted-ca-file` / `--auto-tls` 是对**客户端**；`--cert` / `--key` / `--cacert` 是对 **etcd**。填反的表现是"proxy 起来但连不上后端"或"客户端连不上 proxy"。
8. **实验性 flag 不要写死。** `--experimental-serializable-ordering` 与 `--experimental-leasing-prefix` 默认关闭且语义随版本变；`--experimental-enable-grpc-logging` 会打印全部 gRPC 流量，生产环境慎开。
9. **顶层 `cache/` 当前不支持经过 grpc-proxy 使用。** proxy 不转发 watch stream 中的 progress request，依赖 progress 追平 revision 的等待会受影响；这不等于 cache 永远无法 ready，首条 watch response 仍会置位。
10. **watch revision 警告要限定条件。** 未指定 start revision 时，加入已有 current-watch upstream 的边界可能早于最新 store revision；取消响应使用最后一次已发送 header，revision 可能滞后。明确 start revision 的重复事件仍有 `nextrev` 防护。
11. **proxy discovery 不是 etcd membership。** `MemberList` 在 advertise URL + prefix 下返回已发现的 proxy endpoint 投影，未拉到时只返回自身；无 prefix 时也只返回自身；只有 advertise URL 为空才透传后端真实成员列表。
12. **`RangeStream` 没有"REST 等价路径"。** grpc-proxy 返回 `Unimplemented`，grpc-gateway 则没有为该 RPC 生成 HTTP mapping；这是两种不同的不支持方式。
13. **主接口上用 `curl` 打 `/metrics`、`/health` 需要 `--http1.1`**（当配了 TLS 时），否则协议协商失败；或改用 `--metrics-addr` 的独立接口。
14. **peer 流量不要过 gateway。** gateway 不区分 2379 / 2380，把 peer 流量也转发会破坏每个成员直连对端的模型（这是 [net](/docs/CS/Framework/etcd/net.md) 里 `peer` 建立的前提）。

## Links

- [security](/docs/CS/Framework/etcd/security.md)
- [watch](/docs/CS/Framework/etcd/watch.md)
- [lease](/docs/CS/Framework/etcd/lease.md)
- [tuning](/docs/CS/Framework/etcd/tuning.md)
- [compare](/docs/CS/Framework/etcd/compare.md)

## References

1. [etcd Documentation - gRPC proxy](https://etcd.io/docs/v3.7/op-guide/grpc_proxy/)
2. [etcd Documentation - gRPC gateway](https://etcd.io/docs/v3.7/dev-guide/api_grpc_gateway/)
3. [etcd Documentation - gRPC naming](https://etcd.io/docs/v3.7/dev-guide/grpc_naming/)
4. [etcd v3.7.4 - TCP gateway](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdmain/gateway.go)
5. [etcd v3.7.4 - tcpproxy](https://github.com/etcd-io/etcd/blob/v3.7.4/server/proxy/tcpproxy/userspace.go)
6. [etcd v3.7.4 - grpc-proxy KV](https://github.com/etcd-io/etcd/blob/v3.7.4/server/proxy/grpcproxy/kv.go)
7. [etcd v3.7.4 - grpc-proxy cluster](https://github.com/etcd-io/etcd/blob/v3.7.4/server/proxy/grpcproxy/cluster.go)
8. [etcd v3.7.4 - embedded grpc-gateway](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/serve.go)
9. [etcd v3.7.4 - protobuf REST mappings](https://github.com/etcd-io/etcd/blob/v3.7.4/api/etcdserverpb/rpc.proto)
10. [etcd v3.7.4 - client cache](https://github.com/etcd-io/etcd/blob/v3.7.4/cache/cache.go)

# Boot and Lifecycle

## Introduction

本篇深潜 etcd 的**启动与生命周期**：从 `make build`、静态 / DNS 发现部署，到进程启动链 `Main → startEtcdOrProxyV2 → startEtcd → embed.StartEtcd → NewServer → Server.Start（异步 run）→ serveClients`，再到外置化后的 raft（`go.etcd.io/raft/v3`）如何接线进来。raft 事件循环与 `Ready` 五步消费见 [raft](/docs/CS/Framework/etcd/raft.md)；客户端请求在 server 侧的处理路径见 [request](/docs/CS/Framework/etcd/request.md)。

> 版本基线：etcd 3.7.4（commit 2e8a5c99，Go 1.26）。以下片段均取自该 tag。

3.7.4 相对旧资料的几个反直觉点：

- **启动不再是扁平的 `NewServer` 直接建对象**：`NewServer` 第一跳是 `bootstrap(cfg)`——一个把 backend / WAL / cluster / storage / raft 依次装配的阶段机；已有 WAL 时，`buildConfStateFromV3store` 才从 backend 成员表重建 `ConfState`。
- **raft 是独立 module**：本基线使用 `go.etcd.io/raft/v3 v3.7.0`；主仓库保留调用侧，包成 `raftNode` 消费 raft 的 `Ready`。不要把“独立 module”误写成“3.7 才首次外置”。
- **`run()` 主循环已无 v2store 的 TTL 同步逻辑**：旧的 `getSyncC()` / `s.v2store.HasTTLKeys()` / `s.sync()` 分支在 3.7.4 的 `run()` 里不存在。但 v2 HTTP/active 数据面移除不等于 `v2store` 包被删掉：`EventHistory`、membership snapshot 等兼容代码仍在。

## Build and Deployment

构建入口是根目录 `make build`。快速起一个三节点本地集群用 `goreman -f Procfile start`（Profile 见源码根 `Procfile`）；生产部署还支持静态配置与 DNS 动态发现。

etcd 整体架构可分为几层：client（clientv3 / etcdctl / embed）、network（gRPC 与 HTTP gateway 接入）、raft 状态机、功能逻辑层（KVServer / MVCC / Auth / Lease / Compactor）、storage（WAL / Snapshot / bbolt）。v3 相对 v2 的核心改进是引入 B-tree + bbolt 实现 MVCC、数据模型从层次目录改为扁平 key-value、用 gRPC + protobuf + HTTP/2 多路复用、用 Lease 优化 TTL、支持范围/分页查询。这一演进的完整对比见 [v2](/docs/CS/Framework/etcd/v2.md) 与 [etcd](/docs/CS/Framework/etcd/etcd.md)。

## The Entry Chain

进程入口 `etcdmain.Main` 只在 `gateway` / `grpc-proxy` 子命令时走 cobra rootCmd，否则直接 `startEtcdOrProxyV2`：

```go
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

`startEtcdOrProxyV2` 解析配置、探测默认 host，并按数据目录类型选择路径：member 或空目录调用 `startEtcd`，旧 v2 proxy 目录直接报错。这里必须区分四个边界：

- listener bind 只表示 socket 已创建，不表示 HTTP/gRPC 服务已经 `Serve`。
- `embed.StartEtcd` 返回前完成同步装配并启动异步服务，但**不保证已加入集群或 ready**。
- `EtcdServer.Start()` 必须非阻塞；它在 `start()` 末尾用 `go s.run()` 启动主循环，返回同样不是 ready。
- `startEtcd` 等 `ReadyNotify()` 或 `StopNotify()` 后才返回。正常 ready 路径随后通知 systemd，再阻塞等待 stop/error；因此不能写成“`startEtcdOrProxyV2` 返回时尚未加入集群”。

`server/embed/etcd.go` 的 `StartEtcd` 注释直接明确了返回边界：

```go
// StartEtcd launches the etcd server and HTTP handlers for client/server communication.
// The returned Etcd.Server is not guaranteed to have joined the cluster. Wait
// on the Etcd.Server.ReadyNotify() channel to know when it completes and is ready for use.
```

`StartEtcd` 在 `NewServer` 成功后启动 server 与各类 listener handler，但这些调用不等待 ready：

```go
	e.Server.Start()

	e.servePeers()

	e.serveClients()

	if err = e.serveMetrics(); err != nil {
		return e, err
	}
```

`server/etcdmain/etcd.go` 的 `startEtcd` 才补上启动握手：

```go
func startEtcd(cfg *embed.Config) (<-chan struct{}, <-chan error, error) {
	e, err := embed.StartEtcd(cfg)
	if err != nil {
		return nil, nil, err
	}
	osutil.RegisterInterruptHandler(e.Close)
	select {
	case <-e.Server.ReadyNotify(): // wait for e.Server to join the cluster
	case <-e.Server.StopNotify(): // publish aborted from 'ErrStopped'
	}
	return e.Server.StopNotify(), e.Err(), nil
}
```

正常 ready 路径的收尾顺序是“通知 systemd → 等待 stop/error”：

```go
	osutil.HandleInterrupts(lg)

	// At this point, the initialization of etcd is done.
	// The listeners are listening on the TCP ports and ready
	// for accepting connections. The etcd instance should be
	// joined with the cluster and ready to serve incoming
	// connections.
	notifySystemd(lg)

	select {
	case lerr := <-errc:
		// fatal out on listener errors
		lg.Fatal("listener failed", zap.Error(lerr))
	case <-stopped:
	}

	osutil.Exit(0)
```

整条启动调用链：

```dot
digraph startup {
  rankdir=TB;
  node [shape=box, style=rounded, fontsize=10];

  subgraph cluster_entry {
    label="入口 / etcdmain";
    main [label="etcdmain.Main"];
    proxy [label="startEtcdOrProxyV2"];
    se [label="startEtcd\n等 ReadyNotify / StopNotify"];
    notify [label="notifySystemd"];
    wait [label="等待 stop / listener error"];
    main -> proxy -> se -> notify -> wait;
  }

  subgraph cluster_embed {
    label="嵌入层 / server/embed";
    eStart [label="embed.StartEtcd"];
    bind [label="创建 peer / client listener\nbind ≠ ready"];
    serve [label="servePeers / serveClients / serveMetrics\n异步启动"];
    eStart -> bind;
  }

  subgraph cluster_server {
    label="Server 层 / etcdserver";
    ns [label="NewServer → bootstrap"];
    st [label="EtcdServer.Start\ngo run()"];
    rn [label="raftNode.start(rh)"];
    ready [label="publishV3 经 Raft 成功\n关闭 ReadyNotify"];
    ns -> st -> rn -> ready;
  }

  se -> eStart [label="调用"];
  bind -> ns [label="NewServer"];
  st -> serve [label="启动 handler"];
  ready -> se [label="握手"];
  ready -> serve [label="serveCtx 放行"];
}
```

## The Bootstrap Chain

`embed.StartEtcd` 校验配置、建 peer / client listener、装配 `ServerConfig`（字段名一一对应 embed flag，见 [embed](/docs/CS/Framework/etcd/embed.md)），最后 `etcdserver.NewServer(srvcfg)`。后者第一跳是 `bootstrap`——阶段机依次建 backend / WAL / cluster / storage / raft：

```go
func bootstrap(cfg config.ServerConfig) (b *bootstrappedServer, err error) {
	if cfg.MaxRequestBytes > recommendedMaxRequestBytes {
		cfg.Logger.Warn(
			"exceeded recommended request limit",
			zap.Uint("max-request-bytes", cfg.MaxRequestBytes),
			zap.String("max-request-size", humanize.Bytes(uint64(cfg.MaxRequestBytes))),
			zap.Int("recommended-request-bytes", recommendedMaxRequestBytes),
			zap.String("recommended-request-size", recommendedMaxRequestBytesString),
		)
	}

	if terr := fileutil.TouchDirAll(cfg.Logger, cfg.DataDir); terr != nil {
		return nil, fmt.Errorf("cannot access data directory: %w", terr)
	}

	if terr := fileutil.TouchDirAll(cfg.Logger, cfg.MemberDir()); terr != nil {
		return nil, fmt.Errorf("cannot access member directory: %w", terr)
	}
	ss := bootstrapSnapshot(cfg)
	prt, err := rafthttp.NewRoundTripper(cfg.PeerTLSInfo, cfg.PeerDialTimeout())
	if err != nil {
		return nil, err
	}

	haveWAL := wal.Exist(cfg.WALDir())
	backend, err := bootstrapBackend(cfg, haveWAL)
	if err != nil {
		return nil, err
	}
	var bwal *bootstrappedWAL

	if haveWAL {
		if err = fileutil.IsDirWriteable(cfg.WALDir()); err != nil {
			return nil, fmt.Errorf("cannot write to WAL directory: %w", err)
		}
		cfg.Logger.Info("Bootstrapping WAL from snapshot")
		bwal, err = bootstrapWALFromSnapshot(cfg, backend.snapshot, backend.ci)
		if err != nil {
			backend.Close()
			return nil, err
		}
	}

	cfg.Logger.Info("bootstrapping cluster")
	cluster, err := bootstrapCluster(cfg, bwal, prt)
	if err != nil {
		backend.Close()
		return nil, err
	}

	cfg.Logger.Info("bootstrapping storage")
	s := bootstrapStorage(cfg, backend, bwal, cluster)

	if err = cluster.Finalize(cfg, s); err != nil {
		backend.Close()
		return nil, err
	}

	if haveWAL {
		sn := s.wal.snapshot
		if sn == nil {
			sn = &raftpb.Snapshot{}
		}
		cs := buildConfStateFromV3store(cfg.Logger, backend.be)

		sn.Metadata.ConfState = &cs
		s.wal.snapshot = sn

		cfg.Logger.Info("Constructed a new raft snapshot from v3 state", zap.Uint64("index", sn.Metadata.GetIndex()),
			zap.Uint64("term", sn.Metadata.GetTerm()), zap.String("confState", sn.Metadata.ConfState.String()))
	}

	cfg.Logger.Info("bootstrapping raft")
	raft := bootstrapRaft(cfg, cluster, s.wal)
	return &bootstrappedServer{
		prt:     prt,
		ss:      ss,
		storage: s,
		cluster: cluster,
		raft:    raft,
	}, nil
}
```

真实顺序可归纳为：

1. 创建 data 目录与 member 目录。
2. 初始化 snapshotter，并创建 peer transport。
3. 探测 WAL 是否存在，打开或恢复 v3 backend。
4. 若存在 WAL，先检查 WAL 目录可写，再从 backend snapshot 恢复 WAL；否则在 storage 阶段创建新 WAL。
5. 恢复 cluster 成员关系。
6. 装配 storage（backend + WAL）。
7. `cluster.Finalize` 完成集群成员校验与本地成员落盘。
8. 若存在 WAL，从 v3 backend 成员表重建 `ConfState` 并回填 raft snapshot metadata。
9. 最后初始化 raft：无 WAL 时按 cluster 启动，有 WAL 时从 WAL 重启。

当前基线在存在 WAL 的恢复路径上，用 backend 里的成员重建 `ConfState`，并写回 raft 快照的 metadata——这就是“从 v3store 引导”：

```go
func buildConfStateFromV3store(lg *zap.Logger, be backend.Backend) raftpb.ConfState {
	members, _ := schema.NewMembershipBackend(lg, be).MustReadMembersFromBackend()
	var (
		voters   []uint64
		learners []uint64
	)
	for _, m := range members {
		if m.IsLearner {
			learners = append(learners, uint64(m.ID))
		} else {
			voters = append(voters, uint64(m.ID))
		}
	}
	return raftpb.ConfState{
		Voters:   voters,
		Learners: learners,
	}
}
```

> [!NOTE]
> 磁盘数据布局（`.snap` / `.wal` / `db`）与备份恢复见 [cluster](/docs/CS/Framework/etcd/cluster.md)。

### V2 Compatibility Boundary

v2 的正确口径是“**HTTP/active 数据面已移除，兼容代码仍保留**”。3.7 的升级文档列出 v2 HTTP API、v2-on-v3 emulation、v2 discovery 与 client/v2 包已移除；但 3.7.4 源码仍有 `server/etcdserver/api/v2store`，例如：

```go
type EventHistory struct {
	Queue      eventQueue
	StartIndex uint64
	LastIndex  uint64
	rwl        sync.RWMutex
}
```

快照路径也仍会生成 v2 格式的 membership 数据，用于兼容旧快照布局：

```go
// createMergedSnapshotMessage creates a snapshot message that contains: raft status (term, conf),
// a snapshot of v2 store inside raft.Snapshot as []byte, a snapshot of v3 KV in the top level message
// as ReadCloser.
func (s *EtcdServer) createMergedSnapshotMessage(m *raftpb.Message, snapt, snapi uint64, confState *raftpb.ConfState) *snap.Message {
	lg := s.Logger()
	// get a snapshot of v2 store as []byte
	d := GetMembershipInfoInV2Format(lg, s.cluster)
```

因此，看到 `v2store` 或 `EventHistory` 不能推断 v2 API 仍可读写；它们保留的是内部兼容与快照生成能力。启动成员恢复本身已经走 v3 backend。

## Raft as an External Module

当前基线中，`bootstrapRaft` 调用 `raft.RestartNode` / `raft.StartNode` 拿到 `raft.Node`，再交给主仓库的 `newRaftNode(cfg)` 包成 `raftNode`。`raftNode` 是 etcd 与 Raft module 的边界，用一组 channel 把 Raft 输出接到 server——`applyc` 送待 apply 条目、`readStateC` 送 ReadIndex 结果、`msgSnapC` 送快照消息：

```go
type raftNode struct {
	lg *zap.Logger

	tickMu *sync.RWMutex
	// timestamp of the latest tick
	latestTickTs time.Time
	raftNodeConfig

	// a chan to send/receive snapshot
	msgSnapC chan *raftpb.Message

	// a chan to send out apply
	applyc chan toApply

	// a chan to send out readState
	readStateC chan raft.ReadState

	// utility
	ticker *time.Ticker
	// contention detectors for raft heartbeat message
	td *contention.TimeoutDetector

	stopped chan struct{}
	done    chan struct{}
}

type raftNodeConfig struct {
	lg *zap.Logger

	// to check if msg receiver is removed from cluster
	isIDRemoved func(id uint64) bool
	raft.Node
	raftStorage *raft.MemoryStorage
	storage     serverstorage.Storage
	heartbeat   time.Duration // for logging
	// transport specifies the transport to send and receive msgs to members.
	// Sending messages MUST NOT block. It is okay to drop messages, since
	// clients should timeout and reissue their messages.
	// If transport is nil, server will panic.
	transport rafthttp.Transporter
}
```

`raftNode.start(rh *raftReadyHandler)` 消费外置 raft 的 `Ready`，`rh` 回调把 leadership / commit index 变化反馈给 server。共识算法本身（选主、日志复制）在 `go.etcd.io/raft/v3` v3.7.0，主仓库只有调用侧——细节见 [raft](/docs/CS/Framework/etcd/raft.md) 与 [Raft 共识算法](/docs/CS/Distributed/Consensus/Raft.md)。

## serveClients and cmux

`StartEtcd` 依次起 `servePeers` / `serveClients` / `serveMetrics`。`serveClients` 为每个监听地址起一个 goroutine 调 `serveCtx.serve`，并用 cmux 在同一端口上按 HTTP/1 与 HTTP/2 分流（gRPC 走 HTTP/2，REST/gateway 走 HTTP/1）：

```go
func (e *Etcd) serveClients() {
	if !e.cfg.ClientTLSInfo.Empty() {
		e.cfg.logger.Info(
			"starting with client TLS",
			zap.String("tls-info", fmt.Sprintf("%+v", e.cfg.ClientTLSInfo)),
			zap.Strings("cipher-suites", e.cfg.CipherSuites),
		)
	}

	// Start a client server goroutine for each listen address
	mux := http.NewServeMux()
	etcdhttp.HandleDebug(mux)
	etcdhttp.HandleVersion(mux, e.Server)
	etcdhttp.HandleMetrics(mux)
	etcdhttp.HandleHealth(e.cfg.logger, mux, e.Server)

	var gopts []grpc.ServerOption
	if e.cfg.GRPCKeepAliveMinTime > time.Duration(0) {
		gopts = append(gopts, grpc.KeepaliveEnforcementPolicy(keepalive.EnforcementPolicy{
			MinTime:             e.cfg.GRPCKeepAliveMinTime,
			PermitWithoutStream: false,
		}))
	}
	if e.cfg.GRPCKeepAliveInterval > time.Duration(0) &&
		e.cfg.GRPCKeepAliveTimeout > time.Duration(0) {
		gopts = append(gopts, grpc.KeepaliveParams(keepalive.ServerParameters{
			Time:    e.cfg.GRPCKeepAliveInterval,
			Timeout: e.cfg.GRPCKeepAliveTimeout,
		}))
	}
	gopts = append(gopts, e.cfg.GRPCAdditionalServerOptions...)

	splitHTTP := false
	for _, sctx := range e.sctxs {
		if sctx.httpOnly {
			splitHTTP = true
		}
	}

	// start client servers in each goroutine
	for _, sctx := range e.sctxs {
		s := sctx
		e.startHandler(func() error {
			return s.serve(e.Server, &e.cfg.ClientTLSInfo, mux, e.errHandler, e.grpcGatewayDial(splitHTTP), splitHTTP, gopts...)
		})
	}
}
```

listener 已在更早的 `configureClientListeners` 中创建，但 `serveCtx.serve` 必须先通过 ready 握手，才创建 cmux 并启动 HTTP/gRPC `Serve`：

```go
	select {
	case <-s.StoppingNotify():
		return errors.New("server is stopping")
	case <-s.ReadyNotify():
	}

	sctx.lg.Info("ready to serve client requests")

	m := cmux.New(sctx.l)
	var server func() error
	onlyGRPC := splitHTTP && !sctx.httpOnly
	onlyHTTP := splitHTTP && sctx.httpOnly
	grpcEnabled := !onlyHTTP
	httpEnabled := !onlyGRPC
```

之后按 insecure / secure、grpc / http 组合注册服务：v3rpc.Server 注册 KV / Watch / Lease / Auth / Election / Lock 等 gRPC 服务，HTTP mux 挂 basic handler、metrics、health。gRPC gateway 在此注册（见 [gateway](/docs/CS/Framework/etcd/gateway.md)）。

> [!WARNING]
> `--listen-metrics-urls` 地址上的 `/metrics` 与 `/health` 不受 RBAC 保护（见 [monitoring](/docs/CS/Framework/etcd/monitoring.md)）。

## The Run Loop

`EtcdServer.Start()` 只做同步初始化并挂载后台循环，不等待 `run()`：

```go
func (s *EtcdServer) Start() {
	s.start()
	s.GoAttach(func() { s.adjustTicks() })
	s.GoAttach(func() { s.publishV3(s.Cfg.ReqTimeout()) })
	s.GoAttach(s.purgeFile)
	s.GoAttach(func() { monitorFileDescriptor(s.Logger(), s.stopping) })
	s.GoAttach(s.monitorClusterVersions)
	s.GoAttach(s.monitorStorageVersion)
	s.GoAttach(s.read.LinearizableReadLoop)
	s.GoAttach(s.monitorKVHash)
	s.GoAttach(s.monitorCompactHash)
	s.GoAttach(s.monitorDowngrade)
}
```

`start()` 的最后明确把主循环放进 goroutine：

```go
	// TODO: if this is an empty log, writes all peer infos
	// into the first entry
	go s.run()
```

`run()` 先建立 `raftReadyHandler` 回调并调用 `s.r.start(rh)`，随后进入 `select` 主循环。其事件源与处理如下：

```go
	var expiredLeaseC <-chan []*lease.Lease
	if s.lessor != nil {
		expiredLeaseC = s.lessor.ExpiredLeasesC()
	}

	for {
		select {
		case ap := <-s.r.apply():
			f := schedule.NewJob("server_applyAll", func(context.Context) { s.applyAll(&ep, &ap) })
			sched.Schedule(f)
		case leases := <-expiredLeaseC:
			s.revokeExpiredLeases(leases)
		case err := <-s.errorc:
			lg.Warn("server error", zap.Error(err))
			lg.Warn("data-dir used by this member must be removed")
			return
		case <-s.stop:
			return
		}
	}
```

| 事件源 | 处理 |
| :--- | :--- |
| `s.r.apply()` | 取出 apply 包，由 `FIFOScheduler` 按序 `applyAll`（见 [request](/docs/CS/Framework/etcd/request.md)） |
| `expiredLeaseC` | `revokeExpiredLeases` 撤销过期租约（见 [lease](/docs/CS/Framework/etcd/lease.md)） |
| `s.errorc` | 打 warn、标记数据目录需清理后返回（致命） |
| `s.stop` | 退出循环，进入 defer 清理（停 raft → Cleanup → 关 done） |

退出主循环后，defer 先关闭 `stopping`、等待后台 goroutine，再停 raft 与清理资源：

```go
	defer func() {
		s.wgMu.Lock() // block concurrent waitgroup adds in GoAttach while stopping
		close(s.stopping)
		s.wgMu.Unlock()
		s.cancel()
		sched.Stop()

		// wait for goroutines before closing raft so wal stays open
		s.wg.Wait()

		// must stop raft after scheduler-- etcdserver can leak rafthttp pipelines
		// by adding a peer after raft stops the transport
		s.r.stop()

		s.Cleanup()

		close(s.done)
	}()
```

> [!NOTE]
> 当前 `run()` 不含由 `getSyncC()` 触发、检查 `s.v2store.HasTTLKeys()` 后调用 `s.sync` 的分支。这只能说明 v2 TTL 同步不参与 server 主循环，不能扩大成“v2store 兼容代码已全部删除”（见 [v2](/docs/CS/Framework/etcd/v2.md)）。

## Readiness and Health

`ReadyNotify()` 是启动握手，不是 leader 身份，也不是持续健康保证。`publishV3` 把本地成员属性封装成 `ClusterMemberAttrSet`，经 `raftRequest` 成功返回后关闭 `readych`：

```go
		ctx, cancel := context.WithTimeout(s.ctx, timeout)
		_, err := s.raftRequest(ctx, &pb.InternalRaftRequest{ClusterMemberAttrSet: req})
		cancel()
		switch err {
		case nil:
			close(s.readych)
			lg.Info(
				"published local member to cluster through raft",
				zap.String("local-member-id", s.MemberID().String()),
				zap.String("local-member-attributes", fmt.Sprintf("%+v", s.attributes)),
				zap.String("cluster-id", s.cluster.ID().String()),
				zap.Duration("publish-timeout", timeout),
			)
			return
```

这段路径没有 `IsLeader()` 判断，因此 follower 也会 ready。channel 关闭后不会因为后续失去 leader、出现 alarm 或读失败而重新打开，运行期健康必须由 HTTP 探测判断。

| 机制 | 检查内容 | 不能替代什么 |
| :--- | :--- | :--- |
| `ReadyNotify()` | 本地成员属性已经过 Raft 发布成功；client serving 放行 | leader 身份、持续健康、后续写能力 |
| `/health` | active alarms；默认要求集群存在 leader；再执行一次 Range。`serializable=true` 时跳过 leader 检查并改用 serializable Range | 启动握手本身；它不读取 `readych` |
| `/livez` | 根路径只运行 `serializable_read`，检查本地 serializable Range | 集群共识与 leader 状态 |
| `/readyz` | 根路径运行 `data_corruption`、`serializable_read`、`linearizable_read`、`non_learner` | 启动握手本身；learner 默认会因 `non_learner` 失败，除非显式排除 |

`/health` 的组合逻辑与 `/livez`、`/readyz` 的注册逻辑分别如下：

```go
func HandleHealth(lg *zap.Logger, mux *http.ServeMux, srv ServerHealth) {
	mux.Handle(PathHealth, NewHealthHandler(lg, func(ctx context.Context, excludedAlarms StringSet, serializable bool) Health {
		if h := checkAlarms(lg, srv, excludedAlarms); h.Health != "true" {
			return h
		}
		if h := checkLeader(lg, srv, serializable); h.Health != "true" {
			return h
		}
		return checkAPI(ctx, lg, srv, serializable)
	}))

	installLivezEndpoints(lg, mux, srv)
	installReadyzEndpoints(lg, mux, srv)
}
```

```go
func installLivezEndpoints(lg *zap.Logger, mux *http.ServeMux, server ServerHealth) {
	reg := CheckRegistry{checkType: checkTypeLivez, checks: make(map[string]HealthCheck)}
	reg.Register("serializable_read", readCheck(server, true /* serializable */))
	reg.InstallHTTPEndpoints(lg, mux)
}

func installReadyzEndpoints(lg *zap.Logger, mux *http.ServeMux, server ServerHealth) {
	reg := CheckRegistry{checkType: checkTypeReadyz, checks: make(map[string]HealthCheck)}
	reg.Register("data_corruption", activeAlarmCheck(server, pb.AlarmType_CORRUPT))
	// serializable_read checks if local read is ok.
	// linearizable_read checks if there is consensus in the cluster.
	// Having both serializable_read and linearizable_read helps isolate the cause of problems if there is a read failure.
	reg.Register("serializable_read", readCheck(server, true))
	// linearizable_read check would be replaced by read_index check in 3.6
	reg.Register("linearizable_read", readCheck(server, false))
	// check if local is learner
	reg.Register("non_learner", learnerCheck(server))
	reg.InstallHTTPEndpoints(lg, mux)
}
```

所以 `bind`、`StartEtcd` 返回、`Server.Start` 返回、systemd 通知、`ReadyNotify` 与 HTTP 健康探测是不同层次的事件，不能互相替换。

## Links

- [net](/docs/CS/Framework/etcd/net.md)
- [read](/docs/CS/Framework/etcd/read.md)
- [Core_Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [MVCC](/docs/CS/Framework/etcd/MVCC.md)
- [security](/docs/CS/Framework/etcd/security.md)
- [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)

## References

1. [etcd v3.7.4 源码（server/etcdserver/bootstrap.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/bootstrap.go)
2. [etcd v3.7.4 源码（server/etcdserver/server.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/server.go)
3. [etcd v3.7.4 源码（server/etcdserver/raft.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/raft.go)
4. [etcd v3.7.4 源码（server/embed/etcd.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/etcd.go)
5. [etcd v3.7.4 源码（server/embed/serve.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/serve.go)
6. [etcd v3.7.4 源码（server/etcdmain/etcd.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdmain/etcd.go)
7. [etcd v3.7.4 源码（server/etcdmain/main.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdmain/main.go)
8. [etcd v3.7.4 源码（server/etcdserver/api/etcdhttp/health.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/etcdhttp/health.go)
9. [etcd v3.7.4 源码（server/etcdserver/api/v2store/event_history.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v2store/event_history.go)
10. [etcd v3.7.4 源码（server/etcdserver/snapshot_merge.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/snapshot_merge.go)
11. [Upgrade etcd from v3.6 to v3.7](https://etcd.io/docs/v3.7/upgrades/upgrade_3_7/)

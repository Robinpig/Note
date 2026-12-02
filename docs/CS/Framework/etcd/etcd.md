# etcd

## Introduction

etcd 是 Kubernetes 的默认后端存储，也是一个通用的强一致键值仓库。本页是 etcd 家族的入口，负责版本基线、阅读顺序与分册导航；具体机制按“启动 → 请求 → 共识 → 存储 → 特性”拆开，避免与 [raft](/docs/CS/Framework/etcd/raft.md) / [net](/docs/CS/Framework/etcd/net.md) 等成熟分册重复。

> [!NOTE]
> **版本基线**：etcd **3.7.4**（commit 2e8a5c99，Go 1.26），Raft 使用独立 module `go.etcd.io/raft/v3`，本基线为 **v3.7.0**。默认配额 2 GiB、建议上限 8 GiB；`/livez`、`/readyz` 自 v3.5.12 引入。生产版本应结合 Kubernetes 与客户端兼容矩阵选择，不把本文的源码基线等同于部署建议。详见 [cluster](/docs/CS/Framework/etcd/cluster.md) 的版本基线表。
>
> **v2 边界**：3.6 移除 v2 HTTP 启用开关，3.7 移除 v2 HTTP/active 数据面、v2-on-v3 emulation、discovery 与 client/v2；但 3.7.4 源码仍保留 `v2store`、`EventHistory` 和 v2 格式 membership snapshot 等兼容代码。代码存在不等于 v2 API 仍可读写。

etcd 用 Go 编写，通过 [Raft](/docs/CS/Distributed/Consensus/Raft.md) 管理高可用复制日志；对外提供 gRPC API，并可选 TLS 与 RBAC。它还能提供服务发现、分布式锁、选举等协调原语。

## Layered Navigation

按“一次写请求自上而下经过的主链路”阅读，建议顺序是「启动与生命周期 → 请求处理路径 → 跨层主链 → Raft 共识 → MVCC 存储 → 协调原语 / 安全 / 运维 / 横向对比」：

- **启动与生命周期** —— [boot](/docs/CS/Framework/etcd/boot.md)：构建部署、整体架构、v2/v3 数据模型、`startEtcdOrProxyV2 → startEtcd → embed.StartEtcd → NewServer → Server.Start（异步 run）→ serveClients` 启动链，以及启动时如何把外置 Raft 接线进来。
- **请求处理路径** —— [request](/docs/CS/Framework/etcd/request.md)：gRPC 拦截器、`KVServer`、quota 请求限流（`ErrTooManyRequests` / `MaxRequestBytes` / 7s 超时），以及 `get` / `put` 在 etcd 内部的全链路（propose → Raft → apply → 通知客户端）。
- **跨层主链** —— [Core_Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)：以 3.7 系列源码贯通 `Propose → Raft → Apply → MVCC → Watch / Read → Recovery`，讲清 committed/applied、三套序号、并发与持久化边界、故障恢复和反直觉行为。
- **共识层 Raft** —— [raft](/docs/CS/Framework/etcd/raft.md)（外置库的调用侧、`Ready` 五步消费、落盘、线性读）与 [tracker](/docs/CS/Framework/etcd/tracker.md)（ProgressTracker / 流控）。
- **KV 状态机 / MVCC 存储** —— [MVCC](/docs/CS/Framework/etcd/MVCC.md)、[treeIndex](/docs/CS/Framework/etcd/treeIndex.md)、[boltdb](/docs/CS/Framework/etcd/boltdb.md)、[compact](/docs/CS/Framework/etcd/compact.md)、[lease](/docs/CS/Framework/etcd/lease.md)、[watch](/docs/CS/Framework/etcd/watch.md)。
- **客户端与 API 接入** —— [client](/docs/CS/Framework/etcd/client.md)、[net](/docs/CS/Framework/etcd/net.md)（gRPC 传输与 Peer）、[gateway](/docs/CS/Framework/etcd/gateway.md)、[naming](/docs/CS/Framework/etcd/naming.md)、[read](/docs/CS/Framework/etcd/read.md)（线性读 / 串行读语义）。
- **协调原语 / 安全 / 运维** —— [concurrency](/docs/CS/Framework/etcd/concurrency.md)（锁 / 选举 / STM）、[security](/docs/CS/Framework/etcd/security.md)（TLS / 认证 / RBAC）、[cluster](/docs/CS/Framework/etcd/cluster.md)、[monitoring](/docs/CS/Framework/etcd/monitoring.md)、[troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)、[tuning](/docs/CS/Framework/etcd/tuning.md)。
- **形态与版本 / 高层特性** —— [embed](/docs/CS/Framework/etcd/embed.md)、[v2](/docs/CS/Framework/etcd/v2.md)、[features](/docs/CS/Framework/etcd/features.md)（服务发现 / 事务）、[compare](/docs/CS/Framework/etcd/compare.md)（etcd / ZooKeeper / Nacos / Consul）。

完整的分层架构图与逐页索引见 [etcd 目录 README](/docs/CS/Framework/etcd/README.md)。


## Architecture

四层架构如下。实线是一次写请求自上而下的主链路；Raft 通过 `Ready` 五步与 apply 模块交互；协调原语（锁 / 选举 / STM）建立在客户端之上，安全横切传输层。

```dot
digraph EtcdArch {
  rankdir=TB;
  node [shape=box, style=rounded];

  subgraph cluster_access {
    label="接入层 / Access";
    sdk [label="clientv3 / etcdctl\ngRPC :2379"];
    http [label="HTTP/JSON client\n/v3/"];
    tcpgw [label="etcd gateway start\nL4 TCP proxy"];
    grpcproxy [label="etcd grpc-proxy start\nL7 v3 gRPC proxy"];
    restgw [label="embedded grpc-gateway\nHTTP/JSON → gRPC"];
    eps [label="etcd endpoints"];
    kvsrv [label="v3rpc: kvServer\n+ quotaKVServer 装饰器"];
  }

  subgraph cluster_server {
    label="Server 层 / EtcdServer";
    es [label="EtcdServer\nbootstrap → start → run"];
    raftnode [label="raftNode\ngo.etcd.io/raft/v3"];
    apply [label="UberApplier\napply 已提交日志"];
  }

  subgraph cluster_store {
    label="状态机与存储 / MVCC + Storage";
    mvcc [label="mvcc.WatchableKV\ntreeIndex + bbolt"];
    lease [label="lease.Lessor\n租约 TTL"];
    wal [label="WAL + Snapshot\n持久化与恢复"];
  }

  subgraph cluster_coord {
    label="协调原语 / Primitives";
    conc [label="concurrency\nMutex / Election / STM"];
  }

  sdk -> kvsrv;
  http -> restgw;
  tcpgw -> eps [label="L4 转发"];
  grpcproxy -> eps [label="L7 转发"];
  eps -> kvsrv;
  restgw -> kvsrv [label="进程内转换"];
  kvsrv -> es [label="Propose"];
  es -> raftnode [label="Node.Tick/Step"];
  raftnode -> apply [label="Ready.CommittedEntries"];
  apply -> mvcc; apply -> lease;
  raftnode -> wal [label="WAL 落盘"];
  conc -> sdk;
}
```

### Proxy Entry Points

三个带“proxy / gateway”名字的入口处于不同层次，不能混称为 REST 代理：

| 入口 | 层次 | 行为 |
| :--- | :--- | :--- |
| `etcd gateway start` | 独立 L4 TCP gateway | `tcpproxy` 双向转发 TCP 连接，按 endpoint 健康状态选择后端；不理解 KV/Watch 协议 |
| `etcd grpc-proxy start` | 独立 L7 gRPC proxy | 反向代理 etcd v3 gRPC API，可合并 watch、转发 lease，并给 key 加 namespace 前缀 |
| embedded grpc-gateway | etcd 进程内 HTTP/JSON 网关 | 把 `/v3/` HTTP/JSON 请求转成本机 gRPC；流式 RPC 通过 websocket proxy，不是 `etcd gateway` 命令 |

两个独立 proxy 包对自己的层次定义非常直接：

```go
// Package tcpproxy is an OSI level 4 proxy for routing etcd clients to etcd servers.
package tcpproxy
```

```go
// Package grpcproxy is an OSI level 7 proxy for etcd v3 API requests.
package grpcproxy
```

下面代码是这条主链路的骨架。

### The Bootstrap Chain

进程入口 `startEtcdOrProxyV2` 调 `server/embed` 的 `StartEtcd`：先做配置校验、建 peer / client listener，再构造 `ServerConfig` 并调用 `NewServer`。`StartEtcd` 返回时**不保证已加入集群或 ready**；它在 `NewServer` 成功后只是启动异步服务：

```go
	e.Server.Start()

	e.servePeers()

	e.serveClients()

	if err = e.serveMetrics(); err != nil {
		return e, err
	}
```

调用方必须等待 `ReadyNotify()`；client serving 自身也会在 `serveCtx.serve` 中等待这个 channel。启动握手与运行期健康探测的区别见 [boot](/docs/CS/Framework/etcd/boot.md)。

`NewServer` 第一跳不是建对象，而是 `bootstrap(cfg)`——一个把 backend / WAL / cluster / storage / raft 依次装配的阶段机：

```go
// NewServer creates a new EtcdServer from the supplied configuration. The
// configuration is considered static for the lifetime of the EtcdServer.
func NewServer(cfg config.ServerConfig) (srv *EtcdServer, err error) {
	b, err := bootstrap(cfg)
	if err != nil {
		cfg.Logger.Error("bootstrap failed", zap.Error(err))
		return nil, err
	}
	cfg.Logger.Info("bootstrap successfully")
```

`bootstrap` 的顺序是：data/member 目录 → snapshotter 与 peer transport → backend 恢复 → 可选 WAL 恢复 → cluster → storage → `cluster.Finalize` → 可选 v3 membership `ConfState` 回填 → raft。无 WAL 时 storage 阶段会创建新 WAL；有 WAL 时才从 v3 backend 成员表重建 `ConfState`。完整函数与恢复分支见 [boot](/docs/CS/Framework/etcd/boot.md)。

当前基线在 `haveWAL` 恢复分支中，从 backend 成员表重建 `ConfState` 并写回 Raft snapshot metadata：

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

### The Server Core

`EtcdServer` 是所有核心组件的聚合点。注意几个 3.7 的特征：`appliedIndex` / `committedIndex` / `term` / `lead` 用原子类型且刻意保持 64 位对齐（`r raftNode` 紧随其后并注明 keep 64-bit aligned）；`alarmStore` 是 `atomic.Pointer`；apply 路径统一为 `uberApply apply.UberApplier`：

以下为结构体的连续字段节选：

```go
type EtcdServer struct {
	// inflightSnapshots holds count the number of snapshots currently inflight.
	inflightSnapshots atomic.Int64
	appliedIndex      atomic.Uint64
	committedIndex    atomic.Uint64
	term              atomic.Uint64
	lead              atomic.Uint64

	consistIndex cindex.ConsistentIndexer // consistIndex is used to get/set/save consistentIndex
	r            raftNode                 // uses 64-bit atomics; keep 64-bit aligned.

	readych chan struct{}
	Cfg     config.ServerConfig

	lgMu *sync.RWMutex
	lg   *zap.Logger

	w wait.Wait

	read *read.Read

	// stop signals the run goroutine should shutdown.
	stop chan struct{}
	// stopping is closed by run goroutine on shutdown.
	stopping chan struct{}
	// done is closed when all goroutines from start() complete.
	done chan struct{}
	// leaderChanged is used to notify the linearizable read loop to drop the old read requests.
	leaderChanged *notify.Notifier

	errorc     chan error
	memberID   types.ID
	attributes membership.Attributes

	cluster *membership.RaftCluster

	snapshotter *snap.Snapshotter

	uberApply apply.UberApplier

	applyWait wait.WaitTime

	kv         mvcc.WatchableKV
	lessor     lease.Lessor
	bemu       sync.RWMutex
	be         backend.Backend
	beHooks    *serverstorage.BackendHooks
	authStore  auth.AuthStore
	alarmStore atomic.Pointer[v3alarm.AlarmStore]
```

`Start()` 把 `start()` 之后的一批后台循环挂到 `GoAttach`：`adjustTicks`、`publishV3`、`LinearizableReadLoop`、`monitorKVHash`、`monitorCompactHash` 等，服务器主体在 `run()` 里驱动。

### Write Path and Quota

写请求进入 `server/etcdserver/api/v3rpc` 时，真正注册到 gRPC 的不是裸 `kvServer`，而是 `NewQuotaKVServer` 返回的装饰器。`Put` / `Txn` 先做配额检查，通过后才委派：

```go
type quotaKVServer struct {
	pb.KVServer
	qa quotaAlarmer
}

type quotaAlarmer struct {
	q  storage.Quota
	a  Alarmer
	id types.ID
}

// check whether request satisfies the quota. If there is not enough space,
// ignore request and raise the free space alarm.
func (qa *quotaAlarmer) check(ctx context.Context, r any) error {
	if qa.q.Available(r) {
		return nil
	}
	req := &pb.AlarmRequest{
		MemberID: uint64(qa.id),
		Action:   pb.AlarmRequest_ACTIVATE,
		Alarm:    pb.AlarmType_NOSPACE,
	}
	qa.a.Alarm(ctx, req)
	return rpctypes.ErrGRPCNoSpace
}

func NewQuotaKVServer(s *etcdserver.EtcdServer) pb.KVServer {
	return &quotaKVServer{
		NewKVServer(s),
		quotaAlarmer{newBackendQuota(s, "kv"), s, s.MemberID()},
	}
}

func (s *quotaKVServer) Put(ctx context.Context, r *pb.PutRequest) (*pb.PutResponse, error) {
	if err := s.qa.check(ctx, r); err != nil {
		return nil, err
	}
	return s.KVServer.Put(ctx, r)
}

func (s *quotaKVServer) Txn(ctx context.Context, r *pb.TxnRequest) (*pb.TxnResponse, error) {
	if err := s.qa.check(ctx, r); err != nil {
		return nil, err
	}
	return s.KVServer.Txn(ctx, r)
}
```

被装饰的 `kvServer.Put` 本身只做参数校验，然后调内部 `s.kv.Put`，最后 `hdr.fill` 填响应头：

```go
func (s *kvServer) Put(ctx context.Context, r *pb.PutRequest) (*pb.PutResponse, error) {
	if err := checkPutRequest(r); err != nil {
		return nil, err
	}

	resp, err := s.kv.Put(ctx, r)
	if err != nil {
		return nil, togRPCError(err)
	}

	s.hdr.fill(resp.Header)
	return resp, nil
}
```

> [!WARNING]
> 把「超限后调大 `quota-backend-bytes` 就能恢复写入」当成结论是错的。`check` 触发的是一条经 Raft 同步并持久化的 `NOSPACE` alarm，apply 路径会持续检查告警并拒绝 Put、正成本 Txn 与 LeaseGrant；必须 `etcdctl alarm disarm` 消除告警后集群才恢复可写。详见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)。

### Raft as an External Module

`raftNode` 是 etcd 与外置 raft 库的边界：它内嵌 `raftNodeConfig`（含 `raft.Node`、`raftStorage *raft.MemoryStorage`、`storage`、`transport`），并用一组 channel 把 raft 的输出接到 server——`applyc` 送待 apply 的条目、`readStateC` 送 ReadIndex 结果、`msgSnapC` 送快照消息：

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

> [!NOTE]
> 主仓库对 raft 的调用侧在 `server/etcdserver/raft.go`，共识算法本身已迁到 `go.etcd.io/raft/v3` v3.7.0。本目录的 [raft](/docs/CS/Framework/etcd/raft.md) 讲的是 etcd 侧如何消费 `Ready`、落盘与做线性读；算法细节见 [Raft 共识算法](/docs/CS/Distributed/Consensus/Raft.md)。

## Links

- [K8s 中的 etcd 存储](/docs/CS/Container/k8s/etcd.md)
- [K8s](/docs/CS/Container/k8s/K8s.md)
- [ZooKeeper](/docs/CS/Framework/ZooKeeper/ZooKeeper.md)
- [Nacos](/docs/CS/Framework/nacos/Nacos.md)
- [Consul](/docs/CS/Framework/consul/README.md)

## References

1. [etcd v3.7.4 源码（server/embed/etcd.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/etcd.go)
2. [etcd v3.7.4 源码（server/etcdserver/bootstrap.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/bootstrap.go)
3. [etcd v3.7.4 源码（server/etcdserver/server.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/server.go)
4. [etcd v3.7.4 源码（server/etcdserver/api/v3rpc/quota.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v3rpc/quota.go)
5. [etcd v3.7.4 源码（server/etcdserver/api/v3rpc/key.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v3rpc/key.go)
6. [etcd v3.7.4 源码（server/etcdserver/raft.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/raft.go)
7. [etcd v3.7.4 源码（server/proxy/tcpproxy/doc.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/proxy/tcpproxy/doc.go)
8. [etcd v3.7.4 源码（server/proxy/grpcproxy/doc.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/proxy/grpcproxy/doc.go)
9. [etcd v3.7.4 源码（server/etcdserver/api/v2store/event_history.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v2store/event_history.go)
10. [etcd v3.7.4 源码（server/etcdserver/snapshot_merge.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/snapshot_merge.go)
11. [Announcing etcd v3.7.0](https://etcd.io/blog/2026/announcing-etcd-3.7/)
12. [Upgrade etcd from v3.6 to v3.7](https://etcd.io/docs/v3.7/upgrades/upgrade_3_7/)
13. [etcd 官方文档](https://etcd.io/docs/)

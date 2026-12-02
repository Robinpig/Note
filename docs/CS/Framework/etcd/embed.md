# Embed

## Introduction

`go.etcd.io/etcd/server/v3/embed` 把 etcd 作为**库**嵌入 Go 程序，而不是依赖外部二进制。典型场景是单测里起临时 etcd、把 etcd 作为单二进制应用的内置存储，或简化部署。

etcd 枢纽只保留版本与导航；启动链细节在 [boot](/docs/CS/Framework/etcd/boot.md)。本文补全 embed 的生命周期与字段。版本基线为 **etcd 3.7.4**（commit `2e8a5c99`，Go 1.26），字段名与默认值取自该 tag 的 `server/embed/config.go` 与 `server/embed/etcd.go`。

从源码核实的三个边界：

- **`StartEtcd` 同步启动，但不等 ready**：它完成参数校验、listener 配置、`NewServer` 与 `Server.Start()` 后返回；此时 goroutine 已启动，但成员可能尚未加入集群，也不一定已有 leader。必须等待 `e.Server.ReadyNotify()`。
- **启动失败自动回滚**：defer 调用 `e.Close()` 后把返回值 `e` 置为 `nil`；调用方拿到 `err` 后不应再 Close。
- **`Close()` 不是幂等操作**：`closeOnce` 只保护 `stopc`，listeners、clients、`Server.Stop()`、`errc` 等清理每次都会执行。每个成功启动的实例只 Close 一次。

## Lifecycle

一个完整的嵌入示例：等待 ready 后才访问 KV，并把实例关闭绑定到函数退出。

```go
import (
	"context"
	"fmt"

	"go.etcd.io/etcd/server/v3/embed"
)

func runEtcd(ctx context.Context, dir string) error {
	cfg := embed.NewConfig()
	cfg.Dir = dir

	e, err := embed.StartEtcd(cfg)
	if err != nil {
		return fmt.Errorf("start embedded etcd: %w", err)
	}
	defer e.Close()

	select {
	case <-e.Server.ReadyNotify():
	case <-ctx.Done():
		return ctx.Err()
	}

	_, err = e.Server.KV().Put(ctx, "/demo", "ready")
	return err
}
```

`StartEtcd` 开头的校验与失败回滚是下面这段连续源码。`serving` 区分“HTTP/gRPC server 尚未起来”与“已经进入服务阶段”：前者需要先关闭 listener context，避免 `Close()` 等待永远不会发布的 server 对象。

```go
func StartEtcd(inCfg *Config) (e *Etcd, err error) {
	if err = inCfg.Validate(); err != nil {
		return nil, err
	}
	serving := false
	e = &Etcd{cfg: *inCfg, stopc: make(chan struct{})}
	cfg := &e.cfg
	defer func() {
		if e == nil || err == nil {
			return
		}
		if !serving {
			// errored before starting gRPC server for serveCtx.serversC
			for _, sctx := range e.sctxs {
				sctx.close()
			}
		}
		e.Close()
		e = nil
	}()
```

listener 配置与 `ServerConfig` 装配完成后，启动顺序如下。`servePeers()` 和 `serveClients()` 内部起 goroutine；`serveMetrics()` 的启动错误仍会同步返回。`InitialCorruptCheck` 由 `ServerFeatureGate` 决定，且只对已有数据目录的成员执行。

```go
	if e.Server, err = etcdserver.NewServer(srvcfg); err != nil {
		return e, err
	}

	// buffer channel so goroutines on closed connections won't wait forever
	e.errc = make(chan error, len(e.Peers)+len(e.Clients)+2*len(e.sctxs))

	// newly started member ("memberInitialized==false")
	// does not need corruption check
	if memberInitialized && srvcfg.ServerFeatureGate.Enabled(features.InitialCorruptCheck) {
		if err = e.Server.CorruptionChecker().InitialCheck(); err != nil {
			// set "EtcdServer" to nil, so that it does not block on "EtcdServer.Close()"
			// (nothing to close since rafthttp transports have not been started)

			e.cfg.logger.Error("checkInitialHashKV failed", zap.Error(err))
			e.Server.Cleanup()
			e.Server = nil
			return e, err
		}
	}
	e.Server.Start()

	e.servePeers()

	e.serveClients()

	if err = e.serveMetrics(); err != nil {
		return e, err
	}

	e.cfg.logger.Info(
		"now serving peer/client/metrics",
		zap.String("local-member-id", e.Server.MemberID().String()),
		zap.Strings("initial-advertise-peer-urls", e.cfg.getAdvertisePeerURLs()),
		zap.Strings("listen-peer-urls", e.cfg.getListenPeerURLs()),
		zap.Strings("advertise-client-urls", e.cfg.getAdvertiseClientURLs()),
		zap.Strings("listen-client-urls", e.cfg.getListenClientURLs()),
		zap.Strings("listen-metrics-urls", e.cfg.getMetricsURLs()),
	)
	serving = true
	return e, nil
}
```

`Close()` 先停止接收客户端请求，再关闭 listener、停止 Raft server 与 peer transport，最后等待子 goroutine 退出并关闭 `errc`。下面这段连续源码同时说明：只有 `stopc` 的关闭被 `sync.Once` 包住，后面的资源清理没有这道保护。

```go
	e.closeOnce.Do(func() {
		close(e.stopc)
	})

	// close client requests with request timeout
	timeout := 2 * time.Second
	if e.Server != nil {
		timeout = e.Server.Cfg.ReqTimeout()
	}
	for _, sctx := range e.sctxs {
		for ss := range sctx.serversC {
			ctx, cancel := context.WithTimeout(context.Background(), timeout)
			stopServers(ctx, ss)
			cancel()
		}
	}

	for _, sctx := range e.sctxs {
		sctx.cancel()
	}

	for i := range e.Clients {
		if e.Clients[i] != nil {
			e.Clients[i].Close()
		}
	}

	for i := range e.metricsListeners {
		e.metricsListeners[i].Close()
	}

	// shutdown tracing exporter
	if e.tracingExporterShutdown != nil {
		e.tracingExporterShutdown()
	}

	// close rafthttp transports
	if e.Server != nil {
		e.Server.Stop()
	}

	// close all idle connections in peer handler (wait up to 1-second)
	for i := range e.Peers {
		if e.Peers[i] != nil && e.Peers[i].close != nil {
			ctx, cancel := context.WithTimeout(context.Background(), time.Second)
			e.Peers[i].close(ctx)
			cancel()
		}
	}
	if e.errc != nil {
		e.wg.Wait()
		close(e.errc)
	}
```

> [!WARNING]
> `StartEtcd` 返回成功 ≠ 已可服务。集群模式还要等选主与 peer 连通；单节点 `ClusterState="new"` 也应等待 `ReadyNotify()`。业务进程要监听 ready 信号再接流量，关闭时则只调用一次 `Close()`。

## Config Key Fields

`embed.Config` 是裸 etcd 启动参数的结构镜像，默认值来自 config.go 常量。按"集群 / 时序 / 容量 / 安全"分组：

### Cluster and Network

| 字段 | flag | 说明 |
| :--- | :--- | :--- |
| `Dir` | `--data-dir` | 数据根目录 |
| `WalDir` | `--wal-dir` | WAL 独立目录（与 Dir 分离可上 SSD 提速） |
| `ListenClientUrls` | `--listen-client-urls` | 监听客户端 gRPC/HTTP |
| `ListenPeerUrls` | `--listen-peer-urls` | 监听 peer（Raft） |
| `AdvertiseClientUrls` | `--advertise-client-urls` | 对外宣告的客户端地址 |
| `AdvertisePeerUrls` | `--advertise-peer-urls` | 对外宣告的 peer 地址 |
| `InitialCluster` | `--initial-cluster` | `name=peerURL` 列表 |
| `ClusterState` | `--initial-cluster-state` | `new` / `existing` |

### Timing

| 字段 | flag | 默认 | 约束 |
| :--- | :--- | :--- | :--- |
| `TickMs` | `--heartbeat-interval` | **100** ms | 必须 > 0 |
| `ElectionMs` | `--election-timeout` | **1000** ms | 必须 ≥ 5×TickMs，上限 `maxElectionMs = 50000` ms |

`Validate()` 会校验下面这组连续分支。`ElectionTicks` 由整数除法 `ElectionMs / TickMs` 得到；校验不要求整除，但余数会被丢弃，所以配置时应取整数倍。例如 `ElectionMs=1001`、`TickMs=100` 会通过比例校验，实际只有 10 个 election ticks。

```go
	if cfg.TickMs == 0 {
		return fmt.Errorf("--heartbeat-interval must be >0 (set to %dms)", cfg.TickMs)
	}
	if cfg.ElectionMs == 0 {
		return fmt.Errorf("--election-timeout must be >0 (set to %dms)", cfg.ElectionMs)
	}
	if 5*cfg.TickMs > cfg.ElectionMs {
		return fmt.Errorf("--election-timeout[%vms] should be at least as 5 times as --heartbeat-interval[%vms]", cfg.ElectionMs, cfg.TickMs)
	}
	if cfg.ElectionMs > maxElectionMs {
		return fmt.Errorf("--election-timeout[%vms] is too long, and should be set less than %vms", cfg.ElectionMs, maxElectionMs)
	}
```

### Capacity and Backend

| 字段 | flag | 默认 | 说明 |
| :--- | :--- | :--- | :--- |
| `MaxTxnOps` | `--max-txn-ops` | **128** (`DefaultMaxTxnOps`) | 单事务最大操作数 |
| `MaxRequestBytes` | `--max-request-bytes` | **1.5 MiB** (`DefaultMaxRequestBytes`) | 单请求最大字节 |
| `SnapshotCount` | `--snapshot-count` | **10000** (`etcdserver.DefaultSnapshotCount`) | 距上次落盘快照的 applied 差值超过该值时触发 |
| `QuotaBackendBytes` | `--quota-backend-bytes` | `0` → server 默认 **2 GiB** | backend 配额；超过后触发 NOSPACE。8 GiB 是官方运维建议值，不是硬上限 |
| `BackendBatchInterval` | `--backend-batch-interval` | **0** | embed 字段默认 0；backend 有效默认为 **100 ms** |
| `BackendBatchLimit` | `--backend-batch-limit` | **0** | embed 字段默认 0；backend 有效默认为 **10000**，即提交前最大操作数 |
| `MaxSnapFiles` | `--max-snapshots` | **5** | 保留快照文件数；该字段已标记将在 3.8 移除 |
| `MaxWalFiles` | `--max-wals` | **5** | 保留 WAL 文件数 |
| `MaxLearners` | `--max-learners` | **1** | 集群允许的 learner 上限，可显式调整 |

> [!NOTE]
> `SnapshotCount=10000` 是 **Raft 层**的落盘快照阈值：`appliedi - diskSnapshotIndex > SnapshotCount` 时才触发，实际是超过 10000 条而非恰好第 10000 条。它不控制 MVCC 历史；回收历史版本与 bbolt 空闲页要靠 [compact](/docs/CS/Framework/etcd/compact.md) 的 compact/defrag。

### Security and Compaction

| 字段 | 默认 / 取值 | 说明 |
| :--- | :--- | :--- |
| `ClientTLSInfo` / `PeerTLSInfo` | 空配置 | 客户端/peer 的 TLS 材料，见 [security](/docs/CS/Framework/etcd/security.md) |
| `AuthToken` | `simple` | simple token 或 JWT |
| `AuthTokenTTL` | 300 秒 | simple token 的滑动有效期；JWT 使用自身 `exp` |
| `AutoCompactionMode` | `periodic` | 也可设为 `revision` |
| `AutoCompactionRetention` | `"0"` | 例如 `1h` 或 `1000`；必须与 mode 配合 |
| `ServerFeatureGate` | 默认 gate 集合 | 嵌入程序中直接设置；配置文件通过 `feature-gates` 应用 |

3.7.4 的相关 gate 默认值为：`InitialCorruptCheck=false`、`LeaseCheckpoint=false`、`LeaseCheckpointPersist=false`、`FastLeaseKeepAlive=true`。这里要区分**功能是否启用**与**功能数据是否持久化**：

- 只有 `LeaseCheckpoint=true` 时，server 才安装 checkpointer，让 leader 向 follower 发送剩余 TTL，避免换主后 TTL 被重置。
- 即使 `LeaseCheckpointPersist=false`，当集群版本 ≥ 3.6 时 lessor 仍会自动持久化 checkpoint 的 remaining TTL；旧集群或版本未知时，才需要显式打开该 gate。
- `Validate()` 禁止只开 `LeaseCheckpointPersist` 而不开 `LeaseCheckpoint`。完整 gate 表与生效路径见 [lease](/docs/CS/Framework/etcd/lease.md) 和 [security](/docs/CS/Framework/etcd/security.md)。

## Common Pitfalls

1. **成功启动后只 `Close()` 一次** —— goroutine、listener 与 backend 句柄需要显式释放；重复 Close 会重复清理资源，可能 panic。启动失败时返回值 `e` 已由库置空，不要再 Close。
2. **data-dir 单例** —— 同一 `Dir` 不能被两个实例同时打开（bbolt 文件锁）。测试用 `t.TempDir()`；复用目录前先确认上一个实例已关闭。
3. **import 路径必须匹配 module 边界** —— 当前版本使用 `go.etcd.io/etcd/server/v3/embed`，`go.mod` 需要对应 `server/v3` module；旧路径 `go.etcd.io/etcd/embed` 不适用于当前版本。
4. **端口冲突** —— 默认 client `http://localhost:2379`、peer `http://localhost:2380`；并发实例必须改端口。默认 client HTTP 与 gRPC 还共用同一端口，`Validate()` 会给出生产环境不建议如此的警告。
5. **ready 不能省** —— `StartEtcd` 内部已经调用 `Validate()`；调用方仍需等待 `ReadyNotify()`，不能把“函数返回”当作“可以接流量”。

## Links

- [Core_Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [boltdb](/docs/CS/Framework/etcd/boltdb.md)
- [cluster](/docs/CS/Framework/etcd/cluster.md)
- [etcd](/docs/CS/Framework/etcd/etcd.md)

## References

1. [etcd v3.7.4 源码（server/embed/etcd.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/etcd.go)
2. [etcd v3.7.4 源码（server/embed/config.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/config.go)
3. [etcd Documentation - Embedded etcd](https://etcd.io/docs/v3.7/integrations/embed/)


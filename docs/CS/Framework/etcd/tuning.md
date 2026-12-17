# Tuning

## Introduction

[etcd](/docs/CS/Framework/etcd/etcd.md) 是版本与分层导航枢纽；本页列出**可直接调整的运维 flag、当前默认值与风险**。默认值以 etcd **v3.7.4**（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`）的 `server/embed/config.go`、`server/storage/backend.go` 与 `server/etcdserver/server.go` 为准。

> [!NOTE]
> 调优优先级是先保证磁盘 I/O 与网络，再调整 flag。绝大多数 3/5/7 节点集群使用默认值即可；参数主要解决“单 key 大值、高频写、跨数据中心高 RTT、磁盘慢”这几类问题，且每次只改一个变量并观察延迟分布。

## Transactions and Request Scale

| flag | 默认 | 作用 | 调大场景 / 风险 |
| :--- | :--- | :--- | :--- |
| `--max-txn-ops` | **128** (`DefaultMaxTxnOps`) | 单 Txn 最多操作数 | 批量很多 key 时调大；过大触发大请求、拖慢 apply |
| `--max-request-bytes` | **1.5 MiB** (`DefaultMaxRequestBytes`) | 单请求最大字节 | 存大 value 时调大；过大撑爆内存、放大慢 apply（见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)） |

## Raft Log and Snapshot

| flag | 当前默认 | 作用与边界 |
| :--- | :--- | :--- |
| `--snapshot-count` | **10000** (`etcdserver.DefaultSnapshotCount`) | applied index 与上次落盘快照的差值超过该值时触发；不控制 MVCC 历史 |
| `--snapshot-catchup-entries` | **5000** (`DefaultSnapshotCatchUpEntries`) | 慢 follower 在 Raft storage 压缩后可用的追赶窗口 |
| `--max-snapshots` | **5** (`DefaultMaxSnapshots`) | 已废弃，源码标记将在 v3.8 移除；0 表示不限数量 |
| `--max-wals` | **5** (`DefaultMaxWALs`) | 保留的 WAL 文件数；0 表示不限数量 |

> [!NOTE]
> Raft snapshot 截断的是 Raft 日志，不是 MVCC 历史。回收历史版本要靠 [compact](/docs/CS/Framework/etcd/compact.md)；回收 bbolt 空闲页才考虑 defrag。三者不能互相替代。快照频率提高通常会增加 snapshot I/O，但能缩短 WAL 与 follower 追赶窗口；应同时观察 snapshot 耗时、WAL 大小和 follower 延迟。

## Backend Batching

| flag | embed 字段默认 | backend 有效默认 | 作用 |
| :--- | :--- | :--- | :--- |
| `--backend-batch-interval` | `0` | **100 ms** | 事务提交前的最大等待；0 表示不在 server 层覆盖 backend 默认值 |
| `--backend-batch-limit` | `0` | **10000** | 每批最大操作数；0 表示使用 backend 默认值 |

etcd 把多个写操作聚合到 backend 事务中，摊薄 bbolt 提交与 fsync 开销。server 只在字段非零时覆盖 backend 配置：

```go
func newBackend(cfg config.ServerConfig, hooks backend.Hooks) backend.Backend {
	bcfg := backend.DefaultBackendConfig(cfg.Logger)
	bcfg.Path = cfg.BackendPath()
	bcfg.UnsafeNoFsync = cfg.UnsafeNoFsync
	if cfg.BackendBatchLimit != 0 {
		bcfg.BatchLimit = cfg.BackendBatchLimit
		if cfg.Logger != nil {
			cfg.Logger.Info("setting backend batch limit", zap.Int("batch limit", cfg.BackendBatchLimit))
		}
	}
	if cfg.BackendBatchInterval != 0 {
		bcfg.BatchInterval = cfg.BackendBatchInterval
		if cfg.Logger != nil {
			cfg.Logger.Info("setting backend batch interval", zap.Duration("batch interval", cfg.BackendBatchInterval))
		}
	}
	bcfg.BackendFreelistType = cfg.BackendFreelistType
	bcfg.Logger = cfg.Logger
	if cfg.QuotaBackendBytes > 0 && cfg.QuotaBackendBytes != DefaultQuotaBytes {
		// permit 10% excess over quota for disarm
		bcfg.MmapSize = uint64(cfg.QuotaBackendBytes + cfg.QuotaBackendBytes/10)
	}
	bcfg.Mlock = cfg.MemoryMlock
	bcfg.Hooks = hooks
	return backend.New(bcfg)
}
```

调大 interval 会扩大聚合窗口，可能提高吞吐，也会增加批内等待与 P99 尾延迟；调小则相反。它不改变 Raft 顺序，也不能消除慢盘导致的选举抖动。应结合 [monitoring](/docs/CS/Framework/etcd/monitoring.md) 的 `etcd_disk_backend_commit_duration_seconds` 与实际写延迟评估，而不是只追求更大的 batch。

## Quota and Compaction

| flag | 当前默认 | 作用 |
| :--- | :--- | :--- |
| `--quota-backend-bytes` | `0` → server 使用 **2 GiB** | backend 空间配额；8 GiB 是建议值，不是硬上限 |
| `--auto-compaction-mode` | **`periodic`** | `periodic` 按时间窗口，`revision` 按 revision 差 |
| `--auto-compaction-retention` | **`0`** | 0 表示不实际执行自动压缩 |

默认组合是 `mode=periodic`、`retention=0`，效果等同于未启用自动压缩，而不是“mode 为空”。server 仅在 retention 非零时创建 compactor：

```go
	if num := cfg.AutoCompactionRetention; num != 0 {
		srv.compactor, err = v3compactor.New(cfg.Logger, cfg.AutoCompactionMode, num, srv.kv, srv)
		if err != nil {
			return nil, err
		}
		srv.compactor.Run()
	}
```

超过配额会产生 NOSPACE alarm，但**不等于整个集群只读**：Put、正成本 Txn、LeaseGrant 等增加后端占用的请求会被拒绝，DeleteRange、LeaseRevoke、compaction 等仍可执行（详见 [Core Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)）。长期写入集群应显式配置 auto-compaction；逻辑压缩只清理 MVCC 历史，不会自动缩小 bbolt 文件，物理空间回收见 [compact](/docs/CS/Framework/etcd/compact.md)。

## Election Timing

| flag | 当前默认 | 校验约束 |
| :--- | :--- | :--- |
| `--heartbeat-interval` | **100** ms (`TickMs`) | 必须 > 0 |
| `--election-timeout` | **1000** ms (`ElectionMs`) | 必须 ≥ 5× heartbeat，且 ≤ 50000 ms |

`embed.Config.Validate()` 的连续校验片段：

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

工程上通常让 heartbeat 接近成员间 RTT，election 留出约 10×RTT 的抖动余量；所有成员应使用一致值。`ElectionTicks()` 使用整数除法 `ElectionMs / TickMs`，因此比例校验通过并不保证没有余数，例如 `1001 / 100` 实际只有 10 个 election ticks。配置应优先取整数倍。

## Tuning Principles

调优的目标不是把某个 flag 调到最大，而是让 **Raft 复制、WAL/backend 落盘、apply 与客户端超时** 处在同一个延迟预算内。

### Disk Latency

etcd 的延迟对磁盘非常敏感。Raft `Ready` 中的 WAL 保存、backend batch commit、snapshot 写入与 compaction 都可能产生 `fsync`；同盘上的其他进程会与这些操作争抢 I/O，放大 P99 延迟并导致心跳超时。优先使用低延迟磁盘、隔离 WAL 与 backend、监控 `etcd_disk_wal_fsync_duration_seconds` 和 `etcd_disk_backend_commit_duration_seconds`，再考虑调整 batch 参数。

`--backend-batch-interval` / `--backend-batch-limit` 控制 backend 的聚合程度：调大提高吞吐但增加单次提交前的等待，调小降低批内等待但增加提交次数。它们不改变 Raft 的共识顺序，也不能消除慢盘造成的选举抖动。

### Network and Apply

跨数据中心或高 RTT 环境应同时调整选举参数并监控 peer 流量。客户端 gRPC 与 rafthttp peer 共用主机网络时，大量客户端请求可能挤压 MsgApp/MsgAppResp，follower 追日志变慢，最终表现为请求超时或 leader 变更。必要时在操作系统层为 peer 端口优先分配带宽，但不要只靠调大 client timeout 掩盖网络问题。

CPU 调优的重点是减少序列化、锁竞争与 apply 排队，而不是简单增加节点。etcd 的写路径最终仍要按 Raft 顺序 apply；更多投票成员会增加复制消息与 quorum 等待，只在确实需要更高容错能力时才扩容。

### Cluster Size and Availability

3、5、7 个投票成员分别容忍 1、2、3 个成员故障。偶数节点不会比少一个节点的奇数集群提供更高容错，却增加一台机器与复制开销。生产上通常从 3 或 5 开始，逐台变更并确认健康。

Raft 保证同一 term 最多一个 leader，且写提案必须获得多数派；但这不等于网络分区两端都能继续服务。失去 quorum 的一侧不能提交线性一致写，isolated leader 也不能完成需要 ReadIndex 的线性一致读。监控 quorum 与 leader 变化，比追求“永不换主”更重要。

### Snapshot and History

`--snapshot-count` 控制 Raft 日志快照频率，不控制 MVCC 历史保留。长期写入的集群还应配置 auto-compaction，并在需要回收 bbolt 空闲页时执行 defrag；三者分别解决日志增长、历史版本增长和文件空闲页问题，不能互相替代。

## Host-Level Checks

- **磁盘**：优先使用低延迟存储，避免与日志压缩、备份等批量 I/O 同盘争抢；可通过 `--wal-dir` 把 WAL 放到独立设备，但需先验证该布局的持久化与恢复流程。
- **网络**：持续测量成员间 RTT、丢包与 peer 连接状态。客户端 gRPC 与 rafthttp peer 可独立监听端口，必要时再考虑系统级 QoS。
- **CPU 与调度**：观察 etcd 进程的 CPU throttling、run queue 与 GC，而不是直接修改 governor。`ionice`、`tc`、CPU governor 都依赖系统权限与实际硬件，只能作为受控实验，不能替代延迟监测。

> [!NOTE]
> Raft 的“同一 term 最多一个 leader”不等于网络分区时旧 leader 会立即停止服务。失去 quorum 的一侧不能提交线性一致写，分区恢复前仍可能出现旧 leader 视图、serializable 旧数据读或客户端超时。应监控 quorum、term、leader changes 与 endpoint 健康，而不是假设“不存在 split-brain”。

## Embedded Scenarios

用 [embed](/docs/CS/Framework/etcd/embed.md) 嵌入 etcd 时，上述 flag 对应 `embed.Config` 字段，例如 `cfg.MaxTxnOps`、`cfg.SnapshotCount`、`cfg.QuotaBackendBytes`、`cfg.TickMs`、`cfg.ElectionMs`。多数默认值一致，但 `BackendBatchInterval` / `BackendBatchLimit` / `QuotaBackendBytes` 的 embed 字段默认都是 0，表示交由下层使用有效默认值。

## Links

- [boltdb](/docs/CS/Framework/etcd/boltdb.md)
- [cluster](/docs/CS/Framework/etcd/cluster.md)

## References

1. [etcd v3.7.4 server/embed/config.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/config.go)
2. [etcd v3.7.4 server/etcdserver/server.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/server.go)
3. [etcd v3.7.4 server/storage/backend.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend.go)
4. [etcd v3.7.4 server/storage/backend/backend.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend/backend.go)
5. [etcd v3.7.4 server/storage/quota.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/quota.go)
6. [etcd Documentation - Configuration](https://etcd.io/docs/v3.7/op-guide/configuration/)


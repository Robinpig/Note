# Cluster Operations

## Introduction

etcd 的运维面和数据面一样围绕 [Raft](/docs/CS/Framework/etcd/raft.md) 展开：谁有权提交写、谁能落盘、成员怎么增减，都由 Raft 日志与多数派（quorum）决定。本篇覆盖三块运维地基：**磁盘数据长什么样**、**成员怎么安全增减**、**数据怎么备份恢复**。三者都要求先理解 quorum——etcd 所有写入都要等多数派确认，任何"改配置"的动作本质都是一次提案，受同样的可用性前提保护。

> 版本基线：etcd 3.7.4（commit 2e8a5c99，Go 1.26）。以下状态与默认值均以该 tag 源码为准。

官方反复强调的硬约束贯穿全文：

> Reconfiguration requests can only be processed when a majority of cluster members are functioning. It is **highly recommended** to always have a cluster size greater than two in production.

两节点集群的多数派也是 2，摘掉一个就失去 quorum，且没有第三份副本容忍移除过程中的失败，所以不安全。

当前实现的几个关键边界：

- **已有 WAL 的恢复路径会从 backend 成员表重建 `ConfState`**：`bootstrap.go` 只在 `haveWAL` 分支调用 `buildConfStateFromV3store`，用 backend membership 覆盖 Raft snapshot 的成员视图。`v2store` 与 `EventHistory` 代码仍保留用于兼容与快照表示，不能据此认为 v2 HTTP 数据面仍可用（见 [v2](/docs/CS/Framework/etcd/v2.md)）。
- **Raft 是独立 module**：etcd 主仓库调用 `go.etcd.io/raft/v3 v3.7.0`。
- **默认 backend 配额为 2 GiB**：8 GiB 是源码与文档给出的建议值，不是不可突破的硬上限。
- **`--snapshot-count` 默认 10000**：它控制 Raft 日志快照频率，不控制 MVCC 历史。

| 项 | 当前值 |
| :--- | :--- |
| etcd 源码 | **v3.7.4**，commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489` |
| Raft / bbolt | `go.etcd.io/raft/v3 v3.7.0` / `go.etcd.io/bbolt v1.5.0` |
| Learner 上限 | `--max-learners` 默认 **1**，可显式调整 |
| Raft snapshot-count | **10000** |
| backend 配额 | 0 表示使用默认 **2 GiB**；8 GiB 为建议值 |
| 健康端点 | `/health`、`/livez`、`/readyz` |

> [!WARNING]
> `--enable-v2` 与 `--experimental-enable-v2v3` 已移除，v2 HTTP/active 数据面不再提供；但 `v2store`、`EventHistory` 与 snapshot 兼容代码仍在。新部署不要依赖 v2 接口，迁移前确认客户端是否仍在访问 `/v2/keys`。

## On-disk Layout

![数据目录](img/etcd-disk-layout.svg)

图读法：四类文件各管一段 —— `*.snap` 只存 Raft 元数据与成员视图，`db` 才是完整 v3 状态，`*.snap.db` 是 backend 的历史快照，`wal/` 存尚未落库的日志。理解这个分工，才理解为什么"只拷 `.snap` 和 `.wal`"恢复不出数据。

etcd 启动时把数据目录组织成 **Raft 元数据快照、可选的 v3 backend 快照、WAL 和当前 backend `db`**。以单节点默认布局为例：

```text
${data-dir}/
└── member/
    ├── snap/
    │   ├── 000000000000001f-0000000000c0433e.snap   # raft snapshot（term-index）
    │   ├── 000000000000001f-0000000000c1c9df.snap
    │   ├── 000000000000001f-0000000000c0433e.snap.db # 可选的 v3 backend 快照
    │   └── db                                        # 当前 v3 backend
    └── wal/
        ├── 0000000000000000-0000000000000000.wal     # WAL 段，默认每段 64 MiB
        └── 0000000000000000-0000000000000000.wal.lock
```

这些文件不是可以任意拼装的零件：

- **`.snap`** 保存 Raft 的 `term/index/confState` 等元数据，用于截断该 index 之前的 Raft 日志。v3 中它的 Data 仍是兼容 v2 的 membership 视图，**不能把 `.snap` 理解成完整 v3 KV 镜像**；完整 v3 状态在 backend `db` 及对应的 `.snap.db` 中。
- **`.wal`** 保存 Raft entries、HardState 与 snapshot record。`WAL.Save` 先编码写入，再根据 `raft.MustSync`、段切换与 `UnsafeNoFsync` 决定是否真正 `fdatasync`；因此“收到每个提案都先 fsync WAL 再返回”并不准确。`.wal.lock` 是 **WAL 的文件锁**，与 backend 的 bbolt 锁不是一回事。
- **`db`** 是当前 [boltdb](/docs/CS/Framework/etcd/boltdb.md) backend，保存 MVCC 历史、lease、auth、membership、cluster version、consistent index 等状态。[treeIndex](/docs/CS/Framework/etcd/treeIndex.md) 只是内存索引，重启时从 `db` 重建。

由此得到两条备份纪律：

> [!WARNING]
> **不要主动删除 `snap/db`，也不要只拷贝 `.snap`/`.wal`。** v3 的 Raft `.snap` 不包含完整 KV 状态。当前 backend 缺失时，bootstrap 只有在找到 index 高于 backend consistent index 的匹配 `.snap.db` 时才会用快照恢复；没有可用快照或水位不匹配就会失败。冷备份应使用 `etcdctl snapshot save`，或停服后完整备份 `member/`（包括 `snap/db`、`snap/*.snap.db`、`wal/`）。

> [!NOTE]
> **只热拷贝 `db` 也不能替代一致性备份。** bbolt 可能仍有未提交事务，而且文件本身不包含恢复所需的 Raft 身份、HardState 与 WAL snapshot record。`db` 里的 lease 并不会因为“没拷 WAL”而凭空消失；真正的问题是 MVCC 水位与 Raft 提交边界无法由单个热拷贝文件共同保证。
Raft `.snap` 的 Data 不是 v3 KV 状态，而是由当前 membership 生成的 v2-format 视图：

```go
func GetMembershipInfoInV2Format(lg *zap.Logger, cl *membership.RaftCluster) []byte {
	st := v2store.New(StoreClusterPrefix, StoreKeysPrefix)
	cl.Store(st)
	d, err := st.SaveNoCopy()
	if err != nil {
		lg.Panic("failed to save v2 store", zap.Error(err))
	}
	return d
}
```

完整 v3 状态由 backend `db` 和可选的 `.snap.db` 承载。启动时，WAL 的 snapshot record 提供 Raft metadata；`RecoverSnapshotBackend` 再比较该 index 与现有 backend 的 `consistent_index`：

```go
func RecoverSnapshotBackend(cfg config.ServerConfig, oldbe backend.Backend, snapshot *raftpb.Snapshot, beExist bool, hooks *BackendHooks) (backend.Backend, error) {
	consistentIndex := uint64(0)
	if beExist {
		consistentIndex, _ = schema.ReadConsistentIndex(oldbe.ReadTx())
	}
	if snapshot.Metadata.GetIndex() <= consistentIndex {
		cfg.Logger.Info("Skipping snapshot backend", zap.Uint64("consistent-index", consistentIndex), zap.Uint64("snapshot-index", snapshot.Metadata.GetIndex()))
		return oldbe, nil
	}
	cfg.Logger.Info("Recovering from snapshot backend", zap.Uint64("consistent-index", consistentIndex), zap.Uint64("snapshot-index", snapshot.Metadata.GetIndex()))
	oldbe.Close()
	return OpenSnapshotBackend(cfg, snap.New(cfg.Logger, cfg.SnapDir()), snapshot, hooks)
}
```

这里的不变量是 `snapshot.Metadata.Index < db.consistentIndex`：Raft snapshot 已持久化、backend 尚未推进时，重启应使用对应 `.snap.db` 替换落后的 `db`。`OpenSnapshotBackend` 会把 `.snap.db` 重命名为当前 `db`。若已存在 WAL 的 v3 集群缺少 backend `db`，`Finalize` 会直接报错，而不是把 `.snap` 当成完整状态机镜像。

启动时如何从 backend 成员表重建 ConfState：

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

> [!WARNING]
> **只保留 `.snap` 与 `.wal` 无法重建 v3 全部状态。** `.snap` 只含 Raft metadata 与 membership 视图；MVCC、lease、auth 等状态依赖 backend。冷备份应停服后完整复制 `member/`，或使用 `etcdctl snapshot save` 生成一致性 backend 快照，再通过 `etcdutl snapshot restore` 恢复。

## Member Management

成员变更走 Raft 提案，每次 `member add/remove/update` 都写入日志并同步全集群——这跟"改本地配置"有本质区别。也正因此，**改 peer URLs 必须显式执行成员变更，改 client URLs 只需重启**：

| 变更类型 | 是否需要 `member` 命令 | 原因 |
| :--- | :--- | :--- |
| `clientURLs` | 否 | 本地通告配置，不影响拓扑，重启自我发布 |
| `peerURLs` | **是** | peer 地址是 Raft 拓扑的一部分，写错破坏 quorum |
| 增删成员 | **是** | 改变 quorum 计算基数 |

```shell
$ etcdctl member list
$ etcdctl member update a8266ecf031671f3 --peer-urls=http://10.0.1.10:2380
$ etcdctl member remove a8266ecf031671f3
```

被移除的成员会自行退出并打印 `this member has been permanently removed from the cluster. Exiting.`

> [!NOTE]
> 移除 leader 是**允许**的，但会有一段时间不可用（约一个 election timeout 加投票过程）。生产更推荐先 `etcdctl move-leader` 把 leader 挪走，再摘除目标节点。

### Add as learner

learner（非投票成员）自 v3.4 支持，推荐**三步法**——先以 learner 追赶，追平后提升为投票成员：

```shell
# 1. 以 learner 身份加入
$ etcdctl member add infra3 --peer-urls=http://10.0.1.13:2380 --learner
# 2. 用输出的 ETCD_NAME / ETCD_INITIAL_CLUSTER / ETCD_INITIAL_CLUSTER_STATE=existing 启动新进程
# 3. 追上日志后提升为投票成员
$ etcdctl member promote 9bf1b35fc7761a23
Member 9bf1b35fc7761a23 promoted in cluster a7ef944b95711739
```

learner 的价值在于**不计入 quorum**：直接以投票成员加入时，新成员配置错误（如 peer URL 写错）就被计入多数派基数，可能把集群推进失去 quorum 的死局；learner 只接收数据不投票，失败后摘掉重来的代价较低。

`promote` 不是简单改一个标志：leader 先等待本地 apply 到位，再比较 learner 的 `Progress.Match` 与自身 `Match`。低于 `0.9` 会返回 `ErrLearnerNotReady`；通过后还要经过 voting quorum 安全检查。

> [!WARNING]
> v3.7.4 的 `--max-learners` **默认值是 1，但不是不可变上限**。该参数控制 membership 允许的 learner 总数，bootstrap 与运行时成员变更都会校验。超过上限会返回 `ErrTooManyLearners`：
>
> ```shell
> $ etcdctl member add infra4 --peer-urls=http://10.0.1.14:2380 --learner
> Error: etcdserver: too many learner members in cluster
> ```
>
> 显式调高 `--max-learners` 可以容纳多个 learner；没有明确容量与网络规划时，仍应保持“加一个、追平、提升”的串行节奏。

### Strict Reconfiguration Check

`--strict-reconfig-check` 默认开启。它不是一句“已启动成员数小于新多数派就拒绝”，而是三类检查的组合：

- **加 voting member**：`IsReadyToAddVotingMember()` 检查现有 started members 加上新成员后能否构成 quorum；`isConnectedToQuorumAfterAddingNewMemberSince()` 再把新成员视为不可用，检查本地在最近 `HealthInterval` 内是否持续连接了扩容后 quorum。单成员集群被特殊放行，允许扩成多成员。
- **移除 voting member**：先检查移除后 started members 是否仍够新 quorum；若目标不是本地且从未活跃，可直接放行；否则还检查当前 active connections，避免摘除仍处在 active quorum 中的成员。learner 移除不经过 voting quorum 检查。
- **提升 learner**：先检查 learner 是否追到 leader Match 的 90% 以上，再检查提升后的 voting quorum。

新增 voting member 的连接检查直接取自 `server/etcdserver/util.go`：

```go
func isConnectedToQuorumAfterAddingNewMemberSince(transport rafthttp.Transporter, since time.Time, self types.ID, members []*membership.Member) bool {
	if len(members) == 1 {
		// If it's a single member cluster, we should allow adding a new member
		return true
	}
	return numConnectedSince(transport, since, self, members) >= quorum(len(members)+1)
}
```

因此 strict check 是**请求到达时的安全护栏**，不能替代变更后的健康验证，也不能消除变更过程中再次故障的风险。生产操作应逐次提交、逐次观察：

| 场景 | 推荐操作序列 |
| :--- | :--- |
| 3 → 5 个 voting members | 每加一个就等待其启动、追平并验证 quorum，再添加下一个 |
| 5 → 3 个 voting members | 每移除一个就验证剩余成员健康与 quorum，再继续 |
| 替换仍健康的节点 | 优先先加新成员并确认追平，再移除旧成员；容量不足时先规划临时 learner 或更新地址 |
| 滚动升级 | 一次只动一个成员，确认 endpoint 与数据健康后再动下一个 |

### Common Startup Errors

前两类通常来自 **初始 cluster、peer URLs 与已有 WAL/metadata 不一致**；第三类来自成员身份已被集群移除。排查时先停止写入并保留现场，再核对 `etcdctl member list`、启动参数与 WAL 元数据：

```text
etcdserver: assign ids error: the member count is unequal
etcdserver: assign ids error: unmatched member while checking PeerURLs
etcd: this member has been permanently removed from the cluster. Exiting.
```

> [!NOTE]
> 已移除成员的 `data-dir` 不能直接当作新成员复用：它会保留旧 member ID，连上集群后自行退出。常规替换应使用新的 `data-dir`，通过 `member add` 后的正常复制获得数据；整集群灾难恢复则使用 snapshot restore 生成新的集群身份。

## Backup and Restore

### Snapshot Backup

etcd 的备份是后端 db 文件的一致性快照：`etcdctl snapshot save backup.db`，再用 `etcdutl snapshot status backup.db` 查看 hash / revision / keys / size。注意这与 raft 快照不是一回事——raft 快照用于截断日志，`snapshot save` 是运维离线备份。

> [!NOTE]
> `snapshot save` 仍在 `etcdctl`（需通过 gRPC 触发），`snapshot status` / `snapshot restore` 在 `etcdutl`（见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md) 的 snapshot 命令分工）。

### Restore from Snapshot

`etcdutl` 是 3.5 从 etcd 拆出的独立工具（`make build` 产出 `etcd` / `etcdctl` / `etcdutl`）：

```shell
$ etcdutl snapshot restore backup.db \
    --name infra0 \
    --initial-cluster infra0=http://10.0.1.10:2380,infra1=http://10.0.1.11:2380 \
    --initial-advertise-peer-urls http://10.0.1.10:2380 \
    --data-dir /var/lib/etcd
```

恢复必须走 `etcdutl` 而非直接启动，因为要重写一份**全新集群身份**：

- **cluster ID 与 member ID 重新生成**。恢复出来的集群不能与仍存活的旧集群同时写入，否则会出现两套独立历史。
- **`--initial-cluster` 定义恢复后的初始成员集**。所有恢复成员必须使用完全相同的字符串，但各自的 `--name`、`--initial-advertise-peer-urls` 与 `--data-dir` 不同。
- **`--bump-revision` 维护客户端看到的 revision 单调性**。它让恢复后的 revision 高于旧值，避免仍持有旧 revision 的客户端把新数据误判为回退；它不是为了解决两个 Raft 集群之间的 ID 冲突。Kubernetes 恢复通常还会使用 `--mark-compacted`，让旧 informer 的缓存失效。

多节点恢复的标准顺序是：**停掉并隔离旧集群 → 对每个成员分别 restore 到全新目录 → 所有成员使用同一 `--initial-cluster` 启动 → 验证 quorum 后恢复流量**。这些成员在 restore 时就已经写入初始 membership，启动后直接组成新集群，**不需要再逐个 `member add`**；后续扩容才走运行时重配置。

> [!WARNING]
> `--bump-revision` 只解决恢复后 revision 对客户端的单调性问题，不改变 Raft cluster ID，也不能让两个独立集群安全合并。旧集群仍可写时，首要动作是隔离并停止它，而不是依赖 revision 数字。

## Disaster Recovery

按故障范围分两类：

### Minority Members Failure

少数派故障时仍应优先保住 quorum。有富余容量就先添加并追平替代成员，再移除故障成员；若必须维持成员总数，则先摘除已确认不在 active quorum 中的故障成员，再用新 `data-dir` 加入替代节点。

> [!WARNING]
> **已故障但还没 remove 的成员会继续影响 quorum 基数**：它降低对“再挂一个”的容忍度，但也不能在剩余健康节点不足时强行摘除。先评估 `strict-reconfig-check` 和实际 active connections，再决定操作顺序。

### Majority Members Failure

多数派丢失、所有节点 IP 都变化，或数据目录已无法形成 quorum 时，优先用一致性快照恢复出一个**新集群**：

1. **停止并隔离所有旧进程与旧客户端写入路径**，防止恢复期间出现分裂脑。
2. **用同一份有效快照为每个成员执行 `etcdutl snapshot restore`**，写入各自的新目录；所有成员的 `--initial-cluster` 必须一致。
3. **用恢复时的新 `--initial-cluster` 启动全部目标成员**，先形成新集群的 quorum，再验证 key、revision、lease 与 endpoint 健康。
4. 对仍持有旧 revision 的客户端使用 `--bump-revision`；Kubernetes 场景按官方恢复指南同时使用 `--mark-compacted`。

`--force-new-cluster` 是另一种**最后手段**，不是 snapshot restore 后的第二步。它尝试复用某个成员现有的数据目录与 WAL：bootstrap 把 HardState.Commit 提升到 `max(WAL Commit, backend consistent index)`，丢弃未提交尾部，并强制提交配置变更 entries：

```go
		bwal.st.Commit = new(adjustedCommitIndex)

		// discard the previously uncommitted entries
		bwal.ents = bwal.CommitedEntries()
		entries := bwal.NewConfigChangeEntries()
		// force commit config change entries
		bwal.AppendAndCommitEntries(entries)
```

它可能造成数据取舍，且旧成员仍在线时可能 panic，因此不能作为常规备份方案。只有确认所有旧成员已隔离、且没有可用一致性快照时才考虑使用；先恢复一个成员，再通过运行时重配置补回其他成员。

> [!WARNING]
> `restore` 出来的是**新集群**（新 cluster ID），与旧集群没有任何 Raft 关联。若旧集群还有存活节点，必须先停掉——两个集群同时对外服务会写出两套不同数据，即分裂脑。

## Links

- [Core Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [compact](/docs/CS/Framework/etcd/compact.md)
- [K8s 中的 etcd 存储](/docs/CS/Container/k8s/etcd.md)
- [naming](/docs/CS/Framework/etcd/naming.md)
- [gateway](/docs/CS/Framework/etcd/gateway.md)

## References

1. [etcd v3.7.4 server/etcdserver/bootstrap.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/bootstrap.go)
2. [etcd v3.7.4 server/etcdserver/server.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/server.go)
3. [etcd v3.7.4 server/storage/backend.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend.go)
4. [etcd v3.7.4 server/etcdserver/cluster_util.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/cluster_util.go)
5. [etcd Documentation - Runtime reconfiguration](https://etcd.io/docs/v3.7/op-guide/runtime-configuration/)
6. [etcd Documentation - Disaster recovery](https://etcd.io/docs/v3.7/op-guide/recovery/)
7. [etcd Documentation - Maintenance](https://etcd.io/docs/v3.7/op-guide/maintenance/)

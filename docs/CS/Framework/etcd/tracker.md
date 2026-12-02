# ProgressTracker

## Introduction

`ProgressTracker` 是 Raft leader 的**副本进度账本**：它记录每个 voter 与 learner 的日志匹配位置、发送窗口和活跃状态，并据此回答两个问题——哪些日志可以提交，现在还能给谁发日志。

最容易过时的是旧版字段印象。v3.7.0 已经没有 `ProbeSent`、`ProbeAcked` 与 `OptimisticUpdate`；取而代之的是统一记录条目数和字节数的 `MsgAppFlowPaused`、`Inflights`，以及发送后更新的 `SentEntries`。learner 也拥有 `Progress`，只是不参与 quorum。

> 版本基线：etcd 3.7.4 使用 `go.etcd.io/raft/v3 v3.7.0`。本篇源码取自外置 Raft 模块 v3.7.0；etcd 主仓库只负责构造 `raft.Config` 和消费 `Ready`。

## Two Indexes and One Send Watermark

单个 follower 的核心状态是 `Progress`：

| 字段 | 语义 |
| :--- | :--- |
| `Match` | leader 已知该 follower 已经匹配到的日志位置 |
| `Next` | 下一条准备发送的日志索引；`(Match, Next)` 是已发出但尚未确认的区间 |
| `sentCommit` | 已经发给 follower 的最高 commit index，用于避免重复发送相同提交水位 |
| `State` | Probe / Replicate / Snapshot |
| `MsgAppFlowPaused` | 当前是否暂停发送带 entry 的 `MsgApp` |
| `Inflights` | 在途 `MsgApp` 的数量与字节窗口 |
| `PendingSnapshot` | 触发快照时 leader 的日志位置 |
| `RecentActive` | 最近一个选举超时时间内是否收到该节点消息 |
| `IsLearner` | 是否为 learner；只影响投票，不取消进度追踪 |

`Match` 与 `Next` 不是同一个确认边界。Replicate 状态下，leader 发出日志后就乐观推进 `Next`，因此 `Next` 可以领先 `Match` 很多；只有响应回来后才更新 `Match`。

`SentEntries` 是 v3.7.0 的发送侧统一入口：

```go
func (pr *Progress) SentEntries(entries int, bytes uint64) {
	switch pr.State {
	case StateReplicate:
		if entries > 0 {
			pr.Next += uint64(entries)
			pr.Inflights.Add(pr.Next-1, bytes)
		}
		pr.MsgAppFlowPaused = pr.Inflights.Full()
	case StateProbe:
		if entries > 0 {
			pr.MsgAppFlowPaused = true
		}
	default:
		panic(fmt.Sprintf("sending append in unhandled state %s", pr.State))
	}
}
```

这里有两个容易漏掉的细节：

- Replicate 发送空 `MsgApp` 不会增加 `Next` 或 `Inflights`，但仍会刷新暂停状态；空消息可以携带新的 commit index。
- Probe 只有发送非空 entry 时才置暂停；源码注释保留了“空 probe 也应暂停”的 TODO，说明当前行为兼容旧逻辑，而不是最简状态机。

`CanBumpCommit` 与 `SentCommit` 记录 commit 水位的发送历史：

```go
func (pr *Progress) CanBumpCommit(index uint64) bool {
	return index > pr.sentCommit && pr.sentCommit < pr.Next-1
}

func (pr *Progress) SentCommit(commit uint64) {
	pr.sentCommit = commit
}
```

`CanBumpCommit` 只出现在 `MsgAppResp` 处理路径：本次响应没有推进 committed index、但 follower 可能还不知道最新 commit 时，leader 判断是否立即补发一次 append。它不是每次 `maybeSendAppend` 的前置条件。`sendAppend` 与 `sendHeartbeat` 发出消息后都会调用 `SentCommit`；前者记录 `raftLog.committed`，后者记录 `min(pr.Match, raftLog.committed)`。

## Three States

```go
const (
	StateProbe StateType = iota
	StateReplicate
	StateSnapshot
)
```

| 状态 | 发送策略 | 暂停条件 | 退出条件 |
| :--- | :--- | :--- | :--- |
| `StateProbe` | 每次心跳周期最多一条带 entry 的探测消息 | `MsgAppFlowPaused` | 有效响应确认进度，或日志冲突需要回退 |
| `StateReplicate` | 乐观连续发送，`Next` 随发送推进 | `MsgAppFlowPaused` | 正常响应不会退出；严重冲突或快照需求才转换 |
| `StateSnapshot` | 停止发送普通日志 | 恒为 true | follower 响应重新接上日志，或快照发送失败 |

旧版的 `ProbeSent` 已不存在。Probe 与 Replicate 都读取同一个 `MsgAppFlowPaused`：

```go
func (pr *Progress) IsPaused() bool {
	switch pr.State {
	case StateProbe:
		return pr.MsgAppFlowPaused
	case StateReplicate:
		return pr.MsgAppFlowPaused
	case StateSnapshot:
		return true
	default:
		panic("unexpected state")
	}
}
```

这意味着“暂停”不等于“这个 follower 永远不会再收到消息”。Raft 在心跳响应等路径上清除暂停状态后，会继续发送探测或空 `MsgApp`，避免在途消息全部丢失后永久卡住。

## Inflights: Count and Bytes

`Inflights` 是环形缓冲区，但窗口里的元素已经从单个 index 变成 `{index, bytes}`：

```go
type inflight struct {
	index uint64 // the index of the last entry inside the message
	bytes uint64 // the total byte size of the entries in the message
}

// Inflights limits the number of MsgApp (represented by the largest index
// contained within) sent to followers but not yet acknowledged by them. Callers
// use Full() to check whether more messages can be sent, call Add() whenever
// they are sending a new append, and release "quota" via FreeLE() whenever an
// ack is received.
type Inflights struct {
	// the starting index in the buffer
	start int

	count int    // number of inflight messages in the buffer
	bytes uint64 // number of inflight bytes

	size     int    // the max number of inflight messages
	maxBytes uint64 // the max total byte size of inflight messages

	// buffer is a ring buffer containing info about all in-flight messages.
	buffer []inflight
}
```

每个槽位记录一条 `MsgApp` 最后一个 entry 的 index，以及该消息 entries 的总字节数。`Full()` 同时检查数量与字节：

```go
func (in *Inflights) Full() bool {
	return in.count == in.size || (in.maxBytes != 0 && in.bytes >= in.maxBytes)
}
```

`maxBytes` 是**软上限**：调用方先检查 `Full()`，再允许最后一条消息把累计字节推过阈值；下一条消息才被挡住。`maxBytes == 0` 表示不限制字节数。缓冲区按需倍增，避免每个 Raft group 一开始就分配完整窗口。

`FreeLE` 按 index 一次性释放所有已确认消息，并同步扣减字节数：

```go
func (in *Inflights) FreeLE(to uint64) {
	if in.count == 0 || to < in.buffer[in.start].index {
		// out of the left side of the window
		return
	}

	idx := in.start
	var i int
	var bytes uint64
	for i = 0; i < in.count; i++ {
		if to < in.buffer[idx].index { // found the first large inflight
			break
		}
		bytes += in.buffer[idx].bytes

		// increase index and maybe rotate
		size := in.size
		if idx++; idx >= size {
			idx -= size
		}
	}
	// free i inflights and set new start index
	in.count -= i
	in.bytes -= bytes
	in.start = idx
	if in.count == 0 {
		// inflights is empty, reset the start index so that we don't grow the
		// buffer unnecessarily.
		in.start = 0
	}
}
```

etcd 3.7.4 自己的 Raft 配置没有设置 `MaxInflightBytes`，所以字节上限最终是 unlimited；实际生效的是 512 条在途消息与每条最多 1 MiB entries。也就是说，etcd 默认并没有启用“512 条 × 独立字节配额”的双硬限制，旧文章不能把 Raft 模块的字节窗口能力直接写成 etcd 默认行为。

etcd 的配置片段如下：

```go
return &raft.Config{
	ID:              id,
	ElectionTick:    cfg.ElectionTicks,
	HeartbeatTick:   1,
	Storage:         s,
	MaxSizePerMsg:   maxSizePerMsg,
	MaxInflightMsgs: maxInflightMsgs,
	CheckQuorum:     true,
	PreVote:         cfg.PreVote,
	Logger:          NewRaftLoggerZap(cfg.Logger.Named("raft")),
}
```

其中 `maxSizePerMsg` 为 1 MiB，`maxInflightMsgs` 为 512。

## Response and Rejection

`MaybeUpdate` 收到 follower 确认的 index 后推进 `Match`，同时清除发送暂停：

```go
func (pr *Progress) MaybeUpdate(n uint64) bool {
	if n <= pr.Match {
		return false
	}
	pr.Match = n
	pr.Next = max(pr.Next, n+1) // invariant: Match < Next
	pr.MsgAppFlowPaused = false
	return true
}
```

旧响应不会让 `Match` 回退。`Next` 取原值与 `n+1` 的最大值，是为了保留 leader 已经乐观发出的在途区间。

follower 拒绝日志时走 `MaybeDecrTo`。它要过滤乱序响应造成的“假冲突”：

```go
func (pr *Progress) MaybeDecrTo(rejected, matchHint uint64) bool {
	if pr.State == StateReplicate {
		if rejected <= pr.Match {
			return false
		}
		pr.Next = pr.Match + 1
		pr.sentCommit = min(pr.sentCommit, pr.Next-1)
		return true
	}

	if pr.Next-1 != rejected {
		return false
	}

	pr.Next = max(min(rejected, matchHint+1), pr.Match+1)
	pr.sentCommit = min(pr.sentCommit, pr.Next-1)
	pr.MsgAppFlowPaused = false
	return true
}
```

两种模式的回退策略不同：

- Replicate 已经在流水发送，真实冲突直接退回 `Match+1`，不采用可能过大的 `matchHint`。
- Probe / Snapshot 一次只探一条，拒绝必须正好对应 `Next-1`；有效时利用 `matchHint` 快速定位。

两条路径都会回退 `sentCommit`：之前告诉 follower 的 commit 可能建立在未被确认的日志上，不能继续认为它已经生效。

## State Transition and Snapshot

`ResetState` 统一清理窗口、快照标记和暂停位：

```go
func (pr *Progress) ResetState(state StateType) {
	pr.MsgAppFlowPaused = false
	pr.PendingSnapshot = 0
	pr.State = state
	pr.Inflights.reset()
}

func (pr *Progress) BecomeProbe() {
	if pr.State == StateSnapshot {
		pendingSnapshot := pr.PendingSnapshot
		pr.ResetState(StateProbe)
		pr.Next = max(pr.Match+1, pendingSnapshot+1)
	} else {
		pr.ResetState(StateProbe)
		pr.Next = pr.Match + 1
	}
	pr.sentCommit = min(pr.sentCommit, pr.Next-1)
}

func (pr *Progress) BecomeReplicate() {
	pr.ResetState(StateReplicate)
	pr.Next = pr.Match + 1
}

func (pr *Progress) BecomeSnapshot(snapshoti uint64) {
	pr.ResetState(StateSnapshot)
	pr.PendingSnapshot = snapshoti
	pr.Next = snapshoti + 1
	pr.sentCommit = snapshoti
}
```

快照状态必须满足 `Next == PendingSnapshot + 1`，不能把 `Next` 写成 0。快照发送成功后转 Probe，探测起点是 `max(Match+1, PendingSnapshot+1)`；这保证 follower 不会重新索取快照已经覆盖的日志。

leader 每次 term 重置会重建 Progress，但保留 learner 身份和窗口配置：

```go
r.trk.Visit(func(id uint64, pr *tracker.Progress) {
	*pr = tracker.Progress{
		Match:     0,
		Next:      r.raftLog.lastIndex() + 1,
		Inflights: tracker.NewInflights(r.trk.MaxInflight, r.trk.MaxInflightBytes),
		IsLearner: pr.IsLearner,
	}
	if id == r.id {
		pr.Match = r.raftLog.lastIndex()
	}
})
```

## ProgressTracker and Quorum

`ProgressTracker` 内嵌配置，并同时持有 learner 集合与所有节点的 Progress：

```go
type ProgressTracker struct {
	Config

	Progress ProgressMap

	Votes map[uint64]bool

	MaxInflight      int
	MaxInflightBytes uint64
}
```

**learner 的 `Progress` 就在 `Progress` map 中。** `Learners` map 只是配置角色清单，不承担复制进度追踪。learner 与 voter 的日志复制流程相同，区别在 quorum 计算。

提交水位只读取 voter 的 `Match`：

```go
func (p *ProgressTracker) Committed() uint64 {
	return uint64(p.Voters.CommittedIndex(matchAckIndexer(p.Progress)))
}
```

joint config 的 incoming 与 outgoing voter 都参与 quorum。learner 的 ack 不会抬高提交水位，因此它适合先追赶日志、再转正，但这不等于它不需要可靠传输或磁盘。

`QuorumActive` 同样排除 learner：

```go
func (p *ProgressTracker) QuorumActive() bool {
	votes := map[uint64]bool{}
	p.Visit(func(id uint64, pr *Progress) {
		if pr.IsLearner {
			return
		}
		votes[id] = pr.RecentActive
	})

	return p.Voters.VoteResult(votes) == quorum.VoteWon
}
```

leader 开启 `CheckQuorum` 后，如果一个选举超时内没有足够活跃 voter，就主动退位，避免孤立 leader 继续服务。这里的“活跃”由 Raft 消息判断，不是 TCP 连接是否建立。

## ConfChange and LearnersNext

`ConfState` 返回的是指针，并完整导出当前与下一阶段 learner：

```go
func (p *ProgressTracker) ConfState() *pb.ConfState {
	return &pb.ConfState{
		Voters:         p.Voters[0].Slice(),
		VotersOutgoing: p.Voters[1].Slice(),
		Learners:       quorum.MajorityConfig(p.Learners).Slice(),
		LearnersNext:   quorum.MajorityConfig(p.LearnersNext).Slice(),
		AutoLeave:      new(p.AutoLeave),
	}
}
```

`LearnersNext` 解决 voter 降级为 learner 时的身份冲突。joint config 期间该节点仍是 voter，不能同时放进当前 `Learners`；Raft 先记住意图，待 outgoing voter 阶段结束再完成转换。`AutoLeave` 用指针区分“未设置”与显式 false，不能写成无条件 `true`。

## Observability and Failure Interpretation

`Progress.String()` 是判断 follower 状态的第一手文本：

```text
StateReplicate match=1024 next=1088 inflight=3
StateProbe match=1000 next=1001 paused
StateSnapshot match=900 next=2049 pendingSnap=2048 learner
```

| 现象 | 首先检查 |
| :--- | :--- |
| `inactive` | 网络、进程状态、TLS、消息是否真正到达 |
| `inflight=[full]` | 在途消息数或字节窗口已满，结合 follower apply 延迟判断 |
| 长期 `StateProbe` | follower 可能离线，也可能持续无法匹配日志 |
| `pendingSnap` 长期不消 | 快照发送、接收、落盘或后续 `MsgAppResp` 链路 |
| `Next` 很大但 `Match` 不动 | leader 乐观发送后未收到有效确认，检查丢包与 follower 拒绝 |
| `paused` 长期存在 | 在途窗口未释放，或心跳响应没有推动恢复路径 |

`IsPaused` 是**发送侧节流**，不是节点健康结论；`RecentActive` 是**消息活跃度**，也不是磁盘健康结论。排障时应把 Progress、WAL、backend apply 和网络指标放在同一条时间线上。

## Links

- [raft](/docs/CS/Framework/etcd/raft.md)
- [net](/docs/CS/Framework/etcd/net.md)
- [cluster](/docs/CS/Framework/etcd/cluster.md)
- [monitoring](/docs/CS/Framework/etcd/monitoring.md)
- [Raft 论文精读](/docs/CS/Distributed/Consensus/Raft.md)

## References

1. [etcd-io/raft v3.7.0：tracker/progress.go](https://github.com/etcd-io/raft/blob/v3.7.0/tracker/progress.go)
2. [etcd-io/raft v3.7.0：tracker/inflights.go](https://github.com/etcd-io/raft/blob/v3.7.0/tracker/inflights.go)
3. [etcd-io/raft v3.7.0：tracker/tracker.go](https://github.com/etcd-io/raft/blob/v3.7.0/tracker/tracker.go)
4. [etcd-io/raft v3.7.0：raft.go](https://github.com/etcd-io/raft/blob/v3.7.0/raft.go)
5. [etcd v3.7.4：server/etcdserver/bootstrap.go](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/bootstrap.go)

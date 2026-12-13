# Watch: Event Streaming

## Introduction

> [!NOTE]
> 本篇以 **etcd 3.7.4**（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`，Go 1.26）为源码基线，以下源码片段均取自该 tag。跨层的事件发布边界见 [MVCC](/docs/CS/Framework/etcd/MVCC.md)，revision 被压缩后的处置见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)。

etcd 的 Watch 是「gRPC 双向流 + MVCC 状态机」的组合：client 在一个 stream 上创建任意多个 watcher，`serverWatchStream` 用 `recvLoop` 收 create / cancel / progress 请求、用 `sendLoop` 推事件；真正的事件匹配、历史回放与慢消费者处理由 `watchableStore` 负责，它把 watcher 分成 synced / unsynced 两组，并把 channel 投递失败的 watcher 暂存为 victim。

四个从源码核验出来的反直觉点：

- **接收事件的 channel 默认缓冲是 128，不是旧资料里的 1024**：`chanBufLen = 128`，且它是可被测试修改的变量。channel 属于 `mvcc.WatchStream`，由同一 stream 上的多个 watcher 共享；buffer 满了不丢事件，而是把 watcher 移进 `victims` 异步重试。
- **`watcher` 结构体定义在 `watchable_store.go` 而不是 `watcher.go`**：它持有独立的 `startRev` 与 `minRev`，通过 `chan<- WatchResponse` 把内部响应发往共享 stream channel。
- **synced / unsynced 的判定不是「有没有指定版本号」**：源码条件是 `startRev > currentRev || startRev == 0` 进 synced，其余进 unsynced。
- **事件批次限制的是「不同 revision 数」不是事件条数**：`eventBatch.add` 用 `watchBatchMaxRevs = 1000` 计数，超出后记下 `moreRev` 留给下一批，而不是截断同一 revision 内的事件列表。

## From v2 Polling to v3 Streaming

历史 v2 Watch 使用 HTTP/1.x 长轮询，这是理解 v3 为何改成双向流的认知锚点，**不代表 v3.7.4 仍在运行 v2 Watch 数据面**。v3.7.4 已移除 v2 HTTP/active 数据面，但 `server/etcdserver/api/v2store` 包并未全删：membership 兼容逻辑仍读写 v2 格式元数据，snapshot merge 仍生成 v2store 快照，`EventHistory`、`Save` / `Clone` / `Recovery` 等兼容代码也仍保留。

`server/etcdserver/api/v2store/event_history.go` 中保留的历史窗口结构如下；它不属于 v3 Watch 的历史存储：

```go
type EventHistory struct {
	Queue      eventQueue
	StartIndex uint64
	LastIndex  uint64
	rwl        sync.RWMutex
}
```

v3 把事件历史承载到 MVCC 的 bbolt revision 记录中，并把连接模型换成 HTTP/2 gRPC 双向流：一个 TCP 连接可承载多个 gRPC Stream，一个 Stream 可承载多个 watcher。这里有三层不同的结构，不能拼接成一个「大 watcher」：

1. `mvcc.watcher` 描述一个 key / range 订阅及其 revision 边界。定义位于 `server/storage/mvcc/watchable_store.go`：

```go
type watcher struct {
	// the watcher key
	key []byte
	// end indicates the end of the range to watch.
	// If end is set, the watcher is on a range.
	end []byte

	// victim is set when ch is blocked and undergoing victim processing
	victim bool

	// compacted is set when the watcher is removed because of compaction
	compacted bool

	// restore is true when the watcher is being restored from leader snapshot
	// which means that this watcher has just been moved from "synced" to "unsynced"
	// watcher group, possibly with a future revision when it was first added
	// to the synced watcher
	// "unsynced" watcher revision must always be <= current revision,
	// except when the watcher were to be moved from "synced" watcher group
	restore bool

	startRev int64
	// minRev is the minimum revision update the watcher will accept
	minRev int64
	id     WatchID

	fcs []FilterFunc
	// a chan to send out the watch response.
	// The chan might be shared with other watchers.
	ch chan<- WatchResponse
}
```

2. `mvcc.watchStream` 持有一组 watcher，并给它们共用一个内部响应 channel。定义位于 `server/storage/mvcc/watcher.go`：

```go
type watchStream struct {
	watchable watchable
	ch        chan WatchResponse

	mu sync.Mutex // guards fields below it
	// nextID is the ID pre-allocated for next new watcher in this stream
	nextID   WatchID
	closed   bool
	cancels  map[WatchID]cancelFunc
	watchers map[WatchID]*watcher
}
```

3. `serverWatchStream` 才是 gRPC 适配层：同时持有客户端 gRPC stream、MVCC stream 和独立控制 channel。定义位于 `server/etcdserver/api/v3rpc/watch.go`：

```go
type serverWatchStream struct {
	lg *zap.Logger

	clusterID int64
	memberID  int64

	maxRequestBytes uint

	sg        apply.RaftStatusGetter
	watchable mvcc.WatchableKV
	ag        AuthGetter

	gRPCStream  pb.Watch_WatchServer
	watchStream mvcc.WatchStream
	ctrlStream  chan *pb.WatchResponse

	// mu protects progress, prevKV, fragment
	mu sync.RWMutex
	// tracks the watchID that stream might need to send progress to
	// TODO: combine progress and prevKV into a single struct?
	progress map[mvcc.WatchID]bool
	// record watch IDs that need return previous key-value pair
	prevKV map[mvcc.WatchID]bool
	// records fragmented watch IDs
	fragment map[mvcc.WatchID]bool

	// closec indicates the stream is closed.
	closec chan struct{}

	// wg waits for the send loop to complete
	wg sync.WaitGroup
}
```

`Watch` 里起两个 goroutine：`sendLoop` 把内部 `mvcc.WatchResponse` 转成 protobuf 响应并推送，`recvLoop` 解析 create / cancel / progress 请求；created / canceled 等控制消息走独立的 `ctrlStream`（`ctrlStreamBufLen = 16`），`sendLoop` 会在 Created 发送前暂存先到的事件。**MVCC 负责「哪些事件、按什么顺序、如何追赶」，gRPC 层只负责协议适配、鉴权、控制消息和发送分片。**

## WatchableStore: Two Groups and Victims

![watch 事件流](img/etcd-watch-flow.svg)

图读法：上层是连接模型，中层是 `serverWatchStream` 的两条 loop，下层是 watcher 的两组加 victim 队列。分组只看 `startRev` 与当前 revision 的关系；channel 满了不丢事件，整个 watcher 进 victims 异步重投。

`watchableStore` 嵌在普通 `store` 之上：普通 store 管 revision、key index 与 backend，watchable store 额外管 synced / unsynced 两组 watcher 和 victim 批次。核心常量与结构定义位于 `server/storage/mvcc/watchable_store.go`：

```go
// non-const so modifiable by tests
var (
	// chanBufLen is the length of the buffered chan
	// for sending out watched events.
	// See https://github.com/etcd-io/etcd/issues/11906 for more detail.
	chanBufLen = 128

	// maxWatchersPerSync is the number of watchers to sync in a single batch
	maxWatchersPerSync = 512

	// maxResyncPeriod is the period of executing resync.
	watchResyncPeriod = 100 * time.Millisecond
)
```

```go
type watchableStore struct {
	*store

	// mu protects watcher groups and batches. It should never be locked
	// before locking store.mu to avoid deadlock.
	mu sync.RWMutex

	// victims are watcher batches that were blocked on the watch channel
	victims []watcherBatch
	victimc chan struct{}

	// contains all unsynced watchers that needs to sync with events that have happened
	unsynced watcherGroup

	// contains all synced watchers that are in sync with the progress of the store.
	// The key of the map is the key that the watcher watches on.
	synced watcherGroup

	stopc chan struct{}
	wg    sync.WaitGroup
}
```

启动时常驻两个循环：`syncWatchersLoop` 负责历史追赶，`syncVictimsLoop` 负责慢 watcher 重投：

```go
func New(lg *zap.Logger, b backend.Backend, le lease.Lessor, cfg StoreConfig) WatchableKV {
	s := newWatchableStore(lg, b, le, cfg)
	s.wg.Add(2)
	go s.syncWatchersLoop()
	go s.syncVictimsLoop()
	return s
}
```

每个 `NewWatchStream` 只创建一个共享响应 channel，容量为 `chanBufLen`：

```go
func (s *watchableStore) NewWatchStream() WatchStream {
	watchStreamGauge.Inc()
	return &watchStream{
		watchable: s,
		ch:        make(chan WatchResponse, chanBufLen),
		cancels:   make(map[WatchID]cancelFunc),
		watchers:  make(map[WatchID]*watcher),
	}
}
```

`watcher.send` 用非阻塞 `select` 投递；channel 满时返回 false，调用方把该 watcher 和已计算好的事件批次放入 victims，而不是阻塞写事务或丢弃事件。

## Watch Request Flow

一次 `Watch` RPC 对应一个 gRPC 双向 stream。`v3rpc.Watch` 为该 stream 创建 `serverWatchStream`，随后启动 `recvLoop` 与 `sendLoop`：前者处理 create / cancel / progress 请求，后者把 MVCC 的内部响应转换成 protobuf 响应发送给 client。create / cancel 产生的控制响应进入容量为 16 的 `ctrlStream`；事件响应则从 `mvcc.WatchStream` 的共享 channel 读取。

create 请求通过参数与权限检查后，`recvLoop` 调用 `watchStream.Watch`。`watchStream` 在这一步分配或校验 Watch ID，再调用 `watchableStore.watch` 完成实际注册：

```go
// Watch creates a new watcher in the stream and returns its WatchID.
func (ws *watchStream) Watch(ctx context.Context, id WatchID, key, end []byte, startRev int64, fcs ...FilterFunc) (WatchID, error) {
	// prevent wrong range where key >= end lexicographically
	// watch request with 'WithFromKey' has empty-byte range end
	if len(end) != 0 && bytes.Compare(key, end) != -1 {
		return -1, ErrEmptyWatcherRange
	}

	ws.mu.Lock()
	defer ws.mu.Unlock()
	if ws.closed {
		return -1, ErrEmptyWatcherRange
	}

	if id == clientv3.AutoWatchID {
		for ws.watchers[ws.nextID] != nil {
			ws.nextID++
		}
		id = ws.nextID
		ws.nextID++
	} else if _, ok := ws.watchers[id]; ok {
		return -1, ErrWatcherDuplicateID
	}

	w, c := ws.watchable.watch(key, end, startRev, id, ws.ch, fcs...)

	span := trace.SpanFromContext(ctx)
	ws.cancels[id] = func() {
		defer span.End()
		c()
	}
	ws.watchers[id] = w
	return id, nil
}
```

注册成功后，`recvLoop` 通过 `ctrlStream` 发送 `Created=true` 的响应。历史事件可能早于该控制响应到达 `sendLoop`，因此 `sendLoop` 用 `pending[watchID]` 暂存事件，等 Created 发送后再按原顺序 flush。成功 cancel 后，`watchStream.Cancel` 删除 watcher，`recvLoop` 返回 `Canceled=true`；progress 则走 `RequestProgress` 或 `RequestProgressAll`，只有相关 watcher 已 synced 且当前 revision 已达到其 `startRev` 时才发送无事件的进度响应。

MVCC 与 gRPC 之间传递的是内部类型，不是 `etcdserverpb.WatchResponse`：

```go
type WatchResponse struct {
	// WatchID is the WatchID of the watcher this response sent to.
	WatchID WatchID

	// Events contains all the events that needs to send.
	Events []*mvccpb.Event

	// Revision is the revision of the KV when the watchResponse is created.
	// For a normal response, the revision should be the same as the last
	// modified revision inside Events. For a delayed response to a unsynced
	// watcher, the revision is greater than the last modified revision
	// inside Events.
	Revision int64

	// CompactRevision is set when the watcher is cancelled due to compaction.
	CompactRevision int64
}
```

`sendLoop` 再为它补上 protobuf 的 Header、Created / Canceled 等协议字段。这样，revision 边界、历史追赶和 victim 状态机留在 MVCC，鉴权、协议控制与网络发送留在 gRPC 层。

例如，从 revision 1 开始监听 `hello`：

```shell
etcdctl watch hello -w=json --rev=1
```

## Synced vs Unsynced

新 watcher 的归类只看 `startRev` 与当前 revision 的关系；synced 分支还会把 `minRev` 钳到 `currentRev + 1`，表示「只关心之后的新事件」：

```go
func (s *watchableStore) watch(key, end []byte, startRev int64, id WatchID, ch chan<- WatchResponse, fcs ...FilterFunc) (*watcher, cancelFunc) {
	wa := &watcher{
		key:      key,
		end:      end,
		startRev: startRev,
		minRev:   startRev,
		id:       id,
		ch:       ch,
		fcs:      fcs,
	}

	s.mu.Lock()
	s.revMu.RLock()
	synced := startRev > s.store.currentRev || startRev == 0
	if synced {
		wa.minRev = s.store.currentRev + 1
		if startRev > wa.minRev {
			wa.minRev = startRev
		}
		s.synced.add(wa)
	} else {
		slowWatcherGauge.Inc()
		s.unsynced.add(wa)
	}
	s.revMu.RUnlock()
	s.mu.Unlock()

	watcherGauge.Inc()

	return wa, func() { s.cancelWatcher(wa) }
}
```

## Notify: The Fast Path

写事务结束时把 changes 转成事件，并在 `watchableStore` 锁内同步调用 `notify`——这保证异步检查当前 revision 时变更已可见：

```go
func (tw *watchableStoreTxnWrite) End() {
	changes := tw.Changes()
	if len(changes) == 0 {
		tw.TxnWrite.End()
		return
	}

	rev := tw.Rev() + 1
	evs := make([]*mvccpb.Event, len(changes))
	for i, change := range changes {
		evs[i] = &mvccpb.Event{Kv: changes[i]}
		if change.CreateRevision == 0 {
			evs[i].Type = mvccpb.Event_DELETE
			evs[i].Kv.ModRevision = rev
		} else {
			evs[i].Type = mvccpb.Event_PUT
		}
	}

	// end write txn under watchable store lock so the updates are visible
	// when asynchronous event posting checks the current store revision
	tw.s.mu.Lock()
	tw.s.notify(rev, evs)
	tw.TxnWrite.End()
	tw.s.mu.Unlock()
}

type watchableStoreTxnWrite struct {
	TxnWrite
	s *watchableStore
}

func (s *watchableStore) Write(trace *traceutil.Trace) TxnWrite {
	return &watchableStoreTxnWrite{s.store.Write(trace), s}
}
```

`notify` 只处理 synced 组。它先用 `newWatcherBatch` 为本次事务匹配 watcher，再逐个非阻塞发送；发送失败就把 watcher 和已算好的事件批次放入 victims。无论发送成功与否，都会把 `minRev` 推进到 `rev + 1`，因为 backend restore 或后续历史追赶都依赖这个边界：

```go
// notify notifies the fact that given event at the given rev just happened to
// watchers that watch on the key of the event.
func (s *watchableStore) notify(rev int64, evs []*mvccpb.Event) {
	victim := make(watcherBatch)
	for w, eb := range newWatcherBatch(&s.synced, evs) {
		if eb.revs != 1 {
			s.store.lg.Panic(
				"unexpected multiple revisions in watch notification",
				zap.Int("number-of-revisions", eb.revs),
			)
		}
		if w.send(WatchResponse{WatchID: w.id, Events: eb.evs, Revision: rev}) {
			pendingEventsGauge.Add(float64(len(eb.evs)))
		} else {
			// move slow watcher to victims
			w.victim = true
			victim[w] = eb
			s.synced.delete(w)
			slowWatcherGauge.Inc()
		}
		// always update minRev
		// in case 'send' returns true and watcher stays synced, this is needed for Restore when all watchers become unsynced
		// in case 'send' returns false, this is needed for syncWatchers
		w.minRev = rev + 1
	}
	s.addVictim(victim)
}
```

`watcher.send` 先应用 NOPUT / NODELETE 等过滤；若全部事件被过滤则直接成功返回，否则用非阻塞 `select` 投递。共享 channel 的默认容量是 **128**，满时返回 false，而不是让写事务等待网络：

```go
	select {
	case w.ch <- wr:
		return true
	default:
		return false
	}
```

慢 watcher 由 `syncVictimsLoop` / `moveVictims` 重投已缓存的批次，不重新扫描 backend。victim 非空时每 **10ms** 重试；重投成功后先处理 `moreRev`，再按 `minRev <= currentRev` 决定回到 unsynced 还是 synced，仍失败则继续保留在 victim 中。

## Historical Replay and Compaction

`syncWatchersLoop` 负责 unsynced watcher 的历史事件推送。v3.7.4 的默认周期为 **100ms**，每批最多选择 **512** 个 watcher（`maxWatchersPerSync`）。`syncWatchers` 固定本轮 `curRev` 与 `compactionRev`，先选 watcher、取最小 `minRev`，再扫描 backend：

```go
// syncWatchers syncs unsynced watchers by:
//  1. choose a set of watchers from the unsynced watcher group
//  2. iterate over the set to get the minimum revision and remove compacted watchers
//  3. use minimum revision to get all key-value pairs and send those events to watchers
//  4. remove synced watchers in set from unsynced group and move to synced group
func (s *watchableStore) syncWatchers() int {
	s.mu.Lock()
	defer s.mu.Unlock()

	if s.unsynced.size() == 0 {
		return 0
	}

	s.store.revMu.RLock()
	defer s.store.revMu.RUnlock()

	// in order to find key-value pairs from unsynced watchers, we need to
	// find min revision index, and these revisions can be used to
	// query the backend store of key-value pairs
	curRev := s.store.currentRev
	compactionRev := s.store.compactMainRev

	wg, minRev := s.unsynced.choose(maxWatchersPerSync, curRev, compactionRev)
	evs := rangeEvents(s.store.lg, s.store.b, minRev, curRev+1, wg)

	victims := make(watcherBatch)
	wb := newWatcherBatch(wg, evs)
	for w := range wg.watchers {
		if w.minRev < compactionRev {
			// Skip the watcher that failed to send compacted watch response due to w.ch is full.
			// Next retry of syncWatchers would try to resend the compacted watch response to w.ch
			continue
		}
		w.minRev = max(curRev+1, w.minRev)

		eb, ok := wb[w]
		if !ok {
			// bring un-notified watcher to synced
			s.synced.add(w)
			s.unsynced.delete(w)
			continue
		}

		if eb.moreRev != 0 {
			w.minRev = eb.moreRev
		}

		if w.send(WatchResponse{WatchID: w.id, Events: eb.evs, Revision: curRev}) {
			pendingEventsGauge.Add(float64(len(eb.evs)))
		} else {
			w.victim = true
		}

		if w.victim {
			victims[w] = eb
		} else {
			if eb.moreRev != 0 {
				// stay unsynced; more to read
				continue
			}
			s.synced.add(w)
		}
		s.unsynced.delete(w)
	}
	s.addVictim(victims)

	vsz := 0
	for _, v := range s.victims {
		vsz += len(v)
	}
	slowWatcherGauge.Set(float64(s.unsynced.size() + vsz))

	return s.unsynced.size()
}
```

历史扫描区间是 **`[minRev, curRev+1)`**，不是 `[minRev, curRev)`：`UnsafeRange` 的右端点不包含，因此传 `curRev+1` 才能包含当前 revision。backend 的 key 是 revision 记录，value 才是用户 KV；`kvsToEvents` 先反序列化 KV，再用 watcher group 判断该用户 key 是否被订阅：

```go
// rangeEvents returns events in range [minRev, maxRev).
func rangeEvents(lg *zap.Logger, b backend.Backend, minRev, maxRev int64, c contains) []*mvccpb.Event {
	if minRev < 0 {
		lg.Warn("Unexpected negative revision range start", zap.Int64("minRev", minRev))
		minRev = 0
	}
	minBytes, maxBytes := NewRevBytes(), NewRevBytes()
	minBytes = RevToBytes(Revision{Main: minRev}, minBytes)
	maxBytes = RevToBytes(Revision{Main: maxRev}, maxBytes)

	// UnsafeRange returns keys and values. And in boltdb, keys are revisions.
	// values are actual key-value pairs in backend.
	tx := b.ReadTx()
	tx.RLock()
	revs, vs := tx.UnsafeRange(schema.Key, minBytes, maxBytes, 0)
	evs := kvsToEvents(lg, c, revs, vs)
	// Must unlock after kvsToEvents, because vs (come from boltdb memory) is not deep copy.
	// We can only unlock after Unmarshal, which will do deep copy.
	// Otherwise we will trigger SIGSEGV during boltdb re-mmap.
	tx.RUnlock()
	return evs
}
```

```go
// kvsToEvents gets all events for the watchers from all key-value pairs
func kvsToEvents(lg *zap.Logger, c contains, revs, vals [][]byte) (evs []*mvccpb.Event) {
	for i, v := range vals {
		kv := &mvccpb.KeyValue{}
		if err := proto.Unmarshal(v, kv); err != nil {
			lg.Panic("failed to unmarshal mvccpb.KeyValue", zap.Error(err))
		}

		if !c.contains(string(kv.Key)) {
			continue
		}

		ty := mvccpb.Event_PUT
		if isTombstone(revs[i]) {
			ty = mvccpb.Event_DELETE
			// patch in mod revision so watchers won't skip
			kv.ModRevision = BytesToRev(revs[i]).Main
		}
		evs = append(evs, &mvccpb.Event{Kv: kv, Type: ty})
	}
	return evs
}
```

如果某个 watcher 的匹配事件超过 `watchBatchMaxRevs`，`eb.moreRev` 会指向下一批首个 revision；watcher 留在 unsynced，下一轮从该 revision 继续。没有匹配事件的 watcher 直接转 synced；发送失败的 watcher 转 victim。补发响应的 `Revision` 固定为本轮 `curRev`，因此即使最后一条事件属于更早的 revision，client 仍能知道这批历史已经追到何处。

### Compaction Is an Internal Watch Response

`watcherGroup.chooseAll` 在 `w.minRev < compactRev` 时，向共享 channel 非阻塞发送内部 `WatchResponse{CompactRevision: compactRev}`，并把 watcher 标记为 compacted、从 group 删除。channel 满时走 `default`，保留 watcher 等下一轮重试：

```go
func (wg *watcherGroup) chooseAll(curRev, compactRev int64) int64 {
	minRev := int64(math.MaxInt64)
	for w := range wg.watchers {
		if w.minRev > curRev {
			// after network partition, possibly choosing future revision watcher from restore operation
			// with watch key "proxy-namespace__lostleader" and revision "math.MaxInt64 - 2"
			// do not panic when such watcher had been moved from "synced" watcher during restore operation
			if !w.restore {
				panic(fmt.Errorf("watcher minimum revision %d should not exceed current revision %d", w.minRev, curRev))
			}

			// mark 'restore' done, since it's chosen
			w.restore = false
		}
		if w.minRev < compactRev {
			select {
			case w.ch <- WatchResponse{WatchID: w.id, CompactRevision: compactRev}:
				w.compacted = true
				wg.delete(w)
			default:
				// retry next time
			}
			continue
		}
		if minRev > w.minRev {
			minRev = w.minRev
		}
	}
	return minRev
}
```

gRPC `sendLoop` 收到这个内部响应后，把 `CompactRevision != 0` 转成 protobuf 的 `Canceled=true`：

```go
			canceled := wresp.CompactRevision != 0
			wr := &pb.WatchResponse{
				Header:          sws.newResponseHeader(wresp.Revision),
				WatchId:         int64(wresp.WatchID),
				Events:          events,
				CompactRevision: wresp.CompactRevision,
				Canceled:        canceled,
			}
```

因此，**正常历史追赶遇到 compaction 时，MVCC 不会直接向 gRPC 返回 `ErrCompacted`**；它发送内部取消响应，gRPC 层设置 `CompactRevision` 与 `Canceled`，client 的 `WatchResponse.Err()` 再把它映射为 `ErrCompacted`。client 应重新读取最新状态，并用新的 revision 重建 watch。

负的 `StartRevision` 是另一条路径：它在 gRPC `recvLoop` 中直接生成 `Created + Canceled`，使用 `InvalidWatchID`，把 `ErrCompacted` 文本放入 `CancelReason`，不设置 `CompactRevision`：

```go
			if creq.StartRevision < 0 {
				wr := &pb.WatchResponse{
					Header:       sws.newResponseHeader(sws.watchStream.Rev()),
					WatchId:      clientv3.InvalidWatchID,
					Canceled:     true,
					Created:      true,
					CancelReason: rpctypes.ErrCompacted.Error(),
				}

				select {
				case sws.ctrlStream <- wr:
					continue
				case <-sws.closec:
					return nil
				}
			}
```

backend restore 时，synced watcher 会被标记为 `restore` 并移入 unsynced；`chooseAll` 因此允许恢复前记下的未来 revision，避免误 panic：

```go
func (s *watchableStore) Restore(b backend.Backend) error {
	s.mu.Lock()
	defer s.mu.Unlock()
	err := s.store.Restore(b)
	if err != nil {
		return err
	}

	for wa := range s.synced.watchers {
		wa.restore = true
		s.unsynced.add(wa)
	}
	s.synced = newWatcherGroup()
	return nil
}
```

## Event Batching and Matching

`watcherGroup` 用一张 map 管单 key watcher，用一棵区间树管范围 / 前缀 watcher，并用 `watchers` 保存组内全部 watcher。相同区间共享一个 `watcherSet`：

```go
// watcherGroup is a collection of watchers organized by their ranges
type watcherGroup struct {
	// keyWatchers has the watchers that watch on a single key
	keyWatchers watcherSetByKey
	// ranges has the watchers that watch a range; it is sorted by interval
	ranges adt.IntervalTree
	// watchers is the set of all watchers
	watchers watcherSet
}

func newWatcherGroup() watcherGroup {
	return watcherGroup{
		keyWatchers: make(watcherSetByKey),
		ranges:      adt.NewIntervalTree(),
		watchers:    make(watcherSet),
	}
}
```

事件到达时，`watcherSetByKey` 先取单 key map，再用区间树的 `Stab` 查询覆盖事件 key 的所有区间。只有一个来源时直接复用集合；多个来源时才复制并合并：

```go
// watcherSetByKey gets the set of watchers that receive events on the given key.
func (wg *watcherGroup) watcherSetByKey(key string) watcherSet {
	wkeys := wg.keyWatchers[key]
	wranges := wg.ranges.Stab(adt.NewStringAffinePoint(key))

	// zero-copy cases
	switch {
	case len(wranges) == 0:
		// no need to merge ranges or copy; reuse single-key set
		return wkeys
	case len(wranges) == 0 && len(wkeys) == 0:
		return nil
	case len(wranges) == 1 && len(wkeys) == 0:
		return wranges[0].Val.(watcherSet)
	}

	// copy case
	ret := make(watcherSet)
	ret.union(wg.keyWatchers[key])
	for _, item := range wranges {
		ret.union(item.Val.(watcherSet))
	}
	return ret
}
```

`newWatcherBatch` 对每条事件找出匹配 watcher，并再次用 `ev.Kv.ModRevision >= w.minRev` 防止重复通知。`eventBatch.add` 限制的是**不同 revision 数**，不是事件条数：同一 revision 的多个事件可以全部进入一批；跨到第 1001 个 revision 时记录 `moreRev` 并停止追加：

```go
// watchBatchMaxRevs is the maximum distinct revisions that
// may be sent to an unsynced watcher at a time. Declared as
// var instead of const for testing purposes.
var watchBatchMaxRevs = 1000

type eventBatch struct {
	// evs is a batch of revision-ordered events
	evs []*mvccpb.Event
	// revs is the minimum unique revisions observed for this batch
	revs int
	// moreRev is first revision with more events following this batch
	moreRev int64
}

func (eb *eventBatch) add(ev *mvccpb.Event) {
	if eb.revs > watchBatchMaxRevs {
		// maxed out batch size
		return
	}

	if len(eb.evs) == 0 {
		// base case
		eb.revs = 1
		eb.evs = append(eb.evs, ev)
		return
	}

	// revision accounting
	ebRev := eb.evs[len(eb.evs)-1].Kv.ModRevision
	evRev := ev.Kv.ModRevision
	if evRev > ebRev {
		eb.revs++
		if eb.revs > watchBatchMaxRevs {
			eb.moreRev = evRev
			return
		}
	}

	eb.evs = append(eb.evs, ev)
}

type watcherBatch map[*watcher]*eventBatch

func (wb watcherBatch) add(w *watcher, ev *mvccpb.Event) {
	eb := wb[w]
	if eb == nil {
		eb = &eventBatch{}
		wb[w] = eb
	}
	eb.add(ev)
}

// newWatcherBatch maps watchers to their matched events. It enables quick
// events look up by watcher.
func newWatcherBatch(wg *watcherGroup, evs []*mvccpb.Event) watcherBatch {
	if len(wg.watchers) == 0 {
		return nil
	}

	wb := make(watcherBatch)
	for _, ev := range evs {
		for w := range wg.watcherSetByKey(string(ev.Kv.Key)) {
			if ev.Kv.ModRevision >= w.minRev {
				// don't double notify
				wb.add(w, &mvccpb.Event{
					Type:   ev.Type,
					Kv:     ev.Kv,
					PrevKv: ev.PrevKv,
				})
			}
		}
	}
	return wb
}
```

快路径 `notify` 用 synced group 调用同一套匹配逻辑；慢路径 `syncWatchers` 用选出的 unsynced group 调用它。区别只在于事件来源与 watcher 的 revision 状态，匹配数据结构并不分开实现。

## RangeStream

`KV.RangeStream` 是 v3.7 引入的 gRPC server-streaming RPC，**没有 grpc-gateway REST 映射**。它复用 `RangeRequest`，但不支持自定义 sort order，也不支持 `MinModRevision` / `MaxModRevision` / `MinCreateRevision` / `MaxCreateRevision` 这四类 revision filter；这里的 filter 不包括用于固定快照的 `Revision` 字段。两类不支持的请求会在 `checkRangeStreamRequest` 返回 `Unimplemented`：

```protobuf
  // RangeStream gets the keys in the range from the key-value store.
  //
  // This RPC is intentionally gRPC-only and does not provide a
  // grpc-gateway REST mapping, because streaming chunked responses
  // are not a good fit for standard JSON/REST semantics.
  rpc RangeStream(RangeRequest) returns (stream RangeStreamResponse) {
  }
```

`CountOnly` 直接返回一个带 Header 和 Count 的响应。普通路径保留请求的总 `Limit`，先把单次 chunk 的 `r.Limit` 设为 **10**；`Limit=0` 表示不限总量：

```go
func (s *EtcdServer) rangeStream(ctx context.Context, r *pb.RangeRequest, rs pb.KV_RangeStreamServer) error {
	if r.CountOnly {
		resp, _, err := txn.Range(ctx, s.Logger(), s.KV(), r, false)
		if err != nil {
			return err
		}
		out := &pb.RangeResponse{
			Header: &pb.ResponseHeader{Revision: resp.Header.Revision},
			Count:  resp.Count,
		}
		return rs.Send(&pb.RangeStreamResponse{RangeResponse: out})
	}

	totalLimit := r.Limit
	if totalLimit == 0 {
		totalLimit = math.MaxInt64
	}
	r.Limit = initialStreamChunkLimit
	if r.Limit > totalLimit {
		r.Limit = totalLimit
	}

	count := int64(0)
	var headerRev int64
	for {
		// gofail: var beforeRangeStreamChunk struct{}
		resp, _, err := txn.Range(ctx, s.Logger(), s.KV(), r, false)
		if err != nil {
			return err
		}
		// headerRev should represent the latest store revision at the moment
		// the server starts handling the client request, and remain stable for
		// the whole response stream.
		//
		// If the client did not explicitly pin a revision (r.Revision == 0),
		// we pin it here to that same initial latest revision, rather than
		// advancing it for each subsequent range response in the stream.
		// As a result, writes committed after the stream begins are not reflected
		// in later range responses of this stream.
		if headerRev == 0 {
			headerRev = resp.Header.Revision
			if r.Revision == 0 {
				r.Revision = headerRev
			}
		}
		count += int64(len(resp.Kvs))

		var nextKey []byte
		if resp.More {
			nextKey = append(bytes.Clone(resp.Kvs[len(resp.Kvs)-1].Key), '\x00')
		}
		out := &pb.RangeResponse{Kvs: resp.Kvs}
		done := !resp.More || count == totalLimit
		if done {
			out.Header = &pb.ResponseHeader{Revision: headerRev}
			out.More = resp.More
			out.Count = count
			if resp.More {
				remaining, cerr := txn.Count(ctx, s.Logger(), s.KV(), nextKey, r.RangeEnd, r.Revision)
				if cerr != nil {
					return cerr
				}
				out.Count += remaining
			}
		}
		if err := rs.Send(&pb.RangeStreamResponse{RangeResponse: out}); err != nil {
			return err
		}
		if done {
			return nil
		}

		r.Key = nextKey
		r.Limit = adjustChunkLimit(r.Limit, proto.Size(resp), int(s.Cfg.MaxRequestBytes))
		r.Limit = min(r.Limit, totalLimit-count)
	}
}

const initialStreamChunkLimit = 10

// adjustChunkLimit picks the next chunk's Limit so each chunk lands near
// the target size: too small wastes round-trips, too large produces
// oversized chunks. Doubling/halving only outside [0.5x, 2x] avoids
// thrashing when responses sit near the boundary. Always returns >= 1,
// since Limit=0 means "unlimited" in txn.Range.
func adjustChunkLimit(lastLimit int64, lastSize, targetSize int) int64 {
	switch {
	case lastSize < targetSize/2:
		lastLimit *= 2
	case lastSize > targetSize*2:
		lastLimit /= 2
	}
	if lastLimit == 0 {
		lastLimit = 1
	}
	return lastLimit
}
```

这条实现有几个必须一起理解的边界：

- **snapshot 固定在首个 chunk**：请求 `Revision=0` 时，首个 Range 查询结果的 `Header.Revision` 被写回 `r.Revision`，后续 chunk 都读这个 revision，因此 stream 开始后的写入不会破坏快照一致性。若显式指定 `Revision`，后续 chunk 固定读该 revision；但最终 Header 的 `Revision` 仍是 stream 开始时的当前 store revision，不一定等于显式 snapshot revision。
- **chunk 的 KVs 互不重叠**：下一 chunk 从 `lastKey + '\x00'` 开始，按 key 字典序继续，不会重复上一 chunk 的最后一个 key。
- **元数据只在最终 chunk**：非最终 chunk 的 `RangeResponse` 只带 KVs；最终 chunk 才设置 `Header`、`More`、`Count`。因此 client 可以按顺序拼接 KVs，并以 stream EOF 或最终响应判断完成。
- **最终 Count 是结果总量**：最终 chunk 的 `Count` 先累加已返回 KVs；若 `resp.More=true`，再在固定 revision 上从 `nextKey` 做一次 Count，补上因 limit 未返回的剩余 key 数。
- **chunk limit 是启发式调整**：下一 chunk 以上一个 `proto.Size(resp)` 与 `MaxRequestBytes` 比较，小于目标一半则翻倍，大于目标两倍则减半，否则保持不变；随后限制为剩余总量且至少为 1。它不是严格字节上限，首个固定 10 条的 chunk 或单个超大 value 都可能超过目标。
- **pinned revision 必须仍可读**：stream 进行中若固定 revision 被 compact，后续 `txn.Range` 会返回 compaction error，已发送的 chunk 不会回滚。

`headerFillingRangeStream` 只在携带 Header 的最终 chunk 上补 cluster ID、member ID 与 Raft term，不会用实时 revision 覆盖 handler 固定的 `headerRev`。

## Watch Response Fragmentation

Watch response fragmentation 与 RangeStream chunking 是两套协议。它由 `WatchCreateRequest.Fragment` **显式开启**；未开启时，即使响应较大，`sendLoop` 也直接整体发送。开启后，`sendFragments` 只在总大小不小于 `maxRequestBytes` 且至少有两个事件时拆分：

```go
func sendFragments(
	wr *pb.WatchResponse,
	maxRequestBytes uint,
	sendFunc func(*pb.WatchResponse) error,
) error {
	// no need to fragment if total request size is smaller
	// than max request limit or response contains only one event
	if uint(proto.Size(wr)) < maxRequestBytes || len(wr.Events) < 2 {
		return sendFunc(wr)
	}

	var idx int
	for {
		// Keep this explicit field copy in sync with pb.WatchResponse.
		// TestWatchResponseProtoFieldCount guards against missing new fields.
		//
		// Header is the same for all fragments from one response, so
		// it is safe to reuse. However, we cannot reuse wr itself.
		// sendFunc can enqueue the response and return immediately,
		// so the actual send may happen later. Reusing wr would let
		// mutations in the next loop iteration corrupt queued fragments.
		//
		// REF: https://github.com/grpc/grpc-go/issues/5857
		cur := &pb.WatchResponse{
			Header:          wr.Header,
			WatchId:         wr.WatchId,
			Created:         wr.Created,
			Canceled:        wr.Canceled,
			CompactRevision: wr.CompactRevision,
			CancelReason:    wr.CancelReason,
			Fragment:        true,
			Events:          make([]*mvccpb.Event, 0),
		}

		for _, ev := range wr.Events[idx:] {
			cur.Events = append(cur.Events, ev)
			if len(cur.Events) > 1 && uint(proto.Size(cur)) >= maxRequestBytes {
				cur.Events = cur.Events[:len(cur.Events)-1]
				break
			}
			idx++
		}
		if idx == len(wr.Events) {
			// last response has no more fragment
			cur.Fragment = false
		}
		if err := sendFunc(cur); err != nil {
			return err
		}
		if !cur.Fragment {
			break
		}
	}
	return nil
}
```

分片语义如下：

- 每个 fragment 都显式复制 `Header`、`WatchId`、`Created`、`Canceled`、`CompactRevision`、`CancelReason`，避免后续循环修改同一个 protobuf 对象。
- **非最终 fragment** 设置 `Fragment=true`；**最终 fragment** 设置 `Fragment=false`。
- Events 按原顺序切成互不重叠的片段；单个事件本身超过目标时仍单独成为一个 fragment，不会被拆成半个 Event。
- client 对相同 `WatchId` 累积 events，并持续更新 `Fragment`；只有收到 `Fragment=false` 才把合并后的响应 dispatch 给订阅者：

```go
		case pbresp := <-w.respc:
			if cur == nil || pbresp.Created || pbresp.Canceled {
				cur = pbresp
			} else if cur.WatchId == pbresp.WatchId {
				// merge new events
				cur.Events = append(cur.Events, pbresp.Events...)
				// update "Fragment" field; last response with "Fragment" == false
				cur.Fragment = pbresp.Fragment
			}
```

所以不能把 Watch fragment 当作 RangeStream chunk：Watch 的每个 fragment 都带响应元数据，并用 `Fragment` 标志终止；RangeStream 的非最终 chunk 只带 KVs，元数据集中在最终 chunk。

## Links

- [Core_Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [client](/docs/CS/Framework/etcd/client.md)
- [compact](/docs/CS/Framework/etcd/compact.md)
- [etcd](/docs/CS/Framework/etcd/etcd.md)
- [read](/docs/CS/Framework/etcd/read.md)

## References

1. [etcd v3.7.4 源码（server/storage/mvcc/watchable_store.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/watchable_store.go)
2. [etcd v3.7.4 源码（server/storage/mvcc/watchable_store_txn.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/watchable_store_txn.go)
3. [etcd v3.7.4 源码（server/storage/mvcc/watcher_group.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/watcher_group.go)
4. [etcd v3.7.4 源码（server/storage/mvcc/watcher.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/watcher.go)
5. [etcd v3.7.4 源码（server/etcdserver/api/v3rpc/watch.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v3rpc/watch.go)
6. [etcd v3.7.4 源码（server/etcdserver/api/v2store/event_history.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v2store/event_history.go)
7. [etcd v3.7.4 源码（server/etcdserver/v3_server.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/v3_server.go)
8. [etcd v3.7.4 源码（server/etcdserver/api/v3rpc/key.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v3rpc/key.go)
9. [etcd v3.7.4 协议定义（api/etcdserverpb/rpc.proto）](https://github.com/etcd-io/etcd/blob/v3.7.4/api/etcdserverpb/rpc.proto)
10. [etcd v3.7.4 源码（client/v3/watch.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/watch.go)
11. [etcd v3.7.4 源码（server/etcdserver/api/v2store/store.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v2store/store.go)
12. [etcd v3.7.4 源码（server/etcdserver/snapshot_merge.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/snapshot_merge.go)
13. [etcd v3.7.4 源码（server/embed/config.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/config.go)


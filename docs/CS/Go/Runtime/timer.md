## Introduction

Go 的定时器（`time.Timer`、`time.Ticker`、`time.Sleep`、`AfterFunc`）在语言层看起来是 `time` 包的功能，真正的数据结构、堆管理与触发时机都在 runtime 里。从 Go 1.23 开始，定时器实现经历了一次大改：**放弃全局 timer 堆与独立 timerproc goroutine，改为每个 P 各自维护一份 timer 堆，由调度器在当前 P 上直接检查并运行到期定时器**；1.25 又引入 `synctest` 的 fake time 定时器；1.27 已完全移除旧的 `asynctimerchan` 兼容开关。

本文以 `go1.27.5` 的 `runtime/time.go`、`runtime/proc.go` 与 `time/sleep.go` 为准。定时器与网络轮询的协作见 [netpoller](/docs/CS/Go/Runtime/netpoller.md)，调度器如何为空闲 P 计算睡眠上限见 [GMM](/docs/CS/Go/Runtime/GMM.md)。

## Data Structures

### runtime.timer

`runtime.timer` 是 `time.Timer` / `time.Ticker` 在 runtime 侧的头部。`time.Timer` 只暴露一个 channel 字段，其余尾部字段由 runtime 布局并负责初始化：

```go
type timer struct {
	// mu protects reads and writes to all fields, with exceptions noted below.
	mu mutex

	astate atomic.Uint8 // atomic copy of state bits at last unlock
	state  uint8        // state bits
	isChan bool         // timer has a channel; immutable; can be read without lock
	isFake bool         // timer is using fake time; immutable; can be read without lock

	blocked uint32 // number of goroutines blocked on timer's channel
	rand    uint32 // randomizes order of timers at same instant; only set when isFake

	when   int64
	period int64
	f      func(arg any, seq uintptr, delay int64)
	arg    any
	seq    uintptr

	// If non-nil, the timers containing t.
	ts *timers

	// sendLock protects sends on the timer's channel.
	sendLock mutex

	// isSending is used to handle races between running a
	// channel timer and stopping or resetting the timer.
	// It is used only for channel timers (t.isChan == true).
	// It is not used for tickers.
	isSending atomic.Int32
}
```

关键字段与状态位：

- `when` 是下次触发的绝对单调时钟纳秒时间；`period > 0` 表示周期定时器（Ticker），否则是一次性定时器。
- `f` 是到期回调：`time.Sleep` 用 `goroutineReady` 唤醒 G，`time.Timer` 用 `sendTime` 往 channel 发时间，`AfterFunc` 用 `goFunc` 起一个新 goroutine 执行用户函数，netpoller 则用它注册超时回调。
- `isChan` 标记这个 timer 是否绑定 channel；`blocked` 记录当前阻塞在 timer channel 上的 goroutine 数。
- `sendLock` 与 `seq` 配合解决"定时器刚决定发送，`Stop`/`Reset` 并发把定时器改掉"的竞态：`Stop`/`Reset` 在持有 `t.mu` 和 `t.sendLock` 时递增 `seq`，真正发送前检查 `t.seq == seq`，不相等就跳过发送。
- `isFake` 服务于 `testing/synctest` 的虚拟时间 bubble；虚拟时间定时器挂在 bubble 自己的 `bubble.timers` 上，而不是 P 上。

timer 在堆中的状态由三个位表示：

```go
// Timer state field.
const (
	// timerHeaped is set when the timer is stored in some P's heap.
	timerHeaped uint8 = 1 << iota

	// timerModified is set when t.when has been modified
	// but the heap's heap[i].when entry still needs to be updated.
	timerModified

	// timerZombie is set when the timer has been stopped
	// but is still present in some P's heap.
	timerZombie
)
```

`timerModified` 与 `timerZombie` 都是**惰性标记**：`Reset`/`Stop` 往往不在 timer 所在的 P 上执行，不能直接搬动堆元素，只能先置位，等拥有该堆的 P 下次 `check`/`adjust` 时清理。

### Per-P timers Heap

每个 P 持有自己的 `timers`：

```go
// A timers is a per-P set of timers.
type timers struct {
	// mu protects timers; timers are per-P, but the scheduler can
	// access the timers of another P, so we have to lock.
	mu mutex

	// heap is the set of timers, ordered by heap[i].when.
	// Must hold lock to access.
	heap []timerWhen

	// len is an atomic copy of len(heap).
	len atomic.Uint32

	// zombies is the number of timers in the heap
	// that are marked for removal.
	zombies atomic.Int32

	// raceCtx is the race context used while executing timer functions.
	raceCtx uintptr

	// minWhenHeap is the minimum heap[i].when value (= heap[0].when).
	// The wakeTime method uses minWhenHeap and minWhenModified
	// to determine the next wake time.
	// If minWhenHeap = 0, it means there are no timers in the heap.
	minWhenHeap atomic.Int64

	// minWhenModified is a lower bound on the minimum
	// heap[i].when over timers with the timerModified bit set.
	// If minWhenModified = 0, it means there are no timerModified timers in the heap.
	minWhenModified atomic.Int64
}
```

设计要点：

- `heap` 是按 `when` 排序的小根堆（元素为 `{timer*, when}`），同一时刻触发的 fake timer 用 `rand` 打散顺序。
- `mu` 保护堆；因为其他 P 在 `stealWork` 时可能检查甚至"代跑"这个堆的定时器，所以需要锁，而不像 `runq` 那样完全无锁。
- `len` 与 `minWhenHeap` / `minWhenModified` 是给无锁快路径读的原子副本：调度器在 `findRunnable`、`wakeNetPoller`、`pidleput` 等路径上只需读原子变量就能知道"这个 P 有没有定时器、最早何时到期"，不必拿 `timers.mu`。
- `zombies` 统计已被 Stop 但还没从堆里删除的节点；当它超过堆大小的 1/4 时，本地 P 会在 `check` 中强制 `adjust` 清理，避免大量失效定时器把堆撑大。其他 P 不做强制清理，以减少锁竞争。

## Creation and Registration

`time.NewTimer` 与 `time.NewTicker` 最终都调用 runtime 里的 `newTimer`。`newTimer` 分配 `timeTimer`（在 `time.Timer` 布局后附加 runtime 字段），初始化锁与 channel 绑定，然后调用 `modify` 把定时器放入当前 P 的堆：

```go
// newTimer allocates and returns a new time.Timer or time.Ticker (same layout)
// with the given parameters.
//
//go:linkname newTimer time.newTimer
func newTimer(when, period int64, f func(arg any, seq uintptr, delay int64), arg any, c *hchan) *timeTimer {
	t := new(timeTimer)
	t.timer.init(nil, nil)
	t.trace("new")
	if raceenabled {
		racerelease(unsafe.Pointer(&t.timer))
	}
	if c != nil {
		lockInit(&t.sendLock, lockRankTimerSend)
		t.isChan = true
		c.timer = &t.timer
		if c.dataqsiz == 0 {
			throw("invalid timer channel: no capacity")
		}
	}
	if bubble := getg().bubble; bubble != nil {
		t.isFake = true
	}
	t.modify(when, period, f, arg, 0)
	t.init = true
	return t
}
```

几个容易忽略的细节：

- **timer channel 必须带容量**：runtime 明确 `throw("invalid timer channel: no capacity")`，所以 `time.NewTimer` 用 `make(chan Time, 1)` 创建 channel。但从 Go 1.23 起，用户可见语义是"同步"的：runtime 只在有接收者阻塞（`blocked > 0`）时把该 channel timer 放进堆，并在 `Stop`/`Reset` 时用 `seq` 让过期发送失效、回收 channel 中的旧值，因此不会出现旧版本那种 `Stop` 之后还能读到陈旧时间的问题。
- **时间源**：`when(d)` 用 `runtimeNano() + d`，溢出则钳到 `math.MaxInt64`；`d <= 0` 返回当前时间。所有比较都走单调时钟，不受系统墙钟调整影响。
- **`time.NewTicker` 的 `d <= 0` 会 panic**；`time.Tick` 只是 `NewTicker(d).C` 的快捷方式，且定时器在 Go 1.23+ 可被 GC 回收，但长期运行的代码仍应显式 `Stop` 以停止触发（而非为了回收内存）。
- **`time.Sleep` 不走 `newTimer`**：它复用每个 G 缓存的 `g.timer`，`timeSleep` 设置 `gp.sleepWhen` 后用 `gopark(resetForSleep, ...)` 阻塞；`resetForSleep` 在 G 真正挂起后才把 timer 重置并加入堆，避免"定时器在 park 之前就触发、唤醒丢失"。`time.Sleep` 的 timer 回调是 `goroutineReady`，到期时只做 `goready`，不分配 goroutine。

## Lazy Add and Modify Semantics

### Channel timers are added lazily

`timer.needsAdd` 的判定决定了 channel timer 什么时候真正进入堆：

```go
// needsAdd reports whether t needs to be added to a timers heap.
// t must be locked.
func (t *timer) needsAdd() bool {
	assertLockHeld(&t.mu)
	need := t.state&timerHeaped == 0 && t.when > 0 && (!t.isChan || t.blocked > 0)
	if need {
		t.trace("needsAdd+")
	} else {
		t.trace("needsAdd-")
	}
	return need
}
```

- 普通 `AfterFunc`/`Sleep`/netpoll 定时器（`isChan == false`）创建即进堆。
- `Timer`/`Ticker` 这类 channel 定时器（`isChan == true`）创建时**不会马上进堆**，而是等到某个 goroutine 在 `select`/`<-t.C` 上阻塞时，由 `blockTimerChan(c)` 把 `blocked++` 并调用 `maybeAdd()` 加入堆。
- 当最后一个阻塞者被唤醒，`unblockTimerChan(c)` 把 `blocked--`，并给 timer 置 `timerZombie` 标记，把它从堆中惰性移除，但保留 `when` 以便再次等待时复用。

这样做的直接收益是：**没人等待的 Timer/Ticker 不占用任何 P 的 timer 堆**，不会因为程序创建了海量未消费的 `time.After` 或 Ticker 而拖慢调度器检查。代价是 timer 的"开始计时"与"进入堆"是解耦的：如果 timer 在有人等待前就已经到期，`blockTimerChan` 加入堆后下一次 `check` 会立即看到 `when <= now` 并触发。`time.Sleep`/`AfterFunc` 这类非 channel timer 不受此影响。

### Reset, Stop, and stale sends

`Stop()` 与 `Reset()` 都可能在任意 goroutine、任意 P 上调用，而 timer 当前挂在另一个 P 的堆里。runtime 的做法是"只改 timer 自身字段，堆延迟调整"：

- `t.stop()`：加锁 `sendLock`（channel timer）与 `t.mu`；若 `timerHeaped` 已置位，则置 `timerModified` 与 `timerZombie`，并 `zombies++`；把 `t.when = 0`；channel timer 递增 `t.seq` 阻止在途发送；最后若 `isSending > 0` 或 channel 中已有值（`timerchandrain`），返回 true 表示确实停掉了一次尚未交付的触发。
- `t.modify(when, period, ...)`：设置新 `when`/`period`；若已在堆中，同样置 `timerModified` 并更新 `minWhenModified`；若之前是 zombie 则清除 zombie 位；若满足 `needsAdd` 则 `maybeAdd()`；若新的 `when` 早于当前堆最小值，调用 `wakeNetPoller(when)` 让正在睡的 M 提前醒来。
- `t.reset(when, period)` 就是 `t.modify(when, period, nil, nil, 0)`，`f`/`arg`/`seq` 保持不变。

`time.Timer` 源码对 1.23 之后的语义承诺是：`Stop` 或 `Reset` 返回后，后续从 `t.C` 接收**不会**拿到旧配置的过期时间；不需要像旧版本那样"Stop 返回 false 就手工 drain channel"。

## When and Where Timers Fire

### Checked by the scheduler, not by a timer goroutine

1.23 之前 runtime 有一个专门的 `timerproc` goroutine 从全局堆取到期 timer 并执行；1.23 之后这个 goroutine 被删除。定时器的触发点变为：

1. **调度器每轮 `findRunnable` 开头**：`now, pollUntil, _ := pp.timers.check(0, nil)`。这是最主要的触发路径；`check` 会先看原子 `wakeTime`，只有最近定时器已到期或需要强制清理时才加 `timers.mu`。
2. **工作窃取时**：`stealWork` 的最后一轮会调用其他 P 的 `p2.timers.check(now, nil)`，顺带帮别的 P 运行到期定时器；这也是 timer 堆需要锁的原因。
3. **P 放回 idle 池时**：`handoffp`/`pidleput` 读取 `pp.timers.wakeTime()`，通过 `wakeNetPoller` 或 `netpoll` 的等待时长保证线程不会睡过最早到期的定时器。

`timers.check` 的结构是：先读 `wakeTime()`（`minWhenHeap` 与 `minWhenModified` 的更小者）；若未到期且无需强制清理直接返回；否则加锁、`adjust(now, false)` 把 `timerModified`/`timerZombie` 落实到堆上，然后循环调用 `run(now, bubble)` 运行所有到期 timer；最后在 zombie 比例超过 1/4 时做一次 `adjust(now, true)` 压缩堆。

```go
//go:nowritebarrierrec
func (ts *timers) wakeTime() int64 {
	// Note that the order of these two loads matters:
	// adjust updates minWhen to make it safe to clear minNextWhen.
	// We read minWhen after reading minNextWhen so that
	// if we see a cleared minNextWhen, we are guaranteed to see
	// the updated minWhen.
	nextWhen := ts.minWhenModified.Load()
	when := ts.minWhenHeap.Load()
	if when == 0 || (nextWhen != 0 && nextWhen < when) {
		when = nextWhen
	}
	return when
}
```

### Running on the system stack

`timers.run` 取出堆顶 timer，调用 `unlockAndRun` 执行回调。`unlockAndRun` 标记了 `//go:systemstack`，运行在系统栈（g0）上，并且会临时释放 `timers.mu` 与 `timer.mu`，避免用户回调或发送操作长时间持锁。下面是它计算下一次触发时间并标记堆状态的连续片段：

```go
	f := t.f
	arg := t.arg
	seq := t.seq
	var next int64
	delay := now - t.when
	if t.period > 0 {
		// Leave in heap but adjust next time to fire.
		next = t.when + t.period*(1+delay/t.period)
		if next < 0 { // check for overflow.
			next = maxWhen
		}
	} else {
		next = 0
	}
	ts := t.ts
	t.when = next
	if t.state&timerHeaped != 0 {
		t.state |= timerModified
		if next == 0 {
			t.state |= timerZombie
			t.ts.zombies.Add(1)
		}
		t.updateHeap()
	}

	if t.isChan && t.period == 0 {
		// Tell Stop/Reset that we are sending a value.
		if t.isSending.Add(1) < 0 {
			throw("too many concurrent timer firings")
		}
	}

	t.unlock()
```

由此得到几条运行时约束：

- 定时器回调必须短小、不能阻塞：它跑在系统栈上，且 `timers.mu` 在回调执行期间处于解锁状态但 timer 仍被"正在运行"标记；用户能间接控制的只是 `AfterFunc` 的 `go f()`（`goFunc` 只是起一个新 goroutine），真正的发送/唤醒都是非阻塞操作。
- **Ticker 会跳过错过的 tick**：`next = t.when + t.period*(1+delay/t.period)` 直接按当前 `now` 对齐到下一个周期，而不是把积压的周期逐个补发。所以如果调度器被长时间阻塞，Ticker 不会补发几十个 channel 值，只会把 `next` 推到未来。
- `delay = now - t.when` 会传给 `f`；`sendTime` 用 `Now().Add(-delay)` 把发送时间"回拨"到原本应触发的时刻，保证接收者读到的时间戳接近预期触发点，而不是实际被调度的时刻。
- 对 channel timer，`unlockAndRun` 会在 `sendLock` 下比较 `t.seq` 与之前读到的 `seq`；如果期间发生了 `Stop`/`Reset`，就把 `f` 换成空函数并把 `isSending` 计数回滚，避免过期发送。

## Netpoll and Wakeup Alignment

timer 堆本身不创建线程，它通过 netpoller 的等待来实现"无 P 时也能被定时唤醒"：

- 当 `findRunnable` 找不到任何 G，它把当前 P 放回 idle 池，然后以 `pollUntil`（由 `timers.check` 得到的最近到期时间）为上限调用 `netpoll(delay)`；`delay == -1` 表示没有定时器，可以无限等待 I/O。
- 当某个 timer 被新建、Reset 或 `maybeAdd` 且新的 `when` 早于当前堆最小值时，`maybeAdd`/`modify` 会调用 `wakeNetPoller(when)`：如果此刻有线程正睡在 `netpoll` 且它的 `pollUntil` 更晚（或为 0），就 `netpollBreak()` 把它叫醒，让它重新计算等待时长；如果没有线程在轮询，则 `wakep()` 唤醒一个 P 去处理。
- `sysmon` 的深睡不直接执行 timer，但它用 `timeSleepUntil()` 得到全局最早 timer 时间，与 `forcegcperiod/2` 取最小值作为深睡上限；因此即使所有 P 都 idle，定时器到期也不会被 sysmon 的 10ms 轮询漏掉。

## synctest Fake Time

`testing/synctest` 引入 bubble 后，bubble 内的 `time.Sleep`/`Timer`/`Ticker` 都变成 `isFake = true`：

- fake timer 不挂在 P 的 `timers` 上，而是挂在 `bubble.timers`；`maybeAdd` 用 `acquirem()` 拿到的 P 只用于 real timer，fake timer 直接选 `&bubble.timers`。
- `timeSleep` 在 bubble 中直接在当前 G 里调用 `resetForSleep` 再 `gopark`，不需要"park 后再 reset"的保护，因为虚拟时间只有在所有 goroutine 都 durably blocked 时才前进。
- fake timer 同一时刻的触发顺序由 `t.rand = cheaprand()` 打散；`unlockAndRun` 结束时通过 `bubble.changegstatus` 临时把运行 timer 的系统 G 状态改到 `_Grunning` 再改回 `_Gdead`，让 synctest 的阻塞判定正确。
- 从 bubble 外部对 fake timer 调用 `Stop`/`Reset` 会 `fatal`，这是有意防止跨虚拟时间域操作。

## Time Complexity and Failure Modes

| 操作 | 复杂度 / 行为 |
| :--- | :--- |
| 创建/加入堆 | `O(log n)`（`siftUp`）；若只改堆内元素则先写标记，等 `adjust` 摊还 |
| 查看最近到期 | `O(1)`，读 `minWhenHeap` / `minWhenModified` 原子值 |
| 弹出堆顶 | `O(log n)`（`deleteMin` / `siftDown`）；Ticker 触发后原地调整并 `siftDown` |
| Stop/Reset | 不触碰堆，只加锁改 timer 字段并置标记；清理摊还到 `adjust`，zombie 超过 1/4 时强制压缩 |
| `time.Sleep` | 复用 G 上的 `timer` 对象，只做一次堆插入与一次 `gopark` |

常见误区与边界：

1. **"Timer 到期一定会立刻执行"**：不保证。定时器只在调度器检查到它（`findRunnable`、`stealWork`）或 `netpoll` 以 `pollUntil` 返回时才会被运行；如果所有 P 都在跑长计算 G，定时器触发会被推迟到下一个调度检查点，异步抢占负责把延迟限制在合理范围。
2. **`time.After` 循环造成定时器堆积**：1.23+ 未消费的 channel timer 不进堆，但每次 `time.After` 仍会分配一个 `timeTimer` 对象；高频循环中应复用 `Timer.Reset` 或 `Ticker`。
3. **Ticker 不补发**：`for range ticker.C` 的消费速度慢于 `period` 时，channel 里最多保留一个待读值（`sendTime` 是非阻塞发送），错过的 tick 被丢弃。
4. **`Stop` 后仍有 goroutine 卡在接收**：`Stop` 只是让 timer 不再触发，不会关闭 channel，也不会唤醒阻塞在 `t.C` 上的接收者；需要取消的场景应配合 `context` 或 `select` 的退出分支。
5. **`AfterFunc` 的并发**：`Reset` 返回 false 时既不等待上一次 `f` 结束，也不保证新的 `f` goroutine 不与旧的并发；需要串行化要自行加锁或 channel 协调。
6. **定时器不再是内存泄漏源**：1.23+ 未被引用的 Timer/Ticker 可以被 GC 回收，`Stop` 不再是为了让 GC 回收内存；但在长生命周期对象中持有 Ticker 仍会持续触发并持有回调闭包引用，应显式 `Stop`。

## Version Notes

| 版本 | 定时器相关变化 |
| :--- | :--- |
| Go 1.23 | 每 P timer 堆替代全局堆与 `timerproc`；timer channel 改为同步语义（无陈旧值）；`Timer.Stop`/`Reset` 后无需 drain；未引用 timer 可被 GC 回收 |
| Go 1.25 | `testing/synctest` 转正，引入 `isFake` timer 与 `bubble.timers` 虚拟时间堆 |
| Go 1.27 | 完全移除 `asynctimerchan` 兼容开关，`runtime/time.go` 不再有 pre-1.23 异步 channel 分支 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [GMM](/docs/CS/Go/Runtime/GMM.md)
- [sysmon](/docs/CS/Go/Runtime/sysmon.md)
- [netpoller](/docs/CS/Go/Runtime/netpoller.md)
- [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)

## References

1. [Go 源码 runtime/time.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/runtime/time.go)
2. [Go 源码 time/sleep.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/time/sleep.go)
3. [Go 1.23 Release Notes: Timer changes](https://go.dev/doc/go1.23#timer-changes)
4. [Go 1.25 Release Notes: testing/synctest](https://go.dev/doc/go1.25)
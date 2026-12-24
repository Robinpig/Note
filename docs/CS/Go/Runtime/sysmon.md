## Introduction

`sysmon` 是 Go runtime 里唯一一个**不绑定 P、长期运行的监控线程**。调度器自己的 `schedule()` 循环只能在"有 P、有 G 可跑"时推进；而有些系统级职责必须在所有 P 都忙或所有 P 都空闲时仍然有人做：

- 抢占运行超过时间片的 G，避免单个死循环或长计算 G 独占 P；
- 从阻塞 syscall 中收回 P（retake + handoffp），让其他 M 继续跑 Go 代码；
- 在所有 P 都不做网络轮询时兜底调用 netpoll，防止 I/O 就绪事件没人接；
- 跨 P 唤醒 scavenger、周期更新 GOMAXPROCS、触发 time-based GC；
- 检查死锁（`checkdead`）与按需打印调度器跟踪（`schedtrace`）。

本文以 `go1.27.5` 的 `runtime/proc.go` 为准；调度器整体流程见 [GMM](/docs/CS/Go/Runtime/GMM.md)，定时器堆见 [timer](/docs/CS/Go/Runtime/timer.md)，网络轮询见 [netpoller](/docs/CS/Go/Runtime/netpoller.md)。

## Startup: A Dedicated M Without a P

`sysmon` 在 `runtime.main` 启动用户代码之前创建。`haveSysmon` 在 wasm 上为 false，其余架构通过 `newm(sysmon, nil, -1)` 创建一个专用 M：

```go
	if haveSysmon {
		systemstack(func() {
			newm(sysmon, nil, -1)
		})
	}
```

这个 M 的 `mstartfn` 是 `sysmon`，因此它从 `mstart1()` 出来后直接进入 `sysmon()`，不会 `acquirep()`。源码对它的约束写得很直接：

```go
// haveSysmon indicates whether there is sysmon thread support.
//
// No threads on wasm yet, so no sysmon.
const haveSysmon = GOARCH != "wasm"

// Always runs without a P, so write barriers are not allowed.
//
//go:nowritebarrierrec
func sysmon() {
```

由此带来两个推论：

- sysmon 不能分配会触发写屏障的堆对象，也不能调用需要 P 的普通调度路径；它使用的 `notetsleep`、`usleep`、`netpoll(0)`、`retake` 都是特制的 runtime 路径。
- sysmon 的 `sched.nmsys++` 会计入 `checkdead` 的存活线程统计，因此即使所有 G 都睡着，只要 sysmon 还在，runtime 不会误报"all goroutines are asleep"。

## Sleep Strategy

sysmon 每轮循环不是固定 10ms 一次，而是按"最近是否唤醒过别人"自适应退避：

```go
	lastgomaxprocs := int64(0)
	lasttrace := int64(0)
	idle := 0 // how many cycles in succession we had not wokeup somebody
	delay := uint32(0)

	for {
		if idle == 0 { // start with 20us sleep...
			delay = 20
		} else if idle > 50 { // start doubling the sleep after 1ms...
			delay *= 2
		}
		if delay > 10*1000 { // up to 10ms
			delay = 10 * 1000
		}
		usleep(delay)
```

- 刚被唤醒或刚做了事（`idle == 0`）：先睡 20µs，尽快处理紧接着到来的 retake/网络事件。
- 连续空闲超过 50 轮：延迟开始翻倍，上限 10ms。注意前 50 轮是 20µs 一次，所以"超过 1ms 后翻倍"是源码注释里的近似表述。
- 如果 `retake` 抢到 P 或处理了事件，`idle` 归零，回到 20µs 的敏捷模式。

### Deep Sleep When All Ps Are Idle

当没有 P 在跑（`sched.npidle == gomaxprocs`）或 GC 正在等待所有 P 停下（`sched.gcwaiting`）时，sysmon 不必每 20µs 醒一次。它会在 `sched.sysmonnote` 上做一次有上限的深睡：

```go
		now := nanotime()
		if debug.schedtrace <= 0 && (sched.gcwaiting.Load() || sched.npidle.Load() == gomaxprocs) {
			lock(&sched.lock)
			if sched.gcwaiting.Load() || sched.npidle.Load() == gomaxprocs {
				syscallWake := false
				next := timeSleepUntil()
				if next > now {
					sched.sysmonwait.Store(true)
					unlock(&sched.lock)
					// Make wake-up period small enough
					// for the sampling to be correct.
					sleep := forcegcperiod / 2
					if next-now < sleep {
						sleep = next - now
					}
					shouldRelax := sleep >= osRelaxMinNS
					if shouldRelax {
						osRelax(true)
					}
					syscallWake = notetsleep(&sched.sysmonnote, sleep)
					if shouldRelax {
						osRelax(false)
					}
					lock(&sched.lock)
					sched.sysmonwait.Store(false)
					noteclear(&sched.sysmonnote)
				}
				if syscallWake {
					idle = 0
					delay = 20
				}
			}
			unlock(&sched.lock)
		}
```

三个关键点：

- 深睡时长取 `min(下一个定时器到期时间 - now, forcegcperiod/2)`，这样既不会错过定时器，也能按时检查是否需要触发强制 GC（默认 `forcegcperiod = 2min`）。
- 深睡时间足够长（`>= osRelaxMinNS`）时调用 `osRelax(true/false)`，允许平台进入低功耗/低中断状态（例如 Windows 的 timeBeginPeriod 放松）。
- 从 syscall 唤醒（`syscallWake` 为 true）会重置 `idle/delay`，因为刚有 P 从 syscall 返回，很可能马上需要再次 retake；如果只是定时器到期唤醒，则不重置，避免长期睡眠的进程被 sysmon 无谓地频繁唤醒。

## The Monitoring Loop

深睡处理完后，sysmon 在 `sched.sysmonlock` 保护下依次执行以下任务（`runtime/proc.go` 的 `sysmon` 循环连续片段）：

```go
		lock(&sched.sysmonlock)
		// Update now in case we blocked on sysmonnote or spent a long time
		// blocked on schedlock or sysmonlock above.
		now = nanotime()

		// trigger libc interceptors if needed
		if *cgo_yield != nil {
			asmcgocall(*cgo_yield, nil)
		}
		// poll network if not polled for more than 10ms
		lastpoll := sched.lastpoll.Load()
		if netpollinited() && lastpoll != 0 && lastpoll+10*1000*1000 < now {
			sched.lastpoll.CompareAndSwap(lastpoll, now)
			list, delta := netpoll(0) // non-blocking - returns list of goroutines
			if !list.empty() {
				// Need to decrement number of idle locked M's
				// (pretending that one more is running) before injectglist.
				// Otherwise it can lead to the following situation:
				// injectglist grabs all P's but before it starts M's to run the P's,
				// another M returns from syscall, finishes running its G,
				// observes that there is no work to do and no other running M's
				// and reports deadlock.
				incidlelocked(-1)
				injectglist(&list)
				incidlelocked(1)
				netpollAdjustWaiters(delta)
			}
		}
		// Check if we need to update GOMAXPROCS at most once per second.
		if debug.updatemaxprocs != 0 && lastgomaxprocs+1e9 <= now {
			sysmonUpdateGOMAXPROCS()
			lastgomaxprocs = now
		}
		if scavenger.sysmonWake.Load() != 0 {
			// Kick the scavenger awake if someone requested it.
			scavenger.wake()
		}
		// retake P's blocked in syscalls
		// and preempt long running G's
		if retake(now) != 0 {
			idle = 0
		} else {
			idle++
		}
		// check if we need to force a GC
		if t := (gcTrigger{kind: gcTriggerTime, now: now}); t.test() && forcegc.idle.Load() {
			lock(&forcegc.lock)
			forcegc.idle.Store(false)
			var list gList
			list.push(forcegc.g)
			injectglist(&list)
			unlock(&forcegc.lock)
		}
		if debug.schedtrace > 0 && lasttrace+int64(debug.schedtrace)*1000000 <= now {
			lasttrace = now
			schedtrace(debug.scheddetail > 0)
		}
		unlock(&sched.sysmonlock)
```

逐项说明：

| 任务 | 触发条件 / 周期 | 作用 |
| :--- | :--- | :--- |
| `cgo_yield` | 非 nil 时每轮 | 执行 cgo 生成的 yield 回调，让阻塞在 C 侧的线程有机会响应取消/信号 |
| netpoll 兜底 | 距 `sched.lastpoll` 超过 10ms | 所有 P 都忙或都在跑用户代码时的保底网络轮询；正常路径下调度器每轮 `findRunnable` 已经轮询 |
| GOMAXPROCS 自动更新 | 每秒最多一次，且 `debug.updatemaxprocs != 0` | 调用 `sysmonUpdateGOMAXPROCS`；具体 STW 由 helper goroutine 完成，见 [GMM](/docs/CS/Go/Runtime/GMM.md) |
| scavenger 唤醒 | `scavenger.sysmonWake != 0` | 唤醒后台内存归还/回收器（见 [memory](/docs/CS/Go/Runtime/memory.md)） |
| `retake` | 每轮 | 抢占运行超过 10ms 的 G、从 syscall 收回 P（见下节） |
| 强制 GC | `gcTriggerTime.test()` 且 `forcegc.idle` | 默认每 2 分钟触发一次 time-based GC；把 `forcegc.g` 注入运行队列，由它执行 `gcStart` |
| `schedtrace` | 按 `GODEBUG=schedtrace=N` 毫秒 | 输出 `SCHED` 调度器快照，`scheddetail=1` 时含每个 P/M/G 状态 |

`retake(now)` 返回非 0 表示本轮至少抢到了一个 P（预抢占成功也算），sysmon 会把 `idle` 归零，继续以 20µs 的间隔盯着——因为刚触发抢占通常意味着马上要再次安排被抢占的 G。

## retake: Preemption and Syscall Handoff

`retake` 的实现是 sysmon 最复杂的部分。它先锁住 `allpLock` 固定 `allp` 切片，只检查状态为 `_Prunning` 的 P，然后按 `sysmontick` 里记录的上次 `schedtick` / `syscalltick` 判断是否超时。

### Preempt Long-Running G

```go
		// Preempt G if it's running on the same schedtick for
		// too long. This could be from a single long-running
		// goroutine or a sequence of goroutines run via
		// runnext, which share a single schedtick time slice.
		schedt := int64(pp.schedtick)
		if int64(pd.schedtick) != schedt {
			pd.schedtick = uint32(schedt)
			pd.schedwhen = now
		} else if pd.schedwhen+forcePreemptNS <= now {
			preemptone(pp)
			// If pp is in a syscall, preemptone doesn't work.
			// The goroutine nor the thread can respond to a
			// preemption request because they're not in Go code,
			// so we need to take the P ourselves.
			sysretake = true
		}
```

- `schedtick` 在每次 `execute(gp, inheritTime=false)` 时自增，但 `runnext` 继承当前时间片时不递增。因此"同一时间片里通过 runnext 连续跑很多 G"也会被整体算作超时，防止用户态的任务链绕过抢占。
- `forcePreemptNS` 为 10ms。
- 在 syscall 中 `preemptone` 不会生效（没有 Go 代码可打断），此时 `sysretake = true` 让后续走"收回 P"的分支。

### Take Back a P Blocked in Syscall

1.27 的 `retake` 先调用 `setBlockOnExitSyscall(pp)` 尝试"卡住"即将从 `exitsyscall` 返回的线程，然后判断：

- **刚进入 syscall 不到一个 sysmon tick**：先用 `thread.resume()` 放行，不收回 P；
- **没有本地工作、已有空闲/自旋 M，且阻塞不到 10ms**：放行，避免盲目制造线程；
- **否则**：`thread.takeP()` 把 P 拿走，`thread.resume()` 唤醒线程（让它稍后在 `exitsyscall` 发现自己没有 P），再 `handoffp(pp)` 把 P 交给其他 M 继续跑 Go 代码。

这样做的目的是保证 P 不跟着阻塞线程一起停摆，同时又不会为刚发生、马上返回的 syscall 启动大量无谓的新线程。

### Handoff and the 10ms Rule

`handoffp` 会按 `findRunnable` 可能返回工作的条件一致地决定是否 `startm`：只要 P 的本地队列非空、全局队列非空、trace reader 有活、GC 需要 mark worker、没有其他 spinning/idle M、或者这是最后一个可以轮询网络的 P，就会启动新 M 接手。否则把 P 放回 idle 池，并根据 P 上下一个定时器时间调用 `wakeNetPoller` 调整网络轮询的睡眠时长。

具体代码与 G 侧阻塞语义见 [GMM](/docs/CS/Go/Runtime/GMM.md) 的 "Syscall Handoff" 一节。

## Force GC and scavenger Coordination

sysmon 还承担两项"后台生命周期"职责：

- **time-based GC**：`gcTrigger{kind: gcTriggerTime, now: now}.test()` 由 `forcegcperiod`（默认 2 分钟）驱动；条件满足时把 `forcegc.g` 注入全局/本地队列，唤醒后它调用 `gcStart`。注意它只是"发起 GC 触发"，实际 STW 与标记仍走正常 GC 流程，见 [GC](/docs/CS/Go/Runtime/GC.md)。
- **scavenger 唤醒**：当分配路径或 GC 发现需要及时归还空闲页时，会设置 `scavenger.sysmonWake`；sysmon 看到后调用 `scavenger.wake()`，避免所有 P 都在跑用户代码时内存归还停滞。物理内存回收策略见 [memory](/docs/CS/Go/Runtime/memory.md)。

## checkdead and Deadlock Detection

sysmon 启动时先执行一次 `checkdead()`，此后在每轮循环中通过 `sched.nmsys` 与空闲 M 的计数间接参与死锁判断：

```go
func sysmon() {
	lock(&sched.lock)
	sched.nmsys++
	checkdead()
	unlock(&sched.lock)
```

`checkdead` 会检查是否还存在可运行的 G、是否有正在运行的 M、是否有 idle M 或 sysmon 本身之外的系统线程。如果所有 G 都阻塞且没有任何线程可能让它们变为可运行，runtime 会打印所有 goroutine 的栈并 `throw("all goroutines are asleep - deadlock!")`。这也是为什么阻塞在 cgo、syscall 或网络轮询中的 G 不会被误判：它们对应的 M 或 netpoller 仍在检查范围里。

## Observability

- `GODEBUG=schedtrace=1000`：sysmon 每秒输出一行 `SCHED`。输出中包含 `gomaxprocs`、`idleprocs`、`threads`、`spinningthreads`、`needspinning`、`idlethreads`、`runqueue`；配合 `scheddetail=1` 可看到每个 P 的 status/runq/timers 与每个 M 的 curg。
- `GODEBUG=schedtrace` 存在时 sysmon 不做深睡（条件里有 `debug.schedtrace <= 0`），保证按配置周期打印。
- `runtime/metrics` 没有单独暴露 sysmon 运行次数，但 `/sched/latencies:seconds`、`/sched/gomaxprocs:threads`、`/sched/goroutines:goroutines` 可用来间接观察 sysmon 的抢占与 GOMAXPROCS 更新效果。
- 若怀疑 sysmon 卡住，可用 `SIGQUIT` 触发所有 goroutine 栈转储，查找 `runtime.sysmon` 栈帧；正常情况下它应处于 `usleep` / `notetsleep` / `netpoll` 或 `retake` 中。

## Version Notes

| 版本 | sysmon 相关变化 |
| :--- | :--- |
| Go 1.14 | `retake` 开始通过 `preemptone` 触发基于 `SIGURG` 的异步抢占 |
| Go 1.23 | 定时器改为每 P 堆、移除 timerproc，sysmon 不再负责定时器的执行，只通过 `timeSleepUntil` 参与深睡时长计算 |
| Go 1.25 | 新增每秒一次的 `sysmonUpdateGOMAXPROCS`，周期感知容器 cgroup 与 CPU 亲和性变化 |
| Go 1.27 | `retake` 使用 `setBlockOnExitSyscall` 精细阻止线程离开 syscall 后再收 P，降低 syscall 与 handoff 的竞态 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [GMM](/docs/CS/Go/Runtime/GMM.md)
- [timer](/docs/CS/Go/Runtime/timer.md)
- [netpoller](/docs/CS/Go/Runtime/netpoller.md)
- [GC](/docs/CS/Go/Runtime/GC.md)

## References

1. [Go 源码 runtime/proc.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/runtime/proc.go)
2. [Go 源码 runtime/preempt.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/runtime/preempt.go)
3. [Go 调度器设计文档（Design of the Go Scheduler）](https://golang.org/s/go11sched)
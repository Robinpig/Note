## Introduction

> 本文档的 **GMM** 指 Go 运行时的 **GMP 调度模型**（Goroutine / Machine / Processor），**不是** Go Memory Model（内存模型）。内存可见性的 happens-before 规则见 [Go 内存模型](/docs/CS/Go/Concurrency/MemoryModel.md)。

Go 在语言层只暴露 goroutine 与 channel，但真正把成千上万个 goroutine 跑在少量 OS 线程上的，是 runtime 里的调度器。它要解决的核心问题是：**用多少执行上下文（P）、以什么策略把就绪的 goroutine（G）交给内核线程（M）执行，同时让 syscall、channel 阻塞、网络 I/O 与 GC 尽量不拖垮 CPU 利用率。**

本文以 `go1.27.5` 的 `runtime/proc.go`、`runtime/runtime2.go` 与 `runtime/debug.go` 为准，聚焦调度器的算法与流程；G 的状态机、栈模型与创建/退出细节见 [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)，系统监控线程见 [sysmon](/docs/CS/Go/Runtime/sysmon.md)，每 P 的定时器堆见 [timer](/docs/CS/Go/Runtime/timer.md)。

## Three Roles and Their Ownership

- **G（goroutine）**：用户态执行流，保存栈、调度上下文 `gobuf`、当前 `m`、状态与抢占标志。初始栈 2KB，可随调用深度增长；状态机与栈模型归 [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)。
- **M（machine）**：内核线程的运行时抽象，真正被内核调度的实体。M 通过 `m.g0`（调度栈）执行 runtime 代码，通过 `m.curg` 指向当前运行的用户 G；默认线程上限由 `sched.maxmcount = 10000` 控制，可用 `debug.SetMaxThreads` 调整。
- **P（processor）**：执行 Go 代码所需的资源上下文。P 持有本地运行队列 `runq`（长度 256）、`runnext` 快槽、mcache、defer/sudog 缓存、GC 标记缓存与每 P 的定时器堆。**同一时刻一个 P 只绑定一个 M，但 P 与 M 是流动配对**；没有 P 的 M 只能执行调度器、syscall 辅助或 sysmon 这类 runtime 代码。

`runtime2.go` 里 P 的运行队列结构直接定义了这个资源上下文的热路径形态：

```go
// Queue of runnable goroutines. Accessed without lock.
runqhead uint32
runqtail uint32
runq     [256]guintptr
// runnext, if non-nil, is a runnable G that was ready'd by
// the current G and should run next instead of what's in
// runq if there's time remaining in the running G's time
// slice. It will inherit the time left in the current time
// slice. If a set of goroutines is locked in a
// communicate-and-wait pattern, this schedules that set as a
// unit and eliminates the (potentially large) scheduling
// latency that otherwise arises from adding the ready'd
// goroutines to the end of the run queue.
//
// Note that while other P's may atomically CAS this to zero,
// only the owner P can CAS it to a valid G.
runnext guintptr
```

本地 runq 无锁访问是 GMP 相对于早期 GM 模型的核心改进；`runnext` 是当前 G 调 `go` 或唤醒某个 G 时写入的"下一棒"槽位，它继承当前时间片，用来降低通信-等待成对 goroutine 的调度延迟。`runq` 满了之后新 G 会批量转移一部分到全局队列，避免某个 P 独占就绪任务。

## Scheduler Lifecycle

每个 M 通过调度栈 `g0` 进入 `mstart1()`，随后调用 `schedule()` 进入永不返回的调度循环。`schedule()` 的核心路径可以概括为：

1. 检查当前 M 是否持锁、是否绑定 `lockedg`；若绑定则走 `stoplockedm()` / `execute(lockedg)`。
2. 调用 `findRunnable()` 找到可运行的 G；找不到时它会阻塞，直到有新工作或定时器到期。
3. 处理自旋状态（`resetspinning`）、用户调度开关、GC worker 释放等调度后置条件。
4. 调用 `execute(gp, inheritTime)`：设置 `m.curg` / `g.m`，将 G 从 `_Grunnable` 改为 `_Grunning`，推进 `schedtick`，最后 `gogo(&gp.sched)` 切到 G 栈上执行用户代码。
5. 用户代码返回时经 `goexit` → `goexit1` → `goexit0`，把 G 复位为 `_Gdead`、放回 P 的空闲缓存，再回到 `schedule()`。

`execute()` 在 1.27 的源码里还负责两件容易在旧资料中看不到的事：重算 `stackguard0`（让下一次栈检查能感知抢占），以及在支持 DIT（Data Independent Timing）的架构上根据 `g.ditWanted` 切换当前 M 的 DIT 状态：

```go
func execute(gp *g, inheritTime bool) {
	mp := getg().m

	if goroutineProfile.active {
		// Make sure that gp has had its stack written out to the goroutine
		// profile, exactly as it was when the goroutine profiler first stopped
		// the world.
		tryRecordGoroutineProfile(gp, nil, osyield)
	}

	// Assign gp.m before entering _Grunning so running Gs have an M.
	mp.curg = gp
	gp.m = mp
	gp.syncSafePoint = false // Clear the flag, which may have been set by morestack.
	casgstatus(gp, _Grunnable, _Grunning)
	gp.waitsince = 0
	gp.preempt = false
	gp.stackguard0 = gp.stack.lo + stackGuard
	if !inheritTime {
		mp.p.ptr().schedtick++
	}
```

## findRunnable: The Order That Matters

`findRunnable()` 不是简单的"先本地、再全局、再偷"，而是一串有明确优先级的检查。理解它的顺序，才能解释 Go 调度器的公平性、延迟与 GC 配合方式：

1. **GC 等待与安全点**：`sched.gcwaiting` 为真时 `gcstopm()` 让出 P；P 上挂起的 `runSafePointFn` 先执行。
2. **检查本 P 的定时器堆**：调用 `pp.timers.check(0, nil)`，返回 `now` / `pollUntil` 以及是否运行过定时器。到期定时器会把等待的 G 放回队列，所以必须排在取 G 之前。
3. **trace reader 与 GC worker**：trace 正在运行或关闭中时优先调度 trace reader；GC 标记阶段调用 `gcController.findRunnableGCWorker` 优先安排标记 worker，保证 GC 不被用户 G 饿死。
4. **周期性检查全局队列**：当 `pp.schedtick%61 == 0` 且全局队列非空时，先从全局队列取一个 G。这是公平性约束，防止两个 G 通过不断互相 spawn 长期占满本地队列。
5. **finalizer 与 cleanup**：按需唤醒 finalizer G 和 GC cleanup G。
6. **本地 runq**：`runqget(pp)` 取本地 G；本地队列热且无锁，是常态命中路径。
7. **全局 runq**：本地空时从全局队列批量取出约一半到当前 P 的本地队列，返回其中一个。
8. **非阻塞 netpoll**：有等待者、上次轮询未超时且当前没有其他线程在 poll 时，调用 `netpoll(0)` 捞回就绪的 I/O G。
9. **工作窃取**：满足自旋条件时 `becomeSpinning()`，调用 `stealWork(now)` 从其他 P 偷 G、runnext 或定时器。
10. **idle GC worker**：仍无用户 G 时，若 GC 需要且允许 idle mark worker，则调度一个后台标记 worker，而不是直接释放 P。
11. **放回 P 并阻塞**：把 P 放回 idle 池，处理 spinning→non-spinning 的竞态复查（`needspinning` 握手），然后用 `netpoll(delay)` 睡到下一个定时器或 I/O 就绪；没有网络轮询可用时 `stopm()` 休眠。

第 6 到第 8 步的源码顺序如下（`runtime/proc.go` 的 `findRunnable` 连续片段）：

```go
	// local runq
	if gp, inheritTime := runqget(pp); gp != nil {
		return gp, inheritTime, false
	}

	// global runq
	if !sched.runq.empty() {
		lock(&sched.lock)
		gp, q := globrunqgetbatch(int32(len(pp.runq)) / 2)
		unlock(&sched.lock)
		if gp != nil {
			if runqputbatch(pp, &q); !q.empty() {
				throw("Couldn't put Gs into empty local runq")
			}
			return gp, false, false
		}
	}

	// Poll network.
	// This netpoll is only an optimization before we resort to stealing.
	// We can safely skip it if there are no waiters or a thread is blocked
	// in netpoll already. If there is any kind of logical race with that
	// blocked thread (e.g. it has already returned from netpoll, but does
	// not set lastpoll yet), this thread will do blocking netpoll below
	// anyway.
	// We only poll from one thread at a time to avoid kernel contention
	// on machines with many cores.
	if netpollinited() && netpollAnyWaiters() && sched.lastpoll.Load() != 0 && sched.pollingNet.Swap(1) == 0 {
		list, delta := netpoll(0)
		sched.pollingNet.Store(0)
		if !list.empty() { // non-blocking
			gp := list.pop()
			injectglist(&list)
			netpollAdjustWaiters(delta)
			trace := traceAcquire()
			casgstatus(gp, _Gwaiting, _Grunnable)
			if trace.ok() {
				trace.GoUnpark(gp, 0)
				traceRelease(trace)
			}
			return gp, false, false
		}
	}
```

几个常被忽略的细节：

- `findRunnable` 每次循环都会先跑 `pp.timers.check`；定时器不是由独立 timer 线程触发，而是由调度器在网络轮询返回、或 P 调度下一轮时"顺手"运行。
- `netpoll(0)` 只是优化；真正空转时线程会以 `pollUntil`（最近定时器时间）为上限进入阻塞 `netpoll(delay)`，因此一个空闲的 Go 进程不需要轮询唤醒。
- `tryWakeP` 表示找到的是 GC worker / trace reader 这类非普通 G，`schedule()` 会额外 `wakep()` 唤醒一个 P，避免普通任务被后台工作挤占。

## Work Stealing and Spinning

当 P 自己队列为空、全局队列为空、netpoll 也没有就绪 G 时，它会尝试从别的 P 偷工作。`stealWork` 的关键约束是：

- **随机化遍历所有 P**：用 `stealOrder.start(cheaprand())` 生成一个随机的 P 遍历顺序，避免固定从 0 号 P 开始造成热点。
- **最多 4 轮尝试**：前几轮偷普通 runq；最后一轮才检查其他 P 的定时器与 `runnext`。这是为了先拿批量任务，最后才碰局部性最强的"下一棒"槽位。
- **一次偷一半**：`runqsteal` 从目标 P 的 runq 尾部取走约一半 G，而不是一次偷光，既分摊负载，也让原 P 保留工作。
- **自旋数上限**：只有满足 `2*nmspinning < gomaxprocs - npidle` 时，M 才被允许进入 spinning 状态去偷工作。防止 `GOMAXPROCS` 远大于实际并行度时大量线程空转烧 CPU。
- **spinning→non-spinning 的竞态复查**：一个正在找工作的 M 准备放弃自旋并释放 P 时，必须先减少 `nmspinning`，再重新检查全局队列、其他 P 的队列、idle GC 与定时器（源码注释称为 "Delicate dance"）。否则可能出现"提交者刚把 G 放进队列，找工作者恰好判定没活并睡下"的丢失唤醒。`sched.needspinning` 用来让其他准备释放 P 的 M 代劳成为自旋线程。
- **定时器窃取**：`stealWork` 会顺带检查其他 P 的定时器堆，如果别的 P 有更早到期的计时器，就把它纳入 `pollUntil` 并 `wakeNetPoller`。这保证空闲 P 不会因为定时器挂在别的 P 上而睡过头。

## Syscall Handoff and Locked G

阻塞在 syscall 中的 M 无法执行 Go 代码，但 P 不能跟着停摆。Go 的处理路径是：

1. 进入 syscall 前，G 从 `_Grunning` 转为 `_Gsyscall`，P 的状态转为 `_Psyscall`；此时 P 仍记录在原 M 上，但 syscall 期间可以被 sysmon 接管。
2. sysmon 的 `retake(now)` 扫描所有 P：如果 P 仍处于 `_Psyscall`，且满足"有本地工作 / 有自旋或空闲 M / 已经阻塞超过 10ms"之一，sysmon 通过 `setBlockOnExitSyscall` 阻止该线程自行从 `exitsyscall` 返回，随后 `handoffp(pp)` 把 P 交给其他线程继续跑 Go 代码。
3. 原 M 的 syscall 返回后走 `exitsyscall`：能拿回原来的 P 就直接恢复执行，否则尝试从全局空闲池取一个 P，取不到就把 G 放回全局队列并休眠。

`handoffp` 的判决顺序决定了"是否值得为这个 P 启动一个新 M"：

```go
func handoffp(pp *p) {
	// handoffp must start an M in any situation where
	// findRunnable would return a G to run on pp.

	// if it has local work, start it straight away
	if !runqempty(pp) || !sched.runq.empty() {
		startm(pp, false, false)
		return
	}
	// if there's trace work to do, start it straight away
	if (traceEnabled() || traceShuttingDown()) && traceReaderAvailable() != nil {
		startm(pp, false, false)
		return
	}
	// if it has GC work, start it straight away
	if gcBlackenEnabled != 0 && gcShouldScheduleWorker(pp) {
		startm(pp, false, false)
		return
	}
```

注意两类阻塞的区别：

- **网络 I/O**：G 在 `netpoll` 注册 fd 后进入 `_Gwaiting`，M 不被阻塞，不触发 syscall handoff。这是 Go 高并发网络服务的关键前提。
- **cgo 调用**：cgo 使用 M 的 `g0` 栈执行 C 代码，`m.incgo` 为真时 `schedule()` 会直接 `throw("schedule: in cgo")` 禁止调度；cgo 调用期间通常会把 P 交给其他 M，细节见 [CGO](/docs/CS/Go/Toolchain/CGO.md)。

`runtime.LockOSThread` 会建立 `g.lockedm` 与 `m.lockedg` 的双向绑定：调度到该 G 时 `schedule()` 调 `stoplockedm()` 把 P 交给绑定的 M，再由 `startlockedm()` / `execute(lockedg)` 恢复。它只保证 G 固定在同一个 M 上，并不保证该 M 永远独占一个 P。

## Preemption

Go 的抢占分为三个层次，1.27 的 `runtime/preempt.go` 把它们统称为 safe-point：

| 类型 | 触发位置 | 机制 |
| :--- | :--- | :--- |
| 阻塞安全点 | G 主动让出、阻塞、进入 syscall | 本来就是调度点，G 状态变为 `_Gwaiting` / `_Gsyscall` |
| 同步安全点 | 函数序言检查 `stackguard0` | `preemptone` 把 `gp.stackguard0` 写成 `stackPreempt`，下一次栈检查失败后进入抢占处理 |
| 异步安全点 | 任意用户指令 | 向目标 M 发 `SIGURG`，信号处理器检查 G 是否在可安全扫描的位置，修改上下文跳到 `asyncPreempt` 保存全部寄存器后进入调度 |

`retake(now)` 用 `forcePreemptNS`（10ms）判断运行过久：

```go
// forcePreemptNS is the time slice given to a G before it is
// preempted.
const forcePreemptNS = 10 * 1000 * 1000 // 10ms
```

当某个 P 的 `schedtick` 在 sysmon 两次观察之间没有变化，且距 `schedwhen` 已超过 10ms，`retake` 调用 `preemptone(pp)`。如果 P 上的 G 处于 `_Gsyscall`，`preemptone` 返回 false，转而走 syscall 的 retake 路径把 P 抢走。`preemptone` 的实现同时设置同步抢占标记与（支持时）异步抢占信号：

```go
func preemptone(pp *p) bool {
	mp := pp.m.ptr()
	if mp == nil || mp == getg().m {
		return false
	}
	gp := mp.curg
	if gp == nil || gp == mp.g0 {
		return false
	}
	if readgstatus(gp)&^_Gscan == _Gsyscall {
		// Don't bother trying to preempt a goroutine in a syscall.
		return false
	}

	gp.preempt = true

	// Every call in a goroutine checks for stack overflow by
	// comparing the current stack pointer to gp->stackguard0.
	// Setting gp->stackguard0 to StackPreempt folds
	// preemption into the normal stack overflow check.
	gp.stackguard0 = stackPreempt

	// Request an async preemption of this P.
	if preemptMSupported && debug.asyncpreemptoff == 0 {
		pp.preempt = true
		preemptM(mp)
	}

	return true
}
```

几个边界：

- `runnext` 链上的多个 G 共享同一个 `schedtick` 时间片，因此一个长循环即使不断通过 `runnext` 切换 G，也会被 `retake` 一起抢占。
- 用户可以通过 `GODEBUG=asyncpreemptoff=1` 关闭异步抢占；这是排障时的逃生门，不是常规配置。
- GC 的 STW 也通过抢占让运行中的 M 到达安全点；此时 G 被放回 `runnext` 以便 STW 结束后快速恢复（`goschedImpl` 中可见）。

## GOMAXPROCS

P 的初始化数量由 `GOMAXPROCS` 决定。1.27 的默认值不是简单的 `NumCPU`，而是按以下顺序计算：

1. 如果环境变量 `GOMAXPROCS` 是正整数，采用它，并标记 `sched.customGOMAXPROCS = true`（此后关闭自动更新）。
2. 否则执行 `defaultGOMAXPROCS(numCPUStartup)`：取以下三者的最小值——逻辑 CPU 数、进程 CPU 亲和性掩码对应的 CPU 数、Linux cgroup 的平均 CPU 吞吐上限（`quota/period`，向上取整，且不小于 2，除非 CPU 数本身小于 2）。
3. `schedinit()` 里把结果交给 `procresize(procs)` 创建 P。

`cgroup_linux.go` 的默认值计算是 1.25 之后容器部署最容易踩坑的地方：

```go
func defaultGOMAXPROCS(ncpu int32) int32 {
	// GOMAXPROCS is the minimum of:
	//
	// 1. Total number of logical CPUs available from sched_getaffinity.
	//
	// 2. The average CPU cgroup throughput limit (average throughput =
	// quota/period). A limit less than 2 is rounded up to 2, and any
	// fractional component is rounded up.
	//
	// TODO: add rationale.

	procs := ncpu
	if procs <= 0 {
		procs = getCPUCount()
	}
	if !cgroupOK {
		// No cgroup, or disabled by debug.containermaxprocs.
		return procs
	}

	return adjustCgroupGOMAXPROCS(procs, cgroupCPU)
}
```

`schedinit()` 中的环境变量与默认值分支：

```go
	lock(&sched.lock)
	sched.lastpoll.Store(nanotime())
	var procs int32
	if n, err := strconv.ParseInt(gogetenv("GOMAXPROCS"), 10, 32); err == nil && n > 0 {
		procs = int32(n)
		sched.customGOMAXPROCS = true
	} else {
		// Use numCPUStartup for initial GOMAXPROCS for two reasons:
		//
		// 1. We just computed it in osinit, recomputing is (minorly) wasteful.
		//
		// 2. More importantly, if debug.containermaxprocs == 0 &&
		//    debug.updatemaxprocs == 0, we want to guarantee that
		//    runtime.GOMAXPROCS(0) always equals runtime.NumCPU (which is
		//    just numCPUStartup).
		procs = defaultGOMAXPROCS(numCPUStartup)
	}
	if procresize(procs) != nil {
		throw("unknown runnable goroutine during bootstrap")
	}
	unlock(&sched.lock)
```

### Automatic Updates

1.25 起，runtime 会周期性重新计算默认 GOMAXPROCS，并感知 CPU 亲和性变化与 cgroup 配额变化。实现链路为：

- `sysmon()` 每秒最多触发一次 `sysmonUpdateGOMAXPROCS()`；
- `sysmonUpdateGOMAXPROCS()` 在不持有 `sched.lock` 的情况下调用 `defaultGOMAXPROCS(0)` 读取系统状态；若值与当前 `gomaxprocs` 不同，就把新值写入 `updateMaxProcsG` 并唤醒 `updateMaxProcsGoroutine`；
- helper goroutine 通过 `stopTheWorldGC(stwGOMAXPROCS)` 在 STW 下修改 `newprocs`，由 `startTheWorld` 生效。

```go
func sysmonUpdateGOMAXPROCS() {
	// Synchronize with GOMAXPROCS. See comment on computeMaxProcsLock.
	lock(&computeMaxProcsLock)

	// No update if GOMAXPROCS was set manually.
	lock(&sched.lock)
	custom := sched.customGOMAXPROCS
	curr := gomaxprocs
	unlock(&sched.lock)
	if custom {
		unlock(&computeMaxProcsLock)
		return
	}

	// Don't hold sched.lock while we read the filesystem.
	procs := defaultGOMAXPROCS(0)
	unlock(&computeMaxProcsLock)
	if procs == curr {
		// Nothing to do.
		return
	}

	// Sysmon can't directly stop the world. Run the helper to do so on our
	// behalf. If updateGOMAXPROCS.idle is false, then a previous update is
	// still pending.
	if updateMaxProcsG.idle.Load() {
		lock(&updateMaxProcsG.lock)
		updateMaxProcsG.procs = procs
		updateMaxProcsG.idle.Store(false)
		var list gList
		list.push(updateMaxProcsG.g)
		injectglist(&list)
		unlock(&updateMaxProcsG.lock)
	}
}
```

三条使用边界：

- 调用 `runtime.GOMAXPROCS(n)` 或设置环境变量 `GOMAXPROCS` 后，自动更新被永久关闭；想恢复默认与自动更新，调用 `runtime.SetDefaultGOMAXPROCS()`。
- `GODEBUG=containermaxprocs=0` 让默认值退回 `runtime.NumCPU`；`GODEBUG=updatemaxprocs=0` 关闭周期更新。两者对语言版本 1.24 及以下仍是默认关闭，对 1.25 及以上默认开启。
- `GOMAXPROCS` 限制的是**同时执行 Go 代码的 P 数**，不是 M 的上限，也不是 goroutine 数上限。阻塞在 syscall 的 M 可以远超 P；依赖大量阻塞 syscall 的服务仍需要关注线程数。

## Scheduling Metrics and Debugging

- `GODEBUG=schedtrace=1000`：每秒向 stderr 打印一行 `SCHED`，包含 `gomaxprocs`、`idleprocs`、`threads`、`spinningthreads`、`runqueue`；加 `scheddetail=1` 会打印每个 P、M、G 的状态。
- `runtime/metrics`：`/sched/gomaxprocs:threads`、`/sched/latencies:seconds`（G 从就绪到开始运行的调度延迟分布）、`/sched/goroutines:goroutines`。
- `runtime/trace`：提供 goroutine 何时被抢占、何时 park、在哪个 P 上运行的完整时间线；分析调度延迟时先看 trace 里的 `GoPreempt` / `GoPark` / `GoUnpark` 事件。
- `GODEBUG=asyncpreemptoff=1`：定位到异步抢占本身引发的问题时临时关闭；关闭后长循环可能只在函数调用边界被抢占，尾延迟会变差。

## Common Misunderstandings

1. **"P 会一直绑定在某个 CPU 核上"**：不会。P 是逻辑资源上下文，M 才是内核线程；P 可以 migrate 到不同 M，M 也由 OS 调度到不同核。Go runtime 不做 NUMA 绑定。
2. **"GOMAXPROCS 就是线程数"**：不是。M 按需创建，阻塞在 syscall 或 cgo 的 M 不计入 Go 代码并行度；`GOMAXPROCS=1` 时程序仍可能创建很多 M。
3. **"本地队列满了会丢任务/死锁"**：`runqput` 会在本地满时把一半 G 批量转移到全局队列，`schedule` 的 61 次周期检查与 `stealWork` 负责重新分摊。
4. **"`runtime.Gosched()` 会让当前 G 睡一段时间"**：它只是把当前 G 放回队列并让出当前调度机会，不保证优先级或睡眠时长。
5. **"容器里设置 CPU limit 就一定限制住了 Go 的并行度"**：1.25+ 才会默认按 cgroup quota 调整 GOMAXPROCS；旧版本或 `GODEBUG=containermaxprocs=0` 仍按逻辑核数；并且 runtime 只读平均吞吐 `quota/period`，不读取 `cpu.weight` 或 `cpuset` 之外的调度语义。
6. **"G 一旦开始运行就会跑完自己的时间片"**：同步安全点只在函数调用/栈检查处生效，1.14+ 的异步抢占靠 `SIGURG` 打断长循环，但需要架构支持且不能被 `asyncpreemptoff` 关闭。

## Version Notes

| 版本 | 调度相关变化 |
| :--- | :--- |
| Go 1.14 | 引入基于信号的异步抢占；`stackguard0 = stackPreempt` 的同步抢占与 `SIGURG` 的异步抢占并存 |
| Go 1.25 | 容器感知的默认 `GOMAXPROCS` 与周期自动更新；新增 `runtime.SetDefaultGOMAXPROCS()` |
| Go 1.27 | `execute()` 按 G 的 `ditWanted` 切换 DIT；`findRunnable` 保留 runq 批次转移、`needspinning` 握手与 trace reader 优先路径 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [Goroutine](/docs/CS/Go/Concurrency/Goroutine.md)
- [sysmon](/docs/CS/Go/Runtime/sysmon.md)
- [timer](/docs/CS/Go/Runtime/timer.md)
- [netpoller](/docs/CS/Go/Runtime/netpoller.md)

## References

1. [Go 源码 runtime/proc.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/runtime/proc.go)
2. [Go 源码 runtime/runtime2.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/runtime/runtime2.go)
3. [Go 源码 runtime/debug.go（go1.27.5）](https://github.com/golang/go/blob/go1.27.5/src/runtime/debug.go)
4. [Go 调度器设计文档（Design of the Go Scheduler）](https://golang.org/s/go11sched)
5. [Proposal: container-aware GOMAXPROCS](https://go.dev/issue/73193)
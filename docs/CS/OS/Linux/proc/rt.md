## Introduction

版本基线 **v7.2.7**。

实时调度类（`rt_sched_class`，`kernel/sched/rt.c`）承载 `SCHED_FIFO` 与 `SCHED_RR` 两种 POSIX 实时策略：它们按**固定优先级**抢占一切普通（fair/idle）任务，只要有一个可运行的实时任务，普通任务在同一个 CPU 上就没有机会运行。这带来两个直接推论：

1. **实时任务必须自己「守规矩」**：不能死循环占满 CPU，否则会饿死系统的看门狗、日志、ssh，于是内核用 **RT throttling** 每周期强制收回 ~5% 的 CPU 给普通任务兜底；
2. **实时性 ≠ 只有调度器**：中断/软中断优先级高于任何用户 RT 任务，锁竞争、缺页、内存分配、CPU 省电状态、缓存/迁移都会贡献延迟尾部，所以评估时要看端到端延迟分布而不是 `chrt` 的静态优先级。

[`sched_rt_entity`](/docs/CS/OS/Linux/proc/process.md?id=task-struct) 是 `task_struct` 与 `rq` 之间的媒介：任务通过它挂进 `rt_rq` 的优先级数组，开启 `CONFIG_RT_GROUP_SCHED` 时多个实体还能嵌套成树，把 cgroup 层的实时带宽限额映射到调度路径。

<div style="text-align: center;">

![实时调度：rt_rq 优先级数组、节流与 push/pull](../img/linux-rt.svg)

</div>

<p style="text-align: center;">图 1. 实时调度：rt_rq 优先级数组、节流与 push/pull：左列是 SCHED_FIFO/RR 与优先级映射，中列是 sched_rt_entity/rt_rq 的优先级数组与 push-pull，右列是 RT throttling 与组带宽；底部是优先级反转、观测与系统级实时性要点。</p>

## Real-time Policies

实时调度类覆盖 `SCHED_FIFO` 与 `SCHED_RR`（外加 `SCHED_DEADLINE`，它属于独立的 `dl_sched_class`，见 [sche 的 DL 小节](/docs/CS/OS/Linux/proc/sche.md?id=dl)）：

- **SCHED_FIFO**：没有时间片概念，同优先级先进先出，一直运行到阻塞、主动让出（`sched_yield`）或被更高优先级抢占；同优先级任务如果前一个不让出，后一个就永远等。
- **SCHED_RR**：同优先级按时间片轮转，默认 100ms（`sched_rr_timeslice`，可通过 `/proc/sys/kernel/sched_rr_timeslice_ms` 调整），片用尽后排到同优先级队尾；不同优先级之间仍是抢占语义，没有"时间片用完再说"。
- 无论哪种策略，只要存在可运行的实时任务，它就绝对先于 fair/idle 类运行；fair 类内部按 [EEVDF](/docs/CS/OS/Linux/proc/fair.md) 分配时间。

如何设置（需要权限，先给进程加 `CAP_SYS_NICE` 或调 `RLIMIT_RTPRIO`）：

```shell
chrt -f 80 ./realtime-app     # SCHED_FIFO，优先级 80
chrt -r 50 -p 1234            # 把 pid 1234 改为 SCHED_RR，优先级 50
chrt -p 1234                  # 查看调度策略与 RT 优先级
chrt -d --sched-runtime 500000 --sched-deadline 2000000 ...  # SCHED_DEADLINE
```

`sched_setscheduler()`/`sched_setattr()` 是系统调用入口；容器里默认 `CAP_SYS_NICE` 被 seccomp/capability 丢弃，实时程序在容器内常起不来，这是 Kubernetes 上部署 RT 负载的第一道坎。

## Realtime Priority

实时优先级 `rt_priority` 取值 1~99（`chrt -f 99 pid`），内核换算为 `prio` 0~98（数值越小优先级越高）；普通任务的 nice 映射到 100~139。每个 CPU 的 `rt_rq` 内部用 `rt_prio_array` 组织：

- `queue[]`：按优先级分成的链表数组，可运行任务挂进自己优先级对应的链表；
- `bitmap[]`：每个有任务的优先级占一位；
- 调度时用 `sched_find_first_bit()` 在位图里找最低位=最高优先级队列，再取链首任务，查找 O(1)——这正是从 O(1) 调度器继承下来的数据结构。

`sched_rt_entity` 里还记录 `time_slice`、`nr_cpus_allowed`、`run_list`、`pushable` 等；RTA 情形下 `task_struct` 的 `rt` 字段嵌入一个实体，cgroup RT 分组时实体挂在层级树中，入队/出队沿树向上传播到各层 `rt_rq`，每层都可能触发带宽检查或负载均衡。

## Runqueue Operations and Push/Pull

关键路径：

- **入队 `enqueue_task_rt()`**：沿 `sched_rt_entity` 链把任务挂入每层 `rt_rq` 对应优先级的 `queue[i]` 并置位 `bitmap`，更新 `rt_nr_running`，设置 `overloaded` 等标记；首次入队可能触发向空闲 CPU 的 **push**；
- **出队 `dequeue_task_rt()`**：从链表摘除，优先级队列空了就清位图；`dequeue_top_rt_rq()` 维护当前有效的 rt_rq 视图；
- **选择 `pick_next_task_rt()`**：找最高优先级队列的队首（`_pick_next_task_rt()`），把它从 `queue` 取出交给运行（实际是 `pick_next_rt_entity()` + 重填）；
- **负载均衡与 push/pull**：实时调度类有自己的均衡逻辑。当一个 CPU 上 RT 任务过多或某 CPU 空闲时，`push_rt_tasks()` / `pull_rt_task()` 检查可迁移（`pushable` 且切 CPU/亲和性允许）的任务，通过 `push_cpu_stop` 迁移到其它 CPU。因为 RT 优先级固定，均衡不是按负载权重，而是看"最高优先级任务在哪些 CPU 上是否有一致视图"——避免出现低优先级任务在 CPU0 运行、而更高优先级任务在 CPU1 排队的情况。

> 与 fair 类不同，RT 任务不累计 `vruntime`，也不受 `sched_latency_nr` 影响；`task_tick_rt` 只负责 RR 的时间片和看门狗检查，其余时间几乎"零开销地一直跑"。

## Tick and Time Slice

`task_tick_rt()` 在时钟中断里被调度器调用（`update_curr_rt` 统计执行时间与带宽，`watchdog` 检查 RT 任务是否饿死时钟中断/看门狗）：

```c
static void task_tick_rt(struct rq *rq, struct task_struct *p, int queued)
{
	struct sched_rt_entity *rt_se = &p->rt;

	update_curr_rt(rq);
	update_rt_rq_load_avg(rq_clock_pelt(rq), rq, 1);

	watchdog(rq, p);

	/*
	 * RR tasks need a special form of time-slice management.
	 * FIFO tasks have no timeslices.
	 */
	if (p->policy != SCHED_RR)
		return;

	if (--p->rt.time_slice)
		return;

	p->rt.time_slice = sched_rr_timeslice;

	/*
	 * Requeue to the end of queue if we (and all of our ancestors) are not
	 * the only element on the queue
	 */
	for_each_sched_rt_entity(rt_se) {
		if (rt_se->run_list.prev != rt_se->run_list.next) {
			requeue_task_rt(rq, p, 0);
			resched_curr(rq);
			return;
		}
	}
}
```

读法：**FIFO 直接返回**（没有时间片概念）；RR 递减 `time_slice`，减到 0 时先重置为全局 `sched_rr_timeslice`，然后沿调度实体树检查——只有队列里还有别的实体时，才会把它重新入队到同优先级尾部并触发重调度（如果同优先级只剩自己，轮转没有意义）。`watchdog()` 是 RT 的"饿死检测"：如果一个 RT 任务长时间不让出、导致这个 CPU 上的时钟/看门狗无法推进，会打印告警并可能触发 `RT throttling`，这是现场定位"系统卡死"最直接的证据。

## RT Throttling and Bandwidth

实时任务无限运行会把整个系统拖死（包括看门狗、ssh、日志刷盘），因此内核默认限制实时任务每 `sched_rt_period_us`（1s）内最多运行 `sched_rt_runtime_us`（950ms），即 95% 的 CPU 时间；剩余 5% 留给普通任务。耗尽后 `sched_rt_runtime_exceeded()` 将 `rt_rq` 打上 throttle 并 `resched_curr()`，下个周期由 `do_start_rt_bandwidth()` 启动的定时器补充带宽。

```c
static void update_curr_rt(struct rq *rq)
{
	struct task_struct *donor = rq->donor;
	s64 delta_exec;

	if (donor->sched_class != &rt_sched_class)
		return;

	delta_exec = update_curr_common(rq);
	if (unlikely(delta_exec <= 0))
		return;

#ifdef CONFIG_RT_GROUP_SCHED
	struct sched_rt_entity *rt_se = &donor->rt;

	if (!rt_bandwidth_enabled())
		return;

	for_each_sched_rt_entity(rt_se) {
		struct rt_rq *rt_rq = rt_rq_of_se(rt_se);
		int exceeded;

		if (sched_rt_runtime(rt_rq) != RUNTIME_INF) {
			raw_spin_lock(&rt_rq->rt_runtime_lock);
			rt_rq->rt_time += delta_exec;
			exceeded = sched_rt_runtime_exceeded(rt_rq);
			if (exceeded)
				resched_curr(rq);
			raw_spin_unlock(&rt_rq->rt_runtime_lock);
			if (exceeded)
				do_start_rt_bandwidth(sched_rt_bandwidth(rt_rq));
		}
	}
#endif
}
```

要点：

- `update_curr_rt()` 取 `rq->donor`（7.x 中当前"贡献运行时间"的任务，延迟/代理执行场景下不一定是 `curr`）计算本段运行时长 `delta_exec`，更新负载均值（`update_rt_rq_load_avg`）与 PELT 时钟；
- 带宽计量：全局根带宽在 `sched_rt_bandwidth`（`root_task_group`）里，`CONFIG_RT_GROUP_SCHED` 打开时每个 cgroup 递归父链上的 `rt_rq` 都单独计量 `rt_time`，任何一层超额都会触发 throttle——这就是"单个容器里的 RT 任务不能吃满整机"的实现；
- 关闭 throttling：`sysctl -w kernel.sched_rt_runtime_us=-1`，把 runtime 设成 `RUNTIME_INF`，**极其危险**：一个 `while(1)` 的 SCHED_FIFO 99 任务足以让机器失去响应（除非有看门狗/优先级更低的中断仍能跑）。生产环境若确实需要更多 RT 时间，宁可调成 990ms/1s 并留出系统余量，也不建议设 -1；
- 组调度接口：cgroup v2 的 `cpu.rt.max`（旧版 `cpu.rt_runtime_us`/`cpu.rt_period_us`），支持给容器单独设置实时带宽；容器 runtime（如 containerd）可通过 `cpu.rt_runtime_us` 配置转交。

## Priority Inversion and rtmutex

固定优先级调度最经典的病是**优先级反转**：低优先级 L 持有锁，高优先级 H 等这把锁而阻塞，中优先级 M 抢占了 L，于是 H 实际上被 M 无限期拖延——在实时系统里这是致命的。

内核的解法是 `rtmutex`（`kernel/locking/rtmutex.c`）的**优先级继承**：当 H 阻塞在 rtmutex 上时，把锁的持有者 L 的优先级临时提升到 H 的优先级，让 L 尽快运行释放锁；解锁后恢复。要点：

- 普通内核 `mutex` 在未开 `CONFIG_PREEMPT_RT` 时**不做**优先级继承（`rtmutex` 是独立实现，供 `rt_mutex` 使用，并由 futex PI 调用）；只有在 SCHED_FIFO/RR 任务参与时，`rt_mutex` 才真正做 PI 链提升（`rt_mutex_adjust_prio_chain`）；
- 用户态通过 PI futex（`PTHREAD_PRIO_INHERIT`，`futex_wait` 的 `FUTEX_LOCK_PI`）使用，glibc 的 `PTHREAD_PRIO_INHERIT` mutex 即落到它；
- `PREEMPT_RT` 补丁把内核绝大多数 `spinlock_t`/`mutex` 转成可抢占的 rtmutex 语义，`local_lock` 变成每 CPU 的 spinlock，这样高优先级任务延迟不再被内核长临界区卡住；此时**内核内部同步也获得优先级继承**；
- 应用层还要注意"锁外排队"：优先级继承只解决持锁者被抢占，如果 H 在等待队列里排在低优先级任务后面（非 PI 的 FIFO 等待队列），依然会被阻塞——所以要么全部用 PI 锁，要么使用实时友好的队列/协议（如带优先级队列的信号量）。

## SCHED_DEADLINE in Contrast

`SCHED_DEADLINE`（EDF + CBS 服务器）与 RT 类的差异值得记住，避免"实时就是 FIFO"的误解：

| 维度 | SCHED_FIFO / RR | SCHED_DEADLINE |
| :-- | :-- | :-- |
| 优先级来源 | 静态 `rt_priority` 1~99 | 动态最早截止期 `deadline` 最小者 |
| 准入控制 | 无（靠 throttling 兜底） | 有：`dl_runtime`/`dl_period`/`dl_deadline` 必须满足带宽约束 `< capacity`，否则 `EBUSY` |
| 饥饿风险 | 高优先级持续运行会饿死低优先级 | CBS 每周期给固定预算，天然隔离 |
| 适用 | 周期性/事件驱动的小段关键处理 | 有周期与最坏执行时间(C)的硬实时任务 |
| 设置 | `chrt -f/-r` | `chrt -d --sched-runtime ...` |

Deadline 任务仍然优先于 fair，但其内部按 deadline 排期，且不能通过调优先级"插队"；它属于 `dl_sched_class`，`sched_setscheduler` 的准入检查会直接拒绝不可行的配置。

## Tuning and Debugging

- **观察调度类别与优先级**：`chrt -p <pid>`、`ps -eLo pid,tid,cls,rtprio,pri,comm`（`cls` 显示 `FF`/`RR`/`TS`/`DL`）、`/proc/<pid>/sched` 里的 `rt_priority` 与 `nr_switches`；
- **看 rt_rq 状态**：`/proc/sched_debug` 的 `rt_rq` 段（`rt_nr_running`、`rt_throttled`、`rt_time`、`rt_runtime`）与 `cpu#` 的 `nr_running`；
- **追踪延迟**：`perf sched` / `trace-cmd` 看 `sched_switch`；`bpftrace` 统计 `rt` 任务被抢占/唤醒延迟；`cyclictest`（rt-tests 包）测最大定时器抖动，是评估实时性的标准工具；
- **dmesg 关键词**：`sched: RT throttling activated`（触发了 95% 节流）、`watchdog: BUG: soft lockup`、`rcu: INFO: rcu_preempt detected stalls`——RT 死循环往往先表现为这些；
- **系统级优化**：`isolcpus=`/`nohz_full=` 隔离核并 `taskset` 绑核、`irqbalance` 或 `smp_affinity` 把中断移出实时核、关闭深度 C-states（`cpuidle`）、使用 `transparent_hugepage=madvise` 或预分配内存避免缺页、`mlockall` 锁内存；
- **优先级规划**：中断（hardirq）＞ 软中断/ksoftirqd ＞ 用户 RT 任务 ＞ fair。不要给业务线程无脑 99，给它留出与中断交互的层级，必要时用 `rt_priority` 分层（例如关键采集 90、日志转发 50）。

## Common Pitfalls

| 症状 | 常见根因 | 处置 |
| :-- | :-- | :-- |
| 实时任务起不来，`chrt` 报 `Operation not permitted` | 缺 `CAP_SYS_NICE` 或 `RLIMIT_RTPRIO=0` | 授予 capability 或调 `ulimit -r`；容器里检查 capability/seccomp |
| 系统周期性卡顿 1s 一次 | RT 任务超出 95% 被 throttle，每周期暂停 50ms | 检查 `/proc/sched_debug` 的 `rt_throttled`，削减 RT 任务运行时间或调带宽 |
| 高优任务延迟抖动大 | 中断/软中断在实时核上、缺页/内存分配、锁优先级反转 | 中断绑核/隔离核、`mlockall`、PI mutex、开 PREEMPT_RT |
| 低优持锁导致高优卡住 | 用了非 PI 的 mutex/futex | 换 `PTHREAD_PRIO_INHERIT` 的 PI 锁或 `FUTEX_LOCK_PI` |
| 机器完全锁死无日志 | RT 死循环且关闭了 throttling 或 watchdog 失效 | 恢复 `kernel.sched_rt_runtime_us` 默认值；避免 -1；看 watchdog/NMI 日志 |
| 同优先级任务饿死 | 用的是 SCHED_FIFO 且前一个不让出 | 改 SCHED_RR 或手动 `sched_yield`/事件驱动阻塞 |
| 容器内 RT 组调度不生效 | 未启用 `CONFIG_RT_GROUP_SCHED` 或 cgroup 接口未配置 | 检查 `/sys/fs/cgroup/cpu.rt.max` 与内核配置 |

## Links

- [sched](/docs/CS/OS/Linux/proc/sche.md)
- [fair](/docs/CS/OS/Linux/proc/fair.md)
- [mutex（rt_mutex 与优先级继承）](/docs/CS/OS/Linux/Lock/mutex.md?id=rt_mutex-and-priority-inheritance)
- [futex](/docs/CS/OS/Linux/Lock/futex.md)
- [Scheduling 理论](/docs/CS/OS/scheduling.md)
- [Processes 知识地图](/docs/CS/OS/Linux/proc/README.md)

## References

1. Linux 7.2.7 source: `kernel/sched/rt.c`、`kernel/sched/core.c`、`kernel/locking/rtmutex.c`
2. [Kernel documentation: RT-group scheduling](https://docs.kernel.org/scheduler/sched-rt-group.html)
3. [Kernel documentation: SCHED_DEADLINE](https://docs.kernel.org/scheduler/sched-deadline.html)
4. [LWN — Real-time throttling](https://lwn.net/Articles/438451/)
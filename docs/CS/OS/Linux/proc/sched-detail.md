## Introduction

[proc/sche.md](/docs/CS/OS/Linux/proc/sche.md) 讲调度器的主线：进程状态、优先级、CFS/EEVDF 与上下文切换。本页往下挖四层细节：**PELT 怎么算负载**、**EEVDF 怎么选下一个任务**、**load balance 怎么跨 CPU 搬任务**、**task_group 与 RT bandwidth 怎么限额**。这四件事分别回答"CPU 有多忙""先跑谁""为什么跑到这颗核""组与实时任务怎么分资源"。

Linux 7.2.7 的 CFS 已经完全采用 **EEVDF**（Earliest Eligible Virtual Deadline First），`struct sched_entity` 里除了 `vruntime` 还有 `vlag`、`vprot`、`deadline`、`min_slice`、`max_slice`。读源码时不要拿旧 CFS 的"最小 vruntime 优先"直接套。

<div style="text-align: center;">

![调度深化机制](./img/linux-sched-detail.svg)

</div>

<p style="text-align: center;">图 1. 调度深化：上方是唤醒到切换的主链，左侧是 PELT 衰减，右侧是 task_group 与 RT bandwidth；下方 load_balance 通过 sched_domain 层级在 CPU 组之间搬任务。</p>

## PELT

PELT（Per-Entity Load Tracking）给每个 `sched_entity`、`cfs_rq` 维护三个指数衰减平均值：`load_avg`（权重归一化负载）、`runnable_avg`（可运行但未必在跑）、`util_avg`（实际占用 CPU 的比例，0–1024）。状态都在 `struct sched_avg`：

```c
struct sched_avg {
	u64				last_update_time;
	u64				load_sum;
	u64				runnable_sum;
	u32				util_sum;
	u32				period_contrib;
	unsigned long			load_avg;
	unsigned long			runnable_avg;
	unsigned long			util_avg;
	unsigned int			util_est;
} ____cacheline_aligned;
```

每次时钟 tick 或任务状态变化，`update_load_avg()` 调 `___update_load_sum()` 把"距上次更新过了多少个 1ms 周期"乘以当前负载累进 `*_sum`，再在 `___update_load_avg()` 里除以 divider 得到 `*_avg`：

```c
___update_load_avg(struct sched_avg *sa, unsigned long load)
{
	u32 divider = get_pelt_divider(sa);

	/*
	 * Step 2: update *_avg.
	 */
	sa->load_avg = div_u64(load * sa->load_sum, divider);
	sa->runnable_avg = div_u64(sa->runnable_sum, divider);
	WRITE_ONCE(sa->util_avg, sa->util_sum / divider);
}
```

衰减周期是 32ms（`LOAD_AVG_PERIOD`）的半衰期：一段 CPU 满载经过约 32ms 后 util_avg 衰减一半。三个量的用途不同：

- `util_avg` 驱动 EAS 选核、cpufreq schedutil 选频与 `cpu.util` 类指标；
- `runnable_avg` 反映"任务醒着但没 CPU"的排队压力，用于判断 CPU 是否过载；
- `load_avg` 用于组调度与 load balance 的权重比较。

`util_est` 是对 `util_avg` 的补充：任务唤醒时用其历史平均值估计需求，避免刚入队 util_avg 为 0 被放到小核。CPU 算力不对称（big.LITTLE、x86 混合核）和内核对 `arch_scale_cpu_capacity()` / `arch_scale_freq_capacity()` 的缩放，会通过 `update_rq_clock_pelt()` 影响时间推进与 util 口径；所以同一段忙等，跑在大核上的 util_avg 与小核上的读数不可直接横向比较。

## EEVDF

EEVDF 把每个可运行实体看成"应得 CPU 份额"，核心量是 **lag** 与 **virtual deadline**：

- `vruntime`：实体已消耗的加权虚拟时间，权重越大，同样真实运行时间推进得越慢；
- `vlag`：实体当前 lag ≈ `avg_vruntime(cfs_rq) - vruntime`，正数表示"之前欠它的 CPU"，负数表示"它多吃了"；
- `deadline`：父 cfs_rq 的虚拟时间线上算出的截止点，由请求的 slice 决定；
- `slice`：本次可分到的时间片，受 `min_slice` / `max_slice` 与权重影响。

`struct sched_entity` 在 7.2.7 中长这样（节选）：

```c
struct sched_entity {
	/* For load-balancing: */
	struct load_weight		load;
	struct rb_node			run_node;
	u64				deadline;
	u64				min_vruntime;
	u64				min_slice;
	u64				max_slice;

	struct list_head		group_node;
	unsigned char			on_rq;
	unsigned char			sched_delayed;
	unsigned char			rel_deadline;
	unsigned char			custom_slice;
					/* hole */

	u64				exec_start;
	u64				sum_exec_runtime;
	u64				prev_sum_exec_runtime;
	u64				vruntime;
	/* Approximated virtual lag: */
	s64				vlag;
	/* 'Protected' deadline, to give out minimum quantums: */
	u64				vprot;
	u64				slice;
```

**选谁跑**由 `pick_eevdf()` 决定，逻辑不是"谁 vruntime 最小"，而是"在 eligible 的实体里选 virtual deadline 最早的那个"：

```c
static struct sched_entity *pick_eevdf(struct cfs_rq *cfs_rq, bool protect)
{
	struct rb_node *node = cfs_rq->tasks_timeline.rb_root.rb_node;
	struct sched_entity *se = __pick_first_entity(cfs_rq);
	struct sched_entity *curr = cfs_rq->curr;
	struct sched_entity *best = NULL;

	/*
	 * We can safely skip eligibility check if there is only one entity
	 * in this cfs_rq, saving some cycles.
	 */
	if (cfs_rq->nr_queued == 1)
		return curr && curr->on_rq ? curr : se;

	/*
	 * Picking the ->next buddy will affect latency but not fairness.
	 */
	if (sched_feat(PICK_BUDDY) && protect &&
	    cfs_rq->next && entity_eligible(cfs_rq, cfs_rq->next)) {
		/* ->next will never be delayed */
		WARN_ON_ONCE(cfs_rq->next->sched_delayed);
		return cfs_rq->next;
	}

	if (curr && (!curr->on_rq || !entity_eligible(cfs_rq, curr)))
		curr = NULL;

	if (curr && protect && protect_slice(curr))
		return curr;
```

`entity_eligible()` 调 `vruntime_eligible()`：实体的 `vruntime <= avg_vruntime(cfs_rq)` 才算"已经轮到它"（lag ≥ 0）。`pick_eevdf()` 先看 `next` buddy 与当前实体是否 eligible，再从红黑树里找"eligible 且 deadline 最早"的实体；如果都不满足，就退而求其次选 vruntime 最小者（防止空转）。这解释了 EEVDF 的两个直觉：

1. **迟到的任务先补**：刚睡醒的任务 lag 为正，vruntime 小，更容易立即 eligible；
2. **短任务低延迟**：slice 小 → deadline 近，同样 eligible 下先跑；长任务通过权重换更长 slice，但不会无限期垄断。

`place_entity()` 在唤醒/入队时把实体的 `vlag` 与 `vruntime` 按排队时间与 lag 限幅校准，避免睡很久的任务醒来一次性攒出巨额 lag 饿死别人；`vprot` 保护最小时间片，`protect_slice()` 防止当前任务刚跑就被更短 deadline 的新任务抢走。

## Load Balance and sched_domain

单核队列只在 CPU 内部选任务；多核还要决定"任务该去哪颗核"。内核把 CPU 按拓扑组织成层级化的 `struct sched_domain`：SMT 同级 → 共享 L2/L3 的核群 → NUMA 节点 → 跨节点。`struct sched_domain` 的关键字段：

```c
struct sched_domain {
	/* These fields must be setup */
	struct sched_domain __rcu *parent;	/* top domain must be null terminated */
	struct sched_domain __rcu *child;	/* bottom domain must be null terminated */
	struct sched_group *groups;	/* the balancing groups of the domain */
	unsigned long min_interval;	/* Minimum balance interval ms */
	unsigned long max_interval;	/* Maximum balance interval ms */
	unsigned int busy_factor;	/* less balancing by factor if busy */
	unsigned int imbalance_pct;	/* No balance until over watermark */
	unsigned int cache_nice_tries;	/* Leave cache hot tasks for # tries */
	unsigned int imb_numa_nr;	/* Nr running tasks that allows a NUMA imbalance */

	int nohz_idle;			/* NOHZ IDLE status */
	int flags;			/* See SD_* */
	int level;
```

`sd_flag_debug[]` 来自 `include/linux/sched/sd_flags.h`，常见 flags 包括 `SD_BALANCE_WAKE`（唤醒时选核）、`SD_SHARE_PKG_RESOURCES`（共享 LLC，迁移代价低）、`SD_NUMA`（跨 NUMA 代价高）、`SD_ASYM_CPUCAPACITY`（大小核）。`kernel/sched/topology.c` 在启动和 CPU 热插拔时根据 CPU mask、cache 拓扑、NUMA 距离建域；`sched_domain` 的 `balance_interval` 会随连续失败次数退避，避免忙时反复扫全系统。

`load_balance()` 的主体步骤：

1. 在当前 domain 里找 **busiest group**（`find_busiest_group()`），比较 group 的 `group_weight`、`avg_load`、`group_type`；
2. 在组里找 **busiest rq**（`find_busiest_queue()`）；
3. 从该 rq 上 `detach_tasks()` 摘任务，按迁移代价 `migration_cost` 与 `nr_balance_failed` 决定搬多少；
4. 通过 `stop_one_cpu()` 让目标 CPU 跑 `migration_cpu_stop`，真正把任务 `move_queued_task()` 过去；搬不动时尝试 **active balance**（让目标任务主动让出 CPU）。

触发时机有三类：进程 `fork`/`exec` 的 `select_task_rq()`、周期性 tick 的 `scheduler_tick()`、以及 CPU 变 idle 时的 `newidle_balance()`。`nohz_idle` 下空闲 CPU 不再收周期性 tick，由 `nohz` balancing 代它拉任务，减少空转开销。load balance 不是"每 tick 全系统重排"，而是**按域、按间隔、按不均衡程度**逐步收敛。

## Group Scheduling

`CONFIG_FAIR_GROUP_SCHED` 打开后，每个 cgroup 或 autogroup 对应一个 `struct task_group`：

```c
struct task_group {
	struct cgroup_subsys_state css;

#ifdef CONFIG_GROUP_SCHED_WEIGHT
	/* A positive value indicates that this is a SCHED_IDLE group. */
	int			idle;
#endif

#ifdef CONFIG_FAIR_GROUP_SCHED
	/* runqueue "owned" by this group on each CPU */
	struct cfs_rq __percpu	*cfs_rq;
	unsigned long		shares;
	/*
	 * load_avg can be heavily contended at clock tick time, so put
	 * it in its own cache-line separated from the fields above which
	 * will also be accessed at each tick.
	 */
	atomic_long_t		load_avg ____cacheline_aligned;
#endif /* CONFIG_FAIR_GROUP_SCHED */

#ifdef CONFIG_RT_GROUP_SCHED
	struct sched_rt_entity	**rt_se;
	struct rt_rq		**rt_rq;

	struct rt_bandwidth	rt_bandwidth;
#endif
```

每个 task_group 在每颗 CPU 上有一个 `cfs_rq`，它本身又以一个 `sched_entity` 的身份挂在父 cfs_rq 的红黑树上，形成树形结构。`cpu.weight`（cgroup v2，范围 1–10000，默认 100）线性映射到 `shares`；父组与子组各自竞争，父组的总份额再按子组权重在子组间分。PELT 里的 `se_weight()` 对组实体会按 `tg->load_avg / tg->cfs_rq[...]->load_avg` 做归一化，避免组负载把上层算爆。实际效果：给容器设 `cpu.weight=200`（相对默认 100）就是"同等忙时大约拿两倍 CPU"，而不是硬上限；硬上限用 `cpu.max`（带宽控制），两者互补。

## RT Bandwidth

实时调度器（`SCHED_FIFO`/`SCHED_RR`）优先级高于 CFS，如果不限时，一个死循环的 RT 线程能饿死整机。7.2.7 用每 `rt_rq` 的 `rt_time` / `rt_runtime` 记账：

```c
struct rt_rq {
	struct rt_prio_array	active;
	unsigned int		rt_nr_running;
	unsigned int		rr_nr_running;
	struct {
		int		curr; /* highest queued rt task prio */
		int		next; /* next highest */
	} highest_prio;
	bool			overloaded;
	struct plist_head	pushable_tasks;

	int			rt_queued;

#ifdef CONFIG_RT_GROUP_SCHED
	int			rt_throttled;
	u64			rt_time; /* consumed RT time, goes up in update_curr_rt */
	u64			rt_runtime; /* allotted RT time, "slice" from rt_bandwidth, RT sharing/balancing */
	/* Nests inside the rq lock: */
	raw_spinlock_t		rt_runtime_lock;
```

检查逻辑在 `sched_rt_runtime_exceeded()`：如果本周期累计 `rt_time` 超过 `rt_runtime`，把 `rt_throttled` 置 1，并把该 rt_rq 的实体从运行队列摘下；等 `do_sched_rt_period_timer()` 到下一周期再重置。关键细节（7.2.7 源码）：

```c
	/* part of the period that we allow rt tasks to run in us.
	 * default: 1s
	 */
	int sysctl_sched_rt_runtime = 1000000;
```

7.2.7 的默认 `sched_rt_runtime_us` 等于 `sched_rt_period_us`（1s），即默认不节流；若要让 RT 最多占 95%、留 5% 给普通任务，可设 `sched_rt_runtime_us=950000`，更保守可用 800000。`CONFIG_RT_GROUP_SCHED` 下每个 task_group 有独立的 `rt_bandwidth`，子组超限只节流自己，不影响其他组；`RUNTIME_INF` 表示不限。排障看 `/proc/sys/kernel/sched_rt_period_us`、`sched_rt_runtime_us` 与 `sched_debug` 里的 `rt_throttled`；如果系统卡顿但 CFS 任务跑不动，先怀疑 RT 线程占满或设置了 `RUNTIME_INF`。

## Reading Order

1. 先读 `include/linux/sched.h` 的 `struct sched_avg` 与 `kernel/sched/pelt.c` 的 `___update_load_avg()`；
2. 再读 `kernel/sched/fair.c` 的 `avg_vruntime()`、`vruntime_eligible()`、`pick_eevdf()`，理解 EEVDF 的 eligible 与 deadline；
3. 多核部分读 `kernel/sched/topology.c` 建域与 `fair.c` 的 `load_balance()`；
4. 组调度读 `kernel/sched/sched.h` 的 `struct task_group` 与 `fair.c` 的 `update_cfs_group()`；
5. RT 带宽读 `kernel/sched/rt.c` 的 `sched_rt_runtime_exceeded()` 与 `sched_rt_period_timer()`。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [调度主线](/docs/CS/OS/Linux/proc/sche.md)
- [进程管理](/docs/CS/OS/Linux/proc/README.md)
- [sched_ext](/docs/CS/OS/Linux/proc/sched_ext.md)
- [cgroup 控制器](/docs/CS/OS/Linux/cgroup/controllers.md)
- [性能 CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md)

## References

1. [CFS/EEVDF scheduler documentation](https://docs.kernel.org/scheduler/sched-design-CFS.html)
2. [sched-ext documentation](https://docs.kernel.org/scheduler/sched-ext.html)
3. [RT group scheduling](https://docs.kernel.org/scheduler/sched-rt-group.html)
4. [Linux 7.2.7 kernel/sched/fair.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/sched/fair.c?h=v7.2.7)
5. [Linux 7.2.7 kernel/sched/rt.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/sched/rt.c?h=v7.2.7)
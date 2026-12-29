## Introduction

版本基线 **v7.2.7**。

[性能排查总纲](/docs/CS/OS/Linux/Performance/README.md) 告诉你先看哪一维，[性能优化](/docs/CS/OS/Linux/Performance/Tuning.md) 告诉你在哪一层动手。这一篇夹在两者之间，回答一个更根本的问题：**延迟到底是在内核的哪一步被制造出来的？**

一个请求变慢，通常不是某个资源“总体很忙”，而是它在某条路径上被迫**排队、等待或阻塞**。这些等待分散在调度器、内存分配、块层、网络栈和观测探针里，各有自己的源码入口和计数器。只看利用率，会把这些等待混成一个模糊的“系统慢”；把路径拆开，才知道该读哪个函数、看哪组指标、改哪一层。

<div style="text-align: center;">

![一次请求的延迟账单](../img/linux-perf-latency-path.svg)

</div>

<p style="text-align: center;">图 1. 一次请求的延迟账单：服务时间、排队时间与阻塞时间：CPU、内存/IO、网络三条路径各自把延迟切成不同段；先量出哪段变宽，再读对应机制。</p>

这篇不是四篇分册的缩写版，而是抽出四篇共享的五条机制主线：

1. **调度**：任务为什么没在跑——等 CPU、等唤醒、等配额；
2. **内存**：分配为什么变慢——水位不够、回收、压缩、memcg；
3. **块 I/O**：提交一个 bio 之后，时间花在队列、驱动还是设备；
4. **网络**：一个包从网卡到 socket，预算与队列在哪一层反压；
5. **观测本身**：perf、kprobe、ftrace 的开销从哪里来，什么时候会把被测系统变慢。

## Scheduling: Runqueue, Wakeup and EEVDF

### The Three Waits of a Runnable Task

一个任务从“该跑”到“真跑”要过三道门，任何一道都可能贡献尾延迟：

| 等待 | 发生在哪里 | 典型证据 |
| --- | --- | --- |
| 等 CPU | 任务在 runqueue 里排着，同核或同 cgroup 有更高优先级/更多负载 | `procs_running` 持续大于核数、schedstat 的 run delay、PSI CPU `some` |
| 等配额 | cgroup `cpu.max` 的 quota 用完，任务被 throttled | `cpu.stat` 的 `nr_throttled` / `throttled_usec` |
| 等唤醒 | 任务已就绪，但当前任务在跑，要等抢占点或片长边界 | 唤醒延迟、`schedstat`、`perf sched` |

`__schedule()` 在 `kernel/sched/core.c` 里串起这条链：先加锁并通过 `update_rq_clock()` → `update_rq_clock_pelt()` 推进运行队列时钟和 PELT 衰减，再判断前一个任务是否真的要让出 CPU，随后由 `pick_next_task()` / `__pick_next_task()` 按调度类优先级选人（stop → deadline → RT → fair → idle），最后 `context_switch()` 切地址空间与寄存器现场，`finish_task_switch()` 做收尾记账。**调度延迟往往不在“选函数”这一步，而在选之前已经排了多久，以及唤醒后有没有立刻触发重新调度。**

### EEVDF: Eligible, Deadline and Slice

CFS 时代用 `vruntime` 最小者优先；EEVDF（Earliest Eligible Virtual Deadline First）把“公平份额”和“延迟”拆成两个量：

- **eligible**：实体已积累的运行时间没有超前，`entity_eligible()` 检查 `vruntime_eligible()`；不 eligible 的任务先不参选。
- **virtual deadline**：在 eligible 集合里，选虚拟截止期最早的那个，而不是单纯选 `vruntime` 最小。
- **slice**：选中的任务获得一段片长，`protect_slice()` 让当前任务在片内不被频繁打断；`pick_eevdf()` 还会优先考虑 `->next` buddy，减少无谓迁移。

`pick_eevdf()` 的核心分支很短：当前任务仍在片保护内就直接继续跑；否则先看最左（虚拟截止期最早）的实体是否 eligible，再在红黑树里找最早截止期的 eligible 实体。

```c
/* kernel/sched/fair.c */
if (curr && protect && protect_slice(curr))
    return curr;

/* Pick the leftmost entity if it's eligible */
if (se && entity_eligible(cfs_rq, se)) {
    best = se;
    goto found;
}
```

`sysctl_sched_base_slice` 在 7.2.7 的初值是 `700000ULL`（归一化 0.7 ms），默认按 `LOG` 缩放乘以 `1 + ilog2(ncpus)`；8 核约 2.8 ms，64 核约 4.9 ms。这意味着**核越多，单次片上保护时间越长**：吞吐更平稳，但一个刚醒来的短任务最长可能要等当前任务片长结束。延迟敏感负载要确认这个运行值，而不是按“固定 1 ms”估算。

PELT 的衰减周期参数 `LOAD_AVG_PERIOD` 为 32（`kernel/sched/sched-pelt.h`），`update_rq_clock_pelt()` 在每个调度时钟 tick 上推进衰减。它让利用率是“近期的指数平均”，而不是瞬时值——所以一个任务刚从 CPU 搬走，旧 CPU 仍会在一段时间里显得“有负载”，负载均衡不会立刻把它拉平。**PELT 平滑的是决策噪声，代价是负载迁移慢半拍。**

### Deep Dive: EEVDF Accounting and Wakeup Path

EEVDF 的“公平”用一个叫 lag 的量定义：实体 $i$ 应得而没有得到的服务。设权重为 $w_i$、虚拟时间为 $v_i$，运行队列的加权平均虚拟时间为 $V$，则：

\[
lag_i = S - s_i = w_i (V - v_i)
\]

`vruntime_eligible()` 不直接做除法，而是把两边同乘总权重，比较 `sum_w_vruntime` 与 `vruntime * sum_weight`（64 位下用 `__int128` 防溢出）：$lag_i \ge 0$ 即 eligible。虚拟截止期则在 `update_deadline()` 里计算：

\[
vd_i = ve_i + \frac{r_i}{w_i}
\]

源码里就是 `se->deadline = se->vruntime + calc_delta_fair(se->slice, se);`，其中 `calc_delta_fair()` 把真实片长 $r_i$ 按 `NICE_0_LOAD / weight` 缩放成虚拟时间。权重越大，$r_i / w_i$ 越小，截止期越早——所以高权重任务既拿到更多 CPU，也更早被选中。初始化新加入的实体时，`PLACE_DEADLINE_INITIAL` 还会把 `vslice` 减半，让它以半片的请求进入竞争。

<div style="text-align: center;">

![EEVDF 的 eligible、虚拟截止期与片保护](../img/linux-perf-eevdf-deadline.svg)

</div>

<p style="text-align: center;">图 2. EEVDF 的 eligible、虚拟截止期与片保护：横轴是虚拟时间，V 右侧的任务暂不 eligible；eligible 集合里 deadline 最早者优先，当前任务若仍在 vprot 内则可继续运行。</p>

片保护同样是虚拟时间比较：`set_protect_slice()` 先把 `se->vprot` 设为 deadline；开启 `RUN_TO_PARITY` 时用队列里最短的 slice 收紧保护边界，`protect_slice()` 只做 `vruntime < vprot`。所以“当前任务还能不能继续跑”看的不是墙钟过了多久，而是虚拟时间有没有越过保护边界——权重不同，同样的真实片长换算出的虚拟边界也不同。红黑树按 deadline 排序，并用 `se->min_vruntime` 做子树剪枝：左子树的 `min_vruntime` 已经大于 $V$ 时整棵左子树都不 eligible，可以直接跳过，选人保持 $O(\log n)$。

唤醒路径把上述选择触发起来，也埋着第二类延迟：

1. **选核**：`try_to_wake_up()` 调 `select_task_rq_fair()`。`wake_affine()` 在唤醒者 CPU 与 prev CPU 之间比较负载与缓存亲和，`select_idle_sibling()` 优先在目标附近找空闲核；选错核不会让任务“没跑”，但会让它跨核访存，表现为 cache miss 和内存延迟上升。
2. **唤醒方式**：`ttwu_queue()` 在目标 CPU 忙时先走 `ttwu_queue_wakelist()`，把任务挂到目标 CPU 的 `wake_q` 并由目标 CPU 收到 IPI 后自己激活（`sched_ttwu_wakeup()`），把入队成本留给被唤醒方、减少多核抢锁；否则直接 `ttwu_do_activate()`。
3. **是否抢占**：激活时 `enqueue_task()` 把实体插回红黑树，随后 `wakeup_preempt_fair()` 判断是否打断当前任务。`PREEMPT_SHORT`、`NEXT_BUDDY`、`WF_SYNC` 都在这里参与决策，但最终是否 `resched_curr_lazy()` 仍取决于 `pick_next_entity()` 选出的实体。

**调参的直接推论**：调小 `sched_base_slice` 会同时缩短片长与 `vprot` 保护边界，唤醒响应更快但切换更多；调大则吞吐更稳、短任务等待更久。RT 与 CFS 的边界由调度类决定，cgroup 的硬上限由 `cpu.max` 决定，**不要指望调 `base_slice` 解决 RT 饿死或 quota 节流**。

### Wakeup and Preemption

唤醒方在 `try_to_wake_up()` 里选 CPU、入队，`ttwu_do_activate()` 激活任务，随后 `wakeup_preempt()`（`kernel/sched/core.c`）调用对应调度类的 `wakeup_preempt` 回调；公平类走 `wakeup_preempt_fair()`：

- **片长保护与短任务抢占**：当前任务在片内受 `protect_slice()` 保护，但开启 `PREEMPT_SHORT` 时，如果唤醒任务的 `slice` 比当前任务短且 eligible，可以取消当前任务的片保护让它抢占；普通唤醒通常交给 `pick_next_entity()` 按 EEVDF 重新选择，只有确实选中唤醒者才 `resched_curr_lazy()`。
- **buddy 与同步唤醒**：`NEXT_BUDDY` 把有数据依赖的唤醒者设为 buddy，让被唤醒者尽快运行；带 `WF_SYNC` 的唤醒若超过 `sysctl_sched_migration_cost` 阈值，可以通过 `preempt_sync()` 触发重调度，但这是一条启发式提示，不保证立即抢占。
- **跨核唤醒**要看去哪个 CPU（`select_task_rq` 的唤醒亲和性 vs 均衡），迁错核会把本地缓存打冷。
- **RT 任务唤醒**可以立即抢占普通任务，但 7.2.7 的 RT 带宽默认 `sched_rt_period_us = sched_rt_runtime_us = 1000000`，`sched_rt_runtime_exceeded()` 在 `runtime >= period` 时返回 0，**默认不节流**。一个写坏的 RT 循环任务可以把同核普通任务和内核线程饿死。判断入口本身就一句话：

```c
/* kernel/sched/rt.c */
if (runtime >= sched_rt_period(rt_rq))
    return 0;
```

只有 `runtime < period` 时才会继续比较 `rt_rq->rt_time > runtime` 并置 `rt_rq->rt_throttled`、把 RT 队列出队；想让普通任务有保底 5% CPU，需要显式设 `sched_rt_runtime_us < sched_rt_period_us`。

### Why CPU Is Not Busy but Latency Is High

“CPU 利用率不高”只能说明平均服务时间不长，不能说明没有排队：

- **cgroup quota 边界**：周期初把 quota 用完，后半个周期全员 throttled；平均利用率被拉低，尾延迟尖刺却很明显。
- **单核热点**：总利用率低但某个核 runqueue 常年 > 1，其他核空闲；负载均衡没把任务迁过去，或绑核/亲和性阻止了迁移。
- **锁或唤醒链**：持锁者被抢占或阻塞，其他任务都在睡眠等唤醒，CPU 自然空着；时间花在 off-CPU，而不是 runnable。
- **D 状态**：不可中断睡眠不计 runnable，但会计入 load average，也会让业务线程卡住。

## Memory: Allocation Slowpath, Reclaim and Throttling

### Fast Path and Per-CPU Pages

普通 `alloc_pages()` 先走快路径：`get_page_from_freelist()` 检查 zone 的水位（`WMARK_LOW/HIGH/MIN`），从 per-CPU page list 或 buddy 取页。快路径的代价只有几次判断和列表操作，**绝大多数分配延迟都来自快路径失败后的 slowpath**。

注意“有空闲内存”不等于快路径成功：空闲页可能低于水位、落在不合适的 zone/NUMA node，或者分配阶数太高导致 buddy 里没有连续块。`MemAvailable` 是一个估算，不是快路径的保证。

### The Slowpath Sequence

`__alloc_pages_slowpath()` 在 `mm/page_alloc.c` 里按“代价从低到高”逐级尝试：

1. **唤醒 kswapd**：`wake_all_kswapds()` 让后台回收线程先干活，然后重试快路径；kswapd 是异步的，这一步不保证立刻有页。
2. **直接回收**：`__alloc_pages_direct_reclaim()` 由申请者自己扫描 LRU，可能进入 `shrink_lruvec()` → `shrink_inactive_list()` 的同步路径。时间花在扫描页表、回写/换出和等待锁上，就是业务线程被拉长的直接原因。
3. **直接压缩**：`__alloc_pages_direct_compact()` 为高阶分配整理连续页；迁移页面要锁页、拷贝、更新页表，延迟可能达到毫秒到几十毫秒。代码里对“代价高的高阶分配”会 `compact_first`，先压缩再回收，否则通常先回收再压缩。
4. **OOM**：以上都失败且允许时进入 `__alloc_pages_may_oom()`，由 OOM killer 选进程杀；这是最后手段，不是调优手段。

`psi_memstall_enter()` / `psi_memstall_leave()` 在 `vmscan.c`、`compaction.c`、`filemap.c` 等慢路径上标记“任务因内存停顿”，所以 PSI memory 的 `some/full` 比 `free` 更接近用户体感。看到 `pgscan_direct` 增长、`compact_stall` 增长，就应该按回收/压缩排查，而不是继续看剩余内存。

### Deep Dive: Slowpath Retry, Compaction and Refault

`__alloc_pages_slowpath()` 不是一个顺序 if-else，而是一个带 `retry:` 标签的循环。图 3 把它压成一条决策主线：

<div style="text-align: center;">

![分配请求的慢路径](../img/linux-perf-alloc-slowpath.svg)

</div>

<p style="text-align: center;">图 3. 分配请求的慢路径：从快路径到 OOM：快路径查水位失败后，按“唤醒 kswapd → 回收/压缩（顺序取决于 order 与迁移类型）→ 重试 → OOM”逐级升级；PSI memstall 与 refault 在慢路径上累积。</p>

几个容易读错的源码细节：

- **不是所有分配都会等**。`can_direct_reclaim = gfp_mask & __GFP_DIRECT_RECLAIM`，`can_compact = can_direct_reclaim && gfp_compaction_allowed(gfp_mask)`。`GFP_ATOMIC` 这类不带直接回收标志的调用在快路径失败后会直接返回 NULL，而不是卡在回收里——这也是“内核原子上下文不能睡眠”的边界。
- **回收与压缩的先后由分配阶数和迁移类型决定**。`costly_order = order > PAGE_ALLOC_COSTLY_ORDER`（3，即大于 8 页）；对代价高的高阶分配或非 `MIGRATE_MOVABLE` 的高阶分配，代码置 `compact_first = true`，先用 `INIT_COMPACT_PRIORITY` 压缩再回收；否则先 `__alloc_pages_direct_reclaim()` 再 `__alloc_pages_direct_compact()`。THP 缺页正是高阶分配的典型来源，所以它更容易直接落入 `compact_zone()`。
- **压缩的代价是“搬页”**。`__alloc_pages_direct_compact()` 进入 `compact_zone()`，需要隔离、迁移、锁页和更新页表；只要结果不是 `COMPACT_SKIPPED`/`COMPACT_DEFERRED`，就记一次 `COMPACTSTALL`。`compact_stall` 增长不等于“内存不够”，只说明“高阶连续页不够，正在同步整理”。
- **重试有退出条件**。`__GFP_NORETRY` 让分配不进入无休止的回收/压缩循环；`should_reclaim_retry()` 看回收是否有进展，`should_compact_retry()` 看压缩是否值得重试；`__GFP_NOFAIL` 则走带 `cond_resched()` 的重试循环。长时间分配还会触发 `check_alloc_stall_warn()` 的警告，它是在提醒“有人已经在慢路径里卡太久了”。
- **memcg 把同一个慢路径关进容器边界**。`try_charge_memcg()` 在分配路径上计费：超过 `memory.high` 会先节流并优先回收该 cgroup，超过 `memory.max` 且回收失败才进入 `mem_cgroup_out_of_memory()`。宿主机 `free` 再多，容器仍可能在 `memory.max` 处走完整条慢路径。

### Refault and MGLRU: Why "Enough Memory" Can Still Thrash

传统 LRU 用 active/inactive 两条链表近似工作集；当工作集波动或内存压力短暂出现时，刚被回收的页马上又被访问，就会发生 **refault**。`workingset_refault()` 用页的 shadow entry 计算 refault distance，判断这次重读是否说明“工作集未被保护”，并决定是否激活页；对应计数器是 `workingset_refault_file` / `workingset_activate_file`（匿名页有 `_anon` 版本）。

如果内核开启了多代 LRU（`CONFIG_LRU_GEN_ENABLED`，可用 `/sys/kernel/mm/lru_gen/enabled` 查），`workingset_refault()` 会直接转到 `lru_gen_refault()`，回收也改按 generation/tier 选择最老的一代，而不是只扫两条链表。两种实现的共同点是：**回收决策看的是访问冷热与代际，不是 `MemAvailable` 的数字**；所以“内存看起来够但一直抖”时，先看 refault/PSI 与工作集，而不是继续调 `min_free_kbytes`。

### Dirty Pages and Writer Throttling

写文件不等于写磁盘：`write()` 只把页标脏，真正落盘由回写线程完成。内核用两级阈值防止脏页淹没系统：

- `dirty_background_ratio = 10`（或 `dirty_background_bytes`）触发后台 flusher 开始回写；
- `dirty_ratio = 20`（或 `dirty_bytes`）触发 `balance_dirty_pages()` 对写者限速，写者会在 `balance_dirty_pages_ratelimited()` 里被扣住。

`dirty_writeback_interval = 5 * 100`（5 秒）决定回写线程醒来扫描的周期，`dirty_expire_interval = 30 * 100`（30 秒）决定脏页最晚可以等多久。这两个周期解释了为什么 `fsync` 或写延迟会呈“波浪形尖刺”：**周期性回写遇到突发脏页，会把设备队列瞬间填满，然后写者被 throttle 或 fsync 排队**。bytes 与 ratio 两套阈值互斥，设置 bytes 后 ratio 不再起作用。

### Reclaim: LRU, Refault and Memcg

回收不是“把空闲页拿走”，而是从 LRU 链表里找最不值得留的页：

- `shrink_lruvec()` 驱动 `shrink_inactive_list()` 扫描不活跃链表，文件页优先回收（干净页直接丢，脏页先回写），匿名页需要 swap。
- 活跃/不活跃比例的动态调整保护工作集；如果保护失败，刚回收的页马上又被访问，就会出现 **refault**（`workingset_refault`），表现为“内存明明够，却一直在回收、延迟一直抖”。
- cgroup v2 的 `memory.high` 是软限，超过后会节流并优先回收该 cgroup；`memory.max` 是硬限，回收失败就触发 memcg OOM（`try_charge_memcg()` → `mem_cgroup_out_of_memory()`）。宿主机空闲不代表容器安全，计费按 memcg 算。

## Block I/O: From bio to Completion

### blk-mq Submission Path

文件系统或裸设备把 I/O 组装成 `bio`，经 `submit_bio()` 进入 `blk_mq_submit_bio()`（`block/blk-mq.c`）：

1. **plug 缓存与合并**：如果当前任务处在 `blk_start_plug()` 的 plug 区间，`blk_mq_get_cached_request()` 尝试复用缓存的 request；`blk_mq_attempt_bio_merge()` 尝试把 bio 合并进已有 request。批量提交（回写、direct I/O 大块写）因此能减少请求数和 doorbell 次数，代价是 plug 期间请求不会立刻下发。
2. **分配 request/tag**：`blk_mq_get_new_requests()` → `blk_mq_get_tag()` 从 tag 集合里取一个空闲 tag。**tag 用完就是队列满**，申请者会等待；这是块层最直接的反压点。
3. **调度与下发**：`blk_mq_bio_to_request()` 填 request，`blk_mq_sched_insert_request()` 决定是进调度器队列还是直接走 `blk_mq_run_hw_queue()`。单队列默认 `mq-deadline`，多队列默认 `none`；`none` 不做请求重排，延迟更低，但失去合并/公平调度。
4. **驱动提交**：以 NVMe 为例，`nvme_queue_rq()` 把命令拷进 Submission Queue，在 `sq_lock` 下 `nvme_write_sq_db()` 敲 doorbell；批量路径 `nvme_queue_rqs()` 一次拷贝多条命令再敲一次门铃。Doorbell 是昂贵的 MMIO 写，合并提交能显著降 CPU。

队列深度决定“允许同时在途多少请求”：通用默认 `BLKDEV_DEFAULT_RQ = 128`，驱动可覆盖；NVMe 通常取 `min(ctrl->sqsize, BLK_MQ_MAX_DEPTH - 1)`。**队列越深，设备并行度越能发挥，但排队时间也越长**；延迟敏感场景要看 `aqu-sz` 与 `await` 的组成，而不是只看 IOPS。

### Completion and Latency Split

I/O 完成走中断（MSI-X）或轮询（`io_uring` 的 IOPOLL、NVMe poll queue）。完成中断里驱动回收 CQ 项、结束 request，唤醒等待者；如果中断合并（interrupt coalescing）开得激进，单个请求的完成通知会被延后，吞吐上升但尾延迟变差。`io_uring` 用 SQ/CQ 环形队列摊销系统调用，并用 `SQPOLL` 内核线程提交、`DEFER_TASKRUN` 减少 task work 中断，代价是 CPU 占用与轮询开销。

因此 `iostat` 的 `await` 至少包含“排队等 tag/调度器 + 驱动/设备服务 + 完成通知”三段；`%util` 在 NVMe 上只表示“至少有一个请求在途的时间比例”，并不表示设备饱和——这是它经常骗人的原因。

## Network: NAPI Budget and Socket Backpressure

### RX Path: IRQ, NAPI and Budget

网卡收到包后 DMA 写内存，发硬中断；驱动的硬中断处理程序通常只做确认并 `napi_schedule()`，把真正的收包留给软中断 `NET_RX_SOFTIRQ`。`net_rx_action()` 是软中断主循环，在 `net/core/dev.c` 里：

- `budget` 初值是全局 `netdev_budget`（7.2.7 默认 **300**）；
- `time_limit` 按 `netdev_budget_usecs` 换算，默认 `2 * USEC_PER_SEC / HZ`：HZ=1000 时约 2 ms，HZ=250 时约 8 ms；
- 每个 NAPI 实例一次 poll 最多处理 `weight` 个包（常见设备 `dev_rx_weight = 64`），`napi_poll()` 返回实际工作量并从 budget 扣除；
- 循环里一旦 `budget <= 0` 或到达 `time_limit`，就递增 `time_squeeze` 并跳出，把剩余 poll_list 重新挂起、再次触发 `NET_RX_SOFTIRQ`，让出 CPU 给其他任务。

```c
/* net/core/dev.c */
if (unlikely(budget <= 0 ||
             time_after_eq(jiffies, time_limit))) {
    WRITE_ONCE(sd->time_squeeze, sd->time_squeeze + 1);
    break;
}
```

这三个限制决定了收包的两个后果：**高包量下软中断会主动让出 CPU**（避免单核被收包锁死，但剩余包要等下一轮），**单核收包能力有上限**（每轮约 300 个包或几毫秒）。如果 `softnet_stat` 的 `time_squeeze` 持续增长、`ksoftirqd` 很忙，说明收包预算不够或集中在单核，应该看多队列/RSS、RPS 和中断亲和，而不是先加带宽。

还有一条旧路径：非 NAPI 或开启 RPS 时，包先进入 per-CPU backlog 队列，长度上限是 `netdev_max_backlog`（默认 1000）；队列满就丢包，`softnet_stat` 的 dropped 计数增长，同时 `net.core.netdev_max_backlog` 过量会伪装成“网络丢包但链路不拥塞”。RPS 把收包软中断按流哈希分到其他核，`RFS` 进一步按应用读取的 CPU 定向，`XPS` 管发送方向。

### TCP Receive: Window, Queue and App Consumption

包进入 TCP 后，`tcp_v4_rcv()` 在进程上下文或软中断里把 skb 排队；接收队列受 `sk_rcvbuf` 约束：

- `sk_rmem_schedule()` 先做内存记账；空间不够时 `tcp_try_rmem_schedule()` 调 `tcp_prune_queue()`。
- `tcp_prune_queue()` 的判断入口是 `tcp_can_ingest()`（`sk_rmem_alloc <= sk_rcvbuf`）：不够就先 `tcp_clamp_window()` 缩小接收窗口，再整理乱序队列（`tcp_collapse_ofo_queue()`、`tcp_collapse()`），实在不行丢乱序包（`tcp_prune_ofo_queue()`），极端情况直接丢弃并计入 `RCVPRUNED`。
- 接收窗口变小后，发送端在途数据被压住：**看起来是“网络吞吐上不去”，实际是应用 read 太慢或缓冲区太小**。`ss -ti` 里 `rcv_space`、`rcv_ssthresh` 和 `Recv-Q` 能区分这两者。

接收缓冲区会自动调整，但一旦应用手动 `setsockopt(SO_RCVBUF)`，内核会置 `SOCK_RCVBUF_LOCK` 并关闭该 socket 的自动调优（`SO_SNDBUF` 同理）。很多“调大 buffer 反而更慢”的案例来自这里：静态 buffer 不再随 BDP 增长，窗口反而变小。默认上限 `net.core.rmem_max` / `wmem_max` 是 4 MiB，`tcp_rmem` 第三项可到 32 MiB、`tcp_wmem` 第三项可到 4 MiB（再按空闲内存 1/128 封顶）。

### TCP Send: TSQ, Pacing and Qdisc

发送端不希望应用一次塞入几十 MB 数据把 qdisc 和网卡队列灌满，因为那会让所有流一起等（bufferbloat）。`tcp_small_queue_check()` 实现 TCP Small Queues：

- 允许的在途字节上限取 `max(2 * skb->truesize, sk_pacing_rate >> sk_pacing_shift)`，再被 `tcp_limit_output_bytes` 截断；
- 超过上限就置 `TSQ_THROTTLED`，等发送完成/ACK 释放内存后再继续发送，而不是继续堆包。

所以发送端吞吐受 `cwnd`、接收窗口、pacing 与 TSQ 共同约束；调整 qdisc（`fq`、`fq_codel`、`cake`）或开启 BBR 只能改变排队与拥塞控制，不能突破接收端窗口或应用消费速度。UDP 则没有重传与窗口，队列满直接丢，指标在 `/proc/net/snmp` 的 `RcvbufErrors` / `SndbufErrors`。

## Cross-Path Backpressure: Where the Queue Stops

把块层和网络并排看，会发现它们用的是同一个结构：**准入队列 + 额度/预算 + 完成释放**。延迟通常不在“服务”本身，而在生产者拿不到下一个额度、只能等待或丢包的地方。

<div style="text-align: center;">

![块层与网络的背压位置](../img/linux-perf-queue-backpressure.svg)

</div>

<p style="text-align: center;">图 4. 背压在哪里形成：块层与网络的三段队列：块层在 `blk_mq_get_tag()` 等 tag，网络在 `net_rx_action()` 等 budget、在 `tcp_prune_queue()` 守 `rcvbuf`；先找等待点，再看释放端。</p>

| 子系统 | 准入队列 / 等待什么 | 额度或预算 | 释放方 | 等待函数或触发点 | 先看指标 |
| --- | --- | --- | --- | --- | --- |
| 块层提交 | request/tag 队列，等空闲 tag | 队列深度（通用 128，NVMe 可覆盖） | 设备完成中断/轮询后释放 tag | `blk_mq_get_tag()` / `blk_mq_get_new_requests()` | `aqu-sz`、`await`、tag 等待、`%util` |
| 块层 plug | per-task plug 缓存，等合并/下发 | 单任务 plug 列表 | `blk_finish_plug()` 或调度点 | `blk_mq_get_cached_request()`、`blk_mq_attempt_bio_merge()` | 请求数、合并率、submit 到 issue 的间隔 |
| 网络收包 | NAPI `poll_list`，等 softirq 预算 | `netdev_budget=300` + time limit + 设备 weight | `napi_poll()` 返回后扣预算 | `net_rx_action()` / `napi_poll()` | `softnet_stat` 的 `time_squeeze`、`/proc/softirqs` |
| 网络 backlog | per-CPU input queue，等软中断消费 | `netdev_max_backlog=1000` | `process_backlog()` 取走 | `enqueue_to_backlog()` | `softnet_stat` 的 `dropped` |
| TCP 接收 | socket receive queue，等应用 `read()` | `sk_rcvbuf` / 接收窗口 | 应用 `read()` 释放 skb 与内存 | `sk_rmem_schedule()` → `tcp_prune_queue()` | `ss -ti` 的 `Recv-Q`、`rcv_space`、零窗口、`RcvPruned` |
| TCP 发送 | qdisc/TSQ 在途字节，等 ACK 或发送完成 | pacing/cwnd、`tcp_limit_output_bytes` | ACK、发送完成中断 | `tcp_small_queue_check()` | `Send-Q`、重传、`TSQ_THROTTLED` |

这张表可以压缩成四句排查口令：

1. **谁在等？** 找到任务真正睡眠或返回错误的函数，等待时间就在那里，不在总利用率里。
2. **额度是谁发的？** tag 由队列深度发，收包 budget 由 `net_rx_action()` 发，接收窗口由应用 `read()` 释放的内存发。
3. **释放端卡了吗？** 块层看设备完成与中断合并，网络看应用消费与发送端 ACK；释放端一慢，上游队列只会涨到丢包或零窗口。
4. **是在排队还是在丢？** 排队会放大尾延迟，丢包会触发重传/超时；两者都表现为“慢”，但修复方向相反——前者要减在途或加额度，后者要先查为什么额度耗尽。

**背压不是故障**：它是内核把“下游消费不过来”传回上游的机制；真正的问题是释放端长期跟不上，或者队列/预算开得太大把排队时间藏进了尾延迟。调优时，增大队列深度或 socket buffer 只是在换“更多在途”与“更长等待”，不会改变释放端的速度。

## Observability Overhead: What a Probe Costs

性能分析工具本身会消耗 CPU、改变缓存和调度行为。理解开销来源，才能解释“开了观测后 P99 变差”的案例。

| 手段 | 触发点 | 单次成本来源 | 适用与风险 |
| --- | --- | --- | --- |
| perf 计数（`perf stat`） | 硬件 PMU 计数，到期溢出 | 溢出中断/NMI 频率、事件多路复用 | 频率低时开销小；事件数超过计数器数会 multiplex，数值变估算 |
| perf 采样（`perf record -F`） | PMU 溢出触发 NMI | NMI、采样缓冲写入、样本 skid（实际 IP 偏离热点） | 默认全局上限 `perf_event_max_sample_rate = 100000`，高频采样提升精度也提升开销 |
| tracepoint / ftrace | 静态 key 打开的调用点 | 事件过滤、ring buffer 写入 | 关闭时几乎零成本；全开高频事件会丢样本、挤占 CPU |
| kprobe | 被插桩指令替换为 `int3` | debug 异常、单步执行、handler 与参数拷贝 | 热路径高频命中时开销大；`register_kprobe()` 还会改写指令、需指令边界与架构支持 |
| fentry / BPF trampoline | 函数入口直接 call | 一次跳转 + BPF 程序执行 | 通常比 kprobe 低，但仍按命中次数线性增长 |
| uprobe | 用户态指令 `int3` | SIGTRAP 陷入内核、执行 handler | 适合低频诊断，不适合每请求多次命中 |

硬件路径上，`x86_pmu_handle_irq()`（`arch/x86/events/core.c`）遍历活跃计数器并调用 `perf_event_overflow()`；采样数据写 ring buffer，用户态 `perf` 异步读走，缓冲满会丢样本。`perf_event_nmi_handler()` 在返回前记录 handler 耗时并上报 `perf_sample_event_took()`，本身也提醒“采样处理不能太重”。

动态插桩路径上，`register_kprobe()` 把目标指令替换成断点，触发时 `kprobe_int3_handler()` 在异常上下文执行 pre_handler、单步原指令、再恢复；每次命中都要走异常路径，频率越高越接近“用 debug 异常换观测”。ftrace 的 `ftrace_caller` 通过编译期 `-pg`/`-mfentry` 留下的调用点进入，未启用时被替换为 nop，启用后只执行已注册的 tracer。

**怎么判断观测是否改变了系统**：先跑关闭探针的基线，再开探针跑同样负载，比较吞吐/P99 与探针命中次数；把探针从“每包/每请求”降到“聚合统计”或“低比例采样”，确认收益后再谈观测精度。具体工具操作见 [Perf](/docs/CS/OS/Linux/Tools/Perf.md)、[ftrace](/docs/CS/OS/Linux/Tools/ftrace.md) 与 [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)。

## Implications for Tuning

把五条主线压缩成一张“机制 → 指标 → 杠杆”的对照表：

| 延迟来自 | 先看什么 | 首选杠杆 | 不要做什么 |
| --- | --- | --- | --- |
| runqueue 排队 | `procs_running`、PSI CPU、schedstat | 减少 runnable 数、调权重/绑核、隔离 | 在排队时只看平均利用率 |
| quota 节流 | `cpu.stat` 的 `nr_throttled`、`throttled_usec` | 放宽 quota 或改 `cpu.weight`、降并发 | 把限流误判为“CPU 不够”直接加核 |
| 内存直接回收/压缩 | `pgscan_direct`、`compact_stall`、PSI memory | 降工作集、提前回收、`memory.high`、减少高阶分配 | 看 `free` 还有余量就认为内存够 |
| 脏页回写尖刺 | `Dirty`/`Writeback`、`fsync` 延迟分布 | 组提交、`dirty_background_bytes`、分离日志盘 | 只加 IOPS 不看回写节奏 |
| 块层队列满 | `aqu-sz`、tag 等待、`await` 上升 | 降在途 I/O、调队列深度/调度器、分盘 | 只看 `%util` 判断设备饱和 |
| 软中断单核 | `softnet_stat` 的 `time_squeeze`/`dropped`、`/proc/softirqs` | 多队列/RSS、RPS、中断亲和 | 先加带宽不看 CPU 分布 |
| TCP 接收窗口 | `ss -ti` 的 `Recv-Q`、`rcv_space`、零窗口 | 加快应用消费、去掉手动 `SO_RCVBUF` 锁 | 盲目调大 buffer 却不读 |
| 探针开销 | 开关探针对照、探针命中率、NMIs | 降低采样频率、聚合、fentry/tracepoint 替代 kprobe | 在高频热路径上全量 kprobe |

真正的操作顺序仍然是：**先定性（哪条路径）→ 再定量（哪一段变宽）→ 再看源码机制 → 最后按 [性能优化](/docs/CS/OS/Linux/Performance/Tuning.md) 的五级杠杆动手**。案例见 [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md)。

## Links

- [性能排查总纲](/docs/CS/OS/Linux/Performance/README.md)
- [性能优化：杠杆、默认值与实验闭环](/docs/CS/OS/Linux/Performance/Tuning.md)
- [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md)
- [CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md)
- [内存排查](/docs/CS/OS/Linux/Performance/Memory.md)
- [I/O 排查](/docs/CS/OS/Linux/Performance/IO.md)
- [网络排查](/docs/CS/OS/Linux/Performance/Network.md)
- [调度器 EEVDF 与运行队列](/docs/CS/OS/Linux/proc/sche.md)
- [PSI 压力失速](/docs/CS/OS/Linux/mm/PSI.md)
- [块层与 I/O 模型](/docs/CS/OS/Linux/dev/block.md)
- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [perf 采样模型](/docs/CS/OS/Linux/Tools/Perf.md)
- [ftrace](/docs/CS/OS/Linux/Tools/ftrace.md)
- [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [EEVDF Scheduler — kernel.org documentation](https://docs.kernel.org/scheduler/sched-eevdf.html)
3. [CFS Bandwidth Control — kernel.org documentation](https://docs.kernel.org/scheduler/sched-bwc.html)
4. [Memory Management — kernel.org documentation](https://docs.kernel.org/mm/index.html)
5. [Pressure Stall Information — kernel.org documentation](https://docs.kernel.org/accounting/psi.html)
6. [Block layer — kernel.org documentation](https://docs.kernel.org/block/index.html)
7. [NAPI — kernel.org documentation](https://docs.kernel.org/networking/napi.html)
8. [TCP Small Queues — kernel.org documentation](https://docs.kernel.org/networking/tsq.html)
9. [perf_event_open(2) — man7.org](https://man7.org/linux/man-pages/man2/perf_event_open.2.html)
10. [Systems Performance — Brendan Gregg](https://www.brendangregg.com/books/systems_performance/)

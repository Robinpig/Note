## Introduction

Linux 中常说的「流量控制」由两部分协作完成：

- **排队规则 qdisc**（queueing discipline）：决定包何时从队列出来、先出谁后出谁、谁被丢、谁被整形；
- **分类器 class / filter 与动作 action**：决定一个包进入哪个类、是否镜像/重定向/限速。

控制位置有两个：

- **egress/root qdisc**：挂在网卡发送队列（`struct netdev_queue`）上，是所有**出站包**的必经之路（包括转发包）；
- **ingress/clsact qdisc**：挂在接收路径上，只有分类与动作能力，**不排队**；要整形入站流量，通常 redirect 到 IFB 这类虚拟网卡的 root qdisc。

本笔记围绕 v7.2.7 的 `net/sched/` 与 `include/net/sch_generic.h`，先讲发送队列的位置和锁/配额，再拆 `fq_codel`、`fq`、`tbf`、`HTB` 四个最常用调度器的核心账本，最后回到驱动反压、BQL 和 bufferbloat 的观测与调优。

<div style="text-align: center;">

![qdisc 发送路径](../img/linux-net-qdisc-flow.svg)

</div>

<p style="text-align: center;">图 1. qdisc 发送路径：包经 `dev_queue_xmit` 进入网卡发送队列，先在 qdisc 入队；发送环由 `__qdisc_run` 驱动，出队后直接调用驱动 `ndo_start_xmit`，驱动忙时退回队列，最终由 TX completion 释放 skb 并唤醒队列。</p>

## Position on the Send Path

出站主路径：

```text
ip_finish_output2 / neighbor_output
        │
        ▼
dev_queue_xmit()
        │  qdisc_calculate_pkt_len()   # 把 L2 头长度算进 qdisc_pkt_len
        ▼
__dev_xmit_skb()
        │  dev_qdisc_enqueue()          # q->enqueue: 进 root qdisc
        │  qdisc_run()                  # 抢运行权并出队
        ▼
sch_direct_xmit() → dev_hard_start_xmit() → ndo_start_xmit()
        │
        ├── NETDEV_TX_OK      → 完成，等 TX completion 回收 skb
        ├── NETDEV_TX_BUSY    → dev_requeue_skb()，退回 q->gso_skb
        └── 队列被 XOFF 停住   → 重新调度，稍后重试
```

`__dev_xmit_skb()` 里首先判断一次 **direct bypass**：没有队列积压、qdisc 允许 bypass（`TCQ_F_CAN_BYPASS`）、且能抢到运行权时，包可以绕过入队直接交给驱动，省掉一次入队/出队。高吞吐、队列为空时走这条路；一旦开始有积压，就回到正常的 qdisc 入队。

v7.2.7 在锁与并发上有一个值得注意的演进：**locked qdisc 不再要求每个 CPU 都去抢 `root_lock`**。当多个 CPU 同时往一个有锁 qdisc 塞包时，代码先把 skb 用无锁的 `llist` 挂到 qdisc 自己的 `q->defer_list` 上：

- 第一个把 skb 放进 `defer_list` 的 CPU 负责拿 `root_lock`，一次性 `llist_del_all()` 取出整批，反序后批量入队/出队；
- 后来的 CPU 只需用 `try_cmpxchg` 把节点塞进链表就返回 `NET_XMIT_SUCCESS`，由第一个 CPU 帮它处理；
- `q->defer_count` 与 `net.core.dev_weight/qdisc_max_burst` 限制单批长度，防止一个 CPU 被长批拖死；超过上限的包以 `SKB_DROP_REASON_QDISC_BURST_DROP` 丢弃；
- 抢不到运行权（例如另一 CPU 正在跑 `__qdisc_run`）时，用 `__QDISC_STATE_MISSED` 标记，持锁者在 `qdisc_run_end()` 看到 MISSED 会重新挂调度。

这套机制把「锁竞争」从每包一次锁变成了「批量提交 + 一个幸运 CPU 处理」，是 v7.2.x 发送路径吞吐提升的重要来源之一。

## Core Data Structures

v7.2.7 的 `struct Qdisc` 把高频读写字段按 cacheline 分组，避免发送路径被无关字段的 cache 伪共享拖慢：

```c
struct Qdisc {
	int 			(*enqueue)(struct sk_buff *skb,
					   struct Qdisc *sch,
					   struct sk_buff **to_free);
	struct sk_buff *	(*dequeue)(struct Qdisc *sch);
	unsigned int		flags;        // TCQ_F_*（见下）
	u32			limit;        // 队列包数/user 上限语义由各 qdisc 解释
	const struct Qdisc_ops	*ops;
	struct qdisc_size_table	__rcu *stab;
	u32			handle;
	u32			parent;
	int			depth;        // 在 qdisc 树里的层级
	struct netdev_queue	*dev_queue;

	refcount_t		refcnt;

	/* read-mostly：出队前也会读 */
	struct sk_buff_head	gso_skb;      // requeue 回来的包优先于主队列
	struct Qdisc		*next_sched;
	struct sk_buff_head	skb_bad_txq;

	/* write：dequeue 快路径频繁改 */
	struct qdisc_skb_head	q;            // 主队列（qlen/backlog/head/tail）
	unsigned long		state;        // __QDISC_STATE_* 位
	struct gnet_stats_basic_sync bstats;  // bytes/packets
	bool			running;      // locked qdisc 的运行标志
	struct gnet_stats_queue	qstats;       // drops/requeues/overlimits/backlog
	struct sk_buff		*to_free;

	atomic_long_t		defer_count;
	struct llist_head	defer_list;     // locked qdisc 批量入队暂存链表
	spinlock_t		seqlock;      // NOLOCK qdisc 的运行锁

	/* private data */
	long privdata[] ____cacheline_aligned;
};
```

关键 flag：

| flag | 含义 |
| :-- | :-- |
| `TCQ_F_BUILTIN` | 内核内建的 noop/pfifo_fast 等，不参与引用计数释放 |
| `TCQ_F_INGRESS` | 用于入站（ingress/clsact），没有真正的出站队列 |
| `TCQ_F_CAN_BYPASS` | 队列空且单包时允许绕过入队直发 |
| `TCQ_F_ONETXQUEUE` | 该 qdisc 下只有一个发送队列，出队时可提前检查网卡是否 stopped |
| `TCQ_F_NOLOCK` | 无锁 qdisc（如 `mq` 的每个 child、部分现代 qdisc），用 `seqlock` + MISSED 同步 |
| `TCQ_F_DEQUEUE_DROPS` | `dequeue()` 可以直接把丢包挂到 `q->to_free`，退出临界区后统一释放 |
| `TCQ_F_OFFLOADED` | qdisc 被卸载到硬件执行（如 mqprio offload） |

qdisc 树形关系：

- 每个 `net_device` 的每个 TX queue 有一个 `netdev_queue->qdisc` 作为根；多队列网卡默认根是 `mq`（`TCQ_F_MQROOT`），每个子接口队列挂自己的 qdisc；
- **classful qdisc** 内部有 `struct Qdisc_class_common` 与子 qdisc，包按 filter 进入某类，类有自己的队列或继续向子类分；
- **classless qdisc** 不分类，直接管理一个队列/流表；多数现代 qdisc（fq_codel、fq、tbf）属于这一类；
- `Qdisc_ops` 定义 `enqueue/dequeue/peek/init/change/destroy/dump` 等回调；`Qdisc` 实例在初始化时把 `enqueue`/`dequeue` 函数指针复制进来，调用方不用二次解引用 `ops`。

### The Two Locks: Root Lock vs NOLOCK seqlock

发送路径的运行权由 `qdisc_run_begin()`/`qdisc_run_end()` 管理：

```c
static inline bool qdisc_run_begin(struct Qdisc *qdisc)
{
	if (qdisc->flags & TCQ_F_NOLOCK) {
		if (spin_trylock(&qdisc->seqlock))
			return true;
		/* 另一 CPU 正在跑；置 MISSED，让对方结束前再调度一次 */
		__set_bit(__QDISC_STATE_MISSED, &qdisc->state);
		return false;
	}
	...
	return !test_and_set_bit(__QDISC_STATE_SCHED, &q->state) ||
	       raw_spin_trylock(qdisc->dev_queue->qdisc_lock);
}
```

更准确地说：

- 对 locked qdisc，调用方已经持有 `qdisc->dev_queue->qdisc_lock`，`qdisc_run_begin()` 通过 `running` 标志做互斥；
- 对 `TCQ_F_NOLOCK`，用 `spin_trylock(&qdisc->seqlock)` 抢占；失败时置 `__QDISC_STATE_MISSED`，`qdisc_run_end()` 解锁后做一次全屏障检查该位，并调用 `__netif_schedule()` 重跑；
- 出队循环每轮最多发 `quota = dev_tx_weight` 个包，quota 用尽后重新挂软中断，避免单个 CPU 长时间占着发送路径。

`__qdisc_run()` 主体：

```c
void __qdisc_run(struct Qdisc *q)
{
	int quota = dev_tx_weight;
	int packets;

	while (qdisc_restart(q, &packets)) {
		if (quota < packets)
			quota = 0;
		else
			quota -= packets;
		if (!quota) {
			__netif_schedule(q);
			break;
		}
	}
}
```

其中 `qdisc_restart()` 先调 `dequeue_skb()`：它优先取 `q->gso_skb`（被驱动 requeue 回来的包），再从 qdisc 自身 `dequeue()` 取；取到后交给 `sch_direct_xmit()`。这保证了**requeue 的包在逻辑上仍是队首**，不会被新包插队。

<div style="text-align: center;">

![qdisc 锁、配额与四种调度器](../img/linux-net-qdisc-internals.svg)

</div>

<p style="text-align: center;">图 2. qdisc 内部：入队先过锁与批处理，出队受 dev_tx_weight 配额约束，驱动忙时经 requeue 回到 gso_skb；下方四个卡片分别对应 fq_codel 的流槽/CoDel、fq 的流时间戳/pacing、HTB 的类树令牌与 TBF 的单桶整形。</p>

## Classless qdisc: classless

### pfifo_fast

最早的默认 qdisc，内部是 **3 条 `sk_buff_head` FIFO**，按 `skb->priority` 的低 3 位映射到 band：

- priority 0 → 高优先级 band 0；1、2 → band 1；3-7 → band 2；
- 出队永远从高优先级 band 取，低 band 可能被饿死；
- 没有 AQM、没有公平性、没有限速；高优先级队列很容易被某条流占满。

新内核的默认 qdisc 由 `CONFIG_DEFAULT_NET_SCH` 决定，常见发行版构建为 **fq_codel**（见 `net/sched/sch_fq_codel.c` 的 `default_qdisc` 逻辑与 `net.core.default_qdisc` sysctl）。`pfifo_fast` 仍常用于对比实验或老内核。可通过 `sysctl -w net.core.default_qdisc=fq_codel` 修改新网卡的默认值，再用 `tc qdisc replace dev eth0 root fq_codel` 立即生效。

### fq_codel

`fq_codel` = **Fair Queueing + CoDel**：先用流哈希做公平排队，再对每个流做 CoDel AQM（Active Queue Management），目标是把队列驻留时间控制在几毫秒内，避免 bufferbloat。v7.2.7 的私有数据：

```c
struct fq_codel_sched_data {
	struct tcf_proto __rcu	*filter_list;
	struct fq_codel_flow	*flows;       // flows_cnt 个槽
	unsigned int		flows_cnt;     // 默认 1024
	u32			quantum;       // 默认 clamp(psched_mtu, 256, 1<<20)，通常即 MTU
	u32			memory_limit;  // 默认 32 MiB
	u32			drop_batch_size; // 默认 64
	struct codel_params	cparams;     // target=5ms, interval=100ms, ecn=true
	struct codel_stats	cstats;
	u32			memory_usage;
	u32			drop_overmemory;
	u32			drop_overlimit;
	u32			new_flow_count;
	unsigned int		new_flows_len;
	unsigned int		old_flows_len;
};
```

**入队** `fq_codel_enqueue()` 的核心：

1. 选流：`skb->priority` 若匹配 `handle:flow` 直接指定；否则如有 filter 走分类器；默认用 `reciprocal_scale(skb_get_hash(skb), flows_cnt) + 1` 映射到 1024 个槽；
2. 把当前的单调时间写入 `codel_set_enqueue_time(skb)`（`get_codel_cb(skb)->enqueue_time`），作为之后算 sojourn 的起点；
3. 记内存账：若 skb 是用 socket 发送内存（`is_skb_wmem(skb)`），不重复算进 qdisc 的 `memory_usage`，否则加 `skb->truesize`；
4. 队列超过 `limit` 包数或 `memory_limit` 字节时调用 `fq_codel_drop()`：线性扫描 1024 个 flow 的 backlog，找**当前积压最多**的流（不是随机丢 tail-drop），从它里面丢一半包（最多 `drop_batch_size=64`），同时把 `codel` 的 `count` 加上丢弃数，提前通知 CoDel；
5. 若该流此前为空，加入 `new_flows` 链表；已有则留在当前链表。

**出队** `fq_codel_dequeue()`：

- 优先服务 `new_flows`，没有才服务 `old_flows`；每个流有一个 `deficit`（初始为 quantum），每次轮到它出队就从 deficit 扣掉包长；deficit 用完若队列还有包，加一个 quantum 并把流移到 `old_flows` 尾部；
- 这样「持续发送的旧流」与「刚建立的新流」轮转，新流不会因为旧流 backlog 很长而排队过久；`quantum` 默认按网卡 MTU 取（clamp 到 256..1<<20，通常就是 MTU），保证小流至少能发完一两个包；
- 对选中的流调用 CoDel `codel_dequeue()`：先算出队首包的 **sojourn = now - enqueue_time**；只有当 sojourn 连续超过 `target`（默认 5ms）且持续时间达到 `interval`（默认 100ms）时，才进入 dropping 状态，之后按 `drop_next` 节奏丢包或做 ECN 标记；队列排空或 sojourn 恢复即退出 dropping。

CoDel 的设计重点是**抗突发**：偶发一小串包导致 sojourn 瞬时超过 5ms，并不会立刻丢包；要连续超过 `interval` 才动作，而一旦持续拥塞，`drop_next` 会按递增间隔加速丢包，把积压压回 target。开启 ECN 的流优先 `INET_ECN_set_ce()` 标 CE，不丢包；不支持 ECN 的流才丢。

调优与观测：

```bash
tc qdisc replace dev eth0 root fq_codel quantum 302 mtu 1514
tc qdisc change dev eth0 root fq_codel limit 10240 memory_limit 32m
tc -s qdisc show dev eth0
```

`tc -s` 的 `fq_codel` xstats 关键字段：

- `maxpacket`：记录到的最大 sojourn（微秒量级显示），持续走高说明 bufferbloat 仍在；
- `drop_overlimit`：超过包数 limit 丢的；`drop_overmemory`：超过字节 memory_limit 丢的；
- `ecn_mark`：ECN 标记数；`ce_mark`：ECN 拥塞经历计数；
- `new_flow_count`：新流数量，可用于发现短连接风暴；
- `memory_usage`：当前按 truesize 记的字节数；不要和 `backlog`（按包长记的字节数）混为一谈。

### fq

`fq`（fair queue + pacing）比 fq_codel 多做了一件事：**给每个包一个最早发送时间 EDT（Earliest Departure Time）**，并在流之间按字节公平调度。它也是 Google BBR 等拥塞控制常用搭配。核心私有数据：

```c
struct fq_sched_data {
	u64		offload_horizon;
	u32		quantum;               // 默认 clamp(2 * mtu, 256, 1<<20)
	u32		initial_quantum;       // 默认 min(10 * mtu, 1<<20)
	u32		flow_refill_delay;     // 默认 40ms
	u32		flow_plimit;           // 默认每流最多 100 包
	unsigned long	flow_max_rate;         // 默认 ~0UL，即每流不限速
	u64		ce_threshold;          // 默认约 4294s，相当于关闭 CE 标记
	u64		horizon;               // 默认 10s（纳秒）
	u32		orphan_mask;           // 默认 1023
	u32		low_rate_threshold;    // 默认 550000/8
	struct rb_root	*fq_root;             // 1024 个哈希槽，每槽一棵 flow 红黑树
	u8		rate_enable;           // 默认 1：允许给 TCP 打 pacing 标记
	u8		fq_trees_log;          // 默认 ilog2(1024)=10
	u8		horizon_drop;          // 默认 1：超 horizon 直接丢
	u8		prio2band[FQ_PRIO2BAND_CRUMB_SIZE]; // 2-bit 压缩的 priority→band
	u32		timer_slack;           // 默认 10us

	struct fq_perband_flows band_flows[FQ_BANDS]; // 3 个 band，各含 new/old 链与 quantum
	struct fq_flow	internal;             // 快路径暂存 flow
	struct rb_root	delayed;              // 按 time_next_packet 排序的 pacing 流
	u64		time_next_delayed_flow;
	struct qdisc_watchdog watchdog;
	u64		stat_throttled, stat_horizon_drops, stat_flows_plimit;
	/* ... */
};
```

关键结构只有两个字段需要记：

```c
struct fq_skb_cb {
	u64 time_to_send;   // 这个包最早什么时候能发（单调时钟 ns）
	u8 band;
};

struct fq_flow {
	struct rb_root		t_root;        // 流内按 time_to_send 排序的乱序包树
	struct sk_buff		*head;         // 流内按时间单调的链表头
	struct sk_buff		*tail;
	struct rb_node		fq_node;       // 在 fq_root[] 里的位置
	struct sock		*sk;           // 所属 socket（orphan 用哈希伪造）
	u32			socket_hash;
	int			qlen;
	int			credit;        // 流公平轮转的字节信用
	int			band;
	struct fq_flow		*next;         // new_flows/old_flows 轮转链
	struct rb_node		rate_node;     // 在 delayed 树里的位置
	u64			time_next_packet; // 流下一次可发时间（pacing）
};
```

**入队** `fq_enqueue()` 做的事：

1. 取 `now = ktime_get_ns()`；若 `skb->tstamp` 已有值（来自 EDT / TCP pacing / ETF），先转成 monotonic 时钟，作为 `time_to_send`；否则用 `now`；
2. 如果 `time_to_send` 比 `now + horizon` 还远（默认 10s），`horizon_drop` 打开时直接丢弃该包，防止应用或上游塞入超远时间戳造成无限排队；
3. 选流：优先按 `skb->sk`（同一 socket 的流共享 `fq_flow`）；监听 socket、TCP_CLOSE、无 socket 的转发包用 `orphan_mask` 哈希伪造一个流 key；流表按 `fq_root[hash_ptr(sk, fq_trees_log)]` 分 1024 槽，每槽是 flow 红黑树，限制每流 `flow_plimit`；
4. 时间戳单调：直接 O(1) 挂到流尾；乱序（比队尾早）则插进该流的 `t_root` 红黑树，按 `time_to_send` 排序；
5. 放 pacing 流的动作不在这里，而是出队时根据 `sk_pacing_rate`/`flow_max_rate` 决定是否把流挂进 `delayed` 树；入队只记录 `time_to_send`，只有发现某个被延迟流又来了更早的包时才调整它的 watchdog 时间。

**出队** `fq_dequeue()`：

- 先检查 `internal` 快路径，能发就直接发；
- 再按 3 个 band 的 credit 轮转：`fq_prio2band` 把 `skb->priority` 分到高/中/低三个 band，权重约 **9:3:1**（`quantum` 以 `<<16` 为单位累计和扣减），高优先级 band 获得更多发送机会但不是绝对优先；
- 选中 band 后，从 `t_root` 取 `time_to_send` 最小的流；若队首包的 `time_to_send > now` 说明还没到发送时间，不强行发包——这就是 **pacing**：把包留到最早发送时刻，而不是立刻塞给驱动；
- 所有 delayed 流里取 `time_next_packet` 最小的，`qdisc_watchdog_schedule_range_ns()` 安排 watchdog 在 `time_next_delayed_flow - timer_slack`（slack 默认 10us）唤醒；硬件支持时也可配合 ETF qdisc 把时间戳下沉到网卡；
- 流的 `credit` 用完时，把流移到该 band 的 `old_flows` 尾部并加 `quantum`，实现按字节的公平；
- 新流创建时获得 `initial_quantum`（10 * mtu）；流空闲超过 `flow_refill_delay`（默认 40ms）后再次入队，`credit` 至少补回一个 `quantum`，避免刚活跃的流一开始只拿小信用。

fq 的 `tc -s` 输出里常见：`fastpath_packets`、`throttled`（因 pacing 被延迟的次数）、`flows_plimit`（超每流包数上限）、`time_next_delayed_flow`、`horizon_drops`。若 `throttled` 很高但吞吐低，检查是否误设了 `flow_max_rate` 或 TCP pacing 速率；若 `horizon_drops` 非零，说明上游注入了过远的时间戳。

BBR + fq 是常见组合：BBR 根据带宽与 RTT 算出 pacing rate，写入 socket 的 `sk_pacing_rate`，TCP 在发包时用 `tcp_pacing_delay()` 给 `skb->tstamp` 打上最早发送时间，fq 按这个时间调度出队。**没有 fq 时时间戳可能被普通 qdisc 忽略， pacing 退化成驱动/队列的突发发送**，所以 BBR 场景建议根 qdisc 用 fq 或支持 EDT 的调度器。

### tbf

TBF（Token Bucket Filter）是经典的**单桶整形器**（内核里带一个隐式类 `1:1` 用于挂内层 qdisc，自身不做多类分类），所有包排成一条队，按令牌可用性放行。关键字段：

```c
struct tbf_sched_data {
	u32			limit;        // 队列包数上限
	u32			max_size;     // 单个包/段上限
	s64			buffer;       // 桶容量（时间单位）
	s64			mtu;
	psched_time_t		t_c;          // 上次更新时间
	psched_time_t		tokens;       // 当前令牌（ns）
	psched_time_t		tokens_raw;
	psched_time_t		tokens_raw_max;
	psched_time_t		tokens_peek;
	struct qdisc_rate_table	__rcu *R_tab;
	struct qdisc_rate_table	__rcu *P_tab; // 可选 peak 桶
	struct Qdisc		*qdisc;       // 内层 qdisc
	struct qdisc_watchdog	watchdog;
};
```

TBF 的「令牌」不是字节数，而是**时间（ns）**：

- 每个包入队时按 `qdisc_pkt_len(skb)` 与配置的 `rate`，用 `psched_l2t_ns(&q->R_tab->rate, len)` 换算成「发送这个包需要多少时间」；
- 出队时计算 `now - t_c` 期间补充的令牌（上限 `buffer`）；若令牌够抵扣队首包的 `tokens` 就发，否则 `qdisc_watchdog_schedule_ns(now + 需要等待的时间)` 等到足够再发；
- TBF 只 peek 队首，**不会跳过一个大包先发小包**，所以保序，但一个大包可能让后面的小包一起等；
- 若包长超过 `max_size`：GSO 包允许切段时先 `tbf_segment()` 切成小段再按段扣令牌；不可切的超大包直接丢；
- 可选 `peakrate` + `mtu` 配置第二个桶，限制瞬时峰值速率（常用于把大突发摊平到更平滑）；
- TBF 自己不做分类/公平，内层 `qdisc` 默认 `pfifo`；要公平队列可在 TBF 内嵌 `fq_codel`，或直接用 HTB + 子类 qdisc。

常见配置：

```bash
# 1Gbps 保证，突发 1ms（buffer=1ms 的令牌）
tc qdisc add dev eth0 root tbf rate 1gbit burst 1ms latency 10ms

# 200Mbps 限速，内层挂 fq_codel 避免 bufferbloat
tc qdisc add dev eth0 root handle 1: tbf rate 200mbit burst 32kb limit 100000
tc qdisc add dev eth0 parent 1:1 fq_codel
```

注意 TBF 的 `burst` 可以用时间表示（如 `burst 1ms`），内核会按 `rate * burst` 换算；单位混淆是常见配置错误。`tc -s qdisc` 看 `tbf` 的 `tokens` 与 `dropped`，`overlimits` 表示因令牌不足被延迟的次数。

### The 4 Schedulers at a Glance

| 调度器 | 核心目标 | 队列结构 | 丢包/延迟来源 | 适用场景 |
| :-- | :-- | :-- | :-- | :-- |
| `pfifo_fast` | 最低成本的优先级 FIFO | 3 条 FIFO | tail-drop、低优先级饥饿 | 老系统/简单测试 |
| `fq_codel` | 去 bufferbloat + 流公平 | 1024 流槽 + deficit 轮转 + CoDel | sojourn 超 target、limit/memory 超限 | 通用默认、接入网/桌面/服务器 |
| `fq` | pacing + 字节流公平 | 流哈希树 + `t_root` + `delayed` 树 + 3 band | horizon、flow_plimit、pacing 延迟 | BBR、需 EDT/pacing 的出口 |
| `tbf` | 单条管道的带宽上限 | 单 FIFO + 内层 qdisc + watchdog | 令牌不足、max_size、队列 limit | 简单限速、租户硬上限 |
| `HTB` | 层级带宽保证/借用/上限 | 类树 + tokens/ctokens + feed 链 | overlimits、类/子 qdisc 上限 | 多租户/QoS 分层 |

## Classful qdisc: classful

### HTB

HTB（Hierarchical Token Bucket）是 Linux 最常用的**层级 QoS**：类树里每个类有保证速率 `rate` 和上限 `ceil`，空闲的父类额度可以借给子类。`struct htb_class` 的核心字段：

```c
struct htb_class {
	struct Qdisc_class_common common;
	int			prio;        // 类内优先级
	u32			quantum;     // 每次轮转的字节配额
	u32			level;       // 深度
	s64			tokens;      // 保证速率桶的令牌（ns）
	s64			ctokens;     // ceil 上限桶的令牌（ns）
	s64			mbuffer;
	psched_time_t		t_c;
	struct psched_ratecfg	rate;
	u32			rate_bytes_ps;
	struct psched_ratecfg	ceil;
	u32			ceil_bytes_ps;
	/* leaf / inner 二选一 */
	struct {
		struct Qdisc	*q;        // 叶类挂的子 qdisc（默认 pfifo）
		s64		deficit;
	} leaf;
	struct htb_class	*parent;
	enum htb_cmode		cmode;      // HTB_CAN_SEND / HTB_CANT_SEND / HTB_MAY_BORROW
	/* 优先级活动树、feed 链等 */
};
```

#### 令牌怎么变

HTB 的令牌同样以**时间 ns** 记账，包长 `len` 按类的 `rate` 换算成「需要多少 ns 才能发完」：

- 每类有 `tokens`（rate 保证）和 `ctokens`（ceil 上限）两个桶；
- 每次包到达/出队时 `htb_charge_class()`：先补 `q->now - cl->t_c` 期间按 `rate`/`ceil` 产生的令牌，再按 `len` 扣除；父类如果当前够借（`HTB_CAN_SEND`），子类消耗超出自身 rate 的部分记为借用，父类 tokens 相应减少；
- 桶上限 `buffer` / `cbuffer` 防止长时间空闲攒出无限突发。

#### 类状态与激活

每个类有三种状态：

- `HTB_CAN_SEND`：tokens/ctokens 足够发队首包，或父类有额度且本类可借；
- `HTB_MAY_BORROW`：自己的 tokens 不够，但父类处于可发送状态、可以借额度；此时类被挂到父类的 `feed` 链上，由父类的发送驱动带着它走；
- `HTB_CANT_SEND`：连借都借不到，放进等待红黑树，按可发送时间排序，由 watchdog 在最近时间点唤醒。

`htb_activate()` 在包入队后把叶类激活：把自己的优先级挂到所在层级的活动树；如果父类 `MAY_BORROW` 则沿父链继续向上挂，直到遇到 `CAN_SEND` 的祖先，把它加入 root 的调度行。出队 `htb_dequeue()` 按优先级从高到低遍历层级，找到活动类后扣令牌；如果 `tokens` 不够，会根据 `ceil`/借用情况把类转入等待树并计算 `next_event`，最后设置 watchdog。

#### 一个最小多租户例子

```text
root 1: HTB rate 1gbit ceil 1gbit
 ├── class 1:10  rate 400mbit ceil 800mbit   # 租户 A
 │     └── leaf qdisc fq_codel
 ├── class 1:20  rate 300mbit ceil 800mbit   # 租户 B
 │     └── leaf qdisc fq_codel
 └── class 1:30  rate 100mbit ceil 100mbit   # 保证型租户 C
```

- 租户 A/B 各自保底 400/300 Mbit，忙时可向父类借到 800 Mbit 上限；
- 租户 C 上限锁死 100 Mbit，不能借；
- 父类总量 1 Gbit，所以借出额度不会超过物理口；
- **每个叶子都挂 `fq_codel`**，否则同一个租户内的 100 条流仍会在类内 FIFO 里互相压队、bufferbloat。

HTB 配置顺序必须先建根、再建类、最后给叶类挂子 qdisc：

```bash
tc qdisc add dev eth0 root handle 1: htb default 30
tc class add dev eth0 parent 1: classid 1:10 htb rate 400mbit ceil 800mbit
tc class add dev eth0 parent 1: classid 1:20 htb rate 300mbit ceil 800mbit
tc qdisc add dev eth0 parent 1:10 handle 10: fq_codel
tc filter add dev eth0 protocol ip parent 1:0 prio 1 u32 \
   match ip src 10.0.0.0/24 flowid 1:10
```

`default 30` 表示未分类的包进 1:30 类（若未定义则丢/进 direct queue）。常见坑：

- **只配 HTB 不挂子 qdisc**：叶类默认是 `pfifo`，同一租户多流会被 FIFO 混在一起，延迟下不来；
- **`rate` 之和超过物理带宽**：HTB 的 `rate` 是保证值，但父类 `ceil` 必须截住总量；漏配 root ceil 可能导致租户之间抢爆；
- **filter 优先级/规则顺序**：`prio` 小的先匹配；`u32`/`flower` 匹配失败会 fallthrough，想兜底用 `default` 或最后加一条 match-all filter；
- **`overlimits` 高**：说明类频繁因 ceil 或借不到令牌被延迟，调 `ceil` 或检查父类剩余额度；`drops` 则更多来自叶 qdisc 或队列上限。

### prio

最轻量的 classful qdisc：N 条 band，每条 band 挂一个子 qdisc，出队严格按 band 编号从小到大（不是权重轮转）。常用作「一个硬件队列上分出严格高/低优先级」：

```bash
tc qdisc add dev eth0 root handle 1: prio bands 3
tc qdisc add dev eth0 parent 1:1 fq_codel   # 最高优先级
tc qdisc add dev eth0 parent 1:3 fq_codel   # 最低优先级
tc filter add dev eth0 parent 1:0 protocol ip prio 1 u32 match ip dscp 46 flowid 1:1
```

`prio` 不做带宽保证，高 band 持续打满会把低 band 饿死；需要带宽隔离/借用请用 HTB。

### HFSC

HFSC（Hierarchical Fair Service Curve）支持**分层公平**与**服务曲线**（用 `m1/d1/m2` 描述短期延迟与长期带宽），适合既要低延迟（语音/游戏）又要带宽保障的场景。相比 HTB，它的配置更复杂、CPU 开销略高，且必须挂 class 与子 qdisc；多数通用场景 HTB 足够，HFSC 常用于需要严格延迟曲线的接入设备。

## ingress qdisc: Special Node for the Ingress Direction

`ingress` 只存在于接收路径，用来挂 filter/action，没有实际队列：

- `tc qdisc add dev eth0 ingress` 创建 ingress qdisc（v7.2.7 中由 `sch_ingress.c` 的 `ingress_init` 注册，handle 固定 `ffff:`）；
- `clsact` 是更常用的替代：**同时支持 ingress 与 egress 两个挂载点**，不需要单独创建 ingress qdisc：

```bash
tc qdisc add dev eth0 clsact
tc filter add dev eth0 ingress protocol ip flower dst_port 80 action drop
tc filter add dev eth0 egress protocol ip matchall \
   action mirred egress mirror dev mirror0
```

`ingress`/`clsact` 的 filter 处理后可以：

- `drop`：直接在 GRO 之后、协议栈之前丢弃（配合 `flower` 可做端口级 ACL）；
- `mirred`：镜像到另一块网卡/ifb；
- `skbedit`：改 mark/pqueue；
- `police`：限速（简单 token bucket）；
- `redirect`：重定向到另一设备或 IFB。

**入站整形**的经典做法是 IFB（Intermediate Functional Block，见 [Virtual](/docs/CS/OS/Linux/net/Virtual.md)）：

```bash
modprobe ifb numifbs=1
ip link set dev ifb0 up
tc qdisc add dev eth0 clsact
tc filter add dev eth0 ingress protocol ip matchall \
   action mirred egress redirect dev ifb0
tc qdisc add dev ifb0 root tbf rate 100mbit burst 32kb latency 50ms
```

注意 IFB 的流量走的是**egress qdisc**：重定向到 ifb0 的包从 `ifb_xmit()` 重新送进 `dev_queue_xmit()`，在 ifb0 的 root qdisc 上做整形。`ingress` qdisc 本身不缓存包，所以不要把「入站限速」理解为 ingress qdisc 内部排队。

## Classifier and Actions

qdisc 的 `enqueue()` 里若配置了 filter，会先分类：

- **classid**：`1:10` 表示句柄 1: 的第 10 号类，包进入对应类的子 qdisc；
- **filter 输入**：`u32`（匹配 IP/端口/协议字段）、`flower`（精确匹配 tunnel/vlan/五元组，硬件卸载友好）、`fw`（按 `fwmark` 匹配，常配合 iptables/nftables `MARK`）、`route`（按路由结果分类，把 `fib_result.tclassid` 映射到类）、`bpf`（eBPF 返回 classid）；
- **prio**：filter 链按 `prio` 升序匹配；同一 prio 下按类型顺序；匹配到第一个返回 classid 的 filter 为止；
- **action**：filter 可挂 action 链（`mirred`、`skbedit`、`connmark`、`pedit`、`police`、`ct` 等），`accept`/`continue`/`pipe`/`shot` 决定继续执行还是终止。

一个高频误区：**filter 匹配到 classid 后，包进入该类；如果类不存在，`htb_classify()` 返回 NULL，包可能被丢或进默认类**。改 HTB 结构时先 `tc -s class show dev eth0` 看每类 `packets/bytes/drops/overlimits`，确认包到底进了哪个类。

## Interface with User Space

`tc`（源于 iproute2）通过 rtnetlink 的 `RTM_NEWQDISC`/`RTM_NEWTCLASS`/`RTM_NEWTFILTER` 下发命令，内核 `tc_modify_qdisc()` → `qdisc_create()` → `ops->init()` 落地。常用命令：

```bash
tc qdisc show dev eth0                 # 查看 root/子 qdisc
tc qdisc show dev eth0 ingress         # 查看 ingress/clsact
tc -s qdisc show dev eth0              # 带统计
tc -s class show dev eth0              # HTB 类统计
tc -s filter show dev eth0 parent 1:   # filter 命中计数
tc qdisc replace dev eth0 root fq_codel  # 原子替换 root
```

qdisc 生命周期：

- `add` 创建；若同一位置已有 root，通常报 `File exists`，改用 `replace`；
- `change` 改参数（如 fq_codel 的 limit、quantum）；不是所有参数都支持热改；
- `delete` 删除；对 classful qdisc，删除 root 会带走整棵类和子 qdisc；
- 网卡 down 时 Linux 会清空 qdisc（`qdisc_reset()`），包被释放；这解释了「网卡闪断后 backlog 突然变 0」。

## TX Completion, Requeue and Backpressure

qdisc 不是孤立的队列，它与驱动、NAPI 构成闭环：

1. **驱动暂时发不出去**：`ndo_start_xmit()` 返回 `NETDEV_TX_BUSY`（例如 TX ring 满、硬件暂忙）；`sch_direct_xmit()` 调 `dev_requeue_skb()` 把 skb 放回 **`q->gso_skb`**（不是主队列尾），并累计 `qstats.requeues`；下一次 `dequeue_skb()` 会先从这个特殊队列取，等价于放回逻辑队首；
2. **队列被停止（XOFF）**：`netif_xmit_frozen_or_stopped(txq)` 为真时，`sch_direct_xmit()` 不再调驱动，而是重新调度 qdisc；驱动在 TX completion 里回收描述符后调用 `netif_tx_wake_queue()` 清 XOFF；
3. **BQL（Byte Queue Limits）**：现代驱动用 `netdev_tx_sent_queue()`/`netdev_tx_completed_queue()` 向 `dql` 记账（排队字节数/包数），当 `dql_avail < 0` 时置 `__QUEUE_STATE_STACK_XOFF`，发送路径看到队列 stopped 就暂停向 ring 塞包，直到 completion 把 `dql_avail` 补回来。BQL 限制的是**驱动 ring 里的在途字节**，不是 qdisc 队列长度，目的是降低排队延迟；
4. **TX completion**：驱动在 NAPI poll 中回收发送完成描述符，释放 skb，更新 BQL 和 `netdev_queue` 状态；若之前 XOFF，触发 `__netif_schedule()` 让 qdisc 继续出队。

所以遇到「发包慢」要分三层看：qdisc 是否在排队（`tc -s` 的 backlog）、驱动的发送队列是否 stopped、BQL 是否长期 `dql_avail<0`。`/sys/class/net/eth0/queues/tx-0/byte_queue_limits/limit`、`inflight` 可直接读 BQL 状态；`ethtool -S` 的 `tx_*busy/xoff` 可看驱动层。

## Bufferbloat, CoDel and Pacing

**Bufferbloat** 是「大缓冲 + 无 AQM」的延迟灾难：应用层持续发包，驱动/交换机缓冲被填满，队列入队时间从微秒涨到几百毫秒，交互延迟和 TCP RTT 一起恶化。对策分三层：

| 层 | 机制 | 作用点 |
| :-- | :-- | :-- |
| 队列字节控制 | BQL | 驱动 TX ring，避免 ring 过大 |
| 队列延迟控制 | CoDel / fq_codel | qdisc 出口，按 sojourn 丢/ECN |
| 发包节奏控制 | pacing / EDT + fq/ETF | 源端按 token 平滑发送，减少突发 |

相关推荐：

- 通用出口：`fq_codel`（默认即可），把 `target` 从 5ms 调到更小（比如 2ms）可降低延迟但略增丢包；
- BBR 或需要精确 pacing：根 qdisc 用 `fq`，必要时加 `etf` 负责把时间戳进一步下沉到硬件（需网卡支持）；
- 数据中心大带宽：`fq` + 合理 `quantum`；`quantum` 太小会让每流每轮只发一个包，CPU 升高；太大则公平性变粗；
- 低延迟交互 + 大下载共存：用 HTB 分租户，每类叶子挂 `fq_codel`，保证带宽同时控延迟；
- 不要在已经用 BQL 的现代驱动上把 `txqueuelen` 无脑调巨大；`net.core.wmem_max` 与 qdisc 队列要一起看，否则积压只是从 qdisc 换到了 socket 发送缓冲区。

## Observing Drops and Backlog

常用观测命令与口径：

```bash
tc -s qdisc show dev eth0
tc -s class show dev eth0
ss -tin | head
nstat -az TcpRetransSegs TcpExtTCPLostRetransmit
ethtool -S eth0 | grep -Ei 'drop|busy|xoff|tx_'
```

`tc -s qdisc` 关键字段：

- `qlen`：当前队列包数；`backlog`：当前队列字节数（按 `qdisc_pkt_len` 计，不等于内存占用）；
- `drops`：qdisc 主动丢的包；`overlimits`：因令牌/rate/limit 被拒或延迟的计数；
- `requeues`：驱动 `NETDEV_TX_BUSY` 退回次数；`gc`：Qdisc 被清理/重置次数；
- qdisc 特定的 xstats（如 fq_codel 的 `maxpacket`、fq 的 `throttled`）要结合 `tc -s qdisc` 的详细段看。

排障路径：

1. **队列大 + drops 高**：是队列上限/令牌限制导致；看 `backlog` 是否顶满、overlimits/drops 是否来自某个 HTB 类或 fq_codel 的 `drop_overlimit`；
2. **队列小 + 延迟高**：可能不是 qdisc，而是驱动 ring/BQL 过大（查 `txqueuelen` 与 BQL 参数）、交换机缓冲或对端拥塞；
3. **丢包但 qdisc 没 drops**：在更前面（netfilter `FORWARD`/`INPUT`、路由、邻居解析、socket 接收缓冲区）或后面驱动 `tx_dropped`；
4. **多队列网卡**：根 qdisc 往往是 `mq`，`tc -s qdisc show dev eth0` 只看到每个子队列的 qdisc；要用 `tc qdisc show dev eth0 parent ...` 看对应队列，别误以为 root 在排队；
5. **requeues 持续增长**：驱动频繁返回 `NETDEV_TX_BUSY`，通常是 TX ring 太小或驱动/硬件限速；配合 BQL 的 `limit` 调整而不是盲目加 qdisc 队列。

## Common Misconfigurations

- **在 ingress qdisc 上配 tbf**：`ingress` 不排队，tbf 不能直接挂入站；应 redirect 到 ifb0 再在 ifb0 上整形；
- **HTB 叶子不挂 fq_codel**：带宽有了但每类内多流仍然互相压队；
- **fq_codel `memory_limit` 远小于 socket 发送缓冲**：高频丢包会触发 TCP 重传；按 `truesize` 估算，不是只看 payload；
- **把 `quantum` 设得过大**：fq/fq_codel 可能一次让某流连发太多，增加其他流的抖动；
- **把 `tc qdisc ... root` 重复 add**：报错；用 `replace` 或先 `del`；
- **在容器内改 `eth0` qdisc**：实际改的是容器 veth 的发送 qdisc，宿主机 veth 对端和物理口还有各自的 qdisc；要逐跳 `tc -s qdisc` 看，别只看一端；
- **忽略硬件队列/驱动**：netdev 多队列时 `mq` 之上每个队列独立；全局带宽要靠 HTB（挂在 mq 子队列或 IFB）或交换机/云厂商限速配合，单挂一个 root 可能只作用于一个队列。


## Classifier Internals: Flower, U32 and BPF

前面把 qdisc 当选排队列看，真正决定“这个包去哪个 class / 是否 drop / 是否 redirect”的是挂在 qdisc 或 `clsact` 上的 **classifier + action**。tc 的过滤链按 `tcf_proto` 的 `prio` 升序排列，每个 proto 有一个类型（flower/u32/bpf/route/matchall 等）；`tcf_classify()` 依次调用 `tp->classify()`，命中且 action 返回 `TC_ACT_UNSPEC` 时继续下一个 proto，返回其他 `TC_ACT_*` 或 classid 时终止。

```text
skb -> qdisc enqueue / sch_clsact
        -> tcf_classify(prio 1: flower) -> match -> actions (ok/pipe/reclassify/drop)
                         | no match
                         v
                  tcf_classify(prio 2: u32) -> ...
                         |
                         v
                  tcf_classify(prio n: bpf direct-action) -> TC_ACT_SHOT / REDIRECT
```

### Flower：mask + key 的哈希分类器

`cls_flower` 的核心是 `fl_flow_mask` 与 `fl_flow_key`：安装时把用户给的字段（netlink 属性）解析成 flow keys，并生成“哪些字段参与匹配”的 mask；运行时 `fl_classify()` 用 `skb_flow_dissect()` 从包中提取同一组字段，应用 mask 后到每个 mask 对应的哈希表查条目。

```c
// net/sched/cls_flower.c
TC_INDIRECT_SCOPE int fl_classify(struct sk_buff *skb,
				  const struct tcf_proto *tp,
				  struct tcf_result *res)
{
	struct cls_fl_head *head = rcu_dereference_bh(tp->root);
	bool post_ct = qdisc_skb_cb(skb)->post_ct;
	u16 zone = tc_skb_cb(skb)->zone;
	struct fl_flow_key skb_key;
	struct fl_flow_mask *mask;
	struct cls_fl_filter *f;

	list_for_each_entry_rcu(mask, &head->masks, list) {
		flow_dissector_init_keys(&skb_key.control, &skb_key.basic);
		fl_clear_masked_range(&skb_key, mask);

		skb_flow_dissect_meta(skb, &mask->dissector, &skb_key);
		/* skb_flow_dissect() does not set n_proto in case an unknown
		 * protocol, so do it rather here.
		 */
		skb_key.basic.n_proto = skb_protocol(skb, false);
		skb_flow_dissect_tunnel_info(skb, &mask->dissector, &skb_key);
		skb_flow_dissect_ct(skb, &mask->dissector, &skb_key,
				    fl_ct_info_to_flower_map,
				    ARRAY_SIZE(fl_ct_info_to_flower_map),
				    post_ct, zone);
		skb_flow_dissect_hash(skb, &mask->dissector, &skb_key);
		skb_flow_dissect(skb, &mask->dissector, &skb_key,
				 FLOW_DISSECTOR_F_STOP_BEFORE_ENCAP);

		f = fl_mask_lookup(mask, &skb_key);
		if (f && !tc_skip_sw(f->flags)) {
			*res = f->res;
			return tcf_exts_exec(skb, &f->exts, res);
		}
	}
	return -1;
}
```

读源码要抓住几个设计点：

- **mask 而不是逐条遍历**：同一个 mask 的 filter 共享一个 rhashtable；不同 mask 按 `masks` 链表依次尝试，所以 filter 的字段组合越分散，每个包要做的 dissect 次数越多。生产上把常匹配的字段组合收敛（如统一 `ip_proto + dst_port + src_ip`），能让热路径只命中一个 mask；
- **`FLOW_DISSECTOR_F_STOP_BEFORE_ENCAP`**：外层匹配（VXLAN 外层 UDP）在此停止，不继续解内层；要匹配隧道内层需要设置 `TCA_FLOWER_KEY_ENC_*` 字段并让 dissector 解析 `skb_tunnel_info`/encap 头，`encap` 与 `encap_eth` 是不同层；
- **conntrack 与 meta**：`skb_flow_dissect_ct()` 读 conntrack 状态/zone（需要 `ct_state`/`ct_zone`），`skb_flow_dissect_meta()` 读 `skb->mark` 等 tc 元数据；所以同一个 flower 规则在 ingress（未 conntrack）与 post-conntrack 位置效果不同；
- **`tc_skip_sw()`**：`skip_sw` 条目只在硬件 offload 时生效，软件路径直接跳过；`skip_hw` 相反；`hw` 允许两者，但应检查 `tc -s filter` 的 `offload` 标记；
- **匹配字段覆盖范围**：L2（dst/src MAC、eth_type、vlan_id）、L3（ip/ipv6 地址、tos、ttl）、L4（tcp/udp/sctp/icmp 端口、flags）、封装（enc_*）、隧道（tun_id）、meta（mark、priority、skb hash、ct state），以及 MPLS/ARP 等；不是所有字段组合都支持硬件，写完先 `tc filter get` 看 `in_hw`。

### U32：选择器与哈希链表

`cls_u32` 是经典的多层选择器：每条规则用 `tc_u32_sel` 描述若干 `tc_u32_key`（32 位 mask/value，配合 `offshift`/`offmask` 定位到 skb 的某个偏移），匹配到后用 `ht_down` 进入子哈希表，或用 `flowid`/action 结束。内核为每个 `(prio, handle)` 维护 `tc_u_hnode` 哈希桶：

```c
// net/sched/cls_u32.c
struct tc_u_hnode {
	struct tc_u_hnode __rcu	*next;
	u32			handle;
	u32			prio;
	struct tc_u_common	*tp_c;
	int			refcnt;
	unsigned int		divisor;
	unsigned int		flags;
	/* The 'ht' field MUST be the last field in structure to allow for
	 * more entries allocated at end of structure.
	 */
	struct tc_u_knode __rcu	*ht[];
};

struct tc_u_common {
	struct tc_u_hnode __rcu	*hlist;
	void			*ptr;
	refcount_t		refcnt;
	struct idr		handle_idr;
	struct hlist_node	hnode;
	long			knodes;
};
```

`u32_classify()` 先算 `skb_network_offset(skb)`，从 `ht->ht[sel]` 取桶；每个 knode 用 `n->sel.keys[i].mask` 对 skb 对应偏移做 `(value & mask) == key` 比较；匹配后若 `knode->ht_down` 非空则把下层选择器压栈继续，最多 `TC_U32_MAXDEPTH` 层，溢出直接丢包或返回未命中。`u32` 的优点是偏移灵活（甚至匹配 TCP flags、DNS payload），缺点是规则多了会线性扫描同一桶，且手写偏移易错。示例：

```bash
tc qdisc add dev eth0 root handle 1: htb default 30
tc class add dev eth0 parent 1: classid 1:10 htb rate 100mbit ceil 200mbit
tc filter add dev eth0 protocol ip parent 1: prio 1 u32 \
  match ip protocol 6 0xff match ip dport 443 0xffff flowid 1:10
tc filter add dev eth0 parent 1: prio 2 u32 \
  match u16 0x0800 0xffff at 12 match u8 0x06 0xff at 23 flowid 1:10
```

`at 12` 是相对网络层偏移的 eth_type 位置（偏移计算由 `skb_network_offset()` 加 `node->sel.offshift` 得到），写复杂规则前先用 `tc filter add ... action ok` + `tc -s filter` 确认命中数，不要一上来就挂丢包 action。

### BPF Classifier and Action

`cls_bpf` 把 BPF 程序当作 classifier，分两种模式：

- **classid 模式（`exts_integrated=false`）**：程序返回 0 表示不匹配、返回 classid 表示选择 class，或返回 `-1` 使用 `prog->res`（tc 命令行指定 `flowid`）；适合传统 `htb` 分类；
- **direct-action 模式（`exts_integrated=true`，`tc ... bpf ... direct-action` / `da`）**：程序返回 `TC_ACT_*` 操作码，qdisc 直接执行 action，不再需要单独的 `action` 块。此时 `cls_bpf_classify()` 把 `skb` 交给 `tcf_exts` 前已经解释 opcode。

```c
// net/sched/cls_bpf.c
TC_INDIRECT_SCOPE int cls_bpf_classify(struct sk_buff *skb,
				       const struct tcf_proto *tp,
				       struct tcf_result *res)
{
	struct cls_bpf_head *head = rcu_dereference_bh(tp->root);
	bool at_ingress = skb_at_tc_ingress(skb);
	struct cls_bpf_prog *prog;
	int ret = -1;

	list_for_each_entry_rcu(prog, &head->plist, link) {
		int filter_res;

		qdisc_skb_cb(skb)->tc_classid = prog->res.classid;

		if (tc_skip_sw(prog->gen_flags)) {
			filter_res = prog->exts_integrated ? TC_ACT_UNSPEC : 0;
		} else if (at_ingress) {
			/* It is safe to push/pull even if skb_shared() */
			__skb_push(skb, skb->mac_len);
			filter_res = bpf_prog_run_data_pointers(prog->filter, skb);
			__skb_pull(skb, skb->mac_len);
		} else {
			filter_res = bpf_prog_run_data_pointers(prog->filter, skb);
		}
		if (unlikely(!skb->tstamp && skb->tstamp_type))
			skb->tstamp_type = SKB_CLOCK_REALTIME;

		if (prog->exts_integrated) {
			res->class   = 0;
			res->classid = TC_H_MAJ(prog->res.classid) |
				       qdisc_skb_cb(skb)->tc_classid;

			ret = cls_bpf_exec_opcode(filter_res);
			if (ret == TC_ACT_UNSPEC)
				continue;
			break;
		}

		if (filter_res == 0)
			continue;
		if (filter_res != -1) {
			res->class   = 0;
			res->classid = filter_res;
		} else {
			*res = prog->res;
		}

		ret = tcf_exts_exec(skb, &prog->exts, res);
		if (ret < 0)
			continue;

		break;
	}

	return ret;
}
```

`cls_bpf` 的几点语义：

- **ingress 位置会 push/pop `skb->mac_len`**，让 BPF 程序看到从以太网头开始的完整帧；egress 位置看到的是网络层起始（`skb->data` 已在 IP 头），所以同一程序在 `clsact ingress` 与 `htb` egress 解析偏移不同；
- **`exts_integrated` 下 `classid = prog->res.classid` 的主句柄 + `tc_classid` 的次句柄**：direct-action 程序可以通过写 `__sk_buff->tc_classid` 影响次句柄，同时返回 `TC_ACT_*` 决定最终动作；返回 `TC_ACT_UNSPEC` 继续下一条 prog，`TC_ACT_OK/PIPE/RECLASSIFY/REDIRECT` 交给 action 链，`TC_ACT_SHOT` 丢包；
- **`act_bpf`**（`tc actions add action bpf ...`）是纯 action 版本，不承担分类，只作为 `action bpf` 挂在 filter 后：

```c
// net/sched/act_bpf.c
	switch (filter_res) {
	case TC_ACT_PIPE:
	case TC_ACT_RECLASSIFY:
	case TC_ACT_OK:
	case TC_ACT_REDIRECT:
		action = filter_res;
		break;
	case TC_ACT_SHOT:
		action = filter_res;
		qstats_cpu_drop_inc(prog->common.cpu_qstats);
		break;
	case TC_ACT_UNSPEC:
		action = prog->tcf_action;
		break;
	default:
		action = TC_ACT_UNSPEC;
		break;
	}
```

注意它把未知返回值映射为 `TC_ACT_UNSPEC`，并由 `prog->tcf_action` 决定默认动作；所以 BPF 程序只应返回 `TC_ACT_*` 常量，不要用自定义负值，否则会被吞成 UNSPEC。

三种分类器怎么选：

| 维度 | flower | u32 | cls_bpf / act_bpf |
| --- | --- | --- | --- |
| 主要用途 | 标准五元组/隧道/ct 五元组匹配 | 任意偏移的固定字段匹配 | 需要状态、map、封装解析的自定义逻辑 |
| 硬件 offload | 支持最广（switchdev/网卡） | 部分支持 | 通常不支持（取决于厂商） |
| 规则数量 | 哈希查找，适合大量流 | 同桶线性，适合少量精确规则 | 程序内可查 map，扩展性取决于设计 |
| 调试 | `tc -s filter` 命中/字节数 | 同左 + 偏移易错 | `bpftool prog trace`、perf、程序计数器 |
| 注意 | mask 爆炸、encap 层次 | 偏移硬编码、深度上限 | 返回值语义、ingress/egress 数据指针差异 |

<div style="text-align: center;">

![Qdisc P2：分类器链、CAKE、netem 与 EDT/BQL](../img/linux-net-qdisc-p2.svg)

</div>

<p style="text-align: center;">图 3. Qdisc P2 深化：tcf_proto 链上的 flower/u32/BPF 分类与 action 裁决，CAKE 的 tin/flow/COBALT，netem 的延迟/丢失/乱序模型，以及 ETF/EDT 与 BQL 在发送队列上的时间与字节双重约束。</p>

## CAKE: Shaping, Diffserv and COBALT

CAKE 是“一个 qdisc 取代 fq_codel + tbf + 分类器”的一体化方案：发送侧按 **tin（优先级/业务）→ flow（流）→ COBALT 队列管理** 分层，内置整形器 paced by `time_next_packet`，可以在没有交换机/网卡队列管理的情况下同时做公平队列、AQM 和带宽整形。

```c
// net/sched/sch_cake.c
enum {
	CAKE_FLAG_OVERHEAD	   = BIT(0),
	CAKE_FLAG_AUTORATE_INGRESS = BIT(1),
	CAKE_FLAG_INGRESS	   = BIT(2),
	CAKE_FLAG_WASH		   = BIT(3),
	CAKE_FLAG_SPLIT_GSO	   = BIT(4)
};
```

`cake_sched_data` 的核心字段对应三个维度：

| 字段 | 作用 | 调参入口 |
| --- | --- | --- |
| `tins` / `tin_cnt` | diffserv tin 数组；`diffserv3`/`diffserv4`/`diffserv8`/`besteffort` 决定从 DSCP 到 tin 的映射 | `diffserv4`、`diffserv3`、`besteffort` |
| `buffer_used` / `buffer_max` / `buffer_limit` | 全局字节预算；每 tin/flow 占用同一池，背压从 `overflow_heap` 淘汰 | `memory_limit`、`memlimit` |
| `time_next_packet` / `rate_ns` / `rate_shft` | 整形器的下一个可发送时间与速率定点表示 | `bandwidth`、`besteffort`、`autorate_ingress` |
| `avg_peak_bandwidth` / `avg_packet_interval` | 空闲期探测可用带宽，自动调整 `bandwidth`（autorate） | `autorate_ingress`、`ingress` |
| `overflow_heap` | 内存预算超限时按最久/最大队列回收的内部堆 | 无需调参，由 `memory_limit` 间接控制 |
| `watchdog` | 按整形时间重新调度 qdisc | 自动 |

CAKE 的三个关键机制：

1. **COBALT 而不是纯 CoDel**：每 flow 的 `cobalt_vars` 同时跑 CoDel（基于 sojourn time 的 drop/mark）与 BLUE（基于丢包/队列变化的随机标记）；`cobalt_control()` 用 `interval / sqrt(count)` 计算 next drop，源码用 `rec_inv_sqrt` 缓存避免 `sqrt()`；`cobalt_ecn` 时用 ECN 标记代替丢包，减少重传；
2. **flow 隔离与 hash 输入**：flow 默认按五元组哈希（可加 `nat` 做 dual-srchost/dual-dsthost 以支持内网多主机公平）；`ack-filter` 需要识别 TCP ACK（`tcp_ack_filter`），对 ACK 做压缩，改善下行 ACK 瓶颈；`nat` 的 dual-srchost/dual-dsthost 让内网多主机经过 NAT 后仍按原始主机公平；
3. **整形与队列联动**：`cake_dequeue()` 按 `tin_order` 轮转 tin，在每个 tin 里按 flow 轮转；若到 `time_next_packet` 还早则返回 NULL 并武装 `qdisc_watchdog`，而不是靠软件 sleep；这使 CAKE 可以作为 root qdisc 直接限速，不再叠加 tbf/htb。

常用配置与排障：

```bash
# 1Gbps 出口，按 DSCP 分 4 档，开启 ECN，ACK 过滤，overhead 修正
tc qdisc replace dev eth0 root cake bandwidth 1gbit diffserv4 no-split-gso \
   overhead 14 mpu 84 ack-filter nat dual-srchost
tc -s qdisc show dev eth0
# 关注：backlog、memory_used、drops、ecn_marks、tin 统计、avg_peak_bandwidth
# 仅做 bufferbloat 控制不强制限速：besteffort + memory_limit
tc qdisc replace dev eth0 root cake besteffort memory_limit 32mb
```

常见坑：**带宽填得比实际链路高** 会让 CAKE 自认无拥塞、队列不排队，拖影依旧；**GSO 不拆**（`no-split-gso`）时单个 GSO skb 按最大包计时，整形粒度变粗，需要更精确的 pacing 时去掉该选项；**ingress mode** 只能做入口整形且依赖 `ifb` 重定向，别在 root egress 误用 `ingress`；`overhead` 必须包含以太网 FCS/前导码/VLAN/隧道头，否则小包场景实际速率偏低。

## Netem: Delay, Loss and Reorder

netem 是网络损伤模拟与延迟注入的标准工具。它的核心不在“sleep”，而是 **时间戳队列**：入队时计算每个 skb 的 `time_to_send`，按时间顺序组织，出队时只放行到期包；`watchdog` 在最早到期时间唤醒 qdisc。

```c
// net/sched/sch_netem.c
static int netem_enqueue(struct sk_buff *skb, struct Qdisc *sch,
			 struct sk_buff **to_free)
{
	struct netem_sched_data *q = qdisc_priv(sch);
	/* We don't fill cb now as skb_unshare() may invalidate it */
	struct netem_skb_cb *cb;
	struct sk_buff *skb2 = NULL;
	struct sk_buff *segs = NULL;
	unsigned int prev_len = qdisc_pkt_len(skb);
	int count = 1;

	/* Do not fool qdisc_drop_all() */
	skb->prev = NULL;

	/* Random duplication */
	if (q->duplicate && skb->tc_depth == 0 &&
	    q->duplicate >= get_crandom(&q->dup_cor, &q->prng)) {
		++count;
		WRITE_ONCE(q->duplicated, q->duplicated + 1);
	}

	/* Drop packet? */
	if (loss_event(q)) {
		if (q->ecn && INET_ECN_set_ce(skb)) {
			WRITE_ONCE(q->ecn_marked, q->ecn_marked + 1);
		} else {
			WRITE_ONCE(q->dropped, q->dropped + 1);
			--count;
		}
	}
```

`netem_sched_data` 里几组字段对应不同功能：

| 功能 | 字段/模型 | 行为 |
| --- | --- | --- |
| 固定/随机延迟 | `latency`、`jitter`、`delay_cor`、`delay_dist` | `tabledist()` 查分布表（`delay_dist`）或按 `jitter` 均匀随机；`delay_cor` 做相邻包相关 |
| 丢失 | `loss`、`loss_cor`、`loss_model` | `CLG_RANDOM` 独立随机、`CLG_4_STATES` 四状态（好/坏 × 突发/间隔）模拟突发丢包、`CLG_GILB_ELL` 两状态 Gilbert-Elliot；`loss 10% 25%` 的第二个数是相关/突发概率 |
| 重复 | `duplicate`、`dup_cor` | 克隆 skb 重新从 root qdisc 入队，`tc_depth` 防止递归重复 |
| 损坏 | `corrupt`、`corrupt_cor` | 先线性化/校验和软件化，再随机翻转 1 bit；GSO 包先分段 |
| 乱序 | `reorder`、`reorder_cor`、`gap` | 以 `gap` 个包为周期，按概率把包插入“延迟队列”而非顺序队列；`gap=0` 时不乱序，`gap` 是每隔多少个包制造一次乱序机会 |
| 限速 | `rate`、`packet_overhead`、`cell_size`、`cell_overhead`、`slot` | 用 TBF 风格的时间记账；`slot` 按包数/字节数把多个包聚合为一个发送窗口，便于模拟无线帧聚合 |
| 队列上限 | `sch->limit`（`limit` 参数） | 超过直接 `NET_XMIT_DROP`；`qdisc_qstats_backlog_inc` 与 `dropped` 统计 |

注意几处源码与用户态参数的对应：

- `loss 30% 25%`：`loss` 是基础丢包率，`loss_cor` 是相邻包相关概率（`get_crandom()` 生成相关随机数），4 状态模型还用 `a1..a4` 四个转移概率，参数更多时需显式 `loss state`（或 `loss gemodel`）；不要用独立丢包的直觉解释 `tc -s` 中的突发 drop 分布；
- `delay 100ms 10ms 25%`：`latency=100ms`、`jitter=10ms`、`delay_cor=25%`；`distribution` 文件给 `disttable` 时 `tabledist()` 用表查，表项会归一化，`jitter` 仍作为缩放尺度；
- `reorder 25% 50%`：`reorder=25%`、`reorder_cor=50%`、`gap` 由 `gap` 参数指定（默认 0 时不乱序），`tc` 命令的 `reorder` 与 `gap` 必须同时理解；
- `corrupt` 对 GSO 大包会先调用 `netem_segment()` 拆段，避免校验和/线性化只作用在大包头上；这也是 netem 模拟损坏时吞吐会突然下降的原因；
- **offload 开启时 netem 不能放在硬件队列之后**：netem 是软件 qdisc，若网卡有硬件队列，包在 netem 之后仍会被合并/直发；做准确延迟测试时要确认 `tc qdisc show` 看得到 netem 且在 root/egress，必要时关 GSO/GRO 或使用 `veth`/`tbf` 组合。

排障命令直接看统计：

```bash
tc qdisc add dev eth0 root handle 1: netem delay 50ms 10ms loss 1% duplicate 0.5% corrupt 0.1% reorder 25% 50% limit 1000
tc qdisc show dev eth0
tc -s qdisc show dev eth0               # dropped/overlimits/requeues/backlog
tc -s -d qdisc show dev eth0            # 展开 netem 详细统计（取决于 iproute2）
ping -n 100 192.0.2.10 | tail -3        # 看延迟分布与丢包是否与配置一致
```

## EDT, ETF and Pacing

**EDT（Earliest Departure Time）** 不是某个 qdisc 的私有机制，而是内核统一的发送时间语义：skb 上的 `skb->tstamp` 可以是“期望最早发送时间”，应用通过 `SO_TXTIME` + `SCM_TXTIME` 或 `sendmsg()` 设置，TCP 则通过 `sk_pacing_rate` 由内核为每个 skb 分配 pacing 时间。支持它的 qdisc 有 `fq`（pacing）、`etf`（按时间排序的严格调度）和 `taprio`（时间感知整形）。

`sch_etf` 实现最简单的 EDT 调度：所有 skb 按 `skb->tstamp` 插入红黑树 `head`，出队时取最早节点；如果当前时间早于 txtime，用 `watchdog` 等到期；如果已过期（miss deadline），按 `skip_sock_check` 与统计决定是否丢弃/放行。核心数据与校验：

```c
// net/sched/sch_etf.c
struct etf_sched_data {
	bool skip_sock_check;
	int clockid;
	int queue;
	s32 delta; /* in ns */
	ktime_t last; /* The txtime of the last skb sent to the netdevice. */
	struct rb_root_cached head;
	struct qdisc_watchdog watchdog;
	ktime_t (*get_time)(void);
};
```

```c
// net/sched/sch_etf.c
	if (qopt->clockid < 0) {
		NL_SET_ERR_MSG(extack, "Dynamic clockids are not supported");
		return -ENOTSUPP;
	}

	if (qopt->clockid != CLOCK_TAI) {
		NL_SET_ERR_MSG(extack, "Invalid clockid. CLOCK_TAI must be used");
		return -EINVAL;
	}

	if (qopt->delta < 0) {
		NL_SET_ERR_MSG(extack, "Delta must be positive");
		return -EINVAL;
	}
```

EDT/ETF 的关键点：

- **时钟必须是 `CLOCK_TAI`**（不是 `CLOCK_REALTIME`/`CLOCK_MONOTONIC`），因为硬件 TX 时间戳/PHC 通常对齐 TAI；`delta` 是提前量：驱动需要 prep 时间，应用把 txtime 设得比实际发送时间早不足 `delta` 时 ETF 会调整或视为过期；
- **`skip_sock_check`**：默认 ETF 要求 skb 有 `sk`、`sock_flag(sk, SOCK_TXTIME)` 且 `sk->sk_clockid == q->clockid`，否则丢包；打开 `skip_sock_check` 后跳过此校验，适合转发/容器内没有本地 socket 的流量，但要自行保证 txtime 合法；
- **etf 与 fq 的分工**：`fq` 按 `sk_pacing_rate` 做平滑 pacing，允许一定并发（`maxrate`/`horizon`）；`etf` 不做速率整形，只做严格时间排序，适合 TSN/工业控制/多队列时间同步，通常 `taprio` 管门控、`etf` 管每队列顺序、`fq` 管最佳努力流 pacing；
- **TCP pacing**：`tcp_pacing` 由拥塞窗口与 RTT 计算 `sk_pacing_rate`，在 `tcp_transmit_skb()` 时为 skb 打上 txtime，经 `fq`/`etf` 后自然分散；若 qdisc 不支持 EDT，skb 的 `tstamp` 仍可能有值但不会被调度，应用会看到突发；
- **观测**：`tc -s qdisc show dev eth0` 的 `etf` 段看 `gt_ovr`（过期）、`bytes`/`packets`；`strace -e setsockopt` 确认 `SO_TXTIME` 成功；`ethtool -T eth0` 看硬件 TX 时间戳能力。

## BQL and Dynamic Queue Limits

**BQL（Byte Queue Limits）** 解决的是“驱动发送环里塞了太多包，导致 qdisc 失去调度能力”的问题：如果 NIC 驱动把几百 KB 的包都塞进 TX ring/descriptor，qdisc 的 fq_codel/pacing 根本看不到队列，队列延迟转移到硬件里。BQL 让驱动在 `ndo_start_xmit` 路径上报“已提交字节”和“已完成字节”，内核据此自动计算 `limit`，当 in-flight 超过 `limit` 时调用 `netif_tx_stop_queue()` 让 qdisc 停发，等 completion 再唤醒。

驱动通常这样配对调用：

```c
// include/linux/netdevice.h
static inline bool __netdev_tx_sent_queue(struct netdev_queue *dev_queue,
					  unsigned int bytes,
					  bool xmit_more)
{
	if (xmit_more) {
#ifdef CONFIG_BQL
		dql_queued(&dev_queue->dql, bytes);
#endif
		return netif_tx_queue_stopped(dev_queue);
	}
	netdev_tx_sent_queue(dev_queue, bytes);
	return true;
}
```

`netdev_tx_sent_queue()` 在提交字节后比较 `dql->num_queued - dql->num_completed` 与 `dql->limit`，超限时 `netif_tx_stop_queue()`；`xmit_more=true` 时先只记账，等最后一个包 `xmit_more=false` 时统一判断，避免同一 batch 内反复 stop/wake。`netdev_tx_completed_queue()` 在 TX completion 中断里调 `dql_completed()`：

```c
// lib/dynamic_queue_limits.c
void dql_completed(struct dql *dql, unsigned int count)
{
	unsigned int inprogress, prev_inprogress, limit;
	unsigned int ovlimit, completed, num_queued;
	unsigned short stall_thrs;
	bool all_prev_completed;

	num_queued = READ_ONCE(dql->num_queued);
	/* Read stall_thrs in advance since it belongs to the same (first)
	 * cache line as ->num_queued. This way, dql_check_stall() does not
	 * need to touch the first cache line again later, reducing the window
	 * of possible false sharing.
	 */
	stall_thrs = READ_ONCE(dql->stall_thrs);

	/* Can't complete more than what's in queue */
	BUG_ON(count > num_queued - dql->num_completed);

	completed = dql->num_completed + count;
	limit = dql->limit;
	ovlimit = POSDIFF(num_queued - dql->num_completed, limit);
	inprogress = num_queued - completed;
	prev_inprogress = dql->prev_num_queued - dql->num_completed;
	all_prev_completed = AFTER_EQ(completed, dql->prev_num_queued);

	if ((ovlimit && !inprogress) ||
	    (dql->prev_ovlimit && all_prev_completed)) {
		/*
		 * Queue considered starved if:
		 *   - The queue was over-limit in the last interval,
		 *     and there is no more data in the queue.
		 *  OR
		 *   - The queue was over-limit in the previous interval and
		 *     when enqueuing it was possible that all queued data
		 *     had been consumed.  This covers the case when queue
		 *     may have becomes starved between completion processing
		 *     running and next time enqueue was scheduled.
		 *
		 *     When queue is starved increase the limit by the amount
		 *     of bytes both sent and completed in the last interval,
		 *     plus any previous over-limit.
		 */
		limit += POSDIFF(completed, dql->prev_num_queued) +
		     dql->prev_ovlimit;
		dql->slack_start_time = jiffies;
		dql->lowest_slack = UINT_MAX;
	} else if (inprogress && prev_inprogress && !all_prev_completed) {
		/*
		 * Queue was not starved, check if the limit can be decreased.
		 * A decrease is only considered if the queue has been busy in
		 * the whole interval (the check above).
		 *
		 * If there is slack, the amount of excess data queued above
		 * the amount needed to prevent starvation, the queue limit
		 * can be decreased.  To avoid hysteresis we consider the
		 * minimum amount of slack found over several iterations of the
		 * completion routine.
		 */
		unsigned int slack, slack_last_objs;

		/*
		 * Slack is the maximum of
		 *   - The queue limit plus previous over-limit minus twice
		 *     the number of objects completed.  Note that two times
		 *     number of completed bytes is a basis for an upper bound
		 *     of the limit.
		 *   - Portion of objects in the last queuing operation that
		 *     was not part of non-zero previous over-limit.  That is
		 *     "round down" by non-overlimit portion of the last
		 *     queueing operation.
		 */
		slack = POSDIFF(limit + dql->prev_ovlimit,
		    2 * (completed - dql->num_completed));
		slack_last_objs = dql->prev_ovlimit ?
		    POSDIFF(dql->prev_last_obj_cnt, dql->prev_ovlimit) : 0;

		slack = max(slack, slack_last_objs);

		if (slack < dql->lowest_slack)
			dql->lowest_slack = slack;

		if (time_after(jiffies,
			       dql->slack_start_time + dql->slack_hold_time)) {
			limit = POSDIFF(limit, dql->lowest_slack);
			dql->slack_start_time = jiffies;
			dql->lowest_slack = UINT_MAX;
		}
	}

	/* Enforce bounds on limit */
	limit = clamp(limit, dql->min_limit, dql->max_limit);

	if (limit != dql->limit) {
		dql->limit = limit;
		ovlimit = 0;
	}
```

BQL 的自适应逻辑可以概括为：

- **`limit` 初始值**由驱动按 `min_limit`/`max_limit` 与 `dql->limit` 配置，并在每次 completion 时调整：如果上一轮队列曾经 over-limit 且完成时空了（starved），说明限得太死，**增大 limit**；如果队列一直有 in-progress、没有饥饿，且存在 slack（超过维持流水线所需的多余字节），**减小 limit**；
- **`slack_hold_time` 与 `lowest_slack`** 构成迟滞窗口，避免每个 completion 抖动改 limit；
- **`adj_limit = limit + completed`** 允许驱动用“调整后的阈值”判断，不会因为完成计数回绕或并发读写产生竞争；`dql->num_queued`/`num_completed` 只增不减（u32 回绕由差值宏处理）；
- **BQL 只限制 in-flight 字节，不丢弃包**：队列停住后包留在 qdisc（fq_codel 等），由 qdisc 做 AQM；如果驱动没有调用 `netdev_tx_sent_queue()`/`completed_queue()`，BQL 完全不生效（`ethtool -S` 里常看到没有 queue stop 统计）。

观测接口在 sysfs：

```bash
for f in /sys/class/net/eth0/queues/tx-0/byte_queue_limits/{limit,inflight,min,max,hold_time}; do echo -n "$f: "; cat $f; done
ethtool -S eth0 | grep -Ei 'busy|stop|wake|restart|tx-queue'
tc -s qdisc show dev eth0     # 看 qdisc 是否因 netif_tx_stop 积累 backlog
```

如果 `tc -s qdisc` 显示 `requeues` 高且 `ethtool -S` 的 `tx_busy`/`queue_stop` 持续增长，说明 BQL 或 ring 太小把驱动喂不饱：先看 `inflight` 是否长期贴住 `limit`，再决定增大 ring（`ethtool -G`）、提高 `txqueuelen` 或调整 `byte_queue_limits/limit`（需要驱动支持 sysfs 写）。BQL 调小能降低延迟但可能降低小包吞吐，调大则相反；生产上先用默认自适应，只在确认 NIC completion 延迟或虚拟化 vCPU 抢占导致饥饿时再介入。


## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [Offload](/docs/CS/OS/Linux/net/Offload.md) — GSO/GRO 与校验和卸载
- [Device](/docs/CS/OS/Linux/net/Device.md) — queue stop/wakeup 与驱动发送路径
- [UDP](/docs/CS/OS/Linux/net/UDP.md) — UDP GSO/GRO
- [路由子系统：FIB、规则与 PMTU](/docs/CS/OS/Linux/net/Route.md)
- [邻居子系统与 ARP/NDP](/docs/CS/OS/Linux/net/Neighbor.md)
- [虚拟网络设备：veth、bridge、ifb、tun](/docs/CS/OS/Linux/net/Virtual.md)
- [SKB 与内存](/docs/CS/OS/Linux/net/SKB.md)
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md)

## References

1. [Linux 内核文档：Traffic Control](https://docs.kernel.org/networking/sched/index.html)
2. [Linux 内核文档：fq_codel、fq、tbf、HTB、etf](https://docs.kernel.org/networking/sched/qdiscs.html)
3. [Linux Advanced Routing & Traffic Control HOWTO](https://lartc.org/howto/)
4. [Bufferbloat 项目：CoDel 与 fq_codel](https://www.bufferbloat.net/projects/codel/wiki/)
5. [Linux v7.2.7 source：net/sched/sch_generic.c、sch_fq_codel.c、sch_fq.c、sch_tbf.c、sch_htb.c、include/net/sch_generic.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
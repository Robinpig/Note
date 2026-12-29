## Introduction

TCP 的三件“异步工作”——**超时重传、延迟 ACK、保活/探测**——不发生在 `tcp_sendmsg()` 或收包软中断里，而是由内核定时器在若干 jiffies 之后把控制权交回来。理解定时器体系，才能回答这些问题：

- 为什么 `tcp_retransmit_timer` 与 `icsk_delack_timer` 是两个独立的 `timer_list`，共享 `icsk_pending` 状态却互不阻塞？
- 为什么 RTO 退避后 `icsk_rto << icsk_backoff` 会被上限截断？
- 为什么 `tcp_write_timer()` 发现 socket 被用户锁住时不当场处理，而是挂 `TCP_WRITE_TIMER_DEFERRED`？
- TLP（Tail Loss Probe）、RACK 重排超时、零窗口探测定时器怎么和经典超时重传共用一个 `tcp_retransmit_timer`？
- keepalive、FIN_WAIT2、TIME_WAIT、orphan 各自挂在哪个 timer 上，超时阈值由什么决定？

本页以 v7.2.7 的 `include/net/inet_connection_sock.h`、`net/ipv4/tcp_timer.c` 与 `net/ipv4/tcp_output.c` 为准，把 TCP 的定时器从“对象 → 调度接口 → 触发处理 → 调试”串一遍。重传算法细节见 [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)，拥塞窗口变化见 [Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md)，pacing 与发送路径见 [TCP](/docs/CS/OS/Linux/net/TCP/TCP.md)。

<figure>

![TCP 定时器体系](../../img/linux-net-tcp-timers.svg)

</figure>

<p style="text-align: center;">图 1. TCP 定时器体系：`inet_csk_reset_xmit_timer()` 是统一入口，按 `what` 写入 `icsk_pending` 或 `icsk_ack.pending` 并重置对应 timer；到期的 `tcp_write_timer_handler()` 再分派 RACK 重排 / TLP / 重传 / 零窗口探测，`tcp_delack_timer` 独立处理延迟 ACK。</p>

## Object Model: Timers in inet_connection_sock

### The Timer Vectors and Pending State

`struct inet_connection_sock` 里与 TCP 定时器相关的字段：

| 字段 | 类型 | 作用 |
| :-- | :-- | :-- |
| `icsk_pending` | `__u8` | 当前即将触发的“写侧事件”：`ICSK_TIME_RETRANS`、`ICSK_TIME_PROBE0`、`ICSK_TIME_LOSS_PROBE`、`ICSK_TIME_REO_TIMEOUT` 等 |
| `icsk_retransmit_timer` / `tcp_retransmit_timer` | `timer_list` | 重传/探测/TLP/RACK 共用同一个 timer；到期触发 `tcp_write_timer()` |
| `icsk_delack_timer` | `timer_list` | 延迟 ACK 专用 timer；到期触发 `tcp_delack_timer()` |
| `icsk_ack.pending` | bitmask | 延迟 ACK 挂起标志：`ICSK_ACK_SCHED`、`ICSK_ACK_TIMER`、`ICSK_ACK_NOW` 等 |
| `icsk_rto` | `unsigned int` | 当前 RTO（jiffies），随 RTT 估算更新 |
| `icsk_backoff` | `u32` | 指数退避次数，重传失败/超时递增 |
| `icsk_retransmits` | `int` | 连续重传次数 |
| `icsk_keepalive_timer` | `timer_list` | keepalive 探测 timer |
| `icsk_timewait_timer` | `timer_list` | `TIME_WAIT` 状态 timer（独立于 socket 生命周期） |
| `icsk_probes_out` | `u32` | 零窗口探测/keepalive 已发次数 |

注意：**`icsk_pending` 只有一个字节、只记录“当前写侧事件”**，这意味着同一时刻只能有一个写侧重传类定时器在跑；但延迟 ACK 用独立的 `icsk_delack_timer`，两者互不覆盖。

### The Reset Interface: inet_csk_reset_xmit_timer()

所有 TX 定时器的设置都收敛到 `inet_csk_reset_xmit_timer()`：

```c
static inline void inet_csk_reset_xmit_timer(struct sock *sk, const int what,
					     unsigned long when,
					     const unsigned long max_when)
{
	struct inet_connection_sock *icsk = inet_csk(sk);

	if (when > max_when) {
		pr_debug("reset_xmit_timer: sk=%p %d when=0x%lx, caller=%p\n",
			 sk, what, when, (void *)_THIS_IP_);
		when = max_when;
	}

	when += jiffies;
	if (what == ICSK_TIME_RETRANS || what == ICSK_TIME_PROBE0 ||
	    what == ICSK_TIME_LOSS_PROBE || what == ICSK_TIME_REO_TIMEOUT) {
		smp_store_release(&icsk->icsk_pending, what);
		sk_reset_timer(sk, &sk->tcp_retransmit_timer, when);
	} else if (what == ICSK_TIME_DACK) {
		smp_store_release(&icsk->icsk_ack.pending,
				  icsk->icsk_ack.pending | ICSK_ACK_TIMER);
		sk_reset_timer(sk, &icsk->icsk_delack_timer, when);
	} else {
		pr_debug("inet_csk BUG: unknown timer value\n");
	}
```

读法：

- 参数 `what` 是事件类型，`when` 是相对 jiffies 的超时；`when > max_when` 时会被截到 `max_when`（防止调用方算出溢出的大值）；
- `what` 属于 `ICSK_TIME_RETRANS`/`PROBE0`/`LOSS_PROBE`/`REO_TIMEOUT` 时，写入 `icsk_pending` 并 reset `tcp_retransmit_timer`；
- `what == ICSK_TIME_DACK` 时，置 `icsk_ack.pending |= ICSK_ACK_TIMER` 并 reset `icsk_delack_timer`；
- `inet_csk_clear_xmit_timer()` 是反操作：清 pending 位并按需 stop timer；注意它默认不真的 `sk_stop_timer()`（除非定义 `INET_CSK_CLEAR_TIMERS`），依赖 timer 回调自己判断 pending 位；
- `tcp_reset_xmit_timer()` 是 TCP 层包装（设置 socket 锁检查与 tracepoint），实际调用仍落到这里。

## The Write Timer: One Timer, Four Events

### Why One Timer: icsk_pending Demux

RTO、零窗口探测、TLP、RACK 重排超时都是“一段时间后需要再看一眼发送队列”的事件，内核让它们共用 `tcp_retransmit_timer`，用 `icsk_pending` 区分：

```c
void tcp_write_timer_handler(struct sock *sk)
{
	struct inet_connection_sock *icsk = inet_csk(sk);
	int event;

	if (((1 << sk->sk_state) & (TCPF_CLOSE | TCPF_LISTEN)) ||
	    !icsk->icsk_pending)
		return;

	if (time_after(tcp_timeout_expires(sk), jiffies)) {
		sk_reset_timer(sk, &sk->tcp_retransmit_timer,
			       tcp_timeout_expires(sk));
		return;
	}
	tcp_mstamp_refresh(tcp_sk(sk));
	event = icsk->icsk_pending;

	switch (event) {
	case ICSK_TIME_REO_TIMEOUT:
		tcp_rack_reo_timeout(sk);
		break;
	case ICSK_TIME_LOSS_PROBE:
		tcp_send_loss_probe(sk);
		break;
	case ICSK_TIME_RETRANS:
		smp_store_release(&icsk->icsk_pending, 0);
		tcp_retransmit_timer(sk);
		break;
	case ICSK_TIME_PROBE0:
		smp_store_release(&icsk->icsk_pending, 0);
		tcp_probe_timer(sk);
		break;
	}
}

static void tcp_write_timer(struct timer_list *t)
{
	struct sock *sk = timer_container_of(sk, t, tcp_retransmit_timer);

	/* Avoid locking the socket when there is no pending event. */
	if (!smp_load_acquire(&inet_csk(sk)->icsk_pending))
		goto out;

	bh_lock_sock(sk);
	if (!sock_owned_by_user(sk)) {
```

关键分支：

1. **CLOSE/LISTEN 或无 pending → 直接返回**：避免已关闭 socket 误触发；`time_after(tcp_timeout_expires(sk), jiffies)` 说明 timer 被提前触发或又被推迟，重新 reset 并返回；
2. `ICSK_TIME_REO_TIMEOUT` → `tcp_rack_reo_timeout()`：RACK 检测到乱序/重排但还没到重传超时，触发重排恢复；
3. `ICSK_TIME_LOSS_PROBE` → `tcp_send_loss_probe()`：TLP，在尾包丢失但还没有 dupack 时，主动发一个探测包（新数据或最后一个包的 retransmit）来触发对端 ACK；
4. `ICSK_TIME_RETRANS` → 清 pending，调 `tcp_retransmit_timer()`：经典 RTO 重传，内部处理退避、超时计数、`tcp_write_timeout()` 判定连接是否放弃；
5. `ICSK_TIME_PROBE0` → 清 pending，调 `tcp_probe_timer()`：零窗口探测，对端 `snd_wnd == 0` 时周期性发 1 字节探测包（或用 persist probe 重传），直到窗口打开或探测次数耗尽。

### The Async-Lock Dance: socket_owned_by_user

`tcp_write_timer()` 本身不能睡眠，但处理重传可能需要拿 socket 锁。看它的实现（`tcp_timer.c`）：

```c
static void tcp_write_timer(struct timer_list *t)
{
	struct sock *sk = timer_container_of(sk, t, tcp_retransmit_timer);

	if (!smp_load_acquire(&inet_csk(sk)->icsk_pending))
		goto out;

	bh_lock_sock(sk);
	if (!sock_owned_by_user(sk)) {
		tcp_write_timer_handler(sk);
	} else {
		if (!test_and_set_bit(TCP_WRITE_TIMER_DEFERRED, &sk->sk_tsq_flags))
			sock_hold(sk);
	}
	bh_unlock_sock(sk);
out:
	sock_put(sk);
}
```

两个细节：

- **pending 无锁预检**：先 `smp_load_acquire(&icsk_pending)`，没有事件就不抢 `bh_lock_sock`，这是为了高并发下 timer 软中断不抢 socket 锁；
- **被用户锁住就延迟**：如果 `sock_owned_by_user()` 为真（进程正在 `sendmsg`/`setsockopt` 持有 socket 锁），不等待，只置 `TCP_WRITE_TIMER_DEFERRED` 并 `sock_hold()`，由进程 `release_sock()` 时的 `tcp_release_cb()` 补做；这样不会因为用户态持锁把 timer softirq 卡住。

同样的延迟机制也用于延迟 ACK：`tcp_delack_timer()` 发现 socket 被锁时置 `TCP_DELACK_TIMER_DEFERRED`，由 `tcp_release_cb()` 重放。

### tcp_retransmit_timer: The RTO Entry

经典 RTO 处理在 `tcp_retransmit_timer()`：

```c
void tcp_retransmit_timer(struct sock *sk)
{
	struct tcp_sock *tp = tcp_sk(sk);
	struct net *net = sock_net(sk);
	struct inet_connection_sock *icsk = inet_csk(sk);
	struct request_sock *req;
	struct sk_buff *skb;

	req = rcu_dereference_protected(tp->fastopen_rsk,
					lockdep_sock_is_held(sk));
	if (req) {
		WARN_ON_ONCE(sk->sk_state != TCP_SYN_RECV &&
			     sk->sk_state != TCP_FIN_WAIT1);
		tcp_fastopen_synack_timer(sk, req);
		/* Before we receive ACK to our SYN-ACK don't retransmit
		 * anything else (e.g., data or FIN segments).
		 */
		return;
	}

	if (!tp->packets_out)
		return;

	skb = tcp_rtx_queue_head(sk);
	if (WARN_ON_ONCE(!skb))
		return;

	if (!tp->snd_wnd && !sock_flag(sk, SOCK_DEAD) &&
	    !((1 << sk->sk_state) & (TCPF_SYN_SENT | TCPF_SYN_RECV))) {
		/* Receiver dastardly shrinks window. Our retransmits
		 * become zero probes, but we should not timeout this
		 * connection. If the socket is an orphan, time it out,
		 * we cannot allow such beasts to hang infinitely.
		 */
		struct inet_sock *inet = inet_sk(sk);
		u32 rtx_delta;

		rtx_delta = tcp_time_stamp_ts(tp) - (tp->retrans_stamp ?:
				tcp_skb_timestamp_ts(tp->tcp_usec_ts, skb));
```

入口先检查：

- `fastopen_rsk`：若当前处于 TFO SYN-ACK 未确认阶段，走 `tcp_fastopen_synack_timer()`，不重传数据；
- `!tp->packets_out` → 没有未确认包，直接返回（说明所有数据已 ACK 或还没发送）；
- `!tp->snd_wnd`（零窗口）→ 不能当作丢包：发零窗口探测（`tcp_rtx_probe0_timed_out()` 判定超时、`tcp_enter_loss()` + `tcp_retransmit_skb()` 发探测），避免对端窗口收缩导致永远超时；
- 正常路径：`tcp_write_timeout(sk)` 判断是否已超过重传上限（`icsk_retransmits`、`tcp_retries2`/`tcp_retries1`、orphan 计数）；未超时则 `tcp_enter_loss()` → `tcp_retransmit_skb()` 重传队头、更新 RTO 退避（`icsk_backoff` 增加）、重新 reset timer。

RTO 计算本身不在 timer 里，而在收 ACK 时 `tcp_ack_update_rtt()`/`tcp_set_rto()` 更新 `icsk_rto`；定时期到期后的下一次超时时间常用 `inet_csk_rto_backoff()`：

```c
static inline unsigned long
inet_csk_rto_backoff(const struct inet_connection_sock *icsk,
		     unsigned long max_when)
{
        u64 when = (u64)icsk->icsk_rto << icsk->icsk_backoff;

        return (unsigned long)min_t(u64, when, max_when);
}
```

即 **当前 RTO 左移 backoff 位**，并 clamp 到 `TCP_RTO_MAX`（120 秒）。

## Delayed ACK Timer

延迟 ACK 的目的是减少纯 ACK 包：收到数据后不立刻回 ACK，等下一包到达（每 2 个包一 ACK）或等一个短定时器（默认 40ms 下限，随 RTT 自适应）。`icsk_delack_timer` 负责“等不到了，必须发 ACK”的情况：

```c
void tcp_delack_timer_handler(struct sock *sk)
{
	struct inet_connection_sock *icsk = inet_csk(sk);
	struct tcp_sock *tp = tcp_sk(sk);

	if ((1 << sk->sk_state) & (TCPF_CLOSE | TCPF_LISTEN))
		return;

	/* Handling the sack compression case */
	if (tp->compressed_ack) {
		tcp_mstamp_refresh(tp);
		tcp_sack_compress_send_ack(sk);
		return;
	}

	if (!(icsk->icsk_ack.pending & ICSK_ACK_TIMER))
		return;

	if (time_after(icsk_delack_timeout(icsk), jiffies)) {
		sk_reset_timer(sk, &icsk->icsk_delack_timer,
			       icsk_delack_timeout(icsk));
		return;
	}
	icsk->icsk_ack.pending &= ~ICSK_ACK_TIMER;

	if (inet_csk_ack_scheduled(sk)) {
		if (!inet_csk_in_pingpong_mode(sk)) {
			/* Delayed ACK missed: inflate ATO. */
			icsk->icsk_ack.ato = min3((u32)icsk->icsk_ack.ato << 1,
						  icsk->icsk_rto,
						  (u32)TCP_DELACK_MAX);
		} else {
			/* Delayed ACK missed: leave pingpong mode and
			 * deflate ATO.
			 */
			inet_csk_exit_pingpong_mode(sk);
			icsk->icsk_ack.ato      = TCP_ATO_MIN;
		}
```

要点：

- 进入先检查状态与 `ICSK_ACK_TIMER` 位；`compressed_ack` 非零时优先发压缩 ACK（SACK 压缩），直接返回；
- 定时器到期后清 `ICSK_ACK_TIMER`；如果 `inet_csk_ack_scheduled()` 仍为真（说明期间没有因为收到更多数据而立刻 ACK），调用 `tcp_send_ack()` 发纯 ACK，并计入 `LINUX_MIB_DELAYEDACKS`；
- 如果延迟 ACK 超时没发出去（比如被 pingpong 模式或锁延迟），`icsk_ack.ato` 会翻倍（上限 `TCP_DELACK_MAX`）或在 pingpong 模式下退出并压低到 `TCP_ATO_MIN`——这是延迟 ACK 的自适应保护，避免 ACK 越拖越晚。

`icsk_ack.pending` 里与它相关的标志：

- `ICSK_ACK_SCHED`：有 ACK 待发；
- `ICSK_ACK_TIMER`：延迟 ACK timer 已排；
- `ICSK_ACK_NOW`：立即发送 ACK（例如收到乱序包/窗口更新）；
- `ICSK_ACK_PUSHED`/`ICSK_ACK_PUSHED2`：quickack/pingpong 相关。

## Keepalive, FIN_WAIT2, TIME_WAIT, Orphan

### Keepalive

TCP keepalive 由 `icsk_keepalive_timer` 驱动，三个 sysctl（或 `TCP_KEEPIDLE`/`TCP_KEEPINTVL`/`TCP_KEEPCNT`）：

- `net.ipv4.tcp_keepalive_time`：连接空闲多久后开始探测（默认 7200 秒）；
- `net.ipv4.tcp_keepalive_intvl`：探测间隔（默认 75 秒）；
- `net.ipv4.tcp_keepalive_probes`：探测次数（默认 9 次）。

`tcp_keepalive_timer()` 到期时，如果连接空闲（无收包且未发数据），调用 `tcp_write_wakeup()` 发一个 keepalive 探测（序列号 `snd_una - 1` 的 1 字节数据或纯 ACK），递增 `icsk_probes_out`；收到 ACK 则重置；连续 `probes_out` 达到上限则 `tcp_write_err()` 关闭连接。服务端/客户端要显式 `SO_KEEPALIVE` 才启用，不是默认行为。

### FIN_WAIT2

主动关闭方收到 FIN 并 ACK 后进入 `FIN_WAIT_2`，等待对端 FIN。若对端一直不发 FIN，socket 会永久占用；`net.ipv4.tcp_fin_timeout`（默认 60 秒）控制的是**非 orphan 的 FIN_WAIT2 超时**（进入 `tcp_time_wait()`/关闭），实际实现通过 `tcp_fin_timeout` 的计算与 `tcp_time_wait()` 的 TIME_WAIT timer 完成；`tcp_orphan` 状态下的 FIN_WAIT2 由 `tcp_orphan_retries()` 结合 RTO 控制。

### TIME_WAIT

TIME_WAIT 不是挂在 `struct sock` 的 `icsk_timewait_timer` 上等它慢慢过期，而是通过 `tcp_time_wait()` 把 `inet_timewait_sock` 从主 hash 移到 `tw_hash`（timewait hash），并用 `icsk_timewait_timer`（或 `inet_twsk` 的 timer）在 `TCP_TIMEWAIT_LEN`（默认 60 秒，`TCP_TIMEWAIT_LEN = 60*HZ`）后清理。TIME_WAIT 占用的是 `inet_timewait_sock` 而不是完整 `struct tcp_sock`，所以大量 TIME_WAIT 的内存开销远小于 ESTABLISHED；内核还会通过 `tcp_tw_reuse`（需时间戳）复用客户端端口。

### SYN_RECV / SYN-ACK Retransmission

服务端 `SYN_RECV` 状态的 `request_sock` 有自己的 `rsk_timer`：`tcp_synack_timeout()` 触发 SYN-ACK 重传，退避时间由 `TCP_TIMEOUT_INIT`（1 秒）开始指数退避，重试 `syn_ack_retries` 次后丢弃；`tcp_syn_ack_timeout` 计数 `LINUX_MIB_TCPTIMEOUTS`。这个 timer 在 `request_sock` 上，不占 `inet_connection_sock` 的 `icsk_pending`。

### TSQ / Pacing / Pacing Timer

发送队列节流（TSQ）和 pacing 也会用高精度 timer（`sk->sk_timer`/`hrtimer`）：

- **TSQ（TCP Small Queues）**：限制单个 socket 同时留在 qdisc/驱动中的字节数（`tcp_limit_output_bytes`，默认约 1MB，可调）；超过后 `tcp_small_queue_check()` 会挂 `sk->sk_timer`（`tsq_timer`）等 qdisc 释放再续发；
- **pacing**：`tcp_pacing_check()` 按 `sk_pacing_rate` 估算下一个包可发时间，使用 `hrtimer` 延迟发送（`sch_fq` qdisc 也会参与 pacing）；pacing 不是经典 TCP timer 数组的一部分，但同样是“发送侧定时器”家族。

## Where Timers Are Armed and Rearmed

| 触发点 | 函数 | 设置的事件 |
| :-- | :-- | :-- |
| 发送数据/收到 dupack/收到 ACK | `tcp_rearm_rto()`、`tcp_check_probe_timer()`、`tcp_ack_update_rtt()` | `ICSK_TIME_RETRANS`、`ICSK_TIME_PROBE0` |
| 重排/乱序检测 | `tcp_rack_reo_timeout()` 调度、`tcp_schedule_loss_probe()` | `ICSK_TIME_REO_TIMEOUT`、`ICSK_TIME_LOSS_PROBE` |
| 收到数据需要延迟 ACK | `tcp_delack_timer` 相关 `__tcp_set_delack`/`tcp_send_delayed_ack()` | `ICSK_TIME_DACK`（`ICSK_ACK_TIMER`） |
| 对端窗口为 0 | `tcp_send_probe0()` | `ICSK_TIME_PROBE0` |
| 收到 ACK 推进 `snd_una` | `tcp_rearm_rto()` | 重新计算 RTO 并 reset `ICSK_TIME_RETRANS` |
| keepalive 空闲 | `tcp_reset_keepalive_timer()` | `icsk_keepalive_timer` |
| 进入 TIME_WAIT | `tcp_time_wait()` | `icsk_timewait_timer` |

记住两个“重置原则”：

1. **写侧事件是互斥的**：`icsk_pending` 只有一个字节，设置 `PROBE0` 会覆盖之前的 `RETRANS`；调用方必须保证“当前最紧急的事件”写在最后（例如收到窗口更新后从 PROBE0 切回 RETRANS）。
2. **RTO 重新武装必须用最新 `icsk_rto`**：`tcp_rearm_rto()` 在收到新 ACK 后会按当前 RTT 重新计算；如果在 timer handler 里硬编码旧超时，会出现“ACK 已经到了还会误重传”。

## Observing and Troubleshooting

```bash
# 全局 TCP 超时/重传相关统计
nstat -az | grep -E 'TCPTimeouts|TCPLossProbes|TCPDelayedACK|TCPRcvQDrop|TCPRetrans|TCPFastRetrans'

# keepalive 全局默认与单连接查看
sysctl net.ipv4.tcp_keepalive_time net.ipv4.tcp_keepalive_intvl net.ipv4.tcp_keepalive_probes
ss -tino | grep -E 'timer|keepalive'

# RTO 范围与相关 sysctl
sysctl net.ipv4.tcp_retries1 net.ipv4.tcp_retries2 net.ipv4.tcp_rto_min net.ipv4.tcp_rto_max

# 连接详细定时器状态（ss -i 输出包含 rto/backoff/probes）
ss -tin state established | head -20

# 抓包验证 TLP/RTO/零窗口探测
tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0 or tcp port 443'
```

`ss -i` 中常见字段：

| 字段 | 含义 |
| :-- | :-- |
| `rto:xxx` | 当前 RTO（毫秒） |
| `backoff:x` | 当前 RTO 退避次数 |
| `probes:x` | 零窗口探测/keepalive 探测次数 |
| `retrans:x/y` | 当前连续重传 / 总重传 |
| `rtt:...` / `rttvar:...` | RTT 与方差估计 |
| `cwnd:...` / `ssthresh:...` | 拥塞窗口与阈值 |
| `pacing_rate` / `delivery_rate` | pacing 速率与交付速率 |

排障思路：

- **连接卡住但 `ss -i` 显示 `probes` 增长、`snd_wnd=0`**：对端接收窗口为 0，处于零窗口探测；检查对端应用是否停止读取、对端 `sk_rcvbuf` 是否满；
- **`backoff` 快速增大且 `rto` 到 60s/120s**：连续 RTO 超时，先查链路丢包/对端是否存活，再看 `tcp_retries2` 是否允许长时间重试；
- **大量 `TCPTimeouts` 但没有 `TCPLossProbes`**：TLP 未生效或被配置关闭（`tcp_early_retrans`/`tcp_loss_probes` 相关 sysctl 与版本默认值不同），或流量太小没有足够在飞包；
- **TIME_WAIT 暴增**：短连接高并发客户端侧；考虑连接池/HTTP keep-alive，或（谨慎）`tcp_tw_reuse` + 时间戳，不要盲目调短 `TCP_TIMEWAIT_LEN`（硬编码 60 秒，sysctl 不可改）。

## Common Pitfalls

- **把 `tcp_retransmit_timer` 当“只做重传”**：它还承载 TLP、RACK 重排、零窗口探测，调试时先看 `icsk_pending` 是哪一个事件；
- **在用户态持 socket 锁做长操作**：`tcp_write_timer`/`tcp_delack_timer` 会被延迟到 `tcp_release_cb()`，表面看“定时器不触发”，实际是 `sock_owned_by_user` 导致的延迟；
- **认为 `tcp_keepalive_time` 对所有连接生效**：必须启用 `SO_KEEPALIVE`；且 keepalive 只在连接空闲时发，不等于应用层心跳；
- **RTO 退避溢出**：`icsk_rto << icsk_backoff` 用 `u64` 计算并 clamp 到 `TCP_RTO_MAX`，自己写脚本估算超时时要按这个 clamp 算，不能无限翻倍；
- **TIME_WAIT 与 FIN_WAIT2 混淆**：FIN_WAIT2 在等对端 FIN（`tcp_fin_timeout` 只管部分场景），TIME_WAIT 是主动关闭后等 2MSL，结构是 `inet_timewait_sock`；两者排障命令和内存表现不同；
- **SYN 队列满/半连接超时**：`SYN_RECV` 的 SYN-ACK 重传挂在 `request_sock` 的 `rsk_timer`，不在 `tcp_timer.c` 的 `inet_connection_sock` 上，看 `ss -lnt` 的 `Send-Q`/`Recv-Q` 与 `netstat -s | grep -i listen` 更直接。

## Relationship and Links

- TCP 枢纽：[TCP](/docs/CS/OS/Linux/net/TCP/TCP.md)
- 同组：[Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)、[Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md)、[Lookup](/docs/CS/OS/Linux/net/TCP/Lookup.md)、[State](/docs/CS/OS/Linux/net/TCP/State.md)、[Options](/docs/CS/OS/Linux/net/TCP/Options.md)、[Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)、[BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)
- 相关：[Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)（pacing/TSQ）、[SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md)（发送队列内存）

## References

- Linux v7.2.7: `include/net/inet_connection_sock.h`, `net/ipv4/tcp_timer.c`, `net/ipv4/tcp_output.c`, `net/ipv4/tcp_input.c`, `net/ipv4/tcp_minisocks.c`
- [RFC 6298: Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298)
- [Linux kernel documentation: IP Sysctl (TCP)](https://docs.kernel.org/networking/ip-sysctl.html)

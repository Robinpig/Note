## Introduction

版本基线 **v7.2.7**。

这一页回答 TCP 的**数据面问题**：应用调用一次 `send()`，字节怎样进入内核、什么时候变成包、ACK 回来后谁释放内存；对端发来的包怎样进接收队列、什么时候唤醒 `recv()`、窗口怎样跟着应用消费速度变化；连接关闭时队列里剩下的数据怎么处理。

旧版这一页把建连、状态机、重传、拥塞控制、关闭流程全塞在一起，与 [Connection_Setup](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)、[Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)、[Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md)、[BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)、[Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md) 有大量重复和过时代码。本版做了整并：

- 状态机与收包分派 → [State](/docs/CS/OS/Linux/net/TCP/State.md)
- 四元组查表、ehash / lhash2 / bhash → [Lookup](/docs/CS/OS/Linux/net/TCP/Lookup.md)
- 三次握手、SYN cookie、Fast Open 建连细节 → [Connection_Setup](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)
- 重传定时器、RTO、TLP、SACK 恢复 → [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)
- 拥塞状态、ECN、CUBIC、BBR → [Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md)、[BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)
- 收发缓冲、内存压力、窗口与自动调优 → [Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)

本页只保留两条主干：**发送路径**与**接收／交付路径**，并补上窗口选择、关闭语义与可观测指标。

## Object Model

读收发路径前先把四个容器分清楚。TCP 把“字节流”切成带序列号范围的 skb，同一个 skb 会在不同阶段换容器：

| 容器 | 类型 | 放什么 | 何时进入 / 离开 |
| --- | --- | --- | --- |
| `sk_write_queue` | 链表 | 应用已写入、尚未交给 IP 的 skb | `tcp_sendmsg_locked()` 入队；`tcp_event_new_data_sent()` 摘出 |
| `tcp_rtx_queue` | 红黑树 | 已发出、尚未被 ACK 的 skb | 发送成功时插入；`tcp_clean_rtx_queue()` 确认后删除 |
| `sk_receive_queue` | 链表 | 按序到达、等待 `recv()` 拷贝的数据（含有序 FIN） | `tcp_queue_rcv()` 入队；`tcp_eat_recv_skb()` 释放 |
| `out_of_order_queue` | 红黑树 | 序号有洞的乱序数据，按 SACK 块管理 | `tcp_data_queue_ofo()` 插入；缺口补齐后 `tcp_ofo_queue()` 搬出 |

四个容器对应两组序列号指针：

- 发送侧：`write_seq` 是“已排队的末尾”，`snd_nxt` 是“已发出的末尾”，`snd_una` 是“最早未被确认的字节”。对端 ACK 推进 `snd_una`，把 `tcp_rtx_queue` 左端已确认的 skb 删掉，释放写内存。
- 接收侧：`rcv_nxt` 是“已收到的连续末尾”，`copied_seq` 是“已拷给应用的末尾”。`rcv_nxt - copied_seq` 就是应用还没读走的数据量，决定接收窗口和唤醒时机。

`struct tcp_skb_cb` 里的 `seq/end_seq` 标记这个 skb 覆盖的半开区间 `[seq, end_seq)`；**SYN 和 FIN 各占 1 个序列号**，所以 FIN 可以理解成“贴在最后一个数据 skb 上，或单独占一个空 skb 的序列字节”。理解这一点，后面看 `tcp_send_fin()` 与 `tcp_recvmsg()` 对 FIN 的处理就不会觉得突兀。

## Send

<div style="text-align: center;">

![TCP 发送路径](../../img/linux-net-tcp-send-path.svg)

</div>

<p style="text-align: center;">图 1. TCP 发送路径：tcp_sendmsg_locked() 把数据装进 sk_write_queue，tcp_push() 触发 tcp_write_xmit() 逐 skb 通过 pacing、cwnd、rwnd、Nagle、qdisc 反压与分段构造六道门，发送成功后转入 tcp_rtx_queue 等待 ACK。</p>

### tcp_sendmsg_locked

入口函数先处理“特殊发送方式”和连接状态，再进入装填循环。下面是函数头部到取超时值的连续片段：

```c
int tcp_sendmsg_locked(struct sock *sk, struct msghdr *msg, size_t size)
{
	struct net_devmem_dmabuf_binding *binding = NULL;
	struct tcp_sock *tp = tcp_sk(sk);
	struct ubuf_info *uarg = NULL;
	struct sk_buff *skb;
	struct sockcm_cookie sockc;
	int flags, err, copied = 0;
	int mss_now = 0, size_goal, copied_syn = 0;
	int process_backlog = 0;
	int sockc_err = 0;
	int zc = 0;
	long timeo;

	flags = msg->msg_flags;

	sockc = (struct sockcm_cookie){ .tsflags = READ_ONCE(sk->sk_tsflags) };
	if (msg->msg_controllen) {
		sockc_err = sock_cmsg_send(sk, msg, &sockc);
		/* Don't return error until MSG_FASTOPEN has been processed;
		 * that may succeed even if the cmsg is invalid.
		 */
	}

	if ((flags & MSG_ZEROCOPY) && size) {
		if (msg->msg_ubuf) {
			uarg = msg->msg_ubuf;
			if (sk->sk_route_caps & NETIF_F_SG)
				zc = MSG_ZEROCOPY;
		} else if (sock_flag(sk, SOCK_ZEROCOPY)) {
			skb = tcp_write_queue_tail(sk);
			uarg = msg_zerocopy_realloc(sk, size, skb_zcopy(skb),
						    !sockc_err && sockc.dmabuf_id);
			if (!uarg) {
				err = -ENOBUFS;
				goto out_err;
			}
			if (sk->sk_route_caps & NETIF_F_SG)
				zc = MSG_ZEROCOPY;
			else
				uarg_to_msgzc(uarg)->zerocopy = 0;

			if (!sockc_err && sockc.dmabuf_id) {
				binding = net_devmem_get_binding(sk, sockc.dmabuf_id);
				if (IS_ERR(binding)) {
					err = PTR_ERR(binding);
					binding = NULL;
					goto out_err;
				}
			}
		}
	} else if (unlikely(msg->msg_flags & MSG_SPLICE_PAGES) && size) {
		if (sk->sk_route_caps & NETIF_F_SG)
			zc = MSG_SPLICE_PAGES;
	}

	if (!sockc_err && sockc.dmabuf_id && (zc != MSG_ZEROCOPY || !binding)) {
		err = -EINVAL;
		goto out_err;
	}

	if (unlikely(flags & MSG_FASTOPEN ||
		     inet_test_bit(DEFER_CONNECT, sk)) &&
	    !tp->repair) {
		err = tcp_sendmsg_fastopen(sk, msg, &copied_syn, size, uarg);
		if (err == -EINPROGRESS && copied_syn > 0)
			goto out;
		else if (err)
			goto out_err;
	}

	timeo = sock_sndtimeo(sk, flags & MSG_DONTWAIT);
```

逐段解释：

- **`MSG_ZEROCOPY`**：如果设置了 `SO_ZEROCOPY`（或调用方带 `msg_ubuf`），且路由支持 `NETIF_F_SG`，`zc` 被置为 `MSG_ZEROCOPY`，后面会走 `skb_zerocopy_iter_stream()`，把用户页直接挂到 skb，不做内核拷贝；否则退回普通拷贝。`MSG_ZEROCOPY` 的完成事件通过 socket 错误队列回收，不是 `send()` 返回就代表网卡发完。
- **`MSG_SPLICE_PAGES`**：`splice()`/`sendfile()` 一类零拷贝路径用页片段拼 skb，同样要求 `NETIF_F_SG`；失败时会退回拷贝路径或拆新 skb。
- **Fast Open**：`MSG_FASTOPEN` 或 `DEFER_CONNECT` 且不是 `TCP_REPAIR` 时，先走 `tcp_sendmsg_fastopen()`；它可能直接发起建连并把数据塞进 SYN。错误码 `-EINPROGRESS` 且有 `copied_syn` 时，`send()` 仍返回已提交的字节数。
- **状态等待**：除 `ESTABLISHED` 与 `CLOSE_WAIT` 外（以及被动 Fast Open），`send()` 会睡在 `sk_stream_wait_connect()`，等连接建立或失败；这就是非阻塞 socket 在 `SYN_SENT` 期间返回 `EAGAIN` 的原因。
- **错误短路**：`sk_err` 非零或 `sk_shutdown` 含 `SEND_SHUTDOWN` 时返回 `-EPIPE`，同时上层可能收到 `SIGPIPE`；如果只是接收方向关闭（`RCV_SHUTDOWN`），发送仍允许。

接着进入装填循环：

```c
restart:
	mss_now = tcp_send_mss(sk, &size_goal, flags);

	err = -EPIPE;
	if (sk->sk_err || (sk->sk_shutdown & SEND_SHUTDOWN))
		goto do_error;

	while (msg_data_left(msg)) {
		int copy = 0;

		skb = tcp_write_queue_tail(sk);
		if (skb)
			copy = size_goal - skb->len;

		trace_tcp_sendmsg_locked(sk, msg, skb, size_goal);

		if (copy <= 0 || !tcp_skb_can_collapse_to(skb) ||
		    unlikely(skb_frags_readable(skb) != !binding)) {
			bool first_skb;

new_segment:
			if (!sk_stream_memory_free(sk))
				goto wait_for_space;
```

关键点：

- **`size_goal` 不是 MSS 的别名**：`tcp_send_mss()` 按当前 MSS、GSO 能力、发送队列压力算出一个“目标 skb 大小”，应用数据会优先往尾部 skb 的页片段里塞，直到达到 `size_goal`。这就是为什么 `send()` 调用次数与最终 TCP 包数量不是一一对应。
- **写内存先过账**：`tcp_stream_alloc_skb()`、`tcp_wmem_schedule()`、`sk_wmem_queued` 配额共同决定能不能继续装；空间不够时标记 `SOCK_NOSPACE`、把已装部分先推出去，然后睡在 `sk_stream_wait_memory()` 等 ACK 释放写队列。非阻塞 socket 在这里返回 `EAGAIN`。
- **每装一段都推进 `write_seq`**：`WRITE_ONCE(tp->write_seq, tp->write_seq + copy); TCP_SKB_CB(skb)->end_seq += copy;` 让 skb 覆盖的序列号区间立刻反映排队数据量，即使还没有发送。
- **顺便触发推送**：达到 `size_goal`、`forced_push(tp)` 为真、或队列只有首个 skb 时，会调用 `tcp_push()` / `__tcp_push_pending_frames()` / `tcp_push_one()`，尝试把队列里已有的数据发出去。注意这只是“尝试”，能否发出仍由 `tcp_write_xmit()` 判断。
- **`MSG_MORE` / `TCP_CORK`**：循环里用 `tcp_mark_push()` 控制 PSH 与推送阈值，应用可以刻意攒大包；`tcp_push()` 里又用 `tcp_should_autocork()` 做自动聚合，减少小包。

### tcp_push

`tcp_push()` 是“写完这轮数据后的收尾动作”：

```c
void tcp_push(struct sock *sk, int flags, int mss_now,
	      int nonagle, int size_goal)
{
	struct tcp_sock *tp = tcp_sk(sk);
	struct sk_buff *skb;

	skb = tcp_write_queue_tail(sk);
	if (!skb)
		return;
	if (!(flags & MSG_MORE) || forced_push(tp))
		tcp_mark_push(tp, skb);

	tcp_mark_urg(tp, flags);

	if (tcp_should_autocork(sk, skb, size_goal)) {

		/* avoid atomic op if TSQ_THROTTLED bit is already set */
		if (!test_bit(TSQ_THROTTLED, &sk->sk_tsq_flags)) {
			NET_INC_STATS(sock_net(sk), LINUX_MIB_TCPAUTOCORKING);
			set_bit(TSQ_THROTTLED, &sk->sk_tsq_flags);
			smp_mb__after_atomic();
		}
		/* It is possible TX completion already happened
		 * before we set TSQ_THROTTLED.
		 */
		if (refcount_read(&sk->sk_wmem_alloc) > skb->truesize)
			return;
	}

	if (flags & MSG_MORE)
		nonagle = TCP_NAGLE_CORK;

	__tcp_push_pending_frames(sk, mss_now, nonagle);
}
```

它做三件事：

1. 如果调用方没有 `MSG_MORE` 或 `forced_push()`（例如小包计数到阈值或内存压力），给尾部 skb 打上推送标记（设置 PSH 相关标志）；
2. 在满足条件时做 autocork：如果网卡/qdisc 里已经有在飞的数据包，暂时不推这最后一个未满 skb，等 TX 完成软中断回来再合并更多数据，以换取吞吐、只牺牲很短延迟；`TSQ_THROTTLED` 防止重复计入统计；
3. 调 `__tcp_push_pending_frames()`，内部就是 `tcp_write_xmit(sk, cur_mss, nonagle, 0, ...)`，失败（仍有数据但发不出去）时启动 probe timer 兜底；`tcp_push_one()` 则是只发一个 skb 的特例，要求这个 skb 已经不小于当前 MSS。

### tcp_write_xmit

`tcp_write_xmit()` 是发送主循环。它不是“有数据就发”，而是每轮从 `sk_write_queue` 头部取一个 skb，过下面这些门：

```c
static bool tcp_write_xmit(struct sock *sk, unsigned int mss_now, int nonagle,
			   int push_one, gfp_t gfp)
{
	struct tcp_sock *tp = tcp_sk(sk);
	struct sk_buff *skb;
	unsigned int tso_segs, sent_pkts;
	u32 cwnd_quota, max_segs;
	int result;
	bool is_cwnd_limited = false, is_rwnd_limited = false;

	sent_pkts = 0;

	tcp_mstamp_refresh_inline(tp);

	/* AccECN option beacon depends on mstamp, it may change mss */
	if (tcp_ecn_mode_accecn(tp) && tcp_accecn_option_beacon_check(sk))
		mss_now = tcp_current_mss(sk);

	if (!push_one) {
		/* Do MTU probing. */
		result = tcp_mtu_probe(sk);
		if (!result) {
			return false;
		} else if (result > 0) {
			sent_pkts = 1;
		}
	}

	max_segs = tcp_tso_segs(sk, mss_now);
	while ((skb = tcp_send_head(sk))) {
		unsigned int limit;
		int missing_bytes;

		if (unlikely(tp->repair) && tp->repair_queue == TCP_SEND_QUEUE) {
			/* "skb_mstamp_ns" is used as a start point for the retransmit timer */
			tp->tcp_wstamp_ns = tp->tcp_clock_cache;
			skb_set_delivery_time(skb, tp->tcp_wstamp_ns, SKB_CLOCK_MONOTONIC);
			list_move_tail(&skb->tcp_tsorted_anchor, &tp->tsorted_sent_queue);
			tcp_init_tso_segs(skb, mss_now);
			goto repair; /* Skip network transmission */
		}

		if (tcp_pacing_check(sk))
			break;

		cwnd_quota = tcp_cwnd_test(tp);
		if (!cwnd_quota) {
			if (push_one == 2)
				/* Force out a loss probe pkt. */
				cwnd_quota = 1;
			else
				break;
		}
		cwnd_quota = min(cwnd_quota, max_segs);
		missing_bytes = cwnd_quota * mss_now - skb->len;
		if (missing_bytes > 0)
			tcp_grow_skb(sk, skb, missing_bytes);

		tso_segs = tcp_set_skb_tso_segs(skb, mss_now);

		if (unlikely(!tcp_snd_wnd_test(tp, skb, mss_now))) {
			is_rwnd_limited = true;
			break;
		}

		if (tso_segs == 1) {
			if (unlikely(!tcp_nagle_test(tp, skb, mss_now,
						     (tcp_skb_is_last(sk, skb) ?
						      nonagle : TCP_NAGLE_PUSH))))
				break;
		} else {
			if (!push_one &&
			    tcp_tso_should_defer(sk, skb, &is_cwnd_limited,
						 &is_rwnd_limited, max_segs))
				break;
		}
```

继续往下，通过前面的 pacing、拥塞额度、对端窗口、Nagle 与分段后，真正交给 IP 前还有反压检查与记账：

```c
		limit = mss_now;
		if (tso_segs > 1 && !tcp_urg_mode(tp))
			limit = tcp_mss_split_point(sk, skb, mss_now,
						    cwnd_quota,
						    nonagle);

		if (skb->len > limit &&
		    unlikely(tso_fragment(sk, skb, limit, mss_now, gfp)))
			break;

		if (tcp_small_queue_check(sk, skb, 0))
			break;

		/* Argh, we hit an empty skb(), presumably a thread
		 * is sleeping in sendmsg()/sk_stream_wait_memory().
		 * We do not want to send a pure-ack packet and have
		 * a strange looking rtx queue with empty packet(s).
		 */
		if (TCP_SKB_CB(skb)->end_seq == TCP_SKB_CB(skb)->seq)
			break;

		if (unlikely(tcp_transmit_skb(sk, skb, 1, gfp)))
			break;

repair:
		/* Advance the send_head.  This one is sent out.
		 * This call will increment packets_out.
		 */
		tcp_event_new_data_sent(sk, skb);

		tcp_minshall_update(tp, mss_now, skb);
		sent_pkts += tcp_skb_pcount(skb);

		if (push_one)
			break;
	}
```

把六道门按排障含义整理：

| 门 | 代码依据 | 卡住时说明什么 | `ss -ti` 对应 |
| --- | --- | --- | --- |
| Pacing | `tcp_pacing_check(sk)` | 拥塞控制要求按速率发送，当前时刻不允许再发 | `busy` 时间增长 |
| MTU 探测 | `tcp_mtu_probe(sk)` | 正在试更大的路径 MTU，部分包被探测逻辑暂扣 | — |
| 拥塞窗口 | `tcp_cwnd_test(tp)` | `in_flight` 达到 `snd_cwnd` | `cwnd_limited` |
| 对端接收窗口 | `tcp_snd_wnd_test(tp, skb, mss_now)` | 对端窗口不够，`tcp_wnd_end(tp)` 放不下这个 skb | `rwnd_limited` |
| Nagle / TSO 延迟 | `tcp_nagle_test()`、`tcp_tso_should_defer()` | 小包等待合并，或想攒一个更合适的 TSO 大包 | 关闭 Nagle 后消失 |
| qdisc/TSQ 反压 | `tcp_small_queue_check(sk, skb, 0)` | 网卡/qdisc 排队太多，发送被节流 | `busy` 或发送吞吐受限于链路 |

通过所有门后，`tcp_transmit_skb(sk, skb, 1, gfp)` 会复制 skb 并构造 TCP 头（选项、时间戳、SACK、窗口、校验和由协议栈/网卡 offload 处理），设置 delivery time，再交给 `ip_queue_xmit()` 路由到 qdisc。如果返回失败，说明发送队列/内存暂时不允许，skb 留在写队列，函数 `break` 后由定时器或 TX 完成中断再次触发。

### tcp_event_new_data_sent

包交给 IP 之后，才从写队列挪到重传队列：

```c
static void tcp_event_new_data_sent(struct sock *sk, struct sk_buff *skb)
{
	struct inet_connection_sock *icsk = inet_csk(sk);
	struct tcp_sock *tp = tcp_sk(sk);
	unsigned int prior_packets = tp->packets_out;

	WRITE_ONCE(tp->snd_nxt, TCP_SKB_CB(skb)->end_seq);

	__skb_unlink(skb, &sk->sk_write_queue);
	tcp_rbtree_insert(&sk->tcp_rtx_queue, skb);

	if (tp->highest_sack == NULL)
		tp->highest_sack = skb;

	tp->packets_out += tcp_skb_pcount(skb);
	if (!prior_packets || icsk->icsk_pending == ICSK_TIME_LOSS_PROBE)
		tcp_rearm_rto(sk);

	NET_ADD_STATS(sock_net(sk), LINUX_MIB_TCPORIGDATASENT,
		      tcp_skb_pcount(skb));
	tcp_check_space(sk);
}
```

这段代码是理解“为什么 `ss -ti` 里 `notsent` 和 `unacked` 会同时变化”的关键：

- `snd_nxt` 推进到该 skb 的 `end_seq`；
- `skb` 从 `sk_write_queue` 摘出，插入 `tcp_rtx_queue` 红黑树；**不是留在写队列等 ACK**；
- `packets_out` 增加该 skb 的 TSO 段数 `tcp_skb_pcount(skb)`；
- 如果此前没有在飞包，或当前挂的是 TLP（loss probe）定时器，重新武装 RTO（`tcp_rearm_rto()`）；
- `tcp_check_space()` 检查写空间是否因之前 ACK 释放而可用，并唤醒 `sk_stream_wait_memory()` 的写者。

后续 ACK 到达时，`tcp_clean_rtx_queue()` 会从 `tcp_rtx_queue` 左端删除被确认的 skb，回调 `sk_wmem_queued` 与拥塞控制；如果 ACK 部分确认了某个 skb，会用 `tcp_trim_head()` 把已确认前缀裁掉。重传路径直接遍历同一棵 `tcp_rtx_queue`，这是“发送成功即入重传树”而不是“写队列就是重传队列”的原因。

### Fast Open

Fast Open 的发送分叉在 `tcp_sendmsg_locked()` 头部：`MSG_FASTOPEN` 会让 `tcp_sendmsg_fastopen()` 在 SYN 上携带数据，或在被动 Fast Open 下允许在三次握手完成前写数据。建连细节（cookie 生成与校验、TFO 队列、`tcp_rcv_fastopen_synack()`）见 [Connection_Setup](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)；状态机侧 `SYN_SENT` 与 `SYN_RECV` 的衔接见 [State](/docs/CS/OS/Linux/net/TCP/State.md)。

### Zero Copy and Splice

应用侧常见三条“少拷贝”路径，别混用：

- **`MSG_ZEROCOPY`**：用户页直接挂 skb，发送时由网卡 DMA 读；内核不复制负载，但需要 `SO_ZEROCOPY`、`NETIF_F_SG`，并且发送完成事件从 `SO_EE_ORIGIN_ZEROCOPY` 错误队列回收；失败会回退到拷贝路径并可能重复计费，应用要按 `copy` 字段判断。
- **`MSG_SPLICE_PAGES`**：从 `splice()`/`sendfile()` 进入，页直接成为 skb frag；若 route 不支持 SG 则不启用，退回普通拷贝。
- **`tcp_splice_read()` / `splice()` 接收方向**：从 socket 接收队列把页搬给 pipe，不经过用户态；但 TCP 的零拷贝读仍受 skb 布局限制，遇到需要线性化的小包会退化。

无论哪条路径，**`write_seq`、`end_seq` 与写内存记账都不能省**；零拷贝只省负载拷贝，不省 TCP 的序列号与重传记账。

## Window

<div style="text-align: center;">

![TCP 窗口与接收队列](../../img/linux-net-tcp-recv-path.svg)

</div>

<p style="text-align: center;">图 2. 接收路径中窗口与队列的关系：rcv_nxt 是已按序收到的连续末尾，copied_seq 是应用已读末尾，两者之差决定通告窗口；乱序数据进 out_of_order_queue 等待补洞。</p>

窗口选择由 `__tcp_select_window()` 计算，调用点主要在构造 ACK/SYNACK 与 `tcp_cleanup_rbuf()` 补发窗口更新时：

```c
	full_space = min_t(int, tp->window_clamp, allowed_space);

	if (unlikely(mss > full_space)) {
		mss = full_space;
		if (mss <= 0)
			return 0;
	}

	/* Only allow window shrink if the sysctl is enabled and we have
	 * a non-zero scaling factor in effect.
	 */
	if (READ_ONCE(net->ipv4.sysctl_tcp_shrink_window) && tp->rx_opt.rcv_wscale)
		goto shrink_window_allowed;
```

这段之后的关键分支可以概括为：

1. **先算可用空间**：`tcp_space(sk)` 是接收缓冲剩余可用字节，`tcp_full_space(sk)` 是最大可用空间；`full_space = min(window_clamp, allowed_space)`，其中 `window_clamp` 受 `tcp_rmem` 与接收自动调优共同约束。
2. **不让窗口无故收缩**：默认（`tcp_shrink_window = 0` 或未启用 wscale）只要 `free_space` 不低于 `full_space / 2`，就沿用已通告窗口 `rcv_wnd`，避免旧窗口承诺的数据无处安放；只有空间严重不足（小于 `allowed_space / 16` 或小于 `mss`）才直接返回 0，进入零窗口。
3. **SWS 避免**：有窗口缩放时，窗口向 `rcv_wscale` 对齐（向上对齐，避免小空间被缩放成 0）；无缩放时取 MSS 的整数倍；若新窗口不超过 `rcv_ssthresh`，被慢启动阈值限制。
4. **新窗口上限**：`rcv_ssthresh` 由接收自动调优（DRS）和 `tcp_clamp_window()` 更新；应用读得慢时它会把通告窗口压在较小值，防止对端猛发随后丢包。

窗口的三个指针在 `tcp_recvmsg_locked()` 与 `tcp_data_queue()` 里配合：

- `rcv_nxt` 随按序数据到达前推；
- `copied_seq` 随用户读取前推（`MSG_PEEK` 只移动局部 `peek_seq`，不改 `copied_seq`）；
- `rcv_wup` 记录上次窗口更新时的 `rcv_nxt`；`rcv_nxt - rcv_wup` 大于 `rcv_mss` 或应用读空缓冲时，`__tcp_cleanup_rbuf()` 会考虑立即发窗口更新 ACK。

更完整的接收缓冲记账、`tcp_rmem` 自动调优与零窗口探测见 [Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)。

## Recv

### tcp_rcv_established

收包先经 [Lookup](/docs/CS/OS/Linux/net/TCP/Lookup.md) 命中 socket，再由 [State](/docs/CS/OS/Linux/net/TCP/State.md) 决定进入哪个状态处理器；`ESTABLISHED` 走 `tcp_rcv_established()`。它的快路径依据是 `pred_flags`：

```c
	if ((tcp_flag_word(th) & TCP_HP_BITS) == tp->pred_flags &&
	    TCP_SKB_CB(skb)->seq == tp->rcv_nxt &&
	    !after(TCP_SKB_CB(skb)->ack_seq, tp->snd_nxt)) {
		int tcp_header_len = tp->tcp_header_len;
		s32 delta = 0;
		int flag = 0;
```

快路径的纯 ACK 分支（无数据，只确认我们的发送）：

```c
			if (len == tcp_header_len) {
				/* Predicted packet is in window by definition.
				 * seq == rcv_nxt and rcv_wup <= rcv_nxt.
				 * Hence, check seq<=rcv_wup reduces to:
				 */
				if (tcp_header_len ==
				    (sizeof(struct tcphdr) + TCPOLEN_TSTAMP_ALIGNED) &&
				    tp->rcv_nxt == tp->rcv_wup)
					flag |= __tcp_replace_ts_recent(tp,
									delta);

				tcp_ecn_received_counters(sk, skb, 0);

				/* We know that such packets are checksummed
				 * on entry.
				 */
				tcp_ack(sk, skb, flag);
				__kfree_skb(skb);
				tcp_data_snd_check(sk);
				/* When receiving pure ack in fast path, update
				 * last ts ecr directly instead of calling
				 * tcp_rcv_rtt_measure_ts()
				 */
				tp->rcv_rtt_last_tsecr = tp->rx_opt.rcv_tsecr;
				return;
```

快路径的数据分支先验完整校验和、确认段在窗口内、且接收缓冲有空间，然后直接入队：

```c
			if (tcp_checksum_complete(skb))
				goto csum_error;

			if (after(TCP_SKB_CB(skb)->end_seq,
				  tp->rcv_nxt + tcp_receive_window(tp)))
				goto validate;

			if ((int)skb->truesize > sk->sk_forward_alloc)
				goto step5;

			/* Predicted packet is in window by definition.
			 * seq == rcv_nxt and rcv_wup <= rcv_nxt.
			 * Hence, check seq<=rcv_wup reduces to:
			 */
			if (tcp_header_len ==
			    (sizeof(struct tcphdr) + TCPOLEN_TSTAMP_ALIGNED) &&
			    tp->rcv_nxt == tp->rcv_wup)
				flag |= __tcp_replace_ts_recent(tp,
								delta);

			tcp_rcv_rtt_measure_ts(sk, skb);

			NET_INC_STATS(sock_net(sk), LINUX_MIB_TCPHPHITS);

			/* Bulk data transfer: receiver */
			tcp_cleanup_skb(skb);
			__skb_pull(skb, tcp_header_len);
			tcp_ecn_received_counters(sk, skb,
						  len - tcp_header_len);
			eaten = tcp_queue_rcv(sk, skb, &fragstolen);
```

任何一项不满足就进入慢路径。慢路径并没有另一套状态机，它只是回到 RFC 793 的通用步骤：

```c
slow_path:
	if (len < (th->doff << 2) || tcp_checksum_complete(skb))
		goto csum_error;

	if (!th->ack && !th->rst && !th->syn) {
		reason = SKB_DROP_REASON_TCP_FLAGS;
		goto discard;
	}

	/*
	 *	Standard slow path.
	 */
validate:
	if (!tcp_validate_incoming(sk, skb, th, 1))
		return;

step5:
	tcp_ecn_received_counters_payload(sk, skb);

	reason = tcp_ack(sk, skb, FLAG_SLOWPATH | FLAG_UPDATE_TS_RECENT);
	if ((int)reason < 0) {
		reason = -reason;
		goto discard;
	}
	tcp_rcv_rtt_measure_ts(sk, skb);

	/* Process urgent data. */
	tcp_urg(sk, skb, th);

	/* step 7: process the segment text */
	tcp_data_queue(sk, skb);

	tcp_data_snd_check(sk);
	tcp_ack_snd_check(sk);
```

对比快慢路径：

- **快路径假设**：`flag_word` 与 `pred_flags` 匹配、`seq == rcv_nxt`、`ack_seq <= snd_nxt`、时间戳对齐、没有乱序/URG/窗口变化/缓冲不足。满足时纯 ACK 直接 `tcp_ack()` 后返回；数据直接 `tcp_queue_rcv()` 入队，再按情况 `tcp_ack()`、`tcp_data_snd_check()`、`__tcp_ack_snd_check()`、`tcp_data_ready()`。
- **慢路径**：`tcp_validate_incoming()`（PAWS、序号、RST、SYN challenge）→ `tcp_ack()` → `tcp_urg()` → `tcp_data_queue()`（有序/乱序/重复/FIN）→ `tcp_data_snd_check()` → `tcp_ack_snd_check()`。
- **唤醒不在快路径里“每个包都 wake”**：快路径末尾调 `tcp_data_ready()`，是否真正 `sk_data_ready()` 由下一节的阈值判断。

### tcp_queue_rcv

按序数据进入接收队列前，先尝试与队尾 skb 合并：

```c
static int __must_check tcp_queue_rcv(struct sock *sk, struct sk_buff *skb,
				      bool *fragstolen)
{
	int eaten;
	struct sk_buff *tail = skb_peek_tail(&sk->sk_receive_queue);

	eaten = (tail &&
		 tcp_try_coalesce(sk, tail,
				  skb, fragstolen)) ? 1 : 0;
	tcp_rcv_nxt_update(tcp_sk(sk), TCP_SKB_CB(skb)->end_seq);
	if (!eaten) {
		tcp_add_receive_queue(sk, skb);
		skb_set_owner_r(skb, sk);
	}
	return eaten;
}
```

`tcp_try_coalesce()` 能合并时，直接复用尾部 skb 的页片段，避免分配新 skb；不能合并时用 `tcp_add_receive_queue()` 挂入队列并设置 `skb_set_owner_r()`（把 skb 的 truesize 记到 socket 接收内存账上）。随后 `tcp_rcv_nxt_update()` 推进 `rcv_nxt`：这就是“按序”的含义——只有连续缺口被补齐，`rcv_nxt` 才能前进。

`tcp_data_queue()` 的职责比名字大，它负责把到来的段分成四类处理：

| 段类型 | 判断 | 处理 |
| --- | --- | --- |
| 按序新数据 | `seq == rcv_nxt` 且无缺口 | `tcp_queue_rcv()`；必要时更新窗口、唤醒交付 |
| 乱序数据 | `seq > rcv_nxt` | `tcp_data_queue_ofo()` 插入乱序红黑树，记 SACK 块，回 dup ACK |
| 重复数据 | `end_seq <= rcv_nxt` 或落在已收区间 | 丢弃，按需记 DSACK、`tcp_enter_quickack_mode()` 快速 ACK |
| 带 FIN | `tcp_fin` 标志 | 先按序入队数据，再调 `tcp_fin()` 做状态迁移（见 State） |

乱序队列补齐时，`tcp_ofo_queue()` 从红黑树取出连续段，逐个调用 `tcp_queue_rcv()` 推进 `rcv_nxt`，再更新 SACK 状态并尝试唤醒。注意：**乱序数据也计入接收内存**，如果应用不读、乱序堆太多，内核会在 `tcp_data_queue_ofo()` 里通过 `tcp_try_rmem_schedule()` 拒绝新的乱序段，丢弃并计入 `TcpExtTCPOFODrop`；这不是 bug，而是用丢包换内存安全。

### tcp_data_ready

数据入队后，什么时候叫醒等 `epoll`/`recv` 的进程？不是每个包都叫：

```c
void tcp_data_ready(struct sock *sk)
{
	if (tcp_epollin_ready(sk, sk->sk_rcvlowat) || sock_flag(sk, SOCK_DONE))
		READ_ONCE(sk->sk_data_ready)(sk);
}
```

`tcp_epollin_ready()` 的判定展开：

```c
static inline bool tcp_epollin_ready(const struct sock *sk, int target)
{
	const struct tcp_sock *tp = tcp_sk(sk);
	int avail = READ_ONCE(tp->rcv_nxt) - READ_ONCE(tp->copied_seq);

	if (avail <= 0)
		return false;

	return (avail >= target) || tcp_rmem_pressure(sk) ||
	       (tcp_receive_window(tp) <= inet_csk(sk)->icsk_ack.rcv_mss);
}
```

四个条件任一成立就唤醒：

1. `avail >= target`：可用字节达到 `sk_rcvlowat`（默认 1，`SO_RCVLOWAT` 可调；`MSG_WAITALL` 会参与目标计算）；
2. `tcp_rmem_pressure()`：接收内存超过 `sk_rcvbuf` 的 7/8（`rcvbuf - rcvbuf>>3`）时提前唤醒，让应用把队列排空，避免继续丢包；
3. `tcp_receive_window(tp) <= icsk_ack.rcv_mss`：接收窗口已经小到一个 MSS，必须让应用尽快读；
4. `SOCK_DONE`：收到 FIN 后置位，保证 FIN 不会因为 `avail` 不够而永远不唤醒。

未达到条件时数据留在 `sk_receive_queue`，等下一次数据到达使 `avail` 达阈值、或应用主动 `recv()`、或超时事件触发；这能减少小包到达时的进程/软中断切换。

### tcp_recvmsg

`recv()` 的入口是 `tcp_recvmsg()`，它包一层 socket 锁与 busy poll，再调用 `tcp_recvmsg_locked()`：

```c
static int tcp_recvmsg_locked(struct sock *sk, struct msghdr *msg, size_t len,
			      int flags, struct scm_timestamping_internal *tss,
			      int *cmsg_flags)
{
	struct tcp_sock *tp = tcp_sk(sk);
	int last_copied_dmabuf = -1; /* uninitialized */
	int copied = 0;
	u32 peek_seq;
	u32 *seq;
	unsigned long used;
	int err;
	int target;		/* Read at least this many bytes */
	long timeo;
	struct sk_buff *skb, *last;
	u32 peek_offset = 0;
	u32 urg_hole = 0;

	err = -ENOTCONN;
	if (sk->sk_state == TCP_LISTEN)
		goto out;

	if (tp->recvmsg_inq)
		*cmsg_flags = TCP_CMSG_INQ;
	timeo = sock_rcvtimeo(sk, flags & MSG_DONTWAIT);

	/* Urgent data needs to be handled specially. */
	if (flags & MSG_OOB)
		goto recv_urg;

	if (unlikely(tp->repair)) {
		err = -EPERM;
		if (!(flags & MSG_PEEK))
			goto out;

		if (tp->repair_queue == TCP_SEND_QUEUE)
			goto recv_sndq;

		err = -EINVAL;
		if (tp->repair_queue == TCP_NO_QUEUE)
			goto out;

		/* 'common' recv queue MSG_PEEK-ing */
	}

	seq = &tp->copied_seq;
	if (flags & MSG_PEEK) {
		peek_offset = max(sk_peek_offset(sk, flags), 0);
		peek_seq = tp->copied_seq + peek_offset;
		seq = &peek_seq;
	}
```

- `seq` 指针默认指向 `tp->copied_seq`；`MSG_PEEK` 时指向局部 `peek_seq = copied_seq + peek_offset`，所以**预览不会推进真实消费位置**。应用如果并发 `recv()` 改变 `copied_seq`，`MSG_PEEK` 的 `peek_seq` 需要重新对齐，代码里用 `peek_seq - peek_offset - copied - urg_hole != copied_seq` 检测这种竞争。
- `target = sock_rcvlowat(sk, flags & MSG_WAITALL, len)`：阻塞读的最小返回字节数，也是前面 `tcp_epollin_ready()` 的目标值。
- 循环遍历 `sk_receive_queue`，找第一个满足 `*seq` 落在 `[skb->seq, skb->end_seq)` 的 skb，计算 `offset = *seq - skb->seq`；如果 `seq` 相等且有数据就直接拷贝。

拷贝与推进：

```c
		if (!(flags & MSG_TRUNC)) {
			if (last_copied_dmabuf != -1 &&
			    last_copied_dmabuf != !skb_frags_readable(skb))
				break;

			if (skb_frags_readable(skb)) {
				err = skb_copy_datagram_msg(skb, offset, msg,
							    used);
				if (err) {
					/* Exception. Bailout! */
					if (!copied)
						copied = -EFAULT;
					break;
				}
			} else {
				if (!(flags & MSG_SOCK_DEVMEM)) {
					/* dmabuf skbs can only be received
					 * with the MSG_SOCK_DEVMEM flag.
					 */
					if (!copied)
						copied = -EFAULT;

					break;
				}

				err = tcp_recvmsg_dmabuf(sk, skb, offset, msg,
							 used);
				if (err < 0) {
					if (!copied)
						copied = err;

					break;
				}
				used = err;
			}
		}

		last_copied_dmabuf = !skb_frags_readable(skb);

		WRITE_ONCE(*seq, *seq + used);
		copied += used;
		len -= used;
		if (flags & MSG_PEEK)
			sk_peek_offset_fwd(sk, used);
		else
			sk_peek_offset_bwd(sk, used);
		tcp_rcv_space_adjust(sk);
```

几个行为细节：

- **`MSG_TRUNC` 只推进不拷贝**：不调用 `skb_copy_datagram_msg()`，但仍推进 `*seq` 与 `copied`，用于“丢弃数据但想知道长度”的场景；
- **`MSG_PEEK`** 推进局部 `peek_seq` 和 `sk_peek_offset`，不调 `tcp_eat_recv_skb()`，skb 保留在队列；
- **`tcp_rcv_space_adjust()`** 在每次成功拷贝后调用，按最近一个 RTT 内应用消费的字节数做 DRS（Dynamic Receive Scaling）更新 `rcv_ssthresh`；只调大 `SO_RCVBUF` 而应用不读，窗口不会自动变大；
- **达到 `target` 且 `len` 还没读满**时，`copied >= target && !sk_backlog.tail` 会 `break` 返回，不会无限等；
- **`found_fin_ok`**：FIN 占一个序列号，读到 FIN 时 `WRITE_ONCE(*seq, *seq + 1)`；非 `MSG_PEEK` 时吃掉 skb，随后返回 `copied`；如果此时 `copied == 0`，`recv()` 返回 0，表示 EOF。

读完后统一收尾：

```c
void __tcp_cleanup_rbuf(struct sock *sk, int copied)
{
	struct tcp_sock *tp = tcp_sk(sk);
	bool time_to_ack = false;

	if (inet_csk_ack_scheduled(sk)) {
		const struct inet_connection_sock *icsk = inet_csk(sk);

		if (/* Once-per-two-segments ACK was not sent by tcp_input.c */
		    tp->rcv_nxt - tp->rcv_wup > icsk->icsk_ack.rcv_mss ||
		    /*
		     * If this read emptied read buffer, we send ACK, if
		     * connection is not bidirectional, user drained
		     * receive buffer and there was a small segment
		     * in queue.
		     */
		    (copied > 0 &&
		     ((icsk->icsk_ack.pending & ICSK_ACK_PUSHED2) ||
		      ((icsk->icsk_ack.pending & ICSK_ACK_PUSHED) &&
		       !inet_csk_in_pingpong_mode(sk))) &&
		      !atomic_read(&sk->sk_rmem_alloc)))
			time_to_ack = true;
	}

	/* We send an ACK if we can now advertise a non-zero window
	 * which has been raised "significantly".
	 *
	 * Even if window raised up to infinity, do not send window open ACK
	 * in states, where we will not receive more. It is useless.
	 */
	if (copied > 0 && !time_to_ack && !(sk->sk_shutdown & RCV_SHUTDOWN)) {
		__u32 rcv_window_now = tcp_receive_window(tp);

		/* Optimize, __tcp_select_window() is not cheap. */
		if (2*rcv_window_now <= tp->window_clamp) {
			__u32 new_window = __tcp_select_window(sk);

			/* Send ACK now, if this read freed lots of space
			 * in our buffer. Certainly, new_window is new window.
			 * We can advertise it now, if it is not less than current one.
			 * "Lots" means "at least twice" here.
			 */
			if (new_window && new_window >= 2 * rcv_window_now)
				time_to_ack = true;
		}
	}
	if (time_to_ack) {
		tcp_mstamp_refresh(tp);
		tcp_send_ack(sk);
	}
}
```

`__tcp_cleanup_rbuf()` 回答“应用读走数据后要不要立即补发 ACK”：

- 若已安排延迟 ACK（`inet_csk_ack_scheduled()`），且 `rcv_nxt - rcv_wup > rcv_mss`（这次读让未确认的接收跨度超过一个 MSS），或者这次读空了接收缓冲且处于需要推送 ACK 的模式，立即发 ACK；
- 若接收窗口可以显著变大（当前窗口的两倍仍不超过 `window_clamp`，且新窗口 ≥ 2 倍旧窗口），立即发窗口更新 ACK；
- 否则不补发，让正常延迟 ACK 定时器或下一次数据到达时捎带确认，避免每个 `recv()` 都产生纯 ACK。

## Close

关闭从 API 语义上分三档：

- **`shutdown(SHUT_WR)`**：只关发送方向，发 FIN；接收方向仍可读对端数据；不改 `sk_state` 为 `CLOSE`，也不置 `SOCK_DEAD`；
- **`close()`**：同时关读写，发送 FIN 或（在异常条件下）RST，解绑 fd，进入孤儿处理；
- **`SO_LINGER`**：控制 `close()` 是否等待发送队列排空，以及超时/零超时是否发 RST。

状态机视角的 FIN/RST 与状态迁移见 [State](/docs/CS/OS/Linux/net/TCP/State.md) 与图 2；这一节讲对象与队列。

### tcp_shutdown

```c
void tcp_shutdown(struct sock *sk, int how)
{
	/*	We need to grab some memory, and put together a FIN,
	 *	and then put it into the queue to be sent.
	 *		Tim MacKenzie(tym@dibbler.cs.monash.edu.au) 4 Dec '92.
	 */
	if (!(how & SEND_SHUTDOWN))
		return;

	/* If we've already sent a FIN, or it's a closed state, skip this. */
	if ((1 << sk->sk_state) &
	    (TCPF_ESTABLISHED | TCPF_SYN_SENT |
	     TCPF_CLOSE_WAIT)) {
		/* Clear out any half completed packets.  FIN if needed. */
		if (tcp_close_state(sk))
			tcp_send_fin(sk);
	}
}
```

`shutdown(SHUT_WR)` 走 `tcp_shutdown()`：只在 `ESTABLISHED` / `SYN_SENT` / `CLOSE_WAIT` 三种状态发 FIN，调用 `tcp_close_state()` 查表决定目标状态与是否发 FIN，然后 `tcp_send_fin()`。因为 `tcp_close_state()` 对 `ESTABLISHED` 返回 `TCP_FIN_WAIT1 | TCP_ACTION_FIN`，所以 `shutdown(SHUT_WR)` 后 `ss` 看到的是 `FIN_WAIT1` 而不是 `CLOSE_WAIT`；这与对端视角区分开：收到 FIN 的被动方是 `CLOSE_WAIT`。`SYN_SENT` 时 `tcp_close_state()` 返回 `CLOSE` 且不带 FIN，`shutdown(SHUT_WR)` 不会在未完成握手的连接上发 FIN。

### tcp_close

`close()` 走 `__tcp_close()`（外层 `tcp_close()` 持有 socket 锁）：

```c
void __tcp_close(struct sock *sk, long timeout)
{
	bool data_was_unread = false;
	struct sk_buff *skb;
	int state;

	WRITE_ONCE(sk->sk_shutdown, SHUTDOWN_MASK);

	if (sk->sk_state == TCP_LISTEN) {
		tcp_set_state(sk, TCP_CLOSE);

		/* Special case. */
		inet_csk_listen_stop(sk);

		goto adjudge_to_death;
	}

	/*  We need to flush the recv. buffs.  We do this only on the
	 *  descriptor close, not protocol-sourced closes, because the
	 *  reader process may not have drained the data yet!
	 */
	while ((skb = skb_peek(&sk->sk_receive_queue)) != NULL) {
		u32 end_seq = TCP_SKB_CB(skb)->end_seq;

		if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)
			end_seq--;
		if (after(end_seq, tcp_sk(sk)->copied_seq))
			data_was_unread = true;
		tcp_eat_recv_skb(sk, skb);
	}

	/* If socket has been already reset (e.g. in tcp_reset()) - kill it. */
	if (sk->sk_state == TCP_CLOSE)
		goto adjudge_to_death;
```

注意这里先 `sk_shutdown = SHUTDOWN_MASK`，再把接收队列里所有 skb 吃掉并判断 `data_was_unread`：如果应用的接收队列里还有没读走的数据（不计 FIN 自身占的那一个序列号），关闭就是“丢数据”，不能优雅 FIN；这是 RFC 2525 2.17 的建议。

紧接着的三个分支决定“FIN 还是 RST”：

```c
	if (unlikely(tcp_sk(sk)->repair)) {
		sk->sk_prot->disconnect(sk, 0);
	} else if (data_was_unread) {
		/* Unread data was tossed, zap the connection. */
		NET_INC_STATS(sock_net(sk), LINUX_MIB_TCPABORTONCLOSE);
		tcp_set_state(sk, TCP_CLOSE);
		tcp_send_active_reset(sk, SK_RST_REASON_TCP_ABORT_ON_CLOSE);
	} else if (sock_flag(sk, SOCK_LINGER) && !sk->sk_lingertime) {
		/* Check zero linger _after_ checking for unread data. */
		sk->sk_prot->disconnect(sk, 0);
		NET_INC_STATS(sock_net(sk), LINUX_MIB_TCPABORTONDATA);
	} else if (tcp_close_state(sk)) {
		/* We FIN if the application ate all the data before
		 * zapping the connection.
		 */

		/* RED-PEN. Formally speaking, we have broken TCP state
		 * machine. State transitions:
		 *
		 * TCP_ESTABLISHED -> TCP_FIN_WAIT1
		 * TCP_SYN_RECV	-> TCP_FIN_WAIT1 (it is difficult)
		 * TCP_CLOSE_WAIT -> TCP_LAST_ACK
		 *
		 * are legal only when FIN has been sent (i.e. in window),
		 * rather than queued out of window. Purists blame.
		 *
		 * F.e. "RFC state" is ESTABLISHED,
		 * if Linux state is FIN-WAIT-1, but FIN is still not sent.
		 *
		 * The visible declinations are that sometimes
		 * we enter time-wait state, when it is not required really
		 * (harmless), do not send active resets, when they are
		 * required by specs (TCP_ESTABLISHED, TCP_CLOSE_WAIT, when
		 * they look as CLOSING or LAST_ACK for Linux)
		 * Probably, I missed some more holelets.
		 * 						--ANK
		 * XXX (TFO) - To start off we don't support SYN+ACK+FIN
		 * in a single packet! (May consider it later but will
		 * probably need API support or TCP_CORK SYN-ACK until
		 * data is written and socket is closed.)
		 */
		tcp_send_fin(sk);
	}
```

分叉逻辑：

| 条件 | 分支 | 结果 |
| --- | --- | --- |
| `TCP_REPAIR` 模式 | `sk->sk_prot->disconnect()` | 直接断开，用于连接修复工具 |
| 接收队列有未读数据 | `TCP_ABORT_ON_CLOSE` | 直接 `tcp_send_active_reset()`，发 RST，避免对端以为数据已送达 |
| `SO_LINGER` 开启且 `sk_lingertime == 0` | `disconnect()` → `TCP_ABORTONDATA` | 立即 RST，不等待写队列 |
| 正常关闭且 `tcp_close_state()` 返回 FIN | `tcp_send_fin()` | 按状态表进入 FIN_WAIT1 / LAST_ACK；若本端已发过 FIN 则跳过 |
| `TCP_LISTEN` | 提前 `inet_csk_listen_stop()` | 停止监听，清半连接队列，不进入 FIN 流程 |

之后 `sk_stream_wait_close(sk, timeout)` 处理阻塞关闭的等待：`SO_LINGER` 正超时期间会等 `snd_una` 追上 `write_seq`（或超时），否则立即返回继续孤儿化。

### tcp_send_fin

```c
void tcp_send_fin(struct sock *sk)
{
	struct sk_buff *skb, *tskb, *tail = tcp_write_queue_tail(sk);
	struct tcp_sock *tp = tcp_sk(sk);

	/* Optimization, tack on the FIN if we have one skb in write queue and
	 * this skb was not yet sent, or we are under memory pressure.
	 * Note: in the latter case, FIN packet will be sent after a timeout,
	 * as TCP stack thinks it has already been transmitted.
	 */
	tskb = tail;
	if (!tskb && tcp_under_memory_pressure(sk))
		tskb = skb_rb_last(&sk->tcp_rtx_queue);

	if (tskb) {
		TCP_SKB_CB(tskb)->tcp_flags |= TCPHDR_FIN;
		TCP_SKB_CB(tskb)->end_seq++;
		tp->write_seq++;
		if (!tail) {
			/* This means tskb was already sent.
			 * Pretend we included the FIN on previous transmit.
			 * We need to set tp->snd_nxt to the value it would have
			 * if FIN had been sent. This is because retransmit path
			 * does not change tp->snd_nxt.
			 */
			WRITE_ONCE(tp->snd_nxt, tp->snd_nxt + 1);
			return;
		}
	} else {
		skb = alloc_skb_fclone(MAX_TCP_HEADER,
				       sk_gfp_mask(sk, GFP_ATOMIC |
						       __GFP_NOWARN));
		if (unlikely(!skb))
			return;

		INIT_LIST_HEAD(&skb->tcp_tsorted_anchor);
		skb_reserve(skb, MAX_TCP_HEADER);
		sk_forced_mem_schedule(sk, skb->truesize);
		/* FIN eats a sequence byte, write_seq advanced by tcp_queue_skb(). */
		tcp_init_nondata_skb(skb, sk, tp->write_seq,
				     TCPHDR_ACK | TCPHDR_FIN);
		tcp_queue_skb(sk, skb);
	}
	__tcp_push_pending_frames(sk, tcp_current_mss(sk), TCP_NAGLE_OFF);
}
```

`tcp_send_fin()` 的三种情况：

1. **写队列尾部还有未发送的 skb**：直接把 FIN 标在尾部 skb 上，`end_seq++`、`write_seq++`；FIN 会随这批数据一起发出，不额外占一个包；
2. **写队列为空、但内存压力下重传队列尾部有已发出的 skb**：把 FIN 标到那个已发出的 skb 上，并手动把 `snd_nxt` 推 1，假装 FIN 已经在上次传输中带出；实际会在下次重传该 skb 时带上 FIN，省去分配空 skb；
3. **都没有**：分配一个不带负载的 skb，设 `TCPHDR_ACK | TCPHDR_FIN`，挂到写队列，推进 `write_seq`，然后用 `__tcp_push_pending_frames(..., TCP_NAGLE_OFF)` 立即尝试发送。

注意 FIN 只是“占用序列号的一个标志”，它和普通数据一样要 ACK、会被重传、会受拥塞窗口与对端窗口约束；区别只在 `tcp_retransmit_skb()` 时不会重传 FIN 之后的数据（不存在）。

### Orphan and FIN_WAIT2

`close()` 之后 fd 没了，但连接还在协议栈里，socket 变成孤儿：

```c
adjudge_to_death:
	state = sk->sk_state;
	sock_hold(sk);
	sock_orphan(sk);

	local_bh_disable();
	bh_lock_sock(sk);
	/* remove backlog if any, without releasing ownership. */
	__release_sock(sk);

	tcp_orphan_count_inc();

	/* Have we already been destroyed by a softirq or backlog? */
	if (state != TCP_CLOSE && sk->sk_state == TCP_CLOSE)
		goto out;

	/*	This is a (useful) BSD violating of the RFC. There is a
```

读这段要注意：

- `sock_orphan(sk)` 把 socket 从文件描述符解绑，进程退出后仍由协议栈持有；`tcp_orphan_count_inc()` 计入全局孤儿计数，受 `tcp_max_orphans` 限制；
- `FIN_WAIT2` 是主动关闭后最容易“挂住”的状态：
  - `tp->linger2 < 0`（`TCP_LINGER2` 设为负）→ 直接 RST 关闭；
  - `tcp_fin_time(sk) > TCP_TIMEWAIT_LEN`（60 秒）→ **不降级**，保留完整 `tcp_sock`，用 `tcp_reset_keepalive_timer()` 在 `tmo - 60s` 后触发 keepalive 清理；
  - 否则 → `tcp_time_wait(sk, TCP_FIN_WAIT2, tmo)`：把 `tcp_sock` 降级为 `inet_timewait_sock`（`tw_substate = TCP_FIN_WAIT2`），定时器到点或收到 FIN 后转成真正的 `TCP_TIME_WAIT` 再等 60 秒；
- 仍在 `TCP_CLOSE` 以外的状态时，`tcp_check_oom()` 会按孤儿数或 socket 内存判断是否超过 `tcp_max_orphans` / `tcp_mem`；超限就 RST 并 `TCP_ABORT_ON_MEMORY`，这是 OOM 时保护系统的手段；
- 一旦 `sk_state == TCP_CLOSE`，处理 Fast Open 残留 `fastopen_rsk` 后 `inet_csk_destroy_sock()` 真正销毁；否则“reprieved until protocol close”，等对端 FIN/ACK 或定时器推进。

<div style="text-align: center;">

![TCP 关闭路径](../../img/linux-net-tcp-close.svg)

</div>

<p style="text-align: center;">图 3. TCP 关闭路径：主动方 ESTABLISHED → FIN_WAIT1 → FIN_WAIT2 → TIME_WAIT（或同时关闭进 CLOSING）；被动方 ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED；底部是 close() 的 RST 捷径、FIN_WAIT2 降级与孤儿清理。</p>

### Keepalive and FIN_WAIT2 Timer

- `SO_KEEPALIVE` 的探测由 `tcp_keepalive_timer()` 驱动，只在 `ESTABLISHED`（以及某些 `CLOSE_WAIT` 场景）发空 ACK 探测对端是否存活；失败达到 `tcp_keepalive_probes` 后关闭连接，错误码 `ETIMEDOUT`。
- `FIN_WAIT2` 的 keepalive 定时器用途不同：它只是给“对端一直不发 FIN”的孤儿连接设一个最终超时，不发送探测包；超时后 `tcp_keepalive_timer()` 在 `FIN_WAIT2` 分支里直接销毁或 RST。`tcp_fin_time()` 按 `linger2`、`TCP_TIMEWAIT_LEN`、RTO 计算这个期限，默认 60 秒对应降级为 timewait 块。
- 如果应用设置了 `TCP_LINGER2`，实际期限由该选项决定；`/proc/sys/net/ipv4/tcp_fin_timeout` 是 `linger2` 未设置时的兜底（历史上常被误解为“TIME_WAIT 时长”，其实 TIME_WAIT 固定 `TCP_TIMEWAIT_LEN = 60s`，`tcp_fin_timeout` 主要影响 FIN_WAIT2 的保留策略）。

## Retry

原 `retry` 章节已整并到 [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)，这里只保留入口级的索引：

- 重传定时器如何按 RTO 触发：`tcp_write_timeout()` → `tcp_retransmit_timer()` → `tcp_retransmit_skb()`；
- RTO 的最小/最大值、退避、`retransmits_timed_out()` 如何判断超时放弃；
- 快速重传、SACK 恢复、TLP（Tail Loss Probe）与 RACK 的协作；
- v7.2.7 与旧内核在重传计数、`icsk_retransmits` 语义上的差异。

本页发送路径中出现的 `tcp_rearm_rto()`、`tcp_schedule_loss_probe()`、`tcp_clean_rtx_queue()` 都是重传定时器与重传队列的接口，具体状态与算法在重传页展开。

## Congestion Control

拥塞控制已拆分到 [Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md) 与 [BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)。为避免外部链接失效，这里保留接口与算法的入口索引。

### State

`struct inet_connection_sock` 的拥塞状态 `icsk_ca_state` 有五个：

- `TCP_CA_Open`：正常状态，按 cwnd 窗口发送；
- `TCP_CA_Disorder`：收到重复 ACK / SACK 信息不一致，准备进入恢复；
- `TCP_CA_CWR`：本地发生拥塞（如 ECN、ICMP 源抑制）主动降窗；
- `TCP_CA_Recovery`：快速恢复中，用 SACK/PRR 控制发送节奏；
- `TCP_CA_Loss`：RTO 超时或重传定时器触发，进入丢失恢复。

状态迁移由 `tcp_fastretrans_alert()` 驱动，细节见 Congestion 页；发送路径上的 `tcp_cwnd_test()` 只是问“当前 `in_flight` 与 `snd_cwnd` 还允不允许发”，不负责切换状态。

### Congestion Control Interface

每个拥塞控制算法实现一组 `struct tcp_congestion_ops` 回调：`init`、`ssthresh`、`cong_avoid`、`cong_control`、`undo_cwnd`、`set_state`、`pkts_acked`、`tso_segs_goal` 等。内核在 `tcp_register_congestion_control()` 里挂到全局链表，按 `tcp_congestion_control` sysctl 或 `TCP_CONGESTION` 选项选择；`tcp_init_transfer()` / `tcp_init_cwnd()` 在建连完成时调用 `init` 与 `ssthresh`。

排障时先确认当前连接用的算法：

```bash
ss -tin state established | grep -E 'congestion|cubic|bbr'
sysctl net.ipv4.tcp_allowed_congestion_control
sysctl net.ipv4.tcp_congestion_control
```

### CUBIC

CUBIC 是 Linux 默认拥塞控制（v7.2.7 仍以 `cubic` 为默认选项）。它把窗口增长建模为关于时间的三次函数，核心参数在 `struct bictcp`：`last_max_cwnd`（上次拥塞窗口）、`tcp_cwnd`（当前目标）、`cnt`/`epoch_start`（时间单位）。`bictcp_update()` 按时间推进目标窗口，`bictcp_cong_avoid()` 在慢启动/拥塞避免阶段决定 `snd_cwnd_cnt` 是否前进；丢包后 `bictcp_recalc_ssthresh()` 按 β=0.7 降窗并设置 `last_max_cwnd`。

CUBIC 与 BBR 的对比、ECN 交互、`tcp_fastretrans_alert()` 完整状态转移见 [Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md) 与 [BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)。

## Diagnostics

数据面问题优先用 `ss -ti` 看队列和限额，再用 `nstat` 看计数：

```bash
# 发送队列 / 拥塞窗口 / 重传 / 限速时间
ss -tin state established
# 关键计数器
nstat -az | grep -E '^Tcp(RetransSegs|OutSegs|InSegs|ExtTCP(RcvQDrop|OFODrop|ZeroWindowDrop|MemoryPress|AbortOnClose|AbortOnMemory|BacklogDrop))'
```

读 `ss -ti` 时的对应关系：

| 字段 | 来源 | 说明 |
| --- | --- | --- |
| `notsent` | `sk_write_queue` 未发字节 | 还在应用写入侧，受 `rwnd`/`cwnd`/pacing/qdisc 限制 |
| `unacked` | `packets_out` / `tcp_rtx_queue` | 已发出等 ACK；重传会从这里重发 |
| `snd_cwnd` / `snd_ssthresh` | 拥塞控制 | `cwnd` 是当前发送额度，`ssthresh` 是慢启动阈值 |
| `rwnd_limited` / `sndbuf_limited` / `cwnd_limited` / `busy` | `tcp_chrono` 累计微秒 | 分别对应卡在对端窗口、本地写缓冲、拥塞窗口、pacing/TSQ |
| `retrans` / `lost` / `sacked` | 重传与 SACK 状态 | `lost` 是按 RACK/重复 ACK 判定丢失的包数 |
| `rwnd` / `rcv_space` / `rcv_rtt` | 接收窗口与 DRS | 应用读得慢时 `rcv_space` 压低，窗口跟着缩小 |

接收侧还要区分“内核收到了但应用没读”和“内核根本没收到”：

- `sk_receive_queue` / `out_of_order_queue` 堆积、`TcpExtTCPRcvQDrop` / `TcpExtTCPOFODrop` 增长 → 应用读得慢或接收缓冲不足，先查 `SO_RCVBUF`、`tcp_rmem`、应用消费循环；
- `TcpExtTCPZeroWindowDrop` / `TCPZeroWindowProbes` 增长 → 本端通告 0 窗口后对端探测，根因仍是应用不读或接收窗口被调优压小；
- `TcpExtTCPAbortOnClose` / `TCPAbortOnMemory` 增长 → `close()` 时有未读数据或 OOM 触发了 RST，在抓包上会看到关闭时直接 RST 而非 FIN；
- `sk_wmem_queued` 高、`notsent` 不降但 `cwnd` 还有余量 → 先看 `qdisc`/TSQ 反压与链路速率，而不是盲目调大 `SO_SNDBUF`。

## Links

- [TCP 选项协商](/docs/CS/OS/Linux/net/TCP/Options.md)
- [TCP 目录枢纽](/docs/CS/OS/Linux/net/TCP/README.md)
- [TCP 查找与哈希表](/docs/CS/OS/Linux/net/TCP/Lookup.md)
- [TCP 状态机与收包分派](/docs/CS/OS/Linux/net/TCP/State.md)
- [TCP 建连](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)
- [TCP 重传](/docs/CS/OS/Linux/net/TCP/Retransmission.md)
- [TCP 拥塞控制](/docs/CS/OS/Linux/net/TCP/Congestion.md)

## References

- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html)
- [RFC 5681: TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681.html)
- [RFC 7323: TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323.html)
- [Linux kernel networking documentation](https://docs.kernel.org/networking/index.html)
- [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
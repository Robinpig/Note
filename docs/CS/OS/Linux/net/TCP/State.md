## Introduction

版本基线 **v7.2.7**。

TCP 的状态机在 RFC 793 / RFC 9293 里是一张图：`CLOSED → SYN_SENT → ESTABLISHED → FIN_WAIT1 → FIN_WAIT2 → TIME_WAIT → CLOSED`，旁支有 `LISTEN`、`SYN_RECV`、`CLOSE_WAIT`、`LAST_ACK`、`CLOSING`。Linux 把这些状态存进 `sk->sk_state`，但**没有写成一个巨大的 `switch (sk_state)`**。真实实现是按“对象类型 + 状态”拆成多个入口：

- `TCP_ESTABLISHED` 有专门的快慢路径 `tcp_rcv_established()`，不和握手、关闭混在一起；
- `TCP_TIME_WAIT` 根本不是完整 `tcp_sock`，由轻量的 `tcp_timewait_state_process()` 单独处理；
- 半连接对象在 ehash 里挂着伪状态 `TCP_NEW_SYN_RECV`，命中后先回到 listener 再走 `tcp_check_req()`；
- `LISTEN`、`SYN_SENT`、`FIN_WAIT*`、`CLOSE_WAIT` 等由 `tcp_rcv_state_process()` 承担，内部再按状态分支。

这样拆的目的是把热路径做短、把特殊对象的生命周期分开，同时让“收包分派”和“状态推进”各自可读。读本篇时始终带着两个问题：

1. **这个包进来时，命中的是哪一种控制块？** 它的 `sk_state` 是什么？
2. **处理结束后，状态是谁改的？** 是 `tcp_rcv_state_process()`、`tcp_rcv_established()`、`tcp_fin()`，还是 `tcp_time_wait()`？

<div style="text-align: center;">

![TCP 收包状态分派](../../img/linux-net-tcp-state-dispatch.svg)

</div>

<p style="text-align: center;">图 1. 收包状态分派：TIME_WAIT 走轻量快路径，NEW_SYN_RECV 把半连接转正，LISTEN 收 SYN 建请求，ESTABLISHED 走头部预测快慢路径，其余状态统一进 tcp_rcv_state_process()。</p>

## State Enum

先看状态定义本身：

```c
enum {
	TCP_ESTABLISHED = 1,
	TCP_SYN_SENT,
	TCP_SYN_RECV,
	TCP_FIN_WAIT1,
	TCP_FIN_WAIT2,
	TCP_TIME_WAIT,
	TCP_CLOSE,
	TCP_CLOSE_WAIT,
	TCP_LAST_ACK,
	TCP_LISTEN,
	TCP_CLOSING,	/* Now a valid state */
	TCP_NEW_SYN_RECV,
	TCP_BOUND_INACTIVE, /* Pseudo-state for inet_diag */

	TCP_MAX_STATES	/* Leave at the end! */
};

#define TCP_STATE_MASK	0xF

#define TCP_ACTION_FIN	(1 << TCP_CLOSE)
```

这里有两个不是 RFC 状态机原生的成员：

- **`TCP_NEW_SYN_RECV`**：半连接对象 `request_sock` 在 ehash 中的“可查找状态”。它不是 `tcp_sock` 的正常状态，而是为了让第三个 ACK 能用四元组 O(1) 命中临时对象；`tcp_v4_rcv()` 看到它就知道要取 `inet_reqsk(sk)`、回到 `req->rsk_listener`。
- **`TCP_BOUND_INACTIVE`**：给 `inet_diag` 用的伪状态，表示“只绑定、未激活”的 socket 展示场景，不参与收包路径的状态分派。

`TCP_STATE_MASK` 是 `0xF`，`TCP_ACTION_FIN` 被放在 `1 << TCP_CLOSE` 这一位（`TCP_CLOSE` 是 7，所以是 `0x80`）。这个编码是 `tcp_close_state()` 查表的基础：表项低 4 位是新状态，高位是“要不要发 FIN”的标志。

`tcp_set_state()` 是状态变更的记账点：

```c
void tcp_set_state(struct sock *sk, int state)
{
	int oldstate = sk->sk_state;

	/* We defined a new enum for TCP states that are exported in BPF
	 * so as not force the internal TCP states to be frozen. The
	 * following checks will detect if an internal state value ever
	 * differs from the BPF value. If this ever happens, then we will
	 * need to remap the internal value to the BPF value before calling
	 * tcp_call_bpf_2arg.
	 */
	BUILD_BUG_ON((int)BPF_TCP_ESTABLISHED != (int)TCP_ESTABLISHED);
	BUILD_BUG_ON((int)BPF_TCP_SYN_SENT != (int)TCP_SYN_SENT);
	BUILD_BUG_ON((int)BPF_TCP_SYN_RECV != (int)TCP_SYN_RECV);
	BUILD_BUG_ON((int)BPF_TCP_FIN_WAIT1 != (int)TCP_FIN_WAIT1);
	BUILD_BUG_ON((int)BPF_TCP_FIN_WAIT2 != (int)TCP_FIN_WAIT2);
	BUILD_BUG_ON((int)BPF_TCP_TIME_WAIT != (int)TCP_TIME_WAIT);
	BUILD_BUG_ON((int)BPF_TCP_CLOSE != (int)TCP_CLOSE);
	BUILD_BUG_ON((int)BPF_TCP_CLOSE_WAIT != (int)TCP_CLOSE_WAIT);
	BUILD_BUG_ON((int)BPF_TCP_LAST_ACK != (int)TCP_LAST_ACK);
	BUILD_BUG_ON((int)BPF_TCP_LISTEN != (int)TCP_LISTEN);
	BUILD_BUG_ON((int)BPF_TCP_CLOSING != (int)TCP_CLOSING);
	BUILD_BUG_ON((int)BPF_TCP_NEW_SYN_RECV != (int)TCP_NEW_SYN_RECV);
	BUILD_BUG_ON((int)BPF_TCP_BOUND_INACTIVE != (int)TCP_BOUND_INACTIVE);
	BUILD_BUG_ON((int)BPF_TCP_MAX_STATES != (int)TCP_MAX_STATES);

	/* bpf uapi header bpf.h defines an anonymous enum with values
	 * BPF_TCP_* used by bpf programs. Currently gcc built vmlinux
	 * is able to emit this enum in DWARF due to the above BUILD_BUG_ON.
	 * But clang built vmlinux does not have this enum in DWARF
	 * since clang removes the above code before generating IR/debuginfo.
	 * Let us explicitly emit the type debuginfo to ensure the
	 * above-mentioned anonymous enum in the vmlinux DWARF and hence BTF
	 * regardless of which compiler is used.
	 */
	BTF_TYPE_EMIT_ENUM(BPF_TCP_ESTABLISHED);

	if (BPF_SOCK_OPS_TEST_FLAG(tcp_sk(sk), BPF_SOCK_OPS_STATE_CB_FLAG))
		tcp_call_bpf_2arg(sk, BPF_SOCK_OPS_STATE_CB, oldstate, state);

	switch (state) {
	case TCP_ESTABLISHED:
		if (oldstate != TCP_ESTABLISHED)
			TCP_INC_STATS(sock_net(sk), TCP_MIB_CURRESTAB);
		break;
	case TCP_CLOSE_WAIT:
		if (oldstate == TCP_SYN_RECV)
			TCP_INC_STATS(sock_net(sk), TCP_MIB_CURRESTAB);
		break;

	case TCP_CLOSE:
		if (oldstate == TCP_CLOSE_WAIT || oldstate == TCP_ESTABLISHED)
			TCP_INC_STATS(sock_net(sk), TCP_MIB_ESTABRESETS);

		sk->sk_prot->unhash(sk);
		if (inet_csk(sk)->icsk_bind_hash &&
		    !(sk->sk_userlocks & SOCK_BINDPORT_LOCK))
			inet_put_port(sk);
		fallthrough;
	default:
		if (oldstate == TCP_ESTABLISHED || oldstate == TCP_CLOSE_WAIT)
			TCP_DEC_STATS(sock_net(sk), TCP_MIB_CURRESTAB);
	}

	/* Change state AFTER socket is unhashed to avoid closed
	 * socket sitting in hash tables.
	 */
	inet_sk_state_store(sk, state);
}
```

三个可观测含义：

- **BPF `SOCK_OPS_STATE_CB`**：socket 若注册了该回调，状态变化会先通知 BPF 程序，参数是 `oldstate, state`；
- **统计计数**：`TCP_MIB_CURRESTAB` 统计“当前 ESTABLISHED 连接数”，从 `SYN_RECV` 直接跳到 `CLOSE_WAIT` 的 Fast Open 场景也要补计；
- **tracepoint**：`inet_sk_state_store()` 会调用 `trace_inet_sock_set_state(sk, old, new)`，这是排查状态抖动最直接的观测点之一（把“何时进入 FIN_WAIT1 / TIME_WAIT”变成时间线）。

## Receive Dispatch

### tcp_v4_rcv

`tcp_v4_rcv()` 在四元组查找成功后，先处理几种“特殊控制块 / 特殊状态”，再决定锁与进入哪个处理器。核心分流如下：

```c
lookup:
	sk = __inet_lookup_skb(skb, __tcp_hdrlen(th), th->source,
			       th->dest, sdif, &refcounted);
	if (!sk)
		goto no_tcp_socket;

	if (sk->sk_state == TCP_TIME_WAIT)
		goto do_time_wait;

	if (sk->sk_state == TCP_NEW_SYN_RECV) {
		struct request_sock *req = inet_reqsk(sk);
		bool req_stolen = false;
		struct sock *nsk;

		sk = req->rsk_listener;
```

后面还有一段决定“要不要拿 socket 锁”：

```c
	if (sk->sk_state == TCP_LISTEN) {
		ret = tcp_v4_do_rcv(sk, skb);
		goto put_and_return;
	}

	sk_incoming_cpu_update(sk);

	bh_lock_sock_nested(sk);
	tcp_segs_in(tcp_sk(sk), skb);
	ret = 0;
	if (!sock_owned_by_user(sk)) {
		ret = tcp_v4_do_rcv(sk, skb);
	} else {
		drop_reason = tcp_add_backlog(sk, skb);
		if (drop_reason)
			goto discard_and_relse;
	}
	bh_unlock_sock(sk);
```

两张表总结“状态 → 入口”：

| 命中的对象 / 状态 | 处理入口 | 关键动作 |
| --- | --- | --- |
| `TCP_TIME_WAIT` | `tcp_timewait_state_process()` | 轻量处理 FIN/ACK/RST/新 SYN，不碰完整 tcp_sock |
| `TCP_NEW_SYN_RECV` | `tcp_check_req()` → `tcp_child_process()` | 校验第三个 ACK，创建 child，喂给 child 状态机 |
| `TCP_LISTEN` | `tcp_v4_do_rcv()` → cookie check / `tcp_rcv_state_process()` | 收 SYN 建 request_sock，暂不创建完整 socket |
| `TCP_ESTABLISHED` | `tcp_v4_do_rcv()` → `tcp_rcv_established()` | 头部预测快路径；异常退慢路径 |
| 其余状态 | `tcp_v4_do_rcv()` → `tcp_rcv_state_process()` | 走 RFC 793 的通用步骤 |

另外，`sock_owned_by_user()` 为真时软中断不抢 socket 锁，而是把 skb 放进 backlog，等用户态 `release_sock()` 时再处理。这一步保证**同一 socket 的收发不会在软中断和进程上下文之间并发改状态**；代价是 backlog 也有长度/内存限制，打满会丢包并计入 `TcpExtTCPBacklogDrop`。

### tcp_v4_do_rcv

`tcp_v4_do_rcv()` 把上面的分流再落下：

```c
int tcp_v4_do_rcv(struct sock *sk, struct sk_buff *skb)
{
	enum skb_drop_reason reason;

	reason = psp_sk_rx_policy_check(sk, skb);
	if (reason)
		goto err_discard;

	if (sk->sk_state == TCP_ESTABLISHED) { /* Fast path */
		struct dst_entry *dst;

		dst = rcu_dereference_protected(sk->sk_rx_dst,
						lockdep_sock_is_held(sk));

		sock_rps_save_rxhash(sk, skb);
		sk_mark_napi_id(sk, skb);
		if (dst && unlikely(dst != skb_dst(skb))) {
			if (sk->sk_rx_dst_ifindex != skb->skb_iif ||
			    !INDIRECT_CALL_1(dst->ops->check, ipv4_dst_check,
					     dst, 0)) {
				RCU_INIT_POINTER(sk->sk_rx_dst, NULL);
				dst_release(dst);
			}
		}
		tcp_rcv_established(sk, skb);
		return 0;
	}

	if (tcp_checksum_complete(skb))
		goto csum_err;

	if (sk->sk_state == TCP_LISTEN) {
		struct sock *nsk = tcp_v4_cookie_check(sk, skb);

		if (!nsk)
			return 0;
		if (nsk != sk) {
			reason = tcp_child_process(sk, nsk, skb);
			sock_put(nsk);
			if (reason)
				goto reset;
			return 0;
		}
	} else
		sock_rps_save_rxhash(sk, skb);

	reason = tcp_rcv_state_process(sk, skb);
	if (reason)
		goto reset;
	return 0;

reset:
	tcp_v4_send_reset(sk, skb, sk_rst_convert_drop_reason(reason));
discard:
	sk_skb_reason_drop(sk, skb, reason);
	return 0;
```

两个细节值得记：

- **`ESTABLISHED` 在 checksum 之前就进 `tcp_rcv_established()`**：因为 `tcp_v4_rcv()` 已用 `skb_checksum_init()` 初始化了校验和，但真正验证推迟到快路径里需要拷贝数据时；纯 ACK 快路径甚至只验证头部信息。这不是“跳过校验”，而是把完整校验延后到真正需要数据字节时。
- **`LISTEN` 的 cookie 分支**：`tcp_v4_cookie_check()` 对非 SYN 包先试 `cookie_v4_check()`。SYN cookie 场景下，服务端没有为握手保存 `request_sock`，第三个 ACK 到达时由这里根据 ACK 中的 cookie 还原出 child（`nsk != sk`），直接交给 `tcp_child_process()`。所以 `LISTEN` 分支能返回两种结果：仍是 listener（普通 SYN，进状态机建请求），或已经还原出的 child。

### Nested Lock Dance: NEW_SYN_RECV

`TCP_NEW_SYN_RECV` 分支是握手期最绕的一段，可以按顺序理解：

1. `sk` 实际是 `request_sock` 的 `struct sock` 视图；先取 `req = inet_reqsk(sk)`，再取 `sk = req->rsk_listener`，拿回真正的 listener。
2. 做 xfrm 策略检查、`tcp_inbound_hash()`、完整校验和、`tcp_filter()`。
3. 如果 `req->rsk_listener` 已经不再是 `LISTEN`（比如 listener 关闭或 reuseport 迁移），尝试 `reuseport_migrate_sock()`；失败则丢弃 request 并回到 `lookup` 重查。
4. 调 `tcp_check_req(sk, skb, req, false, &req_stolen, ...)`：
   - 纯重传 SYN：重发 SYNACK，返回 NULL；
   - 合法 ACK：创建完整 child（`tcp_create_openreq_child()`，初始状态 `TCP_SYN_RECV`），完成哈希接力；
   - 无效 ACK：回 RST 或丢弃。
5. 若 `tcp_check_req()` 拿不到 child 且 `req_stolen` 为真（另一个 CPU 抢先建了完整 socket），恢复 skb 控制块并 `goto lookup`，重新查找现在应该已经换成完整 sock 的四元组。
6. 若拿到 child（`nsk != sk`），调 `tcp_child_process(sk, nsk, skb)` 把第三个 ACK 喂给 child；`tcp_child_process()` 内部调用 `tcp_rcv_state_process(child, skb)`，child 从 `SYN_RECV` 进入 `ESTABLISHED`，并在状态变化时唤醒父 listener 的 `sk_data_ready`（accept 队列可读）。

`tcp_check_req()` 里有一句关键的注释：**“For the vast majority of cases child->sk_state will be TCP_SYN_RECV”**。也就是说，正常服务端的第三个 ACK 不是由 listener 自己收尾，而是先造出 child，再让 child 走 `tcp_rcv_state_process()` 完成建连。listener 只负责被动接收新连接的通知。

## State Processor

`tcp_rcv_state_process()` 是除 `ESTABLISHED` 与 `TIME_WAIT` 外所有状态的公共入口。它的结构分三层：**先特殊分流，再统一校验/ACK，再按状态推进**。

### Early Branches

```c
enum skb_drop_reason
tcp_rcv_state_process(struct sock *sk, struct sk_buff *skb)
{
	struct tcp_sock *tp = tcp_sk(sk);
	struct inet_connection_sock *icsk = inet_csk(sk);
	const struct tcphdr *th = tcp_hdr(skb);
	struct request_sock *req;
	int queued = 0;
	SKB_DR(reason);

	switch (sk->sk_state) {
	case TCP_CLOSE:
		SKB_DR_SET(reason, TCP_CLOSE);
		goto discard;

	case TCP_LISTEN:
		if (th->ack)
			return SKB_DROP_REASON_TCP_FLAGS;

		if (th->rst) {
			SKB_DR_SET(reason, TCP_RESET);
			goto discard;
		}
		if (th->syn) {
			if (th->fin) {
				SKB_DR_SET(reason, TCP_FLAGS);
				goto discard;
			}
			/* It is possible that we process SYN packets from backlog,
			 * so we need to make sure to disable BH and RCU right there.
			 */
			rcu_read_lock();
			local_bh_disable();
			icsk->icsk_af_ops->conn_request(sk, skb);
			local_bh_enable();
			rcu_read_unlock();

			consume_skb(skb);
			return 0;
		}
		SKB_DR_SET(reason, TCP_FLAGS);
		goto discard;

	case TCP_SYN_SENT:
		tp->rx_opt.saw_tstamp = 0;
		tcp_mstamp_refresh(tp);
		queued = tcp_rcv_synsent_state_process(sk, skb, th);
		if (queued >= 0)
			return queued;

		/* Do step6 onward by hand. */
		tcp_urg(sk, skb, th);
		__kfree_skb(skb);
		tcp_data_snd_check(sk);
		return 0;
	}
```

这一段有两个容易看错的点：

- **`LISTEN` 收到 ACK 直接丢弃**：监听者没有“连接级 ACK”的语义；带 ACK 的包要么是异常，要么是已建立连接误入监听表；
- **`LISTEN` 收到 SYN 且带 FIN 也丢弃**：握手阶段的 SYN 不应该同时带 FIN（即便 TFO 也不把 FIN 塞进 SYN），内核用 `th->fin` 明确拒绝。

### Validate and ACK

处理完早分流后，普通状态进入统一校验：

```c
		tcp_mstamp_refresh(tp);
		queued = tcp_rcv_synsent_state_process(sk, skb, th);
		if (queued >= 0)
			return queued;

		/* Do step6 onward by hand. */
		tcp_urg(sk, skb, th);
		__kfree_skb(skb);
		tcp_data_snd_check(sk);
		return 0;
	}

	tcp_mstamp_refresh(tp);
	tp->rx_opt.saw_tstamp = 0;
	req = rcu_dereference_protected(tp->fastopen_rsk,
					lockdep_sock_is_held(sk));
	if (req) {
		bool req_stolen;

		WARN_ON_ONCE(sk->sk_state != TCP_SYN_RECV &&
		    sk->sk_state != TCP_FIN_WAIT1);

		SKB_DR_SET(reason, TCP_FASTOPEN);
		if (!tcp_check_req(sk, skb, req, true, &req_stolen, &reason))
			goto discard;
	}

	if (!th->ack && !th->rst && !th->syn) {
		SKB_DR_SET(reason, TCP_FLAGS);
		goto discard;
	}
	if (!tcp_validate_incoming(sk, skb, th, 0))
		return 0;

	/* step 5: check the ACK field */
	reason = tcp_ack(sk, skb, FLAG_SLOWPATH |
				  FLAG_UPDATE_TS_RECENT |
				  FLAG_NO_CHALLENGE_ACK);

	if ((int)reason <= 0) {
		if (sk->sk_state == TCP_SYN_RECV) {
			/* send one RST */
			if (!reason)
				return SKB_DROP_REASON_TCP_OLD_ACK;
			return -reason;
		}
		/* accept old ack during closing */
		if ((int)reason < 0) {
			tcp_send_challenge_ack(sk, false);
			reason = -reason;
			goto discard;
		}
	}
	SKB_DR_SET(reason, NOT_SPECIFIED);
```

这段逻辑对应 RFC 793 的顺序：

1. **先看段的标志位**：既不是 ACK、也不是 RST/SYN，没有任何可处理的控制位，丢弃；
2. **`tcp_validate_incoming()`**：做 PAWS、序号窗口、RST 合法性、SYN challenge 四类检查；检查不过的返回 `false`，skb 已经被丢弃或触发重置；
3. **第 5 步 ACK 检查**：`tcp_ack()` 返回错误原因时：
   - 对 `SYN_RECV`：无效 ACK 直接回 RST（握手尚未完成，不应容忍旧 ACK）；
   - 对关闭态：旧 ACK 可以容忍，回一个 challenge ACK 后丢弃，不拆连接。

### State Switch: Step 5 的落点

`tcp_ack()` 成功或可容忍后，进入状态推进的 `switch`：

```c
	case TCP_SYN_RECV:
		WRITE_ONCE(tp->delivered, tp->delivered + 1); /* SYN-ACK delivery isn't tracked in tcp_ack */
		if (!tp->srtt_us)
			tcp_synack_rtt_meas(sk, req);

		if (tp->rx_opt.tstamp_ok)
			tp->advmss -= TCPOLEN_TSTAMP_ALIGNED;

		if (req) {
			tcp_rcv_synrecv_state_fastopen(sk);
		} else {
			tcp_try_undo_spurious_syn(sk);
			tp->retrans_stamp = 0;
			tcp_init_transfer(sk, BPF_SOCK_OPS_PASSIVE_ESTABLISHED_CB,
					  skb);
			WRITE_ONCE(tp->copied_seq, tp->rcv_nxt);
		}
		tcp_ao_established(sk);
		smp_mb();
		tcp_set_state(sk, TCP_ESTABLISHED);
		sk->sk_state_change(sk);

		/* Note, that this wakeup is only for marginal crossed SYN case.
		 * Passively open sockets are not waked up, because
		 * sk->sk_sleep == NULL and sk->sk_socket == NULL.
		 */
		if (sk->sk_socket)
			sk_wake_async(sk, SOCK_WAKE_IO, POLL_OUT);

		WRITE_ONCE(tp->snd_una, TCP_SKB_CB(skb)->ack_seq);
		tp->snd_wnd = ntohs(th->window) << tp->rx_opt.snd_wscale;
		tcp_init_wl(tp, TCP_SKB_CB(skb)->seq);

		if (!inet_csk(sk)->icsk_ca_ops->cong_control)
			tcp_update_pacing_rate(sk);

		/* Prevent spurious tcp_cwnd_restart() on first data packet */
		tp->lsndtime = tcp_jiffies32;

		tcp_initialize_rcv_mss(sk);
		if (tcp_ecn_mode_accecn(tp))
			tcp_accecn_third_ack(sk, skb, tp->syn_ect_snt);
		tcp_fast_path_on(tp);
		if (sk->sk_shutdown & SEND_SHUTDOWN)
			tcp_shutdown(sk, SEND_SHUTDOWN);

		break;
```

这段是“被动建连完成”的核心：

- `SYN_RECV → ESTABLISHED` 不是只改一个字；要初始化 `snd_una`、`snd_wnd`（处理完窗口缩放）、`tcp_init_transfer()`、`copied_seq`，并打开 `pred_flags` 快路径；
- 对被动打开的 socket（还没 `accept()` 返回），`sk_socket` 为空，所以这里不会发 `POLL_OUT` 唤醒用户读；真正唤醒 `accept()` 的是父 listener 的 `sk_data_ready`，由 child 进入 ESTABLISHED 时触发；
- 如果握手中带的是 TFO，`req` 还在（Fast Open 的 request 尚未释放），需要调用 `tcp_rcv_synrecv_state_fastopen()` 清理 Fast Open 请求，而不是走普通 `tcp_init_transfer()` 那条路。

其余状态的推进在同一个 `switch` 里：

| 当前状态 | 触发条件 | 动作与下一个状态 |
| --- | --- | --- |
| `TCP_FIN_WAIT1` | 收到的 ACK 覆盖了自己的 FIN（`snd_una == write_seq`） | 置 `SEND_SHUTDOWN`，进入 `FIN_WAIT2`；若 socket 已`SOCK_DEAD` 且 `linger2 < 0` 则直接 `tcp_done()` |
| `TCP_CLOSING` | ACK 覆盖 FIN | `tcp_time_wait(sk, TCP_TIME_WAIT, 0)`，降级成 timewait 块 |
| `TCP_LAST_ACK` | ACK 覆盖 FIN | `tcp_update_metrics()` 后 `tcp_done()`，回 `CLOSED` |
| `TCP_SYN_RECV` | ACK 合法 | 初始化传输参数，进入 `ESTABLISHED` |

### Step 6 and Step 7

状态 `switch` 之后还有两步：

```c
	/* step 6: check the URG bit */
	tcp_urg(sk, skb, th);

	/* step 7: process the segment text */
	switch (sk->sk_state) {
	case TCP_CLOSE_WAIT:
	case TCP_CLOSING:
	case TCP_LAST_ACK:
		if (!before(TCP_SKB_CB(skb)->seq, tp->rcv_nxt)) {
			/* If a subflow has been reset, the packet should not
			 * continue to be processed, drop the packet.
			 */
			if (sk_is_mptcp(sk) && !mptcp_incoming_options(sk, skb))
				goto discard;
			break;
		}
		fallthrough;
	case TCP_FIN_WAIT1:
	case TCP_FIN_WAIT2:
		/* RFC 793 says to queue data in these states,
		 * RFC 1122 says we MUST send a reset.
		 * BSD 4.4 also does reset.
		 */
		if (sk->sk_shutdown & RCV_SHUTDOWN) {
			if (TCP_SKB_CB(skb)->end_seq != TCP_SKB_CB(skb)->seq &&
			    after(TCP_SKB_CB(skb)->end_seq - th->fin, tp->rcv_nxt)) {
				NET_INC_STATS(sock_net(sk), LINUX_MIB_TCPABORTONDATA);
				tcp_reset(sk, skb);
				return SKB_DROP_REASON_TCP_ABORT_ON_DATA;
			}
		}
		fallthrough;
	case TCP_ESTABLISHED:
		tcp_data_queue(sk, skb);
		queued = 1;
		break;
	}

	/* tcp_data could move socket to TIME-WAIT */
	if (sk->sk_state != TCP_CLOSE) {
		tcp_data_snd_check(sk);
		tcp_ack_snd_check(sk);
	}

	if (!queued) {
discard:
		tcp_drop_reason(sk, skb, reason);
	}
	return 0;
```

要点：

- **FIN 在 `tcp_data_queue()` 里处理**：`tcp_rcv_state_process()` 的 step 7 把数据（包含 FIN）交给 `tcp_data_queue()`；队列按序收到带 FIN 的段时就地调用 `tcp_fin()` 完成状态迁移；
- **处于 `CLOSE_WAIT` / `CLOSING` / `LAST_ACK` 时**，如果数据段是 `rcv_nxt` 之后的新数据，直接丢弃，不再接收；只有重传的旧数据才 fallthrough 到队列（用于回 ACK）；这是一种半关闭后的收敛策略；
- **`FIN_WAIT1/2` 仍可接数据**，但若本端 `RCV_SHUTDOWN` 且收到的是超出 `rcv_nxt` 的新数据，会直接 `tcp_reset()`—— RFC 793 与 RFC 1122 在这里有分歧，Linux 选择了“半关闭后不给新数据留窗口”的实现；
- 末尾的 `tcp_data_snd_check()` 与 `tcp_ack_snd_check()` 把“发送能不能继续”和“现在要不要回 ACK”接回控制回路；`tcp_data_queue()` 也可能把 socket 直接迁到 `TIME_WAIT`，所以这里要判断 `sk_state != TCP_CLOSE`。

## SYN_SENT

主动建连的状态在 `SYN_SENT`，处理函数是 `tcp_rcv_synsent_state_process()`。它有两个主分支：带 ACK 的 SYNACK（正常打开）和不带 ACK 的 SYN（同时打开）。

### Normal Open

```c
	if (th->ack) {
		/* rfc793:
		 * "If the state is SYN-SENT then
		 *    first check the ACK bit
		 *      If the ACK bit is set
		 *	  If SEG.ACK =< ISS, or SEG.ACK > SND.NXT, send
		 *        a reset (unless the RST bit is set, if so drop
		 *        the segment and return)"
		 */
		if (!after(TCP_SKB_CB(skb)->ack_seq, tp->snd_una) ||
		    after(TCP_SKB_CB(skb)->ack_seq, tp->snd_nxt)) {
			/* Previous FIN/ACK or RST/ACK might be ignored. */
			if (icsk->icsk_retransmits == 0)
				tcp_reset_xmit_timer(sk, ICSK_TIME_RETRANS,
						     TCP_TIMEOUT_MIN, false);
			SKB_DR_SET(reason, TCP_INVALID_ACK_SEQUENCE);
			goto reset_and_undo;
		}

		if (tp->rx_opt.saw_tstamp && tp->rx_opt.rcv_tsecr &&
		    !between(tp->rx_opt.rcv_tsecr, tp->retrans_stamp,
			     tcp_time_stamp_ts(tp))) {
			NET_INC_STATS(sock_net(sk),
					LINUX_MIB_PAWSACTIVEREJECTED);
			SKB_DR_SET(reason, TCP_RFC7323_PAWS);
			goto reset_and_undo;
		}

		/* Now ACK is acceptable.
		 *
		 * "If the RST bit is set
		 *    If the ACK was acceptable then signal the user "error:
		 *    connection reset", drop the segment, enter CLOSED state,
		 *    delete TCB, and return."
		 */

		if (th->rst) {
			tcp_reset(sk, skb);
consume:
			__kfree_skb(skb);
			return 0;
		}

		/* rfc793:
		 *   "fifth, if neither of the SYN or RST bits is set then
		 *    drop the segment and return."
		 *
		 *    See note below!
		 *                                        --ANK(990513)
		 */
		if (!th->syn) {
			SKB_DR_SET(reason, TCP_FLAGS);
			goto discard_and_undo;
		}
		/* rfc793:
		 *   "If the SYN bit is on ...
		 *    are acceptable then ...
		 *    (our SYN has been ACKed), change the connection
		 *    state to ESTABLISHED..."
		 */

		if (tcp_ecn_mode_any(tp))
			tcp_ecn_rcv_synack(sk, skb, th,
					   TCP_SKB_CB(skb)->ip_dsfield);

		tcp_init_wl(tp, TCP_SKB_CB(skb)->seq);
		tcp_try_undo_spurious_syn(sk);
		tcp_ack(sk, skb, FLAG_SLOWPATH);

		/* Ok.. it's good. Set up sequence numbers and
		 * move to established.
		 */
		WRITE_ONCE(tp->rcv_nxt, TCP_SKB_CB(skb)->seq + 1);
		tp->rcv_wup = TCP_SKB_CB(skb)->seq + 1;
		tp->rcv_mwnd_seq = tp->rcv_wup + tp->rcv_wnd;

		/* RFC1323: The window in SYN & SYN/ACK segments is
		 * never scaled.
		 */
		tp->snd_wnd = ntohs(th->window);

		if (!tp->rx_opt.wscale_ok) {
			tp->rx_opt.snd_wscale = tp->rx_opt.rcv_wscale = 0;
			WRITE_ONCE(tp->window_clamp,
				   min(tp->window_clamp, 65535U));
		}

		if (tp->rx_opt.saw_tstamp) {
			tp->rx_opt.tstamp_ok	   = 1;
			tp->tcp_header_len =
				sizeof(struct tcphdr) + TCPOLEN_TSTAMP_ALIGNED;
			tp->advmss	    -= TCPOLEN_TSTAMP_ALIGNED;
			tcp_store_ts_recent(tp);
		} else {
			tp->tcp_header_len = sizeof(struct tcphdr);
		}

		tcp_sync_mss(sk, icsk->icsk_pmtu_cookie);
		tcp_initialize_rcv_mss(sk);

		/* Remember, tcp_poll() does not lock socket!
		 * Change state from SYN-SENT only after copied_seq
		 * is initialized. */
		WRITE_ONCE(tp->copied_seq, tp->rcv_nxt);

		smc_check_reset_syn(tp);

		smp_mb();

		tcp_finish_connect(sk, skb);
```

顺序是 RFC 793 的原文翻版：

1. **ACK 范围**：`ack_seq` 必须落在 `(snd_una, snd_nxt]`；否则发 RST（除非包本身带 RST，带 RST 就直接丢）；
2. **时间戳回显**：开启了时间戳且对端回显了 `TSecr`，它必须落在本次 SYN 的重传时间区间内，否则按 PAWS 拒绝；
3. **RST**：ACK 合法前提下的 RST 直接调用 `tcp_reset()`（错误码是 `ECONNREFUSED`，对应 `connect()` 收到“connection refused”）；
4. **必须带 SYN**：ACK 合法但没有 SYN，不是有效的 SYNACK，直接丢弃；
5. 初始化接收序列号、对端窗口、窗口缩放、时间戳等，再调用 `tcp_finish_connect()`。

`tcp_finish_connect()` 本身很薄：

```c
void tcp_finish_connect(struct sock *sk, struct sk_buff *skb)
{
	struct tcp_sock *tp = tcp_sk(sk);
	struct inet_connection_sock *icsk = inet_csk(sk);

	tcp_ao_finish_connect(sk, skb);
	tcp_set_state(sk, TCP_ESTABLISHED);
	icsk->icsk_ack.lrcvtime = tcp_jiffies32;

	if (skb) {
		icsk->icsk_af_ops->sk_rx_dst_set(sk, skb);
		security_inet_conn_established(sk, skb);
		sk_mark_napi_id(sk, skb);
	}

	tcp_init_transfer(sk, BPF_SOCK_OPS_ACTIVE_ESTABLISHED_CB, skb);

	/* Prevent spurious tcp_cwnd_restart() on first data
	 * packet.
	 */
	tp->lsndtime = tcp_jiffies32;

	if (sock_flag(sk, SOCK_KEEPOPEN))
		tcp_reset_keepalive_timer(sk, keepalive_time_when(tp));

	if (!tp->rx_opt.snd_wscale)
		__tcp_fast_path_on(tp, tp->snd_wnd);
	else
		tp->pred_flags = 0;
}
```

它做的是“状态 + 路径绑定”：设置 `TCP_ESTABLISHED`，把收到的 skb 的 dst 缓存到 `sk_rx_dst`，记录 LSM 连接建立事件、NAPI ID 等；真正的窗口/序列号初始化在调用它之前已完成。之后 `tcp_rcv_synsent_state_process()` 还会唤醒 `sk_state_change`，让阻塞的 `connect()` 返回。

### Simultaneous Open

没有 ACK 的 SYN 代表“双方同时打开”（或连接到自己的边界情况）：

```c
	if (th->syn) {
		/* We see SYN without ACK. It is attempt of
		 * simultaneous connect with crossed SYNs.
		 * Particularly, it can be connect to self.
		 */
#ifdef CONFIG_TCP_AO
		struct tcp_ao_info *ao;

		ao = rcu_dereference_protected(tp->ao_info,
					       lockdep_sock_is_held(sk));
		if (ao) {
			WRITE_ONCE(ao->risn, th->seq);
			ao->rcv_sne = 0;
		}
#endif
		tcp_set_state(sk, TCP_SYN_RECV);

		if (tp->rx_opt.saw_tstamp) {
			tp->rx_opt.tstamp_ok = 1;
			tcp_store_ts_recent(tp);
			tp->tcp_header_len =
				sizeof(struct tcphdr) + TCPOLEN_TSTAMP_ALIGNED;
		} else {
			tp->tcp_header_len = sizeof(struct tcphdr);
		}

		WRITE_ONCE(tp->rcv_nxt, TCP_SKB_CB(skb)->seq + 1);
		WRITE_ONCE(tp->copied_seq, tp->rcv_nxt);
		tp->rcv_wup = TCP_SKB_CB(skb)->seq + 1;
		tp->rcv_mwnd_seq = tp->rcv_wup + tp->rcv_wnd;

		/* RFC1323: The window in SYN & SYN/ACK segments is
		 * never scaled.
		 */
		tp->snd_wnd    = ntohs(th->window);
		tp->snd_wl1    = TCP_SKB_CB(skb)->seq;
		tp->max_window = tp->snd_wnd;

		tcp_ecn_rcv_syn(sk, th, skb);

		tcp_mtup_init(sk);
		tcp_sync_mss(sk, icsk->icsk_pmtu_cookie);
		tcp_initialize_rcv_mss(sk);

		tcp_send_synack(sk);
```

状态从 `SYN_SENT` 直接置 `TCP_SYN_RECV`，把对方的 SYN 序列号记为 `rcv_nxt`，然后复用发送队列里原先那个 SYN skb，改成带 ACK 的 SYNACK 发回去。等收到对方的 ACK（把状态从 `SYN_RECV` 推到 `ESTABLISHED`）后，连接建立。这条路径平时少走，但 `connect()` 连到自己、或两端几乎同时对连时就会命中；它也是为什么状态枚举里 `SYN_SENT` 与 `SYN_RECV` 之间的迁移不是单向的。

## Incoming Validation

`tcp_validate_incoming()` 是慢路径的守门员，按 RFC 793 的“SEGMENT ARRIVES”顺序做四步检查（第 3 步安全/优先级被忽略）：

```c
static bool tcp_validate_incoming(struct sock *sk, struct sk_buff *skb,
				  const struct tcphdr *th, int syn_inerr)
{
	struct tcp_sock *tp = tcp_sk(sk);
	bool accecn_reflector = false;
	SKB_DR(reason);

	/* RFC1323: H1. Apply PAWS check first. */
	if (!tcp_fast_parse_options(sock_net(sk), skb, th, tp) ||
	    !tp->rx_opt.saw_tstamp ||
	    tcp_paws_check(&tp->rx_opt, TCP_PAWS_WINDOW))
		goto step1;

	reason = tcp_disordered_ack_check(sk, skb);
	if (!reason)
		goto step1;
	/* Reset is accepted even if it did not pass PAWS. */
	if (th->rst)
		goto step1;
	if (unlikely(th->syn))
		goto syn_challenge;

	/* Old ACK are common, increment PAWS_OLD_ACK
	 * and do not send a dupack.
	 */
	if (reason == SKB_DROP_REASON_TCP_RFC7323_PAWS_ACK) {
		NET_INC_STATS(sock_net(sk), LINUX_MIB_PAWS_OLD_ACK);
		goto discard;
	}
	NET_INC_STATS(sock_net(sk), LINUX_MIB_PAWSESTABREJECTED);
	if (!tcp_oow_rate_limited(sock_net(sk), skb,
				  LINUX_MIB_TCPACKSKIPPEDPAWS,
				  &tp->last_oow_ack_time))
		tcp_send_dupack(sk, skb);
	goto discard;

step1:
	/* Step 1: check sequence number */
	reason = tcp_sequence(sk, TCP_SKB_CB(skb)->seq,
			      TCP_SKB_CB(skb)->end_seq, th);
	if (reason) {
		/* RFC793, page 37: "In all states except SYN-SENT, all reset
		 * (RST) segments are validated by checking their SEQ-fields."
		 * And page 69: "If an incoming segment is not acceptable,
		 * an acknowledgment should be sent in reply (unless the RST
		 * bit is set, if so drop the segment and return)".
		 */
		if (!th->rst) {
			if (th->syn)
				goto syn_challenge;

			if (reason == SKB_DROP_REASON_TCP_INVALID_SEQUENCE ||
			    reason == SKB_DROP_REASON_TCP_INVALID_END_SEQUENCE)
				NET_INC_STATS(sock_net(sk),
					      LINUX_MIB_BEYOND_WINDOW);
			if (!tcp_oow_rate_limited(sock_net(sk), skb,
						  LINUX_MIB_TCPACKSKIPPEDSEQ,
						  &tp->last_oow_ack_time))
				tcp_send_dupack(sk, skb);
		} else if (tcp_reset_check(sk, skb)) {
			goto reset;
		}
		goto discard;
	}

	/* Step 2: check RST bit */
	if (th->rst) {
		/* RFC 5961 3.2 (extend to match against (RCV.NXT - 1) after a
		 * FIN and SACK too if available):
		 * If seq num matches RCV.NXT or (RCV.NXT - 1) after a FIN, or
		 * the right-most SACK block,
		 * then
		 *     RESET the connection
		 * else
		 *     Send a challenge ACK
		 */
		if (TCP_SKB_CB(skb)->seq == tp->rcv_nxt ||
		    tcp_reset_check(sk, skb))
			goto reset;

		if (tcp_is_sack(tp) && tp->rx_opt.num_sacks > 0) {
			struct tcp_sack_block *sp = &tp->selective_acks[0];
			int max_sack = sp[0].end_seq;
			int this_sack;

			for (this_sack = 1; this_sack < tp->rx_opt.num_sacks;
			     ++this_sack) {
				max_sack = after(sp[this_sack].end_seq,
						 max_sack) ?
					sp[this_sack].end_seq : max_sack;
			}

			if (TCP_SKB_CB(skb)->seq == max_sack)
				goto reset;
		}

		/* Disable TFO if RST is out-of-order
		 * and no data has been received
		 * for current active TFO socket
		 */
		if (tp->syn_fastopen && !tp->data_segs_in &&
		    sk->sk_state == TCP_ESTABLISHED)
			tcp_fastopen_active_disable(sk);
		tcp_send_challenge_ack(sk, false);
		SKB_DR_SET(reason, TCP_RESET);
		goto discard;
	}

	/* step 3: check security and precedence [ignored] */

	/* step 4: Check for a SYN
	 * RFC 5961 4.2 : Send a challenge ack
	 */
	if (th->syn) {
		if (tcp_ecn_mode_accecn(tp)) {
			accecn_reflector = true;
			tp->syn_ect_rcv = TCP_SKB_CB(skb)->ip_dsfield &
					  INET_ECN_MASK;
			if (tp->rx_opt.accecn &&
			    tp->saw_accecn_opt < TCP_ACCECN_OPT_COUNTER_SEEN) {
				u8 saw_opt = tcp_accecn_option_init(skb, tp->rx_opt.accecn);

				tcp_accecn_saw_opt_fail_recv(tp, saw_opt);
				tcp_accecn_opt_demand_min(sk, 1);
			}
		}
		if (sk->sk_state == TCP_SYN_RECV && sk->sk_socket && th->ack &&
		    TCP_SKB_CB(skb)->seq + 1 == TCP_SKB_CB(skb)->end_seq &&
		    TCP_SKB_CB(skb)->seq + 1 == tp->rcv_nxt &&
		    TCP_SKB_CB(skb)->ack_seq == tp->snd_nxt)
			goto pass;
syn_challenge:
		if (syn_inerr)
			TCP_INC_STATS(sock_net(sk), TCP_MIB_INERRS);
		NET_INC_STATS(sock_net(sk), LINUX_MIB_TCPSYNCHALLENGE);
		tcp_send_challenge_ack(sk, accecn_reflector);
		SKB_DR_SET(reason, TCP_INVALID_SYN);
		goto discard;
	}

pass:
	bpf_skops_parse_hdr(sk, skb);

	return true;

discard:
	tcp_drop_reason(sk, skb, reason);
	return false;

reset:
	tcp_reset(sk, skb);
	__kfree_skb(skb);
	return false;
}
```

加上前面对 PAWS 的预检查，`tcp_validate_incoming()` 形成四道过滤：

| 检查 | 依据 | 不过怎么办 |
| --- | --- | --- |
| PAWS | 时间戳旧于 `ts_recent` 且超出 `TCP_PAWS_WINDOW` | 旧 ACK 计入计数；普通段回 dup ACK 并丢弃；RST 不受 PAWS 限制（仍接受） |
| 序号 | 段序号是否与接收窗口有交集 | 窗口外不进入状态机；非 RST 回 dup ACK，限速；ACK 空包回 dup ACK 也在此列 |
| RST | `seq == rcv_nxt`，或 `tcp_reset_check()` 认可的边界（FIN 后 `rcv_nxt - 1`、最右 SACK 边界） | 不认可则回 challenge ACK 并丢弃，避免攻击者盲发 RST 拆连接 |
| SYN | 已同步状态收到 SYN | 回 challenge ACK 并丢弃（RFC 5961 4.2） |

`tcp_send_challenge_ack()` 不是无限回的：它受 `challenge_timestamp` / `sysctl_tcp_challenge_ack_limit` 的速率限制（在 `tcp_send_challenge_ack()` 内部判断），防止被利用来放大反射流量。`tcp_reset_check()` 则允许几个“边界位置”的 RST：FIN 之后的 `rcv_nxt - 1`、SACK 最右块边界等，因为这些位置是重传 FIN 或 SACK 块末尾可能对应的序列号。

还有一个细节：`tcp_validate_incoming()` 对 RST 先做序号检查，再做“RST 位检查”。所以**一个不在接收窗口内的 RST 即使带正确四元组，也不会直接重置连接**；它会走 `tcp_reset_check()` 的边界判断，仍不通过则回 challenge ACK。这就是现代内核对“盲打 RST”的防护。

## FIN and Closing Transitions

FIN 的状态迁移不在 `tcp_rcv_state_process()` 的 switch 里，而是在 `tcp_fin()`：

```c
void tcp_fin(struct sock *sk)
{
	struct tcp_sock *tp = tcp_sk(sk);

	inet_csk_schedule_ack(sk);

	WRITE_ONCE(sk->sk_shutdown, sk->sk_shutdown | RCV_SHUTDOWN);
	sock_set_flag(sk, SOCK_DONE);

	switch (sk->sk_state) {
	case TCP_SYN_RECV:
	case TCP_ESTABLISHED:
		/* Move to CLOSE_WAIT */
		tcp_set_state(sk, TCP_CLOSE_WAIT);
		inet_csk_enter_pingpong_mode(sk);
		break;

	case TCP_CLOSE_WAIT:
	case TCP_CLOSING:
		/* Received a retransmission of the FIN, do
		 * nothing.
		 */
		break;
	case TCP_LAST_ACK:
		/* RFC793: Remain in the LAST-ACK state. */
		break;

	case TCP_FIN_WAIT1:
		/* This case occurs when a simultaneous close
		 * happens, we must ack the received FIN and
		 * enter the CLOSING state.
		 */
		tcp_send_ack(sk);
		tcp_set_state(sk, TCP_CLOSING);
		break;
	case TCP_FIN_WAIT2:
		/* Received a FIN -- send ACK and enter TIME_WAIT. */
		tcp_send_ack(sk);
		tcp_time_wait(sk, TCP_TIME_WAIT, 0);
		break;
	default:
		/* Only TCP_LISTEN and TCP_CLOSE are left, in these
		 * cases we should never reach this piece of code.
		 */
		pr_err("%s: Impossible, sk->sk_state=%d\n",
		       __func__, sk->sk_state);
		break;
	}

	/* It _is_ possible, that we have something out-of-order _after_ FIN.
	 * Probably, we should reset in this case. For now drop them.
	 */
	skb_rbtree_purge(&tp->out_of_order_queue);
	if (tcp_is_sack(tp))
		tcp_sack_reset(&tp->rx_opt);

	if (!sock_flag(sk, SOCK_DEAD)) {
		sk->sk_state_change(sk);

		/* Do not send POLL_HUP for half duplex close. */
		if (sk->sk_shutdown == SHUTDOWN_MASK ||
		    sk->sk_state == TCP_CLOSE)
			sk_wake_async(sk, SOCK_WAKE_WAITD, POLL_HUP);
		else
			sk_wake_async(sk, SOCK_WAKE_WAITD, POLL_IN);
	}
}
```

把这张 `switch` 和关闭路径放在一起看：

| 收 FIN 时状态 | 下一个状态 | 关键动作 |
| --- | --- | --- |
| `SYN_RECV` / `ESTABLISHED` | `CLOSE_WAIT` | 被动方关闭起点；设置 `RCV_SHUTDOWN`、`SOCK_DONE` |
| `FIN_WAIT1` | `CLOSING` | 双方同时关闭；立即回 ACK，等对端 ACK 自己的 FIN |
| `FIN_WAIT2` | `TIME_WAIT`（轻量块） | 回 ACK，调用 `tcp_time_wait()` 把 `tcp_sock` 降级 |
| `CLOSE_WAIT` / `CLOSING` | 不变 | 重复 FIN，直接忽略 |
| `LAST_ACK` | 不变 | 等自己 FIN 的 ACK |

另外，`tcp_fin()` 会：

- 把 `sk_shutdown` 置 `RCV_SHUTDOWN`，表示“本端不能再收数据”；
- 清理乱序队列 `out_of_order_queue`：FIN 之后不应再有合法乱序数据；
- 清空 SACK 状态；
- 唤醒等待者：全关闭时发 `POLL_HUP`，半关闭时发 `POLL_IN`（告诉应用“还有可读数据/对端已关写端”）。

这也解释了为什么应用读到 EOF 后 `recv()` 返回 0：FIN 已经随按序数据入队并被 `tcp_fin()` 标记 `SOCK_DONE`，`tcp_recvmsg_locked()` 读到 FIN 时处理完队列就返回 0。

### Close State Table

主动关闭与被动关闭在 `close()` 时的起点，由 `tcp_close_state()` 查表决定：

```c
static const unsigned char new_state[16] = {
  /* current state:        new state:      action:	*/
  [0 /* (Invalid) */]	= TCP_CLOSE,
  [TCP_ESTABLISHED]	= TCP_FIN_WAIT1 | TCP_ACTION_FIN,
  [TCP_SYN_SENT]	= TCP_CLOSE,
  [TCP_SYN_RECV]	= TCP_FIN_WAIT1 | TCP_ACTION_FIN,
  [TCP_FIN_WAIT1]	= TCP_FIN_WAIT1,
  [TCP_FIN_WAIT2]	= TCP_FIN_WAIT2,
  [TCP_TIME_WAIT]	= TCP_CLOSE,
  [TCP_CLOSE]		= TCP_CLOSE,
  [TCP_CLOSE_WAIT]	= TCP_LAST_ACK  | TCP_ACTION_FIN,
  [TCP_LAST_ACK]	= TCP_LAST_ACK,
  [TCP_LISTEN]		= TCP_CLOSE,
  [TCP_CLOSING]		= TCP_CLOSING,
  [TCP_NEW_SYN_RECV]	= TCP_CLOSE,	/* should not happen ! */
};

static int tcp_close_state(struct sock *sk)
{
	int next = (int)new_state[sk->sk_state];
	int ns = next & TCP_STATE_MASK;

	tcp_set_state(sk, ns);

	return next & TCP_ACTION_FIN;
}
```

几个非显然项：

- `TCP_SYN_RECV → FIN_WAIT1 | FIN`：握手还没完成应用就 `close()`，内核仍进入主动关闭并尝试发 FIN；代码注释也承认这会让 RFC 状态与 Linux 状态短暂错位；
- `TCP_SYN_SENT → CLOSE`：`connect()` 还没完成就关闭，直接取消，不再发送 FIN；
- `TCP_CLOSE_WAIT → LAST_ACK | FIN`：被动方应用调用 `close()` 时才发自己的 FIN；
- `TCP_FIN_WAIT1/FIN_WAIT2/CLOSING/LAST_ACK` 保持不变：已发过 FIN 的关闭中途再次 `close()` 不重复发。

关闭路径的完整对象处理（未读数据 RST、`SO_LINGER`、孤儿、`FIN_WAIT2` 降级）放在 [TCP 数据面](/docs/CS/OS/Linux/net/TCP/TCP.md) 的 Close 一章，这里只保留状态机视角。

<div style="text-align: center;">

![TCP 关闭路径](../../img/linux-net-tcp-close.svg)

</div>

<p style="text-align: center;">图 2. 关闭路径：主动关闭经过 FIN_WAIT1 / FIN_WAIT2（或 CLOSING）到 TIME_WAIT，被动关闭经过 CLOSE_WAIT / LAST_ACK；close() 的 RST 捷径、FIN_WAIT2 降级与孤儿在底部。</p>

## TIME_WAIT

`TIME_WAIT` 不走 `tcp_rcv_state_process()`，由 `tcp_v4_rcv()` 的 `do_time_wait` 标签单独处理。它拿到的对象是 `inet_timewait_sock`，只有最小状态：

- `tw_rcv_nxt`、`tw_snd_nxt`、`tw_rcv_wnd`：用于判断新段是否落在窗口内、回 ACK 时填什么序号/窗口；
- `tw_substate`：取值为 `TCP_TIME_WAIT` 或 `TCP_FIN_WAIT2`，说明这个轻量块是在“真 TIME_WAIT”还是“已 close 的 FIN_WAIT2”；
- `tw_entry_stamp`、`tw_ts_recent_stamp`：配合 PAWS 与 `tcp_tw_reuse_delay` 判断时间。

`tcp_timewait_state_process()` 的返回值是 `enum tcp_tw_status`：

```c
enum tcp_tw_status {
	TCP_TW_SUCCESS = 0,
	TCP_TW_RST = 1,
	TCP_TW_ACK = 2,
	TCP_TW_SYN = 3,
	TCP_TW_ACK_OOW = 4
};
```

各自含义：

- `TCP_TW_SUCCESS`：已消费（丢弃或无需回应）；
- `TCP_TW_RST`：回 RST（例如 FIN_WAIT2 轻量块收到新数据）；
- `TCP_TW_ACK` / `TCP_TW_ACK_OOW`：回 ACK（重复 FIN、窗口外段等）；
- `TCP_TW_SYN`：收到一个“可以作为新连接”的 SYN；`tcp_v4_rcv()` 会把 skb 恢复控制块、重新 `inet_lookup_listener()`，找到 listener 后 `inet_twsk_deschedule_put()` 取消旧 TIME_WAIT 并把包交给 listener。

`TCP_TW_SYN` 的触发条件在代码里写得很清楚：SYN、不带 RST/ACK、PAWS 不拒绝，并且序列号大于 `rcv_nxt` 或时间戳比 `tw_ts_recent` 新：

```c
	if (th->syn && !th->rst && !th->ack && !paws_reject &&
	    (after(TCP_SKB_CB(skb)->seq, rcv_nxt) ||
	     (tmp_opt.saw_tstamp &&
	      (s32)(READ_ONCE(tcptw->tw_ts_recent) - tmp_opt.rcv_tsval) < 0))) {
		u32 isn = tcptw->tw_snd_nxt + 65535 + 2;
		if (isn == 0)
			isn++;
		*tw_isn = isn;
		return TCP_TW_SYN;
	}
```

这解释了关于 TIME_WAIT 的两个常见结论：

- **TIME_WAIT 不会无条件挡住新连接**：如果新 SYN 的序列号/时间戳足够新，内核允许复用四元组，并让新 SYN 在 listener 上重新走握手；
- **RST 的 “TIME_WAIT assassination”**：在 `TCP_TIME_WAIT` 真状态下，如果收到窗口内、序列号正确的 RST，且 `sysctl_tcp_rfc1337` 为 0，TIME_WAIT 块会被直接销毁。这是 RFC 1337 讨论的经典攻击面，生产环境若担心可开启 `tcp_rfc1337` 拒绝这类 RST。

`FIN_WAIT2` 作为 `tw_substate` 时行为又略有不同：它不允许按 TIME_WAIT 规则接受新 SYN，收到新数据或带 FIN 但序列不匹配的段会回 RST（除非正好是期望的 FIN，收到后转成真正的 TIME_WAIT 并把计时重置为 60 秒）。这也是 `tcp_twsk_unique()` 里遇到 `tw_substate == TCP_FIN_WAIT2` 就把 `reuse` 清零的原因。

## Observability

状态机的观测分三层：

```bash
# 1. 连接当前状态分布
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c
ss -tan state established
ss -tan state time-wait | wc -l

# 2. 状态变化事件（需要 root / tracefs）
cat /sys/kernel/debug/tracing/events/sock/inet_sock_set_state/format
# 典型 tracepoint 字段：oldstate, newstate, sport, dport, saddr, daddr, skaddr

# 3. 协议计数：建连、重置、关闭异常
nstat -az | grep -E '^Tcp(CurrEstab|ActiveOpens|PassiveOpens|EstabResets|AttemptFails|OutRsts|InErrs)'
```

读这些数据时的几个对应关系：

- `ss` 的 `State` 列来自 `sk_state`；`SYN-RECV` 既可能是完整 child 在 `TCP_SYN_RECV`，也可能对应半连接展示，不能只看这一列就断定一定分配了 `tcp_sock`；
- `TcpExtListenOverflows` / `TcpExtListenDrops` 与 `LISTEN` 分支、半连接/全连接队列有关，不是 `tcp_rcv_state_process()` 的状态迁移错误；
- `TcpOutRsts` 包含 `tcp_v4_send_reset()` 与状态机非法分支打出的 RST；如果它涨而 `TcpInErrs` 不涨，优先查状态机拒绝路径（无效 ACK、半关闭后新数据等）；
- `inet_sock_set_state` 的 `oldstate/newstate` 能与 `ss` 现状对上，但它是 per-event 的，线上应配合过滤（端口/地址）或 BPF 聚合，不要直接全量打日志；
- `tcp_set_state()` 里对 `TCP_MIB_CURRESTAB` 的增减只覆盖 ESTABLISHED / CLOSE_WAIT 两个入口，Fast Open 从 `SYN_RECV` 直接进 `CLOSE_WAIT` 时也有补计；看 `CurrEstab` 异常时别只按“进入 ESTABLISHED +1”推。

排查“状态卡住”时，按状态对号入座最快：

| 卡在 | 先看什么 | 常见原因 |
| --- | --- | --- |
| `SYN_SENT` | 抓包是否收到 SYNACK；`TcpAttemptFails`、`TcpExtTCPSynRetrans` | 路由/防火墙丢弃、SYN 队列满、对端未监听回 RST（会立刻结束） |
| `SYN_RECV` | 半连接队列、`TcpExtTCPReqQFullDrop`、是否 SYN cookie | 第三个 ACK 丢失/被中间盒丢、SYNACK 重传耗尽、队列满 |
| `CLOSE_WAIT` | 对端已发 FIN，本端应用是否调用 `close()`；`ss -tanp` 看属主进程 | 应用忘记关闭连接；被动方关闭动作缺失 |
| `FIN_WAIT1` | 本端 FIN 是否被 ACK、是否有重传 FIN；抓包看对端 ACK | 对端不确认、路径丢包、FIN 被丢弃 |
| `FIN_WAIT2` | 对端是否发 FIN；本端是否已降级成 timewait（`ss -tan` 可能仍显示） | 半关闭后对端一直不发 FIN；被 orphan/内存清理前会挂着 |
| `TIME_WAIT` | 本地端口分布、主动关闭方、`tcp_tw_reuse` 与 `tcp_tw_reuse_delay` | 短连接频繁主动关闭，属于正常正确性成本；端口/四元组复用策略要评估 |

最后一点：状态的“合法性”不是全部靠 `switch` 保证的。大量边界由 `tcp_validate_incoming()`（PAWS/序号/RST/SYN）与 `tcp_check_req()`（握手第三包）把关；读状态机时把这几个辅助函数一起看，才不会误以为“只要进了 `tcp_rcv_state_process()` 就会按 RFC 图走”。

## Links

- [TCP 选项协商](/docs/CS/OS/Linux/net/TCP/Options.md)
- [TCP 目录枢纽](/docs/CS/OS/Linux/net/TCP/README.md)
- [TCP 查找与哈希表](/docs/CS/OS/Linux/net/TCP/Lookup.md)
- [TCP 建连](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)
- [TCP 数据面](/docs/CS/OS/Linux/net/TCP/TCP.md)
- [TCP 重传](/docs/CS/OS/Linux/net/TCP/Retransmission.md)
- [socket](/docs/CS/OS/Linux/net/socket.md)

## References

- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html)
- [RFC 5961: Improving TCP's Robustness to Blind In-Window Attacks](https://www.rfc-editor.org/rfc/rfc5961.html)
- [RFC 1337: TIME-WAIT Assassination Hazards in TCP](https://www.rfc-editor.org/rfc/rfc1337.html)
- [Linux kernel networking documentation](https://docs.kernel.org/networking/index.html)
- [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
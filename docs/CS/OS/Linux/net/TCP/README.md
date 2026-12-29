## Introduction

版本基线 **v7.2.7**。

本目录收 Linux 内核里 **TCP 协议的实现笔记**，按一条连接从生到死的时间线组织。读之前先记住一个总纲：TCP 不是“把数据交给 IP 发出去”那么简单，它是一套**由 ACK、接收进度和定时器共同驱动的闭环控制器**——每一次发送都不是孤立的动作，而是在四本账（数据、窗口、时间、内存）和五类事件（写、收 ACK、收数据、定时器到点、读）之间反复算额度。

`net/` 下其他笔记讲的是“一个包怎么穿过去”（路由、邻居、qdisc、NAPI），是一次性的转发动作；TCP 关心的是另一件事——**在一条会丢包、会乱序、会拥塞的链路上，怎么让字节流既不丢也不乱，同时不吃垮网络**。前者是逐包处理，后者是跨多个 RTT 的持续控制。

两个先厘清的分工：

- `docs/CS/CN/TCP/` 讲**协议本身**：报文格式、状态机、为什么三次握手、拥塞控制的概念；
- 本目录讲**Linux 怎么把它实现出来**：哪个函数发 SYN、重传计时器挂在哪个字段、拥塞算法怎么注册、内存怎么记账。

本页先用两张图建立全局：图 1 看连接生命周期与三种控制块，图 2 看收发控制回路。之后按问题进入各子页，不必从头顺序读完。

## Mental Model: Four Ledgers and One Event Loop

一条 TCP 连接的内部状态，可以收拢成四本账。后面所有子页，本质都是在回答“哪本账、在哪个事件里、被谁修改”。

| 账本 | 关键字段 / 结构 | 回答的问题 | 深入 |
| --- | --- | --- | --- |
| 数据账 | `snd_una`、`snd_nxt`、`rcv_nxt`、`copied_seq`；`sk_write_queue`、`tcp_rtx_queue`、`sk_receive_queue`、`out_of_order_queue` | 哪些字节已发、已确认、待读？哪些包在飞、哪些乱序？ | [TCP](/docs/CS/OS/Linux/net/TCP/TCP.md) |
| 窗口账 | `snd_cwnd`、`snd_ssthresh`、`snd_wnd`、`rcv_wnd`、`window_clamp` | 此刻还能发多少？对端还能收多少？ | [Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md)、[Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md) |
| 时间账 | `srtt_us`、`rttvar_us`、`icsk_rto`、`icsk_backoff`、`icsk_pending` | 多久算丢？什么时候该等、什么时候该探？ | [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md) |
| 内存账 | `sk_wmem_queued`、`sk_rmem_alloc`、`sk_forward_alloc`、`tcp_mem`、memcg | 数据装不装得下？是发送缓冲还是接收缓冲见底？ | [Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md) |

真正驱动这四本账的，是五类事件：

1. **应用 `send()`**：把数据装进待发队列，尝试推一轮包；
2. **对端 ACK 到达**：推进 `snd_una`，释放已确认的包，更新 RTT 与拥塞窗口，再推下一轮；
3. **对端数据到达**：按序放入接收队列，乱序挂到红黑树；决定何时回 ACK；
4. **定时器到点**：按 `icsk_pending` 判断是 RTO、TLP、RACK 重排超时、零窗口探测还是延迟 ACK；
5. **应用 `recv()`**：把数据拷给用户态，推 `copied_seq`，按需补窗口更新 ACK。

所以看 TCP 代码，不要只盯着“发送函数”或“接收函数”——要盯**每个事件结束时，改了哪本账、下一次唤醒从哪里来**。

## Lifecycle: States Are Labels, Objects Are Replaced

<div style="text-align: center;">

![TCP 连接生命周期与对象替换](../../img/linux-net-tcp-lifecycle.svg)

</div>

<p style="text-align: center;">图 1. TCP 连接的一生：上半部分是 TCP 状态迁移，中间是握手期、数据期、收尾期三种内核控制块的替换关系，下半部分是十类子页的阅读地图。</p>

理解这张图的关键：**`sk_state` 只是标签，真正决定资源开销与代码路径的是当前由哪种控制块承载连接**。

| 阶段 | 主要对象 | 放在哪里 | 发生了什么 |
| --- | --- | --- | --- |
| 握手期 | `request_sock`（`inet_request_sock`） | 挂在 listener 的 `icsk_accept_queue`；同时进 `ehash`，以 `TCP_NEW_SYN_RECV` 被查到 | 收 SYN、回 SYNACK、等待最后一个 ACK；没有 fd，也没有读写队列 |
| 数据期 | `tcp_sock`（内嵌 `inet_connection_sock`、`inet_sock`、`sock`） | `accept()` 返回后由 fd 指向；在 `ehash` 中按四元组命中 | 携带序列号、窗口、定时器、队列，所有收发都在它上面完成 |
| 收尾期 | `inet_timewait_sock` / `tcp_timewait_sock` | 在 `ehash` 中继续按四元组命中；由 per-net 的 `tcp_death_row` 管理超时回收 | 保留最小序列号与窗口信息，用来处理迟到的 FIN、重传 ACK 或回 RST |

### Handshake: Two Queues and One Hash Dance

三次握手在教科书上是三个箭头，在内核里是**两端各走一条跨系统调用的路径，中间夹着一个临时对象**：

- **客户端**从 `connect()` 进入 `tcp_v4_connect()`。第一件事不是发 SYN，而是由 `inet_hash_connect()` 在 `ip_local_port_range` 里挑本地端口并做哈希注册；随后 `tcp_connect()` 构造 SYN、初始化重传计时器、把状态置为 `TCP_SYN_SENT`。
- **服务端**监听 socket 收到 SYN 后走 `tcp_conn_request()`。它**不创建完整 socket**，而是分配一个轻量的 `request_sock`，放进 listener 的半连接队列（`icsk_accept_queue` 的 SYN 表），回 SYNACK，并由 `tcp_rtx_synack()` 负责 SYNACK 超时重传——因为此时还没有完整 `tcp_sock` 可用。
- 第三个 ACK 到达时，`tcp_v4_rcv()` 按四元组查到的是半连接对象（状态 `TCP_NEW_SYN_RECV`），它取出 `req` 和 `req->rsk_listener`，交给 `tcp_check_req()`；后者创建完整的 `sock`，再由 `inet_csk_complete_hashdance()` 完成从半连接表到全连接队列的“哈希接力”。`accept()` 最终取到的就是这个已建好的完整 socket。

两个队列的长度决定了服务端的抗压能力：`tcp_max_syn_backlog` 约束半连接规模，listen backlog（`sk_max_ack_backlog`）约束全连接队列；`tcp_syncookies` 是在半连接队列被打满时**完全不分配 `request_sock`** 的兜底方案。细节与源码路径见 [Connection_Setup](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)。

一个容易忽略的实现点：半连接对象也会被插入 `ehash`，状态是 `TCP_NEW_SYN_RECV`。这不是 RFC 状态机里的正式状态，而是 Linux 为了**让第三个 ACK 能在 O(1) 哈希查找里直接命中临时对象**而设的伪状态。`tcp_v4_rcv()` 看到这个状态后，会先转回 listener 上下文，再做 `tcp_check_req()`，这正是“哈希接力”的名字来源。

### Established: One `tcp_sock`, Several Queues

进入 `TCP_ESTABLISHED` 后，所有读写都落到 `tcp_sock` 上。它的队列分工是：

- `sk_write_queue`：**待发**数据；应用写进来但还没交给 `tcp_transmit_skb()` 的 skb 挂在这里；
- `tcp_rtx_queue`：**已发待确认**数据，按序列号组织的红黑树；`tcp_event_new_data_sent()` 会把 skb 从 `sk_write_queue` 移进来，ACK 推进后由 `tcp_clean_rtx_queue()` 释放；
- `sk_receive_queue`：**已按序到达**、等待应用 `read()` 的数据；
- `out_of_order_queue`：**乱序到达**的数据，按序列号挂红黑树，等前面的缺口补齐后再搬进接收队列。

### Close: FIN_WAIT2 Can Also Become a Timewait Block

主动关闭方发 FIN 后进入 `FIN_WAIT1`，收到对端 ACK 后进入 `FIN_WAIT2`；再收到对端 FIN 就进入 `TIME_WAIT`。被动关闭方收到 FIN 进 `CLOSE_WAIT`，应用 `close()` 发 FIN 后进 `LAST_ACK`，收到 ACK 回到 `CLOSED`。

`TIME_WAIT` 在 Linux 上不是“等两个动态 MSL”，而是固定的 `TCP_TIMEWAIT_LEN`（约 60 秒）。它存在两个理由：

1. 让主动关闭方最后一个 ACK 若丢失，还能响应对端重传的 FIN；
2. 让本次连接的残留报文在网络中消散，避免同样四元组的新连接收到旧包。时间戳（PAWS）能进一步挡掉旧包，但内核仍保留这个状态。

还有一个不常被提到的优化：应用 `close()` 后，如果连接正处于 `FIN_WAIT2`，且 `tcp_fin_time()` 不大于 `TCP_TIMEWAIT_LEN`，内核会调用 `tcp_time_wait(sk, TCP_FIN_WAIT2, tmo)`，把完整 `tcp_sock` 降级成轻量的 `tcp_timewait_sock`，用 `tw_substate = TCP_FIN_WAIT2` 继续等最后的 FIN。收到 FIN 后它把 `tw_substate` 改成 `TCP_TIME_WAIT`，重新按 60 秒计时，并回 ACK。也就是说，**FIN_WAIT2 和 TIME_WAIT 共用同一种轻量控制块**，只是子状态不同。

这也是为什么线上看到大量 `TIME_WAIT` 不要第一反应当成“泄漏”：短连接场景下它是正确性成本。更该关注的是连接复用、端口范围、主动关闭方是不是业务本身，以及是否把 `tcp_fin_timeout` 调得过短导致对端半关闭连接被过早清理。v7.2.7 已经没有 `tcp_tw_recycle` 这类旧开关。

## Demux and Dispatch: Two Questions Before the State Machine

在“四本账 + 五类事件”之前，收包路径还有两个更前置的问题，分别由 [Lookup](/docs/CS/OS/Linux/net/TCP/Lookup.md) 和 [State](/docs/CS/OS/Linux/net/TCP/State.md) 回答：

1. **这个包归谁？** `tcp_v4_rcv()` 先按四元组查 `ehash`；未命中再查 `lhash2` 找监听者。`ehash` 里不只有 `tcp_sock`，还可能放着 `inet_timewait_sock`（`TCP_TIME_WAIT`）与 `request_sock`（`TCP_NEW_SYN_RECV`）。三类对象的查找键相同，释放方式与后续处理完全不同。
2. **拿到对象后走哪条路？** 状态不是只存在一个 `switch` 里：`ESTABLISHED` 进头部预测快慢路径，`TIME_WAIT` 走轻量状态函数，`NEW_SYN_RECV` 回到 listener 再 `tcp_check_req()` 建 child，`LISTEN` 收 SYN 建半连接，其余状态统一进 `tcp_rcv_state_process()`。

| 问题 | 核心表 / 入口 | 最容易混淆的点 |
| --- | --- | --- |
| 四元组分流 | `ehash` + `lhash2` | `refcounted` 布尔值：ehash 命中带引用，listener 命中是 RCU 借用 |
| 监听者选择 | 精确地址桶 → `INADDR_ANY` 桶 → `compute_score()` | 同分先到先得；`SO_REUSEPORT` 在胜出候选上再按 flow hash 选组员 |
| 源端口选择 | `bhash` / `bhash2` → `__inet_hash_connect()` | 端口扫描按奇偶两轮、随机步长；`tcp_tw_reuse` 只在 `tcp_twsk_unique()` 条件满足时复用 |
| 状态推进 | `tcp_v4_do_rcv()` → `tcp_rcv_established()` / `tcp_rcv_state_process()` | 服务端第三 ACK 由 `NEW_SYN_RECV` 命中 request_sock，再创建 child 走 `SYN_RECV → ESTABLISHED` |
| 异常入包 | `tcp_validate_incoming()` | PAWS 先于序号；RST 必须落在 `rcv_nxt` 或 `tcp_reset_check()` 认可的边界，否则只回 challenge ACK |

这两页是读后面收发与关闭的前置：不知道 `sk` 是哪种对象、不知道当前状态由谁推进，就容易把 `TIME_WAIT` 的轻量块当成 `tcp_sock`，或把 `SYN_RECV` 的收尾误归到 listener 自己。

## Data Path: Send and Receive Are Two Producer-Consumer Loops

<div style="text-align: center;">

![TCP 控制回路](../../img/linux-net-tcp-control-loop.svg)

</div>

<p style="text-align: center;">图 2. TCP 的控制回路：左侧是发送端的写入、出队、记账与 ACK 处理；右侧是接收端的分流、快慢路径与交付；下方是共享定时器和决定额度的四本账。</p>

### Send Side: Every ACK Restarts the Calculation

1. **写入**：`tcp_sendmsg_locked()` 把用户数据装进 skb（数据通常落在页片段里，避免整块复制），挂到 `sk_write_queue`，然后尝试 `tcp_push()`。如果 `sk_wmem_queued` 撞到 `SO_SNDBUF` 或全局内存水位，进程会在 `sk_stream_wait_memory()` 上睡眠，等 ACK 释放空间后再被唤醒。
2. **出队发送**：`tcp_write_xmit()` 在一个循环里反复问四个问题：
   - 还能发多少：`tcp_cwnd_test()` 按 `snd_cwnd` 算额度；
   - 对端能收多少：`tcp_snd_wnd_test()` 用 `tcp_wnd_end(tp)` 检查序列号是否越过对端窗口；
   - 一次发多大：Nagle 判断与 TSO 分段，`tso_fragment()` 或 `tcp_grow_skb()` 调整 skb；
   - 设备此刻收不收：`tcp_small_queue_check()` 检查 qdisc 队列是否过载。
3. **记账与搬家**：`tcp_transmit_skb()` 发出后，`tcp_event_new_data_sent()` 推进 `snd_nxt`、增加 `packets_out`，把 skb 从 `sk_write_queue` 移到 `tcp_rtx_queue`。如果这是第一个在飞的包，或刚被 TLP 打断，`tcp_rearm_rto()` 会重新武装重传计时器；一轮发完，`tcp_write_xmit()` 再调用 `tcp_schedule_loss_probe()` 安排尾包探测。
4. **ACK 回来**：`tcp_ack()` 在 `tcp_clean_rtx_queue()` 里从 `tcp_rtx_queue` 删除已确认的 skb，推进 `snd_una`；同时用样本更新 `srtt_us`/`rttvar_us`，调用拥塞算法的回调，并在合适时再次触发 `tcp_write_xmit()`。写进程等待的内存被释放后，也会在 `sk_write_space` 路径被唤醒。

注意这里的循环关系：**不是“send() 调用一次就发完”，而是应用写、ACK 回来、定时器到点，都会重新进入发送判断**。这也是为什么 `tcp_write_xmit()` 里能看到 `is_cwnd_limited`、`is_rwnd_limited` 这些“受限原因”的记账——它们最后会体现在 `ss` 的可观测字段里。

### Receive Side: Dispatch, Fast Path, Slow Path

1. **收包与查找**：`tcp_v4_rcv()` 先做 TCP 头校验、`__inet_lookup_skb()` 按四元组找 socket。若查到 `TCP_TIME_WAIT`，交给 `tcp_timewait_state_process()`；若查到 `TCP_NEW_SYN_RECV`，按上一节的哈希接力交给 `tcp_check_req()`。
2. **锁竞争**：若 socket 正被用户态持有（`sock_owned_by_user()`），软中断不硬抢，而是 `tcp_add_backlog()` 把 skb 挂到 backlog；用户态 `release_sock()` 时再统一处理。这样同一 socket 的收发不会在软中断和进程上下文之间并发改状态。
3. **分流**：`tcp_v4_do_rcv()` 对 `TCP_ESTABLISHED` 直接调用 `tcp_rcv_established()`，其余状态走 `tcp_rcv_state_process()`。
4. **快慢路径**：`tcp_rcv_established()` 用 `pred_flags` 做头部预测——当报文长度、时间戳选项、序号都符合预期时，直接在当前上下文把数据放入接收队列并处理 ACK；一旦出现乱序、窗口变化、PAWS 失败、URG 或异常标志，就退到慢路径 `tcp_data_queue()`。慢路径把乱序 skb 挂进 `out_of_order_queue` 红黑树，等缺口补齐后再合并上送，并在 ACK 里带 SACK 块告诉对端“洞在哪里”。
5. **交付**：`tcp_data_ready()` 在满足 `tcp_epollin_ready()`（或 `SOCK_DONE`）时调用 `sk_data_ready()` 唤醒等待队列上的 `recv`。应用读走数据后，`tcp_recvmsg_locked()` 推进 `copied_seq`，`tcp_cleanup_rbuf()` 判断是否需要发窗口更新 ACK。

接收侧的两个常见反直觉点：

- **ACK 不只由收包路径发**。应用读走数据、接收窗口显著变大时，`tcp_cleanup_rbuf()` 也会补发窗口更新 ACK，否则对端可能一直停在零窗口探测；
- **`sk_data_ready` 不是每次都唤醒**。`tcp_epollin_ready()` 会结合 `SO_RCVLOWAT` 与 `sk_rcvlowat` 判断是否已经满足“可读”条件，避免每来一个包就唤醒一次进程。

## Timers: One Slot, Many Deadlines

TCP 的定时器不是每个机制一只独立 timer，而是**一个发送定时器槽 + 一个 `icsk_pending` 标记**来复用：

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
}
```

从这段代码可以读出三件事：

1. `ICSK_TIME_RETRANS`（RTO）、`ICSK_TIME_LOSS_PROBE`（TLP）、`ICSK_TIME_REO_TIMEOUT`（RACK 重排超时）、`ICSK_TIME_PROBE0`（零窗口探测）**共用 `sk->tcp_retransmit_timer`**，靠 `icsk_pending` 区分该跑哪种逻辑；到点统一进入 `tcp_write_timer_handler()` 再分派。
2. 延迟 ACK 使用独立的 `icsk_delack_timer`；keepalive 又是 `icsk_keepalive_timer`，与 MPTCP 超时 timer 复用联合体。
3. 因为 xmit timer 只有一个槽，**切换截止时间就是覆盖**。所以 RTO、TLP、RACK 重排超时互相切换时，必须重新武装并补偿已经流逝的时间；否则要么提前误判，要么整体后移，造成“明明该重传却一直等”的假象。

几个状态量各管一段：`icsk_rto` 是当前 RTO 值，`icsk_backoff` 是超时退避次数，`icsk_retransmits` 是已重传次数，`icsk_pending` 是当前 timer 的类型。`tcp_write_timeout()` 判断连接是否放弃时，用的是 `retransmits_timed_out()` 的时间预算，不是“重传次数到 N 就断”；`tcp_retries2` 的 15 次指的是指数退避的时间预算（默认约 15 分钟），不是 15 个包。完整推导与 RACK/TLP/SACK 的关系见 [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)。

## Congestion Control: A Plugin System with Two Schools

内核把拥塞控制做成可插拔接口：每个算法实现一个 `struct tcp_congestion_ops`，连接通过 `icsk_ca_ops` 指向当前算法，注册时只校验最少的必需回调：

```c
int tcp_validate_congestion_control(struct tcp_congestion_ops *ca)
{
	/* all algorithms must implement these */
	if (!ca->ssthresh || !ca->undo_cwnd ||
	    !(ca->cong_avoid || ca->cong_control)) {
		pr_err("%s does not implement required ops\n", ca->name);
		return -EINVAL;
	}

	return 0;
}
```

`cong_avoid` 与 `cong_control` 是两条路线：

- **经典路线**（Reno / CUBIC）实现 `cong_avoid`，沿用内核的慢启动、丢包乘性减、PRR 削减等骨架，只在回调里计算新 `cwnd`；
- **完全接管路线**（BBR）实现 `cong_control`，一旦注册，`tcp_cong_control()` 走 `cong_control` 分支直接返回，内核经典的 `tcp_cwnd_reduction()` 和 `tcp_update_pacing_rate()` 都不再参与。BBR 把速率交给 pacing、把 `cwnd` 仅当安全上界，甚至把 `snd_ssthresh` 设为 `TCP_INFINITE_SSTHRESH`，因为它根本没有“慢启动阈值”这个概念。

选择顺序有三层：编译期默认算法 → 每 netns 的 sysctl → 每 socket 的 `setsockopt(TCP_CONGESTION)`；如果路由 metrics 带 `RTAX_CC_ALGO`，还会被锁成该算法（`icsk_ca_dst_locked`）。运行时修改算法会调用 `set_state`/`cwnd_event` 等回调，不是换一个函数指针那么简单。

`icsk_ca_state` 有五个状态，最容易记错的是 `CWR`/`Recovery` 与 `Loss` 的差别：

- `TCP_CA_Open`：正常状态，慢启动或拥塞避免；
- `TCP_CA_Disorder`：看到了 dupACK / SACK，怀疑乱序或丢包，但还不足以确认；
- `TCP_CA_CWR`：收到 ECN CE，或本机 qdisc 报告拥塞/丢包；
- `TCP_CA_Recovery`：SACK 判定进入恢复期，做窗口削减；
- `TCP_CA_Loss`：RTO 超时，直接 `cwnd = inflight + 1` 回慢启动。

`tcp_in_cwnd_reduction()` 只覆盖 `CWR` 与 `Recovery` 两个状态，**不包含 `Loss`**；`Loss` 不走 PRR。另一个不对称点是 undo：进入 `CWR` 会禁用 undo（ECN 是网络明确报的拥塞），进入 `Recovery` 则保留 undo（dupACK 可能是误判，削减错了要能撤销）。增窗前还要过 `tcp_is_cwnd_limited()` 这道门，app-limited 时 ACK 回来不代表网络能承受更多。

两种流派的差别与完整源码展开分别在 [Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md)、[BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)，CUBIC 的细节在 [TCP](/docs/CS/OS/Linux/net/TCP/TCP.md?id=cubic)。v7.2.7 的 `net/ipv4/` 主线只有 BBR v1，讨论 BBR 公平性时必须带着版本语境。

## Windows and Memory: Why an Idle-Network Link May Still Not Send

发送端每轮能发多少，不是只看网卡带宽，而是看两个窗口谁更小：

- **拥塞窗口 `snd_cwnd`**：发送方自己估计的网络容量；由拥塞算法与 ACK 驱动增长/削减；
- **对端接收窗口 `snd_wnd`**：对端在 TCP 头里通告的接收缓冲余量。

`tcp_write_xmit()` 先用 `tcp_cwnd_test()` 计算拥塞窗口允许的包数，再用 `tcp_snd_wnd_test()` 判断下一个 skb 的结束序列号是否越过 `tcp_wnd_end(tp)`（即 `snd_una + snd_wnd`）。两者任一见底，本轮就停；如果是因为对端窗口见底，`tcp_snd_wnd_test()` 失败会把当前连接标成 rwnd limited，并在收到窗口更新 ACK 后重新尝试。若对端窗口为 0，定期问一问的是零窗口探测定时器 `ICSK_TIME_PROBE0`。

接收端通告多少窗口，由 `tcp_select_window()` → `__tcp_select_window()` 计算，受 `rcv_wnd`、`window_clamp`、`rcv_ssthresh` 和窗口缩放因子共同约束：

- `window_clamp` 是接收方允许通告的最大窗口，通常小于 `sk_rcvbuf` 换算出的空间，预留一部分给应用调度延迟；
- 默认**不能随意缩小已通告窗口**，避免对端已经发出的数据被新窗口判成越界；只有当 `tcp_shrink_window` 打开且协商了窗口缩放时才放宽限制；
- 实际通告窗口还受接收队列占用限制，应用不读，窗口迟早降到 0，发送方进入零窗口探测。

内存侧是另一组账本：`tcp_mem[3]` 是全局低 / 压力 / 硬水位（单位是页），memcg 再按 cgroup 约束一层，任一超限都会拒绝分配；但低于 `tcp_wmem[0]` 的连接在压力下仍会放行，避免小请求被彻底饿死。发送缓冲用 `sk_wmem_queued` 记账，接收缓冲用 `sk_rmem_alloc`；`sk_forward_alloc` 是按页批量预取的“预支额度”，让每次分配不必都向全局内存池抢页。v7.2.7 里 `tcp_win_from_space()` 使用 per-socket 动态测量的 `scaling_ratio`（反映 skb 的 `truesize/len` 随 TSO/GRO 的变化），旧的 `sysctl_tcp_adv_win_scale` 虽仍存在，但已不参与这个换算。

几个实践结论：

1. **`setsockopt` 设过 `SO_SNDBUF` / `SO_RCVBUF` 就会锁死自动调优**（`SOCK_SNDBUF_LOCK` / `SOCK_RCVBUF_LOCK`），后续 `tcp_sndbuf_expand()` 被跳过、压力收缩直接返回。高 BDP 链路上手动“加大”缓冲区往往反而更慢，因为它冻结了内核按 RTT 与速率自适应估算的空间。
2. **接收慢不一定是网络慢**。`rcv_space` 与 `sk_rmem_alloc` 反映的是应用读走数据的速度；DRS 按应用实际消费字节反推接收缓冲目标，应用不读，窗口会先变小。
3. **字节数不等于内存量**。一个 skb 的 `truesize` 可能远大于 `len`，比较 `wmem`/`rmem` 与业务吞吐时不能直接用字节数相除。

细节见 [Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)。

## Observability: Read a Connection from `ss` and `nstat`

TCP 排障的第一步不是猜参数，而是把连接当前的状态读出来。`ss -ti` 输出的字段基本对应前面四本账：

| 字段 | 对应账本 | 怎么读 |
| --- | --- | --- |
| `cwnd`、`ssthresh` | 窗口账 | 当前拥塞窗口与阈值；`cwnd` 长期小且 `ssthresh` 贴近它，可能是丢包恢复或路径受限 |
| `rtt`、`rttvar`、`rto`、`ato` | 时间账 | RTT 样本与 RTO 估计；`rto` 明显高于 RTT 往往是历史超时退避留下的 |
| `snd_wnd`、`rcv_wnd`、`rcv_space` | 窗口 / 内存账 | 对端通告窗口、本端通告窗口与接收空间；`snd_wnd` 长期很小说明对端应用或接收缓冲受限 |
| `unacked`、`sacked`、`lost`、`retrans` | 数据账 | 在飞 / 已 SACK / 判丢 / 重传段数；`lost` 持续增长要结合 RACK/SACK 与 qdisc 丢包看 |
| `notsent`、`rwnd_limited`、`sndbuf_limited` | 窗口 / 内存账 | 还有多少数据没发；受限时间是微秒级累计值，用来判断是等对端窗口还是等本端发送缓冲 |
| `bytes_retrans`、`total_retrans` | 数据 / 时间账 | 重传字节与重传总次数，用来区分偶发重传和路径黑洞 |

推荐的最小排查命令集：

```bash
ss -tinp 'sport = :443'
ss -lnt
ss -tan state time-wait | wc -l
nstat -az | grep -E '^Tcp'
```

如果 `ss` 的汇总不够，v7.2.7 还提供 `tcp:tcp_probe`（记录发送/接收探测）、`tcp:tcp_retransmit_skb`、`tcp:tcp_cong_state_set` 以及 `sock:inet_sock_set_state` 等 tracepoint；它们把“某个连接什么时候进入恢复、什么时候重传、拥塞状态怎么变”从累计计数器变成时间线，适合定位偶发抖动。

三个典型模式：

- **`cwnd` 不小、`snd_wnd` 很小、`rwnd_limited` 很高**：发送端没问题，是对端应用读得太慢或接收缓冲太小；先查对端 `rcv_space` 与业务消费，而不是继续调本端拥塞算法。
- **`rto` 高、`retrans` 多、`sacked` 少**：更像尾包丢失或路径长时间无响应，先看 TLP、RTO 退避与队列丢包；不能只盯 dupACK 阈值。
- **大量 `TIME_WAIT`、端口耗尽、监听排队**：看主动关闭方和连接复用策略，区分 `TIME_WAIT` 累积与真正的 socket 泄漏（`ss -tan state time-wait` 的本地端口分布、监听队列的 `Recv-Q` 是否接近 backlog）。

更多线上案例与参数取舍见 [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md)。

## Reading Map

| 子页 | 只回答一类问题 | 先读什么 |
| --- | --- | --- |
| [Connection_Setup](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md) | 三次握手在客户端和服务端分别落到哪些函数？半连接 / 全连接队列与 SYN flood 怎么处理？ | 本页图 1、`request_sock` 对象替换 |
| [Lookup](/docs/CS/OS/Linux/net/TCP/Lookup.md) | 四元组怎么查 ehash / lhash2？bhash / bhash2 如何判定绑定冲突？`SO_REUSEPORT` 与端口复用怎么选？ | 本页图 1、Demux and Dispatch 一节 |
| [State](/docs/CS/OS/Linux/net/TCP/State.md) | 收包按 `sk_state` 怎样分流？`tcp_rcv_state_process()` 每步做什么？FIN/RST/SYN challenge 如何改状态？ | 本页图 1、Demux and Dispatch 一节 |
| [Options](/docs/CS/OS/Linux/net/TCP/Options.md) | 40 字节选项区如何解析与协商？MSS/Window Scale/SACK/Timestamp/Fast Open/MD5/AO/AccECN 分别在哪个阶段生效？ | 本页图 1、Connection_Setup 之后 |
| [TCP](/docs/CS/OS/Linux/net/TCP/TCP.md) | 数据面主干：`tcp_sendmsg_locked()` 到 `tcp_write_xmit()`、接收快慢路径、`recvmsg`、窗口选择与关闭语义 | 本页图 2、Data Path 一节 |
| [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md) | RTT/RTO 怎么算？SACK、RACK、TLP 如何分工？什么时候放弃连接？ | 本页 Timers 一节 |
| [Timers](/docs/CS/OS/Linux/net/TCP/Timers.md) | `icsk_pending` 四类事件怎么共用一个写侧槽位？`sock_owned_by_user` 时为何延迟？延迟 ACK / keepalive / TIME_WAIT / TSQ / pacing 各挂哪个 timer？ | 本页图 1、图 2、Retransmission |
| [Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md) | `tcp_congestion_ops` 框架、五态、PRR、undo 与 app-limited | 本页 Congestion Control 一节 |
| [BBR](/docs/CS/OS/Linux/net/TCP/BBR.md) | BtlBw/RTprop 建模、packet-timed round、pacing 与 cwnd 增益、八相循环 | 本页 Congestion Control 一节 |
| [Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md) | `tcp_mem`/memcg、`sk_forward_alloc`、`scaling_ratio`、DRS 与 sndbuf 自动调优 | 本页 Windows and Memory 一节 |

## Links

- [socket](/docs/CS/OS/Linux/net/socket.md)
- [network](/docs/CS/OS/Linux/net/network.md)
- [NAPI](/docs/CS/OS/Linux/net/NAPI.md)
- [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md) — pacing 的落点与队列反压
- [Linux](/docs/CS/OS/Linux/Linux.md)
- [nginx](/docs/CS/CN/nginx/nginx.md) — 监听队列 / backlog 的工程侧，四层 TCP 转发见 [stream](/docs/CS/CN/nginx/stream.md)
- [Timers](/docs/CS/OS/Linux/net/TCP/Timers.md) — 写侧定时器分派、延迟执行与延迟 ACK / keepalive
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md) — 窗口、重传、TIME_WAIT 与端口耗尽案例

## References

- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html)
- [Linux networking documentation](https://docs.kernel.org/networking/index.html)
- [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)

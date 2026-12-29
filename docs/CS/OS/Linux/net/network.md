## Introduction

**本页是 Linux 网络子树的“主线总览页”**：跟踪一个报文从用户态 `send()` 出发，穿过 socket、IP、路由、邻居、qdisc、驱动与网卡，再从网线回到另一端的 socket。它回答的是**“谁把包交给谁、在哪个点做决定、失败时包去了哪里”**，而不是把每个子系统的内部算法展开一遍。

版本基线：**Linux v7.2.7**。本页代码均为对应源文件的节选，省略了错误处理、统计与与主线无关的字段。

| 你关心的问题 | 先看本页 | 需要机制细节时去 |
| --- | --- | --- |
| 一个包完整的发送 / 接收顺序 | Egress、Ingress 两章 | 各专题页的 Position / 路径小节 |
| 路由怎么选表、最长前缀匹配、策略路由 | Egress 的路由交接 | [Route](/docs/CS/OS/Linux/net/Route.md) |
| 下一跳 MAC 怎么来、ARP 未解析怎么办 | Egress 的邻居交接 | [Neighbor](/docs/CS/OS/Linux/net/Neighbor.md) |
| qdisc 怎么调度、反压与 bufferbloat | Egress 的 qdisc 交接 | [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md) |
| NAPI 状态机、budget、GRO、RPS | Ingress 的交接点 | [NAPI](/docs/CS/OS/Linux/net/NAPI.md) |
| 防火墙、NAT、conntrack 在哪个 hook | 只标位置 | [netfilter](/docs/CS/OS/Linux/net/netfilter.md) |
| 协议头、TCP 状态机、拥塞与重传 | 只给入口 | [IP](/docs/CS/OS/Linux/net/IP.md)、[UDP](/docs/CS/OS/Linux/net/UDP.md)、[TCP](/docs/CS/OS/Linux/net/TCP/TCP.md) |
| 网卡初始化、Ring、MSI-X、`ndo_open` | 只给入口 | [BringUp](/docs/CS/OS/Linux/net/BringUp.md) |
| 本机回环为什么也走一遍协议栈 | Local Network IO | [socket](/docs/CS/OS/Linux/net/socket.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md) |
| 线上慢、丢包、重传、单核软中断 | Optimization Entry Points | [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md) |

读法建议：第一次读只追 **“函数交接”**，遇到子树细节直接跳走；第二次读再在 `dev_queue_xmit`、`net_rx_action`、`ip_local_deliver` 三个分叉口停下来，问“包为什么走这一条而不是另一条”。

### Core Objects

主线里反复出现的四个对象，先记住角色即可：

| 对象 | 一句话定位 | 生命周期中的位置 |
| --- | --- | --- |
| `socket` / `sock` | 用户进程与协议栈之间的端点，保存协议回调、发送/接收队列与等待队列 | 从 `send()` 到 `sk_data_ready()` 都围绕它 |
| `sk_buff`（SKB） | 一个报文在内核里的“移动容器”，头部指针随层推进，负载通常只引用不拷贝 | 从传输层一直传到驱动 Ring，再被回收；内存布局与 clone 见 [SKB](/docs/CS/OS/Linux/net/SKB.md) |
| `net_device` / `netdev_queue` | 网卡或虚拟设备的抽象，发送队列上挂 qdisc | 路由查表得到出口设备，`dev_queue_xmit` 之后才真正出现 |
| `softnet_data` / `napi_struct` | 每 CPU 的收包上下文与可调度的轮询实例 | 硬中断登记 NAPI，软中断里执行 `poll()` |

## Egress

发送路径的目标是：**把用户数据变成一个带二层帧头的 SKB，交给某个发送队列，最终由网卡 DMA 发走**。中途每一个“跳过”的分支都是性能优化，每一个“失败”的分支都对应一种丢弃或反压。

![发送主线：从 send() 到网线](../img/linux-net-egress-mainline.svg)

图 1. 发送主线：从 `send()` 到网线再到完成回收。读图时先走上方 ①→⑥ 的协议栈主干，再看下方 ⑦⑧ 的驱动与 TX 完成；红框标出三种容易混淆的失败点。

### Step 1: sendto and inet_sendmsg

用户态调用 `send()` / `sendto()`，系统调用层按 fd 找到 `struct socket` 与 `struct sock`，把用户缓冲区封装成 `msghdr`，再交给具体协议的 `sendmsg`：

```c
// net/ipv4/af_inet.c（Linux v7.2.7，节选）
int inet_sendmsg(struct socket *sock, struct msghdr *msg, size_t size)
{
	struct sock *sk = sock->sk;
	const struct proto *prot;

	if (unlikely(inet_send_prepare(sk)))
		return -EAGAIN;

	prot = READ_ONCE(sk->sk_prot);
	return INDIRECT_CALL_2(prot->sendmsg, tcp_sendmsg, udp_sendmsg,
			       sk, msg, size);
}
```

`INDIRECT_CALL_2` 是一次分支预测友好的间接调用：TCP 走 `tcp_sendmsg`，UDP 走 `udp_sendmsg`。从这里开始，两条协议的差异交给各自专题页：

- TCP 把数据切成段、按窗口与拥塞控制发送，重传与状态机见 [TCP](/docs/CS/OS/Linux/net/TCP/TCP.md)；
- UDP 构造一个 SKB 直接下发，路径与可能的丢弃见 [UDP](/docs/CS/OS/Linux/net/UDP.md)；
- socket 的队列、内存记账与阻塞唤醒见 [socket](/docs/CS/OS/Linux/net/socket.md)。

### ip_local_out

传输层把 TCP 段或 UDP 数据报交给 IP 层时，两个入口最终都汇聚到 `ip_local_out`：

- TCP 通过 `ip_queue_xmit()` 进入（隧道场景下 `skb->sk` 可能与传入的 `sk` 不同）；
- UDP 通过 `ip_send_skb()` 进入。

```c
// net/ipv4/ip_output.c（Linux v7.2.7，节选）
int __ip_local_out(struct net *net, struct sock *sk, struct sk_buff *skb)
{
	struct iphdr *iph = ip_hdr(skb);

	IP_INC_STATS(net, IPSTATS_MIB_OUTREQUESTS);
	iph_set_totlen(iph, skb->len);
	ip_send_check(iph);

	skb = l3mdev_ip_out(sk, skb);
	if (unlikely(!skb))
		return 0;

	skb->protocol = htons(ETH_P_IP);
	return nf_hook(NFPROTO_IPV4, NF_INET_LOCAL_OUT,
		       net, sk, skb, NULL, skb_dst(skb)->dev,
		       dst_output);
}

int ip_local_out(struct net *net, struct sock *sk, struct sk_buff *skb)
{
	int err;

	err = __ip_local_out(net, sk, skb);
	if (likely(err == 1))
		err = dst_output(net, sk, skb);

	return err;
}
```

这里有两个值得记住的点：

1. **`ip_local_out` 先过 `NF_INET_LOCAL_OUT`，再走 `dst_output`**。所以本机发出的包在真正输出前，已经被 netfilter 的 `OUTPUT` 链看到；NAT 的 dst 改写也发生在 `LOCAL_OUT`，并可能触发重新路由；
2. `dst_output` 不是直接发网卡，而是调用 `skb_dst(skb)->output`——对普通 IPv4 单播它是 `ip_output`，对 IPv6 是 `ip6_output`，对组播/特殊路由可能是别的输出函数。**“路由结果”决定了这一步调用谁**，查表细节见 [Route](/docs/CS/OS/Linux/net/Route.md)。

### Output Routing, Neighbor, and dev_queue_xmit

`ip_output` 在 `NF_INET_POST_ROUTING` 之后进入 `ip_finish_output`：先看 SKB 是否超过路径 MTU，超了就分片（DF 置位则按 PMTU 失败回 ICMP，见 [ICMP](/docs/CS/OS/Linux/net/ICMP.md)），否则走 `ip_finish_output2`。后者通过路由项找到下一跳邻居，再进入 `neigh_output`：

- 邻居已解析且 `hh_cache` 有完整二层头时，`neigh_hh_output` 直接把帧头拷进 SKB 的 headroom，然后调用 `dev_queue_xmit`；
- 邻居处于 `INCOMPLETE` 时，SKB 先在邻居的队列里等待 ARP/NDP 完成，解析失败则超时丢弃；状态机与队列上限见 [Neighbor](/docs/CS/OS/Linux/net/Neighbor.md)；
- 路由缓存中保存的是 `sk_dst_cache`，下一跳与二层头来自 dst / neighbour / `hh_cache`，不再维护独立的全局 per-flow 路由缓存。

`dev_queue_xmit` 是“协议栈”和“设备发送队列”之间的闸门：

```c
// net/core/dev.c（Linux v7.2.7，节选）
int __dev_queue_xmit(struct sk_buff *skb, struct net_device *sb_dev)
{
	struct net_device *dev = skb->dev;
	struct netdev_queue *txq = NULL;
	int cpu, rc = -ENOMEM;
	bool again = false;
	struct Qdisc *q;

	rcu_read_lock_bh();
	skb_update_prio(skb);
	/* 省略 tc egress / XDP 等可选处理 */

	if (!txq)
		txq = netdev_core_pick_tx(dev, skb, sb_dev);

	q = rcu_dereference_bh(txq->qdisc);
	if (q->enqueue) {
		rc = __dev_xmit_skb(skb, q, dev, txq);
		goto out;
	}
	/* 没有 enqueue 的 noqueue 设备：校验后直接走驱动 */
	/* 省略 noqueue 分支 */
out:
	rcu_read_unlock_bh();
	return rc;
}
```

> [!NOTE]
>
> `dev_queue_xmit` 的返回值有两套语义：负数 `errno` 表示失败，**正值 `NET_XMIT_DROP` 也是丢弃**；成功也不代表帧已经发出，可能只是进了 qdisc。无论返回什么，SKB 都已经被消费，调用者不能直接重试同一个 SKB。

`__dev_xmit_skb` 里有两条重要路径：

- **bypass**：qdisc 无锁、`TCQ_F_CAN_BYPASS` 且队列为空时，直接 `sch_direct_xmit` 跳过入队；
- **enqueue**：需要排队或整形时，`dev_qdisc_enqueue` 入队并尝试 `qdisc_run`；如果 `qdisc_run` 的 quota 用尽，会通过 `__netif_schedule` 把 qdisc 挂到 `output_queue` 并触发 `NET_TX_SOFTIRQ`。

调度算法本身（fq_codel / HTB / TBF 等）、反压与 bufferbloat 见 [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)；这里只记住：**发送路径在 qdisc 之前是“尽力直接发”，进入 qdisc 之后就可能被排队、整形或丢弃**。

### net_tx_action

`NET_TX_SOFTIRQ` 的处理函数是 `net_tx_action`。它不只是“quota 用完后的第二次出队”，还要处理 **`completion_queue` 上的延迟释放**（驱动在中断上下文里用 `dev_kfree_skb_irq` 推迟释放时会把 SKB 挂到这里）：

```c
// net/core/dev.c（Linux v7.2.7，节选）
static __latent_entropy void net_tx_action(void)
{
	struct softnet_data *sd = this_cpu_ptr(&softnet_data);

	if (sd->completion_queue) {
		struct sk_buff *clist;

		local_irq_disable();
		clist = sd->completion_queue;
		sd->completion_queue = NULL;
		local_irq_enable();

		while (clist) {
			struct sk_buff *skb = clist;
			clist = clist->next;
			/* consume / free skb */
		}
	}

	if (sd->output_queue) {
		struct Qdisc *head;

		local_irq_disable();
		head = sd->output_queue;
		sd->output_queue = NULL;
		sd->output_queue_tailp = &sd->output_queue;
		local_irq_enable();

		rcu_read_lock();
		while (head) {
			struct Qdisc *q = head;
			spinlock_t *root_lock = NULL;
			struct sk_buff *to_free;

			head = head->next_sched;
			smp_mb__before_atomic();
			if (!(q->flags & TCQ_F_NOLOCK)) {
				root_lock = qdisc_lock(q);
				spin_lock(root_lock);
			}
			/* 省略 lockless 的 deactivated 检查 */
			clear_bit(__QDISC_STATE_SCHED, &q->state);
			to_free = qdisc_run(q);
			if (root_lock)
				spin_unlock(root_lock);
			tcf_kfree_skb_list(to_free, q, NULL, qdisc_dev(q));
		}
		rcu_read_unlock();
	}
}
```

所以 `/proc/softirqs` 里的 `NET_TX` 通常远小于 `NET_RX`，但它并非只服务于 qdisc：**延迟释放的 SKB 也在这里归还给内存系统**。这也是为什么很多发送完成后的回收工作统计上落在 `NET_RX`：驱动把 TX 完成和 RX 收包放在同一个 NAPI poll 里处理。

### Driver TX and Completion

`sch_direct_xmit` 在 `HARD_TX_LOCK` 保护下检查 `netif_xmit_frozen_or_stopped(txq)`，然后调用 `dev_hard_start_xmit -> xmit_one -> netdev_start_xmit -> ndo_start_xmit`。对 igb 来说：

1. `igb_xmit_frame()` 根据 SKB 选发送队列，进入 `igb_xmit_frame_ring()`；
2. `igb_tx_map()` 为 skb 数据与 frag 建立 DMA 映射，写入 `tx_desc`，更新 `next_to_use`；
3. 网卡按 Ring 读出描述符并发送；发送完成后触发中断，驱动在 NAPI poll 的 `igb_clean_tx_irq()` 里回收描述符、解除 DMA 映射并 `napi_consume_skb()` 释放 SKB；
4. 如果 TX Ring 满，驱动会停住 `txq`（`netif_tx_stop_queue`），反压到 qdisc；条目回收后再唤醒队列。

驱动与 Ring 的初始化、MSI-X 申请与 `ndo_open` 的资源分配见 [BringUp](/docs/CS/OS/Linux/net/BringUp.md)；NAPI 如何在一个 poll 里同时处理 TX 完成与 RX 收包见 [NAPI](/docs/CS/OS/Linux/net/NAPI.md)。

### Egress Failure Points

| 位置 | 典型现象 | 丢了算谁的 | 先看 |
| --- | --- | --- | --- |
| netfilter / 路由 | 策略拒绝、无路由、MTU 黑洞 | 协议栈 | `ip route get`、`nft list ruleset`、`dmesg` |
| 邻居解析 | 首包延迟、`neighbour table overflow` | 邻居子系统 | `ip neigh`、`ip -s neigh` |
| qdisc | 排队延迟高、`NET_XMIT_DROP`、整形丢包 | qdisc | `tc -s qdisc show dev eth0` |
| 驱动 TX Ring | `tx_timeout`、队列停住、`NETDEV_TX_BUSY` | 驱动 / 网卡 | `ethtool -S eth0`、`ip -s link` |
| 物理链路 | 对端没收到、CRC / carrier 错误 | 网卡 / 链路 | `ethtool eth0`、`dmesg` |

## Ingress

接收路径与发送方向对称，但多了一个关键角色：**NAPI**。硬中断只做登记，真正的收包发生在软中断的 `poll()` 里；包从驱动到 IP 再到 socket，核心是五次“交接”。

![接收主线：从网线到 socket](../img/linux-net-ingress-handoff.svg)

图 2. 接收主线：从网线到 socket 的六次交接。读图时先看上方 ①→⑥ 的硬件到 IP 路径，再看下方 ⑦ 的 L4 唤醒与 ⑧ 的 loopback / backlog 旁路；红框区分“真丢包”和“只是延后处理”。

### igb_msix_ring

网卡把帧 DMA 到 RX Ring 后触发 MSI-X 中断；`igb_msix_ring()` 只写 ITR（中断节流寄存器）并调度 NAPI，本身不做协议解析：

```c
// drivers/net/ethernet/intel/igb/igb_main.c（Linux v7.2.7）
static irqreturn_t igb_msix_ring(int irq, void *data)
{
	struct igb_q_vector *q_vector = data;

	/* Write the ITR value calculated from the previous interrupt. */
	igb_write_itr(q_vector);

	napi_schedule_irqoff(&q_vector->napi);

	return IRQ_HANDLED;
}
```

`napi_schedule_irqoff()` 在硬中断已关的上下文里把 `napi` 挂入当前 CPU 的 `softnet_data.poll_list`，然后触发 `NET_RX_SOFTIRQ`。如果 NAPI 已经在调度中，`napi_schedule_prep()` 会返回 false，这次中断只更新状态，不会重复入队——这是防止中断风暴的第一道闸。

### net_rx_action

`NET_RX_SOFTIRQ` 的处理函数是 `net_rx_action`，它按 budget 与时间上限批量执行 `napi_poll()`：

```c
// net/core/dev.c（Linux v7.2.7，节选）
static __latent_entropy void net_rx_action(void)
{
	struct softnet_data *sd = this_cpu_ptr(&softnet_data);
	unsigned long time_limit = jiffies +
		usecs_to_jiffies(READ_ONCE(net_hotdata.netdev_budget_usecs));
	int budget = READ_ONCE(net_hotdata.netdev_budget);
	LIST_HEAD(list);
	LIST_HEAD(repoll);

	/* 省略 bpf_net_context 初始化 */
start:
	sd->in_net_rx_action = true;
	local_irq_disable();
	list_splice_init(&sd->poll_list, &list);
	local_irq_enable();

	for (;;) {
		struct napi_struct *n;

		if (list_empty(&list)) {
			if (list_empty(&repoll)) {
				sd->in_net_rx_action = false;
				barrier();
				if (!list_empty(&sd->poll_list))
					goto start;
				if (!sd_has_rps_ipi_waiting(sd))
					goto end;
			}
			break;
		}

		n = list_first_entry(&list, struct napi_struct, poll_list);
		budget -= napi_poll(n, &repoll);

		if (unlikely(budget <= 0 || time_after_eq(jiffies, time_limit))) {
			WRITE_ONCE(sd->time_squeeze, sd->time_squeeze + 1);
			break;
		}
	}
	/* 把没跑完的 poll_list / repoll 合并，必要时重新触发软中断 */
	local_irq_disable();
	list_splice_tail_init(&sd->poll_list, &list);
	list_splice_tail(&repoll, &list);
	list_splice(&list, &sd->poll_list);
	if (!list_empty(&sd->poll_list))
		__raise_softirq_irqoff(NET_RX_SOFTIRQ);
	else
		sd->in_net_rx_action = false;

	net_rps_action_and_irq_enable(sd);
end:
	/* bpf_net_ctx_clear(bpf_net_ctx); 省略 */
}
```

这段骨架对应的现象是：

- **budget 用尽 / 时间到**：不是丢包，只是把未完成的 NAPI 重新排回 `poll_list` 并再次触发软中断，`softnet_stat` 的 `time_squeeze` 会增加；
- **`repoll`**：某个 NAPI 一次 `poll()` 用完自己的 weight，需要放回 `repoll` 下一轮继续；
- **每 CPU 单线程**：`net_rx_action` 只处理当前 CPU 的 `softnet_data`，所以中断亲和性决定哪个 CPU 的软中断忙。

NAPI 状态位、`NAPI_STATE_MISSED` 竞态、`napi_complete_done()` 与中断重新打开、threaded NAPI、busy polling 全部在 [NAPI](/docs/CS/OS/Linux/net/NAPI.md) 展开，本页不重复。

### Poll, GRO and netif_receive_skb

`napi_poll()` 调到驱动的 `igb_poll()`。从 igb 的实现可以看到一个 NAPI 实例同时承担两个方向：

```c
// drivers/net/ethernet/intel/igb/igb_main.c（Linux v7.2.7，节选）
static int igb_poll(struct napi_struct *napi, int budget)
{
	struct igb_q_vector *q_vector = container_of(napi,
						     struct igb_q_vector, napi);
	bool clean_complete = true;
	int work_done = 0;

	if (q_vector->tx.ring)
		clean_complete = igb_clean_tx_irq(q_vector, budget);

	if (q_vector->rx.ring) {
		int cleaned = igb_clean_rx_irq(q_vector, budget);
		work_done += cleaned;
		if (cleaned >= budget)
			clean_complete = false;
	}

	if (!clean_complete)
		return budget;

	if (likely(napi_complete_done(napi, work_done)))
		igb_ring_irq_enable(q_vector);
	return work_done;
}
```

RX 侧 `igb_clean_rx_irq()` 回收 `rx_buffer`、填充 skb 的校验和/时间戳/VLAN 等元数据，然后走 `napi_gro_receive()`。GRO 会尝试把**同一条流且连续到达**的多个小包合成一个大 SKB；合并结果通过 `napi_skb_finish -> gro_normal_list -> netif_receive_skb_list_internal` 批量提交给协议栈。GRO 何时 flush、如何与 NAPI 的 budget 配合，见 [NAPI](/docs/CS/OS/Linux/net/NAPI.md)。

`__netif_receive_skb_core()` 是 L2 的真正分发点：

1. **抓包点**：`ptype_all` 链表上的 `packet_type`（`ETH_P_ALL`，典型是 `tcpdump` / raw socket）先收到同一 SKB 的引用（`deliver_skb` 增加 `users`，需要时再 clone），所以后续协议栈继续处理不会影响抓包，但抓包也只是看到这一时刻的内容；
2. **入口处理**：如果有 ingress tc / XDP generic / VLAN 拆标签、bridge / vlan 等 `rx_handler`，在这一带执行；虚拟设备的详细路径见 [Virtual](/docs/CS/OS/Linux/net/Virtual.md)；
3. **协议分发**：按 `skb->protocol` 从 `ptype_base[]` 找到 `ip_packet_type.func`，调用 `ip_rcv()`。

注意：`tcpdump` 看到的是快照副本，抓到了不代表协议栈会继续收；反过来，被 netfilter 丢掉的包 `tcpdump` 仍然看得到。

### ip_rcv

`ip_rcv()` 先做 `ip_rcv_core()`（校验和、版本、长度、选项等），然后过 `NF_INET_PRE_ROUTING`：

```c
// net/ipv4/ip_input.c（Linux v7.2.7，节选）
int ip_rcv(struct sk_buff *skb, struct net_device *dev, struct packet_type *pt,
	   struct net_device *orig_dev)
{
	struct net *net = dev_net(dev);

	skb = ip_rcv_core(skb, net);
	if (skb == NULL)
		return NET_RX_DROP;

	return NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING,
		       net, NULL, skb, dev, NULL,
		       ip_rcv_finish);
}
```

`ip_rcv_finish()` 调 `ip_rcv_finish_core()` 完成入口路由决策：先看能否用 early demux 直接复用已有 socket 的路由缓存，否则查 FIB。路由结果决定 `dst_input()` 走哪条路：

- **本机接收**：进入 `ip_local_deliver()`；
- **转发**：进入 `ip_forward()`，再过 `FORWARD` 链与 `POST_ROUTING` 从另一块网卡发出；
- **丢弃**：不可达路由或策略拒绝，`tcpdump` 之后统计为 drop。

路由查表本身（LC-trie、policy rule、rp_filter、本地表与 main 表）见 [Route](/docs/CS/OS/Linux/net/Route.md)。ip_rcv 入口的 PRE_ROUTING 是 DNAT 与 conntrack 首次建条目的位置，见 [netfilter](/docs/CS/OS/Linux/net/netfilter.md)。

### ip_local_deliver

当路由结果为本机时，`dst_input()` 调用 `ip_local_deliver()`：先重组 IP 分片，再过 `NF_INET_LOCAL_IN`，最终交给 L4 协议：

```c
// net/ipv4/ip_input.c（Linux v7.2.7，节选）
int ip_local_deliver(struct sk_buff *skb)
{
	struct net *net = dev_net(skb->dev);

	if (ip_is_fragment(ip_hdr(skb))) {
		if (ip_defrag(net, skb, IP_DEFRAG_LOCAL_DELIVER))
			return 0;
	}

	return NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_IN,
		       net, NULL, skb, skb->dev, NULL,
		       ip_local_deliver_finish);
}
```

`ip_local_deliver_finish` 里的 `ip_protocol_deliver_rcu` 按 `inet_protos[protocol]` 找 L4 handler：

```c
// net/ipv4/ip_input.c（Linux v7.2.7，节选）
void ip_protocol_deliver_rcu(struct net *net, struct sk_buff *skb, int protocol)
{
	const struct net_protocol *ipprot;
	int ret;

	ipprot = rcu_dereference(inet_protos[protocol]);
	if (ipprot) {
		ret = INDIRECT_CALL_2(ipprot->handler, tcp_v4_rcv, udp_rcv,
				      skb);
		if (ret < 0) {
			protocol = -ret;
			goto resubmit;
		}
	} else {
		icmp_send(skb, ICMP_DEST_UNREACH, ICMP_PROT_UNREACH, 0);
		kfree_skb_reason(skb, SKB_DROP_REASON_IP_NOPROTO);
	}
}
```

这里也是“协议注册”与“收包路径”真正闭合的地方：`inet_init` 时 `inet_add_protocol` 写入的表项，到这里才被读到。注册过程见 [BringUp](/docs/CS/OS/Linux/net/BringUp.md)。

### TCP, UDP, and sk_data_ready

- **TCP**：`tcp_v4_rcv()` 校验 TCP 头、查 established / listener / timewait 三种 socket（`__inet_lookup_skb`）；established 连接进入 `tcp_v4_do_rcv -> tcp_rcv_established`，按序号把数据挂到 socket 接收队列；乱序、丢包、窗口更新等细节见 [TCP](/docs/CS/OS/Linux/net/TCP/TCP.md)；
- **UDP**：`udp_rcv()` 校验后按目的端口查 socket，`__udp_queue_rcv_skb()` 把 SKB 放进接收队列；接收缓冲区不足会记 `RcvbufErrors` 并丢包，见 [UDP](/docs/CS/OS/Linux/net/UDP.md)；
- 两条路径最后都会调用 socket 的 `sk_data_ready` 回调，默认是 `sock_def_readable`。

### sk_data_ready

`sock_def_readable()` 不做数据拷贝，只检查等待队列上有没有睡眠者，然后唤醒 epoll / 阻塞的进程：

```c
// net/core/sock.c（Linux v7.2.7，节选）
void sock_def_readable(struct sock *sk)
{
	struct socket_wq *wq;

	trace_sk_data_ready(sk);

	rcu_read_lock();
	wq = rcu_dereference(sk->sk_wq);
	if (skwq_has_sleeper(wq))
		wake_up_interruptible_sync_poll(&wq->wait, EPOLLIN | EPOLLPRI |
						EPOLLRDNORM | EPOLLRDBAND);
	sk_wake_async_rcu(sk, SOCK_WAKE_WAITD, POLL_IN);
	rcu_read_unlock();
}
```

TCP 在调用前还有一个门槛：`tcp_data_ready()` 会先用 `tcp_epollin_ready(sk, sk->sk_rcvlowat)` 判断是否达到低水位，避免每个小包都唤醒进程。等待队列与 epoll 回调如何关联见 [socket](/docs/CS/OS/Linux/net/socket.md) 与 [epoll](/docs/CS/OS/Linux/IO/epoll.md)。

### Ingress Failure Points

| 位置 | 是否丢包 | 计数 / 观察点 |
| --- | --- | --- |
| 网卡 RX Ring 满 | 丢 | `ethtool -S eth0` 的 `rx_missed_errors` / `rx_no_buffer_count` |
| NAPI budget 用尽 | **不丢，延后** | `/proc/net/softnet_stat` 的 `time_squeeze` |
| backlog 队列满（RPS / loopback） | 丢 | `softnet_stat` 的 `drops`，`net.core.netdev_max_backlog` |
| `ptype_all` 抓包 | 不丢（副本） | 抓包进程太慢可能占内存，不影响协议栈主路径 |
| L2 / L3 校验失败 | 丢 | `ip -s link`、`nstat -az Ip*`、`TcpExt*` |
| netfilter `DROP` | 丢 | nftables 规则计数、`tcpdump` 能看到但应用收不到 |
| socket 接收队列满 | TCP 反压 / UDP 丢 | `ss -tnmi`、`netstat -su`、`TcpExt.queueFullDrop` |

定位顺序建议是：**先确认包有没有到网卡（Ring/驱动）→ 有没有进协议栈（softnet）→ 有没有被过滤（netfilter）→ 有没有到 socket（ss/队列）**。完整指标与案例见 [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md)。

## Local Network IO

本机发往本机地址的包不需要经过真实网卡，但**并不绕过协议栈**：系统调用、传输层、IP、路由、qdisc/虚拟设备、软中断都完整走一遍，只是把“驱动 + 网线 + 硬中断”换成了 loopback 设备与 backlog 队列。

### Loopback Send

本机地址在路由时命中 `local` 路由表，路由类型为 `RTN_LOCAL`，出口设备选 `lo`。`lo` 的发送入口是 `net_device_ops.ndo_start_xmit = loopback_xmit`（其余回调只做统计与 MAC 设置）：

```c
// drivers/net/loopback.c（Linux v7.2.7，节选）
static netdev_tx_t loopback_xmit(struct sk_buff *skb,
				 struct net_device *dev)
{
	int len;

	skb_tx_timestamp(skb);
	skb_clear_tstamp(skb);
	skb_orphan(skb);
	skb_dst_force(skb);

	skb->protocol = eth_type_trans(skb, dev);

	len = skb->len;
	if (likely(__netif_rx(skb) == NET_RX_SUCCESS))
		dev_lstats_add(dev, len);

	return NETDEV_TX_OK;
}
```

与物理网卡对比：`loopback_xmit` 不写 DMA Ring、不触发硬中断，直接调用 `__netif_rx()` 把 SKB 送进接收路径。这一步相当于“网卡已经收完包”。

> [!NOTE]
>
> `127.0.0.1` 和本机网卡 IP（如 `192.168.1.10`）**都命中 local 表并走 `lo`**，这是它们“都能本机通信”的原因；但两者并不完全等价：`127.0.0.0/8` 是协议保留的回环前缀，始终绑定 `lo`；主机 IP 来自地址配置、会受地址删除 / `route_localnet` / `accept_local` / rp_filter 等参数影响，源地址选择结果也不同。不要把“都走 lo”简化成“没区别”。

### backlog Polling

`__netif_rx()` 最终把 SKB 放进**当前 CPU** 的 `softnet_data` 的 `input_pkt_queue`，并调度该 CPU 的 backlog NAPI：

```c
// net/core/dev.c（Linux v7.2.7，节选）
static int enqueue_to_backlog(struct sk_buff *skb, int cpu,
			      unsigned int *qtail)
{
	enum skb_drop_reason reason;
	struct softnet_data *sd;
	unsigned long flags;
	unsigned int qlen;
	int max_backlog;
	u32 tail;

	reason = SKB_DROP_REASON_DEV_READY;
	sd = &per_cpu(softnet_data, cpu);

	qlen = skb_queue_len_lockless(&sd->input_pkt_queue);
	max_backlog = READ_ONCE(net_hotdata.max_backlog);
	if (unlikely(qlen > max_backlog) ||
	    skb_flow_limit(skb, qlen, max_backlog))
		goto cpu_backlog_drop;
	backlog_lock_irq_save(sd, &flags);
	qlen = skb_queue_len(&sd->input_pkt_queue);
	if (likely(qlen <= max_backlog)) {
		if (unlikely(!netif_running(skb->dev))) {
			backlog_unlock_irq_restore(sd, flags);
			goto bad_dev;
		}
		if (!qlen) {
			/* Schedule NAPI for backlog device. We can use
			 * non atomic operation as we own the queue lock.
			 */
			if (!__test_and_set_bit(NAPI_STATE_SCHED,
						&sd->backlog.state))
				napi_schedule_rps(sd);
		}
		__skb_queue_tail(&sd->input_pkt_queue, skb);
		tail = rps_input_queue_tail_incr(sd);
		backlog_unlock_irq_restore(sd, flags);

		rps_input_queue_tail_save(qtail, tail);
		return NET_RX_SUCCESS;
	}

	backlog_unlock_irq_restore(sd, flags);

cpu_backlog_drop:
	reason = SKB_DROP_REASON_CPU_BACKLOG;
	numa_drop_add(&sd->drop_counters, 1);
bad_dev:
	dev_core_stats_rx_dropped_inc(skb->dev);
	kfree_skb_reason(skb, reason);
	return NET_RX_DROP;
}
```

这里有一个**只在队列从空变非空时调度 backlog** 的细节：`if (!qlen)` 时先 `test_and_set_bit(NAPI_STATE_SCHED)`，再 `napi_schedule_rps(sd)`；后续生产者继续入队时不必重复触发软中断。超过 `max_backlog` 或命中 flow limit 则直接记 `CPU_BACKLOG` 丢弃。

backlog 本身是一个内嵌的 `napi_struct`，其 `poll = process_backlog`。`process_backlog()` 把 `input_pkt_queue` 整体拼到 `process_queue`，再逐个调用 `__netif_receive_skb()`；收尾时只清除 `NAPI_STATE_SCHED`（保留 `THREADED` 位）：

```c
// net/core/dev.c（Linux v7.2.7，节选）
static int process_backlog(struct napi_struct *napi, int quota)
{
	struct softnet_data *sd = container_of(napi, struct softnet_data, backlog);
	bool again = true;
	int work = 0;

	if (sd_has_rps_ipi_waiting(sd)) {
		local_irq_disable();
		net_rps_action_and_irq_enable(sd);
	}

	napi->weight = READ_ONCE(net_hotdata.dev_rx_weight);
	while (again) {
		struct sk_buff *skb;

		local_lock_nested_bh(&softnet_data.process_queue_bh_lock);
		while ((skb = __skb_dequeue(&sd->process_queue))) {
			local_unlock_nested_bh(&softnet_data.process_queue_bh_lock);
			rcu_read_lock();
			__netif_receive_skb(skb);
			rcu_read_unlock();
			if (++work >= quota) {
				rps_input_queue_head_add(sd, work);
				return work;
			}
			local_lock_nested_bh(&softnet_data.process_queue_bh_lock);
		}
		local_unlock_nested_bh(&softnet_data.process_queue_bh_lock);

		backlog_lock_irq_disable(sd);
		if (skb_queue_empty(&sd->input_pkt_queue)) {
			/* backlog 只被当前 CPU 操作，可退化为普通写 */
			napi->state &= NAPIF_STATE_THREADED;
			again = false;
		} else {
			local_lock_nested_bh(&softnet_data.process_queue_bh_lock);
			skb_queue_splice_tail_init(&sd->input_pkt_queue,
						   &sd->process_queue);
			local_unlock_nested_bh(&softnet_data.process_queue_bh_lock);
		}
		backlog_unlock_irq_enable(sd);
	}

	if (work)
		rps_input_queue_head_add(sd, work);
	return work;
}
```

由此可以得到三个结论：

1. **loopback、RPS 分发、部分隧道设备共用一条 backlog 路径**，它们都在 `netif_receive_skb` 与硬件收包汇合；
2. backlog 队列受 `net.core.netdev_max_backlog` 限制，超过就丢，计数在 `softnet_stat` 的第三列；
3. 本机 IO 的开销主要来自协议栈本身（TCP/IP、路由、socket 队列、唤醒），想绕过协议栈需要 `sockmap` / `sk_msg` 等机制，见 [modern](/docs/CS/OS/Linux/net/modern.md)。

## Initialization Entry

网络子系统的初始化拆成两部分看：

- **全局准备**：`net_dev_init()` 建每 CPU `softnet_data` 并注册 `NET_RX` / `NET_TX` 软中断，`inet_init()` 注册 L2 `ip_rcv` 与 L4 TCP/UDP/ICMP handler；
- **设备上线**：驱动加载 → `probe` → `register_netdev` → `ip link set up` → `ndo_open` 分配 Ring、申请 MSI-X、`napi_enable`。

完整流程、源码片段与排错清单见 [BringUp](/docs/CS/OS/Linux/net/BringUp.md)。一句话记忆：**`probe` 只是把网卡“登记”进内核，`ndo_open` 才让它真正能收能发。**

## Optimization Entry Points

这一章不重复罗列 sysctl 数值，只保留“问题 → 去哪页看”的入口；具体参数、默认值与案例在 [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md)、[Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) 与 [Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)。

### Limits

- **连接与文件描述符**：`fs.file-max`、`fs.nr_open`、进程 `RLIMIT_NOFILE`、`somaxconn` 与 `tcp_max_syn_backlog` 共同限制“能建多少连接 / 队列有多长”；
- **缓冲区**：`net.core.rmem_*` / `wmem_*` 与 `tcp_rmem` / `tcp_wmem` 决定单连接窗口与排队能力，调大前先确认瓶颈不是应用读取慢；
- **队列长度**：`net.core.netdev_max_backlog` 只影响 backlog（RPS / loopback / 隧道），**不解决 RX Ring 满**；Ring 大小看 `ethtool -g`，队列数看 `ethtool -l`。

### Multi-core Scaling RSS / RPS / RFS / XPS

| 机制 | 方向 | 谁做 | 解决什么 |
| --- | --- | --- | --- |
| RSS | 接收 | 网卡硬件 | 按流哈希把包分到多个 RX 队列，每个队列绑不同 CPU |
| RPS | 接收 | 内核软件 | 单队列网卡也能把协议栈处理分发到其他 CPU 的 backlog |
| RFS | 接收 | 内核软件 / aRFS | 把流导向消费它的应用所在 CPU，减少缓存 miss |
| XPS | 发送 | 内核软件 | 每个 CPU 优先使用自己的 TX 队列，减少队列锁争用 |

`RSS` 的间接表用 `ethtool -x` 查看、`ethtool -X` 调整；`RPS` 配置 `/sys/class/net/<dev>/queues/rx-*/rps_cpus`；`RFS` 还需 `net.core.rps_sock_flow_entries` 与每队列 `rps_flow_cnt`。调优思路与软中断分布见 [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md) 的 Interrupt and Softirq Distribution 一节，NAPI 侧见 [NAPI](/docs/CS/OS/Linux/net/NAPI.md)。

### Segmentation and Aggregation Offload TSO / GSO / GRO

- **TSO / GSO**：发送方向让上层生成一个可能大于 MSS 的 SKB，硬件支持就由网卡分段，否则在提交驱动前由软件分段；减少上层每包处理与队列开销；
- **GRO**：接收方向在 NAPI 里把同流连续小包合并成大 SKB，再批量上交协议栈；遇到 PSH、跨流、超时或超过最大尺寸必须 flush；
- **LRO** 是更激进的硬件聚合，会破坏转发/抓包语义，只适合明确的本机终止流量。

开关与观测：`ethtool -k eth0` 查看、`ethtool -K eth0 tso off gro off gso off` 临时关闭做基准对比（生产环境慎用）。GRO 与 NAPI 的配合见 [NAPI](/docs/CS/OS/Linux/net/NAPI.md)。

### Where to Go Next

| 症状 | 先读 |
| --- | --- |
| 单核软中断 100%、其他核空闲 | [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md) |
| 带宽上不去、丢包、重传 | [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md)、[TCP Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md) |
| 延迟随负载升高、bufferbloat | [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)、[Performance/Cases](/docs/CS/OS/Linux/Performance/Cases.md) |
| 容器/overlay 网络丢包 | [Virtual](/docs/CS/OS/Linux/net/Virtual.md)、[netfilter](/docs/CS/OS/Linux/net/netfilter.md) |
| 按业务场景排调优顺序 | [Performance/Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md) |

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [BringUp](/docs/CS/OS/Linux/net/BringUp.md) — 初始化、PCI probe、Ring / MSI-X / NAPI 注册
- [SKB](/docs/CS/OS/Linux/net/SKB.md) — `sk_buff` 内存模型、clone、页片段与释放
- [IP](/docs/CS/OS/Linux/net/IP.md) · [UDP](/docs/CS/OS/Linux/net/UDP.md) · [netlink](/docs/CS/OS/Linux/net/netlink.md)
- [NAPI](/docs/CS/OS/Linux/net/NAPI.md) · [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md) · [Route](/docs/CS/OS/Linux/net/Route.md) · [Neighbor](/docs/CS/OS/Linux/net/Neighbor.md)
- [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md) — 指标、丢包定位与调优
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [Linux v7.2.7 source — net/core/dev.c、net/ipv4/ip_output.c、net/ipv4/ip_input.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [Linux v7.2.7 source — drivers/net/ethernet/intel/igb/igb_main.c、drivers/net/loopback.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
3. [Linux kernel documentation — networking](https://docs.kernel.org/networking/index.html)
4. [Linux kernel documentation — IP Sysctl](https://docs.kernel.org/networking/ip-sysctl.html)
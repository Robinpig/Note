## Introduction

UDP 在 Linux 里常被误解为“没有状态的薄协议”：它确实不维护 TCP 那样的连接状态机，但内核仍为每个 UDP socket 维护**哈希桶位置、发送 cork 队列、接收队列、每个 NUMA 节点的生产队列以及内存账本**。理解 UDP 的重点不是背报文格式，而是回答三个问题：**包凭什么找到这个 socket、什么时候进接收队列、队列满了丢在哪里**。

版本基线：**Linux v7.2.7**。本页覆盖 IPv4 UDP 的主线；IPv6 的 `udpv6_rcv` 结构与 IPv4 类似，差异集中在伪首部、双栈 socket 与 v6 地址查找。

| 你看到的现象 | UDP 层先检查什么 | 继续读 |
| --- | --- | --- |
| 收不到包，抓包却看到了 | 目的端口是否有 socket？哈希桶查到了吗？ | Receive Path |
| 偶发丢包，应用没报错 | `sk_rcvbuf` 是否小于消费速度？ | Queue and Memory |
| 发送返回 `ENOBUFS` | `sndbuf` 还是 qdisc 反压？是否开了 `SO_NO_CHECK`？ | Transmit Path |
| 大包吞吐低、帮助不大 | 是否用了 `UDP_SEGMENT` / GRO？ | Segmentation and GRO |

![UDP 收发、哈希查找与队列](../img/linux-net-udp-path.svg)

图 1. UDP 的两条路：发送从 `udp_sendmsg` 决定 cork 或直接建包，经 `udp_send_skb` 交给 IP；接收从 `udp_rcv` 校验后按三级哈希找 socket，再经每 NUMA 生产队列进入 `sk_receive_queue`。

## Socket and Data Model

UDP socket 的核心结构是 `struct udp_sock`，它把 `struct inet_sock` 放在最前面，因此可以安全地和 `struct sock` 互相转换（`udp_sk(sk)` 就是 `container_of`）。几个字段决定了 UDP 的行为：

```c
// include/linux/udp.h（Linux v7.2.7，udp_sock 节选）
struct udp_sock {
	/* inet_sock has to be the first member */
	struct inet_sock inet;
#define udp_port_hash		inet.sk.__sk_common.skc_u16hashes[0]
#define udp_portaddr_hash	inet.sk.__sk_common.skc_u16hashes[1]
#define udp_portaddr_node	inet.sk.__sk_common.skc_portaddr_node

	unsigned long	 udp_flags;

	int		 pending;	/* Any pending frames ? */
	__u8		 encap_type;	/* Is this an Encapsulation socket? */

	__u16		 len;		/* total length of pending frames */
	__u16		 gso_size;

	int (*encap_rcv)(struct sock *sk, struct sk_buff *skb);
	int (*encap_err_rcv)(struct sock *sk, struct sk_buff *skb, int err,
			      __be16 port, u32 info, void *payload);
	int (*encap_err_lookup)(struct sock *sk, struct sk_buff *skb);
	void (*encap_destroy)(struct sock *sk);

	struct sk_buff *	(*gro_receive)(struct sock *sk,
					       struct list_head *head,
					       struct sk_buff *skb);
	int			(*gro_complete)(struct sock *sk,
						struct sk_buff *skb,
						int nhoff);

	struct udp_prod_queue *udp_prod_queue;
	struct sk_buff_head	reader_queue ____cacheline_aligned_in_smp;
	int		forward_deficit;
	int		forward_threshold;
	bool		peeking_with_offset;
	struct hlist_node	tunnel_list;
	struct numa_drop_counters drop_counters;
};
```

- **`pending` + `len` + `gso_size`**：cork（`MSG_MORE` 或 `UDP_CORK`）期间把多次写入攒成一个数据报；`gso_size` 非零时表示允许把多个 UDP 数据报合并成一个 GSO skb 发送（`UDP_SEGMENT` / `UDP_GSO`）。
- **`encap_type` 与 `encap_rcv`**：UDP 封装 socket（VXLAN、Geneve、BPF sockmap 等）在进入普通接收队列前先交给封装回调；返回正数表示继续按 UDP 处理，返回负数表示按另一协议重新投递。
- **`udp_prod_queue`**：每个 NUMA 节点一个无锁生产者队列，多个 CPU 可以并发把包挂进来，只有一个执行者负责 splice 到 `sk_receive_queue`；这是 v7.2.7 里 UDP 接收扩展性的关键结构。
- **`reader_queue` / `forward_deficit` / `forward_threshold`**：`recvmsg()` 消费时的预取与内存前进账；避免每次读包都要抢同一把接收队列锁。

UDP 的查找不是单张哈希表，而是 `struct udp_table` 的三层结构：

```c
// include/net/udp.h（Linux v7.2.7，节选）
struct udp_table {
	struct udp_hslot	*hash;
	struct udp_hslot_main	*hash2;
#if !IS_ENABLED(CONFIG_BASE_SMALL)
	struct udp_hslot	*hash4;
#endif
	unsigned int		mask;
	unsigned int		log;
};
```

| 表 | 键 | 用途 | 冲突/并发策略 |
| --- | --- | --- | --- |
| `hash4` | 本地地址、本地端口、远端地址、远端端口 | 已 `connect()` 的 UDP socket 精确命中 | `hlist_nulls`，rehash 时查找不会误跑到别的链 |
| `hash2` | 本地地址 + 本地端口 | 绑定到具体本地 IP 的 socket | 桶锁保护增删，读侧 RCU |
| `hash` | 本地端口 | 通配地址（`0.0.0.0`）兜底与并发 bind 竞争窗口 | 桶锁 + RCU |

`bind()` 时 socket 进 `hash` / `hash2`；`connect()` 后重哈希进 `hash4`。查找顺序遵循**最具体优先、再通配兜底**：`hash4` → 非通配 `hash2` → BPF `sk_lookup` 重定向 → 通配 `hash2` → `hash`。这解释了为什么同一个端口可以同时存在“绑定具体 IP 的 socket”和“绑定 `0.0.0.0` 的 socket”，以及为什么 `SO_REUSEPORT` 能把新连接/新包分散到多个监听 socket。

## Transmit Path

### Address Resolution and Routing

`udp_sendmsg()` 的第一段工作全部是确定“发给谁、从哪张路由走”：

- `sendto()` 带 `msg_name` 时取 `daddr`、`dport`，并检查 `dport != 0`；
- 没带地址时要求 socket 已 `connect()`，否则返回 `-EDESTADDRREQ`；
- `connected` 标记用于走 `sk_dst_cache` 快速路径；只要带了 IP 选项、`MSG_DONTROUTE`、组播或 `BPF_CGROUP_UDP4_SENDMSG` 改地址，就会把 `connected` 置 0，重新查路由；
- `ipc` 里保存控制消息（如 `IP_PKTINFO`、`IP_OPTIONS`、`UDP_SEGMENT`），`connected` 且无控制消息时缓存路由；有控制消息时用 `ip_route_output_flow(net, fl4, sk)` 现查；
- 组播地址会取 `inet->mc_index/mc_addr`，广播要求 socket 设置 `SO_BROADCAST`，否则 `-EACCES`。

路由确定后才进入“造包”阶段。注意长度上限是 `len > 0xFFFF` 返回 `-EMSGSIZE`：UDP 长度字段只有 16 位，包含 8 字节 UDP 头，所以单个数据报最大 65535 字节（IPv6 的 jumbogram 是另一套扩展机制，不属于本页主线）。

### Two Send Paths: Direct and Cork

UDP 的发送有两条分支，由 `corkreq = udp_test_bit(CORK, sk) || (msg_flags & MSG_MORE)` 决定：

1. **非 cork 快速路径**：直接 `ip_make_skb()` 生成一个完整 skb，然后 `udp_send_skb()`。没有锁、没有 pending 状态，是常见小包路径。
2. **cork 路径**：`lock_sock()` 后记录 `fl4` 与 `pending = AF_INET`，调用 `ip_append_data()` 把数据追加到 `sk->sk_write_queue`；若 `corkreq` 为假（本次是最后一次）就调 `udp_push_pending_frames()` 收口。

```c
// net/ipv4/udp.c（Linux v7.2.7，udp_sendmsg 节选）
do_append_data:
	up->len += ulen;
	err = ip_append_data(sk, fl4, ip_generic_getfrag, msg, ulen,
			     sizeof(struct udphdr), &ipc, &rt,
			     corkreq ? msg->msg_flags|MSG_MORE : msg->msg_flags);
	if (err)
		udp_flush_pending_frames(sk);
	else if (!corkreq)
		err = udp_push_pending_frames(sk);
	else if (unlikely(skb_queue_empty(&sk->sk_write_queue)))
		WRITE_ONCE(up->pending, 0);
	release_sock(sk);
```

cork 的关键语义：

- `transhdrlen = sizeof(struct udphdr)` 只在**第一个**分片时传入，后续追加 `transhdrlen = 0`；这样多个 `sendmsg` 共用同一个 UDP 头。
- `ip_append_data()` 按 MTU 把数据切成多个 skb 挂到写队列；如果开了 `UDP_SEGMENT`（`gso_size` 非零），则允许用 GSO skb 装多个段。
- 若追加失败，`udp_flush_pending_frames()` 清理所有已挂 skb，避免半截数据报被发出去；`pending` 在队列为空时清零。
- 对端永远不知道内核“分了几次写入”，除非数据报总长超过 MTU 触发 IP 分片；**cork 只是攒数据，不改变 UDP 数据报边界**。

### Building and Sending the Datagram

非 cork 场景下，`udp_send_skb()` 负责填 UDP 头、处理校验和与 GSO，再 `ip_send_skb()`：

```c
// net/ipv4/udp.c（Linux v7.2.7，udp_send_skb 节选）
	offset = skb_transport_offset(skb);
	len = skb->len - offset;
	datalen = len - sizeof(*uh);

	uh = udp_hdr(skb);
	uh->source = inet_sk(sk)->inet_sport;
	uh->dest = fl4->fl4_dport;
	uh->len = htons(len);
	uh->check = 0;

	if (cork->gso_size) {
		const int hlen = skb_network_header_len(skb) +
				 sizeof(struct udphdr);

		if (hlen + min(datalen, cork->gso_size) > cork->fragsize) {
			kfree_skb(skb);
			return -EMSGSIZE;
		}
		if (datalen > cork->gso_size * UDP_MAX_SEGMENTS) {
			kfree_skb(skb);
			return -EINVAL;
		}
		if (sk->sk_no_check_tx) {
			kfree_skb(skb);
			return -EINVAL;
		}
		if (dst_xfrm(skb_dst(skb))) {
			kfree_skb(skb);
			return -EIO;
		}

		if (datalen > cork->gso_size) {
			skb_shinfo(skb)->gso_size = cork->gso_size;
			skb_shinfo(skb)->gso_type = SKB_GSO_UDP_L4;
			skb_shinfo(skb)->gso_segs = DIV_ROUND_UP(datalen,
								 cork->gso_size);

			/* Don't checksum the payload, skb will get segmented */
			goto csum_partial;
		}
	}

	if (sk->sk_no_check_tx) {
		skb->ip_summed = CHECKSUM_NONE;
		goto send;
	} else if (skb->ip_summed == CHECKSUM_PARTIAL) {
csum_partial:
		udp4_hwcsum(skb, fl4->saddr, fl4->daddr);
		goto send;
	}

	uh->check = csum_tcpudp_magic(fl4->saddr, fl4->daddr, len,
				      IPPROTO_UDP, udp_csum(skb));
	if (uh->check == 0)
		uh->check = CSUM_MANGLED_0;

send:
	err = ip_send_skb(sock_net(sk), skb);
```

几个容易忽略的细节：

- **校验和**：支持硬件校验时 `skb->ip_summed = CHECKSUM_PARTIAL`，`udp4_hwcsum()` 只准备伪首部，真正计算交给网卡；纯软件计算用 `csum_tcpudp_magic()`，若结果为 0 必须改写成 `CSUM_MANGLED_0`（全 1），因为 0 在 UDP 里表示“未启用校验和”。
- **`sk_no_check_tx`**（`SO_NO_CHECK`）：IPv4 下关闭发送校验和，接收端通常仍会校验；风险与兼容性要自己承担，且 GSO + `sk_no_check_tx` 被直接判 `-EINVAL`。
- **UDP GSO**：`UDP_SEGMENT` 把多个逻辑 UDP 数据报装进一个 skb，每个段有自己的长度和 UDP 头，由 `SKB_GSO_UDP_L4` 描述；这减少了每包系统调用与 qdisc/驱动开销，对端仍然看到独立 UDP 数据报。`datalen > gso_size * UDP_MAX_SEGMENTS` 的限制（`UDP_MAX_SEGMENTS = 1 << 7 = 128`）要记住。
- **错误处理**：`ip_send_skb()` 返回 `-ENOBUFS` 且 socket 未设 `IP_RECVERR` 时，`udp_send_skb()` 会把错误吞掉并记 `UDP_MIB_SNDBUFERRORS`，用户看到 `send()` 成功但实际丢包；设了 `IP_RECVERR` 才能从错误队列读到 `ENOBUFS`。这是线上“发送没报错、对端没收到”的常见来源。
- **`send()` 返回成功只表示进入了内核发送路径**，不代表对端收到；UDP 无确认，发送端唯一的反馈是异步 ICMP 错误（需要 `IP_RECVERR`）或本地丢弃统计。

## Receive Path

### Validation and Entry

`udp_rcv()` 是 IP 层 `inet_protos[IPPROTO_UDP]` 注册的处理函数，只做四件事：**取头、校验长度、校验和、找 socket**。核心流程如下：

```c
// net/ipv4/udp.c（Linux v7.2.7，udp_rcv 节选）
int udp_rcv(struct sk_buff *skb)
{
	struct rtable *rt = skb_rtable(skb);
	struct net *net = dev_net(skb->dev);
	struct sock *sk = NULL;
	unsigned short ulen;
	__be32 saddr, daddr;
	struct udphdr *uh;
	bool refcounted;
	int drop_reason;

	drop_reason = SKB_DROP_REASON_NOT_SPECIFIED;

	if (!pskb_may_pull(skb, sizeof(struct udphdr)))
		goto drop;

	uh   = udp_hdr(skb);
	ulen = ntohs(uh->len);
	saddr = ip_hdr(skb)->saddr;
	daddr = ip_hdr(skb)->daddr;

	if (ulen > skb->len)
		goto short_packet;

	if (ulen < sizeof(*uh))
		goto short_packet;

	if (ulen < skb->len) {
		if (pskb_trim_rcsum(skb, ulen))
			goto short_packet;

		uh = udp_hdr(skb);
	}

	if (udp4_csum_init(skb, uh))
		goto csum_error;

	sk = inet_steal_sock(net, skb, sizeof(struct udphdr), saddr, uh->source, daddr, uh->dest,
			     &refcounted, udp_ehashfn);
	if (IS_ERR(sk))
		goto no_sk;

	if (sk) {
		struct dst_entry *dst = skb_dst(skb);
		int ret;

		if (unlikely(rcu_dereference(sk->sk_rx_dst) != dst))
			udp_sk_rx_dst_set(sk, dst);

		ret = udp_unicast_rcv_skb(sk, skb, uh);
		if (refcounted)
			sock_put(sk);
		return ret;
	}

	if (rt->rt_flags & (RTCF_BROADCAST|RTCF_MULTICAST))
		return __udp4_lib_mcast_deliver(net, skb, uh, saddr, daddr);

	sk = __udp4_lib_lookup_skb(skb, uh->source, uh->dest);
	if (sk)
		return udp_unicast_rcv_skb(sk, skb, uh);
```

这段代码里有几个容易踩的边界：

- **`ulen > skb->len`**：UDP 声称的长度超过实际收到的数据，丢并计 `short_packet`；可能来自截断、分片未重组或攻击包。
- **`ulen < skb->len`**：以太网填充、隧道尾部多余字节等情况要 `pskb_trim_rcsum()` 裁到 `ulen`；否则上层会把多余字节当数据交给应用。
- **`ulen < sizeof(struct udphdr)`**：头都不够，直接丢。
- **`udp4_csum_init()`**：支持 `CHECKSUM_UNNECESSARY`、`CHECKSUM_COMPLETE` 等状态；如果硬件说校验错但 `csum_complete_sw` 为假，会先 `skb_checksum_complete_unset()` 让软件再确认，避免假阳性。校验失败计 `UDP_MIB_CSUMERRORS`。
- **early demux**：`inet_steal_sock()` 优先取路由/上层提前绑定的 socket（BPF `sk_lookup` 或 early demux 缓存），命中后直接 `udp_unicast_rcv_skb()`；没有命中才走完整查找。
- **广播/组播**：`rt->rt_flags` 带 `RTCF_BROADCAST` / `RTCF_MULTICAST` 时调用 `__udp4_lib_mcast_deliver()`，会遍历所有匹配的监听 socket，除第一个外每个都 `skb_clone()` 一份。
- **无 socket**：最后做一次 XFRM 策略检查与完整校验和；仍不匹配就发 ICMP Port Unreachable，丢包并计 `UDP_MIB_NOPORTS`。**若 socket 存在但忙于消费，包已经入队后再满，属于接收队列丢弃，不会回 ICMP。**

### Socket Lookup Order

`__udp4_lib_lookup()` 的查找顺序体现了“精确连接优先”的设计：

```c
// net/ipv4/udp.c（Linux v7.2.7，__udp4_lib_lookup 节选）
	hash2 = ipv4_portaddr_hash(net, daddr, hnum);
	hslot2 = udp_hashslot2(udptable, hash2);

	if (udp_has_hash4(hslot2)) {
		result = udp4_lib_lookup4(net, saddr, sport, daddr, hnum,
					  dif, sdif, udptable);
		if (result)
			return result;
	}

	result = udp4_lib_lookup2(net, saddr, sport,
				  daddr, hnum, dif, sdif,
				  hslot2, skb);
	if (!IS_ERR_OR_NULL(result) && result->sk_state == TCP_ESTABLISHED)
		goto done;

	if (static_branch_unlikely(&bpf_sk_lookup_enabled)) {
		sk = inet_lookup_run_sk_lookup(net, IPPROTO_UDP, skb, sizeof(struct udphdr),
					       saddr, sport, daddr, hnum, dif, sdif,
					       udp_ehashfn);
		if (sk) {
			result = sk;
			goto done;
		}
	}

	if (result)
		goto done;

	hash2 = ipv4_portaddr_hash(net, htonl(INADDR_ANY), hnum);
	hslot2 = udp_hashslot2(udptable, hash2);

	result = udp4_lib_lookup2(net, saddr, sport,
				  htonl(INADDR_ANY), hnum, dif, sdif,
				  hslot2, skb);
	if (!IS_ERR_OR_NULL(result))
		goto done;

	result = udp4_lib_lookup1(net, saddr, sport, daddr, hnum, dif, sdif,
				  udptable);
```

每一层的参与者也不同：

1. **`hash4`**：只有 `connect()` 过的 socket 才在这里；匹配要四元组加 `dif/sdif`（入口设备/接口）。命中后 `sk_state == TCP_ESTABLISHED` 表示已连接，直接返回。
2. **`hash2`（具体本地地址）**：`bind(ip, port)` 的 socket，按本地地址精确查；`udp4_lib_lookup2()` 还要比较远端地址、端口、`SO_BINDTODEVICE` 等。
3. **BPF `sk_lookup`**：`BPF_PROG_TYPE_SK_LOOKUP` 可以在查表失败或之前重定向到任意 socket，服务网格/负载均衡常用。
4. **`hash2`（通配地址）**：`bind(0.0.0.0, port)` 的 socket；若具体地址的 socket 存在但接口/远端不匹配，仍会回落到通配 socket。
5. **`hash`（按端口）**：历史兜底路径，覆盖 `connect()` 改地址后哈希尚未更新时的竞争窗口；代价是可能扫描同一端口下较多 socket。

> 同一端口多个 socket（`SO_REUSEPORT`）时，`udp4_lib_lookup2()` 会在候选链里用 hash 选择，尽量把同一四元组散到同一个 socket；改变绑定地址会触发 `udp_lib_rehash()`。若程序需要确定性的连接归属，不要只依赖 `SO_REUSEPORT` 的哈希分布，必要时用 eBPF `sk_lookup`。

### Queueing, Memory and Wakeup

找到 socket 后，`udp_queue_rcv_skb()` 先检查是否需要把 GSO skb 拆成段（`udp_unexpected_gso()`：对端发来的 GSO 包在本机 socket 不支持时用 `udp_rcv_segment()` 拆开），再进入 `udp_queue_rcv_one_skb()`：

- XFRM 入向策略检查；
- 若 `up->encap_type` 非零，先调用 `encap_rcv()`；返回 0 表示包已被封装层消费，返回负数表示按另一协议重投，返回正数继续当 UDP；
- 有 socket filter 时先算完校验和再 `sk_filter_trim_cap()`；
- `udp_csum_pull_header()` 按需补算 UDP 头校验和后把 UDP 头从 `data` 指针移走（`skb_pull_rcsum()` 同时把 `len` 减去 8 字节头），应用读到的就是纯载荷；
- `ipv4_pktinfo_prepare()` 保留目的地址、入口接口等信息，供 `IP_PKTINFO` 读取；
- 最后调用 `__udp_enqueue_schedule_skb()`。

`__udp_enqueue_schedule_skb()` 在 v7.2.7 里采用**每 NUMA 生产队列 + 批量 splice**，避免多核同时抢 `sk_receive_queue->lock`：

```c
// net/ipv4/udp.c（Linux v7.2.7，__udp_enqueue_schedule_skb 节选）
	rmem = atomic_read(&sk->sk_rmem_alloc);
	rcvbuf = READ_ONCE(sk->sk_rcvbuf);
	size = skb->truesize;

	udp_prod_queue = &udp_sk(sk)->udp_prod_queue[numa_node_id()];

	rmem += atomic_read(&udp_prod_queue->rmem_alloc);

	if (rmem + size > rcvbuf) {
		if (rcvbuf > INT_MAX >> 1)
			goto drop;

		/* Accept the packet if queue is empty. */
		if (rmem)
			goto drop;
	}

	if (rmem > (rcvbuf >> 1)) {
		skb_condense(skb);
		size = skb->truesize;
	}

	udp_set_dev_scratch(skb);

	atomic_add(size, &udp_prod_queue->rmem_alloc);

	if (!llist_add(&skb->ll_node, &udp_prod_queue->ll_root))
		return 0;

	spin_lock(&list->lock);
	ll_list = llist_del_all(&udp_prod_queue->ll_root);
	ll_list = llist_reverse_order(ll_list);
```

这段代码有几个非常重要的行为：

- **提前丢弃**：入队前先按 `sk_rmem_alloc + udp_prod_queue->rmem_alloc + skb->truesize > sk_rcvbuf` 判断；超过就丢。若 `rcvbuf > INT_MAX/2`（防止加法溢出），直接丢；否则仅当 `rmem == 0` 时允许这个超大包入队，避免单个大包永远进不来。
- **内存压力时 `skb_condense()`**：当 rmem 超过 `rcvbuf/2`，把分片 skb 压成线性 skb，减少页片段开销与后续 `copyout` 的 cache miss，但会增加一次拷贝；这是用 CPU 换内存与缓存友好。
- **每 NUMA 生产队列**：`llist_add()` 是无锁的；只有抢占到 `sk_receive_queue->lock` 的执行者负责把整个 `ll_root` 取出、反转顺序、逐个 `udp_rmem_schedule()` 并 `__skb_queue_tail()`。同一 socket 的包仍保持顺序（反转后与到达顺序一致）。
- **`udp_rmem_schedule()` 失败**：说明协议内存配额不够，包放进 `to_drop` 链表，在解锁后统一按 `SKB_DROP_REASON_PROTO_MEM` 释放，并计 `UDP_MIB_MEMERRORS`。
- **唤醒**：每入队一个包就调用一次 `sk_data_ready`（`sock_def_readable`）；多线程阻塞在 `recvmsg()` 时使用 exclusive wait，由 `nb` 计数控制唤醒次数。对 epoll 来说，这会把 socket 挂进就绪队列。
- **`dropcount`**：若 socket 设了 `SO_RXQ_OVFL`，每个包会带上入队时的累计丢包数，应用可以用 `recvmsg()` 的 `SCM_RXQ_OVFL` 控制消息感知“中间丢了多少”，比只看 `UDP_MIB_*` 更贴近业务。

## Segmentation and GRO

UDP 的性能优化主要围绕“减少每包开销”，但**不能改变 UDP 的数据报边界**：

- **发送：`UDP_SEGMENT`（UDP GSO）**。应用一次写多个数据报大小的载荷，内核用 `sendmsg` 的 `cmsg` 指定段大小；`udp_send_skb()` 填 `gso_size`、`gso_segs`、`gso_type = SKB_GSO_UDP_L4`，在网卡支持时由硬件分段，否则 `ip_finish_output_gso()` 在软件里拆。每个段有独立的 UDP 头，接收端看到的仍是多个数据报。
- **接收：UDP GRO**。网卡/NAPI 把同一五元组、连续到达的小 UDP 包合成一个大的 `SKB_GSO_UDP_L4` 交给协议栈；`udp_queue_rcv_skb()` 发现本 socket 不支持 GSO 时用 `udp_rcv_segment()` 拆开，支持时直接入队并在 `recvmsg()` 拆段。开启通常需要设备支持 `NETIF_F_GRO_UDP_FWD` / `UDP_GRO`，并设置 `UDP_GRO` socket 选项。对端发的是普通 UDP 包，本机仍逐个交付给应用。
- **隧道场景**：VXLAN/Geneve 等用 UDP 封装二层帧，`encap_rcv` 在普通 UDP 处理前接管；`UDP_GRO` 对封装包能否合并取决于外层 UDP 头与内层流的一致性，不匹配时会回落为逐包处理。
- **`SO_BUSY_POLL`**：在 socket 上忙等轮询网卡队列，绕过中断/软中断延迟；适合超低延迟场景，但会消耗 CPU，且需要驱动支持。`sk_mark_napi_id()` 把最近收包的 NAPI ID 写到 socket，供后续 busy poll 定位轮询实例。

## Queue Limits and Drop Accounting

UDP 没有 TCP 的窗口与重传，接收端丢包后**不会反压发送端**（除非发送端被 ICMP 错误或 qdisc 反压影响），所以“接收端消费慢”直接表现为静默丢包。定位时要区分三个层次：

| 层次 | 检查点 | 计数/观测 | 处理方向 |
| --- | --- | --- | --- |
| 网卡/NAPI | RX Ring、softnet backlog | `ethtool -S`、`/proc/net/softnet_stat` | 加 Ring、RSS、调 `netdev_budget` |
| IP/协议栈 | 校验和、无端口、分片重组 | `UdpInErrors`、`UdpCsumErrors`、`UdpNoPorts` | 抓包、检查 ICMP、关闭异常选项 |
| UDP socket | `sk_rcvbuf`、`sk_rmem_alloc`、消费速度 | `UdpRcvbufErrors`、`UdpMemErrors`、`ss -u -a -m` | 增大 `SO_RCVBUF`、提升消费线程、分批读取 |
| 发送端 | `sndbuf`、qdisc、邻居 | `UdpSndbufErrors`、`tc -s qdisc`、`ip -s neigh` | 增大 `SO_SNDBUF`、调 qdisc、查邻居 |
| 应用层 | `recvmsg()` 缓冲太小、MSG_TRUNC | `SO_RXQ_OVFL`、应用自记 `MSG_TRUNC` | 用足够大的 buffer、按包长读 |

`ss -u -a -n -m` 里最值得看的是 `skmem` 字段：`r` 是 `sk_rmem_alloc`，`rb` 是 `sk_rcvbuf`，`t` 是 `sk_forward_alloc`；如果 `r` 接近 `rb` 且 `UdpRcvbufErrors` 持续增长，说明应用读得慢。`/proc/net/snmp` 的 `Udp:` 行与 `nstat -az Udp*` 对应 `include/uapi/linux/snmp.h` 里的 `UDP_MIB_*` 枚举。

补充几个调参边界：

- **`SO_RCVBUF` 与 `net.core.rmem_max`**：`setsockopt(SO_RCVBUF)` 会被上限裁剪，且内核会把设定值翻倍（还需要保留 `sk_rmem_alloc` 的记账开销）；调大前确认 `rmem_max` 也足够。
- **`net.core.rmem_default`**：未显式设置 `SO_RCVBUF` 时的默认值；容器里常继承宿主机默认，可能偏小。
- **`UDP_MIB_MEMERRORS` 与 `RCVBUFERRORS`**：前者是协议内存配额/`udp_rmem_schedule()` 失败，后者是 `sk_rmem_alloc` 超过 `sk_rcvbuf`；两者可能同时增长，但处理方向不同（前者看全局 UDP 内存，后者看单 socket 消费）。
- **`SO_RXQ_OVFL` 的 dropcount 是累计值**，不是本次丢包数；应用要自己做差值。
- **`IP_RECVERR`**：UDP 收到异步 ICMP 错误（端口不可达、Frag Needed 等）时，会把错误放进 socket 错误队列；没开这个选项，错误只体现在全局 `UdpInErrors` 或 `IpIn*` 统计里，应用完全无感。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [network 收发主线](/docs/CS/OS/Linux/net/network.md)
- [SKB 内存模型](/docs/CS/OS/Linux/net/SKB.md)
- [IP 层与分片](/docs/CS/OS/Linux/net/IP.md)
- [socket 队列与唤醒](/docs/CS/OS/Linux/net/socket.md)
- [NAPI 与 GRO](/docs/CS/OS/Linux/net/NAPI.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
3. [RFC 6936 — Applicability Statement for UDP](https://www.rfc-editor.org/rfc/rfc6936)
4. [Linux kernel documentation — IP Sysctl](https://docs.kernel.org/networking/ip-sysctl.html)
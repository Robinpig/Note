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


## Encapsulation Sockets: UDP_ENCAP and FOU/GUE

UDP 不只是应用负载协议，还是内核隧道（VXLAN、Geneve、L2TP、IPsec NAT-T）的公共承载层。普通 UDP 收包在 `__udp4_lib_rcv()` 里查 socket → 校验 → 入 `sk_receive_queue`；封装 socket 则多了一条“先交给 `encap_rcv` 回调”的旁路。

```c
// net/ipv4/udp.c
	if (static_branch_unlikely(&udp_encap_needed_key) &&
	    READ_ONCE(up->encap_type)) {
		int (*encap_rcv)(struct sock *sk, struct sk_buff *skb);

		/*
		 * This is an encapsulation socket so pass the skb to
		 * the socket's udp_encap_rcv() hook. Otherwise, just
		 * fall through and pass this up the UDP socket.
		 * up->encap_rcv() returns the following value:
		 * =0 if skb was successfully passed to the encap
		 *    handler or was discarded by it.
		 * >0 if skb should be passed on to UDP.
		 * <0 if skb should be resubmitted as proto -N
		 */

		/* if we're overly short, let UDP handle it */
		encap_rcv = READ_ONCE(up->encap_rcv);
		if (encap_rcv) {
			int ret;

			/* Verify checksum before giving to encap */
			if (udp_lib_checksum_complete(skb))
				goto csum_error;

			ret = encap_rcv(sk, skb);
			if (ret <= 0) {
				__UDP_INC_STATS(net, UDP_MIB_INDATAGRAMS);
				return -ret;
			}
		}

		/* FALLTHROUGH -- it's a UDP Packet */
	}
```

这段代码是理解所有 UDP 隧道的钥匙：

- **`udp_encap_needed_key` 是静态键**：没有任何封装 socket 时分支直接跳过，普通 UDP 收包零额外开销；注册/注销由 `udp_encap_enable()`/`udp_encap_disable()` 或 `udp_tunnel_encap_enable(sk)` 维护，后者在 `UDP_ENCAP` setsockopt 与 `UDP_GRO` 打开时调用；`udp_encap_needed_key` 是全局计数，socket 关闭时 `udp_tunnel_cleanup_gro()` 与 `udp_encap_disable()` 成对回退；
- **交付前先校验 UDP 校验和**：外层 UDP 校验和错误直接计 `UDP_MIB_CSUMERRORS` 并丢弃，`encap_rcv` 不会被调用；如果隧道想绕过校验（如某些 L2TP 部署），只能在使能 socket 时设置 `NO_CHECK6`/`SO_NO_CHECK`，由用户承担风险；
- **返回值三态**：`0` 表示已消费或已丢弃，`>0` 表示不是隧道包、按普通 UDP 继续交付，`<0` 表示把 `skb->data` 重定位到内层协议，`__udp4_lib_rcv()` 返回 `-ret` 让 `ip_local_deliver_finish()` 按协议号 `-ret` 继续分发。VXLAN 的 `encap_rcv` 在 `vxlan_rcv()` 里解封后直接注入 bridge 或协议栈，通常返回 0；
- **`encap_type` 是一个 u16 数字**：用户态通过 `setsockopt(fd, SOL_UDP, UDP_ENCAP, &type)` 选择 `UDP_ENCAP_ESPINUDP`（0x2）、`UDP_ENCAP_L2TPINUDP`（0x3）等；v7.2.7 的 `udp_lib_setsockopt()` 只接受内核支持的枚举，并设置相应 `encap_rcv`/`encap_destroy`，不是任意数字；自定义内核模块可以注册 `udp_tunnel_sock_cfg` 后填自己的 `encap_rcv`，但用户态无法在无模块时指定任意 type。

**FOU（Foo-over-UDP）与 GUE** 是内核内建的“把任意 IP 协议塞进 UDP”的框架：

```c
// net/ipv4/fou_core.c
struct fou {
	struct sock *sk;
	u8 protocol;
	u8 flags;
	__be16 port;
	u8 family;
	u16 type;
	struct list_head list;
	struct rcu_head rcu;
};
```

`struct fou` 把 **UDP socket、内层 IP 协议号（4=IPIP、41=IPv6）、UDP 端口、地址族、type（FOU/GUE）** 绑在一起。`fou_add()` 通过 generic netlink 或旧 `ip fou add` 创建监听 socket：`port` 是外层 UDP 端口，`protocol` 是内层协议；`fou` 的 `encap_rcv` 把 `skb` 的协议设回 `protocol` 后返回负协议号，触发协议栈重新按内层 IP 解析。GUE（Generic UDP Encapsulation）在 FOU 基础上加了可变长 GUE 头与 TLV 控制消息（`GUE_P_*` 控制/数据标志、`GUE_PFLAG_*`），用于 OVS/轻量隧道携带元数据；它仍走同一个 UDP encap demux，只是 `encap_rcv` 解释头后把 `skb->encapsulation` 与内层协议设好。配置示例：

```bash
ip fou add port 5555 ipproto 4        # FOU 承载 IPv4/IPIP
ip fou add port 5555 gue              # GUE（iproute2 支持时）
ip link add tunl0 type ipip external   # 与 fou port 配套的 collect_md 隧道
ip -d link show tunl0
```

常见坑：封装 socket 的 `encap_rcv` 失败时返回 0 会静默吞包，`UDP_MIB_INDATAGRAMS` 会增长但没有内核 drop reason；先用 `ss -uapn 'sport = :5555'` 确认 socket 存在，再核对 `udp_encap_needed_key` 是否因模块卸载变 0。同一 UDP 端口被 VXLAN 和普通应用同时监听时，`__udp4_lib_rcv()` 的查找会因端口冲突选择不同 socket，隧道端口务必独占。

## UDP GRO and UDP GSO

UDP GRO（`UDP_GRO`）与 UDP GSO（`UDP_SEGMENT`）是一对对称机制：发送侧把一个大 UDP 数据报按 `gso_size` 切段交给网卡/软件分段；接收侧把同流同长度的连续 UDP 报文合并成一个带 `gso_size` 的 skb 再交给应用。它们都依赖 `skb_shinfo(skb)->gso_size` 与 UDP 校验和语义。

接收侧合并发生在 GRO 层 `udp_gro_receive()`，核心匹配条件是 `udp_gro_receive_segment()`：

```c
// net/ipv4/udp_offload.c
	/* requires non zero csum, for symmetry with GSO */
	if (!uh->check) {
		NAPI_GRO_CB(skb)->flush = 1;
		return NULL;
	}

	/* Do not deal with padded or malicious packets, sorry ! */
	ulen = ntohs(uh->len);
	if (ulen <= sizeof(*uh) || ulen != skb_gro_len(skb)) {
		NAPI_GRO_CB(skb)->flush = 1;
		return NULL;
	}
	/* pull encapsulating udp header */
	skb_gro_pull(skb, sizeof(struct udphdr));

	list_for_each_entry(p, head, list) {
		if (!NAPI_GRO_CB(p)->same_flow)
			continue;

		uh2 = udp_hdr(p);

		/* Match ports only, as csum is always non zero */
		if ((*(u32 *)&uh->source != *(u32 *)&uh2->source)) {
			NAPI_GRO_CB(p)->same_flow = 0;
			continue;
		}
```

要点：

- **校验和必须非零**：UDP 校验和 0 表示“未计算”，GRO 无法验证拼接后是否正确，直接 flush 走普通路径；应用如果开了 `UDP_NO_CHECK6_TX` 或 IPv4 `SO_NO_CHECK`，接收侧不会合并；
- **同一流只比较四元组**（`uh->source` 与 `uh->dest` 一起按 u32 比较），不比较 payload 内容；`ulen` 相同的包才能合并，`UDP_GRO_CNT_MAX=64` 防止小包洪泛导致 truesize 失控；长度不一致时把前一个包 complete 并返回，让 GRO 链继续；
- **FOU/VXLAN 内层 GRO 需要每隧道 `gro_receive` 回调**：`udp_gro_receive()` 若发现 `sk->gro_receive` 存在且 `NAPI_GRO_CB(skb)->encap_mark` 未置位，会先走隧道内层 GRO，再把外层标记 `encap_mark`；这也是 VXLAN/Geneve 能对 inner TCP 做 GRO 的原因。若隧道没注册 `gro_receive`，UDP 层只能按外层流合并，应用会收到大 `gso_size` 但无法再拆 inner；
- **`udp_rcv_segment()`**：应用没开 `UDP_GRO` 或 `skb` 来自隧道且内层需要时，`udp_queue_rcv_skb()` 根据 `skb_is_gso()` 调 `udp_rcv_segment()` 拆成单包入接收队列；拆包时逐段修正长度与校验和，避免把 GSO 元数据泄漏给普通 `recvmsg()`。

发送侧 `UDP_SEGMENT`（`setsockopt(SOL_UDP, UDP_SEGMENT, &gso_size)`）把 `up->gso_size` 写入 socket；`udp_send_skb()` 设置 `skb_shinfo(skb)->gso_size = up->gso_size` 与 `gso_type = SKB_GSO_UDP_L4`，应用每次 `sendmsg()` 的 payload 必须能被 `gso_size` 整除（首包可带 UDP 头），否则返回 `EINVAL`。网卡支持 `NETIF_F_GSO_UDP_L4` 时直接硬件分段；不支持时 `validate_xmit_skb()` → `__udp_gso_segment()` 在软件切分，切分后逐段重算 `uh->len` 与 checksum。排障：

```bash
ethtool -k eth0 | grep -E 'udp|tx-udp-segmentation|rx-udp-gro-forwarding'
ss -uapn -m                          # r/w/skmem 与是否 GSO
nstat -az UdpInDatagrams UdpInErrors UdpRcvbufErrors UdpInCsumErrors
tcpdump -ni eth0 -v 'udp and port 4789'   # 看外层是否被合并/分段
```

## Cork and MSG_MORE

`send()` 一次一个 UDP 数据报时，每次都要分配 skb、查路由、构造 IP/UDP 头、调用 `ip_output`。对于应用要分多次写入同一数据报（如头部+多个 payload 片段），内核提供 `UDP_CORK` 与 `MSG_MORE`：把数据挂在 `sk->sk_write_queue`，直到 uncork/最后一次 `send()` 才构造并发出**一个** UDP 数据报。

```c
// net/ipv4/udp.c
int udp_sendmsg(struct sock *sk, struct msghdr *msg, size_t len)
{
	int corkreq = udp_test_bit(CORK, sk) || msg->msg_flags & MSG_MORE;
	DEFINE_RAW_FLEX(struct ip_options_rcu, opt_copy, opt.__data,
			IP_OPTIONS_DATA_FIXED_SIZE);
	DECLARE_SOCKADDR(struct sockaddr_in *, usin, msg->msg_name);
	int ulen = len, free = 0, connected = 0;
	struct inet_sock *inet = inet_sk(sk);
	struct udp_sock *up = udp_sk(sk);
	__be32 daddr, faddr, saddr;
	struct rtable *rt = NULL;
	struct flowi4 fl4_stack;
	struct ipcm_cookie ipc;
	struct sk_buff *skb;
	struct flowi4 *fl4;
	__be16 dport;
	int uc_index;
	u8 scope;
	int err;

	if (len > 0xFFFF)
		return -EMSGSIZE;
```

`corkreq` 一旦为真，`udp_sendmsg()` 走 `lock_sock()` 后的慢路径，把流键写入 `inet->cork.fl`，置 `up->pending = AF_INET`，然后 `ip_append_data()` 把数据追加到 pending skb：

```c
// net/ipv4/udp.c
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

当 `!corkreq`（最后一次 `MSG_MORE` 未置位或 uncork）时，`udp_push_pending_frames()` 调用 `ip_finish_skb()` 收尾，再 `udp_send_skb()` 发送；否则 `pending` 保持，等待下一次 `send()` 或 `UDP_CORK=0` 触发 `push_pending_frames`：

```c
// net/ipv4/udp.c
int udp_push_pending_frames(struct sock *sk)
{
	struct udp_sock  *up = udp_sk(sk);
	struct inet_sock *inet = inet_sk(sk);
	struct flowi4 *fl4 = &inet->cork.fl.u.ip4;
	struct sk_buff *skb;
	int err = 0;

	skb = ip_finish_skb(sk, fl4);
	if (!skb)
		goto out;

	err = udp_send_skb(skb, fl4, &inet->cork.base);

out:
	up->len = 0;
	WRITE_ONCE(up->pending, 0);
	return err;
}
```

Cork 的代价与边界：

- **不能并发发送**：corked socket 上再调用 `send()` 且 `up->pending` 已置位，会返回 `EINVAL` 并打印 `socket already corked`（同一进程跨线程共用 fd 时常见）；必须序列化写入或改用 `sendmsg` 一次构造；
- **占用 `sk->sk_write_queue` 的内存账本**：`ip_append_data()` 按页片段挂到 `sk_write_queue`，总长度受 `sk_sndbuf` 限制；未设置 `UDP_CORK` 前若数据超过路径 MTU，会在 `ip_finish_skb()` 时被 IP 层分片，不要以为 cork 能绕过 PMTU；
- **`MSG_MORE` 是 per-call**：写多个片段时每次都要带 `MSG_MORE`，最后一次不带才会 flush；`UDP_CORK` 是 per-socket 状态，`setsockopt` 为 0 时不管 `MSG_MORE` 都会 flush；
- **异常路径**：`ip_append_data()` 出错时 `udp_flush_pending_frames()` 清空 pending 并释放已挂 skb，应用看到 `ENOBUFS` 或 `EMSGSIZE`；`MSG_PROBE`（用于路径探测）不会真正发送；
- **与 GSO 的关系**：`UDP_SEGMENT`（每次 `sendmsg` 必须 ≤ 64KB 且按 gso_size 对齐）与 cork 是两套机制，不要在同一 socket 上同时依赖二者构造大包；GSO 大包走 `ip_make_skb()` 一次构造，而 cork 是多次追加。

## Error Queue and ICMP Delivery

UDP 无连接，收到 ICMP 差错时无法靠重传恢复，内核按“四元组反查 socket → 区分隧道 socket → 按 `IP_RECVERR` 决定是否入错误队列”处理：

```c
// net/ipv4/udp.c
int udp_err(struct sk_buff *skb, u32 info)
{
	const struct iphdr *iph = (const struct iphdr *)skb->data;
	const int type = icmp_hdr(skb)->type;
	const int code = icmp_hdr(skb)->code;
	struct net *net = dev_net(skb->dev);
	struct inet_sock *inet;
	bool tunnel = false;
	struct udphdr *uh;
	struct sock *sk;
	int harderr;
	int err;

	uh = (struct udphdr *)(skb->data + (iph->ihl << 2));
	sk = __udp4_lib_lookup(net, iph->daddr, uh->dest,
			       iph->saddr, uh->source, skb->dev->ifindex,
			       inet_sdif(skb), NULL);

	if (!sk || READ_ONCE(udp_sk(sk)->encap_type)) {
		/* No socket for error: try tunnels before discarding */
		if (static_branch_unlikely(&udp_encap_needed_key)) {
			sk = __udp4_lib_err_encap(net, iph, uh, sk, skb, info);
			if (!sk)
				return 0;
		} else
			sk = ERR_PTR(-ENOENT);

		if (IS_ERR(sk)) {
			__ICMP_INC_STATS(net, ICMP_MIB_INERRORS);
			return PTR_ERR(sk);
		}

		tunnel = true;
	}

	err = 0;
	harderr = 0;
	inet = inet_sk(sk);

	switch (type) {
	default:
	case ICMP_TIME_EXCEEDED:
		err = EHOSTUNREACH;
		break;
	case ICMP_SOURCE_QUENCH:
		goto out;
	case ICMP_PARAMETERPROB:
		err = EPROTO;
		harderr = 1;
		break;
	case ICMP_DEST_UNREACH:
		if (code == ICMP_FRAG_NEEDED) { /* Path MTU discovery */
			ipv4_sk_update_pmtu(skb, sk, info);
			if (READ_ONCE(inet->pmtudisc) != IP_PMTUDISC_DONT) {
				err = EMSGSIZE;
				harderr = 1;
				break;
			}
			goto out;
		}
		err = EHOSTUNREACH;
		if (code <= NR_ICMP_UNREACH) {
			harderr = icmp_err_convert[code].fatal;
			err = icmp_err_convert[code].errno;
		}
		break;
	case ICMP_REDIRECT:
		ipv4_sk_redirect(skb, sk);
		goto out;
	}

	/*
	 *      RFC1122: OK.  Passes ICMP errors back to application, as per
	 *	4.1.3.3.
	 */
	if (tunnel) {
		/* ...not for tunnels though: we don't have a sending socket */
		if (udp_sk(sk)->encap_err_rcv)
			udp_sk(sk)->encap_err_rcv(sk, skb, err, uh->dest, info,
						  (u8 *)(uh+1));
		goto out;
	}
	if (!inet_test_bit(RECVERR, sk)) {
		if (!harderr || sk->sk_state != TCP_ESTABLISHED)
			goto out;
	} else
		ip_icmp_error(sk, skb, err, uh->dest, info, (u8 *)(uh+1));

	sk->sk_err = err;
	sk_error_report(sk);
out:
	return 0;
}
```

逐段读：

1. **反查键是内层 IP 四元组 + 入接口**，不是 ICMP 外层源地址；NAT/多宿主环境下若内层地址被改写，反查可能失效并落到 `__udp4_lib_err_encap()`，让隧道自己用 `encap_err_rcv` 处理（VXLAN/Geneve 就是这样把 ICMP 差错映射到 inner flow 的）；
2. **`ICMP_FRAG_NEEDED` 先更新 PMTU**：`ipv4_sk_update_pmtu()` 写路由异常缓存；只有 `IP_PMTUDISC_DONT` 之外才返回 `EMSGSIZE` 且标记 `harderr`；UDP 应用若用 `sendmsg()` + `IP_PMTUDISC_DO`，下一次发送会依据新 MTU 分片或失败，`IP_PMTUDISC_PROBE` 用于探测；
3. **`IP_RECVERR` 打开才入错误队列**：`ip_icmp_error()` 克隆 skb 写入 `sk_error_queue`，`sk_err` 与 `sk_error_report()` 唤醒 `poll()/epoll` 的 `POLLERR`；没有 `IP_RECVERR` 时，内核对非 hard error 或未连接 socket 直接 `goto out` 返回，连 `sk_err` 都不写；只有 `IP_RECVERR` 打开或 connected UDP 的 hard error 才写 `sk_err` 并唤醒等待者；
4. **错误队列的消费**：`recvmsg(fd, &msg, MSG_ERRQUEUE)` 返回 `sock_extended_err`（在 `msg_control` 的 `IP_RECVERR` 控制消息里），`ee_origin=SO_EE_ORIGIN_ICMP`、`ee_type/code`、`ee_info`（PMTU 时是 MTU）、`ee_data`；每个错误消息还带原始 payload 前缀，应用不必再 `recv()` 数据；
5. **`UDP_NO_CHECK6_RX/TX` 与 `IPV6_RECVERR`**：IPv6 错误队列由 `ipv6_recv_error()` 构造，origin 是 `SO_EE_ORIGIN_ICMP6`；IPv6 没有 IP 头校验和，错误队列依赖 ICMPv6 内层 8 字节，若内层是分片首片缺端口，差错无法定位 socket，内核直接丢弃；
6. **观测**：`ss -uapn` 的 `sk_err` 不易看到具体错误，用 `nstat -az UdpInErrors IcmpInDestUnreachs IcmpInTimeExceeded`；`strace -e recvmsg` 看到 `MSG_ERRQUEUE` 才能确认应用在读错误；`bpftrace` 可挂 `udp_err` kprobe 打印 `type/code/info`。

<div style="text-align: center;">

![UDP P2：封装 demux、GRO、cork 与错误队列](../img/linux-net-udp-p2.svg)

</div>

<p style="text-align: center;">图 2. UDP P2 深化：封装 socket 的 `encap_rcv` 旁路与 FOU/GUE、GRO/GSO 的合并与分段、cork/MSG_MORE 的 pending 队列，以及 `udp_err` 按 `IP_RECVERR` 入错误队列/唤醒 socket 的路径。</p>

## SO_REUSEPORT BPF

`SO_REUSEPORT` 让多个 socket 绑定同一 (proto, addr, port)，内核在 `udp4_lib_lookup2()` 命中 reuseport 组后调用 `reuseport_select_sock()` 选一个。默认按四元组哈希取模，开启 BPF 后由程序决定：

```c
// net/core/sock_reuseport.c
struct sock *reuseport_select_sock(struct sock *sk,
				   u32 hash,
				   struct sk_buff *skb,
				   int hdr_len)
{
	struct sock_reuseport *reuse;
	struct bpf_prog *prog;
	struct sock *sk2 = NULL;
	u16 socks;

	rcu_read_lock();
	reuse = rcu_dereference(sk->sk_reuseport_cb);

	/* if memory allocation failed or add call is not yet complete */
	if (!reuse)
		goto out;

	prog = rcu_dereference(reuse->prog);
	socks = READ_ONCE(reuse->num_socks);
	if (likely(socks)) {
		/* paired with smp_wmb() in __reuseport_add_sock() */
		smp_rmb();

		if (!prog || !skb)
			goto select_by_hash;

		if (prog->type == BPF_PROG_TYPE_SK_REUSEPORT)
			sk2 = bpf_run_sk_reuseport(reuse, sk, prog, skb, NULL, hash);
		else
			sk2 = run_bpf_filter(reuse, socks, prog, skb, hdr_len);

select_by_hash:
		/* no bpf or invalid bpf result: fall back to hash usage */
		if (!sk2)
			sk2 = reuseport_select_sock_by_hash(reuse, hash, socks);
	}

out:
	rcu_read_unlock();
	return sk2;
}
```

两种 BPF attach 方式对应不同程序类型：

- **`SO_ATTACH_REUSEPORT_CBPF`**：经典 BPF 程序，返回值是 `0..num_socks-1` 的索引，`run_bpf_filter()` 用索引从组里取 socket；返回值非法时走 `select_by_hash()` 兜底。适合简单策略（按源 IP/端口位运算选编号），没有 helper，不能做 map 查表；
- **`SO_ATTACH_REUSEPORT_EBPF`**（或 `BPF_PROG_TYPE_SK_REUSEPORT` + `bpf_sk_reuseport`）：程序上下文是 `struct sk_reuseport_md`，可访问 `skb`、`hash`、`sk`（当前 socket）、`migrating_sk`；通过 `bpf_sk_select_reuseport()` 从 sockmap 里选 socket，或直接返回 `SK_PASS` 选择 `md->sk`；返回 `SK_DROP` 表示拒绝该包（`bpf_run_sk_reuseport()` 返回 `ERR_PTR(-ECONNREFUSED)`，`__udp4_lib_lookup2()` 视为未命中继续查其他 socket 或回 ICMP port unreachable）；
- **attach 时机**：`reuseport_attach_prog()` 要求 socket 已绑定 `SO_REUSEPORT`（或 unhashed 但 `sk_reuseport=1` 时先 `reuseport_alloc()`）；`SO_ATTACH_REUSEPORT_EBPF`/CBPF 通过 `reuseport_attach_prog()` 挂到共享的 `reuse->prog`，改组内任一 socket 都会替换整组程序；关闭 socket 后 `reuseport_detach_prog()` 释放。

经典用法：

```bash
# 1) 同一进程创建 N 个 socket，均设 SO_REUSEPORT，BPF 前每个 socket 独立收包
# 2) 用 bpftool 加载 SK_REUSEPORT 程序并 attach：
bpftool prog load reuseport.o /sys/fs/bpf/reuseport type sk_reuseport
bpftool map update pinned /sys/fs/bpf/reuseport_map key 0 0 0 0 value 0 0 0 0
# 3) 注意：SO_ATTACH_REUSEPORT_EBPF 只能 attach 到单 socket 的 fd，由内核替换 reuse->prog
```

常见坑：

- **CBPF 索引越界**：返回 `>= num_socks` 时立刻 fallback 哈希，不报错，容易误以为策略生效；用 `bpftool prog tracelog` 或 `perf trace` 观察；
- **sk_reuseport 与 connect() 冲突**：connected UDP socket 在 reuseport 组里查表时要先匹配四元组，BPF 只能影响未连接 socket 的选路；
- **INCOMING_CPU 约束**：`reuseport_select_sock_by_hash()` 会跳过 `TCP_ESTABLISHED` 状态的 socket（UDP 多数是 `TCP_CLOSE`，不受影响；但某些 local connected 场景需注意）；
- **内核要求同 uid**：reuseport 组默认只允许同一 euid 的 socket 加入（`reuseport_add_sock` 检查 `uid_eq`），不同用户服务共用端口需要 `SO_REUSEPORT` + `net.ipv4.ip_unprivileged_port_start` 或 root 启动协调；
- **观测**：`ss -uapn 'sport = :PORT'` 看组内 socket 与 Recv-Q 分布；`bpftool prog show type sk_reuseport` 看已加载程序；`/proc/net/udp` 的 `ref` 计数与 `nstat UdpInDatagrams` 对不上时优先怀疑 BPF 返回 `SK_DROP`。


## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [network 收发主线](/docs/CS/OS/Linux/net/network.md)
- [SKB 内存模型](/docs/CS/OS/Linux/net/SKB.md)
- [IP 层与分片](/docs/CS/OS/Linux/net/IP.md)
- [socket 队列与唤醒](/docs/CS/OS/Linux/net/socket.md)
- [NAPI 与 GRO](/docs/CS/OS/Linux/net/NAPI.md)
- [ICMP 与错误队列](/docs/CS/OS/Linux/net/ICMP.md)
- [Virtual：VXLAN/Geneve 封装](/docs/CS/OS/Linux/net/Virtual.md)
- [Socket 队列与内存](/docs/CS/OS/Linux/net/modern/SocketQueue.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
3. [RFC 6936 — Applicability Statement for UDP](https://www.rfc-editor.org/rfc/rfc6936)
4. [Linux kernel documentation — IP Sysctl](https://docs.kernel.org/networking/ip-sysctl.html)
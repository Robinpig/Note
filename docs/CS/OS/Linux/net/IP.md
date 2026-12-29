## Introduction

IPv4 层只做三件事：**校验一个包、决定它去哪里、把它交给下一个处理者**。它不理解 TCP 的序号，也不关心 UDP 的端口，只盯着 IP 头里的地址、协议号、TTL、分片字段和路由结果。理解这一层的关键，是把“本机接收”“转发”“本机发送”看成三条在路由查询处分开、又在输出函数处汇合的路径。

版本基线：**Linux v7.2.7**。本页源码片段均取自对应文件，省略与主线无关的统计、错误清理和锁细节。

| 你看到的现象 | IP 层先问的问题 | 本页位置 / 延伸 |
| --- | --- | --- |
| 包到了本机却没进 socket | 校验过了吗？`dst_input` 判成本机了吗？ | Receive Path、Local Delivery |
| 开了转发但包没过去 | TTL 是否为 1？路由是否给出转发项？forward hook 是否放行？ | Forwarding |
| 大包发不出去、对端不通 | 路径 MTU 多少？DF 是否置位？是否触发了分片？ | Transmit Path、Fragmentation |
| 分片包偶尔丢、重传怪异 | 重组队列是否超时、重叠或内存超限？ | Fragmentation and Reassembly |

![IPv4 生命周期：接收分叉与发送收敛](../img/linux-net-ip-path.svg)

图 1. IPv4 生命周期：接收从 `ip_rcv` 校验后进 `PRE_ROUTING`，路由结果决定本机、转发或丢弃；发送从传输层进入 `ip_local_out`，经 `LOCAL_OUT`、`POST_ROUTING`、MTU/分片后交给邻居与 qdisc。

## Packet Layout and Invariants

IPv4 头最短 20 字节，最长 60 字节（`ihl` 以 4 字节为单位），后面才是载荷；选项使头变长，也让所有解析代码都必须先确认“线性区里至少有 `ihl * 4` 字节”。核心字段都在 `struct iphdr` 里：

```c
// include/uapi/linux/ip.h（Linux v7.2.7）
struct iphdr {
#if defined(__LITTLE_ENDIAN_BITFIELD)
	__u8	ihl:4,
		version:4;
#elif defined (__BIG_ENDIAN_BITFIELD)
	__u8	version:4,
		ihl:4;
#else
#error	"Please fix <asm/byteorder.h>"
#endif
	__u8	tos;
	__be16	tot_len;
	__be16	id;
	__be16	frag_off;
	__u8	ttl;
	__u8	protocol;
	__sum16	check;
	__struct_group(/* no tag */, addrs, /* no attrs */,
		__be32	saddr;
		__be32	daddr;
	);
	/*The options start here. */
};
```

记住几个不变量，后面所有分支都围绕它们展开：

- **`tot_len` 大于等于 `ihl * 4`**，且不能超过 `skb->len`；链路层可能给短帧补零，IP 层会用 `pskb_trim_rcsum()` 裁回 `tot_len`。
- **`id` 与 `frag_off`** 只在分片时才有意义；发送端在 DF 置位时仍可能填 `id`，但不能据此假设一定有分片。
- **首部校验和只覆盖 IP 头**，不覆盖载荷；传输层校验和还要加伪首部（源/目的地址、协议号、长度）。
- **`protocol` 不是“下一个 IP 头”**（IPv6 才把扩展头也编码在 Next Header 里），IPv4 的选项已经包含在 IP 头内，`protocol` 直接交给 `inet_protos[]`。
- **`ttl` 每经过一个路由器减一**，到 0 必须丢并回 ICMP Time Exceeded。

`ip_summed` 在 `sk_buff` 上记录校验和状态：`CHECKSUM_NONE` 表示软件还没验，`CHECKSUM_UNNECESSARY` 表示硬件或前面已验证，`CHECKSUM_COMPLETE` 表示硬件给了完整校验和，`CHECKSUM_PARTIAL` 表示还差传输层部分由硬件补。IP 层自己只检查首部校验和，传输层校验和通常延迟到真正要交付或拷贝时才算，避免白算被丢弃的包。

## Receive Path

### Validate and Trim

收包入口 `ip_rcv()` 很薄：先过 `ip_rcv_core()` 做无状态校验，再进 `PRE_ROUTING` hook。`ip_rcv_core()` 里最值得看的是顺序——先确认包不是 `PACKET_OTHERHOST`，再 `skb_share_check()` 处理克隆共享，再连续两次 `pskb_may_pull()` 保证头和选项都在线性区，然后校验版本、头长、校验和与总长：

```c
// net/ipv4/ip_input.c（Linux v7.2.7，ip_rcv_core 节选）
	drop_reason = SKB_DROP_REASON_NOT_SPECIFIED;
	if (!pskb_may_pull(skb, sizeof(struct iphdr)))
		goto inhdr_error;

	iph = ip_hdr(skb);

	if (iph->ihl < 5 || iph->version != 4)
		goto inhdr_error;

	BUILD_BUG_ON(IPSTATS_MIB_ECT1PKTS != IPSTATS_MIB_NOECTPKTS + INET_ECN_ECT_1);
	BUILD_BUG_ON(IPSTATS_MIB_ECT0PKTS != IPSTATS_MIB_NOECTPKTS + INET_ECN_ECT_0);
	BUILD_BUG_ON(IPSTATS_MIB_CEPKTS != IPSTATS_MIB_NOECTPKTS + INET_ECN_CE);
	__IP_ADD_STATS(net,
		       IPSTATS_MIB_NOECTPKTS + (iph->tos & INET_ECN_MASK),
		       max_t(unsigned short, 1, skb_shinfo(skb)->gso_segs));

	if (!pskb_may_pull(skb, iph->ihl*4))
		goto inhdr_error;

	iph = ip_hdr(skb);

	if (unlikely(ip_fast_csum((u8 *)iph, iph->ihl)))
		goto csum_error;

	len = iph_totlen(skb, iph);
	if (skb->len < len) {
		drop_reason = SKB_DROP_REASON_PKT_TOO_SMALL;
		__IP_INC_STATS(net, IPSTATS_MIB_INTRUNCATEDPKTS);
		goto drop;
	} else if (len < (iph->ihl*4))
		goto inhdr_error;

	if (pskb_trim_rcsum(skb, len)) {
		__IP_INC_STATS(net, IPSTATS_MIB_INDISCARDS);
		goto drop;
	}
```

几个细节体现了“少拷贝、晚拷贝”的原则：

- `pskb_may_pull()` 只在头不在线性区时把页片段拉进 head；正常网卡收包头本身就在线性区，几乎不触发拷贝。
- `pskb_trim_rcsum()` 既有裁剪，也会在需要时调整校验和状态；以太网最小帧填充的零头在这里被去掉。
- 校验通过后 `skb->transport_header = skb->network_header + iph->ihl * 4`，后续 UDP/TCP 直接通过偏移取头，不用重新解析 IP。
- `IPCB(skb)` 被清零并记录入接口 `iif`；这是 IPv4 控制块的起点，后面路由、选项、转发标记都写在这里。
- 如果包已经被 early demux 预取了 socket（`skb_sk_is_prefetched()`），此时不会执行 `skb_orphan()`，否则会丢掉预取的 socket 归属。

### Route Lookup and Early Demux

通过 `PRE_ROUTING` 后，`ip_rcv_finish_core()` 要拿到一个 `dst_entry`，否则 `dst_input()` 无法决定把包交给谁。这里有一段重要的快速路径：若 skb 已经有 socket/dst，或者 TCP/UDP 能通过四元组直接找到已建连的 socket，就跳过完整路由查找，把路由缓存挂到 skb 上。

```c
// net/ipv4/ip_input.c（Linux v7.2.7，ip_rcv_finish_core 节选）
	if (READ_ONCE(net->ipv4.sysctl_ip_early_demux) &&
	    !skb_dst(skb) &&
	    !skb->sk &&
	    !ip_is_fragment(iph)) {
		switch (iph->protocol) {
		case IPPROTO_TCP:
			if (READ_ONCE(net->ipv4.sysctl_tcp_early_demux)) {
				tcp_v4_early_demux(skb);
				iph = ip_hdr(skb);
			}
			break;
		case IPPROTO_UDP:
			if (READ_ONCE(net->ipv4.sysctl_udp_early_demux)) {
				drop_reason = udp_v4_early_demux(skb);
				if (unlikely(drop_reason))
					goto drop_error;
				iph = ip_hdr(skb);
			}
			break;
		}
	}

	if (!skb_valid_dst(skb)) {
		drop_reason = ip_route_input_noref(skb, iph->daddr, iph->saddr,
						   ip4h_dscp(iph), dev);
		if (unlikely(drop_reason))
			goto drop_error;
	}
```

early demux 不是“提前转发”，而是**提前绑定归属**：命中 socket 后，后面本机交付可以直接用 `skb->sk`，省掉一次协议层哈希查找。路由查找本身分入向 `ip_route_input_noref()` 和出向 `ip_route_output_flow()`，查的是 FIB（Forwarding Information Base），细节见 [Route](/docs/CS/OS/Linux/net/Route.md)。路由结果最终写到 `skb_dst(skb)`，`dst_entry` 里带一个 `input` 或 `output` 回调：

- 入向路由类型是 `RTN_LOCAL`：`dst->input = ip_local_deliver`；
- 是普通转发项：`dst->input = ip_forward`；
- 是 `RTN_BROADCAST` / `RTN_MULTICAST` / 组播特殊项：走对应的本地或转发处理；
- 不可达、被策略拒绝或源地址校验（`rp_filter`）失败：直接丢，统计增加。

`dst_input(skb)` 只是调用 `skb_dst(skb)->input(skb)`，所以阅读时不要把“查路由”和“执行路由结果”混在一起。

### Local Delivery

本机交付的入口是 `ip_local_deliver()`。它先处理分片，再过 `LOCAL_IN` hook，最后把 IP 头摘掉按 `protocol` 分发给传输层：

```c
// net/ipv4/ip_input.c（Linux v7.2.7）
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

`ip_local_deliver_finish()` 先确认页片段没有被别的 socket 持有（`skb_orphan_frags_rx()`），再把 `skb->data` 向前推过 IP 头，然后用 `ip_protocol_deliver_rcu()` 查 `inet_protos[protocol]`：

- 命中 TCP / UDP / ICMP 等注册协议，调用 `ipprot->handler(skb)`；返回负数表示“重新按另一个协议号投递”（比如 UDP 封装里解出的内层协议），会 `goto resubmit`。
- 没注册协议，但有 raw socket 接收：交给 raw socket，计数 `InDelivers`。
- 都没有：发 ICMP Protocol Unreachable，丢包，计数 `InUnknownProtos`。
- 处理前还会执行 XFRM 入向策略检查；未启用 IPsec 时这一步几乎没有额外开销，但代码路径在。

**注意**：这里走的是 RCU 读锁，handler 不能睡眠；真正的 socket 入队、唤醒等耗时操作在后面由协议层自己控制上下文。这也是为什么 IP 层看起来“短”，大部分状态都在传输层与 socket 里。

### Forwarding

如果路由结果不是本机而是转发，`dst_input()` 调 `ip_forward()`。它比本机交付多出几道闸门：**LRO/skb 归属检查、XFRM 转发策略、TTL、MTU/DF、netfilter FORWARD**。核心片段如下：

```c
// net/ipv4/ip_forward.c（Linux v7.2.7，ip_forward 节选）
	if (!xfrm4_policy_check(NULL, XFRM_POLICY_FWD, skb)) {
		SKB_DR_SET(reason, XFRM_POLICY);
		goto drop;
	}

	if (IPCB(skb)->opt.router_alert && ip_call_ra_chain(skb))
		return NET_RX_SUCCESS;

	skb_forward_csum(skb);
	net = dev_net(skb->dev);

	if (ip_hdr(skb)->ttl <= 1)
		goto too_many_hops;

	if (!xfrm4_route_forward(skb)) {
		SKB_DR_SET(reason, XFRM_POLICY);
		goto drop;
	}

	rt = skb_rtable(skb);

	if (opt->is_strictroute && rt->rt_uses_gateway)
		goto sr_failed;

	__IP_INC_STATS(net, IPSTATS_MIB_OUTFORWDATAGRAMS);

	IPCB(skb)->flags |= IPSKB_FORWARDED;
	mtu = ip_dst_mtu_maybe_forward(&rt->dst, true);
	if (ip_exceeds_mtu(skb, mtu)) {
		IP_INC_STATS(net, IPSTATS_MIB_FRAGFAILS);
		icmp_send(skb, ICMP_DEST_UNREACH, ICMP_FRAG_NEEDED,
			  htonl(mtu));
		SKB_DR_SET(reason, PKT_TOO_BIG);
		goto drop;
	}

	/* We are about to mangle packet. Copy it! */
	if (skb_cow(skb, LL_RESERVED_SPACE(rt->dst.dev)+rt->dst.header_len))
		goto drop;
	iph = ip_hdr(skb);

	/* Decrease ttl after skb cow done */
	ip_decrease_ttl(iph);

	return NF_HOOK(NFPROTO_IPV4, NF_INET_FORWARD,
		       net, NULL, skb, skb->dev, rt->dst.dev,
		       ip_forward_finish);
```

顺序里有几个工程含义：

1. **`skb_forward_csum()` 和入口检查在 TTL 之前**：转发包不是发给本机 socket 的，LRO、router alert、`skb->sk` 等本机语义要先处理掉；校验和状态也在改 TTL 前降级为可由后续 checksum 重新计算的状态。
2. **先 TTL 再改包**：TTL 到 1 时不需要拷贝 skb，直接回 ICMP 并丢；避免为注定丢弃的包做 COW。
3. **`skb_cow()` 发生在 TTL 修改之前**：转发可能要改 IP 头（TTL、选项、重定向），如果 skb 被 clone 共享，必须先复制头或数据，避免改到别的引用者。
4. **`IP_FORWARD` 在 TTL 递减后、`ip_forward_finish` 之前**：iptables/nftables 的 FORWARD 链看到的是已经递减过 TTL 的包；之后 `ip_forward_finish` 才调用 `dst_output()` 进入输出路径。
5. **不重新查路由的情况**：`xfrm4_route_forward()` 和策略路由可能更新 dst；`ip_forward_options()` 处理源路由、记录路由等选项。

转发路径的入口是 `ip_forward`，出口仍然是 `dst_output → ip_output → POST_ROUTING → ip_finish_output`，因此**转发包和本机发出的包在输出半段共享同一套 MTU、分片、邻居和 qdisc 逻辑**。

## Transmit Path

### Transport to IP

传输层有两个常见入口，最终都生成带 IP 头的 skb 并调用 `ip_local_out()`：

- **TCP** 调 `ip_queue_xmit()`。`__ip_queue_xmit()` 先检查 skb 是否已有路由（`skb_rtable(skb)`），没有就查 `sk_dst_cache` 或 `ip_route_output_flow()`；然后 `skb_push(sizeof(struct iphdr))` 预留 IP 头空间，填版本、头长、TOS、DF、TTL、协议号、源/目的地址，再进入 `ip_local_out()`。
- **UDP** 多走 `ip_send_skb()`：非 cork 时 `ip_make_skb()` 生成一个完整 skb；cork 时先 `ip_append_data()` 把数据挂在 socket 的写队列，最后 `ip_finish_skb()` 合并。详见 [UDP](/docs/CS/OS/Linux/net/UDP.md)。
- **原始套接字 / 隧道** 可能自己构造 IP 头，再调用 `ip_local_out()` 或 `ip_send_skb()`；关键约定是进入 IP 层前 `skb->data` 指向 IP 头，`skb->network_header` 指向同一位置。

```c
// net/ipv4/ip_output.c（Linux v7.2.7，__ip_queue_xmit 节选）
	rt = dst_rtable(__sk_dst_check(sk, 0));
	if (!rt) {
		inet_sk_init_flowi4(inet, fl4);
		fl4->flowi4_dscp = inet_dsfield_to_dscp(tos);
		rt = ip_route_output_flow(net, fl4, sk);
		if (IS_ERR(rt))
			goto no_route;
		sk_setup_caps(sk, &rt->dst);
	}
	skb_dst_set_noref(skb, &rt->dst);

	skb_push(skb, sizeof(struct iphdr) + (inet_opt ? inet_opt->opt.optlen : 0));
	skb_reset_network_header(skb);
	iph = ip_hdr(skb);
	*((__be16 *)iph) = htons((4 << 12) | (5 << 8) | (tos & 0xff));
	if (ip_dont_fragment(sk, &rt->dst) && !skb->ignore_df)
		iph->frag_off = htons(IP_DF);
	else
		iph->frag_off = 0;
	iph->ttl      = ip_select_ttl(inet, &rt->dst);
	iph->protocol = sk->sk_protocol;
	ip_copy_addrs(iph, fl4);
```

`skb_push()` 只移动 `data` 指针，不拷贝载荷；这正是 `sk_buff` 头空间预留存在的理由。`ip_select_ident_segs()` 则按 GSO 段数分配 IP ID——同一个 GSO 大包拆成多个段时会共享或递增 ID，避免分片后 ID 冲突。

### LOCAL_OUT and Output

`ip_local_out()` 只有很薄的一层，但它是**本机发出包的第一道正式关卡**：填总长、重算 IP 首部校验和、处理 L3 master（VRF）后进入 `LOCAL_OUT` hook，再调用 `dst_output()`。

```c
// net/ipv4/ip_output.c（Linux v7.2.7）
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
		       net, sk, skb, NULL, skb_dst_dev(skb),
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

`nf_hook()` 返回 1 表示“hook 没消费包，继续走原来的 okfn”，所以 `ip_local_out()` 会再调一次 `dst_output()`。`dst_output()` 实际执行 `skb_dst(skb)->output(net, sk, skb)`，普通单播是 `ip_output()`：

```c
// net/ipv4/ip_output.c（Linux v7.2.7，ip_output 节选）
	dev = skb_dst_dev_rcu(skb);
	skb->dev = dev;
	skb->protocol = htons(ETH_P_IP);

	ret_val = NF_HOOK_COND(NFPROTO_IPV4, NF_INET_POST_ROUTING,
				net, sk, skb, indev, dev,
				ip_finish_output,
				!(IPCB(skb)->flags & IPSKB_REROUTED));
```

`ip_output()` 会在 `POST_ROUTING` 前把出口设备写进 `skb->dev`，这样 hook 与后续 qdisc/驱动看到的是同一个 `net_device`。注意 `NF_HOOK_COND` 的条件：如果包已经被重新路由（NAT 改了目的地址），`IPSKB_REROUTED` 为真，就不再重复走一次 `POST_ROUTING`，避免死循环或重复 NAT。

### MTU, GSO and Fragmentation

`ip_finish_output()` 是“直发还是分片”的分叉点。核心判断只有三行：先跑 cgroup egress BPF；然后看是否 GSO；若超过 MTU 或路由记录了更小的 `frag_max_size`，进 `ip_fragment()`，否则直接 `ip_finish_output2()`。

```c
// net/ipv4/ip_output.c（Linux v7.2.7）
static int __ip_finish_output(struct net *net, struct sock *sk, struct sk_buff *skb)
{
	unsigned int mtu;

	mtu = ip_skb_dst_mtu(sk, skb);
	if (skb_is_gso(skb))
		return ip_finish_output_gso(net, sk, skb, mtu);

	if (skb->len > mtu || IPCB(skb)->frag_max_size)
		return ip_fragment(net, sk, skb, mtu, ip_finish_output2);

	return ip_finish_output2(net, sk, skb);
}
```

这里有三个容易混淆的“大小”：

- **`skb->len`** 是当前 skb 的实际长度；GSO skb 的 `len` 可以是多个段的合计。
- **`ip_skb_dst_mtu()`** 才是路径 MTU：可能来自路由的 `rt_pmtu`、接口 MTU、metrics，甚至 PMTU 发现学到的更小值。
- **`IPCB(skb)->frag_max_size`** 是“原包实际需要多大的分片上限（如隧道外层 MTU 限制）”的显式备注；非零时即使 `skb->len <= mtu`，也可能必须分片。

GSO 的路径是 `ip_finish_output_gso()`：调用 `skb_gso_segment()` 按 `features` 拆成多个 skb，然后每个段再走 `ip_fragment()`，最后交 `ip_finish_output2`。也就是说**软件 GSO 并不是直接把大包交给网卡**，而是协议栈先按设备能力分段；设备支持 TSO/UDP GSO 时则可能一直保留到驱动层。GSO 与 `skb_shared_info` 的 `gso_size/gso_segs/gso_type` 直接相关，见 [SKB](/docs/CS/OS/Linux/net/SKB.md)。

`ip_fragment()` 对 DF 的处理非常直接：

```c
// net/ipv4/ip_output.c（Linux v7.2.7，ip_fragment 节选）
	if ((iph->frag_off & htons(IP_DF)) == 0)
		return ip_do_fragment(net, sk, skb, output);

	if (unlikely(!skb->ignore_df ||
		     (IPCB(skb)->frag_max_size &&
		      IPCB(skb)->frag_max_size > mtu))) {
		IP_INC_STATS(net, IPSTATS_MIB_FRAGFAILS);
		icmp_send(skb, ICMP_DEST_UNREACH, ICMP_FRAG_NEEDED,
			  htonl(mtu));
		kfree_skb(skb);
		return -EMSGSIZE;
	}

	return ip_do_fragment(net, sk, skb, output);
```

`DF=0` 允许本地分片；`DF=1` 且包超 MTU 时，本机发送通常回 `ICMP Frag Needed`（带 MTU 值）并丢包，让对端把 MTU 降下来——这就是 PMTUD。若 `skb->ignore_df` 为真（例如某些隧道为了不再嵌套分片而显式允许本地分片），即使 DF 置位也可以分，但只限于 `frag_max_size <= mtu` 的情形。

### Neighbor Handoff

通过 MTU 关卡后，`ip_finish_output2()` 负责把 IP 包交到二层。它先检查 `skb_headroom()` 是否足够容纳链路层的 `hh_len = LL_RESERVED_SPACE(dev)`，不够则 `skb_expand_head()` 扩展头空间；随后处理轻量隧道（`lwtunnel_xmit_redirect()`）或查找邻居 `ip_neigh_for_gw(rt, skb, &is_v6gw)`，最后调 `neigh_output()`：

```c
// net/ipv4/ip_output.c（Linux v7.2.7，ip_finish_output2 节选）
	if (unlikely(skb_headroom(skb) < hh_len && dev->header_ops)) {
		skb = skb_expand_head(skb, hh_len);
		if (!skb)
			return -ENOMEM;
	}

	if (lwtunnel_xmit_redirect(dst->lwtstate)) {
		int res = lwtunnel_xmit(skb);

		if (res != LWTUNNEL_XMIT_CONTINUE)
			return res;
	}

	rcu_read_lock();
	neigh = ip_neigh_for_gw(rt, skb, &is_v6gw);
	if (!IS_ERR(neigh)) {
		int res;

		sock_confirm_neigh(skb, neigh);
		/* if crossing protocols, can not use the cached header */
		res = neigh_output(neigh, skb, is_v6gw);
		rcu_read_unlock();
		return res;
	}
```

`neigh_output()` 根据邻居是否已解析决定：已解析则 `neigh_hh_output()` 把缓存的二层头拷进 headroom 并直接 `dev_queue_xmit()`；未解析则把 skb 挂到邻居待解析队列并触发 ARP/NDP，队列满或超时会丢。邻居状态机、ARP 队列与 `hh_cache` 见 [Neighbor](/docs/CS/OS/Linux/net/Neighbor.md)。**IP 层本身不构造以太网头**，只负责把 skb 交到“下一跳”的正确邻居对象上。

## Fragmentation and Reassembly

IPv4 分片字段只有 16 位 `frag_off`：低 13 位是“以 8 字节为单位的偏移”，高位是 `MF`（More Fragments）和 `DF`（Don't Fragment）。这意味着**除最后一个分片外，每个分片的载荷长度必须是 8 的倍数**，`ip_frag_next()` 里的 `len &= ~7` 就是为此。

发送端 `ip_frag_next()` 的逻辑可以概括为“按 MTU 减 IP 头得到每片上限，再按 8 字节对齐切”；它为新片分配 skb、复制 IP 头与选项、复制一块数据，并填 `offset >> 3`、`MF`、`tot_len`，重新计算首部校验和。`ip_fraglist_init()` / `ip_fraglist_prepare()` 则用于把已有 `frag_list` 链式切片，减少大包复制。

接收端 `ip_defrag()` 用五元组 `(saddr, daddr, id, protocol, vif)` 找重组队列 `ipq`，每个队列是一棵按偏移排序的红黑树（`rbnode` 与 `skb->dev` 复用联合体，源码注释里专门提醒了这个别名问题）。`ip_frag_queue()` 的入口判断决定了重组是否安全：

```c
// net/ipv4/ip_fragment.c（Linux v7.2.7，ip_frag_queue 节选）
	offset = ntohs(ip_hdr(skb)->frag_off);
	flags = offset & ~IP_OFFSET;
	offset &= IP_OFFSET;
	offset <<= 3;		/* offset is in 8-byte chunks */
	ihl = ip_hdrlen(skb);

	end = offset + skb->len - skb_network_offset(skb) - ihl;

	if ((flags & IP_MF) == 0) {
		if (end < qp->q.len ||
		    ((qp->q.flags & INET_FRAG_LAST_IN) && end != qp->q.len))
			goto discard_qp;
		qp->q.flags |= INET_FRAG_LAST_IN;
		qp->q.len = end;
	} else {
		if (end&7) {
			end &= ~7;
			if (skb->ip_summed != CHECKSUM_UNNECESSARY)
				skb->ip_summed = CHECKSUM_NONE;
		}
		if (end > qp->q.len) {
			if (qp->q.flags & INET_FRAG_LAST_IN)
				goto discard_qp;
			qp->q.len = end;
		}
	}
```

几个关键行为：

- **完整条件**：收到首片（偏移 0）、尾片（MF=0），且已收字节数 `meat == len`，才触发 `ip_frag_reasm()`。
- **重叠分片**：`inet_frag_queue_insert()` 返回 `IPFRAG_DUP` 或重叠错误时，直接丢弃整个队列并统计 `ReasmOverlaps`；这是防重叠攻击的关键策略。
- **超时与准入**：每个队列挂定时器，默认 `ipfrag_time`（30 秒）；`ipfrag_max_dist` 用来判断同一源站的 IP ID 是否跳得太远，异常时重置队列。内存水位 `ipfrag_high_thresh` / `ipfrag_low_thresh` 在 v7.2.7 里通过 `inet_frag_find()` 做准入控制——当前分片内存超过 `high_thresh` 时不再新建队列，直接丢包；`low_thresh` 仅作为 sysctl 的上下界约束保留，旧版本的 LRU 淘汰器已不在主路径中。
- **ICMP**：重组超时会向源头发 ICMP Time Exceeded（Fragment Reassembly Timeout），但只有本机接收（`RTN_LOCAL`）才发；转发路径重组失败通常只丢包。
- **性能**：分片会让首片之外的片没有传输层头，硬件无法做五元组哈希/RSS，防火墙 conntrack 也要先重组才能识别；因此现代网络更推荐 PMTUD 或应用层分块，而不是依赖 IP 分片。

## IP Options and Special Cases

IPv4 选项（源路由、记录路由、时间戳、Router Alert 等）以 4 字节对齐跟在 `iphdr` 后面，使 `ihl > 5`。内核在 `ip_rcv_options()` 里统一编译选项：

- **`skb_cow(skb, skb_headroom(skb))`**：选项处理可能改写包头，若 skb 被共享则先复制，保证不污染其他引用者。
- **`ip_options_compile()`**：把选项解析到 `IPCB(skb)->opt`，并校验长度、类型与对齐。
- **源路由（SSRR/LSRR）**：默认 `accept_source_route` 关闭时直接丢并记 Mars 日志；开启时才按 `faddr` 转发，转发路径还会调用 `ip_forward_options()` 改写未访问的地址。
- **Router Alert（RFC 2113）**：`ip_call_ra_chain()` 遍历 `net->ipv4.ra_chain`，把带 RA 选项的包复制给监听该协议的 raw socket（如 RSVP/IGMP），不影响正常转发。

选项是**慢路径**：只要 `ihl > 5`，解析、复制、转发重写都要多走一段代码；同时选项会改变头长与分片边界，所以高吞吐场景通常建议关闭源路由、避免带选项的包。组播/广播则走另一条分支：本机发送的组播在 `ip_mc_output()` 里可能先克隆回环一份给本机监听者，再按 TTL 决定是否真正发到网络；本地回环通过 `ip_mc_finish_output()` 的 loopback 设备交付。`ip_rcv_finish_core()` 还会检查“二层广播/组播但三层是单播”的包，若接口开启 `drop_unicast_in_l2_multicast` 就丢弃，这是防跨站欺骗的常见加固项。

## Failure Points and Observability

排障时先确定“丢在 IP 层的哪一道门”，再往下层或上层追：

| 现象 | 优先看的内核计数 | 可能的代码点 | 工具 |
| --- | --- | --- | --- |
| 包到网卡但没进协议栈 | `rx_dropped`、`InDiscards` | `ip_rcv_core` 入口、`skb_share_check` | `ip -s link`、`ethtool -S` |
| 头错/校验错 | `InHdrErrors`、`InCsumErrors`、`InTruncatedPkts` | `ip_rcv_core` 校验分支 | `nstat -az IpInHdrErrors`、tcpdump |
| 无路由或策略拒绝 | `InAddrErrors`、`IpInNoRoutes`、`IpInAddrErrors` | `ip_route_input_noref` 返回错误 | `ip route get`、`ip rule`、路由调试 |
| 本机收到但没进 socket | `InDelivers`、`InUnknownProtos`、`IPTables` drop | `LOCAL_IN`、`ip_protocol_deliver_rcu` | `nstat -az IpInDelivers`、conntrack 计数 |
| 转发不通 | `InReceives` vs `OutForwDatagrams`、`InHdrErrors` | TTL、FORWARD hook、MTU/DF | `sysctl net.ipv4.ip_forward`、`nft list ruleset` |
| 大包不通、连接卡住 | `FragFails`、`FragCreates`、`ReasmFails`、`ReasmTimeout` | `ip_fragment`、`ip_defrag`、`ip_finish_output` | `ping -M do -s`、`tracepath`、tcpdump |
| 偶发重传/乱序 | `ReasmOverlaps`、`ReasmReqds` | 重组队列、重复片 | `nstat -az IpReasm*`、抓包看 IP ID |

几个容易误判的点：

- **`InNoRoutes` 增长不代表一定有转发失败**，要结合当前是主机还是路由器角色；本机发出的包没路由会记 `OutNoRoutes`，不是 `InNoRoutes`。
- **`FragFails` 既可能是 DF 包超 MTU，也可能是接收端重组队列满/超时**，要抓包看是 ICMP Frag Needed 还是分片缺失。
- **`ip_summed=CHECKSUM_PARTIAL` 的包在 tcpdump 上仍可能显示错误校验和**，因为校验和要等硬件或 `skb_checksum_help()` 才补齐；不要让抓包时的“Bad checksum”直接误导为丢包原因。
- **early demux 命中不等于跳过 netfilter**：`PRE_ROUTING` / `LOCAL_IN` 依然执行，只是减少路由与 socket 查找。
- **`rp_filter`** 在接收路由查找阶段生效，反向路由校验失败通常记 `IPSTATS_MIB_INADDRERRORS` 或 `LINUX_MIB_IPRPFILTER`，排查多网卡/非对称路由时要看它。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [network 收发主线](/docs/CS/OS/Linux/net/network.md)
- [SKB 内存模型](/docs/CS/OS/Linux/net/SKB.md)
- [Route：FIB 与策略路由](/docs/CS/OS/Linux/net/Route.md)
- [ICMP 与 PMTU](/docs/CS/OS/Linux/net/ICMP.md)
- [netfilter：hook、conntrack 与 NAT](/docs/CS/OS/Linux/net/netfilter.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
3. [RFC 1191 — Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191)
4. [Linux kernel documentation — IP Sysctl](https://docs.kernel.org/networking/ip-sysctl.html)
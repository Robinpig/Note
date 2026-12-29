## Introduction

NAT（Network Address Translation）常被误解为“在路由时顺手改一下 IP/端口”。实际上 Linux NAT 的正确理解是：

> **NAT 是 conntrack 的一个扩展：首包在 NAT hook 上决定映射并改写 `nf_conn` 的 reply tuple，之后所有包都按 conntrack 里的方向与状态位做无状态改写。**

这句话解释了几个看似矛盾的现象：

- 为什么 `iptables -t nat` 第一条 `-A POSTROUTING -j SNAT` 只对首包做规则匹配？因为后续包在 `conntrack` 里已经有 `IPS_SRC_NAT` 位，直接走快速改写，不再遍历 nat 表；
- 为什么回包不用单独写 SNAT 规则也能被改回内网地址？因为回包命中同一条 `nf_conn` 的 reply tuple；
- 为什么 `conntrack -F` 后已有 NAT 连接会断？因为映射信息就存在 `nf_conn` 里，清 conntrack 等于清 NAT 表；
- 为什么 DNAT 后还要重新查路由？因为包的目的地址变了，原来的 `dst_entry` 已经过期。

本页先看 NAT 挂在哪些 hook、何时建立映射、如何逐包改写，再看 `nf_nat_core.c` 与 `nf_nat_proto.c` 的关键代码和 IPv4/NAT 的几种形态。conntrack 本体见 [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)。

<figure>

![NAT hook 与映射建立](../img/linux-net-nat-hook.svg)

</figure>

<p style="text-align: center;">图 1. NAT 的四个 hook 位置：PRE_ROUTING/LOCAL_OUT 做目的 NAT，POST_ROUTING/LOCAL_IN 做源 NAT；首包在 nf_nat_setup_info 建立映射，后续包按 conntrack 状态位直接改写。</p>

## Where NAT Sits: Four Hooks, Two Directions

IPv4 NAT 通过 `nf_nat_ipv4_ops[]` 注册四个 hook：

```c
}

static const struct nf_hook_ops nf_nat_ipv4_ops[] = {
	/* Before packet filtering, change destination */
	{
		.hook		= nf_nat_ipv4_pre_routing,
		.pf		= NFPROTO_IPV4,
		.hooknum	= NF_INET_PRE_ROUTING,
		.priority	= NF_IP_PRI_NAT_DST,
	},
	/* After packet filtering, change source */
	{
		.hook		= nf_nat_ipv4_out,
		.pf		= NFPROTO_IPV4,
		.hooknum	= NF_INET_POST_ROUTING,
		.priority	= NF_IP_PRI_NAT_SRC,
	},
	/* Before packet filtering, change destination */
	{
		.hook		= nf_nat_ipv4_local_fn,
		.pf		= NFPROTO_IPV4,
		.hooknum	= NF_INET_LOCAL_OUT,
		.priority	= NF_IP_PRI_NAT_DST,
	},
	/* After packet filtering, change source */
	{
		.hook		= nf_nat_ipv4_local_in,
		.pf		= NFPROTO_IPV4,
		.hooknum	= NF_INET_LOCAL_IN,
		.priority	= NF_IP_PRI_NAT_SRC,
	},
};
```

`NF_IP_PRI_NAT_DST`（-100）在 `PRE_ROUTING` / `LOCAL_OUT` 上执行，早于 filter（0），负责改目的地址/端口（DNAT、redirect）；`NF_IP_PRI_NAT_SRC`（100）在 `POST_ROUTING` / `LOCAL_IN` 上执行，晚于 filter，负责改源地址/端口（SNAT、masquerade）。因此：

- 外部访问容器端口：包从网卡进 `PRE_ROUTING`，先 conntrack 建表，再 dstnat 改目的地址，路由重新选到容器 veth；
- 容器出网：包从容器 netns 经 veth 到宿主 `POST_ROUTING`，filter 放行后再 srcnat 改源地址，发往外网；
- 本机进程访问远端：`LOCAL_OUT` 做 dstnat（如 transparent proxy 重定向），`POST_ROUTING` 做 srcnat；
- 本机回环：`LOCAL_OUT` → 回环 → `LOCAL_IN`，源/目的改写分别发生在两端。

`nf_nat_ipv4_fn()` 是四个 hook 的公共入口：只有 ICMP error 需要做内嵌报文翻译，其余直接调 `nf_nat_inet_fn()`。

<figure>

![NAT tuple 改写](../img/linux-net-nat-tuple.svg)

</figure>

<p style="text-align: center;">图 2. NAT 的 tuple 视角：SNAT 改写 reply tuple 的源侧，回包方向通过翻转后的状态位自动反向改写。</p>

## Mapping Setup: Decide Once on the First Packet

### `nf_nat_setup_info()`: Rewrite the Reply Tuple

首包命中 NAT 规则后，规则模块（`SNAT`/`DNAT`/`MASQUERADE`/`REDIRECT`/nft `nat` expression）调用 `nf_nat_setup_info()`：

```c
nf_nat_setup_info(struct nf_conn *ct,
		  const struct nf_nat_range2 *range,
		  enum nf_nat_manip_type maniptype)
{
	struct net *net = nf_ct_net(ct);
	struct nf_conntrack_tuple curr_tuple, new_tuple;

	/* Can't setup nat info for confirmed ct. */
	if (nf_ct_is_confirmed(ct))
		return NF_ACCEPT;

	WARN_ON(maniptype != NF_NAT_MANIP_SRC &&
		maniptype != NF_NAT_MANIP_DST);

	if (WARN_ON(nf_nat_initialized(ct, maniptype)))
		return NF_DROP;

	/* What we've got will look like inverse of reply. Normally
	 * this is what is in the conntrack, except for prior
	 * manipulations (future optimization: if num_manips == 0,
	 * orig_tp = ct->tuplehash[IP_CT_DIR_ORIGINAL].tuple)
	 */
	nf_ct_invert_tuple(&curr_tuple,
			   &ct->tuplehash[IP_CT_DIR_REPLY].tuple);

	get_unique_tuple(&new_tuple, &curr_tuple, range, ct, maniptype);

	if (!nf_ct_tuple_equal(&new_tuple, &curr_tuple)) {
		struct nf_conntrack_tuple reply;

		/* Alter conntrack table so will recognize replies. */
		nf_ct_invert_tuple(&reply, &new_tuple);
		nf_conntrack_alter_reply(ct, &reply);

		/* Non-atomic: we own this at the moment. */
		if (maniptype == NF_NAT_MANIP_SRC)
			ct->status |= IPS_SRC_NAT;
		else
			ct->status |= IPS_DST_NAT;

		if (nfct_help(ct) && !nfct_seqadj(ct))
			if (!nfct_seqadj_ext_add(ct))
				return NF_DROP;
	}

	if (maniptype == NF_NAT_MANIP_SRC) {
		unsigned int srchash;
		spinlock_t *lock;

		srchash = hash_by_src(net, nf_ct_zone(ct),
				      &ct->tuplehash[IP_CT_DIR_ORIGINAL].tuple);
		lock = &nf_nat_locks[srchash % CONNTRACK_LOCKS];
		spin_lock_bh(lock);
		hlist_add_head_rcu(&ct->nat_bysource,
				   &nf_nat_bysource[srchash]);
		spin_unlock_bh(lock);
	}

	/* It's done. */
	if (maniptype == NF_NAT_MANIP_DST)
		ct->status |= IPS_DST_NAT_DONE;
	else
		ct->status |= IPS_SRC_NAT_DONE;

	return NF_ACCEPT;
}
EXPORT_SYMBOL(nf_nat_setup_info);
```

逐步看：

1. **只允许未确认连接**：`nf_ct_is_confirmed(ct)` 为真直接返回 `NF_ACCEPT`。NAT 必须在 conntrack 尚未对其它 CPU 可见时完成，否则并发包可能看到相反的映射；
2. **对当前方向取反**：`nf_ct_invert_tuple(&curr_tuple, &ct->tuplehash[IP_CT_DIR_REPLY].tuple)` 得到“原始方向当前视角”，这样 `nf_nat_setup_info` 可以统一处理源/目的两种方向；
3. **选唯一 tuple**：`get_unique_tuple()` 在请求的地址/端口范围内做端口冲突检测（依赖 `nat_bysource` 链表与 `nf_nat_used_tuple()`），尽量保留原端口，避免同一五元组冲突；
4. **改写 reply tuple**：如果 `new_tuple` 与 `curr_tuple` 不同，反转得到新的 reply tuple，调用 `nf_conntrack_alter_reply(ct, &reply)` 更新连接；这一步会让后续回包直接命中。
5. **打 status 位**：源 NAT 置 `IPS_SRC_NAT`，目的 NAT 置 `IPS_DST_NAT`；初始化完成后置 `IPS_*_NAT_DONE`，防止同一方向重复初始化；
6. **源 NAT 额外挂链表**：`hlist_add_head_rcu(&ct->nat_bysource, &nf_nat_bysource[srchash])`，按「源地址+端口」索引，用于避免多个连接复用同一外部源端口的冲突，也方便范围分配。
7. **helper 的序列号修正**：若连接关联应用层 helper 且尚未分配 `nfct_seqadj`，此时分配，确保 FTP/SIP 等协议改写 payload 时能修正 TCP 序列号。

注意：`nf_nat_setup_info()` 只改 `nf_conn`，**不改当前包**。当前包的改写发生在它返回后、同一 hook 里的 `nf_nat_packet()`。

### Null Binding

并非所有包都需要改写地址。例如只做过滤、不做 NAT 的连接，或者一条连接在 `LOCAL_OUT` 经过 NAT 但规则链为空：`nf_nat_inet_fn()` 会调用 `nf_nat_alloc_null_binding()` → `nf_nat_setup_info()`，用当前地址生成一个恒等映射，并置 `IPS_*_NAT_DONE`。这样 `nf_nat_oif_changed()` 才有状态位可检查，也避免每个包都重新遍历 nat 规则。

## Per-Packet Rewrite: Status Bits, Direction and Hook

### `nf_nat_inet_fn()`: New vs Established

```c
nf_nat_inet_fn(void *priv, struct sk_buff *skb,
	       const struct nf_hook_state *state)
{
	struct nf_conn *ct;
	enum ip_conntrack_info ctinfo;
	struct nf_conn_nat *nat;
	/* maniptype == SRC for postrouting. */
	enum nf_nat_manip_type maniptype = HOOK2MANIP(state->hook);

	ct = nf_ct_get(skb, &ctinfo);
	/* Can't track?  It's not due to stress, or conntrack would
	 * have dropped it.  Hence it's the user's responsibilty to
	 * packet filter it out, or implement conntrack/NAT for that
	 * protocol. 8) --RR
	 */
	if (!ct || in_vrf_postrouting(state))
		return NF_ACCEPT;

	nat = nfct_nat(ct);

	switch (ctinfo) {
	case IP_CT_RELATED:
	case IP_CT_RELATED_REPLY:
		/* Only ICMPs can be IP_CT_IS_REPLY.  Fallthrough */
	case IP_CT_NEW:
		/* Seen it before?  This can happen for loopback, retrans,
		 * or local packets.
		 */
		if (!nf_nat_initialized(ct, maniptype)) {
			struct nf_nat_lookup_hook_priv *lpriv = priv;
			struct nf_hook_entries *e = rcu_dereference(lpriv->entries);
			unsigned int ret;
			int i;

			if (!e)
				goto null_bind;

			for (i = 0; i < e->num_hook_entries; i++) {
				ret = e->hooks[i].hook(e->hooks[i].priv, skb,
						       state);
				if (ret != NF_ACCEPT)
					return ret;
				if (nf_nat_initialized(ct, maniptype))
					goto do_nat;
			}
null_bind:
			ret = nf_nat_alloc_null_binding(ct, state->hook);
			if (ret != NF_ACCEPT)
				return ret;
		} else {
			pr_debug("Already setup manip %s for ct %p (status bits 0x%lx)\n",
				 maniptype == NF_NAT_MANIP_SRC ? "SRC" : "DST",
				 ct, ct->status);
			if (nf_nat_oif_changed(state->hook, ctinfo, nat,
					       state->out))
				goto oif_changed;
		}
		break;
	default:
		/* ESTABLISHED */
		WARN_ON(ctinfo != IP_CT_ESTABLISHED &&
			ctinfo != IP_CT_ESTABLISHED_REPLY);
		if (nf_nat_oif_changed(state->hook, ctinfo, nat, state->out))
			goto oif_changed;
	}
do_nat:
	return nf_nat_packet(ct, ctinfo, state->hook, skb);

oif_changed:
	nf_ct_kill_acct(ct, ctinfo, skb);
	return NF_DROP;
}
EXPORT_SYMBOL_GPL(nf_nat_inet_fn);
```

它按 `ctinfo` 分三种情况：

- **NEW / RELATED / RELATED_REPLY 且该方向未初始化**：遍历本 hook 上注册的 nat hook 链（`nf_nat_lookup_hook_priv->entries`），规则命中后调用 `nf_nat_setup_info()`；如果链为空或没有规则初始化该方向，走 null binding；
- **NEW/RELATED 但已初始化**：检查出口设备是否变化（`nf_nat_oif_changed()`），例如策略路由把包从另一张网卡发出，masquerade 绑定的源地址可能不再适用；变化则 `goto oif_changed`，丢弃该包并记账；否则跳过规则直接改写；
- **ESTABLISHED / ESTABLISHED_REPLY**：只做 `nf_nat_oif_changed()` 检查，然后直接 `nf_nat_packet()` 改写，不再遍历 nat 规则链。

`nf_nat_oif_changed()` 是工程上很常见的“NAT 后流量断”的原因：masquerade 绑定出口设备索引，路由切换（多默认网关、VRF、策略路由）后 `out` 设备变了，旧映射失效，内核选择丢弃而不是发错源地址。

### `nf_nat_packet()`: Which Status Bit Applies?

```c
unsigned int nf_nat_packet(struct nf_conn *ct,
			   enum ip_conntrack_info ctinfo,
			   unsigned int hooknum,
			   struct sk_buff *skb)
{
	enum nf_nat_manip_type mtype = HOOK2MANIP(hooknum);
	enum ip_conntrack_dir dir = CTINFO2DIR(ctinfo);
	unsigned int verdict = NF_ACCEPT;
	unsigned long statusbit;

	if (mtype == NF_NAT_MANIP_SRC)
		statusbit = IPS_SRC_NAT;
	else
		statusbit = IPS_DST_NAT;

	/* Invert if this is reply dir. */
	if (dir == IP_CT_DIR_REPLY)
		statusbit ^= IPS_NAT_MASK;

	/* Non-atomic: these bits don't change. */
	if (ct->status & statusbit)
		verdict = nf_nat_manip_pkt(skb, ct, mtype, dir);

	return verdict;
}
EXPORT_SYMBOL_GPL(nf_nat_packet);
```

改写前要回答两个问题：**这个方向有没有做过 NAT？回包方向应该用哪个位？**

- 源 NAT 对应 `IPS_SRC_NAT`，目的 NAT 对应 `IPS_DST_NAT`；
- 如果当前是 reply 方向，状态位翻转 `statusbit ^= IPS_NAT_MASK`：首包的 SNAT 在回包方向要看 `IPS_DST_NAT`，因为回包的目的地址正是被改写过的源地址；
- 只有对应状态位存在才调用 `nf_nat_manip_pkt()`，否则直接放行（未做 NAT 的连接不该被改）。

### `nf_nat_manip_pkt()` and IPv4 Checksum

```c
unsigned int nf_nat_manip_pkt(struct sk_buff *skb, struct nf_conn *ct,
			      enum nf_nat_manip_type mtype,
			      enum ip_conntrack_dir dir)
{
	struct nf_conntrack_tuple target;

	/* We are aiming to look like inverse of other direction. */
	nf_ct_invert_tuple(&target, &ct->tuplehash[!dir].tuple);

	switch (target.src.l3num) {
	case NFPROTO_IPV6:
		if (nf_nat_ipv6_manip_pkt(skb, 0, &target, mtype))
			return NF_ACCEPT;
		break;
	case NFPROTO_IPV4:
		if (nf_nat_ipv4_manip_pkt(skb, 0, &target, mtype))
			return NF_ACCEPT;
		break;
	default:
		WARN_ON_ONCE(1);
		break;
	}

	return NF_DROP;
}

static void nf_nat_ipv4_csum_update(struct sk_buff *skb,
				    unsigned int iphdroff, __sum16 *check,
				    const struct nf_conntrack_tuple *t,
```

`nf_nat_manip_pkt()` 取当前方向的**另一方向 tuple 的反转**作为目标（`nf_ct_invert_tuple(&target, &ct->tuplehash[!dir].tuple)`），然后按 L3 协议调 IPv4 / IPv6 改写器。IPv4 的核心只有几行：

```c
static bool nf_nat_ipv4_manip_pkt(struct sk_buff *skb,
				  unsigned int iphdroff,
				  const struct nf_conntrack_tuple *target,
				  enum nf_nat_manip_type maniptype)
{
	struct iphdr *iph;
	unsigned int hdroff;

	if (skb_ensure_writable(skb, iphdroff + sizeof(*iph)))
		return false;

	iph = (void *)skb->data + iphdroff;
	hdroff = iphdroff + iph->ihl * 4;

	if (!l4proto_manip_pkt(skb, iphdroff, hdroff, target, maniptype))
		return false;
	iph = (void *)skb->data + iphdroff;

	if (maniptype == NF_NAT_MANIP_SRC) {
		csum_replace4(&iph->check, iph->saddr, target->src.u3.ip);
		iph->saddr = target->src.u3.ip;
	} else {
		csum_replace4(&iph->check, iph->daddr, target->dst.u3.ip);
		iph->daddr = target->dst.u3.ip;
	}
	return true;
```

关键步骤：

1. `skb_ensure_writable()`：NAT 要写首部，若 SKB 克隆或共享数据页则先 `pskb_may_pull` / `skb_unshare`，保证不污染其它引用；
2. `l4proto_manip_pkt()`：按四层协议改端口（TCP/UDP 端口字段、校验和增量更新；ICMP 则处理 echo id 或内嵌 ICMP error 的 tuple）；
3. `csum_replace4()`：用增量方式更新 IPv4 头校验和，`iph->check = csum_partial(...)` 重算是 O(20)；改源/目的地址后同步更新 `iph->saddr/daddr`；
4. 如果四层校验和是 `CHECKSUM_PARTIAL`，端口改写只更新伪首部增量，不必立即重算整个包校验和。

这一层不需要重新解析 conntrack、不需要再查路由，纯按 `nf_conn` 已确定的映射做事，所以 NAT 数据面成本低。

## Routing and Socket Fixups After Rewrite

NAT 改了地址并不意味着包能正确发出去，三个 hook 各自补了一刀：

### `PRE_ROUTING`: Drop Stale `dst_entry`

```c
static unsigned int
nf_nat_ipv4_pre_routing(void *priv, struct sk_buff *skb,
			const struct nf_hook_state *state)
{
	unsigned int ret;
	__be32 daddr = ip_hdr(skb)->daddr;

	ret = nf_nat_ipv4_fn(priv, skb, state);
	if (ret == NF_ACCEPT && daddr != ip_hdr(skb)->daddr)
		skb_dst_drop(skb);

	return ret;
}

#ifdef CONFIG_XFRM
```

DNAT 改了目的 IP 后，`skb` 上原有的路由（`dst_entry`）还是按旧目的地址选出来的；`nf_nat_ipv4_pre_routing()` 在改写成功后 `skb_dst_drop()`，让后续 `ip_route_input_noref()` 按新地址重新判断是本地收还是转发。没有这一步，DNAT 后的包可能直接走进旧路由而被丢弃或送错网卡。

### `LOCAL_IN`: Fix Early Demux Socket

```c
nf_nat_ipv4_local_in(void *priv, struct sk_buff *skb,
		     const struct nf_hook_state *state)
{
	__be32 saddr = ip_hdr(skb)->saddr;
	struct sock *sk = skb->sk;
	unsigned int ret;

	ret = nf_nat_ipv4_fn(priv, skb, state);

	if (ret != NF_ACCEPT || !sk || inet_sk_transparent(sk))
		return ret;

	/* skb has a socket assigned via tcp edemux. We need to check
	 * if nf_nat_ipv4_fn() has mangled the packet in a way that
	 * edemux would not have found this socket.
	 *
	 * This includes both changes to the source address and changes
	 * to the source port, which are both handled by the
	 * nf_nat_ipv4_fn() call above -- long after tcp/udp early demux
	 * might have found a socket for the old (pre-snat) address.
	 */
	if (saddr != ip_hdr(skb)->saddr ||
	    nf_nat_inet_port_was_mangled(skb, sk->sk_dport))
		skb_orphan(skb); /* TCP edemux obtained wrong socket */

	return ret;
}

```

TCP/UDP 在 `LOCAL_IN` 的早期 demux 可能已经根据改地址前的五元组把 `skb->sk` 指向了某个 socket；如果之后的 SNAT/DNAT 改了地址或端口，这个 socket 就错了。代码用 `skb_orphan(skb)` 断开已绑定的 socket，交给后续 TCP/UDP 查找重新按新 tuple 找监听或已连接 socket。注意 `skb_orphan()` 会释放 socket 的写内存记账，不是简单置空指针。

### `LOCAL_OUT`: `ip_route_me_harder()`

```c
nf_nat_ipv4_local_fn(void *priv, struct sk_buff *skb,
		     const struct nf_hook_state *state)
{
	const struct nf_conn *ct;
	enum ip_conntrack_info ctinfo;
	unsigned int ret;
	int err;

	ret = nf_nat_ipv4_fn(priv, skb, state);
	if (ret != NF_ACCEPT)
		return ret;

	ct = nf_ct_get(skb, &ctinfo);
	if (ct) {
		enum ip_conntrack_dir dir = CTINFO2DIR(ctinfo);

		if (ct->tuplehash[dir].tuple.dst.u3.ip !=
		    ct->tuplehash[!dir].tuple.src.u3.ip) {
			err = ip_route_me_harder(state->net, state->sk, skb, RTN_UNSPEC);
			if (err < 0)
				ret = NF_DROP_ERR(err);
		}
#ifdef CONFIG_XFRM
		else if (!(IPCB(skb)->flags & IPSKB_XFRM_TRANSFORMED) &&
			 ct->tuplehash[dir].tuple.dst.protonum != IPPROTO_ICMP &&
			 ct->tuplehash[dir].tuple.dst.u.all !=
			 ct->tuplehash[!dir].tuple.src.u.all) {
			err = nf_xfrm_me_harder(state->net, skb, AF_INET);
			if (err < 0)
				ret = NF_DROP_ERR(err);
		}
#endif
```

本机发出的包在 `LOCAL_OUT` 上做 DNAT（如透明代理把目的改为本地监听端口）后，目的地址改变，需要 `ip_route_me_harder()` 按新目的重新查路由（可能改为从另一张网卡发出）。若启用 IPsec（XFRM），还需 `nf_xfrm_me_harder()` 按新流量选择重新查策略，否则包会绕过隧道或匹配错误 SA。

## NAT Flavors

### SNAT / Masquerade

- **SNAT**：规则显式指定源地址范围，`nf_nat_setup_info(NF_NAT_MANIP_SRC)` 把源地址换成 `--to-source`；回包目的地址被反向改回内网源。
- **MASQUERADE**：规则不指定固定源地址，而是选择出口网卡当前的 primary IP；依赖 `nf_nat_oif_changed()` 在出口设备变化时丢弃旧映射，常见于 PPPoE、DHCP 动态地址。
- **`nat_bysource`**：同一外部源端口不能被多条连接复用；`get_unique_tuple()` 通过 `nf_nat_bysource` 链表 + `nf_nat_used_tuple()` 检查冲突，端口耗尽时返回 `NF_DROP` 或尝试下一个端口。

### DNAT / Redirect

- **DNAT**：`--to-destination ip:port`，`nf_nat_setup_info(NF_NAT_MANIP_DST)` 改写 reply tuple 的源，使回包目的地址能还原为请求方地址。
- **REDIRECT**：把目的地址改为本机回环接口/当前主机地址的某个端口，常用于透明代理；底层仍是 DNAT，只是目标地址由 hook 本地推导。
- **端口发布**：Docker 的 `-p 8080:80` 在 `PREROUTING` 上装 DNAT 规则，把发往宿主 `:8080` 的包改为容器 IP:80；回包走 `POSTROUTING` 的 SNAT/自动 conntrack 反变换。若 `conntrack -F` 或容器 IP 变化，映射就会失效。

### Helper and Sequence Adjustment

应用层 helper（FTP/SIP/PPTP）会解析 payload 中的地址/端口，并调用 `nf_nat_mangle_tcp_packet()` 改写数据区。改写 payload 会改变 TCP 序列号空间，必须通过 `nf_nat_seq_adjust`（`nfct_seqadj`）修正后续 ACK 的序号与确认号；这也是 `nf_nat_setup_info()` 在发现 helper 时强制分配 seqadj 扩展的原因。没有 `CONFIG_NF_NAT_HELPER` 或没有加载对应 helper 时，这类协议会出现“控制连接通、数据连接不通”。

## Conntrack, Flowtable and NAT

- **NAT 依赖 conntrack**：`nf_nat_setup_info()` 操作的是 `nf_conn`；`skip_conntrack`（notrack）链上的包不会进 conntrack，因此也做不了普通 NAT；
- **与 flowtable 的关系**：首包走完整 netfilter + NAT 后，如果规则命中 flowtable，后续同流包可直接在 `nf_flow_offload` 层转发，绕过大部分 hook；NAT 映射仍然保存在 conntrack 中，flowtable 的 tuple 已包含 NAT 后信息。修改 NAT 规则不会自动更新已卸载流，需要清除 flowtable 缓存；
- **NAT 与 helper**：改写了 payload 的连接不能随便被 offload，因为 helper 需要继续看到后续包来改写序列号；
- **NAT 与 VRF**：不同 VRF 之间的路由隔离会影响 `nf_nat_oif_changed()` 与 `ip_route_me_harder()`，跨 VRF NAT 常见“规则命中但回包丢失”。

## Observation and Troubleshooting

```bash
# 查看 NAT 相关表项（两条 tuple 分别表示原始与回包方向）
conntrack -L -n | grep -E 'src=|dst=' | head
conntrack -L -p tcp --orig-port-dst 8080

# 看 nat 规则计数与规则顺序
iptables -t nat -L -n -v
nft list table ip nat 2>/dev/null

# 看 conntrack 状态位（assured/seen reply/NAT 后）与丢包
conntrack -S
dmesg | grep -iE 'nat|conntrack'

# 跟踪新建/销毁事件，观察 DNAT 后 reply 方向是否命中
conntrack -E -e NEW,DESTROY
```

常见故障映射：

| 现象 | 先查什么 |
| --- | --- |
| DNAT 规则计数增长但包没到后端 | `nf_nat_ipv4_pre_routing` 后是否重新路由；`ip_route_me_harder` 返回错误；`rp_filter` 是否拒收 |
| 回包源地址不对/被丢弃 | `conntrack -L` 看 reply tuple；是否 snat 与 dnAT 同时改写；`IPS_SRC_NAT/DST_NAT` 位是否正确 |
| 本机访问透明代理不通 | `LOCAL_OUT` 上 DNAT 后是否 `ip_route_me_harder`；`LOCAL_IN` early demux 的 `skb_orphan` 是否生效 |
| 切换默认网关后长连接断 | `nf_nat_oif_changed()` 检测到出口变化丢包；检查 MASQUERADE 与多默认路由 |
| 端口耗尽 | `nf_nat_bysource` 冲突、`nf_nat_used_tuple()` 找不到端口；看 `conntrack -S` 的 `insert_failed`/`drop` 与临时端口范围 |
| 规则刚改后旧连接不生效 | conntrack/flowtable 缓存旧映射；`conntrack -F` 会断所有连接，生产慎用，应按五元组 `-D` |

## Relationship with Other Notes

- **[Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)**：`nf_conn`、tuple、confirm、GC 与 zone 是 NAT 的基础。
- **[netfilter](/docs/CS/OS/Linux/net/netfilter.md)**：五挂载点、hook 优先级与 verdict；NAT 是挂在其中的一组 hook。
- **[Route](/docs/CS/OS/Linux/net/Route.md)**：DNAT 改地址后如何重路由、`ip_route_me_harder()` 与策略路由。
- **[Virtual](/docs/CS/OS/Linux/net/Virtual.md)**：容器 veth/bridge 场景下的端口映射路径。
- **[modern](/docs/CS/OS/Linux/net/modern.md)**：flowtable、netns 与 conntrack 的归属。

## Links

- [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)
- [netfilter](/docs/CS/OS/Linux/net/netfilter.md)
- [Route](/docs/CS/OS/Linux/net/Route.md)
- [Virtual](/docs/CS/OS/Linux/net/Virtual.md)
- [network](/docs/CS/OS/Linux/net/network.md)

## References

- Linux v7.2.7: `net/netfilter/nf_nat_core.c`, `net/netfilter/nf_nat_proto.c`, `include/net/netfilter/nf_nat.h`
- [Linux kernel documentation: Netfilter NAT](https://docs.kernel.org/networking/nf_conntrack-sysctl.html)
- [netfilter.org: NAT HOWTO](https://www.netfilter.org/documentation/HOWTO/NAT-HOWTO.html)

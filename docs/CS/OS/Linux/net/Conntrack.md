## Introduction

**conntrack（连接跟踪）**是 netfilter 的“连接状态数据库”。它不负责放行或丢弃——那是 filter 表的责任——而是回答一个更基础的问题：**这个包属于哪条“连接”，这条连接现在处于什么状态，应该什么时候过期？**

没有 conntrack，`iptables -m state --state ESTABLISHED` 就不知道哪些包是回包；NAT 也不知道该把回包的目的地址改回谁；容器端口映射、kube-proxy、状态防火墙都建立在它之上。理解 conntrack 的关键是抓住三件事：

1. **对象**：一条连接不是单个五元组，而是 `struct nf_conn` 里的一对 tuple（原始方向 + 回复方向），再挂 NAT、helper、统计等扩展。
2. **两阶段生命周期**：首包创建的是**未确认**的 `nf_conn`，只挂在当前 SKB 上；只有包走到 egress/ingress 末端、确认不会被本机策略丢弃，才由 `__nf_conntrack_confirm()` 插入全局哈希并置 `IPS_CONFIRMED`。
3. **共享与隔离**：哈希表是全局的，zone / netns 参与匹配与视图，容量上限由全局模块参数控制——这解释了容器里“为什么明明有独立 netns，conntrack 表还是被邻居打满”。

本页按“对象 → 首包 → 协议跟踪 → 确认 → 老化清理”展开，NAT 如何基于这些 tuple 改写报文见 [NAT](/docs/CS/OS/Linux/net/NAT.md)。

<figure>

![conntrack 生命周期](../img/linux-net-conntrack-lifecycle.svg)

</figure>

<p style="text-align: center;">图 1. conntrack 生命周期：首包创建未确认对象，协议跟踪更新状态，confirm 插入全局哈希并置 `IPS_CONFIRMED`，之后由超时、GC 或 early_drop 清理。</p>

## Object Model: One Connection, Two Directions

### The Tuple Pair

`struct nf_conn` 的核心是 `tuplehash[IP_CT_DIR_MAX]`，数组下标就是方向 `ORIGINAL` 和 `REPLY`。每个元素既是哈希桶节点，又保存该方向的五元组：

```c
struct nf_conntrack_tuple {
	struct nf_conntrack_man src;

	/* These are the parts of the tuple which are fixed. */
	struct {
		union nf_inet_addr u3;
		union {
			/* Add other protocols here. */
			__be16 all;

			struct {
				__be16 port;
			} tcp;
			struct {
				__be16 port;
			} udp;
			struct {
				u_int8_t type, code;
			} icmp;
			struct {
				__be16 port;
			} dccp;
			struct {
				__be16 port;
			} sctp;
			struct {
				__be16 key;
			} gre;
		} u;

```

```c
struct nf_conntrack_tuple_hash {
	struct hlist_nulls_node hnnode;
	struct nf_conntrack_tuple tuple;
};
```

因此一条连接在哈希表里出现两次：`ORIGINAL` tuple 和 `REPLY` tuple。收包时拿包的五元组去查任意一个方向都能命中，命中后 `nf_ct_tuplehash_to_ctrack()` 用 `container_of()` 从 `tuplehash[dir]` 反推回 `nf_conn`，并记录 `enum ip_conntrack_info ctinfo`（`NEW` / `ESTABLISHED` / `RELATED` 以及对应的 `_REPLY`）。

`REPLY` tuple 不是随便填的，而是由原始 tuple 做**地址与端口互换**得到（`nf_ct_invert_tuple()`）。NAT 正是通过改写 `REPLY` tuple 来让回包自动反向匹配：例如原始 tuple 是 `10.0.0.1:1234 -> 8.8.8.8:53`，SNAT 后 reply tuple 变成 `8.8.8.8:53 -> 公网IP:端口`，于是回包 `8.8.8.8:53 -> 公网IP:端口` 一查就回到同一条 `nf_conn`。

### The Connection Object

```c
struct nf_conn {
	/* Usage count in here is 1 for hash table, 1 per skb,
	 * plus 1 for any connection(s) we are `master' for
	 *
	 * Hint, SKB address this struct and refcnt via skb->_nfct and
	 * helpers nf_conntrack_get() and nf_conntrack_put().
	 * Helper nf_ct_put() equals nf_conntrack_put() by dec refcnt,
	 * except that the latter uses internal indirection and does not
	 * result in a conntrack module dependency.
	 * beware nf_ct_get() is different and don't inc refcnt.
	 */
	struct nf_conntrack ct_general;

	spinlock_t	lock;
	/* jiffies32 when this ct is considered dead */
	u32 timeout;

#ifdef CONFIG_NF_CONNTRACK_ZONES
	struct nf_conntrack_zone zone;
#endif
	/* XXX should I move this to the tail ? - Y.K */
	/* These are my tuples; original and reply */
	struct nf_conntrack_tuple_hash tuplehash[IP_CT_DIR_MAX];

	/* Have we seen traffic both ways yet? (bitset) */
	unsigned long status;

	possible_net_t ct_net;

#if IS_ENABLED(CONFIG_NF_NAT)
	struct hlist_node	nat_bysource;
#endif
	/* all members below initialized via memset */
	struct { } __nfct_init_offset;

	/* If we were expected by an expectation, this will be it */
	struct nf_conn *master;

#if defined(CONFIG_NF_CONNTRACK_MARK)
	u_int32_t mark;
#endif

#ifdef CONFIG_NF_CONNTRACK_SECMARK
	u_int32_t secmark;
#endif

	/* Extensions */
	struct nf_ct_ext *ext;

	/* Storage reserved for other modules, must be the last member */
	union nf_conntrack_proto proto;
};

static inline struct nf_conn *
nf_ct_to_nf_conn(const struct nf_conntrack *nfct)
{
	return container_of(nfct, struct nf_conn, ct_general);
}

```

几个字段要分开看：

- `ct_general.use`：引用计数，哈希表、每个引用它的 SKB、master 连接都会增加；
- `status`：位掩码，表示连接生命周期与分类，不表示 TCP 状态。关键位包括：
  - `IPS_CONFIRMED`：已插入哈希表，查找时可见；
  - `IPS_SEEN_REPLY`：已收到反向流量；
  - `IPS_ASSURED`：双向流量都被确认，GC 不轻易 early drop；
  - `IPS_EXPECTED`：由 expectation 预测创建（如 FTP 数据连接）；
  - `IPS_SRC_NAT` / `IPS_DST_NAT` 及 `_DONE`：NAT 是否已改写/已初始化；
  - `IPS_DYING`：已被删除，正在等待引用归零。
- `timeout`：绝对 jiffies 时间戳，表示何时过期（不是剩余秒数）；`confirm` 时才把相对超时加到 `nfct_time_stamp` 上；
- `tuplehash[2]`：双方向五元组；
- `ct_net` / `zone`（在 `nf_conntrack_zone` 扩展里）：归属与隔离键；
- `master`：由 expectation 创建的连接指向父连接（如 FTP 控制连接）；
- 扩展区（`nfct_ext`）：NAT、helper、acct、tstamp、labels、timeout、events 等按需分配，不是每个连接都有。

> 记住：`status` 是 conntrack 自己的状态；TCP 的 SYN_SENT / ESTABLISHED / FIN_WAIT 状态由 TCP tracker 存在扩展 `struct ip_ct_tcp` 里，两者不是同一个东西。

### Zone and Netns

匹配一条 conntrack 的键不是只有五元组，实际上是 **tuple + zone + netns**：

- **netns**：`ct_net` 保存连接归属；同一台机器上两个 netns 可以有完全相同的五元组，不会互相命中。
- **zone**：`nf_conntrack_zone` 允许在同一个 netns 内再逻辑隔离多套连接表，典型用于 VRF、多租户或透明代理；查询时 `nf_ct_zone_equal()` 同时比较 `id` 和方向。
- **重要现状**：`nf_conntrack_hash` 是全局哈希表，不是每 netns 一张；`nf_conntrack_max` 也是全局上限，per-netns 的是 `struct nf_conntrack_net` 里的计数、协议指针与 sysctl 视图。容器场景要监控每个 netns 的 `nf_conntrack_count`，但上限是整机共享的。

<figure>

![conntrack 全局哈希与隔离](../img/linux-net-conntrack-hash.svg)

</figure>

<p style="text-align: center;">图 2. conntrack 的共享与隔离：全局一张哈希表，per-netns 记录归属与计数，zone 与方向进入匹配键。</p>

## First Packet: Lookup or Allocate, But Do Not Publish

`nf_conntrack_in()` 挂在 `PRE_ROUTING` / `LOCAL_OUT` 的 conntrack hook 上，是所有跟踪的入口。它先判断 SKB 上是否已经带有 conntrack（loopback、untracked、模板包），再解析四层协议偏移，然后进入 `resolve_normal_ct()`。

```c
resolve_normal_ct(struct nf_conn *tmpl,
		  struct sk_buff *skb,
		  unsigned int dataoff,
		  u_int8_t protonum,
		  const struct nf_hook_state *state)
{
	const struct nf_conntrack_zone *zone;
	struct nf_conntrack_tuple tuple;
	struct nf_conntrack_tuple_hash *h;
	enum ip_conntrack_info ctinfo;
	struct nf_conntrack_zone tmp;
	u32 hash, zone_id, rid;
	struct nf_conn *ct;

	if (!nf_ct_get_tuple(skb, skb_network_offset(skb),
			     dataoff, state->pf, protonum, state->net,
			     &tuple))
		return 0;

	/* look for tuple match */
	zone = nf_ct_zone_tmpl(tmpl, skb, &tmp);

	zone_id = nf_ct_zone_id(zone, IP_CT_DIR_ORIGINAL);
	hash = hash_conntrack_raw(&tuple, zone_id, state->net);
	h = __nf_conntrack_find_get(state->net, zone, &tuple, hash);

	if (!h) {
		rid = nf_ct_zone_id(zone, IP_CT_DIR_REPLY);
		if (zone_id != rid) {
			u32 tmp = hash_conntrack_raw(&tuple, rid, state->net);

			h = __nf_conntrack_find_get(state->net, zone, &tuple, tmp);
		}
	}

	if (!h) {
		h = init_conntrack(state->net, tmpl, &tuple,
				   skb, dataoff, hash);
		if (!h)
			return 0;
		if (IS_ERR(h))
			return PTR_ERR(h);
	}
	ct = nf_ct_tuplehash_to_ctrack(h);

	/* It exists; we have (non-exclusive) reference. */
	if (NF_CT_DIRECTION(h) == IP_CT_DIR_REPLY) {
		ctinfo = IP_CT_ESTABLISHED_REPLY;
	} else {
		unsigned long status = READ_ONCE(ct->status);

		/* Once we've had two way comms, always ESTABLISHED. */
		if (likely(status & IPS_SEEN_REPLY))
			ctinfo = IP_CT_ESTABLISHED;
		else if (status & IPS_EXPECTED)
			ctinfo = IP_CT_RELATED;
		else
			ctinfo = IP_CT_NEW;
	}
	nf_ct_set(skb, ct, ctinfo);
	return 0;
}
```

实际函数位于 2004 行附近，核心流程是：

1. **取 tuple**：`nf_ct_get_tuple()` 从网络头与四层头提取源/目的地址、端口、协议号；分片包、畸形包或 non-first fragment 可能直接失败返回 `NF_ACCEPT`（交给上层丢弃或分片重组）。
2. **查表**：`__nf_conntrack_find_get()` 按 `(tuple, zone, net)` 查全局哈希；先查 `ORIGINAL` 方向的 hash，若 zone 的 original/reply id 不同，再查一次 reply zone hash。
3. **未命中则创建**：`init_conntrack()` 反转 tuple 得到 `repl_tuple`，调用 `__nf_conntrack_alloc()` 分配对象并设置超时、扩展、helper、expectation 匹配；此时 `refcount = 1`，只属于当前 SKB，**不进入哈希表**。
4. **协议跟踪**：`nf_conntrack_handle_packet()` 调对应 L4 tracker（TCP/UDP/ICMP）校验状态转换并更新超时；若 TCP tracker 返回 `-NF_REPEAT`（例如已关闭连接又收到 SYN），释放当前对象重新走一遍创建。
5. **把 ct 挂到 SKB**：`skb->_nfct` 打包指针 + `ctinfo`，后续规则用 `nf_ct_get()` 取出。

```c
nf_conntrack_in(struct sk_buff *skb, const struct nf_hook_state *state)
{
	enum ip_conntrack_info ctinfo;
	struct nf_conn *ct, *tmpl;
	u_int8_t protonum;
	int dataoff, ret;

	tmpl = nf_ct_get(skb, &ctinfo);
	if (tmpl || ctinfo == IP_CT_UNTRACKED) {
		/* Previously seen (loopback or untracked)?  Ignore. */
		if ((tmpl && !nf_ct_is_template(tmpl)) ||
		     ctinfo == IP_CT_UNTRACKED)
			return NF_ACCEPT;
		skb->_nfct = 0;
	}

	/* rcu_read_lock()ed by nf_hook_thresh */
	dataoff = get_l4proto(skb, skb_network_offset(skb), state->pf, &protonum);
	if (dataoff <= 0) {
		NF_CT_STAT_INC_ATOMIC(state->net, invalid);
		ret = NF_ACCEPT;
		goto out;
	}

	if (protonum == IPPROTO_ICMP || protonum == IPPROTO_ICMPV6) {
		ret = nf_conntrack_handle_icmp(tmpl, skb, dataoff,
					       protonum, state);
		if (ret <= 0) {
			ret = -ret;
			goto out;
		}
		/* ICMP[v6] protocol trackers may assign one conntrack. */
		if (skb->_nfct)
			goto out;
	}
repeat:
	ret = resolve_normal_ct(tmpl, skb, dataoff,
				protonum, state);
	if (ret < 0) {
		/* Too stressed to deal. */
		NF_CT_STAT_INC_ATOMIC(state->net, drop);
		ret = NF_DROP;
		goto out;
	}

	ct = nf_ct_get(skb, &ctinfo);
	if (!ct) {
		/* Not valid part of a connection */
		NF_CT_STAT_INC_ATOMIC(state->net, invalid);
		ret = NF_ACCEPT;
		goto out;
	}

	ret = nf_conntrack_handle_packet(ct, skb, dataoff, ctinfo, state);
	if (ret <= 0) {
		/* Invalid: inverse of the return code tells
		 * the netfilter core what to do */
		nf_ct_put(ct);
		skb->_nfct = 0;
		/* Special case: TCP tracker reports an attempt to reopen a
		 * closed/aborted connection. We have to go back and create a
		 * fresh conntrack.
		 */
		if (ret == -NF_REPEAT)
			goto repeat;

		NF_CT_STAT_INC_ATOMIC(state->net, invalid);
		if (ret == NF_DROP)
			NF_CT_STAT_INC_ATOMIC(state->net, drop);

		ret = -ret;
		goto out;
	}

	if (ctinfo == IP_CT_ESTABLISHED_REPLY &&
	    !test_and_set_bit(IPS_SEEN_REPLY_BIT, &ct->status))
		nf_conntrack_event_cache(IPCT_REPLY, ct);
out:
	if (tmpl)
		nf_ct_put(tmpl);

	return ret;
}
```

设计要点：**未确认连接对其它 CPU 不可见**。这不只是性能优化，更是语义保证——如果包在后续 filter 链被 DROP，一个未确认的临时对象随 SKB 释放即可，不会污染全局表，也不会出现“防火墙已经拒绝了，但 conntrack 里留下半条连接”。

## Protocol Trackers: What “State” Means for TCP/UDP/ICMP

`nf_conntrack` 本身只维护通用状态；真正的协议状态机在 `nf_conntrack_proto_*.c`：

- **TCP**：跟踪 SYN、SYNACK、ACK、FIN、RST、重传、窗口与序号。内部有 `TCP_CONNTRACK_NONE/SYN_SENT/SYN_RECV/ESTABLISHED/FIN_WAIT/CLOSE_WAIT/LAST_ACK/TIME_WAIT/CLOSE/SYN_SENT2` 等状态，并维护每状态的超时表。`IPS_SEEN_REPLY` 在收到反向流量时置位；收到 FIN 后进入 `FIN_WAIT` 并切换较短超时；RST 后进入 `CLOSE`，短超时清理。
- **UDP**：无连接协议，按五元组把首包当 `NEW`，收到回包置 `IPS_SEEN_REPLY` 并更新超时；`nf_conntrack_udp_packet()` 还处理流超时与 `UDP_CT_UNREPLIED/REPLIED` 状态（见 `nf_conntrack_proto_udp.c`）。
- **ICMP**：ICMP query 与 echo reply 用 `id` 配对；ICMP error 报文会通过 `nf_conntrack_handle_icmp()` 查找它引用的原始包所属连接并标记为 `RELATED`。

TCP conntrack 状态机不是 TCP 协议状态机的复刻，它只服务于“什么时候能删这条表项”。两者最容易被混的地方：TCP socket 已经是 `CLOSE_WAIT`，conntrack 可能仍显示 `ESTABLISHED` 直到看到 FIN/RST；反过来 conntrack 进入 `TIME_WAIT` 也不代表本机有 TCP socket 处于 TIME_WAIT。

## Confirm: From Private Object to Visible Entry

`nf_conntrack_confirm()` 定义在头文件里，是一个轻量判断：只有未确认且不是 dying 的连接才调用 `__nf_conntrack_confirm()`。后者执行真正的插入：

```c
__nf_conntrack_confirm(struct sk_buff *skb)
{
	unsigned int chainlen = 0, sequence, max_chainlen;
	const struct nf_conntrack_zone *zone;
	unsigned int hash, reply_hash;
	struct nf_conntrack_tuple_hash *h;
	struct nf_conn *ct;
	struct nf_conn_help *help;
	struct hlist_nulls_node *n;
	enum ip_conntrack_info ctinfo;
	struct net *net;
	int ret = NF_DROP;

	ct = nf_ct_get(skb, &ctinfo);
	net = nf_ct_net(ct);

	/* ipt_REJECT uses nf_conntrack_attach to attach related
	   ICMP/TCP RST packets in other direction.  Actual packet
	   which created connection will be IP_CT_NEW or for an
	   expected connection, IP_CT_RELATED. */
	if (CTINFO2DIR(ctinfo) != IP_CT_DIR_ORIGINAL)
		return NF_ACCEPT;

	zone = nf_ct_zone(ct);
	local_bh_disable();

	do {
		sequence = read_seqcount_begin(&nf_conntrack_generation);
		/* reuse the hash saved before */
		hash = *(unsigned long *)&ct->tuplehash[IP_CT_DIR_REPLY].hnnode.pprev;
		hash = scale_hash(hash);
		reply_hash = hash_conntrack(net,
					   &ct->tuplehash[IP_CT_DIR_REPLY].tuple,
					   nf_ct_zone_id(nf_ct_zone(ct), IP_CT_DIR_REPLY));
	} while (nf_conntrack_double_lock(hash, reply_hash, sequence));

	/* We're not in hash table, and we refuse to set up related
	 * connections for unconfirmed conns.  But packet copies and
	 * REJECT will give spurious warnings here.
	 */

	/* Another skb with the same unconfirmed conntrack may
	 * win the race. This may happen for bridge(br_flood)
	 * or broadcast/multicast packets do skb_clone with
	 * unconfirmed conntrack.
	 */
	if (unlikely(nf_ct_is_confirmed(ct))) {
		WARN_ON_ONCE(1);
		nf_conntrack_double_unlock(hash, reply_hash);
		local_bh_enable();
		return NF_DROP;
	}

	/* We have to check the DYING flag after unlink to prevent
	 * a race against nf_ct_get_next_corpse() possibly called from
	 * user context, else we insert an already 'dead' hash, blocking
	 * further use of that particular connection -JM.
	 */
	if (unlikely(nf_ct_is_dying(ct))) {
		NF_CT_STAT_INC(net, insert_failed);
		goto dying;
	}

	max_chainlen = MIN_CHAINLEN + get_random_u32_below(MAX_CHAINLEN);
	/* See if there's one in the list already, including reverse:
	   NAT could have grabbed it without realizing, since we're
	   not in the hash.  If there is, we lost race. */
	hlist_nulls_for_each_entry(h, n, &nf_conntrack_hash[hash], hnnode) {
		if (nf_ct_key_equal(h, &ct->tuplehash[IP_CT_DIR_ORIGINAL].tuple,
				    zone, net))
			goto out;
		if (chainlen++ > max_chainlen)
			goto chaintoolong;
	}

	chainlen = 0;
	hlist_nulls_for_each_entry(h, n, &nf_conntrack_hash[reply_hash], hnnode) {
		if (nf_ct_key_equal(h, &ct->tuplehash[IP_CT_DIR_REPLY].tuple,
				    zone, net))
			goto out;
		if (chainlen++ > max_chainlen) {
chaintoolong:
			NF_CT_STAT_INC(net, chaintoolong);
			NF_CT_STAT_INC(net, insert_failed);
			ret = NF_DROP;
			goto dying;
		}
	}

	/* Timeout is relative to confirmation time, not original
	   setting time, otherwise we'd get timer wrap in
	   weird delay cases. */
	ct->timeout += nfct_time_stamp;

	__nf_conntrack_insert_prepare(ct);

	/* Since the lookup is lockless, hash insertion must be done after
	 * setting ct->timeout. The RCU barriers guarantee that no other CPU
	 * can find the conntrack before the above stores are visible.
	 */
	__nf_conntrack_hash_insert(ct, hash, reply_hash);

	/* IPS_CONFIRMED unset means 'ct not (yet) in hash', conntrack lookups
	 * skip entries that lack this bit.  This happens when a CPU is looking
	 * at a stale entry that is being recycled due to SLAB_TYPESAFE_BY_RCU
	 * or when another CPU encounters this entry right after the insertion
	 * but before the set-confirm-bit below.  This bit must not be set until
	 * after __nf_conntrack_hash_insert().
	 */
	smp_mb__before_atomic();
	set_bit(IPS_CONFIRMED_BIT, &ct->status);

	nf_conntrack_double_unlock(hash, reply_hash);
	local_bh_enable();

	help = nfct_help(ct);
	if (help && help->helper)
		nf_conntrack_event_cache(IPCT_HELPER, ct);

	nf_conntrack_event_cache(master_ct(ct) ?
				 IPCT_RELATED : IPCT_NEW, ct);
	return NF_ACCEPT;

out:
	ret = nf_ct_resolve_clash(skb, h, reply_hash);
dying:
	nf_conntrack_double_unlock(hash, reply_hash);
	local_bh_enable();
	return ret;
}
```

这段代码包含几个容易忽视的并发细节：

1. **只对 original 方向确认**：`CTINFO2DIR(ctinfo) != IP_CT_DIR_ORIGINAL` 直接返回 `NF_ACCEPT`。回包的确认由创建它的首包完成，避免同一连接两个方向重复插入。
2. **双桶加锁**：original tuple 与 reply tuple 可能落在不同 hash 桶，使用 `nf_conntrack_double_lock()` 按固定顺序加两把锁，防止两个 CPU 同时插入相反方向造成死锁或重复项。
3. **冲突检查**：在插入前遍历两个桶，若已经存在相同 key 的已确认连接，说明并发首包竞争失败，走 `nf_ct_resolve_clash()` 丢弃当前副本或复用已有对象；如果桶链过长超过 `max_chainlen`，计入 `chaintoolong` / `insert_failed` 并丢弃。
4. **先插入、后置位**：`__nf_conntrack_hash_insert()` 之后用 `smp_mb__before_atomic()` + `set_bit(IPS_CONFIRMED_BIT)`。查找路径只接受 `IPS_CONFIRMED` 为真的项，因此不会看到“刚插入但状态未设置”的中间态。
5. **超时重基准**：`ct->timeout += nfct_time_stamp`，把创建时写入的相对超时转换为绝对时间；为什么在 confirm 才加？避免首包在钩子里排队很久导致表项一插入就过期。
6. **事件通知**：确认成功后缓存 `IPCT_NEW` / `IPCT_RELATED` 事件，供 `NFNL_SUBSYS_CTNETLINK` 多播或 `conntrack -E` 消费。

## Lookup After Confirm: RCU and Stale Slots

已确认连接后，后续包命中路径尽量无锁：

- `nf_conntrack_find_get()` 在 `rcu_read_lock()` 下遍历 `hlist_nulls`，用空指针的低 bit 标记链尾，防止遍历中被并发删除；
- 命中后 `refcount_inc_not_zero()` 增加引用；如果对象正在被删除（`IPS_DYING` 或引用为 0），查找失败并回退到慢路径重新创建；
- 哈希表尺寸由 `nf_conntrack_htable_size` 决定，桶数在启动时按内存计算，可用模块参数 `hashsize` 调整；桶太少会拉长链并增加冲突，桶太多浪费内存；
- `IPS_CONFIRMED` 和 `nf_ct_is_dying()` 共同保护“SLAB_TYPESAFE_BY_RCU 复用”的旧对象不会被误用。

## Extensions, Expectations and Helpers

`nf_conn` 尾部是扩展区。常见扩展：

| 扩展 | 作用 |
| --- | --- |
| `nf_conn_nat` | NAT 初始化的方向、原区间/绑定信息 |
| `nf_conn_help` | 关联应用层 helper（FTP/SIP/PPTP） |
| `nf_conn_acct` | 字节/包计数 |
| `nf_conn_tstamp` | 连接开始/结束时间，用于 `conntrack -L` 时间字段 |
| `nf_conn_timeout` | 连接级自定义超时策略（`CONFIG_NF_CONNTRACK_TIMEOUT`） |
| `nf_conn_labels` | 连接标签，用于 `CONNMARK`/策略匹配 |
| `nf_conntrack_ecache` | 事件缓存，投递失败时延迟重试 |

**Expectation（期望）** 解决“控制连接里协商出动态数据连接”的问题：FTP 的 `PORT`/`PASV` 告诉对端另一个端口，helper 解析后创建 `nf_conntrack_expect`，记录预期 tuple、zone、master 与回调。后续命中该 tuple 的新包在 `init_conntrack()` 中发现 expectation，置 `IPS_EXPECTED`，设置 `ct->master`，并在 `ctinfo` 中标记为 `IP_CT_RELATED`。若没有 expectation，这类动态端口连接会被当作完全独立的新连接，iptables 的 `RELATED` 规则就匹配不到。

## Timeout, GC and Early Drop

连接确认后不会永久存在，清理有三条路径：

1. **超时**：协议 tracker 根据状态更新 `ct->timeout`（例如 TCP ESTABLISHED 默认数天，SYN_SENT 数秒，TIME_WAIT 数十秒；不是固定值，由 `nf_conntrack_*timeout` sysctl 控制）；`nf_ct_is_expired()` 在查找或 GC 时判断。
2. **GC worker**：`gc_worker()` 周期性扫描哈希桶，把过期项从链表摘除并 `nf_ct_put()`；当 netns `count` 接近上限时会触发 `early_drop`，优先删除 `IPS_ASSURED` 未置位或协议允许 early drop 的连接，为新的首包腾位置。
3. **显式删除**：`nf_ct_delete()`（`conntrack -D`、协议 FIN/RST 超时、NAT 失效、netns 退出）设置 `IPS_DYING`、从哈希桶移除、递减引用；引用归零后 `nf_conntrack_free()` 归还 slab。

```c
bool nf_ct_delete(struct nf_conn *ct, u32 portid, int report)
{
	struct nf_conn_tstamp *tstamp;
	struct net *net;

	if (test_and_set_bit(IPS_DYING_BIT, &ct->status))
		return false;

	tstamp = nf_conn_tstamp_find(ct);
	if (tstamp) {
		s32 timeout = READ_ONCE(ct->timeout) - nfct_time_stamp;

		tstamp->stop = ktime_get_real_ns();
		if (timeout < 0)
			tstamp->stop -= jiffies_to_nsecs(-timeout);
	}

	if (nf_conntrack_event_report(IPCT_DESTROY, ct,
				    portid, report) < 0) {
		/* destroy event was not delivered. nf_ct_put will
		 * be done by event cache worker on redelivery.
		 */
		nf_ct_helper_destroy(ct);
		local_bh_disable();
		__nf_ct_delete_from_lists(ct);
		nf_ct_add_to_ecache_list(ct);
		local_bh_enable();

		nf_conntrack_ecache_work(nf_ct_net(ct), NFCT_ECACHE_DESTROY_FAIL);
		return false;
	}

	net = nf_ct_net(ct);
	if (nf_conntrack_ecache_dwork_pending(net))
		nf_conntrack_ecache_work(net, NFCT_ECACHE_DESTROY_SENT);
	nf_ct_delete_from_lists(ct);
	nf_ct_put(ct);
	return true;
```

表满时的行为要分清：`nf_conntrack_max` 是全局上限，超过后新首包可能被 `NF_DROP`（日志 `nf_conntrack: table full, dropping packet`）；而 `early_drop` 只在还有空间但 bucket 压力高或创建路径尝试回收时触发，不等于不会丢包。

## Observation and Tuning

```bash
# 全局与当前 netns 视角
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
cat /proc/sys/net/netfilter/nf_conntrack_count

# 查看连接（需要 conntrack-tools）
conntrack -L -p tcp --dport 443 | head
conntrack -L -f ipv6
conntrack -E -e NEW,DESTROY

# 看超时与丢包/冲突计数
sysctl -a | grep nf_conntrack_tcp_timeout
nstat -az | grep -i conntrack
dmesg | grep -i 'nf_conntrack'

# 调大表项与桶（示例值，需结合内存）
sysctl -w net.netfilter.nf_conntrack_max=1048576
```

调优原则：

- `nf_conntrack_max` 与 `nf_conntrack_buckets` 要匹配；表项大小随扩展变化，通常每连接数百字节，调大前先看内存与 `slabinfo -X nf_conntrack`；
- 网关/NAT 设备优先缩短 `nf_conntrack_tcp_timeout_established`、优化 FIN/RST 回收，而不是只加 max；
- 容器部署时按 netns 观察 `nf_conntrack_count`，hostNetwork Pod 会直接计入宿主机 count；
- `nf_conntrack_tcp_loose=1` 允许无 SYN 的 ESTABLISHED 包建立跟踪，抓包排障时若看到“无状态却建表”先检查该开关；关闭后更严格但可能破坏不对称路由；
- 用 `conntrack -S` 看各 CPU 的 `insert_failed`、`drop`、`early_drop`、`error`，它们比单看 `count` 更能定位“表满/冲突/协议错误”。

## Relationship with Other Notes

- **[netfilter](/docs/CS/OS/Linux/net/netfilter.md)**：五个挂载点、hook 优先级、verdict 与 conntrack hook 的注册顺序；本页是 conntrack 的展开。
- **[NAT](/docs/CS/OS/Linux/net/NAT.md)**：NAT 如何基于 `nf_conn` 的 tuple 与 status 位改写报文。
- **[Route](/docs/CS/OS/Linux/net/Route.md)**：`nf_conntrack` 与路由、VRF、策略路由的交互。
- **[modern](/docs/CS/OS/Linux/net/modern.md)**：netns 视角下的 conntrack 隔离与容器网络。
- **[IP](/docs/CS/OS/Linux/net/IP.md)**：分片重组与四层协议偏移的获取。

## Links

- [netfilter](/docs/CS/OS/Linux/net/netfilter.md)
- [NAT](/docs/CS/OS/Linux/net/NAT.md)
- [network](/docs/CS/OS/Linux/net/network.md)
- [namespace](/docs/CS/OS/Linux/namespace.md)
- [performance: Network](/docs/CS/OS/Linux/Performance/Network.md)

## References

- Linux v7.2.7: `net/netfilter/nf_conntrack_core.c`, `include/net/netfilter/nf_conntrack.h`, `include/net/netfilter/nf_conntrack_tuple.h`
- [Netfilter conntrack documentation](https://docs.kernel.org/networking/nf_conntrack-sysctl.html)
- [netfilter.org: Connection Tracking System](https://www.netfilter.org/documentation/HOWTO/netfilter-extensions-HOWTO.html)

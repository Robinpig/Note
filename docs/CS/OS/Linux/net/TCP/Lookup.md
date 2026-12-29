## Introduction

版本基线 **v7.2.7**。

前面几篇讲的是 TCP 怎么建连、怎么发、怎么重传、怎么关；这一篇回答更靠前的一个问题：**一个从网卡收到的包，内核怎么知道它属于哪条连接、交给哪个 socket？**

`tcp_v4_rcv()` 拿到报文后，第一件正事不是跑状态机，也不是看拥塞窗口，而是按四元组查表。只有查到了 `struct sock`，后面的 `tcp_v4_do_rcv()`、`tcp_rcv_established()`、`tcp_rcv_state_process()` 才有对象可操作。如果查不到，内核只能根据校验和与端口情况回一个 RST，或者直接丢弃。

这件事在实现上由四张表协作完成：

- **ehash**：全身份连接表。四元组（本地地址/端口、对端地址/端口）完整、没有通配符的连接，以及 `TIME_WAIT`、`NEW_SYN_RECV` 这些“特殊状态对象”，都放在这里；收包第一站查它。
- **lhash2**：监听表。监听 socket 只绑本地地址与端口，不关心对端，所以单独放一张只用本地二元组做键的表。
- **bhash**：绑定表，按本地端口聚合，主要用于 `bind()` / `connect()` 时判断端口能否复用。
- **bhash2**：在 `bhash` 的端口粒度上补一层“本地地址 + 端口”，用于精确的绑定冲突判定。

先记住一句话：**ehash 回答“这是哪条连接”，lhash2 回答“这个新连接该交给哪个监听者”，bhash / bhash2 回答“这个本地端口现在能不能绑”。** 四张表都由 `struct inet_hashinfo` 串起来，并且按网络命名空间决定共享全局表还是各自分配。

<div style="text-align: center;">

![TCP 的四张哈希与绑定表](../../img/linux-net-tcp-hash.svg)

</div>

<p style="text-align: center;">图 1. TCP 的四张表：ehash 按全身份四元组查连接，lhash2 按本地地址与端口查监听者，bhash/bhash2 在绑定阶段判断端口与地址冲突。</p>

## Four Tables

### ehash

`inet_hashinfo` 是 IPv4 哈希表的“总插槽”，TCP 的 `tcp_hashinfo` 就是它的一个实例。表里的 `ehash`、`ehash_locks`、`ehash_mask` 三个字段共同描述连接表：桶数组、每桶自旋锁数组、桶下标掩码。

```c
struct inet_hashinfo {
	/* This is for sockets with full identity only.  Sockets here will
	 * always be without wildcards and will have the following invariant:
	 *
	 *          TCP_ESTABLISHED <= sk->sk_state < TCP_CLOSE
	 *
	 */
	struct inet_ehash_bucket	*ehash;
	spinlock_t			*ehash_locks;
	unsigned int			ehash_mask;
	unsigned int			ehash_locks_mask;

	/* Ok, let's try this, I give up, we do need a local binding
	 * TCP hash as well as the others for fast bind/connect.
	 */
	struct kmem_cache		*bind_bucket_cachep;
	/* This bind table is hashed by local port */
	struct inet_bind_hashbucket	*bhash;
	struct kmem_cache		*bind2_bucket_cachep;
	/* This bind table is hashed by local port and sk->sk_rcv_saddr (ipv4)
	 * or sk->sk_v6_rcv_saddr (ipv6). This 2nd bind table is used
	 * primarily for expediting bind conflict resolution.
	 */
	struct inet_bind_hashbucket	*bhash2;
	unsigned int			bhash_size;

	/* The 2nd listener table hashed by local port and address */
	unsigned int			lhash2_mask;
	struct inet_listen_hashbucket	*lhash2;

	bool				pernet;
} ____cacheline_aligned_in_smp;
```

源码注释里的状态范围是早期写法；读实现时看实际入表对象更准确：**full identity 的 socket 都可能进 ehash**，包括处于中间状态的 `tcp_sock`、没有 `tcp_sock` 的 `inet_timewait_sock`，以及半连接阶段的 `request_sock`。它们的共同点是：本地与对端地址、端口都能唯一确定一条连接（再叠加网络命名空间和绑定设备约束）。

读 ehash 有三个实现细节：

1. **桶链是 `hlist_nulls`，不是普通 `hlist`**。每个节点末尾有一个“空指针哨兵”，哨兵里编码了桶下标。并发删除或 rehash 时节点可能被挪到别的链，读者发现走到的哨兵值与本次查找的 `slot` 对不上，就从头再查一遍。
2. **读侧靠 RCU 无锁遍历，写侧靠桶锁**。`ehash_locks` 是独立的自旋锁数组，和 `ehash` 的桶数不一定相同；锁数组有自己的 mask，用来降低锁的粒度冲突。
3. **拿到引用后必须复查**。匹配到节点后先 `refcount_inc_not_zero()`，如果对象正在被销毁，引用加不上就跳过；加上引用后还要再调一次 `inet_match()`，因为从匹配到加引用之间对象可能已经改绑或被 unhash。

### lhash2

监听对象不指定对端，不能放进 ehash。`lhash2` 用 **本地绑定地址 + 本地端口** 做哈希键，桶里放的是 `TCP_LISTEN` 的 `sock`。

查找时不会直接查一个“通配大桶”，而是分两轮：

1. 先按报文的目的地址 `daddr` 和目的端口 `hnum` 算 `ipv4_portaddr_hash(net, daddr, hnum)`，查“精确绑定到这个地址”的桶；
2. 如果没有合适的监听者，再把地址换成 `INADDR_ANY` 查通配桶。

所以同一主机上可以同时存在 `0.0.0.0:80` 和 `10.0.0.1:80` 两个监听者；目的地址是 `10.0.0.1` 时优先命中精确绑定的那个。两个桶里都可能挂多个候选（比如绑定不同设备、IPv4/IPv6 双栈、`SO_REUSEPORT` 组），这时靠 `compute_score()` 打分选出最佳候选。

### bhash and bhash2

`bhash` 按本地端口聚合，元素是 `struct inet_bind_bucket`。每个 bind bucket 记录绑定在这个端口上的 socket，并带有 `fastreuse`、`fastreuseport` 这类快速复用标记。它的设计目标是让 `bind()` 和自动选端口时**先按端口快速过滤**，避免每次都遍历所有绑定项。

但只按端口聚合无法区分“同一个端口绑在不同本地地址上”和“完全冲突”。于是有了 `bhash2`：键是本地端口 + 本地地址（IPv4 用 `sk_rcv_saddr`，IPv6 用 `sk_v6_rcv_saddr`，另外还带 l3mdev 约束）。`bhash` 负责“端口这一层能不能复用”，`bhash2` 负责“地址 + 端口这一层是否冲突”。

在 `__inet_hash_connect()` 选完可用端口后，内核会在 `bhash2` 里找到或创建对应的 `inet_bind2_bucket`，把 socket 挂进两张绑定表；建立连接时再写入 ehash。于是同一 socket 在生命周期里可能先后出现在绑定表和连接表中，**绑定表解决“本地资源占用”，ehash 解决“收包分流”**，两者目的不同。

## Hash and Namespace

### Full-Identity Hash

ehash 的哈希值不是把四元组简单拼接，而是用带密钥的 `jhash` 混合后再加上本地端口：

```c
u32 inet_ehashfn(const struct net *net, const __be32 laddr,
		 const __u16 lport, const __be32 faddr,
		 const __be16 fport)
{
	return lport + __inet_ehashfn(laddr, 0, faddr, fport,
				      inet_ehash_secret + net_hash_mix(net));
}
```

这段代码能读出三个设计点：

- **密钥随机化**：`inet_ehash_secret` 在初始化时随机生成，避免外部根据四元组构造固定哈希冲突来打热点桶（哈希洪水）。
- **网络命名空间参与哈希**：`net_hash_mix(net)` 把 netns 混进密钥，所以不同 netns 的连接不会因为相同四元组而挤到同一个桶（即便共用全局表，也能分散）。
- **端口单独相加**：地址部分由 `__inet_ehashfn()` 处理，本地端口在最后线性叠加，保证同一地址对下的不同本地端口不会总是落到同一个桶。

sock 上会缓存自己的哈希值 `sk_hash`。查找时先比较 `sk_hash != hash`，不等就跳过，比逐字段调用 `inet_match()` 便宜得多；相等时才检查真正的匹配条件：`net_eq(sock_net(sk), net)`、`sk_portpair`、`sk_addrpair`，以及 `inet_sk_bound_dev_eq()` 对绑定设备的约束。

### Per-Net Hashinfo

`tcp_hashinfo` 是全局符号，但一个 netns 不一定直接用它：

```c
static void __net_init tcp_set_hashinfo(struct net *net)
{
	struct inet_hashinfo *hinfo;
	unsigned int ehash_entries;
	struct net *old_net;

	if (net_eq(net, &init_net))
		goto fallback;

	old_net = current->nsproxy->net_ns;
	ehash_entries = READ_ONCE(old_net->ipv4.sysctl_tcp_child_ehash_entries);
	if (!ehash_entries)
		goto fallback;

	ehash_entries = roundup_pow_of_two(ehash_entries);
	hinfo = inet_pernet_hashinfo_alloc(&tcp_hashinfo, ehash_entries);
	if (!hinfo) {
		pr_warn("Failed to allocate TCP ehash (entries: %u) "
			"for a netns, fallback to the global one\n",
			ehash_entries);
fallback:
		hinfo = &tcp_hashinfo;
		ehash_entries = tcp_hashinfo.ehash_mask + 1;
	}

	net->ipv4.tcp_death_row.hashinfo = hinfo;
	net->ipv4.tcp_death_row.sysctl_max_tw_buckets = ehash_entries / 2;
	net->ipv4.sysctl_max_syn_backlog = max(128U, ehash_entries / 128);
}
```

`tcp_get_hashinfo(sk)` 并不直接返回 `&tcp_hashinfo`，而是从 `sock_net(sk)->ipv4.tcp_death_row.hashinfo` 取。这样做的后果是：

- `init_net` 永远回退到全局表；
- 新建 netns 若 `sysctl_tcp_child_ehash_entries` 为 0，也回退到全局表；
- 非 0 时会按 2 的幂分配一张独立的 ehash/lhash2 表；失败也只告警回退，不影响 netns 创建。

选独立表时，`max_tw_buckets = ehash_entries / 2`、`max_syn_backlog = max(128, ehash_entries / 128)`。所以在容器或 netns 环境里看到 ehash 规模和 host 不一致，先看这个 sysctl 和该 netns 的 `tcp_death_row.hashinfo`，不要只看 `/proc/sys/net/ipv4/tcp_max_tw_buckets` 的全局值。

## Receive Lookup

<div style="text-align: center;">

![TCP 收包查找路径](../../img/linux-net-tcp-lookup.svg)

</div>

<p style="text-align: center;">图 2. 收包查找：先试 skb 预取的 socket，再查 ehash；未命中转 lhash2 查监听者，最后按 refcounted 语义决定引用计数怎么处理。</p>

### Entry: Early Demux First

收包查找的入口是 `__inet_lookup_skb()`。它先看 `skb->sk` 是否已经被更早的路径预取（early demux），命中就直接拿走；否则才真正按四元组查表。

```c
static inline struct sock *__inet_lookup_skb(struct sk_buff *skb,
					     int doff,
					     const __be16 sport,
					     const __be16 dport,
					     const int sdif,
					     bool *refcounted)
{
	struct net *net = skb_dst_dev_net_rcu(skb);
	const struct iphdr *iph = ip_hdr(skb);
	struct sock *sk;

	sk = inet_steal_sock(net, skb, doff, iph->saddr, sport, iph->daddr, dport,
			     refcounted, inet_ehashfn);
	if (IS_ERR(sk))
		return NULL;
	if (sk)
		return sk;

	return __inet_lookup(net, skb, doff, iph->saddr, sport,
			     iph->daddr, dport, inet_iif(skb), sdif,
			     refcounted);
}
```

`inet_steal_sock()` 只在 `skb->sk` 已经有值时才有意义。预取命中还有一个小分支：如果预取的是 `TCP_LISTEN` 且带 `prefetched` 标记，仍然要调用一次 `inet_lookup_reuseport()`，因为同一个监听组的连接可能应分给另一个监听者；普通 `TCP_ESTABLISHED` 则直接复用，不走完整查找。

查表时的引用计数语义藏在 `refcounted` 里：

```c
static inline struct sock *__inet_lookup(struct net *net,
					 struct sk_buff *skb, int doff,
					 const __be32 saddr, const __be16 sport,
					 const __be32 daddr, const __be16 dport,
					 const int dif, const int sdif,
					 bool *refcounted)
{
	u16 hnum = ntohs(dport);
	struct sock *sk;

	sk = __inet_lookup_established(net, saddr, sport,
				       daddr, hnum, dif, sdif);
	*refcounted = true;
	if (sk)
		return sk;
	*refcounted = false;
	return __inet_lookup_listener(net, skb, doff, saddr,
				      sport, daddr, hnum, dif, sdif);
}
```

ehash 命中时对象带有引用（`refcounted = true`），调用者用完要 `sock_put()`；listener 命中时是 RCU 保护下借来的指针（`refcounted = false`），不能无条件 `sock_put()`，也不能在 RCU 读临界区外继续持有。**这一个布尔值是查找路径最容易出错的地方**：同一个 `sk` 指针，可能来自两条引用规则不同的路径。

### Established Lookup

真正的全身份查找在 `__inet_lookup_established()`：

```c
struct sock *__inet_lookup_established(const struct net *net,
				       const __be32 saddr, const __be16 sport,
				       const __be32 daddr, const u16 hnum,
				       const int dif, const int sdif)
{
	const __portpair ports = INET_COMBINED_PORTS(sport, hnum);
	INET_ADDR_COOKIE(acookie, saddr, daddr);
	const struct hlist_nulls_node *node;
	struct inet_ehash_bucket *head;
	struct inet_hashinfo *hashinfo;
	unsigned int hash, slot;
	struct sock *sk;

	hashinfo = net->ipv4.tcp_death_row.hashinfo;
	hash = inet_ehashfn(net, daddr, hnum, saddr, sport);
	slot = hash & hashinfo->ehash_mask;
	head = &hashinfo->ehash[slot];

begin:
	sk_nulls_for_each_rcu(sk, node, &head->chain) {
		if (sk->sk_hash != hash)
			continue;
		if (likely(inet_match(net, sk, acookie, ports, dif, sdif))) {
			if (unlikely(!refcount_inc_not_zero(&sk->sk_refcnt)))
				goto out;
			if (unlikely(!inet_match(net, sk, acookie,
						 ports, dif, sdif))) {
				sock_gen_put(sk);
				goto begin;
			}
			goto found;
		}
	}
	/*
	 * if the nulls value we got at the end of this lookup is
	 * not the expected one, we must restart lookup.
	 * We probably met an item that was moved to another chain.
	 */
	if (get_nulls_value(node) != slot)
		goto begin;
out:
	sk = NULL;
found:
	return sk;
}
```

逐段读：

- **哈希入参顺序**：收包拿到的 `saddr/sport` 是报文源端，也就是本机的“对端”；`daddr/hnum` 是报文目的端，也就是本机的本地地址与端口。函数内部按 `inet_ehashfn(net, 本地地址, 本地端口, 对端地址, 对端端口)` 组织参数，所以调用时写的是 `(net, daddr, hnum, saddr, sport)`。
- **快筛**：`sk->sk_hash != hash` 直接跳过，避免对桶里大量无关连接做多次字段比较。
- **匹配**：`INET_ADDR_COOKIE` 把地址对编码成可一次比较的值，`INET_COMBINED_PORTS` 把端口对编码成整数；`inet_match()` 比较这两个值、`sock_net` 与 `bound_dev_if`。
- **引用失败**：`refcount_inc_not_zero()` 说明对象正在释放（引用已归零），不能使用，继续找下一个。
- **加引用后复查**：防止对象在“匹配成功”和“加引用”之间被改绑或重新哈希；复查失败就 `sock_gen_put()` 归还引用，从头再查。
- **nulls 重查**：走到链尾的哨兵值不等于当前 `slot`，说明遍历期间该节点被移动（比如 rehash 或桶链变化），本次遍历结果不可信，`goto begin`。

注意这里没有对 `sk_state` 做“必须是 ESTABLISHED”的判断。ehash 里本来就可能放着 `TIME_WAIT`、`NEW_SYN_RECV` 和正在关闭的 `tcp_sock`；它们的状态由 `tcp_v4_rcv()` 在拿到 socket 之后再分流。

### Listener Lookup

当 ehash 没有命中，`__inet_lookup_listener()` 接手：

```c
struct sock *__inet_lookup_listener(const struct net *net,
				    struct sk_buff *skb, int doff,
				    const __be32 saddr, __be16 sport,
				    const __be32 daddr, const unsigned short hnum,
				    const int dif, const int sdif)
{
	struct inet_listen_hashbucket *ilb2;
	struct inet_hashinfo *hashinfo;
	struct sock *result = NULL;
	unsigned int hash2;

	/* Lookup redirect from BPF */
	if (static_branch_unlikely(&bpf_sk_lookup_enabled)) {
		result = inet_lookup_run_sk_lookup(net, IPPROTO_TCP, skb, doff,
						   saddr, sport, daddr, hnum, dif,
						   sdif);
		if (result)
			goto done;
	}

	hashinfo = net->ipv4.tcp_death_row.hashinfo;
	hash2 = ipv4_portaddr_hash(net, daddr, hnum);
	ilb2 = inet_lhash2_bucket(hashinfo, hash2);

	result = inet_lhash2_lookup(net, ilb2, skb, doff,
				    saddr, sport, daddr, hnum,
				    dif, sdif);
	if (result)
		goto done;

	/* Lookup lhash2 with INADDR_ANY */
	hash2 = ipv4_portaddr_hash(net, htonl(INADDR_ANY), hnum);
	ilb2 = inet_lhash2_bucket(hashinfo, hash2);

	result = inet_lhash2_lookup(net, ilb2, skb, doff,
				    saddr, sport, htonl(INADDR_ANY), hnum,
				    dif, sdif);
done:
	if (IS_ERR(result))
		return NULL;
	return result;
}
```

`ipv4_portaddr_hash()` 的实现是 `jhash_1word(addr, net_hash_mix(net)) ^ port`；它和 ehash 的四元组哈希是两个独立的哈希空间。先精确地址、后 `INADDR_ANY` 的顺序决定了“具体绑定优先于通配绑定”。

桶里如何选胜者，由 `compute_score()` 决定：

```c
static inline int compute_score(struct sock *sk, const struct net *net,
				const unsigned short hnum, const __be32 daddr,
				const int dif, const int sdif)
{
	int score = -1;

	if (net_eq(sock_net(sk), net) && READ_ONCE(sk->sk_num) == hnum &&
			!ipv6_only_sock(sk)) {
		if (sk->sk_rcv_saddr != daddr)
			return -1;

		if (!inet_sk_bound_dev_eq(net, sk->sk_bound_dev_if, dif, sdif))
			return -1;
		score =  sk->sk_bound_dev_if ? 2 : 1;

		if (sk->sk_family == PF_INET)
			score++;
		if (READ_ONCE(sk->sk_incoming_cpu) == raw_smp_processor_id())
			score++;
	}
	return score;
}
```

把打分拆开看：

- **硬条件**：同一个 netns、`sk_num`（本地端口）等于目的端口、不是 `IPV6_V6ONLY`、`sk_rcv_saddr` 等于目的地址、绑定设备匹配。任一不满足，直接返回 `-1`，不参与竞争。
- **软加分**：绑定了 `sk_bound_dev_if` 的监听者得 2 分（比未绑设备的 1 分更具体）；`PF_INET` 监听者不加分约束时得 1 分（在双栈场景中让纯 IPv4 socket 略占优）；`sk_incoming_cpu` 与当前处理 CPU 相同再得 1 分（配合 `SO_INCOMING_CPU` 做 CPU 亲和）。

`inet_lhash2_lookup()` 遍历桶时只在 `score > hiscore` 时更新结果，因此：**高分覆盖低分，同分先到先得**。拿到最高分候选后，如果它开了 `SO_REUSEPORT`，还会调用 `inet_lookup_reuseport()` 在组内重新选一次。

BPF 的 `sk_lookup` 是另一条入口：`bpf_sk_lookup_enabled` 这个 static key 打开时，先运行挂载在 netns 上的 `BPF_PROG_TYPE_SK_LOOKUP` 程序；程序可以直接返回一个 socket 完成重定向，也可以返回 `SK_PASS` 让内核继续正常查表。它常用于把特定端口的连接强制交给某个监听者，或在多监听者之间做自定义分发。

### Reuseport

```c
struct sock *inet_lookup_reuseport(const struct net *net, struct sock *sk,
				   struct sk_buff *skb, int doff,
				   const __be32 saddr, const __be16 sport,
				   const __be32 daddr, unsigned short hnum,
				   inet_ehashfn_t *ehashfn)
{
	struct sock *reuse_sk = NULL;
	u32 phash;

	if (sk->sk_reuseport) {
		phash = INDIRECT_CALL_2(ehashfn, udp_ehashfn, inet_ehashfn,
					net, daddr, hnum, saddr, sport);
		reuse_sk = reuseport_select_sock(sk, phash, skb, doff);
	}
	return reuse_sk;
}
```

这里用的 `phash` 仍然是同一条四元组的哈希，所以同一个源地址/源端口的连接会稳定落到组内同一个 socket。`reuseport_select_sock()` 里先看组上有没有挂 BPF 程序：

- `BPF_PROG_TYPE_SK_REUSEPORT`：程序拿到 `sk_reuseport_md`，可以直接返回组内某个 socket；
- 经典 cBPF 过滤器：返回一个数组下标（`skb` 过滤后选 index）；
- 都没有或 BPF 未给出结果：回到哈希选择 `reuseport_select_sock_by_hash()`。

哈希选择的核心是 `reciprocal_scale(hash, num_socks)`：把 32 位 hash 均匀映射到 `[0, num_socks)`，然后从该下标开始循环，跳过不可用的成员；如果组里有成员设置了 `sk_incoming_cpu`，循环时会优先返回与当前 CPU 匹配的那个。这样即使没有 BPF，`SO_REUSEPORT` 也能同时做连接分摊与 CPU 亲和。

几个工程结论：

- **选择发生在 SYN 到达时**，不是 `accept()` 时。所以同一个监听组内，每个新连接在创建 request_sock 时就决定了归属 listener；
- **组内成员数量变化会改变映射**。`num_socks` 参与取模，扩缩容时一部分连接的 hash 落点会变；这不是 bug，是哈希分片的本性；
- **CPU 亲和不是强保证**。`sk_incoming_cpu` 只在组里有成员设置时生效，且选不到同 CPU 时会退回 `first_valid_sk`，不能把它当成严格的 per-CPU 分片。

### No Socket

查遍 ehash 与 lhash2 都没结果时，`tcp_v4_rcv()` 走 `no_tcp_socket`。它仍然要做两件事：

1. 用 `xfrm4_policy_check(NULL, ...)` 检查 IPsec 策略；被策略拒绝的包直接丢；
2. 用 `tcp_checksum_complete()` 确认校验和；校验和不对就计入 `TCP_MIB_CSUMERRORS` 丢弃，校验和正确才回 `tcp_v4_send_reset(NULL, skb, ...)`。

这一点常被忽略：**不是“没监听就回 RST”，而是“没 socket 且校验和正确才回 RST”**。给一个关闭的端口发伪造源地址的 SYN，如果校验和不对或策略拒绝，内核不会替你回 RST；反之，开放端口收到不匹配的 ACK 之类也可能由状态机回 RST。区分“端口没开”和“包被策略/校验和丢掉”，在抓包时看 RST 的源端与序列号是否合法即可。

## Bind and Port Selection

收包查表解决“已有连接怎么分流”，发包前还要先回答“本地端口用哪个、能不能用”。

### Auto Source Port

没有显式 `bind()` 的客户端调用 `connect()` 时，`inet_hash_connect()` 会在 `ip_local_port_range` 里挑选源端口，再检查该端口与四元组是否冲突。核心实现是 `__inet_hash_connect()`：

```c
int __inet_hash_connect(struct inet_timewait_death_row *death_row,
		struct sock *sk, u64 port_offset,
		u32 hash_port0,
		int (*check_established)(struct inet_timewait_death_row *,
			struct sock *, __u16, struct inet_timewait_sock **,
			bool rcu_lookup, u32 hash))
{
	struct inet_hashinfo *hinfo = death_row->hashinfo;
	struct inet_bind_hashbucket *head, *head2;
	struct inet_timewait_sock *tw = NULL;
	int port = inet_sk(sk)->inet_num;
	struct net *net = sock_net(sk);
	struct inet_bind2_bucket *tb2;
	struct inet_bind_bucket *tb;
	int step, scan_step, l3mdev;
	u32 index, max_rand_step;
	bool tb_created = false;
	u32 remaining, offset;
	int ret, i, low, high;
	bool local_ports;

	if (port) {
		local_bh_disable();
		ret = check_established(death_row, sk, port, NULL, false,
					hash_port0 + port);
		local_bh_enable();
		return ret;
	}

	l3mdev = inet_sk_bound_l3mdev(sk);

	local_ports = inet_sk_get_local_port_range(sk, &low, &high);
	step = local_ports ? 1 : 2;
	scan_step = step;
	max_rand_step = READ_ONCE(net->ipv4.sysctl_ip_local_port_step_width);

	high++; /* [32768, 60999] -> [32768, 61000[ */
	remaining = high - low;
	if (!local_ports && remaining > 1)
		remaining &= ~1U;

	get_random_sleepable_once(table_perturb,
				  INET_TABLE_PERTURB_SIZE * sizeof(*table_perturb));
	index = port_offset & (INET_TABLE_PERTURB_SIZE - 1);

	offset = READ_ONCE(table_perturb[index]) + (port_offset >> 32);
	offset %= remaining;

	/* In first pass we try ports of @low parity.
	 * inet_csk_get_port() does the opposite choice.
	 */
	if (!local_ports)
		offset &= ~1U;

	if (max_rand_step && remaining > 1) {
		u32 range = remaining / step;
		u32 upper_bound;

		upper_bound = min(range, max_rand_step);
		scan_step = get_random_u32_inclusive(1, upper_bound);
		while (gcd(scan_step, range) != 1) {
			scan_step++;
			/* if both scan_step and range are even gcd won't be 1 */
			if (!(scan_step & 1) && !(range & 1))
				scan_step++;
			if (unlikely(scan_step > upper_bound)) {
				scan_step = 1;
				break;
			}
		}
		scan_step *= step;
	}
```

这段初始化逻辑做了几层分摊：

- **显式端口直接检查**：`if (port)` 说明 socket 已经指定了本地端口，只验证四元组是否可建立，不再扫描；
- **奇偶两轮扫描**：普通端口范围按 `step = 2` 先扫一种奇偶，再扫另一种，避免同一时刻大量连接集中撞向同一批端口；
- **随机起点**：`table_perturb` 是按 port_offset 取扰动的表，起点不是每次从 `low` 开始；
- **随机步长**：`sysctl_ip_local_port_step_width` 给一个随机步长，并用 `gcd(scan_step, range) == 1` 保证在端口环上能走遍全部位置，避免固定步长撞上特殊周期。

扫描循环里先无锁读 `bhash` 桶看有没有 `fastreuse / fastreuseport`，命中快速跳过；需要精确检查时再拿锁调用 `check_established()`。`check_established` 在 TCP 里最终走到 `__inet_check_established()`，它会检查四元组是否已被占用；遇到 `TCP_TIME_WAIT` 时可以交给 `tcp_twsk_unique()` 判断能否复用这个元组。

选到端口后，后半段把 socket 加入 `bhash2` 和 `ehash`：

```c
	/* Find the corresponding tb2 bucket since we need to
	 * add the socket to the bhash2 table as well
	 */
	head2 = inet_bhashfn_portaddr(hinfo, sk, net, port);
	spin_lock(&head2->lock);

	tb2 = inet_bind2_bucket_find(head2, net, port, l3mdev, sk);
	if (!tb2) {
		tb2 = inet_bind2_bucket_create(hinfo->bind2_bucket_cachep, net,
					       head2, tb, sk);
		if (!tb2)
			goto error;
		tb2->fastreuse = -1;
		tb2->fastreuseport = -1;
	}

	/* Here we want to add a little bit of randomness to the next source
	 * port that will be chosen. We use a max() with a random here so that
	 * on low contention the randomness is maximal and on high contention
	 * it may be inexistent.
	 */
	i = max_t(int, i, get_random_u32_below(8) * step);
	WRITE_ONCE(table_perturb[index], READ_ONCE(table_perturb[index]) + i + step);

	/* Head lock still held and bh's disabled */
	inet_bind_hash(sk, tb, tb2, port);
	sk->sk_userlocks |= SOCK_CONNECT_BIND;

	if (sk_unhashed(sk)) {
		inet_sk(sk)->inet_sport = htons(port);
		inet_ehash_nolisten(sk, (struct sock *)tw, NULL);
```

这里有两个容易忽略的点：

- **扫描代价有上界也依赖随机性**：`table_perturb[index] += i + step` 让下一次从相近起点的连接跳过一段，高并发下相当于一个无锁的“端口游标”；
- **绑定与哈希是两步**：先 `inet_bind_hash()` 把本地绑定关系挂进 `bhash/bhash2`，再 `inet_ehash_nolisten()` 在连接身份确定后进 ehash。中间失败会回滚；这也是为什么测试里可能看到“端口已绑定但尚未出现在 `ss -tan`”的短暂窗口。

### TIME_WAIT Reuse

`tcp_twsk_unique()` 决定主动建连时能不能复用一条处于 `TIME_WAIT` 的元组。它的条件不是“端口看起来空就复用”，而是围绕时间戳与序列空间安全展开：

```c
int tcp_twsk_unique(struct sock *sk, struct sock *sktw, void *twp)
{
	int reuse = READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_tw_reuse);
	const struct inet_timewait_sock *tw = inet_twsk(sktw);
	const struct tcp_timewait_sock *tcptw = tcp_twsk(sktw);
	struct tcp_sock *tp = tcp_sk(sk);
	int ts_recent_stamp;
	u32 reuse_thresh;

	if (READ_ONCE(tw->tw_substate) == TCP_FIN_WAIT2)
		reuse = 0;

	if (reuse == 2) {
		/* Still does not detect *everything* that goes through
		 * lo, since we require a loopback src or dst address
		 * or direct binding to 'lo' interface.
		 */
		bool loopback = false;
		if (tw->tw_bound_dev_if == LOOPBACK_IFINDEX)
			loopback = true;
#if IS_ENABLED(CONFIG_IPV6)
		if (tw->tw_family == AF_INET6) {
			if (ipv6_addr_loopback(&tw->tw_v6_daddr) ||
			    ipv6_addr_v4mapped_loopback(&tw->tw_v6_daddr) ||
			    ipv6_addr_loopback(&tw->tw_v6_rcv_saddr) ||
			    ipv6_addr_v4mapped_loopback(&tw->tw_v6_rcv_saddr))
				loopback = true;
		} else
#endif
		{
			if (ipv4_is_loopback(tw->tw_daddr) ||
			    ipv4_is_loopback(tw->tw_rcv_saddr))
				loopback = true;
		}
		if (!loopback)
			reuse = 0;
	}

	/* With PAWS, it is safe from the viewpoint
	   of data integrity. Even without PAWS it is safe provided sequence
	   spaces do not overlap i.e. at data rates <= 80Mbit/sec.

	   Actually, the idea is close to VJ's one, only timestamp cache is
	   held not per host, but per port pair and TW bucket is used as state
	   holder.

	   If TW bucket has been already destroyed we fall back to VJ's scheme
	   and use initial timestamp retrieved from peer table.
	 */
	ts_recent_stamp = READ_ONCE(tcptw->tw_ts_recent_stamp);
	reuse_thresh = READ_ONCE(tw->tw_entry_stamp) +
		       READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_tw_reuse_delay);
	if (ts_recent_stamp &&
	    (!twp || (reuse && time_after32(tcp_clock_ms(), reuse_thresh)))) {
		/* inet_twsk_hashdance_schedule() sets sk_refcnt after putting twsk
		 * and releasing the bucket lock.
		 */
		if (unlikely(!refcount_inc_not_zero(&sktw->sk_refcnt)))
			return 0;

		/* In case of repair and re-using TIME-WAIT sockets we still
		 * want to be sure that it is safe as above but honor the
		 * sequence numbers and time stamps set as part of the repair
		 * process.
		 *
		 * Without this check re-using a TIME-WAIT socket with TCP
		 * repair would accumulate a -1 on the repair assigned
		 * sequence number. The first time it is reused the sequence
		 * is -1, the second time -2, etc. This fixes that issue
		 * without appearing to create any others.
		 */
		if (likely(!tp->repair)) {
			u32 seq = tcptw->tw_snd_nxt + 65535 + 2;

			if (!seq)
				seq = 1;
			WRITE_ONCE(tp->write_seq, seq);
			tp->rx_opt.ts_recent	   = READ_ONCE(tcptw->tw_ts_recent);
			tp->rx_opt.ts_recent_stamp = ts_recent_stamp;
		}

		return 1;
	}

	return 0;
}
```

接着还要看时间戳是否可用、`tw_ts_recent_stamp` 是否在允许窗口内等条件。实践上要抓三层口径：

- `net.ipv4.tcp_tw_reuse` 控制主动发起新连接时是否允许复用 `TIME_WAIT` 元组（注意是发起连接的一方复用，不是监听方）；
- `tw_substate == TCP_FIN_WAIT2` 的轻量块不允许按 `TIME_WAIT` 规则复用；
- 即便允许复用，也要过时间戳/序列号判断，避免把新连接 SYN 与旧连接的延迟包混在一起。

## Socket Release

同一张 ehash 里混着三种控制块，释放路径也必须按状态区分：

```c
void sock_gen_put(struct sock *sk)
{
	if (!refcount_dec_and_test(&sk->sk_refcnt))
		return;

	if (sk->sk_state == TCP_TIME_WAIT)
		inet_twsk_free(inet_twsk(sk));
	else if (sk->sk_state == TCP_NEW_SYN_RECV)
		reqsk_free(inet_reqsk(sk));
	else
		sk_free(sk);
}
```

所以查找路径拿到的 `sk` 不能只看“状态是 LISTEN 还是 ESTABLISHED”，还要知道它是哪一种对象——`TCP_TIME_WAIT` 是 `inet_timewait_sock`，`TCP_NEW_SYN_RECV` 是 `request_sock`，其余才是完整 `sock`。把 `struct sock *` 强转成 `struct tcp_sock *` 之前必须确认状态，否则会读到完全不同的内存布局。

## Operations and Observability

查表相关的问题，通常先问三件事：包有没有命中、命中了谁、没命中为什么。

```bash
# 看连接表（ss 通过 inet_diag 导出 ehash / 监听表的聚合结果）
ss -tan | head -30
ss -lnt
ss -tan state time-wait | wc -l

# 看查表/监听队列相关的 TCP 扩展计数
nstat -az | grep -E 'TcpExt(Listener|TCPBacklogDrop|TCPReqQFullDrop|TCPSynRetrans|ListenDrops)'
```

`ss` 能看到的是查表之后的“结果”，看不到每一次查找。需要看单次查找时，通常用 tracepoint / kprobe 观察 `tcp_v4_rcv` 或 `__inet_lookup_established` 的返回值；线上更常见的是通过丢包计数定位：

- **`TcpExtListenOverflows` / `TcpExtListenDrops` 涨**：新 SYN 进来了，但 listener 的全连接队列或半连接队列满，问题在 backlog 与 `accept()` 消费速度，不是哈希表；
- **`TcpExtTCPReqQFullDrop` 涨**：半连接队列拒绝新 SYN，配合 `tcp_max_syn_backlog`、`tcp_syncookies` 看；
- **`TcpExtTCPBacklogDrop` 涨**：socket 正被用户态持有，backlog 排队也满了，通常是同一连接上软中断与进程上下文竞争激烈，或者单 socket 处理热点；
- **大量 `TIME_WAIT` 且本地端口分布集中**：看端口范围、连接复用与主动关闭方；仅靠 `tcp_tw_reuse` 不是万能药，因为它只影响发起连接时的元组复用判断。

另外，用 `SO_REUSEPORT` 时排障要按组内所有 listener 一起看：`ss -lntp` 会列出多个同端口监听者，单看一个进程的 `accept()` 可能以为连接丢了，实际是被哈希/BPF 分到同组另一个 socket 上。

## Links

- [TCP 选项协商](/docs/CS/OS/Linux/net/TCP/Options.md)
- [TCP 目录枢纽](/docs/CS/OS/Linux/net/TCP/README.md)
- [TCP 状态机与收包分派](/docs/CS/OS/Linux/net/TCP/State.md)
- [TCP 建连](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)
- [TCP 数据面](/docs/CS/OS/Linux/net/TCP/TCP.md)
- [socket](/docs/CS/OS/Linux/net/socket.md)
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md)

## References

- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html)
- [RFC 6056: Recommendations for Transport-Protocol Port Randomization](https://www.rfc-editor.org/rfc/rfc6056.html)
- [Linux kernel networking documentation](https://docs.kernel.org/networking/index.html)
- [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
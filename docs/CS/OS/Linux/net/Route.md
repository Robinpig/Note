## Introduction

路由子系统回答一个核心问题：**这个包该从哪块网卡、发往哪个下一跳**。它由两部分组成——内核里维护的**转发表 FIB**（Forwarding Information Base），以及收发路径上对 FIB 的**查找**。

但 FIB 并不是路由的全部。一次完整的路由决策其实串了三件事：

1. **选表**：这包属于哪个路由表？由 `fib_rules` 策略规则决定；
2. **选前缀**：表里哪条前缀最长匹配？由 LC-trie 决定；
3. **选动作**：这个前缀是「本机收」「转发」「广播」还是「直接拒绝」？由 `fib_result.type` 决定，输入方向还要再验一次源地址。

本笔记聚焦 FIB 表本体、查找过程与收发两条路径上的判定。查找的**结果对象**（`dst_entry`/`rtable`/`flowi`）如何挂到 socket 与 SKB 上，见 [socket 的 Route 章](/docs/CS/OS/Linux/net/socket.md)；查到下一跳之后如何解析 MAC，见 [Neighbor](/docs/CS/OS/Linux/net/Neighbor.md)；IPv6 的独立实现见 [IPv6](/docs/CS/OS/Linux/net/IPv6.md)。

<div style="text-align: center;">

![路由查找主线](../img/linux-net-route-lookup.svg)

</div>

<p style="text-align: center;">图 1. 路由查找主线：flowi 先按策略规则选出 FIB 表，LC-trie 做最长前缀匹配，命中 fib_info/nexthop 后得到下一跳与出口；路由只决定下一跳 IP，MAC 交给邻居子系统。</p>

## Mental Model: Three Independent Decisions

初学路由最容易把三个层次揉在一起。先把它们拆开，后面读源码会顺很多：

| 问题 | 谁来回答 | 关键对象 | 失败时表现 |
| :-- | :-- | :-- | :-- |
| 这包查哪张表？ | `fib_rules_lookup()` | `struct fib_rule`、`flowi4` | 规则返回 `-EAGAIN` 继续下一条，全部不匹配 `-ESRCH` |
| 表里哪个前缀最匹配？ | `fib_table_lookup()` | LC-trie、`fib_alias`、`fib_info` | 无路由返回 `-EAGAIN` |
| 查到后干什么？ | `fib_result.type` + 调用方 | `RTN_LOCAL/UNICAST/BLACKHOLE...` | 本机收、转发、拒绝或丢弃 |

一个常见误解是「路由表查到了就一定能转发」。**路由只描述路径，不保证源地址合法、也不保证策略允许**：

- 输出方向：显式指定的源地址必须是本机地址（除非 `FLOWI_FLAG_ANYSRC`），出口设备必须存在且 up；
- 输入方向：即使 FIB 说可以转发，还要过 `ip_forward` 开关、TTL、netfilter `FORWARD`，以及反向路径过滤 `rp_filter`；
- 路由结果只是挂在 SKB 上的 `dst`，真正送达还要过 [邻居子系统](/docs/CS/OS/Linux/net/Neighbor.md)、[Qdisc](/docs/CS/OS/Linux/net/Qdisc.md) 与驱动。

## Lookup Timing

路由查找在两个方向发生：

- **发送（输出）**：本机进程发包时，在 `ip_queue_xmit` / `ip_local_out` 之前调用 `ip_route_output_*`，确定出口网卡与下一跳；查找条件由 `struct flowi4` 描述（源/目的 IP、ToS/DSCP、出口约束 `oif`、mark、uid、l3mdev 等）；
- **接收（输入）**：网卡收到包、在 `ip_rcv_finish` 里调用 `ip_route_input`，根据目的地址判断——是本机收（挂 `ip_local_deliver`）、还是转发（走 `FORWARD` 路径）。

此外还有提前解复用（early demux）：TCP/UDP 包在 `ip_rcv_finish_core()` 里若 `skb` 已能通过四元组找到 established socket，会直接把该 socket 的 dst 借给 SKB，跳过完整 FIB 查找。这属于性能优化，**半连接、监听 socket、非 TCP/UDP 流仍然要走完整查找**。

无论哪个方向，命中后都会把结果（一个 `rtable`，内含 `dst_entry`）挂在 socket 的 `sk_dst_cache` 或 SKB 上，避免同一个连接/同一个包反复查表。注意这不是旧式的「全局路由缓存」：现代内核不再维护按流缓存的全局 `rtable`，只保留：

- socket 上的 `sk_dst_cache`；
- SKB 上的 `skb_dst`；
- 下一跳上的异常缓存 `fib_nh_exception`；
- per-CPU 的临时 rtable 缓存（用于快速复制到 socket/SKB）。

因此，**同一目的地址的不同协议/端口/mark 可能查到不同结果**，不要用「ping 通」推断 TCP 一定走同一条路。

## FIB Table Structure

现代内核的 IPv4 FIB 用 **LC-trie**（层级压缩前缀树）组织，取代了早期的 hash 表，使**最长前缀匹配**在大规模路由下依然高效。`include/net/ip_fib.h` 中的核心对象：

```c
struct fib_table {
	struct hlist_node	tb_hlist;
	u32			tb_id;        // 表编号：254=main，255=local
	int			tb_num_default;
	struct rcu_head		rcu;
	unsigned long		*tb_data;     // 指向 trie 私有数据
	unsigned long		__data[];
};
```

- 系统默认有两张表：**local（id 255）**存本机地址、广播地址与特殊地址，优先级最高；**main（id 254）**存普通路由；还有一个 `default` 表通常为空作兜底；
- `fib_table` 里**不再有函数指针**（早期的 `tb_lookup`/`tb_insert` 已演进为外部函数），表操作统一由 `fib_table_lookup()`、`fib_table_insert()` 等承担；
- trie 的叶子上挂着一组前缀相同的路由条目 `fib_alias`（按 ToS/DSCP、priority 等排序），每个 alias 指向一个 `fib_info`；
- alias 让「同一前缀、不同 ToS 或不同 metric 的多条路由」共享一个 trie 节点，而不是为每个变体复制一棵树。

### fib_info: The Route's 'How to Go'

`trie` 只负责「匹配到前缀」，真正描述下一跳与出接口的是 `fib_info`：

```c
struct fib_info {
	struct hlist_node	fib_hash;
	struct list_head	nh_list;
	struct net		*fib_net;
	refcount_t		fib_treeref;
	refcount_t		fib_clntref;
	unsigned int		fib_flags;
	unsigned char		fib_protocol;   // 路由来源：static/boot/kernel...
	unsigned char		fib_dead;
	unsigned char		fib_scope;      // 作用域：link/global/host
	unsigned char		fib_type;       // RTN_UNICAST/LOCAL/BROADCAST/UNREACHABLE/BLACKHOLE...
	__be32			fib_prefsrc;    // 首选源地址
	u32			fib_tb_id;
	u32			fib_priority;   // metric/优先级（越小越优）
	struct dst_metrics	*fib_metrics;   // MTU、cwnd hint 等
	int			fib_nhs;        // 下一跳数量
	struct nexthop		*nh;            // 独立 nexthop 对象（可为空）
	struct fib_nh		fib_nh[];       // 内联下一跳（fib_nhs 个）
};
```

下一跳的公共部分是 `fib_nh_common`，IPv4 的 `fib_nh` 内嵌它：

```c
struct fib_nh_common {
	struct net_device	*nhc_dev;    // 出口网卡
	int			nhc_oif;
	unsigned char		nhc_scope;
	u8			nhc_gw_family;
	union { __be32 ipv4; struct in6_addr ipv6; } nhc_gw;  // 网关地址
	int			nhc_weight;                       // ECMP 权重
	struct lwtunnel_state	*nhc_lwtstate;                    // 轻量隧道（mpls/seg6…）
	/* ... per-cpu 路由缓存、例外缓存 ... */
};
```

字段语义：

- `nhc_dev` 是出口设备，`nhc_gw` 是网关——**直连路由没有网关**（`nhc_gw_family=0`），包的目的即下一跳；
- `fib_type` 决定匹配后动作：`RTN_UNICAST` 正常转发，`RTN_UNREACHABLE`/`RTN_BLACKHOLE` 直接产生 ICMP 不可达 / 静默丢弃，`RTN_PROHIBIT` 返回管理员禁止；
- `fib_scope` 是作用域（`RT_SCOPE_LINK`/`UNIVERSE`/`HOST` 等），查找时和 `flowi4_scope` 比较，不能拿一个 `LINK` 作用域的直连路由去匹配需要跨网段的 `UNIVERSE` 目的地；
- `fib_clntref` 是引用计数：`fib_result` 持有它，避免 RCU 读路径中 `fib_info` 被释放；
- 现代内核推荐用独立的 **nexthop 对象**（`struct nexthop`），多个路由可引用同一下一跳组（`fi->nh`），便于 ECMP 组的原子替换、weight 调整和共享。

### fib_result: Lookup Return Value

查找命中后，结果回填到 `fib_result`：

```c
struct fib_result {
	__be32			prefix;
	unsigned char		prefixlen;
	unsigned char		nh_sel;   // ECMP 选中的下一跳下标
	unsigned char		type;
	unsigned char		scope;
	struct fib_nh_common	*nhc;     // 最终选定的下一跳
	struct fib_info		*fi;
	struct fib_table	*table;
	struct hlist_head	*fa_head; // 命中的 fib_alias 链表头
	u32			tclassid;
	dscp_t			dscp;
};
```

`prefix/prefixlen` 是最长匹配到的目的前缀；`tc_classid` 用于 `cls_route` 分类器把路由结果映射到 tc 类。`nhc` 才是最终选定的下一跳（ECMP 选择后写入），调用方随后用它去 `__mkroute_output` 或 `ip_mkroute_input`。

### FIB Lookup: Three Steps in the LC-trie

`fib_table_lookup()` 是整张表最热的函数，它把「位测试、回溯、alias 过滤」分成三步：

```c
/* net/ipv4/fib_trie.c（节选，Step 1 与 Step 2 的骨架） */
for (;;) {
	index = get_cindex(key, n);
	if (index >= (1ul << n->bits))
		break;                  /* 前缀失配，进入回溯 */
	if (IS_LEAF(n))
		goto found;             /* 到达叶子，去遍历 alias */
	...
	n = get_child_rcu(n, index);
	if (unlikely(!n))
		goto backtrace;
}

/* Step 2：处理叶子与回溯，prefix_mismatch() 决定是否继续向上找 */
for (;;) {
	if (unlikely(prefix_mismatch(key, n)) || (n->slen == n->pos))
		goto backtrace;
	if (unlikely(IS_LEAF(n)))
		break;
	...
}
```

到达 `found:` 后进入 Step 3，遍历叶子上的所有 `fib_alias`：

1. 先看 `fa->fa_info` 与 `index`（ToS/DSCP 索引）、`fa_dscp`、`fib_dead`；
2. 跳过 `fib_scope < flp->scope` 的条目；
3. 若 `fib_props[fa_type].error < 0`（如 UNREACHABLE/BLACKHOLE/PROHIBIT），**可以立刻把错误作为结果返回**，不必继续找更长前缀；
4. 跳过 `RTNH_F_DEAD` 的下一跳；
5. `fi->nh` 非空走 `nexthop_get_nhc_lookup()`，否则遍历 `fib_info_nhc(fi, ...)`，按 weight/存活状态选下一跳；
6. 填 `res->prefix/prefixlen/nh_sel/nhc/type/scope/fi/table/fa_head`；非 `FIB_LOOKUP_NOREF` 时递增 `fi->fib_clntref`。

<div style="text-align: center;">

![FIB 查找三步与源验证](../img/linux-net-fib-lookup.svg)

</div>

<p style="text-align: center;">图 2. 一次路由查找：先把查表条件收敛成 flow key，规则选表后用 LC-trie 三步找最长前缀，再按 ECMP/source 选下一跳；输出方向建 rtable，输入方向还要做源地址与 rp_filter 验证。</p>

第 3 步的顺序体现了一个重要语义：**最长前缀优先于路由类型**。如果 `10.1.0.0/16` 是 blackhole，而 `10.1.1.0/24` 是正常 unicast，访问 `10.1.1.2` 仍然能通；只有匹配到 blackhole 那条前缀时才丢弃。这也是排查「有明细路由却被黑洞吞掉」时该看 `ip route get 目的` 的原因。

## Output Path: From Flow to rtable

输出方向的入口是 `ip_route_output_key_hash_rcu()`，主要流程：

1. **校验显式源地址与出口**：`saddr` 不能是多播/受限广播；非 `FLOWI_FLAG_ANYSRC` 时必须能在本机找到该地址；显式 `oif` 必须存在、`IFF_UP` 且启用了 IPv4；特殊情况下多播/广播包可借源地址所在接口当出口；
2. **查表**：调用 `fib_lookup()`，内部是 `fib_rules_lookup()` → 规则 action → `fib_table_lookup()`；
3. **选路**：`fib_select_path()` 做 ECMP 哈希、默认路由选择、补 `flowi4.saddr`（`fib_result_prefsrc()`）；
4. **建路由对象**：`__mkroute_output()` 根据 `fib_result` 和 `fib_nh_common` 创建/复用 `rtable`，填网关、出口、MTU、scope、flags；
5. **查例外**：若 `(nexthop, daddr)` 命中 `fib_nh_exception`（PMTU、重定向），优先用例外里的 `fnhe_rth_output` 或新 gateway/PMTU；
6. **返回 dst**：调用方把 `rtable` 存到 socket 的 `sk_dst_cache` 或 SKB 的 `dst`，后续包直接复用。

`fib_select_path()` 的逻辑可以压缩成几句：

```c
if (fl4->flowi4_oif)
	goto check_saddr;            /* 指定了出口，不做 ECMP 哈希 */

if (fib_info_num_path(res->fi) > 1) {
	int h = fib_multipath_hash(net, fl4, skb, NULL);
	fib_select_multipath(res, h, fl4);
} else if (!res->prefixlen &&
	   res->table->tb_num_default > 1 &&
	   res->type == RTN_UNICAST) {
	fib_select_default(fl4, res);
}

check_saddr:
	if (!fl4->saddr)
		fl4->saddr = fib_result_prefsrc(net, res);
```

注意最后一步：如果 flow 没有指定源地址，源地址不是随便选的，而是 `fib_result_prefsrc()` 从路由的 `prefsrc`、出接口地址或作用域合适的地址里挑一个。**`ip route get` 显示 `src` 就是这个结果**，它直接决定 TCP 绑定哪个本地地址、对端回包的目的地址。

## Input Path: Local, Forward, or Drop

接收方向的路由查找发生在 `ip_rcv_finish_core()`：如果没有提前挂好的 dst，就调用 `ip_route_input_noref()` 查 FIB。`ip_route_input_slow()` 先做几类 **martian 过滤**，再构造 `flowi4` 查表：

- 源地址为多播、回环、0.0.0.0 等非法组合；
- 目的地址为多播、受限广播、0.0.0.0；
- `iif` 与本地地址/规则不匹配的情况。

查到的 `fib_result.type` 决定包的三种去向：

| `fib_type` | 含义 | 后续路径 |
| :-- | :-- | :-- |
| `RTN_LOCAL` | 目的地是本机地址 | 先 `__fib_validate_source()`，通过后挂 `ip_local_deliver()` → 按协议号交给 TCP/UDP/ICMP |
| `RTN_BROADCAST` | 受限广播/网段广播 | 本机广播分支（是否接收还看 socket 与接口配置） |
| `RTN_UNICAST`（非本机） | 需要转发 | 未开 `ip_forward` 直接 `EHOSTUNREACH`；开启则 `ip_forward()` → TTL 减一 → `FORWARD` → `POST_ROUTING` |
| `RTN_BLACKHOLE` / `RTN_UNREACHABLE` / `RTN_PROHIBIT` | 人为丢包或返回差错 | 静默丢弃，或按类型生成 ICMP 不可达/禁止 |

因此，`ip_route_input_noref()` 不只是「查路由表」：它把「这个包归谁处理」的决定写进 dst，后面的 `ip_local_deliver()` 与 `ip_forward()` 只是按 dst 执行。转发时还会检查 TTL、是否允许转发、netfilter `FORWARD` 链。

### Source Validation and rp_filter

输入方向最容易被忽略的是**反向路径过滤**。`__fib_validate_source()` 的输入是「收到的包」，它要回答：**这个源地址从这块网卡进来，合理吗？**

做法是拿 `(daddr=包源地址, saddr=包目的地址)` 反向查一次 FIB，并和入接口比对：

- 反查结果必须是 `RTN_UNICAST`（或 `accept_local` 允许的 `RTN_LOCAL`），否则不通过；
- `fib_info_nh_uses_dev()` 检查反向路由的出口是否就是入接口；
- `rp_filter = 0`：不启用源验证（仍做基本 martian 检查）；
- `rp_filter = 1`（严格）：反向路由必须精确走**同一入接口**，否则丢包，丢包原因 `SKB_DROP_REASON_IP_RPFILTER`；
- `rp_filter = 2`（宽松）：只要反查到任意出口的路由就算通过（不再要求匹配入接口）；
- 如果系统装了 IPsec/XFRM 策略，源验证路径会跳过 rp_filter，因为加密隧道场景下反向路径可能不对称；
- 快路径：没有自定义 local 路由、没有策略规则、未开 `accept_local` 时，`fib_validate_source()` 可以直接查本机地址表判断，避免完整 FIB 查找。

这解释了多宿主/非对称路由环境里「去程能通、回程被丢」的经典问题：`rp_filter=1` 要求源地址的最佳反向路径正好从入接口出去；在双上行、策略路由或容器跨网桥场景，反向路由可能指向另一块网卡。**别急着全局设 0**：更稳妥的是按接口设 `net.ipv4.conf.<dev>.rp_filter`，或补齐导致反向路径不一致的路由/策略规则。

## Routing Cache, Nexthop Exceptions and PMTU

现代 IPv4 没有「每条流一个全局路由缓存」的热路径缓存；`sk_dst_cache` 属于 socket，用完即随连接释放。真正长期保留的「例外」在下一跳上：

```c
struct fib_nh_exception {
	struct fib_nh_exception __rcu	*fnhe_next;
	int				fnhe_genid;
	__be32				fnhe_daddr;
	u32				fnhe_pmtu;
	bool				fnhe_mtu_locked;
	__be32				fnhe_gw;
	unsigned long			fnhe_expires;
	struct rtable __rcu		*fnhe_rth_input;
	struct rtable __rcu		*fnhe_rth_output;
	unsigned long			fnhe_stamp;
	struct rcu_head			rcu;
};
```

- `fib_nh_common` 里的 `nhc_exceptions` 指向一张按目的地址（`daddr`）索引的 `fib_nh_exception` 哈希表；哈希大小 `1 << 11`，每条链最多回收到深度 5；
- 收到 ICMP 重定向或「fragmentation needed」更新 PMTU 时，内核把新的 gateway、PMTU、过期时间记进 fnhe，并为该 `(nexthop, daddr)` 生成/复用一张 `rtable`；
- 后续命中同一目的地址时，`__mkroute_output()`/`rt_dst_alloc()` 会从 fnhe 填充 `rt_pmtu`、`rt_gateway` 等信息，而不必改写整张 FIB 表；
- `fnhe_mtu_locked` 表示这条路由的 MTU 被管理员锁死（`ip route ... mtu lock`），此时 ICMP 的 PMTU 更新不能覆盖它；
- 例外有生命周期（`fnhe_expires`），过期后被清理，避免临时 ICMP 信息永久污染路由。

这解释了为什么排障时「`ip route get` 看到的 PMTU/网关」可能和 `ip route show` 的主表不一样：主表给默认下一跳，fnhe 给某条流的临时例外。要清掉异常，可等待过期或删除对应路由/接口使例外失效；不要用「有没有路由缓存」判断内核版本。

## Policy Routing

启用 `CONFIG_IP_MULTIPLE_TABLES` 后，查找不再只查 main/local 两张表，而是先过一组 **`fib_rules`**（策略规则），按规则把流量引导到不同表：

- 规则可匹配源/目的网段、ToS、`fwmark`、`mark_mask`、入接口/出接口、uid 范围、源/目的端口、`ip_proto`、l3mdev 等；
- 每条规则有 `pref`（优先级，越小越先匹配）与 `action`：`FR_ACT_TO_TBL` 查表、`FR_ACT_GOTO` 跳到另一条规则、`FR_ACT_NOP` 跳过、`FR_ACT_BLACKHOLE`/`UNREACHABLE`/`PROHIBIT` 直接给出结果；
- 规则是**有序**的：命中后如果 action 返回 `-EAGAIN`（比如表里没查到）会继续下一条；`suppress_prefixlen`/`suppress_ifgroup` 可以在查表成功后抑制某个前缀长度/接口组的结果，继续往后走；
- 全部规则都不匹配时返回 `-ESRCH`，调用方最终表现为主机不可达或无路由。

`fib_rules_lookup()` 的骨架很直白：

```c
list_for_each_entry_rcu(rule, &ops->rules_list, list) {
jumped:
	if (!fib_rule_match(rule, ops, fl, flags, arg))
		continue;
	if (rule->action == FR_ACT_GOTO) {
		rule = rcu_dereference(rule->ctarget);
		if (!rule) continue;
		goto jumped;
	} else if (rule->action == FR_ACT_NOP)
		continue;
	else
		err = ops->action(rule, fl, flags, arg);

	if (!err && ops->suppress && ops->suppress(rule, flags, arg))
		continue;
	if (err != -EAGAIN) {
		arg->rule = rule;
		break;
	}
}
if (err == -EAGAIN)
	err = -ESRCH;
```

默认规则把查找分成三层（`ip rule show` 的常见结果）：

```text
0:      from all lookup local      # 本机/广播地址，最高优先
32766:  from all lookup main       # 普通路由表
32767:  from all lookup default    # 兜底表
```

在它们之间插入自定义优先级的规则，就能让不同流量走不同表：

```bash
ip route add default via 10.0.0.1 dev eth0 table 100
ip route add 10.20.0.0/16 via 10.0.0.2 dev eth0 table 100
ip rule add from 10.10.0.0/16 table 100 priority 1000
ip rule add fwmark 0x1 table 100 priority 1001
ip route show table 100
```

典型场景：多网卡按源地址选出口、容器/租户用独立路由表隔离、策略路由把带 mark 的流量送到特定 WAN。

两个高频坑：

- **`local` 表优先级最高**：如果目的地址是本机任意一块网卡的地址，`from all lookup local` 会先命中，返回 `RTN_LOCAL`，后面针对该地址的自定义规则根本轮不到；要做 DNAT/转发/透明代理，通常必须在 `local` 之前插规则或使用 `ip rule` 的更高优先级；
- **规则没有 `suppress_prefixlen` 时，默认表的明细路由可能生效**：例如先查自定义表得到默认路由，再继续查 main 表得到更具体的路由，最终选中的可能是更具体的；排障时先 `ip rule show` 再看 `ip route get -m` 的整条匹配轨迹。

## ECMP and Multipath

一条路由可有多个下一跳（`fib_nhs > 1` 或 nexthop group）：

- 内核按**流哈希**（而非逐包轮转）把不同流分到不同下一跳，避免乱序；
- `fib_select_multipath()` 遍历 `fib_info` 的下一跳，跳过 `nh_upper_bound == -1` 的无效项；如果开启 `net.ipv4.fib_multipath_use_neigh`，还会跳过 `fib_good_nh()` 判定为不可达的邻居；
- 评分规则很朴素：`flowi4.saddr` 命中下一跳的 `nh_saddr` 加 2 分，哈希落在该下一跳的权重区间加 1 分；取最高分，满 3 分立即返回；并列时保留先遍历到的（通常是最低 metric）；
- `nh_sel`/`nhc_weight` 决定选哪条、按多大权重；权重区间是累加的 `nh_upper_bound`，所以配置 `weight 1` 与 `weight 2` 会按 1:2 分配哈希空间；
- 下一跳失效（链路 down、邻居解析失败）时会标记 `RTNH_F_DEAD`，查找时跳过；下一跳恢复不需要重算整张表。

ECMP 哈希字段由 sysctl 控制：

- `net.ipv4.fib_multipath_hash_policy` 默认 0：0 三层（源/目的 IP），1 四层（加协议/端口），2 有封装取内层（外层有封装头时），3 自定义字段；
- `net.ipv4.fib_multipath_hash_fields` 是位掩码：外层/内层源/目的 IP、IP proto、sport、dport、flowlabel 等，调优时可以让同一台 NAT 后面的多台主机分散到不同路径；IPv6 对应 `net.ipv6.fib_multipath_hash_fields`；
- 开启四层哈希后，同一对 IP 的不同端口会走不同路径，**对需要严格保序的单连接反而可能增加乱序**；数据中心 ToR 场景常用三层或一致的字段集合。

## Interface with User Space

路由表通过 [**rtnetlink**](/docs/CS/OS/Linux/net/netlink.md?id=rtnetlink)（`NETLINK_ROUTE`）增删改：`ip route`、`ip rule` 命令在内核里对应 `RTM_NEWROUTE`/`RTM_DELROUTE`/`RTM_NEWRULE` 等消息，最终调 `fib_table_insert()`、`fib_rules_register()` 等落地。链路状态变化（网卡 up/down、地址增删）也以同样通道反向通知用户态。

`ip route add` 时的几个参数在源码里分别落到：

| 用户态参数 | 内核落点 | 说明 |
| :-- | :-- | :-- |
| `via` | `fib_nh_common.nhc_gw` | 网关；直连路由不填 |
| `dev` | `nhc_dev` / `nhc_oif` | 出口设备 |
| `metric` | `fib_priority` | 多条同前缀时选最小 metric |
| `table` | `fib_table.tb_id` | 写入哪张 FIB 表 |
| `weight` | `nhc_weight` | ECMP 权重 |
| `mtu` / `mtu lock` | `fib_metrics` / `fnhe_mtu_locked` | 路由 MTU 与是否锁死 |
| `src` | `fib_prefsrc` | 首选源地址 |
| `onlink` | `RTNH_F_ONLINK` | 网关不在直连网段也强行走该出口 |

## Observing and Troubleshooting

- **`ip route get 10.0.0.5`**：直接打印最终选中的 `via`、`dev`、`src`，比肉眼查多张表快；加 `iif`/`mark`/`from`/`oif` 可模拟特定流量；`ip route get -m` 会附带 `cache` 信息和整条规则匹配线索。
- **`ip route show table all`**：看所有表；只看 main 会漏掉策略表。`ip rule show` 看优先级顺序。
- **走错出口**：先看 `ip rule show` 的优先级与匹配条件，再看对应表是否有更具体前缀；如果是 ECMP，用不同源端口多跑几次看哈希是否只押中一条路径。
- **能 ping 但业务不通**：检查 `fib_type`（blackhole/unreachable）、`rp_filter`、转发开关、netfilter `FORWARD`，以及 `ip route get` 是否因 `local` 表提前命中；不要只加静态路由。
- **PMTU 黑洞**：确认 ICMP「fragmentation needed」没有被防火墙丢弃，查看 dst 的 `rt_pmtu`/`ip route get`；隧道（VXLAN/GRE）要同时给 underlay 与 overlay 留封装开销；`ip route ... mtu lock` 会让 ICMP PMTU 更新失效，排障时注意是否有人锁过 MTU。
- **rp_filter 丢包**：`nstat -az IpInDiscards`、`/proc/net/snmp` 的 `InAddrErrors`/`InDiscards` 结合 `trace` 或 `dropwatch` 看 `IP_RPFILTER`；按接口调整而不是全局关闭。
- **IPv6**：IPv6 使用独立的 `fib6` 表与 `fib6_lookup`，默认规则同样是 local/main/default 思路，但地址更长、NDP 取代 ARP、PMTU 例外挂在 `rt6_info` 上；排障命令是 `ip -6 route get`、`ip -6 rule`。


## Source Walk: Source Validation, Multipath and Nexthop Objects

### fib_validate_source: rp_filter and Martian Sources

输入路径在把包交给转发/本地之前会调用 `fib_validate_source()`：

```c
int fib_validate_source(struct sk_buff *skb, __be32 src, __be32 dst,
			dscp_t dscp, int oif, struct net_device *dev,
			struct in_device *idev, u32 *itag)
{
	int r = secpath_exists(skb) ? 0 : IN_DEV_RPFILTER(idev);
	struct net *net = dev_net(dev);

	if (!r && !fib_num_tclassid_users(net) &&
	    (dev->ifindex != oif || !IN_DEV_TX_REDIRECTS(idev))) {
		if (IN_DEV_ACCEPT_LOCAL(idev))
			goto ok;
		/* with custom local routes in place, checking local addresses
		 * only will be too optimistic, with custom rules, checking
		 * local addresses only can be too strict, e.g. due to vrf
		 */
		if (net->ipv4.fib_has_custom_local_routes ||
		    fib4_has_custom_rules(net))
			goto full_check;
		/* Within the same container, it is regarded as a martian source,
		 * and the same host but different containers are not.
		 */
		if (inet_lookup_ifaddr_rcu(net, src))
			return -SKB_DROP_REASON_IP_LOCAL_SOURCE;

ok:
		*itag = 0;
		return 0;
	}

full_check:
	return __fib_validate_source(skb, src, dst, dscp, oif, dev, r, idev,
				     itag);
}

static inline __be32 sk_extract_addr(struct sockaddr *addr)
{
	return ((struct sockaddr_in *) addr)->sin_addr.s_addr;
```

读法：

- `r = secpath_exists(skb) ? 0 : IN_DEV_RPFILTER(idev)`：**带 IPsec/XFRM 状态（`secpath_exists`）的包不受 rp_filter 约束**，因为解密后的包源地址可能不属于入接口；`rp_filter` 只有在入接口开了才启用；
- 快速路径：没有 rp_filter、没有 tclassid 用户、不是 `dev != oif` 的重定向场景时，只检查源地址是不是本机地址（`inet_lookup_ifaddr_rcu` 命中则 `IP_LOCAL_SOURCE` 丢弃）；`accept_local=1` 可放行；
- 慢路径 `full_check`：因为存在自定义 local 路由（`fib_has_custom_local_routes`）或自定义 rules（`fib4_has_custom_rules`），必须完整查 FIB；VRF 场景也走这里；
- `__fib_validate_source()`（`fib_frontend.c`）用 `fl4.daddr = src, fl4.saddr = dst` 反向查 FIB：查不到走 `last_resort`（按 rp_filter 严格模式决定是否丢弃）；查到但对端路由不是 `RTN_UNICAST` 或不是 `RTN_LOCAL` 时拒绝；最后比较反向路由的出口设备与入接口 `dev_match`，不匹配时按 rp_filter 模式（0 关闭 / 1 严格 / 2 松散）判定。`rp_filter=1`（严格）要求反向路径出口正好是入接口，`rp_filter=2`（松散）允许任意非黑洞出口；容器 `hostNetwork` 与多默认路由场景最容易踩 `IP_RPFILTER` 丢弃。

### fib_select_multipath: Hash Policy and Neighbor Health

ECMP 的选路在 `fib_select_multipath()`：

```c
void fib_select_multipath(struct fib_result *res, int hash,
			  const struct flowi4 *fl4)
{
	struct fib_info *fi = res->fi;
	struct net *net = fi->fib_net;
	bool use_neigh;
	int score = -1;
	__be32 saddr;

	if (unlikely(res->fi->nh)) {
		nexthop_path_fib_result(res, hash);
		return;
	}

	use_neigh = READ_ONCE(net->ipv4.sysctl_fib_multipath_use_neigh);
	saddr = fl4 ? fl4->saddr : 0;

	change_nexthops(fi) {
		int nh_upper_bound, nh_score = 0;

		/* Nexthops without a carrier are assigned an upper bound of
		 * minus one when "ignore_routes_with_linkdown" is set.
		 */
		nh_upper_bound = atomic_read(&nexthop_nh->fib_nh_upper_bound);
		if (nh_upper_bound == -1 ||
		    (use_neigh && !fib_good_nh(nexthop_nh)))
			continue;
```

要点：

- 若 `res->fi->nh` 存在（路由指向独立的 nexthop 对象），直接调用 `nexthop_path_fib_result()`，走 nexthop 子系统的 group 选择逻辑（支持 hash-threshold/resilient hash 策略）；
- 否则遍历 `fib_info` 上内联的多个 nexthop；`sysctl net.ipv4.fib_multipath_use_neigh` 打开时，`fib_good_nh()` 为假（邻居不可达/失败）的下一跳直接跳过，避免把包扔给已断链的网关；
- `fib_nh_upper_bound` 来自权重（`weight` 或 `fib_multipath_hash_policy` 计算出的区间），`hash <= nh_upper_bound` 决定落入哪条；若某个下一跳的 `upper_bound == -1`（`ignore_routes_with_linkdown` 且 carrier down），直接 `continue`；
- `saddr` 偏好：源地址与该下一跳的 `nh_saddr` 相同会加权，尽量保持源地址稳定；全部候选都不满足时保留首个可用。
- 哈希输入由 `fib_multipath_hash()` 按 `net.ipv4.fib_multipath_hash_policy` 决定：0 按 L3（源/目的 IP + 可选协议/端口），1 按 L4（五元组），2 按 L3 加内层（tunnel）；同一 flow 的选路应保持稳定，但不同策略下“单流是否走满多路径”差异很大，排查 ECMP 不均先看该 sysctl。

### Nexthop Objects: Routes Reuse Group Logic

`Nexthop` 对象（`struct nexthop`，`include/net/nexthop.h`）把“下一跳”从路由条目独立出来：

```c
struct nexthop {
	struct rb_node		rb_node;    /* entry on netns rbtree */
	struct list_head	fi_list;    /* v4 entries using nh */
	struct list_head	f6i_list;   /* v6 entries using nh */
	struct list_head        fdb_list;   /* fdb entries using this nh */
	struct list_head	grp_list;   /* nh group entries using this nh */
	struct net		*net;

	u32			id;

	u8			protocol;   /* app managing this nh */
	u8			nh_flags;
	bool			is_group;
	bool			dead;
	spinlock_t		lock;       /* protect dead and f6i_list */

	refcount_t		refcnt;
	struct rcu_head		rcu;

	union {
		struct nh_info	__rcu *nh_info;
		struct nh_group __rcu *nh_grp;
	};
};
```

- `is_group` 与联合体 `nh_grp`：一个 nexthop group 包含多个成员 nexthop（每个有 weight），路由的 `fib_info.nh` 只需指向这个 group；
- `fi_list`/`f6i_list`/`fdb_list`/`grp_list`：反向索引，分别记录 IPv4 路由、IPv6 路由、FDB 与上层 group 对该 nexthop 的引用；删除 nexthop 前要检查这些引用，`dead` 标志 + RCU 保证在 reader 还在用时不立即释放；
- `id` 与 rbtree (`rb_node`)：按 netns 管理，必须全局唯一（`ip nexthop add id N ...`）；路由用 `nexthop id N` 引用；
- group 的 hash 策略由 `ip nexthop add group id ... type resilient|hash-threshold` 决定；resilient hash 在成员增删时尽量少扰动已有 flow，hash-threshold 用区间表（`nh_res_table_upkeep()` 维护 bucket 分配）；
- 这条路的好处是**多张路由共享同一个 group**，修改下一跳集合（例如摘除故障网关）只需更新 nexthop 对象，所有引用它的路由同时生效，不用逐条替换路由；代价是多了两个子系统的引用计数与 RCU 生命周期，排障要看 `ip nexthop show`/`ip nexthop bucket show`。

## VRF and L3 Master: l3mdev in Lookup

VRF（Virtual Routing and Forwarding）不是 netns，它是在同一 netns 内用“L3 master device”把路由表与接口分组：

- VRF 设备（`ip link add vrf-blue type vrf table 10`）通过 `l3mdev_ops` 提供 `l3mdev_fib_table()` 返回其路由表 ID（即 `table 10`）；
- 从 VRF 成员口（master 指向 VRF 设备）进入的包，FIB 查找时 `flowi4_l3mdev = l3mdev_master_ifindex_rcu(dev)` 设置为 VRF 设备的 ifindex/table，规则与路由查询被限制在该 VRF 的表里；
- 本地生成的包若 `bind` 到 VRF 成员口的源地址，`l3mdev_master_ifindex()` 同样把查找限定到该 VRF；`ip vrf exec` / `SO_BINDTODEVICE` 可以把进程 socket 强制绑定到 VRF；
- `fib_validate_source()` 里 `flowi4_l3mdev` 也带上 master ifindex，所以 VRF 内的源验证不会串表；`fib_select_multipath()` 后的 `l3mdev_master_dev_rcu()` 用于确认出口属于同一 VRF；
- 与 netns 的区别：VRF 共享同一 netns 的邻居表、conntrack、socket 空间，但路由表隔离；容器场景需要“同一 netns 内多租户路由隔离”才选 VRF，完全隔离选 netns（veth 对端 + 独立 netns）；
- 排障：`ip vrf show`、`ip route show vrf blue`、`ip route get vrf blue <dst>`、`ip rule show`（VRF 会安装 `l3mdev` 规则，优先级通常较低但依赖 `l3mdev` lookup 生效）。

## PMTU Exceptions and ICMP Handling

- **PMTU 异常表**：IPv4 用 `struct rt_exception`（`fnhe`/`rtable` 的 exception）挂在 `dst` 上，记录 `flags`（`RTAX_MTU`/`RTAX_LOCK`/`RTAX_ADVMSS` 等）与 `expires`；当收到 ICMP Fragmentation Needed，`ipv4_sk_update_pmtu()`/`__ip_rt_update_pmtu()` 更新对应路由的 PMTU 并把 `dst_mtu` 通知上层；TCP 据此调整 MSS。
- **锁定 MTU**：路由加 `mtu lock 1400` 或 `ip route ... mtu lock` 后，ICMP 的 PMTU 更新不会生效；隧道/VPN 场景若设置 `mtu lock`，所有 inside 流会被强制截到固定值，排障要先看 `ip route get` 是否带 `mtu lock`。
- **ICMP 被过滤**：`iptables -A INPUT -p icmp --icmp-type fragmentation-needed -j DROP` 是经典的 PMTU 黑洞来源；表现为小包通、大包卡在 `DF` 标志转发失败；检查 `nstat -az IpInNoRoutes IpOutNoRoutes`、`ss -tin` 里的 `pmtu` 字段，抓包看 ICMP type 3 code 4 是否丢弃。
- **IPv6**：`rt6_info` 的 PMTU 由 ICMPv6 Packet Too Big 更新，最小 MTU 为 1280；IPv6 路由器不转发 DF=0 分片，PMTU 黑洞更常见；`ip -6 route get` 看 `mtu` 与 `expires`。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [邻居子系统：把下一跳 IP 解析成 MAC](/docs/CS/OS/Linux/net/Neighbor.md)
- [Qdisc：发送队列的排队与反压](/docs/CS/OS/Linux/net/Qdisc.md)
- [netfilter 与 conntrack](/docs/CS/OS/Linux/net/netfilter.md)
- [IPv6 与 NDP](/docs/CS/OS/Linux/net/IPv6.md)
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [Linux 内核文档：FIB Trie](https://docs.kernel.org/networking/fib_trie.html)
2. [Linux Advanced Routing & Traffic Control HOWTO](https://lartc.org/howto/)
3. [Linux 内核文档：IP Sysctl（含 rp_filter 与路由参数）](https://docs.kernel.org/networking/ip-sysctl.html)
4. [Linux v7.2.7 source：net/ipv4/fib_trie.c、fib_semantics.c、fib_frontend.c、fib_rules.c、route.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
## Introduction

邻居子系统（neighbour）负责把**下一跳的网络层地址（IP）解析为链路层地址（MAC）**，并在解析成功后缓存二层帧头。它位于网络层与设备发送队列之间：[路由子系统](/docs/CS/OS/Linux/net/Route.md)决定“包发往哪个下一跳 IP、走哪块网卡”，邻居子系统接着解决“这个下一跳的 MAC 是什么”，然后才把包交给 `dev_queue_xmit`（见 [network](/docs/CS/OS/Linux/net/network.md) 的 Egress）。

IPv4 下最典型的实现是 **ARP**（`arp_tbl`），IPv6 对应 **NDP**（`nd_tbl`）。两者复用同一套协议无关框架：`neigh_table` 管表和回收，`neighbour` 表示一个下一跳条目，`neigh_ops` 把“发包”和“发解析请求”交给具体协议。IPv4 用 ARP 请求/应答，IPv6 用 ICMPv6 的 NS/NA。

<div style="text-align: center;">

![邻居状态机与发送路径](../img/linux-net-neighbor-nud.svg)

</div>

<p style="text-align: center;">图 1. 邻居状态机与发送路径：解析期间包暂存 arp_queue；REACHABLE 也会老化，STALE 收到新包转 DELAY 等待确认，DELAY 超时后才进入 PROBE；快路径用 hh_cache 直接贴二层帧头。</p>

## Data Structure

### neigh_table

每种邻居协议一张表。IPv4 的 `arp_tbl` 在 `net/ipv4/arp.c` 中静态定义，核心字段如下（`include/net/neighbour.h`）：

```c
struct neigh_table {
	int			family;        // AF_INET
	__be16			protocol;      // htons(ETH_P_IP)
	__u32			(*hash)(const void *pkey, const struct net_device *, __u32 *);
	int			(*constructor)(struct neighbour *);
	char			*id;           // "arp_cache"
	struct neigh_parms	parms;         // 默认参数模板（按设备克隆）
	int			gc_thresh1, gc_thresh2, gc_thresh3;  // 回收水位
	struct delayed_work	gc_work;       // 周期回收
	struct timer_list	proxy_timer;   // proxy ARP 延迟队列
	struct neigh_hash_table __rcu *nht;  // 邻居哈希表（可扩容）
	/* ... */
};
```

`arp_tbl` 的默认参数（v7.2.7）：`BASE_REACHABLE_TIME = 30s`、`DELAY_PROBE_TIME = 5s`、`RETRANS_TIME = 1s`、`GC_STALETIME = 60s`、`LOCKTIME = 1s`、`MCAST_PROBES = UCAST_PROBES = 3`，回收水位 `gc_thresh1/2/3 = 128/512/1024`。每块网卡通过 `neigh_parms` 克隆一份参数，`/proc/sys/net/ipv4/neigh/<dev>/` 改的是设备这份，`default` 是新设备/新 netns 的模板。

### neighbour

每个“下一跳 IP”对应一个 `neighbour`，哈希键由**设备索引 + 协议地址**组成，所以在不同接口上解析同一个 IP 会有不同条目：

```c
struct neighbour {
	struct hlist_node	hash;          // 哈希桶节点
	struct hlist_node	dev_list;      // 设备链表节点
	struct neigh_table	*tbl;
	struct neigh_parms	*parms;
	unsigned long		confirmed;     // 最近一次确认可达（上层确认/ARP reply）
	unsigned long		updated;
	rwlock_t		lock;
	refcount_t		refcnt;
	unsigned int		arp_queue_len_bytes;
	struct sk_buff_head	arp_queue;     // 解析期间暂存的包
	struct timer_list	timer;
	unsigned long		used;          // 最近一次有包要发
	atomic_t		probes;
	u8			nud_state;
	u8			dead;
	seqlock_t		ha_lock;
	unsigned char		ha[ALIGN(MAX_ADDR_LEN, sizeof(unsigned long))]; // MAC
	struct hh_cache		hh;            // 缓存的二层帧头
	int			(*output)(struct neighbour *, struct sk_buff *);
	const struct neigh_ops	*ops;
	/* ... */
	u8			primary_key[]; // 协议地址（IPv4 为 4 字节）
};
```

`confirmed` 与 `used` 是两个不同变量：`confirmed` 记录“对端确实可达”的最后时间，`used` 记录“本机最近一次想给它发包”的时间。REACHABLE 过期时，内核看 `used` 决定直接降到 STALE 还是先进入 DELAY 等一会儿——这避免了“只是有流量、但没收到确认”的条目退化太快。

### neigh_ops

`neigh_ops` 是协议相关的操作集，四项函数分别负责请求、错误回报、通用输出和已连接快路径：

```c
struct neigh_ops {
	int	family;
	void	(*solicit)(struct neighbour *, struct sk_buff *);  // 发 ARP 请求/NS
	void	(*error_report)(struct neighbour *, struct sk_buff *);
	int	(*output)(struct neighbour *, struct sk_buff *);          // 可能触发解析
	int	(*connected_output)(struct neighbour *, struct sk_buff *); // 已知可达
};
```

`neighbour->output` 是一个函数指针：条目未解析时指向解析路径，解析并连接成功后指向快路径。稳态发送不必每次判断状态、拼帧头，直接走 `connected_output`。

## NUD State Machine

邻居状态定义在 `include/uapi/linux/neighbour.h`，核心状态如下：

| 状态 | 值 | 含义 |
| :-- | :-- | :-- |
| `NUD_INCOMPLETE` | 0x01 | 已发解析请求，MAC 未知，包在 `arp_queue` 等待 |
| `NUD_REACHABLE` | 0x02 | 最近被证实可达（收到单播 ARP 应答或上层确认） |
| `NUD_STALE` | 0x04 | 有 MAC 但可达性已过期，可先使用，下次发包触发确认 |
| `NUD_DELAY` | 0x08 | 流量到达后在等待上层确认的短暂窗口 |
| `NUD_PROBE` | 0x10 | DELAY 超时仍无确认，开始主动探测 |
| `NUD_FAILED` | 0x20 | 探测次数耗尽仍无应答，解析失败 |
| `NUD_NOARP` | 0x40 | 无需解析的设备（点对点、环回等） |
| `NUD_PERMANENT` | 0x80 | 静态配置，永久有效，不参与老化 |

辅助宏把状态分成两组：`NUD_CONNECTED = PERMANENT|NOARP|REACHABLE` 表示可以走快路径；`NUD_VALID = PERMANENT|NOARP|REACHABLE|PROBE|STALE|DELAY` 表示已有可用 MAC 地址。

典型迁移：

```
（无条目）
   │ 发包，创建并进入 INCOMPLETE
   ▼
INCOMPLETE ──收到 ARP reply/NA──▶ REACHABLE
   │ 探测次数耗尽                    │ confirmed + reachable_time 到期
   ▼                                 ▼
 FAILED                        used 在 DELAY_PROBE_TIME 内？──是──▶ DELAY
   │ 新包触发重新解析                 │否                              │ 窗口内未确认
   └──────────────────────────▶ STALE ◀────────────────────────────────┘
                                  │ 有包要发
                                  ▼
                                DELAY ──窗口内收到确认──▶ REACHABLE
                                  │ 窗口超时
                                  ▼
                                PROBE ──收到单播应答──▶ REACHABLE
                                  │ 重试耗尽
                                  ▼
                                FAILED
```

定时迁移在 `neigh_timer_handler()` 中完成，读代码时抓住三个时间戳：

- **REACHABLE 未到期**：`confirmed + parms->reachable_time` 还没到，继续续定时器；
- **REACHABLE 到期但仍最近使用**：若 `now <= used + DELAY_PROBE_TIME`，降到 DELAY 等上层确认；否则直接降到 STALE；
- **DELAY 到期**：若在窗口内更新过 `confirmed`（上层确认），回到 REACHABLE；否则进入 PROBE，重置 `probes = 0`，按 `RETRANS_TIME` 周期探测；
- **PROBE/INCOMPLETE 重试**：每次探测递增 `probes`，达到 `neigh_max_probes()`（单播+应用+组播重探）仍无应答就进入 FAILED 或失效。IPv6 支持扩展验证的条目在 PROBE 耗尽时可能回 STALE。

`reachable_time` 不是固定 `BASE_REACHABLE_TIME`，每台设备用 `neigh_rand_reach_time()` 在 `[base/2, 3base/2)` 间随机，并周期重算，避免大量主机同时过期、同时发 ARP 形成同步风暴。

## Queueing During Resolution

解析未完成时，待发包不是立刻丢掉，而是挂在 `neighbour->arp_queue` 里等待应答。队列按 **SKB truesize** 记账，而不是按包数：

- 新包入队前检查 `arp_queue_len_bytes + skb->truesize > QUEUE_LEN_BYTES`；超过就不断从队首弹出旧包释放，并给旧包记 `SKB_DROP_REASON_NEIGH_QUEUEFULL`，邻居统计 `unres_discards` 增加；
- 默认 `QUEUE_LEN_BYTES` 为 `SK_WMEM_DEFAULT`（`SKB_TRUESIZE(256) * 256`），含义是约 256 个典型 256 字节 SKB 的 truesize 预算，实际会随内核配置和 SKB 结构大小变化；sysctl 里对应 `unres_qlen_bytes`，`unres_qlen` 是旧接口的换算值；
- 只有 `NUD_INCOMPLETE` 状态会入队；一旦收到应答变为 VALID，`neigh_update()` 调 `neigh_update_process_arp_queue()` 把队列里的包重新发送（并重新查邻居，避免路由/设备已经变化）。

所以“ARP 解析慢”在业务侧常表现为**短时丢包**而不是应用层等待；丢的是队首旧包还是当前包，取决于 `arp_queue` 的容量。排查时看 `ip -s neigh`、`/proc/net/stat/arp_cache` 里的 `unres_discards`、`table_fulls`。

## Parsing and Output Flow

发送路径的关键是 `neigh_output()`：

```c
static inline int neigh_output(struct neighbour *n, struct sk_buff *skb,
			       bool skip_cache)
{
	const struct hh_cache *hh = &n->hh;

	if (!skip_cache &&
	    (READ_ONCE(n->nud_state) & NUD_CONNECTED) &&
	    (READ_ONCE(hh->hh_len)))
		return neigh_hh_output(hh, skb);
	return n->output(n, skb);
}
```

- **快路径**：状态是 CONNECTED 且 `hh_cache` 已缓存二层帧头，`neigh_hh_output()` 用 seqlock 读 `hh_data`，把帧头拷到 SKB 前部再 `dev_queue_xmit()`；
- **解析路径**：状态不可快发，调用 `neigh_resolve_output()`；它先调 `neigh_event_send()` 推进状态/触发解析，若返回 0（已连接或已进入可发状态）就按 `ha_lock` 读 MAC 拼帧头后发出，否则包已经入队，函数返回；
- **已连接但无 hh_cache**：`neigh_connected_output()` 每次按 `ha_lock` 读当前 `ha` 调 `dev_hard_header()`，没有缓存帧头时使用。

`neigh_event_send()` 的行为要按状态区分：

1. 已 CONNECTED / DELAY / PROBE：直接返回 0，包可立即发；
2. STALE：先转 DELAY，设定 `DELAY_PROBE_TIME` 定时器，包**立即发出**（用旧 MAC），不解析不发请求；窗口内若对端有回包或上层确认，状态回 REACHABLE；否则超时后进入 PROBE；
3. 无条目/FAILED 且允许探测：置 INCOMPLETE，立即发第一次解析请求（`neigh_probe()` 从队列尾取一个 SKB 克隆给 `ops->solicit`），后续由定时器按 `RETRANS_TIME` 重试；
4. 连续解析失败且达到探测上限：转 FAILED，丢弃当前包并返回错误；下次新包到来时再尝试。

<div style="text-align: center;">

![邻居查找、排队、探测与回收](../img/linux-net-neighbor-resolve.svg)

</div>

<p style="text-align: center;">图 2. 邻居查找、排队、探测与回收：上排是一次解析的因果链，中排是 NUD 状态迁移，下排是时间戳、队列预算与 GC 水位；理解这张图就能解释“解析慢为什么丢包”和“表满为什么拒绝新条目”。</p>

## ARP Request, Reply and Update

`arp_solicit()` 构造 ARP 请求时先决定**源 IP 放在 ARP 请求里怎么选**，这就是 `arp_announce` 控制的行为。随后按探测类型分流：

- `probes` 先扣 `UCAST_PROBES`：早期探测用**单播**发 ARP 请求（目标是旧 `ha`）或直接发请求，便于快速确认旧表项；
- 再扣 `APP_PROBES`：调用 `neigh_app_ns()` 通知上层（如用户态邻居管理程序）；
- 剩余情况发**广播/multicast** ARP 请求，这就是常见的“谁是 x.x.x.x”广播帧。

接收端 `arp_rcv()` 校验长度、设备类型和 ARP 操作码（只认 REQUEST/REPLY），然后交给 `arp_process()`：

- `sip == 0` 且请求本机地址：这是 RFC 2131 的 IPv4 重复地址检测（DAD）请求，按 `arp_ignore` 决定是否回 ARP 应答；
- 请求的目标是本机（路由结果为 `RTN_LOCAL`）：受 `arp_ignore` 和 `arp_filter` 控制，允许则用请求方 MAC/IP 回 ARP 应答，同时调用 `neigh_event_ns()` 记住请求方（状态 STALE）；
- 目标不是本机但开启转发且满足 proxy ARP 条件（`arp_fwd_proxy()` 或 `pneigh` 表项）：代表目标发应答，必要时把请求包放进 proxy 延迟队列；
- 更新表项：源 IP 已有条目或 `arp_accept` 允许创建时才更新；普通收到的 **unicast ARP reply**（`PACKET_HOST`）可置 REACHABLE；**广播帧或 ARP 请求**不证明双向可达，只置 STALE；GARP 可覆盖并触发更新；
- 默认每 1 秒（`LOCKTIME`）内不接受不同 MAC 的覆盖，除非是 GARP 或管理员设置；这是防止多台代理同时应答导致邻居表“抖动”（ARP trashing）。

四个 sysctl 的默认值与典型用途：

| 参数 | 默认 | 语义（v7.2.7 文档） |
| :-- | :-- | :-- |
| `arp_ignore` | 0 | 收到本机 IP 的请求时是否应答：0 任意接口都应答，1 仅请求进入的接口上配置了该地址才应答，2 还要源与目标同网段，8 全部不应答。多网卡同网段常用 1 |
| `arp_announce` | 0 | 发 ARP 请求时源 IP 的选择：0 任意本地地址，1 避免目标网段外的本地地址，2 始终选对该目标最合适的本地地址。多宿主/ECMP 场景常用 2 |
| `arp_filter` | 0 | 同网段多接口时，只有路由出口是该接口才应答 ARP；依赖源路由，常与 `arp_ignore=1` 配合 |
| `arp_accept` | 0 | 是否接受未知条目的 GARP 并建表项：0 不建，1 建，2 仅同网段建；已有条目无论该值如何都会更新 |

另有 `arp_notify=1`：设备 up 或 MAC 变化时主动发 GARP 通知邻居；`drop_gratuitous_arp=1` 可防止无线代理场景接收 GARP 攻击/干扰；`arp_evict_nocarrier=1`（默认）在设备断载波时清掉 ARP 缓存，漫游场景可设为 0。

## hh_cache

为避免每个包都重新查 `header_ops`、拼以太网头，解析成功后内核把二层帧头缓存到 `neighbour->hh`（`struct hh_cache` 包含 `hh_len`、`hh_data` 与 seqlock `hh_lock`）。第一次需要缓存时 `neigh_hh_init()` 调用设备的 `header_ops->cache()`（以太网是 `eth_header_cache()`）生成帧头；MAC 变化时 `neigh_update_hhs()` 调 `cache_update()` 刷新内容。

快路径 `neigh_hh_output()` 在 seqlock 保护下把 `hh_data` 拷到 SKB 头部预留空间（不满足 headroom 时校验并丢包），然后直接 `dev_queue_xmit()`。这省掉了网络层每次构帧头的函数调用，但要求 SKB 有足够 headroom；`pskb_expand_head()`、`skb_cow_head()` 之类“补 headroom”的动作在虚拟设备/VLAN/隧道路径上常见，源头也与这个约束有关。

## IPv6 NDP

IPv6 没有 ARP。NDP 用 ICMPv6 完成相近职责，并复用同一套邻居框架：

- **地址解析**：NS（Neighbor Solicitation，type 135）请求目标链路层地址，NA（Neighbor Advertisement，type 136）应答；内核注册 `nd_tbl`（id `"ndisc_cache"`）和 `ndisc_ops`，同样走 `neigh_event_send()`、`arp_queue`、`hh_cache`、NUD 状态机；
- **路由器发现**：RS/RA 获取默认路由、前缀与 hop limit，支撑 SLAAC；
- **DAD**：地址配置前发 NS 检测重复，收到冲突 NA 则标记地址不可用；
- **默认参数**：`ND_REACHABLE_TIME`、`ND_RETRANS_TIMER` 等与 IPv4 不同（默认重传约 1 秒，可达时间 30 秒）；sysctl 位于 `/proc/sys/net/ipv6/neigh/<dev>/`。

排障思路与 ARP 一致：`ip -6 neigh` 看状态，抓 ICMPv6 看 NS/NA，查 `proxy_ndp`、`accept_ra`、`dad_transmits`、`mld` 配置。注意 IPv6 的组播地址到 MAC 由 RFC 2464 规则生成，不做 ARP 广播；`NUD_NOARP` 设备和隧道不参与地址解析。

## Capacity, GC and Parameters

邻居表按 network namespace 维护，条目生命周期由 NUD 定时器和周期 GC 共同管理：

| 维度 | 参数/默认（`arp_tbl`） | 说明 |
| :-- | :-- | :-- |
| 表容量水位 | `gc_thresh1/2/3`（128/512/1024） | 条目数超过 `gc_thresh2` 且距上次强制 GC 超过 5 秒会触发 `neigh_forced_gc()`；达到 `gc_thresh3` 仍回收不出空间就拒绝新条目并打印 `neighbor table overflow!` |
| 周期扫描 | `gc_interval`、`gc_stale_time` | `neigh_periodic_work()` 每 `BASE_REACHABLE_TIME/2` 跑一次；条目数低于 `gc_thresh1` 直接跳过；只清引用计数为 1 且（FAILED 或超过 `GC_STALETIME` 未使用）的条目，PERMANENT/计时中/EXT_LEARNED 等会跳过 |
| 可达时间 | `base_reachable_time_ms`、`reachable_time` | 每台设备随机化到 `[0.5x, 1.5x)`，每 300 秒重算 |
| 探测节奏 | `delay_first_probe_time`、`retrans_time_ms` | STALE 后先等 5 秒 DELAY 窗口，再进入 PROBE 按 1 秒重试 |
| 重试上限 | `mcast_solicit`、`ucast_solicit`、`app_solicit` | INCOMPLETE 主要靠组播/单播请求，PROBE 用单播确认；耗尽后转 FAILED |
| 排队预算 | `unres_qlen_bytes` / `unres_qlen` | 解析期间每邻居的 SKB truesize 上限，默认 `SK_WMEM_DEFAULT` |

`gc_thresh3` 是硬上限。容器、短生命周期连接、大量临时 IP 会让条目 churn 升高；频繁 overflow 时优先减少无效邻居（控制租户/网段规模、缩短条目生命周期、清理长期不用的静态/动态条目），再考虑适度提高阈值。把阈值直接调到几万、几十万可能让邻居表长期占用大量内核内存，且 GC 扫描成本更高。

## Troubleshooting Patterns

| 现象 | 先看什么 | 常见原因 | 处理 |
| :-- | :-- | :-- | :-- |
| `ip neigh` 出现 `FAILED`/`INCOMPLETE` 且业务丢包 | `ip neigh show nud all`、`tcpdump -i <if> arp`、`/proc/net/stat/arp_cache` | 对端未回 ARP/NA、VLAN 不匹配、二层隔离、proxy ARP 配置错、入向/出向过滤掉了 ARP | 抓请求与应答确认二层可达；核对 VLAN、端口隔离和防火墙对 ARP/ICMPv6 的处理 |
| `neighbor table overflow!` | `dmesg`、`ip neigh \| wc -l`、`gc_thresh3`、netns | 邻居表达到硬上限，或短生命周期条目太多 | 查是否有容器/网段扫描/大量短连接；清理无效/静态条目，再评估提高阈值 |
| VIP 漂移后短时不通 | 邻居状态与 `updated` 时间、GARP 抓包 | 对端仍缓存旧 MAC，STALE/DELAY 阶段继续向旧 MAC 发包 | 漂移时发 GARP（`arp_notify` 或 keepalived 的 gratuitous ARP），必要时清对端邻居缓存 |
| 多网卡同网段时 ARP 响应异常 | `arp_ignore`、`arp_announce`、`arp_filter`、路由出口 | 默认 `arp_ignore=0` 会在任意接口应答本机地址，交换机/对端学到错误端口 | 按拓扑设置 `arp_ignore=1/2`、`arp_announce=2`，必要时启用 `arp_filter` |
| 解析慢且丢包 | `unres_discards`、`unres_qlen_bytes`、`ip -s neigh` | 突发流量涌入 INCOMPLETE 邻居，队列按 truesize 丢旧包 | 先解决二层丢包/延迟；不要只调大队列掩盖根因 |
| 容器/veth 之间没有 ARP 流量 | `ip -d link show`、`bridge fdb show` | 下一跳走静态 FDB/NOARP 设备，或流量在 bridge 内直接按 MAC 转发 | 查设备类型与 FDB；不要误判为 ARP 故障 |

常用观测命令：

```bash
ip neigh show                          # 默认看有效条目
ip neigh show nud all                  # 连 FAILED/INCOMPLETE 一起看
ip -s neigh                            # 每设备/条目统计
cat /proc/net/arp                      # IPv4 ARP 表（原始字段）
cat /proc/net/stat/arp_cache           # allocs/destroys/lookups/hits/res_failed/unres_discards/table_fulls
sysctl net.ipv4.neigh.default.gc_thresh1 net.ipv4.neigh.default.gc_thresh3
ip -6 neigh show                       # NDP 条目
```

## Reclamation and Troubleshooting

- 垃圾回收分两条路：**周期 GC** `neigh_periodic_work()` 和**分配时的强制 GC** `neigh_forced_gc()`；前者按 `gc_stale_time` 清长期不用的条目，后者只在超过 `gc_thresh2`/`gc_thresh3` 时触发，按设备链表尝试回收引用计数为 1 的条目；
- **proxy ARP**：普通 proxy ARP 通过 `arp_fwd_proxy()` 或 `pneigh` 表项实现，`proxy_queue` 和 `proxy_delay` 用来把代理应答延迟一小会儿，等真实主机自己应答；排障要看 `proxy_arp`、`proxy_arp_pvlan`、`pneigh_lookup()` 对应表项以及转发是否开启；
- **gratuitous ARP**：主动广播自己的 IP→MAC，用于链路 up、VIP 漂移、MAC 变化；接收端已有条目会被更新，未知条目是否新建由 `arp_accept` 决定；`arp_notify=1` 让内核在设备 up/MAC 变化时主动发 GARP；
- **IPv6 特殊项**：`ip -6 neigh` 里大量 `INCOMPLETE`/`FAILED` 常与 RA 前缀、链路本地地址、DAD、MLD 或交换机对 ICMPv6 过滤有关；`ndisc` 的 proxy 使用 `proxy_ndp` 与 `pneigh` 表；
- **per-netns**：邻居表属于 network namespace，容器里看到的是自己的表；宿主与容器 veth 对端、bridge FDB、VXLAN 源学习是不同机制，不要只用 `ip neigh` 推断整条路径。


## Source Walk: Output, Event Send and ARP Filtering

### neigh_resolve_output: The Last L2 Step Before qdisc

路由把包交给邻居的 `output` 回调（多数情况是 `neigh_resolve_output()`），它在 v7.2.7 里做三件事：

```c
int neigh_resolve_output(struct neighbour *neigh, struct sk_buff *skb)
{
	int rc = 0;

	if (!neigh_event_send(neigh, skb)) {
		int err;
		struct net_device *dev = neigh->dev;
		unsigned int seq;

		if (dev->header_ops->cache && !READ_ONCE(neigh->hh.hh_len))
			neigh_hh_init(neigh);

		do {
			__skb_pull(skb, skb_network_offset(skb));
			seq = read_seqbegin(&neigh->ha_lock);
			err = dev_hard_header(skb, dev, ntohs(skb->protocol),
					      neigh->ha, NULL, skb->len);
		} while (read_seqretry(&neigh->ha_lock, seq));

		if (err >= 0)
			rc = dev_queue_xmit(skb);
		else
			goto out_kfree_skb;
	}
out:
	return rc;
out_kfree_skb:
	rc = -EINVAL;
	kfree_skb_reason(skb, SKB_DROP_REASON_NEIGH_HH_FILLFAIL);
	goto out;
}
EXPORT_SYMBOL(neigh_resolve_output);

/* As fast as possible without hh cache */

int neigh_connected_output(struct neighbour *neigh, struct sk_buff *skb)
{
```

读法：

1. **先 `neigh_event_send()`**：如果邻居是 `NUD_INCOMPLETE`/`NUD_PROBE` 等未就绪状态，这一步会触发 ARP/ND 请求，并把 skb 挂到邻居的 `arp_queue` 上（若队列满则丢弃并记 `unres_discards`）；返回值非 0 表示“包已被缓存，不继续发送”；
2. **填链路层头**：如果设备支持 `header_ops->cache`（以太网），第一次会调 `neigh_hh_init()` 预填 `hh_cache`；随后 `__skb_pull(skb, skb_network_offset(skb))` 把网络层头也放在 `data` 前面，调 `dev_hard_header()` 写 MAC 头；
3. **`dev_queue_xmit()`**：进入 qdisc/驱动；`dev_hard_header()` 失败则 `kfree_skb_reason(SKB_DROP_REASON_NEIGH_HH_FILLFAIL)`，所以看到这个 drop reason 时应查设备 MTU/header_ops/邻居 ha 长度，而不是查 ARP 超时。

`neigh_connected_output()` 是 `NUD_NOARP`/静态邻居的快捷路径：不查 `hh_cache`，直接读 `neigh->ha` 填头；`neigh_direct_output()` 给无需 L2 头的隧道/点对点设备直接 `dev_queue_xmit()`。

### arp_ignore and arp_filter: Which Interface Answers ARP

多网卡/负载均衡/VRRP 主机经常遇到“SYN 到达了 eth0，但回包从 eth0 发不出去”，根源是 ARP 请求被错误接口应答。v7.2.7 的判断集中在 `arp_ignore()` 和 `arp_filter()`：

```c
static int arp_ignore(struct in_device *in_dev, __be32 sip, __be32 tip)
{
	struct net *net = dev_net(in_dev->dev);
	int scope;

	switch (IN_DEV_ARP_IGNORE(in_dev)) {
	case 0:	/* Reply, the tip is already validated */
		return 0;
	case 1:	/* Reply only if tip is configured on the incoming interface */
		sip = 0;
		scope = RT_SCOPE_HOST;
		break;
	case 2:	/*
		 * Reply only if tip is configured on the incoming interface
		 * and is in same subnet as sip
		 */
		scope = RT_SCOPE_HOST;
		break;
	case 3:	/* Do not reply for scope host addresses */
		sip = 0;
		scope = RT_SCOPE_LINK;
		in_dev = NULL;
		break;
	case 4:	/* Reserved */
	case 5:
	case 6:
	case 7:
		return 0;
	case 8:	/* Do not reply */
		return 1;
	default:
		return 0;
	}
	return !inet_confirm_addr(net, in_dev, sip, tip, scope);
}
```

`arp_ignore` 的语义（`IN_DEV_ARP_IGNORE` 为接口 sysctl）：

| 值 | 含义 |
| :-- | :-- |
| 0 | 任何本机有该 target IP 的接口都应答（默认） |
| 1 | 只有 target IP 配置在**收到请求的接口**上才应答 |
| 2 | 仅当 target IP 在入接口上且请求方 IP 与 target 同网段才应答 |
| 3 | 不回答 scope host 的 ARP（如环回地址） |
| 8 | 永不回答 ARP |

`arp_filter` 则进一步看**路由**：

```c
static int arp_filter(__be32 sip, __be32 tip, struct net_device *dev)
{
	struct rtable *rt;
	int flag = 0;
	/*unsigned long now; */
	struct net *net = dev_net(dev);

	rt = ip_route_output(net, sip, tip, 0, l3mdev_master_ifindex_rcu(dev),
			     RT_SCOPE_UNIVERSE);
	if (IS_ERR(rt))
		return 1;
	if (rt->dst.dev != dev) {
		__NET_INC_STATS(net, LINUX_MIB_ARPFILTER);
		flag = 1;
	}
	ip_rt_put(rt);
	return flag;
}

```

`arp_filter=1` 时，对 `sip -> tip` 反向查路由，若出口不是收到请求的 dev，就不应答（并累加 `LINUX_MIB_ARPFILTER`）；它比 `arp_ignore=1` 更严格，适合“多网卡同网段、需要按源地址路由”的服务器。`arp_announce`（0/1/2）控制**本机发 ARP 请求时源 IP 填哪个**：0 用包源地址，1 避开异网段源地址，2 优先选出口网段的源地址；与 `arp_ignore` 对称，一个管“应答”，一个管“请求”。

### arp_filter 的边界：proxy ARP、GARP 与 notify

- **proxy ARP (`arp_fwd_proxy`)**：当目标 IP 路由不是本机、但出口与入接口关系满足代理条件时，内核代答 ARP，把包引到本机再转发；`proxy_arp=1` 打开，`proxy_arp_pvlan` 是“同端口间隔离”的 PVLAN 代理变体；代理应答走 `pneigh_lookup()` 表项，不占普通 `neigh_table`。
- **GARP (`arp_is_garp`)**：判断 `sip == tip` 的 gratuitous ARP；接收端 `arp_process()` 对 GARP 默认只更新已有邻居表项，未知是否新建由 `arp_accept` 控制；发送端 `arp_notify=1` 时设备 up/MAC 变化会主动发 GARP；VIP 漂移应同时配置 `arp_notify` 与 `ndisc` 的 `nd_*` 通知。
- **`neigh->ha_lock` 的 seqlock**：`neigh_resolve_output()` 与 `neigh_connected_output()` 用 `read_seqbegin/retry` 读 `neigh->ha`，写侧 `neigh_update()` 用 `write_seqlock`；这是无锁读路径，不适合在驱动里直接改 `ha`。

## GC, Timers and Per-Namespace Limits

- **`neigh_periodic_work()`** 按 `gc_interval` 周期运行，遍历 `neigh_table->hash_buckets` 与 `phash_buckets`（proxy 表）：把 `NUD_REACHABLE` 且超过 `gc_stale_time` 的条目降为 `NUD_STALE`；`NUD_FAILED`/`NUD_INCOMPLETE` 释放；`neigh->used` 与 `refcnt` 决定是否能回收。
- **forced GC** 在新建邻居时表项超过 `gc_thresh2`/`gc_thresh3` 触发；`gc_thresh1` 以下不回收；默认阈值与系统内存、CPU 数相关，容器高并发短连接场景应及时看 `table_fulls`（`/proc/net/stat/arp_cache`、`ip -s neigh`）。
- **per-netns**：`neigh_table` 属于 `struct net`（IPv4 的 `arp_tbl`、IPv6 的 `nd_tbl`），但每个 netns 的 `gc_thresh*` 是 sysctl；容器 `veth` 上的邻居表与宿主 bridge 的 FDB 是两套东西，`bridge fdb show` 才能看二层转发表。
- **`NEIGH_UPDATE_F_*` 标志**：`neigh_update()` 的 `flags` 控制是否允许覆盖 static/permanent、是否 notify、是否 override 等；用户态 `ip neigh replace` 对应 `NLM_F_REPLACE`/`NLM_F_CREATE`，误用 `change` 可能改不动 `NUD_NOARP` 条目。

## Observing Resolution in Action

```bash
# 查看邻居统计与表项（含失败计数）
ip -s neigh show dev eth0
ip -s neigh show nud all dev eth0
cat /proc/net/stat/arp_cache

# 跟踪 ARP/ND 事件（需要 root 与 tracefs）
echo 1 > /sys/kernel/debug/tracing/events/napi/napi_gro_receive_entry/enable 2>/dev/null || true
# 更直接：neigh 事件在 tracepoint neigh:neigh_update / neigh:neigh_create
cat /sys/kernel/debug/tracing/events/neigh/ 2>/dev/null

# 调试一个目标卡在 INCOMPLETE
ip neigh get 10.0.0.5 dev eth0
tcpdump -i eth0 -nn arp or icmp6 -c 20
```

- `ip neigh get` 比 `ip neigh show` 更直接，按目标/设备查表项状态；
- `neigh:neigh_update` tracepoint 的 `old`/`new`/`flags` 能看清是谁把条目改了（内核 ARP/ND、用户态 `ip neigh`、还是驱动）；
- 若 `ip -s neigh` 显示 `unres_discards` 增长快，不是 ARP 包没发出去，而是 `arp_queue` 满（`unres_qlen`/`unres_qlen_bytes`），先解决二层可达性或调大队列只治标。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [路由子系统：决定下一跳 IP](/docs/CS/OS/Linux/net/Route.md)
- [IP](/docs/CS/OS/Linux/net/IP.md)
- [ICMP 与 ICMPv6](/docs/CS/OS/Linux/net/ICMP.md)
- [IPv6 与 NDP](/docs/CS/OS/Linux/net/IPv6.md)
- [虚拟网络设备](/docs/CS/OS/Linux/net/Virtual.md)
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [内核文档：neighbour（ARP 相关参数）](https://docs.kernel.org/networking/ip-sysctl.html)
2. [RFC 826 - An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
3. [RFC 4861 - Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861)
4. [Linux v7.2.7 source：net/core/neighbour.c、net/ipv4/arp.c、net/ipv6/ndisc.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
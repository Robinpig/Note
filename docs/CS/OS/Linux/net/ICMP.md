## Introduction

**ICMP（Internet Control Message Protocol，互联网控制报文协议）是 IP 层的控制与反馈协议**，直接封装在 IP 报文里传输（IPv4 协议号 1，IPv6 协议号 58）。它不承载用户数据，而是让主机和路由器传递“网络可达吗、包为什么被丢、路径 MTU 是多少、有没有更合适的下一跳”这类信号。`ping`、`traceroute`、目的不可达、超时、重定向和路径 MTU 发现都依赖它。

ICMP 常被当成“可有可无的诊断协议”，实际上它是 IP 能正确运转的反馈回路：没有 ICMP，发送方不知道包为何消失，也不知道路径 MTU；TCP 可能反复用过大的包重传，形成“小包通、大包卡”的黑洞。

本篇以 Linux v7.2.7 的 `net/ipv4/icmp.c`、`net/ipv4/route.c`、`net/ipv4/tcp_ipv4.c`、`net/ipv4/udp.c` 为基线，讲 IPv4 的 ICMP：报文格式、接收分发、差错生成与限速、错误如何交给 TCP/UDP socket、PMTU 与重定向。ICMPv6 见 [IPv6](/docs/CS/OS/Linux/net/IPv6.md)；协议基础对照 [CN/ICMP](/docs/CS/CN/ICMP.md)。

<div style="text-align: center;">

![ICMP 查询应答、差错反馈与 PMTU](../img/linux-net-icmp-pmtu.svg)

</div>

<p style="text-align: center;">图 1. ICMP 的查询与差错两条路径及 path MTU discovery：上半是 Echo 由内核直接回包，下半是 `icmp_send()` 回填原始 IP 头后由对端交给对应 socket；右侧是 PMTU 依赖 type 3 code 4 回传 MTU，以及限速与排错要点。</p>

## Packet Format

IPv4 ICMP 报文头固定 8 字节（`include/uapi/linux/icmp.h`）：

```c
struct icmphdr {
	__u8		type;       /* 消息类型 */
	__u8		code;       /* 子类型 */
	__sum16		checksum;
	union {
		struct {
			__be16	id;       /* ping：标识，常见为进程 pid */
			__be16	sequence; /* ping：序号 */
		} echo;
		__be32	gateway;    /* redirect：优选路由器地址 */
		struct {
			__be16	__unused;
			__be16	mtu;     /* fragmentation needed + DF：下一跳 MTU */
		} frag;
		__u8	reserved[4];
	} un;
};
```

校验和覆盖整个 ICMP 报文（IPv4 不含 IP 头；IPv6 还要加上 IPv6 伪首部）。`type` 决定大类，`code` 区分具体原因，`un` 字段的含义随类型变化。

**差错报文的数据区必须回填“触发该错误的原始 IP 头 + 至少前 8 字节传输层负载”**，接收方靠这段引用匹配到具体连接/端口。RFC 4884 允许差错报文携带更长的原始报文和扩展结构，Linux 对 IPv4 支持 `icmp_errors_extension_mask` 与 socket 的 `IP_RECVERR_RFC4884` 选项读取扩展长度；排障时 `tcpdump -vv` 能看到 quoted packet 的长度。

## Type Overview

ICMP 分**查询类（query）**与**差错类（error）**。`icmp_pointers[]` 里的 `error` 标志决定一个类型是否被当成差错——这个标志不仅决定接收路径怎么处理，也决定 `icmp_send()` 是否允许对它回差错。

### Query Class

| Type | 名称 | 作用 |
|---|---|---|
| 8 / 0 | Echo request / reply | **ping**：8 探测、0 回应，配合 id/sequence 算 RTT 与丢包 |
| 13 / 14 | Timestamp request/reply | 时间戳查询（少用） |
| 15 / 16 | Information request/reply | 已废弃 |
| 17 / 18 | Address mask request/reply | 地址掩码请求（基本废弃） |
| 30 / 31 | Traceroute（旧） | 早期路由追踪扩展，已废弃 |
| 42 / 43 | Extended Echo request/reply（RFC 8335） | 接口级探测（PROBE），默认关闭，`icmp_echo_enable_probe=0`；42 大于 `NR_ICMP_TYPES`，内核在通用类型分发表之前单独识别 |

### Error Class

| Type | 名称 | 典型 code 与含义 |
|---|---|---|
| 3 | Destination unreachable | 0 网络不可达、1 主机不可达、**3 端口不可达**、4 需分片但 DF 置位、5 源路由失败、9/10 管理策略禁止、13 通信被过滤 |
| 11 | Time exceeded | 0 TTL 减到 0（`traceroute` 原理）、1 分片重组超时 |
| 5 | Redirect | 告知主机有更优下一跳，更新主机路由/异常 |
| 4 | Source quench | 旧拥塞反馈，已废弃，现代由 ECN 和拥塞控制替代 |
| 12 | Parameter problem | IP 头字段非法/缺少必需选项 |

## Receive Processing icmp_rcv

ICMP 注册为 IP 协议处理函数（`inet_add_protocol`，协议号 1）。IP 层判定本机收后调用 `icmp_rcv()`：

```c
int icmp_rcv(struct sk_buff *skb)
{
	struct icmphdr *icmph;
	struct rtable *rt = skb_rtable(skb);
	struct net *net = dev_net_rcu(rt->dst.dev);

	/* 先做 XFRM 策略检查、统计、校验和，再 pull 8 字节 ICMP 头 */
	...
	if (icmph->type == ICMP_EXT_ECHO) {
		icmp_echo(skb);             /* 扩展 Echo 较早处理 */
		goto reason_check;
	}
	if (icmph->type == ICMP_EXT_ECHOREPLY || icmph->type == ICMP_ECHOREPLY) {
		ping_rcv(skb);              /* 交给 ping socket / raw socket */
		return ...;
	}
	...
	reason = icmp_pointers[icmph->type].handler(skb);
}
```

处理分几路：

- **Echo request**：`icmp_echo()` 检查 `icmp_echo_ignore_all` 后，把 type 改为 Echo reply、交换源/目的地址沿原路发回；回包数据区原样带上。ping 不需要目标端开服务，就是内核在协议栈里直接应答。`ping_rcv()` 把 Echo reply 交给匹配的 ping socket（`IPPROTO_ICMP` 的 datagram socket）或 raw socket。
- **错误报文**：`icmp_unreach()` 校验内层 IP 头，按 type/code 处理 PMTU 等字段，然后 `icmp_socket_deliver()`：先 `raw_icmp_error()` 通知匹配的 raw socket，再按内层协议号查 `inet_protos[]`，调用对应协议的 `err_handler`（TCP 是 `tcp_v4_err()`，UDP 是 `__udp4_lib_err()`，ICMP 自己的 `icmp_err()` 处理 ping 会话错误）。
- **Redirect**：`icmp_redirect()` 同样走 `icmp_socket_deliver()`，把网关地址作为 info 传给传输层；TCP 在 socket 上调用 `dst->ops->redirect()` 更新路由缓存，UDP/RAW 也按各自逻辑处理。
- **异常或未知类型**：长度不足、校验和错误、未知 type 计入 `InErrors`/`CsumErrors`，静默丢弃；广播/组播上的 Echo/Timestamp 是否忽略由 `icmp_echo_ignore_broadcasts`（默认 1）控制。

扩展 Echo（PROBE）是 RFC 8335 的接口探测：请求里带接口名/索引/地址的扩展对象，内核按对象找到设备并构造 `ICMP_EXT_ECHOREPLY`，默认因 `icmp_echo_enable_probe=0` 不启用。

### Rate Limit and Security

发送 ICMP 差错有**两级限速**和一个**类型掩码**，读源码时要注意它们是串联的：

1. **全局令牌桶**：`icmp_msgs_per_sec`（默认 10000）决定每秒补充的令牌，`icmp_msgs_burst`（默认 10000）是桶容量；`icmpv4_global_allow()` 先看 `icmp_ratemask` 是否包含该 type，不包含或属于豁免类型直接放行；包含则消耗全局令牌，失败计数 `IcmpRatelimitGlobal`。
2. **每目标限速**：`icmp_ratelimit`（默认 `1 * HZ`，即同一目标最小间隔约 1 秒），按目的地址在 `inet_peer` 里记录上次发送时间；失败计数 `IcmpRatelimitHost`。loopback 出口不受每目标限制。
3. **类型豁免**：`icmpv4_mask_allow()` 明确规定 `ICMP_FRAG_NEEDED`（type 3 code 4，PMTU）**不受限速**；`icmp_ratemask` 默认 `0x1818` 覆盖 Destination Unreachable、Time Exceeded、Parameter Problem 等，不含 Echo。

这个设计一方面防放大攻击（错误应答不能变成反射流量），另一方面避免故障期间差错风暴；但代价是突发丢包时上游可能只收到少量 PMTU 通知。普通站点安全实践可放行 Echo、谨慎过滤明显伪造的差错，**不应一刀切封禁全部 ICMP**，否则 PMTUD 失效会导致大包黑洞。排查时看 `/proc/net/snmp` 的 `Icmp:` 行（`InDestUnreachs`、`OutFragNeeded`、`OutRatelimit*` 等）、`nstat -az Icmp*`，并用 `tcpdump -i any icmp` 区分“根本没发出”还是“发出但被路径过滤”。

## How Error Messages Are Generated

协议栈发现问题时调用 `icmp_send()`（最终进入 `__icmp_send()`）构造差错。它不会对任何包都回，前置检查决定了“该不该回”：

- 必须能找到入包的路由表和合法 IP 头；
- `skb->pkt_type` 必须是 `PACKET_HOST`，且路由不是广播/多播——**不对二层/三层广播、组播回差错**；
- 只对第一个分片回（`iph->frag_off & IP_OFFSET` 为 0）；
- 如果本次要发的是差错，而原包本身也是 ICMP 差错，**不再回差错**，避免差错风暴/死循环；
- 全局与每目标限速检查通过；
- 差错报文总长控制在 576 字节以内（减去外层 IP 头、选项和 ICMP 头后填入原始包），保证任何路径都能送达；
- 源地址优先取入包目的地址；若路由结果不是 LOCAL，按 `icmp_errors_use_inbound_ifaddr` 决定用入接口地址还是默认选路地址，再走 `icmp_route_lookup()` 选出口。

发送时每个 CPU 有一个专用的内核 ICMP 控制 socket（`ipv4_icmp_sk` per-cpu，`SOCK_RAW`/`IPPROTO_ICMP`），用 `icmp_xmit_lock()` 串行化该 CPU 的构造；`ipc.sockc.mark` 继承入包 mark 以便策略路由看到同一标记；NAT 场景下 `icmp_ndo_send()` 会先把原始包 saddr 换成 NAT 前的地址再生成差错，避免对端收到映射后的地址而找不到连接。

典型触发点：

| 触发点 | 调用位置 | 生成 |
| :-- | :-- | :-- |
| 目的端口无监听 | UDP `udp_err` / `udp_lib_err` 一侧对未匹配包回 `ICMP_PORT_UNREACH` | type 3 code 3，`traceroute` UDP 模式依赖它 |
| TTL 减到 0 | IPv4 转发/本机路径 `ip_decrease_ttl()` 后发现 TTL 归零 | type 11 code 0，`traceroute` 逐跳定位 |
| 路由不可达 | 路由查找结果为 unreachable/无路由 | type 3 code 0/1 等 |
| DF 置位且超 MTU | 转发/发送发现包大于出口 MTU 且不能分片 | type 3 code 4，携带下一跳 MTU |
| 参数/选项错误 | IP 头解析失败、选项非法 | type 12 |
| 重定向 | 路由判定发现同网段有更优网关 | type 5 |

### Socket Delivery: Who Gets the Error

`icmp_socket_deliver()` 只负责按内层协议分发，真正决定连接命运的是传输层：

- **TCP** `tcp_v4_err()`：先按内层四元组找 established socket 或 `NEW_SYN_RECV`；检查内层序号是否落在 `[snd_una, snd_nxt]`，不在窗口内计入 `OutOfWindowICMPs` 并忽略（防伪造 ICMP）；如果 socket 正被用户态持有，除 PMTU 外会丢弃并计 `LockDroppedICMPs`。连接处于 `SYN_SENT`/`SYN_RECV` 时，不可达差错可让连接直接失败并写 `sk_err`；已 ESTABLISHED 时，除 `RECVERR` 打开外，大多数差错只记 `sk_err_soft`，让重传超时决定是否放弃（RFC 1122 允许网络瞬断）。PMTU 差错走 `tcp_v4_mtu_reduced()`：更新路由 PMTU、`tcp_sync_mss()` 调整 MSS，并 `tcp_simple_retransmit()` 立即重传。
- **UDP** `__udp4_lib_err()`：按内层四元组查 socket；找不到时尝试 UDP 封装隧道（`encap_type`，如 VXLAN/Geneve）的 error handler。`ICMP_FRAG_NEEDED` 调 `ipv4_sk_update_pmtu()`，若 socket 没有设 `IP_PMTUDISC_DONT`，则把错误设为 `EMSGSIZE`；否则忽略。其他不可达按 `icmp_err_convert[]` 映射成 `EHOSTUNREACH`/`ECONNREFUSED` 等，并区分是否 `fatal`。开了 `IP_RECVERR` 的 socket 会把错误放进错误队列（`ip_icmp_error()` 构造 `sock_extended_err` 后入队，`recvmsg(MSG_ERRQUEUE)` 读取），否则异步错误对已连接 UDP 只在下次操作时体现，未连接 socket 通常静默。
- **Raw / Ping socket**：`raw_icmp_error()` 遍历匹配协议的 raw socket，`raw_err()` 把错误入队；ping socket 由 `ping_err()` 处理，走 `ipv4_sk_update_pmtu()` 或记录错误。

`icmp_err_convert[]` 的常见映射：PORT_UNREACH → `ECONNREFUSED`（fatal），PROTO_UNREACH → `ENOPROTOOPT`（fatal），HOST_UNREACH → `EHOSTUNREACH`，NET_UNREACH → `ENETUNREACH`，FRAG_NEEDED → `EMSGSIZE`（非 fatal）。

<div style="text-align: center;">

![ICMP 差错的发送闸门、报文结构与投递路径](../img/linux-net-icmp-errors.svg)

</div>

<p style="text-align: center;">图 2. ICMP 差错的发送闸门、报文结构与投递路径：上排是触发点、合法性检查、限速与出口；中间是回填原始头与 L4 前 8 字节的差错报文；下排是 TCP/UDP/RAW 如何校验并消费这些信息。</p>

## PMTU: Path MTU Discovery

**PMTUD 让发送方知道到对端整条路径上最小的 MTU**，从而发出不用中途分片的最大包：

1. 发送方在 IP 头置 **DF** 位，表示“这条路径上不能分片”；
2. 某跳出口 MTU 小于包长时，路由器/主机不分片，丢弃并回 **ICMP type 3 code 4（fragmentation needed）**，其中携带下一跳 MTU；
3. 发送方根据 ICMP 更新到该目的地的路由异常（dst 的 `mtu` 元数据），重传更小的包；逐跳下降直到路径最小 MTU。

Linux 侧的细节：

- 路由缓存/异常保存 PMTU，`dst_mtu()` 读取；`ip_route_output` 等路径取 `min(设备 MTU, pmtu)`，新建路由异常通常从 `min_pmtu` 起（默认 552 字节，见 `net.ipv4.min_pmtu`）；
- `net.ipv4.ip_no_pmtu_disc` 控制处理模式：0 正常接受 ICMP 报告的 MTU；1 忽略报告 MTU、按 `min_pmtu` 处理并允许本机分片；2 完全丢弃入站 PMTU 消息；3 仅接受能通过协议严格校验的 PMTU（当前 TCP、SCTP 能校验序号/关联，适合 DNS 等抗伪造场景）；
- TCP 建连时按路由 PMTU 算 MSS；收到 FRAG_NEEDED 后 `tcp_mtu_reduced()` 降低 MSS、调整拥塞窗口并立即重传；`tcp_mtu_probing`（0 关闭、1 黑洞后启用、2 始终启用）是 TCP 自己的黑洞探测回退，不等同于完整 RFC 4821 PLPMTUD，对 UDP/QUIC 不生效；
- 隧道/VXLAN/VPN 要显式给外层头留出余量：VXLAN 的 `vxlan_change_mtu()` 把内层最大 MTU 限制为 `lowerdev->mtu - vxlan_headroom()`，若 underlay 不支持分片/ICMP 被过滤，就会出现“容器内小包通、大包卡”。

ICMP 被防火墙吞掉的网络会出现 **PMTU 黑洞**：发送方反复用原大小发、包反复被丢，表现为 TCP 握手正常但 TLS 证书/大响应卡住。排障用 `ping -M do -s 1400 <host>` 逐级减小验证，对照 `ip route get <dst>` 输出的 `mtu`、`ss -tin` 里的 `mss` 与 `tracepath`；必要时临时降低接口 MTU/MSS clamp 或放行 type 3 code 4。

## Redirect: Don't Trust Blindly

ICMP Redirect（type 5）来自“同一链路上的路由器”：它告诉主机发往某目的地的包可以改走另一个网关。Linux 接收后：

- TCP 在 socket 路由缓存上调用 `dst->ops->redirect()` 更新下一跳；
- UDP/RAW 的错误处理也按 `ipv4_sk_redirect()` 更新路由；
- 是否接受重定向受 `accept_redirects`/`secure_redirects` 等 sysctl 控制，默认只接受来自当前网关、同链路的路由器发出的重定向。

现代网络通常禁用或谨慎启用 redirect：攻击者伪造 ICMP Redirect 可以把流量引到错误下一跳，且 ECMP/路由协议自己会选路。排障看到 `ip route` 出现带 `via` 的 host route 或 `/proc/net/rt_acct` 异常，先怀疑 redirect。

## ICMPv6: Same Idea, Different Protocol

IPv6 把 ICMP 职责拆给了 ICMPv6（协议号 58），格式与 IPv4 ICMP 类似，但校验和包含 IPv6 伪首部，且**路由器不在中途分片**：

| Type | 名称 | 用途 |
| :-- | :-- | :-- |
| 1 | Destination Unreachable | 类似 IPv4 type 3（code 0 无路由、3 地址不可达、4 端口不可达等） |
| 2 | Packet Too Big | 声明链路 MTU，是 IPv6 唯一的路径 MTU 发现机制（没有 DF 位，所有包默认不许中途分片） |
| 3 | Time Exceeded | TTL（hop limit）超时或分片重组超时 |
| 4 | Parameter Problem | 头字段/扩展头错误 |
| 128 / 129 | Echo request / reply | ping6 |
| 133–137 | Router Solicitation/Advertisement、Neighbor Solicitation/Advertisement、Redirect | NDP：路由发现、地址解析、DAD、重定向 |
| 130–132 | MLD 查询/报告/完成 | 组播成员管理 |

IPv6 的 NDP 直接建立在 ICMPv6 上，所以“封禁 ICMPv6”会同时打断地址解析、SLAAC、DAD 和 PMTU，后果比 IPv4 封 ICMP 更严重。邻居子系统里有 NS/NA 的状态机细节，见 [Neighbor 的 IPv6 NDP](/docs/CS/OS/Linux/net/Neighbor.md)；IPv6 收发见 [IPv6](/docs/CS/OS/Linux/net/IPv6.md)。


## Rate Limit Internals

前面只说了“两级限速”，真正读代码时要把**令牌桶、类型掩码、每目标限速、豁免规则**分开看。`__icmp_send()` 先过全局门，再在 `icmp_push_reply()` 附近过每目标门；二者都通过后才消耗全局令牌并真正发送。

```c
// net/ipv4/icmp.c
static bool icmpv4_global_allow(struct net *net, int type, int code,
				bool *apply_ratelimit)
{
	if (icmpv4_mask_allow(net, type, code))
		return true;

	if (icmp_global_allow(net)) {
		*apply_ratelimit = true;
		return true;
	}
	__ICMP_INC_STATS(net, ICMP_MIB_RATELIMITGLOBAL);
	return false;
}
```

`icmpv4_mask_allow()` 先查 `icmp_ratemask` 的位图：**不在掩码里的类型不限速，且不会进入每目标检查**。这在开放 PMTU 时很关键：type 3 code 4（`ICMP_FRAG_NEEDED`）的豁免位由 `icmp_ratemask` 默认值保证；如果运维把掩码改坏，PMTU 通知会先被全局桶或 per-host 桶截掉。

```c
// net/ipv4/icmp.c
static bool icmpv4_xrlim_allow(struct net *net, struct rtable *rt,
			       struct flowi4 *fl4, int type, int code,
			       bool apply_ratelimit)
{
	struct dst_entry *dst = &rt->dst;
	struct inet_peer *peer;
	struct net_device *dev;
	int peer_timeout;
	bool rc = true;

	if (!apply_ratelimit)
		return true;

	peer_timeout = READ_ONCE(net->ipv4.sysctl_icmp_ratelimit);
	if (!peer_timeout)
		goto out;

	/* No rate limit on loopback */
	rcu_read_lock();
	dev = dst_dev_rcu(dst);
	if (dev && (dev->flags & IFF_LOOPBACK))
		goto out_unlock;

	peer = inet_getpeer_v4(net->ipv4.peers, fl4->daddr,
			       l3mdev_master_ifindex_rcu(dev));
	rc = inet_peer_xrlim_allow(peer, peer_timeout);

out_unlock:
	rcu_read_unlock();
out:
	if (!rc)
		__ICMP_INC_STATS(net, ICMP_MIB_RATELIMITHOST);
	else
		icmp_global_consume(net);
	return rc;
}
```

读这段要抓住四个细节：

- **`apply_ratelimit` 是全局门给的**：全局门豁免的类型不会走入 per-host 桶，因此不存在“全局放行、每目标仍被限”的组合；
- **loopback 无限速**：容器同主机、负载均衡探活走 `lo` 时，`icmp_ratelimit` 不生效，不要把本机测试当成生产行为；
- **每目标按目的地址 + VRF ifindex 映射到 `inet_peer`**：同一个目的地址在不同 VRF 或 L3 master 下分开计数，避免多租户互相挤占；
- **令牌在 per-host 通过后才扣**：per-host 失败只记 `IcmpRatelimitHost`，不消耗全局 `icmp_msgs_per_sec`，所以 per-host 限得越狠，全局桶反而越耐用。

一次 PMTU 故障中，`nstat -az Icmp*` 应同时看 `IcmpOutDestUnreachs`、`IcmpOutFragNeeded`、`IcmpRatelimitGlobal`、`IcmpRatelimitHost`。若 `OutFragNeeded` 为 0，说明包根本没走到回 ICMP 的位置（路由、防火墙丢或不是本机转发）；若 `OutFragNeeded` 有增长但发送方没收到，问题在路径过滤或 `icmp_ratelimit` 太短导致突发被丢弃。

## Error Queue and Demux

ICMP 差错到达后，先从外层 ICMP 头里取出**内层原始 IPv4 头 + 至少 8 字节 L4 头**，再按内层协议号交给注册的 `err_handler`；并不是按外层 ICMP 的源/目的地址找 socket。

```c
// net/ipv4/icmp.c
static void icmp_socket_deliver(struct sk_buff *skb, u32 info)
{
	const struct iphdr *iph = (const struct iphdr *)skb->data;
	const struct net_protocol *ipprot;
	int protocol = iph->protocol;

	/* Checkin full IP header plus 8 bytes of protocol to
	 * avoid additional coding at protocol handlers.
	 */
	if (!pskb_may_pull(skb, iph->ihl * 4 + 8))
		goto out;

	/* IPPROTO_RAW sockets are not supposed to receive anything. */
	if (protocol == IPPROTO_RAW)
		goto out;

	raw_icmp_error(skb, protocol, info);

	ipprot = rcu_dereference(inet_protos[protocol]);
	if (ipprot && ipprot->err_handler)
		ipprot->err_handler(skb, info);
	return;

out:
	__ICMP_INC_STATS(dev_net_rcu(skb->dev), ICMP_MIB_INERRORS);
}
```

注意顺序：**先给 raw socket 复制一份，再交给内层协议**。`raw_icmp_error()` 不消费原 skb，内层协议拿到的是同一份内层包；若 `pskb_may_pull()` 失败（比如只回填了 8 字节 IP 头），直接计 `InErrors` 并丢弃，TCP/UDP 完全看不到这类残缺差错。

差错进入 socket 错误队列的公共构造是 `ip_icmp_error()`（UDP/TCP/RAW 在各自 `err_handler` 中决定是否调用）：

```c
// net/ipv4/ip_sockglue.c
void ip_icmp_error(struct sock *sk, struct sk_buff *skb, int err,
		   __be16 port, u32 info, u8 *payload)
{
	struct sock_exterr_skb *serr;

	skb = skb_clone(skb, GFP_ATOMIC);
	if (!skb)
		return;

	serr = SKB_EXT_ERR(skb);
	serr->ee.ee_errno = err;
	serr->ee.ee_origin = SO_EE_ORIGIN_ICMP;
	serr->ee.ee_type = icmp_hdr(skb)->type;
	serr->ee.ee_code = icmp_hdr(skb)->code;
	serr->ee.ee_pad = 0;
	serr->ee.ee_info = info;
	serr->ee.ee_data = 0;
	serr->addr_offset = (u8 *)&(((struct iphdr *)(icmp_hdr(skb) + 1))->daddr) -
				   skb_network_header(skb);
	serr->port = port;

	if (skb_pull(skb, payload - skb->data)) {
		if (inet_test_bit(RECVERR_RFC4884, sk))
			ipv4_icmp_error_rfc4884(skb, &serr->ee.ee_rfc4884);

		skb_reset_transport_header(skb);
		if (sock_queue_err_skb(sk, skb) == 0)
			return;
	}
	kfree_skb(skb);
}
```

这里的关键字段：

| 字段 | 含义 | 用户态怎么读 |
| --- | --- | --- |
| `ee_errno` | 映射后的 errno | `EMSGSIZE`、`ECONNREFUSED`、`EHOSTUNREACH` |
| `ee_origin` | 错误来源 | `SO_EE_ORIGIN_ICMP` 表示来自网络 ICMP |
| `ee_type` / `ee_code` | 原始 ICMP type/code | 区分 PTB 与端口不可达 |
| `ee_info` | 附加信息 | PMTU 场景是下一跳 MTU |
| `ee_rfc4884` | RFC 4884 扩展状态 | 需要同时设 `IP_RECVERR_RFC4884` |
| `serr->port` | 出错的本地端口 | 多 socket 复用时的归属线索 |

错误入队后，应用必须用 `recvmsg(fd, &msg, MSG_ERRQUEUE)` 主动取；`recv()` 普通路径不会读错误队列。`IP_RECVERR` 没打开时，UDP 的错误处理会按 `err` 是否 fatal 决定写 `sk_err` 还是直接忽略；TCP 则把大多数错误当成 soft error，等重传状态机决定是否放弃连接。`ip_icmp_error()` 在错误队列满时 `sock_queue_err_skb()` 返回非 0，于是释放克隆 skb，不阻塞发送端——这也是“ICMP 差错永远不能反压正常发包”的设计约束。

<div style="text-align: center;">

![ICMP 限速与错误队列](../img/linux-net-icmp-p2.svg)

</div>

<p style="text-align: center;">图 3. ICMP 的限速与错误投递：全局桶与 per-host 桶串行检查，豁免类型直达；差错按内层协议分流到 raw 与 transport，再按 `IP_RECVERR` 决定进错误队列还是只写 `sk_err`。</p>

## Redirect Path and Hardening

ICMP Redirect 的内核处理比“改一下路由”轻量得多：`icmp_redirect()` 只做最小校验，然后复用同一套 `icmp_socket_deliver()`，把 `gateway` 当作 `info` 交给传输层。

```c
// net/ipv4/icmp.c
static enum skb_drop_reason icmp_redirect(struct sk_buff *skb)
{
	if (skb->len < sizeof(struct iphdr)) {
		__ICMP_INC_STATS(dev_net_rcu(skb->dev), ICMP_MIB_INERRORS);
		return SKB_DROP_REASON_PKT_TOO_SMALL;
	}

	if (!pskb_may_pull(skb, sizeof(struct iphdr))) {
		/* there aught to be a stat */
		return SKB_DROP_REASON_NOMEM;
	}

	icmp_socket_deliver(skb, ntohl(icmp_hdr(skb)->un.gateway));
	return SKB_NOT_DROPPED_YET;
}
```

真正的“是否接受”在传输层和路由层：TCP 的 `tcp_v4_err()` 对 `ICMP_REDIRECT` 调 `ipv4_sk_redirect()`；UDP 的 `udp_err()` 也走 `ipv4_sk_redirect()`；路由子系统再检查来源是否为当前网关、入接口是否同一子网、是否开启 `accept_redirects`。`secure_redirects` 默认只信任默认网关列表中的路由器；`shared_media` 控制是否接受来自非当前网关的 redirect。**只有主机角色的接口默认接受 redirect；开启 `forwarding=1` 的路由器接口默认拒绝**，因为路由器靠路由协议收敛，不该被单个 ICMP 报文带偏。

现代部署里建议直接关闭主机 redirect（`accept_redirects=0`、`send_redirects=0`），原因有三个：

1. 伪造 ICMP Redirect 可以把受害者流量引到攻击者下一跳，尤其在缺 uRPF 的扁平二层网络；
2. ECMP/OSPF/BGP 已经能处理路径变化，ICMP redirect 属于过期机制；
3. 重定向只会插入一条 host route 或更新 `dst`，不改变 `ip rule`/策略路由；在 policy routing 和多 VRF 场景下，redirect 的结果可能与业务预期不一致。

IPv6 的 Redirect 由 `ndisc_rcv()` 处理，同样要求来源是链路本地路由器、目标地址可达，并受 `accept_redirects` 约束；`ip -6 route get` 看到 `redirect` 标志时先检查 `net.ipv6.conf.*.accept_redirects`，不要误以为是路由表被静态改写。

## ICMPv6 Errors and PMTU Black Hole

IPv6 没有 IPv4 的校验和独立步骤：ICMPv6 校验和包含 IPv6 伪首部，且 TCP/UDP 校验和也依赖伪首部。`icmpv6_rcv()` 先校验 XFRM 策略与校验和，再按 `type` 分派：

```c
// net/ipv6/icmp.c
	switch (type) {
	case ICMPV6_ECHO_REQUEST:
		if (!net->ipv6.sysctl.icmpv6_echo_ignore_all)
			reason = icmpv6_echo_reply(skb);
		break;
	case ICMPV6_EXT_ECHO_REQUEST:
		if (!net->ipv6.sysctl.icmpv6_echo_ignore_all &&
		    READ_ONCE(net->ipv4.sysctl_icmp_echo_enable_probe))
			reason = icmpv6_echo_reply(skb);
		break;

	case ICMPV6_ECHO_REPLY:
	case ICMPV6_EXT_ECHO_REPLY:
		ping_rcv(skb);
		return 0;

	case ICMPV6_PKT_TOOBIG:
		if (!pskb_may_pull(skb, sizeof(struct ipv6hdr)))
			goto discard_it;
		hdr = icmp6_hdr(skb);
		/* to notify */
		fallthrough;
	case ICMPV6_DEST_UNREACH:
	case ICMPV6_TIME_EXCEED:
	case ICMPV6_PARAMPROB:
		reason = icmpv6_notify(skb, type, hdr->icmp6_code,
				       hdr->icmp6_mtu);
		break;
	case NDISC_ROUTER_SOLICITATION:
	case NDISC_ROUTER_ADVERTISEMENT:
	case NDISC_NEIGHBOUR_SOLICITATION:
	case NDISC_NEIGHBOUR_ADVERTISEMENT:
	case NDISC_REDIRECT:
		reason = ndisc_rcv(skb);
		break;
```

`icmpv6_notify()` 要从内层 IPv6 头开始跳过扩展头，找到上层协议号再把差错交给 `inet6_protos[nexthdr]->err_handler`：

```c
// net/ipv6/icmp.c
	nexthdr = ((struct ipv6hdr *)skb->data)->nexthdr;
	if (ipv6_ext_hdr(nexthdr)) {
		/* now skip over extension headers */
		inner_offset = ipv6_skip_exthdr(skb, sizeof(struct ipv6hdr),
						&nexthdr, &frag_off);
		if (inner_offset < 0) {
			SKB_DR_SET(reason, IPV6_BAD_EXTHDR);
			goto out;
		}
	} else {
		inner_offset = sizeof(struct ipv6hdr);
	}

	/* Checkin header including 8 bytes of inner protocol header. */
	reason = pskb_may_pull_reason(skb, inner_offset + 8);
	if (reason != SKB_NOT_DROPPED_YET)
		goto out;

	if (nexthdr == IPPROTO_RAW) {
		/* Add a more specific reason later ? */
		reason = SKB_DROP_REASON_NOT_SPECIFIED;
		goto out;
	}

	ipprot = rcu_dereference(inet6_protos[nexthdr]);
	if (ipprot && ipprot->err_handler)
		ipprot->err_handler(skb, opt, type, code, inner_offset, info);

	raw6_icmp_error(skb, nexthdr, type, code, inner_offset, info);
	return SKB_CONSUMED;
```

这段解释了为什么 **IPv6 的 ICMP 差错对扩展头顺序很敏感**：内层包若带 Hop-by-Hop、Destination Options、Fragment 等扩展头，`ipv6_skip_exthdr()` 必须能正确走到 TCP/UDP 头；否则 `inner_offset` 失败，差错被丢并计 `IP6_BAD_EXTHDR`，发送方永远等不到 PTB。若内层包是分片且首片未包含完整上层头，RFC 8200 要求丢弃并回 Parameter Problem code 3，这正是 `ipv6_frag_rcv()` 里 `ipv6frag_thdr_truncated()` 检查的含义。

ICMPv6 自身也有限速：`icmpv6_global_allow()` 管全局桶，`icmpv6_xrlim_allow()` 按目的地址查 `inet_peer`（IPv6 peer），受 `net.ipv6.icmp.ratelimit`（每目标最小间隔）与 `net.ipv4.icmp_msgs_per_sec`（全局桶）控制；`net.ipv6.icmp.ratemask` 决定哪些 type 参与限速，**Packet Too Big 默认豁免**。隧道封装时还要注意 `net.ipv6.conf.*.icmpv6_echo_ignore_all` 只影响 Echo Request，不影响 PTB。

**PMTU 黑洞的最小复现与排查**：

- 现象：TCP 三次握手成功，TLS ClientHello 发出后卡住；或 HTTP 小响应正常、大响应超时；`ss -tin` 显示 `retrans` 增长但 `cwnd` 收敛，`rto` 升高。
- 原因：路径某跳 MTU 小于 1500，中间设备丢大包并试图发 ICMPv6 PTB（type 2）或 IPv4 frag needed，但防火墙把 ICMP 全封了；发送方持续按 1500 重传，形成黑洞。
- 验证：`ping -6 -M do -s 1400 <host>` 逐级减小；`tracepath -6 <host>` 看每跳 PMTU；`tcpdump -ni any 'icmp6 and ip6[40] == 2'` 确认 PTB 是否到达；`ip -6 route get <dst>` 看 `mtu` 是否更新；`nstat -az Ip6Reasm* Icmp6OutPktTooBigs Icmp6InPktTooBigs` 看计数。
- 修复：放行 ICMPv6 type 2 与 IPv4 type 3 code 4；隧道接口显式留出外层头（`ip link set dev vxlan0 mtu 1450`）；临时在出口做 TCP MSS clamp（`iptables -t mangle -A POSTROUTING -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu`）；启用 `net.ipv4.tcp_mtu_probing=1` 只对 TCP 生效，不能救 UDP/QUIC。


## Links

- [IP](/docs/CS/OS/Linux/net/IP.md)
- [UDP](/docs/CS/OS/Linux/net/UDP.md)
- [路由子系统](/docs/CS/OS/Linux/net/Route.md)
- [邻居子系统](/docs/CS/OS/Linux/net/Neighbor.md)
- [IPv6 与 NDP](/docs/CS/OS/Linux/net/IPv6.md)
- [UDP](/docs/CS/OS/Linux/net/UDP.md) — 错误队列与 UDP 封装
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md) — PMTU 黑洞案例
- [network](/docs/CS/OS/Linux/net/network.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

- [Internet Control Message Protocol, RFC 792](https://datatracker.ietf.org/doc/html/rfc792)
- [Path MTU Discovery, RFC 1191](https://datatracker.ietf.org/doc/html/rfc1191)
- [ICMP Extensions for Multi-Part Messages, RFC 4884](https://datatracker.ietf.org/doc/html/rfc4884)
- [Extended Echo Request for IPv4 and IPv6, RFC 8335](https://datatracker.ietf.org/doc/html/rfc8335)
- [ICMP man page / Linux ip-sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html)
- [Linux v7.2.7 source：net/ipv4/icmp.c、net/ipv4/route.c、net/ipv4/tcp_ipv4.c、net/ipv4/udp.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
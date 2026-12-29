## Introduction

IPv6 看似只是把地址从 32 位拉长到 128 位，但在内核网络栈里，它是一套**独立实现**：

- 独立的 FIB（`fib6_table` / `fib6_info` / `rt6_info`）与路由查找；
- 独立的地址管理（`addrconf`：SLAAC、DAD、临时地址、RA 处理）；
- 独立的邻居发现 NDP（取代 ARP，基于 ICMPv6）；
- 独立的扩展头链（Extension Headers），把选项、路由、分片都做成「链式头部」；
- **中间路由器不重组、不分片**：分片只在源端做，PMTU 靠 ICMPv6 Packet Too Big 反向收敛。

这五条差异决定了 IPv6 的主线：**接收时逐个头解析、本地才重组；发送时按 dst MTU 决定是否源端分片；转发时超长只回 PTB；地址必须先经过 DAD 才能正常使用**。

<div style="text-align: center;">

![IPv6 收发与地址主线](../img/linux-net-ipv6-pipeline.svg)

</div>

<p style="text-align: center;">图 1. IPv6 主线：`ipv6_rcv` 后由 fib6 路由到本机或转发；本机路径逐个解析扩展头并做分片重组；转发路径超 MTU 只发 ICMPv6 Packet Too Big；地址侧由 addrconf 管 SLAAC/DAD/生命周期，fib6 管转发。</p>

## Mental Model: Four Rules That Explain IPv6

读 IPv6 代码前先记住四条规则，后面每个函数都能对上号：

| 规则 | 含义 | 对应实现 |
| :-- | :-- | :-- |
| **固定头很薄，选项挂在链上** | 基础头固定 40 字节，选项/分片/路由信息放扩展头；`next header` 像链表指针 | `ipv6hdr`、`ip6_protocol_deliver_rcu()` 的扩展头循环 |
| **分片只在源端，重组只在终点** | 路由器看到超大包直接回 ICMPv6 Type 2，不切片、不重组 | `ip6_fragment()`、`ipv6_frag_rcv()`、`ip6_forward()` |
| **最小 MTU 是 1280** | 链路可以不支持更大的帧，但 IPv6 节点必须能处理 1280 字节 | `IPV6_MIN_MTU`、`ip6_dst_mtu_*()` |
| **地址先验证再启用** | 地址不是配置上就能用，要经过 DAD（重复地址检测），且随 RA 前缀生命周期变化 | `addrconf`、`IFA_F_TENTATIVE`、`INET6_IFADDR_STATE_*` |

## Basic Header

IPv6 基础头固定 **40 字节**，定义在 `include/uapi/linux/ipv6.h`：

```c
struct ipv6hdr {
#if defined(__LITTLE_ENDIAN_BITFIELD)
	__u8	priority:4,
		version:4;
#elif defined(__BIG_ENDIAN_BITFIELD)
	__u8	version:4,
		priority:4;
#endif
	__u8	flow_lbl[3];   // traffic class 低 4 位 + flow label 20 位

	__be16	payload_len;   // 负载长度 = 扩展头 + 传输层负载
	__u8	nexthdr;       // 下一个头类型：6=TCP, 17=UDP, 58=ICMPv6, 44=Fragment...
	__u8	hop_limit;     // 相当于 IPv4 TTL；每经过一个转发节点减 1

	struct in6_addr	saddr;
	struct in6_addr	daddr;
};
```

与 IPv4 的差别需要特别注意：

- **没有首部校验和**：L2 已有 FCS，L3/L4 校验由传输层和网卡卸载负责，减少路由器每跳计算；
- **没有分片相关字段**（ID、Flags、Fragment Offset 都不在基础头里）：分片信息在独立的 Fragment 扩展头中，只有源端分片时才插入；
- **没有选项字段**：选项全部放在扩展头；这使基础头固定 40 字节，路由器转发时的解析成本可控；
- **`payload_len` 不包含 40 字节基础头**，这与 IPv4 的 `tot_len` 不同，抓包脚本最容易在这里算错偏移。

### Extension Header Chain

每个扩展头都包含：`next header`（1 字节，下一层协议编号）+ `hdr ext len`（长度）+ 头类型相关字段。常见类型：

| Next Header 值 | 扩展头 | 作用 | Linux 处理位置 |
| :-- | :-- | :-- | :-- |
| 0 | Hop-by-Hop Options | 每个转发节点都要检查的选项 | `ipv6_parse_hopopts()`（路径上节点处理）；本机在 `exthdrs.c` |
| 43 | Routing | 源路由/段路由（SRv6） | `ipv6_rthdr_rcv()`；本地或 LWT/seg6 |
| 44 | Fragment | 分片偏移、M 标志、Identification | `ipv6_frag_rcv()` → `ip6_frag_queue()` |
| 60 | Destination Options | 只有目的节点（或指定节点）读取的选项 | `ipv6_destopt_rcv()` |
| 51 | Authentication Header（AH） | IPsec 认证 | XFRM/AH 处理；常与 IPsec 策略结合 |
| 50 | ESP | IPsec 加密负载 | XFRM 解封装后得到内层包 |
| 59 | No Next Header | 后面没有负载 | 结束解析 |

扩展头不是无限允许套下去的：v7.2.7 在 `include/net/ipv6.h` 定义 `IP6_MAX_EXT_HDRS_CNT = 12`。本机交付路径 `ip6_protocol_deliver_rcu()` 里每处理一个**非 final** 扩展头就 `exthdr_cnt++`，超过 12 直接丢弃，防止恶意链式扩展头把解析循环拖死。

扩展头解析的骨架在 `ip6_protocol_deliver_rcu()` 里：

```c
/* net/ipv6/ip6_input.c（节选） */
int exthdr_cnt = IP6CB(skb)->flags & IP6SKB_HOPBYHOP ? 1 : 0;

resubmit:
	if (!have_final) {
		if (!pskb_pull(skb, skb_transport_offset(skb)))
			goto discard;
		nexthdr = skb_network_header(skb)[nhoff];
	}
	ipprot = rcu_dereference(inet6_protos[nexthdr]);
	if (ipprot) {
		if (have_final) {
			if (!(ipprot->flags & INET6_PROTO_FINAL))
				goto discard;      /* 已见到最终协议，禁止再套 */
		} else if (ipprot->flags & INET6_PROTO_FINAL) {
			have_final = true;    /* 第一个最终协议：记下来，做组播校验 */
			/* ... */
		}
		/* ... 调 ipprot->handler ... */
	}
```

这里用「协议号 → `inet6_protocol`」统一注册了扩展头与传输层：

- 扩展头 handler 是 `INET6_PROTO_NOPOLICY` 或特殊 type，处理完把 `skb` 的 `nexthdr` 更新为下一个头，然后返回 `-1` 之类让主循环 `resubmit`；
- 传输层 handler（TCP/UDP/ICMPv6）标记 `INET6_PROTO_FINAL`，一旦遇到 final 协议，`have_final=true`，之后再出现任何非 final 协议都按非法封装丢弃（防止「TCP 里再塞 UDP 扩展头」这类绕过）；
- 组播目的地址在本机第一次见到 final 协议时会做 `ipv6_chk_mcast_addr()` 校验，只有加入对应组或 MLD 报文才继续；
- 未知 `nexthdr` 不做静默丢，回 ICMPv6 Parameter Problem（`ICMPV6_PARAMPROB_NEXTHEADER`），并把出错偏移告诉源端。

## Address Types

IPv6 地址长 128 位，按作用域与前缀分类：

| 类型 | 前缀/范围 | 说明 | 典型用途 |
| :-- | :-- | :-- | :-- |
| 全局单播 GUA | `2000::/3` | 全球可路由，IANA 分配 | 公网服务、业务地址 |
| 唯一本地 ULA | `fc00::/7`（常用 `fd00::/8`） | 私有/内网，类似 RFC1918 | 内网、Kubernetes/容器集群内部 |
| 链路本地 | `fe80::/10` | 每块接口自动生成，仅本链路有效 | NDP、路由协议 next hop、SLAAC 源 |
| 回环 | `::1/128` | 本机回环 | localhost |
| 未指定 | `::/0` | 未分配/未指定，不能作为普通源 | DAD 的 NS 源、socket bind 通配 |
| 组播 | `ff00::/8` | 带 scope（1 节点、2 链路、5 站点、E 全球）与 group id | ND 的 solicited-node、RA/MLD |
| 任播 anycast | 从单播空间分配 | 多个节点共享同一地址，路由到最近者 | DNS 根、CDN、部分云服务 |

几个不能靠「形态」猜的规则：

- **`fe80::` 开头的链路本地地址必须带 zone index**（如 `fe80::1%eth0`）；同一台机器不同接口可以有相同的 `fe80::1`，不带接口无法确定下一跳；
- **solicited-node 组播地址**由单播地址低 24 位生成：`ff02::1:ffXX:XXXX`；NS 与 DAD 都发到该组播组，只有接口加入这个组才会收到；
- 前缀长度不能随便写：GUA/ULA 常见 `/64`（SLAAC 要求 IID 64 位），点对点链路常用 `/127`（RFC 6164），环回是 `/128`；
- 组播地址只能作目的，不能作源；内核在 `ip6_rcv_core()`/`ipv6_chk_addr()` 等路径会检查源地址合法性。

## Address Lifecycle: SLAAC, DAD and States

IPv6 地址由 `addrconf`（`net/ipv6/addrconf.c`）管理。一个接口从 up 到地址可用，通常经过：

```text
接口 up
  └── 自动生成链路本地 fe80::/10（IID 由 MAC / 稳定随机 / 手工）
        └── DAD 检测（除非 accept_dad=0 或 loopback/NOARP）
              ├── 通过 → 地址从 tentative 转为 preferred
              └── 失败 → IFA_F_DADFAILED，避免使用
  └── 发 RS(133) 请求前缀（accept_ra 允许时）
        └── 收 RA(134)：前缀 + A/M/O 标志 → 生成 SLAAC 地址
              └── DAD → preferred；随 valid/preferred 生命周期老化
```

### SLAAC

SLAAC（Stateless Address Autoconfiguration）由路由器通过 RA 分发前缀：

- **RA 消息**（ICMPv6 Type 134）带：Router Lifetime、Current Hop Limit、M/O 标志、Prefix Information 选项（前缀、L 标志、A 标志、valid lifetime、preferred lifetime）、RDNSS/DNSSL 选项；
- **A 标志** = 1：主机可把该前缀与接口 IID 组合，自动生成地址（SLAAC）；
- **M 标志** = 1：提示主机用 DHCPv6 获取地址；**O 标志** = 1：用 DHCPv6 获取 DNS 等其他配置（Linux 的 `accept_ra`/`autoconf` 决定是否自己组合地址）；
- **L 标志** = 1：该前缀用于 on-link 判断，决定是否需要经路由器转发；
- IID 生成方式由 `addr_gen_mode` 控制：`EUI64`（默认，由 MAC 拼出）→ 隐私扩展/RFC 7217 稳定随机（`addr_gen_mode=1/2/3`）→ 临时地址（`use_tempaddr=1/2`，定期轮换、优先用于出站连接）；
- 转发节点（`net.ipv6.conf.all.forwarding=1`）默认不处理 RA，除非把 `accept_ra` 设为 `2`；这是「开了 IPv6 转发后 SLAAC 没地址」的常见原因。

### DAD

DAD（Duplicate Address Detection）在地址启用前确认链路上没有别的节点在用同一地址：

1. 地址加入接口，状态进入 `INET6_IFADDR_STATE_DAD`，设置 `IFA_F_TENTATIVE`；
2. 节点从 `::`（未指定地址）向该地址对应的 solicited-node 组播组发送 **NS（Neighbor Solicitation，Type 135）**，选项携带目标地址；源地址为 `::` 时不允许带 SLLA 选项；
3. 发 `dad_transmits` 次（默认 1），期间若收到**目的就是该地址的 NA**，或收到其他节点对该地址的 NS，判定冲突；
4. 冲突：`accept_dad=1` 时地址标记 `IFA_F_DADFAILED` 并停用；`accept_dad=2` 时若是 MAC 派生的链路本地地址冲突，还会把接口 `disable_ipv6=1`；`accept_dad=0` 则直接跳过 DAD 立即使用；
5. 通过：`addrconf_dad_completed()` 清 `IFA_F_TENTATIVE`，状态转 `POSTDAD`，地址变为 preferred，必要时发送 NA 宣告，并继续发 RS/MLD 报告。

相关实现在 `net/ipv6/addrconf.c` 的 `addrconf_dad_start()`、`addrconf_dad_work()`、`addrconf_dad_completed()`：

```c
/* 地址状态机枚举（include/net/if_inet6.h） */
enum {
	INET6_IFADDR_STATE_PREDAD,   /* 准备做 DAD */
	INET6_IFADDR_STATE_DAD,      /* DAD 进行中 */
	INET6_IFADDR_STATE_POSTDAD,  /* DAD 完成，地址可用 */
	INET6_IFADDR_STATE_ERRDAD,   /* DAD 失败/错误 */
	INET6_IFADDR_STATE_DEAD,     /* 地址已删除 */
};
```

注意区分**地址状态机**与**地址标志**：`ifp->state` 是 `addrconf` 内部工作流；用户 `ip -6 addr` 看到的 `tentative`、`deprecated` 来自 `IFA_F_TENTATIVE`、`IFA_F_DEPRECATED` 等标志。`tentative` 地址默认不能用于普通通信（`IFA_F_OPTIMISTIC` 乐观 DAD 例外：允许先用于建立连接，DAD 失败再撤销）。

### Address Lifetime and States

地址的生命周期由两个 timer 决定：`valid_lft` 与 `preferred_lft`：

```text
preferred  ──(preferred_lft 到期)──▶ deprecated ──(valid_lft 到期)──▶ invalid/删除
   │                                     │
   └── 可建立新连接、作为源地址           └── 不能新建连接，但已有连接可继续使用
```

- **preferred**：正常可用，SLAAC 默认 `preferred_lft` 来自 RA（常见 14400 秒或更长）；
- **deprecated**：`IFA_F_DEPRECATED`，新出站连接优先选其他 preferred 地址，但已有连接不受影响，仍可接收；
- **invalid**：`valid_lft` 到期或地址被删除，停止使用并从接口/路由中移除；
- **temporary**：`use_tempaddr=1` 时生成但优先使用公有地址；`use_tempaddr=2` 时出站优先用临时地址，默认有效 1 天、优先 1 小时，定期轮换（`temp_valid_lft`/`temp_prefered_lft`/`regen_advance`）；
- **经认证/内核随机**：`addrconf` 还为链路本地和 SLAAC 生成 stable secret（`stable_secret`），配合 `addr_gen_mode` 保证重启后 IID 稳定但不暴露 MAC。

## NDP

NDP（Neighbor Discovery Protocol）是 IPv6 的「ARP + ICMP 路由发现 + 无状态自动配置 + 重定向」合集，全部基于 ICMPv6：

| 消息 | Type | 作用 | 关键选项 |
| :-- | :-- | :-- | :-- |
| Router Solicitation (RS) | 133 | 主机请求 RA | SLLA |
| Router Advertisement (RA) | 134 | 路由器广播前缀/默认路由/标志 | Prefix Info、RDNSS、MTU、Route Info |
| Neighbor Solicitation (NS) | 135 | 解析邻居 MAC 或 DAD 探测 | SLLA（DAD 时省略） |
| Neighbor Advertisement (NA) | 136 | 应答 NS 或主动宣告 | TLLA、S/0（solicited/override）标志 |
| Redirect | 137 | 路由器告知主机有更好的下一跳 | Target Address、Destination Address |

内核实现分两层：

- **通用邻居表**：`net/core/neighbour.c` 的 `neigh_table`，IPv6 实例是 `nd_tbl`（`net/ipv6/ndisc.c`）；状态机 `NUD_NONE → INCOMPLETE → REACHABLE → STALE → DELAY → PROBE → FAILED`；
- **协议处理**：`ndisc_rcv()` 解析 ICMPv6 消息，NS/NA 更新邻居表，RS/RA 更新 `inet6_dev` 前缀/默认路由/MTU，Redirect 生成/更新 PMTU 与下一跳（`RTF_GATEWAY` 重定向例外）。

几个与 IPv4 不同的点：

- **地址解析使用 solicited-node 组播**而不是广播；NS 发到目标地址对应的 `ff02::1:ffXX:XXXX`，因此同一链路的其他接口不必都中断协议栈；
- **DAD 与 NS 共用消息格式**，靠源地址 `::` 和是否带 SLLA 区分；
- **邻居可达性由 NUD 状态机主动探测**：REACHABLE 超时进入 STALE，真正发包前先发 NS 探测（`mcast_solicit` 重试，默认 3 次；`retrans_time_ms` 默认 1000ms）；
- **RA 的默认路由生命周期**：Router Lifetime=0 表示撤销默认路由；`accept_ra_defrtr` 控制是否安装；`accept_ra_mtu` 控制是否采用 RA MTU（受 `mtu6` 最小 1280 约束）；
- **代理 NDP**：`proxy_ndp` + `ndp -s`/`ip -6 neigh add proxy` 可代答其他地址的 NS，常用于容器/负载均衡，不等同于 IPv4 的 proxy_arp 行为。

排障命令：

```bash
ip -6 neigh show                    # 邻居表状态（REACHABLE/STALE/INCOMPLETE/FAILED）
ip -6 neigh get 2001:db8::10        # 查单个邻居的 lladdr 与状态
ip -6 route show                    # 路由与 onlink 前缀
ip -6 route get 2001:db8::10        # 看最终出口、src、via、mtu
ip -6 addr show dev eth0            # 看 tentative/deprecated/valid_lft/preferred_lft
rdisc6 eth0                          # 查看收到/构造的 RA（需 radvd 工具包）
```

## Receive Path

入口从 `net/ipv6/ip6_input.c` 开始：

```text
网卡/NAPI
  │
  ▼
ipv6_rcv()
  │  pkt_type == PACKET_OTHERHOST 直接丢（非本机/组播）
  ▼
ip6_rcv_core()
  │  校验 version、payload_len、源地址合法性
  │  处理 Hop-by-Hop / 组播校验（部分场景）
  ▼
NF_INET_PRE_ROUTING（netfilter/ip6tables/nftables）
  │
  ▼
ip6_rcv_finish_core()  # early demux：已建立 TCP/UDP 连接可跳过完整路由
  │  无 dst 时调用 ip6_route_input() → fib6_lookup()
  ▼
ip6_rcv_finish(): 按 dst 分流
  ├── RTF_LOCAL → ip6_input()
  └── 其他      → ip6_forward()
```

### Local Delivery and Extension Headers

`ip6_input()` 做本机级检查（是否本机地址、netfilter `INPUT`、组播组校验等），然后调用 `ip6_protocol_deliver_rcu()` 进入扩展头循环：

- 循环每一步取当前 `nexthdr`，从 `inet6_protos[]` 找 handler；
- 若是扩展头（`!have_final`），handler 移动 `skb` 的头部指针/记录偏移，返回让循环继续；
- 遇到 final 协议（TCP/UDP/ICMPv6 等），标记 `have_final`，做一次组播校验（若目的为组播），然后调用 `ipprot->handler` 交付给传输层；
- 扩展头计数超过 `IP6_MAX_EXT_HDRS_CNT`（12）丢弃；未知协议回 ICMPv6 Parameter Problem；
- **non-final 扩展头出现在 final 之后**直接丢弃（见前面 `have_final` 分支），封堵绕过。

### Fragmentation and Reassembly on Receive

接收方向只有一处做分片重组：**本机最终目的地**。路径是：

1. 包在扩展头链中遇到 `NEXTHDR_FRAGMENT`（44）；
2. `ipv6_frag_rcv()` 解析 Fragment 头：`Identification`（32 位）、`Fragment Offset`（13 位，以 8 字节为单位）、`M` 标志；
3. **原子分片**（offset=0 且 M=0）：直接去掉 Fragment 头继续，不需要排队；
4. 非原子分片进入 `ip6_frag_queue()`：按 `(saddr, daddr, id, nexthdr)` 找重组队列（`inet_frag_queue` 红黑树），校验：
   - 首片（offset=0）必须包含完整的 L4 头，否则丢弃/回 Parameter Problem；
   - 片长必须 8 字节对齐（除最后一片）；
   - 检测重叠分片——发现重叠按策略丢弃整个数据报，避免重叠攻击；
5. 所有片到齐后 `ip6_frag_reasm()` 拼成完整 skb，挂回原 `dst`，重新进入协议交付；超时未到齐由 timer 清理（默认 30 秒量级，由 `ip6_frag_init` 初始化 `ip6_frags` 的 `timeout`）；
6. 内核用 `IP6CB(skb)->frag_max_size` 记录分片前的最大片 MTU，供 `ip6_pkt_too_big()`/转发判断使用。

注意：**netfilter conntrack 会为分片维护自己的 defrag 队列**（`nf_defrag_ipv6`），在 `PRE_ROUTING` 前把分片拼好再交给 conntrack/防火墙；这与协议栈交付层的 `ipv6_frag_rcv()` 重组是两条独立路径，排障时看 `cat /proc/net/nf_conntrack` 或 `conntrack -L` 的 `frag` 状态。

### ICMPv6 Errors and PMTU

ICMPv6 不只是差错协议，还承载 NDP、MLD，消息类型 1-127 为 Error，128-255 为 Informational：

- **Destination Unreachable（Type 1）**：Code 0 无路由、1 管理禁止、3 地址不可达、4 端口不可达；
- **Packet Too Big（Type 2）**：携带 MTU，用于路径 MTU 发现；`icmpv6_rcv()` 解析后调用 `__ip6_rt_update_pmtu()` 更新目的路由的 PMTU 例外，并可能唤醒等待的 socket；
- **Time Exceeded（Type 3）**：Code 0 Hop Limit 超时、1 重组超时；
- **Parameter Problem（Type 4）**：Code 0 头字段错、1 未知 next header、2 未知选项；
- **NDP（133-137）**：交给 `ndisc_rcv()`；
- **MLD（130/131/132/143）**：组播监听者发现，`igmp6`/`mld.c` 处理；节点加入组播组时发报告，路由器定期发 Query。

`ipv6_rcv_core()` 对目的地址组播但本机未加入、且不是 MLD 的包丢弃；本机交付的 ICMPv6 差错会尝试匹配触发它的原始 socket（`raw_v6` / `inet6_lookup`），再决定是否唤醒 `sk_error_queue`。

## Send Path

发送路径要比接收多一次「看 dst MTU」的判断：

```text
socket（TCP/UDP/raw）
  │  udp_v6_sendmsg / tcp_v6_sendmsg / rawv6_sendmsg
  ▼
ip6_make_skb() / ip6_xmit()
  │  填基础头：version/priority/flow_lbl、payload_len、hop_limit、saddr/daddr
  │  插入扩展头（如逐跳、路由、目的选项）
  ▼
ip6_output() → NF_INET_POST_ROUTING → __ip6_finish_output()
  │
  ├── GSO? → skb_gso_segment() 切段
  ├── 每段 len > dst_mtu? → ip6_fragment() 源端分片（插 Fragment 头）
  └── 长度合适 → ip6_finish_output2()
                          │
                          ▼
                   ndisc/neigh_output → dev_queue_xmit()
```

### Output and Source Fragmentation

`__ip6_finish_output()` 的逻辑顺序：

1. `skb->len > mtu` 且允许分片（`!skb->ignore_df`）时：

   - 先尝试 `skb_gso_segment()`（TSO/GSO 的包按 MSS 切，不用 IP 分片）；
   - 切完仍超 MTU 或无法 GSO，走 `ip6_fragment()`；
   - 分片时复制基础头，插入 `Fragment` 扩展头，按 8 字节对齐切分负载，最后一段 M=0，第一个分片 offset=0；
2. MTU 来自 `dst_mtu(dst)`：它可能是路由 MTU、设备 MTU、PMTU 例外三者取小（且不小于 1280）；
3. 若 `skb->len <= mtu`，直接 `ip6_finish_output2()`：查 `dst->neighbour`（触发 NS 解析），然后 `dev_queue_xmit()`；
4. IPsec 场景下，ESP 封装后的外层 IP 头由 XFRM 重写，MTU 计算要扣掉整个封装开销；内核在 `xfrm6` 路由查找时已把 `encap` 头长算入 `dst_mtu`。

`ip6_fragment()` 有两个容易忽略的点：

- **扩展头会被复制到每个分片**：规范要求每个分片都带自己的扩展头链（除 Fragment 外的逐跳/目的选项/路由头），只有 Fragment 头之后才是分片负载；因此扩展头很长时，实际可用 MSS 更小；
- **不切小包**：如果单个包大于 MTU 但 `IPV6_MIN_MTU` 也放不下（例如恶意超长），按 `ip6_fragment` 失败返回 `EMSGSIZE`；源端可以据此回错误。

### Forward and Packet Too Big

转发函数 `ip6_forward()` 在 `net/ipv6/ip6_output.c`，与 IPv4 的关键区别是**绝不调用分片**：

1. 检查 `forwarding`（`net.ipv6.conf.all.forwarding` 或接口 `force_forwarding`）、入接口 `iif`、`PACKET_HOST`、本地 socket 标记；
2. IPsec `xfrm6_policy_check(..., XFRM_POLICY_FWD)`；未禁用策略时不允许绕过；
3. `hop_limit <= 1` → 回 ICMPv6 Time Exceeded（Code 0）并丢包；
4. 源路由检查：`IP6SKB_ROUTERALERT`/Routing 头不允许时丢弃并回 Parameter Problem；
5. **同一接口进出且无 source route** → `ndisc_send_redirect()` 告知源端更好的下一跳（受 `send_redirects` 控制）；
6. 取转发 MTU：`ip6_dst_mtu_maybe_forward(dst, true)`，结果不小于 `IPV6_MIN_MTU`；
7. `ip6_pkt_too_big(skb, mtu)`：

   - 若 `skb->len <= mtu` 不处理；
   - 如果 `IP6CB(skb)->frag_max_size > mtu`（收到的是需要更小路径的分片），或 `ignore_df` 关闭且 GSO 校验也放不下，则判定超限；
   - 超限时 `icmpv6_send(skb, ICMPV6_PKT_TOOBIG, 0, mtu)`，记录 `IPSTATS_MIB_INTOOBIGERRORS`，以 `SKB_DROP_REASON_PKT_TOO_BIG` 丢包并返回 `-EMSGSIZE`；
8. 通过后：`skb_cow`、`skb_forward_csum`、`skb->hop_limit--`、更新 `IPSTATS_MIB_INHDRERRORS`/`OUTNOROUTES` 等统计，`NF_INET_FORWARD`，最后 `ip6_output` 发出。

**转发节点不重组**：如果收到的是分片，每个分片按自己的长度独立转发；只有到最终目的地的 `ipv6_frag_rcv()` 才重组。因此中间链路的 MTU 变小，分片本身也可能超 MTU，路由器对超大分片同样回 PTB。

### PMTU Discovery and Exceptions

IPv6 的 PMTU 发现（RFC 8201）是强制的：节点可以禁用分片（设置 DF 语义），依赖 PTB 学习路径 MTU。内核实现：

- 路由结果 `rt6_info` 的 `rt6i_flags`/`rt6i_idev` 算出 `dst_mtu`；初始取出口 `idev->cnf.mtu6`（默认 1280）与路由 `fib6_metrics` 的 MTU 小值；
- 收到 ICMPv6 Packet Too Big 后，`icmpv6_rcv()` 调 `ip6_rt_update_pmtu()` → `__ip6_rt_update_pmtu()`：小于 `IPV6_MIN_MTU`(1280) 的 MTU 直接忽略；若比当前 `dst_mtu` 小，则为该目的地址创建/更新一条**例外 `rt6_info`**（挂在下一跳的 `rt6_exception_bucket` 哈希中）；
- 后续同目的地址查找优先命中例外，`dst_mtu` 变小，TCP `tcp_v6_mtu_reduced()` 收到通知后会重算 MSS、重传超时包（`dst_negative_advice` 清掉旧的 `sk_dst_cache`）；
- **IPv6 的 PMTU 发现不是可选项**：源码明确不检查 `dst_metric_locked(RTAX_MTU)`，所以 `ip -6 route ... mtu lock` 不能阻止 PTB 继续降低 IPv6 的 dst MTU；例外的桶大小 `1 << 10`、每桶最大深度 5，过期后回到主路由 MTU；
- 管理员可以用 `ip -6 route change ... mtu ...` 改主路由 MTU，或用 `ip -6 route get` 看当前生效的 `mtu`；
- 如果 PTB 被防火墙丢弃，会出现 **PMTU 黑洞**：大包反复重传超时，小包能通。排查要抓 ICMPv6 Type 2 是否到达源端（`tcpdump -i any icmp6 and icmp6[0] == 2`），并确认中间防火墙允许 ICMPv6 差错（IPv6 的 PMTU 依赖它，不能像 IPv4 那样随意全禁 ICMP）。

## fib6

IPv6 的路由表与 IPv4 **完全独立**，对象在 `include/net/ip6_fib.h`：

```c
struct fib6_table {
	struct hlist_node	tb6_hlist;
	u32			tb6_id;          // 表 id（local=255, main=254）
	spinlock_t		tb6_lock;
	struct fib6_node	tb6_root;        // 前缀树根（内嵌）
	struct inet_peer_base	tb6_peers;
	unsigned int		flags;
	/* ... */
};

struct fib6_node {
	struct fib6_node	__rcu *parent;
	struct fib6_node	__rcu *left;
	struct fib6_node	__rcu *right;
	struct fib6_info	__rcu *leaf;      // 该节点上的路由条目链
	__u16			fn_bit;           // 位测试位置
	__u16			fn_flags;
	int			fn_sernum;
	/* ... */
};

struct fib6_info {
	struct fib6_table	*fib6_table;
	struct fib6_info	__rcu *fib6_next;   // 同一节点上的下一条路由
	struct fib6_node	__rcu *fib6_node;
	refcount_t		fib6_ref;
	struct dst_metrics	*fib6_metrics;      // MTU、cwnd 等（fib6_pmtu 是其别名）
	struct rt6key		fib6_dst;           // 目的前缀 + prefixlen
	struct rt6key		fib6_src;
	struct rt6key		fib6_prefsrc;
	u32			fib6_flags;         // RTF_*（LOCAL/GATEWAY/REJECT...）
	u32			fib6_metric;
	u8			fib6_protocol;
	u8			fib6_type;
	struct nexthop		*nh;                // 独立 nexthop 组（可为空）
	struct fib6_nh		fib6_nh[];          // 内联下一跳数组
	/* ... */
};

struct rt6_info {
	struct dst_entry	dst;
	struct fib6_info	__rcu *from;       // 来自哪条 fib6_info
	int			sernum;
	struct rt6key		rt6i_dst;
	struct rt6key		rt6i_src;
	struct in6_addr		rt6i_gateway;
	struct inet6_dev	*rt6i_idev;
	u32			rt6i_flags;
	unsigned short		rt6i_nfheader_len;
};
```

要点：

- **`fib6_table` 是 per-netns 的**（`net->ipv6.fib6_main_tbl`/`local_tbl`），不像 IPv4 早期的全局表；每张表有自己的 `tb6_root` 前缀树与锁；
- **查找**：`fib6_table_lookup()` 遍历 `fib6_node` 位测试树，找最长前缀；找到后由 `ip6_pol_route()` 做 `fib6_select_path()`（多路径/默认路由/首选源地址）、`rt6_select()` 选下一跳，并创建/复用 `rt6_info` 作为 dst；
- **结果对象 `rt6_info`** 内嵌 `struct dst_entry`，带 `rt6i_idev`、`rt6i_flags`、`rt6i_gateway`、`rt6i_src` 等，生命周期由 dst 引用计数管理；PMTU 存在 `fib6_metrics`/`dst` 的 metrics 中，不是 `rt6_info` 上的独立字段；
- **多路径**：`fib6_info` 可由多个 `fib6_nh` 组成（或指向 nexthop group），`fib6_multipath_hash()` 按五元组/flowlabel 选下一跳，sysctl `net.ipv6.fib_multipath_hash_policy` 与 `fib_multipath_hash_fields` 控制哈希字段；
- **路由类型**：`RTF_LOCAL` 本机收、`RTF_GATEWAY` 经网关、`RTF_REJECT` 拒绝（`RTN_UNREACHABLE`/`BLACKHOLE`/`PROHIBIT`）、`RTF_ADDRCONF` 由 SLAAC 生成、`RTF_DEFAULT` 默认路由；
- **PMTU 例外**不在 `fib6_table` 里改主表，而是挂在下一跳 `fib6_nh.rt6i_exception_bucket` 的 `rt6_exception` 哈希中，每个例外持有一份带新 MTU 的 `rt6_info`，按目的地址/出口索引；过期或裁剪后回到主路由 MTU。

用户态配置与排查命令对称于 IPv4：

```bash
ip -6 route show table all
ip -6 route add 2001:db8:2::/64 via 2001:db8:1::1 dev eth0
ip -6 route add default via fe80::1 dev eth0
ip -6 rule show
ip -6 route get 2001:db8:2::10
```

`ip -6 route show` 常见字段：`via` 网关、`dev` 出口、`metric`、`pref medium/high/low`（RA 路由优先级）、`proto ra/static/kernel`、`expires`（RA 路由过期时间）、`mtu`（PMTU 例外或配置值）。

## Observing IPv6 Issues

| 现象 | 优先看什么 | 常见根因 |
| :-- | :-- | :-- |
| 地址是 tentative 不启用 | `ip -6 addr show` 标志、DAD 计数 | 链路有重复地址；`accept_dad` 设置；MAC 冲突 |
| 有地址但无法上网 | `ip -6 route show`、`accept_ra`、`forwarding` | 没收到 RA；转发开启后 `accept_ra` 默认不再收 RA；默认路由被撤销 |
| 邻居 INCOMPLETE | `ip -6 neigh show`、抓 NS/NA | 对端未开 IPv6、防火墙挡 ICMPv6、SLAAC 前缀不 onlink |
| 小包通、大包卡住 | PMTU 例外、抓 ICMPv6 Type 2 | 防火墙丢 PTB；隧道 MTU 配置错误；路径 MTU 小于 1280 |
| 分片不通 | 抓 Fragment 头、conntrack defrag | 防火墙过滤分片；首片缺 L4 头被丢；中间设备拒绝分片 |
| SLAAC 地址不刷新 | RA 的 valid/preferred 生命周期、`rdisc6` | RA 过期；RA Guard/交换机阻断；`autoconf=0` |

必记命令：

```bash
ip -6 addr show
ip -6 route get 2001:db8::1
ip -6 neigh show
ip -6 rule show
sysctl net.ipv6.conf.all.forwarding net.ipv6.conf.all.accept_ra
tcpdump -ni eth0 'ip6 and (icmp6 or ip6[6] == 44)'
```

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [IPv4 路由：FIB、规则、PMTU](/docs/CS/OS/Linux/net/Route.md)
- [ICMP 与 ICMPv6 差错](/docs/CS/OS/Linux/net/ICMP.md)
- [邻居子系统：ARP/NDP](/docs/CS/OS/Linux/net/Neighbor.md)
- [netfilter 与 conntrack](/docs/CS/OS/Linux/net/netfilter.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [RFC 8200：Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200)
2. [RFC 4861：Neighbor Discovery for IP version 6 (NDP)](https://www.rfc-editor.org/rfc/rfc4861)
3. [RFC 4862：IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862)
4. [RFC 8201：Path MTU Discovery for IPv6](https://www.rfc-editor.org/rfc/rfc8201)
5. [Linux 内核文档：IPv6 Sysctl](https://docs.kernel.org/networking/ip-sysctl.html#ipv6)
6. [Linux v7.2.7 source：net/ipv6/ip6_input.c、ip6_output.c、route.c、exthdrs.c、reassembly.c、addrconf.c、ndisc.c、ip6_fib.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
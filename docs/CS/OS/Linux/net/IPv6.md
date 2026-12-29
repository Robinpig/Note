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


## Extension Header Traversal in Depth

前文从 `ip6_protocol_deliver_rcu()` 看过本机逐个头 resubmit 的流程；另一个同等重要的入口是 **`ipv6_skip_exthdr()`**。ICMPv6 差错回填、netfilter、隧道封装、XFRM 策略匹配都需要在不知道完整处理上下文时“快速跳过扩展头找到上层协议”，它的实现与边界如下：

```c
// net/ipv6/exthdrs_core.c
int ipv6_skip_exthdr(const struct sk_buff *skb, int start, u8 *nexthdrp,
		     __be16 *frag_offp)
{
	u8 nexthdr = *nexthdrp;
	int exthdr_cnt = 0;

	*frag_offp = 0;

	while (ipv6_ext_hdr(nexthdr)) {
		struct ipv6_opt_hdr _hdr, *hp;
		int hdrlen;

		if (nexthdr == NEXTHDR_NONE)
			return -1;
		if (unlikely(exthdr_cnt++ >= IP6_MAX_EXT_HDRS_CNT))
			return -1;
		hp = skb_header_pointer(skb, start, sizeof(_hdr), &_hdr);
		if (!hp)
			return -1;
		if (nexthdr == NEXTHDR_FRAGMENT) {
			__be16 _frag_off, *fp;
			fp = skb_header_pointer(skb,
						start+offsetof(struct frag_hdr,
							       frag_off),
						sizeof(_frag_off),
						&_frag_off);
			if (!fp)
				return -1;

			*frag_offp = *fp;
			if (ntohs(*frag_offp) & ~0x7)
				break;
			hdrlen = 8;
		} else if (nexthdr == NEXTHDR_AUTH)
			hdrlen = ipv6_authlen(hp);
		else
			hdrlen = ipv6_optlen(hp);

		nexthdr = hp->nexthdr;
		start += hdrlen;
	}

	*nexthdrp = nexthdr;
	return start;
}
```

读这段注释与代码要抓住五个协议要点：

1. **Fragment 头是分水岭**：第一个 Fragment 头（offset=0）按 8 字节跳过；**非首片**（`frag_off & ~0x7` 非 0）立刻 `break`，不再假设后续有完整 L4 头——因为非首片从中间切开，上层头在第一个分片里，后面的分片不应被解析为传输层。这也解释了 `icmpv6_notify()` 为什么只能对包含完整 L4 头的包找到 `err_handler`；
2. **`NEXTHDR_NONE`（59）直接返回 -1**：No Next Header 表示没有后续头且没有 payload，`icmpv6_notify()` 视为 `IPV6_BAD_EXTHDR`；但正常本机交付路径中 59 是合法终止，不应因此发 ICMP；
3. **AH 长度特殊**：`ipv6_authlen()` 按 4 字节单位、包含 2 个 32-bit 保留字段计算，不能用 `ipv6_optlen()` 的 8 字节单位；ESP（50）被视为不可继续解析的最终协议，跳过循环后交给 XFRM；
4. **最多 12 个扩展头**（`IP6_MAX_EXT_HDRS_CNT`）：超出立即返回 -1，调用方计 `IP6_BAD_EXTHDR` 并丢包；这修补了早期恶意链式扩展头导致的 CPU 循环；每个 hop-by-hop/dest opts 内部 TLV 数量也有限制，不是无限 TLV；
5. **`skb_header_pointer()` 允许截断**：若扩展头跨越 skb 线性区，会拷贝到栈上 `_hdr`；如果连固定头都不够，返回 NULL，调用方必须当成 malformed 处理，不能假设 `skb->data` 连续。

**TLV 选项处理**在 `ip6_parse_tlv()`（Hop-by-Hop 与 Destination Options 共用）。它先校验 `hdrlen` 与 `PAD1`/`PADN` 长度（`padlen > 7` 直接坏包），然后按选项类型分发：

```c
// net/ipv6/exthdrs.c
		} else {
			tlv_count++;
			if (tlv_count > max_count)
				goto bad;

			if (hopbyhop) {
				switch (nh[off]) {
				case IPV6_TLV_ROUTERALERT:
					if (!ipv6_hop_ra(skb, off))
						return false;
					break;
				case IPV6_TLV_IOAM:
					if (!ipv6_hop_ioam(skb, off))
						return false;
					break;
				case IPV6_TLV_JUMBO:
					if (!ipv6_hop_jumbo(skb, off))
						return false;
					break;
				case IPV6_TLV_CALIPSO:
					if (!ipv6_hop_calipso(skb, off))
						return false;
					break;
				default:
					if (!ip6_tlvopt_unknown(skb, off,
								disallow_unknowns))
						return false;
					break;
				}
			} else {
				switch (nh[off]) {
#if IS_ENABLED(CONFIG_IPV6_MIP6)
				case IPV6_TLV_HAO:
					if (!ipv6_dest_hao(skb, off))
						return false;
					break;
#endif
				default:
					if (!ip6_tlvopt_unknown(skb, off,
								disallow_unknowns))
						return false;
					break;
				}
			}
			padlen = 0;
```

未知选项的处置由选项前两位 `act` 决定，`ip6_tlvopt_unknown()` 的映射与 RFC 8200 完全对应：

| 选项类型高 2 位 | Linux 动作 | 结果 |
| --- | --- | --- |
| `00` | 跳过继续 | `return true`，不报错 |
| `01` | 丢弃本包 | 静默丢弃，计 `UNHANDLED_PROTO` |
| `10` | 丢弃并回 ICMPv6 Parameter Problem code 2 | 即使目的地址是组播也回 |
| `11` | 非组播时回 Parameter Problem code 2 再丢；组播静默丢 | 防止组播放大 |

还有两个易忽略点：

- **Hop-by-Hop 只能出现在 IPv6 头之后第一个扩展头**；出现在其他位置按非法处理，代码中由 `ip6_parse_tlv()` 的 `hopbyhop` 参数与调用位置保证，不是 loop 里任意识别；
- **`IPV6_TLV_JUMBO` 只在 payload_len==0 的 jumbogram 场景合法**，且必须配合 MTU ≥ 65535 的链路；普通包伪造 Jumbo 选项会被拒绝；`Router Alert`（MLD、RSVP、IOAM 等）由 `ipv6_hop_ra()` 设置控制块标志，协议处理据此走慢路径；
- **Destination Options 在转发路径与本机交付分别处理**：中间路由若没有 `IPV6_TLV` 匹配则跳过，最终目的节点才真正解释；Segment Routing（SRv6）的 Routing Header type 4 由 `seg6_*` 处理，`ipv6_rthdr_rcv()` 会校验 `segments_left` 与目的地址是否匹配，防源路由绕过 uRPF。

## Fragment Header and Reassembly Internals

IPv6 源端分片由 `ip6_fragment()` 完成，中间路由器 **不**分片，超 MTU 一律回 ICMPv6 Packet Too Big；目的端重组入口 `ipv6_frag_rcv()` 注册为 `IPPROTO_FRAGMENT` 的 `inet6_protocol` handler：

```c
// net/ipv6/reassembly.c
static int ipv6_frag_rcv(struct sk_buff *skb)
{
	const struct ipv6hdr *hdr = ipv6_hdr(skb);
	struct net *net = skb_dst_dev_net(skb);
	struct inet6_dev *idev;
	struct frag_hdr *fhdr;
	struct frag_queue *fq;
	u8 nexthdr;
	int iif;

	idev = skb->dev ? __in6_dev_stats_get(skb->dev, skb) : NULL;

	if (IP6CB(skb)->flags & IP6SKB_FRAGMENTED)
		goto fail_hdr;

	__IP6_INC_STATS(net, idev, IPSTATS_MIB_REASMREQDS);

	/* Jumbo payload inhibits frag. header */
	if (hdr->payload_len == 0)
		goto fail_hdr;

	if (!pskb_may_pull(skb, (skb_transport_offset(skb) +
				 sizeof(struct frag_hdr))))
		goto fail_hdr;

	hdr = ipv6_hdr(skb);
	fhdr = (struct frag_hdr *)skb_transport_header(skb);

	if (!(fhdr->frag_off & htons(IP6_OFFSET | IP6_MF))) {
		/* It is not a fragmented frame */
		skb->transport_header += sizeof(struct frag_hdr);
		__IP6_INC_STATS(net, idev, IPSTATS_MIB_REASMOKS);

		IP6CB(skb)->nhoff = (u8 *)fhdr - skb_network_header(skb);
		IP6CB(skb)->flags |= IP6SKB_FRAGMENTED;
		IP6CB(skb)->frag_max_size = ntohs(hdr->payload_len) +
					    sizeof(struct ipv6hdr);
		return 1;
	}

	/* RFC 8200, Section 4.5 Fragment Header:
	 * If the first fragment does not include all headers through an
	 * Upper-Layer header, then that fragment should be discarded and
	 * an ICMP Parameter Problem, Code 3, message should be sent to
	 * the source of the fragment, with the Pointer field set to zero.
	 */
	nexthdr = hdr->nexthdr;
	if (ipv6frag_thdr_truncated(skb, skb_network_offset(skb) + sizeof(struct ipv6hdr), &nexthdr)) {
		__IP6_INC_STATS(net, idev, IPSTATS_MIB_INHDRERRORS);
		icmpv6_param_prob(skb, ICMPV6_HDR_INCOMP, 0);
		return -1;
	}

	iif = skb->dev ? skb->dev->ifindex : 0;
	rcu_read_lock();
	fq = fq_find(net, fhdr->identification, hdr, iif);
	if (fq) {
		u32 prob_offset = 0;
		int ret, refs = 0;

		spin_lock(&fq->q.lock);

		fq->iif = iif;
		ret = ip6_frag_queue(net, fq, skb, fhdr, IP6CB(skb)->nhoff,
				     &prob_offset, &refs, idev);

		spin_unlock(&fq->q.lock);
		rcu_read_unlock();
		inet_frag_putn(&fq->q, refs);
		if (prob_offset) {
			__IP6_INC_STATS(net, idev, IPSTATS_MIB_INHDRERRORS);
			/* icmpv6_param_prob() calls kfree_skb(skb) */
			icmpv6_param_prob(skb, ICMPV6_HDR_FIELD, prob_offset);
		}
		return ret;
```

逐段读，重点是：

- **重复 Fragment 头直接拒绝**：`IP6SKB_FRAGMENTED` 已置位说明前面已经处理过 Fragment 头（扩展头链里不允许多个 Fragment 头），`fail_hdr` 计 `InHdrErrors` 并回 Parameter Problem；IPv6 头 `payload_len==0`（Jumbo payload）也不允许 Fragment 头，同样拒绝；
- **Atomic Fragment（M=0 且 offset=0）快路径**：只有一个 Fragment 头、没有实际分片时，内核只把 `transport_header` 推进 8 字节并标记 `IP6SKB_FRAGMENTED`，**不创建重组队列**；但注意它仍走 `ipv6_frag_rcv()` 的慢路径解析扩展头，攻击者可用大量 atomic fragments 消耗 CPU/CVE-2018-5391（FragmentSmack），所以加固时可在边界按策略丢弃带 Fragment 头但 M=0 且 offset=0 的 atomic fragment，同时依赖已修复的 `rhashtable` 与 per-netns 限制；
- **首片必须包含完整上层头**：`ipv6frag_thdr_truncated()` 检查第一个分片能否解析到 L4 头；不能则按 RFC 8200 回 Parameter Problem code 3（`ICMPV6_HDR_INCOMP`），否则目的端永远无法把后续分片交给正确协议；
- **重组键**：`fq_find(net, id, hdr, iif)`，实际键包含源/目的地址、Identification（32 位）、接口索引（以及 netns 隔离），不包含 Flow Label；`struct frag_queue` 的字段很短：`inet_frag_queue q`、`iif`、`nhoffset`、`ecn`，其中 `nhoffset` 记录 Fragment 头位置，重装完成时据此删除头；
- **重叠分片按 RFC 5722 丢弃整包**：`ip6_frag_queue()` 调用 `inet_frag_queue_insert()` 检测重叠/冲突；若发现重叠会 kill queue 并回 Parameter Problem（`prob_offset` 非 0），而不是像 IPv4 旧实现那样覆盖；这防住了 Teardrop/分片重叠绕过防火墙；
- **资源与超时**：IPv6 分片重组使用 per-netns `fqdir`，默认 `ip6frag_high_thresh=4MB`、`low_thresh=3MB`、`timeout=60s`（`IPV6_FRAG_TIMEOUT`）；超过 high 水位启动淘汰，内存压力时按 LRU 杀队列，并发分片洪泛会触发 `ReasmFails/ReasmTimeout`；`frag_max_size` 记录最大分片对应的原始包长，供 PMTU 使用；
- **重组后的处理**：`ip6_frag_reasm()` 把 Fragment 头从链中删除（`memmove` 调整 head/network header），恢复 `payload_len`、ECN 合并、设置 `IP6SKB_FRAGMENTED`，再返回 `1` 让本机交付路径继续解析内层扩展头/L4；`IPSTATS_MIB_REASMOKS` 增长，但 **IPv6 重组不会重新计算 L4 校验和**——重组前每片已检查 L4 校验和（或延迟检查），应用层无需感知分片；
- **conntrack 与分片**：netfilter 的 `nf_defrag_ipv6` 在 prerouting 先做一次重组（独立于 IP 层 `reassembly.c`），否则 conntrack 只能看到首片，后续分片被当成新包丢弃；`/proc/net/snmp6` 的 `Ip6ReasmReqds/ReasmOKs/ReasmFails/ReasmTimeout/ReasmOverlaps` 要看的是 **IP 层**统计，netfilter 重组另有 `nf_defrag_*` 统计。

排障场景：

```bash
# 1) 分片是否被防火墙丢弃：看 IP 层重组统计与 conntrack 的 frag 计数
nstat -az Ip6ReasmReqds Ip6ReasmOKs Ip6ReasmFails Ip6ReasmTimeout Ip6ReasmOverlaps
sysctl net.ipv6.ip6frag_time net.ipv6.ip6frag_high_thresh net.ipv6.ip6frag_low_thresh
# 2) 抓包确认 Fragment 头（next header=44, offset/M 组合）
tcpdump -ni eth0 'ip6[6] == 44' -vv
# 3) 如果中间防火墙只放首片，需要启用 defrag 或放行非首片
```

## Multicast and MLD

IPv6 组播没有广播地址，所有组播地址都在 `ff00::/8`，第二个字节的低 4 位定义 scope：`ff01::` node-local、`ff02::` link-local、`ff05::` site-local、`ff08::` org-local、`ff0e::` global。主机加入组播分两步：socket 层记录成员的 filter 模式，设备层把地址加入 `inet6_dev->mc_list` 并触发 MLD 报告。

```c
// include/net/if_inet6.h
struct ifmcaddr6 {
	struct in6_addr		mca_addr;
	struct inet6_dev	*idev;
	struct ifmcaddr6	__rcu *next;
	struct ip6_sf_list	__rcu *mca_sources;
	struct ip6_sf_list	__rcu *mca_tomb;
	unsigned int		mca_sfmode;
	unsigned char		mca_crcount;
	unsigned long		mca_sfcount[2];
	struct delayed_work	mca_work;
	unsigned int		mca_flags;
	int			mca_users;
	refcount_t		mca_refcnt;
	unsigned long		mca_cstamp;
	unsigned long		mca_tstamp;
	struct rcu_head		rcu;
};
```

字段含义：`mca_users` 是设备层引用计数（多个 socket/被代理的成员共享同一个 `ifmcaddr6`）；`mca_sfmode` 是 `MCAST_INCLUDE`/`MCAST_EXCLUDE`，与 `mca_sources`（源列表）、`mca_tomb`（待删源）一起构成 **MLDv2 源过滤状态**；`mca_crcount` 是 MLDv1 兼容模式下的报告重试计数；`mca_work` 是延迟发送 report/done 的工作项，避免同组多 socket 立刻发大量报告；`mca_flags` 包含 `MAF_TIMER_RUNNING`/`MAF_LOADED` 等状态。

socket 层加入组播的入口 `__ipv6_sock_mc_join()`：

```c
// net/ipv6/mcast.c
	dev = ip6_mc_find_dev(net, addr, ifindex);
	if (!dev) {
		sock_kfree_s(sk, mc_lst, sizeof(*mc_lst));
		return -ENODEV;
	}

	mc_lst->ifindex = dev->ifindex;
	mc_lst->sfmode = mode;
	RCU_INIT_POINTER(mc_lst->sflist, NULL);

	/* now add/increase the group membership on the device */
	err = __ipv6_dev_mc_inc(dev, addr, mode);

	dev_put(dev);

	if (err) {
		sock_kfree_s(sk, mc_lst, sizeof(*mc_lst));
		return err;
	}

	rcu_assign_pointer(mc_lst->next,
			   sock_dereference(np->ipv6_mc_list, sk));
	rcu_assign_pointer(np->ipv6_mc_list, mc_lst);
```

关键机制：

- **`ip6_mc_find_dev()` 选设备**：`ifindex=0` 时按路由/scope 选默认出口，link-local 组播（`ff02::`）必须指定接口，否则 `ENODEV`；`IPV6_MULTICAST_IF`/`IPV6_MULTICAST_LOOP`/`IPV6_MULTICAST_HOPS` 控制 socket 的发送出口、回环与 TTL；
- **过滤模式**：`IPV6_JOIN_GROUP` 等价 `MCAST_EXCLUDE`（接收除源列表外的所有源）；`IPV6_ADD_MEMBERSHIP` 可传 `ipv6_mreq` 的 `ipv6mr_interface`；`MCAST_JOIN_SOURCE_GROUP` 是 `MCAST_INCLUDE`（只收指定源）；MLDv2 的 `TO_IN`/`TO_EX`/`ALLOW`/`BLOCK`/`CHANGE_TO_EXCLUDE` 状态由 `mca_sfmode` + `mca_sources` 表示，`igmp6_event_report()` 处理收到的 MLDv2 Report，`igmp6_event_query()` 处理 Query（通用查询/组特定查询/源特定查询）；
- **MLD 报文类型**：MLDv1 使用 ICMPv6 type 130/131/132（Query/Report/Done），MLDv2 使用 type 143（Report，携带多条 group record），LLMNR/ND 的 `MCAST_JOIN` 由 `ipv6_dev_mc_inc()` → `mld_send_report()` 触发；`mld_ifc_start_timer()`/`igmp6_timer` 定期发 report，`mca_work` 在 join 后延迟发送，避免立刻风暴；
- **IPv6 组播路由**：`ff00::/8` 默认不是由 unicast FIB 直接转发，转发需开启 `net.ipv6.conf.all.mc_forwarding=1` 并配 `ip -6 route add ff00::/8 dev eth0` 并用用户态组播路由守护进程（如 pim6sd/frr，内核侧重 MLD proxy/转发开关）；`ip -6 maddr show` 看设备成员关系，`ip -6 maddr show dev eth0`；`ip -6 route show table local | grep ff` 看 local 组播路由；
- **接收过滤**：`ip6_mc_input()` 对目的地址是组播的包先做 `ipv6_chk_mcast_addr()`（设备是否加入/是否 all-nodes `ff02::1`）与 `ipv6_mc_may_pull()` 检查，未加入则丢弃；`IPV6_MULTICAST_ALL` 关闭后 socket 只能收到自己加入的组，避免共享主机上“串组”；
- **观测与坑**：`/proc/net/igmp6`（IPv6 MLD 状态）、`ip -6 maddr show`、`ip -6 neigh show` 看 `ff02::1:ff..` solicited-node 组播邻居；`nstat -az Ip6InMcastPkts Ip6OutMcastPkts`；容器里 `lo` 通常没有 `MULTICAST` 标志，绑定 `ff02::` 必须用 `eth0` 或 `veth`；`ping -6 -I eth0 ff02::1` 可测链路本地组播，但回包过滤取决于 `icmpv6_echo_ignore_all` 与组播成员。

## Router Advertisement and Address Autoconfiguration

RA 处理是 `ndisc_router_discovery()`，它决定了 SLAAC 地址、默认路由、MTU、RDNSS/DNSSL 与 M/O 标志。入口先校验源地址必须 link-local：

```c
// net/ipv6/ndisc.c
	if (!(ipv6_addr_type(&ipv6_hdr(skb)->saddr) & IPV6_ADDR_LINKLOCAL)) {
		net_dbg_ratelimited("RA: source address is not link-local\n");
		return reason;
	}
	if (optlen < 0)
		return SKB_DROP_REASON_PKT_TOO_SMALL;

#ifdef CONFIG_IPV6_NDISC_NODETYPE
	if (skb->ndisc_nodetype == NDISC_NODETYPE_HOST) {
		net_dbg_ratelimited("RA: from host or unauthorized router\n");
		return reason;
	}
#endif

	in6_dev = __in6_dev_get(skb->dev);
	if (!in6_dev) {
		net_err_ratelimited("RA: can't find inet6 device for %s\n", skb->dev->name);
		return reason;
	}

	if (!ndisc_parse_options(skb->dev, opt, optlen, &ndopts))
		return SKB_DROP_REASON_IPV6_NDISC_BAD_OPTIONS;

	if (!ipv6_accept_ra(in6_dev)) {
		net_dbg_ratelimited("RA: %s, did not accept ra for dev: %s\n", __func__,
				    skb->dev->name);
		goto skip_linkparms;
	}
```

接着处理 M/O 标志（Managed/Other config）与默认路由：

```c
// net/ipv6/ndisc.c
	old_if_flags = in6_dev->if_flags;
	in6_dev->if_flags = (in6_dev->if_flags & ~(IF_RA_MANAGED |
				IF_RA_OTHERCONF)) |
				(ra_msg->icmph.icmp6_addrconf_managed ?
					IF_RA_MANAGED : 0) |
				(ra_msg->icmph.icmp6_addrconf_other ?
					IF_RA_OTHERCONF : 0);

	if (old_if_flags != in6_dev->if_flags)
		send_ifinfo_notify = true;

	if (!READ_ONCE(in6_dev->cnf.accept_ra_defrtr)) {
		net_dbg_ratelimited("RA: %s, defrtr is false for dev: %s\n", __func__,
				    skb->dev->name);
		goto skip_defrtr;
	}

	lifetime = ntohs(ra_msg->icmph.icmp6_rt_lifetime);
	if (lifetime != 0 &&
	    lifetime < READ_ONCE(in6_dev->cnf.accept_ra_min_lft)) {
		net_dbg_ratelimited("RA: router lifetime (%ds) is too short: %s\n",
				    lifetime, skb->dev->name);
		goto skip_defrtr;
	}

	/* Do not accept RA with source-addr found on local machine unless
	 * accept_ra_from_local is set to true.
	 */
	net = dev_net(in6_dev->dev);
	if (!READ_ONCE(in6_dev->cnf.accept_ra_from_local) &&
	    ipv6_chk_addr(net, &ipv6_hdr(skb)->saddr, in6_dev->dev, 0)) {
		net_dbg_ratelimited("RA from local address detected on dev: %s: default router ignored\n",
				    skb->dev->name);
		goto skip_defrtr;
	}

#ifdef CONFIG_IPV6_ROUTER_PREF
	pref = ra_msg->icmph.icmp6_router_pref;
	/* 10b is handled as if it were 00b (medium) */
	if (pref == ICMPV6_ROUTER_PREF_INVALID ||
	    !READ_ONCE(in6_dev->cnf.accept_ra_rtr_pref))
		pref = ICMPV6_ROUTER_PREF_MEDIUM;
#endif
	/* routes added from RAs do not use nexthop objects */
	rt = rt6_get_dflt_router(net, &ipv6_hdr(skb)->saddr, skb->dev);
	if (rt) {
		neigh = ip6_neigh_lookup(&rt->fib6_nh->fib_nh_gw6,
					 rt->fib6_nh->fib_nh_dev, NULL,
					  &ipv6_hdr(skb)->saddr);
		if (!neigh) {
			net_err_ratelimited("RA: %s got default router without neighbour\n",
					    __func__);
			fib6_info_release(rt);
			return reason;
		}
	}
```

RA 选项与行为：

| RA 选项 | 内核处理 | 关键 sysctl |
| --- | --- | --- |
| Source Link-Layer Address（SLLA） | 更新邻居表，填充路由器 MAC | `ndisc` 邻居表 |
| MTU（option 5） | `accept_ra_mtu` 且值不低于 1280 才更新设备 MTU；小于 1280 忽略 | `accept_ra_mtu`、`mtu6` |
| Prefix Information（PIO，option 3） | `addrconf_prefix_rcv()` 生成 SLAAC 地址/前缀路由；A 标志自动配置、L 标志 onlink、valid/preferred 生命周期 | `autoconf`、`accept_ra_pinfo`、`accept_ra_rt_info_min_plen` |
| Route Information（RIO，option 24） | 添加/更新特定前缀路由（需 `accept_ra_rt_info_*` 允许的长度/长度范围），优先级用 `RA_PREF` | `accept_ra_rt_table`、`accept_ra_rt_info_min_plen`/`max_plen` |
| RDNSS（option 25）/ DNSSL（option 31） | 通知用户态 `ndisc` 事件，内核不直接写 `/etc/resolv.conf`；`ndisc_ra_useropt` 通过 `RTNLGRP_ND_USEROPT` 广播 | `ndisc` 接 `nduseropt` |
| Router Lifetime | 0 撤销默认路由，否则按秒设 `fib6_set_expires(rt, jiffies + HZ*lifetime)` 并挂 GC 列表 | `accept_ra_defrtr`、`accept_ra_min_lft`、`ra_defrtr_metric` |
| Router Preference | `ICMPV6_ROUTER_PREF_*`（high/medium/low）映射到路由 metric/pref；非法值按 medium | `accept_ra_rtr_pref` |
| Hop Limit | 非 0 且 ≥ `accept_ra_min_hop_limit` 时更新 `in6_dev->cnf.hop_limit` | `accept_ra_min_hop_limit` |

`addrconf_prefix_rcv()` 的 SLAAC 流程与 RA 解耦：解析 PIO，检查前缀长度（通常 /64）、valid/preferred lifetime（0 表示撤销），生成 EUI-64 或 stable-privacy IID（`addr_gen_mode`），分配 `inet6_ifaddr` 进 tentative 状态，执行 DAD（`dad_transmits` 次 NS，`retrans_time_ms` 间隔），DAD 成功后才从 tentative 转 preferred；preferred 到期转 deprecated（不再用于新连接但已有连接可继续），valid 到期删除。如果 RA 带 `M=1` 且 `accept_ra` 的路径没有 DHCPv6，主机可能只有链路本地地址——该场景要看 `rdisc6`/`systemd-networkd` 是否在跑 DHCPv6 客户端，别只怀疑内核。

`accept_ra` 的取值最容易踩坑：

- `0`：完全不接受 RA（除 loopback 有特殊处理），没有默认路由，除非静态/其他机制配置；
- `1`：默认，仅当 `forwarding=0` 时接受 RA；**开启 IPv6 转发的节点 `accept_ra=1` 不生效**，必须显式 `net.ipv6.conf.eth0.accept_ra=2` 才接受 RA；`accept_ra=2` 仍受 `autoconf`、`accept_ra_pinfo`、`accept_ra_defrtr` 约束，路由器上常配合 `autoconf=0` 只学习路由；
- `2`：无论 `forwarding` 都接受 RA，常用于路由器/容器节点要跑 DHCPv6-PD 或从上游学习默认路由。

排查清单：

```bash
# 1) 看 RA 是否到达及内容
rdisc6 -1 eth0
tcpdump -ni eth0 'icmp6 and ip6[40] == 134' -vv
# 2) 看内核是否接受（非 link-local 源/accept_ra=0/forwarding=1 都会被跳）
sysctl net.ipv6.conf.eth0.accept_ra net.ipv6.conf.eth0.forwarding \
       net.ipv6.conf.eth0.autoconf net.ipv6.conf.eth0.accept_ra_defrtr
ip -6 route show default
ip -6 addr show dev eth0
# 3) 看是否被 RA Guard 或 rp_filter 阻断；看邻居是否有 router 标志
ip -6 neigh show dev eth0 | grep router
# 4) 看路由过期：RA 默认路由带 expires，lifetime 到期会删
ip -6 route show default
```

一个常见线上案例：容器节点开了 `net.ipv6.conf.all.forwarding=1` 做 router，`accept_ra` 仍是默认 1，结果 `eth0` 一直只有 link-local，`ping6 2001:4860:4860::8888` 报网络不可达。根因不是 RA 没来（`rdisc6` 能看到前缀），而是 `ipv6_accept_ra()` 在 forwarding=1 且 `accept_ra==1` 时直接返回 false，走 `skip_linkparms` 跳过默认路由和 SLAAC。解决：仅在需要接受上游 RA 的接口上设 `accept_ra=2`，或在保持 forwarding 的前提下改用静态默认路由/DHCPv6-PD 下发。

## fib6 Lookup, Multipath and Tunnels

前文列了 `fib6_table`/`fib6_node`/`fib6_info` 对象，这里补齐**输出路由与多路径选择**：

```c
// net/ipv6/route.c
static struct dst_entry *ip6_route_output_flags_noref(struct net *net,
						      const struct sock *sk,
						      struct flowi6 *fl6,
						      int flags)
{
	bool any_src;

	if (ipv6_addr_type(&fl6->daddr) &
	    (IPV6_ADDR_MULTICAST | IPV6_ADDR_LINKLOCAL)) {
		struct dst_entry *dst;

		/* This function does not take refcnt on the dst */
		dst = l3mdev_link_scope_lookup(net, fl6);
		if (dst)
			return dst;
	}

	fl6->flowi6_iif = LOOPBACK_IFINDEX;

	flags |= RT6_LOOKUP_F_DST_NOREF;
	any_src = ipv6_addr_any(&fl6->saddr);
	if ((sk && sk->sk_bound_dev_if) || rt6_need_strict(&fl6->daddr) ||
	    (fl6->flowi6_oif && any_src))
		flags |= RT6_LOOKUP_F_IFACE;

	if (!any_src)
		flags |= RT6_LOOKUP_F_HAS_SADDR;
	else if (sk)
		flags |= rt6_srcprefs2flags(READ_ONCE(inet6_sk(sk)->srcprefs));

	return fib6_rule_lookup(net, fl6, NULL, flags, ip6_pol_route_output);
}
```

顺序：**先处理 link-local/组播的 VRF/l3mdev 查表**；设置 `flowi6_iif=LOOPBACK_IFINDEX`（输出查找的入接口虚拟成 lo）；按 `sk_bound_dev_if`、link-local 目的或指定 oif 且有源地址设置 `RT6_LOOKUP_F_IFACE`；有源地址置 `RT6_LOOKUP_F_HAS_SADDR`，否则按 socket 的 `srcprefs`（地址选择偏好）设置 flags；最后 `fib6_rule_lookup()` 遍历 `ip6_fib_rules`（默认 local table 255、main table 254，规则优先级 local=0、main=32766 等），命中后回调 `ip6_pol_route_output()`，其内部 `fib6_table_lookup()` 最长前缀匹配、`fib6_select_path()` 选下一跳。

多路径的核心：

```c
// net/ipv6/route.c
void fib6_select_path(const struct net *net, struct fib6_result *res,
		      struct flowi6 *fl6, int oif, bool have_oif_match,
		      const struct sk_buff *skb, int strict)
{
	struct fib6_info *first, *match = res->f6i;
	struct fib6_info *sibling;
	int hash;

	if (!match->nh && (!match->fib6_nsiblings || have_oif_match))
		goto out;

	if (match->nh && have_oif_match && res->nh)
		return;

	if (skb)
		IP6CB(skb)->flags |= IP6SKB_MULTIPATH;

	/* We might have already computed the hash for ICMPv6 errors. In such
	 * case it will always be non-zero. Otherwise now is the time to do it.
	 */
	if (!fl6->mp_hash &&
	    (!match->nh || nexthop_is_multipath(match->nh)))
		fl6->mp_hash = rt6_multipath_hash(net, fl6, skb, NULL);

	if (unlikely(match->nh)) {
		nexthop_path_fib6_result(res, fl6->mp_hash);
		return;
	}

	first = rt6_multipath_first_sibling_rcu(match);
	if (!first)
		goto out;

	hash = fl6->mp_hash;
	if (hash <= atomic_read(&first->fib6_nh->fib_nh_upper_bound)) {
		if (rt6_score_route(first->fib6_nh, first->fib6_flags, oif,
				    strict) >= 0)
			match = first;
		goto out;
	}

	list_for_each_entry_rcu(sibling, &first->fib6_siblings,
				fib6_siblings) {
		const struct fib6_nh *nh = sibling->fib6_nh;
		int nh_upper_bound;

		if (!READ_ONCE(first->fib6_nsiblings))
			break;

		nh_upper_bound = atomic_read(&nh->fib_nh_upper_bound);
		if (hash > nh_upper_bound)
			continue;
		if (rt6_score_route(sibling->fib6_nh, sibling->fib6_flags, oif, strict) < 0)
			break;
		match = sibling;
		break;
	}

out:
	res->f6i = match;
	res->nh = match->fib6_nh;
}
```

要点：

- **`nh` 与 `fib6_nsiblings` 两条路径**：现代 `ip -6 route add ... nexthop group` 用独立的 `struct nexthop`（`match->nh`）；老式 `ip -6 route add ... nexthop via ... nexthop via ...` 把多个下一跳作为 sibling `fib6_info` 挂在 `fib6_siblings` 链表；两者都由同一个 hash 选择；
- **hash 是流哈希**：`rt6_multipath_hash()` 按 `net.ipv6.fib_multipath_hash_policy`（默认 L3，可加 L4 端口）与 `fib_multipath_hash_fields` 计算，结果 `fl6->mp_hash` 存在 flowi 与 skb 控制块中；同一流稳定走同一路径，ICMPv6 差错回查时复用 `mp_hash` 保证重算路径一致；
- **`fib_nh_upper_bound`**：每条 nexthop 的 `fib_nh_upper_bound` 是按 `nh_weight` 累加后缩放到 `0..(2^31-1)` 的累积上界（`rt6_upper_bound_set()` 用 `DIV_ROUND_CLOSEST_ULL(weight << 31, total)`）；`hash <= upper_bound` 选第一条，否则按 sibling 顺序落入对应区间，不是简单取模；
- **`rt6_score_route()` 过滤 `RTNH_F_DEAD`/`RTNH_F_LINKDOWN` 与 oif 约束**；若选中的下一跳不可用，会在循环中尝试下一个，不会因为一条路径失效把整条路由黑洞（但 `strict` 模式下若不满足 `oif` 直接失败）；
- **`IP6SKB_MULTIPATH`** 标志会被 ICMPv6 差错处理、netfilter conntrack 使用，保证 ICMP 回包能定位到正确的下一跳 MTU；排查 ECMP 哈希不均时看 `ip -6 route show` 的 `nexthop` 权重、`tcpdump` 源/目的端口分布，以及 `nstat -az Ip6OutNoRoutes`。

IPv6 隧道（`ip6_tunnel`/`ip6_gre`/`sit`）的发送核心 `ip6_tnl_xmit()` 展示了封装前必须检查的东西：

```c
// net/ipv6/ip6_tunnel.c
int ip6_tnl_xmit(struct sk_buff *skb, struct net_device *dev, __u8 dsfield,
		 struct flowi6 *fl6, int encap_limit, __u32 *pmtu,
		 __u8 proto)
{
	struct ip6_tnl *t = netdev_priv(dev);
	struct net *net = t->net;
	struct ipv6hdr *ipv6h;
	struct ipv6_tel_txoption opt;
	struct dst_entry *dst = NULL, *ndst = NULL;
	struct net_device *tdev;
	int err_count, mtu;
	unsigned int eth_hlen = t->dev->type == ARPHRD_ETHER ? ETH_HLEN : 0;
	unsigned int psh_hlen = sizeof(struct ipv6hdr) + t->encap_hlen;
	unsigned int max_headroom = psh_hlen;
	__be16 payload_protocol;
	bool use_cache = false;
	u8 hop_limit;
	int err = -1;

	payload_protocol = skb_protocol(skb, true);

	if (t->parms.collect_md) {
		hop_limit = skb_tunnel_info(skb)->key.ttl;
		goto route_lookup;
	} else {
		hop_limit = t->parms.hop_limit;
	}

	/* NBMA tunnel */
	if (ipv6_addr_any(&t->parms.raddr)) {
```

后面紧接着三条重要计算：

```c
// net/ipv6/ip6_tunnel.c
	mtu = dst6_mtu(dst) - eth_hlen - psh_hlen - t->tun_hlen;
	if (encap_limit >= 0) {
		max_headroom += 8;
		mtu -= 8;
	}
	mtu = max(mtu, skb->protocol == htons(ETH_P_IPV6) ?
		       IPV6_MIN_MTU : IPV4_MIN_MTU);

	skb_dst_update_pmtu_no_confirm(skb, mtu);
	if (skb->len - t->tun_hlen - eth_hlen > mtu && !skb_is_gso(skb)) {
		*pmtu = mtu;
		err = -EMSGSIZE;
		goto tx_err_dst_release;
	}
```

这解释了 IPv6 隧道几乎所有“大包不通”的问题：

- **MTU 预留**：`dst6_mtu(dst) - eth_hlen - psh_hlen - tun_hlen`；外层 IPv6 头（40B）+ 隧道头（GRE/IPIP/SIT 的 `encap_hlen`）都要从底层 MTU 里扣除，`encap_limit >= 0` 时还要为 Router Alert/Dest Options 的 8 字节 TEL 头再减 8；内层 IPv4 最小 MTU 20、IPv6 最小 1280，最后 `max(mtu, IPV4_MIN_MTU/IPV6_MIN_MTU)` 可能让实际可发送包小于底层路径 MTU，但不会违反协议最小值；
- **超 MTU 直接 `-EMSGSIZE`**（非 GSO）：`ip6_tnl_xmit_ctl()`/`ndo_start_xmit` 返回错误后由上层 IP 层分片（IPv4）或发 ICMPv6 PTB（IPv6）；GSO 大包交给后续 `validate_xmit_skb()` 分段，所以看到大包能过、UDP 大包卡住时先查 `skb_is_gso` 与实际 MTU；
- **`collect_md` 跳过静态 hop_limit，取 `skb_tunnel_info()->key.ttl`**：OVS/eBPF 隧道元数据需要显式设置 ttl，否则是 0 被丢弃；`route_lookup` 时 `fl6->flowlabel = ip6_make_flowinfo(dsfield, fl6->flowlabel)` 把 DSCP 编进 flowlabel 参与 ECMP 哈希；
- **本地路由环检测**：`tdev == dev` 时打印 `Local routing loop detected!` 并丢包——把隧道设备自己的路由指回隧道设备（外层目的落在同一隧道）是典型配置错误；
- **`encap_limit`**：RFC 2473 的隧道封装限制，用 IPv6 Destination Options 的 Tunnel Encapsulation Limit 选项记录还能再套几层，防止递归隧道；`ip -6 tunnel change` 的 `encaplimit` 参数对应它，设为 `none`（-1）才能无限嵌套（危险），默认 4；
- **tunnel 类型**：`ip6tnl`（IPv6-in-IPv6，proto 41）、`ip6gre`（IPv6 GRE）、`sit`（IPv4-in-IPv6/IPv6-in-IPv4）、`ip6_vti`（IPsec VTI）；`ip -d link show tun0` 看 `proto`、`remote`、`local`、`ttl`、`encaplimit`、`collect_md`；`ip -6 route get` 外层目的看 PMTU；`tcpdump -ni any 'ip6 proto 41'` 或 `proto 47` 抓封装；`ip -s tunnel show` 看 tx/rx/drop。IPv6 隧道与 IPv4 的一个关键区别是 **没有 IP 头校验和**，但外层 UDP 封装（如 `fou6`/VXLAN over IPv6）仍要 UDP 校验和，校验和 offload 对 `skb->ip_summed=CHECKSUM_PARTIAL` 的依赖同样适用。

<div style="text-align: center;">

![IPv6 P2：扩展头、分片重组、RA 与 fib6/隧道](../img/linux-net-ipv6-p2.svg)

</div>

<p style="text-align: center;">图 2. IPv6 P2 深化：扩展头跳过与 TLV 动作、Fragment 头首片/非首片与重组队列、RA 到 SLAAC/默认路由的处理链，以及 fib6 规则/多路径选择和隧道 MTU 预留。</p>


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
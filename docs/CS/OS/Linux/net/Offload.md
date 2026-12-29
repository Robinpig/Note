## Introduction

一张 10G/25G/100G 网卡如果每个包都让 CPU 做分段、算校验和、逐包处理中断，协议栈很快就会撞到软中断瓶颈。**offload（卸载）** 的本质是：把可批量化、规则明确的包处理工作交给网卡硬件或 NAPI 聚合层，让 CPU 只处理“更少、更大、更规整”的对象；同时用 steering 把包分散到多个 CPU 核。

Linux 网络 offload 可以按数据流方向分成五组：

| 组 | 方向 | 代表特性 | 内核开关/字段 |
| --- | --- | --- | --- |
| 分段/聚合 | TX / RX | TSO、GSO、GSO partial、GRO、LRO、RSC | `NETIF_F_TSO*`、`NETIF_F_GSO*`、`NETIF_F_GRO` |
| 校验和 | TX / RX | TX checksum offload、RX checksum | `NETIF_F_HW_CSUM`、`NETIF_F_RXCSUM`、`skb->ip_summed` |
| 散列表（SG） | TX / RX | SKB frags 直接 DMA，不线性化 | `NETIF_F_SG`、`skb_shinfo(skb)->frags[]` |
| 分发/选择 | RX / TX | RSS、RPS、RFS、aRFS、XPS、flow steering | `ethtool -X/-N/-L`、`rps_cpus`、`xps_cpus` |
| 封装/VLAN | TX / RX | VLAN tag 插入/剥离、隧道 checksum/GSO | `NETIF_F_HW_VLAN_*`、`skb->encapsulation`、`hw_enc_features` |

本页把它们放在同一条 `validate_xmit_skb()` / `dev_gro_receive()` 管线上讲清楚：**哪些动作在入驱动前做，哪些动作在驱动/硬件里做，哪些在收包时合并，哪些只是把包送到正确的 CPU**。设备对象与 NAPI 见 [Device](/docs/CS/OS/Linux/net/Device.md)，NAPI 调度见 [NAPI](/docs/CS/OS/Linux/net/NAPI.md)，SKB 结构见 [SKB](/docs/CS/OS/Linux/net/SKB.md)。

<figure>

![发送侧 offload 校验链](../img/linux-net-offload-skb.svg)

</figure>

<p style="text-align: center;">图 1. 发送侧 offload 决策链：`netif_skb_features()` 求交集，`validate_xmit_skb()` 决定在软件分段/补校验和，还是把 GSO SKB 与 `CHECKSUM_PARTIAL` 原样交给驱动。</p>

## The Feature Negotiation Model

### Capability Bits and Intersection

每个 `net_device` 有三类 features 位图：

- `dev->features`：当前生效的硬件能力（用户 `ethtool -K` 可以关掉某些位）；
- `dev->hw_features`：硬件**能够**做的，ethtool 只能在 `hw_features` 范围内开关；
- `dev->vlan_features` / `dev->hw_enc_features`：VLAN tag 场景、隧道封装场景下可叠加的能力子集。

真正决定“这个 SKB 能不能卸载”的不是简单看 `dev->features`，而是 `netif_skb_features()` 求交集：

```c
netdev_features_t netif_skb_features(struct sk_buff *skb)
{
	struct net_device *dev = skb->dev;
	netdev_features_t features = dev->features;

	if (skb_is_gso(skb))
		features = gso_features_check(skb, dev, features);

	/* If encapsulation offload request, verify we are testing
	 * hardware encapsulation features instead of standard
	 * features for the netdev
	 */
	if (skb->encapsulation)
		features &= dev->hw_enc_features;

	if (skb_vlan_tagged(skb))
		features = netdev_intersect_features(features,
						     dev->vlan_features |
						     NETIF_F_HW_VLAN_CTAG_TX |
						     NETIF_F_HW_VLAN_STAG_TX);

	if (dev->netdev_ops->ndo_features_check)
		features &= dev->netdev_ops->ndo_features_check(skb, dev,
								features);
	else
		features &= dflt_features_check(skb, dev, features);

	return harmonize_features(skb, features);
}
EXPORT_SYMBOL(netif_skb_features);
```

读法：

1. 以 `dev->features` 为起点；
2. 如果 SKB 已经是 GSO 形态，先 `gso_features_check()`（例如 GSO 类型是否被设备支持、GSO partial 是否匹配）；
3. 如果 SKB 带封装（`skb->encapsulation`），改用 `hw_enc_features` 子集；
4. 如果带 VLAN tag，再和 `vlan_features` 及硬件 VLAN TX 能力求交；
5. 最后调驱动的 `ndo_features_check()` 做包级校验（比如某些包长、协议组合设备做不了），不满足的特征位被清掉。

### validate_xmit_skb: The Software Fallback Gate

求完交集，真正发送前经过 `validate_xmit_skb()`：

```c
static struct sk_buff *validate_xmit_skb(struct sk_buff *skb, struct net_device *dev, bool *again)
{
	netdev_features_t features;

	skb = validate_xmit_unreadable_skb(skb, dev);
	if (unlikely(!skb))
		goto out_null;

	features = netif_skb_features(skb);
	skb = validate_xmit_vlan(skb, features);
	if (unlikely(!skb))
		goto out_null;

	skb = sk_validate_xmit_skb(skb, dev);
	if (unlikely(!skb))
		goto out_null;

	if (netif_needs_gso(skb, features)) {
		struct sk_buff *segs;

		segs = skb_gso_segment(skb, features);
		if (IS_ERR(segs)) {
			goto out_kfree_skb;
		} else if (segs) {
			consume_skb(skb);
			skb = segs;
		}
	} else {
		if (skb_needs_linearize(skb, features) &&
		    __skb_linearize(skb))
			goto out_kfree_skb;

		/* If packet is not checksummed and device does not
		 * support checksumming for this protocol, complete
		 * checksumming here.
		 */
		if (skb->ip_summed == CHECKSUM_PARTIAL) {
			if (skb->encapsulation)
				skb_set_inner_transport_header(skb,
							       skb_checksum_start_offset(skb));
			else
				skb_set_transport_header(skb,
							 skb_checksum_start_offset(skb));
			if (skb_csum_hwoffload_help(skb, features))
				goto out_kfree_skb;
		}
	}

	skb = validate_xmit_xfrm(skb, features, again);

	return skb;

```

这段代码是 TX offload 的“总闸”：

- 若 `netif_needs_gso(skb, features)` 仍为真（说明设备**不**支持该 GSO 类型，或 GSO partial 条件不满足），调用 `skb_gso_segment()` 在软件里切成普通段；
- 若不需要分段且 SKB 的 frags 不被设备支持（`skb_needs_linearize()`），调用 `__skb_linearize()` 把非线性数据拉直——**这是 SG 被关时的性能杀手**；
- 若 SKB 是 `CHECKSUM_PARTIAL` 而设备不支持该协议的 checksum offload，走 `skb_csum_hwoffload_help()` → `skb_checksum_help()` 在软件里补校验和。

`skb_checksum_help()` 还负责拒绝错误状态：GSO SKB 不应走到这里（否则 `skb_warn_bad_offload()` 报错），共享 frag 的包要先线性化避免边算边被改。

## TX Offload: GSO, TSO and GSO Partial

### SKB 的两种“大包”形态

TCP 发送时，`tcp_sendmsg()` 把 write queue 的数据切成不超过 MSS 的 SKB；但**发送一个 SKB 时不需要每段都进一次协议栈**。内核允许 SKB 携带“逻辑上是一段、需要切成多个 MTU 段”的标记：

- `skb_shinfo(skb)->gso_size`：每个分段的目标 payload 大小（MSS）；
- `gso_segs`：预计段数；`gso_type`：`SKB_GSO_TCPV4/TCPV6/UDP_SEGMENT/...`；
- `skb_shinfo(skb)->gso_type` 决定由哪个 `gso_segment` 回调来切；
- `skb->ip_summed == CHECKSUM_PARTIAL` 且 `csum_start/csum_offset` 指向传输层校验和字段：硬件只需在切出的每段上补这个 16 位字段。

**GSO（Generic Segmentation Offload）** 是内核的通用框架：SKB 先保持 GSO 形态穿过 qdisc 和多数协议层（只做一次路由、netfilter），直到“最后一刻”：

- 设备支持对应 TSO → 直接交给 `ndo_start_xmit()`，由硬件分段并计算每段校验和；
- 设备不支持 → 在 `validate_xmit_skb()` 或 `dev_hard_start_xmit()` 里调用 `skb_gso_segment()` 软件切分，然后逐段下发。

所以 **TSO 是硬件卸载，GSO 是软件兜底框架**；二者共用同一套 `gso_type` / `gso_size` 元数据。`ethtool -k eth0 | grep tso` 看到的是硬件 TSO 能力；`ethtool -K eth0 tso off gso on` 时，包仍在 GSO 形态走到发送末端，再由软件切。

### GSO Partial in One Paragraph

GSO partial 是一种“半卸载”：硬件不能直接发完整的 GSO 大包，但支持 checksum + 分段中的部分步骤（例如把多个段拼成更大的 DMA 描述符，同时保持某些头部约束），驱动通过 `NETIF_F_GSO_PARTIAL` 与 `gso_partial_features` 声明它能接受的“部分特征交集”。`gso_features_check()` 会检查：若设备只支持 partial，SKB 的 `gso_type` 与 `features` 求交后是否仍满足 partial 约束；不满足就退回完整软件分段。

> 典型坑：**veth/bridge/bond/tun/tap 这类虚拟设备**的 features 往往比物理网卡弱。容器里看到“GSO 没生效”“大包被切碎”，先 `ethtool -k vethX`、`ethtool -k br0` 看 features 交集，而不是只盯物理网卡。

### TX Checksum and Scatter-Gather

TX checksum offload 依赖 SKB 的 `ip_summed` 状态：

- `CHECKSUM_NONE`：软件已算好完整校验和；
- `CHECKSUM_PARTIAL`：硬件负责从 `csum_start` 起算到包尾，并写入 `csum_start + csum_offset`；
- `CHECKSUM_COMPLETE`：主要用于 RX（见下节）。

`NETIF_F_HW_CSUM` 表示设备可对任意 L3/L4 组合做 partial checksum；更老的设备按协议拆成 `NETIF_F_IP_CSUM` / `NETIF_F_IPV6_CSUM` 等位。`skb_checksum_help()` 是软件兜底：它从 `csum_start` 重新计算并写回，同时把 `ip_summed` 置为 `CHECKSUM_NONE`。

`NETIF_F_SG` 允许 SKB 的 payload 以 `skb_shared_info.frags[]` 形式散落多个 page，驱动用 scatter-gather DMA 一次映射整包，不用 `__skb_linearize()`。当设备不支持 SG，`skb_needs_linearize()` 触发线性化：小包感知不明显，大包（尤其是 GRO 后的大 SKB）会造成额外拷贝和 page 分配。

## RX Offload: GRO, LRO and RXCSUM

### GRO: Software Coalescing Before the Stack

GRO 在 **NAPI poll 之后、`netif_receive_skb()` 之前**把同一 flow 的连续小包合并成一个更大的 SKB：

1. 驱动 poll 收到 skb，先调 `napi_gro_receive(&napi->gro, skb)`；
2. `dev_gro_receive()` 根据 `skb->protocol` 找到 L3/L4 的 `gro_receive` 回调（如 `tcp4_gro_receive`），检查是否能与 NAPI 上当前未 flush 的 GRO flow 合并：同源/目的、同端口、同方向、序列号连续、TCP 选项兼容；
3. 能合并就把新 skb 的 payload 追加到已有 skb 的 frags，更新总长度、合并 checksum 结果、更新 `gso_size` 等；
4. 不能合并或达到合并上限，则把旧 skb `napi_gro_complete()` 后送协议栈，新 skb 成为新的 GRO flow；
5. 定时器 `gro_normal_batch` / `napi_gro_flush()` 在 poll 结束或超时后把剩余 GRO SKB 刷给协议栈。

对 TCP 流来说，GRO 把多个 MTU 段合成一个“大 SKB”，后面协议栈只走一次 IP/TCP 处理（虽然会标记为 GSO 形态再在上层分段），大幅降低每包 CPU 开销。**GRO 合并后的 skb 是 `CHECKSUM_UNNECESSARY` 或 `CHECKSUM_COMPLETE`**：前者表示硬件已确认校验和正确，后者表示硬件给出了整包的校验和值，软件可以校验合并后的整体。`skb->ip_summed` 与 `skb->csum` 的正确维护是驱动/硬件 RX checksum offload（`NETIF_F_RXCSUM`）的责任；若驱动声明了 RXCSUM 但给错状态，会出现 `hw csum failure` 日志和丢包。

### GRO vs LRO vs RSC

- **GRO（Generic Receive Offload）**：内核软件层聚合，合并规则谨慎（保证转发/抓包/iptables 语义基本不变），合并后的 SKB 带 `gso_size`，可以在软件里再切回小包；对路由转发场景也相对安全。
- **LRO（Large Receive Offload）**：老式硬件或驱动聚合，通常把多个包合成一个非 GSO 大包（或带标记），会破坏 TCP 语义（重传、抓包、路由转发都需要额外处理）；现代驱动多改用 GRO，LRO 主要通过 `ethtool -K eth0 lro on` 开启，且**不能与桥接转发/路由转发共存**（合并后包过大，转发时需要重组或丢包）。
- **RSC（Receive Side Coalescing）**：某些智能网卡/硬件虚拟化场景下的硬件聚合，语义介于 LRO/GRO 之间，通常在驱动或 firmware 里通过特定 feature 暴露，仍然要求上层能接受大聚合包。

### RX Checksum

RX checksum offload（`NETIF_F_RXCSUM`）由设备算好 L3/L4 校验和并写入 descriptor，驱动把它翻译成 SKB 状态：

- 设备验证通过：`skb->ip_summed = CHECKSUM_UNNECESSARY`，协议栈跳过软件校验和；
- 设备算出部分校验和：`CHECKSUM_COMPLETE` + `skb->csum`，协议栈用 `csum_fold` 验证；
- 设备没做或驱动不信任：`CHECKSUM_NONE`，由协议栈完整计算。

`ethtool -S eth0 | grep -i csum`、`nstat -az | grep InCsumErrors` 是排查 RX checksum 异常的第一站。

## Steering: RSS, RPS, RFS, aRFS and XPS

收发包在多核上的分布是另一类“卸载/分流”，目标是把同一 flow 固定到同一 CPU 上（保持 cache 局部性），同时把不同 flow 铺开。

| 机制 | 作用点 | 决定者 | 代价 |
| --- | --- | --- | --- |
| RSS | 网卡 RX | 硬件 Toeplitz hash（key + indirection table） | 零 CPU 成本，需网卡支持多队列 |
| RPS | 内核收包（`netif_receive_skb` 入口） | 软件按 flow hash 选 CPU，写入 `rps_cpus` 掩码 | 跨 CPU 投递，增加 IPI/cache 开销 |
| RFS | 内核收包（RPS 的改进） | 按“哪个 CPU 最近处理过该 flow”的记录选 CPU | 需要维护 per-flow 表 |
| aRFS | 网卡硬件 + RFS 提示 | 驱动把 RFS 结果写入硬件 flow steering 表 | 需要硬件支持 ntuple 过滤 |
| XPS | 网卡 TX 队列选择 | 按发送 CPU 选择队列（`xps_cpus`） | 减少 TX 锁竞争，但可能降低多队列利用率 |

- **RSS**：`ethtool -X eth0` 查看/设置 indirection table 与 hash key；`ethtool -l eth0` 调整 RX/TX queue 数。多队列中断需要配合 IRQ affinity（`/proc/irq/*/smp_affinity`）才能把负载铺到不同 CPU。
- **RPS**：写 `/sys/class/net/eth0/queues/rx-0/rps_cpus`（十六进制 CPU 掩码）；单队列网卡靠它把软中断处理分散到多核。代价是 `netif_receive_skb()` 可能 `enqueue_to_backlog()` 到别的 CPU，`/proc/net/softnet_stat` 的 `received_rps` 会增长。
- **RFS**：打开 `/proc/sys/net/core/rps_sock_flow_entries`，再给每个 rx queue 写 `rps_flow_cnt`；内核记录 socket 所属 CPU，让回包尽量在该 CPU 处理。
- **XPS**：写 `/sys/class/net/eth0/queues/tx-0/xps_cpus`；默认 `mq` qdisc 按 skb hash 选 queue，XPS 让发送 CPU 优先选本地 queue，减少 qdisc lock 争用。**单发送线程时填多个 CPU 不会提高吞吐，反而可能打散缓存**。

## Flow Steering and ethtool Interfaces

- `ethtool -N eth0 flow-type tcp4 src-ip ... dst-port ... action 2`：配置 ntuple 过滤，把特定五元组定向到某个 RX queue（需要 `rxhash`/`ntuple` 能力，`ethtool -k eth0 | grep ntuple`）；
- `tc flower` + `tc filter ... action mirred egress redirect dev ...`：更通用的分类卸载，支持 tunnel key、VLAN、多级流表；
- `ethtool -G eth0 rx 4096 tx 4096`：调 ring 大小，平衡丢包与内存/缓存；
- `ethtool -C eth0 rx-usecs 50 tx-usecs 50 rx-frames 64`：中断合并，吞吐优先 vs 延迟优先；
- `ethtool -K eth0 <feature> on|off`：功能开关；改完看 `dmesg` 是否有 `features changed` 或驱动拒绝。

## Common Pitfalls and Diagnostics

- **“网卡支持 TSO，但容器里吞吐没上来”**：跨 veth/bridge 时 features 交集变小，软件 GSO/linearize 兜底；用 `ethtool -k` 逐跳看。
- **`NETDEV_FEAT_CHANGE` 没处理**：驱动初始化时 features 写错、或 ethtool 改完后协议栈仍按旧能力处理，会出现 `bad gso type` / `WARNING in skb_checksum_help`。
- **启用 LRO 做转发**：LRO 合并的大包超过出口 MTU，桥/路由路径会把包拆开或丢，表现为“直连正常、一过网关就慢/丢”。
- **RPS 掩码开太大**：所有 CPU bit 都置 1，hash 虽然铺开了，但每包可能跨 CPU 搬 cache line，netperf 单流反而下降；RPS 适合多流 + 单队列，不是越宽越好。
- **RFS 表溢出**：`rps_may_expire_flow` 会随机选一个 flow 失效，表现为流局部性抖动；调大 `rps_sock_flow_entries` / `rps_flow_cnt`。
- **watchdog 与 offload 交互**：大包 TSO 在驱动 ring 中占多个 descriptor，ring 太小时容易 `netif_tx_stop_queue()`，`ethtool -S` 看 `tx_timeout` 和 `tx_restart_queue`。

```bash
# 当前 features 与原因（-k 会给出 cannot change / fixed features）
ethtool -k eth0
ethtool --json -k eth0

# 队列、ring、合并、RSS 表
ethtool -l eth0; ethtool -g eth0; ethtool -c eth0; ethtool -x eth0

# 软件/硬件分段与聚合统计
ethtool -S eth0 | grep -iE 'tso|gso|gro|lro|checksum|sg|seg'
nstat -az | grep -iE 'GSO|GRO|Csum|Rps|Softnet'

# RPS/RFS/XPS 现场
for f in /sys/class/net/eth0/queues/rx-0/rps_cpus /sys/class/net/eth0/queues/rx-0/rps_flow_cnt /sys/class/net/eth0/queues/tx-0/xps_cpus; do echo "$f=$(cat $f 2>/dev/null)"; done
cat /proc/sys/net/core/rps_sock_flow_entries

# 抓包看聚合前后（tcpdump 在 GRO 之后，通常已还原；用 dropmon/驱动统计看合并率）
tcpdump -i eth0 -nn 'tcp port 443' -c 20
```

## Relationship with Other Notes

- **[Device](/docs/CS/OS/Linux/net/Device.md)**：`net_device_ops->ndo_features_check`、驱动 ring、NAPI 与 TX completion。
- **[NAPI](/docs/CS/OS/Linux/net/NAPI.md)**：`napi_gro_receive()` 的调用时机与 budget。
- **[SKB](/docs/CS/OS/Linux/net/SKB.md)**：`skb_shinfo()` 的 gso/frags 字段、`skb_checksum_help()` 的线性化条件。
- **[UDP](/docs/CS/OS/Linux/net/UDP.md)**：UDP GSO / UDP_SEGMENT 与 UDP GRO 的差异。
- **[Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)**：GSO 包进入 qdisc 的路径与 `mq` 队列选择。
- **[modern/XDP](/docs/CS/OS/Linux/net/modern/XDP.md)**：XDP 在 RX ring 与 GRO 之前的位置。

## Links

- [Device](/docs/CS/OS/Linux/net/Device.md)
- [NAPI](/docs/CS/OS/Linux/net/NAPI.md)
- [SKB](/docs/CS/OS/Linux/net/SKB.md)
- [network](/docs/CS/OS/Linux/net/network.md)

## References

- Linux v7.2.7: `net/core/dev.c`, `net/core/gso.c`, `net/core/gro.c`, `include/linux/netdev_features.h`, `include/linux/skbuff.h`
- [Linux kernel documentation: Segmentation Offloads](https://docs.kernel.org/networking/segmentation-offloads.html)
- [Linux kernel documentation: Scaling in the Linux Networking Stack](https://docs.kernel.org/networking/scaling.html)
- [Linux kernel documentation: NAPI](https://docs.kernel.org/networking/napi.html)

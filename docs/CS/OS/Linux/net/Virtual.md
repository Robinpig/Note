## Introduction

Linux 里的“网卡”不只是一块物理硬件。内核把网络设备抽象成 `net_device`，任何模块都可以注册虚拟 `net_device`——它没有 DMA 和硬件中断，收发靠软件在内存里搬 SKB。容器网络、虚拟机、overlay、软件交换和隧道，都是在这些虚拟设备上组合出来的。

本篇按用途串起最常用的几类，并从**内核实现视角**看它们如何复用协议栈收发路径：

- **bridge**：软件二层交换机，把多台主机/容器接入同一个广播域；
- **veth**：一对互通的虚拟网卡，是容器 network namespace 接回宿主网桥的“网线”；
- **bonding / team**：把多块物理网卡绑成一个逻辑网卡；
- **VLAN（802.1Q）**：在一张物理网上划分多个二层广播域；
- **VXLAN / 隧道**：把二层帧封装进 UDP/IP，跨三层网络构建 overlay；
- **tun/tap**：把内核网络设备与用户态进程用字符设备连接；
- **macvlan / ipvlan**：在一个父接口上派生多个逻辑接口。

<div style="text-align: center;">

![虚拟网络设备路径](../img/linux-net-virtual-devices.svg)

</div>

<p style="text-align: center;">图 1. 虚拟网络设备路径：容器 eth0 与宿主 veth-host 是同一根网线的两头，veth-host 交给 bridge 按 FDB 转发，再经 bond 选物理口；VLAN/VXLAN 是在这条路径上插入 tag 或外层封装，tun/tap 则把 fd 与 skb 互相映射。</p>

容器“怎么用”这些设备组网（bridge/host 模式、跨主机方案）见 [Docker 网络](/docs/CS/Container/Docker/net.md) 与 [K8s 网络](/docs/CS/Container/k8s/net.md)，namespace 的创建与切换见 [namespace](/docs/CS/OS/Linux/namespace.md)；本篇聚焦**内核侧它们各自怎么实现收发包**。

## Unified Premise: net_device and Send/Receive Multiplexing

每个虚拟设备都注册为一个 `net_device`，有自己的 `net_device_ops` 和特性位（`features`），协议栈对它和物理网卡一视同仁：

- **发送**：协议栈照常走 `dev_queue_xmit() → qdisc → ndo_start_xmit()`。物理网卡的 `ndo_start_xmit` 把描述符交给硬件；虚拟设备的 `ndo_start_xmit` 是纯软件逻辑，把 SKB 转发、封装或塞进另一个队列；
- **接收**：虚拟设备需要一个包“凭空”出现在收包路径上，统一通过 `netif_rx()`/`__netif_rx()` 或 `netif_receive_skb()` 把 SKB 注入协议栈；走 NAPI 的设备则用 `napi_schedule()`/`gro_cells_receive()` 批量上送；
- **卸载特性**：`NETIF_F_GSO_*`、`NETIF_F_GRO`、`NETIF_F_TSO`、`NETIF_F_CSUM` 等决定虚拟设备能不能把分段/校验和任务继续交给下一层或硬件，是吞吐差异的一大来源。

抓住两个回调就抓住了虚拟设备的骨架：**`ndo_start_xmit` 决定“发出去的包软件上怎么处理”，`netif_rx`/NAPI 决定“怎么让一个包像被自己收到”**。

## bridge: Software Switch

**bridge 是内核里的二层交换机**。物理网卡、veth、VLAN 子接口、VXLAN 设备等可以“ enslave ”成 bridge 的端口（port）。bridge 本身也是一个 `net_device`（如 `br0`）：给它配 IP，它同时是这个二层网络的网关；不配 IP，它就是纯转发设备。

<div style="text-align: center;">

![VXLAN、bridge 与 veth 的转发路径](../img/linux-net-vxlan-bridge.svg)

</div>

<p style="text-align: center;">图 2. VXLAN、bridge 与 veth 的转发路径：容器发包经 veth 对端进入宿主，作为 bridge 端口的 `rx_handler` 先学习源 MAC，再按目的 MAC 查 FDB 或泛洪；跨主机时 VXLAN 设备把二层帧封进 UDP/IP，underlay 路由到远端 VTEP 后解封，按 VNI 注入对应 bridge。</p>

### Entry: Receiving Frames from the Port

设备加入 bridge 时，内核给它注册 `br_handle_frame()` 作为 `rx_handler`。端口收到的帧在 `netif_receive_skb()` 入口就被截走，先不按普通三层协议栈处理：

```c
// net/bridge/br_input.c
static rx_handler_result_t br_handle_frame(struct sk_buff **pskb)
{
	struct net_bridge_port *p = br_port_get_rcu(skb->dev);
	...
	if (skb->pkt_type == PACKET_LOOPBACK)
		return RX_HANDLER_PASS;
	if (!is_valid_ether_addr(eth_hdr(skb)->h_source))
		goto drop;
	if (is_link_local_ether_addr(dest)) {
		/* STP BPDU、LLDP 等保留组播：按 group_fwd_mask/STP 状态本机处理或转发 */
		...
	}
	/* 端口 VLAN 过滤、入口 VLAN tunnel 处理 */
	...
	NF_HOOK(NFPROTO_BRIDGE, NF_BR_PRE_ROUTING,
		dev_net(skb->dev), NULL, skb, skb->dev, NULL,
		br_handle_frame_finish);
}
```

关键检查：

- **非法源 MAC**直接丢，防止 bogus frame 污染 FDB；
- 目的 MAC 是链路本地保留组播（`01:80:c2:00:00:00` 等）时，STP BPDU 是否上送本机由 STP 开关和 `group_fwd_mask` 决定，LLDP 默认上送本机，其余可按配置放行；
- 入口先做 VLAN ingress 过滤（`br_allowed_ingress()`）：端口 VLAN 组没放行该 VID 的帧会被丢，`vlan_filtering=0` 时按默认 VLAN 处理；
- bridge 也有一套 netfilter hook（`NFPROTO_BRIDGE`，五个 `NF_BR_*` 点），`br_handle_frame()` 在 `NF_BR_PRE_ROUTING` 后进入 `br_handle_frame_finish()`。

### Learning and Forwarding: FDB

`br_handle_frame_finish()` 是 bridge 的转发决策中心：

1. **端口状态检查**：`BR_STATE_DISABLED` 直接丢；`BR_STATE_LEARNING` 只学源 MAC 不转发；`BR_STATE_FORWARDING` 才转发；MST 开启时按实例状态判断；
2. **locked 端口**：只允许已学习/匹配的源 MAC，MAB（MAC Authentication Bypass）可按配置创建 locked 条目；
3. **源 MAC 学习**：`BR_LEARNING` 位开启时调用 `br_fdb_update(br, p, h_source, vid, ...)`，记录「MAC + VLAN → 端口」并刷新时间戳；
4. **组播/广播**：广播置 `local_rcv = true` 并泛洪；组播先查 MDB（组播转发表），命中且有 querier 时按 MDB 转发，否则 `br_multicast_flood()`/`br_flood()`；
5. **未知单播/已知单播**：`br_fdb_find_rcu(br, h_dest, vid)` 查 FDB：
   - 命中且是 `BR_FDB_LOCAL`（bridge 自身 MAC）→ `br_pass_frame_up()` 把 `skb->dev` 改为 `br0` 再上送本机协议栈；
   - 命中某端口 → `br_forward(dst->dst, skb, local_rcv, ...)` 单播转发；
   - 未命中 → `br_flood()` 从除入端口外的端口泛洪（可被 `BR_FLOOD`、`BR_MCAST_FLOOD`、`BR_BCAST_FLOOD` 端口标志抑制）；
6. **代理 ARP/ND 抑制**：开启了 proxy ARP 或 neigh suppress 时，ARP/ND 报文可能在 bridge 内被代答或抑制，减少泛洪。

`br_fdb_update()` 遇到“同一个 MAC 从另一端口再来”会更新 `dst` 端口（roaming），并触发 switchdev 通知；如果目的 MAC 等于 bridge 自身地址，会打印 “received packet with own address as source address” 警告，常见于环路、MAC 冲突或 bridge 与端口地址误配。

`br_forward()` 先看目标端口是否可发（`should_deliver()`：端口 up、状态允许、VLAN 允许等），若目标端口有 backup port 且链路断开则切 backup；需要同时本地收一份时 `deliver_clone()` 克隆 SKB，避免原包被本机协议栈消费掉。`br_flood()` 则遍历端口列表，逐个判断泛洪权限，用克隆把帧发给多个口，最后一个口可以复用原 SKB。

FDB 条目分永久/静态/动态/learned/offloaded 等标志，动态条目有老化时间（默认 300 秒，`bridge fdb show` 看）；VLAN-aware bridge 的 FDB 键是 **(MAC, VID)**，同一个 MAC 在不同 VLAN 是不同条目。

### STP: Avoid Loops

多台 bridge 用多条链路互连会形成二层环路：广播帧沿环转圈、FDB 不断漂移到不同端口。bridge 实现 STP（802.1D）以及 RSTP/MSTP 支持：

- 根桥选举、端口角色/状态由 STP 控制，端口状态机包括 `DISABLED → LISTENING → LEARNING → FORWARDING`，阻塞端口只收 BPDU 不转发数据；
- STP 关闭时 bridge 会转发 BPDU（`group_fwd_mask`），让对端还能检测环路；
- 现代部署常用无环设计（leaf-spine、每对端口 bond）或 RSTP/MSTP，但在虚拟化环境“误把同一根 veth 两头接同一 bridge”“两条 VXLAN 隧道形成环”时，bridge 的 FDB 漂移和 `bridge -s link` 能很快暴露问题。

### Port Isolation and VLAN

- **port isolation**：端口设置 `isolated` 后只与上联/非隔离口通信，隔离口之间不二层互通（`BR_ISOLATED_BIT`），由 `br_forward()`/`br_flood()` 的源端口隔离检查控制，常用于多租户/多租户下防止横向访问；
- **per-port VLAN**：VLAN-aware bridge（`vlan_filtering=1`）按每个端口的 VLAN 组处理 PVID、untagged/tagged egress 与 ingress 过滤；`bridge vlan add dev <port> vid <id>` 管理；
- **VLAN tunnel**：`bridge vlan tunnel` 可把 VLAN tag 作为 tunnel metadata 交给 VXLAN，实现跨主机的多 VLAN 隔离。

## veth: Two Ends of a Virtual Network Cable

**veth 是成对出现的虚拟网卡（veth pair）**，从一头 `ndo_start_xmit` 发出的包，从另一头接收路径冒出来，像一根两端各插一个设备的网线。实现位于 `drivers/net/veth.c`：

```c
static netdev_tx_t veth_xmit(struct sk_buff *skb, struct net_device *dev)
{
	struct veth_priv *rcv_priv, *priv = netdev_priv(dev);
	struct veth_rq *rq = NULL;
	struct net_device *rcv;
	bool use_napi = false;

	rcu_read_lock();
	rcv = rcu_dereference(priv->peer);
	if (!rcv || !pskb_may_pull(skb, ETH_HLEN))
		goto drop;

	rcv_priv = netdev_priv(rcv);
	/* 按 TX queue 映射到对端的 RX queue */
	rq = &rcv_priv->rq[skb_get_queue_mapping(skb)];
	use_napi = rcu_access_pointer(rq->napi) &&
		   veth_skb_is_eligible_for_gro(dev, rcv, skb);
	ret = veth_forward_skb(rcv, skb, rq, use_napi);
	...
}
```

`veth_forward_skb()` 先 `__dev_forward_skb(rcv, skb)` 把 `skb->dev` 改为对端、做 eth_type_trans 处理与设备接收准备，然后：

- 对端没有 NAPI/XDP 时 `__netif_rx(skb)` 直接注入协议栈；
- 对端启用了 NAPI（通常因为挂了 XDP 程序或 GRO）时走 `veth_xdp_rx()`/`veth_poll()` 批量收包，减少每包 softirq 开销；
- 对端 qdisc 没有排队能力且返回 `NETDEV_TX_BUSY` 时，veth 会释放包或恢复以太网头并停止发送队列，等对端 NAPI 消费后唤醒。

`veth_skb_is_eligible_for_gro()` 只看有希望聚合的包（对端开了 GRO/TSO 相关特性，且多为本地 UDP 等），避免对普通转发包做 GRO 的额外开销。veth 的数量与命名空间、队列数、XDP 程序会直接影响容器 PPS；`ip -d link show veth` 能看到 `peer` 关系，`ethtool -S` 统计在两端各自累计。

容器组网的标准用法：

1. 创建 veth pair，一头留在宿主 netns，一头放进容器 netns；
2. 宿主那头 `master br0`（enslave 到 bridge），容器那头配 IP、设默认路由；
3. 容器发包：容器 eth0 → peer 宿主 veth-host → `rx_handler = br_handle_frame` 进 bridge → 按 FDB 从上行物理口或 VXLAN 口送出；回程反向。

## bonding / team: Multi-NIC Bonding

**bonding 把多块物理网卡聚合成一个逻辑 `net_device`（如 `bond0`）**：

- **容错**：active-backup 模式下主链路断开，自动切到备链路；
- **带宽/负载**：`802.3ad`（LACP）或静态聚合按 L2/L3/L4 哈希把不同流分到成员口；`xmit_hash_policy` 可选 layer2、layer2+3、layer3+4、encap2+3 等；
- **接收**：成员网卡的 `rx_handler` 设为 `bond_handle_frame()`，收帧后把 `skb->dev` 改为 `bond0` 上交，上层只看到一个接口；发送时 bond 的 `ndo_start_xmit` 按模式选成员口；
- **监控**：`/proc/net/bonding/bond0` 看成员状态、LACP 协商、聚合器 ID；`teamd` 是用户态策略进程，内核 `team` 模块提供更薄的快速路径，适合需要动态策略的场景；
- **常见坑**：哈希不覆盖单条流/单方向，导致只有一条链路忙；交换机未正确配置 LACP 或静态聚合两端不一致；bond 上直接加 VXLAN/VLAN 时 MTU 与 `needed_headroom` 计算要留足。

## VLAN (802.1Q): Splitting One NIC into Multiple Network Segments

**802.1Q 在以太网帧插入 4 字节 tag（VID 1~4094）**，让一张物理网卡承载多个隔离的二层网络。内核为每个 VID 创建 `vlan` 子接口（如 `eth0.100`）：

- **发送** `vlan_dev_hard_start_xmit()`：如果 SKB 还没有该 VLAN 的 tag 或设备设置了 `VLAN_FLAG_REORDER_HDR`，调用 `__vlan_hwaccel_put_tag(skb, proto, vid | qos)` 把 tag 写入 `skb->vlan_tci` 元数据；然后把 `skb->dev` 改为底层 `real_dev` 调 `dev_queue_xmit()`。支持 VLAN offload 的物理网卡在硬件插 tag，快路径不真的扩大帧；
- **接收** `vlan_do_receive()`：底层设备驱动/`__netif_receive_skb_core()` 根据 `skb->vlan_tci` 找 `vlan_find_dev()`，把 `skb->dev` 改为 VLAN 子接口；若硬件没剥离 tag，则先 `vlan_untag()` 解析 tag 再走同一流程；
- **MTU**：`vlan_dev_change_mtu()` 检查新 MTU 是否超过底层设备 MTU；底层需要为 VLAN 头缩小 MTU 的设备会再减 `VLAN_HLEN`；
- **与 bridge 配合**：VLAN-aware bridge 自身也能按 VID 过滤和打/剥 tag，此时可以不建 `eth0.100`，直接用 bridge 端口 VLAN 配置；两种方式不要混到同一路径里造成双重 tag。

## VXLAN and Tunnels: Cross-layer-3 Overlay

二层网络受物理链路和 VLAN 数量（4094）限制。**VXLAN 把整个二层帧封装进 UDP（IANA 目的端口 4789），加 8 字节 VXLAN 头（1 字节 flags + 3 字节 VNI + 保留位，VNI 24 bit），通过底层三层 IP 网络（underlay）送到远端 VTEP 再解封装**。对容器/虚机来说，不同宿主机上的网卡像接在同一台大二层交换机上。

### Send Path: vxlan_xmit

`vxlan_xmit()` 的输入是内层以太网帧，目标是找到“这条帧该发往哪个远端 VTEP”：

1. **collect_metadata 模式**：外部隧道元数据（`skb_tunnel_info()`，常由 tc/eBPF/OVS 设置）直接给出 VNI 与目标；
2. **MDB 模式**：组播/广播先查组播转发数据库，按组播组复制；
3. **单播**：以 `(内层目的 MAC, VNI)` 查 VXLAN 的 FDB（`vxlan_find_mac_tx()`）：
   - 命中远端列表，逐个远端调用 `vxlan_xmit_one()`；多个远端会 `skb_clone()` 复制；
   - 未命中则查全零 MAC 的“泛洪项”（用户配置 `bridge fdb add 00:00:00:00:00:00 dev vxlan0 ...` 指定组播/多远端地址）；连泛洪项都没有，直接丢包并增加 `tx_dropped`，drop reason 是 `NO_TX_TARGET`。

`vxlan_xmit_one()` 负责实际封装：

- 根据 `VXLAN_F_IPV6`/IPv4 选外层地址族，目的端口取配置或 4789，VNI 写入 VXLAN 头；
- 从 FDB 远端结构里的 `dst_cache` 取缓存路由，失效则查 underlay 路由；TTL、TOS 可按配置继承内层或固定值；
- 构造外层 UDP + IP 头，VXLAN 头位于 UDP 之后；内层帧作为 payload；
- 若外层路径 MTU 小于封装后包长，`skb_tunnel_check_pmtu()` 负责发 ICMP/分片或返回错误，具体取决于 DF 与 `ip_no_pmtu_disc`；
- 校验和、GSO/TSO：VXLAN 通过 `vxlan_features_check()` 继承底层设备可卸载的特性，能在外层包上保留内层校验和/分段信息，让物理网卡完成大包分段（封装后 GSO 大小要扣掉外层头）。

### Receive Path: vxlan_rcv

VXLAN 设备创建一个 UDP encap socket，向 UDP 层注册 `encap_rcv`；匹配目的端口 4789 的 UDP 包在 UDP 查 socket 时命中这个 encap socket，回调 `vxlan_rcv()`：

1. `pskb_may_pull` 确认 UDP 头后有 8 字节 VXLAN 头；
2. 检查 `vx_flags` 的 `VXLAN_HF_VNI`（I 位）必须置位，读取 24 bit VNI；
3. 用 `(接收设备 ifindex, VNI)` 查 VNI 表，确认有对应 `vxlan_dev`；找不到计入 `VXLAN_INVALID_HDR`/`VNI_NOT_FOUND`；
4. 检查保留位（配置了 `reserved_bits` 时保留位必须为 0，否则按格式错误丢）；
5. `__iptunnel_pull_header()` 剥掉 VXLAN 头并恢复内层协议类型；支持 GPE（通用协议扩展）、远程校验和 offload（REMCSUM）时按配置解析；
6. 外层 IP 的 ECN 与内层做 decapsulation（`IP_ECN_decapsulate()`），防止 ECN 标记在隧道边界丢失；
7. `vxlan_set_mac()` 调 `eth_type_trans()` 设置内层协议、检查源 MAC 不是本设备 MAC（防环），若 `VXLAN_F_LEARN` 开启则 `vxlan_snoop()` 用外层源 IP + 内层源 MAC 学习/更新 FDB（静态或 `NUD_PERMANENT` 条目不会被学习覆盖，防止 MAC 迁移攻击）；
8. 最终通过 `gro_cells_receive()` 注入 NAPI/GRO 批量收包，之后就是普通二层输入：`skb->dev = vxlan_dev`，若 vxlan 设备挂在 bridge 上，再进入 bridge 的 `rx_handler` 查 FDB 转发给容器 veth。

### MTU and Failure Modes

- `vxlan_headroom()` = 外层 IP 头（IPv4 20 或 IPv6 40）+ UDP 8 + VXLAN 8 + 内层以太网 14（GPE 模式没有内层以太网头）；
- `vxlan_change_mtu()` 把 vxlan 设备最大 MTU 限制为 `lowerdev->mtu - vxlan_headroom()`，若物理口 MTU 1500，标准 VXLAN 内层 MTU 大约 1450；没有留足就会出现“小包通、大包卡”；
- FDB 无泛洪项时未知单播直接丢；学习关闭或静态 FDB 配错时，新 MAC 永远学不到；
- 同 VNI、不同 ifindex 可存在多个 vxlan 设备（多 netns/多桥），查 VNI 时必须带接收设备索引。

同源思想的其它隧道：**ipip/gre/gretap**（IP 或 GRE 封装）、**geneve**（可扩展选项，OVS 常用）、**wireguard**（加密三层隧道）。它们都遵循“`ndo_start_xmit` 里加封装，对端 encap socket/协议 handler 收到后解封装注入”的模式，区别主要在封装头、是否有连接状态/加密、以及 offload 能力。

## tun/tap: Kernel and Userspace Share a Net Device

**tun 是三层点对点设备，tap 是二层以太网设备**。用户态打开 `/dev/net/tun`，用 `TUNSETIFF` attach 到 `tun0`/`tap0`，之后：

- **内核 → 用户态发送**：协议栈 `dev_queue_xmit()` 走到 `tun_net_xmit()`：
  1. 按 `skb->queue_mapping` 找对应的 `tun_file`（多队列）；
  2. 若 tap 配了 tx filter 或 socket BPF 程序，不通过就丢；`run_ebpf_filter()` 可改包长；
  3. `skb_orphan()`、清 conntrack 引用，`ptr_ring_produce(&tfile->tx_ring, skb)` 放入环形队列并唤醒等待的 fd；
  4. 用户态 `read()` 时 `tun_put_user()` 把 SKB 拷贝到用户缓冲区（或 zerocopy/XDP 路径），tap 保留以太网帧，tun 只有 IP 包。
- **用户态 → 内核接收**：进程 `write()` 进 `tun_get_user()`：
  1. 从用户态拷贝数据（支持 `sendmsg` zerocopy、`IFF_VNET_HDR` 带来的 virtio net header 解析）；
  2. 校验/补 Ethernet 头（tap）或设置协议类型（tun）；
  3. 构造 SKB 后走 `netif_receive_skb()`/NAPI（`IFF_NAPI`）注入协议栈。

性能点：每包有内核/用户态切换和拷贝（除非 zerocopy），单 fd/单线程容易成为瓶颈；`IFF_MULTI_QUEUE` 让多个线程各自 attach 一个队列并行收发，配合 `IFF_VNET_HDR` 传递 GSO/校验和元数据。虚拟机里的 `vhost-net` 把 virtio 队列的收发放到内核线程，减少 QEMU 用户态往返；容器 CNI 的 tun 方案（如 flannel 的某些后端）也受这些特性影响。排障看 `/sys/class/net/tun0/queues/`、fd 数量、`ethtool -S` 与 `tc -s qdisc`。

## macvlan and ipvlan: Multiple Logical Interfaces on One Parent

两者都从父接口（物理口、bond、VLAN 子接口）派生多个逻辑接口，但二层行为不同：

### macvlan

每个子接口有**独立 MAC**，像挂在父接口后面的虚拟交换机端口。父口注册 `macvlan_handle_frame()` 作为 `rx_handler`，收到单播后按目的 MAC 在 `macvlan_hash_lookup()` 找子接口：

- 命中则把 `skb->dev` 改成子接口设备、设置 `PACKET_HOST`，交回 `netif_receive_skb()`；
- 广播/组播按模式处理：bridge 模式在子接口间复制并可上送父口，vepa 模式只上送父口，private 模式不互通；
- `macvlan_start_xmit()` 将 SKB 交给父设备发送，源 MAC 是子接口自身 MAC；
- 模式包括 bridge（子接口互通，需要父口/交换机配合）、private（子接口间不互通）、vepa（始终经上游交换机反射）、passthrough（一个子接口独占父口 MAC）、source（按源 MAC 选择）。

### ipvlan

子接口**共享父接口 MAC**，靠 IP 区分；减少上游交换机 MAC 表和 ARP 广播压力，但失去了独立二层身份：

- **L2 模式**：同网段内按目的 IP 找子接口，仍做二层转发；子接口之间可互通（取决于 private/vepa 模式）；
- **L3 模式**：`ipvlan_handle_frame()` 按内层 IP 地址查子接口，`ipvlan_xmit_mode_l3()` 按目的 IP 选择直投子接口或交给父口路由；子接口通常在不同网段，充当对端的三层网关；
- **L3S 模式**：额外支持 skb 从本地栈/其他接口进入时的 L3 分流（常与 eBPF/tc 结合）；
- 父口注册 `ipvlan_handle_frame()`；发送时 `ipvlan_start_xmit()` → `ipvlan_queue_xmit()` 按 mode 决定回注子接口还是交父设备；私有/vepa 模式会阻止某些子接口间直投。

与 bridge+veth 相比，macvlan/ipvlan 路径更短（少一层软件桥），但把二层/ARP 行为交给父口与上游交换机；云厂商常限制网卡混杂模式或 MAC 数量，导致 macvlan 不通而 ipvlan L3 可用。排障先确认 `ip -d link show` 的 mode、父口 `promisc`/`allmulti`、交换机端口安全策略，以及是否支持 `macvlan` 所需的 “hairpin”/反射。

## Observability and Failure Patterns

| 现象 | 先看什么 | 常见根因 |
| :-- | :-- | :-- |
| 容器间同网段不通 | `ip -d link show`、`bridge link`、`bridge fdb show` | veth 一端未挂到 bridge / 端口状态非 FORWARDING / VLAN 不匹配 / 源 MAC 被丢 |
| 广播风暴或 MAC 漂移 | `bridge -s link`、`bridge fdb show`、`ip -s link` | 二层环路、STP 被关闭、MAC 冲突、同一 veth 两头接同一 bridge、VXLAN 成环 |
| 跨主机 VXLAN 丢大包 | underlay MTU、`ip link show vxlan0`、`tracepath`/`ping -M do -s` | 外层封装余量不足、DF 大包被丢、underlay 路由/UDP 4789 不通、ICMP 被过滤 |
| VXLAN 未知单播不通 | `bridge fdb show dev vxlan0`、学习开关、VNI | 没有泛洪项且未学习到目的 MAC；VNI/端口配错；源学习被子接口/防火墙阻断 |
| bond 只有一条链路忙 | `/proc/net/bonding/*`、交换机 LACP、`xmit_hash_policy` | 哈希只覆盖单流/单方向；对端未正确聚合；模式与交换机不匹配 |
| tun/tap 吞吐低 | 进程 CPU、fd/队列数、`/sys/class/net/*/queues`、softirq | 单 fd/单线程、每包拷贝/唤醒、没用 multiqueue/vhost/zerocopy |
| macvlan/ipvlan 不通 | `ip -d link show` mode、父口 promisc、交换机端口安全 | 交换机限制 MAC 数量/禁止混杂；L3 模式网段/路由未配；private/vepa 模式隔离 |
| 抓包只在一端看到 | `tcpdump -i <veth>` 两端、netns、bridge/VXLAN 抓包 | 包在 bridge/路由/netfilter 被丢或改走其它口；namespace 不同看不到 |

常用命令：

```bash
ip -d link show                    # 设备类型、master、veth peer、vlan/vxlan 参数
ip netns exec <ns> ip -d link show # 进容器命名空间看
bridge link                        # bridge 端口状态、VLAN、isolated/learning 标志
bridge fdb show                    # bridge FDB（含 vxlan 的 MAC→VTEP）
bridge vlan show                   # 每端口 VLAN 过滤/打标配置
cat /proc/net/bonding/bond0        # bond 成员与 LACP 状态
tc -s qdisc show dev <if>          # qdisc 队列/丢包/backlog
ethtool -S <if>                    # 设备统计（veth/vxlan/tun 也有自己的）
tcpdump -i any -e -nn              # 带以太网头，观察 VLAN tag/封装
```

虚拟设备的计数分散在 netns、bridge、bond、qdisc、vxlan 和物理口多处；排障要沿“发送端 netns → veth 对端 → bridge/VLAN → VXLAN → bond → 物理口”逐跳对齐，不要只看一个 `ip -s link`。

## Links

- [netfilter](/docs/CS/OS/Linux/net/netfilter.md) — bridge netfilter 与 NAT
- [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)
- [socket](/docs/CS/OS/Linux/net/socket.md)
- [namespace](/docs/CS/OS/Linux/namespace.md)
- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

- [Linux Bridge — Kernel documentation](https://docs.kernel.org/networking/bridge.html)
- [Virtual eXtensible Local Area Network (VXLAN), RFC 7348](https://datatracker.ietf.org/doc/html/rfc7348)
- [Linux Networking documentation: veth, bonding, tun/tap](https://docs.kernel.org/networking/index.html)
- [Linux v7.2.7 source：net/bridge/br_input.c、br_fdb.c、drivers/net/veth.c、drivers/net/vxlan/vxlan_core.c、drivers/net/tun.c、drivers/net/macvlan.c、drivers/net/ipvlan](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
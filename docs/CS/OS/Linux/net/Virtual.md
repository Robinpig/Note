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


## Bridge VLAN Filtering

前面只把 VLAN 当作“打 tag / 剥 tag”。真正的 VLAN-aware bridge 是一套**入口过滤、出口过滤、PVID、untagged/tagged 成员关系与 FDB 键**组成的二层隔离模型，关闭 `vlan_filtering` 时所有帧按默认 VLAN 放行，开启后每个端口都必须显式加入 VLAN 才能收发。

入口入口在 `br_handle_frame_finish()` 之前调用 `br_allowed_ingress()`：

```c
// net/bridge/br_vlan.c
bool br_allowed_ingress(const struct net_bridge *br,
			struct net_bridge_vlan_group *vg, struct sk_buff *skb,
			u16 *vid, u8 *state,
			struct net_bridge_vlan **vlan)
{
	/* If VLAN filtering is disabled on the bridge, all packets are
	 * permitted.
	 */
	*vlan = NULL;
	if (!br_opt_get(br, BROPT_VLAN_ENABLED)) {
		BR_INPUT_SKB_CB(skb)->vlan_filtered = false;
		return true;
	}

	return __allowed_ingress(br, vg, skb, vid, state, vlan);
}
```

`__allowed_ingress()` 的处理顺序是：先从帧头或 `skb->vlan_tci` 取 VID；无 tag 或 VID=0 时用端口 PVID 补齐；若端口没有 PVID 则丢；再在端口 VLAN 组里查 VID，要求该 VLAN 的 `state` 允许入口（port state 与 VLAN state 取状态交集）；同时检查 `br_vlan_should_use()`，避免已过期/仅用于隧道元数据的空条目。这一步通过后，`vlan_filtered=true` 会让后续 FDB 查找键从“MAC”变成 **(MAC, VID)**：

- 同一个 MAC 在 VLAN 10 和 VLAN 20 下是两个独立 FDB 条目，MAC 漂移不会被错误当成同一广播域的事；
- 学习、泛洪、转发都只在对应 VLAN 的成员口集合内进行；`isolated` 端口再叠加端口隔离，防止同 VLAN 内横向访问；
- 默认 PVID=1、VLAN 1 全端口 untagged，这也是很多“只开了 `vlan_filtering=1` 就把管理口踢下线”的原因：管理口自身没有加入对应 VLAN 的 egress 列表。

出口侧由 `br_handle_vlan()` 决定“带 tag 还是剥 tag”：

```c
// net/bridge/br_vlan.c
	/* At this point, we know that the frame was filtered and contains
	 * a valid vlan id.  If the vlan id has untagged flag set,
	 * send untagged; otherwise, send tagged.
	 */
	br_vlan_get_tag(skb, &vid);
	v = br_vlan_find(vg, vid);
	/* Vlan entry must be configured at this point.  The
	 * only exception is the bridge is set in promisc mode and the
	 * packet is destined for the bridge device.  In this case
	 * pass the packet as is.
	 */
	if (!v || !br_vlan_should_use(v)) {
		if ((br->dev->flags & IFF_PROMISC) && skb->dev == br->dev) {
			goto out;
		} else {
			kfree_skb(skb);
			return NULL;
		}
	}
```

其后的关键逻辑是：条目带 `BRIDGE_VLAN_INFO_UNTAGGED` 且不走 switchdev 转发 offload 时，`__vlan_hwaccel_clear_tag(skb)` 剥掉 tag；否则保留 tag 交给端口/硬件。若端口带 `BR_VLAN_TUNNEL`，则调用 `br_handle_egress_vlan_tunnel()` 把 VID 写进隧道元数据（VXLAN 多租户桥常用）。

配置与排障要逐项对齐：

```bash
ip link set br0 type bridge vlan_filtering 1
bridge vlan add dev eth0 vid 10 pvid untagged
bridge vlan add dev eth1 vid 10 untagged
bridge vlan add dev vxlan0 vid 10
bridge vlan show                      # 每端口 PVID/untagged/tagged 与 flags
bridge -c vlan show                   # 压缩输出，只显示配置
bridge fdb show vlan 10               # 按 VLAN 看 FDB
bridge vlan tunnel                    # 查看 tunnel metadata 映射
```

常见坑：

- **只加 tagged 不加 untagged**：来自终端/容器的无 tag 帧入端口时能按 PVID 分类，但从该端口发回去时不剥 tag，终端网卡可能直接丢弃；
- **VLAN 1 没删干净**：`bridge vlan del dev eth0 vid 1` 才能让端口真正只属于指定 VLAN，否则 untagged 帧默认进 1；
- **双路径**：既有 `eth0.10` 子接口又让 `eth0` 作为 VLAN-aware bridge 端口，tag 会被处理两次，最好二选一；
- **FDB 刷不掉**：`bridge fdb del` 要带 `vlan` 与 `self/master` 区分是桥表项还是设备表项；VXLAN 远端条目需要 `bridge fdb del <mac> dev vxlan0 dst <vtep> vni <vni>`；
- **硬件卸载**：有 switchdev 的网卡把 FDB/VLAN 下到硬件后，`bridge fdb show` 看 `offload` 标志；改软件配置前先确认硬件表项同步。

## Bonding and Team Modes

bonding 与 team 都是把多成员口聚合成一个 `net_device`，但定位不同：bonding 历史久、模式多、内核内实现完整；team 把策略搬到用户态 `teamd`，内核只保留轻量快速路径，适合需要动态策略/健康检查的部署。

### Bonding Mode Matrix

| mode | 名称 | 发送选路 | 接收/说明 | 交换机要求 |
| --- | --- | --- | --- | --- |
| 0 | balance-rr | 逐包轮询 | 接收端可能出现乱序；大流会拆散 | 静态聚合或每口独立 |
| 1 | active-backup | 只有 primary 发 | 备口不参与收发，故障切换；可 `fail_over_mac` | 无需交换机聚合 |
| 2 | balance-xor | 按 `xmit_hash_policy` 哈希选口 | 同一流固定走同一口，保序 | 静态聚合/LACP 均可配合 |
| 3 | broadcast | 所有口复制发送 | 对端会收到重复帧，容错演示用 | 任意 |
| 4 | 802.3ad | L2/L3/L4 哈希选口 | LACP 协商聚合器，链路状态联动 | 必须 LACP（active） |
| 5 | balance-tlb | 发送按成员负载分流 | 接收靠当前 primary；需 `ethtool -K` 支持 | 无需聚合，对端按源 MAC 回 |
| 6 | balance-alb | 发送负载均衡 + 接收 ARP 协商分流 | 需要驱动支持修改接收过滤；无需交换机配置 | 无需聚合，但需对端 ARP 行为配合 |

`xmit_hash_policy` 只在 mode 2/4 等哈希选路模式生效。v7.2.7 的默认 `layer2` 只用源/目的 MAC；`layer2+3` 混合 IP，`layer3+4` 叠加端口，`encap2+3`/`encap3+4` 解析内层隧道字段，`vlan+srcmac` 用 VLAN 加源 MAC。选路的本质是把流拆成哈希：

```c
// drivers/net/bonding/bond_main.c
static u32 __bond_xmit_hash(struct bonding *bond, struct sk_buff *skb, const void *data,
			    __be16 l2_proto, int mhoff, int nhoff, int hlen)
{
	struct flow_keys flow;
	u32 hash;

	if (bond->params.xmit_policy == BOND_XMIT_POLICY_VLAN_SRCMAC)
		return bond_vlan_srcmac_hash(skb, data, mhoff, hlen);

	if (bond->params.xmit_policy == BOND_XMIT_POLICY_LAYER2 ||
	    !bond_flow_dissect(bond, skb, data, l2_proto, nhoff, hlen, &flow))
		return bond_eth_hash(skb, data, mhoff, hlen);

	if (bond->params.xmit_policy == BOND_XMIT_POLICY_LAYER23 ||
	    bond->params.xmit_policy == BOND_XMIT_POLICY_ENCAP23) {
		hash = bond_eth_hash(skb, data, mhoff, hlen);
	} else {
		if (flow.icmp.id)
			memcpy(&hash, &flow.icmp, sizeof(hash));
		else
			memcpy(&hash, &flow.ports.ports, sizeof(hash));
	}

	return bond_ip_hash(hash, &flow, bond->params.xmit_policy);
}
```

这段解释了两个常见现象：**单条 TCP 流永远只走一条成员口**（除非开 mode 0/3），所谓“聚合翻倍”只对多流有效；**ICMP 用 id 而不是端口参与哈希**，所以 `ping` 也按 flow 固定，不会乱跳。LACP（802.3ad）除了哈希，还要求成员口协商到同一个 aggregator（`actor/partner` 状态），LACP 未起来的成员口不会进入 active 集合；交换机两端必须同为 active LACP，不能一端 static 一端 active。

排障先看 bond 状态文件，再对照交换机：

```bash
cat /proc/net/bonding/bond0           # 模式、MII、LACP、成员状态、hash policy
ip -d link show bond0                 # bond mode、xmit_hash_policy、min_links
ethtool -S bond0 | head               # bond 与成员统计（不同驱动字段不同）
cat /sys/class/net/bond0/bonding/slaves
echo +eth2 > /sys/class/net/bond0/bonding/slaves   # 在线加成员
```

### Team Modes and Difference

team 的模式以 `struct team_mode` 注册，当前内核内置五种：`roundrobin`、`activebackup`、`broadcast`、`random`、`loadbalance`。它们的 `transmit()` 回调决定选哪个口，`lag_tx_type` 告诉上层 LAG 语义（如 `NETDEV_LAG_TX_TYPE_ACTIVEBACKUP`、`NETDEV_LAG_TX_TYPE_HASH`）：

```c
// drivers/net/team/team_mode_roundrobin.c
static const struct team_mode rr_mode = {
	.kind		= "roundrobin",
	.owner		= THIS_MODULE,
	.priv_size	= sizeof(struct rr_priv),
	.ops		= &rr_mode_ops,
	.lag_tx_type	= NETDEV_LAG_TX_TYPE_ROUNDROBIN,
};
```

`loadbalance` 模式把选口策略（哈希、BPF/L3/L4 字段、每端口队列映射）交给用户态 `teamd` 下发；`activebackup` 支持 `prio`、`sticky`、`send_arp` 等选项由 `teamd` 配置。与 bonding 相比：

- bonding 所有模式在内核，故障检测用 MII/ARPMON/NSNA（`miimon`、`arp_interval`），语义固定；
- team 的 Netlink 接口是通用属性/选项模型，`teamd` 可自定义 link watch、runner、队列映射，内核不绑死模式逻辑；
- 两者都通过 `rx_handler` 把成员收到的帧改 `skb->dev` 为聚合口向上交付；发包都在 `ndo_start_xmit` 选成员口；
- 现代部署中 LACP 优先用 bonding 802.3ad（成熟、可预测），需要 LACP 以外的动态健康检查或精细分流再考虑 team。

## Generic Tunnels: IPIP, GRE, Geneve

除了 VXLAN，内核还有三类常见三层/二层隧道，它们共享“外层 tunnel device + 内层 skb + 外层路由查询”的骨架，差异在封装头与是否带状态。

| 隧道 | 内层载荷 | 外层协议/端口 | 关键字段 | 典型用途 |
| --- | --- | --- | --- | --- |
| IPIP | IPv4/IPv6 | IPv4 proto 4（外层 IPv6 时 proto 41 的反向） | 无额外头，仅 IP 头 | 简单 L3 overlay、`ipip0` |
| GRE | IPv4/IPv6/二层帧（gretap） | IP proto 47 | flags、proto、key、seq、csum | 点对点隧道、EVPN VXLAN 外层的 GRE 备选 |
| Geneve | 二层/三层 | UDP 6081 | 8 字节基本头 + TLV options | OVS/云网络，需要携带元数据 |
| SIT | IPv6 in IPv4 | IPv4 proto 41 | 无额外头 | 6rd/ISATAP 过渡 |

它们的通用配置入口是 `ip_tunnel`（IPv4）与 `ip6_tnl`（IPv6），每个 tunnel device 保存对端地址、TTL、TOS/DS、DF、`collect_md`（外部元数据提供目标）等。

```c
// net/ipv4/ip_tunnel.c
void ip_tunnel_xmit(struct sk_buff *skb, struct net_device *dev,
		    const struct iphdr *tnl_params, u8 protocol)
{
	struct ip_tunnel *tunnel = netdev_priv(dev);
	struct ip_tunnel_info *tun_info = NULL;
	const struct iphdr *inner_iph;
	unsigned int max_headroom;	/* The extra header space needed */
	struct rtable *rt = NULL;		/* Route to the other host */
	__be16 payload_protocol;
	bool use_cache = false;
	struct flowi4 fl4;
	bool md = false;
	bool connected;
	int err_count;
	u8 tos, ttl;
	__be32 dst;
	__be16 df;

	inner_iph = (const struct iphdr *)skb_inner_network_header(skb);
	connected = (tunnel->parms.iph.daddr != 0);
	payload_protocol = skb_protocol(skb, true);

	memset(&(IPCB(skb)->opt), 0, sizeof(IPCB(skb)->opt));

	dst = tnl_params->daddr;
	if (dst == 0) {
		/* NBMA tunnel */
```

读这段需要理解 **connected 与 NBMA 两个分支**：配置了固定对端（`connected=true`）时可缓存外层路由；对端为 0（NBMA，如 GRE 多端点或 `collect_md`）时，每次从 skb 的 `skb_tunnel_info()`（tc/OVS/eBPF 写入 `IP_TUNNEL_INFO_TX` 元数据）或内部 IP 头解析目的地址，无法缓存路由，开销更大。`max_headroom` 用于给内层 skb 预留外层 IP+隧道头空间，不够时调用 `pskb_expand_head()` 复制 headroom；这是大包隧道性能差的主要原因之一。

`collect_md`（metadata mode）是 Geneve/OVS 的关键：单一 `geneve` 设备不绑定固定 VNI/远端，每个包由 `skb_tunnel_info()` 携带 VNI、option、目的 IP、dst_cache，出向查路由后封装：

```c
// drivers/net/geneve.c
static int geneve_xmit_skb(struct sk_buff *skb, struct net_device *dev,
			   struct geneve_dev *geneve,
			   const struct ip_tunnel_info *info)
{
	struct geneve_sock *gs4 = rcu_dereference(geneve->sock4);
	const struct ip_tunnel_key *key = &info->key;
	struct rtable *rt;
	bool use_cache;
	__u8 tos, ttl;
	__be16 df = 0;
	__be32 saddr;
	__be16 sport;
	int err;

	if (skb_vlan_inet_prepare(skb, geneve->cfg.inner_proto_inherit))
		return -EINVAL;

	if (!gs4)
		return -EIO;

	use_cache = ip_tunnel_dst_cache_usable(skb, info);
	tos = geneve_get_dsfield(skb, dev, info, &use_cache);
	sport = udp_flow_src_port(geneve->net, skb,
				  geneve->cfg.port_min,
				  geneve->cfg.port_max, true);

	rt = udp_tunnel_dst_lookup(skb, dev, geneve->net, 0, &saddr,
				   &info->key,
				   sport, geneve->cfg.info.key.tp_dst, tos,
				   use_cache ?
				   (struct dst_cache *)&info->dst_cache : NULL);
	if (IS_ERR(rt))
		return PTR_ERR(rt);
```

注意 `udp_flow_src_port()` 给 Geneve 外层 UDP 源端口做随机化（按 flow hash 在 port range 内），提升 ECMP 分散度；接收侧通过 UDP encap socket 的 `encap_rcv` 回调进入 `geneve_rx()`，按 VNI 查 `geneve_dev` 后剥离外层，再用 `gro_cells_receive()` 注入协议栈。GRE 没有 UDP 端口，内核用协议号 47 注册 `gre_demux` 分发到具体 tunnel device（`net_id` + 可选 key 匹配），所以 GRE 的 NAT 穿越不如 UDP 封装友好。排障时看 `ip -d link show` 的 `geneve id/remote/port`、`ip tunnel show` 的 `ttl/tos/remote`、`tcpdump -ni any 'udp port 6081'` 与 `ethtool -S` 的 `tx_errors`、MTU/分片计数。

## VXLAN FDB and Data Plane Details

VXLAN 的“MAC 学习”不是被动听流量，而是 **FDB 表项 + remote 列表 + nexthop** 的数据结构，配合学习开关与用户态/控制面写入。

```c
// drivers/net/vxlan/vxlan_private.h
/* Forwarding table entry */
struct vxlan_fdb {
	struct rhash_head rhnode;
	struct rcu_head	  rcu;
	unsigned long	  updated;	/* jiffies */
	unsigned long	  used;
	struct list_head  remotes;
	struct vxlan_fdb_key key;
	u16		  state;	/* see ndm_state */
	u16		  flags;	/* see ndm_flags and below */
	struct list_head  nh_list;
	struct hlist_node fdb_node;
	struct nexthop __rcu *nh;
	struct vxlan_dev  __rcu *vdev;
};
```

`vxlan_fdb_key` 是 `{eth_addr[6], vni}`，所以 FDB 是 **(MAC, VNI)** 维度；`remotes` 支持单播多目的地（组播/anycast/多 VTEP 泛洪），`nh` 允许把一个 FDB 条目指向 nexthop group，实现 ECMP/主备。查找函数 `vxlan_find_mac_tx()` 只是在 rhashtable 里查 `(mac, vni)` 并刷新 `used` 时间：

```c
// drivers/net/vxlan/vxlan_core.c
static struct vxlan_fdb *vxlan_find_mac_tx(struct vxlan_dev *vxlan,
					   const u8 *mac, __be32 vni)
{
	struct vxlan_fdb *f;

	f = vxlan_find_mac_rcu(vxlan, mac, vni);
	if (f) {
		unsigned long now = jiffies;

		if (READ_ONCE(f->used) != now)
			WRITE_ONCE(f->used, now);
	}

	return f;
}
```

写入统一走 `vxlan_fdb_update()`：

```c
// drivers/net/vxlan/vxlan_core.c
int vxlan_fdb_update(struct vxlan_dev *vxlan,
		     const u8 *mac, union vxlan_addr *ip,
		     __u16 state, __u16 flags,
		     __be16 port, __be32 src_vni, __be32 vni,
		     __u32 ifindex, __u16 ndm_flags, u32 nhid,
		     bool swdev_notify,
		     struct netlink_ext_ack *extack)
{
	struct vxlan_fdb *f;

	f = vxlan_find_mac(vxlan, mac, src_vni);
	if (f) {
		if (flags & NLM_F_EXCL) {
			netdev_dbg(vxlan->dev,
				   "lost race to create %pM\n", mac);
			return -EEXIST;
		}

		return vxlan_fdb_update_existing(vxlan, ip, state, flags, port,
						 vni, ifindex, ndm_flags, f,
						 nhid, swdev_notify, extack);
	} else {
		if (!(flags & NLM_F_CREATE))
			return -ENOENT;

		return vxlan_fdb_update_create(vxlan, mac, ip, state, flags,
					       port, src_vni, vni, ifindex,
					       ndm_flags, nhid, swdev_notify,
					       extack);
	}
}
```

几个必须分清的标志：

- **state**：静态/永久条目用 `NUD_PERMANENT` 或 `NUD_NOARP`；动态学习条目为 `NUD_REACHABLE` 等，按老化时间淘汰；
- **flags（`ndm_flags`）**：`NTF_SELF` 表示该条目属于 VXLAN 设备自己的 FDB（用户态 `bridge fdb add ... self`）；`NTF_MASTER` 是 bridge 主表项；`NTF_STICKY` 禁止 MAC 迁移覆盖；`NTF_ROUTER` 表示远端是路由器（用于对称 IRB/路由场景）；`NTF_EXT_LEARNED` 来自外部控制面（EVPN 等），内核不会用数据面学习覆盖用户态添加的条目（`NTF_VXLAN_ADDED_BY_USER` 检查）；
- **src_vni 与 vni**：`src_vni` 用于对称 IRB 的源 VNI 查找键，普通 L2 overlay 两者相同；EVPN 多租户要分清楚；
- **nexthop**：带 `nhid` 的条目不能动态学习（`vxlan_fdb_update_existing()` 明确拒绝把 nexthop FDB 改为 dynamic），且 `NLM_F_APPEND` 对 nexthop 条目无效。

数据面发送 `vxlan_xmit()` 先查 `(内层目的 MAC, VNI)`，未命中查全零 MAC 的泛洪项；泛洪项可以配组播地址，也可以配多个远端 IP 列表或 nexthop group。远端 `struct vxlan_rdst` 包含 `remote_ip`、`remote_port`、`remote_vni`、`remote_ifindex` 和 `dst_cache`；每次封装前 `vxlan_xmit_one()` 查/用 `dst_cache` 的外层路由，缓存按 remote IP + 出口设备 + mark 维度失效。接收侧 `vxlan_rcv()` 在外层 UDP encap 回调里查 `(ifindex, VNI)` 得到 `vxlan_dev`，验证保留位，剥 VXLAN/GPE 头，按配置做 ECN 解封装与 `vxlan_snoop()` 源学习；`VXLAN_F_LEARN` 关闭时数据面不写 FDB，完全依赖控制面（EVPN 常见）。`VXLAN_F_LOCALBYPASS` 允许同主机同 VNI 的 vxlan 端口直接通过本地 FDB 短路，减少外层回环；`REMCSUM` 把内层校验和补偿下沉到接收端，适合内层校验和可延迟的场景。

排障 VXLAN 不要只看 `ip neigh`；应按“FDB → 远端 → underlay 路由 → 外层封装/MTU”顺序：

```bash
bridge fdb show dev vxlan0 | grep -v permanent   # 学习/静态远端条目
bridge fdb show dev vxlan0 dst 192.0.2.10         # 按 VTEP 过滤
ip -d link show vxlan0                            # vni、local、port、learning、dstport
ip route get 192.0.2.10                           # underlay 路由与出口 MTU
ip link show vxlan0                               # mtu / qdisc / state
```

## netkit: The Modern veth

netkit 是 v7.2.7 中较新的虚拟以太网设备（`drivers/net/netkit.c`），定位是 **veth 的现代替代品**：成对或单设备模式、支持 BPF `tc`/XDP 多程序挂载、L2/L3 模式、XDP/AF_XDP 支持与更可控的 headroom。它与 veth 最大区别是：**可配置 `NETKIT_L3` 模式**（默认），在设备层直接按三层语义转发，省去每包以太网头与二层校验开销；`NETKIT_L2` 才保留以太网帧语义（需要配置 MAC 地址）。

```c
// drivers/net/netkit.c
static netdev_tx_t netkit_xmit(struct sk_buff *skb, struct net_device *dev)
{
	struct bpf_net_context __bpf_net_ctx, *bpf_net_ctx;
	struct netkit *nk = netkit_priv(dev);
	enum netkit_action ret = READ_ONCE(nk->policy);
	netdev_tx_t ret_dev = NET_XMIT_SUCCESS;
	const struct bpf_mprog_entry *entry;
	struct net_device *peer;
	int len = skb->len;

	bpf_net_ctx = bpf_net_ctx_set(&__bpf_net_ctx);
	rcu_read_lock();
	peer = rcu_dereference(nk->peer);
	if (unlikely(!peer || !(peer->flags & IFF_UP) ||
		     !pskb_may_pull(skb, ETH_HLEN) ||
		     skb_orphan_frags(skb, GFP_ATOMIC)))
		goto drop;
	netkit_prep_forward(skb, !net_eq(dev_net(dev), dev_net(peer)),
			    nk->scrub);
	eth_skb_pkt_type(skb, peer);
	skb->dev = peer;
	entry = rcu_dereference(nk->active);
	if (entry)
		ret = netkit_run(entry, skb, ret);
	switch (ret) {
	case NETKIT_NEXT:
	case NETKIT_PASS:
		eth_skb_pull_mac(skb);
		skb_postpull_rcsum(skb, eth_hdr(skb), ETH_HLEN);
		if (likely(__netif_rx(skb) == NET_RX_SUCCESS)) {
			dev_sw_netstats_tx_add(dev, 1, len);
			dev_sw_netstats_rx_add(peer, len);
		} else {
			goto drop_stats;
		}
		break;
	case NETKIT_REDIRECT:
		dev_sw_netstats_tx_add(dev, 1, len);
		skb_do_redirect(skb);
		break;
	case NETKIT_DROP:
	default:
drop:
		kfree_skb(skb);
drop_stats:
		dev_core_stats_tx_dropped_inc(dev);
		ret_dev = NET_XMIT_DROP;
		break;
	}
	rcu_read_unlock();
	bpf_net_ctx_clear(&bpf_net_ctx);
	return ret_dev;
}
```

关键行为：

- `peer` 是设备创建时绑定的对端（pair 模式）或 NULL（single 模式）；发包前检查 peer up，不同 netns 时 `netkit_prep_forward(..., true, scrub)` 会清理元数据/scrub 防止跨 namespace 信息泄漏；
- `active` 是 BPF `mprog` 链，返回 `NETKIT_PASS/NEXT/REDIRECT/DROP/DEFAULT`，等价于在虚拟设备入口挂了一组 tc/XDP 程序，但不需要单独 `tc filter`；`NETKIT_NEXT` 与 `NETKIT_PASS` 在这个收包路径语义一致；
- `eth_skb_pull_mac()` 后直接 `__netif_rx()` 注入对端协议栈，走 NAPI/GRO；没有物理 DMI/DMA，纯软件；
- XDP/AF_XDP：`netkit_xsk()` 与 `netkit_xsk_wakeup()` 把 XSK pool 绑到 peer 的物理设备侧（pair 模式下 primary/peer 限制），支持把 XDP 程序挂到 netkit 并把 Zero-copy 队列暴露给 AF_XDP——这是 netkit 相对 veth 的主要卖点；
- 创建命令（iproute2 支持 `type netkit`）：`ip link add nk0 type netkit peer name nk1 mode l3`，`ip link set nk1 netns <pid>`；`ip -d link show` 看 `mode l3/l2`、`primary` 与 `scrub`。

与 veth 对比：veth 始终有以太网头、支持 `NETIF_F_GSO_*` 但 XDP 通常只能 generic（除非驱动/内核支持 veth XDP），每对 veth 默认 1 个队列且创建后队列数固定；netkit 默认 L3、可选 L2、可多队列 `numrxqueues`、可挂 BPF mprog、AF_XDP zero-copy、并支持 headroom 配置。容器 CNI 或 KubeVirt 场景若以三层转发为主，netkit 能减少每包 L2 处理与部分校验；需要 L2 广播/ARP 语义时仍选 veth。

<div style="text-align: center;">

![虚拟网络设备 P2：VLAN、bond、隧道与 netkit](../img/linux-net-virtual-p2.svg)

</div>

<p style="text-align: center;">图 3. 虚拟网络 P2 深化：bridge 入口/出口 VLAN 过滤、bonding 哈希选路、隧道封装（IPIP/GRE/Geneve/VXLAN）与 netkit 的 BPF mprog 收发路径。</p>


## Links

- [netfilter](/docs/CS/OS/Linux/net/netfilter.md) — bridge netfilter 与 NAT
- [Offload](/docs/CS/OS/Linux/net/Offload.md) — GSO/GRO 与虚拟设备 features 求交
- [UDP](/docs/CS/OS/Linux/net/UDP.md) — VXLAN/Geneve 的 UDP 封装与 GRO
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
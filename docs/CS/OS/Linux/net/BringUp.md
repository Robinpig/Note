## Introduction

[network](/docs/CS/OS/Linux/net/network.md) 讲的是"接口已经可用以后，一个包怎么进出协议栈"。但在第一包到达之前，内核还要完成三件更早的事：**把软中断和协议处理函数注册好、让 PCI 驱动认出网卡、把接口从 DOWN 拉到 UP 并把 Ring / IRQ / NAPI 准备好**。这三件事就是本页的主题。

最容易混淆的是两条时间线：

- **内核启动期（一次、全局）**：`ksoftirqd`、`softnet_data`、`NET_RX_SOFTIRQ` / `NET_TX_SOFTIRQ`、`inet_protos[]` 与 `ptype_base[]` 在系统启动时注册，属于整个网络子系统；
- **设备上线期（每张网卡一次）**：驱动加载 → `probe` → `register_netdev` → 用户态 `ip link set up` → `ndo_open` 分配 Ring、申请中断、初始化并启用 NAPI。

![网卡上线流程](../img/linux-net-bringup.svg)

图 1. 网卡上线：从内核启动到第一包可收发：读图时分清上方两条线——① 是启动期全局注册，②→④ 是驱动从加载到接口 UP；⑤⑥ 是 `open()` 里的 Ring / 中断准备与第一包的入口。

## Role Split

本页只讲"怎么让网卡开始工作"，包开始流动以后回到主线页：

| 阶段 | 关键函数 | 所在源码 | 主要责任 |
| --- | --- | --- | --- |
| 启动期软中断 | `net_dev_init` | `net/core/dev.c` | 每 CPU `softnet_data`、backlog NAPI、注册 `NET_RX` / `NET_TX` 软中断 |
| 协议注册 | `inet_init` | `net/ipv4/af_inet.c` | 注册 `ip_rcv` 的 L2 入口与 TCP / UDP / ICMP 的 L4 handler |
| PCI 驱动 | `igb_init_module` → `igb_probe` | `drivers/net/ethernet/intel/igb/igb_main.c` | 使能设备、分配 `net_device`、注册 ops、`register_netdev` |
| 接口激活 | `ndo_open` → `__igb_open` | 同上 | 分配 TX / RX Ring、申请 MSI-X、启用 NAPI 与中断 |
| 第一包入口 | `igb_msix_ring` → NAPI | 同上 / `net/core/dev.c` | 进入 [network 的 Ingress](/docs/CS/OS/Linux/net/network.md?id=ingress) |

## init

### Softirq and net_dev_init

网络子系统在启动期通过 `subsys_initcall(net_dev_init)` 完成每 CPU 的接收/发送队列初始化，并把两种软中断的处理函数挂到 `softirq_vec` 上：

```c
// net/core/dev.c (Linux v7.2.7，节选)
static int __init net_dev_init(void)
{
	int i, rc = -ENOMEM;

	for_each_possible_cpu(i) {
		struct softnet_data *sd = &per_cpu(softnet_data, i);

		skb_queue_head_init(&sd->input_pkt_queue);
		skb_queue_head_init(&sd->process_queue);
		INIT_LIST_HEAD(&sd->poll_list);
		sd->output_queue_tailp = &sd->output_queue;

		gro_init(&sd->backlog.gro);
		sd->backlog.poll = process_backlog;
		sd->backlog.weight = weight_p;
		INIT_LIST_HEAD(&sd->backlog.poll_list);
	}
	/* process_backlog 也注册为 loopback / RPS 的兜底 NAPI */
	if (register_pernet_device(&loopback_net_ops))
		goto out;

	open_softirq(NET_TX_SOFTIRQ, net_tx_action);
	open_softirq(NET_RX_SOFTIRQ, net_rx_action);
	/* 省略 pernet_ops、CPU hotplug 等初始化 */
	return 0;
}
```

ksoftirqd 由每个 CPU 的 `smpboot_thread` 创建，和 `softnet_data` 的关系是"前者负责调度执行、后者保存每 CPU 的队列与 NAPI 列表"——具体状态机见 [NAPI](/docs/CS/OS/Linux/net/NAPI.md)。

### Protocol Registration

`inet_init` 由 `fs_initcall` 调用，完成两件方向的注册：

```c
// net/ipv4/af_inet.c (Linux v7.2.7，节选)
static int __init inet_init(void)
{
	/* 1) L4：协议号 -> handler，交给 ip_protocol_deliver_rcu 调用 */
	if (inet_add_protocol(&icmp_protocol, IPPROTO_ICMP) < 0)
		pr_crit("%s: Cannot add ICMP protocol\n", __func__);

	net_hotdata.udp_protocol = (struct net_protocol) {
		.handler	= udp_rcv,
		.err_handler	= udp_err,
	};
	if (inet_add_protocol(&net_hotdata.udp_protocol, IPPROTO_UDP) < 0)
		pr_crit("%s: Cannot add UDP protocol\n", __func__);

	net_hotdata.tcp_protocol = (struct net_protocol) {
		.handler	= tcp_v4_rcv,
		.err_handler	= tcp_v4_err,
	};
	if (inet_add_protocol(&net_hotdata.tcp_protocol, IPPROTO_TCP) < 0)
		pr_crit("%s: Cannot add TCP protocol\n", __func__);

	ip_init();
	arp_init();
	tcp_init();
	udp_init();

	/* 2) L2：以太网类型 -> ip_rcv，交给 __netif_receive_skb_core 调用 */
	dev_add_pack(&ip_packet_type);
	return 0;
}
```

`inet_add_protocol` 与 `dev_add_pack` 对应两个不同的分发层：

```c
// net/ipv4/protocol.c
int inet_add_protocol(const struct net_protocol *prot, unsigned char protocol)
{
	return !cmpxchg((const struct net_protocol **)&inet_protos[protocol],
			NULL, prot) ? 0 : -1;
}

// net/core/dev.c（节选）
void dev_add_pack(struct packet_type *pt)
{
	struct list_head *head = ptype_head(pt);

	spin_lock(&ptype_lock);
	list_add_rcu(&pt->list, head);
	spin_unlock(&ptype_lock);
}
```

- `inet_protos[]` 按 **IP 协议号**索引，入口在 `ip_protocol_deliver_rcu`：1 是 ICMP、6 是 TCP、17 是 UDP；
- `ptype_base[]` 按 **以太网类型 / `ETH_P_ALL`** 索引，入口在 `__netif_receive_skb_core`：`ETH_P_IP` 找到 `ip_rcv`，`ETH_P_ALL` 是 `tcpdump` / raw socket 的抓包点。

## NIC Driver Initialization

网卡驱动通过 `module_init` 注册一个 PCI 驱动；PCI 总线枚举到匹配的 Vendor / Device ID 后就调用 `probe`：

```c
// drivers/net/ethernet/intel/igb/igb_main.c (Linux v7.2.7，节选)
static struct pci_driver igb_driver = {
	.name     = igb_driver_name,
	.id_table = igb_pci_tbl,
	.probe    = igb_probe,
	.remove   = igb_remove,
	.shutdown = igb_shutdown,
};

static int __init igb_init_module(void)
{
	int ret = pci_register_driver(&igb_driver);
	return ret;
}
module_init(igb_init_module);
```

### probe

`igb_probe` 要先让 PCI 设备可用，再创建 `net_device` 并把驱动操作挂上去：

```c
// drivers/net/ethernet/intel/igb/igb_main.c (Linux v7.2.7，节选)
static int igb_probe(struct pci_dev *pdev, const struct pci_device_id *ent)
{
	struct net_device *netdev;
	struct igb_adapter *adapter;

	pci_enable_device_mem(pdev);
	dma_set_mask_and_coherent(&pdev->dev, DMA_BIT_MASK(64));
	pci_request_mem_regions(pdev, igb_driver_name);
	pci_set_master(pdev);

	netdev = alloc_etherdev_mq(sizeof(struct igb_adapter),
				   IGB_MAX_TX_QUEUES);
	SET_NETDEV_DEV(netdev, &pdev->dev);

	adapter = netdev_priv(netdev);
	adapter->netdev = netdev;
	adapter->pdev = pdev;

	netdev->netdev_ops = &igb_netdev_ops;
	igb_set_ethtool_ops(netdev);
	netdev->watchdog_timeo = 5 * HZ;

	/* 读取 MAC、设置 features、复位硬件 …… */
	strcpy(netdev->name, "eth%d");
	register_netdev(netdev);
	netif_carrier_off(netdev);
	return 0;
}
```

`probe` 结束时接口只是**注册成功**，还处于 DOWN 状态；`register_netdev` 让 `eth0` 出现在 `ip link` 里，但并不会自动执行 `ndo_open`。真正的资源分配发生在下一节。

```c
// 驱动能力通过 net_device_ops 暴露给内核
static const struct net_device_ops igb_netdev_ops = {
	.ndo_open		= igb_open,
	.ndo_stop		= igb_close,
	.ndo_start_xmit		= igb_xmit_frame,
	.ndo_get_stats64	= igb_get_stats64,
	.ndo_set_rx_mode	= igb_set_rx_mode,
	.ndo_change_mtu		= igb_change_mtu,
	.ndo_tx_timeout		= igb_tx_timeout,
	/* 省略 VLAN / ioctl / SRIOV 等回调 */
};
```

## Bring Up the Network Card

当用户态执行 `ip link set dev eth0 up`（或内核在注册时主动拉起接口），网络核心会调用 `dev_open -> ndo_open`。对 igb 来说就是 `igb_open -> __igb_open`，其中 `igb_open()` 只是 `return __igb_open(netdev, false);`：

```c
// drivers/net/ethernet/intel/igb/igb_main.c (Linux v7.2.7，节选)
static int __igb_open(struct net_device *netdev, bool resuming)
{
	struct igb_adapter *adapter = netdev_priv(netdev);
	struct napi_struct *napi;
	int err, i;

	if (!resuming)
		pm_runtime_get_sync(&adapter->pdev->dev);
	netif_carrier_off(netdev);

	/* 1) 分配 TX / RX Ring 与描述符 */
	err = igb_setup_all_tx_resources(adapter);
	if (err)
		goto err_setup_tx;

	err = igb_setup_all_rx_resources(adapter);
	if (err)
		goto err_setup_rx;

	igb_power_up_link(adapter);
	igb_configure(adapter);

	/* 2) 申请 MSI-X / MSI / legacy IRQ */
	err = igb_request_irq(adapter);
	if (err)
		goto err_req_irq;

	/* 3) 告诉协议栈真实的队列数，并启用 NAPI */
	netif_set_real_num_tx_queues(adapter->netdev, adapter->num_tx_queues);
	netif_set_real_num_rx_queues(adapter->netdev, adapter->num_rx_queues);

	for (i = 0; i < adapter->num_q_vectors; i++) {
		napi = &adapter->q_vector[i]->napi;
		napi_enable(napi);
		igb_set_queue_napi(adapter, i, napi);
	}

	igb_irq_enable(adapter);
	netif_tx_start_all_queues(netdev);
	schedule_work(&adapter->watchdog_task);
	return 0;

	/* 省略对称的错误回滚路径 */
}
```

> [!IMPORTANT]
>
> 顺序不能反：在 `igb_request_irq` 之前必须先 `igb_configure` 好 Ring / 清理逻辑，否则 `DEBUG_SHIRQ` 之类场景下"中断先到、驱动还没准备好"会访问未初始化的队列。同理，`napi_enable` 必须在中断正式打开之前完成。

### setup descriptors

`igb_setup_tx_resources` 清楚地展示了一个 Ring 的组成：**软件记账数组** `tx_buffer_info[]` 与**硬件 DMA 描述符数组** `tx_desc[]`，后者必须是一致性 DMA 内存（网卡与 CPU 同时看到）：

```c
// drivers/net/ethernet/intel/igb/igb_main.c (Linux v7.2.7，节选)
int igb_setup_tx_resources(struct igb_ring *tx_ring)
{
	struct device *dev = tx_ring->dev;
	int size = sizeof(struct igb_tx_buffer) * tx_ring->count;

	tx_ring->tx_buffer_info = vmalloc(size);
	if (!tx_ring->tx_buffer_info)
		goto err;

	tx_ring->size = tx_ring->count * sizeof(union e1000_adv_tx_desc);
	tx_ring->size = ALIGN(tx_ring->size, 4096);

	tx_ring->desc = dma_alloc_coherent(dev, tx_ring->size,
					   &tx_ring->dma, GFP_KERNEL);
	if (!tx_ring->desc)
		goto err;

	tx_ring->next_to_use = 0;
	tx_ring->next_to_clean = 0;
	return 0;
err:
	vfree(tx_ring->tx_buffer_info);
	return -ENOMEM;
}
```

RX 侧结构对称：`rx_buffer_info[]` 记录 skb / page 的归属，`rx_desc[]` 给网卡写 DMA 地址、长度、校验和与状态。Ring 大小可以通过 `ethtool -g eth0` 查看，`ethtool -S eth0` 里的 `rx_missed_errors`、`rx_no_buffer_count` 反映 Ring 跟不上。

### register_irq

`igb_request_irq` 优先走 MSI-X；每个 `q_vector` 绑定一条中断，并把 NAPI 实例和 IRQ 关联起来。失败时会释放已申请的 MSI-X 向量，回退到 MSI，再回退到 legacy shared IRQ：

```c
// drivers/net/ethernet/intel/igb/igb_main.c (Linux v7.2.7，节选)
static int igb_request_irq(struct igb_adapter *adapter)
{
	struct net_device *netdev = adapter->netdev;
	struct pci_dev *pdev = adapter->pdev;
	int err = 0;

	if (adapter->flags & IGB_FLAG_HAS_MSIX) {
		err = igb_request_msix(adapter);
		if (!err)
			goto request_done;

		/* 回退 MSI：释放 Ring，重新分配中断方案 */
		igb_free_all_tx_resources(adapter);
		igb_free_all_rx_resources(adapter);
		igb_clear_interrupt_scheme(adapter);
		igb_init_interrupt_scheme(adapter, false);
		igb_setup_all_tx_resources(adapter);
		igb_setup_all_rx_resources(adapter);
		igb_configure(adapter);
	}

	if (adapter->flags & IGB_FLAG_HAS_MSI) {
		err = request_irq(adapter->pdev->irq, igb_intr_msi, 0,
				  adapter->netdev->name, adapter);
		if (!err)
			goto request_done;
	}

	err = request_irq(adapter->pdev->irq, igb_intr, IRQF_SHARED,
			  adapter->netdev->name, adapter);
request_done:
	return err;
}
```

真正注册每条队列中断的位置在 `igb_request_msix`：第一条向量给"其他"事件，其余向量依次给每个 `q_vector`，handler 是 `igb_msix_ring`，并把向量记录到 NAPI：

```c
// drivers/net/ethernet/intel/igb/igb_main.c (Linux v7.2.7，节选)
err = request_irq(adapter->msix_entries[vector].vector,
		  igb_msix_ring, 0, q_vector->name, q_vector);
if (err)
	goto err_free;

netif_napi_set_irq(&q_vector->napi,
		   adapter->msix_entries[vector].vector);
```

NAPI 实例本身是在更早的 `igb_alloc_q_vector` 里创建的，`igb_poll` 同时负责回收 TX 完成和收割 RX：

```c
// drivers/net/ethernet/intel/igb/igb_main.c (Linux v7.2.7，节选)
netif_napi_add_config(adapter->netdev, &q_vector->napi, igb_poll, v_idx);
```

## From UP to the First Packet

接口 UP 之后，数据路径才真正接上主线：

1. `netif_tx_start_all_queues()` 打开发送队列，发送侧可以进入 [network 的 Egress](/docs/CS/OS/Linux/net/network.md?id=egress)；
2. `watchdog_task` 周期性检查链路；链路 up 后 `netif_carrier_on()` 才会让路由与 qdisc 认为接口可用；
3. 第一个包到达网卡 → `igb_msix_ring()` → `napi_schedule()` → `NET_RX_SOFTIRQ` → `net_rx_action()` → `igb_poll()`；
4. 之后与 [network 的 Ingress](/docs/CS/OS/Linux/net/network.md?id=ingress) 完全重合，收到包后由 `ip_rcv` 接手，或由 `igb_xmit_frame` 从发送侧发出。

一个常被忽略的事实：**`probe` 成功不等于网卡能用**。`probe` 只完成 PCI 与 `net_device` 注册；没有 `ip link set up` 就没有 Ring、没有 IRQ、没有 `napi_enable`，抓包自然什么都看不到。

## Troubleshooting Checklist

| 现象 | 可能卡在哪 | 先看什么 |
| --- | --- | --- |
| `ip link` 看不到网卡 | 驱动没加载 / PCI 未匹配 / `probe` 失败 | `lspci -k`、`dmesg`、`modprobe igb` |
| 网卡在但状态 DOWN | 没执行 `ip link set up`，或 `ndo_open` 失败 | `ip link`、`dmesg`、`ethtool eth0` |
| UP 了但收不到包 | IRQ 没申请 / NAPI 没 enable / 中断亲和性 | `cat /proc/interrupts`、`ip -s link`、`ethtool -S eth0` |
| 小流量通、大流量丢 | Ring 太小、队列数不足或 RSS 不均 | `ethtool -g eth0`、`ethtool -l eth0`、`/proc/net/softnet_stat` |
| 发包直接报错或超时 | TX 队列没启动 / link down / qdisc 丢弃 | `ip -s link`、`tc -s qdisc`、`dmesg` |
| 接口 resuming 后异常 | 挂起恢复路径没重新配置 Ring / IRQ | 检查 `__igb_open(..., true)` 与 `igb_resume` |

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [network 主线](/docs/CS/OS/Linux/net/network.md) — Egress / Ingress / 本地回环
- [NAPI](/docs/CS/OS/Linux/net/NAPI.md) — `napi_struct`、budget、GRO、RPS
- [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md) — 发送队列与反压
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [Linux v7.2.7 source — net/core/dev.c、net/ipv4/af_inet.c、net/ipv4/protocol.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [Linux v7.2.7 source — drivers/net/ethernet/intel/igb/igb_main.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/?h=v7.2.7)
3. [Linux kernel documentation — networking](https://docs.kernel.org/networking/index.html)
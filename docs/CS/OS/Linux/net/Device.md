## Introduction

`BringUp.md` 讲完了“网卡怎样从 `register_netdevice()` 走到 `netifd`/`ip link set up`”，`NAPI.md` 讲完了“`napi_struct` 怎样被调度和轮询”。两者之间还缺一层：**驱动如何把硬件队列、DMA ring 和内核网络栈接起来**。

本页用 Linux v7.2.7 的通用网络设备模型回答三个问题：

1. **对象**：一个 `net_device` 到底带哪些队列、NAPI、ops，驱动私有数据放在哪；
2. **发送**：`dev_queue_xmit()` → qdisc → `dev_hard_start_xmit()` → `ndo_start_xmit()` 的完整交接，以及队列停/唤醒；
3. **接收**：硬件中断 → `napi_schedule()` → `napi->poll()` → `napi_gro_receive()` → `netif_receive_skb()`，以及 watchdog/reset、ethtool 诊断入口。

> 本页不绑定某家网卡型号；示例以通用 core 代码为准，厂商驱动只是在 `ndo_start_xmit` / `poll` 里填自己的 DMA ring 操作。XDP 挂载点见 [modern/XDP](/docs/CS/OS/Linux/net/modern/XDP.md)，offload 细节见 [Offload](/docs/CS/OS/Linux/net/Offload.md)。

<figure>

![网络设备驱动数据面](../img/linux-net-device-path.svg)

</figure>

<p style="text-align: center;">图 1. 网络设备驱动数据面：发送从 qdisc 交到 `ndo_start_xmit()`，接收从 MSI-X 中断进入 `napi->poll()`，两者在 `netif_receive_skb()` 与 `dev_queue_xmit()` 处与协议栈汇合。</p>

## Object Model: net_device, Queues and NAPI

### The Device and Its Ops

`struct net_device` 是内核对“一张网络接口”的统一抽象：它既可能是物理网卡，也可能是 veth、bridge、bond、VLAN、tun。驱动通过 `net_device_ops` 提供生命周期与数据面回调，最核心的几个是：

```c
struct net_device_ops {
	int			(*ndo_init)(struct net_device *dev);
	void			(*ndo_uninit)(struct net_device *dev);
	int			(*ndo_open)(struct net_device *dev);
	int			(*ndo_stop)(struct net_device *dev);
	netdev_tx_t		(*ndo_start_xmit)(struct sk_buff *skb,
						  struct net_device *dev);
	netdev_features_t	(*ndo_features_check)(struct sk_buff *skb,
						      struct net_device *dev,
						      netdev_features_t features);
	u16			(*ndo_select_queue)(struct net_device *dev,
						    struct sk_buff *skb,
						    struct net_device *sb_dev);
	void			(*ndo_change_rx_flags)(struct net_device *dev,
						       int flags);
	void			(*ndo_set_rx_mode)(struct net_device *dev);
	int			(*ndo_set_rx_mode_async)(
					struct net_device *dev,
					struct netdev_hw_addr_list *uc,
					struct netdev_hw_addr_list *mc);
	void			(*ndo_work)(struct net_device *dev,
					    unsigned long events);
	int			(*ndo_set_mac_address)(struct net_device *dev,
						       void *addr);
	int			(*ndo_validate_addr)(struct net_device *dev);
	int			(*ndo_do_ioctl)(struct net_device *dev,
					        struct ifreq *ifr, int cmd);
	int			(*ndo_eth_ioctl)(struct net_device *dev,
						 struct ifreq *ifr, int cmd);
	int			(*ndo_siocbond)(struct net_device *dev,
						struct ifreq *ifr, int cmd);
	int			(*ndo_siocwandev)(struct net_device *dev,
						  struct if_settings *ifs);
	int			(*ndo_siocdevprivate)(struct net_device *dev,
						      struct ifreq *ifr,
						      void __user *data, int cmd);
	int			(*ndo_set_config)(struct net_device *dev,
					          struct ifmap *map);
	int			(*ndo_change_mtu)(struct net_device *dev,
						  int new_mtu);
	int			(*ndo_neigh_setup)(struct net_device *dev,
						   struct neigh_parms *);
	void			(*ndo_tx_timeout) (struct net_device *dev,
						   unsigned int txqueue);

	void			(*ndo_get_stats64)(struct net_device *dev,
						   struct rtnl_link_stats64 *storage);
```

- `ndo_init/ndo_uninit`：`register_netdevice()` 与注销时调用，负责校验、初始化私有数据；
- `ndo_open/ndo_stop`：对应 `ip link set up/down`，开中断、分配 ring、注册 NAPI、启动队列；`ndo_stop` 反向释放；
- `ndo_start_xmit`：**唯一发送数据面入口**，返回 `NETDEV_TX_OK`（SKB 所有权已交给驱动）或 `NETDEV_TX_BUSY`（未消费，qdisc 会重试）；
- `ndo_select_queue`：多队列选择，返回 TX queue 索引，通常由 skb 五元组 hash 或 XPS 决定；
- `ndo_tx_timeout`：watchdog 定时器发现队列长时间卡住时调用，触发 reset；
- `ndo_features_check` / `ndo_setup_tc`：offload 与 tc 卸载能力协商；
- `ndo_get_stats64`：ethtool / netlink 统计来源。

`net_device` 是驱动私有数据（`netdev_priv(dev)`）的“壳”。驱动 probe 时通过 `alloc_netdev_mqs(sizeof_priv, name, name_assign_type, setup, txqs, rxqs)` 一次性分配 `net_device + 私有区 + TX/RX 队列数组`，然后把 ring、DMA 地址、中断号、锁都放在私有区里。

### Queues: Multiple TX/RX Lanes

现代网卡是多队列的：

- **TX queue**（`struct netdev_queue`）：每个 queue 有自己的 qdisc（默认 `mq`/`fq_codel`）、`xmit_lock`、`trans_start`（watchdog 判据）、BQL 字节计数；`dev->num_tx_queues` 决定发送侧并行度。
- **RX queue**：通常与中断/NAPI/CPU 绑定，每个 queue 对应一个 `napi_struct` 或一组 NAPI；`dev->real_num_rx_queues` 运行时可变（ethtool `-L`）。
- **queue 与 CPU 映射**：RPS/XPS/RFS 决定把发包/收包放到哪个 CPU 的队列，详见 [Offload](/docs/CS/OS/Linux/net/Offload.md)。

发送侧一个很关键的设计：**`ndo_start_xmit()` 是“非阻塞、不可睡眠”的**。驱动要么把 SKB 放进 ring 并返回 `NETDEV_TX_OK`，要么发现 ring 满/锁竞争返回 `NETDEV_TX_BUSY` 由上层重试；它不能等待，也不能自己睡眠。这个约束决定了驱动要把“补 ring、回收描述符、唤醒队列”放到中断或 NAPI poll 里完成。

### NAPI: Interrupt Coalescing and Poll Budget

```c
struct napi_struct {
	/* This field should be first or softnet_data.backlog needs tweaks. */
	unsigned long		state;
	/* The poll_list must only be managed by the entity which
	 * changes the state of the NAPI_STATE_SCHED bit.  This means
	 * whoever atomically sets that bit can add this napi_struct
	 * to the per-CPU poll_list, and whoever clears that bit
	 * can remove from the list right before clearing the bit.
	 */
	struct list_head	poll_list;

	int			weight;
	u32			defer_hard_irqs_count;
	int			(*poll)(struct napi_struct *, int);
#ifdef CONFIG_NETPOLL
	/* CPU actively polling if netpoll is configured */
	int			poll_owner;
#endif
	/* CPU on which NAPI has been scheduled for processing */
	int			list_owner;
	struct net_device	*dev;
	struct sk_buff		*skb;
	struct gro_node		gro;
	struct hrtimer		timer;
	/* all fields past this point are write-protected by netdev_lock */
	struct task_struct	*thread;
	unsigned long		gro_flush_timeout;
	unsigned long		irq_suspend_timeout;
	u32			defer_hard_irqs;
	/* control-path-only fields follow */
	u32			napi_id;
	struct list_head	dev_list;
	struct hlist_node	napi_hash_node;
	int			irq;
	struct irq_affinity_notify notify;
	int			napi_rmap_idx;
	int			index;
	struct napi_config	*config;
};
```

关键字段：

- `state`：位掩码，`NAPI_STATE_SCHED` 表示已在 poll_list；`NAPI_STATE_DISABLE` 表示正在禁用，`NAPI_STATE_MISSED` 用于避免中断丢失；
- `weight`：每次 poll 最多处理多少个包，默认 64；它影响 `net_rx_action()` 的预算与公平性；
- `poll`：驱动实现的收包函数，参数是预算，返回实际处理包数；
- `dev`：归属设备；`napi_id`：busy poll / AF_XDP 定位 NAPI 的 ID；
- `gro`：GRO 状态；`timer`：IRQ 暂停/busy poll 相关。

注册与启停 API 在新版本里带有锁语义：

```c
void netif_napi_add_weight_locked(struct net_device *dev,
				  struct napi_struct *napi,
				  int (*poll)(struct napi_struct *, int),
				  int weight)
{
	netdev_assert_locked(dev);
	if (WARN_ON(test_and_set_bit(NAPI_STATE_LISTED, &napi->state)))
		return;

	INIT_LIST_HEAD(&napi->poll_list);
	INIT_HLIST_NODE(&napi->napi_hash_node);
	hrtimer_setup(&napi->timer, napi_watchdog, CLOCK_MONOTONIC, HRTIMER_MODE_REL_PINNED);
	gro_init(&napi->gro);
	napi->skb = NULL;
	napi->poll = poll;
	if (weight > NAPI_POLL_WEIGHT)
		netdev_err_once(dev, "%s() called with weight %d\n", __func__,
				weight);
	napi->weight = weight;
	napi->dev = dev;
#ifdef CONFIG_NETPOLL
	napi->poll_owner = -1;
#endif
	napi->list_owner = -1;
	set_bit(NAPI_STATE_SCHED, &napi->state);
	set_bit(NAPI_STATE_NPSVC, &napi->state);
	netif_napi_dev_list_add(dev, napi);

	/* default settings from sysfs are applied to all NAPIs. any per-NAPI
	 * configuration will be loaded in napi_enable
	 */
	napi_set_defer_hard_irqs(napi, READ_ONCE(dev->napi_defer_hard_irqs));
	napi_set_gro_flush_timeout(napi, READ_ONCE(dev->gro_flush_timeout));

	napi_get_frags_check(napi);
	/* Create kthread for this napi if dev->threaded is set.
	 * Clear dev->threaded if kthread creation failed so that
	 * threaded mode will not be enabled in napi_enable().
	 */
	if (napi_get_threaded_config(dev, napi))
		if (napi_kthread_create(napi))
			dev->threaded = NETDEV_NAPI_THREADED_DISABLED;
	netif_napi_set_irq_locked(napi, -1);
}
EXPORT_SYMBOL(netif_napi_add_weight_locked);

void napi_disable_locked(struct napi_struct *n)
{
	unsigned long val, new;

	might_sleep();
	netdev_assert_locked(n->dev);

	set_bit(NAPI_STATE_DISABLE, &n->state);

	val = READ_ONCE(n->state);
	do {
		while (val & (NAPIF_STATE_SCHED | NAPIF_STATE_NPSVC)) {
			usleep_range(20, 200);
			val = READ_ONCE(n->state);
		}

		new = val | NAPIF_STATE_SCHED | NAPIF_STATE_NPSVC;
		new &= ~(NAPIF_STATE_THREADED |
			 NAPIF_STATE_THREADED_BUSY_POLL |
			 NAPIF_STATE_PREFER_BUSY_POLL);
	} while (!try_cmpxchg(&n->state, &val, new));

	hrtimer_cancel(&n->timer);

	if (n->config)
		napi_save_config(n);
	else
		napi_hash_del(n);

	clear_bit(NAPI_STATE_DISABLE, &n->state);
}
EXPORT_SYMBOL(napi_disable_locked);

/**
 * napi_disable() - prevent NAPI from scheduling
 * @n: NAPI context
 *
 * Stop NAPI from being scheduled on this context.
 * Waits till any outstanding processing completes.
 * Takes netdev_lock() for associated net_device.
 */
void napi_disable(struct napi_struct *n)
{
	netdev_lock(n->dev);
	napi_disable_locked(n);
	netdev_unlock(n->dev);
}
EXPORT_SYMBOL(napi_disable);

void napi_enable_locked(struct napi_struct *n)
{
	unsigned long new, val = READ_ONCE(n->state);

	if (n->config)
		napi_restore_config(n);
	else
		napi_hash_add(n);

	do {
		BUG_ON(!test_bit(NAPI_STATE_SCHED, &val));

		new = val & ~(NAPIF_STATE_SCHED | NAPIF_STATE_NPSVC);
		if (n->dev->threaded && n->thread)
			new |= NAPIF_STATE_THREADED;
	} while (!try_cmpxchg(&n->state, &val, new));
}
EXPORT_SYMBOL(napi_enable_locked);

/**
 * napi_enable() - enable NAPI scheduling
 * @n: NAPI context
 *
 * Enable scheduling of a NAPI instance.
 * Must be paired with napi_disable().
 * Takes netdev_lock() for associated net_device.
 */
void napi_enable(struct napi_struct *n)
{
	netdev_lock(n->dev);
	napi_enable_locked(n);
	netdev_unlock(n->dev);
}
EXPORT_SYMBOL(napi_enable);

/* Must be called in process context */
void __netif_napi_del_locked(struct napi_struct *napi)
{
	netdev_assert_locked(napi->dev);

	if (!test_and_clear_bit(NAPI_STATE_LISTED, &napi->state))
		return;

	/* Make sure NAPI is disabled (or was never enabled). */
	WARN_ON(!test_bit(NAPI_STATE_SCHED, &napi->state));

	if (test_and_clear_bit(NAPI_STATE_HAS_NOTIFIER, &napi->state))
```

注意 `netif_napi_add_weight_locked()` 现在是 `_locked` 版本，调用方必须持有 `netdev_lock()`（旧代码里的 `netif_napi_add()` 是一层包装）。驱动在 `ndo_open` 里 `napi_enable()`，在 `ndo_stop` 里先 `napi_disable()` 再释放 ring；顺序反了会导致中断到达时 poll 仍访问已释放的 ring。

## Transmit Path: From qdisc to Descriptor Ring

发送主链是：

```
tcp/udp -> ip_output -> dev_queue_xmit()
  -> __dev_queue_xmit() -> qdisc enqueue -> qdisc dequeue
  -> dev_hard_start_xmit() -> xmit_one() -> ndo_start_xmit()
  -> 驱动把 skb 数据 DMA 进 TX ring，写 doorbell
  -> TX completion 中断/NAPI 回收 descriptor，netdev_tx_completed_queue()
```

core 的最后一公里：

```c
static int xmit_one(struct sk_buff *skb, struct net_device *dev,
		    struct netdev_queue *txq, bool more)
{
	unsigned int len;
	int rc;

	if (dev_nit_active_rcu(dev))
		dev_queue_xmit_nit(skb, dev);

	len = skb->len;
	trace_net_dev_start_xmit(skb, dev);
	rc = netdev_start_xmit(skb, dev, txq, more);
	trace_net_dev_xmit(skb, rc, dev, len);

	return rc;
}

struct sk_buff *dev_hard_start_xmit(struct sk_buff *first, struct net_device *dev,
				    struct netdev_queue *txq, int *ret)
{
	struct sk_buff *skb = first;
	int rc = NETDEV_TX_OK;

	while (skb) {
		struct sk_buff *next = skb->next;

		skb_mark_not_on_list(skb);
		rc = xmit_one(skb, dev, txq, next != NULL);
		if (unlikely(!dev_xmit_complete(rc))) {
			skb->next = next;
			goto out;
		}

		skb = next;
		if (netif_tx_queue_stopped(txq) && skb) {
			rc = NETDEV_TX_BUSY;
			break;
		}
	}

out:
	*ret = rc;
	return skb;
}

static struct sk_buff *validate_xmit_vlan(struct sk_buff *skb,
					  netdev_features_t features)
{
	if (skb_vlan_tag_present(skb) &&
	    !vlan_hw_offload_capable(features, skb->vlan_proto))
		skb = __vlan_hwaccel_push_inside(skb);
	return skb;
}

int skb_csum_hwoffload_help(struct sk_buff *skb,
			    const netdev_features_t features)
{
	if (unlikely(skb_csum_is_sctp(skb)))
		return !!(features & NETIF_F_SCTP_CRC) ? 0 :
			skb_crc32c_csum_help(skb);

	if (features & NETIF_F_HW_CSUM)
		return 0;

	if (features & (NETIF_F_IP_CSUM | NETIF_F_IPV6_CSUM)) {
		if (vlan_get_protocol(skb) == htons(ETH_P_IPV6) &&
		    skb_network_header_len(skb) != sizeof(struct ipv6hdr))
			goto sw_checksum;

		switch (skb->csum_offset) {
		case offsetof(struct tcphdr, check):
		case offsetof(struct udphdr, check):
			return 0;
		}
	}

sw_checksum:
	return skb_checksum_help(skb);
}
EXPORT_SYMBOL(skb_csum_hwoffload_help);

/* Checks if this SKB belongs to an HW offloaded socket
 * and whether any SW fallbacks are required based on dev.
 * Check decrypted mark in case skb_orphan() cleared socket.
 */
static struct sk_buff *sk_validate_xmit_skb(struct sk_buff *skb,
					    struct net_device *dev)
{
```

`xmit_one()` 做了三件事：

1. 调 `netdev_start_xmit()`，内部通过 `netdev_ops->ndo_start_xmit(skb, dev)`；
2. 若返回 `NETDEV_TX_OK`，调用 `dev_queue_xmit_nit()` 给 AF_PACKET 抓包（tcpdump 在这里看到发出方向）；
3. 如果 `netif_needs_gso()`，在进驱动前做 `skb_gso_segment()`，按 MTU 切成普通段（详见 [Offload](/docs/CS/OS/Linux/net/Offload.md)）。

`dev_hard_start_xmit()` 支持“一串 SKB”（`list`）批量下发，目的是让 GSO 分段后的多个段一次进驱动，减少 doorbell 次数。

### Queue Stop and Wakeup: Backpressure

驱动 ring 满时不能无限接收，它调用：

- `netif_tx_stop_queue(txq)` / `netif_tx_stop_all_queues(dev)`：把队列置为停止，qdisc 不再 dequeue 给它；
- 回收了足够 TX descriptor 后，在 TX completion 中调用 `netif_tx_wake_queue(txq)` 重新唤醒。

这就是 `NETDEV_TX_BUSY` 与队列停止的分工：单次 `ndo_start_xmit` 发现消费失败返回 `NETDEV_TX_BUSY`（通常意味着要重新调度 qdisc）；如果 ring 持续满，驱动提前 `netif_tx_stop_queue`，避免每次都被 qdisc 白调一遍。`txq->trans_start` 在每次成功发送时更新，watchdog 据此判断“队列是否长时间没进展”。

## Receive Path: From MSI-X to NAPI Poll

物理网卡的 RX 路径：

```
MSI-X 中断 -> 驱动硬中断处理（napi_schedule_prep + __napi_schedule）
  -> softirq NET_RX_SOFTIRQ -> net_rx_action()
  -> napi->poll(budget) -> 驱动从 RX ring 取 descriptor
  -> DMA 同步/映射 -> build_skb / napi_alloc_skb / page pool
  -> napi_gro_receive()（GRO 合并）
  -> napi_complete_done() -> netif_receive_skb() -> 协议栈
```

驱动 `poll` 的典型骨架：

1. 读取 ring 的 head/tail 与完成状态，计算可处理 descriptor 数；
2. 对每个完成 descriptor：`dma_unmap_single/page()` 解除 DMA 映射，取 buffer 构造 SKB（小包常用 page pool 的 `build_skb`，大包用 `napi_alloc_skb` + page frag）；
3. 设置 `skb->dev`、`skb->protocol`（从 descriptor 或以太网头解析）、`skb->hash` / RSS 信息；
4. 调 `napi_gro_receive(napi, skb)` 或直接 `netif_receive_skb()`；
5. 处理完预算内包数后，若没有更多工作，`napi_complete_done(napi, work_done)` 并重新开中断；
6. 若仍有包但达到 budget，直接返回 work_done，`net_rx_action()` 会把该 NAPI 重新排入 softirq，绝不能在 poll 中死循环。

> 中断合并（interrupt coalescing）与 NAPI budget 共同决定延迟/吞吐：ethtool `-C rx-usecs` 调大减少中断次数但增加延迟；`net.core.netdev_budget` 调大让一次 `net_rx_action` 处理更多包，但可能拉高 softirq CPU 占用。

## Driver Lifecycle: Probe, Open, Reset, Watchdog

### Probe and Registration

`probe()` 一般执行：

1. `pci_enable_device()` / 映射 BAR、申请 MSI-X 向量；
2. `alloc_netdev_mqs(sizeof(struct my_priv), "eth%d", NET_NAME_ENUM, my_setup, txqs, rxqs)`；`my_setup()` 里填 `netdev_ops`、`ethtool_ops`、`features`、`watchdog_timeo`；
3. `register_netdevice(dev)`：设置名字、MAC、netns、下发 `NETDEV_REGISTER` notifier，设备进入存在但未 up 状态；
4. ring/NAPI 通常延迟到 `ndo_open()` 才真正分配和启用，这样 `ip link set down` 能释放 DMA 内存。

### Watchdog and Reset

每个 TX queue 有 `trans_start`，设备有 `watchdog_timeo` 定时器。`dev_watchdog()` 在定时器到期时：

```c
static void dev_watchdog(struct timer_list *t)
{
	struct net_device *dev = timer_container_of(dev, t, watchdog_timer);
	bool release = true;

	spin_lock(&dev->tx_global_lock);
	if (!qdisc_tx_is_noop(dev)) {
		if (netif_device_present(dev) &&
		    netif_running(dev) &&
		    netif_carrier_ok(dev)) {
			unsigned int timedout_ms = 0;
			unsigned int i;
			unsigned long trans_start;
			unsigned long oldest_start = jiffies;

			for (i = 0; i < dev->num_tx_queues; i++) {
				struct netdev_queue *txq;

				txq = netdev_get_tx_queue(dev, i);
				if (!netif_xmit_stopped(txq))
					continue;

				/* Paired with WRITE_ONCE() + smp_mb...() in
				 * netdev_tx_sent_queue() and netif_tx_stop_queue().
				 */
				smp_mb();
				trans_start = READ_ONCE(txq->trans_start);

				if (time_after(jiffies, trans_start + dev->watchdog_timeo)) {
					timedout_ms = jiffies_to_msecs(jiffies - trans_start);
					atomic_long_inc(&txq->trans_timeout);
					break;
				}
				if (time_after(oldest_start, trans_start))
					oldest_start = trans_start;
			}

			if (unlikely(timedout_ms)) {
				trace_net_dev_xmit_timeout(dev, i);
				netdev_crit(dev, "NETDEV WATCHDOG: CPU: %d: transmit queue %u timed out %u ms\n",
					    raw_smp_processor_id(),
					    i, timedout_ms);
				netif_freeze_queues(dev);
				dev->netdev_ops->ndo_tx_timeout(dev, i);
				netif_unfreeze_queues(dev);
			}
			spin_lock(&dev->watchdog_lock);
			mod_timer(&dev->watchdog_timer,
				  round_jiffies(oldest_start +
						dev->watchdog_timeo));
			release = false;
			spin_unlock(&dev->watchdog_lock);
		}
	}
	spin_unlock(&dev->tx_global_lock);

	spin_lock(&dev->watchdog_lock);
	if (timer_pending(&dev->watchdog_timer))
		release = false;
	if (release && dev->watchdog_ref_held) {
		netdev_put(dev, &dev->watchdog_dev_tracker);
		dev->watchdog_ref_held = false;
	}
	spin_unlock(&dev->watchdog_lock);
}

void netdev_watchdog_up(struct net_device *dev)
{
```

逻辑是：如果队列处于停止状态（或没停止但长时间没有任何发送进展），且距离 `trans_start` 超过超时阈值，则打印 `NETDEV WATCHDOG`、递增 `tx_timeout_count`、调用驱动 `ndo_tx_timeout(dev, txqueue)`；驱动通常执行硬件 reset、重新初始化 ring、唤醒队列。如果驱动没提供 `ndo_tx_timeout`，watchdog 会直接 `dev_deactivate()` 再 `dev_activate()` 重置 qdisc。

### ethtool: The Driver's Diagnostic Surface

`ethtool_ops` 是驱动向用户态暴露能力的窗口：

- `get_drvinfo` / `get_link_ksettings` / `get_ringparam` / `get_channels`：查询固件、链路速率、ring 大小、队列数；
- `get_ethtool_stats` / `get_sset_count`：网卡私有统计（丢包、CRC、流控、队列暂停）；
- `get_coalesce` / `set_coalesce`：中断合并参数；
- `get_rxfh` / `set_rxfh`：RSS key 与 indirection table；
- `set_features`：协商 TSO/GSO/GRO/checksum 等 offload 开关（配合 `netdev_features_t`）；
- `self_test` / `reset`：自检与手动 reset。

## Common Pitfalls

- **把 `ndo_start_xmit()` 当阻塞函数**：在里面 `msleep`、`mutex_lock` 或等待 DMA completion 会导致 softirq 卡死；
- **NAPI 顺序错误**：`ndo_stop` 未先 `napi_disable()` 就 `free_irq`/释放 ring，中断可能落到已释放内存；
- **忘记 `napi_complete_done()`**：poll 返回后 NAPI 仍处于 scheduled 状态，不会再收中断，表现为“网卡不收包”；
- **TX queue 停止后不唤醒**：ring 满调用 `netif_tx_stop_queue()`，completion 没调 `netif_tx_wake_queue()`，队列永久卡住，watchdog 随后报 `NETDEV WATCHDOG`；
- **用 `netif_rx()` 绕过 NAPI**：旧驱动在硬中断里直接 `netif_rx()` 会把压力转给 backlog，失去 NAPI 合并与预算控制，现代驱动应使用 NAPI poll；
- **`ndo_start_xmit` 返回 `NETDEV_TX_OK` 但没真正消费 SKB 所有权**：驱动必须负责最终 `dev_kfree_skb()` 或在 completion 中释放，否则内存泄漏/双重释放。

## Observation and Commands

```bash
# 队列、ring、中断合并、offload 状态
ethtool -l eth0
ethtool -g eth0
ethtool -c eth0
ethtool -k eth0
ethtool -S eth0 | head -40

# 队列与总线信息、驱动
ethtool -i eth0
lspci -vvv -s "$(ethtool -i eth0 | awk '/bus-info/{print $2}')" | grep -E 'MSI-X|Interrupt|LnkSta'

# NAPI/softirq/队列统计
cat /proc/net/softnet_stat
nstat -az | grep -E 'drop|backlog|softnet'
cat /sys/class/net/eth0/queues/tx-0/trans_start 2>/dev/null

# 查看 watchdog 与 reset 记录
dmesg | grep -iE 'NETDEV WATCHDOG|tx_timeout|link is (up|down)|reset'
```

读 `/proc/net/softnet_stat` 的列（从左到右）：processed、dropped、time_squeeze、CPU busy、received_rps 等；第二列持续增长表示 backlog 满（`net.core.netdev_max_backlog`），第三列增长表示 `net_rx_action` 预算耗尽（time_squeeze），通常和 NAPI budget / softirq 调度有关。

## Relationship with Other Notes

- **[BringUp](/docs/CS/OS/Linux/net/BringUp.md)**：设备注册、netdev notifier、`ndo_open` 上电流程；本页从 `ndo_open` 之后继续。
- **[NAPI](/docs/CS/OS/Linux/net/NAPI.md)**：`napi_struct` 调度、softirq、budget 与休眠/唤醒；本页补充驱动侧 ring 与 DX 交接。
- **[Offload](/docs/CS/OS/Linux/net/Offload.md)**：TSO/GSO/GRO/校验和/RPS/RFS/XPS 与 `ndo_features_check`。
- **[SKB](/docs/CS/OS/Linux/net/SKB.md)**：`build_skb()`、page pool、frags 与 clone 语义。
- **[modern/XDP](/docs/CS/OS/Linux/net/modern/XDP.md)**：驱动在 RX ring 之前挂 XDP 程序的位置。

## Links

- [BringUp](/docs/CS/OS/Linux/net/BringUp.md)
- [NAPI](/docs/CS/OS/Linux/net/NAPI.md)
- [Offload](/docs/CS/OS/Linux/net/Offload.md)
- [SKB](/docs/CS/OS/Linux/net/SKB.md)
- [network](/docs/CS/OS/Linux/net/network.md)

## References

- Linux v7.2.7: `include/linux/netdevice.h`, `net/core/dev.c`, `net/sched/sch_generic.c`, `include/linux/ethtool.h`
- [Linux kernel documentation: NAPI](https://docs.kernel.org/networking/napi.html)
- [Linux kernel documentation: Network device drivers](https://docs.kernel.org/networking/device_drivers/index.html)

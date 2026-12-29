## Introduction

`modern.md` 先把 XDP、AF_XDP 与 eBPF 网络挂点放在同一张图里对照；本页展开其中最靠前的一段：**包还在驱动的 RX ring 缓冲里、尚未分配 `skb` 时，XDP 程序已经能决定它的命运**。AF_XDP 则把这个位置再往前推一步——让用户态进程直接拥有队列的 ring。

读本页前记住一个不等式：

```
native XDP（xdp_buff，零 skb） < generic XDP（已有 skb） < tc eBPF（skb） < socket/cgroup eBPF（sock）
```

越靠左越便宜，能访问的状态越少。**钩子位置决定数据结构，数据结构决定你能做什么**。

<figure>

![XDP 挂载点与数据形态](../../img/linux-net-xdp-hooks.svg)

</figure>

<p style="text-align: center;">图 1. XDP/AF_XDP/tc 的挂载点：native XDP 在驱动 RX ring 与 skb 分配之间，AF_XDP 通过 UMEM + 四环共享同一队列，generic XDP 与 tc 则运行在 skb 已经形成之后。</p>

## Where XDP Runs

### The xdp_buff: No skb, Just a Frame

v7.2.7 的 `xdp_buff` 是 XDP 程序唯一能拿到的包描述：

```c
struct xdp_buff {
	void *data;
	void *data_end;
	void *data_meta;
	void *data_hard_start;
	struct xdp_rxq_info *rxq;
	struct xdp_txq_info *txq;

	union {
		struct {
			/* frame size to deduce data_hard_end/tailroom */
			u32 frame_sz;
			/* supported values defined in xdp_buff_flags */
			u32 flags;
		};

#ifdef __LITTLE_ENDIAN
		/* Used to micro-optimize xdp_init_buff(), don't use directly */
		u64 frame_sz_flags_init;
#endif
	};
};
```

- `data` / `data_end`：当前可读的包头区间，程序可以 `bpf_xdp_adjust_head()` 在 headroom 内前后移动（改包头），或 `bpf_xdp_adjust_tail()` 扩缩尾部；
- `data_meta`：预留给元数据（如 metadata 区）的指针，`xdp_buff_set_meta()` 使用；
- `data_hard_start` / `frame_sz`：这个缓冲所在页/帧的真实边界，越界操作只能 `XDP_DROP`；
- `rxq` / `txq`：队列信息，驱动可据此取 queue id、mem 信息，XDP 程序可读 `rxq->queue_index` 做 per-queue 分流；
- `flags`：`XDP_FLAGS_HAS_FRAGS` 表示包是多段（非线性）帧，需要 `xdp_buff_has_frags()` 判断后通过 `bpf_xdp_frags_*` helper 访问。

和 `skb` 对比，XDP 上下文里没有：

- 没有 `skb_shared_info`、没有 `sk_buff` 头、没有 socket、没有路由表项、没有 netfilter 钩子；
- 没有 `sk_buff` 的 clone/dataref 机制；跨 CPU/设备转发靠 `xdp_frame`（把 `xdp_buff` 的页信息压缩成帧头，放到目标设备的 TX ring）；
- 没有睡眠能力：程序运行在驱动 NAPI poll 的 softirq 上下文，拿不到进程上下文，`bpf_ktime_get_ns()`、`bpf_map_lookup_elem()` 等无睡眠 helper 可用，会睡眠的 helper 会被 verifier 拒绝。

### Verdicts and What Happens After

XDP 程序返回一个 `enum xdp_action`：

| 返回值 | 含义 | 典型实现 |
| :-- | :-- | :-- |
| `XDP_ABORTED` | 程序出错/主动中止，视为丢弃并触发 tracepoint | 调试用，正常不应出现 |
| `XDP_DROP` | 立即丢弃，回收 page 到 page_pool | DDoS 清洗、非法源地址过滤 |
| `XDP_PASS` | 交给内核协议栈：构造 skb → `napi_gro_receive()` | 需要 socket/路由处理的流量 |
| `XDP_TX` | 从这个设备原路发回 | echo、L2 反射、简单转发 |
| `XDP_REDIRECT` | 重定向到另一张网卡、AF_XDP socket 或 cpu map | 负载均衡、转发面、XSK |

驱动在 RX 路径上的位置：

```
NIC RX ring DMA 完成
  ├─ driver: xdp_prog_run_xdp() → action
  │     DROP: 归还 page_pool
  │     PASS: 构造 skb → napi_gro_receive()
  │     REDIRECT/TX: xdp_do_redirect()/xdp_do_redirect() 记入 flush 列表
  └─ 驱动在 poll 末尾 xdp_do_flush() 批量把重定向帧交给目标设备
```

`XDP_REDIRECT` 必须由 `xdp_do_flush()` 在 NAPI poll 尾部批量 flushed，否则目标设备的 TX ring 不会得到实际提交；如果程序返回 `XDP_REDIRECT` 但没有调用相应 helper（`bpf_redirect()`/`bpf_redirect_map()`），内核会报 `xdp_do_flush()` 相关的 missing flush 错误（`trace_xdp_redirect_map_err`/统计）。

## Native vs Generic vs Offload

- **native XDP**：驱动在 `alloc_skb()` 之前调用 `bpf_prog_run_xdp()`，包仍在 DMA 页中，零 skb 分配，可支持 `XDP_REDIRECT` 到 AF_XDP 零拷贝；需要驱动实现 `ndo_bpf` 的 `XDP_SETUP_PROG`（且通常要求启用 page_pool）。
- **generic XDP**：驱动不支持 native 时的兜底。包已被构造成 `skb`，在 `netif_receive_skb()` 入协议栈前由 `do_xdp_generic()` 运行：

```c
static u32 netif_receive_generic_xdp(struct sk_buff **pskb,
				     struct xdp_buff *xdp,
				     const struct bpf_prog *xdp_prog)
{
	struct sk_buff *skb = *pskb;
	u32 mac_len, act = XDP_DROP;

	/* Reinjected packets coming from act_mirred or similar should
	 * not get XDP generic processing.
	 */
	if (skb_is_redirected(skb))
		return XDP_PASS;

	/* XDP packets must have sufficient headroom of XDP_PACKET_HEADROOM
	 * bytes. This is the guarantee that also native XDP provides,
	 * thus we need to do it here as well.
	 */
	mac_len = skb->data - skb_mac_header(skb);
	__skb_push(skb, mac_len);

	if (skb_cloned(skb) || skb_is_nonlinear(skb) ||
	    skb_headroom(skb) < XDP_PACKET_HEADROOM) {
		if (netif_skb_check_for_xdp(pskb, xdp_prog))
			goto do_drop;
	}

	__skb_pull(*pskb, mac_len);

	act = bpf_prog_run_generic_xdp(*pskb, xdp, xdp_prog);
	switch (act) {
	case XDP_REDIRECT:
	case XDP_TX:
	case XDP_PASS:
		break;
	default:
		bpf_warn_invalid_xdp_action((*pskb)->dev, xdp_prog, act);
		fallthrough;
	case XDP_ABORTED:
		trace_xdp_exception((*pskb)->dev, xdp_prog, act);
		fallthrough;
	case XDP_DROP:
	do_drop:
		kfree_skb(*pskb);
		break;
	}

```

  可以看见 generic 路径的限制：要先确保线性化/足够 headroom（`netif_skb_check_for_xdp()`），`XDP_TX`/`XDP_REDIRECT` 能做的事更少；性能收益远不如 native，只适合功能验证。
- **offload XDP**：少数 SmartNIC 支持把 XDP 字节码下放到硬件，主机 CPU 不执行；支持的 helper 子集、map 类型有限，且需要驱动/固件配合。程序在 `ethtool`/`bpftool` 里会显示为 offloaded。

查看挂载方式：

```bash
ip link show dev eth0 | grep -o 'xdp[^ ]*'
bpftool net show dev eth0
bpftool prog show id <id> | grep -E 'type|xlated|offload'
```

`ip link set dev eth0 xdpgeneric obj prog.o sec xdp` / `xdpdrv` / `xdpoffload` 分别对应 generic/native/offload 挂载；`ip link set dev eth0 xdp off` 卸载。

## AF_XDP: Giving the Queue to Userspace

AF_XDP 把“收包队列”直接暴露给用户态，绕过内核协议栈、skb 分配与中断上半部。它不是一个新网卡驱动，而是 **XDP 路径上的一个重定向目标**。

### Objects: UMEM, xsk_buff_pool, Four Rings

- **UMEM**：用户态 `mmap` 的一块（或几块）虚拟内存，按 `chunk_size` 切成等大小的 chunk；`XDP_UMEM_REG` 注册时要给出起始地址、长度、chunk_size、headroom，内核把它 pin 住并建 `xdp_umem`。
- **`xsk_buff_pool`**：把 UMEM chunk 与网卡队列绑定的内核对象，关键字段（v7.2.7）：

```c
struct xsk_buff_pool {
	/* Members only used in the control path first. */
	struct device *dev;
	struct net_device *netdev;
	struct list_head xsk_tx_list;
	/* Protects modifications to the xsk_tx_list */
	spinlock_t xsk_tx_list_lock;
	refcount_t users;
	struct xdp_umem *umem;
	struct work_struct work;
	/* Protects generic receive in shared and non-shared umem mode. */
	spinlock_t rx_lock;
	struct list_head free_list;
	struct list_head xskb_list;
	u32 heads_cnt;
	u16 queue_id;

	/* Data path members as close to free_heads at the end as possible. */
	struct xsk_queue *fq ____cacheline_aligned_in_smp;
	struct xsk_queue *cq;
	/* For performance reasons, each buff pool has its own array of dma_pages
	 * even when they are identical.
	 */
	dma_addr_t *dma_pages;
	struct xdp_buff_xsk *heads;
	struct xdp_desc *tx_descs;
	u64 chunk_mask;
	u64 addrs_cnt;
	u32 free_list_cnt;
	u32 dma_pages_cnt;
	u32 free_heads_cnt;
	u32 headroom;
	u32 chunk_size;
	u32 chunk_shift;
	u32 frame_len;
	u32 tx_descs_nentries;
	u32 reclaim_descs;
	u32 tx_zc_pending_descs;
	u32 xdp_zc_max_segs;
	u8 tx_metadata_len; /* inherited from umem */
	u8 cached_need_wakeup;
```

  其中 `fq`/`cq` 分别指向 Fill Ring 和 Completion Ring 的 `xsk_queue`，`free_list` 管理空闲 chunk，`dma_pages` 缓存 DMA 映射，`chunk_size`/`headroom` 等决定每帧可用空间。
- **四个 ring**：`Fill Ring`（用户填空闲 chunk，内核收包取走）、`RX Ring`（内核填收到的帧描述符，用户读）、`TX Ring`（用户填待发帧，驱动发送）、`Completion Ring`（驱动发送完成归还 chunk）。

### Setup Sequence

1. `socket(AF_XDP, SOCK_RAW, 0)` 创建 XSK；
2. `setsockopt(SOL_XDP, XDP_UMEM_REG)` 注册 UMEM，`XDP_UMEM_FILL_RING`/`XDP_UMEM_COMPLETION_RING` 设置 FQ/CQ 大小；
3. `setsockopt(SOL_XDP, XDP_RX_RING)`/`XDP_TX_RING` 设置收发 ring；
4. `bind()` 到 `(ifindex, queue_id)`，flags 选择 `XDP_COPY`/`XDP_ZEROCOPY`/`XDP_SHARED_UMEM`/`XDP_USE_NEED_WAKEUP`；
5. 用户把空闲 chunk 地址填满 Fill Ring；
6. 在网卡上挂一个 native XDP 程序，把目标流量 `bpf_redirect_map(&xsks_map, queue_id, 0)`；如果没有 XSK 绑定该 queue，`bpf_redirect_map` 会返回 `XDP_DROP`（或由 flags 决定）。

### Zero-copy, Copy and Need Wakeup

- `XDP_ZEROCOPY`：驱动把 UMEM chunk 直接映射为 DMA 描述符 buffer，收发包零拷贝；需要驱动支持 `XDP_SETUP_XSK_POOL` 并把队列切到 XSK 模式。不满足时 `bind()` 返回 `EOPNOTSUPP`/`ENOTSUP`，应用应回退 `XDP_COPY`。
- `XDP_COPY`：内核从 UMEM 取 chunk 后拷一次，驱动使用普通页；通用性最好，但每包一次拷贝。
- `XDP_USE_NEED_WAKEUP`：默认模式每次 TX 都要 `sendto()` 触发驱动 poll；启用后 ring 里有 `need_wakeup` 标志，应用先检查标志，只在“内核确实停下来需要唤醒”时才调用 `sendto`，批量发送时系统调用次数大减。
- `XDP_SHARED_UMEM`：多个 XSK 共享同一个 UMEM/pool；常见于多队列应用，每个队列一个 XSK 但共享内存池，回收 chunk 时要跨队列同步（不同 XSK 可能回收同一 pool 的 chunk）。

### How Packets Actually Reach the XSK

两条路径：

1. **推荐：XDP redirect**。native XDP 程序查 `xsks_map`，对目标 queue 调 `bpf_redirect_map()`；驱动在 poll 中看到 XDP_REDIRECT 且目标为 XSK，把帧放入 `xsk_buff_pool` 的 RX Ring（零拷贝时直接登记 DMA 地址）。
2. **XDP_PASS 后由内核 redirect**：某些场景 tc/mirred 也能把 skb 送到 XSK，但路径长、经过 skb；只在无法挂 native 逻辑时用。

### Failure Modes and Diagnostics

- **`bind()` 失败**：`XDP_ZEROCOPY` → 驱动不支持 XSK pool，或该队列已被分配，`dmesg` 常见 `xsk_buff_pool`/`failed to bind`；看 `bpftool net show dev eth0` 确认 native XDP 是否挂上。
- **RX Ring 为空**：先查 Fill Ring 是否断粮（应用未回收 chunk/未 replenish），再查 XDP 程序是否把包 `XDP_DROP` 或 redirect 到别的 queue_id；`xdp_statistics`（`XDP_STATISTICS` getsockopt）看 rx_dropped/rx_invalid_descs/rx_ring_full。
- **吞吐上不去**：确认是否走 `XDP_COPY`；确认是否启用 `XDP_USE_NEED_WAKEUP`；每队列一核时检查 IRQ affinity，避免一个 XSK 被多个线程抢 producer/consumer 指针。
- **零拷贝下的包损坏**：常见是 UMEM chunk 还在 DMA 中被用户提前重用（未等 Completion/RX 消费完），或者 headroom 配置与驱动要求不符；这是“零拷贝”必须自己管生命周期的地方。

### Minimal Observation

```bash
# 网卡是否支持 native XDP / XSK
ip link show dev eth0
ethtool -S eth0 | grep -iE 'xdp|xsk'
bpftool net show
dmesg | grep -iE 'xdp|xsk'

# 进程打开了哪些 AF_XDP socket
ss -a --xdp 2>/dev/null || ss -x | grep -i xdp
ls -l /proc/<pid>/fd | grep xdp
```

## eBPF Network Hooks Beyond XDP

XDP 之外，内核还有一组按“挂点位置”区分的 eBPF 程序类型：

| 类型 | 挂载点 | 上下文 | 典型用途 |
| :-- | :-- | :-- | :-- |
| `SCHED_CLS` | tc clsact ingress/egress | `__sk_buff` | 分类、mark、mirror、redirect、限速 |
| `CGROUP_SKB` | cgroup v2 | `__sk_buff` | 按 cgroup 过滤网段/端口 |
| `CGROUP_SOCK_ADDR` | cgroup connect/bind/sendmsg/recvmsg | `bpf_sock_addr` | 透明代理、DNAT/SNAT 重写 |
| `SK_MSG`/`SK_SKB` | sockmap/sk_msg | `bpf_msg_redirect` 等 | 同机 socket 旁路转发 |
| `LWT_IN/OUT/XMIT` | 路由下一跳 | `__sk_buff` | 轻量隧道封装/解封装 |
| `SOCK_OPS` | TCP 状态变化 | `bpf_sock_ops` | 设置拥塞控制、pacing、TCP 参数 |

几个区分点：

- **tc eBPF 优于 XDP 的地方**：能看 skb 的 mark、priority、socket cookie、netns，能协助 GRO/GSO 后的包，适合策略和重定向；但包已经是 skb，不能再做零拷贝到 XSK（只能 redirect 到 XSK 的 copy 路径或 `bpf_redirect()` 到其他网卡）。
- **`clsact` 比 `ingress` 更现代**：同时支持 ingress/egress hook，且可挂共享 block、配合 `tc filter ... action bpf`；新代码优先 `clsact`。
- **cgroup eBPF 不是网卡钩子**：它挂在进程所属 cgroup 上，适合容器/服务级策略；与 tc 的“按设备/流”互补，常用于 Kubernetes NetworkPolicy 的 eBPF 实现（Cilium）。
- **sockmap 旁路**：`BPF_MAP_TYPE_SOCKMAP`/`SOCKHASH` 把 `sk_msg` 直接送进目标 socket 的接收队列，绕开 TCP/IP 协议栈；只适合同 netns、已建立连接；跨主机不行。
- **LWT 绑定路由**：`ip route add ... encap bpf ...` 把程序挂到路由下一跳，每个经过该路由的包都执行；注意不要和 GSO 冲突（改包长后要正确更新 checksum/GSO 元数据）。

## Common Misconceptions

- **“XDP 可以直接给 socket 发数据”**：XDP 没有 socket 上下文，不能 `sendmsg`；需要 `XDP_PASS` 交给协议栈，或 `XDP_REDIRECT` 到 AF_XDP。
- **“generic XDP 和 native 性能一样”**：generic 在 skb 构造之后运行，还要处理 clone/线性化，很多 native helper 不可用；性能排查时先确认是不是 native。
- **“AF_XDP 绑定成功就是零拷贝”**：必须 `XDP_ZEROCOPY` 且驱动支持 pool，否则是 copy；`bind()` 失败回退要显式处理。
- **“AF_XDP 的 RX Ring 是网卡直接写用户内存”**：是驱动/DMA 写 UMEM chunk，再把描述符放进 RX Ring；用户看到的是描述符 + chunk 内容，ring 本身是内核/用户共享的 mmap 页。
- **“XDP 程序所有包都能改”**：非线性帧需要 frags helper，headroom 之外不能任意 push；`xdp_adjust_head` 只能在 `data_hard_start` 与 `data` 之间移动。

## Relationship and Links

- 枢纽：[modern](/docs/CS/OS/Linux/net/modern.md)
- 同组：[MPTCP](/docs/CS/OS/Linux/net/modern/MPTCP.md)、[kTLS](/docs/CS/OS/Linux/net/modern/kTLS.md)、[SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md)
- 上游：[Device](/docs/CS/OS/Linux/net/Device.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md)、[Offload](/docs/CS/OS/Linux/net/Offload.md)
- 内存：[SKB](/docs/CS/OS/Linux/net/SKB.md)

## References

- Linux v7.2.7: `include/net/xdp.h`, `include/net/xsk_buff_pool.h`, `net/core/dev.c`, `net/xdp/xsk.c`, `net/xdp/xsk_buff_pool.c`
- [Linux kernel documentation: AF_XDP](https://docs.kernel.org/networking/af_xdp.html)
- [Linux kernel documentation: XDP](https://docs.kernel.org/networking/xdp.html)
- [Linux kernel documentation: BPF and Networking](https://docs.kernel.org/networking/index.html)

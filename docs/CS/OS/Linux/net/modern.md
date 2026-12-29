## Introduction

前面各页按传统分层讲 Linux 网络：网卡 → L2 → 路由 → netfilter → 传输层 → socket。但在实际系统里，**现代网络加速与隔离机制会从不同高度「劫持」这条路径**：

- **XDP**：在驱动刚收到包、还没分配 `skb` 时运行 eBPF 程序，做丢弃/转发/重定向；
- **AF_XDP**：把网卡队列直接映射到用户态，用四个 ring 零拷贝收发；
- **tc/eBPF**：在 `skb` 形态下做分类、重定向、cgroup 策略；
- **MPTCP / kTLS**：分别改传输层的「连接形态」和「加解密位置」；
- **socket 内存账本、netns、conntrack**：决定资源上限与隔离边界。

这一页不讲某一种框架的 API 用法，而是讲**它们各自站在数据面的哪一层、改变了哪些对象、代价与边界在哪里**。读完后遇到「XDP 为什么不能睡眠」「AF_XDP 为什么退化」「kTLS 为什么没提速」「容器里 conntrack 为什么是宿主机的」，都能直接定位到内核里的落点。

<div style="text-align: center;">

![现代网络数据面总览](../img/linux-net-modern.svg)

</div>

<p style="text-align: center;">图 1. 现代 Linux 网络数据面总览：XDP 在驱动层最早介入，AF_XDP 走用户态 ring，tc/eBPF 在 skb 层分类，MPTCP/kTLS 在传输层改写连接与加解密。</p>

## Mental Model: Five Hooks, Five Data Shapes

理解这些机制最快的办法是记住「**钩子位置决定了能看到什么数据、能做什么操作**」：

| 挂点 | 数据形态 | 运行上下文 | 能否睡眠 | 典型能力 |
| :-- | :-- | :-- | :-- | :-- |
| XDP（native） | `xdp_buff`（帧缓冲，无 skb） | NAPI 轮询，softirq 上下文 | 否 | 丢弃、透传、回发、重定向到 XSK/其他网卡 |
| tc ingress/egress | `skb`/`__sk_buff` | softirq 或 qdisc 上下文 | 否 | 分类、mark、mirror、redirect、限速 |
| cgroup/socket eBPF | `__sk_buff`、`sk_msg` | 系统调用/发送/接收上下文 | 否 | 按 cgroup 限网段/端口、sockmap 旁路 |
| MPTCP | 元 socket + 多条 TCP 子流 | 进程上下文/softirq | — | 多路径聚合、故障切换 |
| kTLS | TCP 字节流 + `tls_context` | 进程上下文/softirq | — | 记录层加解密、硬件卸载 |

记住一条原则：**越靠前的钩子越便宜，但能做的事越少**。XDP 不能访问 socket、不能睡眠、不能调用大部分内核函数；到 tc/socket 层才有完整 socket/路由/内存信息。

## XDP

### Where It Runs

XDP（eXpress Data Path）挂在**网卡驱动收包路径**上，发生在 `alloc_skb()` 之前的关键一段：

```text
NIC RX ring DMA 完成
  │
  ├── 驱动 native XDP hook: bpf_prog_run_xdp(prog, xdp)
  │      ├── XDP_DROP     归还 page 到 page_pool，不建 skb
  │      ├── XDP_PASS     继续构造 skb → NAPI 协议栈
  │      ├── XDP_TX       同一网卡原路发回
  │      ├── XDP_REDIRECT 重定向到其他网卡 / AF_XDP socket
  │      └── XDP_ABORTED  视为丢弃，但带 tracepoint 便于调试
  │
  └── 构造 skb → napi_gro_receive / netif_receive_skb
```

v7.2.7 的 `xdp_buff` 是 XDP 程序唯一能拿到的数据描述：

```c
struct xdp_buff {
	void *data;              // 当前包起始（可被程序调整）
	void *data_end;          // 包头可读结束
	void *data_meta;         // 元数据起始（预留 headroom 前）
	void *data_hard_start;   // 页/缓冲真正起点
	struct xdp_rxq_info *rxq;
	struct xdp_txq_info *txq;

	union {
		struct {
			u32 frame_sz;    // 帧大小，用于推算 tailroom
			u32 flags;       // XDP_FLAGS_*（如 HAS_FRAGS）
		};
		u64 frame_sz_flags_init;
	};
};
```

几个和 `skb` 的核心区别：

- **没有 `skb_shared_info`、没有 socket、没有路由**：XDP 看到的是物理页/帧的一部分，改包只能改已线性映射的字节；
- **可以 `bpf_xdp_adjust_head/tail`** 在 headroom/tailroom 范围内扩缩包头，但超过 `frame_sz` 就只能 `XDP_DROP`；
- **不能睡眠、不能调用会阻塞的 helper**；分片包通过 `xdp_buff_has_frags()` 判断，非线性数据需要 helper 访问；
- **`XDP_REDIRECT` 需要 NAPI 结束前 flush**：驱动在 `xdp_do_flush()` 中批量完成重定向，否则 ring 里会积压。

### Native vs Generic XDP

- **native XDP**：驱动在收包时直接调 `bpf_prog_run_xdp()`，包还在 DMA 页里，零 skb 分配，性能收益最大；需要驱动显式支持（`ethtool -S`/`bpftool net` 可看挂载点）；
- **generic XDP**：驱动不支持时，内核在 `netif_receive_generic_xdp()` 里对已经构造好的 `skb` 运行 XDP 程序。功能受限（不能做 AF_XDP 零拷贝重定向），但方便在任意网卡上调试/验证逻辑；
- **offload XDP**：少数智能网卡支持把 XDP 程序卸载到硬件，主机 CPU 完全不执行；需要驱动与固件支持，功能是 native 的子集。

同一个接口不能同时挂 native 和 generic 的同一个 XDP 程序；用 `bpftool net show dev eth0` 或 `ip link show dev eth0` 的 `xdp` 字段确认挂载方式。

### Practical Notes

- XDP 程序只应做「快速筛选/转发/统计」，复杂逻辑（建连、查表、通知用户态）交给 AF_XDP 或上层；
- `XDP_DROP` 是最便宜的 DoS 清洗/限流手段，但要在早期判断包类型，避免误丢邻居发现/ICMPv6 等控制报文；
- `XDP_TX` 回发需要改 MAC 头并更新校验和；直接返回同一页时要处理 page refcount，错用会导致 DMA 未完成页被复用；
- XDP 程序升级会短暂卸载重挂；`ip link set xdp off` 可卸载，排查「加了 XDP 后抓不到包」先看这里。

## AF_XDP

AF_XDP 是**把网卡队列直接交给用户态**的 socket 协议族，绕过内核协议栈和 `skb` 分配。它由三层对象组成：

- **UMEM**（`struct xdp_umem`）：用户态注册的一块连续虚拟内存，切成固定大小的 `chunk`（`chunk_size` 取 2 的幂，通常 2048/4096），每个 chunk 是一个可收发的缓冲；
- **`xsk_buff_pool`**：把 UMEM 的 chunk 与网卡 DMA 页/描述符绑定，管理空闲 chunk 链表和收发队列；
- **四个 ring**（`struct xsk_queue`）：

| Ring | 方向 | 内容 | 谁生产 / 谁消费 |
| :-- | :-- | :-- | :-- |
| Fill Ring | 用户 → 内核 | 空闲 UMEM chunk 地址 | 应用填充，内核收包时取走 |
| RX Ring | 内核 → 用户 | 已收到的帧描述符（addr/len/options） | 驱动/XDP 写入，应用读取 |
| TX Ring | 用户 → 内核 | 待发送帧描述符 | 应用填充，驱动发送 |
| Completion Ring | 内核 → 用户 | 发送完成可回收的 chunk | 驱动完成后写入，应用回收 |

典型收包流程：

1. 应用通过 `setsockopt(SOL_XDP, XDP_UMEM_REG)` 注册 UMEM，`XDP_UMEM_FILL_RING`/`XDP_UMEM_COMPLETION_RING` 设置队列大小，`XDP_RX_RING`/`XDP_TX_RING` 设置收发 ring；
2. `bind()` 把 XSK 绑到 `(ifindex, queue_id)`，`sxdp_flags` 可选 `XDP_COPY`/`XDP_ZEROCOPY`/`XDP_SHARED_UMEM`/`XDP_USE_NEED_WAKEUP`；
3. 应用把空闲 chunk 地址填进 Fill Ring；网卡收到包后，驱动从 Fill Ring 取 chunk、DMA 写入，再把描述符推到 RX Ring；
4. 应用从 RX Ring 取描述符，直接用 `mmap` 映射的 UMEM 地址读包；处理完把 chunk 重新放回 Fill Ring；
5. 发送相反：应用把待发数据写入 UMEM 对应 chunk，填 TX Ring；驱动发出后在 Completion Ring 归还 chunk，应用回收再填 Fill Ring。

### Zero-copy vs Copy and Wakeup

- **`XDP_ZEROCOPY`**：需要驱动支持 XDP + page pool，把 UMEM chunk 直接映射到网卡 DMA，零 CPU 拷贝；不支持时 `bind()` 返回 `EOPNOTSUPP`，应退回 `XDP_COPY`；
- **`XDP_COPY`**：内核在 `xsk_buff_pool` 里做一次拷贝，所有驱动基本都能用，性能仍可能优于传统 socket（少 skb、少协议栈），但不是零拷贝；
- **`XDP_USE_NEED_WAKEUP`**：传统模式每个包都要 `sendto()` 触发 NAPI 唤醒；启用后应用在 ring 上检查 need_wakeup 位，只有内核需要唤醒时才调 `sendto`，批量收发时能显著降低系统调用与中断；
- **`XDP_SHARED_UMEM`**：多个 XSK 共享同一个 UMEM/pool（需同网卡或显式绑定），适合多队列应用各自收包但共用内存池；共享模式要自己处理 chunk 跨队列回收的同步。

### How Packets Get to XSK

两条路：

1. **XDP 重定向**：XDP 程序对 `bpf_redirect_map(&xsks_map, queue_id, flags)`，把包交给绑在该队列上的 AF_XDP socket；没有 XSK 绑定时返回 `XDP_DROP` 以节省后续处理；
2. **XDP_PASS 后由内核 redirect**：某些场景下协议栈/tc 也可把包送进 XSK，但路径更长。

排障要点：

- `bpftool net show` 看 XDP 程序是否挂在目标队列；`ethtool -S eth0 | grep -i xdp` 看驱动统计；
- `XDP_ZEROCOPY` 生效的前提是驱动 `ndo_bpf` 支持 `XDP_SETUP_XSK_POOL`；看 `dmesg` 是否有「failed to bind xsk」；
- RX Ring 长期空：检查 Fill Ring 是否断粮（应用忘了回收 chunk）、XDP 是否把包丢弃/重定向到了错误 queue_id；
- 应用多线程时要按 `queue_id` 一队列一线程，避免多个线程抢同一个 ring 的 producer/consumer 指针（虽然支持多 producer，但会把顺序打乱）。

## eBPF Network Hooks

除了 XDP，`skb` 层还有一组 eBPF 挂点，按「谁触发、在哪一层」区分：

| 程序类型 | 挂载点 | 运行时机 | 典型用途 |
| :-- | :-- | :-- | :-- |
| `BPF_PROG_TYPE_SCHED_CLS` | tc clsact / ingress | 收包 `eth_type_trans` 后、发包 qdisc 前 | 分类、mark、mirror、重定向、eBPF 限速 |
| `BPF_PROG_TYPE_SCHED_ACT` | tc action | filter 之后 | 自定义 action（`bpf` action） |
| `BPF_PROG_TYPE_CGROUP_SKB` | cgroup v2 `cgroup/skb` | 进程收/发 socket 数据时 | 按 cgroup 过滤网段/端口 |
| `BPF_PROG_TYPE_CGROUP_SOCK_ADDR` | cgroup `connect/bind/sendmsg/recvmsg` | socket 地址操作时 | 透明代理、DNAT/SNAT 重写地址 |
| `BPF_PROG_TYPE_SK_MSG` / `SK_SKB` | sockmap/sk_msg | 已建立 socket 的收发 | 旁路 TCP 重定向、流处理 |
| `BPF_PROG_TYPE_LWT_IN/OUT/XMIT` | 路由下一跳 LWT | 路由查找后、转发前 | 轻量隧道封装/解封装 |
| `BPF_PROG_TYPE_SOCK_OPS` | TCP 状态变化 | 建连/重传/切换时 | 设置拥塞控制、pacing、TCP 参数 |

关键差异：

- **tc eBPF 拿到的是 `__sk_buff`**：可以读五元组、mark、优先级、netns 信息，能调用 `bpf_redirect()`/`bpf_skb_store_bytes()`/`bpf_skb_adjust_room()` 等 helper；但包已经被构造为 skb，前置 XDP 的零拷贝与超早丢弃优势不再；
- **`clsact` 优于 `ingress`**：`clsact` 同时提供 ingress/egress 钩子且可共享 block，`ingress` 只有 ingress 且与旧式 filter 共存时限制更多；
- **cgroup eBPF 不是网络设备钩子**：它绑定的是「发起/接收这个 socket 的进程所属 cgroup」，适合容器/服务粒度的策略，和 tc（按网卡/流量）互补；
- **sockmap 旁路**：`BPF_MAP_TYPE_SOCKMAP`/`SOCKHASH` 让 `sk_msg` 直接把数据送到目标 socket 的接收队列，绕开 TCP/IP 栈；仅适合同机、同 netns 的已建立连接，不适用于跨主机；
- **LWT 与路由绑定**：`ip route add ... encap bpf ...` 把程序挂在路由下一跳，适合做轻量 overlay，但每个包都会执行，注意与 GRO/GSO 的兼容性。

## MPTCP

MPTCP 在 TCP 之上加了一层「**一条连接、多条子流**」的协议：

```text
应用看到的是一条 TCP socket（meta socket）
        │
   ┌────┴────┐
   ▼         ▼
subflow 1  subflow 2   ...   # 每条都是真实 TCP 连接，各有自己的四元组/拥塞窗口
(eth0)     (eth1/5G)
```

v7.2.7 中 `struct mptcp_sock` 的 `sk` 是 `inet_connection_sock`，再叠加 MPTCP 自己的元数据：

```c
struct mptcp_sock {
	struct inet_connection_sock sk;   // 对上层仍是一个 struct sock
	u64	local_key;                 // MP_CAPABLE 协商的本端 key
	u64	remote_key;
	u64	write_seq;                 // 数据序号（DSN）写指针
	u64	bytes_sent, bytes_received;
	u64	ack_seq;
	u64	bytes_retrans;
	u32	token;
	bool	fully_established;         // 三次握手/KEY 交换后才为真
	bool	recovery;
	/* ... 子流列表、接收窗口、工作队列等 ... */
};
```

### Protocol and Path Management

MPTCP 用 TCP 选项交换控制信息，常见 option：

- `MP_CAPABLE`（握手）：交换两端 key、flags；协商失败自动 **fallback** 回普通 TCP；
- `MP_JOIN`：把新的子流绑定到已有连接，携带 token + HMAC 校验；
- `DSS`（Data Sequence Signal）：给数据编 DSN，支持多子流乱序重组、ACK、接收窗口通告；
- `ADD_ADDR` / `REMOVE_ADDR`：告知对端本端新增/删除可用地址，用于地址迁移与路径切换；
- `MP_PRIO`：把一个子流标记为 backup（低优先级）；
- `MP_FAIL`：子流级校验失败通知，可触发重注入；
- `MP_FASTCLOSE`：快速关闭整条连接。

路径管理（PM）决定「何时为哪个地址建子流」：

- **内核 PM（默认）**：`MPTCP_PM_TYPE_KERNEL`，通过 `ip mptcp endpoint add ... signal/subflow/backup` 配置端点，内核收到 ADD_ADDR 后按 `subflows_max`/`add_addr_accepted` 限制自动建子流；
- **用户态 PM**：`MPTCP_PM_TYPE_USERSPACE`，内核把地址/子流事件通过 generic netlink 上报用户态，由 `mptcpd` 这类守护进程决策；
- 端点 flag 语义：`SIGNAL` 把地址通告给对端；`SUBFLOW` 允许用此地址主动建立子流；`BACKUP` 标记备份；`FULLMESH` 在启动时尝试所有端点对；`IMPLICIT` 表示隐式端点；
- 限制由 `ip mptcp limits set subflows N add_addr_accepted M` 配置，默认值较小（避免无限制建连）；`net.mptcp.enabled` 控制内核是否启用 MPTCP。

### Scheduling and Data-Level Reordering

MPTCP 发送端要知道「下一个数据段交给哪条子流」。默认调度器 `mptcp_subflow_get_send()` 的取舍很工程化：

- 优先选非 backup 的子流；若全忙/全是 backup 才回退；
- 对每条 subflow 估算「排队排空时间」`linger_time = sk_wmem_queued / avg_pacing_rate`，选更短、发送更快的那个；
- 发送时若某子流窗口不足，会把数据暂存到元 socket 的 retransmit queue，稍后重注入；
- 接收端用 DSN 重组乱序数据；一条子流变慢/丢包时，只要 DSN 能补齐，应用层不会看到乱序。

注意：

- **MPTCP 不是「自动变快」**：对端不支持、中间设备剥离 option、或所有路径共享同一出口拥塞，都可能退回单流或收益很小；
- `ss -M` 可以看 MPTCP 连接与子流信息（`ss -Mani` 更详细）；
- 调试时 `sysctl net.mptcp.enabled`、`ip mptcp limits show`、`ip mptcp endpoint show` 是第一步；
- 内核 PM 的默认 `subflows_max`/`add_addr_accepted` 需要按场景调大，否则对端通告多个地址也只建少量子流；
- 同一四元组（五元组）的包被哈希到不同物理路径时，单子流仍会乱序；MPTCP 解决的是**多条独立 TCP 子流**的聚合，不是把单条 TCP 硬拆散。

## kTLS

kTLS（Kernel TLS）把 **TLS 记录层的加解密下沉到内核**：握手仍由用户态 OpenSSL/GnuTLS 完成，但加密密钥、序列号、record 边界交给内核，之后 `sendfile`/`sendmsg`/`recvmsg` 直接走内核 TLS 处理，避免用户态-内核反复拷贝与每包加密。

使用流程：

1. 应用建立普通 TCP 连接；
2. `setsockopt(fd, IPPROTO_TCP, TCP_ULP, "tls", sizeof("tls"))` 把 socket 的 ULP 设为 `tls`；
3. 握手完成后，通过 `setsockopt(fd, SOL_TLS, TLS_TX/TLS_RX, &crypto_info, ...)` 安装发送/接收方向的密钥、IV、salt、record 序列号；
4. 之后 `sendmsg`/`sendfile`/`splice` 写数据，内核自动按 TLS 记录（最大 16KB）切分并加密；接收方向内核解密后再放入 socket 接收队列。

v7.2.7 的 `struct tls_context` 关键字段：

```c
struct tls_context {
	struct tls_prot_info prot_info;   // 版本（TLS 1.2/1.3）、cipher type 等
	u8	tx_conf:3;                // 0=none, TLS_SW, TLS_HW
	u8	rx_conf:3;
	u8	zerocopy_sendfile:1;
	u8	rx_no_pad:1;
	u16	tx_max_payload_len;

	int (*push_pending_record)(struct sock *sk, int flags);
	void (*sk_write_space)(struct sock *sk);

	void *priv_ctx_tx;                // 软件加密上下文（tls_sw_context_tx）
	void *priv_ctx_rx;                // 软件解密上下文
	struct net_device *netdev;

	struct cipher_context tx;         // 发送方向 record seq / IV / key
	struct cipher_context rx;

	struct scatterlist *partially_sent_record;
	struct proto *sk_proto;           // 保存原 TCP proto，切到 tls_prots
	struct sock *sk;
	union tls_crypto_context crypto_send;
	union tls_crypto_context crypto_recv;
};
```

### Software vs Hardware Offload

- **`TLS_SW`**：`tls_set_sw_offload(sk, tx, ...)` 注册软件路径；发送走 `tls_sw_sendmsg()`/`tls_push_record()`，把用户数据切成 record、加密后交给 TCP；接收走 `tls_sw_recvmsg()`，用 stream parser（`strp`）按 record 头重组再解密；
- **`TLS_HW`**：网卡支持 `NETIF_F_HW_TLS_TX/RX` 时，`tls_set_device_offload()` 把加密上下文下发给硬件，数据直接把明文交给网卡，由网卡加密/解密；需要驱动与固件支持对应 cipher（AES-GCM、ChaCha20-Poly1305、AES-CBC 等因版本/硬件而异）；
- 混合模式：TX 可用硬件、RX 走软件（或反之），`tx_conf`/`rx_conf` 分别记录。

### Boundaries and Caveats

- **kTLS 不做握手、不做证书校验**：这些仍在用户态；装密钥前必须完成握手并拿到 `crypto_info`；
- **record 大小固定上限 16KB**：大 `sendfile` 会被切成多个 TLS record，硬件卸载的 `tx_max_payload_len` 可能进一步限制单 record；
- **不支持所有 TLS 1.3 特性**：如 0-RTT、Post-Handshake Auth、KeyUpdate 的处理依赖内核版本和库配合，TLS 1.3 下需要应用在 KeyUpdate 时重新 `setsockopt(TLS_TX/RX)`；
- **中间件不感知**：抓包看到的是 TLS 密文，netfilter 只能按五元组处理；想用 `tc`/XDP 做内容检测必须解密，而 kTLS 的硬件路径无法被内核 eBPF 看到明文；
- **失败回退**：`setsockopt(SOL_TLS)` 失败（如 cipher 不支持）时应用可继续用用户态 TLS，但已把 `TCP_ULP` 设为 `tls` 的 socket 需要处理回退或关闭；
- 观测：`nstat -az Tls...`、`ethtool -K eth0 tls-hw-tx-offload on/off`、`ethtool -S eth0 | grep -i tls`（硬件卸载计数），`/proc/net/tls_stat` 看全局 TLS 统计。

## Socket Queues and Memory

### The Three Queues

每个 `struct sock` 有三个和网络数据直接相关的队列：

| 队列 | 作用 | 关键字段 |
| :-- | :-- | :-- |
| 接收队列 `sk_receive_queue` | 已完成协议处理、等待应用 `read`/`recvmsg` 的 skb | `sk_rmem_alloc` 记账、`sk_rcvbuf` 上限 |
| 发送队列 `sk_write_queue` | TCP 已发送未确认的 skb；UDP/RAW 主要是排队待发 | `sk_wmem_queued` 记账、`sk_sndbuf` 上限 |
| backlog 队列 `sk_backlog` | 软中断并发时暂存「socket 被用户锁住」的 skb | 计入 `sk_rmem_alloc`，`sk_backlog.len` |

TCP 的发送数据在 `sk_write_queue` 里保留直到 ACK，重传也靠它；UDP 没有重传，发送队列通常很短（除非 qdisc/驱动反压）。

### The Memory Ledger

一个 socket 的内存不是只看 `Recv-Q`/`Send-Q` 的字节数，而是四层账本：

1. **单 socket 接收上限**：`sk_rmem_alloc`（所有已入队 skb 的 `skb->truesize` 之和，含 backlog）与 `sk_rcvbuf` 比较；超限时 TCP 会收缩接收窗口/丢包，UDP 可能丢包；
2. **单 socket 发送上限**：`sk_wmem_queued` 与 `sk_sndbuf` 比较；超过时应用 `send` 阻塞或返回 `EAGAIN`（非阻塞）；
3. **页级预支 `sk_forward_alloc`**：协议层按页向全局账本预支内存，`sk_forward_alloc` 是尚未用完的预支额度；`sk_mem_reclaim()` 把多余部分归还，避免每个包都去抢全局 atomic 计数；
4. **协议全局上限**：`sk_prot->memory_allocated` 与 `sysctl_mem[0..2]`（以页为单位）比较：

| 阈值 | 默认语义 | 行为 |
| :-- | :-- | :-- |
| `sysctl_mem[0]` | 低水位 | `allocated <= mem[0]`：直接允许，退出 memory pressure |
| `sysctl_mem[1]` | 压力水位 | `allocated > mem[1]`：进入 memory pressure，TCP 收缩发送窗口 |
| `sysctl_mem[2]` | 硬上限 | `allocated > mem[2]`：拒绝新分配（`suppress_allocation`） |

TCP 的三个 sysctl 是 `net.ipv4.tcp_mem`（单位页），UDP 是 `net.ipv4.udp_mem`；`net.core.rmem_max`/`wmem_max` 是 `SO_RCVBUF`/`SO_SNDBUF` 可设的最大值，三者作用不同：

- `tcp_mem` 管**所有 TCP socket 合计**；
- `tcp_rmem[1/2]` 管单个 TCP socket 自动调优的初始/上限，`tcp_rmem[0]` 是保底；
- `SO_RCVBUF` 设置时内核会**翻倍**（协议需要一倍的额外开销）且受 `rmem_max` 限制（`SO_RCVBUFFORCE` 可绕过但需 CAP_NET_ADMIN）；
- `tcp_moderate_rcvbuf=1`（默认）时，`tcp_rcv_space_adjust()` 每个 RTT 根据应用实际 `copy` 速度调整 `sk_rcvbuf`，上限是 `tcp_rmem[2]`；
- **memcg 计费**：v7.2.7 的 `__sk_mem_raise_allocated()` 先走 `mem_cgroup_sk_charge()`，容器内 socket 内存还受所属 memory cgroup 限制；`sk->sk_bypass_prot_mem` 用于特定内核路径跳过协议全局账本（不用于普通用户 socket）。

`__sk_mem_raise_allocated()` 的判断顺序（简化）：

```c
if (mem_cgroup_sk_enabled(sk)) {
	charged = mem_cgroup_sk_charge(sk, amt, gfp_memcg_charge());
	if (!charged)
		goto suppress_allocation;
}
if (allocated <= sk_prot_mem_limits(sk, 0))
	return 1;                       /* 低于低水位 */
if (allocated > sk_prot_mem_limits(sk, 1))
	sk_enter_memory_pressure(sk);   /* 超过压力水位 */
if (allocated > sk_prot_mem_limits(sk, 2))
	goto suppress_allocation;       /* 超过硬上限 */
/* 压力下保留 TCP 最小窗口：rmem/wmem 低于 minimum 仍放行 */
```

### Observing Socket Memory

- `ss -m` 的 `skmem:(r, rb, t, tb, f, w, o, bl, d)`：`r` 是当前 `sk_rmem_alloc`、`rb` 是 `sk_rcvbuf` 上限；`t`/`tb` 对应发送侧 `sk_wmem_alloc`/`sk_sndbuf`；`f` 是 `sk_forward_alloc`；`w` 是 `sk_wmem_queued`；`bl` 是 backlog；`d` 是 drops；
- `/proc/net/sockstat` 看 TCP `inuse`、`orphan`、`tw`、`alloc`、`mem`（后者是协议 `memory_allocated` 的页数）；
- `nstat -az TcpExtTCPMemoryPressures TcpExtTCPRcvQDrop TcpExtPruneOfOFOQueue` 看内存压力丢包/裁剪；
- 容器侧 `memory.current` 与 socket 内存不是等价的：socket 的 skb 内存有一部分记在 memcg，有一部分（page_pool/DMA）可能记在设备或驱动账上。

## netns and conntrack

### Network Namespaces

`struct net` 表示一个网络命名空间，隔离的资源包括：

- 网卡设备（`dev_index_head`/`dev_name_head`）、协议栈实例、路由表（IPv4/IPv6 的 main/local 表）、ARP/ND 邻居表；
- netfilter 表/规则、`nf_conntrack` 的每 netns 统计与 sysctl、`nf_conntrack_net`；
- socket 绑定、端口空间、套接字 `/proc/net` 视图；
- `lo` 回环设备（每个新 netns 默认有一个只有本机能见的 lo）。

创建与进入：

```bash
ip netns add ns1
ip netns exec ns1 ip link set lo up
ip link add veth0 type veth peer name veth1
ip link set veth1 netns ns1
ip netns exec ns1 ip addr add 10.0.0.2/24 dev veth1
```

**veth 是跨 netns 的通道**：宿主机 veth0 与 ns1 内 veth1 是一对，从一端进的包出现在另一端。conntrack 按包进入的 netns 查表：如果包从宿主机 netns 的 veth0 进入、被转发进 ns1，它在宿主机 netns 里先过一遍 conntrack；如果包在 ns1 内部产生/结束，则记在 ns1 的 conntrack 统计里（见下）。

### conntrack: Global Hash, Per-netns Accounting

这是 v7.2.7 里最容易误解的部分，先给结论：

- **连接哈希表 `nf_conntrack_hash` 是全局的**（`net/netfilter/nf_conntrack_core.c`），不是每个 netns 一张；
- **每个 netns 有自己的 `struct nf_conntrack_net`**，里面有 `atomic_t count`、`expect_count`、协议引用计数、sysctl/事件缓存；
- **每条连接 `struct nf_conn` 记住自己属于哪个 netns**（`ct_net` 指针）与 zone，查找/统计/清理时按它归属；
- **`nf_conntrack_max` 是全局模块变量**，所有 netns 的 `count` 都拿它做上限，但每个 netns 只能看到/统计自己的 `nf_conntrack_count`；所以一个 netns 理论上可以用满整张表，容器场景要按 netns 监控 `nf_conntrack_count` 并设置 cgroup/清理策略；
- **table 大小 `nf_conntrack_htable_size`/buckets 也是全局的**，`nf_conntrack_buckets` 改动影响整机。

`struct nf_conn` 的核心：

```c
struct nf_conn {
	/* ... usage/refcount、status、timeout、mark、secmark ... */
	possible_net_t		ct_net;      // 所属 netns
	struct hlist_nulls_node	hnnode;      // 哈希桶链表节点
	struct nf_conntrack_tuple_hash tuplehash[IP_CT_DIR_MAX];
	/*       [0] ORIGINAL: 原始方向五元组 -> reply 五元组
	         [1] REPLY:    回包方向五元组 -> original 五元组 */
	unsigned long		status;      // IPS_EXPECTED / IPS_SEEN_REPLY / IPS_ASSURED / IPS_CONFIRMED...
	u32			timeout;
	/* ... 扩展区 ext：NAT、helper、acct、timestamp、zone ... */
};
```

连接生命周期：

1. **首包查表**：`resolve_normal_ct()` → `__nf_conntrack_find_get()` 查不到，就 `init_conntrack()` 创建一个**未确认**的临时连接（不在哈希表里，只挂在当前 skb 的 `_nfct` 上）；
2. **协议跟踪**：TCP 状态机（`tcp_packet()`）根据 SYN/FIN/RST/ACK 更新 `TCP_CONNTRACK_*` 状态与超时；UDP 用 `nf_conntrack_udp_packet()` 设 `UNREPLIED`/`REPLIED`；ICMP 把请求与差错关联；
3. **确认**：包通过 `POST_ROUTING` 后，`nf_conntrack_confirm()` 把连接插入 `nf_conntrack_hash` 的两个桶（original/reply），置 `IPS_CONFIRMED`。确认前连接只对本 skb 可见，避免「防火墙 DROP 了包却在表里留下垃圾连接」；
4. **后续包命中**：按 `(tuple, zone, netns)` 查哈希，更新 timeout、seen_reply、assured 等状态；
5. **老化清理**：定时 GC（`conntrack_gc_work`）扫描哈希桶，过期连接 `nf_ct_delete()` 释放；`IPS_ASSURED` 表示双向流量已确认，GC 更保守；TCP 有独立超时表（`nf_tcp_net.timeouts[]`）。

相关观测：

```bash
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
sysctl net.netfilter.nf_conntrack_tcp_timeout_established
conntrack -L -s 10.0.0.0/8 2>/dev/null | head
cat /proc/net/nf_conntrack | wc -l      # 注意：非 netns 视角，看当前 netns 的 /proc
cat /proc/sys/net/netfilter/nf_conntrack_count
```

排障注意：

- **容器网络慢/丢包先看 conntrack 是否打满**：`nf_conntrack: table full, dropping packet` 会打印在 `dmesg`，短连接高 churn 或 NAT 网关最常见；
- **共享 netns = 共享 conntrack 计数**：宿主机跑多个容器但没给独立 netns，或容器用 hostNetwork，都会把连接记到宿主机的 count 里；
- **zone 隔离**：同一 netns 内可以用 `ct zone` 把租户/VRF 的连接隔开（tuple 的 zone 参与匹配），但表与 max 仍共享；
- **NAT 与会话**：conntrack 是 NAT 的前提，`nf_nat` 依赖 `nf_conn` 的 reply tuple 做反向转换；清理 conntrack 表会导致已有 NAT 映射丢失，长连接可能中断。

## Putting It Together: A Packet Through Modern Linux

以一个「容器内进程通过 kTLS 发送大文件到远端」为例：

1. 用户态进程 `sendfile()` → socket 已设置 `TCP_ULP=tls`，数据进入 `tls_sw_sendmsg()`/`tls_push_record()`，切成 16KB 内的 TLS record 并加密；
2. TCP 把密文放进 `sk_write_queue`，按拥塞窗口/pacing 发送；若启用 MPTCP，则元 socket 选择一条子流，`mptcp_subflow_get_send()` 根据子流 `sk_wmem_queued/pacing_rate` 决定从哪条发出；
3. 包经路由（可能经过宿主 netns 的 veth/bridge）、netfilter（conntrack 记录在包进入的 netns 里）、qdisc（可能带 fq/HTB）发到网卡驱动；
4. 网卡 TX 侧可卸载 TLS（`TLS_HW`）；RX 侧反向：驱动 native XDP 可先筛包/重定向到 AF_XDP，或者 `XDP_PASS` 构造 skb，进入 tc eBPF → 协议栈 → kTLS 解密 → 应用 `recvmsg`；
5. 全程的内存由 socket 的 `sk_rmem_alloc`/`sk_wmem_queued`、协议 `memory_allocated`/`sysctl_mem[]`、cgroup `memory.current` 三者共同约束；连接状态由 netns 内的 conntrack（若启用）跟踪。

<div style="text-align: center;">

![现代数据面与内存账本](../img/linux-net-modern-dataplanes.svg)

</div>

<p style="text-align: center;">图 2. 现代 Linux 网络四层落点：NIC/NAPI 上的 native XDP 与 AF_XDP 四环，skb 层的 tc/eBPF，socket 层的 kTLS/MPTCP；下半部分对应 socket 内存三重账本与 netns/conntrack 的归属边界。</p>

## Observing and Tuning

| 目标 | 命令/文件 | 读法 |
| :-- | :-- | :-- |
| 确认 XDP/AF_XDP 挂载 | `bpftool net show`、`ip link show` | 看接口 xdp 程序 id、是否 native；`prog` 为空说明没挂上 |
| 看 tc eBPF | `tc filter show dev eth0 ingress`、`bpftool prog list` | 分类器/action 是否命中、程序加载位置 |
| 看 AF_XDP | `ss -x`（XDP 不显示）、应用统计、`dmesg` | 绑定失败、`EOPNOTSUPP`、ring 断粮 |
| kTLS | `/proc/net/tls_stat`、`ethtool -S`、`nstat -az Tls*` | 软/硬卸载计数、失败数 |
| MPTCP | `ss -Mani`、`ip mptcp show`、`sysctl net.mptcp.enabled` | 子流状态、backup、receiver 窗口 |
| socket 内存 | `ss -m`、`/proc/net/sockstat`、`nstat TcpExtTCPMemoryPressures` | 区分单 socket 上限、协议全局压力、memcg |
| netns/conntrack | `ip netns list`、`conntrack -L`、`dmesg` | 统计属于哪个 netns；max 是否全局打满 |

## Common Misconceptions

- **「XDP 能跑一切」**：XDP 运行在驱动 NAPI 上下文，无 skb/socket，不能睡眠、不能做复杂建连；需要用户态协议栈或后续层配合；
- **「AF_XDP 一定零拷贝」**：只有 `XDP_ZEROCOPY` 且驱动支持时才是零拷贝；否则退化为 `XDP_COPY`，收益和排障点完全不同；
- **「tc eBPF 和 cgroup eBPF 一样」**：前者按网卡/包触发，后者按进程所属 cgroup 触发，挂点、上下文和能用的 helper 都不同；
- **「MPTCP 能让单条连接带宽翻倍」**：它只在多条真实路径/多个子流可用时聚合；路径共享同一瓶颈时不会变快，还增加 DSN 重组与调度开销；
- **「kTLS 在哪都能省 CPU」**：软件 kTLS 省的是用户态-内核拷贝（尤其 `sendfile`/`splice`），加解密仍占 CPU；只有硬件卸载才真正减轻 CPU，且需要驱动/网卡支持对应 cipher；
- **「socket 内存只看 sk_rcvbuf」**：还有 `truesize`、`sk_forward_alloc`、协议 `memory_allocated/tcp_mem`、memcg 四层；`ss -m` 的 `r/ rb` 只是其中一角；
- **「每个 netns 有自己的 conntrack 哈希表」**：v7.2.7 的 `nf_conntrack_hash` 是全局的；per-netns 是 `nf_conntrack_net.count` 与 sysctl 视图，`nf_conntrack_max` 是全局上限，容器场景要监控每个 netns 的 count；
- **「容器有独立网络栈就不会占宿主内存」**：veth、conntrack、page_pool、socket 内存和驱动 ring 都可能在宿主机/其他 netns 记账，排障要跨命名空间看。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [netfilter 与 conntrack](/docs/CS/OS/Linux/net/netfilter.md)
- [Virtual：veth、bridge、ifb、tun/tap](/docs/CS/OS/Linux/net/Virtual.md)
- [Qdisc：发送队列与反压](/docs/CS/OS/Linux/net/Qdisc.md)
- [SKB 与内存](/docs/CS/OS/Linux/net/SKB.md)
- [Linux eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md)

## References

1. [Linux 内核文档：XDP 与 AF_XDP](https://docs.kernel.org/networking/af_xdp.html)
2. [Linux 内核文档：BPF 与 Networking](https://docs.kernel.org/networking/index.html)
3. [Linux 内核文档：MPTCP](https://docs.kernel.org/networking/mptcp.html)
4. [Linux 内核文档：Kernel TLS](https://docs.kernel.org/networking/tls.html)
5. [Linux 内核文档：Network Namespaces / netfilter](https://docs.kernel.org/networking/index.html)
6. [Linux v7.2.7 source：include/net/xdp.h、include/net/xsk_buff_pool.h、net/xdp/、net/mptcp/、net/tls/、net/core/sock.c、net/netfilter/nf_conntrack_core.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
## Introduction

前面各页按传统分层讲 Linux 网络：网卡 → L2 → 路由 → netfilter → 传输层 → socket。现代网络加速与隔离机制**不再遵守这套分层**：它们从不同高度切入，有的在网卡驱动刚收包时（XDP），有的把队列交给用户态（AF_XDP），有的改写传输层连接形态（MPTCP），有的把 TLS 加解密搬进内核（kTLS）。本页是这组专题的**枢纽与阅读地图**，不重复子页的源码细节。

<div style="text-align: center;">

![现代网络数据面总览](../img/linux-net-modern.svg)

</div>

<p style="text-align: center;">图 1. 现代 Linux 网络数据面总览：XDP 在驱动层最早介入，AF_XDP 走用户态 ring，tc/eBPF 在 skb 层分类，MPTCP/kTLS 在传输层改写连接与加解密。</p>

## Mental Model: Hook Position Determines Everything

理解这些机制最快的办法是记住「**钩子位置决定能看到什么数据、能做什么操作、代价是多少**」：

| 挂点 | 数据形态 | 运行上下文 | 能否睡眠 | 典型能力 |
| :-- | :-- | :-- | :-- | :-- |
| XDP（native） | `xdp_buff`（帧缓冲，无 skb） | NAPI poll，softirq | 否 | 丢弃、透传、回发、重定向到 XSK/其他网卡 |
| AF_XDP | UMEM chunk + 四 ring | 用户态 + 驱动 NAPI | 用户态可睡眠 | 队列直通用户态，零拷贝或有拷贝 |
| tc ingress/egress eBPF | `skb`/`__sk_buff` | softirq/qdisc | 否 | 分类、mark、mirror、redirect、限速 |
| cgroup/socket eBPF | `__sk_buff`、`sk_msg` | 系统调用/收发上下文 | 否 | 按 cgroup 过滤、sockmap 旁路 |
| MPTCP | meta socket + 多 TCP 子流 | 进程上下文/softirq | — | 多路径聚合、故障切换 |
| kTLS | TCP 字节流 + `tls_context` | 进程上下文/softirq | — | TLS record 加解密、硬件卸载 |

三条原则：

1. **越靠前的钩子越便宜，但能做的事越少**：XDP 没有 socket、路由、netfilter，不能睡眠，也不能调用会阻塞的内核函数；
2. **每个机制都依赖一个「数据形态」与一套「账本」**：XDP 的 `xdp_buff`/page_pool、AF_XDP 的 UMEM/ring、MPTCP 的 DSN/子流、kTLS 的 record 序列号、socket 的 `sk_rmem_alloc`；
3. **加速与代价成对出现**：GRO 合并大包会增加 LRO 转发问题；RPS 铺核会增加跨 CPU 投递；kTLS 省拷贝但看不到明文；MPTCP 聚合带宽但增加 DSN 重组与调度开销。

<div style="text-align: center;">

![现代数据面与内存账本](../img/linux-net-modern-dataplanes.svg)

</div>

<p style="text-align: center;">图 2. 现代 Linux 网络四层落点：NIC/NAPI 上的 native XDP 与 AF_XDP 四环，skb 层的 tc/eBPF，socket 层的 kTLS/MPTCP；下半部分对应 socket 内存三重账本与 netns/conntrack 的归属边界。</p>

## Subpages: What Each One Answers

| 子页 | 回答的问题 | 核心源码对象 |
| :-- | :-- | :-- |
| [XDP 与 AF_XDP](/docs/CS/OS/Linux/net/modern/XDP.md) | XDP 为什么不能睡眠？generic 与 native 差在哪？AF_XDP 的四个 ring 怎么转？UMEM 零拷贝条件是什么？ | `xdp_buff`、`xsk_buff_pool`、`do_xdp_generic()` |
| [MPTCP](/docs/CS/OS/Linux/net/modern/MPTCP.md) | meta socket 与子流如何组织？`MP_CAPABLE`/`MP_JOIN`/`DSS` 各做什么？调度器为何偏向快路径？怎么排障只建一条子流？ | `mptcp_sock`、`mptcp_subflow_get_send()` |
| [kTLS](/docs/CS/OS/Linux/net/modern/kTLS.md) | 握手在哪做、密钥怎么进内核？软件发送和接收如何处理 record？硬件卸载门槛与回退统计？ | `tls_context`、`tls_set_device_offload()`、`tls_set_sw_offload()` |
| [SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md) | 三条 socket 队列分别是什么？四层内存账本谁约束谁？`ss -m` 各字段怎么读？memcg 如何插手？ | `__sk_mem_raise_allocated()`、`sk_forward_alloc` |

建议阅读顺序：

```
SocketQueue（内存与队列基础）
  → XDP（最早的数据面钩子）
  → kTLS（传输层上方的记录层）
  → MPTCP（传输层之上的多路径元层）
  → 回头读 Conntrack / NAT（贯穿 netns 与 NAT 的全局哈希）
```

## A Packet Through Modern Linux

以一个「容器内进程通过 kTLS 发送大文件到远端」为例，把各机制放回同一条路径：

1. 用户态 `sendfile()` → socket 已设置 `TCP_ULP=tls`，进入 `tls_sw_sendmsg()`/`tls_push_record()`，按 16KB 上限切 TLS record 并加密；
2. TCP 把密文放入 `sk_write_queue`，按拥塞窗口/pacing 发送；若启用 MPTCP，元 socket 选择一条子流，`mptcp_subflow_get_send()` 按 `sk_wmem_queued / pacing_rate` 估算排空时间；
3. 包经路由（可能经过宿主 netns 的 veth/bridge）、netfilter（conntrack 按包进入的 netns 记录；NAT 改 reply tuple）、qdisc 到驱动；
4. 驱动 TX 可卸载 TLS（`TLS_HW`，需 `NETIF_F_HW_TLS_TX` 与 TLS 1.2/cipher 支持）；RX 侧反向：native XDP 可先筛包/重定向到 AF_XDP，`XDP_PASS` 后构造 skb → tc eBPF → 协议栈 → kTLS 解密 → 应用 `recvmsg`；
5. 全程内存由 `sk_rmem_alloc`/`sk_wmem_queued`、协议 `memory_allocated`/`tcp_mem[]`、cgroup `memory.current` 共同约束；连接状态由 netns 内 conntrack（全局哈希 + per-netns 计数）跟踪，具体见 [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md) 与 [NAT](/docs/CS/OS/Linux/net/NAT.md)。

## Observing and Tuning Map

| 目标 | 命令/文件 | 读法 |
| :-- | :-- | :-- |
| 确认 XDP/AF_XDP 挂载 | `bpftool net show`、`ip link show` | 看接口 xdp 程序 id、是否 native；`prog` 为空说明没挂上 |
| 看 tc eBPF | `tc filter show dev eth0 ingress`、`bpftool prog list` | 分类器/action 是否命中、程序加载位置 |
| 看 AF_XDP | `ss -x`、应用统计、`dmesg` | 绑定失败、`EOPNOTSUPP`、ring 断粮 |
| kTLS | `/proc/net/tls_stat`、`ethtool -S`、`nstat -az Tls*` | 软/硬卸载计数、失败数 |
| MPTCP | `ss -Mani`、`ip mptcp show`、`sysctl net.mptcp.enabled` | 子流状态、backup、receiver 窗口 |
| socket 内存 | `ss -m`、`/proc/net/sockstat`、`nstat TcpExtTCPMemoryPressures` | 区分单 socket 上限、协议全局压力、memcg |
| netns/conntrack | `ip netns list`、`conntrack -L`、`dmesg` | 统计属于哪个 netns；max 是否全局打满 |

## Common Misconceptions (Quick List)

- **「XDP 能跑一切」**：XDP 在驱动 NAPI 上下文，无 skb/socket，不能睡眠；复杂逻辑交给 tc eBPF 或用户态。
- **「AF_XDP 一定零拷贝」**：只有 `XDP_ZEROCOPY` 且驱动支持 `XSK_POOL` 才是；否则退化为 copy。
- **「tc eBPF 和 cgroup eBPF 一样」**：前者按网卡/包，后者按进程所属 cgroup；上下文与 helper 都不同。
- **「MPTCP 能让单连接带宽翻倍」**：只在多条真实独立路径可用时聚合；共享瓶颈不会变快。
- **「kTLS 在哪都能省 CPU」**：软件 kTLS 省的是用户态-内核拷贝；只有硬件卸载才减轻 CPU。
- **「socket 内存只看 `sk_rcvbuf`」**：还有 `truesize`、`sk_forward_alloc`、协议 `memory_allocated/tcp_mem`、memcg 四层；`ss -m` 只是其中一角。
- **「每个 netns 有自己的 conntrack 哈希表」**：v7.2.7 的 `nf_conntrack_hash` 全局共享；per-netns 是计数与 sysctl 视图，`nf_conntrack_max` 全局上限。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [XDP 与 AF_XDP](/docs/CS/OS/Linux/net/modern/XDP.md)
- [MPTCP](/docs/CS/OS/Linux/net/modern/MPTCP.md)
- [kTLS](/docs/CS/OS/Linux/net/modern/kTLS.md)
- [SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md)
- [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)
- [NAT](/docs/CS/OS/Linux/net/NAT.md)
- [Device](/docs/CS/OS/Linux/net/Device.md)
- [Offload](/docs/CS/OS/Linux/net/Offload.md)
- [SKB 与内存](/docs/CS/OS/Linux/net/SKB.md)

## References

1. Linux v7.2.7: `include/net/xdp.h`, `include/net/xsk_buff_pool.h`, `net/mptcp/`, `net/tls/`, `net/core/sock.c`, `net/core/dev.c`
2. [Linux 内核文档：XDP 与 AF_XDP](https://docs.kernel.org/networking/af_xdp.html)
3. [Linux 内核文档：MPTCP](https://docs.kernel.org/networking/mptcp.html)
4. [Linux 内核文档：Kernel TLS](https://docs.kernel.org/networking/tls.html)
5. [Linux 内核文档：BPF 与 Networking](https://docs.kernel.org/networking/index.html)

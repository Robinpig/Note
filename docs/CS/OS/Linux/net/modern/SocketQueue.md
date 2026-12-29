## Introduction

前面几页讨论的是**包怎么走**；本页讨论**包在 socket 里怎么排队、内存怎么记账**。一个 10Gbps 的连接如果接收端应用读得慢，问题通常不在网卡也不在 TCP 算法，而在 socket 的三条队列与四层内存账本：队列满了会丢包或收缩接收窗口，协议全局账本满了会进入 memory pressure，memcg 满了会直接拒绝分配。

理解这三件事，才能解释以下常见现象：

- 为什么 `ss` 里 `Send-Q` 很小但 `sk_wmem_queued` 很大？（`Send-Q` 是未确认字节，发送队列还含未发送/重传 skb）
- 为什么 `ss -m` 的 `rb` 很大但应用还是读不到数据？（数据在 backlog 或被接收路径裁剪）
- 为什么 `tcp_mem` 没满，容器里的连接却开始丢包？（memcg 账本先到上限）
- 为什么 `SO_RCVBUF` 设了 16MB，实际 `sk_rcvbuf` 只有 8MB？（内核翻倍语义与 `rmem_max` 限制）

<figure>

![socket 队列与内存账本](../../img/linux-net-socket-memory.svg)

</figure>

<p style="text-align: center;">图 1. socket 的三条队列与四层账本：接收队列、发送队列、backlog 分别计入 `sk_rmem_alloc`/`sk_wmem_queued`/`sk_forward_alloc`，再逐级受 socket 上限、协议 `memory_allocated/tcp_mem` 与 memcg 约束。</p>

## The Three Queues

每个 `struct sock` 有三条与网络数据直接相关的队列：

| 队列 | 作用 | 关键字段/计数 |
| :-- | :-- | :-- |
| 接收队列 `sk_receive_queue` | 已完成协议处理、等待应用 `read`/`recvmsg` 的 skb | `sk_rmem_alloc` 记账，上限 `sk_rcvbuf` |
| 发送队列 `sk_write_queue` | TCP 已发送未确认、或待发送/重传的 skb；UDP 主要是 qdisc/驱动反压时的排队 | `sk_wmem_queued` 记账，上限 `sk_sndbuf` |
| backlog 队列 `sk_backlog` | 软中断并发时，socket 正被用户锁住，暂存到达的 skb；解锁后 `release_sock()` 再处理 | 计入 `sk_rmem_alloc`，`sk_backlog.len` |

几个容易混淆的点：

- **TCP 的 `sk_write_queue` 不是“发出去就删”**：skb 进入 write queue 后要等 ACK 覆盖才释放（`tcp_clean_rtx_queue()`），因为重传需要原始数据；所以 `sk_wmem_queued` 反映的是“未被确认 + 待发送”的总量，而 `ss` 的 `Send-Q` 通常只显示 `snd_nxt - snd_una` 的未确认字节数。
- **backlog 不是 socket 队列的替代品**：它是 `release_sock()` 之前的短临界区保护，进程持有 socket 锁时到达的包先排队；如果应用长时间在 `setsockopt`/`getsockopt` 或 `sendmsg` 大块数据时持锁，backlog 会堆积并计入接收内存。
- **UDP 的发送队列**：UDP 不重传，通常 `sk_write_queue` 很短；但 qdisc 反压或驱动队列满时，`udp_sendmsg` 排队等待/返回 `EAGAIN`，`sk_wmem_queued` 也会增长。
- **接收 skb 的 `truesize`**：`sk_rmem_alloc` 记的是 `skb->truesize`（包含 skb head、frags、page 引用份额），不是 payload 字节数；`ss -m` 的 `r` 常比实际数据大几倍。

## The Memory Ledger: Four Levels

一个 socket 的内存不是只看 `Recv-Q`/`Send-Q`，而是四层账本，从内到外：

### Level 1: Per-Socket Limits

- 接收：`sk_rmem_alloc` 与 `sk_rcvbuf` 比较。TCP 在接收路径上通过 `tcp_try_rmem_schedule()` 预检查；超限时不是简单丢包，而是按情况：
  - 已进入接收队列但应用不读：接收窗口收缩到 0，对端停发；
  - backlog 或乱序队列增长：丢弃（`TcpExtTCPRcvQDrop`、`TcpExtPruneOfOFOQueue`）；
- 发送：`sk_wmem_queued` 与 `sk_sndbuf` 比较。超限时 `send()` 阻塞（阻塞 socket）或返回 `EAGAIN`（`O_NONBLOCK`/超时）；TCP 自动调优会调整 `sk_sndbuf`。

### Level 2: Per-Socket Auto-Tuning

- `tcp_rmem[0..2]`：单 TCP socket 的接收缓冲最小/默认/最大；`tcp_moderate_rcvbuf=1`（默认）时 `tcp_rcv_space_adjust()` 每 RTT 按应用消费速度调整 `sk_rcvbuf`，上限 `tcp_rmem[2]`；
- `tcp_wmem[0..2]`：发送侧对应；
- `net.core.rmem_max`/`wmem_max`：`SO_RCVBUF`/`SO_SNDBUF` 显式设置时的上限；显式设置会关掉该 socket 的自动调优；
- **翻倍语义**：`setsockopt(SO_RCVBUF, N)` 内核实际把 `sk_rcvbuf` 设为 `max(2*N, SOCK_MIN_RCVBUF)` 再 clamp 到 `rmem_max`；`SO_RCVBUFFORCE`（需 CAP_NET_ADMIN）可绕 `rmem_max` 但不能绕 `sk_rmem_alloc` 检查。

### Level 3: `sk_forward_alloc` Page Credit

协议层不是每个 skb 都去原子加全局计数，而是按页预支：

- `sk_mem_charge()`/`sk_mem_uncharge()` 维护 `sk_forward_alloc`；
- `__sk_mem_schedule()` 在额度不足时按页（`SK_MEM_QUANTUM`）向协议全局账本申请，成功后 `sk_forward_alloc` 增加；
- `sk_mem_reclaim()` 把多余的 `sk_forward_alloc` 归还给 `sk_prot->memory_allocated`；
- `sk->sk_forward_alloc` 为负是合法中间状态（已被 charge 但尚未向全局账本申请），`sk_mem_reclaim()` 会补账。

### Level 4: Protocol Global Limits and memcg

v7.2.7 的 `__sk_mem_raise_allocated()` 是全局账本与 memcg 的合流点：

```c
int __sk_mem_raise_allocated(struct sock *sk, int size, int amt, int kind)
{
	bool memcg_enabled = false, charged = false;
	struct proto *prot = sk->sk_prot;
	long allocated = 0;

	if (!sk->sk_bypass_prot_mem) {
		sk_memory_allocated_add(sk, amt);
		allocated = sk_memory_allocated(sk);
	}

	if (mem_cgroup_sk_enabled(sk)) {
		memcg_enabled = true;
		charged = mem_cgroup_sk_charge(sk, amt, gfp_memcg_charge());
		if (!charged)
			goto suppress_allocation;
	}

	if (!allocated)
		return 1;

	/* Under limit. */
	if (allocated <= sk_prot_mem_limits(sk, 0)) {
		sk_leave_memory_pressure(sk);
		return 1;
	}

	/* Under pressure. */
	if (allocated > sk_prot_mem_limits(sk, 1))
		sk_enter_memory_pressure(sk);

	/* Over hard limit. */
	if (allocated > sk_prot_mem_limits(sk, 2))
		goto suppress_allocation;

	/* Guarantee minimum buffer size under pressure (either global
	 * or memcg) to make sure features described in RFC 7323 (TCP
	 * Extensions for High Performance) work properly.
	 *
	 * This rule does NOT stand when exceeds global or memcg's hard
	 * limit, or else a DoS attack can be taken place by spawning
	 * lots of sockets whose usage are under minimum buffer size.
	 */
	if (kind == SK_MEM_RECV) {
		if (atomic_read(&sk->sk_rmem_alloc) < sk_get_rmem0(sk, prot))
			return 1;

	} else { /* SK_MEM_SEND */
		int wmem0 = sk_get_wmem0(sk, prot);

		if (sk->sk_type == SOCK_STREAM) {
			if (sk->sk_wmem_queued < wmem0)
				return 1;
		} else if (refcount_read(&sk->sk_wmem_alloc) < wmem0) {
				return 1;
		}
	}

	if (sk_has_memory_pressure(sk)) {
		u64 alloc;

		/* The following 'average' heuristic is within the
		 * scope of global accounting, so it only makes
		 * sense for global memory pressure.
		 */
		if (!sk_under_global_memory_pressure(sk))
			return 1;

		/* Try to be fair among all the sockets under global
		 * pressure by allowing the ones that below average
		 * usage to raise.
		 */
		alloc = sk_sockets_allocated_read_positive(sk);
		if (sk_prot_mem_limits(sk, 2) > alloc *
		    sk_mem_pages(sk->sk_wmem_queued +
				 atomic_read(&sk->sk_rmem_alloc) +
				 sk->sk_forward_alloc))
			return 1;
	}

suppress_allocation:

	if (kind == SK_MEM_SEND && sk->sk_type == SOCK_STREAM) {
```

逐段读：

1. **协议账本累加**：先 `sk_memory_allocated_add(sk, amt)`，拿到 `allocated`（该协议所有 socket 合计，单位字节，由 `tcp_mem`/`udp_mem` 以页换算而来）；`sk_bypass_prot_mem` 为真的特殊内核路径跳过协议账本；
2. **memcg 计费**：若 socket 关联 memcg，先 `mem_cgroup_sk_charge(sk, amt, ...)`；失败直接 `suppress_allocation`——**容器内存上限先于协议全局上限生效**；
3. **低水位以下**：`allocated <= tcp_mem[0]` → 允许并退出 memory pressure；
4. **压力水位以上**：`allocated > tcp_mem[1]` → `sk_enter_memory_pressure(sk)`，让 TCP 收缩发送窗口/延迟分配；
5. **硬上限以上**：`allocated > tcp_mem[2]` → 拒绝（`suppress_allocation`）；
6. **压力下的保底**：即使处于压力，`sk_rmem_alloc < rmem0`（或发送侧 `sk_wmem_queued < wmem0`）仍放行，保证 RFC 7323 要求的最小窗口，避免连接完全卡死；但对端若用大量小 socket 绕过，硬上限仍能兜底；
7. **公平性启发式**：全局压力下，若某个 socket 的 `wmem_queued + rmem_alloc + forward_alloc` 低于所有 socket 平均值，放行它——避免少数大 socket 把内存吃光后所有新连接一起饿死。

失败后的处理（函数后半段）：TCP 发送侧会设置 `sk->sk_prot->memory_pressure`、返回失败让应用阻塞或收窗口；接收侧在 `tcp_try_rmem_schedule()` 中丢弃/裁剪或收缩窗口。

### `tcp_mem` vs `tcp_rmem` vs `SO_RCVBUF`

| 参数 | 作用域 | 单位 | 效果 |
| :-- | :-- | :-- | :-- |
| `net.ipv4.tcp_mem` | 所有 TCP socket 合计 | page | `[低, 压力, 硬上限]`，管协议全局账本 |
| `net.ipv4.tcp_rmem` | 单个 TCP socket | byte | `[min, default, max]`，自动调优范围 |
| `net.ipv4.tcp_wmem` | 单个 TCP socket | byte | 同上，发送 |
| `net.core.rmem_max` | 单个 socket 显式 `SO_RCVBUF` 上限 | byte | clamp `SO_RCVBUF` |
| `net.ipv4.udp_mem` / `udp_rmem_min` | UDP 全局/最小 | page/byte | UDP 对应账本 |

注意：`tcp_mem` 默认按系统内存比例算，容器内看到的 `/proc/sys` 可能是 namespace 视图但仍按宿主内存计算；调小前确认没有依赖大缓冲区的长肥管道业务。

## Observing Queue and Memory State

### ss -m Decoding

`ss -m`（或 `ss -mti`）的 `skmem:(r,rb,t,tb,f,w,o,bl,d)`：

| 字段 | 含义 | 对应内核字段 |
| :-- | :-- | :-- |
| `r` | 接收队列已分配字节 | `sk_rmem_alloc` |
| `rb` | 接收缓冲上限 | `sk_rcvbuf` |
| `t` | 发送侧已分配 | `sk_wmem_alloc` 相关 |
| `tb` | 发送缓冲上限 | `sk_sndbuf` |
| `f` | 页预支余额 | `sk_forward_alloc` |
| `w` | 已排队待发/未确认 | `sk_wmem_queued` |
| `o` | 孤儿 socket 相关计数 | `sk_omem_alloc`（按版本字段名可能不同） |
| `bl` | backlog 计数 | `sk_backlog.len` |
| `d` | drops | socket drop counter（如有） |

读法示例：

- `r` 接近 `rb` 且 `Recv-Q` 很大 → 应用读得慢，接收窗口即将关闭；
- `w` 接近 `tb` 且发送阻塞 → 发送缓冲满；看 `Send-Q` 和拥塞窗口/对端窗口；
- `bl` 非零且持续增长 → 有进程持 socket 锁太久，或 softirq 与用户抢占严重；
- `f` 很大 → 预支页未回收（常见于突发大分配后），会随 `sk_mem_reclaim()` 回落。

### System-Wide

```bash
# 协议全局内存（页）
grep -E 'TCP|UDP' /proc/net/sockstat
cat /proc/sys/net/ipv4/tcp_mem
cat /proc/sys/net/ipv4/tcp_rmem /proc/sys/net/ipv4/tcp_wmem

# 内存压力与丢包事件
nstat -az | grep -E 'TCPMemoryPressures|TCPRcvQDrop|PruneOfOFO|SockOOM|TCPRcvCollapsed|TCPRcvQDrop'
dmesg | grep -iE 'TCP|memory pressure|out of memory'

# 单个连接明细
ss -mti '( sport = :443 )'
ss -mtin state established | head -40

# cgroup v2 下 socket 内存计入 memory.current
cat /sys/fs/cgroup/<path>/memory.current
cat /sys/fs/cgroup/<path>/memory.stat | grep -E 'sock|tcp|kernel'
```

### 容器场景：memcg 与 socket 内存

- v7.2.7 的 `mem_cgroup_sk_charge()` 让 socket 内存进入 memcg 账本；`memory.stat` 里能看到 `sock` 项（部分内核还细分 `tcp`）增长；
- 容器 `memory.max` 打满时，`__sk_mem_raise_allocated()` 会在 memcg charge 失败时直接 suppress，即使宿主 `tcp_mem` 还有余量；
- veth、page_pool、驱动 ring 内存不一定记在 socket 账本里（可能记在设备/slab 或 memcg 的 kernel 项），容器排查要同时看 `memory.stat` 的 `sock`、`kernel`、`slab`；
- `hostNetwork` 或共享 netns 的容器：socket 内存计入宿主协议账本，`tcp_mem`/`nf_conntrack_max` 都是共享的，需要按 namespace 维度监控（conntrack 见 [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)）。

## netns and conntrack: Where the Boundary Lies

网络命名空间（`struct net`）隔离网卡、路由表、netfilter 规则、socket 端口空间、`/proc/net` 视图与 `lo`；但有两处必须跨 namespace 看：

- **`nf_conntrack_hash` 是全局一张表**，per-netns 只有 `nf_conntrack_net` 计数和 `nf_conntrack_count` 视图；`nf_conntrack_max` 是全局上限。完整生命周期、hash 结构、GC、zone 详见 [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)，NAT 映射与 tuple 改写详见 [NAT](/docs/CS/OS/Linux/net/NAT.md)。
- **协议全局内存账本（`tcp_mem`/`udp_mem`）与 socket 的 memcg 归属**：`sk_prot_mem_limits()` 通常取初始 netns 的 sysctl 值，容器内的 `/proc/sys/net/ipv4/tcp_mem` 写入不一定独立生效；真正隔离要依靠 memcg 与 per-netns 的 sysctl 支持（不同内核版本行为有差异，需要现场确认）。

一个包进入 veth 后的典型归属：

1. 宿主机 netns 的 `veth0` 收到包，先过宿主机 netns 的 conntrack（如果启用）；
2. 转发/路由进入容器 netns 的 `veth1`，在容器 netns 内的 conntrack 再走一遍（按包进入的 netns 查找）；
3. 若包在容器 netns 内终结，连接的状态属于容器 netns 的 `nf_conntrack_net.count`，但哈希桶与全局上限共享；
4. socket 接收内存属于容器进程的 memcg（如果 socket 由容器进程创建），也计入全局协议的 `memory_allocated`。

## Common Pitfalls

- **只看 `Recv-Q` 判断接收缓冲**：`Recv-Q` 是队列里的字节数，而限制是 `sk_rmem_alloc`（`truesize`）；小包多时实际内存远大于字节数；
- **把 `tcp_rmem[2]` 当实际接收窗口**：实际窗口受 `sk_rcvbuf`、对端窗口、拥塞窗口、`sk_rmem_alloc` 与自动调优当前值共同决定；
- **`SO_RCVBUF` 设完发现变小**：显式 `setsockopt` 会关闭自动调优并把值翻倍 clamp 到 `rmem_max`；大带宽管道要么用 `tcp_rmem` 自动调优，要么同步调大 `rmem_max` 并设 `SO_RCVBUF`；
- **只看宿主 `tcp_mem` 不看 memcg**：容器 OOM 可能与宿主 `tcp_mem` 无关，先在容器 `memory.stat` 看 `sock` 项与 `memory.events`；
- **把 `ss -m` 的 `t`/`w` 混为一谈**：`t` 是分配总量（含未确认/重传引用），`w` 是排队字节；排查发送阻塞优先看 `w`/`tb` 与拥塞窗口。

## Relationship and Links

- 枢纽：[modern](/docs/CS/OS/Linux/net/modern.md)
- 同组：[XDP](/docs/CS/OS/Linux/net/modern/XDP.md)、[MPTCP](/docs/CS/OS/Linux/net/modern/MPTCP.md)、[kTLS](/docs/CS/OS/Linux/net/modern/kTLS.md)
- 传输层：[TCP/Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)、[TCP](/docs/CS/OS/Linux/net/TCP/TCP.md)
- 内存与 SKB：[SKB](/docs/CS/OS/Linux/net/SKB.md)
- 隔离与连接跟踪：[Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)、[NAT](/docs/CS/OS/Linux/net/NAT.md)

## References

- Linux v7.2.7: `net/core/sock.c`, `include/net/sock.h`, `net/ipv4/tcp_input.c`, `net/ipv4/tcp_ipv4.c`, `include/linux/memcontrol.h`
- [Linux kernel documentation: SO_RCVBUF/SO_SNDBUF and socket memory](https://docs.kernel.org/networking/ip-sysctl.html)
- [Linux kernel documentation: Network Namespaces](https://docs.kernel.org/networking/networking_namespaces.html)
- [Linux kernel documentation: Memory cgroup](https://docs.kernel.org/admin-guide/cgroup-v2.html)

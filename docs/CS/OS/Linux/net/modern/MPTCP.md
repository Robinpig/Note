## Introduction

MPTCP 想解决一个朴素问题：**一条 TCP 连接只能绑定一对地址、走一条路径**，Wi-Fi 切到 5G 就断，双网卡也只能用一张。MPTCP 在 TCP 之上加一层元连接（meta socket），把应用看到的“一条连接”拆成多条真实 TCP 子流（subflow），每条子流仍是一个普通 `struct sock`，有各自四元组、拥塞窗口、重传队列；元 socket 负责数据序号（DSN）分配、调度、乱序重组与路径管理。

v7.2.7 里 MPTCP 的代码分布在 `net/mptcp/`，协议栈对上层仍呈现 `inet_connection_sock`：

```c
struct mptcp_sock {
	/* inet_connection_sock must be the first member */
	struct inet_connection_sock sk;
	u64		local_key;		/* protected by the first subflow socket lock
						 * lockless access read
						 */
	u64		remote_key;		/* same as above */
	u64		write_seq;
	u64		bytes_sent;
	u64		snd_nxt;
	u64		bytes_received;
	u64		ack_seq;
	atomic64_t	rcv_wnd_sent;
	u64		rcv_data_fin_seq;
	u64		bytes_retrans;
	u64		bytes_consumed;
	int		snd_burst;
	int		old_wspace;
	u64		recovery_snd_nxt;	/* in recovery mode accept up to this seq;
						 * recovery related fields are under data_lock
						 * protection
						 */
	u64		bytes_acked;
	u64		snd_una;
	u64		wnd_end;
	u32		last_data_sent;
	u32		last_data_recv;
	u32		last_ack_recv;
	unsigned long	timer_ival;
	u32		token;
	unsigned long	flags;
	unsigned long	cb_flags;
	bool		recovery;		/* closing subflow write queue reinjected */
```

第一成员是 `struct inet_connection_sock sk`，保证 MPTCP socket 能塞进普通 `struct sock *` 的插槽（`sk->sk_prot` 换成 `mptcp_prot`）。`write_seq` 是数据序号（DSN）写指针，`snd_nxt`/`snd_una`/`ack_seq` 维护元层重传与确认，`local_key`/`remote_key`/`token` 来自 `MP_CAPABLE` 握手，`fully_established` 标志在三方密钥交换完成后才置位。

<figure>

![MPTCP 元 socket 与多条子流](../../img/linux-net-mptcp-subflows.svg)

</figure>

<p style="text-align: center;">图 1. MPTCP 的分层：应用只看到一个 meta socket，内部维护 DSN 与重传队列，发送调度器从多条 TCP 子流中选一条；子流共享拥塞控制但各自维护窗口与路径。</p>

## Protocol: Options and Connection Lifecycle

MPTCP 不发明新传输层，而是在 TCP 选项里携带控制信息。核心选项：

| 选项 | 含义 | 出现阶段 |
| :-- | :-- | :-- |
| `MP_CAPABLE` | 协商 MPTCP 能力并交换两端 key | 三次握手 SYN/SYNACK/ACK |
| `MP_JOIN` | 新子流绑定到已有 MPTCP 连接，带 token + HMAC | 建子流三次握手 |
| `DSS` | Data Sequence Signal：DSN、ACK、接收窗口、数据级 ACK | 数据阶段 |
| `ADD_ADDR` / `REMOVE_ADDR` | 通告/撤销本端可用地址 | 路径管理 |
| `MP_PRIO` | 子流标记 backup / 优先级 | 调度 |
| `MP_FAIL` | 子流校验失败通知，可触发重注入 | 错误处理 |
| `MP_FASTCLOSE` | 快速关闭整条连接 | 异常关闭 |

生命周期可以压缩成四步：

1. **握手**：客户端 SYN 带 `MP_CAPABLE`，服务端 SYNACK 回应 key；若对端/中间盒不支持，连接 **fallback** 成普通 TCP，应用无感知。这一步只协商能力与 key，不建额外子流。
2. **建子流**：两端按 `ip mptcp endpoint` 配置或用户态 PM 决策，用 `MP_JOIN` 发起额外子流。每条子流有自己的 SYN/ACK 与四元组，`token` 用来找到所属 meta socket，HMAC 证明自己持有 key。
3. **数据调度**：应用 `send()` 的数据进入元 socket 写队列，元层分配连续 DSN，再由调度器挑选子流发送；子流收到后正常 TCP ACK，同时用 `DSS` 对端确认数据级 ACK。
4. **重组与恢复**：接收端按 DSN 把多条子流收到的数据重组为有序字节流；某条子流丢包/断连时，元层 `recovery` 队列可把未确认数据重注入到另一条子流，应用不感知单路径故障。

### Fallback 的边界

MPTCP 不是“开了就一定生效”：

- 对端未开 MPTCP（无 `MP_CAPABLE`）→ 普通 TCP；
- 中间设备剥离未知 TCP 选项 → 握手看似成功但后续选项被丢，子流无法建立或 DSS 丢失；
- 本端 `sysctl net.mptcp.enabled=0` → 不监听 MPTCP 端口；
- `ip mptcp limits` 中的 `subflows_max`/`add_addr_accepted` 默认较小，对端通告多个地址也只建少量子流。

## Path Management

路径管理（PM）决定“何时、对哪个地址建子流”：

- **内核 PM（默认 `MPTCP_PM_TYPE_KERNEL`）**：通过 generic netlink 配置端点，内核自己处理 `ADD_ADDR` 并创建子流；
- **用户态 PM（`MPTCP_PM_TYPE_USERSPACE`）**：内核只上报事件（new address、subflow 建立/关闭等），由 `mptcpd` 等守护进程决策，适合需要与路由/策略联动的场景。

`ip mptcp endpoint` 的 flag 语义是考试重点：

| flag | 含义 |
| :-- | :-- |
| `signal` | 把本端地址通过 ADD_ADDR 通告给对端 |
| `subflow` | 允许对端用该地址主动发起子流（或本端主动建） |
| `backup` | 该端点建出的子流是备份路径（主路径不可用才用） |
| `fullmesh` | 主动与对端所有已通告地址建立子流 |
| `implicit` | 隐式端点：本机绑定该地址的 socket 自动纳入 MPTCP 管理 |

常用配置：

```bash
# 确认 MPTCP 可用
sysctl net.mptcp.enabled
ip mptcp show

# 限制子流与接受 ADD_ADDR 数量
ip mptcp limits set subflows 2 add_addr_accepted 2

# 添加端点：eth0 地址 signal+subflow，5G 接口 backup
ip mptcp endpoint add 192.168.1.10 dev eth0 signal subflow
ip mptcp endpoint add 10.0.0.20 dev wwan0 signal subflow backup
ip mptcp endpoint show
```

注意：endpoint 的地址必须属于对应 `dev`，且路由表里到对端的路由要能走该 dev；只加 endpoint 不加路由，子流 SYN 会从错误接口出去或直接被路由拒绝。

## Scheduling: Where the Next Segment Goes

发送调度器在 `mptcp_subflow_get_send()` 中实现，核心思路不是“轮询均分”，而是 **估算哪条子流先把当前排队的数据发完**：

```c
struct sock *mptcp_subflow_get_send(struct mptcp_sock *msk)
{
	struct subflow_send_info send_info[SSK_MODE_MAX];
	struct mptcp_subflow_context *subflow;
	struct sock *sk = (struct sock *)msk;
	u32 pace, burst, wmem;
	int i, nr_active = 0;
	struct sock *ssk;
	u64 linger_time;
	long tout = 0;

	/* pick the subflow with the lower wmem/wspace ratio */
	for (i = 0; i < SSK_MODE_MAX; ++i) {
		send_info[i].ssk = NULL;
		send_info[i].linger_time = -1;
	}

	mptcp_for_each_subflow(msk, subflow) {
		bool backup = subflow->backup || subflow->request_bkup;

		trace_mptcp_subflow_get_send(subflow);
		ssk =  mptcp_subflow_tcp_sock(subflow);
		if (!mptcp_subflow_active(subflow))
			continue;

		tout = max(tout, mptcp_timeout_from_subflow(subflow));
		nr_active += !backup;
		pace = subflow->avg_pacing_rate;
		if (unlikely(!pace)) {
			/* init pacing rate from socket */
			subflow->avg_pacing_rate = READ_ONCE(ssk->sk_pacing_rate);
			pace = subflow->avg_pacing_rate;
			if (!pace)
```

读这段：

- 遍历所有 subflow，跳过 `!mptcp_subflow_active()`；
- `backup`（包括 `request_bkup`）标记的子流进入 backup 桶，其余进入 active 桶；
- `linger_time = sk_wmem_queued << 32 / pace`，其中 `pace = avg_pacing_rate`（没有则用 `sk_pacing_rate` 初始化）；`linger_time` 小表示“这条子流排空快”，优先选；
- 若没有任何 active 子流（全忙/全是 backup），再退而选个 backup；
- 选中的 active 子流若 `!sk_stream_memory_free(ssk)`（窗口满/内存受限）则返回 NULL，让上层把数据暂存到元 socket，稍后重试或走其他子流。

后续代码（本页不继续大段引用，可对照 v7.2.7 源码）还有一段 BLEST 算法的注释：为了避免较快链路被较慢链路拖住造成队头阻塞，调度器会估算快路径的 linger time，判断“已排队数据是否多到值得启用慢路径”，否则只用快路径。这就是为什么 **MPTCP 的默认调度是“最小排空时间优先”而不是“平均分摊”**：它天然偏向快路径，慢路径只在 backlog 足够大时参与。

发送时几个约束：

- 若子流 TCP 窗口不足，数据不会丢失，而是 `mptcp_data_frag` 保留在元层重传队列，等窗口打开重新调度；
- 重传（`recovery` 状态）可把未确认数据重注入其他子流，但要遵守 DSN 与校验规则；`MP_FAIL` 用于子流校验失败时协调重注入；
- 接收端按 DSN 重组，允许不同子流乱序到达；应用层看到的是按 DSN 排序的字节流。

## Observing MPTCP

```bash
# 查看 MPTCP 连接与子流（-M 显示 MPTCP 信息）
ss -M -a
ss -Mani

# 端点、限制、全局开关
ip mptcp endpoint show
ip mptcp limits show
sysctl net.mptcp.enabled

# 内核统计与调试
nstat -az | grep -i mptcp
cat /proc/net/mptcp_net/mptcp 2>/dev/null
dmesg | grep -i mptcp
```

`ss -Mani` 里重点看：

- 每条 subflow 的本地/远端地址、状态（ESTABLISHED/backup）、窗口与 pacing；
- 元 socket 的 `bytes_sent`/`bytes_received`/`cb_flags` 是否在增长；
- 是否有 subflow 卡在 `SYN_SENT`（路由不通、`MP_JOIN` 被中间设备丢弃、对端 token 不匹配）。

排障顺序建议：

1. `sysctl net.mptcp.enabled` 与对端是否都开启；
2. `ss -M` 是否只有一条子流：先看 `ip mptcp endpoint` 是否配置、是否有 `signal/subflow`；
3. 子流 `SYN_SENT` 不 ESTABLISHED：查 `dev` 是否 up、路由是否走该端点、防火墙是否放行 `MP_JOIN`；
4. 应用没变快：`ss -Mani` 看流量是否都被调度到 backup 或单条快路径，确认瓶颈是否共享同一出口；
5. 监控 `nstat -az MPTcp*` 里的 fallback、subflow 建连失败、token 错误计数。

## Common Misconceptions

- **“MPTCP 一定让带宽翻倍”**：只有两条真实独立路径、且元层调度愿意同时使用它们才会聚合；同网卡两个地址、同一出口瓶颈、全为 backup 时不会更快。
- **“MPTCP 能解决单 TCP 的多路径哈希乱序”**：不能。单个 TCP 四元组被 ECMP 哈希到不同路径导致的乱序，MPTCP 也救不了；MPTCP 解决的是**显式多条子流**之间的调度与重组。
- **“开 MPTCP 后所有流量自动多路径”**：只有监听端/连接端都支持 `MP_CAPABLE` 且配置了 endpoint/route 的连接；不支持的连接会 fallback 到普通 TCP。
- **“MPTCP 子流各自有独立拥塞控制所以互不影响”**：每条子流确实是独立 TCP 拥塞控制，但元层调度、重注入、共享 socket 内存与接收重组把它们耦合在一起；`sk_wmem_queued` 满时所有子流都受影响。
- **“内核 PM 不用配置”**：默认 limits 很保守，且不会自动为所有本机地址建子流；需要显式 endpoint 与 limits。

## Relationship and Links

- 枢纽：[modern](/docs/CS/OS/Linux/net/modern.md)
- 同组：[XDP](/docs/CS/OS/Linux/net/modern/XDP.md)、[kTLS](/docs/CS/OS/Linux/net/modern/kTLS.md)、[SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md)
- TCP 基础：[TCP](/docs/CS/OS/Linux/net/TCP/TCP.md)、[Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md)、[Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md)
- 路由与邻居：[Route](/docs/CS/OS/Linux/net/Route.md)、[Neighbor](/docs/CS/OS/Linux/net/Neighbor.md)

## References

- Linux v7.2.7: `net/mptcp/protocol.h`, `net/mptcp/protocol.c`, `net/mptcp/sched.c`, `net/mptcp/options.c`, `net/mptcp/pm_netlink.c`
- [Linux kernel documentation: MPTCP](https://docs.kernel.org/networking/mptcp.html)
- [mptcpd 文档（用户态路径管理）](https://mptcpd.mptcp.dev/)

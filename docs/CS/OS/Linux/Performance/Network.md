## Introduction

网络排查的困难在于**它的指标是间接的**。你看到的"请求超时"，可能发生在任何一个环节：

```
应用 socket → 内核发送队列 → 网卡发送队列 → 物理链路 →
对端接收队列 → 对端处理 → 回程 ...
```

每一环都有独立的瓶颈表现，而从客户端看到的现象往往是同一个：**超时**。

网络维度排查的第一课是**先分清方向**：是"发不出去"还是"收不进来"？是"带宽不够"还是"延迟高"？是"包丢了"还是"包到了但应用没读"？这三个问题需要完全不同的工具。

第二课是**明确 TCP 段 vs 应用数据**。"吞吐只有 50MB/s" 可能意味着链路带宽是 1Gbps 但应用每次只发 1KB 小包（被延迟限制），也可能意味着链路真的只有 50MB/s。这两者要用不同方法区分（见"带宽瓶颈的两种形态"）。

## Where the Numbers Come From

### The softnet Statistics

内核的每 CPU 网络处理统计在 `/proc/net/softnet_stat`。v7.2 里由 `net/core/net-procfs.c` 的 `softnet_seq_show()` 生成：

```c
static int softnet_seq_show(struct seq_file *seq, void *v)
{
	struct softnet_data *sd = v;
	u32 input_qlen = softnet_input_pkt_queue_len(sd);
	u32 process_qlen = softnet_process_queue_len(sd);
	unsigned int flow_limit_count = 0;

#ifdef CONFIG_NET_FLOW_LIMIT
	struct sd_flow_limit *fl;

	rcu_read_lock();
	fl = rcu_dereference(sd->flow_limit);
	/* Pairs with WRITE_ONCE() in skb_flow_limit() */
	if (fl)
		flow_limit_count = READ_ONCE(fl->count);
	rcu_read_unlock();
#endif

	/* the index is the CPU id owing this sd. Since offline CPUs are not
	 * displayed, it would be othrwise not trivial for the user-space
	 * mapping the data a specific CPU
	 */
	seq_printf(seq,
		   "%08x %08x %08x %08x %08x %08x %08x %08x %08x %08x %08x %08x %08x "
		   "%08x %08x\n",
		   READ_ONCE(sd->processed),
		   numa_drop_read(&sd->drop_counters),
		   READ_ONCE(sd->time_squeeze), 0,
		   0, 0, 0, 0, /* was fastroute */
		   0,	/* was cpu_collision */
		   READ_ONCE(sd->received_rps), flow_limit_count,
		   input_qlen + process_qlen, (int)seq->index,
		   input_qlen, process_qlen);
	return 0;
}
```

15 个字段（从左到右）：

| 列 | 字段 | 含义 | 排查价值 |
| --- | --- | --- | --- |
| 1 | `processed` | 处理完成的包数 | 差分算 PPS |
| 2 | `dropped` | **丢包数** | **列 2 非零 = 丢包，核心指标** |
| 3 | `time_squeeze` | 因预算耗尽而延后处理的次数 | 高 = 软中断处理不过来 |
| 4 | `cpu_collision` | （v7.2 已弃用） | — |
| 5 | `received_rps` | RPS 转发到这个 CPU 的包数 | 配合 RPS 配置看 |
| 6 | `flow_limit_count` | 触发 flow limit 的次数 | 高 = 被限流 |
| 7 | 合并 | `input_qlen + process_qlen` | **当前积压的包队列长度** |
| 8 | `cpu` | CPU id | |
| 9 | `input_qlen` | 输入队列长度 | 收包积压 |
| 10 | `process_qlen` | 处理队列长度 | 协议栈处理积压 |

**关键判读**：

- **列 2 (`dropped`) 非零** → 内核**丢包了**。这不是"网络拥塞丢包"（那种在网卡侧），而是**内核收包队列溢出**——包到了网卡，但 CPU 来不及取，于是被内核丢弃。这是"CPU 没满但网络丢包"的唯一解释。
- **列 3 (`time_squeeze`) 非零** → NAPI 的 `budget` 不够用。NAPI 每次 poll 处理的包数有上限（`net.core.dev_weight` 默认 64），处理不完就得把 skb 塞回队列并标记 `time_squeeze`，**这会导致丢包**。
- **列 9/10 非零** → 队列有积压，CPU 跟不上网络速率。

列 7（合并队列长度）是**瞬时值**，列 2/3 是**累计值**——差分和快照的读法不同。

```shell
# 看每 CPU 的丢包与积压
cat /proc/net/softnet_stat

# 差分算每秒丢包数
python3 - <<'EOF'
import time
def read():
    rows = []
    with open('/proc/net/softnet_stat') as f:
        for line in f:
            p = line.split()
            if len(p) >= 3:
                rows.append((int(p[1], 16), int(p[2], 16), int(p[0], 16)))
    return rows
a = read(); time.sleep(5); b = read()
print(f"{'cpu':>4} {'dropped/s':>10} {'squeeze/s':>10} {'pps':>10}")
for i, (d2, d3, d1) in enumerate(b):
    da, db, dc = a[i]
    print(f"{i:>4} {(d2-da)/5:>10.0f} {(d3-db)/5:>10.0f} {(d1-dc)/5:>10.0f}")
EOF
```

### The TCP Statistics

TCP 层统计在 `/proc/net/netstat` 与 `/proc/net/snmp`（`nstat` 命令读的就是它们）。`net/ipv4/proc.c` 里的 `TcpExt:` 段包含大量诊断用计数器，排查时最常用的是：

| 计数器 | 含义 | 判读 |
| --- | --- | --- |
| `TcpRetransSegs` | **重传段数** | 与 `TcpOutSegs` 相除 = 重传率，> 1% 需关注 |
| `TCPTimeouts` | **重传超时次数** | 非零 = 严重丢包（RTO 触发） |
| `TCPFastRetrans` | 快速重传次数 | 非零 = 收到乱序/丢包 ACK |
| `TCPSlowStartRetrans` | 慢启动重传 | 拥塞或丢包 |
| `ListenOverflows` | accept 队列溢出 | **连接被拒的根因** |
| `ListenDrops` | 监听队列丢连接 | 同上 |
| `TCPMemoryPressures` | 内存压力导致的问题 | 与内存维度交叉 |
| `TCPAbortOnMemory` | 内存不足导致连接中止 | 交叉到 Memory 篇 |
| `TCPSpuriousRTOs` | 虚假重传超时 | 高 = 有 spurious RTO 问题 |
| `TCPBacklogCoalesce` | 接收队列合并 | 正常优化 |

**`ListenOverflows` / `ListenDrops` 是"连接超时/连接被拒"的第一现场**。它们非零意味着 `somaxconn`（accept 队列上限）或 `tcp_max_syn_backlog`（SYN 队列上限）不够——**服务端 accept 得太慢**，客户端表现为连接超时。这类问题在应用日志里往往只看到 "connection timeout"，完全看不出是内核队列满了。

```shell
# nstat 差分看重传率
nstat -az | grep -E 'TcpRetransSegs|TcpOutSegs|TCPTimeouts|ListenOverflows|ListenDrops'

# 或用 netstat 的汇总
netstat -s | grep -i -E 'retransmit|overflow|drop'
```

### The Link Statistics

网卡层统计在 `/proc/net/dev` 和 `ip -s link`：

```shell
ip -s link show eth0
cat /proc/net/dev
```

关键列：`RX dropped` / `TX dropped` / `errors` / `overruns`。

- **RX errors 非零** → 物理层问题（网线、模块、光模块、网卡故障）；
- **RX dropped 非零** → 网卡接收队列满（`ethtool -g` 看 ring buffer 大小）；
- **TX dropped 非零** → 发送队列满。

## The Diagnostic Order for Network

### Step 1: Confirm Which Side

```shell
# 服务端连接状态分布
ss -s

# 按状态统计（ESTAB 数量、Recv-Q/Send-Q 堆积）
ss -tan | awk '{print $1}' | sort | uniq -c | sort -rn
ss -tan state established | wc -l

# Recv-Q 堆积 = 应用读得慢
ss -tan | awk 'NR>1 && $2 ~ /:/ {split($2,a,":"); if (a[2] > 0) print}' | head
```

`ss -s` 的输出直接给出总连接数、TCP 连接估计值，以及各种错误计数（retransmit、orphan、tw、alloc 等）。

**`Recv-Q` 大而 `Send-Q` 为 0** → 应用读得慢（应用层瓶颈）。
**`Send-Q` 大** → 对端接收慢或网络拥塞。

### Step 2: Check for Kernel-Level Packet Loss

```shell
# 关键：softnet 的 dropped 列
cat /proc/net/softnet_stat | awk '{print $2}'
```

**这是网络排查最容易被跳过、也最关键的一步。** 很多"网络丢包"的问题实际上是**内核收包队列溢出**——包根本没进到应用的 socket 缓冲区。应用层抓包（tcpdump）会看到包，但应用仍然收不到，矛盾的现象由此而来。

出现 overflow 时，调大 NAPI 预算和队列长度：

```shell
# NAPI 每次 poll 的包数预算（默认 64）
sysctl net.core.dev_weight

# 收包队列长度
sysctl net.core.netdev_max_backlog

# 某个网卡的最大排队
sysctl net.core.netdev_budget net.core.netdev_budget_usecs
```

### Step 3: Check Retransmission

重传是网络质量最直接的信号：

```shell
# 重传率
nstat -az | grep -E '^TcpRetransSegs|^TcpOutSegs'
```

重传率 = ΔTcpRetransSegs / ΔTcpOutSegs。

- **< 0.1%** → 正常；
- **0.1% ~ 1%** → 值得关注，取决于业务；
- **> 1%** → 网络有问题；
- **伴随 `TCPTimeouts` 非零** → 严重。

重传高时，**先确认是网络丢包还是接收端处理慢**。判据：如果是接收端应用处理慢，客户端的重传会伴随 `Recv-Q` 积压。

### Step 4: Check RTT

```shell
# RTT 统计
ss -ti dst 10.0.0.1

# 或用 ping
ping -c 100 -i 0.1 10.0.0.1
```

`ss -ti` 输出里的 `rtt` / `rttvar` 是内核维护的 TCP RTT 估计。**RTT 是带宽延迟积（BDP）的输入**，也是"延迟受限"还是"带宽受限"的判据。

## Bandwidth Bottleneck: Two Shapes

"吞吐上不去"有两种完全不同的形态，区分它们是网络排查的核心技能。

### Shape 1: Bandwidth-Limited

链路的实际带宽 < 需要的带宽。

判据：**RTT 稳定，吞吐接近链路带宽上限，且增大窗口不能带来提升**。

```shell
# 测链路带宽（iperf3）
iperf3 -c <server> -t 30
iperf3 -c <server> -t 30 -R        # 反向
iperf3 -c <server> -t 30 -P 4      # 4 条并发流
```

**`iperf3` 的单流 vs 多流对比是判据**：单流吞吐低、多流吞吐高 → 单流受延迟限制（BDP 不足），不是带宽不足。

### Shape 2: Latency-Limited

链路带宽足够，但 RTT 太高，导致 BDP 窗口装不下数据。

判据：**单流吞吐 ≈ BDP / RTT**。

```
BDP = 带宽 × RTT
例：100 Mbps × 100 ms = 1.25 MB
```

这时 100 Mbps 的链路，单 TCP 流实际只能跑约 10 MB/s（1.25MB / 100ms）。**增大 TCP 窗口就能提升吞吐**，而不是换带宽。

Linux 的默认 TCP 窗口：

```shell
sysctl net.ipv4.tcp_rmem net.ipv4.tcp_wmem
sysctl net.core.rmem_max net.core.wmem_max
```

`tcp_rmem` 是三值（min/default/max），`rmem_max` 是 `setsockopt(SO_RCVBUF)` 的上限。**应用可以设很大的 SO_RCVBUF，但如果 `net.core.rmem_max` 太小，内核会静默截断**——这是"我明明设了 64MB 缓冲，怎么没用"的经典原因。确认方式：

```shell
ss -ti | grep -o 'rcv_space[^ ]*'
```

**增大窗口的现代做法是 BBR**，而不是手工调 `tcp_rmem`。BBR 的原理就是基于 BDP 估算来动态调整发送窗口，机制见 [BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)。`net.ipv4.tcp_congestion_control` 可查看当前使用的算法。

## UDP and Packet Loss

UDP 没有重传，丢包就是丢包。所以 UDP 的排查要分开看**收**和**丢**：

```shell
# UDP 丢包（内核统计）
nstat -az | grep -E 'Udp(InErrors|NoPorts|RcvbufErrors|SndbufErrors|InDatagrams|OutDatagrams)'

# 接收队列溢出
netstat -su | grep -i udp
```

关键字段：

| 字段 | 含义 | 对策 |
| --- | --- | --- |
| `UdpRcvbufErrors` | **socket 接收缓冲区满** | 调大 `net.core.rmem_max` + 应用侧 `SO_RCVBUF` |
| `UdpSndbufErrors` | 发送缓冲区满 | 调大 `net.core.wmem_max` |
| `UdpInErrors` | 校验和等错误 | 网络质量/硬件 |
| `UdpNoPorts` | 无监听端口 | 应用未启动或端口错 |

**`UdpRcvbufErrors` 是 UDP 丢包的头号原因**，而且它完全在应用可控范围内——调 `SO_RCVBUF` 就行。

QUIC 走 UDP，所以这条链路对 QUIC 服务同样适用。

## The Socket Buffer Dimension

网络吞吐的三个约束：**带宽、延迟、缓冲区**。缓冲区太小，吞吐就被窗口限制住。

```shell
# 当前系统上限
sysctl net.core.rmem_max net.core.wmem_max net.core.rmem_default
sysctl net.ipv4.tcp_rmem net.ipv4.tcp_wmem

# 某个 socket 的实际缓冲区
ss -ti | grep -E 'rcv_space|snd_space'
```

**排查顺序**：

1. 应用有没有设 `SO_RCVBUF` / `SO_SNDBUF`？
2. 设的值有没有超过 `net.core.rmem_max` / `wmem_max`？（超了会被截断）
3. `ss -ti` 里的 `rcv_space` 是当前**实际剩余**空间，接近 0 就说明缓冲区用满了 → 上游发得太快或下游读得太慢。

## Interrupt and Softirq Distribution

网络收包在软中断里处理，所以**网卡中断打在哪几个核**，直接决定了收包能力。

```shell
# 网卡的中断亲和性
ethtool -l eth0        # 队列数
ethtool -c eth0        # 中断合并参数

# 软中断分布
grep NET_RX /proc/softirqs
```

**问题场景：所有 NET_RX 都落在 CPU 0**。这会让单核成为收包瓶颈，其他核闲着。此时启用 **RPS**（把收包负载分摊到多核）：

```shell
sysctl net.core.rps_sock_flow_entries
# 给网卡所在队列设 RPS
echo 3 > /sys/class/net/eth0/queues/rx-0/rps_cpus
```

RPS 的完整机制见 [NAPI](/docs/CS/OS/Linux/net/NAPI.md)。

另外注意 **irqbalance**：很多云镜像默认不装或没跑 irqbalance，导致中断分布不均。检查：

```shell
systemctl status irqbalance
```

## Listening Queue Overflow

服务端"连接超时"的独立机制——与带宽无关。

```shell
# 内核统计
nstat -az | grep -E 'ListenOverflows|ListenDrops'

# 当前配置
sysctl net.core.somaxconn
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv4.tcp_abort_on_overflow
```

**`somaxconn`** 是 accept 队列（已完成三次握手、等待应用 `accept()`）的长度上限。应用 accept 慢 → 队列满 → 新连接被丢弃 → 客户端重传 SYN → 最终超时。

> [!TIP]
>
> 排查这类问题时，`ss -ltn` 的 **Recv-Q**（对 LISTEN socket 就是 accept 队列长度）如果长期接近 `somaxconn`，说明 accept 消费不过来——应用层存在"连接建立了但没及时 accept"的问题，通常是事件循环卡住或 `accept` 调用被串行化了。

对应到应用侧，Nginx 的 `backlog` 参数、`net.core.somaxconn`、以及 `tcp_abort_on_overflow`（是否直接 RST 而不是静默丢弃）三者共同决定这个行为。

## Connection State Analysis

```shell
# 各状态连接数
ss -tan | awk '{print $1}' | sort | uniq -c

# TIME_WAIT 数量（连接池耗尽的常见原因）
ss -tan state time-wait | wc -l

# 找出本地端口耗尽的迹象
ss -tan | awk '{split($2,a,":"); print a[2]}' | sort -n | uniq -c | tail -20
```

**TIME_WAIT 堆积**是短连接应用的经典问题：主动关闭方在 TIME_WAIT 里停留 2MSL（默认 60 秒），大量短连接会导致本地端口耗尽、连接建立失败。解法是**连接池**（长连接复用），而不是调内核参数——`tcp_tw_reuse` 在新内核上已不推荐（它有安全风险且效果有限）。

## Tuning Levers

| 手段 | 适用场景 | 风险 |
| --- | --- | --- |
| 调 `net.core.rmem_max` / `wmem_max` | UDP 丢包、大响应体 | 占内存 |
| 调 `net.core.dev_weight` | `time_squeeze` 高 | 占用 CPU 太久 |
| 调 `net.core.netdev_max_backlog` | softnet 队列积压 | 占内存 |
| RPS / RFS / XPS | 多队列网卡、中断不均 | 额外 CPU 开销 |
| 启用 BBR | 高延迟链路、吞吐受限 | 与某些中间设备兼容性 |
| 调 `somaxconn` + 应用 backlog | `ListenOverflows` 非零 | 队列内存 |
| TCP Fast Open | 短连接建连开销 | 对端必须支持 |
| 减少 TIME_WAIT | 短连接应用 | **优先用连接池** |

**调优顺序建议**：先确认真实瓶颈（是收包丢包？是重传？是窗口太小？是 accept 队列满？），再改对应的那一个参数。

## Cross-Dimension Masquerading

网络问题很少纯粹是网络问题。三种最常见的伪装：

1. **伪装成应用慢** —— 实际是 `ListenOverflows`（accept 队列满）或 `softnet_stat` 的 dropped 列非零（内核收包溢出）。应用看到的都是"请求超时"，但根因在内核队列，调应用代码无用。
2. **伪装成 CPU 问题** —— 收包软中断（`NET_RX`）吃满 CPU，或 RPS 把负载摊开后总 CPU 上升。此时 CPU 排查会指向 `ksoftirqd`，而真正的解法是网卡多队列 / 中断亲和性，见 [CPU](/docs/CS/OS/Linux/Performance/CPU.md?id=soft-interrupts)。
3. **伪装成内存问题** —— `TCPAbortOnMemory` / `TCPMemoryPressures` 非零时，连接被内存压力中止；`UdpRcvbufErrors` 则是 socket 缓冲区不够。见 [Memory](/docs/CS/OS/Linux/Performance/Memory.md)。

反过来，**内存问题也会伪装成网络问题**：内存不足触发 swap，swap 换入让磁盘打满，应用整体变慢——此时看网络指标一切正常。

## Common Misjudgments

| 错误结论 | 实际情况 | 怎么区分 |
| --- | --- | --- |
| "抓包看到包了，所以网络没问题" | 内核收包队列溢出，socket 没收到 | `softnet_stat` 的 dropped 列 |
| "QPS 上不去就是带宽不够" | 可能是延迟受限（BDP 不足） | `iperf3` 单流 vs 多流 |
| "重传高就是网络丢包" | 可能是对端处理慢导致 ACK 延迟 | 看 `Recv-Q` 是否积压 |
| "TCP 窗口设了没用" | 被 `net.core.rmem_max` 截断 | `ss -ti` 的 `rcv_space` |
| "连接超时是网络问题" | 可能是 accept 队列溢出 | `ListenOverflows` / `ss -ltn` 的 Recv-Q |
| "网卡 %util 高就是网卡满了" | 多队列下 %util 失真（如同 NVMe 磁盘） | 看 `ip -s link` 的错误/丢包列 |
| "UDP 丢包是网络抖动" | 多半是 `UdpRcvbufErrors` | `nstat` 的 UDP 计数 |
| "TIME_WAIT 多就调 tcp_tw_reuse" | 根因是短连接没有池化 | 改连接池 |
| "开了 RPS 性能就变好" | RPS 有额外 CPU 开销 | 对比 CPU 使用率 |

## Links

- [性能排查总纲](/docs/CS/OS/Linux/Performance/README.md)
- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [NAPI 收包主线](/docs/CS/OS/Linux/net/NAPI.md)
- [BBR 拥塞控制](/docs/CS/OS/Linux/net/TCP/BBR.md)
- [PSI 压力失速](/docs/CS/OS/Linux/mm/PSI.md)
- [TCP 实现详解](/docs/CS/OS/Linux/net/TCP/TCP.md)

## References

1. [Linux Network Tuning — sysctl(5) 与 kernel documentation](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)
2. [Softnet_stat — Linux Documentation](https://www.kernel.org/doc/Documentation/networking/softnet_stat.txt)
3. [nstat — network statistics tool](https://www.mankier.com/5/nstat)
4. [iproute2 — ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html)
5. [TCP Congestion Control — kernel.org documentation](https://www.kernel.org/doc/html/latest/networking/tcp.html)

## Introduction

版本基线 **v7.2.7**。

网络排障要按协议层从下往上排查（"It's always DNS" 之前先排除物理/连通性）：**链路层 → IP 层 → 传输层 → 应用层**。每一层都有对应的"证据来源"：硬件计数器、内核统计、套接字状态、协议交互、抓包。工具只是拿到证据的手段，真正要建立的是**每层正常/异常的可观测判据**以及"从下往上逐层排除、拿到结论就停"的纪律。

本篇按层归类常用工具与命令组合，并给出排障路径与高频故障模式。总工具索引见 [Tools](/docs/CS/OS/Linux/Tools/Tools.md)；HTTP 客户端侧的分段耗时见 [curl](/docs/CS/OS/Linux/Tools/curl.md)；网络原理见 [Computer Network](/docs/CS/CN/CN.md)。

<div style="text-align: center;">

![Linux 网络排障：分层工具与证据链](../img/linux-net-tools.svg)

</div>

<p style="text-align: center;">图 1. Linux 网络排障：分层工具与证据链：左列是链路层与网卡，中列是 IP 层与丢包定位，右列是传输层与应用层；底部是排障路径、端口连不上的三类原因与常见状态堆积。</p>

## Link Layer

### Interface and Driver State

```shell
ip -br link                 # 所有接口简表：UP/DOWN、MTU、MAC
ip -s link show eth0        # RX/TX 包数、错误、丢弃——先看基线再取差
ethtool eth0                # Speed/Duplex/Link detected、Auto-negotiation
ethtool -S eth0 | grep -iE 'err|drop|crc|fifo'
ethtool -g eth0             # ring buffer 大小（当前/最大）
ethtool -l eth0             # 队列数（RSS/RPS 与中断均衡）
ethtool -i eth0             # 驱动、固件版本
```

判读要点：

- **`Speed`/`Duplex` 与预期不符**（如千兆协商成百兆、半双工）是吞吐差、丢包、延迟抖动的头号嫌疑；用 `ethtool -r eth0` 重新协商或检查线缆/交换机端口；
- **`ethtool -S` 的 `rx_crc_errors`、`rx_over_errors`、`rx_length_errors`** 指向物理/帧层（坏线、光模块、双工不匹配）；**`rx_fifo_errors`、`rx_dropped`、`rx_no_buffer_count`** 指向主机侧来不及收包——增大 ring（`ethtool -G eth0 rx 4096`）、调 `net.core.netdev_max_backlog` 或排查软中断 CPU 饱和；
- **`tx_carrier_errors`、`tx_errors`** 看线缆/交换机对端；`tx_dropped` 常见于 qdisc 队列满；
- `ip -s link` 的 `errors/dropped` 是内核侧汇总，与 `ethtool -S` 的硬件计数对照能区分"网卡硬件丢"还是"协议栈丢"。

### ARP / Neighbor and Layer 2

```shell
ip neigh                 # ARP/NDISC 邻居表：REACHABLE/STALE/FAILED
ip neigh get 192.168.1.1 # 查某目标对应的 MAC 与状态
arping -I eth0 192.168.1.1
```

同网段不通先看邻居表是否为 `FAILED`/`INCOMPLETE`：VLAN 错、子网掩码错（以为同网段其实要过网关）、ARP 被隔离（私网/VLAN/VXLAN 不通）都会表现成"ping 网关不通但网卡 up"。跨网段时 ARP 只解析**网关**，不通要先看默认路由与网关 ARP。

### Traffic Control and Weak Network

```shell
tc qdisc add dev eth0 root netem delay 100ms 20ms distribution normal loss 1%
tc qdisc show dev eth0
tc qdisc del dev eth0 root
```

`tc netem` 用于复现弱网（延迟、抖动、丢包、乱序、重复），是验证超时/重试/拥塞控制行为的标准手段；`tc -s qdisc` 可看队列丢包统计。注意容器内要对 **veth 或 eth0 所在 netns** 执行。

## IP Layer

### Reachability and Path

- **ping（ICMP Echo）**：验证三层可达和 RTT；**不通不等于主机挂了**——云主机安全组、防火墙常默认禁 ICMP，也可能只禁 echo-reply；结合 `nc`/`ss`/`tcpdump` 判断。
- **traceroute**：递增 TTL 触发沿途路由器回 ICMP Time Exceeded，逐跳显示路径。默认 UDP，用 `-I` 走 ICMP（更容易放行），`-T -p 443` 走 TCP（穿透只放行 Web 的防火墙）：

```shell
traceroute -I example.com
traceroute -T -p 443 example.com
```

- **mtr**：持续探测的结合体，给出每一跳的 `Loss%`、`Avg`、`StDev` 与各分位；定位"哪一跳开始丢包"比 traceroute 单次结果可靠得多（`-r` 报告模式、`-w` 宽输出、`-b` 显示 ASN/IP、`-z` 显示 MPLS 序）：

```shell
mtr -rwbzc 100 example.com
```

判读 mtr 的纪律：**中间跳的丢包如果后续跳没有继承，通常只是该路由器对 ICMP 限速，不是真丢包**；只有某一跳开始丢包且后面持续，才是链路/网络问题的信号；同时看延迟是否在同跳突增（路由绕行/拥塞/跨洋）。

### Routing and Neighbor

- **ip（iproute2）**：取代 ifconfig/route/netstat 的现代工具集：

```shell
ip addr                          # 接口地址（含 IPv6、secondary）
ip route                         # 主路由表；ip route show table all 看策略路由
ip route get 8.8.8.8             # 查去目标实际走的源地址、出接口、网关
ip -4/-6 rule                    # 策略路由规则（多网卡/多默认网关时关键）
ip neigh                         # ARP/邻居表
ip -s link                       # 网卡计数/丢包
```

多网卡机器"回包从另一张网卡出去"、"源地址不对"这类问题，看 `ip route get <对端IP>` 与 `ip rule`，再检查是否用了 `ip rule from <本地IP> lookup <表>` 的策略路由或 `rp_filter` 反向路径过滤丢了包（`net.ipv4.conf.all.rp_filter`）。

### Kernel Counters and Packet Drops

```shell
nstat -az | grep -iE 'drop|err|retrans|overflow'   # 全部计数器（-a 含零值，-z 不重置）
netstat -s | head -40                              # 汇总 TCP/IP/ICMP 丢弃与错误
cat /proc/net/snmp /proc/net/netstat               # 原始统计（snmp6 看 IPv6）
dropwatch -l kas                                   # 追踪 kfree_skb 调用点（需内核支持）
perf trace -e skb:kfree_skb -a                     # 无 dropwatch 时用 tracepoint
conntrack -S                                       # 连接跟踪：insert_failed/drop/invalid
```

丢包定位口诀：**先分清丢在哪一层**——`ip -s link`/`ethtool -S` 看驱动与网卡；`/proc/net/snmp` 的 `UdpInErrors`/`RcvbufErrors`、`TcpExt` 里的 `TCPBacklogDrop`/`ListenOverflows` 看协议栈；`nstat` 的 `IpInDiscards`、`IpOutNoRoutes` 看路由/转发；`conntrack -S` 的 `drop` 看 netfilter；`perf trace kfree_skb`/dropwatch 直接抓"哪行代码丢的"。`ethtool -S` 无错误但应用收不到，往往在 netfilter/conntrack/套接字缓冲三段之一。

### Packet Capture

```shell
tcpdump -i any -nn -s0 -w cap.pcap 'host 1.2.3.4 and tcp port 443'
tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-rst) != 0'   # 只看建连/拒绝
tshark -r cap.pcap -Y 'tcp.analysis.retransmission'           # 过滤重传
```

抓包是最终裁判，但要注意：**抓包点决定你能看到什么**——在容器 veth 主机侧抓可能看不到被 `tc ingress` 在另一侧丢掉的包；开着 GRO/LRO 时抓到的可能是合并后的大包（`ethtool -K eth0 gro off lro off` 仅调试用）；丢包发生在网卡收包前（ring 溢出）则 tcpdump 根本看不到。HTTP API 调试用 [curl](/docs/CS/OS/Linux/Tools/curl.md)。

## Transport Layer

### Socket State: ss

`ss` 是 netstat 的现代替代（直接读 netlink `sock_diag`，大连接数下快几个数量级，且默认显示更多 TCP 内部信息）：

```shell
ss -lntup                       # 监听中的 TCP/UDP 与进程
ss -antp                        # 所有 TCP 连接（-a all，-n 数字，-t tcp，-p 进程）
ss -antp state time-wait | head # 按状态过滤：time-wait/close-wait/syn-recv...
ss -s                           # 汇总：TCP established/timewait/orphan，UDP、RAW 计数
ss -tinp                        # 每个 socket 的 RTT、cwnd、rto、重传、backlog
ss -xl                          # 监听的 unix 域 socket 及队列
```

热点字段判读（`ss -ti`）：

- `Recv-Q` / `Send-Q`：监听 socket 表示当前全连接队列/上限；ESTABLISHED 表示接收/发送缓冲里的未读字节。持续堆积说明应用读得慢（Recv-Q）或对端不收/发送阻塞（Send-Q）；
- `retrans`、`rto`、`rtt`、`cwnd`：重传多 + rtt 高 → 链路丢包/拥塞；`Send-Q` 大且 cwnd 小 → 发送端受限；
- `state`：`ESTABLISHED`、`TIME-WAIT`（主动关闭方保持 2MSL，短连接多会占本地端口）、`CLOSE-WAIT`（被动关闭方应用没 `close()`，堆积是应用 bug）、`SYN-RECV`（半连接队列，SYN flood 或 backlog 满）、`FIN-WAIT-2`（等待对端关闭）。

高频判读：

- `ss -lntp | grep :8080` 无输出 = 服务没监听/监听在别的 netns/别的地址（`127.0.0.1` vs `0.0.0.0`）；
- `TIME-WAIT` 过多：本地端口范围耗尽（`net.ipv4.ip_local_port_range`）或可启用 `tcp_tw_reuse`（仅出站连接，需时间戳开启），根本上靠长连接/连接池；
- `CLOSE-WAIT` 堆积：对端已 FIN，本地应用不 read/close，查应用逻辑；
- 监听队列溢出：`ListenOverflows`/`ListenDrops`（`nstat`）增长，调 `somaxconn`/`backlog`。

### Port Probing, Throughput and Bandwidth

- **nc（netcat）**：`nc -vz host 80` 只测 TCP 握手；`nc -l 8080` 本机监听联调；`nc -u` UDP；还能传文件、发原始报文。`-z` 扫描式探测会给审计留记录，生产慎用；
- **telnet**：纯文本 TCP 建连工具，用来确认"端口通不通、服务有没有回显"（`telnet host 3306`）；明文，不用于登录；
- **iperf3**：排除应用后的纯 TCP/UDP 吞吐与延迟基线（`iperf3 -s` / `iperf3 -c host -t 30 -P 4`），定位"到底是网络慢还是应用慢"；
- **iftop / nethogs**：`iftop` 按连接显示实时带宽（谁在跟谁通信、占多少），`nethogs` 按进程统计带宽；`tc -s` 看队列丢包。

### TLS / DNS / HTTP

- **dig / nslookup**：`dig example.com +trace` 跟踪解析链、`dig @8.8.8.8 example.com` 指定解析器、看 TTL 与权威段；排查"解析不对/被缓存污染/内网 split-horizon"，检查 `/etc/resolv.conf` 与 `systemd-resolved`；
- **openssl s_client**：`openssl s_client -connect host:443 -servername host -showcerts` 看 TLS 握手、证书链、协议版本与 ALPN；`-tls1_2` 可复现只支持老协议的握手失败；
- **curl**：`curl -v -w 'dns=%{time_namelookup} conn=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' -o /dev/null -s https://host/` 一把拆出 DNS/建连/TLS/首字节/总耗时，再对照 [curl](/docs/CS/OS/Linux/Tools/curl.md) 的 `--resolve`、`--interface` 等排查手段。

## Application Layer

应用层排障的抓手是**日志 + 请求 ID + 服务端指标**：HTTP 状态码分布（4xx 是客户端/网关配置，5xx 看服务自身）、延迟分位、上游连接池耗尽（`ss` 看大量 `SYN-SENT`）、线程池/队列堆积。服务网格/代理层（Nginx/Envoy）的 access log 与 `upstream_response_time` 能把"网关慢"和"后端慢"分开；gRPC 看 `grpc-status` 与 deadline exceeded 的来源。没有请求 ID 时先抓包确认对端是否收到请求（`tcpdump` 看到请求但无响应 = 对端应用/防火墙问题）。

## Troubleshooting Path Quick Reference

```text
网页打不开
 ├─ ip link / ethtool：网卡 up？协商速率/双工对？硬件 errors/dropped？
 ├─ ip route get + ping 网关 / ping 公网 IP：二层→三层哪段断（禁 ICMP 则看 arp/next hop）
 ├─ mtr：从哪一跳开始丢包、延迟在哪跳突增
 ├─ dig/nslookup：DNS 解析对不对、解析到哪个 IP
 ├─ nc -vz host port：TCP 端口通不通（区分拒绝/超时/不可达）
 ├─ ss -lntup / ss -tinp：本机是否监听、连接状态、重传与队列堆积
 ├─ openssl s_client：TLS 握手/证书/SNI/协议版本
 ├─ curl -w：HTTP 分段耗时（DNS/连接/TLS/TTFB）
 └─ tcpdump：上述都正常时抓包看实际收发（注意抓包点与 GRO/LRO）
```

## Common Failure Modes

| 症状 | 常见根因 | 排查入口 |
| :-- | :-- | :-- |
| 小包通、大包不通 | MTU/PMTU 黑洞、隧道额外封装 | `ping -M do -s 1472 host`、`ip link` MTU、`ip route get`、抓包看 ICMP Frag Needed 是否被防火墙挡 |
| 连接被拒（RST） | 本机没监听、监听在 127.0.0.1、防火墙 reject | `ss -lntp`、`iptables -L -n -v`/`nft list ruleset` |
| 连接超时（无响应） | 防火墙 drop、路由不对称、安全组、对端 backlog 满 | `tcpdump` 两侧看 SYN 是否到达、`ip route get`、`nstat` ListenOverflows |
| 解析慢/解析到错 IP | DNS 超时、`resolv.conf` 多个 nameserver 轮询、缓存 TTL | `dig`/`dig +trace`、`resolvectl status`、`curl -w time_namelookup` |
| 间歇性 502/504 | 上游连接池耗尽、keepalive 与后端超时不匹配、后端慢 | 代理 access log、`ss -tinp` 看后端连接、后端延迟分位 |
| 重传多、吞吐上不去 | 链路丢包、双工不匹配、拥塞窗口受限、接收窗口为 0 | `ss -ti` retrans/rtt/cwnd、`ethtool -S`、`mtr`、`ip -s link` |
| 容器内 curl 不通、宿主机正常 | netns/veth、iptables/nftables NAT、DNS 配置、MTU | `nsenter -t <pid> -n ss -lntp`、`iptables -t nat -L -v`、容器内 `ip route` |
| `TIME-WAIT` 耗尽端口 | 短连接风暴 | `ss -s`、连接池/长连接、`ip_local_port_range`、`tcp_tw_reuse` |

## Links

- [Tools](/docs/CS/OS/Linux/Tools/Tools.md)
- [curl](/docs/CS/OS/Linux/Tools/curl.md)
- [Computer Network](/docs/CS/CN/CN.md)
- [ping 原理（ICMP）](/docs/CS/CN/ICMP.md)
- [ARP](/docs/CS/CN/ARP.md)

## References

1. [Linux Advanced Routing & Traffic Control HOWTO](https://tldp.org/HOWTO/Adv-Routing-HOWTO/)
2. [tcpdump 手册](https://www.tcpdump.org/manpages/tcpdump.1.html)
3. [iproute2 ss 手册](https://man7.org/linux/man-pages/man8/ss.8.html)
4. [ethtool 手册](https://man7.org/linux/man-pages/man8/ethtool.8.html)
5. [mtr 项目文档](https://github.com/traviscross/mtr)
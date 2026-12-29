## Introduction

本目录是 Linux 内核**网络子系统**的笔记。Linux 实现了 TCP/IP 模型中的链路层、网络层与传输层：网卡驱动负责链路层收发，内核协议栈负责网络层与传输层，再向上通过 socket 接口把网络能力暴露给用户进程。各层共用的核心数据结构是 `sk_buff`（SKB）——它在整个收发路径上逐层被封装 / 解封装，而不是每层都拷贝一次；SKB 的三层内存、clone、页片段与释放路径单列在 [SKB](/docs/CS/OS/Linux/net/SKB.md)。

想理解网络，主线是回答两个问题：**一个包怎么从用户进程走到网线（Egress / 发送），又怎么从网线回到用户进程（Ingress / 接收）**。下面的笔记就沿着这两条路径，外加协议与性能两个横切面组织。主线通览看 [network](/docs/CS/OS/Linux/net/network.md)，网卡从加载到能收发的初始化看 [BringUp](/docs/CS/OS/Linux/net/BringUp.md)。

<div style="text-align: center;">

![网络收发主线](../img/linux-net-mainline.svg)

</div>

<p style="text-align: center;">图 1. 网络收发主线：收包由硬中断登记、NAPI 批量轮询后逐层上交 socket；发包从 socket 队列经 TCP/IP、qdisc 与驱动发出，最后靠 TX 完成中断回收。</p>

## Send/Receive Main Line

入口是 **socket**。用户态的 `send()`/`recv()` 先落到 VFS 中的 socket 文件（sockfs），由 [socket](/docs/CS/OS/Linux/net/socket.md) 笔记承接——它梳理 `socket()`/`sock`/`sock_common` 等结构体、地址族（`sockaddr_in`）、SKB 与 `msghdr` 的布局，以及连接的哈希管理。socket 是协议无关的抽象层，真正的协议处理由注册进来的 `inet_stream_ops`（TCP）、`inet_dgram_ops`（UDP）等具体实现完成。

拿到数据后，发送路径在 [network](/docs/CS/OS/Linux/net/network.md) 的 Egress 一章逐层下行：`send → inet_sendmsg → ip_queue_xmit / ip_local_out →（邻居子系统）→ dev_queue_xmit`。其中 **qdisc**（排队规则）给设备发送队列做调度与整形——默认 fq_codel 按流公平并主动控制排队延迟，HTB/TBF 做层级带宽限速，详见 [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)。该页 P2 还展开分类器链（flower/u32/cls_bpf/act_bpf）、CAKE、netem、EDT/ETF 与驱动侧 BQL 反压。最终 `dev_hard_start_xmit → ndo_start_xmit` 交给网卡驱动把描述符（descriptor）挂到硬件环形队列上，由 DMA 发往网线。驱动加载、Ring 分配、MSI-X 申请与 `ndo_open` 的上线过程见 [BringUp](/docs/CS/OS/Linux/net/BringUp.md)。

接收方向相反，且是网络性能的关键。网卡收到帧后触发硬中断，中断上半部只做最小工作，随即通过 **NAPI** 关闭中断、把收割工作丢给软中断 `net_rx_action`（由 [ksoftirqd](/docs/CS/OS/Linux/Interrupt.md?id=softirq) 线程执行），用一次轮询批量收割多个包，避免每包一次中断的开销（否则高 PPS 下会陷入接收活锁）。之后 `netif_receive_skb → ip_rcv → ip_local_deliver`，在网络层完成路由与分片重组（见 [IP](/docs/CS/OS/Linux/net/IP.md)），再按协议号分发到传输层：UDP 走 [UDP](/docs/CS/OS/Linux/net/UDP.md) 的 `udp_rcv`，TCP 走 [TCP](/docs/CS/OS/Linux/net/TCP/TCP.md) 的接收路径，最终唤醒在等待队列上阻塞的用户进程（`sk_data_ready`）。

收包侧的机制细节——`napi_struct` 的状态机与 SCHED/MISSED 竞态、`net_rx_action` 的 budget 与 repoll 三条去路、GRO 如何挂在 NAPI 上攒批、以及 backlog 与 RPS 如何复用同一套抽象——单独成篇见 [NAPI](/docs/CS/OS/Linux/net/NAPI.md)。

## Routing and Next Hop

上面发送路径里 `ip_local_out` 之后、`dev_queue_xmit` 之前，实际还缺两环。**第一环是路由**：发包前先查内核的转发表 **FIB**（发送走 `ip_route_output`、接收走 `ip_route_input`），决定出口网卡与下一跳 IP——接收方向同时据此判断"本机收还是转发"。[Route](/docs/CS/OS/Linux/net/Route.md) 笔记梳理 LC-trie 最长前缀匹配、`fib_info` 下一跳、策略路由 `fib_rules`、ECMP 多路径。

**第二环是邻居**：路由只给了下一跳 IP，而帧要靠 MAC 才能在链路上送达。[Neighbor](/docs/CS/OS/Linux/net/Neighbor.md) 笔记讲解下一跳 MAC 的解析（IPv4 即 ARP）、NUD 状态机如何验证缓存可信、`hh_cache` 缓存帧头。两环合起来才闭环——**路由决定"发往哪个下一跳"，邻居决定"二层帧头填谁"**，随后才是 `dev_queue_xmit`。

## TCP Subtopics

TCP 是协议栈里最复杂的部分，独立放在 [TCP](/docs/CS/OS/Linux/net/TCP/README.md) 子目录。先读 [TCP 目录枢纽](/docs/CS/OS/Linux/net/TCP/README.md)（图 1、图 2）建立“四本账 + 五类事件 + 三种控制块”的全局，再按问题进入子页：

- **建连**：[Connection_Setup](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md) 完整追踪三次握手在客户端与服务端两侧的内核流程——`connect → tcp_v4_connect`、服务端 `tcp_conn_request` 收 SYN 回 SYNACK、`tcp_check_req` 收最后一个 ACK 完成建连，以及半连接队列 / 全连接队列；
- **分流通路**：[Lookup](/docs/CS/OS/Linux/net/TCP/Lookup.md) 讲清 `ehash` / `lhash2` / `bhash` / `bhash2` 四张表，四元组怎样命中 `tcp_sock`、`inet_timewait_sock` 或 `request_sock`，监听者如何打分、`SO_REUSEPORT` 如何选组员，以及 `connect()` 怎样选源端口与复用 TIME_WAIT；
- **状态分发**：[State](/docs/CS/OS/Linux/net/TCP/State.md) 梳理 `tcp_v4_rcv()` 按控制块与 `sk_state` 的分流、`tcp_rcv_state_process()` 的 RFC 793 步骤、`tcp_validate_incoming()` 对 PAWS/序号/RST/SYN 的处理、`tcp_fin()` 关闭迁移与 TIME_WAIT 轻量路径；
- **选项协商**：[Options](/docs/CS/OS/Linux/net/TCP/Options.md) 讲清 40 字节选项区的 TLV 格式、`tcp_fast_parse_options()` 快速解析、MSS/Window Scale/SACK/Timestamp/Fast Open/MD5/AO/AccECN 的线与内核字段，以及 `tcp_syn_options()` / `tcp_established_options()` / `tcp_options_write()` 的预算分配与对齐打包；
- **数据面**：[TCP](/docs/CS/OS/Linux/net/TCP/TCP.md) 整并发送/接收主干：`tcp_sendmsg_locked()` 装写队列、`tcp_write_xmit()` 过六道门、`tcp_event_new_data_sent()` 迁入重传树、`tcp_rcv_established()` 快慢路径、`tcp_recvmsg()` 与窗口更新、`close()` 的 FIN/RST 分叉与 FIN_WAIT2 降级；
- **丢包与重传**：[Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md) 单独讲 RTT 测量与 RTO 计算、SACK 计分板与 DSACK、RACK 的时间域判据、TLP 尾包探测——这套机制决定“重传发生在哪个时刻”，是 TCP 里最反直觉的一块；
- **拥塞框架与算法**：[Congestion](/docs/CS/OS/Linux/net/TCP/Congestion.md) 讲 `tcp_congestion_ops` 插件接口、五态与 PRR/undo；[BBR](/docs/CS/OS/Linux/net/TCP/BBR.md) 单独记录基于带宽与 RTT 建模的 BBR 思路，与基于丢包的 CUBIC 对照；
- **内存与窗口**：[Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md) 讲 `tcp_mem`/memcg 双约束、`sk_forward_alloc`、`scaling_ratio`、DRS 与 sndbuf 自动调优，回答“为什么网卡不忙、连接却发不出去”；
- **定时器体系**：[Timers](/docs/CS/OS/Linux/net/TCP/Timers.md) 讲 `icsk_pending` 四类事件（RTO / TLP / RACK 重排 / 零窗口探测）如何共用一个写侧槽位，以及延迟 ACK、keepalive、TIME_WAIT、TSQ 与 pacing 的分工。

## Virtual Network Devices

容器和云里的"网卡"大多不是物理硬件，而是内核里注册的虚拟 `net_device`——没有 DMA / 中断，靠软件在内存里搬运 SKB。[Virtual](/docs/CS/OS/Linux/net/Virtual.md) 按用途串起它们的内核实现：**bridge** 是一台软件交换机（`br_handle_frame` 截走端口帧、fdb 做 MAC 学习与转发、STP 防环）；**veth pair** 的一头发出即从另一头收到，是把容器接回宿主网桥的"网线"；bonding/team 做网卡冗余与聚合、VLAN 划分二层域、**VXLAN** 把二层帧封进 UDP 跨主机组建 overlay。它们都是"`ndo_start_xmit` 里软件转发/封装、`netif_rx` 注入协议栈"这一模式的变体，是容器网络的地基。P2 进一步下钻到 **VLAN filtering**（入口 PVID/VID 过滤、`(MAC,VID)` FDB、出口剥/留 tag）、**bond/team 模式与哈希**、**IPIP/GRE/Geneve/VXLAN FDB** 数据面，以及用 BPF `mprog` 取代部分 veth 场景的 **netkit**。

## IPv6

现代网络逐渐以 IPv6 为主，它不是"更长的 IPv4"，而是重做了网络层。[IPv6](/docs/CS/OS/Linux/net/IPv6.md)（图 1）讲解固定 40 字节头 + 链式扩展头、独立的收发入口（`ipv6_rcv`/`ip6_xmit`）与 IPv6 路由表 fib6；其**邻居发现 NDP**（RS/RA/NS/NA，复用邻居子系统的 NUD 状态机）取代了 ARP，配合 RA 完成无状态地址自动配置 **SLAAC** 与重复地址检测 DAD。理解它才能跟上纯 v6 / 双栈环境。P2 继续拆开扩展头遍历与 TLV 未知动作、分片重组与 atomic fragment、MLD/组播加入、RA 细节与 `accept_ra` 约束，以及 fib6 多路径和 IPv6 隧道 MTU 计算。

## Control Feedback: ICMP

IP 层还需要一条"控制与反馈"回路，这就是 **ICMP**（协议号 1）。[ICMP](/docs/CS/OS/Linux/net/ICMP.md) 讲解报文类型（echo 的 ping、目的不可达、TTL 超时、重定向）、内核 `icmp_rcv` 如何应答 echo 并把差错交给对应 socket 的错误队列，以及靠"DF 置位 + ICMP fragmentation needed"实现的路径 MTU 发现（PMTUD）。完全封禁 ICMP 会让大包黑洞、连接莫名卡死，不能简单当成"诊断协议"。ICMPv6 则是 IPv6 NDP 的载体。P2 给出限速两级桶与 ratemask 豁免、`icmp_socket_deliver` 的错误队列分流、Redirect 校验加固，以及 ICMPv6 PTB/PMTU 黑洞复现与修复路径。

## Filtering and Connection Tracking

协议栈并不是只做"尽力转发"——在上述收发路径的固定位置，它通过 `NF_HOOK` 把包交给 **netfilter** 框架。[netfilter](/docs/CS/OS/Linux/net/netfilter.md) 笔记梳理五个挂载点（PRE_ROUTING/LOCAL_IN/FORWARD/LOCAL_OUT/POST_ROUTING）与两条收发路径的对应、回调如何按优先级串联、verdict 裁决，以及建立在其上的三大能力：**conntrack** 连接跟踪、NAT、iptables/nftables 前端。容器网络（Docker 端口映射、kube-proxy 负载均衡）就构建在这套机制上。conntrack 的对象模型、哈希/zone/netns、GC 与 early_drop 详见 [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)；NAT 的 tuple 改写、routing/socket fixup 与各类变体详见 [NAT](/docs/CS/OS/Linux/net/NAT.md)。

## Configuration Channel

前面看到的"路由表 / 网卡 / 邻居"都需要一个让用户态改到内核、并让内核反向通知变化的通道，这个通道就是 **netlink**。[netlink](/docs/CS/OS/Linux/net/netlink.md) 笔记讲解它作为 `AF_NETLINK` socket 的消息格式（`nlmsghdr` + TLV 属性 + 策略校验）、多播通知，以及最常用的 rtnetlink（`ip` 命令背后）与 generic netlink。理解 netlink 才能把"`ip route add` 一条命令如何落到 FIB"这条链补全。

## Performance and Protocol Cross-cutting

[network](/docs/CS/OS/Linux/net/network.md) 的 Optimization Entry Points 一章给出调优入口：文件描述符与连接数上限（`fs.file-max` / `fs.nr_open` / `net.core.somaxconn`）；多核扩展 **RSS/RPS/RFS/XPS** 把中断、协议栈处理与缓存亲和性分散到多 CPU；**TSO/GSO/GRO** 等分段与聚合卸载让协议栈只处理少而大的 SKB。具体参数与案例交给 [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md) 与 [Tuning](/docs/CS/OS/Linux/Performance/Tuning.md)。协议本身（非内核实现视角）可对照网络基础笔记：[IP](/docs/CS/CN/IP.md)、[UDP](/docs/CS/CN/UDP.md)、[TCP](/docs/CS/CN/TCP/TCP.md)。

内核视角要记住一点：网络收发本质是**中断 + 软中断 + 等待队列唤醒**驱动的生产者-消费者过程，与进程调度、内存分配（SKB 来自专门的 slab 分配）紧密耦合，并非孤立的协议代码。

这套机制在用户态最典型的落地就是 nginx：它在协议栈之上用少量 worker + epoll 事件循环承接海量连接，四层的 [stream](/docs/CS/CN/nginx/stream.md) 与三层的 [HTTP](/docs/CS/CN/nginx/HTTP.md) 是两套平行实现；[HTTP/3](/docs/CS/CN/nginx/http3.md) 更进一步——它绕开内核 TCP，在 worker 里自己实现了 QUIC 的可靠传输，内核只负责 UDP 收发。内核侧机制与 nginx 侧实现的逐项对照见 [Nginx Event](/docs/CS/CN/nginx/event.md) 与 [内核协同链路](/docs/CS/OS/Linux/Architecture.md)。

## Network Subtree Map

按“问题 → 页面”查，不比按目录顺序读差：

| 想知道什么 | 先读 | 继续深入 |
| --- | --- | --- |
| 一个包从网卡到应用、从应用到网线怎么走 | 本页图 1、[network](/docs/CS/OS/Linux/net/network.md) | [SKB](/docs/CS/OS/Linux/net/SKB.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md)、[socket](/docs/CS/OS/Linux/net/socket.md) |
| 内核启动后网卡怎么从 `probe` 到能收能发 | [BringUp](/docs/CS/OS/Linux/net/BringUp.md)（图 1） | [network 的 Initialization Entry](/docs/CS/OS/Linux/net/network.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md) |
| 路由表怎么选表、最长前缀匹配、策略路由 | [Route](/docs/CS/OS/Linux/net/Route.md)（图 1、图 2） | [netlink](/docs/CS/OS/Linux/net/netlink.md)、[socket 的 Route 章](/docs/CS/OS/Linux/net/socket.md) |
| 下一跳 IP 怎么变成 MAC、ARP/NDP 状态机 | [Neighbor](/docs/CS/OS/Linux/net/Neighbor.md)（图 1、图 2） | [IPv6 与 NDP](/docs/CS/OS/Linux/net/IPv6.md)、[ICMP](/docs/CS/OS/Linux/net/ICMP.md) |
| ping 通不通、差错报文去哪、为什么小包通大包卡 | [ICMP](/docs/CS/OS/Linux/net/ICMP.md)（图 1、图 2、图 3） | [Qdisc 的 bufferbloat](/docs/CS/OS/Linux/net/Qdisc.md)、[性能案例集](/docs/CS/OS/Linux/Performance/Cases.md) |
| 发送队列怎么调度、反压、丢包算谁的 | [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)（图 1、图 2、图 3） | [network 的 Egress](/docs/CS/OS/Linux/net/network.md)、[性能排查](/docs/CS/OS/Linux/Performance/Network.md) |
| 防火墙、NAT、conntrack 在哪个点生效 | [netfilter](/docs/CS/OS/Linux/net/netfilter.md)（图 1、图 2） | [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)、[NAT](/docs/CS/OS/Linux/net/NAT.md)、[性能案例集](/docs/CS/OS/Linux/Performance/Cases.md) |
| 连接如何建条目、何时发布、表满淘汰谁 | [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)（图 1、图 2） | [netfilter](/docs/CS/OS/Linux/net/netfilter.md)、[NAT](/docs/CS/OS/Linux/net/NAT.md) |
| 首包改写映射、后续包套用、回包自动反改 | [NAT](/docs/CS/OS/Linux/net/NAT.md)（图 1、图 2） | [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)、[Route](/docs/CS/OS/Linux/net/Route.md) |
| 网卡驱动收发、NAPI 注册、queue stop/wakeup、watchdog | [Device](/docs/CS/OS/Linux/net/Device.md)（图 1） | [BringUp](/docs/CS/OS/Linux/net/BringUp.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md) |
| TSO/GSO/GRO、校验和、SG、RSS/RPS/RFS/XPS 怎么协同 | [Offload](/docs/CS/OS/Linux/net/Offload.md)（图 1） | [SKB](/docs/CS/OS/Linux/net/SKB.md)、[Device](/docs/CS/OS/Linux/net/Device.md) |
| socket 内存满了是谁卡的、`ss -m` 怎么读 | [SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md) | [Buffer](/docs/CS/OS/Linux/net/TCP/Buffer.md)、[TCP 内存与窗口](/docs/CS/OS/Linux/net/TCP/Buffer.md) |
| 定时器到点做什么、RTO 与零窗口探测如何分派 | [TCP/Timers](/docs/CS/OS/Linux/net/TCP/Timers.md) | [Retransmission](/docs/CS/OS/Linux/net/TCP/Retransmission.md) |
| 容器里的 veth/bridge/VLAN/VXLAN 怎么互通 | [Virtual](/docs/CS/OS/Linux/net/Virtual.md)（图 1、图 2、图 3） | [namespace](/docs/CS/OS/Linux/namespace.md)、[cgroup](/docs/CS/OS/Linux/cgroup/README.md) |
| IPv6 扩展头/分片怎么解析、SLAAC 与 RA 怎么落地 | [IPv6](/docs/CS/OS/Linux/net/IPv6.md)（图 1、图 2） | [Neighbor](/docs/CS/OS/Linux/net/Neighbor.md)、[ICMP](/docs/CS/OS/Linux/net/ICMP.md)、[Route](/docs/CS/OS/Linux/net/Route.md) |
| 一个包在内存里长什么样、为什么 clone 不用拷贝数据 | [SKB](/docs/CS/OS/Linux/net/SKB.md)（图 1） | [IP 收发](/docs/CS/OS/Linux/net/IP.md)、[UDP 队列](/docs/CS/OS/Linux/net/UDP.md)、[modern](/docs/CS/OS/Linux/net/modern.md) |
| IP 头怎么校验、路由后包去本机还是转发、分片怎么重组 | [IP](/docs/CS/OS/Linux/net/IP.md)（图 1） | [Route](/docs/CS/OS/Linux/net/Route.md)、[ICMP](/docs/CS/OS/Linux/net/ICMP.md) |
| UDP 怎么找 socket、队列满了丢在哪、GSO/GRO 怎么开 | [UDP](/docs/CS/OS/Linux/net/UDP.md)（图 1、图 2） | [socket](/docs/CS/OS/Linux/net/socket.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md)、[Offload](/docs/CS/OS/Linux/net/Offload.md) |
| `ip`/`ss` 一条命令怎么进内核、dump 为什么分批 | [netlink](/docs/CS/OS/Linux/net/netlink.md)（图 1） | [Route](/docs/CS/OS/Linux/net/Route.md)、[BringUp](/docs/CS/OS/Linux/net/BringUp.md) |
| IP/UDP/TCP 协议细节与异常 | [TCP 目录枢纽](/docs/CS/OS/Linux/net/TCP/README.md)（图 1、图 2） | [TCP 建连](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)、[重传](/docs/CS/OS/Linux/net/TCP/Retransmission.md)、[拥塞框架](/docs/CS/OS/Linux/net/TCP/Congestion.md)、[BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)、[内存与窗口](/docs/CS/OS/Linux/net/TCP/Buffer.md) |
| 现代内核网络特性和旁路 | [modern](/docs/CS/OS/Linux/net/modern.md)（图 1、图 2） | [XDP](/docs/CS/OS/Linux/net/modern/XDP.md)、[MPTCP](/docs/CS/OS/Linux/net/modern/MPTCP.md)、[kTLS](/docs/CS/OS/Linux/net/modern/kTLS.md)、[SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md)、[eBPF](/docs/CS/OS/Linux/eBPF.md) |
| 线上慢、丢包、重传、单核软中断 | [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md) | [性能原理](/docs/CS/OS/Linux/Performance/Principles.md)、[性能案例集](/docs/CS/OS/Linux/Performance/Cases.md)、[Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md) |

### Reading Paths

- **第一次读：先建立主线**——本页图 1 → network 的收发主线 → BringUp 的网卡上线 → socket → NAPI → Qdisc；每篇只看“路径 + 关键结构 + 一个图”，不要在 NAPI 的 budget 细节里停太久。
- **想读源码：沿着一条包走**——`send()`/`recv()` 从 socket.md 出发，先读 [SKB](/docs/CS/OS/Linux/net/SKB.md) 的三层内存；发送接 network Egress → [IP](/docs/CS/OS/Linux/net/IP.md) → Route（图 1、图 2）→ Neighbor（图 1、图 2）→ Qdisc（图 1、图 2）；接收接 NAPI.md → IP → [UDP](/docs/CS/OS/Linux/net/UDP.md) / TCP → socket 等待队列。
- **做容器/云网络**——Virtual（图 1、图 2）→ netfilter（图 1、图 2）→ [netlink](/docs/CS/OS/Linux/net/netlink.md)（消息、dump 与 rtnetlink 分发）→ namespace/cgroup；先确认包在 netns、veth、bridge、VXLAN 哪一跳消失。
- **排障与调优**——先按 [Performance/Network](/docs/CS/OS/Linux/Performance/Network.md) 的五个丢点取证，再回到具体机制页；需要按业务场景排顺序时读 [Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)。
- **P2 深挖补读**——ICMP（图 3 限速/错误队列/PMTU 黑洞）→ Virtual（图 3 VLAN/bond/隧道/netkit）→ UDP（图 2 encap/GRO/cork/reuseport）→ Qdisc（图 3 分类器/CAKE/netem/BQL）→ IPv6（图 2 扩展头/分片/RA/fib6）。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [BringUp](/docs/CS/OS/Linux/net/BringUp.md) — 初始化、PCI probe、Ring / MSI-X / NAPI 注册
- [SKB](/docs/CS/OS/Linux/net/SKB.md) — `sk_buff` 内存模型、clone、页片段与释放路径
- [IP](/docs/CS/OS/Linux/net/IP.md) — 校验、路由分叉、转发、分片重组与输出
- [UDP](/docs/CS/OS/Linux/net/UDP.md) — 哈希查找、收发路径、UDP_ENCAP/FOU、cork、GRO/GSO、错误队列与 reuseport BPF
- [netlink](/docs/CS/OS/Linux/net/netlink.md) — 消息格式、dump、rtnetlink / generic netlink 与背压
- [netfilter](/docs/CS/OS/Linux/net/netfilter.md) — 五挂载点、conntrack confirm、NAT 与 flowtable
- [Neighbor](/docs/CS/OS/Linux/net/Neighbor.md) — NUD、ARP/NDP、解析队列与 GC 水位
- [Route](/docs/CS/OS/Linux/net/Route.md) — FIB/LC-trie、收发路由、策略规则、ECMP 与 PMTU 例外
- [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md) — 发送调度、fq_codel/fq/HTB/TBF、分类器/flower/u32/BPF、CAKE/netem/EDT、BQL 与反压
- [IPv6](/docs/CS/OS/Linux/net/IPv6.md) — 扩展头遍历、分片重组、MLD、RA/SLAAC/DAD、fib6 多路径、隧道与 PMTU
- [ICMP](/docs/CS/OS/Linux/net/ICMP.md) — 差错生成与两级限速、错误队列、Redirect 加固、PMTU 与 ICMPv6
- [Virtual](/docs/CS/OS/Linux/net/Virtual.md) — bridge/veth/VLAN filtering/bond/team/Geneve/VXLAN FDB/tun/macvlan/netkit
- [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md) — nf_conn 生命周期、哈希/zone/netns、GC 与 early_drop
- [NAT](/docs/CS/OS/Linux/net/NAT.md) — nf_nat_setup_info、nf_nat_packet、routing/socket fixup 与变体
- [Device](/docs/CS/OS/Linux/net/Device.md) — net_device/ops、queues、NAPI 注册、TX/RX 驱动路径与 watchdog
- [Offload](/docs/CS/OS/Linux/net/Offload.md) — features 求交、validate_xmit_skb、GSO/GRO、RXCSUM 与 steering
- [网络现代特性](/docs/CS/OS/Linux/net/modern.md) — 枢纽；子页 [XDP](/docs/CS/OS/Linux/net/modern/XDP.md) · [MPTCP](/docs/CS/OS/Linux/net/modern/MPTCP.md) · [kTLS](/docs/CS/OS/Linux/net/modern/kTLS.md) · [SocketQueue](/docs/CS/OS/Linux/net/modern/SocketQueue.md)
- [TCP 目录枢纽](/docs/CS/OS/Linux/net/TCP/README.md) — 生命周期、收发控制回路与十类子页的阅读地图（含 [Timers](/docs/CS/OS/Linux/net/TCP/Timers.md)）
- [TCP 拥塞框架](/docs/CS/OS/Linux/net/TCP/Congestion.md) · [TCP 内存与窗口](/docs/CS/OS/Linux/net/TCP/Buffer.md)
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md) · [性能原理](/docs/CS/OS/Linux/Performance/Principles.md) — 收包路径、NAPI 与 socket 背压
- [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md) · [Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)
- [CS 总目录](/docs/CS/CS.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [Linux kernel documentation — networking](https://docs.kernel.org/networking/index.html)
3. [Linux Network Performance Parameters — kernel.org](https://docs.kernel.org/networking/ip-sysctl.html)

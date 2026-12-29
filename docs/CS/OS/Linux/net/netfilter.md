## Introduction

netfilter 是 Linux 协议栈里的**包处理框架**：它不直接等同于“防火墙”，而是在包经过协议栈的关键位置预留挂载点（hook），允许内核模块把回调函数挂上去，对每个包做检查、改写、丢弃或转交用户态。iptables/nftables、连接跟踪（conntrack）、NAT、包队列（NFQUEUE）和硬件卸载流表，都是挂在这个框架上的不同模块。

它沿着协议栈的主路径同步执行，不是旁路：IPv4 的接收函数用 `NF_HOOK()` 在五个时机切进 netfilter，处理完再通过 `okfn` 回到协议栈。因此读 netfilter 的关键不是背规则语法，而是理解三件事：**包在什么位置被拦下、多个模块按什么顺序看到它、模块返回什么裁决后包去哪里**。

概念与运维侧的入门笔记见 [netfilter 概念](/docs/CS/CN/Tools/netfilter.md)；本篇以 Linux v7.2.7 的 `net/netfilter/`、`include/linux/netfilter.h` 和 `include/net/netfilter/` 为基线，聚焦内核实现。

## Five Mount Points

IPv4/IPv6 各定义五个 `NF_INET_*` 钩子，对应包在协议栈里的五个时机：

| 挂载点 | 时机 | 路由状态 | 典型用途 |
| :-- | :-- | :-- | :-- |
| `PRE_ROUTING` | 刚进入 IP 层、路由判定之前 | 尚未查路由 | 分片重组、conntrack 建条目、DNAT |
| `LOCAL_IN` | 已判定本机收、交给传输层之前 | 目的地址是本机 | 入站过滤、确认 conntrack |
| `FORWARD` | 判定要转发、非本机 | 已查路由 | 转发过滤 |
| `LOCAL_OUT` | 本机进程发出、刚进入 IP 层 | 初次路由已完成 | 出站过滤、本机 DNAT |
| `POST_ROUTING` | 路由与邻居输出之前 | 出口与下一跳已定 | SNAT/Masquerade、确认 conntrack |

三条路径要分清：

- **本机接收**：`PRE_ROUTING → LOCAL_IN`；
- **本机发送**：`LOCAL_OUT → POST_ROUTING`；
- **转发**：`PRE_ROUTING → FORWARD → POST_ROUTING`。

<div style="text-align: center;">

![netfilter 五个挂载点与优先级](../img/linux-net-netfilter-hooks.svg)

</div>

<p style="text-align: center;">图 1. netfilter 五个挂载点与优先级：入向先重组、conntrack、DNAT，再路由判定；本机收走 LOCAL_IN，转发走 FORWARD 与 POST_ROUTING；conntrack 在 -200 先见包，NAT 在 -100/+100 改写，confirm 在 INT_MAX 落表。</p>

## Hook Priorities: Who Sees the Packet First

同一个挂载点可以注册许多回调：conntrack、NAT、filter 表、nftables 链、security hook、BPF 程序等。内核不按模块加载顺序执行，而是按 `nf_hook_ops.priority` **升序**排成紧凑数组 `nf_hook_entries`。优先级只决定同一挂载点内的顺序，不改变挂载点本身的先后。

IPv4 的关键优先级（`include/uapi/linux/netfilter_ipv4.h`）：

| 优先级 | 常量 | 典型模块/动作 |
| :-- | :-- | :-- |
| -450 | `NF_IP_PRI_RAW_BEFORE_DEFRAG` | 在分片重组之前做 raw 处理 |
| -400 | `NF_IP_PRI_CONNTRACK_DEFRAG` | 分片重组，保证 conntrack 看到完整传输头 |
| -300 | `NF_IP_PRI_RAW` | raw 表，配合 `NOTRACK` 跳过连接跟踪 |
| -200 | `NF_IP_PRI_CONNTRACK` | conntrack 查表/建条目 |
| -150 | `NF_IP_PRI_MANGLE` | mangle 表，改 TOS、mark、TTL 等 |
| -100 | `NF_IP_PRI_NAT_DST` | DNAT，修改目的地址/端口 |
| 0 | `NF_IP_PRI_FILTER` | filter 表 / nftables filter 链 |
| 50 | `NF_IP_PRI_SECURITY` | SELinux 等安全模块 |
| 100 | `NF_IP_PRI_NAT_SRC` | SNAT/Masquerade，修改源地址/端口 |
| 300 | `NF_IP_PRI_CONNTRACK_HELPER` | conntrack helper（FTP、SIP 等应用层网关） |
| `INT_MAX` | `NF_IP_PRI_CONNTRACK_CONFIRM` | 把未确认 conntrack 条目正式插入哈希表 |

这张表解释了规则能做什么：

- **conntrack 必须在 NAT 与过滤之前**（-200 早于 -100 与 0），规则才能直接写 `ct state ESTABLISHED`；
- **DNAT 早于 filter**，所以入站过滤看到的是改写后的目的地址；**SNAT 晚于 filter**，出站过滤看到的是改写前的源地址；
- **confirm 放到最后**，新条目在 `POST_ROUTING`/`LOCAL_IN` 末端才发布，避免半成品被其他 CPU 查到。

### Registration and RCU

模块调用 `nf_register_net_hook()` 注册时，内核为该挂载点生成一份新的 `nf_hook_entries`：把旧数组和待注册项合并、按优先级排序，再通过 RCU 指针替换。读路径只做 `rcu_read_lock()` 加数组顺序遍历，不拿全局锁；注销时同样换一份新数组，旧数组等 RCU 宽限期结束后释放。钩子注册是**慢路径**，包处理是**读多写少**的 RCU 快路径。

## NF_HOOK Invocation Mechanism

协议栈不直接遍历规则，而是在固定位置调 `NF_HOOK()`。以 IPv4 接收为例：

```c
return NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING,
               net, NULL, skb, dev, NULL, ip_rcv_finish);
```

`NF_HOOK()` 的返回值约定是理解控制流的关键：

- `nf_hook()` 先看编译期 jump label `nf_hooks_needed[pf][hook]`：该挂载点没有任何回调时直接返回 `1`，不进入 RCU 遍历；
- 否则构造 `nf_hook_state`（`pf`、`hook`、入/出设备 `in`/`out`、socket `sk`、network namespace `net`、后续函数 `okfn`），进入 `nf_hook_slow()`；
- `nf_hook_slow()` 顺序调用回调，全部返回 `NF_ACCEPT` 时返回 `1`；`NF_HOOK()` 看到 `1` 才调用 `okfn`，把包交回协议栈；
- 被丢弃返回负的错误码（如 `-EPERM`），被用户态队列接管或 stolen 返回 `0`，此时**不能**再调用 `okfn`。

所以 `okfn` 既是“放行后继续做的事”，也是回调链和协议栈之间的接续点。`NF_HOOK_COND()` 只是多一个条件：条件为假时直接执行 `okfn`，用于某些可选路径。

`nf_hook_slow()` 的核心循环（`net/netfilter/core.c`）非常短：

```c
for (; s < e->num_hook_entries; s++) {
    verdict = nf_hook_entry_hookfn(&e->hooks[s], skb, state);
    switch (verdict & NF_VERDICT_MASK) {
    case NF_ACCEPT:
        break;
    case NF_DROP:
        kfree_skb_reason(skb, SKB_DROP_REASON_NETFILTER_DROP);
        return NF_DROP_GETERR(verdict) ?: -EPERM;
    case NF_QUEUE:
        if (nf_queue(skb, state, s, verdict) == 1)
            continue;          /* 用户态放回后从下一个回调继续 */
        return ret;
    case NF_STOLEN:
        return NF_DROP_GETERR(verdict);
    }
}
return 1;
```

## verdict

回调的返回值叫 verdict（裁决）。`NF_VERDICT_MASK` 取低 8 位识别主裁决，高位可携带错误码或 queue number：

| verdict | 含义 | 对包的处理 |
| :-- | :-- | :-- |
| `NF_ACCEPT` | 放行 | 继续下一个回调，全部放行后执行 `okfn` |
| `NF_DROP` | 丢弃 | `nf_hook_slow()` 释放 SKB，返回负错误码；可用 `NF_DROP_ERR()` 带 errno |
| `NF_STOLEN` | 回调接管 | 协议栈不再碰这个包，由回调负责释放或转交 |
| `NF_QUEUE` | 交给用户态 | `nf_queue()` 入队并挂起，NFQUEUE 工具裁决后重新进入 |
| `NF_REPEAT` | 重复处理 | 常量仍存在，但 `nf_hook_slow()` 不直接处理它；v7.2.7 里是 conntrack 等模块用 `-NF_REPEAT` 作为**内部重查信号**，不是普通 hook 返回给框架的裁决 |

`NF_QUEUE` 和 `NF_STOLEN` 都让当前包离开同步处理路径，区别是前者由 netfilter 队列管理、之后可以放回，后者完全由回调负责。写内核模块时如果返回 `NF_STOLEN` 却没有正确释放包，就会泄漏 SKB。

## Connection Tracking conntrack

> 本节的定位是 netfilter 视角的入口总览；`nf_conn` 对象、哈希表与 zone/netns 隔离、确认/冲突合并、GC 与 early_drop 的源码级细节单列在 [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md)（图 1、图 2）。

conntrack 为每条“流”维护一个 `nf_conn`，用**双向 tuple** 标识：原始方向 `tuplehash[IP_CT_DIR_ORIGINAL]` 与应答方向 `tuplehash[IP_CT_DIR_REPLY]` 各占一个哈希桶节点，查表时两个方向都能命中同一条连接。tuple 包含三层协议、源/目的 IP、四层协议号、源/目的端口（ICMP 用 type/code/id 编码），再叠加 network namespace 与 conntrack zone。

<div style="text-align: center;">

![conntrack 生命周期、NAT 与确认路径](../img/linux-net-netfilter-conntrack.svg)

</div>

<p style="text-align: center;">图 2. conntrack 生命周期、NAT 与确认路径：首包在 PRE_ROUTING/LOCAL_OUT 查表未命中后创建 unconfirmed 条目，NAT 在 -100/+100 改写并写回 reply tuple，最后在 POST_ROUTING/LOCAL_IN 的 confirm 点加锁插入哈希；后续包只做查找并在 NAT 阶段套用已记录的映射。</p>

### Tuple, Zone and Status Bits

- **zone** 把同一组 tuple 隔离到不同逻辑域，常见于多租户、容器和 VRF；同一 zone 内才互相匹配；
- **direction** 不靠“源端口是否大于目的端口”猜，而是看命中的是 original 还是 reply 方向哈希节点；
- **status 位**（`IPS_*`）记录连接属性：`IPS_SEEN_REPLY`（见过回包）、`IPS_CONFIRMED`（已发布到哈希表）、`IPS_EXPECTED`（helper 预期的子连接）、`IPS_SRC_NAT`/`IPS_DST_NAT`（做过哪类 NAT）等。

规则里看到的 `ct state` 是内核根据命中的方向和状态位换算出的**视图**（`enum ip_conntrack_info`：`IP_CT_NEW`、`IP_CT_ESTABLISHED`、`IP_CT_RELATED` 及 reply 变体），不是 `nf_conn` 里另存的一份字符串状态。`resolve_normal_ct()` 中可以直接看到换算逻辑：命中应答方向就是 `ESTABLISHED_REPLY`；命中原始方向且已置 `IPS_SEEN_REPLY` 就是 `ESTABLISHED`；带 `IPS_EXPECTED` 则是 `RELATED`；否则是 `NEW`。

### First Packet: Allocate, Don't Publish

`nf_conntrack_in()` 先解析四层偏移与协议号，再调用 `resolve_normal_ct()`：

1. 用 `nf_ct_get_tuple()` 从 SKB 提取 tuple，计算带 zone 的哈希；
2. `__nf_conntrack_find_get()` 在哈希表里查 original 与 reply 两个方向；命中就增加引用并返回；
3. 未命中时 `init_conntrack()` 分配 `nf_conn`，由 `nf_ct_invert_tuple()` 生成反向 tuple，挂上 helper、timeout、accounting、event 等扩展，然后返回一个**未确认条目**。

此时条目**不在全局哈希表**里，只挂在当前 SKB 的 `_nfct` 上。这样设计的收益是：首包还要经过 DNAT/SNAT 改写，映射未定；并发首包也可能同时创建条目，如果一开始就发布，其他 CPU 会查到半成品。协议跟踪器在 `nf_conntrack_handle_packet()` 里推进状态；TCP 跟踪器在发现旧连接被重开时返回 `-NF_REPEAT`，`nf_conntrack_in()` 会清掉旧条目后 `goto repeat` 重新查建。

### Confirm: Publish at the End of Egress/Ingress

未确认条目最终在 `POST_ROUTING`（本机发出或转发）或 `LOCAL_IN`（本机接收）的 `NF_IP_PRI_CONNTRACK_CONFIRM` 点被 `nf_confirm()` 调用 `__nf_conntrack_confirm()`：

1. 只对原始方向的包做确认；
2. 取 original/reply 两个桶的锁，按固定顺序加锁避免死锁；
3. 再检查一遍两个方向是否已有相同 tuple，防止并发 CPU 抢先插入；
4. 设置超时基准时间、把两个方向的节点插入哈希，最后才置 `IPS_CONFIRMED` 位。

如果并发插入撞上同一条流，内核先尝试 `nf_ct_resolve_clash()`：能合并统计/状态时把 SKB 改挂到赢家的 `nf_conn` 上继续放行；不能合并则丢弃，并计入 `insert_failed`。找不到可合并对象的少数情况会走 `nf_ct_resolve_clash_harder()`，给落败条目 1 秒超时和 `IPS_NAT_CLASH`，保证它很快消失。哈希链过长时会计入 `chaintoolong`。

### Timeout, Capacity and Eviction

连接状态由协议跟踪器维护，超时值按协议与状态分别配置（TCP 的 established/time-wait、UDP 的 unreplied/replied、ICMP 等）。`nf_conntrack_max` 限制每个 netns 的条目数：

- 分配时若 `nf_conntrack_max` 已满，会先在哈希附近桶里 `early_drop()` 尝试淘汰可提前丢弃的条目（如未 assured 的 UDP、未确认连接）；
- 淘汰失败才返回 `-ENOMEM`，打印 `nf_conntrack: table full, dropping packet`（非 init_net 会带 netns 编号）；
- 独立 GC worker 周期扫描过期条目，也参与 `early_drop`。

因此“表满”不一定是 `max` 太小，也可能是短连接 churn 太快、超时过长，或大量流量根本不需要跟踪。

## NAT

> 本节的定位是 netfilter 挂点视角的总览；`nf_nat_setup_info()`、`nf_nat_packet()` 按 status bit 改写、routing/socket fixup 与各 NAT 变体的源码级细节单列在 [NAT](/docs/CS/OS/Linux/net/NAT.md)（图 1、图 2）。

NAT 完全依赖 conntrack：它在**连接首包**上决定映射，把结果写进 `nf_conn`，后续同流包和应答方向不再重新匹配 NAT 规则，而是直接套用记录好的反向映射。

### Mapping Setup: Rewrite the Reply Tuple

`nf_nat_inet_fn()` 是挂在 NAT 优先级上的统一入口。对 `IP_CT_NEW`/`RELATED` 且该方向尚未初始化的条目，它遍历该 hook 上注册的 NAT 规则（如 nftables nat 链）；规则最终调用 `nf_nat_setup_info()`：

1. 拒绝修改已经 confirmed 的条目；
2. 以当前 reply tuple 的反向作为 `curr_tuple`，调用 `get_unique_tuple()` 选一个不冲突的新 tuple；
3. 若 tuple 变了，用 `nf_conntrack_alter_reply()` 改写 `nf_conn` 的 reply tuple，并置 `IPS_SRC_NAT` 或 `IPS_DST_NAT`；
4. 置 `IPS_*_NAT_DONE`，表示该方向映射已定型；源 NAT 还把条目挂到 `nf_nat_bysource` 哈希，便于按源地址查找/清理；
5. 如果规则没有显式改地址，`nf_nat_alloc_null_binding()` 也会建立一个“不改写”的绑定，避免后续包反复进入规则匹配。

### Packet Rewrite: Direction and Status Bits

真正改包头由 `nf_nat_packet()` 完成：它按当前 hook 决定是改源还是改目的，再按包的方向选择状态位——原始方向看 `IPS_SRC_NAT`/`IPS_DST_NAT`，应答方向把状态位取反；只有对应位置位才调用协议相关的 `nf_nat_manip_pkt()` 改 IP/端口并重算校验和。这样一条 DNAT 连接的首包改目的，回包就自动改源，不需要为回程再写一条规则。

### DNAT/SNAT and Rerouting

- **DNAT** 在 `PRE_ROUTING`（-100）与 `LOCAL_OUT`（-100）。前者让后续路由查找基于新目的地址；后者针对本机发出的包，`nf_nat_ipv4_local_fn()` 在改写后比较 tuple，发现目的地址变化就调用 `ip_route_me_harder()` 重新选路，否则包仍会从旧路由的出口发出；端口变化在需要时走 XFRM 重新路由。
- **SNAT/Masquerade** 在 `POST_ROUTING`（+100）。Masquerade 是 SNAT 的特化：源地址取当前出接口地址，适合拨号、动态地址或云上弹性 IP 场景。
- **出接口变化**：`nf_nat_inet_fn()` 对已初始化的连接会检查 `nf_nat_oif_changed()`；若绑定出接口的连接改从别的接口出去，直接丢弃并结束该 conntrack，避免把只对一个出口有效的映射带到另一条链路。
- **LOCAL_IN 的 NAT_SRC** 是为“入站包被本地重定向/本地 socket 接收”等特殊路径保留的改写点，普通入站过滤不应依赖它。

## Packet Traversal and flowtable

把上述模块串起来，一条转发流的完整视图是：

1. `PRE_ROUTING`：defrag（-400）→ raw（-300）→ conntrack（-200）→ mangle（-150）→ DNAT（-100）；
2. 路由判定：本机收、转发还是丢弃；
3. 转发走 `FORWARD`（0 的 filter 等）；
4. `POST_ROUTING`：SNAT（+100）→ helper（+300）→ confirm（INT_MAX）；
5. 出邻居子系统与 qdisc。

**flowtable** 是在这条路径上加的“已建立流转发旁路”。nftables 的 `flowtable` 把首包仍交给正常 netfilter 栈处理并创建流表项，后续包在 ingress hook 就用 `nf_flow_offload_ip_hook()` 查 flow table：命中后直接改好目的、查路由与邻居，调用 `nf_flow_queue_xmit()` 从目标口发出，不再逐条执行 conntrack/NAT/filter 规则。代价是流表项有自己的老化与拆分逻辑，并非所有包（分片、需要重组、特殊选项、策略变化）都适合卸载；排障时要意识到“规则改了但已有流仍按旧流表转发”的可能。

## Performance and Troubleshooting

netfilter 的成本与规则数量、连接状态、是否卸载都有关。定位时先把“包在哪一步消失”拆开，再谈优化。

| 现象 | 先看什么 | 常见根因 | 处理 |
| :-- | :-- | :-- | :-- |
| 随机丢包，`dmesg` 报 conntrack table full | `conntrack -S`、`/proc/sys/net/netfilter/nf_conntrack_count` 与 `max` | 短连接 churn、超时过长、无需跟踪的流量也进了 conntrack | 缩短/按协议调超时，清理无效条目；对明确不需状态的流量用 `raw`/`notrack`；最后再评估提高 `max` 与内存 |
| `insert_failed` / `clash_resolve` 增长 | `conntrack -S`、并发连接模型 | 同流首包并发创建或 NAT 后 tuple 冲突 | 属于并发建连的正常代价；持续增长要看 NAT 端口范围、连接复用和哈希链 |
| NAT 后偶发不通、回包路径不对 | `conntrack -L` 的 reply tuple、`ip route get`、tcpdump | LOCAL_OUT DNAT 后未重新路由、出接口变化导致 `oif_changed` 丢包 | 确认规则挂在正确 hook；查连接绑定的出口与路由；多出口场景避免依赖不稳定的 masquerade 绑定 |
| 容器里规则不生效 | `ip netns`、`nft list ruleset`、`iptables-save` | 规则写到了宿主 netns；转发开关或 FORWARD 策略不对 | 进入目标 netns 查；确认 `net.ipv4.ip_forward`、`FORWARD` 链与 bridge netfilter 设置 |
| 规则很多导致 PPS 上不去 | `nft list ruleset`、规则计数、perf | 线性匹配过多、每包都走 conntrack/NAT | 合并集合并用 `nft` 的 set/map；高频命中规则前置；确认是否能启用 flowtable 或 XDP/硬件卸载 |
| 改了规则但旧流行为不变 | `nft list ruleset`、flowtable 状态 | 已建立连接仍命中 conntrack/NAT 记录或 flowtable | 判断是否必须清 conntrack/流表；先在测试环境验证影响 |

补充几点：

- **规则集长**：nftables 也按链内的 rule blob 顺序执行，规则太多仍是 O(n)；集合、映射和 verdict map 能把多值匹配收敛成一次哈希/最长前缀查找。iptables 规则会被转换成 blob，但大量线性规则依然放大每包开销。
- **早丢包**：在 `PRE_ROUTING`/`LOCAL_IN` 尽早丢弃明显无效的流量，比让它穿过整个协议栈到应用层失败便宜；但不要在 `LOCAL_OUT` 对每条已建立连接做昂贵匹配。
- **命名空间隔离**：iptables/nftables 规则、conntrack 表和 NAT 都是 per-netns 的。容器端口映射通常由宿主 netns 的 DNAT 完成，容器内看不到这条规则；排查前先确认命令在哪个 netns 执行。
- **观测入口**：`nft list ruleset`（或 `iptables-save -t nat`）、`conntrack -L`/`conntrack -S`、`/proc/net/nf_conntrack`、`/proc/sys/net/netfilter/nf_conntrack_*`、`dmesg | grep -i nf_conntrack`、`ss -tnp`；抓包时注意 NAT 前后地址不同，尽量在 `PRE_ROUTING` 之后或 `POST_ROUTING` 之前对照看。

## Frontend: iptables and nftables

netfilter 只提供内核机制，规则如何表达由前端决定：

- **iptables**：表（filter/nat/mangle/raw/security）+ 链（对应五个挂载点）+ 匹配/动作。IPv4 与 IPv6 各一套命令；表内有线性规则链，命中后按 target（ACCEPT、DROP、DNAT、SNAT、RETURN、跳转自定义链等）决定去向。旧式扩展靠内核模块，规则在提交时转换为内核内部的 blob。
- **nftables**：用一个内核虚拟机执行规则。表（table）属于某个协议族（`ip`、`ip6`、`inet`、`bridge`、`netdev`），链（chain）声明 hook、priority 与 policy，规则由表达式（expression）组成并共享寄存器 `regs`。`nft_do_chain()` 从 rule blob 逐条求值：比较、payload 取值、位运算等表达式写入寄存器；裁决表达式写 `regs.verdict`；`NFT_CONTINUE` 继续下一条，`NFT_BREAK` 跳出当前规则，`NFT_JUMP`/`NFT_GOTO` 在 16 层跳转栈内切链，`NFT_RETURN` 返回。链级跳转有栈深上限，循环或过深嵌套会被拒绝。
- **兼容层**：新系统上 `iptables` 命令常由 `nftables` 后端兼容实现（`iptables-nft`），`nft list ruleset` 能看到转换后的规则；老版 `iptables-legacy` 则走独立的内核模块路径。混用两套后端会出现“`iptables -L` 看不到、`nft list` 能看到”的现象。

容器与云原生场景大量依赖这些机制：Docker 用 DNAT 做端口映射，Kubernetes 的 [kube-proxy](/docs/CS/Container/k8s/kube-proxy.md) 早期用 iptables、后来转向 IPVS/eBPF；Service 流量、NetworkPolicy 最终都落成 conntrack、NAT 与 hook 上的规则。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [SKB](/docs/CS/OS/Linux/net/SKB.md) — 包缓冲区、clone 与内存记账
- [IP](/docs/CS/OS/Linux/net/IP.md) — 五个 hook 在 IP 收发路径中的位置
- [路由子系统](/docs/CS/OS/Linux/net/Route.md)
- [邻居子系统](/docs/CS/OS/Linux/net/Neighbor.md)
- [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)
- [虚拟网络设备](/docs/CS/OS/Linux/net/Virtual.md) — bridge netfilter 与 VXLAN
- [Linux](/docs/CS/OS/Linux/Linux.md)
- [Conntrack](/docs/CS/OS/Linux/net/Conntrack.md) — 连接跟踪对象、生命周期与淘汰
- [NAT](/docs/CS/OS/Linux/net/NAT.md) — 映射建立、包头改写与 fixup
- [性能排查：Network](/docs/CS/OS/Linux/Performance/Network.md) — conntrack 表满与 NAT 性能案例
- [性能案例集：NAT 网关丢包](/docs/CS/OS/Linux/Performance/Cases.md)

## References

1. [netfilter 项目官网](https://netfilter.org/)
2. [nftables 文档](https://wiki.nftables.org/)
3. [Linux kernel documentation: netfilter](https://docs.kernel.org/networking/netfilter/)
4. [Linux v7.2.7 source：net/netfilter/nf_conntrack_core.c、nf_nat_core.c、nf_tables_core.c、nf_flow_table_ip.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)

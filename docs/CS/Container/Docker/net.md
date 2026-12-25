## Introduction

Docker 网络的难点不在"通"，而在**两层抽象叠加**：单机的 netns / veth / 网桥 / NAT 是一层，端口发布与内嵌 DNS 是架在这一层上的约定。默认 bridge 模式下，容器在独立 Network Namespace 里，经一对 veth 接到宿主机的 `docker0` 网桥；出网做 SNAT，端口发布写 DNAT，容器名解析靠 dockerd 在 `127.0.0.11` 上的内嵌 DNS。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；Engine 29 仍在用自带的 libnetwork 实现（源码位于 moby 的 `daemon/libnetwork`），不是独立 libnetwork 仓库。源码片段取自 moby 模块快照 `v2.0.0-beta.31`（2026-11-13）。

## Bridge Mode: The Packet's Path

![bridge 模式：一个包如何离开容器](img/net-bridge.svg)

<p style="text-align: center;">图 1. 从左到右：容器 netns 里的 eth0 是 veth 一端，另一端挂在 docker0；出网经 MASQUERADE，入向端口发布靠 DNAT，DNS 由 127.0.0.11 应答。</p>

- **容器 netns**：`eth0` 是 veth 的一端，默认路由指向网桥网关（默认 bridge 是 `172.17.0.1`）；`/etc/resolv.conf` 指向 `127.0.0.11`。
- **veth pair**：另一端在宿主 netns，挂到 `docker0`。veth 是跨 netns 的唯一通路，容器间同网桥二层直达。
- **docker0**：默认 `172.17.0.0/16`，同一 bridge 内默认互通；`--icc=false` 可关，但更推荐自定义网络 + 只连需要的网络。
- **iptables / nftables**：出网 `MASQUERADE`，端口发布写 `DNAT` 到容器 IP:port；`DOCKER`、`DOCKER-FORWARD` 等链由 dockerd 维护。`userland-proxy=true` 时 dockerd 先预留宿主 socket，等防火墙规则装完再把它交给 docker-proxy；Engine 29 的 `--firewall-backend=nftables` 则直接写 nftables 表，不经过 iptables-nft 翻译（见下文）。
- **DNS**：用户自定义 bridge 自带内嵌 DNS，能解析容器名与网络别名；默认 bridge 不行（只能 `--link`，已过时）。

端口发布由 bridge 驱动解析绑定请求并交给 portmapper 写规则，入口函数接收宿主默认 IP 与端口绑定：

```go
// moby daemon/libnetwork/drivers/bridge/port_mapping_linux.go
func (n *bridgeNetwork) addPortMappings(
	ctx context.Context,
	ep *bridgeEndpoint,
	cfg []portmapperapi.PortBindingReq,
	defHostIP net.IP,
	pbmAdd portBindingMode,
	pbmHave portBindingMode,
) (_ []portmapperapi.PortBinding, retErr error) {
	if len(defHostIP) == 0 {
		defHostIP = net.IPv4zero
	} else if addr4 := defHostIP.To4(); addr4 != nil {
		// Unmap the address if it's IPv4-mapped IPv6.
		defHostIP = addr4
	}
```

## Port Publishing Internals: Firewall Rules and Userland Proxy

![端口发布的四步](img/net-publish.svg)

<p style="text-align: center;">图 2. 从左到右：规范化绑定 → 预留宿主端口 → 编程防火墙 → 把已绑定的 socket 交给 docker-proxy；任何一步失败都按原路回滚。</p>

`-p 8080:80` 在 Engine 29 里不是"加一条 DNAT 规则"，而是一条四步流水线。`addPortMappings` 先把请求规范化：没写宿主 IP 的绑定展开成 IPv4 `0.0.0.0` 与 IPv6 `[::]` 两条，同一宿主端口上的多个地址归成一组统一分配；`HostPort=0` 的绑定只做 DNAT、不占宿主端口。随后按 port mapper 分组调用 `MapPorts`：默认的 `nat` mapper 用 `portallocator.NewOSAllocator().RequestPortsInRange` 真正监听一次宿主端口，既探测冲突又预留端口，返回的 `BoundSocket` 就是留给 docker-proxy 的现成 socket；rootless 模式下这一步改由 RootlessKit 的端口驱动完成。

防火墙规则必须全部装好，代理才能启动；反过来，代理没起来之前 socket 一直由 daemon 持有并过滤，避免出现"端口已监听但规则未生效"的窗口：

```go
// moby daemon/libnetwork/drivers/bridge/port_mapping_linux.go
	// Apply all port rules together, so nftables only rewrites the affected chains
	// once per address family, rather than once for each group of bindings.
	fwPorts := collectFirewallPorts(bindings)
	// AddPorts can fail after installing rules for one address family.
	// With nftables, a failed per-family transaction leaves no rules for that
	// family. Deleting those missing rules may log a warning below even when
	// all successfully installed rules have been removed.
	defer func() {
		if retErr != nil {
			if err := n.firewallerNetwork.DelPorts(ctx, fwPorts); err != nil {
				log.G(ctx).WithFields(log.Fields{
					"bindings": bindings,
					"error":    err,
					"origErr":  retErr,
				}).Warn("Failed to remove firewall rules after error")
			}
		}
	}()
	if err := n.firewallerNetwork.AddPorts(ctx, fwPorts); err != nil {
		return nil, err
	}

	// Start userland proxies only after all firewall rules have been installed.
	if n.driver.config.EnableProxy {
		for i, pb := range bindings {
			if pb.BoundSocket == nil || pb.RootlesskitUnsupported || pb.StopProxy != nil {
				continue
			}
			if err := portallocator.DetachSocketFilter(bindings[i].BoundSocket); err != nil {
				return nil, fmt.Errorf("failed to detach socket filter for port mapping %s: %w", bindings[i].PortBinding, err)
			}
			var err error
			bindings[i].StopProxy, err = startProxy(pb.ChildPortBinding(), n.driver.config.ProxyPath, pb.BoundSocket)
			if err != nil {
				return nil, fmt.Errorf("failed to start userland proxy for port mapping %s: %w", pb.PortBinding, err)
			}
			if err := bindings[i].BoundSocket.Close(); err != nil {
				log.G(ctx).WithFields(log.Fields{
					"error":   err,
					"mapping": pb.PortBinding,
				}).Warnf("failed to close proxy socket")
			}
			bindings[i].BoundSocket = nil
		}
	}

	return bindings, nil
}
```

### DNAT、过滤与 hairpin

`AddPorts` 把同一地址族的规则合并成一次提交。逐端口的 NAT 由 `setPerPortNAT` 完成，它同时管 DNAT 与 hairpin 用的 MASQUERADE：

```go
// moby daemon/libnetwork/drivers/bridge/internal/iptabler/port.go
// setPerPortNAT configures DNAT and MASQUERADE rules for port binding b. Rules are added if
// enable is true, else removed.
func (n *network) setPerPortNAT(ipv iptables.IPVersion, b types.PortBinding, enable bool) error {
	if b.HostPort == 0 {
		// NAT is disabled.
		return nil
	}
	// iptables interprets "0.0.0.0" as "0.0.0.0/32", whereas we
	// want "0.0.0.0/0". "0/0" is correctly interpreted as "any
	// value" by both iptables and ip6tables.
	hostIP := "0/0"
	if !b.HostIP.IsUnspecified() {
		hostIP = b.HostIP.String()
	}
	args := []string{
		"-p", b.Proto.String(),
		"-d", hostIP,
		"--dport", strconv.Itoa(int(b.HostPort)),
		"-j", "DNAT",
		"--to-destination", net.JoinHostPort(b.IP.String(), strconv.Itoa(int(b.Port))),
	}
	if !n.config.DNATFromOwnBridge(n.ipt.config, b) {
		args = append(args, "!", "-i", n.config.IfName)
	}
	if ipv == iptables.IPv6 {
		args = append(args, "!", "-s", "fe80::/10")
	}
	rule := iptables.Rule{IPVer: ipv, Table: iptables.Nat, Chain: dockerChain, Args: args}
	if err := appendOrDelChainRule(rule, "DNAT", enable); err != nil {
		return err
	}

	rule = iptables.Rule{IPVer: ipv, Table: iptables.Nat, Chain: "POSTROUTING", Args: []string{
		"-p", b.Proto.String(),
		"-s", b.IP.String(),
		"-d", b.IP.String(),
		"--dport", strconv.Itoa(int(b.Port)),
		"-j", "MASQUERADE",
	}}
	if err := appendOrDelChainRule(rule, "MASQUERADE", n.ipt.config.Hairpin && enable); err != nil {
		return err
	}

	return nil
}
```

- **DNAT 写在 nat 表 `DOCKER` 链**：目标是 `宿主 IP:HostPort` → `容器 IP:Port`；绑定了具体宿主 IP 就匹配该地址，否则用 `0/0` 表示任意地址。IPv6 规则额外排除链路本地源地址 `fe80::/10`。
- **`! -i <bridge>` 不是多余条件**：同网桥容器发往宿主地址的流量，默认不应被 DNAT 回同网桥的容器；只有网络开启 hairpin（关闭 userland-proxy 时）或 `ICC=false` 且该绑定声明 `NoSelfConnect` 时才放开。
- **hairpin MASQUERADE** 只在 `Hairpin && enable` 时写入 nat `POSTROUTING`，匹配"源与目的都是该容器 IP、目的端口是容器端口"，解决容器经宿主地址访问自己发布端口时的三角路由。
- **过滤规则**由 `setPerPortForwarding` 插到 filter 表 `DOCKER` 链顶部：`! -i <bridge> -o <bridge> -p <proto> -d <容器IP> --dport <容器端口> -j ACCEPT`；每个网络的兜底 DROP 规则追加在其后，所以必须"逐端口 ACCEPT 在前、整网 DROP 在后"。
- **混合地址族留白**：容器 IPv4 + 宿主 IPv6 的绑定在 `setPerPortIptables` 里直接返回，源码注释写明这类绑定只由 docker-proxy 处理，不写 iptables 规则。

nat 表和 filter 表的入口跳转由 `addNATJumpRules` 建立，`hairpinMode` 直接决定 `OUTPUT` 链跳转时是否排除回环地址：

```go
// moby daemon/libnetwork/drivers/bridge/internal/iptabler/network.go
func addNATJumpRules(ipVer iptables.IPVersion, hairpinMode, enable bool) error {
	preroute := iptables.Rule{IPVer: ipVer, Table: iptables.Nat, Chain: "PREROUTING", Args: []string{
		"-m", "addrtype",
		"--dst-type", "LOCAL",
		"-j", dockerChain,
	}}
	if enable {
		if err := preroute.Append(); err != nil {
			return fmt.Errorf("failed to append jump rules to nat-PREROUTING: %s", err)
		}
	} else {
		if err := preroute.Delete(); err != nil {
			return fmt.Errorf("failed to remove jump rules from nat-PREROUTING: %s", err)
		}
	}

	output := iptables.Rule{IPVer: ipVer, Table: iptables.Nat, Chain: "OUTPUT", Args: []string{
		"-m", "addrtype",
		"--dst-type", "LOCAL",
		"-j", dockerChain,
	}}
	if !hairpinMode {
		output.Args = append(output.Args, "!", "--dst", loopbackAddress(ipVer))
	}
	if enable {
		if err := output.Append(); err != nil {
			return fmt.Errorf("failed to append jump rules to nat-OUTPUT: %s", err)
		}
	} else {
		if err := output.Delete(); err != nil {
			return fmt.Errorf("failed to remove jump rules from nat-OUTPUT: %s", err)
		}
	}

	return nil
}
```

`hairpinMode` 来自 bridge 驱动初始化时的 `Hairpin: !config.EnableProxy`。因此两条路径的差别可以精确描述：

- **`userland-proxy=true`（默认）**：`hairpinMode=false`，nat `OUTPUT` 跳转排除 `127.0.0.1`，容器访问宿主回环地址上的已发布端口由 docker-proxy 在用户态接受并转发；此时不写自连接 MASQUERADE。
- **`userland-proxy=false`**：`hairpinMode=true`，回环目的地址也会进 `DOCKER` 链做 DNAT，并写入上面那条自连接 MASQUERADE，让 hairpin 由内核完成；代价是混合地址族绑定失去 docker-proxy 兜底，例如宿主 IPv6 访问 IPv4 容器端口的组合不再生效。

### Filter 链的 Engine 28/29 布局

老资料里的 `DOCKER-ISOLATION-STAGE-1/2` 已经退居兼容用途。Engine 29 的 filter 表用一组分工更清楚的链：

```go
// moby daemon/libnetwork/drivers/bridge/internal/iptabler/iptabler.go
const (
	// dockerChain: DOCKER iptable chain name
	dockerChain = "DOCKER"
	// dockerForwardChain contains Docker's filter-FORWARD rules.
	dockerForwardChain  = "DOCKER-FORWARD"
	dockerBridgeChain   = "DOCKER-BRIDGE"
	dockerCTChain       = "DOCKER-CT"
	dockerInternalChain = "DOCKER-INTERNAL"

	// These INC (inter-network communication) chains are no longer needed, packets
	// sent to unpublished ports in other networks are now dropped by rules in the DOCKER
	// chain. Packets sent directly to published ports in a different network don't need
	// to be dropped:
	// - containers in other networks have access via the host's address, and
	// - it was surprising that a container in a gwmode=nat network couldn't talk to a
	//   published port in a gwmode=routed network, but anything outside a bridge
	//   network could.
	isolationChain1 = "DOCKER-ISOLATION-STAGE-1"
	isolationChain2 = "DOCKER-ISOLATION-STAGE-2"
)
```

`FORWARD` 跳进 `DOCKER-FORWARD`，后者再按网桥分发：`DOCKER-CT` 放行已建立连接的回包（`-m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`）；`DOCKER-BRIDGE` 对发往某网桥的流量跳到该网络的 `DOCKER` 链做逐端口判断；`DOCKER-INTERNAL` 为 internal 网络兜底丢弃进出其网段的流量。源码注释也解释了为什么不再需要隔离链：发往其他网络**未发布端口**的包现在由各网络的 `DOCKER` 链规则丢弃；而其他网络的容器经**宿主地址**访问已发布端口被有意保留——否则会出现"外部主机能访问、隔壁 bridge 的容器反而访问不了"的不一致。`DOCKER-USER` 仍然是留给用户的钩子，挂在 `FORWARD` 上：daemon 只保证这条跳转存在，不改写、不清理用户规则，即使关闭 iptables 转发管理也不删该链。

### nftables 后端：从翻译到原生

`--firewall-backend`（daemon.json 同名键 `firewall-backend`）只接受空串、`iptables` 或 `nftables` 三个值，Linux 下的选择逻辑很短：

```go
// moby daemon/libnetwork/firewall_linux.go
func (c *Controller) selectFirewallBackend() error {
	// If explicitly configured to use iptables, don't consider nftables.
	if c.cfg.FirewallBackend == "iptables" {
		return nil
	}
	// If configured to use nftables, but it can't be initialised, return an error.
	if c.cfg.FirewallBackend == "nftables" {
		if err := nftables.Enable(); err != nil {
			return fmt.Errorf("firewall-backend is set to nftables: %v", err)
		}
		return nil
	}
	return nil
}
```

- **默认仍是 iptables**：空值不做任何切换，`iptables` 显式固定走 iptables；即使宿主用 `iptables-nft`，Docker 也只是往兼容层写规则。
- **`nftables` 是显式 opt-in**：调用 `nftables.Enable()`，初始化失败则 daemon 直接报错，而不是悄悄回退。Engine 29 中它仍是实验特性，且 Swarm 模式不可用。
- **原生 nftables 表结构**：bridge 规则集中在 `docker-bridges` 表，基础链有 `filter-FORWARD`、`nat-POSTROUTING`、`nat-PREROUTING`、`nat-OUTPUT`、`raw-PREROUTING`，再通过判决映射表（`filter-forward-in-jumps` 等）按规则组顺序求值：

```go
// moby daemon/libnetwork/drivers/bridge/internal/nftabler/nftabler.go
const (
	dockerTable           = "docker-bridges"
	forwardChain          = "filter-FORWARD"
	postroutingChain      = "nat-POSTROUTING"
	preroutingChain       = "nat-PREROUTING"
	outputChain           = "nat-OUTPUT"
	natChain              = "nat-prerouting-and-output"
	rawPreroutingChain    = "raw-PREROUTING"
	filtFwdInVMap         = "filter-forward-in-jumps"
	filtFwdOutVMap        = "filter-forward-out-jumps"
	natPostroutingOutVMap = "nat-postrouting-out-jumps"
	natPostroutingInVMap  = "nat-postrouting-in-jumps"
)

const (
	initialRuleGroup nftables.RuleGroup = iota
)

const (
	fwdInAcceptFwMarkRuleGroup = iota + initialRuleGroup + 1
	fwdInLegacyLinksRuleGroup
	// fwdInNDRuleGroup and fwdInHairpinPortsRuleGroup must come before
	// fwdInICCRuleGroup, because their rules accept packets that the ICC rule
	// would otherwise drop.
	fwdInNDRuleGroup
	fwdInHairpinPortsRuleGroup
	fwdInICCRuleGroup
	fwdInPortsRuleGroup
	fwdInFinalRuleGroup
)
```

- **没有 `DOCKER-USER` 对应链**：`setupUserChains` 在 nftables 模式下直接跳过，源码注释写明 nftables 实现里没有等价物。需要自定义过滤时得把规则写进自己的 nftables 表，并和 `docker-bridges` 的 hook 优先级对齐。
- **内嵌 DNS 也用 nftables**：DNS 的端口映射不再写 `DOCKER_OUTPUT` / `DOCKER_POSTROUTING`，而是写 `docker-dns` 表里的 `dns-dnat`（output hook）与 `dns-snat`（postrouting hook）。
- **怎么看当前后端**：`docker info` 的 `FirewallBackend` 字段给出驱动名（可能是 `iptables`、`nftables` 或带 `+firewalld` 后缀），自 29.5 起 `Info` 里还会附带 `EnableUserlandProxy` 与代理路径。

## Other Modes

| 模式 | 隔离 | 说明 |
| :-- | :-- | :-- |
| `bridge`（默认） | 独立 netns + NAT | 端口要 `-p` 发布 |
| `host` | 共享宿主 netns | 性能最好，无 NAT，端口直接占宿主 |
| `none` | 只有 lo | 完全离线，自定义网络前的基础 |
| `container:<id>` | 共享另一个容器的 netns | 边车模型；K8s Pod 内是多容器共享 netns 的同类思想 |
| `overlay` | 跨主机 VXLAN | Swarm 用；需要 4789/UDP 与 7946/TCP |
| `macvlan` | 容器有独立 MAC | 直接暴露在物理二层网络 |

`--network host` 和 `--network container:` 都绕开了网络隔离，这是安全边界上的取舍，不只是性能选项。K8s 侧的 Pod 网络模型与 CNI 契约见 [K8s 网络](/docs/CS/Container/k8s/net.md) 与 [CNI](/docs/CS/Container/k8s/CNI.md)。

自定义 bridge 还有一组控制网关行为的标签 `com.docker.network.bridge.gateway_mode_ipv4` / `gateway_mode_ipv6`（缩写 `gwmode`）：

| 网关模式 | 出网 | 端口发布与过滤 | 适用 |
| :-- | :-- | :-- | :-- |
| `nat`（默认） | 容器网段经 SNAT 出宿主 | DNAT + 逐端口 filter ACCEPT | 通用单机 |
| `routed` | 不做 NAT，容器 IP 直接暴露给宿主网络 | 走 routed port mapper，不写 NAT 规则；上游需有到容器网段的路由 | 宿主网络与容器网段可路由、想摆脱 conntrack/NAT 开销 |
| `isolated` | 无外部路由，且只能在 internal 网络上使用 | 不发布端口 | 纯内部网络 |
| `nat-unprotected` | 与 `nat` 相同 | 跳过逐端口 filter ACCEPT，把 `DOCKER` 链末尾的兜底规则从 `DROP` 改为 `ACCEPT`（外部到容器全放行）；同网桥内的 ICC 规则与 hairpin 规则仍独立生效 | 宿主网络完全可信、端口密集要省规则的场景 |

## The DNS Detail: Why 127.0.0.11

dockerd 为每个启用内嵌 DNS 的 sandbox 起一份 resolver，容器里的 `resolv.conf` 指向 `127.0.0.11`；它按"容器名 / 网络别名 / 服务名"回答，外部域名则转发给宿主 `resolv.conf` 的 nameserver。所以：

- 容器名解析不生效 → 先确认两个容器在同一**用户自定义**网络（默认 bridge 没有内嵌 DNS）。
- 解析慢 → 宿主 nameserver 不可达或超时，dockerd 的 DNS 转发会拖慢，看 `docker exec <c> nslookup` 或日志里的 `[resolver]`。
- `/etc/resolv.conf` 由 daemon 生成并 bind mount；daemon 靠 `.resolv.conf.hash` 判断文件是否被手动改过，改过之后就不再覆盖它。要让 DNS 配置稳定可复制，仍应通过 `--dns` / `--dns-search` / `--dns-opt` 或 daemon 配置给，而不是进容器手改。

内嵌 DNS 的 A/AAAA 应答直接来自网络 backend 的 `ResolveName`，返回前会把地址顺序打乱，起到简单的客户端侧负载均衡作用：

```go
// moby daemon/libnetwork/resolver.go
func (r *Resolver) handleIPQuery(ctx context.Context, query *dns.Msg, ipType types.IPFamily) (*dns.Msg, error) {
	name := query.Question[0].Name
	addr, ok := r.backend.ResolveName(ctx, name, ipType)
	if !ok {
		return nil, nil
	}

	r.log(ctx).Debugf("[resolver] lookup for %s: IP %v", name, addr)

	resp := createRespMsg(query)
	rand.Shuffle(len(addr), func(i, j int) { // #nosec G404 -- use of math/rand/v2 is fine for this purpose.
		addr[i], addr[j] = addr[j], addr[i]
	})
	if ipType == types.IPv4 {
		for _, ip := range addr {
			resp.Answer = append(resp.Answer, &dns.A{
				Hdr: dns.RR_Header{Name: name, Rrtype: dns.TypeA, Class: dns.ClassINET, Ttl: respTTL},
				A:   ip,
			})
		}
	} else {
		for _, ip := range addr {
			resp.Answer = append(resp.Answer, &dns.AAAA{
				Hdr:  dns.RR_Header{Name: name, Rrtype: dns.TypeAAAA, Class: dns.ClassINET, Ttl: respTTL},
				AAAA: ip,
			})
		}
	}
	return resp, nil
}
```

`ResolveName` 找不到名字时返回 `nil, false`，`handleIPQuery` 随之返回 `nil, nil`，`serveDNS` 再转发给上游——这就是"先查容器名、查不到走外部 DNS"的实现方式。反过来，如果名字存在但所查地址族没有记录（例如纯 IPv4 容器的 AAAA 查询），`ResolveName` 返回空切片与 `true`，resolver 会给出权威的空应答（NODATA），不会外转。

## Inside the Embedded DNS Resolver

![内嵌 DNS 的临时端口与 NAT 映射](img/net-dns.svg)

<p style="text-align: center;">图 3. resolver 在容器 netns 里监听临时端口，nat OUTPUT/POSTROUTING 把 53 与临时端口双向映射；本地解析不到时才按上游列表外转。</p>

内嵌 DNS 是每个启用它的沙箱各自一份的 resolver。dockerd 在沙箱创建时调用 `startResolver`，把 resolver 的约定地址设为 `127.0.0.11`，但真正监听的端口并不是 53：

```go
// moby daemon/libnetwork/sandbox_dns_unix.go
func (sb *Sandbox) startResolver(restore bool) {
	sb.resolverOnce.Do(func() {
		var err error
		// The resolver is started with proxyDNS=false if the sandbox does not currently
		// have a gateway. So, if the Sandbox is only connected to an 'internal' network,
		// it will not forward DNS requests to external resolvers. The resolver's
		// proxyDNS setting is then updated as network Endpoints are added/removed.
		sb.resolver = NewResolver(resolverIPSandbox, sb.hasExternalAccess(), sb)
		defer func() {
			if err != nil {
				sb.resolver = nil
			}
		}()

		// In the case of live restore container is already running with
		// right resolv.conf contents created before. Just update the
		// external DNS servers from the restored sandbox for embedded
		// server to use.
		if !restore {
			err = sb.rebuildDNS()
			if err != nil {
				log.G(context.TODO()).Errorf("Updating resolv.conf failed for container %s, %q", sb.ContainerID(), err)
				return
			}
		}
		sb.resolver.SetExtServers(sb.extDNS)

		if err = sb.osSbox.InvokeFunc(sb.resolver.SetupFunc(0)); err != nil {
			log.G(context.TODO()).Errorf("Resolver Setup function failed for container %s, %q", sb.ContainerID(), err)
			return
		}

		if err = sb.resolver.Start(); err != nil {
			log.G(context.TODO()).Errorf("Resolver Start failed for container %s, %q", sb.ContainerID(), err)
		}
	})
}
```

`NewResolver` 的两个参数决定了后面所有行为：`resolverIPSandbox` 是容器内约定的解析地址；`sb.hasExternalAccess()` 遍历沙箱全部端点，只有存在非 internal、非 null/host 且带默认路由或网关的网络时才为真。`rebuildDNS` 加载宿主 `resolv.conf`，经 `TransformForIntNS` 把 nameserver 换成 `127.0.0.11`（search 与 options 保留，`ndots` 是否被显式设置也会记录在沙箱上），把换下来的原始上游存进 `sb.extDNS`，紧接着由 `SetExtServers` 交给 resolver；随后 `osSbox.InvokeFunc(resolver.SetupFunc(0))` 在**容器的网络命名空间内**执行，`port=0` 让内核分配临时端口。`Start` 的顺序是先 `setupNAT`、再起 UDP 与 TCP 服务。

监听临时端口、却仍让应用访问 `127.0.0.11:53`，靠的是容器 netns 里的一小组 NAT 规则：

```go
// moby daemon/libnetwork/resolver_unix.go
func (r *Resolver) setupNAT(ctx context.Context) error {
	if r.err != nil {
		return r.err
	}
	laddr := r.conn.LocalAddr().String()
	ltcpaddr := r.tcpListen.Addr().String()
	resolverIP, ipPort, _ := net.SplitHostPort(laddr)
	_, tcpPort, _ := net.SplitHostPort(ltcpaddr)

	if nftables.Enabled() {
		return r.setupNftablesNAT(ctx, laddr, ltcpaddr, resolverIP, ipPort, tcpPort)
	}
	return r.setupIptablesNAT(laddr, ltcpaddr, resolverIP, ipPort, tcpPort)
}

func (r *Resolver) setupIptablesNAT(laddr, ltcpaddr, resolverIP, ipPort, tcpPort string) error {
	rules := [][]string{
		{"-t", "nat", "-I", outputChain, "-d", resolverIP, "-p", "udp", "--dport", dnsPort, "-j", "DNAT", "--to-destination", laddr},
		{"-t", "nat", "-I", postroutingChain, "-s", resolverIP, "-p", "udp", "--sport", ipPort, "-j", "SNAT", "--to-source", ":" + dnsPort},
		{"-t", "nat", "-I", outputChain, "-d", resolverIP, "-p", "tcp", "--dport", dnsPort, "-j", "DNAT", "--to-destination", ltcpaddr},
		{"-t", "nat", "-I", postroutingChain, "-s", resolverIP, "-p", "tcp", "--sport", tcpPort, "-j", "SNAT", "--to-source", ":" + dnsPort},
	}

	var setupErr error
	err := r.backend.ExecFunc(func() {
		// TODO IPv6 support
		iptable := iptables.GetIptable(iptables.IPv4)

		// insert outputChain and postroutingchain
		if iptable.ExistsNative("nat", "OUTPUT", "-d", resolverIP, "-j", outputChain) {
			if err := iptable.RawCombinedOutputNative("-t", "nat", "-F", outputChain); err != nil {
				setupErr = err
				return
			}
		} else {
			if err := iptable.RawCombinedOutputNative("-t", "nat", "-N", outputChain); err != nil {
				setupErr = err
				return
			}
			if err := iptable.RawCombinedOutputNative("-t", "nat", "-I", "OUTPUT", "-d", resolverIP, "-j", outputChain); err != nil {
				setupErr = err
				return
			}
		}

		if iptable.ExistsNative("nat", "POSTROUTING", "-d", resolverIP, "-j", postroutingChain) {
			if err := iptable.RawCombinedOutputNative("-t", "nat", "-F", postroutingChain); err != nil {
				setupErr = err
				return
			}
		} else {
			if err := iptable.RawCombinedOutputNative("-t", "nat", "-N", postroutingChain); err != nil {
				setupErr = err
				return
			}
			if err := iptable.RawCombinedOutputNative("-t", "nat", "-I", "POSTROUTING", "-d", resolverIP, "-j", postroutingChain); err != nil {
				setupErr = err
				return
			}
		}

		for _, rule := range rules {
			if iptable.RawCombinedOutputNative(rule...) != nil {
				setupErr = fmt.Errorf("set up rule failed, %v", rule)
				return
			}
		}
	})
	if err != nil {
		return err
	}
	return setupErr
}
```

`setupNAT` 从已绑定的 UDP/TCP 监听器取出真实端口，再在 `backend.ExecFunc`（同样进入沙箱 netns）里操作容器 `nat` 表：首次会 `-N` 创建 `DOCKER_OUTPUT` / `DOCKER_POSTROUTING` 两条自定义链，并分别从 `OUTPUT`、`POSTROUTING` 挂一条 `-d 127.0.0.11 -j <链>` 的跳转；已存在则先 `-F` 清空再写四条规则。四条规则做两件事：`nat OUTPUT` 把发往 `127.0.0.11:53` 的 UDP/TCP 包 DNAT 到各自的临时端口；`nat POSTROUTING` 把源地址为 `127.0.0.11`、源端口为临时端口的回包 SNAT 回 53。这样 resolver 无需绑定特权端口 53，应用和 `resolv.conf` 看到的仍是标准 `:53`，而容器 netns 里 `ss` 实际显示的是 `127.0.0.11:<高位端口>`。启用 nftables 后端时，对应物是 `docker-dns` 表里的 `dns-dnat`（output hook）与 `dns-snat`（postrouting hook）。

查询进入 `serveDNS` 后按类型分流：A/AAAA 交给 `handleIPQuery`，MX、PTR、SRV 走本地处理器，其余类型直接外转。本地应答前会按客户端协商的大小截断（UDP 默认 512 字节，带 EDNS0 时取客户端声明值，TCP 最大 65535），本地记录（A/AAAA/PTR/SRV）的 TTL 固定为 600 秒（`respTTL`）。名字带点（如 `a.b.c`）时，`ResolveName` 从右往左拆出 `{全名}`、`{a.b 在 c}`、`{a 在 b.c}` 等候选，每个候选先查容器别名再查真实名；Swarm 节点上还会按网络类型给端点排序（用户 overlay → ingress → `docker_gwbridge`），确保服务名优先返回 overlay 上的 VIP。如果沙箱被显式设置了 `ndots` 且查询是不含点的单标签 A/AAAA，resolver 直接回空应答、不转发，交给客户端按 search 域逐个重试。

本地没有答案时才走外转。`forwardExtDNS` 遍历上游列表（最多 3 个，`maxExtDNS`），每个上游先在 4 秒内抢一个并发名额（上限 1024）；抢不到就回 `REFUSED`，并按 2 秒的限频打一条 `[resolver] more than 1024 concurrent queries`。拿到名额后建连：

```go
// moby daemon/libnetwork/resolver.go
func (r *Resolver) dialExtDNS(proto string, server extDNSEntry) (net.Conn, error) {
	port := defaultPort
	if server.port != 0 {
		port = strconv.FormatUint(uint64(server.port), 10)
	}
	addr := net.JoinHostPort(server.IPStr, port)

	if server.HostLoopback {
		return net.DialTimeout(proto, addr, extIOTimeout)
	}

	var (
		extConn net.Conn
		dialErr error
	)
	err := r.backend.ExecFunc(func() {
		extConn, dialErr = net.DialTimeout(proto, addr, extIOTimeout)
	})
	if err != nil {
		return nil, err
	}
	if dialErr != nil {
		return nil, dialErr
	}

	return extConn, nil
}
```

`dialExtDNS` 里的分支是排障时最值得记住的一条：来自宿主 `resolv.conf` 的回环地址（例如 systemd-resolved 的 `127.0.0.53`）被标记为 `HostLoopback`，直接在 daemon 所在的宿主 netns 里拨号；其余上游通过 `backend.ExecFunc` 进入容器 netns 拨号，从而遵循容器自己的路由与出口策略。`forwardExtDNS` 还有两层保护：`proxyDNS=false` 的沙箱会跳过所有 `HostLoopback` 上游，internal/offline 网络因此不会借宿主的 stub resolver 出网；上游返回 `SERVFAIL` 或 `REFUSED` 时继续尝试下一个，全部失败或没有可用上游时回 `SERVFAIL`。单次拨号与交换都受 `extIOTimeout`（4 秒）约束，收到 A/AAAA 响应后还会调 `HandleQueryResp` 把记录回填到网络 backend 的地址表，供 PTR 反查使用。

## Day-to-Day Operations

```bash
docker network ls
docker network create --subnet 172.30.0.0/16 --gateway 172.30.0.1 appnet
docker network inspect appnet --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
docker run -d --name web --network appnet -p 8080:80 nginx
docker exec web cat /etc/resolv.conf        # 应看到 nameserver 127.0.0.11
docker info --format '{{json .FirewallBackend}}'   # 当前防火墙驱动与 userland proxy 信息
iptables -t nat -S DOCKER                   # 宿主 nat：已发布端口的 DNAT
iptables -S DOCKER-USER                     # 用户自定义规则（仅 iptables 后端）
PID=$(docker inspect -f '{{.State.Pid}}' web)
nsenter -t "$PID" -n iptables -t nat -S     # 容器 netns：DOCKER_OUTPUT / DOCKER_POSTROUTING
nsenter -t "$PID" -n ss -lunp | grep 127.0.0.11   # 内嵌 DNS 实际监听的临时端口
docker network disconnect appnet web
```

启用 nftables 后端时，把上面两条 `iptables` 换成 `nft list table ip docker-bridges`（网桥转发与 NAT）和 `nft list table ip docker-dns`（内嵌 DNS 端口映射）。

## Troubleshooting Order

1. **容器内先看接口与路由**：`ip addr`、`ip route`、`cat /etc/resolv.conf`，确认 eth0、默认路由与 `nameserver 127.0.0.11` 都在。
2. **宿主看 veth 与网桥**：`ip link show master docker0`、`bridge fdb show`，确认 veth 另一端已挂上。
3. **先确认防火墙后端再查规则**：`docker info --format '{{json .FirewallBackend}}'`。iptables 后端看 `iptables-save -t nat | grep -E 'DOCKER|MASQUERADE'`、`iptables -S DOCKER-FORWARD`、`iptables -S DOCKER-USER`；nftables 后端看 `nft list table ip docker-bridges`。规则丢失常见于 firewalld/ufw 重载，或 daemon 以 `firewall-backend=nftables` 启动却在看 iptables。
4. **端口发布查两层规则**：nat `DOCKER` 链里应有对应 DNAT，filter `DOCKER` 链顶部应有 `! -i <bridge> -o <bridge> --dport <容器端口> -j ACCEPT`。关闭 userland-proxy 时再确认 nat `OUTPUT` 跳转未排除回环、`POSTROUTING` 有自连接 MASQUERADE；混合地址族绑定只由 docker-proxy 承担，确认 `docker info` 里 `EnableUserlandProxy` 为 true。
5. **看转发开关与宿主防火墙**：`net.ipv4.ip_forward=1`；宿主启用 firewalld/ufw 时，规则重载后复核 Docker 链是否完好，暴露面用 `-p 127.0.0.1:` 或 `DOCKER-USER` 收口。
6. **DNS 单独排查**：容器里 `nslookup` 测容器名与外部域名；`nsenter -t <pid> -n ss -lunp | grep 127.0.0.11` 看临时端口是否在听，`nsenter -t <pid> -n iptables -t nat -S`（nftables 下 `nft list table ip docker-dns`）看 DNAT/SNAT 是否成对存在；dockerd 日志搜 `[resolver]`，看上游建连失败、并发打满或 `resolv.conf` 被手动改过导致不再重建。
7. **rootless 没有 docker0**：端口由 RootlessKit 用户态转发，`iptables` 里找不到规则是正常的，见 [rootless](/docs/CS/Container/Docker/rootless.md)。

## Production Practices

**地址规划与 daemon.json**：默认 `172.17.0.0/16` 与公司内网或 VPN 段撞车是生产最常见的事故，安装后第一件事就是把网段规划好：

```json
{
  "bip": "172.31.0.1/24",
  "fixed-cidr": "172.31.0.0/24",
  "default-address-pools": [
    { "base": "172.30.0.0/16", "size": 24 }
  ],
  "mtu": 1450,
  "iptables": true,
  "ip-forward": true,
  "userland-proxy": false
}
```

- **`bip`** 是 `docker0` 的地址；**`default-address-pools`** 给用户自定义网络分配 `/24` 段，规划到整个集群不重叠的私网段。
- **MTU**：跨主机 VXLAN、云上隧道（VPC 封装）要留出头部空间，通常 1450 或更低；容器内 `ping -M do -s 1472` 可验证。
- **`userland-proxy: false`**：关掉 docker-proxy 进程，端口发布改为纯内核路径——bridge 驱动会把 `Hairpin` 置为 true，自动补回环 DNAT 与自连接 MASQUERADE；代价是混合地址族绑定（容器 IPv4 + 宿主 IPv6）没有代理兜底，且排障时少了一个可抓包的进程。吞吐敏感且端口族单一的网络可以关，否则保留默认 true 更稳。
- **`iptables` vs nftables**：Engine 29 默认仍写 iptables 兼容规则；`firewall-backend: nftables` 是显式开启的实验特性，Swarm 模式不可用，也没有 `DOCKER-USER` 对应链。切后端前先把自定义规则迁走并逐条验证，否则原来的 `DOCKER-USER` 规则会静默失效。宿主同时装 firewalld 时，`docker info` 的驱动名会带 `+firewalld`，Docker 链会绕过 firewalld 的默认拒绝，这是"宿主机防火墙拦不住容器端口"的根源——要么把端口写进 firewalld 的 `docker` zone，要么用 `-p 127.0.0.1:` 只绑回环再走反代，要么在 `DOCKER-USER`（仅 iptables 后端）里做白名单。
- **内嵌 DNS 的生产约束**：每个沙箱的上游最多取 3 个、单次 4 秒超时、全局并发上限 1024，打满后新查询直接回 `REFUSED`；DNS 转发本身不缓存应答。解析 QPS 高或上游慢的服务，最好给容器显式指定就近的缓存解析器（`--dns`），并在应用侧确认 `ndots` 与 search 域行为，避免每个短名都先查一次根域。internal/offline 网络不会借宿主回环 DNS 出网，需要解析外部名字的网络不要设成 internal。

**内核参数**：

```bash
sysctl -w net.ipv4.ip_forward=1
sysctl -w net.bridge.bridge-nf-call-iptables=1
sysctl -w net.netfilter.nf_conntrack_max=262144
```

- `ip_forward` 不打开则容器出不了网；`bridge-nf-call-iptables` 不打开则 Docker 链看不到网桥流量。
- 每个已发布端口 + 每次 NAT 连接都占 conntrack 条目；高并发短连接网关要调大 `nf_conntrack_max` 并监控 `nf_conntrack_count`，否则报 `nf_conntrack: table full, dropping packet`。

**拓扑选择**：吞吐敏感且可接受共享宿主网络栈（暴露全部宿主端口）用 `--network host`；需要 L2 存在感（DHCP、ARP、多播）用 macvlan，注意网卡要开 promiscuous；容器间通信一律自定义 bridge 而非默认 bridge，既有内嵌 DNS 又有隔离；跨主机不要用 macvlan 做东西向，交给 CNI/overlay。宿主网络与容器网段之间本来就有路由（如云 VPC 路由表指向各 Docker 宿主）时，可以评估把自定义 bridge 的 `gateway_mode_ipv4` 设为 `routed`：容器 IP 直接暴露、省掉 SNAT 与 conntrack，但端口发布与访问控制要按可路由网络重新设计。`enable_ip_masquerade=false` 是独立于网关模式的另一个开关，只关出网 SNAT，改动前同样要确认回程路由。

**观测与排障工具**：`tcpdump -i docker0` 看网桥，`tcpdump -i any port 8080` 验证 SNAT 后源地址；`conntrack -L | grep <容器IP>` 看会话；`docker network inspect` 看端点与 IPAM；`nsenter -t <pid> -n ss -lntp` 绕过无 shell 镜像看端口监听。

## Pitfalls

- **`-p` 只写 127.0.0.1 还是全部接口**：`-p 127.0.0.1:8080:80` 只绑回环；不写绑定地址默认 `0.0.0.0`，暴露面要留意。
- **同端口冲突**：端口在 `MapPorts` 阶段就被真实监听占位，冲突在容器启动时即暴露；如果报错信息同时出现 DNAT 与 bind 线索，按"先看谁占了宿主端口，再看规则是否残留"的顺序查。
- **关了 userland-proxy 才出问题**：容器经宿主回环或自身发布端口访问失败、宿主 IPv6 访问 IPv4 容器端口失败，先确认 `userland-proxy` 与 `EnableUserlandProxy`；这两类场景的兜底一个靠 hairpin 规则、一个只由 docker-proxy 提供。
- **自定义 bridge 之间默认隔离**：两个 bridge 的容器不能互访对方的未发布端口，这是特性；要互通把容器接到同一或多张网络。经宿主地址访问对方已发布端口是可通的，源码注释明确这是有意保留的行为，不要把它当成隔离漏洞。
- **在 nftables 后端里找 `DOCKER-USER`**：该链不存在，Docker 也不会替你迁移规则；`--firewall-backend=nftables` 还与 Swarm 模式不兼容，切换前必须单独验证。
- **`/etc/resolv.conf` 手改后配置"锁死"**：daemon 发现文件 hash 与记录不符就不再覆盖，后续换 DNS 配置要么重建容器，要么改成通过 `--dns` 下发。
- **DNS 并发打满表现为间歇性解析失败**：日志里出现 `[resolver] more than 1024 concurrent queries` 或客户端收到 `REFUSED` 时，先查上游是否变慢拖住了名额，再考虑给应用加本地缓存解析器。
- **固定 IP 不保证容错**：`--ip` 仅在同一用户网络内有效，重启后 IP 可能变，服务发现优先用容器名/别名。
- **MTU**：overlay 或隧道类网络要减 MTU，跨主机大包丢常见于此。

## Reading Order

- 单机网络的底层：读 [Linux 网络](/docs/CS/OS/Linux/net/network.md)；daemon 级网络配置与端口发布背景在 [Docker 安全](/docs/CS/Container/Docker/security.md)。
- 集群网络：读 [K8s 网络](/docs/CS/Container/k8s/net.md)、[CNI](/docs/CS/Container/k8s/CNI.md)，以及 eBPF 路线的 [Cilium](/docs/CS/Container/Cilium/Cilium.md)。
- 编排侧的网络定义：读 [compose](/docs/CS/Container/Docker/compose.md) 与 [swarm](/docs/CS/Container/Docker/swarm.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [K8s 网络](/docs/CS/Container/k8s/net.md)
- [CNI](/docs/CS/Container/k8s/CNI.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)
- [Docker Compose](/docs/CS/Container/Docker/compose.md)
- [Cilium](/docs/CS/Container/Cilium/Cilium.md)

## References

1. [Docker Networking — Docker Docs](https://docs.docker.com/engine/network/)
2. [Packet filtering & firewalls — Docker Docs](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
3. [moby/moby libnetwork](https://github.com/moby/moby/tree/master/daemon/libnetwork)
4. [veth — Linux Kernel Documentation](https://docs.kernel.org/networking/veth.html)
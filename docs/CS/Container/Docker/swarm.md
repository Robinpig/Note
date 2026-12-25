## Introduction

Swarm（Swarm mode）是 Docker 内建的多机集群编排：manager 节点用 Raft 保存期望状态（service、node、task），把每个 task 调度到某个节点上起容器；worker 上的 agent 回报状态；task 之间用 overlay 网络互通，对外靠 routing mesh 把入口流量分发到任意节点的发布端口。它是 Compose 的"多机版"，也是 Kubernetes 之前的另一种选择。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2），Swarm 模式随 dockerd 内置（无独立版本号），集群控制面来自外部模块 `github.com/moby/swarmkit/v2` **v2.1.3**。`docker service`、`docker stack`、`docker node` 的行为以 Engine 29 CLI 与官方文档为准；本页源码片段取自 moby 模块快照 `v2.0.0-beta.31`（Engine 29 线），只覆盖 dockerd 里的适配层（`daemon/cluster`、`daemon/libnetwork`），swarmkit 内部（Raft 状态机、调度器）以模块边界描述。

## Architecture

![Swarm：manager 管期望，worker 跑 task](img/swarm-arch.svg)

<p style="text-align: center;">图 1. 从左到右：manager 用 Raft 存期望并调度 → worker 上的 agent 起 task 容器 → service→task 的声明关系 → overlay 与 routing mesh 网络。</p>

| 角色 | 职责 |
| :-- | :-- |
| **manager** | 跑 Raft 共识、存状态、调度 task、提供 API；奇数个（3 或 5），支持 manager 自动选举 leader |
| **worker** | 每个节点跑 agent，接收 task 并启动容器，回报任务状态与 healthcheck |
| **service** | 期望状态：镜像、副本数、端口、更新策略、网络、挂载；`replicated` 或 `global` |
| **task** | service 的实例，一个 task 对应一个容器；调度单位为 task |
| **ingress / overlay** | overlay 网络跨主机 VXLAN（4789/UDP），routing mesh 让任意节点都能转发入口请求 |

## How a Node Joins

`docker swarm join` 在 dockerd 里落到 `Cluster.newNodeRunner`：检查本机后端兼容 Swarm 后，如果没有显式 `--advertise-addr`，就用 UDP 拨向 remoteAddr 取本地出口 IP 作为自己的监听地址，再启动 nodeRunner 连 manager：

```go
// moby daemon/cluster/cluster.go
func (c *Cluster) newNodeRunner(conf nodeStartConfig) (*nodeRunner, error) {
	if err := c.config.Backend.IsSwarmCompatible(); err != nil {
		return nil, err
	}

	actualLocalAddr := conf.LocalAddr
	if actualLocalAddr == "" {
		// If localAddr was not specified, resolve it automatically
		// based on the route to joinAddr. localAddr can only be left
		// empty on "join".
		listenHost, _, err := net.SplitHostPort(conf.ListenAddr)
		if err != nil {
			return nil, fmt.Errorf("could not parse listen address: %v", err)
		}

		listenAddrIP := net.ParseIP(listenHost)
		if listenAddrIP == nil || !listenAddrIP.IsUnspecified() {
			actualLocalAddr = listenHost
		} else {
			if conf.RemoteAddr == "" {
				// Should never happen except using swarms created by
				// old versions that didn't save remoteAddr.
				conf.RemoteAddr = "8.8.8.8:53"
			}
			conn, err := net.Dial("udp", conf.RemoteAddr)
			if err != nil {
				return nil, fmt.Errorf("could not find local IP address: %v", err)
			}
			localHostPort := conn.LocalAddr().String()
			actualLocalAddr, _, _ = net.SplitHostPort(localHostPort)
			_ = conn.Close()
		}
	}

	nr := &nodeRunner{cluster: c}
	nr.actualLocalAddr = actualLocalAddr

	if err := nr.Start(conf); err != nil {
		return nil, err
	}

	c.config.Backend.DaemonJoinsCluster(c)

	return nr, nil
}
```

多网卡主机上自动探测可能选错出口网卡（比如选到管理网而不是数据网），导致节点 `Down` 或仅管理面可达——这就是生产必须显式写 `--advertise-addr <数据网IP>`、`--listen-addr` 的原因。

## Manager State and Raft

Swarm 的控制面不在 dockerd 里重新实现，而是把 `swarmkit` 嵌入成一个节点：`nodeRunner` 启动 swarmkit 的 `Node`，manager 角色跑 Raft 共识，worker 角色只跑 agent。dockerd 负责的是把节点配置、证书与存储目录对接给它：

```go
// moby daemon/cluster/cluster.go
// New creates a new Cluster instance using provided config.
func New(config Config) (*Cluster, error) {
	stateDir := filepath.Join(config.Root, swarmDirName)
	if config.RuntimeRoot == "" {
		config.RuntimeRoot = stateDir
	}
	if config.RaftHeartbeatTick == 0 {
		config.RaftHeartbeatTick = 1
	}
	if config.RaftElectionTick == 0 {
		// 10X heartbeat tick is the recommended ratio according to etcd docs.
		config.RaftElectionTick = 10 * config.RaftHeartbeatTick
	}

	c := &Cluster{
		stateDir:    stateDir,
		config:      config,
		configEvent: make(chan lncluster.ConfigEventType, 10),
		runtimeRoot: config.RuntimeRoot,
		attachers:   make(map[string]*attacher),

		// watchStream uses a buffered channel to pass changes from store watch API to daemon.
		// A buffer allows store watch API and daemon processing to not wait for each other
		watchStream: make(chan *swarmapi.WatchMessage, 32),
	}
	return c, nil
}
```

- **状态落在哪里**：`stateDir` 是 `<data-root>/swarm`（默认 `/var/lib/docker/swarm`），里面有 Raft 的日志与快照、节点证书、`docker-state.json`（节点 ID/角色等持久化状态）以及运行时的 `control.sock`；`runtimeRoot` 是 `<data-root>/swarm` 下的运行时目录（默认 `swarm`，测试时常换）。备份 Swarm 就是备份这个目录，且要在 manager 停机或做快照时保证一致。
- **角色与容错**：manager 参与 Raft 选举与写入，写请求在 follower 收到后会转给 leader；3 个 manager 容忍 1 个故障，5 个容忍 2 个，再多只增加选举成本不增加容错。心跳 tick 1、选举 tick 10 表示 leader 连续约 10 个心跳周期失联才触发重新选举；网络抖动过大时容易反复切主，所以 Raft 流量（2377/TCP）要低延迟、无丢包。
- **autolock**：开启后 Raft 数据在磁盘上加密，manager 重启不会自动恢复集群，必须 `docker swarm unlock` 输入 unlock key；unlock key 要独立保管。secrets/configs 等集群对象也持久化在 Raft 中，所以 autolock 是集群级静态加密的第一道门。
- **manager 也是 worker**：默认 manager 可以调度任务，生产上一般 `docker node update --availability drain` 让它只做控制面；`drain` 会驱离任务但保留 manager 角色，`pause` 则只是不再接收新任务。

## From Task to Container: The Executor

编排模型是"声明式期望状态 + 任务":用户提交 service（副本数、镜像、端口），manager 的调度器把每个副本变成 task 并指派给某个 node；节点上的 agent 收到 task 后交给 dockerd 里的 **executor** 执行。executor 把 task 翻译成普通容器、网络或插件运行时对象：

```go
// moby daemon/cluster/executor/container/executor.go
// Controller returns a docker container runner.
func (e *executor) Controller(t *api.Task) (exec.Controller, error) {
	dependencyGetter := template.NewTemplatedDependencyGetter(agent.Restrict(e.dependencies, t), t, nil)

	// Get the node description from the executor field
	e.mutex.Lock()
	nodeDescription := e.node
	e.mutex.Unlock()

	if t.Spec.GetAttachment() != nil {
		return newNetworkAttacherController(e.backend, e.imageBackend, e.volumeBackend, t, nodeDescription, dependencyGetter)
	}

	var ctlr exec.Controller
	switch r := t.Spec.GetRuntime().(type) {
	case *api.TaskSpec_Generic:
		swarmlog.G(context.TODO()).WithFields(log.Fields{
			"kind":     r.Generic.Kind,
			"type_url": r.Generic.Payload.TypeUrl,
		}).Debug("custom runtime requested")
		runtimeKind, err := naming.Runtime(t.Spec)
		if err != nil {
			return ctlr, err
		}
		switch runtimeKind {
		case string(swarmtypes.RuntimePlugin):
			if !e.backend.HasExperimental() {
				return ctlr, fmt.Errorf("runtime type %q only supported in experimental", swarmtypes.RuntimePlugin)
			}
			c, err := plugin.NewController(e.pluginBackend, t)
			if err != nil {
				return ctlr, err
			}
			ctlr = c
		default:
			return ctlr, fmt.Errorf("unsupported runtime type: %q", runtimeKind)
		}
	case *api.TaskSpec_Container:
		c, err := newController(e.backend, e.imageBackend, e.volumeBackend, t, nodeDescription, dependencyGetter)
		if err != nil {
			return ctlr, err
		}
		ctlr = c
	default:
		return ctlr, fmt.Errorf("unsupported runtime: %q", r)
	}

	return ctlr, nil
}
```

- **节点能力上报**：`Describe`（executor 实现的 swarmkit 接口）返回 `NodeDescription`：`NanoCPUs = NCPU * 1e9`、`MemoryBytes`、宿主名、引擎标签，以及可用的 network/volume/log 插件与 CSI 能力。调度器据此决定任务能放到哪些节点，所以插件只在部分节点安装时，service 会被约束到那些节点。
- **任务控制器**：普通容器任务用 `newContainerController`，网络附着任务用 `newNetworkAttacherController`，插件运行时任务用 `newPluginController`。控制器接口对应 swarmkit 的 `Prepare / Start / Wait / Remove / Close`，每一步都把结果回报给 agent，agent 再上报 manager 更新 task 状态，`docker service ps` 里 `PREPARING → READY → RUNNING → COMPLETE/FAILED` 就是这么来的。
- **Prepare 的等待语义**：任务开始前要等节点网络附着（默认 30 秒超时）、等集群卷可用（5 分钟）、建网络与卷，最后才拉镜像；准备失败会把 task 标成 rejected/failed 并触发服务重启策略：

```go
// moby daemon/cluster/executor/container/controller.go
// Prepare creates a container and ensures the image is pulled.
//
// If the container has already be created, exec.ErrTaskPrepared is returned.
func (r *controller) Prepare(ctx context.Context) error {
	if err := r.checkClosed(); err != nil {
		return err
	}

	// Before we create networks, we need to make sure that the node has all of
	// the network attachments that the task needs. This will block until that
	// is the case or the context has expired.
	// NOTE(dperny): Prepare doesn't time out on its own (that is, the context
	// passed in does not expire after any period of time), which means if the
	// node attachment never arrives (for example, if the network's IP address
	// space is exhausted), then the tasks on the node will park in PREPARING
	// forever (or until the node dies). To avoid this case, we create a new
	// context with a fixed deadline, and give up. In normal operation, a node
	// update with the node IP address should come in hot on the tail of the
	// task being assigned to the node, and this should exit on the order of
	// milliseconds, but to be extra conservative we'll give it 30 seconds to
	// time out before giving up.
	waitNodeAttachmentsContext, waitCancel := context.WithTimeout(ctx, waitNodeAttachmentsTimeout)
	defer waitCancel()
	if err := r.adapter.waitNodeAttachments(waitNodeAttachmentsContext); err != nil {
		return err
	}

	// could take a while for the cluster volumes to become available. set for
	// 5 minutes, I guess?
	// TODO(dperny): do this more intelligently. return a better error.
	waitClusterVolumesCtx, wcvcancel := context.WithTimeout(ctx, 5*time.Minute)
	defer wcvcancel()
	if err := r.adapter.waitClusterVolumes(waitClusterVolumesCtx); err != nil {
		return err
	}

	// Make sure all the networks that the task needs are created.
	if err := r.adapter.createNetworks(ctx); err != nil {
		return err
	}

	// Make sure all the volumes that the task needs are created.
	if err := r.adapter.createVolumes(ctx); err != nil {
		return err
	}
```

- 任务容器就是普通容器：在节点上 `docker ps` 能看到以 `<stack>_<service>.<slot>.<taskID>` 命名的容器，只是它们不由用户 `docker run/rm` 管理，desired state 来自 manager，手动删掉会被 agent 重建；`DOCKER_SERVICE_PREFER_OFFLINE_IMAGE=1` 时 Prepare 不阻塞在拉镜像上（离线镜像优先），否则拉取是任务启动的关键路径。
- 任务健康与退出码由 `Wait` 返回给 agent，服务级的滚动更新、回滚、重启策略都在 manager 侧重算 task 集合，节点只负责单个 task 的生死。

## Services and Stacks

```bash
docker swarm init --advertise-addr 10.0.0.10
docker swarm join --token <worker-token> 10.0.0.10:2377
docker node ls

docker service create --name web --replicas 3 -p 8080:80 nginx:stable
docker service ls
docker service ps web
docker service scale web=5
docker service update --image nginx:stable --update-parallelism 2 --update-delay 10s web

docker stack deploy -c compose.yaml app      # 把 compose 文件按 stack 部署
docker stack ls
```

- **滚动更新**：service 的 `update-parallelism` 与 `update-delay` 控制批次；失败可 `--rollback`。
- **约束与标签**：`--constraint node.labels.zone==a` 影响调度，与 K8s 的 nodeSelector 类似但语法不同。
- **secrets / configs**：`docker secret create`、`docker config create`，以文件形式挂进容器，存在 Raft 的加密存储里（比 Compose 的"文件挂载"更接近密钥管理）。

## Networking

- **overlay**：`docker network create -d overlay appnet`，跨主机 VXLAN 封装；只有 swarm 内的服务能加入。
- **routing mesh**：`-p 8080:80` 发布的是**整个集群**的端口，访问任意节点的 8080 都可能被转发到实际 task 所在节点；要求宿主机放行 4789/UDP（VXLAN）与 7946/TCP+UDP（节点间 gossip/控制）。
- **docker_gwbridge**：容器出网用的桥，和 ingress 网络是两回事。
- **单机 overlay 也有**：`docker network create -d overlay --attachable` 可在单机使用，启用 `attachable` 之后普通容器也能加入。

## Inside Overlay Networking

overlay 网络由 libnetwork 的 `overlay` 驱动实现，每个节点有一个 `networkdb` gossip 实例，负责把各节点的表项扩散给同网络的其他节点。容器加入 overlay 网络时，`Join` 先建 veth 对、按 `n.maxMTU()` 给两端设 MTU（为 VXLAN 封装预留头部开销，默认底层 MTU 减 50）：

```go
// moby daemon/libnetwork/drivers/overlay/joinleave.go
	overlayIfName, containerIfName, err := createVethPair()
	if err != nil {
		return err
	}

	ep.ifName = containerIfName

	// Set the container interface and its peer MTU to allow for the
	// VXLAN encapsulation overhead.
	mtu := n.maxMTU()

	veth, err := nlh.LinkByName(overlayIfName)
	if err != nil {
		return fmt.Errorf("could not find link by name %s: %v", overlayIfName, err)
	}
	err = nlh.LinkSetMTU(veth, mtu)
	if err != nil {
		return err
	}

	if err = n.sbox.AddInterface(ctx, overlayIfName, "veth", "", osl.WithMaster(s.brName)); err != nil {
		return fmt.Errorf("could not add veth pair inside the network sandbox: %v", err)
	}

	veth, err = nlh.LinkByName(containerIfName)
	if err != nil {
		return fmt.Errorf("could not find link by name %s: %v", containerIfName, err)
	}
	err = nlh.LinkSetMTU(veth, mtu)
	if err != nil {
		return err
	}

	if err = nlh.LinkSetHardwareAddr(veth, ep.mac.AsSlice()); err != nil {
		return fmt.Errorf("could not set mac address (%v) to the container interface: %v", ep.mac, err)
	}
```

然后把本端 endpoint 记入本地 peer 表，并把 `PeerRecord{EndpointIP, EndpointMAC, TunnelEndpointIP}` 作为名为 `OverlayPeerTable` 的表项交给 joininfo：

```go
// moby daemon/libnetwork/drivers/overlay/joinleave.go
	if err := n.peerAdd(eid, ep.addr, ep.mac, netip.Addr{}); err != nil {
		return fmt.Errorf("overlay: failed to add local endpoint to network peer db: %w", err)
	}

	buf, err := proto.Marshal(&PeerRecord{
		EndpointIP:       ep.addr.String(),
		EndpointMAC:      ep.mac.String(),
		TunnelEndpointIP: d.advertiseAddress.String(),
	})
	if err != nil {
		return err
	}

	if err := jinfo.AddTableEntry(OverlayPeerTable, eid, buf); err != nil {
		log.G(ctx).Errorf("overlay: Failed adding table entry to joininfo: %v", err)
	}

	return nil
}
```

- **控制面**：表项经 networkdb（7946/TCP+UDP）扩散到所有参与节点；每个节点的 `EventNotify` 收到表项变更后调 `peerAdd`/`peerDelete`，把 `EndpointMAC → TunnelEndpointIP` 写进 VXLAN 的 FDB/邻居表。也就是说跨节点通信不是"知道对方 IP"，而是把对端容器的 MAC 学到指向远端的宿主隧道 IP。
- **数据面**：容器发出的帧经本机网桥按 MAC 查 FDB，命中远端条目就进入 VXLAN，外层 UDP 4789 封装发往对方节点的 `TunnelEndpointIP`，解封装后再交给目标 veth。VXLAN 头部大约 50 字节，这也是 MTU 必须减小的原因；底层网络 MTU 不一致或丢 4789/UDP 时表现是"同节点通、跨节点不通/大包卡死"。
- **加密**：`--opt encrypted` 把网络标记为 secure：`Join` 要求密钥已下发并且内核支持 `NETLINK_XFRM`（IPSec），才允许加入，数据面在 VXLAN 外再加 IPSec 封装；节点缺少 xfrm 模块或密钥未同步时，任务直接卡在准备阶段。
- **`--attachable`**：普通容器能加入 overlay 网络需要网络是 attachable；swarm 服务本身则通过任务的 network attachment 加入，scope 为 global 的网络由 manager 维护成员与地址分配。

## Inside the Routing Mesh

`-p 8080:80` 发布的不是某个 task 的端口，而是**每个节点**的 8080。实现分三层，全部围绕每个节点上的 `ingress` 网络沙箱（`ingress-sbox`）：

1. **节点入口**：发布端口首次被引用时，`addIngressPorts` 在 ingress 沙箱的网关 endpoint 上复用 bridge 驱动的端口发布机制做 DNAT + 转发规则 + 宿主机端口保留（`AddEphemeralPorts`），把"节点 8080"转进 ingress 沙箱的目标端口。
2. **沙箱内收敛**：ingress 沙箱里 `populateLoadBalancers` 在 endpoint 加入时安装端口重定向规则，否则直接让 join 失败——因为规则不在，task 既不能服务发布端口，也不能阻止 ingress 网络里其他 endpoint 访问它监听的任意端口：

```go
// moby daemon/libnetwork/service_linux.go
// Populate all loadbalancers on the network that the passed endpoint
// belongs to, into this sandbox.
//
// On the ingress network that means the rules that redirect published ports to
// target ports and filter everything else addressed to the endpoint. Without
// them the task can't serve its published ports, and other endpoints on the
// ingress network can reach any port it listens on. So a failure is returned,
// to fail the join, rather than leaving the task running without them.
func (sb *Sandbox) populateLoadBalancers(ep *Endpoint) error {
	// This is an interface less endpoint. Nothing to do.
	if ep.Iface() == nil {
		return nil
	}

	n := ep.getNetwork()
	eIP := ep.Iface().Address()

	if n.ingress {
		if err := sb.addRedirectRules(eIP, ep.ingressPorts); err != nil {
			return fmt.Errorf("failed to add ingress redirect rules for endpoint %s (%.7s): %w", ep.Name(), ep.ID(), err)
		}
	}
	return nil
}
```

重定向规则本身只有 nat 的 REDIRECT 加 INPUT/OUTPUT 白名单，并对 ingress 地址上未发布端口默认 DROP：

```go
// moby daemon/libnetwork/service_iptables_linux.go
func (sb *Sandbox) addRedirectRulesIPTables(eIP *net.IPNet, ingressPorts []*PortConfig) error {
	// TODO IPv6 support
	iptable := iptables.GetIptable(iptables.IPv4)
	ipAddr := eIP.IP.String()

	rules := make([][]string, 0, len(ingressPorts)*3) // 3 rules per port
	for _, iPort := range ingressPorts {
		var (
			protocol      = strings.ToLower(PortConfig_Protocol_name[int32(iPort.Protocol)])
			publishedPort = strconv.FormatUint(uint64(iPort.PublishedPort), 10)
			targetPort    = strconv.FormatUint(uint64(iPort.TargetPort), 10)
		)

		rules = append(rules,
			[]string{"-t", "nat", "-A", "PREROUTING", "-d", ipAddr, "-p", protocol, "--dport", publishedPort, "-j", "REDIRECT", "--to-port", targetPort},

			// Allow only incoming connections to exposed ports
			[]string{"-I", "INPUT", "-d", ipAddr, "-p", protocol, "--dport", targetPort, "-m", "conntrack", "--ctstate", "NEW,ESTABLISHED", "-j", "ACCEPT"},

			// Allow only outgoing connections from exposed ports
			[]string{"-I", "OUTPUT", "-s", ipAddr, "-p", protocol, "--sport", targetPort, "-m", "conntrack", "--ctstate", "ESTABLISHED", "-j", "ACCEPT"},
		)
	}

```

3. **L4 负载均衡**：每个服务有一个 VIP 与 `fwMark`。沙箱内 mangle 表给"目的端口是发布端口"的包以及"目的地址是 VIP"的包打上 mark，IPVS 按 `fwMark` 把连接选到后端 task（`addLBBackend` 增删后端，按权重调度）；NAT 模式的沙箱还加一条 `-m ipvs --ipvs -d <子网> -j SNAT --to-source <ingress 端点IP>` 并打开 `/proc/sys/net/ipv4/vs/conntrack`，保证回包经过本节点：

```go
// moby daemon/libnetwork/service_iptables_linux.go
// configureFWMarkIPTables configures the sandbox firewall to mark vip destined packets
// with the firewall mark fwMark.
func (sb *Sandbox) configureFWMarkIPTables(vip net.IP, fwMark uint32, ingressPorts []*PortConfig, eIP *net.IPNet, isDelete bool, lbMode string) error {
	// TODO IPv6 support
	iptable := iptables.GetIptable(iptables.IPv4)

	fwMarkStr := strconv.FormatUint(uint64(fwMark), 10)
	addDelOpt := "-A"
	if isDelete {
		addDelOpt = "-D"
	}

	rules := make([][]string, 0, len(ingressPorts))
	for _, iPort := range ingressPorts {
		var (
			protocol      = strings.ToLower(PortConfig_Protocol_name[int32(iPort.Protocol)])
			publishedPort = strconv.FormatUint(uint64(iPort.PublishedPort), 10)
		)
		rule := []string{"-t", "mangle", addDelOpt, "PREROUTING", "-p", protocol, "--dport", publishedPort, "-j", "MARK", "--set-mark", fwMarkStr}
		rules = append(rules, rule)
	}
```

- **完整路径**：客户端 → 任意节点:8080（宿主机 DNAT）→ 本节点 ingress 沙箱（REDIRECT 到目标端口并打 mark）→ IPVS 选中某节点上的 task IP → 经 overlay VXLAN 送到 task 所在节点 → 交付给 task 容器；回包沿 conntrack 反向还原。因此每跳的入口节点都可能是转发者，压力在入口节点与 ingress 沙箱。
- **`mode=host`** 跳过这一整套：端口只绑定在运行 task 的节点上（等价于 swarm 版的 host publish），没有 ingress 转发也没有跨节点负载均衡，适合需要客户端源 IP 或极低延迟的 UDP/TCP 服务。
- **排障顺序**：`docker service ps` 确认 task 在运行 → `netstat/ss -lntup` 看节点 8080 是否监听 → `docker network inspect ingress` 看有哪些服务发布端口 → 检查 4789/UDP 是否被安全组或防火墙挡住（跨节点转发失败最常见原因）→ 进 ingress 沙箱看 iptables/IPVS 规则（不同发行版命令与内核模块 ip_vs 支持不同）。

## Security

- **节点加入靠 token**：worker token 与 manager token 分开，泄漏后 `docker swarm join-token --rotate` 轮换。
- **Raft 数据加密**：`docker swarm update --autolock=true` 开启后，manager 重启需 `docker swarm unlock`；secrets 存储在 Raft 日志中（默认静态加密需确认版本配置）。
- **端口**：2377/TCP（集群管理）、7946/TCP+UDP（节点通信）、4789/UDP（VXLAN）；只对可信内网开放。
- **容器权限**：`--privileged`、挂载 `docker.sock` 等风险与单机 Docker 相同，Swarm 不额外隔离。

## Swarm vs Kubernetes

| 维度 | Swarm | Kubernetes |
| :-- | :-- | :-- |
| 对象模型 | service / task / node | Pod / Deployment / Service / 大量 CRD |
| 控制面存储 | Raft（manager 内） | etcd + apiserver |
| 调度 | 内置，过滤与约束较简单 | 可扩展调度框架、亲和、拓扑 |
| 网络 | overlay + routing mesh | CNI + Service（ipvs/iptables/eBPF）+ Gateway API |
| 扩展性 | 有限（插件） | CRD、Operator、Aggregator |
| 学习与运维成本 | 低 | 高 |
| 生态与现状 | 官方投入放缓，适合小规模 | 事实标准 |

选型经验：几台机器、团队只用 Docker 对象、不需要多租户与复杂调度——Swarm 够用且运维面小；一旦需要自定义资源、自动扩缩容、细粒度策略与大规模多租户，换 Kubernetes（见 [K8s 枢纽](/docs/CS/Container/k8s/K8s.md)）。

## Production Practices

**集群初始化与节点规划**：

- **manager 用 3 或 5 个**，分布在不同的物理机/可用区；worker 无状态可多。
- **显式指定地址**：`docker swarm init --advertise-addr <数据网IP> --listen-addr <数据网IP>:2377`，多网卡环境不要依赖自动探测。
- **端口矩阵**放行在节点间内网：2377/TCP（manager 管理）、7946/TCP+UDP（节点 gossip）、4789/UDP（overlay VXLAN）；对外只暴露业务入口端口与 2376/TLS（若需远程 daemon API，最好不开，走本地 socket）。
- 初始化后立即 `docker swarm update --autolock=true`，记录 unlock key 到离线密钥库；manager 重启需 unlock，否则集群不自愈。
- 备份：`/var/lib/docker/swarm` 定期备份（Raft 数据 + 节点证书），备份前 `docker swarm ca --rotate` 之类操作另行记录；恢复在隔离环境演练。
- 节点扩容用 `docker swarm join-token worker`；token 泄露立即 `docker swarm join-token --rotate worker`。

**服务编排基线**：

```bash
docker service create --name web \
  --replicas 3 \
  --image registry.example.com/app@sha256:<digest> \
  --publish published=8080,target=80,mode=ingress \
  --limit-memory 512m --limit-cpu 1.0 --reserve-memory 256m \
  --restart-condition any --restart-delay 5s --restart-max-attempts 5 \
  --update-parallelism 1 --update-delay 15s --update-failure-action rollback \
  --constraint 'node.labels.zone==az1' \
  --mount type=volume,source=appdata,target=/var/lib/app \
  --with-registry-auth
```

- **镜像用 digest**；`--with-registry-auth` 把私有仓库凭据分发给 worker。
- **资源**：`--limit-cpu/--limit-memory` 映射为容器 cgroup 限额，`--reserve-*` 用于调度预留；不设限额的 task 会挤爆 worker 的 `docker stats`。
- **滚动更新门控**：`--update-parallelism 1 --update-delay 15s --update-failure-action rollback` 是生产最小基线；`docker service update --rollback web` 回滚上一条 spec。更新前 `docker service inspect` 留档当前 spec（`--pretty`）。
- **放置约束**：用节点标签（`docker node update --label-add zone=az1 node1`）做 zone 分布；`--mode global` 跑每节点 agent（日志/监控采集）。
- **健康检查**：service 级 `--health-cmd` 决定 task 状态与更新门控；`HEALTHCHECK` 写在镜像里只影响容器状态，两者不要混。
- **Secrets/Configs**：`docker secret create` / `docker config create`，只给需要的 service，不要在命令行明文传；轮换通过新 secret + 更新 service。
- **overlay 加密**：跨不可信网络时给网络加 `--opt encrypted`（IPSec 加密 overlay 流量），代价是 CPU 与排障复杂度。
- **网络**：每个 stack 用独立 overlay 网络；不要把业务 service 接到 `docker_gwbridge`；发布入口端口如果只在一层反代后面，用 `mode=host` 或避免 routing mesh 的额外一跳。

**多环境与可观测**：

- 每个环境独立 swarm（prod/staging），不要用同一集群靠 namespace（Swarm 没有 namespace）区分；stack 名即环境前缀。
- 日志：`docker service logs -f <svc>` 只做排障，长期采集走节点日志驱动或采集器；指标看 `docker node ls`、`docker service ps`、`docker stats` 与节点 cgroup。
- 巡检：`docker node ls` 全部 Ready、manager 有 leader、`docker service ls` 副本齐全、`docker service ps --no-trunc` 无 `Failed`；manager 的 Raft 日志增长与磁盘水位。
- 与 K8s 共存的现实：同机不打混；把 Swarm 当作"小规模、只有 Docker 知识栈、不需要 CRD/自动扩缩容"的选择。规模化或需要生态时迁移到 [Kubernetes](/docs/CS/Container/k8s/K8s.md)，迁移前把 service 定义翻译成 Deployment + Service + Ingress，并规划存储（Swarm 没有 PV/PVC）。

## Limits and Troubleshooting

- **routing mesh 不通**：先查 4789/UDP 是否被防火墙拦、节点是否同一 ingress 网络；再看 `docker service ps` 的 task 状态。
- **task 反复重启**：`docker service ps --no-trunc` 看 `Error` 与退出码；常见是镜像拉取失败、端口占用、健康检查失败。
- **manager 数量**：3 个容忍 1 个故障，5 个容忍 2 个；偶数个不会提升可用性。
- **数据**：Swarm 不管有状态服务的存储编排；卷要么本地要么靠共享存储，没有 PV/PVC 那一套。
- **单机与集群混用**：`docker run` 起的容器不受 Swarm 管理；`docker stack deploy` 与 `docker-compose` 是两套 CLI。

## Reading Order

- 单机编排：读 [Docker Compose](/docs/CS/Container/Docker/compose.md)；集群编排主流：读 [Kubernetes](/docs/CS/Container/k8s/K8s.md)。
- 网络原理：读 [Docker 网络](/docs/CS/Container/Docker/net.md)。
- 镜像与分发：读 [Docker 镜像](/docs/CS/Container/Docker/image.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker Compose](/docs/CS/Container/Docker/compose.md)
- [Docker 网络](/docs/CS/Container/Docker/net.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)
- [Kubernetes](/docs/CS/Container/k8s/K8s.md)

## References

1. [Swarm mode — Docker Docs](https://docs.docker.com/engine/swarm/)
2. [Swarm mode key concepts — Docker Docs](https://docs.docker.com/engine/swarm/key-concepts/)
3. [docker service — Docker Docs](https://docs.docker.com/reference/cli/docker/service/)
4. [docker stack — Docker Docs](https://docs.docker.com/reference/cli/docker/stack/)
5. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)
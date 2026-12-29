## Introduction

`registry/` 是 Higress 里少数**真正自己写**的基础设施层——数据面借 Envoy、控制面借 pilot fork，而"从各种注册中心把服务搬进 xDS"这件事没有现成件可用。这一页记它的模型与实现事实（基准 v2.2.5）。关键源码直接抄在正文里，路径写到文件与函数名，代码块里的 `// ...` 表示节选省略。

一句话模型：**每种来源一个 watcher，watcher 自己构造 `ServiceEntry`，塞进一个共享的 memory cache，最后由 `convertServiceEntry` 挂到 Istio 配置集合上**。链路层面它挂在 McpBridge 那条支路上，见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)。

<div style="text-align: center;">

![注册中心 Watcher 与内存模型](./img/higress-registry-internals.svg)

</div>

<p style="text-align: center;">图 1. 注册中心 Watcher 与内存模型：读法。</p>

## The Watcher Contract

`registry/watcher.go` 定义七个方法：`Run()`、`Stop()`、`IsHealthy() bool`、`IsReady() bool`、`GetRegistryType() string`、`AppendServiceUpdateHandler(f func())`、`ReadyHandler(f func(bool))`。`BaseWatcher`给默认实现，各具体 watcher 内嵌它——**注意 `BaseWatcher` 的 `Run` / `Stop` 是空实现、`IsHealthy` 恒返回 true**，也就是说"健康"这个概念在基类里是空的，具体 watcher 不覆写就永远显示健康。回调类型也在 `registry/watcher.go`。

契约与基类都在这里（`registry/watcher.go`）。`Run` / `Stop` 是空函数体，`IsHealthy` 无条件返回 true，具体 watcher 靠内嵌它继承方法集：

```go
type Watcher interface {
	Run()
	Stop()
	IsHealthy() bool
	IsReady() bool
	GetRegistryType() string
	AppendServiceUpdateHandler(f func())
	ReadyHandler(f func(bool))
}

type BaseWatcher struct {
	UpdateService ServiceUpdateHandler
	Ready         ReadyHandler
	ReadyStatus   bool
}

func (w *BaseWatcher) Run()                    {}
func (w *BaseWatcher) Stop()                   {}
func (w *BaseWatcher) IsHealthy() bool         { return true }
func (w *BaseWatcher) IsReady() bool           { return w.ReadyStatus }
func (w *BaseWatcher) GetRegistryType() string { return "" }
```

八个来源类型是 `registry/watcher.go` 的常量：`zookeeper`、`eureka`、`consul`、`nacos`、`nacos2`、`nacos3`、`static`、`dns`，另有 `Healthy` / `UnHealthy` 状态常量与 `DefaultDialTimeout = 3s`。文档说的"8 种 type"与代码逐字对应，**`registry/reconcile/reconcile.go` 的 `switch registry.Type` 八种全部分派到实现、default 分支报 "unsupported registry type"**，没有一个空缺：

| CRD type | 实现包 | 构造调用点 | FQDN 后缀 | Resolution |
| --- | --- | --- | --- | --- |
| `zookeeper` | `registry/zookeeper` | `reconcile.go` | `.zookeeper`（硬编码） | STATIC |
| `consul` | `registry/consul` | `reconcile.go` | `.<datacenter>.consul` | 阻塞查询（见下） |
| `eureka` | `registry/eureka` | `reconcile.go` | `.eureka` | STATIC |
| `nacos` | `registry/nacos`（SDK v1） | `reconcile.go` | `.分组.命名空间.nacos` | STATIC |
| `nacos2` | `registry/nacos/v2`（SDK v2） | `reconcile.go` | 同上，末段**写死** `nacos` | STATIC / DNS |
| `nacos3` | `registry/nacos/v2` + `nacos/mcpserver` | `reconcile.go` + `v2/watcher.go` | 同上 | 由 MCP 路线决定 |
| `static` | `registry/direct` | `reconcile.go` | `.<name>.static` | STATIC |
| `dns` | `registry/direct` | `reconcile.go` | `.<name>.dns` | DNS |

调和器 `Reconciler` 内嵌 `memory.Cache`（`reconcile.go`），watcher 的键是 `path.Join(registry.Type, registry.Name)`，用 `reflect.DeepEqual` 把变更分成 toBeCreated / toBeUpdated / toBeDeleted——**"更新"的语义是 Stop 旧 watcher 再整体重建**，不是热改配置。所有新 watcher 建好后要等 Ready，超时上限 `DefaultReadyTimeout = 60s`，到点报错。状态可经 `GetRegistryWatcherStatusList`从 `/registry/watcherStatus` 端点读出（注册点 `pkg/bootstrap/server.go`）。

`McpBridge.spec.proxies` 不走 watcher 工厂，由 `reconcileProxies`经 `proxy.BuildProxyWrapper`写进 cache 的 `ProxyWrapper` 槽，监听端口在自动回填；`registry/proxy/factory.go` 是 EnvoyFilter patch 模板（占位符 `{{name}}/{{type}}/{{address}}/{{port}}/{{proxy_name}}/{{cluster_name}}`）。**`registry/proxy/` 与 MCP 无关**，尽管它和 MCP server 都出现在 McpBridge 里。

## Memory Model

一个反直觉的点：**`registry/memory/` 没有自己的"服务实例"模型**。整个包只有一个 `cache.go`（454 行），核心存储是 `store.sew map[string]*ingress.ServiceWrapper`，即复用 `pkg/ingress/kube/common/controller.go` 的 `ServiceWrapper`，字段为 `ServiceName`、`ServiceEntry`、`DestinationRuleWrapper`、`Suffix`、`RegistryType`、`RegistryName`、`ProxyConfig`、`createTime`。**实例级信息就是 `ServiceEntry.Endpoints []*v1alpha3.WorkloadEntry`**，由各 watcher 直接构造。另两个槽是 `configs map[string]map[string]*config.Config`（按 Istio GVK 分桶）与 `pw map[string]*ingress.ProxyWrapper`，内部键用 `ServiceName + "#@" + Suffix`（分隔符常量 `pkg/common/symbol.go`）。

`Namespace` 是固定字符串 `"mcp"`：`convertServiceEntry`（`pkg/ingress/config/ingress_config.go`）遍历 `GetAllServiceWrapper()` 后，把每个 ServiceEntry 包成 `config.Config{GVK: ServiceEntry, Name: Hosts[0], Namespace: "mcp", CreationTimestamp: ..., Labels: {higress-registry-type, higress-registry-name}}`。⇒ 在 `config_dump` 里看到 `mcp` 这个不存在于集群中的命名空间，是这套设计的正常产物；两个 label 常量定义在 `pkg/config/constants/constants.go`，它们是"这条服务来自哪个注册中心"的唯一可追溯标记。

落地函数是 `convertServiceEntry`（`ingress_config.go`）。`Namespace: "mcp"` 是字面量，两个 label 直接取 watcher 写进 `ServiceWrapper` 的字段；末尾还会把 nacos3 MCP 路线额外产出的 ServiceEntry 按 host 去重合并：

```go
func (m *IngressConfig) convertServiceEntry([]common.WrapperConfig) []config.Config {
	if m.RegistryReconciler == nil {
		return nil
	}
	serviceEntries := m.RegistryReconciler.GetAllServiceWrapper()
	out := make([]config.Config, 0, len(serviceEntries))
	hostSets := sets.Set[string]{}
	for _, se := range serviceEntries {
		if len(se.ServiceEntry.Hosts) == 0 {
			continue
		}
		out = append(out, config.Config{
			Meta: config.Meta{
				GroupVersionKind:  gvk.ServiceEntry,
				Name:              se.ServiceEntry.Hosts[0],
				Namespace:         "mcp",
				CreationTimestamp: se.GetCreateTime(),
				Labels: map[string]string{
					higressconst.RegistryTypeLabelKey: se.RegistryType,
					higressconst.RegistryNameLabelKey: se.RegistryName,
				},
			},
			Spec: se.ServiceEntry,
		})
		hostSets.Insert(se.ServiceEntry.Hosts[0])
	}
	// add service entry by host from nacos3 for mcp server
	seFromMcp := m.RegistryReconciler.GetAllConfigs(gvk.ServiceEntry)
	for _, cfg := range seFromMcp {
		se := cfg.Spec.(*networking.ServiceEntry)
		if len(se.Hosts) == 0 {
			continue
		}
		if !hostSets.Contains(se.Hosts[0]) {
			out = append(out, *cfg)
		}
	}
	return out
}
```

节选省去三行日志。`Spec` 直接就是 watcher 造出来的 `*networking.ServiceEntry`，这一层只做包装，不重新构造对象。

`GetAllConfigs` 还有一处合成逻辑：对 `gvk.WasmPlugin`，它会把所有 MCP 规则打包成一个自动生成的插件：`Name: "istio-autogenerated-mcp-wasmplugin"`、`Priority: 999`、`FailStrategy: FAIL_OPEN`（`registry/memory/cache.go`）。priority 999 意味着它排在极前，而 FAIL_OPEN 意味着 MCP 路由组件出问题时的取向是放行而不是拒绝。同一构造块还钉了 `ImagePullPolicy: Always`、`Phase: UNSPECIFIED_PHASE`、Url 取 `pkg/config/envs.go` 的 `MCP_SERVER_WASM_IMAGE_URL`（默认 `oci://.../mcp-server/all-in-one:1.0.0`，standalone 下被改写成 localhost:8002 的 http URL），`PluginConfig` 则由全部 `McpServerRule` 经 `json.Marshal` → `protojson.Unmarshal` 压成 struct。这是全仓三处 `extensions.WasmPlugin{` 制造点之一，见 [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)。

## Naming Rules

通用形态是 `服务名.分组.命名空间.provider`，但各来源的真实拼装差别很大（逐处行号）：

| 来源 | host 构造 | 位置 |
| --- | --- | --- |
| nacos v1 | `host = serviceName + "." + join(groupName, namespaceId, w.Type)` | `registry/nacos/watcher.go` |
| nacos v2 / v3 | 同结构，但**末段写死字符串 `"nacos"`**，不取 `w.Type` | `registry/nacos/v2/watcher.go`、 |
| consul | `服务名.datacenter.consul`（**没有分组与命名空间两段**） | `registry/consul/watcher.go`、 |
| zookeeper | host 本身就是接口名（Dubbo）或 `app.路径段`（Spring Cloud，斜杠转连字符），`.zookeeper` 只作为 wrapper 的 `Suffix` 字段 | `registry/zookeeper/watcher.go`、 |
| eureka | `app.eureka` | `registry/eureka/watcher.go` |
| static / dns | `w.Name + "." + w.Type` | `registry/direct/watcher.go` |
| nacos MCP 路线 | SE 后缀 `分组.命名空间.nacos`，**此处没有下划线替换步骤** | `registry/nacos/mcpserver/watcher.go` |

**下划线转连字符**的实现是 `strings.ReplaceAll(suffix, common.Underscore, common.Hyphen)`，落在 nacos v1 的 `watcher.go`（订阅回调）与同一文件的 `transformServiceEntry`（拆 dataId 的分组段）、v2 的 `watcher.go`，consul 侧则在 `registry/consul/watcher.go` 对整条 `service.datacenter.consul` 做替换。代码未写注释，动机是 DNS 主机名惯例不允许下划线，`DEFAULT_GROUP` 因此变成 `DEFAULT-GROUP`。

`RegistryConfig.Name` 的作用被高估了：**nacos / zk / consul / eureka 的 host 都不含 registry name**，name 只进 `ServiceWrapper.RegistryName`、进而变成 label 与 watcher 键。**唯一例外是 static 与 dns**——host 直接用 `name.type`，所以**改一个 static/dns 来源的 `name`，会直接改变所有指向它的路由目标 FQDN**，进而打断所有写了这个名字的 Ingress。

## Timers and Units

三个 nacos watcher 各自定义了同值常量：`DefaultRefreshInterval = 30s` 与 `DefaultRefreshIntervalLimit = 10s`（`registry/nacos/watcher.go`、`v2/watcher.go`、`mcpserver/watcher.go`）。CRD 字段 `NacosRefreshInterval int64`（`api/networking/v1/mcp_bridge.pb.go`）被当作 `time.Duration(int64)` 直接使用（`nacos/watcher.go`、`v2/watcher.go`）——**`time.Duration` 的单位是纳秒，所以"这个字段按纳秒填"与代码一致**，小于下限会被钳到 10s。同一个 watcher 家族里 `NacosTimeout` 却是**毫秒**（`DefaultNacosTimeout = 30000`，`v2/watcher.go`，传给 `constant.WithTimeoutMs`）——两个字段单位不同，是本层最容易写错的一处。

consul 同样 30s / 10s（`consul/watcher.go`）并有一个 `ConsulHealthPassing = "passing"`；eureka 只有 `DefaultFullRefreshIntervalLimit = 30s`（`eureka/watcher.go`）——**`WithEurekaFullRefreshInterval` 选项存在但全仓没有任何调用点**（reconcile 的 eureka 分支只传 5 个基础参数，`reconcile.go`），所以 eureka 的刷新周期在 CRD 层不可配。

此外：v1 的 `DefaultNacosTimeout` 同样 = **30000 毫秒**（`nacos/watcher.go`，与 v2 一致）；`--keepStaleWhenEmpty` 默认 **false**（`pkg/cmd/server.go`），全仓唯一消费点在 `registry/zookeeper/watcher.go`——只有 zookeeper 来源的 watcher 带该字段，其他来源即便配了这个 flag 也不生效。

地址服务器发现是 nacos v2 独享：`registry/nacos/address/address_discovery.go` 定义 `NACOS_PATH = "/nacos/serverlist"`、请求头 `Request-Module: Naming`、`DEFAULT_INTERVAL = 30s`，`Run()`每 30s 拉一次 server 列表。reconcile 只在 nacos2/nacos3 分支传 `WithNacosAddressServer`（`reconcile.go`），v1 分支没有这个选项。

## Per-Registry Behavior

**Nacos 三代。** `go.mod` 同时挂着 `nacos-sdk-go v1.0.8` 与 `.../v2 v2.3.5`：v1 watcher 用 `clients.NewNamingClient`（`nacos/watcher.go`）+ ticker 全量 `GetAllServicesInfo`+ 逐服务 `Subscribe`；v2 watcher 结构同构（回调工厂 `getSubscribeCallback`）。**`nacos3` 不是独立 watcher**，而是 v2 watcher 在特定条件下额外派生一个 mcpserver watcher（`v2/watcher.go`，存进 `w.mcpWatcher`），默认 `RegistryType: provider.Nacos2`。v2 的 `ServiceEntry.Resolution` 判定：默认 STATIC，**只要任一实例 IP 非合法 IP（`!isValidIP`）即整体降级为 DNS**；实例 `Weight` 经 `math.Round` 转 `uint32`，≤0 用默认 1。至于"v1 走 HTTP 长轮询、v2 走 gRPC 长连接"，本仓只能看到 SDK 代际与用法差异，**传输层实现未在一手代码里**（属 SDK 内部，见 Unverified）。

**ZooKeeper。** 常量在 `registry/zookeeper/types.go`：`DUBBO = "/dubbo/"`、`SPRING_CLOUD_SERVICES = "/services"`、`DUBBO_SERVICES = "/dubbo"`。默认 `zkServicesPath: []string{"/services"}`（`watcher.go`），而 `fetchAllServices` **先无条件扫 `/dubbo`再按配置扫 Spring Cloud 根路径**——所以 `zkServicesPath` 只能改 Spring Cloud 那半边，Dubbo 是硬编码必扫。Dubbo 子节点名即接口名，provider 路径 `/dubbo/<接口>/providers`，URL 做 `%3D→=`、`%26→&` 反转义后剥前缀。产物 `Resolution: STATIC` + WorkloadEntry 端点；客户端库是 `dubbogo/go-zookeeper/zk`。Dubbo provider URL 的**权重不是专门字段**：`GetDubboConfig`把 dubbo URL query 的单值参数全部透传进 `Endpoint.Metadata`（含 `weight` 等），分组（`group`）与版本（`version`，默认 `0.0.0`）单独从 query 取出并拼进 host 字符串 `providers:<interface>:<version>:<group>`。

**Consul。** 机制是 hashicorp 的 `watch.Plan` 阻塞查询（`watchers map[string]*watch.Plan`，`consul/watcher.go`；`plan.Token`）。`ConsulServiceTag` 读入即 `ToLower + TrimSpace`，`ConsulDatacenter` 走选项。生成的 `ServiceEntry.Resolution = ServiceEntry_STATIC`（端点直连，非 DNS）；`ConsulServiceTag` 的过滤是**小写精确匹配**（`filterTags`：tag 为空则全收，否则遍历实例 tags 做 `ToLower(tag)==consulTag`）。

**Eureka。** 是**完整实现**而非占位：306 行 watcher 加 `client/` 三个文件（`http_client.go` / `plan.go` / `struct.go`），base URL 由 `net.JoinHostPort(Domain, Port)` 拼，产物 STATIC + WorkloadEntry。

**static 与 dns 是同一个 watcher**（`registry/direct/watcher.go`，270 行），按 `w.Type` 分叉：static 解析 `ip:port` 与 `[IPv6]:port`→ STATIC；dns 先用 `domainRegex` 校验→ DNS。它还顺手做了两件事：**协议为 HTTPS 时自动生成 TLS SIMPLE 的 DestinationRule**，**DNS 类型只有一个端点时 SNI 自动取域名**。

### Refresh, Backoff and Failure Mechanics

逐类型再往下看一层，差异主要在"多久全量刷新一次、增量靠什么触发、空结果怎么处理"：

| 来源 | 全量刷新 | 增量/事件 | 空列表与容错 |
| --- | --- | --- | --- |
| `direct`（static/dns） | 不轮询；创建时生成一份 ServiceEntry / DestinationRule | 无 watcher 事件；dns 解析由 `Resolution: DNS` 交给 Envoy | 没有外部注册中心可失败；static 解析失败在构造阶段报错 |
| `consul` | `ConsulRefreshInterval` 默认 30s、下限 10s 的 ticker 调 `fetchAllServices` | 每个服务一个 `watch.Plan` 阻塞查询回调 `getSubscribeCallback`，`Filter` 按 tag | tag 先 `ToLower + TrimSpace`，实例 tag 转小写后精确相等；`Stop` 取消订阅并删除 cache key |
| `eureka` | `fullRefreshIntervalLimit` 默认 30s、下限 30s 的 ticker 调 `doFullRefresh` | client 有 `/apps/delta` 方法，但 watcher 注释明确 TODO，**当前只做全量** | `updateCacheWhenEmpty` 可配；空实例按该开关决定是否覆盖缓存 |
| `zookeeper` | 不按固定 ticker 全量；依赖子节点 watch，另起 `startScheduleWatchTask`，TTL 默认 10 分钟 | `/dubbo` 必扫，Spring Cloud 根路径 `zkServicesPath` 默认 `/services`；支持 `KeepStaleWhenEmpty` | `HandleClientRestart` 监听 `reconnectCh`，重连后 `fetchAllServices` 重建；连接参数 `ConnDelay=3`、`MaxFailTimes=3`、`DEFAULT_REG_TIMEOUT=10s` |
| `nacos2` / `nacos3` | `NacosRefreshInterval` 默认 30s、下限 10s 的 ticker 调 `fetchAllServices` | SDK `Subscribe` 回调 `getSubscribeCallback`；全量分页每页 50 条，失败最多重试 10 次，退避 `tries * 1s` | `DefaultUpdateCacheWhenEmpty=true`；服务键用 `group + "@@" + service` 拼接，`shouldSubscribe` 过滤非目标服务 |
| `nacos`（v1） | 同样是 ticker 全量列表 + 每服务 `Subscribe` | SDK v1 自己的推送机制 | 与 v2 独立实现，不复用 v2 的分页重试与 MCP 派生逻辑 |

结论上要区分"声明配置"和"实际动作"：Nacos / Consul 的 `RefreshInterval` 控制的是全量对账周期，真正让实例变更秒级生效的是各自的订阅或阻塞查询；Eureka 的 delta 通道虽有客户端代码但未接入 watcher；ZooKeeper 则把"订阅"做成了子节点 watch + 定时 TTL 校验的组合。

## Credentials

`registry/auth_option.go` 的 key 常量全集是五个：`nacosUsername`、`nacosPassword`、`etcdUsername`、`etcdPassword`、`consulToken`（文档提到的三个逐字一致；etcd 两个没有任何消费者，`registry/` 下也不存在 etcd watcher 目录，属死代码）。

取用逻辑在 `reconcile.go`：读 `registry.AuthSecretName`，为空则返回零值；否则 `Secrets(r.namespace).Get(...)`——**Secret 必须与控制器同命名空间，取不到就让整个 watcher 创建失败**（返回 error，向上传播）。所以"配了 authSecretName 但 Secret 名字写错"的表现是来源完全不生效，而不是降级为匿名。

真正消费 authOption 的只有三处：consul 的 token（`consul/watcher.go`）、nacos v2 的用户名密码（`v2/watcher.go`，AK/SK 另走 CRD 明文字段）、mcpserver watcher（`mcpserver/watcher.go`）。**`nacos`（v1）拿到 authOption 却从未使用**：字段在 `nacos/watcher.go`、`WithAuthOption` 选项也在，`reconcile.go` 确实把 authOption 传给了它（`reconcile.go`），但它的 `constant.NewClientConfig(...)`里没有任何凭据项，全文件再无第二处引用。⇒ 认证在 v2.2.5 的精确适用范围是 **nacos2 / nacos3 / nacos3-mcpserver / consul**；`eureka`、`zookeeper`、`direct`（static / dns）没有认证通路，zk 的 `NewWatcher` 参数里根本没有凭据位（`reconcile.go`）。

## MCP Server Route

三个字段定义在 `api/networking/v1/mcp_bridge.pb.go`：`McpServerExportDomains`（field 20）、`McpServerBaseUrl`（21）、`EnableMCPServer`（22，`*wrappers.BoolValue`）。传递链只有一条：reconcile 的 nacos2/nacos3 分支 → `WithMcpExportDomains` / `WithMcpBaseUrl` / `WithEnableMcpServer`（`reconcile.go`）→ v2 watcher 选项（`:307/:313/:319`）→ 条件成立时转交给 mcpserver watcher（`v2/watcher.go`）。

**"仅 nacos3"这条限制在代码里是软校验**：`v2/watcher.go` 的分支是"开了 `EnableMCPServer` 但 type 不是 `nacos3` ⇒ 打一条 `log.Errorf("can not create mcpWatcher for nacos 2.x type, required nacos 3.x")` 然后继续"。也就是说 **nacos2 上配了 MCP 开关不会报错、不会影响普通服务发现，只是静默不开 MCP**，且 `registry/` 层没有任何 admission 校验；console 是否在 API 层补了这道校验未核实（独立仓库）。

mcpserver watcher 的产出是**一组自动生成的资源**，命名规则在 `registry/mcp_model.go` 的常量与 `mcpserver/watcher.go` 的格式化：`istio-autogenerated-mcp-{vs,se,dr,httproute,mcpserver}-<dataId 去掉 .json>`。`McpServerExportDomains` 用作 VirtualService 的 hosts，`McpServerBaseUrl` 作为路径前缀合并。数据模型侧：`McpServerRule` 带 `_rules_` / `_match_route_` 的 json tag（`registry/mcp_model.go`）——注意**这与 WasmPlugin 转换用的下划线键同名但无关**：前者是 MCP 配置模型，后者是 `ingress_config.go` 的模板改写，二者只是键名巧合。`McpTool` 含 `Request` / `Response` schema 等字段。

## Call Chain

1. McpBridge 事件 → `AddOrUpdateMcpBridge`（`ingress_config.go`，先过 `name == "default"` 门）→ 懒构造 `reconcile.NewReconciler(...)`（起，闭包负责向 XDS 侧广播五类合成资源）。
2. `Reconcile(mcpbridge)`（`reconcile.go`）→ 回填 proxy 监听端口→ `reconcileRegistries(spec.registries)`→ `reconcileProxies(spec.proxies)`→ `PurgeStaleItems()` 有清除则触发一次 `serviceUpdate()`。
3. `reconcileRegistries` 做三分类 diff→ 对每个新配置走 `generateWatcherFromRegistryConfig`：先 `getAuthOption`（经 `reconcile.go` 读 Secret）→ `switch` 建 watcher → `go watcher.Run()` → 等 Ready（60s）。
4. `watcher.Run()`（以 nacos v2 为例，`:335-`）ticker 全量 + `Subscribe` 增量 → 组 `ServiceEntry` / `WorkloadEntry`→ `cache.UpdateServiceWrapper(host, ...)` → `w.UpdateService()`。
5. `serviceUpdate` 回到配置层：`convertServiceEntry`（`ingress_config.go`）从 `GetAllServiceWrapper()` 产出 Istio config（Namespace `"mcp"`），与 `GetAllConfigs` 的 MCP 自动资源合并去重后交给 pilot。

## Unverified

nacos SDK 的传输层差别（v1 长轮询 / v2 gRPC 长连接）未读 SDK 源码——`nacos-sdk-go v1.0.8` 与 `.../v2 v2.3.5` 的代际差异可见（`go.mod`），但传输实现属 SDK 内部，本机 module cache 无该 SDK，故未逐行核实；console 是否对 `enableMCPServer` + `type` 组合做前置校验未核实（独立仓库，见 Credentials 段）。

## Links

- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)
- [Source Map](/docs/CS/Framework/Higress/Source_Map.md)
- [Nacos](/docs/CS/Framework/nacos/Nacos.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)

## References

- [Higress v2.2.5 源码](https://github.com/alibaba/higress/tree/v2.2.5)
- [Mcp Bridge 配置说明](https://higress.ai/docs/latest/user/mcp-bridge/)
- [配置 Ingress 转发给注册在 Nacos 的服务](https://higress.ai/docs/latest/user/nacos-route/)
- [实现 SpringCloud 服务发现和路由](https://higress.ai/docs/latest/user/spring-cloud/)
- [Higress 对接 Dubbo 服务](https://higress.ai/docs/latest/user/dubbo/)

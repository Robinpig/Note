## Introduction

这一页只回答一个问题：**`higress serve` 这个进程是怎样从 `main` 装配出来的**。范围覆盖命令行入口、`bootstrap.NewServer` 的初始化顺序、组件与端口的启动时序、就绪门、HTTP 管理面以及停机路径。

需要先划清三条边界：

- 配置如何从 informer 变成 xDS，归 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)；本页只在装配点上说明谁持有哪些对象。
- 启动时的 CRD 契约检查只讲它在生命周期中的位置，检查项与字段清单归 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 的 CRD Version Gate at Startup 一节。
- 进程里的 `certServer` 只讲何时创建、何时监听、何时退出；ACME 签发细节归 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)。

基准仍是 Higress 主仓 v2.2.5（tag `v2.2.5`，commit `4deae1dd`）。`istio/` 子模块为空，因此凡是进入 fork 的 `server.Instance`、`xds.DiscoveryServer.Start`、`cmd.WaitSignal` 的行为，都不在本页作断言。

关键的源码事实：

1. 整个控制面就是一个 `higress serve`，根命令另有 `version`。`serve` 用 `serverProvider(serverArgs)` 造对象，`Start(stop)` 只负责装好组件和监听并启动停机观察，随后返回；真正阻塞等信号的是 `cmd.WaitSignal(stop)`。
2. `NewServer` 串行执行 7 个初始化函数。**`initXdsServer` 早于 `initConfigController`**，因此 HTTP mux 和 gRPC server 都是在翻译层还不存在时就建好的；`initConfigController` 通过把同一个 `*xds.DiscoveryServer` 传给 `NewIngressTranslation` 完成反向接线。
3. 就绪有两道串行门：`configController.HasSynced()`，以及 `CommittedUpdates >= InboundUpdates`。任何一道失败，`Start` 直接返回 `failed to sync cache`，**不会去监听 gRPC/HTTP**。
4. `/registry/watcherStatus` 在主仓内的类型断言对象 `s.environment.IngressStore` 没有任何赋值——唯一一行赋值被注释掉了；按主仓源码该端点无法取到 `IngressTranslation`。

<div style="text-align: center;">

![higress serve 进程的装配与生命周期](./img/higress-bootstrap-lifecycle.svg)

</div>

<p style="text-align: center;">图 1. higress serve 进程的装配与生命周期：左上是 NewServer 的 7 个串行初始化函数，右上是 Start 的三段（CRD 体检 → 等两道就绪门 → 开监听），下半是信号到达后的停机路径；虚线框是 fork 内部实现，只在 Unverified 里说明。</p>

## CLI 入口与参数

`cmd/higress/main.go` 只有两步：打开 klog 与 cobra 的日志桥接，然后执行根命令；`Execute()` 报错就写到 stderr 并以 `Exit(1)` 退出：

```go
func main() {
	log.EnableKlogWithCobra()
	if err := cmd.GetRootCommand().Execute(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

根命令在 `pkg/cmd/root.go`，只有 `serve` 和 `version` 两个子命令。`version` 读取的是链接期通过 `-ldflags` 注入的两个包变量 `higressVersion` 与 `gitCommitID`（`pkg/cmd/version/version.go`），支持 `-o yaml` / `-o json`，默认打印 `HIGRESS_VERSION` 与 `GIT_COMMIT_ID` 两行：

```go
func Get() Info {
	return Info{
		HigressVersion: higressVersion,
		GitCommitID:    gitCommitID,
	}
}
```

`serve` 的装配代码在 `pkg/cmd/server.go`。三个关键钩子都是包级变量，给测试替换用：`serverProvider`（默认 `bootstrap.NewServer`）、`waitForMonitorSignal`（默认 fork 的 `cmd.WaitSignal`）、以及构建 `serverArgs` 时一次性读取的两个环境变量。命令体的结构是"造对象 → 启动 → 等信号 → 等收尾"：

```go
			stop := make(chan struct{})

			server, err := serverProvider(serverArgs)
			if err != nil {
				return fmt.Errorf("fail to create higress server: %v", err)
			}

			if err := server.Start(stop); err != nil {
				return fmt.Errorf("fail to start higress server: %v", err)
			}

			waitForMonitorSignal(stop)

			server.WaitUntilCompletion()
```

也就是说 `Start` 不是长期阻塞的 `Serve`；它完成监听与停机协程挂载之后返回，信号由 `cmd.WaitSignal` 接手。`stop` 一旦关闭：停机协程会停 gRPC 与 xDS，`server.Wait()` 等所有组件退出。`PreRunE` 用 `loggingOptions` 配置日志，logging flags 与 gRPC keepalive flags 都挂在 `serveCmd` 上。

### 默认参数

`serverArgs` 的零值初始化（`pkg/cmd/server.go`）已经把监听地址和 xDS 选项定死，随后各 flag 只是覆盖字段：

```go
	serverArgs = &bootstrap.ServerArgs{
		Debug:                true,
		NativeIstio:          true,
		HttpAddress:          ":8888",
		CertHttpAddress:      ":8889",
		GrpcAddress:          ":15051",
		GrpcKeepAliveOptions: keepalive.DefaultOption(),
		XdsOptions: bootstrap.XdsOptions{
			DebounceAfter:         features.DebounceAfter,
			DebounceMax:           features.DebounceMax,
			EnableEDSDebounce:     features.EnableEDSDebounce,
			KeepConfigLabels:      keepConfigLabels,
			KeepConfigAnnotations: keepConfigAnnotations,
		},
	}
```

常用 flag 与默认值（全部来自 `pkg/cmd/server.go`）：

| Flag | 默认值 | 去向与说明 |
| :-- | :-- | :-- |
| `--ingressClass` | `higress` | `common.Options.IngressClass`；空串表示监听所有 Ingress，设为 `nginx` 时兼容无 class 的 Ingress（`config/constants` 与 `ingress` 控制器约定） |
| `--gatewayClass` | `higress` | `common.Options.GatewayClass`，只处理属于该 GatewayClass 的资源 |
| `--gatewaySelectorKey` / `--gatewaySelectorValue` | `higress` / `higress-system-higress-gateway` | Gateway 资源选择标签，写入翻译层 `Selector.MatchLabels` |
| `--enableStatus` | `true` | `Options.EnableStatus`，Ingress 状态回写开关 |
| `--watchNamespace` | 空（全命名空间） | `Options.WatchNamespace`，同时决定各 informer 的监听范围 |
| `--httpAddress` | `:8888` | 管理面 HTTP（debug、`/ready`、`/registry/watcherStatus`） |
| `--grpcAddress` | `:15051` | xDS gRPC（ADS）监听地址 |
| `--certHttpAddress` | `:8889` | 自动 HTTPS 的 HTTP-01 挑战监听地址 |
| `--enableAutomaticHttps` | `false` | 为真才 `InitServer()` 并 `Run(stop)`；为假时只创建 cert 对象并调用 `InitDefaultConfig()` |
| `--automaticHttpsEmail` | 空 | cert 模块的 ACME 邮箱 |
| `--kubeconfig` | 空（in-cluster） | 传给 `istiokube.DefaultRestConfig` |
| `--kubernetesApiQPS` / `--kubernetesApiBurst` | `80.0` / `160` | K8s rest.Config 限速 |
| `--clusterID` | `Kubernetes` | `common.Options.ClusterId`；在 `NewIngressTranslation` 与 `initConfigController` 中被归一为空串 |
| `--clusterAliases` | 空 map | 传给 `xds.NewDiscoveryServer` |
| `--domain` | `cluster.local` | `KubeOptions.DomainSuffix` |
| `--gatewayHttpPort` / `--gatewayHttpsPort` | `80` / `443` | 写入翻译层，供网关 listener 与状态推导使用 |
| `--keepStaleWhenEmpty` | `false` | 保留空 endpoints 的旧 ServiceEntry |
| `--debug` | `true` | 只存进 `ServerArgs.Debug`，主仓内未见读取点 |

`ServerArgs` 里还有 `MeshId`、`RegionId`、`NativeIstio`、`RegistryOptions.FileDir`、`DistributionTrackingEnabled` 等字段，主仓内没有消费点或已被注释（`buildLedger` 整段标注 "ledger has been removed in istio 1.27"），`serve` 的 flag 也没有暴露它们。这些字段要么是跟随 pilot `RegistryOptions` 留下的结构残骸，要么由测试直接构造，不应从字段存在推断有对应功能。

两个环境变量在包初始化时就读取为布尔值，再塞进 `XdsOptions`：

```go
	keepConfigLabels = env.Register(
		"CONTROLLER_KEEP_XDS_CONFIG_LABELS",
		true,
		"If enabled, Higress Controller will keep all the labels when converting configs to xDS resources."+
			" By default this is enabled. So far, this feature only works for Gateway resource.",
	).Get()

	keepConfigAnnotations = env.Register(
		"CONTROLLER_KEEP_XDS_CONFIG_ANNOTATIONS",
		true,
		"If enabled, Higress Controller will keep the annotations when converting configs to xDS resources."+
			" By default this is enabled. So far, this feature only works for Gateway resource.",
	).Get()
```

它们只影响 `mcp.GeneratorOptions`，并且源码注释明确"当前只对 Gateway 资源生效"。`pkg/config/envs.go` 另有一组包级环境变量，在包初始化时读取一次：

| 环境变量 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `POD_NAMESPACE` | `higress-system` | 控制面自身所在的系统命名空间；`initConfigController` 与 `initAutomaticHttps` 都取它 |
| `POD_NAME` | 空 | Pod 身份标识，bootstrap 不读取 |
| `GATEWAY_NAME` | `higress-gateway` | 网关名默认值 |
| `REVISION` | 空 | Istio revision 口径的标签值 |
| `MCP_SERVER_WASM_IMAGE_URL` | `oci://higress-registry.cn-hangzhou.cr.aliyuncs.com/mcp-server/all-in-one:1.0.0` | 内置 MCP server 的默认 Wasm 镜像地址 |
| `AI_ENDPOINT_PICKER_PLUGIN_URL` | `oci://higress-registry.cn-hangzhou.cr.aliyuncs.com/plugins/ai-endpoint-picker:2.0.1` | Gateway API inference 路由自动注入的插件 OCI 地址 |

## NewServer：七个串行初始化函数

`NewServer`（`pkg/bootstrap/server.go`）先搭 `model.Environment`，再按固定顺序执行初始化，**任何一步返回 error 都会让整个进程启动失败**：

```go
func NewServer(args *ServerArgs) (*Server, error) {
	e := model.NewEnvironment()
	e.DomainSuffix = constants.DefaultClusterLocalDomain
	//e.SetLedger(buildLedger(args.RegistryOptions))
	ac := aggregate.NewController(aggregate.Options{
		MeshHolder: e,
	})
	e.ServiceDiscovery = ac
	s := &Server{
		ServerArgs:      args,
		httpMux:         http.NewServeMux(),
		environment:     e,
		readinessProbes: make(map[string]readinessProbe),
		server:          server.New(),
	}
	s.environment.Watcher = meshwatcher.NewTestWatcher(&v1alpha1.MeshConfig{})
	s.environment.Init()
	initFuncList := []func() error{
		s.initKubeClient,
		s.initXdsServer,
		s.initHttpServer,
		s.initConfigController,
		s.initRegistryEventHandlers,
		s.initAuthenticators,
		s.initAutomaticHttps,
	}

	for _, f := range initFuncList {
		if err := f(); err != nil {
			return nil, err
		}
	}
```

`Environment` 上有三处装配值得单独记：

- `e.DomainSuffix` 用 pilot 的 `constants.DefaultClusterLocalDomain`（`cluster.local`），不从 `--domain` 取；`--domain` 写的是 `RegistryOptions.KubeOptions.DomainSuffix`，两者是不同层。
- `e.ServiceDiscovery` 被设成 pilot 的 `aggregate.NewController`，MeshHolder 指向自己；服务发现层本身不接 `k8s` 的 `aggregate.Controller`（服务注册中心有自己的内存 store，见 [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md)）。
- `e.Watcher` 注入的是 `meshwatcher.NewTestWatcher(&v1alpha1.MeshConfig{})`，一个静态空 MeshConfig；这正是"`higress-config` 的 `mesh` 段不生效"的装配层原因。

### 1. initKubeClient

如果 `s.kubeClient` 已被外部注入（测试或定制构建）就直接返回；否则用 `istiokube.DefaultRestConfig(KubeConfig, "", ...)` 建 rest.Config，再把 `KubernetesAPIQPS` / `KubernetesAPIBurst` 写进 `QPS` / `Burst`。随后调用 Higress 自己的 `higresskube.NewClient(..., "higress")` 并打开 CRD watcher：

```go
	kubeRestConfig, err := istiokube.DefaultRestConfig(s.RegistryOptions.KubeConfig, "", func(config *rest.Config) {
		config.QPS = s.RegistryOptions.KubeOptions.KubernetesAPIQPS
		config.Burst = s.RegistryOptions.KubeOptions.KubernetesAPIBurst
	})
	if err != nil {
		return fmt.Errorf("failed creating kube config: %v", err)
	}
	s.kubeClient, err = higresskube.NewClient(istiokube.NewClientConfigForRestConfig(kubeRestConfig), "higress")
	if err != nil {
		return fmt.Errorf("failed creating kube client: %v", err)
	}
	s.kubeClient = higresskube.EnableCrdWatcher(s.kubeClient)
	return nil
```

`pkg/kube/client.go` 的 `NewClient` 在 pilot 的 `istiokube.NewClient` 之外挂了三样东西：

1. Higress 自有的 `higressclient` typed client 与 `SharedInformerFactory`，`resyncInterval = 0`（显式关闭周期重同步）；
2. Knative `kingressclient` 与它的 informer factory——但只在 `CheckKIngressCRDExist(restConfig)` 列出集群 CRD 且命中 `ingresses.networking.internal.knative.dev` 时才创建，否则 `kingressInformer = nil`；
3. 一个包装类型 `client`，额外暴露 `Higress()/HigressInformer()/KIngress()/KIngressInformer()`。

`RunAndWait(stop)` 会先跑内嵌的 pilot client，再启动 Higress informer 并等 cache sync；`kingressInformer != nil` 时再启动 Knative informer 并等 sync。生产路径 `fastSync=false`，直接走各 factory 的 `WaitForCacheSync(stop)`；`fastSync` 只由 `NewFakeClient` 打开，供测试绕开 100ms 轮询延迟。`EnableCrdWatcher` 只是把 pilot 的 `istiokube.EnableCrdWatcher` 套在内嵌 client 上，使 CRD 出现/消失能触发后续 informer 重建，Higress 自己没有另写实现。

### 2. initXdsServer（并顺带建 gRPC server）

这一步同时做三件事：创建 `DiscoveryServer`、填 generator 表、注册组件并构造 gRPC server。

```go
	s.xdsServer = xds.NewDiscoveryServer(s.environment, s.RegistryOptions.KubeOptions.ClusterAliases, krt.GlobalDebugHandler)
	generatorOptions := mcp.GeneratorOptions{KeepConfigLabels: s.XdsOptions.KeepConfigLabels, KeepConfigAnnotations: s.XdsOptions.KeepConfigAnnotations}
	s.xdsServer.Generators[gvk.WasmPlugin.String()] = &mcp.WasmPluginGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.DestinationRule.String()] = &mcp.DestinationRuleGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.EnvoyFilter.String()] = &mcp.EnvoyFilterGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.Gateway.String()] = &mcp.GatewayGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.VirtualService.String()] = &mcp.VirtualServiceGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.ServiceEntry.String()] = &mcp.ServiceEntryGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	for _, schema := range collections.Pilot.All() {
		gvk := schema.GroupVersionKind().String()
		if _, ok := s.xdsServer.Generators[gvk]; !ok {
			s.xdsServer.Generators[gvk] = &mcp.FallbackGenerator{Environment: s.environment, Server: s.xdsServer}
		}
	}
	s.xdsServer.ProxyNeedsPush = func(proxy *model.Proxy, req *model.PushRequest) (*model.PushRequest, bool) {
		return req, true
	}
	s.server.RunComponent("xds-server", func(stop <-chan struct{}) error {
		log.Infof("Starting ADS server")
		s.xdsServer.Start(stop)
		return nil
	})
	return s.initGrpcServer()
```

- 六个具名 generator：`WasmPlugin`、`DestinationRule`、`EnvoyFilter`、`Gateway`、`VirtualService`、`ServiceEntry`；其余 `collections.Pilot.All()` 的 GVK 全部补 `FallbackGenerator`。
- `ProxyNeedsPush` 恒返回 `(req, true)`，即不做按需推送过滤。
- `RunComponent("xds-server", ...)` 只是**登记**组件，此时不运行；真正 `Start` 发生在后面的 `s.server.Start(stop)`。
- `XdsOptions.DebounceAfter` / `DebounceMax` / `EnableEDSDebounce` 被这行初始化从 pilot features 抄过来，但 `DiscoveryServer` 构造参数里并没有它们，属于**只进结构体、不进行为**的死字段（[Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 有同样结论）。

`initGrpcServer` 把 xDS 服务与 gRPC reflection 注册进同一个 `grpc.NewServer`：

```go
	interceptors := []grpc.UnaryServerInterceptor{
		// setup server prometheus monitoring (as final interceptor in chain)
		prometheus.UnaryServerInterceptor,
	}
	grpcOptions := istiogrpc.ServerOptions(s.GrpcKeepAliveOptions, interceptors...)
	s.grpcServer = grpc.NewServer(grpcOptions...)
	s.xdsServer.Register(s.grpcServer)
	reflection.Register(s.grpcServer)
	return nil
```

注意监听尚未发生：`net.Listen` 要等到 `Start` 里缓存同步之后。

### 3. initHttpServer

```go
	s.httpServer = &http.Server{
		Addr:        s.HttpAddress,
		Handler:     s.httpMux,
		IdleTimeout: 90 * time.Second, // matches http.DefaultTransport keep-alive timeout
		ReadTimeout: 30 * time.Second,
	}
	s.xdsServer.AddDebugHandlers(s.httpMux, nil, true, nil)
	s.httpMux.HandleFunc("/ready", s.readyHandler)
	s.httpMux.HandleFunc("/registry/watcherStatus", s.withConditionalAuth(s.registryWatcherStatusHandler))
```

三个来源挂在同一个 `ServeMux` 上：fork 注册的 `/debug/*`、自有的 `/ready`、自有的 `/registry/watcherStatus`。`http.Server` 没有写超时（`WriteTimeout` 为零值），只有 `ReadTimeout` 30s 与 `IdleTimeout` 90s。

### 4. initConfigController

```go
	ns := higressconfig.PodNamespace
	options := common.Options{
		Enable:               true,
		ClusterId:            s.RegistryOptions.KubeOptions.ClusterID,
		IngressClass:         s.IngressClass,
		GatewayClass:         s.GatewayClass,
		WatchNamespace:       s.WatchNamespace,
		EnableStatus:         s.EnableStatus,
		SystemNamespace:      higressconfig.PodNamespace,
		GatewaySelectorKey:   s.GatewaySelectorKey,
		GatewaySelectorValue: s.GatewaySelectorValue,
		GatewayHttpPort:      s.GatewayHttpPort,
		GatewayHttpsPort:     s.GatewayHttpsPort,
	}
	if options.ClusterId == "Kubernetes" {
		options.ClusterId = ""
	}

	ingressConfig := translation.NewIngressTranslation(s.kubeClient, s.xdsServer, ns, options)
	ingressConfig.AddLocalCluster(options)

	s.configStores = append(s.configStores, ingressConfig)

	// Wrap the config controller with a cache.
	aggregateConfigController, err := configaggregate.MakeCache(s.configStores)
	if err != nil {
		return err
	}
	s.configController = aggregateConfigController

	// Create the config store.
	s.environment.ConfigStore = aggregateConfigController

	// s.environment.IngressStore = ingressConfig

	// Defer starting the controller until after the service is created.
	s.server.RunComponent("config-controller", func(stop <-chan struct{}) error {
		go s.configController.Run(stop)
		return nil
	})
```

这里完成了控制面的主接线：

- `translation.NewIngressTranslation` 内部建 `IngressConfig` 与 `KIngressConfig`；后者在 `KIngressInformer() == nil`（集群没有 Knative CRD）时直接返回 nil，`IngressTranslation` 后续每处都判空，所以普通 K8s 集群里它只是空壳。
- `AddLocalCluster(options)` 往 `remoteIngressControllers` 写入本地 ingress 控制器（按集群是否有 `networking.k8s.io/v1` 选择 `ingressv1` 或 `ingress` 实现），建 `SecretController` 并挂两个回调；`features.EnableGatewayAPI` 为真时再建一个 Gateway API 控制器。服务来源、Gateway API 的细节分别见 [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md) 与 [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)。
- `configaggregate.MakeCache` 把翻译对象包成不可写缓存赋给 `s.configController` 与 `environment.ConfigStore`；xDS 侧的 `Environment.List` 最终就走到这里。
- **`s.environment.IngressStore = ingressConfig` 被注释掉**。这行本来要供管理面端点读取 `IngressTranslation`，注释后 `IngressStore` 保持零值。
- `"config-controller"` 同样是登记组件，等 `s.server.Start(stop)` 时才起 goroutine。

`IngressTranslation` 的 `HasSynced()` 同时看 `ingressConfig` 与（非 nil 的）`kingressConfig`；`Run` 也分别起两个 goroutine。`List` 只接受 `Gateway` / `VirtualService` / `DestinationRule` / `EnvoyFilter` / `ServiceEntry` / `WasmPlugin` 六类且只支持全命名空间，其余返回 nil；`Get` 直接返回 nil，`Create/Update/Status/Patch/Delete` 全返回 `common.ErrUnsupportedOp`。这就是"pilot 反向 pull、翻译层只读"在对象契约上的落点。

### 5. initRegistryEventHandlers

```go
	configHandler := func(prev config.Config, curr config.Config, event model.Event) {
		// For update events, trigger push only if spec has changed.
		pushReq := &model.PushRequest{
			Full: true,
			ConfigsUpdated: map[model.ConfigKey]struct{}{{
				Kind:      gvk.MustToKind(curr.GroupVersionKind),
				Name:      curr.Name,
				Namespace: curr.Namespace,
			}: {}},
			Reason: model.NewReasonStats(model.ConfigUpdate),
		}
		s.xdsServer.ConfigUpdate(pushReq)
	}
	schemas := common.IngressIR.All()
	for _, schema := range schemas {
		s.configController.RegisterEventHandler(schema.GroupVersionKind(), configHandler)
	}
	return nil
```

- 遍历的是 `common.IngressIR.All()`，与前面 `IngressTranslation.Schemas()` 返回的是同一个集合（六类资源）。
- 每次事件都构造成 `Full: true` 且带单个 `ConfigsUpdated` 的 `PushRequest`，Reason 是 `ConfigUpdate`。
- 注释写"For update events, trigger push only if spec has changed"，但**这个函数体内没有比较 spec 的逻辑**，`prev` 根本没被使用；事件是否已被上游过滤取决于 config store 与控制器（例如 Ingress 控制器在对象已见过时自己比较 Annotations/Labels/Spec，见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)）。
- 注册动作发生在组件启动前；handler 真正被调用，要等 `configController.Run(stop)` 跑起来并收到 informer 事件。

### 6. initAuthenticators

```go
	authenticators := []security.Authenticator{
		&authenticate.ClientCertAuthenticator{},
	}
	authenticators = append(authenticators,
		kubeauth.NewKubeJWTAuthenticator(s.environment.Watcher, s.kubeClient.Kube(), s.RegistryOptions.KubeOptions.ClusterID, nil, nil))
	if features.XDSAuth {
		s.xdsServer.Authenticators = authenticators
	}
	return nil
```

认证器列表固定由"客户端证书 + Kubernetes ServiceAccount JWT"组成，但只有 pilot 的 `features.XDSAuth` 为真时才挂到 `xdsServer.Authenticators`；为假时这个切片被丢弃，xDS 端点不做认证。`KubeJWTAuthenticator` 的第三个参数传的是 `RegistryOptions.KubeOptions.ClusterID`，不是 `initConfigController` 里归一化后的空串——默认值 `Kubernetes` 会原样传给该认证器。

### 7. initAutomaticHttps

```go
	certOption := &cert.Option{
		Namespace:     higressconfig.PodNamespace,
		ServerAddress: s.CertHttpAddress,
		Email:         s.AutomaticHttpsEmail,
	}
	certServer, err := cert.NewServer(s.kubeClient.Kube(), s.xdsServer, certOption)
	if err != nil {
		return err
	}
	s.certServer = certServer
	log.Infof("init cert default config")
	s.certServer.InitDefaultConfig()
	if !s.EnableAutomaticHttps {
		log.Info("automatic https is disabled")
		return nil
	}
	return s.certServer.InitServer()
```

`certServer` **总是被创建**并调用 `InitDefaultConfig()`（返回值未接收）；`EnableAutomaticHttps=false` 时只跳过 `InitServer()`，日志打印 `automatic https is disabled`。之后 `Start` 里也只有 `EnableAutomaticHttps` 为真才会起 `certServer.Run(stop)` 监听 `:8889`。所以"没开自动 HTTPS"只意味着不监听挑战端口、不跑 server，**不等于这个对象不存在**。

### 初始化之后的收尾

循环结束后还有两件事：

```go
	s.server.RunComponent("kube-client", func(stop <-chan struct{}) error {
		s.kubeClient.RunAndWait(stop)
		return nil
	})

	s.readinessProbes["xds"] = func() (bool, error) {
		return s.xdsServer.IsServerReady(), nil
	}
```

组件登记顺序因此是 **`xds-server` → `config-controller` → `kube-client`**（前两个在 init 函数内登记，最后一个在循环后登记），与初始化的 `initKubeClient → initXdsServer → …` 顺序不同。三者的真正启动都在 `s.server.Start(stop)`；`server.Instance` 是否按登记顺序启动、还是并发启动，取决于 fork，主仓不可核实。唯一的就绪探针叫 `xds`，指向 `xdsServer.IsServerReady()`。

## Start：三道阶段与两道就绪门

`Start` 的骨架（省去 CRD 告警打印）如下：

```go
	if err := s.server.Start(stop); err != nil {
		return err
	}
	if !s.waitForCacheSync(stop) {
		return fmt.Errorf("failed to sync cache")
	}
	// Inform Discovery Server so that it can start accepting connections.
	s.xdsServer.CachesSynced()
	grpcListener, err := net.Listen("tcp", s.GrpcAddress)
	if err != nil {
		return err
	}
	go func() {
		log.Infof("starting gRPC discovery service at %s", grpcListener.Addr())
		if err := s.grpcServer.Serve(grpcListener); err != nil {
			log.Errorf("error serving GRPC server: %v", err)
		}
	}()
	httpListener, err := net.Listen("tcp", s.HttpAddress)
	if err != nil {
		return err
	}
	go func() {
		log.Infof("starting HTTP service at %s", httpListener.Addr())
		if err := s.httpServer.Serve(httpListener); err != nil {
			log.Errorf("error serving http server: %v", err)
		}
	}()

	if s.EnableAutomaticHttps {
		go func() {
			log.Infof("starting Automatic Cert HTTP service at %s", s.CertHttpAddress)
			if err := s.certServer.Run(stop); err != nil {
				log.Errorf("error serving Automatic Cert HTTP server: %v", err)
			}
		}()
	}

	s.waitForShutDown(stop)
	return nil
```

### 阶段一：CRD 版本体检

在 `s.server.Start(stop)` 之前，`Start` 用 30 秒超时的 context 调 `higresskube.CheckCRDVersions(crdCheckCtx, s.kubeClient.RESTConfig())`，同时起一个 goroutine 在 `stop` 到达时取消该 context。返回值只用于打印 `CRD VERSION WARNINGS` 横幅和两条修复命令提示，**没有任何 error 返回路径**；检查通过时打印 `All required CRDs are up-to-date`。检查契约来自嵌入的 `api/kubernetes/customresourcedefinitions.gen.yaml`，只比较 storage 版本名与三个 CRD 的 critical 字段，细节在 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 的 CRD Version Gate at Startup。

这里要补一个时序点：CRD 检查发生在 `s.server.Start(stop)` 之前，也就是说**它早于 kube-client 组件真正启动**，`CheckCRDVersions` 用的是 `kubeClient.RESTConfig()` 新建的 API extensions client，不依赖任何 informer cache。这也解释了为什么它能用 30 秒超时保护——检查本身只是一次 `List` CRD，即使 apiserver 退化也不会把启动永久卡住。

### 阶段二：启动组件与等待就绪

`waitForCacheSync` 有两道串行门：

```go
	if !cache.WaitForCacheSync(stop, s.cachesSynced) {
		log.Errorf("Failed waiting for cache sync")
		return false
	}
	log.Infof("All controller caches have been synced up in %v", time.Since(start))

	// At this point, we know that all update events of the initial state-of-the-world have been
	// received. We wait to ensure we have committed at least this many updates. This avoids a race
	// condition where we are marked ready prior to updating the push context, leading to incomplete
	// pushes.
	expected := s.xdsServer.InboundUpdates.Load()
	if !cache.WaitForCacheSync(stop, func() bool { return s.pushContextReady(expected) }) {
		log.Errorf("Failed waiting for push context initialization")
		return false
	}
```

| 门 | 判定 | 含义 |
| :-- | :-- | :-- |
| 第一道 | `s.configController.HasSynced()` | 聚合同步缓存里的翻译 store 已同步；`IngressTranslation.HasSynced()` 还要等 Knative 侧（存在时） |
| 第二道 | `s.xdsServer.CommittedUpdates.Load() >= expected` | `expected` 取自第一道通过那一刻的 `InboundUpdates`；等 xDS 的 push context 把这些初始更新都提交完，避免"已 ready 但 push context 还没建好" |

两道门任一在 `stop` 前未通过，`waitForCacheSync` 返回 false，`Start` 返回 `failed to sync cache`，**gRPC 与 HTTP 端口都不会监听**。这正是排查"进程在跑但端口没开、日志停在 Waiting for caches to be synced"的入口：问题在 informer 同步或初始推送提交，而不在监听绑定。

### 阶段三：监听与返回

通过两道门后严格按顺序做四件事：

1. `s.xdsServer.CachesSynced()`：通知 `DiscoveryServer` 可以接受连接；
2. `net.Listen("tcp", s.GrpcAddress)` 并异步 `grpcServer.Serve`；
3. `net.Listen("tcp", s.HttpAddress)` 并异步 `httpServer.Serve`；
4. 若 `EnableAutomaticHttps`，异步 `certServer.Run(stop)`。

四个动作里 gRPC 与 HTTP 是串行的 `net.Listen`（gRPC 失败直接 return，HTTP 不会尝试），启动失败只写一行 error 日志、不触发进程退出——`Serve` 返回的错误被 goroutine 里 `log.Errorf` 吞掉。随后 `s.waitForShutDown(stop)` 挂上停机协程并立即返回，`serve` 命令继续走到 `cmd.WaitSignal(stop)` 阻塞等待信号。

## 管理面：8888 上到底有什么

`initHttpServer` 注册的三类端点，在 v2.2.5 的归属与鉴权各不相同：

| 端点 | 注册者 | 行为 | 鉴权 / 门控 |
| :-- | :-- | :-- | :-- |
| `/debug/*` | `xdsServer.AddDebugHandlers`（pilot fork） | 约 30 个调试端点，如 `configz`、`adsz`、`syncz`、`config_dump` | fork 的 `features.EnableDebugOnHTTP` 门控；`DebugAuth` 决定是否要求认证 |
| `/ready` | `bootstrap` | 遍历 `readinessProbes`，任一 `!ready` 写 503；当前只有 `xds` 一项 | 无鉴权 |
| `/registry/watcherStatus` | `bootstrap` | 返回 `RegistryReconciler.GetRegistryWatcherStatusList()` 的 JSON | `features.DebugAuth` 为真时包一层 `AllowAuthenticatedOrLocalhost` |

`/ready` 的循环很直接：

```go
func (s *Server) readyHandler(w http.ResponseWriter, _ *http.Request) {
	for name, fn := range s.readinessProbes {
		if ready, err := fn(); !ready {
			log.Warnf("%s is not ready: %v", name, err)
			w.WriteHeader(http.StatusServiceUnavailable)
			return
		}
	}
	w.WriteHeader(http.StatusOK)
}
```

它**不检查** `configController.HasSynced()`，也不检查端口是否已监听；唯一的探针是 `xdsServer.IsServerReady()`，该方法的实现在 fork 内（Unverified）。从调用顺序看，`/ready` 只有在 `Start` 完成两道门、`CachesSynced()` 之后才可能被访问到，因为 HTTP 监听在那之后才创建。

`/registry/watcherStatus` 的 handler 对 `s.environment.IngressStore` 做类型断言，失败返回 404；成功后再依次判 `ingressConfig == nil`（404）、`RegistryReconciler == nil`（404），最后 `writeJSON`，`config.ToJSON` 失败则 500。但主仓里 `s.environment.IngressStore = ingressConfig` 这一行被注释（`initConfigController`），全仓搜索也没有其它赋值点，因此**按主仓源码，这个 handler 的第一次类型断言就过不了，恒返回 404 `IngressStore not found`**。这与 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 记录的另一个 404 原因（`RegistryReconciler` 懒创建、冷启动时为 nil）是两层问题：前者是 `IngressStore` 从未赋值，后者是即使取到 `IngressConfig`，未发生过 McpBridge 事件时 `RegistryReconciler` 仍为 nil。想在这个版本靠该端点排障并不可靠；fork 内的 `DiscoveryServer` 构造是否回填 `IngressStore` 未核实，列入 Unverified。

## 停机：谁先停、等多久

`waitForShutDown` 起一个 goroutine 等 `stop`，收到后按"gRPC 优雅停 → xDS 关闭"的顺序收尾：

```go
func (s *Server) waitForShutDown(stop <-chan struct{}) {
	go func() {
		<-stop

		stopped := make(chan struct{})
		go func() {
			// Some grpcServer implementations do not support GracefulStop. Unfortunately, this is not
			// exposed; they just panic. To avoid this, we will recover and do a standard Stop when its not
			// support.
			defer func() {
				if r := recover(); r != nil {
					s.grpcServer.Stop()
					close(stopped)
				}
			}()
			s.grpcServer.GracefulStop()
			close(stopped)
		}()

		timer := time.NewTimer(time.Second * 2)
		select {
		case <-timer.C:
			s.grpcServer.Stop()
		case <-stopped:
			timer.Stop()
		}

		s.xdsServer.Shutdown()
	}()
}
```

四个要点：

1. **先断新连接再排空**：`GracefulStop` 停止接收新 RPC 并等待在途 RPC 结束；若它 panic（注释说部分 `grpcServer` 实现不支持），`recover` 后直接 `Stop()`。
2. **最多等 2 秒**：计时器到点就 `Stop()` 强停，不无限等长连接排空。
3. **xDS 最后关**：无论优雅停还是强停，之后都调 `s.xdsServer.Shutdown()`。
4. **HTTP server 与 cert server 不在此处显式 Shutdown**：`httpServer` 没有 `Shutdown`/`Close` 调用；`certServer` 通过 `Run(stop)` 拿到 `stop` 自行收尾。进程最终以 `WaitUntilCompletion()`（即 `s.server.Wait()`）结束，组件收到 `stop` 后退出，随后 `serve` 返回、`main` 正常结束。三个组件里 `xds-server` 在 `DiscoveryServer.Start(stop)` 返回后结束；`config-controller` 与 `kube-client` 的 Goroutine 不由 `Wait` 严格追踪（`RunComponent` 的实现决定），属于 fork 内部行为。

排障时的对应关系：

| 现象 | 先看 |
| :-- | :-- |
| 启动即退出，stderr 有 `fail to create higress server: ...` | 7 个 init 函数的返回值：kubeconfig、xDS、HTTP、聚合 cache、认证器、cert 初始化哪个失败 |
| 启动即退出，stderr 有 `fail to start higress server: failed to sync cache` | 第一道门 informer 未同步，或第二道门 push context 未提交完；查 K8s API 连通性与 `Waiting for caches to be synced` 之后的日志 |
| 日志停在 `Waiting for caches to be synced` 很久但没退出 | `--watchNamespace`、IngressClass/GatewayClass 过滤导致 informer 等不到期望的对象；或 K8s API 限速（QPS 80 / Burst 160）过低 |
| 进程在跑但 `:15051` / `:8888` 不通 | `Start` 是否已经越过两道门；`net.Listen` 失败只记日志，检查端口占用与 Pod `containerPort` |
| 日志出现 `CRD VERSION WARNINGS` | 不是致命错误，进程会继续；按横幅提示 apply 对应版本 CRD，见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) |
| `:8888/ready` 返回 503 | 唯一探针 `xds` 返回 false，即 `IsServerReady()` 为假；继续查 xDS push context 与 discovery 状态 |
| `:8888/registry/watcherStatus` 恒 404 | 主仓中 `IngressStore` 未赋值导致 `IngressStore not found`；其次才是 `RegistryReconciler` 未懒创建 |
| 停 Pod 很慢或卡在 2 秒 | gRPC 在途 RPC 未结束，2 秒后强停；若仍卡，看 `xdsServer.Shutdown()` 与组件 `Wait` 的实现（fork） |
| `--enableAutomaticHttps=false` 却看到 cert 初始化日志 | 正常：cert server 总被创建并 `InitDefaultConfig()`，只是不 `InitServer()` 也不监听 `:8889` |

## Unverified

- `server.Instance` 的 `RunComponent` / `Start` / `Wait` 实现位于 fork（`istio.io/istio/pkg/server` 或同类包），本仓 `istio/` 子模块为空：三个组件的实际启动顺序（是否按登记顺序串行、是否并发）、`RunComponent` 的返回错误如何被处理、`Wait` 等哪些 goroutine，均未核对。
- `cmd.WaitSignal(stop)` 的完整实现来自 fork；只能确认它接收 `stop` 并在信号到达时关闭该 channel，具体监听哪些信号、是否带二次信号强杀未核对。
- `xdsServer.IsServerReady()`、`xdsServer.CachesSynced()`、`xdsServer.Shutdown()`、`InboundUpdates` / `CommittedUpdates` 的递增时机与 `Shutdown` 是否等待所有推送 goroutine，属于 `pilot/pkg/xds` 的 fork 实现，未核对；本页只依据主仓调用点说明外部时序。
- `features.XDSAuth`、`features.DebugAuth`、`features.EnableDebugOnHTTP`、`features.EnableGatewayAPI` 的默认值与门控细节来自 pilot fork，未在本仓核实；`NewDiscoveryServer` 是否在内部回填 `environment.IngressStore` 也未核实（若回填，`/registry/watcherStatus` 的行为会与本页按主仓源码的判断不同）。
- `cert.NewServer` 与 `InitDefaultConfig()` 是否会访问 K8s API、是否启动 informer 或后台任务，以及 `EnableAutomaticHttps=false` 时这些后台任务是否影响进程退出，未在 `pkg/cert` 内展开核对。
- `s.xdsServer.AddDebugHandlers(s.httpMux, nil, true, nil)` 的四个参数语义及各端点完整清单在 fork 内，[Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 的清单来自旧会话对 fork 的离线核实，本页未重新打开 fork 源码。
- `ServerArgs.Debug`、`MeshId`、`RegionId`、`NativeIstio` 在主仓内未检索引擎消费点，不能排除 fork 通过其他方式读取；`RegistryOptions.FileDir` 在主仓只看到注释与测试构造，`serve` 路径不设置它。
- `kubeClient.RunAndWait` 中 `kingressInformer.WaitForCacheSync` 与 `IngressTranslation.HasSynced` 的先后关系，以及 `CheckKIngressCRDExist` 失败（API 不可达被当成 false）时 Knative 路径的降级行为，未做运行时验证。

## Links

- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)
- [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)
- [Observability](/docs/CS/Framework/Higress/Observability.md)
- [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md)
- [Source Map](/docs/CS/Framework/Higress/Source_Map.md)

## References

- <higress-2.2.5>：`cmd/higress/main.go`、`pkg/cmd/root.go`、`pkg/cmd/server.go`、`pkg/cmd/version/version.go`、`pkg/cmd/options/global.go`
- <higress-2.2.5>：`pkg/bootstrap/server.go`、`pkg/bootstrap/server_test.go`
- <higress-2.2.5>：`pkg/kube/client.go`、`pkg/kube/crd_version.go`
- <higress-2.2.5>：`pkg/config/envs.go`、`pkg/config/constants/constants.go`
- <higress-2.2.5>：`pkg/ingress/translation/translation.go`、`pkg/ingress/config/ingress_config.go`、`pkg/ingress/config/kingress_config.go`
- <higress-2.2.5>：`api/kubernetes/customresourcedefinitions.gen.yaml`（嵌入的 CRD 契约）
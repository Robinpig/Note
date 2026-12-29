## Introduction

这一页讲控制面的**事件入口与状态出口**：Kubernetes 事件怎样进入各控制器、哪些事件会被过滤掉、出错后谁会重试，以及 Ingress / Knative Ingress 的 `status` 是怎样在另一条 goroutine 里被写回去的。

边界先说清楚：

- 配置被拉到之后如何翻译成 Istio 资源，归 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)；
- Secret 的模板替换与凭据 URI，归 [Secret](/docs/CS/Framework/Higress/Secret.md)；
- Gateway API 的状态对象与条件计算，归 [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)；
- 进程何时启动这些控制器、何时等它们同步，归 [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)。

基准是 Higress 主仓 v2.2.5（tag `v2.2.5`，commit `4deae1dd`）。本页只把主仓里能看到的调用与分支写成结论；事件队列 `controllers.Queue` 的内部实现来自 fork，凡涉及它的退避、重放细节一律列入 Unverified。

先给五条最影响行为的结论：

1. **事件只负责“弄脏”，不直接产出配置**。Ingress 控制器收到事件后，向已注册的 `VirtualService` / `Gateway` / `DestinationRule` / `EnvoyFilter` handler 发出携带 `AlwaysPushLabel: true` 的合成事件；真正的资源是 xDS 反向 pull 时 `List()` 全量重算出来的。
2. **Ingress 的去重口径是 Annotations / Labels / Spec 三项**。只改 `status` 的更新在 `shouldProcessIngressUpdate` 被丢弃；informer 的 `resyncInterval = 0`，没有周期性全量重放兜底。
3. **`CommonController` 的 `AddEventHandler` 是覆盖，不是追加**。它只有一个 `updateHandler` 和一个 `removeHandler`。`IngressConfig.AddLocalCluster` 对 Secret controller 调了两次，后一次 `HandleSecretChange` 覆盖了先前的 `ReflectSecretChanges`，所以后者在普通 K8s 路径下**根本不会被调用**。
4. **删除事件的语义不统一**。注册了 remove 回调的控制器（Mcpbridge / WasmPlugin / Http2rpc）在处理 NotFound 时会先调 remove，再**继续落到 update**，于是删除后多打一条 “not found” 日志；只注册 add 回调的 Secret 与 ConfigMap 控制器，NotFound 时直接返回，删除不会通知上层。
5. **Ingress 的 `status` 回写是一条独立的 10 秒轮询**，与配置下发、事件队列无关。它从系统命名空间里带 `app=higress-gateway` 标签的 LoadBalancer Service 汇总地址；v1 / v1beta1 在地址列表为空时直接跳过（旧地址不会被清），Knative 则会写空列表并且**每个 tick 都无条件 `UpdateStatus`**。

<div style="text-align: center;">

![控制器事件入口与状态出口](./img/higress-controller-events.svg)

</div>

<p style="text-align: center;">图 1. 控制器的事件入口与状态出口：上半是 ingressv1 / CRD 通用控制器的事件路径（informer → queue → onEvent → 合成事件或回调），下半是两条状态回写路径；右侧虚线框内的队列细节与 Gateway API 状态条件计算属于 fork。</p>

## 控制器全家谱

控制面里跑着不止一个“控制器”。按职责分两族：**配置入口控制器**（Ingress、Knative Ingress、Gateway API）和**通用 CRD 控制器**（Secret、ConfigMap、Mcpbridge、WasmPlugin、Http2rpc）。它们在 `NewController` 里各自建 queue、绑 informer，但重试参数与回调模型并不相同。

| 控制器 | 代码位置 | 队列名 / 上限 | informer | 注册的事件回调 | 状态相关 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `ingressv1`（`networking.k8s.io/v1`） | `pkg/ingress/kube/ingressv1/controller.go` | `ingressv1` / 5 | Ingress、Service、IngressClass | VirtualService、Gateway、DestinationRule、EnvoyFilter | `options.EnableStatus` 时建 `statusSyncer` |
| `ingress`（`v1beta1` 回退） | `pkg/ingress/kube/ingress/controller.go` | `ingress` / 5 | v1beta1 Ingress、Service、可选 IngressClass | 同上 | 同上，写 v1beta1 status |
| `kingress`（Knative） | `pkg/ingress/kube/kingress/controller.go` | `kingress` / 5 | Knative Ingress、Service | VirtualService、Gateway、EnvoyFilter | 同上，写 Knative `PublicLoadBalancer` |
| 通用 CRD 控制器 | `pkg/ingress/kube/controller/model.go` + `{secret,configmap,mcpbridge,wasmplugin,http2rpc}/controller.go` | 各自 typeName / 5 | 各 CRD 或 ConfigMap、Secret | 单个 add/update + 可选 delete 回调 | 不回写 status |
| Gateway API 控制器 | `pkg/ingress/kube/gateway/controller.go` | 不使用 `CommonController`；内部有 fork 的 queue | crdclient store（Gateway API schema） | `onEvent` 直接向 handler 发 VS / Gateway / WasmPlugin 合成事件 | `options.EnableStatus` 时挂 pilot `status.Manager` |

`ingressv1` 与 `ingress` 不会同时创建：`IngressConfig.AddLocalCluster` 用 `common.V1Available(localKubeClient)` 判断集群是否有 `networking.k8s.io/v1`，有则用 `ingressv1.NewController`，否则回退到 v1beta1 的 `ingress.NewController`。`kingress` 只在 `pkg/kube/client.go` 的 `CheckKIngressCRDExist` 命中 `ingresses.networking.internal.knative.dev` 后才存在（`KIngressInformer() != nil`），否则 `NewKIngressConfig` 返回 nil。

Gateway API 侧另有两个队列名出现在源码里，和上面的配置入口不同：

- `gatewayclass` 的 `GatewayClass` 控制器用 `controllers.NewQueue("gateway class", ..., WithMaxAttempts(25))`，重试上限比其它控制器高一个量级；
- Inference Extension 的影子 Service 协调器用 `controllers.NewQueue("inference pool shadow service reconciler", ..., WithMaxAttempts(5))`。

这两处细节见 [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)，本页不展开。

## 入队、消费与重试

Ingress 控制器的构造是这一族的标准模板（`pkg/ingress/kube/ingressv1/controller.go`）：

```go
	c.queue = controllers.NewQueue("ingressv1",
		controllers.WithReconciler(c.onEvent),
		controllers.WithMaxAttempts(5))
	_, _ = c.ingressInformer.Informer.AddEventHandler(controllers.ObjectHandler(c.queue.AddObject))
```

要点：

- **只有 Ingress informer 绑定了事件处理器**。`serviceInformer` 与 `classInformer` 在本控制器里只提供 lister 和启动时的同步条件，它们的增删改**不会**入队；Service 地址变化能影响 `status`，是因为状态同步器每 10 秒重新 list 一次，而不是因为 Service 事件触发了 `onEvent`。
- key 由 `ObjectHandler(c.queue.AddObject)` 决定，是标准的 `namespace/name`，控制器没有自定义拼接；通用 CRD 控制器的 key 在 `onEvent` 里再补 `ClusterId`，拼成 `util.ClusterNamespacedName`。
- `WithMaxAttempts(5)` 是主仓里唯一能看到的失败上限参数；没有传自定义 rate limiter。**5 次是尝试次数上限，不是 5 秒**。队列由 fork 的 `istio.io/istio/pkg/kube/controllers` 实现，主仓没有 `pkg/kube/controllers` 目录，重试间隔、`AddObject` 的合并窗口、达到上限后是否丢弃，都在 fork 内部（Unverified）。
- informer 的 `resyncInterval = 0`（`pkg/kube/client.go`），意味着即使没有任何变更，也不会有周期性 `update` 事件把对象重新塞回队列。

队列真正运行前还有同步门。`ingressv1` / `ingress` 的 `Run` 是：

```go
func (c *controller) Run(stop <-chan struct{}) {
	if c.statusSyncer != nil {
		go c.statusSyncer.run(stop)
	}
	go c.secretController.Run(stop)

	defer utilruntime.HandleCrash()

	if !cache.WaitForCacheSync(stop, c.informerSynced) {
		IngressLog.Errorf("Failed to sync ingress controller cache for cluster %s", c.options.ClusterId)
		return
	}

	c.queue.Run(stop)
}
```

`informerSynced()` 要求 Ingress、Service、IngressClass 三个 informer 全部同步；`HasSynced()` 则返回 `c.queue.HasSynced() && c.secretController.HasSynced()`。也就是说状态同步器等的是 **队列 + Secret 控制器**的同步，而队列启动前等的是 **三个 informer** 的同步——两个条件不是同一个。

Knative 控制器与它们有一处明显差异：`kingress/controller.go` 的 `Run` 没有先 `cache.WaitForCacheSync`，直接 `c.queue.Run(stop)`；`HasSynced()` 也只检查 Knative Ingress informer、Service informer、Secret controller，不含队列。这个差异是否影响启动顺序取决于 fork 中 `queue.Run` 是否自带同步等待（Unverified）。

### 哪些错误会重试

主仓里只有 `onEvent` 返回 `error` 时队列才知道失败；所有 handler 都是 `func(prev, curr config.Config, event model.Event)`，没有返回值，所以**合成事件广播永远不会失败**，自然也不会重试。

| 控制器 | 返回 error、可能触发重试的情形 | 不返回 error 的情形 |
| :-- | :-- | :-- |
| `ingressv1` / `ingress` | `ingressLister.Get` 遇到非 NotFound 错误；`shouldProcessIngressUpdate` 内部 `classLister.Get` 非 NotFound 错误 | 对象被 class / namespace 过滤（返回 nil）；`shouldProcessIngressUpdate` 判定无变化（返回 nil）；handler 内部任何失败 |
| `kingress` | `ingressLister.Get` 非 NotFound 错误；`shouldProcessIngressUpdate` 错误 | 过滤、无变化、handler 失败 |
| `CommonController` | `getFunc == nil`；`getFunc(c.lister, ...)` 返回非 NotFound 错误 | 对象不存在且 `removeHandler == nil`（直接返回 nil）；remove / update 回调本身无返回值 |
| Gateway API `onEvent` | 无返回值，不产生重试 | 所有事件都只置 `resourceUpToDate = false` 并广播 |

一个容易误读的点：`ingressv1.onEvent` 在对象已经被删除（`IsNotFound`）时，会从内部 map `c.ingresses` 取出上次处理的副本、删除 map 项，然后继续向 handler 广播 `EventDelete`——**删除不需要 lister 里还能读到对象**。如果该对象之前没被处理过，`ing == nil` 直接返回。

## Ingress 的过滤与差分

### 1. 谁归这个控制器管

`shouldProcessIngress` 分两步：先判 IngressClass，再判命名空间。IngressClass 判定在 `shouldProcessIngressWithClass` 里按**固定优先级**取三个来源，而不是合并判断：

| 优先级 | 来源 | `options.IngressClass == ""` | `== "higress"`（默认值） | 其它值 |
| :-- | :-- | :-- | :-- | :-- |
| 1 | 注解 `kubernetes.io/ingress.class` 存在 | 全部接受 | 注解值为空或等于 `higress` 才接受 | 注解值必须精确相等 |
| 2 | 否则，`spec.ingressClassName` 能查到 `IngressClass` 对象 | 全部接受 | 对象名等于 `higress` 才接受 | 对象名精确相等 |
| 3 | 否则，看 `spec.ingressClassName` 字段本身 | 全部接受 | 为 nil、空串或 `higress` 才接受 | 必须非 nil 且精确相等 |

这里有个反直觉之处：默认值 `higress` 在**注解来源**与**字段来源**两条分支里都接受“没有写 class”的 Ingress（字段为 nil 或空串），但在**查到 IngressClass 对象**的分支里不做这个宽容处理，必须对象名就是 `higress`。也就是说集群里存在一个名字不同的 `IngressClass` 对象时，`spec.ingressClassName` 指向它就不会被默认控制器接管。

命名空间过滤是独立的一步：`options.WatchNamespace` 为空则全部接受，否则要求 `options.WatchNamespace == ingress.Namespace`。虽然 informer 本身已经按 `WatchNamespace` 过滤过，这里仍会再判一次，因为 `List()` 和状态回写会重新执行同一套判断。注意这个开关并不是统一入口边界：Gateway API 控制器、`higress-config` 控制器和 statusSyncer 都不受它影响，逐项覆盖表见 [Resource Scope](/docs/CS/Framework/Higress/Resource_Scope.md)。

### 2. 更新差分：只看 Annotations / Labels / Spec

`shouldProcessIngressUpdate` 先把当前对象写进 `c.ingresses[namespace/name]`，然后与上一次保存的对象比较：

```go
		// We only care about annotations, labels and spec.
		if exist {
			if !reflect.DeepEqual(preConfig.Annotations, ing.Annotations) {
				IngressLog.Debugf("Annotations of ingress %s changed, should process.", namespacedName)
				return true, nil
			}
			if !reflect.DeepEqual(preConfig.Labels, ing.Labels) {
				IngressLog.Debugf("Labels of ingress %s changed, should process.", namespacedName)
				return true, nil
			}
			if !reflect.DeepEqual(preConfig.Spec, ing.Spec) {
				IngressLog.Debugf("Spec of ingress %s changed, should process.", namespacedName)
				return true, nil
			}

			return false, nil
		}
```

由此推出四个行为：

- 只改 `status`、`finalizers`、`metadata.resourceVersion` 等字段的更新会被丢弃，不会广播事件；
- 第一次见到的 Ingress 一定返回 true；
- 如果 Ingress 不再满足 class / namespace 条件，代码会把 map 项删掉，并返回“之前是否处理过”；之前处理过就返回 true，让上层广播一次删除语义的事件；
- 因为 `c.ingresses` 保存的是 `*ingress.Ingress` 指针，而 informer 缓存对象在列表更新时可能被替换，这里比较的是上次存下的旧对象，不额外 DeepCopy；它只在控制器自己的 goroutine 里读写，并配有 `c.mutex`。

### 3. 广播的是“元数据事件”，不是资源内容

`onEvent` 通过差分后，按固定模板构造四个合成元数据，分别广播给已注册的 handler：

```go
	drmetadata := config.Meta{
		Name:             ing.Name + "-" + "destinationrule",
		Namespace:        ing.Namespace,
		GroupVersionKind: gvk.DestinationRule,
		// Set this label so that we do not compare configs and just push.
		Labels: map[string]string{constants.AlwaysPushLabel: "true"},
	}
```

VirtualService、EnvoyFilter、Gateway 的构造完全同构（`<name>-virtualservice`、`<name>-envoyfilter`、`<name>-gateway`），然后依次调用对应 handler 切片；`prev` 与 `curr` 传的是同一个合成对象，`event` 是 `EventUpdate` 或 `EventDelete`。这意味着：

- handler / xDS 侧看到的是“这个名字的某类资源需要重新计算”，而不是 Ingress 的真实 Spec；
- 真正的内容仍由 `List()` 在 pull 时从 informer store 重新读取、`shouldProcessIngress` 重新过滤、`DeepCopy` 后产出；
- `List()` 末尾会调 `common.RecordIngressNumber(clusterId, len(out))` 记录有效 Ingress 数，被过滤掉的 Ingress 不计数。

## CommonController 的四个不显眼语义

Secret、ConfigMap、Mcpbridge、WasmPlugin、Http2rpc 都复用 `pkg/ingress/kube/controller/model.go` 的泛型 `CommonController`。它很短，但藏着几个会直接改变行为的细节。

```go
type CommonController[lister any] struct {
	...
	updateHandler func(util.ClusterNamespacedName)
	removeHandler func(util.ClusterNamespacedName)
	...
}

func (c *CommonController[lister]) AddEventHandler(addOrUpdate func(util.ClusterNamespacedName), delete ...func(util.ClusterNamespacedName)) {
	c.updateHandler = addOrUpdate
	if len(delete) > 0 {
		c.removeHandler = delete[0]
	}
}

func (c *CommonController[lister]) onEvent(namespacedName types.NamespacedName) error {
	...
	_, err := c.getFunc(c.lister, namespacedName)
	if err != nil {
		if kerrors.IsNotFound(err) {
			if c.removeHandler == nil {
				return nil
			}
			c.removeHandler(obj)
		} else {
			return err
		}
	}

	c.updateHandler(obj)
	return nil
}
```

### 1. 多次 `AddEventHandler` 只有最后一次生效

`AddEventHandler` 没有“切片”或“列表”，两次调用意味着后者的函数指针替换前者。`IngressConfig.AddLocalCluster` 对同一个 Secret controller 调了两次：

```go
	secretController.AddEventHandler(m.ReflectSecretChanges)
	secretController.AddEventHandler(m.secretConfigMgr.HandleSecretChange)
```

结果 `secretController.updateHandler` 最终是 `HandleSecretChange`，`ReflectSecretChanges` 在普通 K8s 路径下**从未被调用过**。这比 [Secret](/docs/CS/Framework/Higress/Secret.md) 之前记录的“`ReflectSecretChanges` 因为 `watchedSecretSet` 恒空而空转”更早一层：它连执行机会都没有。standalone 的 `KIngressConfig.AddLocalCluster` 只调了一次 `ReflectSecretChanges`，所以那里会真正执行，但仍因 `watchedSecretSet` 恒空而不推送。

### 2. NotFound 且注册了 remove 回调时，会继续调用 update 回调

看 `onEvent` 的缩进：NotFound 分支里调完 `c.removeHandler(obj)` 之后**没有 return**，流程会继续落到 `c.updateHandler(obj)`。主仓里注册了 delete 回调的只有三处：

- `mcpbridgeController.AddEventHandler(config.AddOrUpdateMcpBridge, config.DeleteMcpBridge)`
- `wasmPluginController.AddEventHandler(config.AddOrUpdateWasmPlugin, config.DeleteWasmPlugin)`
- `http2rpcController.AddEventHandler(config.AddOrUpdateHttp2Rpc, config.DeleteHttp2Rpc)`

于是删除 Mcpbridge 时，`DeleteMcpBridge` 先把 `RegistryReconciler` 置 nil，紧接着 `AddOrUpdateMcpBridge` 去 lister 里取对象失败，打一条 `Mcpbridge is not found, namespace:..., name:...` 的错误日志再返回。WasmPlugin 与 Http2Rpc 同理：清理先发生，随后的 update 分支因为对象已不在 lister 中而打 “not found”。这不是双重副作用，但会在删除时稳定产生一条误导性的 error 日志。

### 3. 没注册 remove 回调时，删除事件被静默吞掉

`removeHandler == nil` 时 NotFound 分支直接 `return nil`，不会落到 updateHandler。受此影响的两处：

- **Secret controller**：两次 `AddEventHandler` 都没传 delete 回调（第一次传的 `ReflectSecretChanges` 也被覆盖了），所以删除 Secret 不会调用 `HandleSecretChange`，`SecretConfigMgr` 不会因删除触发 Full push。依赖某个模板 Secret 的配置要等下一次 Ingress 或配置变更重新 `List` 时才可能暴露 `secret ... not found`。
- **ConfigMap controller**：`configmapMgr.HigressConfigController.AddEventHandler(configmapMgr.AddOrUpdateHigressConfig)` 只有 add/update，没有 delete。删除 `higress-config` 时不会调用 `AddOrUpdateHigressConfig`，`ConfigmapMgr.higressConfig` 这个 `atomic.Value` 里保留的还是删除前最后一次成功解析的配置（构造时写过一次默认值，之后只由 add/update 覆盖）。

### 4. `HasSynced` 与 `Run` 的口径不同

`CommonController.Run` 会先 `cache.WaitForCacheSync(stop, c.informer.HasSynced)`，失败就 return，然后才 `c.queue.Run(stop)`；而 `HasSynced()` 只返回 `c.queue.HasSynced()`，并不直接看 informer。上层（例如 `IngressConfig.HasSynced`）通过这些通用控制器的 `HasSynced` 来判断同步，因此判断标准实际落在 fork 的 queue 上（Unverified）。

## Status 回写：Ingress、Knative 与 Gateway API 三条路

`options.EnableStatus` 来自 `--enableStatus`（Helm `global.enableStatus`，默认 true）。它同时控制三类状态写入：Ingress / Knative Ingress 的 `statusSyncer`，以及 Gateway API 的 `status.Manager`。三者实现完全不同。

### 1. Ingress v1 / v1beta1：10 秒 ticker + DeepEqual

`statusSyncer` 在 `NewController` 里按开关创建，`Run` 一开始就 `go c.statusSyncer.run(stop)`。它自己的循环先等 `controller.HasSynced`，然后每 `common.DefaultStatusUpdateInterval`（`pkg/ingress/kube/common/model.go` 的 `10 * time.Second`）执行一次 `runUpdateStatus`：

```go
func (s *statusSyncer) runUpdateStatus() error {
	svcList, err := s.serviceLister.Services(s.watchedNamespace).List(common.SvcLabelSelector)
	if err != nil {
		return err
	}

	lbStatusList := common.GetLbStatusListV1(svcList)
	if len(lbStatusList) == 0 {
		return nil
	}

	return s.updateStatus(lbStatusList)
}
```

拆开看每一步：

1. **地址来源是网关 Service，不是 Ingress 本身**。`watchedNamespace` 传的是 `options.SystemNamespace`（来自 `POD_NAMESPACE`，默认 `higress-system`），选择器是 `common.SvcLabelSelector`，即 `app=higress-gateway`。无论 Ingress 属于哪个命名空间、哪个 host，都写同一组地址。
2. **只收 LoadBalancer Service**。`getSvcIpList` 过滤 `svc.Spec.Type == ServiceTypeLoadBalancer`，并检查 `strings.HasPrefix(svc.Name, clusterPrefix)`。`clusterPrefix` 是包级变量，**生产代码里没有任何赋值点**，只有 `tool_test.go` 会设置它；默认空串时 `HasPrefix(name, "")` 对所有名字成立，所以实际过滤条件只剩“LoadBalancer 类型”。
3. **地址提取不去重**。`getLoadBalancerIp` 对每个 `status.loadBalancer.ingress` 条目，IP 非空就收 IP，Hostname 非空则先 `strings.TrimSuffix(hostname, ".multiplenic")`，若变成合法 IP 就按 IP 收，否则收原始 hostname；同一 Service 的多个条目、多个 Service 之间的重复地址都不会去重，最后只做一次按地址字符串排序。
4. **空列表不清旧值**。v1 / v1beta1 的 `runUpdateStatus` 在 `len(lbStatusList) == 0` 时直接 `return nil`：当网关 Service 被删除、改成 ClusterIP 或暂时没有 LB 地址时，Ingress 上已有的旧 IP **不会被清空**。
5. **逐个 Ingress 比较**。`updateStatus` 用 `ingressLister.List(labels.Everything())` 取当前缓存中的全部 Ingress，再逐个跑 `shouldProcessIngress` 做 class / namespace 过滤；对命中的对象先把当前 `status.loadBalancer.ingress` 原地排序，再与目标地址 `reflect.DeepEqual`，一致就跳过，不一致就赋值并调 `NetworkingV1().Ingresses(ns).UpdateStatus(...)`。
6. **出错的处理很轻**。`UpdateStatus` 失败只打一条 Warn，继续下一个 Ingress，不返回错误、不进任何重试队列；下一个 10 秒 tick 会再试——但见下一条。
7. **直接改 lister 对象**。代码没有对 lister 返回的 `*Ingress` 做 `DeepCopy`：`curIPs := ingress.Status.LoadBalancer.Ingress` 排序后，`ingress.Status.LoadBalancer.Ingress = status` 直接写在缓存对象上。成功路径下这能让本地缓存立刻与新值一致；失败路径下缓存也已被改成目标值，下一轮比较可能因 DeepEqual 而跳过更新（这一失败场景未做运行时验证，见 Unverified）。

### 2. Knative Ingress：每次 tick 都写

`pkg/ingress/kube/kingress/status.go` 与 Ingress 版共享同样的 10 秒周期与 Service 选择逻辑，差异集中在 `updateStatus`：

- `GetLbStatusList`（core v1 版）返回空列表时**不提前返回**；空地址也会进入更新循环。
- 对每个命中的 Knative Ingress，先 `MarkNetworkConfigured()`，再把 `corev1.LoadBalancerIngress` 映射成 `LoadBalancerIngressStatus`（`IP` 保留、`Hostname` 写到 `Domain`）。
- 只有 `PublicLoadBalancer` 为 nil、长度不同或 `DeepEqual` 不等时，才更新 `ObservedGeneration = ingress.Generation` 并 `MarkLoadBalancerReady(KIngressStatus, KIngressStatus)`（public 与 private 传同一份）。
- **无论地址是否变化，循环末尾都无条件 `UpdateStatus`**；所以只要 `EnableStatus` 为真，每个被接管的 Knative Ingress 每 10 秒都会产生一次 API 写请求，与其 status 是否变化无关。这与 Ingress v1 的“先比较、相同就 skip”不同，[Knative](/docs/CS/Framework/Higress/Knative.md) 也记录了同一现象。

另外，Knative 控制器在 `Run` 里没有像 Ingress 那样先 `WaitForCacheSync`，`statusSyncer.run` 只等 `controller.HasSynced()`（不含队列）；是否会出现状态同步器先于 Knative 队列消费成功后的第一次模式，取决于 fork 队列的同步语义。

### 3. Gateway API：交给 pilot 的 status.Manager

Gateway API 的 `gatewayController` 不写 `statusSyncer`：

```go
	var statusManager *status.Manager = nil
	if options.EnableStatus {
		statusManager = status.NewManager(store)
		istioController.SetStatusWrite(true, statusManager)
	} else {
		IngressLog.Infof("Disable status update for cluster %s", clusterId)
	}
```

- `status.NewManager(store)` 建在 `gatewayController` 自己的 crdclient store 上；
- `SetStatusWrite(true, statusManager)` 在 `pkg/ingress/kube/gateway/istio/controller.go` 里还要再过一道 fork 的 `features.EnableGatewayAPIStatus`：为真才 `statusManager.CreateGenericController(...)` 并把队列挂到 `c.status`，否则 `UnsetQueue()`；
- `Run` 里 `g.statusManager.Start(stop)` 启动状态管理；实际状态对象、条件与 `FinalGatewayStatusCollection` 全在 fork 侧，[Gateway API](/docs/CS/Framework/Higress/Gateway_API.md) 的 Status 一节已列出对象清单与 Helm 侧只让 `higress-core` 写状态的环境变量；
- 这一族的 `UpdateStatus` 在主仓里是 `errUnsupportedOp`（`gatewayController` 转发、`istiogateway.Controller` 直接返回），也就是说**主仓的配置 store 接口不承担状态写**，状态写入旁路到 `status.Manager`。

## 排障对照表

| 现象 | 先核对 |
| :-- | :-- |
| 只改了 Ingress 的 status，控制器没反应 | 正常：`shouldProcessIngressUpdate` 只比较 Annotations / Labels / Spec |
| 改了 Service 的 endpoint / 端口，Ingress 没重新入队 | Service informer 在本控制器里没有绑定事件处理器；Service 变化不会让 Ingress 入队。`status` 能反映 Service 地址变化，是因为状态同步器每 10 秒重新 list 一次，不是 Service 事件触发的 |
| Ingress 明明配了，控制器说 no need process | 按上表核对 IngressClass 来源优先级：注解 > IngressClass 对象 > `spec.ingressClassName` 字段；默认 `higress` 在“对象存在”分支不容忍别的名字 |
| `kubectl get ingress` 的 ADDRESS 一直是旧 IP / 不更新 | `EnableStatus` 是否为真；系统命名空间里是否有 `app=higress-gateway` 的 LoadBalancer Service；Service 列表为空时 v1/v1beta1 不会清旧值；Ingress 的 class / namespace 是否被 `shouldProcessIngress` 过滤 |
| 多个网关 Service 时 Ingress 的 ADDRESS 有重复项 | 地址收集不做去重，只按地址字符串排序；检查是否挂了多个带 `app=higress-gateway` 的 LoadBalancer Service |
| Ingress status 更新报错后很久没恢复 | 每次 tick 重新比较，但代码直接改了 lister 对象；确认缓存是否已经被重新 list 覆盖（见 Unverified） |
| Knative Ingress 每 10 秒都有一次 status 更新 | 源码如此：`updateStatus` 末尾无条件 `UpdateStatus`，不比较也会写 |
| 删除 `higress-config` 后配置仍是旧的 | ConfigMap controller 只注册 add/update 回调，删除在 `CommonController` 里被直接忽略，`ConfigmapMgr` 保留最后一份解析结果 |
| 删除 Secret 后没有触发 xDS 推送 | Secret controller 没有 remove 回调；并且 `ReflectSecretChanges` 已被第二次 `AddEventHandler` 覆盖，普通集群只剩 `HandleSecretChange` 处理 add/update |
| 删除 Mcpbridge 时日志出现 `Mcpbridge is not found` | 正常现象：NotFound 先调用 `DeleteMcpBridge`，随后仍落入 `AddOrUpdateMcpBridge`，lister 已取不到对象 |
| 修改 Secret 后推送没来 | 看 Secret 是否在 `SecretConfigMgr.watchedSecrets`；只有被模板实际引用过的 `namespace/name` 才会命中 |
| 看 Gateway API 的 status 是否由本控制器写 | `options.EnableStatus` 与 fork 的 `EnableGatewayAPIStatus` 两者都为真才会挂 status queue；细节见 [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md) |

## Unverified

- `controllers.NewQueue` / `controllers.ObjectHandler` / `WithMaxAttempts(5)` 的队列实现位于 fork 的 `istio.io/istio/pkg/kube/controllers`，本机 `istio/` 子模块为空：重试退避曲线、`AddObject` 的去重/合并语义、“超过 5 次尝试后是丢弃还是无限重排”、`queue.HasSynced()` 的准确含义，均未核对。
- `GatewayClass` 控制器 25 次重试与影子 Service 协调器的行为属于 `pkg/ingress/kube/gateway/istio/` 内部逻辑，本页只记录主仓里 `NewQueue` 的字面参数，未追踪它们的 `Reconciler`。
- `statusSyncer.updateStatus` 直接修改 lister 返回对象，若 `UpdateStatus` API 调用失败，下一轮是否会因为本地缓存已被改成目标值而跳过重试，未做运行时验证；client-go 缓存对象是否在 informer 重连 / relist 后被覆盖也取决于其内部实现。
- `List()` 与状态同步器并发访问 informer 缓存时的可见性、`ing.DeepCopy()` 与 `c.ingresses` map 中旧指针的生命周期，只按代码阅读判断，未做竞态测试或 `-race` 运行。
- `CommonController.Run` 里 `cache.WaitForCacheSync` 失败后直接 return，队列从未运行；此时 `HasSynced()` 返回什么、上层是否会一直卡在等待，取决于 fork 的 queue 实现。
- `ConfigmapMgr` 在 `higress-config` 被删除后保留旧配置这一行为，是否与 Helm 升级 / 回滚流程冲突、是否有其它组件（例如 console）重新创建该 ConfigMap，未核对。
- `knative` 路径下 `statusSyncer` 与 `queue.Run` 的先后顺序、空地址写入后 `MarkLoadBalancerReady` 的完整条件语义，只在主仓 `pkg/ingress/kube/kingress/status.go` 内按代码判断，未对照 Knative API 实现验证。
- Gateway API 状态写入的实际条件与对象更新全部在 `pilot/pkg/status` 与 `pkg/ingress/kube/gateway/istio` 的 fork/远侧实现中，本页只确认主仓的 `status.Manager` 装配点与 `SetStatusWrite` 门控，未重新核对 fork。

## Links

- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Secret](/docs/CS/Framework/Higress/Secret.md)
- [Knative](/docs/CS/Framework/Higress/Knative.md)
- [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)
- [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)

## References

- <higress-2.2.5>：`pkg/ingress/kube/ingressv1/controller.go`、`pkg/ingress/kube/ingressv1/status.go`
- <higress-2.2.5>：`pkg/ingress/kube/ingress/controller.go`、`pkg/ingress/kube/ingress/status.go`
- <higress-2.2.5>：`pkg/ingress/kube/kingress/controller.go`、`pkg/ingress/kube/kingress/status.go`
- <higress-2.2.5>：`pkg/ingress/kube/controller/model.go`、`pkg/ingress/kube/{secret,configmap,mcpbridge,wasmplugin,http2rpc}/controller.go`
- <higress-2.2.5>：`pkg/ingress/kube/common/model.go`、`pkg/ingress/kube/common/tool.go`
- <higress-2.2.5>：`pkg/ingress/config/ingress_config.go`、`pkg/ingress/config/kingress_config.go`、`pkg/ingress/kube/gateway/controller.go`、`pkg/ingress/kube/gateway/istio/controller.go`、`pkg/ingress/kube/gateway/istio/gatewayclass.go`
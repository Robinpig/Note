# Kubernetes etcd Storage

## Introduction

Kubernetes 对 [etcd](/docs/CS/Framework/etcd/etcd.md) 的封装是分层的：registry 决定对象的 API 语义，storage 决定并发与一致性，etcd3 store 负责 key、codec、lease 和 transformer，最后才落到 etcd 的 MVCC 上。

本文按 Kubernetes v1.37.2（commit `c50e5395f1ae2d4a2c05f28fdcc38c0916cc1a32`）核对源码；Kubernetes 使用 etcd API/client v3.7.0，服务端行为以 etcd v3.7.4 为基线。

标准 Kubernetes 控制面通常把 etcd 作为默认持久化后端，apiserver 是直接访问 etcd 的控制面组件；scheduler、controller-manager、kubelet 等通常通过 apiserver 的 REST/watch API 交互。由此形成的典型负载是：**按 key 前缀组织、读多写少、大量 List/Watch、写路径依赖 etcd 事务**。

## The Big Picture: One Key-Value Store, Four Layers

```dot
digraph etcd_stack {
  rankdir=LR;
  node [shape=box, style=filled, fillcolor="#eef3fb", color="#5b7bb5", fontname="Helvetica"];
  edge [color="#8a9bb5"];

  subgraph cluster_apiserver {
    label="apiserver 进程内"; fontsize=11;
    rest [label="REST Storage\n(registry: Scheme/GVK 映射)"];
    delegator [label="CacheDelegator\n读分流: 缓存 or 透传\n(仅启用 watch cache 时)", fillcolor="#fdeee8", color="#c8763f"];
    cacher [label="Cacher + watch cache\n(btree + history, 每 group-resource 一个)"];
    store [label="etcd3 store\nkey / codec / lease / transformer"];
  }

  etcd [label="etcd\nMVCC revision = resourceVersion", shape=ellipse, fillcolor="#e8f4ec", color="#5b9b6f"];

  rest -> delegator;
  delegator -> cacher [label="Get/GetList (部分)", style=dashed];
  delegator -> store [label="写全部透传\nGet/GetList (部分)"];
  cacher -> store [label="Reflector: List + Watch"];
  store -> etcd [label="CAS 事务\n(OptimisticPut/Delete)"];
}
```

三条关键流量走向：

- **写**：registry 的存储接口最终把 Create、GuaranteedUpdate、Delete 透传到 etcd3 store，由 etcd 事务完成并发控制。
- **读**：启用 watch cache 时，`CacheDelegator` 按请求语义决定走内存还是 etcd；未启用时，REST Storage 直接使用底层 store。
- **缓存同步**：每个启用的 group-resource 在 apiserver 进程内有一个 `Cacher`，它用 `cache.Reflector` 从底层存储 List/Watch，再把事件扇出给客户端。

## Why This Shape: Two Constraints

1. **apiserver 是无状态多副本**。不同副本之间没有共享的进程内互斥，因此写路径必须把 revision 比较下推到 etcd，用 `OptimisticPut`/`OptimisticDelete` 做 CAS，详见 [apiserver 的乐观提交](/docs/CS/Container/k8s/apiserver.md)。
2. **List/Watch 容易形成读放大**。如果每个客户端都直接读 etcd，客户端数量会直接放大 etcd 压力；watch cache 把同一资源的多个客户端收敛到 apiserver 进程内的少量存储 List/Watch 上。但缓存不是所有资源都默认启用。

## Storage Tiering

- **API 与 registry**：把 REST 资源映射到 Scheme/GVK、strategy 和 `storage.Interface`。
- **存储装饰层**：可以选择裸 store，也可以用 `StorageWithCacher()` 包装出 `Cacher` 与 `CacheDelegator`。
- **etcd3 store**：规范化 key、选择 codec、编码对象、处理 lease、执行 transformer，再调用 Kubernetes 模式 etcd client。
- **etcd**：提供全局单调 revision、MVCC 历史、Watch、Lease 和事务。

对应到数据模型：

- **key**：默认形如 `/registry/pods/default/my-pod`，按资源前缀组织，范围查询天然适合 List。
- **value**：先由资源 store 的 codec 编码，再按需经过 encryption transformer；不能笼统认为所有内建资源都使用 protobuf。
- **resourceVersion**：对象版本来自 etcd key 的修改 revision，List/Watch 的快照版本来自 etcd 的全局 revision，详见 [MVCC](/docs/CS/Framework/etcd/MVCC.md)。

## StorageFactory: Per-Resource Store Assembly

`DefaultStorageFactory` 在 apiserver 初始化阶段为每个 GroupResource 决定存储版本、codec、prefix 和 etcd 位置，并产出 `storagebackend.ConfigForResource`。

### Construction Entry

构建入口位于 `pkg/kubeapiserver/default_storage_factory_builder.go`。下面这段连续源码设置了 serializer、默认资源编码和少量存储版本 override：

```go
	return &StorageFactoryConfig{
		Serializer:                legacyscheme.Codecs,
		DefaultResourceEncoding:   serverstorage.NewDefaultResourceEncodingConfigForEffectiveVersion(legacyscheme.Scheme, effectiveVersion),
		ResourceEncodingOverrides: resources,
	}
```

`Complete(etcdOptions)` 把 etcd 连接配置和默认 storage media type 填入工厂配置；随后 `New()` 合并编码 override、创建 `DefaultStorageFactory`，并注册历史共储资源和特殊 prefix：

```go
func (c *completedStorageFactoryConfig) New() (*serverstorage.DefaultStorageFactory, error) {
	resourceEncodingConfig := resourceconfig.MergeResourceEncodingConfigs(c.DefaultResourceEncoding, c.ResourceEncodingOverrides)
	storageFactory := serverstorage.NewDefaultStorageFactory(
		c.StorageConfig,
		c.DefaultStorageMediaType,
		c.Serializer,
		resourceEncodingConfig,
		c.APIResourceConfig,
		SpecialDefaultResourcePrefixes)

	storageFactory.AddCohabitatingResources(networking.Resource("networkpolicies"), extensions.Resource("networkpolicies"))
	storageFactory.AddCohabitatingResources(apps.Resource("deployments"), extensions.Resource("deployments"))
	storageFactory.AddCohabitatingResources(apps.Resource("daemonsets"), extensions.Resource("daemonsets"))
	storageFactory.AddCohabitatingResources(apps.Resource("replicasets"), extensions.Resource("replicasets"))
	storageFactory.AddCohabitatingResources(api.Resource("events"), events.Resource("events"))
	storageFactory.AddCohabitatingResources(api.Resource("replicationcontrollers"), extensions.Resource("replicationcontrollers")) // to make scale subresources equivalent
	storageFactory.AddCohabitatingResources(policy.Resource("podsecuritypolicies"), extensions.Resource("podsecuritypolicies"))
	storageFactory.AddCohabitatingResources(networking.Resource("ingresses"), extensions.Resource("ingresses"))

	for _, override := range c.EtcdServersOverrides {
		tokens := strings.Split(override, "#")
		apiresource := strings.Split(tokens[0], "/")

		group := apiresource[0]
		resource := apiresource[1]
		groupResource := schema.GroupResource{Group: group, Resource: resource}

		servers := strings.Split(tokens[1], ";")
		storageFactory.SetEtcdLocation(groupResource, servers)
	}
	return storageFactory, nil
}
```

`GetRESTOptions` 再调用 `StorageFactory.NewConfig(resource, example)` 和 `ResourcePrefix(resource)`，把全局配置 specialize 成单个资源的 `ConfigForResource`。

### Cohabitating Resources

`AddCohabitatingResources` 保留的是一组**历史存储兼容映射**，例如 apps 与 extensions 的 Deployment、DaemonSet、ReplicaSet。它用于让相关 GroupResource 查找同一存储配置，并不意味着已被移除的 extensions API 版本在当前集群中仍被 serve。

### Special Resource Prefixes

内置特殊映射位于同一个 builder 文件：

```go
var SpecialDefaultResourcePrefixes = map[schema.GroupResource]string{
	{Group: "", Resource: "replicationcontrollers"}:     "controllers",
	{Group: "", Resource: "endpoints"}:                  "services/endpoints",
	{Group: "", Resource: "nodes"}:                      "minions",
	{Group: "", Resource: "services"}:                   "services/specs",
	{Group: "extensions", Resource: "ingresses"}:        "ingress",
	{Group: "networking.k8s.io", Resource: "ingresses"}: "ingress",
}
```

所以 `nodes` 的历史 key 前缀是 `minions`，`services` 是 `services/specs`，`endpoints` 是 `services/endpoints`，`replicationcontrollers` 是 `controllers`。这些名字是兼容历史布局的 override，不是资源 API 名称。

## etcd3 Store: From Object to Transaction

`DefaultStorageFactory` 产出的 `ConfigForResource` 最终被 `newETCD3Storage` 消费，构造真正的 `etcd3.store`。这层封装是 Kubernetes 到 etcd 的最后一跳，但它**不负责创建 `CacheDelegator`**。

### Store Assembly

`staging/src/k8s.io/apiserver/pkg/storage/storagebackend/factory/etcd3.go` 的末尾先创建裸 store，再按 feature gate 决定是否包一层不安全损坏对象删除包装，最后返回 `storage.Interface`：

```go
	store, err := etcd3.New(client, compactor, c.Codec, newFunc, newListFunc, c.Prefix, resourcePrefix, c.GroupResource, transformer, c.LeaseManagerConfig, decoder, versioner)
	if err != nil {
		stopCompactor()
		_ = client.Close()
		return nil, nil, err
	}
	var once sync.Once
	destroyFunc := func() {
		// we know that storage destroy funcs are called multiple times (due to reuse in subresources).
		// Hence, we only destroy once.
		// TODO: fix duplicated storage destroy calls higher level
		once.Do(func() {
			stopCompactor()
			store.Close()
			_ = client.Close()
		})
	}
	var storage storage.Interface = store
	if utilfeature.DefaultFeatureGate.Enabled(genericfeatures.AllowUnsafeMalformedObjectDeletion) {
		storage = etcd3.NewStoreWithUnsafeCorruptObjectDeletion(storage, c.GroupResource)
	}
	return storage, destroyFunc, nil
```

缓存包装发生在 `staging/src/k8s.io/apiserver/pkg/registry/generic/registry/storage_factory.go` 的 `StorageWithCacher()` 中：它先通过 `generic.NewRawStorage` 得到底层存储，再创建 `Cacher`，最后把两者交给 `NewCacheDelegator`：

```go
		s, d, err := generic.NewRawStorage(storageConfig, newFunc, newListFunc, resourcePrefix)
		if err != nil {
			return s, d, err
		}
		if klogV := klog.V(5); klogV.Enabled() {
			//nolint:logcheck // It complains about the key/value pairs because it cannot check them.
			klogV.InfoS("Storage caching is enabled", objectTypeToArgs(newFunc())...)
		}

		cacherConfig := cacherstorage.Config{
			Storage:             s,
			Versioner:           storage.APIObjectVersioner{},
			GroupResource:       storageConfig.GroupResource,
			EventsHistoryWindow: storageConfig.EventsHistoryWindow,
			ResourcePrefix:      resourcePrefix,
			KeyFunc:             cacheKeyFunc,
			NewFunc:             newFunc,
			NewListFunc:         newListFunc,
			GetAttrsFunc:        getAttrsFunc,
			IndexerFuncs:        triggerFuncs,
			Indexers:            indexers,
			Codec:               storageConfig.Codec,
		}
		cacher, err := cacherstorage.NewCacherFromConfig(cacherConfig)
		if err != nil {
			return nil, func() {}, err
		}
		delegator := cacherstorage.NewCacheDelegator(cacher, s)
		var once sync.Once
		destroyFunc := func() {
			once.Do(func() {
				delegator.Stop()
				cacher.Stop()
				d()
			})
		}

		return delegator, destroyFunc, nil
```

因此正确的边界是：**`newETCD3Storage` 返回 raw store；`StorageWithCacher()` 才返回 `CacheDelegator`**。

### Kubernetes-mode etcd Client

Kubernetes v1.37.2 的 `go.mod` 中，`go.etcd.io/etcd/api/v3`、`client/pkg/v3`、`client/v3` 均为 v3.7.0。`vendor/go.etcd.io/etcd/client/v3/kubernetes/interface.go` 只定义五个方法：

```go
// Interface defines the minimal client-side interface that Kubernetes requires
// to interact with etcd. Methods below are standard etcd operations with
// semantics adjusted to better suit Kubernetes' needs.
type Interface interface {
	// Get retrieves a single key-value pair from etcd.
	//
	// If opts.Revision is set to a non-zero value, the key-value pair is retrieved at the specified revision.
	// If the required revision has been compacted, the request will fail with ErrCompacted.
	Get(ctx context.Context, key string, opts GetOptions) (GetResponse, error)

	// List retrieves key-value pairs with the specified prefix, ordered lexicographically by key.
	//
	// If opts.Revision is non-zero, the key-value pairs are retrieved at the specified revision.
	// If the required revision has been compacted, the request will fail with ErrCompacted.
	// If opts.Limit is greater than zero, the number of returned key-value pairs is bounded by the limit.
	// If opts.Continue is not empty, the listing will start from the key
	// specified by it. When paginating, the Continue value should be set
	// to the last observed key with "\x00" appended to it.
	List(ctx context.Context, prefix string, opts ListOptions) (ListResponse, error)

	// Count returns the number of keys with the specified prefix.
	//
	// Currently, there are no options for the Count operation. However, a placeholder options struct (CountOptions)
	// is provided for future extensibility in case options become necessary.
	Count(ctx context.Context, prefix string, opts CountOptions) (int64, error)

	// OptimisticPut creates or updates a key-value pair if the key has not been modified or created
	// since the revision specified in expectedRevision.
	//
	// An OptimisticPut fails if the key has been modified since expectedRevision.
	OptimisticPut(ctx context.Context, key string, value []byte, expectedRevision int64, opts PutOptions) (PutResponse, error)

	// OptimisticDelete deletes the key-value pair if it hasn't been modified since the revision
	// specified in expectedRevision.
	//
	// An OptimisticDelete fails if the key has been modified since expectedRevision.
	OptimisticDelete(ctx context.Context, key string, expectedRevision int64, opts DeleteOptions) (DeleteResponse, error)
}
```

`OptimisticPut` 把 revision 比较、Put 和可选的失败回读放在同一个事务里：

```go
func (k Client) OptimisticPut(ctx context.Context, key string, value []byte, expectedRevision int64, opts PutOptions) (resp PutResponse, err error) {
	txn := k.KV.Txn(ctx).If(
		clientv3.Compare(clientv3.ModRevision(key), "=", expectedRevision),
	).Then(
		clientv3.OpPut(key, string(value), clientv3.WithLease(opts.LeaseID)),
	)

	if opts.GetOnFailure {
		txn = txn.Else(clientv3.OpGet(key))
	}

	txnResp, err := txn.Commit()
	if err != nil {
		return resp, err
	}
	resp.Succeeded = txnResp.Succeeded
	resp.Revision = txnResp.Header.Revision
	if opts.GetOnFailure && !txnResp.Succeeded {
		if len(txnResp.Responses) == 0 {
			return resp, fmt.Errorf("invalid OptimisticPut response: %v", txnResp.Responses)
		}
		resp.KV = kvFromTxnResponse(txnResp.Responses[0])
	}
	return resp, nil
}
```

`If` 是 CAS 条件；`GetOnFailure` 打开时，`Else` 中的 `OpGet` 把冲突时的当前值随同一事务响应带回。这样重试不需要再单独发一次 Get，也避免了“失败事务与后续 Get 之间又发生写入”的窗口。

### Create Transaction

`staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` 的 Create 先拒绝非零 resourceVersion，再准备对象、编码、按需取 lease、执行 transformer，最后以 `expectedRevision = 0` 提交：

```go
	if version, err := s.versioner.ObjectResourceVersion(obj); err == nil && version != 0 {
		return storage.ErrResourceVersionSetOnCreate
	}
	if err := s.versioner.PrepareObjectForStorage(obj); err != nil {
		return fmt.Errorf("PrepareObjectForStorage failed: %v", err)
	}
	span.AddEvent("About to Encode")
	data, err := runtime.Encode(s.codec, obj)
	if err != nil {
		span.AddEvent("Encode failed", attribute.Int("len", len(data)), attribute.String("err", err.Error()))
		return err
	}
	span.AddEvent("Encode succeeded", attribute.Int("len", len(data)))

	var lease clientv3.LeaseID
	if ttl != 0 {
		lease, err = s.leaseManager.GetLease(ctx, int64(ttl))
		if err != nil {
			return err
		}
	}

	newData, err := s.transformer.TransformToStorage(ctx, data, authenticatedDataString(preparedKey))
	if err != nil {
		span.AddEvent("TransformToStorage failed", attribute.String("err", err.Error()))
		return storage.NewInternalError(err)
	}
	span.AddEvent("TransformToStorage succeeded")

	startTime := time.Now()
	txnResp, err := s.client.Kubernetes.OptimisticPut(ctx, preparedKey, newData, 0, kubernetes.PutOptions{LeaseID: lease})
```

注意真实顺序是**先取 lease，再做 TransformToStorage**。`expectedRevision = 0` 对应 key 不存在，因为不存在 key 的 `ModRevision` 为 0；事务失败时返回 `storage.NewKeyExistsError`，成功且调用方提供 `out` 时，再用 `txnResp.Revision` 解码原始 `data` 并回写对象的 resourceVersion。

### GuaranteedUpdate

Update 和 Patch 最终都进入 `GuaranteedUpdate`。它接收一个可选的 `cachedExistingObject` 作为初始建议，先检查 preconditions，再调用 `updateState` 执行 strategy/admission 链，随后编码并尝试 CAS 写入。

“值未变短路”不是无条件比较缓存对象。只有序列化结果相同、对象不 stale，且必要时已从 etcd 刷新确认时，才会直接返回：

```go
		if !origState.stale && bytes.Equal(data, origState.data) {
			// if we skipped the original Get in this loop, we must refresh from
			// etcd in order to be sure the data in the store is equivalent to
			// our desired serialization
			if !origStateIsCurrent {
				origState, err = getCurrentState()
				if err != nil {
					return err
				}
				origStateIsCurrent = true
				if !bytes.Equal(data, origState.data) {
					// original data changed, restart loop
					continue
				}
			}
			// recheck that the data from etcd is not stale before short-circuiting a write
			if !origState.stale {
				err = s.decoder.Decode(origState.data, destination, origState.rev)
				if err != nil {
					recordDecodeError(s.groupResource, preparedKey)
					return err
				}
				return nil
			}
		}
```

如果对象被标记为 stale，即使内容相同也会继续写入，以便把旧加密格式改写成当前格式。真正写入时使用 `GetOnFailure: true`；冲突后直接从事务响应恢复最新状态并重试：

```go
		txnResp, err := s.client.Kubernetes.OptimisticPut(ctx, preparedKey, newData, origState.rev, kubernetes.PutOptions{
			GetOnFailure: true,
			LeaseID:      lease,
		})
		metrics.RecordEtcdRequest("update", s.groupResource, err, startTime)
		if err != nil {
			span.AddEvent("Txn call failed", attribute.String("err", err.Error()))
			return err
		}
		span.AddEvent("Txn call completed")
		span.AddEvent("Transaction committed")
		if !txnResp.Succeeded {
			klog.V(4).Infof("GuaranteedUpdate of %s failed because of a conflict, going to retry", preparedKey)
			origState, err = s.getState(ctx, txnResp.KV, preparedKey, v, ignoreNotFound, false)
			if err != nil {
				return err
			}
			span.AddEvent("Retry value restored")
			origStateIsCurrent = true
			continue
		}
```

### Delete Path

Delete 不是 `GuaranteedUpdate` 的别名，而是独立的 `conditionalDelete` 循环：检查 preconditions 与 deletion validation，然后用 `OptimisticDelete` 做 CAS。冲突时同样利用 `GetOnFailure` 返回的当前值重试：

```go
		txnResp, err := s.client.Kubernetes.OptimisticDelete(ctx, key, origState.rev, kubernetes.DeleteOptions{
			GetOnFailure: true,
		})
		metrics.RecordEtcdRequest("delete", s.groupResource, err, startTime)
		if err != nil {
			return err
		}
		if !txnResp.Succeeded {
			klog.V(4).Infof("deletion of %s failed because of a conflict, going to retry", key)
			origState, err = s.getState(ctx, txnResp.KV, key, v, false, expectTransformOrDecodeError)
			if err != nil {
				return err
			}
			origStateIsCurrent = true
			continue
		}
```

`CacheDelegator` 会给 Delete 和 GuaranteedUpdate 传缓存建议，但建议不等于权威当前值；store 在 preconditions 或 validation 失败时会重新从 etcd 读取，再决定返回错误还是重试。

## CacheDelegator: Read and Write Routing

只有启用 watch cache 的资源，REST Storage 才会拿到 `CacheDelegator`。Create、GuaranteedUpdate、Delete 都直接调用底层 store；Get、GetList 和 Watch 才涉及缓存分流。

### Get Delegation

`staging/src/k8s.io/apiserver/pkg/storage/cacher/delegator.go` 的 Get 有两个明确的透传条件：resourceVersion 为空，或者 cache 尚未 ready。

```go
func (c *CacheDelegator) Get(ctx context.Context, key string, opts storage.GetOptions, objPtr runtime.Object) error {
	if opts.ResourceVersion == "" {
		// If resourceVersion is not specified, serve it from underlying
		// storage (for backward compatibility).
		return c.storage.Get(ctx, key, opts, objPtr)
	}

	if !c.cacher.Ready() {
		// If Cache is not initialized, delegator Get requests to storage
		// as described in https://kep.k8s.io/4568
		return c.storage.Get(ctx, key, opts, objPtr)
	}
	// If resourceVersion is specified, serve it from cache.
	// It's guaranteed that the returned value is at least that
	// fresh as the given resourceVersion.
	if _, err := c.cacher.versioner.ParseResourceVersion(opts.ResourceVersion); err != nil {
		return err
	}
	return c.cacher.Get(ctx, key, opts, objPtr)
}
```

### List Delegation

GetList 先调用 `ShouldDelegateList`，再处理 cache readiness 和错误回退：

```go
	result, err := delegator.ShouldDelegateList(opts, c.cacher)
	if err != nil {
		return err
	}
	if result.ShouldDelegate {
		return c.storage.GetList(ctx, key, opts, listObj)
	}

	if _, err := c.cacher.versioner.ParseResourceVersion(opts.ResourceVersion); err != nil {
		return err
	}

	if !c.cacher.Ready() && shouldDelegateListOnNotReadyCache(opts) {
		// If Cacher is not initialized, delegator List requests to storage
		// as described in https://kep.k8s.io/4568
		return c.storage.GetList(ctx, key, opts, listObj)
	}
	err = c.cacher.GetList(ctx, key, opts, listObj)
```

`staging/src/k8s.io/apiserver/pkg/storage/cacher/delegator/interface.go` 的决策函数如下：

```go
func ShouldDelegateList(opts storage.ListOptions, cache Helper) (Result, error) {
	// see https://kubernetes.io/docs/reference/using-api/api-concepts/#semantics-for-get-and-list
	switch opts.ResourceVersionMatch {
	case metav1.ResourceVersionMatchExact:
		return cache.ShouldDelegateExactRV(opts.ResourceVersion, opts.Recursive)
	case metav1.ResourceVersionMatchNotOlderThan:
		return Result{ShouldDelegate: false}, nil
	case "":
		// Continue
		if len(opts.Predicate.Continue) > 0 {
			return cache.ShouldDelegateContinue(opts.Predicate.Continue, opts.Recursive)
		}
		// Legacy exact match
		if opts.Predicate.Limit > 0 && len(opts.ResourceVersion) > 0 && opts.ResourceVersion != "0" {
			return cache.ShouldDelegateExactRV(opts.ResourceVersion, opts.Recursive)
		}
		// Consistent Read
		if opts.ResourceVersion == "" {
			return cache.ShouldDelegateConsistentRead()
		}
		return Result{ShouldDelegate: false}, nil
	default:
		return Result{ShouldDelegate: true}, nil
	}
}
```

这里**没有 offset 逻辑**。Exact RV、Continue token 和 consistent read 分别交给 cacher 的 helper 判断；不能把 limit/offset 组合写成固定委派条件。

not-ready fallback 也不是无条件透传，它要求没有 label selector、没有 field selector，并且 limit 为正数：

```go
func shouldDelegateListOnNotReadyCache(opts storage.ListOptions) bool {
	pred := opts.Predicate
	noLabelSelector := pred.Label == nil || pred.Label.Empty()
	noFieldSelector := pred.Field == nil || pred.Field.Empty()
	hasLimit := pred.Limit > 0
	return noLabelSelector && noFieldSelector && hasLimit
}
```

### Cached Object Suggestions

`CacheDelegator` 不盲目信任上层传入的 `cachedExistingObject`，而是尝试从自己的 watchCache 取当前对象，深拷贝后作为建议传给 store；缓存未命中则退化为无建议：

```go
func (c *CacheDelegator) GuaranteedUpdate(ctx context.Context, key string, destination runtime.Object, ignoreNotFound bool, preconditions *storage.Preconditions, tryUpdate storage.UpdateFunc, cachedExistingObject runtime.Object) error {
	// Ignore the suggestion and try to pass down the current version of the object
	// read from cache.
	if elem, exists, err := c.cacher.watchCache.storage.GetByKey(key); err != nil {
		klog.Errorf("GetByKey returned error: %v", err)
	} else if exists {
		// DeepCopy the object since we modify resource version when serializing the
		// current object.
		currObj := elem.(*store.Element).Object.DeepCopyObject()
		return c.storage.GuaranteedUpdate(ctx, key, destination, ignoreNotFound, preconditions, tryUpdate, currObj)
	}
	// If we couldn't get the object, fallback to no-suggestion.
	return c.storage.GuaranteedUpdate(ctx, key, destination, ignoreNotFound, preconditions, tryUpdate, nil)
}
```

Delete 使用同样的 `GetByKey` 建议模式。缓存建议只用于减少一次初始 Get，最终正确性仍由 etcd revision 条件和冲突重试保证。

### Watch Cache Defaults

watch cache 不是所有资源默认开启。`pkg/kubeapiserver/default_storage_factory_builder.go` 把 core API 和 `events.k8s.io` 的 events 默认 size 设为 0：

```go
// DefaultWatchCacheSizes defines default resources for which watchcache
// should be disabled.
func DefaultWatchCacheSizes() map[schema.GroupResource]int {
	return map[schema.GroupResource]int{
		{Resource: "events"}:                         0,
		{Group: "events.k8s.io", Resource: "events"}: 0,
	}
}
```

`staging/src/k8s.io/apiserver/pkg/server/options/etcd.go` 在 `GetRESTOptions` 中根据 size 选择装饰器。size 小于等于 0 时使用 `UndecoratedStorage`，否则才使用 `StorageWithCacher()`：

```go
	if f.Options.EnableWatchCache {
		sizes, err := ParseWatchCacheSizes(f.Options.WatchCacheSizes)
		if err != nil {
			return generic.RESTOptions{}, err
		}
		size, ok := sizes[resource]
		if ok && size > 0 {
			klog.Warningf("Dropping watch-cache-size for %v - watchCache size is now dynamic", resource)
		}
		if ok && size <= 0 {
			klog.V(3).InfoS("Not using watch cache", "resource", resource)
			ret.Decorator = generic.UndecoratedStorage
		} else {
			klog.V(3).InfoS("Using watch cache", "resource", resource)
			ret.Decorator = genericregistry.StorageWithCacher()
		}
	}
```

`--default-watch-cache-size` 已废弃且是 no-op；缓存大小动态管理。用户显式配置可以覆盖内置默认值，但只有 0 有实际意义，非零值都表示不禁用。

### Cacher Initialization and Event Flow

`Cacher` 使用 client-go 的 Reflector（源码通过 `cache.NewNamedReflector` 构造），初始 List 和 resync List 的分页大小为 10000：

```go
	// storageWatchListPageSize is the cacher's request chunk size of
	// initial and resync watch lists to storage.
	storageWatchListPageSize = int64(10000)
```

```go
	watchCache := newWatchCache(
		config.KeyFunc, cacher.processEvent, config.GetAttrsFunc, config.Versioner, config.Indexers,
		config.Clock, eventFreshDuration, config.GroupResource, progressRequester, config.Storage.GetCurrentResourceVersion)
	listerWatcher := NewListerWatcher(config.Storage, resourcePrefix, config.NewListFunc, contextMetadata)
	reflectorName := "storage/cacher.go:" + resourcePrefix

	reflector := cache.NewNamedReflector(reflectorName, listerWatcher, nil, watchCache, 0)
	// Configure reflector's pager to for an appropriate pagination chunk size for fetching data from
	// storage. The pager falls back to full list if paginated list calls fail due to an "Expired" error.
	reflector.WatchListPageSize = storageWatchListPageSize
```

`incoming` 是容量为 100 的 `watchCacheEvent` channel：

```go
		// TODO: Figure out the correct value for the buffer size.
		incoming:              make(chan watchCacheEvent, 100),
		dispatchTimeoutBudget: newTimeBudget(),
```

事件顺序不是“dispatch 先更新 watchCache”。Reflector 调用 `watchCache.Add/Update/Delete` 后，`watchCache.processEvent` 先更新 history、resourceVersion 和内部存储，再调用事件处理器：

```go
	if err := func() error {
		w.Lock()
		defer w.Unlock()

		w.history.updateCache(wcEvent)
		w.resourceVersion = resourceVersion
		defer w.cond.Broadcast()

		if w.history.isCacheFullLocked() {
			oldestRV := w.history.OldestResourceVersionLocked()
			w.storage.CompactSnapshotsLocked(oldestRV)
		}
		if err := w.storage.UpdateStoreLocked(event.Type, elem, resourceVersion); err != nil {
			return err
		}
		return nil
	}(); err != nil {
		return err
	}

	// Avoid calling event handler under lock.
	// This is safe as long as there is at most one call to Add/Update/Delete and
	// UpdateResourceVersion in flight at any point in time, which is true now,
	// because reflector calls them synchronously from its main thread.
	if w.config.eventHandler != nil {
		w.config.eventHandler(wcEvent)
	}
```

这个 handler 就是 `Cacher.processEvent`，它只负责把事件放入 `incoming`：

```go
func (c *Cacher) processEvent(event *watchCacheEvent) {
	if curLen := int64(len(c.incoming)); c.incomingHWM.Update(curLen) {
		// Monitor if this gets backed up, and how much.
		klog.V(1).Infof("cacher (%v): %v objects queued in incoming channel.", c.groupResource.String(), curLen)
	}
	c.incoming <- *event
}
```

最后 `dispatchEvents` 从 `incoming` 消费事件并扇出，不再更新 watchCache：

```go
		case event, ok := <-c.incoming:
			if !ok {
				return
			}
			// Don't dispatch bookmarks coming from the storage layer.
			// They can be very frequent (even to the level of subseconds)
			// to allow efficient watch resumption on kube-apiserver restarts,
			// and propagating them down may overload the whole system.
			//
			// TODO: If at some point we decide the performance and scalability
			// footprint is acceptable, this is the place to hook them in.
			// However, we then need to check if this was called as a result
			// of a bookmark event or regular Add/Update/Delete operation by
			// checking if resourceVersion here has changed.
			if event.Type != watch.Bookmark {
				c.dispatchEvent(&event)
			}
			lastProcessedResourceVersion = event.ResourceVersion
			metrics.EventsCounter.WithLabelValues(c.groupResource.Group, c.groupResource.Resource).Inc()
```

所以真实链路是：**Reflector → watchCache 更新 → incoming → dispatchEvents → 客户端 watcher**。

## Watch and Informer

Informer 机制（见 [client-go](/docs/CS/Container/k8s/client-go.md)）建立在 List/Watch 语义上：

1. Informer 先 List 拿全量快照，并记录返回的 resourceVersion；
2. 之后 Watch 从该 resourceVersion 开始收增量事件；
3. 若 watch 断开且 resourceVersion 过旧，收到 `410 Gone` 后重新 List。

这条链路影响 K8s 组件间最终一致的收敛速度，也是 [controller-manager](/docs/CS/Container/k8s/controller-manager.md) 声明式调和的基础。

### Server-side Read Semantics

不能概括为“每类资源都有 watch cache，所有 List/Watch 都由缓存服务”。只有启用 watch cache 的资源才有 `Cacher`；即使是这些资源，Get/GetList 是否透传仍由前文的 `CacheDelegator` 和 `ShouldDelegateList` 决定，consistent read、指定历史 revision、continue token 等请求可能直接访问底层存储。未启用 watch cache 的资源则使用 undecorated storage。

对已启用缓存的资源，一个 apiserver 进程内的 `Cacher` 用 Reflector 从底层 List/Watch，再向多个客户端扇出事件。因此 etcd 仍是持久化事实来源，但“每次客户端 List/Watch 都读 etcd”并不成立；读放大被转换为 apiserver 的内存、事件队列和扇出成本。

`resourceVersion` 对应 etcd 的单调 revision，但服务端可以在满足一致性条件时从 watch cache 的历史窗口回答请求。缓存窗口与 etcd compaction 窗口共同决定旧 RV 是否还能续接；`410 Gone`、缓存尚未 ready 以及超时分别如何处理，见 [watch cache 读路径底座](/docs/CS/Container/k8s/WatchCache.md)。

## Key Layout and Encoding

etcd key 由全局 `pathPrefix`、资源 `resourcePrefix` 和对象 key 拼成。`staging/src/k8s.io/apiserver/pkg/storage/etcd3/store.go` 的构造函数先规范化全局前缀，并校验资源前缀：

```go
func New(c *kubernetes.Client, compactor Compactor, codec runtime.Codec, newFunc, newListFunc func() runtime.Object, prefix, resourcePrefix string, groupResource schema.GroupResource, transformer value.Transformer, leaseManagerConfig LeaseManagerConfig, decoder Decoder, versioner storage.Versioner) (*store, error) {
	// for compatibility with etcd2 impl.
	// no-op for default prefix of '/registry'.
	// keeps compatibility with etcd2 impl for custom prefixes that don't start with '/'
	pathPrefix := path.Join("/", prefix)
	if !strings.HasSuffix(pathPrefix, "/") {
		// Ensure the pathPrefix ends in "/" here to simplify key concatenation later.
		pathPrefix += "/"
	}
	if resourcePrefix == "" {
		return nil, fmt.Errorf("resourcePrefix cannot be empty")
	}
	if resourcePrefix == "/" {
		return nil, fmt.Errorf("resourcePrefix cannot be /")
	}
	if !strings.HasPrefix(resourcePrefix, "/") {
		return nil, fmt.Errorf("resourcePrefix needs to start from /")
	}
```

默认 `--etcd-prefix=/registry` 会得到 `pathPrefix=/registry/`。`resourcePrefix` 是带前导斜杠的资源路径，例如 Pod 为 `/pods`，Secret 为 `/secrets`；特殊资源还可能使用前文的兼容 prefix。

真正落库前，`prepareKey` 先调用 `storage.PrepareKey` 校验对象 key，再拼上全局前缀：

```go
func (s *store) prepareKey(key string, recursive bool) (string, error) {
	key, err := storage.PrepareKey(s.resourcePrefix, key, recursive)
	if err != nil {
		return "", err
	}
	// We ensured that pathPrefix ends in '/' in construction, so skip any leading '/' in the key now.
	startIndex := 0
	if key[0] == '/' {
		startIndex = 1
	}
	return s.pathPrefix + key[startIndex:], nil
}
```

`staging/src/k8s.io/apiserver/pkg/storage/interfaces.go` 中的校验会拒绝空 key、`.` 和 `..` 路径片段；recursive 请求还会补尾斜杠，避免把 `/a` 与 `/ab` 一起匹配：

```go
func PrepareKey(resourcePrefix, key string, recursive bool) (string, error) {
	if key == ".." ||
		strings.HasPrefix(key, "../") ||
		strings.HasSuffix(key, "/..") ||
		strings.Contains(key, "/../") {
		return "", fmt.Errorf("invalid key: %q", key)
	}
	if key == "." ||
		strings.HasPrefix(key, "./") ||
		strings.HasSuffix(key, "/.") ||
		strings.Contains(key, "/./") {
		return "", fmt.Errorf("invalid key: %q", key)
	}
	if key == "" || key == "/" {
		return "", fmt.Errorf("empty key: %q", key)
	}
	// For recursive requests, we need to make sure the key ended with "/" so that we only
	// get children "directories". e.g. if we have key "/a", "/a/b", "/ab", getting keys
	// with prefix "/a" will return all three, while with prefix "/a/" will return only
	// "/a/b" which is the correct answer.
	if recursive && !strings.HasSuffix(key, "/") {
		key += "/"
	}
	if !strings.HasPrefix(key, resourcePrefix) {
		return "", fmt.Errorf("invalid key: %q lacks resource prefix: %q", key, resourcePrefix)
	}
	return key, nil
}
```

例如 `/registry`、`/pods` 与 `default/my-pod` 最终得到 `/registry/pods/default/my-pod`；按 `/registry/pods/` 做 prefix range 可以列出 Pod。namespace 是 namespaced 资源 key 中的一段，不是独立数据库或安全边界，授权仍在 API 层完成。按 namespace List 能缩小候选 key 范围；按 label 过滤则仍需读取该范围内的候选对象，并在 apiserver 侧应用 selector。

### Storage Media Type

`--storage-media-type` 的代码默认值是 `application/json`：

```go
func NewEtcdOptions(backendConfig *storagebackend.Config) *EtcdOptions {
	options := &EtcdOptions{
		StorageConfig:           *backendConfig,
		DefaultStorageMediaType: "application/json",
		DeleteCollectionWorkers: 1,
		EnableGarbageCollection: true,
		EnableWatchCache:        true,
	}
	options.StorageConfig.CountMetricPollPeriod = time.Minute
	return options
}
```

但最终 codec 取决于资源的编码配置和 store 构造；flag 帮助也明确说明，某些资源或存储后端只支持特定 media type，并会忽略该设置。因此不能笼统说所有内建资源都存 protobuf。直接 `etcdctl get` 看到 JSON 还是二进制，要以该资源实际编码结果为准。

### Encryption at Rest

> [!WARNING]
> **默认不加密。** 静态加密必须显式提供 `EncryptionConfiguration` 并给资源指定 provider；未匹配的资源使用 identity transformer 原样存储。etcd 备份或磁盘泄露时明文可读，需要主动加固。

Legacy envelope（`storage/value/encrypt/envelope/envelope.go`）把密文组织为：`uint16` 长度的 encrypted DEK、encrypted DEK 本身、使用该 DEK 加密的数据。每次写入都会生成新的 32-byte DEK，并调用 envelope service 加密它：

```go
func (t *envelopeTransformer) TransformToStorage(ctx context.Context, data []byte, dataCtx value.Context) ([]byte, error) {
	metrics.RecordArrival(metrics.ToStorageLabel, time.Now())
	newKey, err := generateKey(32)
	if err != nil {
		return nil, err
	}

	encKey, err := t.envelopeService.Encrypt(newKey)
	if err != nil {
		// Do NOT wrap this err using fmt.Errorf() or similar functions
		// because this gRPC status error has useful error code when
		// record the metric.
		return nil, err
	}

	transformer, err := t.addTransformer(encKey, newKey)
	if err != nil {
		return nil, err
	}

	result, err := transformer.TransformToStorage(ctx, data, dataCtx)
	if err != nil {
		return nil, err
	}
	// Append the length of the encrypted DEK as the first 2 bytes.
	b := cryptobyte.NewBuilder(nil)
	b.AddUint16LengthPrefixed(func(b *cryptobyte.Builder) {
		b.AddBytes([]byte(encKey))
	})
	b.AddBytes(result)

	return b.Bytes()
}
```

因此 legacy envelope 的“每条 write 一个新 DEK”和“读路径缓存 DEK”是两件事：写入路径每次都会 Encrypt 新 DEK；读取路径先按 encrypted DEK 查 LRU，只有未命中才调用 KMS Decrypt。`uint16` 前缀用于表示 encrypted DEK 的长度，而不是明文 DEK 的长度。

KMS v2 使用另一种磁盘格式：它序列化 protobuf 的 `EncryptedObject`。构造时明确携带以下字段：

```go
	encObjectCopy := &kmstypes.EncryptedObject{
		KeyID:                  state.EncryptedObjectKeyID,
		EncryptedDEKSource:     state.EncryptedObjectEncryptedDEKSource,
		Annotations:            state.EncryptedObjectAnnotations,
		EncryptedDEKSourceType: state.EncryptedObjectEncryptedDEKSourceType,
		EncryptedData:          result,
	}

	span.AddEvent("About to encode encrypted object")
	// Serialize the EncryptedObject to a byte array.
	out, err := t.doEncode(encObjectCopy)
```

`doEncode` 校验后直接 `proto.Marshal(request)`。KMS v2 可以加密一个 DEK，也可以加密 HKDF-SHA256/XNonce/AES-GCM seed，再由 seed 派生每条数据使用的 DEK：

```go
func GenerateTransformer(ctx context.Context, uid string, envelopeService kmsservice.Service, useSeed bool) (value.Transformer, *kmstypes.EncryptedObject, []byte, error) {
	newTransformerFunc := func() (value.Transformer, []byte, error) {
		seed, err := aestransformer.GenerateKey(aestransformer.MinSeedSizeExtendedNonceGCM)
		if err != nil {
			return nil, nil, err
		}
		transformer, err := aestransformer.NewHKDFExtendedNonceGCMTransformer(seed)
		if err != nil {
			return nil, nil, err
		}
		return transformer, seed, nil
	}
	if !useSeed {
		newTransformerFunc = aestransformer.NewGCMTransformerWithUniqueKeyUnsafe
	}
```

KMS v2 的解密 transformer 缓存 TTL 为 `24 * time.Hour`。这与 legacy envelope 按 encrypted DEK 做 LRU 的实现不同，不能混为一谈。

密钥轮换由 provider 顺序表达：新写入使用第一个 provider，旧密文仍由后续 provider 解密。**在旧对象全部改写前必须保留旧密钥**；自然发生的更新会借 stale 信号改写对象，但不会自动扫描并重写全部历史数据。

## Compaction and the resourceVersion Lifecycle

etcd 保留每个 key 的历史版本，revision 单调增长；compaction 会丢弃指定 revision 之前的历史。写入使 revision 前进，watch 可以从尚未被压缩的 revision 续接；如果客户端携带的 RV 已过期，etcd 返回 compaction 错误，Kubernetes API 通常将其表现为 `410 Gone`，客户端需要重新 List。

apiserver 侧由 `--etcd-compaction-interval` 控制压缩节奏。`staging/src/k8s.io/apiserver/pkg/storage/storagebackend/config.go` 的默认值为 5 分钟：

```go
const (
	StorageTypeUnset = ""
	StorageTypeETCD2 = "etcd2"
	StorageTypeETCD3 = "etcd3"

	DefaultCompactInterval      = 5 * time.Minute
	DefaultDBMetricPollInterval = 30 * time.Second
	DefaultEventsHistoryWindow  = 75 * time.Second
	DefaultHealthcheckTimeout   = 2 * time.Second
	DefaultReadinessTimeout     = 2 * time.Second
)
```

`startCompactorOnce` 在 interval 为 0 时直接返回空 compactor，表示禁用 apiserver 自动压缩：

```go
	if interval == 0 {
		// short circuit, if the compaction request from apiserver is disabled
		return nil, func() {}, nil
	}
```

压缩与 watch cache 的滑动窗口是两件事：compact 决定 etcd 还能回溯多远，watch cache 决定 apiserver 内存还能回溯多远。客户端能否用某个旧 RV 续接，要同时看请求命中了哪一层；进一步区分见 [watch cache 读路径底座](/docs/CS/Container/k8s/WatchCache.md)。

## Lease and TTL

etcd lease 在 K8s 里用得很克制：`store.Create` 只在 `ttl != 0` 时才取 lease，绝大多数资源 ttl 为 0，即不依赖 lease 自动过期。Event 是典型使用者，因为一批 Event 通常具有相同 TTL。

`staging/src/k8s.io/apiserver/pkg/storage/etcd3/lease_manager.go` 的默认复用时长为 60 秒，单个 lease 最多挂载 1000 个对象；比例项固定为 0.05：

```go
// newDefaultLeaseManager creates a new lease manager using default setting.
func newDefaultLeaseManager(client *clientv3.Client, config LeaseManagerConfig) *leaseManager {
	if config.MaxObjectCount <= 0 {
		config.MaxObjectCount = defaultLeaseMaxObjectCount
	}
	return newLeaseManager(client, config.ReuseDurationSeconds, 0.05, config.MaxObjectCount)
}
```

lease manager 只保留一个 previous lease。复用必须同时满足有效期覆盖本次 TTL、额外 reuse duration 不会早于现有 lease 过期、挂载对象数未超上限三个条件：

```go
// GetLease returns a lease based on requested ttl: if the cached previous
// lease can be reused, reuse it; otherwise request a new one from etcd.
func (l *leaseManager) GetLease(ctx context.Context, ttl int64) (clientv3.LeaseID, error) {
	now := time.Now()
	l.leaseMu.Lock()
	defer l.leaseMu.Unlock()
	// check if previous lease can be reused
	reuseDurationSeconds := l.getReuseDurationSecondsLocked(ttl)
	valid := now.Add(time.Duration(ttl) * time.Second).Before(l.prevLeaseExpirationTime)
	sufficient := now.Add(time.Duration(ttl+reuseDurationSeconds) * time.Second).After(l.prevLeaseExpirationTime)

	// We count all operations that happened in the same lease, regardless of success or failure.
	// Currently each GetLease call only attach 1 object
	l.leaseAttachedObjectCount++

	if valid && sufficient && l.leaseAttachedObjectCount <= l.leaseMaxAttachedObjectCount {
		return l.prevLeaseID, nil
	}

	// request a lease with a little extra ttl from etcd
	ttl += reuseDurationSeconds
	lcr, err := l.client.Lease.Grant(ctx, ttl)
	if err != nil {
		return clientv3.LeaseID(0), err
	}
	// cache the new lease id
	l.prevLeaseID = lcr.ID
	l.prevLeaseExpirationTime = now.Add(time.Duration(ttl) * time.Second)
	// refresh count
	metrics.UpdateLeaseObjectCount(l.leaseAttachedObjectCount)
	l.leaseAttachedObjectCount = 1
	return lcr.ID, nil
}
```

实际 reuse duration 是 `min(ttl * 5%, 60s)`（按整数秒计算）；Grant 时会把这段时间额外加到 TTL 上。同一时刻产生的一批 Event 因而可以共享一个 lease，过期时间略晚于各自请求的 TTL。注意 `GetLease` 调用本身就会增加 attached-object count，即使后续对象写入失败。

> [!NOTE]
> 注意区分两个“TTL”：这里是 **etcd lease 的 TTL**；`coordination.k8s.io` 的 `Lease` API 资源用于节点心跳与 leader election，两者不是同一个东西。

## Storage Version Migration

同一资源可以有多个 served version，但稳态下存储编码由 storage version 决定。切换 storage version 后，已经存在的对象仍可能是旧编码，需要通过 StorageVersionMigration 机制改写；迁移期间新旧编码可以暂时共存。

对 CRD 而言，记录历史存储版本的字段是 **`status.storedVersions`**，Go 类型为 `StoredVersions []string`：

```go
	// storedVersions lists all versions of CustomResources that were ever persisted. Tracking these
	// versions allows a migration path for stored versions in etcd. The field is mutable
	// so a migration controller can finish a migration to another version (ensuring
	// no old objects are left in storage), and then remove the rest of the
	// versions from this list.
	// Versions may not be removed from `spec.versions` while they exist in this list.
	// +optional
	// +listType=atomic
	StoredVersions []string `json:"storedVersions" protobuf:"bytes,3,rep,name=storedVersions"`
```

不能把它写成 `status.storageVersions`，也不能泛化为“所有资源都有该字段”。

`MigrationRunnerController` 保证同一 GroupResource 同时只有一个活跃 SVM，并在迁移期间给 CRD 添加 `StorageMigrating` condition。迁移控制器从 garbage collector monitor 的对象存储中取得候选对象，只处理 resourceVersion 不晚于 SVM checkpoint 的对象。它发送的是 merge patch，patch 中包含目标 `apiVersion`、`kind` 和原对象的 `metadata.resourceVersion`：

```go
	for _, accessor := range candidateObjects {
		typeMeta := typeMetaUIDRV{}
		typeMeta.APIVersion, typeMeta.Kind = gvk.ToAPIVersionAndKind()
		typeMeta.ResourceVersion = accessor.GetResourceVersion()
		data, err := json.Marshal(typeMeta)
		if err != nil {
			return svmc.failMigrationWithObjectsMigrated(ctx, toBeProcessedSVM, err, candidatesToPatch, totalObjects), true
		}

		_, errPatch := svmc.dynamicClient.Resource(gvr).
			Namespace(accessor.GetNamespace()).
			Patch(ctx,
				accessor.GetName(),
				types.MergePatchType,
				data,
				metav1.PatchOptions{
					FieldManager: svmc.controllerName,
				},
			)
```

这样 apiserver 会按当前 storage version 重新编码并写回对象。Conflict 或 NotFound 表示对象已被更新、删除或重建，可以跳过；可重试错误会更新进度并重新排队。迁移成功且 CRD generation 未变化时，MigrationRunner 才把 `status.storedVersions` 收敛为 `spec.versions` 中 `storage: true` 的版本。

## Operations Key Points

### Backend Quota and NOSPACE

etcd v3.7.4 的默认 backend quota 是 2 GiB；8 GiB 是建议最大值，不是配置校验上限：

```go
const (
	// DefaultQuotaBytes is the number of bytes the backend Size may
	// consume before exceeding the space quota.
	DefaultQuotaBytes = int64(2 * 1024 * 1024 * 1024) // 2GB
	// MaxQuotaBytes is the maximum number of bytes suggested for a backend
	// quota. A larger quota may lead to degraded performance.
	MaxQuotaBytes = int64(8 * 1024 * 1024 * 1024) // 8GB
)
```

配置为 0 时使用默认 2 GiB，负数禁用 quota；超过 8 GiB 只记录 Warn，不会拒绝启动。MVCC 历史版本仍需要 [compact](/docs/CS/Framework/etcd/compact.md) 回收，apiserver 默认每 5 分钟触发一次自动 compaction。

quota applier 的顺序尤其重要：它先检查空间，再执行 apply，最后才可能返回 `ErrNoSpace`：

```go
func (a *quotaApplierV3) Put(p *pb.PutRequest) (*pb.PutResponse, *traceutil.Trace, error) {
	ok := a.q.Available(p)
	resp, trace, err := a.applierV3.Put(p)
	if err == nil && !ok {
		err = errors.ErrNoSpace
	}
	return resp, trace, err
}
```

Txn 和 LeaseGrant 也采用相同顺序。因此客户端收到 NOSPACE 时，操作**可能已经写入**；不能把它当作“数据库提前拒绝、肯定没有副作用”的保证，应检查实际状态而不是盲目重试。

### Request Size

etcd 默认 `MaxRequestBytes` 为 `1.5 * 1024 * 1024`，flag 含义是服务器接受的最大 client request size。服务端在提交 Raft proposal 前检查整个序列化请求：

```go
	data, err = proto.Marshal(r)
	if err != nil {
		return nil, err
	}

	if len(data) > int(s.Cfg.MaxRequestBytes) {
		return nil, errors.ErrRequestTooLarge
	}
```

这不是“单条 value 固定为 1.5 MiB”的规则，也不能据此推导 ConfigMap 的 1 MiB 限制。请求大小还包含 key、元数据、事务操作和 protobuf 编码开销；具体 API 对象的限制要查对应资源的 API 校验。

### Backup and Performance

- **备份**：`etcdctl snapshot save` 保存的是时间点状态；恢复会回滚该时点之后的 API 数据变化，不是在线无损操作。
- **性能**：watch fan-out 大时，apiserver 的内存、事件队列和客户端发送也可能成为瓶颈，不要只观察 etcd。etcd 的 Raft 写路径与部署建议见 [raft](/docs/CS/Framework/etcd/raft.md)。

## Transformer: Identity and Encryption Chain

Store 的 `transformer` 是对象编码之后、写入 etcd 之前的最后一层变换；读取时则在解码之前撤销变换。`staging/src/k8s.io/apiserver/pkg/storage/value/transformer.go` 的接口由读、写两部分组成：

```go
type Read interface {
	// TransformFromStorage may transform the provided data from its underlying storage representation or return an error.
	// Stale is true if the object on disk is stale and a write to etcd should be issued, even if the contents of the object
	// have not changed.
	TransformFromStorage(ctx context.Context, data []byte, dataCtx Context) (out []byte, stale bool, err error)
}

type Write interface {
	// TransformToStorage may transform the provided data into the appropriate form in storage or return an error.
	TransformToStorage(ctx context.Context, data []byte, dataCtx Context) (out []byte, err error)
}

// Transformer allows a value to be transformed before being read from or written to the underlying store. The methods
// must be able to undo the transformation caused by the other.
type Transformer interface {
	Read
	Write
}
```

`stale=true` 表示磁盘上是旧变换格式，即使对象内容没有变化也应写回。它不会自行触发后台 rewrite；只有后续 Update/Patch 等路径进入 `GuaranteedUpdate` 并实际写回时，才会切到当前 provider。

### Default Identity Transformer

未配置加密 transformer 时，`newETCD3Storage` 使用 `identity.NewEncryptCheckTransformer()`。它写入原样数据，读取时拒绝已经加密的数据：

```go
// TransformFromStorage returns the input bytes if the data is not encrypted
func (identityTransformer) TransformFromStorage(ctx context.Context, data []byte, dataCtx value.Context) ([]byte, bool, error) {
	// identityTransformer has to return an error if the data is encoded using another transformer.
	// JSON data starts with '{'. Protobuf data has a prefix 'k8s[\x00-\xFF]'.
	// Prefix 'k8s:enc:' is reserved for encrypted data on disk.
	if bytes.HasPrefix(data, encryptedPrefix) {
		return nil, false, errEncryptedData
	}
	return data, false, nil
}

// TransformToStorage implements the Transformer interface for identityTransformer
func (identityTransformer) TransformToStorage(ctx context.Context, data []byte, dataCtx value.Context) ([]byte, error) {
	return data, nil
}
```

> [!WARNING]
> 如果集群此前加密过、现在却没有可用 provider，读取密文会硬报错，不会静默降级。迁移到不加密前必须先让旧密文可读并完成改写。

### EncryptionConfiguration Resource Matching

`--encryption-provider-config` 中的 `resources` 先按 GroupResource 选择 transformer，匹配优先级是：精确资源、`*.group`、`*.*`，最后才是 identity fallback：

```go
func transformerFromOverrides(transformerOverrides map[schema.GroupResource]storagevalue.Transformer, resource schema.GroupResource) (out storagevalue.Transformer) {
	defer func() { out = newRequestInfoTransformer(resource, out) }()

	if transformer := transformerOverrides[resource]; transformer != nil {
		return transformer
	}

	if transformer := transformerOverrides[schema.GroupResource{
		Group:    resource.Group,
		Resource: "*",
	}]; transformer != nil {
		return transformer
	}

	if transformer := transformerOverrides[anyGroupAnyResource]; transformer != nil {
		return transformer
	}

	return identity.NewEncryptCheckTransformer()
}
```

同一个精确 GroupResource 出现多次时，provider 会 append 到同一条链，用于密钥轮换；但较早的 `*.group` 或 `*.*` 规则不能在后面被更具体的规则覆盖，加载配置时会直接报错：

```go
		for _, resource := range resourceConfig.Resources {
			gr := schema.ParseGroupResource(resource)

			// check if resource is masked by *.group rule
			anyResourceInGroup := schema.GroupResource{Group: gr.Group, Resource: "*"}
			if _, masked := resourceToPrefixTransformer[anyResourceInGroup]; masked {
				// an earlier rule already configured a transformer for *.group, masking this rule
				// return error since this is not allowed
				return nil, nil, nil, fmt.Errorf("resource %q is masked by earlier rule %q", grYAMLString(gr), grYAMLString(anyResourceInGroup))
			}

			if _, masked := resourceToPrefixTransformer[anyGroupAnyResource]; masked {
				// an earlier rule already configured a transformer for *.*, masking this rule
				// return error since this is not allowed
				return nil, nil, nil, fmt.Errorf("resource %q is masked by earlier rule %q", grYAMLString(gr), grYAMLString(anyGroupAnyResource))
			}

			resourceToPrefixTransformer[gr] = append(resourceToPrefixTransformer[gr], transformers...)
		}
```

### Prefix Transformers

每个资源选中的 transformer 链由 `PrefixTransformer` 组成。这里的 Prefix 是**存储在 etcd 的 value 的字节前缀**，例如 `k8s:enc:aescbc:v1:`，不是 etcd key 的路径前缀：

```go
// PrefixTransformer holds a transformer interface and the prefix that the transformation is located under.
type PrefixTransformer struct {
	Prefix      []byte
	Transformer Transformer
}
```

读取时按顺序匹配 value prefix，并去掉匹配到的 prefix 后交给对应 transformer。identity 的空 prefix 会匹配明文；如果它读到密文并报错，后续 provider 仍有机会尝试：

```go
func (t *prefixTransformers) TransformFromStorage(ctx context.Context, data []byte, dataCtx Context) ([]byte, bool, error) {
	start := time.Now()
	var errs []error
	resource := getResourceFromContext(ctx)
	for i, transformer := range t.transformers {
		if bytes.HasPrefix(data, transformer.Prefix) {
			result, stale, err := transformer.Transformer.TransformFromStorage(ctx, data[len(transformer.Prefix):], dataCtx)
			// To migrate away from encryption, user can specify an identity transformer higher up
			// (in the config file) than the encryption transformer. In that scenario, the identity transformer needs to
			// identify (during reads from disk) whether the data being read is encrypted or not. If the data is encrypted,
			// it shall throw an error, but that error should not prevent the next subsequent transformer from being tried.
			if len(transformer.Prefix) == 0 && err != nil {
				continue
			}
```

prefix 命中后的解密错误不会短路，匹配到的 provider 不是第一个时还会返回 stale：

```go
			if err != nil {
				errs = append(errs, err)
				continue
			}

			return result, stale || i != 0, err
		}
	}
	if err := errors.Reduce(errors.NewAggregate(errs)); err != nil {
		logTransformErr(ctx, err, "failed to decrypt data")
		return nil, false, err
	}
	RecordTransformation(resource, "from_storage", "unknown", time.Since(start), t.err)
	return nil, false, t.err
}
```

同一 provider 配置多个 key 时，新旧 key 的 transformer 可以共享 value prefix；第一个 key 解密失败后必须继续尝试后续 key，因此源码明确“never short-circuit on a prefix match that results in an error”。

写入始终使用链中的第一个 transformer，并前置它的 value prefix：

```go
// TransformToStorage uses the first transformer and adds its prefix to the data.
func (t *prefixTransformers) TransformToStorage(ctx context.Context, data []byte, dataCtx Context) ([]byte, error) {
	start := time.Now()
	transformer := t.transformers[0]
	resource := getResourceFromContext(ctx)
	result, err := transformer.Transformer.TransformToStorage(ctx, data, dataCtx)
	RecordTransformation(resource, "to_storage", string(transformer.Prefix), time.Since(start), err)
	if err != nil {
		logTransformErr(ctx, err, "failed to encrypt data")
		return nil, err
	}
	prefixedData := make([]byte, len(transformer.Prefix), len(result)+len(transformer.Prefix))
	copy(prefixedData, transformer.Prefix)
	prefixedData = append(prefixedData, result...)
	return prefixedData, nil
}
```

### EncryptionConfiguration Assembly

配置加载器遍历每个 resource configuration，按 provider 顺序创建 `PrefixTransformer`，再按资源名 append 到 `resourceToPrefixTransformer`，最后为每个 GroupResource 调用 `NewPrefixTransformers`。运行时通过 `transformerFromOverrides` 选择精确或 wildcard 规则；选中的 transformer 随资源的 storage backend 配置进入 etcd3 store。

identity 不是无条件自动追加到每条 provider 链的末尾；只有配置显式包含 identity provider 时，它才作为该链中的一个空 prefix transformer。资源完全没有匹配规则时，才由 `transformerFromOverrides` 返回默认 identity transformer。

## Links

- [K8s 架构与四条主链路](/docs/CS/Container/k8s/Architecture.md)
- [etcd lease](/docs/CS/Framework/etcd/lease.md)
- [etcd 安全](/docs/CS/Framework/etcd/security.md)
- [etcd watch](/docs/CS/Framework/etcd/watch.md)
- [容器知识地图](/docs/CS/Container/README.md)

## References

1. [Kubernetes v1.37.2 commit c50e5395f1ae2d4a2c05f28fdcc38c0916cc1a32](https://github.com/kubernetes/kubernetes/tree/c50e5395f1ae2d4a2c05f28fdcc38c0916cc1a32)
2. [etcd client v3.7.0 Kubernetes-mode adapter](https://github.com/kubernetes/kubernetes/tree/c50e5395f1ae2d4a2c05f28fdcc38c0916cc1a32/vendor/go.etcd.io/etcd/client/v3/kubernetes)
3. [etcd server v3.7.4 source](https://github.com/etcd-io/etcd/tree/v3.7.4)
4. [Operating etcd clusters for Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
5. [Encrypting Secret data at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
6. [Using a KMS provider for data encryption](https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/)
7. [etcd storage limits and options](https://etcd.io/docs/latest/op-guide/configuration/)

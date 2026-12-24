# Dubbo Consumer: Service Reference and Invocation Chain

## Introduction

Dubbo 发起远程调用的时候，主要工作流程可以分为消费端和服务端两个部分。

Dubbo 在服务调用链路中提供了丰富的扩展点，覆盖了负载均衡方式、选址前后的拦截器、服务端处理拦截器等

本文版本基线：Apache Dubbo **3.3.6**（原文此前未标注版本，实际代码块已对齐 3.3.6），所有包路径与类归属均逐文件核对自源码 tag `dubbo-3.3.6`。扩展点全景见 [消费者侧扩展点全景](#消费者侧扩展点全景)，Filter 的 order 排序机制见 [Filter](/docs/CS/Framework/Dubbo/Filter.md?id=order-sorting-mechanism)，负载均衡策略见 [LoadBalance](/docs/CS/Framework/Dubbo/LoadBalance.md)。

> [!WARNING]
>
> 三个最常见的定位错误，先说在前面：
>
> 1. **`buildInvokerChain` 在 `dubbo-cluster`，不在 `dubbo-rpc-api`**（`DefaultFilterChainBuilder.java`）。
> 2. **`HeartbeatTimerTask` 在 `dubbo-remoting-api`**，不在 `dubbo-rpc-api`——它在 `org.apache.dubbo.remoting.exchange.support.header` 包下。
> 3. **迁移（Migration）链路在 `org.apache.dubbo.registry.client.migration`**，比 `registry` 多一层 `client`；`MigrationRule` / `MigrationStep` 还在其 `.model` **子包**下。

消费端的工作流程如下：

- 通过 Stub 接收来自用户的请求，并且封装在 `Invocation` 对象中
- 将 `Invocation` 对象传递给 `ClusterFilter`（**扩展点**）做选址前的请求预处理，如请求参数的转换、请求日志记录、限流等操作都是在此阶段进行的
- 将 `Invocation` 对象传递给 `Cluster`（**扩展点**）进行集群调用逻辑的决策，如快速失败模式、安全失败模式等决策都是在此阶段进行的

- - `Cluster` 调用 `Directory` 获取所有可用的服务端地址信息
  - `Directory` 调用 `StateRouter`（**扩展点**，推荐使用） 和 `Router`（**扩展点**） 对服务端的地址信息进行路由筛选，此阶段主要是从全量的地址信息中筛选出本次调用允许调用到的目标，如基于打标的流量路由就是在此阶段进行的
  - `Cluster` 获得从 `Directory` 提供的可用服务端信息后，会调用 `LoadBalance` （**扩展点**）从多个地址中选择出一个本次调用的目标，如随机调用、轮询调用、一致性哈希等策略都是在此阶段进行的
  - `Cluster` 获得目标的 `Invoker` 以后将 `Invocation` 传递给对应的 `Invoker`，并等待返回结果，如果出现报错则执行对应的决策（如快速失败、安全失败等）

- 经过上面的处理，得到了带有目标地址信息的 `Invoker`，会再调用 `Filter`（**扩展点**）进行选址后的请求处理（由于在消费端侧创建的 `Filter` 数量级和服务端地址量级一致，如无特殊需要建议使用 `ClusterFilter`进行扩展拦截，以提高性能）
- 最后 `Invocation` 会被通过网络发送给服务端

服务端的工作流程如下：

- 服务端通信层收到请求以后，会将请求传递给协议层构建出 `Invocation`
- 将 `Invocation` 对象传递给 `Filter` （**扩展点**）做服务端请求的预处理，如服务端鉴权、日志记录、限流等操作都是在此阶段进行的
- 将 `Invocation` 对象传递给动态代理做真实的服务端调用

消费者创建的第一步就是先进行消费者信息的配置对应类型为ReferenceConfig

DefaultModuleDeployer的referServices

```java
private void referServices() {
    configManager.getReferences().forEach(rc -> {
        try {
            ReferenceConfig<?> referenceConfig = (ReferenceConfig<?>) rc;
            if (!referenceConfig.isRefreshed()) {
                referenceConfig.refresh();
            }

            if (rc.shouldInit()) {
                if (referAsync || rc.shouldReferAsync()) {
                    ExecutorService executor = executorRepository.getServiceReferExecutor();
                    CompletableFuture<Void> future = CompletableFuture.runAsync(
                            () -> {
                                try {
                                    referenceCache.get(rc, false);
                                } catch (Throwable t) {
                                    logger.error(
                                            CONFIG_FAILED_EXPORT_SERVICE,
                                            "",
                                            "",
                                            "Failed to async export service config: " + getIdentifier()
                                                    + " , catch error : " + t.getMessage(),
                                            t);
                                }
                            },
                            executor);

                    asyncReferringFutures.add(future);
                } else {
                    referenceCache.get(rc, false);
                }
            }
        } catch (Throwable t) {
            logger.error(
                    CONFIG_FAILED_REFERENCE_MODEL,
                    "",
                    "",
                    "Model reference failed: " + getIdentifier() + " , catch error : " + t.getMessage(),
                    t);
            referenceCache.destroy(rc);
            throw t;
        }
    });
}
```

SimpleReferenceCache 是一个用于缓存引用 ReferenceConfigBase 的 util 工具类
ReferenceConfigBase 是一个重对象，对于频繁创建 ReferenceConfigBase 的框架来说，有必要缓存这些对象。 如果需要使用复杂的策略，可以实现并使用自己的 ReferenceConfigBase 缓存 这个 Cache 是引用服务的开始如果我们想在代码中自定义一些服务引用的逻辑，可以直接创建 SimpleReferenceCache 类型对象然后调用其 get 方法进行引用服务
在获取服务对象之外包装了一层缓存。如果出现了异常则执行 referenceCache 的 destroy 方法进行销毁引用配置

```java
public <T> T get(String key) {
    List<ReferenceConfigBase<?>> referenceConfigBases = referenceKeyMap.get(key);
    if (CollectionUtils.isNotEmpty(referenceConfigBases)) {
        return (T) referenceConfigBases.get(0).get();
    }
    return null;
}
```

```java
public <T> T get(ReferenceConfigBase<T> rc, boolean check) {
    String key = generator.generateKey(rc);
    Class<?> type = rc.getInterfaceClass();

    boolean singleton = rc.getSingleton() == null || rc.getSingleton();
    T proxy = null;
    // Check existing proxy of the same 'key' and 'type' first.
    if (singleton) {
        proxy = get(key, (Class<T>) type);
    } else {
        logger.warn(
                CONFIG_API_WRONG_USE,
                "",
                "",
                "Using non-singleton ReferenceConfig and ReferenceCache at the same time may cause memory leak. "
                        + "Call ReferenceConfig#get() directly for non-singleton ReferenceConfig instead of using ReferenceCache#get(ReferenceConfig)");
    }

    if (proxy == null) {
        List<ReferenceConfigBase<?>> referencesOfType = ConcurrentHashMapUtils.computeIfAbsent(
                referenceTypeMap, type, _t -> Collections.synchronizedList(new ArrayList<>()));
        referencesOfType.add(rc);
        List<ReferenceConfigBase<?>> referenceConfigList = ConcurrentHashMapUtils.computeIfAbsent(
                referenceKeyMap, key, _k -> Collections.synchronizedList(new ArrayList<>()));
        referenceConfigList.add(rc);
        proxy = rc.get(check);
    }

    return proxy;
}
```

使用了享元模式（其实就是先查缓存，缓存不存在则创建对象存入缓存）来进行引用对象的管理这样一个过程，这里一共有两个缓存对象referencesOfType和referenceConfigList key分别为引用类型和引用的服务的key，值是引用服务的基础配置对象列表List<ReferenceConfigBase>

```java
@Override
    // ...
@Transient
public T get(boolean check) {
    if (destroyed) {
        throw new IllegalStateException("The invoker of ReferenceConfig(" + url + ") has already destroyed!");
    }

    if (ref == null) {
        if (getScopeModel().isLifeCycleManagedExternally()) {
            // prepare model for reference
            getScopeModel().getDeployer().prepare();
        } else {
            // ensure start module, compatible with old api usage
            getScopeModel().getDeployer().start();
        }

        init(check);
    }

    return ref;
}
```

`get()` 末尾调 `init(check)`，而 `init` 是整条引用初始化的主体：它持 `lock`（`ReentrantLock`，不是 `synchronized`）串行化，先 refresh 配置、再建 `ConsumerModel` 注册进 `ModuleServiceRepository`、最后 `createProxy` 出门面对象。

```java
protected void init(boolean check) {
    lock.lock();
    try {
        if (initialized && ref != null) {
            return;
        }
        try {
            if (!this.isRefreshed()) {
                this.refresh();
            }
            // auto detect proxy type
            String proxyType = getProxy();
            if (StringUtils.isBlank(proxyType) && DubboStub.class.isAssignableFrom(interfaceClass)) {
                setProxy(CommonConstants.NATIVE_STUB);
            }

            // init serviceMetadata
            initServiceMetadata(consumer);

            serviceMetadata.setServiceType(getServiceInterfaceClass());
            // TODO, uncomment this line once service key is unified
            serviceMetadata.generateServiceKey();

            Map<String, String> referenceParameters = appendConfig();

            ModuleServiceRepository repository = getScopeModel().getServiceRepository();
            ServiceDescriptor serviceDescriptor;
            if (CommonConstants.NATIVE_STUB.equals(getProxy())) {
                serviceDescriptor = StubSuppliers.getServiceDescriptor(interfaceName);
                repository.registerService(serviceDescriptor);
                setInterface(serviceDescriptor.getInterfaceName());
            } else {
                serviceDescriptor = repository.registerService(interfaceClass);
            }
            consumerModel = new ConsumerModel(
                    serviceMetadata.getServiceKey(),
                    proxy,
                    serviceDescriptor,
                    getScopeModel(),
                    serviceMetadata,
                    createAsyncMethodInfo(),
                    interfaceClassLoader);

            // Compatible with dependencies on ServiceModel#getReferenceConfig() , and will be removed in a future
            // version.
            consumerModel.setConfig(this);

            repository.registerConsumer(consumerModel);

            serviceMetadata.getAttachments().putAll(referenceParameters);

            ref = createProxy(referenceParameters);

            serviceMetadata.setTarget(ref);
            serviceMetadata.addAttribute(PROXY_CLASS_REF, ref);

            consumerModel.setDestroyRunner(getDestroyRunner());
            consumerModel.setProxyObject(ref);
            consumerModel.initMethodModels();

            if (check) {
                checkInvokerAvailable(0);
            }
        } catch (Throwable t) {
            logAndCleanup(t);

            throw t;
        }
        initialized = true;
    } finally {
        lock.unlock();
    }
}
```

`init` 末尾的 `ref = createProxy(referenceParameters)` 才是真正建 Invoker 的地方；它按 URL 数量分流成直连、注册中心、mesh 三条路：

```java
private T createProxy(Map<String, String> referenceParameters) {
    urls.clear();

    meshModeHandleUrl(referenceParameters);

    if (StringUtils.isNotEmpty(url)) {
        // user specified URL, could be peer-to-peer address, or register center's address.
        parseUrl(referenceParameters);
    } else {
        // if protocols not in jvm checkRegistry
        aggregateUrlFromRegistry(referenceParameters);
    }
    createInvoker();

    if (logger.isInfoEnabled()) {
        logger.info("Referred dubbo service: [" + referenceParameters.get(INTERFACE_KEY) + "]."
                + (ProtocolUtils.isGeneric(referenceParameters.get(GENERIC_KEY))
                        ? " it's GenericService reference"
                        : " it's not GenericService reference"));
    }

    URL consumerUrl = new ServiceConfigURL(
            CONSUMER_PROTOCOL,
            referenceParameters.get(REGISTER_IP_KEY),
            0,
            referenceParameters.get(INTERFACE_KEY),
            referenceParameters);
    consumerUrl = consumerUrl.setScopeModel(getScopeModel());
    consumerUrl = consumerUrl.setServiceModel(consumerModel);
    MetadataUtils.publishServiceDefinition(consumerUrl, consumerModel.getServiceModel(), getApplicationModel());

        // ...
    return (T) proxyFactory.getProxy(invoker, ProtocolUtils.isGeneric(generic));
}
```

```java
private void createInvoker() {
    if (urls.size() == 1) {
        URL curUrl = urls.get(0);
        invoker = protocolSPI.refer(interfaceClass, curUrl);
        // registry url, mesh-enable and unloadClusterRelated is true, not need Cluster.
        if (!UrlUtils.isRegistry(curUrl) && !curUrl.getParameter(UNLOAD_CLUSTER_RELATED, false)) {
            List<Invoker<?>> invokers = new ArrayList<>();
            invokers.add(invoker);
            invoker = Cluster.getCluster(getScopeModel(), Cluster.DEFAULT)
                    .join(new StaticDirectory(curUrl, invokers), true);
        }
    } else {
        List<Invoker<?>> invokers = new ArrayList<>();
        URL registryUrl = null;
        for (URL url : urls) {
            // For multi-registry scenarios, it is not checked whether each referInvoker is available.
            // Because this invoker may become available later.
            invokers.add(protocolSPI.refer(interfaceClass, url));

            if (UrlUtils.isRegistry(url)) {
                // use last registry url
                registryUrl = url;
            }
        }

        if (registryUrl != null) {
            // registry url is available
            // for multi-subscription scenario, use 'zone-aware' policy by default
            String cluster = registryUrl.getParameter(CLUSTER_KEY, ZoneAwareCluster.NAME);
            // The invoker wrap sequence would be: ZoneAwareClusterInvoker(StaticDirectory) ->
            // FailoverClusterInvoker
            // (RegistryDirectory, routing happens here) -> Invoker
            invoker = Cluster.getCluster(registryUrl.getScopeModel(), cluster, false)
                    .join(new StaticDirectory(registryUrl, invokers), false);
        } else {
            // not a registry url, must be direct invoke.
            if (CollectionUtils.isEmpty(invokers)) {
                throw new IllegalArgumentException("invokers == null");
            }
            URL curUrl = invokers.get(0).getUrl();
            String cluster = curUrl.getParameter(CLUSTER_KEY, Cluster.DEFAULT);
            invoker =
                    Cluster.getCluster(getScopeModel(), cluster).join(new StaticDirectory(curUrl, invokers), true);
        }
    }
}
```

```java
protected <T> Invoker<T> interceptInvoker(ClusterInvoker<T> invoker, URL url, URL consumerUrl) {
    List<RegistryProtocolListener> listeners = findRegistryProtocolListeners(url);
    if (CollectionUtils.isEmpty(listeners)) {
        return invoker;
    }

    for (RegistryProtocolListener listener : listeners) {
        listener.onRefer(this, invoker, consumerUrl, url);
    }
    return invoker;
}
```

MigrationRuleHandler

> [!NOTE]
>
> 这一整节的类都在 **`org.apache.dubbo.registry.client.migration`** 包下（注意比 `registry` 多一层 `client`），而不是 `org.apache.dubbo.registry.migration`。其中 `MigrationRule` 与 `MigrationStep` 位于再下一层的 **`model` 子包**。3.3.6 还新增了旧版没有的 `MigrationAddressComparator` / `DefaultMigrationAddressComparator` / `InvokersChangedListener` / `PreMigratingConditionChecker` / `MigrationClusterInvoker`。

```java
@Activate
public class MigrationRuleListener implements RegistryProtocolListener, ConfigurationListener {
// ...
    @Override
    // ...
    public void onRefer(
            RegistryProtocol registryProtocol, ClusterInvoker<?> invoker, URL consumerUrl, URL registryURL) {
        MigrationRuleHandler<?> migrationRuleHandler =
                ConcurrentHashMapUtils.computeIfAbsent(handlers, (MigrationInvoker<?>) invoker, _key -> {
                    ((MigrationInvoker<?>) invoker).setMigrationRuleListener(this);
                    return new MigrationRuleHandler<>((MigrationInvoker<?>) invoker, consumerUrl);
                });

        migrationRuleHandler.doMigrate(rule);
    }
    // ...
        }
```
这个代码做了判断的逻辑分别对应了Dubbo3消费者迁移的一个状态逻辑： 三种状态分别如下枚举类型： 当前共存在三种状态，
- FORCE_INTERFACE（强制接口级）
- APPLICATION_FIRST（应用级优先）
- FORCE_APPLICATION（强制应用级）

我们可以看到默认情况下都会走APPLICATION_FIRST（应用级优先）的策略

```java
public void doMigrate(MigrationRule rule) {
    lock.lock();
    try {
        if (migrationInvoker instanceof ServiceDiscoveryMigrationInvoker) {
            refreshInvoker(MigrationStep.FORCE_APPLICATION, 1.0f, rule);
            return;
        }

        // initial step : APPLICATION_FIRST
        MigrationStep step = MigrationStep.APPLICATION_FIRST;
        float threshold = -1f;

        try {
            step = rule.getStep(consumerURL);
            threshold = rule.getThreshold(consumerURL);
        } catch (Exception e) {
            logger.error(
                    REGISTRY_NO_PARAMETERS_URL,
                    "",
                    "",
                    "Failed to get step and threshold info from rule: " + rule,
                    e);
        }

        if (refreshInvoker(step, threshold, rule)) {
            // refresh success, update rule
            setMigrationRule(rule);
        }
    } finally {
        lock.unlock();
    }
}
```

```java
private boolean refreshInvoker(MigrationStep step, Float threshold, MigrationRule newRule) {
    if (step == null || threshold == null) {
        throw new IllegalStateException("Step or threshold of migration rule cannot be null");
    }
    MigrationStep originStep = currentStep;

    if ((currentStep == null || currentStep != step) || !currentThreshold.equals(threshold)) {
        boolean success = true;
        switch (step) {
            case APPLICATION_FIRST:
                migrationInvoker.migrateToApplicationFirstInvoker(newRule);
                break;
            case FORCE_APPLICATION:
                success = migrationInvoker.migrateToForceApplicationInvoker(newRule);
                break;
            case FORCE_INTERFACE:
            default:
                success = migrationInvoker.migrateToForceInterfaceInvoker(newRule);
        }

        if (success) {
            setCurrentStepAndThreshold(step, threshold);
            logger.info(
                    "Succeed Migrated to " + step + " mode. Service Name: " + consumerURL.getDisplayServiceKey());
            report(step, originStep, "true");
        } else {
            // migrate failed, do not save new step and rule
            logger.warn(
                    INTERNAL_ERROR,
                    "unknown error in registry module",
                    "",
                    "Migrate to " + step + " mode failed. Probably not satisfy the threshold you set " + threshold
                            + ". Please try re-publish configuration if you still after check.");
            report(step, originStep, "false");
        }

        return success;
    }
    // ignore if step is same with previous, will continue override rule for MigrationInvoker
    return true;
}
```

```java
@Override
    // ...
public void migrateToApplicationFirstInvoker(MigrationRule newRule) {
    CountDownLatch latch = new CountDownLatch(0);
    refreshInterfaceInvoker(latch);
    refreshServiceDiscoveryInvoker(latch);

    // directly calculate preferred invoker, will not wait until address notify
        // ...
    calcPreferredInvoker(newRule);
}
```

```java
protected void refreshInterfaceInvoker(CountDownLatch latch) {
    clearListener(invoker);
    if (needRefresh(invoker)) {
        if (logger.isDebugEnabled()) {
            logger.debug("Re-subscribing interface addresses for interface " + type.getName());
        }

        if (invoker != null) {
            invoker.destroy();
        }
        invoker = registryProtocol.getInvoker(cluster, registry, type, url);
    }
    setListener(invoker, () -> {
        latch.countDown();
        if (reportService.hasReporter()) {
            reportService.reportConsumptionStatus(reportService.createConsumptionReport(
                    consumerUrl.getServiceInterface(),
                    consumerUrl.getVersion(),
                    consumerUrl.getGroup(),
                    "interface"));
        }
        if (step == APPLICATION_FIRST) {
            calcPreferredInvoker(rule);
        }
    });
}
```

```java
protected void refreshServiceDiscoveryInvoker(CountDownLatch latch) {
    clearListener(serviceDiscoveryInvoker);
    if (needRefresh(serviceDiscoveryInvoker)) {
        if (logger.isDebugEnabled()) {
            logger.debug("Re-subscribing instance addresses, current interface " + type.getName());
        }

        if (serviceDiscoveryInvoker != null) {
            serviceDiscoveryInvoker.destroy();
        }
        serviceDiscoveryInvoker = registryProtocol.getServiceDiscoveryInvoker(cluster, registry, type, url);
    }
    setListener(serviceDiscoveryInvoker, () -> {
        latch.countDown();
        if (reportService.hasReporter()) {
            reportService.reportConsumptionStatus(reportService.createConsumptionReport(
                    consumerUrl.getServiceInterface(), consumerUrl.getVersion(), consumerUrl.getGroup(), "app"));
        }
        if (step == APPLICATION_FIRST) {
            calcPreferredInvoker(rule);
        }
    });
}
```

currentAvailableInvoker 是后期服务调用使用的 Invoker 对象

```java
private synchronized void calcPreferredInvoker(MigrationRule migrationRule) {
    if (serviceDiscoveryInvoker == null || invoker == null) {
        return;
    }
    Set<MigrationAddressComparator> detectors = ScopeModelUtil.getApplicationModel(
                    consumerUrl == null ? null : consumerUrl.getScopeModel())
            .getExtensionLoader(MigrationAddressComparator.class)
            .getSupportedExtensionInstances();
    if (CollectionUtils.isNotEmpty(detectors)) {
        // pick preferred invoker
        // the real invoker choice in invocation will be affected by promotion
        if (detectors.stream()
                .allMatch(
                        comparator -> comparator.shouldMigrate(serviceDiscoveryInvoker, invoker, migrationRule))) {
            this.currentAvailableInvoker = serviceDiscoveryInvoker;
        } else {
            this.currentAvailableInvoker = invoker;
        }
    }
}
```

消费端其实只有两件事：把 `ReferenceConfig` 装配成一个 `Invoker`，以及每次调用时在 Cluster 内部完成「过滤 + 选一」。把这两件事混在一起讲，是读消费端源码最常见的混乱来源。

<div style="text-align: center;">

![消费端装配链与调用链](./img/dubbo-consumer-ref.svg)

</div>

<p style="text-align: center;">图 1. 消费端装配链与调用链：左列是装配（只跑一次），右列说明三条引用路径与超时、check 三件事。</p>

- 装配之后 `ref` 是代理对象，`invoker` 才是调用入口；代理只负责把方法调用翻译成 `RpcInvocation`。
- `Router` 在 `Directory` 内部，`LoadBalance` 在 `Cluster` 内部——过滤在前、选一在后，反过来不成立。
- `check=false` 不会让装配变简单，它只是把「提供者是否存在」的校验推迟到首次调用。

## Consumer-Side Extension Point Overview

消费端一次调用会依次穿过 `ClusterFilter` → `Cluster` → `Router` → `LoadBalance` → `Filter` 五类扩展点。下面是 3.3.6 各自注册的全部实现，按调用顺序排列。

### Cluster (Cluster Fault Tolerance)

`Cluster` 扩展点共 **11 个**，`@SPI` 默认值是 `failover`（`Cluster.java`）：

```properties
# dubbo-cluster/src/main/resources/META-INF/dubbo/internal/org.apache.dubbo.rpc.cluster.Cluster
mock=org.apache.dubbo.rpc.cluster.support.wrapper.MockClusterWrapper
scope=org.apache.dubbo.rpc.cluster.support.wrapper.ScopeClusterWrapper
failover=org.apache.dubbo.rpc.cluster.support.FailoverCluster
failfast=org.apache.dubbo.rpc.cluster.support.FailfastCluster
failsafe=org.apache.dubbo.rpc.cluster.support.FailsafeCluster
failback=org.apache.dubbo.rpc.cluster.support.FailbackCluster
forking=org.apache.dubbo.rpc.cluster.support.ForkingCluster
available=org.apache.dubbo.rpc.cluster.support.AvailableCluster
mergeable=org.apache.dubbo.rpc.cluster.support.MergeableCluster
broadcast=org.apache.dubbo.rpc.cluster.support.BroadcastCluster
zone-aware=org.apache.dubbo.rpc.cluster.support.registry.ZoneAwareCluster
```

前两个（`mock` / `scope`）是 `MockClusterWrapper` / `ScopeClusterWrapper` 这类**包装器**（源码中并无 `ClusterWrapper` 这个类），只包一层不改变行为；其余是真正的容错策略。

> [!WARNING]
>
> **清单里没有 `migration`。** 全库 grep `migration` 只命中 `dubbo-registry-api` 的 `registry.client.migration` 包，与 `Cluster` 扩展点无关。`MigrationInvoker` 是 `MigrationClusterInvoker` 的实现，由 `RegistryProtocol.doRefer()`内部经 `getMigrationInvoker(...)` 创建，**不是一个 Cluster 扩展名**。
>
> 同样**不存在 `FailZoneAwareCluster` 与 `HealthCheckCluster`**（全仓 0 命中）。3.3.6 的区域容错只有 `zone-aware` 一项，且 `ZoneAwareCluster` 已极简化：`doJoin` 只返回 `new ZoneAwareClusterInvoker<>(directory)`（`ZoneAwareCluster.java`），无 `@Activate`、无自定义 `doInvoke`，真实逻辑全在 `ZoneAwareClusterInvoker` 内。

### ClusterFilter (Before Address Selection)

消费端选址**前**的拦截器，只有 4 个：

```properties
# dubbo-cluster/src/main/resources/META-INF/dubbo/internal/org.apache.dubbo.rpc.cluster.filter.ClusterFilter
consumercontext=org.apache.dubbo.rpc.cluster.filter.support.ConsumerContextFilter
consumer-classloader=org.apache.dubbo.rpc.cluster.filter.support.ConsumerClassLoaderFilter
router-snapshot=org.apache.dubbo.rpc.cluster.router.RouterSnapshotFilter
metricsConsumerFilter=org.apache.dubbo.rpc.cluster.filter.support.MetricsConsumerFilter
```

另外 `dubbo-cluster` 还往**普通的 `Filter`** 扩展点里塞了一个，注意扩展名带 `callback-` 前缀以免混淆：

```properties
# dubbo-cluster/src/main/resources/META-INF/dubbo/internal/org.apache.dubbo.rpc.Filter
callback-consumer-context=org.apache.dubbo.rpc.cluster.filter.support.CallbackConsumerContextFilter
```

### Filter (After Address Selection)

`dubbo-rpc-api` 注册 18 个 `Filter`，完整清单与order 值见 [Filter](/docs/CS/Framework/Dubbo/Filter.md?id=built-in-filter-list)。

### Router (Address Selection)

3.3.6 加载的是旧接口 `org.apache.dubbo.rpc.cluster.Router`（扩展名含 `condition` / `tag` / `script` 等）。`StateRouter` **不是独立 SPI**——没有 `META-INF/dubbo/internal/org.apache.dubbo.rpc.cluster.router.state.StateRouter` 文件，它是框架内部协作接口，由 `SingleRouterChain` 的 `StateRouter` 链表调用。**自定义路由仍应实现 `Router`**，详细形态见 [Router](/docs/CS/Framework/Dubbo/Router.md)。

### LoadBalance (Select One)

6 个扩展名（`random` / `roundrobin` / `leastactive` / `consistenthash` / `shortestresponse` / `adaptive`），见 [LoadBalance](/docs/CS/Framework/Dubbo/LoadBalance.md?id=extension-point-list)。

## Filter

拦截器可以实现服务提供方和服务消费方调用过程拦截，Dubbo 本身的大多功能均基于此扩展点实现，每次远程方法执行，该拦截都会被执行，请注意对性能的影响。 
其中在消费端侧，`ClusterFilter` 用于选址前的拦截和 `Filter` 用于选址后的拦截。如无特殊需要使用 `ClusterFilter` 进行扩展拦截，以提高性能

在 Dubbo 3 中，`Filter` 和 `ClusterFilter` 的接口签名被统一抽象到 `BaseFilter` 中，开发者可以分别实现 `Filter` 或 `ClusterFilter` 的接口来实现自己的拦截器。
如果需要拦截返回状态，可以直接实现 `BaseFilter.Listener` 的接口，Dubbo 将自动识别，并进行调用

> [!NOTE]
>
> **`FilterChainBuilder` 与 `DefaultFilterChainBuilder` 都在 `dubbo-cluster`**，不在 `dubbo-rpc-api`：
> - `dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/filter/FilterChainBuilder.java`（接口）
> - `dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/filter/DefaultFilterChainBuilder.java`（实现）
>
> 调用方是 `ProtocolFilterWrapper` 与 `AbstractCluster`。链的组装细节见 [Filter](/docs/CS/Framework/Dubbo/Filter.md?id=buildinvokerchain)。

```java
package org.apache.dubbo.rpc;

public interface BaseFilter {
// ...
    Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException;
    // ...
    interface Listener {
    // ...
        void onResponse(Result appResponse, Invoker<?> invoker, Invocation invocation);
        // ...
        void onError(Throwable t, Invoker<?> invoker, Invocation invocation);
    }
}
```

```java
package org.apache.dubbo.rpc;
// ...
@SPI(scope = ExtensionScope.MODULE)
public interface Filter extends BaseFilter {}
```

```java
package org.apache.dubbo.rpc.cluster.filter;
// ...
@SPI(scope = ExtensionScope.MODULE)
public interface ClusterFilter extends BaseFilter {}
```

特别的，如果需要在 Consumer 侧生效 `Filter` 或 `ClusterFilter`，需要增加 `@Activate` 注解，并且需要指定 `group` 的值为 `consumer`。

@Activate(group = CommonConstants.CONSUMER)

如果需要在 Provider 侧生效 `Filter` 或 `ClusterFilter`，需要增加 `@Activate` 注解，并且需要指定 `group` 的值为 `provider`。

@Activate(group = CommonConstants.PROVIDER)

路由选址提供从多个服务提供方中选择**一批**满足条件的目标提供方进行调用的能力。 Dubbo 的路由主要需要实现 3 个接口，分别是负责每次调用筛选的 `route` 方法，负责地址推送后缓存的 `notify` 方法，以及销毁路由的 `stop` 方法。 在 Dubbo 3 中推荐实现 `StateRouter` 接口，能够提供高性能的路由选址方式

> [!WARNING]
>
> 上句「推荐实现 `StateRouter`」在 3.3.6 语境下需要谨慎：`StateRouter` **不是 SPI 扩展点**（无对应 `META-INF/dubbo` 注册文件），由框架内部的 `Router` 适配器调用。**自定义路由应该实现 `Router`**。`StateRouter` 的价值在于高性能的 `BitList` 运算，由框架内置路由（条件 / 标签）使用。

```java
package org.apache.dubbo.rpc.cluster.router.state;
// ...
public interface StateRouter<T> {
// ...
BitList<Invoker<T>> route(
        BitList<Invoker<T>> invokers,
        URL url,
        Invocation invocation,
        boolean needToPrintMessage,
        Holder<RouterSnapshotNode<T>> nodeHolder)
        throws RpcException;
```

```java
package org.apache.dubbo.rpc.cluster;
// ...
public interface Router extends Comparable<Router> {
// ...
default <T> List<Invoker<T>> route(List<Invoker<T>> invokers, URL url, Invocation invocation) throws RpcException {
    return null;
}
```

集群规则提供在有多个服务提供方时进行结果聚合、容错等能力

```java
package org.apache.dubbo.rpc.cluster.support;
// ...
public abstract class AbstractClusterInvoker<T> implements ClusterInvoker<T> {
// ...
protected abstract Result doInvoke(Invocation invocation, List<Invoker<T>> invokers, LoadBalance loadbalance)
        throws RpcException;
```

负载均衡提供从多个服务提供方中选择**一个**目标提供方进行调用的能力。

```java
package org.apache.dubbo.rpc.cluster;
// ...
public interface LoadBalance {
// ...
    <T> Invoker<T> select(List<Invoker<T>> invokers, URL url, Invocation invocation) throws RpcException;
}
```

## Timeout

> [!WARNING]
>
> **超时判定不在 `TimeoutFilter` 里，而在客户端的 `DefaultFuture.TimeoutCheckTask`。** 3.3.6 的 `TimeoutFilter.invoke` 是**直接透传**（`TimeoutFilter.java`），它只在 `onResponse` 里检查 `TIME_COUNTDOWN_KEY` 附件并打warn 日志，`onError` 是空实现。也就是说：**Filter 侧只负责「事后报个警」，真正判超时、构造失败响应、通知调用方的是下面这套 `DefaultFuture` 机制。**
>
> `TimeoutFilter` 挂在 **Provider 端**（`@Activate(group = PROVIDER)`），所以这个 warn 日志是服务端打的，跟消费端感知到的超时不是一回事。

```java
public static DefaultFuture newFuture(Channel channel, Request request, int timeout, ExecutorService executor) {
    final DefaultFuture future = new DefaultFuture(channel, request, timeout);
    future.setExecutor(executor);
    // timeout check
    timeoutCheck(future);
    return future;
}
```

TimeoutCheckTask

无论是何种调用，都会经过这个定时器的检测，**超时即调用失败，一次 RPC 调用的失败，必须以客户端收到失败响应为准*

```java
private static class TimeoutCheckTask implements TimerTask {

    private final Long requestID;

    TimeoutCheckTask(Long requestID) {
        this.requestID = requestID;
    }

    @Override
    public void run(Timeout timeout) {
        DefaultFuture future = DefaultFuture.getFuture(requestID);
        if (future == null || future.isDone()) {
            return;
        }

        ExecutorService executor = future.getExecutor();
        if (executor != null && !executor.isShutdown()) {
            // ...
                executor.execute(() -> notifyTimeout(future));
                    // ...
        } else {
            notifyTimeout(future);
        }
    }

    private void notifyTimeout(DefaultFuture future) {
        // create exception response.
        Response timeoutResponse = new Response(future.getId());
        // set timeout status.
        timeoutResponse.setStatus(future.isSent() ? Response.SERVER_TIMEOUT : Response.CLIENT_TIMEOUT);
        timeoutResponse.setErrorMessage(future.getTimeoutMessage(true));
        // handle response.
        DefaultFuture.received(future.getChannel(), timeoutResponse, true);
    }
}
```

header

```java
final class HeaderExchangeChannel implements ExchangeChannel {
// ...
    @Override
    // ...
    public CompletableFuture<Object> request(Object request, int timeout, ExecutorService executor)
            throws RemotingException {
        if (closed) {
            throw new RemotingException(
                    this.getLocalAddress(),
                    null,
                    "Failed to send request " + request + ", cause: The channel " + this + " is closed!");
        }
        Request req;
        if (request instanceof Request) {
            req = (Request) request;
        } else {
            // create request.
            req = new Request();
            req.setVersion(Version.getProtocolVersion());
            req.setTwoWay(true);
            req.setData(request);
        }
        DefaultFuture future = DefaultFuture.newFuture(channel, req, timeout, executor);
        try {
            channel.send(req);
        } catch (RemotingException e) {
            future.cancel();
            throw e;
        }
        return future;
    }
    // ...
    }
```

heart

```java
public class HeaderExchangeClient implements ExchangeClient {

    private final Client client;
    private final ExchangeChannel channel;

    public static GlobalResourceInitializer<HashedWheelTimer> IDLE_CHECK_TIMER = new GlobalResourceInitializer<>(
            () -> new HashedWheelTimer(
                    new NamedThreadFactory("dubbo-client-heartbeat-reconnect", true),
                    1,
                    TimeUnit.SECONDS,
                    TICKS_PER_WHEEL),
            HashedWheelTimer::stop);

    private ReconnectTimerTask reconnectTimerTask;
    private HeartbeatTimerTask heartBeatTimerTask;
    private final int idleTimeout;

    public HeaderExchangeClient(Client client, boolean startTimer) {
        Assert.notNull(client, "Client can't be null");
        this.client = client;
        this.channel = new HeaderExchangeChannel(client);

        if (startTimer) {
            URL url = client.getUrl();
            idleTimeout = getIdleTimeout(url);
            startReconnectTask(url);
            startHeartBeatTask(url);
        } else {
            idleTimeout = 0;
        }
    }
    // ...
    }
```

`HeaderExchangeServer` 服务端同样开起了定时器，服务端的逻辑和客户端几乎一致

```java
public class HeaderExchangeServer implements ExchangeServer {

    protected final ErrorTypeAwareLogger logger = LoggerFactory.getErrorTypeAwareLogger(getClass());

    private final RemotingServer server;

    private final AtomicBoolean closed = new AtomicBoolean(false);

    public static GlobalResourceInitializer<HashedWheelTimer> IDLE_CHECK_TIMER = new GlobalResourceInitializer<>(
            () -> new HashedWheelTimer(
                    new NamedThreadFactory("dubbo-server-idleCheck", true), 1, TimeUnit.SECONDS, TICKS_PER_WHEEL),
            HashedWheelTimer::stop);

    private CloseTimerTask closeTimer;

    public HeaderExchangeServer(RemotingServer server) {
        Assert.notNull(server, "server == null");
        this.server = server;
        startIdleCheckTask(getUrl());
    }
    // ...
    }
```

> Dubbo 在早期版本版本中使用的是 schedule 方案，在 2.7.x 中替换成了 HashedWheelTimer。

开启了两个定时器： `HeartbeatTimerTask`，`ReconnectTimerTask`

1. `HeartbeatTimerTask` 主要用于定时发送心跳请求

2. `ReconnectTimerTask` 主要用于心跳失败之后处理重连，断连的逻辑

```java
private void startHeartBeatTask(URL url) {
    if (!client.canHandleIdle()) {
        int heartbeat = getHeartbeat(url);
        long heartbeatTick = calculateLeastDuration(heartbeat);
        heartBeatTimerTask = new HeartbeatTimerTask(
                () -> Collections.singleton(this), IDLE_CHECK_TIMER.get(), heartbeatTick, heartbeat);
    }
}

private void startReconnectTask(URL url) {
    if (shouldReconnect(url)) {
        long heartbeatTimeoutTick = calculateLeastDuration(idleTimeout);
        reconnectTimerTask = new ReconnectTimerTask(
                () -> Collections.singleton(this),
                IDLE_CHECK_TIMER.get(),
                calculateReconnectDuration(url, heartbeatTimeoutTick),
                idleTimeout);
    }
}
```

### HeartbeatTimerTask

> [!NOTE]
>
> `HeartbeatTimerTask` 属于 **`dubbo-remoting-api`**，不在 `dubbo-rpc-api`：
> `dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/exchange/support/header/HeartbeatTimerTask.java`
>
> 宿主 `HeaderExchangeClient` / `HeaderExchangeServer` 也在同一个 `exchange/support/header` 包下，`exchange` 层与 `HeaderExchange*` 的完整指路见 [remoting](/docs/CS/Framework/Dubbo/remoting.md?id=exchange-layer-and-new-modules-in-336)。

```java
public class HeartbeatTimerTask extends AbstractTimerTask {

    private static final ErrorTypeAwareLogger logger = LoggerFactory.getErrorTypeAwareLogger(HeartbeatTimerTask.class);

    private final int heartbeat;

    HeartbeatTimerTask(
            ChannelProvider channelProvider, HashedWheelTimer hashedWheelTimer, Long heartbeatTick, int heartbeat) {
        super(channelProvider, hashedWheelTimer, heartbeatTick);
        this.heartbeat = heartbeat;
        // ...
    }

    @Override
    protected void doTask(Channel channel) {
        try {
            Long lastRead = lastRead(channel);
            Long lastWrite = lastWrite(channel);
            Long now = now();
            if ((lastRead != null && now - lastRead > heartbeat)
                    || (lastWrite != null && now - lastWrite > heartbeat)) {
                Request req = new Request();
                req.setVersion(Version.getProtocolVersion());
                req.setTwoWay(true);
                req.setEvent(HEARTBEAT_EVENT);
                channel.send(req);
                if (logger.isDebugEnabled()) {
                    logger.debug("Send heartbeat to remote channel " + channel.getRemoteAddress()
                            + ", cause: The channel has no data-transmission exceeds a heartbeat period: "
                            + heartbeat + "ms");
                }
            }
        } catch (Throwable t) {
            logger.warn(
                    TRANSPORT_FAILED_RESPONSE,
                    "",
                    "",
                    "Exception when heartbeat to remote channel " + channel.getRemoteAddress(),
                    t);
        }
    }
}
```

**Dubbo 采取的是双向心跳设计**，即服务端会向客户端发送心跳，客户端也会向服务端发送心跳，接收的一方更新 lastRead 字段，发送的一方更新 lastWrite 字段，超过心跳间隙的时间，便发送心跳请求给对端。这里的 lastRead/lastWrite 同样会被同一个通道上的普通调用更新，通过更新这两个字段，实现了只在连接空闲时才会真正发送空闲报文的机制

Dubbo 对于建立的每一个连接，同时在客户端和服务端开启了 2 个定时器，一个用于定时发送心跳，一个用于定时重连、断连，执行的频率均为各自检测周期的 1/3。定时发送心跳的任务负责在连接空闲时，向对端发送心跳包。定时重连、断连的任务负责检测 lastRead 是否在超时周期内仍未被更新，如果判定为超时，客户端处理的逻辑是重连，服务端则采取断连的措施

多注册中心的消费 是将每个注册中心封装成单独的 Invoker 再通过 StaticDirectory 保存所有的 Invoker 最终通过 Cluster 合并成一个 Invoker

## Three Reference Paths in createProxy

`createProxy(Map)`（`ReferenceConfig.java`）在确定 `urls` 列表时走三条互斥路径。入口先调用 `meshModeHandleUrl`，再二选一：

```java
meshModeHandleUrl(referenceParameters);

if (StringUtils.isNotEmpty(url)) {
    // user specified URL, could be peer-to-peer address, or register center's address.
    parseUrl(referenceParameters);
} else {
    // if protocols not in jvm checkRegistry
    aggregateUrlFromRegistry(referenceParameters);
}
createInvoker();
```

`getProxy(invoker, ProtocolUtils.isGeneric(generic))` 始终在末尾执行，把最终 `invoker` 包成用户侧 proxy。

### 1. meshModeHandleUrl — Mesh 模式

仅当 `MESH_ENABLE=true` 时生效，由 `checkMeshConfig` 把关（`ReferenceConfig.java`）；若用户已显式指定 `url`，直接跳过。否则以 `providedBy`（K8S Service 名）+ pod 命名空间 + 集群域拼出一条 `tri://` 直连 URL：

```java
// In mesh mode, providedBy equals K8S Service name.
String providedBy = referenceParameters.get(PROVIDED_BY);
// cluster_domain default is 'cluster.local',generally unchanged.
String clusterDomain =
        Optional.ofNullable(System.getenv(CLUSTER_DOMAIN)).orElse(DEFAULT_CLUSTER_DOMAIN);
// By VirtualService and DestinationRule, envoy will generate a new route rule,such as
// 'demo.default.svc.cluster.local:80',the default port is 80.
Integer meshPort = Optional.ofNullable(getProviderPort()).orElse(DEFAULT_MESH_PORT);
// DubboReference default is -1, process it.
meshPort = meshPort > -1 ? meshPort : DEFAULT_MESH_PORT;
// get mesh url.
url = TRIPLE + "://" + providedBy + "." + podNamespace + SVC + clusterDomain + ":" + meshPort;
```

关键点：`checkMeshConfig` 在非 mesh 时**强制 `UNLOAD_CLUSTER_RELATED=false`**，且 mesh 模式必须配置 `triple` 协议与 `providedBy`，否则 `IllegalStateException`。

### 2. parseUrl — 用户直连 URL

`url` 非空时进入。注意分隔符是**分号 `;`**，不是逗号——由 `SEMICOLON_SPLIT_PATTERN = Pattern.compile("\\s*[;]+\\s*")` 定义（`CommonConstants.java`）：

```java
private void parseUrl(Map<String, String> referenceParameters) {
    String[] us = SEMICOLON_SPLIT_PATTERN.split(url);
    if (ArrayUtils.isNotEmpty(us)) {
        for (String u : us) {
            URL url = URL.valueOf(u);
            if (StringUtils.isEmpty(url.getPath())) {
                url = url.setPath(interfaceName);
            }
            url = url.setScopeModel(getScopeModel());
            url = url.setServiceModel(consumerModel);
            if (UrlUtils.isRegistry(url)) {
                urls.add(url.putAttribute(REFER_KEY, referenceParameters));
            } else {
                URL peerUrl = getScopeModel()
                        .getApplicationModel()
                        .getBeanFactory()
                        .getBean(ClusterUtils.class)
                        .mergeUrl(url, referenceParameters);
                peerUrl = peerUrl.putAttribute(PEER_KEY, true);
                urls.add(peerUrl);
            }
        }
    }
}
```

决策：`url` 可能是 `registry://`（注册中心直连地址，识别靠 `UrlUtils.isRegistry`）或普通 peer 地址；peer 会用 `ClusterUtils.mergeUrl` 把 `referenceParameters` 合并进去并打 `PEER_KEY=true`。多地址被逐个塞进 `urls`，后续 `createInvoker` 走「多 url」分支。

### 3. aggregateUrlFromRegistry — 注册中心聚合

`url` 为空时进入，从 `config` 拼出注册中心 URL（注意：这里拿的是 `registry://` 注册中心地址，真正的 provider 地址是在 `protocolSPI.refer(registryUrl)` → `RegistryProtocol.doRefer` 订阅时才拉到的，不在本方法内）：

```java
private void aggregateUrlFromRegistry(Map<String, String> referenceParameters) {
    checkRegistry();
    List<URL> us = ConfigValidationUtils.loadRegistries(this, false);
    if (CollectionUtils.isNotEmpty(us)) {
        for (URL u : us) {
            URL monitorUrl = ConfigValidationUtils.loadMonitor(this, u);
            if (monitorUrl != null) {
                u = u.putAttribute(MONITOR_KEY, monitorUrl);
            }
            u = u.setScopeModel(getScopeModel());
            u = u.setServiceModel(consumerModel);
            if (isInjvm() != null && isInjvm()) {
                u = u.addParameter(LOCAL_PROTOCOL, true);
            }
            urls.add(u.putAttribute(REFER_KEY, referenceParameters));
        }
    }
    if (urls.isEmpty() && shouldJvmRefer(referenceParameters)) {
        URL injvmUrl = new URL(LOCAL_PROTOCOL, LOCALHOST_VALUE, 0, interfaceClass.getName())
                .addParameters(referenceParameters);
        injvmUrl = injvmUrl.setScopeModel(getScopeModel());
        injvmUrl = injvmUrl.setServiceModel(consumerModel);
        urls.add(injvmUrl.putAttribute(REFER_KEY, referenceParameters));
    }
    if (urls.isEmpty()) {
        throw new IllegalStateException("No such any registry to reference " + interfaceName + " on the consumer "
                + NetUtils.getLocalHost() + " use dubbo version "
                + Version.getVersion()
                + ", please config <dubbo:registry address=\"...\" /> to your spring config.");
    }
}
```

`urls` 里**混合**了 `registry://` 与 `injvm://` 两种情况；`createInvoker` 靠 `UrlUtils.isRegistry(url)` 区分处理。

### createInvoker 三分支决策

已有骨架（`ReferenceConfig.java`）的盲区在于「何时套 `Cluster` / 何时构建 ClusterFilter 链」：

| `urls` 形态 | 分支 | Cluster 包裹 | 构建 ClusterFilter 链（`buildFilterChain`） |
| :--- | :--- | :--- | :--- |
| size == 1 且非 `registry://` | 直连单个 | `Cluster.join(StaticDirectory, true)` | 是（`true`） |
| size == 1 且为 `registry://` | 注册中心单点 | **不**套 Cluster（订阅/`Directory` 在 `RegistryProtocol` 内建） | 否 |
| size > 1 且存在 `registry://` | 多注册中心 | `ZoneAwareCluster.join(StaticDirectory, false)` | **否**（`false`，呼应 [Pitfall 10](/docs/CS/Framework/Dubbo/Consumer.md?id=pitfall-list)） |
| size > 1 全为直连 | 多直连 | `Cluster.join(StaticDirectory, true)` | 是（`true`） |

即：单注册中心直连/多直连走 `Cluster.DEFAULT`（failover）+ `StaticDirectory` 并构建 ClusterFilter 链；多注册中心订阅默认 `zone-aware` 且 `wrap=false` **不建** ClusterFilter 链；单 `registry://` 根本不进 `Cluster`，由 `RegistryDirectory` 承载路由。

## Startup Check: check Parameter

消费端 `check` 参数控制**启动时是否要求 provider 必须在线**。默认行为由 `shouldCheck()` 决定：

```java
public boolean shouldCheck() {
    checkDefault();
    Boolean shouldCheck = isCheck();
    if (shouldCheck == null && getConsumer() != null) {
        shouldCheck = getConsumer().isCheck();
    }
    if (shouldCheck == null) {
        // default true
        shouldCheck = true;
    }
    return shouldCheck;
}
```

> [!NOTE]
>
> 全仓 `grep DEFAULT_CHECK` 结果为 **0**——默认 `true` 是 `shouldCheck()` 里硬编码的字面量，并未定义为 `DEFAULT_CHECK` 常量（任务假设不成立）。优先级：`ReferenceConfig.check` → `ConsumerConfig.check` → 默认 `true`。

`init(check)` 在 `check=true` 时调用 `checkInvokerAvailable(0)`（`ReferenceConfig.java`）；`check=false` 时整段跳过（`init()` 也默认传 `true`，`ReferenceConfig.java`）。`checkInvokerAvailable` 的真实逻辑：

```java
private void checkInvokerAvailable(long timeout) throws IllegalStateException {
    if (!shouldCheck()) {
        return;
    }
    boolean available = invoker.isAvailable();
    if (available) {
        return;
    }

    long startTime = System.currentTimeMillis();
    long checkDeadline = startTime + timeout;
    do {
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            break;
        }
        available = invoker.isAvailable();
    } while (!available && checkDeadline > System.currentTimeMillis());
    logger.warn(
            LoggerCodeConstants.REGISTRY_EMPTY_ADDRESS,
            "",
            "",
            "Check reference of [" + getUniqueServiceName() + "] failed very beginning. " + "After "
                    + (System.currentTimeMillis() - startTime) + "ms reties, finally "
                    + (available ? "succeed" : "failed")
                    + ".");
    if (!available) {
        // 2-2 - No provider available.

        IllegalStateException illegalStateException =
                new IllegalStateException("Failed to check the status of the service "
                        + interfaceName
                        + ". No provider available for the service "
                        + (group == null ? "" : group + "/")
                        + interfaceName + (version == null ? "" : ":" + version)
                        + " from the url "
                        + invoker.getUrl()
                        + " to the consumer "
                        + NetUtils.getLocalHost() + " use dubbo version " + Version.getVersion());

        logger.error(
                CLUSTER_NO_VALID_PROVIDER,
                "provider not started",
                "",
                "No provider available.",
                illegalStateException);

        throw illegalStateException;
    }
}
```

| `check` 取值 | 启动时 provider 离线 | 调用时 provider 离线 |
| :--- | :--- | :--- |
| `true`（默认） | `checkInvokerAvailable` 抛 `IllegalStateException("No provider available")`，**应用启动失败** | 正常走容错（failover 重试等） |
| `false` | 仅 `logger.warn`，**启动成功**，延迟到首次调用才暴露问题 | 同左 |

## Full Consumer Invoker Call Chain

从 `proxyFactory.getProxy(invoker)` 得到 proxy，到真正发出网络的完整链路如下（← 表示一次 `invoke` 调用方向）：

```
proxy (AbstractProxyFactory.getProxy)
  │  invoke
  ▼
ClusterFilter 链  ← AbstractCluster.join 时 buildClusterInvokerChain 构建（group=CONSUMER）
  │  （选址前：Context / ClassLoader / RouterSnapshot / Metrics）
  ▼
MockClusterInvoker（若配置了 mock，由 MockClusterWrapper 包一层）
  ▼
FailoverClusterInvoker / ZoneAwareClusterInvoker（Cluster.join 结果）
  │  list
  ▼
RegistryDirectory.list → StateRouter + Router 过滤出可用 invokers
  │  select
  ▼
LoadBalance.select → 返回单个 Invoker
  ▼
Filter 链  ← ProtocolFilterWrapper.refer 时 buildInvokerChain 构建（group=CONSUMER）
  │  （选址后：Consumer 侧 Filter）
  ▼
ListenerInvokerWrapper（ProtocolListenerWrapper.refer 包裹，若有 InvokerListener）
  ▼
DubboInvoker / TripleInvoker → ExchangeClient.request → 网络（DefaultFuture 等待响应）
```

两条链由**不同阶段**的两个构建者生成，易混淆：

```java
private <T> Invoker<T> buildClusterInterceptors(AbstractClusterInvoker<T> clusterInvoker) {
    AbstractClusterInvoker<T> last = buildInterceptorInvoker(new ClusterFilterInvoker<>(clusterInvoker));

    if (Boolean.parseBoolean(ConfigurationUtils.getProperty(
            clusterInvoker.getDirectory().getConsumerUrl().getScopeModel(),
            CLUSTER_INTERCEPTOR_COMPATIBLE_KEY,
            "false"))) {
        return build27xCompatibleClusterInterceptors(clusterInvoker, last);
    }
    return last;
}
```

```java
@Override
    // ...
public <T> Invoker<T> refer(Class<T> type, URL url) throws RpcException {
    if (UrlUtils.isRegistry(url)) {
        return protocol.refer(type, url);
    }
    FilterChainBuilder builder = getFilterChainBuilder(url);
    return builder.buildInvokerChain(protocol.refer(type, url), REFERENCE_FILTER_KEY, CommonConstants.CONSUMER);
}
```

```java
public interface FilterChainBuilder {
// ...
<T> Invoker<T> buildInvokerChain(final Invoker<T> invoker, String key, String group);
// ...
<T> ClusterInvoker<T> buildClusterInvokerChain(final ClusterInvoker<T> invoker, String key, String group);
```

| 链路环节 | 由谁构建 | 构建阶段（在 createProxy 内的时机） | group / key |
| :--- | :--- | :--- | :--- |
| `ClusterFilter` 链 | `AbstractCluster.join` → `DefaultFilterChainBuilder.buildClusterInvokerChain` | `createInvoker` 中 `Cluster.join(..., true)` 时 | `CONSUMER` / `REFERENCE_FILTER_KEY` |
| `MockClusterInvoker` | `MockClusterWrapper.join` | `Cluster.join` 内部 | — |
| `Filter` 链 | `ProtocolFilterWrapper.refer` → `DefaultFilterChainBuilder.buildInvokerChain` | `createInvoker` 中 `protocolSPI.refer(url)` 时（**早于** `Cluster.join`） | `CONSUMER` / `REFERENCE_FILTER_KEY` |
| `ListenerInvokerWrapper` | `ProtocolListenerWrapper.refer` | 同 `protocolSPI.refer` 阶段 | `INVOKER_LISTENER_KEY` |

> [!WARNING]
>
> 顺序很重要：`createInvoker` 先 `protocolSPI.refer`（建 Filter 链 + `ListenerInvokerWrapper`），再 `Cluster.join`（把前面得到的单个 invoker 包进 `StaticDirectory` 并建 ClusterFilter 链）。因此一次调用**先穿 ClusterFilter（外层，选址前），选址后再穿 Filter（内层，已在每个被选中 invoker 上）**。多注册中心 `zone-aware` 分支 `wrap=false`，ClusterFilter 链不构建（见上表）。

## Generic & Native Stub Reference

### Generic（泛化引用）

`init()` 阶段若 `generic` 为真，把 `interfaceClass` 强制改为 `GenericService`：

```java
if (ProtocolUtils.isGeneric(generic)) {
    if (interfaceClass != null && !interfaceClass.equals(GenericService.class)) {
// ...
    interfaceClass = GenericService.class;
} else {
```

随后 `createProxy` 把这个事实传给 proxy 工厂（注意：传的是 `ProtocolUtils.isGeneric(generic)` 布尔）：

```java
return (T) proxyFactory.getProxy(invoker, ProtocolUtils.isGeneric(generic));
```

泛化的差异完全在 `AbstractProxyFactory.getProxy(invoker, generic=true)` 内（`dubbo-rpc-api`）：除底层真实接口外，额外把 url 里的 `INTERFACE` 真实接口和 `GenericService` 都加进 proxy 的接口集合，使生成的 proxy 同时实现真实接口与 `GenericService`；若真实接口类加载不到，则退化为只实现 `GenericService`（ 的 catch 分支）。

> [!WARNING]
>
> 任务假设的 `GenericProxyFactory` 类在 3.3.6 **不存在**（全仓 0 命中）。泛化差异不在独立工厂，而在 `AbstractProxyFactory.getProxy` 的 `generic` 分支。`proxy=NATIVE_STUB` 分支见下。

### Native Stub（原生 Stub）

`init()` 通过 `getProxy()` 自动探测：若 `interfaceClass` 是 `DubboStub`，则设 `proxy=NATIVE_STUB`（`ReferenceConfig.java`）。该模式下不从 `interfaceClass` 注册，而是走 `StubSuppliers`：

```java
if (CommonConstants.NATIVE_STUB.equals(getProxy())) {
    serviceDescriptor = StubSuppliers.getServiceDescriptor(interfaceName);
    repository.registerService(serviceDescriptor);
    setInterface(serviceDescriptor.getInterfaceName());
                    // ...
}
```

proxy 生成时 `proxyFactory` 被 `StubProxyFactoryWrapper`（`dubbo-rpc-api`，实现 `ProxyFactory`）包裹，它在底层 `proxyFactory.getProxy` 之外再包一层 stub 逻辑（ 调 `proxyFactory.getProxy(invoker, generic)` 后处理）。

### 两者差异对照

| 维度 | Generic | Native Stub |
| :--- | :--- | :--- |
| `init` 中 `interfaceClass` | 被改为 `GenericService.class` | 保持原接口类，`StubSuppliers.getServiceDescriptor` 取描述符 |
| `createProxy` 差异点 | `getProxy(invoker, isGeneric=true)`，proxy 同时实现真实接口 + `GenericService` | `proxy=NATIVE_STUB`，`StubProxyFactoryWrapper` 包裹底层 proxy |
| 类承载 | `AbstractProxyFactory.getProxy` 的 `generic` 分支 | `StubSuppliers` + `StubProxyFactoryWrapper` |

## @DubboReference & ReferenceBean Spring Bridge

Spring 集成侧的桥接类在 3.3.6 **仍然存在**：`ReferenceBean`（`dubbo-config/dubbo-config-spring/.../spring/ReferenceBean.java`，`implements FactoryBean<T>`）是 XML `<dubbo:reference>` 与 `@DubboReference` 注解字段/方法的统一承载 Bean；`@DubboReference` 的具体注入由 `ReferenceAnnotationBeanPostProcessor`（`.../spring/beans/factory/annotation/ReferenceAnnotationBeanPostProcessor.java`）这个 `BeanPostProcessor` 在 bean 初始化阶段扫描并生成 `ReferenceBean`。`ReferenceBean` 最终仍委托回 `ReferenceConfig`（父类）的 `get()` → `init()` → `createProxy()`。

## Mock on Consumer Side

Mock 是消费侧集群容错的最外层包装，由 `Cluster` SPI 的 `mock` 扩展名承载（`Consumer-Side Extension Point Overview` 的 Cluster 清单里 `mock=org.apache.dubbo.rpc.cluster.support.wrapper.MockClusterWrapper`）。它不是独立开关，而是**每一个 Cluster 都被包了一层**——`MockClusterWrapper.join()` 直接 `return new MockClusterInvoker<>(directory, this.cluster.join(...))`（`MockClusterWrapper.java`），无论 `failover` / `failfast` 最终都会经过 `MockClusterInvoker`。

`MockClusterInvoker.invoke()`（`MockClusterInvoker.java`）按 URL 的 `mock` 方法级参数（`MOCK_KEY`）分三态：

| `mock` 取值 | 行为 | 源码分支 |
| :--- | :--- | :--- |
| 空 / `false` | 不 mock，直达真实 `invoker.invoke` |  |
| 以 `force:` 开头（如 `force:return null`） | 强制 mock，完全不发请求 |  走 `doMockInvoke(invocation, null)` |
| 其它（如 `fail:return null`） | 先真实调用，仅当抛**非业务** `RpcException` 或响应带非业务异常时才 mock |  |

关键的「fail-mock」判定：业务异常（`rpcException.isBiz()`）会**原样抛出**而非走 mock，只有网络 / 超时类 `RpcException` 才触发 `doMockInvoke`。

`doMockInvoke`（`MockClusterInvoker.java`）通过 `selectMockInvoker` 选 mock 实现，默认回退到 `org.apache.dubbo.rpc.support.MockInvoker`（`dubbo-rpc-api`）。注意 3.3.6 中 `MockClusterInvoker` 与 `AsyncRpcResult` 一样带 `setFutureWhenSync` 逻辑：同步模式下也会把 `FutureAdapter` 塞进 `RpcContext.getServiceContext().setFuture(...)`，保证 mock 结果与真实调用在 `getCompletableFuture()` 上语义一致。

## Pitfall List

> [!WARNING]
>
> 每一条都对应一个「按旧文档 / 旧直觉写就会出错」的具体后果。

1. **`buildInvokerChain` 在 `dubbo-cluster`，不在 `dubbo-rpc-api`**（`DefaultFilterChainBuilder.java`）。在 rpc 模块里找这个类会找不到。
2. **`HeartbeatTimerTask` 在 `dubbo-remoting-api` 的 `exchange/support/header`**，不在 `dubbo-rpc-api`。
3. **迁移链路在 `org.apache.dubbo.registry.client.migration`**，比 `registry` 多一层 `client`；`MigrationRule` / `MigrationStep` 还在 `.model` 子包下。
4. **`RegistryProtocol.getInvoker(...)` 当前未被使用**——3.3.6 在 `RegistryProtocol.java` 明确标了 `// FIXME, this method is currently not used`。应用级走的是 `getServiceDiscoveryInvoker(...)`。
5. **`ServiceDiscoveryInvoker` 类不存在**。3.3.6 改为 `RegistryProtocol.getServiceDiscoveryInvoker()` 方法 + `ServiceDiscoveryRegistryDirectory` 组合，全仓 `*ServiceDiscovery*Invoker*.java` 只剩 `ServiceDiscoveryMigrationInvoker.java`。
6. **Cluster 扩展名里没有 `migration`**，也没有 `FailZoneAwareCluster` / `HealthCheckCluster`（全仓 0 命中）。区域容错只有 `zone-aware`。
7. **`StateRouter` 不是 SPI 扩展点**（无对应 `META-INF/dubbo` 注册文件）。加载的是 `org.apache.dubbo.rpc.cluster.Router`，自定义路由应实现 `Router` 而非 `StateRouter`。
8. **`TimeoutFilter` 只告警不中断**。它的 `invoke` 直接透传（`TimeoutFilter.java`），且挂在 Provider 端。真正的超时判定与失败构造在客户端 `DefaultFuture.TimeoutCheckTask`。
9. **超时即调用失败，必须以客户端收到失败响应为准**。`TimeoutCheckTask` 主动构造 `Response` 并调 `DefaultFuture.received(...)`，响应状态按 `future.isSent()` 区分 `SERVER_TIMEOUT` / `CLIENT_TIMEOUT`（请求未发出就是客户端超时）。
10. **`Cluster` SPI 默认值是 `failover`**，但**多注册中心订阅时 `createInvoker` 走的是 `zone-aware`**（`Consumer.md` 中 `createInvoker` 的注释「for multi-subscription scenario, use 'zone-aware' policy by default」），并以 `wrap=false` 调用 `join`，不构建 Filter 链。

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Invocation](/docs/CS/Framework/Dubbo/Invocation.md)
- [Filter](/docs/CS/Framework/Dubbo/Filter.md)
- [LoadBalance](/docs/CS/Framework/Dubbo/LoadBalance.md)
- [cluster](/docs/CS/Framework/Dubbo/cluster.md)
- [ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md)

## References

1. [Apache Dubbo 3.3.6 源码（tag dubbo-3.3.6）](https://github.com/apache/dubbo/tree/dubbo-3.3.6)
2. [dubbo-cluster 模块源码](https://github.com/apache/dubbo/tree/dubbo-3.3.6/dubbo-cluster)
3. [dubbo-registry-api 模块源码](https://github.com/apache/dubbo/tree/dubbo-3.3.6/dubbo-registry/dubbo-registry-api)
4. [Dubbo 应用级服务发现官方文档](https://cn.dubbo.apache.org/zh-cn/overview/core-features/service-discovery/application-level/)
5. [Dubbo SPI 扩展点开发指南](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/architecture/dubbo-spi/)

# Dubbo ServiceConfig and ReferenceConfig: From Config to URL

## Introduction

Config 层是十层架构里**仅有的两层 API 之一**（另一层是 Service 层），以 `ServiceConfig`（服务暴露）与 `ReferenceConfig`（服务引用）为中心。它承担的是「把用户的配置意图翻译成 `URL`」这件事——因为 Dubbo 全链路以 URL 为配置总线，Config 层实际上是整个框架的入口翻译器。

本文版本基线：Apache Dubbo **3.3.6**（源码 tag `dubbo-3.3.6`）。本文聚焦**配置对象模型本身**：类归属、ScopeModel 如何沿继承链传播、字段的真实默认值。

- 服务暴露与引用的**完整时序**（`doExportUrls` → `doExportUrlsFor1Protocol` → `RegistryProtocol` → `DubboProtocol#export` → `exportLocal`，以及消费侧 `createProxy`）见 [Start](/docs/CS/Framework/Dubbo/Start.md)。
- 配置来源优先级（七个 `Configuration` 实例）与配置中心启动链路见 [config](/docs/CS/Framework/Dubbo/config.md)。
- 配置对象所属的域模型见 [ScopeModel](/docs/CS/Framework/Dubbo/ScopeModel.md)。

> [!WARNING]
> **第一个必须纠正的定位错误**：`ServiceConfigBase` / `AbstractInterfaceConfig` / `AbstractServiceConfig` **不在 `dubbo-config-api`，而在 `dubbo-common`**（`dubbo-common/src/main/java/org/apache/dubbo/config/`）。`dubbo-config/dubbo-config-api` 下只有 `ServiceConfig`、`ReferenceConfig`、`ServiceListener` 等少数类。绝大多数「服务级」配置字段（version / group / delay / weight / executes / warmup / token …）声明在 `AbstractServiceConfig`，而不是 `ServiceConfig`。

## Config Class Hierarchy

| 类 | 文件位置 |
| :--- | :--- |
| `AbstractConfig` | `dubbo-common/.../config/AbstractConfig.java` |
| `AbstractMethodConfig` | `dubbo-common/.../config/AbstractMethodConfig.java` |
| `AbstractInterfaceConfig` | `dubbo-common/.../config/AbstractInterfaceConfig.java` |
| `AbstractServiceConfig` | `dubbo-common/.../config/AbstractServiceConfig.java` |
| `AbstractReferenceConfig` | `dubbo-common/.../config/AbstractReferenceConfig.java` |
| `ServiceConfigBase` | `dubbo-common/.../config/ServiceConfigBase.java` |
| `ReferenceConfigBase` | `dubbo-common/.../config/ReferenceConfigBase.java` |
| `ServiceConfig` | `dubbo-config/dubbo-config-api/.../config/ServiceConfig.java` |
| `ReferenceConfig` | `dubbo-config/dubbo-config-api/.../config/ReferenceConfig.java` |

`ServiceConfigBase` 的四个构造器**全都**重复同一段初始化（不只是无参构造）：

```java
public ServiceConfigBase() {
    serviceMetadata = new ServiceMetadata();
    serviceMetadata.addAttribute("ORIGIN_CONFIG", this);
}
```

## ScopeModel Propagation

`setScopeModel` 是**唯一入口**，而且它是 `final`——**没有任何子类可以重写它**：

```java
public final void setScopeModel(ScopeModel scopeModel) {
    if (scopeModel != null && this.scopeModel != scopeModel) {
        checkScopeModel(scopeModel);
        ScopeModel oldScopeModel = this.scopeModel;
        this.scopeModel = scopeModel;
        // reinitialize spi extension and change referenced config's scope model
        this.postProcessAfterScopeModelChanged(oldScopeModel, this.scopeModel);
    }
}

protected void checkScopeModel(ScopeModel scopeModel) {
    if (!(scopeModel instanceof ApplicationModel)) {
        throw new IllegalArgumentException(
                "Invalid scope model, expect to be a ApplicationModel but got: " + scopeModel);
    }
}
```

`checkScopeModel` 全仓库只有 **3 处**重写：`AbstractConfig.java`（默认要求 `ApplicationModel`）、`AbstractMethodConfig.java`、`ModuleConfig.java`（要求 `ModuleModel`）。**`ServiceConfig` / `ServiceConfigBase` / `AbstractInterfaceConfig` 三个类里一处都没有**——常见误述是「三层各自重写了 setScopeModel 和 checkScopeModel」。

真正三层重写的是 `postProcessAfterScopeModelChanged`，且严格 `super.` 链式调用，从父类到子类依次执行：

```java
protected void postProcessAfterScopeModelChanged(ScopeModel oldScopeModel, ScopeModel newScopeModel) {
    super.postProcessAfterScopeModelChanged(oldScopeModel, newScopeModel);
    // change referenced config's scope model
    ApplicationModel applicationModel = ScopeModelUtil.getApplicationModel(getScopeModel());
    if (this.configCenter != null && this.configCenter.getScopeModel() != applicationModel) {
        this.configCenter.setScopeModel(applicationModel);
    }
    if (this.metadataReportConfig != null && this.metadataReportConfig.getScopeModel() != applicationModel) {
        this.metadataReportConfig.setScopeModel(applicationModel);
    }
    if (this.monitor != null && this.monitor.getScopeModel() != applicationModel) {
        this.monitor.setScopeModel(applicationModel);
    }
    if (CollectionUtils.isNotEmpty(this.registries)) {
        this.registries.forEach(registryConfig -> {
            if (registryConfig.getScopeModel() != applicationModel) {
                registryConfig.setScopeModel(applicationModel);
            }
        });
    }
}
```

```java
protected void postProcessAfterScopeModelChanged(ScopeModel oldScopeModel, ScopeModel newScopeModel) {
    super.postProcessAfterScopeModelChanged(oldScopeModel, newScopeModel);
    if (this.provider != null && this.provider.getScopeModel() != getScopeModel()) {
        this.provider.setScopeModel(getScopeModel());
    }
}
```

```java
protected void postProcessAfterScopeModelChanged(ScopeModel oldScopeModel, ScopeModel newScopeModel) {
    super.postProcessAfterScopeModelChanged(oldScopeModel, newScopeModel);
    protocolSPI = this.getExtensionLoader(Protocol.class).getAdaptiveExtension();
    proxyFactory = this.getExtensionLoader(ProxyFactory.class).getAdaptiveExtension();
}
```

最后一步很关键：**域模型一变，`Protocol` 与 `ProxyFactory` 的自适应扩展必须重新获取**，否则扩展实例仍挂在旧模型上。这也是「改了 ScopeModel 却没生效」的根因所在。

## Provider-Side Fields and Defaults

落在 `AbstractServiceConfig.java` 的字段：

| 字段 | 默认值 |
| :--- | :--- |
| `version` | 无 |
| `group` | 无 |
| `deprecated` | `false`（`checkDefault()`） |
| `delay` | **`null`**，即不延迟；`> 0` 才延迟 |
| `export` | 逻辑默认 `true` |
| `weight` | Config 无默认；生效默认 `100`（`dubbo-cluster/.../rpc/cluster/Constants.java DEFAULT_WEIGHT`） |
| `dynamic` | `true`（`checkDefault()`） |
| `token` | 无（`null`） |
| `accesslog` | 无 |
| `protocolIds` | `@Parameter(excluded = true)` |
| `executes` | 无；filter 侧默认 `0`（不限制） |
| `register` | 无；`null` 视为 `true` |
| `warmup` | 无；生效默认 `10 * 60 * 1000`（`rpc/cluster/Constants.java DEFAULT_WARMUP`） |
| `serialization` | 无 |
| `preferSerialization` | 空则回落为 `serialization` |
| `exportAsync` | **已 `@Deprecated`**，推荐 `ModuleConfig#exportAsync` |
| `useJavaPackageAsPath` | `false`（`checkDefault()`） |

```java
protected void checkDefault() {
    super.checkDefault();
    if (deprecated == null) {
        deprecated = false;
    }
    if (dynamic == null) {
        dynamic = true;
    }
    if (useJavaPackageAsPath == null) {
        useJavaPackageAsPath = false;
    }
    if (StringUtils.isBlank(preferSerialization)) {
        preferSerialization = serialization;
    }
}
```

落在 `AbstractInterfaceConfig.java` 的字段：`local`、`stub`、`proxy`（生效默认 `javassist`，`CommonConstants.java`）、`cluster`、`filter`、`listener`、`connections`。

> [!WARNING]
> **Provider 侧没有 `retries` 字段。** `retries` 只在 `AbstractMethodConfig.java`（方法级）。同理 **`actives` 只在方法级**（`AbstractMethodConfig.java`），且 `ActiveLimitFilter` 是 **Consumer 侧**（`@Activate(group = CONSUMER)`，异常文案明写 "in client-side"）——Provider 侧的并发限制是 `executes`（`ExecuteLimitFilter`）。把 `actives` 当成服务端并发控制是最常见的一处张冠李戴。

### Three Similar But Different Export Switches

| 配置 | 所在类 | key |
| :--- | :--- | :--- |
| `export` | `AbstractServiceConfig` | — |
| `exportAsync`（**已废弃**） | `AbstractServiceConfig` | `export-async`（`CommonConstants.java`） |
| `exportAsync`（推荐） | `ModuleConfig` | — |
| `exportThreadNum` | `ModuleConfig`  / `ProviderConfig` | — |
| `exportBackground` | **`ProviderConfig`** | `export-background`（`CommonConstants.java`） |

逻辑默认值（不是字段默认值，但行为上必须知道）：

```java
public boolean shouldExport() {
    Boolean export = getExport();
    // default value is true
    return export == null || export;
}
```

```java
public Boolean getExport() {
    return (export == null && provider != null) ? provider.getExport() : export;
}

public boolean shouldDelay() {
    Integer delay = getDelay();
    return delay != null && delay > 0;
}

@Override
public Integer getDelay() {
    return (delay == null && provider != null) ? provider.getDelay() : delay;
}
```

即：**服务级没配就回落到 `ProviderConfig`**，且 `delay` 的语义是「`null` 或 `<= 0` 都不延迟」。

## Two Layers, Two Kinds of URL

配置层要同时回答两个问题：字段落在哪个类上，以及同一个服务对外长什么样。

<div style="text-align: center;">

![配置对象模型与两种 URL](./img/dubbo-serviceconfig.svg)

</div>

<p style="text-align: center;">图 1. 配置对象模型与两种 URL：左边是继承链与字段归属，右边是同一次导出产出的业务 URL / 注册 URL / 本地 URL。</p>

## export() Entry Point

`export()` 的真正实现只有一段，顺序固定：**先确保模块起来 → 刷新配置 → 判断是否导出 → 处理 delay → 走注册类型分支 → 注册服务实例**。

```java
public void export(RegisterTypeEnum registerType) {
    if (this.exported) {
        return;
    }

    if (getScopeModel().isLifeCycleManagedExternally()) {
        // prepare model for reference
        getScopeModel().getDeployer().prepare();
    } else {
        // ensure start module, compatible with old api usage
        getScopeModel().getDeployer().start();
    }

    synchronized (this) {
        if (this.exported) {
            return;
        }

        if (!this.isRefreshed()) {
            this.refresh();
        }
        if (this.shouldExport()) {
            this.init();

            if (shouldDelay()) {
                // should register if delay export
                doDelayExport();
            } else if (Integer.valueOf(-1).equals(getDelay())
                    && Boolean.parseBoolean(ConfigurationUtils.getProperty(
                            getScopeModel(), CommonConstants.DubboProperty.DUBBO_MANUAL_REGISTER_KEY, "false"))) {
                // should not register by default
                doExport(RegisterTypeEnum.MANUAL_REGISTER);
            } else {
                doExport(registerType);
            }
        }
    }

    getScopeModel().getDeployer().registerServiceInstance();
}
```

几个关键点：

- **双检 `exported`**：方法入口先查一次，进锁后再查一次——`synchronized` 里的第二次才是防并发重复导出的那一次。
- **`delay` 三种取值**：`> 0` 走 `doDelayExport()`（定时导出）；`== -1` 且 `dubbo.manual.register=true` 走 `MANUAL_REGISTER`（只导出不注册，供灰度/手工注册场景）；其余走调用方传入的 `registerType`（`AUTO_REGISTER`）。
- **`init()` 之前一定有 `refresh()`**：`refresh()` 里的 `postProcessRefresh()` 钩子才调 `checkAndUpdateSubConfigs()`，所以「校验子配置」不是 `export()` 的第一步。
- **`registerServiceInstance()` 在锁外**：它把「这个应用有哪些服务实例」写给注册中心/元数据中心，与单个服务的导出解耦。

`exported()` 除了置位，还负责接口→应用名映射的异步上报与 `ServiceListener` 通知：

```java
protected void exported() {
    exported = true;
    List<URL> exportedURLs = this.getExportedUrls();
    exportedURLs.forEach(url -> {
        if (url.getParameter(SERVICE_NAME_MAPPING_KEY, false)) {
            ServiceNameMapping serviceNameMapping = ServiceNameMapping.getDefaultExtension(getScopeModel());
            ScheduledExecutorService scheduledExecutor = getScopeModel()
                    .getBeanFactory()
                    .getBean(FrameworkExecutorRepository.class)
                    .getSharedScheduledExecutor();
            mapServiceName(url, serviceNameMapping, scheduledExecutor);
        }
    });

    onExported();

    if (hasRegistrySpecified()) {
        getScopeModel().getDeployer().getApplicationDeployer().exportMetadataService();
    }
}
```

映射上报的细节见 [Metadata](/docs/CS/Framework/Dubbo/Metadata.md)。

## URL Assembly and Warmup

### URL Assembly: registry:// vs dubbo://

服务 URL 的拼装发生在 `doExportUrlsFor1Protocol` → `buildUrl` → `exportUrl` → `exportRemote` / `exportLocal` 这条链上，最终喂给 `ProxyFactory.getInvoker(ref, interfaceClass, url)` 与 `Protocol.export(invoker)`（`ServiceConfig.java`）。

- **业务 URL（`dubbo://` / `tri://`）**：`buildUrl`（`ServiceConfig.java`）用 `ProtocolConfig.getName()`（缺省 `DUBBO`）作协议名，算出 host/port、拼接 `getContextPath() + path`，构造 `new ServiceConfigURL(name, null, null, host, port, path, params)`。这是真正暴露服务的 URL。
- **注册中心 URL（`registry://`）**：`doExportUrlsFor1Protocol` 用 `ConfigValidationUtils.loadRegistries(this, true)` 取得 `registryURLs`。每个注册中心 URL 的协议是 `RegistryConstants.REGISTRY_PROTOCOL = "registry"`（`RegistryConstants.java`），服务发现型注册中心则是 `SERVICE_REGISTRY_PROTOCOL = "service-discovery-registry"`。**业务 URL 并不直接作为注册 URL 的协议**，而是作为 `export` 属性嵌套进去：

```java
doExportUrl(registryURL.putAttribute(EXPORT_KEY, url), true, registerType);
```

`RegistryProtocol` 后续从注册 URL 取出 `EXPORT_KEY` 指向的业务 URL 去注册（`export` 属性即「要注册的服务描述」）。所以一份注册中心 URL 形如：`registry://host:port/org.apache.dubbo.registry.RegistryService?export=dubbo%3A%2F%2F...`。

- **本地 URL（`injvm://`）**：`exportLocal`（`ServiceConfig.java`）把协议改成 `LOCAL_PROTOCOL`（`injvm`）、host 设 `LOCALHOST_VALUE`、port 设 `0`，同样走 `doExportUrl`。当 `scope != remote` 时本地暴露与远程暴露并存。

> [!TIP]
> `scope` 参数（`SCOPE_KEY`，值 `local` / `remote` / `none`）决定走 `exportLocal` 还是 `exportRemote`（`exportUrl` 的 ）。`none` 则整个 `exportUrl` 不执行。`EXT_PROTOCOL` 还能在远程暴露基础上追加额外协议（如同一服务同时暴露 `dubbo` 与 `tri`）。

### Warmup: Linear Weight Recovery

`warmup` 字段声明在 `AbstractServiceConfig`，本身无默认值；生效缺省是 `DEFAULT_WARMUP = 10 * 60 * 1000`（10 分钟，`rpc/cluster/Constants.java`）。它的作用不在 Provider 启动逻辑里，而在**消费侧负载均衡**：实例上线后权重按已运行时长线性爬升到配置权重，避免冷启动瞬间被打满。

```java
static int calculateWarmupWeight(int uptime, int warmup, int weight) {
    int ww = (int) (uptime / ((float) warmup / weight));
    return ww < 1 ? 1 : (Math.min(ww, weight));
}
```

公式等价于 \(ww = uptime \cdot weight / warmup\)，即「已运行时间占 warmup 的比例 × 目标权重」。启动瞬间 `uptime≈0` 权重趋近于 1，跑到 `uptime == warmup` 时恢复到满权重 `weight`，并靠 `Math.min` 封顶防止超过配置值。`AbstractLoadBalance.getWeight` 在 `uptime < warmup` 时调用它（`AbstractLoadBalance.java`）。

> [!NOTE]
> 这跟 `delay`（延迟暴露，`null` 不延迟）是两件独立的事：`delay` 决定「何时开始 export」，`warmup` 决定「export 后权重如何从 1 线性恢复到 `weight`」。两者都在 `AbstractServiceConfig`，但作用阶段不同。更多治理语义见 [Governance](/docs/CS/Framework/Dubbo/Governance.md)。

### doExportUrl: The Last Mile (getInvoker → protocol.export)

`doExportUrlsFor1Protocol` 把 URL 拼好后，真正「暴露」的一步在 `doExportUrl`（`ServiceConfig.java`）——这里把业务实现 `ref` 包成 Invoker，再交给 `Protocol` 暴露：

```java
private void doExportUrl(URL url, boolean withMetaData, RegisterTypeEnum registerType) {
    if (!url.getParameter(REGISTER_KEY, true)) {
        registerType = RegisterTypeEnum.MANUAL_REGISTER;
    }
    if (registerType == RegisterTypeEnum.NEVER_REGISTER
            || registerType == RegisterTypeEnum.MANUAL_REGISTER
            || registerType == RegisterTypeEnum.AUTO_REGISTER_BY_DEPLOYER) {
        url = url.addParameter(REGISTER_KEY, false);
    }

    Invoker<?> invoker = proxyFactory.getInvoker(ref, (Class) interfaceClass, url);
    if (withMetaData) {
        invoker = new DelegateProviderMetaDataInvoker(invoker, this);
    }
    Exporter<?> exporter = protocolSPI.export(invoker);
    ConcurrentHashMapUtils.computeIfAbsent(exporters, registerType, k -> new CopyOnWriteArrayList<>())
            .add(exporter);
}
```

这段里有两处容易看漏：**`registerType` 会反过来改 `url` 上的 `register` 参数**（非自动注册的三类都强制 `register=false`，这样协议层不会再自己去注册）；**导出的 `Exporter` 按 `registerType` 分桶存进 `exporters`**，所以同一个服务既能有一份「只导出」的，也能有一份「导出并注册」的。

- `proxyFactory.getInvoker(ref, interfaceClass, url)`：`JavassistProxyFactory` 据此生成 `AbstractProxyInvoker`，把方法调用反射/Javassist 到真实 `ref`（详见 [Provider](/docs/CS/Framework/Dubbo/Provider.md) 的「Provider-Side Invocation Handling」）。
- `protocolSPI.export(invoker)`：协议名是 `dubbo://` 就走 `DubboProtocol.export`，是 `registry://` 就走 `RegistryProtocol.export`（后者再把内层 `dubbo://` 业务 URL 注册到注册中心，见 [registry](/docs/CS/Framework/Dubbo/registry.md) 与 [Provider](/docs/CS/Framework/Dubbo/Provider.md)）。
- 本地暴露 `exportLocal`（`ServiceConfig.java`）走的是同一条 `doExportUrl`，只是协议被改成 `injvm`、port=0。

## ReferenceConfig in Contrast

```java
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

`init(boolean)` 的关键步骤：`refresh()`→ 识别 native stub proxy→ `initServiceMetadata(consumer)`→ `appendConfig()`→ `repository.registerService`→ `new ConsumerModel(...)`→ `createProxy(referenceParameters)`→ `checkInvokerAvailable(0)`（仅当 check）。

无参 `get()` 定义在 **`ReferenceConfigBase.java`**（`public final T get() { return get(true); }`），不在 `ReferenceConfig` 里。

| 项 | 默认值 | 证据 |
| :--- | :--- | :--- |
| `check` | **`true`** | `ReferenceConfigBase.java` |
| `init` | **`true`** | `ReferenceConfigBase.java`（注释 `// default is true`） |
| `injvm` | 存在，`Boolean` | `AbstractReferenceConfig.java` |
| `lazyConnect` | **不存在这个名字**，字段叫 **`lazy`** | `AbstractReferenceConfig.java` |
| `initReferenceConfig()` | **全仓库不存在此方法** | — |

`AbstractReferenceConfig` 其余字段：`check`、`init`、`generic`、`injvm`、`lazy`、`reconnect`、`sticky`、`stubevent`、`providedBy`、`providerPort`、`providerNamespace`、`router`、`referAsync`、`client`、`protocol`。

### createProxy: refer → getProxy（消费端最后一公里）

`init` 末尾调 `createProxy(referenceParameters)`（`ReferenceConfig.java`），这是消费端从「配置」到「可调用代理」的最后一公里：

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

这段顺序里有两处容易被忽略：

- **`meshModeHandleUrl` 在最前面**：开了 Mesh 时，`referenceParameters` 会被改写（注入 provider 的 namespace 等），后续 `aggregateUrlFromRegistry` 用的是改写后的参数。
- **`createInvoker()` 没有参数**：它读的是已经写好的 `urls` 列表，所以「先解析 URL、再建 Invoker」这个顺序不能反。
- **`publishServiceDefinition` 发生在建代理之前**：消费端也要把自己的接口元数据上报，否则提供端/管理端看不到「谁引用了什么」。

- `protocol.refer(interfaceClass, url)`：协议名 `registry://` → `RegistryProtocol.refer`（订阅注册中心、拿到 `List<Invoker>`、交给 `Cluster.join` 聚合成带负载均衡/容错的 `Invoker`）；`injvm://` 则直接 refer 本地。
- `proxyFactory.getProxy(invoker, ...)`：`JavassistProxyFactory` 据此生成动态代理，把接口方法调用转成 `invoker.invoke(new RpcInvocation(...))`。
- `check` 默认值 **`true`**，由 `ReferenceConfigBase.shouldCheck()`（`ReferenceConfigBase.java`）决定——**没有 `DEFAULT_CHECK` 常量**，是方法内直接返回 `true`（除非显式设 `check=false` 或在批处理/延迟引用场景）。`check=false` 仅关闭「启动时连不上注册中心就抛错」，不影响运行时。

> [!WARNING]
> **`ReferenceListener` 接口在 3.3.6 不存在**（全仓库 0 命中）——消费侧没有与 `ServiceListener` 对称的监听接口。需要感知「引用创建/销毁」事件时，要么用 `ReferenceConfig` 自身的生命周期钩子，要么在 `InvokerListener`（若存在）或自定义 `ClusterFilter` 里做，不要照 2.x 老笔记去实现 `ReferenceListener`。与之对称的是 `ServiceListener`（`dubbo-config-api/.../ServiceListener.java`：`exported(ServiceConfig)` / `unexported(ServiceConfig)`），它在 `ServiceConfig.onExported()`（`ServiceConfig.java`）被遍历通知。

> [!NOTE]
> `@DubboReference` 是 `ReferenceConfig` 的**注解版入口**，定义在 `dubbo-common/.../config/annotation/DubboReference.java`；`@DubboService` 对应 `ServiceConfig`。Spring 场景下注解由 `ReferenceAnnotationBeanPostProcessor` 扫描并转成 `ReferenceConfig`，XML/API 场景则直接 `new ReferenceConfig()`。

## Pitfall List

- **以为配置字段都在 `ServiceConfig`**——绝大多数在 `dubbo-common` 的 `AbstractServiceConfig` / `AbstractInterfaceConfig`。
- **以为 `setScopeModel` 可以重写**——它是 `final`，唯一的扩展点是 `checkScopeModel` 与 `postProcessAfterScopeModelChanged`。
- **以为有 `ReferenceListener`**——3.3.6 无此接口，消费侧监听要另寻路径（见上方 WARNING）。
- **把 `actives` 当服务端并发控制**——它是方法级且作用在 Consumer 侧；服务端用 `executes`。
- **以为 Provider 侧有 `retries`**——没有，重试是消费侧 Cluster 的行为。
- **把 `exportAsync` 当成推荐配置**——`AbstractServiceConfig` 上的那个已 `@Deprecated`，推荐 `ModuleConfig#exportAsync`；`exportBackground` 在 `ProviderConfig` 上。
- **把 `checkAndUpdateSubConfigs()` 说成 `export()` 的第一步**——它在 `refresh()` 的钩子链里。
- **写 `lazyConnect`**——正确字段名是 `lazy`。

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Start](/docs/CS/Framework/Dubbo/Start.md)
- [config](/docs/CS/Framework/Dubbo/config.md)
- [ScopeModel](/docs/CS/Framework/Dubbo/ScopeModel.md)
- [Provider](/docs/CS/Framework/Dubbo/Provider.md)

## References

- <https://github.com/apache/dubbo/tree/dubbo-3.3.6>
- <https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/config/>

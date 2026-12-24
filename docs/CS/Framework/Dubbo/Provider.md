# Dubbo Provider: Service Export Chain

## Introduction

消费侧有 [Consumer](/docs/CS/Framework/Dubbo/Consumer.md) 专篇，Provider 侧却常被当成「Consumer 的镜像」一笔带过——这是错的。两侧的扩展点集合、默认值、限流语义都不对称，几处最常见的错误恰恰来自「把消费侧的东西搬到服务端」：

1. **`actives` 不是服务端并发控制。** `ActiveLimitFilter` 的 `@Activate` 是 `group = CONSUMER`，异常文案写的是 `"Waiting concurrent invoke timeout in client-side for service: "`。服务端对应的限制是 `executes`。
2. **服务端没有 `retries`。** 重试是消费侧 Cluster 的行为。
3. **`ExporterListener` 没有任何内置实现注册。** 生产 resources 里连 SPI 文件都没有，想监听暴露事件只能用 `ServiceListener`。

本文版本基线：Apache Dubbo **3.3.6**（tag `dubbo-3.3.6`），默认值逐文件核对自源码。

## Two Chains, One Table

Provider 侧有两条方向相反的链，它们只在一个数据结构上碰头：

<div style="text-align: center;">

![Provider 两条链](./img/dubbo-provider-chain.svg)

</div>

<p style="text-align: center;">图 1. 导出与入站：左边「服务怎么起来」，右边「请求怎么落地」：两条链在 exporterMap 上碰头，中间没有第三段逻辑。</p>

导出链回答「服务怎么变成可被调用的东西」：`ServiceConfig.export()` → `RegistryProtocol.export()` → 本地起 Server 并写 `exporterMap` → 向注册中心登记。入站链回答「一个请求怎么落到实现类」：Netty 收包 → 解码 → `HeaderExchangeHandler` → `DubboProtocol.reply()` 按 `serviceKey` 查表 → Filter 链 → `AbstractProxyInvoker` → `Wrapper.invokeMethod`。

## Export Chain

消费侧由 `RegistryProtocol` 把订阅 URL 交给注册中心；Provider 侧由**同一个** `RegistryProtocol.export()` 完成本地导出与注册两件事。注意「本地导出」与「注册」是两个动作，顺序固定：

```java
providerUrl = overrideUrlWithConfig(providerUrl, overrideSubscribeListener);
// export invoker
final ExporterChangeableWrapper<T> exporter = doLocalExport(originInvoker, providerUrl);

        // ...
final Registry registry = getRegistry(registryUrl);
final URL registeredProviderUrl = customizeURL(providerUrl, registryUrl);

        // ...
boolean register = providerUrl.getParameter(REGISTER_KEY, true) && registryUrl.getParameter(REGISTER_KEY, true);
if (register) {
    register(registry, registeredProviderUrl);
}

        // ...
registerStatedUrl(registryUrl, registeredProviderUrl, register);

exporter.setRegisterUrl(registeredProviderUrl);
exporter.setSubscribeUrl(overrideSubscribeUrl);
exporter.setNotifyListener(overrideSubscribeListener);
exporter.setRegistered(register);

ApplicationModel applicationModel = getApplicationModel(providerUrl.getScopeModel());
if (applicationModel
        .modelEnvironment()
        .getConfiguration()
        .convert(Boolean.class, ENABLE_26X_CONFIGURATION_LISTEN, true)) {
    if (!registry.isServiceDiscovery()) {
        // Deprecated! Subscribe to override rules in 2.6.x or before.
        registry.subscribe(overrideSubscribeUrl, overrideSubscribeListener);
    }
}

notifyExport(exporter);
// Ensure that a new exporter instance is returned every time export
return new DestroyableExporter<>(exporter);
```

几个容易记错的点：

- **`providerUrl` 不是从 `registryUrl` 过滤参数得到的。** `getProviderUrl` 取的是 `originInvoker.getUrl().getAttribute(EXPORT_KEY)`——挂在 `registry://` 这个 invoker 上的真正服务 URL。两个 URL 是同一对象上的两个属性，所以 registry 自身参数天然不会污染注册 URL。
- **`doLocalExport` 先于 `register`。** 本地起 Server、写 `exporterMap` 在前，注册在后；注册中心暂时不可用时本地服务仍能起来，只是消费方暂时看不到。
- **`customizeURL(providerUrl, registryUrl)` 只加两个 attribute**（`SIMPLIFIED_KEY`、`EXTRA_KEYS_KEY`）并应用 `ServiceURLCustomizer`，**不 append 参数、不加 `category=providers`**。`category` / `dynamic` 是注册中心实现层（`AbstractRegistry` / `FailbackRegistry`）落存储时拼的。
- **override 监听器在建 exporter 之前就注册进 `ProviderConfigurationListener`**（`getOverrideListeners()` 的 `ConcurrentHashMap`），之后才 `overrideUrlWithConfig`。也就是说覆盖配置的来源是配置中心的监听器，不是注册中心的 configurators。
- **`registry.subscribe(overrideSubscribeUrl, ...)` 有开关**：只有 `ENABLE_26X_CONFIGURATION_LISTEN` 为真且 `!registry.isServiceDiscovery()` 时才执行，注释直接写着 `Deprecated! Subscribe to override rules in 2.6.x or before`。
- **`notifyExport(exporter)` 遍历 `RegistryProtocolListener`**，这是 3.x 给「导出后要做事」留的扩展点（如导出计数的 `InvokerCountWrapper` 不在这里，它包的是 Protocol）。

> [!WARNING]
> 3.3.6 已没有「把 provider URL 注册成 configurator / override」的逻辑。`registry.register(...)` 注册的就是 provider 自身；override 动态配置改由 `ProviderConfigurationListener` / `ServiceConfigurationListener` 走配置中心推送。任何「provider 注册时会往注册中心写一份 override 规则」的说法都是 2.x 记忆。

反注册对称：`DestroyableExporter.unexport()` → `ExporterChangeableWrapper.unexport()` 先清 `bounds`、再 `unregister()`（`registered.compareAndSet(true, false)` 保证只执行一次）调 `registry.unregister(registerUrl)`，最后 `doUnExport()` 关掉本地 Server。

导出关系挂在 `bounds` 字段（`ConcurrentHashMap<String, ConcurrentHashMap<String, ExporterChangeableWrapper<?>>>`）：外层 key 是 `providerUrl` 去掉 `dynamic`/`enabled` 后的完整串，内层 key 由 `registryUrl` 同法得到。这解释了为什么「同一个服务配两个注册中心」能各自独立注销。

## Provider-Side Invocation Handling

一条入站请求从 Netty 线程到实现类，落到的类是固定的：

1. **收包与解码**：`NettyServer` 的 worker 线程读字节，`NettyCodecAdapter` 调 `DubboCodec` 解出 `Request` / `Response`。
2. **分派**：`HeaderExchangeHandler.received(Channel, Object)` 按消息类型分派，双向 `Request` 走 `handleRequest(exchangeChannel, request)`；`reply(channel, msg)` 返回 `CompletionStage<Object>`，在 `whenComplete` 里填 `Response` 并 `channel.send(res)`，**响应是异步回写**。
3. **协议层 reply**：`DubboProtocol` 内部 `requestHandler`（继承 `ExchangeHandlerAdapter`）的 `reply(ExchangeChannel, Object)`：

   ```java
Invocation inv = (Invocation) message;
Invoker<?> invoker = inv.getInvoker() == null ? getInvoker(channel, inv) : inv.getInvoker();
// switch TCCL
if (invoker.getUrl().getServiceModel() != null) {
    Thread.currentThread()
            .setContextClassLoader(
                    invoker.getUrl().getServiceModel().getClassLoader());
}
```

   这段之前的 `getInvoker(channel, inv)` 用 `port/path/version/group` 从 attachment 拼出 `serviceKey`，再查 `exporterMap`；查不到直接抛 `"Not found exported service: " + serviceKey`。**`version` / `group` 不匹配在查表阶段就失败，进不了 Filter 链。**

   方法尾部才是真正调用：

   ```java
RpcContext.getServiceContext().setRemoteAddress(channel.getRemoteAddress());
Result result = invoker.invoke(inv);
return result.thenApply(Function.identity());
```

   两处细节常被漏掉：**切换 TCCL** 是为了让服务实现类加载资源时用服务自己的 `ClassLoader`（一个 JVM 多应用时很关键）；**callback 服务会先校验方法名**，`methods` 参数里没有当前方法名时只打一条 `PROTOCOL_FAILED_REFER_INVOKER` 告警并返回 `null`，而不是照常调用。

4. **Filter 链在 export 时构建，不是每次请求重建**：

   ```java
public <T> Exporter<T> export(Invoker<T> invoker) throws RpcException {
    if (UrlUtils.isRegistry(invoker.getUrl())) {
        return protocol.export(invoker);
    }
    FilterChainBuilder builder = getFilterChainBuilder(invoker.getUrl());
    return protocol.export(builder.buildInvokerChain(invoker, SERVICE_FILTER_KEY, CommonConstants.PROVIDER));
}
```

   `ProtocolFilterWrapper` 在 **`dubbo-cluster`**（`org.apache.dubbo.rpc.cluster.filter`），group 传 `CommonConstants.PROVIDER`，key 是 `service.filter`。`buildInvokerChain` 在 `DefaultFilterChainBuilder` 里**逆序**包 `CopyOfFilterChainNode`，order 最小的成为链头，最外层返回 `CallbackRegistrationInvoker`。所以 `reply` 里 `invoker.invoke(inv)` 打到的是 export 时存进 `exporterMap` 的那个「已包 Filter 链的 invoker」。

5. **执行顺序（从外到内）**：`CallbackRegistrationInvoker` → `ContextFilter`（`order = Integer.MIN_VALUE`，最先）→ 其余 `@Activate(group=PROVIDER)` 按 order 升序 → `AbstractProxyInvoker` → `Wrapper.invokeMethod` → 实现类。
6. **RpcContext 装配**：`ContextFilter` 从 `invocation.getObjectAttachments()` 取消费端 attachment，注入 `RpcContext.getServerAttachment()`；调用前 `clearAfterEachInvoke(false)`、`finally` 里 `clearAfterEachInvoke(true)`。
7. **最底层**：`AbstractProxyInvoker.invoke` 调抽象 `doInvoke`；`JavassistProxyFactory.getInvoker` 返回的实现调 `Wrapper.invokeMethod`。`Wrapper` 在 `dubbo-common/.../bytecode/Wrapper.java`，由 `getWrapper(Class)` 动态生成字节码按方法名分派。

> [!WARNING]
> 三个会被旧笔记带偏的硬事实：`ProtocolFilterWrapper` 已迁到 `dubbo-cluster`（`buildInvokerChain` 拆到 `DefaultFilterChainBuilder`）；`AsyncRpcResult` 不在 `reply` 里创建，它诞生在 `AbstractProxyInvoker.invoke`；没有 `makeInvoker` 方法、也没有 `JavassistWrapper` 类。

## Provider-Side Extension Points

### Protocol

`dubbo-rpc-api` 的 Protocol SPI 文件注册 5 项，**全是包装器**：

```
listener=org.apache.dubbo.rpc.protocol.ProtocolListenerWrapper
serializationwrapper=org.apache.dubbo.rpc.protocol.ProtocolSerializationWrapper
securitywrapper=org.apache.dubbo.rpc.protocol.ProtocolSecurityWrapper
invokercount=org.apache.dubbo.rpc.protocol.InvokerCountWrapper
mock=org.apache.dubbo.rpc.support.MockProtocol
```

真正的协议实现（`dubbo` / `injvm` / `tri` / `registry`）分别在各自模块的 SPI 文件里——「Protocol SPI 文件里找不到 dubbo 协议」只是找错文件。

### ProxyFactory

```java
@SPI(value = "javassist", scope = FRAMEWORK)
public interface ProxyFactory {
```

SPI 注册 4 项：`stub`（`StubProxyFactoryWrapper`）、`jdk`、`javassist`、`nativestub`。默认 `javassist`，常量 `CommonConstants.DEFAULT_PROXY`。

> [!WARNING]
> **3.3.6 没有 cglib。** 全仓库 `cglib` 只命中 BOM 版本声明、`dubbo-common` 的 test scope 依赖、`ProxyTest`、序列化黑名单四处，**没有 `CglibProxyFactory` 类或 SPI key**。

### Filter

`dubbo-rpc-api` 的 Filter SPI 文件共 18 条，其中 `@Activate` 的 group 含 PROVIDER 的有 13 个：

| key | Filter | order | 激活条件 |
| :--- | :--- | :--- | :--- |
| `echo` | EchoFilter | `-110000` | 无条件 |
| `generic` | GenericFilter | `-20000` | 无条件 |
| `token` | TokenFilter | — | 需配 token |
| `accesslog` | AccessLogFilter | — | 无条件（未配时内部透传） |
| `classloader` | ClassLoaderFilter | `-30000` | 无条件 |
| `classloader-callback` | ClassLoaderCallbackFilter | `Integer.MAX_VALUE` | 无条件 |
| `context` | ContextFilter | `Integer.MIN_VALUE` | 无条件 |
| `profiler-server` | ProfilerServerFilter | `Integer.MIN_VALUE` | 无条件 |
| `exception` | ExceptionFilter | — | 无条件 |
| `timeout` | TimeoutFilter | — | 无条件 |
| `executelimit` | ExecuteLimitFilter | — | 需配 executes |
| `tps` | TpsLimitFilter | — | 需配 tps |
| — | CompatibleFilter | — | **无 `@Activate`，注册也不生效** |

> [!NOTE]
> `CompatibleFilter` 只有 `@Deprecated` 没有 `@Activate`，因此永远不会进链——这是「照 SPI 文件数 Filter」会数错的典型。另外 `dubbo-cluster`、`dubbo-metrics-default`、`dubbo-tracing`、`dubbo-plugin/dubbo-auth`、`dubbo-filter-cache`、`dubbo-filter-validation`、`dubbo-spring-security`、`dubbo-rpc-dubbo`、`dubbo-rpc-triple` 各有自己的 Filter SPI 文件，会叠加到全链，所以「Provider 一共 13 个」只是 `dubbo-rpc-api` 一个文件的口径。

### Listener

- `ExporterListener` 接口存在，但生产 resources 无 SPI 文件，无内置实现。
- `InvokerListener` 只有 `deprecated=...DeprecatedInvokerListener` 一条。
- 要监听暴露/取消暴露，用 `ServiceListener`——`ServiceConfig.onExported()` / `onUnexported()` 直接遍历通知。

## Concurrency and Rate Limiting

服务端只有**两个**内置流量限制 Filter，第三个（`actives`）是消费侧的：

| Filter | 侧 | value key | 默认值 |
| :--- | :--- | :--- | :--- |
| `TpsLimitFilter` | PROVIDER | `tps` | rate `-1`（不限制），interval `60000` |
| `ExecuteLimitFilter` | PROVIDER | `executes` | `0`（不限制） |
| `ActiveLimitFilter` | CONSUMER | `actives` | `0` |

键名字面量容易记错——它就叫 `tps`：

```java
String TPS_LIMIT_RATE_KEY = "tps";

String TPS_LIMIT_INTERVAL_KEY = "tps.interval";

long DEFAULT_TPS_LIMIT_INTERVAL = 60 * 1000;
```

```java
int rate = url.getMethodParameter(RpcUtils.getMethodName(invocation), TPS_LIMIT_RATE_KEY, -1);
long interval = url.getMethodParameter(
        RpcUtils.getMethodName(invocation), TPS_LIMIT_INTERVAL_KEY, DEFAULT_TPS_LIMIT_INTERVAL);
```

> [!WARNING]
> rate 默认 `-1` 硬编码在 `DefaultTPSLimiter`，`executes` 默认 `0` 写在 `ExecuteLimitFilter`，**都不存在对应的 `DEFAULT_*` 常量**。不配就是不限制。

## Thread and Connection Defaults

| 参数 | 默认值 | 出处 |
| :--- | :--- | :--- |
| `threads` | `200` | `CommonConstants.DEFAULT_THREADS` |
| `queues` | `0` | `CommonConstants.DEFAULT_QUEUES` |
| `iothreads` | `min(cpus + 1, 32)` | `dubbo-remoting` 的 `Constants` |
| `accepts` | `0`（不限制） | `dubbo-remoting` 的 `Constants`；读取处 `AbstractServer` |
| `threadname` | `Dubbo` | `CommonConstants` |
| `alive` | `60 * 1000` | `CommonConstants` |
| `connections` | 运行时 `0`（无 `DEFAULT_CONNECTIONS` 常量） | `DubboProtocol` |

> [!WARNING]
> `threadpool` 的默认值有两个答案：`CommonConstants.DEFAULT_THREADPOOL` 字面量是 `"limited"`，但生产代码从不引用它；真正生效的是 SPI 注解 `@SPI(value = "fixed", scope = ExtensionScope.FRAMEWORK)`。写成「`DEFAULT_THREADPOOL = fixed`」是错的，写成「运行默认 `limited`」也是错的。

## Access Log

`AccessLogFilter` 默认激活，但**默认不落文件**——这是 3.x 的安全加固：

```java
@Override
public Result invoke(Invoker<?> invoker, Invocation inv) throws RpcException {
    String accessLogKey = invoker.getUrl().getParameter(Constants.ACCESS_LOG_KEY);
    boolean isFixedPath = invoker.getUrl().getParameter(ACCESS_LOG_FIXED_PATH_KEY, true);
    if (StringUtils.isEmpty(accessLogKey) || "false".equalsIgnoreCase(accessLogKey)) {
```

- `accesslog` 未配 → Filter 完全不做事
- `accesslog=true` / `default` → 走 logger `dubbo.accesslog.<ServiceName>`
- `accesslog=<path>` 且 `accesslog.fixed.path=false` → 才真正写文件；`fixed.path` 默认 `true`，此时打 `VULNERABILITY_WARNING` 并退回 logger

刷新周期 5000ms（`LOG_OUTPUT_INTERVAL`），缓冲上限 5000 条（`LOG_MAX_BUFFER`）。

## Echo and Generic

`$echo` 不是「暴露一个 EchoService」，而是 `EchoFilter` 在链首拦截方法名为 `$echo` 的调用直接回参：

```java
public Result invoke(Invoker<?> invoker, Invocation inv) throws RpcException {
    if (inv.getMethodName().equals($ECHO) && inv.getArguments() != null && inv.getArguments().length == 1) {
        return AsyncRpcResult.newDefaultAsyncResult(inv.getArguments()[0], inv);
    }
    return invoker.invoke(inv);
}
```

泛化调用的服务端实现是 `GenericFilter`（`order = -20000`），消费侧对应 `GenericImplFilter`（`value = GENERIC_KEY`，`order = 20000`）。

## Exporter Management

每个导出的 `Invoker` 都被包成 `Exporter`，由 `AbstractProtocol` 的 `exporterMap` 集中管理：

```java
protected final Map<String, Exporter<?>> exporterMap = new ConcurrentHashMap<>();
```

`DubboProtocol.export()` 以 `serviceKey(url)` 为 key 构造 `DubboExporter`，构造器里 `put` 进 map；请求到来时用同样的 `serviceKey` 反查：

```java
String serviceKey = serviceKey(port, path, (String) inv.getObjectAttachmentWithoutConvert(VERSION_KEY), (String)
        inv.getObjectAttachmentWithoutConvert(GROUP_KEY));
DubboExporter<?> exporter = (DubboExporter<?>) exporterMap.get(serviceKey);

if (exporter == null) {
    throw new RemotingException(
            channel,
            "Not found exported service: " + serviceKey + " in " + exporterMap.keySet()
                    + ", may be version or group mismatch " + ", channel: consumer: "
                    + channel.getRemoteAddress() + " --> provider: " + channel.getLocalAddress() + ", message:"
                    + getInvocationWithoutData(inv));
}
```

这张 map 同时支撑优雅停机（`AbstractProtocol.unexport()` 遍历后 `clear()`）与状态查询（`getExporters()` 返回不可修改视图）。

## Default Value Summary Table

| 项 | 默认值 | 出处 |
| :--- | :--- | :--- |
| ProxyFactory | `javassist` | `ProxyFactory` 的 `@SPI` |
| threadpool | 运行 `fixed`（`DEFAULT_THREADPOOL` 常量是死常量 `limited`） | `ThreadPool.java` / `CommonConstants` |
| threads / queues | `200` / `0` | `CommonConstants` |
| iothreads | `min(cpus + 1, 32)` | `remoting/Constants` |
| accepts | `0` | `remoting/Constants` |
| executes | `0` | `ExecuteLimitFilter` |
| tps / tps.interval | `-1` / `60000` | `DefaultTPSLimiter` / `rpc/Constants` |
| warmup / weight | `10 * 60 * 1000` / `100` | `rpc/cluster/Constants` |
| delay | `null` | `ServiceConfigBase` |
| accesslog | 未配（不做事） | `AccessLogFilter` |

## Pitfall List

- **把 `actives` 当服务端并发控制**——它是 Consumer 侧，服务端用 `executes`。
- **以为 Provider 有 `retries`**——没有。
- **按 SPI 文件数 Filter 数量**——`CompatibleFilter` 无 `@Activate`，且其它模块还有各自的 Filter 文件。
- **以为 `ExporterListener` 有内置实现**——生产 resources 无 SPI 文件。
- **写 `DEFAULT_THREADPOOL = fixed`**——字面量是 `limited`，但那是死常量。
- **配了 `accesslog` 却没文件**——`accesslog.fixed.path` 默认 `true`，要显式设 `false`。
- **写 `tps.limit` 当 TPS 配置键**——正确键名就是 `tps`。
- **以为 `accepts` / `iothreads` 在 `CommonConstants`**——它们在 `dubbo-remoting` 的 `Constants`。
- **以为 `ProtocolFilterWrapper` 还在 `dubbo-rpc-api`**——已迁 `dubbo-cluster`。
- **以为 `AsyncRpcResult` 在 `reply` 里创建**——在 `AbstractProxyInvoker.invoke`。
- **以为 Provider 注册会写 override/configurator**——3.x 只注册自身，override 走配置中心。
- **忽略 `reply` 里的 TCCL 切换与 callback 方法名校验**——两者都在 `invoker.invoke` 之前发生。

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Consumer](/docs/CS/Framework/Dubbo/Consumer.md)
- [Start](/docs/CS/Framework/Dubbo/Start.md)
- [ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md)
- [Filter](/docs/CS/Framework/Dubbo/Filter.md)
- [ServiceConfig](/docs/CS/Framework/Dubbo/ServiceConfig.md)

## References

- <https://github.com/apache/dubbo/tree/dubbo-3.3.6>
- <https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/filter/>

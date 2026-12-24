# Dubbo Invocation: Modes, Context and Generic Calls

## Introduction

Dubbo 的一次调用，表面看就是「代理对象方法进、结果出」，背后却叠了四层语义：调用模式（同步 / 异步 / 单向）、上下文传递（attachment）、泛化调用、以及线程切换。这几层里散落着大量「看起来像但其实是另一回事」的说法，先破除三个最常见的：

- **`sent=true` 不是「不等待响应返回」。** 它是 remoting 层 `send(message, boolean sent)` 的参数，语义是**发送时是否阻塞等待写入完成**；真正「不等响应就返回」的是单向调用，由 `return=false` 推导而来，源码里**没有 `oneway` 这个配置 key**。
- **`AsyncRpcResult` 上不存在 `getCompletableFuture()` 方法。** 它只有 `getResponseFuture(): CompletableFuture<AppResponse>`。`getCompletableFuture()` 出现在 `RpcContext` / `RpcServiceContext` / `FutureContext` 上。
- **Provider 用 `RpcContext.getServerAttachment().setAttachment()` 写的值不会回传给客户端。** 想回传必须写 `getServerContext()`——这就是 Dubbo 3 把 `RpcContext` 拆成四类语义化 Context 之后最容易踩的坑。

本文基于 Apache Dubbo **3.3.6** 官方源码，所有默认值均逐文件核对自源码，正文贴真实片段。

`Invocation` 是唯一贯穿消费端与提供端的对象，它的两个 `Map` 决定了「什么会过网」：`attachments` 过网，`attributes` 不过网。围绕这一点才有请求、回程、隐式参数三个方向。

<div style="text-align: center;">

![三个方向与四类上下文](./img/dubbo-invocation-attachments.svg)

</div>

<p style="text-align: center;">图 1. Invocation 的三个方向与四类上下文：只有 attachments 默认过网，attributes 留在本地。</p>

- `sent` 只保证「写进了连接」，不保证对端处理完——它对应的是传输层的 flush，不是业务层的完成。
- 隐式参数是 attachment 的一个特例：它会在下游调用里被继承，除非显式移除。
- `RpcInvocation` 里 `attachments` 与 `attributes` 是两个独立字段，混用会出现在本地能读到、过网就丢的现象。

## Invocation Modes: async / return / sent / timeout

四个参数常量分散在三个模块，这是第一个容易找错的地方：

| 参数 | 字符串值 | 常量位置 |
| :--- | :--- | :--- |
| `async` | `"async"` | `dubbo-rpc-api` 的 `org.apache.dubbo.rpc.Constants` |
| `return` | `"return"` | 同上  |
| `sent` | `"sent"` | `dubbo-remoting-api` 的 `org.apache.dubbo.remoting.Constants` |
| `timeout` | `"timeout"` | `dubbo-common` 的 `CommonConstants` |
| `oneway` | —— | **不存在** |

`AsyncRpcResult` 与 `RpcInvocation` 之外，判断逻辑集中在 `RpcUtils`：

```java
public static boolean isAsync(URL url, Invocation inv) {
    boolean isAsync;

    if (inv instanceof RpcInvocation) {
        RpcInvocation rpcInvocation = (RpcInvocation) inv;
        if (rpcInvocation.getInvokeMode() != null) {
            return rpcInvocation.getInvokeMode() == InvokeMode.ASYNC;
        }
    }

    if (Boolean.TRUE.toString().equals(inv.getAttachment(ASYNC_KEY))) {
        isAsync = true;
    } else {
        isAsync = url.getMethodParameter(getMethodName(inv), ASYNC_KEY, false);
    }
    return isAsync;
}
```

异步判定是**三级优先**：`RpcInvocation.invokeMode`（显式设置）> invocation attachment 的 `async` > URL 的 method 级 `async` 参数（默认 `false`）。

单向判定则完全由 `return` 推导：

```java
public static boolean isOneway(URL url, Invocation inv) {
    boolean isOneway;
    if (Boolean.FALSE.toString().equals(inv.getAttachment(RETURN_KEY))) {
        isOneway = true;
    } else {
        isOneway = !url.getMethodParameter(getMethodName(inv), RETURN_KEY, true);
    }
    return isOneway;
}
```

注意 URL 参数的默认值是 `true`，即**默认不是 oneway**。想单向调用只有一条路：把 `return` 设为 `false`。

在 Dubbo 协议的调用器里，oneway 的判定**先于** async：

```java
boolean isOneway = RpcUtils.isOneway(getUrl(), invocation);
            // ...
if (isOneway) {
    boolean isSent = getUrl().getMethodParameter(methodName, Constants.SENT_KEY, false);
    request.setTwoWay(false);
    currentClient.send(request, isSent);
    return AsyncRpcResult.newDefaultAsyncResult(invocation);
} else {
    request.setTwoWay(true);
                // ...
    }
```

也就是说，`return=false` 时请求干脆不带 twoway 标志、发出即返回一个默认结果，根本不会进入 async 分支。**oneway 优先于 async。**

### The Actual Semantics of `sent`

`sent` 传给了 `currentClient.send(request, isSent)`，最终在 Netty 通道上体现为「是否阻塞等这次写入完成」：

```java
if (sent) {
    // wait timeout ms
    timeout = getUrl().getPositiveParameter(TIMEOUT_KEY, DEFAULT_TIMEOUT);
    success = future.await(timeout);
}
```

`sent=false` 意味着「fire and forget 地写出去，不确认是否写成功」，`sent=true` 会阻塞至多一个 `timeout`。它与「等不等业务响应」完全无关。

> [!WARNING]
> 这里还有一个默认值不一致的细节：运行时读取的默认值是 `false`（`DubboInvoker.java` 的 `getMethodParameter(..., SENT_KEY, false)`），但配置层 `MethodConfig.java` 在构造时会把 `sent` 补成 `true`。两者作用于不同阶段，排查「为什么发了但没报错」时要注意以运行时读取为准。

## Async Return Value

Dubbo 3 推荐的异步写法是**方法签名直接返回 `CompletableFuture`**，框架据此识别：

```java
public static boolean isReturnTypeFuture(Invocation inv) {
    Class<?> clazz;
    if (inv instanceof RpcInvocation) {
        clazz = ((RpcInvocation) inv).getReturnType();
    } else {
        clazz = getReturnType(inv);
    }
    return (clazz != null && CompletableFuture.class.isAssignableFrom(clazz)) || isGenericAsync(inv);
}
```

拿结果的 API 有三个层次：

```java
public CompletableFuture<AppResponse> getResponseFuture() {
    return responseFuture;
}
```

```java
public <T> CompletableFuture<T> getCompletableFuture() {
    return SERVICE_CONTEXT.get().getCompletableFuture();
}
    // ...
public <T> Future<T> getFuture() {
    return SERVICE_CONTEXT.get().getFuture();
}
```

| 用法 | 位置 | 状态 |
| :--- | :--- | :--- |
| `Result.getResponseFuture()` | `AsyncRpcResult` | 推荐，`FutureContext` 的 javadoc 明确 2.7.3 起优先用它 |
| `RpcContext.getServiceContext().getCompletableFuture()` | `RpcContext` | 3.x 正式入口 |
| `RpcContext.getContext().getFuture()` | `RpcContext` | `getContext()` 已 `@Deprecated`，整体不推荐 |

`FutureContext` 的类注释把这段历史交代得很清楚（原文位于该类的 `getFuture()` 注释里，这里只摘关键三行）：

```text
Start from 2.7.3, you don't have to get Future from RpcContext, we recommend using Result directly:
     Result result = invoker.invoke(invocation);
     result.getResponseFuture().whenComplete(new FinishSpanCallback(span));
```

> [!NOTE]
> `RpcContext.getFuture()` 方法**自身并没有** `@Deprecated` 标注，被废弃的是它的宿主 `getContext()`。网上「`getFuture()` 已废弃」的说法不准确，准确的表述是「`getContext()` 已废弃，因此整条 `RpcContext.getContext().xxx` 链路都不推荐」。

## Four Categories of Context

Dubbo 3 把原来的 `RpcContext` 单例拆成了四类语义化 Context，源码注释就是最好的说明：

```java
* There are four kinds of RpcContext, which are ServerContext, ClientAttachment, ServerAttachment and ServiceContext.
 // ...
* ClientAttachment is using to pass attachments to next hop as a consumer. ( A --> B , in A side)
* ServerAttachment is using to fetch attachments from previous hop as a provider. ( A --> B , in B side)
* ServerContext is using to return some attachments back to client as a provider. ( A <-- B , in B side)
```

| API | 返回类型 | 语义 | 读写 | 方向 |
| :--- | :--- | :--- | :--- | :--- |
| `getServiceContext()` | `RpcServiceContext` | 环境参数（remoteAddress、url、method、future） | 读写 | 贯穿调用 |
| `getClientAttachment()` | `RpcContextAttachment` | 消费者**写给下游**的 attachment | 可写 | A → B（A 侧写） |
| `getServerAttachment()` | `RpcContextAttachment` | Provider **读上游**传进来的 attachment | 主要读 | A → B（B 侧读） |
| `getServerContext()` | `RpcServerContextAttachment` | Provider **回传**给 client 的 attachment | 可写 | A ← B（B 侧写） |
| `getClientResponseContext()` | `RpcContextAttachment` | 消费者读取 Provider 回传 | 读 | A ← B（A 侧读） |

底层存储全部是 Dubbo 自研的 `InternalThreadLocal`（仿 Netty `FastThreadLocal`）：

```java
public class InternalThreadLocal<V> extends ThreadLocal<V> {
```

关键在于 **`getServerContext()` 的 `setAttachment` 被重写了**，它并不写进当前的 ThreadLocal，而是转发到 ServerResponseContext：

```java
@Override
    // ...
public RpcContextAttachment setObjectAttachment(String key, Object value) {
    RpcContext.getServerResponseContext().setObjectAttachment(key, value);
    return this;
}
```

```java
@Override
    // ...
public Object getObjectAttachment(String key) {
    Object fromServerResponse = RpcContext.getServerResponseContext().getObjectAttachment(key);
    if (fromServerResponse == null) {
        fromServerResponse = RpcContext.getClientResponseContext().getObjectAttachment(key);
    }
    return fromServerResponse;
}
```

而 `getServerAttachment()` 的写入就只是普通 ThreadLocal 赋值，出了 Provider 的线程就没了：

```java
public RpcContextAttachment setObjectAttachment(String key, Object value) {
    if (value == null) {
        attachments.remove(key);
    } else {
        attachments.put(key, value);
    }
    return this;
}
```

**结论：Provider 想回传数据给 Consumer，必须用 `RpcContext.getServerContext().setAttachment(...)`；用 `getServerAttachment()` 写只会留在本机。**

## Three Transparent Paths of attachment

### Consumer -> Provider

`ConsumerContextFilter` 负责把消费者写的 attachment 打包进 invocation：

```java
public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
    RpcContext.getServiceContext().setInvoker(invoker).setInvocation(invocation);

    RpcContext context = RpcContext.getClientAttachment();
    context.setAttachment(REMOTE_APPLICATION_KEY, invoker.getUrl().getApplication());
        // ...
    Map<String, Object> contextAttachments =
            RpcContext.getClientAttachment().getObjectAttachments();
    if (CollectionUtils.isNotEmptyMap(contextAttachments)) {
        // ...
        ((RpcInvocation) invocation).addObjectAttachments(contextAttachments);
    }
```

Provider 侧由 `ContextFilter` 把它读进 `getServerAttachment()`：

```java
Map<String, Object> attachments = invocation.getObjectAttachments();
        // ...
RpcContext context = RpcContext.getServerAttachment();
        // ...
if (CollectionUtils.isNotEmptyMap(attachments)) {
    if (context.getObjectAttachments().size() > 0) {
        context.getObjectAttachments().putAll(attachments);
    } else {
        context.setObjectAttachments(attachments);
    }
}
```

### Provider -> Consumer (Callback)

只有写进 Response 的那两类 attachment 会随响应回去：

```java
public void onResponse(Result appResponse, Invoker<?> invoker, Invocation invocation) {
    // pass attachments to result
    if (CollectionUtils.isNotEmpty(supportedSelectors)) {
        for (PenetrateAttachmentSelector supportedSelector : supportedSelectors) {
            Map<String, Object> selected = supportedSelector.selectReverse(
                    invocation, RpcContext.getClientResponseContext(), RpcContext.getServerResponseContext());
            if (CollectionUtils.isNotEmptyMap(selected)) {
                appResponse.addObjectAttachments(selected);
            }
        }
    } else {
        appResponse.addObjectAttachments(
                RpcContext.getClientResponseContext().getObjectAttachments());
    }
    appResponse.addObjectAttachments(RpcContext.getServerResponseContext().getObjectAttachments());
    removeContext();
}
```

注意这段代码在 3.3.6 里多了一条分支：若存在 `PenetrateAttachmentSelector` 扩展，先让 selector 的 `selectReverse(...)` 挑出要回传的键；**只有没有配置 selector 时**才整包搬运 `getClientResponseContext()` 的 attachment。`getServerResponseContext()` 的则无条件整包追加。

消费侧再把它读回来：

```java
public void onResponse(Result appResponse, Invoker<?> invoker, Invocation invocation) {
    // ...
    Map<String, Object> map = appResponse.getObjectAttachments();
    RpcContext.getClientResponseContext().setObjectAttachments(map);
    removeContext(invocation);
}
```

### Automatic Transparent Passing of Implicit Parameters (A -> B -> C)

当 Provider B 又要作为消费者调用下游 C 时，B 收到的上游 attachment 会自动带进新请求——这就是「隐式参数透传」的源码依据，**实现点在 `ConsumerContextFilter` 而不是 `AbstractClusterInvoker`**：

```java
} else {
    ((RpcInvocation) invocation)
            .addObjectAttachments(RpcContext.getServerAttachment().getObjectAttachments());
}
```

> [!WARNING]
> `AbstractClusterInvoker.java` 里确实有一段与 "binding attachments into invocation" 相关的代码，但它**已被注释掉**，不是现行透传路径。任何引用该处解释透传行为的说法都已过时。

## Generic Invocation

泛化调用让消费方在没有服务接口 API 包的情况下发起调用，入口是 `GenericService`：

```java
public interface GenericService {

// ...
    Object $invoke(String method, String[] parameterTypes, Object[] args) throws GenericException;

    default CompletableFuture<Object> $invokeAsync(String method, String[] parameterTypes, Object[] args)
            throws GenericException {
        Object object = $invoke(method, parameterTypes, args);
        if (object instanceof CompletableFuture) {
            return (CompletableFuture<Object>) object;
        }
        return CompletableFuture.completedFuture(object);
    }
}
```

相关常量：

```java
String GENERIC_KEY = "generic";
    // ...
String $INVOKE = "$invoke";

String $INVOKE_ASYNC = "$invokeAsync";

String GENERIC_PARAMETER_DESC = "Ljava/lang/String;[Ljava/lang/String;[Ljava/lang/Object;";
```

两个 Filter 分别守两端，注册在 `dubbo-rpc-api` 的 Filter 扩展文件里：

```properties
# dubbo-rpc/dubbo-rpc-api/src/main/resources/META-INF/dubbo/internal/org.apache.dubbo.rpc.Filter
echo=org.apache.dubbo.rpc.filter.EchoFilter
generic=org.apache.dubbo.rpc.filter.GenericFilter
genericimpl=org.apache.dubbo.rpc.filter.GenericImplFilter
token=org.apache.dubbo.rpc.filter.TokenFilter
```

```java
@Activate(group = CommonConstants.PROVIDER, order = -20000)
public class GenericFilter implements Filter, Filter.Listener, ScopeModelAware {
```

消费侧的 `GenericImplFilter` 条件不同——`@Activate(group = CommonConstants.CONSUMER, value = GENERIC_KEY, order = 20000)`，只有 URL 上声明了 `generic` 才激活。

`generic` 的取值决定泛化序列化方式（`CommonConstants.java`）：

| 取值 | 含义 |
| :--- | :--- |
| `true` | 默认泛化（Map/Pojo 互转） |
| `nativejava` | Java 原生序列化透传 |
| `gson` | Gson 反序列化成 Map |
| `bean` | 反序列化成 Bean |
| `protobuf-json` | Protobuf JSON 格式 |

**Triple 协议下泛化同样支持**：`TripleInvoker` 对 `$invoke` 有专门分支，泛化请求会被强制走 wrapper 打包：

```java
if (methodDescriptor == null) {
    if (RpcUtils.isGenericCall(
            ((RpcInvocation) invocation).getParameterTypesDesc(), invocation.getMethodName())) {
        // Only reach when server generic
        methodDescriptor = ServiceDescriptorInternalCache.genericService()
                .getMethod(invocation.getMethodName(), invocation.getParameterTypes());
    } else if (RpcUtils.isEcho(
            ((RpcInvocation) invocation).getParameterTypesDesc(), invocation.getMethodName())) {
        methodDescriptor = ServiceDescriptorInternalCache.echoService()
                .getMethod(invocation.getMethodName(), invocation.getParameterTypes());
    }
```

三件事最终都收敛到「要不要套 wrapper」这一个判定上：

```java
public static boolean needWrap(
        MethodDescriptor methodDescriptor, Class<?>[] parameterClasses, Class<?> returnClass) {
    String methodName = methodDescriptor.getMethodName();
    // generic call must be wrapped
    if (CommonConstants.$INVOKE.equals(methodName) || CommonConstants.$INVOKE_ASYNC.equals(methodName)) {
        return true;
    }
    // echo must be wrapped
    if ($ECHO.equals(methodName)) {
        return true;
    }
    boolean returnClassProtobuf = isProtobufClass(returnClass);
    // Response foo()
    if (parameterClasses.length == 0) {
        return !returnClassProtobuf;
    }
```

> [!NOTE]
> 「Triple 不支持泛化调用」的说法在 3.3.6 源码里找不到依据。`TripleInvoker`、`ReflectionPackableMethod` 都对 `$invoke` 有显式支持分支。

## Invocation Interface and RpcInvocation

`Invocation` 是贯穿整条调用链的核心载体（接口 `org.apache.dubbo.rpc.Invocation`，默认实现 `RpcInvocation`）。3.3.6 的接口方法（非 `@Experimental` 的稳定 API）可分成几组：

| 分组 | 方法 | 含义 |
| :--- | :--- | :--- |
| 调用目标 | `getMethodName()` / `getServiceName()` / `getTargetServiceUniqueName()` / `getProtocolServiceKey()` | 方法名、接口名、唯一服务名、协议级 serviceKey |
| 参数 | `getParameterTypes()` / `getArguments()` | 参数类型数组与实参数组 |
| 隐式参数 | `getObjectAttachments()` / `getObjectAttachment(key)` / `setObjectAttachment(key, value)` 等 | 3.0 起用 `Object` 型 attachment 取代旧 `String` 型（`getAttachments()` 仍保留兼容） |
| 上下文 | `@Transient Invoker<?> getInvoker()` / `getServiceModel()` / `getModuleModel()` | 当前 Invoker 与模型，标 `@Transient` 不随调用序列化 |
| 自定义属性 | `put(key, value)` / `get(key)` / `getAttributes()` | 调用级 KV，供 `ClusterFilter` / `Filter` 临时存数据（如各 Filter 埋的 `*_START_TIME`） |

两个容易被忽略的点：

- **`getInvoker()` 是 `@Transient`**。它用于运行期取上下文，但不会被序列化进网络报文——跨进程时该字段为空，所以 Provider 端不能依赖 `invocation.getInvoker()` 拿到消费端的 Invoker。
- **`Object` 型 attachment 是 3.x 主线**。`getAttachments()` 返回 `Map<String,String>`，`getObjectAttachments()` 返回 `Map<String,Object>`；跨进程透传时对象会被序列化，框架默认用 `getObjectAttachmentWithoutConvert` 以绕过字符串转换（见 Filter 篇 `TokenFilter`）。

`RpcInvocation` 还实现了 `addInvokedInvoker` / `getInvokedInvokers`（`Invocation.java`），用于 Cluster 重试时记录已试过的 Invoker，目前**仅消费侧**使用。

## RpcInvocation Object Body (P2 blind spots)

### Full field table (dubbo-rpc-api `RpcInvocation`)
`RpcInvocation` 直接 `implements Invocation`，**没有** `AbstractInvocation` 基类；共 19 个字段（含 1 个 lock），**没有** `invocationId` / `id` 字段，也没有 `sentinel`，唯一锁是 `attachmentLock`（`ReentrantLock`）。

| 字段 | 类型 | transient | 含义 |
| :--- | :--- | :--- | :--- |
| `targetServiceUniqueName` | `String` | 否 | 目标服务唯一名 |
| `protocolServiceKey` | `String` | 否 | 协议级 service key |
| `serviceModel` | `ServiceModel` | 否 | 服务模型元数据 |
| `methodName` | `String` | 否 | 方法名 |
| `interfaceName` | `String` | 否 | 接口名（= `getServiceName()`） |
| `parameterTypes` | `Class<?>[]` | **是** | 参数类型数组（不跨网，跨网用 desc） |
| `parameterTypesDesc` | `String` | 否 | 参数类型描述串，序列化用 |
| `compatibleParamSignatures` | `String[]` | 否 | 兼容参数签名 |
| `arguments` | `Object[]` | 否 | 方法实参 |
| `attachments` | `Map<String, Object>` | 否 | 跨网络透传 KV |
| `attachmentLock` | `Lock` | **是** | 附件并发锁 |
| `attributes` | `Map<Object, Object>` | **是** | 进程内调用链上下文，**不序列化** |
| `invoker` | `Invoker<?>` | **是** | 当前 invoker（见下） |
| `returnType` | `Class<?>` | **是** | 返回值类型 |
| `returnTypes` | `Type[]` | **是** | 泛型返回值类型 |
| `invokeMode` | `InvokeMode` | **是** | 调用模式（SYNC/ASYNC/FUTURE） |
| `invokedInvokers` | `List<Invoker<?>>` | **是** | 已调用 invoker 列表（Cluster 重试用） |

注：`parameterTypes` 是 `transient`，真正跨网络的是 `parameterTypesDesc`（字符串描述，`initParameterDesc()` ）。

### Pitfall: `attachments` is STILL `Map<String, Object>` in 3.x
⚠️ 不要以为 3.x 把 `attachments` 收紧成了 `Map<String, String>`。字段始终是 `Map<String, Object>`（`RpcInvocation.java`）；`Map<String, String>` **只出现在 `@Deprecated` 兼容接口**与 `AttachmentsAdapter.ObjectToStringMap` 视图里。
- 规范的 Object 路径 API **未废弃**：`getObjectAttachments()`、`setObjectAttachment(String, Object)`、`addObjectAttachments(Map<String, Object>)`、`getObjectAttachment(String)`。
- `Map<String, String>` 仅见于废弃适配：`getAttachments()`（包成 `AttachmentsAdapter.ObjectToStringMap`）、`setAttachments(Map<String,String>)`、`addAttachments(Map<String,String>)`。
- 新代码用 `getObjectAttachment` / `setObjectAttachment`；避免废弃的 `getAttachment(String)`。

### Pitfall: `attributes` vs `attachments`
- `attachments`（`Map<String, Object>`）是跨网络透传 KV，经 `readAttachments()` / `writeAttachments()` 序列化（`DecodeableRpcInvocation.java`）。
- `attributes`（`Map<Object, Object>`）是 **`transient`**，源码注释明确「Only used on the caller side, will not appear on the wire」（`RpcInvocation.java`）——它是进程内单次调用链上下文，**从不序列化**。不要把它当透传通道。

### Pitfall: invocation id is NOT a field
⚠️ 没有 `invocationId` / `id` 字段。id 以 `ID_KEY` 为 key 存于 `attachments`：
- 读取：`RpcUtils.getInvocationId(Invocation)` → `inv.getAttachment(ID_KEY)`（`RpcUtils.java`）。
- 生成：`RpcUtils.attachInvocationIdIfAsync()` 用模块级静态 `AtomicLong`（`RpcUtils.java`）。

### Request/Response correspondence
- 请求 = `RpcInvocation`（实现 `Invocation`）。
- 响应 = `Result` 接口（`Result.java`），两个实现：`AppResponse`（具体结果）与 `AsyncRpcResult`（异步包装，实现 `CompletionStage<AppResponse>`）。
- `RpcContext` 通过 `InternalThreadLocal` `SERVICE_CONTEXT` 绑定当前 invocation（`RpcContext.java`，`setInvocation` ）；注意 `getInvocation()` 自身已 `@Deprecated`。

## Pitfall List

| 直觉写法 | 源码实际 | 后果 |
| :--- | :--- | :--- |
| 「`sent=true` 是不等响应」 | `sent` 控制发送是否阻塞等待写入 | 调优方向完全错 |
| 「用 `oneway=true` 配置单向调用」 | 无 `oneway` key，须 `return=false` | 配置不生效 |
| 「`asyncRpcResult.getCompletableFuture()`」 | 只有 `getResponseFuture()` | 编译不过 |
| 「`getServerAttachment().setAttachment()` 能回传」 | 只写本机 ThreadLocal，回传须 `getServerContext()` | 数据静默丢失 |
| 「透传逻辑在 `AbstractClusterInvoker`」 | 该处代码已注释，实际在 `ConsumerContextFilter` | 排查找错文件 |
| 「`RpcContext.getFuture()` 已废弃」 | 废弃的是 `getContext()`，方法本身无 `@Deprecated` | 误改代码 |
| 「Triple 不支持泛化」 | `TripleInvoker` 有 `$invoke` 专门分支 | 误判能力边界 |

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Consumer](/docs/CS/Framework/Dubbo/Consumer.md)
- [Filter](/docs/CS/Framework/Dubbo/Filter.md)
- [Triple](/docs/CS/Framework/Dubbo/Triple.md)
- [ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md)

## References

1. [Dubbo 异步调用官方文档](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/service/async-call/)
2. [Dubbo 泛化调用官方文档](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/service/generic-reference/)
3. [dubbo-rpc-api 源码](https://github.com/apache/dubbo/tree/3.3/dubbo-rpc/dubbo-rpc-api)

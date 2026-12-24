## Introduction

[Apache Dubbo](https://dubbo.apache.org/) 是一套 Java 的 RPC 与服务治理框架：它既负责把一次跨进程调用变成字节发出去，也负责在发出去之前决定「发给谁、发几个、失败了怎么办」，还顺手把地址发现、配置下发、限流、鉴权、指标这些治理动作包了进去。

它同样没有「一个魔法优化撑起全部」的叙事。Dubbo 的形状是被一个约束推出来的：**业务代码只写接口，而协议、序列化、注册中心、路由规则、容错策略全部要能在不改业务代码的前提下被换掉**。下面每条设计，都是对这个约束的一次回答。

| 设计 | 带来的直接后果 |
| :-- | :-- |
| 所有配置收敛成一条 `URL` | 任何扩展点的参数都从 `url.getParameter(...)` 读，配置优先级只在一个地方实现，扩展点不需要各自解析配置 |
| `@SPI` + `@Adaptive` / `@Activate` | 用哪个实现由运行时 URL 上的参数决定，编译期不依赖任何具体实现类——「换实现不改代码」的落点 |
| 一切调用收敛到 `Invoker.invoke(Invocation)` | 代理、Mock、Stub、集群、协议都是 `Invoker` 的装饰，谁套在谁外面就决定语义 |
| `Cluster` 把 `List<Invoker>` 伪装成一个 `Invoker` | 容错 / 路由 / 负载均衡可以叠加组合，而调用方看不出底下有几个节点 |
| `Protocol` 之下再分 `Exchange` 与 `Transport` | 换协议（dubbo ↔ tri）不动传输，换传输（netty4）不动 RPC 语义 |
| 三层域模型 + 每层一个 `ExtensionDirector` | 扩展实例的作用域可枚举、可推导；销毁顺序与创建顺序相反 |

读之前先校准几处直觉，每条都在下文或专题页里有出处：

- `retries` 默认 **2**、`timeout` 默认 **1000ms**（`CommonConstants` 的 `DEFAULT_RETRIES` / `DEFAULT_TIMEOUT`），不是老资料里的 3 次与 3000ms
- 服务端线程数默认 **200**，线程名前缀 **`Dubbo`**（`DEFAULT_THREADS` / `DEFAULT_THREAD_NAME`）
- 三个默认端口：Dubbo 协议 **20880**、Triple **50051**、QoS **22222**
- 单包上限 **8MB**（`dubbo-remoting-api` 的 `Constants.DEFAULT_PAYLOAD`），超了直接拒，不是自动分片
- 优雅停机默认等 **10000ms**（`DEFAULT_SERVER_SHUTDOWN_TIMEOUT`），`delay` 默认 **`null`** 即不延迟暴露
- 协议名是 **`tri`** 不是 `triple`：`META-INF/dubbo/internal/org.apache.dubbo.rpc.Protocol` 里注册的是 `tri` / `grpc` / `rest2`，三者都是 `TripleProtocol` 一族的实现
- 3.3.6 主仓库的序列化只有 **hessian2 / fastjson2**，注册中心只有 **nacos / zookeeper**（Redis、Consul、Etcd 在 `org.apache.dubbo.extensions` 里，不在主仓库）

## Source Baseline

本子树所有源码引证都以这份官方源码树为准，路径口径与默认值的取证方式先在这里说清，后文不再重复：

`E:\Projects\dubbo-336`

- 版本取自根 `pom.xml` 的 `<revision>3.3.6</revision>`
- 它是**源码树**：`dubbo-rpc`、`dubbo-cluster`、`dubbo-registry`、`dubbo-remoting`、`dubbo-config` 等模块都在，可以直接 grep 与断点
- 文中路径一律相对 `src/main/java` 根（如 `org/apache/dubbo/rpc/cluster/support/AbstractClusterInvoker.java`），不写行号；片段为原文摘录，省略处标 `// ...`
- 默认值优先取 `org.apache.dubbo.common.constants` 下的常量字段，其次取各 Config 类的字段默认值，取不到才退回官方文档

3.3.6 的模块划分（与本子树各篇的归属一一对应）：

| 模块 | 3.3.6 里的子模块 | 对应专题 |
| :-- | :-- | :-- |
| `dubbo-rpc` | `api` / `dubbo` / `injvm` / `triple` | [Protocol](/docs/CS/Framework/Dubbo/Protocol.md)、[Triple](/docs/CS/Framework/Dubbo/Triple.md) |
| `dubbo-cluster` | 目录、路由、负载均衡、容错 | [cluster](/docs/CS/Framework/Dubbo/cluster.md)、[Router](/docs/CS/Framework/Dubbo/Router.md)、[LoadBalance](/docs/CS/Framework/Dubbo/LoadBalance.md) |
| `dubbo-registry` | `api` / `multicast` / `multiple` / `nacos` / `zookeeper` | [registry](/docs/CS/Framework/Dubbo/registry.md) |
| `dubbo-remoting` | `api` / `netty` / `netty4` / `http12` / `http3` / `websocket` / `zookeeper-curator5` | [remoting](/docs/CS/Framework/Dubbo/remoting.md)、[Transporter](/docs/CS/Framework/Dubbo/Transporter.md) |
| `dubbo-config` | `api` / `spring` / `spring-boot` | [ServiceConfig](/docs/CS/Framework/Dubbo/ServiceConfig.md)、[config](/docs/CS/Framework/Dubbo/config.md) |
| `dubbo-configcenter` | `apollo` / `file` / `nacos` / `zookeeper` | [ConfigCenter](/docs/CS/Framework/Dubbo/ConfigCenter.md) |
| `dubbo-metadata` | 元数据上报与 `MetadataReport` | [Metadata](/docs/CS/Framework/Dubbo/Metadata.md) |
| `dubbo-metrics` | `api` / `default` / `prometheus` / `netty` / `registry` / `metadata` / `tracing` 等 | [Metrics](/docs/CS/Framework/Dubbo/Metrics.md) |

## Quick Start

一个最小可跑的服务只需要三样东西：应用名、注册中心地址、要暴露的服务。Spring Boot 场景下这三样都是配置：

```yaml
dubbo:
  application:
    name: demo-provider
  registry:
    address: zookeeper://127.0.0.1:2181
  protocol:
    name: tri
    port: 50051
  consumer:
    timeout: 3000
```

服务端实现类上标 `@DubboService`，消费端字段上标 `@DubboReference`，两者都由 starter 在启动时翻译成 `ServiceConfig` / `ReferenceConfig`。手写 API 时走的是同一条装配线：`DubboBootstrap.getInstance().application(...).registry(...).protocol(...).service(...).start()`，消费端把 `.service(...)` 换成 `.reference(...)`，`start()` 之后再 `reference.get()` 拿到代理。

`getInstance()` 是无参单例，源码写得很直白——一个进程只有一个 `DubboBootstrap`，缺省挂在默认的 `ApplicationModel` 上：

```java
public static DubboBootstrap getInstance() {
    if (instance == null) {
        synchronized (DubboBootstrap.class) {
            if (instance == null) {
                instance = DubboBootstrap.getInstance(ApplicationModel.defaultModel());
            }
        }
    }
    return instance;
}
```

这也解释了一个常见困惑：为什么「只 `new` 了一个 bootstrap」却能看到别的模块也被一起启停——它们共享同一个应用域模型，启停是应用级的。

想跑通整条链路，最省事的是用仓库自带的 `dubbo-demo`：`dubbo-demo-api` 定接口与模型，`dubbo-demo-spring-boot` 是注解版，`dubbo-demo-spring-boot-idl` 是 IDL 版。构建只要一条命令：

```shell
mvn install -Dmaven.test.skip=true
```

启动期的完整时序（谁建域模型、配置在哪一层合并、`export` 与 `refer` 各自做什么）见 [Start](/docs/CS/Framework/Dubbo/Start.md)。

## Architecture

Dubbo 的代码分成十层，但真正决定「一个对象归谁管、什么时候死」的是**三层域模型**。两层的关系是：十层是横向的功能切分，域模型是纵向的实例归属。

<div style="text-align: center;">

![三层域模型：一个扩展实例到底归谁](./img/dubbo-domains.svg)

</div>

<p style="text-align: center;">图 1. 三层域模型：一个扩展实例到底归谁：三条是从大到小的持有关系，从进程到应用再到模块；谁创建谁负责销毁，销毁方向与创建相反。</p>

> [!TIP]
> 每个 `ScopeModel` 都有自己的 `ExtensionDirector`；查扩展实例时像类加载器一样先查本层，找不到再逐级向上继承父层的实例。

源码里这层关系是显式的：`ModuleModel` 的构造器先按 `ExtensionScope.MODULE` 建自己的作用域，再把 `this` 挂到应用上：

```java
protected ModuleModel(ApplicationModel applicationModel, boolean isInternal) {
    super(applicationModel, ExtensionScope.MODULE, isInternal);
    synchronized (instLock) {
        Assert.notNull(applicationModel, "ApplicationModel can not be null");
        this.applicationModel = applicationModel;
        applicationModel.addModule(this, isInternal);
```

十层各自的责任边界与 3.3.6 的归属：

| 层级 | 职责 | 3.3.6 归属 |
| :-- | :-- | :-- |
| Service | 业务接口契约 | 用户代码 |
| Config | `ServiceConfig` / `ReferenceConfig` 配置对象 | `dubbo-config-api` |
| Proxy | 生成客户端 Stub 与服务端 Skeleton | `dubbo-rpc-api`，默认 `javassist` |
| Registry | 地址注册与发现 | `dubbo-registry-api` + 各实现 |
| Cluster | 路由 + 负载均衡 + 容错 | `dubbo-cluster` |
| Monitor | 调用统计 | 3.x 由 `dubbo-metrics` 取代 |
| Protocol | 把 `Invoker` 变成一次真实调用 | `dubbo-rpc/*` |
| Exchange | 请求-响应语义、同步转异步 | `dubbo-remoting-api` 的 `exchange` 包 |
| Transport | 网络传输抽象 | `dubbo-remoting-netty4` |
| Serialize | 可插拔序列化 | 主仓库仅 hessian2 / fastjson2 |

十层的逐层展开、每层对应的 SPI 接口与默认实现、以及层间单向依赖的证据见 [Architecture](/docs/CS/Framework/Dubbo/Architecture.md)。

### Five Abstractions

十层听起来复杂，落到代码里只有五个抽象在承担职责，它们的关系是「一个集合 + 三层筛选」：

- `Invoker`：一个服务节点。本地调用、远程调用、集群调用全部向它靠拢，`Protocol.refer()` 的返回值就是它
- `Directory`：节点集合，可看作会变的 `List<Invoker>`，随注册中心推送刷新
- `Router`：从集合里筛**子集**（3.3.6 里实现全是 `*StateRouter`：条件、标签、脚本、亲和、Mesh 规则）
- `LoadBalance`：从子集里挑**一个**（默认 `random`，另有 roundrobin / leastactive / shortestresponse / consistenthash / adaptive）
- `Cluster`：把集合伪装成一个 `Invoker`，并决定失败后怎么重试（failover / failfast / failsafe / failback / forking / broadcast / available / mergeable / zoneaware，外加 mock / scope 两个包装）

顺序固定为 **Router 筛子集 → LoadBalance 选一个 → 失败由 Cluster 重试**。混淆「Router 返回子集」与「LoadBalance 返回一个」是最常见的表述错误，也是排查「选不到节点」时最容易找错层的原因。

### Protocols in 3.3.6

Dubbo 不绑定特定协议，但主仓库里实际存在的协议模块很少，这张表决定你能直接 `protocol="xxx"` 用什么：

| 协议名 | 实现类 | 默认端口 |
| :-- | :-- | :-- |
| `dubbo` | `DubboProtocol` | 20880 |
| `tri` / `grpc` / `rest2` | `TripleProtocol` 一族（`GrpcProtocol` / `RestProtocol`） | 50051 |
| `injvm` | `InjvmProtocol` | 0（同进程直连，不走网络） |

`tri` 默认序列化是 **hessian2** 而不是 Protobuf（只有 PB 生成的类走直通），这一点在 [Triple](/docs/CS/Framework/Dubbo/Triple.md?id=serialization-first-check-whether-it-is-a-protobuf-type) 里有源码证据。

### Transport

`AbstractServer.doOpen()` 创建 Netty Server 并用 NIO；请求经 `NettyServer` → `AllChannelHandler` → 业务线程池 → `DubboProtocol` 的 `invoke()` → `received` → `handleRequest` → `reply()` 完成分发。注册侧由 `RegistryProtocol` 创建 Registry 并执行注册。

派发策略（Dispatcher 五种模型）、线程池实现与两侧默认值见 [Transporter](/docs/CS/Framework/Dubbo/Transporter.md) 与 [ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md)，底层 remoting 抽象见 [remoting](/docs/CS/Framework/Dubbo/remoting.md)。

## Startup and Bootstrap

启动这件事在 3.x 只有一条路：所有入口最后都汇到 `DubboBootstrap.start()`，由 `DefaultApplicationDeployer` 负责建域模型、合并配置、导出与引用。

<div style="text-align: center;">

![启动时序：从 start() 到可调用](./img/dubbo-startup.svg)

</div>

<p style="text-align: center;">图 2. 启动时序：从 start() 到可调用：左列六步走完进程才同时具备「导出」与「引用」能力；第 4、5 步对多个 ServiceConfig 可以并发。</p>

三个容易记错的点：

- `DubboBootstrap` **没有被删除也没被取代**，`start()` 只是三行委派给 `DefaultApplicationDeployer`；按 2.x 时代 `ServiceBean` 的监听逻辑去找启动时机一定找错
- `ServiceConfig.export()` 有 `RegisterTypeEnum` 两个入口（`MANUAL_REGISTER` / `AUTO_REGISTER`），手动调用与框架自动导出走的是同一个 `doExport` → `doExportUrls`
- 配置合并发生在 `ConfigManager` 层，优先级是 `-D` 最高、`dubbo.properties` 最低，中间七档见 [config](/docs/CS/Framework/Dubbo/config.md)

延迟暴露（`delay` 默认 `null`）与启动预热（`warmup` 默认 10 分钟）属于治理范畴，见 [Governance](/docs/CS/Framework/Dubbo/Governance.md)。

跑在 Spring 里的应用不会自己调 `DubboBootstrap.start()`：入口换成容器事件，`ContextRefreshedEvent` 才触发 `deployer.start()`，`@DubboService` / `@DubboReference` 只是被翻译成 `ServiceBean` / `ReferenceBean`。这条链、以及 Actuator 与 Boot 3 的端口复用，见 [SpringBoot](/docs/CS/Framework/Dubbo/SpringBoot.md)。

## Request Lifecycle

进程回答了「谁在处理」，这一节回答「一次调用怎么走」。下图是主干，左列十步，右列是四个最容易被讲错的边界：

<div style="text-align: center;">

![一次调用：上行与下行的同一根骨架](./img/dubbo-call-chain.svg)

</div>

<p style="text-align: center;">图 3. 一次调用：上行与下行的同一根骨架：左列前 7 步都在消费方进程里，第 8 步才开始过网线；结果沿同一条链路反向回来。</p>

1. **代理**：`ProxyFactory` 生成接口代理，把方法调用拼成 `Invocation`（方法名、参数类型、参数值、attachments）。默认 `javassist`，`proxy=` 参数可以换 `jdk`。→ [Consumer](/docs/CS/Framework/Dubbo/Consumer.md)

2. **Mock 判定**：`MockClusterInvoker` 先看 `mock` 配置决定是否直接返回本地结果，正常路径继续往下。→ [Governance](/docs/CS/Framework/Dubbo/Governance.md?id=mock-service-degradation)

3. **容错入口**：`ClusterInvoker`（默认 `failover`）持有 `Directory`，重试循环就在这里，`retries` 默认 2（最多调 `retries+1` 次，业务异常不重试）。→ [cluster](/docs/CS/Framework/Dubbo/cluster.md)

4. **取全集**：`Directory.list(invocation)` 返回当前可用的全量 `Invoker`；`RegistryDirectory` 靠注册中心推送刷新这份列表。→ [registry](/docs/CS/Framework/Dubbo/registry.md)

5. **筛子集**：`StateRouter` 链按规则把全集裁成子集（`BitList`）。条件 / 标签 / 脚本 / 亲和 / Mesh 规则各是一个 Router。→ [Router](/docs/CS/Framework/Dubbo/Router.md)

6. **选一个**：`LoadBalance.select()` 在子集里挑一个，默认 `random`。子集为空时抛出 `No provider available for the service ...`。→ [LoadBalance](/docs/CS/Framework/Dubbo/LoadBalance.md)

7. **进协议**：`Protocol` 的实现（`DubboProtocol` 或 `TripleProtocol`）负责序列化与组包，并从 `ExchangeClient` 拿连接。→ [Protocol](/docs/CS/Framework/Dubbo/Protocol.md)

8. **过网线**：`HeaderExchangeChannel` 把同步调用转成异步请求（`DefaultFuture` 按 request id 唤醒），`Transport` 交给 Netty 真正发字节。→ [remoting](/docs/CS/Framework/Dubbo/remoting.md)

9. **服务端派发**：`NettyServer` 收包 → `Dispatcher`（默认 `all`）→ 业务线程池 → `DubboProtocol` 的 `reply()` 回到协议层。→ [ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md)

10. **服务端链路**：Filter 链环绕 → `Invoker`（`Wrapper` 包装的服务实现）反射调用 → 结果沿原链路反向回到消费方。→ [Provider](/docs/CS/Framework/Dubbo/Provider.md)、[Filter](/docs/CS/Framework/Dubbo/Filter.md)

### Invocation Semantics

一次调用有三个相互独立的开关，混淆它们是最常见的线上事故来源：

- `async`：是否异步拿结果（`RpcContext` / `CompletableFuture`）
- `return`：是否需要返回值。`return=false` 推导出「单向调用」，**没有 `oneway` 这个 key**
- `sent`：**发送时是否阻塞等写入完成**，不是「不等响应」

四类 `RpcContext`、attachment 的三条透传路径、泛化调用与 `RpcInvocation` 的字段级陷阱见 [Invocation](/docs/CS/Framework/Dubbo/Invocation.md)。

### Filters

Filter 有两条链，套的位置不同语义就不同：**选址前的 `ClusterFilter`**（集群整体视角）与**选址后的 `Filter`**（单个 Invoker 视角），服务端还有一条独立的链。内置 Filter 的 order、`Filter.Listener` 与自定义方式见 [Filter](/docs/CS/Framework/Dubbo/Filter.md)。

## Beyond the Main Line

主干走完，剩下的五件事的共同点是**都不改业务代码，但都在影响业务调用的结果**：

### Governance

路由规则、标签、Mock 降级、QoS、内置限流（`executes` / `tps`）、优雅停机，都是「不动业务代码改行为」的手段。注意两个方向：`actives` 是**消费侧**并发限制，服务端并发限制是 `executes`；Provider 侧**没有** `retries`。见 [Governance](/docs/CS/Framework/Dubbo/Governance.md)。

### Auth

鉴权默认 `basic`，而 `basic` 是 **Base64 明文**，不是加密；`dubbo-spring-security` 信任客户端上下文、不做校验。凭据体系只有 `basic` / `accesskey` 两种，mTLS 支持但 `AuthPolicy` 写死。见 [Auth](/docs/CS/Framework/Dubbo/Auth.md)。

### Metrics and Tracing

3.x 的指标走 `dubbo-metrics`，导出通过 QoS 的 `metrics` 命令；`20888` 是死常量，没有「指标总开关」，实际看 classpath 里有没有 Micrometer。见 [Metrics](/docs/CS/Framework/Dubbo/Metrics.md)。

### Registry and Metadata

3.x 应用级发现注册的是**应用名**，接口到应用名的映射写元数据中心。ZK 上 `/dubbo/mapping/<interface>` 是真实存在的节点——被移除的只是本地缓存 key 的 `mapping/` 前缀。见 [registry](/docs/CS/Framework/Dubbo/registry.md)、[Metadata](/docs/CS/Framework/Dubbo/Metadata.md)。

### Mesh

主仓库里的 Mesh 只有「规则路由 + 地址装配」这一半：`mesh-enable` 与 `providedBy` 拼出 K8s Service 地址，`MeshRuleRouter` 靠 `@Activate(order=-50)` 进入 StateRouter 链。**Proxyless 尚未落地**，别按宣传材料找控制面同步代码。见 [Mesh](/docs/CS/Framework/Dubbo/Mesh.md)。

## Tuning

知道一条调用在每层维护什么，才谈得上往哪边推参数。下面按子系统归类，是起点不是教条：

### Threads and Pools

- 服务端 `threads` 默认 200（`DEFAULT_THREADS`），线程名前缀 `Dubbo`；`jstack` 里认这个前缀定位业务线程
- 派发策略默认 `all`：所有消息进业务线程池。IO 密集、且业务处理极快时才会考虑换 `direct` / `message`，换之前先确认业务代码真的不吃阻塞
- 消费侧 `actives` 与 `executes` 是两回事，前者限并发请求数、后者限服务端每秒执行次数

### Connections and Protocol

- 协议选型先看语义需求：需要 HTTP/2 双向流、gRPC 兼容或跨语言，选 `tri`；纯 Java 内部调用且要最低开销，`dubbo` 仍然更轻
- 单包上限 8MB（`DEFAULT_PAYLOAD`），超限直接报错；大对象要么改协议上限，要么改设计
- 序列化主仓库只有 hessian2 / fastjson2：hessian2 兼容性最好，fastjson2 更快但对类型更挑

### Timeouts and Retries

- `timeout` 默认 1000ms，`retries` 默认 2。**两者相乘才是最坏等待时间**，`failover` 下最坏是 3 次 × 1s
- 重试只对幂等调用有意义；非幂等接口开重试等于放大重复写的概率

### Shutdown

- 优雅停机默认等 10000ms（`dubbo.service.shutdown.wait`），滚动发布要留出比它更长的摘流窗口
- 停机顺序是「先模块后应用后框架」，各阶段做了什么见 [Governance](/docs/CS/Framework/Dubbo/Governance.md?id=applicationdeployer-destroy-order)

## Troubleshooting

调优处理「还没坏」，这一节处理「已经坏了」。坏在不同层，观测手段完全不同，所以第一步不是看日志，是判断症状属于哪一层：

| 症状 | 先看 | 判据 |
| :-- | :-- | :-- |
| 启动即失败、报找不到注册中心 | `RegistryConfig.address` 与网络连通 | 应用根本没进 `initialize` 完成态，与协议层无关 |
| `No provider available for the service ...` | `Directory` 是否有地址、Router 是否筛空 | 全集为空是注册/订阅问题；全集非空但子集空是路由规则问题 |
| 调用超时但服务端日志显示已处理 | `timeout`、`retries` 与业务耗时 | 超时是消费侧计时，服务端「已处理」不代表在窗口内返回 |
| 大量 `RpcException: ... payload ...` | 单包大小与序列化方式 | 8MB 上限与协议层拦截，跟线程池无关 |
| 线程池打满、请求排队 | `threads`、Dispatcher、下游耗时 | 业务线程被阻塞时先查业务代码，不是先加线程 |
| 序列化报类找不到 / 字段对不上 | 两端接口版本与序列化实现 | hessian2 对类结构敏感，跨版本升级要按兼容规则改 |

服务端排查优先用 **QoS 22222**：`telnet 127.0.0.1 22222` 之后 `ls` 看服务列表、`count` 看调用统计、`metrics` 看指标。比临时加日志快，且不重启进程。

## Common Pitfalls

上面是「症状 → 层」，下面这批是「配置/认知 → 反直觉行为」，两者互补：

> [!WARNING]
> 下面每一条都是「看起来没问题，但行为与直觉不符」的类型，排查时优先怀疑它们。

1. **协议名是 `tri` 不是 `triple`**：`grpc` / `rest2` 同理，都是 `TripleProtocol` 家族的注册名。
2. **Triple 默认序列化是 hessian2**：只有 Protobuf 生成的类走直通，不是「用 Triple 就自动 Protobuf」。
3. **路由实现全改名 `*StateRouter`**：`ConditionRouter` / `TagRouter` 在 3.3.6 里**不存在**，按旧类名 grep 一定扑空。
4. **条件路由没有 `in` / `not in` / `matches` / `any`**：只认 `&`、`=`、`!=`、`,` 这套语法。
5. **`sent` 是「发送阻塞等写入完成」**，不是「不等响应」；也**没有 `oneway` 这个 key**，单向由 `return=false` 推导。
6. **`actives` 在消费侧**（`ActiveLimitFilter` 的 group 是 CONSUMER），服务端并发限制是 `executes`；Provider 侧**没有** `retries`。
7. **`dubbo.service.shutdown.wait` 默认 10000ms**，滚动发布不等够就会出现请求被截断。
8. **`delay` 默认 `null`**，不是 -1；`warmup` 默认 10 分钟，权重按 uptime 线性恢复。
9. **配置优先级 `-D` 最高、`dubbo.properties` 最低**，中间七档见 [config](/docs/CS/Framework/Dubbo/config.md)；不存在 `DefaultConfigManager` 这个类。
10. **`/dubbo/mapping/<interface>` 在 ZK 上真实存在**：被移除的只是本地缓存 key 的 `mapping/` 前缀，两者不能混为一谈。
11. **`ExporterListener` 没有任何内置实现**（连 SPI 文件都没有），要监听暴露事件用 `ServiceListener`。
12. **认证默认 `basic` 是 Base64 明文**；`dubbo-spring-security` 信任客户端上下文、不做校验；异常码是 `AUTHORIZATION_EXCEPTION=13`。

## Version Notes

3.3.6 是本子树的基线。下面这些是「拿 2.x 或 3.2 的笔记来套会直接错」的结构性事实（均已按源码复核）：

| 事实 | 3.3.6 的真实情况 |
| :-- | :-- |
| 路由类名 | 全部是 `*StateRouter`（`ConditionStateRouter` / `TagStateRouter` / `ScriptStateRouter` / `AffinityStateRouter` / `MeshRuleRouter`） |
| 协议集合 | `dubbo` / `tri` / `grpc` / `rest2` / `injvm`；没有 `mina` 传输，也没有 `hessian` 之外的旧序列化 |
| 序列化集合 | 主仓库只有 hessian2 / fastjson2 |
| 注册中心集合 | 主仓库只有 nacos / zookeeper（Redis、Consul、Etcd 在 `org.apache.dubbo.extensions`） |
| 元数据上报 | `RedisMetadataReport` / `CompositeMetadataReport` / `RetryMetadataReport` 在主仓库不存在；`MetadataReportFactory.DEFAULT="redis"` 是无消费方的死常量 |
| 启动入口 | `DubboBootstrap` 仍在，`ServiceBean` 已不监听事件 |
| 扩展工厂 | 主仓库没有 `SpringExtensionFactory`，也没有 `Cglib` 代理 |

## Ecosystem

同一个位置上还站着这些项目，选型与排障时值得对照：

| 项目 | 与 Dubbo 的关系 |
| :-- | :-- |
| [HSF3](/docs/CS/Framework/HSF/HSF.md) | 阿里内部基于 Dubbo3 衍生的版本，协议与治理能力是同一套思路 |
| [Spring Cloud Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md) | 把 Dubbo 接到 Spring Cloud 体系，注册中心通常共用 Nacos |
| [gRPC](/docs/CS/Framework/gRPC/gRPC.md) | Triple 与它兼容（同 HTTP/2 + 同 proto 语义），但不是薄封装 |
| [Istio](/docs/CS/Framework/Istio/Istio.md) | Mesh 的控制面来源；Dubbo 侧的 `MeshRuleRouter` 消费它的规则 |
| [Nacos](/docs/CS/Framework/nacos/Nacos.md) / [ZooKeeper](/docs/CS/Framework/ZooKeeper/ZooKeeper.md) | 主仓库支持的两种注册中心 |
| [Netty](/docs/CS/Framework/Netty/Netty.md) | 3.3.6 唯一的传输底座 |
| [Comparison](/docs/CS/Framework/Dubbo/Comparison.md) | 与 Spring Cloud、gRPC、Istio 的逐维对比 |

## Source Reading and Debugging

追到代码里的入口有两处：**消费侧**（`dubbo-cluster` 的 `AbstractClusterInvoker` 与 `dubbo-rpc-api` 的 `Protocol`）与**服务端**（`dubbo-remoting-netty4` 的 `NettyServer` 与 `dubbo-rpc-dubbo` 的 `DubboProtocol`）。这一节只讲怎么把它跑起来、把断点挂上去。

### Build from Source

```shell
git clone https://github.com/apache/dubbo.git
cd dubbo
git switch 3.3.6                     # 与本文基线对齐

mvn install -Dmaven.test.skip=true   # 首次构建
```

`dubbo-demo` 里三个模块就是最小可跑的三件套；跑 provider 前先起注册中心（Nacos 或 ZK），否则启动会卡在注册阶段。

### Remote Debugging

```shell
-Ddubbo.application.qos-enable=true   # QoS 默认可用，22222 端口便于线上观测
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005
```

`suspend=n` 是必须的：写成 `y` 会让进程启动即挂住等调试器。排障结束立刻摘掉调试端口。

### In-Process Inspection

- **线程**：`jstack` 里业务线程认 `Dubbo` 前缀；netty 的 IO 线程是 `NettyServerWorker-*`
- **QoS**：`telnet 127.0.0.1 22222`，`ls` / `count` / `metrics_default` 三个命令覆盖大部分「进程还活着吗、调了多少、慢在哪」，命令全集与权限模型见 [Qos](/docs/CS/Framework/Dubbo/Qos.md)
- **指标**：看 classpath 里有没有 Micrometer，再看 `/metrics` 端点是否真的被暴露出来

## How to read this subtree

本页讲的是「一次调用怎么在十层里流动」，以及框架在调用之外替你维护了什么。各子系统的机制分散在下面这些篇里，按因果顺序排列而不是按重要性：

先立模型：三层域模型与十层分层、五个核心抽象、每层的 SPI 接口与默认实现，是 [Architecture](/docs/CS/Framework/Dubbo/Architecture.md) 的范围；扩展实例归属于哪一层、`ExtensionDirector` 怎么逐级查找，是 [ScopeModel](/docs/CS/Framework/Dubbo/ScopeModel.md) 的范围；配置对象有哪些字段、默认值从哪来，是 [ServiceConfig](/docs/CS/Framework/Dubbo/ServiceConfig.md) 与 [config](/docs/CS/Framework/Dubbo/config.md) 的范围；扩展机制本身（`@SPI` / `@Adaptive` / `@Activate`、Wrapper 与 AOP）是 [SPI](/docs/CS/Framework/Dubbo/SPI.md) 的范围。装配与启动的完整时序见 [Start](/docs/CS/Framework/Dubbo/Start.md)。

再看链路：消费侧从代理到集群再到协议的完整调用链、三条 `createProxy` 路径、泛化引用与 Mock，见 [Consumer](/docs/CS/Framework/Dubbo/Consumer.md)；服务端的暴露链路、Filter 与限流见 [Provider](/docs/CS/Framework/Dubbo/Provider.md)；三种调用模式、四类上下文与 attachment 透传见 [Invocation](/docs/CS/Framework/Dubbo/Invocation.md)；拦截器链与 order 排序见 [Filter](/docs/CS/Framework/Dubbo/Filter.md)。

链路两端的技术细节：Dubbo 协议的 16 字节报文与 `Codec2` 见 [Protocol](/docs/CS/Framework/Dubbo/Protocol.md)；Triple 与 gRPC 的兼容边界、同一端口上的 REST 映射见 [Triple](/docs/CS/Framework/Dubbo/Triple.md)；序列化实现与 hessian2 反序列化安全见 [Serialization](/docs/CS/Framework/Dubbo/Serialization.md)；remoting 抽象见 [remoting](/docs/CS/Framework/Dubbo/remoting.md)；服务端生命周期见 [Transporter](/docs/CS/Framework/Dubbo/Transporter.md)；线程模型与默认值见 [ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md)。

HTTP 侧的完整机制单独成篇：REST 的方言激活、路径注册、参数绑定与 OpenAPI 见 [Rest](/docs/CS/Framework/Dubbo/Rest.md)；那套「独立端口 + 命令 SPI」的运维控制台见 [Qos](/docs/CS/Framework/Dubbo/Qos.md)。

框架外的插件层：把动态能力搬到编译期的 GraalVM 流水线见 [Native](/docs/CS/Framework/Dubbo/Native.md)；只在配置了对应键才生效的校验与缓存两个过滤器见 [Extensions](/docs/CS/Framework/Dubbo/Extensions.md)。

容器适配层：Spring Boot 的自动装配与条件、`@DubboService` 扫描、`dubbo.*` 属性绑定、`@DubboReference` 懒代理、Actuator 端点与 Boot 3 的 Servlet 端口复用，见 [SpringBoot](/docs/CS/Framework/Dubbo/SpringBoot.md)。

选址与治理：整体结构见 [cluster](/docs/CS/Framework/Dubbo/cluster.md)，规则语法见 [Router](/docs/CS/Framework/Dubbo/Router.md)，算法见 [LoadBalance](/docs/CS/Framework/Dubbo/LoadBalance.md)；停机、Mock、内置限流见 [Governance](/docs/CS/Framework/Dubbo/Governance.md)；命令台（摘流、探针、路由快照、profiler）见 [Qos](/docs/CS/Framework/Dubbo/Qos.md)；鉴权见 [Auth](/docs/CS/Framework/Dubbo/Auth.md)；指标见 [Metrics](/docs/CS/Framework/Dubbo/Metrics.md)。

地址与生态：注册中心实现见 [registry](/docs/CS/Framework/Dubbo/registry.md)，元数据见 [Metadata](/docs/CS/Framework/Dubbo/Metadata.md)，配置中心见 [ConfigCenter](/docs/CS/Framework/Dubbo/ConfigCenter.md)，Mesh 的真实边界见 [Mesh](/docs/CS/Framework/Dubbo/Mesh.md)，横向对比见 [Comparison](/docs/CS/Framework/Dubbo/Comparison.md)。

带着具体目的进来时，不必按因果顺序读，直接走这张表：

| 目的 | 起点 |
| :-- | :-- |
| 第一次把 demo 跑起来 | Quick Start → [Start](/docs/CS/Framework/Dubbo/Start.md) |
| 线上报「No provider available」 | Troubleshooting → [cluster](/docs/CS/Framework/Dubbo/cluster.md) → [Router](/docs/CS/Framework/Dubbo/Router.md) |
| 调用变慢、线程池打满 | Tuning → [ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md) → [Provider](/docs/CS/Framework/Dubbo/Provider.md) |
| 要做灰度、按标签分流 | [Router](/docs/CS/Framework/Dubbo/Router.md) → [Governance](/docs/CS/Framework/Dubbo/Governance.md) |
| 要接 gRPC 或跨语言 | [Triple](/docs/CS/Framework/Dubbo/Triple.md) → [Serialization](/docs/CS/Framework/Dubbo/Serialization.md) |
| 要用 REST 风格对外暴露 HTTP | [Rest](/docs/CS/Framework/Dubbo/Rest.md) → [Triple](/docs/CS/Framework/Dubbo/Triple.md) |
| 要摘流、探活、线上抓调用 | [Qos](/docs/CS/Framework/Dubbo/Qos.md) → [Governance](/docs/CS/Framework/Dubbo/Governance.md) |
| 要出 GraalVM 原生镜像 | [Native](/docs/CS/Framework/Dubbo/Native.md) → [SPI](/docs/CS/Framework/Dubbo/SPI.md) |
| 要开参数校验或方法级缓存 | [Extensions](/docs/CS/Framework/Dubbo/Extensions.md) → [Filter](/docs/CS/Framework/Dubbo/Filter.md) |
| Spring 下服务没导出、引用没注入、Actuator 不通 | [SpringBoot](/docs/CS/Framework/Dubbo/SpringBoot.md) → [Start](/docs/CS/Framework/Dubbo/Start.md) |
| 读源码、挂断点 | Source Reading and Debugging → [Consumer](/docs/CS/Framework/Dubbo/Consumer.md) / [Protocol](/docs/CS/Framework/Dubbo/Protocol.md) |
| 准备升级或迁移 | Version Notes → [Comparison](/docs/CS/Framework/Dubbo/Comparison.md) |

## Links

- [RPC](/docs/CS/Distributed/RPC/RPC.md)
- [Spring Cloud Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)
- [Nacos](/docs/CS/Framework/nacos/Nacos.md)
- [ZooKeeper](/docs/CS/Framework/ZooKeeper/ZooKeeper.md)
- [gRPC](/docs/CS/Framework/gRPC/gRPC.md)
- [Higress Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)

## References

1. [Apache Dubbo 官网](http://dubbo.apache.org/)
2. [Apache Dubbo 源码（GitHub）](https://github.com/apache/dubbo)
3. [Dubbo 3 代码架构](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/architecture/code-architecture/)
4. [Dubbo 3.3.6 源码树](https://github.com/apache/dubbo/tree/dubbo-3.3.6)

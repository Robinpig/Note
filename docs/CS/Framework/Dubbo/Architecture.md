# Dubbo Architecture: Deployment, Layering and Core Abstractions

## Introduction

Dubbo 的「架构」这个词在网上同时指三件不同的东西：**部署架构**（Provider / Consumer / Registry / Monitor 四种节点）、**代码分层架构**（十层）、**数据面与控制面的划分**。三者互不冲突但经常被混着讲，导致「Dubbo 有十层，所以有十个模块」这类错误认知——十层是**逻辑分层**，不是模块划分，`dubbo-rpc/` 下只有 4 个模块就是反例。

本文版本基线：Apache Dubbo **3.3.6**（源码 tag `dubbo-3.3.6`）。十层分层表引用自[官方代码架构文档](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/architecture/code-architecture/)，但表中每个「3.3.6 是否还存在」的判断都回到源码核对过。

- 部署视角的四种节点与调用关系在枢纽页 [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md) 与 [cluster](/docs/CS/Framework/Dubbo/cluster.md)。
- 启动期如何把这十层组装起来的时序见 [Start](/docs/CS/Framework/Dubbo/Start.md)。
- 域模型（FrameworkModel / ApplicationModel / ModuleModel）决定了这些层的实例归属，见 [ScopeModel](/docs/CS/Framework/Dubbo/ScopeModel.md)。

## Ten Layers

<div style="text-align: center;">

![十层代码结构](./img/dubbo-ten-layers.svg)

</div>

<p style="text-align: center;">图 1. 十层代码结构：一条中轴，两侧调用：左边是消费方用法，右边是提供方用法，中间虚线只用来分侧，两侧共用同一套 URL 与 Invoker。</p>

图中左半是服务消费方偏爱的那些类，右半只出现在服务提供方，两侧共用中轴上同一套 URL 与 `Invoker` 模型。自下而上十层，**各层单向依赖**，每层都可以剥离上层被复用：

| 层级 | 职责 | 3.3.6 归属与现状 |
| :--- | :--- | :--- |
| Service | 业务接口层，定义服务契约 | 用户代码，非框架模块 |
| Config | 配置层，以 `ServiceConfig` / `ReferenceConfig` 为中心 | `dubbo-config-api`；配置对象模型见 [ServiceConfig](/docs/CS/Framework/Dubbo/ServiceConfig.md) |
| Proxy | 代理层，生成客户端 Stub 与服务端 Skeleton | `dubbo-rpc-api`，默认 `javassist` |
| Registry | 注册层，封装服务地址的注册与发现 | `dubbo-registry-api` + 各注册中心实现，见 [registry](/docs/CS/Framework/Dubbo/registry.md) |
| Cluster | 集群层，路由 + 负载均衡 + 容错，把多个 Provider 聚合成一个 Invoker | `dubbo-cluster`，见 [cluster](/docs/CS/Framework/Dubbo/cluster.md) |
| Monitor | 监控层，统计调用次数与耗时 | 无独立模块：`MonitorFactory` / `MonitorService` 在 `dubbo-metrics-api`，落地实现在 `dubbo-metrics-default`，见 [Metrics](/docs/CS/Framework/Dubbo/Metrics.md) |
| Protocol | RPC 调用层，`Invoker` 是核心模型 | `dubbo-rpc/*`，见 [Protocol](/docs/CS/Framework/Dubbo/Protocol.md) |
| Exchange | 信息交换层，封装请求-响应语义，同步转异步 | `dubbo-remoting-api` 的 `exchange` 包 |
| Transport | 网络传输层，抽象 Netty 为统一接口 | `dubbo-remoting-netty4`（3.x 默认），见 [Transporter](/docs/CS/Framework/Dubbo/Transporter.md) |
| Serialize | 序列化层，可插拔 | 主仓库仅 hessian2 / fastjson2，见 [Serialization](/docs/CS/Framework/Dubbo/Serialization.md) |

原版官方图用的是五类图例（接口 / 实现 / 初始化 / 调用 / 继承），这里只保留「层名 + 两侧关键类」，因为那五类关系在源码里各有更直接的证据：`@SPI` 标注对应扩展接口，`new` 出来的实例对应初始化，`invoke()` 对应调用，`extends` 对应继承——读代码比读图例更准。

> [!NOTE]
> **Service 与 Config 两层是 API，其余八层都是 SPI。** 这条界线决定了谁能被替换：业务代码直接依赖 Service / Config 的 API，而 Registry / Cluster / Protocol / Serialize 等八层的每一个实现都可以被用户扩展替换——这正是「Microkernel + Plugin」的落点。

## From Layers to Modules

十层是逻辑分层，落到 Maven 模块上并不一一对应——同一个模块经常承担两三层，也有层找不到专属模块：

| 层 | 模块 | 说明 |
| :--- | :--- | :--- |
| Service | 无 | 用户自己的业务工程 |
| Config | `dubbo-config-api`、`dubbo-config-spring`、`dubbo-config-spring6` | 配置对象模型与 Spring 集成 |
| Proxy | `dubbo-rpc-api` | `JavassistProxyFactory` / `JdkProxyFactory` 都写在这里 |
| Registry | `dubbo-registry-api` + `dubbo-registry-zookeeper` / `-nacos` / `-multicast` / `-multiple` | 接口在 api，落地在各自模块 |
| Cluster | `dubbo-cluster` | Directory / Router / LoadBalance / Cluster 四类抽象挤在一个模块里 |
| Monitor | 无独立模块 | `MonitorFactory` / `MonitorService` 在 `dubbo-metrics-api`，实现在 `dubbo-metrics-default` |
| Protocol | `dubbo-rpc-api` + `dubbo-rpc-dubbo` / `dubbo-rpc-triple` / `dubbo-rpc-injvm` | 三个协议实现 + 一套 api |
| Exchange | `dubbo-remoting-api` 的 `exchange` 包 | 与 Transport 同模块不同包 |
| Transport | `dubbo-remoting-api` + `dubbo-remoting-netty4`（另有 `-netty`、`-websocket`、`-http12`、`-http3`） | 默认 netty4 |
| Serialize | `dubbo-serialization-api` + `dubbo-serialization-hessian2` / `-fastjson2` | 主仓库只有这两个实现 |

「单向依赖、可剥离」这句话可以直接用 pom 验证，而不是只靠分层图：

- `dubbo-remoting-api` 的依赖里只有 `dubbo-common` 与 `dubbo-serialization-api`，**没有 `dubbo-rpc-api`** —— 这解释了为什么 Transport / Exchange 可以脱离 RPC 协议层单独使用（`dubbo-remoting` 自带 server/client 就能跑）。
- `dubbo-cluster` 依赖 `dubbo-rpc-api` 与 `dubbo-rpc-injvm`，**不依赖 `dubbo-rpc-dubbo` 或 `dubbo-rpc-triple`** —— 集群层只认识 `Invoker` 抽象，换协议不需要改集群代码。
- `dubbo-common` 不依赖任何 `dubbo-rpc` / `dubbo-remoting` 模块，因此 `Compiler`、`Logger`、`SPI` 这些基础设施可以被上面所有层复用。

## What Is Not a Layer

有一批高频组件不属于十层中的任何一层，它们横切多层，讨论「它在第几层」本身就是伪问题：

- **Filter 链**：接口 `org.apache.dubbo.rpc.Filter` 在 `dubbo-rpc-api`，但实现散落在 `dubbo-cluster`（集群侧过滤）、`dubbo-plugin/dubbo-auth`、`dubbo-plugin/dubbo-filter-cache`、`dubbo-plugin/dubbo-filter-validation`、`dubbo-metrics-default`（`MonitorFilter`）等处。它是在 Protocol 调用前后插入的一段链，不是一层。
- **Codec**：编解码属于 Transport / Exchange 之间的实现细节。`DubboCodec`（16 字节头）在 `dubbo-rpc-dubbo`，`ExchangeCodec` 在 `dubbo-remoting-api`；Triple 则用 HTTP/2 + protobuf 的编解码路径。
- **QoS**：`dubbo-plugin/dubbo-qos`，一个独立运维插件，监听 22222 端口，和调用链正交；命令契约在 `dubbo-qos-api`，细节见 [Qos](/docs/CS/Framework/Dubbo/Qos.md)。
- **REST 映射**：`dubbo-rpc-triple` 的 `tri.rest` 包 + `dubbo-rest-spring` / `dubbo-rest-jaxrs` / `dubbo-rest-openapi` 三个方言插件，挂在 Triple 的 server 上，不单独占端口也不单独成层，细节见 [Rest](/docs/CS/Framework/Dubbo/Rest.md)。
- **可选过滤器**：`dubbo-filter-validation` 与 `dubbo-filter-cache` 只是往 Filter SPI 里加了两个节点，不配键就不装配，细节见 [Extensions](/docs/CS/Framework/Dubbo/Extensions.md)。
- **AOT 处理器**：`dubbo-plugin/dubbo-native` 是纯构建期代码，运行期只留 `NativeDetector` 一处判定，细节见 [Native](/docs/CS/Framework/Dubbo/Native.md)。
- **SPI 机制本身**：`ExtensionLoader` / `ExtensionDirector` 属于 `dubbo-common` 的基础设施，是「层与层之间怎么装配」的机制，不是某一层的功能。
- **Metrics / Tracing**：`dubbo-metrics-*` 与 `dubbo-tracing` 旁挂在调用链上产出指标与 span，不参与选址与传输。

判断标准很简单：**能不能在调用链上被「跳过」而不影响功能**。Filter 可以全关，QoS 可以不起，Metrics 可以不接——它们都不是层；而 Transport、Protocol、Cluster 少一个就调不通。

## Deployment Topology

部署视角比代码视角简单得多：真正参与一次调用的只有两个进程，其余三个平面都是旁路。

<div style="text-align: center;">

![部署拓扑](./img/dubbo-deploy-topology.svg)

</div>

<p style="text-align: center;">图 2. 部署拓扑：两个进程一条共用旁路：调用只在 Consumer 与 Provider 之间走实线，三个中心只被读被写，不转发调用。</p>

三条旁路的分工是硬边界，混写就会出问题：

- **注册中心**只存「应用实例列表」（`/services/<app>`）与「接口 → 应用」映射（`/dubbo/mapping/<iface>`）。接口定义本身不在这里。
- **元数据中心**存接口定义、方法签名与 revision，消费方按应用名 + revision 拉取后才可能反序列化出 `Invoker`。
- **配置中心**存全局/应用配置与治理规则，各 `StateRouter` 监听后热更新路由链。

注意图里没有 Monitor 节点：3.x 的指标由 `dubbo-metrics` 经 Micrometer 导出（Prometheus / OTel），不再需要额外起一个监控中心来收 RPC 埋点。

## Call Flow

一次调用从启动到返回经过的完整链路：

1. Provider 启动 → 通过 Registry 注册服务地址（3.x 应用级发现下注册的是**应用名**，接口级映射写入元数据中心）
2. Consumer 启动 → 从 Registry 订阅服务列表，与 Provider 建立长连接
3. Consumer 调用 → Proxy 封装 `Invocation`，经 Cluster（Directory → Router → LoadBalance）选出一个 `Invoker`，再走 Protocol → Exchange → Transport 发出
4. Provider 处理 → Transport 收包、Codec 解码，层层向上到 Exchange → Protocol → Filter 链 → 动态代理 → Service 实现类
5. 结果返回 → 沿原链路回溯，`DefaultFuture` 按 request id 唤醒等待线程
6. 地址变更 → Registry 推送变更给 Consumer，Directory 刷新 Invoker 列表

第 3 步的选址细节见 [cluster](/docs/CS/Framework/Dubbo/cluster.md)，第 4 步的服务端线程模型见 [ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md)。

## Five Core Abstractions

十层听起来复杂，落到代码里其实只有五个抽象在承担职责：

- **`Invoker`**：对服务提供者节点的抽象，封装地址与接口信息。它是全框架的统一模型——本地调用、远程调用、集群调用都向 `Invoker` 靠拢，这也是为什么 Protocol 层的核心方法就是 `refer(Class, URL)` 返回 `Invoker`。
- **`Directory`**：节点管理。从注册中心获取节点列表并封装成多个 `Invoker`，可看成 `List<Invoker>`，值随注册中心推送动态变化。
- **`Router`**：服务路由。按规则从多个 `Invoker` 中选出**子集**（读写分离、机房隔离、标签路由）。3.3.6 中路由实现全部改名为 `*StateRouter`，`ConditionRouter` / `TagRouter` **已不存在**，见 [Router](/docs/CS/Framework/Dubbo/Router.md)。
- **`LoadBalance`**：负载均衡。从多个 `Invoker` 中选出**一个**发起调用（Random / RoundRobin / LeastActive 等），见 [LoadBalance](/docs/CS/Framework/Dubbo/LoadBalance.md)。
- **`Cluster`**：服务容错。把 Directory 中的多个 `Invoker` 伪装成一个，对上层透明；伪装过程包含容错逻辑，如 Failover 失败后换一个 Invoker 重试。

三者的执行顺序固定：**先 Router 筛子集 → 再 LoadBalance 选一个 → 失败时由 Cluster 决定重试策略**。混淆「Router 返回子集」与「LoadBalance 返回一个」是最常见的口头表述错误。

## Design Principles

- **Microkernel + Plugin**：Microkernel 只负责组装 Plugin，Dubbo 自身的功能同样通过扩展点实现——这意味着**所有功能点都可被用户自定义扩展替换**，包括框架自带的那些。SPI 的加载机制、自适应扩展与作用域见 [SPI](/docs/CS/Framework/Dubbo/SPI.md)。
- **URL 作为配置信息的统一格式**：所有扩展点通过传递 URL 携带配置信息。理解了这一点就理解了 Dubbo 为什么到处是 `url.getParameter(...)`——地址、配置、元数据、路由规则全部编码在 URL 里并贯穿全链路。
- **面向接口编程 + 统一 `Invoker` 抽象**：调用方与提供方、本地与远程、单个节点与集群都收敛到 `Invoker<T>` 这一个接口（见下方 SPI 表与 [Five Core Abstractions](#five-core-abstractions)）；替换某一层实现时上层完全无感。

## SPI Extension Points of Each Layer

「Microkernel + Plugin」不是口号，它落实到下面这张表：每个被替换的层都对应一个 `@SPI` 接口，默认实现只是一个普通扩展点，**用户随时可以写一个新实现并通过 SPI 文件覆盖默认项**。这解释了为什么 Dubbo 自带功能（如 `FailoverCluster`、各种 `LoadBalance`）和你的自定义扩展站在同一机制上。

| 十层归属 | SPI 接口（包路径） | `@SPI` 默认 | 核心方法 | 典型实现类 |
| :--- | :--- | :--- | :--- | :--- |
| Proxy | `org.apache.dubbo.rpc.ProxyFactory`（`dubbo-rpc-api`） | `"javassist"`（`scope=FRAMEWORK`） | `getProxy(Invoker)` / `getInvoker(proxy,type,url)` | `JavassistProxyFactory`、`JdkProxyFactory`（**无 `ByteBuddyProxyFactory`**：SPI 文件只有 `javassist` / `jdk` / `stub` / `nativestub` / `mockproxyfactory` / `testproxyfactory`） |
| Registry | `org.apache.dubbo.registry.RegistryFactory`（`dubbo-registry-api`） | 无默认（`scope=APPLICATION`） | `getRegistry(URL)` | `NacosRegistryFactory`、`ZookeeperRegistryFactory` |
| Cluster | `org.apache.dubbo.rpc.cluster.Cluster`（`dubbo-cluster`） | `Cluster.DEFAULT` = `"failover"` | `<T> Invoker<T> join(Directory<T>, boolean)` | `FailoverCluster`、`FailfastCluster`、`FailsafeCluster` |
| Router | `org.apache.dubbo.rpc.cluster.router.state.StateRouter`（`dubbo-cluster`） | 经 `StateRouterFactory` 激活 | `BitList<Invoker<T>> route(BitList, URL, Invocation, boolean, Holder)` | `MeshRuleRouter`、`ConditionStateRouter`（3.3.6 的路由全改名 `*StateRouter`，无 `ConditionRouter`） |
| LoadBalance | `org.apache.dubbo.rpc.cluster.LoadBalance`（`dubbo-cluster`） | `RandomLoadBalance.NAME` = `"random"` | `<T> Invoker<T> select(List<Invoker>, URL, Invocation)` | `RandomLoadBalance`、`RoundRobinLoadBalance`、`LeastActiveLoadBalance` |
| Protocol | `org.apache.dubbo.rpc.Protocol`（`dubbo-rpc-api`） | `"dubbo"`（`scope=FRAMEWORK`） | `<T> Exporter<T> export(Invoker<T>)` / `<T> Invoker<T> refer(Class, URL)` | `DubboProtocol`、`TripleProtocol` |
| Exchange | `org.apache.dubbo.remoting.exchange.Exchanger`（`dubbo-remoting-api`） | `HeaderExchanger.NAME` = `"header"`（`scope=FRAMEWORK`） | `ExchangeServer bind(URL, ExchangeHandler)` / `ExchangeClient connect(...)` | `HeaderExchanger` |
| Transport | `org.apache.dubbo.remoting.Transporter`（`dubbo-remoting-api`） | `"netty"`（`scope=FRAMEWORK`） | `RemotingServer bind(URL, ChannelHandler)` / `Client connect(...)` | `NettyTransporter`（3.3.6 主仓库仅 netty4，无 Mina/Grizzly） |
| Serialize | `org.apache.dubbo.common.serialize.Serialization`（`dubbo-serialization-api`） | 无默认（`scope=FRAMEWORK`） | `ObjectOutput serialize(URL, OutputStream)` / `ObjectInput deserialize(URL, InputStream)` | 主仓库仅 `Hessian2Serialization`、`FastJson2Serialization`（**大写 J**） |
| Compiler | `org.apache.dubbo.common.compiler.Compiler`（`dubbo-common`） | `"javassist"`（`scope=FRAMEWORK`） | `Class<?> compile(Class, String, ClassLoader)` | `JavassistCompiler`、`JdkCompiler` |
| Logger | `org.apache.dubbo.common.logger.Logger` 由 `LoggerAdapter` SPI 产出（`dubbo-common`） | `LoggerAdapter` 默认 `"slf4j"` | `info/warn/error(...)` 等 | `Slf4jLogger`、`Log4j2Logger`、`JdkLogger` |

几点值得强调的源码事实：

- **`ProxyFactory` 的两个 `getProxy` 都标了 `@Adaptive({PROXY_KEY})`**（`ProxyFactory.java`）。`PROXY_KEY="proxy"`，意味着实际用哪个代理实现由运行时 URL 上的 `proxy=` 参数决定，而不是写死——这就是「URL 作为配置总线」+「自适应扩展」的叠加工效。
- **`Protocol.export()` 与 `refer()` 注释明确要求幂等**（`Protocol.java`：`export() must be idempotent`），`refer()` 返回的 `Invoker` 由协议自己实现、负责真正把请求发往远端（`Protocol.java`）。这把「协议」和「调用模型」彻底解耦：换协议 = 换 `Invoker` 实现，上层 `Cluster`/`Filter` 无感知。
- **`Router` 与 `StateRouter` 是两套接口**（`Router.java` 老接口；`StateRouter.java` 新接口）。3.3.6 的路由工厂走 `StateRouterFactory` SPI，`getActivateExtension(url, ROUTER_KEY)` 决定哪些路由器被激活——`StandardMeshRuleRouterFactory` 正是靠 `@Activate(order=-50)` 被纳入，见 [Mesh](/docs/CS/Framework/Dubbo/Mesh.md?id=how-meshrulerouter-joins-the-state-router-chain)。
- **`Logger` 本身不是 `@SPI`**，它通过 `LoggerAdapter` 这个 `@SPI` 接口创建（`Logger.java` 上无 `@SPI` 注解），换日志框架只需换 `LoggerAdapter` 实现。
- `Exchanger` / `Transporter` / `Codec2` / `Compiler` / `Serialization` 的 `@SPI` 都带 `scope=FRAMEWORK`，意味着这些扩展在 **FrameworkModel 级共享**，而 `RegistryFactory` 是 `APPLICATION` 级（每个应用可不同注册中心）——作用域差异来自三层域模型，见 [ScopeModel](/docs/CS/Framework/Dubbo/ScopeModel.md)。

## Registry Data Layout in 3.x

3.x 相比 2.x 在注册中心新增了几类数据目录，这是「应用级服务发现」的直接产物（2.x 只有接口级的 `/dubbo/<interface>/providers` 一类）：

| 路径 | 内容 | 源码出处 |
| :--- | :--- | :--- |
| `/dubbo/metadata/...` | 元数据信息 | `MetadataConstants.DEFAULT_PATH_TAG = "metadata"`（`dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/MetadataConstants.java`），ZK 上拼成 `/dubbo/metadata/<interface>/<version>/<group>/<side>/<app>` |
| `/dubbo/mapping/<interface>` | 接口 → 应用名的映射 | `ServiceNameMapping.DEFAULT_MAPPING_GROUP = "mapping"`（`ServiceNameMapping.java`）+ `ZookeeperMetadataReport.buildPathKey()` |
| `/dubbo/config` | 注册中心充当配置中心时的配置数据 | `TreePathDynamicConfiguration.DEFAULT_CONFIG_BASE_PATH = "/config"`+ `DEFAULT_GROUP = "dubbo"`（`DynamicConfiguration.java`） |
| `/services` | 应用级服务发现的实例信息 | `ZookeeperServiceDiscovery.DEFAULT_GROUP = "/services"`（`ZookeeperServiceDiscovery.java`） |

根节点 `/dubbo` 来自 `DEFAULT_ROOT = "dubbo"`，**有两处同名常量**：`ZookeeperRegistry.java`（接口级注册）与 `AbstractMetadataReport.java`（元数据存储），都不在 `CommonConstants` 里。

> [!WARNING]
> 关于 mapping 路径有一个流传很广的误读。**ZK 上确实存在 `/dubbo/mapping/<interface>` 这一层**，被去掉的是**本地缓存 key** 里的 `mapping/` 前缀（issue #4671）：`ServiceNameMapping.buildGroup()` 里 `return DEFAULT_MAPPING_GROUP + SLASH + serviceInterface;` 那一行被注释掉了，改为只返回 `serviceInterface`（`ServiceNameMapping.java`）。该方法经 `buildMappingKey()` 只用于本地缓存，**不参与远端 ZK 路径拼装**。因此准确表述是「本地缓存 key 去掉了 `mapping/` 前缀，远端路径不变」，而不是「ZK 上没有 mapping 层」。

元数据整体的存储双轨制、revision 聚合与上报周期见 [Metadata](/docs/CS/Framework/Dubbo/Metadata.md)。

## Protocol Matrix and Its 3.3.6 Status

下表是 Dubbo 历史上支持过的协议全集，**其中大半在 3.3.6 主仓库已不存在**：

| Protocol | Transporter | Serialization | Features | Applicable Scene |
| :--- | :--- | :--- | :--- | :--- |
| dubbo | Mina / Netty / grizzly | dubbo, hessian2, java, json | 单长连接、异步 NIO、TCP | 小包高并发、消费者远多于提供者 |
| rmi | Java RMI | Serializable | 多短连接、同步、TCP | 已外置 |
| hessian | Servlet（默认 Jetty） | Hessian | 多短连接、同步、HTTP | 已外置 |
| http | Spring HttpInvoker | form | 多短连接、同步、HTTP | 已外置，不支持文件上传 |
| webservice | HTTP | SOAP 文件序列化 | 多短连接、同步、HTTP | 已外置 |
| tri（Triple） | Netty HTTP/2（`dubbo-remoting-http12`） | hessian2（PB 生成类走直通） | 单长连接、异步、HTTP/2 | 云原生、跨语言、需被网关或 Mesh 识别 |

> [!WARNING]
> `rmi` / `hessian` / `http` / `webservice` / `thrift` 的协议实现**已不在主仓库**（迁至 `org.apache.dubbo.extensions`），因此不是「标记为废弃」而是「不存在」。`dubbo-rpc/` 下实际只有 4 个模块：`dubbo-rpc-api`、`dubbo-rpc-dubbo`、`dubbo-rpc-injvm`、`dubbo-rpc-triple`。
>
> 另外三个高频错误：Triple 的协议名是 **`tri` 不是 `triple`**；默认端口 **50051**；默认序列化仍是 **hessian2 而不是 Protobuf**（只有 PB 生成类走直通）。详见 [Protocol](/docs/CS/Framework/Dubbo/Protocol.md) 与 [Triple](/docs/CS/Framework/Dubbo/Triple.md)。

## Pitfall List

- **把十层当成模块划分。** 十层是逻辑分层，`dubbo-rpc/` 只有 4 个模块，`dubbo-cluster` 一个模块承担了 Router + LoadBalance + Cluster + Directory 四层职责中的大部分。
- **以为 Monitor 层还在承担监控职责。** 3.x 的可观测走 `dubbo-metrics` + Micrometer，老 `MonitorFactory` 基本只剩兼容。
- **Transport 层只有 Netty。** 3.3.6 主仓库的 Transporter SPI 注册项是 netty4 / netty3（兼容），老笔记里的 Mina、Grizzly 已不在主仓库。
- **把 mapping 路径的「本地缓存 key 简化」读成「ZK 上没有 mapping 层」**，详见上节 WARNING。
- **以为 Protocol 层就是 Codec。** 协议层的 `DubboProtocol`（export/refer Invoker，属 `dubbo-rpc`）与 `DubboCodec`（16 字节头编解码，属 `dubbo-remoting`）是两套体系，见 [Protocol](/docs/CS/Framework/Dubbo/Protocol.md)。
- **把 Filter 链、QoS、Metrics 塞进十层里。** 它们横切多层、可整体关闭，不占任何一层，见上节 `What Is Not a Layer`。
- **以为 Monitor 还有独立模块。** 3.3.6 没有 `dubbo-monitor` 模块，`MonitorFactory` 与 `MonitorService` 都在 `dubbo-metrics-api` 里，只是兼容外壳。
- **用分层图替代依赖检查。** 判断「某层能不能单独用」，看 pom 的模块依赖比看分层图可靠：`dubbo-remoting-api` 不依赖 `dubbo-rpc-api` 就是最直接的证据。

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Start](/docs/CS/Framework/Dubbo/Start.md)
- [ScopeModel](/docs/CS/Framework/Dubbo/ScopeModel.md)
- [Protocol](/docs/CS/Framework/Dubbo/Protocol.md)
- [registry](/docs/CS/Framework/Dubbo/registry.md)

## References

- <https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/architecture/code-architecture/>
- <https://github.com/apache/dubbo/tree/dubbo-3.3.6>

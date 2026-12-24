## Introduction

Tomcat 内置集群（`catalina-ha` 模块）做的是一件事：**让 distributable 应用的 HttpSession 在多台节点之间保持一致**。它的整体形态可以概括成「Valve 触发 + tribes 传输」的两层结构：

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

- **上层 catalina-ha**：`org.apache.catalina.ha.*`。`ReplicationValve` 在每个请求结束时收集"这个请求改了哪些 session"，把差异交给 Manager（`DeltaManager` / `BackupManager`）打包成 `ClusterMessage`；
- **下层 tribes**：`org.apache.catalina.tribes.*`。一个与 HTTP 完全无关的 group communication 框架，负责成员发现、消息分帧、分片、加密、可靠送达。

分两层的原因很直接：session 复制的**语义**（delta 怎么记录、故障时怎么转移）和**传输**（TCP 还是组播、要不要分片加密）是两个独立演化的维度。tribes 自己就设计成可独立使用的通用消息总线，`catalina-ha` 只是它的一个消费者。

与 nginx + Redis 这类外置 session 方案的定位差异：内置集群不需要任何外部组件、与应用同生命周期部署，代价是节点间全量/半量广播带来的网络开销和 Java 序列化耦合；外置方案把状态挪到共享存储，Web 层变薄但要额外运维一个 Redis。事实基于 **Tomcat 11.0.26** 的 `catalina-ha` 与 `tribes` 模块。横向对比见 [compare](/docs/CS/Framework/Tomcat/compare.md)，Tomcat 总览见 [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)。

## Two layers: catalina-ha and tribes

两层通过 `org.apache.catalina.tribes.Channel` 接口拼接。`SimpleTcpCluster`（`ha/tcp/SimpleTcpCluster.java`）实现 ha 侧的 `CatalinaCluster` 契约，默认持有一个 `GroupChannel`：

```java
protected Channel channel = new GroupChannel();
// ...
private int channelSendOptions = Channel.SEND_OPTIONS_ASYNCHRONOUS;
```

注意默认发送选项就是 **ASYNC**——这是集群吞吐的关键配置，同步 ACK 模式会把请求线程挂住等对端确认。启动链条在 `startInternal`：

```java
protected void startInternal() throws LifecycleException {
    // ...
    checkDefaults();
    registerClusterValve();
    channel.addMembershipListener(this);
    channel.addChannelListener(this);
    channel.setName(getClusterName() + "-Channel");
    channel.start(channelStartOptions);
    // ...
}
```

`org/apache/catalina/ha/tcp/SimpleTcpCluster.java` 的 `startInternal` 里，三个调用各有职责：`checkDefaults()` 若发现 channel 为 null 会兜底 `new GroupChannel()`；`registerClusterValve()`负责把配置在 `<Cluster>` 内的 ClusterValve（如 `ReplicationValve`）装进所在容器的 Valve 管线——Valve 的挂载层级与调用链见 [Valve](/docs/CS/Framework/Tomcat/Valve.md) 与 [Container](/docs/CS/Framework/Tomcat/Container.md)。`<Cluster>` 到各组件的装配由 `ClusterRuleSet`（ha/ClusterRuleSet.java）完成，它就是 server.xml 里 `<Cluster>` 嵌套解析规则的定义。

发送路径：`cluster.send(msg)` → `channel.send(dest, msg, channelSendOptions)`（SimpleTcpCluster.java）。接收路径：tribes 收到完整消息后回调 `ChannelListener`，`SimpleTcpCluster` 自己实现了该接口（startInternal 里 `channel.addChannelListener(this)`），再把消息分发给注册的 `ClusterListener`（ha/ClusterListener.java）——比如 `ClusterSessionListener`（ha/session/ClusterSessionListener.java），后者按 context 找到 `ClusterManager` 并调用 `manager.messageDataReceived(msg)`。

`Channel` 的发送选项是理解消息语义的钥匙（`org/apache/catalina/tribes/Channel.java`）：

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `SEND_OPTIONS_BYTE_MESSAGE` | 0x0001 | 消息体是字节而非序列化对象 |
| `SEND_OPTIONS_USE_ACK` | 0x0002 | 等待对端处理完成后的 ACK |
| `SEND_OPTIONS_SYNCHRONIZED_ACK` | 0x0004 | 对端收到即 ACK（不必处理完） |
| `SEND_OPTIONS_ASYNCHRONOUS` | 0x0008 | 进入异步队列立即返回 |
| `SEND_OPTIONS_SECURE` | 0x0010 | 走加密通道 |
| `SEND_OPTIONS_UDP` | 0x0020 | UDP 数据报发送 |
| `SEND_OPTIONS_MULTICAST` | 0x0040 | 组播发送 |
| `SEND_OPTIONS_DEFAULT` | = USE_ACK | 默认值 |


## Startup wiring: what checkDefaults fills in

`<Cluster className="org.apache.catalina.ha.tcp.SimpleTcpCluster"/>` 这样一行裸配置能工作，是因为 `startInternal()` 第一句就把缺的件补齐了：

```java
    protected void checkDefaults() {
        if (clusterListeners.isEmpty() && managerTemplate instanceof DeltaManager) {
            addClusterListener(new ClusterSessionListener());
        }
        if (valves.isEmpty()) {
            addValve(new JvmRouteBinderValve());
            addValve(new ReplicationValve());
        }
        if (clusterDeployer != null) {
            clusterDeployer.setCluster(this);
        }
        if (channel == null) {
            channel = new GroupChannel();
        }
        if (channel instanceof GroupChannel && !((GroupChannel) channel).getInterceptors().hasNext()) {
            channel.addInterceptor(new MessageDispatchInterceptor());
            channel.addInterceptor(new TcpFailureDetector());
        }
        if (heartbeatBackgroundEnabled) {
            channel.setHeartbeat(false);
        }
    }
```

| 你在 server.xml 里留空的 | `checkDefaults()` 补的 | 补不上时的后果 |
| :--- | :--- | :--- |
| `<Cluster>` 下没有任何 `<Valve>` | `JvmRouteBinderValve` + `ReplicationValve`（按此顺序挂进所在容器的 pipeline） | 只配了其中一个时 `valves.isEmpty()` 为假，另一个**不会**被补：只配 `ReplicationValve` 会静默失去 jvmRoute 重绑定 |
| 没有 `<ClusterListener>` 且 `managerTemplate` 是 `DeltaManager` | `ClusterSessionListener` | 换成 `BackupManager` 时必须显式配，否则收到的 session 消息没人处理 |
| `<Channel>` 为 null | `new GroupChannel()` | 无 |
| `<Channel>` 下一个 `<Interceptor>` 都没有 | `MessageDispatchInterceptor` + `TcpFailureDetector` | 手工写了任意 `<Interceptor>` 后这两个就不再补，ASYNC 会退化为链尾直发、心跳误判也没人纠 |
| 没有 `<Deployer>` | **不补**，`clusterDeployer` 保持 null | war 跨节点扩散（`FarmWarDeployer`）要自己配，见后文 |
| `heartbeatBackgroundEnabled=true` | `channel.setHeartbeat(false)`，心跳改由 Tomcat 的 utility executor 驱动 | 关掉它则每个 channel 自带一条心跳线程 |

`ClusterListener` 这一层几乎没有逻辑：`accept` 与 `messageReceived` 都是 `final`，只做 `instanceof ClusterMessage` 的类型过滤后转给抽象方法（`ha/ClusterListener.java`），"收到之后做什么"永远由子类决定——`ClusterSessionListener` 交给 Manager、`ClusterSingleSignOnListener` 改 SSO 表、`FarmWarDeployer` 收文件块。所以排查"消息到了但没生效"，落点从来不是 `ClusterListener`，而是对应子类与它后面那个 Manager。

启动顺序也值得记一笔：`channel.start()` 在前，`clusterDeployer.start()` 与 `registerMember(channel.getLocalMember(false))` 在后——本节点是先能收发、再把自己登记进成员表，所以刚启动的瞬间 `hasMembers()` 仍可能是 false。

## Object map

<div style="text-align: center;">

![Session 复制的两段](./img/cluster-replication.svg)

</div>

<p style="text-align: center;">图 1. 一次请求结束到 session 复制的两段：ReplicationValve 触发、tribes 传输。图读法：左上是本节点出手的四个动作，左下是对端接住的三个动作，右列是夹在中间的传输件。</p>

> [!TIP]
> 复制不是「每次请求都发」——没有改动就没有 DeltaRequest，`hasMembers()` 为假时连发都不发。

## Membership

tribes 的成员表决定「消息发给谁」。默认实现是组播心跳：

- `McastService`（tribes/membership/McastService.java）是对外门面，实际逻辑在 `McastServiceImpl`（McastServiceImpl.java）；
- `start(int level)`（McastServiceImpl.java）拉起两个线程：`ReceiverThread`阻塞监听组播端口、`SenderThread`按固定频率发送本节点心跳数据报；
- 心跳报文解析出 `MemberImpl`（MemberImpl.java，携带 host/port/唯一 uid/domain）加入 `Membership`（Membership.java）；发送线程每轮顺带 `checkExpired()`，把心跳超时的成员从成员表里剔除；
- 新成员加入/离开都会触发 `MembershipListener`，进而触发上层的 state transfer（见下文 DeltaManager）。

成员在全序意义上排序由 `AbsoluteOrder`（tribes/group/AbsoluteOrder.java）完成，这是 BackupManager 选备份节点、协调者选举的共同基础。

云环境里组播常被网络策略直接禁掉，替代品在 `tribes/membership/cloud/`：

| 实现 | 发现方式 | 入口 |
| :--- | :--- | :--- |
| `CloudMembershipService` | 抽象云成员服务，按 provider 分派 | tribes/membership/cloud/CloudMembershipService.java |
| `KubernetesMembershipProvider` | 调 K8s API Server 列出带指定 label 的 pod | tribes/membership/cloud/KubernetesMembershipProvider.java |
| `DNSMembershipProvider` | 解析 DNS SRV 记录得到节点列表 | tribes/membership/cloud/DNSMembershipProvider.java |
| `StaticMembershipService` / `StaticMember` | server.xml 里写死的静态节点列表 | tribes/membership/StaticMembershipService.java、StaticMember.java |

公共基座是 `CloudMembershipProvider`（cloud/CloudMembershipProvider.java）。另一条路是保留组播成员发现、只对个别节点用静态配置：`StaticMembershipInterceptor`（tribes/group/interceptors/StaticMembershipInterceptor.java）。


## Member health: two views

排查集群问题最容易混的一件事：**「成员还在不在」与「消息发不发得出去」由两张完全不同的表回答**，而且都不在 `Member` 的可写字段上。

<div style="text-align: center;">

![成员健康的两个独立视图](./img/cluster-member-views.svg)

</div>

<p style="text-align: center;">图 2. 成员健康的两个独立视图：左边 membership 回答「谁在群里」，右边 SenderState 回答「上一次往它发消息成不成功」；下方是两张表各自的写入者。</p>

`SenderState`（`tribes/transport/SenderState.java`）只有三个状态常量，并且存在一张**以 `Member` 为 key 的静态 `ConcurrentMap`** 里：

```java
    public static final int READY = 0;
    public static final int SUSPECT = 1;
    public static final int FAILING = 2;
    protected static final ConcurrentMap<Member,SenderState> memberStates = new ConcurrentHashMap<>();
```

写这张表的地方只有一处——`ParallelNioSender` 的发送回调：发送成功 `setReady()`；抛异常时若当前 READY 就 `setSuspect()`、若已经 SUSPECT 就 `setFailing()`；重连失败直接 `setFailing()`。`MemberImpl` 的三个方法只是把查询转过去：

```java
    public boolean isSuspect() {
        return SenderState.getSenderState(this).isSuspect();
    }
```

三条由此推出的结论：

- **健康是"每对节点"的，不是"每个成员"的属性**。同一个成员在 A 节点眼里可能 READY、在 B 节点眼里已经 FAILING，因为表是本地的、按发送结果推进。
- **三态单调向下，只有真正发成功才回落**。`FAILING` 不会因为心跳又来了就自动恢复，必须有一次成功的 send 才 `setReady()`。
- **成员表里还在、发送侧已 FAILING，是完全正常的组合**。这解释了"集群看起来正常、日志却在报 send fail"的现象：membership 只管发现，不管可达性。

顺带一个容易误解的计数：`Membership` 构造时 `includeLocal` 默认为 false（`new Membership(local)` 走的就是这条），所以 `hasMembers()` 问的是"**除我以外**还有没有人"。单节点集群里它永远是 false，`ReplicationValve` 因此一条消息都不发——这正是前文那条 TIP 的源码根据，也是「本地起了集群却看不到任何复制流量」的正常解释。

## Interceptor chain

`GroupChannel`（tribes/group/GroupChannel.java）是一条拦截器责任链，链尾固定是 `ChannelCoordinator`（ChannelCoordinator.java）——它持有 MembershipService、ChannelSender、ChannelReceiver 三件套（GroupChannel.java），是拦截器栈与 IO 层的接缝。发送时从链头开始：`getFirstInterceptor().sendMessage(...)`（GroupChannel.java）；`addInterceptor`按声明顺序串联；`start()` 时调的 `setupDefaultStack()` 有两个职责：给每个拦截器回注 channel 引用，以及一个很窄的兜底——只有当链首拦截器的 `getNext()` 正好是 `ChannelCoordinator`（也就是链上只有一个拦截器）时才补一个 `MessageDispatchInterceptor`。cluster 路径上真正补默认栈的是上一节 `SimpleTcpCluster.checkDefaults()`，两处不要混。`optionCheck` 开启时还会校验各拦截器 `optionFlag` 的位冲突。

| Interceptor | 解决的问题 | 入口行号 |
| :--- | :--- | :--- |
| `MessageDispatchInterceptor` | 异步队列：ASYNC 选项下消息先入队、由独立线程池发出，把请求线程与网络解耦 | tribes/group/interceptors/MessageDispatchInterceptor.java |
| `TcpFailureDetector` | 对"心跳过期"的成员先做 TCP 探测再宣判死亡，防误判；消息发给已失联成员时快速失败 | tribes/group/interceptors/TcpFailureDetector.java |
| `TcpPingInterceptor` | 周期性 TCP ping 维持连接活性 | tribes/group/interceptors/TcpPingInterceptor.java |
| `FragmentationInterceptor` | 大于上限的消息分片发送，对端重组成完整消息（配合 `XByteBuffer` 的分帧/拼装，tribes/io/XByteBuffer.java） | tribes/group/interceptors/FragmentationInterceptor.java |
| `GzipInterceptor` | 消息体压缩，session 全量传输（state transfer）时收益明显 | tribes/group/interceptors/GzipInterceptor.java |
| `EncryptInterceptor` | 预共享密钥加密，见下文版本注意事项 | tribes/group/interceptors/EncryptInterceptor.java |
| `OrderInterceptor` | 同一会话消息乱序到达时按序号重排 | tribes/group/interceptors/OrderInterceptor.java |
| `TwoPhaseCommitInterceptor` | 两阶段提交语义，减少部分成员失败造成的状态分歧 | tribes/group/interceptors/TwoPhaseCommitInterceptor.java |
| `ThroughputInterceptor` | 统计各节点吞吐，纯观测 | tribes/group/interceptors/ThroughputInterceptor.java |
| `NonBlockingCoordinator` | 无阻塞协调者选举，保证群组级任务（如成员合并）只有一个执行者 | tribes/group/interceptors/NonBlockingCoordinator.java |
| `DomainFilterInterceptor` | 按 domain 过滤消息，隔离多个逻辑集群共用同一组播地址 | tribes/group/interceptors/DomainFilterInterceptor.java |
| `StaticMembershipInterceptor` | 向动态发现的成员表注入静态成员 | tribes/group/interceptors/StaticMembershipInterceptor.java |

拦截器顺序就是 server.xml 里 `<Interceptor>` 的声明顺序（再叠加 optionFlag 排序语义），排查消息问题时先画这条链。

### EncryptInterceptor Version Compatibility

源码事实：默认算法是 **AES/GCM/NoPadding**，密钥经 `encryptionKey`（hex 编码）注入，另带防重放窗口（`replayWindowTime` 默认 10 秒）：

```java
private static final String DEFAULT_ENCRYPTION_ALGORITHM = "AES/GCM/NoPadding";

private String providerName;
private String encryptionAlgorithm = DEFAULT_ENCRYPTION_ALGORITHM;
private byte[] encryptionKeyBytes;
private String encryptionKeyString;
// Milliseconds
private long replayWindowTime = 10_000;
```

`EncryptInterceptor`（`org/apache/catalina/tribes/group/interceptors/EncryptInterceptor.java`）有一处版本敏感点：加密算法/密钥长度在不同 Tomcat 小版本间出现过破坏性调整（含默认值与互操作性），具体是哪个版本、影响哪些配置，需按发布说明核对——本库已在 [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) 中按此口径记录，升级集群时该拦截器两侧必须同步配置。

## Transport and Failure Detection

拦截器栈负责「消息怎么加工」，**传输实现**负责「消息怎么出去」，两者在 `<Channel>` 里分开配：

```java
// org/apache/catalina/tribes/transport/ReplicationTransmitter.java
private MultiPointSender transport = new PooledParallelSender();
```

默认是 `PooledParallelSender`（池化、并行发送）。想换发送行为，换的是 `MultiPointSender` 的实现（`<Channel><Sender className="...">`），不是某个模式开关。

> [!NOTE]
> 旧资料里常写「`replicationMode` 有 `DATAGRAM` / `POOL` / `SYNC` 三档」。11.0.26 源码里**没有这个枚举**——那套属性随旧的 cluster 实现一起消失了，现在等价的选择是「用哪个 `MultiPointSender`」，加上 `channelSendOptions` 的 `SEND_OPTIONS_*` 位。按老文档配 `replicationMode` 会被当成未知属性忽略，不报错也不生效。

成员「消失」有三级判定，节奏都在源码里写着默认值：

| 组件 | 默认值 | 作用 |
| :-- | :-- | :-- |
| `GroupChannel.heartbeatSleeptime` | 5000 ms（`heartbeat=true`） | 集群自己的心跳线程，定期把消息推给成员 |
| `TcpPingInterceptor.interval` | 1000 ms（`useThread=false`、`staticOnly=false`） | 主动 ping，补齐心跳间隙 |
| `TcpFailureDetector` | `connectTimeout=1000` ms、`performSendTest=true`、`performReadTest=false`、`readTestTimeout=5000` ms、`removeSuspectsTimeout=300` s | 收到「成员消失」时**直接开 TCP 连接去验**，验不通才真移除 |

`TcpFailureDetector` 的类注释把动机写得很直白：网络或系统繁忙时，membership 接收线程拿不到时间片，成员会被**误判超时**；它的做法是拦住 `memberDisappeared`（真正的 shutdown 消息除外），用 TCP 实连一次再决定。`removeSuspectsTimeout` 是「判为可疑之后多久真移除」的宽限期，默认 300 秒——把它调小，一次 Full GC 停顿就能把健康节点踢出集群，然后触发一轮无谓的 session 全量复制。

发行版 `conf/server.xml` 里那行裸的 `<Cluster className="org.apache.catalina.ha.tcp.SimpleTcpCluster"/>` 是能直接用的：一个 `<Interceptor>` 都没配时，`checkDefaults()` 会补上 `MessageDispatchInterceptor` 与 `TcpFailureDetector`（见上文 `Startup wiring`）。**真正危险的是「配了但漏了」**——只要手工写了任意 `<Interceptor>`，这两个就不再自动补，缺 `TcpFailureDetector` 的集群会把一次网络抖动直接当成节点下线。

## Session sharing models

Manager 决定 session 状态如何分布。三种模型对比：

| 维度 | `DeltaManager` | `BackupManager` | `tribes.tipis.ReplicatedMap`（直接使用） |
| :--- | :--- | :--- | :--- |
| 数据分布 | 每个节点存全部 session 的**全量副本** | 主节点持有数据，全序中的下一个节点持有**备份**，其余节点只有主键 | 全量数据复制到**所有**成员 |
| 复制粒度 | 请求级 delta（`DeltaRequest` 动作序列） | entry 级（整个 session 对象在修改后推送 primary+backup） | entry 级 |
| 消息目标 | 广播给所有成员 | 仅 primary 与 backup 两个成员 | 广播 |
| 内存占用 | 节点数 × 总 session 量 | 约为 DeltaManager 的 2/N | 与 DeltaManager 同量级 |
| 故障恢复 | 成员加入时全量 state transfer | backup 自动提升为主 | 各成员本就有全量 |
| 适用规模 | 小规模集群（个位数节点） | 中等规模、内存敏感 | 非 session 数据（如 `ClusterSingleSignOn` 的 SSO 表、`ReplicatedContext`） |

三个类的源码位置：DeltaManager（ha/session/DeltaManager.java）、BackupManager（ha/session/BackupManager.java）、tipis 三件套 `AbstractReplicatedMap`（tribes/tipis/AbstractReplicatedMap.java）/`ReplicatedMap`（tipis/ReplicatedMap.java）/`LazyReplicatedMap`（tipis/LazyReplicatedMap.java）。

### DeltaManager: delta per request

`DeltaSession`（ha/session/DeltaSession.java）在 `StandardSession` 之上把每次属性变更记录进 `DeltaRequest`（ha/session/DeltaRequest.java）——一个可序列化的**动作序列**（setAttribute / removeAttribute / …），而不是整个 session 快照。请求期间被触碰的 session 会登记到 ReplicationValve 的 ThreadLocal（`ClusterManagerBase.registerSessionAtReplicationValve`，ha/session/ClusterManagerBase.java，由 DeltaSession.java 调用）。

消息类型由 `SessionMessage` 常量定义（`org/apache/catalina/ha/session/SessionMessage.java`）：`EVT_SESSION_CREATED=1`、`EVT_SESSION_EXPIRED=2`、`EVT_SESSION_ACCESSED=3`、`EVT_GET_ALL_SESSIONS=4`、`EVT_ALL_SESSION_DATA=12`、`EVT_SESSION_DELTA=13`、`EVT_ALL_SESSION_TRANSFERCOMPLETE=14`、`EVT_CHANGE_SESSION_ID=15`。

成员加入时的全量 state transfer：新节点的 DeltaManager 发 `EVT_GET_ALL_SESSIONS`（DeltaManager.java），任一持有全量数据的节点回 `EVT_ALL_SESSION_DATA` + `EVT_ALL_SESSION_TRANSFERCOMPLETE`；期间带时间戳丢弃过期的转移消息。


### DeltaRequest: the net effect, not an operation log

`DeltaRequest` 记的不是"这个请求做了什么"，而是"这个请求结束后该属性变成什么"。`addAction()` 里有一句关键逻辑：除非开了 `recordAllActions`，同名属性的旧动作会被**先移除再追加**：

```java
        // if we have already done something to this attribute, make sure
        // we don't send multiple actions across the wire
        if (!recordAllActions) {
            try {
                actions.remove(info);
            } catch (java.util.NoSuchElementException x) {
                // do nothing, we wanted to remove it anyway
            }
        }
        // add the action
        actions.addLast(info);
```

所以一个请求里 `session.setAttribute("cart", a)` 之后又 `setAttribute("cart", b)`，线上只传一次 `cart=b`。这也意味着**中间态不会复制**：把大对象先放进 session 再删掉，接收端永远不会看到它；反过来，如果业务依赖"每步都被对端看到"（例如把 session 当事件流用），必须设 `recordAllActions=true`。

动作类型只有七种常量：`TYPE_ATTRIBUTE`、`TYPE_PRINCIPAL`、`TYPE_ISNEW`、`TYPE_MAXINTERVAL`、`TYPE_AUTHTYPE`、`TYPE_LISTENER`、`TYPE_NOTE`，配 `ACTION_SET` / `ACTION_REMOVE` 两个动作。非属性项用保留名承载（`__SET__PRINCIPAL__`、`__SET__MAXINTERVAL__`、`__SET__ISNEW__`、`__SET__AUTHTYPE__`、`__SET__LISTENER__`），所以它们在接收端走的仍是同一套 `execute()` 循环。

两个实现细节解释了它在高并发下的开销特征：

- `AttributeInfo` 走 `actionPool` 复用（`ArrayDeque` 当对象池），`execute()` 结束后 `reset()` 归还，避免每个请求都造一批小对象；池化的代价是 `DeltaRequest` 被池化时必须先 `reset()`，否则残留动作会串到下个请求。
- 序列化格式就是 `sessionId + recordAll + count + 每条动作`（`writeExternal`），没有版本头也没有压缩——一个装了大对象的 session，delta 里仍然是完整对象，`GzipInterceptor` 只在传输层补这一刀。

### BackupManager: primary/backup via LazyReplicatedMap

BackupManager 把 session 存进 `LazyReplicatedMap`，发送选项默认是 `SYNCHRONIZED_ACK | USE_ACK`（ha/session/BackupManager.java）——map 操作要求确认，因为主备状态迁移依赖它：

```java
LazyReplicatedMap<String,Session> map = new LazyReplicatedMap<>(this, cluster.getChannel(), rpcTimeout,
        getMapName(), getClassLoaders(), terminateOnStartFailure);
map.setChannelSendOptions(mapSendOptions);
```

`BackupManager`（`org/apache/catalina/ha/session/BackupManager.java`）的复制时机与 Delta 族不同：请求结束时的复制不再打包 delta，而是让 map 自己推送：`requestCompleted` 直接 `map.replicate(sessionId, false)` 后返回 null（BackupManager.java）。map 底层经 `RpcChannel`（tribes/group/RpcChannel.java）做请求/响应式协商，primary 失效时全序中的 backup 提升，其余节点持有的是只有主键的 PROXY 占位。


## ReplicatedMap internals

`BackupManager` 与 `ClusterSingleSignOn` 都用 tribes 的 tipis（`tribes/tipis/`）当存储，这一层的语义值得单独看：它不是一个"会广播的 HashMap"，而是**每个 key 在每台机器上都有角色**。

`AbstractReplicatedMap.MapEntry` 的字段就是这套角色的全部：

```java
    public static class MapEntry<K, V> implements Map.Entry<K,V> {
        private boolean backup;
        private boolean proxy;
        private boolean copy;
        private Member[] backupNodes;
        private Member primary;
        private K key;
        private V value;
```

- `primary` + `backupNodes`：这个 entry 的主人和备份名单，由 `AbsoluteOrder` 排出的全序决定；
- `backup=true`：本机是备份，持有值但不对外服务；
- `proxy=true`：本机既不是主也不是备，只留一个占位（`BackupManager` 里"其余节点只有主键"就是这个状态）；
- `copy=true`：这份 entry 是从别人那里复制来的副本，不参与再次扩散。

成员变化与读写都靠 `MapMessage` 在集群里传播，消息类型常量覆盖了一整套状态机：

| 常量 | 值 | 用途 |
| :--- | :-- | :--- |
| `MSG_BACKUP` | 1 | 推送 entry 到备份节点 |
| `MSG_RETRIEVE_BACKUP` | 2 | 反向拉取，让新备份补齐 |
| `MSG_PROXY` | 3 | 只发主键，把对端降级成占位 |
| `MSG_REMOVE` | 4 | 删除 entry |
| `MSG_STATE` / `MSG_STATE_COPY` | 5 / 10 | 全量状态与整份复制 |
| `MSG_START` / `MSG_STOP` / `MSG_INIT` | 6 / 7 / 8 | 成员进入、离开、初始化时的握手 |
| `MSG_COPY` | 9 | 复制一份 entry |
| `MSG_ACCESS` | 11 | 访问计数同步（配合 `accessCount` 做最近最少使用淘汰） |
| `MSG_NOTIFY_MAPMEMBER` | 12 | 通知 map 成员表变化 |
| `MSG_PING` | 13 | 存活探测 |

对外只有 `replicate(key, complete)` 一个动作：`complete=false` 走增量（entry 实现 `ReplicatedMapEntry` 时只发 `getDiff()`），`complete=true` 推全量，成员加入时的 state transfer 用的就是后者。

而 `DeltaSession` 本身就实现了 `ReplicatedMapEntry`：

```java
public class DeltaSession extends StandardSession implements Externalizable, ClusterSession, ReplicatedMapEntry {
```

于是两种 Manager 的分歧被压缩成一句话：**diff 机制是同一套，区别只在谁打包、发给谁**。`DeltaManager` 自己拿 `DeltaRequest` 打包后广播给所有成员；`BackupManager` 把 session 放进 `LazyReplicatedMap`，由 map 按角色只推给 primary 与 backup。这也解释了为什么 `BackupManager` 的 `requestCompleted` 不再返回消息（返回 null），而是直接 `map.replicate(sessionId, false)`——发送动作已经从 Valve→Manager 那条链上移交给了 map。

## Replication timeline

以 DeltaManager 为例，一次请求引发的完整复制链路：

```sequence
Title: DeltaSession replication
Client->ReplicationValve: request
ReplicationValve->Next Valve: invoke(request)
Note over Next Valve: business code mutates session
Note over DeltaSession: changes recorded into DeltaRequest
Next Valve->ReplicationValve: response (finally)
ReplicationValve->DeltaManager: requestCompleted(sessionId)
DeltaManager->DeltaManager: serialize DeltaRequest -> SessionMessage(EVT_SESSION_DELTA)
DeltaManager->SimpleTcpCluster: cluster.send(msg)
SimpleTcpCluster->GroupChannel: channel.send(dest, msg, SEND_OPTIONS_ASYNCHRONOUS)
GroupChannel->Interceptors: dispatch (async queue / fragment / gzip / encrypt / order)
Interceptors->ChannelCoordinator: send
ChannelCoordinator->ReplicationTransmitter: send
ReplicationTransmitter->PooledParallelSender: parallel send to all members
PooledParallelSender->NioReceiver: TCP frames
NioReceiver->XByteBuffer: assemble complete message
NioReceiver->ClusterSessionListener: messageDataReceived
ClusterSessionListener->DeltaManager: messageDataReceived(msg)
Note over DeltaManager: switch on EVT_*
DeltaManager->DeltaSession: deserialize DeltaRequest and apply
```

触发点的源码锚点——请求收尾（finally 语义）时才决定是否复制：

```java
getNext().invoke(request, response);
if (context != null && cluster != null && context.getManager() instanceof ClusterManager clusterManager) {
    // ...
    if (cluster.hasMembers()) {
        sendReplicationMessage(request, totalstart, isCrossContext, isAsync, clusterManager);
    } else {
        resetReplicationRequest(request, isCrossContext);
```

`org/apache/catalina/ha/tcp/ReplicationValve.java` 的 `sendReplicationMessage` 遍历本请求触碰过的（含 cross-context 的）session，最终走到：

```java
protected void send(ClusterManager manager, String sessionId) {
    ClusterMessage msg = manager.requestCompleted(sessionId);
    if (msg != null && cluster != null) {
        cluster.send(msg);
        // ...
```

把这两处源码对照着看，分工就是固定的：**`ReplicationValve` 是触发器、`DeltaManager` 是打包器、`cluster.send` 是出口**；delta 消息不带确认逐节点应用，接收侧在 `messageDataReceived` 的 `EVT_*` 分支里完成（DeltaManager.java）。

传输层的接收模型：`NioReceiver`（tribes/transport/nio/NioReceiver.java，实现 Runnable）是**单线程 Selector 多路复用**的接收循环，解析出完整消息后交给 worker 池中的 `NioReplicationTask`（nio/NioReplicationTask.java，任务池见 transport/RxTaskPool.java）执行；公共连接配置在 `ReceiverBase`（transport/ReceiverBase.java）。发送侧 `ReplicationTransmitter`（transport/ReplicationTransmitter.java）是 `ChannelSender` 门面，实际是 `PooledParallelSender`（nio/PooledParallelSender.java）维护的发送器池，每个 `ParallelNioSender`（nio/ParallelNioSender.java）内含对每个成员的非阻塞 `NioSender`（nio/NioSender.java），一次广播在多个 TCP 连接上并行推进。

## Failover and jvmRoute

sticky 负载均衡（mod_jk / mod_proxy / 独立 LB，参见 [Connector](/docs/CS/Framework/Tomcat/Connector.md) 的 backend 集成）靠 cookie 里的 `JSESSIONID.xxx` 后缀（jvmRoute）路由到固定节点。节点宕机后，请求落到新节点，此时：

- `JvmRouteBinderValve`（ha/session/JvmRouteBinderValve.java，实现 ClusterValve）发现请求 session id 的 jvmRoute 后缀与本机不符，把该 session 的 id 改写为本机 jvmRoute，并向集群广播 `EVT_CHANGE_SESSION_ID`；
- 其他节点的 Manager 收到后同步改名（接收侧 `EVT_CHANGE_SESSION_ID` 分支在 DeltaManager.java）。

改写后的 cookie 让 LB 的 sticky 表自然指向新节点。需要说明的是：11.0.26 的 ha/session 目录里**只有 `JvmRouteBinderValve`，没有独立的 `JvmRouteSessionIDBinderListener`**——旧版本中承担集群侧 session id 重绑定的独立监听器已并入 `ClusterSessionListener` 统一分发，功能由 `EVT_CHANGE_SESSION_ID` 消息承载。

## FarmWarDeployer

`FarmWarDeployer`（ha/deploy/FarmWarDeployer.java，继承 `ClusterListener` 实现 `ClusterDeployer` 与 `FileChangeListener`）把 war 部署扩散到整个集群：一个节点上投掷 war，其余节点自动下载并部署。核心机制：

- 三个目录：`watchDir`（监视目录）、`deployDir`（安装目录）、`tempDir`（下载中转），`watchEnabled` 默认 false——不开 watch 就只被动接收别人的部署；
- `WarWatcher`（ha/deploy/WarWatcher.java）周期扫描 watchDir，记录每个 war 的修改时间，识别新增/变更/删除；
- 检测到变化后按块读取 war，包装成 `FileMessage`（ha/deploy/FileMessage.java）经集群发送；接收侧用 `FileMessageFactory`（ha/deploy/FileMessageFactory.java）按 `messageNumber` 重组（`msgBuffer` 收块、`writeMessage` 落盘），落盘 tempDir 后安装；
- `processDeployFrequency` 默认 2，即每 2 个引擎后台处理周期扫描一次 watchDir；删除对应 `UndeployMessage`（ha/deploy/UndeployMessage.java），集群侧接受 `FileMessage` 或 `UndeployMessage` 两类消息。

与一般应用部署流程的关系见 [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)。

## ClusterSingleSignOn

集群版 SSO 阀 `ClusterSingleSignOn`（ha/authenticator/ClusterSingleSignOn.java，继承 `SingleSignOn` 实现 `ClusterValve` 与 `MapOwner`）把单点登录映射表放进 tribes 的 `ReplicatedMap`，使任一节点建立的 SSO 关联在其余节点可见；消息监听由 `ClusterSingleSignOnListener`（ha/authenticator/ClusterSingleSignOnListener.java）承担。单节点 SSO 与安全体系（Realm、认证阀链）的机制见 [Security](/docs/CS/Framework/Tomcat/Security.md)。

## Common Pitfalls

- **组播被云网络禁用**：公有云 VPC 常不支持 IGMP 组播，`McastService` 心跳发不出去会导致成员表互不可见（表现为各节点都认为自己是唯一成员）。换 `CloudMembershipService`（K8s/DNS provider）或静态成员列表，并考虑 `DomainFilterInterceptor` 隔离共用组播地址的多套集群。
- **EncryptInterceptor 版本兼容**：默认 `AES/GCM/NoPadding`，但算法配置与密钥格式在 11.x 各小版本间有过破坏性变化（需按发布说明核对，另见 Version_Migration）。两侧节点算法/密钥/重放窗口不一致会直接互发失败。
- **DeltaManager 的规模上限**：全量广播 + 每节点全量副本意味着 N 节点时每条 delta 发 N-1 份、内存 N 份，state transfer 还要一次性序列化全部 session——节点数一多，广播风暴和转移超时都会出现。规模上去换 BackupManager，或直接改用外置 session 方案。
- **BackupManager 的 primary 切换窗口**：primary 节点失效到 backup 提升之间，被 PROXY 占位遮住的 session 会短暂 miss；成员表未收敛前写入可能打到旧 primary 判定上，`TcpFailureDetector` 的 TCP 探测能缩短误判但消除不了窗口。
- **ASYNC 发送 + 拦截器链配置不一致**：默认 `channelSendOptions = SEND_OPTIONS_ASYNCHRONOUS` 依赖 `MessageDispatchInterceptor` 在链上（`setupDefaultStack` 只在完全没配拦截器时才自动补）；手动配置拦截器栈时忘了它，ASYNC 会退化为链尾直接发送。
- **把 `hasMembers()` 当成「集群里有几台」**：它问的是「除我以外还有没有人」，`Membership` 默认 `includeLocal=false`。单节点集群恒为 false，于是所有复制路径都静默跳过——这不是配置失效，而是设计如此。
- **只配了 `ReplicationValve` 或只配了一个拦截器**：`checkDefaults()` 的补全条件是 `valves.isEmpty()` / `getInterceptors().hasNext()`，配了一个就不再补第二个。漏 `JvmRouteBinderValve` 的症状是 failover 后 session 找不到，漏 `TcpFailureDetector` 的症状是网络抖动被当成节点下线。
- **看到 send fail 就去查 membership**：发送健康在 `SenderState`，三态（READY / SUSPECT / FAILING）只由 `ParallelNioSender` 推进、且单调向下。成员表健康但发送侧 FAILING 是常见组合，要查的是 TCP 可达与对端接收线程。
- **FarmWarDeployer 的 watch 陷阱**：`watchEnabled=false` 时只收不发；tempDir 残留、war 正在上传时重启节点，都会留下半成品应用，需要人工清理。

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Valve](/docs/CS/Framework/Tomcat/Valve.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)
- [Security](/docs/CS/Framework/Tomcat/Security.md)
- [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)
- [compare](/docs/CS/Framework/Tomcat/compare.md)

## References

- [Clustering/Session Replication HOW-TO](https://tomcat.apache.org/tomcat-11.0-doc/cluster-howto.html)
- [The Cluster Manager object](https://tomcat.apache.org/tomcat-11.0-doc/config/cluster-manager.html)
- [The Channel object](https://tomcat.apache.org/tomcat-11.0-doc/config/cluster-channel.html)
- [The Cluster Interceptor object](https://tomcat.apache.org/tomcat-11.0-doc/config/cluster-interceptor.html)
- [The Cluster Valve object](https://tomcat.apache.org/tomcat-11.0-doc/config/cluster-valve.html)
- [Apache Tribes - The Tomcat Cluster Communication Framework](https://tomcat.apache.org/tomcat-11.0-doc/tribes/introduction.html)

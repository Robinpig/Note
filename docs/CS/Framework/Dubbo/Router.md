# Dubbo Router: Condition and Tag Routing Rules

## Introduction

当服务目录（Directory）里躺着几十个 Provider 实例时，一个问题随之而来：是不是每一次调用都应该把全部实例纳入候选？答案是 No——灰色发布要把流量圈在一批机器上、机房隔离要让 Consumer 优先走同机房、接口级压测要把某个参数值的请求固定路由到指定实例。路由（Router）就是站在「全部 Invoker」和「参与负载均衡的 Invoker」之间的那道过滤闸门。

大多数人学 Dubbo 路由时背过的一套结论——「内置实现有 ConditionRouter、TagRouter、ScriptRouter、ServiceRouter，条件路由支持 `in`、`matches` 等运算符」——在 Dubbo 3.3 里已经整体失效：**内置路由实现全部改名为 `*StateRouter`，旧类名在整棵源码树中已不存在**；条件路由的表达式解析器也远比想象的「简陋」，只认 `&`、`=`、`!=`、`,` 四种分隔符，不存在任何 `in` / `not in` / `matches` / `any` 运算符。

本文版本基线：Apache Dubbo **3.3.6**，所有结论均逐文件核对自源码 tag `dubbo-3.3.6`。路由在集群容错链条中的位置与 Router/RouterChain 接口基座见 [cluster](/docs/CS/Framework/Dubbo/cluster.md)，本文聚焦**路由规则本身**：规则怎么配、怎么解析、怎么生效。

路由的产物是位图而不是新列表，这一点决定了实例规模大时的开销，也决定了它和负载均衡的分工。

<div style="text-align: center;">

![从目录快照到 BitList](./img/dubbo-router-pipeline.svg)

</div>

<p style="text-align: center;">图 1. 路由管线：目录快照 → StateRouter 链 → BitList → 负载均衡，规则来源与降级行为在右侧。</p>

- `StateRouterFactory` 的 SPI 有 8 个名字，`condition` 一族按 service / app / provider-app 分三个变体。
- `force=true` 时无可用实例直接失败，`force=false` 退回全部实例——这是标签路由最容易踩的开关。
- 链上每级只做按位与，避免为每次调用复制 Invoker 列表。

## Position of Routing in the Call Chain

一次 Cluster 调用中，Invokers 的流转顺序是：

```
RegistryDirectory (全量 Provider Invoker)
        │  notify → buildRouterChain
        ▼
RouterChain.route(...)  ── 依次执行 StateRouter 链 + legacy Router
        │
        ▼
过滤后的 BitList<Invoker>  ── 交给 LoadBalance 选择最终实例
```

RouterChain 在 Directory 订阅时构建，路由规则变更（配置中心推送）通过 `notify` 热更新到各 Router 实例。接口定义（`Router` / `RouterChain` / `Configurator`）的框架代码已在 [cluster](/docs/CS/Framework/Dubbo/cluster.md?id=routerchain) 梳理，不再重复。

### Registry of Built-in Routing Implementations

3.3.6 内置路由通过 **StateRouterFactory SPI** 注册，文件位于 `dubbo-cluster/src/main/resources/META-INF/dubbo/internal/org.apache.dubbo.rpc.cluster.router.state.StateRouterFactory`：

```properties
# dubbo-cluster/src/main/resources/META-INF/dubbo/internal/org.apache.dubbo.rpc.cluster.router.state.StateRouterFactory
mock=org.apache.dubbo.rpc.cluster.router.mock.MockStateRouterFactory
condition=org.apache.dubbo.rpc.cluster.router.condition.ConditionStateRouterFactory
service=org.apache.dubbo.rpc.cluster.router.condition.config.ServiceStateRouterFactory
app=org.apache.dubbo.rpc.cluster.router.condition.config.AppStateRouterFactory
provider-app=org.apache.dubbo.rpc.cluster.router.condition.config.ProviderAppStateRouterFactory
standard-mesh-rule=org.apache.dubbo.rpc.cluster.router.mesh.route.StandardMeshRuleRouterFactory
script-app=org.apache.dubbo.rpc.cluster.router.script.config.AppScriptRouterFactory
tag=org.apache.dubbo.rpc.cluster.router.tag.TagStateRouterFactory
```

源码树中 `dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/` 按实现分为 `affinity`、`condition`（含 `config`、`matcher`）、`file`、`mesh`、`mock`、`script`、`state`、`tag` 八个子包。

> [!WARNING]
> 两个容易踩坑的注册事实：
>
> 1. `script=` 与 `file=` 只在**测试资源**里注册，主 resources 的 StateRouterFactory 文件没有它们——不要在生产配置里指望 `script` 路由开箱即用。
> 2. legacy `RouterFactory` SPI 在 3.3.6 **已无任何注册文件**，旧的「RouterFactory 扩展名」玩法正式退场。

仅存的保留旧命名的两个类是 `MeshRuleRouter` 与 `MockInvokersSelector`。

### Where Rules Come From: Directory Subscription and Hot Update

路由规则不是静态配置文件，而是**配置中心驱动的动态数据**。以应用级条件路由为例：

```text
配置中心（Nacos/Zookeeper 等）写入 key: {application}.condition-router
        │  规则变更推送
        ▼
AppRouterFactory / ServiceRouterFactory 创建并持有 ConditionStateRouter
        │  notify(invokers) 时同步规则 → 重新解析 conditions → 原子替换内部 matcher
        ▼
SingleRouterChain 持有 StateRouter 数组，下一次 simpleRoute 即按新规则过滤
```

`AppStateRouterFactory` / `ServiceStateRouterFactory` / `ProviderAppStateRouterFactory` 对应「应用级 Consumer 规则」「接口级规则」「应用级 Provider 规则」三种订阅 key 的拆分；`AppScriptRouterFactory` 同理为 script 规则提供应用级订阅。这种「规则解析结果热替换」的设计意味着：**规则变更不需要重启，也不重建 RouterChain，只影响下一次 route 的过滤结果**。

### Routing Snapshot: The Governance Value of buildSnapshot

这里有两个容易混淆的同名能力，要分开看：

- `StateRouter#buildSnapshot()` 在 `AbstractStateRouter.java` 里是 **`public final String`**，实现只有一行 `return doBuildSnapshot() + "            v \n" + nextRouter.buildSnapshot();`——它沿责任链递归拼接**纯文本**，供 QoS 的 `routerSnapshot` 命令回给运维看；默认实现 `doBuildSnapshot()` 返回 `"Xxx not support\n"`，所以只有重写了的 Router 才有内容。
- 真正记录「每个 StateRouter 各自保留了哪些实例」的节点树是 `SingleRouterChain#buildRouterSnapshot(...)` 用 `RouterSnapshotNode` 拼出来的，触发条件是 `RpcContext.getServiceContext().isNeedPrintRouterSnapshot()`；`simpleRoute` 里 `headStateRouter.route(..., false, null)` 传 `false` 表示**不收集**，只有走到 `routeAndPrint` 时才把 `needToPrintMessage=true` 和 `Holder` 一起传进去。

Dubbo Admin 的「路由分析」就是靠后者回答灰度排查时的「为什么这个 Consumer 只调到了这几台机器」。

## StateRouter Interface and legacy Router

### StateRouter: An Interface Since 3.0

一个常见误传是「StateRouter 是 3.3 新引入的」。事实是：`StateRouter` 标注 **`@since 3.0`**，3.0 起就是路由体系的核心抽象。

```java
public interface StateRouter<T> {

// ...
    URL getUrl();

// ...
    BitList<Invoker<T>> route(
            BitList<Invoker<T>> invokers,
            URL url,
            Invocation invocation,
            boolean needToPrintMessage,
            Holder<RouterSnapshotNode<T>> nodeHolder)
            throws RpcException;

// ...
    boolean isRuntime();

// ...
    boolean isForce();

// ...
    void notify(BitList<Invoker<T>> invokers);

// ...
    String buildSnapshot();

    default void stop() {
        // do nothing by default
    }

// ...
    void setNextRouter(StateRouter<T> nextRouter);
}
```

签名要点（`StateRouter.java`）：

- 入参是 `BitList<Invoker<T>>`——3.x 为路由过滤专门设计的位图列表，过滤操作只翻转 bit，不做列表拷贝，这是 StateRouter 体系性能优化的基石。
- **返回值是 `BitList<Invoker<T>>`，而不是 `RouterResult`**。`RouterResult` 是 legacy `Router` 接口四参 `route()` 的返回类型（`Router.java`），别把两者的返回语义搞混。
- `notify(BitList)`接收规则/实例变更；`buildSnapshot()` 返回**字符串**（供 QoS 展示的链路文本，不是节点树）；`setNextRouter(...)`把多个 StateRouter 串成责任链。
- `isRuntime()`、`isForce()` 暴露规则的 runtime / force 语义。
- **没有 `getPriority()` 方法**；同样**不存在 `StateRouterChain` 这个类**，链的载体仍是 `RouterChain` / `SingleRouterChain`；也不存在 `isPool` / `getPool` 之类的方法（全仓库无匹配）。

### StateRouter Chain and Coexistence with legacy Router

运行时两条链串行执行，入口是 `SingleRouterChain.route`：它先校验「传进来的地址集合是不是我缓存的那一份」（不一致直接抛 `IllegalStateException`，防止路由用过期地址），然后按 `isNeedPrintRouterSnapshot()` 分成 `routeAndPrint`（要出快照）与 `simpleRoute`（常规快路径）两支——所以快照是**旁路**，常态路径不做任何收集。`simpleRoute` 里再先跑 StateRouter 链、后跑 legacy Router：

```java
public List<Invoker<T>> route(URL url, BitList<Invoker<T>> availableInvokers, Invocation invocation) {
    if (invokers.getOriginList() != availableInvokers.getOriginList()) {
        logger.error(
                INTERNAL_ERROR,
                "",
                "Router's invoker size: " + invokers.getOriginList().size() + " Invocation's invoker size: "
                        + availableInvokers.getOriginList().size(),
                "Reject to route, because the invokers has changed.");
        throw new IllegalStateException("reject to route, because the invokers has changed.");
    }
    if (RpcContext.getServiceContext().isNeedPrintRouterSnapshot()) {
        return routeAndPrint(url, availableInvokers, invocation);
    } else {
        return simpleRoute(url, availableInvokers, invocation);
    }
```

> [!NOTE]
> legacy `Router` 接口**没有整体标注 `@Deprecated`**（`Router.java`），只有旧的三参 `route` default 方法单独标了 `@Deprecated`。也就是说四参 `route` + `RouterResult` 仍是受支持的 legacy 路径，由 `SingleRouterChain.simpleRoute` 第二段循环调用；而 `MockInvokersSelector` 实际继承 `AbstractStateRouter`（见下文 [Script Mesh Mock Router Code](#script-mesh-mock-router-code) 节），走 StateRouter 链而非 legacy 路径。

### BitList: A Data Structure Born for Routing

StateRouter 签名里反复出现的 `BitList<Invoker<T>>` 值得单独说一句。传统路由每过滤一次就 `new ArrayList` 拷贝一遍，规则一多开销叠加。BitList 用位图表达「哪些下标的 invoker 存活」，`route()` 过滤只是翻转 bit，`clone()` 是位拷贝而非对象拷贝；`removeAll`、集合运算都退化为位运算。这也是 StateRouter 链可以把七八个路由串起来跑而不明显拖慢调用的前提。理解这一点，才能理解为什么 3.x 坚持把返回类型从 `List` 换成 `BitList`。

### How the Chain of Responsibility Is Assembled

`setNextRouter(...)`把 StateRouter 串成单向链，`RouterChain` 构建时按扩展顺序（mock → condition → service/app → provider-app → standard-mesh-rule → script-app → tag）组装。过滤是**短路式**的：某个 StateRouter 把 BitList 清空后，后续路由拿到空列表，通常会直接透传。这就是 `force=true` 规则的底层含义——它敢于返回空结果，而 `force=false` 的实现会在返回空前尝试兜底回退（如 TagStateRouter 的 FAILOVER）。

## Conditional Routing Rule Syntax

条件路由是治理控制台上最常用的规则：一段 `conditions` YAML，每条形如 `when => then`。`ConditionStateRouter` 解析时的第一件事很直白——把前缀剪掉：

```java
public void init(String rule) {
    try {
        if (rule == null || rule.trim().length() == 0) {
            throw new IllegalArgumentException("Illegal route rule!");
        }
        rule = rule.replace("consumer.", "").replace("provider.", "");
        int i = rule.indexOf("=>");
        String whenRule = i < 0 ? null : rule.substring(0, i).trim();
        String thenRule = i < 0 ? rule.trim() : rule.substring(i + 2).trim();
        Map<String, ConditionMatcher> when =
                StringUtils.isBlank(whenRule) || "true".equals(whenRule) ? new HashMap<>() : parseRule(whenRule);
        Map<String, ConditionMatcher> then =
                StringUtils.isBlank(thenRule) || "false".equals(thenRule) ? null : parseRule(thenRule);
        // NOTE: It should be determined on the business level whether the `When condition` can be empty or not.
        this.whenCondition = when;
        this.thenCondition = then;
    } catch (ParseException e) {
        throw new IllegalStateException(e.getMessage(), e);
    }
}
```

### Delimiters: Only Four Kinds

解析器用一个正则把表达式切成 token，**只识别 `&`、`=`、`!=`、`,` 四种分隔符**：

```java
protected static final Pattern ROUTE_PATTERN = Pattern.compile("([&!=,]*)\\s*([^&!=,\\s]+)");
protected Map<String, ConditionMatcher> whenCondition;
protected Map<String, ConditionMatcher> thenCondition;
protected List<ConditionMatcherFactory> matcherFactories;
```

> [!WARNING]
> 打假：条件路由**不存在 `in` / `not in` / `matches` / `any` 运算符**。在 `condition/` 包内按词搜索，`matches`/`mismatches` 只是变量名，不是语法。多值集合用逗号分隔（`method=hello,hi`），语义是「任一命中即匹配」。网上教程里的 `host in (...)` 写法在 3.3.6 里只会把 `in` 当作待比较的字面值，匹配必然失败。

### key Matcher: Three Kinds of SPI

key（等式左边）由 `ConditionMatcherFactory` SPI 分发，共三种实现：

| Factory | 匹配对象 | 说明 |
|---|---|---|
| `attachment`（`AttachmentConditionMatcherFactory`） | Invocation attachment | `attachments` 硬编码（`AttachmentConditionMatcherFactory.java`） |
| `argument`（`ArgumentConditionMatcherFactory`） | 方法实参 | 见下文 `arguments[i]` 写法 |
| `param`（`UrlParamConditionMatcherFactory`） | URL 参数（兜底） | `shouldMatch` 恒为 true，`host`/`method`/`protocol`/`port`/`application` 等全部走这里（`UrlParamConditionMatcherFactory.java`） |

常量来源：`arguments` 的 key 常量 `Constants.ARGUMENTS = "arguments"`（`dubbo-cluster/.../cluster/Constants.java`）；其余任意 URL 参数名直接作 key。

`method` / `methods` 在 when 侧有特殊处理：不再查 URL 参数，而是取**用户实际调用的方法名**（`AbstractConditionMatcher.java`），所以 `method = find*` 匹配的是 invocation 的方法，而非 Provider URL 上的方法列表参数。

### Value Matcher: Two Kinds of SPI

等式右边（值）由 `pattern.ValuePattern` SPI 处理，只有两种：

- `range=`：区间匹配，用 `~` 表示范围（如 `port = 20880~20890`）。
- `wildcard=`：通配匹配，支持 `*`，同时是兜底实现（order = MAX）——普通字符串走等值比较。

`arguments` 的写法是 **`arguments[0]=1`**（下标方括号，正则 `arguments\[([0-9]+)\]`，`ArgumentConditionMatcher.java`），还支持按 `.` 深入对象属性：`arguments[0].inner`。

> [!WARNING]
> 打假：`arguments[0] = 'xxx'` 这种**带引号的写法不被任何特殊处理**，引号会作为字面字符参与通配比较（`WildcardValuePattern` 底层走 `UrlUtils.isMatchGlobPattern` 等值比较，`UrlUtils.java`），导致匹配失败。官方测试用例一律是无引号形式（`ConditionStateRouterTest.java`）。

### then-Side Boundaries

`=>` 后面（then 侧）只能写 **Provider URL 参数**（`host`、`port`、`protocol`、`application` 等）。原因很硬：`matchThen` 调用时传入的 `invocation` 是 `null`（`ConditionStateRouter.java`），Invocation 级别的 key（`method`、`arguments`、`attachments`）在 then 侧根本取不到值，写了也是无效规则。

### Rule Example

以下写法均可在 3.3.6 中实际生效：

```yaml
# 黑白名单：禁止指定 Consumer IP 调用
conditions:
  - host = 10.20.153.10 => host = 10.20.153.11   # host=10.20.153.10 的请求被路由到 10.20.153.11（host 不匹配则无实例，等效禁用）

# 读写分离：find 开头的方法不去指定机器
conditions:
  - method = find* => host != 10.20.153.11       # 通配 * 命中 findList / findUser 等

# 按参数路由：第一个参数为 a 的请求固定到指定实例（灰度/压测）
conditions:
  - arguments[0] = a => host = 10.20.153.10

# 多值任一命中：method=hello 或 hi 都不访问 10.20.153.11
conditions:
  - method = hello,hi => host != 10.20.153.11
```

### rule Field: force / runtime / enabled

每条路由规则（`AbstractRouterRule`）有三个控制字段：

| 字段 | 默认 | 含义 | 源码 |
|---|---|---|---|
| `force` | `false` | true 时路由失败（过滤后为空）也强制返回空列表，不做兜底回退 | `AbstractRouterRule.java`、`ConditionStateRouter.java` |
| `runtime` | `false` | true 时每次调用重新解析规则（配合动态参数），false 时仅订阅变更时解析 | `AbstractRouterRule.java`、`ConditionStateRouter.java` |
| `enabled` | `true` | false 时该条规则整体停用 | `ConditionStateRouter.java` |

### Details of the Parsing Process

`ConditionStateRouter` 的解析主循环把 `whenRule`/`thenRule` 分别交给 `parseRule`：正则交替捕获「分隔符 token + 值 token」，遇到 `&` 之前累积的键值对归入同一条件组（组内全部命中才算命中），`&` 开启新组（组间任一命中即通过）——即条件路由表达式本身就是 **DNF（析取范式）** 语义。解析结果不是字符串而是预编译好的 matcher 列表，存进 `whenCondition` / `thenCondition`，调用期只做匹配、不做解析。

`matchThen`（`ConditionStateRouter.java`）把 Provider URL 逐个交给 then matcher，命中的保留。整条规则对一次调用的作用可概括为：

```text
invocation + consumerUrl ──when 匹配──> 不命中：本条规则对该调用不生效，invokers 原样返回
                          └─命中──> 取 Provider URL 集合 ──then 过滤──> 仅保留 then 命中的实例
```

### tag-router and condition-router Rule Locations

动态规则在配置中心的位置约定（3.x 应用级服务发现模式）：

- 应用级条件规则：`{appName}.condition-router`，内容 YAML 的 `conditions` 列表。
- 标签规则：`{providerAppName}.tag-router`，内容 YAML 的 `force` 与 `tags`（`key: tag值`、`enable: true`）。
- 接口级条件规则：`{interfaceName}:{version}:{group}.condition-router`（对应 `ServiceStateRouterFactory` 的订阅维度）。

规则内容第一行通常是 `scope: application`（或 `service`）与 `key: 应用名/服务名`，RouterFactory 构造时用它决定规则归属，scope 不匹配的规则会被丢弃。

## Tag Routing

标签路由是**应用级**规则：动态规则以 `providerApplication + ".tag-router"` 为 key 存储（`TagStateRouter.java` 的 `notify()` 按 Provider 应用订阅），而不是接口级。实现类是 `TagStateRouter`（`tag/TagStateRouter.java`）。

### Where Tags Come From

请求侧标签的取值顺序：先取 invocation attachment，再退回 URL 参数，key 统一为 `dubbo.tag`（`CommonConstants.java`）：

```java
String tag = StringUtils.isEmpty(invocation.getAttachment(TAG_KEY))
        ? url.getParameter(TAG_KEY)
        : invocation.getAttachment(TAG_KEY);
```

### force Semantics and Degradation

标签规则的 `force` 默认是 `false`（`AbstractRouterRule.java`）；另一开关 `isForceUseTag` 读 `dubbo.force.tag`，默认 `"false"`（`TagStateRouter.java`），源码注释明确写着 "force.tag is set by default to false"。

当没有匹配标签的实例时，`force=false` 的降级行为是 **FAILOVER——回退到全部无标签实例**，而不是直接报无可用 Provider：

```java
public List<Invoker<T>> simpleRoute(URL url, BitList<Invoker<T>> availableInvokers, Invocation invocation) {
    BitList<Invoker<T>> resultInvokers = availableInvokers.clone();

    // 1. route state router
    resultInvokers = headStateRouter.route(resultInvokers, url, invocation, false, null);
    if (resultInvokers.isEmpty() && (shouldFailFast || routers.isEmpty())) {
        printRouterSnapshot(url, availableInvokers, invocation);
        return BitList.emptyList();
    }

    if (routers.isEmpty()) {
        return resultInvokers;
    }
    List<Invoker<T>> commonRouterResult = resultInvokers.cloneToArrayList();
    // 2. route common router
    for (Router router : routers) {
        // Copy resultInvokers to a arrayList. BitList not support
        RouterResult<Invoker<T>> routeResult = router.route(commonRouterResult, url, invocation, false);
        commonRouterResult = routeResult.getResult();
        if (CollectionUtils.isEmpty(commonRouterResult) && shouldFailFast) {
            printRouterSnapshot(url, availableInvokers, invocation);
            return BitList.emptyList();
        }

        // stop continue routing
        if (!routeResult.isNeedContinueRoute()) {
            return commonRouterResult;
        }
    }

    if (commonRouterResult.isEmpty()) {
        printRouterSnapshot(url, availableInvokers, invocation);
        return BitList.emptyList();
    }

    return commonRouterResult;
}
```

也就是说：给某批实例打了 `tag=gray` 后，只有带 `dubbo.tag=gray` 的请求会命中它们；其他请求落到无标签实例上。若想让「请求带了一个不存在的标签」直接失败（测试环境拦截错误流量），才需要 `force: true`。

静态标签（Provider 侧 `-Ddubbo.application.tag=xxx` 启动参数打的标签）是另一条腿：动态规则里某个 tag 标记 `enable: false` 时，请求可以降级匹配**静态标签相同的实例**（`filterUsingStaticTag` ； 的兜底顺序）。完整匹配优先级：

```text
1. invocation attachment dubbo.tag == 动态规则中的 tag（enable 的）
2. 静态标签 == 动态规则中该 tag 的静态匹配
3. force=false：回退到全部无标签实例
4. force=true：空列表（宁可报错）
```

> [!TIP]
> 灰度发布的常见组合：新版本实例打 `tag=gray`（静态），网关/灰度 Consumer 请求 attachment 带 `dubbo.tag=gray`，标签路由自动把灰度流量圈在新实例上；灰度结束后删除规则即可，无需改任何实例配置。

## Mesh Rule Routing

`mesh/route/MeshRuleRouter.java` 是抽象类，配套 `StandardMeshRuleRouter` 与 `StandardMeshRuleRouterFactory`（SPI 名 `standard-mesh-rule`）。它的规则格式是 mesh 特有的 YAML/JSON 结构（`mesh/rule` 包），面向 xDS / Dubbo Mesh 场景——由控制面下发规则、数据面解析生效。

不需要把它当成第三种「语法体系」去学：MeshRuleRouter 与条件路由**共用 StateRouter 体系**（同样实现 `StateRouter`、同样挂在 StateRouter 链上、同样跑在 `simpleRoute` 的第一段），差异只在规则来源与格式。裸部署 Dubbo 3.3.6（无 Mesh 控制面）时不会触发该路由。

`StandardMeshRuleRouterFactory` 在 SPI 文件里的名字是 `standard-mesh-rule`，规则体通过 `mesh/rule` 包的模型解析为统一的 `MeshRule` 抽象，再按 `MeshRoute` 维度匹配实例。它的定位是「Dubbo 迁往 Mesh 架构后，K8s/Istio 控制面的流量规则落到 Dubbo 数据面的适配层」——如果你没有在用 Dubbo Mesh 或 xDS 下发，可以整节跳过。

## Current Status of Script and File Routing

`script/` 与 `file/` 子包在 3.3.6 源码树中依然存在：`ScriptStateRouter`（`script/config/AppScriptRouterFactory` 提供应用级订阅，SPI 名 `script-app`）支持 Groovy 脚本规则——脚本里写一段返回 `BitList` 过滤逻辑的代码；`file/` 子包则支持把路由规则放在本地文件。但如前所述，`script=`（除 `script-app` 外）与 `file=` **没有出现在主 resources 的 StateRouterFactory SPI 文件里**，仅在测试资源注册。结论：脚本路由理论上可用（`script-app` 已注册），file 路由则属于遗留能力，生产上不要依赖。

## Comparison of Three Rule Types

| 维度 | 条件路由 | 标签路由 | Mesh 规则 |
|---|---|---|---|
| SPI 扩展名 | `condition` | `tag` | `standard-mesh-rule` |
| 规则粒度 | 接口级 / 应用级 | 应用级（按 Provider 应用订阅） | Mesh 控制面下发 |
| 格式 | `when => then` 表达式 | YAML，`force` + `tags` 列表 | YAML/JSON（mesh 专有） |
| 典型用途 | 黑白名单、参数路由、读写分离 | 灰度发布、流量打标 | xDS 流量治理 |
| 请求侧打标方式 | 规则内 `arguments`/`attachments` | attachment / URL 参数 `dubbo.tag` | 控制面定义 |

## Default Value Summary

| 配置/字段 | 默认值 | 源码位置 |
|---|---|---|
| `AbstractRouterRule.force` | `false` | `AbstractRouterRule.java` |
| 规则 `runtime` | `false` | `AbstractRouterRule.java`（`ConditionStateRouter.java` 读取） |
| 规则 `enabled` | `true` | `AbstractRouterRule.java`（`ConditionStateRouter.java` 读取） |
| `dubbo.force.tag`（isForceUseTag） | `"false"` | `TagStateRouter.java` |
| 标签 key `dubbo.tag` | —（常量 `TAG_KEY`） | `CommonConstants.java` |
| mock 路由（`MockInvokersSelector`） | 常驻内置 | legacy 链，见 cluster.md |
| legacy `Router` 四参 route | 未废弃 | `Router.java` |

## Affinity Routing

亲和性路由由 `AffinityStateRouter`（`router/affinity/AffinityStateRouter.java`，`NAME = "affinity"`）实现，配套 `AffinityStateRouterFactory` 与 `affinity/config/` 下的 `AffinityServiceStateRouter` / `AffinityProviderAppStateRouter`。规则在配置中心的 key 形如 `{name}.affinity-router`，格式：

```yaml
configVersion: v3.1
scope: service          # 或 application
key: service.apache.com
enabled: true
runtime: true
affinityAware:
  key: region           # 按哪个 URL 参数做亲和
  ratio: 20             # 命中比例阈值（0~100）
```

`doRoute`（`AffinityStateRouter.java`）的逻辑不是「硬过滤」，而是**按比例放行的软约束**：

1. 用 `affinityKey`（如 `region`）构造 `ConditionMatcher`（`getMatcher` 取 `param` 工厂），从候选里挑出「该 key 命中本 Consumer 参数值」的实例。
2. 计算命中比例 `result.size() / invokers.size()`，若 **≥ `ratio/100`** 则只返回命中子集；否则认为「亲和实例太少、不值得收敛」，直接返回原始全量列表并打 warn 日志（`CLUSTER_CONDITIONAL_ROUTE_LIST_EMPTY`）。

也就是说亲和性路由是一种「能聚则聚、不能聚就摊开」的策略，适合把同一区域/同一租户的流量尽量圈在一起、又不致于在实例稀疏时反而恶化分布。

> [!WARNING]
> `affinity` 虽然在源码树里完整实现，但**没有出现在主 resources 的 `StateRouterFactory` SPI 文件里**（那 8 项里没有 `affinity`），与 `script`/`file` 的处境类似——默认不会自动激活，生产使用需自行注册 `AffinityStateRouterFactory`。

## Source-level Route Execution (Overview)

本节补的是各路由的**调用期执行代码**（语法、注册、解析在前几节已经讲完）。先澄清一个入口误区：StateRouter 的公开 `route(...)` 是 `AbstractStateRouter` 里的 `final` 方法（`AbstractStateRouter.java`），它负责构建快照节点、调 `doRoute`、并用 `invokers.and(routeResult)` 做「只能收窄、不能新增」的安全交集；**真正的过滤逻辑写在各子类的 `doRoute(...)` 里**。下面所有「route 执行」都指 `doRoute`。

## ConditionStateRouter route Execution

`ConditionStateRouter` 继承 `AbstractStateRouter`，所有匹配在 `doRoute` 完成（`ConditionStateRouter.java`）：

```java
    protected BitList<Invoker<T>> doRoute(
            BitList<Invoker<T>> invokers,
            URL url,
            Invocation invocation,
            boolean needToPrintMessage,
            Holder<RouterSnapshotNode<T>> nodeHolder,
            Holder<String> messageHolder)
            throws RpcException {
        if (!enabled) {
// ...
            return invokers;
        }

        if (CollectionUtils.isEmpty(invokers)) {
// ...
            return invokers;
        }
        try {
            if (!matchWhen(url, invocation)) {
// ...
                return invokers;
            }
            if (thenCondition == null) {
                logger.warn(
                        CLUSTER_CONDITIONAL_ROUTE_LIST_EMPTY,
                        "condition state router thenCondition is empty",
                        "",
                        "The current consumer in the service blocklist. consumer: " + NetUtils.getLocalHost()
                                + ", service: " + url.getServiceKey());
// ...
                return BitList.emptyList();
            }
            BitList<Invoker<T>> result = invokers.clone();
            result.removeIf(invoker -> !matchThen(invoker.getUrl(), url));

            if (!result.isEmpty()) {
// ...
                return result;
            } else if (this.isForce()) {
                logger.warn(
                        CLUSTER_CONDITIONAL_ROUTE_LIST_EMPTY,
                        "execute condition state router result list is empty. and force=true",
                        "",
                        "The route result is empty and force execute. consumer: " + NetUtils.getLocalHost()
                                + ", service: " + url.getServiceKey() + ", router: "
                                + url.getParameterAndDecoded(RULE_KEY));
// ...
                return result;
            }
        } catch (Throwable t) {
            logger.error(
                    CLUSTER_FAILED_EXEC_CONDITION_ROUTER,
                    "execute condition state router exception",
                    "",
                    "Failed to execute condition router rule: " + getUrl() + ", invokers: " + invokers + ", cause: "
                            + t.getMessage(),
                    t);
        }
// ...
        return invokers;
    }
```

**`force` 兜底的真实代码**（最关键事实）：`doRoute` 在 `then` 过滤后若结果为空，先判断 `this.isForce()`——`true` 时直接 `return result`（此时 `result` 是空 `BitList`，即「宁可报错也不放行」）；`false` 时不进该分支，方法落到最后一行 `return invokers`，把**原始全量列表**交出去做兜底。

`matchWhen` / `matchThen` 的真实实现（`ConditionStateRouter.java`）只差一个参数：

```java
boolean matchWhen(URL url, Invocation invocation) {
    if (CollectionUtils.isEmptyMap(whenCondition)) {
        return true;
    }

    return doMatch(url, null, invocation, whenCondition, true);
}
// ...
private boolean matchThen(URL url, URL param) {
    if (CollectionUtils.isEmptyMap(thenCondition)) {
        return false;
    }

    return doMatch(url, param, null, thenCondition, false);
}
```

`doMatch`把每个 `ConditionMatcher` 对 Provider/Consumer URL 做 `isMatch`，组内（同一 key 的多值）需全命中、组间（不同 key）任一命中即通过——这与已有「DNF 解析语义」一节呼应。`then` 侧 `invocation=null` 的硬约束已在「then-Side Boundaries」一节说明。

**BitList 的位运算语义**：`invokers.clone()` 是位拷贝；`removeIf`（`ConditionStateRouter.java`）只翻转 bit 标记某下标实例被剔除，不重建 List；`AbstractStateRouter.route` 里的 `invokers.and(routeResult)`（`AbstractStateRouter.java`）是位与（交集）——保证任何 StateRouter 只能在传入集合内收窄，绝不可能凭空引入新实例。对比旧 `ConditionRouter`：旧版 `route` 返回 `List<Invoker<T>>`（每次过滤 `new ArrayList` 拷贝），新版返回 `BitList` 即为此优化。

> [!NOTE]
> 打假补充：源码树中**不存在 `AbstractConditionRouter` 这个类**（仅在 `condition/` 包下有 `MultiDestConditionRouter` 等具体实现）。现有「解析主循环」一节提到的 `ConditionStateRouter` 构造/解析入口（`init` 在，`ROUTE_PATTERN` 在 ）属实，但过滤逻辑的正确落点是 `doRoute` 而非 `route`——因为 `route` 已被 `AbstractStateRouter` 用 `final` 锁死。

## TagStateRouter route Execution

`TagStateRouter.doRoute`（`tag/TagStateRouter.java`）的骨架是「取 tag → 动态标签匹配 → 失败回退静态/无标签」：

```java
        final TagRouterRule tagRouterRuleCopy = tagRouterRule;
        if (tagRouterRuleCopy == null || !tagRouterRuleCopy.isValid() || !tagRouterRuleCopy.isEnabled()) {
// ...
            return filterUsingStaticTag(invokers, url, invocation);
        }

        BitList<Invoker<T>> result = invokers;
        String tag = StringUtils.isEmpty(invocation.getAttachment(TAG_KEY))
                ? url.getParameter(TAG_KEY)
                : invocation.getAttachment(TAG_KEY);
// ...
            // If there's no tagged providers that can match the current tagged request. force.tag is set by default
            // to false, which means it will invoke any providers without a tag unless it's explicitly disallowed.
            if (CollectionUtils.isNotEmpty(result) || isForceUseTag(invocation)) {
// ...
                return result;
            }
            // FAILOVER: return all Providers without any tags.
            else {
                BitList<Invoker<T>> tmp = filterInvoker(
                        invokers, invoker -> addressNotMatches(invoker.getUrl(), tagRouterRuleCopy.getAddresses()));
// ...
                return filterInvoker(
                        tmp, invoker -> StringUtils.isEmpty(invoker.getUrl().getParameter(TAG_KEY)));
            }
```

静态标签降级 `filterUsingStaticTag`（`TagStateRouter.java`）是另一条腿：当无动态规则、或动态标签组内无匹配实例（`!isForceUseTag`）时，按 Provider URL 上的 `dubbo.tag` 静态参数匹配，仍为空才回退到全量无标签实例。完整优先级与「force 语义与降级」一节一致，这里补的是**代码落点**。

## RouterChain Assembly and Invocation

**装配**：`RouterChain.buildChain` 一次建出 `mainChain` + `backupChain` 两条 `SingleRouterChain`，用于地址热更新时的无锁切换（`RouterChain.java`）；`buildSingleChain`分别从 `RouterFactory`（legacy）与 `StateRouterFactory`（SPI）拉取激活的 router 实例，legacy router 按 `Router.compareTo` 排序。

**StateRouter 链**：`SingleRouterChain.initWithStateRouters`（`SingleRouterChain.java`）从尾部 `TailStateRouter` 向前用 `setNextRouter` 把每个 StateRouter 串成单向链，头节点存为 `headStateRouter`。因此运行时 StateRouter 链是**递归责任链**：`AbstractStateRouter.route` 调 `doRoute` 后通过 `continueRoute` → `nextRouter.route` 自动级联（`AbstractStateRouter.java`），而不是外层手动循环。

> [!NOTE]
> 两种循环别混：`headStateRouter.route(resultInvokers, url, invocation, false, null)` 只是**调一次**头节点，后面靠 `nextRouter` 递归级联；`simpleRoute` 里真正的 `for (Router router : routers)` 循环跑的是 legacy `routers`（`SingleRouterChain.java`）。另外异常路径也值得记一笔——镜像里 `StateRouter` 之间任何一环抛异常都会一路冒泡到 `AbstractDirectory.list`，这也是 StateRouter 实现里普遍用 `try { ... } catch (Throwable t)` 兜住并 `return invokers` 的原因（`ConditionStateRouter.java`、`TagStateRouter.java` 都这么写）。

**调用点（最关键事实）**：`route` 在 `list` 阶段执行。`AbstractDirectory.list(Invocation)`（`AbstractDirectory.java`）先准备 `availableInvokers = invokers.clone()`，取出 `singleChain` 并加读锁，再于  调 `doList(singleChain, availableInvokers, invocation)`；真正执行过滤的是 `StaticDirectory.doList` 里的 `singleRouterChain.route(getConsumerUrl(), invokers, invocation)`（`StaticDirectory.java`）。`route` 返回的 `List<Invoker<T>>`（`SingleRouterChain.route` → `simpleRoute` 返回 `BitList`，经 `cloneToArrayList`/快照后转 `List`）在 `AbstractDirectory.list` 用 `Collections.unmodifiableList` 包好，交给 `LoadBalance` 选最终实例。

> [!NOTE]
> `grep "extends AbstractDirectory"` 仅命中 `StaticDirectory`，但这是因为 `RegistryDirectory` 经由 `DynamicDirectory`（`DynamicDirectory.java` 声明 `extends AbstractDirectory`）**间接继承**——`RegistryDirectory` 在 3.3.6 **仍然存在**（继承链 `RegistryDirectory → DynamicDirectory → AbstractDirectory`，见 [registry](/docs/CS/Framework/Dubbo/registry.md)），route 调用同样统一经 `AbstractDirectory.list` 发起。`StaticDirectory` 只是另一直接子类，用于直连/多 url 场景。

## Three Config Routers Difference

三者都继承 `ListenableStateRouter`，差异在**订阅 key 维度**与**侧（consumer/provider）**，由构造时传入的 `ruleKey` 决定（`ListenableStateRouter.java` 用 `ruleKey + ".condition-router"` 作为配置中心监听 key）：

| Router | 订阅 key（构造参数） | 侧 | 说明 |
|---|---|---|---|
| `AppStateRouter` | `url.getApplication()`（`AppStateRouter.java`） | Consumer 应用级 | 监听 `{consumerApp}.condition-router` |
| `ServiceStateRouter` | `DynamicConfiguration.getRuleKey(url)`（`ServiceStateRouter.java`，`DynamicConfiguration.java`） | 接口级 | 监听 `{interface:version:group}.condition-router` |
| `ProviderAppStateRouter` | 构造传入 `url.getApplication()`，但 `notify` 内改订阅 Provider 的 `getRemoteApplication()`（`ProviderAppStateRouter.java`） | Provider 应用级 | 监听 `{providerApp}.condition-router`，仅当 Provider 与自身不同应用时订阅 |

`ListenableStateRouter.doRoute`（`ListenableStateRouter.java`）本身不解析 `when/then`，而是把每条 condition 字符串包成一个 `ConditionStateRouter`（`generateConditions`），再依次 `router.route(...)` 串联过滤——所以「config 路由」本质是**一个壳 + 多个内嵌 ConditionStateRouter**。`scope`/`key` 字段由 `AbstractRouterRule.parseFromMap0`（`AbstractRouterRule.java`）解析，但真正决定「这条规则归哪个 Router 管」的是**各 Router 监听的 `ruleKey`**，YAML 里的 `scope` 更多是声明性校验。

Factory 决策（`@Activate` 顺序控制链内先后，值越小越先）：

| Factory | `@Activate(order)` | 创建对象 |
|---|---|---|
| `ServiceStateRouterFactory` | `140`（`ServiceStateRouterFactory.java`） | `ServiceStateRouter` |
| `ProviderAppStateRouterFactory` | `145`（`ProviderAppStateRouterFactory.java`） | `ProviderAppStateRouter` |
| `AppStateRouterFactory` | `150`（`AppStateRouterFactory.java`） | `AppStateRouter` |

三者经 `StateRouterFactory` SPI（主 resources 里的 `service`/`app`/`provider-app` 三项）按 URL 的 `router` 参数激活；`AppStateRouterFactory` 还用双重检查锁保证单例（`AppStateRouterFactory.java`）。

## ConditionRouterRule YAML Parsing

`ConditionRuleParser.parse`（`condition/config/model/ConditionRuleParser.java`）用 SnakeYAML 的 `SafeConstructor` 把原始 YAML 读成 `Map`，再按 `configVersion` 分流：

```java
public static AbstractRouterRule parse(String rawRule) {
    AbstractRouterRule rule;
    Yaml yaml = new Yaml(new SafeConstructor(new LoaderOptions()));
    Map<String, Object> map = yaml.load(rawRule);
    String confVersion = (String) map.get(CONFIG_VERSION_KEY);

    if (confVersion != null && confVersion.toLowerCase().startsWith(RULE_VERSION_V31)) {
        rule = MultiDestConditionRouterRule.parseFromMap(map);
        if (CollectionUtils.isEmpty(((MultiDestConditionRouterRule) rule).getConditions())) {
            rule.setValid(false);
        }
    } else if (confVersion != null && confVersion.compareToIgnoreCase(RULE_VERSION_V31) > 0) {
        logger.warn(
                CLUSTER_FAILED_RULE_PARSING,
                "Invalid condition config version number.",
                "",
                "Ignore this configuration. Only " + RULE_VERSION_V31 + " and below are supported in this release");
        rule = null;
    } else {
        // for under v3.1
        rule = ConditionRouterRule.parseFromMap(map);
        if (CollectionUtils.isEmpty(((ConditionRouterRule) rule).getConditions())) {
            rule.setValid(false);
        }
    }

    if (rule != null) {
        rule.setRawRule(rawRule);
    }

    return rule;
}
```

`ConditionRouterRule` 继承 `AbstractRouterRule`（`ConditionRouterRule.java`），`setConditions` 只负责把 YAML 的 `conditions:` 列表存成 `List<String>`（`ConditionRouterRule.java`），**不做 `when => then` 拆分**：

```java
public static AbstractRouterRule parseFromMap(Map<String, Object> map) {
    ConditionRouterRule conditionRouterRule = new ConditionRouterRule();
    conditionRouterRule.parseFromMap0(map);

    Object conditions = map.get(CONDITIONS_KEY);
    if (conditions != null && List.class.isAssignableFrom(conditions.getClass())) {
        conditionRouterRule.setConditions(
                ((List<Object>) conditions).stream().map(String::valueOf).collect(Collectors.toList()));
    }

    return conditionRouterRule;
}
```

真正的 `when => then` 拆分发生在**下游**：`ListenableStateRouter.generateConditions` 把每条 condition 字符串交给 `new ConditionStateRouter(getUrl(), condition, force, enabled)`，而 `ConditionStateRouter.init` 用 `rule.indexOf("=>")` 把字符串剖成 `whenRule`/`thenRule` 再 `parseRule`（呼应已有「解析主循环」一节）。也就是说：`ConditionRouterRule` 只是「规则容器」，`when/then` 编译发生在 `ConditionStateRouter` 内部。

## Script Mesh Mock Router Code

**ScriptStateRouter**（`script/ScriptStateRouter.java`）：用 `ScriptEngineManager` 取引擎、`Compilable.compile` 预编译 Groovy 脚本（`ScriptStateRouter.java`），`doRoute`在受限 `AccessControlContext` 里 `function.eval(bindings)` 执行脚本，脚本通过 `bindings` 拿到 `invokers`/`invocation`/`context`（`createBindings`）：

```java
Bindings bindings = createBindings(invokers, invocation);
return getRoutedInvokers(
        invokers,
        AccessController.doPrivileged(
                (PrivilegedAction<Object>) () -> {
                    try {
                        return function.eval(bindings);
                    } catch (ScriptException e) {
                        logger.error(
                                CLUSTER_SCRIPT_EXCEPTION,
                                "Scriptrouter exec script error",
                                "",
                                "Script route error, rule has been ignored. rule: " + rule + ", method:"
                                        + RpcUtils.getMethodName(invocation) + ", url: "
                                        + RpcContext.getContext().getUrl(),
                                e);
                        return invokers;
                    }
                },
                accessControlContext));
// ...
protected BitList<Invoker<T>> getRoutedInvokers(BitList<Invoker<T>> invokers, Object obj) {
    BitList<Invoker<T>> result = invokers.clone();
    if (obj instanceof Invoker[]) {
        result.retainAll(Arrays.asList((Invoker<T>[]) obj));
    } else if (obj instanceof Object[]) {
        result.retainAll(
                Arrays.stream((Object[]) obj).map(item -> (Invoker<T>) item).collect(Collectors.toList()));
    } else {
        result.retainAll((List<Invoker<T>>) obj);
    }
    return result;
}
```

注意：主 resources 的 `StateRouterFactory` SPI 只有 `script-app`（`AppScriptRouterFactory`），没有裸 `script`——脚本路由**仅应用级**可用（与「Current Status of Script and File Routing」一节一致）。

**StandardMeshRuleRouter**（`mesh/route/StandardMeshRuleRouter.java`）只覆写 `ruleSuffix()` 返回 `STANDARD_ROUTER_KEY`，逻辑全在父类 `MeshRuleRouter.doRoute`（`MeshRuleRouter.java`）：按 `VirtualService`/`DubboRoute` 维度匹配——先用 `invocation.getServiceName()` 匹配服务（`getDubboRoute`），再用 `DubboMatchRequest.isMatch` 匹配请求参数（`getDubboRouteDestination`），命中后取 `subset` 对应的实例子集做 `result.or(destination)`。`doRoute` 第一行 `if (!ruleCache.containsRule()) return invokers;`即「无 Mesh 控制面不触发」的代码落点——没有从控制面下发的 `MeshRuleCache` 就原样放行。

**MockInvokersSelector**（`mock/MockInvokersSelector.java`）：它**继承自 `AbstractStateRouter`**，是 StateRouter 而不是 legacy Router，所以挂在前一条链上。`notify`（`MockInvokersSelector.java`）按 `MOCK_PROTOCOL` 把实例拆成 `mockedInvokers` 与 `normalInvokers` 两份缓存；`doRoute` 按 `invocation` 附件 `INVOCATION_NEED_MOCK` 决定返回哪一份（`invokers.and(mockedInvokers)` 或 `invokers.and(normalInvokers)`），从而配合 `MockClusterInvoker` 实现 mock 分流。

## Why the Router Was Renamed

老资料里 `ConditionRouter` / `TagRouter` / `ScriptRouter` 被全量改名为 `*StateRouter`，**不是简单的重命名，而是接口语义的整体替换**：

- 旧 `Router` 返回 `List<Invoker<T>>` / `RouterResult<Invoker<T>>`，按 `getPriority()` + `Comparable` 排序，没有链式协作与治理快照。
- 新 `StateRouter`（`@since 3.0`）返回 `BitList<Invoker<T>>`，过滤靠位运算而非重建 List；新增 `setNextRouter` 把多个路由串成责任链、新增 `buildSnapshot()` 输出链路文本供 QoS 排障（节点树另由 `SingleRouterChain#buildRouterSnapshot` 生成）。

旧 `ConditionRouter` / `TagRouter` 类在 3.3.6 整棵源码树中**已删除**（不是保留兼容），因此任何依赖旧类名的代码或资料都会失效。3.x 真正干活的全在 `StateRouter` 链上；legacy `Router` 仅是「接口还在、默认实现已清空」的兼容壳。把 `RouterChain` 重写成「main/backup 双链 + `SingleRouterChain`」也是同一轮重构的一部分——目的是支持地址列表热更新时的无锁切换（见 [cluster](/docs/CS/Framework/Dubbo/cluster.md?id=routerchain)）。

## Pitfall List

1. **类名全是旧版记忆**：`ConditionRouter`、`TagRouter`、`ScriptRouter`、`ServiceRouter` 在 3.3.6 整棵源码树中**已不存在**，实际是 `ConditionStateRouter`、`TagStateRouter`、`ScriptStateRouter`，以及语义拆分后的 `AppStateRouter` + `ServiceStateRouter`。照旧类名搜源码会一无所获。
2. **「StateRouter 是 3.3 新增」是错的**：接口 `@since 3.0`。
3. **返回值搞混**：StateRouter 返回 `BitList<Invoker>`；`RouterResult` 是 legacy 四参 `route()` 的返回类型。
4. **不存在的类与方法**：没有 `StateRouterChain`、没有 `StateRouter#getPriority()`、没有 `isPool`/`getPool`。
5. **条件路由运算符极其克制**：只有 `&`、`=`、`!=`、`,`。`in`/`not in`/`matches`/`any` 都不是语法，逗号分隔的多值即「in」语义。
6. **值不要带引号**：`arguments[0] = 'xxx'` 的引号参与字面比较，永远匹配不上；官方用例全部无引号。
7. **then 侧只能写 URL 参数**：`matchThen` 传 `invocation = null`，then 侧写 `method`/`arguments`/`attachments` 无效。
8. **`consumer.`/`provider.` 前缀是摆设**：解析前先被 `replace` 剥掉，写不写都一样，但写了会让人误以为有 Provider 侧独立语义。
9. **`script`/`file` 路由没在主 SPI 注册**：只在测试资源里出现；legacy `RouterFactory` 更是已无任何 SPI 注册文件。
10. **标签路由的降级不是容错**：`force=false` 时找不到标签实例会回退到**无标签实例**（FAILOVER），别误以为它会 failover 到「同标签的其他实例」——标签实例之间没有二次降级。
11. **`dubbo.force.tag` ≠ 规则 `force`**：前者是 Consumer 侧「强制使用标签」开关，后者是规则自身的「空结果不兜底」开关，两者独立。

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [cluster](/docs/CS/Framework/Dubbo/cluster.md)
- [LoadBalance](/docs/CS/Framework/Dubbo/LoadBalance.md)
- [Governance](/docs/CS/Framework/Dubbo/Governance.md)
- [registry](/docs/CS/Framework/Dubbo/registry.md)

## References

1. [dubbo-cluster router 源码](https://github.com/apache/dubbo/tree/3.3/dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router)
2. [Dubbo 流量管控官方文档](https://cn.dubbo.apache.org/zh-cn/overview/core-features/traffic/)
3. [AffinityStateRouter.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/affinity/AffinityStateRouter.java)

# Dubbo ConfigCenter: DynamicConfiguration and Push

## Introduction

在 Dubbo 3.3.6 中，`DynamicConfiguration`（`dubbo-common`，`org.apache.dubbo.common.config.configcenter`）是**配置与规则平面**的统一抽象：启动期用它拉取全局配置（`dubbo.properties`）与应用级配置，运行期用它的监听器接收治理规则变更（条件路由、标签路由、动态覆盖、Mesh 规则），无需重启。

它和 `Registry`（地址平面）、`MetadataReport`（元数据平面）是三个并列的扩展点，谁也不替代谁：注册中心回答「谁在哪」，配置中心回答「规则是什么」，元数据中心回答「接口长什么样」。三者都用同一个 `URL` 驱动的 SPI 机制装配，但推送模型、缓存位置、失败语义完全不同——本篇只讲配置中心这一根。

## Why the Config Plane Is Separate

如果把治理规则也塞进注册中心，会立刻撞上两个问题：注册中心的数据模型是「服务 → 实例列表」的目录树，写规则没有合适的位置；规则变更的频率与地址变更的频率也不同尺度，混在一起会让 watch 风暴覆盖掉地址推送。

| 平面 | 扩展点 | 存什么 | 典型后端 | 谁在读 |
|---|---|---|---|---|
| 地址 | `Registry` / `RegistryFactory` | 应用实例列表、接口→应用映射 | zookeeper、nacos、multicast、multiple | `RegistryDirectory` |
| 配置与规则 | `DynamicConfiguration` / `DynamicConfigurationFactory` | 全局配置、应用配置、路由与治理规则 | nacos、zookeeper、apollo、file | `ConfigManager`、各 `StateRouter`、`DefaultGovernanceRuleRepositoryImpl` |
| 元数据 | `MetadataReport` / `MetadataReportFactory` | 接口定义、方法签名、应用元数据 | zookeeper、nacos、redis | `MetadataReportService`、服务自省 |

这三根线的装配顺序也有讲究：`DefaultApplicationDeployer.initialize()` 里先 `startConfigCenter()`，再 `startMetadataCenter()`，最后才是模块级 export/refer。原因是配置中心的产物（`Environment` 的 external 配置层）要参与后续所有 `Config` 对象的刷新与校验——它必须最先到位。

## The Extension Chain

<div style="text-align: center;">

![配置中心装配链](./img/dubbo-configcenter.svg)

</div>

<p style="text-align: center;">图 1. 配置中心装配链：六个盒子是从启动到可用的顺序，右列是取数、线程、失败三组语义。</p>

工厂注册名与模块的对应关系（`META-INF/dubbo/internal/org.apache.dubbo.common.config.configcenter.DynamicConfigurationFactory`）：

| 注册名 | 所在模块 | 实现类 |
|---|---|---|
| `nop`（兜底） | `dubbo-common` | `NopDynamicConfiguration` |
| `file` | `dubbo-configcenter-file` | `FileSystemDynamicConfiguration` |
| `nacos` | `dubbo-configcenter-nacos` | `NacosDynamicConfiguration` |
| `zookeeper` | `dubbo-configcenter-zookeeper` | `ZookeeperDynamicConfiguration` |
| `apollo` | `dubbo-configcenter-apollo` | `ApolloDynamicConfiguration` |

`nop` 只注册在 `dubbo-common` 里，实现类注释写明它是兜底：**没有指定配置中心、或指定的名字不是合法扩展时，都会落到它身上**。它的所有方法都是 no-op，`getConfig` 返回 `null`。所以「配了 `protocol=nacos` 却没引依赖」这种场景不会报错，只会静默拿到空配置——这是排查「配置不生效」时第一个要看的地方。

## Startup Path

配置中心的装配全部发生在 `DefaultApplicationDeployer#startConfigCenter()`：

```java
configManager.loadConfigsOfTypeFromProps(ConfigCenterConfig.class);

useRegistryAsConfigCenterIfNecessary();

        // ...
Collection<ConfigCenterConfig> configCenters = configManager.getConfigCenters();
if (CollectionUtils.isEmpty(configCenters)) {
    ConfigCenterConfig configCenterConfig = new ConfigCenterConfig();
    configCenterConfig.setScopeModel(applicationModel);
    configCenterConfig.refresh();
    ConfigValidationUtils.validateConfigCenterConfig(configCenterConfig);
    if (configCenterConfig.isValid()) {
        configManager.addConfigCenter(configCenterConfig);
        configCenters = configManager.getConfigCenters();
    }
} else {
    for (ConfigCenterConfig configCenterConfig : configCenters) {
        configCenterConfig.refresh();
        ConfigValidationUtils.validateConfigCenterConfig(configCenterConfig);
    }
}

if (CollectionUtils.isNotEmpty(configCenters)) {
    CompositeDynamicConfiguration compositeDynamicConfiguration = new CompositeDynamicConfiguration();
    for (ConfigCenterConfig configCenter : configCenters) {
        // Pass config from ConfigCenterBean to environment
        environment.updateExternalConfigMap(configCenter.getExternalConfiguration());
        environment.updateAppExternalConfigMap(configCenter.getAppExternalConfiguration());

                // ...
        compositeDynamicConfiguration.addConfiguration(prepareEnvironment(configCenter));
    }
    environment.setDynamicConfiguration(compositeDynamicConfiguration);
}
```

四件事按固定顺序发生：

1. **读配置项**：`dubbo.config-center.*` 被绑定进 `ConfigCenterConfig`。一个都没有时，仍会 `new` 一份默认对象并 `refresh()`，只要 `isValid()` 就加进去——所以「没配配置中心」与「配了一个连不上的配置中心」在代码路径上是同一条。
2. **注册中心兼职**：`useRegistryAsConfigCenterIfNecessary()` 在 `RegistryConfig.useAsConfigCenter` 为真、且该注册中心协议能提供 `DynamicConfigurationFactory` 时，把 `RegistryConfig` 转成一个 `ConfigCenterConfig` 塞进 `ConfigManager`。ZK / Nacos 都满足这个条件，于是「只配了注册中心」也能当配置中心用。
3. **逐个建客户端**：`prepareEnvironment(configCenter)` 里 `ConfigCenterConfig.toUrl()` 拼出连接 URL，`ConfigurationUtils.getDynamicConfigurationFactory(applicationModel, protocol)` 按 `protocol` 取工厂（作用域跟着 `ApplicationModel` 走），再 `factory.getDynamicConfiguration(url)` 建实例。
4. **合并成一层**：所有实例装进 `CompositeDynamicConfiguration`，最后 `environment.setDynamicConfiguration(...)`。此后框架任何地方拿到的都是这一个 composite 对象，而不是某个具体后端。

`prepareEnvironment` 里还有一步容易漏掉：它会把 `ConfigCenterConfig` 自带的 `externalConfiguration` 直接推给 `Environment`，再远程拉 `configFile`（group 默认 `dubbo`）与 `appConfigFile`（group 用应用名，文件名缺省时回落到 `configFile`）。也就是说，配置中心的内容最终以**两个外部配置 map** 的形式影响 `ConfigManager` 的合并结果，而不是替换掉本地配置。

## Failure Semantics

配置中心连不上时行为分两种，由 `ConfigCenterConfig.check`（即 `dubbo.config-center.check`）决定：

```java
DynamicConfiguration dynamicConfiguration;
try {
    dynamicConfiguration = getDynamicConfiguration(configCenter.toUrl());
} catch (Exception e) {
    if (!configCenter.isCheck()) {
        logger.warn(
                CONFIG_FAILED_INIT_CONFIG_CENTER,
                "",
                "",
                "The configuration center failed to initialize",
                e);
        configCenter.setInitialized(false);
        return null;
    } else {
        throw new IllegalStateException(e);
    }
}
```

- `check=false`（默认）：只打一条 `CONFIG_FAILED_INIT_CONFIG_CENTER` 告警，把 `initialized` 置回 false，返回 `null`。`addConfiguration(null)` 在 composite 里是空操作，于是应用**照常启动**，只是拿不到远程配置与治理规则。
- `check=true`：直接抛 `IllegalStateException`，启动失败。

这段还有一个隐含语义：`checkOrUpdateInitialized(true)` 在进入前先做幂等判断，同一份 `ConfigCenterConfig` 只会初始化一次；失败后 `initialized` 被重置，下一次 `startConfigCenter`（比如另一个 `ModuleModel` 启动）才有机会重试。

## Composite Semantics

`CompositeDynamicConfiguration`（`dubbo-common/.../configcenter/wrapper/`）的定位是「多个配置中心并存时的一层薄壳」，它的两条核心语义都是「遍历」：

```java
private Object iterateConfigOperation(Function<DynamicConfiguration, Object> func) {
    Object value = null;
    for (DynamicConfiguration configuration : configurations) {
        value = func.apply(configuration);
        if (value != null) {
            break;
        }
    }
    return value;
}
```

- **写操作广播**：`addListener` / `removeListener` 遍历每一个后端，全部注册一遍。
- **读操作短路**：`getConfig` / `getProperties` / `getInternalProperty` 挨个问，拿到第一个非 `null` 就返回。

这里有个不显眼但很关键的事实：`configurations` 是 `HashSet`，**遍历顺序不保证**。所以同时配两个配置中心、且两边都有同一个 key 时，「先取到哪一个」没有任何优先级承诺——想表达优先级就必须把不同 key 分到不同中心，或者自己在外层做覆写。

## Where Listeners Run

监听回调不直接跑在后端 SDK 的 I/O 线程上，而是进 `AbstractDynamicConfiguration` 自带的单线程池：

```java
public static final String PARAM_NAME_PREFIX = "dubbo.config-center.";

public static final String THREAD_POOL_PREFIX_PARAM_NAME = PARAM_NAME_PREFIX + "thread-pool.prefix";

public static final String DEFAULT_THREAD_POOL_PREFIX = PARAM_NAME_PREFIX + "workers";

public static final String THREAD_POOL_SIZE_PARAM_NAME = PARAM_NAME_PREFIX + "thread-pool.size";

/**
 * The keep alive time in milliseconds for threads in {@link ThreadPoolExecutor}
 */
public static final String THREAD_POOL_KEEP_ALIVE_TIME_PARAM_NAME =
        PARAM_NAME_PREFIX + "thread-pool.keep-alive-time";

/**
 * The parameter name of group for config-center
 *
 * @since 2.7.8
 */
public static final String GROUP_PARAM_NAME = PARAM_NAME_PREFIX + GROUP_KEY;

/**
 * The parameter name of timeout for config-center
 *
 * @since 2.7.8
 */
public static final String TIMEOUT_PARAM_NAME = PARAM_NAME_PREFIX + TIMEOUT_KEY;

public static final int DEFAULT_THREAD_POOL_SIZE = 1;

/**
 * Default keep alive time in milliseconds for threads in {@link ThreadPoolExecutor} is 1 minute( 60 * 1000 ms)
 */
public static final long DEFAULT_THREAD_POOL_KEEP_ALIVE_TIME = TimeUnit.MINUTES.toMillis(1);
```

线程池由 `initWorkersThreadPool(...)` 建，线程名前缀默认 `dubbo.config-center.workers`，核心与最大线程数都等于 `dubbo.config-center.thread-pool.size`（默认 1），队列是无界 `LinkedBlockingQueue`。默认 1 线程意味着**回调天然串行**：任何一个 `process(ConfigChangedEvent)` 里做了慢操作（比如同步拉一次配置中心、重建整条路由链），后续变更通知都会排队等它。这是「规则变更后生效慢半拍」的常见成因。

## Timeout and Error Handling

`getConfig` 在抽象基类里是 `final`，所有基于 `AbstractDynamicConfiguration` 的后端（nacos / zookeeper / apollo / file）都走同一段执行逻辑：

```java
public final String getConfig(String key, String group, long timeout) throws IllegalStateException {
    return execute(() -> doGetConfig(key, group), timeout);
}
```

```java
protected final <V> V execute(Callable<V> task, long timeout) {
    V value = null;
    try {

        if (timeout < 1) { // less or equal 0
            value = task.call();
        } else {
            Future<V> future = workersThreadPool.submit(task);
            value = future.get(timeout, TimeUnit.MILLISECONDS);
        }
    } catch (Exception e) {
        if (logger.isErrorEnabled()) {
            logger.error(COMMON_UNEXPECTED_EXCEPTION, "", "", e.getMessage(), e);
        }
    }
    return value;
}
```

这里有两处与接口 javadoc 不一致，值得单独记住：

- 接口上写的是「超时抛 `IllegalStateException`」，但 `execute(...)` 把异常**全部吞掉**，只打一条 `COMMON_UNEXPECTED_EXCEPTION` 日志，然后返回 `null`。调用方拿到 `null` 时无法区分「这个 key 本来不存在」和「拉取失败/超时」。
- `timeout < 1` 时不进线程池，直接同步调用 `task.call()`。默认 `dubbo.config-center.timeout` 就是 `-1`，所以**默认是同步调用**，线程池只在显式配了正数超时时才参与。

## Reading Path

`DynamicConfiguration` 对外只有有限的几个入口，分工很清楚：

| 方法 | 语义 |
|---|---|
| `getConfig(key, group, timeout)` | 取单个 key，带超时 |
| `getConfig(key, group)` | 同上，用 `getDefaultTimeout()` |
| `getProperties(key, group, timeout)` | 取整份配置文件（如 `dubbo.properties`），默认实现直接转调 `getConfig` |
| `getConfigItem(key, group)` | 返回 `ConfigItem`，默认实现把内容包一层、`ticket` 为 `null` |
| `getInternalProperty(key)` | 给 `Configuration` 接口用，取内部属性 |
| `publishConfig` / `publishConfigCas` / `removeConfig` | 写回；默认实现返回 `false` / `true`，表示后端不支持 |

`ConfigItem` 只有两个字段：`content` 与 `ticket`。`ticket` 是版本票据，`publishConfigCas` 用它做乐观锁——「只有当前版本还是这张票据时才写入」。默认实现不做 CAS，所以这条能力实际取决于后端。

## Subscription Models per Backend

| 后端 | 订阅机制 | 谁在轮询/watch | 本地缓存 |
|---|---|---|---|
| nacos | SDK 长轮询 + 服务端 push | Nacos SDK `ClientWorker` | 无对外缓存层；`cacheData` 只用于算 changeType |
| zookeeper | Curator `NodeCache` watch，服务端 push | ZK 服务端 | 无；`doGetConfig` 直连 `getData()` |
| apollo | 客户端 HTTP 长轮询 | Apollo SDK `RemoteConfigRepository` | 无；`getConfig` 直连客户端 |
| file | 本地文件系统 | 本进程 | 本地文件即数据源，用于无外部依赖的演示与测试 |
| nop | 无 | 无 | 无，恒返回 `null` |

后端的差异只体现在 `doGetConfig` / `doAddListener` 两个模板方法上，上层语义完全一致——这正是 `AbstractDynamicConfiguration` 存在的意义。

## ConfigCenter vs Registry

当同一后端同时承担两个角色时，Dubbo 靠**路径或命名空间**隔离数据，但客户端是否共享取决于实现：

- **Nacos**：配置中心用 `ConfigService`、注册中心用 `NamingService`，各自由 `NacosFactory` 创建，是两套独立客户端对象；靠 `namespace`+`group`+`dataId` 区分配置，靠 `serviceName`+`group` 区分服务。
- **Zookeeper**：注册中心与配置中心经 `ZookeeperClientManager.connect(url)` **共享同一个 `CuratorFramework`**（按地址缓存复用）。数据靠路径隔离——注册中心写 `/dubbo/<service>/providers/...`，配置中心写 `/dubbo/config/<group>/<key>`。`ZookeeperDynamicConfiguration` 关闭时**不关共享连接**，注释写得很直白：`zkClient is shared in framework, should not close it here`。

反过来，`useRegistryAsConfigCenterIfNecessary()` 让「只配注册中心」的用户也能白拿一个配置中心：它把 `RegistryConfig` 的地址复用成配置中心的连接 URL，协议名不变，只是换了个扩展点去取工厂。

## Governance Consumers

`addListener` 的消费方几乎都在 `dubbo-cluster`：

- `DefaultGovernanceRuleRepositoryImpl`：治理规则统一仓库，负责拉取与监听应用级/服务级规则。
- `ListenableStateRouter`（条件路由）：`process(ConfigChangedEvent)` 里重新拉规则、重建路由链；本地没收到通知时也能手动 `process(new ConfigChangedEvent(...))` 强制刷新。
- `TagStateRouter`（标签路由）：按 tag 规则 key 注册监听。
- `MeshRuleManager`（Mesh 规则）：按应用规则 dataId 注册监听。

这些监听器把「配置变更」翻译成「路由链重建 / 目录刷新」，是 3.x「配置与地址发现解耦」之后的运行时主干。

## Pitfall List

1. **以为接口有 `getConfigsFromCache`**：接口里不存在这个方法，全仓无定义。取数统一走 `getConfig(...)`，缓存只存在于各后端内部。
2. **混淆 `ConfigChangeEvent` 与 `ConfigChangedEvent`**：回调事件类名带 `d`，是 `ConfigChangedEvent`。
3. **以为 Nacos 两个角色共享客户端**：配置中心是 `ConfigService`、注册中心是 `NamingService`，两套对象；反而是 Zookeeper 共享同一个 Curator 连接。
4. **以为 ZK 配置中心是 long poll**：ZK 走 `NodeCache` watch，服务端 push；long poll 只出现在 Nacos SDK 与 Apollo 客户端内部。
5. **以为 `getConfig` 超时会抛异常**：抽象基类把异常吞掉返回 `null`，与接口 javadoc 不符。
6. **以为多配置中心有优先级**：composite 用 `HashSet` 遍历，短路取第一个非空，顺序不保证。
7. **以为没配配置中心就会报错**：没配会走默认 `ConfigCenterConfig`，再解析不到就落到 `nop`，一路静默。

## Links

- [config](/docs/CS/Framework/Dubbo/config.md)
- [Governance](/docs/CS/Framework/Dubbo/Governance.md)
- [Router](/docs/CS/Framework/Dubbo/Router.md)
- [registry](/docs/CS/Framework/Dubbo/registry.md)
- [Metadata](/docs/CS/Framework/Dubbo/Metadata.md)
- [Mesh](/docs/CS/Framework/Dubbo/Mesh.md)

## References

- Dubbo 官方文档 - 动态配置中心: https://dubbo.apache.org/zh-cn/docs/3.3/user/configuration/center/
- Dubbo 配置中心源码 (dubbo-3.3.6 tag): https://github.com/apache/dubbo/tree/dubbo-3.3.6/dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter
- Nacos Config SDK: https://nacos.io/zh-cn/docs/sdk.html
- Apollo 客户端设计 (long poll): https://www.apolloconfig.com/#/zh/design/apollo-design
- Curator NodeCache / Watches: https://curator.apache.org/curator-recipes/NodeCache.html

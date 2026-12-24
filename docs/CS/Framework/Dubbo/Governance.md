# Dubbo Governance: Graceful Shutdown, Mock and Rate Limiting

## Introduction

前面的路由与负载均衡解决的是「流量往哪走」，但一套生产可用的 RPC 框架还要回答另一类问题：进程怎么下线才不杀掉在途请求？新扩容的实例为什么不能一上来就承接满量流量？下游故障时 Consumer 怎么体面地降级？运维如何不重启就上下线一台机器？这些「保障服务可用」的机制——优雅停机、启动预热、Mock 降级、QoS、内置限流——构成了 Dubbo 的服务治理底座，也是本文的主题。

关于这些机制流传着三个几乎人人中招的直觉：优雅停机的 key 是 `dubbo.shutdown.wait`？错，真实 key 是 `dubbo.service.shutdown.wait`，且 `shutdown.wait`/`dubbo.shutdown.wait` 这两个 key 根本不存在；`delay` 配置默认值是 `-1`？错，默认是 `null`，即完全不延迟；限流 Filter 的扩展名是 `exec-limit`？错，是 `executelimit`。

本文版本基线：Apache Dubbo **3.3.6**，所有结论均逐文件核对自源码 tag `dubbo-3.3.6`。路由规则的细节见 [Router](/docs/CS/Framework/Dubbo/Router.md)，Filter 体系见 [Filter](/docs/CS/Framework/Dubbo/Filter.md)。

停机顺序是治理里最容易出错的一环：顺序反了，请求会在「已经没人接」和「还在打进来」之间丢一批。

<div style="text-align: center;">

![优雅停机顺序](./img/dubbo-shutdown-order.svg)

</div>

<p style="text-align: center;">图 1. 优雅停机顺序：先排空在途请求，再拆协议、注册中心与线程池，两个 10000ms 各管一段。</p>

- `dubbo.service.shutdown.wait` 等的是业务线程跑完，`server.shutdown.timeout` 等的是连接关闭，两者不是同一个超时。
- `kill -9` 会让第二步完全跳过，任何优雅停机配置都失效。
- `delay` 与 `warmup` 属于启动侧，不参与停机流程。

## Graceful Shutdown

### Actual Configuration key and Default Values

优雅停机相关的配置 key 只有三个是真实的：

| key | 含义 | 状态 |
|---|---|---|
| `dubbo.service.shutdown.wait` | 停机等待时长（毫秒） | 现行，`CommonConstants.java` `SHUTDOWN_WAIT_KEY` |
| `dubbo.service.shutdown.wait.seconds` | 停机等待时长（秒） | `@Deprecated`（`CommonConstants.java`） |
| `shutdown.wait` / `dubbo.shutdown.wait` | — | **不存在**，打了也不生效 |

默认值是 `DEFAULT_SERVER_SHUTDOWN_TIMEOUT = 10000`（毫秒，`CommonConstants.java`）。读取逻辑集中在 `ConfigurationUtils.getServerShutdownTimeout`（`ConfigurationUtils.java`），注意其中一段容易被忽视的短路逻辑：**如果实际停机已经超过预期时间，直接返回 1ms**——避免停机流程被一个已经超时的等待卡住。

### Hook Chain: DubboShutdownHook.doDestroy

`DubboShutdownHook`（`DubboShutdownHook.java`）注册为 JVM shutdown hook，核心逻辑在 `doDestroy()`：

```java
    private void doDestroy() {
        int timeout = ConfigurationUtils.getServerShutdownTimeout(applicationModel);
        ConfigurationUtils.setExpectedShutdownTime(System.currentTimeMillis() + timeout);

        // send readonly for shutdown hook
        List<GracefulShutdown> gracefulShutdowns =
                GracefulShutdown.getGracefulShutdowns(applicationModel.getFrameworkModel());
        for (GracefulShutdown gracefulShutdown : gracefulShutdowns) {
            gracefulShutdown.readonly();
        }

        boolean hasModuleBindSpring = false;
        // check if any modules are bound to Spring
        for (ModuleModel module : applicationModel.getModuleModels()) {
            if (module.isLifeCycleManagedExternally()) {
                hasModuleBindSpring = true;
                break;
            }
        }
        if (hasModuleBindSpring) {
            if (timeout > 0) {
                long start = System.currentTimeMillis();
// ...
                logger.info(
                        "Waiting for modules(" + applicationModel.getDesc() + ") managed by Spring to be shutdown.");
                while (!applicationModel.isDestroyed()
                        && hasModuleBindSpring
                        && (System.currentTimeMillis() - start) < timeout) {
                    try {
                        TimeUnit.MILLISECONDS.sleep(10);
                        hasModuleBindSpring = false;
                        if (!applicationModel.isDestroyed()) {
                            for (ModuleModel module : applicationModel.getModuleModels()) {
                                if (module.isLifeCycleManagedExternally()) {
                                    hasModuleBindSpring = true;
                                    break;
                                }
                            }
                        }
                    } catch (InterruptedException e) {
                        logger.warn(LoggerCodeConstants.INTERNAL_INTERRUPTED, "", "", e.getMessage(), e);
                        Thread.currentThread().interrupt();
                    }
                }
                if (!applicationModel.isDestroyed()) {
                    long usage = System.currentTimeMillis() - start;
                    logger.info("Dubbo wait for application(" + applicationModel.getDesc()
                            + ") managed by Spring to be shutdown failed, " + "time usage: " + usage + "ms");
                }
            }
        }
        if (!applicationModel.isDestroyed()) {
            logger.info("Dubbo shutdown hooks execute now. " + applicationModel.getDesc());
            applicationModel.destroy();
        }
    }
```

三个阶段的关键点：

1. **`readonly()` → `GracefulShutdown`**：先让 Protocol 暴露的 Server 进入只读状态、拒绝新请求，给在途请求留出完成窗口。
2. **等 Spring 接管**：模块若由 Spring 容器管理生命周期，Dubbo 不抢先销毁，而是轮询等待 `ContextClosedEvent` 触发的关闭流程，最多等到 timeout。这样 Bean 销毁顺序仍由 Spring 主导，避免「Dubbo 先关了、业务 Bean 还在发请求」。
3. **`applicationModel.destroy()`**：最终销毁注册中心、协议、代理等资源。

### Spring-Side Collaboration

两条监听器在 Spring 关闭时反向驱动 Dubbo：

- `DubboBootstrapApplicationListener.onContextClosedEvent`：收到 `ContextClosedEvent` 时调用 `deployer.stop()`。
- `DubboDeployApplicationListener.onContextClosedEvent`：未设置 `KEEP_RUNNING_ON_SPRING_CLOSED` 时调用 `moduleModel.destroy()`。

### Business Custom Shutdown Actions

从 `@since 2.7.5` 起（`dubbo-common/.../common/lang/ShutdownHookCallback.java`），可以通过 `ShutdownHookCallback`（配合 `ShutdownHookCallbacks`）注册业务自己的停机回调，执行点在 `DefaultApplicationDeployer.postDestroy → executeShutdownCallbacks`。需要「停机时刷缓存、发通知」之类的动作，这是官方扩展点。

### GracefulShutdown: Cleanup of In-Flight Requests

钩子链路的第 1 步 `readonly()` 最终落到 Protocol 层的 `GracefulShutdown`。以 dubbo 协议为例：Server 先摘除注册（从注册中心注销或置只读地址），再停止接受新连接，然后等待「在途请求数归零」或超时。整个窗口的时长上限就是 `dubbo.service.shutdown.wait`。

配合 QoS 的 `offline` 命令可以做得更精细：发布前先 telnet 22222 执行 `offline`（从注册中心摘除该实例），等待流量自然排空后再 `kill`，此时优雅停机几乎不再有在途请求需要等待。这是滚动发布的标准姿势：

```text
1. qos offline —— 注册中心摘流（路由/订阅方感知，新请求不再进来）
2. 等待在途请求完成（观察 metrics）
3. kill（触发 DubboShutdownHook → readonly → 等 Spring → destroy）
```

### Common Misoperations Related to Shutdown

- **手动注册 DubboShutdownHook 与 Spring Boot 冲突**：Spring Boot 自身已管理关闭流程，重复注册 hook 会造成双重销毁；3.x 中 Dubbo 与 Spring 的生命周期靠 `isLifeCycleManagedExternally()` 与两条 `ContextClosedEvent` 监听器对齐，用户代码里再手动 `DubboShutdownHook.getDubboShutdownHook().register()` 属于画蛇添足。
- **`KEEP_RUNNING_ON_SPRING_CLOSED`**：设置后 Spring 关闭时 Dubbo 模块不随之 destroy（`DubboDeployApplicationListener.onContextClosedEvent`  的判断条件），用于「容器关闭但进程仍需存活」的特殊场景，常规部署不要开。

## ApplicationDeployer Destroy Order

`DubboShutdownHook.doDestroy` 只负责「置只读 + 等 Spring + 调 `applicationModel.destroy()`」，真正把资源一个个拆掉的是 `DefaultApplicationDeployer` 的 `preDestroy()` / `postDestroy()`（`dubbo-config-api/.../deploy/DefaultApplicationDeployer.java`）。两者由 `ApplicationModel.destroy()` 串联：先 `preDestroy`，再销毁各模块，最后 `postDestroy`。

`preDestroy()`按「先摘流、后清理」的顺序做：

```java
public void preDestroy() {
    // ...
        onStopping();

        offline();

        unregisterServiceInstance();

        unexportMetricsService();

        unRegisterShutdownHook();
            // ...
        }
```

`postDestroy()`在模块都停了之后执行，顺序是关键：

```java
public void postDestroy() {
    // ...
            destroyRegistries();
            destroyMetadataReports();

            executeShutdownCallbacks();
                // ...
            destroyExecutorRepository();
                // ...
        }
```

`destroyExecutorRepository()`是**整条销毁链的最后一步**：

```java
private void destroyExecutorRepository() {
    // shutdown export/refer executor
    executorRepository.shutdownServiceExportExecutor();
    executorRepository.shutdownServiceReferExecutor();
    ExecutorRepository.getInstance(applicationModel).destroyAll();
}
```

顺序的设计意图：**业务线程池（executor repository）必须留到最后才关**。前面 `offline()` 已经从注册中心摘流、等待在途请求在 `dubbo.service.shutdown.wait` 窗口内排空；这一步之前只切断「被发现 / 被订阅」，并不杀掉正在处理的连接与业务线程。等到注册中心、元数据都清理完，最后才 `destroyAll()` 业务线程池，保证在途请求在服务端还有线程可跑完，不会在 `readonly` 窗口里被「线程池先没」而丢失。export / refer 专用的 executor 也在此时一并关闭。

> [!NOTE]
> 若 `KEEP_RUNNING_ON_SPRING_CLOSED` 打开，Spring 关闭时模块不 destroy，`postDestroy` 不会被触发，线程池与注册中心保持存活——这是「容器停了但进程要继续服务」的特殊场景，常规滚动发布不要开（见 Graceful Shutdown 的 Misoperations）。

## Delayed Exposure and Startup Warmup

### The Default Value of delay Is null

打假：很多资料写「`delay` 默认 `-1`，表示不延迟」，还说字段上有 `@Parameter` 注解。两处都不对——`AbstractServiceConfig` 里的声明只有一段 Javadoc 加一个裸字段（`AbstractServiceConfig.java`）：

```java
 * The time delay to register the service (in milliseconds).
 */
protected Integer delay;
```

判定逻辑在 `ServiceConfigBase.shouldDelay()`（`ServiceConfigBase.java`）：只在 `delay != null && delay > 0` 时返回 true——所以**默认行为是完全不延迟，`-1` 并非默认值**。`-1` 只在手动注册场景有一个特殊分支（`ServiceConfig.java`）。

延迟暴露的典型用途：应用启动时有大量初始化任务（缓存预热、连接池建立），此时注册中心里服务已可见但实例还没准备好接流量。给 `delay=15000` 可以让 Provider 晚 15 秒再向注册中心注册。但注意：延迟暴露**不等于**延迟接流量后就有保护——真正防「冷实例被打爆」的是下面的预热权重。

### Complete Warmup Chain

预热权重生效需要三个条件同时成立：

1. Provider URL 带有 `timestamp` 参数（默认自动带上），Consumer 用 `now - timestamp` 算 uptime（`AbstractLoadBalance.java`）。
2. `uptime > 0 && uptime < warmup`——uptime 为 0 或已过预热期都不插值。
3. `weight > 0`——weight 配成负数或 0 时另有处理逻辑，预热不介入。

拿 `weight=100`、`warmup=600000` 算几个采样点：

| uptime | 计算过程 | 实际权重 |
|---|---|---|
| 6 秒（6000ms） | 6000 / (600000/100) = 1 | 1 |
| 3 分钟（180000ms） | 180000 / 6000 = 30 | 30 |
| 6 分钟（360000ms） | 360000 / 6000 = 60 | 60 |
| 10 分钟之后 | — | 100（满权重） |

### Warmup Weight Formula

服务启动预热通过负载均衡权重插值实现：`DEFAULT_WARMUP = 10 * 60 * 1000`，即 **600000ms / 10 分钟**（`dubbo-cluster/.../cluster/Constants.java`）。

```java
static int calculateWarmupWeight(int uptime, int warmup, int weight) {
    int ww = (int) (uptime / ((float) warmup / weight));
    return ww < 1 ? 1 : (Math.min(ww, weight));
}
```

这是一个**线性插值**公式：`uptime / warmup` 是启动进度（0 到 1），乘以目标 `weight` 即当前应有权重。刚启动时 `ww` 小于 1 会被压到 **1**——新实例至少分到一点流量用于验证健康，但不会被打爆；随 uptime 增长权重线性抬升，到 warmup（默认 10 分钟）恢复满权重。生效条件在 `getWeight` 中：`uptime > 0 && uptime < warmup`（`AbstractLoadBalance.java`），uptime 由 Provider URL 的 timestamp 参数推算。

> [!TIP]
> 容器化场景（K8s HPA、频繁滚动发布）建议显式调小 `warmup`（如 `warmup=60000`），否则每次发布后的 10 分钟里新实例都在低权重运行，流量会被旧实例硬扛。

## Mock (Service Degradation)

### Configuration Entry and Semantics

Mock 的配置 key 就是 `"mock"`（`dubbo-rpc-api/.../rpc/Constants.java`），注解侧 `@DubboReference` 与 `@DubboService` 都有 `String mock() default ""`（`DubboReference.java`、`DubboService.java`）。前缀常量：`RETURN_PREFIX="return "`、`THROW_PREFIX="throw"`、`FAIL_PREFIX="fail:"`、`FORCE_PREFIX="force:"`（`Constants.java`）。

语义判定发生在 `MockClusterInvoker.invoke`——**先于真实调用**：

```java
public Result invoke(Invocation invocation) throws RpcException {
    Result result;

    String value = getUrl().getMethodParameter(
                    RpcUtils.getMethodName(invocation), MOCK_KEY, Boolean.FALSE.toString())
            .trim();
    if (ConfigUtils.isEmpty(value)) {
        // no mock
        result = this.invoker.invoke(invocation);
    } else if (value.startsWith(FORCE_KEY)) {
        if (logger.isWarnEnabled()) {
            logger.warn(
                    CLUSTER_FAILED_MOCK_REQUEST,
                    "force mock",
                    "",
                    "force-mock: " + RpcUtils.getMethodName(invocation) + " force-mock enabled , url : "
                            + getUrl());
        }
        // force:direct mock
        result = doMockInvoke(invocation, null);
    } else {
        // fail-mock
        try {
            result = this.invoker.invoke(invocation);

            // fix:#4585
            if (result.getException() != null && result.getException() instanceof RpcException) {
                RpcException rpcException = (RpcException) result.getException();
                if (rpcException.isBiz()) {
                    throw rpcException;
                } else {
                    result = doMockInvoke(invocation, rpcException);
                }
            }

        } catch (RpcException e) {
            if (e.isBiz()) {
                throw e;
            }

            if (logger.isWarnEnabled()) {
                logger.warn(
                        CLUSTER_FAILED_MOCK_REQUEST,
                        "failed to mock invoke",
                        "",
                        "fail-mock: " + RpcUtils.getMethodName(invocation) + " fail-mock enabled , url : "
                                + getUrl(),
                        e);
            }
            result = doMockInvoke(invocation, e);
        }
    }
    return result;
}
```

即两种模式：`force:` 是**无条件 mock**（熔断演练、彻底屏蔽），`fail:`（不带前缀的 `mock=` 等价 fail 语义）是**失败降级**，且只针对非业务异常。

### mock Value Parsing

真正产出降级结果的是 `MockInvoker.invoke`：

- `return xxx` → 直接返回常量值（`return null` / `return empty` / JSON 值）。
- `throw xxx` → 实例化并抛出指定异常类（如 `java.lang.RuntimeException`）。
- 其他 → 视为**自定义实现类**（如 `mock=com.xxx.MockImpl`，需要实现与接口同参的方法）。

解析前 `normalizeMock` 会先剥离 `fail:`/`force:` 前缀，并把反引号 `` ` `` 替换为双引号——所以 `fail:throw` 里的异常参数想带字符串字面量时要用反引号。

### Comparison of Four Usage Patterns

| 写法 | 触发时机 | 效果 |
|---|---|---|
| `mock = force:return null` | 每次调用直接 mock，不发请求 | 返回 null，用于屏蔽下游 |
| `mock = fail:return null` | 非业务 RpcException 后 | 返回 null 兜底 |
| `mock = fail:throw java.lang.RuntimeException` | 非业务 RpcException 后 | 抛指定异常，让上层感知失败 |
| `mock = com.xxx.MockImpl` | 非业务 RpcException 后 | 执行自定义降级逻辑（复杂降级） |

### The Entire Trigger Chain of Mock

把 `mock=` 放到调用链里看，它其实横跨三层：

```text
Consumer 侧 Cluster 层
  └─ MockClusterInvoker            ← 语义判定（force/fail），见上文。
       └─ AbstractCluster$ClusterFilterInvoker（filter 链）
            └─ FailoverClusterInvoker 真实调用失败
                 └─ 失败路径回到 MockClusterInvoker 的 catch → MockInvoker.invoke 
                      ├─ return null / return empty / return JSON → 常量结果
                      ├─ throw com.xxx.XxxException               → 抛异常实例
                      └─ com.xxx.MockImpl                          → 反射实例化自定义类并调用同名方法
```

`MockInvoker` 内部按 `normalizeMock` 清洗后的值分发到 `ReturnValueMockInvoker` / `ThrowExceptionMockInvoker` / 自定义类路径。自定义 MockImpl 的要求：与接口**同名 + Mock 后缀**（或 `mock=` 直接指定类名），并实现接口方法——`mock=true` 的便捷写法就等价于 `mock=接口全限定名 + "Mock"`。

方法级配置同样支持：`@DubboReference(methods = {@Method(name = "findUser", mock = "fail:return null")})`，方法级优先于接口级。

再补两种常被问到的写法：

```yaml
# 即要求工程里存在 org.apache.dubbo.demo.api.DemoServiceMock implements DemoService
# Requires the Project to Have org.apache.dubbo.demo.api.DemoServiceMock implements DemoService
mock: true

# 全局默认降级值：consumer 侧 cluster 配置 mock 默认行为
dubbo:
  consumer:
    check: false        # 启动时不校验 Provider 可用性，配合 mock 做启动容错
```

`mock=true` 与自定义 MockImpl 的区别只在于类名约定：前者按「接口名 + Mock」自动寻找实现类，后者在 `mock=` 里显式指定全限定类名，二者最终都落到 `MockInvoker` 的自定义类分支。

### Difference from MockInvokersSelector

`mock=` 配置之外还有一个**独立的路由实现** `MockInvokersSelector`（扩展名 `mock`，走 legacy Router 链，保留原名未改名）。它依据 invocation attachment `invocation.need.mock`（`INVOCATION_NEED_MOCK`，`dubbo-cluster/.../cluster/Constants.java`）在 mock invoker 与 normal invoker 之间选择（`MockInvokersSelector.java`）——即「把调用定向到 MockProtocol 暴露的 invoker」的机制，与「调用失败后返回假数据」的 `mock=` 配置是两套东西，不要混为一谈。

## QoS

3.3.6 仍内置 QoS（Quality of Service）运维端口，代码位于 `dubbo-plugin/dubbo-qos` 与 `dubbo-plugin/dubbo-qos-api`，通过 `QosProtocolWrapper` 以 Protocol wrapper `qos` 挂入。

本节只覆盖治理相关的几条命令。控制台本身怎么起、单端口怎么同时接 HTTP 与 Telnet、41 个命令怎么分组、匿名访问的等级模型怎么算，见 [Qos](/docs/CS/Framework/Dubbo/Qos.md)。

| 配置 | 默认值 | 源码 |
|---|---|---|
| `qos.enable` | **true（默认开启）** | `QosProtocolWrapper.java` |
| `qos.port` | **22222** | `QosConstants.java`、`QosProtocolWrapper.java` |
| `qos.check` | `false` | `QosProtocolWrapper.java` |
| `qos.accept.foreign.ip` | `false`（只接受本机连接） | `QosProtocolWrapper.java` |

常用命令（telnet 22222 后交互）：

- `ls`：列出可用命令与已注册服务。
- `online` / `offline`：临时上下线指定服务（配合发布窗口摘流量，不用重启进程）。
- `metrics_default`：导出当前指标快照。注意命令名是 `metrics_default`（扩展名即 `@Cmd.name`），不是 `metrics`；Prometheus 接入走的是 Metrics 自己的端点，见 [Metrics](/docs/CS/Framework/Dubbo/Metrics.md)。
- `version` / `help`：版本与帮助。

一个典型会话：

```text
$ telnet 127.0.0.1 22222
dubbo>ls
As Provider side:
- org.apache.dubbo.demo.DemoService:1.0.0:dubbo

dubbo>offline org.apache.dubbo.demo.DemoService
OK

dubbo>online org.apache.dubbo.demo.DemoService
OK
```

`online`/`offline` 改变的是 Provider 在本进程内的暴露状态与注册中心里的地址可见性，进程不退出、JVM 不重启，是发布窗口手工摘流的最快手段。`metrics` 命令的输出默认是文本格式，配合 Prometheus exporter 模式（`dubbo.metrics.protocol=prometheus`）后可直接被 `prometheus.yml` 的 scrape 配置抓取。

### Interaction with Startup Sequence

`qos.check` 默认 `false`：QoS Server 启动失败（如端口被占）不会阻断应用启动。若把 QoS 当作运维强依赖（发布脚本依赖 offline/online），建议设 `qos.check=true`，让端口冲突尽早暴露。

> [!WARNING]
> `qos.accept.foreign.ip=false` 是默认的安全防线（仅本机可连）。一旦把它打开且 22222 端口暴露到公网/办公网，任何人都能 `offline` 你的服务——务必配合网络隔离。

### QoS Command Inventory

上面只列了 `ls` / `online` / `offline` / `metrics` / `version` / `help`，实际 `dubbo-qos` 的 `command/impl` 包下注册了 50+ 命令类。按用途归类（命令名取 `@Cmd(name=...)`，实现类在 `dubbo-plugin/dubbo-qos/.../qos/command/impl/`，均逐文件核对）：

| 类别 | 命令（@Cmd name） | 实现类 |
| :--- | :--- | :--- |
| 摘流/上线 | `offline` / `online`、`offlineApp` / `onlineApp`、`offlineInterface` / `onlineInterface` | `Offline`/`Online`(+`App`/`Interface`)、`BaseOffline`/`BaseOnline` |
| 指标 | `metrics`（Prometheus 文本）、`metrics_default`（JSON） | `PrometheusMetricsReporterCmd` / `DefaultMetricsReporterCmd` |
| 健康检查 | `live`、`ready`、`startup` | `Live` / `Ready` / `Startup` |
| 列表/查询 | `ls`、`getAddress`、`getConfig`、`getOpenAPI`、`pwd`、`ps`、`select` | `Ls` / `GetAddress` / `GetConfig` / `GetOpenAPI` / `PwdTelnet` / `PortTelnet` / `SelectTelnet` |
| 调用/计数 | `invoke`、`count`、`cd` | `InvokeTelnet` / `CountTelnet` / `ChangeTelnet` |
| 日志 | `loggerInfo`、`switchLogLevel`、`switchLogger` | `LoggerInfo` / `SwitchLogLevel` / `SwitchLogger` |
| 序列化安全 | `serializeCheckStatus`、`serializeWarnedClasses` | `SerializeCheckStatus` / `SerializeWarnedClasses` |
| 性能剖析 | `enableSimpleProfiler` / `disableSimpleProfiler`、`enableDetailProfiler` / `disableDetailProfiler`、`setProfilerWarnPercent` | 对应 `*Profiler` 类 |
| 路由快照 | `enableRouterSnapshot` / `disableRouterSnapshot`、`getRouterSnapshot` / `getEnabledRouterSnapshot` / `getRecentRouterSnapshot` | 对应类 |
| 元数据/停机 | `publishMetadata`、`shutdown`、`gracefulShutdown`、`quit`、`help`、`version` | `PublishMetadata` / `ShutdownTelnet` / `GracefulShutdown` / `Quit` / `Help` / `Version` |

两个最常被误解的点：

- **`metrics` 与 `metrics_default` 是两个不同命令，输出格式不同**。`metrics`（`PrometheusMetricsReporterCmd`，`dubbo-metrics-prometheus` 提供）返回 Prometheus 文本；`metrics_default`（`DefaultMetricsReporterCmd`，`dubbo-qos` 自带）返回 JSON。Prometheus 抓取应走 `metrics`。
- **`offline`/`online` 有进程级（默认作用于所有服务）、`App` 级、`Interface` 级三档**。`offlineApp <appName>` 只摘某个应用，`offlineInterface <service>` 只摘某个接口，粒度比「整进程上下线」更细，适合灰度摘流。

## Built-in Rate Limiting and Concurrency Control

dubbo-rpc-api 的 `META-INF/dubbo/internal/org.apache.dubbo.rpc.Filter` 中与限流相关的真实扩展名：

```properties
# dubbo-rpc-api/src/main/resources/META-INF/dubbo/internal/org.apache.dubbo.rpc.Filter（节选）
accesslog=org.apache.dubbo.rpc.filter.AccessLogFilter
executelimit=org.apache.dubbo.rpc.filter.ExecuteLimitFilter
tps=org.apache.dubbo.rpc.filter.TpsLimitFilter
active-limit=org.apache.dubbo.rpc.filter.ActiveLimitFilter
```

> [!WARNING]
> 打假：并发控制 Filter 的扩展名是 **`executelimit`**，不是 `exec-limit`。引用扩展点时用错名字会直接 `IllegalStateException: No such extension`。

三个 Filter 的激活条件与语义：

| Filter | `@Activate` | key | 语义 |
|---|---|---|---|
| `ExecuteLimitFilter` | `group=PROVIDER, value=EXECUTES_KEY` | `executes`（`Constants.java`） | **按并发数限流**：Provider 侧同一时刻最多 N 个在途请求 |
| `TpsLimitFilter` | `group=PROVIDER, value=TPS_LIMIT_RATE_KEY` | `tps`（ 引用 `TPS_LIMIT_RATE_KEY`） | **按 TPS 限流**：固定窗口计数，超限抛 RpcException |
| `AccessLogFilter` | `group=PROVIDER` 恒激活 | `accesslog` | 未配置 `accesslog` 时 `invoke` 直接放行，配置后异步记访问日志 |

此外 `active-limit`（`ActiveLimitFilter`）作用于 Consumer 侧，控制单个客户端对同一方法的最大并发（`actives` 参数）。

### ExecuteLimitFilter Implementation Notes

`ExecuteLimitFilter` 的并发控制是一个按「方法级 URL 参数」划分的 `RpcStatus` 计数器：请求进入时 `beginCount`，若超过 `executes` 直接抛 `RpcException`；请求结束（无论成功失败）`endCount`。注意它是 **Provider 单实例维度**——三台机器各配 `executes=100`，集群总并发上限是 300 而不是 100，且没有任何跨实例协调。`ActiveLimitFilter` 同理是 Consumer 单实例维度。

### TpsLimitFilter Implementation Notes

`TpsLimitFilter` 用 `DefaultTPSLimiter` + `StatItem`（包 `org.apache.dubbo.rpc.filter.tps`）实现**固定窗口计数**——源码里**没有 `RateLimiter`，也没有 `TpsLimitUtil`** 这两个类（全仓库 `find` 均无命中）。另注意 `tps` 的分母是 `tps.interval`（**默认 60000 ms，不是 1 秒**），细节见下文。固定窗口的通病它都有——窗口边界处可能放过 2 倍突发流量。两个 Filter 都没有熔断（半开探测）、没有降级回调，因此「限流」而不「兜底」；且 TPS 限流是**返回携带异常的 Result** 而非同步抛出，也见下文。

> [!NOTE]
> 这些内置能力都很「朴素」：单机维度、无平滑、无分布式配额，生产上的限流/熔断通常改用 Sentinel 集成（`dubbo-sentinel-support`），见 [Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)。

## Collaboration Sequence of Each Mechanism

这些治理机制不是孤立开关，把它们放到一次「发布 → 运行 → 故障 → 下线」的生命周期里看：

```text
【启动】delay 控制注册时机 → 注册中心可见 → warmup 让权重从 1 线性爬升（默认 10 分钟）
【运行】QoS 22222 端口提供 online/offline/metrics 运维面
        ExecuteLimitFilter/TpsLimitFilter 做粗粒度闸门（可选）
【故障】下游异常 → RpcException（非业务）→ MockClusterInvoker 触发 fail-mock → MockInvoker 返回兜底值
【下线】qos offline 摘流 → kill → DubboShutdownHook：readonly → 等 Spring → destroy → ShutdownHookCallback
```

几个组合上的注意点：

- **delay 与 warmup 解决的是两个问题**：delay 管「什么时候对外可见」，warmup 管「可见后多久给满流量」。只配 delay 不配 warmup，实例一注册就是全量权重。
- **mock 与限流的先后**：Filter 链在 Cluster Invoker 之内，`TpsLimitFilter` 抛出的 `RpcException` 对 MockClusterInvoker 而言就是「非业务异常」——被限流的请求会**额外触发 fail-mock**。这意味着「限流 + mock」组合的降级路径是连通的，演练时要考虑到。
- **优雅停机与 QoS 互为补充**：offline 是「注册中心层面摘流」，优雅停机是「进程层面的善后」，顺序执行才能保证在途请求平滑归零。

## Default Value Summary

| 配置 | 默认值 | 源码位置 |
|---|---|---|
| `dubbo.service.shutdown.wait` | `10000` ms（`DEFAULT_SERVER_SHUTDOWN_TIMEOUT`） | `CommonConstants.java`、`ConfigurationUtils.java` |
| `delay` | `null`（不延迟，非 -1） | `AbstractServiceConfig.java`、`ServiceConfigBase.java` |
| `warmup` | `600000` ms（10 分钟） | `dubbo-cluster/.../cluster/Constants.java` |
| `weight` | `DEFAULT_WEIGHT = 5`（预热插值目标） | `AbstractLoadBalance.java` |
| `mock` | `""`（不启用） | `DubboReference.java`、`DubboService.java` |
| `qos.enable` | `true` | `QosProtocolWrapper.java` |
| `qos.port` | `22222` | `QosConstants.java` |
| `qos.check` | `false` | `QosProtocolWrapper.java` |
| `qos.accept.foreign.ip` | `false`（仅本机） | `QosProtocolWrapper.java` |
| `executes` / `tps` / `actives` | 未配置则不启用对应 Filter | `dubbo-rpc-api` Filter SPI |

## TpsLimitFilter Source Reality

`TpsLimitFilter`（`dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/TpsLimitFilter.java`）的真实实现是 `DefaultTPSLimiter` + `StatItem` 两个类（包 `org.apache.dubbo.rpc.filter.tps`），**不存在 `TpsLimitUtil`，也不存在 `RateLimiter`**（全仓库 `find` 均无命中）。算法是**固定窗口计数**：

```java
public boolean isAllowable() {
    long now = System.currentTimeMillis();
    if (now > lastResetTime.get() + interval) {
        token.set(rate);
        lastResetTime.set(now);
    }

    return token.decrementAndGet() >= 0;
}
```

字段（`StatItem.java`）：`name`、`AtomicLong lastResetTime`、`long interval`、`AtomicInteger token`、`int rate`；构造时 `token = new AtomicInteger(rate)`。

**它不是令牌桶**：没有 refill 速率、没有按时间比例补发，只有 `token.set(rate)` 的一次性重置——字段叫 `token` 只是命名惯性。单测 `StatItemTest.java`（`new StatItem("test", 5, 1000L)`，sleep 1100ms 后 `getToken()==4`）坐实「整桶重置」而非匀速补发。**它也不是滑动窗口**：只有 `lastResetTime` 一个时间戳，没有任何分片桶结构。

> [!WARNING]
> **`tps` 不等于「每秒 N 次」**。分母是 `tps.interval`，而 `DEFAULT_TPS_LIMIT_INTERVAL = 60 * 1000`（`dubbo-rpc-api/.../rpc/Constants.java`）。只写 `tps=100` 不写 `tps.interval`，真实含义是**每 60 秒 100 次 ≈ 1.67 QPS**，与直觉差 60 倍。要「每秒 100」必须显式配 `tps.interval=1000`。

### 限流维度与配置读取

```java
public boolean isAllowable(URL url, Invocation invocation) {
    boolean isMethodLevelTpsConfigured =
            url.hasMethodParameter(RpcUtils.getMethodName(invocation), TPS_LIMIT_RATE_KEY);
    String key = isMethodLevelTpsConfigured
            ? url.getServiceKey() + "#" + RpcUtils.getMethodName(invocation)
            : url.getServiceKey();
    int rate = url.getMethodParameter(RpcUtils.getMethodName(invocation), TPS_LIMIT_RATE_KEY, -1);
    long interval = url.getMethodParameter(
            RpcUtils.getMethodName(invocation), TPS_LIMIT_INTERVAL_KEY, DEFAULT_TPS_LIMIT_INTERVAL);

    if (rate > 0) {
        StatItem statItem = stats.get(key);
        if (statItem == null) {
            stats.putIfAbsent(key, new StatItem(key, rate, interval));
            statItem = stats.get(key);
        } else {
            // rate or interval has changed, rebuild
            if (statItem.getRate() != rate || statItem.getInterval() != interval) {
                stats.put(key, new StatItem(key, rate, interval));
                statItem = stats.get(key);
            }
        }
        return statItem.isAllowable();
    } else {
        StatItem statItem = stats.get(key);
        if (statItem != null) {
            stats.remove(key);
        }
    }

    return true;
}
```

- **维度 key 是 `url.getServiceKey()`，不是 full URL**：`getServiceKey()`（`URL.java`）→ `BaseServiceMetadata.buildServiceKey`（`BaseServiceMetadata.java`），格式 `group/interface:version`，**不含 host/port/参数**。同进程内指向同一服务的多个 URL 会**共用同一个计数器**。
- **方法级优先**：用 `hasMethodParameter` 判断，命中则 key 变 `serviceKey#method`，与服务级 `serviceKey` 是两个独立计数器，不互相污染。
- 配置常量：`TPS_LIMIT_RATE_KEY="tps"`（`Constants.java`）、`TPS_LIMIT_INTERVAL_KEY="tps.interval"`。
- **动态改 `tps` 会丢弃已有计数**： 检测到 rate 或 interval 变化直接 `new StatItem` 覆盖，窗口重新开始。
- 计数状态在 `DefaultTPSLimiter.stats`（`ConcurrentMap`），而 `DefaultTPSLimiter` 是 `TpsLimitFilter` 的实例字段（`TpsLimitFilter.java`）——单机单实例内存态，无分布式配额。

### 限流命中的失败形态

`TpsLimitFilter` **不 `throw`**，而是返回一个携带异常的 `AsyncRpcResult`（`TpsLimitFilter.java`），且用的是**无错误码的单参构造器** `RpcException(String)`（`RpcException.java`，`code` 默认 `0`）：

```java
public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {

    if (!tpsLimiter.isAllowable(invoker.getUrl(), invocation)) {
        return AsyncRpcResult.newDefaultAsyncResult(
                new RpcException(
                        "Failed to invoke service " + invoker.getInterface().getName() + "."
                                + RpcUtils.getMethodName(invocation) + " because exceed max service tps."),
                invocation);
    }

    return invoker.invoke(invocation);
}
```

> [!WARNING]
> **TPS 限流的异常 `isLimitExceed()` 是 `false`**。它 `code=0`，而 `RpcException.java` 判定的是 `code == LIMIT_EXCEEDED_EXCEPTION || cause instanceof LimitExceededException`。想按错误码区分「被限流」，`tps` 这条路走不通——只能靠 message 匹配。

另外 `StatItem.java` 的「窗口到期判断」与  的「重置赋值」**非原子**，并发下可重复重置；`token` 在  无下界保护，打满后会持续递减为负数直到下次重置。

### 激活条件与 SPI 注册

- `@Activate(group = CommonConstants.PROVIDER, value = TPS_LIMIT_RATE_KEY)`（`TpsLimitFilter.java`）。**注解上未声明 `order`**，取 `Activate` 默认 `0`（`Activate.java`）。
- SPI 注册名 **`tps`**，位置是 `META-INF/dubbo/internal/org.apache.dubbo.rpc.Filter`——**不是 `META-INF/dubbo/`**（该路径文件在整个仓库不存在）。
- **默认不启用，双重保险**：① `@Activate(value="tps")` 要求 URL 上出现 `tps` 参数才会被激活；② 即使进链，`rate <= 0` 时 `DefaultTPSLimiter.java` 走 else 分支，移除 `StatItem` 并 `return true`。

## TPS vs Executes: Two Different Rate Limiting Semantics

两者虽同为 PROVIDER 侧 `@Activate` 且都产出 `RpcException`，但**度量对象、计数方式、失败形态完全不同**：

| 维度 | `ExecuteLimitFilter` / `executes` | `TpsLimitFilter` / `tps` |
|---|---|---|
| 度量对象 | **在途并发数**（`RpcStatus.active`） | **时间窗内累计请求数**（`StatItem.token`） |
| 计数方向 | +1 / −1 配对（`RpcStatus.java`） | 单调递减，仅窗口到期重置（`StatItem.java`） |
| 时间维度 | 无（瞬时量） | 有，`interval` 默认 60000 ms（`Constants.java`） |
| 维度 key | `RpcStatus.getStatus(url, methodName)` | `serviceKey` 或 `serviceKey#method`（`DefaultTPSLimiter.java`） |
| 作用端 | PROVIDER（`ExecuteLimitFilter.java`） | PROVIDER（`TpsLimitFilter.java`） |
| 失败行为 | **同步 `throw`**（`ExecuteLimitFilter.java`） | **返回带异常的 Result**（`TpsLimitFilter.java`） |
| 错误码 | `LIMIT_EXCEEDED_EXCEPTION = 7`（`RpcException.java`） | **0 / UNKNOWN**（无参构造） |
| `isLimitExceed()` | `true` | **false** |
| 释放时机 | `onResponse`/`onError` 回调（`ExecuteLimitFilter.java`） | 无释放，只能等窗口到期 |
| 默认 | 未配 `executes` → `max = Integer.MAX_VALUE`（`RpcStatus.java`） | 未配 `tps` → `rate = -1` 放行（`DefaultTPSLimiter.java`） |

`ExecuteLimitFilter` 实现的是 `Filter.Listener`（`ExecuteLimitFilter.java`），靠 `onResponse`/`onError` 配对 `RpcStatus.beginCount`（`RpcStatus.java`， CAS 自旋判 `i + 1 > max`）；被限流拒绝的那次**不会 `endCount`**（否则会误减计数）。`TpsLimitFilter` 只实现 `Filter`（`TpsLimitFilter.java`），**没有任何回调**——这也是它只能做「单向计数 + 窗口重置」而不能做并发信号量的结构性原因。

一句话：**`executes` 管「同时在跑几个」，`tps` 管「这段时间里一共来了几个」**，二者不可互换，也不叠加成一套限流。

## Pitfall List

1. **优雅停机 key 记错不生效**：真实 key 是 `dubbo.service.shutdown.wait`（毫秒）；`shutdown.wait`、`dubbo.shutdown.wait` 均不存在；`...seconds` 结尾的旧 key 已 `@Deprecated` 且单位是秒——毫秒/秒混写会让等待时间差 1000 倍。
2. **`getServerShutdownTimeout` 的 1ms 短路**：停机已超时（如 JVM 已被 SIGKILL 倒计时）时返回 1ms，不要误以为 1 是什么特殊配置值。
3. **`delay` 默认是 `null` 不是 `-1`**：`shouldDelay()` 判 `delay != null && delay > 0`；`-1` 只在手动注册分支有含义（`ServiceConfig.java`）。
4. **预热权重公式是线性插值**：`ww = uptime / (warmup / weight)`，下限 1、上限 weight；误写成「启动即全量权重」会在线上打出雪崩。
5. **fail-mock 只降级非业务 RpcException**：业务代码主动抛的 RpcException 不会触发 mock，别指望 mock 吞掉业务异常。
6. **`force:` 与 `fail:` 的区别是「发不发请求」**：`force:` 直接返回 mock 值，连一次真实调用都没有——用它演练降级时注意它测不到下游。
7. **反引号语法**：`throw`/`return` 参数中的字符串字面量用反引号包裹（`normalizeMock` 会替换成双引号），直接写双引号反而会破坏解析。
8. **`MockInvokersSelector` ≠ `mock=` 配置**：前者是按 attachment `invocation.need.mock` 选 mock invoker 的路由，后者是失败降级配置，两套机制独立运作。
9. **QoS 默认开着且端口 22222**：容器/内网环境常被忽略；如果需要改 `qos.accept.foreign.ip=true`，必须确认端口做了网络隔离。
10. **限流扩展名是 `executelimit`**：写成 `exec-limit` 会找不到扩展。
11. **内置限流不建议上生产**：单机、无平滑、无分布式配额，生产限流熔断优先 Sentinel 等方案。
12. **被限流的请求也会触发 fail-mock**：`TpsLimitFilter` 抛出的 RpcException 会进入 MockClusterInvoker 的降级分支，「mock + 限流」不是互斥组合，压测时要分开验证。
13. **集群总量 ≠ 单机配额**：`executes`/`actives`/`tps` 全是单机语义，扩容会等比例放大集群上限，容量规划按实例数乘。
14. **优雅停机不是万能的**：`dubbo.service.shutdown.wait` 只控制「等在途请求/等 Spring」的上限，kill -9 会直接跳过整个钩子链路；编排系统给进程的 SIGTERM 宽限期必须大于该值。

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Router](/docs/CS/Framework/Dubbo/Router.md)
- [Filter](/docs/CS/Framework/Dubbo/Filter.md)
- [Start](/docs/CS/Framework/Dubbo/Start.md)
- [Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)
- [Auth](/docs/CS/Framework/Dubbo/Auth.md)

## References

1. [Dubbo QoS 官方文档](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/qos/overview/)
2. [Dubbo 配置项参考](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/config/properties/)
3. [Dubbo 服务降级（Mock）官方文档](https://cn.dubbo.apache.org/zh-cn/overview/core-features/traffic/mock/)

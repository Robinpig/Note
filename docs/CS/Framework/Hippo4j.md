# Hippo4j

## Introduction

Hippo4j 是面向 Java 服务的**线程池增强与治理组件**：它在 JUC `ThreadPoolExecutor` 之上增加插件钩子、运行时参数刷新、运行数据采集、告警与第三方框架适配，并提供可选的 Server 控制台。它解决的是「线程池看不见、改不动、告警不及时、上下文与关闭语义不完整」，而不是根据负载自动推导最优参数的弹性伸缩系统。

> 版本基线：Hippo4j v1.5.0，tag `1.5.0`，commit `73124de92e269940bdf44f4534b37a13a36ffd49`。截至 2026-11-26 核实，GitHub Release 与 Maven Central 的最新稳定版仍为 1.5.0；2.x 未形成稳定发布线。本文源码结论均以该 tag 为准。

三个容易与旧资料或产品宣传冲突的点：

1. **Hippo4j 不负责自动扩缩容。** 它把外部配置或控制台变更落到既有执行器；是否扩容、缩容仍由配置中心、审批流程或运维人员决定。
2. **`executeTimeOut` 是任务结束后的告警阈值，不是超时取消。** 代码不会 interrupt 正在运行的任务；永久阻塞的任务可能永远不会触发该告警。
3. **Server 长轮询只返回「哪些配置变了」。** 客户端随后再次 GET 拉取完整内容；Server 的缓存、订阅者与发现注册表都是单 JVM 状态，不是跨节点广播集群。

## Architecture

### Layered Architecture

Hippo4j 可以分成五层。业务线程池先被包装成 `DynamicThreadPoolExecutor`，再由配置监听或 Server 长轮询触发参数刷新；监控与告警是并行支路，不回写执行器参数。

```dot
digraph Hippo4jArchitecture {
  rankdir=TB;
  node [shape=box, style="rounded,filled", fillcolor="#eef3fb", fontname="Helvetica"];
  edge [color="#555", fontsize=10];

  subgraph cluster_business {
    label="业务与适配层";
    bean [label="Spring Bean / 第三方框架线程池"];
    adapter [label="DynamicThreadPoolAdapter\nThreadPoolAdapter"];
  }

  subgraph cluster_executor {
    label="执行器增强层";
    dynamic [label="DynamicThreadPoolExecutor"];
    extensible [label="ExtensibleThreadPoolExecutor"];
    juc [label="ThreadPoolExecutor"];
    plugins [label="Task / Execute / Rejected / Shutdown\nPlugin Hooks"];
  }

  subgraph cluster_refresh {
    label="配置分发层";
    config [label="配置模式\nNacos / Apollo / Consul / Etcd / ZK"];
    server [label="Server 模式\nHTTP Long Polling + MD5"];
    event [label="Refresh Event / Listener"];
  }

  subgraph cluster_observe {
    label="监控与告警";
    monitor [label="Runtime Snapshot\nCollector / Reporting"];
    alarm [label="Capacity / Activity / Reject / Timeout"];
  }

  bean -> adapter;
  adapter -> dynamic;
  dynamic -> extensible;
  extensible -> juc;
  extensible -> plugins;
  plugins -> alarm;
  config -> event;
  server -> event;
  event -> dynamic;
  dynamic -> monitor;
  monitor -> alarm;
}
```

主要模块的职责边界：

| 模块 | 职责 | 关键点 |
| :--- | :--- | :--- |
| `hippo4j-core` | 执行器包装、插件、Builder、全局池管理 | 所有增强最终仍落到 JUC 执行器 |
| `hippo4j-common` | 队列、拒绝策略、工具类、公共模型 | 可扩容队列与参数更新工具位于此处 |
| `hippo4j-spring-boot` | 注解处理、配置监听、Server 客户端、监控 | Spring 集成主入口 |
| `hippo4j-config-spring-boot-starter` | 配置中心监听与刷新事件 | 不依赖 Server 控制台 |
| `hippo4j-server` | 控制台、配置存储、长轮询、发现、消息 | 多节点状态一致性需要额外设计 |
| `hippo4j-adapter` | Dubbo、RabbitMQ、RocketMQ、Hystrix 等适配 | 只暴露框架可支持的公共参数 |
| `hippo4j-message` | 告警判定、频控与通知渠道 | 告警是观测动作，不是自动治理动作 |

### Executor Extension Model

继承关系是 `DynamicThreadPoolExecutor` → `ExtensibleThreadPoolExecutor` → `ThreadPoolExecutor`。`ExtensibleThreadPoolExecutor` 没有另起一套调度算法，而是在 JUC 的生命周期切面插入插件。

`hippo4j-core/src/main/java/cn/hippo4j/core/executor/ExtensibleThreadPoolExecutor.java` 的 `execute()` 会在提交前串联任务插件；任一插件返回 `null` 就放弃提交。

```java
@Override
public void execute(@NonNull Runnable runnable) {
    Collection<TaskAwarePlugin> taskAwarePluginList = threadPoolPluginManager.getTaskAwarePluginList();
    for (TaskAwarePlugin taskAwarePlugin : taskAwarePluginList) {
        runnable = taskAwarePlugin.beforeTaskExecute(runnable);
        if (Objects.isNull(runnable)) {
            return;
        }
    }
    super.execute(runnable);
}
```

插件按行为分为四类：

| 扩展点 | 触发位置 | 默认实现 |
| :--- | :--- | :--- |
| `TaskAwarePlugin` | `execute()` 提交前、`newTaskFor()` 创建 Future 前 | `TaskDecoratorPlugin` |
| `ExecuteAwarePlugin` | Worker 执行任务前后 | `TaskTimeoutNotifyAlarmPlugin` |
| `RejectedAwarePlugin` | 真正触发拒绝策略前 | `TaskRejectCountRecordPlugin`、`TaskRejectNotifyAlarmPlugin` |
| `ShutdownAwarePlugin` | `shutdown()` / `shutdownNow()` / 终止阶段 | `ThreadPoolExecutorShutdownPlugin` |

默认注册顺序由 `DefaultThreadPoolPluginRegistrar.doRegister()` 固定为任务装饰、超时告警、拒绝计数、拒绝告警、关闭处理。拒绝策略不是直接替换原生 handler，而是先包一层 `RejectedAwareHandlerWrapper`，保证动态替换策略后拒绝插件仍然有效。

```java
@Override
public void rejectedExecution(Runnable r, ThreadPoolExecutor executor) {
    Collection<RejectedAwarePlugin> rejectedAwarePluginList = registry.getRejectedAwarePluginList();
    rejectedAwarePluginList.forEach(aware -> aware.beforeRejectedExecution(r, executor));
    handler.rejectedExecution(r, executor);
}
```

`DynamicThreadPoolExecutor.destroy()` 则根据 `waitForTasksToCompleteOnShutdown` 选择 `shutdown()` 或 `shutdownNow()`，随后清空插件管理器。它实现 `DisposableBean`，因此能参与 Spring 容器关闭，但「优雅关闭」仍受 JUC 的停机语义与等待时间约束。

### Task Timeout Semantics

任务耗时记录由 `AbstractTaskTimerPlugin` 完成：`beforeExecute()` 在 Worker 线程的 `ThreadLocal` 写入开始时间，`afterExecute()` 才计算耗时并调用 `processTaskTime()`。

```java
@Override
public final void afterExecute(Runnable runnable, Throwable throwable) {
    try {
        Optional.ofNullable(startTimes.get())
                .map(startTime -> currentTime() - startTime)
                .ifPresent(this::processTaskTime);
    } finally {
        startTimes.remove();
    }
}
```

超时插件只在耗时严格大于阈值时异步发告警。

```java
@Override
protected void processTaskTime(long taskExecuteTime) {
    if (executeTimeOut <= 0 || taskExecuteTime <= executeTimeOut) {
        return;
    }
    threadPoolCheckAlarm.asyncSendExecuteTimeOutAlarm(threadPoolId, taskExecuteTime, executeTimeOut, threadPoolExecutor);
}
```

因此它不能替代 `Future.get(timeout)`、HTTP 超时、熔断或业务侧取消。对于死锁、无限循环和不响应中断的任务，Hippo4j 既不会及时告警，也不会恢复线程池。

## Dynamic Parameter Refresh

### Two Refresh Paths

配置模式与 Server 模式共享相同的最终落点，但事件来源不同。

```dot
digraph Hippo4jRefresh {
  rankdir=LR;
  node [shape=box, style="rounded,filled", fillcolor="#eef3fb"];
  edge [color="#555"];

  config [label="配置文件 / 配置中心", fillcolor="#fdeccb"];
  parser [label="ConfigParserHandler\nBootstrapConfigPropertiesBinder"];
  event [label="Hippo4jConfigDynamicRefreshEvent"];
  listener [label="DynamicThreadPoolRefreshListener"];

  console [label="Server 控制台", fillcolor="#e7f4e4"];
  polling [label="ClientWorker\nMD5 Long Polling"];
  cache [label="CacheData\nListener"];
  serverRefresh [label="ServerThreadPoolDynamicRefresh"];

  executor [label="DynamicThreadPoolExecutor", fillcolor="#f3e4f7"];

  config -> parser -> event -> listener -> executor;
  console -> polling -> cache -> serverRefresh -> executor;
}
```

运行时真正修改的是 core/max、keepAlive、核心线程超时、拒绝策略、执行超时阈值，以及**当前队列为可扩容队列时**的容量。队列类型本身不会在运行时被替换。

### Pool Size Update

`ThreadPoolExecutorUtil.safeSetPoolSize()` 根据新旧 maximum 决定两个 setter 的调用顺序，避免 JUC 在 `corePoolSize > maximumPoolSize` 时抛异常。

```java
public static void safeSetPoolSize(ThreadPoolExecutor executor, int newCorePoolSize, int newMaximumPoolSize) {
    Assert.isTrue(newCorePoolSize <= newMaximumPoolSize, "newCorePoolSize must be smaller than newMaximumPoolSize");
    int originalMaximumPoolSize = executor.getMaximumPoolSize();
    if (newCorePoolSize > originalMaximumPoolSize) {
        executor.setMaximumPoolSize(newMaximumPoolSize);
        executor.setCorePoolSize(newCorePoolSize);
    } else {
        executor.setCorePoolSize(newCorePoolSize);
        executor.setMaximumPoolSize(newMaximumPoolSize);
    }
}
```

这里的 `safe` 只表示 setter 顺序安全：两次调用不是原子操作，没有同步，也没有失败回滚。并发修改同一执行器时仍可能观察到中间状态；缩小 core 也不会 interrupt 正在运行的任务。

### Queue Capacity Update

只有 `ResizableCapacityLinkedBlockingQueue` 支持原地改容量。它的 `capacity` 是普通 `int`，元素数由 `AtomicInteger` 维护。

```java
public void setCapacity(int capacity) {
    final int oldCapacity = this.capacity;
    this.capacity = capacity;
    final int size = count.get();
    if (capacity > size && size >= oldCapacity) {
        signalNotFull();
    }
}
```

需要特别理解三个边界：

- **缩容不丢任务。** 已有元素全部保留，新任务在容量恢复前继续等待生产者条件或被拒绝。
- **`remainingCapacity()` 可能为负。** 当 `size > capacity` 时直接返回 `capacity - count`，这是超容量状态，不是异常。
- **容量写入不是 volatile。** `offer()` 的快速路径与 `put()` 的循环都读取该字段，源码未为 `setCapacity()` 提供跨线程可见性保证；生产环境应避免高频并发改容量。

`ThreadPoolBuilder.dynamicPool()` 也不会自动选择可扩容队列。Builder 默认仍是 `LinkedBlockingQueue`，必须显式选择 `RESIZABLE_LINKED_BLOCKING_QUEUE` 才能在线调整容量。

### Startup Parameter Replacement

配置模式与 Server 模式在启动阶段都会通过反射替换执行器的 `workQueue`。配置模式的核心代码如下。

```java
private void threadPoolParamReplace(ThreadPoolExecutor executor, ExecutorProperties executorProperties) {
    BlockingQueue workQueue = BlockingQueueTypeEnum.createBlockingQueue(executorProperties.getBlockingQueue(), executorProperties.getQueueCapacity());
    ReflectUtil.setFieldValue(executor, "workQueue", workQueue);
    // fix https://github.com/opengoofy/hippo4j/issues/1063
    ThreadPoolExecutorUtil.safeSetPoolSize(executor, executorProperties.getCorePoolSize(), executorProperties.getMaximumPoolSize());
    executor.setKeepAliveTime(executorProperties.getKeepAliveTime(), TimeUnit.SECONDS);
    executor.allowCoreThreadTimeOut(executorProperties.getAllowCoreThreadTimeOut());
    executor.setRejectedExecutionHandler(RejectedPolicyTypeEnum.createPolicy(executorProperties.getRejectedHandler()));
    if (executor instanceof DynamicThreadPoolExecutor) {
        Optional.ofNullable(executorProperties.getExecuteTimeOut())
                .ifPresent(executeTimeOut -> ((DynamicThreadPoolExecutor) executor).setExecuteTimeOut(executeTimeOut));
    }
}
```

这是启动初始化路径，不是无损热替换：新队列为空，旧队列中的任务不会迁移。Spring 容器发布早期通常尚未接收业务流量，但自定义初始化逻辑若提前提交任务，就会遇到任务留在旧队列的风险。

### Config Mode

配置模式由 `@DynamicThreadPool` 与 `DynamicThreadPoolPostProcessor` 接管 Bean。后处理器识别动态执行器或可适配对象，读取注解，应用配置，注册到全局池管理，并启动配置监听。

各配置源最终都汇入 `AbstractConfigThreadPoolDynamicRefresh.dynamicRefresh()`：解析配置内容，叠加 Spring 环境中的增量变化，绑定为 `BootstrapConfigProperties`，再发布刷新事件。

```java
@Override
public void dynamicRefresh(String configContent, Map<String, Object> newValueChangeMap) {
    try {
        Map<Object, Object> configInfo = ConfigParserHandler.getInstance().parseConfig(configContent, bootstrapConfigProperties.getConfigFileType());
        if (CollectionUtil.isNotEmpty(newValueChangeMap)) {
            Optional.ofNullable(configInfo).ifPresent(each -> each.putAll(newValueChangeMap));
        }
        BootstrapConfigProperties binderCoreProperties = bootstrapConfigPropertiesBinderAdapt.bootstrapCorePropertiesBinder(configInfo, bootstrapConfigProperties);
        publishDynamicThreadPoolEvent(binderCoreProperties);
    } catch (Exception ex) {
        log.error("Hippo4j config mode dynamic refresh failed.", ex);
    }
}
```

不同数据源只负责「把变化喂给这个方法」：

| 数据源 | 监听方式 | 边界 |
| :--- | :--- | :--- |
| Nacos | `configService.addListener(...)` | 依赖 Nacos 客户端长连接 |
| Apollo | 配置变化监听 | 需要 Apollo 客户端环境 |
| Consul | Spring `EnvironmentChangeEvent` | 与 Spring Boot 环境刷新耦合 |
| ZooKeeper | 连接、重连与节点数据变化时加载 | 断线恢复后才重新拉取 |
| Etcd | Watch PUT 事件解析 JSON | 初始 GET 只检查 key，不直接应用初始值 |
| Properties / YAML | 本地配置解析与启动刷新 | 默认适合作为兜底配置 |

非法或未知配置并非全部显式失败：队列名称找不到时会尝试 SPI 自定义队列，最终回退到 `LinkedBlockingQueue(1024)`；拒绝策略名称找不到时会尝试 SPI，最终回退到 `AbortPolicy`。生产配置必须增加白名单与启动校验，不能把静默回退当作配置正确。

## Server Mode

### Startup Registration and Approval

Server 模式的 Bean 后处理器在启动时按 `threadPoolId + itemId + namespace` 查询配置：存在则覆盖当前执行器参数；不存在则把本地执行器的 core/max、队列、keepAlive、拒绝策略等注册到 Server。随后订阅该线程池的变化。

控制台写入区分角色。全局线程池配置的管理员路径直接更新 `config_info`；普通用户只保存修改申请。

```java
if (UserContext.getUserRole().equals("ROLE_ADMIN")) {
    ConfigAllInfo configAllInfo = BeanUtil.convert(reqDTO, ConfigAllInfo.class);
    Long executeTimeOut = Objects.equals(configAllInfo.getExecuteTimeOut(), 0L) ? null : configAllInfo.getExecuteTimeOut();
    configAllInfo.setExecuteTimeOut(executeTimeOut);
    configService.insertOrUpdate(identify, false, configAllInfo);
} else {
    ConfigModifySaveReqDTO modifySaveReqDTO = BeanUtil.convert(reqDTO, ConfigModifySaveReqDTO.class);
    modifySaveReqDTO.setCorePoolSize(reqDTO.getCoreSize());
    modifySaveReqDTO.setMaximumPoolSize(reqDTO.getMaxSize());
    modifySaveReqDTO.setModifyUser(UserContext.getUserName());
    modifySaveReqDTO.setModifyAll(false);
    modifySaveReqDTO.setType(ConfigModifyTypeConstants.THREAD_POOL_MANAGER);
    configModificationVerifyServiceChoose.choose(modifySaveReqDTO.getType()).saveConfigModifyApplication(modifySaveReqDTO);
}
```

实例级配置走 `ConfigController.publishConfig()`，管理员使用 `insertOrUpdate(identify, true, config)`。`identify` 非空时写入 `config_instance`，空且需要通知时会为缓存中的在线实例生成实例配置。全局配置与实例配置的读取优先级由 `findConfigRecentInfo()` 决定。

管理员全局更新传入的 `isChangeNotice=false`，因此不会在写入时主动发布本地变更事件。更关键的是，`Md5ConfigUtil.compareMd5()` 最终调用 `ConfigCacheService.isUpdateData()`；缓存已存在时只返回缓存 MD5，不会重新查询数据库。因此这条全局更新路径在同一 Server JVM 内可能不会唤醒既有长轮询，需要显式清理缓存、发布事件或重启 Server 才能保证发现。作为对照，实例级管理员发布与审批通过后的实例修改都使用 `insertOrUpdate(identify, true, config)`，会写入实例配置并发布事件；风险主要集中在 `ThreadPoolServiceImpl` 的管理员全局更新分支，不能把所有控制台写入口一概视为同一通知语义。

### Long Polling and MD5

客户端用一份字符串上报每个线程池的 `threadPoolId、itemId、tenantId、identify、md5`。请求头中的超时是 30 秒，HTTP 读取超时按 1.5 倍设置。

```java
Map<String, String> headers = new HashMap<>(2);
headers.put(LONG_PULLING_TIMEOUT, "" + timeout);
// Confirm the identity of the client, and can be modified separately when modifying the thread pool configuration.
headers.put(LONG_PULLING_CLIENT_IDENTIFICATION, identify);
// Told server do not hang me up if new initializing cacheData added in.
if (isInitializingCacheList) {
    headers.put(LONG_PULLING_TIMEOUT_NO_HANGUP, "true");
}
headers.put(CLIENT_VERSION, version);
try {
    long readTimeoutMs = timeout + Math.round(timeout >> 1);
    Result result = agent.httpPostByConfig(LISTENER_PATH, headers, params, readTimeoutMs);
    if (result != null && result.isSuccess()) {
        return parseUpdateDataIdResponse(result.getData().toString());
    }
} catch (Exception ex) {
    setHealthServer(false);
    log.error("Check update get changed dataId exception. error message: {}", ex.getMessage());
}
```

Server 默认先减去 500ms 防抖，再执行长轮询任务时又减一次，因此 30 秒请求头对应的默认实际挂起约 29 秒。无变化且客户端带版本时返回 304；有变化时返回 group key 列表，不返回完整配置。

```java
String str = req.getHeader(LONG_POLLING_HEADER);
String noHangUpFlag = req.getHeader(LONG_POLLING_NO_HANGUP_HEADER);
int delayTime = SwitchService.getSwitchInteger(SwitchService.FIXED_DELAY_TIME, 500);
long timeout = Math.max(10000, Long.parseLong(str) - delayTime);
if (isFixedPolling()) {
    timeout = Math.max(10000, getFixedPollingInterval());
} else {
    List<String> changedGroups = Md5ConfigUtil.compareMd5(req, clientMd5Map);
    if (!changedGroups.isEmpty()) {
        generateResponse(rsp, changedGroups);
        return;
    } else if (noHangUpFlag != null && noHangUpFlag.equalsIgnoreCase(TRUE_STR)) {
        log.info("New initializing cacheData added in.");
        return;
    }
}
String clientIdentify = RequestUtil.getClientIdentify(req);
final AsyncContext asyncContext = req.startAsync();
asyncContext.setTimeout(0L);
ConfigExecutor.executeLongPolling(new ClientLongPolling(asyncContext, clientMd5Map, clientIdentify, probeRequestSize,
        timeout - delayTime, Pair.of(req.getHeader(CLIENT_APP_NAME_HEADER), req.getHeader(CLIENT_VERSION))));
```

完整链路是：

1. 客户端提交 MD5 快照并进入 Servlet 异步挂起。
2. Server 先做一次 MD5 比对；已有变化立即返回。
3. 无变化时把订阅者放入 `allSubs`，等待本地 `LocalDataChangeEvent` 或超时。
4. 配置缓存 MD5 改变时，`ConfigCacheService.updateMd5()` 发布事件，`NotifyCenter` 唤醒匹配订阅者。
5. 客户端收到变化的 group key，再次 GET `/configs` 拉取完整内容。
6. `CacheData.setContent()` 重算 MD5，`checkListenerMd5()` 仅对发生变化的监听器异步执行回调。

```java
private void safeNotifyListener(String content, String md5, ManagerListenerWrapper managerListenerWrapper) {
    Listener listener = managerListenerWrapper.getListener();
    Runnable runnable = () -> {
        managerListenerWrapper.setLastCallMd5(md5);
        listener.receiveConfigInfo(content);
    };
    try {
        listener.getExecutor().execute(runnable);
    } catch (Exception ex) {
        log.error("Failed to execute listener. Message: {}", ex.getMessage());
    }
}
```

这里有两个集群边界：`ConfigCacheService.CLIENT_CONFIG_CACHE` 是静态 JVM 内 Map，`LongPollingService.allSubs` 与 `NotifyCenter` 也只存在于当前 Server 进程；`BaseInstanceRegistry.registry` 同样是进程内注册表。把 Server 部署成多副本时，配置写入若发生在 A，长轮询可能挂在 B，源码没有跨节点广播机制。生产方案需要统一入口、共享状态与节点间事件分发，不能仅靠负载均衡。

## Monitoring and Alarm

### Runtime Snapshot

`AbstractThreadPoolRuntime` 采集活跃线程、当前/峰值池大小、已完成任务、队列长度与剩余容量、拒绝次数、core/max、队列类型与容量，并计算 current load 和 peak load。

Server 模式默认每 5 秒采集一次，启动后延迟 10 秒，本地缓冲队列容量 4096。`ReportingEventExecutor` 用有界 `ArrayBlockingQueue` 做生产消费，`offer()` 失败时只打印「Buffer data starts stacking data...」，不会阻塞采集线程，也不会补偿丢失的数据。

监控数据是快照，不是精确事件流。高负载或 Server 不可用时，采样可能间隔变大、缓冲数据可能丢弃，适合观察趋势与定位问题，不适合作为计费、精确 SLA 或自动扩缩容的唯一依据。

### Alarm Rules

线程池告警由独立定时器检查，默认每 5 秒一轮。容量告警与活跃度告警都使用**严格大于**阈值。

```java
BlockingQueue blockingQueue = threadPoolExecutor.getQueue();
int queueSize = blockingQueue.size();
int capacity = queueSize + blockingQueue.remainingCapacity();
int divide = CalculateUtil.divide(queueSize, capacity);
boolean isSend = alarmConfig.getAlarm() && divide > alarmConfig.getCapacityAlarm();
if (isSend) {
    AlarmNotifyRequest alarmNotifyRequest = buildAlarmNotifyRequest(threadPoolExecutor);
    alarmNotifyRequest.setThreadPoolId(threadPoolId);
    hippo4jSendMessageService.sendAlarmMessage(NotifyTypeEnum.CAPACITY, alarmNotifyRequest);
}
```

活跃度告警同样比较 `activeCount / maximumPoolSize * 100`。比例计算先转 `double` 再强转 `int`，会截断小数：80.9% 得到 80，阈值 80 不会触发；阈值 79 才会触发。无界队列通过 `size + remainingCapacity` 恢复配置容量，可扩容队列缩容后容量可能小于当前队列长度。

### Alarm Suppression

告警频控按线程池与平台建立缓存，再按告警类型保存首次触发标记，使用 Caffeine `expireAfterWrite`。

```java
public boolean isSendAlarm(AlarmControlDTO alarmControl) {
    String threadPoolKey = alarmControl.buildPk();
    Cache<String, String> cache = threadPoolAlarmCache.get(threadPoolKey);
    if (cache == null) {
        return false;
    }
    String pkId = cache.getIfPresent(alarmControl.getTypeEnum().name());
    if (StringUtil.isBlank(pkId)) {
        ReentrantLock lock = threadPoolLock.get(threadPoolKey);
        lock.lock();
        try {
            pkId = cache.getIfPresent(alarmControl.getTypeEnum().name());
            if (StringUtil.isBlank(pkId)) {
                cache.put(alarmControl.getTypeEnum().name(), "-");
                return true;
            }
        } finally {
            lock.unlock();
        }
    }
    return false;
}
```

缓存创建时使用 `expireAfterWrite(interval, TimeUnit.MINUTES)`。因此抑制粒度是「线程池 + 平台 + 告警类型」，不是按实例、按指标值或按恢复状态；持续故障只会在每个写入周期后再次发送。

## Discovery

Server 模式使用独立发现模块管理客户端实例。客户端注册后每 30 秒续约；Server 默认租约 90 秒，每 60 秒扫描一次过期实例，移除时清理对应配置缓存。

| 参数 | 默认值 | 源码位置 |
| :--- | ---: | :--- |
| 心跳间隔 | 30 秒 | `DiscoveryClient.initScheduledTasks()` |
| 租约时长 | 90 秒 | `Lease.DEFAULT_DURATION_IN_SECS` |
| 过期扫描间隔 | 60 秒 | `Constants.EVICTION_INTERVAL_TIMER_IN_MS` |

`BaseInstanceRegistry` 的注册表是 `ConcurrentHashMap<String, Map<String, Lease<InstanceInfo>>>`，没有持久化或跨 Server 复制。某节点故障时，客户端会在续约收到 404 后重新注册；Server 重启则可能丢失本进程实例状态，需要客户端重新发现。发现模块不是高可用注册中心，单机测试语义不能直接外推到生产集群。

## Adapters and SPI

第三方框架适配分为两套抽象：

- `DynamicThreadPoolAdapter`：把 Spring、TTL、Zipkin 等包装对象 unwrap 成 `DynamicThreadPoolExecutor`，必要时替换其内部执行器。
- `ThreadPoolAdapter`：把 Dubbo、RabbitMQ、RocketMQ、Hystrix 等框架池映射为统一状态，并回写 core/max。

框架适配接口如下。

```java
public interface ThreadPoolAdapter {

    String mark();

    ThreadPoolAdapterState getThreadPoolState(String identify);

    default List<ThreadPoolAdapterState> getThreadPoolStates() {
        return null;
    }

    boolean updateThreadPool(ThreadPoolAdapterParameter threadPoolAdapterParameter);
}
```

`ThreadPoolAdapterParameter` 只有 `mark、threadPoolKey、corePoolSize、maximumPoolSize` 四个字段。队列、拒绝策略、keepAlive、超时与告警配置不能通过这个统一接口表达，是否可调取决于具体适配器。

`DynamicThreadPoolAdapterChoose` 内置 TTL Executor、TTL ExecutorService、Spring `ThreadPoolTaskExecutor` 与 Zipkin 适配，再通过 `DynamicThreadPoolAdapterSPI` 加载自定义实现。Spring 适配器在内部不是动态执行器时会创建一个新的 `DynamicThreadPoolExecutor`，然后反射替换 `threadPoolExecutor` 字段；它没有迁移旧队列任务，也没有显式关闭旧池。自定义包装器需要自己验证字段布局、初始化时机与旧池生命周期。

## Corrections

| 常见说法 | v1.5.0 源码实际 | 工程后果 |
| :--- | :--- | :--- |
| Hippo4j 会自动弹性扩缩容 | 参数由配置中心或控制台驱动 | 自动扩缩容需要外部策略与执行闭环 |
| `executeTimeOut` 会取消超时任务 | `afterExecute()` 后仅发送告警 | 阻塞任务不会自动恢复 |
| 动态线程池默认支持队列扩容 | Builder 默认 `LinkedBlockingQueue` | 必须显式选择可扩容队列 |
| 队列缩容会丢弃多余任务 | 只改容量，不驱逐已有任务 | 缩容后可能处于超容量状态 |
| 调整 core/max 是原子操作 | 两个 JUC setter 顺序调用 | 并发观察可能看到中间状态 |
| 长轮询会直接推送完整配置 | 只返回变化 group key，再 GET 内容 | 生效延迟包含两次 HTTP 往返 |
| Server 多节点会自动同步事件 | 缓存、订阅、发现表均为 JVM 内状态 | 多副本需要额外集群协调 |
| 管理员全局更新会被下一轮轮询自动发现 | 不发布事件，且缓存命中时不回查数据库 | 需要显式事件或缓存失效机制 |
| 告警阈值 80% 在达到 80% 时触发 | 比例截断且使用严格 `>` | 80% 不触发，80.9% 也不触发 |
| 监控缓冲保证数据不丢 | 有界队列 `offer()` 失败仅打印日志 | 高峰期采样与监控数据可能缺失 |

## Production Boundaries

| 风险点 | 原因 | 建议 |
| :--- | :--- | :--- |
| 热改参不是事务 | setter 非原子、无回滚 | 串行化配置写入，灰度发布并观察中间状态 |
| 队列缩容的并发语义 | `capacity` 非 volatile，缩容可导致负剩余容量 | 低峰调整，限制调整频率，监控队列超容量 |
| 启动替换旧队列 | 反射替换不迁移任务 | 确保替换发生在业务接流量前 |
| 超时告警滞后 | 只在任务结束后判定 | 业务侧使用真正超时、取消与熔断机制 |
| 配置静默回退 | 未知队列与拒绝策略会回退默认值 | 启动校验配置名，发布前做 schema 校验 |
| 单节点 Server 状态 | 缓存、订阅、注册表不跨 JVM | 多副本前实现共享状态或事件广播 |
| 审批或全局更新后不生效 | 全局写入不发布事件，缓存命中时不回查数据库 | 发布后显式刷新缓存并验证客户端拉取 |
| 适配器替换旧池 | 不迁移队列，不显式关闭旧执行器 | 自定义适配器补齐迁移、停机与资源释放 |
| 监控丢失 | 有界缓冲直接丢弃 | 关注缓冲拒绝日志，降低采样频率或扩容缓冲 |
| 告警风暴 | 按类型与时间窗口抑制 | 按实例与故障域补充外部告警去重 |

## Links

- [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)
- [Sentinel](/docs/CS/Framework/Sentinel/Sentinel.md)
- [Nacos](/docs/CS/Framework/nacos/Nacos.md)
- [Spring Cloud Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)
- [Dubbo ThreadPool](/docs/CS/Framework/Dubbo/ThreadPool.md)
- [ZooKeeper](/docs/CS/Framework/ZooKeeper/README.md)

## References

1. [Hippo4j v1.5.0 源码](https://github.com/opengoofy/hippo4j/tree/1.5.0)
2. [Hippo4j 官方文档](https://hippo4j.cn/docs/user_docs/intro)
3. [DynamicThreadPoolExecutor 源码](https://github.com/opengoofy/hippo4j/blob/1.5.0/hippo4j-core/src/main/java/cn/hippo4j/core/executor/DynamicThreadPoolExecutor.java)
4. [Server 长轮询源码](https://github.com/opengoofy/hippo4j/blob/1.5.0/hippo4j-server/hippo4j-config/src/main/java/cn/hippo4j/config/service/LongPollingService.java)
5. [可扩容阻塞队列源码](https://github.com/opengoofy/hippo4j/blob/1.5.0/hippo4j-common/src/main/java/cn/hippo4j/common/executor/support/ResizableCapacityLinkedBlockingQueue.java)

# Dubbo Registry: Service Discovery and Address Push

## Introduction

Dubbo 提供的是一种 Client-Based 的服务发现机制，依赖第三方注册中心组件来协调服务发现过程。3.3.6 主仓库内置的落地实现只有 Nacos 与 Zookeeper 两种，Consul / Etcd / Redis 等实现在 `org.apache.dubbo.extensions` 仓库里

服务发现包含提供者、消费者和注册中心三个参与角色，其中，Dubbo 提供者实例注册 URL 地址到注册中心，注册中心负责对数据进行聚合，Dubbo 消费者从注册中心读取地址列表并订阅变更，每当地址列表发生变化，注册中心将最新的列表通知到所有订阅的消费者实例

<div style="text-align: center;">

![应用级发现三角](./img/dubbo-discovery.svg)

</div>

<p style="text-align: center;">图 1. 应用级发现：三个参与者，两条通道：注册中心管「谁在哪」，元数据中心管「接口长什么样」。</p>

Dubbo 将注册中心抽象为以 `Registry` 为核心的注册中心组件，将这些组件引入到`Consumer`和`Provider`后，就可以执行注册中心的相关操作了，如注册服务、订阅服务变更事件和通知服务变更等

- 首先，Dubbo 注册中心以应用粒度聚合实例数据，消费者按消费需求精准订阅，避免了大多数开源框架如 Istio、Spring Cloud 等全量订阅带来的性能瓶颈。
- 其次，Dubbo SDK 在实现上对消费端地址列表处理过程做了大量优化，地址通知增加了异步、缓存、bitmap 等多种解析优化，避免了地址更新常出现的消费端进程资源波动。
- 最后，在功能丰富度和易用性上，服务发现除了同步 ip、port 等端点基本信息到消费者外，Dubbo 还将服务端的 RPC/HTTP 服务及其配置的元数据信息同步到消费端，这让消费者、提供者两端的更细粒度的协作成为可能，Dubbo 基于此机制提供了很多差异化的治理能力

Dubbo 3.3.6 **主仓库对接外部注册中心产品的实现只有 Nacos 与 ZooKeeper 两种**（`dubbo-registry-nacos` / `dubbo-registry-zookeeper`）；另外还有 `multicast`（组播发现，无中心节点）与 `multiple`（多注册中心聚合器）两个特殊模块。网上常见的「Redis / Consul / Etcd 也是内置实现」停留在 2.x——3.x 已把它们迁出到独立的 `org.apache.dubbo.extensions` 仓库。两个最容易记错的点：

- **应用级发现注册的是「应用名」，不是接口 URL**。接口 → 应用名的映射写进 `/dubbo/mapping/<interface>`，接口定义元数据写进元数据中心；消费者要先按接口查到应用名，再拉该应用的实例列表，最后用元数据还原出 Invoker（见上图）。
- **同一份数据分两处存**：实例列表在注册中心（`/services`），接口元数据在元数据中心（`MetadataReport`），二者默认用同一个 Nacos/ZK 但不保证——这也是 3.x 比 2.x 多出 `Metadata` 专篇的原因（见 [Metadata](/docs/CS/Framework/Dubbo/Metadata.md)）。

同时也支持 Kubernetes、Mesh 体系的服务发现（能力边界见 [Mesh](/docs/CS/Framework/Dubbo/Mesh.md)）。Dubbo 还支持在一个应用中指定多个注册中心，并将服务根据注册中心分组，这样做使得服务分组管理或服务迁移变得更容易。

对于部分注册中心类型（如 Zookeeper、Nacos 等），Dubbo 会默认同时将其用作元数据中心和配置中心（建议保持默认开启状态）

> [!WARNING]
> **版本基线：本文混杂了多个 Dubbo 时代的实现，务必对照阅读。** 核实基准为 Apache Dubbo **3.3.6**（`apache/dubbo` tag `dubbo-3.3.6`）。该版本主仓库的 `dubbo-registry/` **只有 5 个模块**：`dubbo-registry-api`、`dubbo-registry-multicast`、`dubbo-registry-multiple`、`dubbo-registry-nacos`、`dubbo-registry-zookeeper`。因此：
>
> - **主仓库只有 Nacos 与 ZooKeeper 两个注册中心实现**，服务发现主线只需看这两节。
> - **Redis / Consul / Eureka / Etcd 均不在主仓库**，它们属于 `org.apache.dubbo.extensions` 生态仓库，需显式引入依赖。下文 `RedisRegistry` 一节保留的是 **2.6.x 时代**的实现原文，仅作历史参考。
> - `Registry` / `AbstractRegistry` / `FailbackRegistry` / `RegistryDirectory` 几节的核心机制仍成立，但字段、线程池与工厂类已有演进，各节提示块标注了具体差异。

Dubbo 中注册中心模块的核心组件包含`Registry`、`RegistryFactory`、`Directory`和`NotifyListener`组件。

- `Registry`：是对注册中心的抽象，一个`Registry`就代表一个注册中心。
- `RegistryFactory`：注册中心工厂，用于在初始化时创建`Registry`。
- `Directory`：服务目录，用于刷新和保存可用于远程调用的`Invoker`，严格来说，服务目录是一个公用组件，它既可以划分到注册中心，也可以划分到下文中服务容错的模块里，因为这两个功能模块里都用到了`Directory`(服务目录)。
- `NotifyListener`：定义了通知(`notify()`)接口，此接口的实现类用于接收服务变更的通知。

`RegistryDirectory`同时实现了`Directory`和`NotifyListener`，它既实现了刷新和保存可用于远程调用的`Invoker`的功能，也实现了接收服务变更通知的功能。

应用级服务发现给 Dubbo 带来以下优势：
1. 与业界主流微服务模型对齐，比如 SpringCloud、Kubernetes Native Service等。
2. 提升性能与可伸缩性。注册中心数据的重新组织（减少），能最大幅度的减轻注册中心的存储、推送压力，进而减少 Dubbo Consumer 侧的地址计算压力；集群规模也开始变得可预测、可评估（与 RPC 接口数量无关，只与实例部署规模相关）。

Spring Cloud 通过注册中心只同步了应用与实例地址，消费方可以基于实例地址与服务提供方建立连接，但是消费方对于如何发起 http 调用（SpringCloud 基于 rest 通信）一无所知，比如对方有哪些 http endpoint，需要传入哪些参数等。

RPC 服务这部分信息目前都是通过线下约定或离线的管理系统来协商的。这种架构的优缺点总结如下。 优势：部署结构清晰、地址推送量小； 缺点：地址订阅需要指定应用名， provider 应用变更（拆分）需消费端感知；RPC 调用无法全自动同步

Dubbo 通过注册中心同时同步了实例地址和 RPC 方法，因此其能实现 RPC 过程的自动同步，面向 RPC 编程、面向 RPC 治理，对后端应用的拆分消费端无感知，其缺点则是地址推送数量变大，和 RPC 方法成正比

Dubbo 与 SpringCloud、Kubernetes 等不同产品在微服务的抽象定义上还是存在很大不同的。SpringCloud 和 Kubernetes 在微服务的模型抽象上还是比较接近的，两者基本都只关心实例地址的同步，如果我们去关心其他的一些服务框架产品，会发现它们绝大多数也是这么设计的；

> 即 REST 成熟度模型中的 L3 级别。

对比起来 Dubbo 则相对是比较特殊的存在，更多的是从 RPC 服务的粒度去设计的。

> 对应 REST 成熟度模型中的 L4 级别

### Registry Hierarchy

<div style="text-align: center;">

![Registry 家族](./img/dubbo-registry-hierarchy.svg)

</div>

<p style="text-align: center;">图 2. Registry 家族：接口、抽象、实现与工厂：落地实现只关心怎么和注册中心说话，缓存与重试都在抽象层。</p>

## Registry

```java
public interface Node {
// ...
    URL getUrl();
    // ...
    boolean isAvailable();
    // ...
    void destroy();
}
```

```java
public interface RegistryService {
// ...
void register(URL url);
// ...
void unregister(URL url);
// ...
void subscribe(URL url, NotifyListener listener);
// ...
void unsubscribe(URL url, NotifyListener listener);
// ...
List<URL> lookup(URL url);
// ...
}
```

```java
public interface Registry extends Node, RegistryService {
// ...
    default void reExportRegister(URL url) {
        register(url);
    }

    default void reExportUnregister(URL url) {
        unregister(url);
    }
}
```

/dubbo/service 目录下会创建四类子目录

服务暴露时 服务端订阅configurators 消费端订阅providers routers 和 configurators

这是 Dubbo 3.x 推崇的一个应用级注册新特性，在不改变任何 Dubbo 配置的情况下，可以兼容一个应用从 2.x 版本平滑升级到 3.x 版本，
这个新特性主要是为了将来能支持十万甚至百万 的集群实例地址发现，并且可以与不同的微服务体系实现地址发现互联互通。 
但这里有个小问题了，控制提供方应用到底应该接口级注册，还是应用级注册，还是两个都注册呢？ 
你可以通过在提供方设置 `dubbo.application.register-mode` 属性来自由控制，设置的值有 3 种：
- interface：只接口级注册。 
- instance：只应用级注册。 
- all：接口级注册、应用级注册都会存在，同时也是默认值。

### AbstractRegistry

 when register/unregister, add/remove url from `Set<URL> registered`

```java
protected AbstractRegistry(URL url) {
    setUrl(url);
    registryManager = url.getOrDefaultApplicationModel().getBeanFactory().getBean(RegistryManager.class);
    localCacheEnabled = url.getParameter(REGISTRY_LOCAL_FILE_CACHE_ENABLED, true);
    registryCacheExecutor = url.getOrDefaultFrameworkModel()
            .getBeanFactory()
            .getBean(FrameworkExecutorRepository.class)
            .getSharedScheduledExecutor();
    if (localCacheEnabled) {
        // Start file save timer
        syncSaveFile = url.getParameter(REGISTRY_FILESAVE_SYNC_KEY, false);

        String defaultFilename = SystemPropertyConfigUtils.getSystemProperty(USER_HOME) + DUBBO_REGISTRY
                + url.getApplication() + "-" + url.getAddress().replaceAll(":", "-") + CACHE;

        String filename = url.getParameter(FILE_KEY, defaultFilename);
        File file = null;

        if (ConfigUtils.isNotEmpty(filename)) {
            file = new File(filename);
            if (!file.exists()
                    && file.getParentFile() != null
                    && !file.getParentFile().exists()) {
                if (!file.getParentFile().mkdirs()) {

                    IllegalArgumentException illegalArgumentException =
                            new IllegalArgumentException("Invalid registry cache file " + file
                                    + ", cause: Failed to create directory " + file.getParentFile() + "!");

                    if (logger != null) {
                        // 1-9 failed to read / save registry cache file.

                        logger.error(
                                REGISTRY_FAILED_READ_WRITE_CACHE_FILE,
                                "cache directory inaccessible",
                                "Try adjusting permission of the directory.",
                                "failed to create directory",
                                illegalArgumentException);
                    }

                    throw illegalArgumentException;
                }
            }
        }

        this.file = file;

        // When starting the subscription center,
        // we need to read the local cache file for future Registry fault tolerance processing.
        loadProperties();
        notify(url.getBackupUrls());
    }
}
```

#### notify

```java
protected void notify(URL url, NotifyListener listener, List<URL> urls) {
    if (url == null) {
        throw new IllegalArgumentException("notify url == null");
    }
    if (listener == null) {
        throw new IllegalArgumentException("notify listener == null");
    }
    if ((CollectionUtils.isEmpty(urls)) && !ANY_VALUE.equals(url.getServiceInterface())) {
        // 1-4 Empty address.
        logger.warn(REGISTRY_EMPTY_ADDRESS, "", "", "Ignore empty notify urls for subscribe url " + url);
        return;
    }
    if (logger.isInfoEnabled()) {
        logger.info("[INSTANCE_REGISTER] Notify urls for subscribe url " + url + ", url size: " + urls.size());
    }
    // keep every provider's category.
    Map<String, List<URL>> result = new HashMap<>();
    for (URL u : urls) {
        if (UrlUtils.isMatch(url, u)) {
            String category = u.getCategory(DEFAULT_CATEGORY);
            List<URL> categoryList = result.computeIfAbsent(category, k -> new ArrayList<>());
            categoryList.add(u);
        }
    }
    if (result.size() == 0) {
        return;
    }
    Map<String, List<URL>> categoryNotified =
            ConcurrentHashMapUtils.computeIfAbsent(notified, url, u -> new ConcurrentHashMap<>());
    for (Map.Entry<String, List<URL>> entry : result.entrySet()) {
        String category = entry.getKey();
        List<URL> categoryList = entry.getValue();
        categoryNotified.put(category, categoryList);
        listener.notify(categoryList);

        // We will update our cache file after each notification.
        // When our Registry has a subscribed failure due to network jitter, we can return at least the existing
        // cache URL.
        if (localCacheEnabled) {
            saveProperties(url);
        }
    }
}
```

#### Cache
注册中心实现通用缓存机制 减小注册中心的流量压力

服务初始化时会从本地磁盘文件中把持久化的注册数据读到 Properties 对象中 加载到内存缓存
```java
private void loadProperties() {
    if (file == null || !file.exists()) {
        return;
    }
    try (InputStream in = Files.newInputStream(file.toPath())) {
        properties.load(in);
            // ...
    } catch (IOException e) {
        // 1-9 failed to read / save registry cache file.
            // ...
    } catch (Throwable e) {
        // 1-9 failed to read / save registry cache file.
            // ...
    }
}
```

##### saveProperties

缓存的保存有同步和异步两种

```java
private void saveProperties(URL url) {
    if (file == null) {
        return;
    }

    try {
        StringBuilder buf = new StringBuilder();
        Map<String, List<URL>> categoryNotified = notified.get(url);
        if (categoryNotified != null) {
            for (List<URL> us : categoryNotified.values()) {
                for (URL u : us) {
                    if (buf.length() > 0) {
                        buf.append(URL_SEPARATOR);
                    }
                    buf.append(u.toFullString());
                }
            }
        }
        properties.setProperty(url.getServiceKey(), buf.toString());
        long version = lastCacheChanged.incrementAndGet();
        if (syncSaveFile) {
            doSaveProperties(version);
        } else {
            registryCacheExecutor.schedule(
                    () -> doSaveProperties(version), DEFAULT_INTERVAL_SAVE_PROPERTIES, TimeUnit.MILLISECONDS);
        }
    } catch (Throwable t) {
        logger.warn(INTERNAL_ERROR, "unknown error in registry module", "", t.getMessage(), t);
    }
}
```

```java
private void doSaveProperties(long version) {
    if (version < lastCacheChanged.get()) {
        return;
    }
    if (file == null) {
        return;
    }
    // Save
    try {
        File lockfile = new File(file.getAbsolutePath() + ".lock");
        if (!lockfile.exists()) {
            lockfile.createNewFile();
        }
        try (RandomAccessFile raf = new RandomAccessFile(lockfile, "rw");
                FileChannel channel = raf.getChannel()) {
            FileLock lock = channel.tryLock();
            if (lock == null) {
                throw new IOException(
                        "Can not lock the metadataReport cache file " + file.getAbsolutePath()
                                + ", ignore and retry later, maybe multi java process use the file, please config: dubbo.metadata.file=xxx.properties");
            }
            // Save
            try {
                if (!file.exists()) {
                    file.createNewFile();
                }

                Properties tmpProperties;
                if (!syncReport) {
                    // When syncReport = false, properties.setProperty and properties.store are called from the same
                    // thread(reportCacheExecutor), so deep copy is not required
                    tmpProperties = properties;
                } else {
                    // Using store method and setProperty method of the this.properties will cause lock contention
                    // under multi-threading, so deep copy a new container
                    tmpProperties = new Properties();
                    Set<Map.Entry<Object, Object>> entries = properties.entrySet();
                    for (Map.Entry<Object, Object> entry : entries) {
                        tmpProperties.setProperty((String) entry.getKey(), (String) entry.getValue());
                    }
                }

                try (FileOutputStream outputFile = new FileOutputStream(file)) {
                    tmpProperties.store(outputFile, "Dubbo metadataReport Cache");
                }
            } finally {
                lock.release();
            }
        }
    } catch (Throwable e) {
        if (version < lastCacheChanged.get()) {
            return;
        } else {
            reportCacheExecutor.execute(new SaveProperties(lastCacheChanged.incrementAndGet()));
        }
        logger.warn(
                COMMON_UNEXPECTED_EXCEPTION,
                "",
                "",
                "Failed to save service store file, cause: " + e.getMessage(),
                e);
    }
}
```

### FailbackRegistry

```java
public FailbackRegistry(URL url) {
    super(url);
    this.retryPeriod = url.getParameter(REGISTRY_RETRY_PERIOD_KEY, DEFAULT_REGISTRY_RETRY_PERIOD);

    // since the retry task will not be very much. 128 ticks is enough.
    retryTimer = new HashedWheelTimer(
            new NamedThreadFactory("DubboRegistryRetryTimer", true), retryPeriod, TimeUnit.MILLISECONDS, 128);
}
```

#### register

1. Add url to `Set<URL> registered`
2. removeFailedRegistered(url) and cancel
3. removeFailedUnregistered(url) and cancel
4. `doRegister` which implement by subClass, Sending a registration request to the server side
5. if step4 fail, Record a failed registration request to a failed list, retry regularly

```java
public void register(URL url) {
    if (!shouldRegister(url)) {
        return;
    }
    super.register(url);
    removeFailedRegistered(url);
    removeFailedUnregistered(url);
    try {
        // Sending a registration request to the server side
        doRegister(url);
    } catch (Exception e) {
        Throwable t = e;

        // If the startup detection is opened, the Exception is thrown directly.
        boolean check = getUrl().getParameter(Constants.CHECK_KEY, true)
                && url.getParameter(Constants.CHECK_KEY, true)
                && (url.getPort() != 0);
        boolean skipFailback = t instanceof SkipFailbackWrapperException;
        if (check || skipFailback) {
            if (skipFailback) {
                t = t.getCause();
            }
            throw new IllegalStateException(
                    "Failed to register " + url + " to registry " + getUrl().getAddress() + ", cause: "
                            + t.getMessage(),
                    t);
        } else {
            logger.error(
                    INTERNAL_ERROR,
                    "unknown error in registry module",
                    "",
                    "Failed to register " + url + ", waiting for retry, cause: " + t.getMessage(),
                    t);
        }

        // Record a failed registration request to a failed list, retry regularly
        addFailedRegistered(url);
    }
}
```

#### unregister

1. remove url from `Set<URL> registered`
2. removeFailedRegistered(url) and cancel
3. removeFailedUnregistered(url) and cancel
4. `doUnregister` which implement by subClass, Sending a cancellation request to the server side
5. if step4 fail, Record a failed registration request to a failed list, retry regularly

```java
public void unregister(URL url) {
    super.unregister(url);
    removeFailedRegistered(url);
    removeFailedUnregistered(url);
    try {
        // Sending a cancellation request to the server side
        doUnregister(url);
    } catch (Exception e) {
        Throwable t = e;

        // If the startup detection is opened, the Exception is thrown directly.
        boolean check = getUrl().getParameter(Constants.CHECK_KEY, true)
                && url.getParameter(Constants.CHECK_KEY, true)
                && (url.getPort() != 0);
        boolean skipFailback = t instanceof SkipFailbackWrapperException;
        if (check || skipFailback) {
            if (skipFailback) {
                t = t.getCause();
            }
            throw new IllegalStateException(
                    "Failed to unregister " + url + " to registry " + getUrl().getAddress() + ", cause: "
                            + t.getMessage(),
                    t);
        } else {
            logger.error(
                    INTERNAL_ERROR,
                    "unknown error in registry module",
                    "",
                    "Failed to unregister " + url + ", waiting for retry, cause: " + t.getMessage(),
                    t);
        }

        // Record a failed registration request to a failed list, retry regularly
        addFailedUnregistered(url);
    }
}
```

#### subscribe

1. add Set<NotifyListener>
2. removeFailedSubscribed
3. doSubscribe
4. if step3 fail, notify when url exists in Cache
5. addFailedSubscribed

```java
public void subscribe(URL url, NotifyListener listener) {
    super.subscribe(url, listener);
    removeFailedSubscribed(url, listener);
    try {
        // Sending a subscription request to the server side
        doSubscribe(url, listener);
    } catch (Exception e) {
        Throwable t = e;

        List<URL> urls = getCacheUrls(url);
        if (CollectionUtils.isNotEmpty(urls)) {
            notify(url, listener, urls);
            logger.error(
                    REGISTRY_FAILED_NOTIFY_EVENT,
                    "",
                    "",
                    "Failed to subscribe " + url + ", Using cached list: " + urls + " from cache file: "
                            + getCacheFile().getName() + ", cause: " + t.getMessage(),
                    t);
        } else {
            // If the startup detection is opened, the Exception is thrown directly.
            boolean check =
                    getUrl().getParameter(Constants.CHECK_KEY, true) && url.getParameter(Constants.CHECK_KEY, true);
            boolean skipFailback = t instanceof SkipFailbackWrapperException;
            if (check || skipFailback) {
                if (skipFailback) {
                    t = t.getCause();
                }
                throw new IllegalStateException("Failed to subscribe " + url + ", cause: " + t.getMessage(), t);
            } else {
                logger.error(
                        REGISTRY_FAILED_NOTIFY_EVENT,
                        "",
                        "",
                        "Failed to subscribe " + url + ", waiting for retry, cause: " + t.getMessage(),
                        t);
            }
        }

        // Record a failed registration request to a failed list, retry regularly
        addFailedSubscribed(url, listener);
    }
}
```

#### unsubscribe

1. remove listener from Set<NotifyListener>  and remove url from notified

```java
public void unsubscribe(URL url, NotifyListener listener) {
    super.unsubscribe(url, listener);
    removeFailedSubscribed(url, listener);
    try {
        // Sending a canceling subscription request to the server side
        doUnsubscribe(url, listener);
    } catch (Exception e) {
        Throwable t = e;

        // If the startup detection is opened, the Exception is thrown directly.
        boolean check =
                getUrl().getParameter(Constants.CHECK_KEY, true) && url.getParameter(Constants.CHECK_KEY, true);
        boolean skipFailback = t instanceof SkipFailbackWrapperException;
        if (check || skipFailback) {
            if (skipFailback) {
                t = t.getCause();
            }
            throw new IllegalStateException(
                    "Failed to unsubscribe " + url + " to registry " + getUrl().getAddress() + ", cause: "
                            + t.getMessage(),
                    t);
        } else {
            logger.error(
                    REGISTRY_FAILED_NOTIFY_EVENT,
                    "",
                    "",
                    "Failed to unsubscribe " + url + ", waiting for retry, cause: " + t.getMessage(),
                    t);
        }

        // Record a failed registration request to a failed list, retry regularly
        addFailedUnsubscribed(url, listener);
    }
}
```

### NacosRegistry

> [!WARNING]
> **本节基于 2.7.x 的 `NacosRegistry` 展开，3.3.6 的实现类已明显增多。** 3.3.6 的 `dubbo-registry-nacos` 目录下除 `NacosRegistry` / `NacosRegistryFactory` 外，还新增了四个类：`NacosServiceDiscovery` 与 `NacosServiceDiscoveryFactory`（应用级服务发现）、`NacosConnectionManager`（订阅与连接的集中管理）、`NacosAggregateListener`（监听聚合）、`NacosNamingServiceWrapper`（Nacos NamingService 适配层）。读下文代码时注意这些新增职责在 2.7.x 版本里是没有的。

当 Dubbo 使用3.0.0及以上版本时，需要使用 Nacos 2.0.0及以上版本。

服务名前缀为 providers: 的信息为服务提供者的元信息，consumers: 则代表服务消费者的元信息
应用级服务发现的 “服务名” 为应用名

Dubbo3 默认采用 “应用级服务发现 + 接口级服务发现” 的双注册模式，因此会发现应用级服务（应用名）和接口级服务（接口名）同时出现在 Nacos 控制台，可以通过配置 dubbo.registry.register-mode=instance/interface/all 来改变注册行为。

在 Nacos 中，本身就存在配置中心这个概念，正好用于元数据存储。在配置中心的场景下，存在命名空间- namespace 的概念，在 namespace 之下，还存在 group 概念。即通过 namespace 和 group 以及 dataId 去定位一个配置项，在不指定 namespace 的情况下，默认使用 public 作为默认的命名空间。

service name 和 application name 可能是一对多的，在 nacos 中，使用单个 key-value 进行保存，多个 application name 通过英文逗号`,`隔开。由于是单个 key-value 去保存数据，在多客户端的情况下可能会存在并发覆盖的问题。因此，我们使用 nacos 中 publishConfigCas 的能力去解决该问题。在 nacos 中，使用 publishConfigCas 会让用户传递一个参数 casMd5，该值的含义是之前配置内容的 md5 值。不同客户端在更新之前，先去查一次 nacos 的 content 的值，计算出 md5 值，当作本地凭证。在更新时，把凭证 md5 传到服务端比对 md5 值, 如果不一致说明在此期间被其他客户端修改过，重新获取凭证再进行重试(CAS)。目前如果重试6次都失败的话，放弃本次更新映射行为

映射信息位于 namespace: ‘public’, dataId: ‘{service name}’, group: ‘mapping’

```java
protected String createRegistryCacheKey(URL url) {
    String namespace = url.getParameter(CONFIG_NAMESPACE_KEY);
    url = URL.valueOf(url.toServiceStringWithoutResolving());
    if (StringUtils.isNotEmpty(namespace)) {
        url = url.addParameter(CONFIG_NAMESPACE_KEY, namespace);
    }

    return url.toFullString();
}
```

```java
public void doRegister(URL url) {
    try {
        if (PROVIDER_SIDE.equals(url.getSide()) || getUrl().getParameter(REGISTER_CONSUMER_URL_KEY, false)) {
            Instance instance = createInstance(url);

            Set<String> serviceNames = new HashSet<>();
            // by default servicename is "org.apache.dubbo.xxService:1.0.0:"
            String serviceName = getServiceName(url, false);
            serviceNames.add(serviceName);

            // in https://github.com/apache/dubbo/issues/14075
            if (getUrl().getParameter(NACOS_REGISTER_COMPATIBLE, false)) {
                // servicename is "org.apache.dubbo.xxService:1.0.0"
                String compatibleServiceName = getServiceName(url, true);
                serviceNames.add(compatibleServiceName);
            }

            /**
             *  namingService.registerInstance with
             *  {@link org.apache.dubbo.registry.support.AbstractRegistry#registryUrl}
             *  default {@link DEFAULT_GROUP}
             *
             * in https://github.com/apache/dubbo/issues/5978
             */
            for (String service : serviceNames) {
                namingService.registerInstance(service, getUrl().getGroup(Constants.DEFAULT_GROUP), instance);
            }
        } else {
            logger.info("Please set 'dubbo.registry.parameters.register-consumer-url=true' to turn on consumer "
                    + "url registration.");
        }
    } catch (SkipFailbackWrapperException exception) {
        throw exception;
    } catch (Exception cause) {
        throw new RpcException(
                "Failed to register " + url + " to nacos " + getUrl() + ", cause: " + cause.getMessage(), cause);
    }
}
```

invoke [com.alibaba.nacos.client.naming.net.NamingProxy::registerService()](/docs/CS/Framework/nacos/registry.md?id=client-registry)
```java
public void registerInstance(String serviceName, String group, Instance instance) throws NacosException {
    String nacosServiceName = handleInnerSymbol(serviceName);
    InstancesInfo instancesInfo = ConcurrentHashMapUtils.computeIfAbsent(
            registerStatus, new InstanceId(nacosServiceName, group), id -> new InstancesInfo());

    try {
        instancesInfo.lock();
        if (!instancesInfo.isValid()) {
            registerInstance(serviceName, group, instance);
            return;
        }
        if (instancesInfo.getInstances().isEmpty()) {
            // directly register
            NamingService namingService = nacosConnectionManager.getNamingService();
            accept(() -> namingService.registerInstance(nacosServiceName, group, instance));
            instancesInfo.getInstances().add(new InstanceInfo(instance, namingService));
            return;
        }
```

### ZookeeperRegistry

> [!WARNING]
> **本节工厂代码是 2.7.x 的形态。** 3.3.6 中 `ZookeeperTransporter` 已被 `ZookeeperClientManager` 取代，底层 Curator 客户端为 `Curator5ZookeeperClient`（**3.3.6 已无 `CuratorZookeeperClient`**，该旧名在整棵源码树中没有任何 class 定义），`ZookeeperRegistry` 的构造函数签名随之改变。新增的类 `ZookeeperServiceDiscovery` 承担应用级服务发现，`AbstractZookeeperClient` 是客户端抽象层——这些在下文代码中均未出现。

Dubbo 使用 ZooKeeper 作为注册中心时 只会创建持久节点和顺序节点两种 对创建的顺序没有要求

```java
public class ZookeeperRegistryFactory extends AbstractRegistryFactory {

    private ZookeeperClientManager zookeeperClientManager;

    // for compatible usage
    public ZookeeperRegistryFactory() {
        this(ApplicationModel.defaultModel());
    }

    public ZookeeperRegistryFactory(ApplicationModel applicationModel) {
        this.applicationModel = applicationModel;
        this.zookeeperClientManager = ZookeeperClientManager.getInstance(applicationModel);
    }

    @DisableInject
    public void setZookeeperTransporter(ZookeeperClientManager zookeeperClientManager) {
        this.zookeeperClientManager = zookeeperClientManager;
    }

    @Override
    public Registry createRegistry(URL url) {
        return new ZookeeperRegistry(url, zookeeperClientManager);
    }
}
```

```java
public ZookeeperRegistry(URL url, ZookeeperClientManager zookeeperClientManager) {
    super(url);

    if (url.isAnyHost()) {
        throw new IllegalStateException("registry address == null");
    }

    String group = url.getGroup(DEFAULT_ROOT);
    if (!group.startsWith(PATH_SEPARATOR)) {
        group = PATH_SEPARATOR + group;
    }

    this.root = group;
    this.zkClient = zookeeperClientManager.connect(url);

    this.zkClient.addStateListener((state) -> {
        if (state == StateListener.RECONNECTED) {
            logger.warn(
                    REGISTRY_ZOOKEEPER_EXCEPTION,
                    "",
                    "",
                    "Trying to fetch the latest urls, in case there are provider changes during connection loss.\n"
                            + " Since ephemeral ZNode will not get deleted for a connection lose, "
                            + "there's no need to re-register url of this instance.");
            ZookeeperRegistry.this.fetchLatestAddresses();
        } else if (state == StateListener.NEW_SESSION_CREATED) {
            logger.warn(
                    REGISTRY_ZOOKEEPER_EXCEPTION,
                    "",
                    "",
                    "Trying to re-register urls and re-subscribe listeners of this instance to registry...");

            try {
                ZookeeperRegistry.this.recover();
            } catch (Exception e) {
                logger.error(REGISTRY_ZOOKEEPER_EXCEPTION, "", "", e.getMessage(), e);
            }
        } else if (state == StateListener.SESSION_LOST) {
            logger.warn(
                    REGISTRY_ZOOKEEPER_EXCEPTION,
                    "",
                    "",
                    "Url of this instance will be deleted from registry soon. "
                            + "Dubbo client will try to re-register once a new session is created.");
        } else if (state == StateListener.SUSPENDED) {

        } else if (state == StateListener.CONNECTED) {

        }
    });
}
```

注册代码非常简单

```java
public void doRegister(URL url) {
    try {
        checkDestroyed();
        zkClient.create(toUrlPath(url), url.getParameter(DYNAMIC_KEY, true), true);
    } catch (Throwable e) {
        throw new RpcException(
                "Failed to register " + url + " to zookeeper " + getUrl() + ", cause: " + e.getMessage(), e);
    }
}

@Override
public void doUnregister(URL url) {
    try {
        checkDestroyed();
        zkClient.delete(toUrlPath(url));
    } catch (Throwable e) {
        throw new RpcException(
                "Failed to unregister " + url + " to zookeeper " + getUrl() + ", cause: " + e.getMessage(), e);
    }
}
```

服务订阅 启动时拉取 后续通过接收事件重新拉取数据

```java
public void doUnsubscribe(URL url, NotifyListener listener) {
    super.doUnsubscribe(url, listener);
    checkDestroyed();
    ConcurrentMap<NotifyListener, ChildListener> listeners = zkListeners.get(url);
    if (listeners != null) {
        ChildListener zkListener = listeners.remove(listener);
        if (zkListener != null) {
            if (ANY_VALUE.equals(url.getServiceInterface())) {
                String root = toRootPath();
                zkClient.removeChildListener(root, zkListener);
            } else {
                for (String path : toCategoriesPath(url)) {
                    zkClient.removeChildListener(path, zkListener);
                }
            }
        }

        if (listeners.isEmpty()) {
            zkListeners.remove(url);
        }
    }
}
```

```java
private void fetchLatestAddresses() {
    // subscribe
    Map<URL, Set<NotifyListener>> recoverSubscribed = new HashMap<>(getSubscribed());
    if (!recoverSubscribed.isEmpty()) {
        if (logger.isInfoEnabled()) {
            logger.info("Fetching the latest urls of " + recoverSubscribed.keySet());
        }
        for (Map.Entry<URL, Set<NotifyListener>> entry : recoverSubscribed.entrySet()) {
            URL url = entry.getKey();
            for (NotifyListener listener : entry.getValue()) {
                removeFailedSubscribed(url, listener);
                addFailedSubscribed(url, listener);
            }
        }
    }
}
```

### RedisRegistry

> [!WARNING]
> **本节实现对应 Dubbo 2.6.x 时代，在 3.3.6 主仓库中 `RedisRegistry` 与 `RedisRegistryFactory` 均已不存在。** Redis 注册中心已移至 `org.apache.dubbo.extensions:dubbo-registry-redis`，需显式引入依赖。下方代码保留原文，用于理解「Redis 用 hash 存实例 + Pub/Sub 广播变更」这一经典设计（2.7.x 起 `doRegister` 改为 `hset` + `publish` 并支持 expire 过期），**不是当前版本的实现**。

```text
public class RedisRegistryFactory extends AbstractRegistryFactory {
    @Override
    protected Registry createRegistry(URL url) {
        return new RedisRegistry(url);
    }
}
```

#### doRegister

Redis 注册中心用 Jedis 的 Pub/Sub 做变更广播（历史实现，3.3.6 主仓库无此类）：

```text
@Override
public void doRegister(URL url) {
    String key = toCategoryPath(url);
    String value = url.toFullString();
    String expire = String.valueOf(System.currentTimeMillis() + expirePeriod);
    try {
        redisClient.hset(key, value, expire);
        redisClient.publish(key, REGISTER); // publish
    } catch (Throwable t) {
        throw new RpcException("");
    }
}
```

一个单线程 `ScheduledExecutorService`（`expireExecutor`）按固定延迟跑 `deferExpired`，顺带在 `doNotify` 里比对本地缓存与 Redis 中的键做增量通知：

```text
private final ScheduledExecutorService expireExecutor = Executors.newScheduledThreadPool(1, new NamedThreadFactory("DubboRegistryExpireTimer", true));

// SESSION_TIMEOUT_KEY: session DEFAULT_SESSION_TIMEOUT: 60s
this.expirePeriod = url.getParameter(SESSION_TIMEOUT_KEY, DEFAULT_SESSION_TIMEOUT);
this.expireFuture = expireExecutor.scheduleWithFixedDelay(() -> {
    try {
        deferExpired(); // Extend the expiration time
    } catch (Throwable t) { // Defensive fault tolerance
        logger.error("");
    }
}, expirePeriod / 2, expirePeriod / 2, TimeUnit.MILLISECONDS);

private void deferExpired() {
    for (URL url : new HashSet<>(getRegistered())) {
        if (url.getParameter(DYNAMIC_KEY, true)) {
            String key = toCategoryPath(url);
            if (redisClient.hset(key, url.toFullString(), String.valueOf(System.currentTimeMillis() + expirePeriod)) == 1) {
                redisClient.publish(key, REGISTER);
            }
        }
    }

    if (doExpire) {
        for (Map.Entry<URL, Long> expireEntry : expireCache.entrySet()) {
            if (expireEntry.getValue() < System.currentTimeMillis()) {
                doNotify(toCategoryPath(expireEntry.getKey()));
            }
        }
    }

    if (admin) { // if admin
        clean(); // hgetAll root* del & publish UnRegister for expire key
    }
}
```

#### doSubscribe 

```text
@Override
public void doSubscribe(final URL url, final NotifyListener listener) {
    String service = toServicePath(url);
    Notifier notifier = notifiers.get(service);
    if (notifier == null) {
        Notifier newNotifier = new Notifier(service);
        notifiers.putIfAbsent(service, newNotifier); // set cache
        notifier = notifiers.get(service);
        if (notifier == newNotifier) {
            notifier.start();
        }
    }
    try {
        if (service.endsWith(ANY_VALUE)) {
            admin = true;
            Set<String> keys = redisClient.scan(service);
            if (CollectionUtils.isNotEmpty(keys)) {
                Map<String, Set<String>> serviceKeys = new HashMap<>();
                for (String key : keys) {
                    String serviceKey = toServicePath(key);
                    Set<String> sk = serviceKeys.computeIfAbsent(serviceKey, k -> new HashSet<>());
                    sk.add(key);
                }
                for (Set<String> sk : serviceKeys.values()) {
                    doNotify(sk, url, Collections.singletonList(listener));
                }
            }
        } else {
            doNotify(redisClient.scan(service + PATH_SEPARATOR + ANY_VALUE), url, Collections.singletonList(listener));
        }
    } catch (Throwable t) {
        throw new RpcException("");
    }
}
```

#### Notifier

```text
private class Notifier extends Thread {

    private final String service;
    private final AtomicInteger connectSkip = new AtomicInteger();
    private final AtomicInteger connectSkipped = new AtomicInteger();

    private volatile boolean first = true;
    private volatile boolean running = true;
    private volatile int connectRandom;

    public Notifier(String service) {
        super.setDaemon(true);
        super.setName("DubboRedisSubscribe");
        this.service = service;
    }

    private void resetSkip() {
        connectSkip.set(0);
        connectSkipped.set(0);
        connectRandom = 0;
    }

    private boolean isSkip() {
        int skip = connectSkip.get(); // Growth of skipping times
        if (skip >= 10) { // If the number of skipping times increases by more than 10, take the random number
            if (connectRandom == 0) {
                connectRandom = ThreadLocalRandom.current().nextInt(10);
            }
            skip = 10 + connectRandom;
        }
        if (connectSkipped.getAndIncrement() < skip) { // Check the number of skipping times
            return true;
        }
        connectSkip.incrementAndGet();
        connectSkipped.set(0);
        connectRandom = 0;
        return false;
    }

    @Override
    public void run() {
        while (running) {
            try {
                if (!isSkip()) {
                    try {
                        if (!redisClient.isConnected()) {
                            continue;
                        }
                        try {
                            if (service.endsWith(ANY_VALUE)) {
                                if (first) {
                                    first = false;
                                    Set<String> keys = redisClient.scan(service);
                                    if (CollectionUtils.isNotEmpty(keys)) {
                                        for (String s : keys) {
                                            doNotify(s);
                                        }
                                    }
                                    resetSkip();
                                }
                                redisClient.psubscribe(new NotifySub(), service);
                            } else {
                                if (first) {
                                    first = false;
                                    doNotify(service);
                                    resetSkip();
                                }
                                redisClient.psubscribe(new NotifySub(), service + PATH_SEPARATOR + ANY_VALUE); // blocking
                            }
                        } catch (Throwable t) { // Retry another server
                            logger.warn("");
  // If you only have a single redis, you need to take a rest to avoid overtaking a lot of CPU resources
                            sleep(reconnectPeriod);
                        }
                    } catch (Throwable t) {
                        sleep(reconnectPeriod);
                    }
                }
            } catch (Throwable t) {
                logger.error(t.getMessage(), t);
            }
        }
    }

  // running = false && redisClient.disconnect();
    public void shutdown() {...}

}
```

```text
private class NotifySub extends JedisPubSub {
    public NotifySub() {}

    @Override
    public void onMessage(String key, String msg) {
        if (msg.equals(REGISTER)
                || msg.equals(UNREGISTER)) {
            try {
                doNotify(key);
            } catch (Throwable t) { // TODO Notification failure does not restore mechanism guarantee
            }
        }
    }
...
}
```

#### doNotify

```text
private void doNotify(Collection<String> keys, URL url, Collection<NotifyListener> listeners) {
    if (keys == null || keys.isEmpty()
            || listeners == null || listeners.isEmpty()) {
        return;
    }
    long now = System.currentTimeMillis();
    List<URL> result = new ArrayList<>();
    List<String> categories = Arrays.asList(url.getParameter(CATEGORY_KEY, new String[0]));
    String consumerService = url.getServiceInterface();
    for (String key : keys) {
        if (!ANY_VALUE.equals(consumerService)) {
            String providerService = toServiceName(key);
            if (!providerService.equals(consumerService)) {
                continue;
            }
        }
        String category = toCategoryName(key);
        if (!categories.contains(ANY_VALUE) && !categories.contains(category)) {
            continue;
        }
        List<URL> urls = new ArrayList<>();
        Set<URL> toDeleteExpireKeys = new HashSet<>(expireCache.keySet());
        Map<String, String> values = redisClient.hgetAll(key);
        if (CollectionUtils.isNotEmptyMap(values)) {
            for (Map.Entry<String, String> entry : values.entrySet()) {
                URL u = URL.valueOf(entry.getKey());
                long expire = Long.parseLong(entry.getValue());
                if (!u.getParameter(DYNAMIC_KEY, true)
                        || expire >= now) {
                    if (UrlUtils.isMatch(url, u)) {
                        urls.add(u);
                        expireCache.put(u, expire);
                        toDeleteExpireKeys.remove(u);
                    }
                }
            }
        }

        if (!toDeleteExpireKeys.isEmpty()) {
            for (URL u : toDeleteExpireKeys) {
                expireCache.remove(u);
            }
        }
        if (urls.isEmpty()) {
            urls.add(URLBuilder.from(url)
                    .setProtocol(EMPTY_PROTOCOL)
                    .setAddress(ANYHOST_VALUE)
                    .setPath(toServiceName(key))
                    .addParameter(CATEGORY_KEY, category)
                    .build());
        }
        result.addAll(urls);
    }
    if (CollectionUtils.isEmpty(result)) {
        return;
    }
    for (NotifyListener listener : listeners) {
        notify(url, listener, result); // call AbstractRegistry#notify()
    }
}
```

### Etcd

> [!NOTE]
> Etcd 注册中心**从 Dubbo 3 起不再内嵌在主仓库**，需单独引入 `org.apache.dubbo.extensions` 下的独立模块。主仓库 `dubbo-registry/` 的 5 个模块中不含 etcd（3.3.6 已实测确认）。下面依赖坐标里的 `3.3.0` 是撰写时的版本号，使用时请按 extensions 仓库当前版本对齐。

从 Dubbo3 开始，etcd 注册中心适配已经不再内嵌在 Dubbo 中 使用前需要单独引入独立的模块

```xml
<dependency>
    <groupId>org.apache.dubbo.extensions</groupId>
    <artifactId>dubbo-registry-etcd</artifactId>
    <version>3.3.0</version>
</dependency>
```

## RegistryFactory

```java
@SPI(scope = APPLICATION)
public interface RegistryFactory {
// ...
@Adaptive({PROTOCOL_KEY})
Registry getRegistry(URL url);
// ...
}
```

`getRegistry(URL)` 的 javadoc 把契约列成 6 条：

- `check=false` 时不校验连通性，否则断连直接抛异常；
- URL 上支持 `username:password` 形式的鉴权；
- 支持 `backup=10.20.153.10` 形态的备选注册中心集群地址；
- 支持 `file=registry.cache` 的本地磁盘缓存；
- 支持 `timeout=1000` 的请求超时；
- 支持 `session=60000` 的会话超时/过期设置。

### AbstractRegistryFactory

> [!WARNING]
> **3.3.6 已用 `RegistryManager` 取代了这里的静态单例。** 下方 `LOCK` / `REGISTRIES` / `destroyed` 这套 `static` 字段是 2.7.x 的实现：在 3.3.6 中注册中心的创建与缓存由 `org.apache.dubbo.registry.RegistryManager` 统一管理，`AbstractRegistryFactory` 不再持有全局静态注册表。读这段代码理解「注册中心实例按地址复用」的意图仍然有效，但**照抄这段字段定义到 3.x 代码里是错的**。

```java
public List<ServiceDiscovery> getServiceDiscoveries() {
    return getRegistries().stream()
            .filter(registry -> registry instanceof ServiceDiscoveryRegistry)
            .map(registry -> (ServiceDiscoveryRegistry) registry)
            .map(ServiceDiscoveryRegistry::getServiceDiscovery)
            .collect(Collectors.toList());
}
```

#### getRegistry
```java
public Registry getRegistry(URL url) {
    if (registryManager == null) {
        throw new IllegalStateException("Unable to fetch RegistryManager from ApplicationModel BeanFactory. "
                + "Please check if `setApplicationModel` has been override.");
    }

    Registry defaultNopRegistry = registryManager.getDefaultNopRegistryIfDestroyed();
    if (null != defaultNopRegistry) {
        return defaultNopRegistry;
    }

    url = URLBuilder.from(url)
            .setPath(RegistryService.class.getName())
            .addParameter(INTERFACE_KEY, RegistryService.class.getName())
            .removeParameter(TIMESTAMP_KEY)
            .removeAttribute(EXPORT_KEY)
            .removeAttribute(REFER_KEY)
            .build();

    String key = createRegistryCacheKey(url);
    Registry registry = null;
    boolean check = url.getParameter(CHECK_KEY, true) && url.getPort() != 0;

    // Lock the registry access process to ensure a single instance of the registry
    registryManager.getRegistryLock().lock();
    try {
        // double check
        // fix https://github.com/apache/dubbo/issues/7265.
        defaultNopRegistry = registryManager.getDefaultNopRegistryIfDestroyed();
        if (null != defaultNopRegistry) {
            return defaultNopRegistry;
        }

        registry = registryManager.getRegistry(key);
        if (registry != null) {
            return registry;
        }

        // create registry by spi/ioc
        registry = createRegistry(url);
        if (check && registry == null) {
            throw new IllegalStateException("Can not create registry " + url);
        }

        if (registry != null) {
            registryManager.putRegistry(key, registry);
        }
    } catch (Exception e) {
        if (check) {
            throw new RuntimeException("Can not create registry " + url, e);
        } else {
            // 1-11 Failed to obtain or create registry (service) object.
            LOGGER.warn(REGISTRY_FAILED_CREATE_INSTANCE, "", "", "Failed to obtain or create registry ", e);
        }
    } finally {
        // Release the lock
        registryManager.getRegistryLock().unlock();
    }

    return registry;
}
```

#### createRegistry

Implementations:
1. ZookeeperRegistryFactory
2. DubboRegistryFactory
3. NacosRegistryFactory
4. RedisRegistryFactory
5. EtcdRegistryFactory

```java
protected abstract Registry createRegistry(URL url);
```

## NotifyListener

Triggered when a service change notification is received.
Notify needs to support the contract: 

1. Always notifications on the service interface and the dimension of the data type. that is, won't notify part of the same type data belonging to one service. Users do not need to compare the results of the previous notification. 
2. The first notification at a subscription must be a full notification of all types of data of a service.
3. At the time of change, different types of data are allowed to be notified separately, e.g.: providers, consumers, routers, overrides. It allows only one of these types to be notified, but the data of this type must be full, not incremental.
4. If a data type is empty, need to notify a empty protocol with category parameter identification of url data.
5. The order of notifications to be guaranteed by the notifications(That is, the implementation of the registry). Such as: single thread push, queue serialization, and version comparison.

```java
public interface NotifyListener {
// ...
void notify(List<URL> urls);
// ...
default void addServiceListener(ServiceInstancesChangedListener instanceListener) {}
```

### RegistryDirectory

```java
protected synchronized void refreshOverrideAndInvoker(List<URL> urls) {
    // mock zookeeper://xxx?mock=return null
    this.directoryUrl = overrideWithConfigurator(getOriginalConsumerUrl());
    refreshInvoker(urls);
}
```

## Registry Client Implementation: Failback, Zookeeper, Nacos

上面几节是「注册中心抽象 + SPI + 订阅契约」。这一节落到**具体客户端怎么把 URL 变成 zk 节点 / nacos 实例**，以及断网时的重试兜底。类继承链（3.3.6 实测）：

```
AbstractRegistry                 (本地磁盘缓存 + NotifyListener 集合)
  └─ FailbackRegistry            (模板方法 + 失败重试队列)
       ├─ CacheableFailbackRegistry
       │    └─ ZookeeperRegistry (zk 临时节点 + 一次性多 category 订阅)
       └─ NacosRegistry          (namingService 实例注册 + 服务名维度)
```

> [!WARNING]
> 网上常见 `AbstractZookeeperRegistry` 是 **2.x 的记忆，3.3.6 不存在**。Zookeeper 客户端直接继承 `CacheableFailbackRegistry`（它本身只是给 `FailbackRegistry` 套了一层 zk client 缓存），再上才是 `FailbackRegistry → AbstractRegistry`。

### FailbackRegistry: Template Method + Retry Queue

`FailbackRegistry`（`dubbo-registry-api/.../support/FailbackRegistry.java`）把「注册 / 订阅」拆成**模板方法**：公共方法先调抽象 `doRegister(url)` / `doSubscribe(url, listener)`，子类只实现 `do*`（zk / nacos 各写各的落地）；一旦 `do*` 抛异常，公共方法不向上炸，而是把 URL 收进失败集合、并起一个 `HashedWheelTimer` 定时重试。

```java
private final ConcurrentMap<URL, FailedRegisteredTask> failedRegistered = new ConcurrentHashMap<>();

private final ConcurrentMap<URL, FailedUnregisteredTask> failedUnregistered = new ConcurrentHashMap<>();
```

`failedRegistered` / `failedSubscribed` / `failedUnregistered` / `failedUnsubscribed` 四个 `ConcurrentMap` 各管一类失败操作；每个 URL 对应一个 `FailedRegisteredTask`（等定时器到点调 `doRetry` → 再调一次 `doRegister`，成功后 `removeFailedRegistered` 清理）。这正是「注册中心短暂不可用时不会丢注册、恢复后自动补发」的实现基础——但它**只兜底瞬时失败，不保证顺序**，且重试默认按固定周期无限进行（超时上限由 `retryPeriod` 与注册中心自身 TTL 决定）。

### ZookeeperRegistry: Ephemeral Nodes + Multi-Category Subscribe

`doRegister`（`ZookeeperRegistry.java`）只做一件事——把 URL 编码后写成 **zk 临时节点**：

```java
public void doRegister(URL url) {
    // ...
        zkClient.create(toUrlPath(url), url.getParameter(DYNAMIC_KEY, true), true);
            // ...

            // ...
    }
```

节点路径由 `toUrlPath`（`ZookeeperRegistry.java`）拼成：

```java
private String toCategoryPath(URL url) {
    return toServicePath(url) + PATH_SEPARATOR + url.getCategory(DEFAULT_CATEGORY);
}
// ...
private String toUrlPath(URL url) {
    return toCategoryPath(url) + PATH_SEPARATOR + URL.encode(url.toFullString());
}
```

所以一个 provider 注册后的真实形态是：`/dubbo/<interface>/providers/<url-encoded-full-string>`，**临时节点**——provider 进程一掉线，zk 会话超时后节点自动消失，consumer 立刻收到子节点变更通知。`dynamic=false` 时写的是持久节点（运维手动留的「死」节点，provider 下线不自动清）。

`doSubscribe`（`ZookeeperRegistry.java`）是「**一次订阅监听三个 category 路径**」：

```java
for (String path : toCategoriesPath(url)) {
    childListeners.stream().forEach(childListener -> zkClient.removeChildListener(path, childListener));
}
```

注意 `toCategoriesPath` 默认就是 `providers` / `configurators` / `routers` 三个维度——consumer 订阅一次，能同时收到「可用实例列表 + 动态配置 + 路由规则」三类变更，这就是 Dubbo「配置与实例统一在注册中心」的具体落地。

### NacosRegistry: Instance Registration by Service Name

Nacos 不走「路径树」，走「**服务名 → 实例**」模型。`doRegister`（`NacosRegistry.java`）构造 `serviceName`（约定 `{group}@@{interface}` 这类组合，含 `provider:`/`consumer:` 前缀语义）后调 `namingService.registerInstance`：

```java
namingService.registerInstance(service, getUrl().getGroup(Constants.DEFAULT_GROUP), instance);
                    // ...
```

`doSubscribe`（`NacosRegistry.java`）则调 `namingService.getAllInstances` / `subscribe`拉实例并转成 `URL` 回调。差异一句话：**Zookeeper 靠「节点增删」做推送、临时节点感知掉线；Nacos 靠「服务发现实例心跳 + 订阅推送」做推送，实例上下线由 Nacos Server 侧 TTL 判定**。

### AbstractRegistry: Local Disk Cache

`AbstractRegistry`（`FailbackRegistry` 的父类）还埋了一条「**本地缓存恢复**」机制：每次收到订阅结果都会 `saveProperties(url)`（`AbstractRegistry.java`），把 `interface → List<URL>` 落盘到 `${user.home}/.dubbo/dubbo-registry-<app>.cache`；由 `registryCacheExecutor`（`AbstractRegistry.java`）调度、`savePropertiesRetryTimes`（`AbstractRegistry.java`）控制失败重试上限。注册中心全挂、连不上时，consumer 能从这个缓存文件把「上次已知的提供者列表」读回来兜底启动——这是 Dubbo「注册中心不是强依赖」的关键设计。

## RegistryProtocol

`org.apache.dubbo.registry.integration.RegistryProtocol` is the integration layer that wraps any `Protocol` implementation (e.g. `DubboProtocol`, `TripleProtocol`) and attaches registry behaviors — register / subscribe / override-subscribe — to the export and refer lifecycle. It is selected by the `registry` URL protocol parameter (see `RegistryFactory` SPI).

### export: register provider and subscribe override rules

`RegistryProtocol.export(Invoker)` (`dubbo-registry-api/.../integration/RegistryProtocol.java`) runs the following steps:

1. `getProviderUrl(originInvoker)` extracts the provider URL; `getRegistryUrl` extracts the registry URL.
2. Build `overrideSubscribeUrl = getSubscribedOverrideUrl(providerUrl)` and an `OverrideListener`; the provider URL is rewritten by `overrideUrlWithConfig` (), which applies `ProviderConfigurationListener` and `ServiceConfigurationListener` (dynamic configuration override) **before** local export.
3. `doLocalExport(originInvoker, providerUrl)` () calls the underlying `protocol.export(...)` to open the server port; returns an `ExporterChangeableWrapper`.
4. `getRegistry(registryUrl)` resolves the `Registry`; `customizeURL` produces `registeredProviderUrl`.
5. Guarded by `REGISTER_KEY` (default `true`, both provider and registry params must agree), `register(registry, registeredProviderUrl)` () wraps `registry.register(...)` in a `MetricsEventBus.post(RegistryEvent...)` plus `ApplicationDeployer.increaseServiceRefreshCount()`.
6. `registerStatedUrl` records a `ProviderModel.RegisterStatedURL`.
7. For 2.6.x compatibility only: if `ENABLE_26X_CONFIGURATION_LISTEN` (default `true`) and `!registry.isServiceDiscovery()`, it still `registry.subscribe(overrideSubscribeUrl, overrideSubscribeListener)` (deprecated path).
8. `notifyExport` fires `RegistryProtocolListener.onExport`.

### refer: subscribe consumer and join cluster

`RegistryProtocol.refer(type, url)` (`:~540`) handles `type == RegistryService` by proxying the registry itself; for multi-group (`group="a,b"` or `"*"`) it uses `MERGEABLE_CLUSTER`. Otherwise `doRefer` () → `getMigrationInvoker` (, returns `ServiceDiscoveryMigrationInvoker`) → `doCreateInvoker` ():

- `directory.setRegistry(registry)` / `directory.setProtocol(protocol)`.
- Build a `ServiceConfigURL` consumer URL (protocol `consumer`).
- If `directory.isShouldRegister()`, `registry.register(directory.getRegisteredConsumerUrl())` (consumer self-registration).
- `directory.buildRouterChain(urlToRegistry)`.
- `directory.subscribe(toSubscribeUrl(urlToRegistry))` — `toSubscribeUrl` () adds `CATEGORY_KEY = ALL_CATEGORIES`.
- `cluster.join(directory, true)` returns the `ClusterInvoker`.

The `OverrideListener` / `ServiceConfigurationListener` chain is what lets config-center rules (configurators) re-derive the provider URL at runtime without re-export.

## Application Level Service Discovery

3.x application-level discovery stores **application → instance** in the registry, not **interface → provider** URLs. The supporting SPI/types live in `dubbo-registry-api/.../client/`.

### ServiceDiscovery / ServiceInstance / InstanceAddressURL

`ServiceDiscovery` (`ServiceDiscovery.java`) `extends RegistryService, Prioritized`. Core methods: `register()` / `update()` / `unregister()`, `Set<String> getServices()`, `List<ServiceInstance> getInstances(String serviceName)`, `MetadataInfo getLocalMetadata()` / `getRemoteMetadata(String revision)` / `getRemoteMetadata(String revision, List<ServiceInstance> instances)`, `ServiceInstance getLocalInstance()`.

`ServiceInstance` (`ServiceInstance.java`, `Serializable`) carries `getServiceName()`, `getHost()`, `getPort()`, `Map<String,String> getMetadata()` (holds `EXPORTED_SERVICES_REVISION_PROPERTY_NAME`, revision, etc.), `getExtendParams()`, `getAllParams()`.

`InstanceAddressURL extends URL` (`InstanceAddressURL.java`) wraps a `ServiceInstance` + `MetadataInfo`. Its `getServiceInterface()` / `getGroup()` / `getVersion()` resolve from `RpcContext` rather than the URL itself — so **one instance URL can serve many interfaces**, each described by `MetadataInfo.services`. This is the bridge from an app-level address to interface-level RPC. How the interface name is translated to an app name is via `ServiceNameMapping` (see [Metadata](/docs/CS/Framework/Dubbo/Metadata.md?id=mapping-path-local-cache-vs-remote-node)).

### ZookeeperServiceDiscovery node layout

`ZookeeperServiceDiscovery` (`dubbo-registry-zookeeper/.../ZookeeperServiceDiscovery.java`) `extends AbstractServiceDiscovery`, with `DEFAULT_GROUP = "/services"` (); root path comes from `getRootPath(registryURL)` (default `/dubbo`, derived from the `group` parameter). It uses Curator's `ServiceDiscovery` (curator-x-discovery) to write each instance as an **ephemeral** node under:

```
/<root>/services/<applicationName>/<instanceId>
```

`doRegister(ServiceInstance)` () → `serviceDiscovery.registerService(build(instance))`; `doUpdate` () updates metadata then `serviceDiscovery.updateService`; `getInstances(serviceName)` () reads them back.

### ServiceDiscoveryRegistry

`ServiceDiscoveryRegistry` (`dubbo-registry-api/.../client/ServiceDiscoveryRegistry.java`) `extends FailbackRegistry` and holds a `ServiceDiscovery serviceDiscovery` (). It is produced by `ServiceDiscoveryRegistryFactory`, registered under SPI key `service-discovery-registry` in `dubbo-registry-api/.../META-INF/dubbo/internal/org.apache.dubbo.registry.RegistryFactory`. It delegates interface-level address operations to an underlying delegate registry and uses `ServiceDiscovery` for app-level instance data. Address changes flow through `ServiceInstancesChangedListener.onEvent` → `ServiceDiscoveryRegistryDirectory` rebuilds Invokers from `InstanceAddressURL`s.

> Note: interface-level nodes (`/dubbo/<service>/providers/...`) and app-level nodes (`/dubbo/services/<app>/<instanceId>`) **coexist** under `register-mode=all` (the default). They are not mutually exclusive.

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Metadata](/docs/CS/Framework/Dubbo/Metadata.md)
- [config](/docs/CS/Framework/Dubbo/config.md)
- [Mesh](/docs/CS/Framework/Dubbo/Mesh.md)

## References

1. [阿里技术专家详解 Dubbo 实践，演进及未来规划](https://www.infoq.cn/article/IwZCAp3jo_H5fJFbWOZu)

# Memory Management

## Introduction

Tomcat 的「内存管理」不是单一主题，而是三层各自独立的机制叠在一起，用同一条不变量串起来：**服务对象可以复用，但加载它们的类加载器必须能在应用停止后被回收**。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

- **对象复用层**：把高频创建/销毁的对象（Processor、SocketProcessor、PollerEvent、NioChannel）放进池里循环使用，目标是「尽量不产生垃圾」，代价是峰值规模会被长期记住。
- **类加载器泄漏防护层**：JRE 的单例、线程的 `ThreadLocal`、日志配置都可能把 webapp 的 `WebappClassLoader` 钉住，让热部署后旧应用无法回收。两个 `LifecycleListener` 分别在启动和停止两个时间点切断这些引用。
- **后台清理层**：`ContainerBackgroundProcessor` 周期性遍历容器树，触发 reload、session 过期、缓存清理等惰性清理动作，并在遍历 Context 时绑定 webapp 类加载器。

> [!NOTE]
> 源码基线：Tomcat **11.0.26**（tag `11.0.26`，commit `3592f2541fe608f78bf755e6e79140768b8d07ae`），本地源码树 `E:/Projects/apache-tomcat-11.0.26`。本文所有片段均取自该版本，不带行号。旧稿中 `ContainerBase.bind(false, null)` / `unbind(false, cl)` 的双参写法在 11 里已改为单参，见 [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)。

## Object reuse: SynchronizedStack

Tomcat 自带一个极简对象池 `org.apache.tomcat.util.collections.SynchronizedStack`。它用**普通 `int` 索引 + `synchronized` 方法**维护一个 `Object[]` 栈，目标是「尽量不产生垃圾」而不是「无锁」。栈顶索引不是 `AtomicInteger`，`push`/`pop`/`clear`/`setLimit` 全部是同步方法；它靠「对象池只在回收路径上被零散访问」这一前提换取实现简单，而**不是**靠 CAS。

类注释直接点明了设计边界：

```java
/**
 * This is intended as a (mostly) GC-free alternative to {@link java.util.Stack} when the requirement is to create a
 * pool of re-usable objects with no requirement to shrink the pool. The aim is to provide the bare minimum of required
 * functionality as quickly as possible with minimum garbage.
 */
public class SynchronizedStack<T> {
```

字段语义：

```java
    public static final int DEFAULT_SIZE = 128;
    private static final int DEFAULT_LIMIT = -1;

    private int size;
    private int limit;
    private int index = -1;
    private Object[] stack;
```

`push`/`pop` 的全部逻辑——注意 `push` 会返回 `false`，且只有 `expand()` 会产生垃圾（丢弃旧数组）：

```java
    public synchronized boolean push(T obj) {
        index++;
        if (index == size) {
            if (limit == -1 || size < limit) {
                expand();
            } else {
                index--;
                return false;
            }
        }
        stack[index] = obj;
        return true;
    }

    @SuppressWarnings("unchecked")
    public synchronized T pop() {
        if (index == -1) {
            return null;
        }
        T result = (T) stack[index];
        stack[index--] = null;
        return result;
    }

    private void expand() {
        int newSize = size * 2;
        if (limit != -1 && newSize > limit) {
            newSize = limit;
        }
        Object[] newStack = new Object[newSize];
        System.arraycopy(stack, 0, newStack, 0, size);
        // This is the only point where garbage is created by throwing away the
        // old array. Note it is only the array, not the contents, that becomes
        // garbage.
        stack = newStack;
        size = newSize;
    }
```

三个容易被略过的点：

1. **`push` 会返回 `false`**，因此「归还对象」这件事必须能失败。以 Processor 池为例，调用方拿回 `false` 时走 `handler.unregister(processor)`（见下文 `RecycledProcessors.push`），让对象自然回收——所以 `limit` 一旦设小，行为是「静默退化成不缓存」，而不是阻塞或报错。
2. **无界时永不收缩**（`limit == -1` 的分支只 `expand()`）。这就是类注释里「no requirement to shrink the pool」的真实代价：峰值连接数会被池长期记住。想避免这种内存驻留，只能显式设上限。
3. **`pop` 会主动把槽位置 null**（`stack[index--] = null`），这是对象池不泄漏的关键——否则数组本身会一直强引用着已经取走的对象。

## Processor pool: RecycledProcessors

Protocol 层用 `SynchronizedStack` 池化 Processor（`AbstractProtocol` 的默认 `processorCache = 200`）。但真正的池不是裸 `SynchronizedStack`，而是它的子类 `RecycledProcessors`——多了一个 `AtomicInteger size` 计数，用来在**子类层面**执行 `processorCache` 上限，而不是依赖父类的 `limit`：

```java
    protected static class RecycledProcessors extends SynchronizedStack<Processor> {

        private final transient ConnectionHandler<?> handler;
        protected final AtomicInteger size = new AtomicInteger(0);

        public RecycledProcessors(ConnectionHandler<?> handler) {
            this.handler = handler;
        }

        @Override
        public boolean push(Processor processor) {
            int cacheSize = handler.getProtocol().getProcessorCache();
            boolean offer = cacheSize == -1 || size.get() < cacheSize;
            boolean result = false;
            if (offer) {
                result = super.push(processor);
                if (result) {
                    size.incrementAndGet();
                }
            }
            if (!result) {
                handler.unregister(processor);
            }
            return result;
        }

        @Override
        public Processor pop() {
            Processor result = super.pop();
            if (result != null) {
                size.decrementAndGet();
            }
            return result;
        }
    }
```

为什么要再套一层计数，而不是直接 `new SynchronizedStack<>(DEFAULT_SIZE, processorCache)`？两个原因：

- `SynchronizedStack.limit` 一旦设了就只能通过 `setLimit` 改，且**只影响 `push` 的边界判断**；`RecycledProcessors` 把「池满」与「从池里注销 Processor 注册信息」绑在一起（`handler.unregister`），这是父类不知道的协议语义。
- 注释 `Size may exceed cache size a bit` 说明计数是宽松的——并发下 `size.get()` 与 `super.push` 之间有窗口，允许略微超过上限，换取不加锁。`size` 是「大致不超」而非「精确等于」。

归还路径在 `ConnectionHandler.release()`。Processor 用完后先 `recycle()` 清空请求上下文，再决定去向：**升级过的 Processor 绝不回池**（WebSocket 走 `UpgradeProcessorInternal`，它的生命周期由 handler 管），只有 AJP / HTTP 的普通 Processor 才 push 回池：

```java
        private void release(Processor processor) {
            if (processor != null) {
                processor.recycle();
                if (processor.isUpgrade()) {
                    getProtocol().removeWaitingProcessor(processor);
                } else {
                    recycledProcessors.push(processor);
                }
            }
        }
```

获取路径则相反：先 `pop()`，拿不到才 `createProcessor()` 新建。这条「先复用、新建兜底」的路径同样用在 SocketProcessor、PollerEvent、NioChannel 上——它们共用一个 `SynchronizedStack` 抽象，只是池化对象不同。

## Socket-level pools in NioEndpoint

`NioEndpoint` 在 `startInternal()` 里一次性建三个栈，对应三种高频对象：

```java
            if (socketProperties.getProcessorCache() != 0) {
                processorCache =
                        new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, socketProperties.getProcessorCache());
            }
            if (socketProperties.getEventCache() != 0) {
                eventCache = new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, socketProperties.getEventCache());
            }
            int actualBufferPool = socketProperties.getActualBufferPool(isSSLEnabled() ? getSniParseLimit() * 2 : 0);
            if (actualBufferPool != 0) {
                nioChannels = new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, actualBufferPool);
            }
```

三个池的分工：

| 池 | 池化对象 | 配置项 | 作用 |
| :--- | :--- | :--- | :--- |
| `processorCache` | `SocketProcessorBase` | `socket.processorCache` | 复用每个 socket 事件的处理任务对象 |
| `eventCache` | `PollerEvent` | `socket.eventCache` | 复用注册到 Poller 的事件对象 |
| `nioChannels` | `NioChannel` | `socket.bufferPool` | 复用**连同读写缓冲区一起**的 channel |

> [!WARNING]
> 旧稿写「Tomcat 8.5+ 移除全局池，改为 per-socket 局部复用 + 严格 `recycle()`」。这个说法在 11 里已不准确：11 并没有彻底去掉池，而是把池的粒度从「全局 `NioBufferPool`」下移到**每个 Endpoint**——`nioChannels` 就是 Endpoint 级的 `SynchronizedStack`，池化的是 `NioChannel`。真正复用的不是裸 `ByteBuffer`，而是持有缓冲区的 `SocketBufferHandler`：

```java
public class SocketBufferHandler {
    private volatile boolean readBufferConfiguredForWrite = true;
    private volatile ByteBuffer readBuffer;
    private volatile boolean writeBufferConfiguredForWrite = true;
    private volatile ByteBuffer writeBuffer;

    public SocketBufferHandler(int readBufferSize, int writeBufferSize, boolean direct) {
        if (direct) {
            readBuffer = ByteBuffer.allocateDirect(readBufferSize);
            writeBuffer = ByteBuffer.allocateDirect(writeBufferSize);
        } else {
            readBuffer = ByteBuffer.allocate(readBufferSize);
            writeBuffer = ByteBuffer.allocate(writeBufferSize);
        }
    }
}
```

每次 channel 归还时调 `SocketBufferHandler.configure*()` 把 `position`/`limit` 复位，实现「跨连接复用同一块 buffer」。所以准确的描述是：**池的对象从裸 `ByteBuffer` 变成了自带缓冲区的 `NioChannel`，池的作用域从全局变成了 Endpoint 局部**——既保留了复用收益，又避免了多线程抢全局池的热点。

三处池的默认值差别很大，先看全景再读细节：

<div style="text-align: center;">

![一个连接上的三处对象池](./img/memory-pools.svg)

</div>

<p style="text-align: center;">图 1. 一个连接上的三处对象池：只有协议层的 Processor 池默认开着（200），缓冲池是按内存自动算（-2），SocketProcessor 的 eventCache 默认是 0（关）。</p>


## Classloader leak protection

对象复用解决的是「少产生垃圾」，但 Tomcat 内存问题的大头其实是另一类：**webapp 的类加载器被意外钉住，导致整个应用（以及它加载的所有类、静态缓存）在 undeploy 后无法回收**。反复热部署时，堆里会堆积出一份份旧的 `WebappClassLoader`，最终 OOM。根源有三处，Tomcat 用两个监听器分别处理：

<div style="text-align: center;">

![三类 classloader 泄漏与解法](./img/memory-leaks.svg)

</div>

<p style="text-align: center;">图 2. 三类 classloader 泄漏与解法：前两类靠监听器（启动前抢初始化、停止后换线程），第三类靠后台任务的 bind/unbind，触发时机完全不同。</p>


### JRE singletons: JreMemoryLeakPreventionListener

第一类泄漏来自 JRE 自身：某些单例在**第一次被调用时**会把当时的「线程上下文类加载器（TCCL）」记下来。如果这一刻 TCCL 恰好是某个 webapp 的 `WebappClassLoader`，单例就会永久引用它。解法是**在 Tomcat 启动时、用系统类加载器作为 TCCL，抢先把这些单例初始化掉**——这样以后 webapp 再调用时，单例已经存在，不会再记录新的 classloader。

`lifecycleEvent` 的核心就是这个「切换 TCCL → 预初始化 → 恢复」的三段式：

```java
    @Override
    public void lifecycleEvent(LifecycleEvent event) {
        // Initialise these classes when Tomcat starts
        if (Lifecycle.BEFORE_INIT_EVENT.equals(event.getType())) {
            if (driverManagerProtection) {
                DriverManager.getDrivers();
            }

            Thread currentThread = Thread.currentThread();
            ClassLoader loader = currentThread.getContextClassLoader();

            try {
                // Use the system classloader as the victim for all this
                // ClassLoader pinning we're about to do.
                currentThread.setContextClassLoader(ClassLoader.getSystemClassLoader());

                if (appContextProtection) {
                    ImageIO.getCacheDirectory();
                }

                // Set the default URL caching policy to not to cache
                if (urlCacheProtection) {
                    URLConnection.setDefaultUseCaches("jar", false);
                }

                if (initSeedGenerator) {
                    SecureRandom.getSeed(1);
                }

                if (classesToInitialize != null) {
                    StringTokenizer strTok = new StringTokenizer(classesToInitialize, ", \r\n\t");
                    while (strTok.hasMoreTokens()) {
                        String classNameToLoad = strTok.nextToken();
                        try {
                            Class.forName(classNameToLoad);
                        } catch (ClassNotFoundException e) {
                            log.error(sm.getString("jreLeakListener.classToInitializeFail", classNameToLoad), e);
                        }
                    }
                }

            } finally {
                currentThread.setContextClassLoader(loader);
            }
        }
    }
```

逐个看每个 `Protection` 开关对应的真实泄漏源：

- `DriverManager.getDrivers()`：`DriverManager` 首次访问时会加载当前 classloader 可见的所有 `Driver`，并把它们登记为全局单例。提前触发可避免某个 webapp 的 JDBC 驱动被钉住。
- `ImageIO.getCacheDirectory()`：触发 `sun.awt.AppContext.getAppContext()`，后者会**起一个 `AWT-AppKit` 线程**并把 classloader 钉住。注意它默认 `false`（`appContextProtection = false`）——因为 Tomcat 自身代码已不再触发这条路径，只有应用代码（GWT、Batik 等）才会，属于按需打开的防护。
- `URLConnection.setDefaultUseCaches("jar", false)`：这条不是 classloader 泄漏，而是**文件锁**——JAR URL 缓存会持有打开的 jar 文件句柄，在 Windows 上导致 undeploy 后无法删除/覆盖。默认 `true`。
- `SecureRandom.getSeed(1)`：初始化 JVM 的 SeedGenerator，某些平台上它会起线程，该线程可能被关联到 webapp 而非容器。
- `classesToInitialize`：逃生舱，配置任意需要提前初始化的类名。

「用系统类加载器当牺牲品」这句注释是理解全部防护的关键：这些单例**一定会**钉住一个 classloader，区别只是钉住「会被卸载的 webapp classloader」还是「永远存在的系统 classloader」。选后者，泄漏就消失了。

### ThreadLocal: ThreadLocalLeakPreventionListener

第二类泄漏来自线程池：一个长期存活的 worker 线程，如果它的 `ThreadLocal` 里存了 webapp 的对象（典型如 JSP 的 tag、表达式缓存），那么即使应用停止，线程还在 → `ThreadLocal` 引用还在 → `WebappClassLoader` 被钉住。这类泄漏没法靠「提前初始化」解决，只能**在应用停止后把线程换掉**。

这个监听器的工作是把「Context 正在停止」这个事件翻译成对线程池的通知：

```java
    @Override
    public void lifecycleEvent(LifecycleEvent event) {
        try {
            super.lifecycleEvent(event);

            Lifecycle lifecycle = event.getLifecycle();
            if (Lifecycle.BEFORE_STOP_EVENT.equals(event.getType()) && lifecycle instanceof Server) {
                // Server is shutting down, so thread pools will be shut down so
                // there is no need to clean the threads
                serverStopping = true;
            }

            if (Lifecycle.AFTER_STOP_EVENT.equals(event.getType()) && lifecycle instanceof Context) {
                stopIdleThreads((Context) lifecycle);
            }
        } catch (Exception e) {
            log.error(sm.getString("threadLocalLeakPreventionListener.lifecycleEvent.error", event), e);
        }
    }
```

`stopIdleThreads()` 并不直接操作线程，而是遍历 Service 下所有 Connector，取出它们的 Executor，调用 `contextStopping()`——**具体怎么换线程是线程池自己的事**：

```java
    private void stopIdleThreads(Context context) {
        if (serverStopping) {
            return;
        }

        if (!(context instanceof StandardContext) ||
                !((StandardContext) context).getRenewThreadsWhenStoppingContext()) {
            return;
        }

        Service service = Container.getService(context);
        if (service == null) {
            return;
        }
        Connector[] connectors = service.findConnectors();
        if (connectors != null) {
            for (Connector connector : connectors) {
                ProtocolHandler handler = connector.getProtocolHandler();
                Executor executor = null;
                if (handler != null) {
                    executor = handler.getExecutor();
                }

                if (executor instanceof ThreadPoolExecutor threadPoolExecutor) {
                    threadPoolExecutor.contextStopping();
                } else if (executor instanceof StandardThreadExecutor stdThreadExecutor) {
                    stdThreadExecutor.contextStopping();
                }
            }
        }
    }
```

两个提前返回的分支值得注意：`serverStopping` 时整个 Server 都在关闭、线程池马上销毁，没必要逐个换线程；`renewThreadsWhenStoppingContext` 默认是开的，关掉它等于主动放弃这层防护。

`contextStopping()` 之后的完整链条——打时间戳、任务结束时 `TaskThread.creationTime` 比较、抛 `StopPooledThreadException`、`processWorkerExit` 补 worker、`threadRenewalDelay` 把退休铺开——见 [threads](/docs/CS/Framework/Tomcat/threads.md) 的 Thread renewal 一节。监听器只是这条链的**触发器**。

### Webapp classloader binding: why background work binds TCCL

第三类泄漏更隐蔽：容器自己的后台线程在执行周期性任务时，若任务代码里调用 `Class.forName` 或读取资源，需要用**当前 webapp 的 classloader** 才能解析到正确的类。所以后台遍历 Context 时会临时 `bind` 到 webapp classloader，结束时 `unbind` 恢复。

## Background cleanup: ContainerBackgroundProcessor

`ContainerBase` 用一个周期性任务驱动整个容器树的惰性清理：session 过期、资源 reload、JAR 扫描、缓存清理都挂在 `backgroundProcess()` 上。

`threadStart()` 通过 `UtilityExecutor` 调度 `ContainerBackgroundProcessor`，间隔由 `backgroundProcessorDelay` 控制（秒）：

```java
    protected void threadStart() {
        if (backgroundProcessorDelay > 0
                && (getState().isAvailable() || LifecycleState.STARTING_PREP.equals(getState()))
                && (backgroundProcessorFuture == null || backgroundProcessorFuture.isDone())) {
            if (backgroundProcessorFuture != null && backgroundProcessorFuture.isDone()) {
                try {
                    backgroundProcessorFuture.get();
                } catch (InterruptedException | ExecutionException e) {
                    log.error(sm.getString("containerBase.backgroundProcess.error"), e);
                }
            }
            backgroundProcessorFuture = Container.getService(this).getServer().getUtilityExecutor()
                    .scheduleWithFixedDelay(new ContainerBackgroundProcessor(),
                            backgroundProcessorDelay, backgroundProcessorDelay,
                            TimeUnit.SECONDS);
        }
    }
```

11 里新增了 `ContainerBackgroundProcessorMonitor`：容器可用时它会再触发一次 `threadStart()`，保证后台处理器不会因容器状态变化而漏启动。

```java
    protected class ContainerBackgroundProcessorMonitor implements Runnable {

        @Override
        public void run() {
            if (getState().isAvailable()) {
                threadStart();
            }
        }
    }
```

`processChildren()` 递归遍历子树，遇到 Context 就绑定 webapp classloader，保证 `backgroundProcess()` 里的类加载落在正确的 classloader 上，`finally` 里恢复：

```java
        protected void processChildren(Container container) {
            ClassLoader originalClassLoader = null;

            try {
                if (container instanceof Context) {
                    Loader loader = ((Context) container).getLoader();
                    // Loader will be null for FailedContext instances
                    if (loader == null) {
                        return;
                    }

                    // Ensure background processing for Contexts and Wrappers
                    // is performed under the web app's class loader
                    originalClassLoader = ((Context) container).bind(null);
                }
                container.backgroundProcess();
                Container[] children = container.findChildren();
                for (Container child : children) {
                    if (child.getBackgroundProcessorDelay() <= 0) {
                        processChildren(child);
                    }
                }
            } catch (Throwable t) {
                ExceptionUtils.handleThrowable(t);
                log.error(sm.getString("containerBase.backgroundProcess.error"), t);
            } finally {
                if (container instanceof Context) {
                    ((Context) container).unbind(originalClassLoader);
                }
            }
        }
```

> [!WARNING]
> 这里的 `bind(null)` / `unbind(originalClassLoader)` 是 **11 的单参签名**。旧稿写的是 `bind(false, null)` / `unbind(false, originalClassLoader)`（9.0/10.1 的双参版本），在 11 里已不存在。差别在于新版本把「是否同时绑定 JNDI 命名上下文」的决定收敛到了 `bind` 内部，调用方不再传这个布尔值。

各层 `backgroundProcess()` 的职责——`StandardContext` 会先处理 Loader / Manager / Resources / InstanceManager，再调 `super.backgroundProcess()`（后者处理 Cluster、Realm、Valve 链并触发 `PERIODIC_EVENT`）：

```java
    @Override
    public void backgroundProcess() {

        if (!getState().isAvailable()) {
            return;
        }

        Loader loader = getLoader();
        if (loader != null) {
            try {
                loader.backgroundProcess();
            } catch (Exception e) {
                log.warn(sm.getString("standardContext.backgroundProcess.loader", loader), e);
            }
        }
        Manager manager = getManager();
        if (manager != null) {
            try {
                manager.backgroundProcess();
            } catch (Exception e) {
                log.warn(sm.getString("standardContext.backgroundProcess.manager", manager), e);
            }
        }
        WebResourceRoot resources = getResources();
        if (resources != null) {
            try {
                resources.backgroundProcess();
            } catch (Exception e) {
                log.warn(sm.getString("standardContext.backgroundProcess.resources", resources), e);
            }
        }
        InstanceManager instanceManager = getInstanceManager();
        if (instanceManager != null) {
            try {
                instanceManager.backgroundProcess();
            } catch (Exception e) {
                log.warn(sm.getString("standardContext.backgroundProcess.instanceManager", resources), e);
            }
        }
        super.backgroundProcess();
    }
```

## Common Pitfalls

- **`socket.bufferPool` 默认 `-2` 是「按堆自动算」，不是「关」**：`getActualBufferPool()` 里 `-2` 会按 `maxMemory / 32` 折算块数；`0` 才是关（每连接自己 new 两块 8KB），`-1` 是不限量——连接一多又是另一种 OOM
- **两个 `processorCache` 别混**：协议层的 200 装 `Http11Processor`，`socket.processorCache` 的 0 装 `SocketProcessor`，见 [Connector](/docs/CS/Framework/Tomcat/Connector.md?id=what-the-base-class-holds)
- **`renewThreadsWhenStoppingContext="false"` 会把第二道防护关掉**：省下一次线程轮换，代价是应用停止后 ThreadLocal 里的类对象继续钉住 loader，只能重启
- **`appContextProtection` 默认 `false`**：用 AWT / Batik / 图形库的应用要手动开，否则 `sun.awt.AppContext` 那条路径会钉住 webapp loader
- **`urlCacheProtection` 治的是文件锁不是内存**：Windows 上 undeploy 删不掉 jar，多半是 JAR URL 缓存持着句柄
- **应用自己 `new Thread()` 的泄漏救不了**：线程不属于任何 Executor，`contextStopping()` 换不到它，TCCL 引用只能靠重启清理
- **`backgroundProcessorDelay` 默认 10 秒**：session 过期、资源 reload 的精度都受它约束，配 `maxInactiveInterval` 时别指望秒级

## Why this shape

把三层放在一起，可以看到一条清晰的分工：**池化解决分配开销，泄漏防护解决引用寿命，后台处理器解决惰性清理**。

- **为什么不只靠 GC？** 对象池确实是为了少产生垃圾，但 GC 无法解决「强引用还在」的问题——被单例、ThreadLocal、日志配置钉住的 classloader 是**可达的**，GC 无能为力。必须显式在正确的时机切断引用。
- **为什么泄漏防护分两个监听器？** 启动期泄漏（JRE 单例）和停止期泄漏（线程池 ThreadLocal）的根因和时机完全不同，混在一个组件里会让配置粒度失控——所以一个默认开启、按需关闭（`JreMemoryLeakPreventionListener`），一个只在 Context 停止时触发（`ThreadLocalLeakPreventionListener`）。
- **为什么线程替换绑在任务边界？** 在任务结束后换线程是天然的静默点，不需要抢锁中断正在处理的请求；`threadRenewalDelay` 再把退休动作铺开到时间轴上，避免整池同时重建。
- **为什么池化粒度从全局下移到 Endpoint？** 全局池在多线程下是竞争热点；下移到 Endpoint 后既保留复用收益，又让每个连接器按自己的负载独立伸缩。

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)
- [threads](/docs/CS/Framework/Tomcat/threads.md)
- [Container](/docs/CS/Framework/Tomcat/Container.md)
- [ClassLoader](/docs/CS/Framework/Tomcat/ClassLoader.md)
- [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)

## References

- [Tomcat 11.0 API: SynchronizedStack](https://tomcat.apache.org/tomcat-11.0-doc/api/org/apache/tomcat/util/collections/SynchronizedStack.html)
- [Apache Tomcat 11.0.26 Source](https://archive.apache.org/dist/tomcat/tomcat-11/v11.0.26/src/apache-tomcat-11.0.26-src.tar.gz)

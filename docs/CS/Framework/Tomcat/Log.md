## Introduction

Tomcat 自带一套日志实现 JULI（`org.apache.juli`）。它不是「又一个 log4j」，而是**为「一个 JVM 里跑多个 webapp，而每个 webapp 需要自己的日志配置」这个 JDK 日志系统不支持的问题**打的补丁：`java.util.logging` 的 `LogManager` 是进程级单例，一份配置对全进程生效，容器与各应用的日志边界无从划分。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

本文覆盖 JULI 的三层结构、`logging.properties` 里那些看起来奇怪的属性名是怎么来的、落盘与格式化的默认值、桥接到 logback / log4j2 的两条路线，以及与容器行为耦合的 `swallowOutput`。事实基于 **Tomcat 11.0.26** 源码与发行版 `conf/logging.properties`。

## Three Layers

JULI 被拆成三层，每层解决一个独立问题：

| 层 | 类 | 解决的问题 |
| :-- | :-- | :-- |
| 门面 | `org.apache.juli.logging.Log` / `LogFactory` | 容器内部代码只依赖接口，换后端不改容器代码 |
| 管理器 | `org.apache.juli.ClassLoaderLogManager extends LogManager` | 让「日志配置」按类加载器分桶，一个 webapp 一套 |
| 落盘 | `FileHandler` / `AsyncFileHandler` + 四种 formatter | 高并发下的写盘瓶颈与格式统一 |

门面层的工厂默认直接落到 JDK 日志上：找不到自定义实现时返回 `DirectJDKLog`。它是**反射发现**的——`LogFactory` 在初始化时尝试按配置拿到某个 `Log` 实现类的构造器并缓存，注释里那句「only those 2 methods need to change to use a different direct logger」说明了设计意图：

```java
// juli/logging/LogFactory.java
public Log getInstance(String name) throws LogConfigurationException {
    if (discoveredLogConstructor == null) {
        return DirectJDKLog.getInstance(name);
    }

    try {
        return discoveredLogConstructor.newInstance(name);
```

这也是 Tomcat 能把日志桥到 logback / log4j2 而不改一行容器代码的原因：换的是门面背后的实现，不是调用方。

管理器层的关键是**按类加载器分桶**，用弱引用哈希表存配置：

```java
// org/apache/juli/ClassLoaderLogManager.java
/**
 * Map containing the classloader information, keyed per classloader. A weak hashmap is used to ensure no
 * classloader reference is leaked from application redeployment.
 */
protected final Map<ClassLoader,ClassLoaderLogInfo> classLoaderLoggers = new WeakHashMap<>(); // Guarded by this
```

每个类加载器对应一个 `ClassLoaderLogInfo`，里面不是一张平坦的表，而是**一棵 `LogNode` 树**（父指针 + children）再加两个 Map：`loggers`（`ConcurrentHashMap`，按名字取 logger）与 `handlers`（普通 `HashMap`）。树结构是为了回答「这个 logger 该继承谁的 level 和 handler」——按名字逐级向上找父节点，找到为止。

用弱引用是必须的：键是应用自己的 `WebappClassLoader`，如果这里是强引用，日志配置会把已经 undeploy 的 classloader 永久钉住，这是一类典型的 `Metaspace` 泄漏。`readConfiguration(ClassLoader)` 就是「按这个加载器去读它自己那份配置」的入口。

<div style="text-align: center;">

![JULI 的三层与共享队列](./img/juli-layers.svg)

</div>

<p style="text-align: center;">图 1. JULI 的三层结构与落盘侧的那个共享队列：左边是调用链从门面到写盘，右上角是队列满时的四种丢弃策略，右下角标出这两个旋钮其实不在 logging.properties 里。</p>

## Where Configuration Lives

配置只在两个位置生效，对应两个层级：

- **全局**：`${catalina.base}/conf/logging.properties`，由启动脚本通过 `java.util.logging.config.file` 系统属性指定。
- **单应用**：`WEB-INF/classes/logging.properties`。`ClassLoaderLogManager.readConfiguration(ClassLoader)` 会在这个 webapp 的类加载器下找它，于是同一个 JVM 里不同应用可以有不同的级别与 handler。

默认文件（11.0.26 发行版）长这样，去掉注释后只有十几行：

```properties
handlers = 1catalina.org.apache.juli.AsyncFileHandler, 2localhost.org.apache.juli.AsyncFileHandler, 3manager.org.apache.juli.AsyncFileHandler, 4host-manager.org.apache.juli.AsyncFileHandler, java.util.logging.ConsoleHandler
.handlers = 1catalina.org.apache.juli.AsyncFileHandler, java.util.logging.ConsoleHandler

1catalina.org.apache.juli.AsyncFileHandler.level = ALL
1catalina.org.apache.juli.AsyncFileHandler.directory = ${catalina.base}/logs
1catalina.org.apache.juli.AsyncFileHandler.prefix = catalina.
1catalina.org.apache.juli.AsyncFileHandler.maxDays = 90
1catalina.org.apache.juli.AsyncFileHandler.encoding = UTF-8
```

三处容易读错的地方：

- **`1catalina.` 这个数字前缀不是文件名，是 handler 实例名。** JUL 的 handler 属性格式是 `<handler 名>.<属性>`，`org.apache.juli.AsyncFileHandler` 是类名，前面那截 `1catalina.` 是给它起的实例名。数字只是为了让三个 `AsyncFileHandler` 实例在属性文件里排序稳定、初始化顺序可预期（catalina 先，其余后）。
- **`handlers` 与 `.handlers` 是两个语义。** `handlers` 只描述根 logger 挂哪些 handler；`.handlers` 是 JULI 的扩展属性，表示「这个类加载器下所有 logger 的默认 handler 集」。所以只改 `handlers` 而不改 `.handlers`，效果是根 logger 变了、各包 logger 的日志还是去原来的文件——这是「改了配置没生效」的第一大原因。
- **同一个 handler 类的多个实例靠 `ThreadLocal` 前缀区分。** `ClassLoaderLogManager` 里有个 `protected final ThreadLocal<String> prefix`，读配置时把实例名放进去，`AsyncFileHandler.setProperty` 之类就能拿到「我这份配置该读哪一组键」。

默认值速查：

| 属性 | 默认 | 说明 |
| :-- | :-- | :-- |
| `directory` | `${catalina.base}/logs` | 相对路径按 `catalina.base` 解析 |
| `prefix` / `suffix` | `catalina.` / `.log` | 最终文件名是 `prefix + 日期 + suffix` |
| `maxDays` | `90` | 按天轮转后保留的天数 |
| `encoding` | `UTF-8` | 写入编码，和 `file.encoding` 无关 |
| `rotatable` | `true` | 关掉后单文件持续增长，直到重启才切 |

## Handlers and Formatters

落盘层默认用 `AsyncFileHandler`（内部 `LoggerExecutorService extends ThreadPoolExecutor`），原因很实际：JDK 自带的 `FileHandler` 写盘时持锁，高并发下日志会成为吞吐瓶颈。

异步化的代价是**有界队列 + 丢弃策略**，而不是反压。这个细节流传得相当混乱，值得按源码说清：

```java
// juli/AsyncFileHandler.java
public static final int OVERFLOW_DROP_LAST = 1;      // 丢队列里最新的一条（默认）
public static final int OVERFLOW_DROP_FIRST = 2;     // 丢最旧的一条
public static final int OVERFLOW_DROP_FLUSH = 3;     // 清空队列后重试
public static final int OVERFLOW_DROP_CURRENT = 4;   // 丢掉当前这条
public static final int DEFAULT_OVERFLOW_DROP_TYPE = 1;
public static final int DEFAULT_MAX_RECORDS = 10000;

private static final LoggerExecutorService LOGGER_SERVICE =
        new LoggerExecutorService(OVERFLOW_DROP_TYPE, MAX_RECORDS);
```

三点结论：

- **容量 10000 是全局共享的**，`LOGGER_SERVICE` 是 `static`，多个 `AsyncFileHandler` 实例（catalina / localhost / manager …）抢的是同一个队列
- 入队走 `offer(r, 1000, TimeUnit.MILLISECONDS)`：**最多等 1 秒**，等不到才交给丢弃策略；所以业务线程不会被无限阻塞，但极端情况下每个 `log.info()` 最坏多花 1 秒
- 默认策略是 `DROP_LAST`——日志风暴时**丢的是日志**，不是把压力推回业务。排障时发现「日志缺行」先想到这条，别去怀疑磁盘

两个旋钮都不是 `logging.properties` 的属性，而是系统属性：`org.apache.juli.AsyncMaxRecordCount`、`org.apache.juli.AsyncOverflowDropType`，要写在启动参数的 `CATALINA_OPTS` 里。

formatter 有四种，默认只显式给 `ConsoleHandler` 配了 `OneLineFormatter`：

- `OneLineFormatter`：把多行堆栈压成一行，方便日志采集按行切。时间格式由 `timeFormat` 决定，默认 `dd-MMM-yyyy HH:mm:ss.SSS`（**日-月缩写-年**，第一次看会以为顺序错了）；毫秒其实是 `DateFormatCache` 之外单独拼的（`MillisHandling.APPEND`），因为日期缓存只精确到秒
- `JsonFormatter`：结构化输出，直接进 ES / Loki
- `VerbatimFormatter`：不做格式化，消息原样
- `JdkLoggerFormatter`：JUL 自带的两行格式

另有一个容易被忽略的类 `DateFormatCache`：日期格式化在老 JDK 上是一次相当贵的 `synchronized` 调用，JULI 按秒缓存了格式化结果，所以日志时间戳的精度是秒级。

## swallowOutput

一个和容器行为耦合的细节：`StandardContext` 的 `swallowOutput` 属性控制是否捕获应用在 `System.out` / `System.err` 上的裸打印并转进容器日志，配合的是 coyote 侧的 `SystemLogHandler`（把 `System.out` 换成一层线程局部的包装）。

生产环境一般保持开启，否则应用的 `printStackTrace()` 会直接落进 `catalina.out`，脱离日志格式、脱离轮转、也无法按应用区分。关掉它只在「应用自己已经接管了 `System.out`」时才合理。

两点副作用要知道：捕获的内容是**请求结束时统一写出**的，所以时间戳是 flush 的时刻，不是 `println` 的那一刻；而且它只覆盖 `System.out` / `System.err` 这两个 `PrintStream`，应用自己 `new PrintStream(new FileOutputStream(...))` 写出去的抓不到。

## Bridging to Other Backends

两条路线，改动范围完全不同：

| 路线 | 做法 | 影响面 |
| :-- | :-- | :-- |
| 换门面实现 | 提供 `org.apache.juli.logging.Log` 的替代实现，让 `LogFactory` 反射发现它 | 保留 `ClassLoaderLogManager` 与 `logging.properties`，只是日志往别处写 |
| 换 JUL 层 | `-Djava.util.logging.manager=org.apache.logging.log4j.jul.LogManager` | JULI 的 per-classloader 配置、`.handlers` 语义全部失效，配置交给 log4j2 |

应用内的日志不在这套体系里。`WEB-INF/lib` 放 slf4j + 绑定，应用日志走自己的 appender，跟容器日志是两条流水线——这正是「应用日志没进 `catalina.out`」这个常见疑问的答案：它本来就不该进。想让两者合并，得让应用也走 JUL 门面，或者反过来把容器日志接到应用的后端（路线一）。

## Access Logs Are Not JULI

最容易混淆的一件事：**访问日志和 JULI 没有任何关系**。它由 `AccessLogValve`（`CAT/valves/AccessLogValve.java`，`AbstractAccessLogValve` 的子类）在 Valve 链上按请求写一行，输出路径、轮转、格式全由它自己的属性决定（`directory` / `prefix` / `suffix` / `rotatable` / `fileDateFormat` / `maxDays`），**不经过 `Logger`，也不读 `logging.properties`**。

<div style="text-align: center;">

![一行访问日志的落盘路径](./img/access-log-lifecycle.svg)

</div>

<p style="text-align: center;">图 2. 一行访问日志的落盘路径：左上四步是每次请求都要走一遍的顺序，第二行是四个直接决定运维手感的默认值，底部三句是与流传说法不一致的地方。</p>

### File lifecycle

先看类里的字段初值——它和 `conf/server.xml` 里那段注释掉的示例**不是一回事**：

| 属性 | 类默认值 | 含义 |
| :--- | :--- | :--- |
| `directory` | `"logs"` | 相对路径按 `catalina.base` 解析 |
| `prefix` | `"access_log"` | 文件名第一部分 |
| `suffix` | `""`（空串） | `.txt` 来自 server.xml 示例，不是类默认 |
| `fileDateFormat` | `".yyyy-MM-dd"` | 拼在 prefix 之后、suffix 之前 |
| `rotatable` | `true` | 按天切文件 |
| `renameOnRotate` | `false` | 切的时候直接开新文件，不回头改名 |
| `buffered` | `true` | 不逐行 flush |
| `checkExists` | `false` | 不检查文件是否被外部移走 |
| `maxDays` | `-1` | 不自动删除旧文件 |

写入路径只有三步，`log(CharArrayWriter)` 把它们串起来：

```java
        rotate();
        ...
        synchronized (this) {
            if (writer != null) {
                message.writeTo(writer);
                if (!buffered) {
                    writer.flush();
                }
            }
        }
```

`writer` 是 `new BufferedWriter(..., 128000)`，所以 `buffered=true` 时**每行都只是进了 128 KB 的缓冲区**，只有写满、轮转或关闭时才真正落盘。这解释了两个常见困惑：`tail -f` 看不到实时访问日志，以及进程被 `kill -9` 时最后一段日志消失。要逐行可见就配 `buffered="false"`，代价是每行一次 `flush`。

`rotate()` 每次写都调一次，判据是「当前日期格式化出来的 `dateStamp` 与上次不同」，没有独立定时任务——所以跨天后的第一行请求会触发切文件，而不是零点整。

`checkExists` 那条默认关闭的分支是配合外部 logrotate 的：如果别的进程把文件 `mv` 走，Tomcat 的 `FileOutputStream` 仍指向旧 inode，磁盘空间不会释放，`df` 一直涨而 `ls` 看不到大文件。要么开 `checkExists="true"`，要么让 logrotate 用 `copytruncate`。

### condition is an attribute name

`condition` / `conditionUnless` / `conditionIf` 这三个属性容易被当成表达式（很多人记得它是 JSP EL），实际取的是**请求属性的名字**：

```java
 * Conditional logging is also supported. This can be done with the <code>conditionUnless</code> and
 * <code>conditionIf</code> properties. If the value returned from ServletRequest.getAttribute(conditionUnless) yields a
 * non-null value, the logging will be skipped. If the value returned from ServletRequest.getAttribute(conditionIf)
 * yields the null value, the logging will be skipped.
```

判定就一行：属性非空则跳过（unless 语义），`conditionIf` 在属性为空时跳过；`condition` 是 `conditionUnless` 的历史同义词。所以「只记错误请求」的写法是让 filter 在出错时 `request.setAttribute("log.it", TRUE)` 再配 `conditionIf="log.it"`，而不是往属性里写 `"${...}"` 这类字符串。

### Format and boundaries

pattern 语法（`%h` / `%t` / `%r` / `%s` / `%b` / `%D` 这些令牌）与 `condition` 之外的细节见 [Valve](/docs/CS/Framework/Tomcat/Valve.md)。三个边界值得对着 JULI 那半篇读：

- 它没有 formatter。结构化输出换的是 valve 实现（`JsonAccessLogValve`）或改 `pattern`，换日志后端无效；反过来，`logging.properties` 里给 `OneLineFormatter` 配什么，也影响不到访问日志。
- 它逃过了 `AsyncFileHandler` 的丢弃策略：队列满丢日志那套只作用于容器日志，访问日志是同步写（进缓冲区）。
- `%a` 取连接对端地址。前面有代理时要还原客户端 IP，得靠 `RemoteIpValve` 或 pattern 里的 `%{X-Forwarded-For}i`。

## Common Pitfalls

- **`tail -f` 看不到访问日志的最新几行**：`buffered` 默认 `true`，写入先进 128 KB 缓冲；要实时就 `buffered="false"`
- **外部 logrotate 之后磁盘不释放**：`checkExists` 默认 `false`，Tomcat 继续写已被移走的旧 inode；开 `checkExists="true"` 或用 `copytruncate`
- **把 `condition` 当 EL 表达式写**：它取的是 request attribute 的名字，值非空即跳过；写表达式字符串不会报错，只是永远按"属性存在"判定
- **只改 `handlers` 不改 `.handlers`**：各包 logger 的日志去向不变，看着像「配置没生效」
- **用 `-Djava.util.logging.config.file` 指向自定义文件，却忘了 handler 类名要带实例名前缀**：`org.apache.juli.AsyncFileHandler.directory=...` 不报错但也不生效，因为没有实例引用这个 handler
- **`AsyncFileHandler` 队列满时是丢日志，不是反压**：全局 10000 条，默认丢最新一条；「日志少了几行」在日志风暴期间是预期行为
- **把 `AsyncMaxRecordCount` 写进 `logging.properties`**：它只认系统属性，写在配置文件里静默无效
- **应用 redeploy 后 `Metaspace` 不降**：先查是不是自己在 `WEB-INF/lib` 里放了另一份 JULI / 自定义 `LogManager`，把配置钉在了应用 classloader 上
- **改了 `logging.properties` 重启才生效**：`ClassLoaderLogManager` 只在启动与 webapp 加载时读配置，运行期改文件不会被监听

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [ClassLoader](/docs/CS/Framework/Tomcat/ClassLoader.md)
- [Valve](/docs/CS/Framework/Tomcat/Valve.md)
- [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)

## References

- [Logging in Tomcat](https://tomcat.apache.org/tomcat-11.0-doc/logging.html)
- [Apache Tomcat 11.0.26 源码](https://github.com/apache/tomcat/tree/11.0.26)

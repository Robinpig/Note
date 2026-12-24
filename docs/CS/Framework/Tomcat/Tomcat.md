## Introduction

[The Apache Tomcat® software](https://tomcat.apache.org/) 是 Jakarta Servlet、Jakarta Pages（JSP）、Jakarta Expression Language、Jakarta WebSocket、Jakarta Annotations 与 Jakarta Authentication 的开源实现，也是 Jakarta EE 平台上被部署得最多的 Servlet 容器。它同时是两样东西：一套能直接跑 war 的独立服务器，和一套能被 Spring Boot 这类框架嵌进进程的 `Lifecycle` 组件树。

它没有那种「一个魔法优化撑起全部」的叙事。Tomcat 的形状是被一个约束推出来的：**在同一个 JVM 里托管多个互不信任、可以热替换的应用**。下面每条设计选择，都是对这个约束的一次回答。

| 设计 | 带来的直接后果 |
| :-- | :-- |
| `Server → Service → Engine → Host → Context → Wrapper` 的组件树 | 部署就是往树上挂节点：加一个 webapp 不用改一行代码，`server.xml` 与 war 就是全部装配信息 |
| 每层容器一条 `Pipeline`，basic valve 恒在链尾 | 日志、认证、限流、错误页都以 valve 插拔，容器实现本身不动 |
| Connector 只把请求交到 `Adapter` | 换 I/O 模型（NIO/NIO2）、换协议（HTTP/2、WebSocket）都不碰容器；反过来也一样 |
| 每个连接一个 socket 包装、每个请求一个 `Processor` | 协议状态与业务线程解耦——异步只是换线程，不换连接 |
| 每个 webapp 一个 `WebappClassLoader` | 一个 JVM 里多应用的依赖互不干扰；代价是类加载器泄漏面（见 [Object Pools](#object-pools)） |
| 统一 `Lifecycle` 接口 + 状态机 | 组件树按状态递归启停，热部署 = 销毁并重建子树，而不是重启进程 |

> [!NOTE]
> **基线：11.0.26（Tomcat 11，Java 17+，Servlet 6.1 / Pages 4.0 / EL 6.0 / WebSocket 2.2）。** 全子树的源码引证都已按这一版校准：路径相对 `java/` 根、不标行号，默认值取 `conf/` 与源码字段而非旧文档。已经消失或改名的符号（`AbstractJsseEndpoint`、`aprEndpoint`、`prestartminSpareThreads` 之类）集中在 [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) 的 Known drift 表，照旧资料 grep 扑空时先去那里。涉及**历史**的表述（「某版本移除了 X」）按当时版本原样记录，不随基线改写。

读之前先校准几处直觉，每条都在下文或专题页里有出处：

- `maxConnections` 默认 **8192**，不是旧资料里的 10000——那个数是已删除的 APR connector 留下的
- `gracefulStopAwaitMillis` 默认 **0**，即开箱 Tomcat 的「优雅停机」其实**不等**在途请求
- 线程数没到 `maxThreads` 却在排队是**正常**的：`TaskQueue` 要 `getSubmittedCount() > getPoolSizeNoLock()` 才建新线程
- `Context` 启动失败只停在 `FAILED`，不拖垮 Engine——「Tomcat 起来了但某个应用全 404」是应用侧失败，不是容器挂了
- 四层 Valve **不做 URL 映射**，映射早在 `CoyoteAdapter` 里由 `Mapper` 一次算完
- APR native 后端在 **10.1** 就整体下线了，不是 11 才没的；「性能不够就上 APR」的整条建议作废
- 11 里 HTTP/2 的 server push 移除，`PushBuilder` 相关代码与文档一律过期

## Source Baseline

本子树所有源码引证都以这份官方源码树为准，路径口径与默认值的取证方式先在这里说清，后文不再重复：

`E:\Projects\apache-tomcat-11.0.26`

- 版本取自 `build.properties.default`：`version.major=11`、`version.minor=0`、`version.build=26`
- 它是**源码树**而不是发行包：`java/org/apache/{catalina,coyote,jasper,juli,tomcat}`、`conf/`、`modules/jdbc-pool`、`test/` 都在，可以直接 grep 与断点
- 文中路径一律相对 `java/` 根（如 `org/apache/catalina/mapper/Mapper.java`），不写行号；片段为原文摘录，省略处标 `// ...`
- 配置默认值优先取 `conf/` 下的真实文件（`logging.properties`、`web.xml`）与源码字段，取不到才退回官方文档

旧稿里那套 `/tmp/src/tree/tomcat-*-11.0.26/...` 已经废弃——它是某台 Linux 机器上的解包目录，既不可复现也无从核对。换版本时先改这一处，再按 [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) 的「How to re-verify each claim」逐条回源码确认，最后才动正文。

## Quick Start

一个能跑的 Tomcat 只需要 `conf/server.xml` 里的四层结构加一份 war。下面是最小骨架，去掉了一切默认值以外的装饰：

```xml
<Server port="8005" shutdown="SHUTDOWN">
  <Listener className="org.apache.catalina.startup.VersionLoggerListener" />
  <Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" />

  <Service name="Catalina">
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000" maxThreads="200" />
    <Engine name="Catalina" defaultHost="localhost">
      <Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="true" />
    </Engine>
  </Service>
</Server>
```

`protocol="HTTP/1.1"` 在 11 里就映射到 `Http11NioProtocol`（11 的 connector 后端只剩 NIO 与 NIO2，APR native 已在 10.1 下线）；HTTP/2 不走这条 `protocol` 链，它是挂在 connector 上的 `UpgradeProtocol`，见 [Connector](/docs/CS/Framework/Tomcat/Connector.md)。

起停都走 `bin/` 下的脚本，没有「进程内重载配置」这种概念，改 `server.xml` 一律要重启：

```shell
$CATALINA_HOME/bin/version.sh        # 版本、JVM、已加载的服务端信息
$CATALINA_HOME/bin/configtest.sh     # 只校验 server.xml，不起服务；CI 里必跑
$CATALINA_HOME/bin/catalina.sh run   # 前台启动，Ctrl-C 即停
$CATALINA_HOME/bin/shutdown.sh       # 走 8005 关停端口，发 SHUTDOWN
$CATALINA_HOME/bin/setenv.sh         # JAVA_OPTS / CATALINA_OPTS，被 catalina.sh 自动 source
```

Windows 上同一组脚本以 `.bat` 形式提供（`version.bat`、`configtest.bat`、`startup.bat`），参数语义一致；`setenv.bat` 里用 `set CATALINA_OPTS=...`，不是 `export`。

容器里一律用 `catalina.sh run`，不要 `start.sh`：后者会 fork 到后台并把 stdout 重定向进 `logs/catalina.out`，于是 PID 1 变成 shell，编排系统发来的 `SIGTERM` 不会转发给 JVM，停机就变成等超时后被 `SIGKILL`。

骨架立起来之后，应用怎么被放进去（war 探测、展开、描述符合并顺序、绕开 `server.xml` 的内嵌编程入口）见 [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)；这套结构如何被启动与关停、关停顺序为什么是「先 connector 后容器」见 [Start](/docs/CS/Framework/Tomcat/Start.md)。

## Architecture

Catalina 由两半组成：**Connector** 负责把字节变成 `Request`，**Container** 负责把 `Request` 交给某棵树。两半之间只有一条缝——`Adapter`。这条缝值得单独强调，因为「换协议不动容器」的全部依据就在这里。

<div style="text-align: center;">

![Catalina 的两半与 Adapter 缝](./img/tomcat-decomposition.svg)

</div>

<p style="text-align: center;">图 1. Catalina 的两半与 Adapter 缝：三行是「启动链 → 两个模块 → 缝合点」，行内从左到右；第三行那条缝不是可选层，所有请求都得经过它。</p>

> [!TIP]
> Connector 不负责「把请求交给容器」，它只交到 `Adapter`；进了 Engine 之后与 connector 再无关系。

对象归属与两套机制（容器的父子树、组件的生命周期）是两条正交的线：

<div style="text-align: center;">

![Tomcat 的对象归属](./img/tomcat-object-model.svg)

</div>

<p style="text-align: center;">图 2. Tomcat 的对象归属：上下是持有关系，左右是两套机制；两列之间没有箭头，因为它们只在 Adapter 处相遇。最下面那行说明 Mapper 与容器树平行。</p>

### Server and Service

`Server` 是进程里的顶层对象：它持有若干 `Service`，并自己占一个端口（默认 8005）等 `SHUTDOWN` 字符串来触发关停——所以关停端口必须绑定在只有本机能访问的地址上。

`Service` 把**一个 Engine** 和**一组 Connector** 绑在一起。这就是「同一棵容器树同时对外提供 HTTP 与 HTTPS」的实现方式，而不是两个 Engine：

```java
public class StandardService extends LifecycleMBeanBase implements Service {

    protected Connector connectors[] = new Connector[0];

    private Engine engine = null;
}
```

`Service` 层（准确说是 `Server` 层）还挂两个常被忽略的 `<Listener>`，它们解决的问题都不在容器逻辑里，而在 JVM 里：

- `JreMemoryLeakPreventionListener`：趁 Tomcat 自己的类加载器还是 TCCL 时**提前初始化**那些 JRE 单例（`java.awt.Toolkit`、`sun.misc.GC` 之类）。否则第一次加载发生在某个 webapp 的 TCCL 下，那个类加载器就被 JRE 单例永久钉住，热部署几次就是 `OutOfMemoryError: Metaspace`。它顺带关掉 Jar URL 连接缓存，避免 jar 文件被锁住后无法删除。
- `ThreadLocalLeakPreventionListener`：`Context` 停止时让 `Executor` 池里的 worker 线程**逐个退休重建**，把应用留在 `ThreadLocal` 里的引用随线程一起丢掉；正在跑任务的线程要等它回到池里才换（`ThreadPoolExecutor.afterExecute()`）。退休节奏没控好就表现为「热部署后线程号乱跳」，见 [threads](/docs/CS/Framework/Tomcat/threads.md) 的 Thread renewal 一节。

### Container

容器有四个概念层级，每层一个接口、一个 `Standard` 实现，全部继承 `ContainerBase`：

| 容器 | 接口 / 标准实现 | 代表什么 | 边界 |
| :-- | :-- | :-- | :-- |
| Engine | `Engine` / `StandardEngine` | 整个 Catalina servlet 引擎 | 永远是树的顶端，`setParent()` 必须抛 `IllegalArgumentException` |
| Host | `Host` / `StandardHost` | 一个虚拟主机（`ServerName` 的位置） | 子节点通常是一个或多个 Context |
| Context | `Context` / `StandardContext` | 一个 web 应用 | 子节点是 Wrapper；可以没有父节点单独存在 |
| Wrapper | `Wrapper` / `StandardWrapper` | 一个 servlet 定义 | 最低层，`addChild()` 必须抛 `IllegalArgumentException` |

父子关系只有四个方法，`addChild` 的契约是「跨级一律拒绝」：

```java
public interface Container extends Lifecycle {
    void addChild(Container child);

    void removeChild(Container child);

    Container findChild(String name);

    Container[] findChildren();
}
```

两条容易读错的边界：**Engine 不是必需的**——把 Catalina 接到前置 web server（由它决定由哪个 Context 处理）时，Engine 可以省掉，多个虚拟主机才需要它；**Context 的父节点也可以没有**，规范允许一个 Context 独立存在，`Host` 只是最常见的那一种。

<div style="text-align: center;">

![容器四层与各自的约束](./img/tomcat-container-ladder.svg)

</div>

<p style="text-align: center;">图 3. 容器四层与各自的约束：从上到下是「接口 → 基类 → 四个实现 → 两类例外」，最后两行不是容器，而是最容易被误认成容器的东西。</p>

> [!TIP]
> 跨级 addChild 一律抛异常；StandardContext 重写启停且不回调 super，所以它那层的 startStopThreads 实际不起作用。

每个容器除子容器外还挂一组支撑组件：`Loader`（webapp 类加载器）、`Manager`（Session）、`Realm`（认证数据源）、`Resources`（静态资源与 `WEB-INF` 视图）、`Logger`。它们是 `server.xml` / `context.xml` 在部署期决定的，容器只负责按配置装配——这就是「改配置就能改行为」的落点。

父子关系的实现、名字到容器的两套解析（`Mapper` 与 `findChild`）、生命周期递归与 `backgroundProcess()` 的调度拓扑，见 [Container](/docs/CS/Framework/Tomcat/Container.md)。

### Pipeline and Valve

每个容器只有一条 `Pipeline`，里面有一条**恒在链尾**的 basic valve 和任意多条自定义 valve。容器自己不 hard code「收到请求该干什么」，`invoke()` 只是把请求转给 pipeline 的第一个 valve，剩下的由链条推进：

```java
public interface Valve {
    void invoke(Request request, Response response) throws IOException, ServletException;
}
```

valve 和 servlet 的 `Filter` 长得很像（都能改 request/response、都靠「调下一个」推进），但作用域与装配方式完全不同：Filter 由应用的 `web.xml` 声明、只看得到本 Context 的请求；valve 由 `server.xml` 装配、看得到 Engine/Host 层的全量流量，典型用法是访问日志（`AccessLogValve`）、单点登录、限流与卡死检测（`StuckThreadDetectionValve`）。

装配语义（只能插到 basic 之前、没有前插 API）与 30 多个内置 valve 各自解决什么，见 [Valve](/docs/CS/Framework/Tomcat/Valve.md)。

### Hot Deploy and Reload

两种「改完不用重启」的机制，粒度与代价都不同：

| 机制 | 触发方 | 粒度 | 代价 |
| :-- | :-- | :-- | :-- |
| 热加载 reload | `WebappLoader.backgroundProcess()` 发现类文件或 `web.xml` 变化，且 `Context` 的 `reloadable=true` | 整个 Context stop/start，**新建一个 `WebappClassLoader`** | Session 保留（`Manager` 不重建），但类加载器泄漏会累积 |
| 热部署 autoDeploy | `HostConfig.check()` 发现 war 或目录级变化 | 销毁旧 Context、部署新 Context | **Session 全丢**，适合发布而不是开发调试 |

两个前提值得记住：`reload()` 只处理「类文件或 `web.xml` 变了」，`context.xml` 变了它不处理——那必须停掉 Context 重建；热部署的检查是**目录级**的，`HostConfig` 不会去看单个类文件。

`deployApps()` 的固定顺序、`servicedSet` 互斥、war 重新展开的判据，以及 reload 与 redeploy 的精确边界见 [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)；`backgroundProcess()` 的链与 11 里 `bind`/`unbind` 的单参签名见 [memory](/docs/CS/Framework/Tomcat/memory.md)。

## Request Lifecycle

进程与容器回答了「谁在处理」，这一节回答「一个请求怎么走」。下图是主干，每个节点都对应一篇专题页：

<div style="text-align: center;">

![一次请求的三条线程](./img/tomcat-request-flow.svg)

</div>

<p style="text-align: center;">图 4. 一次请求的三条线程：左列自上而下是一条连接的完整生命周期，右列只回答「此刻在哪条线程上」。两者是并行的两个视角，不是两条流程。</p>

1. **accept**：`Acceptor` 线程从 `ServerSocketChannel` 取连接，`setSocketOptions()` 把它包装成 `NioChannel` + `SocketWrapper` 并注册到 `Poller`。能不能收进来由 `maxConnections`（默认 8192，`LimitLatch`）与 `acceptCount`（backlog，默认 100）两道闸决定。→ [Connector](/docs/CS/Framework/Tomcat/Connector.md)

2. **读请求**：`Poller` 就绪后交给 `SocketProcessor`，`Http11Processor` 解析请求行、头与（可能分块的）body。解析限额本身是安全面：`maxHeaderCount`、`maxHttpHeaderSize`、`maxParameterCount`（11 起默认值收紧）。→ [Connector](/docs/CS/Framework/Tomcat/Connector.md)

3. **Adapter 与映射**：`CoyoteAdapter.service()` 是 coyote 与 catalina 的唯一边界。它用 **note 机制**把 `org.apache.coyote.Request` 挂到 `org.apache.catalina.connector.Request` 上，再在 `postParseRequest()` 里由 `Mapper` 一次算完 `Host` / `Context` / `Wrapper` 三级映射。→ [Connector](/docs/CS/Framework/Tomcat/Connector.md)、映射规则与优先级见 [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)

4. **Engine → Host 的 Pipeline**：`getPipeline().getFirst().invoke()` 进入 `StandardEngineValve`，靠 `Mapper` 的结果直接投递到目标 Host；Host 级 valve（访问日志、SSO）在这里生效。→ [Valve](/docs/CS/Framework/Tomcat/Valve.md)

5. **Context**：`StandardContextValve` 先堵住对 `WEB-INF` / `META-INF` 的直接访问，然后进入 Context 的 Pipeline——认证与授权（`Authenticator` + `Realm`）在这条链上，不是 servlet 的事。→ [Security](/docs/CS/Framework/Tomcat/Security.md)

6. **Wrapper 与 Servlet**：`StandardWrapperValve` 从 `StandardWrapper` 分到 servlet 实例，构造 `ApplicationFilterChain`（按 `web.xml` 声明顺序），最后 `servlet.service()`。`load-on-startup` 决定实例是启动时建还是首次请求时建。→ [Container](/docs/CS/Framework/Tomcat/Container.md)

7. **收尾**：正常返回后 `CoyoteAdapter` 调 `finishResponse()` 刷响应，再 `recycle()` 回收 request/response；keep-alive 的连接回到 `Poller` 等下一条请求，异常则先走错误页兜底。→ [ErrorPage](/docs/CS/Framework/Tomcat/ErrorPage.md)

8. **三条旁路**：`Upgrade`（WebSocket 握手成功后 processor 被换掉，之后不再经过容器）、异步 Servlet（`ASYNC_START` 之后不回收对象也不刷响应，容器线程先还回池）、HTTP/2（`UpgradeProtocol` 挂在 connector 上，一条 TCP 承载多 stream）。→ [WebSocket](/docs/CS/Framework/Tomcat/WebSocket.md)、[HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md)

### Async Servlet

异步的意义只有一句：**不换连接，只换线程**。容器线程在 `startAsync()` 后立刻回到池里，业务线程（或 `AsyncContext` 的回调）随后完成响应；socket 还是那条，所以超时、断连、`LimitLatch` 的语义都不变。`CoyoteAdapter` 判断到异步请求就不销毁 `Request`/`Response`，也不把响应刷给浏览器，等到 `complete()` 才走正常收尾。

<div style="text-align: center;">

![异步 Servlet 的线程与对象](./img/tomcat-async.svg)

</div>

<p style="text-align: center;">图 5. 异步 Servlet 的线程与对象：左列是一条异步请求的时间顺序，右列是源码里三个容易漏掉的判断点。</p>

三个容易漏掉的判断点里最隐蔽的一个：`complete()` 返回之后仍可能有一帧数据在途，收尾工作由 `asyncDispatch` 的 `finally` 做，而不是在 `complete()` 里一次清完。

排队、线程回收与虚拟线程的细节见 [threads](/docs/CS/Framework/Tomcat/threads.md)；`Processor` 被升级之后不回池的回收规则见 [memory](/docs/CS/Framework/Tomcat/memory.md)。

### WebSocket

第 8 步里那条 `Upgrade` 旁路值得单独走完，因为它是**唯一一条离开主干之后不再回到容器**的路径：跟 Servlet 不同，每个 WebSocket 连接对应一个 Endpoint 实例，握手阶段还是一次普通 HTTP 请求，识别到 `Upgrade: websocket` 后回 `101`，随后这条连接的 processor 被换成 `UpgradeProcessorInternal`，后续帧直接交给端点，不再经过 Servlet 容器。端点在部署期由 `WsSci`（`ServletContainerInitializer`）扫描发布，升级后的 I/O 绕过 Servlet API，因此与具体的 NIO/NIO2 模型解耦。

握手链、`UpgradeProcessor` 两条路线、帧处理与线程语义、以及 11 里的版本勘误见 [WebSocket](/docs/CS/Framework/Tomcat/WebSocket.md)。

## Beyond the Business Code

主干走完，两条能走到底的旁路（异步换线程、WebSocket 换处理器）也走完了，一条请求在容器里的旅程就结束。剩下四件事的共同点是**都不经过你写的 servlet 代码**：请求可能根本没走到业务逻辑（静态资源）；走到了，容器也会把用户状态留在自己这里（Session）、把痕迹记到自己的日志体系里（Log）、把用过的对象留给下一条请求（Object Pools）。

理解了它们，才算理解了「容器」和「框架」的差别——这四样都是容器替应用兜的。

### Session

`getSession()` 第一次被调用时由 `Manager` 创建 `StandardSession`，服务端生成的 ID 通过 `Set-Cookie: JSESSIONID` 下发。`StandardManager` 负责过期（`maxInactiveInterval`，默认 30 分钟，由 `backgroundProcess()` 周期性扫描，不是每请求检查）与停机持久化——但**11 里 `pathname` 的默认值是 `null`，即默认不落盘**，要跨重启保留 session 必须显式配一个非空路径（相对该 Context 的 `work` 目录）。

跨节点有两条路：容器内置的 `DeltaManager` / `BackupManager` 复制（不依赖任何外部组件，代价是 Java 序列化耦合与广播开销），和外置 Redis 之类的共享存储。生命周期、`Manager` 的层次与持久化格式见 [Session](/docs/CS/Framework/Tomcat/Session.md)；复制拓扑与 tribes 拦截器栈见 [Cluster](/docs/CS/Framework/Tomcat/Cluster.md)。

### Log

Tomcat 自带 JULI（`org.apache.juli`）。它不是「又一个 log4j」，而是**为「一个 JVM 里跑多个 webapp、每个 webapp 要自己的日志配置」这个 JDK 日志系统不支持的问题**打的补丁：门面层（`Log` / `LogFactory`）、按类加载器分桶的管理器（`ClassLoaderLogManager`）、落盘层（`FileHandler` / `AsyncFileHandler` 与四种 formatter）。

三个组成部分为何缺一不可、`logging.properties` 的分层、`swallowOutput` 怎么把应用的 `printStackTrace()` 收进容器日志，见 [Log](/docs/CS/Framework/Tomcat/Log.md)；启动期日志初始化的顺序见 [Start](/docs/CS/Framework/Tomcat/Start.md)。

### Static Resources

`DefaultServlet` 是 `/` 的默认映射，也是第 6 步里那个「最后 `servlet.service()`」的默认实现（servlet 层的完整讲解见 [Servlet](/docs/CS/Framework/Tomcat/Servlet.md)）：条件请求（`If-None-Match` 弱比较、`If-Modified-Since` → 304）、Range、目录列表，以及一层可配置的静态资源缓存（`cachingAllowed` 默认开、`cacheMaxSize` 默认 10240 KB、`cacheTtl` 默认 5000 ms）。缓存挂在 `StandardRoot` 上而不是 servlet 上，所以运行期用 JMX 改就即时生效。

四条条件请求的判定顺序、`cacheObjectMaxSize` 与 `cacheMaxSize` 的联动、以及为什么生产环境通常让前置代理顶住静态流量，见 [Servlet](/docs/CS/Framework/Tomcat/Servlet.md?id=defaultservlet)。

### Object Pools

连接器里有几类高频对象在池化。`NioChannel`、`SocketProcessor`、`PollerEvent` 走 `SynchronizedStack`——一个用普通 `int` 索引加 `synchronized` 方法维护的 `Object[]` 栈，以「只扩容不缩容」换最低的分配与 GC 开销。`Processor` 走的是它的子类 `RecycledProcessors`，多一个 `AtomicInteger` 计数用来执行 `processorCache` 上限（默认 200）。池化粒度是 **Endpoint 局部**而非全局。

池化只解决分配开销，解决不了「引用还在」的泄漏：JRE 单例、线程池 `ThreadLocal`、后台任务都可能把 webapp 的 classloader 钉住。对象复用 / 泄漏防护 / 后台清理这三层治理的源码全貌见 [memory](/docs/CS/Framework/Tomcat/memory.md)。

## Tuning

知道容器在每个请求前后维护什么，才谈得上往哪边推参数。下面按子系统归类，是起点不是教条：

### Connections and Threads

- `maxThreads` 默认 200、`acceptCount` 默认 100：前者是池上限，后者是内核 backlog。连接打满时先 `ss -ltnp` 看 `Recv-Q`，再决定动哪个
- `maxConnections` 默认 8192（`LimitLatch`），与 `maxThreads` 是两层独立的闸门，只调一个不会有用

<div style="text-align: center;">

![一道连接要过三道闸](./img/tomcat-capacity-gates.svg)

</div>

<p style="text-align: center;">图 6. 一道连接要过三道闸：三个数各管一段——acceptCount 是内核队列、maxConnections 是已接受连接上限、maxThreads 是同时干活的线程数。满了之后的后果完全不同，所以「慢」要先分清是连不进来还是进来了不干活。</p>

- `connectionTimeout` 默认 20s，`keepAliveTimeout` 不写就继承它；反代后面建议显式给短值，避免连接堆在 Tomcat 侧
- 虚拟线程：`useVirtualThreads="true"`（Java 21+，10.1.10 起提供 `StandardVirtualThreadExecutor`）会让 `maxThreads`、`TaskQueue`、`maxQueueSize` 全部失效，但 `maxConnections` 与 `LimitLatch` 仍然有效；用 jstack 里的 `-virt-` 线程名确认真的生效

### Shutdown and Release

- `gracefulStopAwaitMillis` 默认 **0**，要做零截断的滚动发布必须显式配
- `executorTerminationTimeoutMillis` 默认 5000，决定关停时等执行器多久
- `threadRenewalDelay` 决定 Context 停止时 worker 退休的铺开节奏，热部署抖动时调它

### Startup Time

- 删掉没用到的 `webapps/`（`docs`、`examples`、`host-manager`、`manager`），每个都要走一遍完整部署链
- 不用 JSP 就关掉 TLD 扫描：`<JarScanner><JarScanFilter defaultTldScan="false"/></JarScanner>`
- 用 JSP 则反过来，只扫确实带 TLD 的包：`tomcat.util.scan.StandardJarScanFilter.jarsToSkip=xxx.jar`
- 熵源改非阻塞：`-Djava.security.egd=file:/dev/./urandom`（`SecureRandom` 卡在 `/dev/random` 时启动会长时间挂住）
- 多应用并行启动只配 `Host` 层的 `startStopThreads`——`StandardContext` 自己那层的同名属性不起作用（见上文 Container）

### Static File Delivery

- 静态文件交给前置代理，Tomcat 只跑动态；必须由 Tomcat 出静态时再调 `cacheMaxSize`（默认 10 MB）与 `cacheTtl`（默认 5 s）

### JVM

- 堆与 Metaspace 分开看：热部署环境下 Metaspace 单调上涨通常不是「堆不够」，而是类加载器没被回收
- `-XX:+HeapDumpOnOutOfMemoryError` 配 `-XX:HeapDumpPath`，容器里要写到挂载卷上，否则 dump 跟着容器一起消失

## Troubleshooting

调优处理的是「还没坏」，这一节处理「已经坏了」。坏在不同层，观测手段完全不同，所以第一步不是看日志，是判断症状属于哪一层：

| 症状 | 先看 | 判据 |
| :-- | :-- | :-- |
| 收不进新连接 | `maxConnections`、`acceptCount`、`ss -ltnp` 的 `Recv-Q` | `Acceptor` 卡在 accept 之外，通常不是 JVM 问题 |
| 连接正常但请求排队、变慢 | `maxThreads` 与 `TaskQueue` 的 `submittedCount` | 线程数没到 `maxThreads` 却排队是正常表现 |
| 个别应用 500/404、其它正常 | `Context` 状态机与 `localhost.<date>.log` | 启动失败停在 `FAILED` 不拖垮 Engine；第一条异常通常不在 `catalina.out` |
| 发布时请求被截断 | `gracefulStopAwaitMillis` | 默认 0，即不等在途请求 |

jstack 里的线程名是最快的判据：`Catalina-exec-N` 是常规工作线程，`Catalina-virt-N` 说明虚拟线程生效（此时池相关参数全部失效）。怀疑请求卡死时挂 `StuckThreadDetectionValve`，它在阈值超时后主动打印堆栈，比等人工 dump 靠谱。

### JMX

排障之前先把 MBean 打开，`bin/setenv.sh` 里加：

```shell
export JAVA_OPTS="${JAVA_OPTS} -Dcom.sun.management.jmxremote"
export JAVA_OPTS="${JAVA_OPTS} -Dcom.sun.management.jmxremote.port=9001"
export JAVA_OPTS="${JAVA_OPTS} -Djava.rmi.server.hostname=x.x.x.x"
export JAVA_OPTS="${JAVA_OPTS} -Dcom.sun.management.jmxremote.ssl=false"
export JAVA_OPTS="${JAVA_OPTS} -Dcom.sun.management.jmxremote.authenticate=false"
```

关掉 `authenticate` 只适合隔离网络里的临时排障——它等于把整个 JVM 交给任何能连上 9001 的人。

**命名规则**：Tomcat 的 ObjectName 是「域 + type + key properties」，容器层级直接编码在 key 里：

```text
Catalina:type=Server
Catalina:type=Service
Catalina:type=Connector,port=8080
Catalina:type=Executor,name=tomcatThreadPool
Catalina:type=Context,host=localhost,context=/app
Catalina:type=Manager,host=localhost,context=/app
Catalina:type=Wrapper,host=localhost,context=/app,name=dispatcher
```

几个容易找错的点：根应用的 `context` 是 `/` 而不是空；`Wrapper` 的 `name` 是 `servlet-name`（`web.xml` 里的那个），不是类名；`Manager` 挂在 Context 下，所以没配 `<Manager>` 时它用的是默认实现，但 MBean 依然在。

指标不在于多，而在于每读一个就知道该去看哪一层：

| 想回答的问题 | MBean type | 关键属性 | 读不懂时对应哪一层 |
| :-- | :-- | :-- | :-- |
| 线程是不是打满了 | `Executor` | `poolSize`、`activeCount`、`largestPoolSize`、`queueSize`、`maxThreads` | Endpoint 与线程池（`threads.md`） |
| 哪个 servlet 在拖 | `Wrapper` | `processingTime`、`maxTime`、`loadTime`、`errorCount`、`countAllocated` | Container 与 Pipeline |
| 会话是不是在涨 | `Manager` | `sessionCounter`、`activeSessions`、`expiredSessions`、`rejectedSessions`、`maxActive` | Session 过期与持久化（`Session.md`） |
| 静态缓存生效了没 | `WebResourceRoot` | `cacheMaxSize`、`cacheObjectMaxSize`、`cacheTtl`、`cacheStrategy` | 资源层（`Servlet.md`） |

三个读数陷阱：

- `processingTime` 是**累计毫秒**，单看没意义，要隔一段时间采两次做差；`maxTime` 是历史峰值且永不回落，重启才会清零；
- `countAllocated` 是「分配出去的请求数」，与 `processingTime` 相除才是平均耗时——直接拿 `processingTime` 除以时间会算出荒谬的数字；
- `activeSessions` 只算还没过期的，`expiredSessions` 只统计被后台线程清理掉的；两者对不上时看 `rejectedSessions`，它统计的是「因为 `maxActiveSessions` 上限而没建成的新会话」。

还有一项**读不到**：QPS 与累计请求数。`Connector` 和 `AbstractProtocol` 都不维护 `requestCount` 这样的计数器，想要请求量只能靠 access log 聚合，或者自己在 filter 里埋点——这也是为什么线上排查通常先看 access log、再看 JMX。

## Common Pitfalls

上面的表是「症状 → 层」的映射，下面这批是「配置 → 反直觉行为」的映射，两者互补：现象归哪层用表查，配置有没有错用清单查。

> [!WARNING]
> 下面每一条都是「配置看起来没问题，但行为与直觉不符」的类型，排查时优先怀疑它们。

1. **线程数没到 `maxThreads` 却在排队**：`TaskQueue.offer()` 只有在 `getSubmittedCount() > getPoolSizeNoLock()` 时才返回 false 触发建线程。队列里有任务不等于要扩池；用 `getActiveCount()` 判断会低估负载、过早入队。
2. **`maxConnections` 是 8192 不是 10000**：10000 属于已删除的 APR connector。改小它不会让线程池变小，只会让连接在 `LimitLatch` 上等。
3. **`gracefulStopAwaitMillis` 默认 0**：滚动发布出现请求截断，先查这个，而不是先怀疑负载均衡。
4. **应用 404/500 往往不是容器挂了**：`StandardContext` 启动失败只停在 `FAILED`，去 `localhost.<date>.log` 找第一条异常，`catalina.out` 里通常只有一条笼统的容器级错误。
5. **热加载与热部署不是一回事**：reload 只重建 `WebappClassLoader`、Session 保留；autoDeploy 销毁整个 Context、Session 全丢。
6. **`reload()` 不处理 `context.xml`**：改了 `context.xml` 必须停掉 Context 重建，否则改动静默不生效。
7. **`StandardContext` 那层的 `startStopThreads` 不起作用**：它重写了启停且不回调 `super`，并行启动只能在 `Host` 层配。
8. **`swallowOutput` 关掉之后应用日志会散掉**：`System.out` / `err` 上的裸打印会绕过 handler 直接进 `catalina.out`，格式与轮转全丢。
9. **`jarsToSkip` 写错会让 JSP 标签库扫不到**：`Unknow tag` / `ClassNotFoundException` 报在 JSP 上，根因却在扫描过滤器；反过来不写又会让启动多等几十秒。
10. **热部署后线程号乱跳不是 bug**：`ThreadLocalLeakPreventionListener` 让 worker 逐个退休重建，节奏由 `threadRenewalDelay` 决定。
11. **APR 的整条建议在 10.1 就作废了**：native 后端下线，`tomcat-native` 相关配置与「上 APR 提升性能」的资料都不要再照抄。
12. **11 里 `bind` / `unbind` 是单参**：老笔记里 `bind(false, null)` 那种双参写法在 11 编译不过；Context 停止时 TCCL 的绑定与恢复见 [memory](/docs/CS/Framework/Tomcat/memory.md)。

## Source Reading and Debugging

踩完这些坑还想追到代码里，入口有两处：**连接器**（`org.apache.coyote` 与 `org.apache.tomcat.util.net`，见 [Connector](/docs/CS/Framework/Tomcat/Connector.md)）与**容器**（`org.apache.catalina.core`，见 [Container](/docs/CS/Framework/Tomcat/Container.md)）。这一节只讲怎么把它跑起来、把断点挂上去。

### Build from Source

```shell
git clone git@github.com:apache/tomcat.git
cd tomcat
git switch 11.0.x                      # 或切到具体 tag：git switch -c 11.0.26 11.0.26

# build.properties：第三方依赖（ECJ、Ant 等）的下载与缓存目录
base.path=/path/to/tomcat-build-libs

ant ide-intellij                       # 生成 IDEA 工程；Eclipse 用 ant ide-eclipse
```

Tomcat 只有 Ant 构建入口，没有 Maven 构建。工程生成后直接跑 `org.apache.catalina.startup.Bootstrap`：工作目录设成 `$CATALINA_HOME`，VM 参数带上 `-Dcatalina.base=... -Dcatalina.home=...`，否则找不到 `conf/` 与 `webapps/`。

### Remote Debugging

```shell
# bin/setenv.sh
export CATALINA_OPTS="${CATALINA_OPTS} -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
```

`suspend=n` 是必须的：写成 `y` 会让进程一启动就挂在那儿等调试器，重启即停机。排障结束立刻摘掉这个参数，它同时是一个对外开放的调试端口。

### In-Process Inspection

- **线程**：`jstack` 里 `Catalina-exec-N` 是工作线程、`Catalina-virt-N` 是虚拟线程；卡死先看这两类，再看 `Poller` 与 `Acceptor`
- **类加载**：`-verbose:class` 太吵；要定位「类从哪个 jar 来的」，用 [ClassLoader](/docs/CS/Framework/Tomcat/ClassLoader.md) 里那套「抛 `ClassNotFoundException` 前打印 classpath」的 debug 开关
- **MBean**：`Connector`、`Executor`、`Context`、`StandardRoot` 都能直接读，比临时加日志快，见上文 [JMX](#jmx)

## New Capabilities Since 10

主干到这里结束，剩下三节都是索引：能力按版本对照（New Capabilities）、生态里的同位置项目（Ecosystem）、以及整棵子树的阅读路线（How to read this subtree）。10.0 之后进场的能力散在各分册里，这里按「从哪版开始能用」列一张表：

| 能力 | 起始版本 | 落点 |
| :-- | :-- | :-- |
| `jakarta.*` 命名空间（不可绕过，无兼容模式） | 10.0 | [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) |
| APR native 后端下线 | 10.1 | [Connector](/docs/CS/Framework/Tomcat/Connector.md) |
| `StandardVirtualThreadExecutor` 虚拟线程执行器（Java 21+） | 10.1.10 | [threads](/docs/CS/Framework/Tomcat/threads.md) |
| SecurityManager 支持整体移除 | 11.0 | [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) |
| HTTP/2 server push 移除（`PushBuilder`） | 11.0 | [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md) |
| `maxParameterCount` 等默认值收紧 | 11.0 | [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) |
| 传输层只剩 JSSE 与 OpenSSL 两条实现路线 | 11.0 | [TLS](/docs/CS/Framework/Tomcat/TLS.md) |
| `RateLimitFilter`（按 remoteAddr 计数的 429 限流） | 11.0 | [Filters](/docs/CS/Framework/Tomcat/Filters.md) |

## Ecosystem

同一个位置上还站着这些容器与网络层，选型与排障时值得对照：

| 项目 | 与 Tomcat 的关系 |
| :-- | :-- |
| [Jetty](/docs/CS/Framework/Jetty/Jetty.md) | 同为 Servlet 容器，12 起按 EE10/EE11 双代次拆模块，嵌入式与海量长连接场景更常见 |
| [Undertow](/docs/CS/Framework/Undertow/Undertow.md) | 基于 XNIO 的非阻塞容器，WildFly 的默认实现，用 handler 链而不是 Pipeline |
| [Netty](/docs/CS/Framework/Netty/Netty.md) | 不是 Servlet 容器：没有 spec 约束，换来极致可控，也换来生态兼容成本 |
| [Spring Boot 内嵌](/docs/CS/Framework/Spring_Boot/Spring_Boot.md) | 把 Tomcat 当库用：`TomcatServletWebServerFactory` 装配同一套 `StandardServer` 树，只是不读 `server.xml` |
| [三容器横向对照](/docs/CS/Framework/Tomcat/compare.md) | 线程模型、Servlet 依赖位置、版本线差异的逐维对比 |

## How to read this subtree

本页讲的是「请求怎么在对象树里流动」，以及容器在请求之外替应用维护了什么。这棵树如何被装配、各子系统各自的机制，分散在下面这些篇里，按因果顺序排列而不是按重要性：

`Connector` 与 `Container` 是同一棵树的两半，两侧都有源码级专篇。请求怎么进来、连接与线程怎么排，是 [Connector](/docs/CS/Framework/Tomcat/Connector.md) 的范围；四件套的父子关系、子容器生命周期如何递归、名字到容器的两套解析、后台处理线程的调度拓扑，是 [Container](/docs/CS/Framework/Tomcat/Container.md) 的范围。紧接着的问题是「请求进了 Context 之后依次经过谁」，那是 [Valve](/docs/CS/Framework/Tomcat/Valve.md) 的范围：Pipeline 的装配语义（只能插到 basic 之前、无前插 API）与 30 多个内置 Valve 各自解决什么。中间还夹着一层容易被跳过的东西——`Mapper` 怎么把 URL 算成 Host / Context / Wrapper 三级映射，规则与优先级见 [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)。

字节进入 connector 之后先过语法层：`HttpParser` 的查表式切分、`MessageBytes` 的三视图、`MimeHeaders` 的定长数组，以及四个上限各自对应的状态码（8KB 头总量与头个数是 400，参数个数会变成 500），见 [Protocol_Parsing](/docs/CS/Framework/Tomcat/Protocol_Parsing.md)。

映射之后是最终的处理者：servlet 从哪来（`web.xml` / 注解 / 编程式三条路）、实例怎么被造与回收、filter 链怎么两遍匹配装起来、forward / include / async 各自改了什么，见 [Servlet](/docs/CS/Framework/Tomcat/Servlet.md)。

filter 链上还站着一批容器自带的现成过滤器——安全响应头、CORS、两套 CSRF、按 IP 的限流、代理后还原真实地址、编码与缓存头。它们默认值各有陷阱、且多数与「排在链的第几位」强相关，见 [Filters](/docs/CS/Framework/Tomcat/Filters.md)。

再往下一层是容器代管的配置面：`java:comp/env` 这棵树什么时候建、`<Resource>` 绑进去的为什么只是一个 `Reference`、全局资源为什么要过 `<ResourceLink>`、`@Resource` 注入为什么会静默失效，见 [Naming](/docs/CS/Framework/Tomcat/Naming.md)。

认证与授权是另一条独立的链，它不由 Valve 驱动而是由 `Authenticator` 与 `Realm` 协作完成，且必须理解 JASPIC 前置与 SSO 的放置位置才能配对，见 [Security](/docs/CS/Framework/Tomcat/Security.md)。它下面一层是传输：APR native 后端已经整体移除、TLS 只剩 JSSE 与 OpenSSL 两条实现路线，多证书与 SNI 的配置模型因此完全变了，见 [TLS](/docs/CS/Framework/Tomcat/TLS.md)。同一层再往上，HTTP/2 在 Tomcat 里不是连接器而是可插拔的 `UpgradeProtocol` 实现，双层并发上限与 push 的移除都在 [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md)。同一层还有一条正在退场的路：把 HTTP 解析外包给前置 httpd 的 AJP——二进制包格式、拉取式的请求体、`END_RESPONSE` 定界，以及认证到底归 httpd 还是归 Tomcat，见 [AJP](/docs/CS/Framework/Tomcat/AJP.md)。

应用怎么被塞进这棵树的（war 探测、描述符合并顺序、内嵌编程入口）见 [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)；进程起来又停不干净的问题见上文 Troubleshooting；从 `Bootstrap` 到 `Lifecycle` 状态机的完整启停链见 [Start](/docs/CS/Framework/Tomcat/Start.md)，而状态迁移白名单、`FAILED` 的两种收场、事件接线这些模板规则在 [Lifecycle](/docs/CS/Framework/Tomcat/Lifecycle.md)；webapp 类加载器的层次与资源加载见 [ClassLoader](/docs/CS/Framework/Tomcat/ClassLoader.md)。

请求路径之外还有几条支线：JSP 从 URL 到 `_jspService` 的运行期编译链（parse / validate / generate / compile / load，以及 `work/` 目录的成因）见 [Jasper](/docs/CS/Framework/Tomcat/Jasper.md)；错误页的三层兜底（应用 `<error-page>` → Context 错误页集合 → `ErrorReportValve` 的默认报告）与 `showServerInfo` 这类信息泄露面见 [ErrorPage](/docs/CS/Framework/Tomcat/ErrorPage.md)；跨节点的 Session 复制（DeltaManager / BackupManager / ReplicatedMap 三种模型与 tribes 拦截器栈）见 [Cluster](/docs/CS/Framework/Tomcat/Cluster.md)；把 HTTP 升级成 WebSocket 的那条独立链见 [WebSocket](/docs/CS/Framework/Tomcat/WebSocket.md)。

「不经过业务代码」的那四件事各有一篇：[Session](/docs/CS/Framework/Tomcat/Session.md) 讲创建、过期、持久化与 `Manager` 层次；[Log](/docs/CS/Framework/Tomcat/Log.md) 讲 JULI 的门面、按类加载器分桶的管理器与异步落盘；[Servlet](/docs/CS/Framework/Tomcat/Servlet.md) 讲 servlet 生命周期、filter 链与静态资源；[memory](/docs/CS/Framework/Tomcat/memory.md) 讲对象池复用、两个泄漏防护监听器与后台清理线程这套横向内存治理。

最后一条必读：全子树的源码引证都已按 11.0.26 校准（口径见上文 Source Baseline），本文出现的类名、字段与默认值都是能直接 grep 到的。反过来，旧资料里那些已经消失的符号，[Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) 的 Known drift 表会告诉你它去哪了、被什么取代。

带着具体目的进来时，不必按上面的因果顺序读，直接走这张表：

| 目的 | 起点 |
| :-- | :-- |
| 第一次把 war 跑起来 | Quick Start → [Deployment](/docs/CS/Framework/Tomcat/Deployment.md) → [Container](/docs/CS/Framework/Tomcat/Container.md) |
| 线上变慢、请求排队 | Tuning → [threads](/docs/CS/Framework/Tomcat/threads.md) → [Connector](/docs/CS/Framework/Tomcat/Connector.md) |
| 线上坏了、发布时请求被截断 | Troubleshooting → Common Pitfalls |
| 认证、TLS、HTTP/2 要改 | [Security](/docs/CS/Framework/Tomcat/Security.md) → [TLS](/docs/CS/Framework/Tomcat/TLS.md) → [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md)
| 在 httpd 后面接 Tomcat、排查 403 | [AJP](/docs/CS/Framework/Tomcat/AJP.md) → [Connector](/docs/CS/Framework/Tomcat/Connector.md) |
| 写 filter / servlet 不生效、异步报 ISE | [Servlet](/docs/CS/Framework/Tomcat/Servlet.md) → [Container](/docs/CS/Framework/Tomcat/Container.md) |
| 安全头 / CSRF / CORS / 限流配了不生效 | [Filters](/docs/CS/Framework/Tomcat/Filters.md) → [Servlet](/docs/CS/Framework/Tomcat/Servlet.md) |
| 数据源 lookup 不到、@Resource 注入为 null | [Naming](/docs/CS/Framework/Tomcat/Naming.md) → [Deployment](/docs/CS/Framework/Tomcat/Deployment.md) |
| 上传报 413 / 大文件被拒后连接被重置 | [Connector](/docs/CS/Framework/Tomcat/Connector.md?id=request-body) → [Servlet](/docs/CS/Framework/Tomcat/Servlet.md) |
| 开了压缩但大 JS/CSS 依然没压 | [Connector](/docs/CS/Framework/Tomcat/Connector.md?id=compression) → [Servlet](/docs/CS/Framework/Tomcat/Servlet.md) |
| 爆破锁不住、被锁得太快 | [Security](/docs/CS/Framework/Tomcat/Security.md?id=stacking-realms) → [Filters](/docs/CS/Framework/Tomcat/Filters.md?id=rate-limiting) |
| 读源码、挂断点 | Source Reading and Debugging → [Connector](/docs/CS/Framework/Tomcat/Connector.md) / [Container](/docs/CS/Framework/Tomcat/Container.md) |
| 400 到底是谁判的、头/参数超限为什么码不一样 | [Protocol_Parsing](/docs/CS/Framework/Tomcat/Protocol_Parsing.md) → [Connector](/docs/CS/Framework/Tomcat/Connector.md?id=request-body) |
| 旧路径要兼容、要按 host 或 URI 改道 | [Valve](/docs/CS/Framework/Tomcat/Valve.md?id=url-rewriting) → [Mapper](/docs/CS/Framework/Tomcat/Mapper.md) |
| 自定义组件报 invalidTransition、组件停了没停干净 | [Lifecycle](/docs/CS/Framework/Tomcat/Lifecycle.md) → [Container](/docs/CS/Framework/Tomcat/Container.md) |
| 启动慢，加几个 jar 就多扫好几秒 | [Deployment](/docs/CS/Framework/Tomcat/Deployment.md?id=jar-scanning-and-what-it-costs) → [Jasper](/docs/CS/Framework/Tomcat/Jasper.md) |
| 集群成员都在、复制却一条不发 | [Cluster](/docs/CS/Framework/Tomcat/Cluster.md?id=member-health-two-views) → [Session](/docs/CS/Framework/Tomcat/Session.md) |
| 改了 tomcat-users.xml 权限没变 | [Security](/docs/CS/Framework/Tomcat/Security.md?id=user-database-the-built-in-account-store) |
| 访问日志延迟几行、logrotate 后磁盘不降 | [Log](/docs/CS/Framework/Tomcat/Log.md?id=file-lifecycle) → [Valve](/docs/CS/Framework/Tomcat/Valve.md) |
| 准备升级版本 | [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md) → [compare](/docs/CS/Framework/Tomcat/compare.md) |

## Links

- [Servlet](/docs/CS/Java/JDK/Servlet.md)
- [HTTP](/docs/CS/CN/HTTP/HTTP.md)
- [TCP](/docs/CS/CN/TCP/TCP.md)
- [Socket](/docs/CS/CN/Socket.md)
- [nginx](/docs/CS/CN/nginx/nginx.md)

## References

1. [Apache Tomcat 11 Documentation](https://tomcat.apache.org/tomcat-11.0-doc/index.html)
2. [Which Version of Apache Tomcat Do You Want?](https://tomcat.apache.org/whichversion.html)
3. [Apache Tomcat 11.0.26 源码](https://github.com/apache/tomcat/tree/11.0.26)
4. [Apache Tomcat Migration Guide](https://tomcat.apache.org/migration.html)
5. [Jakarta Servlet 6.1 Specification](https://jakarta.ee/specifications/servlet/6.1/)
6. [Apache Tomcat Downloads](https://tomcat.apache.org/download.cgi)

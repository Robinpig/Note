## Introduction

`Mapper` 是「URI → Wrapper」的唯一裁决者。一条请求进容器前，`CoyoteAdapter.postParseRequest()` 会调它**一次**，把 Host / Context / Wrapper 三级映射、`servletPath` / `pathInfo`、以及「该不该重定向」全部算完，结果写进 `MappingData`；后面四条 basic valve 只是从这个结果里取下一级容器。

单独给它一页的理由是：Tomcat 上那些看起来「玄学」的行为，出口都在这里——`/foo` 与 `/foo/` 为什么回 302、`index.jsp` 到底进 `JspServlet` 还是 `DefaultServlet`、`/foo/*` 与 `*.jsp` 同时能匹配时谁赢、`pathInfo` 为什么是 `null` 而不是 `""`。而它的全部逻辑只有**七条规则**，读一遍就能自己回答。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

## Object Model

映射表不是一棵按 URI 建的树，而是**三层容器树 + 每层三组有序数组**：

```java
// org/apache/catalina/mapper/Mapper.java
public final class Mapper {

    MappedHost[] hosts = new MappedHost[0];
    private final Map<String, MappedHost> hostAliases = new HashMap<>();
```

- `MappedHost`（含别名表）→ `MappedContext` → `ContextVersion`（一个 Context 的某个版本，热部署时新旧版本并存）→ `MappedWrapper`
- 每个 `ContextVersion` 里放三组数组与两个单独成员：

```java
// org/apache/catalina/mapper/Mapper.java（ContextVersion 内部）
public final MappedWrapper[] exactWrappers;
public final MappedWrapper[] wildcardWrappers;
public final MappedWrapper[] extensionWrappers;
public MappedWrapper defaultWrapper = null;
public final String[] welcomeResources;
```

三组数组都**按名字排序**，查找靠二分：

```java
// org/apache/catalina/mapper/Mapper.java
private static <T> int find(MapElement<T>[] map, CharChunk name) {
    int start = 0;
    int end = map.length - 1;
    ...
    int i = ((start + end) / 2);
    int n = map[i].compareTo(name);
```

这就是为什么映射是**只读快照 + 二分**：请求路径上不做任何字符串拼接或遍历，代价是一次 `compareTo` 序列。`ContextVersion` 的存在让热部署可以「先把新映射表建好，再原子替换」，请求线程不会看到半成品。

## The Seven Rules

规则按顺序试，**命中即停**。源码里这七条是逐条注释标出来的：

```java
// Rule 1 -- Exact Match
MappedWrapper[] exactWrappers = contextVersion.exactWrappers;
internalMapExactWrapper(exactWrappers, path, mappingData);

// Rule 2 -- Prefix Match
MappedWrapper[] wildcardWrappers = contextVersion.wildcardWrappers;
if (mappingData.wrapper == null) {
    internalMapWildcardWrapper(wildcardWrappers, contextVersion.nesting, path, mappingData);
    ...
}

// Rule 3 -- Extension Match
MappedWrapper[] extensionWrappers = contextVersion.extensionWrappers;
if (mappingData.wrapper == null && !checkJspWelcomeFiles) {
    internalMapExtensionWrapper(extensionWrappers, path, mappingData, true);
}

// Rule 4 -- Welcome resources processing for servlets
...
// Rule 7 -- Default servlet
if (mappingData.wrapper == null && !checkJspWelcomeFiles) {
    if (contextVersion.defaultWrapper != null) {
        mappingData.wrapper = contextVersion.defaultWrapper.object;
        ...
        mappingData.matchType = MappingMatch.DEFAULT;
    }
```

七条展开：

| 序 | 规则 | 对应 `url-pattern` | `matchType` |
| :-- | :-- | :-- | :-- |
| 1 | 精确匹配 | `/foo` | `EXACT`；`/` 落 Context 根时是 `CONTEXT_ROOT` |
| 2 | 前缀匹配（通配） | `/foo/*` | `PATH` |
| 3 | 扩展名匹配 | `*.jsp` | `EXTENSION` |
| 4 | welcome 资源：路径以 `/` 结尾时，逐个 welcome 文件试 4a 精确 → 4b 前缀 → 4c 物理文件存在则交 DefaultServlet | — | 继承命中那条 |
| 4 之二 | welcome 第二轮（源码注释叫「a watered down version of rule 4」）：没有物理文件、只靠扩展名映射的 `index.jsf` / `index.do` 在这里命中 | — | `EXTENSION` |
| 7 | 默认 servlet | `/` | `DEFAULT` |

编号从 4 直接跳到 7，因为源码里 Rule 5/6 的注释早已删掉、只剩这两段注释还带着旧编号——读代码时别以为漏了两条。

<div style="text-align: center;">

![七条规则：命中即停的瀑布](./img/mapper-seven-rules.svg)

</div>

<p style="text-align: center;">图 1. 六道闸自上而下，每道未命中才继续往下，右侧是命中后写进 MappingData 的 matchType；最后一层兜底并不保证 200——默认 servlet 找不到文件就是 404。</p>


第 2 条的匹配方式值得单独说：它不是「拿 `/*` 去正则」，而是**把路径按斜杠逐级截短，再二分查一次**：

```java
int pos = find(wrappers, path);
if (pos != -1) {
    while (pos >= 0) {
        if (path.startsWith(wrappers[pos].name)) { ... }
        if (lastSlash == -1) {
            lastSlash = nthSlash(path, nesting + 1);
        } else {
            lastSlash = lastSlash(path);
        }
        path.setEnd(lastSlash);
        pos = find(wrappers, path);
    }
```

于是 `/a/b/c` 会依次问 `/a/b/*`、`/a/*`、`/*`——**层级越深的通配越优先**，这就是 Servlet 规范里「最长路径前缀获胜」的实现方式。

上面讲的是 wrapper 这一层。把镜头拉远，`map()` 进来之后是**三段串联**，每段都用同一套「精确查 → 截短再查」的手法：

```java
// org/apache/catalina/mapper/Mapper.java
private void internalMap(CharChunk host, CharChunk uri, String version, MappingData mappingData) {

    if (mappingData.host != null) {
        throw new IllegalStateException(sm.getString("mapper.alreadyDone", mappingData));
    }

    // Virtual host mapping
    MappedHost mappedHost = exactFindIgnoreCase(hosts, host);
    if (mappedHost == null) {
        int firstDot = host.indexOf('.');
        if (firstDot > -1) {
            ... // 截掉第一段再查，例如 a.b.com -> b.com
            mappedHost = exactFindIgnoreCase(hosts, host);
        }
        if (mappedHost == null) {
            mappedHost = defaultHost;
            if (mappedHost == null) {
                return;
            }
        }
    }
    mappingData.host = mappedHost.object;

    if (uri.isNull()) {
        return;   // 没有 URI 就只映射到 host
    }
    ...
```

### Host: exact, then one-level wildcard, then default

域名的通配只有一层，而且内部表示**不带前导 `*.`**：查 `a.b.com` 失败时把第一段切掉变成 `b.com` 再查一次，仍失败才落 `defaultHost`（`localhost`）。所以 `*.b.com` 匹配 `a.b.com`，但 `*.*.b.com` 这种写法无意义；`defaultHost` 为空时整个映射直接 `return`，连 context 都不查。

### Context: the same trick, one level down

context 用 `find(contexts, uri)` 在前缀有序数组里定位，命中后要满足「名字刚好等于整段」或「后面紧跟 `/`」才算数——否则继续 `setEnd(lastSlash)` 截短重查。找不到且 `contexts[0].name` 为空时落到空名 context（即 `ROOT`）。

### Version and pause are decided before the seven rules

Host 下可以有多版本 context（并行部署）。此时 `mappingData.contexts` 装全部版本对象，`version` 参数能精确命中就命中，**否则取数组最后一个——即最新版本**。接着是暂停判断：

```java
// Wrapper mapping
if (!contextVersion.isPaused()) {
    internalMapWrapper(contextVersion, uri, mappingData);
}
```

paused 的版本**连 wrapper 都不映射**，`mappingData.wrapper` 留空。`CoyoteAdapter` 看到「context 命中但 paused」就走 sleep 重试，细节在 [Container](/docs/CS/Framework/Tomcat/Container.md) 的 pause 一节。

## When the table is rebuilt

读表是只读快照，写表发生在容器启停与动态注册时。中间人只有一个：`MapperListener`（`CAT/mapper/MapperListener.java`），它由 `StandardService` 以 `final` 字段持有：

```java
    protected final MapperListener mapperListener = new MapperListener(this);
```

所以它是 **Service 级**的组件，跟着 Service 启停，不能单独替换——想换映射实现，换的是 `Mapper` 而不是这个监听器。

`startInternal()` 做三件事：找到 `defaultHost`、把自己递归挂到引擎树的每个容器上（`addListeners()` 里对每个容器 `addContainerListener(this)` + `addLifecycleListener(this)`，再递归 `findChildren()`）、把已启动的 Host 逐个注册进表：

```java
        Container[] conHosts = engine.findChildren();
        for (Container conHost : conHosts) {
            Host host = (Host) conHost;
            if (!LifecycleState.NEW.equals(host.getState())) {
                // Registering the host will register the context and wrappers
                registerHost(host);
            }
        }
```

之后每次变化都从两个入口进来，判据都在事件里：

| 入口 | 事件 | 动作 |
| :--- | :--- | :--- |
| `containerEvent` | `Container.ADD_CHILD_EVENT` | 递归给新子树挂监听；若子容器**已经 available**，立刻 `registerHost` / `registerContext` / `registerWrapper` |
| `containerEvent` | `Container.REMOVE_CHILD_EVENT` | 只摘监听，不摘表——表由随后的 `BEFORE_STOP` 事件负责 |
| `containerEvent` | `Host.ADD_ALIAS_EVENT` / `Host.REMOVE_ALIAS_EVENT` | 直接 `mapper.addHostAlias` / `removeHostAlias` |
| `containerEvent` | `Wrapper.ADD_MAPPING_EVENT` | 运行期 `addServletMappingDecoded` 立即 `mapper.addWrapper` |
| `lifecycleEvent` | `Lifecycle.AFTER_START_EVENT` | Wrapper / Context / Host 分别在**父容器已 available** 时注册 |
| `lifecycleEvent` | `Lifecycle.BEFORE_STOP_EVENT` | 对应 unregister |

<div style="text-align: center;">

![映射表的两个事件入口与三级注册](./img/mapper-register-paths.svg)

</div>

<p style="text-align: center;">图 2. 映射表的两个事件入口与三级注册：左侧两类事件汇到 MapperListener，右侧 registerHost 会连带把 Context 与 Wrapper 一次性灌进去；底部是"写加锁、读无锁"的实现方式。</p>

两处判断值得记住，它们解释了「映射表里为什么少了一层」：

- **启动方向是反向的**。子容器自己 `AFTER_START` 时不会立刻进表，而是先问父容器状态——`w.getParent().getState().isAvailable()`、`c.getParent().getState().isAvailable()`。因为父容器没起来时"完整的一层"还不存在，早早注册进去反而会让请求映射到半成品。
- **`ADD_CHILD_EVENT` 是补充路径**。正常流程下子容器会在自己启动完成时被注册，但如果它是**在加入时就已启动**的（运行期动态加 Host、内嵌场景里 `addChild` 一个已 start 的 Context），生命周期事件已经过去了，只能靠这个分支补。

写表这侧不加全局锁，靠「新数组整体替换引用」：`addWrapper()` 在 `context` 上 `synchronized`，然后 `new MappedWrapper[old.length + 1]`、`insertMap`、最后把 `context.wildcardWrappers = newWrappers` 一次性换掉。读路径因此在无锁情况下也只会看到**旧表或新表**，不会看到"数组长度变了但元素还没填"。热部署时新旧两个 `ContextVersion` 并存，也是同一个道理：先把新版本的数组建好，再把 `MappedContext` 里的版本数组换掉。

## MappingData reuse and its traps

`MappingData` 不是每次映射新建的对象，而是 `Request` 的 `final` 字段：

```java
    protected final MappingData mappingData = new MappingData();
```

一个请求一个，活到 `Request.recycle()`。这带来两条硬约束和一处真实风险。

**约束一：一次映射只能填一次。** `internalMap()` 进来先查 `mappingData.host`，非空直接抛：

```java
    if (mappingData.host != null) {
        throw new IllegalStateException(sm.getString("mapper.alreadyDone", mappingData));
    }
```

想重映射必须显式 `recycle()`。在 filter 里自己调 `mapper.map(...)` 做路由实验，最容易踩这个：要么抛 `alreadyDone`，要么悄悄把当前请求的 Host/Context/Wrapper 覆盖掉，后面 `getServletPath()` 全跟着变。

**约束二：请求生命周期内它会被整体清空重算。** `CoyoteAdapter.postParseRequest()` 里有两处主动 `recycle()` + 重映射，都是运行期真实会走到的分支：

- **并行部署的版本重选**：路径命中了某个 Context，但 cookie 里的 session 属于另一个 `ContextVersion`。这时它把 `version` 记下来、`recycle()`、把 `mapRequired` 置真，重新映射到会话所在的版本，同时 `recycleSessionInfo()` 与 `recycleCookieInfo(true)`——因为两个版本的会话配置可能不同。
- **Context 处于 paused**：映射结果此时不可信（部分 Wrapper 还没注册），于是 `Thread.sleep(1000)` 退避、`recycle()`、重来。热部署期间请求变慢、甚至拿到不同的 servlet，源头就是这一段。

因此在 filter 或 listener 里缓存 `request.getServletPath()` / `getPathInfo()` 这类值跨过 forward 或异步边界，是不安全的：值属于"那一刻的映射结果"，不是请求的固有属性。要留证据就用 `DispatcherType` + 当前值一起打日志，而不是留引用。

顺带说清 `recycle()` 清的是什么：`host` / `context` / `contexts` / `wrapper` / `mappingMatch` / `redirectPath` / `wrapperPath` 等字段全部归零或置 null，`pathStart`/`pathEnd` 也复位。所以「清空」不是浅清理，重映射是从头算的。

入口第一段不是防御性编程，而是硬约束：`mappingData.host` 非空就抛 `IllegalStateException`。`MappingData` 在 `CoyoteAdapter` 里跟着 `Request` 复用，**每次映射前必须 `recycle()`**——自己写 filter 里调 `mapper.map()` 做路由实验时最容易踩这个。

## Servlet Path, Path Info and matchType

`pathStart` / `pathEnd` 在映射过程中被反复挪动：**被映射吃掉的那截是 `servletPath`，剩下的进 `pathInfo`**。

| 映射 | 请求 | servletPath | pathInfo |
| :-- | :-- | :-- | :-- |
| `/foo`（精确） | `/foo` | `/foo` | `null` |
| `/foo/*`（前缀） | `/foo/a/b` | `/foo` | `/a/b` |
| `/foo/*`（前缀） | `/foo` | `/foo` | `null` |
| `*.jsp`（扩展名） | `/a/b.jsp` | `/a/b.jsp` | `null` |
| `/`（默认） | `/a.png` | `/a.png` | `null` |

`pathInfo` 为 `null` 还是空串，是很多老框架（Struts 1、Spring 的 `DispatcherServlet` 老版本）行为分叉的地方——规范要求「没有额外路径」时是 `null`，Tomcat 严格照做。

## Redirects the Mapper Decides

两处「补斜杠」的 302 也在这里发出，发生在任何 servlet 被调用之前：

- **Context 根**：请求正好是 Context 路径（`noServletPath`）、且 `mapperContextRootRedirectEnabled` 为 true → 302 到 `/<context>/`
- **目录**：路径不以 `/` 结尾、但物理上是目录，且 `mapperDirectoryRedirectEnabled` 为 true → 302 到 `path/`

源码注释还留了一个性能取舍：**先判断要不要重定向，再 `getResource()`**（BZ 62968），因为目录重定向远比读资源便宜。两个开关默认都是 true，关掉之后 `/foo` 会直接进默认 servlet 而不是跳转，前端路由（history 模式）依赖的正是这个差别。

## Welcome Files Are Resolved Here

上一页 [Servlet](/docs/CS/Framework/Tomcat/Servlet.md?id=welcome-files) 说「welcome 文件不是它挑的」——挑的人就是 Rule 4。三个后果：

- `welcome-file-list` 里的**顺序就是探测顺序**，第一个「有映射或有物理文件」的赢
- 目录下没有命中任何一个 welcome，才落到 Rule 7 的默认 servlet，再由它回 404——所以「配了 `index.html` 却 404」通常是文件不在 `docBase` 里，而不是配置没生效
- 以 `/` 结尾又被 JSP 通配吃掉的路径会**退回重试 welcome**（源码注释点名 Bugzilla 27664），这是 `index.jsp` 能工作的前提

## Common Pitfalls

- **运行期 `addServletMappingDecoded()` 有时生效有时不生效**：它靠 `Wrapper.ADD_MAPPING_EVENT` → `MapperListener.containerEvent` → `mapper.addWrapper` 进表，只在 Wrapper 已注册进 Mapper 后才有效；在 `ServletContextListener` 里做通常可以，在 `Servlet.init()` 里做要看 Context 是否已 available
- **缓存 `getServletPath()` 跨 forward/异步**：`MappingData` 在并行部署版本重选与 paused 退避时会被 `recycle()` 后重算，缓存住的值属于旧映射
- **`/*` 不是「默认 servlet」**：`/*` 是前缀匹配，会吃下所有路径（包括静态资源）；`/` 才是默认 servlet。把 Spring 的 `DispatcherServlet` 映射成 `/*` 然后抱怨静态资源 404，是最常见的一种
- **精确、前缀、扩展名三者有严格优先级**：`/foo/bar.html` 同时能匹配 `/foo/*` 与 `*.html` 时，前缀赢；想让它走扩展名映射，只能改 pattern
- **`/foo` 与 `/foo/*` 是两个 pattern**：只声明前者时，`/foo/bar` 会掉到默认 servlet
- **`pathInfo` 为 `null`**：把 `request.getPathInfo()` 直接 `split("/")` 的代码会 NPE，这在从 Jetty 迁过来时最容易踩
- **映射表是快照，改 `web.xml` 不会立刻生效**：`MapperListener` 在 Context 的 START / STOP 事件上重建；热加载会重建（旧版本短暂并存），热部署则是整表替换
- **不要在 Filter 里随手 `map()`**：`MappingData` 是 request 级复用的对象，自己调一次会覆盖当前请求的映射结果，后续 `getServletPath()` 全跟着变

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Container](/docs/CS/Framework/Tomcat/Container.md)
- [Servlet](/docs/CS/Framework/Tomcat/Servlet.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)

## References

- [Jakarta Servlet 6.1 Specification（12.1 请求映射）](https://jakarta.ee/specifications/servlet/6.1/)
- [The Context Container](https://tomcat.apache.org/tomcat-11.0-doc/config/context.html)
- [Apache Tomcat 11.0.26 源码](https://github.com/apache/tomcat/tree/11.0.26)

## Introduction

Tomcat 里离业务代码最近的一层是 servlet 层：`Mapper` 把 URL 算成一个 `Wrapper`，`Wrapper` 交出 servlet 实例，filter 链把它包起来，最后 `service()` 被调用。对外它只是 Jakarta Servlet 那套接口，对内同时牵着四条线——容器树（放在哪）、生命周期（什么时候造）、IO 与线程（谁在跑）、类加载（用哪个 loader 找类）。

每一层都把复杂度往下一层推：Connector 只管把字节变成 `Request` / `Response`；`Mapper` 只管把路径算成 `Wrapper` 与映射类型；`Wrapper` 只管实例的生死；真正的「请求处理」发生在 filter 链与 `service()` 里。这也解释了为什么「请求进不来」「进来但进错地方」「进来但拿不到参数」这三类问题，落点各不相同。

读法是先看一个 servlet 从哪来，再看它怎么被造出来，然后是它拿到的两样东西（`ServletConfig` 与 `ServletContext`）、包着它的两层（filter 与 listener）、把它支走的三种派发（forward / include / async），最后用 Tomcat 自带的 `DefaultServlet` 当完整样本——它是唯一把六个 HTTP 方法全实现了一遍的 servlet，读完等于看完了一个 servlet 在容器里的整条调用链。

> 源码基准与路径口径同 [Tomcat 枢纽页](/docs/CS/Framework/Tomcat/Tomcat.md)：`E:\Projects\apache-tomcat-11.0.26`，路径相对 `java/` 根，不标行号。

## Where a Servlet Lives

`Wrapper` 是容器树的叶子（`Engine → Host → Context → Wrapper` 的最后一层，见 [Container](/docs/CS/Framework/Tomcat/Container.md)）。它同时是两个东西：**容器**，以及 servlet 拿到的 **`ServletConfig`**：

```java
public class StandardWrapper extends ContainerBase implements ServletConfig, Wrapper, NotificationEmitter {
```

所以 `getServletConfig()` 返回的并不是什么独立对象，而是 Wrapper 自己的 facade：

```java
protected final StandardWrapperFacade facade = new StandardWrapperFacade(this);

private synchronized void initServlet(Servlet servlet) throws ServletException {
    if (instanceInitialized) {
        return;
    }
    try {
        servlet.init(facade);
        instanceInitialized = true;
    }
    ...
}
```

一个 Wrapper 对应一个 servlet 名、一组 init-param、一个实例。它**不持有 URL 映射表**——路径到 Wrapper 的映射算在 `Mapper` 里（见 [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)）。这个分工有个直接后果：运行期改映射不用重建 Wrapper，`MapperListener` 监听 `Wrapper.ADD_MAPPING_EVENT` 增量更新就够了。

### Three Ways to Declare

| 声明方式 | 谁解析 | 生效时机 | 常见坑 |
| :-- | :-- | :-- | :-- |
| `conf/web.xml` | Digester 解析全局描述符，再 merge 进每个 Context | 应用启动 | 改了要重启；优先级最低，应用可覆盖 |
| 应用 `web.xml` | `ContextConfig` | 应用启动 | 写了 `metadata-complete="true"` 会连带关掉注解扫描 |
| `@WebServlet` | `ContextConfig.processAnnotations` | 应用启动的类扫描阶段 | 只扫 `WEB-INF/classes` 与可扫描的 jar |
| `context.addServlet` | `ApplicationContext` | **只能在 `STARTING_PREP` 阶段** | 启动完成后调用直接抛 `IllegalStateException` |

注解这条路的实现链路值得记住：`ContextConfig` 在类扫描阶段把 `@WebServlet` 交给 `processAnnotationWebServlet`，翻译成 `WebXml` 里的 `ServletDef`，最后与 `web.xml` 的声明一起落到 `Wrapper`。而 `WebAnnotationSet` **不负责发现 servlet**，它只给「已经在 `web.xml` 里声明过」的类补注解（init-param、`async-supported` 之类）：

```java
public static void loadApplicationAnnotations(Context context) {
    if (!context.getMetadataComplete()) {
        loadApplicationListenerAnnotations(context);
        loadApplicationFilterAnnotations(context);
        loadApplicationServletAnnotations(context);
    }
}
```

两条路径都受 `metadata-complete` 支配：只要 `web.xml` 或任一 `web-fragment.xml` 声明了它，注解扫描整体跳过——这是「注解写的 servlet 没生效」最常见的根因。

编程式注册的窗口很窄：

```java
private void checkState(String messageKey) {
    if (!context.getState().equals(LifecycleState.STARTING_PREP)) {
        throw new IllegalStateException(sm.getString(messageKey, getContextPath()));
    }
}
```

`STARTING_PREP` 覆盖的正是 SCI 的 `onStartup` 与 listener 的 `contextInitialized` 这段。`DispatcherServlet` 必须靠 `ServletContextInitializer` 或 `ContextLoaderListener` 注册，原因就在这里：再晚一步，`ServletContext` 已经不接受注册了。

## Startup Order

Context 起来时，与 servlet 层相关的六步有严格顺序，中间那几行连着看最有信息量：

```java
// Call ServletContainerInitializers
for (Map.Entry<ServletContainerInitializer,Set<Class<?>>> entry : initializers.entrySet()) {
    try {
        entry.getKey().onStartup(entry.getValue(), getServletContext());
    } catch (ServletException e) {
        log.error(sm.getString("standardContext.sciFail"), e);
        ok = false;
        break;
    }
}

// Configure and call application event listeners
if (ok) {
    if (!listenerStart()) {
        ok = false;
    }
}
```

后面接着是 `filterStart()` 与 `loadOnStartup()`：

```java
// Configure and call application filters
if (ok) {
    if (!filterStart()) {
        ok = false;
    }
}

// Load and initialize all "load on start-up" servlets
if (ok) {
    if (!loadOnStartup(findChildren())) {
        ok = false;
    }
}
```

四步各有各的坑：

- **SCI 早于 listener**：`onStartup` 拿到的 `ServletContext` 已经能注册 servlet / filter / listener，但此时应用的 `contextInitialized` 还没跑。
- **listener 早于 filter**：listener 里如果假设「filter 已 init」会拿到未初始化的对象。
- **filter 在启动时就 init**：不是首次请求才 init。`filterStart()` 遍历 `FilterDef` 建 `ApplicationFilterConfig`，而它的构造器第一件事就是 `getFilter()`：

  ```java
  if (filterDef.getFilter() == null) {
      getFilter();
  } else {
      this.filter = filterDef.getFilter();
      context.getInstanceManager().newInstance(filter);
      initFilter();
  }
  ```

  所以 filter 的 `init()` 抛异常会让整个应用启动失败，而不是等到第一个请求。
- **load-on-startup 按值升序**，用 `TreeMap` 分桶：

  ```java
  TreeMap<Integer,ArrayList<Wrapper>> map = new TreeMap<>();
  for (Container child : children) {
      Wrapper wrapper = (Wrapper) child;
      int loadOnStartup = wrapper.getLoadOnStartup();
      if (loadOnStartup < 0) {
          continue;
      }
      ...
  }
  ```

  值为负表示「懒加载，等第一个请求」。值为 `0` 与正数的差别只在顺序：`0` 组内部按声明序，正数按数字升序。JSP servlet 是个特例——它没配 `load-on-startup` 时 `getLoadOnStartup()` 会返回 `Integer.MAX_VALUE`，因为 JSP 监控 MBean 注册时要用到它的实例，必须最后才加载：

  ```java
  if (isJspServlet && loadOnStartup == -1) {
      return Integer.MAX_VALUE;
  }
  ```

另外注意 `loadOnStartup()` 里的注释：**servlet 初始化失败默认不拖垮应用**，除非配了 `failCtxIfServletStartFails="true"`。这就是「Tomcat 起来了，但某个 servlet 一直 500」的由来。

## Lifecycle

实例的生死全在 `StandardWrapper` 与 `StandardWrapperValve` 这一对里。`allocate()` 是入口：

```java
public Servlet allocate() throws ServletException {

    // If we are currently unloading this servlet, throw an exception
    if (unloading) {
        throw new ServletException(sm.getString("standardWrapper.unloading", getName()));
    }

    boolean newInstance = false;

    // Load and initialize our instance if necessary
    if (instance == null || !instanceInitialized) {
        synchronized (this) {
            if (instance == null) {
                instance = loadServlet();
                newInstance = true;
                countAllocated.incrementAndGet();
            }
            if (!instanceInitialized) {
                initServlet(instance);
            }
        }
    }
    ...
    if (!newInstance) {
        countAllocated.incrementAndGet();
    }
    return instance;
}
```

四条事实：

1. **一个 Wrapper 只有一个实例**，没有实例池。`countAllocated` 只是计数（JMX 里的 `countAllocated`），`deallocate()` 就是把它减一：

   ```java
   public void deallocate(Servlet servlet) throws ServletException {
       countAllocated.decrementAndGet();
   }
   ```

2. `init()` 只跑一次（`instanceInitialized` 挡住重复调用），并发首请求靠 `synchronized` 排队。
3. `unloading` 标记期间再进来会直接抛 `ServletException`，不是返回旧实例。
4. 因此「servlet 是线程安全的」这条要求不是风格问题：同一个实例会被几十上百个线程同时进入。

`loadServlet()` 里还有两处值得知道：实例由 `InstanceManager` 创建（所以 `@Resource`、`@PostConstruct` 才生效），创建前会把 `System.out` 捕获起来（`swallowOutput`），初始化期间业务打印的东西会转进日志而不是控制台。

失败路径更值得记：

```java
public void unavailable(UnavailableException unavailable) {
    getServletContext().log(sm.getString("standardWrapper.unavailable", getName()));
    if (unavailable == null) {
        setAvailable(Long.MAX_VALUE);
    } else if (unavailable.isPermanent()) {
        setAvailable(Long.MAX_VALUE);
    } else {
        int unavailableSeconds = unavailable.getUnavailableSeconds();
        if (unavailableSeconds <= 0) {
            unavailableSeconds = 60; // Arbitrary default
        }
        setAvailable(System.currentTimeMillis() + (unavailableSeconds * 1000L));
    }
}
```

`available` 是个时间戳：小于当前时间即「可用」。永久不可用被编码成 `Long.MAX_VALUE`，临时不可用是 `now + N 秒`，`N` 没给就按 **60 秒**。

然后是最容易被忽略的一段收尾，在 `StandardWrapperValve.invoke()` 的 `finally` 里：

```java
// If this servlet has been marked permanently unavailable,
// unload it and release this instance
try {
    if ((servlet != null) && (wrapper.getAvailable() == Long.MAX_VALUE)) {
        wrapper.unload();
    }
}
```

也就是说：**永久不可用的 servlet 会在本次请求结束时被直接卸掉**。下次请求重新 `loadServlet()` + `init()`，如果 `init()` 又抛永久异常，再卸一次——表现为「每个请求都重新初始化一遍、每个请求都 500」。想修只能改代码或摘掉这个 servlet，靠重启是没用的。

<div style="text-align: center;">

![Context 启动六步与 Wrapper 的五个状态](./img/servlet-lifecycle.svg)

</div>

<p style="text-align: center;">图 1. 左边是 StandardContext 启动时的六步顺序，右边是同一个 Wrapper 在运行期会停留的位置；临时不可用到期会自动回到可用，永久不可用则在请求结束的 finally 里被卸载。</p>

## ServletConfig and Init Params

`ServletConfig` 是「这个 servlet 自己的配置」，`ServletContext` 是「整个应用的配置」，两者别混：

| 能力 | `ServletConfig` | `ServletContext` |
| :-- | :-- | :-- |
| 读配置 | `getInitParameter` / `getInitParameterNames` | 同名方法，但读的是应用的 `<context-param>` |
| 名字 | `getServletName` | 应用上下文路径 |
| 找资源 | — | `getResource` / `getResourceAsStream` / `getMimeType` |
| 注册组件 | — | `addServlet` / `addFilter` / `addListener`（窗口见上） |

`getInitParameter` 找不到返回 `null`（不是空串），所以「默认值」都得自己写。`DefaultServlet` 的十几个开关全是这套机制：`init()` 里逐条读，读不到就用字段默认值。`init-param` 的错误处理分两种：值非法时多数只记日志沿用默认，个别（如 `fileEncoding` 写了个不存在的字符集）直接抛 `ServletException`，应用启动失败。

## ServletContext

实现类是 `ApplicationContext`。最常用的三个能力，实现都不复杂但容易想当然：

```java
public String getMimeType(String file) {
    if (file == null) {
        return null;
    }
    int period = file.lastIndexOf('.');
    if (period < 0) {
        return null;
    }
    String extension = file.substring(period + 1);
    if (extension.isEmpty()) {
        return null;
    }
    return context.findMimeMapping(extension);
}
```

`getMimeType` 只看扩展名（大小写不敏感），查的是 `conf/web.xml` 的 `mime-mapping` 与应用的映射合并结果；参数带路径也只取最后一段。所以「静态文件返回 `application/octet-stream`」基本等价于「`conf/web.xml` 里没这个扩展名」。

`getResource` 走的是 `WebResourceRoot`（`StandardRoot`），能处理 war 内、嵌套 jar 内、`META-INF/resources` 三类来源；`getRealPath` 在 war 与嵌套 jar 场景下返回 `null` 或临时解包目录——**不要用它定位文件**，这是「本地跑得好、部署成 war 就找不到文件」的经典原因。

`ServletContext` 的 attribute 是全应用共享的 `ConcurrentHashMap`，跨 servlet 传对象靠它；但它是 JVM 内共享而不是集群共享，[Cluster](/docs/CS/Framework/Tomcat/Cluster.md) 同步的是 session，不是 attribute。

## Filter Chain

filter 链的装配只有一个入口：`StandardWrapperValve.invoke()` 里那一句

```java
ApplicationFilterChain filterChain = ApplicationFilterFactory.createFilterChain(request, wrapper, servlet);
```

装配规则是**两遍匹配**，顺序固定：

```java
// Add the relevant path-mapped filters to this filter chain
for (FilterMap filterMap : filterMaps) {
    if (!matchDispatcher(filterMap, dispatcher)) {
        continue;
    }
    if (!FilterUtil.matchFiltersURL(filterMap, requestPath)) {
        continue;
    }
    ...
    filterChain.addFilter(filterConfig);
}

// Add filters that match on servlet name second
for (FilterMap filterMap : filterMaps) {
    ...
    if (!matchFiltersServlet(filterMap, servletName)) {
        continue;
    }
    filterChain.addFilter(filterConfig);
}
```

三个后果：

- **URL 匹配的 filter 一律排在 name 匹配的前面**，不管 `web.xml` 里谁先声明。
- 每一遍内部按 `filter-mapping` 的声明序，因此「同一遍里两个 filter 谁先跑」是可预期的。
- 同一个 `ApplicationFilterConfig` 被两次命中只入链一次（`addFilter` 里按引用去重），所以 `/*` 和 `*.do` 同时命中不会让 filter 跑两遍。

URL 匹配本身与 servlet 映射**不是一套规则**：

```java
/*
 * Note: Order does not matter here in terms of specification compliance because this is Filter mapping. If any
 * rule matches then this method returns true. Order would matter if this was Servlet mapping.
 */
```

精确匹配、`/*`、前缀 `/x/*`、扩展名 `*.do`、空串对 `/`，五条规则任意一条命中即算命中，**没有「最长前缀优先」**。而 servlet 映射是另一套（精确 > 前缀 > 扩展 > 默认），细节在 [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)。

链的执行是递归，`pos` 是唯一指针：

```java
public void doFilter(ServletRequest request, ServletResponse response) throws IOException, ServletException {
    // Call the next filter if there is one
    if (pos < n) {
        ApplicationFilterConfig filterConfig = filters[pos++];
        ...
        filter.doFilter(request, response, this);
        return;
    }

    // We fell off the end of the chain -- call the servlet instance
    ...
    servlet.service(request, response);
}
```

所以「filter 里忘了调 `chain.doFilter`」等于把 servlet 整个拦掉，响应通常是一个空 200 ——这类 bug 在生产里的表现就是「接口 200 但没有返回体」。

`dispatcher` 是位掩码，决定「这次派发算不算命中」：

```java
private static boolean matchDispatcher(FilterMap filterMap, DispatcherType type) {
    switch (type) {
        case FORWARD:
            if ((filterMap.getDispatcherMapping() & FilterMap.FORWARD) != 0) {
                return true;
            }
            break;
        ...
```

一个都不声明时只算 `REQUEST`；派发类型取自 `Globals.DISPATCHER_TYPE_ATTR`，由阀门在进入时写入：

```java
MessageBytes requestPathMB = request.getRequestPathMB();
DispatcherType dispatcherType = DispatcherType.REQUEST;
if (request.getDispatcherType() == DispatcherType.ASYNC) {
    dispatcherType = DispatcherType.ASYNC;
}
request.setAttribute(Globals.DISPATCHER_TYPE_ATTR, dispatcherType);
request.setAttribute(Globals.DISPATCHER_REQUEST_PATH_ATTR, requestPathMB);
```

这两个 attribute 也是 filter 匹配的输入：`FilterUtil.getRequestPath()` 读的就是 `DISPATCHER_REQUEST_PATH_ATTR`。**forward 之后匹配的是目标路径**，不是原始 URL ——「给 `/api/*` 配的 filter 在 forward 到 `/jsp/x.jsp` 后不生效」正是这个机制决定的。

<div style="text-align: center;">

![一次请求怎么串起 filter 与 servlet](./img/servlet-request-chain.svg)

</div>

<p style="text-align: center;">图 2. 一次请求在 StandardWrapperValve 里的装配顺序：先拿实例，再两遍匹配建链，递归走到 servlet.service，最后在 finally 里回收。</p>

## Listeners

应用级监听器有八种接口，但只有五类挂在 Context 上（另外三类是 `ServletRequest*` 与 `HttpSession*`，挂在请求 / 会话上）：

| 接口 | 触发点 |
| :-- | :-- |
| `ServletContextListener` | 应用启停 |
| `ServletContextAttributeListener` | `ServletContext` 属性增删改 |
| `ServletRequestListener` | 每个请求进入 / 离开 |
| `ServletRequestAttributeListener` | 请求属性增删改 |
| `HttpSessionListener` / `HttpSessionAttributeListener` | 会话生命周期与属性 |

顺序规则两条，且都容易踩：

- `contextInitialized` 按声明顺序正序执行，`contextDestroyed` **倒序**：`listenerStop()` 里是 `int j = (listeners.length - 1) - i`。所以「先建的资源后释放」这种依赖关系天然成立，但反过来的假设（A 依赖 B 已初始化，却把 A 声明在前面）会在停机时炸。
- listener 里抛异常 → `listenerStart()` 返回 false → Context 停在 `FAILED`，整个应用不可用，且**不会**回滚已经初始化的 listener。

编程式注册还有个限制：`addListener` 不接受 `ServletContextListener`：

```java
if (t instanceof ServletContextListener) {
    throw new IllegalArgumentException(
            sm.getString("applicationContext.addListener.iae.sclNotAllowed", t.getClass().getName()));
}
```

原因很直白——Context 已经过了派发 `contextInitialized` 的阶段，此时加进去也收不到事件。`@WebListener` 与 `web.xml` 声明不受此限，因为它们都在启动前解析。

## Dispatch: forward, include, async

三种派发共用一个类 `ApplicationDispatcher`，差别全在进入时的准备动作。`forward` 先干一件事，且不可商量：

```java
public void forward(ServletRequest request, ServletResponse response) throws ServletException, IOException {
    // Reset any output that has been buffered, but keep headers/cookies
    if (response.isCommitted()) {
        throw new IllegalStateException(sm.getString("applicationDispatcher.forward.ise"));
    }
    response.resetBuffer();
    ...
```

- **响应已提交就不能 forward**，抛 `IllegalStateException`；未提交则清空 body，**头和 cookie 保留**。
- `FORWARD_*` 属性只在第一次写，二次转发不会覆盖原始路径：

  ```java
  if (hrequest.getAttribute(FORWARD_REQUEST_URI) == null) {
      wrequest.setAttribute(FORWARD_REQUEST_URI, hrequest.getRequestURI());
      ...
  }
  ```

- 错误页派发强制 GET，注释写得很明确（`All ERROR dispatches must be GET requests`）：

  ```java
  if (request.getAttribute(ERROR_METHOD) != null) {
      wrequest.setMethod(Method.GET);
  }
  ```

- forward 返回后容器会关掉响应，**之后再写的内容全部丢失且不报错**——「forward 到 jsp 之后又 println 了一段」就是这么消失的。

`include` 相反，它不改状态、不改头，只把目标路径塞进 `INCLUDE_*` 属性：

```java
if (requestURI != null) {
    wrequest.setAttribute(INCLUDE_REQUEST_URI, requestURI);
}
...
wrequest.setAttribute(Globals.DISPATCHER_TYPE_ATTR, DispatcherType.INCLUDE);
wrequest.setAttribute(Globals.DISPATCHER_REQUEST_PATH_ATTR, getCombinedPath());
```

`getRequestURI()` 在被包含页里仍然是**原请求的 URI**，要看真实目标得读 `INCLUDE_REQUEST_URI`；`forward` 正相反，它会把 `getRequestURI()` 改成目标路径，原值留在 `FORWARD_REQUEST_URI`。这条不对称在写日志、做鉴权、拼绝对 URL 时经常被忽略。

`async` 派发是第三个入口，它把 `DispatcherType` 设成 `ASYNC` 并把映射一起带过去：

```java
wrequest.setAttribute(Globals.DISPATCHER_TYPE_ATTR, DispatcherType.ASYNC);
wrequest.setAttribute(Globals.DISPATCHER_REQUEST_PATH_ATTR, getCombinedPath());
wrequest.setAttribute(AsyncContext.ASYNC_MAPPING, hrequest.getHttpServletMapping());
```

三者共同的机制是：**每次派发都重新装配 filter 链**，匹配键是「目标路径 + `DispatcherType`」。所以「forward 之后 filter 没跑第二遍」不是 bug，是那条 filter 没声明 `FORWARD`。

<div style="text-align: center;">

![forward include async 三种派发](./img/servlet-dispatch.svg)

</div>

<p style="text-align: center;">图 3. 同一个 ApplicationDispatcher 的三种用法：forward 换掉整个响应、include 只借一块地方输出、async 把执行挪到别的线程再回来，三列分别是各自的准备动作与坑。</p>

## Async and Non-Blocking

异步的入口是 `Request.startAsync()`，它的前置检查只有一条，但报错信息极其有用：

```java
public AsyncContext startAsync(ServletRequest request, ServletResponse response) {
    if (!isAsyncSupported()) {
        IllegalStateException ise = new IllegalStateException(sm.getString("request.asyncNotSupported"));
        log.warn(sm.getString("coyoteRequest.noAsync", StringUtils.join(getNonAsyncClassNames())), ise);
        throw ise;
    }
    ...
```

`getNonAsyncClassNames()` 会把**所有**不支持异步的参与者点名列出来：servlet 类、链上每一个 `async-supported=false` 的 filter、以及各层 pipeline 里没开异步的 valve。所以遇到 `IllegalStateException` 不用猜，日志里直接写着是谁。

几个默认值：

- 超时时间来自 Connector 的 `asyncTimeout`，默认 **30000 ms**；`startAsync()` 时通过 `context.setTimeout(connector.getAsyncTimeout())` 写进 `AsyncContextImpl`。
- 设 `0` 或负数等于**不限时**（Coyote 只在 `asyncTimeout > 0` 时才计时）。
- 超时之后如果没有任何 listener 调 `dispatch()` 或 `complete()`，最终会落到 Host 的错误页机制上并回 **500**（源码里显式 `setStatus(SC_INTERNAL_SERVER_ERROR)`）；想换成 503 或自定义内容，只能注册 `AsyncListener.onTimeout` 自己收尾。

四个回调的顺序是固定的：`onStartAsync` → `onComplete`，中途出错走 `onError`，超时走 `onTimeout`，`onComplete` 与 `onError` 不会同时出现。`onComplete` 在响应提交之后才触发，所以里面不能再改状态码。

非阻塞 IO 是另一条线：`ServletInputStream.setReadListener()` 只有在 NIO connector 下才有意义，数据到了才回调 `onDataAvailable()`，回调里用 `isReady()` 判断能不能读；容器线程在 `onDataAvailable` 返回后就走了。它解决的是「等慢客户端」占线程的问题，与 `async`（把业务挪到别的线程）是两件事，可以叠加使用——线程模型的细节见 [threads](/docs/CS/Framework/Tomcat/threads.md)。

## Annotation Scanning and SCI

`ServletContainerInitializer` 是「不用 `web.xml` 也能装配应用」的机制。发现方式是最朴素的 `ServiceLoader` 协议：

```java
List<ServletContainerInitializer> detectedScis;
try {
    WebappServiceLoader<ServletContainerInitializer> loader = new WebappServiceLoader<>(context);
    detectedScis = loader.load(ServletContainerInitializer.class);
} catch (IOException ioe) {
    log.error(sm.getString("contextConfig.servletContainerInitializerFail", context.getName()), ioe);
    ok = false;
    return;
}
```

它读的是应用可见的 `META-INF/services/jakarta.servlet.ServletContainerInitializer`，顺序受 `web-fragment` 的 `absolute-ordering` 影响。

`@HandlesTypes` 决定 `onStartup` 的第一个参数给什么：

```java
HandlesTypes ht;
try {
    ht = sci.getClass().getAnnotation(HandlesTypes.class);
} catch (Exception e) {
    ...
}
...
for (Class<?> type : types) {
    if (type.isAnnotation()) {
        handlesTypesAnnotations = true;
    } else {
        handlesTypesNonAnnotations = true;
    }
    typeInitializerMap.computeIfAbsent(type, k -> new HashSet<>()).add(sci);
}
```

两个标记位是性能优化：全是注解类型时，扫描阶段只需看注解索引，不用加载类。整个类扫描因此被拆成「只为 `@HandlesTypes` 服务的最小扫描」与「完整注解扫描」两档——`metadata-complete="true"` 只是关掉后者，前者仍会跑（否则 SCI 就拿不到类了）。

这套机制的现实意义：Spring 的 `SpringServletContainerInitializer` 就靠它在 `web.xml` 全空的情况下注册 `DispatcherServlet`；`WebSocket` 的 `WsSci` 也走同一条路。所以「应用没有 `web.xml`，`DispatcherServlet` 却注册上了」并不是魔法。

## DefaultServlet

`DefaultServlet` 是每个应用的「兜底 servlet」：映射在 `/` 上，把 `docBase` 下的静态文件、目录列表、`WEB-INF` 之外的一切资源变成响应。它也是本层最好的完整样本——六个 HTTP 方法全实现，条件请求、Range、字符集、缓存四套机制全用上。

### Declaration and Parameters

它不在应用里声明，而是全局声明在 `$CATALINA_BASE/conf/web.xml`，所有应用共享同一份：

```xml
<servlet>
    <servlet-name>default</servlet-name>
    <servlet-class>org.apache.catalina.servlets.DefaultServlet</servlet-class>
    <init-param>
        <param-name>listings</param-name>
        <param-value>false</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
    <servlet-name>default</servlet-name>
    <url-pattern>/</url-pattern>
</servlet-mapping>
```

参数的实际影响：

| 参数 | 默认 | 影响 |
| :-- | :-- | :-- |
| `listings` | `false` | 关掉目录列表；打开等于把目录结构直接暴露给爬虫 |
| `readmeFile` | 无 | 目录列表页上追加展示的说明文件 |
| `useAcceptRanges` | `true` | 是否输出 `Accept-Ranges` 并处理 `Range`；**11 里已标 `@Deprecated`**，12 起删掉该参数、行为硬编码为 true |
| `fileEncoding` | JVM 默认编码 | 读文件与读 `readmeFile` 用的字符集，不是响应编码；配成不认识的名字会让 `init()` 抛 `ServletException` |
| `useBomIfPresent` | `true` | 文件带 BOM 时优先按 BOM 解码 |
| `precompressed` | 空（关） | 按 `Accept-Encoding` 优先送同名 `.br` / `.gz` 兄弟文件；11 里才有的行为，开了以后文件发布必须成对 |
| `gzip` | `false` | 8.x 遗留开关，等价于只认 `.gz` 的 `precompressed` |
| `sendfileSize` | `48`（**KB**） | 小于该值不走 `sendfile(2)`；`init()` 里会乘 1024 |
| `readonly` | `true` | 与 `WebResourceRoot.isReadOnly()` 取或，任一为真就禁掉 PUT / DELETE |
| `allowPartialPut` | `true` | 是否接受带 `Content-Range` 的 PUT；关掉后这种请求直接 400 |
| `allowPostAsGet` | `true` | POST 是否当 GET 处理；关掉后直接 POST 变 405，但 forward / include 过来的 POST 仍是 200 |
| `useStrongETags` | `false` | 改为输出强 ETag（默认是 `W/"长度-mtime"` 的弱校验形式） |
| `directoryRedirectStatusCode` | `302` | 目录少尾斜杠时的跳转码，只接受 301 / 302 / 307 / 308 |
| `showServerInfo` | `true` | 目录列表页脚是否打 `Apache Tomcat` 加版本号 |
| `sortListings` | `false` | 是否允许 `?sort=` 排序目录列表 |
| `input` / `output` | `2048` 字节 | 读写缓冲；`init()` 里小于 256 会被抬到 256 |
| `globalXsltFile` / `contextXsltFile` / `localXsltFile` | 无 | 目录列表的自定义 XSLT，优先级 local > context > global |

### Method Matrix

`DefaultServlet` 继承 `HttpServlet`，只重写方法入口与资源处理，分派规则在 `service()` 里改了一处：

```java
protected void service(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
    if (req.getDispatcherType() == DispatcherType.ERROR) {
        doGet(req, resp);
    } else {
        super.service(req, resp);
    }
}
```

ERROR 派发一律按 GET 走，所以错误页指向静态图片时，原始请求即使是 POST 也照样能出图。其余请求交给 `HttpServlet.service` 按 method 分派。

`HEAD` 有个合同规定的例外——平时不写 body，被 `include` 时必须写：

```java
protected void doHead(HttpServletRequest request, HttpServletResponse response)
        throws IOException, ServletException {
    boolean serveContent = DispatcherType.INCLUDE.equals(request.getDispatcherType());
    serveResource(request, response, serveContent, fileEncoding);
}
```

不写 body 的话，被包含页算不出正确的长度。`POST` 则要看开关和 dispatch type 两个维度：

```java
protected void doPost(HttpServletRequest request, HttpServletResponse response)
        throws IOException, ServletException {
    if (allowPostAsGet) {
        doGet(request, response);
    } else {
        switch (request.getDispatcherType()) {
            case ASYNC:
            case REQUEST:
                sendNotAllowed(request, response);
                break;
            case ERROR:
            case FORWARD:
            case INCLUDE:
                doGet(request, response);
                break;
        }
    }
}
```

`OPTIONS` 和 405 共用同一份 Allow：

```java
protected void doOptions(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
    resp.setHeader("Allow", determineMethodsAllowed(req));
}
```

Allow 的拼装顺序固定：`OPTIONS, GET, HEAD`，再按 `allowPostAsGet` 追加 `POST`、按 `isReadOnly()` 追加 `PUT, DELETE`，最后是 connector 打开 `allowTrace` 时的 `TRACE`。

<div style="text-align: center;">

![六种方法各自的闸门与状态码](./img/default-servlet-methods.svg)

</div>

<p style="text-align: center;">图 4. 六种方法各自的闸门与状态码：GET 与 HEAD 共用一条资源路径，POST 的放行取决于开关和 dispatch type，PUT 与 DELETE 先过 readOnly 双闸，最下方那条是 ERROR 派发一律按 GET 走。</p>

### Request Path

`serveResource()` 是静态资源的主函数，顺序是「先判条件、再决定要不要读文件」：

```java
protected void serveResource(HttpServletRequest request,
                               HttpServletResponse response,
                               boolean content,
                               String inputEncoding)
          throws IOException, ServletException {
      // omitted
      // Check if the conditions specified in the optional If headers are
      // satisfied.
      if (resource.isFile()) {
        // Checking If headers
        included = (request.getAttribute(
                RequestDispatcher.INCLUDE_CONTEXT_PATH) != null);
        if (!included && !isError && !checkIfHeaders(request, response, resource)) {
          return;
        }
      }
}
```

条件不满足就直接返回（可能已经写了 304 或 412），连文件都不打开——这是静态服务最容易被忽略的性能细节：**条件请求命中比读文件便宜一个数量级**。

这段之前还有四个出口，状态码各不相同：

- 资源不存在：普通请求回 **404**，而且**先过 `checkIfHeaders` 再发 404**——带 `If-Match` 的 404 会变成 412
- `include` 里资源不存在：按 SRV.9.3 抛 `FileNotFoundException`，不是写 404
- 资源存在但 `canRead()` 为 false：**403**
- 处于 ERROR 派发中：不覆盖状态码，直接沿用 `ERROR_STATUS_CODE`

`Content-Type` 是两级查找：先看 `resource.getMimeType()`，为空再问 `ServletContext.getMimeType()`（也就是 `conf/web.xml` 里那张 `mime-mapping` 表），拿到后**回写进 resource**，同一个扩展名不会重复查。

`precompressed` 命中时补两样东西：`Vary: accept-encoding` 与 `Content-Encoding`；而 `ETag` / `Last-Modified` 用的是**原文件**算出来的值——源码在换资源之前就先取好了，所以压缩版与原文件带着同一个 ETag。

<div style="text-align: center;">

![DefaultServlet 的六道处理](./img/default-servlet-flow.svg)

</div>

<p style="text-align: center;">图 5. 一个静态请求的六道处理：主干是三次判定加一次输出，右侧五格是各判定点的分流出口，任何一个分支都不会再回到主干。</p>

### Conditional Requests

四条判断用 `&&` 串起来，顺序就是短路顺序：

```java
return checkIfMatch(request, response, resource)
        && checkIfModifiedSince(request, response, resource)
        && checkIfNoneMatch(request, response, resource)
        && checkIfUnmodifiedSince(request, response, resource);
```

`If-None-Match` 单独看，因为它决定 304 与 412 的分界：

```java
protected boolean checkIfNoneMatch(HttpServletRequest request, HttpServletResponse response, WebResource resource)
        throws IOException {

    String headerValue = request.getHeader("If-None-Match");
    if (headerValue != null) {

        boolean conditionSatisfied;

        String resourceETag = generateETag(resource);
        if (!headerValue.equals("*")) {
            if (resourceETag == null) {
                conditionSatisfied = false;
            } else {
                // RFC 7232 requires weak comparison for If-None-Match headers
                Boolean matched = EntityTag.compareEntityTag(new StringReader(headerValue), true, resourceETag);
                if (matched == null) {
                    response.sendError(HttpServletResponse.SC_BAD_REQUEST);
                    return false;
                }
                conditionSatisfied = matched.booleanValue();
            }
        } else {
            conditionSatisfied = true;
        }

        if (conditionSatisfied) {
            if ("GET".equals(request.getMethod()) || "HEAD".equals(request.getMethod())) {
                response.setStatus(HttpServletResponse.SC_NOT_MODIFIED);
                response.setHeader("ETag", resourceETag);
            } else {
                response.sendError(HttpServletResponse.SC_PRECONDITION_FAILED);
            }
            return false;
        }
    }
    return true;
}
```

三条结论：`If-None-Match` 用**弱比较**（第二个参数是 `true`）；`GET` / `HEAD` 命中返回 **304 并回带 ETag**，其它方法命中返回 **412**；头写坏了返回 **400**，不是忽略。

另外两条条件头是给写方法准备的，比读方向严：

```java
// RFC 7232 requires strong comparison for If-Match headers
Boolean matched = EntityTag.compareEntityTag(new StringReader(headerValue), false, resourceETag);
```

第二个参数是 `false`，即**强比较**（`If-None-Match` 那边是 `true`）。`*` 只表示「资源存在即可」，但它和其它值混在同一个头里属于语法错误，直接 400。`If-Unmodified-Since` 只看秒：`resourceLastModified >= headerValue + 1000` 就 412；头里给了多个日期时**整条忽略**，不报错。

ETag 本身由资源的最后修改时间与长度生成（弱校验形式），所以「文件内容没变但 `touch` 过」会让 ETag 变化、缓存整体失效——发布流程里用 `rsync -t` 保留 mtime 就是这个原因。

### Range and Partial Content

`Range` 的处理紧跟在条件判断之后，顺序是「先发 `Accept-Ranges`、再解析区间、解析失败就地返回」：

```java
if (!isError) {
    if (useAcceptRanges) {
        // Accept ranges header
        response.setHeader("Accept-Ranges", "bytes");
    }

    // Parse range specifier
    ranges = parseRange(request, response, resource);
    if (ranges == null) {
        return;
    }
    ...
```

`parseRange()` 返回 `null` 表示**已经回了错误**（语法错 → 416），不要当「没有 Range」处理。之后按区间个数分流：

- **单区间**：`206` + `Content-Range: bytes start-end/length`，长度改成区间长度；此时才可能走 `checkSendfile()` 尝试零拷贝
- **多区间**：`multipart/byteranges`，每段自己带 `Content-Range` 头，边界串来自 `mimeSeparation`
- **响应已经写过内容**（`contentWritten > 0`，上游 filter/valve 动过 body）：区间整体降级为 `FULL`，直接回 200 全量——因为此时长度与偏移都不可信

除了这四条主干，还有四种「静默退回全量」的情形：方法不是 `GET`（RFC 9110 只给 GET 定义区间语义）；`isRangeRequestsSupported()` 返回 false（模板方法，默认 true，留给子类）；响应只能拿到 `Writer`（文本文件且 `getOutputStream()` 已抛过 `IllegalStateException`）；输出编码与 `fileEncoding` 不同需要转码。前两种是直接 `FULL`，后两种是算完才降级。真正回错误码的只有语法错与头写坏（400 / 416），其余一律按全量服务。

进到区间计算之前还有两道门：**只有 `GET` 有 Range 语义**（代码注释直接引 RFC 9110 §14.2，其他方法一律 `FULL`），零长度资源也忽略 `Range`。过了这两道门才轮到 `If-Range`，而它比 `If-None-Match` 严格：

```java
// Evaluate If-Range
if (!checkIfRange(request, response, resource)) {
    if (response.isCommitted()) {
        return null;
    }
    // No error but If-Range not satisfied
    return FULL;
}
```

`checkIfRange` 的三条语义：

- **ETag 形式只认强校验**：`W/"..."` 一律判不满足，因为弱 ETag 不足以保证字节区间有效
- **日期形式按秒级容差**：`lastModified >= headerValueTime && < headerValueTime + 1000`
- **多个 `If-Range` 头或格式非法 → 400**，不是忽略

不满足的结果是回 `200` 整份，而不是 `206`——客户端下一次才会重新拉全量，这也是「断点续传偶尔从头开始」的机制来源。

### Sendfile and Large Files

静态大文件的最后一步可能根本不经过用户态：满足条件时，`DefaultServlet` 只是把「文件路径 + 区间」塞进 request attribute，由 connector 刷响应时走 `sendfile(2)` 做零拷贝；否则自己 `copy()` 逐块读。

```java
protected boolean checkSendfile(HttpServletRequest request, HttpServletResponse response, WebResource resource,
        long length, Ranges.Entry range) {
    String canonicalPath;
    if (sendfileSize > 0 && length > sendfileSize &&
            (Boolean.TRUE.equals(request.getAttribute(Globals.SENDFILE_SUPPORTED_ATTR))) &&
            (request.getClass().getName().equals("org.apache.catalina.connector.RequestFacade")) &&
            (response.getClass().getName().equals("org.apache.catalina.connector.ResponseFacade")) &&
            resource.isFile() && ((canonicalPath = resource.getCanonicalPath()) != null)) {
        ...
        return true;
    }
    return false;
}
```

五个条件，各自排除一类情况：

| 条件 | 默认 | 不满足意味着 |
| :-- | :-- | :-- |
| `sendfileSize > 0 && length > sendfileSize` | 48KB（init-param 以 **KB** 计） | 文件太小，不值得一次系统调用 |
| `SENDFILE_SUPPORTED_ATTR` 为 true | 由 connector 设置 | 连接不支持（`useSendfile="false"`、部分 TLS 实现） |
| request 的类是 `RequestFacade` | — | 中间有 Filter 或 Valve 包过 request |
| response 的类是 `ResponseFacade` | — | 同上，包过 response |
| `resource.isFile()` 且能取到 canonicalPath | — | 目录、jar 内资源、路径无法规范化 |

第 3、4 条最容易踩：**只要有一个 filter 包了 request 或 response，sendfile 就静默失效**——功能不受影响、日志里也没有任何提示，只是 CPU 拷贝回来了。所以「加了鉴权 filter 之后 CPU 升高」这类现象，根因可能在这里而不是 filter 本身。

走不了 sendfile 时还有一条近路：资源若已经在静态缓存里（`CachedResource`），`serveResource` 直接 `ostream.write(resource.getContent())`，连输入流都不开。

### Writing PUT and DELETE

闸门只有一句，但它是「或」：

```java
protected boolean isReadOnly() {
    return readOnly || resources.isReadOnly();
}
```

所以只把 init-param 的 `readonly` 改成 false 不够——资源根（`StandardRoot`）自己的只读标记也会拦。`doPut` / `doDelete` 第一件事就是过这道闸，不通过直接 405，并把 Allow 写进响应头。

过了闸之后，PUT 先把 `Content-Range`、`If-Match` / `If-Unmodified-Since` 判完，再落盘：

```java
if (resourceInputStream != null && resources.write(path, resourceInputStream, true)) {
    if (resource.exists()) {
        resp.setStatus(HttpServletResponse.SC_NO_CONTENT);
    } else {
        resp.setStatus(HttpServletResponse.SC_CREATED);
    }
} else {
    resp.sendError(resourceInputStream != null ? HttpServletResponse.SC_CONFLICT :
            HttpServletResponse.SC_BAD_REQUEST);
}
```

四个码对应四种情况：原来就存在 → **204**，新建 → **201**，写盘失败 → **409**，连输入流都没有（头已解析失败）→ **400**。没有「成功就 200」这一档。

部分写是独立逻辑，由 `allowPartialPut`（默认 true）控制：设成 false 时，带 `Content-Range` 的 PUT 直接 400；开着时走 `executePartialPut()`——在 `ServletContext.TEMPDIR` 下建 `put-part-*` 临时文件，把旧内容拷进去，`setLength()` 到总长，`seek()` 到区间起点再写 body；body 超过区间长度抛 `IllegalStateException`（落到 400）。源码注释写得很直白：**不支持同一资源的并发部分更新**。

`DELETE` 更短：不存在 → 404；`resource.delete()` 返回 false → **405**（不是 500，也不是 403）；成功 → 204。

### Directory Listing

目录请求少尾斜杠时先跳转，不直接渲染：

```java
private void doDirectoryRedirect(HttpServletRequest request, HttpServletResponse response) throws IOException {
    StringBuilder location = new StringBuilder(request.getRequestURI());
    location.append('/');
    if (request.getQueryString() != null) {
        location.append('?');
        location.append(request.getQueryString());
    }
    while (location.length() > 1 && location.charAt(1) == '/') {
        location.deleteCharAt(0);
    }
    response.sendRedirect(response.encodeRedirectURL(location.toString()), directoryRedirectStatusCode);
}
```

三个细节：查询串跟着一起跳；`encodeRedirectURL` 会在 cookie 被禁用时把 `jsessionid` 拼进 Location；默认码是 **302**（可配 301 / 307 / 308，配别的值只打日志、不生效）。那个 `deleteCharAt` 循环是防「协议相对跳转」的老补丁。

列表本身先找 XSLT（`localXsltFile` → `contextXsltFile` → `globalXsltFile`），找不到才用 `renderHtml()` 生成内联了 `TomcatCSS` 的 HTML。两个渲染器都会跳过 `WEB-INF` / `META-INF`，所以这两个目录既不出现在列表里，也点不进去——但这是**列表过滤**，不是访问控制（访问控制见 `StandardContextValve`）。

三个要盯的参数：`listings` 默认 false，关着时目录请求是 **404** 不是 403；`showServerInfo` 默认 **true**，页脚直接打 `Apache Tomcat` 加版本号；`sortListings` / `sortDirectoriesFirst` 默认都关，`?sort=` 只有在开了之后才有意义。

### Welcome Files

访问 `/app/` 这种目录路径时，**挑 welcome 文件的不是 `DefaultServlet`，是 `Mapper`**（规则细节见 [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)）。`Context` 的 `welcome-file-list`（默认 `index.html` / `index.htm` / `index.jsp`）在映射阶段被逐个探测，命中就内部转成对具体资源的请求，`DefaultServlet` 收到的已经是最终路径。

这条分工解释了两类现象：

- 目录里没有 welcome 文件、且 `listings=false`：请求走到 `DefaultServlet` 的目录分支，返回 `404`（不是 403）；打开 `listings` 才会出现目录列表页
- welcome 文件存在但被 `security-constraint` 挡掉：探测发生在映射阶段，认证还没执行，因此看不到「先认证再选 welcome」的顺序——受限目录的 welcome 文件必须自己也在约束里

### Charset and Conversion

`fileEncoding` 管的不是响应编码，而是**读文件**（含目录列表里读 `readmeFile`）：

```java
fileEncoding = getServletConfig().getInitParameter("fileEncoding");
if (fileEncoding == null) {
    fileEncodingCharset = Charset.defaultCharset();
    fileEncoding = fileEncodingCharset.name();
}
```

不配就是 JVM 默认编码——Linux 上通常是 UTF-8，但那是环境决定的，不是规范保证。`useBomIfPresent`（默认 true）决定文件带 BOM 时听谁的：有 BOM 就按 BOM 解。

真正影响响应的是转换：应用若显式设了响应编码、且与 `fileEncoding` 不同，文本就要转码，字节数随之与文件长度不一致，于是区间整体降级：

```java
if (!usingPrecompressedVersion && isText(contentType) && outputEncodingSpecified &&
        !charset.equals(fileEncodingCharset)) {
    conversionRequired = true;
    // Conversion often results fewer/more/different bytes.
    // That does not play nicely with range requests.
    ranges = FULL;
} else {
    conversionRequired = false;
}
```

缓冲也在这里定：`input` / `output` 默认各 2048 字节，`init()` 里小于 256 会被抬到 256，拷贝块固定 4096。

### Static Resource Cache

缓存的归属是 `StandardRoot`（`WebResourceRoot` 的标准实现），不是 servlet：

```java
public class StandardRoot extends LifecycleMBeanBase implements WebResourceRoot {
  protected WebResource getResource(String path, boolean validate,
                                    boolean useClassLoaderResources) {
    if (validate) {
      path = validate(path);
    }

    if (isCachingAllowed()) {
      return cache.getResource(path, useClassLoaderResources);
    } else {
      return getResourceInternal(path, useClassLoaderResources);
    }
  }
}
```

参数与语义：

| 属性 | 默认 | 说明 |
| :-- | :-- | :-- |
| `cachingAllowed` | `true` | 关掉会**清空已在缓存里的条目**，不是停止新增 |
| `cacheMaxSize` | `10240`（KB） | 缓存上限；变小后按 TTL 逐步收敛，不会立刻清空 |
| `cacheTtl` | `5000`（ms） | 条目缓存时长；条目继承入缓存时的 TTL，之后改属性对它无效 |
| `cacheObjectMaxSize` | `cacheMaxSize / 20` | 单个对象上限，自动被压到不超过 `cacheMaxSize / 20` |

三个都可以在运行期用 JMX 改，这是「改完立刻生效」而不是「改完要重启」的少数配置之一。

## Common Pitfalls

- **一个 servlet 只有一个实例**：字段共享、方法并发进入，任何可变字段都是共享状态；需要每请求状态就放 request 或 ThreadLocal，别放 servlet 字段
- **`init()` 只跑一次且早于首个请求**：`load-on-startup` 配了就在启动时跑，没配就在首个请求的 `allocate()` 里跑；`init()` 抛异常后按临时 / 永久两种方式标记不可用，永久的那种会在请求结束时被直接 `unload`
- **编程式注册只在 `STARTING_PREP` 有效**：`context.addServlet` / `addFilter` / `addListener` 过了这个阶段一律 `IllegalStateException`，`ServletContextListener` 甚至不允许编程式添加
- **filter 的 `init()` 发生在 Context 启动时**：不是首次请求；`init()` 抛异常等于应用起不来
- **filter 必须调 `chain.doFilter`**：忘了调就是「200 空响应」，日志里什么都没有
- **filter 匹配不讲优先级**：URL 与 servlet-name 两遍匹配，第一遍全排前面；同一遍内按声明序；同一条 filter 重复命中只入链一次
- **`dispatcher` 不写等于只算 REQUEST**：forward / include / async / error 都要显式声明，否则目标 servlet 上这层 filter 直接不跑
- **`startAsync()` 抛 ISE 时先看日志**：Tomcat 会把 servlet、filter、valve 里所有不支持异步的类名一起打出来，不用猜
- **`getRealPath` 在 war 里不可靠**：war 未解包或资源在嵌套 jar 时返回 `null`，定位文件用 `getResourceAsStream`
- **`listings` 保持关闭**：打开它等于把目录结构交给爬虫；目录命中但 `listings=false` 时返回的是 **404 而不是 403**，别按 403 去查权限
- **`readOnly` 默认 `true`，且与 `WebResourceRoot.isReadOnly()` 取或**：想用 `PUT` / `DELETE` 改静态文件，光改 `readonly` 参数不够，资源根只读时会继续拒绝；其余非 `GET` / `HEAD` 方法直接 405
- **`allowPostAsGet` 默认 `true`**：`POST` 到静态路径会被当 `GET` 处理并正常返回 200，CSRF 扫描器会把它报成「方法未限制」，这是默认行为不是漏洞
- **`sendfileSize` 以 KB 计**：init-param 的值会乘 1024 再用，写 `48` 表示 48 KB；写 `49152` 等于永不触发零拷贝
- **`precompressed` 打开后文件必须成对发布**：客户端 `Accept-Encoding` 命中 `.br` / `.gz` 时直接送压缩版；只更新原文件、忘了兄弟文件，会出现「刷新没变化」的假象
- **`WEB-INF` / `META-INF` 只有一道闸**：直接访问是 `StandardContextValve` 拦的（404）；`DefaultServlet` 只在**目录列表**里跳过这两个名字，并不做访问检查。把 default servlet 映射到子路径（如 `/static/*`）或换掉 valve 时，这两个目录的可见性要自己重审一遍
- **不要用 ETag 做跨节点缓存一致性**：弱 ETag 只表达「语义等价」，由 mtime 与长度算出；多台机器上的文件时间不可能天然一致，前置缓存必须按节点维度配置
- **静态流量前置**：`DefaultServlet` 能干完的活前置代理都能干，但每字节都要穿一次 servlet 容器；把静态交给前置代理、Tomcat 只跑动态，是最省事的一刀

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Container](/docs/CS/Framework/Tomcat/Container.md)
- [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)
- [threads](/docs/CS/Framework/Tomcat/threads.md)
- [Valve](/docs/CS/Framework/Tomcat/Valve.md)

## References

- [Jakarta Servlet 6.1 Specification](https://jakarta.ee/specifications/servlet/6.1/)
- [Default Servlet Reference](https://tomcat.apache.org/tomcat-11.0-doc/default-servlet.html)
- [The Context Container](https://tomcat.apache.org/tomcat-11.0-doc/config/context.html)
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)

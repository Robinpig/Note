## Introduction

`org.apache.catalina.filters` 是 Tomcat 自带的一批现成过滤器。它们有一个容易被忽略的特征：**不参与容器内核的运行**，而是和业务自己写的 filter 一样，通过 `web.xml` / 注解 / `Context` 的 `FilterDef` 注册，最终由 `StandardWrapperValve` 装配进 `ApplicationFilterChain` 才生效。也就是说，这一包代码回答的是「应用侧缺什么，容器顺手给了什么」，而不是「请求怎么进 Tomcat」。

由此带来三个必须先讲清的前提，后面每一节都依赖它们：

1. **位置**：filter 站在 Valve 流水线之后、servlet 之前，看到的是 Servlet API 抽象过的请求，不是 coyote 层的 `Request`。想改协议层行为（连接、超时、TLS），filter 无能为力，那是 [Connector](/docs/CS/Framework/Tomcat/Connector.md) 与 Valve 的范围。
2. **装配**：声明顺序就是执行顺序，`@WebFilter` 与 `web.xml` 的相对顺序由描述符合并规则决定；一个 filter 想参与 forward / include / error / async 的内部派发，必须在 `FilterMap` 里声明对应 dispatcher。机制在 [Servlet](/docs/CS/Framework/Tomcat/Servlet.md) 的 Filter Chain 一节。
3. **默认值**：这批 filter 的默认值不是「保守」的，而是「打开但不生效」或「打开即生效」两种极端并存——`HttpHeaderSecurityFilter` 默认就发 `X-Frame-Options: DENY`，而 `hstsMaxAgeSeconds` 默认 `0` 等于没开 HSTS；`CsrfPreventionFilter` 默认 `enforce=true`，配错一个 entry point 就是整站 403。用之前逐条对默认值，是这个包唯一的学习成本。

<div style="text-align: center;">

![filter 在请求链上的位置](./img/filter-position.svg)

</div>

<p style="text-align: center;">图 1. filter 站在 Valve 之后、servlet 之前：Valve 每层容器各有一个 basic，filter 链由 StandardWrapperValve 现装现用；右下四组是这一包代码的实际分工。</p>

## Where Filters Run

### Filter and Valve

两者最容易被混为一谈，区别在**归属和可见性**：

| | Valve | Filter |
| :-- | :-- | :-- |
| 装配者 | `StandardPipeline`，随容器启动一次性装好 | `StandardWrapperValve` 每次进入 Wrapper 时装配 |
| 看到什么 | coyote `Request` / `Response` + Catalina 内部对象 | `HttpServletRequest` / `HttpServletResponse` |
| 能否跨应用 | 能（Host / Engine 级 Valve 对所有 Context 生效） | 不能（filter 属于某个 Context 的某个 Wrapper 或 `/*`） |
| 典型用途 | 访问日志、RemoteIp、错误页兜底、单点登录 | 业务前置、安全头、编码、CSRF、限流 |

一个请求在一次完整的内部派发（forward / include / error / async）中，**Valve 会随派发重新进入一次管线**，filter 链同样会被重新装配——所以 `RequestDispatcher.forward` 之后，声明了 `FORWARD` 的 filter 会再跑一遍，而只声明 `REQUEST` 的不会。这是「filter 里做幂等判断」和「forward 之后安全头还在不在」两类问题的根。

### Declaration and Order

三种声明方式的差别只在**注册时机**，装配结果一样：

```xml
<!-- conf/web.xml 或应用的 WEB-INF/web.xml -->
<filter>
  <filter-name>httpHeaderSecurity</filter-name>
  <filter-class>org.apache.catalina.filters.HttpHeaderSecurityFilter</filter-class>
  <async-supported>true</async-supported>
  <init-param>
    <param-name>hstsMaxAgeSeconds</param-name>
    <param-value>31536000</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>httpHeaderSecurity</filter-name>
  <url-pattern>/*</url-pattern>
  <dispatcher>REQUEST</dispatcher>
</filter-mapping>
```

三点值得记住：

- **filter 的 `init()` 发生在 `filterStart()`，即 Context 启动期**，不是首请求。所以 `HttpHeaderSecurityFilter` 的 init 校验失败会让 Context 起不来（它的 `isConfigProblemFatal()` 返回 `true`），而不是等到第一个用户访问才 500。
- **`async-supported` 是链上的「与」**：`Request.startAsync()` 会收集 wrapper 的 servletClass、当前链上每个 filter、各层 pipeline 的 valve，任何一处没声明 async 就抛 `IllegalStateException`。这条链上多一个第三方 filter，异步就可能整体不可用。
- **`<dispatcher>` 缺省只算 `REQUEST`**。只在容器内部派发时才会走到的 filter（例如 error page 上加安全头），必须显式写 `ERROR`，否则错误页裸奔。

## Response Header Security

`HttpHeaderSecurityFilter` 一次干三件事：HSTS、防点击劫持、禁 MIME 嗅探。它的价值在于默认值就是「能用的安全基线」，但默认值里藏了两个反直觉的点。

| init-param | 默认值 | 说明 |
| :-- | :-- | :-- |
| `hstsEnabled` | `true` | 是否处理 HSTS |
| `hstsMaxAgeSeconds` | `0` | 拼进 `max-age=`，默认 0 等于让浏览器立刻忘掉策略 |
| `hstsIncludeSubDomains` | `false` | 追加 `;includeSubDomains` |
| `hstsPreload` | `false` | 追加 `;preload`（进浏览器预置列表的前置条件） |
| `antiClickJackingEnabled` | `true` | 是否发 `X-Frame-Options` |
| `antiClickJackingOption` | `DENY` | 取值 `DENY` / `SAMEORIGIN` / `ALLOW-FROM` |
| `antiClickJackingUri` | 无 | 仅 `ALLOW-FROM` 必填，缺失时 init 直接抛 `IllegalArgumentException` |
| `blockContentTypeSniffingEnabled` | `true` | 发 `X-Content-Type-Options: nosniff` |

头值在 `init()` 里一次拼好，`doFilter()` 里只做判断和写入：

```java
// java/org/apache/catalina/filters/HttpHeaderSecurityFilter.java
StringBuilder hstsValue = new StringBuilder("max-age=");
hstsValue.append(hstsMaxAgeSeconds);
if (hstsIncludeSubDomains) {
    hstsValue.append(";includeSubDomains");
}
if (hstsPreload) {
    hstsValue.append(";preload");
}
hstsHeaderValue = hstsValue.toString();
```

```java
// java/org/apache/catalina/filters/HttpHeaderSecurityFilter.java
if (hstsEnabled && request.isSecure()) {
    httpResponse.setHeader(HSTS_HEADER_NAME, hstsHeaderValue);
}
if (antiClickJackingEnabled) {
    httpResponse.setHeader(ANTI_CLICK_JACKING_HEADER_NAME, antiClickJackingHeaderValue);
}
if (blockContentTypeSniffingEnabled) {
    httpResponse.setHeader(BLOCK_CONTENT_TYPE_SNIFFING_HEADER_NAME,
            BLOCK_CONTENT_TYPE_SNIFFING_HEADER_VALUE);
}
```

两个反直觉点：

- **`hstsEnabled=true` 不等于 HSTS 生效**。HSTS 头只在 `request.isSecure()` 为真时发；TLS 终止在 nginx 且没有把 `X-Forwarded-Proto` 转成 `request.isSecure()` 的链路里，这个头永远发不出去。同时 `hstsMaxAgeSeconds` 默认 0，就算发出去也是 `max-age=0`，语义是「撤销此前的 HSTS 策略」。要真开，必须显式给一个正数。
- **`X-Frame-Options` 是「先发后判」**。`doFilter` 开头先检查 `response.isCommitted()`，已提交就抛 `ServletException`——这意味着这个 filter 必须排在链的最前面，任何提前 flush 的 filter 都会把它变成运行时异常。

`ALLOW-FROM` 已被主流浏览器弃用，用 `SAMEORIGIN` 或直接 `DENY` 更实际；需要按路径精细控制的场景，`X-Frame-Options` 本身也表达不了，那是 CSP `frame-ancestors` 的活。

## CORS

`CorsFilter` 是这一包里唯一实现完整预检流程的组件。它按 `Origin` / `Access-Control-Request-Method` 把请求分成 `SIMPLE`、`PRE_FLIGHT`、`NOT_CORS`、`INVALID_CORS` 四类，预检请求**在 filter 里直接结束，不往下传**：

| init-param | 默认值 | 说明 |
| :-- | :-- | :-- |
| `cors.allowed.origins` | 空 | `*` 表示任意源；为空则任何跨域都不放行 |
| `cors.allowed.methods` | `GET,POST,HEAD,OPTIONS` | 预检里 `Access-Control-Request-Method` 必须在此集合 |
| `cors.allowed.headers` | `Origin,Accept,X-Requested-With,Content-Type,Access-Control-Request-Method,Access-Control-Request-Headers` | 预检允许的请求头 |
| `cors.exposed.headers` | 空 | 浏览器可读的响应头，默认一个都不暴露 |
| `cors.support.credentials` | `false` | 为真时才回 `Access-Control-Allow-Credentials: true` |
| `cors.preflight.maxage` | `1800` | 预检结果缓存秒数 |
| `cors.request.decorate` | `true` | 是否把 CORS 判定结果挂到 request attribute |

```java
// java/org/apache/catalina/filters/CorsFilter.java
addStandardHeaders(request, response);

// Do not forward the request down the filter chain.
```

参数名是**点号分层**的（`cors.allowed.origins`），不是老式 `corsAllowOrigin`；照后者配不会报错，只会静默不生效——这是这一包最常见的「配了没用」之一。另外 `cors.allowed.origins` 留空时，同源请求（`NOT_CORS`）照常放行，跨域一律判为 `INVALID_CORS`，所以「只想放开某个前端域名」必须显式写全。

需要说明的是，`CorsFilter` 只做「谁可以读这个响应」的协商，不承担鉴权；带 cookie 的跨域请求在 `support.credentials=true` 时，`allowed.origins` 不能写 `*`，否则浏览器侧直接拒绝。

## CSRF Protection

这一包给了两个 CSRF 实现，按应用形态二选一：表单/整页应用用 `CsrfPreventionFilter`，前后端分离的 REST 接口用 `RestCsrfPreventionFilter`。

### Nonce Lifecycle

`CsrfPreventionFilter` 的思路不是校验 token 与 session 是否一致，而是**把 nonce 当成一次性通行证**：进入页面时发一个，提交时带回来，校验通过后作废并换新。

<div style="text-align: center;">

![CSRF nonce 的生命周期](./img/csrf-nonce.svg)

</div>

<p style="text-align: center;">图 2. nonce 从发出到轮换的闭环：check 只对「非 GET」无条件生效，GET 只对 entry point 与静态后缀豁免，页面里的链接必须经 encodeURL 才会被追加 nonce。</p>

关键实现分三段：

```java
// java/org/apache/catalina/filters/CsrfPreventionFilter.java
protected boolean skipNonceCheck(HttpServletRequest request) {
    if (!Method.GET.equals(request.getMethod())) {
        return false;
    }
    String requestedPath = getRequestedPath(request);
    if (entryPoints.contains(requestedPath)) {
        return true;
    }
    ...
}
```

```java
// java/org/apache/catalina/filters/CsrfPreventionFilter.java
} else if (!nonceCache.contains(previousNonce)) {
    if (enforce(req, requestedPath)) {
        res.sendError(getDenyStatus());
        return;
    }
}
```

```java
// java/org/apache/catalina/filters/CsrfPreventionFilter.java
String newNonce = generateNonce(req);
nonceCache.add(newNonce);
request.setAttribute(Constants.CSRF_NONCE_REQUEST_ATTR_NAME, newNonce);
wResponse = new CsrfResponseWrapper(req, res, nonceRequestParameterName, newNonce, noNoncePredicates);
```

参数与默认值：

| init-param | 默认值 | 说明 |
| :-- | :-- | :-- |
| `entryPoints` | 空 | 免检的 GET 路径（通常是首页、登录页），必须逐个列 |
| `nonceCacheSize` | `5` | 每个 session 保留的 nonce 个数，等于「同时可用的页面数」 |
| `nonceRequestParameterName` | `org.apache.catalina.filters.CSRF_NONCE` | 请求参数名 |
| `randomClass` | `java.security.SecureRandom` | 生成 nonce 用的随机源 |
| `denyStatus` | `403` | 拒绝时返回的状态码 |
| `enforce` | `true` | 为 `false` 时只打 trace 日志、不拦请求（灰度观察用） |
| `noNoncePatterns` | `*.css, *.js, *.gif, *.png, *.jpg, *.svg, *.ico, *.jpeg, *.mjs` | 免追加 nonce 的静态资源后缀 |

四个必须知道的后果：

1. **只有 GET 能免检**，而且只在 entry point 或命中 `noNoncePatterns` 时免检。直接收藏一个内页 URL 打开会 403——这不是 bug，是「没有 nonce 的入口」被设计成必须显式登记。
2. **nonce 靠 `encodeURL` 追加**。`CsrfResponseWrapper` 只重写 `encodeURL` / `encodeRedirectURL`，JSP 的 `<c:url>`、`response.encodeURL()`、Spring 的 `url` 标签会拿到 nonce，手写的 `<a href="...">` 不会。老项目迁移时「页面能开、点进去全 403」几乎都是这个原因。
3. **nonce 会轮换**。校验通过后旧 nonce 仍在缓存里（容量 5），新 nonce 被追加进请求属性与响应包装器；缓存满了按 LRU 淘汰。用户回退到很早的历史页面再提交，会拿到已经出队的 nonce 而 403。
4. **它需要 session**。缓存挂在 session 属性 `org.apache.catalina.filters.CSRF_NONCE` 上，缓存不存在时会 `getSession(true)` 新建——所以它同时是「CSRF 防护」与「session 提前创建」两件事，对无状态应用不适用。

### REST Variant

`RestCsrfPreventionFilter` 不追加 nonce，改用请求头 `X-CSRF-Token` 做两件事：

- **安全方法**（`GET` / `HEAD` / `OPTIONS`）带 `X-CSRF-Token: Fetch` 时，把 session 里的 nonce 回写到响应头，供前端取用；
- **状态变更方法**（其余全部）必须带 `X-CSRF-Token: <nonce>` 且与 session 中的值相等，否则返回 403，并在响应头回 `X-CSRF-Token: Required` 提示客户端去取。

```java
// java/org/apache/catalina/filters/RestCsrfPreventionFilter.java
if (isValidStateChangingRequest(nonceRequest, nonceSession)) {
    return true;
}
nonceToResponse.setNonce(response, Constants.CSRF_REST_NONCE_HEADER_NAME,
        Constants.CSRF_REST_NONCE_HEADER_REQUIRED_VALUE);
response.sendError(getDenyStatus(), sm.getString("restCsrfPreventionFilter.invalidNonce"));
```

参数只有两个：`denyStatus`（默认 403）与 `pathsAcceptingParams`（允许从请求参数而非请求头取 nonce 的路径白名单，逗号分隔，给无法设请求头的表单场景用）。请求头优先于参数。

两者的选择标准很直接：**页面由服务端渲染、链接由容器 `encodeURL` 改写 → 用 nonce 版；前端自己发请求 → 用 REST 版**。同时启用两个 filter 没有意义，nonce 体系是两套。

## Rate Limiting

`RateLimitFilter` 是这个包里的新兵（11.0 引入），定位明确：挡住暴力破解与低成本的 DoS，不做精细配额。

| init-param | 默认值 | 说明 |
| :-- | :-- | :-- |
| `rateLimiterClass` | `org.apache.catalina.util.FastRateLimiter` | 计数器实现，可换 `ExactRateLimiter` |
| `bucketRequests` | `300` | 一个窗口内允许的请求数 |
| `bucketDuration` | `60` | 窗口长度（秒） |
| `enforce` | `true` | 为 `false` 时超限只记 warn、仍放行 |
| `statusCode` | `429` | 超限返回码 |
| `statusMessage` | `Too many requests` | 超限消息 |
| `exposeHeaders` | `false` | 是否回 `RateLimit-Policy` / `RateLimit` 头（HTTP 草案字段） |

实现短得可以直接背下来：

```java
// java/org/apache/catalina/filters/RateLimitFilter.java
String ipAddr = request.getRemoteAddr();
int reqCount = rateLimiter.increment(ipAddr);
request.setAttribute(RATE_LIMIT_ATTRIBUTE_COUNT, Integer.valueOf(reqCount));
...
if (reqCount > rateLimiter.getRequests()) {
    log.warn(sm.getString("rateLimitFilter.maxRequestsExceeded", ...));
    if (enforce) {
        if (response instanceof HttpServletResponse) {
            ((HttpServletResponse) response).sendError(statusCode, statusMessage);
        }
        return;
    }
}
```

计数键是 `request.getRemoteAddr()`，这一个事实决定了它的全部使用约束：

- **反向代理后面必须先把真实 IP 还原**。否则所有请求共享代理 IP 的那一个桶，300/60s 会在一秒内被整站打满，变成「全站 429」。正确顺序是 `RemoteIpFilter`（或 `RemoteIpValve`）在前、`RateLimitFilter` 在后。
- **计数在 filter 实例内**。filter 是单例，桶随 Context 生命周期存在；集群多节点各自计数，实际限额是「单机限额 × 节点数」。
- **`enforce=false` 不是关闭**。它仍然累加计数、仍然打 warn，只是不拦——这正是灰度时想要的：先看日志里 `maxRequestsExceeded` 的分布，再决定阈值。
- **`ExactRateLimiter` 与 `FastRateLimiter` 的差别在精度与内存**：前者用精确的滑动窗口，后者用近似计数换吞吐。默认值适合「防暴力破解」，压测类的精确限流应换实现。

## Source Filtering

四个「按来源放行/拒绝」的 filter 分两代，关系必须先理清，否则查文档会撞上已弃用的类。

| filter | 参数 | 现状 |
| :-- | :-- | :-- |
| `RemoteAddrFilter` | `allow` / `deny`（正则）、`denyStatus` | **已弃用**，12 起移除，别名是 `RemoteCIDRFilter` |
| `RemoteHostFilter` | `allow` / `deny`（正则） | 仍可用，做主机名反向解析匹配，代价是 DNS 查询 |
| `RemoteCIDRFilter` | `allow` / `deny`（CIDR 列表） | 11.0.13 引入的替代者，无正则回溯风险 |
| `RemoteIpFilter` | `internalProxies`、`remoteIpHeader`、`protocolHeader` 等 | 还原代理后的真实地址与协议，不是访问控制 |

后三者的判定语义由 `RequestFilter` 统一实现，规则是**deny 优先于 allow**：

```java
// java/org/apache/catalina/filters/RequestFilter.java
private boolean isAllowed(String property) {
    if (deny != null && deny.matcher(property).matches()) {
        return false;
    }
    if (allow != null && allow.matcher(property).matches()) {
        return true;
    }
    // Allow if denies specified but not allows
    // Deny this request otherwise
    return deny != null && allow == null;
}
```

最后一行是最容易看错的语义：**只配 `deny` → 其余放行；只配 `allow` → 其余拒绝；两个都配 → 取交集再减掉 deny**。写「白名单」时忘配 `allow` 而只写了一条 `deny`，等于没设防。

`RemoteCIDRFilter` 的 `allow` / `deny` 收的是 CIDR（`10.0.0.0/8`、`192.168.1.5` 这类），内部用 `NetMaskSet` 存 `NetMask` 集合逐个匹配，不做字符串正则——这正是弃用正则版的理由：正则版既能被畸形输入拖进回溯，也表达不了网段。

`RemoteIpFilter` 另有专节价值。它移植自 httpd 的 `mod_remoteip`，逻辑是：若 `getRemoteAddr()` 命中 `internalProxies`（默认取 `10/8`、`192.168/16`、`172.16/12`、`127/8`、`169.254/16` 等私有段的默认正则），就按 `remoteIpHeader`（默认 `X-Forwarded-For`）从右往左剥可信代理，把结果写回 `remoteAddr` / `remoteHost`，并按 `protocolHeader`（默认 `X-Forwarded-Proto`，值 `https`）修正 `isSecure()` 与端口。

```java
// java/org/apache/catalina/filters/RemoteIpFilter.java
private String protocolHeader = "X-Forwarded-Proto";
private String proxiesHeader = "X-Forwarded-By";
private String remoteIpHeader = "X-Forwarded-For";
private boolean changeLocalName = false;
private boolean changeLocalPort = false;
```

与 `RemoteIpValve` 的取舍只有一条：**能配 Valve 就配 Valve**。Valve 更早生效（在 Context 之前），访问日志、错误页、限流都能拿到还原后的地址；filter 版只影响进入链之后的 servlet 侧视图，一个 `AccessLogValve` 仍然记代理 IP。只有在无法改 `server.xml`（托管环境、内嵌且只暴露 webapp 配置）时才用 filter 版。

## Encoding and Cache Headers

三个改响应/请求表示的 filter，共同点是**只在特定条件下动手**，条件写不清楚就会「配了没反应」。

- `SetCharacterEncodingFilter`：参数 `encoding`（**无默认值，不配等于不启用**）、`ignore`（默认 `false`）。`ignore=true` 时只在请求尚未设过编码时才设置，避免覆盖上游显式指定的值；它只影响请求体解码，不改响应 `Content-Type`。
- `AddDefaultCharsetFilter`：参数 `encoding` 默认 `ISO-8859-1`。只在响应 `Content-Type` 以 `text/` 开头且没有 `charset` 时补一个，其余情况原样放过。现代应用基本应当显式配 UTF-8——默认值来自 HTTP/1.1 时代。
- `ExpiresFilter`：参数 `ExpiresDefault`、`ExpiresByType <content-type>`、`ExpiresExcludedResponseStatusCodes`（默认 `304`）。值支持两种写法，`access plus 10 minutes` / `modification plus 2 days` 这类自然语言式，或 `A2592000`（access + 秒数）、`M2592000`（modification + 秒数）的紧凑式。它按响应的 `Content-Type` 选规则，`304` 默认被排除——因为条件请求的 304 靠 `Last-Modified` / `ETag` 协商，再叠一个 `Expires` 只会让缓存语义打架。

`ExpiresFilter` 与 `DefaultServlet` 的静态资源缓存是两条独立机制：前者对所有响应生效、按 MIME 选规则；后者只管自己吐的文件。同时开时，`ExpiresFilter` 会覆盖 servlet 设的头，排查「静态资源缓存时间不对」要先确认是哪一个在写。

## Diagnostics

- `RequestDumperFilter`：把请求行、头、参数、cookie 与响应状态、头逐条打到它自己的 logger，无 init-param。仅用于定位「到底谁改了头」，日志量按请求数线性增长，线上不能长开。
- `SessionInitializerFilter`：`doFilter` 里只做 `hrequest.getSession()` 再放行。它的存在理由是 WebSocket——握手阶段拿不到 servlet 语义，规范也没给「此时初始化 session」的入口，只能靠前置一个 filter 把 session 建出来。没有 WebSocket 的应用配它等于给每个请求强行创建 session。

## Assembly Recipes

一串建议顺序，按「谁先看到请求」排列，理由都在括号里：

1. `RemoteIpFilter`（还原真实 IP，后面所有按 IP 判断的都要用它）
2. `SetCharacterEncodingFilter`（越早设好，后续读参数才正确）
3. `HttpHeaderSecurityFilter`（必须在响应提交前，且要覆盖错误页就加 `ERROR` dispatcher）
4. `CorsFilter`（预检要在业务之前短路）
5. `CsrfPreventionFilter` 或 `RestCsrfPreventionFilter`（在鉴权前后皆可，但在业务写操作之前）
6. `RateLimitFilter`（放在真实 IP 还原之后、业务之前）
7. `RemoteCIDRFilter`（管理端点这类路径级限制，通常只映射到特定 url-pattern）

```xml
<filter-mapping>
  <filter-name>httpHeaderSecurity</filter-name>
  <url-pattern>/*</url-pattern>
  <dispatcher>REQUEST</dispatcher>
  <dispatcher>ERROR</dispatcher>
</filter-mapping>
```

## Common Pitfalls

1. 配了 `CorsFilter` 却用 `corsAllowOrigin` 这样的参数名——点号命名才对，写错不报错、静默不生效。
2. `hstsEnabled` 默认 `true` 就以为 HSTS 开了；实际 `hstsMaxAgeSeconds` 默认 0，且只在 `isSecure()` 为真时发头。
3. TLS 终止在 nginx，Tomcat 侧没还原协议，`request.isSecure()` 一直是 false，HSTS、`Secure` cookie、`redirect` 全判断错。
4. `HttpHeaderSecurityFilter` 排在链尾，前面的 filter 已 flush，直接抛 `ServletException`（`response.isCommitted()` 检查）。
5. `HttpHeaderSecurityFilter` 只配 `REQUEST`，错误页不带安全头——错误页恰恰是最容易被 iframe 嵌的场景。
6. `CsrfPreventionFilter` 只登记了首页做 entry point，用户收藏的内页打开即 403。
7. 页面里手写 `<a href>` / `fetch` 不带 nonce，nonce 版 CSRF 下点击即 403；只有 `encodeURL` 出去的链接会被追加。
8. `nonceCacheSize` 调得很小（比如 1），用户开两个标签页互相把 nonce 挤掉，表现为「随机 403」。
9. `RateLimitFilter` 放在代理后且没还原 IP —— 全站共享一个桶，压测或爬虫一打就全站 429。
10. 以为 `RateLimitFilter` 的 `enforce=false` 等于关闭；它仍在计数并打 warn，只是不拦。
11. `RemoteAddrFilter` 的 `allow` / `deny` 是正则，不是网段；写 `10.0.0.0/8` 匹配不到任何东西，且该类已弃用。
12. 只配 `deny` 就以为做了白名单；`RequestFilter` 的语义是「只配 deny → 其余放行」。
13. `SetCharacterEncodingFilter` 没配 `encoding`（无默认值），以为生效了其实什么都没做。
14. `AddDefaultCharsetFilter` 用默认 `ISO-8859-1`，中文页面在没显式 `charset` 时变乱码。
15. 同时启用 `CsrfPreventionFilter` 与 `RestCsrfPreventionFilter`，两套 nonce 各管一半请求，前端拿到哪个都不对。
16. 给 filter 加了 `async-supported`，但漏了链上另一个 filter 或 servlet，`startAsync()` 仍抛 `IllegalStateException`。
17. 在 `Filter.init()` 里做耗时初始化（连数据库、拉配置），Context 启动被拖慢甚至起不来；filter init 是启动期同步执行的。
18. 把 `RequestDumperFilter` 留在生产配置里，日志被请求头刷满，磁盘先撑不住。

## Links

- [Servlet](/docs/CS/Framework/Tomcat/Servlet.md)：filter 链的两遍匹配、dispatcher 位掩码、`FilterConfig` 的初始化时机
- [Valve](/docs/CS/Framework/Tomcat/Valve.md)：Valve 与 filter 的分工，`StandardWrapperValve` 如何现装 filter 链
- [Security](/docs/CS/Framework/Tomcat/Security.md)：认证授权的另一条链，与 CSRF / CORS 的边界
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)：`RemoteIpValve` 所在的位置与 `proxyName` / `scheme` 修正
- [TLS](/docs/CS/Framework/Tomcat/TLS.md)：`isSecure()` 从哪来，TLS 终止在前置代理时的配置模型
- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)：子树枢纽与阅读路线

## References

- Tomcat 11 官方文档：Container Provided Filters（源码树内 `webapps/docs/config/filter.xml`，线上对应 `https://tomcat.apache.org/tomcat-11.0-doc/config/filter.html`）
- RFC 6797：HTTP Strict Transport Security (HSTS)
- RFC 9110：HTTP Semantics（`Cache-Control` / `Expires` / 条件请求）
- Fetch Standard：CORS protocol 与预检请求
- OWASP Cross-Site Request Forgery Prevention Cheat Sheet
- Jakarta Servlet 6.1 Specification：Filter 与 `FilterChain` 契约

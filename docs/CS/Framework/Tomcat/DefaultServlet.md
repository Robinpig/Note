## Introduction

`DefaultServlet` 是每个 web 应用的「兜底 servlet」：映射在 `/` 上，负责把 `docBase` 下的静态文件、目录列表、`WEB-INF` 之外的一切资源变成响应。它也是 Tomcat 里唯一一个要同时处理条件请求、Range、字符集与缓存一致性的组件，出问题的姿势比想象中多。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

本文覆盖它的声明位置与初始化参数、从 URL 到字节的输出路径、条件请求的判定顺序、以及挂在 `StandardRoot` 上的静态资源缓存。事实基于 **Tomcat 11.0.26**。

## Where It Is Declared

它不在应用里声明，而是全局声明在 `$CATALINA_BASE/conf/web.xml`，所以所有应用共享同一份默认配置：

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

几个初始化参数的实际影响：

| 参数 | 默认 | 影响 |
| :-- | :-- | :-- |
| `listings` | `false` | 关掉目录列表；打开等于把目录结构直接暴露给爬虫 |
| `readmeFile` | 无 | 目录列表页上追加展示的说明文件 |
| `useAcceptRanges` | `true` | 是否输出 `Accept-Ranges` 并处理 `Range`；**11 里已标 `@Deprecated`**，12 起删掉该参数、行为硬编码为 true |
| `fileEncoding` | 平台相关 | 文件名与 `Content-Type` 的字符集来源 |

## Request Path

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

## Conditional Requests

四条判断用 `&&` 串起来，顺序就是短路顺序：

```java
public class DefaultServlet {
  protected boolean checkIfHeaders(HttpServletRequest request,
                                   HttpServletResponse response,
                                   WebResource resource)
          throws IOException {

    return checkIfMatch(request, response, resource)
            && checkIfModifiedSince(request, response, resource)
            && checkIfNoneMatch(request, response, resource)
            && checkIfUnmodifiedSince(request, response, resource);

  }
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

ETag 本身由资源的最后修改时间与长度生成（弱校验形式），所以「文件内容没变但 `touch` 过」会让 ETag 变化、缓存整体失效——发布流程里用 `rsync -t` 保留 mtime 就是这个原因。

## Range and Partial Content

`Range` 的处理紧跟在条件判断之后，顺序是「先发 `Accept-Ranges`、再解析区间、解析失败就地返回」：

```java
// org/apache/catalina/servlets/DefaultServlet.java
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
}
```

`parseRange()` 返回 `null` 表示**已经回了错误**（语法错 → 416），不要当「没有 Range」处理。之后按区间个数分流：

- **单区间**：`206` + `Content-Range: bytes start-end/length`，长度改成区间长度；此时才可能走 `checkSendfile()` 尝试零拷贝
- **多区间**：`multipart/byteranges`，每段自己带 `Content-Range` 头，边界串来自 `mimeSeparation`
- **响应已经写过内容**（`contentWritten > 0`，上游 filter/valve 动过 body）：区间整体降级为 `FULL`，直接回 200 全量——因为此时长度与偏移都不可信

两个边界值得记住：零长度文件把 `serveContent` 置 false，避免设置 0 大小的输出缓冲；文本文件如果只拿到了 `Writer` 而不是 `OutputStream`，同样降级为 `FULL`（注释原话是「Cannot reliably serve partial content with a Writer」）。

进到区间计算之前还有两道门：**只有 `GET` 有 Range 语义**（代码注释直接引 RFC 9110 §14.2，其他方法一律 `FULL`），零长度资源也忽略 `Range`。过了这两道门才轮到 `If-Range`，而它比 `If-None-Match` 严格：

```java
// org/apache/catalina/servlets/DefaultServlet.java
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

- **ETag 形式只认强校验**：`W/"..."` 一律判不满足（`!weakETag && resourceETag.equals(headerValue)`），因为弱 ETag 不足以保证字节区间有效
- **日期形式按秒级容差**：`lastModified >= headerValueTime && < headerValueTime + 1000`，HTTP 日期精度只到秒
- **多个 `If-Range` 头或格式非法 → 400**，不是忽略

不满足的结果是回 `200` 整份，而不是 `206`——客户端下一次才会重新拉全量，这也是「断点续传偶尔从头开始」的机制来源。

## Sendfile and Large Files

静态大文件的最后一步可能根本不经过用户态：满足条件时，`DefaultServlet` 只是把「文件路径 + 区间」塞进 request attribute，由 connector 刷响应时走 `sendfile(2)` 做零拷贝；否则自己 `copy()` 逐块读。

```java
// org/apache/catalina/servlets/DefaultServlet.java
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
| `sendfileSize > 0 && length > sendfileSize` | 48KB（init-param 以 **KB** 计，`sendfileSize` 参数会乘 1024） | 文件太小，不值得一次系统调用 |
| `SENDFILE_SUPPORTED_ATTR` 为 true | 由 connector 设置 | 连接不支持（`useSendfile="false"`、部分 TLS 实现） |
| request 的类是 `RequestFacade` | — | 中间有 Filter / Valve 包过 request |
| response 的类是 `ResponseFacade` | — | 同上，包过 response |
| `resource.isFile()` 且能取到 canonicalPath | — | 目录、jar 内资源、路径无法规范化 |

第 3、4 条最容易踩：**只要有一个 filter 包了 request 或 response，sendfile 就静默失效**——功能不受影响、日志里也没有任何提示，只是 CPU 拷贝回来了。所以「加了鉴权 filter 之后 CPU 升高」这类现象，根因可能在这里而不是 filter 本身。

## Welcome File Resolution

访问 `/app/` 这种目录路径时，**挑 welcome 文件的不是 `DefaultServlet`，是 `Mapper`**（规则细节见 [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)）。`Context` 的 `welcome-file-list`（默认 `index.html` / `index.htm` / `index.jsp`）在映射阶段被逐个探测，命中就内部转成对具体资源的请求，`DefaultServlet` 收到的已经是最终路径。

这条分工解释了两类现象：

- 目录里没有 welcome 文件、且 `listings=false`：请求走到 `DefaultServlet` 的目录分支，返回 `404`（不是 403）；打开 `listings` 才会出现目录列表页
- welcome 文件存在但被 `security-constraint` 挡掉：探测发生在映射阶段，认证还没执行，因此看不到「先认证再选 welcome」的顺序——受限目录的 welcome 文件必须自己也在约束里

## Static Resource Cache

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

## Production Notes

- **静态流量前置**：`DefaultServlet` 能干完的活它都能干，但每字节都要穿一次 servlet 容器；把静态交给前置代理、Tomcat 只跑动态，是最省事的一刀
- **`listings` 保持关闭**：打开它等于把目录结构交给爬虫；确实需要浏览时用独立的、只读的资源服务
- **`WEB-INF` / `META-INF` 的双重保护**：`StandardContextValve` 在进入 Context 时就会拒绝直接访问这两个目录，`DefaultServlet` 自己还会再挡一次；绕过 valve 的内嵌用法下这层仍然有效
- **不要用 ETag 做跨节点缓存一致性**：弱 ETag 只表达「语义等价」，且由 mtime 与长度算出；多台机器上的文件时间不可能天然一致，前置缓存必须按节点维度配置

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)

## References

- [Default Servlet Reference](https://tomcat.apache.org/tomcat-11.0-doc/default-servlet.html)
- [The Context Container](https://tomcat.apache.org/tomcat-11.0-doc/config/context.html)
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)

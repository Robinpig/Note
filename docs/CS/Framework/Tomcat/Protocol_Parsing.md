## Introduction

一个请求从 socket 上的字节变成 `HttpServletRequest`，中间要过三层：**语法层**（`HttpParser` 认 token、分隔符、引号串）、**视图层**（`MessageBytes` 与 `MimeHeaders` 提供「字节 / 字符 / 字符串」三种懒转换）、**语义层**（`Parameters` 与 `ServerCookies` 把文本拆成参数和 Cookie）。

这三层各有各的上限，而且**超限之后的表现不一样**：有的直接 400，有的变成 500，有的只是吞掉一部分。线上看到的「4xx 到底是哪一层判的」，答案基本都能在这三层里找到。

本篇只讲「文本怎么变成对象」；连接、线程、缓冲的读写策略见 [Connector](/docs/CS/Framework/Tomcat/Connector.md)，URL 到容器的映射见 [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)。

## MessageBytes: one value, three views

`MessageBytes` 是整层的枢纽：一个值可以以 `byte[]`、`char[]`、`String` 三种形态存在，**只在被要求时才转换**，转换结果缓存下来复用。

```java
// java/org/apache/tomcat/util/buf/MessageBytes.java
public static final int T_BYTES = 0;
public static final int T_CHARS = 1;
public static final int T_STR = 2;
```

这个设计带来三个直接后果，读请求处理的代码时到处都会遇到：

1. **解析阶段完全不解码**。`HttpParser` 只切分字节、不构造 `String`，所以 8KB 的请求头不会产生几十个临时字符串；
2. **同一个头可以被不同层以不同形态读**。`getHeader()` 拿到的是 `String`（触发一次转换），而 `getMimeHeaders().getValue(i)` 仍是 `MessageBytes`，后续若只做字节比较就不会二次转换；
3. **复用是默认行为**。`recycle()` 把三个视图一起清掉，对象留在池里等下一个请求——`Request`、`MimeHeaders`、`Parameters` 全都这么活。

顺带一个容易踩的点：`MessageBytes.isNull()` 与「空字符串」是两回事。`Cookie:` 这种「有名字没值」的头，值是 null 而不是 `""`，判断时混用会得到相反的分支。

## HttpParser: tables, not regex

`HttpParser` 是手写的状态机，不用正则、不用 `String.split`。它把每个字节的分类预先算好，存进 256 项 boolean 数组：

```java
// java/org/apache/tomcat/util/http/parser/HttpParser.java
private static final int ARRAY_SIZE = 256;

private static final boolean[] IS_CONTROL = new boolean[ARRAY_SIZE];
private static final boolean[] IS_SEPARATOR = new boolean[ARRAY_SIZE];
private static final boolean[] IS_TOKEN = new boolean[ARRAY_SIZE];
private static final boolean[] IS_HEX = new boolean[ARRAY_SIZE];
```

初始化时按 RFC 定义一次性填表（控制字符 0–31 与 127、分隔符 `()<>@,;:\"/[]?={}` 加空格与制表符、其余可视字符即 token），之后判断一个字节是否合法就是一次数组下标访问。

为什么值得这样写：正则匹配一个长度未知的输入最坏是回溯爆炸，而这里每个字节只前进一步，**最坏复杂度是线性的**。类注释也把口径写清楚了——「在安全的地方宽容」：

> The purpose of this parser is to let the parser worry about the edge cases. It provides tolerant (where safe to do so) parsing of HTTP header values assuming that wrapped header lines have already been unwrapped.

最后半句是一个重要前提：**折叠头（obs-fold）的展开不在这里做**，而是由 `Http11InputBuffer` 在读入时处理完，parser 只管单行。所以「多行写的头为什么能解析」要去 `Http11InputBuffer` 找，不在 `HttpParser` 里找。

它的 API 全是对外提供的静态方法，其他协议实现（HTTP/2 的 `HpackDecoder`、AJP）也复用同一批函数：

| 方法 | 解析什么 |
| :-- | :-- |
| `parseHost` / `readHost` | `Host` 头（带端口、带 IPv6 方括号） |
| `parseTokenList` | `Connection`、`Upgrade` 这类 token 列表 |
| `readLong` / `readSignedLong` | `Content-Length` 这类数字 |
| `readQuotedString` / `readToken` | 引号串与 token |
| `parseMediaType` | `Content-Type`（走 `MediaTypeCache`，同一种类型只解析一次） |
| `parseRanges` / `parseContentRange` | `Range` 与 `Content-Range` |

## MimeHeaders: an array that grows to a limit

头部集合不是 `Map`，而是一个可复用数组，每个槽位是一个 `MimeHeaderField`（内部又是两个 `MessageBytes`）：

```java
// java/org/apache/tomcat/util/http/MimeHeaders.java
private MimeHeaderField[] headers = new MimeHeaderField[DEFAULT_HEADER_SIZE];
private int limit = -1;
```

两个细节决定了它的行为：

- **同名头不合并**。`addValue()` 每次追加一个新槽位，`findHeader(name, start)` 从指定位置往后找——所以 `Cookie` 头出现多次时能逐条取到（Cookie 解析正是这么做的）；
- **上限由协议层注入**。`Http11Processor` 在每次请求开始处 `request.getMimeHeaders().setLimit(protocol.getMaxHeaderCount())`，默认 **100**；超了在 `createHeader()` 里抛 `IllegalStateException`（`headers.maxCountFail`）。

数组按 2 倍扩容，且扩容上限被 `limit` 卡住——这是「上限既限制数量、又限制内存」的实现方式。

## Size boundaries and who answers 400

请求头和请求行共用一块 `headerBufferSize` 大小的缓冲，这块缓冲的大小就是 `maxHttpHeaderSize`（默认 **8 KB**）：

```java
// java/org/apache/coyote/http11/Http11InputBuffer.java
do {
    status = httpHeaderParser.parseHeader();
    // Checking that headers plus request line size does not exceed its limit
    if (byteBuffer.position() > headerBufferSize) {
        throw new IllegalArgumentException(sm.getString("iib.requestheadertoolarge.error"));
    }
} while (status == HeaderParseStatus.HAVE_MORE_HEADERS);
```

注意判断的是 `position() > headerBufferSize`，也就是**请求行 + 所有头 + 空行**的总量，不是某一行单独的长度。超了抛 `IllegalArgumentException`，由 `Http11Processor` 统一兜成 400 并干净关闭连接：

```java
// java/org/apache/coyote/http11/Http11Processor.java
// 400 - Bad Request
response.setStatus(400);
setErrorState(ErrorState.CLOSE_CLEAN, t);
```

这张表值得记住，因为它解释了「同样是超限，为什么状态码不同」：

| 超限对象 | 默认上限 | 抛什么 | 最终状态码 | 判定位置 |
| :-- | :-- | :-- | :-- | :-- |
| 请求行 + 头总量 | `maxHttpHeaderSize` = 8 KB | `IllegalArgumentException` | 400 | `Http11InputBuffer.parseHeaders()` |
| 头的个数 | `maxHeaderCount` = 100 | `IllegalStateException` | 400（被同一段 `catch (Throwable)` 兜住） | `MimeHeaders.createHeader()` |
| 参数个数 | `maxParameterCount` = 1000 | `InvalidParameterException` | **500** | `Parameters.addParameter()` |
| Cookie 个数 | `maxCookieCount` = 200 | `IllegalArgumentException` | 400 | `CoyoteAdapter.postParseRequest()` 的 catch |
| URI 里的 `%2F` | `encodedSolidusHandling` = `REJECT` | — | 400 | `UDecoder` 调用点 |

参数超限之所以是 500 而不是 400，是因为它发生在**应用第一次 `getParameter()`** 的时候，异常直接从业务调用栈里冒出来，容器按「应用抛异常」处理。这一条在排查时非常实用：日志里同时出现 `parameters.maxCountFail` 和 500，不必怀疑网络。

Cookie 超限则是另一种走法，异常在 `postParseRequest` 里就被拦住并显式转成 400：

```java
// java/org/apache/catalina/connector/CoyoteAdapter.java
try {
    parseSessionCookiesId(request);
} catch (IllegalArgumentException e) {
    // Too many cookies
    if (!response.isError()) {
        response.setError();
        response.sendError(400, e.getMessage());
    }
    return true;
}
```

<div style="text-align: center;">

![请求文本到对象的四层与四个上限](./img/protocol-parse-layers.svg)

</div>

<p style="text-align: center;">图 1. 请求文本到对象的四层与四个上限：从左上沿箭头走到右下是字节变成参数与 Cookie 的顺序，右侧四张卡是每个上限的默认值、抛出的异常与最终状态码。</p>

## Parameters: two charsets, one counter

`Parameters` 负责把 `a=1&b=2` 拆成键值对，它有两个字符集、一个计数器：

```java
// java/org/apache/tomcat/util/http/Parameters.java
private Charset charset = StandardCharsets.ISO_8859_1;
private Charset queryStringCharset = StandardCharsets.UTF_8;
private int limit = -1;
private int parameterCount = 0;
```

两个字符集的默认值不同，这就是「GET 里的中文正常、POST 表单里的中文乱码」的根因：

- **query string 默认 UTF-8**（`queryStringCharset`），除非显式配 `URIEncoding`；
- **请求体默认 ISO-8859-1**（`charset`），除非 `web.xml` 里配了 `<request-character-encoding>`，或者用了 `useBodyEncodingForURI` 让它跟随 `Content-Type` 的 charset。

计数器只有一处判断，超了直接抛：

```java
// java/org/apache/tomcat/util/http/Parameters.java
if (limit > -1 && parameterCount >= limit) {
    // Processing this parameter will push us over the limit.
    throw new InvalidParameterException(sm.getString("parameters.maxCountFail", Integer.valueOf(limit)));
}
```

三点行为差异值得注意：

1. `limit` 默认 `-1`（不限），是 `Request` 在解析前把 `Connector.maxParameterCount` 灌进来的；
2. 超限**不是丢弃**，而是抛异常——所以「参数太多」在业务侧表现为 500，不是「少了一个参数」；
3. 解析只做一次（`didQueryParameters` 标志）。`getParameter` 触发解析，`getQueryString` 不触发，`getParameterMap` 触发一次后复用。

拆分的实现同样没有正则：逐字节扫，遇到 `=` 分名字与值、`&` 结束一对、`%` 与 `+` 打上「需要解码」的标记，最后再对需要解码的那部分调用 `UDecoder`。

## Cookies: RFC 6265 and the 200 limit

Cookie 的解析在 `Rfc6265CookieProcessor`，它是 11 里**唯一**的 `CookieProcessor` 实现（旧的 `LegacyCookieProcessor` 已经删掉，网上那些「宽松模式」的配置项在 11 上不存在）。

```java
// java/org/apache/tomcat/util/http/Rfc6265CookieProcessor.java
public void parseCookieHeader(MimeHeaders headers, ServerCookies serverCookies) {
    ...
    int pos = headers.findHeader("Cookie", 0);
    while (pos >= 0) {
        ...
        Cookie.parseCookie(bc.getBytes(), bc.getStart(), bc.getLength(), serverCookies,
                getCookiesWithoutEqualsInternal());
        pos = headers.findHeader("Cookie", ++pos);
    }
}
```

从这段能读出三件事：

- **多个 `Cookie` 头会被逐个解析**（`findHeader` 带着起点循环），不是只取第一个；
- 解析同样跑在 `MessageBytes` 的字节视图上，先 `toBytes()` 再交给 `parser.Cookie` 的静态方法，全程不建中间 `String`；
- 上限在 `ServerCookies` 里，默认 **200**（`limit = 200`），`addCookie()` 超额抛 `IllegalArgumentException`：

```java
// java/org/apache/tomcat/util/http/ServerCookies.java
public ServerCookie addCookie() {
    if (limit > -1 && cookieCount >= limit) {
        throw new IllegalArgumentException(sm.getString("cookies.maxCountFail", Integer.valueOf(limit)));
    }
```

`CookieProcessorBase` 上还有三个 11 的默认值，生成 `Set-Cookie` 时都会用到：`sameSiteCookies=UNSET`（不写 `SameSite` 属性）、`partitioned=false`、`cookiesWithoutEquals=NAME`（允许 `Cookie: name` 这种没有等号的写法，取值 `NAME` / `VALUE` / `ALL` / `NONE`）。

## Common Pitfalls

| 现象 | 根因 | 定位 |
| :-- | :-- | :-- |
| 请求头一超就被断开，客户端看到 RST 而不是 413 | 8 KB 判定在解析期，走 `CLOSE_CLEAN` 而不是让应用回应 | `Http11InputBuffer.parseHeaders()` |
| 头只有几十个也报 400 | 上限是**个数**不是字节数，`maxHeaderCount` 默认 100，超了抛 ISE 并被兜成 400 | `MimeHeaders.createHeader()` |
| 参数多到一定程度业务报 500 | 参数超限在应用调用栈里抛 `InvalidParameterException`，不走 400 通道 | `Parameters.addParameter()` |
| Cookie 太多直接 400，日志里没有业务堆栈 | `postParseRequest` 捕获并显式 `sendError(400)` | `CoyoteAdapter.postParseRequest()` |
| POST 表单中文乱码、GET 正常 | query 默认 UTF-8，body 默认 ISO-8859-1 | `Parameters.charset` 与 `queryStringCharset` |
| 想找「宽松 Cookie 解析」的开关找不到 | 11 已删除 `LegacyCookieProcessor`，只剩 RFC 6265 一种实现 | `Rfc6265CookieProcessor` |
| `getHeader()` 里拿到 `"null"` 字符串 | `MessageBytes.isNull()` 被当成字符串拼掉了 | `MessageBytes` |

## Links

- [Connector](/docs/CS/Framework/Tomcat/Connector.md)
- [Mapper](/docs/CS/Framework/Tomcat/Mapper.md)
- [Servlet](/docs/CS/Framework/Tomcat/Servlet.md)
- [Filters](/docs/CS/Framework/Tomcat/Filters.md)
- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)

## References

1. [Tomcat 11.0 API: HttpParser](https://tomcat.apache.org/tomcat-11.0-doc/api/org/apache/tomcat/util/http/parser/HttpParser.html)
2. [Tomcat 11.0 API: Parameters](https://tomcat.apache.org/tomcat-11.0-doc/api/org/apache/tomcat/util/http/Parameters.html)
3. [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)

# AJP

## Introduction

AJP 存在的理由只有一条：**把 HTTP 的文本解析外包给前置的 httpd / IIS，Tomcat 只收二进制定长包**。请求行、头、chunked 解码、TLS 握手、URL 重写这些「协议脏活」全部留在前置服务器，Tomcat 拿到的是已经结构化的字段，省掉一层解析，也让前置那套成熟能力（`mod_rewrite`、`mod_security`、Kerberos/NTLM 认证、静态资源直接吐）继续生效。

本文是 [Connector](/docs/CS/Framework/Tomcat/Connector.md) 的分册。连接器骨架——Endpoint、Acceptor、Poller、`SocketProcessor`、`Adapter`、`Processor` 缓存——在那边讲，换成 AJP 之后**这些一个字都不用改**；下面只讲「换协议之后真正变了的部分」：包的格式、请求体为什么是拉取的、连接靠什么复用、认证归属怎么切、以及默认就开着的三道闸。

三条判断标准，用来决定还要不要 AJP：

| 场景 | 结论 |
| :-- | :-- |
| 前置是 httpd，且要复用它已有的认证 / 重写 / WAF / 静态资源 | AJP 仍然合适，比反向代理 HTTP 少一层解析、少一套连接管理 |
| 前置是 nginx，或已经在用 HTTP/2、WebSocket 直连浏览器 | 不要用 AJP：nginx 只有 `mod_jk` 或第三方模块，AJP 也不支持协议升级 |
| 单机、容器编排、Service Mesh 内部调用 | 不要用 AJP：多一层二进制协议只增加排障成本，HTTP/1.1 的反代已经够快 |

## Where AJP plugs in

换协议换掉的只有两件东西：`ProtocolHandler` 与 `Processor`。

| 角色 | HTTP/1.1 | AJP |
| :-- | :-- | :-- |
| ProtocolHandler | `Http11NioProtocol` | `AjpNioProtocol`（`ProtocolHandler.create("AJP/1.3")` 默认返回它） |
| 同上，NIO2 变体 | `Http11Nio2Protocol` | `AjpNio2Protocol`，**必须写全类名**才认 |
| 已移除 | `Http11AprProtocol` | `AjpProtocol` / `AjpAprProtocol` 随 APR 一起消失 |
| Processor | `Http11Processor` | `AjpProcessor` |
| 输入 / 输出缓冲 | `Http11InputBuffer` / `Http11OutputBuffer` | `SocketInputBuffer` / `SocketOutputBuffer`（`AjpProcessor` 的内部类） |

`AbstractAjpProtocol` 的构造函数替使用方定了三件事，全部与 HTTP connector 不同：

```java
public AbstractAjpProtocol(AbstractEndpoint<S,?> endpoint) {
    super(endpoint);
    setConnectionTimeout(Constants.DEFAULT_CONNECTION_TIMEOUT);
    // AJP does not use Send File
    getEndpoint().setUseSendfile(false);
    // AJP listens on loopback by default
    getEndpoint().setAddress(InetAddress.getLoopbackAddress());
}
```

- `connectionTimeout` 被显式设成 -1（`DEFAULT_CONNECTION_TIMEOUT`），而 `keepAliveTimeout` 未配时会继承它 —— **AJP 的连接默认永不过期**，这一条在 `## Operating it` 里单独展开；
- sendfile 在 AJP 下被硬关：`SocketState.SENDFILE` 那条旁路不存在，静态文件也得逐包发；
- 监听地址默认 loopback，拆机器部署时必须显式 `address`。

最后一条差异是能力面而非实现面：**AJP 不支持协议升级**。

```java
public void addUpgradeProtocol(UpgradeProtocol upgradeProtocol) {
    getLog().warn(sm.getString("ajpprotocol.noUpgrade", upgradeProtocol.getClass().getName()));
}
```

`getUpgradeProtocol()` 恒返回 `null`、`findUpgradeProtocols()` 返回空数组，`addUpgradeProtocol()` 只打一条 warning。所以 `<UpgradeProtocol>`（h2c）与 WebSocket 的 `Upgrade` 握手都不可能在 AJP connector 上完成——浏览器要 WebSocket，必须有一条 HTTP connector 直连，或者让前置把这条路径单独反代成 `http://`。

## The wire format

每个包 4 字节头：`0x1234` 表示「httpd → Tomcat」，`0x4142`（即 ASCII 的 `AB`）表示「Tomcat → httpd」，后跟 2 字节长度。长度字段只计头之后的字节，所以它包含类型字节：

```java
public void end() {
    len = pos;
    int dLen = len - 4;

    buf[0] = (byte) 0x41;
    buf[1] = (byte) 0x42;
    buf[2] = (byte) ((dLen >>> 8) & 0xFF);
    buf[3] = (byte) (dLen & 0xFF);
}
```

`reset()` 只是把写指针挪到 4，缓冲本身在每个 `AjpProcessor` 上复用三份（`requestHeaderMessage`、`responseMessage`、`bodyMessage`），一个请求处理完不产生新对象——这是 AJP 比 HTTP 解析省 CPU 的另一半原因：没有 `String`、没有 `MimeHeaders` 的临时表，只有指针移动。

尺寸上限由两个常量切出来：

- `MAX_PACKET_SIZE = 8192`、`READ_HEAD_LEN = 6`、`SEND_HEAD_LEN = 8`，于是单包能带的请求体是 8186 字节、响应体是 8184 字节；
- 响应方向的上限落在 `AjpProcessor` 构造时算出的 `outputMaxChunkSize`，它直接跟着 `packetSize` 走：

```java
int packetSize = protocol.getPacketSize();
this.outputMaxChunkSize = packetSize - Constants.SEND_HEAD_LEN;
```

`packetSize` **只能调大**：`setPacketSize()` 里是 `Math.max(packetSize, Constants.MAX_PACKET_SIZE)`，配一个更小的值静默无效（不会报错，也不会有日志）。

<div style="text-align: center;">

![AJP 一次往返的包序](./img/ajp-roundtrip.svg)

</div>

<p style="text-align: center;">图 1. AJP 一次往返的包序：请求方向是「① 一次描述 + ②③ 反复拉取」，响应方向是「④⑤⑥ 逐包发送 + ⑦ 收尾」，⑦ 的 reuse 字节替代了 HTTP 的 Keep-Alive。</p>

### The packet vocabulary

包的类型码就六个（`org/apache/coyote/ajp/Constants.java`）：

| 码 | 常量 | 方向 | 含义 |
| --: | :-- | :-- | :-- |
| 2 | `JK_AJP13_FORWARD_REQUEST` | httpd → T | 一次请求的开始：方法、URI、协议、头部、属性 |
| 3 | `JK_AJP13_SEND_BODY_CHUNK` | T → httpd | 响应体分片；长度为 0 时就是 flush |
| 4 | `JK_AJP13_SEND_HEADERS` | T → httpd | 状态码 + 响应头 |
| 5 | `JK_AJP13_END_RESPONSE` | T → httpd | 结束，带 reuse 字节 |
| 6 | `JK_AJP13_GET_BODY_CHUNK` | T → httpd | 反向索取下一段请求体 |
| 10 / 9 | `CPING_REQUEST` / `CPONG_REPLY` | 双向 | 连接心跳，httpd 用它探活，避免用到已被对端关掉的连接 |

`FORWARD_REQUEST` 之后的属性段用另一套码，值得单独记的是这几条：

| 码 | 常量 | 用途 |
| --: | :-- | :-- |
| 3 / 4 | `SC_A_REMOTE_USER` / `SC_A_AUTH_TYPE` | 认证结果由 httpd 传进来，配合 `tomcatAuthentication` |
| 6 | `SC_A_JVM_ROUTE` | mod_jk 的粘性标识，LB 场景下决定同一会话打到哪个节点 |
| 7 / 8 / 9 / 11 | `SC_A_SSL_CERT` / `CIPHER` / `SESSION` / `KEY_SIZE` | TLS 信息透传；证书要由 `clientCertProvider` 指定 Provider 解析 |
| 10 | `SC_A_REQ_ATTRIBUTE` | 自定义 request attribute，受 `allowedRequestAttributesPattern` 约束 |
| 12 | `SC_A_SECRET` | 与 connector 的 `secret` 做 `ConstantTime.equals()` 比对 |
| 13 | `SC_A_STORED_METHOD` | 方法名不在码表里时，改用字符串传递 |
| 0xFF | `SC_A_ARE_DONE` | 属性段结束 |

两个细节能解释不少「AJP 行为与 HTTP 不一致」的疑问：

- **`SC_A_CONTEXT`（1）与 `SC_A_SERVLET_PATH`（2）在 11 标着 `Unused`**。context 与 servlet path 现在完全由 `Mapper` 从 URI 推导，httpd 无法指定——所以「在 httpd 里把请求硬塞进某个 context」这种老做法在 11 不成立；
- **常用请求头有数字码（1–14），其余走名字+值**。数字码覆盖 `Accept` / `Content-Type` / `Content-Length` / `Cookie` / `Host` / `User-Agent` 这十来个，自定义头一律走字符串路径，包会略大一点，但没有语义差别。

### The request body is pulled, not pushed

HTTP 的请求体是「推」：客户端连着发，服务端从 socket 里读。AJP 反过来——httpd 只把请求头那一包发过来，body 要 Tomcat 主动开口要。

这里有个容易被忽略的三种开局，全在 `refillReadBuffer()` 里：

```java
if (first) {
    first = false;
    long contentLength = request.getContentLengthLong();
    // - When content length > 0, AJP sends the first body message
    // automatically.
    // - When content length == 0, AJP does not send a body message.
    // - When content length is unknown, AJP does not send the first
    // body message automatically.
    if (contentLength > 0) {
        waitingForBodyMessage = true;
    } else if (contentLength == 0) {
        endOfStream = true;
        return false;
    }
}

// Request more data immediately
if (!waitingForBodyMessage) {
    socketWrapper.write(true, getBodyMessageArray, 0, getBodyMessageArray.length);
    socketWrapper.flush(true);
    waitingForBodyMessage = true;
}
```

- `Content-Length > 0`：httpd 会自动多发第一片，Tomcat 先等，不急着要；
- `Content-Length == 0`：直接 `endOfStream = true`，连一次网络往返都省了；
- **长度未知**（chunked 上传转成 AJP 就是这种）：httpd 不发第一片，Tomcat 必须立刻发 `GET_BODY_CHUNK`。

`GET_BODY_CHUNK` 包里带的长度不是随便写的，它要跟着 `packetSize` 走：`MAX_READ_SIZE + packetSize - MAX_PACKET_SIZE`。这样即使对端把 `packetSize` 调大了，Tomcat 索要的片长也不会超过对端能发的大小。

因为请求体可能横跨多个 `FORWARD_REQUEST` 之后的包，`AjpProcessor` 用 `first` 区分「这条连接上第一次读」与「同一个请求的后续体块」——`first` 只在 `recycle()` 时复位成 `true`，而不是每读一包就复位。

### The response is packet-bound

响应方向的定界不靠 CL、不靠 chunked，靠 `END_RESPONSE` 这个包本身。写字节的入口是内部类 `SocketOutputBuffer`：

```java
@Override
public int doWrite(ByteBuffer chunk) throws IOException {

    if (!response.isCommitted()) {
        // Validate and write response headers
        try {
            prepareResponse();
        } catch (IOException ioe) {
            setErrorState(ErrorState.CLOSE_CONNECTION_NOW, ioe);
        }
    }
    ...
}
```

第一次真正写字节时才 `prepareResponse()` 把状态码与头拼成 `SEND_HEADERS` 包，这一点与 HTTP/1.1 的懒提交同构；之后每次 `doWrite` 把字节切成不超过 `outputMaxChunkSize` 的 `SEND_BODY_CHUNK`。

由此得到三个「与 HTTP 不同但很自然」的结论：

- **不需要为响应算 `Content-Length`**：定界由 `END_RESPONSE` 完成，所以 AJP 下 `setContentLength` 只是给 httpd 一个提示，写错也不会把连接写坏；
- **`flush` 是一个零长的 `SEND_BODY_CHUNK`**（静态的 `flushMessage`）：给 httpd 一个「赶紧把手上这些吐给浏览器」的信号，没有 HTTP 那种「flush 会把缓冲切块」的副作用；
- **收尾前要把没读完的请求体吞掉**，否则下一包会错位：

```java
if (getErrorState().isError()) {
    // Write the end and close message
    socketWrapper.write(true, endAndCloseMessageArray, 0, endAndCloseMessageArray.length);
} else {
    // Swallow the unread body packet if present
    if (waitingForBodyMessage || first && request.getContentLengthLong() > 0) {
        refillReadBuffer(true);
    }

    // Write the end message
    socketWrapper.write(true, endMessageArray, 0, endMessageArray.length);
}
```

`endMessageArray` 与 `endAndCloseMessageArray` 是两个预拼好的常量包，前者 reuse 字节为 1、后者为 0 —— 出错时才发「结束并关闭」，正常结束一律允许复用。

## The request state machine

`AjpProcessor` 上有五个布尔量，把「一个请求在该连接上走到哪一步」编码成了状态机：

| 字段 | 置位时机 | 作用 |
| :-- | :-- | :-- |
| `first` | 构造与 `recycle()` 为 `true` | 区分「本连接的第一个包」与后续体块；`setRequestBody()` 也会置 `false` |
| `waitingForBodyMessage` | 发了 `GET_BODY_CHUNK` 或已知对端会自动发首片 | 防止重复索取，也用于收尾时判断要不要吞包 |
| `endOfStream` | `CL == 0`、收到空片、或 `replay` | 请求体读完，`refillReadBuffer()` 立即返回 `false` |
| `replay` | `setRequestBody(ByteChunk)` | 表单认证后重放：body 已缓存，不再向 httpd 索取 |
| `responseFinished` | `finishResponse()` 进入即置位 | 幂等：正常收尾与异常收尾只发一次 `END_RESPONSE` |

`replay` 这一支解释了一个常见现象：`FormAuthenticator` 保存请求体后重新 `forward`，AJP 下不会出现「body 已经读完了，重放时读不到」的错误，因为 `refillReadBuffer()` 开头就是

```java
if (replay) {
    endOfStream = true; // we've read everything there is
}
```

还有两个 `NO-OP` 值得知道，它们决定了 AJP 下哪些 HTTP 特性天然缺失：

```java
@Override
protected final void ack(ContinueResponseTiming continueResponseTiming) {
    // NO-OP for AJP
}

@Override
protected void earlyHints() throws IOException {
    // NO-OP for AJP
}
```

`Expect: 100-continue` 的中间响应与 `103 Early Hints` 都不会发给 httpd —— 前者由 httpd 自己处理（它才是面对客户端的那一端），后者在 AJP 下等于没有。

## What httpd must tell Tomcat

AJP 下 Tomcat 看不到客户端 socket，凡是要从「链路」里得到的信息，都得由 httpd 用属性塞进来：

| 信息 | 来源 | 注意 |
| :-- | :-- | :-- |
| 客户端地址 | `SC_A_REMOTE_ADDR` / `SC_A_REMOTE_HOST` | 不配 `RemoteIpValve` 也能直接拿到，这是 AJP 比「HTTP 反代 + X-Forwarded-For」省事的地方 |
| 协议与端口 | `SC_A_PROTOCOL` / `SC_A_SERVER_NAME` / `SC_A_SERVER_PORT` | `request.getScheme()` 在 AJP 下由它决定，不是 `http` 硬编码 |
| 认证结果 | `SC_A_REMOTE_USER` / `SC_A_AUTH_TYPE` | 见下一节 |
| TLS 信息 | `SC_A_SSL_CERT` / `CIPHER` / `SESSION` / `KEY_SIZE` / `SSL_KEY_SIZE` | 证书是 PEM 字节串，要解析就得配 `clientCertProvider` |
| 自定义属性 | `SC_A_REQ_ATTRIBUTE` + 名值对 | 必须命中 `allowedRequestAttributesPattern` |

`clientCertProvider` 这个字段在全树只有一个消费方，就是 `AjpProcessor`：HTTPS connector 的客户端证书由 JSSE 直接交给 `SSLSession`，用不到它；只有「证书是 httpd 传来的字节串、需要 Tomcat 自己解析成 `X509Certificate`」时才有意义。所以把它配在 HTTP connector 上不会有任何效果。

## Authentication splits in two

AJP 部署里最常见的误解是「Tomcat 还在做认证」。真实情况是认证归属由两个开关切成四象限：

| `tomcatAuthentication` | `tomcatAuthorization` | 行为 |
| :-- | :-- | :-- |
| `true`（默认） | `false`（默认） | 完全由 Tomcat 认证；httpd 传来的 `REMOTE_USER` 被忽略 |
| `false` | `false` | 直接信任 httpd：`SC_A_REMOTE_USER` 原样成为 `request.getRemoteUser()`，不再过 Realm |
| `false` | `true` | 认证归 httpd，授权仍归 Tomcat：`REMOTE_USER` 既成事实，但要过 `Realm` 判角色 |
| `true` | `true` | 与第一行等价（没有外部用户可授权） |

源码里的判断集中在一处：只有 `tomcatAuthorization || !tomcatAuthentication` 时，`SC_A_REMOTE_USER` 与 `SC_A_AUTH_TYPE` 才会被写进 `Request`。这就是为什么「前置已经做了 SSO，改 Tomcat 的 `UserDatabase` 却毫无效果」——在 `tomcatAuthentication="false"` 下，Tomcat 侧那个 Realm 根本不参与认证；反过来，如果忘了配 `tomcatAuthorization="true"`，`isUserInRole()` 又会一律返回 false。

另一个更危险的组合是 `tomcatAuthentication="false"` 而 httpd 侧没有配任何认证：此时 `getRemoteUser()` 恒为 `null`，应用若用「`getRemoteUser() != null` 即已登录」做判断，等于全站开放。

## Three guards that are on by default

AJP 在 11 里默认是「安全优先」的，三个闸都值得记住：

| 闸 | 默认 | 行为 |
| :-- | :-- | :-- |
| 监听地址 | **loopback** | 构造时 `setAddress(InetAddress.getLoopbackAddress())`，不再默认绑所有网卡 |
| `secret` / `secretRequired` | 必须配 | `start()` 里若 `secretRequired`（默认 true）而 secret 为空，直接抛异常，连接器起不来 |
| `allowedRequestAttributesPattern` | 不配即拒绝自定义属性 | 不在白名单的 `SC_A_REQ_ATTRIBUTE` → 403 + `CLOSE_CLEAN` |

第三条闸的启动检查长这样，异常类型是 `IllegalArgumentException`、消息键是 `ajpprotocol.noSecret`：

```java
public void start() throws Exception {
    if (getSecretRequired()) {
        String secret = getSecret();
        if (secret == null || secret.isEmpty()) {
            throw new IllegalArgumentException(sm.getString("ajpprotocol.noSecret"));
        }
    }
    super.start();
}
```

`secret` 的校验发生在解析完请求属性之后，且分两段判：带了但不等 → 403；一段都没带 → 也是 403。

```java
case Constants.SC_A_SECRET -> {
    requestHeaderMessage.getBytes(tmpMB);
    if (secret != null && !secret.isEmpty()) {
        secretPresentInRequest = true;
        if (!ConstantTime.equals(tmpMB.getByteChunk(), secret)) {
            response.setStatus(403);
            setErrorState(ErrorState.CLOSE_CLEAN, null);
        }
    }
}
...
// Check if secret was submitted if required
if (secret != null && !secret.isEmpty() && !secretPresentInRequest) {
    response.setStatus(403);
    setErrorState(ErrorState.CLOSE_CLEAN, null);
}
```

比较用 `ConstantTime.equals()` 而不是 `String.equals()`，防的是逐字节比较的时序侧信道。想跑明文 AJP（比如同机 httpd、只绑 loopback 的开发机），必须显式写 `secretRequired="false"` 才起得来——但这时候如果再顺手把 `address` 放开成 `0.0.0.0`，就等于把「无需认证的二进制入口」暴露给全网，这正是 Ghostcat 那类漏洞的形态。`allowedRequestAttributesPattern` 是同一类问题的正面防线：早期实现允许 httpd 往 Tomcat 塞任意 request attribute，现在未匹配白名单的属性会记一条 `ajpprocessor.unknownAttribute` 并直接 403。

## Compared with HTTP/1.1

| 维度 | HTTP/1.1 | AJP |
| :-- | :-- | :-- |
| 报文 | 文本，要解析 | 二进制定长包，指针移动 |
| 请求体 | 推流，`Content-Length` / chunked | 拉取，Tomcat 发 `GET_BODY_CHUNK` 索取 |
| 响应定界 | CL / chunked / 断连 | `END_RESPONSE` 包，天然定界 |
| 连接复用 | `Keep-Alive` 头 + `maxKeepAliveRequests` | `END_RESPONSE` 的 reuse 字节 |
| sendfile | 支持（PENDING → Poller 搬字节） | 构造时强制关闭 |
| 协议升级 | h2c、WebSocket | 不支持 |
| `100-continue` / `103` | 支持 | `ack()` / `earlyHints()` 都是 NO-OP |
| 客户端地址 | socket 对端 | 由 httpd 通过 `SC_A_REMOTE_ADDR` 告知 |
| 认证 | 容器内 Realm | `tomcatAuthentication=false` 时直接信任 httpd 的 `REMOTE_USER` |
| 前置依赖 | 任意反代或直连 | 必须有能说 AJP 的 httpd / 网关 |

## Operating it

典型配置（Tomcat 侧）：

```xml
<Connector protocol="AJP/1.3"
           address="10.0.0.5" port="8009"
           secret="a-long-random-string"
           maxThreads="400"
           keepAliveTimeout="15000" />
```

三处容易漏：

- **`address`**：默认 loopback，跨机部署不写就是 `Connection refused`，而 httpd 侧只表现为 `503` 或空响应，排查方向容易跑偏；
- **`secret`**：httpd 侧要把同一个值写进 `ProxyPass` 的 `secret=` 参数（mod_jk 则是 `worker.ajp13.secret`），两边不一致就是稳定 403；
- **`keepAliveTimeout`**：不写时继承 `connectionTimeout = -1`，也就是「空闲连接永不过期」。httpd 崩溃或网络静默断开后，Tomcat 侧的连接、`Processor` 与文件描述符会一直挂着，直到 TCP keepalive（`soKeepAlive` 默认也是 null，即不启用）或进程重启。生产上应显式给一个 15–60 秒的值。

关于容量，AJP 有一个与 HTTP 不同的换算关系：**连接数不等于线程占用**。`END_RESPONSE` 发出后 `service()` 返回 `SocketState.OPEN`，`Processor` 被回收、连接重新注册进 Poller 等下一个包，worker 线程立即归还。所以 `maxThreads` 要对齐的不是「httpd 到 Tomcat 的连接数」（那个数通常只有几十，取决于 httpd 的 `MaxRequestWorkers` 与连接复用），而是**同时在途的请求数**。前置压测时若看到 httpd 侧排队而 Tomcat 线程池空闲，多半是 `maxConnections`（默认 8192，AJP 下几乎碰不到）之外的别处限流。

要看什么，JMX 的名字与 HTTP connector 同构，前缀是协议名：

| MBean | 名字示例 | 看什么 |
| :-- | :-- | :-- |
| `ThreadPool` | `Catalina:type=ThreadPool,name="ajp-nio-8009"` | `currentThreadsBusy` / `connectionCount` |
| `GlobalRequestProcessor` | `Catalina:type=GlobalRequestProcessor,name="ajp-nio-8009"` | 吞吐、`processingTime`、错误数 |
| `Connector` | `Catalina:type=Connector,port=8009` | `stateName`、暂停恢复 |

`Processor` 的实例数受两个 `processorCache` 影响（`AbstractProtocol` 的 200 与 `socket.processorCache` 的 0），机制与 HTTP 完全一致，见 [Connector](/docs/CS/Framework/Tomcat/Connector.md?id=what-the-base-class-holds)。

## Common Pitfalls

1. **`secretRequired="false"` + `address="0.0.0.0"`**：把无认证的二进制入口开给全网，请求可以绕过前置的所有 ACL、`mod_rewrite` 与 WAF。要跑明文 AJP，绑回 loopback。
2. **跨机部署忘了 `address`**：默认 loopback，表现为 httpd 报 503 / 空响应，Tomcat 日志里什么都没有。
3. **`connectionTimeout` 默认 -1**：`keepAliveTimeout` 继承它，半开连接不过期；对端异常消失后连接与 `Processor` 长驻。
4. **`packetSize` 调小无效**：`Math.max()` 静默吞掉；调大还要确认对端能收，`mod_proxy_ajp` 的缓冲是固定的，实践里基本不用改。
5. **以为 `tomcatAuthentication="false"` 就是「免认证」**：它只是把认证结果的决定权交给 httpd；httpd 没配认证时 `getRemoteUser()` 为 `null`。
6. **WebSocket / h2c 走 AJP**：`getUpgradeProtocol()` 恒 `null`，握手永远失败；需要一条 HTTP connector 或前置单独反代。
7. **`Expect: 100-continue` 在 AJP 下等不到中间响应**：`ack()` 是 NO-OP，浏览器看到的是「等一会儿直接出结果」。
8. **把 `clientCertProvider` 配在 HTTP connector 上**：全树只有 `AjpProcessor` 消费它，配错地方静默无效。
9. **`SC_A_CONTEXT` 不再生效**：11 里它是 `Unused`，想在 httpd 里指定 context 只能改 URI 前缀，靠 `Mapper` 去映射。

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)
- [TLS](/docs/CS/Framework/Tomcat/TLS.md)
- [HTTP2](/docs/CS/Framework/Tomcat/HTTP2.md)
- [Security](/docs/CS/Framework/Tomcat/Security.md)
- [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)

## References

1. [Tomcat 11.0 AJP Connector Configuration](https://tomcat.apache.org/tomcat-11.0-doc/config/ajp.html)
2. [The AJP Protocol](https://tomcat.apache.org/connectors-doc/ajp/ajpv13a.html)
3. [Apache httpd mod_proxy_ajp](https://httpd.apache.org/docs/2.4/mod/mod_proxy_ajp.html)
4. [CVE-2020-1938（Ghostcat）与 AJP 属性注入](https://tomcat.apache.org/security-9.html)

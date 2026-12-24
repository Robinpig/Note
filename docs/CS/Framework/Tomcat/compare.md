## Introduction

Java 三大 Web 容器（Tomcat / Jetty / Undertow）的对比资料绝大多数停在两个问题上：「谁快」和「谁省内存」。这两个问题都没有稳定答案——它们都是同一代 benchmark 的产物，而三家的线程模型、缓冲模型这些年各自改了两到三轮。真正决定选型的是六个能从源码里读出确定答案的维度：

1. **Servlet 层在架构里的位置**——决定你能不能把它当纯 HTTP 库用、以及规范升级时它怎么变。
2. **请求在哪条线程上跑，谁拥有「切换时机」**——决定阻塞代码会不会打死事件循环、以及虚拟线程能不能救你。
3. **内存与缓冲区归谁所有、什么时候归还**——决定「谁省内存」不是一句口号，而是分别看空闲连接、活跃请求和线程数。
4. **默认限额与 HTTP 合规边界**——决定迁移时冒出来的是 413、431、连接重置，还是更难发现的前后端解析分歧。
5. **版本线怎么切**——决定升级是换 jar 还是换编程模型。
6. **扩展、部署与运维接口**——决定你是改 `server.xml`、装 Handler，还是在代码里 `addServlet`。

> [!NOTE]
> 第一性的选型问题是：**你的应用里阻塞调用有多普遍**。全是 JDBC / 远程 RPC / 文件 IO，就选把线程成本做得最低的那个；真能做到端到端非阻塞，才轮到比谁的单位连接开销小。第二个问题是**你的入口最怕什么**：是空闲连接多、是上传大、还是前面挂了行为不一致的代理。

> 源码基准：Tomcat 11.0.30、Jetty 12.1.16、Undertow core 2.4.4.Final。文中路径均相对各自主源码根，不标行号。

## Version baseline

三家版本均为 2026-12-23 从 Maven Central 实测，字节码基线从各自主构件 `.class` 头 8 字节读出。

| 维度 | Tomcat | Jetty | Undertow |
| :-- | :-- | :-- | :-- |
| 当前主线 | 11.0.30 | 12.1.16 | core 2.4.4.Final；servlet 2.3.27.Final |
| 维护线 | 10.1.63、9.0.125 | 12.0.42、11.0.26、10.0.26 | 无 3.x；servlet 从未发 2.4.x |
| Java 基线 | Java 17（class 61） | Java 17（class 61） | core Java 17（61）；servlet Java 11（55） |
| Servlet 版本 | Servlet 6.1（Jakarta EE 11） | ee10 = Servlet 6.0；ee11 = Servlet 6.1 | Servlet 6.0 |
| 规范实现形态 | 单一 `tomcat-embed-core` 内建 | 拆成 `jetty-server` / `jetty-http` / `jetty-io` 等模块，ee10 与 ee11 平行 | 拆成 `undertow-core`（纯 HTTP/XNIO）与 `undertow-servlet`（Servlet 适配） |

<div style="text-align: center;">

![三容器版本线与规范代次](./img/compare-version-lines.svg)

</div>

<p style="text-align: center;">图 1. 版本线与规范代次：Tomcat 一条主线绑一个 EE 代次；Jetty 并行维护 ee10 与 ee11；Undertow core 与 servlet 版本号不同步。</p>

选型时先看这一列：**Tomcat 11 绑死 Servlet 6.1 / EE 11**，升级容器就是升级规范；**Jetty 12 把 ee10、ee11 做成两套可并行部署的模块**，旧应用与新应用可以共存在一个 Jetty 实例；**Undertow 的 core 与 servlet 拆成两个坐标**，core 本身不依赖 Servlet 规范，这也是它能被 WildFly / Quarkus 当纯 HTTP 层使用的原因。

## Architecture and dependency direction

三家对「HTTP 层和 Servlet 层是什么关系」给出了三种不同回答。

| 维度 | Tomcat | Jetty | Undertow |
| :-- | :-- | :-- | :-- |
| 分层方式 | 内聚在一个工程，`coyote`（HTTP）→ `catalina`（Servlet 容器） | `jetty-http` / `jetty-io` → `jetty-server` → `jetty-ee10-*` / `jetty-ee11-*` | `undertow-core`（XNIO + HTTP）→ `undertow-servlet`；Servlet 是可选扩展 |
| 纯 HTTP 使用 | 不现实：Connector 与 Container 强绑定 | 可以只用 `jetty-server`/`jetty-http`，但仍是 Servlet 风格的 `Handler` 树 | 最自然：`Undertow.builder().addHttpListener().setHandler(exchange -> ...)` 不需要 `undertow-servlet` |
| Servlet 适配层 | `org.apache.catalina.connector` + `coyote` | `jetty-server/Handler` → `ServletHandler` | `ServletInitialHandler` 包在 `HttpHandler` 外面 |
| 规范升级的代价 | 换大版本（10 → 11 对应 Servlet 5 → 6） | 切 `ee10` / `ee11` 模块即可 | 换 `undertow-servlet` 版本；core 不受影响 |

<div style="text-align: center;">

![三容器架构与依赖方向草图](./img/compare-architecture-sketch.svg)

</div>

<p style="text-align: center;">图 2. 架构与依赖方向：Tomcat 是上下层；Jetty 是「HTTP/IO 内核 + 可插拔 EE 规格」；Undertow 是「core 提供 HTTP 与 Handler，Servlet 只是一层适配」。</p>

这个差别在实践里的表现很直接：

- **想写网关 / 代理 / 自定义 HTTP 协议处理**，Undertow core 最轻，不背 Servlet 概念；Jetty 也能做，但要接受 `Handler` 回调模型；Tomcat 基本不往这个方向选。
- **想在一个进程里同时接 Servlet 6.0 和 6.1 应用**，现在只有 Jetty 12 的 ee10 / ee11 双部署是原生支持。
- **只关心标准 Servlet 应用、生态与工具链**，Tomcat 的「全部内置」意味着更少组装决策，代价是耦合更深。

## Protocol and specification coverage

| 维度 | Tomcat 11.0.30 | Jetty 12.1.16 | Undertow 2.4.4 |
| :-- | :-- | :-- | :-- |
| 实现的协议 | HTTP/1.1、HTTP/2（h2 / h2c）、AJP（可选）、WebSocket | HTTP/1.1、HTTP/2、HTTP/3（QUIC，需 `jetty-quic` 模块）、FastCGI（旧模块） | HTTP/1.1、HTTP/2（h2 / h2c）、WebSocket；不支持 AJP |
| 协议切换 | 通过 `UpgradeProtocol` 与 ALPN | 通过 `ConnectionFactory` 在 Connector 上并排注册 | 通过 `HttpUpgradeListener` 切到 HTTP/2 或 WebSocket |
| HTTP 合规的抓手 | 解析器内建校验，少数开关（如 `rejectIllegalHeader`） | `HttpConfiguration.setHttpCompliance(HttpCompliance.*)`、`setUriCompliance`、Cookie 合规 | `UndertowOptions.ALLOW_*` 一组布尔项，默认关闭危险行为 |
| 默认合规档 | HTTP/1.1 解析器按 RFC 9112 校验，非法头直接 400 | `HttpCompliance.RFC9110`（默认），只放行 `LF_HEADER_TERMINATION` 一项违规 | 解析器逐字符校验，`ALLOW_UNKNOWN_PROTOCOLS` 等默认 false |
| 请求解析超时 | `connectionTimeout` 覆盖建连与请求头读取 | `_idleTimeout` 管空闲；解析超时由 `HttpConfiguration` 的 idle timeout 约束 | `NO_REQUEST_TIMEOUT` + 可选 `REQUEST_PARSE_TIMEOUT`（默认关闭） |

重点不在「支持哪些协议」——三家都覆盖 HTTP/1.1 与 HTTP/2——而在**协议切换放在哪一层**：

- Tomcat 的 HTTP/2 是 Connector 上的 `UpgradeProtocol`，h2c 走升级，TLS 下走 ALPN。
- Jetty 的 HTTP/2 和 HTTP/1.1 是并列的 `ConnectionFactory`，由 ALPN 或预读字节选择，切换点明确。
- Undertow 把 HTTP/2 当成 `HttpHandler` 上的 `HttpUpgradeListener` 升级，core 层只认 HTTP/1.1 与升级后的交换。

## Request lifecycle and thread ownership

### Accept and IO threads

| 维度 | Tomcat | Jetty | Undertow |
| :-- | :-- | :-- | :-- |
| 网络层 | Java NIO / NIO2，`NioEndpoint` / `Nio2Endpoint` | `SelectorManager` 管理 `ManagedSelector`，连接交给 `SelectChannelEndpoint` | XNIO：`XnioWorker` 管 IO 线程与 worker 线程 |
| Accept 线程 | `Acceptor`（`acceptorThreadCount` 默认 1） | `SelectorManager` 内固定 accept 线程 | XNIO worker 内部 accept 线程 |
| IO 线程 | `Poller`（`pollerThreadCount` 默认 2，或 `min(2, cores/2)`） | 每个 `ManagedSelector` 一个线程，默认 `selectors = cores` | `ioThreads`，默认 `max(cpus, 2)` |
| 业务线程 | `Executor`，默认 `maxThreads=200`，队列 `acceptCount=100` | `ThreadPool`，默认 `minThreads=8`、`maxThreads=200` | worker 线程池，默认 `ioThreads * 8` |
| 连接接收与读事件 | Acceptor 只负责 `accept`，注册到 Poller；Poller 读数据后交给 Executor | Selector 读数据，`HttpConnection` 解析；命中应用逻辑后交给 `ThreadPool` 或直接内联 | IO 线程读数据、解析请求；`HttpHandler` 若声明阻塞，才派到 worker 线程 |

### Where the switch happens

- **Tomcat**：IO 线程（Poller）只做读取与解析，**请求一进入 Servlet 容器就交给 Executor**。你在 `service()` 里阻塞，阻塞的是业务线程，IO 线程继续服务其他连接。
- **Jetty**：请求处理默认在 `ManagedSelector` 线程上调用 `Handler`，只有当事务被显式标记 `startAsync` 或走 `ThreadPool` 派发时才切换。Servlet 层通过 `ServletChannel` 在需要时把阻塞点交给线程池。
- **Undertow**：`HttpHandler` 默认在 IO 线程执行；只有包装成 `BlockingHandler`（或自动检测到阻塞调用）才派到 worker。**这是三者里唯一把「切不切线程」交给 Handler 类型决定的**，写错一个普通 `HttpHandler` 就能把 IO 线程堵死。

<div style="text-align: center;">

![三容器线程切换点草图](./img/compare-thread-switch-sketch.svg)

</div>

<p style="text-align: center;">图 3. 线程切换点：Tomcat 在进入容器时切；Jetty 在 Handler 链上按事务状态切；Undertow 由 Handler 本身是否 Blocking 决定。</p>

### Blocking, virtual threads, and backpressure

| 维度 | Tomcat 11 | Jetty 12 | Undertow 2.4 |
| :-- | :-- | :-- | :-- |
| 虚拟线程 | 支持 `Executor` 换成虚拟线程执行器；Servlet 6.1 下 `service()` 阻塞不再占平台线程 | 支持 `ThreadPool` 换虚拟线程 executor；需确认模块与 `HttpConfiguration` 的兼容 | core 基于 XNIO 平台线程池；虚拟线程只能替换业务派发，不能替换 XNIO IO 线程 |
| 端到端非阻塞 | Servlet 3.1 async；但容器内部仍是传统线程模型 | `HttpConnection` / `Handler` 全链路可非阻塞，`Content.Chunk` 自带流控 | core 的 `HttpHandler` 全链路异步，`Sender` / `Receiver` 有明确背压 |
| 背压手段 | Servlet async 写阻塞由业务线程承担；读超限靠 `maxSwallowSize` 等 | `Content.Chunk` 的 `RetainableByteBuffer` + `Demand` 回调，下游不申请就不读 | `Receiver` 的 `pause()` / `resume()` 与 `Sender` 的写出队列 |
| 最痛的点 | 线程数给足就稳，给不足就排队在 Executor | 阻塞 Handler 会占住 Selector 线程，必须显式派发 | 普通 `HttpHandler` 里直接调 JDBC 会堵 IO 线程 |

## Memory and buffer ownership

线程模型回答「谁在什么时候跑」，内存模型回答「这份请求状态放在哪、归谁所有、什么时候归还」。三家默认值刚好是三种哲学：Tomcat 把连接缓冲放在堆上，随连接生命周期持有，连接关闭才回池；Jetty 与 Undertow 默认优先直接内存，但 Jetty 用引用计数把 buffer 包成 `Content.Chunk`，Undertow 用 `PooledByteBuffer` 加完成监听器在 exchange 结束时统一归还。

<div style="text-align: center;">

![内存与缓冲区所有权](./img/compare-buffer-ownership-sketch.svg)

</div>

<p style="text-align: center;">图 4. 内存与缓冲区所有权：上两排是默认缓冲与归还契约，底排是空闲 keep-alive 连接的内存画像。</p>

| 维度 | Tomcat 11.0.30 | Jetty 12.1.16 | Undertow 2.4.4 |
| :-- | :-- | :-- | :-- |
| 默认读写缓冲 | `appReadBufSize=8192`、`appWriteBufSize=8192`（`SocketProperties`） | 输入 `inputBufferSize=8192`，输出 `outputBufferSize=32768`；请求 / 响应头各 8192，最大响应头 16384（`HttpConfiguration`） | Builder 按堆分档：小于 64MB 用 512B 非直接；小于 128MB 用 1KB 直接；否则 16KB 减 20 字节的直接缓冲（`Undertow.Builder`） |
| 堆内还是堆外 | **堆内**：`directBuffer=false`、`directSslBuffer=false` | **堆外**：`useInputDirectByteBuffers=true`、`useOutputDirectByteBuffers=true` | 默认堆外；只有极小堆才退回堆内 |
| 所有权单位 | `SocketBufferHandler` 持读写两个 `ByteBuffer`，由 `NioChannel` 持有 | `HttpConnection._requestBuffer` 是 `RetainableByteBuffer`；交给应用的是 `Content.Chunk`，靠 `retain()` / `release()` 计数 | 每次读事件借一个 `PooledByteBuffer`；作为 attachment 挂在 `HttpServerExchange` 上，例如 `BUFFERED_REQUEST_DATA` |
| 池与回收 | `SynchronizedStack<NioChannel>`；连接关闭时 `NioChannel` 回池，下次建连接直接复用 | `ArrayByteBufferPool`：4KB 线性分档，最高 64KB 档；堆 / 直各一组桶，默认预算各为 `maxMemory()/8` | `DefaultByteBufferPool(direct, bufferSize, -1, 4)`：每线程缓存 4 个，全局队列关闭 |
| 空闲连接是否占缓冲 | **占**：channel 建立时读写缓冲一起分配，空闲 keep-alive 也持有约 16KB 堆 | 读完即 `releaseRequestBuffer()`；空闲连接不长期占请求缓冲，写响应时才取输出缓冲 | 读事件结束立即 `close()`；只有 pipelining 剩下 `extraBytes` 时才把 pooled buffer 留在连接上 |
| 忘了归还的表现 | 交给 GC；池不收缩，`SynchronizedStack` 最多保留池上限个 `NioChannel` | 池的 `reserved` 不降、`ArrayByteBufferPool` 统计里 in-use 上升，可用泄漏检测定位 | `DirectMemory` 持续上涨；缺缓冲时直接再向 JVM 申请，不会报「池满」 |

### Buffer source and default sizes

Tomcat 的 `SocketProperties` 默认值决定了一条连接从建立起就占住 8KB 读缓冲 + 8KB 写缓冲，并且两个都是**堆内** `ByteBuffer`。TLS 场景也不改，`directSslBuffer` 默认 false。`NioEndpoint` 在 `setSocketOptions` 时从 `nioChannels`（一个 `SynchronizedStack<NioChannel>`）里取 `NioChannel`，取不到才新建一个 `NioChannel` + `SocketBufferHandler`。也就是说，Tomcat 的「缓冲」是连接通道的一部分，而不是按请求借还。

Jetty 的 `HttpConfiguration` 默认就把输入 / 输出缓冲都指向直接内存，请求头 8KB、响应头 8KB、响应头最大 16KB、输出缓冲 32KB。输出缓冲的 32KB 是配置上限，不是每条空闲连接都预分配；真正的请求读取缓冲 `_requestBuffer` 是由 `HttpConnection` 按需获取的。

Undertow 的缓冲大小不是常量，而是由 `Runtime.maxMemory()` 分档决定：堆小于 64MB 时选 512 字节非直接缓冲，小于 128MB 时选 1KB 直接缓冲，否则选 16KB 减 20 字节（这 20 字节是给协议头预留的空间）。默认 `directBuffers=true`，所以常规服务就是 16KB 直接缓冲。

### Pool budget and release contract

Tomcat 的池大小由 `bufferPool` 与 `bufferPoolSize` 决定。默认两者都是 -2：`SocketProperties.getActualBufferPool()` 只有在 `Runtime.maxMemory() > Integer.MAX_VALUE`（即堆大于 2GiB）时才按 `(maxMemory / 32) / (readBuf + writeBuf + overhead)` 计算池容量；堆不超过 2GiB 时直接返回 0，也就是**不池化**，连接关闭后 `NioChannel` 交给 GC。4GiB 堆对应约 8192 个 `NioChannel`（128MiB 预算除以 16KiB），8GiB 堆约 16384 个。池满后多出来的连接关闭即被回收，不会无限涨。

Jetty 默认 `new ArrayByteBufferPool()`：按 4KB 步长线性分档，最高 64KB 一档，堆与直接内存各一份预算；`maxHeapMemory` / `maxDirectMemory` 传 0 时采用 `Runtime.maxMemory()/8` 的启发值。默认每桶数量不设上限（`maxBucketSize=Integer.MAX_VALUE`），靠总字节预算兜底。请求缓冲由 `HttpConnection.ensureRequestBuffer()` 按需取，解析完成或 buffer 耗尽后 `releaseRequestBuffer()` 归还；交给应用时用 `Content.Chunk.asChunk(buffer, false, _requestBuffer)` 包装并 `retain()`，应用消费完必须 `release()`。任何一个 `Chunk` 漏释放，都会让对应 buffer 回不了池、`reserved` 水位不降。

Undertow 默认 `DefaultByteBufferPool(directBuffers, bufferSize, -1, 4)`。第三个参数 `maximumPoolSize=-1` 表示全局队列不可用，第四个 `threadLocalCacheSize=4` 表示每个线程缓存最多 4 个 buffer。`PooledByteBuffer.close()` 归还时先尝试放回线程本地缓存，缓存满或超过 `allocationDepth` 才走 `queueIfUnderMax()`；因为全局队列关闭，多余的 buffer 直接交给 `DirectByteBufferDeallocator.free` 释放。读循环在 `HttpReadListener.handleEventWithNoRunningRequest` 里每次读事件 `allocate()` 一个 `PooledByteBuffer`，解析完请求头且无剩余就 `finally` 中 `close()`；有 pipelining 剩余字节则作为 `extraBytes` 挂在连接上，等下一个请求消费。Servlet 层回推已读字节时，`Connectors.ungetRequestBytes` 把 buffer 挂到 exchange 的 `BUFFERED_REQUEST_DATA`，并注册 `ExchangeCompletionListener` 在 exchange 完成时统一关闭。

### Who actually saves memory

- **空闲 keep-alive 连接多，Jetty / Undertow 更省**。Tomcat 每个打开连接固定持有约 16KB 堆（8KB 读 + 8KB 写），默认 `maxConnections=8192` 时就是约 128MB 堆，且这部分不随请求是否活跃变化。Jetty 在请求读完后释放 `_requestBuffer`，Undertow 在每次读事件后归还 pooled buffer，空闲连接不压着大块缓冲。
- **活跃请求并发高，Tomcat 的账最可预测**。固定 16KB/连接，乘以连接数就是上界；堆大小一到 `maxMemory()/32` 预算以上，池子稳定在固定容量，没有引用计数、没有跨 handler 的归还责任。
- **Jetty 的内存成本在池预算与引用计数**。默认输入 / 输出都走直接内存，`maxMemory()/8` 是每类缓冲的默认池预算；真正要盯的是 `Content.Chunk` 的 `retain()` / `release()` 是否配对，以及异步处理里 Chunk 是否被长生命周期对象持有。
- **Undertow 的内存成本更像线程缓存**。每线程最多 4 个 16KB 直接缓冲，约 64KB/线程；默认 16 个 IO 线程约 1MB，200 个 worker 线程约 12.8MB 常驻 direct 缓冲。线程数越多，这部分固定成本越高；同时 IO 线程上借还的 buffer 也来自同一套池。
- **总结**：Tomcat 用堆换「每连接可预测」，Jetty 用池预算换「空闲不占地」，Undertow 用线程本地缓存换「读时借还」。没有全局赢家，只有你的连接画像更像哪一种。

## Default limits and HTTP compliance

迁移时最常见的三个症状——413、431、连接重置——通常不是业务代码问题，而是入口容器默认限额不同。更隐蔽的是 `Content-Length` / `Transfer-Encoding` 组合的判定差异，它决定前后端解析不一致时是否存在请求走私边界。

<div style="text-align: center;">

![默认限额与 HTTP 合规](./img/compare-limits-compliance-sketch.svg)

</div>

<p style="text-align: center;">图 5. 默认限额与 HTTP 合规：同一种大请求，三家分别在哪一层拒绝；底部是排查顺序。</p>

### Default limits at a glance

| 限额 | Tomcat 11.0.30 | Jetty 12.1.16 | Undertow 2.4.4 |
| :-- | :-- | :-- | :-- |
| 请求头总字节 | `maxHttpHeaderSize=8192`；`maxHttpRequestHeaderSize` / `maxHttpResponseHeaderSize` 默认 -1，回落 8192 | `requestHeaderSize=8192`；`responseHeaderSize=8192`，`maxResponseHeaderSize=16384` | `MAX_HEADER_SIZE=1048576`（1 MiB） |
| 请求头数量 | `maxHeaderCount=100`（`AbstractProtocol` 通过 `MimeHeaders.setLimit` 生效） | 无独立计数默认值，只受 8KB 总字节约束 | `MAX_HEADERS=200` |
| 表单 / 查询参数 | `maxParameterCount=1000`；`maxPartCount=50`，`maxPartHeaderSize=512` | `FormFields` 默认 1000 个字段 | `MAX_PARAMETERS=1000`；`MAX_COOKIES=200` |
| 表单体大小 | `maxPostSize=2 MiB`（只作用于容器自动解析的表单 POST） | `FormFields` 默认 200,000 字节（约 195KB） | 无单独表单上限，受 `MAX_ENTITY_SIZE` 约束 |
| 通用请求体上限 | **无全局上限**；`maxSwallowSize=2 MiB` 只决定错误时吞掉多少未读 body | **无全局上限**；`SizeLimitHandler` 需显式挂载，超限返回 413 | `MAX_ENTITY_SIZE=2 MiB`；`MULTIPART_MAX_ENTITY_SIZE` 默认同为 2 MiB |
| 空闲 / keep-alive 超时 | `connectionTimeout` 默认 60000ms（`server.xml` 模板常写 20000）；`keepAliveTimeout` 未设时回落 | `AbstractConnector._idleTimeout=30000ms` | `Undertow.Builder` 给 HTTP listener 设 `NO_REQUEST_TIMEOUT=60000ms`；`REQUEST_PARSE_TIMEOUT` 默认 -1（关闭） |
| 队列与连接数 | `maxConnections=8192`、`acceptCount=100`、`maxKeepAliveRequests=100` | `acceptQueueSize=0`（取决于 JDK 默认）、`idleTimeout=30000ms` | `DEFAULT_MAX_QUEUED_READ_BUFFERS=16`；连接数无硬编码上限，由 XNIO / 系统 fd 决定 |

### 413, 431, and connection resets

同样一个「上传 10MB」的请求，三家给出的失败方式完全不同：

- **Undertow 默认就会 413**。`MAX_ENTITY_SIZE` 默认 2MiB 是全局请求体硬上限，`Connectors` 捕获 `RequestTooBigException` 后在响应未开始时置 413；multipart 超限由 `MultiPartParserDefinition` 直接置 413。从 Tomcat / Jetty 迁到 Undertow，首先撞到的就是这堵 2MiB 墙，需要显式调大 `MAX_ENTITY_SIZE` 与 `MULTIPART_MAX_ENTITY_SIZE`（或对流式上传用 `receive` 逐块消费）。
- **Jetty 默认不拦大 body，但表单有单独上限**。原始请求体没有全局上限；`FormFields` 默认 200,000 字节，表单字段超过 1000 个或总长度超过 200,000 字节会抛 413 `form too large`。如果想统一做请求体限制，需要显式挂 `SizeLimitHandler`，超限才返回 413。
- **Tomcat 默认也没有全局 body 上限**。`maxPostSize=2MiB` 只是容器自动解析表单（`application/x-www-form-urlencoded` / multipart 表单）时的参数上限，超限抛 `InvalidParameterException` / `IllegalStateException`，并不是 HTTP 413。如果 Tomcat 前面有 nginx 返回 413，先查 nginx 的 `client_max_body_size`；Tomcat 侧要限制大 body，通常靠 `maxSwallowSize` 控制容器愿意吞多少未读 body。

**431 基本只指向 Jetty**。Jetty 的 `HttpParser.addAndCheckHeadersSize` 在请求头总字节超过 `requestHeaderSize` 时抛 431（若超限发生在请求行 URI 状态则是 414）。Tomcat 请求头过大时，`Http11InputBuffer` 抛 `IllegalArgumentException("iib.requestheadertoolarge.error")`，由 `Http11Processor` 转成 400；头数量超过 `maxHeaderCount` 也走 400。Undertow 请求头块超过 `MAX_HEADER_SIZE`（1MiB）时，`HttpReadListener` 直接往 channel 写硬编码的 `HTTP/1.1 400 Bad Request` + `Connection: close` 并关连接，这发生在创建 exchange 之前，所以访问日志里可能根本没有这条记录；头数量超过 `MAX_HEADERS` 由 `RequestParser.addHeader` 抛 `BadRequestException`，同样 400。

**客户端看到连接重置 / 空响应**，常见三条路径：

1. Undertow 的 1MiB 头硬编码拒绝：容器直接写 400 并关闭，如果客户端还在发送请求体，TCP 层可能表现为 reset，且没有 access log。
2. Tomcat 的 `maxSwallowSize=2MiB`：应用没读完 body 就返回错误响应，Tomcat 最多替你把 2MiB 未读 body 吞掉；超过这个量就直接关连接，客户端可能在上传过程中看到 reset。
3. 空闲超时不一致：Tomcat 默认 60s、Jetty 默认 30s；如果前置代理的 idle timeout 比后端长，代理复用的连接可能已经被后端关掉，表现为 502 / reset。把代理与容器的 keep-alive 超时对齐，通常比调大线程数更有效。

### Request smuggling boundaries

| 情况 | Tomcat 11.0.30 | Jetty 12.1.16（默认 `RFC9110`） | Undertow 2.4.4 |
| :-- | :-- | :-- | :-- |
| 多个 `Content-Length` | 400（`Request.getContentLengthLong()` 抛 `IllegalArgumentException`，`badRequest("http11processor.request.multipleContentLength")`） | 400（`MULTIPLE_CONTENT_LENGTHS` 是违规项；即使值相同也拒绝） | 400 + close（`Connectors.areRequestHeadersValid` 返回 false） |
| `Transfer-Encoding` + `Content-Length` | **不返回 400**：TE 生效、移除 `Content-Length`，并强制 `keepAlive=false` 关闭连接 | 400（`TRANSFER_ENCODING_WITH_CONTENT_LENGTH` 违规） | 400 + close（同一校验函数返回 false） |
| 多个 `Transfer-Encoding` | 按解析结果处理，非法编码 400 | 400 | 400 + close |
| Host 头问题 | 绝对 URI 的 host 与 `Host` 头不一致时 400；重复 Host 400 | 默认拒绝重复 Host / authority 不一致 | `HostHeaderHandler` 包在根 handler 外，缺失或重复 Host 返回 400 |
| 非法字符与转义 | 请求行与头按 RFC 9112 token 校验，非法即 400 | `UriCompliance.DEFAULT` 拒绝非法 URI；`HttpCompliance.RFC9110` 只放行 `LF_HEADER_TERMINATION` | `ALLOW_UNESCAPED_CHARACTERS_IN_URL=false`、`ALLOW_ENCODED_SLASH=false`、`ALLOW_UNKNOWN_PROTOCOLS=false` |

这张表里最值得单独拎出来的是 **Tomcat 对 `TE + CL` 的处理**：它不是 400，而是按 TE 解析、删掉 CL，并且**强制关闭连接**，不让这个连接被复用。只要前置代理同样按 TE 解析，这样是安全的；真正危险的是前面某个代理按 CL 解析、Tomcat 按 TE 解析且连接又被复用——所以有人会在入口层直接拒绝 `TE + CL`，而不是依赖容器兜底。

Jetty 的 `HttpCompliance` 是一个总开关，默认 `RFC9110` 已经把多个 CL、TE+CL 都列为违规；`LEGACY` / `RFC2616_LEGACY` 才会放行它们，这两个档只应用于完全可信的内部回环链路，不能挂到面向公网的 listener 上。Undertow 的默认值最严格：`areRequestHeadersValid` 对 TE+CL、多个 TE 值、多个 CL 值一律返回 false，在 handler 执行前就 400 + close。代价是它的头大小上限默认 1MiB，比 Tomcat / Jetty 的 8KB 宽得多；如果 Undertow 直接暴露公网，建议把 `MAX_HEADER_SIZE` 调到与前置代理一致，否则 1MiB 的请求头会吃掉更多连接内存。

## Extension and configuration model

| 维度 | Tomcat | Jetty | Undertow |
| :-- | :-- | :-- | :-- |
| 配置入口 | `server.xml` + `Context` 描述符 + `web.xml` | 代码优先：`Server` → `Connector` → `Handler` 树；也可用 XML / 模块 | 代码优先：`Undertow.builder()` → `HttpHandler` 链 |
| 扩展点 | `Valve`、`LifecycleListener`、`ServletContainerInitializer` | `Handler`、`ConnectionFactory`、`ServerChannel` | `HttpHandler`、`ExchangeCompletionListener`、`HttpUpgradeListener` |
| 过滤器 / 拦截链 | Servlet `Filter` + Tomcat `Valve` | Servlet `Filter` + Handler 包装 | Servlet `Filter` + `HttpHandler` 包装 |
| 嵌入式启动 | `Tomcat` 类，或 `Spring Boot` 的 `TomcatServletWebServerFactory` | `Server` + `ServerConnector` + `ServletContextHandler`，或 `Maven plugin` | `Undertow.builder().addHttpListener(port, host).setHandler(...)` |
| 配置层数 | 最多：容器、Connector、Host、Context、Wrapper 五层 | 中：Server、Connector、Handler 链 | 少：Builder、Listener、Handler 链 |

Tomcat 的 `Valve` 是容器级拦截，能拿到完整的请求与响应，适合做访问日志、限流、鉴权；Jetty 的 `Handler` 是组合式的，每个 Handler 可以决定是否调用 `chain.doHandle()`，天然支持「挂一个前置处理器」；Undertow 的 `HttpHandler` 是函数式接口，链式组合，`exchange` 上挂 attachment 传状态。

## Deployment, operations, and edge behavior

| 维度 | Tomcat | Jetty | Undertow |
| :-- | :-- | :-- | :-- |
| 典型部署 | 外置 Tomcat + WAR；也可 Spring Boot 内嵌 | 内嵌为主；也可独立运行（`jetty.sh` / 模块化） | 几乎总是内嵌（WildFly / Quarkus / 自研服务） |
| 热部署 | 支持，`autoDeploy` / `deployOnStartup` | 支持，通过 `DeploymentManager` / `WebAppProvider` | 不提供容器级热部署，靠应用框架 |
| 指标与监控 | `Manager` 应用、JMX、AccessLog | JMX、`StatisticsHandler`、`CustomRequestLog` | 无内置管理应用，靠 `Undertow` 的 listener / XNIO 指标与自定义 handler |
| 优雅停机 | `Server.stop()` 停止接收新请求、处理完在途请求 | `Server.stop()` + `StatisticsHandler` 等待在途请求 | `Undertow.stop()` 关闭 listener，等待 exchange 完成 |
| 常见运维抓手 | `server.xml` 调 Connector，JVM 调堆与 `maxThreads` | `StatisticsHandler` 做 graceful，`QueuedThreadPool` 调线程 | `setIoThreads` / `setWorkerThreads`，`MAX_ENTITY_SIZE` |

## Tomcat and nginx

Tomcat 前置 nginx 是最常见的组合，但两者的默认值和职责边界经常被混淆。

| 关注点 | nginx 默认 | Tomcat 默认 | 实践建议 |
| :-- | :-- | :-- | :-- |
| 请求头大小 | `large_client_header_buffers 4 8k`；`client_header_buffer_size 1k` | `maxHttpHeaderSize=8192` | 两边对齐到 8KB；要放宽，同时调 `large_client_header_buffers` 与 Tomcat 的 `maxHttpHeaderSize` |
| 请求体大小 | `client_max_body_size 1m` | 无全局上限；`maxPostSize=2MiB` 只管表单 | 大上传先在 nginx 放开 `client_max_body_size`；Tomcat 侧不要再把 `maxPostSize` 当通用 body 限额 |
| 连接复用 | `keepalive_timeout 75s`；`upstream keepalive 32` | `connectionTimeout=60000ms` | 让 nginx 的 upstream keepalive 超时小于 Tomcat 的空闲超时，避免复用已被后端关闭的连接 |
| 缓冲与超时 | `proxy_read_timeout 60s`、`proxy_buffering on` | `connectionTimeout` 管读请求头，不管业务处理时长 | 慢接口调 `proxy_read_timeout`；大响应确认 `proxy_buffering` 是否会把 SSE / 流式响应缓冲住 |
| 协议与头转发 | 默认透传 `Host`、`X-Forwarded-*` 需显式配置 | `RemoteIpValve` 可识别 `X-Forwarded-*` | 不要依赖容器自动识别代理头；在 Tomcat 里显式配 `RemoteIpValve` 或由网关统一处理 |
| 请求走私边界 | 以 `Transfer-Encoding` 为准处理，并丢弃冲突的 `Content-Length`（具体行为随版本，需按实际版本复核） | 多个 CL 400；TE+CL 走 TE 并强制关连接 | 不要让 nginx 与 Tomcat 对 CL/TE 的判定出现分歧；入口层统一拒绝冲突头最稳 |

## Selection tendencies

| 场景 | 更倾向 | 原因 |
| :-- | :-- | :-- |
| 标准 Servlet 应用、团队熟悉 Spring Boot | Tomcat | 生态最完整，Spring Boot 默认内嵌；问题资料最多 |
| 需要同时部署 Servlet 6.0 与 6.1、或需要 HTTP/3 | Jetty | ee10 / ee11 双模块并行；`jetty-quic` 提供 HTTP/3 |
| 纯 HTTP 网关、代理、自定义协议处理 | Undertow core | 不依赖 Servlet，`HttpHandler` 轻量，XNIO 异步链路完整 |
| 高并发长连接、低内存占用 | Jetty 或 Undertow | 两者默认堆外缓冲、空闲连接不长期持有大 buffer |
| 阻塞代码多、想靠虚拟线程兜底 | Tomcat | Servlet 容器线程模型简单，Executor 换虚拟线程直接生效 |
| 大文件上传 / 表单很重 | Tomcat 或 Jetty | Undertow 默认 2MiB 全局实体上限，需要先显式放开 |
| 面向公网、最怕请求走私 | Jetty 或 Undertow | 默认 `RFC9110` / `areRequestHeadersValid` 对 CL+TE 一律拒绝 |
| 需要精细的协议与合规开关 | Jetty | `HttpCompliance`、`UriCompliance`、Cookie 合规都可显式配置 |

<div style="text-align: center;">

![三容器选型倾向草图](./img/compare-selection-sketch.svg)

</div>

<p style="text-align: center;">图 6. 选型倾向：先看阻塞代码占多少，再看入口是在意空闲连接数、大请求还是请求走私边界。</p>

## Common Pitfalls

- **把 `maxPostSize` 当 Tomcat 的请求体上限**：它只作用于容器自动解析的表单 POST；JSON / 文件上传不受它限制，超限时抛的是参数解析异常而非 413。
- **迁到 Undertow 后所有超过 2MiB 的上传都 413**：`MAX_ENTITY_SIZE` 与 `MULTIPART_MAX_ENTITY_SIZE` 默认都是 2MiB，需要显式调大或改流式接收。
- **Jetty 返回 431**：先看 `requestHeaderSize`（默认 8KB）与 Cookie 数量；Jetty 没有独立头数量上限，全部按字节算。
- **Tomcat 返回 400 而不是 431**：头过大与头数量超限在 Tomcat 都走 400，不要按 431 去搜。
- **Undertow 400 没有 access log**：请求头超过 1MiB 的硬编码 400 发生在 exchange 创建之前，日志里看不到是正常的。
- **Tomcat 写大响应或上传时客户端 reset**：检查 `maxSwallowSize`（默认 2MiB）；应用拒绝请求但没读完 body，超过该值 Tomcat 会直接断开。
- **Jetty 堆外内存持续上涨**：排查 `Content.Chunk` 是否漏 `release()`；`ArrayByteBufferPool` 的 `reserved` 水位不降通常就是持有未归还。
- **Undertow 直接内存持续上涨**：先看线程数乘以每线程 4 个 buffer 的固定缓存，再看 `BUFFERED_REQUEST_DATA` 是否在 exchange 完成后未关闭。
- **Jetty 阻塞 Handler 把 Selector 线程堵死**：`Handler` 默认跑在 `ManagedSelector` 线程上，阻塞逻辑必须显式派发到 `ThreadPool`。
- **Undertow 普通 `HttpHandler` 里直接调 JDBC**：IO 线程会被阻塞，必须包成 `BlockingHandler` 或改用异步 API。
- **Tomcat 的 `TE + CL` 不是 400**：它按 TE 解析并关连接；如果前置代理按 CL 解析，仍可能形成走私面，入口层应统一拒绝冲突头。

## Links

- [Tomcat TLS](/docs/CS/Framework/Tomcat/TLS.md)
- [Tomcat Session](/docs/CS/Framework/Tomcat/Session.md)
- [Tomcat Cluster](/docs/CS/Framework/Tomcat/Cluster.md)
- [Jetty Connector](/docs/CS/Framework/Jetty/Connector.md)
- [Jetty Security](/docs/CS/Framework/Jetty/Security.md)
- [Jetty Limiting](/docs/CS/Framework/Jetty/Limiting.md)

## References

- Apache Tomcat 11.0.30 源码：`org.apache.tomcat.util.net.SocketProperties`、`org.apache.tomcat.util.net.NioEndpoint`、`org.apache.coyote.http11.Http11InputBuffer`、`org.apache.coyote.http11.Http11Processor`、`org.apache.coyote.http11.AbstractHttp11Protocol`、`org.apache.coyote.AbstractProtocol`、`org.apache.coyote.http11.Constants`
- Eclipse Jetty 12.1.16 源码：`org.eclipse.jetty.server.HttpConfiguration`、`org.eclipse.jetty.server.internal.HttpConnection`、`org.eclipse.jetty.http.HttpParser`、`org.eclipse.jetty.http.HttpCompliance`、`org.eclipse.jetty.io.ArrayByteBufferPool`、`org.eclipse.jetty.server.AbstractConnector`、`org.eclipse.jetty.server.FormFields`、`org.eclipse.jetty.server.handler.SizeLimitHandler`
- Undertow 2.4.4.Final 源码：`io.undertow.Undertow`、`io.undertow.server.DefaultByteBufferPool`、`io.undertow.server.protocol.http.HttpReadListener`、`io.undertow.server.protocol.http.HttpRequestParser`、`io.undertow.server.Connectors`、`io.undertow.server.handlers.HostHeaderHandler`、`io.undertow.server.protocol.http.HttpOpenListener`
- Tomcat 11 官方文档：HTTP Connector 配置项（`maxHttpHeaderSize`、`maxHeaderCount`、`maxPostSize`、`maxSwallowSize`、`connectionTimeout`）
- Jetty 12 官方文档：`HttpConfiguration`、`HttpCompliance`、`ArrayByteBufferPool`
- Undertow 官方文档：`Undertow.Builder`、`UndertowOptions`（`MAX_HEADER_SIZE`、`MAX_HEADERS`、`MAX_ENTITY_SIZE`）
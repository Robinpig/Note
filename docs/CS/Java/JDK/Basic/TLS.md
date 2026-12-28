# TLS

## Introduction

[Security](/docs/CS/Java/JDK/Basic/Security.md) 讲的是 JSSE 对外的 API 契约：`SSLContext` 怎么初始化、`SSLSocket` 和 `SSLEngine` 怎么调、`TrustManager` 怎么接。本篇往下钻一层，进入 JDK 25 的 `sun.security.ssl`，回答一个具体问题：**一条 TLS 连接从 `SSLContext.getInstance("TLS")` 开始，在 JDK 内部到底经过了哪些对象、哪几层状态机和哪几次密钥切换才变成可以读写的字节流。**

可以把整条链路先记成四步：

- **上下文**负责“用什么谈”：`SSLContextImpl` 选定协议版本与默认套件，`SSLConfiguration` 为每个连接克隆一份可变配置。
- **传输**负责“谁来驱动”：`SSLSocketImpl` 用阻塞的 socket 循环推，`SSLEngineImpl` 用调用方的 `wrap` / `unwrap` 回合推，两者共用 `TransportContext`。
- **握手**负责“下一条读什么、回什么”：`HandshakeContext` 里维护 `handshakeConsumers` 与 `handshakeProducers` 两个注册表，`SSLHandshake` 枚举把每条消息绑定到具体版本的 consumer / producer；TLS 1.3 的密钥阶段全部由 `SSLSecretDerivation` 的 HKDF 标签驱动。
- **记录层**负责“怎么保护字节”：`OutputRecord` / `InputRecord` 生成 5 字节记录头、分片、AEAD 加密与序列号；证书与主机名校验在握手消费 `CertificateMessage` 时同步完成。

> [!NOTE]
> 本篇以 `jdk-25.0.5-ga` 为基线：Java 侧代码在 `src/java.base/share/classes/sun/security/ssl/` 与 `javax/net/ssl/`，默认安全属性在 `src/java.base/share/conf/security/java.security`（`jdk.tls.disabledAlgorithms`、`jdk.tls.keyLimits` 等）；源码引文只标文件名与函数名，不引行号。JDK 25 的 TLS 1.3 实现直接建立在 `javax.crypto.KDF`（JEP 510）上，默认 named group 首位是混合 KEM 组 `X25519MLKEM768`；更早的 LTS 在这两点上不同，阅读旧文档时不要直接套用。

<div style="text-align: center;">

![JSSE 实现层的地图](./img/tls-jsse-architecture-sketch.svg)

<p style="text-align: center;">图 1. JSSE 实现层地图：从 SSLContext 到握手状态机、密钥派生与记录层，最后落到 JCA Provider 与 PKIX 校验器</p>

</div>

读完图 1 再往下看，每一节都对应图里的一层；看到后面若迷路，回到这张图找当前处在哪一层即可。

## Where JSSE Fits in the JDK

### The Seven Layers Inside sun.security.ssl

JSSE 在 JDK 里不是“一个类做 TLS”，而是按“对外契约 → 配置 → 传输 → 握手 → 密钥 → 记录 → 信任”七层切开。下一张表把每一层的入口类和职责对应起来，后文按这个顺序展开。

| 层 | 关键类（未注明包名者均在 `sun.security.ssl`） | 职责 |
| --- | --- | --- |
| API 契约 | `javax.net.ssl.SSLContext`、`SSLSocket`、`SSLEngine`、`SSLParameters`、`SSLSession`、`X509KeyManager`、`X509TrustManager` | 应用代码唯一依赖的抽象；由 `SunJSSE` Provider 绑定到具体实现 |
| 上下文与配置 | `SSLContextImpl` 及其子类、`SSLConfiguration`、`SSLSessionContextImpl`、`SSLSessionImpl` | 保存协议/套件/证书/会话缓存；每个连接拿到一份 `SSLConfiguration` 克隆 |
| 传输适配 | `SSLTransport`、`TransportContext`、`SSLSocketImpl`、`SSLEngineImpl`、`SSLEngineInputRecord`、`SSLEngineOutputRecord`、`SSLSocketInputRecord`、`SSLSocketOutputRecord` | 把 socket 字节流或 `ByteBuffer` 数组送进同一条引擎，并管理连接级状态 |
| 握手状态机 | `HandshakeContext`、`ClientHandshakeContext`、`ServerHandshakeContext`、`PostHandshakeContext`、`SSLHandshake`、`HandshakeHash`、`ClientHello`、`ServerHello`、`EncryptedExtensions`、`CertificateMessage`、`CertificateVerify`、`Finished`、`NewSessionTicket`、`KeyUpdate` | 用 consumer / producer 注册表决定下一条读写的消息；驱动 transcript hash 与密钥阶段的推进 |
| 密钥派生 | `SSLSecretDerivation`、`SSLTrafficKeyDerivation`、`SSLMasterKeyDerivation`、`SSLKeyExchange`、`KeyShareExtension`、`NamedGroup`、`PreSharedKeyExtension` | TLS 1.3 的 HKDF 标签派生；TLS 1.2 的 PRF / `KeyGenerator`；named group 与 key_share |
| 记录层 | `InputRecord`、`OutputRecord`、`SSLCipher`、`Authenticator`、`Record`、`SSLRecord`、`Alert` | 5 字节头、分片、AEAD / MAC、序列号、TLS 1.3 内层 content type、告警与关闭 |
| 信任与身份 | `X509TrustManagerImpl`、`X509Authentication`、`sun.security.validator.Validator`（PKIX）、`HostnameChecker`、`TrustStoreManager`、`AlpnExtension`、`ServerNameExtension` | 证书链、算法约束、OCSP stapling、主机名、SNI、ALPN |

JSSE 自己**不实现** AES、SHA、RSA、ECDHE 这些原语。记录层的 `SSLCipher` 调 `Cipher.getInstance(...)`，`Authenticator` 调 `Mac.getInstance(...)`，密钥交换调 `Signature` / `KeyAgreement` / `KEM`，HKDF 调 `javax.crypto.KDF`，证书路径校验交给 `sun.security.provider.certpath` 的 PKIX 实现。JSSE 的复杂度全在“编排”这两个字上。

### Provider Bindings

`SunJSSE` 在 `java.security` 里注册的服务名决定了 `getInstance(...)` 拿到哪个实现类：

```text
SSLContext.TLS      -> SSLContextImpl$TLSContext
SSLContext.TLSv1.3  -> SSLContextImpl$TLS13Context
SSLContext.TLSv1.2  -> SSLContextImpl$TLS12Context
SSLContext.Default  -> SSLContextImpl$DefaultSSLContext
TrustManagerFactory.PKIX     -> TrustManagerFactoryImpl$PKIXFactory
KeyManagerFactory.SunX509    -> KeyManagerFactoryImpl$SunX509
KeyManagerFactory.NewSunX509 -> KeyManagerFactoryImpl$X509
```

注意 `SSLContext.getInstance("TLS")` 拿到的不是 `DefaultSSLContext`，而是一个**未初始化**的 `CustomizedTLSContext`（继承 `TLSContext`）：它必须由调用方显式 `init(KeyManager[], TrustManager[], SecureRandom)`；`SSLContext.getDefault()` 才会走 `DefaultSSLContext`，用系统属性 `javax.net.ssl.keyStore` / `trustStore` 构造默认管理器。`TLSv1` / `TLSv1.1` 服务名仍然存在（分别对应 `TLS10Context` / `TLS11Context`），只是默认算法约束把它们禁用了；`DTLS` 暴露的服务名是 `DTLSv1.0` / `DTLSv1.2`，`engineGetSocketFactory()` 对 DTLS 抛 `UnsupportedOperationException("DTLS not supported with SSLSocket")`。

## SSLContext and Configuration

### Default Protocols and Cipher Suites

`SSLContextImpl` 是 `SSLContextSpi` 的抽象基类。它持有 `EphemeralKeyManager`、客户端与服务端两个 `SSLSessionContextImpl`、`keyManager` / `trustManager` / `secureRandom`，并在 `engineInit` 里把传进来的数组挑成单个可用管理器：

- **KeyManager**：只取第一个 `X509KeyManager`；如果是旧的 `X509KeyManager` 而不是 `X509ExtendedKeyManager`，包成 `AbstractKeyManagerWrapper`；一个都没有就用 `DummyX509KeyManager`（能完成握手但签名会失败）。
- **TrustManager**：`null` 时用 `TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm())`（默认 `PKIX`）并 `init((KeyStore) null)`，也就是用默认信任库；同样只取第一个 `X509TrustManager` 并包装成 `X509ExtendedTrustManager`，没有则用 `DummyX509TrustManager.INSTANCE`。
- **SecureRandom**：`null` 时 `new SecureRandom()`，初始化末尾调用一次 `nextInt()` 预热。

抽象基类里有一个 `AbstractTLSContext`，它的静态块定义了“支持哪些协议”和“服务端默认候选协议”：

```java
private abstract static class AbstractTLSContext extends SSLContextImpl {
    private static final List<ProtocolVersion> supportedProtocols;
    private static final List<ProtocolVersion> serverDefaultProtocols;

    private static final List<CipherSuite> supportedCipherSuites;
    private static final List<CipherSuite> serverDefaultCipherSuites;

    static {
        supportedProtocols = Arrays.asList(
            ProtocolVersion.TLS13,
            ProtocolVersion.TLS12,
            ProtocolVersion.TLS11,
            ProtocolVersion.TLS10,
            ProtocolVersion.SSL30,
            ProtocolVersion.SSL20Hello
        );

        serverDefaultProtocols = getAvailableProtocols(
                new ProtocolVersion[] {
            ProtocolVersion.TLS13,
            ProtocolVersion.TLS12,
            ProtocolVersion.TLS11,
            ProtocolVersion.TLS10
        });

        supportedCipherSuites = getApplicableSupportedCipherSuites(
                supportedProtocols);
        serverDefaultCipherSuites = getApplicableEnabledCipherSuites(
                serverDefaultProtocols, false);
    }
}
```

“候选”不等于“生效”：`getAvailableProtocols` 逐个检查 `ProtocolVersion.isAvailable`，而 `ProtocolVersion` 的静态初始化会用 `SSLAlgorithmConstraints.DEFAULT.permits(KEY_AGREEMENT, name, null)` 去问默认算法约束，最终受 `java.security` 的 `jdk.tls.disabledAlgorithms` 控制。JDK 25 该属性包含 `SSLv3, TLSv1, TLSv1.1, DTLSv1.0`，所以**实际默认协议是 TLS 1.3 + TLS 1.2**。

各子类的默认协议数组也不同，这是很多“为什么我这个 Context 协商不上去”问题的根：

| 实现类 | 客户端默认候选 | 服务端默认候选 |
| --- | --- | --- |
| `TLS13Context`（`TLSv1.3`） | TLS 1.3, 1.2, 1.1, 1.0 | 同左，再经 `isAvailable` 过滤 |
| `TLS12Context`（`TLSv1.2`） | TLS 1.2, 1.1, 1.0 | 同左 |
| `TLS11Context`（`TLSv1.1`） | TLS 1.1, 1.0 | 同左 |
| `TLS10Context`（`TLSv1`） | TLS 1.0 | 同左 |
| `TLSContext`（`TLS`，含自定义） | TLS 1.3, 1.2, 1.1, 1.0，可被系统属性 `jdk.tls.client.protocols` 覆盖 | TLS 1.3, 1.2, 1.1, 1.0，可被 `jdk.tls.server.protocols` 覆盖 |
| `DefaultSSLContext` | 先读 `jdk.tls.client.protocols`，再按默认协议 | 先读 `jdk.tls.server.protocols`，再按默认协议 |

套件同样有两级过滤。`CipherSuite` 是枚举，`isDefaultEnabled=true` 的项按枚举顺序组成 `defaultCipherSuites()`：最前面是三个 TLS 1.3 套件 `TLS_AES_256_GCM_SHA384`、`TLS_AES_128_GCM_SHA256`、`TLS_CHACHA20_POLY1305_SHA256`，随后是 TLS 1.2 的 ECDHE / DHE + AEAD 套件，再往后是 `*_CBC_SHA256` / `*_CBC_SHA384` 等。`getApplicableEnabledCipherSuites` 会用 `suite.supports(protocol)`、`suite.bulkCipher.isAvailable()` 和 `SSLAlgorithmConstraints.DEFAULT.permits(KEY_AGREEMENT, suite.name, null)` 再筛一遍：`jdk.tls.disabledAlgorithms` 里的 `TLS_RSA_*`、`ECDH`（静态 ECDH）、`3DES_EDE_CBC` 等就是在这里被去掉的。

### Key Defaults in SSLConfiguration

`SSLConfiguration` 是**每条连接**的配置快照。进入握手时 `HandshakeContext` 构造器会 `conContext.sslConfig.clone()`，之后 `ServerHello` 选套件、ALPN 选协议都改这份克隆，不会污染 `SSLContext`。下表列出读源码时最需要先知道的默认值。

| 配置项 | JDK 25 默认值 | 来源 |
| --- | --- | --- |
| 默认协议 | TLS 1.3 + TLS 1.2 | `SSLContextImpl` 可用协议过滤 + `java.security` |
| 默认套件 | `CipherSuite.defaultCipherSuites()`，TLS 1.3 三个在最前 | `CipherSuite` 静态块 |
| 套件偏好顺序 | 服务端优先（`preferLocalCipherSuites = true`，对应 `SSLParameters.setUseCipherSuitesOrder`） | `SSLConfiguration` / `ServerHello.chooseCipherSuite` |
| named groups | `X25519MLKEM768`、`X25519`、`secp256r1`、`secp384r1`、`secp521r1`、`x448`、`ffdhe2048` … `ffdhe8192`（按可用性过滤） | `NamedGroup` 静态块，可用 `jdk.tls.namedGroups` 覆盖 |
| 握手消息上限 | 32768 字节（`jdk.tls.maxHandshakeMessageSize`） | `SSLConfiguration.maxHandshakeMessageSize` |
| 入站证书链长度 | 客户端校验服务端链默认 10，服务端校验客户端链默认 8 | `jdk.tls.client.maxInboundCertificateChainLength` / `jdk.tls.server.maxInboundCertificateChainLength` |
| TLS 1.3 NewSessionTicket 数量 | 1（属性 `jdk.tls.server.newSessionTicketCount`，范围 0–10） | `SSLConfiguration.SERVER_NST_DEFAULT` |
| TLS 1.3 兼容模式 | `true`（`jdk.tls.client.useCompatibilityMode`，客户端在 ServerHello 后发兼容 CCS） | `SSLConfiguration.useCompatibilityMode` |
| OCSP stapling | 客户端发 `status_request`（`jdk.tls.client.enableStatusRequestExtension=true`）；服务端默认不回装订响应（`jdk.tls.server.enableStatusRequestExtension=false`） | `SSLContextImpl` |
| 会话缓存 | 20480 条（`javax.net.ssl.sessionCacheSize`）、超时 86400 秒（24 小时） | `SSLSessionContextImpl` |
| 无状态会话票据 | 客户端与服务端默认开启（`jdk.tls.client.enableSessionTicketExtension` / `jdk.tls.server.enableSessionTicketExtension` 默认 `"true"`） | `SSLSessionContextImpl.statelessSession` |
| 关闭告警确认 | `jdk.tls.acknowledgeCloseNotify=false` | `SSLConfiguration.acknowledgeCloseNotify` |
| 弱安全旁路 | `jdk.tls.allowUnsafeServerCertChange=false`、`sun.security.ssl.allowUnsafeRenegotiation=false`、`jdk.tls.rejectClientInitiatedRenegotiation=false` | `ClientHandshakeContext`、`HandshakeContext`、`ServerHandshakeContext` |
| TLS 1.2 master secret 兼容项 | `jdk.tls.allowLegacyMasterSecret=true`、`jdk.tls.allowLegacyResumption=true`、`jdk.tls.useExtendedMasterSecret=true` | `SSLConfiguration` |

“无状态会话票据”和“会话缓存”不是二选一：`statelessSession` 为 `true` 时，服务端把会话副本用 `SessionTicketExtension.StatelessKey` 加密后作为 ticket 发给客户端，自己可以不存；为 `false` 时靠 `SSLSessionContextImpl.sessionCache`。`SSLSessionContextImpl` 的 `sessionCache` 是 `Cache.newSoftMemoryCache(cacheLimit, timeout)`，服务端还有一个 `keyHashMap<Integer, StatelessKey>` 保存当前与上一代票据密钥；`getKey(hc)` 发现当前 key 过期就 `newID = currentKeyID + 1` 新建 `StatelessKey`，并用 `KeyUtil.destroySecretKeys` 清掉失效密钥。

### Default Truststore Lookup Order

`TrustStoreManager` 按以下优先级解析信任库：

1. 系统属性 `javax.net.ssl.trustStore` 指定的文件；
2. `$JAVA_HOME/lib/security/jssecacerts`；
3. `$JAVA_HOME/lib/security/cacerts`（`FilePaths.cacerts()`）。

类型取 `javax.net.ssl.trustStoreType`，提供者取 `trustStoreProvider`，口令取 `trustStorePassword`（默认空）。`SSLContext.getDefault()` 的 `DefaultManagersHolder` 如果发现默认 `TrustManagerFactory` 是 `SunJSSE` 自身的实现，会直接 `tmf.init((KeyStore) null)`，也就是让上面的 `TrustStoreManager` 走默认路径；否则才显式拿 `TrustStoreManager.getTrustedKeyStore()` 去初始化。

## Two Transports, One Engine

### SSLSocketImpl: Blocking Handshake Loop

`SSLSocketImpl` 继承 `BaseSSLSocketImpl` 并实现 `SSLTransport`，字段只有两个核心：`TransportContext conContext` 和 `ReentrantLock handshakeLock`。它的行为可以用三条调用链概括：

- `startHandshake()`：先检查 socket 已连接、未 broken、双向未关闭；加 `handshakeLock` 双检后调 `conContext.kickstart()`；如果握手还没完成，就循环 `readHandshakeRecord()` 读入并 `decode(null)`，直到 `plainText.contentType == HANDSHAKE.id` 且 `conContext.isNegotiated`。期间 `InterruptedIOException` 在可恢复模式下走 `handleException`，否则直接 fatal `HANDSHAKE_FAILURE("Couldn't kickstart handshaking")`。
- `AppInputStream.read`：第一次读时若未协商，先 `ensureNegotiated(true)` 触发 `startHandshake(true)`；然后从内部 `buffer` 或 `readApplicationRecord(buffer)` 取应用数据。`readApplicationRecord` 先 `inputRecord.bytesInCompletePacket()` 判断记录是否完整，负值当作 EOF 走 `handleEOF(null)`，超过 `maxLargeRecordSize` 报记录溢出，再 `decode(null)`。
- `AppOutputStream.write`：同样先 `ensureNegotiated(true)`，然后 `conContext.outputRecord.deliver(b, off, len)`；写完检查 `outputRecord.seqNumIsHuge() || outputRecord.writeCipher.atKeyLimit()`，成立就 `tryKeyUpdate()`；如果 `conContext.conSession.updateNST` 为真，再 `tryNewSessionTicket()`。

`SSLSocketImpl.useDelegatedTask()` 返回 `false`：握手在本线程内同步消费，没有“委托任务”这一步。`TransportContext.finishHandshake()` 里，如果 socket 注册了 `HandshakeCompletedListener`，会新建一个名为 `HandshakeCompletedNotify-Thread` 的线程异步回调，调用线程不被监听器阻塞。

### SSLEngineImpl: Turn-Based Status Reporting

`SSLEngineImpl` 继承 `SSLEngine` 并实现 `SSLTransport`，内部是 `engineLock` 与同一个 `TransportContext`。它不自己跑循环，而是把“现在该做什么”报告给调用方：

| `SSLEngineResult.HandshakeStatus` | JDK 25 中的触发条件（`TransportContext.getHandshakeStatus()`） |
| --- | --- |
| `NEED_WRAP` | `outputRecord` 非空；或握手上下文中入站已关闭但出站未关闭；或 `needHandshakeFinishedStatus` 为真 |
| `NEED_UNWRAP` | 存在握手上下文、没有委托任务且入站未关闭；DTLS 且 `inputRecord` 非空时改为 `NEED_UNWRAP_AGAIN` |
| `NEED_TASK` | 存在握手上下文且 `delegatedActions` 非空（`SSLEngineImpl.useDelegatedTask() == true`） |
| `FINISHED` | `writeRecord` 编码完握手记录且 `outputRecord` 为空、`finishHandshake()` 完成时返回（`tryToFinishHandshake`）；另有一个 workaround：`needHandshakeFinishedStatus` 为真时下一次 `wrap` 直接返回 `(OK, FINISHED, 0, 0)` |
| `NOT_HANDSHAKING` | 双向关闭且 `handshakeContext == null`，或没有待处理握手 |

`wrap()` / `unwrap()` 对 `BUFFER_OVERFLOW`、`BUFFER_UNDERFLOW`、`CLOSED`、`OK` 的判定都集中在 `readRecord` / `writeRecord` 两个私有方法里；`getHandshakeApplicationProtocolSelector()` 返回的正是 `conContext.sslConfig.engineAPSelector`，服务端 ALPN 回调在 `AlpnExtension.SHAlpnProducer` 里被调用时，会检查返回的协议必须在客户端 offer 列表里，否则 fatal `NO_APPLICATION_PROTOCOL`。常规的 `FINISHED` 来自 `tryToFinishHandshake`：包里最后一段握手记录编码完、`outputRecord` 为空且 `handshakeFinished` 为真时，`finishHandshake()` 返回 `FINISHED`；`needHandshakeFinishedStatus` 只是 SSLEngine 委托任务下“客户端 Finished 延迟消费 + 服务端已产出 NewSessionTicket”时的补报状态，下一次 `wrap` 不产出字节，直接返回 `(OK, FINISHED, 0, 0)`。

委托任务的机制值得单独看：`HandshakeContext.dispatch(byte, Plaintext)` 在 `transport.useDelegatedTask()` 为真、并且 `handshakeType` 不是 `FINISHED` / `KEY_UPDATE` / `NEW_SESSION_TICKET`（或者 `delegatedActions` 已有积压）时，并不立刻消费，而是把 `(handshakeType, fragment 深拷贝)` 压入 `delegatedActions`，等 `SSLEngineImpl.DelegatedTask.run()` 逐个 `poll` 出来再调 `dispatch(type, buffer)`；消费过程中的异常先存进 `hc.delegatedThrown`，任务结束把 `taskDelegated` 置回 `false`。这也是为什么 SSLEngine 调用方必须按 `NEED_TASK` 的提示把任务丢到自己的线程池执行——JSSE 只负责“排好队”，不替你开线程。

### TransportContext: Shared Driver for Both Wrappers

不管是 socket 还是 engine，真正的连接状态都在 `TransportContext`：

- `inputRecord` / `outputRecord`：分别由 `SSLSocketInputRecord` + `SSLSocketOutputRecord` 或 `SSLEngineInputRecord` + `SSLEngineOutputRecord` 实现；
- `handshakeContext`：当前握手上下午，握手结束后置空，TLS 1.3 post-handshake 再懒创建 `PostHandshakeContext`；
- `conSession`、`protocolVersion`、`cipherSuite`、`isNegotiated`、`isBroken`、`closeReason`、`needHandshakeFinishedStatus`；
- `handshakeHash`：`HandshakeHash` 实例，跨 record 累积握手消息。

入口方法是 `kickstart()`，它决定新建哪种握手上下文：

```java
void kickstart() throws IOException {
    if (isUnsureMode) {
        throw new IllegalStateException("Client/Server mode not yet set.");
    }

    // The threshold for allowing the method to continue processing
    // depends on whether we are doing a key update or kickstarting
    // a handshake.  In the former case, we only require the write-side
    // to be open where a handshake would require a full duplex connection.
    boolean isNotUsable = outputRecord.writeCipher.atKeyLimit() ?
        (outputRecord.isClosed() || isBroken) :
        (outputRecord.isClosed() || inputRecord.isClosed() || isBroken);
    if (isNotUsable) {
        if (closeReason != null) {
            throw new SSLException(
                    "Cannot kickstart, the connection is broken or closed",
                    closeReason);
        } else {
            throw new SSLException(
                    "Cannot kickstart, the connection is broken or closed");
        }
    }

    // initialize the handshaker if necessary
    if (handshakeContext == null) {
        //  TLS1.3 post-handshake
        if (isNegotiated && protocolVersion.useTLS13PlusSpec()) {
            handshakeContext = new PostHandshakeContext(this);
        } else {
            handshakeContext = sslConfig.isClientMode ?
                    new ClientHandshakeContext(sslContext, this) :
                    new ServerHandshakeContext(sslContext, this);
            outputRecord.initHandshaker();
        }
    }

    // kickstart the handshake if needed
    //
    // Need no kickstart message on server side unless the connection
    // has been established.
    if (isNegotiated || sslConfig.isClientMode) {
       handshakeContext.kickstart();
    }
}
```

这段代码里有两个容易忽略的分支：

- **`isUnsureMode`**：`SSLSocket` 在未显式设置 client/server 模式时会抛 `IllegalStateException("Client/Server mode not yet set.")`，而不是默认当客户端。
- **key update 与握手分开**：如果当前写密码已经到密钥用量上限（`writeCipher.atKeyLimit()`），只要写侧还开着就允许继续（为了发 `KeyUpdate`），不需要读侧也活着；普通握手则要求双向都可用。

`TransportContext.dispatch(Plaintext)` 按内层 content type 分流：`HANDSHAKE` 读出握手消息类型交给 `HandshakeContext.dispatch`，`ALERT` 交给 `Alert.alertConsumer`，其它类型查 `consumers` 表，查不到就 fatal `UNEXPECTED_MESSAGE("Unexpected content: ...")`。应用数据不在这里分发——`SSLTransport.decode` 解出 `APPLICATION_DATA` 后直接写进调用方提供的目标缓冲区。

## Handshake as a Message-Driven State Machine

### SSLHandshake: Binding Messages to Handlers

TLS 握手在 JSSE 里没有 `switch (state)`。`SSLHandshake` 是一个枚举，每个枚举常量自己带着三样东西：

- `Map.Entry<SSLConsumer, ProtocolVersion[]>[] handshakeConsumers`：这条消息由谁来消费，适用于哪些协议版本；
- `HandshakeProducer[] handshakeProducers`：如果有消息要回，谁来生产；
- `HandshakeAbsence[] handshakeAbsences`：如果这条消息没出现，该做什么兜底。

例如 `CLIENT_HELLO` 在 TLS 1.3 下对应 `ClientHello.T13ClientHelloConsumer`，在 TLS 1.2 下对应 `T12ClientHelloConsumer`；`SERVER_HELLO` 同理分成 `T13ServerHelloConsumer` / `T12ServerHelloConsumer`。`HandshakeContext` 构造时还会根据 `activeProtocols` 与 `activeCipherSuites` 计算可协商集合，任何一边为空就直接抛 `SSLHandshakeException("No appropriate protocol (protocol is disabled or cipher suites are inappropriate)")` 或 `"No appropriate cipher suite"`。

`HandshakeContext` 的字段就是这个状态机的全部“内存”：

- `LinkedHashMap<Byte, SSLConsumer> handshakeConsumers` 与 `HashMap<Byte, HandshakeProducer> handshakeProducers`：当前期待读 / 写的消息；
- `Queue<Map.Entry<Byte, ByteBuffer>> delegatedActions`：SSLEngine 模式的待处理消息队列；
- `handshakeHash`、`handshakeOutput`（`HandshakeOutStream`，写进当前 `outputRecord`）、`handshakeSession`；
- `resumingSession`、`isResumption`、`statelessResumption`、`pskIdentity`；
- `negotiatedProtocol`、`negotiatedCipherSuite`、`handshakePossessions`、`handshakeCredentials`；
- `handshakeKeyDerivation`、`baseReadSecret`、`baseWriteSecret`、`handshakeFinished`。

### Dispatch: Unknown Messages Are Protocol Errors

`dispatch(byte, ByteBuffer)` 是消费一条已解帧的握手消息的唯一入口，逻辑很短但决定了很多线上报错的来源：

```java
if (consumer == null) {
    throw conContext.fatal(Alert.UNEXPECTED_MESSAGE,
            "Unexpected handshake message: " +
            SSLHandshake.nameOf(handshakeType));
}

try {
    consumer.consume(this, fragment);
} catch (UnsupportedOperationException unsoe) {
    throw conContext.fatal(Alert.UNEXPECTED_MESSAGE,
            "Unsupported handshake message: " +
            SSLHandshake.nameOf(handshakeType), unsoe);
} catch (BufferUnderflowException | BufferOverflowException be) {
    throw conContext.fatal(Alert.DECODE_ERROR,
            "Illegal handshake message: " +
            SSLHandshake.nameOf(handshakeType), be);
}

// update handshake hash after handshake message consumption.
handshakeHash.consume();
```

（完整方法开头对 `HELLO_REQUEST` 有特判：只有客户端模式才把它当作合法 consumer，服务端模式下 consumer 置空，从而落到上面的 `UNEXPECTED_MESSAGE`，TLS 1.2 的 `HelloRequest` 才不会被服务端误当成客户端消息。）

看这段代码可以得出三个结论：

1. **“收到不该收的消息”不是靠状态比较，而是靠表里有没有注册**。`handshakeConsumers` 在每一步消费后会 `remove` 自己、再 `put` 下一步允许的消息，所以 `UNEXPECTED_MESSAGE` 的根因永远可以回到“谁注册/没注册这个 consumer”。
2. **`handshakeHash.consume()` 在消费之后统一调用**，消息自己的 `consume` 里不需要手动喂摘要；`HandshakeHash` 内部根据 `receive` / `deliver` 还区分入站与出站消息的记录顺序，出站由 `SSLEngineOutputRecord.encodeHandshake` 在编码前 `isHashable` 时 `deliver`，入站由 `receive` 预留槽位、`consume` 推进。
3. **开关握手阶段的是 `handshakeHash.determine(protocol, cipherSuite)`**：协商出协议与套件之前摘要算法未知，`HandshakeHash` 用 `null` 算法先做缓存；确定后切到对应 `HashAlg` 的真实实现。TLS 1.3 的 `HelloRetryRequest` 会把摘要重置后先喂一个构造出来的 `message_hash` 消息，就是通过 `HandshakeHash` 的 `finish()` / `deliver()` 完成的。

### TLS 1.3 1-RTT Handshake Walkthrough

下面按“客户端发、服务端收、服务端回”的顺序走一遍标准 1-RTT（无 HRR、无客户端认证、无 PSK）路径，对应图 2 的编号。图中标出的每次“切换密钥”都对应源码里一次 `changeReadCiphers` / `changeWriteCiphers`。

<div style="text-align: center;">

![TLS 1.3 1-RTT 握手时序](./img/tls13-handshake-flow-sketch.svg)

<p style="text-align: center;">图 2. TLS 1.3 1-RTT 握手：消息顺序、consumer/producer 注册与四个密钥切换点</p>

</div>

1. **ClientHello**。客户端的 `HandshakeContext.kickstart()` 调 `SSLHandshake.kickstart(hc)`，后者在未协商且是客户端时执行 `ClientHello.kickstartProducer.produce(context)`。`ClientHello.CHClientHelloProducer` 把 `SSLParameters` 里的协议版本、套件、named groups、SNI、ALPN 等转成 `CH_*` 扩展；`KeyShareExtension.CHKeyShareProducer` 从 `NamedGroup` 可用列表里挑第一个能用的组生成 key share——JDK 25 默认就是 `X25519MLKEM768`（走 `KEMKeyExchange`），失败再依次尝试后面的组。如果存在可恢复会话，`PreSharedKeyExtension.CHPreSharedKeyProducer` 设置 `pskIdentity`、从客户端 `sessionHostPortCache` 移除该会话、生成 binder。
2. **服务端消费 ClientHello**。`T13ClientHelloConsumer.consume` 先确认不是重协商（`conContext.isNegotiated` 为真直接 `UNEXPECTED_MESSAGE("Received unexpected renegotiation handshake message")`），并检查 `legacy_version == TLS 1.2`，否则 `PROTOCOL_VERSION("The ClientHello.legacy_version field is not TLS 1.2")`。接着它先注册 `ChangeCipherSpec.t13Consumer` 以容忍中间盒子发来的兼容 CCS，再先消费 `psk_key_exchange_modes` 与 `pre_shared_key`（因为恢复会话的选择会改变后续处理），然后消费其余扩展。服务端支持的协议列表与客户端 `supported_versions` 取交集：有交集则 `negotiatedProtocol` 确定，`SignatureScheme.updateHandshakeLocalSupportedAlgs` 按 TLS 1.3 更新本地支持签名算法；无交集则 fatal `PROTOCOL_VERSION`。
3. **ServerHello**。`T13ServerHelloProducer` 判断是不是恢复会话：不是则要求 `enableSessionCreation` 为真，新建 `SSLSessionImpl(shc, C_NULL)`，依次 `consumeOnTrade` 客户端扩展，再 `chooseCipherSuite` 按 `preferLocalCipherSuites`（默认服务端优先）选出双方都支持的第一个套件，并 `handshakeHash.determine(protocol, cipherSuite)`；是恢复则直接用 `resumingSession` 的协议与套件，并 `setUpPskKD` 从 `consumePreSharedKey()` 的 PSK 做一次 HKDF Extract 得到 Early Secret。随后生产 `EncryptedExtensions` 与 `Finished` producer，写出 `ServerHelloMessage`（`legacy_version` 固定写 `TLS12`，random 为 `RandomCookie`，扩展只放密钥交换/版本/PSK 相关项），`handshakeOutput.flush()`。最后计算共享密钥：KEM 组取 `KEMKeyExchange.KEMSenderPossession.getKey()`，否则用 `ke.createKeyDerivation(shc).deriveKey("TlsHandshakeSecret")`；把 `new SSLSecretDerivation(shc, handshakeSecret)` 作为 `handshakeKeyDerivation`，分别派生 `TlsClientHandshakeTrafficSecret` 与 `TlsServerHandshakeTrafficSecret`，生成 `key` / `iv` 并 `createReadCipher` / `createWriteCipher`，调用 `changeReadCiphers(readCipher)` 与 `changeWriteCiphers(writeCipher, ...)`，同时记下 `baseReadSecret` / `baseWriteSecret`。
4. **EncryptedExtensions**。服务端在 `EncryptedExtensions` 里发送 ALPN、SNI 响应等连接级扩展；TLS 1.3 把 `ALPN`、`SERVER_NAME` 等从 `ServerHello` 挪到了这里，`SSLExtension` 里以 `EE_ALPN`、`EE_SERVER_NAME` 区分。客户端的 `EncryptedExtensionsConsumer` 消费它，并把对应扩展从 `handshakeExtensions` 中标记为已处理。
5. **CertificateRequest（可选）**。只有服务端配置要求或愿意校验客户端证书时才发送，客户端在 `CertificateRequest` 的消费者里记下 `peerRequestedCertSignSchemes`，之后的 `Certificate` 与 `CertificateVerify` 会按这些算法准备。
6. **Certificate**。服务端 `T13CertificateProducer` 用 `choosePossession` 从本地证书里挑出被客户端 `signature_algorithms` 与本地 `X509Authentication` 同时接受的一组，生产 `T13CertificateMessage`，每条 `CertificateEntry` 还可附带 OCSP stapling 等扩展（`StatusResponseManager.processStapling` 处理）。客户端 `T13CertificateConsumer` 用 `CertificateFactory.getInstance("X.509")` 解析每条证书链，调用 `X509TrustManager.checkServerTrusted(certs, "UNKNOWN", engine/socket)`——TLS 1.3 里 `authType` 故意传 `"UNKNOWN"`，因为证书用途由 `digitalSignature` KeyUsage 约束，而不是旧的 `RSA`/`ECDHE_RSA` 组合；如果交给握手的 `X509TrustManager` 不是 `X509ExtendedTrustManager`，会直接抛 `CertificateException("Improper X509TrustManager implementation")`。
7. **CertificateVerify**。服务端按 `SignatureScheme.getSignerOfPreferableAlgorithm(sslConfig, algorithmConstraints, peerRequestedSignatureSchemes, x509Possession, negotiatedProtocol)` 选签名方案，对 `64 × 0x20 || "TLS 1.3, server CertificateVerify" || 0x00 || handshakeHash.digest()` 签名；客户端 `T13CertificateVerifyConsumer` 用 `scheme.getVerifier(publicKey)` 验签，并确认该方案在 `localSupportedSignAlgs` 内，否则 fatal `HANDSHAKE_FAILURE("Invalid CertificateVerify signature")`。
8. **服务端 Finished 与 Master Secret**。服务端 `T13FinishedProducer.onProduceFinished(ServerHandshakeContext)` 先 `handshakeHash.update()`，用 `FinishedMessage` 计算 verify_data 并写出、flush；此时 verify_data 用的是 `baseWriteSecret`（server handshake traffic secret）。接着派生 `kd.deriveKey("TlsSaltSecret")`（`derived` 标签），用 `HKDFParameterSpec.ofExtract().addSalt(saltSecret).addIKM(zeros).extractOnly()` 得到 `TlsMasterSecret`，把 `handshakeKeyDerivation` 换成 `new SSLSecretDerivation(shc, masterSecret)`；再按 `TlsServerAppTrafficSecret` 派生服务端应用写密钥，`outputRecord.changeWriteCiphers(writeCipher, false)` 立刻切换写密钥，并注册 `FINISHED` consumer 等待客户端的 Finished。
9. **客户端消费服务端 Finished**。`T13FinishedConsumer.onConsumeFinished(ClientHandshakeContext)` 先用 `FinishedMessage` 校验（读取 `baseReadSecret` 计算期望的 verify_data），通过后 `handshakeHash.update()`，同样从 `TlsSaltSecret` → `TlsMasterSecret` 派生 Master Secret，把 `handshakeKeyDerivation` 换成基于 Master Secret 的 `SSLSecretDerivation`，按 `TlsServerAppTrafficSecret` 派生并只切换**读**密钥（`inputRecord.changeReadCiphers`），把 `baseReadSecret` 更新为服务端应用流量 secret；然后在 `handshakeProducers` 中放入 `FINISHED` 并调用客户端 `T13FinishedProducer.onProduceFinished`。
10. **客户端 Finished 与客户端应用密钥**。客户端 `FinishedMessage` 用 `baseWriteSecret`（client handshake traffic secret，此时写方向还在握手密钥）计算 verify_data；写出并 flush 后，用 Master Secret 派生 `TlsClientAppTrafficSecret`，生成 key / iv 并 `outputRecord.changeWriteCiphers(writeCipher, false)` 切换写密钥；接着派生 `TlsExporterMasterSecret` 与 `TlsResumptionMasterSecret`，分别存进 `handshakeSession`。最后 `handshakeSession.finish()` 得到 `conSession`，`finishHandshake()` 把 `handshakeContext` 置空并 `outputRecord.handshakeHash.finish()`，完成握手。
11. **服务端收客户端 Finished**。`T13FinishedConsumer.onConsumeFinished(ServerHandshakeContext)` 先确认非恢复路径下不再挂着 `CERTIFICATE` / `CERTIFICATE_VERIFY` consumer，再用 `FinishedMessage` 校验客户端 verify_data（`baseReadSecret`，client handshake traffic secret）；然后派生 `TlsClientAppTrafficSecret` 并切换**读**密钥，派生 `TlsExporterMasterSecret` 与 `TlsResumptionMasterSecret`；如果 `serverNewSessionTicketCount > 0`，马上 `NewSessionTicket.t13PosthandshakeProducer.produce(new PostHandshakeContext(conContext))` 发第一张票据。
12. **NewSessionTicket**。`generateNST` 用 `sessionCopy = new SSLSessionImpl(hc.handshakeSession, newId)` 复制会话，`nonce = handshakeSession.incrTicketNonceCounter()` 取一个计数器字节，`NewSessionTicket.derivePreSharedKey(hashAlg, getResumptionMasterSecret(), nonce)` 得到 PSK，并 `sessionCopy.setPskIdentity(...)`；服务端 `statelessResumption && isStatelessable()` 时用 `new SessionTicketSpec().encrypt(hc, sessionCopy)` 生成加密 ticket，否则把 `newId.getId()` 作为 `sessionId` 放进服务端会话缓存。客户端 `T13NewSessionTicketConsumer` 收到后用 `resumptionMasterSecret` 与同一 nonce 重算 PSK，建 `sessionCopy` 并 `sessionCache.put(sessionCopy, sessionCopy.isPSK())`——注意 `consumePskIdentity()` 让每个 PSK identity 只能被用一次。

把上面读成一句话：**TLS 1.3 的“状态”分散在 `handshakeConsumers`、`handshakeProducers`、`handshakeKeyDerivation` 和 `baseReadSecret/baseWriteSecret` 四处**，每一步都是“消费一条消息 → 修改这几样东西 → 按 probable messages 列表 produce 下一条”。

### HelloRetryRequest: Rewriting the Transcript with message_hash

当服务端的 `T13ClientHelloConsumer` 消费完 ClientHello 后发现 `handshakeProducers` 里被放入了 `HELLO_RETRY_REQUEST`（例如客户端第一个 key_share 的组不在服务端支持列表，或需要 cookie），它就走 `goHelloRetryRequest` 而不是 `goServerHello`：

- 服务端由 `T13HelloRetryRequestProducer` 发出 HRR，HRR 的 random 被替换为 `SHA-256("HelloRetryRequest")` 常量，以便客户端识别；
- 客户端 `T13ServerHelloConsumer` 检测到 `serverRandom.isHelloRetryRequest()` 后进入 `onHelloRetryRequest`：清空 `handshakePossessions`，把 `handshakeHash` 当前的 ClientHello1 摘要取出来，构造一条 4 字节头 + 摘要的伪消息（`SSLHandshake.MESSAGE_HASH.id` 即 `0xFE`，后跟 2 字节 `00 00` 和长度），`HandshakeHash.finish()` 重置后再 `deliver(hashedClientHello)`，于是**transcript 从 `message_hash(ClientHello1)` 开始继续**；
- 随后客户端再 `deliver` HRR 消息本身，并用原 ClientHello 的扩展基础上只重发 `CH_COOKIE`、`CH_KEY_SHARE`、`CH_PRE_SHARED_KEY`（`CHPreSharedKeyProducer` 在 HRR 后可以复用已保存的 `pskIdentity` 一次），产出发送第二个 ClientHello。

这条路径常被忽略的原因是它只在“默认组与对端不重叠”或“HelloRetryRequest 被中间盒触发”时出现；调试时如果在 `SSLHandshake` 日志里看到 `HELLO_RETRY_REQUEST` 和 `MESSAGE_HASH`，要意识到 transcript 已经从伪消息重新开始了，而不是简单的“重发一次 ClientHello”。

## TLS 1.3 Key Schedule

### Derive-Secret in JSSE

TLS 1.3 的密钥调度在 RFC 8446 里写作 `HKDF-Expand-Label(Derive-Secret(...), label, context, length)`。JSSE 把它拆成两层：

- `SSLSecretDerivation.deriveKey(String type)`：用当前 transcript hash 与标签派生某个 secret；
- `SSLTrafficKeyDerivation` 的 `T13TrafficKeyDerivation`：把一个 traffic secret 再派生为记录层要的 `key`（`label = "key"`）与 `iv`（`label = "iv"`），或为 KeyUpdate 派生 `traffic upd`。

先看第一层的核心方法：

```java
@Override
public SecretKey deriveKey(String type) throws IOException {
    SecretSchedule ks = SecretSchedule.valueOf(type);
    try {
        byte[] expandContext;
        if (ks == SecretSchedule.TlsSaltSecret) {
            if (hashAlg == HashAlg.H_SHA256) {
                expandContext = sha256EmptyDigest;
            } else if (hashAlg == HashAlg.H_SHA384) {
                expandContext = sha384EmptyDigest;
            } else {
                // unlikely, but please update if more hash algorithm
                // get supported in the future.
                throw new SSLHandshakeException(
                        "Unexpected unsupported hash algorithm: " +
                        hashAlg);
            }
        } else {
            expandContext = transcriptHash;
        }
        KDF hkdf = KDF.getInstance(hashAlg.hkdfAlgorithm);
        byte[] hkdfInfo = createHkdfInfo(ks.label,
                expandContext, hashAlg.hashLength);
        return hkdf.deriveKey(type, HKDFParameterSpec.expandOnly(
                secret, hkdfInfo, hashAlg.hashLength));
    } catch (GeneralSecurityException gse) {
        throw new SSLHandshakeException("Could not generate secret", gse);
    }
}
```

这里有几个直接对应源码的细节：

- `SSLSecretDerivation` 在构造时执行 `context.handshakeHash.update(); this.transcriptHash = context.handshakeHash.digest();`，也就是说**每个 derivation 对象固化了一份“构造那一刻的 transcript hash”**；需要“用同一个 secret、但换用当前 transcript”时，调 `forContext(context)` 重新构造一个对象——TLS 1.3 的 `Master Secret` 之后所有标签都依赖“ClientHello 到 server Finished”的 transcript，所以每次进入下一阶段都会 `forContext`。
- `TlsSaltSecret` 使用硬编码的 `Hash("")` 常量（SHA-256 的 `E3B0C442...`、SHA-384 的 `38B060A7...`），注释写明这是为了跳过对空串做摘要的性能优化；这不是“空上下文”被填成空数组，而是确实等于对空串求摘要。
- `SecretSchedule` 的枚举名就是 `deriveKey` 的入参字符串，标签都在构造时加 `"tls13 "` 前缀：`derived`、`ext binder`、`res binder`、`c e traffic`、`e exp master`、`c hs traffic`、`s hs traffic`、`c ap traffic`、`s ap traffic`、`exp master`、`res master`。KeyUpdate 的 `TlsUpdateNplus1` 不在这个枚举里，而在 `SSLTrafficKeyDerivation.SecretType` 中，标签是 `traffic upd`。

`createHkdfInfo` 生成的是 RFC 8446 的 `HkdfLabel`：

```text
struct {
    uint16 length = Length of the output keying material;
    opaque label<7..255> = "tls13 " + Label;
    opaque context<0..255> = Context;
} HkdfLabel;
```

对应 `putInt16(length) + putBytes8(label) + putBytes8(context)`。注意 `label` 此时已经带了 `"tls13 "` 前缀，所以结构里的长度包含这 6 个字符。

### From Shared Secret to Record Keys

<div style="text-align: center;">

![TLS 1.3 密钥调度](./img/tls13-key-schedule-sketch.svg)

<p style="text-align: center;">图 3. TLS 1.3 密钥调度：Early / Handshake / Master 三层 Extract 与每个标签产出的 traffic secret</p>

</div>

把图 3 与源码对象对照，可以得到一条完整的表：

| 阶段 | 源码触发点 | HKDF 操作与标签 | 产物 |
| --- | --- | --- | --- |
| PSK binder | `PreSharedKeyExtension.deriveBinderKey` / `computeBinder` | `Extract(zeros, psk)` → `Expand("tls13 res binder", Hash(""))` 得 binder key；再用 `tls13 finished` 派生 finished key，对截断 ClientHello 的哈希做 HMAC | ClientHello 的 `pre_shared_key` binder |
| Early Secret | `ServerHello.setUpPskKD`（服务端 `T13ServerHelloProducer` 的恢复分支与客户端 `T13ServerHelloConsumer` 的恢复分支都会调用） | `HKDF-Extract(salt = 0^hashLen, IKM = PSK)` | `earlySecret` → `SSLSecretDerivation` |
| Handshake Secret | `ServerHello.T13ServerHelloProducer`：`ke.createKeyDerivation(shc).deriveKey("TlsHandshakeSecret")` 或 KEM 的 `KEMSenderPossession.getKey()` | `Extract(salt = Derive-Secret(Early, "derived", ""), IKM = shared secret)` | `handshakeSecret` → `SSLSecretDerivation` |
| 握手流量 secret | 同上，`TlsClientHandshakeTrafficSecret` / `TlsServerHandshakeTrafficSecret` | `Expand("tls13 c hs traffic" / "tls13 s hs traffic", Transcript-Hash(CH..SH), hashLen)` | 客户端/服务端握手读密钥与写密钥 |
| Master Secret | `Finished.T13FinishedProducer.onProduceFinished(Server)` 与客户端 `T13FinishedConsumer.onConsumeFinished` | `Extract(salt = Derive-Secret(Handshake, "derived", ""), IKM = 0^hashLen)` | `masterSecret` → 新的 `SSLSecretDerivation` |
| 应用流量 secret | 服务端 `onProduceFinished(Server)`、客户端 `onConsumeFinished` 与 `onProduceFinished(Client)` | `Expand("tls13 c ap traffic" / "tls13 s ap traffic", Transcript-Hash(CH..server Finished), hashLen)` | 双方的应用读/写密钥 |
| 导出器与恢复 | 同上 | `TlsExporterMasterSecret`（`exp master`）、`TlsResumptionMasterSecret`（`res master`） | `SSLSessionImpl` 的 exporter / resumption master secret |
| PSK（票据） | `NewSessionTicket.derivePreSharedKey` 与客户端 `T13NewSessionTicketConsumer` | `Expand("tls13 resumption", ticket_nonce, hashLen)`，IKM 为 resumption master secret | `TlsPreSharedKey`（`SecretKeySpec`） |
| 记录层 key / iv | `SSLTrafficKeyDerivation.createKeyDerivation` → `T13TrafficKeyDerivation` | `TlsKey` → `Expand("tls13 key", "", keySize)`；`TlsIv` → `Expand("tls13 iv", "", ivSize)` | `SSLSecretDerivation` 的 `key` / `iv`，供 `createReadCipher` / `createWriteCipher` 使用 |
| KeyUpdate | `KeyUpdate.KickstartProducer` / `Consumer` / `Producer` | `Expand("tls13 traffic upd", "", hashLen)` | 新的应用流量 secret，再重算 key / iv |


一个常被误解的点是 **traffic secret 的“方向”**：`c hs traffic` 派生出来的 key 是客户端写、服务端读；`s hs traffic` 派生出来的 key 是服务端写、客户端读。所以同一个 `SSLSessionImpl` 里没有“TLS 1.3 单把会话密钥”，按方向与会话阶段（handshake / application）各自在 `InputRecord` / `OutputRecord` 的读、写密码里持有；`KeyUpdate` 也只替换触发方向的那一半，对端方向等收到对方的 `KeyUpdate` 再换。

### Finished verify_data and Key Switch Order

`Finished.T13VerifyDataGenerator.createVerifyData` 的逻辑值得单独拿出来，因为它解释了一个常见困惑：“为什么客户端切换了读密钥之后，发自己的 Finished 还能用握手密钥？”

```text
secret = isValidation ? context.baseReadSecret : context.baseWriteSecret
finishedKey = HKDF-Expand-Label(secret, "finished", "", hashLength)
verifyData = HMAC(finishedKey, context.handshakeHash.digest())
```

`baseReadSecret` / `baseWriteSecret` 保存**当前方向当前阶段的 traffic secret**：握手阶段在 `ServerHello` 时被设为 handshake traffic secret，随后每次切换应用密钥（读或写）时同步更新为对应的 app traffic secret；而 `handshakeKeyDerivation` 在 Master Secret 派生后已经被替换成基于 master secret 的 `SSLSecretDerivation`。客户端收完服务端 Finished 时先换读密钥（读方向用 `s ap traffic`），但 `baseWriteSecret` 还是 `c hs traffic`；等客户端 `FinishedMessage` 用 `baseWriteSecret` 算完并写出、flush 之后，才把写密钥换成 `c ap traffic` 并更新 `baseWriteSecret`，而 `handshakeKeyDerivation` 留给后续的 exporter / resumption 派生。服务端对称：写完自己的 Finished 就把写密钥换成 `s ap traffic`，但要等收到客户端 Finished 才把读密钥换成 `c ap traffic`。

另外，客户端校验服务端 Finished 时 `handshakeHash.digest()` 里的 transcript 到 CertificateVerify 为止；服务端校验客户端 Finished 时包含服务端自己的 Finished。`HandshakeHash` 对入站/出站分别记账就是为了避免把“还没发出的 Finished”提前算进去。

## PSK and Session Resumption

### TLS 1.3 PSK: Tickets, Nonce, and Binder

TLS 1.3 会话恢复不再用 session id，而是 `NewSessionTicket` 发一张或多张票据，每个票据对应一个 PSK，下一次握手在 ClientHello 的 `pre_shared_key` 扩展里带 identity 和 binder。源码里这条线分成三段：

**第一段：服务端发 NST。** `NewSessionTicket.generateNST` 负责构造会话副本与 PSK：

```java
private static SecretKey derivePreSharedKey(CipherSuite.HashAlg hashAlg,
        SecretKey resumptionMasterSecret, byte[] nonce) throws IOException {
    try {
        KDF hkdf = KDF.getInstance(hashAlg.hkdfAlgorithm);

        byte[] hkdfInfo = SSLSecretDerivation.createHkdfInfo(
                "tls13 resumption".getBytes(), nonce, hashAlg.hashLength);
        // SSLSessionImpl.write() uses the PreSharedKey encoding for
        // the stateless session ticket; use SecretKeySpec instead of opaque
        // Key objects
        return new SecretKeySpec(hkdf.deriveData(
                HKDFParameterSpec.expandOnly(resumptionMasterSecret,
                hkdfInfo, hashAlg.hashLength)), "TlsPreSharedKey");
    } catch (GeneralSecurityException gse) {
        throw new SSLHandshakeException("Could not derive PSK", gse);
    }
}
```

这段代码有两个容易读错的细节：

- `"tls13 resumption"` 是**完整标签**，不经过 `SecretSchedule`，所以不会再加一次 `"tls13 "`；`nonce` 是 `incrTicketNonceCounter()` 返回的 1 字节计数器（从 1 开始，每次 NST 递增），作为 `HkdfLabel.context`。
- 返回类型是 `SecretKeySpec` 而不是 JCA 的 opaque `Key`，原因写在注释里：无状态票据需要把 `SSLSessionImpl` 序列化成 ticket，`SSLSessionImpl.write()` 用的是 `PreSharedKey` 编码，会读取 `SecretKeySpec` 的原始字节。

服务端保存票据的方式由 `statelessResumption` 决定：默认 `SSLSessionContextImpl.statelessSession` 为真，`SessionTicketSpec.encrypt(hc, sessionCopy)` 用当前 `StatelessKey` 加密会话副本生成 ticket；如果加密失败或 `statelessResumption` 被关掉，就退回把 `sessionId` 放进 `sessionCache`。`serverNewSessionTicketCount` 默认是 1，每次 `T13FinishedConsumer.onConsumeFinished(Server)` 在握手完成时发一张；之后 `SSLSocketImpl.tryNewSessionTicket()` 或 `SSLEngineImpl` 的 post-handshake 逻辑也可以在应用数据写出后补发（条件包括 `serverNewSessionTicketCount > 0`、非客户端、TLS 1.3、`handshakeContext == null`、双向未关、非 broken，并把 `conSession.updateNST` 置回 `false`）。

**第二段：客户端保存 NST。** `T13NewSessionTicketConsumer.consume` 检查 `hc.conContext.conSession.getResumptionMasterSecret()` 非空（为空说明服务端没给恢复材料，直接忽略），用 `sessionToSave.getSuite().hashAlg` 与 `nstm.getTicketNonce()` 重算 PSK，构造新的 `SessionId` 与 `SSLSessionImpl(sessionToSave, newId)`，`sessionToSave.addChild(sessionCopy)`，设置 `preSharedKey`、`ticketAgeAdd`、`pskIdentity`，最后 `sessionCache.put(sessionCopy, sessionCopy.isPSK())`。`SSLSessionContextImpl` 的客户端缓存除了 `sessionCache` 还有按 `host:port` 索引的 `sessionHostPortCache`——它是一个 `Cache.newSoftMemoryQueue(cacheLimit, timeout, 10)`，因为客户端可能对同一 host:port 持有多个 NST，`put(s, canQueue)` 在 `canQueue` 为真时入队。

**第三段：下次握手带 PSK。** 客户端 `CHPreSharedKeyProducer.produce` 只在 `chc.isResumption && chc.resumingSession != null` 时工作：

- 先确认 `localSupportedCertSignAlgs.containsAll(sessionSigAlgs)`，防止恢复会话里的签名算法与本次客户端配置不兼容；
- `psk = resumingSession.getPreSharedKey()`，非空才继续；`chc.pskIdentity = resumingSession.getPskIdentity()` 先保存一份，再 `consumePskIdentity()` 把它置空——目的就是 `SSLSessionImpl.consumePskIdentity` 注释写的 “PSK identities created from new_session_ticket messages should only be used once”；HRR 之后如果还要重发 ClientHello，生产者使用 `chc.pskIdentity` 而不是会话里的 identity；
- 把该会话从客户端 `sessionHostPortCache` 移除（`remove(sessionId, true)`），计算 `ageMillis = now - ticketCreationTime`、`obfuscatedAge = ageMillis + ticketAgeAdd`，填进 `CHPreSharedKeySpec`；
- 用 `createPskPrototype(hashLen, identities)` 生成 binder 占位（全零），再用 `PartialClientHelloMessage` 构造“截断 ClientHello”——包含 `legacy_version`、random、sessionId、cipherSuites、compressionMethods 和除 `pre_shared_key` 之外的全部扩展，再加上 identities 部分，但不包含 binders；
- 用 `PreSharedKeyExtension.computeBinder` 对截断 ClientHello 的摘要做 `tls13 finished` 的 HMAC。

binder key 的推导独立成方法，便于在服务端复用同一段逻辑做校验：

```java
private static SecretKey deriveBinderKey(HandshakeContext context,
        SecretKey psk, SSLSessionImpl session) throws IOException {
    try {
        CipherSuite.HashAlg hashAlg = session.getSuite().hashAlg;
        byte[] zeros = new byte[hashAlg.hashLength];
        byte[] label = ("tls13 res binder").getBytes();
        MessageDigest md = MessageDigest.getInstance(hashAlg.name);
        byte[] hkdfInfo = SSLSecretDerivation.createHkdfInfo(
                label, md.digest(new byte[0]), hashAlg.hashLength);
        KDF hkdf = KDF.getInstance(hashAlg.hkdfAlgorithm);
        HKDFParameterSpec spec = HKDFParameterSpec.ofExtract()
                .addSalt(zeros).addIKM(psk)
                .thenExpand(hkdfInfo, hashAlg.hashLength);
        return hkdf.deriveKey("TlsBinderKey", spec);
    } catch (GeneralSecurityException ex) {
        throw context.conContext.fatal(Alert.INTERNAL_ERROR, ex);
    }
}
```

注意这里用的是 `HKDFParameterSpec.ofExtract().addSalt(zeros).addIKM(psk).thenExpand(...)`，即**一次 Extract + 一次 Expand**；而 `SSLSecretDerivation.deriveKey` 里的 `expandOnly` 只做 Expand，因为它的输入已经是某个阶段的 secret。`deriveBinderKey` 的标签是 `"tls13 res binder"`，上下文是 `MessageDigest.getInstance(hashAlg.name).digest(new byte[0])`，也就是空串的摘要；这与图 3 里 Early Secret 的 `res binder` 是同一个公式，只是这里直接用 `psk` 做 Extract 的 IKM 而不经过 Early Secret 对象。

服务端消费 `pre_shared_key` 时分两种情况：`identity.length == SessionId.MAX_LENGTH` 视为服务端缓存里的 session id，调 `sessionCache.pull(identity)`；长度大于 `SessionId.MAX_LENGTH` 且 `statelessEnabled` 时视为无状态票据，用 `new SessionTicketSpec(shc, identity)` 解密并校验。binder 校验在 `PreSharedKeyExtension.CHPreSharedKeyUpdate.consume` 里通过 `checkBinder(shc, session, pskBinderHash, binder)` 完成：拿 `session.getPreSharedKey()` 重算 binder，用 `MessageDigest.isEqual` 比较，不等就 `ILLEGAL_PARAMETER("Incorrect PSK binder value")`，`finally` 里 `KeyUtil.destroySecretKeys(binderKey)` 清掉临时密钥。任何一步失败（identity 找不到、ticket 解密失败、binder 不匹配）都会走 `CHPreSharedKeyOnLoadAbsence` 把 `shc.resumingSession` 清空、`shc.isResumption = false`，回退到完整握手。

### TLS 1.3 Resumption and 0-RTT Boundaries

JDK 25 的 TLS 1.3 **不支持 0-RTT（early_data）**。证据在 `SSLTransport.decode` 里：对解出的每个 `Plaintext`，如果 `contentType == APPLICATION_DATA` 且 `!isNegotiated`，直接 `fatal(UNEXPECTED_MESSAGE, "Receiving application data before handshake complete")`，旁边注释明确写着 “Note that JDK does not support 0-RTT yet. Otherwise, it is needed to check early_data.”；`SSLEngineImpl` 侧的读写路径也没有 early data 的分支。因此：

- 会话恢复是 **1-RTT resumption**：客户端在 ClientHello 里带 PSK，服务端在 ServerHello 里确认 `selected_identity` 后直接进入 `EncryptedExtensions` + `Finished`，跳过 `Certificate` / `CertificateVerify`；但如果服务端拒绝 PSK，会自动退回完整握手；
- `jdk.tls.server.newSessionTicketCount=0` 可以关闭服务端主动发 NST；客户端仍可在后续连接里尝试恢复旧票据，只是拿不到新票据；
- 想验证“是不是真的复用了 PSK”，看 `SSLHandshake` 日志里 `ServerHello` 的 `pre_shared_key` 扩展与 `T13ServerHelloProducer` 选择的 `resumingSession`，而不是看有没有发 `NewSessionTicket`——发 NST 只说明服务端愿意给票据，不代表本次连接一定恢复了。

### TLS 1.2 Session Resumption as a Separate Path

TLS 1.2 没有 PSK 扩展，恢复靠 **session id** 或 **session ticket** 扩展，两条路都在 `ClientHello.T12ClientHelloConsumer` 里汇合：

- 服务端先消费 `CH_SESSION_TICKET` 扩展；如果带了 ticket 且能解出会话，`shc.resumingSession` 指向解出的会话；
- 若 `clientHello.sessionId.length() != 0`，再从 `SSLSessionContextImpl.get(sessionId)` 取；取到后校验 `previous.isRejoinable()`、协议版本相同、需要客户端认证时 `getPeerPrincipal()` 不抛异常、套件可协商且客户端支持、`identificationProtocol` 一致；
- 校验通过设 `shc.isResumption = true`、`shc.resumingSession = previous`，否则走完整握手。

TLS 1.2 的恢复密钥由 `SSLMasterKeyDerivation` 的 `LegacyMasterKeyDerivation` 处理：`protocolVersion.id >= TLS12.id` 时用 `SunTls12MasterSecret`，否则 `SunTlsMasterSecret`；如果会话用了 extended master secret（`useExtendedMasterSecret`，由 `jdk.tls.useExtendedMasterSecret` 控制，默认开），master secret 的算法名换成 `SunTlsExtendedMasterSecret`，并且 `context.handshakeHash.utilize()` 后 `digest()` 得到的 session hash 作为 PRF 输入；否则用 `clientHelloRandom.randomBytes` 拼 `serverHelloRandom.randomBytes`。恢复时 `T12ServerHelloProducer` 直接把 `resumingSession` 的协议、套件、master secret 拿来用，`T12FinishedProducer` 跳过证书交换直接发 `Finished`。注意 TLS 1.2 的 `FinishedMessage` 与 TLS 1.3 不共用 `VerifyDataGenerator`：`T12VerifyDataGenerator` 取 `seed = handshakeHash.digest()`，按“自己是发送方还是校验方”选出标签 `"client finished"` 或 `"server finished"`，再用 `TlsPrfParameterSpec(masterSecretKey, tlsLabel, seed, 12, ...)` 和 `KeyGenerator.getInstance("SunTls12Prf")` 生成 12 字节 verify_data；TLS 1.3 则输出 hash 长度。

TLS 1.2 的重协商是 TLS 1.3 没有的另一块复杂度。`ClientHello.T12ClientHelloConsumer` 检测到 `conContext.isNegotiated` 时：若 `!secureRenegotiation && !allowUnsafeRenegotiation`，fatal `HANDSHAKE_FAILURE("Unsafe renegotiation is not allowed")`；`jdk.tls.rejectClientInitiatedRenegotiation` 默认 `false`，设成 `true` 可让服务端拒绝客户端发起的重协商；`sun.security.ssl.allowUnsafeRenegotiation` 默认 `false`，即默认禁止不安全的旧式重协商。

## Record Layer

### Record Format and Size

记录层的公共常量在 `Record` / `SSLRecord`：内容类型 `CHANGE_CIPHER_SPEC=20`、`ALERT=21`、`HANDSHAKE=22`、`APPLICATION_DATA=23`，明文分片上限 `maxDataSize = 16384`（2^14），记录头 5 字节（type 1 + legacy_version 2 + length 2），另设 `maxLargeRecordSize = 16709` 作为含填充与 tag 的超额上限。TLS 1.3 的 `OutputRecord.calculateFragmentSize` 在返回可用分片大小时会先减掉 1 字节内层 content type 和 16 字节零填充，避免应用数据写满 16384 后加上尾部防护字段超限。

`InputRecord.bytesInCompletePacket()` 读前 2 字节长度判断一条记录是否收全；`SSLEngineInputRecord.decode` 负责把完整的 TLSCiphertext 解成 `Plaintext`。`SSLTransport.decode` 把上层异常翻译成告警/异常：`AEADBadTagException` → fatal `BAD_RECORD_MAC`，`BadPaddingException` → 握手阶段 `HANDSHAKE_FAILURE`、否则 `BAD_RECORD_MAC`，`UnsupportedOperationException`（如收到 SSLv2Hello）→ 回 `encodeV2NoCipher` 并 fatal `UNEXPECTED_MESSAGE`，`InterruptedIOException` / `SocketException` 直接透传且不关闭底层 socket。

### TLS 1.3: Outer APPLICATION_DATA + Inner Content Type

TLS 1.3 把真实 content type 藏进密文内部，外层统一写 `APPLICATION_DATA(23)`、legacy_version 写 `0x0303`。`OutputRecord.t13Encrypt` 负责在加密前把 `contentType` 和 16 字节零追加到明文尾部：

```java
private static long t13Encrypt(
        SSLWriteCipher encCipher, byte contentType, ByteBuffer destination,
        int headerOffset, int dstLim, int headerSize,
        ProtocolVersion protocolVersion) {
    if (!encCipher.isNullCipher()) {
        // inner plaintext, using zero length padding.
        int endOfPt = destination.limit();
        int startOfPt = destination.position();
        destination.position(endOfPt);
        destination.limit(endOfPt + 1 + T13PaddingHolder.zeros.length);
        destination.put(contentType);
        destination.put(T13PaddingHolder.zeros);
        destination.position(startOfPt);
    }

    // use the right TLSCiphertext.opaque_type and legacy_record_version
    ProtocolVersion pv = protocolVersion;
    if (!encCipher.isNullCipher()) {
        pv = ProtocolVersion.TLS12;
        contentType = ContentType.APPLICATION_DATA.id;
    } else if (protocolVersion.useTLS13PlusSpec()) {
        pv = ProtocolVersion.TLS12;
    }

    byte[] sequenceNumber = encCipher.authenticator.sequenceNumber();
    encCipher.encrypt(contentType, destination);

    // Finish out the record header.
    int fragLen = destination.limit() - headerOffset - headerSize;
    destination.put(headerOffset, contentType);
    destination.put(headerOffset + 1, pv.major);
    destination.put(headerOffset + 2, pv.minor);

    // fragment length
    destination.put(headerOffset + 3, (byte)(fragLen >> 8));
    destination.put(headerOffset + 4, (byte)fragLen);

    // Update destination position to reflect the amount of data produced.
    destination.position(destination.limit());

    return Authenticator.toLong(sequenceNumber);
}
```

其中 `T13PaddingHolder.zeros = new byte[16]`。注意注释说的是 “using zero length padding” 但代码实际追加了 16 字节零：TLS 1.3 允许任意长度的零填充，JSSE 固定填 16 字节。`encCipher.encrypt(contentType, destination)` 调用的 `T13GcmWriteCipher.encrypt` 会计算 nonce（静态 `iv` 与序列号做 XOR，序列号长度 8 字节，nonce 12 字节），用 `GCMParameterSpec(tagSize * 8, nonce)` 初始化 `Cipher`，再把 `Authenticator.TLS13Authenticator.acquireAuthenticationBytes(type, length, sequence)` 返回的 5 字节 AAD 喂给 `cipher.updateAAD`。

`TLS13Authenticator` 是 TLS 1.3 AAD 的生成器：

```java
private static final class TLS13Authenticator extends SSLAuthenticator {
    // Block size of TLS v1.3:
    //     record type + protocol version + record length + sequence number
    private static final int BLOCK_SIZE = 13;   // 1 + 2 + 2 + 8

    private TLS13Authenticator(ProtocolVersion protocolVersion) {
        super(new byte[BLOCK_SIZE]);
        block[9] = ProtocolVersion.TLS12.major;
        block[10] = ProtocolVersion.TLS12.minor;
    }

    @Override
    byte[] acquireAuthenticationBytes(
            byte type, int length, byte[] sequence) {
        byte[] ad = Arrays.copyOfRange(block, 8, 13);

        // Increase the implicit sequence number in the block array.
        increaseSequenceNumber();

        ad[0] = type;
        ad[3] = (byte)(length >> 8);
        ad[4] = (byte)(length & 0xFF);

        return ad;
    }
}
```

`block` 的后 13 字节布局是 `record type (1) + legacy_version (2) + length (2) + sequence (8)`，但 `acquireAuthenticationBytes` 返回的 `ad` 只是 `block[8..13)` 这 5 字节：`ad[0] = type`、`ad[1..3)` 是构造时写入的 `0x03 0x03`、`ad[3..5)` 是密文长度（不含 5 字节头）。序列号部分在 `block[1..9)` 里由 `increaseSequenceNumber()` 维护，不出现在 AAD 里，而是参与 nonce 的 XOR——这正是 TLS 1.3 的隐式序列号设计：不传 sequence 参数也能保证每条记录的 nonce 唯一。`decrypt` 端解出明文后从尾部往前扫零字节，第一个非零字节就是内层真实 content type，把 `limit` 截到它后面再交给 `Plaintext`；如果解出来的 `contentType == CHANGE_CIPHER_SPEC`，TLS 1.3 直接返回空 `Plaintext(NONE, ...)` 当作兼容 CCS 丢弃。

`TLS 1.3` 的关闭也走内层 `Alert`：`close_notify` 用当前写密钥加密成 APPLICATION_DATA 记录；`TransportContext.passiveInboundClose` 收到对端 `close_notify` 后，是否需要回一个 `close_notify` 取决于 `acknowledgeCloseNotify`（默认 `false`）以及协商版本——TLS 1.2 及以下通常要回，TLS 1.3 默认不回，只关闭入站。这解释了为什么抓包里常看到 TLS 1.3 连接一端直接消失而没有双向 close_notify。

### Key Usage and KeyUpdate

TLS 1.3 的 AEAD 有使用上限，JDK 25 用系统属性 `jdk.tls.keyLimits` 控制，默认解析为：

```text
jdk.tls.keyLimits=AES/GCM/NoPadding KeyUpdate 2^37, ChaCha20-Poly1305 KeyUpdate 2^37
```

`SSLReadCipher` / `SSLWriteCipher` 在构造时读取对应算法的上限，设 `keyLimitCountdown` 并开启 `keyLimitEnabled`；每次 `encrypt` / `decrypt` 之后减去本次处理的明文字节数，`atKeyLimit()` 在计数小于 0 时返回 `true`。`SSLSocketImpl.AppOutputStream.write`、`SSLEngineImpl.wrap` 等在写出记录后检查 `outputRecord.seqNumIsHuge() || outputRecord.writeCipher.atKeyLimit()`，成立就 `tryKeyUpdate()`：

- 触发方由 `KeyUpdate.KickstartProducer` 生产 `KeyUpdateMessage`：`seqNumIsHuge()` 或到达限额时请求对端也更新（`KeyUpdateRequest.REQUESTED`，值为 1），否则 `NOTREQUESTED`（0）；
- 发送方 `KeyUpdateProducer` 用 `SSLTrafficKeyDerivation` 以当前写 secret 为输入执行 `deriveKey("TlsUpdateNplus1")` 得 `traffic upd` 的新 secret，再重算 key / iv，切换 `outputRecord.writeCipher`；
- 接收方 `KeyUpdateConsumer` 对读方向做同样的事；如果收到的 `KeyUpdateRequest` 是 `REQUESTED`，回发一条 `NOTREQUESTED` 的 `KeyUpdate`，否则不回。

`KeyUpdate` 是 post-handshake 消息：握手完成后 `kickstart()` 会创建 `PostHandshakeContext`，`HandshakeContext.dispatch` 查表发现注册了 `KEY_UPDATE` consumer 就直接处理；SSLEngine 模式下它同样被排除在“必须延迟到 `NEED_TASK`”的消息之外，即收到 KeyUpdate 一般可以在 `unwrap` 中同步处理完，不必额外起任务。

### TLS 1.2 Record Protection

TLS 1.2 的 `InputRecord` / `OutputRecord` 由 `SSLSocketInputRecord` / `SSLEngineInputRecord` 与对应 OutputRecord 实现，区别在于：

- 没有“外包统一 APPLICATION_DATA”这一层：真正的 content type 就在 5 字节头里，CBC 模式用显式 IV（TLS 1.1 起）或隐式 IV（TLS 1.0 / SSL 3.0），AEAD 模式用固定 IV 加显式 nonce；
- MAC-then-encrypt 与 encrypt-then-MAC 的差异由 `SSLCipher` 的子类处理，`SSLTrafficKeyDerivation.LegacyTrafficKeyDerivation` 用 `SunTls12KeyMaterial`（TLS 1.2）或 `SunTlsKeyMaterial` 派生 client/server write key、IV 与 MAC key；`TLS 1.1+` 的 CBC 套件把 `ivSize` 设为 0，因为显式 IV 随记录发送；AEAD 套件用 `cipher.fixedIvSize`；
- `ChangeCipherSpec` 在 TLS 1.2 是真正要消费的消息：`T12FinishedConsumer` 会检查 `conContext.consumers` 里是不是还留着 `CHANGE_CIPHER_SPEC`，如果还没被消费掉，直接 fatal `UNEXPECTED_MESSAGE("Missing ChangeCipherSpec message")`；而在 TLS 1.3 它只是为了兼容中间盒的 dummy 消息，生产与消费都走 `ChangeCipherSpec.t13Producer` / `t13Consumer`，不参与 transcript。

## Trust, Identity, and Extensions

### Certificate Chain Validation: From CertificateMessage to Validator

握手消费 `CertificateMessage` 时，JSSE 并不直接调用 `TrustManager` 的短方法就完事，而是：

1. `T13CertificateConsumer` 解析每条 `CertificateEntry`，把链交给 `X509TrustManager.checkServerTrusted(certs, "UNKNOWN", engine/socket)`（服务端校验客户端时同理 `checkClientTrusted`）；
2. 如果注册的 `TrustManager` 是 `X509ExtendedTrustManager`，会传具体 `Socket` 或 `SSLEngine`，这样 `X509TrustManagerImpl` 能通过 `getHandshakeSession()` 读取本次握手会话；
3. `X509TrustManagerImpl.checkTrusted` 构造 `SSLAlgorithmConstraints.forSocket(...)` 或 `forEngine(...)`，把本地支持的签名算法列表（来自 `ExtendedSSLSession.getLocalSupportedSignatureAlgorithms()`）一并放进约束，再调 `Validator.validate(chain, null, responseList, constraints, authType)`；
4. `responseList` 来自 `ExtendedSSLSession.getStatusResponses()`，即服务端在证书里装订的 OCSP stapling 响应；没有装订时是空列表；
5. 校验失败的 `CertPathValidatorException` 由 `CertificateMessage.getCertificateAlert` 翻译成具体告警：`REVOKED` → `CERTIFICATE_REVOKED`（装了 OCSP 时 `BAD_CERT_STATUS_RESPONSE`）、`UNDETERMINED_REVOCATION_STATUS` → `CERTIFICATE_UNKNOWN`、`EXPIRED` → `CERTIFICATE_EXPIRED` 等。

`X509TrustManagerImpl` 的 `validatorType` 来自 `TrustManagerFactory` 的参数（`PKIX` 对应 `sun.security.validator.PKIXValidator`），`trustedCerts` 是初始化的信任锚集合；`clientValidator` 与 `serverValidator` 用两个 `volatile` 字段分开缓存，避免“客户端与服务端扩展检查不同”的校验器互相覆盖。注意默认的 `SSLContext` 不再使用旧的 `X509TrustManagerImpl` 简化校验路径，除非调用方显式传入自己的 `X509TrustManager` 且不是 `X509ExtendedTrustManager`（会被 `AbstractTrustManagerWrapper` 包装成扩展接口）。

### Hostname and SNI: endpointIdentificationAlgorithm

JSSE 默认**不**要求主机名校验，除非应用设置了 `SSLParameters.setEndpointIdentificationAlgorithm("HTTPS")`（`HttpsURLConnection` 与 `java.net.http.HttpClient` 会自动设置）。这时 `X509TrustManagerImpl.checkTrusted` 在链校验之后调用 `checkIdentity(session, trustedChain, identityAlg, checkClientTrusted)`：

- `chainsToPublicCA = AnchorCertificates.contains(trustedChain[trustedChain.length - 1])`，用于决定是否放宽到公共 CA 的默认规则；
- `peerHost` 去掉末尾的点，IPv6 字面量去掉方括号；
- 非客户端校验（即客户端校验服务端）时，优先从 `session.getRequestedServerNames()` 取 `SNIHostName`（`getHostNameInSNI` 只接受 `SNIHostName` 类型），先用 SNI 主机名做 `HostnameChecker.getInstance(TYPE_TLS).match(hostname, cert, chainsToPublicCA)`；若 SNI 校验抛异常且 SNI 与 `peerHost` 忽略大小写相同，则抛出该异常，否则回退到 `peerHost` 再校验一次；
- `identityAlg` 为 `HTTPS` 时用 `HostnameChecker.TYPE_TLS`，`LDAP` / `LDAPS` 时用 `TYPE_LDAP`，其它字符串抛 `CertificateException("Unknown identification algorithm: ...")`；服务端调用 `checkClientTrusted` 还带 `HTTPS` 会抛 `CertificateException("Endpoint Identification Algorithm HTTPS is not supported on the server side")`。

SNI 的发送侧由 `ServerNameExtension` 负责：`SSLSocketImpl.doneConnect()` 会用 `Utilities.addToSNIServerNameList(conContext.sslConfig.serverNames, peerHost)` 把 `peerHost` 填进 SNI；`jsse.enableSNIExtension` 默认 `true`，设成 `false` 可关闭。服务端收到 `CH_SERVER_NAME` 后，`ServerNameExtension.CHServerNameConsumer` 只在配置了 `SNIMatcher` 列表（`SSLParameters.setSNIMatchers`）时才校验：**没有 matcher 时直接忽略 SNI**；配置了 matcher 但 `chooseSni` 没有选出匹配项，则 fatal `UNRECOGNIZED_NAME("Unrecognized server name indication")`。另外，恢复会话时如果 SNI 与 `resumingSession.serverNameIndication` 不一致，会把 `shc.isResumption` 置回 `false` 并清空 `resumingSession`，不会沿用旧会话。另外，`X509TrustManagerImpl` 在启用主机名校验时还会从会话的 `requestedServerNames` 取客户端发来的 SNI 主机名优先匹配，这也是“连接用 IP、证书是给域名时，开不开 HTTPS endpoint identification 结果不同”的原因。

### ALPN: Different Messages in TLS 1.2 and TLS 1.3

ALPN 扩展在 `SSLExtension` 里有三个入口：`CH_ALPN`（ClientHello）、`SH_ALPN`（TLS 1.2 ServerHello）、`EE_ALPN`（TLS 1.3 EncryptedExtensions）。`AlpnExtension.CHAlpnProducer` 从 `SSLParameters.getApplicationProtocols()` 构造协议名列表：列表为空时只记录一条 `"No available application protocols"` 日志并返回 `null`（不发送扩展）；某个协议名为空、超过 255 字节（`MAX_AP_LENGTH`）或整个列表超过 `MAX_AP_LIST_LENGTH` 时，才 fatal `ILLEGAL_PARAMETER`。服务端 `CHAlpnConsumer` 先读 `CH_ALPN`，然后 `SHAlpnProducer` 选择协议：

- 如果 `SSLEngine` 设置了 `engineAPSelector`（或 `SSLSocket` 设置了 `socketAPSelector`），调用回调；回调返回 `null` 或返回不在客户端列表里的协议（空串除外）都 fatal `NO_APPLICATION_PROTOCOL("No matching application layer protocol values")`；
- 没有回调时，按服务端 `sslConfig.applicationProtocols` 的顺序遍历，取第一个也在客户端列表里的；一个都不匹配则 fatal `NO_APPLICATION_PROTOCOL`；
- 如果客户端没发 ALPN，服务端把 `applicationProtocol` 置空字符串；如果回调返回空字符串，也视作不协商 ALPN。

协商结果写进 `conContext.applicationProtocol`，应用侧通过 `SSLSession.getApplicationProtocol()` 读取（`SSLEngine` 也可以直接读 `getApplicationProtocol()`）；`AlpnExtension.CHAlpnConsumer` 的注释特别说明：与 RFC 7301 一致，ALPN 不建立会话属性，会话恢复时旧的 ALPN 内容无关，必须重新协商。

### OCSP Stapling and Handshake Material

`StatusResponseManager` 给证书装订 OCSP 响应。客户端默认会发 `CH_STATUS_REQUEST`（`jdk.tls.client.enableStatusRequestExtension=true`），服务端默认不响应（`jdk.tls.server.enableStatusRequestExtension=false`）；开启服务端后，`T13CertificateProducer` 在构造 `T13CertificateMessage` 时调用 `StatusResponseManager.processStapling(shc)` 把响应放进对应 `CertificateEntry` 的扩展里。客户端 `T13CertificateConsumer` 把 `session.getStatusResponses()` 传给 `X509TrustManager`；`CertificateMessage.getCertificateAlert` 在 `staplingActive` 为真时会把 `REVOKED` 映射成 `BAD_CERT_STATUS_RESPONSE` 而不是 `CERTIFICATE_REVOKED`，这样对端能区分“证书被吊销”与“你给的装订响应无效”。

### JDK 25 Named Groups and Hybrid KEM

`NamedGroup` 在 JDK 25 里既支持传统 `EC` / `FFDHE` / `XDH`，也支持 `ML_KEM` 与混合组。静态初始化的默认列表第一位是 **`X25519MLKEM768`**（`0x11ec`，名称字符串 `"X25519MLKEM768"`），然后是 `X25519`、`secp256r1`、`secp384r1`、`secp521r1`、`x448`、`ffdhe2048` … `ffdhe8192`，各组的 `isAvailable` 由 `jdk.tls.disabledAlgorithms` 与算法约束决定。属性 `jdk.tls.namedGroups` 可以覆盖这个列表（值用 `x25519`、`secp256r1`、`x25519mlkem768` 这类名字），排查“客户端和服务端支持的组没有交集导致 HRR 甚至握手失败”时，这是第一个该检查的属性。

`KEMKeyExchange` 与 `NamedGroupScheme.NAMED_GROUP_KEM` 负责 KEM 组的密钥交换：客户端 `CHKeyShareProducer` 生成 KEM 封装密钥对并把公钥放进 key_share（`KEMKeyExchange.KEMCredentials` / `KEMReceiverPossession`），服务端用 `KEMSenderPossession` 封装并取共享密钥；由于 KEM 的密文要等服务端 `ServerHello` 才回来，`ServerHello.T13ServerHelloProducer` 里取共享密钥的分支是 `KEMKeyExchange.KEMSenderPossession.getKey()`，而不是 ECDHE 的 `createKeyDerivation(...).deriveKey("TlsHandshakeSecret")`。这也解释了 HRR 在 KEM 组下的行为：如果客户端第一个 key_share 的组服务端不支持，服务端发 HRR 并给出服务端支持的组，客户端重发 ClientHello2 时只重新生成 `key_share`（以及 cookie），PSK binder 用保存的 `pskIdentity` 重算。

## LTS Differences and Boundaries

| JDK LTS | TLS 默认协议 | TLS 1.3 实现差异 | 备注 |
| --- | --- | --- | --- |
| JDK 8 | TLS 1.2（TLS 1.0 / 1.1 后续小版本逐步禁用） | 无 TLS 1.3 | 没有 `javax.crypto.KDF`，没有 TLS 1.3 KeyUpdate / NST / PSK；安全更新中 `jdk.tls.disabledAlgorithms` 陆续禁用 RC4、3DES、SHA1 签名 |
| JDK 11 | TLS 1.3 + TLS 1.2（JEP 332 引入 TLS 1.3） | 有 TLS 1.3，默认 named groups 无混合 KEM，HKDF 由内部实现完成 | `SSLContextImpl` 已有 `TLS13Context`，`NamedGroup` 无 `ML_KEM_*` |
| JDK 17 | TLS 1.3 + TLS 1.2 | 与 JDK 11 同代，后续更新强化 `jdk.tls.disabledAlgorithms`、默认启用 `X25519MLKEM768` 之前的标准组 | 仍支持 TLS 1.0/1.1 服务名但默认被禁 |
| JDK 21 | TLS 1.3 + TLS 1.2 | 默认 named groups 为 `X25519`、`secp256r1`、`secp384r1`、`secp521r1`、`x448`、`ffdhe*`；没有 ML-KEM 与混合组，HKDF 仍走内部实现 | `NamedGroup` 无 `ML_KEM_*` / `X25519MLKEM768`，也没有 `javax.crypto.KDF` 标准 API |
| JDK 25 | TLS 1.3 + TLS 1.2 | `SSLSecretDerivation` 使用 `javax.crypto.KDF`（JEP 510）；默认首个 named group 为 `X25519MLKEM768`；`PreSharedKeyExtension` / `NewSessionTicket` 均走 KDF + `HKDFParameterSpec` | 不支持 0-RTT；DTLS 仍以 `DTLSv1.0` / `DTLSv1.2` 服务名暴露 |

JDK 24 不是 LTS，但它是 ML-KEM（JEP 496）进入 JDK 的版本；JDK 25 沿用这套 KEM 实现，并把混合组 `X25519MLKEM768` 放在默认 named groups 的第一位。所以跨 JDK 21 → 25 看抓包时，ClientHello 的 `key_share` 从纯 ECDHE 变成“KEM 封装公钥 + 经典 ECDHE 组合”，长度会明显变大。

读旧版 JDK 的 JSSE 源码时，最容易踩的差异是：

- **TLS 1.3 内部类名字变化**：JDK 11 的 `KeySchedule`、`KeyDerivation` 在后续版本被拆成 `SSLSecretDerivation`、`SSLTrafficKeyDerivation`、`SSLBasicKeyDerivation`；在 JDK 11/17 源码里搜 `SSLSecretDerivation` 可能搜不到。
- **KDF 调用方式变化**：JDK 25 里所有 HKDF 都是 `javax.crypto.KDF` + `HKDFParameterSpec`，JDK 21 及更早是内部 `HKDF` 工具类；同一段 `deriveKey` 代码不能跨版本直接贴。
- **默认组变化**：JDK 25 的首选组是 KEM 混合组，握手抓包里 `key_share` 长度明显大于 X25519 的 32 字节；JDK 21 及更早没有这个分支。

## Diagnostics and Common Misconceptions

### What to Check First in TLS Handshake Troubleshooting

1. **先确认协议与套件的可用集合**：`-Djavax.net.debug=ssl:handshake:verbose`（或 `ssl,handshake,record`）会打印 `SSLHandshake` 消费/生产每条消息的日志；如果看到 `No appropriate protocol (protocol is disabled or cipher suites are inappropriate)`，问题在 `HandshakeContext` 构造时的 `activeProtocols` / `activeCipherSuites` 为空，优先查 `jdk.tls.disabledAlgorithms`、`jdk.tls.client.protocols` / `jdk.tls.server.protocols`。
2. **看 HRR 与 named groups**：日志里出现 `HELLO_RETRY_REQUEST` 说明首个 `key_share` 组不被接受，`-Djdk.tls.namedGroups=x25519,secp256r1` 可以快速验证是否 KEM 组或某个组触发的兼容性问题；注意 HRR 会把 transcript 重置为 `message_hash(ClientHello1)`，不是普通重发。
3. **区分“没协商上 PSK”与“服务端没发票据”**：`-Djdk.tls.server.newSessionTicketCount=0` 可关掉主动 NST；要确认本次是否恢复，看 `ServerHello` 里有没有 `pre_shared_key` 扩展与 `selected_identity`，以及日志里 `T13ServerHelloProducer` 走的是 `resumingSession` 还是完整握手分支。
4. **看会话缓存与票据超时**：`-Djavax.net.ssl.sessionCacheSize=...` 调整大小；服务端 `jdk.tls.server.sessionTicketTimeout` 可覆盖超时（必须在 0 到 `NewSessionTicket.MAX_TICKET_LIFETIME` 之间）；`SSLSessionContextImpl.get` 每次都会检查 `isTimedout`，过期会话直接 `invalidate`，所以“刚连完下一次恢复失败”要同时看客户端 `sessionHostPortCache` 是不是把会话用掉了（PSK identity 一次性）。
5. **看证书与主机名**：证书链失败看 `VALIDATION` 日志里的 `CertPathValidatorException` reason，再对照 `getCertificateAlert` 映射；主机名失败确认 `SSLParameters.setEndpointIdentificationAlgorithm("HTTPS")` 是否设置、SNI 与 `peerHost` 是否一致。
6. **看记录层错误**：`BAD_RECORD_MAC` 优先排查中间盒是否在改记录长度或 TLS 1.3 兼容 CCS；TLS 1.3 的 `SSLProtocolException` / `BAD_RECORD_MAC` 也可能是对端把明文与密文记录混发。

### Common Misconceptions

- **“JSSE 握手是一个 switch-case 状态机”**：不是。状态是 `handshakeConsumers` / `handshakeProducers` 两个表加 `handshakeKeyDerivation` 与 `baseReadSecret/baseWriteSecret`；`SSLHandshake` 枚举只做消息类型到处理器的映射。
- **“SSLSocket 和 SSLEngine 是两套握手实现”**：不是。两者共用 `TransportContext`、`HandshakeContext` 与记录层，区别只在传输适配与 `useDelegatedTask()`（`SSLEngine` 需要调用方执行 `DelegatedTask`，`SSLSocket` 同步执行）。
- **“TLS 1.3 只有一把会话密钥”**：不是。有握手流量密钥与应用流量密钥两代，每代分方向（`c` / `s`），`InputRecord.readCipher` 与 `OutputRecord.writeCipher` 各自持有；`KeyUpdate` 也只更新触发方向。
- **“TLS 1.3 的 ALPN / SNI 还在 ServerHello 里”**：TLS 1.3 把它们放进 `EncryptedExtensions`，`SSLExtension` 里是 `EE_ALPN`、`EE_SERVER_NAME`；排查扩展解析时不要只盯 `ServerHello`。
- **“NewSessionTicket 意味着 0-RTT”**：JDK 25 不支持 0-RTT；NST 只用于 1-RTT resumption，客户端下次握手仍需发送 ClientHello 并等 ServerHello 确认 PSK。
- **“Default 信任库就是 `cacerts`”**：`TrustStoreManager` 的顺序是 `javax.net.ssl.trustStore` → `jssecacerts` → `cacerts`；如果 `$JAVA_HOME/lib/security/` 下存在 `jssecacerts`，它会覆盖 `cacerts`。
- **“TLS 1.2 的 Finished 与 TLS 1.3 的 Finished 是一套校验代码”**：不是。`Finished` 里按 `VerifyDataScheme` 分成 `S30` / `T10` / `T12` / `T13` 四个生成器，TLS 1.2 用 `TlsPrfParameterSpec`（`SunTls12Prf`）对 `masterSecret`、标签 `"client finished"` / `"server finished"` 与 `handshakeHash.digest()` 做 PRF 输出 12 字节，TLS 1.3 走 `finished_key = Expand(baseSecret, "finished", "")` 再 HMAC 当前 transcript 摘要。

## Links

- [Security](/docs/CS/Java/JDK/Basic/Security.md)：JSSE 的 API 契约、Provider、KeyStore 与访问控制
- [HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md)：`java.net.http.HttpClient` 如何用 `SSLEngine` 接入 TLS
- [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md)：Java Agent 与字节码插桩，可与 TLS 日志排查配合
- [JDK](/docs/CS/Java/JDK/JDK.md)：JDK 子树总枢纽与版本基线
- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)：VM 层与运行时基础

## References

1. [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
2. [RFC 8446 Section 7.1: Key Schedule](https://www.rfc-editor.org/rfc/rfc8446#section-7.1)
3. [Java SE 25 Security Guide: JSSE Reference Guide](https://docs.oracle.com/en/java/javase/25/security/jsse/JSSERefGuide.html)
4. [JEP 510: Key Derivation Function API](https://openjdk.org/jeps/510)
5. [JEP 332: Transport Layer Security (TLS) 1.3](https://openjdk.org/jeps/332)
6. [OpenJDK JSSE Source: sun.security.ssl](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.base/share/classes/sun/security/ssl)
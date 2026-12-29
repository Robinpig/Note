## Introduction

JDK 的安全能力分为两块：**密码学与 TLS 的 API 体系（JCA / JCE / JSSE）**，以及已经退场的**沙箱权限模型（SecurityManager / AccessController）**。前者仍是 Java 应用做摘要、签名、加解密、密钥管理与 TLS 通信的标准底座；后者在 JDK 17 被弃用（[JEP 411](https://openjdk.org/jeps/411)），JDK 24 被永久禁用（[JEP 486](https://openjdk.org/jeps/486)）——`System.setSecurityManager` 现在总是抛 `UnsupportedOperationException`，`AccessController.doPrivileged` 直接执行动作，不再做任何权限检查。

因此，JDK 25 上谈「Java 安全」要分三层：

1. **算法与协议层**：用 JCA / JCE / JSSE 的 `MessageDigest`、`Signature`、`Cipher`、`KeyStore`、`SSLContext` 正确实现密码学操作，不自己造算法、不依赖过时算法；
2. **进程与模块边界**：强封装（17+）、最小化的 `--add-opens` / `--add-exports`、原生访问限制（JNI 告警与 `--enable-native-access`）、JAR 签名与反序列化过滤；
3. **输入与依赖边界**：JNDI、反序列化、XML 解析、表达式与日志注入——JDK 不再提供运行期沙箱，输入校验和依赖治理必须由应用和平台承担。

本页以 **JDK 25 LTS** 为准，覆盖 JCA 架构、常用密码学 API、KeyStore / `keytool`、TLS 默认值和 SecurityManager 退场后的替代边界。

<div style="text-align: center;">

![JCA/JSSE 安全架构与 JDK 25 安全边界](./img/security-architecture-sketch.svg)

<p style="text-align: center;">图 1. JCA/JSSE 安全架构：应用经 getInstance 选 Provider 的 SPI 引擎，TLS 侧由 SSLContext 串起 KeyStore 与 TrustManager，底部是 SecurityManager 退场后的新边界。</p>

</div>

## JCA Architecture and Providers

### Provider Model

JCA（Java Cryptography Architecture）是**基于 Provider 的服务发现架构**：应用不直接 `new` 算法实现，而是调用 `getInstance(algorithm)`，由 `java.security.Security` 按优先级遍历已注册的 `java.security.Provider`，找到实现该算法的 SPI 引擎并返回包装对象。`Cipher`、`Signature`、`MessageDigest`、`KeyStore`、`SSLContext` 都遵循这个模式。

Provider 的优先级与实现由 `$JAVA_HOME/conf/security/java.security` 定义（JDK 9 起从 `lib/security/` 移到 `conf/security/`）。JDK 25 源码里的默认顺序：

```properties
security.provider.tbd=SUN
security.provider.tbd=SunRsaSign
security.provider.tbd=SunEC
security.provider.tbd=SunJSSE
security.provider.tbd=SunJCE
security.provider.tbd=SunJGSS
security.provider.tbd=SunSASL
security.provider.tbd=XMLDSig
security.provider.tbd=SunPCSC
security.provider.tbd=JdkLDAP
security.provider.tbd=JdkSASL
security.provider.tbd=SunPKCS11
```

（`tbd` 在构建期被替换为序号；Windows 追加 `SunMSCAPI`，macOS 追加 `Apple`。）三类常见操作：

- **查看**：`Security.getProviders()`、`Security.getAlgorithms("Cipher")`、`Security.getProvider("SunJCE")`；
- **动态注册**：`Security.addProvider(new MyProvider())` 或 `Security.insertProviderAt(provider, 1)`（位置 1 优先）；
- **显式指定**：`Cipher.getInstance("AES/GCM/NoPadding", "SunJCE")`，生产上需要固定实现时优先显式传 Provider，避免升级 JDK 后默认 Provider 顺序变化改变行为。

自定义或第三方 Provider 通过 SPI 子类实现（如 `CipherSpi`、`MessageDigestSpi`）；Java 9 起还能用模块化的 `Provider` 构造方式注册服务。`getInstance` 的延迟选择语义在部分引擎（如 JDK 25 的 `KDF`）上存在：拿到对象时不一定已选定 Provider，调用具体操作时才遍历 Provider，不能假定 `getProvider()` 在操作前就固定。

### Engine Classes Overview

| 能力 | 入口类 | 常用 SPI | 典型算法/变换 |
| :-- | :-- | :-- | :-- |
| 摘要 | `MessageDigest` | `MessageDigestSpi` | `SHA-256`、`SHA3-256` |
| 消息认证码 | `javax.crypto.Mac` | `MacSpi` | `HmacSHA256` |
| 数字签名 | `Signature` | `SignatureSpi` | `SHA256withRSA`、`RSASSA-PSS`、`SHA256withECDSA` |
| 对称加解密 | `javax.crypto.Cipher` | `CipherSpi` | `AES/GCM/NoPadding`、`ChaCha20-Poly1305` |
| 密钥协商 | `javax.crypto.KeyAgreement` | — | `ECDH`、`XDH` |
| 密钥派生 | `javax.crypto.KDF`（25+） | `KDFSpi` | `HKDF-SHA256` |
| 密钥生成 | `KeyGenerator` / `KeyPairGenerator` | — | `AES`、`EC`、`RSA`、`Ed25519` |
| 密钥库 | `KeyStore` | `KeyStoreSpi` | `PKCS12`、`JKS`（兼容） |
| 安全随机数 | `SecureRandom` | `SecureRandomSpi` | 平台默认、`DRBG` |
| TLS | `SSLContext` | `SSLContextSpi` | `TLS`（默认启用 1.3 / 1.2） |

密码学**算法实现不要自己写**：JDK 内置 Provider 经过严格审查，性能与侧信道防护都优于手写；应用只需要把参数、模式和随机数用对。

## Digests, MACs and Signatures

### MessageDigest

```java
MessageDigest md = MessageDigest.getInstance("SHA-256");
byte[] digest = md.digest("hello".getBytes(StandardCharsets.UTF_8));
String hex = HexFormat.of().formatHex(digest);   // JDK 17+
```

- `MessageDigest` **不是线程安全的**：每线程/每次摘要新建实例，或调用 `clone()`；
- `digest(input)` 会重置内部状态；连续更新用 `update(...)` 再 `digest()`；
- 摘要不是加密，不能用来「解密」或存储口令；口令存储要用慢哈希（bcrypt / scrypt / Argon2，Java 侧可用 Spring Security 或 BouncyCastle 实现），JDK 自带的 `MessageDigest` 只适合完整性校验与签名前置；
- 十六进制输出用 `HexFormat`（JDK 17），不要手拼 `String.format("%02x")`。

### Mac

```java
Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(keyBytes, "HmacSHA256"));
byte[] tag = mac.doFinal(payload);
```

HMAC 的 `SecretKeySpec` 需要合法长度的密钥；校验签名/标签时使用**常量时间比较**（`MessageDigest.isEqual`），不要用 `Arrays.equals` 提前短路泄露比较位置。

### Signature and KeyPairGenerator

```java
KeyPairGenerator kpg = KeyPairGenerator.getInstance("EC");
kpg.initialize(new ECGenParameterSpec("secp256r1"));
KeyPair kp = kpg.generateKeyPair();

Signature sig = Signature.getInstance("SHA256withECDSA");
sig.initSign(kp.getPrivate());
sig.update(data);
byte[] signature = sig.sign();

sig.initVerify(kp.getPublic());
sig.update(data);
boolean ok = sig.verify(signature);
```

要点：

- **RSA 签名**优先 `RSASSA-PSS`（带 `PSSParameterSpec` 的盐长与哈希），PKCS#1 v1.5 的 `SHA256withRSA` 仍广泛兼容但新设计优先 PSS；
- **密钥长度**：RSA ≥ 2048（长期系统 3072），EC 优先 P-256 及以上；`java.security` 的 `jdk.certpath.disabledAlgorithms` 已默认禁用 RSA < 1024、MD5 等弱算法；
- **解析外部公钥/证书**：`KeyFactory.getInstance("RSA").generatePublic(new X509EncodedKeySpec(der))` 或 `PKCS8EncodedKeySpec` 解析私钥；证书用 `CertificateFactory.getInstance("X.509").generateCertificate(...)`；PEM 文本转 DER 在 JDK 25 可用预览 API（见下文）；
- `Signature` 实例同样不是线程安全的。

## Symmetric Encryption and Key Derivation

### Cipher and AEAD

`Cipher.getInstance` 的变换字符串决定算法/模式/填充；**不要省略模式和填充**，否则 `Cipher.getInstance("AES")` 会落到 `AES/ECB/PKCS5Padding`——ECB 模式不安全，会泄露明文结构：

```java
byte[] key = new byte[32];
byte[] iv = new byte[12];
SecureRandom rng = new SecureRandom();
rng.nextBytes(key);
rng.nextBytes(iv);

Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
cipher.init(Cipher.ENCRYPT_MODE, new SecretKeySpec(key, "AES"), new GCMParameterSpec(128, iv));
byte[] ciphertext = cipher.doFinal(plaintext);
```

- **GCM 的 nonce 绝不能复用**：同一密钥下重复 IV 会泄露认证密钥并破坏完整性；随机生成 12 字节 IV 存于密文前缀，或按消息计数器严格递增；
- **认证标签长度** `GCMParameterSpec(tagBits, iv)` 用 128 位；解密失败抛 `AEADBadTagException`（`BadPaddingException` 子类），不要把它当成可忽略的普通异常；
- 需要附带认证的明文（HTTP header、业务元数据）用 `cipher.updateAAD(aad)`；
- 流式大文件用 `CipherInputStream` / `CipherOutputStream`，但要确认 provider 对 AEAD 的流式支持（GCM 的标签在末尾，必须读完整流才校验）；
- 密钥生成用 `KeyGenerator.getInstance("AES").init(256)`（需 JCE 无限强度策略，JDK 9 起默认已启用）。

### KeyAgreement and KDF

- **密钥协商**：`KeyAgreement.getInstance("ECDH")` 或 `"XDH"`，`init` 私钥、`doPhase` 对方公钥、`generateSecret()` 得到共享密钥，再经 KDF 派生会话密钥；
- **KDF API（JDK 25，JEP 510）**：`javax.crypto.KDF` 提供标准化的密钥派生接口，内置 `HKDF-SHA256` 等算法：

```java
KDF kdfHkdf = KDF.getInstance("HKDF-SHA256");
AlgorithmParameterSpec spec = HKDFParameterSpec.ofExtract()
        .addIKM(ikm)
        .addSalt(salt).thenExpand(info, 32);
SecretKey sKey = kdfHkdf.deriveKey("AES", spec);
```

`KDF` 不是线程安全的；Provider 选择延迟到 `deriveKey` / `deriveData` 调用时（为了能按传入密钥材料选 Provider），这和 `Cipher` 的立即选 Provider 不同。

### PEM Encoding (Preview in JDK 25)

JDK 25 引入 PEM 编解码 API（JEP 470，**预览**，需要 `--enable-preview`）：`java.security.PEMEncoder` / `PEMDecoder` 处理公钥、私钥、`KeyPair`、`X509Certificate`、`X509CRL` 与 `PEMRecord`：

```java
String pem = PEMEncoder.of().encodeToString(keyPair);
X509Certificate cert = PEMDecoder.of().decode(pemText, X509Certificate.class);
```

生产代码若未启用 `--enable-preview`，继续用 `Base64.getMimeDecoder()` 手工剥离 BEGIN/END 头，或依赖 BouncyCastle 的 PEM 工具；不要把预览 API 写进普通发布路径。

## KeyStore, Certificates and keytool

### KeyStore

`KeyStore` 管理密钥条目（`PrivateKey` + 证书链）与受信证书。JDK 9 起默认类型为 **PKCS12**：

```properties
keystore.type=pkcs12
```

```java
KeyStore ks = KeyStore.getInstance("PKCS12");
try (InputStream in = Files.newInputStream(Path.of("app.p12"))) {
    ks.load(in, password.toCharArray());
}
Key key = ks.getKey("app", password.toCharArray());
Certificate cert = ks.getCertificate("app");
```

- 密码用 `char[]` 而不是 `String`，用完 `Arrays.fill(password, '\0')`（`String` 不可变，口令会滞留在堆里）；
- `KeyStore.getDefaultType()` 返回 `pkcs12`；加载 JKS 文件时，JDK 25 的 `keystore.type.compat=true` 允许 PKCS12 类型读取 JKS（兼容模式），但新库统一建 PKCS12；
- 默认信任库是 `$JAVA_HOME/lib/security/cacerts`（PKCS12 格式，初始口令 `changeit`，部署前应修改）；`TrustManagerFactory.init((KeyStore) null)` 用默认信任库；
- `KeyStore` 本身不是线程安全的，按线程/调用创建或在初始化后只读使用。

### keytool Quick Reference

```shell
keytool -genkeypair -alias app -keyalg RSA -keysize 3072 -sigalg SHA256withRSA \
        -validity 365 -keystore app.p12 -storetype PKCS12
keytool -list -v -keystore app.p12
keytool -exportcert -alias app -keystore app.p12 -rfc -file app.pem
keytool -importcert -alias ca -file ca.pem -keystore trust.p12
keytool -printcert -file app.pem
```

- `-list -v` 看 SHA-256 指纹与有效期，**不要**用 MD5 指纹做信任决策；
- `-importcert` 导入信任证书时先核对指纹；
- JAR 签名用 `jarsigner`；JDK 25 默认禁用 `jdk.jar.disabledAlgorithms` 中的 MD2 / MD5 / RSA < 1024 签名，旧 JAR 验签失败时不要放宽全局策略，先重签；
- 证书到期与轮换放进运维流程：`SSLHandshakeException: PKIX path building failed` 常是信任库没更新或中间证书链缺失。

## TLS and SSLContext

### Building an SSLContext

```java
KeyStore ks = KeyStore.getInstance("PKCS12");
try (InputStream in = Files.newInputStream(Path.of("server.p12"))) {
    ks.load(in, password);
}
KeyManagerFactory kmf = KeyManagerFactory.getInstance("SunX509");
kmf.init(ks, password);
TrustManagerFactory tmf = TrustManagerFactory.getInstance("PKIX");
tmf.init((KeyStore) null);

SSLContext ctx = SSLContext.getInstance("TLS");
ctx.init(kmf.getKeyManagers(), tmf.getTrustManagers(), null);
```

`SSLContext.getInstance("TLS")` 返回可用的 TLS 协议上下文；JDK 25 的默认协议版本仍是 TLS 1.3 / TLS 1.2（TLSv1 / TLSv1.1 在 `jdk.tls.disabledAlgorithms` 中默认禁用）。实现层（`sun.security.ssl` 的 `SSLContextImpl`、`TransportContext`、握手状态机与记录层）见 [TLS](/docs/CS/Java/JDK/Basic/TLS.md)：

```properties
jdk.tls.disabledAlgorithms=SSLv3, TLSv1, TLSv1.1, DTLSv1.0, RC4, DES, \
    MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL, \
    ECDH, TLS_RSA_*, rsa_pkcs1_sha1 usage HandshakeSignature, \
    ecdsa_sha1 usage HandshakeSignature, dsa_sha1 usage HandshakeSignature
```

这条默认值解释了升级/联调时的常见故障：老服务端只开 TLSv1/1.1 或 `TLS_RSA_*` 套件，JDK 25 客户端默认直接握手失败；正确做法是升级对端或用跳板代理，而不是在客户端全局删掉禁用列表。

### Hostname Verification and Socket Usage

- **`HttpsURLConnection`** 与 **`java.net.http.HttpClient`** 默认校验主机名与证书链；不要为了「联调方便」关闭校验（`HttpClient` 的关闭开关是系统属性 `jdk.internal.httpclient.disableHostnameVerification`，只应用于临时排查）；生产可替换受控的 `SSLContext` + 自定义 `TrustManager` 做私有 CA 信任，但不要实现成「信任所有证书」；
- **裸 `SSLSocket`** 默认**不做** HTTPS 主机名校验，必须显式设置端点识别：
  ```java
  SSLParameters params = ctx.getDefaultSSLParameters();
  params.setEndpointIdentificationAlgorithm("HTTPS");
  socket.setSSLParameters(params);
  ```
- **`SSLEngine`** 用于 NIO / 异步框架（Netty 等）：需要自己管理 `wrap` / `unwrap`、握手阶段、`NEED_TASK` 与缓冲区大小，复杂度高于 `SSLSocket`；
- **协议与套件**：`SSLParameters.setProtocols(new String[]{"TLSv1.3"})`、`setCipherSuites(...)` 可按需收紧；系统属性 `jdk.tls.client.protocols` / `jdk.tls.server.protocols` 可覆盖默认协议列表；
- **mTLS**：`KeyManagerFactory` 用客户端证书库；服务端 `SSLParameters.setNeedClientAuth(true)` 或 `setWantClientAuth(true)`。

### TLS 1.3

JDK 11 起支持 TLS 1.3（JEP 332）。TLS 1.3 默认 1-RTT 握手、强制前向保密，在 TLS 1.3 中移除了 RSA 密钥传输、CBC 套件与压缩等旧能力；默认套件以 `TLS_AES_256_GCM_SHA384`、`TLS_AES_128_GCM_SHA256`、`TLS_CHACHA20_POLY1305_SHA256` 为主。JDK 25 继续支持 TLS 1.2（含 CBC 套件）以兼容存量；**JDK 25 不支持 0-RTT（`early_data`）**，TLS 1.3 会话恢复只走 `NewSessionTicket` + PSK 的 1-RTT resumption，实现细节、密钥调度与记录层见 [TLS](/docs/CS/Java/JDK/Basic/TLS.md)。

## SecurityManager Retirement and New Boundaries

### What Happened

| 版本 | 变化 |
| :-- | :-- |
| JDK 17 | [JEP 411](https://openjdk.org/jeps/411) 弃用 `SecurityManager`、`AccessController`、`Policy`、`Subject.doAs` 等；强封装（[JEP 403](https://openjdk.org/jeps/403)）默认开启 |
| JDK 24 | [JEP 486](https://openjdk.org/jeps/486) 永久禁用 SecurityManager：`System.setSecurityManager` 抛 `UnsupportedOperationException`，`AccessController.doPrivileged` 直接执行动作（没有权限检查） |
| JDK 25 | `AccessController` 仍存在但标记 `@Deprecated(forRemoval=true)`，仅用于源码兼容；没有替代品 |

JDK 25 的 `AccessController` javadoc 写得很直白：「`AccessController` was used with the Security Manager for access control operations and decisions. This feature no longer exists.」`System.setSecurityManager` 的实现也只剩：

```java
public static void setSecurityManager(SecurityManager sm) {
    throw new UnsupportedOperationException(
        "Setting a security manager is not supported");
}
```

所以任何预期「靠 `-Djava.security.manager` 限制第三方库读文件/连网络/反射」的方案在 JDK 25 上都不成立，容器化部署里「进程级权限」要交给操作系统用户、seccomp、cgroup、命名空间或独立服务进程。

### Replacement Controls

1. **模块强封装**：把内部 API 依赖收敛到最小，用 `jdeps --jdk-internals` 找耦合，必要时逐包 `--add-opens` / `--add-exports`（见 [module](/docs/CS/Java/JDK/Basic/module.md)）；
2. **反序列化过滤**：用 `ObjectInputFilter` 或在 `java.security` 中配置 `jdk.serialFilter` / `jdk.serialFilterFactory`（JEP 415 上下文工厂），限制类白名单、深度、引用数与字节数（见 [serialize](/docs/CS/Java/JDK/Basic/serialize.md)）；
3. **JNDI**：不要把用户输入拼进 `lookup`；JDK 25 中 `com.sun.jndi.ldap.object.trustSerialData` 默认 `false`（禁止从 LDAP 对象反序列化数据），但不阻止远程查找本身，白名单校验仍需应用做（见 [JNDI](/docs/CS/Java/JDK/Basic/JNDI.md)）；
4. **Native 访问**：JDK 24 起 JNI 调用会产生受限告警（[JEP 472](https://openjdk.org/jeps/472)），用 `--enable-native-access` 逐模块显式放行；FFM API 的受限方法同样受该开关约束；
5. **JAR 签名与验签**：对外部 JAR 校验签名与证书链；`jdk.jar.disabledAlgorithms` 默认拒绝弱算法签名；
6. **XML / 解析器**：开启 XXE 防护（禁用 DOCTYPE、外部实体），XSLT 禁用外部访问：`DocumentBuilderFactory` 打开 `FEATURE_SECURE_PROCESSING` 与 `disallow-doctype-decl`，`XMLInputFactory` 关闭外部 DTD 与外部实体；
7. **日志与输入**：拒绝把未校验输入直接当 JNDI / 表达式 / 反序列化字节流；网络入口做协议与长度限制。

## Version Baseline

| 版本 | 安全相关变化 |
| :-- | :-- |
| JDK 8 | JCA/JCE/JSSE 完整实现；TLS 1.2 支持；SecurityManager 仍可用 |
| JDK 9 | 默认密钥库类型改为 PKCS12（JEP 229）；`java.security` 等安全配置从 `lib/security/` 移到 `conf/security/` |
| JDK 11 | TLS 1.3（JEP 332）；`java.net.http.HttpClient` 默认 HTTPS 主机名校验 |
| JDK 17 | 强封装 JDK 内部 API（JEP 403）；弃用 SecurityManager（JEP 411）；新增 `HexFormat` 便利十六进制输出 |
| JDK 24 | 永久禁用 SecurityManager（JEP 486）；JNI 使用受限告警（JEP 472） |
| JDK 25 | KDF API（JEP 510）与 PEM API 预览（JEP 470）；TLS 默认仅启用 TLS 1.3 / 1.2 |

`jdk.tls.disabledAlgorithms`、`jdk.certpath.disabledAlgorithms`、`jdk.jar.disabledAlgorithms` 会随 JDK 安全更新变化，升级时用 `java.security` 的当前内容核对，不要沿用旧博客里的禁用列表。

## Common Pitfalls

- **`Cipher.getInstance("AES")` 得到 ECB**：始终写完整变换（`AES/GCM/NoPadding`），密钥与 IV 长度按算法要求生成；
- **GCM 复用 IV**：同一密钥下重复 nonce 直接破坏保密性与完整性；随机 IV 要随密文一起存并防重放；
- **自签 / 信任所有证书的 `TrustManager`**：等于关闭 TLS 认证；私有 CA 用显式 TrustStore，而不是 `checkServerTrusted` 空实现；
- **裸 `SSLSocket` 漏主机名校验**：必须 `setEndpointIdentificationAlgorithm("HTTPS")`，`HttpsURLConnection` / `HttpClient` 才默认校验；
- **把 `String` 当口令容器**：密码、密钥口令用 `char[]` 并及时清零；日志里打印 `PrivateKey` / `KeyStore` 密码是常见泄露源；
- **依赖 `SecurityManager` 做隔离**：JDK 24 起直接失效；容器权限用 OS 与编排层控制；
- **开 `--enable-preview` 上生产用 PEM API**：预览 API 在 JDK 25 可编译运行，但未定型且可能在下个版本改名；用 BouncyCastle 或手写 PEM 剥离更稳；
- **忽略 `jdk.tls.disabledAlgorithms` 的变化**：升级 JDK 后旧协议/套件被默认禁用导致握手失败，应升级对端而不是放宽默认策略；
- **反序列化不设限**：`ObjectInputStream.readObject()` 对不可信数据必须配合 `ObjectInputFilter` 或全局 `jdk.serialFilter`；枚举/record 也不能豁免输入校验。

## Links

- [JDK basics](/docs/CS/Java/JDK/Basic/Basic.md)
- [serialize](/docs/CS/Java/JDK/Basic/serialize.md) — 反序列化过滤与 `jdk.serialFilterFactory`
- [module](/docs/CS/Java/JDK/Basic/module.md) — 强封装与 `--add-opens`
- [JNDI](/docs/CS/Java/JDK/Basic/JNDI.md) — 目录注入与远程代码库
- [Upgrade](/docs/CS/Java/JDK/Upgrade.md) — 安全相关默认行为迁移
- [New](/docs/CS/Java/JDK/New.md) — JEP 411 / 486 / 470 / 510 的编年史

## References

1. [Java Security Guide](https://docs.oracle.com/en/java/javase/25/security/index.html) — JCA / JCE / JSSE 官方指南
2. [Java SE 25 Security API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/security/package-summary.html)
3. [JEP 411: Deprecate the Security Manager for Removal](https://openjdk.org/jeps/411)
4. [JEP 486: Permanently Disable the Security Manager](https://openjdk.org/jeps/486)
5. [JEP 332: Transport Layer Security (TLS) 1.3](https://openjdk.org/jeps/332)
6. [JEP 470: PEM Encodings of Cryptographic Objects (Preview)](https://openjdk.org/jeps/470)
7. [JEP 510: Key Derivation Function API](https://openjdk.org/jeps/510)
8. [Java SE 25 API: javax.net.ssl.SSLContext](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/javax/net/ssl/SSLContext.html)
9. [OWASP: Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
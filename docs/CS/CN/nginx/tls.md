## Introduction

TLS 在 nginx 里不是「一个模块」，而是**一条连接可能处在的三个位置**。同一批指令名放在三个位置上，行为并不一样——30 多条 `ssl_*` 指令就散落在 `http` / `server` / `stream` 三个上下文里，这是本页后面所有细节的前提。

| 位置 | 谁在做加解密 | 用到的模块 / 指令 | 典型场景 |
| :-- | :-- | :-- | :-- |
| 对客户端**终结**（七层） | nginx 解密，后端看到明文 | `ngx_http_ssl_module`：`ssl_certificate`、`ssl_protocols` | 站点 HTTPS、API 网关入口 |
| 对上游**发起**（七层） | nginx 加密，是客户端 | `proxy_ssl_*` | `proxy_pass https://…` 回到源站 |
| 四层**透传或终止**（stream） | 只读 ClientHello 或整段终止 | `ngx_stream_ssl_module`、`ssl_preread` | MySQL/Redis 的 TLS、按 SNI 分流 |

先把最小可用配置跑起来（对外终结）：

```nginx
server {
    listen 443 ssl;
    http2  on;                             # 1.25.1 起是独立指令，旧写法为 listen 443 ssl http2
    server_name example.com;

    ssl_certificate     /etc/nginx/ssl/example.pem;   # 证书链
    ssl_certificate_key /etc/nginx/ssl/example.key;

    ssl_protocols       TLSv1.2 TLSv1.3;   # 已是默认值，显式写是为了不被上层覆盖
    ssl_session_cache   shared:SSL:10m;    # 作用见「Session Reuse」，不是给 TLS 1.3 存会话
    ssl_session_timeout 1h;                # 默认 5m

    location / {
        proxy_pass http://backend;
    }
}
```

阅读路线：**一次握手怎么发生的 → 第二个连接为什么便宜（会话复用）→ 双方各自怎么证明身份（证书）→ nginx 作为客户端怎么加密回源 → 换到四层有何不同 → 已知的坑**。默认值集中在 §Default Values，踩坑清单在 §Security Pitfalls。

事实基于 **nginx 1.31.11** 源码（`src/event/ngx_event_openssl.c`、`src/event/ngx_event_openssl_cache.c`、`src/http/modules/ngx_http_ssl_module.c`、`src/stream/ngx_stream_ssl_module.c`）。

## Handshake: Where Non-blocking Comes From

一次完整握手要在两端之间来回好几趟，**每趟都得等对方的数据到**。如果 worker 就这么等，它手上的其它几万条连接全部停摆。nginx 的解法是：把「等」也注册成事件，握手期间该 worker 照常服务别人。

http 侧的入口是 `ngx_http_request.c:675` 的 `ngx_http_ssl_handshake()`（注意它在 request.c，不在 ssl 模块里），三步：

1. `recv(fd, buf, 1, MSG_PEEK)` 只窥探**首字节**，不解包：`0x16`（TLS 握手记录）或 `0x80`（SSLv2）判为 TLS，否则这条连接按明文 HTTP 处理——同一个端口混跑明文与 TLS 就靠这一步分流。
2. `ngx_ssl_create_connection()` 给连接挂上 SSL 结构。
3. `ngx_ssl_handshake(c)` 驱动 `SSL_do_handshake()`。

非阻塞落在 `ngx_ssl_handshake()`（`ngx_event_openssl.c:2201`）的两个返回值上：

- 返回 `1`：把 `c->recv/send` 换成 SSL 版本、置 `c->ssl->handshaked = 1`；此后这条连接的读写自动加解密，业务代码无感。
- 返回 `SSL_ERROR_WANT_READ/WRITE`：把 `c->read/write->handler` 换成 `ngx_ssl_handshake_handler`，函数返回 `NGX_AGAIN`——**没有 while 循环死等**，靠 epoll 下次事件重入同一个状态机。

握手未完成时挂的超时是 `client_header_timeout`：**http 侧没有独立的握手超时**（`ssl_handshake_timeout` 只存在于 stream，见 §stream Context），这是"握手慢"和"请求头慢"在日志里长得很像的原因。

### Two Decisions Inside the Handshake: SNI and ALPN

握手除了协商密钥，还要当场做两个决定：**给这个域名看哪张证书**，以及**这条连接接下来讲 h2 还是 http/1.1**。

**SNI 选证书**：`ngx_http_ssl_servername()`（`ngx_http_request.c:886`）挂在 client_hello 回调上：

1. 取 ClientHello 里的 server name，走 `ngx_http_find_virtual_server()` 找 `server{}`；
2. 命中就 **`SSL_set_SSL_CTX()` 热切换证书上下文**，同时同步 verify/verify_depth 设置，并强制加 `SSL_OP_NO_RENEGOTIATION`；
3. 未命中**不报错**，落到 default server；只有该 server 显式配了 `ssl_reject_handshake` 才发 `SSL_AD_UNRECOGNIZED_NAME` 致命告警断开。

`ssl_certificate` 允许写多条（`set_str_array_slot`），所以 **ECDSA + RSA 双证书**天生支持，由 OpenSSL 按客户端能力挑。1.15.9 起证书路径可以带变量（在 cert callback 里逐个求值再加载）。

**ALPN**：`ngx_http_ssl_alpn_select()` 在 `http2 on` 时选 `h2`，否则 `http/1.1`；QUIC 监听选 `h3`。握手完成后用 `SSL_get0_alpn_selected()` 判定是否转入 HTTP/2——**h2 不是由端口决定的，是由 ALPN 谈出来的**。

## Default Values

到这里各机制已经露过面，再把默认值一次列全（均从 `ngx_command_t` 的默认值代码处核实）。先记住三条最反直觉的：`ssl_session_cache` 默认是 **`none` 而不是 `off`**；`ssl_session_tickets` 默认**开着**；TLS 1.3 的会话**根本不进 `shared:`**。

| 指令 | 默认值 | 备注 |
| :-- | :-- | :-- |
| `ssl_protocols` | **TLSv1.2 TLSv1.3** | TLSv1/1.1 **没有被移除**，仍可显式开启，只是默认关 |
| `ssl_ciphers` | `HIGH:!aNULL:!MD5` | |
| `ssl_prefer_server_ciphers` | **off** | |
| `ssl_session_cache` | **none** | 不是 `off`：`none` 声明支持复用但不真存（兼容老 Outlook Express），`off` 才是彻底禁用 |
| `ssl_session_tickets` | **on** | |
| `ssl_session_timeout` | 5m | |
| `ssl_buffer_size` | 16k | 影响流式响应的 TTFB |
| `ssl_verify_client` | off | 可选 off/on/optional/optional_no_ca |
| `ssl_verify_depth` | 1 | |
| `ssl_ecdh_curve` | auto | |
| `ssl_early_data` | **off** | 0-RTT 默认不开 |
| `ssl_stapling` / `ssl_stapling_verify` | off / off | |
| `ssl_ocsp` | off（off/on/leaf） | http 侧 1.19.0 引入，**不是** 1.27+；stream 侧 1.27.2 |
| `ssl_certificate_compression` | off | 1.29.1 引入 |
| `ssl_reject_handshake` | off | 1.19.4 引入 |
| `ssl_conf_command` | 无 | 1.19.4 引入，透传 OpenSSL 配置 |

`ssl_ecdh_curve` 在 OpenSSL 3.5+ 上支持 **tuple 语法**，可以写混合组：`ssl_ecdh_curve "X25519MLKEM768 / X25519:prime256v1";` —— 这就是后量子（ML-KEM）与经典曲线的混合密钥交换。想让某条曲线单独触发 TLS 1.3 的 HelloRetryRequest，必须把它单独放一个 tuple。

源码里**不存在**的指令（常见于网上教程，别写）：

- `ssl_send_timeout` —— 全树无此指令
- http 侧没有 `ssl_handshake_timeout` —— 它**只在 stream 模块**（默认 60s）；http 侧握手超时复用 `client_header_timeout`
- `ssl_engine` 只能写在 **main 块**（属于 `ngx_openssl_module`），不能进 server

## Session Reuse: Why the Second Connection Is Cheap

完整握手要现场做密钥交换（非对称运算），还要来回两趟。同一客户端几十毫秒后又来一条连接，如果每次都重来一遍，延迟和 CPU 都是白花的。**会话复用把「协商出来的密钥材料」存下来，下次直接认领**——这就是 `ssl_session_cache` 和 `ssl_session_tickets` 存在的理由。

复用有两条完全不同的路径，理解它们的分工，才不会配了个大 zone 却毫无效果。

### Path 1: Session Cache by Session ID

`ssl_session_cache shared:SSL:10m;` 在共享内存里维护两件东西：按 session id 的 CRC32 索引的**红黑树**，和一条 expire 队列（`ngx_ssl_session_cache_t`，`ngx_event_openssl.h:185`）。插入、查找、过期清理全在 `ngx_shmtx_lock` 里——**没有任何 volatile**，可见性靠锁（`volatile` 只用于时间缓存）。

关键行为在 `ngx_ssl_new_session()`（`ngx_event_openssl.c:4530`）：

```c
#if (NGX_SSL_TLSv1_3 ...定义省略)
    if (SSL_version(ssl_conn) == TLS1_3_VERSION
        && SSL_session_reused(ssl_conn) == 0)
    {
        return 0;    /* TLS 1.3 且 tickets 开启：不进共享缓存 */
    }
#endif
```

**TLS 1.3 的会话不进 `ssl_session_cache shared:`**——1.3 规范推荐 ticket 方式，nginx 直接跳过。所以在纯 TLS 1.3 站上，把 `shared:` zone 调大是空转。

### Path 2: Session Tickets

`ssl_session_tickets` 默认 on。ticket 是把会话状态**加密后交给客户端自己保管**，下次连接带回来即可——服务端不需要存。key 的管理是陷阱重灾区：

- 加密**只用 `key[0]`**；解密遍历全部 3 个 key 尝试
- 非 `key[0]` 解密成功时返回 2，让 OpenSSL **重新签发**——这就是平滑轮换机制
- 自动轮换（`ngx_ssl_rotate_ticket_keys()`）**仅当用了共享 session cache**（1.23.2 起）
- **跨进程**：配了 `shared:` 后 key 存在共享内存，各 worker 一致；**跨重启不行**——key 是启动时 `RAND_bytes` 生成的，重启后已发的 ticket 全部失效，客户端被迫完整握手
- 要跨重启保持一致，必须显式配 `ssl_session_ticket_key` 文件（48 字节 = AES-128，80 字节 = AES-256）

> [!WARNING]
> 「配了 `ssl_session_cache shared:` 就万事大吉」是错的：TLS 1.3 靠 ticket，ticket 靠 key 存活；不配 `ssl_session_ticket_key` 文件，每次 reload/重启都会制造一波全量重握手。
>
> 反过来说，在 TLS 1.3 站上配 `shared:` 的真正价值**不是存会话，而是让各 worker 共用一份 ticket key 并支持自动轮换**——这是它最容易被误解的地方。

一句话分工：**TLS 1.2 两条路都能走，TLS 1.3 只剩 ticket**；`shared:` zone 对 1.3 的作用是"管 key"，不是"存 session"。

### 0-RTT and Early Data

`ssl_early_data on`（默认 off）开启 TLS 1.3 的 0-RTT：客户端在第一个包里就带上请求，省掉一整个往返。**代价是重放风险真实存在**——0-RTT 数据没有防重放保证，攻击者截获后可以原样再发一次。

常见做法：只对幂等读接口开；或用 `proxy_set_header X-Early-Data $ssl_early_data;` 把标志传给后端，让业务自己拒绝非幂等请求。CVE 层面另有 CPU 消耗问题（见 §Security Pitfalls 的 CVE-2026-132779）。

## Certificates: Who Proves What to Whom

证书这一块最容易绕晕，因为它其实有**两个相反的方向**：

| 方向 | 谁出示证书 | 谁校验 | nginx 侧指令 |
| :-- | :-- | :-- | :-- |
| 服务端身份 | nginx（或上游） | 客户端 / 浏览器 | `ssl_certificate` + `ssl_stapling` |
| 客户端身份（mTLS） | 客户端 | nginx | `ssl_verify_client` + `ssl_client_certificate` |

### Server Certificate: SNI, Stapling

选哪张证书已经在 §Two Decisions Inside the Handshake 讲过（SNI 热切换 + 多证书 + 变量路径）。这里补"证书有效性怎么向客户端交代"：

证书路径带变量时会走 `ngx_ssl_cache`——`src/event/ngx_event_openssl_cache.c` 里按**求值后的路径**为 key 缓存已解析的证书、私钥与 CRL（`ngx_ssl_cache_cert_create/pkey_create/crl_create`），避免每次握手都读盘解析。官方文档说"变量会让每次握手都加载证书、影响性能"，说的就是缓存未命中时的代价。

`ssl_stapling on` 让 nginx 主动去 CA 拉 OCSP 响应并缓存在内存里，握手时**装订**（staple）进证书链，客户端就不必自己再连一次 CA——既省了客户端的请求，也避免 CA 不可达时的误判。

- 默认从证书里的 OCSP URL 拉取；`ssl_stapling_responder` 可覆盖，`ssl_stapling_file` 指定本地缓存文件（reload 不丢）
- `ssl_stapling_verify on` 校验 OCSP 响应签名（需要 `ssl_trusted_certificate` 提供 issuer 链）
- 两者默认都是 off——**不配就等于放弃这条优化，客户端会自己去查**

### Client Certificate: mTLS

要求客户端出示证书，核心是三个开关配合：

- `ssl_verify_client on|optional|optional_no_ca` + `ssl_client_certificate`（CA 信任链）+ `ssl_verify_depth`（默认 1）
- 拿到的身份怎么用：`$ssl_client_s_dn`、`$ssl_client_issuer_dn`、`$ssl_client_serial`、`$ssl_client_verify`（`SUCCESS:...` 或 `FAILED:...`）、`$ssl_client_cert`（PEM，带 tab 缩进）
- 吊销怎么查：`ssl_crl` 查 CRL；`ssl_ocsp on|leaf` 拿客户端证书去 OCSP 查询
- 不想理未知 SNI：`ssl_reject_handshake on` 直接拒绝握手（常配在 default server 上）

**最容易搞反的一对**：`ssl_stapling` 是**我**朝客户端证明自己的证书没被吊销；`ssl_ocsp` 是**我**去查**你**的证书有没有被吊销。名字像，方向相反。

### Encrypted ClientHello (ECH)

SNI 是明文的：中间人解不开内容，也能看到你在访问哪个域名。ECH 把**真正的 SNI 与部分握手参数**用服务端公钥加密，外层只暴露一个公共名字。

```nginx
ssl_ech_file /etc/nginx/ssl/ech.pem;   # PEM 格式的 ECHConfig，1.29.4 起
```

三条边界，缺一条就等于没开：

- **需要 OpenSSL 4.0+**，低版本上该指令不生效
- 只按 **shared 模式**工作：ECHConfig 是离线生成后放进配置的，nginx 不负责生成或轮换
- 可观测性靠 `$ssl_ech_status`（`SUCCESS` / `FAILED` / `BACKEND` / `GREASE` / `NOT_TRIED`）和 `$ssl_ech_outer_server_name`，两者同样要求 OpenSSL 4.0+

定位要说清：ECH 是**抗探测/抗审查**能力，不是加密强度升级。客户端不支持、或 ECHConfig 与服务端不匹配时会直接回落成明文 SNI，所以"配了 ECH"≠"SNI 一定不泄露"，判断依据只有 `$ssl_ech_status`。

## nginx as TLS Client: proxy_ssl_*

回到源站用 HTTPS 时，nginx 从服务端变成了客户端，指令换了一整套 `proxy_ssl_*`。这里默认值比对外终结那边**更危险**，因为默认几乎什么都不校验：

| 指令 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `proxy_ssl_session_reuse` | **on** | 但作用域见下方说明 |
| `proxy_ssl_protocols` | TLSv1.2 TLSv1.3 | |
| `proxy_ssl_ciphers` | **`DEFAULT`** | 与 `ssl_ciphers`（`HIGH:!aNULL:!MD5`）**不同** |
| `proxy_ssl_server_name` | **off** | 默认不发 SNI，需要时手动开 |
| `proxy_ssl_verify` | **off** | **默认不校验上游证书**，公网回源建议开 |
| `proxy_ssl_verify_depth` | 1 | |
| `proxy_ssl_name` | upstream 的 Host | SNI 与证书校验的名字 |
| `proxy_ssl_certificate` | 无 | 客户端证书（mTLS 回源），1.21.0 起支持变量 |

上游会话复用的**作用域**决定了它管不管用：`proxy_ssl_session_reuse on` 时 session 存在 **peer 结构体**里——

- 无 `zone`：`peer->ssl_session` 是 worker 内的指针，**每 worker 一份，不跨进程**
- 有 `zone`：`i2d_SSL_SESSION()` 序列化后进共享内存 slab，**跨 worker 共享**

所以「多 worker 都想复用上游会话」必须给 upstream 配 `zone`。session 大小上限 8192 字节（`NGX_SSL_MAX_SESSION_SIZE`），超限直接不存。

## stream Context: Same TLS, Different Rules

最后换到四层。TLS 在这里的能力边界和 http 侧不同，**不能照抄**：

| 能力 | http | stream |
| :-- | :-- | :-- |
| TLS 终止（`ngx_stream_ssl_module`） | ✅ | ✅ 需 `--with-stream_ssl_module` |
| 不解密分流（`ssl_preread`） | ❌ | ✅，见 [stream](/docs/CS/CN/nginx/stream.md) |
| `ssl_handshake_timeout` | ❌ | ✅ 默认 60s |
| `ssl_alpn`（强制协商 ALPN） | ❌ | ✅ 1.21.4 起 |
| `ssl_buffer_size` / `ssl_early_data` | ✅ | ❌ |
| 其余指令 | — | 基本一致（stapling/ocsp 1.27.2 起进入 stream） |

## Security Pitfalls

TLS 侧的 CVE 几乎都落在两处：**会话复用（ticket/cache）** 和 **连接状态切换**。按修复版本倒序，除表内另注外处置都是升级到 1.31.11 / 1.30.9：

| 修复版本 | CVE | 影响 |
| :-- | :-- | :-- |
| 1.31.11 | CVE-2026-141128 | TLS 1.3 连接切到 keepalive 状态时若仍有挂起写操作，worker 段错误 |
| 1.31.10 | CVE-2026-132779 | 开启 `ssl_early_data` 后客户端可打出 CPU 过度消耗；未升级前先关 0-RTT |
| 1.31.9 | CVE-2026-120967 | stream 模块中能同步完成握手的攻击者，可让客户端证书按**默认 server** 的配置校验而非 SNI 命中的虚拟主机——`ssl_verify_client` 被绕过 |
| 1.31.9 | CVE-2026-118899 | 通过 SSL 读取请求体时 worker 可能陷入死循环 |
| 1.31.7 | CVE-2026-97629 | ticket key 轮换时**其中一个 key 未初始化**，可伪造会话（轮换逻辑见 §Path 2: Session Tickets） |
| 1.31.6 | CVE-2026-90439 | HTTP/3 + OpenSSL ≤ 3.5.0 时 worker 堆溢出；也可 OpenSSL > 3.5.0 或关 HTTP/3 规避 |
| 1.31.0 | CVE-2026-40701 | `ssl_ocsp` 开启时 DNS 响应处理 use-after-free |

配置层的坑与 CVE 无关，但同样常见：

1. **ticket key 不持久化**：每次重启全量作废，见 §Path 2。
2. **`proxy_ssl_verify` 默认 off**：出公网的上游不校验证书等于明文传输信任模型。
3. **`ssl_prefer_server_ciphers` 默认 off**：由客户端选套件。TLS 1.3 下这条指令无意义（1.3 套件协商方式不同）。
4. **TLSv1/1.1 未移除**：显式写 `ssl_protocols TLSv1;` 仍然生效，安全基线要自己写死 `TLSv1.2 TLSv1.3`。

## Links

- [nginx](/docs/CS/CN/nginx/nginx.md) — TLS/HTTP2/HTTP3 概览
- [stream](/docs/CS/CN/nginx/stream.md) — 不解密的 SNI 分流
- [Upstream](/docs/CS/CN/nginx/upstream.md) — 回源连接管理
- [Log](/docs/CS/CN/nginx/log.md) — `$ssl_*` 变量进日志
- [HTTP/3](/docs/CS/CN/nginx/http3.md)
- [gRPC](/docs/CS/CN/nginx/grpc.md) — `grpc_ssl_*` 回源 TLS

## References

- <https://nginx.org/en/docs/http/ngx_http_ssl_module.html>
- <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html>
- <https://wiki.openssl.org/index.php/TLS1.3>

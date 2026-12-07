## Introduction

TLS 在 BIG-IP 上有两个独立的位置：**终结**（decryption，在 BIG-IP 上解密）与 **透传**（pass-through，BIG-IP 不解密）。选哪个位置决定了后面所有配置的形态，也是 ASM 能否看见内容、WAF 是否生效的前提。nginx 只有一种形态（终结），BIG-IP 的这层自由度是它做企业级接入的核心能力。

## Two Positions

```
客户端 ──TLS──> [BIG-IP] ──明文──> 后端
                    ↑
              客户端侧 SSL profile（终结）

客户端 ──TLS──> [BIG-IP] ──TLS──> 后端
                    ↑
              只做转发，不解密（FastL4 / TCP profile + SSL profile 不终结）
```

**客户端侧（client-side）SSL profile**：BIG-IP 解密客户端流量，终止 TLS。
**服务器侧（server-side）SSL profile**：BIG-IP 与后端之间重新加密。

三层部署（客户端 TLS → BIG-IP → 后端 TLS）需要**同时**配客户端侧与服务器侧两个 SSL profile。

## SSL Profile

SSL profile 的核心配置：

| 配置项 | 说明 |
| :-- | :-- |
| `cert` / `key` | 证书与私钥（key 以 keychain 形式管理） |
| `chain` | 中间证书链 |
| `ca-cert` | 用于校验客户端证书的 CA |
| `crl` | 证书吊销列表 |
| `ciphers` / `ciphersuites` | 加密套件（1.x 用 `ciphers`，1.3 用 `ciphersuites`） |
| `secure-rename` | 重命名 `SSLProtocol` 等敏感头，防信息泄露 |
| `no-tlsv1` / `no-tlsv1.1` / `no-tlsv1.2` | 逐版本禁用 |
| `server-alpn` | ALPN 协商（`h2` / `http/1.1`） |
| `client-alpn` | |

### TLS Version Enforcement

BIG-IP 的 TLS 版本控制是**逐版本开关式**的（`no-tlsv1` 这类），不是 nginx 那种「允许列表」（`ssl_protocols TLSv1.2 TLSv1.3`）。这是迁移时的一个语法断层：

```shell
# BIG-IP：逐个禁用
tmsh modify ltm profile ssl profile_client_ssl \
    no-tlsv1 no-tlsv1.1
```

> [!NOTE]
> **BIG-IP 17.0.0 新增了 AES-CCM / AES-CCM8 支持，以及 SSL Forward Proxy 的 ECDH-RSA**。这类变更属于「老版本不支持」的能力清单，排障时先确认版本。

## Keychain and Certificate Management

私钥不以明文存在 profile 里，而是放进 **keychain**：

```shell
tmsh create sys file ssl-key mycert.key source-path file:/var/tmp/mycert.key
tmsh create sys file ssl-cert mycert.crt source-path file:/var/tmp/mycert.crt
tmsh create ltm profile ssl profile_client_ssl \
    cert /Common/mycert.crt key /Common/mycert.key
```

证书管理的运维要点：

- **证书到期是 BIG-IP 最常见的生产事故源**。BIG-IP 不会主动告警到期（除非配了 `iHealth` 或外部监控）；
- **替换证书的正确姿势**：先 `create sys file ssl-key` / `ssl-cert`（同名会更新），再 `modify ltm profile ssl` 指向新 keychain，然后保存并同步备机；
- **备机上的证书必须单独同步**——依赖设备组同步，但如果证书是手工导入而非 `save` 进配置，备机上可能缺失；
- **自签证书**要注意 SAN（Subject Alternative Name）——现代浏览器只看 SAN，CN 已不再被接受。

## Session Resumption

TLS 会话复用有三个层次：

| 机制 | 说明 |
| :-- | :-- |
| **Session ID** | 服务端缓存会话，`ssl-session-cache` 类机制；BIG-IP 默认开启 |
| **Session Ticket** | 密钥放客户端；BIG-IP 支持，默认开启 |
| **TLS 1.3 的 PSK** | 1.3 的会话票据机制 |

TLS 1.3 里 Session ID 语义被弱化，实际复用主要走 PSK / ticket。因此 **BIG-IP 上的 TLS 1.3 侧会话复用效率天然更高**，不要用 1.2 的直觉去推断 1.3 的行为。

## Termination and Re-Encryption

典型企业配置：客户端到 BIG-IP 用高强度套件，BIG-IP 到后端用宽松套件（后端往往不支持 1.3）。

```shell
# 客户端侧：只允许 1.2/1.3
tmsh modify ltm profile ssl profile_client_ssl \
    no-tlsv1 no-tlsv1.1 \
    ciphersuites "TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256" \
    server-alpn "h2 http/1.1"

# 服务器侧：允许 1.2，回源 1.1
tmsh modify ltm profile ssl profile_server_ssl \
    no-tlsv1 no-tlsv1.1 no-tlsv1.3 \
    ciphers "DEFAULT:!kRSA"
```

**回源加密的常见坑**：

- 后端证书是自签的，客户端侧 profile 配了 `ca-cert` 不等于校验后端——**校验后端证书靠的是服务器侧 profile 的 `ca-cert` + `server-name`**；
- `server-name` 不配则不校验后端主机名；
- 证书轮换期间需要临时放宽校验，轮换完成后**记得改回来**——这是长期存在的安全隐患。

## mTLS and Client Certificate

双向 TLS 在 BIG-IP 上通过两个 profile 组合实现：

- **客户端侧 SSL profile** 配 `ca-cert` + `crl` → BIG-IP 校验客户端证书；
- 校验结果（CN、OU、SAN、证书属性）通过 **APM 的 access policy** 消费，做条件判断。

这不是 LTM 独立能力——**客户端证书的细粒度判断（哪个 OU、哪个 SAN）在 LTM 层做不到，必须走 APM**。

## HSTS and Security Headers

BIG-IP 通常不自动加安全头（不像 nginx 需要手写 `add_header`）：

- **HSTS** 由 ASM 或 APM 的策略生成；
- 其它安全头（`X-Frame-Options`、`X-Content-Type-Options`）需要用 iRule 显式插入，或用 HTTP profile 的 `header-insert` 规则。

```tcl
when HTTP_RESPONSE {
    HTTP::header insert "Strict-Transport-Security" "max-age=31536000; includeSubDomains"
    HTTP::header insert "X-Content-Type-Options" "nosniff"
}
```

> [!TIP]
> 用 HTTP profile 的 `rules`（内置规则集）比写 iRule 更省事——BIG-IP 内置了一批常用安全头规则（如 `X-Forwarded-For`、`Server`、`X-Frame-Options`），在 profile 的 rules 列表里直接勾选即可，不必自己写 iRule。

## Performance

TLS 终结的主要成本在握手（RSA/ECDHE 运算）。BIG-IP 的优化手段：

| 手段 | 说明 |
| :-- | :-- |
| **TLS 1.3** | 1-RTT，握手更快且前向保密默认开启 |
| **Session Reuse** | 会话复用把完整握手降级为 abbreviated handshake，是最大收益点 |
| **SSL Offload** | BIG-IP 硬件加速（依赖平台与 license） |
| **TCP Profile `nagle`** | 关闭 Nagle 减少延迟 |

**握手是 CPU 密集型**——这与 nginx 的结论一致，但 BIG-IP 有额外一层：它是**集中式**的设备，全站 TLS 握手都压在几台 BIG-IP 上，容量规划时必须按握手 QPS 而不是并发连接数来算。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [LTM](/docs/CS/CN/f5/ltm.md)
- [Security](/docs/CS/CN/f5/security.md)
- [TLS](/docs/CS/CN/TLS.md)
- [nginx tls](/docs/CS/CN/nginx/tls.md)

## References

1. [New Features in BIG-IP Version 17.0.0](https://www.f5.com/v170)
2. [BIG-IP LTM Profiles Reference — SSL Profiles](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-profiles-reference-12-1-0/)
3. [BIG-IP LTM Concepts — Local Traffic Manager](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-concepts-11-6-0/)
4. [nginx — Module ngx_http_ssl_module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html)

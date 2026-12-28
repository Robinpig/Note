## Introduction

Higress 的"安全网关"角色由三块拼成：认证鉴权插件族、防护插件族、证书与传输安全。这一页最容易写错的不是某个字段，而是**归类**——"所有认证插件都用同一套 consumer 模型"这句话会被官方文档直接证伪（六个走、三个不走），"WAF 依赖 ModSecurity"也不成立（实现底座是 Coraza）。插件的阶段与优先级全表在 [Plugin System](/docs/CS/Framework/Higress/Plugin.md)，本页只解释这些顺序造成的安全后果。

<div style="text-align: center;">

![安全能力的请求链分层：入口、过滤、认证、内容防护与路由治理](./img/higress-security-layers.svg)

</div>

<p style="text-align: center;">图 1. 安全能力的请求链分层：入口、过滤、认证、内容防护与路由治理：读法。</p>

## Consumer Model

`consumers` + `allow` + `global_auth` 这套模型**只覆盖 6 个插件**：`basic-auth`、`key-auth`、`hmac-auth`、`hmac-auth-apisix`、`jwt-auth`、`oauth`。它的结构是"凭证声明在实例 / 全局级，授权写在路由 / 域名级"：

```yaml
# 全局 / 实例级：只放凭证与开关
global_auth: false        # true = 所有访问网关的请求都需携带有效认证信息，未认证请求直接被拒绝
consumers:
  - name: app-a           # consumer 名称，被 allow 引用
    credential: <该 consumer 的访问凭证>
---
# 路由 / 域名级：只放 allow
allow: [app-a]
```

> [!WARNING]
> **路由级配置里没有 `consumers`**。凭证只在实例 / 全局级声明，把 `consumers` 写进 `matchRules.config` 是错的——插件使用简介对此有明确区分。**`oidc`、`opa`、`ext-auth` 三个认证插件完全不走这套模型**（三页均无 `consumers` / `allow` / `global_auth`）：`oidc` 用 oauth2-proxy 风格的会话与 cookie 配置，`opa` 用 `serviceSource` 指向外部策略服务 + `policy` 决定放行，`ext-auth` 用 `match_type: whitelist|blacklist` + `match_list`。

各插件在 `consumers[]` 内的凭证字段名不同，这是抄配置时的主要摩擦点：

| 插件 | `consumers[]` 字段 | 其它关键字段与默认值 |
| --- | --- | --- |
| `basic-auth` | `name`、`credential`（`user:pass` 串） | 仅 `global_auth` + `consumers` + `allow` |
| `key-auth` | `name`、`credential` | `keys`（API Key 来源字段名，可为 URL 参数或 header）、`in_query` 默认 true、`in_header` 默认 true（两者至少一个为 true） |
| `hmac-auth` | `name`、`key`（从 `x-ca-key` 提取）、`secret` | `date_offset`（秒，按请求头 `Date` 判偏移，**这就是它的防重放手段**）；签名材料走 `x-ca-key` / `x-ca-signature` 等头 |
| `hmac-auth-apisix` | `name`（默认取 access_key）、`access_key`、`secret_key` | `allowed_algorithms` 默认 `["hmac-sha1","hmac-sha256","hmac-sha512"]`、`clock_skew` 默认 300 秒、`signed_headers`、`validate_request_body` 默认 false、`hide_credentials` 默认 false、`anonymous_consumer`（配置后**允许匿名绕过认证**）。定位是"完全兼容 APISIX HMAC 插件的配置与签名算法"，用于把 APISIX 客户端直接迁过来 |
| `jwt-auth` | `name`、`jwks`（RFC7517 JSON 串）、`issuer` | `claims_to_headers[]`（把 payload 字段塞进请求头给后端）、`from_headers` 默认 `{name: Authorization, value_prefix: "Bearer "}`、`from_params` 默认 `access_token`、`from_cookies`、`clock_skew_seconds` 默认 60、`keep_token` 默认 true |
| `oauth` | `name`、`client_id`、`client_secret` | `issuer` 默认 `Higress-Gateway`、`auth_path` 默认 `/oauth2/token`（**路由级要确保先匹配到该路由**）、`token_ttl` 默认 7200 秒、`global_credentials` 默认 true（允许任意路由签发的凭证）、`auth_header_name` 默认 `Authorization` |

两个语义澄清：`jwt-auth` 与"安全能力里的内置 JWT 校验"的区别在于插件**额外提供调用方身份识别**，可对不同调用方配置不同凭证；`oauth` 是 **Higress 自己当授权服务器签票**（OAuth2 Access Token 签发，token 本体是 JWT、遵循 RFC9068），不是对接外部 IdP——对接外部 IdP 是 `oidc` 的活。

错误码值得单独核对，因为它决定客户端能不能区分"没带凭证"与"没权限"：`basic-auth` / `key-auth` 是 `401`（未提供 / 无效凭证）与 `403 Unauthorized consumer`（调用方无权限），`key-auth` 另有一条 `401 Muti API key found`（官方拼写如此）。`hmac-auth` 更细：`401 Invalid Key`、`401 Empty Signature`、`400 Invalid Signature`、`400 Invalid Content-MD5`、`400 Invalid Date`（超过 `date_offset`）、`413 Request Body Too Large`（**Body 上限 32 MB**）。

## External Auth Engines

`ext-auth` 的实现参考 Envoy 原生 `ext_authz` filter，且**只覆盖了对接 HTTP 服务的那部分能力**（`config.go` @ v2.2.5）。核心字段：`http_service`（必填，含 `endpoint_mode: envoy|forward_auth`（默认 envoy）、`endpoint.service_name`（带服务类型的完整 FQDN，如 `ext-auth.dns`）、`service_port` 默认 80、`service_host`、`timeout` 默认 1000ms、`authorization_request` / `authorization_response`）、`match_type` + `match_list`（每项 `match_rule_domain` 支持 `*.bar.com`、`match_rule_path`、`match_rule_type`、`match_rule_method`、`match_rule_headers`）、以及三个失败语义开关：`failure_mode_allow`（默认 false，授权服务不可达或返回 5xx 时是否放行）、`failure_mode_allow_header_add`、`status_on_error`（默认 403）。

`authorization_request` 与 `authorization_response` 是 Envoy 同名概念的精简子集，源码确认字段全集如下（`config.go` 结构体定义与解析）：

| 子字段 | 所属 | 类型与默认值 | 说明 |
| --- | --- | --- | --- |
| `allowed_headers` | request | `StringMatcher` 数组（大小写不敏感） | 允许透传给外部授权服务的请求头；不配则默认全透传 |
| `headers_to_add` | request | `map[string]string` | 调用授权服务前注入的请求头 |
| `with_request_body` | request | bool | 把请求体发给授权服务；**envoy 模式下若方法是 GET/OPTIONS/HEAD 还设为 true 会直接报错** |
| `max_request_body_bytes` | request | uint32，默认 **10 MiB**（`DefaultMaxRequestBodyBytes`） | 随体发送的最大字节；设为 0 也会回落到 10 MiB |
| `allowed_properties` | request | `{path:[]string, header:string}` 数组 | 把 Envoy 属性（attribute）映射成请求头给授权服务 |
| `allowed_upstream_headers` | response | `StringMatcher` 数组 | 授权服务响应头里允许回写进上游请求的头 |
| `allowed_client_headers` | response | `StringMatcher` 数组 | 授权服务响应头里允许回写客户端的头 |

注意 `allowed_headers` 是**白名单式**——这与 Envoy 原始行为（默认透传全部、用 `allowed_headers` 裁剪）一致，配置时需显式列出要透传的头，否则授权服务收不到认证信息。

`opa` 把 Open Policy Agent 作为外部策略引擎，字段是 **camelCase**——`policy`、`timeout`、`serviceSource`（取值 `k8s,nacos,ip,route`）、`host`、`serviceName`、`servicePort`、`namespace` 全是。全站其它插件用 snake_case，**照抄邻居插件的风格写 opa 会静默不生效**。

`oidc` 是 oauth2-proxy 风格的字段表（英文 Option / Type / Description / Default）：`cookie_name` 默认 `_oauth2_proxy`、`provider` 默认 `oidc`、`oidc_issuer_url`、`client_id` / `client_secret`、`cookie_secret`（base64）、`cookie_expire` 默认 `168h0m0s`、`cookie_secure` / `cookie_httponly` 默认 true、`cookie_samesite`、`cookie_csrf_per_request` 默认 false、`cookie_csrf_expire` 默认 `15m`、`pass_authorization_header` 默认 true（以 Bearer 形式把 ID Token 传给上游）。它额外强调 CSRF 防御，并支持 OIDC 的 Logout Endpoint 与 Refresh Token。

## WAF and Request Defense

**WAF 的实现底座是 Coraza，不是 ModSecurity 本体**。最佳实践页的原文是"WAF 插件基于 Higress Wasm Go SDK 以及 **Coraza** 实现，遵循 ModSecurity 定义的 **Phase** 规范"，插件页则说"实现了基于 ModSecurity 的规则防护引擎，支持 OWASP CRS"——准确的说法是**兼容 ModSecurity 的 SecLang 规则语法与 Phase 规范**。配置只有两个字段：

```yaml
useCRS: true                                   # 默认 false！不写就等于没有 OWASP 规则集
secRules:
  - "SecRuleEngine DetectionOnly"              # 先观察不拦截
  - "SecRuleRemoveById 10"                     # 精准摘除误拦规则
  - "SecRule REQUEST_URI \"@streq /admin\" \"id:101,phase:1,t:lowercase,deny\""
```

三条实操要点：**`useCRS` 默认 false**，只装插件不写这个字段，等于只有用户自定义规则、没有基础防护；上线顺序是 `DetectionOnly` 观察 → 用 `SecRuleRemoveById` 摘误拦 → 再 `SecRuleEngine On`；支持路由级 / 域名级细粒度防护。效果评测官方推荐 **GoTestWAF**（API / OWASP 攻击模拟工具，支持 REST、GraphQL、gRPC、WebSocket、SOAP、XMLRPC），并指出 benchmark 里的 `paranoia` 是防护等级、**数值越大正确拦截与误拦截都同时增加**。

**CRS 版本与 paranoia 的源码事实（v2.2.5）**：插件配置 schema 只有 `useCRS` + `secRules` 两个字段（`README_EN.md`），**paranoia level 不是用户可配项**，由打包的 CRS setup 配置固定。打包的 CRS 规则集实际是 **`OWASP_CRS/4.0.0-rc1`**——`wasmplugin/rules/crs/` 下全部 356 处 `ver:'OWASP_CRS/4.0.0-rc1'` 且 `crs-setup.conf.example` 文件头明确写着 "Core Rule Set ver.4.0.0-rc1"。**这与 README 里引用的 `coreruleset/tree/v3.3.2` 链接不一致（README 是陈旧链接，实际打包的不是 3.3.2）**，引用版本号时要以打包规则为准。默认 paranoia level 是 **Level 1**（规则文件内 `DETECTION_PARANOIA_LEVEL "@lt 1"` 标注 "Paranoia Level 1 (default)"，可选 1–4），Level 越高覆盖攻击面越广、误拦也越多。

其余防护插件，注意它们的阶段与归类都不是直觉那样：

| 插件 | 阶段 / priority | 关键字段与默认值 |
| --- | --- | --- |
| `ip-restriction` | 认证阶段 / 210 | `ip_source_type`（默认 `origin-source` 取对端 socket IP，可选 header 方式）、`ip_header_name`（header 方式默认 `x-forwarded-for`）、`allow` / `deny`（默认 `[]`）、`status` 默认 **403**、`message` 默认 `Your IP address is blocked.` |
| `bot-detect` | 授权阶段 | `allow` / `deny` 都是 User-Agent 正则列表，`blocked_code` 默认 403、`blocked_message`。**两者都不配时才执行默认爬虫判断逻辑**；`allow` 的语义是"放行原本会命中默认逻辑的请求"、`deny` 是"追加判断逻辑"，与"allow=白名单"的直觉有偏差 |
| `request-block` | 鉴权阶段 | `block_urls`（子串）/ `block_exact_urls`（精确）/ `block_regexp_urls`（正则）/ `block_headers` / `block_bodies` 五项至少配一项；`blocked_code` 默认 403、`blocked_message`、`case_sensitive` 默认 **true** |
| `cors` | 授权阶段 | `allow_origins` 默认 `*`（格式 `scheme://host:port`）、`allow_origin_patterns`（用 `*` 匹配域名或端口）、`allow_methods` 默认 `GET, PUT, POST, DELETE, PATCH, OPTIONS`、`allow_headers`、`expose_headers`、`allow_credentials` 默认 **false**、`max_age` 默认 86400 |
| `replay-protection` | 认证阶段 / **800** | `force_nonce` 默认 true、`nonce_header` 默认 `X-Higress-Nonce`、`nonce_ttl` 默认 900 秒、`nonce_min_length` 8 / `nonce_max_length` 128、`reject_code` 默认 **429**（不是 403）、`reject_msg` 默认 `Replay Attack Detected`、`validate_base64` 默认 false、`redis` **必填** |
| `request-validation` | 默认阶段（归在 **traffic** 目录） | `header_schema` / `body_schema`（JSON Schema）、`rejected_code` 默认 403、`rejected_msg`、`enable_swagger` 默认 false、`enable_oas3` 默认 false |
| `custom-response` | 归在 **transformation** 目录 | `status_code` 默认 200、`headers`（array of string，`key=value` 形式）、`body`、`enable_on_status`（匹配原始状态码才生成，不填则不判断） |

`replay-protection` 与 `hmac-auth` 都叫"防重放"，但实现完全不同：前者**强依赖 Redis** 记录 nonce（`redis.service_name` 必填、`service_port` 默认 6379、`timeout` 默认 1000ms、`database` 默认 0），后者只靠 `date_offset` + `Date` 头。优先级数值还揭示一件反直觉的事：`replay-protection`（800）在认证阶段排在所有认证插件（310~360）之后，而 `ip-restriction`（210）也在它们之后——**安全动作的实际顺序按 priority 数值排，不按"插件名所属类别"排**，写"先 IP 再认证"这类直觉顺序前要先回优先级表核。

## Defense Layers and Evaluation Order

安全能力在请求链上不是"一个鉴权开关"，而是多层依次执行。把阶段与优先级合起来看，能解释大多数"为什么我的拒绝规则没生效"：

| 层次 | 执行位置 | 典型组件 | 作用 |
| --- | --- | --- | --- |
| L4 入口 | Listener / Gateway | `sslPassthrough`、`downstreamTLS` 注解 | 决定连接是否解密、证书从哪来、是否透传 |
| 路由匹配前 | Envoy HTTP filter chain | `ip-restriction`（认证阶段 / 210）、`bot-detect`（授权阶段） | 在身份认证之前先做来源与客户端特征过滤 |
| 认证与授权 | Envoy filter chain | consumer 系认证插件（310~360）、`replay-protection`（800）、`oidc`、`opa`、`ext-auth` | 识别调用方并给出 allow / deny |
| 请求内容防护 | Envoy filter chain | `waf`、`request-block`、`request-validation` | 对 URL、header、body 做规则校验 |
| 路由级治理 | VirtualService / DestinationRule | `ipAccessControl`、`timeout`、`retry` 等注解 | 只影响某条路由或某个后端集群 |

从源码层面看，至少三条路径是并行的、互不替代：

1. **Ingress 注解层**：`whitelist-source-range` 只注册为 `RouteHandler`，`ApplyVirtualServiceHandler` 是空实现，因此**只做单路由级** IP 白名单，不是域名/服务级；它不经过 Wasm 插件，而是在对应 `HTTPRoute` 的 `RouteHTTPFilters` 里追加名为 `ip-access-control` 的 `IpAccessControl` 过滤器（`RemoteIpBlocks`）。
2. **Wasm 插件层**：认证插件、WAF、request-block、replay-protection 等都在 filter chain 中运行，按阶段和 priority 排序。
3. **外部授权层**：`ext-auth` 通过 Envoy ext_authz 调用外部 HTTP 服务，把认证决策外置；它与控制台路由层、consumer 模型没有共享字段。

**注解级 IP 白名单的源码边界**（v2.2.5，`pkg/ingress/kube/annotations/ip_access_control.go`）：

- 只认 `whitelist-source-range` 一个 key，按 ASAP 规则解析，所以 `nginx.ingress.kubernetes.io/whitelist-source-range` 与 `higress.io/whitelist-source-range` 都生效、nginx 前缀优先；没有任何 denylist 注解。
- 值按**英文逗号**切分并逐项 `TrimSpace`；任意一项是 `*` 时直接短路成 `["*"]`，后续项全部丢弃。不配该注解就不会追加过滤器。
- 结构体虽保留 `isWhite` 与 `NotRemoteIpBlocks` 分支，但 Parse 里 `isWhite` 恒为 `true`，黑名单分支没有配置入口，属于死分支。
- 只在 `ApplyRoute` 里追加 `HTTPFilter`（Name 硬编码 `ip-access-control`、`RemoteIpBlocks`）；`ApplyVirtualServiceHandler` 什么都不做，所以域名级 / 服务级 IP 白名单不能靠这个注解实现，需要用 Wasm `ip-restriction`（支持 allow/deny、来源可选 socket IP 或 `x-forwarded-for` 等 header）或直接在 Gateway API / Envoy 层配置。
- 单测与 conformance 用例覆盖了两条行为：非白名单来源访问命中路由返回 **403**，`"*"` 放行返回 200；这个注解写的是路由级 filter，fork 如何把它翻译成最终 Envoy 配置不在主仓。

### Consumer vs Non-Consumer Boundary

六个 consumer 系插件的共同点是"凭证在实例 / 全局级声明，授权在路由 / 域名级写 `allow`"；`oidc`、`opa`、`ext-auth` 不走这套结构。工程上容易混淆的点：

- 路由级 `matchRules.config` 里不能写 `consumers`；凭证只能在插件实例配置里声明一次，路由级只允许 `allow`。
- `global_auth: true` 的语义是"未认证请求一律拒绝"，不是"开启鉴权但默认放行"；与路由级 `allow` 配合时要确认默认行为是否符合预期。
- `hmac-auth` 与 `replay-protection` 都能防重放，但前者依赖 `Date` 头与 `date_offset`，后者依赖 Redis nonce；需要全局 nonce 一致性时只能选后者，且它的 `redis.service_name` 必须是已注册服务来源的完整 FQDN。
- `waf` 的 `useCRS` 默认 false、`replay-protection` 的拒绝码默认 429、`ip-restriction` 默认 403、`bot-detect` 的 `allow`/`deny` 语义不是简单白名单——这些默认值都直接影响"插件启用后为什么没拦住或拦得过狠"。

### TLS Boundary with Certificates

传输安全分两条路：Ingress 的 `spec.tls` / `secretName` 与自动证书 `higress-https`。`ConvertGateway` 在 Ingress → Gateway 翻译时按域名匹配 secret，匹配不到才用 `MatchSecretNameByDomain` 从自动证书配置里反查；`downstreamTLS` 注解的结果再合入 Gateway。`pkg/cert` 只负责签发与写回 Secret，**不参与数据面下发**，最终由 Gateway 的 TLS credential 交给 Envoy；`CredentialName` 如何从 Ingress、注解与 Gateway API 生成、以及模板 `${secret...}` 与 Secret 变化推送的完整机制见 [Secret](/docs/CS/Framework/Higress/Secret.md)，证书如何轮转、并发签发边界见 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)。

## Certificates and TLS

自动签发证书是 Higress 的**真实能力且默认开启**，配置在独立的 ConfigMap `higress-https`（`namespace: higress-system`，`data.cert`）里：

```yaml
automaticHttps: true          # 是否通过 ACME Issuer 签发证书
renewBeforeDays: 30           # 默认 30，最大值 90
fallbackForInvalidSecret: false   # ingress TLS 里写的 secretName 不存在时，按域名在 credentialConfig 里匹配
acmeIssuer:
  - name: letsencrypt         # 当前只支持这一个 issuer
    email: <通知邮箱>
credentialConfig:
  - tlsIssuer: letsencrypt    # 填了它，domains 最多一个（泛域名无代码校验，但 HTTP-01 签不出来）
    domains: [foo.com]
    tlsSecret: foo-com-secret
```

Helm 侧等价开关是 `higress-core.controller.automaticHttps.enabled`（默认 true）与 `.automaticHttps.email`。**"为空时系统随机生成邮箱地址"要加两个限定**：只在 `higress-https` 不存在、需要新建默认配置那一次生成（`config.go`），生成的是不存在的假域名 `your%d@yours%d.com`（`config.go`，域名段少一个字母、疑似 typo，收不到任何到期通知）；而**已存在的 ConfigMap 里把 email 改成空是硬报错**（`config.go`），不会重新生成。

> [!WARNING]
> 这个能力的真实边界比文档叙述窄，五条要一起写（源码 `pkg/cert` @ v2.2.5，细节见 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)）：① **challenge 只有 HTTP-01**（TLS-ALPN 显式关闭、零 DNS-01 代码，`certmgr.go`），应答方式是临时创建一个 `higress` class 的 Ingress 指向 `higress-controller:8889`（`ingress.go`）⇒ **域名必须公网 80 可达**，纯内网签不出来；② **仅 Ingress 模式生效**这条有正面代码证据（`pkg/ingress/kube/gateway/` 对 `pkg/cert` 与 `higress-https` 零引用），Gateway API 的 `certificateRefs` 完全不查这个 ConfigMap；③ **"不能泛域名"只实现了一半**——`tlsIssuer: letsencrypt` 时"最多一个 domain"是硬校验（`config.go`），但**代码里没有任何泛域名检查**，写 `*.example.com` 会通过校验并进签发队列、只在 ACME 层失败；不填 `tlsIssuer` 时泛域名才是合法且主要的用法（那时它只是"域名 → 自备 Secret"的映射表，根本不碰 ACME）；④ **`renewBeforeDays` 实际是个比例**（`renewBeforeDays / 90` 喂给 certmagic 的 `RenewalWindowRatio`），合法区间 **1..89、越界报错而非夹紧**，"提前 N 天"只在 LE 的 90 天证书上碰巧成立；⑤ **多副本之间没有任何互斥**（`Lock` / `Unlock` 是空实现 + 全仓无 leader election），而 Helm 默认 `enabled: true` 且 `maxReplicas: 5` ⇒ **"生产建议单副本"这条运维偏好在代码侧是有支撑的**；同时"自动签发不会覆盖手写同名 Secret"不成立——那道守卫检查的是刚构造出来的新对象、条件永真，实际会整体 `Update` 覆盖。另有 `higress-console.certmanager.enabled`（默认 false）与 ACME 无关，不要当开关用。

其余证书与 TLS 事实：证书来源还可以是普通 K8s TLS Secret（Ingress 的 `secretName` + `fallbackForInvalidSecret` 兜底匹配）；域名级 TLS 版本用 `higress.io/tls-min-protocol-version`（默认 TLSv1.0）与 `higress.io/tls-max-protocol-version`（默认 TLSv1.3），`nginx.ingress.kubernetes.io/ssl-cipher` 仅 TLSv1.0–1.2 生效；`ssl-redirect` 与 `force-ssl-redirect` 在 Higress 里**不区分对待**，都是强制 HTTP → HTTPS。网关到后端的 mTLS 走 `proxy-ssl-secret` + **必须存在同名字加 `-cacert` 的 CA Secret**（`auth-tls-secret` 侧同样是 `<名字>-cacert` 格式且被标为"部分兼容"），具体 annotation 组合在 [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)。信任域与 JWKS 额外根证书在 Helm 侧的落地口径（`helm/core/templates/configmap.yaml`、`controller-deployment.yaml`、`values.yaml`）：

- `higress-config` 的 `mesh` 键由模板先定义内网默认值（`trustDomain: "cluster.local"`、`accessLogEncoding: TEXT`、`enableAutoMtls: false` 等），再用 `mergeOverwrite $originalMesh .Values.meshConfig` 合并；因此 `meshConfig.trustDomain`（umbrella chart 路径 `higress-core.meshConfig.trustDomain`）默认 `cluster.local`，显式赋值会覆盖内网默认值。`meshNetworks` 是同一 ConfigMap 的**另一个独立 data 键**，来自 `.Values.global.meshNetworks`，为空时渲染成 `networks: {}`；二者随 `higress-config` 挂载给 controller 供 pilot bootstrap 消费（fork 侧，本仓只负责渲染），不由 `ConfigmapMgr` 读取。
- `pilot.jwksResolverExtraRootCA` 默认空串。模板只在它**非空**时往 controller 容器加 `/cacerts` 挂载，并在 `volumes` 引用 ConfigMap `pilot-jwks-extra-cacerts`（设置了 `revision` 时带 `-<revision>` 后缀）；该值本身（PEM 内容）没有在任何模板里渲染成 ConfigMap 数据，且主仓 `helm/` 下也没有创建 `pilot-jwks-extra-cacerts*` ConfigMap 的模板——开了这个开关需要运维自行准备同名 ConfigMap，否则 Pod 会卡在卷挂载。

关于凭据，本子树只记录机制不记录值：服务发现认证用 `authSecretName` 指向 `higress-system` 下的 Secret（nacos 存 `nacosUsername` / `nacosPassword`，consul 存 `consulToken`）。Docker Compose 的 `-k/--data-enc-key` **长度必须 32 个字符**，未设置则自动生成随机密钥，**集群部署时必须显式设置**，否则各节点密钥不一致。

两条源码侧的修正（细节见 [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md)）：**认证在 v1 系 Nacos 上是无效的**——`nacos`(v1) watcher 接收 `authOption` 但构造客户端配置时从不读取它，真正消费凭据的只有 `nacos2` / `nacos3` / nacos3-mcpserver / `consul`，而 `etcdUsername` / `etcdPassword` 两个 key 是无人消费的死字段；**Secret 必须与控制器同命名空间，取不到会让整个服务来源 watcher 创建失败**（不是降级为匿名），所以"配了 authSecretName 但名字写错"的表现是该来源完全不生效。

## Unverified

- 网格 mTLS 证书轮转结论（`security/pkg/nodeagent/cache/secretcache.go` 的 `rotateTime`、`security/pkg/pki/ca/selfsignedcarootcertrotator.go`）来自 `istio-1.27` fork 源码历史核对；本仓 v2.2.5 浅克隆中 `istio/` 子模块为空，未在本轮重新打开 fork 文件复核，且这些代码不在 Higress 自研仓内、不随 Higress 主仓版本演进。

## Links

- [Plugin System](/docs/CS/Framework/Higress/Plugin.md)
- [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [Istio Security](/docs/CS/Framework/Istio/Security.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)

## References

- [Wasm 插件使用简介](https://higress.ai/docs/latest/user/plugins/intro/)
- [Key 认证](https://higress.ai/docs/latest/user/plugins/authentication/key-auth/)
- [JWT 认证](https://higress.ai/docs/latest/user/plugins/authentication/jwt-auth/)
- [OIDC 认证](https://higress.ai/docs/latest/user/plugins/authentication/oidc/)
- [外部认证](https://higress.ai/docs/latest/user/plugins/authentication/ext-auth/)
- [OPA](https://higress.ai/docs/latest/user/plugins/authentication/opa/)
- [WAF](https://higress.ai/docs/latest/user/plugins/security/waf/)
- [开启 WAF 防护的最佳实践](https://higress.ai/docs/latest/user/waf/)
- [防重放攻击](https://higress.ai/docs/latest/user/plugins/security/replay-protection/)
- [全局配置说明](https://higress.ai/docs/latest/user/configmap/)

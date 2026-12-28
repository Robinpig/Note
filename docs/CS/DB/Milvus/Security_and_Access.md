# Security and Access

> [!IMPORTANT]
> 本文基线 **Milvus v3.0.8**（commit `5cb562ac`）。本页讲的是"请求凭什么被放行"：认证、授权、管理面与凭据传输。默认配置下**这三层几乎全开**（`authorizationEnabled=false`、`adminAuthEnabled=false`），因此下面的机制要先理解"默认不存在"，再理解"打开之后会发生什么"。

## Introduction

Milvus 的访问控制不是一个开关，而是三层各自独立的关卡，且**默认全部关闭**：

1. **身份**（authentication）：谁来调用，凭据怎么解析。挂在 Proxy 的 gRPC 拦截器上。
2. **授权**（authorization）：这个人能对哪个对象做什么。用 casbin 在 Proxy 进程内判定，策略来自元数据缓存。
3. **传输与管理面**（transport & management）：内部是否 TLS、9091 上的运维端点是否要求 root 认证、访问外部存储的凭据从哪里来。

三层之间没有隐含依赖：只开授权不开 TLS 是合法的（很多人就这么部署），但只开 TLS 不开授权等于"加密了匿名访问"。

## Authentication

认证在 Proxy 上是**两个**拦截器，不是一个：

- `GrpcAuthInterceptor` 管 unary RPC；
- `GrpcAuthStreamInterceptor` 管 streaming RPC。它存在的原因写在注释里：外部 gRPC server 只挂了 unary 拦截器，于是 `CreateReplicateStream`、`DumpMessages` 这类流式 RPC 会**整条绕过认证链**；这个 stream 拦截器把它们拉回同一条规则，并把认证后的 context 通过 `WrapServerStream` 传给 handler。

凭据解析很朴素：`parseMD(rawToken)` 用 `util.CredentialSeparator` 把 token 切成两段，前一段当用户名、后一段当密码；格式不合法只打警告不 panic，交给下游按"认证失败"处理。认证失败时通过 `hookutil` 上报 `ActionAuthorize` 动作，便于审计侧统一采集。

还有一处容易被忽略的设计：`AuthenticationInterceptorWithMetaCache(GetMetaCache)` 同时是**就绪闸门**。Proxy 在 `Init` 里发布 meta cache 之前，所有请求一律以 `ServiceUnavailable` 拒绝——这不是限流，而是"我还没有策略可查，别把请求当合法请求放过去"。3.0 把这个 cache 变成 per-proxy 之后，这个闸门才必须显式存在（旧代码靠一个全局 `globalMetaCache == nil` 判断）。

## Authorization

授权判定用 **casbin**（`internal/proxy/privilege/model.go` 的 `casbin.NewSyncedEnforcer`），主体构造在 `getCurrentUserRBACSubject`：

- 用户名与密码来自 context；
- 角色列表来自元数据，**并强制追加 `util.RolePublic`**（只要 `enablePublicPrivilege` 开着，`common.security.enablePublicPrivilege` 默认 true，兼容旧键 `proxy.enablePublicPrivilege`）；
- 例外：`rootShouldBindRole=false`（默认）时，`root` 用户直接 `bypass=true`，不查角色。这就是"默认部署里 root 永远能做事"的源码原因。

**特权组**是三档预设，不是硬编码字符串：`internal/proxy/privilege/model.go` 的 `InitPrivilegeGroups` 从 `common.security.readonly.privileges` / `readwrite.privileges` / `admin.privileges` 读，读不到才回退到 `util.ReadOnlyPrivilegeGroup` 等内置列表。也就是说，运维可以用配置**重定义**"只读"到底包含哪些权限，这一点在跨版本升级时很有用。

对象作用域在拦截器里逐请求换算，有三条已经写进代码的特例值得记住（`privilege_interceptor.go`）：

| 请求 | 授权范围 | 理由 |
| :--- | :--- | :--- |
| 任意 cluster 级特权（`GetPrivilegeLevel(...) == Cluster`） | `db = "*"` | 集群级权限必须在全局范围授予，不能靠单库授权凑 |
| `RenameCollection` 跨库改名 | `db = "*"` | 同库改名按目标库判，跨库改名等于在别处建集合，需集群级授权 |
| `RestoreSnapshot` 恢复到另一个库 | `db = "*"` | 恢复会在目标库**新建集合**，只按源库授权会漏掉"在别人的库里造东西" |

此外授权前会把 alias 解析成真实集合名（`resolveRBACObjectName`），否则"给 alias 授权"与"给集合授权"会变成两套不相交的策略。

## Credentials and Passwords

密码哈希算法由 `common.security.passwordHashAlgorithm` 决定，默认 **bcrypt**；可切到 **pbkdf2-sha512**（FIPS 场景，FIPS 构建下走 FIPS 140-3 的 Go 模块）。切换语义在文档里写得很硬：

- 旧哈希**继续可用**，且只在密码被更新时重哈希（包括首次启动创建的 root 哈希）；
- 切换前必须升级**所有节点**，以及 CDC 拓扑里的**每一个集群**：旧版本无法校验 pbkdf2 哈希，降级后连自己写的哈希也验不过。

配套的两个键：`common.security.defaultRootPassword` 只在首次启动生效（≤72 字符，大数字密码要加引号避免 YAML 精度问题），生产环境更该用 `UpdateCredential` 轮换；`common.security.superUsers` 是一份**用户名清单**（不是凭据），清单里的用户在改密码时可跳过旧密码校验——它是"忘了 root 密码时的后门"，必须按最高敏感度对待。

## Management Plane

9091 是 metrics 端口，但它同时挂着运维入口。`common.security.adminAuthEnabled`（默认 false）打开后，以下路径要求 root HTTP Basic 认证：`/management/*`、`/log/level`、`/eventlog`、`/debug/pprof/*` 与 Web 控制台；**探针与抓取保持开放**（否则 k8s 存活检查会挂）。

这套门禁的边界条件都在参数文档里，逐条读会发现它比"加个 basic auth"复杂得多：

- 没有 `Origin` 或 Fetch Metadata 的请求必须带 `X-Milvus-Admin-Request: true`，即**防 CSRF 的显式声明**；
- root 哈希缓存 10s；刷新失败时可在最后一次成功获取后**继续沿用最多 10 分钟**（覆盖"密码在故障期间被轮换"的场景）；
- Proxy 收到 root 凭据变更通知会立刻吊销缓存哈希与在途校验结果，若当前哈希取不到则返回 **503**；没收到通知的节点继续按 TTL 走；
- `eventlog` 的 gRPC 流变成 **loopback-only**；
- 这个端口**仍是明文**：要么放在可信网络，要么前面挂 TLS 代理；
- 该键**不通过** `/management/config/alter` 可改：源码注释解释了原因——如果把它设成 Immutable，首次启动就会把 `false` 持久化进 etcd，而 etcd 源优先级高于 yaml，运维后来在 yaml 里写 `true` 会"既没门禁也没警告"。

## Transport and External Credentials

内部 TLS 由 `common.security.tlsMode` 与 `tls.serverPemPath` / `tls.serverKeyPath` / `tls.caPemPath` 控制；跨集群复制还会按目标集群读 `tls.clusters.<clusterID>.*`（该前缀被注册为敏感前缀，配置导出时会脱敏）。

外部存储的凭据是另一条线：外部集合与快照跨桶复制都可能需要客户对象存储的密钥，于是有一个**凭据代理（credential broker）**白名单 `common.security.credentialBrokerAllowedEndpoints`。它的取值必须是 JSON 数组的 URL，解析失败直接 **panic**（`component_param.go` 里显式 panic，属于"启动即失败"级别的强校验）；每个 endpoint 还要过 `specutil.NormalizeBrokerEndpoint` 的规范化：只允许 http/https、不允许 userinfo 与 fragment、主机名只允许小写字母数字与 `.` `-` `_`——目的是让"授权时看到的 URL"与"实际发出的 URL"**逐字相同**，避免 HTTP 客户端重写路径导致授权对象漂移。

## Configuration Surface

| 配置键 | 默认值 | 语义 |
| :--- | :--- | :--- |
| `common.security.authorizationEnabled` | false | 打开 RBAC；关闭时特权拦截器整体短路 |
| `common.security.adminAuthEnabled` | false | 9091 运维端点是否要求 root Basic 认证 |
| `common.security.rootShouldBindRole` | false | root 是否也受角色约束；false 时 root 直接 bypass |
| `common.security.enablePublicPrivilege` | true | 是否追加 `public` 角色（回退旧键 `proxy.enablePublicPrivilege`） |
| `common.security.passwordHashAlgorithm` | `bcrypt` | 可切 `pbkdf2-sha512`；切换前必须全量升级 |
| `common.security.defaultRootPassword` | 空 | 首次启动的 root 密码，≤72 字符 |
| `common.security.superUsers` | 空 | 改密时跳过旧密码校验的用户名清单 |
| `common.security.credentialBrokerAllowedEndpoints` | 空 | 凭据代理端点白名单，JSON 数组 |
| `common.security.tlsMode` | — | 内部 TLS 模式；配套 `tls.serverPemPath` / `tls.serverKeyPath` / `tls.caPemPath` |
| `common.security.readonly/readwrite/admin.privileges` | 内置列表 | 重定义三档特权组的内容 |

![图 1. 一次请求穿过的三层关卡：读法——左侧是业务 RPC 的认证 → 授权 → 执行链，中间标出只有流式 RPC 才需要的那条补丁拦截器，右侧是同一进程里的运维面（9091），它走的是完全独立的 root Basic 认证与 503 兜底策略](./img/milvus-security-layers.svg)

## Links

- [Milvus](/docs/CS/DB/Milvus/Milvus.md)
- [Coordinators](/docs/CS/DB/Milvus/Coordinators.md)
- [External Tables](/docs/CS/DB/Milvus/External_Tables.md)
- [Error Model](/docs/CS/DB/Milvus/Error_Model.md)
- [Deployment and Ops](/docs/CS/DB/Milvus/Deployment_and_Ops.md)

## References

- [Milvus v3.0.8 proxy authentication interceptor](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/proxy/authentication_interceptor.go)
- [Milvus v3.0.8 proxy privilege interceptor](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/proxy/privilege_interceptor.go)
- [Milvus v3.0.8 privilege model](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/proxy/privilege/model.go)
- [Milvus v3.0.8 credential broker policy](https://github.com/milvus-io/milvus/blob/v3.0.8/pkg/util/externalspec/specutil/broker.go)
- [Milvus v3.0.8 grpc tls params](https://github.com/milvus-io/milvus/blob/v3.0.8/pkg/util/paramtable/grpc_param.go)
- [Milvus v3.0.8 paramtable component_param.go](https://github.com/milvus-io/milvus/blob/v3.0.8/pkg/util/paramtable/component_param.go)

## Introduction

Higress 控制面里 Secret 有两条完全不同的用法，混淆这两条是很多"Secret 改了不生效"或"跨命名空间引用被拒"问题的根源：

1. **模板变量**：在可被 JSON 序列化的 Spec 里写 `${secret.[namespace/]name.key}`，由 `TemplateProcessor` 在 `List` 末尾把值直接替换进去。这条路径控制面**真的读取 Secret 内容**，并维护"哪个配置依赖哪个 Secret"的映射；Secret 变化时可以主动触发全量推送。
2. **凭据引用（CredentialName）**：Ingress TLS、`proxy-ssl-secret`、`auth-tls-secret`、Gateway API `certificateRefs` 等把 Secret 转成一个 Istio 风格的 URI（`kubernetes-ingress://...` 或 `kubernetes-gateway://...`），写进 Gateway 的 `ServerTLSSettings` 或 DestinationRule 的 `ClientTLSSettings`，由数据面通过 SDS 读取。控制面不接触 Secret 内容，也不把证书写进 xDS。

本页按这两条路径拆解 v2.2.5 的源码：Secret informer 怎么过滤、模板如何限定租户命名空间、取值与失败语义、依赖表与推送回调，以及几类凭据 URI 的生成规则。ACME 自动签发与证书落盘见 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)，配置重算的总链路见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)。

<div style="text-align: center;">

![Secret 的两条消费路径：模板替换与凭据 URI](./img/higress-secret-flow.svg)

</div>

<p style="text-align: center;">图 1. Secret 的两条消费路径：模板替换与凭据 URI：上方是 Secret informer，左路经模板替换进入 xDS 并登记依赖，右路只写 CredentialName URI；下方是两类变更回调。</p>

## 一、Secret informer 的范围与过滤

`pkg/ingress/kube/secret/controller.go` 只为每个 ingress controller 建一个 `SecretController`：

- informer 的 namespace 取 `options.WatchNamespace`，按网关的 watch 范围决定；
- 带一个字段选择器，**排除 `helm.sh/release.v1` 与 `ServiceAccountToken` 两类 Secret**——它们与网关配置无关，但数量可能很大；
- `GetSecret` 直接走 `SecretLister` 按 `namespace/name` 取对象。

在普通（Kubernetes / ingressv1）路径下，`IngressConfig.AddLocalCluster` 对 Secret controller 连续调用两次 `AddEventHandler`：先 `ReflectSecretChanges`，再 `secretConfigMgr.HandleSecretChange`。但 Secret controller 的底层是 `CommonController`，它只有一个 `updateHandler` 字段，**后一次调用会覆盖前一次**，所以普通集群里实际生效的只有 `HandleSecretChange`，`ReflectSecretChanges` 从未被调用（详见 [Controller](/docs/CS/Framework/Higress/Controller.md)）。在 standalone 的 `KIngressConfig.AddLocalCluster` 里只注册了 `ReflectSecretChanges`，没有 `SecretConfigMgr`，也没有模板处理器，这一点在排障时要区分。

## 二、模板变量：语法、取值与命名空间边界

### 1. 语法与正则

唯一的正则在 `pkg/ingress/kube/util/template.go`：

```go
var TemplateRegex = regexp.MustCompile(`\$\{([^.}/]+)\.(?:([^/}]+)/)?([^.}/]+)\.([^}]+)\}`)
```

对应两种写法：

- `${secret.name.key}`：不带命名空间；
- `${secret.namespace/name.key}`：显式命名空间。

第一个捕获组是 `valueType`，取 `getSecretValue` 时**只接受 `secret`**，其它类型直接报 `unsupported value type`。第三个捕获组是 Secret 名，第四个是 `data` 的 key。

### 2. 谁可以跨命名空间引用

`TemplateProcessor` 的注释把边界说得很清楚：生成的配置会跨命名空间合并，并且常被统一盖上 Higress 系统命名空间，到了 `ProcessConfig` 阶段已经无法知道原始对象属于哪个命名空间。所以必须在还知道归属命名空间的位置先做限制：

| 来源 | 处理点 | 规则 |
| :-- | :-- | :-- |
| Ingress 注解 | `createWrapperConfigs` 调 `RestrictTemplatesToNamespace` → `util.DefuseTemplates` | 短写展开为 Ingress 自己的命名空间；引用其它命名空间则整段替换为 `secret-reference-refused` 并打 error 日志；不修改 informer 缓存里的原始 map，有改写时先复制 |
| Gateway API 对象 | `DefuseSpecTemplates` 在 `gateway_collection`、`route_collections`、`backend_policies` 生成 spec 时调用 | 同上；spec 必须能完成 protobuf↔JSON 往返，失败时调用方丢弃该配置（fail closed） |
| WasmPlugin CR、`higress-config` 派生的 EnvoyFilter 等 | 不做 defuse | 注释明确把这些归为 operator-owned，允许跨命名空间；短写会落到 `TemplateProcessor.namespace`，即控制面系统命名空间 |

`RefusedReferencePlaceholder` 的固定字符串是 `secret-reference-refused`，设计上不含 `$`、`{` 或原引用片段，避免和周围文本重新拼成引用。`DefuseTemplates` 在 ownerNamespace 为空时拒绝所有引用（fail closed），因为无法判断归属。

### 3. `ProcessConfig` 的执行过程

`IngressConfig.List` 在拿到 `listFromIngressControllers` 和 `listFromGatewayControllers` 的结果后，对每一份配置调用 `m.templateProcessor.ProcessConfig`。注意 EnvoyFilter 也包括在内：`List` 的 gvk 白名单包含 `EnvoyFilter`，`listFromIngressControllers` 返回的 configmap 派生 EF 也会经过这一轮模板替换。

`ProcessConfig` 的步骤如下：

1. `json.Marshal(cfg.Spec)` 得到字符串；
2. `TemplateRegex.FindAllStringSubmatch` 找出全部引用；没有引用则调用 `secretConfigMgr.DeleteConfig(cfg)` 清掉旧依赖后返回；
3. 逐个引用解析 `namespace`（缺省用 `p.namespace`）、`name`、`key`，调 `getSecretValue` 取值；
4. `strings.Replace(configStr, match[0], value, 1)` 替换，**按出现顺序只替换一个**；
5. 如果 `valueType == "secret"` 且拿到值，就 `secretConfigMgr.AddConfig(secretKey, cfg)` 登记依赖，`secretKey` 是 `namespace/name`；
6. `proto.Clone` 原 spec，`json.Unmarshal` 替换后的 JSON 回新对象，成功才赋回 `cfg.Spec`；
7. 如果整个过程里没遇到任何 secret 引用（例如只有其它类型但被拒绝了），再 `DeleteConfig` 清理。

### 4. `getSecretValue` 的真实行为

```go
for _, controller := range m.remoteIngressControllers {
    secret, err := controller.SecretLister().Secrets(namespace).Get(name)
    if err == nil {
        if value, exists := secret.Data[key]; exists {
            return string(value), nil
        }
        return "", fmt.Errorf("key %s not found in secret %s/%s", key, namespace, name)
    }
}
return "", fmt.Errorf("secret %s/%s not found", namespace, name)
```

这段实现有三个必须知道的后果：

- **遍历 `remoteIngressControllers` 这个 Go map**，多集群下顺序不确定；模板引用里又没有 cluster 维度，一旦多个集群存在同名同命名空间 Secret，取到哪个集群的值取决于 map 遍历顺序。
- **命中第一个"Secret 存在但 key 不存在"的集群就直接返回错误**，不会再去找其它集群里带该 key 的 Secret。
- `Secret.Data` 取不到对应 key 时报 `key ... not found`；所有集群都没有该 Secret 时报 `secret ... not found`。Secret 可以是任意类型，不限于 TLS。

### 5. 失败与字符串替换的边界

- 取值失败时 `ProcessConfig` 返回错误，`IngressConfig.List` **只记录 error 日志，配置仍按原样追加**，所以下发出去的 Spec 里保留着字面量 `${secret...}`；这不是"丢弃该配置"，也不是"用空值"。
- 替换发生在 JSON 字符串上，**Secret 值没有做 JSON 转义**。如果值里含双引号、反斜杠、换行等 JSON 特殊字符，`json.Unmarshal` 会失败，`ProcessConfig` 返回错误，`cfg.Spec` 仍是替换前的对象（仍然带占位符）。这是源码可直接推出的边界，实际影响取决于 Secret 内容的字符集。
- 如果前面的引用已经 `AddConfig` 登记了依赖，后续某个引用失败返回，本次不会回滚已登记的依赖；而 `List` 继续用旧 spec。下一次成功处理或没有引用时才会通过 `AddConfig` / `DeleteConfig` 修正。
- 匹配是在替换前一次性抓取的，Secret 值里即使含有 `${secret...}` 文本也不会被二次展开。

## 三、`SecretConfigMgr`：依赖表与推送

`pkg/ingress/config/secret_config_mgr.go` 维护三份状态：

| 字段 | key | value | 作用 |
| :-- | :-- | :-- | :-- |
| `configSet` | `cfg.Namespace/cfg.Name` | 存在性 | 判断配置是否曾经登记过，`DeleteConfig` 时若不在集合里直接返回 |
| `secretToConfigs` | `namespace/name` | 一组 `istiomodel.ConfigKey{Kind, Name, Namespace}` | 查询某 Secret 被哪些配置引用 |
| `watchedSecrets` | `namespace/name` | 存在性 | `HandleSecretChange` 的快速命中判断 |

`AddConfig` 把配置加入 `configSet`，并把 `ConfigKey` 插入对应 `secretToConfigs` 集合、把 Secret 加入 `watchedSecrets`。`DeleteConfig` 遍历所有 Secret，把该配置从每个集合中删掉；集合清空时同时删除该 Secret 的条目和 `watchedSecrets`。

`HandleSecretChange(name util.ClusterNamespacedName)` 的逻辑：

1. 用 `name.Namespace/name.Name` 拼 `secretKey`，**丢弃了 cluster**；
2. 不在 `watchedSecrets` 里直接 return；
3. `GetConfigsForSecret` 取配置列表，为空 return；
4. 打日志后调用 `xdsUpdater.ConfigUpdate(&istiomodel.PushRequest{Full: true, Reason: NewReasonStats(SecretTrigger)})`——**Full push，不填 `ConfigsUpdated`**。

由此可得：模板引用命中的 Secret 新增或更新会触发全量 xDS 推送，但推送粒度是整个网关；而多集群下不同集群的同名 Secret 共享同一依赖 key，任一集群的该 Secret 变化都会命中所有依赖它的配置。注意删除 Secret **不会**触发这个回调：Secret controller 没有注册 delete 回调，`CommonController` 遇到 NotFound 且 `removeHandler == nil` 时直接返回。

### 另一条回调：`ReflectSecretChanges` 在当前版本是空转

`IngressConfig.ReflectSecretChanges` 会先检查 `m.watchedSecretSet.Contains(clusterNamespacedName.String())`，命中才分别以 `auth-secret-change` 为 Reason 推 VirtualService 与 EnvoyFilter。但 `m.watchedSecretSet` 来自 `createWrapperConfigs` 里 `globalContext.WatchedSecrets`，而全仓搜索 `WatchedSecrets` 只有声明、初始化和赋值，**没有任何 parser 或 controller 向它写入**（`annotations.GlobalContext.WatchedSecrets` 在 v2.2.5 是空集合）。所以在 standalone（`KIngressConfig`）里这条分支恒不命中；在普通集群的 `IngressConfig` 里它更早就被第二次 `AddEventHandler` 覆盖，压根没有执行机会。两条路径下 Secret 变更都不会通过这条回调产生推送。数据面 SDS 是否自行响应 Secret 更新属于 Istio/Envoy fork 侧，见 Unverified。

## 四、凭据 URI：控制面只写引用，不读内容

### 1. Ingress TLS Secret

`pkg/ingress/kube/ingressv1/controller.go`（`ingress`、`kingress` 同构）在把 Ingress 规则转成 Gateway Server 时处理 `ingress.spec.tls`：

- 按 rule host 从 `ingress.TLS` 里用 `extractTLSSecretName` 匹配 Secret 名，Secret 命名空间默认取 Ingress 自己的命名空间；
- 匹配到 Secret 名后，若 `httpsCredentialConfig.FallbackForInvalidSecret` 为 true，会先查 Secret 是否存在；不存在（NotFound）时用 `httpsCredentialConfig.MatchSecretNameByDomain(rule.Host)` 从配置里取 fallback 名，并按 `cert.ParseTLSSecret` 解析可选命名空间（缺省回落到系统命名空间）；Secret 存在时仍用原 Secret 名和 Ingress 命名空间；
- 规则里没有匹配到 TLS 项时，只要有 `httpsCredentialConfig`，就直接按域名从其中取 Secret 名，命名空间走上面同样的解析；
- 最终写入 Gateway Server 的 `Tls`：

```go
Tls: &networking.ServerTLSSettings{
    Mode:           networking.ServerTLSSettings_SIMPLE,
    CredentialName: credentials.ToKubernetesIngressResource(c.options.RawClusterId, secretNamespace, secretName),
},
```

同一个 host 已有 HTTPS server 或有 passthrough 冲突时，不追加 server，只在 `IngressDomainCache.Invalid` 里记录 `DuplicatedTls` 事件。

`ToKubernetesIngressResource` 来自 pilot fork 的 `credentials` 包（主仓内无定义），主仓测试里它的形状是 `kubernetes-ingress://<cluster>/<namespace>/<name>`，例如 `kubernetes-ingress://ingress-v1__/wakanda/foo-com`。

### 2. 后端 TLS：`proxy-ssl-secret` 与 `auth-tls-secret`

- `upstreamtls.go` 解析 `higress.io/proxy-ssl-secret` 成 `namespace/name`（未写命名空间时由 `SplitNamespacedName` + 默认 Ingress 命名空间处理），`processMTLS` 写入：

```go
tls := &networking.ClientTLSSettings{
    Mode:           networking.ClientTLSSettings_MUTUAL,
    CredentialName: credentials.ToKubernetesIngressResource(config.RawClusterId, namespacedName.Namespace, namespacedName.Name),
}
```

它**不校验 Secret 是否存在**，也不读取 ca/cert/key；`proxy-ssl-server-name` / `proxy-ssl-name` 决定 `Sni`。完整语义见 [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md)。

- `downstreamtls.go` 解析 `higress.io/auth-tls-secret` 为 CA Secret（未写命名空间取 Ingress 命名空间），只设置 `MUTUAL` 模式与 `CASecretName`。`ApplyGateway` 时检查 CA Secret 必须与 Gateway Server 的 `CredentialName` 在同一命名空间，且名字等于服务端证书名或 `证书名 + "-cacert"`；不满足只打 error 日志、不改 Mode。`ssl-cipher`、TLS 版本等与 Secret 无关。
- `auth.go` 里的 `auth-type` / `auth-secret` 注解在 2.0 之后已不支持：parser 只打一条错误日志，提示改用 Wasm 插件（如 `basic-auth`），不会读取 Secret。

### 3. Gateway API：`certificateRefs`

Gateway API 的 TLS 转换在 `pkg/ingress/kube/gateway/istio/conversion.go` 的 `buildSecretReference`：

- 一次 `certificateRefs` 最多 2 个，超过报 `InvalidTLS`；
- 跨命名空间必须先过 `ReferenceGrant`（`grants.SecretAllowed`），否则报 `InvalidListenerRefNotPermitted`；
- 用 krt 集合取 Secret，若不存在报 `secret ... not found`；
- 用 `kubecreds.ExtractCertInfo` 取出 cert/key，再用 `tls.X509KeyPair` 校验证书对可解析，失败都报 `InvalidTLS`；
- 通过后返回 `creds.ToKubernetesGatewayResource(namespace, name)`，Golden 文件里形状为 `kubernetes-gateway://<namespace>/<name>`；
- 单证书写 `CredentialName`，两证书写 `CredentialNames`；`options` 里 `MUTUAL` / `OPTIONAL_MUTUAL` 改 Mode，`ISTIO_SIMPLE` 直接写 `builtin://`，`ISTIO_MUTUAL` 不写证书引用；
- `CACertificateRefs` 只允许一个，可引用 Secret 或 ConfigMap；跨命名空间同样要 ReferenceGrant；但解析出的 CA 凭据只校验后没有写入 `ServerTLSSettings`（源码里对应的 `CaCertCredentialName` 行被注释掉），只把 Mode 改为 `MUTUAL`。

与 Ingress 路径不同，Gateway API **在控制面就要求 Secret 存在且证书格式合法**，不会生成一个指向不存在 Secret 的 URI。

### 4. 数据面侧的共同点

两条凭据路径最终都只把 URI 写进 `ServerTLSSettings.CredentialName` 或 `ClientTLSSettings.CredentialName`，Secret 的证书/私钥内容不会出现在 Gateway 或 DestinationRule 的 spec 里。Secret 轮换后的加载由 Envoy 的 SDS 完成，控制面代码中没有读取并转发 TLS Secret 内容的逻辑。

## 五、排障对照表

| 现象 | 先核对 |
| :-- | :-- |
| Ingress 注解里的 `${secret.ns/name.key}` 变成 `secret-reference-refused` | 引用是否跨了 Ingress 自己的命名空间；短写是否被展开到了错误的 ns；Ingress 注解只允许本命名空间 Secret |
| Gateway API 路由/后端策略里出现 `secret-reference-refused` | 被 defuse 的对象里引用了其它命名空间；查看对应 kind 的 error 日志；只有 WasmPlugin、`higress-config` 派生的对象允许跨 ns |
| 改了 Secret，配置没有重新渲染 | 模板路径看该 Secret 是否在 `SecretConfigMgr` 的 `watchedSecrets`（即确实有配置用过它的某个 key）；普通集群里 `ReflectSecretChanges` 已被第二次 `AddEventHandler` 覆盖，只剩 `HandleSecretChange` 且只处理新增/更新；删除 Secret 不会触发回调；standalone 的 KIngress 只有空转的 `ReflectSecretChanges` |
| 模板替换后配置没生效、日志报 `failed to unmarshal substituted config` | Secret 值里是否含 JSON 特殊字符（引号、反斜杠、换行）；替换未做转义，反序列化失败时旧配置带占位符继续下发 |
| 多集群下模板取到别的集群的 Secret 值 | `getSecretValue` 遍历 `remoteIngressControllers` map 且引用不带 cluster；`SecretConfigMgr` 的 key 也只有 `namespace/name` |
| Secret 存在但报 `key ... not found` | 检查 `Secret.Data` 的键名是否完全一致；命中第一个存在该 Secret 的集群 key 缺失就直接返回错误，不会继续找别的集群 |
| `proxy-ssl-secret` 指了 Secret 但 mTLS 不工作 | 控制面不校验 Secret 是否存在，也不读内容；检查 Secret 名/命名空间、`kubernetes-ingress://` URI、以及上游协议与 Mode 是否被其它逻辑改回 HTTP |
| `auth-tls-secret` 配了但客户端证书校验没开 | CA Secret 必须与服务端证书同命名空间、且名为服务端证书名或 `证书名-cacert`；不满足只打日志不改 Mode |
| Gateway API Listener 报 `InvalidListenerRefNotPermitted` 或 `secret ... not found` | 跨命名空间是否缺 ReferenceGrant；Secret 是否在 Gateway 所在命名空间或授权命名空间；证书对是否合法 |
| `auth-secret` / `auth-type` 注解完全不生效 | 2.0 后已移除该注解解析，只打错误日志；改用 basic-auth 等 Wasm 插件 |

## Unverified

- `credentials.ToKubernetesIngressResource` / `ToKubernetesGatewayResource` 的完整实现位于 pilot fork 的 `istio.io/istio/pkg/config/credentials`，本仓 `istio/` 子模块为空；URI 形状来自主仓测试和 golden 文件，fork 内部对 URI 的解析与 SDS 加载未核对。
- 数据面 SDS 如何响应 Secret 的更新/删除（尤其是 Secret 内容变化但 URI 不变时是否热更新）、Ingress TLS Secret 变更是否由 fork 的 Secret 监听触发推送，未在 fork 源码中确认；本页只确认主仓注册的两个回调以及 `watchedSecretSet` 恒空的事实。
- `httpsCredentialConfig` 的来源 ConfigMap 名称与加载时机只看到 `GetConfigFromConfigmap` 与 `MatchSecretNameByDomain`，未在本页展开，其字段口径可能与 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md) 重叠。
- `DefuseSpecTemplates` 在 Gateway API 各对象（ListenerSet、BackendTLSPolicy 等）的调用覆盖是否遗漏某些路径，只核对了 `gateway_collection`、`route_collections`、`backend_policies` 三处调用。
- `ProcessConfig` 对 `EnvoyFilter` 的模板替换是否在所有场景下都符合预期（例如 configmap 派生的 EF 已经包含 `EXTENSION_CONFIG` 结构），只按 `List` 代码路径判断，未做运行时验证。

## Links

- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)
- [Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md)
- [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md)
- [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md)
- [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)

## References

- <higress-2.2.5>：`pkg/ingress/kube/secret/controller.go`
- <higress-2.2.5>：`pkg/ingress/config/secret_config_mgr.go`、`ingress_template.go`、`ingress_config.go`、`kingress_config.go`
- <higress-2.2.5>：`pkg/ingress/kube/util/template.go`
- <higress-2.2.5>：`pkg/ingress/kube/annotations/upstreamtls.go`、`downstreamtls.go`、`auth.go`
- <higress-2.2.5>：`pkg/ingress/kube/ingressv1/controller.go`、`ingress/controller.go`、`kingress/controller.go`
- <higress-2.2.5>：`pkg/ingress/kube/gateway/istio/conversion.go`、`gateway_collection.go`、`route_collections.go`、`backend_policies.go`
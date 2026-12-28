## Introduction

这一页回答一个很具体的问题：**你在 Ingress 里写的一条规则，是怎样变成 `VirtualService.Http` 里的一条 `HTTPRoute`，中途又在哪些地方被改写、合并或丢掉**。日常遇到"注解配了不生效""灰度流量比例不对""两条路由只活了一条"，根因基本都在这一层，而不是 Envoy 转发本身。

本文以 [higress-2.2.5] 的 `pkg/ingress/kube/ingressv1/controller.go`、`pkg/ingress/kube/common/tool.go`、`pkg/ingress/kube/annotations/canary.go` 与 `pkg/ingress/config/ingress_config.go` 为准。Gateway API 的 `HTTPRoute` 有独立分册（见 [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)），这里只讲经典 Ingress 这条线。前置的"一条配置如何被 pull 到 xDS"见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)，注解 Handler 的分工见 [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md)。

<div style="text-align: center;">

![Ingress 路由匹配与合并：五步转换](./img/higress-route-matching-merging.svg)

</div>

<p style="text-align: center;">图 1. Ingress 路由匹配与合并：五步转换：一条 Ingress 规则先成为 WrapperHTTPRoute，再过冲突判定、注解、灰度与排序，才进入 VirtualService。</p>

## 转换总览

`pkg/ingress/config/ingress_config.go` 的主循环不做"逐条互不干扰"的翻译，而是**先全部转换、再统一加工**：

1. 遍历 Ingress / Ingress v1beta1 / kingress 的配置，逐条调用 `ConvertHTTPRoute`；
2. 对每个 host 的每条 `HTTPRoute` 调用 `annotationHandler.ApplyRoute`；
3. 若普通配置数量大于 canary 配置数量，调用 `applyCanaryIngresses` 把灰度规则合进主路由；
4. 对每个 host 的每条路由调用 `normalizeWeightedCluster` 重算权重；
5. `ApplyDefaultBackend` 补默认后端，再过 `VirtualServiceHandler`、`applyAppRoot`、`applyInternalActiveRedirect`；
6. 最后按 host 对 `HTTPRoutes[host]` 调用 `SortHTTPRoutes`，**保持这个顺序** append 到 `vs.Http`。

顺序本身就是语义的一部分：冲突判定发生在注解和灰度之前，所以被丢弃的路由不会再有"加个注解救回来"的机会；排序在最后，所以灰度插入的位置只是中间态，最终仍由排序规则决定 Envoy 看到的匹配顺序。

## 第一步：Ingress 路径变成什么 PathType 和 Match

### PathType 判定

同一个 `ConvertHTTPRoute` 对每个 `path` 先取默认值 `ingress.PathTypePrefix`，再按以下分支落到 Higress 自己的四种 `PathType`（`pkg/ingress/kube/common/model.go`）：

| 输入 | `NeedRegexMatch` 为假 | `NeedRegexMatch` 为真且带 `higress.io/full-path-regex` | `NeedRegexMatch` 为真但没带 |
| :-- | :-- | :-- | :-- |
| `pathType: Exact` | `Exact`，`originPath` 原样 | `FullPathRegex` | `PrefixRegex` |
| `pathType: Prefix` | `Prefix`，`originPath` 去掉尾部 `/`（根路径 `/` 除外） | `FullPathRegex` | `PrefixRegex` |
| 未写 `pathType` | 按 `Prefix` 处理 | 同上 | 同上 |

`NeedRegexMatch` 不是"路径看起来像正则就算"，它的触发条件是**重写注解存在**且满足其一：重写目标非空且原 path 含正则元字符（`\ . + * ? ( ) | [ ] { } ^ $`）、重写目标里含 `$` 或 `\`、显式带 `higress.io/use-regex`、显式带 `higress.io/full-path-regex`。所以只写一条普通 `rewrite-path: /v2` 不会让 `/api/v1` 变成正则路径。

### 匹配条件生成

`generateHttpMatches` 按 `OriginPathType` 生成 Envoy 能理解的匹配：

- `Exact`：一条 exact 匹配。
- `PrefixRegex`：一条正则，字符串是 `path + ".*"`。
- `FullPathRegex`：一条正则，字符串是 `path + "$"`。源码没有加 `^`，依赖 Envoy 对 `safe_regex` 的整串匹配语义。
- `Prefix` 且 `originPath` 是 `/`：一条 prefix `/`，同时在该 host 的 wrapper VirtualService 上置 `ConfiguredDefaultBackend = true`——这是"已有根路径路由就不再追加 `spec.defaultBackend`"的开关。
- `Prefix` 且不是根路径：拆成**两条**匹配，先递归生成 exact `newPath`，再加一条 prefix `newPath + "/"`。因此 `Prefix /foo/` 归一成 `originPath=/foo`，最终在 VirtualService 里同时看到 exact `/foo` 与 prefix `/foo/`，而不是一条 `/foo` 前缀吃遍 `/foobar`。

一条 Ingress 规则因此可能对应多条 `HTTPRoute.Match`；后面 `SortHTTPRoutes` 比较"有没有 Match 约束"时，看的是这些条件里有没有 method / header / query，而不是 `Match` 切片是否为空。

### 路由名与规则键

每条路由用 `GenerateUniqueRouteName(defaultNs, route)` 生成唯一名：Ingress 位于系统命名空间（通常是 `higress-system`）时直接返回 Ingress 名，否则返回 `namespace/name`。这个名字是后续 EnvoyFilter 等模块挂载路由的锚点，`config` 里重算路由时不能假定它稳定不变。

冲突判定用的键分两级：

- **同一 Ingress 内**：`definedRules` 的键是 `PathFormat()`，即 `host + pathType + originPath`，**完全不看 header / method / query**。同一份 YAML 里两条同路径规则，即使一条带 `exact-match-header-foo`，另一条带 `exact-match-header-bar`，第二条也会被判重复。
- **跨 Ingress**：`createRuleKey` 在 `host + pathType + originPath` 之外，再拼入 `higress.io/match-method` 的值，以及所有 `match-header` / `match-pseudo-header` / `match-query` 注解的键值。pseudo-header 把名字拼成 `":"+name`；header 与 query 各自按键排序，段内用 `\n` 连接、每项 `key\tvalue`，段间用 `\n\n` 连接。也就是说，只有两侧 `match-*` 注解**键和值都完全一致**，才会被视为同一条规则；任何一边多一个 header 或少写一个 query，都会变成两条可以共存的路由。

## 第二步：重复路由去哪了

`ConvertHTTPRoute` 对每条候选路径产生一个事件：

- 同一 Ingress 内 `definedRules` 已命中，或跨 Ingress 的 `Route2Ingress` 里已有相同 `RuleKey`，事件是 `DuplicatedRoute`；
- 否则是 `Normal`，`Route2Ingress` 记下第一份归属，路由才被 append 进 `wrapperHttpRoutes`。

关键在"事件为 `DuplicatedRoute` 时仍把 builder 写进 `IngressRouteCache`，但不加入本次转换结果"。所以：

- 控制台/状态能看到重复路由的告警或事件；
- 但生成的 `VirtualService` 里**根本没有这条 route**，Envoy 也不会为它生成匹配；
- `Route2Ingress` 只在不存在或 `RuleKey` 变化时覆盖，相同 `RuleKey` 保留先到者——排障时不能按"后来的覆盖前面的"来猜。

这也解释了两类常见困惑：在同一个 Ingress 里靠不同 header 写两条路由不生效（应拆成两个 Ingress，且注解不同）；两个 Ingress 写相同路径和相同注解时只剩一条（最稳妥的办法是让它们的 `match-*` 注解至少有一项不同）。

## 第三步：注解落到单条路由

`annotationHandler.ApplyRoute` 在冲突判定之后、灰度合并之前执行。它拿到的是单条 `WrapperHTTPRoute`，完成重写、超时、重试、CORS、Header 增删、IP 白名单等路由级设置；哪些注解实现 `RouteHandler`、哪些只实现 `VirtualServiceHandler`，见 [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md) 与 [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)。

这个时点带来一个直接后果：**canary Ingress 自己不会走 `ApplyRoute`**。`ConvertHTTPRoute` 遇到带 `higress.io/canary: "true"` 的 Ingress 时只把它收进 `convertOptions.CanaryIngresses` 就返回，等主路由全部处理完，才由 `applyCanaryIngresses` 逐条调用 `ApplyCanaryIngress` 合并。因此 canary Ingress 上写的普通路由注解是否生效，取决于合并时是否从 base 复制以及它自己的 `headerControl` 实现了什么。

## 第四步：灰度合并与权重归一

### 宿主查找与模式选择

`ApplyCanaryIngress` 为 canary Ingress 的每个 path 构造候选 route，然后在 `HTTPRoutes[host]` 里找**第一条非 canary 且 `RuleKey` 与它相同**的现有路由作为 base。找不到就跳过——canary Ingress 的路径、host、`match-*` 注解必须与主 Ingress 严丝合缝，否则它不会报错，只是悄悄没有效果。

模式由 `CanaryKind` 决定：写了 `canary-by-header` 或 `canary-by-cookie` 就走 header 模式，否则走 weight 模式。两者同时写时 **header / cookie 优先，`canary-weight` 被忽略**。`canary.go` 的解析顺序也值得注意：`canary-by-header-value`、`canary-by-header-pattern`、`canary-by-cookie` 任一非空就提前 `return`，后面才解析 weight 与 weight-total。

### header / cookie 模式：复制一条新路由插在 base 后面

`ApplyByHeader` 的顺序是"先保留 canary 自己的后端，再整份复制 base，最后换回后端"：

1. `temp := canary.DeepCopy()` 暂存只有 canary 后端的副本；
2. 把 base 路由 `DeepCopyInto(canary)`，继承 base 的全部配置（重写、超时、重试等）；
3. `canary.Route = temp.Route` 换回 canary 后端；
4. 改写 canary 的每个 `Match` 的 `Headers`：

| canary 注解 | 生成的 header 匹配 |
| :-- | :-- |
| `canary-by-header: x-hi` | `x-hi` exact `always` |
| 再加 `canary-by-header-value: gray` | `x-hi` regex `always\|gray` |
| 再加 `canary-by-header-pattern: gray` | `x-hi` regex `.*gray.*`（子串语义） |
| `canary-by-cookie: gray` | 匹配名为 `cookie` 的 header，regex `^(.*?;\s*)?(gray=always)(;.*)?$`，cookie 模式只认 `always` |

5. 清空 `canary.Headers`，用 canary Ingress 自己的 `headerControl` 重新应用，并显式从 base 继承 `Auth` 配置；
6. 把 base 主 destination 与 base 的 `FallbackClusters` 追加到 canary 的 `Route[0].FallbackClusters`——canary 后端不可用时回退到 base；
7. 用 `append(routes[:pos+1], routes[pos:]...)` 把 canary 插到 base **紧后面**，重新生成唯一路由名并写入缓存。

这个模式不是"给 base 加一个匹配"，而是多出一条完整的 `HTTPRoute`。最终谁先被 Envoy 命中由后面的排序决定，而不是由这里的相邻位置决定。

### weight 模式：往 base 的 destination 列表追加一项

`ApplyByWeight` 不改 base 的 Match，也不新增路由：

1. base 若只有 1 个 destination，先把 base 路由级 `Headers` 下移到 `Route[0].Headers`——因为接下来 base 的 destination 列表会多出 canary，路由级 Header 若保留会被 canary 一起继承，所以必须收窄到原 destination 上；
2. 把 canary 的 destination 权重设成 `Canary.Weight`，append 到 base 的 `Route`；
3. 对 canary 路由单独应用 canary Ingress 的 `headerControl`，再下移其 Header；
4. 清空 canary destination 原有 fallback，再把 base 主 destination 的副本和 base 原 fallback 追加为它的 fallback；
5. `cache.Update(target)` 更新 base 路由。

`WeightTotal` 的来源有两处：转换阶段若 base 写了 `higress.io/destination` 权重配置（仅 `backend.resource` + McpBridge 场景会产出多目标，见 [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md)），就用 `destinationConfig.WeightSum`；否则在 `ApplyCanaryIngress` 里 target 的 `WeightTotal` 为 0 时用 canary 的 `WeightTotal` 补齐，而 canary 解析器的默认值固定是 100。

### 最后的归一：第一个 destination 吃余数

所有目的地都到齐后，`normalizeWeightedCluster` 才统一改权重：

```go
// 节选：索引 0 不参与求和，只负责补余数
var weightTotal int32
for idx, d := range route.HTTPRoute.Route {
    if idx == 0 { continue }
    weightTotal += d.Weight
}
if weightTotal < route.WeightTotal {
    weightTotal = route.WeightTotal
}
var sum int32
for idx, d := range route.HTTPRoute.Route {
    if idx == 0 { continue }
    d.Weight = int32(float32(d.Weight) / float32(weightTotal) * 100)
    sum += d.Weight
}
route.HTTPRoute.Route[0].Weight = 100 - sum
```

- **索引 0 不参与百分比计算**，它是补余项：`Weight = 100 - 其余各项截断后之和`。它不一定是"固定权重的主服务"，只是列表里排第一的目的地。
- 分母是 `max(除索引 0 外的原始权重和, route.WeightTotal)`。默认 `WeightTotal = 100`，所以主路由默认权重 100、canary 权重 30 时，canary = `30/100*100 = 30`，主路由 = 70。
- 计算用 `float32` 后向 `int32` 截断，没有四舍五入；余数全部丢给索引 0。多个目的地时（例如 base 自身经 `backend.resource` + `higress.io/destination` 配了多目标），索引 1 的 40 和各 canary 权重先按分母截断，索引 0 只拿 `100` 减去它们。
- 只有 1 个 destination 时直接写死 100，注解里显式写的权重不会保留。

## 第五步：SortHTTPRoutes 决定 Envoy 看到的顺序

`SortHTTPRoutes` 用 `sort.SliceStable`，比较器按以下优先级逐项决定，全部相等时返回 `false`（保持输入顺序）：

1. **默认后端恒最后**；**all-catch 路由也沉底**。all-catch 的定义是 `OriginPathType == Prefix`、`OriginPath == "/"`，且没有实际约束（无 header / query / method）。两者同时满足时保持相对顺序。
2. **PathType**：`Exact` 优先于其他；非 Exact 中 `Prefix` 优先于两类 Regex；`PrefixRegex` 与 `FullPathRegex` 之间不区分，稳定保持输入顺序。
3. **同 PathType 比 `OriginPath` 长度**：长者优先，所以 `/api/v2/` 排在 `/api/` 前。
4. **带实际 Match 约束的优先于只靠路径的**；都带时取 `Match[0]` 参与后续比较。
5. **method 正则长度**：两者都非零时，**短者优先**；只一方非零时，有 method 的优先。
6. **header 数量**多者优先；再比 **query 数量**多者优先；仍相同则保持稳定顺序。

单测集中在 `pkg/ingress/kube/common/tool_test.go`，覆盖 DefaultBackendLast、AllCatchLast、ExactBeforePrefix、LongerPathFirst、EmptyVsNonEmptyMatch 等情形。注意排序是**按 host 各自独立**做的，最终每个 host 一条 `VirtualService`，其 `Http` 顺序就是这里的排序结果；VS 名取自该 host 第一条 route 的 Ingress 命名空间/名字加清洗后的 host，`Gateways` 列表固定生成 `<cluster>-<cleanHost>` 与 `higressgateway-<cleanHost>` 两个转换名。

## 默认后端的插入规则

`ApplyDefaultBackend` 在排序前执行，分两种 host：

- 对通配 host `*`：若已有根路径 `Prefix /` 路由，则**替换**那条路由的内容为默认后端路由，不改位置；否则追加一条默认后端路由。
- 对其他 host：若该 host 没有根路径 `/` 路由（即 wrapper VS 上的 `ConfiguredDefaultBackend` 不为 true），则追加默认后端路由并置位；已有 `/` 时**不追加**，此时 `spec.defaultBackend` 在这条 host 的 `VirtualService` 里不会生效。

这也解释了为什么写一条 `path: /` 的 Ingress 会"吃掉"同名 host 上本来由 `spec.defaultBackend` 兜底的流量：不是默认后端被删了，而是源码看到根前缀就跳过了追加。

## 排障对照表

| 现象 | 先看哪里 |
| :-- | :-- |
| Ingress 写得没错，但 `VirtualService` 里没有这条路由 | 是否命中 `DuplicatedRoute`：同一 Ingress 里同 path 即使 header 不同也判重；跨 Ingress 要比较完整 `RuleKey` |
| 两条跨 Ingress 的同路径路由，只想要其中一条 | 两边 `match-*` 注解键值必须完全一致才会去重；要共存就让注解不同 |
| path 像正则却没按正则匹配 | `NeedRegexMatch` 未触发：普通 rewrite 路径不含元字符时，需要显式 `use-regex` 或 `full-path-regex` |
| canary 配了完全没效果 | canary Ingress 的 host、path、`match-*` 注解与 base 的 `RuleKey` 不一致；或它自己没设置 `canary: "true"` |
| header 灰度与 weight 同时写了，比例不起作用 | `CanaryKind` 优先 header / cookie，weight 被忽略 |
| 灰度流量比例和手算的不一样 | `normalizeWeightedCluster` 用 `100` 作分母（默认）且截断、首项吃余数；只有 1 个 destination 时权重恒为 100 |
| 某个前缀路由抢走了所有流量 | `SortHTTPRoutes`：长路径优先、Exact 优先于 Prefix、带 method/header/query 约束的优先于裸路径 |
| 配了 `spec.defaultBackend`，该 host 仍 404 或走别处 | 该 host 是否存在 `Prefix /` 路由：存在时源码跳过默认后端追加 |

## Unverified

- Envoy fork 中对 `safe_regex` 的整串匹配、header / query 与 path 的求值优先级以及路由重试回退的实际执行细节不在本仓基线内，本文只核对到 Higress 生成 `HTTPRoute` 的字段为止。
- `ingress`（networking v1beta1）与 `kingress` 控制器与本文逐行核对的 `ingressv1` 是平行实现，共享 `common` 与注解包，但未逐条比对其 PathType、冲突键和 canary 合并逻辑是否完全一致。
- Gateway API `HTTPRoute` 的路径匹配与路由合并未逐项对照本文的 Ingress 排序规则，可能由不同控制器代码路径处理，需以 [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md) 为准。
- 未在真实集群抓取 Envoy route config dump 实测多 destination 权重的最终百分比与回退行为，权重结论来自 `normalizeWeightedCluster` 与 `ApplyByWeight` 源码。

## Links

- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md)
- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Source Map](/docs/CS/Framework/Higress/Source_Map.md)
- [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)
- [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)

## References

- <higress-2.2.5>：`pkg/ingress/kube/ingressv1/controller.go`（`ConvertHTTPRoute`、`generateHttpMatches`、`ApplyCanaryIngress`、`createRuleKey`）
- <higress-2.2.5>：`pkg/ingress/kube/common/tool.go`（`SortHTTPRoutes`、`GenerateUniqueRouteName`）与 `pkg/ingress/kube/common/model.go`
- <higress-2.2.5>：`pkg/ingress/kube/annotations/canary.go`、`match.go`、`rewrite.go`、`annotations.go`
- <higress-2.2.5>：`pkg/ingress/config/ingress_config.go`（主转换循环、`normalizeWeightedCluster`、`applyCanaryIngresses`、`ApplyDefaultBackend`）
- Kubernetes Ingress 规范：`pathType` 的 Exact / Prefix 语义
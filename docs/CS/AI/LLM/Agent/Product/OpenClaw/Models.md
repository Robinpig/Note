> 版本基线：v2026.12.20（commit `23b5b23`）。事实源：`src/model-catalog/`（目录与定价）、`src/model-picker/`（会话选择）、`src/llm/`（流与限流）、`src/agents/failover/`（失败分类）、`packages/gateway-protocol/src/failover-reasons.ts`（原因枚举）。路径相对仓库根。

## Introduction

Models 这一层要回答三个不同的问题，混在一起读必然乱：

1. **有哪些模型？** —— 目录（catalog）。来源不是一份写死的表，而是「插件清单 + 远端目录」合并出来的视图。
2. **这次用哪个？** —— 选择（selection）。会话级覆盖、agent 默认、operator 默认三层。
3. **发出去失败了算什么？** —— 传输与失败（transport / failover）。失败必须归成 17 种原因之一。

三层的边界很硬：目录不知道谁在选，选择不关心怎么发，失败分类不改目录。它们之间只通过"模型引用"和"失败原因"两个窄接口相连。

## Architecture Map

<div style="text-align: center;">

![](./img/openclaw-models.svg)

</div>

<p style="text-align: center;">图 1. Models 三层：目录合并、会话选择、传输与失败分类；底部是 17 种失败原因。</p>

图里最该记住的是方向：**目录向右流，失败向左不回流**。失败原因不会改变"有哪些模型"，它只影响"下一次尝试走哪条路"。

## The Catalog: Plugin Manifests Plus a Remote Bundle

目录的构建入口是 `planEffectiveModelCatalogRows({ registry, config, … })`，它做三件事：

- **决定哪些 provider 可以贡献目录**：通过 `isProviderCatalogSourceAllowed({ provider, plugin, config })`。这条闸门的意思是——**provider 是插件，插件只能贡献自己那份目录**，配置可以把它关掉。
- **合并插件清单里的 `modelCatalog`**：每个 provider 插件的 manifest 可以声明 `providers`、`aliases`、`suppressions`、`discovery`、`runtimeAugment` 五块。`discovery` 表示"这个 provider 的模型列表要去问接口"，`runtimeAugment` 表示"运行时再补几条"。
- **叠加远端目录**：`getRemoteModelCatalogProviderOverlay(config, provider)` 只把远端目录里**该 provider 那一段**叠上去，不是整包替换。

远端目录的地址与生命周期在 `remote-config.ts`：

```ts
const DEFAULT_REMOTE_MODEL_CATALOG_URL = "https://catalog.openclaw.ai/models/v3/catalog.json";
const RETIRED_DEFAULT_REMOTE_MODEL_CATALOG_URLS = new Set([
  "https://catalog.openclaw.ai/models/v1/catalog.json",
  "https://catalog.openclaw.ai/models/v2/catalog.json",
]);
```

两处工程细节值得记：

- **刷新默认开启**（`config.models?.catalogRefresh?.enabled !== false`），可关；关掉后仍能用内置目录。
- **退役版本仍被认作"同一个源"**：`isRemoteCatalogSourceActive()` 在 URL 是默认值时，把 v1/v2 也算作 active。这样从旧版本升级上来的配置不会因为"源对不上"而重新拉一遍，也不会把旧快照当成第三方源丢弃。

合并的去重键是 `buildModelCatalogMergeKey`，格式就一行：

```ts
return `${normalizeProviderId(provider)}::${normalizeLowercaseStringOrEmpty(modelId)}`;
```

`provider::model` 这个键同时是**目录去重键**和**定价查询键**，一物两用避免了"目录里叫 A、计费里叫 a"的错位。同键不同内容不会被静默覆盖，而是进 `conflicts` 列表——冲突要被人看见。

还有一条容易被忽略的机制：**内置目录带时间戳**。`bundledCatalogGeneratedAt()` 从 `build-info.json` 读 `modelCatalogUpdatedAt`，用来判断"内置目录是哪天生成的"。它让"远端拉不到时内置目录有多旧"成为可观测事实，而不是猜。

**`suppressions` 是显式的**：`planManifestModelCatalogSuppressions()` 产出的压制条目会说明"这个模型被谁、为什么压掉"。查不到某个模型时，"被压制"和"根本不存在"是两种完全不同的结论。

## Pricing: Three Sources, One Policy

定价与目录放在一起，但它们是两件事：目录说"有什么"，定价说"多少钱"。`pricing.ts`（14 KB）与 `usage-pricing.ts`（11 KB）分工——前者算**目录价（估算）**，后者算**实际用量结算**。

价格来源有三种：

| 来源 | 含义 | 用在哪 |
| :--- | :--- | :--- |
| bundled cost | 插件清单/内置目录里的 `ModelCatalogCost` | 离线估算、兜底 |
| remote hosted | 远端目录给出的官方价 | 官方 provider |
| remote upstream | 远端目录给出的上游价 | 转售、聚合商 |

`ExternalPricingPolicy` 是这套东西的开关：

```ts
type ExternalPricingPolicy = {
  external: boolean;        // 这是外部来源的价
  authoritative: boolean;   // 这个价能不能覆盖内置价
  passthroughSources: readonly string[];  // 哪些来源是"透传"，不算自己的价
  priceAs?: string;         // 以谁的名义展示
};
```

`passthroughSources` 是最容易被忽略的一项：**通过第三方接入的模型，价格是上游的，不是本机的**。把它当自己的价展示，账单和界面就会互相打脸。`authoritative` 则决定覆盖关系——非权威来源只能补空缺，不能改已有价。

## Selection: Session Override Wins

模型引用形如 `provider/model`，选择有三层，优先级从高到低：

1. **会话 override**（`resolveSessionModelRef`）：用户在某个会话里显式换的模型；
2. **agent 默认**（`resolveDefaultModelForAgent`）：该 agent 配置里的主模型；
3. **operator 默认**（`resolveOperatorModelDefault`）：全局兜底。

会话级换模型走 `applySessionModelSelection()`（`src/model-picker/apply-session-model-selection.ts`，19 KB，是这一层最重的文件）。它做的事情远不止"改个字段"：

- **按事务字段集合提交**：`SESSION_MODEL_OVERRIDE_TRANSACTION_FIELDS` 定义这次变更涉及哪些字段，`sessionModelOverrideChangesApplied()` 判断是否真的落地。避免"改了一半"的会话。
- **粘性（sticky）**：`persistStickyModelSelectionBestEffort()` 尽力把这个选择持久化，失败不阻断本次请求——名字里的 `BestEffort` 就是承诺边界。
- **可见性策略**：`createModelVisibilityPolicy()` 决定这个会话能看到哪些模型；picker 的候选不是"目录全集"。
- **operator 授权**：`assertOperatorModelAllowed()` / `createOperatorModelSelectionAssertion()` 校验"这个人有权用这个模型"。目录里有 ≠ 你能用。
- **placement 校验**：`resolveWorkerPlacementRuntimeChangeError()` —— 模型换了，执行位置（本地/远端 worker）的能力可能不匹配，这里会拦住。
- **解绑条件**：`shouldClearSessionModelPin()` 决定什么时候该清掉固定的模型。

换模型不换 agent 是这个设计的核心承诺：**会话键不变、历史不断、只换后端**。这也是"模型可替换"在会话层的落点。

## Transport and Failover: Seventeen Reasons

传输层在 `src/llm/`：`stream.ts` 统一流式事件，provider 插件只负责"把请求发出去、把事件读回来"。真正的判断在 `src/agents/failover/`。

失败第一步是拿到 `FailoverSignal`：

```ts
export type FailoverSignal = { status?: number; retryAfterMs?: number; code?: string;
  errorType?: string; message?: string; … };
```

第二步是分类。`classify-core.ts` 的顺序是**结构化优先、文案兜底**：先看 HTTP status（`classifyFailoverClassificationFromHttpStatus`）、再看错误码（`classifyFailoverReasonFromCode`）、再看 `errorType`，最后才用消息模式匹配（`message-patterns.ts`、`provider-patterns.ts`）。这个顺序很重要——**文案会变，status 和 code 不会**。

第三步是落到 17 种原因之一（`packages/gateway-protocol/src/failover-reasons.ts`，跨进程共享同一份定义）：

| reason | 语义 | 恢复动作 |
| :--- | :--- | :--- |
| `auth` | 凭证失效 | 换凭证重试 |
| `auth_permanent` | 凭证被永久拒 | 换也没用，停在原地 |
| `format` | 请求格式被拒 | 修请求 |
| `rate_limit` | 限流 | 进闸门排队 |
| `overloaded` | 服务过载 | 进闸门排队 |
| `billing` | 计费/额度 | 提示用户，不重试 |
| `server_error` | 5xx | 可重试 |
| `route_unavailable` | 路由不通 | 换路由/换 provider |
| `timeout` | 超时 | 可重试 |
| `tls_certificate` | 证书问题 | 不重试，报错 |
| `context_overflow` | 上下文超窗 | 交给压缩 |
| `model_not_found` | 模型不存在 | 换模型 |
| `session_expired` | 会话过期 | 重建会话 |
| `empty_response` | 空响应 | 可重试 |
| `no_error_details` | 有错但无细节 | 保留原样 |
| `unclassified` | 归不进去 | 保留原文 |
| `unknown` | 完全未知 | 保留原文 |

`context_overflow` 有独立判定表（`context-overflow-tables.ts` 与 `packages/ai/src/utils/overflow.js` 的 `matchesContextOverflowMessage`），因为各家 provider 的"超窗"文案差异最大，不能靠单条正则。

插件可以自报原因：`normalizeProviderFailoverReason()` 接受 `{ reason, retryDelaysMs? }`，但**只接受白名单里的 17 种**，且 `retryDelaysMs` 必须是有限非负数。这条闸门保证了"插件不能发明新的失败类型"。

## The Rate-Limit Gate

`provider-rate-limit.ts`（16 KB）是一个**按 `provider|model` 分桶的异步闸门**，不是简单的 sleep：

- **优先级**：`priority: "interactive" | "background"`。交互请求排在后台任务前面，队列按 `order` 取。
- **等待上限**：`DEFAULT_MAX_RETRY_DELAY_MS = 60_000`——单次等待最多一分钟，超过就该换路而不是干等。
- **`retryAfterMs` 有证据来源**：`retry-evidence.ts` 里区分 `Retry-After` 头、组织级 TPM 证据（`hasOrganizationTpmRateLimitEvidence`）、共享限流证据（`hasSharedRateLimitEvidence`）。没有证据时不要瞎猜等待时间。
- **恢复期只放一个探针**：`Gate.probe` 有 `checking` / `shared` / `superseded` 三态。限流恢复的瞬间如果所有等待者一起打，会立刻再次触发限流；所以先放一个探针试探，成功后再放行队列。这就是图 1 里"恢复期只放一个探针"那句话的由来。

这套闸门和上面的 `rate_limit` / `overloaded` 分类是配套的：**分类告诉你要等，闸门负责怎么等**。

## What This Page Does Not Cover

- agent loop 怎么消费模型输出、怎么压缩上下文 → [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- provider 作为插件怎么注册、manifest 怎么写 → [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- 外部系统通过 `/v1/*` 用模型 → [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)

## Corrections

| 旧页断言 | 现基线（v2026.12.20） |
| :--- | :--- |
| 「模型目录是一张写死的表」 | 目录 = 插件 manifest 的 `modelCatalog` + 远端 bundle（`models/v3/catalog.json`）合并视图，刷新默认开启 |
| 「远端目录整包替换本地」 | `getRemoteModelCatalogProviderOverlay()` 只叠**该 provider 那一段**；退役的 v1/v2 URL 仍算「同一个源」 |
| 「同键冲突后者覆盖」 | 冲突进 `conflicts` 列表，**不静默覆盖**；去重键是 `provider::model`，与定价查询键同一个 |
| 「失败原因十几种、各家自定义」 | 跨进程共享的 17 种（`failover-reasons.ts`）；插件自报只能落在这 17 种白名单内 |
| 「限流就是 sleep 一会儿」 | 按 `provider\|model` 分桶的异步闸门，交互/后台两级优先级，单次等待上限 60 s，恢复期只放一个探针 |

## 读这一册要记住的三件事

1. **三层三问，边界很硬**：目录答「有哪些模型」、选择答「这次用哪个」、失败分类答「发出去坏了算什么」。它们只通过「模型引用」和「失败原因」两个窄接口相连，**失败不回流改目录**。
2. **选择以会话 override 最高**，且换模型不换 agent（会话键不变、历史不断）；但「目录里有」不等于「你能用」——还要过可见性策略、operator 授权与 placement 校验。
3. **分类顺序是结构化优先**：先 HTTP status、再错误码、再 `errorType`、最后才文案匹配；因为**文案会变，status 和 code 不会**。分类说「要等」，限流闸门负责「怎么等」。

## Links

- [OpenClaw 枢纽页](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [AiCore](/docs/CS/AI/LLM/Agent/Product/OpenClaw/AiCore.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md) / [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/model-catalog/index.ts` | `planEffectiveModelCatalogRows()` 与 provider 闸门 |
| `src/model-catalog/manifest-planner.ts` | 清单行归一、冲突、压制 |
| `src/model-catalog/remote-config.ts` | v3 目录地址、退役 v1/v2、刷新开关 |
| `src/model-catalog/remote-overlay.ts` | per-provider overlay |
| `src/model-catalog/pricing.ts`、`usage-pricing.ts` | 三源定价与用量结算 |
| `src/model-catalog/bundled-catalog-stamp.ts` | `build-info.json` 的 `modelCatalogUpdatedAt` |
| `packages/model-catalog-core/src/model-catalog-refs.ts` | `provider::model` 合并键 |
| `src/model-picker/apply-session-model-selection.ts` | 会话级换模型 |
| `src/llm/provider-rate-limit.ts` | 限流闸门与单探针 |
| `src/agents/failover/classify-core.ts`、`classification-rules.ts` | 分类顺序 |
| `packages/gateway-protocol/src/failover-reasons.ts` | 17 种原因 |

## References

- [OpenClaw 官方文档：Providers（107 篇 provider 说明）](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/providers)
- [RFC 9110 §10.2.3 Retry-After（`retryAfterMs` 的协议来源）](https://www.rfc-editor.org/rfc/rfc9110)
- [OpenAI rate limits 指南（TPM/RPM 与组织级限流证据）](https://platform.openai.com/docs/guides/rate-limits)
- [Anthropic rate limits 文档（组织级 TPM 证据的另一家实现）](https://docs.anthropic.com/en/api/rate-limits)
- [OpenRouter 模型目录（第三方聚合与 passthrough 定价的现实例子）](https://openrouter.ai/docs/overview)
- [Amazon Bedrock 跨区域推理（`route_unavailable` 一类故障的现实来源）](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)

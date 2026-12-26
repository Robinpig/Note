## Introduction

`src/model-catalog/` 17 个非测试源文件、`src/model-picker/` 2 个。前者回答"有哪些模型、多少钱"，后者回答"用户选了其中一个之后，会话里要改哪些东西"。

这两个目录合起来讲，是因为它们被同一件事绑住：**catalog 不是静态清单，而是每次读都可能不一样的规划结果**。三个输入叠在一起——

| 输入 | 形态 | 谁改得动 |
| :--- | :--- | :--- |
| 插件 manifest 声明的模型 | 编译进扩展的静态表 | 扩展作者（发版） |
| 远端目录 overlay | 运行时拉取的 JSON，按 provider 覆盖 | 目录服务方（随时） |
| 定价上下文 | 价格表 + 使用量折算 | 价格源（随时） |

一个 provider 叫 `anthropic`，三者可能同时谈它：manifest 说它有 3 个模型、远端 overlay 说第 2 个已下线、价格表说第 1 个涨了价。**规划器（planner）就是那个把三份说法合成一份的地方**。

## Mental Model

### The Catalog Is Planned, Not Loaded

```ts
export function planEffectiveModelCatalogRows(params: {
  registry: ...;
  config: OpenClawConfig;
  providerFilter?: string;
  providerFilters?: readonly string[];
  mergeKeyFilter?: ReadonlySet<string>;
  selection?: "static";
}) {
  return planManifestModelCatalogRows({
    registry: params.registry,
    includeProvider: (provider, plugin) =>
      isProviderCatalogSourceAllowed({ provider, plugin, config: params.config }),
    ...(params.providerFilter ? { providerFilter: params.providerFilter } : {}),
    ...
    resolveRemoteProvider: (provider) =>
      getRemoteModelCatalogProviderOverlay(params.config, provider),
```

三个参数各自对应一类调用者：

- **`includeProvider`**：由 `isProviderCatalogSourceAllowed` 决定"这个 provider 的目录源在这个配置下算不算数"。关掉的 provider 连价格都不该出现在列表里。
- **`providerFilter` / `providerFilters`**：单值过滤给"查一个 provider"，多值给"查几个"，`mergeKeyFilter` 更细——**按合并键过滤**，因为同一模型可能来自两个源、只有合并后的那一行才是真的。
- **`resolveRemoteProvider`**：把远端 overlay 注入规划过程。注意它是**回调**而不是数据：规划器按需取，不把所有 overlay 一次载入内存。

`planManifestModelCatalogSuppressions` 单独导出，说明"压制（suppression）"是一等公民：一条远端声明可以让 manifest 里的某个模型**从列表里消失**（下线），这类记录与"新增模型"是两件事，不能混在同一张表里。

### Remote Catalog Is Snapshot Plus Release, Not Fetch and Use

```ts
export type RemoteCatalogPublicationResult = "published" | "unchanged" | "superseded";
```

三个结果覆盖了发布竞态：

- `published`：新一代生效；
- `unchanged`：内容与当前一致，不触发任何下游刷新；
- `superseded`：**这次发布基于的上一代已经不是当前代**——有人先发布了更新的，所以这次被丢弃。

启动快照的发布就是这个语义：

```ts
export function publishRemoteModelCatalogSnapshot(
  catalog: ActiveRemoteModelCatalog,
  previous: ActiveRemoteModelCatalog | null,
): boolean {
  if (captureRemoteModelCatalogStartupSnapshot() !== previous) {
    return false;
  }
  publishRemoteModelCatalogStartupPublication(catalog);
  return true;
}
```

先比"当前快照还是不是我读到的那一份"，是才写。否则返回 `false`——**启动期两次刷新撞车时，先完成者生效，后完成者不覆盖**。

### Snapshots Are Isolated by AsyncContext and Can Go Invisible

```ts
const remoteCatalogScope = new AsyncContext<{ catalog: ActiveRemoteModelCatalog | null }>(...)

export function withRemoteModelCatalogSnapshot<T>(...)
export function runOutsideRemoteModelCatalogSnapshot<T>(run: () => T): T
```

`withRemoteModelCatalogSnapshot` 在某段异步调用里替换"当前看到的目录"，`runOutsideRemoteModelCatalogSnapshot` 则让一段代码**看不到任何 overlay**。

后者的用途很具体：有些代码路径必须读"纯 manifest 目录"（比如诊断、或对 overlay 自身的校验），如果它拿到了叠加结果，就会得出"远端说自己是存在的"这种循环结论。

### Applying Also Requires the Source Still Being Valid

```ts
export function getActiveRemoteModelCatalog(config: OpenClawConfig): ActiveRemoteModelCatalog | undefined {
  if (!isRemoteModelCatalogRefreshEnabled(config)) {
    return undefined;
  }
  const scoped = remoteCatalogScope.getStore();
  const snapshot = scoped !== undefined ? scoped.catalog : captureRemoteModelCatalogStartupSnapshot();
  return snapshot && isRemoteCatalogSourceActive(config, snapshot.sourceUrl) ? snapshot : undefined;
}
```

两道门：**刷新开关**（配置决定要不要用远端目录）、**源仍然有效**（`isRemoteCatalogSourceActive(config, snapshot.sourceUrl)`——用户可能改了目录 URL，那旧快照就作废，即使它还在内存里）。

`getRemoteModelCatalogProviderOverlay` 也据此取 overlay，并按 `normalizeProviderId` 归一 provider 名——`Anthropic` 与 `anthropic` 是同一个 provider。

### Pricing Is a Context, Cached per config

```ts
const pricingContextByConfig = new WeakMap<...>();

export async function prepareModelPricingContext(...)
export function resolveModelPricing(...)
export function modelCatalogPricingFingerprint(context: PricingContext): string
export function hasKnownPricing(pricing: PricingValue): boolean
```

`WeakMap` 以 config 为键：配置对象换了，缓存自然失效（不需要手工清）。`modelCatalogPricingFingerprint` 给出一个可比对的指纹，用于"价格变了吗"这类判断——比如判断是否需要刷新货币/单位展示。

`hasKnownPricing` 单独存在，是因为"未知价格"与"价格为零"必须分开：免费模型的开销是 0，缺价模型的开销是**不知道**，把两者合并会让成本报表悄悄偏乐观。

<div style="text-align: center;">

![](./img/openclaw-model-catalog.svg)

</div>

<p style="text-align: center;">图 1. 目录的三份输入如何合成一行：左为 manifest 规划（含压制与过滤），中为远端 overlay 的快照 / 发布三态 / 作用域隔离，右为定价上下文与"未知≠免费"，底部是一次模型切换要过的关卡。</p>

## Picker: What Switching a Model Touches

`applySessionModelSelection` 19 KB，做的是"把选中的模型落到会话上"。看它的 import 清单就知道这不是一次赋值：

| 关卡 | 涉及 | 不过会怎样 |
| :--- | :--- | :--- |
| 操作者权限 | `assertOperatorModelAllowed`、`createOperatorModelSelectionAssertion` | 非 owner 不能把会话切到受限模型 |
| 可见性策略 | `createModelVisibilityPolicy` | 列表里看不到的模型不能被选中 |
| 凭证兼容 | `prepareAuthProfileProvider`、`applyModelOverrideWithAuthProfileCompatibility` | 换模型可能连带换 auth profile，不兼容就要拒 |
| 执行体放置 | `resolveWorkerPlacementCapabilities`、`prepareWorkerPlacementSessionRuntime` | 目标模型可能只在某些 worker 上可用 |
| 会话锁 | `isModelSelectionLocked` / `MODEL_SELECTION_LOCKED_MESSAGE` | 锁定期间不改 |
| 粘性选择 | `persistStickyModelSelectionBestEffort` | 记住"这个会话用它"，但是**尽力而为** |
| 会话快照事务 | `SESSION_MODEL_OVERRIDE_TRANSACTION_FIELDS`、`sessionModelOverrideChangesApplied`、`adoptPersistedSessionSnapshot` | 多字段一起改，判断"到底改成了没有" |
| 后续工作 | `triggerSessionPatchHook`、`refreshQueuedFollowupSession`、`enqueueSystemEvent` | 排队中的 followup 要按新模型重算，并通知订阅者 |

两点值得强调：

- **`NO_MODEL_CONFIGURED_MESSAGE` 是一个具名常量**，不是临时字符串。没有可用模型是最常见的失败态，它必须能被稳定识别（UI 提示、测试断言都靠它）。
- **粘性选择是 best-effort**：切换本身可以成功而"记住"失败（存储不可写）。这两件事分开报，用户才不会因为写盘失败而以为模型没切。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 模型目录是一张静态表 | 是规划结果：manifest + 远端 overlay + 定价，按配置与过滤条件现算 |
| 远端 overlay 拉到就生效 | 要先过"刷新开关"与"源仍有效"两道门；旧 URL 的快照直接作废 |
| 发布新目录总是成功 | 三态：`published` / `unchanged` / `superseded`；基于旧一代的发布被丢弃 |
| 远端只能加模型 | 也能压制（`planManifestModelCatalogSuppressions`），下线与新增是两类记录 |
| 诊断读到的目录就是生效目录 | 可用 `runOutsideRemoteModelCatalogSnapshot` 读纯 manifest 视图 |
| 价格没有就是 0 | `hasKnownPricing` 区分"未知"与"免费"，避免成本报表偏乐观 |
| provider 名大小写敏感 | `normalizeProviderId` 归一后再查 overlay |
| 切模型就是改一个字段 | 权限 / 可见性 / 凭证 / worker 放置 / 会话锁 / 粘性持久化 / 快照事务 / 后续队列，八道 |
| 切换成功等于记住成功 | 粘性是 best-effort，两者分开报 |

## 读这一册要记住的三件事
1. **目录是合成物**：manifest 声明 + 远端 overlay + 定价，三者叠加后的那一行才是"有效模型"；压制与新增分开记录。
2. **远端目录靠快照发布治理**：`published` / `unchanged` / `superseded` 三态 + 启动期"世代未变才写"，避免旧数据盖新数据。
3. **切换模型是一次跨子系统事务**：权限、可见性、凭证、执行体、会话锁、粘性、快照字段、后续队列，任何一处不过都不该半途生效。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md)
- [Decisions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Decisions.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Flows](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Flows.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Model catalog docs](https://docs.openclaw.ai/models/catalog)
- [Pricing and usage](https://docs.openclaw.ai/models/pricing)

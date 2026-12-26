## Introduction

`src/decisions/` 30 个非测试源文件（共 43 个），提供的是一份**与"对话"平行的模型用法**：不是让模型写一段话，而是给它一份材料（state）和一组结构化问题（questions），要它回一批**可计算的答案**——带概率的选项、带分布的评分、带真值的布尔判断。

它存在的理由是三种常见需求都不适合用对话做：

| 需求 | 对话的问题 | decisions 的做法 |
| :--- | :--- | :--- |
| 从 N 个候选里挑一个 | 输出是散文，要再解析 | `choice` + 全分布 `probabilities` |
| 给一条内容打分 | 长度不可控、尺度不稳定 | `score` + 0..1 归一分布 |
| 是/否 + 有多确定 | 只有结论、没有置信 | `boolean` + `probabilityTrue` |

于是一批调用方（插件、路由、内容判定）不必各自发明 prompt 与解析器，只声明"我要问什么"，由这一层负责**能力协商、熔断、并发、超时、计费、版本兼容**。

## Mental Model

### The Shape of One Call Is Fixed

```
batch{state, questions} ──能力协商──▶ provider.evaluate ──▶ outcome{ok|unavailable}
                                        │                      │
                                        ├ provenance{providerId, rubricVersion, runtimeGeneration}
                                        └ usage{inputTokens, outputTokens, costUsd?, units?}
```

`outcome` 只有两种：**成功**（带结果与出处）或**不可用**（带原因）。没有第三种"部分成功"——因为一个 batch 里多个问题若只答了一半，调用方没法用。

`unavailable` 的原因是封闭枚举（`UnavailableReason`）：

```ts
export type UnavailableReason =
  | ProviderFailureReason
  | "disabled" | "not-configured" | "retiring"
  | "overloaded" | "circuit-open" | "deadline";
```

这七类各对应一个可行动的处置：`disabled` / `not-configured` 是配置问题，`retiring` 是**正在下线，换一个**，`overloaded` 是**现在太挤，稍后再来**，`circuit-open` 是**连续失败，冷却中**，`deadline` 是**这次超时了**。调用方不需要读日志就能决定"重试、换路、还是报配置错"。

<div style="text-align: center;">

![](./img/openclaw-decisions.svg)

</div>

<p style="text-align: center;">图 1. 一次决策调用：左为输入契约（state 六种模态、问题类型与答案形状），中为能力协商三层过滤，右为 host 的准入链（就绪 → 熔断 → 并发 → 半开试探 → 超时预算）与熔断计数器的例外清单。</p>

## The Contract

### Input: One Dossier Plus a Set of Questions

```ts
export type DecisionQuestion =
  | { readonly type: "choice"; readonly instructions?: DecisionEntry;
      readonly criteria: Readonly<Record<string, DecisionEntry>>; }
  | { readonly type: "score"; readonly instructions?: DecisionEntry;
      readonly criteria: readonly DecisionEntry[]; }
  | { readonly type: "boolean"; readonly instructions?: DecisionEntry;
      readonly criteria?: { readonly true?: DecisionEntry; readonly false?: DecisionEntry } | null; };
```

三种问题类型的差别在**选项怎么给**：

- `choice` 的 `criteria` 是**字典**（id → 描述），答案里的 `probabilities` 也用同一批 id 做键；
- `score` 的 `criteria` 是**数组**（按刻度顺序），答案里的 `probabilities` 是同长度数组；
- `boolean` 的 `criteria` 是**可选的**（true / false 各自的含义）。不填也能问，但有些模型要求两侧都给（见下文的 `requiresCriteria`）。

`criteria` 的每一项是 `DecisionEntry`——任意 JSON 值（字符串、对象、数组都行）。这让"选项描述"可以是一段文字，也可以是一组结构化特征（"价格 12、库存 3、评分 4.6"），由 provider 决定怎么进 prompt。

V2 在此基础上加了四种：

| 类型 | 要什么 | 答什么 |
| :--- | :--- | :--- |
| `sort` | 无 criteria（对 `list` 型 state 的 items 排序） | `order: string[]` |
| `tags` | criteria 字典（标签集） | `tags[{id, probability?, applies}]` |
| `box` | `instructions`（必填） | `box{top, bottom, left, right}` |
| （v2 的 state） | `text` / `json` / `image` / `audio` / `video` / `document` / `list` | — |

`box` 是给视觉定位用的：在图片上标一个矩形。它要求 `instructions` **必填**——"标出你想标的"不是指令，模型无从下手。

### Output: Probability Is the Star

```ts
export type DecisionAnswer =
  | { readonly type: "choice"; readonly choice: string;
      readonly probabilities: Readonly<Record<string, number>>;
      readonly confidence?: number; }
  | { readonly type: "score"; readonly score: number;
      readonly probabilities: readonly number[];
      readonly confidence?: number; }
  | { readonly type: "boolean"; readonly probabilityTrue: number; };
```

三个设计取向：

1. **`probabilities` 是必填的**（v1）。只要一个标签、不要分布的用法会丢掉这一类接口最值钱的部分：调用方可以据此做**阈值**（>0.7 才自动执行，否则转人工），而这正是"决策"与"生成"的分界。
2. **`choice` 与 `probabilities` 是两份信息**：`choice` 是模型的最终选择，`probabilities` 是它对所有选项的分配。两者可能不一致（最高概率不在 `choice` 上），这时调用方可以按自己的策略裁决。
3. `confidence` 是**可选的二阶量**：模型对这个答案整体的把握。它和 `probabilities` 不冗余——分布可以很平（每个 0.3）但模型仍可能声称"高置信"。

V2 放宽了几处，因为真实 provider 不一定都给得出：

```ts
| { readonly type: "choice"; readonly choice: string | null;
    readonly probabilities?: Readonly<Record<string, number>>;
    readonly probability?: number | null;
    readonly confidence?: number | null; }
```

`choice: null` 是"我一个都不选"，`probabilities` 变成可选，另加单点 `probability`。`boolean` 也允许只给 `answer` 或只给 `probabilityTrue` 二选一。

V2 还多了一种答案：**错误也是答案**。

```ts
| { readonly type: "error";
    readonly code: "unsupported-input" | "invalid-input" | "provider-error";
    readonly providerCode?: string; }
```

这解决一个实际问题：一个 batch 里十条问题，第八条的材料 provider 处理不了。整体 `unavailable` 会让前七条白跑；让它抛错会让调用方拿不到任何结果。把它作为**该问题的答案**返回，其余照常，调用方按 `code` 决定这十条里哪几条要换路。

## Capability Negotiation

决策对模型的要求比对话高得多：要声明"我能做决策"、要支持这种输入模态、要支持这种问题类型、还要受选项数量区间约束。三层过滤按代价从低到高排：

### Layer One: Requirements and Routing

```ts
export function supportsDecisionRequirements(
  { capabilities, route }: AgentProfileV2Requirements,
  facts?: DecisionRouteFacts,
): boolean {
  if (capabilities?.some((capability) => capability !== "decision")) {
    return false;
  }
  if (!route) {
    return true;
  }
  if (!facts || route.credentialKinds !== undefined) {
    return false;
  }
```

三点值得注意：

- `capabilities` 里**出现任何非 decision 的能力就整体不合格**（`some(c => c !== "decision")`）。这不是笔误：一个 agent profile 声明了 `["decision", "chat"]` 意味着它期望两种用法，而 decisions 这条路径只认单一用途的 profile。
- **`route.credentialKinds` 被显式拒绝**：这条路由要按凭证种类分流，而决策调用只带一种凭证语义，匹配不上就意味着"你以为走的是这条路，实际走的是另一条"。
- `endpointClasses` 里出现 `invalid` / `default` 时判不合格——决策不能落在"没识别出来的端点"上。

### Layer Two: Modality

```ts
export function supportsDecisionStateType(capability, type: DecisionBatchV2["state"]["type"]): boolean {
  if (type === "audio" || type === "video" || type === "document") {
    return capability.mediaInput?.[type] === true;
  }
  return capability.input.includes(type === "json" || type === "list" ? "text" : type);
}
```

`json` 与 `list` 都归到 `text` 能力上：它们进 prompt 时就是序列化后的文本，不需要模型有"读 JSON"这种特殊能力。媒体则相反，必须逐项声明。

### Layer Three: Question Shape and Quotas

```ts
if (batch.state.type === "image" && capability.limits?.image) {
  const image = capability.limits.image;
  const [prefix, payload = ""] = batch.state.dataUri.split(",", 2);
  const mime = prefix?.slice(5).split(";", 1)[0];
  if (!image.mimeTypes.some((allowed) => allowed === mime) ||
      Buffer.byteLength(payload, "base64") > image.maxBytes) {
    return false;
  }
}
```

这里做了两件容易被跳过的事：**从 data URI 里解出 MIME 与解码后字节数**，再和 provider 声明的白名单与上限比。只判 `dataUri` 前缀存在是不够的——`data:image/webp` 与 `data:image/png` 对某些 provider 是两个世界，而 base64 长度乘 3/4 才是真正的字节数。

选项数量的判定按类型取不同来源：

```ts
const count =
  question.type === "choice" || question.type === "tags"
    ? Object.keys(question.criteria).length
    : question.type === "score"
      ? question.criteria.length
      : question.type === "sort" && batch.state.type === "list"
        ? batch.state.items.length
        : undefined;
```

`choice` / `tags` 数键、`score` 数数组长度、`sort` 数 state 里的条目数——**问题本身的规模取决于它引用的材料**，这一条只能在协商层算。

`boolean` 有一条特殊约束：

```ts
if (question.type === "boolean" && kind.requiresCriteria &&
    (question.criteria?.true == null || question.criteria.false == null)) {
  return false;
}
```

有的 provider 要求 true/false 两侧都有描述（否则它无法区分"判断什么"与"判断成立意味着什么"）。协商层据此拒绝，而不是让请求发出去再拿一个坏结果。

`reasoning: "on"` 时还要过 `capability.reasoning.questionTypes`——**开启推理会缩小可问的问题类型**，因为推理链对某些任务（比如纯排序）没有增益，provider 会直接不支持。

## The Host

### One provider, One host, One Health Record

```ts
type Health = {
  id: string;
  secretRevision: number;
  config: PluginEntryConfig | undefined;
  failures: number;
  openUntil: number;
  trial: boolean;
  lastSuccessAt?: number;
};
```

`generation(config)` 决定"这份健康记录还算不算数"：

```ts
if (!this.health ||
    this.health.secretRevision !== secretRevision ||
    !isDeepStrictEqual(this.health.config, providerConfig)) {
  this.health = { id: randomUUID(), secretRevision, config: providerConfig,
                  failures: 0, openUntil: 0, trial: false };
}
```

**密钥轮换或插件配置变更 = 换一代**：`failures` 与 `openUntil` 一起清零。理由很实际——如果熔断是因为旧凭证失效，换了新凭证还继续关着，用户会以为"配好了也没用"。`id` 是每代一个 UUID，它会进结果的 `provenance.runtimeGeneration`，所以任何一份输出都能追溯到"哪一代运行时、在什么配置下产出的"。

### Admission: Six Checks in a Fixed Order

```ts
if (instance.runInRegistry(registry, () => this.ready()) === false) {
  return this.unavailable("credentials-unavailable");
}
if (health.openUntil > performance.now() || health.trial) {
  return this.unavailable("circuit-open");
}
const limit = options.priority === "optional" ? MAX_CONCURRENT - 1 : MAX_CONCURRENT;
if (this.pending.size >= limit) {
  return this.unavailable("overloaded");
}
const halfOpen = health.openUntil > 0;
if (halfOpen) {
  health.trial = true;
}
```

顺序本身就是语义：

1. **就绪**（`ready()`）先判——凭证都没有，谈熔断与并发都没意义。
2. **熔断**再判——冷却期内不该占用并发额度。
3. **并发**最后判，且 `optional` 优先级只给 `MAX_CONCURRENT - 1`（4 → 3）：**可选的决策请求永远给必需的留一个位置**。这条规则让"降级用的批量判定"不会把"必须完成的判定"挤死。
4. **半开**：熔断到期后不直接放开，而是置 `trial = true` 只放**一个**请求进去试探。成功（下文清零）才恢复正常，失败继续保持关闭。

常量：`MAX_CONCURRENT = 4`、`COOLDOWN_MS = 10_000`、`MAX_RETRY_AFTER_MS = 60_000`。

### The Timeout Budget Is a Hard Ceiling

```ts
const started = performance.now();
const budget = Math.min(options.timeoutMs, 30_000);
const deadlineMonotonicMs = started + budget;
const timer = setTimeout(() => controller.abort("decision-deadline"), budget);
```

调用方可以要求更短的超时，但**不能超过 30 秒**。用 `performance.now()` 而不是 `Date.now()`：系统时间被 NTP 校正时，单调时钟不会把"还剩 2 秒"算成"已超时 3 分钟"。

`AbortSignal.any([options.signal, controller.signal])` 把外部取消与本地超时合成一个信号——provider 只看到一个 signal，不必知道是哪种原因取消的。

### Which Failures Do Not Count

```ts
private fail(health: Health, reason: ProviderFailureReason, retryAfterMs?: number): void {
  if (reason === "authentication" || reason === "unsupported-input" ||
      reason === "credentials-unavailable") {
    return;
  }
  health.failures++;
  const retryAfter = ...;
  if (health.failures >= 3 || retryAfter > 0) {
    health.openUntil = performance.now() + Math.max(COOLDOWN_MS, retryAfter);
  }
}
```

三类**不计入熔断**：`authentication`（凭证错）、`unsupported-input`（这种输入它做不了）、`credentials-unavailable`（没凭证）。它们都不是"provider 不稳定"，重试一百次也一样，计进熔断只会让**配置错误伪装成服务故障**——用户看到"熔断中"，去查网络，其实只是密钥过期。

真正计数的是 `rate-limited` / `transport` / `invalid-response` 这三类"可能过一会儿就好了"的。阈值是**连续 3 次**或**任何一次带 `retryAfter`**；冷却取 `max(10 秒, retryAfter)`，`retryAfter` 最多认 60 秒（防止 provider 说"等一小时"把熔断锁死）。

### Hot Reload Waits for In-Flight Requests

```ts
pauseForReload(changedConsumerIds: ReadonlySet<string> = new Set()) {
  const token = {};
  this.reloadPause = token;
  for (const [controller, request] of this.pending) {
    controller.abort(
      request.consumerId !== undefined && changedConsumerIds.has(request.consumerId)
        ? new DecisionConsumerClosedError()
        : "decision-provider-retired",
    );
  }
```

重载期间行为分两种，取决于**请求的发起者是不是这次变更涉及的那个消费者**：

- 消费者自己被改了 → `DecisionConsumerClosedError`（明确告诉它"你的权限已关"，不要重试）；
- 其它消费者 → `"decision-provider-retired"`（provider 换代，重试合理）。

`resume()` 之前要 `assertResumable()` 逐项确认：

```ts
const assertResumable = () => {
  const instance = getPluginInstance(this.record);
  if (this.reloadPause !== token || this.retired || this.pending.size > 0 ||
      !instance?.acceptingCalls || instance.owner?.revoked ||
      instance.lifecycle.signal.aborted) {
    throw new Error("Decision reload admission cannot safely resume.");
  }
};
```

六项里最容易被忽略的是 `this.pending.size > 0`：**在飞请求必须真的结束**（不是"被 abort 了"，而是"abort 之后 finally 都跑完了"），否则重载后的新一代会和旧一代的收尾写操作撞在一起。`resume` 成功后还会把 `health.id` 换成新 UUID、`trial` 置假——新一代从干净状态开始。

## Compatibility

v1 与 v2 不是两套实现，而是同一套实现的两个语言层：

```ts
decisionBatchV1ToV2, decisionBatchV2ToV1, decisionResultV1ToV2, decisionResultV2ToV1
```

四个方向都要，因为两个方向都会出现：老调用方发 v1 batch 给 v2 provider（进），v2 provider 的答案要交回老调用方（出）。这类互转最容易出的错是**信息丢失不对称**——v2 的 `error` 答案转回 v1 时没有对应形状，只能降级成 `unavailable`，这一点在 `compatibility.ts` 里是显式的。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| decisions 是"让模型回答问卷"的薄封装 | 还包含能力协商三层、熔断半开、并发优先级、30 s 硬顶、计费与出处追踪 |
| `probabilities` 可有可无 | v1 必填（choice/score 都是）；v2 才允许只给单点或只给答案 |
| 一个 batch 只能整体成功或整体失败 | v2 允许单条问题返回 `error` 答案，其余照常 |
| 失败都计入熔断 | `authentication` / `unsupported-input` / `credentials-unavailable` 不计；计算数的只有 rate-limited / transport / invalid-response |
| 熔断到期即恢复 | 到期只进半开：`trial` 放一个试探请求，成功才清零 |
| 并发上限对所有人一样 | `priority: "optional"` 少一个名额（4 → 3），给必需请求留位 |
| 超时按调用方给的算 | `min(timeoutMs, 30_000)`，且用单调时钟 |
| 换了密钥熔断仍继续 | `generation()` 在 secretRevision 或插件配置变化时重置 failures / openUntil |
| 重载只需 abort 在飞请求 | 还要 `assertResumable` 六项（含 pending 真正清空、实例仍接受调用、owner 未撤销、lifecycle 未 abort） |
| 所有 abort 都该让调用方重试 | 消费者自身被改 → `DecisionConsumerClosedError`（不该重试）；provider 换代 → `retired`（重试合理） |
| 声明多种能力的 profile 也能做决策 | `capabilities` 里出现任何非 `decision` 即不合格 |

## 读这一册要记住的三件事
1. **答案的价值在分布与出处**：`probabilities` 让调用方能设阈值，`provenance{providerId, rubricVersion, runtimeGeneration}` 让每份输出可追溯到"哪个 provider、哪版评分规则、哪一代运行时"。
2. **准入链的顺序就是语义**：就绪 → 熔断 → 并发（可选少一名）→ 半开试探 → 超时预算；每一步拦的是不同类的浪费。
3. **熔断只记"可能自愈"的失败**：凭证错与输入不支持不计入，否则配置问题会被读成服务故障。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Routing](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Routing.md)
- [Worker](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Worker.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Model catalog and capabilities](https://docs.openclaw.ai/models)
- [Plugin provider contracts](https://docs.openclaw.ai/plugins)

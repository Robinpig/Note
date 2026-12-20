## Introduction

当工具读进大量源码与测试日志，下一轮请求可能塞不进窗口。MiniMax Code 的上下文管理不是一个「达到 N 条消息就摘要」的简单开关，而是一套**基于预算公式 + 本地测量 + 归档/检查点 + 提交前准入复核**的流水线：先算输入上限与压缩触发线，再挑可归档的工具结果，不行才让 LLM 生成 checkpoint，最后用「下一份完整请求是否合规」判定压缩是否成功。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- 压缩的触发与准入都是 **token 预算**，不是「最近 N 轮」；官方博客给的 131072 窗口 / 16384 输出例子里，`L=112640`、`T=98304`，压缩远在输入上限之前就启动。
- 「本地测量」和 Provider 最终计费的 token 数可能不一致——本地是估算，`POST_ADMISSION_FAILED` 由本地完整请求复核给出。
- 有一个进程内 **usage anchor** 加速触发判断，但它每次都要重校验 epoch/fingerprint/identity，过期就退回全量测量，绝不能替代对当前候选的实测。

## The Budget Formula

默认常量定义在 `agent-modules/context-manager/src/settings.ts`：`reserveTokens = 16_384`（R）、`safetyMarginTokens = 2_048`（S）、`contextWindowFallback = 128_000`、`keepRecentTokens = 20_000`。

`resolveCompactionTokenBudget()` 计算两个值：硬输入上限 `providerInputLimit`（L）与自动压缩触发线 `automaticTriggerAt`（T）：

```typescript
export function resolveCompactionTokenBudget(input: {
  readonly contextWindow: number;
  readonly configuredMaxOutputTokens: number;
  readonly compactionTriggerAt?: number | undefined;
}): { readonly providerInputLimit: number; readonly automaticTriggerAt: number } {
  const configuredOutput = positive(input.configuredMaxOutputTokens);
  const { reserveTokens, safetyMarginTokens } = DEFAULT_CONTEXT_MANAGER_SETTINGS;
  const effectiveOutput = outputFloor(configuredOutput);
  const providerInputLimit = Math.max(
    1,
    Math.min(
      Math.floor(input.contextWindow * PROVIDER_INPUT_RATIO),
      input.contextWindow - reserveTokens,
      input.contextWindow - effectiveOutput - safetyMarginTokens,
    ),
  );
  const outputReserve = Math.min(configuredOutput, Math.floor(input.contextWindow / 4));
  const outputReservedTrigger = Math.floor(
    ((input.contextWindow - outputReserve) * AUTOMATIC_TRIGGER_PERCENT) / 100,
  );
  const builtInTrigger = Math.min(providerInputLimit, Math.max(1, outputReservedTrigger));
  const configuredTrigger = resolveConfiguredCompactionTrigger(
    input.compactionTriggerAt,
    input.contextWindow,
  );
  return {
    providerInputLimit,
    automaticTriggerAt:
      configuredTrigger === undefined ? builtInTrigger : Math.min(builtInTrigger, configuredTrigger),
  };
}
```

注释点明了 `outputFloor = min(configuredOutput, R)` 的由来：真实 Provider 请求在输入很大时，会把输出预算收缩到动态下限；如果这里预留完整输出，会**误拒 Provider 本来会接受的请求**——比如 200K 窗口配 128K 输出时，输入预算被挤到约 70K，固定 prompt 超过它的会话就卡死了。

用户的 `compactionTriggerAt` 配置只能**进一步降低** T，不能抬高；它接受 `(0,1]` 的比例或大于 1 的绝对 token 数，`1.5` 之类无效值被忽略。

产品线还有例外：`computeCompactionTriggerAt()` 对 `MiniMax-M3` 在 512K/1M 上下文模式直接取 `floor(W × 0.9)`：

```typescript
if (
  input.modelId === 'MiniMax-M3' &&
  (input.contextWindow === 512_000 || input.contextWindow === 1_000_000)
) {
  return Math.floor(input.contextWindow * 0.9);
}
const reserve = Math.max(input.reserveTokens, perTurnMaxTokens + input.safetyMarginTokens);
return Math.max(1, input.contextWindow - reserve);
```

## Measure the Whole Request

`createLocalContextFootprintMeasurer()` 用 `createDefaultTokenEstimator()`（基于 `o200k_base`，消息结构开销 4，视觉块替身 4800 token，CJK 用上界兜底）估算 token，同时算 UTF-8 序列化字节数。`measurePair()` 强制走 `measureFresh()`，**不复用 anchor**——因为比较压缩前后候选必须各自实测。自动压缩器用 `footprint.inputTokens > T` 以及（非 prefix-cache 模型的）`maxSerializedInputBytes` 双条件触发。

## ToolResultArchiver: Dry-run Then Materialize

归档器 `ToolResultArchiver.plan()` 是无副作用的 dry-run：先算工具结果文本总字节，超过水位线（`watermarkBytes` 默认 256KiB）才继续；`selectCandidates()` 排除未 settled 的轮次、最近 5 个 settled 轮次（recent-turn protection）、`isError` 结果和无对应 call 的结果；`estimateSavings()` 要求预估节省超过 `minSavingsBytes`（默认 256KiB）：

```typescript
plan(input: {
  readonly sessionId: string;
  readonly messages: readonly AgentMessage[];
}): ToolResultArchivePlan | undefined {
  try {
    const config = resolveToolResultCompactionConfig(
      readToolResultCompactionConfig(this.options.getConfig),
    );
    if (!config.enabled) return undefined;
    const totalTextBytes = countToolResultTextBytes(input.messages);
    if (totalTextBytes <= config.watermarkBytes) return undefined;
    const candidates = selectCandidates(
      input.messages,
      config.minCandidateBytes,
      config.keepRecentRounds,
    );
    const estimatedSavingsBytes = estimateSavings(candidates);
    if (estimatedSavingsBytes <= config.minSavingsBytes) {
      // ... log below_minimum_savings ...
      return undefined;
    }
    return {
      messages: input.messages,
      candidates,
      totalTextBytes,
      estimatedSavingsBytes,
      minSavingsBytes: config.minSavingsBytes,
    };
  } catch (error) {
    // ... best-effort log, return undefined ...
  }
}
```

`plan()` 之后才 `materialize()`：有 `read` 工具可用时，把较老的大输出换成归档 handle，原文留在盘上供后续读回；没有 `read` 工具时走 `materializeTrim()` 的破坏性回执。`finishMaterialization()` 再按 `actualSavingsBytes > minSavingsBytes` 复核，单候选还要求回执比原文小——**预估过关不等于实际过关**。

## Admission and Checkpoint

`evaluateToolResultCompactionAdmission()` 要求归档后：token 或字节至少一个维度下降、`after.inputTokens <= L`、`after.serializedBytes <= maxSerializedInputBytes`。没有候选能直接过关时，`compactContext()` 走 LLM checkpoint 路径：生成候选摘要 → `buildCheckpointMessage()` → `measurePair()` → `admitsFinalRequest()`。失败就抛：

```typescript
new ContextCompactionError('POST_ADMISSION_FAILED', 'post_admission', /* ... */)
```

「压缩成功」的判据因此不是「摘要生成了」，而是**下一份完整请求（含 system prompt 与工具定义）重新测量后仍然合规**。手动压缩可以传 `finalAdmission: 'bypass'`，自动路径默认强制准入。

输入退化路径还会依次处理工具输出、媒体、中间历史；历史按**完整 tool-interaction 单元**裁剪，保持 tool call 与 result 的配对——这一点与 [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md) 的 canonical history 结构直接相关。

## The Usage Anchor

`ContextUsageAnchorKey` 的绑定维度是 `{scope, provider, api, model, contextFingerprint}`，其中 fingerprint 是 `sha256(JSON.stringify({systemPrompt, tools}, sortKeys))`：

```typescript
export interface ContextUsageAnchorKey {
  readonly scope: string;
  readonly provider: string;
  readonly api: string;
  readonly model: string;
  readonly contextFingerprint: string;
}

function createContextUsageAnchorKey(input: ContextUsageAnchorKeyInput): ContextUsageAnchorKey {
  const context = JSON.stringify(
    { systemPrompt: input.systemPrompt ?? '', tools: input.tools ?? [] },
    sortKeys,
  );
  if (context === undefined) throw new TypeError('Context usage anchor input is not serializable.');
  const key = {
    scope: input.scope,
    provider: input.provider,
    api: input.api,
    model: input.model,
    contextFingerprint: createHash('sha256').update(context).digest('hex'),
  };
  // ...
}
```

anchor 还带 `historyEpoch`。`resolve()` 要同时满足 epoch 相等、key 完全一致、当前消息里恰好有一条匹配的 assistant identity，才返回 `absoluteTokens + trailingMessages` 的提示；footprint 取 `max(fresh, hintTokens)`。切换模型、改工具、压缩替换历史后必须重校验，miss 一律回退全量本地测量。它只是触发优化，**不能替代对当前候选的实测**。

## Links

- [上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md)
- [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)
- [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md)
- [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [context-manager/src/settings.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-modules/context-manager/src/settings.ts)
- [context-manager/src/provider-budget.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-modules/context-manager/src/provider-budget.ts)
- [compaction/algorithm/tool-result-archiver.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/compaction/algorithm/tool-result-archiver.ts)
- [compaction/execution/usage-anchor.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/compaction/execution/usage-anchor.ts)

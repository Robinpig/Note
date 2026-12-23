## Introduction

本册只讲一件事：**`AgentState.context` 涨满时如何收敛，且不丢历史**。压缩是记忆子系统里唯一会"删现态"的动作，因此每一步都配了保险丝——先抽记忆、先存全量、再蒸馏摘要、最后整体替换。

前置事实只有一条：短期上下文是唯一真源（见 [记忆总览](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)）。压缩做的不是"把消息搬到别处"，而是**在把前缀移出 context 之前，先把它的两个副本（日账、归档）写出去**；理解这一点，时序上那些看着绕的设计就都顺了。

源码基线 `v2.0.5`（`5df96ea7`）。它与 `v2.0.4` 在这条路径上有实质差异——摘要从"吐降级串继续压"改成了"不划算就整次放弃"，所以别拿旧版行为反推本文。

阅读顺序：动机 → 窗口公式与触发/保留 → 两道非 LLM 裁剪与 cutoff → 唯一那次 LLM 摘要调用 → 落盘与整体替换 → 推理期溢出恢复 → 摘要提示词。

## Compaction: How Context Converges When It Fills

### Why Compaction

context 一旦接近窗口上限，继续追加就会截断或超预算；但被裁掉的往往正是**用户偏好、关键决策、文件改动**这些高价值信息。压缩要同时满足两个相反的要求：**让窗口重新可用（裁剪），又不真把信息弄丢（保留）**。AgentScope 的答案是一个固定顺序：

> **先抽记忆（flush）→ 先存全量（offload）→ 再蒸馏摘要（summarize）→ 最后替换 context（applyToContext）**

顺序本身就是设计：前两步必须在 prefix 还躺在 context 里时完成；第三步是一次可失败、可整体放弃的 LLM 调用；只有第四步才动 `AgentState.context`。后面的窗口公式、cutoff、两道裁剪、摘要校验，全都是为这四步服务的。

### Dynamic Compaction Window: Trigger & Keep Resolution

压缩窗口如何"自适应模型"而非写死阈值？`CompactionMiddleware` 在每次 `onReasoning` 之前调用 `resolveEffectiveConfig()`，把 `CompactionConfig` 里的"动态占位符"（`triggerTokens = 0`、`keepTokens = -1`）替换成基于模型上下文窗口的实值。

**默认配置（`CompactionConfig.Builder` 初始值）**

| 字段 | 默认值 | 语义 |
|------|--------|------|
| `triggerMessages` | 50 | 对话（非 SYSTEM）消息数达此即触发（0 = 关闭） |
| `triggerTokens` | 0 | 0 = 动态模式：用 `窗口 - reserved` |
| `reserved` | 20_000 | 留给 summary 提示词 + 输出的 token 预算（仅动态模式用） |
| `keepTokens` | -1 | -1 = 动态；0 = 用 `keepMessages`；>0 = 静态预算 |
| `keepTokensMin` | 2_000 | 动态 keep 下限 |
| `keepTokensMax` | 8_000 | 动态 keep 上限 |
| `keepTokensRatio` | 0.25 | 动态 keep 比例 |
| `keepMessages` | 20 | `keepTokens == 0` 时保留末 N 条 |

**解析公式（`resolveEffectiveConfig`）**

- 触发标记 `needsDynamic = (triggerTokens == 0) || (keepTokens == -1)`；默认两者都命中 → 必走动态。
- `effectiveTrigger`：
  - `triggerTokens == 0` 且模型报窗口（`contextWindow > 0`）：`effectiveTrigger = contextWindow - reserved`；若结果 `≤ 0`（reserved 超过窗口），clamp 到 `max(1, contextWindow / 2)` 并告警（否则会每次调用都触发、抖动）；
  - 模型不报窗口：`effectiveTrigger = FALLBACK_TRIGGER_TOKENS = 160_000`；
  - 否则（显式静态）`effectiveTrigger = triggerTokens`。
- `effectiveKeep`（仅当 `keepTokens == -1`）：
  - 模型报窗口：`usable = contextWindow - reserved`；`effectiveKeep = min(keepTokensMax, max(keepTokensMin, (int)(usable * keepTokensRatio)))`；
  - 模型不报窗口：`effectiveKeep = 0`（**退化为 `keepMessages` 模式**）。
- 最后 `config.withEffective(effectiveTrigger, effectiveKeep)`：返回一份**防御性副本**，仅替换 `triggerTokens`/`keepTokens` 两个字段，其余（summaryPrompt、prune、truncateArgs 等）完全沿用——动态解析不影响任何非窗口相关配置。

<div style="text-align: center;">

![压缩窗口的触发线与保留预算](./img/compaction-window-budget.svg)

</div>

<p style="text-align: center;">
图 1. 压缩窗口的触发线与保留预算：横条是模型窗口 W，蓝色虚线是触发线 T = W − reserved，右端那截就是谁都不许用的 reserved；中间绿色小段是从末尾倒推出来的 tail 预算 K。下面三块分别是两条触发路、两种保留模式与三档窗口的数值，最底一句是"越线之后先裁剪、压不下去才调摘要模型"。
</p>

**同一公式在三档窗口上的结果**

| 模型上下文窗口 | effectiveTrigger（窗口 − 20k） | effectiveKeep（夹到 [2k, 8k]） |
|----------------|-------------------------------|--------------------------------|
| 200k | 180_000 | 8_000（锁顶） |
| 128k | 108_000 | 8_000（锁顶） |
| 32k | 12_000 | 3_000（比例生效） |
| 未报窗口 | 160_000（fallback） | 0 → 末 20 条 message |

**消费侧（`ConversationCompactor`）的两条触发路与两种保留模式**

- `shouldCompact` 是**两路 OR**，不是只有 token：
  - `triggerMessages > 0 && messages.size() >= 50` → 默认 50 条消息**必然**触发，与 token 估算无关；
  - `triggerTokens > 0 && totalTokens >= effectiveTrigger` → 动态 token 阈值。
- `determineCutoffIndex` 按 `keepTokens` 分派：
  - 解析后 `effectiveKeep ≥ keepTokensMin(2000) > 0` → **永远走 `findTokenBasedCutoff`**（token 预算二分）；
  - 静态 `keepTokens == 0`（含模型不报窗口的 fallback）→ `findMessageBasedCutoff`（保留末 `keepMessages = 20` 条）。

三条容易读错的校准结论：

- **默认实为"token 保留模式"**：尽管 `keepTokens` 默认 `-1`，解析后恒 ≥2000，所以默认路径走 token 预算二分，而非 message 计数保留。
- **动态 keep 在大模型上其实是"恒定 8k"**：`keepTokensMax` 锁顶，而 `usable * 0.25` 在窗口 ≥ ~52k 时就已超过 8000；所以常见大模型（窗口 ≥128k）的 keep 全被夹到 8000，比例 `0.25` 只在小窗口（32k：`usable = 12k → 3k`）才生效。
- **fallback 不对称**：模型不报窗口时，trigger 仍用 160k fallback，但 keep 退化为 0（→ 末 20 条）——即"无法动态算 keep 预算"。

### Cutoff, Pruning, and Lightweight Reduction

`compactIfNeeded` 并不是"先判断要不要压，再动手"。它进来先做两道**非 LLM 裁剪**，再估算 token、才判断阈值——顺序决定了裁剪本身就是一道"可能根本用不上摘要"的减压阀：

<div style="text-align: center;">

![压缩前的流水线](./img/compaction-cutoff-pipeline.svg)

</div>

<p style="text-align: center;">
图 2. 压缩前的流水线：上到下是截参数、剪工具结果、估 token、判阈值、定切点，全程还没碰过模型。右侧两个出口说明"这一轮不用请摘要模型"的两种情况——裁剪已经够、或者连一条都保不住。
</p>

```java
        // Step 1a: Lightweight arg truncation (non-LLM).
        // Step 1b: Aggregate tool-result pruning (non-LLM).
        List<Msg> messages =
                pruneToolResults(
                        truncateArgs(conversationMessages, config.getTruncateArgsConfig()),
                        config.getPruneConfig());

        int totalTokens = TokenCounterUtil.calculateToken(messages);
        if (!shouldCompact(messages, totalTokens, config)) {
            return Mono.just(lightweightResult(messages, conversationMessages));
        }
```

`lightweightResult` 的语义值得单独记一笔：**裁剪真的改动过消息才返回裁剪后的列表；一条没改就返回 `Optional.empty()`**（`messages.equals(original)` 判断）。也就是说裁剪可以在"没触发压缩"的轮次里独立生效，`applyToContext` 照样会把它写回 context。

**Token 估算（`TokenCounterUtil`）**：所有 trigger / keep 预算都基于**字符近似**而非真实分词——`CHARS_PER_TOKEN = 2.5`（对中英混排保守）、每条消息 `MESSAGE_OVERHEAD = 5`、每个 `ToolUseBlock` +10、每个 `ToolResultBlock` +8，文本按 `ceil(len / 2.5)`。细节还有三处：角色的名字（`getRole().name()`）与 `name` 也按字符计入；工具入参按一份简化 JSON 串估算（`estimateMapAsJson`，只拼 key 与字符串值）；图片 / 音频这类非文本块按固定 +5 兜底。因此所有阈值都是**估算值**，不是模型的精确 token 数。

**工具结果裁剪（`pruneToolResults`，默认启用）**：从后往前走 TOOL 消息，先累计保护最近 `protectTokens(40k)` 的工具输出（按**单个 block** 计费，不按整条消息）；更老的、且单条输出超过 `maxOutputChars(2000)` 的，换成 **head+tail 预览**（前 `maxChars/2` + 中间 `(N chars pruned)` + 后 `maxChars/2`）；只有当"可剪总量 > `minimumTokens(20k)`"才真动手，否则原样返回。`read_file` / `memory_search` / `memory_get` / `session_search` 在 `excludedTools` 里，永不被剪。被剪的 block **保留原 `id` / `name` / `metadata` / `state`**，只换输出文本——这样 `agentscope.tool_result_evicted` 这类标记与下游消费者不会断；但要注意标记描述的是**剪之前**的 payload，不能再指望 block 里的文本还是全量。

**参数截断（`truncateArgs`，默认 `null` = 禁用）**：启用后触发条件是 25 条消息 / 40k token，保留窗口用 `keepTokens == 0` 的条数模式（末 20 条）；只在 keep 窗口**之前**的 `ASSISTANT` 消息里，把超过 `maxArgLength(2000)` 的字符串参数截成前若干字符 + `...(argument truncated)`。同样是纯字符串裁切，不调模型。

**cutoff 怎么算**：`determineCutoffIndex` 先按 keep 模式拿一个裸下标，再交给 `findSafeCutoffPoint` 修正。

- `findTokenBasedCutoff`：在 `[0, n)` 上二分找"**最早**使后缀 token ≤ `keepTokens` 的下标"，循环上限 `Integer.SIZE - clz(n) + 1` 次；末尾 `Math.min(candidate, n - 1)` 保证至少留 1 条。
- `findMessageBasedCutoff`：直接 `n - keepMessages`。
- `findSafeCutoffPoint`：若裸 cutoff 正落在 `TOOL` 消息上，先向后收集连续 TOOL 的 `tool_call_id`，再**向前回溯**找发出这些调用的 `ASSISTANT`，把 cutoff 移到该 ASSISTANT 之前——**绝不拆散 ASSISTANT↔TOOL 对**；一个 id 都收不到时，干脆跳过所有 TOOL。
- 若 cutoff 算出来 `≤ 0`，说明连一条都保不住，直接返回 `lightweightResult`，不压。

这一整套改造都返回**新消息对象**（不可变改造），不原地改 `AgentState.context`——写回只发生在 `applyToContext` 那一处。

**走一次数字（128k 窗口，示意值）**：算法是真的，输入是构造的，用来把"裁剪能不能替代摘要"这件事看明白。设窗口 128k → `T = 108k`、`K = 8k`，两个场景只差消息条数：

| 步骤 | 场景 A：47 条 / 111k | 场景 B：51 条 / 111k |
| :--- | :--- | :--- |
| ② prune 动手 | 保护最近 40k 后，更老 4 条大输出共 33k &gt; 20k 门槛 → 剪成 4×2k | 同左 |
| 裁剪后 token | ≈ 86k，已低于 `T = 108k` | ≈ 86k |
| ④ shouldCompact | 47 &lt; 50，token 也没到线 → **不触发** | 51 ≥ 50 → **照样触发** |
| 本轮结果 | `lightweightResult` 回写裁剪版，不调模型 | 继续 ⑤：二分得 suffix ≤ 8k 的最早切点，比如第 44 条 |
| ⑤ 安全截断 | — | 第 44 条是 TOOL → 回溯到发起的 ASSISTANT（第 42 条），cutoff = 42 |
| 后续 | — | prefix 前 42 条约 78k → 摘要；tail 9 条约 8k |

两个场景的差别就是那 4 条消息：**裁剪只绕得开 token 路，绕不开 50 条的消息路**。这也是为什么"消息数触发"不是冗余设计——它保证对话密度低但轮次多的会话（大量短问答）也会被压缩，而不是攒到 token 爆掉。

### Summarization: The One Real LLM Call

`ConversationCompactor.summarizePrefix` 是压缩里唯一的 LLM 摘要调用。它与 flush / consolidation 两处不同——**没有 SYSTEM 消息，整段提示词塞进一条 USER 消息**，且走 `model.stream(...)` 流式聚合。

**调用骨架**

1. **空前缀短路**：`prefix.isEmpty()` → `Optional.empty()`，不调模型，也不编造占位文本。
2. **消息渲染**（`formatMessagesForSummary` → `renderMessageForSummary`）：先过滤 `SYSTEM`，逐条渲染后用空行拼接，每段以角色标签开头（`USER→Human` / `ASSISTANT→AI` / `TOOL→Tool`）：
   - `TextBlock`：`strip()` 后原样；
   - `ToolUseBlock`：`[tool_call: <name> {参数}]`——**参数保住了**，但每个字段各自做 head+tail 预览（`SUMMARY_PREVIEW_CHARS = 600`）；
   - `ToolResultBlock`：`[tool_result: <name>]`（出错时带 `(error)`）+ 输出文本的 head+tail 预览（同样 600 字符）。
3. **prompt 拼装**：`config.getSummaryPrompt().replace("{messages}", formatted)`。
4. **真实 LLM 调用**：`model.stream(List.of(那条 USER 消息), null, null)`，用 `SummaryCollection` 边收边攒文本，同时记下 `finishReason` 与 metadata。

**三道验收 + 一次反向检查（v2.0.5 的关键变化）**

摘要收上来不等于能用。`SummaryCollection.toValidatedSummary` 三关全过才算数：

```java
        Optional<String> toValidatedSummary() {
            if (FinishReasons.indicatesOutputLimit(finishReason, finishMetadata)) {
                log.warn("Rejected summary: output stopped at the provider token limit");
                return Optional.empty();
            }
            if (sawNonText) {
                log.warn("Rejected summary: model returned non-text content or tool calls");
                return Optional.empty();
            }
            String summary = text.toString().strip();
            if (summary.isBlank()) {
                log.warn("Rejected summary: model returned no text content");
                return Optional.empty();
            }
            return Optional.of(summary);
        }
```

- 命中输出上限（摘要被 provider 截断）→ 拒；
- 流里混进非 `TextBlock`（函数调用、思考块等）→ 拒；
- 文本为空白 → 拒；`finishReason` 缺失按"厂商不报"兼容，不算失败。

拒了以后怎么办？**整次压缩作废，context 原样保留**。`v2.0.4` 这里是往摘要里塞一句 `"(Summary unavailable)"` / `"(Summarization failed: …)"` 继续压；`v2.0.5` 改成了"宁可不压"——因为把一句失败提示当成对话摘要写进 context，等于用假信息换掉了真历史。非中断异常也走这条（返回空），中断异常仍必须向上传播。

即便三关都过，还有一次**反向检查**：压完不比原来短，就白压。这段在 `compactIfNeeded` 收尾处：

```java
                                                    Msg summaryMsg =
                                                            buildSummaryMessage(
                                                                    summary.get(), filePath);
                                                    List<Msg> compacted = new ArrayList<>();
                                                    compacted.add(summaryMsg);
                                                    compacted.addAll(tail);
                                                    int candidateTokens =
                                                            TokenCounterUtil.calculateToken(
                                                                    compacted);
                                                    if (candidateTokens >= totalTokens) {
                                                        log.warn(
                                                                "Rejected summary candidate: {}"
                                                                    + " tokens is not smaller than"
                                                                    + " the current {} tokens",
                                                                candidateTokens,
                                                                totalTokens);
                                                        return lightweightResult(
                                                                messages, conversationMessages);
                                                    }
```

<div style="text-align: center;">

![摘要的四道闸门](./img/compaction-summary-gate.svg)

</div>

<p style="text-align: center;">
图 3. 摘要的四道闸门：三关看摘要本身干不干净（被截断、混进非文本块、空白），第四关看它划不划算（压完不比原来短就拒）。四关全过才交给 applyToContext，任一关被拒则整次作废、context 一个字不动——而前缀该 flush 的、该 offload 的早已落盘。
</p>

**为什么摘要消息是 USER 而不是 ASSISTANT**：这里有个容易被忽略的效果——模型看到的是"用户递来一段交接说明"，而不是"我上次说过的话"。`buildSummaryMessage` 的正文也配合这个身份写：明说是被摘要过的续写、把 `<summary>` 当背景、要求直接继续干活。换成 ASSISTANT 角色，等于让模型把这段压缩产物当成自己的历史发言，复述与自我引用会更难压住。这是从模板文本读出来的设计取向，不是文档里的明文理由。

**历史摘要滚动累积**：`summaryInput = messages.subList(0, cutoff)`。上一轮 `applyToContext` 已经把 `summaryMsg`（`name = __compaction_summary__`）放回了 context，所以**本轮被压缩的前缀里天然带着上一轮的摘要** → 旧摘要与新消息一起再喂给 LLM → 摘要增量累积、不丢历史，不需要单独维护"历史摘要存储"。

但同一次调用要区分两条消费路径：

- `summaryInput`（含旧摘要）喂给 `summarizePrefix` 做滚动汇总；
- `flushInput = filterSummaryMessages(summaryInput)` 喂给 `MemoryFlushManager`——按 `name == SUMMARY_MSG_NAME` 把旧摘要剔除，**避免把"摘要"当成"原始对话"再抽一遍进长期记忆**。

**summary 消息长什么样（`buildSummaryMessage`）**：角色固定 `USER`、`name = SUMMARY_MSG_NAME`（供 hooks 识别）、正文是固定模板——开头交代"这是一段被摘要后的续写"，有 offload 路径时把 JSONL 位置写进去（"如需细节可回溯全量"），中间 `<summary>…</summary>` 包住摘要，末尾明确要求"**直接接着干，不要复述摘要、不要重新打招呼、不要提摘要这件事**"。

**内容寻址 ID（`buildSummaryMessageId`）**：`UUID.nameUUIDFromBytes(content)` → `"__compaction_summary__:" + uuid`。相同摘要内容 → 相同 ID，使重复的会话 offload / 重放保持幂等。

### Persistence: Offload Before Compact, Replace Not Merge

上一节讲清了摘要怎么生成。但"压缩结果怎么落盘、内存 context 怎么回写"由 `compactIfNeeded` 编排、`CompactionMiddleware.applyToContext` 收尾。两个关键事实先说：**offload 落的是被压掉的原始前缀、不是压缩结果；`applyToContext` 对 context 是整体替换、不是合并**。

<div style="text-align: center;">

![压缩四步时序](./img/memory-compact-sequence.svg)

</div>

<p style="text-align: center;">
图 4. 压缩四步时序：从上到下是 flush → offload → summarize → applyToContext，箭头方向就是调用顺序，也是硬约束——前两步必须赶在 context 被换掉之前。底部三条持久化线互不重叠：offload 救前缀原文，transcript 写压缩后的结果，AgentStateStore 是物理隔离的另一条线。
</p>

两步前置动作各由一个开关控制，默认都开：

| 开关 | 默认 | 关掉会怎样 |
| :--- | :--- | :--- |
| `flushBeforeCompact` | true | 跳过 `flushMemories`，prefix 不进当天日账（归档仍有 offload） |
| `offloadBeforeCompact` | true | 跳过 `offloadMessages`，摘要正文不带 JSONL 路径，回溯能力丢失 |

**offload 落盘：救回被丢弃的前缀**

`MemoryFlushManager.offloadMessages`（已 `@Deprecated`）是薄包装，委托 `new SessionTranscriptWriter(workspaceManager).appendMessages(...)`（差量幂等 append）。它写入的正是 **prefix 原文**——这是压缩的保险丝：**在 `applyToContext` 把 prefix 移出 `AgentState.context` 之前**，先把这部分即将丢失的对话追加进 `<sessionId>.jsonl` / `.log.jsonl`，保证 context 只剩摘要时，全量历史仍能在 session 文件里回溯。

两个容易说错的点：

- 入参是 `messages`，也就是**裁剪之后**的完整列表（`truncateArgs` + `pruneToolResults` 过完的那份）。所以被 head+tail 替掉的工具输出中段，不会进 JSONL——保险丝保的是"裁剪后仍存在的原文"。
- prefix 只在 offload 这一次以普通 `MessageEntry` 落盘**一次**；回合结束时 `TranscriptMiddleware` 写的是压缩后的 `context`（= summary + tail，已不含 prefix），自然不会再重复写一遍。两次 `appendMessages` 合起来才构成全量历史。

**`applyToContext`：内存态整体替换（非 merge）**

```java
            List<Msg> ctx = state.contextMutable();
            ctx.clear();
            ctx.addAll(compacted);
```

- **整体覆盖，不是合并、也不是"在头部插一条摘要"**。压缩后持久态 `AgentState.context` = `[summaryMsg] + tail`。
- 异常只 `log.warn` 不抛；压缩阶段整体失败（`compactIfNeeded` 抛错）由 `CompactionMiddleware` 的 `onErrorResume` 兜住，返回 `Optional.empty()` 后**原样继续推理**——只有压缩允许降级，下游推理错误必须冒泡。

**SYSTEM 消息的微妙点**：进 `compactIfNeeded` 的 `conversation` 已经剔掉了 SYSTEM（中间件从 `input.messages()[0]` 单独摘出 `systemMsg`），所以 `compacted` 里没有 SYSTEM，`applyToContext` 之后持久态 `context` 也**不含 SYSTEM**。每轮靠 `rebuildInput(input, systemMsg, compacted)` 把 SYSTEM 手工拼回 `input` 第 0 位——即它**不依赖 context 持久化 SYSTEM**，而是假设上游每轮把 SYSTEM 放首位。

<div style="text-align: center;">

![SYSTEM 的旁路与拼回](./img/compaction-system-msg.svg)

</div>

<p style="text-align: center;">
图 5. SYSTEM 不进 context：第 0 位被摘出来后走旁路，主干的 conversation 单独进压缩；压缩结果整体替换 context，SYSTEM 则靠 rebuildInput 每轮重新拼到最前面。底部那条红框是代价——一旦上层改成从 context 重建 input，SYSTEM 就会彻底消失。
</p>

这条约束平时看不出来，只有在"会话恢复""换一个中间件顺序""从持久化 state 重建 agent"这类场景里才会咬人。阅读别处关于上下文重建的代码时，先确认 SYSTEM 是从哪来的。

**持久化责任分离（三条互不重叠的线）**

| 写者 | 触发时机 | 写入内容 | 落点 |
| :--- | :--- | :--- | :--- |
| `offloadMessages`（压缩时） | `compactIfNeeded` 第 3 步，`applyToContext` **之前** | 被压缩掉的 **prefix 原文**（裁剪后） | `<sessionId>.jsonl` + `.log.jsonl`（append） |
| `TranscriptMiddleware` | 回合结束 | **压缩后**的 `AgentState.context`（= summary + tail） | 同上两文件（append） |
| `AgentStateStore`（JsonFile/Redis/JDBC/…） | 框架的 state flush 点 | `AgentState.context` 持久态 | 各自的 state 存储后端 |

前两者都走 `SessionTranscriptWriter.appendMessages`（同一条差量幂等路径），但**写的不是同一份内容**：一个救 prefix，一个写压缩结果。而 `AgentState.context` 的持久化独立于 session JSONL，由 `AgentStateStore` 负责——两者物理隔离、职责正交。

**与 `MemoryFlushMiddleware` 的分工**：维护类注释的原话是「When CompactionMiddleware is active, it handles flush/offload for the messages it summarizes; this middleware covers the remaining tail of messages that were kept verbatim.」被 summarize 的 **prefix** 归 Compaction（flush + offload），保留的 **tail** 归 `MemoryFlushMiddleware.doOnComplete`。因为压缩已经把 prefix 移出 context，同一次 call 结束时后者 flush 的其实是 `[summaryMsg] + tail`——**两段不重叠，同一条消息不会被 flush 两次**。

**失败都往同一个方向倒**

把整条路径的失败分支排成一张表，会发现除中断外只有一个方向：**宁可少压，不许假装成功**。

| 情形 | 触发位置 | 结果 |
| :--- | :--- | :--- |
| 裁剪生效但没触发压缩 | `lightweightResult` | 回写裁剪版，不调模型 |
| `cutoff ≤ 0` | `compactIfNeeded` | 不压，返回轻量结果 |
| flush 失败 | `flushStep.onErrorResume` | 记 warn 继续压；当天日账缺这一段 |
| offload 失败 | `offloadStep.onErrorResume` | 路径降级为空串，摘要不带回指，继续压 |
| 摘要三关任一不过 / 非中断异常 | `toValidatedSummary` / `summarizePrefix.onErrorResume` | 整次放弃，context 不动 |
| `candidateTokens ≥ totalTokens` | 反向检查 | 整次放弃 |
| `applyToContext` 抛错 | `log.warn` | 不向上抛；但 `clear()` 已经执行过，context 可能停在中间态 |
| 推理期溢出、九道守卫不过 | `reasonWithRecovery` | 原错误原样抛回 |
| 任何一层遇到中断 | 各层 `Mono.error` | 向上传播，不吞 |

注意前两行与后几行的区别：裁剪与"不压"是**正常路径**，不是失败；只有 flush / offload 失败属于"想要但没做到"，而它们都被降级成"少一份副本、继续压"。真正会让压缩整次作废的只有摘要那几关——因为那份摘要是要**替换掉真实历史**的，没有中间态可选。

### Tuning Knobs

实际调参时按"想改什么"倒查，比按字段名背要快：

| 想要 | 改哪个 | 代价 |
| :--- | :--- | :--- |
| 少压一点 | `triggerMessages` 调大 / `reserved` 调大 | 窗口更满，越靠近上限越容易撞溢出 |
| 多留近期原文 | `keepTokensMax` 调大（或显式 `keepTokens`） | 每次能压掉的前缀变少，摘要调用更频繁 |
| 省摘要钱 | `prune(PruneConfig…)` 更激进（`protectTokens` / `minimumTokens` 调小） | 老工具输出的中段细节永久丢失 |
| 让裁剪提前介入 | `.truncateArgs(TruncateArgsConfig…)` 给一个非 null 值 | 老消息的工具参数只剩前若干字符 |
| 不要归档 | `offloadBeforeCompact(false)` | 压缩后无法回溯全量原文 |
| 不要抽记忆 | `flushBeforeCompact(false)` | 当天日账出现空档；tail 仍由 `MemoryFlushMiddleware` 兜底 |
| 换摘要口径 | `summaryPrompt(...)` | 自己保证 `{messages}` 占位符还在 |

两个容易忽略的耦合：`reserved` 同时参与 `T` 与 `K` 的计算，调它会**同时**移动触发线和保留预算；`triggerMessages` 是硬门槛，把它设成 0 只关掉消息路，token 路仍在。

## Emergency Compaction: Overflow Recovery Inside a Reasoning Round

<div style="text-align: center;">

![溢出紧急恢复](./img/memory-emergency-recovery.svg)

</div>

<p style="text-align: center;">
图 6. 推理期溢出恢复：自上而下五段——中途抛出的 overflow 错误 → 九道守卫 → emergencyCompact 强压一次 → 就地替换 context 且只重试下游推理 → 三分支收尾。右侧那个 partial 方框是整条捷径的准入条件：凡有事件漏给下游，就不许重试。
</p>

预检式压缩只发生在推理**之前**；`v2.0.5` 补的是推理**中途**抛 context overflow 的情况。恢复的九道守卫挤在一个 `if` 里，任一不满足就把原错误原样抛回：

```java
                            if (attempt == null
                                    || emergencyModel == null
                                    || control == null
                                    || state == null
                                    || rc.getAgentState() != state
                                    || partial.get()
                                    || ExceptionUtils.containsInterruptedException(error)
                                    || !isContextOverflowError(error)
                                    || !attempt.compareAndSet(false, true)) {
                                return Flux.error(error);
                            }
```

`rc.getAgentState() != state` 是**引用比较**：它要求恢复时拿到的还是推理开始时那个 state 实例，否则说明期间 state 被换过（例如并发的另一次调用），不能就地替换上下文。`attempt` 是一次性 CAS 槽——`compareAndSet(false, true)` 保证同一轮里只有第一次溢出触发恢复，重试再溢出就直接抛错，不会无限套娃。它从 Reactor Context 里按 `this`（中间件实例）取，注释写明"Harness wiring 需要额外的私有 call-context opt-in"，即三参数构造器把 `emergencyModel` 置 null，恢复分支实际不可达；要启用必须走五参数构造器并由装配层把 `attempt` 槽写进 context。

`partial` 的判据刻意写得保守——只有 `ModelCallStartEvent` 不算泄露：

```java
                .doOnNext(
                        event -> {
                            // A model-call start is harmless; any later event may expose partial
                            // text, thinking, a tool call, or a downstream stop request. Never hide
                            // that output by converting a failed round to a successful retry.
                            if (!(event instanceof ModelCallStartEvent)) {
                                partial.set(true);
                            }
                        })
```

一旦下游吐过别的任何事件，**就不许重试**——不能把已经露给用户的一半输出偷偷换成一次"成功"的回复。

`emergencyCompact` 用 `triggerMessages(1)` 强制压缩（跳过阈值判断），把压缩丢到 `boundedElastic`，并用 **25 ms 轮询**做协作式中断；末尾用 `Mono.or` 而不是 `takeUntilOther`，注释给了确切理由：即使中断发布者自己报错，`.or` 也会取消掉落败的摘要发布者——这个细节决定"用户点中断后，后台那次 LLM 摘要是否还在烧钱"。

`isContextOverflowError` 是纯字符串匹配，覆盖七种厂商措辞（`context_length_exceeded` / `context length` / `maximum context` / `token limit` / `too many tokens` / `exceeds the model's maximum` / `reduce the length`）。换成结构化错误码会更稳，但各家异常封装没有统一契约，只能保守匹配。

为什么是"就地重试一次"而不是"上报让用户重试"？context overflow 是确定性错误：整轮重来会在同一位置、以同样长度再次溢出，只有先缩小 context 再重试才有出路。九道守卫的作用，是把这条捷径限制在"还没把任何输出泄露给用户"的安全窗口内——一旦 `partial` 为真，宁可失败也不重试。

## The Summary Prompt

SYSTEM 提示，含一个 `{messages}` 占位符（`summarizePrefix` 用 `replace("{messages}", ...)` 注入）。整体是 XML 风格（`<role>` / `<primary_objective>` / `<objective_information>` / `<instructions>` / `<messages>`），并在 `<instructions>` 里要求输出**四级固定骨架**，每项没有内容就写 "None"：

- `## SESSION INTENT` — 用户首要目标 / 请求。
- `## SUMMARY` — 最重要的上下文、决策、推理、被否决的选项。
- `## ARTIFACTS` — 创建 / 修改 / 访问的文件与资源（具体路径与改动）。
- `## NEXT STEPS` — 为达成目标还剩下的任务。

提示词里还写死了一条约束，值得留意：这段摘要**会覆盖**被压缩的对话历史，所以模型被告知"只留对继续工作最重要的信息，别重复已经做过的动作"。

三条提示词的分工：`summaryPrompt` 把前缀蒸馏成结构化摘要（注入 `__compaction_summary__` 消息）；`flushPrompt` 把同一前缀里**剔除旧摘要后的新原始消息**抽成日账条目；`consolidationPrompt` 周期把日账**合并裁剪**进 `MEMORY.md`。压缩 + flush 在推理前关键路径上（同步等待），consolidation 在后台节流跑；三者都用 `model.stream(...)` + 累加文本，空白或失败即跳过，不阻塞主链路。

## Not Verified

- **恢复分支的默认可达性**：`attempt` 槽需要装配层按 `CompactionMiddleware` 实例写进 Reactor context，五参数构造器的调用点未追到 `HarnessAgent` builder；`v2.0.5` 的 `ReActAgent` 只写了 `InterruptControl` 与 `ReasoningContext` 两个 key。故在默认装配下这条分支是否可达，未证实。
- **HITL 暂停态与恢复窗口的交叠**：守卫里有 `control.isInterrupted()`，但 `PERMISSION_ASKING` 一类暂停态是否会落在恢复窗口内，未实测。
- **溢出措辞的覆盖面**：`isContextOverflowError` 的七种字符串匹配对各家新措辞的覆盖率未验证，只按当前源码列举。

## Links

- [记忆总览](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)：五层模型与"单向派生"的总纲
- [长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md)：压缩前 flush 的写入方在这里
- [会话日志分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/SessionLog.md)：被压缩掉的 prefix 以 `MessageEntry` 形式救回到哪里
- [上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md)：`MemoryConfig` 字段默认值、压缩开关
- [执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)：推理输入如何重建、`SYSTEM` 的位置约束
- [Compaction 理论](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)：去掉实现细节的通用机制与多家对比

## References

- [AgentScope Java v2.0.5 — ConversationCompactor.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/memory/compaction/ConversationCompactor.java)
- [AgentScope Java v2.0.5 — CompactionConfig.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/memory/compaction/CompactionConfig.java)
- [AgentScope Java v2.0.5 — CompactionMiddleware.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/middleware/CompactionMiddleware.java)
- [AgentScope Java 上下文管理](https://java.agentscope.io/v2/zh/docs/harness/context)

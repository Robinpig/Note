## Introduction

`src/session-cards/` 9 个非测试源文件（共 12 个），实现的是用户在会话里看到的那张**进度卡**：agent 通过 `progress_card` / `update_plan` 工具写下"现在做到哪一步"，它随后出现在三个地方——会话里的卡片、渠道消息里的摘要、重启后恢复出来的状态。

一个看着很小的 UI 特性，牵出四个真问题：

| 问题 | 为什么难 | 这一层的答案 |
| :--- | :--- | :--- |
| 模型写的东西能直接展示吗 | 可能超长、可能藏不可见字符 | 三个上限 + `stripInvisibleUnicode` |
| 卡片存在哪 | 会话是热的（内存）也要能冷启动恢复 | 双存储：actor 内存 + `session_progress_cards` 表 |
| 并发更新谁赢 | 两个 turn 同时改同一张卡 | revision 单调递增（SQL 表达式）+ `expectedRevision` CAS |
| 怎么发给渠道 | 渠道只要一句人话，不要 markdown | 折成 `3/5 complete` 或去格式的一段文字 |

## Mental Model

### Only Two Kinds of Content

```ts
type NormalizedProgressCardInput = {
  markdown?: string;
  steps?: ProgressCardStep[];
};
```

- `markdown`：自由文本（"正在分析日志，发现 3 处异常"）；
- `steps`：结构化清单，每步 `{step, status}`，`status ∈ pending | in_progress | completed`。

两者可以同时存在。都为空时，语义是**清空这张卡**——这既是"清空"的实现方式，也是它唯一的实现方式（没有单独的 delete 接口）。

### Three Limits, All Measured in Bytes

```ts
export const PROGRESS_CARD_MAX_UTF8_BYTES = 8192;
export const PROGRESS_CARD_MAX_STEPS = 50;
export const PROGRESS_CARD_MAX_STEP_UTF8_BYTES = 512;
```

都是**UTF-8 字节**而不是字符数。这个区别在中文/emoji 上是 3–4 倍：8192 字节大约 2700 个汉字，512 字节大约 170 个汉字。按字节限制的依据是传输与渲染——卡片会被推给所有客户端、写进数据库、塞进渠道消息，占的是字节。

### One revision, Two Stores, One Semantics

```
actor 内存（热会话）  ──┐
                        ├── 同一套 revision 语义：写 +1、清空 +1、CAS 靠它
session_progress_cards ─┘
```

内存版与数据库版不是两套逻辑，而是同一份契约的两种落地（`SessionActorProgressCardWrites` 里 `progressCard.get` / `put` / `clearForReset`）。这样"会话还热着"与"会话已落盘"两条路径对调用方看起来一样。

<div style="text-align: center;">

![](./img/openclaw-progress-cards.svg)

</div>

<p style="text-align: center;">图 1. 进度卡的三条边界：左为输入归一化（三个字节上限、不可见字符清洗、状态三值），中为双存储与 revision 语义（写 +1、清除留墓碑、CAS 未命中返回现状），右为渠道摘要的两种投影与失败静默。</p>

## Input: Model Output Cannot Be Shown Directly

### Normalization Checks Field by Field

```ts
export function normalizeProgressCardInput(input: { markdown?: unknown; plan?: unknown }) {
  let markdown: string | undefined;
  if (input.markdown !== undefined) {
    if (typeof input.markdown !== "string") {
      throw new ProgressCardInputError("markdown must be a string");
    }
    if (Buffer.byteLength(input.markdown, "utf8") > PROGRESS_CARD_MAX_UTF8_BYTES) {
      throw new ProgressCardInputError(
        `progress card markdown exceeds ${PROGRESS_CARD_MAX_UTF8_BYTES} UTF-8 bytes`,
      );
    }
    const sanitized = stripInvisibleUnicode(input.markdown);
    if (sanitized.trim()) {
      markdown = sanitized;
    }
  }
```

四个决定值得单独看：

1. **类型错就抛，不猜**。`markdown` 是数字、对象都直接 `ProgressCardInputError`，而不是 `String(...)` 强转——强转会把一个 bug 变成一张奇怪的卡片。
2. **先量字节，再清洗**。顺序不能反：清洗可能变短，先清后量会放过"清洗前超限"的输入，而下游（数据库、渠道）看到的是清洗前的另一份副本。
3. **清洗后为空等于没给**。`if (sanitized.trim())`——全是零宽字符的 markdown 不该产生一张"看起来是空的但有内容"的卡。
4. **`stripInvisibleUnicode` 是安全措施，不只是美观**。零宽字符能让一段文本在 UI 上显示成一句、在复制/检索时是另一句；进度卡会被用户当"事实"读，所以必须清掉。

`plan` 的判法同构，但多两层：

```ts
if (input.plan.length > PROGRESS_CARD_MAX_STEPS) {
  throw new ProgressCardInputError(`plan can contain at most ${PROGRESS_CARD_MAX_STEPS} steps`);
}
...
if (typeof record.step !== "string") { ... }
if (Buffer.byteLength(record.step, "utf8") > PROGRESS_CARD_MAX_STEP_UTF8_BYTES) { ... }
const step = stripInvisibleUnicode(record.step);
if (!step.trim()) { ... }
if (!isProgressCardStepStatus(record.status)) { ... }
```

单步空串直接拒绝（`must not be empty`）——一张有 12 个空步骤的卡在 UI 上就是 12 行空白，比报错更糟。`status` 三值之外的值也拒绝，不做"未知按 pending 处理"的兜底：**兜底会让状态机的错悄悄流到展示层**。

### These Two Tool Names Are "Plan" Tools

```ts
const PLAN_PROGRESS_TOOL_NAMES = new Set(["progress_card", "update_plan"]);

export function isAgentPlanProgressToolName(name: string | undefined): boolean {
  return PLAN_PROGRESS_TOOL_NAMES.has(name?.trim().toLowerCase() ?? "");
}
```

调用方据此决定"这次工具调用要不要触发卡片更新 / 要不要在 UI 上表现得像计划"。名字比较做了 `trim().toLowerCase()`，因为工具名来自模型输出，大小写与空白都不保证。

## Store: revision Increments in SQL, No Read-Modify-Write

### Writes Are upserts With the Version in the Expression

```ts
.insertInto("session_progress_cards")
.values({
  session_key: sessionKey,
  markdown: markdown ?? null,
  steps_json: stepsJson,
  revision: 1,
  created_at: now,
  updated_at: now,
})
.onConflict((conflict) =>
  conflict.column("session_key").doUpdateSet((eb) => ({
    markdown: markdown ?? null,
    steps_json: stepsJson,
    revision: eb("session_progress_cards.revision", "+", 1),
    updated_at: now,
  })),
)
```

关键在 `revision: eb("session_progress_cards.revision", "+", 1)`——**递增发生在数据库里**，不是"先读出来 +1 再写"。读后写在两个并发写者下会产生相同 revision，而 revision 是下面 CAS 的唯一依据，重复的 revision 等于 CAS 失效。

首次插入固定 `revision: 1`，走 `.onConflict` 合并成一条语句：一次往返完成"有则改、无则建"。

### Writes Share One Transaction and Create Tables on Demand

```ts
const write = (): { card: ProgressCard | null } | { cleared: true } => {
  ensureOpenClawAgentProgressCardSchemaInTransaction(db);
  ...
```

`ensureOpenClawAgentProgressCardSchemaInTransaction` 在事务内做 schema 确保：进度卡是**可选功能**，老库可能没有这张表；第一次写入时在同一个事务里建表，避免"先建表再写"两步之间的空窗。

### Clearing Leaves a Tombstone, Not a Delete

```ts
.set((eb) => ({
  markdown: null,
  steps_json: null,
  revision: eb("revision", "+", 1),
  updated_at: Date.now(),
}))
.where("session_key", "=", sessionKey);
```

清空把内容置空、revision +1，**行保留**。三个理由：

1. 观察者（客户端订阅）靠 revision 变化知道"有更新"，删行则没有可观察的版本跳变；
2. 下一次写入可以直接 upsert 到同一行，不必先判"这行还在不在"；
3. `created_at` 保留，能回答"这张卡第一次出现是什么时候"。

### CAS Returns Current State Instead of Throwing

```ts
if (!clearProgressCardInTransaction(db, sessionKey, input.expectedRevision) &&
    input.expectedRevision !== undefined) {
  return { card: readSessionProgressCard(db, sessionKey) };
}
return { cleared: true };
```

`clearProgressCardInTransaction` 的 `where` 在 `expectedRevision !== undefined` 时额外加 `revision = expectedRevision`。所以三种结局：

| 输入 | 现状 | 结果 |
| :--- | :--- | :--- |
| 空内容，无 `expectedRevision` | 任意 | 清空 |
| 空内容，`expectedRevision` 匹配 | 有内容、版本相同 | 清空 |
| 空内容，`expectedRevision` 不匹配 | 已变 | **返回当前卡，不清空** |

第三种选择"返回现状"而不是抛冲突错误，是因为这个接口的调用者是模型：它需要看到"现在是什么"才能决定下一步，抛错只会得到一个它无法处理的消息。

actor 内存版是同一套语义：

```ts
if (!input.markdown && !input.steps) {
  if (
    input.expectedRevision !== undefined &&
    (current?.revision !== input.expectedRevision || !presentCard(sessionKey, current))
  ) {
    return { card: presentCard(sessionKey, current) };
  }
  clearSessionActorProgressCardForReset(state);
  return { cleared: true as const };
}
```

连"当前卡其实已经空了"也算不匹配（`!presentCard(...)`）——因为调用方期望"清掉一张有内容的卡"，实际没有可清的东西，返回现状比返回 `cleared: true` 更诚实。

### `presentCard` Defines Emptiness

```ts
function presentCard(sessionKey: string, card: SessionActorMemoryProgressCard | undefined) {
  return card && (card.markdown || card.steps?.length) ? { sessionKey, ...card } : null;
}
```

一张 revision 为 7、markdown 与 steps 都为空的卡，对外就是 `null`。**版本号用于并发，内容用于展示，两者不能混**：如果 `presentCard` 因为 revision 存在就返回对象，客户端会收到一张空卡片。

### The actor Variant Requires an Existing Session

```ts
if (!context.get(sessionKey)?.hot.entry) {
  throw new Error(`progress-card session not found: ${sessionKey}`);
}
```

内存版不能"凭空造一个会话状态"——`context.edit(sessionKey)` 会创建一个空的 actor 状态，而这个状态与真正的会话生命周期脱节。所以在写之前先确认会话是热的。

## Channel: A One-Line Projection

```ts
const steps = normalized.steps ?? [];
const completed = steps.filter((step) => step.status === "completed").length;
const explanation = steps.length
  ? `${completed}/${steps.length} complete`
  : normalized.markdown
    ? stripMarkdown(normalized.markdown, { linkStyle: "label", stripHtml: true })
        .replace(/\s+/g, " ")
        .trim() || "Progress updated"
    : undefined;
return {
  steps,
  ...(explanation ? { explanation } : {}),
  ...(!steps.length && explanation ? { explanationFormat: "plain" as const } : {}),
};
```

四件事：

- **有 steps 时优先用计数**：`3/5 complete`。渠道里的读者不需要每一步的标题，只需要"到哪了"。
- **没有 steps 才用 markdown**，且必须 `stripMarkdown`：渠道不一定渲染 markdown，链接语法会以原文出现。`linkStyle: "label"` 保留链接文字、丢掉 URL（渠道里链接不可点，URL 只是噪音），`stripHtml: true` 去掉内嵌 HTML。
- **空白压成一个空格**：换行与多空格在渠道消息里不会保留，压平避免出现"到处都是空隙"的一段。
- **兜底 `"Progress updated"`**：markdown 清洗后什么都不剩（比如整段是一个链接），也要给一句人话，而不是空字符串。
- `explanationFormat: "plain"` 只在"纯 markdown 投影"时加：有 steps 时那段 `3/5 complete` 是结构化摘要，不算纯文本。

### Invalid Input Is Not Broadcast

```ts
} catch (error) {
  if (error instanceof ProgressCardInputError) {
    return undefined;
  }
  throw error;
}
```

归一化失败 → 返回 `undefined`（"这次没有渠道更新"），而不是把错误抛给渠道发送路径。理由：进度卡是**附加信息**，它坏了不该让消息发不出去。其它异常照抛——那些才是真 bug。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 上限是字符数 | 是 UTF-8 字节：8192 / 单步 512，中文约为字符数的 1/3 |
| 清空就是删行 | 置空内容 + revision+1，行保留（墓碑），观察者靠版本跳变感知 |
| revision 读出来 +1 再写 | 递增是 SQL 表达式 `revision + 1`，避免并发写产生相同版本 |
| CAS 不匹配会报冲突 | 返回**当前卡**并说明未清空；调用方是模型，需要看到现状而非异常 |
| 空内容一定清空 | 带 `expectedRevision` 且不匹配时不清；当前卡本来为空也算不匹配 |
| 有 revision 就返回卡片 | `presentCard` 要求 markdown 或 steps 非空，否则对外是 `null` |
| 不可见字符只是美观问题 | 零宽字符能让显示与内容不一致，必须 `stripInvisibleUnicode` 后再判空 |
| 未知 status 按 pending 处理 | 直接拒绝（`must be one of pending, in_progress, completed`） |
| markdown 原样发到渠道 | `stripMarkdown`（链接留文字去 URL、去 HTML）+ 压空白 + 兜底 `Progress updated` |
| 卡片非法就报错中断 | 渠道投影失败返回 `undefined`，不让附加信息挡住消息发送 |
| 内存版可以给任意会话写 | 必须先有热会话（`hot.entry`），否则 `progress-card session not found` |

## 读这一册要记住的三件事
1. **上限按字节、清洗在判空之前**：8192 / 50 步 / 单步 512 字节；`stripInvisibleUnicode` 之后再判空，空卡不产生。
2. **revision 的三种用法要分清**：写 +1（SQL 表达式）、清空也 +1（留墓碑）、CAS 靠它；不匹配时返回现状而非抛错。
3. **一份内容、三种投影**：卡片（含 steps 结构）、渠道摘要（`3/5 complete` 或去格式纯文本）、冷启动恢复（同一张表）。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Boards](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Boards.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Tools.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Progress card protocol schema](https://github.com/openclaw/openclaw/tree/v2026.12.20/packages/gateway-protocol/src/schema)
- [Session progress in the Control UI](https://docs.openclaw.ai/gateway/control-ui)

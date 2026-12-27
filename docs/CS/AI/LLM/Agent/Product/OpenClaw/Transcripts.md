## Introduction

`src/transcripts/` 58 个非测试源文件（共 72 个），管的是**会议与通话的转写记录**：从"某个来源开始产生一段话"到"这段记录能被检索、能导出、能摘要"的全过程。

它和 Chart 上其它子系统不一样的地方在于，同一个对象要活在三层介质里：

| 层 | 介质 | 由谁负责 |
| :--- | :--- | :--- |
| **捕获** | 内存里的会话态 | `capture*`（active / starting 两个 Map） |
| **落盘** | SQLite（`meeting_transcript_*`）+ 导出 artefact 文件 | `store*` / `library*` |
| **叙述** | 摘要（本地 turns → 模型增强） | `summary*` / `capture-summary` |

三层的**一致性代价**就是这一册的主题：启动期的竞态怎么收敛、写为什么要绕道 state worker、摘要为什么必须撞 revision 才能写、导出为什么要判"路径别名归属"。

## Mental Model

### The Life of One Transcript

```
autoStart 条目 → start（starting → active）→ append utterance × N
              ↘ summary lane（本地正文 → 模型增强，live 每 5 分钟）
                   ↘ SQLite 落盘 → 导出 artefact（JSONL + manifest）
                                     ↘ 检索（游标绑定过滤器 + 字节预算）
```

四个"闸"分布在链上，每一个都对应一类真实故障：

1. **启动闸**（`startingSessions` + `pendingStartRetries`）：start 与 stop 并发时，"这次 start 还算不算数"必须有唯一答案。
2. **写闸**（state worker + lease + owner）：转写是**追加型**数据，多写者必须经由单一 worker 串行化，否则 SQLite 上会出现"谁最后写谁赢"。
3. **摘要闸**（lane generation + revision）：摘要基于快照，快照之外可能已经追加了新的话；写摘要时必须证明"我看的还是那一版"。
4. **检索闸**（游标 scope + 字节上限）：分页游标与过滤器绑定，换过滤器的游标直接判无效，而不是返回可疑结果。

<div style="text-align: center;">

![](./img/openclaw-transcripts.svg)

</div>

<p style="text-align: center;">图 1. 转写的一生：启动双态与重试凭据、会话态与 provider 供给、写经 state worker 与 artefact 导出归属、摘要 lane 的世代与 revision CAS，底部是检索与协议限额的硬数字。</p>

## Capture: Two Maps and One Retry Credential

```ts
export const activeSessions = new Map<string, ActiveTranscriptsSession>();
export const startingSessions = new Map<string, ActiveTranscriptsSession>();
```

两个 Map 而不是一个带状态字段的 Map，是为了让"正在启动"这个中间态**无法被误当作可追加**：append 只认 `activeSessions`，启动期进来的 append 会明确失败，而不是先写进一个还没注册的会话。

启动失败不是简单抛出，而是带一张凭据：

```ts
export class TranscriptStartError extends Error {
  constructor(
    readonly code: "id-conflict" | "admitted-start-failed",
    cause: unknown,
    readonly retry?: {
      session: TranscriptSessionDescriptor;
      revision: string;
      discardOnAbandon: boolean;
    },
  ) {
```

`retry` 里三样东西各有职责：`session`（哪一段）、`revision`（哪一版）、`discardOnAbandon`（放弃时要不要把这半截丢掉）。调用方拿 `retainTranscriptStartRetry` 把它变成可校验的凭据：

```ts
assertCurrent: () => {
  if (!pendingStartRetries.has(owner)) {
    throw new TranscriptStartError(
      "id-conflict",
      new Error("transcript changed or stopped before startup retry"),
    );
  }
},
```

这段的价值在**撤销语义**：重试期间如果用户 stop 了这段转写，`revokeTranscriptStartRetries` 会按 `(stateDir, sessionId, startedAt)` 把这个凭据从 Set 里删掉。之后重试方一调 `assertCurrent` 就拿到 `id-conflict`——**"这段已经不是你当初要启动的那段了"**，而不是把一句话追加到一个已停止的会话里。

三个字段构成的三元组也值得记：`sessionId + startedAt` 才是会话身份（同一 id 可以重启多次），`stateDir` 是"在哪台机器/哪个状态目录"，避免多实例互相撤销。

### Forwarding abort

```ts
export function createStartupAbortScope(parent?: AbortSignal) {
  const controller = new AbortController();
  const abortFromParent = () => controller.abort(parent?.reason);
  if (parent?.aborted) {
    abortFromParent();
  } else {
    parent?.addEventListener("abort", abortFromParent, { once: true });
  }
  return { signal: controller.signal, abort: () => controller.abort(), detach: () => parent?.removeEventListener("abort", abortFromParent) };
}
```

两个容易漏的细节：父 signal **已经 abort** 时直接同步转达（否则监听器永远不会触发）；返回 `detach` 让调用方在结束时摘掉监听器（长活的父 signal 上挂一堆已完成的启动监听器是常驻泄漏）。

### Config: A Single Constant

```ts
const DEFAULT_TRANSCRIPTS_MAX_UTTERANCES = 2_000;

export function resolveTranscriptsConfig(raw: unknown) {
  const config = raw && typeof raw === "object" ? (raw as Record<string, unknown>) : {};
  return {
    enabled: config.enabled !== false,
    maxUtterances: DEFAULT_TRANSCRIPTS_MAX_UTTERANCES,
    autoStart: resolveAutoStart(config.autoStart),
  };
}
```

注意 `maxUtterances` **不从配置读**——它恒等于 2000。这是个刻意的"不可调"：转写长度上限与协议层的 `TRANSCRIPTS_LEGACY_MAX_UTTERANCES` 必须一致，让用户配置一个不同的值只会制造"网关说 2000、客户端以为 5000"的错觉。

`autoStart` 条目里有一条互斥规则：

```ts
return {
  providerId,
  whenOccupied: config.whenOccupied === true,
  sessionId: config.whenOccupied === true ? undefined : readString(config.sessionId),
  ...
```

`whenOccupied: true`（"这个来源被占用时也开"）与 `sessionId`（"接进这个已有会话"）互斥——前者是**新开**一段，后者是**接管**一段，两个语义不能同时成立。缺 `providerId` 的条目被直接丢弃（`undefined` 过滤掉），而不是留个空壳在配置里。

## Provider: Sources Are Plugin-Supplied Capabilities

转写的"来源"（会议 bot、实时识别、手工录入）不是写在 transcripts 模块里的 switch，而是插件能力供给：

```ts
import { acquirePluginCapabilityProviders } from "../plugins/capability-provider-acquisition.js";
import { getTranscriptSourceProvider } from "./provider-registry.js";
import { manualTranscriptSourceProvider } from "./manual-source.js";
```

表达式组合是：**注册表里的 provider + 手工来源**。这带来两个后果：

- **来源的可用性 = 插件的可用性**。插件不可用就不能开这段转写，错误在 start 阶段暴露，不会等到摘要时才发现"没有 provider 能给全文"。
- **多来源可以并存**，因为它们只是同一个接口的实现。`provider-types.ts` 里的 `TranscriptSourceProvider` 定义了 start / append / stop 这套契约，`TranscriptToolAction` / `TranscriptToolCaller` 则让 provider 能把工具调用也写进转写流。

来源定位器要过一道脱敏：

```ts
sanitizeTranscriptSourceLocator(...)
```

`TranscriptSourceLocator` 里可能带 URL、房间号、账号 id。这些会进日志、进导出、进摘要 prompt，所以入库前按白名单字段保留，其余截断——`formatTranscriptAccountId` 里那句 `truncateUtf16Safe(accountId, ACCOUNT_ID_OUTPUT_MAX_CHARS)`（64 字符）是同一取向的小例子。

## Store: Why Writes Must Detour

`store-worker-client.ts` 里所有写都长这样：

```ts
return runOpenClawStateWorkerOperation(
  context,
  (scope) => scope.execute<Key>({ type, input }),
  {
    assertCurrent: assertWriteCurrent,
    createAdmission: createSqliteWorkerWriteAdmission(assertWriteCurrent, [
      context.admission.databasePath,
    ]),
  },
);
```

三层保护各自拦一类错：

- `context.admission.assertCurrent()`：**数据库身份没变**（同一个文件、同一个写令牌）。状态库被换掉（换目录、恢复快照）时，旧句柄上的写必须失败。
- `assertWriteOwner?.()`：**调用方还是这段转写的主人**。启动凭据被撤销后，写也要一起失效。
- `createSqliteWorkerWriteAdmission(..., [databasePath])`：**写许可绑定具体库文件**，且由 worker 串行化——这是"追加型数据不由多个进程直接写"的实现方式。

读则宽松得多：`transcripts.readEntries` 先尝试 `executeExistingOpenClawStateRead`（直达库、低开销），拿不到才回落到 worker 操作：

```ts
return reply?.result
  ? unwrapTranscriptRead(reply.result)
  : read("transcripts.readEntries", { params });
```

**读走快路、写走慢路**是这一层的总原则。代价是读到的可能是"一瞬之前"的状态——对转写列表无所谓，因为它下一秒还会变。

### List Caches Carry Write Tokens

```ts
let transcriptListCache:
  | { key: string; writeToken: string; page: TranscriptReadRequests["transcripts.readEntries"]["output"] }
  | undefined;
```

缓存键是 `key`（查询参数）+ **`writeToken`**。只按 key 缓存会让"新写入的转写在列表里看不到"持续到进程重启；带上写令牌，任何一次写都会自然让旧缓存失配。单槽缓存（只存一份）也是刻意的：转写列表的访问模式是"反复看最新一页"，多槽只会增加失效复杂度。

## Export: Who Owns the Path

导出不是"打开文件写 JSONL"，而是一次带归属检查的声明：

```ts
assertTranscriptExportPathAvailable(...)
hasAliasedCanonicalTranscriptExportPathOwner(...)
```

要防的是**同一物理路径的两种拼写**：大小写不敏感的文件系统上 `Transcripts/` 与 `transcripts/` 是同一个目录；符号链接、`..`、短名（8.3）也能造出别名。`isCaseSensitiveDirectory` 用来判定当前目录是否大小写敏感——**只有在大小写敏感的卷上，两个拼写才真的是两个目标**。

导出状态是"清单 + 待办"：

```ts
parseTranscriptExportManifest(...)
parseTranscriptPendingExports(...)
```

`manifest` 记录已完成的导出（文件名、大小、校验和——`sha256File` / `sha256Hex` 在这个模块里被大量使用），`pendingExports` 记录"已经开始但没写完"的。进程在导出中途死掉时，下次启动靠这两张表判断：哪些文件可以直接信、哪些必须先删掉重来。**没有 pending 这张表，唯一的选择就是"要么信一个半截文件，要么全量重导"**。

流式导出走 chunk 回调：

```ts
async streamExport(command, consume, signal?) {
  ...
  async onChunkAsync(value, chunkSignal) {
    assertCurrent();
    await consume(value as TranscriptExportChunk, chunkSignal);
    assertCurrent();
  },
```

消费前后各 `assertCurrent()` 一次：消费可能很慢（写盘、上传），期间库身份或 owner 可能已经变了；回来再确认一次，才不会把"旧库的尾巴"接在新文件后面。

## Summary: Generations, Snapshots and revision

### One Lane per scope

```ts
type SummaryLane = {
  tail: Promise<void>;
  pending: number;
  generation: number;
  abort?: AbortController;
  live?: { lastSequence: number; stop(): Promise<void>; capture?: {...} };
};
const lanes = new Map<string, SummaryLane>();
```

车道键是 `store.summaryScope(session)`——同一段转写的所有摘要工作**串行**排在同一条 `tail` 上。并行摘要会互相覆盖，因为它们的输入是同一份快照。

`generation` 是"这条车道被作废过几次"的计数。取到车道时先记下世代：

```ts
const generation = lane.generation;
const owned = {
  ...params,
  assertCurrent: () => {
    if (lane.generation !== generation) {
      throw new TranscriptsSummaryChangedError();
    }
    params.assertCurrent?.();
  },
};
```

工作真正开跑前（`lane.tail.then(...)`）如果世代已经变了，`assertCurrent` 直接抛 `TranscriptsSummaryChangedError`。**排队中的过期工作不是"跳过"，而是"报错"**——因为调用方需要知道"你这次摘要没写成"，而不是收到一个静默的成功。

车道还有自清理：`pending` 归零且没有 live 任务时，若 Map 里还是同一条车道就删掉它。否则每段转写都会在内存里留一条空车道。

### Two Summary Levels: Local Fallback Plus Model Enhancement

```ts
const base = summarizeTranscriptTurns(params.session, params.snapshot.turns, params.snapshot.utteranceCount);
...
try {
  if (params.cfg && !isGatewayRestartDraining()) {
    assertTranscriptCaptureEnabled({ config: params.cfg, stateDir: params.stateDir });
    const modeled = await summarizeTranscriptsWithModel({ ... });
    if (modeled) {
      return modeled;
    }
  }
} catch {
  params.abortSignal?.throwIfAborted();
}
return base;
```

四点：

1. `base` 是**确定性**的（按 turns 拼接），永远算得出来，永远不需要网络。
2. 模型摘要只是**增强**：`modeled` 为假（模型没配、返回空）就回落到 `base`。
3. 模型调用抛任何错都被吞掉，只把 abort 重新抛出——**摘要失败不该让一段转写变成错误状态**。
4. Gateway 重启排水期间（`isGatewayRestartDraining()`）直接跳过模型：这段时间的模型调用会把关停拖长。

### The Beat of live Summaries

```ts
const LIVE_SUMMARY_INTERVAL_MS = 5 * 60_000;
```

会话进行中每 5 分钟刷一次摘要，`live.lastSequence` 记录"摘要覆盖到第几条"，`stop()` 让它在会话结束时收尾。这就是用户看到的"会中每五分钟更新一次的纪要"。

### Persisting Collides With revision

拿到快照时同时拿到 `expectedInputRevision`，写入时带它：

```ts
type SummaryParams = {
  ...
  expectedInputRevision?: string;
  assertCurrent?: () => void;
  allowAppends?: boolean;
};
```

不匹配就抛 `TranscriptsSummaryChangedError`——下游要么重算，要么放弃。这和 Sessions 册里的"代际栅栏"是同一个思路：**基于旧快照产生的派生数据，不能盖在新快照上**。

还有一道"排水期的例外"：摘要是 detached 工作，Gateway 正在关停时仍要被准入（`runWithGatewayDetachedWorkAdmission`），否则用户会看到"会议结束了但没有纪要"。

## Library: Cursors Bind to Filters

```ts
export function cursorScope(values: unknown[]): string {
  return createHash("sha256").update(JSON.stringify(values)).digest("hex");
}

export function encodeCursor(scope: string, position: [string, string] | [number]): string {
  return Buffer.from(JSON.stringify([1, scope, ...position])).toString("base64url");
}
```

游标里装的是 `[版本号 1, scope, 位置]`。`scope` 是**过滤器集合的哈希**——换了 `startedAfter` / `query` / `providerId` 之后拿旧游标来翻页，scope 不匹配，直接报错（`transcript_invalid_filter` 一类），而不是返回"从别的位置开始的下一页"。这类 bug 在分页接口里极难被用户描述清楚，所以必须在协议层判死。

字节预算也是硬线（`packages/gateway-protocol`）：

| 常量 | 值 | 作用 |
| :--- | :--- | :--- |
| `TRANSCRIPTS_PAGE_DEFAULT` | 50 | 默认页大小 |
| `TRANSCRIPTS_PAGE_MAX` | 100 | 单页上限 |
| `TRANSCRIPTS_LIST_MAX` | 200 | 列表一次最多 200 条 |
| `TRANSCRIPTS_RESULT_MAX_BYTES` | 1 MiB | 单次结果字节上限 |
| `TRANSCRIPTS_EXPORT_MAX_BYTES` | 4 MiB | 导出流上限 |
| `TRANSCRIPTS_LEGACY_MAX_UTTERANCES` | 2 000 | 老接口条数上限 |
| `TRANSCRIPTS_LEGACY_MAX_TEXT_LENGTH` | 4 000 | 老接口单条文本上限 |
| `TRANSCRIPTS_LEGACY_RESULT_MAX_BYTES` | 25 MiB | 老接口结果上限（一次性返回，故最宽） |

`assertTranscriptByteLimit` / `assertTranscriptByteCount` 在两个位置各判一次：**翻页时**（防止单页超限）与**组装结果时**（防止多条小记录加起来超限）。老接口 25 MiB 的宽限额正是它必须被替换的原因——一次性把整段会议塞进一个响应，客户端内存和网关堆都要陪葬。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 会话只有一个状态 | 两个 Map：`startingSessions` 与 `activeSessions`，append 只认后者 |
| 启动失败重试是无条件的 | 重试必须持凭据，stop 之后 `assertCurrent` 抛 `id-conflict`，不会往已停会话追加 |
| 会话身份是 sessionId | 身份是 `(stateDir, sessionId, startedAt)` 三元组；同 id 重启是新会话 |
| `maxUtterances` 可配 | 恒为 2000（`DEFAULT_TRANSCRIPTS_MAX_UTTERANCES`），配置里读不到 |
| `whenOccupied` 与 `sessionId` 可共存 | 互斥：前者新开、后者接管，同时给时 `sessionId` 被丢弃 |
| 转写来源写在 transcripts 模块里 | 来源是插件能力供给（`acquirePluginCapabilityProviders`）+ 手工来源 |
| 读也走 worker | 读优先 `executeExistingOpenClawStateRead` 直达，写才走 worker |
| 列表缓存按查询参数 | 缓存键含 `writeToken`，任何写入即失效 |
| 导出直接写文件 | 先判路径别名归属（大小写不敏感卷上 `A/` 与 `a/` 同目标），再用 manifest + pending 两表恢复 |
| 摘要是模型产出 | 先算确定性 turns 摘要作 base，模型只是增强；模型失败静默回落，排水期直接跳过模型 |
| 排队中的摘要会静默跳过 | `lane.generation` 变化时抛 `TranscriptsSummaryChangedError` |
| 游标可以跨过滤条件复用 | 游标含过滤器哈希（scope），不匹配即判无效 |

## 读这一册要记住的三件事
1. **中间态要能被识别，不能只靠字段**：`starting` / `active` 拆成两个 Map，让"还不可写"成为结构事实；启动凭据让"这段是否还是你要的那段"可被校验，撤销即失效。
2. **写串行、读走快路**：所有写经 state worker 并绑库身份与 owner；读直达并在缓存键里带写令牌。
3. **派生数据必须证明自己基于哪一版**：摘要靠 lane 世代 + revision CAS，导出靠 manifest + pending，检索靠游标 scope——三处防的都是"旧的东西盖到新的上面"。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md)
- [Voice](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Voice.md)
- [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Transcripts configuration](https://docs.openclaw.ai/gateway/configuration)
- [Web search and tooling docs](https://docs.openclaw.ai/tools/web)

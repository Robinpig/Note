## Introduction

`packages/memory-host-sdk` 有 **93 个非测试源文件、304 KB**（`src/host/` 82 个，根上 11 个，另有一个 `response-snippet.test-harness.ts` 不计）。它对外只有 **10 个子路径**：

| subpath | 给什么 |
| :--- | :--- |
| `runtime-core` | 宿主事实门面：配置、agent/session id、状态目录、插件 api 类型、silent token |
| `runtime-files` | 文件侧门面 |
| `engine-foundation` | 路径、日志、并发、密钥输入、会话更新事件 |
| `engine-storage` | 索引存储：建表、切块、读文件、状态诊断 |
| `engine-embeddings` | 嵌入：远端客户端、批处理、限长、向量编解码 |
| `engine-sessions` | 会话语料：转录枚举、条目渲染、分页流、关键词 |
| `multimodal` / `query` / `secret` / `status` | 四个薄门面：多模态判定、查询词、密钥输入、状态文案 |

定位一句话：**它是给"记忆后端"用的宿主 SDK**。`memory-core` / `memory-lancedb` / `memory-wiki` 这类后端要实现一个记忆系统，需要知道"工作区在哪、会话转录在哪、宿主怎么建日志、密钥怎么取"，但不该 import 宿主内部（`src/config`、`src/sessions`、`src/agents`）。这个包就是那条边界。

### Clearing Up a Name Collision

仓库里有两个 `memory-host-sdk`：

| 位置 | 文件数 | 里面是什么 |
| :--- | :--- | :--- |
| `src/memory-host-sdk/` | **10** | 宿主侧实现：`dreaming.ts`（17 KB 三阶段调度）、`event-store.ts`（11.7 KB）、事件类型，外加 4 个 62–132 字节的桥文件把包里的 `engine-storage` / `secret` / `status` / `multimodal` 转回来 |
| `packages/memory-host-sdk/` | **93** | 就是本册这一层：宿主事实 + 索引引擎 |

那 4 个桥文件小到这种程度：

```ts
export type { MemoryProviderStatus } from "../../packages/memory-host-sdk/src/engine-storage.js";
export * from "../../packages/memory-host-sdk/src/multimodal.js";
```

也就是说宿主侧只多出两件真东西——dreaming 与事件流（这两块归 [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md) 册讲），其余是把包的能力桥回进程内。

七个问题分派出去：

| 你想知道的事 | 落点 |
| :--- | :--- |
| 索引里到底存了哪些表、什么类型 | `memory-schema-base.ts`，**10 张表**，一律 `STRICT` |
| 什么内容会被写进索引、什么被丢掉 | `session-entry-render.ts` 的 `sanitizeSessionText` |
| 一段 markdown 怎么变成块 | `markdown-chunks.ts`，`MEMORY_CHUNKING_VERSION = 7` |
| 中文/日文/韩文查询怎么切词 | `query-expansion.ts` 的 `extractKeywords` |
| 嵌入请求的长度上限到底是什么单位 | `embedding-chunk-limits.ts`：**UTF-8 字节**，不是 token |
| 批量嵌入失败了怎么办 | `batch-runner.ts`：对半递归切分 |
| 索引为什么会被判"失配"、该怪谁 | `types.ts` 的 `MemoryIndexIdentityState`，两族 owner |

## Mental Model

三个正交维度：

1. **谁在用**：`runtime-*` / `engine-foundation` 给宿主事实（配置、路径、日志、密钥、会话事件）；`engine-storage` / `engine-embeddings` / `engine-sessions` 给索引能力；`status` / `query` / `secret` / `multimodal` 是薄门面。后端插件只挑自己要的那几块。
2. **索引什么**：两类语料共用一张 chunks 表——`MemorySource = "memory" | "sessions"`。前者是工作区 markdown，后者是会话转录，靠 `memory_index_sources` 的 `UNIQUE (path, source)` 分开。
3. **什么算"同一次索引"**：由 identity 五键加四个版本闸决定。改配置和改宿主版本导致的失配，收拾方式完全不同。

<div style="text-align: center;">

![](./img/openclaw-memory-host-sdk.svg)

</div>

<p style="text-align: center;">图 1. MemoryHostSdk 的三段流水：两类语料 → 剥洗与切块（恒等键写进 sources/chunks）→ 十张表的索引；下带是检索侧的词法与 deadline、嵌入侧的字节预算与批处理、以及失配归谁。</p>

贯穿全册的一条判据：**这个包不决定"记什么"，只决定"怎么把已经存在的东西变成可检索的块，并且能判断这份索引还算不算数"**。策略在上层（memory 插件、配置），机制在这层。

## Sessions Into the Index: Strip, Judge, Project

### Strip: Five Kinds Never Enter the Index

会话转录里混着大量"不是人说的话"：系统信封、定时任务提示、心跳探针、执行完成事件。它们进了索引只会污染召回。`sanitizeSessionText` 一次处理干净：

```ts
const GENERATED_SYSTEM_MESSAGE_RE = /^System(?: \(untrusted\))?: \[[^\]]+\]\s*/;
const DIRECT_CRON_PROMPT_RE = /^\[cron:[^\]]+\]\s*/;

function sanitizeSessionText(text: string, role: "user" | "assistant"): string | null {
  const strippedInbound = role === "user" ? stripInboundMetadata(text) : text;
  const strippedInternal = stripInternalRuntimeContext(strippedInbound);
  const normalized = normalizeSessionText(strippedInternal);
  if (!normalized) return null;
  if (role === "user" &&
      (GENERATED_SYSTEM_MESSAGE_RE.test(normalized) ||
       DIRECT_CRON_PROMPT_RE.test(normalized) ||
       isHeartbeatUserMessage({ role, content: normalized }, HEARTBEAT_PROMPT))) {
    return null;
  }
  if (role === "assistant" && normalized === HEARTBEAT_TOKEN) return null;
  const withoutSystemEnvelope = normalized.replace(GENERATED_SYSTEM_MESSAGE_RE, "").trim();
  if (isExecCompletionEvent(withoutSystemEnvelope)) return null;
  return strippedInternal;
}
```

丢弃的五类：`System: [...]` 信封、`[cron:...]` 直投提示、心跳用户消息、只回心跳 token 的 assistant 消息、exec 完成事件。返回 `null` 的语义是"这一条不存在"，不是"这一条为空字符串"——空串会被当成一条有效记录。

注意顺序：**先剥元数据，再判丢弃，最后返回剥过的原文**。返回的不是 `normalized`（那是折叠空白后的标尺），而是 `strippedInternal`，保留原始换行——因为索引要按行号定位。

### Judge: Who Said This Message

`classifySessionMessageOrigin` 给每条消息打四类标签之一：

```ts
export type MemoryOriginClass = "owner" | "agent" | "untrusted" | "system";
```

规则很短但每条都有理由：

| 条件 | 归类 |
| :--- | :--- |
| assistant + `__openclaw.turnTainted === true` | `untrusted`（这一轮被污染过，回复不可信） |
| assistant，且本轮 origin 是 `owner` | `agent`（是 agent 的话，但由 owner 触发） |
| assistant，本轮 origin 是其它 | 继承本轮 origin |
| user + `provenance.kind === "internal_system"` | `system` |
| user + `__openclaw.senderIsOwner === true` | `owner` |
| 其余 user | `untrusted` |

`turnTainted` 优先于一切：一旦这一轮被标记污染，assistant 的话一律降为 `untrusted`，哪怕触发者是 owner。

### Judge the Session: Five Kinds Plus the cron Closure

```ts
export type MemorySessionKind = "interactive" | "cron" | "heartbeat" | "subagent" | "unknown";
```

分类不是看单个键，因为"cron 生成的会话"会 spawn 子会话：

```ts
const generatedByCronRun = cronGeneratedSessionKeys.has(sessionKey);
// …
sessionKind: generatedByCronRun
  ? "cron"
  : typeof entry.heartbeatIsolatedBaseSessionKey === "string" && entry.heartbeatIsolatedBaseSessionKey.trim()
    ? "heartbeat"
    : generatedByDreamingNarrative || Boolean(entry.spawnedBy)
      ? "subagent"
      : sessionKey.includes(":subagent:")
        ? "subagent"
        : "interactive",
```

`collectCronGeneratedSessionKeys` 沿 `parentSessionKey` / `spawnedBy` 递归推导，带 `visited` 去重，最后再扫一遍子键表把"父是 cron"传播给所有后代。所以"cron 跑出来的会话再 spawn 的子代理"也算 cron，不会因为中间多一层就漏掉。

### Gate: incognito Sessions Throw

```ts
export function assertBoundIncognitoMemorySyncAccess(scope, method, replacement) {
  if (captureMemoryOwner(scope)) {
    throw new IncognitoSessionSyncAccessError(method, replacement);
  }
}
```

无痕会话不是"跳过索引"，是**抛异常**。跳过会被静默忽略成"这条会话没记忆"，抛错才能让调用方知道自己碰到了禁区，并且错误里带上替代方法名（`…Async`）。

### Projection: Paging and Yielding

渲染是流式的，一页 512 KiB：

```ts
const SESSION_ENTRY_PAGE_CHARS = 512 * 1024;
const SESSION_ENTRY_PAGE_LINE_OVERHEAD_CHARS = 32;
const SESSION_ENTRY_PARSE_YIELD_LINES = 250;
```

每行按"字符数 + 32 字节开销"计入页预算（开销是给行号与来源元数据留的位置），每解析 250 行让出一次事件循环。页里带 `lineMap`，切块之后用 `remapChunkLines` 把块的行号映射回真实转录行号——否则索引里记的是"第 3 页第 12 行"，读回来对不上文件。

## Chunking: Version 7 and CJK Accounting

```ts
export const MEMORY_CHUNKING_VERSION = 7;
```

这个数字是全库的失效开关：改切块算法就 +1，所有既有索引的 identity 立刻判 `chunking_version` 失配。

### curated markdown Splits by Entry, Then by Length

`curatedMarkdownEntrySpans` 用两个信号认结构：`- ` 开头是 `entry`，`#`（1–6 级）是 `section`。先切成语义条目，再在条目内做定长窗口：

```ts
const maxChars = Math.max(32, chunking.tokens * CHARS_PER_TOKEN_ESTIMATE);
const overlapChars = Math.max(0, chunking.overlap * CHARS_PER_TOKEN_ESTIMATE);
```

`maxChars` 有 32 的下限——配置写 0 或负数不会变成"不切"，而是退成最小窗口。

字符数不是 `text.length`：`estimateStringChars` 来自 `normalization-core/cjk-chars`，按 CJK 字符加权。同一个 200 "字符"的窗口，中文实际占的宽度比英文大得多，用 UTF-16 长度算会切出两倍大的块。

每块 `hash = sha256Hex(text)`。这个哈希是增量同步的唯一依据：文本没变就不重嵌入。

## Index Schema: Ten Tables, All STRICT

```sql
CREATE TABLE IF NOT EXISTS memory_index_chunks (
  chunk_rowid INTEGER PRIMARY KEY,
  id TEXT NOT NULL UNIQUE,
  path TEXT NOT NULL,
  source TEXT NOT NULL DEFAULT 'memory',
  start_line INTEGER NOT NULL,
  end_line INTEGER NOT NULL,
  hash TEXT NOT NULL,
  model TEXT NOT NULL,
  text TEXT NOT NULL,
  embedding BLOB NOT NULL,
  updated_at INTEGER NOT NULL
) STRICT;
```

| 表 | 职责 |
| :--- | :--- |
| `memory_index_meta` | 键值元数据（identity 的落点） |
| `memory_index_sources` | 文件级指纹：`path` / `source` / `hash` / `mtime` / `size`，`UNIQUE (path, source)` |
| `memory_index_chunks` | 块本体：行号区间、hash、model、text、`embedding BLOB` |
| `memory_index_chunks_vec` | 向量索引（sqlite-vec） |
| `memory_index_fts` / `memory_index_paths_fts` | 正文 FTS 与路径 FTS |
| `memory_index_chunk_recall_metadata` | 召回元数据：`triggers` / `project_key` / provenance |
| `memory_index_chunk_provenance` | 来源分类（originClass + sessionKind + observedAt） |
| `memory_index_state` | 单行 `CHECK (id = 1)` 的 `revision` |
| `memory_embedding_cache` | 嵌入缓存，主键 `(provider, model, provider_key, hash)` |

三个设计后果：

1. **`STRICT` 不是装饰**。SQLite 默认弱类型，`STRICT` 表会拒收"往 INTEGER 列塞字符串"。索引表由多个后端写入，弱类型迟早攒出脏行。
2. **`embedding BLOB` 是第 7 版才有的**。旧库是 `embedding TEXT NOT NULL`（JSON 数组）。`storageShape()` 把库判成 `absent` / `legacy` / `binary` 三态，迁移时逐行 `decodeMemoryEmbedding` → `encodeMemoryEmbedding`，并且给 legacy 表挂三个 revision 触发器（insert/update/delete 各一个）让 `memory_index_state.revision` 跟着动。单条向量迁移上限 `1024 * 1024` 字节。
3. **召回列是按需注入的**。`buildMemoryStorageSchema` 只在调用方声明了 `inlineRecallColumns` 时，才把 `importance`（`CHECK 1..10`）/ `triggers` / `project_key` 追加进 chunks 的 DDL——同一个 schema 生成器要服务不同后端，不能强塞列。

### curated Annotations: Carrier Before Write, Column After

工作区 markdown 里可以写：

```md
<!-- trigger: 部署失败, 回滚 -->
<!-- importance: 8 -->
<!-- project: openclaw/memory -->
```

`stripMemoryAnnotationCarriers` 在切块前把这三个 HTML 注释整段剥掉（连同行内的 `-->` 边界处理），只留正文；值进 `recall_metadata` 表的列。所以**注释不会被嵌入，但会影响召回排序**。非法 project 键归一到 `!invalid-project-annotation`。

### The Postgres Variant: Path Expression Indexes

同一套 schema 还要能落在 Postgres 上。路径匹配不能靠 `ILIKE`，于是把三条归一化表达式做成索引键：

```ts
const normalized = `pg_catalog.lower(pg_catalog.normalize(pg_catalog.regexp_replace(pg_catalog.replace(pg_catalog.btrim(${column}), E'\\\\', '/'), '^\\./', ''), 'NFC'))`;
const keys = [normalized, basename, stem].map((value) => `pg_catalog.md5(${value})`);
```

反斜杠转正斜杠、去 `./` 前缀、NFC 归一、转小写，然后对"全路径 / basename / 去扩展名的 stem"各算 md5，建三个表达式索引（`exact_path` / `basename` / `stem`）。换到 Postgres 时 `memorySchemaSource` 从生成好的 catalog 里改名取表（`pnpm db:postgres:gen` 是前置动作，缺 catalog 直接抛）。

## Retrieval: Lexical Search and deadline

### `extractKeywords` Splits Three Ways for Three Languages

```ts
for (const part of parts) {
  const han = /^[\u4e00-\u9fff]+$/.test(part);
  if (!japanese && han && !useTrigram) {
    tokens.push(...Array.from(part));           // 中文：先按单字
  } else {
    tokens.push(part);
  }
  if (han && !useTrigram) {
    for (let i = 0; i < part.length - 1; i++) {  // 再补双字
      tokens.push(part.slice(i, i + 2));
    }
  }
}
```

| 语言 | 切法 | 为什么 |
| :--- | :--- | :--- |
| 中文 | 单字 + 双字滑窗（trigram tokenizer 时整段） | unicode61 分词器不切中文，单字召回太散、双字补回精度 |
| 日文 | 假名段 / 汉字段 / 拉丁段分别切 | 三种字符集混写，整体当词会全丢 |
| 韩文 | 去尾助词后再入词，词干与全词都留 | 助词让同一个词变形 |
| 其它 | 按空白与标点切，过停用词 | — |

停用词三张表：`STOP_WORDS_GENERAL`（英文常见虚词）+ `STOP_WORDS_KO` + `STOP_WORDS_JA_ZH`。`isQueryStopWordToken` 是唯一判定口，`extractKeywords` 末尾统一过滤并去重。

### deadline: A Reference-Counted Pause

检索要花钱（嵌入查询本身要发请求），所以允许上层喊停：

```ts
return {
  report(action) {
    if (action === "pause") {
      depth += 1;
      if (depth !== 1) return;
    } else if (depth === 0 || --depth !== 0) {
      return;
    }
    for (const listener of listeners) listener(action === "pause" ? "pause" : "resume");
  },
  subscribe(listener) {
    listeners.add(listener);
    if (depth > 0) listener("pause");   // 晚订阅的也要立刻知道"现在是暂停态"
    return () => listeners.delete(listener);
  },
};
```

两层嵌套 pause 只有第一次广播，最后一次 resume 才广播——不会因为多个组件各自暂停而提前恢复。`MEMORY_SEARCH_DEADLINE_CONTROL` 本身是从宿主的 embedding provider 运行时类型里再导出的常量，语义与 [AiCore](/docs/CS/AI/LLM/Agent/Product/OpenClaw/AiCore.md) 侧一致。

## Embedding: Byte Budget, Batching, Egress Policy

### `maxInputTokens` Is Really a Byte Limit

```ts
export function enforceEmbeddingMaxInputTokens(
  provider: Pick<EmbeddingProvider, "id" | "maxInputTokens">,
  chunks: MemoryChunk[],
  hardMaxInputTokens?: number,
): MemoryChunk[] {
  const maxInputTokens = /* min(provider 上限, 调用方硬上限) */;
  for (const chunk of chunks) {
    if (hasNonTextEmbeddingParts(chunk.embeddingInput) ||
        estimateUtf8Bytes(chunk.text) <= maxInputTokens) {
      out.push(chunk);
      continue;
    }
    for (const text of splitTextToUtf8ByteLimit(chunk.text, maxInputTokens)) { … }
  }
}
```

变量名叫 `maxInputTokens`，比较时用的是 `Buffer.byteLength(text, "utf8")`。这不是笔误：端点按字节拒收超长输入，而 token 数在客户端只能估。名字沿用上游字段，判断用字节。

超限的一段会被二分切：

```ts
while (low <= high) {
  const mid = Math.floor((low + high) / 2);
  const bytes = estimateUtf8Bytes(text.slice(cursor, mid));
  if (bytes <= maxUtf8Bytes) { best = mid; low = mid + 1; } else { high = mid - 1; }
}
best = avoidTrailingHighSurrogateBreak(text, cursor, best);
```

两处细节：**用二分而不是线性累加**（长块也只做 log n 次字节估算）；**切点避开高位代理**（`avoidTrailingHighSurrogateBreak`），否则会切出半个 emoji/surrogate pair，发到端点直接 400。每一段重新算 `hash = sha256Hex(text)`，所以子块是独立可缓存的。

### Batching: Halve on Failure

```ts
const runGroup = async (group: TRequest[], groupIndex: number, depth = 0): Promise<void> => {
  try {
    await params.runGroup({ group, groupIndex, groups: groups.length, byCustomId, … });
  } catch (error) {
    if (group.length <= 1 || !params.shouldSplitGroupOnError?.(error, group)) {
      throw error;
    }
    const splitAt = Math.ceil(group.length / 2);
    const parts = [group.slice(0, splitAt), group.slice(splitAt)];
    params.onSplitGroup?.({ error, group, parts, groupIndex, groups: groups.length, depth });
    for (const part of parts) await runGroup(part, groupIndex, depth + 1);
  }
};
```

一次批请求里只要有一条超限，整批就失败。这里的处理是**递归二分**：整批失败 → 拆两半重试 → 直到单条才抛。语义上等价于"找出那条坏数据，其余照常入库"。`shouldSplitGroupOnError` 是给"这条错误不值得拆"（比如鉴权失败）留的闸，`depth` 只进调试信息。

分组上限两个维度：`maxRequests`（条数）与 `maxJsonlBytes`（单个 JSONL 文件字节）——批接口是"上传一个 jsonl 文件"，两个都必须卡。

### Exactly One Egress Path

`withRemoteHttpResponse` 用的是宿主的 `fetchWithSsrFGuard`，策略从 base URL 派生：

```ts
export const buildRemoteBaseUrlPolicy: (baseUrl: string) => SsrFPolicy | undefined =
  ssrfPolicyFromHttpBaseUrlAllowedHostname;
```

`resolveEmbeddingProviderSsrFPolicy` 再叠加 `allowPrivateNetwork`（来自 provider 配置 `request.allowPrivateNetwork`），并处理环境代理（`trusted_env_proxy` 模式）。也就是说：**嵌入客户端没有"直连"选项**，想打自建模型服务必须显式把私网许可打开。

## identity: Whose Fault on a Mismatch

```ts
export type MemoryIndexIdentityState =
  | { status: "valid" }
  | { status: "missing"; code: "metadata_missing"; owner: "openclaw" }
  | ({ status: "mismatched"; reason: string } & (
      | { code: "provenance_version" | "chunking_version" | "embedding_input_format" | "embedding_weights";
          owner: "openclaw"; chunkingVersionOnly?: boolean; lexicalCompatible?: boolean }
      | { code: "model" | "provider" | "provider_settings" | "sources" | "scope"
              | "chunking" | "vector_dims" | "fts_tokenizer";
          owner: "configuration" }
    ));
```

两族 owner 就是两种处置：

| owner | 码 | 含义与处置 |
| :--- | :--- | :--- |
| `openclaw` | `provenance_version` / `embedding_input_format` / `embedding_weights` | 宿主升级导致语义变了，只能重建 |
| `openclaw` | `chunking_version` | 同上，但可能带 `chunkingVersionOnly` + `lexicalCompatible`：**纯切块版本变化时 FTS 仍兼容**，只重建向量即可 |
| `configuration` | `model` / `provider` / `provider_settings` | 换了嵌入模型或端点，向量维度/语义都变 |
| `configuration` | `sources` / `scope` / `chunking` / `vector_dims` / `fts_tokenizer` | 覆盖面或索引参数被改 |

`missing` 的 `code` 恒为 `metadata_missing`，`owner` 恒为 `openclaw`——一份没有元数据的索引不可能是"配置错"，它要么是老库，要么是被清过。

配套的 `MemoryVectorIndexState` 是四态：`empty` / `complete` / `incomplete` / `unverified`；`resolveMemoryIndexSearchDiagnostic` 把它翻成"能不能检索、为什么不能"的文案，`formatMemoryIndexRebuildGuidance` 给出重建指令。**状态与文案分家**：状态给程序判断，文案给人看。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| `memory-host-sdk` 只有一个 | 两个：`src/memory-host-sdk/` 10 个文件（dreaming + event store + 4 个桥），`packages/memory-host-sdk/` 93 个文件 |
| `maxInputTokens` 是 token 配额 | 实际按 `Buffer.byteLength(text, "utf8")` 比，是**字节**上限 |
| chunks 表一直存 BLOB | 第 7 版才改成 BLOB；旧库是 JSON `TEXT`，靠 `storageShape` 三态迁移 |
| 所有会话都会进索引 | 五类内容被丢弃（系统信封 / `[cron:…]` / 心跳消息 / 心跳 token 回复 / exec 完成事件），无痕会话直接抛错 |
| 切块按字符长度算 | 用 CJK 加权估算，且有 32 字符下限；`MEMORY_CHUNKING_VERSION = 7` 一改就全库失配 |
| `<!-- project: -->` 会被当成正文嵌入 | 是 carrier：解析进 `recall_metadata` 列后从正文剥掉 |
| identity 失配都是配置写错 | 一半是 `owner: "openclaw"` 的版本闸；纯 chunking 版本变化时 FTS 仍兼容，只重建向量 |
| 批嵌入失败即整体失败 | 对半递归切分到单条才抛，其余条目照常入库 |
| 嵌入请求可以直连任意内网地址 | 全走 `fetchWithSsrFGuard`，私网需显式 `allowPrivateNetwork` |
| `readTranscriptStatsBatchReadOnlySync` 还能长期用 | 已 deprecated（兼容日 2026-12-31），主线程调用会打 `plugin-sdk-deprecation` 警告 |
| cron 生成的会话只算它自己 | 沿 `parentSessionKey` / `spawnedBy` 传递闭包，后代也算 cron |

## 读这一册要记住的三件事
1. **两类语料、一张表**：`memory`（工作区 markdown）与 `sessions`（会话转录）共用 chunks，靠 `source` 与 `UNIQUE (path, source)` 分开。会话侧的价值全在"入索引前那一遍剥洗"——剥错一条，召回就会带着系统噪声。
2. **索引能不能信，看 identity 而不是看有没有数据**：`valid` / `missing` / `mismatched` 三态，两族 owner。重建指令由状态推导，不由人记忆。
3. **长度、时间、出站都有硬数字**：块窗口 `tokens × CHARS_PER_TOKEN_ESTIMATE`（下限 32）、页 512 KiB、每 250 行让出、批按 `maxRequests` + `maxJsonlBytes` 分组、单条向量迁移 1 MiB、所有远端请求过 SSRF 闸。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md)
- [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [PluginSDK](/docs/CS/AI/LLM/Agent/Product/OpenClaw/PluginSDK.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [SQLite STRICT tables](https://www.sqlite.org/stricttables.html)
- [SQLite FTS5](https://www.sqlite.org/fts5.html)
- [sqlite-vec](https://github.com/asg017/sqlite-vec)
- [PostgreSQL expression indexes](https://www.postgresql.org/docs/current/indexes-expressional.html)

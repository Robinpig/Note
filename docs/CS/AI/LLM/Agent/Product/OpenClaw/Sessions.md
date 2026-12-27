## Introduction

Session 是 OpenClaw 里**唯一跨进程、跨重启、跨渠道都存在的实体**。一条消息从 Discord 进来、被 agent 处理、写出工具结果、隔天在 Control UI 里被翻出来，中间换了进程、换了 harness、可能还换了模型——能把这些串成一条连续对话的，只有 session。

> 版本基线：v2026.12.20（commit `23b5b23`）。路径相对 `E:/Projects/openclaw-2026.12.20`。

这一册讲的是「session 怎么被存、怎么被读、什么时候被搬走」。具体策略（压缩怎么压、上下文怎么装）在 [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)；怎么落进 SQLite / Postgres 在 [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)。这里只回答三个问题：

1. **一个 session 的身份是什么**——key 的语法与作用域；
2. **它的历史存在哪、怎么被读出来**——accessor 分层与 worker 化；
3. **它什么时候被裁、被搬、被删**——维护、可见窗口、归档与淘汰。

session 相关代码分成两个目录，职责不同，读代码时最容易走错：

| 目录 | 非测试 `.ts` | 体积 | 管什么 |
| :--- | :--- | :--- | :--- |
| `src/config/sessions/` | **953** | 6.2 MB | 持久层：accessor、读写投影、可见游标、维护、归档、冷存、worker |
| `src/sessions/` | **176** | 1.06 MB | 会话运行时：controller、消息注入、turn 转录、diff |

`config/sessions/` 里非测试的 `session-accessor.sqlite-*.ts` 有二十余个，每个只管一件事（读、写、投影、可见游标、重置窗口、维护触发、归档、冷存）。这种「一个 accessor 一件事」的切法不是洁癖，是因为**任何一处逻辑写错都会直接毁掉用户历史**。而 `src/sessions/` 那 176 个文件是**一轮对话正在跑的时候**用的（`session-controller.operation.ts`、`message-injection`、`user-turn-transcript`），它不碰库结构，只碰这一轮的读写顺序。

<div style="text-align: center;">

![](./img/openclaw-sessions.svg)

</div>

<p style="text-align: center;">图 1. Sessions 全景：左侧是 key 的三段语法与作用域判定，中间是 accessor 分层读路径与两条 worker 通道，右侧是维护、可见窗口、归档淘汰与投递代际四道治理，底部是两库拓扑与「pin 优先于淘汰」的例外。</p>

## Session Key: Three-Segment Grammar

`agent:<agentId>:<rest>` 是唯一格式。`LEGACY_IMPLICIT_AGENT_ID = "main"` —— 老数据里没有 agentId 的 key 一律归到 `main`，`DEFAULT_AGENT_ID` 就是它的别名。这条兼容线必须在读路径上永远成立，否则升级即失忆。

`rest` 段决定 session 属于哪类对话，由 `buildAgentPeerSessionKey` / `buildGroupHistoryKey` / `resolveThreadSessionKeys` 分别生成：

| 场景 | rest 形态 | 说明 |
| :--- | :--- | :--- |
| 私聊 | 对端 id | 与 peer 一一对应 |
| 群聊 | 群 id | 群内共享一条历史 |
| 线程 / 话题 | 群 id + thread 标识 | 与群主体分开记账 |
| 子代理 | `subagent:<…>` | 见 [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md) |
| ACP | `acp:<uuid>` | 见 [Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md) |
| dashboard 派生 | `dashboard:<…>` | Control UI 里的可见 spawn 会话 |

`classifySessionKeyShape` 给 key 分类，`isUnscopedSessionKeySentinel` 认「未加 agent 前缀」的老 key，`scopeLegacySessionKeyToAgent` 负责把它补成新格式。**这三个函数合起来是一条迁移通道**：读老 key → 补作用域 → 写新 key，不需要停机重写全库。

还有两个 ID 概念必须分清：

- **storeKey**：落库的键，带 agent 前缀；
- **requestKey**：请求里用的键，可能不带前缀。

`toAgentRequestSessionKey` 与 `toAgentStoreSessionKey` 是这对转换，`agentSessionKeysMatchByRequestKey` 负责比较时先归一。混用这两个就是「明明同一个会话却查到空历史」的经典成因。

`SESSION_ROUTING_CHANGED_ERROR_REASON = "session-routing-changed"`：一轮跑到一半，session 的渠道路由变了（比如用户把话题从 A 群移到 B 群），此时**必须让这一轮失败**而不是写到新路由上——否则历史会分叉成两段谁都不完整。这个错误码是给上层做重试决策用的。

## Two-Database Topology

session 数据不在一张表里躺着，它跨两个库：

| 库 | 内容 | 路径解析 |
| :--- | :--- | :--- |
| state 库 | 全局状态、偏好、pin、插件状态 | `resolveOpenClawStateSqlitePath` |
| agent 库 | 每 agent 的 session 行与 transcript 条目 | `resolveOpenClawAgentSqlitePath` + `resolveSessionStorePathCore` |

写入前一律 `assertDatabasePathIdentity`：拿到数据库路径句柄后比对身份，**防止「同一个路径已经是另一个库」这种热替换**（备份还原、容器重建都会制造这种局面）。

跨库操作靠 `StoreWriterQueue`（`runQueuedStoreWrite`）串行化，避免两个子系统同时改同一 session 行。

## Accessor Layers

读路径被拆成四层，每层职责单一：

| 层 | 代表文件 | 干什么 |
| :--- | :--- | :--- |
| 入口 facade | `session-accessor.ts` + 各 `*.conformance` 测试 | 对外 API、行为一致性约束 |
| 分域实现 | `sqlite-entry-read` / `sqlite-entry-write` / `sqlite-projection-read` / `sqlite-active-context-read` / `sqlite-visible-cursor` / `sqlite-reset-window` / `sqlite-replacement-projection` | 按「读什么」切分，不按表切 |
| 查询缓存 | `getExactSessionEntryQueries` / `getSessionEntryWriteQueries` / `createSqliteQueryCache` | 预编译语句按连接缓存 |
| worker | `session-transcript.worker.ts`（33 KB）、`session-entry-read.worker.ts`（30 KB）、`session-accessor.sqlite-archive.worker.ts` | 重活出主线程 |

「按读什么切分」是关键设计：`projection-read` 服务于 Control UI 的列表投影，`active-context-read` 服务于模型上下文，`visible-cursor` 服务于分页。**三种读者对同一份数据要的形状完全不同**，混在一个 accessor 里就只能互相迁就。

### worker Lifetime

归档与冷存由独立 worker 承担，参数写得很硬：

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `SQLITE_ARCHIVE_TASK_TIMEOUT_MS` | **180 s** | 单个归档任务硬超时 |
| `SQLITE_WORKER_RETIREMENT_GRACE_MS` | **5 s** | 停用宽限，给在途任务收尾 |
| `MAX_TASK_ARCHIVE_RECORD_BYTES` | **8 MiB** | 单条归档记录上限 |
| `MAX_MATERIALIZED_ARCHIVE_BATCH_BYTES` | **256 MiB** | 单批物化上限 |
| `SESSION_STORE_TEMP_STALE_MS` | **5 min** | 临时文件超过即判定为残留可清 |

180 秒超时配 256 MiB 批量，隐含的吞吐假设是「归档属于后台整理，不追求快，只要求不把主线程和内存拖垮」。

### Constants Follow Boundaries, Not constants.ts

上表那些数字有一个共同点：**它们不在一个公共常量文件里，而是各自住在唯一使用它的那个模块**。

```ts
// session-accessor.sqlite-visible-cursor.ts
export const DEFAULT_VISIBLE_MESSAGE_MAX_MESSAGES = 1_000;
export const DEFAULT_VISIBLE_MESSAGE_MAX_BYTES = 1_000_000;

// session-accessor.sqlite-model-context-navigation.ts
export const MODEL_CONTEXT_PAYLOAD_BATCH_SIZE = 400;

// session-accessor.sqlite-maintenance-age.ts
export const SESSION_ENTRY_MAINTENANCE_INTERVAL_MS = 30 * 60 * 1_000;

// session-accessor.sqlite-maintenance-batches.ts
export const MAX_SESSION_MAINTENANCE_BATCH_ENTRIES = 64;

// session-accessor.sqlite-archive-worker-lifetime.ts
export const SQLITE_ARCHIVE_TASK_TIMEOUT_MS = 180_000;
export const SQLITE_WORKER_RETIREMENT_GRACE_MS = 5_000;

// session-accessor.sqlite-archive-stream.ts
export const MAX_TASK_ARCHIVE_RECORD_BYTES = 8 * 1024 * 1024;

// session-accessor.sqlite-archive-artifact.ts
export const MAX_MATERIALIZED_ARCHIVE_BATCH_BYTES = 256 * 1024 * 1024;

// artifacts.ts
export const SESSION_STORE_TEMP_STALE_MS = 5 * 60 * 1000;
```

这个分布本身就是信息：**可见窗口的两个上限同住一处**（它们是同一次分页的两个维度，一起改才有意义），**worker 的两个时间预算同住一处**（硬超时与退休宽限是一对，差值就是在途任务的收尾时间），**字节上限则一分为二**——单条记录 8 MiB 管「一条归档不许撑爆内存」，物化批量 256 MiB 管「一批不许撑爆堆」，两者作用在不同层次，所以分居两个文件。

反过来说，`SESSION_STORE_TEMP_STALE_MS` 落在 `artifacts.ts` 这种通用文件里，说明它服务的不止 session——临时文件残留判定是跨子系统的规则，放回 session 目录反而会让别的调用方绕路引用。

## Three Read Windows

同一份历史，三种读者拿到的是三种裁剪结果：

| 窗口 | 默认值 | 服务对象 |
| :--- | :--- | :--- |
| 可见消息窗口 | `DEFAULT_VISIBLE_MESSAGE_MAX_MESSAGES = 1_000`、`DEFAULT_VISIBLE_MESSAGE_MAX_BYTES = 1_000_000` | Control UI 翻页 |
| 模型上下文载荷 | `MODEL_CONTEXT_PAYLOAD_BATCH_SIZE = 400` | 每批 400 条喂给上下文装配 |
| 有界上下文 | `agents.defaults.compaction.maxActiveTranscriptBytes` | 见 ContextEngine 的字节硬闸 |

三个数字互相独立是刻意的：UI 一次翻 1000 条不觉得卡，模型一次只能吃 400 条否则 token 爆，字节闸又是另一套单位。**把它们统一成一个「历史条数」配置，必然有一边被牺牲**。

`sqlite-replacement-projection` 单独存在是因为：transcript 条目被替换（压缩重写、脱敏回填）之后，投影必须重建。它是「写入的副作用读路径」，不是普通读。

## Maintenance and Eviction

维护是定时 + 增量：

| 项 | 值 |
| :--- | :--- |
| `SESSION_ENTRY_MAINTENANCE_INTERVAL_MS` | **30 min** |
| `MAX_SESSION_MAINTENANCE_BATCH_ENTRIES` | **64** |

每半小时扫一批、每批不超过 64 条——**扫太猛会跟正在跑的对话抢锁**。维护动作（`sqlite-lifecycle` / `maintenance-kick` / `maintenance-age`）包括：老化判定、过期清理、归档候选挑选。

淘汰（eviction）不是简单按时间删。`session-history-eviction.ts` 的流程：

1. `buildProjectedAgentRunIndex` + `resolveProjectedAgentRunProgressState` —— 先看哪些 session 还有在跑的 run；
2. `preparePersonalSessionPins` —— 取用户手动 pin 的 session；
3. `measureSessionPhysicalDiskUsage` + `hasRetainedSessionTranscriptArchives` —— 算真实占用（含已归档副本）；
4. `materializeSessionHistoryEvictionPlan` —— 出计划；
5. `publishSessionStateArchives` 落归档 → 再从活跃库摘掉。

**pin 是硬豁免**：用户钉住的会话在任何磁盘压力下都不被搬走。这条规则放在第 2 步而不是第 4 步，是为了让「计划」从一开始就不包含它们，而不是执行时再跳过——少一个分支，少一类事故。

整个过程在 `runWithSessionControllerCleanup` + `runSessionMutation` 里跑：**淘汰属于 session 变更，必须和正在进行的对话互斥**。`withSqliteTranscriptArchiveSession` 保证归档期间拿到的是同一份 session 视图。

## Delivery Generations

同一个 session 可能被多个写者碰：主循环、后台 cron、子代理 announce、Control UI 的手动操作。谁写进去的算数？

`session-delivery-generation.ts` 用**代际号**做栅栏：每次投递消耗一个 generation，写回时校验代际未变。`collectDeliveryFencingMutationKinds` 列出「哪些变更会让在途投递作废」（换 store 拓扑、换 owner、重置窗口等），`isSessionStoreTopologyChange` 判定拓扑变更。

这套机制解决的是**陈旧写者**问题：cron 在 A 时刻读到 session 内容，B 时刻用户手动清空了会话，cron 再把结果写回去就会「复活」已清空的历史。代际号让这次写入直接失效。

## pending inputs and actor/replica

`session-accessor.pending-inputs.ts`（32 KB）+ `sqlite-pending-inputs.ts`（30 KB）负责「还没消费掉的输入」：用户在 agent 跑的时候连发三条消息，这三条必须进队列而不是丢或覆盖。pending input 有独立表、独立读写路径，因为它的事务语义和 transcript 追加不同——**追加是不可逆的，pending 是可撤销的**。

`session-actor.worker.ts` + `session-actor-replica.test.ts` 是同一 session 的多副本协调：actor 是权威写入者，replica 是只读副本（供 UI 快速展示）。副本落后由 actor 的变更通知追平。

## Legacy Session Migration

`legacy-main-session-ledger.read.worker.ts` 与 `legacy-main-session-migration` 处理两件事：把无 agent 前缀的老 key（`main` 语义）补成新格式；把老的 ledger 结构读成 session 行。

迁移是**读时迁移**：不批量重写历史库，而是读到老结构时按新结构返回并顺手升级。这样升级不需要停机、不需要一次成功的全量脚本——代价是这份兼容代码要长期留在读路径上。

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核：

| 旧口径 | 实际 |
| :--- | :--- |
| `src/config/sessions/` 1,483 个文件 | **953 个非测试 `.ts`**（全目录 1,481 个 `.ts`，6.2 MB）；这个数字此前把测试与支持文件全算进去了 |
| 只提 `src/config/sessions/` | 另有 **`src/sessions/` 176 个非测试文件 / 1.06 MB**，是会话运行时（controller、message-injection、user-turn-transcript、diff），不碰库结构 |
| 十个预算常量没有出处 | 补文件归属：可见窗口两值同居 `sqlite-visible-cursor.ts`，worker 两时间同居 `sqlite-archive-worker-lifetime.ts`，两个字节上限分居 `sqlite-archive-stream.ts` 与 `sqlite-archive-artifact.ts`，`SESSION_STORE_TEMP_STALE_MS` 在通用的 `artifacts.ts` |
| 全页无代码块 | 补常量块，用「住哪」而不是「是多少」来解释设计 |

## 读这一册要记住的三件事

1. **storeKey 与 requestKey 不是一个东西**，所有比较都要先归一；`main` 是老 agentId，不是特殊 agent。
2. **三个窗口数字相互独立**（1000 / 400 / 字节闸），不要试图统一；可见窗口不等于上下文窗口。
3. **淘汰先看 pin、后看磁盘**，且必须在 session 变更互斥区里跑；pin 命中即整条豁免，不参与计划。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) / [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- [AutoReply](/docs/CS/AI/LLM/Agent/Product/OpenClaw/AutoReply.md)
- [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md) / [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/config/sessions/session-accessor.sqlite-visible-cursor.ts` | `DEFAULT_VISIBLE_MESSAGE_MAX_MESSAGES = 1_000`、`DEFAULT_VISIBLE_MESSAGE_MAX_BYTES = 1_000_000` |
| `src/config/sessions/session-accessor.sqlite-model-context-navigation.ts` | `MODEL_CONTEXT_PAYLOAD_BATCH_SIZE = 400` |
| `src/config/sessions/session-accessor.sqlite-maintenance-age.ts` | `SESSION_ENTRY_MAINTENANCE_INTERVAL_MS = 30 * 60 * 1_000` |
| `src/config/sessions/session-accessor.sqlite-maintenance-batches.ts` | `MAX_SESSION_MAINTENANCE_BATCH_ENTRIES = 64` |
| `src/config/sessions/session-accessor.sqlite-archive-worker-lifetime.ts` | `SQLITE_ARCHIVE_TASK_TIMEOUT_MS = 180_000`、`SQLITE_WORKER_RETIREMENT_GRACE_MS = 5_000` |
| `src/config/sessions/session-accessor.sqlite-archive-stream.ts` / `-archive-artifact.ts` | `8 MiB` 单条上限与 `256 MiB` 物化批量上限 |
| `src/config/sessions/session-accessor.pending-inputs.ts`（32 KB）/ `session-accessor.sqlite-pending-inputs.ts`（30 KB） | 未消费输入的独立表与事务语义 |
| `src/config/sessions/session-transcript.worker.ts`（33 KB）/ `session-entry-read.worker.ts`（30 KB） | 出主线程的两个重活 worker |
| `src/sessions/session-controller.contracts.ts`（31 KB）/ `session-controller.operation.ts`（27 KB）/ `session-controller.message-injection.ts`（30 KB） | 会话运行时的控制面 |
| `src/sessions/session-diff.runtime.ts`（35 KB）/ `user-turn-transcript.ts`（29 KB） | turn 转录与 diff |

## References

- [SQLite：Write-Ahead Logging（可见游标读取与写入并发的前提）](https://sqlite.org/wal.html)
- [SQLite：BEGIN IMMEDIATE / 事务模型（pending inputs 的串行化依据）](https://sqlite.org/lang_transaction.html)
- [SQLite：VACUUM 与增量回收（归档后的空间回收）](https://sqlite.org/lang_vacuum.html)
- [OpenClaw 官方文档：会话与消息](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/concepts)

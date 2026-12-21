## Introduction

`@earendil-works/pi-durable`（源码 `packages/durable`，v1.10.0）是 Pi 的**持久化 Agent 执行框架**：在单一 `Storage` 后端之上建立 `Session` 内核，再叠一个 `Harness` 作为「耐执行（durable）」的 Agent 引擎。设计目标是把一次 Agent 运行（多轮对话、工具调用、压缩、任务依赖）的全部状态落到可持久化存储里，进程崩溃后能从中恢复。

有一层关系必须先摆正：**pi-durable 是独立于 coding-agent 的实验性运行时**。它的 `package.json` 依赖 `chord` / `pi-ai` / `pi-codemode` / `pi-schema` / `pi-telemetry`，**coding-agent 并不依赖它**；现役 coding-agent 有自己的 `SessionManager`，durable 的 `Harness` + 三个内置任务尚未进入其生产主循环。本页按 **v1.10.0**（commit `23b38e60`，2026-12-11 发布）源码核验，重点放在「分层契约」——每一层都是可替换的后端或可被继承扩展的内核。v1.10 在任务层新增了「信号唤醒」、在 `FileSystem` 面新增了后台模糊搜索与目录 fsync（见下文）。

## Layer Overview

```dot
digraph durable {
  rankdir=TB;
  node [shape=box, style=rounded];

  subgraph cluster_storage{ label="Storage 抽象 (原子持久化边界)";
    mem [label="MemoryStorage"];
    sqlite [label="SqliteStorage"];
    idb [label="IndexedDbStorage"];
    jsonl [label="JsonlStorage"];
    store [label="StoreStorage"];
  }
  subgraph cluster_kernel{ label="Session 内核 (单变更线 + 文档缓存)";
    session [label="SessionImpl\n#tail Promise 链"];
    cached [label="CachedStorage\nLRU 缓存"];
  }
  subgraph cluster_runtime{ label="Harness 运行时构件";
    harness [label="Harness\nextends SessionImpl"];
    scheduler [label="TaskScheduler\ngeneration / tool / compaction"];
    docs [label="Documents & Entries"];
    env [label="ExecutionEnv\nnode 本地 / daemon 远端"];
  }

  mem -> session; sqlite -> session; idb -> session; jsonl -> session; store -> session;
  cached -> session;
  session -> harness [label=" extends "];
  scheduler -> harness; docs -> harness; env -> harness [label=" 注入"];
}
```

四层从下到上：**Storage（落盘边界）→ Session（状态内核）→ Harness（执行引擎）→ Tasks/Docs/Env（运行时构件）**。下三层都可替换或扩展：`Storage` 有多种后端、`Session` 被 `Harness` 继承、`Env` 有本地与远端两套实现。

## Storage: The Atomic Persistence Boundary

`Storage` 接口是 Session 记录的原子提交边界，本身不含 watch / transaction（watch 由 `Session`/`DocumentObserver` 提供，事务面由 `Tx` 在 `Session.commit` 回调里给出）。核心方法：

- `commit(writes, adopt, context)`：原子提交一批 `StorageWrite` 并返回 `Seq`；持久化后必须同步调用 `adopt(seq)`。
- 读 / 扫描：`conversation` / `scanConversations`、`entry` / `scanEntries`、`task` / `scanTasks`、`submission` / `scanSubmissions`、`findDocument` / `document` / `scanDocuments`。
- `mintId`：从全局数字 ID 命名空间分配品牌化 ID；`close`：释放后端资源。

`StorageWrite` 是原子提交里的单条写操作，覆盖 conversation / entry / task / submission 四类表记录，以及 document 的 create / copy / change / retire 四种变体（文档以 base 全量或 delta 增量两种 `DocumentContent` 形态存储；`StoredDocument` 含 `record` + `version` + 物化 `value` + `deltasSinceBase`）。

### Backends

v1.10.0 主包直接实现以下后端（六个类，含 Cloudflare 变体），类名可从源码逐一核对（`src/storage/`）：

| 后端 | 类名 | 说明 |
| :--- | :--- | :--- |
| 内存 | `MemoryStorage` | `storage/memory.ts`，进程内内存后端 |
| Node SQLite | `SqliteStorage` | `storage/sqlite/storage.ts`，经 `chord` 的 SQLite 封装用 Node 内置 SQLite |
| Cloudflare SQLite | `openDurableObjectSqliteStorage` | `storage/sqlite/cloudflare.ts`，面向 Durable Objects |
| IndexedDB | `IndexedDbStorage` | `storage/indexeddb.ts`，浏览器端后端 |
| JSONL | `JsonlStorage` | `storage/jsonl/storage.ts`，追加式 JSONL（导出 / 审计用途） |
| Store | `StoreStorage` | `storage/store/storage.ts`，基于 `chord` 的 `Store` 抽象，`StoreStorage.open()` 用 claimant 抢占所有权 |

> `SqliteStorage` / `StoreStorage` 实际建立在 `chord` 包之上（见 Architecture 里 `chord` 的依赖位置）。主包只从 `index.ts` 直接导出 `MemoryStorage`，其余后端走各自子路径。

## Session: The State Kernel

`createSession(storage, options?)` 是轻量工厂，真正逻辑在 `SessionImpl`。Session 内核三件事：**一条变更线（mutation line）**、**已加载文档的追踪缓存**、**提交后的发布（publication）**。

- **绑定单一 Storage**：经 `GuardedStorage` 包装，首次 Storage 错误会终结整个 Session。
- **单变更线**：所有 commit / 结算 / 采纳 / 发布都排到 `#tail` 这条 Promise 链的尾部串行执行，避免并发写入竞争。`#enqueue()` 把工作挂到上一次 tail 之后，再把 tail 推进一步（`src/session/session.ts`）：

```typescript
	#enqueue<T>(work: (index: number) => Promise<Ran<T>>, exempt = false): Promise<T> {
		const job: Job = { index: this.#nextIndex++, hit: false };
		const ran = this.#tail.then(async () => {
			while (this.#outstanding >= MAX_OUTSTANDING) {
				this.#room ??= Promise.withResolvers();
				await this.#room.promise;
			}
			this.#outstanding++;
			return this.#onLine(job, work);
		});
		this.#tail = ran.then(ignore, ignore);
```

- **缓存与 LRU 淘汰**：`Session` 用 `CachedStorage` 包住底层存储，文档缓存按容量淘汰最近最少使用的条目——`Lru` 用 `Map` 实现，`set` 超容量即删最老的键（`src/session/cached-storage.ts`）：

```typescript
/** A Map bounded to `capacity` entries that drops the least recently used one. */
class Lru<K, V> {
	readonly #map = new Map<K, V>();
	readonly #capacity: number;

	constructor(capacity: number) {
		this.#capacity = capacity;
	}
```

- **只读模式**：`readOnly` 开启后所有带写入的 commit 抛 `ReadOnlySession`。

文档访问用**文档令牌（Doc Token）**做类型化寻址，分三种作用域：`SessionDocToken` / `ConversationDocToken` / `TaskDocToken`，外加可回滚的 `RewindableConversationDocToken` 等家族令牌（keyed document family，按种子键寻址）。事务面 `Tx` 在一次 commit 回调内提供全部表读取、扫描、创建（conversation / entry / task / submission / doc）与 `retireDoc`——回调内只能走 `tx`，若调用 `snapshot`/`watchDoc` 等运行时读取会死锁在自身持有的行上。

## Harness: The Durable Agent Engine

`Harness.open(storage, options, context)` 挂载到 `Storage` 上运行。它**继承** `SessionImpl`，即在 Session 内核之上增加「对话句柄 + 任务注册表」。打开时先校验注册表含全部 `BUILTIN_TASKS`，再 `openTasks` 恢复上次未跑完的任务。

主要职责：

1. **跑对话轮次**：`conversation()` / `createConversation()` / `root()` 拿到对话实例，再 `submit()` / `reset()` / `fork()` / `commit()` 推进状态。`fork()` 继承来源对话的历史，来源记在 `ConversationRecord.parent`（`{ conversationId, at }`），不在条目上。
2. **调度任务**：内部 `TaskScheduler` 负责打开 / 恢复（resume）/ 唤醒（wake）/ 等待（waitForIdle）/ 终止（abortTask）/ 重试（retryTask）。
3. **管理文档与条目**：每新建或分叉对话时覆盖 `conversationCreated`，初始化 `LiveDoc` / `InboxDoc` / `UsageDoc` / `ProviderDoc` / `AgentDoc` 等持久化文档；`entries()` 扫描存储里的 `EntryRecord`。
4. **压缩**：`compact(instructions, context)` 把上下文压缩作为一个任务提交。

`HarnessOptions` 包含：`models`（模型解析）、`identity`（客户端身份）、`settings`、`registry`、`env`（构造 `ExecutionEnv` 的函数）、`now`、`onReport` / `telemetry`、`setTimer`、`readOnly`、`onWake`、`conversationCreated`。当用户 `submit()` 输入，`Submissions` 调 `tasks.resume()` 唤醒调度器，由内置任务驱动实际的 LLM 生成与工具调用。

### Built-in Tasks

注册表先装三个内置任务，它们是**不可移除、不可替换**的（`src/harness/registry.ts`）：

```typescript
/** Built-in task definitions every registry holds; they are not an extension and cannot be removed or replaced. */
export const BUILTIN_TASKS: readonly AnyTask[] = [GenerationTask, ToolTask, CompactionTask];
```

三者定义在 `src/harness/`，任务 `definition.name` 分别为 `pi.generation` / `pi.tool` / `pi.compaction`：

- **GenerationTask**：跑一次 LLM 生成（对应一轮模型调用 + 结果落库）。
- **ToolTask**：执行一次工具调用（嵌套调用也走这套任务，权限检查不漏底）。
- **CompactionTask**：把上下文压缩成摘要，控制上下文长度。

`createRegistry()` 先装内置三任务，扩展（`Extension`）可追加自己的任务 / 工具 / 提示段（section），但任务名冲突会抛错，`instructions` section key 被保留给 Agent 指令。这把「Agent 能力 = 内置任务 + 扩展任务」的设计落在可执行契约上。v1.10 对 section key 放宽了校验：非空的 key 只要不保留、不重复即可；带 `tag` 的 section 才要求 key 是合法标签名（`/^[a-z][a-z0-9_-]*$/`），因为它的文本会被 `<key>…</key>` 包起来。

### Task Signals and Wake Reasons（v1.10 新增）

v1.10 给任务状态机补上「信号唤醒」：任务可以 `sleep` 在一组 `SignalKey` 上，别的任务/提交 settle 时用 `runtime.signal(taskId, token, key, value)` 投递一个带 schema 的值；没被任何 wake 消费过的值会唤醒睡眠中的任务。于是 `sleeping` 状态从「只有截止时间」变成「截止时间或信号，先到者为准」：

```typescript
		/**
		 * Parked without an invocation until the Harness clock reaches `until`, in milliseconds on the
		 * `HarnessOptions.now` clock, or one of `signals` holds a value no wake used, whichever comes first; then resumes
		 * at `checkpoint`. Needs `until` or a non-empty `signals`. An abort mark does not wait for it.
		 */
		readonly status: "sleeping";
		readonly checkpoint: S;
		readonly until?: number;
		readonly signals?: readonly SignalKey<unknown>[];
		readonly outcome?: never;
```

任务的 `running` / `pending` 状态多了一个可选的 `wake?: WakeReason`，记住**这次为何被唤醒**——`time`（睡到点）/ `expired`（截止早于任何信号）/ `signal`（某个 key 的值，用 `readSignal()` 读）/ `tasks`（等待的某几个任务 terminal）。它保留在任务提交下一个 checkpoint 或再次 park 之前：

```typescript
export type WakeReason =
	| { readonly reason: "time" }
	| { readonly reason: "expired" }
	| { readonly reason: "signal"; readonly signal: string; readonly key: string }
	| { readonly reason: "tasks"; readonly ended: readonly TaskId[] };
```

等待策略 `JoinPolicy` 也从 `failFast` / `allSettled` 增加第三种 `any`（`on` 中任一任务 terminal 就恢复，不必全部结束）。`runtime` 相应增加 `readSignal(token, key)`（读已提交、迁移到 token 版本的值）与 `signal(...)`（投递值）。**Why This Shape**：纯定时睡眠无法表达「等另一个任务给我结果」这种依赖，此前只能轮询或把所有等待摊成 `waitForIdle`；把信号做成带 token/schema 的持久化值并让唤醒原因入状态，任务可以「睡在一个具名邮箱上」、醒来时确切知道自己被谁唤醒，且这一切都走已提交的 checkpoint/wake 语义、崩溃后照常重放——与 durable「一切状态可重放」的核心契约一致。

## Documents and Entries

- **文档（Documents）**：`defineDoc` / `defineDocFamily` 定义 CRDT 风格的持久化文档，按 Session / Conversation / Task 作用域（及可回滚家族）寻址；运行时文档有 `LiveDoc`（实时状态）、`InboxDoc`（待处理输入）、`UsageDoc`（用量）、`ProviderDoc`（提供方状态）、`AgentDoc`、`NestedCallDoc`（嵌套工具调用）。
- **条目（Entries）**：`defineEntry` 定义不可变条目；内置类型有 `UserEntry` / `AssistantEntry` / `SystemEntry` / `ToolResultEntry` / `ResetEntry` / `CompactionEntry`。条目流是 Agent 运行的可重放历史，配合 `snapshotAsOf` 可在任意 `EntryId` 回滚文档状态。

`EntryRecord` 是条目的真实字段集合（`src/types.ts`）——**没有 `parent` 字段**，fork 来源在 `ConversationRecord.parent` 描述：

```typescript
export type EntryRecord = {
	readonly id: EntryId;
	readonly conversationId: ConversationId;
	/** Application-defined entry discriminator. */
	readonly kind: string;
	/** Messages contributed to model context; absent for display or bookkeeping entries. */
	readonly model?: readonly Message[];
	/** JSON payload consumed by views, extensions, or bookkeeping logic. */
	readonly data?: JsonValue;
	/** First entry in the active context selected by this entry. */
	readonly head?: EntryId;
	/** Context-only overrides of earlier visible entries. */
	readonly edits?: readonly ContextEdit[];
	/** Task that appended this entry, when it was produced by durable work. */
	readonly byTaskId?: TaskId;
};
```

`head` 与 `edits` 是**上下文边界**的表达：`ResetEntry` / `CompactionEntry` 用 `head` 指向新上下文的第一条可见条目，`edits`（`ContextEdit`，动作为 `omit` 或 `replace`）对更早的可见条目做 context-only 覆盖——二者都不改动条目本体，只改变它对模型上下文的贡献。

## ExecutionEnv: The Execution Interface

`ExecutionEnv` 接口**定义在 durable 包**（不是 env 包），在 `packages/durable/src/env/index.ts`；它 = `FileSystem` + `Shell` 两个面的合成，是 Agent 实际「动手」的统一执行面（读文件、跑命令、调用工具后端）：

```typescript
export interface ExecutionEnv extends FileSystem, Shell {}
```

本地实现 `NodeExecutionEnv` **也在 durable**（`src/env/node.ts`，`implements ExecutionEnv`），直接走进程内系统调用；`index.ts` 另给出抽象与远端协商工具（`rangeDecoder` / `StreamDecoder` / `LineScanner`），正是 `pi-env` 的远端 daemon 实现的那套接口。

v1.10 给 `FileSystem` 面加了两个能力（都是可选/新增，不破坏既有实现）：

- `flushDir(path, context)`：把目录里的增删改名 fsync 到盘（POSIX 用 `O_DIRECTORY` 只读打开后 fsync，Windows 用 `FlushFileBuffers`），只管本目录、不管父目录——调用方新建了目录还要各自 flush 其父目录。此前只有 `flushFile`，目录项变更在掉电后不保证存活。
- `openFileSearch?(path, options, context)`：可选的**后台模糊文件搜索**（fzf 式匹配），供补全用；walk 在后台跑到完成或关闭，每次 `query(text)` 对已扫描到的条目排序（文件名命中优先于路径命中），返回带 `marks`（高亮偏移）的 `FileSearchMatch`。远处旧 daemon 不支持时以 `not_supported` 失败。

```typescript
	/**
	 * Optional: a fuzzy search for files and directories below a directory, for completion. Fails with `not_supported`
	 * when the environment cannot search right now (an older remote daemon).
	 */
	openFileSearch?(
		path: string,
		options: FileSearchOptions | undefined,
		context: Context,
	): Promise<Result<FileSearch, FileError>>;
```

**Why This Shape**：把「补全用的模糊搜索」做成 Env 的可选面而非宿主内建，让本地与远端 daemon 用同一套接口——本地直接扫盘、远端在 daemon 侧边扫边返回；旧 daemon 缺这个方法就自然降级，不必升级协议。`flushDir` 补齐了持久化的最后一环：文件内容的 fsync 早就有，但工程里「新建文件」是否真的落盘取决于目录项，目录 fsync 让 rename/create 的持久性有明确契约。

> 关键衔接：同一个 `ExecutionEnv` 接口，本地后端走进程内调用、远端后端走 daemon RPC。工具的远端 `operations` 与远程执行最终都落到这一层——`pi-env` 的 `RemoteExecutionEnv` 实现的就是 durable 的 `ExecutionEnv`。这两条接缝分别在 Tools 与 Env 两篇展开。

## Integration with coding-agent

`pi-durable` 是 Pi 的「下一代」持久化 / Agent 框架，但**生产路径的 coding-agent 并不直接依赖它，也不使用它的 Harness**——目前仅 `experimental/` 在试用；本地类 `NodeExecutionEnv` 与 env 抽象则被 `pi-env` 复用作为工具远端执行的统一接口。

换句话说：durable 的**存储 / 文档 / 任务 / 环境抽象**已是 Pi 公共底座的一部分，但把它整合成完整 Agent 主循环的那一层（Harness + 内置任务）尚未进入 coding-agent 生产代码。这也是 [Architecture](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md?id=architecture) 把 `durable` 归在「支线（服务 Durable 的远程执行）」而非主循环依赖的原因。

## Summary

- **四层可替换架构**：Storage（多后端）→ Session（单变更线内核）→ Harness（耐执行引擎）→ Tasks/Docs/Env（构件）。
- **Storage** 是原子边界，后端含 `MemoryStorage` / `SqliteStorage` / `IndexedDbStorage` / `JsonlStorage` / `StoreStorage`；SQLite 与 Store 后端基于 `chord`。
- **Session** 绑定单一后端，用 `#tail` Promise 链串行化所有写入，经 `CachedStorage` 的 `Lru` 淘汰缓存，按令牌做类型化文档寻址。
- **Harness** 继承 Session，以 `pi.generation` / `pi.tool` / `pi.compaction` 三个不可移除的内置任务驱动 Agent 运行；v1.10 新增信号唤醒（`signal` / `readSignal` / `WakeReason`）、`JoinPolicy: "any"`。
- **EntryRecord** 无 parent 字段；`head` / `edits` 表达上下文边界，fork 来源记在 `ConversationRecord.parent`。
- **ExecutionEnv** 定义在 durable 的 `src/env/index.ts`，`NodeExecutionEnv` 也在 durable；v1.10 的 `FileSystem` 增加 `flushDir` 与可选 `openFileSearch`；远端实现见 `pi-env`。
- 生产 coding-agent 暂未采用 durable 的 Harness，但 env 抽象已被远程执行链路复用。

## Corrections

| 常见误述 / v1.5.2 旧结论 | v1.10.0 源码事实 |
| :--- | :--- |
| 任务只能睡到截止时间（sleeping 只有 `until`） | v1.10 `until?` 变可选、新增 `signals?`；`WakeReason` 记下 `time`/`expired`/`signal`/`tasks` 四种唤醒原因 |
| 等待策略只有 `failFast` / `allSettled` | 新增 `any`：等待集合里任一任务 terminal 即恢复 |
| `FileSystem` 只能 flush 文件内容 | v1.10 新增 `flushDir`（目录项 fsync）；另有可选 `openFileSearch` 供后台模糊搜索，旧 daemon 以 `not_supported` 降级 |
| 主包实现「五种」存储后端 | v1.10 实为六个类（`MemoryStorage` / `SqliteStorage` / `openDurableObjectSqliteStorage` / `IndexedDbStorage` / `JsonlStorage` / `StoreStorage`），后文表格已列全 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Memory：记忆机制总览](/docs/CS/AI/LLM/Agent/Product/Pi/Memory.md)
- [Tools：工具系统](/docs/CS/AI/LLM/Agent/Product/Pi/Tools.md)
- [Env：远程执行环境](/docs/CS/AI/LLM/Agent/Product/Pi/Env.md)
- [Session：会话树与压缩](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md)
- [Chord：跨进程对象运行时](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md)

## References

- [earendil-works/pi · packages/durable（v1.10.0）](https://github.com/earendil-works/pi/tree/v1.10.0/packages/durable)
- [BUILTIN_TASKS 定义（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/durable/src/harness/registry.ts)
- [Task 状态与 WakeReason（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/durable/src/types.ts)
- [Signals（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/durable/src/signals.ts)
- [Session #tail 变更线（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/durable/src/session/session.ts)
- [CachedStorage Lru（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/durable/src/session/cached-storage.ts)
- [EntryRecord 字段（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/durable/src/types.ts)
- [ExecutionEnv 接口（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/durable/src/env/index.ts)

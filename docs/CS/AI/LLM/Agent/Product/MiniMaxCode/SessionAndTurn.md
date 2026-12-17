## Introduction

在 MiniMax Code 里，「会话」和「回合」是两层不同的东西：一个 Session 可以跨多个 Turn，一个 Turn 内又可以包含多轮模型请求。理解这层拆分，才能理解为什么每次 `runTurn()` 都新建一堆可变对象，而跨轮状态却能被可靠地恢复。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- **没有一个同时持有 history + config + 任务关系的单一 `Session` 类**：运行时把这三件事拆到 `SessionRecord`（持久记录）、`CanonicalHistoryPort`（history）、`SessionTreeEntry`/`SessionStorage`（Pi 侧树形历史）三层。
- **Turn 的所有权靠一把五元租约栅栏**：`turnId + leaseId + acceptedSequence + busyReason + signal`，任何一个不符就把回调当 stale 丢弃。
- **`PiTurnRunner` 可跨会话复用，但每个 Turn 都是全新的 Agent / EventBridge / event queue / history cursor**——类自身只持有进程级默认值。

## Session Is Three Layers, Not One Class

`SessionRecord` 是运行时的持久记录，它持有的正是跨 Turn 的状态：模型选择与窗口、`toolCallMode`、`memoryPolicy`、`parentSessionId`（任务/父子关系）、以及指向历史目录的 `historyRelativeDir`：

```typescript
export interface SessionRecord {
  readonly sessionId: string;
  readonly agentName: string;
  readonly workspaceDir: string;
  readonly runtime: SessionRuntime;
  readonly sessionType: SessionType;
  readonly sessionKind: SessionKind;
  readonly archived: boolean;
  readonly parentSessionId?: string | null;
  readonly purpose?: string;
  readonly toolCallMode?: SessionToolCallMode;
  readonly interactionMode?: SessionInteractionMode;
  readonly memoryPolicy?: SessionMemoryPolicy;
  readonly status: SessionStatus;
  readonly effectiveModel?: string | null;
  readonly effectiveModelContextWindow?: number | null;
  readonly effectiveModelMaxOutputTokens?: number | null;
  /** Directory relative to <dataDir>/v2/sessions; assigned once by the history owner. */
  readonly historyRelativeDir?: string;
  readonly createdAtMs: number;
  readonly updatedAtMs: number;
}
```

值得注意 `toolCallMode` 的注释：它在 Session 创建时设定，且**只在 `llm_checkpoint` 压缩后才刷新**——这样 `beta.ptc` 开关不会在会话中途重写正在使用的 prompt 前缀。这把 [上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md) 和会话配置直接绑在了一起。

History 的存储/恢复由 `CanonicalHistoryPort` 承担，写选项带 `turnId` 与 `idempotencyKey`；恢复侧的 `canonical-history-provider` 以 JSONL active 文件 + snapshots 目录为唯一写入者，`read()` 与 `readActive()` 分别以不同的 pending tail 容忍度调用 `repairCanonicalHistory()`。这套 canonical history 的提交顺序在 [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md) 里详述。

Pi 侧的 `Session`（vendored 在 `third_party/pi-mono`）则是树形历史对象：`appendMessage` / `appendModelChange` / `appendCompaction` / `moveTo`，由 `buildSessionContext()` 从叶到根回放并应用 compaction 切割。这解释了为什么「恢复」在 MiniMax Code 里不是简单地读一个数组。

## The Lease Fence

一个 session 同一时刻只允许一个活跃 Turn。`ActiveTurnEntry.phase` 只有三态：`'running' | 'closing' | 'aborted'`——`register()` 置 running，`tryBeginClose()` 转 closing，`abortEntry()` 置 aborted 并触发 `AbortController.abort(reason)`。

`matchingEntry()` 是租约栅栏的核心，它严格比对五个字段：

```typescript
function matchingEntry(
  entries: ReadonlyMap<string, ActiveTurnEntry>,
  turn: AcceptedTurn,
): ActiveTurnEntry | undefined {
  const entry = entries.get(turn.sessionId);
  if (!entry) return undefined;
  const accepted = entry.turn;
  return accepted.turnId === turn.turnId &&
    accepted.leaseId === turn.leaseId &&
    accepted.acceptedSequence === turn.acceptedSequence &&
    accepted.busyReason === turn.busyReason &&
    accepted.signal === turn.signal
    ? entry
    : undefined;
}
```

`signal` 比较的是**对象引用相等**，不是值。这是刻意的：一个 Session 可以跑多个串行 Turn，旧 Turn 的回调绝不能接管新 Turn。续约失败时，`renew()` 调 `abortEntry(entry, 'lease-lost')`，立即清理定时器、置 aborted、abort signal：

```typescript
function abortEntry(entry: ActiveTurnEntry, reason: string, onDiscarded: SteeringDiscard): void {
  clearInterval(entry.renewalTimer);
  entry.phase = 'aborted';
  entry.abortReason = reason;
  onDiscarded(entry, entry.steering.slice(), 'abort');
  clearControl(entry, true);
  entry.abortController.abort(reason);
}
```

这个栅栏直接服务于工具执行：工具返回后要确认结果进了 history，必须经 `openToolResultTail()`，而它只在匹配到 active Turn 且 `phase === 'running'` 时才成功——见 [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)。

## PiTurnRunner: Reusable Runner, Fresh Turn State

`PiTurnRunner` 的类注释本身就是它的设计说明：

```typescript
/**
 * `PiTurnRunner` is reusable across sessions, but every call to
 * {@link runTurn} constructs a fresh Agent, EventBridge, event queue and
 * history cursor. Per-turn state stays inside the turn object created by
 * `newTurn(...)`; the class only owns process-level defaults.
 */
```

每次 `runTurn()` 的八个步骤：`beginTurn` recorder → `newTurn`（解析模型、组装 `composeStreamFn` + retry、创建 EventBridge、tools、hooks、事件计数器）→ `emitRunning` → `newAgent` + `newHistory` → `setToolHooks`/`setLLMHook` → `subscribeEvents` + `createPtcToolExecutor` → 取消接线 → `runAgent` → `drain()` + `flushTail()` + `emitTerminal()`。

两个实现细节值得记：

1. **并行工具、串行事件**：Pi 内部用 `toolExecution: 'parallel'` 跑工具，但 `subscribeEvents()` 把所有 pi 工具调用事件压进**单一串行队列** `queue: Promise<void>`，避免并发事件把 history cursor 写乱。
2. **history cursor 只推增量**：`newHistory()` 以 `lastSnapshotLength = turn.initialMessages.length` 起步，`replace()`/`flushTail()` 只把新增部分以 `messageDelta` 推给 `onHistoryChangedHook`，不重放初始历史。

终态是一个判别联合：`TurnTerminationReason = {kind:'completed'} | {kind:'aborted'} | {kind:'failed', message, error?}`，由 `emitTerminal()` 写成最终 frame；Host 侧则是 `AgentHostTurnOutcome`（`status: 'completed' | 'aborted' | 'failed'`，带 `historyReconcile`、`committedFacts`、`waitingForUser`）。

## Turn Wrap-up Is Not Instant

模型停止生成之后，Host 还有一串工作要做。`LocalAgentHost.settleExecution()` 的顺序是：`pipeline.drain()` → `requireTerminal()`（校验已 staged 的 terminal event 与 runner 结果一致）→ `settleHistorySideEffects()`（historyReconcile 幂等重试一次）→ `collectTurnEndHandlerFailures()` → `commitOutcomeTerminal()` → `commitBackgroundTaskReads()` → 不 await 的 `afterSuccessfulCommit()`。最后两步把子任务消费确认与 prompt 建议推迟到终态落定之后——[多 Agent](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md) 会讲清楚为什么确认必须等 Turn commit。

## Links

- [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)
- [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)
- [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md)
- [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)
- [多 Agent](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [SessionRecord contract (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/session-system/sessions/repo/contract.ts)
- [turn.controller.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/execution/turn-controller/turn.controller.ts)
- [pi-turn-runner.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts)
- [local-agent-host.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/agent-host/local-agent-host.ts)

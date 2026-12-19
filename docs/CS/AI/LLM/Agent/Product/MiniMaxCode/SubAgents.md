## Introduction

MiniMax Code 可以把一个修复拆开：主 Agent 改函数，子 Agent 查调用方。子任务有自己的 session 与 execution，主 Agent 要在恰当时机拿到它的结果。这里最难的不是「派出去」，而是**什么时候算「结果已经被主任务用掉了」**——完成、通知送达、读取结果发生在三个不同时刻，而且主任务读完还可能失败。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- 自动完成通知**不**标记结果为已消费；`deliveredAt` 只在已提交的 `task_output` 读取或前台同步交付时才写。
- 读一个 running 任务的进度**不会**抑制后来的完成通知。
- 消费候选要等主任务的 Turn 以 `completed` 结束、且终态提交后才被 confirm——读完就失败的任务，下次续接仍会收到提醒。

## The Task Record

`BackgroundTask` 记录了完整的关系链：任务 ID、owner session、父任务、状态、输出引用，以及那个关键的消费闩锁：

```typescript
export interface BackgroundTask {
  taskId: string;
  kind: BackgroundTaskKind;
  status: BackgroundTaskStatus;
  ownerSessionId: string;
  description?: string;
  toolCallId?: string;
  parentMessageId?: string;
  parentTaskId?: string | null;
  createdAt: number;
  updatedAt: number;
  startedAt?: number;
  endedAt?: number;
  /**
   * Idempotent result-delivery/consumption latch. Automatic completion notices
   * leave it unset; a committed task_output read or foreground synchronous
   * result delivery confirms consumption.
   */
  deliveredAt?: number;
  outputRef?: TaskOutputRef;
  lastError?: TaskError;
  usage?: TaskUsage;
  metadata?: Record<string, unknown>;
}
```

状态有七种，前三个 active、后四个 terminal，终态不可再迁移：

```typescript
export const ACTIVE_TASK_STATUSES: ReadonlyArray<BackgroundTaskStatus> = [
  'queued', 'running', 'stopping',
];
export const TERMINAL_TASK_STATUSES: ReadonlyArray<BackgroundTaskStatus> = [
  'succeeded', 'failed', 'canceled', 'lost',
];

export function canTransitionTaskStatus(
  from: BackgroundTaskStatus,
  to: BackgroundTaskStatus,
): boolean {
  if (from === to) return true;
  if (isTerminalTaskStatus(from)) return false;
  switch (from) {
    case 'queued': return ['running','stopping','succeeded','failed','canceled','lost'].includes(to);
    case 'running': return ['stopping','succeeded','failed','canceled','lost'].includes(to);
    case 'stopping': return ['succeeded','failed','canceled','lost'].includes(to);
    default: return false;
  }
}
```

持久化在 SQLite 表 `local_runtime_background_tasks`（migration 19）+ 生命周期事件表；migration 20 补了 `delivered_at_ms` 列。

## Delivery ≠ Consumption

后台 runner 完成时写终态：`delivery === 'schedule'` 时只调度通知、**不写** `deliveredAt`；`delivery === 'already-delivered'` 才写。调度器的投递条件是 `isTerminalTaskStatus(status) && deliveredAt === undefined`。通知通过 `conversation.ingress.steer` 注入一条 `<background-task-finished>` 消息，提示模型用 `task_output` 读取——注意它只是提醒，不是消费确认。

消费候选的判定非常克制。`task-output-read.ts` 只认成功的 `task_output` 调用，且读取 running 与读取终态分开：

```typescript
export function successfulTaskOutputReadTaskId(input: {
  readonly toolName: string;
  readonly isError?: boolean;
  readonly args?: unknown;
  readonly details?: unknown;
}): string | undefined {
  if (input.toolName !== 'task_output' || input.isError === true) return undefined;
  const details = readRecord(input.details);
  if (isFailedRead(details)) return undefined;
  const args = readRecord(input.args);
  return nonEmptyString(args.task_id) ?? nonEmptyString(details.task_id);
}

/** Incremental reads while running must not suppress a later terminal notification. */
export function successfulTerminalTaskOutputReadTaskId(
  input: Parameters<typeof successfulTaskOutputReadTaskId>[0],
): string | undefined {
  const status = readRecord(input.details).status;
  return ['succeeded', 'failed', 'canceled', 'lost'].includes(String(status))
    ? successfulTaskOutputReadTaskId(input)
    : undefined;
}
```

`task_output` 工具描述里甚至直接写着「Completion automatically notifies and resumes the owning conversation; do not poll frequently」——模型不必轮询。

## Confirm Only After Commit

候选记录在工具 hook 里被收集；`attachCommittedFacts()` **仅在 `outcome.status === 'completed'`** 时把候选写入 `committedFacts.backgroundTaskReadCandidates`。随后 `LocalAgentHost` 在终态历史 commit 完成之后才调用 `confirm`，经 hosted reminder capabilities 一路落到 `service.markDelivered()` 写 `deliveredAt`。

这解决的是官方博客举的那个例子：子 Agent 查完调用方，主 Agent 用 `task_output` 读了结果，然后 Turn 后段失败。如果读取瞬间就永久标记 consumed，下次续接就再也不会被提醒。把确认推迟到 Turn commit，等于把「读过」绑定到「主任务确实完成了」这个事实——与 [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md) 的提交顺序是同一条纪律。

## TUI: Delegation Is a Session Tree

TUI 不直接按 task 表画 delegated agents，而是**按 session 树**。判定条件：session 必须是 `branch` 且有 `parentSessionId`，且 `sessionKind === 'task'` 或 purpose 以 `local-task:` / `local-background-task:` / `team-plan:` 开头：

```typescript
const WORKER_PURPOSE_PREFIXES = ['local-task:', 'local-background-task:', 'team-plan:'] as const;
const BUILTIN_SUBAGENT_NAMES = new Set(['explore', 'worker', 'verifier']);

function hasTuiDelegatedSessionIdentity(session: TuiSession): boolean {
  return (
    session.sessionKind === 'task' ||
    WORKER_PURPOSE_PREFIXES.some((prefix) => session.purpose?.startsWith(prefix))
  );
}

export function isTuiDelegatedSession(
  session: TuiSession,
): session is TuiSession & { parentSessionId: string } {
  if (session.sessionType !== 'branch' || !session.parentSessionId) {
    return false;
  }
  return hasTuiDelegatedSessionIdentity(session);
}
```

`collectTuiDelegatedSessions()` 用循环不断扩张 parentIds 集合，收集递归后代；`TuiAgentTeamProjection` 再结合活动快照决定成员状态。这套树形展示与 [前端形态](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Frontends.md) 里的 TUI 组合是同一个 session 模型。

## Links

- [多 Agent](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md)
- [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md)
- [前端形态](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Frontends.md)
- [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [agent-modules/background-task/src/types.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-modules/background-task/src/types.ts)
- [local-runtime/src/background-task/domain.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime/src/background-task/domain.ts)
- [agent-host/execution/task-output-read.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/agent-host/execution/task-output-read.ts)
- [tui/src/runtime/delegation.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/runtime/delegation.ts)

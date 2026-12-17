## Introduction

工具改完文件后，如果进程在历史提交前退出，恢复出来的历史就可能与磁盘文件不一致。MiniMax Code 把「在途执行事件」与「canonical history」分开：前者描述正在发生什么，后者是继续会话的权威历史。所有追加、替换、压缩、对账都走**同一个 committed-history writer**，并且等到必需的状态投影完成后才回 ack。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- commit 会在同一个 session operation lane 里做 durable mutation **并回读**，下游用的是存储确认过的版本，不是调用方想写的那个数组。
- 重试靠 `sessionId + operationId` 身份 + 语义指纹双重比对；同身份不同内容触发冲突处理，不是覆盖。
- usage 记账是 best-effort：失败只记日志，**不阻塞历史 ack**。外部副作用（如远端写入）更不在本地历史的回滚范围内。

## One Writer, Five Steps

`AgentHostCommittedHistoryWriter` 的类注释说明它是 Host 内部唯一的 canonical commit 路径。`commit()` 先用 `captureSemanticSnapshot()` 冻结 context 与 change，校验身份/压缩元数据，再交给 replay registry：

```typescript
commit(
  context: AgentEventContext,
  change: IdentifiedHistoryChange,
  options: AgentHostCommittedHistoryWriteOptions = {},
): Promise<CommittedHistoryChange> {
  const explicitAttemptId = normalizeAttemptId(options.compactionAttemptId);
  const trustedContext = captureSemanticSnapshot(context).value;
  let snapshot: ReturnType<typeof captureSemanticSnapshot<{ /* ... */ }>>;
  try {
    snapshot = captureSemanticSnapshot({
      context: trustedContext,
      change: withoutTerminalAssistantError(change),
    });
  } catch (error) {
    return this.failCompactionAttempt(trustedContext, explicitAttemptId, error);
  }
  // ... validatePreparedChange(...) ...
  const operationId = snapshot.value.change.operation.id;
  // ...
  return this.replay.run({
    identity: JSON.stringify([snapshot.value.context.sessionId, operationId]),
    fingerprint: snapshot.fingerprint,
    execute: () => this.commitSnapshot({ /* ... */ }),
    conflict: () => new AgentCommittedHistoryIdentityError('conflict', operationId),
    // ...
  });
}
```

五步提交顺序（源码中 `commitSnapshot()` → `commitCanonical()` → `handleHistoryCommitted()` 的串联）：

1. **快照 + 校验**：捕获语义快照，校验 `sessionId/turnId` 与 `operation.id`、reason/kind 一致，压缩需带 metadata。
2. **durable mutation + 回读**：`commitCanonical()` 经 `DurableCanonicalHistoryStore` 的 `KeyedOperationLane(sessionId)` 写入并在同 lane 回读；provider 返回 void 时用 `readActive` 严格回读。
3. **校验回读结果**：确认 `revision` 非空、`messages` 为数组，构造带 `committedRevision/committedMessages` 的 delivered。

```typescript
private async commitSnapshot(plan: CommitSnapshotPlan): Promise<CommittedHistoryChange> {
  const { context, change, metadata, compaction, onDurableCommitted } = plan;
  try {
    const committed = captureSemanticSnapshot(await this.commitCanonical(change)).value;
    validateCommittedSnapshot(committed, change.operation.id);
    const delivered = captureSemanticSnapshot<CommittedHistoryChange>({
      ...change,
      committedRevision: committed.revision.trim(),
      committedMessages: committed.messages,
      // ...
    }).value;
    this.updateUsageAnchor(context, delivered);
    onDurableCommitted?.(delivered);
    // ... handleHistoryCommitted, completeCompaction, return delivered ...
  }
  // ...
}
```

4. **等待 projection**：`events.handleHistoryCommitted()` 等待必需的 `HistoryCommitted` 投影；压缩时还要 `completeCompaction()` 等 compaction lifecycle 完成。
5. **回 ack**：返回 delivered。`onDurableCommitted` 在 durable 之后、projection 之前回调，usage 投影包在 try/catch 里 best-effort 执行。

## In-flight Events vs Canonical History

`runtime-event-writer.ts` 把 `RuntimeEvent`（status / warning / terminal）经 `onRuntimeEvent` 送进 `OrderedAgentEventLane`，投影到在途事件账本；canonical 消息历史则走 `onHistoryChanged → committedHistory.commit → history.append`。`TurnCommittedHistoryState` 单独记录「本 Turn 已 durable 的 canonical 快照」，**绝不把 pre-Turn 快照当 rollback 模板**。

Session 侧的 `canonical-history-provider` 是 JSONL active 文件 + snapshots 目录的唯一写入者。`read()`（settled）与 `readActive()`（允许最终 pending tool round）分别调用 `repairCanonicalHistory(records, { allowPendingToolCallTail: false/true })`，修复后 replace 回写并 notify。压缩会发布 `gNNN--<id>.jsonl` 快照并校验 generation+1。

## The Replay Registry

`SemanticReplayRegistry<T>` 是**进程内**（`Map`，非持久化）的投递去重注册表。同 identity + 同 fingerprint 的重入返回同一个 Promise；同 identity 不同 fingerprint 走 conflict：

```typescript
run(request: SemanticReplayRequest<T>): Promise<T> {
  const existing = this.entries.get(request.identity);
  if (existing) {
    if (existing.fingerprint === request.fingerprint) {
      return (
        existing.execution ??
        Promise.reject(new SemanticReplayResultUnavailableError(request.identity))
      );
    }
    const conflict = request.conflict();
    return request.handleConflict ? request.handleConflict(conflict) : Promise.reject(conflict);
  }
  const execution = request.execute();
  const replay: SemanticReplay<T> = {
    identity: request.identity,
    order: this.nextOrder++,
    fingerprint: request.fingerprint,
    execution,
    settled: false,
    retainedBytes: 0,
  };
  this.entries.set(request.identity, replay);
  // ...
}
```

它是 bounded 的：settled 条目数上限 2048（`DEFAULT_COMMITTED_HISTORY_REPLAYS`），已结算结果另有 64MB 字节上限，按插入顺序淘汰；in-flight 条目永不淘汰。重结果释放后 `execution` 置空但保留 fingerprint tombstone，精确重试会 fail-closed，而不是重复做一次 durable mutation。类注释明确这是 delivery replay，**不承诺 exactly-once**。

## Turn Exit Reconciliation

`LocalAgentHost.settleExecution()` 在终态落定前还要做一串收尾：`pipeline.requireTerminal()` 校验 staged terminal event 与 runner 结果一致 → `settleHistorySideEffects()` 做 historyReconcile（失败幂等重试一次）→ `collectTurnEndHandlerFailures()` → `commitOutcomeTerminal()` → `commitBackgroundTaskReads()`。最后一步把子任务消费确认推迟到终态 commit 之后——见 [多 Agent](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md)。usage 与诊断失败只记日志，不影响 ack；远端副作用需要业务侧的幂等键或补偿，本地历史无法撤销它。

## Links

- [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md)
- [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)
- [上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md)
- [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)
- [多 Agent](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [committed-history-writer.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/agent-host/history/committed-history-writer.ts)
- [semantic-replay-registry.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/agent-host/events/semantic-replay-registry.ts)
- [canonical-history-provider.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/session-system/messages/history/canonical-history-provider.ts)

## Introduction

模型决定调用工具改文件时，Harness 要确认两件独立的事：**这个操作此刻能不能跑**、**它的结果有没有进下一步会用的历史**。工具返回输出只回答了前一半。MiniMax Code 把这两件事拆成一条有序的 before/after hook 控制链和一个独立的「结果交付缝」（tool-result delivery seam）。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- 权限判定发生在控制链的**靠后位置**，前面已经解析了 delegated call 的真实目标——所以权限是对真实目标判的，不是对包装工具判的。
- 就算权限通过了，还要过 `openToolResultTail()` 这一关；这一关只在匹配的 active Turn 仍处于 `running` 时才成功，否则结果被丢弃。
- MCP 的延迟工具（`mcp_invoke` + `tool_ref`）是一次性授权的，交付缝失败会撤销授权。

## The Before Chain

控制链定义在 `plugin-hook-tool-lifecycle.ts` 的 `createControlledToolHooks()`，产出 before/start/after 三组 hooks。第一个 before hook 做 turn 级去重与 delegated 解析：

```typescript
return {
  beforeToolCallHook: [
    async (context, signal) => {
      const toolCallId = context.toolCall.id;
      if (seenToolCallIds.has(toolCallId)) {
        return {
          block: true,
          reason: `Duplicate tool call id is not allowed within one turn: ${toolCallId}`,
        };
      }
      seenToolCallIds.add(toolCallId);
      const prepared = prepareDelegatedToolCall(
        input, authorizedTools, delegatedToolCalls, context,
      );
      if (prepared.decision) return prepared.decision;
      const effective = prepared.context;
      // ... PTC child policy ...
      const safetyDecision = await toolSafetyGuard?.beforeToolCall(effective, signal);
      return (
        safetyDecision ??
        runPluginPreToolHook({ input, pluginToolContexts, context: effective, signal, /* ... */ })
      );
    },
    // ... toolPolicyGuard ...
    // ... toolsDisabled ...
    // ... assembly before hooks ...
    // ... PTC child policy again ...
    async (context, signal) => {
      const effective = effectiveBeforeToolContext(delegatedToolCalls, context);
      try {
        const decision = await permissionGuard(effective, signal);
        if (decision) return decision;
        // ... delegated authorization ...
        if (input.control.openToolResultTail()) return undefined;
        revokeDelegatedToolCallAuthorization(delegatedToolCalls.get(context.toolCall.id));
        return { block: true, reason: 'Tool-result delivery seam is closed.' };
      } finally {
        input.pluginApprovalRequests?.delete(context.toolCall.id);
      }
    },
  ],
  // ...
};
```

顺序要点：

1. **重复 tool-call ID 检查**是第一个 before hook，turn 级去重。
2. **delegated 解析**：`mcp_invoke` 带 `tool_ref` 时，`resolveDelegatedToolTarget()` → `resolveMcpInvokeTarget()` 从隐藏 registry 解析出真实目标（name / arguments / inputSchema / pluginName），`effectiveBeforeToolContext()` 把后续所有 hook 看到的 `toolCall.name/args` 改写成真实目标——缺可信 Plugin owner 就 block。
3. **safety 优先**：`safetyDecision ?? runPluginPreToolHook(...)`——safety guard 有决定时，插件 PreToolUse 不覆盖它。
4. **permission 靠后**：`permissionGuard` 在 tool policy、tools-disabled、assembly hooks、PTC 子策略之后才判，因此看到的是改写后的真实目标。
5. **交付缝最后**：`openToolResultTail()` 决定工具能不能落结果。

这条链与 [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md) 的 MCP 延迟披露是一体两面：工具被 defer 后收进 `deferredRegistry`，模型通过 `mcp_invoke` 引用它，`tool_ref` 就是这里的 delegated call。

## The Delivery Seam

`openToolResultTail()` 是 `createTurnController()` 内的局部函数，通过 `AgentHostScopedTurnControl` 接口暴露给 Host：

```typescript
function openToolResultTail(
  entries: ReadonlyMap<string, ActiveTurnEntry>,
  lease: AcceptedTurnLease,
): boolean {
  const entry = matchingEntry(entries, lease);
  if (!entry || entry.phase !== 'running') return false;
  entry.toolResultTailOpen += 1;
  return true;
}

function closeAndClaimToolResultTail(
  entries: ReadonlyMap<string, ActiveTurnEntry>,
  lease: AcceptedTurnLease,
  toolCallId: string,
): readonly AgentHostSteeringMessage[] {
  const entry = matchingEntry(entries, lease);
  if (!entry || entry.phase === 'aborted') return [];
  entry.toolResultTailOpen = Math.max(0, entry.toolResultTailOpen - 1);
  const replay = entry.toolResultTailClaims.get(toolCallId);
  if (replay) return replay;
  const claimed = entry.toolResultTail.splice(0);
  if (claimed.length > 0) entry.toolResultTailClaims.set(toolCallId, claimed);
  return claimed;
}
```

`matchingEntry()` 校验五元组（`turnId`/`leaseId`/`acceptedSequence`/`busyReason`/`signal`），细节见 [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)。这解决了一个具体竞态：工具在等用户审批，用户却先取消了任务；审批回来时原 Turn 可能已经结束——此时 `phase !== 'running'`，结果不会被错误地写进新 Turn 的历史。

**claim/ack 分离**是另一半：after hook 用 `closeAndClaimToolResultTail(toolCallId)` 把用户中途的 steer 消息认领到该工具调用并追加进结果；只有 canonical history 里真的出现了对应 `toolResult` 消息，`ackCommittedToolResultTailClaims()` 才调 `ackToolResultTail()` 删除 claim。未被消费的 steer 有路径回到队列，已投递的机器输入在 wrap-up 时不能被简单丢弃。

## Sandbox Is a Further Constraint

权限通过后，实际的文件系统与网络访问还受启用的沙箱后端约束。v2 的 `SandboxBackendId` 类型字面量只有 `'srt-macos'`，默认描述符注册在 `sandbox/initialize.ts`：

```typescript
const SRT_MACOS_BACKEND_DESCRIPTOR: SandboxBackendDescriptorForTest = Object.freeze({
  id: 'srt-macos',
  platform: 'darwin',
  priority: 100,
  create: () => createSrtMacosBackend(),
});
```

`selectSandboxBackendCandidate()` 按 platform 与可选 backendId 过滤、按 priority 降序选候选，无候选就抛 `SANDBOX_UNSUPPORTED_PLATFORM`。因此 macOS 之外默认不启用沙箱——完整的后端能力矩阵见 [沙箱](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Sandbox.md)。

## After the Tool Returns

after 链的顺序是：原始结果安全观测（跟随 admitted Host target）→ assembly after hooks → 插件 `PostToolUse` → history finalizer → task-output 记录 → appendToolResultTail claim。其中 history finalizer 把结果交给 committed-history writer——这是「结果算不算落定」的分界点，见 [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md)。

## Links

- [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)
- [沙箱](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Sandbox.md)
- [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md)
- [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)
- [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [plugin-hook-tool-lifecycle.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/agent-host/execution/plugin-hook-tool-lifecycle.ts)
- [turn.controller.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/execution/turn-controller/turn.controller.ts)
- [mcp-invoke.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts)

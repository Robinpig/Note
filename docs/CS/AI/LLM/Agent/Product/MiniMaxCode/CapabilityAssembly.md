## Introduction

每轮模型请求前，Harness 必须同时满足两个约束：请求里的工具描述必须和**本 Turn 真正会用的能力**一致，且整个请求必须塞得进模型窗口。MiniMax Code 用两条独立的机制解决：扩展 `Registry` 的同步快照 + Turn 级版本租约负责前者，[上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md) 负责后者。这篇讲前者。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- 仓库里没有 `ExtensionRegistry` 这个类，实际就叫 `Registry`。
- 「插件能力按版本租用」在源码里是 `AgentHostTurnCapabilityView` + `AgentHostTurnCapabilityLifecycle` + `PluginCapabilityGenerationRegistry` 三件套。
- MCP 工具的「延迟披露」默认依赖模型白名单，**默认空白名单实际等于关闭 defer**。

## Registry: A Fail-Closed Lifecycle

`Registry` 是扩展 SPI 的运行时。它的生命周期字段是 `lifecycleState: RegistryLifecycleState = 'new'`，类型字面量为 `'new' | 'initializing' | 'ready' | 'failed'`。`initExtensions()` 要求当前必须是 `'new'`，逐个 `await ext.init(...)`，全部成功才转 `'ready'`；任一失败就进 `'failed'` 并**清空 extensions 与 sessionOverrides**，不可重入：

```typescript
async initExtensions(extensions: readonly AgentExtension[]): Promise<void> {
  if (this.lifecycleState !== 'new') {
    const calledTwice = this.lifecycleState === 'ready' ? '; cannot be called twice' : '';
    throw new Error(
      `Registry.initExtensions requires registry state 'new'; current state is '${this.lifecycleState}'${calledTwice}`,
    );
  }
  this.lifecycleState = 'initializing';
  try {
    for (const ext of extensions) {
      if (this.extensions.has(ext.id)) {
        throw new Error(`Duplicate extension id during init: ${ext.id}`);
      }
      const loaded = createEmptyLoaded(ext);
      this.extensions.set(ext.id, loaded);
      this.activeLoaded = loaded;
      try {
        await ext.init(this.createExtensionApi(loaded));
      } finally {
        this.activeLoaded = null;
      }
    }
    this.lifecycleState = 'ready';
  } catch (error) {
    this.lifecycleState = 'failed';
    this.extensions.clear();
    this.sessionOverrides.clear();
    throw error;
  }
}
```

`setEnabled()` 只在 ready 后生效，且支持 session 级覆盖：带 `scope.sessionId` 写进 `sessionOverrides`，否则改全局 `enabledGlobal`。`isEnabled()` 先查 session override 再回退全局。注释明确说装配过程中的 `setEnabled` 只影响**下一次**装配——这正是对「模型已读过工具描述，插件却中途更新」这个问题的第一层防线。

## Snapshot Before the First Await

`assembleTurn()` 在第一个可能 yield 的 `await`（`appendModelContextContributions`）之前，先同步把所有扩展的 enabled 状态冻成数组：

```typescript
async assembleTurn(ctx: TurnAssemblyCtx, seed?: TurnAssemblySeed): Promise<AssemblyResult> {
  this.assertReady('assembleTurn');
  // ...
  const extensionSnapshots = this.snapshotExtensions(ctx);
  const loadedExtensions = extensionSnapshots.map(({ loaded }) => loaded);
  // ...
  for (const { loaded, enabled } of extensionSnapshots) {
    if (!enabled) { disabledIds.push(loaded.id); continue; }
    enabledIds.push(loaded.id);
    if (loaded.tools.length > 0 || loaded.systemPromptContributors.length > 0) {
      await this.appendModelContextContributions(loaded, ctx, tools, systemPrefixes, toolNames);
    }
    // ... userPromptContributors / reminderProviders / HOOK_MAPPINGS ...
  }
  // ...
}

private snapshotExtensions(ctx: ModelContextAssemblyCtx): readonly {
  readonly loaded: LoadedExtension;
  readonly enabled: boolean;
}[] {
  // Snapshot all enablement before the first contribution can yield.
  return [...this.extensions.values()].map((loaded) => ({
    loaded,
    enabled: this.isEnabled(loaded, ctx),
  }));
}
```

这样同一次 `AssemblyResult` 绝不会混用新旧 enabled 状态。Hook 则是另一个维度的隔离：`HOOK_MAPPINGS` 把 SPI 事件映射到 `PiTurnHooks` 字段，`wrapWithCtx()` / `wrapToolWithCtx()` 每次 `assembleTurn` 都新建闭包，把本 Turn 的 `ctx` 捕获进去，因此并发装配不会互相泄漏上下文。注意 `turn_start` / `turn_end` 不被包装，直接作为原始 handler 数组返回——它们属于扩展 SPI 的 `HOOK_NAMES`，与产品级 [插件系统](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/PluginSystem.md) 的 `PLUGIN_HOOK_EVENTS` 是**两套不同的名字**。

## The Version Lease: One Critical Section

真正保证「描述与执行同版本」的是 `AgentHostTurnCapabilityLifecycle.acquire()`。它的注释直白地标出临界区边界：

```typescript
async acquire(input: {
  readonly sessionId: string;
  readonly turnId: string;
  readonly captureCapabilities?: boolean;
  readonly signal?: AbortSignal;
}): Promise<AgentHostTurnCapabilityLease> {
  const provider = this.provider;
  const allowPendingPublication = [...this.inFlight.values()].some(
    (turn) => turn.sessionId === input.sessionId,
  );
  if (provider) await provider.waitUntilReady({ allowPendingPublication });
  const preparation =
    provider && input.captureCapabilities !== false
      ? await provider.prepareTurnCapabilities?.(input.signal)
      : undefined;
  await this.waitForPublication();

  // No await below this point: capture + registration is one JS critical section.
  const capabilities =
    provider && input.captureCapabilities !== false
      ? provider.captureTurnCapabilities(preparation)
      : undefined;
  if (capabilities) provider?.retainTurnCapabilities?.(capabilities);
  const token = {};
  const turn = {
    sessionId: input.sessionId,
    turnId: input.turnId,
    ...(capabilities ? { capabilities } : {}),
  };
  this.inFlight.set(token, turn);
  return {
    ...(capabilities ? { capabilities } : {}),
    release: () => this.release(token, turn),
  };
}
```

`AgentHostTurnCapabilityView` 含 `revision` 字段，覆盖 plugins / skills / runtimeTools / hooks / agents，注释写明「frozen for exactly one v2 execution」。被钉住的只是**能力视图**——工具碰到的文件和远程服务仍可能变化。

`release()` 在最后一个 in-flight Turn 结束时触发 `provider.onHostIdle()` → `attemptPublication()`，让被替换的插件版本在**所有持有旧视图的 Turn 都完成后**才真正清理。`PluginCapabilityGenerationRegistry` 用 `leaseCount` + `retired` + `tryCleanup()` 实现这一点：

```typescript
/** Keeps retired MCP runtimes alive until turns using their snapshot finish. */
export class PluginCapabilityGenerationRegistry {
  retain(revision: string): void {
    const generation = this.generations.get(revision);
    if (!generation) {
      throw new PluginSystemError(
        'SNAPSHOT_GENERATION_MISSING',
        `Plugin snapshot generation ${revision} is unavailable`,
      );
    }
    generation.leaseCount += 1;
  }
  replace(revision: string, runtime: PluginMcpRuntimePort, finalize?: () => Promise<void>): void {
    const prior = this.current;
    this.current = this.create(revision, runtime);
    prior.retired = true;
    if (finalize) prior.finalizers.push(finalize);
    this.tryCleanup(prior);
  }
}
```

生命周期与租约的串联点在 [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md) 的 `LocalAgentHost.run()`：`acquire` 在 `capability_acquisition` 阶段，`release` 在 `finally`。

## MCP Disclosure: Defer Big Tool Catalogs

工具描述本身也吃上下文。`planMcpDisclosure()` 依次检查 feature flag、模型白名单、有效窗口，再估算候选工具描述大小：

```typescript
export const MAX_INLINE_CONFIGURED_TOOLS = 64;

function defaultEstimate(def: ToolDefinition): number {
  return Math.ceil(
    JSON.stringify({ name: def.name, description: def.description, schema: def.schema }).length / 4,
  );
}

export function planMcpDisclosure(input: { /* ... */ }): McpDisclosurePlan {
  const { entries, model, options } = input;
  const allTools: RuntimeTool[] = entries.map((e) => e.tool);
  const inlineAll = (): McpDisclosurePlan => ({ deferred: false, inlineTools: allTools });

  if (!options.enabled) return inlineAll();
  if (!modelInWhitelist(model.provider, model.id, options.modelWhitelist)) return inlineAll();
  if (!(Number.isFinite(model.contextWindow) && model.contextWindow > 0)) return inlineAll();

  const candidates = entries.filter((e) => e.source === 'configured');
  if (candidates.length < options.minDeferCount) return inlineAll();

  const estimate = options.estimateTokens ?? defaultEstimate;
  const estTokens = candidates.reduce((s, e) => s + estimate(e.tool.def), 0);
  const thresholdTokens = options.thresholdPct * model.contextWindow;

  if (candidates.length <= MAX_INLINE_CONFIGURED_TOOLS && estTokens <= thresholdTokens) {
    return inlineAll();
  }
  const inlineTools = entries.filter((e) => e.source !== 'configured').map((e) => e.tool);
  const index = buildOrReuseIndex(candidates, { maxSchemaTextLen: options.maxSchemaTextLen });
  const deferredRegistry = new Map<string, RuntimeTool>(
    candidates.map((e) => [e.tool.def.name, e.tool]),
  );
  return { deferred: true, inlineTools, deferredRegistry, index, stats: { /* ... */ } };
}
```

关键判断有三条：

1. **数量硬闸**：即使描述塞得下，超过 `MAX_INLINE_CONFIGURED_TOOLS = 64` 也 defer——因为 OpenAI 兼容 API 拒绝超过 128 个 function。
2. **阈值**：`thresholdTokens = thresholdPct × contextWindow`，默认 `thresholdPct = 0.15`（窗口的 15%）。
3. **白名单是门**：`modelWhitelist` 默认为 `[]`，支持 `*`/`provider/id` 匹配；空列表意味着所有模型都不 defer，博客里说的 15% 阈值要真正生效必须显式配置白名单。

被收进 `deferredRegistry` 的工具不再直接暴露，而是进 BM25 索引（`K1=1.5`、`B=0.75`，模块级 LRU 上限 16）。模型要调它们得先经工具搜索，再走 `mcp_invoke` + `tool_ref` 的延迟调用路径——这条路径同时也是 [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md) 里「解析真实执行目标」的入口。

## Links

- [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)
- [上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md)
- [插件系统](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/PluginSystem.md)
- [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)
- [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [agent-runtime/src/registry.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-runtime/src/registry.ts)
- [turn-capability-lifecycle.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/agent-host/assembly/turn-capability-lifecycle.ts)
- [generation-registry.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/plugin-system/mcp/generation-registry.ts)
- [mcp-disclosure/plan.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-tools/src/mcp-disclosure/plan.ts)

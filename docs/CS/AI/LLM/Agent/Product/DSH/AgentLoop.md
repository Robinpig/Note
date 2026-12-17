## Introduction

> [!NOTE]
>
> 版本基线：**v0.2.2-rc.3**（tag `dsh-v0.2.2-rc.3`，commit `38a6a5c`，2026-11-13 发布）。本页源码片段逐字取自该 tag，结论只对该版本成立。

DSH 的默认 Agent Loop 本身也是一个插件（`AgentLoop extends Service implements AgentFactory`）。它不是裸 `while` 循环，而是**状态机 + 事件日志 + 拦截链**：从 Cordis 插件图取能力（工具、模型、上下文），把每个事实写回 session log。

理解它只需回答三个问题：**谁在驱动**（phase 状态机与唤醒）、**一轮怎么走**（turn/step 与请求边界）、**什么时候停**（五层收口语义）。一句话概括主张：**Agent Loop 把所有状态都外化成 session 事件，自己只保留一份进程内的 phase 与 inbox 投影；"停"不是 `hasToolCalls` 一个布尔，而是模型债务与消息债务同时清零。**

## Mechanism at a Glance

![Agent Loop · turn 与 step](img/agent-loop-turn-step.svg)

先看主循环：inbox 领输入 → pre-step 门禁冻结模型选择 → 准备请求并落盘 → 流式输出 → 工具批次 → 收口。下面各章依次拆开驱动、请求边界与终止语义。

## Source Layout: Driver and Its Six Dependencies

默认 loop 依赖六项 service（`packages/core/agent-loop/src/index.ts`）：

```ts
/** Concrete agent factory and driver service. */
export class AgentLoop extends Service implements AgentFactory {
  static inject = ['agents', 'sessions', 'llm', 'tools', 'systemPrompt', 'sessionProjections']
```

源码分六个文件：`index.ts` 是插件与工厂（创建/恢复 agent、生命周期所有权），`agent.ts` 是每台活 Agent 的状态机与 turn/step 驱动，`inbox.ts` 是持久收件箱投影，`assistant-stream.ts` 是单次模型尝试的帧与落盘，`runtime-context.ts` 是系统提示词与运行时上下文的 surface 投影，`constants.ts` 只有一个默认并发数。工厂是"生命周期拥有者"，driver 只管一个 session 的 turn/step。

## The Driver: Phase State Machine

先回答"谁在驱动"。每台活 Agent 是一个 `ReactLoopAgent`，phase 是 idle/maintenance/running 三态（`packages/core/agent-loop/src/agent.ts`）：

```ts
type Phase =
  | { kind: 'idle'; lastTurn: number }
  | {
    kind: 'maintenance'
    abort: AbortController
    lastTurn: number
    wakeRequested: boolean
  }
  | { kind: 'running'; abort: AbortController; turn: number; step: number; wakeRequested: boolean }
```

顶层 driver 就是 `while (await this.turn())`，失败与取消在 driver 边界收敛：

```ts
  private async kick(): Promise<void> {
    try {
      while (await this.turn()) {}
    } catch (_error) {
      // Reported failures and cancellation are contained at the driver boundary.
    } finally {
      /* v8 ignore next -- kick owns a running phase until this driver boundary */
      if (this.phase.kind === 'running') {
        const { turn, wakeRequested } = this.phase
        this.setPhase({ kind: 'idle', lastTurn: turn })
        if (wakeRequested && this.inbox.hasPending) this.wakeDriver()
      }
    }
  }
```

`maintenance` 锁存维护期到来的唤醒意图，维护后查 inbox 决定是否重启——解决"唤醒与卸载/重载交错"的竞态。

![Agent Loop · phase 状态与唤醒锁存](img/agent-loop-phase-wake.svg)

唤醒的锁存逻辑在 `wakeDriver()`：idle 直接开 driver；非 idle 只在 maintenance 或"abort 后到达的唤醒"两种情况下置 `wakeRequested`，**disposed 原因永不锁存**，让 teardown 不必等一个模型 turn：

```ts
  private wakeDriver(wakeAfterAbort = false): void {
    if (this.lifetimeSignal.aborted) return
    if (this.phase.kind !== 'idle') {
      // Maintenance and aborted drivers cannot deliver the wake: latch it for
      // replay at convergence. Live drivers claim queued work themselves;
      // disposal never latches, so teardown waits on no model turn.
      const reason = abortedCancelCause(this.phase.abort.signal)
      if (reason?.kind !== 'disposed' && (this.phase.kind === 'maintenance' || wakeAfterAbort)) {
        this.phase.wakeRequested = true
      }
      return
    }
    const driver = Promise.withResolvers<void>()
    this.activityDone = driver.promise
    this.setPhase({
      kind: 'running',
      abort: new AbortController(),
      turn: this.phase.lastTurn,
      step: 0,
      wakeRequested: false,
    })
    this.loopCtx.agents.withInitiator(this, () => this.kick()).then(driver.resolve, driver.reject)
  }
```

`send()` 有一个容易被忽略的细节：`wakingAfterAbort` 在 inbox 插入**之前**分类，避免重入的 splice 观察器里发生 cancel 后重新归类唤醒：

```ts
  send(message: UserMessage, target: InboxTarget, wakeup: boolean): void {
    // Waking input cannot join an aborted activity, so it starts the next turn.
    // Captured before the insertion so a reentrant cancel from a splice observer cannot reclassify it.
    const wakingAfterAbort = wakeup && this.phase.kind !== 'idle' && this.phase.abort.signal.aborted
    const resolvedTarget = wakingAfterAbort ? 'next-turn' : target
    this.inbox.splice(resolvedTarget, Infinity, 0, [message])
    if (wakeup) this.wakeDriver(wakingAfterAbort)
  }
```

三种输入语义都从这里派生：`followup()` 投 next-turn 并唤醒，`steer()` 投 next-step 并唤醒，`inject()` 投 next-step 但不唤醒。

## Turn and Step: Precise Definitions

接着回答"一轮怎么走"。一个 **step** 是一次模型请求 + 它调用的工具批次；一个 **turn** 是零到多个 step，从 `turn/start` 到 `turn/end`。turn driver 的核心：

turn 的开头先占住 phase、写 `turn/start`：

```ts
  private async turn(): Promise<boolean> {
    if (this.phase.kind !== 'running') {
      this.throwError(new Error(`agent "${this.id}": turn without driver reservation`))
    }
    const phase = this.phase
    const { signal } = phase.abort
    signal.throwIfAborted()
    const turn = phase.turn + 1
    try {
      this.session.append('turn/start', { turn })
    } catch (error: unknown) {
      this.throwError(error)
    }
    phase.turn = turn
    let turnEnds: TurnEndReason | null = null
    let target: InboxTarget = 'next-turn'
```

step 循环里，max-tokens 一旦记账就不被后续正常完成覆盖：

```ts
      while (true) {
        signal.throwIfAborted()
        const step = phase.step + 1
        const decision = await this.preStep(target, { turn, step })
        if (decision.kind === 'reject') {
          turnEnds = { kind: 'blocked' }
          return false
        }
        try {
          if (turnEnds && decision.messages.length === 0) break
          // A removed waking message or an enter decision rewritten to empty
          // still owns the initial turn boundary, but it spends no model call.
          if (phase.step === 0 && decision.messages.length === 0) {
            turnEnds = { kind: 'completed' }
            return false
          }
          signal.throwIfAborted()
          this.session.append('step/start', { turn, step })
          phase.step = step
          const toolRecovery = new ToolCallRecovery()
          const stopRecovery = this.ctx.on('session/event', (session, event) => {
            if (session === this.session) toolRecovery.observe(event)
          })
```

错误与取消在 catch 里结构化成 `turnEnds`，`turn/end` 在 finally 里无条件落盘：

```ts
    } catch (error: unknown) {
      // A cause is present exactly while the signal is aborted.
      const cause = abortedCancelCause(signal)
      if (cause !== undefined) {
        turnEnds = { kind: 'aborted', reason: cause }
        throw error
      }
      // Every failure is structured: an `LlmError` keeps its facts, a tool
      // activation failure keeps its code, and anything else flattens to
      // `errorChain` text under the `UNKNOWN` code.
      turnEnds = {
        kind: 'error',
        error: error instanceof LlmError
          ? error.failure
          : { message: errorChain(error), code: error instanceof ToolActivationError ? error.code : 'UNKNOWN' },
      }
      this.throwError(error)
    } finally {
      try {
        // oxlint-disable-next-line typescript/no-non-null-assertion -- every exit assigns a turn ending
        this.session.append('turn/end', { turn, reason: turnEnds! })
      } catch (error: unknown) {
        this.throwError(error)
      }
    }
```

驱动下一 turn 前重置 abort、wake 与 step：

```ts
    if (!this.inbox.hasPending) return false
    phase.abort = new AbortController()
    // A fresh controller makes a latch set on the old one stale: the live driver claims the queue itself.
    phase.wakeRequested = false
    phase.step = 0
    return true
  }
```

领输入前写 `turn/start`，必有唯一 `turn/end` 收口。失败路径把异常结构化成 `{kind:'error'}` 或 `{kind:'aborted'}`——取消与错误都记入 `turn/end`，再由 driver 边界吞掉。max-tokens 是**粘性**的：一旦某 step 触顶，后续正常完成的 step 不能把 turn 结论降级为 completed。

## Pre-Step: The Gate

每步开头先过门禁：`agent/pre-step` 领输入、快照 modelSelection、组装提示词与工具集，交给监听器接纳/改写/拒绝：

```ts
  private async preStep(target: InboxTarget, position: { turn: number; step: number }): Promise<PreparedStep> {
    /* v8 ignore next -- private callers establish the running phase before proposing a step */
    if (this.phase.kind !== 'running') throw new Error(`agent "${this.id}": pre-step outside running phase`)
    const signal = this.phase.abort.signal
    const claimed = this.inbox.claim(target, position.turn)
    const selection = this.model.current()
    if (selection === undefined) {
      throw new Error(`agent "${this.id}" has no provider/model: set AgentOptions.provider and AgentOptions.model or record a model selection`)
    }
    const toolSet = await this.loopCtx.tools.resolve({ agent: this, modelSelection: selection, signal })
    try {
      const assembly = await this.loopCtx.systemPrompt.assemble({ ...assembleContextFor(this, signal), modelSelection: selection, toolSet })
      signal.throwIfAborted()
      const decision = await this.dispatch.waterfall(
        'agent/pre-step', { messages: claimed, ...position, signal, modelSelection: selection },
        (): Promise<PreStepDecision> => {
          const sections = renderContextSections(assembly)
          const context = this.runtimeContext.project(sections)
          return Promise.resolve<PreStepDecision>({
            kind: 'enter',
            messages: context === undefined ? claimed : [...claimed, context],
          })
        },
      )
      signal.throwIfAborted()
      if (decision.kind === 'reject') {
        toolSet.dispose()
        return decision
      }
      return { ...decision, assembly, selection, toolSet }
    } catch (error: unknown) {
      toolSet.dispose()
      throw error
    }
  }
```

selection 在这里被快照冻结，贯穿整步。注意 `toolSet` 是一份**准入**：无论enter、reject 还是抛错，都在同一处 `dispose()`——这是 Cordis effect 所有权模型在 step 层的复用。

## Request Boundary: Freeze Before Model-Visible Input

请求边界是这套设计最讲究的地方：`prepareRequest` 先把 `agent/request` waterfall 与 `llm.prepareCall()` 跑完、绑定好 adapter，**然后**才提交 system/user 消息。

```ts
    let config: LlmCallConfig
    let preparedCall: PreparedLlmCall | undefined
    try {
      preparedCall = await this.loopCtx.llm.prepareCall(proposedConfig, signal)
      config = preparedCall.config
    } catch (error: unknown) {
      // Middleware may serve an unregistered route; terminal dispatch still requires an adapter.
      if (!(error instanceof LlmError) || error.code !== 'NO_ADAPTER') throw error
      config = proposedConfig
    }
    signal.throwIfAborted()
```

`agent/request` 监听器不能改模型身份——源码显式校验并抛错，要求改用 `agent.model.select()`：

```ts
    if (proposedConfig.provider !== selection.provider || proposedConfig.model !== selection.model) {
      throw new Error(`agent "${this.id}": agent/request proposed "${proposedConfig.provider}/${proposedConfig.model}" after step preparation fixed "${selection.provider}/${selection.model}"; use agent.model.select() before step preparation`)
    }
```

提交前的多次 `signal.throwIfAborted()` 保证取消落在任一异步阶段都不写 system/message 与 user/message；日志因此保持"模型当时看到什么"的真相语义。真正发流时用已绑定的 `preparedCall?.stream(request)`，不重新解析 adapter。冻结请求再打标记：

```ts
    // canonicalHeader is shallow; append logs a detached snapshot, not these local values.
    deepFreeze(header)
    const boundaryMessages = session.deriveMessages()
    for (const message of boundaryMessages) {
      if (this.frozenMessages.has(message)) continue
      deepFreeze(message)
      this.frozenMessages.add(message)
    }
    Object.freeze(boundaryMessages)
    const request = markAgentLoopRequest(Object.freeze({
      ...header.config,
      messages: boundaryMessages,
      toolHistory: session.toolHistory(),
      ...header.tools !== undefined ? { tools: header.tools } : {},
      sessionId: this.session.id,
      signal,
    }))
```

`buildRequest()` 还负责 `request/header` 的三种落盘 reason：`initial`/`resume`（第一次）、`change`（header 变了）、`series`（surface 或工具变化开了新系列）；工具增删另写一条 `developer/message`。这些 header 是"日志里的请求"与"真正发出的请求"一致的依据。

## Cancellation: Queue First, Then Abort

`cancel()` 先清 inbox（除 keepInbox）再 abort 当前活动；`try/finally` 保证队列写入失败也阻断不了在途工作：

```ts
  cancel(cause: AgentCancelCause, options: CancelOptions = {}): void {
    try {
      if (!options.keepInbox) this.inbox.clear()
    } finally {
      // Queue persistence must not prevent cancellation of admitted work.
      if (this.phase.kind !== 'idle') {
        if (!options.keepInbox) this.phase.wakeRequested = false
        this.phase.abort.abort(cause)
      }
    }
  }
```

`abortedCancelCause()` 只拷贝 `turn/end` 需要的字段——Node 的 fetch 会给 cause 挂上一个 `stack`，而 `Session.append` 的 JSON 数据放不下它。这是错误原因从"运行时对象"收敛成"可持久化事实"的一层过滤。

## Tool Consolidation and Ordered Commit

工具批次由执行器并行跑，但 `concluded` 用 **OR 聚合**——任一结果 `concludesTurn === true` 就结束整轮（`packages/core/tools/src/batch.ts`）：

```ts
        const toolCalls = message.content.filter(block => block.type === 'tool-call')
        if (toolCalls.length === 0) return { kind: 'completed' }
        const maxParallelToolCalls = this.loopCtx.agentLoop.config.maxParallelToolCalls.get()
        try {
          const result = await this.loopCtx.tools.execute({
            calls: toolCalls, signal, agent: this, log: { turn, step },
            maxParallelToolCalls, toolSet: decision.toolSet,
          })
          for (const context of result.additionalContexts) {
            this.inbox.splice('next-step', this.inbox.nextStep.length, 0, [context])
          }
          return result.concluded ? { kind: 'completed' } : null
        } catch (error: unknown) {
          if (!(error instanceof ToolBatchExecutionError)) throw error
          for (const context of error.partial.additionalContexts) {
            this.inbox.splice('next-step', this.inbox.nextStep.length, 0, [context])
          }
          throw error.cause
        }
```

返回 `null` 表示模型欠一次回访（继续下一步），`completed` 表示收口。OR 是"软收口"：取消回访债务但不压消息债务，并行工具继续跑。步失败时用 `ToolCallRecovery` 为悬挂调用补合成 `tool/result`：driver 在 step 开始时订阅 `session/event` 喂给 recovery，异常时把 `toolRecovery.results()` 补进日志，维持 tool-call/tool-result 配对协议。

## Assistant Stream: Live Frames vs Durable Settlement

`agent/assistant-stream` 是纯 live 的瞬时帧（start/chunk/end），durable 的是对应的 `assistant/message`/`assistant/attempt`。`AssistantStreamAttempt` 把单次模型尝试折成紧凑 stream 与有序帧：

```ts
  /**
   * Publish terminal settlement after the matching durable event commits.
   * @param eventType - durable settlement type.
   * @param append - synchronous durable append returning its committed seq.
   */
  settle(
    eventType: 'assistant/message' | 'assistant/attempt',
    append: () => SessionSeq,
  ): void {
    let seq: SessionSeq
    try {
      seq = append()
    } catch (error: unknown) {
      this.abandon()
      throw error
    }
    this.terminal = true
    this.emit({
      type: 'end',
      attemptId: this.attemptId,
      revision: this.nextRevision(),
      index: this.index,
      outcome: { kind: 'committed', eventType, seq },
    })
  }
```

end 帧只在 durable 提交成功（带 committed seq）或明确放弃后发出——Web 的 Session-follow 适配器是它唯一的远端消费者。中断时若已有可见 block，落一条带 `interrupted: true` 的 `assistant/message`；否则落 `assistant/attempt`，让日志如实记录"这次尝试没产出完整消息"。

## Inbox: Durable Pending Input

inbox 的 pending 状态本身也是投影，从规范化 `agent/inbox/spliced` 事件 fold 出来。所有变更都走 splice，并校验两个队列间无重复 id：

```ts
  apply(state: InboxState, event) {
    if (event.type !== 'agent/inbox/spliced') return state
    const splice = event.data
    try {
      const inbox = state[splice.target]
      const removedCount = splice.removedCount ?? 0
      if (!Number.isSafeInteger(splice.start) || splice.start < 0 || splice.start > inbox.length
        || !Number.isSafeInteger(removedCount) || removedCount < 0
        || splice.start + removedCount > inbox.length) {
        throw new Error('invalid inbox splice')
      }
      const next = inbox.toSpliced(splice.start, removedCount, ...splice.inserted)
```

`claim()` 用 `discardRemoved=false` 的 mutate 领取输入——被领取的消息进 step 的 decision.messages，却不产生 discarded 事件；若随后 pre-step reject，它既没被丢弃也没被投影为 user/message，turn 以 blocked 关闭。

## Extension Point Events

| 事件 | 模式 | 作用 |
| --- | --- | --- |
| `system-prompt/assemble` | waterfall | 组装系统提示词、动态上下文与工具列表 |
| `agent/pre-step` | waterfall | 执行门禁：接纳/拒绝/改写输入；reject 则 turn/end(blocked) |
| `agent/request` | waterfall（已弃用） | 只调 controls，改 provider/model/effort 会被拒绝 |
| `llm/stream` | waterfall | 包装或替换自定义流式迭代器 |
| `agent/request-error` | waterfall | 模型请求失败后的恢复；`{kind:'retry'}` 不调 next |
| `tools/pre-execute` | waterfall | 工具执行前校验，返回 allow/deny/ask/cancel |
| `tools/execute` | waterfall | 包装实际执行，可做超时/重试 |
| `tools/post-execute` | waterfall | 操作结果，替换内容或附加 context |
| `agent/turn-stopping` | serial（唯一） | Turn 关闭前最后机会，无布尔返回 |

emit 型通知包括 `agent/status`、`tools/result`（只读）、`agent/error`、`session/event`、`agent/assistant-stream`。`session/event` 是 durable 事件写入时立即通知，承担前端推送与投影重算——它是 live 与 durable 的桥。

## When to Stop: Five-Layer Semantics

最后回答"什么时候停"。生产环境里 `while (hasToolCalls)` 远远不够，DSH 把"什么时候真的停"拆成五层：

![Agent Loop · 五层收口语义](img/agent-loop-debt-layers.svg)

1. **模型请求结束**：Provider 流式输出完成（正常/工具调用/最大 token/错误/取消，见 `finish.reason`）。
2. **step 结束**：一次模型调用 + 它发起的整批工具执行；欠一次模型回访时 step 结束但 turn 未结束。
3. **turn 结束**：需同时满足 ①模型不欠回复（无未收口 tool call）②`next-step` inbox 无待处理输入——"模型债务 + 消息债务"共同决定。
4. **driver activity 结束**：一个 driver 连续处理多个 turn，队列耗尽回 idle。
5. **长期工作流结束**：Goal Driver 监听 idle 检查持久 Goal 开启新 turn；idle 只描述当前 activity，不回答长期目标是否完成。

`TurnEndReason` 的七种里 loop 活跃期只会产生五种：`completed`、`max-tokens`、`blocked`、`aborted`、`error`；`interrupted`（崩溃恢复补写）与 `forked`（分叉切分）是冷路径合成标记。

## Goal Outer Loop

Goal Driver 监听 idle → 检查 Goal 有效/phase active/round 上限 → 构造一条 `source.kind='goal'` 的 user message 用 `agent.followup()` 开新 turn（`packages/goal/goal-round-driver/src/index.ts`）：

```ts
    const round = goal.roundsStarted + 1
    const content = renderGoalRoundPrompt(goal, round)
    const message = createUserMessage({
      content,
      source: { kind: 'goal', goalId: goal.id, revision: goal.revision, round },
    })
    const reservation: RoundAttempt = {
      goalId: goal.id,
      revision: goal.revision,
      round,
      messageId: message.id,
      content,
      phase: 'queued',
      cancelled: false,
      stale: false,
    }
    state.attempt = reservation
```

**持久 phase（active/complete/blocked/paused）与进程内 activation（armed/disarmed）分离**：恢复后 active Goal 默认 disarmed，需人工授权（fail-safe）。Goal 只记录状态、不调度工作——续跑就是"给自己 inbox 投一条消息"，仍在同一 session、同一 loop 里。

## Why This Shape

前面讲"是什么"，这一节回答"为什么只能这样"。每一条都是一次取舍。

1. **模型债务 + 消息债务双条件**：turn 结束既要求 tool-call 已收口，也要求 next-step inbox 为空。代价是判定链更长；收益是用户消息已在队列里时不会提前关闭 turn，把新输入拖到下一轮。
2. **turn-stopping 不给布尔返回**：多个插件各返回 true/false 无法合成确定的否决语义；改成只能 `agent.steer()` 往 inbox 写消息，把决定权收回同一个状态机。代价是插件不能直接"叫停"，收益是终止语义永远收敛到一处。
3. **提交前多次 `throwIfAborted()`**：取消落在任何异步阶段都不写 system/message 与 user/message。代价是取消前的工作白做；收益是日志保持"模型当时看到什么"的真相语义。
4. **max-tokens 粘性**：一个 turn 里后续成功 step 不能覆盖先前的 max-tokens 结论。代价是更保守；收益是触发重试的那一轮不会被误记为正常完成。
5. **请求边界冻结**：`agent/request` 不能改 provider/model/effort，必须在 pre-step 之前用 `agent.model.select()` 定好。代价是插件灵活性收窄；收益是日志里的 header 与真正发出的请求永远一致，回放可信。
6. **wake 锁存而非丢弃**：维护期或 abort 后到来的唤醒先记 `wakeRequested`，收敛后按 inbox 重放；disposed 原因例外。代价是状态机多一个字段；收益是热更新/卸载不会吞掉用户的唤醒，teardown 又不必等模型 turn。

## Corrections

> [!WARNING]
>
> 按 rc.3 源码逐条证伪：
>
> 1. `agent/request` 在 rc.3 已弃用，监听器只能调 controls，不能改 provider、model、reasoningEffort（改了会显式抛错，要求用 `agent.model.select()`）。
> 2. `TurnEndReason` 七种里 `interrupted` 与 `forked` 是崩溃恢复、分叉切分时的冷路径合成标记，活跃 loop 只产生其余五种。
> 3. `agent/turn-stopping` 是 serial 事件且**没有布尔返回**——监听器不能靠返回 false 否决继续，只能 `agent.steer()` 往 inbox 写消息。
> 4. 工具批次 `concluded` 是 **OR 聚合**（任一 `concludesTurn` 即收口），不是 AND；与 Pi 的 AND 语义相反。

## Links

- [DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)
- [Cordis](/docs/CS/AI/LLM/Agent/Product/DSH/Cordis.md)
- [Tools & Capability Seams](/docs/CS/AI/LLM/Agent/Product/DSH/Tools.md)
- [DSH Session & Persistence](/docs/CS/AI/LLM/Agent/Product/DSH/SessionPersistence.md)
- [Subagent](/docs/CS/AI/LLM/Agent/Product/DSH/SubagentTeam.md)
- [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)

## References

1. [deepseek-ai/deepseek-harness（v0.2.2-rc.3）agent-loop](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.2.2-rc.3/packages/core/agent-loop)
2. [架构文档 — Turn flow](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/docs/architecture.md)
3. [DSH 和 Pi 的 Agent Loop 循环结束判断架构细节解析](https://mp.weixin.qq.com/s/7KJgpnKQ0VVHe-oMnS2L5Q)
4. 本页逐字片段来源：`dsh-v0.2.2-rc.3` 的 [agent.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/core/agent-loop/src/agent.ts)、[index.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/core/agent-loop/src/index.ts)、[inbox.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/core/agent-loop/src/inbox.ts)、[assistant-stream.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/core/agent-loop/src/assistant-stream.ts)、[runtime-context.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/core/agent-loop/src/runtime-context.ts)

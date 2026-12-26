## Introduction

`packages/agent-core` 是 OpenClaw 的**执行内核**：55 个非测试源文件，`agent-loop.ts` 28 KB、`agent-stream-response.ts` 22 KB、`agent.ts` 20 KB，其余是围绕这三者的守卫与账本。

[Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 早就指出「provider 的 tool-call 循环其实不在 provider 里」，但那里只给了一个指针。这一册把这个指针展开：

| 问题 | 答案在哪 |
| :--- | :--- |
| 一轮对话到底怎么推进 | `runAgentLoop` 的两层 while |
| 模型还在打字时工具为什么能先跑 | `streamAgentResponse` 的 prefix 提交 + `enqueueTools` |
| 用户插话怎么打断正在跑的工具 | `PendingMessageQueue` → `ToolInterruptions` |
| 模型卡在同一个调用上怎么办 | `tool-repeat-guard`（3 次提示 / 20 次硬停） |
| 输出变成复读机怎么办 | `repetition-guard`（三套判据，流式增量检查） |
| 这一轮读过不可信内容，后面还算可信吗 | `turn-taint`（把回合染脏） |

一个前提要先说清：这个包**不自己发请求**。`streamFn` 与 `runtime` 都是外部注入的（`resolveAgentCoreStreamFn` 找不到就抛 `runtime dependency "streamSimple" is not configured`），所以它是纯编排层，可以被单元测试完整驱动。

## Mental Model

### Two Loops, Three Checkpoints

```ts
while (true) {
  let hasMoreToolCalls = firstTurn || !prepareContinuation;

  while (hasMoreToolCalls || pendingMessages.length > 0) {
    ...
  }

  pendingMessages = (await config.getFollowUpMessages?.()) || [];
  if (pendingMessages.length === 0) {
    const finalSteering = getSteeringAtCheckpoint(config);
    pendingMessages = Array.isArray(finalSteering) ? finalSteering : await finalSteering;
  }
  if (pendingMessages.length === 0) {
    break;
  }
}
```

外层管「这一轮结束了还要不要继续」，内层管「这一轮里还有没有工具调用或插话」。内层退出的唯一方式是 `hasMoreToolCalls` 为假且没有待注入消息；外层退出的唯一方式是 followUp 与 steering 都空。

`getSteeringAtCheckpoint` 在循环里出现三次，位置很讲究：

1. **请求前**：把队列里的用户插话并进这一轮的消息里。
2. **工具批次之间**：`executeToolCallGroups` 每批开始前再查一次，有插话就跳出批次。
3. **回合结束后**：决定要不要开下一轮。

插话能被插在「模型请求之前」而不是「整个 run 之后」，靠的就是这三处。

### The Tool and Turn State Machine

一个 assistant 消息产出的工具调用，最终只能落在四种结局上：

| 结局 | 谁写的 | 消息里长什么样 |
| :--- | :--- | :--- |
| 正常执行 | 工具自己 | `result.content` + `details` |
| 准备期就失败 | `immediateToolCallError` | `errorKind: "argument-validation"` / `"unknown-tool"` |
| 被插话跳过 | `completeUnstartedToolCall(reason:"steering")` | `"Skipped to process an incoming message."` |
| 准入失败 | `completeUnstartedToolCall(reason:"admission")` | `deniedReason: "tool-admission"` |

关键点：**跳过也要补一条结果**。模型发的是 toolCall，协议上必须有配对的 toolResult，否则下一次请求的转录就是非法的。所以「没跑」不是「没有消息」，而是「有一条说明为什么没跑的消息」。

<div style="text-align: center;">

![](./img/openclaw-agent-core.svg)

</div>

<p style="text-align: center;">图 1. 执行内核的四块：左边是两层循环与三个 steering 检查点，中间是一段回复的分段提交（async 工具在 toolcall_end 就落地执行），右边是工具批次的三段（prepare → launch → settle/skip），底带是四道防护与中断的触发条件。</p>

## Loop Skeleton

### Exactly Two Entries

```ts
export async function runAgentLoop(
  prompts: AgentMessage[],
  context: AgentContext,
  config: AgentLoopConfig,
  emit: AgentEventSink,
  ...
): Promise<AgentMessage[]> {
  const promptContext = prompts.filter(isOpenClawSystemUpdateMessage);
  const inputPrompts = prompts.filter((message) => !isOpenClawSystemUpdateMessage(message));
```

`prompts` 里混着两种东西：用户真实输入，和 OpenClaw 自己塞的「系统更新」（`customType: "openclaw.system-update"`）。它们被拆成两路——系统更新进 `promptContext`，在循环里单独注入；用户输入走 `commitInputMessages`，并且**只有用户输入会重置重复调用计数**：

```ts
await commitInputMessages(inputPrompts, state.context, config, emit, newMessages, signal, () =>
  resetToolRepeatState(repeatState),
);
```

这条分界线的意义：系统更新是宿主自己产生的（比如「会话被压缩了」），它不代表用户换了话题，不该把「模型又调了一次同样的工具」这件事洗白。

`runAgentLoopContinue` 是第二个入口，只做一件事：确认转录可续：

```ts
if (lastMessage.role === "assistant") {
  throw new TranscriptNotContinuableError(lastMessage.role);
}
```

assistant 结尾意味着「模型说完话就停了」，没有待处理的工具结果，续下去没有意义。

### Abort Is a Normal Exit

`stopIfAborted` 不是抛异常就走，而是先把中止**记账成一条 assistant 消息**再返回：

```ts
const abortedMessage = turnTaint.markAssistant(
  createFailureMessage(
    config.model,
    signal.reason instanceof Error ? signal.reason : new Error("Agent run aborted"),
    true,
  ),
);
newMessages.push(abortedMessage);
```

理由是转录完整性：一次被中止的 run 如果什么都不留，下一次请求里就出现「用户消息后面直接跟用户消息」，模型会当成两句话叠加。补一条 `stopReason: "aborted"` 的 assistant 消息，语义就闭合了。

唯一的例外是**本地错误**（`runtime.isLocalError`）：那是宿主自己的 bug（比如数据库盘坏了），不该被伪装成模型的失败，所以直接抛。

中止之后还有一条可选消息：`appendInterruptedTurnMessage` 追加一条 `openclaw:turn-aborted`，内容是

```xml
<turn_aborted>
The previous turn was interrupted. Any running background processes may still be active. If any tools or commands were aborted, they may have partially executed.
</turn_aborted>
```

它是给**下一轮模型**看的事实提醒：刚才有工具跑了一半。但如果是「交棒式中止」（`signal.reason.turnHandoff === true`，即正常换手），就不加——正常换手没有「半截工具」这回事。

### Three Terminal Signals Decide Another Turn

```ts
hasMoreToolCalls =
  streamed.continuationRequired ||
  (message.stopReason === "stop" &&
    message.endTurn === false &&
    !executedToolBatch?.terminate) ||
  (executedToolBatch !== undefined && !executedToolBatch.terminate);
```

三个来源：流里的 `needsContinuation`（provider 说「我还没说完」）、`endTurn === false`（模型自己说「别结束」）、以及工具批次没有整体 terminate。反过来，只要批次整体 terminate，`hasMoreToolCalls` 就是假——这就是 `terminate: true` 的工具（比如「结束本轮」这类）真正的杠杆点。

## Streaming: Three Commit Points per Reply

### Commit While Streaming, Not After

`streamAgentResponse` 里维护了一个 `committedContentCount`：已经落进 context 的内容块数量。流式事件到来时，它把「剩余片段」投影给监听者：

```ts
const remainingFragment = (message: AssistantMessage) =>
  committedContentCount === 0
    ? message
    : { ...message, content: message.content.slice(committedContentCount) };
```

这样上层收到的 `message_update` 始终只含未提交的部分，`contentIndex` 也被减去偏移（`projectEvent`），监听者看到的是「一条正在生长的消息」，而不是「同一段文字被重复广播 N 次」。

### Async Tools Start at toolcall_end

```ts
if (
  completedToolCall &&
  event.toolCall.async &&
  !executedIds.has(event.toolCall.id) &&
  message.content
    .slice(committedContentCount, event.contentIndex)
    .every((item) => item.type !== "toolCall" || item.async === true)
) {
  let prefix = structuredClone({
    ...message,
    content: message.content.slice(committedContentCount, event.contentIndex + 1),
  });
  if (streamedTurnId) {
    prefix.turnId = streamedTurnId;
  }
  prefix.stopReason = "toolUse";
  prefix.usage = createEmptyTransportUsage();
  prefix = prepareAssistantMessage(ensureToolTurnIdentity(prefix));
  streamedTurnId ??= prefix.turnId;
  await commitFragment(prefix);
  committedContentCount = event.contentIndex + 1;
  enqueueTools(prefix);
}
```

三个约束叠在一起才允许提前跑：

1. 这个 tool call 标了 `async`——工具作者声明「我不改上下文，可以与你并跑」。
2. 它前面已提交的内容里没有同步工具（`.every(...)`），否则顺序会乱。
3. 它还没被执行过（`executedIds`）。

`prefix` 是 `structuredClone` 出来的**切片**：只带已提交部分 + 这一个调用，`stopReason` 强制写成 `toolUse`、`usage` 清零（这一片的 token 记账归最后那条完整消息），`turnId` 复用同一个（`streamedTurnId`）——这样同一条 assistant 消息被切成几片时，下游仍能认出它们属于同一个回合。

### Admission Decides Who Runs First

```ts
const execution = previousAdmission
  .then(async () => {
    let batchSignal = executionSignal;
    if (toolRepeatStopped) {
      batchSignal = AbortSignal.abort(new Error("Tool repeat limit reached"));
      await previousExecutions;
    }
    const batch = await executeAsyncTools(message, calls, batchSignal, emitToolEvent, {
      waitForPrevious: () => previousExecutions,
      onParallelStarted: releaseAdmission,
      onTerminalLoop,
      hasUnobservedAsyncToolResults,
    });
```

每个批次持有一个 `admissions` 信号量，只有上一批 `onParallelStarted` 之后下一批才准入。这就是「并行工具真的并行，但批次之间串行」的落点：同一批发出的调用同时跑，不同批次按到达顺序排队。

## Tool Batch: prepare → launch → settle

### Prepare Resolves Every "Won't Run" Reason

```ts
export function prepareResolvedToolCall(
  tool: AgentTool,
  toolCall: AgentToolCall,
): PreparedToolCall | ImmediateToolCallOutcome {
  let preparedToolCall: AgentToolCall;
  try {
    const preparedArguments = tool.prepareArguments
      ? tool.prepareArguments(toolCall.arguments)
      : toolCall.arguments;
    ...
  } catch (error) {
    return immediateToolPreparationError(error);
  }

  let validatedArgs: unknown;
  try {
    validatedArgs = validateToolArguments(tool, preparedToolCall);
  } catch (error) {
    return immediateToolArgumentValidationError(error);
  }
  return { kind: "prepared", toolCall, tool, args: validatedArgs };
}
```

`prepareArguments` 是模型文本到工具参数的**规范化**（比如把 `"5"` 变成 `5`），校验是对 schema 的**硬判**。两者都放进 prepare，好处是它们失败时执行还没开始，可以干净地记成「argument-validation」而不是「工具执行报错」——下游看错误归因时，这两类是完全不同的东西。

### Parallel Launch Starts One at a Time

```ts
const launchNext = () => {
  const current = ready[cursor++];
  if (!current || result.rejected) {
    finish();
    return;
  }
  ...
  const onStart = () => {
    started = true;
    resolvePreparation();
    toolPlan.executionStarted = true;
    if (launchState.outcome) {
      result.started.push({ ...current, outcome: launchState.outcome });
    }
    queueMicrotask(launchNext);
  };
```

不是 `Promise.all(entries.map(execute))`，而是自己排一条微任务链。原因是「启动」和「执行」要分开：工具真正开始干活时回调 `onStart`，这一刻才放行下一个（`queueMicrotask(launchNext)`），并把 `toolPlan.executionStarted` 置真。

`executionStarted` 这个布尔在别处是重头戏：`afterToolCall` **只在执行已开始时才调用**（不然「没跑也被改结果」就说不通）；串行模式下它也是「现在能不能查插话」的开关。

一旦某个工具在启动期抛错，`reject` 会记下第一个失败点，后续不再启动；已启动的交给 `drainToolCallGroup` 收尾，未启动的统一补 `admission` 结果。

### A Third Condition Decides Serial vs Parallel

```ts
const sequential =
  config.toolExecution === "sequential" ||
  hasSequentialToolCall ||
  getInternalSteeringQueueObserver(config.getSteeringMessages)?.hasPendingInput?.() === true;
```

配置要串行、或批次里有一个工具声明自己是 `executionMode: "sequential"`、**或用户已经有话要说**。第三条最容易被忽略：用户插话时把整批降级成串行，等于给「插话」更高的优先级——先让当前这个跑完，别把剩下五个一起放出去。

### Result Merge: terminate Needs Unanimity

```ts
export function resolveToolBatchTermination(finalizedCalls: FinalizedToolCallOutcome[]) {
  const terminalToolCallIds = finalizedCalls
    .filter((finalized) => finalized.result.terminate === true)
    .map((finalized) => finalized.toolCall.id);
  return {
    terminate: finalizedCalls.length > 0 && terminalToolCallIds.length === finalizedCalls.length,
    terminalToolCallIds,
  };
}
```

一个工具说「我结束了」不算结束，**整批都这么说**才算。这是并行批次的必然取舍：同一个 assistant 消息里的多个调用是并列意图，只要有一个还想继续，就不能替它结束。

例外是宿主自己的 `completesToolTurn`——它的注释写得很明确：「Runs once after every tool call from one assistant message has settled; returning true ends the turn even when not every result asked to terminate. Not a plugin or session SDK hook.」

## Steering: One Queue Behind Interjection

### Three Queue Semantics

`PendingMessageQueue` 只有两档模式：`"all"` 与 `"one-at-a-time"`。但它在协议上区分了三种消息状态：

- `messages`：还没被取走；
- `inFlight`：已 `drain` 出去、还没 `commit` 回来；
- `submitted`：已经被「预留」给 provider 的流中插话（`reserve`），此时不能再被 drain。

`restore()` 是兜底：

```ts
restore(): void {
  this.messages = [...this.inFlight, ...this.messages];
  this.inFlight = [];
  this.submitted.clear();
}
```

一次 run 结束时无论成败都调用它（`agent.ts` 的 `finally`）。于是「消息被 drain 出去但这一轮没跑成」不会丢消息——它回到队首，下一轮再试。

### Drain Stops Before the First Reserved Message

```ts
drain(): AgentMessage[] {
  const input = this.messages.filter((message) => !isOpenClawSystemUpdateMessage(message));
  let count = this.mode === "all" ? input.length : 1;
  const boundary = input.findIndex((message) => !this.submitted.has(message));
  if (boundary > 0) {
    count = Math.min(count, boundary);
  }
  return this.drainMatching(count, (message) => !isOpenClawSystemUpdateMessage(message));
}
```

`boundary` 是顺序护栏：如果第 0 条正在被流式插话占用（submitted），那么它后面的消息这次一条都不取。否则「后来的插话」会越过「先来的插话」——虽然都是插话，顺序也是用户的意图。

### A New Message Interrupts Interruptible Tools

```ts
this.steeringQueue.subscribe(() => {
  if (this.steeringQueue.hasPending((message) => !isOpenClawSystemUpdateMessage(message))) {
    this.toolInterruptions.interrupt();
  }
});
```

`hasPending` 排除了 `submitted`（已经交给 provider 的）和 `cancelled`（用户撤回的），所以「有真正没处理的新输入」才触发。

中断本身分两档：

```ts
register(call: { id: string; name: string }, supported: boolean, runSignal?: AbortSignal) {
  const controller = supported ? new AbortController() : undefined;
  ...
  ready: (safe: boolean) => {
    if (safe) {
      entry.controller = controller;
      this.publish();
    }
  },
```

工具声明 `interruptible: true`（或给一个按参数判断的函数）才有 controller；而且必须等 `ready(safe)` 之后才真能中断——`safe` 是「现在打断不会留下脏状态」的判断（例如 `exec` 在启动子进程之前可以被中断，启动之后就不该硬杀）。所以 `status()` 有 `interruptible` 与 `blocked` 两栏，`interruptTools()` 在只剩 `blocked` 时返回 `{ status: "blocked" }` 而不是假装成功。

中断的产物是一条「部分结果 + 说明」：

```ts
function interruptedResult(result?: AgentToolResult<unknown>): AgentToolResult<unknown> {
  return {
    content: [...(result?.content ?? []), { type: "text", text: USER_TOOL_INTERRUPTION_MESSAGE }],
    details: { status: "interrupted", reason: "user_steer", partialResult: result?.details },
  };
}
```

`USER_TOOL_INTERRUPTION_MESSAGE` 是固定文案 `"Interrupted by a new message."`，`partialResult` 保留已产出的细节。模型看到的是「被用户的新消息打断」，而不是「工具坏了」——这两种读法会导致完全不同的下一步。

## Four Guards

### 1. Repeat Calls: Note at 3, Stop at 20

```ts
export const TOOL_REPEAT_LIMIT_CODE = "tool_repeat_limit";
export const TOOL_REPEAT_NOTE_AT = 3;
export const TOOL_REPEAT_STOP_AT = 20;
```

状态只有四个字段，但分两条计数线：

```ts
state.exactCount = state.exactKey === key ? state.exactCount + 1 : 1;
state.exactKey = key;
state.count = state.key === comparisonKey ? state.count + 1 : 1;
state.key = comparisonKey;
const count = Math.max(state.count, state.exactCount);
```

`key` 是「精确同名同参」，`comparisonKey` 是「投影后同名同参」——投影由工具自己提供（`getInternalToolRepeatArguments`），目的是把「看起来不同、其实是同一件事」的调用归一（比如同一段代码的两种写法）。取 `max` 而不是相加，因为两条线说的是同一件事的两种粒度。

`repeatable` 是逃生门：声明了 `repeatable: true` 的工具（轮询、等待）一旦被调用就 `resetToolRepeatState` 并完全跳过计数。`dispatch` 形态更进一步——它按「分发的目标 id + 目标自己的入参」判定，所以「同一个 dispatch 工具调了 20 次不同目标」不算重复。

达到 20 次时的收尾很硬：

```ts
if (executedToolBatch?.repeatStop) {
  const reason = formatToolRepeatStopMessage(executedToolBatch.repeatStop);
  const terminalMessage = {
    ...createFailureMessage(config.model, new Error(reason), false),
    errorCode: TOOL_REPEAT_LIMIT_CODE,
    content: [{ type: "text" as const, text: reason }],
  };
  ...
  await emit({ type: "agent_end", messages: newMessages });
  return newMessages;
}
```

整轮结束，不再给模型第 21 次机会，并留一条带 `errorCode` 的终态消息。注意 `formatToolRepeatStopMessage` 的措辞是给**用户**看的（"Send a new message to continue."），而工具结果里的 `createToolRepeatStopResult` 是给**模型**看的（"Not executed: ... was called with the same arguments N times in a row."）。两句话面向两个读者。

### 2. Degenerate Output: Two Blank Thresholds

```ts
const DEGENERATE_WHITESPACE_RUN_CHARS = 1024;
const DEGENERATE_OUTPUT_ERROR_MESSAGE =
  "Tool-call argument stream exceeded the consecutive whitespace limit";
```

工具参数的空白跑连续超过 1024 字符就判定退化（`DEGENERATE_OUTPUT_ERROR_CODE`）；普通正文的阈值在 `repetition-guard` 里是 4096。为什么工具参数更严：一个 JSON 参数里出现 1024 个连续空白，几乎只可能是模型在无限缩进/换行，而不是合法内容。

### 3. Repeated Text: Three Criteria and an Incremental Check

`RepetitionWatch` 的三个常量决定了它的成本模型：

```ts
const FIRST_CHECK_CHARS = 16_000;
const TAIL_CHARS = 64_000;
const WINDOW_CHARS = 60;
const MIN_REPEATS = 5;
```

第一次检查在 16,000 字符，之后每次只保留尾部 64,000 字符（`this.parts = [tail]`）。判据有三层：

1. **行级**：某一行重复 ≥ 5 次且其字符数超过全文一半，判复读。但如果「不同行很多（`counts.size > lineCount / 2`）」就直接放过——正常的表格、列表会命中这一层，必须先排除。
2. **窗口级**：60 字符的滑动窗，同一个窗出现 `max(5, ceil(正文一半/60))` 次即判。
3. **周期级**：从 32 个采样点出发，找同一段 anchor 的下一次出现，得到周期 `period`，再向两侧扩展到「重复覆盖 ≥ 5 个周期且 ≥ 正文一半」。

`aggressive` 模式额外加一条「85% / 95% 行都在重复」的判据。默认是 `standard`，因为三层判据已经在代码块、日志、长表格上做了足够让步。

检查是**增量**的：`feed(delta)` 只处理新增字符，到检查点才拼接判断。所以它对长输出的开销与输出长度近似线性，而不是每来一个 delta 就重扫全文。

### 4. Turn Taint: Untrusted Content Poisons the Turn

```ts
export function messageTaintsTurn(message: AgentMessage): boolean {
  const metadata = asOptionalRecord(Reflect.get(message, "__openclaw"));
  return (
    metadata?.turnTainted === true ||
    metadata?.resultContentSource === "network" ||
    (message.role === "toolResult" && getInternalToolResultContentSource(message) !== undefined)
  );
}
```

`resultContentSource: "network"` 表示这条工具结果来自网络（网页、抓取）。这一轮一旦被染，后续的 assistant 消息都带 `__openclaw.turnTainted = true`：

```ts
markAssistant: (message: AssistantMessage) => withAssistantTurnTaint(message, tainted),
streamConfig(config: AgentLoopConfig): AgentLoopConfig {
  const observe = providerToolResultObserver.get(config);
  return providerToolResultObserver.set({ ...config }, (result) => {
    tainted = true;
    observe?.(result);
  });
},
```

染色的用途不在这个包里——这个包只负责**把事实记准**：这一轮的模型输出，是在读过外部内容之后产生的。下游（安全策略、审计、渠道投影）据此决定要不要降权。

记忆召回单列了一组工具名，因为「召回」不等于「干净」：

```ts
const memoryRecallTools = new Set([
  "memory_get",
  "memory_search",
  "dispatch_action",
  "tool_call",
  "exec",
  "wait",
]);
```

`unresolvedRecall` 对 `exec` / `wait` 有一串精细豁免：有 `durationMs` 且有 `exitCode`（真的跑完了）、`status: "running"` 且带 `sessionId` 与 `startedAt`（还在跑）、审批态（`approval-pending` / `approval-unavailable`）——这些都不算「读到了不可信内容」，因为结果还没回来。只有在结果不明（`idempotencyKey` 不是 `shell-result:` 开头、`callCount !== 0`）时才染色。

`isActiveTurnTainted` 的读法是「从后往前找最后一条有结论的消息」：

```ts
export function isActiveTurnTainted(messages: readonly AgentMessage[]): boolean {
  const read = createTurnTaintReader();
  let tainted: boolean | undefined;
  messages.findLast((message) => (tainted = read(message)) !== undefined);
  return tainted === true;
}
```

`user` 消息一律返回 `false`——用户自己说的话是新的信任边界起点。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 这个包自己发模型请求 | 不发。`streamFn` / `runtime` 外部注入，缺了直接抛 `runtime dependency "streamSimple" is not configured` |
| 工具并行就是 `Promise.all` | 自己排微任务链：工具回调 `onStart` 才放行下一个，启动失败即停止后续启动 |
| 一个工具 terminate 就结束整轮 | 要**整批**都 terminate（或宿主 `completesToolTurn` 返回 true） |
| 被跳过的工具没有消息 | 一律补一条结果（`skipped` / `blocked` / `aborted`），否则转录里 toolCall 无配对 |
| 用户插话只是排到下一轮 | 新消息会立刻 abort 已达 `ready(safe)` 的 `interruptible` 工具，产出「部分结果 + 被新消息打断」 |
| `getSteeringMessages` 只在请求前查一次 | 三个检查点：请求前、每批工具前、回合结束后 |
| 系统更新消息也算用户输入 | 单列 `promptContext`，且**不重置**重复调用计数 |
| 重复调用只按「同名同参」判 | 两条线：精确 key 与工具投影后的 key，取 `max`；`repeatable` / `dispatch` 目标另有豁免 |
| 复读检测是攒完再扫全文 | 增量 `feed(delta)`，16k 首查、之后只留尾部 64k，三条判据（行 / 窗 / 周期） |
| `turnTainted` 是给模型看的提示 | 是给宿主的元数据（`__openclaw` 命名空间），不影响模型收到的文本 |
| 中止时不写消息 | 写一条 `stopReason: "aborted"` 的 assistant 消息；只有宿主本地错误才直接抛 |

## 读这一册要记住的三件事
1. **两层循环 + 三个 steering 检查点**是全部时序的骨架；`hasMoreToolCalls` 由 `continuationRequired` / `endTurn === false` / 批次 `terminate` 三处共同决定。
2. **分段提交**让 async 工具在 `toolcall_end` 就开跑（`structuredClone` 切片、`stopReason: "toolUse"`、共享 `turnId`），批次之间靠 admission 信号量串行。
3. **四道防护各有阈值**：重复调用 3 提示 / 20 停（`tool_repeat_limit`）、工具参数空白 1024、正文空白 4096、复读三段判据；回合污染的判定是「读过网络或未解析的记忆召回」。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Tools.md)
- [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Hermes Agent（`repetition-guard` 的判据来源，MIT）](https://github.com/NousResearch/Hermes-Agent)
- [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents)

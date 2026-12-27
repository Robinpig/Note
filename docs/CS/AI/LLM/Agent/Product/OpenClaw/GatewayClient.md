## Introduction

`packages/gateway-client` 46 个 `.ts` 文件（其中 5 个是 `*.test-support.ts`），是**唯一一个真的把 WS 连接跑起来的 TS 客户端**。原生五端用各自的 Swift / Kotlin 实现，但语义对齐的就是这一包。

它不定义协议（那是 `gateway-protocol` 的事），它解决协议之外的四个问题：

| 问题 | 落点 |
| :--- | :--- |
| 一条连接从 open 到 ready 经过什么 | `protocol-client.ts` 的 `Handshake` 六态阶梯 |
| 请求在断线、暂停、超时之间怎么不丢不错 | `pending-request.ts` 的待办表与三条重试路由 |
| 什么时候该重连、什么时候该停手问人 | `reconnect-policy.ts` + `client.ts` 的一次性重试预算 |
| 事件流怎么变成可直接渲染的会话状态 | `session-subscriptions.ts` 引用计数 + `session-projection.ts` 纯 reducer |

外加一个容易被忽略的第五件：`packages/session-url-contract`（9 个文件）把「会话在 URL 里怎么写」也变成了契约。

## Mental Model

三个关注点正交，必须分开看：

1. **连接与重连**：`GatewayProtocolClient` 只管一条 TCP/WS 的生命周期，它不知道业务方法；
2. **请求与重试**：待办表按 id 索引，重试是「同一条待办再发一次」，不是「新请求」；
3. **状态复制**：订阅是引用计数的共享资源，投影是纯函数。这一层完全没有网络。

`GatewayClient`（`client.ts`，44 KB）是把三者粘起来的外壳：它造 socket、管设备身份、选择凭证、维护 tick 心跳、并持有那几笔「一次性重试预算」。

<div style="text-align: center;">

![](./img/openclaw-gateway-client.svg)

</div>

<p style="text-align: center;">图 1. 客户端的三条正交线：上左是握手六态阶梯，上中是请求待办的三种重试路由，上右是重连闸；中带是订阅引用计数，下带是投影与 URL 契约。</p>

## Handshake: challenge Is Not Decoration

### The Six-State Ladder

```ts
const enum Handshake {
  Waiting = 0,
  Preparing = 1,
  ConnectSent = 2,
  CursorSent = 3,
  Hello = 4,
  Ready = 5,
}
```

阶梯是单调的，判断也全部基于大小比较：

```ts
get connecting(): boolean {
  return this.#handshake > Handshake.Waiting && this.#handshake < Handshake.Hello;
}
```

`connecting` 只在「已开始、未拿到 hello」之间为真。`Ready` 之后即使 socket 还开着，也不再叫 connecting。

### Two Entries: Wait for challenge, or Connect Directly

socket open 之后有两种走法，由 `handshake.mode` 决定：

- **`require-challenge`**：必须等服务端发 `connect.challenge` 事件。open 时先挂一个 `handshake.timeoutMs` 定时器，超时且仍未收到 challenge 就 `close(1008, "connect challenge timeout")`；收到的 challenge 里 `nonce` 为空则立刻 `close(1008, "connect challenge missing nonce")`。
- **`fallback`**：超时后不再等，直接发 connect（`recordTiming("fallback")`）。

为什么要有 fallback？因为老服务端不发 challenge。这个分支让新版客户端能连旧网关，代价是**它放弃了 challenge 提供的防重放**——所以 timing 里专门记了一笔 `usedFallback`，让调用方能知道这次连接是不是降级过。

challenge 的载荷只取三个字段，且都做了窄化：

```ts
this.#challenge = {
  nonce,
  ts: typeof ts === "number" && Number.isSafeInteger(ts) && ts >= 0 ? ts : null,
  capabilities: filterStringEntries(payload?.capabilities),
};
```

`capabilities` 是关键：它就是服务端在**认证之前**愿意公开的那部分 server caps。客户端据此决定第一个请求能不能提前发（见下文 cursor 通道）。

### `connect` Is Itself an Ordinary Request

```ts
void this.#requests
  .request<HelloOk>(socket, "connect", this.opts.buildConnectParams(plan), {
    timeoutMs: null,
    onSent: () => { this.#handshake = Math.max(this.#handshake, Handshake.ConnectSent); },
  })
```

`timeoutMs: null` 意味着待办表不设超时——握手的超时由外层 `startGatewayConnectTimeout` 管，超时动作是 `close(4000, "connect timeout")`。不发超时错，是因为此时还没有「请求失败」的语义，只有「这条连接没戏了」。

拿到 `hello-ok` 之后有五个动作，顺序不能换：

```ts
this.#handshake = Handshake.Hello;
this.#requests.settleCursor?.();
this.#requests.maxPayloadBytes = hello.policy?.maxPayload;
this.#requests.setSuspensionPhase(hello.snapshot?.suspension?.phase);
this.reconnectSupervisor.reset();
```

`settleCursor` 先放行那条被挂起的订阅请求；`maxPayloadBytes` 从预认证上限抬到真实上限；`suspension.phase` 如果本身就是 `draining`，那么连上就要立刻进入暂停态——不是等第一个事件才知道。

## Requests: One Pending Table, Three Retry Routes

### Three Special Identities in the Pending Table

```ts
type GatewayPendingRequest = {
  expectFinal: boolean;
  onAccepted?: (payload: unknown) => void;
  unbounded: boolean;
  resend?: () => void;
  retryStartup?: (retryAfterMs?: number) => void;
  prepareRetry: () => boolean;
  waitingForResume?: boolean;
  afterHello?: () => void;
};
```

- **`expectFinal` + `accepted`**：服务端可以先回一条 `payload.status === "accepted"`，此时 `onAccepted` 触发一次、Promise **继续挂着**等最终结果。长任务靠这个把「已受理」和「已完成」分开，而不是靠超时猜。
- **`unbounded`**：`timeoutMs` 传 `null` 的请求不设超时（`connect` 就是），`hasUnboundedPending` 让外壳知道还有这种请求在飞。
- **`afterHello`**：Ready 之前的请求被扣住，hello 之后 `releaseHeldRequests` 逐个放行。

### One Exception: cursor Jumps the Queue

Ready 之前发的请求一律排队，但订阅有一个例外——**如果挑战里带了 `chat-cursor-subscribe-pipeline-v1`，且这次订阅带了游标**，就不再等 hello：

```ts
if (
  this.#handshake === Handshake.ConnectSent &&
  !this.#connectFailure &&
  method === "sessions.messages.subscribe" &&
  this.#challenge?.capabilities.includes(CHAT_CURSOR_SUBSCRIBE_PIPELINE) &&
  typeof asRecord(asRecord(params).initialHistory).cursor === "string"
) {
  this.#handshake = Handshake.CursorSent;
  defer = "cursor";
}
```

`CursorSent` 这个态存在的理由就是它：请求已经发出去，但**超时窗口还没开始计**。窗口在 hello 时才 arm：

```ts
if (deferUntilHello === "cursor") {
  this.settleCursor = (error) => {
    this.settleCursor = undefined;
    if (error) { if (retire(error.code)) reject(error); }
    else if (isPending()) armTimeout(this.nowMs());
  };
}
```

一句话：**先带着游标把历史拉起来，等握手完成才开始算它超时**。这样冷启动时「连上」和「拉历史」是并行的，而不是串行两趟。

### Three Retry Routes, Three Criteria

| 路由 | 触发条件 | 退避 |
| :--- | :--- | :--- |
| 启动期拒绝 | `isRetryableGatewayStartupUnavailableError(error)` 且 `details.method === pending.method` | `max(retryAfterMs, min(8000, 上次*2))` |
| 挂起 / 重启 | `code === "UNAVAILABLE"`、`retryable === true`，且是 suspend / restart 类 | suspend 用 `retryAfterMs`；restart 用 `max(identityRetryMs, retryAfterMs) * (1 + rand*0.2)` |
| 连接重建 | close 决策 `retry === true` | `RetrySupervisor` 指数退避 + 围绕 `retryAfterMs` 的 ±20% 抖动 |

第二条路由只对**登记过 `resend` 的方法**生效，名单是硬编码的五个：

```ts
if (method === "agent.identity.get" || method === "sessions.subscribe" ||
    method === "sessions.groups.list" || method === "question.list" || method === "sessions.list") {
  pending.resend = send;
}
```

这是「幂等 + 必要」的双重筛选：这五个是客户端启动链条上的读操作，重发安全且不重发就连不上；其余请求重发可能造成重复副作用，宁可让它失败。

### bootstrap pause and the Probe

suspend 期间不是所有请求都停——只停那五个可重发的，而且会**放一条探针出去**：

```ts
const pause = pending.resend ? this.#bootstrapPause : undefined;
if (pause && !pause.announced && !pause.timer && !pause.probe) {
  pause.probe = { pending, revision: pause.revision };
}
pending.waitingForResume = Boolean(pause && (pause.announced || pause.probe?.pending !== pending));
if (pending.waitingForResume) return;
```

第一条到的是探针，它照常发；探针成功 → `resumeBootstrapRequests()` 放行全部；探针也失败 → 继续等定时器。`revision` 是防呆：暂停期间又来了新的暂停（比如 draining 变 prepared），旧探针的成功不再被视为「已经恢复」。

`suspension.phase` 的映射也很直白：`accepting` 恢复，`preparing` / `draining` / `prepared` 暂停。

### Timeouts Are Absolute Deadlines, Not Per-Hop Timers

```ts
const armTimeout = (start: number) => {
  if (timeoutMs === undefined) return;
  deadline = start + timeoutMs;
  timeout = setTimeout(() => { ... reject(new GatewayProtocolRequestTimeoutError(...)) }, timeoutMs);
};
```

`deadline` 一旦定下，重试不会延长它——`send()` 开头就检查 `this.nowMs() >= deadline`，过了就干脆不发。唯一的例外是 `initialHistoryResponseWindow`：历史窗口的计时从**真正发出去**那一刻重新算，因为排队等 hello 的时间不该算在历史拉取的预算里。

超时错误带 `requestSent`：区分「还没发出去就超时」和「发出去了没回音」，前者是本地排队问题，后者才可能是服务端卡住。

### Shutdown Settles Everything at Once

```ts
flush(error: Error): void {
  this.settleCursor = undefined;
  this.maxPayloadBytes = MAX_PREAUTH_PAYLOAD_BYTES;
  ...
  this.#requestSequence = 0;
  for (const [id, pending] of retired) {
    pending.cleanup?.();
    this.#finishTiming(id, pending, false, "CLIENT_CLOSED");
    pending.reject(error);
  }
}
```

注意 `maxPayloadBytes` 被**降回预认证上限**：重连后又是「还没 hello」的状态，不能沿用旧连接协商出来的大额度。

## Reconnect: When to Stop Trying

### close Decisions Come From the Shell

`GatewayProtocolClient` 自己不判断「该不该重连」，它把上下文交给 `opts.resolveClose(context)`，拿回 `{ retry, pendingError, reconnectDelayMs }`。上下文里带着这代连接走到哪一步：

```ts
#closeContext(): CloseSnapshot {
  return {
    generation: this.generation,
    socketOpened: this.#socketOpened,
    helloReceived: this.#handshake >= Handshake.Hello,
    connectRequestSent: this.#handshake >= Handshake.ConnectSent,
    connectFailure: this.#connectFailure,
  };
}
```

`socketOpened` 与 `transportValidated` 的区别很要紧：前者是「socket 对象存在」，后者是 `ws.on("open")` 真的触发过。一个 HTTP 层就拒掉的连接（升级被拒）和连上又断的连接，排查路径完全不同。

### Backoff Jitter Is Built Around `retryAfterMs`

```ts
const base = Math.max(retry.delayMs, retryFloorMs);
const ceiling = Math.max(this.opts.reconnect.maxMs, Math.min(Number.MAX_VALUE, retryFloorMs * 1.2));
const lower = Math.max(retryFloorMs, Math.min(base, ceiling / 1.2));
const upper = Math.min(base * 1.2, ceiling);
delayMs = Math.ceil(lower + Math.random() * (upper - lower));
```

`retryFloorMs` 来自服务端的 `retryAfterMs`。设计意图：**服务端说了至少等多久，抖动只能在这个下限之上做**，不能因为随机数把等待时间压到服务端要求的底线以下。`RetrySupervisor` 那层 `jitter: 0` 也是为此——抖动只在这一处加，避免两处叠加。

### When It Should Stop, It Really Stops

`shouldPauseGatewayReconnect` 用一张 19 项的不可恢复表判断：

```ts
const NON_RECOVERABLE_AUTH_ERRORS = new Set<string>([
  ConnectErrorDetailCodes.AUTH_TOKEN_MISSING,
  ConnectErrorDetailCodes.AUTH_TOKEN_NOT_CONFIGURED,
  ConnectErrorDetailCodes.AUTH_BOOTSTRAP_TOKEN_INVALID,
  ConnectErrorDetailCodes.AUTH_PASSWORD_MISSING,
  ConnectErrorDetailCodes.AUTH_PASSWORD_NOT_CONFIGURED,
  ConnectErrorDetailCodes.AUTH_PASSWORD_MISMATCH,
  ConnectErrorDetailCodes.AUTH_RATE_LIMITED,
  ConnectErrorDetailCodes.AUTH_DEVICE_TOKEN_MISMATCH,
  ...
]);
```

三个例外值得记：`OPERATOR_ACCESS_DENIED` 要看 `isGatewayOperatorAccessRetryable`；`PAIRING_REQUIRED` 遇到 `recommendedNextStep === "wait_then_retry"` 反而**不要**暂停；`AUTH_TOKEN_MISMATCH` 与 `AUTH_IDENTITY_HEADER_REQUIRED` 在有设备令牌重试预算时继续试。

这就是「契约给精确码表、客户端按码表决策」的落地处：38 个码不是给人看的文案，是重连与否的开关。

### One-Shot Budget: Exactly One Chance

外壳上挂着一排 `boolean` 预算，每个都只能用一次：

```ts
private pendingDeviceTokenRetry = false;
private deviceTokenRetryBudgetUsed = false;
private approvalRuntimeTokenCompatibilityDisabled = false;
private approvalRuntimeTokenRetryBudgetUsed = false;
private omitRejectedComputerUse = false;
private nodeProtocolTransitionPending = false;
```

语义是「遇到这类拒绝，允许换一种姿势重试**一次**；再失败就认定是配置问题，不再试」。比如设备令牌被拒 → 用存储的令牌重试一次；`computerUse` 被拒 → 下一次 connect 干脆不带它；node 协议不匹配 → 换另一套信封重连一次。没有这些预算，一条错误配置就会变成无限重连风暴。

### A Rejected Upgrade Is a Retryable Error Too

```ts
upgradeError = new GatewayClientRequestError({
  code: "UNAVAILABLE",
  message: `gateway rejected websocket upgrade (HTTP ${statusCode ?? "unknown"}). Check the gateway or proxy logs.`,
  retryable: true,
  details: { reason: "websocket-upgrade-rejected", ...(statusCode === undefined ? {} : { httpStatus: statusCode }), ... },
});
```

WS 握手在 HTTP 层被拒（nginx 502、鉴权中间件 401）时，Node 的 `ws` 只抛一个笼统的 `unexpected-response`。这里把状态码、`location`（脱敏后）和网关错误体里的 `type` 一起塞进 `details`，再标 `retryable`——因为这类失败通常是网关正在重启，等一会儿真能好。

### The Plaintext ws Boundary

```ts
function isTrustedPlaintextWebSocketHost(hostname: string): boolean {
  if (isPrivateOrLoopbackHost(hostname)) return true;
  const normalized = hostname.toLowerCase().trim().replace(/\.+$/, "");
  return normalized.endsWith(".local") || normalized.endsWith(".ts.net");
}
```

明文 `ws://` 只对**私网/回环 + `.local` + Tailscale 的 `.ts.net`** 放行。`allowPrivateWs` 这个开关也只放宽到「主机名」层面，且显式排除裸 IP：

```ts
if (options?.allowPrivateWs === true) {
  return parseGatewayIpAddress(hostForIpCheck) === undefined;
}
```

即：可以为了开发方便对 `ws://my-laptop.local` 放行，但不能对 `ws://10.0.0.7` 放行——IP 不可信，域名至少还要过一次解析。

## Event Sequence and the Gap

```ts
const seq = parsed.seq;
if (seq !== undefined) {
  if (this.#lastSeq !== null && seq > this.#lastSeq + 1) {
    const expected = this.#lastSeq + 1;
    const state = asRecord(parsed.payload).state;
    if (parsed.event === "chat" && (state === "final" || state === "error" || state === "aborted")) {
      this.#dispatchEvent(socket, generation, parsed);
    }
    ...
    this.invoke("gap", () => this.opts.onGap?.({ expected, received: seq }));
    this.closeSocket(4000, "event sequence gap");
    return;
  }
  this.#lastSeq = seq;
}
```

发现序号裂缝时做三件事，顺序有讲究：

1. **先把手上这条终态 chat 事件投出去**——用户至少能看到这一轮结束了，不至于界面永远转圈；
2. `onGap` 通知上层；
3. `close(4000, "event sequence gap")`，让重连逻辑去拿快照重建。

也就是说：**裂缝不修补，只重建**。增量流一旦丢帧，靠猜补不回来，唯一正确的动作是重新对齐快照。投影层对应地有 `hasTransportGap` 标记，让 UI 知道这段历史不可信。

## Session Subscriptions: Reference-Counted Resources

### One Wire Subscription, Many Handles

`GatewaySessionMessageSubscriptionCoordinator` 把「同一会话的多个订阅者」合并成一条 `sessions.messages.subscribe`。合并的键不是原始字符串，而是可选等价函数：

```ts
const existing = [...this.#entries].find((candidate) =>
  candidate.scopeAgentId === scopeAgentId &&
  ([...candidate.requestedKeys].some((k) => this.#areKeysEquivalent(k, normalizedKey)) ||
    (candidate.key !== "global" && this.#areKeysEquivalent(candidate.key, normalizedKey))),
);
```

`keysEquivalent` 一旦有活跃条目就**不许换**：

```ts
if (this.#keysEquivalent || this.#entries.size > 0) {
  throw new Error("Session message key equivalence cannot change for an active connection");
}
```

因为等价关系变了，已合并的条目就可能其实不该合并——这种错误没法事后修补。

### Three Admission States

```ts
admission: "pending" | "active" | "uncertain";
```

- `pending`：已登记、还没拿到服务端确认的规范 key；
- `active`：服务端回了 key，之后可以复用；
- `uncertain`：**释放失败**。这是最容易被忽略的一档——unsubscribe 失败时不能假装干净，必须记成 uncertain，让下一次 acquire 重新走一遍准入（`entry.plainFallback = null; needsAdmission = true;`）。

### Capability Upgrades Require Resubscription

订阅有三种能力：`narration`（只旁白）、`includeApprovals`（要审批回放）、`includeLiveToolOutput`（要实时工具输出）。后两者一旦有新的订阅者要，就得重发订阅：

```ts
const mode = hasFullOwner ? undefined : "narration";
if (!replay && !initialHistory && entry.admission === "active" &&
    entry.mode === mode && entry.includeLiveToolOutput === includeLiveToolOutput) {
  return { key: entry.key };
}
```

第一条判断是**幂等短路**：能力组合没变就不发请求。这条短路是这套机制能用的前提，否则每个订阅者都会触发一次重订。

### unsubscribe Only When Truly Needed

```ts
if (this.#retired ||
    (!waitForWire && remaining.length > 0 &&
      (entry.mode === "narration" || remaining.some((h) => h.mode !== "narration")) &&
      (!entry.includeLiveToolOutput || remaining.some((h) => h.includeLiveToolOutput)))) {
  this.#finishRelease(entry, subscription);
  return Promise.resolve();
}
```

翻译一下：**还有别的 handle 需要同样的能力，就只摘掉自己，wire 不动**；只有最后一个 handle 走了才 `sessions.messages.unsubscribe`。`#retired`（连接被替换）时则完全跳过网络动作——旧连接的订阅在新连接上没有意义。

## Projection: A Pure Reducer, Snapshots Win

### The scope Guard

```ts
function scopesMatch(left: SessionProjectionScope, right: SessionProjectionScope): boolean {
  return SESSION_PROJECTION_SCOPE_KEYS.every(
    (key) => left[key] === undefined || right[key] === undefined || left[key] === right[key],
  );
}
```

五个 scope 键（`sessionKey` / `sessionId` / `agentId` / `lifecycleRevision` / `activeLeafEntryId`）任一冲突就不匹配。注意「undefined 视为通配」——调用方只知道自己关心的那几个键，不该被迫填全。

不匹配时两种处理：live 事件**丢弃**（不是我的会话），快照**重置**（世界变了）。

### Local Optimistic Entries Must Survive a Snapshot

发送中的用户消息在服务端快照里还不存在。对账时不能简单「以快照为准」，否则消息会闪一下消失：

```ts
for (const current of state.entries) {
  if ((!current.live && !current.pending) || options.shouldIncludeMessage?.(current.message) === false) continue;
  const matches = entries.filter((entry) => entryMatches(entry, current, true));
  const uniqueMatch = matches.length === 1 ? matches[0] : undefined;
  const terminalMatch = findUniqueSnapshotTerminalMatch(current, matches, run, entries);
  if ((uniqueMatch && (sameAssistantPersistenceReceipt(uniqueMatch.identity, current.identity) ||
        !isUnsequencedLiveTerminal(current, run))) || terminalMatch) {
    continue;  // 快照里已经有了，摘掉本地副本
  }
  entries = insertEntry(entries, current, runs);  // 快照里还没有，保住它
}
```

`uniqueMatch` 要求**唯一**匹配：匹配到多条就说明身份信息不足以判定是同一行，此时宁可插入也不覆盖。

### `inferredSnapshotTerminal`: A Bet You Can Withdraw

流式终态消息有时先到、快照后到。`runs[runId].inferredSnapshotTerminal` 记下「我推断这条终态行对应快照里的哪一行」，下一轮对账再验：

```ts
if (candidateRemains && visible && terminalMatch?.inferred) continue;
if (candidateRemains && visible && !terminalMatch) entries = insertEntry(entries, inferred.entry, runs);
const { inferredSnapshotTerminal: _inferred, ...settledRun } = run;
```

推断成立就继续压着；推断落空就把它插回去；无论哪种，这个字段都被清掉——**推断只活一轮**，不允许变成永久假设。

`MAX_ACCEPTED_FINAL_MESSAGES_PER_RUN = 32` 是这个机制的上界：一轮对话最多记 32 条已接受的终态身份，超了就丢最旧的。

### Six run States

`streaming` / `completed` / `error` / `aborted` / `timeout` / `yielded`。`updateRun` 里专门处理了「error 之后又 streaming」的重开：

```ts
const resumesErrorProjection =
  current?.status === "error" && incoming.status === "streaming" && current.seq !== undefined && ...
```

一个 run 中途被重试（同 runId 又活过来）是真实存在的，投影不能把它当两条。

## URL Contract: How a Session Appears in the Address Bar

`session-url-contract` 9 个文件，解决的是「同一条会话，URL、CLI、分享链接三处写法必须能互相解析」。

### Path Syntax

```
/{basePath}/{chat|dashboard}/{agentId}                 → main
/{basePath}/{chat|dashboard}/{agentId}/~key/{...}      → 强制字面量
/{basePath}/{chat|dashboard}/{agentId}/{segment}       → 短引用或字面量
```

两段及以上必须逐段解码，段内 `~dot` / `~dotdot` / 前导 `~~` 是转义：

```ts
if (segment === "~dot") return ".";
if (segment === "~dotdot") return "..";
return decodeURIComponent(segment.startsWith("~~") ? segment.slice(1) : segment) || null;
```

`~dotdot` 的存在说明一件事：**路径里可能出现 `..` 这种 rest 片段，但绝不能让它变成目录穿越**。做法是先编码成 token，解析后才还原成字符串，而不是反过来去过滤 `..`。

### Which rest Segments Are Reserved

```ts
const FIXED_RESERVED_SESSION_RESTS = new Set(["main", "global", "boot", "sessions"]);
```

`main` / `global` / `boot` / `sessions` 加上用户配置的 mainKey，都不能被当成短引用解析——否则一个叫 `main` 的会话会永远打不开自己的短链。

### Short-Reference Regex and slug

```ts
const SHORT_SESSION_REF_RE = /^(?:.*-)?([0-9a-f]{8,32})$/iu;
```

`slug-<8~32 hex>` 或裸 hex。slug 的生成规则藏着一个细节：

```ts
.match(/^.*[g-z][a-z0-9]*/u)?.[0] ?? ""
```

要求 slug 里**至少含一个 g–z 的字母**。原因是短 id 本身是 hex（只有 a–f），如果 slug 也只用 a–f，整个片段就可能被误判成更长的 hex 串。

### Share Paths: The Prefix Is the Query

```ts
const CATALOG_SHARE_PATH_RE = /^([a-z][a-z0-9-]*)\/(?:[a-z0-9]+-)*([a-zA-Z0-9]{12,})$/u;
```

`<route>/<slug->?<threadId 前缀>`，最短 12 位、最长 32 位。类型里写得很直白：

```ts
lookup: "catalog-list-search-by-thread-id-prefix";
ambiguity: "multiple-results-or-next-cursor";
```

**前缀不是唯一键**——12 位前缀可能命中多条，所以解析结果是「候选集 + 游标」，不是「一条记录」。把这一点写进类型而不是注释，是为了让调用方无法忘记处理歧义。

`CONTROL_UI_RESERVED_ROUTE_SEGMENTS`（44 项）挡住 `/chat/...` 这类真路由被误当分享路径。

### Public Share Tokens

```ts
export const CONTROL_UI_PUBLIC_SESSION_SHARE_TOKEN_MAX_LENGTH = 7_000;

function isSyntacticallyValidPublicSessionToken(token: string): boolean {
  const encoded = token.startsWith("v1.") ? token.slice(3) : "";
  return token.length <= CONTROL_UI_PUBLIC_SESSION_SHARE_TOKEN_MAX_LENGTH &&
    encoded.length > 0 && encoded.length % 4 !== 1 && /^[A-Za-z0-9_-]+$/u.test(encoded);
}
```

只做**语法**校验：`v1.` 前缀、base64url 字符集、长度、以及 `%4 !== 1`（这是 base64 不可能出现的余数，用来挡明显的垃圾）。内容是否有效是服务端的事——这一层刻意不看。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 连上 websocket 就开始发请求 | Ready 之前的请求被扣住；只有带游标且服务端声明 `chat-cursor-subscribe-pipeline-v1` 的订阅能抢先 |
| `connect` 是一条特殊帧 | 它是普通 `req`，只是 `timeoutMs: null`，超时由外层 30s 定时器管 |
| 超时从发出去开始算 | 排队时间也算（除 `initialHistoryResponseWindow` 外），且重试不延长绝对 deadline |
| 事件丢序号就跳过继续 | 先投递手上那条终态 chat，再 `close(4000)` 让重连重建快照 |
| 重连退避纯指数 | 围绕服务端 `retryAfterMs` 做 ±20% 抖动，不得低于该下限 |
| 所有断线都该重连 | 19 项不可恢复认证码直接停手；`PAIRING_REQUIRED` 的 `wait_then_retry` 反而继续 |
| 每个订阅各自发一条 subscribe | 引用计数合并成一条，能力升级才重订，最后一个 handle 走才 unsubscribe |
| 释放失败就当成功 | 失败记 `uncertain`，下次 acquire 重新准入 |
| 快照一到就以快照为准 | 本地 live/pending 条目若在快照里找不到唯一匹配，要保住 |
| 映射推断会一直保留 | `inferredSnapshotTerminal` 只活一轮，对账后即清 |
| `paths` 里的 `..` 靠过滤挡 | 用 `~dotdot` 编码进来，解析后才还原，不做字符串过滤 |
| 分享短链前缀唯一 | 类型里写明 `ambiguity: multiple-results-or-next-cursor` |

## 读这一册要记住的三件事
1. **握手是阶梯而非布尔**：六态 + generation 守卫，challenge 有 `require-challenge` 与 `fallback` 两条路，fallback 会被 timing 记下来。
2. **请求靠待办表活**：绝对 deadline、三条互不重叠的重试路由、五个方法的 resend 白名单、预认证额度在 hello 后抬升、关闭时降回。
3. **状态层是纯的**：订阅引用计数 + 三档准入，投影是带 scope 守卫的 reducer，快照为准但保住乐观条目，裂缝只重建不修补。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Protocol](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Protocol.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [RFC 6455: The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [Tailscale: MagicDNS and .ts.net](https://tailscale.com/kb/1081/magicdns)

## Introduction

"worker" 这个词在 OpenClaw 里有明确所指，且容易和另外两个概念混：

| 概念 | 位置 | 是什么 |
| :--- | :--- | :--- |
| **worker** | `src/worker/` | 由 Gateway 派生、受 launch descriptor 约束的**执行进程**，跑一次会话的 agent 循环 |
| node | `src/node-host/` + `apps/*` | 设备侧的常驻执行体（手机、桌面壳），有 `role: node` 与能力声明 |
| cron job | `src/cron/` | 调度记录，本身不执行，靠派生 worker 或 node 干活 |

三者的关系是**派发者与执行者**：Gateway 是唯一的调度与授权中心，worker 是它生出来的一次性（或受保留策略约束的）执行体。这一册讲的就是这条"派生—握手—跑—回收"的链路，重点是它比普通客户端多出来的三道约束：**launch descriptor 的形状、admission 的等值校验、feature 集合的协商**。

`src/worker/` 148 个文件、101 个非测试源文件，体量集中在三处：`embedded-agent.runtime.ts` 37 KB（跑 agent 循环）、`worker-connection*.ts` 共约 70 KB（握手与帧面）、`launch-descriptor.ts` 13 KB（约束的形状）。

## Mental Model

### Spawning a Session Signs a Versioned Contract

Gateway 决定"要跑一次 agent"时，不是随手 spawn 一个进程，而是先写一份 **launch descriptor**：

```ts
export type WorkerLaunchPlan = {
  version: 4;
  admission: WorkerLaunchAdmission;
  assignment: WorkerLaunchAssignment;
};

export type WorkerLaunchDescriptor = WorkerLaunchPlan & {
  connectionEndpoint: WorkerConnectionEndpoint;
  ...
};
```

`version: 4` 是硬编码的 `LAUNCH_VERSION`。它不是一个营销版本号：descriptor 的字段集合决定 worker 认为"哪些约束存在"，而约束（权限模式、containment root、工具授权、浏览器/计算机描述符）一旦缺失，worker 就可能在一个比 Gateway 预期更宽松的环境里跑起来。所以 descriptor 版本不匹配时是**拒绝启动**，不是"尽量兼容"。

这份合同有三段：

- **admission**：这次会话的身份（`environmentId` / `sessionId` / `ownerEpoch` / `rpcSetVersion` / `handshake`）；
- **assignment**：这次会话的权力（`permissionMode`、`workerContainmentRoot`、工具授权、浏览器与计算机能力）；
- **connectionEndpoint**：连哪儿、怎么连（含 TLS pin）。

<div style="text-align: center;">

![](./img/openclaw-worker.svg)

</div>

<p style="text-align: center;">图 1. worker 的三道约束：左边是 descriptor（v4 三段，版本不匹配即拒启），中间是 admission 握手（五个字段等值 + feature 集合相等，三类错误只有两种可重试），右边是帧面（req/res 按 id 配对、event 无 id、maxPayload 与心跳额度），底部是 feature 协商——能力是逐条开关，不是版本号。</p>

## The Launch Descriptor

### Identity Part: admission

```ts
type WorkerLaunchAdmission = Omit<WorkerConnectParams["admission"], "runId"> & {
  sessionId: string;
};
```

`environmentId`、`sessionId`、`ownerEpoch`、`rpcSetVersion` 四个标识加上 `handshake`。其中两个值得解释：

- **`ownerEpoch`**：会话归属的"纪元"。会话被接管、迁移、重新分配时递增，因此旧 worker 拿着旧 epoch 一握手就露馅——它不需要"知道会话已经易主"，只需要证明自己的 epoch 过期。
- **`rpcSetVersion`**：RPC 方法集的版本（当前 `WORKER_RPC_SET_VERSION = 1`）。它约束的是"这次会话允许调用哪些方法"，而不是"客户端库版本"。

### Authority Part: assignment

```ts
type WorkerLaunchPermissionContext =
  | { permissionMode: SessionPermissionMode; workerContainmentRoot: string }
  | { permissionMode?: never; workerContainmentRoot?: never };
```

这个联合类型是一个很干净的表达：**要么两者都给，要么两者都不给**。`permissionMode` 与 `workerContainmentRoot` 是一对——权限模式决定"能做多大事"，containment root 决定"能在哪个目录里做"。只给其中一个，就会出现"高权限但无边界"或"有边界但无权限语义"的半残状态，所以类型层面直接禁止。

`assignment` 里还挂着浏览器、计算机、GitHub 三类能力的描述符（`BrowserLaunchSchema` / `ComputerLaunchSchema` / `GitHubLaunchSchema`），以及 `WorkerToolAuthority`。这些不是"开关集合"，而是**结构化能力声明**：浏览器要带能力描述符，GitHub 要带 binding，工具要带授权面。空对象不等于全部可用，缺字段等于不可用。

### Connection Part: endpoint

```ts
const socketOptions = {
  ...target.options,
  maxPayload: WORKER_PROTOCOL_MAX_INFERENCE_PAYLOAD_BYTES,
};
```

`maxPayload` 直接用推理载荷上限。这不是随意选的值：worker 的主要流量就是推理请求与流式响应，用别的上限（比如更小的控制帧上限）会让长上下文直接断连。

## Admission As Equality Check

### The Handshake Is a Strict Comparison

worker 连上后发的第一帧就是 `connect`：

```ts
const frame: WorkerConnectRequestFrame = {
  type: "req",
  id: admissionId,
  method: "connect",
  params: {
    ...connectionOptions.connectParams,
    minProtocol: PROTOCOL_VERSION,
    maxProtocol: PROTOCOL_VERSION,
  },
};
```

注意 `minProtocol` 与 `maxProtocol` **都设成同一个版本**——worker 不做协议降级协商。两端版本不一致就直接失败，因为"部分兼容的 worker 协议"会让安全约束（比如 exec 审批帧）在半懂不懂的状态下被跳过。

Gateway 回的 `hello.ok` 要过一道全等校验：

```ts
function matchesAdmission(connectParams: WorkerConnectParams, hello: WorkerHelloOk): boolean {
  const expected = connectParams.admission;
  return (
    hello.environmentId === expected.environmentId &&
    hello.sessionId === expected.sessionId &&
    hello.ownerEpoch === expected.ownerEpoch &&
    hello.rpcSetVersion === expected.rpcSetVersion &&
    hello.protocolFeatures.length === expected.handshake.protocolFeatures.length &&
    hello.protocolFeatures.every((feature) => expected.handshake.protocolFeatures.includes(feature))
  );
}
```

五个字段全等 + feature 集合**元素级相等**（长度相等且互相包含）。这里为什么用集合相等而不是"包含"：如果 Gateway 回了 worker 没声明的 feature，说明两边对"这次会话能做什么"的理解已经不同——worker 会以自己声明的集合为准去解释后续帧，于是可能出现"Gateway 认为能用某能力、worker 不知道"的静默错位。宁可在握手时失败。

### Frame ids Must Match

```ts
if (admission === "pending") {
  if (!validateAdmissionResponse(frame) || frame.id !== admissionId) {
    closeInvalidWorkerFrame(socket);
    rejectAttempt(new WorkerAdmissionError("invalid-handshake", false));
    return;
  }
```

`admissionId` 是每次尝试新生成的 `randomUUID()`。id 不匹配就**直接关连接**（`closeInvalidWorkerFrame`），而不是忽略这一帧继续等——因为一条对不上号的响应意味着对面在回别的东西，继续等只会把"错位"演成"超时"。

### Three Error Classes, Only Two Retryable

| 错误类型 | 触发 | 可重试 |
| :--- | :--- | :--- |
| `WorkerAdmissionError` | 明确的拒因（`gateway-shutdown` / `gateway-unavailable` / `invalid-handshake` …） | 仅当 `frame.error.retryable === true` **且** 原因是那两种 |
| `WorkerConnectionInterruptedError` | 传输层中断（握手超时、send 失败、socket 在 hello 前关闭） | 按退避重试 |
| `WorkerConnectionEndpointError` | TLS pin 校验失败 | 不重试同一地址 |

```ts
export function isRetryableWorkerCloseReason(reason: WorkerProtocolCloseReason): boolean {
  return reason === "gateway-shutdown" || reason === "gateway-unavailable";
}
```

这个白名单很短，但方向正确：`gateway-shutdown`（Gateway 正在重启）与 `gateway-unavailable`（暂时不可用）是**外部状态**，等一等可能就好；而 `invalid-handshake`、`owner-epoch-stale` 之类是**自己不对**，重试只会重复被拒。把 `GatewayWebSocketTlsPinError` 单独映射成 endpoint 错误，也是同一个道理：证书 pin 不匹配说明连错了机器或有人中间人，换时间重试没有意义。

## The Frame Surface

### Three Frame Kinds

worker 与 Gateway 之间只有三种帧形状：

| 形状 | 有无 `id` | 用途 |
| :--- | :--- | :--- |
| `req` | 有 | 发起一个方法调用（`connect`、`worker.transcript.commit`、`worker.inference.start` …） |
| `res` | 与 req 相同 | 应答，`ok` 带结果或带 `error` |
| `event` | 无 | 单向通知（`worker.inference.event`、`worker.inference.terminal`、`worker.gatewayTool.update`） |

`event` 无 id 是刻意的：流式推理的中间片、工具调用的进度回传都不该被当成"需要应答的请求"，否则每个 token 都要一次往返确认。

### The Quota Table

以下常量都在 `packages/gateway-protocol/src/schema/` 里，集中在协议层而不是 worker 实现里——因为它们约束的是两端，不是一端：

| 常量 | 值 | 约束什么 |
| :--- | :--- | :--- |
| `WORKER_PROTOCOL_MAX_INFERENCE_PAYLOAD_BYTES` | 等于媒体载荷上限 | 单帧（也是 socket maxPayload） |
| `WORKER_PROTOCOL_MAX_METHOD_LENGTH` | 64 | 方法名长度 |
| `WORKER_HEARTBEAT_INTERVAL_MS` | 15,000 | 心跳周期 |
| `WORKER_TRANSCRIPT_MAX_BATCH_MESSAGES` | 64 | 一次 transcript 提交的条数 |
| `WORKER_INFERENCE_MAX_CONTEXT_MESSAGES` | 1,024 | 一次推理带的上下文条数 |
| `WORKER_INFERENCE_MAX_OUTPUT_TOKENS` | 1,000,000 | 单次推理输出上限 |

`1,024` 条上下文这个数字值得记：它是**条数**上限，不是 token 上限。上下文窗口的压缩（ContextEngine 那册）负责让 1,024 条塞得进模型窗口；这里的上限保证"帧不会因为条数无限而无法预测大小"。

### A Frame Parse Failure Closes the Connection

```ts
const parsed = parseFrame(data);
if (!parsed.ok) {
  closeInvalidWorkerFrame(socket);
  return;
}
```

无法 JSON 解析的帧不跳过、不忽略，直接关。理由与 id 校验一致：一个解不开的帧说明对端状态已经不可信，继续在同一连接上通信等于用不可信通道做权限判断。

## Feature Negotiation

### Capabilities Are Individual Switches

worker 协议没有"协议版本 3 支持 X、版本 4 支持 Y"这种阶梯，而是**一串 feature 字符串**，两侧交换集合后做交集：

```ts
export const WORKER_EXECUTION_CONTEXT_PROTOCOL_FEATURE = "worker-execution-context-v2";
export const WORKER_EXECUTION_AUTHORITY_PROTOCOL_FEATURE = "worker-execution-authority-v1";
export const WORKER_GATEWAY_TOOLS_PROTOCOL_FEATURE = "worker-gateway-tools";
export const WORKER_EXEC_APPROVAL_PROTOCOL_FEATURE = "worker-exec-approval";
...
```

名字里带 `-v1` / `-v2` 是**同名协议的换代**（换代会新增 feature 名，而不是原地改语义）。这么做的好处是灰度：新 Gateway 可以对旧 worker 只启用旧 feature 集合，而不是"要么全支持要么不能用"。

### Four features Decide Startability in the Current Mode

```ts
export function supportsCurrentWorkerLaunch(
  handshake: Pick<WorkerAdmissionHandshake, "protocolFeatures"> | null | undefined,
): boolean {
  return (
    handshake?.protocolFeatures.includes(WORKER_EXECUTION_CONTEXT_PROTOCOL_FEATURE) === true &&
    handshake.protocolFeatures.includes(WORKER_EXECUTION_AUTHORITY_PROTOCOL_FEATURE) &&
    handshake.protocolFeatures.includes(WORKER_GATEWAY_TOOLS_PROTOCOL_FEATURE) &&
    handshake.protocolFeatures.includes(WORKER_EXEC_APPROVAL_PROTOCOL_FEATURE)
  );
}
```

四项缺一不可：执行上下文（v2）、执行权限、Gateway 工具、exec 审批。前两项给"能干什么"，第三项给"能调 Gateway 侧工具"，第四项给"危险命令要审批"——**缺第四项等于一个没有审批闸的执行体**，所以它不是"可选增强"，而是启动门槛。

### The Rest of the Capability Surface

其余 feature 按职责分四组：

| 组 | feature |
| :--- | :--- |
| 记录 | `worker-transcript-commit-v1`、`worker-live-event-v1`、`worker-tool-attempts-v1`、`worker-terminal-evidence-v1` |
| 推理 | `worker-inference-v1`、`worker-local-inference-v1`、`worker-local-mcp-v2` |
| 生命周期 | `worker-lineage-start-v1`、`node-worker-idle-retention-v1`、`worker-requester-process-stop-v1`、`node-worker-process-changes-v1` |
| 外部绑定 | `worker-github-refresh`、`worker-native-process-owner-v1` |

`worker-local-inference-v1` 与 `worker-local-mcp-v2` 的存在说明一件事：worker **不是纯瘦客户端**。它可以在自己那侧跑推理（本地模型）、也可以在自己那侧跑 MCP server，Gateway 只做编排与授权。这与 node-host 的定位有重叠，但边界清楚：node 是**设备**（有屏幕、有定位、有相机），worker 是**进程**（有工作目录、有 containment root、随会话生灭）。

## Connection Lifecycle With the Gateway

```ts
logWorkerStartupPhase("connect-start");
...
logWorkerStartupPhase("socket-open");
...
logWorkerStartupPhase("hello-sent");
...
logWorkerStartupPhase("hello-ok-received");
```

四个相位点（`connect-start` / `socket-open` / `hello-sent` / `hello-ok-received`）是排障的主干：worker 起不来时，日志停在哪一条就说明卡在哪一段——DNS/TLS（停在 connect-start 之后）、Gateway 鉴权（停在 hello-sent 之后）、还是 Gateway 主动拒（收到 `close` 带 reason）。

超时只有一个 `attemptTimeoutMs`，覆盖"从建 socket 到收到 hello"整段：

```ts
attemptTimeout = setTimeout(() => {
  rejectAttempt(
    new WorkerConnectionInterruptedError(
      opened ? "no hello within deadline" : "connect failed: opening handshake timed out",
    ),
  );
  socket.terminate();
}, options.attemptTimeoutMs);
```

两条错误文案刻意区分"连都没连上"与"连上了但没等到 hello"——前者怀疑网络与端点，后者怀疑 Gateway 侧的准入逻辑。`socket.terminate()` 而不是 `close()`：已经超时的连接不值得走优雅关闭流程。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| worker 就是 node | worker 是 Gateway 派生的执行进程（有 containment root、随会话生灭）；node 是设备侧常驻执行体 |
| launch descriptor 可以向下兼容 | `LAUNCH_VERSION = 4`，版本不匹配即拒启；约束缺失等于在更宽松环境里跑 |
| 协议版本可以协商降级 | `minProtocol` 与 `maxProtocol` 都是 `PROTOCOL_VERSION`，不做降级 |
| feature 用"包含"判断即可 | 必须是**集合相等**（长度相等 + 双向包含），否则两侧对能力理解错位 |
| 握手失败都可以重试 | 只有 `gateway-shutdown` / `gateway-unavailable`，且需 `retryable === true`；TLS pin 失败不重试同地址 |
| 帧 id 不匹配可以忽略这一帧 | 直接 `closeInvalidWorkerFrame` 关连接 |
| `permissionMode` 可以单独给 | 类型要求与 `workerContainmentRoot` 成对出现，否则视为无权限上下文 |
| 上下文上限是 token 数 | `WORKER_INFERENCE_MAX_CONTEXT_MESSAGES = 1024` 是**条数**；token 由 ContextEngine 压缩处理 |
| 缺少 exec-approval 只是少个功能 | 它是 `supportsCurrentWorkerLaunch` 的四项之一，缺了不允许按当前模式启动 |

## 读这一册要记住的三件事
1. **descriptor 是合同，不是配置**：v4 三段（admission / assignment / endpoint），版本不匹配拒启，`permissionMode` 与 `containmentRoot` 成对出现——权力的形状由这份合同固定。
2. **握手是全等校验**：五个标识 + feature 集合双向相等，id 不匹配即关连接；可重试的只有两种外部状态原因，endpoint 类错误不重试同地址。
3. **feature 是逐条能力开关**：四项必需（执行上下文 v2、执行权限、Gateway 工具、exec 审批）构成启动门槛，其余按记录 / 推理 / 生命周期 / 外部绑定四组协商。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Gateway protocol schema](https://github.com/openclaw/openclaw/tree/v2026.12.20/packages/gateway-protocol/src/schema)
- [Workers and sandboxes](https://docs.openclaw.ai/agents/workers)

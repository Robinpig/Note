> 版本基线：v2026.12.20（commit `23b5b23`）。本页所有事实取自本地源码 `E:/Projects/openclaw-2026.12.20`，路径均相对仓库根。凡标注「未复核」的旧数字，都是本页**主动删掉**的断言，理由见文末「相对旧页的修正」。

## Introduction

Gateway 是 OpenClaw 里唯一被信任的进程，也是唯一常驻监听端口的进程。它要同时干四件互相拉扯的事：给几十个渠道插件当接入点、给五个原生客户端当控制面、给 worker 与 node-host 当调度台、给外部系统当 OpenAI 兼容 API。所以读 Gateway 源码不要从上往下读文件树，而要顺着**一条请求怎么被认领、一个进程怎么被拉起来**这两条线走。

先拆三处最容易踩的命名陷阱：

- **启动入口不在 `boot.ts`。** 真正的入口是 `src/gateway/server-start.ts` 的 `startGatewayServerCore(port = 18789)`。`boot.ts` 是另一个东西：workspace 里的 `BOOT.md` 自检 runner——读 `BOOT.md`、跑一次 agent、无事可做就回一个静默 token，`MAX_BOOT_FILE_BYTES = 16MB`，会话键形如 `agent:<id>:boot:<sessionId>`。它是一次性冷启动自检，不是服务启动器。
- **`18789` 不是唯一端口。** MCP App 的沙箱监听在主端口 + 1 上：`resolveMcpAppSandboxPort = resolveSandboxHostPort`，`resolveMcpAppSandboxPort(18789)` 就是 `18790`，且允许显式覆盖（测试里用 `29000` 覆盖）。Tailscale 是额外 ingress，不是另一套固定端口。
- **「单端口」指的是「一个进程一个监听」。** 路由是**同一端口上按序认领**，不是一条路由。真正做路由决策的是 `gateway-http-route-contracts.ts` 里的路径常量 + `server-http` 的请求处理链。

## The Shape in Numbers

| 事实 | 数值 | 出处 |
| :--- | :--- | :--- |
| core 方法规格条目 | **576** 条（以 `["name"` 开头的规格行实测） | `src/gateway/methods/core-descriptors.ts`（43,309 B）+ `core-descriptors.appended.ts`（3,342 B） |
| `server-methods/` 文件数 | 1,422 个，其中**非测试 718** 个 | `src/gateway/server-methods/` |
| `src/gateway/` 非测试文件 | **3,179** 个（含测试 6,142） | `src/gateway/` |
| `methods/` 目录 | 仅 12 个文件 | `src/gateway/methods/` |
| 子目录规模 | worker-environments 839 · server-methods 1,422 · openclaw-id 161 · server 155 · talk 118 · agent-turn 68 · desktop 46 · terminal 22 · methods 12 · health 12 · portals 8 | `src/gateway/*/` |
| 控制面写节流 | 30 次 / 60 秒，桶上限 10,000，陈旧 5 分钟后可回收 | `control-plane-rate-limit.ts` |
| 聊天文本投影上限 | 8,000 字符 | `DEFAULT_CHAT_HISTORY_TEXT_MAX_CHARS` |

这组数字说明两件事。第一，**规格表与实现是分开的**：`methods/` 只有 12 个文件却声明了 576 条方法，是因为规格是「数据」，实现按家族散落到 `server-methods/` 的 718 个非测试文件里。第二，`server-methods/` 占了 `src/gateway/` 的四成文件量——它不是"少量 handler"，而是**整个 RPC 面的实现本体**。

## Architecture Map

<div style="text-align: center;">

![](./img/openclaw-gateway.svg)

</div>

<p style="text-align: center;">图 1. Gateway 的一端口三视图：路由栈、启动三阶段、请求围栏。</p>

这张图把后面五节压成一屏：左边是**同一个端口上六段按序认领**的路由栈，右上是**先控制面后运行时**的三阶段启动，右下是每个请求在进入 handler 之前必经的五道围栏，底部是规模账本。读的时候注意三处箭头缺失：路由栈的段与段之间没有反馈边（认领即终结，不会回退到下一段重试），启动的 A 阶段拿不到插件能力，围栏里任何一道失败都不会降级为放行。

## The Route Stack: Who Claims the Request First

`gateway-http-route-contracts.ts` 只做一件事：把「哪条路径归谁」写成常量，避免各模块拼字符串。探针与命名空间是硬编码的：

- 探针三对：`/health`、`/healthz`（live）；`/ready`、`/readyz`（ready）；`/startup`、`/startupz`（startup）。三态分开是有意义的——`startup` 表示进程刚起来还在装插件，`ready` 才表示可以接业务。
- 命名空间 `/__openclaw__/*`：`mcp-app`（含 `/mcp-app/view`）、`worker`、`worker-bundle`、`worker-transfer`、`worker-bootstrap`。这五条是**内部协议面**，给 MCP App 沙箱、远端 worker 拉 bundle、传文件、拿 bootstrap 用，不走普通业务路由。

请求认领的顺序大致是：探针 → worker 命名空间 → 设备配对短码与 OAuth 回调 → hooks → OpenAI 兼容面 → 资源与插件路由（board、canvas、plugin routes、media、Control UI 静态资源）→ Control UI 兜底。**顺序即优先级**：越靠前越"不该被插件覆盖"，越靠后越允许插件插队。这条纪律解释了为什么插件永远拿不到 `/health`——它在第①段就被认领完了。

## Startup: Kernel Without Runtime, Transport Before Plugins

启动链的五步，边界是 **control-plane 先立、runtime-plane 后到**：

1. `installGatewayDatabaseEngine`：先定存储引擎，依据是 `startupConfigSnapshotRead.databaseEngineSelection`。注意这个选择来自**配置快照读取阶段**，不是运行时探测——引擎在进程早期就锁死。
2. `createGatewayKernel(port, opts, { deferEarlyRuntime: true, deferRequestRuntime: true, waitForPostReadyWork })`：建内核，做 discovery、manifest、配置快照，**但不加载任何插件运行时**。两个 `defer*` 是显式延迟开关，`waitForPostReadyWork` 是一个 barrier 承诺（由 `createDeferredCore()` 造），让后续阶段能等它。
3. `createGatewayHttpTransport`：`transportBridge.attach` 挂上 HTTP/WS，必要时先 `prepareManagedTailscaleIngress`。这一阶段开始**对外可连**，但能力面还是空的。
4. `finishGatewayStartup`：listen 成功后依次加载插件、启动渠道、拉起 worker environment runtime、起 sidecar。
5. `schedulePostReadyWorkRelease`：放开那个 barrier，profile 相关的后置工作开始跑。

关闭是镜像结构：`gatewayKernel.close()` → `prepareClose` → `runGatewayCloseSteps`，其中包含 `runStopHooks`（`gateway_stop` 钩子）与 `terminalSessions.disposeAll()`。**先收会话再退进程**，否则终端会话会留下孤儿 pty。

「已在线但能力为空」在这个设计里是正常态，不是故障：`/startupz` 探针就是为了把这个窗口和真正可用的 `readyz` 区分开。

## The Method Surface: 576 Descriptors and a Registry

RPC 面由**规格（spec）**驱动，不是由 handler 反向注册。核心规格在 `methods/core-descriptors.ts` 与 `core-descriptors.appended.ts`，每条都是一行元组，头元素是方法名；追加文件的存在说明这张表已经大到需要分片维护。

配套的 `core-method-policy.ts` 提供三件东西：

- `listCoreAdvertisedGatewayMethodNames()`：按 `advertise !== false` 过滤。所以**规格表上的方法不一定对外宣告**——有相当一部分是内部或实验性的。
- `STARTUP_UNAVAILABLE_GATEWAY_METHODS`：把 `startup === true` 的方法挑出来，在 ready 之前一律不可用。
- `resolveCoreOperatorGatewayMethodScope()`：为 operator 计算方法可见域。

方法选项里两个常量值得记：`CONTROL_PLANE_WRITE = { controlPlaneWrite: true }` 和 `SIDECAR_CONTROL_PLANE_WRITE = { startup: true, controlPlaneWrite: true }`。**「是不是控制面写」是规格上的声明，不是 handler 里的 if**——这一条决定了第⑤道围栏（节流）对谁生效。

注册表的规则可以概括成四条：插件方法名先规范化作用域；同名重复注册直接抛错（不做静默覆盖）；择优顺序是插件优先于 core；没有规格就直接抛错（`missing spec`），不允许"有 handler 没声明"的野生方法。

家族是懒加载单位。`server-methods/` 按家族分文件，一个家族的 handler 只在该家族第一个方法被调用时装载；这也是为什么 718 个非测试文件没有把启动拖垮。

## The Fence Before the Handler

一次 WS 请求在碰任何业务代码之前要过五道围栏（图 1 右下）：

1. **帧校验**：协议帧由 `packages/gateway-protocol` 定义，非法帧在这一层就被拒。
2. **注册表择优**：按插件优先于 core 的规则选出唯一实现。
3. **预派发授权**：会话投影是否就绪、plugin registry scope、profile 门、startup 门（不可用则回可重试错误）、session-sharing、node pairing 复校。
4. **方法授权**：`server-methods/method-authorization.ts` 的 `authorizeGatewayMethod()`——角色只有 `operator` 与 `node` 两种；写权限蕴含读权限；**未分类方法默认拒绝**（default-deny）。
5. **控制面写节流**：仅对带 `controlPlaneWrite` 的方法生效，`consumeControlPlaneWriteBudget()` 按 `方法|deviceId|clientIp` 分桶（device 与 ip 都缺失时退化成 `conn=<connId>`），固定窗口 30 次 / 60 秒，拒绝时回 `retryAfterMs`。

第④道里「未分类默认拒绝」和第⑤道里「节流按方法分桶」是一对互补设计：前者防越权，后者防单个方法被刷爆——按方法分桶意味着某个高频方法被打满不会连累其它方法。

## Long Connections and Policy Invalidation

长连接最容易被忽略的一点：**授权不是连接时判一次就永久有效**。`server/ws-origin-policy.ts` 会周期性复核每个客户端的授权策略，一旦发现下面任一情况，就用 `code: 4001`、`message: "gateway policy changed"` 让这个客户端失效：

- operator 角色被收窄（`roleAuthorityRevoked`）：当前角色不再允许客户端已申请的 scopes，或 `accessPolicyPlugin` 与授权时的要求不一致；
- 角色被放宽（`roleAccessWidened`）：客户端当初被裁剪掉的 scopes 现在被角色放开了——**放宽也要踢**，否则客户端会带着旧的能力视图继续跑，看到比它以为更多的数据；
- 配置里的授权策略本身变了（`isGatewayAuthPolicyCurrent` 为假）；
- profile activity 的 viewer 变了（`profile-activity-policy-changed`）。

注意 `revokeSource` 在「放宽」和「viewer 变化」两种情况下是 `false`：只失效连接，不吊销凭证。这个区分很重要——策略变了不等于凭证有问题。

## The OpenAI-Compatible Face

Gateway 能在同一端口上冒充 OpenAI：`/v1/models`、`/v1/chat/completions`、`/v1/responses`、`/v1/embeddings`。开关是 `gateway.http.endpoints.chatCompletions.enabled`，**默认关闭**（测试 helper 里 `openAiChatCompletionsEnabled ?? false` 就是默认值的证据），要显式打开。

设计要点三条：

- **模型名到 agent 的映射在服务端做**，客户端只给模型名；映射不到就报错，不会回落到默认 agent。
- 会话键使用保留命名空间，外部请求**不能**借 API 写进某个真实用户的会话命名空间。
- 鉴权用 Bearer 承载 operator scopes：外部调用者和 Control UI 走同一套授权，不另开一套。

这条面是「让别人把 OpenClaw 当模型用」的入口，也是风险最高的入口——它把内部 agent 能力包成了标准 HTTP 接口，所以默认关。

## The Chat Display Projection

聊天历史不是把库里的消息原样吐出去，而是先投影。投影链在 `chat-display-projection.core.ts` 与 `chat-display-projection.history.ts` 里，函数名本身就是流程：`projectChatHistoryRecovery`（恢复态标记）→ `projectForwardedMessages`（转发消息归位）→ `mergeTtsSupplementMessages`（TTS 补充消息合流）→ `projectCurrentUserProfileAvatars`（头像按当前 profile 覆盖）。

两个常数决定了"投影"和"照抄"的差别：单条文本默认截到 **8,000 字符**（`DEFAULT_CHAT_HISTORY_TEXT_MAX_CHARS`），实时投影器另有更大的活跃窗口。为什么要投影：历史读要快、要小、要跟当前 profile 一致，而原始消息要全、要可追溯——**两者是同一条数据流的两个视图，不是两份存储**。

## What This Page Does Not Cover

- 进程怎么被拉起、怎么热重载、`gateway_stop` 钩子的完整语义 → [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- 引擎选择之后，两个引擎怎么写同一份契约 → [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- 入站消息的九档路由 → [Routing](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Routing.md)
- 授权链全貌（pairing、secrets、identity 都在那一页收口） → [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## Relative to the Old Page: What Changed

旧 `Gateway.md` 写于 2026 年中，本轮按 v2026.12.20 逐条回核，删掉了四类断言：

| 旧断言 | 本轮结论 |
| :--- | :--- |
| core 规格表「约 465 行」 | 实测 576 条规格行（两份 descriptor 合计） |
| `server-methods/`「392 个非测试文件、约 101.5k 行」 | 非测试 **718** 个文件；总文件 1,422 |
| 「`MAX_STARTS_PER_TURN = 64`」 | **全库 grep 找不到该常量**，已删除 |
| 「preauth 预算 32/IP」 | `src/gateway` 下找不到对应限额常量（只有 `preauthHandshakeTimeoutMs` 这类选项名），已删除 |

保留并复核通过的部分：18789 主端口、18790 沙箱端口（基+1）、探针三态、`/__openclaw__/*` 五个命名空间、控制面写 30 次/60 秒。

## Links

- [OpenClaw 枢纽页](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Pi 枢纽页](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)（同样是「单进程多面」的对照样本）
- [CcHaha 枢纽页](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)

## References

1. `src/gateway/server-start.ts` — `startGatewayServerCore(port = 18789)` 与五步启动链
2. `src/gateway/boot.ts` — `BOOT.md` runner，`MAX_BOOT_FILE_BYTES = 16MB`
3. `src/gateway/gateway-http-route-contracts.ts` — 探针与 `/__openclaw__/*` 路径常量
4. `src/gateway/control-plane-rate-limit.ts` — 30 次/60 秒，键 `方法|设备|IP`
5. `src/gateway/methods/core-descriptors.ts`、`core-descriptors.appended.ts` — 576 条规格
6. `src/gateway/methods/core-method-policy.ts` — `advertise`、`STARTUP_UNAVAILABLE_GATEWAY_METHODS`、`resolveCoreOperatorGatewayMethodScope`
7. `src/gateway/server-methods/method-authorization.ts` — `authorizeGatewayMethod()`
8. `src/gateway/server/ws-origin-policy.ts` — 长连接的策略失效与 `code: 4001`
9. `src/gateway/chat-display-projection.core.ts`、`chat-display-projection.history.ts` — 投影链
10. `src/agents/mcp-app-sandbox.ts` — `resolveMcpAppSandboxPort = resolveSandboxHostPort`
11. 官方文档：`https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/gateway`（162 篇）

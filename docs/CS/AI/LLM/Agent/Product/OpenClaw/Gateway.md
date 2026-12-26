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

RPC 面由**规格（spec）**驱动，不是由 handler 反向注册。核心规格在 `methods/core-descriptors.ts` 与 `core-descriptors.appended.ts`，每条都是一行元组，头元素是方法名；每条形如 `[name, family, scope, since, policy]`：`family` 决定懒加载分组，`policy` 是可选的策略对象（`advertise`、`startup`、`controlPlaneWrite`、`shareKey`、`sessionAccess`、`lifetime`）。追加文件的存在说明这张表已经大到需要分片维护。

### How Specs Meet Implementations

两条链在 `createCoreGatewayMethodDescriptors()` 里汇合。这段代码不到二十行，却是整个 RPC 面的结构约束：

```ts
// src/gateway/methods/core-method-policy.ts
for (const spec of CORE_GATEWAY_METHOD_SPEC_LIST) {
  const handler = handlers[spec.name];
  if (!handler) {
    continue; // 有规格、没实现：静默跳过
  }
  descriptors.push({
    name: spec.name,
    handler,
    owner: { kind: "core", area: "gateway" },
    scope: spec.scope,
    // 余下字段按 spec 展开：shareKey / profileAccess / since /
    // advertise / startup / lifetime / controlPlaneWrite
  });
}
for (const name of Object.keys(handlers)) {
  if (!CORE_GATEWAY_METHOD_SPEC_BY_NAME.has(name)) {
    throw new Error(`gateway method handler is missing a descriptor: ${name}`);
  }
}
```

两个方向的处理**刻意不对称**，这一点最容易读漏：规格多、实现少是允许的（`continue`），实现多、规格少是致命错误（抛错）。所以 `576` 是「声明面」的宽度，不等于「可调用面」的宽度——某个方法这一版还没接 handler，它只是不出现在 `listMethods()` 里，不会让进程起不来；反方向则被堵死。

这就是「不允许野生方法」的落地方式：不靠 code review，靠启动期抛错。同理，`createGatewayMethodRegistry()` 遇到同名二次注册也是抛 `gateway method already registered`，而不是后覆盖前。

### Six Invariants: Where normalizeDescriptor Throws

每条 descriptor 进注册表前先过 `normalizeDescriptor()`，六种情况直接抛：

| 不变式 | 违反时的错误 | 为什么要有 |
| :--- | :--- | :--- |
| `name` 去空白后不能为空 | `descriptor name must not be empty` | 空名方法无法被调用，也无法被授权 |
| 同名不能二次注册 | `gateway method already registered` | 拒绝静默覆盖，插件升级不会偷偷顶掉 core |
| 必须有 scope | `missing a scope: <name>` | 没有 scope 就没法做权限判定 |
| `sessionAccess` 必须配 `operator.write` + 有身份 profile | `session-scoped gateway methods require operator.write and an authenticated profile` | 会话级写方法不能给匿名调用者 |
| `shareKey` 只能出现在有界的只读方法上 | `gateway response sharing requires a bounded read-only method` | 读缓存不能挂到写方法或观察流上 |
| `profileAccess` 缺省要能推导出来 | 推导规则见下 | 少写一个字段不该变成「默认放行」 |

`profileAccess` 的缺省推导是：带 `sessionAccess` 或 owner 非 `core` 的，一律 `required`；core 且与会话无关的，`independent`。插件方法还有一层兜底——`normalizePluginGatewayMethodScope` 规范化后仍拿不到 scope 时，落到 `operator.admin`。**缺省从严**是这一层的统一取向。

配套的 `core-method-policy.ts` 提供三件东西：

- `listCoreAdvertisedGatewayMethodNames()`：按 `advertise !== false` 过滤。所以**规格表上的方法不一定对外宣告**——有相当一部分是内部或实验性的。
- `STARTUP_UNAVAILABLE_GATEWAY_METHODS`：把 `startup === true` 的方法挑出来，在 ready 之前一律不可用。
- `resolveCoreOperatorGatewayMethodScope()`：为 operator 计算方法可见域。

还有第四件事不在这个文件的名字里，但同样发生在注册期：`isGatewayMethodAvailable(name, services)`。它按 **family** 和**服务是否装配**做裁剪——`family === "sessions-dispatch"` 的方法要求 `workerPlacementDispatchService` 存在；`environments.*` 的六个、`desktop.launch`、`worker.desktop.observe`、`worker.desktop.launch` 这九个方法要求 `workerEnvironmentService` 存在。服务没装配，这些方法在注册期就被剔除，`getDescriptor()` 直接返回 `undefined`——于是授权期的 startup 门会把它们判成「不可用」而不是「无权限」。**「能力缺失」和「权限不足」在这里是两回事**，前者回 `UNAVAILABLE` 可重试，后者回 `missing scope`。

方法选项里两个常量值得记：`CONTROL_PLANE_WRITE = { controlPlaneWrite: true }` 和 `SIDECAR_CONTROL_PLANE_WRITE = { startup: true, controlPlaneWrite: true }`。**「是不是控制面写」是规格上的声明，不是 handler 里的 if**——这一条决定了第⑤道围栏（节流）对谁生效。

声明了 `shareKey` 的只读方法会多出一条读缓存路径。`getReadSharing(name)` 返回三元组，其中 `shareMaxAgeMs` 的缺省值是 **1,000 毫秒**（`descriptor?.shareMaxAgeMs ?? 1_000`）。这个数字说明读共享的定位：它挡的是同一批客户端在**一秒内**对同一份投影的重复拉取，不是替代数据库缓存。

### Assembling the Registry: core First, Plugins Mid, aux Last

真正的组装点在 `server-core-runtime.ts` 的 `buildAttachedGatewayMethodRegistry()`，三段拼接，顺序就是优先级声明：

```ts
// src/gateway/server-core-runtime.ts（节选）
const coreDescriptors = createCoreGatewayMethodDescriptors(coreDescriptorHandlers);
if (!runtime.baseMethods.includes("update.run")) {
  const updateDescriptor = coreDescriptors.find((d) => d.name === "update.run");
  if (updateDescriptor) {
    updateDescriptor.advertise = false; // 能力不足时收缩宣告面
  }
}
return createGatewayMethodRegistry(
  [
    ...coreDescriptors,
    ...nextPluginRegistry.gatewayMethodDescriptors,
    ...createGatewayMethodDescriptorsFromHandlers({
      handlers: auxHandlers,
      owner: { kind: "aux", area: "gateway-extra" },
      defaultScope: ADMIN_SCOPE,
    }),
  ],
  nextPluginRegistry,
  methodServices,
);
```

读这段能纠正三个常见误解：

- **插件不能顶替同名的 core 方法。** 三段是一个数组，重名会在注册期抛错；「插件优先」是查找顺序，不是覆盖许可。
- **能覆盖 core 实现的是宿主额外 handler。** 组装前先做一次分流：`extraHandlers` 里命中已分类 core 方法名的，直接写进 `coreDescriptorHandlers[method]`——实现被替换，spec 仍用 core 那条。没命中的才进 aux 段。
- **aux 段的默认 scope 是 `operator.admin`。** 也就是说「顺手加个 handler」等于给它最高权限，除非它落在 core 的 spec 上。

`update.run` 那三行还说明另一件事：**宣告面可以随运行时能力收缩**。`advertise = false` 之后方法仍可被调用，只是不出现在 `listAdvertisedMethods()` 里——这比删方法安全，客户端不会因为方法消失而崩，只是拿不到推荐列表里的那一条。

家族是懒加载单位。`server-methods/` 按家族分文件，一个家族的 handler 只在该家族第一个方法被调用时装载；这也是为什么 718 个非测试文件没有把启动拖垮。

## The Fence Before the Handler

一次 WS 请求在碰任何业务代码之前要过五道围栏（图 1 右下）。这五道围栏的**失败语义并不相同**：前两道是协议与结构层的拒绝，后三道各有一套错误码与退避语义（图 2）。

<div style="text-align: center;">

![](./img/openclaw-gateway-admission.svg)

</div>

<p style="text-align: center;">图 2. 准入三道筛子：注册期的结构校验、授权期的早退阶梯、节流期的固定窗口。</p>

1. **帧校验**：协议帧由 `packages/gateway-protocol` 定义，非法帧在这一层就被拒。
2. **注册表择优**：按注册期建好的表选出唯一实现。
3. **预派发授权**：会话投影是否就绪、plugin registry scope、profile 门、startup 门（不可用则回可重试错误）、session-sharing、node pairing 复校。
4. **方法授权**：`server-methods/method-authorization.ts` 的 `authorizeGatewayMethod()`。
5. **控制面写节流**：仅对带 `controlPlaneWrite` 的方法生效。

### Check 4: A Twelve-Step Early-Exit Ladder, Not One Role Test

`authorizeGatewayMethod()` 是两百多行 if-return，但结构极清楚：**从上往下、命中即返**。顺序本身就是优先级，改动顺序等于改动语义：

```ts
// src/gateway/server-methods/method-authorization.ts（节选，顺序即语义）
if (client?.internal?.publicationTransport || client?.connect.scopes?.some(isPublicationTransportScope)) {
  /* 11 条约束全对才放行，否则 FORBIDDEN: publication transport method denied */
}
if (!client?.connect || method === "health") return { error: null };
const role = parseGatewayRole(client.connect.role ?? "operator");
if (!role) return { error: errorShape(ErrorCodes.INVALID_REQUEST, `unauthorized role: ${roleRaw}`) };
if (!isRoleAuthorizedForMethod(role, method)) return { error: /* INVALID_REQUEST */ };
if (role === "node") return { error: null };                       // node 不走 operator scope
if (client.invalidated) return { error: /* FORBIDDEN: lost access */ };
if (context.unavailableGatewayMethods?.size && !methodRegistry.getHandler(method)) {
  return { error: gatewayStartupUnavailableError(method) };        // UNAVAILABLE + retryable
}
if (scopes.includes(ADMIN_SCOPE)) return { error: null };          // 注意：admin 在 startup 门之后
```

几处顺序上的设计意图：

- **`node` 角色在 scope 判定之前就返回。** node 连接有另一套基于 pairing 与设备身份的授权，不能用 operator scope 去衡量；把它放在前面，是为了让 node 路径完全不进 operator 分支。
- **`admin` 的全通判断排在 startup 门之后。** 于是启动窗口里连 admin 也会收到 `UNAVAILABLE`——这比「admin 绕过一切」更安全，因为此时 handler 真的还没装载。
- **「未分类方法默认拒绝」的落点在 `method-scopes.ts`**：`const requiredScope = resolveScopedMethod(method) ?? ADMIN_SCOPE`。未分类的方法要求 `operator.admin`，等效 default-deny；而注册期又已经禁止「有 handler 没 spec」，两道防线互为兜底。
- **会话级降级是白名单，不是通配。** `authorizeOperatorScopesForRequiredScope()` 只承认四种降级：`operator.read` ← `operator.sessions.read`；`operator.write`、`operator.talk`、`question.*` 的 `operator.questions`，以及 `worktrees.restore` 的 `operator.admin` ← `operator.sessions.write`。别的方法拿到会话级 scope 也不算通过。

startup 门的错误形状是固定的：`UNAVAILABLE`、`retryable: true`、`retryAfterMs` 默认 **500ms**，并按 `[100, 2000]` 夹取；`details.reason` 恒为 `startup-sidecars`。同在 `packages/gateway-protocol/src/startup-unavailable.ts` 里的还有两条常被忽略的约定：启动期挂起连接的准入等待是 **300,000ms（5 分钟）**，而启动期关闭 WS 用的是 `1013` + `"gateway starting"`——客户端应当据此重连，而不是当成断线故障。

### Check 5: Fixed Windows, Keyed per Method

节流只覆盖声明了 `controlPlaneWrite` 的方法。实现是一个进程内的 `Map`，键和窗口都在下面这段里：

```ts
// src/gateway/control-plane-rate-limit.ts（节选）
const key = `${params.method}|${resolveControlPlaneRateLimitKey(params.client)}`;
// resolveControlPlaneRateLimitKey: `${deviceId}|${clientIp}`，
// deviceId 缺省 "unknown-device"，clientIp 缺省 "unknown-ip"，
// 两者都缺且存在 connId 时退化为 `${deviceId}|${clientIp}|conn=${connId}`
if (!bucket || nowMs - bucket.windowStartMs >= CONTROL_PLANE_RATE_LIMIT_WINDOW_MS) {
  // 新窗口：先看容量，满了把 Map 裁到 9,999 再插
  bucket = { count: 0, windowStartMs: nowMs };
}
if (bucket.count >= CONTROL_PLANE_RATE_LIMIT_MAX_REQUESTS) {
  return { allowed: false, retryAfterMs: Math.max(0, bucket.windowStartMs + 60_000 - nowMs), key };
}
```

三个数字：**30 次 / 60 秒**、桶上限 **10,000** 条、陈旧判定 **5 分钟**（`pruneStaleControlPlaneBuckets()` 按 `now - windowStartMs > 5min` 回收）。

两个必须说清的取舍：

- **这是固定窗口，不是滑动窗口。** `windowStartMs` 只在溢出时重置，不随请求滑动。所以理论上跨窗口边界可以打出接近两倍预算的突发——对「控制面写」这个量级够用，但它不是精确限流器。
- **回收是 best-effort。** `pruneStaleControlPlaneBuckets()` 不会被定时器自动调用，属于「有人想起来才扫」的清理；正常路径靠 Map 满了裁剪兜住内存。

第④道的「未分类默认拒绝」和第⑤道的「按方法分桶」是一对互补设计：前者防越权，后者防单个方法被刷爆——按方法分桶意味着某个高频方法被打满不会连累其它方法。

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

### Five Headers Decide Where a Request Lands

`/v1/chat/completions` 的路由不是靠 URL 参数，而是靠一组 `x-openclaw-*` 头（`http-utils.ts`）：

| 头部 | 作用 | 缺省与错误 |
| :--- | :--- | :--- |
| `x-openclaw-agent-id` / `x-openclaw-agent` | 直接指定 agent | 非法 id → `UnknownGatewayAgentError` |
| `x-openclaw-session-key` | 指定会话键 | 命中保留前缀 → `GatewaySessionKeyOverrideError` |
| `x-openclaw-message-channel` | 标记消息渠道 | 缺省 `webchat` |
| `x-openclaw-model` | 覆盖本次使用的模型 | 不在该 agent 可见目录内 → 400 |

三处细节值得记：

- **`model` 字段本身不收真实模型名。** 它只接受 `openclaw` 或 `openclaw/<agentId>`，别的值直接 400：`Invalid \`model\`. Use \`openclaw\` or \`openclaw/<agentId>\`.`真正换模型要走 `x-openclaw-model`，且会先过 `createModelVisibilityPolicy()` 的白名单——`Model '<provider>/<model>' is not allowed for agent '<agentId>'.`
- **保留会话键有四类。** `subagent:`、`cron:`、`acp:` 三个前缀，加上 harness 会话键（未建或受保护的），一律拒绝外部指定。这条挡的正是「借 API 写进别人会话」。
- **不给会话键时是「新建」而不是「复用」。** 有 `user` 字段则拼 `<prefix>-user:<user>`，没有则拼 `<prefix>:<uuid>`，最后再交给 `buildAgentMainSessionKey()` 定型。也就是说同一个 `user` 天然共享一条会话，不传 `user` 每次都是新会话。

### Request Body: Whitelisted Fields, Five Range Checks

请求体走 zod 白名单，未列字段不会进下游。范围校验集中在 `openai-compat-errors.ts`，超出即 400：

- `temperature` ∈ [0, 2]；`top_p` ∈ [0, 1]；`frequency_penalty`、`presence_penalty` ∈ [-2, 2]；
- `seed` 必须是整数；
- `stop` 最多 **4** 条，且每条非空；
- `response_format.type` 只认 `text` / `json_object` / `json_schema`；
- `tools` 只支持 `type: "function"`，`tool.function.name` 必填。

体积与图像有硬上限（`openai-compatible-input-limits.ts`）：请求体 **20 MiB**、图像分片最多 **8** 个、图像总量 **20 MiB**；chat completions 面 `images.allowUrl` 缺省为 **false**（responses 面才是 true），要收远程图必须显式开白名单。

### Error Mapping: Internal Reasons Folded Into OpenAI error.type

内部 `FailoverReason` 到 HTTP 的映射是一张显式表（`resolveOpenAiCompatError()`），不是笼统 500：

| 内部情况 | 状态码 | `error.type` |
| :--- | :--- | :--- |
| 会话已归档 | 409 | `invalid_request_error` |
| 工具授权失败（`ToolAuthorizationError`） | 403 | `permission_error` |
| 数据库仍在启动 | 503 | `service_unavailable`，`code: agent_database_starting` |
| 会话工作起点被并发改动 | 409 | `invalid_request_error`，带冲突 code |
| 上游超时 | 504 | `api_error` |
| 上游报错 / 路由不可用 | 502 / 503 | `api_error` |
| 计费问题 | 由 `resolveFailoverStatus()` 给出 | `insufficient_quota` |
| 上下文溢出 / 模型不存在 | 由 `resolveFailoverStatus()` 给出 | `invalid_request_error` |

这张表的意义在于：**调用方按 OpenAI SDK 的错误处理写一遍就够了**，不需要知道 OpenClaw 内部有 failover 这回事。

### Auth: The Bearer Token Is operator scopes

这一面不另建身份体系——Bearer 解出来的就是 operator scopes。随后 `authorizeOpenAiCompatibleHttpSession()` 会造一个合成 client，其 scopes 极简：`senderIsOwner ? [ADMIN_SCOPE] : []`。于是两件事自动成立：

- 非 owner 且会话是 incognito 的，直接回 `missing scope: operator.admin`，不会因为「有个 Bearer」就穿透隐私会话；
- 解析出的存储目标 agent 与请求 agent 不一致时回 `Select a session for the requested agent.`，避免把一条历史消息改派到别的 agent 名下。

这条面是「让别人把 OpenClaw 当模型用」的入口，也是风险最高的入口——它把内部 agent 能力包成了标准 HTTP 接口，所以默认关。

## The Chat Display Projection

聊天历史不是把库里的消息原样吐出去，而是先投影。投影链在 `chat-display-projection.core.ts` 与 `chat-display-projection.history.ts` 里，函数名本身就是流程：`projectChatHistoryRecovery`（恢复态标记）→ `projectForwardedMessages`（转发消息归位）→ `mergeTtsSupplementMessages`（TTS 补充消息合流）→ `projectCurrentUserProfileAvatars`（头像按当前 profile 覆盖）。

两个常数决定了"投影"和"照抄"的差别：单条文本默认截到 **8,000 字符**（`DEFAULT_CHAT_HISTORY_TEXT_MAX_CHARS`），实时投影器另有更大的活跃窗口。为什么要投影：历史读要快、要小、要跟当前 profile 一致，而原始消息要全、要可追溯——**两者是同一条数据流的两个视图，不是两份存储**。

## What This Page Does Not Cover

- 进程怎么被拉起、怎么热重载、`gateway_stop` 钩子的完整语义 → [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- 引擎选择之后，两个引擎怎么写同一份契约 → [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- 入站消息的九档路由 → [Routing](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Routing.md)
- 授权链全貌（pairing、secrets、identity 都在那一页收口） → [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## Corrections

旧 `Gateway.md` 写于 2026 年中。2026-12-25 这一轮按 v2026.12.20 逐条回核，删掉了四类断言：

| 旧断言 | 本轮结论 |
| :--- | :--- |
| core 规格表「约 465 行」 | 实测 576 条规格行（两份 descriptor 合计） |
| `server-methods/`「392 个非测试文件、约 101.5k 行」 | 非测试 **718** 个文件；总文件 1,422 |
| 「`MAX_STARTS_PER_TURN = 64`」 | **全库 grep 找不到该常量**，已删除 |
| 「preauth 预算 32/IP」 | `src/gateway` 下找不到对应限额常量（只有 `preauthHandshakeTimeoutMs` 这类选项名），已删除 |

同一轮新增的三处修正与两处补强：

| 项 | 处理 |
| :--- | :--- |
| 旧文「插件优先于 core」被读成覆盖规则 | 改为：三段拼接 `[core, plugin, aux]`，重名在注册期抛错；能替换 core 实现的是**宿主额外 handler**，不是插件 |
| 旧文「未分类方法默认拒绝」缺落点 | 补上 `resolveScopedMethod(method) ?? ADMIN_SCOPE`，说明它等效 default-deny |
| 旧文只写了「30 次/60 秒」 | 补上固定窗口语义、键的退化规则、10,000 桶上限与 5 分钟陈旧回收 |
| 新增第④道细节 | 十二级早退顺序、`node` 早返、admin 在 startup 门之后、startup 错误 `500ms` / 夹取 `[100,2000]` / 关闭码 `1013` |
| 新增 OpenAI 面细节 | 五个 `x-openclaw-*` 头、请求体五条范围校验、20 MiB / 8 片 / 20 MiB 上限、错误映射表 |

保留并复核通过的部分：18789 主端口、18790 沙箱端口（基+1）、探针三态、`/__openclaw__/*` 五个命名空间、控制面写 30 次/60 秒。

## 读这一册要记住的三件事

1. **规格是数据，实现是下游。** 注册期做一次交叉校验：有 spec 没 handler 允许，有 handler 没 spec 抛错；所以「声明 576 个方法」不等于「可调用 576 个方法」。
2. **授权是一条早退阶梯。** 顺序即语义：`node` 在 scope 前返回、`admin` 在 startup 门之后、未分类落到 `operator.admin`；改顺序就是改权限模型。
3. **三关的失败语义不同。** 注册期崩溃、授权期 4xx（`INVALID_REQUEST` / `FORBIDDEN` / `missing scope` / `UNAVAILABLE`）、节流期带 `retryAfterMs` 的拒绝——排查时先看错误码落在哪一关。

## Links

- [OpenClaw 枢纽页](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Pi 枢纽页](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)（同样是「单进程多面」的对照样本）
- [CcHaha 枢纽页](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/gateway/server-start.ts` | `startGatewayServerCore(port = 18789)` 与五步启动链 |
| `src/gateway/boot.ts` | `BOOT.md` runner，`MAX_BOOT_FILE_BYTES = 16MB` |
| `src/gateway/gateway-http-route-contracts.ts` | 探针与 `/__openclaw__/*` 路径常量 |
| `src/gateway/control-plane-rate-limit.ts` | 30 次/60 秒，键 `方法\|设备\|IP` |
| `src/gateway/methods/core-descriptors.ts`、`core-descriptors.appended.ts` | 576 条规格 |
| `src/gateway/methods/core-method-policy.ts` | `advertise`、`STARTUP_UNAVAILABLE_GATEWAY_METHODS`、`resolveCoreOperatorGatewayMethodScope` |
| `src/gateway/server-methods/method-authorization.ts` | `authorizeGatewayMethod()` |
| `src/gateway/server/ws-origin-policy.ts` | 长连接的策略失效与 `code: 4001` |
| `src/gateway/chat-display-projection.core.ts`、`chat-display-projection.history.ts` | 投影链 |
| `src/agents/mcp-app-sandbox.ts` | `resolveMcpAppSandboxPort = resolveSandboxHostPort` |
| `src/gateway/methods/registry.ts` | `createGatewayMethodRegistry()`、`normalizeDescriptor()` 的六条不变式、读共享缺省 1,000ms |
| `src/gateway/methods/descriptor.ts` | `GatewayMethodOwner` 五种、`NODE/DYNAMIC_GATEWAY_METHOD_SCOPE`、插件缺省 `ADMIN_SCOPE` |
| `src/gateway/server-core-runtime.ts` | `buildAttachedGatewayMethodRegistry()`：`[core, plugin, aux]` 三段组装与 `update.run` 的 `advertise = false` |
| `src/gateway/method-scopes.ts` | `resolveScopedMethod(method) ?? ADMIN_SCOPE`、`authorizeOperatorScopesForRequiredScope()` 的四种会话级降级 |
| `packages/gateway-protocol/src/startup-unavailable.ts` | `GATEWAY_STARTUP_RETRY_AFTER_MS = 500`、夹取区间、`1013` 关闭码、准入等待 300s |
| `src/gateway/openai-http.ts`、`openai-compat-errors.ts`、`openai-compatible-input-limits.ts` | 请求白名单、范围校验、错误映射、20 MiB / 8 片上限 |
| `src/gateway/http-utils.ts` | 五个 `x-openclaw-*` 头、保留会话键四类、`authorizeOpenAiCompatibleHttpSession()` |

## References

- [OpenAI Chat Completions API（兼容层对齐的请求/响应形状）](https://platform.openai.com/docs/api-reference/chat)
- [RFC 6455：The WebSocket Protocol（长连接的关闭码与 ping/pong）](https://www.rfc-editor.org/rfc/rfc6455)
- [RFC 6750：Bearer Token（`Authorization` 头的唯一合法形态）](https://www.rfc-editor.org/rfc/rfc6750)
- [OpenClaw 官方文档：Gateway](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/gateway)

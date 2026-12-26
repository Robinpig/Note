## Introduction

> 版本基线：v2026.12.20（commit `23b5b23`）。路径相对 `E:/Projects/openclaw-2026.12.20`。

这一页是 OpenClaw 的**子代理编排**：主 agent 怎么派生子 agent、子 run 靠什么拿到执行权、结果怎么汇回来。它是 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 双层工具循环之上的**第二层循环**——子代理是「模型决定再开一个模型」，编排层的全部价值在四件事：准入、生命周期注册、结果聚合、swarm 并发。

一句话机制：**subagent 不是另起一套调度器**——「启动一个 child agent」被封装成一次 Gateway `agent` RPC，最终复用 [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) 的 worker placement 去调度 child run，并复用其 turn claim / run authority 作为 child admission 身份。

<div style="text-align: center;">

![](./img/openclaw-subagent.svg)

</div>

<p style="text-align: center;">图 1. SubAgent 全景：左侧是一次 spawn 的三相相位与失败回滚，中间是四道上限与 depth→role 的推导，右侧是四种 completionMode，底部是身份下传与持久化 capability 信封。</p>

## Subsystem Structure

`src/agents/subagents/` 是独立子系统，**528 个 `.ts`**：五个子目录合计 514（registry 280 / spawn 118 / announce 79 / completion 26 / swarm 11），另有 14 个文件在 `subagents/` 根级。非测试共 335（registry 180 / spawn 84 / announce 36 / completion 14 / swarm 7 + 根级 14）。管线与准入三件放在**父目录** `src/agents/` 根级，不在 `subagents/` 里：

| 组成 | 职责 |
| :--- | :--- |
| `spawn/` | 派发执行器（`subagent-spawn.ts`）+ 准入 / 规划 / 请求 / 上下文 / 线程绑定 / ACP 变体；`subagent-capabilities.ts` 在此算 depth → role |
| `registry/` | **活跃 run 注册协调器**（`subagent-registry.ts` + run manager + lifecycle controller + sweeper + restore） |
| `swarm/` | code-mode 扇出并发调度（`swarm-scheduler.ts` / `swarm-collector.ts` / `swarm-config.ts`） |
| `announce/` | child 完成后的**向上汇报**（捕获输出、apply wait 结果、路由 announcement、cleanup） |
| `completion/` | 完成认领与投递（`subagent-completion-delivery` / `-admission` / `-result`） |
| `src/agents/` 根级 | `spawn-pipeline.ts`（3.7 KB，adapter 三阶段管线）、`spawn-plan.ts`（14 KB，准入 / 线程绑定规划）、`child-admission.ts`（3.9 KB，并发槽位预留）、`subagent-requester-owner.ts`（0.9 KB，legacy owner 回填） |

这三个根级文件的 import 路径是 `"../../spawn-pipeline.js"` 这类上跳写法，正好印证它们在 `subagents/` 之外——按 `subagents/` 内查找会找不到。

### The Order of the Four Gates Is Itself Semantics

`resolveChildAdmission` 的四道闸不是并列的 if，顺序固定为：深度 → （collect 时的）组内总量 → 活跃 child 数 → （collect 时的）组内并发 / 非 collect 时的单 parent 并发：

```ts
export function resolveChildAdmission(params: ChildAdmissionParams): ChildAdmissionResult {
  if (!isSubagentSpawnDepthAllowed(params.callerDepth, params.maxSpawnDepth)) {
    return rejectChildAdmission(
      "subagents.maxSpawnDepth",
      `sessions_spawn is not allowed at this depth (current depth: ${params.callerDepth}, max: ${params.maxSpawnDepth}; agents.defaults.subagents.maxSpawnDepth).`,
    );
  }
  if (params.collect && params.totalChildren >= params.maxTotalChildren) {
    return rejectChildAdmission(
      "tools.swarm.maxTotalPerGroup",
      `sessions_spawn reached tools.swarm.maxTotalPerGroup (${params.totalChildren}/${params.maxTotalChildren}).`,
    );
  }
  if (params.activeChildren < params.maxActiveChildren) {
    return { ok: true };
  }
  return params.collect
    ? rejectChildAdmission(
        "tools.swarm.maxChildrenPerGroup",
        `sessions_spawn reached tools.swarm.maxChildrenPerGroup (${params.activeChildren}/${params.maxActiveChildren}).`,
      )
    : rejectChildAdmission(
        "subagents.maxChildrenPerAgent",
        `sessions_spawn has reached max active children for this session (${params.activeChildren}/${params.maxActiveChildren}; agents.defaults.subagents.maxChildrenPerAgent).`,
      );
}
```

注意第三道：**活跃数还有余量就直接 `ok`**，此时「组内并发」这条根本没被求值——它只在活跃数已经顶到上限时才成为拒绝理由。也就是说 `tools.swarm.maxChildrenPerGroup` 与 `subagents.maxChildrenPerAgent` 共用同一个 `activeChildren` 计数，区别只在**拒绝时点名哪个配置**。排障时看到哪个名字，就知道该改哪个 cfg。

同理，「四道闸」之所以能用一个联合类型给出 `governingCap`，是因为每条拒绝都手写了字面量，而不是从某个 map 里查——**错误文案与闸门名字是绑死在同一处源码里的**。

槽位账本的全局单例也带一个语义参数：

```ts
const pendingChildAdmissions = resolveGlobalMap<string, Set<string | symbol>>(
  Symbol.for("openclaw.pendingChildAdmissions"),
  "close-only",
);
```

第二个参数 `"close-only"` 是 `resolveGlobalMap` 的生命周期模式，含义是「只能整体关闭，不随模块卸载回收」。`release()` 里还有两道细节：`released` 布尔保证幂等；删除父键前要确认 `pendingChildAdmissions.get(key) === pending`——**防止把后来新建的同名 Map 误删**。

触发入口是 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) tool 系统的 `sessions_spawn` / `sessions_send_child` 两个工具，经 `spawnSubagentDirect` 进入派发。

## Admission

准入在 `spawn-plan.ts` 的 `resolveSpawnAdmission` 完成。`ChildAdmissionCap` 是一个**四项闭集**，命中哪项，错误文案就点名哪个 `cfg` 字段：

| 上限 | 配置路径 | 管的是 |
| :--- | :--- | :--- |
| `subagents.maxSpawnDepth` | `agents.defaults.subagents.maxSpawnDepth` | 递归深度（`isSubagentSpawnDepthAllowed`） |
| `subagents.maxChildrenPerAgent` | `agents.defaults.subagents.maxChildrenPerAgent` | 单个 parent 同时活的 child 数 |
| `tools.swarm.maxChildrenPerGroup` | swarm 组内并发 | collect 模式单组扇出 |
| `tools.swarm.maxTotalPerGroup` | swarm 组内总量 | collect 模式单组总量 |

`resolveChildAdmission` 返回 `{ ok: false, governingCap, error }`，`governingCap` 就是上表第一列的字面值——排障时不用猜是哪道闸拦的。

深度不只做门控，还推导出**三档角色**（`resolveSubagentCapabilities({ depth, maxSpawnDepth })`）：

- `depth ≤ 0` → `main`，`controlScope: children`；
- 深度仍在限内 → `orchestrator`，`controlScope: children`；
- 深度已超限 → `leaf`，`controlScope: none`。

role / controlScope / depth 全部写进 child session patch，**child 自己就知道能否再派**，不必每次回问 parent。旧口径只写 `orchestrator|leaf` 两档，漏掉了 `main`——它是派发源头那一档，`depth` 为 0 才成立。

并发槽位用 `child-admission.ts` 的 `reserveChildAdmissionSlot` 预留，账本经 `resolveGlobalMap` 挂在全局：`Map<parentKey, Set<childKey|symbol>>`，按 parent 分别记账（不是单个扁平 Set）。close-only 语义：registry 插入成功后 `release()`，**「占用 slot」与「注册」之间没有 await 窗口**，避免重复计数。

另有目标白名单 `allowAgents` / `requireAgentId`（`resolveSubagentTargetPolicy`），防越权派发到未声明 agent——这一层不在 `ChildAdmissionCap` 里，因为它拦的是「派给谁」而不是「能否派」。

## Dispatch: Reusing Worker Placement

派发的 dispatch 阶段调 `launchChildRun` → `callNativeSubagentGateway(method:"agent", …)`。这一步是整套设计的关键，分两条路径：

- **in-process 分支**（派发本身就在 Gateway 进程内，`gatewayContextResolver` 存在）：直接 `dispatchGatewayMethodInProcess("agent", …)` 转发，**连 WS 都省了**——避免「同一事件循环里自我连 socket」。
- **out-of-process 分支**：`callGatewayTool("agent", …)` 经 WS 发给 Gateway（CLI / HTTP 触发的派发走此路径）。

幂等与对账：仅 `agent` 方法带 runId 幂等键；`reconcileSubagentAgentDispatch` 在 transport 歧义失败时**只重试「显式 provisional replay」**，不会二次 launch。

**child admission 身份下传**是 [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) 权威链在 subagent 层的物理固化：parent 的 `workerTurnClaim` / `operationalRunInstance` / `delegatedAuthority` 经 `AgentRuntimeIdentity` 信封注入 child launch；`workerTurnExecutionIdentityCapability` 在 dispatch 前校验 child admission identity 未变，否则抛 `"worker child admission identity changed"`。即 **child run 的调度权继承自 parent 的 worker turn，而非重新认领**。

### Capability Envelope: Writing Inherited Identity Into the Session

身份只在内存里传是不够的——进程重启、跨 agent 恢复、dashboard 重连时都要能重新判断「这个 child 到底有什么权」。答案落在 session entry 上的一份 capability envelope，版本号 `inheritedToolPolicyVersion = 1`：

| 字段 | 含义 |
| :--- | :--- |
| `spawnDepth` | 派发深度，重启后据此重算 role |
| `subagentRole` / `subagentControlScope` | 落盘的角色与范围（`main`/`orchestrator`/`leaf`，`children`/`none`） |
| `spawnedBy` | 派生它的 parent session key，回溯链的上一环 |
| `completionOwnerSessionKey` | 结果该回给谁（不一定是直接 parent） |
| `inheritedToolAllow` / `inheritedToolDeny` | 从 parent 继承的工具白 / 黑名单快照 |
| `delegatedToolPolicy` | 跨 agent 委派时的策略（含 `requesterSessionKey` / `targetAgentId`） |

`resolvePersistedSubagentToolPolicyEnvelope` 逐级向上走，`visited.size >= 32` 立即停——**回溯有硬上限，防父子链自引用成环**。读到 `delegatedToolPolicy` 还要复核两件事：session key 解析出的 `agentId` 必须等于策略里的 `targetAgentId`；非直接派发时，父层信封的 `requesterSessionKey` 与 `targetAgentId` 必须与子层一致。任一条不成立就**丢弃策略**而不是放宽——宁可少权。

信封之外还有一层分类：`isSubagentEnvelopeSession` 判定一个 session 是否属于「subagent 信封」。`agent:…:subagent:` 直接为真；ACP 与 dashboard spawn session 则要沿 `spawnedBy` 走到有 `spawnDepth` / `subagentRole` 的祖先才认。`isVisibleSpawnedSession` 再加一条 `createdVia === "spawn"`——**能被看到 ≠ 属于信封**，这两个判断分开写是有意的。

## Spawn Pipeline

`runSpawnPipeline` 把派发抽象成 adapter 三阶段：

1. `initialize()` —— 准备 child session、context engine、附件。
2. `dispatchTurn()` —— 发出 Gateway `agent` RPC；`collect=true` 时**不立即 dispatch**，返回 `childIdem` 交给 swarm scheduler 排队。
3. `register()` —— 构造 `RegisterSubagentRunInput` 后 `registerSubagentRun` **同步插入注册表**，再 `admissionReservation.release()`。

失败回滚按相位进行（`cleanupOnFailure`）：dispatch 失败回滚 context engine + 附件；**register 失败但 Gateway 已 accept** 时调 `terminateAcceptedCollectorRun` 主动终止那个「已接受但未登记」的 run——防止 Gateway 执行一个没有 owner 的孤儿 run。

## Registry

`subagent-registry.ts` 是活跃 run 的真相源：

- **内存 + 持久化双写**：`subagentRuns` Map + `persistSubagentRuns`，重启经 `subagentRestorer.restoreOnce()` 恢复——与 worker placement 的重启恢复同思路。
- **生命周期**：`subagentRunManager`（启动 / 暂停 / 终止 / steer / 替换）+ `SubagentLifecycleController` + `subagentSweeper`（扫超时 / 孤儿 run）+ maintenance。
- **公开 API**：`countActiveRunsForSession` 正是并发计数的来源；`listSwarmRunsForGroup` 服务 swarm。
- **follow-up 续跑**：`adoptPausedSubagentRunForFollowUp` 处理 `sessions_yield` 暂停后的续跑——复用暂停行的 owner 而非新建 sibling，否则会「把 requester 自己的 paused row 当成 superseded 而永久卡住」。

## Swarm

`collect=true` 时走 swarm 而非立即 dispatch：`swarm-scheduler.ts` 的 `reserveSwarmRun` / `bindSwarmRunReservation` / `activateSwarmRun` / `enqueueSwarmRun` / `releaseSwarmRun` 按 `swarmSchedulerGroupKey` + `maxConcurrent` 控并发；`swarm-collector.ts` 的 `updateSwarmCollectorCompletion` 聚合各 child 的结构化输出，`recordSwarmStructuredOutput` 落盘。swarm 调度器本身也触发 registry 初始化（`code-mode-swarm.runtime.ts` 调 `initSubagentRegistry()`）——**swarm 是 subagent 编排的直接消费方**。

## Result Aggregation

child 终态后由 `subagent-announce.ts`（completion announcement coordinator）向上汇报，四种 `completionMode`：

| 模式 | 行为 |
| :--- | :--- |
| `collector` | collect / swarm 模式，结果汇入 collector，不单独播报 |
| `thread-direct` | 绑定到 channel 线程（Discord/Slack thread、Telegram forum topic），direct delivery |
| `announce` | 经 `deliverSubagentAnnouncement` 回传给 requester（走 [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) 的广播路径） |
| `quiet` | 静默，仅落库 |

announce 协调器捕获 child 输出（`readSubagentOutput` / `waitForSubagentRunOutcome`）、apply wait outcomes、路由 announcement 并做 cleanup 决策，同时触发 `runDescendantWake` **唤醒等待该 child 的下游 requester**——这正是 [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) chat display projection 里「subagent 协调投影」的落地：requester 暂停等待 → child 完成 → 唤醒 + 注入结果 → requester 续跑。结果**自动推送回主 agent，无需轮询**。

## Gateway Mounting

registry 随 Gateway 启动完成 init + activate 两段挂载：`initSubagentRegistry()` 在启动期 plugin 加载阶段（`server-startup-plugins.ts`）调用；`activateSubagentRegistry(resolveGatewayContext)` 在 `startGatewayPostAttachRuntime` 阶段（`server-startup-post-attach.ts`）调用，与 `startChannels` / `startWorkerEnvironmentRuntime` 同批，绑定 `activeGatewayContextResolver` 供 in-process 分支复用。工具首次触发时即可登记活跃 run。

另有一个 ACP 变体：`runtime: "acp"` 的 `spawnAcpDirect` 与 subagent spawn 平级、复用同一条三阶段管线，session key 形如 `agent:<agentId>:acp:<uuid>`，详见 [Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md)。

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核：

| 旧口径 | v2026.12.20 实际 |
| :--- | :--- |
| 管线 / 准入是 `subagents/` 的根级文件 | 在**父目录** `src/agents/` 根级，`subagents/` 内没有；import 走 `"../../spawn-pipeline.js"` |
| 角色 `orchestrator` / `leaf` 两档 | **三档**，多一个 `main`（`depth ≤ 0`） |
| 准入是「三类约束」 | `ChildAdmissionCap` 是**四项闭集**，深度 / 单 parent 并发 / 组内并发 / 组内总量各占一项，`governingCap` 直接给出命中项 |
| 槽位是「global singleton Set」 | 是 `resolveGlobalMap` 上的按 parent 分账 Map（值为 Set），模式串 `"close-only"`，不是单个扁平 Set |
| 判完就够，不必落盘 | 另有 capability envelope（`inheritedToolPolicyVersion = 1`）写进 session，回溯 32 层封顶，`delegatedToolPolicy` 需双向复核，不成立即丢弃 |
| 「`subagents/` 共 514 个文件」 | 514 是**五个子目录之和**；目录本身 528 个 `.ts`（多 14 个根级文件），非测试 335 |
| 四道闸是并列判断 | 顺序固定且**共用 `activeChildren`**：还有余量就 `ok`，「组内并发」只在顶到上限时才成为拒绝理由 |

## 读这一册要记住的三件事

1. **subagent 不另起调度器。** 一次 spawn = 一次 Gateway `agent` RPC，child 的调度权**继承** parent 的 worker turn claim，而不是重新认领；in-process 分支连 WS 都省。
2. **权限靠信封活过重启。** 内存里传身份不够，`inheritedToolPolicyVersion = 1` 的信封写进 session entry，回溯 32 层封顶，`delegatedToolPolicy` 两条复核不成立就丢弃——宁可少权。
3. **register 失败但 Gateway 已 accept 是最危险的那一刻。** 必须 `terminateAcceptedCollectorRun` 主动终止，否则留下一个没有 owner 的孤儿 run；「占用槽位」与「注册」之间不许有 await 窗口也是同一个道理。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) / [Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md)
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/agents/child-admission.ts`（3.9 KB） | `ChildAdmissionCap` 四项闭集、`resolveChildAdmission` 的判定顺序、`resolveGlobalMap(..., "close-only")`、`release()` 的幂等与身份校验 |
| `src/agents/spawn-plan.ts`（14 KB） | `resolveSpawnAdmission`、`resolveSubagentTargetPolicy`（`allowAgents` / `requireAgentId`） |
| `src/agents/spawn-pipeline.ts`（3.7 KB） | `runSpawnPipeline` 的 `initialize` / `dispatchTurn` / `register` 三阶段与 `cleanupOnFailure` |
| `src/agents/subagent-requester-owner.ts`（0.9 KB） | legacy owner 回填 |
| `src/agents/subagents/spawn/subagent-capabilities.ts` | `resolveSubagentCapabilities({ depth, maxSpawnDepth })` 三档角色推导 |
| `src/agents/subagents/registry/`（180 个非测试文件） | `subagent-registry.ts`、`subagentRestorer.restoreOnce()`、sweeper 与 maintenance |
| `src/agents/subagents/swarm/`（7 个非测试文件） | `reserveSwarmRun` / `activateSwarmRun` / `updateSwarmCollectorCompletion` |
| `src/agents/subagents/announce/`（36 个非测试文件） | `deliverSubagentAnnouncement`、`runDescendantWake` |
| `src/agents/subagents/completion/`（14 个非测试文件） | `subagent-completion-admission` / `-delivery` / `-result` |
| `src/agents/` 侧 capability envelope | `resolvePersistedSubagentToolPolicyEnvelope`、`inheritedToolPolicyVersion = 1`、32 层回溯上限 |

## References

- [Node.js `AsyncLocalStorage`（子会话的上下文隔离与传递）](https://nodejs.org/api/async_context.html)
- [OpenClaw 官方文档：子智能体与并行](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/subagents)
- [Model Context Protocol（子智能体侧的工具体系来源）](https://modelcontextprotocol.io/)

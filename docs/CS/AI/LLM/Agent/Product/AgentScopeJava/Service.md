## Introduction

`agentscope-service` 是 AgentScope Java 仓库里唯一一个**不是框架、而是产品**的目录。它把 `HarnessAgent` 变成一个可对外交付的托管运行时：会话有记录、事件有顺序、turn 有互斥、工具确认能暂停再续、多个副本能同时在线。

这一篇要回答三个问题：这个「平台」到底有多少是 Java（以及读 Java 源码能知道什么、不能知道什么）、一次 turn 在平面之间走了哪几步、以及官方 50 页 Service 文档里的那些名词各自落在哪一层代码上。

先建立一条判断基线：**harness 层没有会话对象**，订阅即执行，实例一关就没了；**service 层把「一次执行」变成一条 append-only 事件流**，于是刷新页面、切换副本、等人确认都不再等于重来。理解这两者的差别，比记住任何一个 REST 路径都有用。

> [!NOTE]
> 版本基线：`v2.0.5`（commit `5df96ea7`）。`agentscope-service/` 下 Java 主源 **172 个类**（`service-common` 109、`service-dataplane` 46、`service-scheduler` 16、`service-gateway` 1），另有 40 个测试类；控制面 `aistio/` 是 **Go 代码，505 个 `.go` 文件**（module `github.com/spring-ai-alibaba/aistio`）；`frontend/` 是 Vue 控制台，`helm/`、`docker/`、`deploy/` 是部署件。官方 Service 文档共 50 页，首页自己标着「此为预览文档，正式版本尚未发布」。本文片段全部取自 `v2.0.5`，遵循全库硬规则：贴真实片段、不带行号。

![四平面与一次 turn](img/service-planes.svg)

图读法：上半四格是部署边界，不是四个 Maven 模块——Gateway 只有 1 个类和一张路由表，Control 是另一个语言写的进程，Dataplane 和 Scheduler 才是 Java 的重头。下半六步是同一条消息的旅程，每一步都要跨一次平面：入站要问控制面「这个会话归谁」、取租约要知道「别的副本是否在跑」、开执行要拿一个不可变 fence、收尾要把状态写回控制面。右列两张卡是读这套代码最容易踩的两个认知：状态由两个平面各写一半，而协调面只放「谁现在有权动」。

## What Java Owns

| 模块 | 主源类数 | 职责 | 不负责 |
| :--- | ---: | :--- | :--- |
| `service-gateway` | 1 | Spring Cloud Gateway 路由表（纯 yml），公共入口 | 业务逻辑、数据库、鉴权 |
| `service-common` | 109 | 领域 DTO、JPA 实体"投影"、协调面契约、事件日志、Vault、Memory Store、共享校验 | 跑 turn |
| `service-dataplane` | 46 | turn 执行、SSE、HITL、hands 工作队列、agent 现搭 | 产品目录写入、会话生命周期 |
| `service-scheduler` | 16 | cron 触发、channel 入站/出站、本地 hands worker | 推理循环 |
| `aistio`（Go） | 505 文件 | 控制面：Agent / Team / Workflow / Issue / Attempt / Endpoint、Console API、Runtime Host | Harness 推理、事件流传输 |

两张清单值得先记住：

- **Java 里没有 `Issue`、`Team`、`Workflow`、`Endpoint`、`Automation`、`Inbox` 的任何实体类**。文档站把它们讲成核心概念（见下文 Doc-Site Calibration 一节），但在本仓库里它们的建模、存储和状态机都在 Go 控制面。Java 侧只在 `ManagedTurnContext`、`HitlTicket` 这类结构里留下它们的**投影字段**（`agentTaskId` / `attemptId` / `approvalId` / `dispatchGeneration`）。
- **反过来，Java 侧能回答的问题非常具体**：一次 turn 怎么被互斥、事件序列号怎么在并发下不撞、人在另一个副本点「允许」怎么传到正在等的那台机器、工具在哪执行、凭据怎么解密、agent 怎么从一份快照现搭出来。这些是本文的主体。

## Four Planes

### Gateway

网关是一个只有 `main` 方法的 Spring Boot 应用，全部行为在 `application.yml` 的 `spring.cloud.gateway.server.webflux.routes` 里。它的注释把定位写死了：**纯路径路由，无业务逻辑、无数据库、不自带安全**，认证仍由目标平面做。

```yaml
routes:
  - id: reject-internal
    uri: no://op
    order: -1
    predicates:
      - Path=/api/internal/**
    filters:
      - SetStatus=404

  - id: data-session-turn
    uri: ${builder.data-plane-url}
    order: 0
    predicates:
      - Path=/api/sessions/*/events/**,/api/sessions/*/hands-stats

  - id: scheduler-channel-callbacks
    uri: ${builder.scheduler-plane-url}
    order: 6
    predicates:
      - Path=/api/channels/feishu/**,/api/channels/wecom/**,/api/channels/github/**,/api/channels/gitlab/**

  - id: control-api
    uri: ${builder.control-plane-url}
    order: 10
    predicates:
      - Path=/hooks/v1/automations/**,/api/auth/**,/api/user/**,/api/admin/**,/api/agents/**,/api/workspaces/**,/api/marketplaces/**,/api/toolsets/**,/api/environments/**,/api/sessions,/api/sessions/**,/api/memory-stores/**,/api/vaults/**,/api/deployments/**,/api/channels/**,/api/files,/api/files/**,/api/v1/**
    filters:
      - RemoveRequestHeader=X-Builder-Environment-Key
```

三个设计点：

1. **`/api/internal/**` 在公共边缘直接 404**（`order: -1` 抢先命中）。平面之间的内部调用应该直连，即使误打到网关也不会暴露。
2. **默认过滤器剥掉 `X-Builder-Internal-Token` 与 `X-Builder-Internal-User`**，防止外部伪造内部身份；部分路由还会额外剥 `X-Builder-Environment-Key`，因为环境密钥只对数据面有意义。
3. **同一个 `/api/sessions/**` 前缀被三条路由按 order 分**：`events` / `hands-stats` 归数据面（order 0），`/api/sessions` 与其余归控制面（order 10），兜底 SPA 路由 order 100。**这也是最容易困惑的地方**——同一个前缀下，会话生命周期归控制面、会话内容归数据面。

`response-timeout: 1h` 是为 SSE 准备的：默认超时会切断长连接。这个值不要按普通 REST 的直觉去调。

### Control Plane

控制面 `aistiod` 用 Gin 写，职责是**产品资源与生命周期**：Agent 定义与版本、Environment、Memory Store、Vault、Deployment、Channel、Team、Issue、Attempt、Console。

它对数据面暴露一组 `/api/internal/**` 契约，对宿主机暴露 Runtime Host 与 CRD 集成（`AISTIO_ENABLE_KUBERNETES` 控制是否启用）。文档站说的「三类数据面」也在这里定义：

- `managed`：本仓库的 Java 数据面，harness 托管；
- `external-application`：用户自己的 AgentScope / LangChain / Claude SDK 应用，通过 SDK 或 ASDP 注册；
- `hosted-runtime`：由 Runtime Host daemon 在用户机器上拉起 Codex、Claude Code 等。

Java 侧只实现第一种。

### Data Plane

`service-dataplane` 是唯一真正跑 harness 的进程，包结构就是它的职责清单：

| 包 | 内容 |
| :--- | :--- |
| `web/api` | `DataSessionApiController`（事件与 SSE）、`SelfHostedWorkerController`（worker 回调）、`WorkerEnvironmentController`（工作队列）、`InternalToolConfirmationController`、`AgentScopeContractController` |
| `web/managed` | `SessionTurnRunner`（turn 执行）、`HandsLeaseService`、`MemoryMountService`、`VaultCredentialResolver`、`SessionResourceMountService`、`WorkspaceSandbox` |
| `web/coord` | `TurnLeaseService`、`CoordinationReconciler` |
| `web/toolbus` | `ToolEventBus`、`ToolConfirmationMiddleware`、`ToolConfirmationCoordinator` |
| `web/catalog` | `HarnessAgentBuildService`、`ManagedDefinitionMaterializer` |
| `control` | `ControlPlaneClient`、`DataPlaneSelfRegistration`、`ControlPlaneSessionEventMirror` |

### Scheduler

`scheduler` 只做三类「按时间或事件发起工作」，不做推理：

- **cron**：`CronDeploymentScheduler` 每分钟扫一遍到期的 deployment，用 `tryAcquireFireLease(deploymentId, fireWindow, instanceId, ttl)` 抢「这一次触发」的独占权，抢到才调控制面 fire（建会话 + 踢数据面）。
- **channel**：`ChannelWorkBridge` 每轮拉控制面的入站工作项，经 `ManagedSessionChannelBridge` 变成 session 消息；出站由 `OutboundService` 把 `OutboundRequest` 翻成 `OutboundAddress` + `Msg` 交给 `ChannelManager`。
- **本地 hands worker**：`HandsWorkerMain` + `LocalHandsToolExecutor`，给没有独立 worker 的部署一个兜底执行器。

## Plane Contracts

数据面与控制面之间没有共享表，只有 HTTP 契约，全部在 `ControlPlaneClient` 里：

| 方法 | 用途 |
| :--- | :--- |
| `resolveSession(sessionId[, actingUserId])` | 拿会话的 resolve 载荷：`agentSnapshot` / `workspacePath` / `definitionFiles` / `ownerId` / 环境与资源绑定 |
| `beginManagedExecution` / `heartbeatManagedExecution` / `endManagedExecution` | 一次执行的三段式，返回/校验 `ManagedExecutionScope` |
| `patchSessionRuntime` | 把运行期状态（上下文占比、模型、实例）回报控制面 |
| `registerDataPlane` / `heartbeatDataPlane` / `deleteDataPlane` | 数据面自注册与存活 |
| `getEnvironment` / `verifyEnvironmentKey` | 环境定义与密钥校验 |
| `memoryDocuments(...)` | 把 Memory Store 的文档读写**代理回控制面**，数据面不直读产品表 |
| `appendSessionEvent(event, scope)` | 把事件镜像回控制面（跨平面可见） |

这个契约有两处硬约定，读代码时很容易忽略：

```java
/** Immutable fence attached to all events emitted by one admitted Managed AgentTask turn. */
public record ManagedExecutionScope(
        String tenant,
        String agentTaskId,
        String attemptId,
        long dispatchGeneration,
        String turnId) {}
```

**一个 scope 五个字段，就是这一轮的全部身份**：租户、AgentTask、Attempt、调度代数、turn。它被写进 `RuntimeContext`，之后所有状态更新和事件追加都带它——数据面不需要知道 Attempt 的业务含义，只要保证「我改的正是我这一轮」。控制面据此判断这次写是不是来自已被替换的旧 turn（`dispatchGeneration` 一变，旧 turn 的所有写都该被拒）。

- **resolve 是唯一事实来源**。`HarnessAgentBuildService` 的类注释写明：托管会话的 turn 只从 resolve 载荷建 agent，**没有 JPA 目录兜底**，`agentSnapshot` 为空就失败。所以控制面挂掉时，数据面连「历史会话重跑」都做不到。
- **数据面不直读产品目录表**。它有自己的 `dp` schema（`ManagedSessionEntity` / `SessionEventEntity` / `AgentStateEntity` 等），但 Agent 定义、环境、记忆、凭据的权威副本在控制面；数据面通过 resolve 与 memory 代理间接拿。

### Status Ownership

会话状态由两个平面**分段写**，这是整套设计里最需要背下来的一条：

```java
/**
 * Ownership across planes:
 *   Lifecycle states (CREATED, ARCHIVED, TERMINATED) — control plane
 *   Runtime states (RUNNING, IDLE, REQUIRES_ACTION, RESCHEDULED) — data plane
 */
public final class SessionStatuses {
    public static boolean isRuntimeStatus(String status) { ... }
    public static boolean isLifecycleStatus(String status) { ... }
}
```

共用一张会话表、各写一段状态，好处是控制面能立刻归档、数据面能高频刷新运行态而不互相踩；代价是**任何越界写都不会报错，只会让会话卡在一个没人推进的状态**。排障时先看这个会话的最后一个状态事件是谁写的。

## One Turn, End To End

一次 turn 的入口是 `POST /api/sessions/{id}/events`。控制器把入站事件按类型分派，其中 `user.message` 有一条不显然的规则：

```java
case SessionEventTypes.USER_MESSAGE -> {
    // Recorded only once a turn has been admitted. A team wake that arrives
    // while the session is mid-turn is rejected and retried by the control
    // plane, and recording each rejection would fill the transcript with
    // copies of a message no turn ever read.
    AtomicReference<SessionEventDto> admitted = new AtomicReference<>();
    sessionService.runTurn(userId, sessionId, payload,
            () -> admitted.set(eventLog.append(sessionId, type, payload)));
    ...
}
```

**消息先被 turn 接纳，才落库**。否则「turn 进行中」的大量拒绝重试会把转写记录灌满重复消息。

接纳之后的编排顺序（`runTurnAsync` 里逐行可对上）：

```java
sessionService.updateStatus(session.ownerId(), session.id(),
        DataSessionService.STATUS_RUNNING, null, admittedScope);
Schedulers.boundedElastic().schedule(() -> {
    if (interrupted.get()) {          // 准入与开跑之间被中断：立刻归还，不留租约
        activeTurnLeases.remove(session.id(), lease);
        interruptedTurns.remove(session.id(), interrupted);
        controlPlaneClient.endManagedExecution(session.id(), admittedScope);
        lease.close();
        return;
    }
    Disposable heartbeat = Schedulers.boundedElastic().schedulePeriodically(
            () -> heartbeatManagedExecution(session.id(), admittedScope, lease),
            10, 10, TimeUnit.SECONDS);
    try {
        runTurn(session, inputMsgs, lease, interrupted, admittedScope);
    } catch (CorePermissionConfirmationException ex) {
        failTurn(session, ex, "core_permission_confirmation_unavailable", ...);
    } ...
});
```

这六步串起来就是图下半部分：

1. **取 turn 租约**。`TurnLeaseService.acquireOrConflictFenced` 拿不到就抛 409，让调用方去别处重试。
2. **开执行**。`controlPlaneClient.beginManagedExecution(sessionId)` 返回不可变 `ManagedExecutionScope`，塞进 `RuntimeContext` 的 `ManagedTurnContext`。
3. **现搭 agent**。`HarnessAgentBuildService.getOrBuildAgent(session, spec)`，`spec` 由 `agentVersion` + `environment` + `agentOverridesJson` + `memoryStoreIds` + `vaultIds` + `resources` 组成。
4. **借 hands**。`handsLeaseService.acquire(...)` 返回可选的外部沙箱；拿到就塞 `SandboxContext`（`isolationScope=SESSION`）。
5. **跑并落事件**。`agent.prepareRun(inputMsgs, rc)` → 注册到 `AgentRunRegistry` → 先写 `session.run_started`（带 `run_id`，用于定向取消）→ 再 `run.stream().subscribe(...)`。
6. **收尾**。正常结束写 `idle`；工具挂起写 `requires_action`。

状态写的这段是全文最值得抄的骨架：

```java
if (suspended.get()) {
    sessionService.updateStatus(session.ownerId(), session.id(),
            DataSessionService.STATUS_REQUIRES_ACTION,
            Map.of("reason", "tool_suspended"), executionScope);
    appendTurnEvent(session.id(), SessionEventTypes.SESSION_REQUIRES_ACTION,
            Map.of("reason", "tool_suspended"), null, executionScope);
} else {
    sessionService.updateStatus(session.ownerId(), session.id(),
            DataSessionService.STATUS_IDLE, null, executionScope);
}
```

`finally` 里还有一条容易漏的：

```java
// Keep work-queue lease for suspended turns so workers can finish pending tools.
if (!suspended.get()) {
    handsLeaseService.release(session.id(), lease.coordinationId());
}
```

**挂起的 turn 不释放 hands 工作项**，因为工具还没执行完，worker 要靠这个 lease 把结果带回来。释放太早，会话就永久停在 `requires_action`。

失败的归类也在这里，三个错误码直接对应三类现场：

| 错误码 | 触发条件 | 现场含义 |
| :--- | :--- | :--- |
| `turn_failed` | 任何未分类异常 | 看 agent 侧日志 |
| `mcp_connection_failed_error` | `McpConnectionException` | MCP 服务不可达，不是模型问题 |
| `core_permission_confirmation_unavailable` | 内核 `PermissionEngine` 返回 `PERMISSION_ASKING` 但没有服务层票据 | 工具没配 `permissionPolicy=always_ask`，**这次确认不可恢复** |

最后一条特别值得记：core 的权限引擎也会「问」，但它问的是宿主进程；服务层的 HITL 是另一套（票据 + fence）。两者混用时，遇到内核直接 ASK 而没有票据，turn 只能失败——这是设计约束，不是 bug。

## Turn Lease And Cross-Replica Interrupt

租约不是「粘性路由」，只是**同一会话的互斥锁**。关键实现是 owner 的粒度：

```java
// A JVM instance can receive the next message while the previous turn is still
// publishing its final events. A process-wide owner id would make that second
// turn look like a lease refresh and allow both turns to overlap. Fence every
// turn with its own owner id so teardown from an older turn can never delete or
// heartbeat the lease of a newer one.
String leaseOwnerId = instanceId.get() + "/" + UUID.randomUUID();
Optional<CoordinationStore.LeaseHandle> acquired =
        coordinationStore.tryAcquireTurnLease(sessionId, ownerId, leaseOwnerId, ttl);
```

三个参数各有分工：`ownerId` 是用户（业务归属），`leaseOwnerId` 是**这一个 turn 的物理身份**，`ttl` 默认 90 秒、下限 15 秒。心跳线程每 10 秒续一次（`SessionTurnRunner` 里的 `schedulePeriodically(..., 10, 10, SECONDS)`）。

心跳线程还兼一个活：**消费跨副本的中断票据**。`heartbeatTurnLease` 返回 `false` 表示租约已被别人接管，此时回调 `turn_lease_lost` 让本地 turn 自己退出；如果租约还在，就把 `requestTurnInterrupt` / `requestFencedTurnInterrupt` 留下的票据取出来执行中断。

因此「人在 A 副本点停止，turn 在 B 副本跑」这件事不需要网关做粘性路由：**B 在自己的心跳里就会收到**。

这里还有一层 fence 细节，读代码时容易看漏：中断票据分两种，**不带 fence 的会话级中断**和**带 fence 的 run 级中断**。`SessionTurnRunner` 对前者要判断「是不是我这一轮该消费的」，对后者要求 `fenceToken` 严格等于 `"run:" + run.runId()` 且该 run 仍在本副本注册表中；**过期的 run 票据绝不会退化成会话级中断**，否则会误杀新的一轮。

## Coordination Plane

`CoordinationStore` 的边界写得很干净：

```java
/**
 * Shared coordination plane for multi-replica Brain / Hands workers.
 *
 * <p>Authoritative business state stays in JPA session/event tables. This store holds
 * short-lived leases, work-queue rows, HITL tickets, and sandbox-ready metadata.
 * Default implementation is JDBC; operators may replace the bean with a Redis-backed store.
 */
```

它管七样东西：

| 结构 | 语义 | 关键参数 |
| :--- | :--- | :--- |
| turn lease | 每会话一把互斥，`instanceId` 为物理身份 | TTL 90s |
| turn interrupt | 跨副本中断请求，可分「会话级」与「带 fence 的 run 级」 | 由心跳消费 |
| HITL ticket | 工具确认的**决策权威** | 默认 1h 过期 |
| work item | hands 派工队列，worker 认领 | 认领超时 60s（`WORK_STALE_THRESHOLD`） |
| worker heartbeat | worker 存活与能力上报 | — |
| sandbox-ready | worker 侧沙箱就绪元数据（对象本身留在本地） | — |
| fire lease | cron 的一次触发窗口独占 | 由调度面抢 |

HITL 票据的结构值得单独看，它把「一次确认」锚定到整条执行链上：

```java
/** Full correlation fence required to decide a managed AgentTask confirmation. */
record HitlDecisionFence(
        String sessionId,
        String toolUseId,
        String approvalId,
        String agentTaskId,
        String attemptId,
        long dispatchGeneration,
        String turnId) {}
```

`resolveHitlTicket` 只有全部字段匹配才允许落决策，返回 `HitlResolution(ticket, changed)`；**`changed=false` 表示这是一次安全的幂等重放**——同一个「允许」被重试两次不会让工具跑两遍。

票据是权威，本地 `CompletableFuture` 只是**续体**：

```java
/**
 * The durable ticket is the decision authority. A Managed AgentTask ticket captures the full
 * Attempt fence and can only be resolved by the control-plane callback carrying that same fence.
 * Local futures are merely continuations and poll the shared ticket so any replica can deliver
 * a decision.
 */
```

所以「副本 A 在等确认、用户在副本 B 点允许」是成立的：B 把票据改成 resolved，A 的轮询看到之后自己继续。

## Event Delivery

事件读取是「持久流 + 预览流」的合并。持久流有 `seq`，预览流只有增量、永不落库（`event_start` / `event_delta` 在事件类型表里明确标为 stream-only）。

```java
public Flux<SessionEventDto> subscribe(String sessionId, long afterSeq) {
    AtomicLong cursor = new AtomicLong(Math.max(0L, afterSeq));
    Flux<Long> recovery = Flux.interval(Duration.ofMillis(recoveryIntervalMs));
    Flux<Long> wakeups =
            Flux.merge(Flux.just(0L), recovery, notifier.wakeups(sessionId).map(ignored -> 0L))
                    .onBackpressureLatest();
    return wakeups.concatMap(ignored -> Mono.fromCallable(
                    () -> transactionTemplate.execute(
                            status -> listAfterUnchecked(sessionId, cursor.get())))
            .subscribeOn(Schedulers.boundedElastic()))
            .concatMapIterable(list -> { ... });
}
```

这段解释了四个行为：

- **通知只是「去看看」，不是数据**。`wakeups` 合并了三种信号：订阅瞬间的一次、通知（进程内或 PostgreSQL `LISTEN/NOTIFY`）、以及**低频恢复 tick**（默认 30s，下限 1s）。
- **恢复 tick 必须存在**。通知可能丢，某些数据库也没有 `LISTEN/NOTIFY`；没有兜底 tick，SSE 会在某次丢通知后静默停更。
- **游标只在读到数据后推进**，所以重复读不会漏，代价是可能重复唤醒。
- **每次 poll 走 `TransactionTemplate`**，因为 PostgreSQL 的 `@Lob` 读取需要事务，而 `this.listAfter()` 会绕过 Spring 代理。

SSE 端点在此之上再叠一层预览：

```java
long afterSeq = Math.max(after != null ? after : 0L, lastEventId != null ? lastEventId : 0L);
...
Flux<SessionEventDto> persisted = eventLog.subscribe(id, afterSeq);
Flux<SessionEventDto> previews = previewBus.subscribe(id)
        .filter(dto -> deltaTypes.contains(String.valueOf(dto.payload().get("type"))));
return Flux.merge(persisted, previews).map(this::toSse);
```

- **断线重连靠 `max(after, Last-Event-ID)`**：客户端可以只用 `Last-Event-ID`，也可以显式带 `after`。
- **`event_deltas` 是白名单，最多 100 个值**，只允许 `agent.message` / `agent.thinking` / `agent.tool_use` 三类。不是所有事件都值得做增量——状态类、工具结果类做增量只会让客户端更难对账。
- 会话已被删除时不再抛错，而是返回一个 **`seq = -1` 的丢弃事件**，让调用方能正常收流。

事件类型的完整目录、哪些持久化、哪些只在流上，见 [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)；本册不重复那张表。

## Hands: The Brain/Hands Split

「推理」和「工具执行」在服务层是两件事，靠 `Environment` 的四种类型拆开：

| `EnvironmentType` | 工具在哪跑 | 谁提供沙箱 |
| :--- | :--- | :--- |
| `local` | 数据面进程内 | 无（开发用；`type` 缺省也走这条） |
| `sandbox` | 平台托管沙箱（E2B，`BUILDER_E2B_API_KEY` / `E2B_API_KEY`） | 平台 |
| `remote` | 外部注册的沙箱 | 用户 |
| `self_hosted` | 用户自己的 worker | 用户（Brain 不持有沙箱） |

`sandbox` 类型缺 E2B key 时不会静默降级，而是直接以 `missing_e2b_api_key` 拒绝——比「悄悄退回本地执行」安全得多。

`self_hosted` 是这套架构里最反直觉的一条，`HandsLeaseService` 的类注释把它说透了：

```java
/**
 * Brokers hands work-queue signaling for {@code self_hosted} managed sessions.
 *
 * <p>Under the Claude-style event-driven model, Brain does <em>not</em> hold a live sandbox.
 * Built-in hands tools are schema-only and suspend; an Environment Worker claims the work item,
 * executes tools locally, and posts {@code user.tool_result} to resume the turn. This service only
 * enqueues a work item so workers can discover the session (poll/stats/stop), and never blocks
 * waiting for a local {@code Sandbox} registration.
 */
```

「schema-only」不是说法，是代码里逐个关工具：

```java
case EnvironmentTypes.TYPE_SELF_HOSTED ->
        applySelfHosted(builder, scope, environment.config());
...
private void applySelfHosted(...) {
    builder.disableFilesystemTools();
    builder.disableShellTool();
    builder.registerExternalSchemas(SelfHostedToolSchemas.all());
    applyLocal(builder, scope);
}
```

`disableFilesystemTools()` + `disableShellTool()` 关掉 Brain 侧的本地执行能力，再 `registerExternalSchemas(...)` 把「工具长什么样」注册进去——模型照样能发起调用，但调用只会 suspend 成工单，等 worker 真正执行。**这就是事件驱动模型在框架层的落点：能力声明与能力执行被拆成两份，分别在两个进程里。**

落到流程上：Brain 挂起后只留一张工单，worker 认领 → 本地执行 → 以 `user.tool_result` 投回 → turn 被唤醒继续。因此 `acquire()` 在 `self_hosted` 下返回 `Optional.empty()` 是正常路径，不是失败——它只负责入队，不等待沙箱。

Worker 侧要遵守的 API 很小：

| 端点 | 用途 |
| :--- | :--- |
| `GET /api/environments/{id}/work/poll` | 长轮询领取工作项 |
| `POST /api/environments/{id}/work/{workId}/ack` | 确认领取（带 `workerId`、`workDir`） |
| `POST .../work/{workId}/heartbeat` | 续约 |
| `POST .../work/{workId}/stop` | 主动停止 |
| `GET .../work/stats` | 队列水位与最老排队时长 |
| `GET /api/environments/{id}/sessions/{sid}/pending-tools` | 本次挂起的工具清单 |
| `POST /api/environments/{id}/sessions/{sid}/tool-results` | 投回工具结果 |
| `GET /api/environments/{id}/sessions/{sid}/skills` | 拉取技能包 |

## Secrets And Memory

**Vault** 存「连接凭据」，注入时解密，不落进 agent 配置。加密方式很直白：

```java
/** AES-GCM encryption for vault credential payloads. */
private static final String DEV_DEFAULT_KEY = "builder-dev-vault-key-change-me!!";
private static final int GCM_IV_LENGTH = 12;
private static final int GCM_TAG_LENGTH = 128;
```

密文格式是 `Base64(iv || ciphertext || tag)`，AES/GCM/NoPadding，每次随机 12 字节 IV，密钥是 `sha256(masterKey)` 折出来的 32 字节。兜底逻辑值得单独看：

```java
private static byte[] resolveMasterKey(Environment environment, String configuredKey) {
    String fromEnv = environment.getProperty("BUILDER_VAULT_MASTER_KEY");
    String raw = firstNonBlank(fromEnv, configuredKey);
    if (raw == null || raw.isBlank()) {
        if (isProduction(environment)) {
            throw new IllegalStateException(
                    "builder.vault.master-key or BUILDER_VAULT_MASTER_KEY is required in"
                            + " production");
        }
        log.warn("Vault master key not configured; using development default. ...");
        raw = DEV_DEFAULT_KEY;
    }
    return sha256(raw);
}
```

**prod / production profile 下缺失主密钥直接启动失败**，其他 profile 才回落到 `DEV_DEFAULT_KEY` 并打 warn。换密钥会让已有密文全部解不开——所以这个值一旦上线就该进密钥管理，而不是 `.env`。

**Memory Store** 是「带版本的文档库」，与控制面共享。`MemoryStoreService` 管 store 与 document 两层，写文档时把 `headVersion` 加一并留一条版本记录：

```java
int nextVersion = memory.getHeadVersion() + 1;
memory.setHeadVersion(nextVersion);
```

数据面拿到的不是直接表访问，而是 `ControlPlaneClient.memoryDocuments(session, store)` 返回的一个 `MemoryDocumentStore` 视图：

```java
public interface MemoryDocumentStore {
    List<MemoryDto> list();
    MemoryDto get(String path);
    void put(String path, String content, Integer expectedVersion);
    void delete(String path);
}
```

`expectedVersion` 是乐观并发的入口：传了就必须匹配，否则冲突。这和 [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md) 里 `BaseStore.putIfVersion` 是同一套思路——**服务层把「谁的版本更新」交给存储判断，而不是靠进程内锁**。

挂载进 agent 的三条线：`MemoryMountService`（把 store 挂成可读写目录，并用 `ManagedMemoryTools` 暴露工具）、`VaultCredentialResolver`（按 vault id 解密成运行时凭据）、`SessionResourceMountService`（把 workspace 资源投影进沙箱）。

## Catalog And Agent Build

会话里没有「agent 对象」，只有**版本快照 + 每次 turn 现搭**。这条链上四个类分工：

- `AgentDefinition` / `AgentSpecCodec`：定义与序列化；
- `AgentVersionSnapshot`：某一版的不可变快照；
- `AgentOverrideMerger`：会话级覆盖（`merge(current, patch)`，浅合并、patch 优先）；
- `HarnessAgentBuildService`：按 `SessionAgentBuildSpec` 建出 `HarnessAgent` 并按会话缓存。

`HarnessAgentBuildService` 的类注释里有两句是排障关键：

```java
/**
 * <p>Managed session turns build exclusively from the control-plane ({@code aistiod}) session
 * resolve payload — {@code agentSnapshot}, {@code workspacePath}, and {@code definitionFiles}.
 * There is no JPA catalog fallback; resolve must succeed with a non-empty snapshot.
 *
 * <p>Built agents, mutable workspaces, and staged definitions are isolated per session. Task
 * attempts additionally fence cached credentials by attempt and generation.
 */
```

- **每次 turn 都从快照重建**，不是复用上一轮的对象。所以改了 agent 定义后，下一轮就生效，不需要重启会话——但反过来说，**运行中的 turn 不会中途换定义**。
- **缓存按会话隔离**，实例 id 前缀 `dpa-`；凭据缓存在 attempt 维度再 fence 一次，防止旧 attempt 的凭据被新 attempt 用到。
- 建出来的 agent 会额外挂一个协作 MCP，名字是 `aistio-collaboration`——这是 agent 与控制面 Team 协作的通道，不是业务工具。

## Auth And Security

三套凭证，各管一段：

| 凭证 | 谁用 | 在哪校验 | 失误后果 |
| :--- | :--- | :--- | :--- |
| JWT（HS256，`BUILDER_JWT_SECRET`） | 控制台 / 用户 API | 目标平面 | 401 |
| Internal token（`BUILDER_INTERNAL_TOKEN`） | 平面间调用 | `InternalTokenAuthFilter` | 401；且启动期 `InternalTokenStartupValidator` 直接失败 |
| Environment key（`X-Builder-Environment-Key`） | 外部应用调用 `/invoke/v1/**` | 数据面 `EnvironmentKeyAuthFilter` → 控制面 `verifyEnvironmentKey` | 401 |

两条工程约定：

- **启动期比运行期更严**。`InternalTokenStartupValidator` 在非 `dev` profile 下遇到缺失或已知默认值（`dev-internal-token`、`changeme` 等）**直接拒绝启动**。这类「配置漏了会静默降权」的开关，放在启动期才是对的。
- **网关不做鉴权，但做剥离**。它把客户端可能伪造的内部头删掉，剩下的交给目标平面判断。这样既保住了「网关无业务逻辑」，又不会让伪造头穿透。

## Doc-Site Calibration

官方 50 页文档描述的是一个完整产品；本仓库 Java 代码只是它的**运行面**。把名词和代码对上，比逐页读文档省时间：

| 文档站概念 | 本仓库落点 | 说明 |
| :--- | :--- | :--- |
| Managed / External / Hosted 三类 Agent | 只有 `managed` 在 Java | External 靠 SDK 自注册、Hosted 靠 Runtime Host daemon，二者在 Go 与独立组件 |
| Issue / Comment / Artifact / Approval | **Java 无实体** | 控制面（Go）建模；Java 只在 `HitlTicket` / `ManagedTurnContext` 里留 `agentTaskId`、`attemptId`、`approvalId` 等 fence 字段 |
| AgentTask / Attempt | 无实体，有 fence | `HitlDecisionFence.attemptId` + `dispatchGeneration` 是它与 Java 的唯一接触点 |
| Team / Workflow / Run / Node | **Java 无实体** | 控制面编排；Java 侧看到的是「同一个 session 被别的平面唤醒」 |
| Endpoint / Automation / Inbox | **Java 无实体** | 分别由控制面 `/invoke/v1/**`、cron fire、控制面投递实现 |
| Session | 有，但**一段前缀两个主人** | 生命周期归控制面，`events` / `hands-stats` 归数据面 |
| Environment | 有（4 种 type） | `local` / `sandbox` / `remote` / `self_hosted`；文档只重点讲前三种 |
| Vault / Memory | 有 | Java 有 CRUD 与加密/版本；文档强调「绑定到 Agent」，源码里是 `vaultIds` / `memoryStoreIds` 两个列表 |
| 「正式版本尚未发布」 | 与源码一致 | 首页标注「此为预览文档」，v2.0.5 里 service 仍是 preview 状态 |
| 4 个平面 | 与源码一致 | Gateway / Control / Dataplane / Scheduler，端口 18080 / 8081 / 8082 / 8083 |

还有一条文档不会写、但读代码必须先知道的：**这个目录混了四种语言与产物**（Java、Go、Vue、Helm），`mvn install` 只覆盖 Java 那 172 个类。整体跑起来要用 `agentscope-service/scripts/dev-up.sh`（本地拉起 PostgreSQL 与四个 Java 进程）或 `agentscope-service/docker-compose.yml`（`db` / `control` / `data` / `scheduler` / `gateway` 五个服务，各带 healthcheck），生产走 `helm/`。

## When To Use It

判断要不要上服务层，看四个条件，命中两个以上就值得：

1. **任务时间尺度超过一次 HTTP 请求**——需要「关掉页面还在跑」「明天回来看结果」。
2. **需要人在环**——工具执行前要审批，且审批人可能在另一台设备、另一个副本。
3. **需要多副本**——单机 harness 已经够用的话，租约、票据、工作队列都是净成本。
4. **需要审计与回放**——事件有 `seq`、可重放、可镜像到控制面。

反过来，如果只是「一问一答 + 几个工具」，直接用 `HarnessAgent.call()` 就够了；引入 service 等于同时引入四个进程、一个 PostgreSQL 和一个 Go 控制面。

## Links

- [`Session.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)：会话事件目录、`AgentStateStore` 与 harness 侧的会话恢复
- [`HarnessAgent.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/HarnessAgent.md)：数据面每次 turn 现搭的那个对象
- [`Sandbox.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Sandbox.md)：`Sandbox` SPI 与 acquire 链，服务层 hands 建立在它之上
- [`Workspace.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md)：`BaseStore` 版本语义与工作区投影
- [`Middleware.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Middleware.md)：`ToolConfirmationMiddleware` 挂在哪个 hook 上
- [`AgentScopeJava.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)：子系统总览与阅读顺序

## References

- AgentScope Java v2.0.5 源码：`agentscope-service/service-common/`（`SessionEventLog`、`SessionStatuses`、`CoordinationStore`、`VaultService`、`VaultCrypto`、`MemoryStoreService`）
- AgentScope Java v2.0.5 源码：`agentscope-service/service-dataplane/`（`SessionTurnRunner`、`TurnLeaseService`、`HandsLeaseService`、`ControlPlaneClient`、`DataSessionApiController`、`web/catalog/HarnessAgentBuildService`）
- AgentScope Java v2.0.5 源码：`agentscope-service/service-gateway/src/main/resources/application.yml`、`service-scheduler/`、`aistio/`
- AgentScope Service 文档：<https://java.agentscope.io/v2/zh/service/index>
- AgentScope Service 部署：<https://java.agentscope.io/v2/zh/service/kubernetes>

## Introduction

AgentScope Java 的持久化是**两层，各管一件事**，不要把它们混成「一个会话日志」：

- **状态层（可覆盖写）**：`AgentStateStore` 保存「跑完这一轮之后是什么样」——消息上下文、工具激活组、权限上下文、任务状态。地址是 `(userId, sessionId, key)`，写入是覆盖；支持版本的后端再叠一层乐观锁（CAS）防丢更新。
- **历史层（append-only）**：`TranscriptStore` / 工作区 JSONL 保存「发生过什么」——只追加、按序号排、永不就地改写。多副本写入靠「不可变段」互不覆盖。

这两层之上还有**会话编排**，但落地形态分两种：harness 层没有会话对象（订阅即执行），托管服务层（`agentscope-service`）把会话做成「一行会话记录 + 一条 append-only 事件流」（`SessionEventLog`）。文档站写的 `AgentSession` / `agent.session(ctx)` 在本版**不存在**，逐项对应关系见 [Session API](#session-api)。

本分册核对自本地 `v2.0.4`：`agentscope-core/.../state/`（SPI + 两个内置实现）、`agentscope-harness/.../agent/{transcript,memory/session,gateway,workspace}/`、各 `agentscope-extensions-*` 的 `state/` 子包、`agentscope-service/.../persistence/jpa/`。

> [!NOTE]
> 官方文档站另有一套「会话日志」对象模型。**`WorkspaceSessionLogStore` / `JournalSessionLog` / `AtomicSessionStorage` / `SessionMigration` / `SessionLogExporter` / `SessionRecorder` / `SessionEventCodecRegistry` / `SessionKey` 在 v2.0.4 全仓零命中**——`agentscope-core` 下没有 `session/` 包，这批类请当**设计意图**读，对象布局对照见文末 [Appendix: Object Layout](#appendix-object-layout-doc-site-model)。
>
> 但「会话事件流」这件事本身**是落地的**，只是不在 harness 而在服务层：`agentscope-service/.../managed/` 下有 `ManagedSessionDto`、`SessionEventLog`、`SessionEventTypes`、`SessionTurnRunner`、`DataSessionService`，对外是 `DataSessionApiController` 的 REST + SSE。**别把「文档站的对象布局未落地」误读成「会话编排没有实现」**。另外 `SessionFreshnessEvaluator` 与 `ChatUiChannel` 都在 `agentscope-harness` 主源码里，不是示例模块的私有类。

文档站说法与源码落点速查：

| 文档站说法 | v2.0.4 的落点 |
| :--- | :--- |
| `HarnessAgent` 默认用 `WorkspaceSessionLogStore`，日志跟随 Workspace | 默认是 `JsonFileAgentStateStore`，根在 `~/.agentscope/state/<agentId>/`，**故意放在 Workspace 之外**（状态是恢复 Workspace 的前提，不能与工作区数据相互纠缠）；`agentscope.state.home` 系统属性可改根。直接构建 `ReActAgent` 而不给 store 则完全不落盘 |
| 日志按 `commits` / `blobs` / `exports` / `inbox` 四类对象保存 | 状态按键存 `key.json` / `key.jsonl`；历史存不可变段 `{seqStart}-{seqEnd}-{writerId}.jsonl`，或工作区里的 `agents/{agentId}/sessions/*.jsonl` |
| 原子性与序号靠 `JournalSessionLog` + `AtomicSessionStorage`，Windows 落 `journal.sqlite3` | 原子性来自后端自身：文件用 `tmp` + `ATOMIC_MOVE`，数据库 / Redis / Mongo 用版本 CAS。**全仓没有 `journal.sqlite3` 这类路径**；想用 SQLite 得走 JDBC 方言（`SqliteDialect`）或示例里的 `SqliteBaseStore` |
| 存储层自带写入租约、旧写入者隔离 | **harness 层没有**：靠 `SessionTurnGate`（进程内 turn 互斥）与 `AgentStateStore#saveIfVersion`（写冲突检测）分担。**托管服务层有**：`TurnLeaseService` 在 `CoordinationStore` 上取 TTL 租约（`builder.coord.turn-lease-ttl-seconds`，默认 90 秒、下限 15 秒）并心跳续期，只互斥同一会话的并发 turn，不做粘性路由 |

## Storage Backends

### AgentStateStore

存储地址只有三段：`(userId, sessionId, key)`。`userId` 可为 `null`，代表匿名 / 单租户调用，所有匿名会话归入同一命名空间；`sessionId` 必须非空。**实现自己决定怎么把三元组拼成物理 key**（文件路径、Redis 前缀、SQL 列），调用方不要手动拼接。

接口里最关键的成员（`state/AgentStateStore.java`，成员摘录，省略 javadoc 与 `getVersioned`）：

```java
    /** Sentinel version for backends that do not support optimistic concurrency. */
    long UNVERSIONED = -1L;

    void save(String userId, String sessionId, String key, State value);

    default boolean supportsVersioning() {
        return false;
    }

    default long saveIfVersion(
            String userId, String sessionId, String key, State value, long expectedVersion) {
        save(userId, sessionId, key, value);
        return UNVERSIONED;
    }
```

`saveIfVersion` 的三种语义直接决定调用方怎么用：

| `expectedVersion` | 含义 |
| :--- | :--- |
| `0` | create-if-absent：不存在则建（写成版本 1）；已存在但版本仍是 0（如迁移补出来的行）也算满足，只有版本非 0 时才失败 |
| `UNVERSIONED`（-1） | 无条件覆盖，等同 `save`；版本化后端会返回**本次写入**分配到的版本 |
| 其他值 | 仅当存量版本等于它才写；否则返回 `UNVERSIONED` 且**不写** |

默认实现把 `supportsVersioning()` 返回 `false`、`saveIfVersion` 退化成 `save` 并回 `UNVERSIONED`——即**不支持版本的后端保持 2.0 之前的 last-writer-wins**。

实现分布（core 的 `state/` 包 + 各扩展模块）：

| 后端 | 类 | 版本 CAS |
| :--- | :--- | :--- |
| 内存 | `InMemoryAgentStateStore`（core） | 支持 |
| 本地 JSON 文件 | `JsonFileAgentStateStore`（core） | **不支持**（走默认 `save`） |
| Redis | `RedisAgentStateStore` / `JedisAgentStateStore` / `RedissonAgentStateStore` | 支持（经 Lua 脚本在服务端比较 + 写） |
| JDBC（通用） | `JdbcAgentStateStore` | 支持 |
| MySQL | `MysqlAgentStateStore` | 支持（`saveIfVersion(0)` 先 insert，撞唯一键再转条件更新） |
| PostgreSQL | `PostgresAgentStateStore` | 支持 |
| MongoDB | `MongoAgentStateStore` | 支持（`0` 版本同样按 insert + 重复键回退） |
| 对象存储 | `CosAgentStateStore` / `OssAgentStateStore` | **不支持**（未覆写版本方法） |
| JPA（Service） | `JpaAgentStateStore`（`service-common/.../persistence/jpa/`） | **不支持**（`getVersioned` 固定回 `UNVERSIONED`） |

选型后果要说清：**在不支持版本的后端上 `ConflictPolicy` 不会生效**——根本不会产生 CAS 冲突，写就是覆盖。多副本共享同一会话时，「版本化后端 + `FAIL`」与「网关层 `SessionTurnGate`」至少要有一样，否则并发 turn 会静默互相覆盖。

### State Write Path And Conflicts

`ReActAgent` 为每个 slot 维护一本账：`slotVersions`，键是 `userId`（匿名时为 `__anon__`）与 `sessionId` 拼出的内部串，值是「我上次写到第几版」。`stateCache` 则是同 slot 的状态缓存。

载入（`loadOrCreateAgentStateForSlot`）三级回退：先 `getVersioned(... "agent_state" ...)`；没有则用 `LegacyStateLoader` 读 v1 遗留键（`memory_messages` + `toolkit_activeGroups`），当作版本 0；再没有就构造全新状态。版本化后端返回 `0`，非版本化后端返回 `UNVERSIONED`——这个区别决定了后续走 CAS 还是直接覆盖。

写入（`saveStateToSession` → `persistAgentStateCas`，跑在 `Schedulers.boundedElastic()` 上）：CAS 成功就把新版本记回 `slotVersions`；失败则 `stateConflictCount` 加一，再按 `conflictPolicy` 处理。三条策略的语义（`state/ConflictPolicy.java`，完整枚举）：

```java
public enum ConflictPolicy {
    /** Unconditional overwrite (default; preserves legacy last-writer-wins semantics). */
    OVERWRITE,

    /** Fail the save and surface {@link ConcurrentSessionModificationException}. */
    FAIL,

    /**
     * Reload the latest baseline, append this turn's newly added messages, and retry CAS.
     * Opt-in only — not safe for compaction / summary turns that rewrite history.
     */
    APPEND_MERGE
}
```

- `OVERWRITE`（默认）：冲突后改用 `saveIfVersion(..., UNVERSIONED)` 无条件重写一次，仍不行再退回 `save`，并打 warn 日志。
- `FAIL`：直接抛 `ConcurrentSessionModificationException(userId, sessionId, "agent_state", expectedVersion)`，不写。分布式部署推荐这一档。
- `APPEND_MERGE`：先 `getVersioned` 拿到最新基线，用 `loadedContextSize` 切出**本轮新增**的那段消息追加到基线，换掉权限上下文，再带 `latest.version()` 重试 CAS；重试仍失败就抛异常。它只适合普通对话轮——压缩 / 摘要轮是改写历史而不是追加，用它会把上下文拼坏。

关机时另有一条保存路径：`shutdownManager.bindStateSaver(...)` 落盘用的是**被中断请求绑定的那个** `AgentState`（而不是实例上「最后活跃」的 `CallExecution`，并发下那个是错的），并明确写了冲突时只记日志、不覆盖：

```java
                    // On CAS conflict the session was taken over elsewhere — log and skip
                    // overwrite.
```

> [!WARNING]
> CAS 发生在 turn 末尾——回复可能已经流式吐给用户、工具副作用可能已经发生。所以三条策略都**回滚不了**这些既成事实，它们只决定「这次状态写不写、怎么合并」。要真正避免重复劳动，靠的是执行前的 turn 互斥（`SessionTurnGate`），不是存储冲突策略。

### Physical Layout And Atomic Writes

`JsonFileAgentStateStore` 的磁盘布局（类注释原文）：

```text
<root>/
  __anon__/                       ← anonymous (userId == null) sessions
    <safe(sessionId)>/
      agent_state.json
      memory_messages.jsonl
      memory_messages.hash
  <safe(userId)>/                ← per-user sessions
    <safe(sessionId)>/
      agent_state.json
      ...
```

- 默认根 `~/.agentscope/state`；`HarnessAgent` 再套一层 `<agentId>`，于是状态与工作区彻底分离。
- `safe(...)`：匹配 `^[a-zA-Z0-9_\-.]+$` 就原样用，否则 Base64URL（无 padding）编码——所以目录名不一定是能直接读的原始 ID。
- 单值状态写 `key.json`，先写 `key.json.tmp` 再原子替换；写入编码器把非法 UTF-8 替换成 U+FFFD 而不是抛异常。
- 列表状态写 `key.jsonl` + `key.hash`：`ListHashUtil.needsFullRewrite(...)` 判定是「整体重写」还是「只追加尾部新元素」，内容没变就整段跳过不写。**列表状态的增量落盘就发生在这里**，不是每次全量刷。
- 删除会话 = 递归删目录；`clearAllSessions()` 遍历所有用户目录清空，返回删除的会话数。

```java
        Files.move(tmp, file, StandardCopyOption.ATOMIC_MOVE, StandardCopyOption.REPLACE_EXISTING);
```

文件路径锁**不承担状态一致性**。`WorkspaceManager` 的字段注释写得很直接：

```java
     * <p>This is an in-process lock only. Workspace file RMW paths here are last-writer-wins
     * across replicas — {@code WorkspaceManager} does not perform server-side CAS. True
     * optimistic concurrency lives on {@code BaseStore#putIfVersion} and
     * {@code AgentStateStore#saveIfVersion}, not on these path locks.
```

跨副本的组合只有三种，选之前先想清楚要哪种失败方式：

| 组合 | 实际行为 |
| :--- | :--- |
| 无版本后端（JsonFile / COS / OSS / JPA）+ 多副本 | 写即覆盖，后写赢，没有任何告警 |
| 版本后端 + `OVERWRITE` | 能检测到冲突，但最终仍覆盖（默认值，只留 warn 日志） |
| 版本后端 + `FAIL` + `SessionTurnGate` | 冲突变成异常交给上层；turn 层直接挡住并发执行 |

`SessionTurnGate`（`harness/agent/gateway/SessionTurnGate.java`）按 key 做 turn 级互斥：`acquire` 返回必须关闭的 lease，`isRunning` 供 `WakeupDispatcher` 跳过已在跑的会话。实现分进程内的 `LocalSessionTurnGate`（公平信号量）与控制面托管锁；**用分布式 gate 时官方建议把 `conflictPolicy` 设为 `FAIL`**，让并发写暴露成错误而不是静默覆盖。拿不到槽位抛 `TurnBusyException`。

备份口径也跟着存储形态走：JsonFile 就是整目录拷 `<root>/<user>/<session>/`，拷之前先停下写入；对象存储 / 数据库走各自的一致性备份，没有额外的 WAL 层可依赖。

### Storage Composition (DistributedStore)

`HarnessAgent.Builder.distributedStore(DistributedStore)` 一次注入四件套：`agentStateStore()`、`baseStore()`（工作区文件 KV）、`sandboxSnapshotSpec()`、`sandboxExecutionGuard()`。实现由扩展模块提供（Cos / Jdbc / Mongo / Oss / Redis 各有 `*DistributedStore`），可以混搭——例如状态与文件放 MySQL、沙箱锁与快照放 Redis。显式 `.stateStore(...)` / `.filesystem(...)` 优先于 `distributedStore` 里对应的那件。

两个容易踩的坑：

1. **状态存储与工作区是两套东西**。`baseStore` 管工作区文件 KV（`putIfVersion` 默认返回 `false`，逐后端差异与「COS / OSS 其实不是原子实现」见 [工作区分册 Store Concurrency](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md?id=store-concurrency-basestore)），`AgentStateStore` 管 agent 状态；只配 `filesystem(...)` 不会让状态持久化，反过来也一样。
2. **`HarnessAgent` 会在构建期拦「本地状态 + 分布式文件系统」的组合**：`filesystem(RemoteFilesystemSpec)` 配 `JsonFileAgentStateStore` / `InMemoryAgentStateStore` 直接抛 `IllegalStateException`，报错原文就是让你改配分布式 `AgentStateStore`；沙箱模式下用本地 store 只打 warn——否则沙箱状态活不过 JVM 重启，也不能跨实例共享。

## Compat Session Tree

`agents/<agentId>/sessions/` 下另有一套**兼容消息视图**（pi-mono 启发的 JSONL 会话树），与状态层并存，专门给人看和给工具 grep：

```text
agents/{agentId}/sessions/{sessionId}.jsonl        — LLM 上下文（会被压缩）
agents/{agentId}/sessions/{sessionId}.log.jsonl    — 完整历史（append-only，永不压缩，可 grep）
```

`SessionTree` 管这棵 append-only 树，`SessionEntry` 是 `sealed` 抽象类，只允许五个 `final` 子类：`MessageEntry`（对话消息）、`ToolUseEntry` / `ToolResultEntry`（结构化调用与结果，按 `toolCallId` 配对）、`CompactionEntry`（压缩事件标记，非破坏性）、`SummaryEntry`（压缩摘要）；每条按 `id` / `parentId` 连成树，`sessions.json` 是索引。`SessionTranscriptWriter` 在 turn 边界写盘，独立于 memory flush——**transcript 的完整性不该依赖 memory-flush 触发器**。

跨副本或对象存储场景走 `TranscriptStore`：写的是**不可变段**，绝不就地改写共享对象，所以并发写者不会互相覆盖（`transcript/TranscriptStore.java`，键布局原文）：

```text
{tenant}/{agentId}/{sessionId}/events/{seqStart}-{seqEnd}-{writerId}.jsonl
```

两个实现：

- `FilesystemTranscriptStore`（本地 / NAS）：建段用 `CREATE_NEW`，注释写明「never overwrite another writer's segment」，同名段直接失败而不是覆盖；`compact()` 把多段合成一个 `compacted` 段再删旧段，只做合并、不改内容。
- `ObjectStoreTranscriptStore`（S3 / OSS / NAS，经 `AbstractFilesystem`）：每次 flush 传新 key，已有对象永不重写。legacy 的「整文件镜像」是 O(N²) 上传 + last-writer-wins，不要用。

`SessionFreshnessEvaluator` 决定会话该不该重置：默认**每日 4 点重置 + 空闲 2 小时超时**（`isStale(Instant lastActivityAt)`，时区取系统默认），两个策略可分别配置，任一条命中即判 stale。

## Session API

文档站把会话入口写成 `agent.session(ctx)` → `AgentSession`。**v2.0.4 没有这个类**，同一需求被拆成两条路径，读文档站之前先分清落在哪一层：

| 层 | 拿到的是什么 | 入口 | 边界 |
| :--- | :--- | :--- | :--- |
| harness（进程内嵌入） | 一次订阅，没有会话对象 | `agent.call(...)` / `agent.streamEvents(...)` | 跑一轮、流式看、`interrupt` 停；进程退出后没人接着跑 |
| service（托管会话，`agentscope-service`） | 一行会话记录 + 一条 append-only 事件流 | `POST /api/sessions/{id}/events` | 跨请求提交、SSE 观察、待答确认、定向中断、跨副本互斥 |

判据只有一条：**要跨请求、跨副本、跨进程重启还能接着做，就必须落 service 层**；只是在进程里跑一次对话，harness 那套更省事。

### Doc-Site Shape

> 下面这段取自文档站，源码中没有同名实现，留作语义参照——尤其「`await` 只观察不取消」「`resume` 只能续最新的未完成任务」「同一会话只能选一套执行方式」这三条，在 service 层都能找到真正的落点。

```java
var session = agent.session(ctx);

// 提交：先持久保存输入再安排执行；requestId 是业务幂等键
var task = session.submit("request-001", "比较方案 A 和方案 B。");
System.out.println(task.turnId());        // 排队时 runId 可能尚未分配

// 观察：完成 / 挂起 / 中断 / 失败后返回
var outcome = session.await(task).block();
System.out.println(outcome.status());

// 读取完整对话（含已被压缩出模型上下文的消息）
session.transcript().messages().forEach(m -> System.out.println(m.getTextContent()));

// 执行中调整当前任务
session.steer(task, "重点比较运维成本。");

// 只存参考资料，不单独启动任务
session.inject("补充材料：团队只有两名运维人员。");

// 待办与答复
session.pending().forEach((requestId, request) ->
        System.out.println(requestId + " " + request.data().get("kind")));
session.respond("external-request-id", "部署在自建 Kubernetes 集群。");
session.respond(requestId, true);
session.respond(requestId, SessionAnswer.reject("原因"));
session.respond(Map.of(id1, ans1, id2, ans2));

// 中断与续做
session.interrupt();                       // 或 session.interrupt(runId)
var stopped = session.await(task).block();
if ("interrupted".equals(stopped.status())) {
    var continued = session.resume(stopped.turnId());
}

// 重启后重建
session.start();

// 核对结果未知的工具
session.inspect().uncertainToolCalls();
agent.reconcileToolOutcomes(ctx, Map.of(result.getId(), result), "已核对订单系统记录");
```

这三条语义值得单独记住（下面两节会分别指出它们在源码里的落点）：

- **`await` 只负责观察**：取消对 `await` 的订阅不会取消后台任务。
- **`resume` 只能续最新的未完成任务**：已完成 / 取消的不能 resume，有待答交互时应先 `respond`；恢复用的是 checkpoint——不还原 Java 线程、网络请求或工具内部执行进度，也不回滚工具已产生的外部效果。
- **同一会话只能选一套执行方式**：直接 `call` / `streamEvents`，或交给会话入口调度。已提交任务的进度改用日志观察，此时再调 `streamEvents` 会启动另一次执行。

### Harness In-Process

harness 侧没有「提交 / await」抽象，一次执行就是一次订阅：

```java
// 订阅即执行：没有提交步骤，也没有可 await 的句柄
Flux<AgentEvent> events = agent.streamEvents("比较方案 A 和方案 B。", ctx);
```

四个差别要记住：

- **中断直接作用于运行实例**：`agent.interrupt()`，多会话并存时用带 `RuntimeContext` 的重载定位到具体那个。
- **没有任务队列**：进程退出后不会有东西把未完成的 turn 重新调度起来；能恢复的只有状态（见 [Storage Backends](#storage-backends)）和 transcript。
- **并发不挡**：同一 `(userId, sessionId)` 的并发 turn 得靠 `SessionTurnGate` 或调用方自己互斥。
- **文档站那几个方法都没有对应物**：`submit` / `await` / `steer` / `inject` / `pending` / `respond` / `resume` / `start` / `inspect` 在 harness 层一律不存在；其中 `steer`（执行中改指令）全仓零命中，本版只能中断后重发。

### Service-Managed Sessions

托管层把会话做成「一行记录 + 一条事件流」。记录侧是 `ManagedSessionDto`（`id` / `ownerId` / `agentId` / `agentVersion` / `externalKey` / `status` / `stopReason` / `createdAt` / `updatedAt` / `archivedAt` 等），状态取值来自 `SessionStatuses`：`CREATED`、`RUNNING`、`IDLE`、`RESCHEDULED`、`REQUIRES_ACTION`、`TERMINATED`、`ARCHIVED`。**`REQUIRES_ACTION` 就是「在等用户答复」**，`stopReason` 记录为什么停。

REST 入口（`DataSessionApiController`，前缀 `/api/sessions`）：

| 方法 | 路径 | 作用 |
| :--- | :--- | :--- |
| `POST` | `/{id}/events` | 追加**入站事件**，一次可多条，返回已落库的事件 |
| `GET` | `/{id}/events?after=&types=` | 按 seq 游标续读，可只取指定类型 |
| `GET` | `/{id}/events/stream` | SSE 推送，语义同上，但走订阅 |
| `DELETE` | `/{id}/events` | 清空 transcript；只有内部调用才连带释放进程内运行时 |

入站事件只有三种（`PostEventsRequest` 里是 `InboundEvent(String type, Map payload)`，其它 type 直接 400）：

| type | 关键 payload | 服务端动作 |
| :--- | :--- | :--- |
| `user.message` | 消息载荷 | 异步跑一个 turn（`sessionService.runTurn(...)`）；**事件只在 turn 被接纳后才落库**，中途被团队唤醒打断的消息不会写进 transcript |
| `user.interrupt` | 可选 `run_id` | 带 `run_id` 走 `interruptRun(...)` 只停那次执行；不带则停整个会话并把状态置 `IDLE` |
| `user.tool_confirmation` | `tool_use_id`、`allow`、`denyMessage` | 交 `ToolConfirmationCoordinator.resolvePersonal(...)`；票不存在回 404，已过期或已决回 409，`IDEMPOTENT` 算成功 |

文档站那张 API 表在托管层的对应关系：

| 文档站 | 托管层等价物 |
| :--- | :--- |
| `session.submit(requestId, text)` | `POST /events` 发 `user.message`。提交幂等键没有直接对应物，最接近的是 `appendIdempotent` 允许调用方给稳定 `eventId` 重放不重复落库 |
| `session.await(task)` | `GET /events/stream` 观察 + `session.status_*` 事件；HTTP 断开不等于任务取消 |
| `session.transcript()` | `GET /events`，`agent.message` 等持久事件本身就是 transcript |
| `session.pending()` | 状态 `REQUIRES_ACTION` + `session.requires_action` 事件；待答工具由 `persistSuspendedToolUses` 落盘 |
| `session.respond(...)` | 发 `user.tool_confirmation`，答复经 `resumeWithToolResults(...)` 接着跑 |
| `session.interrupt()` / `interrupt(runId)` | 发 `user.interrupt`（不带 / 带 `run_id`） |
| `session.resume(turnId)` | 没有；待答场景用 `respond` 续，其它情况只能新发 `user.message` |
| `session.steer` / `inject` / `start` / `inspect` | 没有等价物 |

**并发互斥在这一层才真正落地**：`TurnLeaseService` 在 `CoordinationStore` 上取 TTL 租约（`builder.coord.turn-lease-ttl-seconds`，默认 90 秒，代码把下限压在 15 秒），独立心跳线程续期，顺带消费跨副本的中断票据。类注释写明它**不做会话粘性路由**，只互斥同一会话的并发 turn——正好补上 harness 层 `SessionTurnGate` 只管单进程的缺口。

## Identity Model

![会话日志 · 身份与 seq 轴](img/session-log-axis.svg)

图读法：上半张是身份三层——turn 描述「一件任务」，run 描述「一次执行」，所以刷新页面、steer 都不换 turn 与 run，只有中断续做、挂起后继续才新起 run。中间那条 seq 轴是整层基础设施的坐标：排序、续读、回放、fork 共用它，而 `eventId` 只负责去重。下半张三个出口对应三种使用方式：恢复（`AgentSession`）、分支与导出（`SessionMigration` / `SessionLogExporter`）、观察（`log().scan` / transcript / Service SSE）——它们读同一份日志，但恢复与导出对执行状态的前置条件不同。

> [!NOTE]
> 这张图按文档站的三个出口画的。本版真实存在的是「观察」与「恢复」两条：观察走 transcript 或 Service 的 `GET /events/stream`，恢复走 `AgentStateStore` 载入；「分支与导出」对应的 API 未落地（见 [Migration, Branch And Export](#migration-branch-and-export)）。图里的 turn / run 分层仍是有效的心智模型，只是 `turnId` 在本版没有独立字段。

session / turn / run 三层身份，官方文档用一张表说得最清楚：

| 用户操作或执行状态 | turnId | runId |
| :--- | :--- | :--- |
| 提交比较任务，Agent 开始推理并查询资料 | T1 | R1 |
| 刷新页面，恢复消息和工具卡片 | T1 | 仍是 R1 |
| 补充「重点比较成本」（steer） | T1 | 仍是 R1 |
| 中断任务，之后点击继续 | T1 | R1 结束，新建 R2 |
| Agent 挂起等待确认，用户答复后继续 | T1 | R2 结束，新建 R3 |
| 完成后提交另一项任务 | 新建 T2 | 新建 R4 |

`sessionId` 始终是 S1。**四个 ID 不要混用**：提交请求的幂等 key（`requestId`）、HITL 的 `requestId`、工具调用 ID、事件 `eventId` 分别用于防重复提交、回答待办、关联工具结果、去重事件。

落到源码，这几个 ID 的载体都不一样：提交侧的幂等键没有对等字段（最接近的是 `appendIdempotent` 的稳定 `eventId`）；HITL 的 requestId 落在 `user.tool_confirmation` 的 `tool_use_id`；工具调用与结果靠同一个 `tool_use_id` 配对；事件 ID 就是 `SessionEventDto.id`。**`turnId` 没有独立字段**——turn 在服务层是「一次 `runTurn` 调用」，run 的执行身份来自 `session.run_started` 载荷，定向中断则用 `user.interrupt` 里的 `run_id`。

## Event Structure And Reading

服务层的持久事件就是一条记录（`SessionEventDto`，完整定义）：

```java
public record SessionEventDto(
        String id,
        String sessionId,
        long seq,
        String type,
        Map<String, Object> payload,
        Long processedAt,
        long createdAt) {}
```

落到表上是 `SessionEventEntity`：`event_id` 唯一，`(session_id, seq)` 唯一，载荷存 `payload_json`（TEXT），另有 `processed_at` 标记处理时间（未处理为 null）。

**与文档站字段表逐项对照，别照抄**：

| 文档站字段 | 本版实际 |
| :--- | :--- |
| `schemaVersion` | 无 |
| `eventId` | 叫 `id`；`appendIdempotent` 允许调用方预先分配，用于重放对齐 |
| `seq` | 有，由 `SessionEventLog` 在唯一约束上重试分配 |
| `occurredAt` | 拆成 `createdAt`（写入时间）与 `processedAt`（处理时间），排序仍只看 `seq` |
| `turnId` / `executionRunId` | 无独立字段；run 身份来自 `session.run_started` 载荷与 `user.interrupt` 的 `run_id` |
| `payloadJson` / `data()` | 表里是 `payload_json`，API 层已解析成 `payload` Map |
| `required` | 无；类型是一组编译期常量，没有「未知类型阻止恢复」这套校验 |

读取与续读：

- `list(sessionId, types)` 取全量；`listAfter(sessionId, afterSeq, types)` 做游标续读，语义是「严格大于 `afterSeq`」。
- `subscribe(sessionId, afterSeq)` 供 SSE 使用：**通知只当信号，数据永远从持久 seq 游标读**。所以任何副本写的事件都不会漏，通知丢了只影响时延。
- 追加靠 `append(...)`，在 `(session_id, seq)` 冲突时重试，每轮独立事务、最多 16 次——控制面与数据面因此能并发追加同一条会话。
- `appendIdempotent(..., eventId)` 供跨面可靠投递：重放返回已存在的事件并重新镜像，不重复写 transcript。
- `deleteBySessionId` 只清事件、会话继续跑（用户清空 transcript）；`purgeDeletedSession` 才是会话真删后的收尾。
- `SessionEventMirror` 把事件尽力同步给控制面（数据面的实现是 `ControlPlaneSessionEventMirror`），失败不回滚本地 append。

这些调用是阻塞 JDBC，在 WebFlux handler 里要 `Mono.fromCallable(...).subscribeOn(Schedulers.boundedElastic())` 包一层——`DataSessionApiController` 自己也是这么写的。

### Event Catalog

类型名是一组**点号分隔**的编译期常量（`SessionEventTypes`），不在表里的字符串进不来：

| 分组 | 类型 |
| :--- | :--- |
| Agent（持久） | `session.run_started`、`agent.message`、`agent.thinking`、`agent.tool_use`、`agent.tool_result`、`agent.mcp_tool_use`、`agent.mcp_tool_result`、`agent.custom_tool_use`、`agent.thread_context_compacted` |
| 会话状态（持久） | `session.status_created`、`session.status_running`、`session.status_idle`、`session.status_rescheduled`、`session.status_terminated`、`session.status_requires_action`、`session.status_archived`、`session.updated`、`session.deleted`、`session.interrupted`、`session.requires_action`、`session.error` |
| Span（持久） | `span.model_request_start`、`span.model_request_end` |
| 入站（type 常量） | `user.message`、`user.interrupt`、`user.tool_confirmation`、`user.tool_result`、`user.custom_tool_result`、`user.define_outcome`、`system.message` |
| 仅流式（不持久） | `event_start`、`event_delta` |

入站这一组要看清白名单：`POST /events` 的 switch 只接前三个（`user.message` / `user.interrupt` / `user.tool_confirmation`），其余常量由服务内部路径写入，别指望客户端能直接投递。

`session.run_started` 的作用值得单独记：它宣告这次执行的确切 execution id，`user.interrupt` 带 `run_id` 定向取消时就靠它对齐——**没有它，就只能整会话中断**。

> [!WARNING]
> 文档站那张事件表用的是斜杠命名（`run/start`、`message/assistant`、`turn/suspended`、`compaction/end`…），在 v2.0.4 全仓零命中。按那套字符串去传 `types=` 只会拿到空列表。

记录范围是**模型适配器可见的请求与输出、工具与框架执行过程**——不含模型服务内部过程，也不会自动备份被引用的文件。原始请求和工具结果可能含业务数据，面向浏览器的接口应挑选需要展示的字段。

这里的类型与 core 侧的 `AgentEventType`（31 个枚举值）**不是同一套**：执行期事件经 `SessionEventMapper` 翻译成上表，规则分「持久 / 仅预览 / 丢弃」三类，逐条映射与 64 KB 载荷截断见 [可观测性分册 From AgentEvent To Session Events](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md?id=from-agentevent-to-session-events)。

## Migration, Branch And Export

> `SessionMigration` / `SessionLogExporter` / `SessionRecorder` / `SessionEventCodecRegistry` 在 v2.0.4 全仓零命中，**托管层也没有对应类**。下面把它们拆成「想要什么」与「本版能做什么」：能落地的给真实签名，落不了地的直接标缺，别照着文档站的调用写代码。

| 想要什么 | 文档站 API | 本版能做什么 |
| :--- | :--- | :--- |
| 同一对话身份续到同一个会话，并钉住 agent 版本 | `importBaseline(target, state, source, sourceVersion)` | 控制面的 `POST /api/internal/sessions/find-or-create`，按 `externalKey` 解析或新建并 version-pin。它承接的是「身份 → 会话」的映射，**不是状态导入** |
| 导出状态与日志位置 | `exportSnapshot(source)` / `exportState(source)` | 没有导出 API。状态自己从 `AgentStateStore` 读 `agent_state` 键，事件按 seq 游标拉（`listAfter` / SSE `?after=`）；两者要分别导出，也没有 `asOfSeq` 这种一致性锚点 |
| 用新身份从当前状态建分支 | `fork(source, destination, destinationKey, sourceReference)` | 没有分支。新会话就是新 session 行 + 新 `externalKey`；状态不会复制，分支语义得自己实现 |
| 实时导出到第三方系统 | `SessionLogExporter` + `SessionExportSink` | 没有 exporter、sink、导出进度记录，也没有框架侧的 `eventId` 去重约定。自建消费者按游标拉、自己去重 |
| 应用自定义事件并参与恢复 | `SessionRecorder` + `SessionEventCodecRegistry` | 没有。type 是编译期常量，`POST /events` 只接三种入站；业务诊断事件不要指望写进会话事件流 |

导出循环在本版只能这样写（签名都是真的，结构是最小示意）：

```java
long after = 0;
while (true) {
    var batch = eventLog.listAfter(sessionId, after, null);
    if (batch.isEmpty()) {
        break;
    }
    for (var event : batch) {
        sink.accept(event);      // 自己去重，框架不保存导出进度
        after = event.seq();
    }
}
```

文档站那三条前置条件（导出 / 分支前停源执行、核对未知工具结果、待答交互先答复）在本版仍然成立——不是因为框架会拦你，而是因为要搬的两样东西（`AgentState` 与事件流）本身不保证跨时点一致。

清空与真删别混：`deleteBySessionId` 只清 transcript、会话继续跑；`purgeDeletedSession` 才是会话删除后的收尾。

## Channel And Gateway

Channel 把消息平台适配成 Gateway 的路由模型，Gateway 负责会话管理、per-session 并发控制与多 agent 路由：

```java
ChatUiChannel chat = agent.channel(ChatUiChannel.create());   // 懒加载创建内部 gateway 并自动接线

Msg reply = chat.send(SendOptions.userId("user-1"), "你好！").block();       // 每用户一个 session
chat.send(SendOptions.of("user-1", "session-a"), "话题 A").block();          // 同用户多对话
chat.send(SendOptions.userId("user-1").withAgentId("support"), "...").block(); // 多 agent 路由
chat.send(SendOptions.userId("user-1").withAttribute("tenant", "acme"), "...").block();
```

`SendOptions` 五个工厂 / 方法：`userId(...)`、`of(userId, sessionId)`、`withAgentId(...)`、`withAttribute(...)`、`withRuntimeContext(...)`（携带完整 RuntimeContext，例如 force-sync 开关）。

RuntimeContext 合并顺序（Gateway 内）：以 caller 上下文为起点 → 若配置了 `ChannelRuntimeContextResolver` 且返回非 null 则**替换** caller base → Gateway 再覆盖身份字段（`sessionId`（`gw-…`）、`userId`、`msgContext`、`gateKey`、`outboundAddress`），冲突时以 Gateway 为准。

多 agent 场景用 `GatewayBootstrap.builder().agent("main", b -> ...)` 接线；子 Agent 暴露给用户直接交互的完整机制见 [技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md)。

### From Channel To Managed Sessions

上面这套是 harness 的进程内形态。服务化之后，同一个 `Gateway` 接口换了个实现：`SchedulerGateway` 的 `bindMainAgent` 是 **no-op**（注释原话：the scheduler runs no local agents），它把消息交给 `ChannelWorkBridge` → `ManagedSessionChannelBridge`，再用内部 token 跨平面走三步：

1. **控制面** `POST /api/internal/sessions/find-or-create`，带 `ownerId` / `agentId` / `externalKey`。`externalKey` 由 `ChannelExternalKeys.forInbound(...)` 按 `dmScope` 生成：MAIN 私聊是 `{channelId}|main`，PER_PEER 私聊与群是 `{channelId}|{peerKind}|{peerId}`——**群永远用群 peer id**，保证群和私聊不共用同一个会话槽位。
2. **数据面** `POST /api/sessions/{id}/events` 发一条 `user.message`（`payload.text`），异步起 turn，返回已落库的最高 seq。
3. **数据面** 轮询 `GET /api/sessions/{id}/events?after={最高seq}`，直到命中终态之一：`session.status_idle`、`session.status_terminated`、`session.requires_action`、`session.error`；取最后一条 `agent.message` 的文本当通道回复。没等到就回「still processing…」，节奏由 `builder.scheduler.reply-timeout-ms`（默认 120 秒）与 `builder.scheduler.poll-interval-ms`（默认 1 秒）控制。

两个边界值得记住：

- **每个通道会话同时只有一个 in-flight turn**：bridge 用的是阻塞轮询，并发度由入站消息速率自然兜住，不是靠队列。
- **控制面不在这些模块里**：本仓只有 `service-dataplane` / `service-gateway` / `service-scheduler` / `service-common`，identity、routing、持久工作接收归控制面（`SchedulerGateway` 注释原话：the control plane owns identity, routing and durable work intake），`find-or-create` 的对端要按平台侧部署去找。

## Appendix: Object Layout (Doc-Site Model)

> 放在文末是刻意的：这一套 `commits` / `blobs` / `exports` / `inbox` 在 v2.0.4 源码中**未落地**，只作设计概念对照。读完上面的 Storage Backends 与 Compat Session Tree 再看它，才有对照价值。

日志对象与输入队列按会话保存如下（**身份段用 Base64URL 编码**）：

```text
agents/s_<agent>/sessions/s_<user>/s_<session>/
  session.json                          # 会话元数据
  head.json                             # 日志头（当前 head 指针）
  commits/<batch-hash>.json             # 提交批次
  blobs/<sha256>                        # 较大载荷（内容寻址）
  exports/<sink-hash>.json              # 各导出目标的确认位置
  inbox/                                # 任务、引导、材料、回复的接收记录
    session.json
    head.json
    commits/<batch-hash>.json
```

四类对象的分工：**commits** 保存提交批次；**blobs** 保存较大载荷；**exports** 保存各导出目标的进度；**inbox** 保存任务/steer/材料/回复的接收记录，使输入在执行前也能持久保留。

⚠️ 三个容易搞错的点：

1. **这些对象不是供应用逐行解析的 JSONL**。文档站把它描述成「一次提交一批、大载荷内容寻址」的对象模型，本地与云端实现细节并未随 v2.0.4 落地；真实可读的那份是工作区的 `*.jsonl`（见 [Compat Session Tree](#compat-session-tree)）。
2. **inbox 有独立的序号**，不与执行日志的 `seq` 或 SSE cursor 混用。输入在 checkpoint 提交后才标记为已应用，消费也不会删除原接收记录。
3. **备份必须覆盖**：会话头、日志头及其可达的 commits、blobs、导出记录，**以及 inbox/ 下的日志头及其可达对象**——否则尚未执行的已接收输入会丢。

## Links

- [主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)
- [智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)
- [上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md)
- [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md)
- [服务分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Service.md)：托管会话所在的数据面、租约与 HITL
- [接入分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Channel.md)：`MsgContext` 如何折出 session key
- [AgentScope（Python 版）](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md)

## References

- [AgentScope Java 会话日志](https://java.agentscope.io/v2/zh/docs/harness/session-log)
- [AgentScope Java Channel](https://java.agentscope.io/v2/zh/docs/harness/channel)
- [AgentScope Java 上生产指南](https://java.agentscope.io/v2/zh/docs/others/going-to-production)

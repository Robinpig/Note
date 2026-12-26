> 版本基线：v2026.12.20（commit `23b5b23`）。本页事实取自本地源码 `E:/Projects/openclaw-2026.12.20`，路径相对仓库根。旧页里三条找不到出处的数字已删，理由见文末 `Corrections`。

## Introduction

这一页是 OpenClaw 的**后台工作三层底座**：子进程怎么管、任务怎么记账、以及 OpenClaw 自己的管家 agent 长什么样。它与 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的分工是——那页的 agent loop 跑在前台请求上，这一页跑的是**没有用户在场**的工作；与 [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md) 的分工是——子代理是「模型派模型」，这一页是「系统派进程」。

先纠正两个高频误解。

**其一，任务 owner 不止 cron。** `runtime` 列没有 CHECK 约束，写入点分散在几处：cron 的写路径（`runtime = 'cron'`，两个 partial index 就是为它建的）、subagent 生成（`agents/plugin-native-subagent.ts`、`agents/subagents/spawn/`）、ACP 生成（`agents/subagents/spawn/acp-spawn.ts`）。`task_kind` 也是自由文本，实测取值里有 `automation_run`（cron 运行）、`plugin-session-fork`、`<kind>_generation`（媒体生成）。**账本是多 owner 共用的，cron 只是其中一支，并且是唯一被索引专门优化的那支。**

**其二，账本不在 `src/tasks/`。** v2026.12.20 里没有这个目录。表的权威定义在 `src/state/openclaw-state-schema.sql`（SQLite）与 `src/state/postgres-schema.generated/state.postgres.sql`（PostgreSQL）——两份 DDL 是同一套逻辑结构的两种方言；读写内核在 `src/cron/store/`（`run-history.kernel.ts` 等）。`state/` 只负责建表与迁移，`cron/store/` 负责写路径，这两个目录合起来才是「任务账本」。

## Architecture Map

<div style="text-align: center;">

![](./img/openclaw-process.svg)

</div>

<p style="text-align: center;">图 1. 后台三层：任务账本三表、四条 runtime 与 lane 队列、进程底座的三种托管方式。</p>

这张图把后面五节压成一屏：左边是**三表关系与状态机**（主账本、投递状态、编排），中间是**四条 runtime 与 11 条 lane**，右边是**进程底座的三种托管方式**（supervisor 全局单例、spawn-broker 跨进程过户、逐进程短命 exec）。读的时候注意三处没有连线的位置：lane 与 runtime 之间不是一一映射（一条 lane 可以承载多个 runtime）；`flow_runs` 与 `task_runs` 没有外键，靠 `parent_flow_id` / `parent_task_id` 软关联；进程底座对任务账本一无所知——它只回句柄与退出码。

## Task Ledger

### The Real Shape of Three Tables

主账本 `task_runs` 以 `task_id` 为主键，字段大致分五组（节选自 `state.postgres.sql`）：

```sql
CREATE TABLE "task_runs" (
  "task_id" text NOT NULL,
  "runtime" text NOT NULL,
  "task_kind" text,
  "source_id" text,                       -- cron: job_id；cli: processSessionId
  "requester_session_key" text,
  "owner_key" text NOT NULL,              -- 授权键
  "scope_kind" text NOT NULL,             -- session | system
  "child_session_key" text,
  "parent_flow_id" text,
  "parent_task_id" text,
  "run_id" text,
  "execution_owner_host" text,            -- 判活三元组
  "execution_owner_pid" bigint,
  "execution_owner_start_identity" bigint,
  "status" text NOT NULL,
  "delivery_status" text NOT NULL,
  "notify_policy" text NOT NULL,
  "created_at" bigint NOT NULL,
  "started_at" bigint,
  "ended_at" bigint,
  "last_event_at" bigint,
  "cleanup_after" bigint,
  "tool_use_count" bigint,
  "last_tool_name" text,
  "error" text,
  "progress_summary" text,
  "terminal_summary" text,
  "terminal_outcome" text,
  "detail_json" text,
  PRIMARY KEY ("task_id")
);
```

另外两张是附属表，都不大：

- `task_delivery_state`：只有 `task_id`（PK）、`requester_origin_json`、`last_notified_event_at` 三列，与主表一对一，`ON DELETE CASCADE`。它的作用是「这条任务的投递方是谁、上次通知到哪」，而不是再存一遍状态。
- `flow_runs`：多跳编排的账本。`flow_id` 主键，另有 `shape`、`sync_mode`（默认 `'managed'`）、`revision`（默认 0）、`goal`、`current_step`、`blocked_task_id`、`wait_json`、`cancel_requested_at`。

### Five Enums Validated Row by Row on Read-Back

`status`、`delivery_status`、`notify_policy`、`scope_kind`、`terminal_outcome` 都是文本列，没有 CHECK 约束。约束写在**读路径**上——`run-history.kernel.ts` 把每行取出后跑一遍 `validateRetainedEnum()`：

```ts
validateRetainedEnum(row.status, ["queued", "running", "succeeded", "failed", "timed_out", "cancelled", "lost"], "status");
validateRetainedEnum(row.delivery_status, ["pending", "delivered", "session_queued", "failed", "dismissed", "parent_missing", "not_applicable"], "delivery status");
validateRetainedEnum(row.notify_policy, ["done_only", "state_changes", "silent"], "notify policy");
validateRetainedEnum(row.scope_kind, ["session", "system"], "scope kind");
// terminal_outcome 允许 null，非空时只认 succeeded | blocked
```

| 枚举 | 取值 | 一句话解释 |
| :--- | :--- | :--- |
| `status` | queued / running / succeeded / failed / timed_out / cancelled / lost | `lost` 是唯一一个**由别人判定**的状态，见下 |
| `delivery_status` | pending / delivered / session_queued / failed / dismissed / parent_missing / not_applicable | `parent_missing` 指结果要投给的父会话已经不在 |
| `notify_policy` | done_only / state_changes / silent | 默认只报终态 |
| `scope_kind` | session / system | system 类任务没有会话可投，投递状态落 `not_applicable` |
| `terminal_outcome` | succeeded / blocked（或 NULL） | 终态的业务含义，与 `status` 的技术含义分开 |

「读回时校验」这个选择值得记一笔：它把脏数据变成**读路径的显式失败**，而不是让一条非法 status 悄悄流进 UI。代价是历史数据迁移出问题时，症状会出现在「读历史」而不是「写历史」。

### "Still Alive" Rests on a Triple, Not a Heartbeat

`execution_owner_host` / `execution_owner_pid` / `execution_owner_start_identity` 三列一起构成**进程级执行归属**。判活逻辑回答的不是「上一次心跳多久前」，而是「当初那个进程还是不是同一个进程」——PID 会被复用，所以必须带上 start identity（进程启动时刻的稳定标识）。

Gateway 重启后，maintenance 把对不上的任务判 `lost` 而**不是重放执行**。这个取舍很关键：后台任务可能已经有外部副作用（发过消息、改过文件），重放比丢失更危险。

### Only Three Indexes, Two of Them cron-Specific

```
idx_task_runs_runtime_run        (runtime, run_id, source_id, created_at, task_id)
idx_task_runs_cron_runtime_order (runtime, created_at, task_id)  WHERE runtime = 'cron'
idx_task_runs_cron_source_order  (source_id, created_at, task_id) WHERE runtime = 'cron'
```

两种引擎的索引集一致。两个 `WHERE runtime = 'cron'` 的 partial index 说明查询热点在哪：**按 job 拉历史**（`source_id`）与**按时间顺序拉全部 cron 记录**。`flow_runs` 也正好三个：`owner_key`、`status`、`updated_at`。

### Mechanisms That Stitch the Ledger Into the Mainline

- **subagent 的「欠着一条播报」有独立状态机。** `agents/subagents/completion/subagent-completion-admission.store.ts` 的注释写得很直白：*Returns "requesterBusy" while the requester runs; the child stays owed for a later retry.*——请求方在忙时不丢结果，子任务保持 `owed` 等下一次；真正发出去由 `subagent-announce-completion-delivery.ts` 负责。
- **exec 工具靠 runId 前缀入账。** `agents/bash-tools.exec-notify.ts` 里任务标识是 `id: exec:<processSessionInstanceId>`、上下文键是 `contextKey: exec:<session.id>`——**前缀即归属**，看到 `exec:` 就知道这条记录来自一次后台命令，而不是一次模型调用。
- **`owner_key` 是授权键，不是展示字段。** 它与 `scope_kind`（session / system）一起决定这条任务归谁读写；`task_delivery_state.requester_origin_json` 记下请求方来源，供投递时还原「该回给谁」。
- **投递有三个非终态。** `pending`（未发）、`session_queued`（已排进会话队列）、`parent_missing`（父会话没了）；`not_applicable` 是 system 类任务的**正常值**，不是失败。
- **清理按 `cleanup_after` 判定，不扫全表。** maintenance 在 Gateway 启动早期激活，update canary 进程跳过——canary 的账本行属于源 Gateway，绝不 reconcile。

## Lanes: Eleven Queues, One Vocabulary

所有后台工作最后都要进一条 lane。`CommandLane` 是 `const enum`，共 **11 条静态 lane**（`src/process/lanes.ts`）：

```ts
export const enum CommandLane {
  Main = "main",
  SystemAgent = "system-agent",
  SystemAgentInference = "system-agent-inference",
  Cron = "cron",
  CronNested = "cron-nested",
  HookDispatch = "hook-dispatch",
  Background = "background",
  RestartRecovery = "restart-recovery",
  Subagent = "subagent",
  ActiveMemory = "active-memory",
  Nested = "nested",
}
```

除此之外还有两个**动态前缀**：`subagent:` 与 `subagent:swarm:`。前者派生的 lane 继承 `subagent` 主 lane 的并发上限，后者（swarm）固定 1。

并发与优先级的三条规则：

| 规则 | 值 | 出处 |
| :--- | :--- | :--- |
| 默认每 lane 并发 | 1 | `getDefaultLaneConcurrency()` |
| `restart-recovery` 并发 | 4 | 同上，重启恢复要能并行把存量任务拉起来 |
| 优先级插队宽限 | 15,000 ms | `PRIORITY_HEAD_START_MS`；`QueuePriority` 只有 -1 / 0 / 1 三档 |

lane 之上还有**组预算**：`command-queue.capacity-groups.ts` 允许把多条 lane 装进一个 group 共享预算，`background:<owner>` 就是按稳定 owner key 注册的（注释明确「只有 leaf work 能进来」，防嵌套等待死锁）。

超时也不是一句话：`CommandLaneTaskTimeoutError` 带三种 cause——`owner-deadline`（预算烧完）、`abort-grace`（已请求中止，宽限期过完）、`release-signal`（lane 被要求释放）。**三种原因对应三种处置**，日志里能直接区分是任务太慢还是有人在催。

## Process Foundation

`src/process/` 共 128 个非测试文件 / 727 KB，**不含任何任务语义**。体量集中在四处：`exec-runner.ts` 29 KB、`exec-spawn.ts` 28 KB、`gateway-work-admission.ts` 22 KB、`linux-exec-cgroup.ts` 16 KB。

### Three Ways to Supervise

| 方式 | 入口 | 生命周期 | 适合什么 |
| :--- | :--- | :--- | :--- |
| 全局 supervisor 单例 | `getProcessSupervisor()` → `spawn(input): Promise<ManagedRun>` | 跨请求存活，取消走 `cancel(sessionId, reason)` | 长跑、PTY、终端会话 |
| spawn-broker | `src/process/spawn-broker/`（33 文件） | **跨 Gateway 重启过户**，句柄与管道经 IPC handoff | 不能让重启杀掉的子进程 |
| 同步短命令 | `runExec` → `spawnCommand` | 请求内结束 | 一次性命令，`withCommandProcessScope` 用 AsyncLocalStorage 绑 AbortSignal |

broker 的健壮性写在常数里：`RESTART_DELAYS = [100, 250, 500, 1000, 2000]`——子进程连续失败时按这条阶梯退避重启，五级用尽才报错；`MAX_BOOTSTRAP_BYTES = 1024` 限制握手引导数据。35 KB 的 `resource-server.ts` 说明它还托管着一套资源（文件句柄、socket）协议，不只是转发信号。

### Tree Termination: Three Anchors on Three Platforms

「杀掉一棵进程树」在三个平台上不是同一件事，`src/process/supervisor/` 用三种锚分别解决：

- **POSIX**：`service-child-group-anchor.ts`（27 KB）——spawn 即独立进程组，`kill(-pid, 0)` 探活、按组 SIGTERM→SIGKILL；
- **Windows**：`service-child-windows-job-anchor.ts`（12 KB）——用 Job Object 把子进程装进内核级容器，父进程死则整组死；
- **孤儿回收**：`service-child-subreaper.ts` 让当前进程成为 subreaper，接住被过继的后代；`released-processes.ts` 记录「主动放生」的进程，避免误杀。

这套设计回答的是同一个问题的三种答案：**父进程死了，后代怎么办**。POSIX 默认是「过继给 init 然后失联」，Windows 默认是「活着但找不到」，而 subreaper 是唯一能把「过继」变成「可回收」的办法。

### Admission and Output

- `gateway-work-admission.ts` 是进程级 root work 准入：draining 时抛 `GatewayDrainingError` 拒收新任务，`runWithGatewayRootWorkReadmission()` 允许 root work 内部重新准入。**这是 Gateway 优雅停机与 cron 准入的共同底座**。
- `bounded-line-framer.ts`：按 LF 切帧、不 decode 不完整尾行、超字节预算抛错；服务 stdio / NDJSON 协议行（[Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md) 的 ACP ndjson 就在用）。不到 1 KB 的代码，却是所有行协议的公共地基。
- `linux-oom-score.ts` + `linux-exec-cgroup.ts`：调子进程 OOM 优先级、给 exec 套 cgroup 限额——**防网关自己被 OOM killer 选中**，也防一条失控命令把整机内存吃光。
- `child-memory.ts`（14 KB）：按子进程统计内存，供上层做背压与诊断。

## Cron: Two Payloads, Two Timeout Budgets

`CronService` 是有状态 facade：可变调度状态锁在 state 对象里，委托给 lifecycle / mutations / read / run 四组 ops，`start()` 带 `lifecycleGeneration` 防并发重入；随 Gateway 经 `activateScheduledServicesWhenReady` 激活，`heartbeat-monitor` 提供活体探活。

两类 payload 的差别不只是「跑不跑模型」：

| 维度 | command payload | agent payload |
| :--- | :--- | :--- |
| 实现 | `runCronCommandJob` → 纯 exec | `isolated-agent.ts` → 一次 agent run |
| 默认超时 | **10 分钟**（`DEFAULT_COMMAND_TIMEOUT_MS = 10 * 60_000`） | 由 agent run 的预算决定 |
| 产出 | exec 源诊断 | 复用 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的 provider 调用 + 双层 tool-call 循环 |

权限控制直接复用主线的权威机制，不另起一套：`bindCronJobAdmittedRun` 把 cron job 绑定到 `AdmittedRunContext`，`captureCronJobMessageActionAuthority` 签发**一次性**消息动作权——host-owned，复制 token 或同 id 重跑都无法兑现。执行结果经 `delivery.ts` 投递，走 [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) 的出站路径。

两个容易被忽略的时间常数：

- **维护扫描每 60 秒一轮。** `cron/maintenance.ts` 用 `now + 60_000` 排下一轮，同时管三件事：prompt cache sweep、history sweep、registry sweep。三者失败时各自延后 60 秒重试，互不影响。
- **陈旧投递超过 3 小时就跳过。** `STALE_CRON_DELIVERY_MAX_START_DELAY_MS = 3 * 60 * 60_000`；命中时日志直说 `skipping stale delivery scheduled at ..., started ...m late`。**这是「宁可丢一条通知，也不在错误的时间说错话」**——一条三小时前的定时提醒此刻发出去，比不发更有害。

## System Agent

`src/system-agent/` 是 OpenClaw 自己的管家 agent，`SYSTEM_AGENT_ID = "openclaw"`（保留名）。它是**真实 agent**：与用户 agent 共用同一条 embedded loop、session transcript、tool pipeline，持久单会话即真多轮记忆；但有三处收窄：

- **工具面收窄到单一 ring-zero `openclaw` 工具**（CLI harness 则经专用 stdio MCP server 注入）；
- **指令是闭集 command vocabulary**——「解析刻意收窄，使自由文本永不直接执行」；
- **超时按路由分档**：本地路由 120 s / 外部路由 30 s（依据 manifest 的 `modelPricing.providers[].external === false` 判定）。

它的审批是**独立的一套**，不与 [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) 的通用 approval store 混。三条安全线：**host 而非会话模型决定 armed**、**agent loop 永不自我批准**、模糊输入交给独立的 single-shot classifier 且要求 provider / model / authFingerprint **全等**，否则回退 `"other"`（闭集 yes/no 短路，正则 `approve` 起）。待批准操作以 `sha256(stableStringify(operation))` 指纹绑定 session 的 `proposalRef.current`——**批准只对该精确变更有效**。CLI harness 路由不起第二个 harness，模糊即保持 pending。

`planSystemAgentCommand` 是单命令规划器：把模糊输入转成一条安全命令；外围的 setup-inference 操作族负责执行解析出的操作与推理配置向导。

## What This Page Does Not Cover

- 写事务与 SQLite/PostgreSQL 双引擎契约 → [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- 任务结果怎么投递到渠道 → [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)
- 子代理怎么注册、怎么播报 → [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md)
- 进程被拉起与热重载的完整生命周期 → [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核，改掉四处：

| 旧断言 | 本轮结论 |
| :--- | :--- |
| 「`src/tasks/` 是持久任务账本」 | **该目录不存在**。DDL 在 `src/state/openclaw-state-schema.sql` 与 `postgres-schema.generated/state.postgres.sql`；读写内核在 `src/cron/store/` |
| `task_runs`「8 个索引」 | 实测 **3 个**（两种引擎一致），其中 2 个是 `WHERE runtime = 'cron'` 的 partial index；`flow_runs` 也是 3 个 |
| `CommandLane` 举了六条 | 实际 **11 条**静态 lane + 两个动态前缀 `subagent:` / `subagent:swarm:` |
| 「terminal 7d / lost 24h（`task-retention.ts`）」与「`CRON_HISTORY_KEEP_PER_JOB = 2000`」 | 两个常量在 v2026.12.20 全库搜不到，文件也不存在，**已删**；替以实测的 60 s 维护扫描、3 h 陈旧投递上限、10 min command 超时 |

同时补强三处：`task_runs` 的真实列与 DDL、五个枚举的读回校验、三种进程树锚（POSIX group / Windows Job / subreaper）。

## 读这一册要记住的三件事

1. **任务活着与否由三元组判定，不由心跳。** `host + pid + start_identity` 一起才认得出「同一个进程」，对不上就判 `lost` 而不重放——因为后台任务可能已有外部副作用。
2. **账本的约束在读路径上。** 五个枚举没有 CHECK 约束，靠 `validateRetainedEnum()` 在读回时炸掉脏行；所以历史数据出问题的症状是「读历史失败」。
3. **进程底座对任务一无所知。** supervisor / broker / exec 只回句柄和退出码；「这条任务归谁、活没活」全部落在 `task_runs`。分层清楚，但也意味着任何跨层判断都要两边对照。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md) / [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- [Cron](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Cron.md) / [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- [Nodejs](/docs/CS/front-end/Nodejs.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/state/openclaw-state-schema.sql`、`src/state/postgres-schema.generated/state.postgres.sql` | `task_runs` / `task_delivery_state` / `flow_runs` 的 DDL 与索引 |
| `src/cron/store/run-history.kernel.ts` | `validateRetainedEnum()` 的五个枚举、cron 历史读写 |
| `src/cron/store/schema.ts` | `CRON_JOB_READ_COLUMNS`、`getCronStoreKysely()` |
| `src/cron/maintenance.ts` | 60 秒维护扫描（prompt cache / history / registry 三路） |
| `src/cron/command-runner.ts` | `DEFAULT_COMMAND_TIMEOUT_MS = 10 * 60_000` |
| `src/cron/isolated-agent/delivery-dispatch-policy.ts` | `STALE_CRON_DELIVERY_MAX_START_DELAY_MS = 3h` |
| `src/process/lanes.ts` | `CommandLane` 11 条与两个动态前缀 |
| `src/process/command-queue.ts`、`command-queue.state.ts`、`command-queue.capacity-groups.ts` | lane 并发、优先级宽限 15 s、组预算 |
| `src/process/supervisor/service-child-group-anchor.ts`、`service-child-windows-job-anchor.ts`、`service-child-subreaper.ts`、`released-processes.ts` | 三种进程树锚 |
| `src/process/spawn-broker/host.ts` | `RESTART_DELAYS = [100, 250, 500, 1000, 2000]`、`MAX_BOOTSTRAP_BYTES = 1024` |
| `src/process/gateway-work-admission.ts` | `GatewayDrainingError` 与 root work 重新准入 |
| `src/process/bounded-line-framer.ts` | LF 切帧与不完整尾行 |
| `src/process/linux-oom-score.ts`、`linux-exec-cgroup.ts` | OOM 优先级与 cgroup 限额 |
| `src/agents/bash-tools.exec-notify.ts` | `id: exec:<processSessionInstanceId>`、`contextKey: exec:<session.id>` |
| `src/agents/subagents/completion/subagent-completion-admission.store.ts`、`src/agents/subagents/announce/subagent-announce-completion-delivery.ts` | `owed` 播报与 `requesterBusy` 重试 |
| `src/agents/plugin-native-subagent.ts`、`src/agents/subagents/spawn/acp-spawn.ts` | `runtime: "subagent"` / `"acp"` 的写入点 |
| `src/system-agent/` | `SYSTEM_AGENT_ID = "openclaw"`、闭集命令词表、独立审批 |

## References

- [prctl(2)：subreaper 与进程归属](https://man7.org/linux/man-pages/man2/prctl.2.html)
- [cgroup v2（CPU/内存预算的内核侧执行点）](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [proc(5)：`oom_score_adj` 与 `/proc/<pid>/cgroup`](https://man7.org/linux/man-pages/man5/proc.5.html)
- [Windows Job Objects（进程树与整树收尸）](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects)
- [OpenClaw 官方文档：进程与命令执行](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/tools)

> 本文对应 `src/cron/` 的 720 个文件（`service` 149 / `isolated-agent` 135 / `store` 85 / `review` 2，其余为测试与夹具），以及协议层 `packages/gateway-protocol/src/schema/cron.ts`（28.8 KB）的线上契约。所有阈值均以 v2026.12.20（commit `23b5b23`）源码为准。

## Introduction

一句话：**Cron 不是「定时跑个脚本」，而是一套「谁在什么时候、以什么身份、在哪个会话里、跑完把结果交给谁」的调度契约**。

它和相邻子系统的分工要先划清：

| 谁 | 负责 | 不负责 |
| :--- | :--- | :--- |
| Cron（本页） | 何时触发、触发什么、在哪跑、跑完投递到哪、失败怎么告警 | 怎么执行一次 agent turn（在 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)）、会话存取（[Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)）、进程与后台工作（[Process](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Process.md)） |
| [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) | 挂载方法面（`cron.*`）、进程生命周期 | 调度语义 |
| [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md) | 重启、热重载与「活着时怎么变」 | 单次运行的账本 |
| [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md) | 会话 key、读写窗口、淘汰 | 哪个定时任务该写进哪个会话 |

Cron 的复杂度几乎全部来自三个问题的**交叉**：调度（周期 / 一次性 / 事件 / 流）、执行身位（主会话 / 隔离会话 / 当前会话）、投递（不回 / 公告 / webhook）。

### Mental Model: A Job Has Only Three Slots

任何 job 都可以拆成三个互相独立的槽位——**schedule（何时）、payload（做什么）、target（在哪跑、跑完交给谁）**。这是理解 `src/cron/` 的唯一入口：

| 槽 | 线上类型 | 取值 | 本质 |
| :--- | :--- | :--- | :--- |
| schedule | `CronSchedule` | `event` / `at` / `every` / `cron` / `on-exit` / `stream` | 「下一次什么时候到」的计算方式 |
| payload | `CronPayload` | `systemEvent` / `agentTurn` / `command` / `script` | 触发之后「花不花 token、花多少」 |
| target | `sessionTarget` + `wake.mode` | `main` / `isolated` / `current`；`next-heartbeat` / `now` | 执行身位与唤醒强度 |

三者正交带来的直接好处：**换调度不用改 payload，换投递不用改调度**。所有「加个每天 9 点」的需求，都只是往 schedule 槽里塞一个 `cron` 表达式，而 payload 与 target 保持不变。

<div style="text-align: center;">

![](./img/openclaw-cron.svg)

</div>

<p style="text-align: center;">图 1. Cron 的三个槽位与一条运行的生命周期：左侧六个 schedule kind 只负责算「下一次」，中间 tick → run receipt → 队列（默认 8 并发 / 上限 16）→ 隔离 agent → finalize 是执行身位，右侧 delivery 三态与 failure alert 决定结果交给谁，底部三个时间戳负责重启后的续跑判断。</p>

## Schedule: Six Kinds, One "Next Time"

`CronScheduleSchema` 是一个六分支的联合，每一支只回答一个问题：**给定 now，下一个触发点在哪**。

| kind | 必填 | 语义要点 |
| :--- | :--- | :--- |
| `at` | `at` | 一次性绝对时间；跑完即 `oneShotEnded`，不会被重新排 |
| `every` | `everyMs`（1 … `MAX_DATE_TIMESTAMP_MS`）、`anchorMs` 可选 | 固定间隔；锚点决定相位，重启后同一锚点仍成立 |
| `cron` | `expr`、`tz` 可选、`staggerMs` 可选 | 标准 cron 表达式；`tz` 缺省走用户时区；`staggerMs` 用于把同一时刻的一批任务打散，避免整点抖动 |
| `event` | `source`（`^[a-z0-9][a-z0-9._-]*$`）、`options` | 外部事件驱动，不做时间推算；payload 上限 1 MiB、metadata 64 KiB |
| `on-exit` | `command`、`cwd` 可选 | 某个进程退出即触发，属于「事件」而非「时间」 |
| `stream` | `command[]`、`mode`（`line` / `match`）、`match`、`batchMs`、`maxBatchBytes` | 长驻命令的标准输出被按行或按匹配切批，形成「流式触发」 |

两个容易被忽略的机制：

- **求值缓存**：`CRON_EVAL_CACHE_MAX = 512`，按表达式 + 时区缓存解析结果；`cronTimezoneFormatters` 用 `WeakMap` 挂 formatter，避免每次 tick 重建 `Intl.DateTimeFormat`。这是 720 个文件里最容易被误读的一处——它不是「缓存触发时刻」，而是缓存**解析器**。
- **`stream` 的两个 clamp**：`batchMs` 被夹到 50–5000 ms，`maxBatchBytes` 被夹到 1024–65536 字节。前者防「疯狂 spawn 小批次」，后者防「一批吞掉整个内存」。

### Pacing and Active Hours: Two "Respect Human Rhythms" Constraints

- **Pacing（动态节拍）**：`CronPacingSchema` 只有 `min` / `max` 两个边界，语义是「这条任务的节奏允许在这两个周期之间浮动」。它和 `everyMs` 的区别是：`everyMs` 是死的，pacing 是活的——由触发脚本每次返回的决策去决定下一次落在哪。
- **Active Hours**：`start` / `end`（`HH:MM`，`end` 允许 `24:00`）+ 可选 `timezone`。命中窗口外时**不执行、也不事后补跑**，而是直接把下次落点推到窗口内的第一个可触发时刻（`firstActiveCronRunAtMs`）。`ACTIVE_WINDOW_LOOKAHEAD_MS = 48` 小时是向前搜索的上限，`SEASONAL_WINDOW_COUNT = 366` 用于跨夏令时的年度窗口展开；被挡掉时的原因串是 `Outside this automation's active hours`。

这里有一条产品判断值得记住：**错过窗口不补跑**。补跑会让「每天 9 点的日报」在 23 点突然出现，比不出现更糟。

## Payload: Four Kinds, Ordered by Token Cost

| kind | 关键字段 | 是否走模型 | 预算 |
| :--- | :--- | :--- | :--- |
| `systemEvent` | `text`、`toolsAllow` | 只注入上下文，不单独起 turn | — |
| `agentTurn` | `message`、`model`、`fallbacks`、`thinking`、`timeoutSeconds` | 是，一次完整 turn | 由 `timeoutSeconds` 与模型侧超时共同约束 |
| `command` | `argv[]`、`timeoutSeconds` | 否，纯子进程 | `DEFAULT_COMMAND_TIMEOUT_MS = 10 min`；`EFFECTIVELY_UNBOUNDED_TIMEOUT_MS = 2_147_483_647` 是「想显式无界」时的哨兵值 |
| `script` | `script`（≤ 65,536 字符）、`timeoutSeconds` | 视脚本而定，脚本内可调工具 | 默认 300 s / 上限 900 s；工具预算默认 50 / 上限 200 |

`script` 与 `trigger` 是两种不同的「脚本」，不要混：

- **payload 脚本**：任务**执行时**运行，产出这次运行的结果。
- **trigger 脚本**（`CronTriggerSchema.script`，同样 ≤ 65,536 字符，另有 `once`）：任务**求值时**运行，返回 `{ kind: "evaluated", fire, message?, state? }` 或 `{ kind: "error", code, error }`。它是「这条任务这次到底要不要跑」的判定器，用于「有新邮件才提醒」这类场景。
  - 触发脚本的最小间隔是 `30 s`（`resolveCronTriggerMinIntervalMs`）；headless 模式下墙钟 30 s、工具预算 5；准备阶段超时下限 120 s；运行时缓存上限 128 个；脚本可持久化的状态上限 16 KiB。

## Target: Where It Runs Decides Who Sees the Run

`sessionTarget` 三值（`main` / `isolated` / `current`）与 `wake.mode` 两值（`next-heartbeat` / `now`）是 Cron 与 [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md) 的唯一接缝：

- **`main`**：写进主会话。适合「和用户的对话继续」，代价是会污染上下文——这也是为什么它通常配 `systemEvent` 而不是 `agentTurn`。
- **`isolated`**：起一个隔离会话（`isolated-agent/` 135 个文件就是这条流水线：`run-prepare` → `run-prompt-executor` → `run-finalize` → `delivery-dispatch`）。默认推荐，因为它的结果**可以被投递**而不必回到主上下文。
- **`current`**：跟随调用者当时的会话，等价于「我在这儿，你也在这儿」。

`wake.mode` 决定这次触发是**插队**（`now`）还是**等下一个心跳**（`next-heartbeat`）。前者用于交互型提醒，后者用于后台批量工作——把两者混用，会得到「半夜 API 被打满」或「提醒迟到两小时」两种典型故障。

## Admission: Not "Run at the Appointed Time"

一次运行要过至少五道门，任何一道不过都是 `skipped` 而不是 `failed`：

1. **开关**：`DEFAULT_CRON_ENABLED = true`，但可以在配置层整体关掉。
2. **归属**：`owner` 解析不出来就直接跳过（错误文案里明确要求 `--agent <id>` 或 `agents.defaults.systemAgent.agentId`）。这是「无主任务不执行」的硬规则。
3. **并发**：`DEFAULT_CRON_MAX_CONCURRENT_RUNS = 8`，硬上限 `MAX_CRON_CONCURRENT_RUNS = 16`。超出的进队列，不是丢弃。
4. **执行上下文（`execution-context-admission.ts`）**：父会话是否还在、worktree 是否还在（`pause.reason = "worktree-missing"` 时会带上 `worktreePath`）、工具策略是否与父一致。这里的产物是「准入事实」，不是「准入布尔」——它要让下游知道自己**为什么**被放行或被挂起。
5. **活体标记（`active-jobs.ts`）**：`admittedJobRuns` 是一张 `marker → owner` 的账本，owner 里带 `operationalRunInstance.instanceId` 与 `runId`。任何「这条运行还活着吗」的判断都走这张表，而不是走进程 pid。这也解释了为什么删除 / 改期可以安全地让排队中的运行失效：`CRON_QUEUED_JOB_REMOVED` / `CRON_QUEUED_JOB_RESCHEDULED` 是两个明确的失败原因，而不是「静默消失」。

五个数字里最要紧的是并发那一对，它们的写法揭示了「默认值」与「天花板」不是同一种东西：

```ts
// src/cron/config/cron-limits.ts
export const DEFAULT_CRON_MAX_CONCURRENT_RUNS = 8;
export const MAX_CRON_CONCURRENT_RUNS = 16;

// src/cron/delivery-dispatch-policy.ts
const STALE_CRON_DELIVERY_MAX_START_DELAY_MS = 3 * 60 * 60_000;

// src/cron/command-runner.ts
const DEFAULT_COMMAND_TIMEOUT_MS = 10 * 60_000;
```

注意前两个都 `export`，后两个只在模块内可见：**并发是可配置对外承诺的**（用户能设 4 或 12），而「3 小时陈旧投递就不投」和「命令默认 10 分钟」是内部语义，不打算让人调——写死在模块里，改不改由维护者决定，而不是由配置决定。

## The Ledger of One Run: receipt, Queue, finalize

Cron 用「运行收据（run receipt）」串起全流程，而不是靠内存里的 Promise：

- 服务层 `service/run-queue.ts` 负责 `request` → `adopt` → `launch` → `drain`；`cron.requestRuns` / `cron.drainQueue` / `cron.cancelRequests` 是对应的方法面。
- 存储层 `store/*.worker.ts` 负责把状态落到库里：`scheduler-actor.worker`（调度状态机）、`run-queue.worker`（队列）、`guarded-mutation.worker`（带守卫的写）、`run-finalization.worker`（收尾）、`dispatch.worker`、`read-only.ts`。
- 收尾统一走 `run-finalization.worker` + `run-history.kernel`，并把结果写成 `cron-run` 详情的诊断（`MAX_ENTRIES = 10`、每条 1,000 字符、摘要 2,000 字符、`EXEC_DIAGNOSTIC_TAIL_CHARS = 2,000`）。**诊断是有上限的**：不要把整段 stdout 塞进去。
- 六个错误常量定义了「失败」的语法：`cron: job interrupted by gateway restart`、`cron: queued job was removed`、`cron: queued job was rescheduled`、`cron: job execution timed out`、`cron: agent setup timed out before runner start`、`cron: agent run stalled before execution start`。前两个是**外部原因**，后四个才是任务自身超时——告警文案与重试策略据此分流。

## Restart and Catch-Up: Three Timestamps

这是 Cron 最容易被写错的一节。重启后「要不要补一次」不看 `nextRunAtMs`，而看三个显式的时间戳：

| 字段 | 谁写 | 作用 |
| :--- | :--- | :--- |
| `startupCatchupAtMs` | 启动时 | 标记「这个时刻是重启前就该跑的」，与 `nextRunAtMs` 相等时才算**待补**；不相等就清掉，防止无限补跑 |
| `forcePreservedNextRunAtMs` | 运行中 | 显式固定下一次落点，跳过重算（用于「正在跑的时候改配置」这种竞态） |
| `pacedNextRunAtMs` | pacing 决策 | pacing 计算出的落点；同样只在等于 `nextRunAtMs` 时有效 |

配套的三条修复规则：

- **陈旧未来槽**（`isStaleFutureCronSlot`）：`nextRunAtMs` 落在过去且没有待补标记时，直接重算，而不是「立刻补一堆」。
- **过期调度**（`isExpiredCronScheduleRepairCandidate`）：表达式已不可能再命中（如固定日期已过）时重算或标记结束。
- **一次性任务**：`oneShotEnded` 一旦置位就不再重排；`one-shot-schedule.ts` 的「续跑」只对**同一条** one-shot 的 continuation 生效，不会变成周期性任务。

> 判据一句话：**「该跑没跑」由时间戳判定，「跑没跑成」由 receipt 判定**。两者混用会出现「重启后同一条任务跑三遍」的经典 bug。

## Delivery: Three States, Two Alerts

`mode` 三值：`none`（只记账）、`announce`（投到渠道会话，`channel` 可以是 `"last"` 或具体渠道）、`webhook`（POST 到外部）。

- **陈旧投递**：`STALE_CRON_DELIVERY_MAX_START_DELAY_MS = 3` 小时。超过这个延迟就不再投——「两天前的日报」没有价值，还会误导人。
- **失败告警**：`after` 默认 `1`（连续失败 1 次就告警），`cooldownMs` 默认 1 小时；`mode` 同样是 `none` / `announce` / `webhook`。`terminalOneShot` 为真时走「终态」文案，因为一次性任务挂了没有「下次再看」。
- **告警去重**：当主投递已经是 webhook 且已报告错误时，失败告警会被抑制（`sameFailureAlertRecipient` 判断）——两人同时收到同一条错误，是噪音不是可靠。

## Maintenance: Three Brooms

| 机制 | 阈值 | 清理什么 |
| :--- | :--- | :--- |
| `session-reaper` | 保留 24 小时，最小扫描间隔 5 分钟 | 隔离运行留下的临时会话 |
| `session-registry-maintenance` | 保留 7 天 | 会话注册表条目 |
| `maintenance.ts` / `cron.maintainHistory` | 见运行历史配置 | 运行历史与诊断尾部 |

另外三处容量上限必须知道：`CRON_JOB_SCRATCH_MAX_BYTES = 256 KiB`（任务级草稿区）、`CRON_RUNTIME_AUTHORITY_MAX_BYTES = 64 KiB`（运行期授权的序列化上限，`runtimeId` ≤ 128 字符、嵌套深度 ≤ 16）、`MAX_TRACKED_CRON_STORE_REVISIONS = 64`（store 版本追踪窗口）。

## Jobs Created by Plugins

插件不能直接写库，它只能通过 `plugin-command-schedule.ts` 申请：

- 声明体积 ≤ 65,536 字节；单次调用最多 4 条（`MAX_PLUGIN_COMMAND_SCHEDULES_PER_INVOCATION`）；同一父级活跃上限 8 条；可持续时长上限 7 天；可调工具上限 256 个，且工具名必须匹配 `^[a-zA-Z0-9_.:/-]+$`。
- 触发时的消息带固定标记 `[plugin-command-scheduled-turn:v1]`，服务端据此识别「这条 turn 是插件排的」，从而沿用插件侧的权限而不是用户侧的权限。

## Corrections

| 旧口径 | v2026.12.20 | 依据 |
| :--- | :--- | :--- |
| 「Cron 只有 command 与 agent 两类 payload」 | 四类：`systemEvent` / `agentTurn` / `command` / `script` | `CronPayloadSchema` |
| 「schedule 只有 cron 表达式与间隔」 | 六种 kind，另有 `event` / `on-exit` / `stream` | `CronScheduleSchema` |
| 「并发无上限，靠队列自然排队」 | 默认 8、上限 16，超限入队 | `config/cron-limits.ts` |
| 「重启后会补跑所有错过的触发」 | 只有带 `startupCatchupAtMs` 的那一次会补；陈旧未来槽与过期调度都是重算 | `service/jobs-scheduling.ts` |
| 「失败就发通知」 | 默认连续 1 次告警 + 1 小时冷却，且主投递为 webhook 时抑制重复告警 | `service/failure-alerts.ts` |
| 「Cron 在 Lifecycle 里顺带讲」 | 已有独立页；`src/cron/` 720 个文件不能用一个段落概括 | 本页 |

## 读这一册要记住的三件事

1. **先看 schedule 再看 payload**。绝大多数「任务没跑」的问题出在 schedule 侧（时区、active hours、stagger），而不是 payload。
2. **「跳过」和「失败」是两套语义**。跳过不告警、不重试、不进 run history 的失败桶；把跳过当失败会让人对告警脱敏。
3. **重启后的行为只由三个时间戳决定**。排查「重复执行」先查 `startupCatchupAtMs` 是否被错误保留，再看 `forcePreservedNextRunAtMs` 是否在改配置时残留。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) / [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- [Process](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Process.md)（后台工作的执行权与判活） / [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)（重启与热重载）
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)（`sessionTarget` 落到哪个会话） / [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)（`agentTurn` 的执行）
- [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md)（运行历史的日志侧） / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)（运行期授权）

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/cron/config/cron-limits.ts` | `DEFAULT_CRON_MAX_CONCURRENT_RUNS = 8`、`MAX_CRON_CONCURRENT_RUNS = 16` |
| `src/cron/delivery-dispatch-policy.ts` | `STALE_CRON_DELIVERY_MAX_START_DELAY_MS = 3 * 60 * 60_000` |
| `src/cron/command-runner.ts` | `DEFAULT_COMMAND_TIMEOUT_MS = 10 * 60_000`、`EFFECTIVELY_UNBOUNDED_TIMEOUT_MS` |
| `src/cron/schedule.ts` | `CRON_EVAL_CACHE_MAX = 512` 与 `cronTimezoneFormatters` 的 `WeakMap` |
| `src/cron/scratch-contract.ts` | `CRON_JOB_SCRATCH_MAX_BYTES = 256 * 1024` |
| `src/cron/store.ts` | `MAX_TRACKED_CRON_STORE_REVISIONS = 64`；`store/*.worker.ts` 六个 worker 的分工 |
| `src/cron/isolated-agent/` | `run-prepare` → `run-prompt-executor` → `run-finalize` → `delivery-dispatch` |
| `src/cron/active-jobs.ts` / `execution-context-admission.ts` | 活体标记账本与准入事实 |
| `packages/gateway-protocol/src/schema/cron.ts`（28.8 KB） | `CronScheduleSchema` 六分支、`CronPayloadSchema` 四分支、`CronTriggerSchema` |

## References

- [crontab(5)（五段表达式的原始语义与 `@` 宏）](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [cron(8)（守护进程的触发粒度：分钟级）](https://man7.org/linux/man-pages/man8/cron.8.html)
- [IANA Time Zone Database（时区换算与 DST 跳变的唯一依据）](https://www.iana.org/time-zones)
- [OpenClaw 官方文档：自动化与定时任务](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/automation)

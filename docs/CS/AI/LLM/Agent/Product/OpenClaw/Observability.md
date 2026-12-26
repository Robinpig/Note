## Introduction

> 版本基线：v2026.12.20（commit `23b5b23`）。路径相对 `E:/Projects/openclaw-2026.12.20`。

这一页是 OpenClaw 的观测与数据面：日志与运行时自诊断、LLM 流量旁路抓包、会议转写捕获、agent 执行轨迹（trajectory），以及数据库快照与 Git 版本化备份。它和 [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) 的分工在两处容易混，先立清楚：**trajectory 记 run 内部发生了什么**（tool 调用 / 步骤 / 错误，用于 debug 与回放），**transcript 记用户看到的对话**；而 `src/transcripts/` 管的却是第三样东西——会议转写，与 per-agent 的 `transcript_events` 完全不是一族表。

这些东西有一个共同点：**它们都不是「给用户看的内容」，而是「解释系统当时为什么这样」的证据**。所以整页的判据不是「记没记」，而是「记的事后还能不能信」——脱敏是否在落盘前、字节预算是否在写入前、抓的是明文还是密文。

<div style="text-align: center;">

![](./img/openclaw-observability.svg)

</div>

<p style="text-align: center;">图 1. Observability 全景：左侧四类证据各自的 owner 与落点（文件 / state 库 / agent 库），中间是诊断探针的按需与周期两条触发路径，右侧是「抓明文不是 MITM」的边界与快照三 provider，底部是贯穿全页的三条预算原则。</p>

## Five Kinds of Evidence, Five Owners

| 证据 | 目录 | 非测试 `.ts` | 落在哪 | 谁消费 |
| :--- | :--- | :--- | :--- | :--- |
| 日志 | `src/logging/` | 90（全 167） | 文件，不入库 | 人、`extensions/diagnostics-*` |
| 抓包 | `src/proxy-capture/` | 23 | 共享 state 库三表 | debug 会话导出 |
| 会议转写 | `src/transcripts/` | 51 | 共享 state 库表族 | `transcripts` 工具 / RPC / CLI |
| 执行轨迹 | `src/trajectory/`（24）+ `src/agents` 侧 recorder | 24 | per-agent 库，JSONL 为 legacy | 导出 bundle、回放 |
| 快照备份 | `src/snapshot/` | 18 | 目录或独立 git repo | CLI `openclaw backup` |

**只有日志不写库**，因为它是「具名用户产物」（`AGENTS.md` 的分类），天天有人 `tail -f`；其余四类都是结构化证据，必须能按 key 查、按预算裁。

## Logging and Runtime Diagnostics

`src/logging/` 生产日志与诊断事件、持有脱敏与级别策略，但**不拥有外部导出**（OTEL / Prometheus 是 edge 插件），也**不拥有 V8 启动堆预算**（那是 Daemon 的 `gateway-heap.ts`）。日志按 `AGENTS.md` 属「具名用户产物」，因此**落文件、不入 SQLite**——文件名 `openclaw[-<profile>]-YYYY-MM-DD.log`，滚动上限 100 MB、超 24h 剪除；`routeLogsToStderr()` 保 stdout 干净留给 RPC/JSON 输出，`enableConsoleCapture()` 把 `console.*` 一并转文件。级别是 `silent|fatal|error|warn|info|debug|trace`，每条记录带 hostname / agent_id / session_id / channel / trace 字段。

脱敏与 Security 的 secret-mask 同源，默认 mode `"tools"`（最小长度 18、保留前 6 后 4），模式注册表覆盖 PEM、AWS key、支付凭据、tool payload。注释写得很直白：漏凭据的抓取不如不抓。

诊断探针是**进程内采样**而非常驻采集：

| 探针 | 机制与上限 |
| :--- | :--- |
| heap profile | V8 `HeapProfiler.startSampling`，进程内采样，≤ 30s |
| cpu profile | 5s / 10ms 采样，16k 节点 / 65k 样本上限 |
| GC 观察 | `PerformanceObserver("gc")`，**仅在有监听者时**才发 `diagnostic.gc` |
| heartbeat | 周期驱动 run-activity / stability / GC / memory / liveness，含 stuck-session recovery |

两类触发要分清：**按需**经 Gateway RPC `diagnostics.cpuProfile` / `diagnostics.heapProfile`（`hasCurrentClientAuthority` 权威门控，连接退役即中止投递），**周期** heartbeat 由 Gateway 生命周期启动。结构化记录同时扇上诊断事件总线成为 `log.record` 与 `diagnostic.*`。

两处同名异主值得记住：`gateway-heap.ts`（启动 `--max-old-space-size` 预算）与 `diagnostic-heap-profile.ts`（运行期采样快照）不是一回事；OTEL / Prometheus 也不是 logging 子系统成员，而是 `extensions/diagnostics-otel` / `extensions/diagnostics-prometheus` 两个 edge 插件经 `plugins/services.ts` 注册为**可信诊断监听者**后订阅总线。

## Proxy Capture

`src/proxy-capture/` 是 LLM 流量的旁路观测，落共享 state DB 的 `capture_sessions` / `capture_events` / `capture_blobs` 三表，**默认 debug-only opt-in**。

富抓取靠**全局 `fetch` patch，抓的是明文 pre-TLS**——不解密 HTTPS。HTTP 代理模式下 `http://` 请求/响应会被记录（脱敏头、body 预览 8192 B），但 `server.on("connect")` 是**裸 TCP 隧道**（`clientSocket.pipe(upstreamSocket)`），只记 connect/error 与脱敏后的 CONNECT 头，**不终止 TLS**。所以把它描述成「本地 MITM 代理抓包」并不准确：真正的 TLS-MITM（leaf 签发 + `NODE_EXTRA_CA_CERTS`）归 `src/secrets/egress-proxy/`，只是**借用**了这里的 `ca.ts`。两个 CA 的有效期也刻意拉开：debug proxy root CA 7 天（`CN=OpenClaw Debug Proxy`），egress proxy CA 3650 天。

另有 `coverage.ts` 的静态清单给每个 seam 标注 `captured` / `proxy-only` / `uncovered`——它是**覆盖率清单**，不是流量统计。

## Meeting Transcripts

`src/transcripts/` 拥有会议/语音转写会话（live 音频/字幕 provider 或手动导入的话语流），表族是共享 state DB 上的 `meeting_transcript_sessions` / `utterances` / `summaries`，**从不触碰** per-agent 的 `transcript_events`。生命周期由 `startTranscripts`（进程本地 ownership map + 带 retry admission 的 `TranscriptStartError`）与 `finalizeTranscriptCapture`（durable 停止 + summary 持久）两端夹住；store 的定位是 canonical meeting-capture store，**文件仅用于显式导出**。

与 meeting-bot 的归属划分很清楚：本目录拥有 store + 捕获生命周期 + provider 契约 + configured auto-start，meeting-bot 拥有自己的会议会话，并**每 5s 轮询把字幕桥进同一个 `TranscriptsStore`**。消费方是 agent 内置 tool `transcripts`（`list|show|start|stop|import|summarize|status`）、只读 RPC `transcripts.*`（operator-role 可见性门）与 CLI `openclaw transcripts`。一处容易误读的边界：`configured-start-status.ts` 是 process-only 诊断，**从不持久也从不授权捕获**。

## Trajectory

trajectory 是版本化的 agent 执行 trace（schema v1），合并 run 期间记录的 runtime events（prompt / model / tool / turn 事实，已脱敏）与导出时投影的会话转录条目，供 debug / replay 导出，**不是 chat 历史**。

recorder **默认开启**（仅 `OPENCLAW_TRAJECTORY=0` 关闭），单事件 256 KiB 上限并带固定 shedding 顺序（messagesSnapshot → messages → systemPrompt），落盘前 `sanitizeDiagnosticPayload` / `redactSecrets` 脱敏。捕获是 **SQLite-first，JSONL 是 legacy 路径**：写侧 `appendSqliteTrajectoryRuntimeEvents` 每批 32 条，per-session 按 `octet_length` 做 newest-suffix trim 到预算，全局超 14 天 / 512 MiB 则整 run 驱逐；全部落在 `runOpenClawAgentWriteTransaction` 同步事务里。每个 embedded run 各得一份 recorder，远端 worker 的 live projection 复用同一路径；受限的 settled-tool-finalization 会刻意传 `disableTrajectory: true` 退出。

导出 bundle 由 runtime events 与会话分支投影合成，写 `events.jsonl` / `session-branch.json` / `manifest.json` / `system-prompt.txt` / `tools.json`，上限 200k runtime / 250k total / 50 MiB；入口是 CLI `sessions export-trajectory` 与 chat slash `/export-trajectory`（owner-gated）。这里要守一条诚实线：**没有直接 wiring 把 trajectory 导出喂给 subagent 或 media-eval**，不要写「导出即评测数据源」。

预算的两个默认值可核：`session-actor-memory-trajectory.ts` 里保留窗口是 `14 * 24 * 60 * 60 * 1000`，全局 runtime 字节上限缺省 `512 * 1024 * 1024`（都由入参覆盖，所以不是硬编码常量）。导出侧另有一个小上限：编码后的导出请求最多 `8192` 字符（`MAX_TRAJECTORY_EXPORT_ENCODED_REQUEST_CHARS`）——**请求是承载者，不是数据本身**，所以它与 50 MiB 的 bundle 上限不是一回事。

这三行源码放在一起，能看出「默认值」在这套代码里的写法：

```ts
// src/agents/session-actor-memory-trajectory.ts
const cutoff = input.now - 14 * 24 * 60 * 60 * 1000;
const maxBytes = Math.max(1, Math.floor(input.maxGlobalRuntimeBytes ?? 512 * 1024 * 1024));

// src/commands/commands-export-trajectory.ts
const MAX_TRAJECTORY_EXPORT_ENCODED_REQUEST_CHARS = 8192;
```

一个是**时间窗**、一个是**字节窗**（`??` 兜底，入参优先），第三个是**字符窗**且写成真常量。三种写法的差别就是设计意图：前两个是「运行时可调的预算」，第三个是「协议上的硬边界」——8192 不是运维参数，是编码请求能安全穿过 URL / shell / IPC 的量级保证，所以它不开放覆盖。

## Snapshot and Git Backup

`src/snapshot/` 管理的是 **OpenClaw 数据库**（全局 state DB + per-agent DB）的快照与回滚，**不是 workspace 文件回滚**；两 provider 一契约 `SqliteSnapshotProvider{create,list,restoreFresh,verify}`，DB 身份角色分 `global|agent|generic`。

- **规范 copy 原语**：`createOpenClawSnapshotCopy` 做校验+紧凑 copy，转换时消毒（global 快照清 lease 行），并**嵌入会话 cold archives**；护栏 `assertNotUpdateCapturePath` 保证原始 update-capture 产物绝不进消毒备份或支持导出。
- **本地 provider**：目录 `<repo>/{global|agents/<id>|generic}/` 含 `manifest.json` + `database.sqlite`，manifest 带 sha256 / size / userVersion，拒 hardlink 与 symlink，权限 0700/0600 并带 `.pending` marker。
- **Git provider**：真 git repo（`git init` 或采纳 operator repo，必须在 state dir 之外且私密）。每次备份把每个库 snapshot copy 成**确定性文本 dump**（`manifest.json` + `schema.sql` + `tables/…`），**故意排除投影表**（`backup_runs` / `session_transcript_index_state`）以保幂等；staged 在 repo 外、拷进树、一条 scoped commit `openclaw backup <ISO>`。恢复走 `restoreGitBackupRef`（从 ref 物化到私密 tmp 重建 SQLite），校验走 `verifyGitBackupRef`（restore 到 scratch 逐表 digest 比对），push 前还有 guard 拒推含非备份 commit 的 repo。

调用方是 CLI `openclaw backup sqlite|git`，计划备份被 provisioned 成 Gateway cron job `openclaw-backup-scheduled`，结果账本 `backup_runs` best-effort 写。

**一条重要的事实修正**：updater / doctor 的回滚路径**不调 `src/snapshot`**——`openclaw backup create|verify|restore`（archive 形态）归 `src/infra/backup-create.ts`（config / credentials / sessions / workspace archive），同命令组但异 owner。`src/snapshot` 在 update 流里唯一的触点就是那条排除护栏。

## Data Plane Appendages

- **session-cards**：per-session 进度卡（markdown + checklist steps），落 per-agent `session_progress_cards`，按 `sessionKey` rev-bump replace-on-write，reset 留 tombstone；输入最多一个 `in_progress` step。经 agent tool `progress_card` / `update_plan`、Gateway RPC `progressCard.get/put` + `progressCard.changed` 事件、渠道 edit-streaming 摘要投影生效。
- **projects**：Gateway 可建会话 / worktree 的 git 仓库注册表，落共享 state DB 的 `projects` 表；每 agent workspace 自动浮现为合成 `workspace:<agentId>` 记录。

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核：

| 旧口径 | 实际 |
| :--- | :--- |
| 日志目录「170 文件」 | `src/logging/` **90 个非测试 `.ts`**（全目录 167 个 `.ts` / 621 KB） |
| 只写「trajectory recorder（`src/agents` 侧）」 | 另有独立目录 `src/trajectory/`（24 个非测试文件 / 211 KB）；表里补上这一行与各目录的非测试文件数 |
| 全页无代码块 | 补三行真实源码（14 天窗口、512 MiB 兜底、8192 字符硬边界），并用写法差异解释「可调预算」与「协议硬边界」 |
| 缺基线声明 | 页面顶部补 v2026.12.20 基线 |

## 读这一册要记住的三件事

1. **trajectory、transcript、`src/transcripts/` 是三样东西**：run 内部的执行事实、用户看到的对话、会议转写。混起来就会把「回放证据」当成「聊天历史」。
2. **抓包不是 MITM**：全局 `fetch` patch 抓的是明文 pre-TLS，`server.on("connect")` 是裸 TCP 隧道不终止 TLS；真正的 TLS-MITM 在 `src/secrets/egress-proxy/`。
3. **两种预算写法两种语义**：`??` 兜底的（14 天 / 512 MiB）是运行时可调的，写成常量且不可覆盖的（8192 字符）是协议硬边界。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) / [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) / [Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md)
- [Deployment](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Deployment.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/logging/`（90 个非测试文件 / 621 KB） | 日志落文件、`routeLogsToStderr()`、`enableConsoleCapture()`、脱敏模式 `"tools"` |
| `src/proxy-capture/`（23 / 167 KB） | `capture_sessions` / `capture_events` / `capture_blobs` 三表、`coverage.ts` 覆盖率清单、`ca.ts` |
| `src/transcripts/`（51 / 255 KB） | `meeting_transcript_sessions` / `utterances` / `summaries`、`startTranscripts`、`finalizeTranscriptCapture` |
| `src/trajectory/`（24 / 211 KB）+ `src/agents/session-actor-memory-trajectory.ts` | 14 天窗口与 512 MiB 全局上限 |
| `src/commands/commands-export-trajectory.ts` | `MAX_TRAJECTORY_EXPORT_ENCODED_REQUEST_CHARS = 8192` |
| `src/snapshot/`（18 / 207 KB） | `SqliteSnapshotProvider{create,list,restoreFresh,verify}`、manifest sha256、`restoreGitBackupRef` / `verifyGitBackupRef` |
| `src/infra/backup-create.ts` | updater / doctor 回滚路径真正的 owner（archive 形态，不是 `src/snapshot`） |
| `src/secrets/egress-proxy/` | TLS-MITM 的归属地，借用 `proxy-capture/ca.ts` |
| `extensions/diagnostics-otel` / `extensions/diagnostics-prometheus` | 外部导出插件，经 `plugins/services.ts` 注册为可信诊断监听者（本地 sparse 未检出该目录，未实测） |

## References

- [OpenTelemetry 文档（trace/metrics/logs 三信号的语义约定）](https://opentelemetry.io/docs/)
- [Prometheus：Exposition Formats（拉取端点的文本格式）](https://prometheus.io/docs/instrumenting/exposition_formats/)
- [SQLite：Write-Ahead Logging（事件表落盘的并发前提）](https://sqlite.org/wal.html)
- [OpenClaw 官方文档：诊断与日志](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/diagnostics)

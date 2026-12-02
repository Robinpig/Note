## Introduction

Hermes 的扩展面与「核心窄腰」不变式同源：**插件绝不碰 core**。新能力优先走 CLI 命令 + Skill、service-gated tool、插件或 catalog 里的 MCP server，而非塞进 `AIAgent`。本篇覆盖插件种类与发现机制、`plugin-catalog` 社区生态、cron（含 kanban 多 agent 工作队列）与 context files。机制总览见 [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)。

> 版本基线：main @ `7bdd2f4`（2026-11-29）源码级剖析。

## Plugins Never Touch Core

`plugins/AGENTS.md` 的铁律（Teknium, May 2026），源码原文：

```markdown
Plugins live in their own directory and work within the ABCs / hooks / `ctx` surface we provide.
A plugin MUST NOT modify `run_agent.py`, `cli.py`, `gateway/run.py`, `hermes_cli/main.py`, etc.
If it needs a capability the framework lacks, widen the **generic** plugin surface (new hook, new
ctx method) and have the plugin use it — never hardcode plugin-specific logic into core.
A hook with no concrete consumer is speculative infrastructure and is rejected.
```

core 绝不 import 某个内嵌插件，插件只用发布的 plugin API（`hermes_cli/data/plugin_api.json`、`ctx`）。现有 crossing 已基线化，新增由 `scripts/boundary_lint.py` 在测试套件里拦（不是 `scripts/check`）。

## Plugin Kinds and Discovery

`plugins/AGENTS.md` 的种类表（精简）：

| Kind | 位置 | 发现机制 | 关键差异 |
| :--- | :--- | :--- | :--- |
| General | `plugins/<name>/`、`~/.hermes/plugins/`、`./.hermes/plugins/`、pip entry points | `PluginManager`（`hermes_cli/plugins.py`），**later-wins** | hooks（`pre_tool_call`/`post_tool_call`/`pre_llm_call`/`post_llm_call`/`on_session_start`/`on_session_end`）、`ctx.register_tool`、`ctx.register_cli_command`、语言包 |
| Memory provider | `plugins/memory/<name>/` | bundled → `$HERMES_HOME/plugins/` → `./.hermes/plugins/` → entry points；**bundled-first** | 与 general 相反（防止 drop-in 遮蔽自带）；实现 `MemoryProvider` ABC |
| Model provider | `plugins/model-providers/<name>/` | `providers/__init__.py._discover_providers()`，**lazy**，首次 `get_provider_profile()` 才触发 | **last-writer-wins**（用户插件覆盖自带 profile）；`PluginManager` 只记录 manifest 不 import（避免双实例化） |
| Context engine / image-gen / delegation | `plugins/context_engine/`、`plugins/image_gen/`、`plugins/delegation/` | ABC + orchestrator + per-plugin 目录 | `plugins/delegation/default` 就是今天的 delegation routing |
| Platform adapter | `plugins/platforms/<name>/adapter.py` | gateway | `irc` 是 canonical 范例 |

发现时机坑：`discover_plugins()` 只作为 import `model_tools.py` 的副作用运行；任何不 import `model_tools.py` 就读插件状态的代码必须显式调用它（幂等）。运行中加载（install/enable/update）走 `discover_plugins(force=True)`，激活摘要由 `PluginManager.on_plugin_loaded` 发出——handlers 立即生效，tools/prompt 下一会话生效。

## Plugin Catalog

`plugin-catalog/` 是社区插件目录（Sep 2026 引入），有独立的准入规则（镜像在 developer guide）。`post_llm_call` 等 auxiliary LLM 调用（titling、compression、MoA、vision）从 `agent/auxiliary_hooks.py` 发 `pre_auxiliary_call`/`post_auxiliary_call`，**从不发** turn 级的 `pre/post_api_request`（#79733）。

## Cron

`cron/jobs.py`（job store）+ `cron/scheduler.py`（tick loop）。schedule 支持 duration（`"30m"`）、"every" 短语、5 段 cron、ISO one-shot。per-job 字段：`skills`、`model`/`provider` 覆盖、`script`（pre-run 采集脚本，stdout 注入 prompt；`no_agent=True` 让脚本成为整个 job；必须是 `HERMES_HOME/scripts/` 下的**文件**，拒绝 `script='echo hi'`）、`context_from`（串 job A 输出到 job B prompt）、`workdir`、`timezone`、`grace_minutes`、multi-platform delivery。

硬化不变量（防真实故障）：

- **Inactivity watchdog**：默认 600s idle（`HERMES_CRON_TIMEOUT` 覆盖，`0` = 无限）。是 idle 时间而非 wall-clock——卡住的 session 被硬中断，长但活跃 job 不被切。`cron/AGENTS.md` 原文：

```markdown
**Inactivity watchdog** on cron agent sessions (`_cron_inactivity_seconds()`): default 600s idle,
`HERMES_CRON_TIMEOUT` overrides, `0` = unlimited. It is idle time, not wall-clock — a stalled
session is hard-interrupted so it cannot monopolise the scheduler, while a long-but-active job
is never cut off.
```
- **Catch-up window** = period 的一半，clamp 到 120s–2h；`grace_minutes=0` 是真的「不追赶」（`0 == False` 陷阱，必须当有效值处理）。
- **Pinned timezone 拥有整条路径**：`compute_next_run` 解析 *job pin → profile zone*，每个 `next_run_at` 写点都要传 pin；漏一个就 burst re-run 或跳 slot。`_evaluate_due_job` 对 pinned job **跳过** `_repair_timezone_shifted_cron`（那个 repair 会误判而让 job 永不触发）。
- **Every recurrence accounted for**：`tick()` 在 dispatch **之前**推进 `next_run_at`（mid-run crash 下 at-most-once），并在同一次 save 里盖 `pending_slot`。

## Kanban

`cron/AGENTS.md`：Durable SQLite-backed board，让多 profile/worker 协作。dispatcher-spawned worker 用专门的 `kanban_*` toolset（schema footprint 在 kanban 任务外为零——footprint ladder 第 3 级）。

- **CLI**：`hermes_cli/kanban.py` facade + 14 个 `kanban_*.py`（boards / db / db_graph（任务初始化与分解）/ workspace …）。
- **Dispatcher**：长驻循环（默认 60s）回收 stale claim、提升 ready task、原子 claim、spawn 指派的 profile。默认**跑在 gateway 内**（`kanban.dispatch_in_gateway: true`）。
- `kanban_db.connect` 是它自己的连接 helper，不能 alias 到 `projects_db.connect`。

## Context Files and i18n

- **Context files**（`agent/prompt_builder.py`）只在启动时从 CWD 加载，有上限（`CONTEXT_FILE_MAX_CHARS` / 窗口动态上限）；拒绝工作目录外的 `AGENTS.md`。
- **i18n**（`agent/i18n.py` + `i18n_layers.py`）：`t(key)` 解析顺序（`agent/AGENTS.md` 原文）：

```markdown
`t(key)` resolves plugin packs (last registered wins) → user overlay `<home>/locales/<lang>.yaml`
(profile-scoped) → bundled `locales/<lang>.yaml` → the same for `en` → bare key; every layer is flat
dotted keys and may be partial. One merged dict per `(home, lang)` is cached; `reset_language_cache()`
(called by every pack registration and by `config set display.language`) drops everything.
```

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/Hermes/Gateway.md)
- [Skills](/docs/CS/AI/LLM/Agent/Product/Hermes/Skills.md)

## References

- [Hermes plugins 开发规范（plugins/AGENTS.md）](https://github.com/NousResearch/hermes-agent/blob/main/plugins/AGENTS.md)
- [Hermes cron 开发规范（cron/AGENTS.md）](https://github.com/NousResearch/hermes-agent/blob/main/cron/AGENTS.md)
- [Hermes 插件开发文档](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins)

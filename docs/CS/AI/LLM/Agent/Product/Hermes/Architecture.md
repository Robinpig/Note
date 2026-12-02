## Introduction

Hermes 的整体结构是**三层骨架 + facade/siblings 模块拆分 + 三条贯穿不变式**。理解任何一块之前，先记住这三条设计透镜（仓库根 `AGENTS.md`）：prompt 缓存神圣、核心窄腰、表面能力属于会话。

> 版本基线：main @ `7bdd2f4`（2026-11-29）源码级剖析。相对旧基线（2026-10-17）的纠偏：`AIAgent.max_iterations` 实际默认 `sys.maxsize`（无限），旧笔记的 `500` 是 **subagent 的默认值**；turn 循环已从「34 个顺序阶段」重构为 `_run_phase()` 裁决机。

## Three-Layer Backbone

```dot
digraph HermesLayer {
  rankdir=TB;
  node [shape=box, style=rounded];

  subgraph cluster_surface {
    label="入口层 / Surfaces";
    s1 [label="CLI: cli.py\nhermes_cli/*_mixin.py"];
    s2 [label="Gateway: gateway/run.py\nrun_*.py + 25+ adapters"];
    s3 [label="Desktop / Web / ACP\ntui_gateway + acp_adapter"];
  }

  subgraph cluster_core {
    label="核心层 / Core";
    c1 [label="run_agent.py::AIAgent\n(mixins assembled)"];
    c2 [label="agent/conversation_loop.py\nrun_conversation + _run_phase"];
    c3 [label="model_tools.py\nTool Dispatch + registry"];
  }

  subgraph cluster_backend {
    label="后端层 / Backends";
    b1 [label="persistence/\nSessionDB + FTS5"];
    b2 [label="tools/environments/\nlocal/docker/ssh/modal/daytona"];
    b3 [label="plugins/ + MCP catalog\n能力在边缘"];
  }

  s1 -> c1; s2 -> c1; s3 -> c1;
  c1 -> c2; c2 -> c3;
  c2 -> b1; c3 -> b2; c3 -> b3;
}
```

三种入口（CLI Session、Gateway Message、Cron Job）数据流不同，却共享同一套执行、存储、记忆与 Skill 机制——**轨迹统一保存，Evolve Loop 才能跨入口工作**。核心层的实际组装是 mixin 组合（`run_agent.py`）：

```python
class AIAgent(
    ClientLifecycleMixin, StreamDeliveryMixin, StatusOutputMixin, ApiRequestHooksMixin, ApiErrorSummaryMixin,
    InterruptControlMixin, TurnExplainersMixin, ActivityTrackingMixin, RateLimitCreditsMixin,
    SessionPersistenceMixin, CompressionFacadeMixin, TurnFacadeMixin, VisionMessagePrepMixin, ReasoningParamsMixin,
):
    """AI Agent with tool calling capabilities."""
```

`__init__` 里 `max_iterations` 的默认值实证（源码注释明确 shared with subagents）：

```python
def __init__(
    self,
    base_url: str | None = None, api_key: str | None = None, provider: str | None = None, api_mode: str | None = None,
    acp_command: str | None = None, acp_args: list[str] | None = None, command: str | None = None, args: list[str] | None = None,
    model: str = "",
    max_iterations: int = sys.maxsize,  # unlimited tool-calling iterations by default (shared with subagents)
```

## Facade + Siblings Layout

曾经的「god file」一律拆成 facade（公开入口 + 其他包 import 的名字）+ 主题模块。仓库根 `AGENTS.md` 的原文规范：

```markdown
A topic that outgrows its file becomes a folder: `<stem>/__init__.py` is the **facade** (its
docstring names each module's job, `__all__` is the surface, PEP 562 `__getattr__` only for a
measured startup cost or import hazard it names; no behaviour; `tools/connectors/` is the model),
`<stem>/<topic>.py` holds the code. Flat `<stem>_<topic>.py` siblings (`gateway/run.py`,
`tools/mcp_tool.py`) stay until touched.
```

实际落地：

- `run_agent.py`（AIAgent facade，由 13 个 mixin 组装）↔ `agent/turn_*.py`、`agent/conversation_loop.py`、`agent/agent_init.py`（构造）、`agent/compression_facade.py` …
- `cli.py`（HermesCLI REPL + slash 分发）↔ `hermes_cli/cli_*_mixin.py`
- `gateway/run.py` ↔ `gateway/run_*.py`（startup / busy / notifications / shutdown …）
- `model_tools.py` ↔ `tools/registry.py`（无依赖、被所有工具 import）

关键规则：complexity 按单元 ratchet——新函数 CC ≤ 20、≤ 300 行、嵌套 ≤ 6；文件 ≤ 2000 行；已超限的单元只能下降。import 放模块顶部，topic 模块互不 import facade（循环意味着共享名字应下沉）。

## Four Surfaces, One Core

同一套 agent core 暴露给多种表面，工具集按**会话**而非进程决定是否可用：

- **CLI / TUI**：`cli.py` + `hermes_cli/cli_*_mixin.py`；TUI 是 `ui-tui/`（Ink/TypeScript）+ `tui_gateway/`（Python JSON-RPC 后端，也服务桌面端）。
- **Messaging Gateway**：`gateway/` 单进程接 25+ 平台适配器，见 [Gateway](/docs/CS/AI/LLM/Agent/Product/Hermes/Gateway.md)。
- **Desktop / Web / ACP**：`apps/desktop`（Electron）；`gateway/platforms/api_server*` 提供 HTTP `/v1`；`acp_adapter/` 把 Hermes 暴露为 Agent Client Protocol 服务端。

「表面能力是会话的属性，不是进程环境」——源码 `tools/AGENTS.md` 的原文论证：

```markdown
Client and backend are separate machines: the desktop app may drive a locally spawned backend,
one over SSH, one behind URL + token, or Hermes Cloud, and only the first two carry
`HERMES_DESKTOP=1`. An env-keyed gate is a silent no-op on the other topologies.
- **The toolset is the surface gate.** Keep such tools off `_HERMES_CORE_TOOLS` and in a named
  toolset (`desktop_ui`, `project`); the GUI gateway's `_load_enabled_toolsets(platform)`
  folds it in when the session's platform says GUI.
```

## Process Model: One Process, Many Profiles

Hermes 用 **profiles** 实现多实例隔离：`~/.hermes/config.yaml`（设置）、`.env`（仅密钥）、`logs/`，全部经 `get_hermes_home()` 做 profile-aware 路径解析。关键约束：

- **一个进程服务多个 profile**。`os.environ`、模块全局、import-time 值都只持有「启动 profile」的值；任何在 turn 之外运行的代码（boot 探针、eviction、ticker、延迟回调、RPC、线程跳变、子进程派生）都必须显式绑定所属 profile scope——未绑定的读取是静默的默认 profile 泄漏。
- **Secret scope 条件式 fail-closed**。`get_secret` 的源码实证：全局 env 直接读 `os.environ`；有 scope 时查绑定映射；无 scope 时**仅当 multiplex 激活且无 launch scope**才抛 `UnscopedSecretError`，单 profile 部署仍读 `os.environ`（保证 cron 不 401）：

```python
def get_secret(name: str, default: Optional[str] = None) -> Optional[str]:
    if _is_global_env(name):
        return _environ_or(name, default)
    bound = _bound_secrets()
    if bound is not None:
        val = bound.mapping.get(name)
        if val is not None:
            return val
        return default if serves_routed_profile() else _environ_or(name, default)
    if is_multiplex_active():
        launch_scope = _LAUNCH_BODY_SCOPE.get()
        if launch_scope is not None:
            return launch_scope().get(name, default)
        raise UnscopedSecretError(name, "...must run inside a set_secret_scope(...) block...")
    return _environ_or(name, default)
```

- **隔离发生在 profile 之间**，子进程通过 `copy_context` 继承；子进程的 `UnscopedSecretError` 是 spawn-site bug，绝不靠 `os.getenv` fallthrough 掩盖。

## Update Pipeline

`hermes update` 是事务化的 `plan → snapshot → apply → restart → verify → report`：快照覆盖**每个** profile 且文件集一致；重启是 fleet-wide 且 drain-first；post-commit 失败走 follow-up（exit 0），回执写入 `logs/update_receipts/`。`update_handoff.py` / `update_serve_obligations.py` 是冻结兼容面——删名字会中途 brick 升级。

## Deployment

工具不在笔记本上裸跑，而是跑在 `tools/environments/` 的终端后端之一：local / docker / ssh / modal / daytona（AGENTS.md 当前列 5 个；旧笔记的 singularity 已不在 core 列表）。browser 另有 CDP / cloud 后端。还支持 nix（`flake.nix`）、Docker、Windows 原生、Android Termux。生产重建容器时，学到的 Skill/记忆靠快照存活（`snapshot.sh` 带凭据过滤器）。

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Hermes/AgentLoop.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/Hermes/Gateway.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/Hermes/Memory.md)
- [Extensions](/docs/CS/AI/LLM/Agent/Product/Hermes/Extensions.md)

## References

- [Hermes Agent 仓库根 AGENTS.md（main @ 7bdd2f4）](https://github.com/NousResearch/hermes-agent/blob/main/AGENTS.md)
- [Hermes Agent 架构文档](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture)
- [Hermes Agent 安装文档](https://hermes-agent.nousresearch.com/docs/getting-started/installation)

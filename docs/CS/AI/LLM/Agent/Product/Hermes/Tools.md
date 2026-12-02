## Introduction

Hermes 的工具系统遵循「**footprint ladder**」：先扩展现有代码 → CLI 命令 + Skill → service-gated tool（`check_fn` 回答可达性/opt-in，绝不在每会话暴露）→ 插件 → catalog 里的 MCP server → 最后才考虑新核心工具（fundamental、广有用、否则不可达）。核心工具因为随每次 API 调用下发，门槛最高。

> 版本基线：main @ `7bdd2f4`（2026-11-29）源码级剖析。纠偏：toolset 列表、终端后端、delegation 默认值均以当前源码为准（旧笔记的 singularity 已不在 core 后端表；orchestrator 需显式开启）。

## Registry and Discovery

`tools/registry.py` 无依赖、被所有工具 import；每个 `tools/*.py` 在 import 期调用 `registry.register()` 声明 schema/handler/toolset/可用性；`model_tools.py` 导入 registry 并触发 `discover_builtin_tools()`，再由 `run_agent.py` / `cli.py` / `batch_runner.py` 消费。源码注释实证这个无环链：

```python
"""Central registry for all hermes-agent tools: each tool file calls ``registry.register()``
at import to declare schema, handler, toolset membership and availability check;
``model_tools.py`` queries the registry instead of keeping parallel data structures.
Cycle-safe import chain: this module imports nothing from model_tools or tool files;
tools/*.py import it at module level; model_tools.py imports both; run_agent/cli import
model_tools."""
```

`register()` 在**注册期**就校验 schema（拒绝 list 型 parameters，避免污染每次 provider 请求而 400 在远离元凶处）：

```python
def register(self, name, toolset, schema, handler, check_fn=None, ..., override=False, ...):
    """Register a tool (called at import time by each tool file). ``override=True`` is an
    explicit opt-in for plugins replacing a built-in implementation; without it,
    cross-toolset shadowing is rejected."""
    if not isinstance(schema, dict):
        raise ValueError(f"Tool {name!r}: schema must be a dict, got {type(schema).__name__}")
    params = schema.get("parameters")
    if params is not None and not isinstance(params, dict):
        raise ValueError(f"Tool {name!r}: schema['parameters'] must be an object (JSON Schema dict)")
```

**所有 handler 返回 JSON 字符串**，除了交给模型像素的工具可返回多模态信封 `{"_multimodal": True, "content": [text, image_url…], "text_summary": str}`（`registry._normalize_handler_result` 只接受这个形状）。

## Toolsets and Selection

单一 `TOOLSETS` dict。当前 key（源码 `tools/AGENTS.md`，测试不 assert 列表）：`browser, clarify, code_execution, cronjob, debugging, delegation, discord, discord_admin, file, image_gen, kanban, memory, messaging, moa, rl, safe, search, session_search, skills, terminal, todo, tts, video, vision, web`。`_HERMES_CORE_TOOLS` 是每个平台基础 toolset 继承的默认包（不是死代码）——包含 `web_search / web_extract / terminal / read_file / write_file / patch / search_files / vision_analyze / browser_exec / execute_code / delegate_task / cronjob_manage / kanban_* / computer_use / manage_connections` 等。

选择逻辑的关键：**disabled toolset 最后减去**，保证组合 toolset 重新启用时也不会带出被禁工具（issue #17309）：

```python
def _select_tool_names(enabled_toolsets, disabled_toolsets, quiet_mode) -> set:
    tools: set = set()
    if enabled_toolsets is not None:
        enabled = list(enabled_toolsets)
        # Dispatcher-spawned kanban workers always get the lifecycle handoff tools
        if (os.environ.get("HERMES_KANBAN_TASK") and not _is_delegated_child_context()
                and _is_dispatcher_owned_worker() and "kanban" not in enabled):
            enabled.append("kanban")
        _apply_toolset_selection(tools, enabled, quiet_mode, disable=False)
    ...
    # Disabled toolsets are always subtracted LAST
    if disabled_toolsets:
        _apply_toolset_selection(tools, disabled_toolsets, quiet_mode, disable=True)
    return tools
```

`check_fn` 结果在 `registry.py::_check_fn_cache` 里按 `hermes_home_key()` 进程级 TTL 缓存——一个进程服务多个 session 与多个 profile，探针必须经 `agent.secret_scope.get_secret` 读凭据，绝不裸 `os.getenv`（那会用启动 profile 的 `.env` 回答所有人）。

## Tool Dispatch

`handle_function_call()` → `_execute_tool()` → `registry.dispatch()`。`_execute_tool` 负责把 task/session/conversation id 塞进 dispatch kwargs，并在 approval observability 上下文里经 tool-execution middleware 分发：

```python
def _execute_tool(function_name, function_args, original_args, ids, *, user_task,
                  enabled_tools, skip_tool_execution_middleware) -> Any:
    dispatch_kwargs = {"task_id": ids.task_id, "session_id": ids.session_id, "conversation_id": ids.conversation_id}
    if function_name == "execute_code":
        dispatch_kwargs["turn_id"] = ids.turn_id
        # Prefer the caller's list so subagents can't overwrite the parent's tool set via the process-global.
        dispatch_kwargs["enabled_tools"] = enabled_tools if enabled_tools is not None else _last_resolved_tool_names
    ...
    def _dispatch(next_args):
        if is_connector_name(function_name):
            return dispatch_connector_call(function_name, next_args, ids.tool_call_id, ids.turn_id, ids.task_id)
        return registry.dispatch(function_name, next_args, **dispatch_kwargs)
```

`_last_resolved_tool_names` 是 `model_tools.py` 的进程全局；`tools/delegate_tool.py::_run_single_child()` 在子代理执行前后 save/restore 它——读取者可能在委托期间看到暂时陈旧的值。

## Backends

终端后端在 `tools/environments/`：local / docker / ssh / modal / daytona（外加 managed_modal；`terminal_tool_backends.py` 是 name→variant 表，新增后端 = 加 sibling 或表项，绝不 `elif on backend name`）：

```python
from tools.environments.docker import DockerEnvironment as _DockerEnvironment
from tools.environments.local import LocalEnvironment as _LocalEnvironment
from tools.environments.managed_modal import ManagedModalEnvironment as _ManagedModalEnvironment
from tools.environments.modal import ModalEnvironment as _ModalEnvironment
from tools.environments.ssh import SSHEnvironment as _SSHEnvironment
```

每个 spawn 都经 `environments/local.py::build_subprocess_env` 构造环境；为 served profile 行动的子进程用 `served_profile_child_env(target_home=, inherit_credentials=)` 丢掉启动 profile 的 `.env` 残留（环境构造的集中化实现见 [Infrastructure](/docs/CS/AI/LLM/Agent/Product/Hermes/Infrastructure.md)）。后台进程 teardown **先信号父进程**（`process_registry_termination.py::_terminate_host_pid`：快照后代 → SIGTERM 记录的 parent → 等 `daemon_term_grace_seconds` 让它 reap 自己的子树 → 再 SIGTERM 幸存者 → SIGKILL 顽固者），绝不先杀后代（否则 Chromium zygote 中途被杀会 SIGTRAP core dump）。

Browser 用 CDP（`browser_exec` 经 browser-harness），CDP 端点优先级：operator `BU_CDP_*` > live `/browser connect` > `BROWSER_CDP_URL` > hybrid `::local` sidecar > cloud > local。MCP 客户端在 `mcp_tool_*.py`；MCP trust 是 **per-profile 记录**（`_record_scope_trust` 按 home 记，次级不继承启动 profile 的 trust）。

## Delegation

`tools/delegate_tool.py` 用隔离上下文 + 独立终端会话 spawn 子代理。形状：单任务（`goal` + 可选 `context`/`toolsets`）或批量（`tasks: [...]`，并发受 `delegation.max_concurrent_children` 限制，默认 10）。角色二选一：

```python
_ROLES = frozenset({"leaf", "orchestrator"})
def _normalize_role(r):
    r_norm = str(r).strip().lower() if r else "leaf"
    if r_norm not in _ROLES:
        logger.warning("Unknown delegate_task role=%r, coercing to 'leaf'", r)
        return "leaf"
```

- **leaf**（默认）：没有 `delegate_task` / `clarify` / `memory` / `send_message` / `cronjob`，保留 `execute_code`。
- **orchestrator**：保留 `delegate_task`，但需 `delegation.orchestrator_enabled` 开启且受 `delegation.max_spawn_depth`（默认 1）约束。源码实证——role 参数被忽略，实际 role 由开关 + 深度决定：

```python
role: str = "leaf",
# depth budget remains below max_spawn_depth. The `role` arg is ignored.
max_spawn = _get_max_spawn_depth()
effective_role = "orchestrator" if _get_orchestrator_enabled() and child_depth < max_spawn else "leaf"
```

配置键在 `delegation:` 下：`max_concurrent_children, independent_completions, gateway_mode, max_spawn_depth, child_timeout_seconds, orchestrator_enabled, subagent_auto_approve, ...`。**Stop fan-out**：一个 turn 的硬中断只到 `_active_children`；后台 unit 在 dispatch 时被 detach、故意存活（Teknium ruling：后台子代理独立于 spawn 它的对话）。只有显式 `/stop` 与 session close/reset 才结束它们。深度 >0 的委托总是同步。

## Approval

`tools/approval.py` 维护 session/permanent 两级批准集（`_session_approved` / `_permanent_approved_by_home`）。有 **denial breaker**：一个 session 连续 N 次 guardian DENY（默认 3，0 禁用）后，拒绝消息升级为 hard-stop。schema 描述禁止点名其他 toolset 的工具（那些工具可能不可用，模型会幻觉调用）——跨引用在 `model_tools.py::get_tool_definitions()` 里动态加入。

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [Architecture](/docs/CS/AI/LLM/Agent/Product/Hermes/Architecture.md)
- [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Hermes/AgentLoop.md)
- [Skills](/docs/CS/AI/LLM/Agent/Product/Hermes/Skills.md)
- [Extensions](/docs/CS/AI/LLM/Agent/Product/Hermes/Extensions.md)

## References

- [Hermes tools 开发规范（tools/AGENTS.md）](https://github.com/NousResearch/hermes-agent/blob/main/tools/AGENTS.md)
- [Hermes registry.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/tools/registry.py)
- [Hermes delegate_tool.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/tools/delegate_tool.py)
- [Hermes 添加工具文档](https://hermes-agent.nousresearch.com/docs/developer-guide/adding-tools)

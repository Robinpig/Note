## Introduction

Agent loop 是 Hermes 的心脏：一个 turn = 一次用户消息从进入到 `final_response` 的全过程。当前源码（main @ `7bdd2f4`）把它拆成 **`run_agent.py` 的 AIAgent facade + `agent/conversation_loop.py` 的驱动 + `agent/turn_*.py` 的阶段函数**，核心是一个 `_run_phase()` 裁决机。

> 版本基线：main @ `7bdd2f4`（2026-11-29）。纠偏：旧笔记的「34 个 turn_*.py 顺序阶段 / max_iterations=500」已过时——实际由 `_run_phase()` 分派，每个阶段返回 verdict（`.action` ∈ break/continue/return），`max_iterations` 默认 `sys.maxsize`。

## Loop Shape

`agent/AGENTS.md` 给出的收敛视图（同步循环 + 中断检查 + 预算 + one-turn grace call）：

```python
while (api_call_count < self.max_iterations and self.iteration_budget.remaining > 0) \
        or self._budget_grace_call:
    if self._interrupt_requested: break
    response = client.chat.completions.create(model=model, messages=messages, tools=tool_schemas)
    if response.tool_calls:
        for tc in response.tool_calls:
            messages.append(tool_result_message(handle_function_call(tc.name, tc.args, task_id)))
        api_call_count += 1
    else:
        return response.content
```

真实循环体（`agent/conversation_loop.py::_run_conversation_turn`）是裁决式的，每个阶段用 `_run_phase()` 包裹：

```python
while _prelude_action != "break" and (
    (s.api_call_count < agent.max_iterations and agent.iteration_budget.remaining > 0) or agent._budget_grace_call
):
    if _run_phase(begin_iteration, agent, s).action == "break":
        break
    _run_phase(prepare_iteration, agent, s)
    _run_phase(route_change_offload, agent, s)
    _run_phase(assemble_api_request, agent, s)
    _pg = _run_phase(run_preflight_gate, agent, s)
    if _pg.action == "return": return _pg.result
    if _pg.action == "break": break
    if _pg.action == "continue": continue
    _run_phase(announce_api_call, agent, s)

    early_result = _run_api_retry_loop(agent, s)
    if early_result is not None: return early_result
    ...
    _v = _run_phase(
        run_tool_round if s.assistant_message.tool_calls else finish_text_response, agent, s
    )
    ...
result = _finalize_from_state(agent, s)
```

`_run_phase()` 用反射把阶段函数声明的参数从 `_LoopState` 注入，并把 verdict 字段回写状态（只有 action/result 例外）：

```python
def _run_phase(fn, agent, state: _LoopState, **extra):
    params = _PHASE_PARAMS.get(fn)
    if params is None:
        params = _PHASE_PARAMS[fn] = tuple(p for p in inspect.signature(fn).parameters if p != "agent")
    verdict = fn(agent, **{n: extra[n] if n in extra else getattr(state, n) for n in params})
    latched = _LATCHED_VERDICT_FIELDS.get(getattr(fn, "__name__", ""), ())
    for f in fields(verdict):
        if f.name in ("action", "result"):
            continue
        value = getattr(verdict, f.name)
        if f.name not in latched:
            setattr(state, f.name, value)
        elif value:
            setattr(state, f.name, True)
    return verdict
```

## Phase Map

阶段函数在 `agent/turn_*.py`（按主题分文件，改一个阶段只碰一个 ~600 行文件）：`turn_preflight*` / `turn_iteration_prep` / `turn_request_assembly` / `turn_api_request` / `turn_api_call` / `turn_api_error` / `turn_response_*` / `turn_empty_response` / `turn_tool_round` / `turn_tool_validation` / `turn_overflow` / `turn_truncation` / `turn_scripted_prelude` / `turn_context_compaction` / `turn_recovery*` / `turn_retry_state` / `turn_stop_gates` / `turn_liveness` / `turn_usage` / `turn_final_response` / `turn_finalizer` / `turn_summary`。

工具轮次 `run_tool_round` 有一个关键持久化不变量——**persist-before-execute**（破坏性工具重启后 resume 必须看到已执行块）：

```python
def run_tool_round(...) -> ToolRoundVerdict:
    """Execute one tool round in the exact original order. Persist-before-execute is a
    durability invariant: resume must see the executed block if a destructive tool restarts
    Hermes; a failed canonical append ends the turn rather than running tools from
    process-only state."""
```

API 调用自身也有一层重试循环 `_run_api_retry_loop`（guard → build → call → check，错误处理器可 return 结果 / break / 重启）：

```python
while s.retry_count < s.max_retries:
    _ng = _run_phase(nous_rate_limit_guard, agent, s)
    if _ng.action == "return": return _ng.result
    if _ng.action == "break": return None
    try:
        _run_phase(build_api_request, agent, s)
        if _run_phase(perform_api_call, agent, s).action == "break": return None
        _rc = _run_phase(check_api_response, agent, s)
        ...
```

## Message-Flow Invariants

所有改动都对着这三条审（`agent/AGENTS.md` 原文）：

- **Prompt caching 不能破**：system prompt 在会话生命周期内字节稳定；唯一上下文变更是压缩。中途注入走 user message 或 tool result——skill slash 命令（`agent/skill_commands.py`）注入为 user message；子目录 `AGENTS.md` 提示追加到 tool result（`_MAX_HINT_CHARS = 32_000`，头尾截断，只记日志不排队告警）。
- **严格角色交替**：不连续两条同角色消息，不中途插入合成 user 消息。唯一例外是 `/steer`——作为独立 user 行跟在 tool result 之后（`assistant(tool_calls) → tool → user` 在所有 provider 路径合法）。cron 投递因此独立成会话。
- **Context files 只在启动时从 CWD 加载**，且有上限（`CONTEXT_FILE_MAX_CHARS` / 窗口动态上限）。绝不把安装树的 `AGENTS.md` 当项目上下文；子目录提示拒绝工作目录外的路径（`~/.codex/AGENTS.md` / `~/.claude/CLAUDE.md` 不会混入）。

消息用 OpenAI 格式 `{"role": "system|user|assistant|tool", ...}`，推理内容存在 `assistant_msg["reasoning"]`。**Agent-level tools**（`todo`、`memory` 等）在 `handle_function_call()` 之前被 `agent/tool_executor.py` 通过 `INLINE_TOOL_EXECUTORS` 表拦截：

```python
_RAW_INLINE_TOOL_EXECUTORS: dict[str, InlineToolExecutor] = {
    ...
    "memory": _memory,
    ...
}
# adding one: register in that table (no `if name == ...` chain)
```

## Compression

两层压缩（`agent/AGENTS.md`）：网关 session hygiene（**85%** 阈值）与 agent 的 `ContextCompressor`（**50%**，可配置 + 每模型覆盖 + provider 溢出后的 failure cooldown）。算法顺序：**先剪旧 tool 结果（无 LLM 调用）→ 选边界 → 用 auxiliary 压缩模型生成结构化摘要**。in-place compaction 保持单一稳定 session id。压缩是唯一 sanctioned 的 cache break。

手动 `/compress` 走 `agent/conversation_compression_manual.py::compress_now`（一个 parser 处理 `here [N]` / focus / `--preview` / `--aggressive`；各 surface 只解析自己的 argv、装 `after_messages`、渲染）。停滞的摘要流在 `auxiliary.compression.fallback_chain` 上重试一次，重复停滞则以确定性 fallback 摘要收尾——但**绝不在 lease/fence 之外提交 prune**。

## Model and Auxiliary Resolution

- Runtime provider/model 解析与优先级见 `website/docs/developer-guide/provider-runtime.md`；provider profile 是插件（`plugins/model-providers/<name>/`），`agent/model_metadata.py` 存上下文长度与能力。
- **Auxiliary（side-LLM）工作**——curator、vision、embedding、title 生成、session_search、压缩——统一经 `agent/auxiliary_client.py::_resolve_auto_route`，每个任务可在 config.yaml 的 `auxiliary:` 下 pin 自己的 `provider/model/base_url/reasoning_effort`。每次物理调用汇入 `_relay_sync_completion` / `_relay_async_completion` / `_relay_sync_stream`，由 `agent/auxiliary_hooks.py` 发 `pre_auxiliary_call` / `post_auxiliary_call`（observer-only、fail-open）；主循环的 `pre/post_api_request` 事件**不为 aux 调用触发**。

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [Architecture](/docs/CS/AI/LLM/Agent/Product/Hermes/Architecture.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/Hermes/Memory.md)
- [Evolve](/docs/CS/AI/LLM/Agent/Product/Hermes/Evolve.md)

## References

- [Hermes AgentLoop 实现（agent/conversation_loop.py, main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/conversation_loop.py)
- [Hermes agent/ 开发规范（AGENTS.md）](https://github.com/NousResearch/hermes-agent/blob/main/agent/AGENTS.md)
- [Hermes Agent Loop 开发文档](https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop)
- [Hermes Context Compression and Caching](https://hermes-agent.nousresearch.com/docs/developer-guide/context-compression-and-caching)

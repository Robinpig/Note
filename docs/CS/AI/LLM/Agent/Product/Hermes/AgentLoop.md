## Introduction

Agent loop 是 Hermes 的心脏：一个 turn = 一次用户消息从进入到 `final_response` 的全过程。当前源码（main @ `7bdd2f4`）把它拆成 **`run_agent.py` 的 AIAgent facade + `agent/conversation_loop.py` 的驱动 + `agent/turn_*.py` 的阶段函数**，核心是一个 `_run_phase()` 裁决机。

> 版本基线：main @ `7bdd2f4`（2026-11-29）。纠偏：旧笔记的「34 个 turn_*.py 顺序阶段 / max_iterations=500」已过时——实际由 `_run_phase()` 分派，每个阶段返回 verdict（`.action` ∈ break/continue/return），`max_iterations` 默认 `sys.maxsize`。

## Verdict loop at a glance

一次 turn 就是一个 verdict 阶段机：外层 `run_conversation` 管出口边界，内层 `_run_conversation_turn` 用 `_LoopState` 承载全部循环局部，每个 `turn_*.py` 阶段函数只声明自己需要的入参、返回一个 verdict，`_run_phase()` 按参数名注入、按字段名回填。工具调用走虚线回路进入下一轮迭代，文本收尾走 finalize 出口：

![Hermes AgentLoop verdict loop](/docs/diagrams/hermes_agentloop_verdict_loop.svg)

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

## Preflight gate

`run_preflight_gate` 在每次 API 调用前按原顺序跑一条 guard 链，它比较的是**完整组装后的请求**而非裸 `messages`（后者不含 `api_content`、插件注入、prefill、MoA 上下文、临时 system 文本）：

```python
def run_preflight_gate(agent, *, request_pressure_tokens, ...):
    v = PreflightGateVerdict(action="fallthrough", ...)
    _runtime_context_error = _ollama_context_limit_error(agent, request_pressure_tokens)
    if _runtime_context_error:
        v.final_response = _runtime_context_error
        v.failed = True
        v._turn_exit_reason = "ollama_runtime_context_too_small"
        append_message(messages, {"role": "assistant", "content": v.final_response})
        v.api_call_count -= 1
        agent._api_call_count = v.api_call_count
        with suppress(Exception):
            agent.iteration_budget.refund()
        v.action = "break"
        return v
    ...
    if (
        _last_preflight_pressure is not None
        and request_pressure_tokens >= _preflight_threshold
        and not _compression_warrants_another_preflight_pass(
            _last_preflight_pressure, request_pressure_tokens, _preflight_threshold
        )
    ):
        # Stop proactive retries this turn without consuming the shared overflow-
        # recovery budget; the provider's error handler may still compact.
        v._preflight_compression_blocked = True
    return run_preflight_compression(agent, v, compressor=_compressor, ...)
```

Ollama runtime context 太小时退款预算并 break；「压缩后进展不足」用 `_compression_warrants_another_preflight_pass` 判断，只封本轮的主动重试、不消耗共享 overflow 恢复预算。`_last_preflight_pressure` 在此消费后置 None，只由压缩 pass 重新 arm，避免拿旧数字比较。

`run_tool_round` 在真正执行前有完整的护栏链（validate → expand local batches → cap delegate / dedup → normalize provider tool call ids → mixed-batch 保留全部 call 只 dispatch 有效者），核心不变量是 **persist-before-execute**：破坏性工具重启后 resume 必须看到已执行块，canonical append 失败就结束 turn，而不是从进程内状态跑工具。

## State and budget

`_LoopState` 是整轮唯一的可变状态载体——它把过去散落在循环体内的局部变量收敛成 dataclass 字段，`_run_phase()` 用反射把阶段函数声明的参数名映射到字段。**新增一个阶段只需加字段 + 声明参数，不用改调度器**。字段分三层（`agent/conversation_loop.py`）：

```python
class _LoopState:
    # Fixed for the turn.
    user_message: Any
    system_message: Any
    moa_config: Any
    original_user_message: Any
    conversation_history: Any
    effective_task_id: Any
    turn_id: Any
    ...
    # Turn-scoped state (rebound by the phases).
    messages: Any
    active_system_prompt: Any
    current_turn_user_idx: Any
    ...
    # Per-iteration slots.
    request_logger: Any
    api_messages: Any
    tools_for_api: Any
    ...
    retry_count: int = 0
    finish_reason: str = "stop"
    response: Any = None
    assistant_message: Any = None
```

种子来自 `_CTX_FIELDS`——字段名去掉前导下划线从 `TurnContext` 取（`build_turn_context` 构造它），`_LoopState(... **{f.name: getattr(_ctx, f.name.lstrip("_")) ...})`。回填有两个例外：`action`/`result` 永远不写回状态（它们是控制信号），以及 `_LATCHED_VERDICT_FIELDS`——`handle_api_error` 的 `_provider_overflow_recovery_pending` 只能 latch True，不能清掉先前已 arm 的恢复标志。

预算是**双口径**，别混为一谈：

```python
# run_agent.py — 默认无限（工具调用迭代次数）
max_iterations: int = sys.maxsize,  # unlimited tool-calling iterations by default (shared with subagents)

# agent/iteration_budget.py — 线程安全的 consume/refund 计数器
class IterationBudget:
    """Each AIAgent (parent or subagent) holds its own IterationBudget: the parent's
    cap is max_iterations (default 500), each subagent's delegation.max_iterations
    (default 50), so total iterations across parent + subagents can exceed the parent's cap."""
    def consume(self) -> bool: ...   # 用满返回 False
    def refund(self) -> None: ...    # execute_code（程序化工具调用）迭代退款
```

`agent.iteration_budget` 由 `IterationBudget(agent.max_iterations)` 初始化，所以默认是 `sys.maxsize`（无限）；docstring 里的 500/50 是**配置上限口径**，不是默认值。`begin_iteration` 里先 `api_call_count += 1`，再判断 grace——`_budget_grace_call`（由截断续写阶段 arm）消耗掉标志而不吃预算，保证耗尽后仍有一次**无工具**的收尾调用，无论是否发过 checkpoint 警告都不扩硬预算。另有 `restart_count` 跨迭代存活（不像 `retry_count` 每轮归零），防止 redirect/压缩/重建反复 arm restart 导致无限退款、长期占住 turn lease。

## Exit envelope

`run_conversation` 是每个出口的统一信封——成功、partial/error、interrupt、retry 耗尽、tool-limit、preflight 超时、codex runtime 全部经它，保证 `{turn_id, current_turn_user_idx}` 与它寻址的 `messages` 在每次历史改写（包括 turn 后微压缩）之后一起盖章：

```python
def run_conversation(agent, user_message, ...):
    from agent.turn_context import export_current_turn_boundary
    from agent.turn_finalizer import fence_result_reply, settle_held_final
    from agent.prompt_cache_lifecycle import end_turn_prompt_cache_warming
    with native_turn_images(user_message):
        try:
            result = _run_conversation_turn(agent, user_message, ...)
        finally:
            end_voice_turn_route(agent)
            # Every turn exit (early returns included): a machine session stops warming;
            # a chat a person types into keeps its keep-alive budget while idle.
            end_turn_prompt_cache_warming(agent)
    fence_result_reply(result)
    lead_failed_turn_with_primary_auth(agent, result)
    settle_held_final(agent, result)
    result = export_current_turn_boundary(agent, result, user_message)
    ...
    return result
```

`fence_result_reply` 防 result 被重复消费，`settle_held_final` 执行 hold_stream transform 的延迟最终稿，`export_current_turn_boundary` 盖边界，`_close_durable_failed_turn` 关掉失败 turn 的 durable 记录。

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
- [Hermes 迭代预算（agent/iteration_budget.py, main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/iteration_budget.py)
- [Hermes Preflight gate（agent/turn_preflight_gate.py, main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/turn_preflight_gate.py)
- [Hermes agent/ 开发规范（AGENTS.md）](https://github.com/NousResearch/hermes-agent/blob/main/agent/AGENTS.md)
- [Hermes Agent Loop 开发文档](https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop)
- [Hermes Context Compression and Caching](https://hermes-agent.nousresearch.com/docs/developer-guide/context-compression-and-caching)

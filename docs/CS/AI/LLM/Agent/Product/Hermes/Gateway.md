## Introduction

消息网关让同一个 agent core 从 Telegram / Discord / Slack / WhatsApp / Signal / Email 等 **25+ 平台**对话，且跨平台连续。它还额外暴露 `api_server`（OpenAI 兼容 `/v1` 路由）、webhook 与 A2A 入口。本篇覆盖网关形态、双消息守卫、流式投递契约、`/login`、以及最棘手的 **profile scope**（多 profile 同进程服务）。机制总览见 [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)。

> 版本基线：main @ `7bdd2f4`（2026-11-29）源码级剖析。纠偏：平台数以 AGENTS.md 的 "25+ platform plugins" 为准（旧笔记的 27 是估计值）；网关**故意独立于桌面 app 存活**（`gateway run` 被 detached spawn，`hermes serve` 才随 app 死）。

## Shape

`gateway/AGENTS.md`：

```markdown
`gateway/run.py` is the facade; phases live in `run_*.py` (startup, adapters, inbound, turn, busy,
goals, notifications, shutdown, ...), sessions in `session*.py`, slash handlers in
`slash_commands_*.py` mixins, authorization in `authz_mixin.py`, adapters in `platforms/<name>.py`
over `platforms/base.py`. The gateway reads user YAML **raw** (`run.py` + `config.py`), not through
`DEFAULT_CONFIG`. Each adapter picks a base toolset (Telegram → `"messaging"`).
```

Slash 命令经 `_command_handler_table` 按名字查表，命令列在 `_IDLE_COMMANDS` 或 `_PLAIN_COMMANDS`（可在运行中到达）里——没有 `if canonical == ...` 链。

## Two Message Guards

agent 运行期间，inbound 消息连过两道守卫（`gateway/AGENTS.md` 原文）：

```markdown
(1) the **base adapter** (`platforms/base.py`) queues it in `_pending_messages` when
`session_key in self._active_sessions`; (2) the **runner** (`run.py`/`run_busy.py`) intercepts
`/stop`, `/new`, `/queue`, `/status`, `/approve`, `/deny` before they reach
`running_agent.interrupt()`. Any new command that must reach the runner while the agent is blocked
(approval prompts) MUST bypass BOTH guards and be dispatched inline — never via
`_process_message_background()`, which races session lifecycle.
```

## Streaming Delivery Contract

对 `draft_stream_is_message = True` 的适配器（如 Slack native streaming），一条 turn 只有**一个累积 native stream，stream 本身就是最终消息**。四条不变量（每条来自一次真实的 duplicate-final 事故）：

1. **Draft frames 前缀稳定**：第 N 帧必须是第 N+1 帧的字符串前缀；不在每次 tick 改草稿（无 fence-closing、无 cursor 后缀、无 tool 边界的 segment 重置）。
2. **消费者声明 final，适配器绝不猜**：`finish(final_text)` 携带完整 `final_response`；任何 post-stream 增量必须搭这个 payload，不能在 seal 后改 `final_response`（否则触发 corrective duplicate send）。
3. **Interim sends 带 `metadata["_interim_send"] = True`**：凡非 turn-final 的 `adapter.send()`（commentary、segment-tail flush）都要标记，否则 seal-interception 会用 interim 文本封流。seal-interception 在两个出口（`send()` / `send_for_platform()`）都有。
4. **按 edit 对账，不按 send**：在已封流旁投递 final（queued follow-ups、带媒体 final）先对 consumer 的 `message_id` 试 `edit_message`，无 editable 消息才 plain `send()`。

契约测试：`tests/gateway/test_stream_final_contract.py`（mutation-checked）。Slack ground truth：`chat.*Stream` 说标准 markdown 而非 mrkdwn；`stopStream.markdown_text` 是 APPEND；`startStream`/`stopStream` 是 Tier 2（~20/min）。

## Profile Scope

一个进程服务多个 profile，网关的 profile scope 是最复杂的部分：

- **每个 inbound event 先规范化身份**。`gateway/session_identity.py::resolve_identity` 对每个事件回答「哪个 bot 收到 / 谁可准入 / 在哪运行」一次，并把冻结的 `RoutingIdentity` pin 在 source 上（wire-invisible）。所有 ingress 路径在派生 key 前都先调这个 canonicalize seam——adapter 侧 `platforms/base.py::_canonicalize` 与 runner 侧 `run_adapters.py::_canonicalize`。multiplexing 下未解析的 identity（路由到未服务的 profile）在第一个 seam 被丢弃并记一条 WARNING，绝不 key 进 `agent:main`（`parked_route_refusal.drop_rejected_route`）。
- **transport_profile ≠ runtime_profile 是正常的**（共享 bot → 路由到卫星 profile）。
- **Secret scope、token lock 按 profile**；`/login` 只在真实 paired DM 可用，且绑定整个安装的 `providers.nous`，共享网关必须设 `allow_admin_from`。
- **Gateway lifecycle**：`hermes serve`（控制面，桌面 spawn 的子进程）随 app 死；`gateway run`（消息网关）故意 SURVIVE——serve 后端的 `/api/gateway/*` 以 detached（`start_new_session` / `DETACHED_PROCESS`）spawn 它，`before-quit` 的 SIGTERM 到不了它。网关把 `code_sha`/`code_version` 盖进 `gateway_state.json`（`status.py`）供 updater 校验 fleet。

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [Architecture](/docs/CS/AI/LLM/Agent/Product/Hermes/Architecture.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)
- [Extensions](/docs/CS/AI/LLM/Agent/Product/Hermes/Extensions.md)

## References

- [Hermes gateway 开发规范（gateway/AGENTS.md）](https://github.com/NousResearch/hermes-agent/blob/main/gateway/AGENTS.md)
- [Hermes gateway/run.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/gateway/run.py)
- [Hermes Gateway 开发文档](https://hermes-agent.nousresearch.com/docs/developer-guide/gateway-internals)

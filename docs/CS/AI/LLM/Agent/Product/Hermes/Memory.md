## Introduction

Hermes 的「记忆」是多层、跨会话、可检索的：少量关键事实随身（Session Context）、完整经历落盘（Episodic Archive）、可复用方法进 Skill。本篇覆盖 memory provider 插件体系、SessionDB 的 FTS5 全文检索、以及 secret scope / 多 profile 隔离。机制总览见 [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)。

> 版本基线：main @ `7bdd2f4`（2026-11-29）源码级剖析。纠偏：FTS5 的检索实现当前在 `persistence/conversation/search`（`SessionDB.search_messages` 委托给 `self._store.search.search_messages`），旧笔记的 `hermes_state_*.py`  sibling 家族描述已不是当前结构。

> 记忆的通用模型（分类、读写路径、隔离与生命周期）见 [Agent 理论 · Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)。

## Memory Provider ABC

`agent/memory_provider.py` 定义 `MemoryProvider`（ABC）+ orchestrator `MemoryManager`。插件通过一组生命周期钩子介入 turn，而不是直接改 core。ABC 的实际接口（源码）：

```python
class MemoryProvider(ABC):
    """Abstract base class for memory providers.
    - keep no profile-specific mutable state at module or class level, and never "rebind" a shared
    ...
    """

    @property
    def name(self) -> str: ...
    def is_available(self) -> bool: ...
    def initialize(self, session_id: str, **kwargs) -> None: ...
    def system_prompt_block(self) -> str: ...
    def prefetch(self, query: str, *, session_id: str = "") -> str: ...
    def queue_prefetch(self, query: str, *, session_id: str = "") -> None: ...
    def sync_turn(self, ...) -> None: ...
    def get_tool_schemas(self) -> list[dict[str, Any]]: ...
    def handle_tool_call(self, tool_name: str, args: dict[str, Any], **kwargs) -> str: ...
    def on_turn_start(self, turn_number: int, message: str, **kwargs) -> None: ...
    def on_session_end(self, messages: list[dict[str, Any]]) -> None: ...
```

`MemoryManager` 管理 provider 列表，并用单一 worker 的后台 executor 处理 end-of-turn sync/prefetch；futures 按 durability class（"write" / "prefetch"）分组，shutdown 时 FIFO drain：

```python
class MemoryManager:
    def __init__(self, *, external_prefetch_timeout: Optional[float] = None) -> None:
        self._providers: list[MemoryProvider] = []
        # Single-worker background executor for end-of-turn sync/prefetch, created lazily so ...
        # Futures by durability class ("write" / "prefetch") so shutdown can drain FIFO
```

## Lifecycle and Profile Scope

`agent/AGENTS.md` 对记忆生命周期的硬约束：

- **End-of-session memory extraction 与 provider `on_session_end` 在会话结束的任何地方运行**（turn、eviction、shutdown、`tui_gateway` teardown），而**调用方**先绑定所属 profile scope（`_run_release_in_profile_scope`、`_session_profile_runtime_scope`）；agent 绝不从 `os.environ` 推导 home——`Path(_session_db.db_path).parent` 是 ground truth。
- provider 的后台工作经 `memory_provider.py::spawn_context_thread` 启动（复制 contextvars），绝不用裸 `threading.Thread`；`title_generator.py` 是范式。
- **Cron session 默认 `skip_memory=True`**——memory provider 故意不在 cron 期间运行。
- egress 前对消息做脱敏：`memory_manager.py::_redact_messages_for_egress` / `_redact_for_provider`，URL 与凭据按规则 scrub，写进 provider 的内容不含 profile 私有信息。

## SessionDB and FTS5

`hermes_state.py::_SessionDB` 是会话持久化 facade，`search_messages` 委托给底层 store 的 FTS5 检索：

```python
def search_messages(self, ...):
    ...
    hits = self._store.search.search_messages(...)
```

存储与检索的基建背景（PM 环境、FTS5、ACP）见 [Infrastructure](/docs/CS/AI/LLM/Agent/Product/Hermes/Infrastructure.md)。`tools/session_search_tool.py` 的模块 docstring 实证检索形状（FTS5 按 lineage 去重 + adaptive detail 只 hydrate top result）：

```python
"""... FTS5 deduped by lineage, adaptive detail hydrates only the top result),
SEARCH-IN-SESSION (``query`` + ``session_id``; FTS5 scoped to that session's ...
"""
```

检索有几种 source 隔离：`HERMES_SESSION_SOURCE=tool` 的集成会话对 browse/search 隐藏；自动化 source 可检索但在 discover ranking 中降级到交互会话之下。还有 `_is_search_echo`——识别「命中只是因为之前的 agent 搜过这些词」而非真做了工作。

## Secret Scope and Profiles

`agent/secret_scope.py::get_secret` 的 fail-closed 是**条件式**的（详见 [Architecture](/docs/CS/AI/LLM/Agent/Product/Hermes/Architecture.md)）：单 profile 部署读 `os.environ`；multiplex 激活且无 scope 时抛 `UnscopedSecretError`。隔离发生在 profile **之间**，子进程通过 `copy_context` 继承。Delegated children 带 `delegation_context.py::DELEGATED_CHILD_ENV_MARKER`（值为 fenced Kanban board root，不是裸 flag）。

Honcho 辩证式用户建模等第三方 provider 以插件形式接入（`plugins/AGENTS.md`），不进 core；core 只依赖 `MemoryProvider` ABC。

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [Architecture](/docs/CS/AI/LLM/Agent/Product/Hermes/Architecture.md)
- [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Hermes/AgentLoop.md)
- [Skills](/docs/CS/AI/LLM/Agent/Product/Hermes/Skills.md)
- [Evolve](/docs/CS/AI/LLM/Agent/Product/Hermes/Evolve.md)

## References

- [Hermes memory_provider.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/memory_provider.py)
- [Hermes memory_manager.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/memory_manager.py)
- [Hermes hermes_state.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/hermes_state.py)
- [Hermes Session Storage 文档](https://hermes-agent.nousresearch.com/docs/developer-guide/session-storage)

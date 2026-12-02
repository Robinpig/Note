## Introduction

Hermes 把「核心窄腰、能力在边缘」贯彻到基础设施层：运行它的 Python 环境、SQLite 存储、容器镜像、对外协议适配，全都是可独立替换、可源码审计的部件，而非云厂商锁定件。本篇拆四个最容易被视为「黑盒」的差异化基建。

> 版本基线：main @ `7bdd2f4`（2026-11-29）源码级剖析。**纠偏（重要）**：旧笔记声称的 `native/fts5_cjk`（C 写 FTS5 扩展 + CJK bigram）与 docker 目录的 s6-rc + tini 多层 entrypoint，在当前 main 源码树**均未发现**（本地镜像全树 grep 无 `unicode61`/`bigram`/`fts5_cjk` C 源码，`docker/` 仅 `build_agent.py`）。FTS5 检索经 `persistence/conversation/search`，CJK 分词的具体实现无法从当前源码镜像核实——结论以源码为准，不沿用旧说法。release-age 护栏实测为 **3 天**（非 14 天）。

## PM：uv 系包/环境管理器

`pm/` 是 Hermes 自带的环境管理器（基于 uv），自动 provision Python 3.11，无需 sudo。安装器把 Python、Node.js、ripgrep、FFmpeg 与依赖交给它统一管理；`source ./activate` provision 并激活环境。`AGENTS.md` 的硬规则：

```markdown
- **Dependencies carry upper bounds** (`>=floor,<next_major`; git URLs and Actions pinned to a SHA);
  after editing `pyproject.toml` run `hermes pm lock` and commit `uv.lock`; never mutate a Hermes
  environment with raw pip/uv.
```

**release-age 护栏**：锁定依赖时拒绝过新的包（防止供应链投毒）。`pm/environment.py` 对「index 没上报上传时间」的报错原文：

```python
UNDATED_INDEX_HINT = ("the package index did not report upload times, which locking Hermes's "
                      "dependencies needs for its 3-day release-age check. Use https://pypi.org/simple "
                      "or a mirror that serves upload times (pip.conf index-url / UV_INDEX_URL), then retry.")
```

pnpm 侧有对应实现（`pm/pnpm_release_age.py`，`ERR_PNPM_STRICT_MIN_RELEASE_AGE_REQUIRES_SAVE`），`hermes pm` 的 update 会 prune workspace 的 release-age 排除项后重锁。

## Session Storage / FTS5

会话持久化在 `hermes_state.py::_SessionDB`，经 `persistence/` 接口（`persistence/conversation/search` 提供 `SearchHit` / `SearchSort`）。检索是 SQLite FTS5，带 lineage 去重与 adaptive hydrate（见 [Memory](/docs/CS/AI/LLM/Agent/Product/Hermes/Memory.md)）。`tools/session_search_tool.py` 有 `search_index_rebuild_status`——后台重建索引时查询会得到进度提示。CJK 分词的具体扩展（若存在）未在当前源码镜像中定位到，故不在此断言。

## ACP Adapter

`acp_adapter/` 把 Hermes 暴露为 Agent Client Protocol 服务端，供 VS Code / Zed / JetBrains 等 IDE 驱动。文件按职责拆开：`server.py` / `session.py` / `permissions.py` / `edit_approval.py` / `content.py` / `events.py` / `gateway_server.py` 等。危险命令审批经 ACP permission 桥接（`acp_adapter/permissions.py` 原文）：

```python
"""ACP permission bridging for Hermes dangerous-command approvals."""
def _build_permission_options(...):
    """Return ACP options that match Hermes approval semantics."""
    if not once_only and _permission_option_supports_kind("reject_always"):
        ...
def _map_outcome_to_hermes(outcome, *, allowed_option_ids):
    """Map an ACP permission outcome into Hermes approval strings."""
```

注意 Hermes 审批只有 allowed-once 类语义（reject_always 需 ACP SDK 支持 kind 才出现），这与 DSH 等产品的审批模型不同。

## Deployment Surfaces

当前源码树确认的部署入口：nix（`flake.nix`）、Docker（`docker/build_agent.py`）、Windows 原生安装器、Android Termux 签名 APT 仓库。终端后端在 `tools/environments/`（local/docker/ssh/modal/daytona/managed_modal）——Modal / Daytona 提供 serverless 持久化（空闲休眠、按需唤醒）。生产重建容器时，学到的 Skill/记忆靠 `snapshot.sh` 快照存活（带凭据过滤器排除 `.env`/token/secret）。

## hermes_platform

`hermes_platform/` 集中处理机器事实与可执行查找（`AGENTS.md`：「Machine facts and executable lookup go through `hermes_platform`」）。子进程的 secret/env 解析经 `environments/local.py::build_subprocess_env` 与 `env_passthrough.py`，避免在终端/MCP/ACP 各 spawn 点重复实现。

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [Architecture](/docs/CS/AI/LLM/Agent/Product/Hermes/Architecture.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/Hermes/Memory.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)

## References

- [Hermes pm 开发规范（pm/AGENTS.md）](https://github.com/NousResearch/hermes-agent/blob/main/pm/AGENTS.md)
- [Hermes acp_adapter（main）](https://github.com/NousResearch/hermes-agent/tree/main/acp_adapter)
- [Hermes 包管理文档](https://hermes-agent.nousresearch.com/docs/reference/package-management)
- [Hermes ACP Internals](https://hermes-agent.nousresearch.com/docs/developer-guide/acp-internals)

## Introduction

Skill 是 Hermes **自进化闭环的程序性记忆侧**：Agent 在完成任务后把可复用的方法沉淀成 `SKILL.md` 目录，下次相关任务按需加载。本篇覆盖两套 surface、frontmatter 规范、作者规范（由测试强制）、以及后台 curator 的生命周期。机制总览见 [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)。

> 版本基线：main @ `7bdd2f4`（2026-11-29）源码级剖析。纠偏：curator 的 staleness 阈值源码实测为 `stale_after_days=14 / archive_after_days=30`（interval 7 天、min_idle 2h），旧笔记的「7 天周期」只是 job interval，不是状态迁移阈值。

## Two Surfaces

`skills/AGENTS.md`：

- **`skills/`**——内置，默认可加载，按类别组织（`skills/github/`、`skills/mlops/`）。
- **`optional-skills/`**——较重/小众，随包发布但**不默认激活**；经 `hermes skills install official/<category>/<skill>` 安装（adapter `tools/skills_hub_official.py::OptionalSkillSource`）。类别含 `autonomous-ai-agents, blockchain, communication, creative, devops, email, health, mcp, migration, mlops, productivity, research, security, web-development`。

审 Skill PR 时看目录：重依赖或小众的进 `optional-skills/`。

## SKILL.md Frontmatter

`skills/AGENTS.md` 原文：

```markdown
`name`, `description`, `version`, `author`, `license`, `platforms` (OS gate: `[macos]`,
`[linux, macos]`, ...), `metadata.hermes.tags`, `metadata.hermes.category`,
`metadata.hermes.related_skills`, `metadata.hermes.config` (config.yaml settings the skill needs —
stored under `skills.config.<key>`, prompted during setup, injected at load). Top-level `tags:` /
`category:` are accepted and mirrored from `metadata.hermes.*` by the loader.
```

## Authoring Standards (HARDLINE)

由 `tests/skills/test_authoring_standards.py` 强制，新增/现代化的 Skill 必须全部满足。前两条（原文）：

```markdown
1. **`description` ≤ 60 chars, one sentence, ends with a period.** Long descriptions bloat listings
   and dilute attention when many skills load. State the capability, not the implementation; no
   marketing words ("powerful", "comprehensive", "seamless", "advanced"); don't repeat the name or
   the category name. 60 is the width the index shows by default (`SKILL_PROMPT_DESC_LIMIT`).
2. **Prose references native Hermes tools or the MCP servers the skill expects, in backticks**
   (`terminal`, `web_extract`, `read_file`, `patch`, `search_files`, `vision_analyze`,
   `browser_exec`, `delegate_task`). Never name shell utilities the agent has wrapped: `grep` →
   `search_files`, `cat`/`head`/`tail` → `read_file`, `sed`/`awk` → `patch`, `find`/`ls` →
   `search_files target='files'`.
```

## Curator (Skill Lifecycle)

`agent/curator.py` + `curator_backup.py` 实现后台 Skill curator。不变量（源码注释）：只碰 curator 管理的 Skill、**只归档不删除（可恢复）**、pinned 豁免。默认节奏：

```python
DEFAULT_INTERVAL_HOURS, DEFAULT_MIN_IDLE_HOURS = 24 * 7, 2  # 7 days
DEFAULT_STALE_AFTER_DAYS, DEFAULT_ARCHIVE_AFTER_DAYS = 14, 30
```

状态迁移（`agent/curator.py::_age_out`，active/stale/archived 三态）：

```python
if anchor <= archive_cutoff and current != _u.STATE_ARCHIVED:
    ...  # archived
elif anchor <= stale_cutoff and current == _u.STATE_ACTIVE:
    _set(name, _u.STATE_STALE, "marked_stale")
elif anchor > stale_cutoff and current == _u.STATE_STALE:
    _set(name, _u.STATE_ACTIVE, "reactivated")  # used again after going stale
```

三条防误伤逻辑：pinned / protected / locked 的 Skill 完全跳过；**never-active 的 Skill 以 `created_at` 为锚**，避免自我归档；`use_count == 0` 是「缺乏证据」而非 stale，年轻于 `stale_after_days` 的从未使用 Skill 绝不归档。curator 的 prompt 明确把「确定性 staleness pass」与 LLM 判断分开——LLM 只提建议，不做归档决定。

Skill 的积累来自 [Evolve](/docs/CS/AI/LLM/Agent/Product/Hermes/Evolve.md) 的后台 review：review prompt 要求「Be ACTIVE — most sessions produce at least one skill update」，但也警告不要变成「hoarding library」（一 session 一个 references 文件、把 PR 号/原文当内容）。目标形状是 CLASS-LEVEL skill：`SKILL.md` 放 always-on 规则，`references/` 放主题深度。

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)
- [Evolve](/docs/CS/AI/LLM/Agent/Product/Hermes/Evolve.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/Hermes/Memory.md)

## References

- [Hermes skills 开发规范（skills/AGENTS.md）](https://github.com/NousResearch/hermes-agent/blob/main/skills/AGENTS.md)
- [Hermes curator.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/curator.py)
- [Hermes background_review.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/background_review.py)
- [agentskills.io 开放标准](https://agentskills.io)

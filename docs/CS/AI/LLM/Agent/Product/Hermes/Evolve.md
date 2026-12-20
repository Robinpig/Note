## Introduction

Hermes 的差异化不在「能调多少工具」，而在 **agent 会随时间长大**：它跨会话沉淀 Skill 与记忆，并由一组**后台自治循环（autonomous loops）**持续维护、去重、复用这些资产。这条能力链是 Self-Evolving 理论的完整工程落地——它改的是 Harness 层的轻量结构（Skill 包、记忆条目、配置），**不更新模型权重，不属于参数进化**。

> 版本基线：main @ `7bdd2f4`（2026-11-29）源码级剖析。纠偏：review 的 memory/skill 范围由 `_PROMPT_NAME_BY_SCOPE` 路由（默认 skills-only），自动 review 在委托深度 >0 时直接跳过；managed local llama-server 后端的 review 会 defer 到机器空闲，不占用户 GPU。

## The Loop

每个 turn 结束后，agent 可 fork 一个独立的 review 会话（`agent/background_review.py`），把本轮对话快照交给 auxiliary 模型，决定写什么记忆、更新哪些 Skill。入口在 `run_agent.py::_spawn_background_review`：

```python
def _spawn_background_review(self, messages_snapshot: list[dict], review_memory: bool = False,
                             review_skills: bool = False, focus: Optional[str] = None, explicit: bool = False) -> None:
    """Post-turn review entry point: decide WHEN, then spawn.

    A review whose runtime is the MANAGED LOCAL llama-server is queued for machine idle (``defer: auto``)
    instead of hitting the user's GPU mid-session; everything else spawns immediately. ``explicit``
    (/refine) is user-initiated: it bypasses the automatic-only delegate, ``enabled`` and idle-defer gates.
    """
    if not host_feature_enabled("background_review"):
        return
    if not explicit and focus is None and getattr(self, "_delegate_depth", 0) > 0:
        return
    ...
```

review 的 scope 决定用哪个 prompt（默认 skills-only；`(False, False)` 也是 skills-only）：

```python
# (review_memory, review_skills) -> prompt attribute name; skills-only is also the default.
_PROMPT_NAME_BY_SCOPE = {
    (True, True): "_COMBINED_REVIEW_PROMPT", (True, False): "_MEMORY_REVIEW_PROMPT",
    (False, True): "_SKILL_REVIEW_PROMPT", (False, False): "_SKILL_REVIEW_PROMPT",
}
```

`spawn_background_review_thread` 返回 `(target, prompt)`，由**调用方**建 `threading.Thread`（保持对 `run_agent.threading.Thread` 的测试 patch 有效）；`focus`（`/refine [instructions]`）追加到 prompt 末尾：

```python
def spawn_background_review_thread(agent, messages_snapshot, review_memory=False,
                                   review_skills=False, focus=None, task_cfg=None, ...):
    if task_cfg is None:
        task_cfg = _background_review_task_config()
    name = _PROMPT_NAME_BY_SCOPE[(review_memory, review_skills)]
    prompt = getattr(agent, name, globals()[name])
    if focus := (focus or "").strip():
        prompt = (f"{prompt}\n\nThe user explicitly requested this review with the following "
                  f"focus — prioritize it over the general instructions above:\n{focus}")
    ...
    return _target, prompt
```

## Review Prompts

Memory 与 Skill 各有专门 prompt（`agent/background_review.py`）：

```python
_MEMORY_REVIEW_PROMPT = (
    "Review the conversation above and consider saving to memory if appropriate.\n\n"
    "Memory has " + _MEMORY_ROUTING_BLOCK +
    "If something stands out, save it once, in the right store, using the memory tool with the "
    "matching target. If nothing is worth saving, just say 'Nothing to save.' and stop."
)

_SKILL_REVIEW_PROMPT = (
    "Review the conversation above and update the skill library. Be ACTIVE — most sessions produce "
    "at least one skill update, even if small. A pass that does nothing is a missed learning "
    "opportunity, not a neutral outcome.\n\n"
    "Target shape of the library: CLASS-LEVEL skills, each with a SKILL.md of always-on rules and a "
    "small `references/` set of topical depth. Not a flat list of narrow one-session skills ..."
)
```

其中 `_LESSON_LAYER_BLOCK` 定义「什么是一个 Skill」并防止 hoarding library（每 session 一个 references 文件、把 PR 号/原文当内容）。用户纠正风格/格式、显式 "remember this" 都是一等 skill 信号。

## Curator：确定性维护

Skill 的 staleness 由确定性 pass 维护（不是 LLM 决定），详见 [Skills](/docs/CS/AI/LLM/Agent/Product/Hermes/Skills.md)。curator prompt 的硬约束原文：

```markdown
2. DO NOT delete any skill. Archiving (moving the skill's directory into
   ~/.hermes/skills/.archive/) is the maximum destructive action. Archives are recoverable;
   deletion is not.
3. DO NOT touch skills shown as pinned=yes. Skip them entirely.
3c. DO NOT archive or prune any skill marked `cron=yes` ... A cron job depends on it.
```

## /learn 与 Skill Bundles

- **`/learn`** 把任意来源（对话、URL、文件）蒸馏成 Skill，遵循 8 段 authoring 标准 + book-to-skill 布局（详见 skills/AGENTS.md 的 authoring 标准）。
- **Skill bundles** 让多个 Skill 以别名打包复用。
- **Periodic scheduler** 全进程单一定时器（`cron/scheduler.py`），驱动 curator 的 7 天 interval 与后台维护。

## Trade-offs

两条引擎的闭环、门控与优缺点一览（SVG 可在浏览器打开，另有同目录 HTML 交互版）：

![Evolve 双引擎闭环与优缺点](/docs/diagrams/hermes_evolve_loop_content_a3de1ecd4a6edae5322adb6fe0b07df7.svg)

### Advantages

- **缓存与成本控制**：同模型 review fork 与父会话在 system prompt / `tools[]` 上字节级一致，共享 `session_id` 前缀复用 prompt cache；输入预算取上下文窗口的 75%、上限 600k。异模型 routed 才退化为 `_digest_history`（保留最近 24 条、更早压成合成摘要）。
- **强隔离**：fork 完全 detach 持久化（不写 state.db、不跑 external memory provider）；压缩 detach fail-closed——`bind_session_state` 失败就保持压缩禁用，避免写回父会话。写工具 deny、只读工具白名单、自主维护走 `skill_manage` 校验；非交互下 `_bg_review_auto_deny` 把危险命令判 deny、`_bg_review_skip_secret` 跳过密钥弹窗，避免死锁。
- **确定性护栏**：curator 是纯函数状态机——pinned / cron 引用 / locked 的 skill 跳过、`use_count==0` 且新近活动的 skill 不归档、首次见到先 seed 时钟、配置值 <1 回退默认；支持 dry-run 只报告不变更。
- **可观测与路由**：verbose action 汇总、usage/cost 日志、结果分类为 none/skill/memory/skill+memory；managed local llama-server 后端 defer 到机器空闲，不占用户 GPU。

### Risks

- **写入质量依赖 auxiliary 模型**：review 判断写什么，prompt 要求 "Be ACTIVE"（多数会话都该有 skill 更新），可能产生噪音；`_LESSON_LAYER_BLOCK` 的存在正说明实际出现过 hoarding 倾向。
- **门控交织、排障困难**：feature flag / delegate depth / finite turn / safe worker / idle defer / approval 多层 early-return，多处只 log 或静默 return。
- **护栏与模型能力曾错配**：历史上 deny `read_file` / `search_files` 触发 denial storm（某部署 2 天约 142 次 deny + 204 次 read-before-write 拒绝），几乎饿死 self-improvement loop。
- **固定阈值可能误伤**：14/30 天不能适配高频迭代的 skill，pinned / locked 需人工标记。
- **整合默认关闭**：`consolidate` 默认 OFF，知识合并需手动触发，Skill 库可能碎片化。
- **缓存一致性脆弱**：换模型或路由即 cache 冷 + digest 有损，成本与效果双退化。
- **默认无人工审批**：引擎一 review 没有 dry-run（只有 curator 有），自主写入缺少默认关卡。

## Boundary

Evolve 改的是 Harness 层轻量结构，**不更新模型权重**，属于 [Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md) 的「上下文/记忆进化 + 轻量结构进化」。具体利弊权衡见上文 Trade-offs。

## Links

- [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Hermes.md)
- [Skills](/docs/CS/AI/LLM/Agent/Product/Hermes/Skills.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/Hermes/Memory.md)
- [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Hermes/AgentLoop.md)
- [Practice/Self-Evolving](/docs/CS/AI/LLM/Agent/Practice/Self-Evolving.md)

## References

- [Hermes background_review.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/background_review.py)
- [Hermes curator.py（main）](https://github.com/NousResearch/hermes-agent/blob/main/agent/curator.py)
- [Hermes Agent Loop 开发文档](https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop)
- [Nous Research 官方博客](https://nousresearch.com/blog)

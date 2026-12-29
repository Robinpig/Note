## Introduction

这里集中收录 Agent Theory 子树部分页面的核实过程、与既有材料的冲突项、未找到的条目与未确认项。正文只保留读者可用的结论；需要重新核实时从这里入手，不把工作笔记混进理论正文。

## Permission Verification

### Access Notes

> 本机可访问源：`code.claude.com`、`github.com`（HTML + git clone）、`opencode.ai`、`google-gemini.github.io`、`aider.chat`、`docs.cline.bot`、`openai.com/index`、`learn.chatgpt.com`（部分）。
> 不可访问：`docs.claude.com`（区域重定向）、`ai.google.dev`、`huggingface.co/api`、GitHub REST API（未认证即 403 限流，本次改用稀疏 clone 读源码）、`developers.openai.com` 与 `learn.chatgpt.com` 部分页面对 WebFetch 返回 Forbidden（改用 WebSearch 取官方页快照）。

### Conflicts with Existing Material in This Repository (Must Be Fixed)

| # | 本库记录 | 官方实为 | 严重度 |
| --- | --- | --- | --- |
| 1 | Claude Code managed settings Windows 路径 `C:\ProgramData\ClaudeCode\managed-settings.json` | **`C:\Program Files\ClaudeCode\managed-settings.json`**。官方文档明确写旧路径 `C:\ProgramData\...` **不会被读取** | **高**（企业策略静默失效） |
| 2 | DSH 基础配置 78 个插件条目 | **94 个**（`packages/bundle/base/cordis.patch.yml`，4 空格缩进 `- id:` 计数）。仓库 pushed 2026-10-03 | 中（计数过期） |
| 3 | DSH `minimal` preset 私有 realm 提供裸 `fs-local`（非 `fs-sandbox`） | **`minimal.patch.yml` 里已完全没有 fs 相关插件**（只有 `persona` + persistent shell/terminal group）。同时 **base 配置已改用 `fs-sandbox`**（`base/cordis.patch.yml:518`），不再是 `fs-local` | **高**（整条结论已失效） |
| 4 | Linux Agent 沙箱主流做法是 Landlock + seccomp | **当前主流是 bubblewrap**。Codex 默认 `bwrap + seccomp`，Landlock 是 `use_legacy_landlock` legacy 回退；Claude Code 文档完全不提 Landlock；DSH 是 `bwrap/Landlock` 并列 | 中 |
| 5 | Codex 等待审批期间「连接断开」默认 Abort | 源码支持「**超时 → 拒绝**」「用户 Abort → TurnAborted」「`ReviewDecision::default() == Denied`」；**「连接断开」未查到官方对应表述** | 中（机制描述需精确化） |
| 6 | Claude Code 权限模式四选一 | 实为**六个**：`default` / `acceptEdits` / `bypassPermissions` / `plan` / **`auto`**（后台分类器审查）/ **`dontAsk`**（自动拒绝）。后两个是本库未收录的新增模式 | 中 |
| 7 | Codex `approval_policy` 含 `untrusted` | 官方 config-reference 标注 **`on-failure` is deprecated**；HIPAA 文档写 "Don't set `approval_policy = "untrusted"` directly; Codex and ChatGPT Work no longer support that setting"，但 `untrusted` 仍在 enum 与 `allowed_approval_policies` 中。**文档内部存在不一致** | 低（官方自身矛盾，需注明） |

---

### Permission Items Not Found

1. ~~**Codex `features.use_legacy_landlock` 的官方页面原文**。~~ **已解决（2026-10-05 补）**：官方 `codex-rs/core/config.schema.json` 中存在 `$.features.use_legacy_landlock`（`{"type": "boolean"}`），紧邻的还有 `$.features.use_linux_sandbox_bwrap`。两条路径均在 `[features]` 表下。源码链路：`core/src/tools/sandboxing.rs:418` → `config().use_legacy_landlock()`（`thread_manager_tests.rs:1374` 可见调用点）→ `tools/runtimes/{unix_escalation,apply_patch}.rs`。此前列为未查到的原因是只搜了 `config.md` / `config-reference` 的网页快照，**没查仓库内的生成 schema**——教训：官方仓库里的机器可读 schema 比文档页更权威。
2. **Codex「审批等待期间连接断开」的 fail-closed 官方表述**。源码只证实超时与 Abort 路径。
3. **Codex `codex sandbox landlock` 别名的官方文档原文**。仅见于 WebSearch 快照的一句括注「the platform helpers have aliases (for example `codex sandbox seatbelt` and `codex sandbox landlock`)」，未取到独立章节。
4. **Claude Code 审批等待期间 SSH/网络断开的 fail-closed 表述**。文档只覆盖 `dontAsk`、`failIfUnavailable`、选 `No` 停 turn 三种。
5. **Claude Code 各沙箱/权限设置键的精确类型与默认值**。`settings-reference.md` 正文在 `modelSettings` 条目处截断，`Permission settings` 与 `Sandbox settings` 详细分节未取到。已确认存在的键名 38 个沙箱键 + 15 个权限键，但**默认值逐项未证实**（例外：`autoAllowBashIfSandboxed` 默认 `true` 已从 sandboxing.md 确认）。
6. **DSH 企业级 managed/强制策略层**。仅有 Bundle/Profile/home patch/CLI 四层 patch，未查到独立的组织级强制下发机制。
7. **OpenCode 的企业管控层**与 fail-closed 显式机制。
8. **Cursor 官方权限/沙箱文档**。未查到专页。
9. **Muse Glimmer / Siren AgentDojo 的 Meta 官方模型卡原文**。28.4% 数字在 4 个独立二手源一致复现且标注 self-reported，但 `huggingface.co/api` 与 Meta 一手页面本机不可访问，未能取到一手确认。
10. **`permissions.disableAutoMode` 与顶层 `disableAutoMode` 的确切层级**。`settings-reference` 索引中两者同时出现（顶层 `disableAutoMode` 与 `permissions.disableBypassPermissionsMode`），而 `managed-settings` 的「只能由受管来源设置」表中又出现顶层 `allowManagedPermissionRulesOnly`。层级归属未能完全确定。
11. **Codex `untrusted` approval policy 的当前状态**。官方 config-reference 的 enum 含它、HIPAA 文档说「不再支持」，**官方两处表述冲突**，未找到解释性变更说明。

### Blocks Bypassed via Alternative Paths (for Later Review)

| 目标 | 封锁情况 | 实际使用 |
| --- | --- | --- |
| `code.claude.com/docs/en/sandbox` | 404（正确路径是 `sandboxing.md`） | 正确路径直取成功 |
| `docs.claude.com` | 区域重定向拦截 | 全程改用 `code.claude.com` |
| `developers.openai.com/codex/*` | WebFetch 返回 Forbidden | WebSearch 官方页快照，取到 security / sandbox / config-reference / managed-configuration / rules / config-advanced / permissions 全文 |
| `learn.chatgpt.com/docs/*` | WebFetch 部分 fetch failed | WebSearch 快照兜底 |
| `raw.githubusercontent.com` | 本机不可达（HTTP 000） | GitHub REST API → 限流 → **稀疏 clone**（`--depth 1 --filter=blob:none --sparse`）直读源码，此路径最可靠 |
| GitHub REST API | 未认证 403 限流 | 同上 |

**一条方法论教训**：Codex 的 `use_legacy_landlock` 一开始在「未查到项」里，因为只搜了 `config.md` 与 config-reference 的**网页快照**。后来在克隆下来的仓库里找到 `codex-rs/core/config.schema.json`，里面是机器可读的完整配置 schema，`$.features.*` 全部键名与类型一应俱全。**官方仓库里的生成 schema 比文档页更权威**——文档页会截断、会滞后，schema 不会。下次核实配置项应优先找 schema 文件。

### Incidental Verification (for [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md) cross-reference)

[Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md) 的未查到项里有一条「DSH `minimal` preset 不加载 compaction」，本轮克隆源码时可确认：

- `packages/bundle/web-app/presets/minimal.patch.yml` 中 `compaction` 出现 **0 次**，只含 `persona` + persistent shell/terminal group；
- `standard.patch.yml` 中出现 5 次，其中 `compaction-basic`、`command-compact`、`tool-result-pruner` 被包在一个 `isolate: { compaction: true, toolResultPruner: true }` 的 `cordis:group` 里（各自独立 realm），`tool-result-pruner` 带 `thresholdChars: 8192` / `headChars: 4096`；
- `base/cordis.patch.yml` 里有 `compaction-basic`（L341）、`compaction-tool-result-pruner`（L419）、`compaction-image-offload`（L428）三个条目。

**结论：`minimal` 确实不加载 compaction，该条记录成立**，可从 Compaction 的未查到项中移出。

## Compaction Verification

### Compaction Items Not Found

以下内容在本次核实中**未能从官方源确认**，正文中未据此下结论：

- **Claude Code 自动压缩的精确算法**：官方只说「当对话达到 auto-compact window 时压缩」「先清旧工具输出再摘要对话」，**未公开**折叠区间的选择算法、保留多少最近轮次、以及摘要请求的具体构造（除「同 system prompt + tools + history + 尾部指令」外）。Claude Code 为闭源产物，无源码可查。
- **Claude Code 的 `reserved` / `retainTokens` 类配置项是否存在**：官方只暴露 `CLAUDE_CODE_AUTO_COMPACT_WINDOW`、`/autocompact`、`CLAUDE_CODE_DISABLE_1M_CONTEXT`、`CLAUDE_CODE_MAX_CONTEXT_TOKENS`。是否存在等价的「保留 token 预算」配置项**未查到**。
- **OpenCode 的 `/compact` 是否真为 `/summarize` 别名**：源码中确认了 `compaction` / `title` / `summary` 三个隐藏 agent 与 `compaction.{auto,prune,tail_turns,preserve_recent_tokens,reserved}` 配置，但**未找到** `/summarize` 别名的定义（可能在 TUI 层，未检索到）。`opencode.ai/docs/compaction` 返回 404，站点 TLS 在本机握手失败（curl exit 60），`small_model` 是否被 compaction 实际调用**未能从运行时确认**（只确认了 `getSmallModel` 的存在与「用于 title generation 之类任务」的描述、以及压缩的模型解析不经过它）。
- **Pi 的 `headroom` 扩展**：**未查到官方来源**。`pi.dev/docs/latest/extensions` 全文**零次**出现 `headroom` 或 `vcc`；GitHub 仅有 0–1 star 的第三方仓库（`irfansofyana/pi-headroom-ext`、`alex77g/headroom-pi-learn` 等），其中 `pi-headroom-ext` **无 README**。本库记录的「`headroom`（本地代理压缩，断连自动直通）」**无法核实**，建议删除或标注待考。`pi-vcc` 则已完整核实（见正文）。
- **「两级水位」的官方定义**：DSH 官方文档与 Agent Notes 中**均未出现**该术语。源码中对应的是 `CompactionTrigger` 的两个入口（`pressure` / `context-overflow`），本库笔记的「改进方向」表述**已过时**——该改进已落地为双入口，但形态是「前瞻 + 兜底」而非双水位线。
- **Codex 各模型的 `auto_compact_token_limit` 默认具体数值**：官方配置参考只说「unset uses model defaults」，**未给出per-model 的默认数值表**。`model_auto_compact_token_limit = 64000` 出现在 Sample Configuration 的**注释示例**中，不能确认是任何模型的真实默认值。
- **各家压缩的定量能力损失评测**：除 `pi-vcc` 自带基准（1,884 会话、97.6% 中位缩减）外，**未查到**任何厂商发布的、有公开方法学的「压缩前后任务成功率」对照评测。Codex 与 Claude Code 仅有定性警告。
- **Claude Code 的 microcompact**：在 `code.claude.com/docs` 全文（含 skills、how-claude-code-works、troubleshooting、commands、context-window）**零次**出现 `microcompact`。可能已改名、移除或仅存在于实验特性，**未查到**。
- **Codex 的 `remote` 压缩细节**：`compact_remote_v2*.rs` 存在但本轮GitHub API 触发速率限制，未读取实现细节，故正文只列出「存在 local/remote 两种实现」而不描述其行为。
- **DSH `minimal` preset 不加载 compaction**：已由 Permission 核实确认（见上），`web-app/presets/minimal.patch.yml` 中无 compaction。

## Cloud Verification

### Cloud Not Verified

1. **各家的并发会话上限与会话最长存活时间**。文档只给「用量计入套餐」，未给统一口径。
2. **Claude Code 云会话的状态口径**。docs 页仍写 research preview，而 2026-09-24 有「结束预览、正式上线」的公告转述——两处不一致，引用时以 docs 为准。
3. **Codex「云端（旧版）」的弃用时间表**。官方只写「计划弃用」，未给日期；新版是 cloud environments 与 Agents API 的自托管执行器。
4. **Cursor 自托管 worker 的隔离强度**。文档只说执行下沉到你的机器，未说明是否 VM 级隔离。
5. **Copilot cloud agent 的防火墙默认规则明细**。只确认可禁用 / 自定义，未取到默认允许列表。
6. **Google Jules 之后的替代路径**。官方公告是 Jules 于 2026-12-31 关停（2026-11-11 起只读），经验并入 Google Antigravity；Antigravity 的托管执行面细节本轮未核。
7. **全托管服务端的调度与租户隔离实现**。Anthropic 与 OpenAI 的 harness、队列、配额逻辑闭源，本节只做到接口级；执行面能源码级核实的只有 OpenAI 开源的 `exec-server`。

## Links

- [Agent Theory 索引](/docs/CS/AI/LLM/Agent/README.md)
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)
- [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md)
- [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)
- [Cloud](/docs/CS/AI/LLM/Agent/Theory/Cloud.md)

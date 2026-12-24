> 版本基线：v1.5.2（commit `b4afdddf`，2026-11-10 发布）。事实以 GitHub `earendil-works/pi` 该 tag 与本地 `E:/Projects/pi-1.5.2` 源码为准，结论以代码为准、非以文档为准。本篇是记忆机制的**总览**：只建立分类框架与边界，每类载体的实现细节归对应分册（[Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md) / [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md) / [Durable](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md) / [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)），本篇不重述。

## Introduction

在 [Agent 理论](/docs/CS/AI/LLM/Agent/Theory/Agent.md)里 Memory 是四构成（Loop / Tools / Memory / Harness）之一，职责是"把每次执行结果存下来供下一轮读取"，让循环不是每轮全新开始。落到 Pi，一个反直觉的事实先行：**Pi 没有名为 memory 的子系统**——全库搜 `memory` 命中的几乎全是 `InMemoryXxx`（`InMemoryAuthStorage` / `InMemorySettingsStorage` / `SessionManager.inMemory()`），这些恰恰是**不持久化**的实现（测试、in-memory 会话、无文件 I/O 模式）。Pi 的"记忆"是散落在若干独立机制里的组合能力，本篇把它们收拢到一个框架下。

三个必须先摆正的点：

- **记忆 ≠ 单一存储**：Pi 没有 `~/.pi/agent/memories/` 这类长期记忆目录，也没有向量库或用户画像文件；"记住"这件事由会话树、投影、压缩、上下文文件、扩展持久化分别在各自作用域内完成。
- **生产路径无跨会话长期记忆**：关掉终端、开新会话，上一会话的内容不会自动回来——恢复靠 `/resume` 显式选一个历史会话文件，而非一个全局记忆库。
- **`InMemory*` 是反记忆**：它们是为"不留痕"设计的（不聊天不留 session 文件、测试隔离、--no-session 内存会话），别与"记忆机制"混淆。

> 记忆的通用模型（分类、读写路径、隔离与生命周期）见 [Agent 理论 · Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)。

## Memory Layers

把 Pi 的记忆按"存活范围 × 是否进模型上下文"切成五类，边界一目了然：

| 载体 | 存活范围 | 进模型上下文 | 实现方式 | 详述分册 |
| :--- | :--- | :--- | :--- | :--- |
| 上下文投影 | 单次请求 | 是（当轮 messages） | `buildSessionProjection` 现算，不存状态 | [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md) |
| 会话树 entry | 单会话（跨轮、跨重启） | 部分是 | append-only JSONL + `leafId` | [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md) |
| 压缩摘要 / 分支摘要 | 单会话 | 是（user 角色回注） | `compaction` / `branch_summary` entry | [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md) |
| 上下文文件 | 跨会话（全局 + 项目） | 是（system 提示 section） | AGENTS.md / SYSTEM.md 层级发现 | [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md) |
| 扩展持久化 entry | 单会话（reload 可重建） | `custom` 否 / `custom_message` 是 | `custom` / `custom_message` / `context_edit` entry | 本篇 `Extension Memory` |

外加一条**支线**：`pi-durable` 用 `Storage` 后端 + `head`/`edits` 表达上下文边界，是"下一代"持久化记忆框架，但生产 coding-agent 未采用其 Harness——见 [Durable](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md)。

```dot
digraph pi_memory {
  rankdir=TB;
  node [shape=box, style=rounded];

  subgraph cluster_session{ label="会话记忆（单会话，JSONL 树）";
    proj [label="上下文投影\n单次请求现算"];
    entry [label="session entries\nappend-only 树"];
    comp [label="compaction / branch summary\n摘要 checkpoint"];
    custom [label="custom / custom_message\ncontext_edit"];
  }
  subgraph cluster_cross{ label="跨会话记忆";
    ctxfile [label="AGENTS.md / SYSTEM.md\n全局 + 项目层级"];
  }
  subgraph cluster_offline{ label="支线：durable 框架";
    storage [label="Storage 后端\nhead / edits 边界"];
  }

  entry -> proj [label=" 投影"];
  comp -> proj [label=" 摘要回注"];
  custom -> proj [label=" custom_message"];
  custom -> entry [label=" 追加"];
  ctxfile -> proj [label=" system section"];
  storage -> proj [label=" 未接入生产", style=dashed];
}
```

## Working Memory: Projection, Not State

Pi 的关键设计是**上下文不是被存下来的状态，而是读取时现算的投影**。一次请求的 messages 由 `buildSessionProjection` 沿 `leafId → root` 路径临时算出，`buildContextEntries` 在路径上做压缩感知筛选——遇到最新 `compaction` 只保留它和 `firstKeptEntryId` 之后的 entry。所以"工作记忆"没有独立存储，它每次都从会话树重新推导。这带来两个后果：

1. **分支相对**：把 `leafId` 移到旧节点再往下走，投影立刻变成另一条路径的上下文，被放弃分支的消息从模型视野消失，但原始 entry 仍在文件里。
2. **压缩不删历史**：`compaction` entry 只是追加的 checkpoint，导出、检索、计费看到的都是全量历史，压缩只改变"喂给模型的是哪一段"。

细节与源码片段见 [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md) 与 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)。

## Consolidation: Compaction and Branch Summary

会话越来越长装不进窗口时，Pi 用两类**同源摘要**做"记忆巩固"：`compaction`（阈值或 `/compact` 触发，摘要旧消息腾空间）与 `branch_summary`（`/tree` 切换分支时把被放弃路径的工作带进新分支）。判据是一条不等式 `contextTokens > contextWindow - reserveTokens`（默认 `reserveTokens=16384`、`keepRecentTokens=20000`）。

两个容易记错的点：摘要以 **user 角色**回注（外面包固定 `<summary>` 前缀后缀），不是塞进 system；`toolResult` **永不作切割点**，因为它必须跟着自己的 tool call。摘要生成是一次性 prompt、带独立路由 ID 且不写 prompt-cache，避免污染正常会话缓存。完整链路见 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)。

## Persistent Instructions: Context Files

跨会话"记得住"的那部分主要靠**上下文文件**，从 agent 目录（`~/.pi/agent`）、工作目录及其父目录递归发现，单目录按 `["AGENTS.override.md", "AGENTS.md", "AGENTS.MD", "CLAUDE.md", "CLAUDE.MD"]` 取第一个存在的文件：

```ts
function loadContextFileFromDir(dir: string): { path: string; content: string } | null {
	const candidates = ["AGENTS.override.md", "AGENTS.md", "AGENTS.MD", "CLAUDE.md", "CLAUDE.MD"];
	for (const filename of candidates) {
		const filePath = join(dir, filename);
		if (existsSync(filePath)) {
			try {
				if (!statSync(filePath).isFile()) {
					continue;
				}
				return {
					path: filePath,
					content: stripBom(readFileSync(filePath, "utf-8")),
				};
			} catch (error) {
				console.error(chalk.yellow(`Warning: Could not read ${filePath}: ${error}`));
			}
		}
	}
	return null;
}
```

这些文件内容被渲染进 system 提示的 `project_context` section。两个反直觉点：`AGENTS.override.md` 只替代**同目录**那份，不屏蔽其它目录；上下文文件发现**不需要 project trust**（拒绝信任项目也不让它的 AGENTS.md 失效，一律按不可信输入对待）。`SYSTEM.md` / `APPEND_SYSTEM.md` 则相反——项目的那份只在项目受信任时采用，且优先于全局同名文件。改完文件用 `/reload` 即时生效。系统提示按 section 做差异写入（只把变化的 section 生成一条 `SystemMessage`），完整规则见 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md) 与 [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)。

## Extension Memory: The Writable Surface

扩展要"记住东西"，Pi 给水的是**会话树上的三种 append-only entry**，而非独立 KV 存储。

`custom` entry 是扩展的私有持久化位——按 `customType` 标识，reload 时扫描自己的 entry 重建内部状态，但**不进 LLM 上下文**：

```ts
/**
 * Custom entry for extensions to store extension-specific data in the session.
 * Use customType to identify your extension's entries.
 *
 * Purpose: Persist extension state across session reloads. On reload, extensions can
 * scan entries for their customType and reconstruct internal state.
 *
 * Does NOT participate in LLM context (ignored by buildSessionContext).
 * For injecting content into context, see CustomMessageEntry.
 */
export interface CustomEntry<T = unknown> extends SessionEntryBase {
	type: "custom";
	customType: string;
	data?: T;
}
```

写入就是追加一条以当前 leaf 为父的 entry，`appendCustomEntry` 打好后交给统一的 `_appendEntry`：

```ts
/** Append a custom entry (for extensions) as child of current leaf, then advance leaf. Returns entry id. */
appendCustomEntry(customType: string, data?: unknown): string {
	const entry: CustomEntry = {
		type: "custom",
		customType,
		data,
		id: generateId(this.byId),
		parentId: this.leafId,
		timestamp: new Date().toISOString(),
	};
	this._appendEntry(entry);
	return entry.id;
}
```

要**注入模型上下文**则用 `custom_message`：它带 `display` 控制是否在 TUI 显示、`details` 存不发给 LLM 的元数据，投影时经 `createCustomMessage` 变成一条消息参与当轮请求。第三种 `context_edit` 是 append-only 的"未来上下文改写"——只带目标 entry id 与替换内容（`replacement: null` 表示省略），校验目标必须在活动分支上，投影时把最新一条 edit 应用到目标，**原 entry 本体不改**。三者都继承 append-only 纪律，因此也天然具备分支相对性：切到 edit 之前的节点，edit 不在路径上，原内容重新出现。事件与钩子接入见 [Events](/docs/CS/AI/LLM/Agent/Product/Pi/Events.md)，扩展写法见 [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)。

这里没有 `session_info`（会话显示名）什么事——它只是树的元信息，不进模型上下文；`custom` / `custom_message` / `context_edit` 才是扩展可写的记忆面。

`custom` 的持久化边界：跨 **session reload** 可重建，但仍是**单会话内**——换到另一个会话文件就读不到了。想真正跨会话持久，扩展得自己落到 `~/.pi/agent/` 下的文件（设置、auth、模型目录各有自己的存储后端，见 [Configuration](/docs/CS/AI/LLM/Agent/Product/Pi/Configuration.md)）。

## The Boundary: No Cross-Session Long-Term Memory

把边界说死，避免把 Pi 误当成有记忆的助手：

- **无用户画像 / 无偏好记忆**：Pi 不会跨会话记住"你喜欢什么"，`~/.pi/agent/` 下是 settings / auth / models / trust / sessions 等配置与数据文件，没有 memory 目录。
- **无自动历史召回**：新会话不会自动加载旧会话内容；`/resume` 是显式挑一个历史会话文件继续，本质是打开那份 JSONL，不是从记忆库检索。
- **`InMemory*` 刻意不留痕**：首次落盘要等到会话里出现第一条 user/assistant message，只开 Pi 不聊天不留文件；`--no-session` 与 `SessionManager.inMemory()` 更是显式关闭持久化。

想要真正跨会话、结构化的持久状态，得看实验性的 [Durable](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md)：它的 `Storage` 后端（内存 / SQLite / IndexedDB / JSONL / Store）与 `head`/`edits` 上下文边界表达更接近"可持久化的记忆框架"，但生产 coding-agent 尚未接入其 Harness。

## Links

- [Agent 理论：Memory 构成](/docs/CS/AI/LLM/Agent/Theory/Agent.md)
- [Session：会话树与投影](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md)
- [Context：压缩与上下文文件](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)
- [Durable：持久化框架](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md)
- [Extensions：扩展体系](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)
- [Security：信任与上下文文件](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)

## References

- [pi/packages/coding-agent/src/core/session-manager.ts（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/session-manager.ts) — entry 类型、custom / custom_message / context_edit 写入
- [pi/packages/coding-agent/src/core/resource-loader.ts（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/resource-loader.ts) — 上下文文件发现
- [pi/packages/coding-agent/src/core/compaction/compaction.ts（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/compaction/compaction.ts) — 压缩触发与摘要
- [pi/packages/coding-agent/src/core/system-prompt.ts（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/system-prompt.ts) — project_context section
- [pi/packages/durable/src/harness/context.ts（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/durable/src/harness/context.ts) — durable 的上下文边界
- [Pi 官方文档：Sessions and Context](https://pi.dev/docs/latest/coding-agent/sessions)

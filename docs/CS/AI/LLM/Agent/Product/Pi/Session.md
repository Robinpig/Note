## Introduction

Pi 的会话不是一段线性聊天记录，而是一棵由**不可变 append-only entry 日志 + `leafId` 指针**构成的树：每条 entry 用 `id` / `parentId` 连成父子关系，`leafId` 指向当前所在节点；模型看到的上下文并不是被存下来的状态，而是**读取时现算的投影**——`buildSessionPath` → `buildContextEntries` → `buildSessionProjection`。「回到过去」因此不是撤销，而是把 `leafId` 移回旧节点再从那里追加；被放弃的分支原样留在文件里，随时可以走回去。

本页覆盖树的三种操作、持久化与存储位置、导出分享，以及 v1.10.0 的实现纠偏。谁驱动活跃分支的读取与续跑见 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md)；压缩（context 超限时的摘要机制）在 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)，交互细节在 [Interaction](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md)。

> 版本基线：v1.10.0（2026-12-11 发布，commit `23b38e60`），本地 `E:/Projects/pi-1.10.0` 已 checkout 到该 tag。此前笔记沿用的旧版本口径整体作废；v1.0.0 之前社区文章里的「会话树 + `/sessions`」同样过期——查看会话树是 `/tree`，挑选历史会话是 `/resume`。

## Entry Log and Tree

一条 session entry 的最小形态只有四个字段，`id` 是 8 位十六进制短 ID（碰撞时才回退到完整 UUID），`parentId: null` 表示根；会话 ID 本身则是 uuidv7。`SessionHeader` 是文件首行，只存元信息、不带 `id`/`parentId`，因此不属于树。

packages/coding-agent/src/core/session-manager.ts：

```typescript
export interface SessionEntryBase {
	type: string;
	id: string;
	parentId: string | null;
	timestamp: string;
}

export interface SessionMessageEntry extends SessionEntryBase {
	type: "message";
	message: AgentMessage;
}

export interface ThinkingLevelChangeEntry extends SessionEntryBase {
	type: "thinking_level_change";
	thinkingLevel: string;
}

export interface ModelChangeEntry extends SessionEntryBase {
	type: "model_change";
	provider: string;
	modelId: string;
}
```

label 和 session_info 同样是树节点——它们继承 `SessionEntryBase`，有自己的 `id` 和 `parentId`：

```typescript
/** Label entry for user-defined bookmarks/markers on entries. */
export interface LabelEntry extends SessionEntryBase {
	type: "label";
	targetId: string;
	label: string | undefined;
}

/** Session metadata entry (e.g., user-defined display name). */
export interface SessionInfoEntry extends SessionEntryBase {
	type: "session_info";
	name?: string;
}
```

`context_edit` 是 append-only 的「未来上下文改写」，只带目标 id 与替换内容：

```typescript
/** Content that an append-only context edit may replace without changing message metadata. */
export type ContextEditableContent =
	| UserMessage["content"]
	| AssistantMessage["content"]
	| ToolResultMessage["content"]
	| CustomMessage["content"];

/** Append-only change to one earlier entry's contribution to model context. */
export interface ContextEditEntry extends SessionEntryBase {
	type: "context_edit";
	targetId: string;
	/** Null omits the target from model context. A value replaces only its content. */
	replacement: { content: ContextEditableContent } | null;
}
```

全部 11 种 entry type 由 `SessionEntry` 联合类型收口：

```typescript
/** Session entry - has id/parentId for tree structure (returned by "read" methods in SessionManager) */
export type SessionEntry =
	| SessionMessageEntry
	| ThinkingLevelChangeEntry
	| ModelChangeEntry
	| UsageEntry
	| CompactionEntry
	| BranchSummaryEntry
	| CustomEntry
	| CustomMessageEntry
	| ContextEditEntry
	| LabelEntry
	| SessionInfoEntry;
```

| `type` | 语义 | 是否进入模型上下文 |
| :--- | :--- | :--- |
| `message` | user / assistant / toolResult / system 消息 | 是 |
| `thinking_level_change` | 思考级别切换 | 否（只被投影读取为设置） |
| `model_change` | 会话中途切换模型 | 否（只被投影读取为设置） |
| `usage` | 不挂在 assistant 消息上的模型用量（如 `cache_warm`） | 否 |
| `compaction` | 压缩摘要 + 完整 system checkpoint | 是 |
| `branch_summary` | 离开分支时生成的被放弃路径摘要 | 是 |
| `custom` | 扩展持久化状态 | 否 |
| `custom_message` | 扩展注入的消息 | 是 |
| `context_edit` | 对某条旧 entry 的 append-only 上下文改写 | 自身不产生消息 |
| `label` | 树节点上的书签 | 否 |
| `session_info` | 会话元信息（如 `/name`） | 否 |

短 ID 的生成方式：

```typescript
function createSessionId(): string {
	return uuidv7();
}

export function assertValidSessionId(id: string): void {
	if (!/^[A-Za-z0-9](?:[A-Za-z0-9._-]*[A-Za-z0-9])?$/.test(id)) {
		throw new Error(
			"Session id must be non-empty, contain only alphanumeric characters, '-', '_', and '.', and start and end with an alphanumeric character",
		);
	}
}

/** Generate a unique short ID (8 hex chars, collision-checked) */
function generateId(byId: { has(id: string): boolean }): string {
	for (let i = 0; i < 100; i++) {
		const id = randomUUID().slice(0, 8);
		if (!byId.has(id)) return id;
	}
	// Fallback to full UUID if somehow we have collisions
	return randomUUID();
}
```

树的形态由「从 leaf 沿 `parentId` 回溯到根」定义。默认 leaf 就是文件里的最后一条 entry——`buildSessionPath` 在未显式给出 `leafId` 时直接取 `entries[entries.length - 1]`，也就是**物理顺序**：

```typescript
function buildSessionPath(
	entries: SessionEntry[],
	leafId?: string | null,
	byId?: Map<string, SessionEntry>,
): SessionEntry[] {
	const index = buildEntryIndex(entries, byId);
	let leaf: SessionEntry | undefined;
	if (leafId === null) {
		return [];
	}
	if (leafId) {
		leaf = index.get(leafId);
	}
	leaf ??= entries[entries.length - 1];
	if (!leaf) {
		return [];
	}

	const path: SessionEntry[] = [];
	let current: SessionEntry | undefined = leaf;
	while (current) {
		path.push(current);
		current = current.parentId ? index.get(current.parentId) : undefined;
	}
	path.reverse();
	return path;
}
```

## Context Projection

`buildContextEntries` 在路径上做压缩感知的筛选：取最新一条 `compaction`，只保留它和从 `firstKeptEntryId` 起算的后续 entry，被摘要掉的旧消息从**投影**里消失，但原始 entry 没被删除。下面是该函数的核心片段：

```typescript
	const path = buildSessionPath(entries, leafId, byId);
	let compaction: CompactionEntry | null = null;

	for (const entry of path) {
		if (entry.type === "compaction") {
			compaction = entry;
		}
	}

	if (!compaction) {
		return path;
	}

	const compactionIdx = path.findIndex((entry) => entry.id === compaction.id);
	if (compactionIdx < 0) {
		return path;
	}

	const contextEntries: SessionEntry[] = [compaction];
	let foundFirstKept = false;
	for (let i = 0; i < compactionIdx; i++) {
		const entry = path[i];
		if (entry.id === compaction.firstKeptEntryId) {
			foundFirstKept = true;
		}
		if (foundFirstKept && !(entry.type === "message" && entry.message.role === "system")) {
			contextEntries.push(entry);
		}
	}
	contextEntries.push(...path.slice(compactionIdx + 1));
```

`buildSessionProjection` 再把每条选中的 entry 投成模型可见消息，并把同一目标上最新的 `context_edit` 应用上去。`replacement: null` 表示**省略**该目标；非 null 只替换 content，保留原消息的 role 与元数据。assistant / toolResult 的字符串替换会被规范化成单个 text block。

```typescript
export function projectContextEntry(entry: SessionEntry, edit: ContextEditEntry | undefined): AgentMessage[] {
	const messages = sessionEntryToContextMessages(entry);
	if (!edit) return messages;
	const replacement = edit.replacement;
	if (replacement === null) return [];

	return messages.map((message) => {
		if (
			message.role !== "user" &&
			message.role !== "assistant" &&
			message.role !== "toolResult" &&
			message.role !== "custom"
		) {
			return message;
		}
		const content =
			(message.role === "assistant" || message.role === "toolResult") && typeof replacement.content === "string"
				? [{ type: "text" as const, text: replacement.content }]
				: replacement.content;
		return { ...message, content } as AgentMessage;
	});
}
```

```typescript
	const path = buildSessionPath(entries, leafId, byId);
	const { thinkingLevel, model } = getSessionContextSettings(path);
	const contextEntries = buildContextEntries(entries, leafId, byId);
	const edits = new Map<string, ContextEditEntry>();
	for (const entry of contextEntries) {
		if (entry.type === "context_edit") edits.set(entry.targetId, entry);
	}
	const projectedEntries = contextEntries.map(
		(sourceEntry, index): ProjectedSessionEntry => ({
			sourceEntry,
			// buildContextEntries() may retain an older compaction entry because its
			// raw ID lies inside the newest retained range. Only the newest compaction
			// at index zero contributes a checkpoint and summary.
			messages:
				sourceEntry.type === "compaction" && index > 0
					? []
					: projectContextEntry(sourceEntry, edits.get(sourceEntry.id)),
		}),
	);
	return {
		entries: projectedEntries,
		messages: projectedEntries.flatMap((entry) => entry.messages),
		thinkingLevel,
		model,
	};
```

两个关键语义：

- **context_edit 只改未来模型上下文，不改原 entry**：目标 entry 的原始内容在 raw 历史、UI、导出和 token 统计里保持不变。
- **分支相对**：因为 `edits` 只从当前 active 分支的 `contextEntries` 收集，切到 edit 之前的节点时该 edit 不在路径上，目标的原始贡献会重新出现；同一目标有多条 edit 时，活动分支上最新的一条生效。

`buildSessionContext()` 只是在 projection 之上再取一次扁平化的 `messages`，不引入新的改写。

## Persistence

正常写入是 `appendFileSync` 追加一行；只有**首次落盘**用 `openSync(..., "wx")` 一次性写全内存里的 entry，而触发条件是会话里出现了第一条 user 或 assistant message——只开 Pi 不聊天不会留下文件。注释还特意说明从 user message（而非首个 assistant 回复）开始落盘，是为了首个 turn 未完成时 prompt 仍能留在磁盘上。

```typescript
	/**
	 * A new session file is created only once the session contains a user or assistant message.
	 * Setup entries alone (model, thinking level, system prompt) stay in memory so opening and
	 * closing pi without chatting leaves no file behind. Starting at the user message (not the
	 * first assistant reply) keeps the prompt on disk if the first turn never completes (#10000).
	 */
	private _hasConversation(): boolean {
		return this.fileEntries.some(
			(e) => e.type === "message" && (e.message.role === "user" || e.message.role === "assistant"),
		);
	}
```

```typescript
	_persist(entry: SessionEntry): void {
		if (!this.persist || !this.sessionFile) return;

		if (!this.flushed) {
			if (!this._hasConversation()) return;
			const fd = openSync(this.sessionFile, "wx");
			try {
				for (const e of this.fileEntries) {
					writeFileSync(fd, `${JSON.stringify(e)}\n`);
				}
			} finally {
				closeSync(fd);
			}
			this.flushed = true;
		} else {
			appendFileSync(this.sessionFile, `${JSON.stringify(entry)}\n`);
		}
	}
```

**全量重写只发生在两处**：版本迁移（`migrateToCurrentVersion` 为真时 `_rewriteFile()`）和分支抽取 / clone-fork（`createBranchedSession` 决定是否立即 `_rewriteFile()`）。append 失败时内存会回滚到追加前的状态，避免文件里出现指向缺失父节点的 entry。

默认 leaf 的来源在 `_buildIndex`：它按文件物理顺序遍历，逐条把 `leafId` 设成当前 `entry.id`，所以最后一条 entry 自然成为 leaf；label 同时被解析进 `labelsById` / `labelTimestampsById`，清除 label 就是把对应项删掉。

```typescript
	private _buildIndex(): void {
		this.byId.clear();
		this.labelsById.clear();
		this.labelTimestampsById.clear();
		this.leafId = null;
		for (const entry of this.fileEntries) {
			if (entry.type === "session") continue;
			this.byId.set(entry.id, entry);
			this.leafId = entry.id;
			if (entry.type === "label") {
				if (entry.label) {
					this.labelsById.set(entry.targetId, entry.label);
					this.labelTimestampsById.set(entry.targetId, entry.timestamp);
				} else {
					this.labelsById.delete(entry.targetId);
					this.labelTimestampsById.delete(entry.targetId);
				}
			}
		}
	}
```

会话默认写在 `~/.pi/agent/sessions/--<编码后的 cwd>--/` 下，文件名是 `<timestamp>_<session-id>.jsonl`；除非用 `--no-session` 显式关掉持久化（关掉后是不可恢复的内存会话）。存储位置的三级优先级：

```text
--session-dir <dir>            # CLI 参数，最高
PI_CODING_AGENT_SESSION_DIR    # 环境变量
sessionDir 设置                # settings.json，最低
```

其他会话入口：

| 入口 | 行为 |
| :--- | :--- |
| `pi --continue`（`-c`） | 打开当前工作目录最近的会话 |
| `pi --resume`（`-r`） | 打开会话挑选器（交互内同名 `/resume`） |
| `pi --session <path\|id>` | 按路径、精确 ID 或部分 ID 打开；跨项目命中会提议 fork |
| `pi --session-id <id>` | 打开指定项目会话 ID，不存在则创建 |
| `pi --fork <path\|id>` | 把已有会话 fork 成当前项目的新会话 |
| `pi --name <name>`（`-n`） | 设置会话显示名（交互内 `/name`） |

会话挑选器支持搜索、改名、删除，也能显示路径、切换排序、过滤「仅有名字」的会话（`ctrl+p` / `ctrl+s` / `ctrl+n` / `ctrl+r` / `ctrl+d`）。`/session` 随时查看当前会话的文件、ID、消息数、token 用量与成本。约束：`--fork` 不能与 `--session` / `--continue` / `--resume` / `--no-session` 组合；会话 ID 首尾必须是字母或数字。

## Terminal Session Resume (OSC 7577)

v1.7.0 起，支持 Program Resume Protocol（OSC 7577）的终端能在重启后自动把 Pi 拉回原会话。终端通过环境变量 `OSC7577_TOKEN` 把一个一次性 token 交给第一个进程；Pi 在**任何子进程启动前**把它从环境里取走（`takeProgramResumeToken()`），因此 shell、编辑器和扩展进程都不会继承它去冒名注册恢复命令。取 token 的实现在 `packages/tui/src/program-resume.ts`：

```ts
/** Environment variable through which the terminal hands its token to the first process. */
const PROGRAM_RESUME_TOKEN_ENV = "OSC7577_TOKEN";

/**
 * Remove the token from `env` and return it. A program that reports must not pass the token on: a child that
 * kept it could replace the parent's command or, if it runs with fewer rights, register one that later runs
 * with the user's full rights.
 */
export function takeProgramResumeToken(env: NodeJS.ProcessEnv = process.env): string | undefined {
	const token = env[PROGRAM_RESUME_TOKEN_ENV];
	delete env[PROGRAM_RESUME_TOKEN_ENV];
	return token || undefined;
}
```

上报由 `ProgramResumeReporter` 负责，它的命令来源、`sender` 结构和五个动作都写在 `packages/coding-agent/src/modes/interactive/program-resume-reporter.ts`：

```ts
/**
 * Tells the terminal how to resume the current session after the terminal restarts (OSC 7577). Only created
 * when the terminal supplied a token. The terminal holds one command per process; it is replaced when the
 * command changes (new, resumed or forked session, first message written) and cleared when the session has
 * no file to resume or the user quits. Ending pi through the terminal (SIGHUP, SIGTERM) keeps it, because
 * that is when the terminal needs it.
 */
export class ProgramResumeReporter {
	private readonly token: string;
	private readonly getTerminal: () => Terminal;
	private readonly getResumeCommand: () => ProgramResumeCommand | undefined;
	/** The command the terminal holds for this process, as JSON. Undefined when it holds none. */
	private reported: string | undefined;

	/** Report the current command if it changed since the last report. */
	report(): void {
		const command = this.getResumeCommand();
		if ((command && JSON.stringify(command)) !== this.reported) this.send(command);
	}

	/** Report once the session gets a file to resume. No work while a command is reported: after that it only
	 * changes on a session switch, which calls {@link report}. */
	reportIfNone(): void {
		if (this.reported === undefined) this.report();
	}

	/** Report the current command even if unchanged. A program that ran while pi was suspended may have replaced
	 * pi's command in a terminal that keeps only the latest one. */
	reportAgain(): void {
		const command = this.getResumeCommand();
		if (command || this.reported !== undefined) this.send(command);
	}

	/** Remove the command because the user quit. */
	clear(): void {
		if (this.reported !== undefined) this.send(undefined);
	}

	private send(command: ProgramResumeCommand | undefined): void {
		const sender = { token: this.token, pid: process.pid, time: Math.floor(Date.now() / 1000) };
		// A command the protocol cannot carry is cleared, so the terminal does not resume an older one in its place.
		const sequence = (command && formatProgramResume(command, sender)) ?? formatProgramResumeClear(sender);
		this.reported = command && JSON.stringify(command);
		this.getTerminal().write(sequence);
	}
}
```

上报的命令不是裸 `pi --session <id>`：它是「退出时打印的恢复参数 + 启动时带过的限制/资源 flags」，并绑定会话的工作目录。构造逻辑在 `interactive-mode.ts` 的 `getProgramResumeCommand()`：

```ts
export function getProgramResumeCommand(
	sessionManager: SessionManager,
	resumeFlags: readonly string[],
): ProgramResumeCommand | undefined {
	const argv = getResumeArgs(sessionManager);
	if (!argv) return undefined;
	const cwd = sessionManager.getCwd();
	// pi never changes its working directory, so it is still the one the flags were typed in.
	if (resumeFlags.length > 0 && !pathsEqual(cwd, process.cwd())) return undefined;
	return { argv: [...argv, ...resumeFlags], cwd };
}
```

关键约束是：**限制类 flags 必须原样回带**。终端记录哪些 flags 由 `packages/coding-agent/src/cli/args.ts` 的 `RESUME_FLAGS` 决定——只收录会改变工具/资源/指令、从而可能让恢复出来的会话权限更大的那些；model、thinking level、name 存在会话里，密钥类 flag 则刻意不记录：

```ts
// Without these a resumed session would have other tools, resources or instructions than the one that ran, possibly
// more access. The other flags either live in the session (model, thinking level, name), pick the session, are
// cosmetic, or are secrets (--api-key) a terminal must not store.
const RESUME_FLAGS = new Set([
	"--tools", "-t", "--exclude-tools", "-xt", "--no-tools", "-nt", "--no-builtin-tools", "-nbt",
	"--extension", "-e", "--no-extensions", "-ne", "--no-mcp", "--skill", "--no-skills", "-ns",
	"--prompt-template", "--no-prompt-templates", "-np", "--theme", "--no-themes", "--no-context-files", "-nc",
	"--system-prompt", "--append-system-prompt", "--approve", "-a", "--no-approve", "-na", "--models",
]);
```

flags 按「输入时的原样」保存（含它消费掉的值），因为终端要比对的是 Pi 的命令行字符串：

```ts
		// As typed, with the value the branch above consumed: a terminal compares the resume command with pi's
		// command line, so `-t read` must stay `-t read` and `./ext.ts` must stay relative (Rex does).
		if (RESUME_FLAGS.has(arg)) {
			result.resumeFlags.push(...args.slice(flagStart, i + 1));
		}
```

`--agent-dir` 也在 v1.7.0 加入（`packages/coding-agent/src/cli/agent-dir-arg.ts`）：它设置 `PI_CODING_AGENT_DIR` 环境变量，从而同时影响 Pi、扩展的 `getAgentDir()` 与子进程。

**Why This Shape**：恢复命令被建模成「终端为某个 pid 持有的一条命令」而非 Pi 自己的持久化状态——token 保证只有真终端能注册、一次性 pickup 防止子进程冒名、`reported` 去重避免反复刷写；把限制 flags 一并回带，是为了杜绝「恢复后的会话比原会话权限更大」这一特权提升面。通过终端退出（SIGHUP/SIGTERM）时**不**清除命令，恰恰因为那是终端最需要它的时候；只有用户主动退出才 `clear()`。

## Branches, Fork and Clone

三种分支操作的分工：

| 操作 | 作用范围 | 适用场景 |
| :--- | :--- | :--- |
| `/tree` | 在**当前会话文件内**移动 | 相关备选方案想留在同一棵树里 |
| `/fork` | 从某条早期 user message **新建会话** | 备选方案应成为独立的工作 |
| `/clone` | 把活跃分支**复制**成新会话 | 想要当前状态的一份独立副本 |

`branch()` 的实现只有一件事：把 `leafId` 移到目标 entry。它不修改、不删除任何历史 entry；下一次 `appendXXX()` 才会以该 entry 为父节点，形成新分支。

```typescript
	/**
	 * Start a new branch from an earlier entry.
	 * Moves the leaf pointer to the specified entry. The next appendXXX() call
	 * will create a child of that entry, forming a new branch. Existing entries
	 * are not modified or deleted.
	 */
	branch(branchFromId: string): void {
		if (!this.byId.has(branchFromId)) {
			throw new Error(`Entry ${branchFromId} not found`);
		}
		this.leafId = branchFromId;
	}
```

离开一个分支时，Pi 会提议给被放弃的分支生成摘要：`branchWithSummary()` 先把 `leafId` 移到导航目标，再追加一条 `branch_summary`（`fromId` 记下被放弃路径的原 leaf），相关工作的上下文因此进入新分支，而不必把每条消息都搬过去。

`fork` 与 `clone` 共用 `runtimeHost.fork(entryId, { position })`，**区别只在 `position`**：

```typescript
	async fork(
		entryId: string,
		options?: { position?: "before" | "at"; withSession?: (ctx: ReplacedSessionContext) => Promise<void> },
	): Promise<{ cancelled: boolean; selectedText?: string }> {
		const position = options?.position ?? "before";
		const beforeResult = await this.emitBeforeFork(entryId, { position });
		if (beforeResult.cancelled) {
			return { cancelled: true };
		}
		let targetLeafId: string | null;
		let selectedText: string | undefined;

		const selectedEntry = this.session.sessionManager.getEntry(entryId);
		if (!selectedEntry) {
			throw new Error("Invalid entry ID for forking");
		}

		if (position === "at") {
			targetLeafId = selectedEntry.id;
		} else {
			if (selectedEntry.type !== "message" || selectedEntry.message.role !== "user") {
				throw new Error("Invalid entry ID for forking");
			}
			targetLeafId = selectedEntry.parentId;
			selectedText = extractUserMessageText(selectedEntry.message.content);
		}
```

- **fork**（`position: "before"`，默认）：必须选中一条 user message，从它的 `parentId` 派生新会话，并把该 user message 的文本抽出来**回编辑器**（`selectedText`），改完再提交即从该点分叉。
- **clone**（`position: "at"`）：以选中的当前 leaf 为起点复制，没有回编辑器的文本；交互模式与 RPC 模式调用时都显式传 `"at"`。

两者最终都落到 `createBranchedSession(targetLeafId)`：只取 root→目标 leaf 的一条路径写入新文件，header 的 `parentSession` 指向原文件。在 `/tree` 里选中 user message 会把文本带回编辑器，选中 assistant 回复或其他条目则从该条目之后以空编辑器续写。

## Labels and Context Edits

label 不是旁挂的索引，而是**真正的树节点**：`LabelEntry` 继承 `SessionEntryBase`，后续 entry 可以把它当父节点。清除 label 不是删条目，而是**追加一条 `label: undefined` 的 label entry**，由 `_buildIndex` / `getLabel()` 在读取时解析为「已清除」。

```typescript
	/**
	 * Set or clear a label on an entry.
	 * Labels are user-defined markers for bookmarking/navigation.
	 * Pass undefined or empty string to clear the label.
	 */
	appendLabelChange(targetId: string, label: string | undefined): string {
		if (!this.byId.has(targetId)) {
			throw new Error(`Entry ${targetId} not found`);
		}
		const entry: LabelEntry = {
			type: "label",
			id: generateId(this.byId),
			parentId: this.leafId,
			timestamp: new Date().toISOString(),
			targetId,
			label,
		};
		this._appendEntry(entry);
		if (label) {
			this.labelsById.set(targetId, label);
			this.labelTimestampsById.set(targetId, entry.timestamp);
		} else {
			this.labelsById.delete(targetId);
```

`appendContextEdit()` 只允许编辑当前活动分支上的 user / assistant / toolResult / custom_message，校验通过后同样以 append 方式落盘，绝不回改目标 entry：

```typescript
		if (!editable) throw new Error(`Entry ${targetId} does not contribute editable model content`);
		const targetRole = target.type === "message" ? target.message.role : "custom";
		const normalizedReplacement =
			replacement !== null &&
			(targetRole === "assistant" || targetRole === "toolResult") &&
			typeof replacement.content === "string"
				? { content: [{ type: "text" as const, text: replacement.content }] }
				: replacement;
		const entry: ContextEditEntry = {
			type: "context_edit",
			id: generateId(this.byId),
			parentId: this.leafId,
			timestamp: new Date().toISOString(),
			targetId,
			replacement: normalizedReplacement,
		};
		this._appendEntry(entry);
		return entry.id;
	}
```

## Compaction and Export

压缩不会删除历史：`compaction` entry 只是给投影提供摘要和 checkpoint，原始消息仍留在树里，检索与导出看到的都是完整历史（导出只受「当前分支」限制）。JSONL 导出的关键动作是遍历 `getBranch()`，逐条把 `parentId` 重链成新文件里的前一条 id，使导出的单分支成为一条干净的链：

```typescript
/** Serialize the current branch and optional export-only entries as JSONL. */
export function serializeSessionBranch(
	sessionManager: SessionManager,
	createTrailingEntries?: TrailingEntries,
): string {
	const timestamp = new Date().toISOString();
	const header: SessionHeader = {
		type: "session",
		version: CURRENT_SESSION_VERSION,
		id: sessionManager.getSessionId(),
		timestamp,
		cwd: sessionManager.getCwd(),
	};
	const entries: object[] = [header];
	let parentId: string | null = null;
	for (const entry of sessionManager.getBranch()) {
		entries.push({ ...entry, parentId });
		parentId = entry.id;
	}
	entries.push(...(createTrailingEntries?.(parentId, timestamp) ?? []));
	return `${entries.map((entry) => JSON.stringify(entry)).join("\n")}\n`;
}
```

- `/export`：把当前会话存为 HTML 或 JSONL；CLI 侧对应 `pi --export <input> [output]`。
- `/share`：上传会话并拿一个查看链接。默认走 Radius 制品（配了 Radius 登录时）；否则经 GitHub CLI 建**私有 gist**。`sessionShareDestination` 设置可强制 `gist` 或 `radius`。

导出/分享前先过一遍内容——会话里可能有提示词、工具参数、命令输出、文件内容和对话中暴露的凭证。同理，`/bug [description]` 生成的诊断报告默认可以不带 transcript，带上之前也要 review。

### Export: One File, No Server

`/export` 与 `pi --export <input> [output]` 产出一份**自包含 HTML**：没有外链 CDN、没有图片目录、没有服务端，双击就能看。`exportSessionToHtml()` 的入口有三道硬条件：

```ts
const sessionFile = sm.getSessionFile();
if (!sessionFile) throw new Error("Cannot export in-memory session to HTML");
if (!existsSync(sessionFile)) throw new Error("Nothing to export yet - start a conversation first");
```

第二道容易被当成多余——它挡的是「刚 `pi` 起来、profile 已被创建但一句对话都没有」的会话：`getEntries()` 会是空的，导出来是一张空白页。

`generateHtml()` 做的事很朴素，但每步都有理由：

```ts
// Base64 encode session data to avoid escaping issues
const sessionDataBase64 = Buffer.from(JSON.stringify(sessionData)).toString("base64");

// Every value is passed through a function: a replacement string expands "$$" and "$&", which the
// viewer script ("$${totalCost...}") and highlight.js contain, so they would be inserted changed.
const css = templateCss.replace("{{THEME_VARS}}", () => themeVars) /* ... */;
```

两处坑都值得记：**会话数据走 base64**，绕开「JSON 里的 `</script>` 与引号把页面撕开」；**`replace` 的第二个参数必须是函数**，否则被注入的脚本里 `$${totalCost}`、`$&` 这类序列会被 `String.replace` 当成替换模式展开，模板里的一段 JS 会在导出时被静默改坏。这类 bug 只在特定主题/特定脚本内容下出现，很晚才被发现。

内联的除了 `template.html` / `template.css` / `template.js`，还有三份 vendor：`marked.min.js`（Markdown 渲染）、`marked-cjk-friendly.min.js`（中英文混排的换行规则）、`highlight.min.js`（代码高亮）。主题不是换 CSS 文件，而是把当前 TUI 主题算成一组 CSS 变量注入（`{{THEME_VARS}}`），所以导出的配色和你在终端里看到的一致。

工具调用怎么渲染分两路：

| 工具 | 渲染方式 |
| :--- | :--- |
| `bash` `read` `write` `edit` `ls`（`TEMPLATE_RENDERED_TOOLS`） | 由 `template.js` 直接按结构化数据渲染 |
| 其余（扩展注册的自定义工具） | 用 TUI 的 `renderCall` / `renderResult` 预渲染成 HTML（`createToolHtmlRenderer`），走 TUI → ANSI → HTML 管线（`ansi-to-html.ts`） |

也就是说，**自定义工具在导出页里的样子，就是它在终端里的样子**——扩展作者不需要为 HTML 再写一套渲染器，代价是导出结果里带着终端转义序列转换后的痕迹（颜色、对齐都在，但不再可交互）。

`exportFromFile()` 是 CLI 那条路：只有文件、没有 `AgentState`，所以导出的页面里 `systemPrompt` 与 `tools` 是空的——**想看清系统提示与工具 schema，得用 TUI 里的 `/export`**。

### Share: Radius First, Gist As Fallback

`/share` 比 `/export` 多一步「上传」，顺序是写死的：

1. 在系统临时目录建 `pi-share-*`，先用 `exportSessionToJsonl()` 写一份分支 JSONL，并追加一条 `customType: "pi.share"` 的 custom entry，把 `systemPrompt` 与全部工具的 `name/description/parameters` 塞进去——查看器靠这条渲染「这次会话的 harness 长什么样」。
2. 读 `sessionShareDestination`：不是 `gist` 就先试 Radius（provider 名 `radius`，凭据要求剩余有效期 ≥ 5 分钟，上传期间用一个 `BorderedLoader` 占住编辑器并支持中止）。
3. Radius 不可用则退到 GitHub：先 `gh auth status`，未登录提示 `gh auth login`、未安装提示装 `gh`。
4. 导出 HTML，`gh gist create --public=false <file>` 建**私有** gist，从输出 URL 末尾取 gist id。
5. 拼查看链接：`https://pi.dev/session/#<gistId>`，base 可用 `PI_SHARE_VIEWER_URL` 换掉。

两处防御性写法：

```ts
if (destination !== "gist") {
	if (await tryShareViaRadius(jsonlFile, context)) return;
	if (destination === "radius") {
		context.showError("Radius authentication is not configured. Run '/login radius' first.");
		return;
	}
}
```

`destination === "radius"` 时**不静默退到 gist**——用户明确指定了目的地，悄悄换个地方上传是更严重的问题。只有默认（未指定）才允许逐级降级。

```ts
// /share runs from the editor's submit handler, where a thrown error would crash pi.
context.showError(`Failed to export session: ${...}`);
```

`/share` 是在编辑器的 submit handler 里跑同步流程，异常会直接把 pi 打崩，所以整条链路里所有失败都走 `showError` 而不是 `throw`；临时目录的清理放在 `finally`，失败也不留垃圾。

隐私边界要说清：**gist 是私有，但私有不等于本地**。内容一旦上传就离开了你的机器，会话里的命令输出、读过的文件片段、路上打印过的 token 都在里面。`pi.share` 那条 entry 还会额外带上完整 system prompt——那是你 harness 的设计，也可能包含内部指令。

### Export token/cost counting (v1.9.1)

v1.9.1 修复了导出视图的 token/cost 计数：导出的 HTML 与 `/session`、`getSessionStats()` 现在用同一套口径。核心是把所有携带 usage 的 entry 都累加——assistant 回复、带 usage 的 toolResult、`cache_warm` 等独立 `usage` entry、压缩与分支摘要——而不只是数 assistant 消息。导出模板 `packages/coding-agent/src/core/export-html/template.js` 的 `computeStats()`：

```js
function computeStats(entryList) {
  // ...
  // Counts every usage /session and the footer count: assistant replies, tool results, cache
  // warming and other usage entries, compactions and branch summaries.
  function addUsage(usage) {
    if (!usage) return;
    tokens.input += usage.input || 0;
    tokens.output += usage.output || 0;
    tokens.cacheRead += usage.cacheRead || 0;
    tokens.cacheWrite += usage.cacheWrite || 0;
    if (!usage.cost) return;
    // ...
    // Provider-reported totals can intentionally differ from catalog-estimated components.
    // Fall back to the component sum for sessions written before cost.total was recorded.
    cost.total += typeof usage.cost.total === 'number' ? usage.cost.total : componentTotal;
  }
  // ...
}
```

会话侧的同一口径在 `getSessionStats()`（`agent-session.ts`）——它遍历**全部** entry（含被压缩掉的历史），把 `usage`、`compaction`/`branch_summary` 与 `toolResult.usage` 一并计入：`if (entry.type === "usage") addUsage...`；`else if ((entry.type === "branch_summary" || entry.type === "compaction") && entry.usage) addUsage...`。`cost.total` 优先采用 provider 上报值，缺失时回退到各分量之和，以兼容旧会话文件。

**Why This Shape**：计费真相分散在多种 entry 上（工具结果、cache warming、压缩摘要），只要导出漏掉其中一类，就会和 `/session` 显示的账单对不上。把这些 usage 来源统一成一个 `addUsage()` 并在导出/会话两处复用，才能让「看到的成本」和「实际计费」一致；对没有 `cost.total` 的老文件保留分量求和作为兼容路径。

## Two Independent Stores

Pi 的会话存储与 `pi-durable` 是**两套独立存储、无代码依赖**：`packages/coding-agent/package.json` 不依赖 `packages/durable`，反向也没有；源码里只有一条「保持同步」的注释提到对方，没有 import。前者是 app 层的会话 JSONL 树，后者是面向应用的通用 durable state/store；不要把它们当成同一份状态的两层封装。

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Memory：记忆机制总览](/docs/CS/AI/LLM/Agent/Product/Pi/Memory.md)
- [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)
- [Durable：持久状态](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md)
- [Extensions：扩展体系](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)
- [Tools：工具系统](/docs/CS/AI/LLM/Agent/Product/Pi/Tools.md)

## References

- [Pi Sessions and Context](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/sessions.md)
- [Pi Session Format](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/session-format.md)
- [Pi Command Line](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/cli.md)
- [session-manager.ts](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/session-manager.ts)
- [session-export.ts](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/session-export.ts)
- [agent-session-runtime.ts](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/agent-session-runtime.ts)
- [program-resume-reporter.ts（OSC 7577）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/modes/interactive/program-resume-reporter.ts)
- [cli/args.ts（resumeFlags）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/cli/args.ts)

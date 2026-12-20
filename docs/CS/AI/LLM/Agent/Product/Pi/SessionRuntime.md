# Pi Session Runtime

## Introduction

[Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md) 讲的是会话作为 JSONL 树的数据形态，[Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md) 讲的是压缩的策略与阈值直觉。这一页补的是中间那一层「实现」：会话对象由谁装配、切换 cwd 时怎么整体换掉、以及压缩到底怎么从投影里选切割点并生成摘要。核心结论是：**压缩逻辑是纯函数，会话管理器负责 I/O，压缩后会话被重新加载**——这是理解整条链路的钥匙。

> 版本基线：v1.10.0（2026-12-11 发布，commit `23b38e60`），本地 `E:/Projects/pi-1.10.0` 已 checkout 到该 tag；本页结论以该版本源码为准。

## Runtime Owns Session Plus Services

`AgentSessionRuntime` 不是 session 的别名，而是「当前 session + 与 cwd 绑定的 services」这一对组合的持有者。类注释写明：替换会话的方法会先拆掉当前 runtime，再创建并应用下一个；创建失败时错误直接抛给调用方，宿主自己决定怎么展示：

```ts
/**
 * Owns the current AgentSession plus its cwd-bound services.
 *
 * Session replacement methods tear down the current runtime first, then create
 * and apply the next runtime. If creation fails, the error is propagated to the
 * caller. The caller is responsible for user-facing error handling.
 */
export class AgentSessionRuntime {
	private rebindSession?: (session: AgentSession) => Promise<void>;
	private beforeSessionInvalidate?: () => void;
	private _session: AgentSession;
	private _services: AgentSessionServices;
	private readonly createRuntime: CreateAgentSessionRuntimeFactory;
```

两个钩子揭示了替换流程的精确次序：`setBeforeSessionInvalidate()` 的注释要求在 `session_shutdown` handlers 跑完、**当前 session  invalidate 之前**同步执行——为的是在旧扩展上下文失效前摘掉它提供的 TUI 组件，而这个 teardown 不能让出事件循环：

```ts
	/**
	 * Set a synchronous callback that runs after `session_shutdown` handlers finish
	 * but before the current session is invalidated.
	 *
	 * This is for host-owned UI teardown that must not yield to the event loop,
	 * such as detaching extension-provided TUI components before the old extension
	 * context becomes stale.
	 */
	setBeforeSessionInvalidate(beforeSessionInvalidate?: () => void): void {
```

runtime 的工厂闭包只捕获进程级的固定输入，每次为目标 cwd 重建 cwd-bound services，再按这些 services 解析会话选项、最后创建 `AgentSession`。这就是 `/cwd` 切换为何能整包替换而不是改几个字段。

## Session Manager: Projection over Entries

`SessionManager` 持有 `fileEntries`（磁盘原样）、`byId` 索引、`labelsById` 与当前 `leafId`。它不直接把 entry 喂给模型，而是先 `buildSessionProjection()` 得到 `SessionProjection`，再 `buildSessionContext()` 产出模型可见的分支上下文。消息、模型变更、thinking 变更、usage、compaction、branch-summary、context-edit 都是 entry 的判别类型——**压缩因此是树上的一种节点，不是对文件的原地重写**。

切换会话文件时，空文件与非 pi 文件被区别对待：真正 0 字节的文件会被初始化成合法会话头，但非空却解析不出 entry 的文件直接报错并且**不修改它**：

```ts
			// If file was empty, initialize it with a valid session header. If it was
			// non-empty but did not parse as a pi session, fail without modifying it.
			if (entries.length === 0) {
				const explicitPath = this.sessionFile;
				if (statSync(explicitPath).size > 0) {
					throw new Error(`Session file is not a valid ${APP_NAME} session: ${explicitPath}`);
				}
				this.newSession();
```

## Compaction Trigger and Threshold

`compaction.ts` 顶部注释把边界划得很清楚：本模块只有纯函数，I/O 归 session manager，压缩完成后会话被重新加载。触发条件出奇地简单——启用时上下文 token 数超过「窗口 − 保留空间」即压缩：

```ts
export function shouldCompact(contextTokens: number, contextWindow: number, settings: CompactionSettings): boolean {
	if (!settings.enabled) return false;
	return contextTokens > contextWindow - settings.reserveTokens;
}
```

token 估算用 `chars/4` 启发式并且刻意高估；图片块按 `ESTIMATED_IMAGE_CHARS = 4800` 折算。这与 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md) 里描述的「默认保留 16k 响应空间、20k 近期消息」是同一组设置的不同侧面：前者是代码实现，后者是使用者视角的调参说明。

## Cut Point and Preparation

`prepareCompaction()` 有几条容易漏掉的规则：

- 如果路径上最后一个 entry 已经是 compaction，直接返回 `undefined`——不做连续压缩。
- 从投影里找**最新的、仍有 messages 的 compaction entry** 作为上一轮摘要，边界从它之后开始；更早的 compaction 在投影里贡献为空。
- 切割点由 `findProjectedCutPoint()` 按 `keepRecentTokens` 决定，可能落在某一轮中间（`isSplitTurn`），此时该轮前半段要单独摘要并保留。
- 文件操作要从「模型可见的被摘要消息」和上一轮 compaction 的 details 里一起提取，才能跨多次压缩保留完整的读写文件清单。

```ts
	const prevCompactionIndex = projectedEntries.findIndex(
		(entry) => entry.sourceEntry.type === "compaction" && entry.messages.length > 0,
	);

	let previousSummary: string | undefined;
	let boundaryStart = 0;
	if (prevCompactionIndex >= 0) {
		previousSummary = (projectedEntries[prevCompactionIndex].sourceEntry as CompactionEntry).summary;
		// The canonical projection has already selected the previous compaction's retained tail.
		boundaryStart = prevCompactionIndex + 1;
	}
	const boundaryEnd = projectedEntries.length;
	const tokensBefore = estimateProjectedContextTokens(projection, pathEntries).tokens;
	const cutPoint = findProjectedCutPoint(projectedEntries, boundaryStart, boundaryEnd, settings.keepRecentTokens);
```

## Generating the Summary

`compact()` 接收 preparation 与模型/鉴权/重试策略，生成摘要并合并成一份。切轮时走两段式：先摘要历史（把上一轮摘要作为起点），再用专门的 `TURN_PREFIX_SUMMARIZATION_PROMPT` 摘要被切开那轮的前半段。这种拆分是为了让「近期消息」保持原样、不因压缩而丢失细节：

```ts
	if (isSplitTurn && turnPrefixMessages.length > 0) {
		let historyText = previousSummary ?? "No prior history.";
		let historyUsage: Usage | undefined;
		if (messagesToSummarize.length > 0) {
			const historyResult = await generateSummaryWithUsage(
				messagesToSummarize,
				model,
				undefined,
				apiKey,
				headers,
				signal,
				customInstructions,
				previousSummary,
```

分支摘要（`branch-summarization.ts`）是同一套思路的近亲：`collectEntriesForBranchSummary()` + `prepareBranchEntries()` 从离开的分支收集条目，`generateBranchSummary()` 产出摘要，让 `/tree` 切分支时能把上下文带过去。它与 compaction 的差别在于输入范围（分支 vs 当前路径）而不是生成机制。

## Runtime Diagnostics and Selection Restore

v1.10.0 给 runtime 补了两处此前笔记没覆盖的状态管理。第一处是**诊断的去重上报**：runtime 持有一组 `_diagnostics`（settings 警告等），宿主在启动和每次会话替换（`/new`、`/resume`、`/fork`、import）后调用 `takeUnreportedDiagnostics()`，同 type+message 的诊断只报一次，避免换会话就重复弹同一条设置警告：

```ts
	/**
	 * Return the current runtime's diagnostics that were not reported yet, and mark them reported.
	 *
	 * The host calls this at startup and after each session replacement (/new, /resume, /fork,
	 * import), whose runtime collects its diagnostics again. A diagnostic with the same type and
	 * message as one returned before is left out, so an unchanged settings warning is not repeated
	 * on every replacement.
	 */
	takeUnreportedDiagnostics(): AgentSessionRuntimeDiagnostic[] {
		return this._diagnostics.filter((diagnostic) => {
			const key = `${diagnostic.type}\0${diagnostic.message}`;
			if (this.reportedDiagnosticKeys.has(key)) return false;
			this.reportedDiagnosticKeys.add(key);
			return true;
		});
	}
```

第二处是**把当前 live 的 model/thinking 级别回写到分支**，让 resume 能原样还原。树导航可能让最新的 `model_change` / `thinking_level_change` 落在别的分支上，`_recordSelection()` 只在分支暗示了不同选择时才追加新 entry；thinking 级别先按当前模型钳制再比较，避免把被钳制过的级别（如 `xhigh` 实际跑成 `high`）当成请求值记录下来（`agent-session.ts`）：

```ts
	/** Record the live model and thinking level on the current branch, so a resume restores them. */
	private _recordSelection(): void {
		const branch = this.sessionManager.getBranch();
		this._recordModelSelection(branch);
		this._recordThinkingLevel(branch);
	}
```

**Why This Shape**：诊断按 runtime 收集、由宿主按「消息去重」消费，是因为每次会话替换都会重建 services 从而重新产生同样的警告——去重键放在宿主侧（跨 runtime 存活）才能既覆盖新会话又不刷屏。选择回写则刻意做成「按需追加 entry」而非每次 prompt 都写：会话树已经用 append-only 表达历史，把切换也变成树节点，就能让任意分支的 resume 精确落到当时的 model/thinking，同时钳制后再比较保证记录的是用户请求值而非被模型能力裁剪后的实际值。

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| SessionManager 直接把 entry 喂给模型 | 先 `buildSessionProjection()`，再 `buildSessionContext()`；模型只见投影后的活跃分支 |
| 压缩会原地改写会话文件 | 压缩逻辑是纯函数，结果作为 compaction entry 追加，之后会话重新加载 |
| 连续压缩会不断叠加摘要 | 最后一个 entry 已是 compaction 时 `prepareCompaction()` 直接返回 `undefined` |
| 切割点一定在消息边界 | 可能在轮次中间（`isSplitTurn`），前半段要用专门的 prompt 单独摘要 |
| 换 cwd 只改一个路径字段 | runtime 先拆掉当前 session + services，再整体创建并应用新 runtime |
| teardown 可以在 session_shutdown 前做 | 必须在 handlers 之后、session invalidate 之前同步执行，否则扩展 TUI 组件会悬空 |
| 换会话就应重新弹一遍设置警告 | `takeUnreportedDiagnostics()` 按 type+message 去重，同样的警告跨会话替换只报一次 |
| resume 时 model/thinking 靠会话目录猜 | `_recordSelection()` 把 live 选择按需追加为树 entry，thinking 先钳制再比较，记录的是请求值 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Session：会话树与压缩](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md)
- [Context：上下文与压缩策略](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)
- [Modes and RPC：会话装配入口](/docs/CS/AI/LLM/Agent/Product/Pi/ModesAndRpc.md)
- [Evals：行为评测](/docs/CS/AI/LLM/Agent/Product/Pi/Evals.md)

## References

- [会话运行时（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/agent-session-runtime.ts)
- [会话管理器（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/session-manager.ts)
- [压缩实现（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/compaction/compaction.ts)
- [分支摘要（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/compaction/branch-summarization.ts)
- [Pi 压缩文档（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/compaction.md)

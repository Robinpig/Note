## Introduction

Pi 把能力藏在**基础操作**里：`@` 引用文件、`!` 跑命令、Enter/Alt+Enter 两种发送语义、一整套可自定义的快捷键。本页覆盖这些日常交互的完整机制——输入、Shell 集成、快捷键体系、模型与思考级别、消息队列与 TUI 形态。内容按 v1.10.0（commit `23b38e60`，2026-12-11 发布）源码核验。

Enter/Alt+Enter 对应的 steer/follow-up 队列语义见 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md)；会话树操作（`/tree` / `/fork` / `/clone`）在 [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md)；上下文文件在 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)。

## Enter a Prompt

- `Enter` 提交；`Shift+Enter`（或 `ctrl+j`）换行；`ctrl+g` 把当前编辑内容丢进外部编辑器（`externalEditor` 设置 → `$VISUAL` → `$EDITOR` → Windows 记事本 / 其他 `nano`）写长提示。
- `@` 触发文件模糊搜索，`Tab` 补全路径；一条消息可引用多个文件，启动参数也支持 `pi @README.md "总结一下"` 与管道 stdin（内容会前置到第一条提示）。
- 粘贴或拖拽图片进兼容终端即入上下文（macOS `ctrl+v`，Windows/WSL `alt+v`；快捷键在 `keybindings.json` 里可改，Windows 默认 `["alt+v", "ctrl+v"]`）。

## Steer, Follow Up, Abort

Pi 工作时还能继续输入，两种发送语义对应两种排队时机。二者落到 `AgentSession.prompt()` 的同一参数 `streamingBehavior` 上，类型定义是 `"steer" | "followUp"`（`src/core/agent-session.ts`）：

```typescript
export interface PromptOptions {
	/** Whether to dispatch extension commands and expand skill commands and prompt templates (default: true) */
	expandPromptTemplates?: boolean;
	/** Image attachments */
	images?: ImageContent[];
	/** When streaming, how to queue the message: "steer" (interrupt) or "followUp" (wait). Required if streaming. */
	streamingBehavior?: "steer" | "followUp";
```

| 操作 | 键位 | `streamingBehavior` | 时机 |
| :--- | :--- | :--- | :--- |
| Steering | `Enter` | `"steer"` | 插到**当前回合之后**，引导下一步生成（不必等整任务做完） |
| Follow-up | `Alt+Enter`（Windows `ctrl+q`） | `"followUp"` | 等 Pi 把当前**任务**全部做完才投入 |
| `alt+up`（Windows `alt+q`） | — | — | 把排队中的消息取回编辑器 |
| `Escape` | — | — | 中止当前运行，排队消息同时归还 |

键位差异来自 `keybindings.ts` 的平台分支——`app.message.followUp` 在 Windows 上默认 `ctrl+q`：

```typescript
	"app.message.followUp": {
		defaultKeys: windowsKeybindings ? "ctrl+q" : "alt+enter",
		description: "Queue follow-up message",
	},
	"app.message.dequeue": {
		defaultKeys: windowsKeybindings ? "alt+q" : "alt+up",
		description: "Restore queued messages",
	},
```

按 Enter 时交互模式直接以 steer 投递（`src/modes/interactive/interactive-mode.ts`）：

```typescript
			// If streaming, use prompt() with steer behavior
			// This handles extension commands (execute immediately), prompt template expansion, and queueing
			if (this.session.isStreaming) {
				this.editor.addToHistory?.(text);
				this.editor.setText("");
				await this.session.prompt(text, { streamingBehavior: "steer" });
```

「忙」的判定从 run 启动就开始（含压缩检查与 `before_agent_start`），这期间发出的消息会进入即将开始的 run，而不是被当成下一轮。

## Shell Integration

行首加 `!` 执行命令并**把输出送进对话**，`!!` 则静默执行——`excludeFromContext` 为真，输出不发给模型（`src/modes/interactive/interactive-mode.ts`）：

```typescript
			// Handle bash command (! for normal, !! for excluded from context)
			if (text.startsWith("!")) {
				const isExcluded = text.startsWith("!!");
				const command = isExcluded ? text.slice(2).trim() : text.slice(1).trim();
				if (command) {
```

但每条命令都是**独立的非交互 shell 进程**：`createLocalShellOperations()` 每次执行都 `spawn` 一个新子进程，没有跨命令的 shell 状态（`src/core/tools/bash.ts`）：

```typescript
export function createLocalShellOperations(shellName: string, resolveShellConfig: () => ShellConfig): BashOperations {
	return {
		exec: async (command, cwd, { onData, signal, timeout, env }) => {
			const timeoutMs = resolveTimeoutMs(timeout);
			if (signal?.aborted) {
				throw new Error("aborted");
			}
			const shellConfig = resolveShellConfig();
```

旧版社区文章里「导出的环境变量、切换的目录会保留」的说法已不成立：`!cd backend` 之后的下一条命令并不会停在 `backend`。要跨命令复现状态，用设置项在**每条命令前**垫 setup：

| 设置 | 作用 |
| :--- | :--- |
| `shellPath` | 指定 Bash 可执行文件 |
| `shellCommandPrefix` | 每条命令前执行的前缀（与命令以换行拼接） |

Bash 解析顺序：`/bin/bash` → `PATH` 上的 `bash` → 都没有才退到 `sh`；原生 Windows 先看配置路径，再 Git Bash，最后 `PATH` 上的 `bash.exe`。让 alias 可用（非交互 shell 默认不展开）的标准写法：

```json
{
  "shellCommandPrefix": "shopt -s expand_aliases\nsource ~/.bash_aliases"
}
```

前缀每条命令都会重跑，别放交互式命令；模型侧另有可选的 `powershell` 工具（PowerShell 7 或 Windows PowerShell）。

## Keybindings

快捷键背后是一套**命名动作**（如 `app.session.new`、`tui.editor.cursorUp`），默认绑定只是初始值——在 `<agent-dir>/keybindings.json` 里可改绑、可绑多个键、可用空数组禁用：

```json
{
  "$schema": "https://pi.dev/schemas/keybindings.schema.json",
  "app.session.tree": ["ctrl+shift+t", "alt+shift+t"],
  "tui.altScreen.pageUp": []
}
```

改完 `/reload` 生效；`/hotkeys` 随时查看当前会话实际激活的快捷键。常用默认键：

| 键 | 动作 |
| :--- | :--- |
| `ctrl+l` | 模型选择器 |
| `ctrl+p` / `shift+ctrl+p` | 正/反向循环模型 |
| `shift+tab` | 循环思考级别 |
| `ctrl+o` | 展开/折叠工具输出 |
| `ctrl+t` | 显示/隐藏 thinking 块 |
| `ctrl+x` | 复制（`/tree` 内为选中消息；否则最后一条 assistant 消息） |
| `ctrl+g` | 外部编辑器 |
| `alt+enter` / `alt+up`（Windows `ctrl+q` / `alt+q`） | 排队 follow-up / 取回 |
| `escape` | 中止 |
| `ctrl+c` | 第一次清空编辑器，第二次退出 |
| `ctrl+z` | 挂到后台（Windows 无默认，终端不支持 Unix 作业控制） |

编辑器内还有一套 emacs 风格移动（`ctrl+a`/`ctrl+e`/`ctrl+w`/`ctrl+u`/`ctrl+k`/`ctrl+y`…）；全屏模式下 `pageUp`/`pageDown`/`ctrl+shift+up/down`（跳到上/下一条标记消息）与 `ctrl+shift+f`（转录搜索）优先于编辑器动作。Windows Terminal 占用部分 Alt 组合，替代键见官方 Terminal Setup。

## Models and Thinking

`/model`（或 `ctrl+l`）打开选择器，只列出**凭证可用**的模型；在选择器里 `ctrl+s` 把当前模型存为启动默认。命令行侧：

```sh
pi --model sonnet:high              # provider/id 可选，:thinking 后缀可选
pi --provider openai --model gpt-6  # 限定 provider（需配合 --model）
pi --models "*-sonnet*,o3-mini"     # 启动作用域：glob/精确/模糊混排
pi --list-models claude             # 列出可用模型后退出
```

思考级别共七档，`shift+tab` 循环；`ThinkingLevel` 类型定义在 `packages/agent/src/types.ts`：

```typescript
export type ThinkingLevel = "off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max";
```

`--thinking` 会覆盖 `--model` 后缀并被模型能力钳制（`clampThinkingLevel`：请求级别被模型不支持时，向低一档回退并记录真实生效值）。凭证解析顺序：运行时 `--api-key` > `auth.json` 已存凭证 > `models.json` 的 `apiKey` > provider 环境变量或云厂商 ambient 凭证。

模型目录随包发布，可叠加 pi.dev 的新目录数据，缓存离线可用，`pi update --models` 强制刷新。除聊天模型，目录里还有**分类模型**（TypeSafe Jev、Cloudflare Clef/Clef Flash、OpenAI GPT-6 Luna 走 Decisions API——不对话，只对 JSON 状态做选择/是非/打分）与**图像模型**（OpenRouter 系列，`models.generateImages()`）。

### Model Labels, Rank and Thinking Levels (v1.9–v1.10)

v1.9.0 起 `/model` 选择器和模型搜索会显示模型的 `label`/`rank`。`label` 是模型列表里跟在名字后的短注记（如 `preset`、`hf cache`、`hf cache · draft for <preset>`），`rank` 控制同类项的排序——数值越低越靠前。llama.cpp 的多个来源（preset、models 目录、HF 缓存、缓存里某 preset 的副本/draft）就靠这两个字段区分（`extensions/llama/model-kind.ts`）：

```ts
/** `Model.rank`: presets and own model files first, then cache entries, then the preset's second entries. */
export function llamaModelRank(kind: LlamaModelKind): number {
	switch (kind.type) {
		case "preset":
		case "models-dir":
		case "unknown":
			return 0;
		case "cache":
			return 1;
		case "preset-repo":
			return 2;
		case "preset-draft":
			return 3;
	}
}

/** `Model.label`: the kind in a few words, naming the preset for its second entries. */
export function llamaModelLabel(kind: LlamaModelKind): string | undefined {
	switch (kind.type) {
		case "preset":
			return "preset";
		case "models-dir":
			return "models-dir";
		case "cache":
			return "hf cache";
		case "preset-repo":
			return `hf cache · same repo as ${kind.preset}`;
		case "preset-draft":
			return `hf cache · draft for ${kind.preset}`;
		case "unknown":
			return undefined;
	}
}
```

选择器把 label 渲染成灰色后缀（`model-selector.ts`）：

```ts
const labelText = item.model.label ? theme.fg("muted", ` · ${item.model.label}`) : "";
```

模型搜索还按 `rank` 加权惩罚（`model-search.ts` 的 `getModelSearchPenalty()`），让同名模型里更低 rank 的先出现。

v1.10.0 起，llama.cpp 模型的可用思考级别**从 chat template 读取**，而不再只靠静态能力声明（`extensions/llama/provider.ts` 的 `thinkingFromProps()`）：template 若渲染出多个 effort 级别，就用 `chat_template_kwargs` 把每个级别映射过去；若只读 `enable_thinking`，则提供开/关两级；老服务器没报 effort 时回退到搜索模板文本：

```ts
function thinkingFromProps(props: LlamaServerProps): LlamaThinking {
	const levels = props.chat_template_caps?.reasoning_effort_levels ?? [];
	if (EFFORT_LEVELS.some((level) => levels.includes(level))) {
		// `off: null` would hide off, so a template without a "none" level leaves off unmapped.
		const thinkingLevelMap: ThinkingLevelMap = levels.includes("none") ? { off: "none" } : {};
		for (const level of EFFORT_LEVELS) thinkingLevelMap[level] = levels.includes(level) ? level : null;
		return {
			reasoning: true,
			thinkingLevelMap,
			compat: { supportsReasoningEffort: false, thinkingFormat: "chat-template", chatTemplateKwargs: EFFORT_KWARGS },
		};
	}
	if (props.chat_template?.includes("enable_thinking")) {
		return {
			reasoning: true,
			thinkingLevelMap: { off: "off", minimal: null, low: null, medium: "medium", high: null, xhigh: null },
			compat: { supportsReasoningEffort: false, thinkingFormat: "qwen-chat-template" },
		};
	}
	return NO_THINKING;
}
```

**Why This Shape**：llama.cpp 同一个模型文件可能因 preset、缓存副本或 draft 出现在列表里多次，若不带 label/rank，用户和模糊搜索都无法分辨「哪个是正主」。把来源差异编码进目录字段而非 UI 特判，让 `/model`、搜索和退出时的恢复命令共享同一套排序。思考级别的动态探测则是为了跟上本地模型：能力声明往往缺失或过时，chat template 才是「这个模型实际支持哪些 effort」的权威来源，直接读它可避免把不支持的级别暴露给用户。

## TUI Shape

默认全屏模式（fullscreen）：编辑器与状态区固定，转录在窗口内滚动；`--tui-mode regular` 或 `/settings` 可切换回终端原生滚动。启动头部列出本次加载的指令与资源；底部状态栏随上下文占用与累计用量/成本实时更新。

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Extensions：扩展体系](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)
- [Providers：Provider 与模型目录](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)
- [Tools：工具系统](/docs/CS/AI/LLM/Agent/Product/Pi/Tools.md)
- [TUI：终端渲染机制](/docs/CS/AI/LLM/Agent/Product/Pi/TUI.md)
- [Configuration：设置优先级与持久化](/docs/CS/AI/LLM/Agent/Product/Pi/Configuration.md)

## References

- [Pi Usage（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/usage.md)
- [Pi Keybindings（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/keybindings.md)
- [Pi Shell Aliases（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/shell-aliases.md)
- [Pi Models（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/models.md)
- [PromptOptions / streamingBehavior（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/agent-session.ts)

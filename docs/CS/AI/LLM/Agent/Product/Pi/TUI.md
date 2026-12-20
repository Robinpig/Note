## Introduction

`pi-tui` 是 Pi 的终端 UI 库：把组件树布局成固定宽度的文本行，与上一帧逐行比较后只重写变化的行，并负责输入解析、编辑器、markdown 渲染和按键绑定。它不依赖 React、ink 或任何虚拟 DOM 框架；所谓「差分渲染」是**行级字符串比较 + 光标寻址**，不是组件级 reconciler。本页按 v1.10.0（commit `23b38e60`，2026-12-11 发布）源码核验。

三个先摆正的事实：① 组件 `render(width)` 返回 `readonly string[]` 且按**宽度**缓存，同一宽度不重复渲染；② 差分的粒度是整行，找到第一个 / 最后一个变化行后只重写这个区间；③ 一旦变化落在可视区之外（或终端宽度变了、行超宽），立即退回全量重绘，而不是滚动补偿。v1.10.0 在这三者之上又加了一层：普通模式下屏幕上方未变化的行**整行复用上一帧的终端结果**，5 万行 transcript 的一帧从约 57ms 降到约 8ms（见 [Long Transcript Rendering](#long-transcript-rendering)）。

## Rendering Pipeline

`TuiBase` 继承 `Container`，`renderNow()` / `requestRender()` 触发渲染，内部 `doRender()` 由 main-screen / alt-screen 两个子类实现。渲染节流有硬下限：`MIN_RENDER_INTERVAL_MS = 16`，`renderRequested` 与 `immediateRenderScheduled` 两个标志分别处理「稍后渲染」和「马上渲染」；`fullRedrawCount` 单独统计全量重绘次数。

一帧的生成顺序（`TuiMainScreen.doRender()`）：

1. `prepareFrame(width, height)` 先 `this.render(width)` 拿到原始行，再逐行生成终端行：屏幕上方未变行直接复用上一帧结果，其余行去掉 OSC 133 zone 标记（终端会把 `133;A` 当成新 shell prompt，从而结束程序状态 OSC 7501）、`resolveFakeCursor()` 把「假光标」标记解析成真实 SGR、`prepareLine()` 归一化文本行（行尾的 segment reset 不存进字符串，写出时才拼）；
2. 有 overlay 时 `compositeOverlays(lines, width, height)` 合成到行上——**合成发生在比较之前**，否则弹层的变化会被漏掉；若合成改动了屏幕上方某行，该行及其后的 pure 行本帧不再复用；
3. `extractCursorPosition()` 在 prepare 掉标记之前取出光标位置；屏幕上的行随后再 `prepareLine()`；
4. 与 `previousLines` 比较，决定 `fullRender(clear)` 还是差分；
5. 输出经 `BoundedTerminalWriter` 按块写出（上限 `MAX_RENDER_WRITE_CHARS`），整帧包在 `\x1b[?2026h` / `\x1b[?2026l` 同步输出里，避免闪烁。

```ts
	private prepareFrame(width: number, height: number): PreparedFrame {
		const rawLines = this.render(width);
		let pureRows = Math.max(0, rawLines.length - height);
		const reuseEnd = Math.min(this.previousPureRows, pureRows);
		let lines = new Array<string>(rawLines.length);
		const kittyRows = new Set<number>();
		for (let i = 0; i < rawLines.length; i++) {
			const raw = rawLines[i]!;
			if (i < reuseEnd && raw === this.previousRawLines[i]) {
				lines[i] = this.previousLines[i]!;
				if (this.previousKittyRows.has(i)) kittyRows.add(i);
				continue;
			}
			// Resolve fake cursors before compositing so overlays and line slicing see plain SGR codes.
			// Drop OSC 133 markers: the terminal reads 133;A as a new shell prompt, which ends program status (OSC 7501).
			lines[i] = this.resolveFakeCursor(raw.replace(OSC133_ZONE_PREFIX, ""));
			if (i < pureRows) lines[i] = this.prepareLine(lines[i]!, i, kittyRows);
		}

		// Composite overlays into the rendered lines (before differential compare)
		if (this.hasOverlayEntries) {
			const composited = this.compositeOverlays(lines, width, height);
			// ...
			lines = composited;
		}

		// Extract cursor position before preparing the lines, which drops the markers
		const cursorPos = this.extractCursorPosition(lines, height);

		for (let i = pureRows; i < lines.length; i++) lines[i] = this.prepareLine(lines[i]!, i, kittyRows);
		return { rawLines, lines, pureRows, kittyRows, cursorPos };
	}
```

`PreparedFrame` 除 `lines` 外还带回 `rawLines`（组件输出）、`pureRows`（可复用行上界）、`kittyRows`、`cursorPos`；`commitFrame()` 把这四项收进 `previous*` 字段供下一帧复用。

## Differential Rendering

差分从找出 `firstChanged` / `lastChanged` 开始：对 `max(newLines.length, previousLines.length)` 逐行做字符串不等比较——缺失行用 `undefined` 表示，因此「多一行 / 少一行」也算变化；新增行时把区间扩到末尾（`appendStart`）；Kitty 图片行还要通过 `expandChangedRangeForKittyImages()` 扩展范围（图片占多行，删一张要删掉它预留的全部行）。完全没变化时不写任何行，只调整硬件光标位置并 `commitFrame()`。

```ts
		const maxLines = Math.max(newLines.length, this.previousLines.length);
		for (let i = 0; i < maxLines; i++) {
			// A missing row differs from every line, also from an empty one, so added and removed rows count as changed.
			const oldLine = i < this.previousLines.length ? this.previousLines[i] : undefined;
			const newLine = i < newLines.length ? newLines[i] : undefined;

			if (oldLine !== newLine) {
				if (firstChanged === -1) {
					firstChanged = i;
				}
				lastChanged = i;
			}
		}
```

**全量重绘的触发条件**：首次渲染（`fullRender(false)`，不清屏）；终端宽度变化（换行位置变了，无法局部修正）；终端高度变化（Termux 的软键盘除外——那里全量重绘会让历史每次弹键盘都重放一遍）；`clearOnShrink` 开启且内容缩到已渲染最大高度以下且无 overlay；`firstChanged < prevViewportTop`（变化发生在滚出屏幕的历史里）；以及若干尾部边界（删除行走出 viewport、额外行超过一屏、单张 Kitty 图片比屏幕还高）。设置 `PI_TUI_DEBUG_REDRAW=1` 会把每次 `fullRender` 的原因写进 `pi-tui-debug.log`。

差分路径先算「屏幕行 = 缓冲区行 − viewportTop」，用 `\x1b[nB` / `\x1b[nA` 把光标移到第一个变化行，再逐行 `\x1b[2K` 清行后写入新内容；最后调用 `positionHardwareCursor()` 落到逻辑光标处。关键约束写在注释里：**差分只能触碰实际可见的内容**。行宽超过 `terminal.columns` 会被视为自定义组件忘了截断，写 crash 日志到 `pi-tui-crash.log`、清理终端状态后抛错——这不是「自动换行兜底」。

## Long Transcript Rendering

v1.9.1 + v1.10.0 针对「长 transcript 每一帧都把全部行处理一遍、比较一遍」做了一组优化，合并后的效果：普通模式下 **5 万行 transcript 一帧约 8ms（原约 57ms），渲染器少占约 40MB**；非 ASCII 换行约快 8 倍，overlay 合成快约 20 倍。

机制有两层。第一层是 `prepareFrame()` 的**行复用**：屏幕上方（`i < pureRows`，即 `rawLines.length - height` 之前）的行只依赖自己的组件行——overlay 和硬件光标都作用在底部屏幕。组件返回的结果在不变时是同一字符串对象（`render()` 的缓存语义），所以上一帧该行终端结果 `previousLines[i]` 可直接再用，Kitty 图片行标记也一并继承；diff 比较复用行时走字符串 identity，几乎零成本。行尾的 `SEGMENT_RESET` 改为写出时才拼、不存进缓存行，省下第二份字符串拷贝——这就是约 40MB 的来源。两个正确性例外：overlay 改动了屏幕上方某行（合成结果与原文不等）就把 `pureRows` 收缩到那一行；硬件光标开关改变假光标解析方式，`setShowHardwareCursor()` 把 `previousPureRows` 清零，全帧重新 prepare。

```ts
	/** The hardware cursor setting changes how fake cursors resolve, so no row's last result stays valid. */
	override setShowHardwareCursor(enabled: boolean): void {
		if (enabled !== this.getShowHardwareCursor()) this.previousPureRows = 0;
		super.setShowHardwareCursor(enabled);
	}

	/** Keep a frame's lines as the terminal's content, for the next frame's diff and reuse. */
	private commitFrame(frame: PreparedFrame): void {
		this.previousLines = frame.lines;
		this.previousRawLines = frame.rawLines;
		this.previousPureRows = frame.pureRows;
		this.previousKittyRows = frame.kittyRows;
		this.previousKittyImageIds = this.collectKittyImageIds(frame.lines, frame.kittyRows);
	}
```

第二层在 `utils.ts`：`visibleWidth()` / 换行 / 截断过去对所有非 ASCII 串都跑 `Intl.Segmenter`，但 Latin、希腊、西里尔、箭头、制表符、CJK 汉字、全角形式这些「独立字符」之间没有能合并它们的字素规则，逐字符切分即可。`isStandaloneGraphemeUnit()` 列出这些码位区间，`graphemesOf()` 对整段都是独立字符的串直接返回原串、只有混合了组合标记 / joiner / emoji 的片段才交给 segmenter：

```ts
/**
 * Grapheme clusters of a text run without ANSI codes. Standalone units are split per character:
 * Intl.Segmenter costs about 15x more than the slicing it serves, which made one non-ASCII
 * character slow down every row of a fullscreen frame.
 */
function graphemesOf(text: string): Iterable<string> {
	return isStandaloneGraphemeRun(text) ? text : segmentGraphemes(text);
}
```

### Why This Shape

优化的前提是「组件渲染结果按宽度缓存且返回同一字符串对象」——v1.6.0 把 `render()` 明确成 `readonly string[]` 正是为了让这份共享安全：没人能原地改缓存里的行。行复用只发生在屏幕上方，因为屏幕底部会被 overlay、光标、滚动改写，复用那里的结果必须处理更多失效条件；把边界划在 `rawLines.length - height`，正确性论证就收敛成「overlay 是否碰了上方行」与「光标设置是否变了」两点。segmenter 的跳过则是同类思路：先识别「一定不需要字素规则」的码位区间，把昂贵的 Unicode 分析只留给真正有歧义的地方。

## Layout

布局的产物是 `LayoutBox` 树：每个节点带 `rect`（x/y/width/height）、`clip`（与父 clip 的交集）、`children`、`layer`，以及可选的 `lines` / `lineOffset` / `scrollView`。`layoutComponent()` 递归分配矩形，`updateClips()` 自顶向下求交，`translateBox()` 平移子树。组件高度常常由它渲染出的行数决定，因此布局与渲染是交织的：

```ts
function renderCached(context: LayoutContext, component: Component, width: number): readonly string[] {
	const safeWidth = Math.max(1, Math.floor(width));
	let widths = context.renderCache.get(component);
	if (!widths) {
		widths = new Map<number, readonly string[]>();
		context.renderCache.set(component, widths);
	}
	let lines = widths.get(safeWidth);
	if (!lines) {
		lines = context.reusableOutput?.get(component)?.get(safeWidth) ?? component.render(safeWidth);
		widths.set(safeWidth, lines);
	}
	return lines;
}

function measureHeight(context: LayoutContext, component: Component, width: number): number {
	return renderCached(context, component, width).length;
}
```

`renderCache` 是 `Map<Component, Map<number, readonly string[]>>`——按组件、按宽度双层缓存，宽度不变就不重新渲染。**v1.6.0 起 `Component.render()` 返回 `readonly string[]`，`Container.render()` 在 children 未变时返回同一份缓存数组**（`Text` / `Markdown` / `Box` 早已如此）；扩展若原地修改 render 输出（含子类里改 `super.render()` 的结果）必须先拷贝。v1.6.0 还加了可选的 `reusableOutput`：当组件都没变、只是滚动位置移动时，`renderLayoutFrame()` 直接复用上一帧的 `renderCache`，一帧只花 O(viewport) 而不是重渲染整篇文档（v1.6.0 修复全屏滚动每帧重绘整篇 transcript 把 CPU 打满的问题）。栈类布局用 `allocateStackSizes()` / `visibleStackEntries()`（`components/stack.ts`）分配子项尺寸；`getLayoutNode()` 允许组件挂自定义布局策略（`layout-node.ts`）。行合成用 `compositeTuiLine()` 按 layer 叠加，颜色处理走 `oklab.ts` / `terminal-colors.ts`，宽度测量用 `utils.ts` 的 `visibleWidth()`（忽略 ANSI 与控制字符的可见宽度）和 `sliceByColumn()` / `getGraphemeCellRange()`（按字素簇切列，避免把宽字符或 emoji 切一半）。

## Input Processing

`StdinBuffer` 解决的是「一次数据事件可能只包含半个转义序列」：鼠标 SGR 序列 `\x1b[<35;20;5m` 可能分三次到达，直接解析会把 `\x1b` 当成 Escape 键。它按 CSI（终字节 0x40–0x7E）、OSC（ST 或 BEL 结束）、DCS / APC（ST 结束）、SS3、meta-key 分别判定完整性，只有完整序列才 emit `data`：

```ts
function isCompleteSequence(data: string): "complete" | "incomplete" | "not-escape" {
	if (!data.startsWith(ESC)) {
		return "not-escape";
	}

	if (data.length === 1) {
		return "incomplete";
	}

	const afterEsc = data.slice(1);

	// CSI sequences: ESC [
	if (afterEsc.startsWith("[")) {
		// Check for old-style mouse sequence: ESC[M + 3 bytes
		if (afterEsc.startsWith("[M")) {
			// Old-style mouse needs ESC[M + 3 bytes = 6 total
			return data.length >= 6 ? "complete" : "incomplete";
		}
		return isCompleteCsiSequence(data);
	}

	// OSC sequences: ESC ]
	if (afterEsc.startsWith("]")) {
		return isCompleteOscSequence(data);
	}
	// ...
}
```

两个超时值：`timeout = 50ms`（不完整键鼠序列）、`escapeTimeout = 10ms`（孤立 ESC 何时当 Escape 键，SSH 高延迟可调大）。但**已识别的终端回复头不走超时**——颜色查询 / XTVersion / Kitty 图形回复可能迟到，若按超时 flush，尾巴会变成普通文本、OSC 的 BEL 会变成 Ctrl+G（外部编辑器快捷键）。`\x1b[200~` / `\x1b[201~` 之间的内容进入 `pasteMode`，整体作为一次 `paste` 事件发出，不会被逐字解释成快捷键；v1.6.1 修复了大段粘贴时每个 chunk 都重扫整个缓冲区找结束标记导致的平方时间。WezTerm 开启 Kitty keyboard 后 Escape 按下是裸 `\x1b`、抬起是完整 CSI-u，缓冲区对连续的 `\x1b\x1b[` 特殊处理，只发第一个 ESC。

按键解析在 `keys.ts` / `keybindings.ts`：`Key` 是带 `name` / `shift` / `alt` / `ctrl` / `meta` 等字段的结构，Kitty CSI-u 编码可携带修饰键和按键事件类型。但**单独按下修饰键**在多数终端没有序列可解析，只能问操作系统：`native-modifiers.ts` 调用平台 helper 的实时查询（Windows / macOS / Linux 各有 native 实现）：

```ts
export function isNativeModifierPressed(key: ModifierKey): boolean {
	const helper = getNativePlatformHelper();
	if (!helper?.isModifierPressed) return false;
	try {
		return helper.isModifierPressed(key) === true;
	} catch {
		return false;
	}
}
```

## Editor and Components

`components/editor.ts` 是 Pi 的输入编辑器：多行文本、光标、自动补全、CJK 安全的撤销栈（`undo-stack.ts`）与 kill-ring（`kill-ring.ts`，Emacs 风格复制 / 粘贴）。编辑历史写入 `<agent-dir>/keybindings.json` 可改绑的命名动作体系（如 `tui.editor.cursorUp`），**没有硬编码的按键判断**——Pi 自己的开发规则也禁止新增 `matchesKey(keyData, "ctrl+x")` 这类硬编码。

其余组件各司其职：`text` / `truncated-text` 渲染文本，`v-stack` / `h-stack` / `box` / `spacer` 做布局，`scroll-view` 滚动，`select-list` / `settings-list` / `input` 做选择，`markdown` 渲染富文本，`cancellable-loader` / `loader` 做进度，`image` / `terminal-image` 处理 Kitty 图像协议，`alt-screen-flash` / `mouse-region` 处理特殊区域。`fuzzy.ts` 提供搜索排序，`latex.ts` 公式渲染，`autocomplete.ts` 补全状态机。

## Main Screen vs Alt Screen

| | `TuiMainScreen` | `TuiAltScreen` |
| :--- | :--- | :--- |
| `mode` | `"regular"` | `"fullscreen"` |
| 终端区域 | 主屏 + scrollback | 备用屏，退出时恢复 |
| 默认 | `--tui-mode regular` | 默认全屏 |
| 特殊处理 | 图片预留行、viewportTop、Termux 高度变化 | alt screen 序列、退出恢复 |

`TuiMainScreenRenderState` 保存 `previousLines` / `previousWidth` / `previousHeight` / `cursorRow` / `hardwareCursorRow` / `maxLinesRendered` / `previousViewportTop`，`captureRenderState()` / `restoreRenderState()` 用于状态取回；恢复时图片行会被换成 `REDRAW_LINE`（`\x1b_pi:redraw\x07`，一个不可能等于任何渲染行的哨兵，迫使下一帧重画该行）并清空 `previousRawLines` / `previousPureRows` / Kitty 行与 ID 集合，避免复用到已经失效的 Kitty 图像。退出时 `getExitRestorePrefix()` 负责重新显示光标并关闭颜色通知。

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| 用虚拟 DOM diff 做组件级更新 | 行级字符串比较，找 `firstChanged` / `lastChanged` 区间，逐个 `\x1b[2K` 重写 |
| 变化只在可视区内时才更新屏幕 | 变化落在 viewport 之上就 `fullRender(true)`，差分**只碰可见区** |
| 组件每次渲染都重新计算 | `renderCache` 按组件 + 宽度双层缓存；v1.6 起 `render()` 返回 `readonly string[]`、children 未变时返回同一数组；滚动-only 帧还能用 `reusableOutput` 复用上一帧 |
| 扩展可原地改 `render()` 返回的数组 | v1.6 breaking change：返回只读数组，`super.render()` 结果也要先 copy |
| 长 transcript 每帧都处理全部行 | v1.9.1+v1.10.0：屏幕上方未变行复用上一帧终端结果，`SEGMENT_RESET` 不入库；5 万行一帧约 8ms（原 57ms），少占约 40MB |
| 所有非 ASCII 字符都要 `Intl.Segmenter` 切字素 | 独立码位区间（Latin/希腊/西里尔/箭头/制表符/CJK/全角）逐字符切，只对含组合标记/joiner/emoji 的片段调 segmenter |
| 终端宽度变了靠差分修正 | 宽度变化必然全量重绘，因为换行位置全部改变 |
| stdin 收到 escape 就立刻当 Escape 键 | `StdinBuffer` 等完整性判定；孤立 ESC 等 10ms，其他不完整序列等 50ms；已知终端回复头**不超时 flush** |
| 修饰键状态从键盘序列解析 | 单独按修饰键通常没有序列，走平台 native helper 实时查询 |
| 行超出终端宽度会自动换行 | 视为组件 bug：写 crash 日志、停 TUI、抛错 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Interaction：日常交互与快捷键](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md)
- [Extensions：终端 UI 扩展点](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)
- [CodeMode：脚本调工具](/docs/CS/AI/LLM/Agent/Product/Pi/CodeMode.md)
- [OpenCode TUI（对照）](/docs/CS/AI/LLM/Agent/Product/OpenCode/TUI.md)

## References

- [pi-tui README（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/tui/README.md)
- [TUI 基类与接口（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/tui/src/tui.ts)
- [主屏帧准备与差分渲染（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/tui/src/tui-main-screen.ts)
- [布局与合成（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/tui/src/layout.ts)
- [字素切分与宽度测量（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/tui/src/utils.ts)
- [输入缓冲（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/tui/src/stdin-buffer.ts)
- [原生修饰键查询（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/tui/src/native-modifiers.ts)

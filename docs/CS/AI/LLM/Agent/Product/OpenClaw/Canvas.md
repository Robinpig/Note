## Introduction

`src/canvas/` 11 个非测试源文件（共 14 个），提供的是**让 agent 画东西**的能力：模型写一段 HTML/SVG 片段，它被包进一个受限的上文文档，投递到会话、设备面板或当前渠道，并能回报自身尺寸与截图。

听起来像"渲染一段 HTML"，实际难点全在**边界**上：

| 风险 | 这里的做法 |
| :--- | :--- |
| 模型写的脚本能做什么 | CSP `default-src 'none'`，白名单只放 CDN 与内联样式/脚本，`connect-src` 默认 `'none'` |
| 一个 widget 多大算合适 | 包装后 `WIDGET_HTML_MAX_UTF8_BYTES` 的硬线；每个作用域最多 32 个 |
| 投到哪儿 | presenter 契约：`assistant_message` / 设备 surface / `current_channel`，三者能力不同 |
| 谁替它收尺寸 | 注入的 bridge 脚本上报 `openclaw:widget-size`，另有截图桥 `openclaw:widget-snapshot` |

## Mental Model

### Three Destinations, One Presenter Abstraction

```ts
type ShowWidgetToolOptions = {
  sessionId?: string;
  agentId?: string;
  agentSessionKey?: string;
  inlineHostEnabled?: boolean;
  inlineClientAvailable?: boolean;
  pinnedOnly?: boolean;
  pinWithoutInlineClient?: boolean;
  presenters?: readonly WidgetPresenter[];
  ...
};
```

工具的行为由这几个开关组合出来，落到三条去向：

- **inline**（`assistant_message`）：跟在回复里的一次性可视化。要求客户端声明 `inline-widgets` 能力（`SHOW_WIDGET_REQUIRED_CLIENT_CAPS`）。
- **pin**（会话 dashboard）：持久化，之后还能找到。
- **channel presenter**（`current_channel`）：投给当前渠道的展示器（插件提供）。

`pinnedOnly` 把前两条关掉（"这个面只接受 pin"）；`pinWithoutInlineClient` 则是"没有 inline 客户端，但可以 pin"——比如只剩一个 dashboard。

### The Active Channel Has Exactly One Presenter

```ts
export function resolveCurrentChannelWidgetPresenter(presenters, context) {
  const matches = presenters.filter((presenter) => {
    if (presenter.target !== "current_channel") return false;
    try {
      return presenter.match(context);
    } catch {
      return false;
    }
  });
  return matches.length === 1 ? matches[0] : undefined;
}
```

`matches.length === 1` 而不是 `> 0`。两个 presenter 同时声称匹配当前渠道时，不选第一个——**宁可不投，也不猜**。猜错的后果是 widget 出现在错误的渠道（比如把内部诊断面板投到对外群），这比"这次没显示"严重得多。

`presenter.match` 抛错被吞掉（视为不匹配），因为 presenter 是插件代码，一行异常不该让整个能力不可用。

### Error Codes When No Presenter Exists

```ts
if (!presenter) {
  return { ok: false, error: { code: "no_eligible_node",
    message: "No widget presenter is registered for this target." } };
}
const errorCode = presenter.target === "current_channel" ? "presentation_error" : "node_error";
```

三个错误码分工明确：`no_eligible_node`（没有可用投递端）、`presentation_error`（渠道展示器失败）、`node_error`（设备节点失败）。调用方（模型）据此决定是"换个去向"还是"报告失败"。

<div style="text-align: center;">

![](./img/openclaw-canvas.svg)

</div>

<p style="text-align: center;">图 1. 一个 widget 的五段路：模型给的 HTML 片段 → 语法校验（worker 里跑）→ 包装成带 CSP 的文档（六段注入脚本）→ 投递（inline / pin / 渠道，presenter 唯一匹配）→ 回流（尺寸与截图）。底部是 canvas 文档落盘与 HTTP 路径的安全约束。</p>

### Input Validation: Syntax First, Then Size

### Script Syntax Is Checked in a Worker

```ts
import { findWidgetScriptSyntaxError } from "./widget-script-syntax.js";
```

`widget-script-syntax.worker.ts` 存在说明这件事被放进了 worker 线程：解析模型写的脚本是**不可信输入上的重活**，放主线程会卡住 Gateway。校验只做语法（能不能 parse），不做语义审计——语义边界交给 CSP。

### Fragments Only, Never Whole Documents

```ts
const COMPLETE_HTML_DOCUMENT_PATTERN = /^(?:<!doctype\s+html\b|<html\b)/i;
export function isCompleteHtmlDocument(html: string): boolean {
  return COMPLETE_HTML_DOCUMENT_PATTERN.test(html.trimStart());
}
```

工具 schema 里写得很直白："Send a fragment with optional style/script tags, not a full document or file path."

理由：完整文档自带 `<head>`、`<meta>`、`<base>`，这些会与外层包装打架（重复的 CSP meta、被 `<base>` 改写的相对路径）。片段化让外壳完全掌控安全头。

### Sizes in Bytes, After Wrapping

```ts
assertPinnedWidgetDocumentSize(html)  // → "pin exceeds effective dashboard budget (N UTF-8 bytes after wrapping)"
```

注意错误文案里的 **after wrapping**：pin 到 dashboard 的预算算的是**包装后**的大小，因为落盘和传输的都是包装产物。只量片段会让"片段刚好合规、包装后超限"这种情况在落盘时炸掉。

### Each kind Has Exactly One Value

```ts
const REMOVED_A2UI_ERROR = 'A2UI widgets were removed; use kind "html"';
const allKinds = ["html"];
```

A2UI 被移除后，`kind` 只剩 `html`，但错误消息仍然保留——老调用方带着 `kind: "a2ui"` 进来时，得到的是一句**可行动的**提示（"用 html"），而不是"未知 kind"。这类"移除后的兼容消息"比静默失败值钱。

## Wrapping: A Very Narrow CSP

```ts
return `<!doctype html>
<html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="referrer" content="no-referrer"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline' ${cdnSources}; script-src 'unsafe-inline' ${scriptSources}; font-src data: ${cdnSources}; img-src data:; media-src data: ${WIDGET_MEDIA_SOURCES.join(" ")}; connect-src ${connectSources};"><title>${escapeHtml(title)}</title><style>${WIDGET_BASE_STYLES}</style></head><body${bodyClass}>${widgetBridge}${errorBridge}${themeBridge}${chatHostBridge}${snapshotBridge}${sizeReporter}${widgetCode}</body></html>`;
```

逐条读这条 CSP，每一项都是"允许一件具体的事、其余全禁"：

| 指令 | 值 | 含义 |
| :--- | :--- | :--- |
| `default-src` | `'none'` | 兜底全禁 |
| `style-src` | `'unsafe-inline'` + CDN | 允许内联样式与 CDN 样式表 |
| `script-src` | `'unsafe-inline'` + CDN + `scriptOrigins` | 允许内联脚本与 CDN 库（需要时再追加来源） |
| `font-src` | `data:` + CDN | 字体只能 data URI 或 CDN |
| `img-src` | `data:` | **图片只能 data URI**：不能外链，避免通过图片请求泄露"谁看了这个 widget" |
| `media-src` | `data:` + 白名单 | 音视频同理 |
| `connect-src` | 默认 `'none'` | 默认**不允许任何网络请求**；只有显式传 `connectOrigins` 才放行 |

`${connectSources}` 那段是：

```ts
const connectSources = options.connectOrigins?.length ? options.connectOrigins.join(" ") : "'none'";
```

默认 `'none'` 是整个设计的核心取向：**widget 默认不能发网络请求**。一个"进度面板"不需要联网；需要联网的 widget 必须由调用方显式声明目标源，这个声明本身就是一次审核点。

`<meta name="referrer" content="no-referrer">` 是配套的一环：即使被嵌进某个带 URL 的上下文，也不向外泄露来源地址。

### Six Injected Scripts, One Job Each

```
widgetBridge   —— 与宿主通信
errorBridge    —— 捕获运行时错误并回传
themeBridge    —— 把宿主主题（浅/深）注入 CSS 变量
chatHostBridge —— 与聊天宿主交互
snapshotBridge —— 截图（toDataURL PNG 回传）
sizeReporter   —— 上报高度
```

按需注入、而不是让 widget 自己实现，好处是**契约统一**：所有 widget 用同一套消息形状，宿主只需实现一次。`WIDGET_SIZE_CONFIRMATION_HTML` 是尺寸协商用的最小文档——widget 高度未知时先用它占位。

### Screenshots Have Size Caps

```ts
'if(canvasWidth>16384||canvasHeight>16384||canvasWidth*canvasHeight>16777216)throw new ErrorCtor("widget snapshot dimensions exceed limit");'
```

两条限制：单边 16384、面积 16,777,216（即 4096×4096）。`toDataURL` 生成的 PNG 会以字符串回传，面积不设限时一张超大画布能瞬间耗尽内存。截图前还要 `setFill` 画背景——透明 PNG 贴到深色 dashboard 上会看不见内容。

## Documents: Two Constraint Sets, Disk and HTTP

### On Disk It Is a Directory Plus a manifest

```ts
export type CanvasDocumentManifest = {
  id: string;
  kind: CanvasDocumentKind;
  title?: string;
  preferredHeight?: number;
  createdAt: string;
  entryUrl: string;
  localEntrypoint?: string;
  externalUrl?: string;
  surface?: "assistant_message" | "tool_card" | "sidebar";
  retentionScope?: string;
  cspSandbox?: "scripts";
  assets: Array<{ logicalPath: string; contentType?: string }>;
};
```

`surface` 三值对应三种展示位，`retentionScope` 决定保留策略，`cspSandbox: "scripts"` 标记"这个文档允许脚本"（包装层据此决定脚本 CSP）。

### Paths and ids Both Go Through Whitelists

```ts
function normalizeLogicalPath(value: string): string {
  const normalized = value.replaceAll("\\", "/").replace(/^\/+/, "");
  const parts = normalized.split("/").filter(Boolean);
  if (parts.length === 0 ||
      parts.some((part) => part === "." || part === ".." || part.includes(":") ||
                 containsAsciiControlCharacter(part))) {
    throw new Error("canvas document logicalPath invalid");
  }
  return parts.join("/");
}
```

`..`（穿越）、`:`（Windows 盘符 / ADS）、控制字符（日志与终端注入）三类一次挡掉。反斜杠先归一成 `/`，否则 Windows 上 `a\..\b` 能绕过只判 `/` 的检查。

```ts
function normalizeCanvasDocumentId(value: string): string {
  if (!normalized || normalized === "." || normalized === ".." || !/^[A-Za-z0-9._-]+$/.test(normalized)) {
    throw new Error("canvas document id invalid");
  }
```

id 用**白名单字符集**（而非黑名单），长度不限但字符受限——id 来自外部（HTTP 路径），白名单是最省心的做法。

### Reads Must Confirm the Entry Is HTML

```ts
const entrypoint = normalizeLogicalPath(manifest.localEntrypoint);
if (!entrypoint.toLowerCase().endsWith(".html")) {
  throw new Error(`canvas document entrypoint is not HTML: ${id}`);
}
```

即使 manifest 是可信的（自己写的），也要校验入口后缀。理由：manifest 可以被手工编辑或从别处恢复，而"入口不是 HTML"意味着服务端会把任意文件当页面吐出去。

读取还有字节上限：manifest 2 MiB（`CANVAS_DOCUMENT_MANIFEST_MAX_BYTES`）、HTML `WIDGET_HTML_MAX_UTF8_BYTES`、每作用域最多 32 个 widget（`WIDGET_MAX_PER_SCOPE`）。

### HTTP Path and Node Capability

```ts
const CANVAS_HOST_PATH = "/__openclaw__/canvas";
export const CANVAS_DOCUMENTS_PATH = `${CANVAS_HOST_PATH}/documents`;

const CANVAS_NODE_CAPABILITY: PluginNodeCapabilitySurface = {
  surface: "canvas",
  scopeKey: "canvas:canvas",
};

export function resolveCanvasNodeCapability(pathCandidates: readonly string[]): PluginNodeCapabilitySurface | undefined {
  return pathCandidates.some(isCanvasDocumentHttpPath) ? CANVAS_NODE_CAPABILITY : undefined;
}
```

一个请求路径只要落在 `/__openclaw__/canvas/documents/` 下，就被判定为"需要 canvas 能力的节点操作"。`withCoreCanvasNodeCapability` 负责把它塞进能力清单：

```ts
export function withCoreCanvasNodeCapability(surfaces, enabled = true) {
  const withoutStaleCanvas = surfaces.filter((entry) => entry.surface.trim() !== CANVAS_NODE_CAPABILITY.surface);
  return enabled ? [CANVAS_NODE_CAPABILITY, ...withoutStaleCanvas] : withoutStaleCanvas;
}
```

先按 `surface` **去重**（防插件也注册了一个 canvas 能力造成两份），再决定置前还是移除。`enabled = false` 时是"剥掉"而不是"不添加"——因为清单可能来自别处，光不加挡不住已有的那份。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| widget 是"渲染模型给的 HTML" | 是包装成带 `default-src 'none'` 的受限文档，`connect-src` 默认 `'none'` |
| 图片可以外链 | `img-src data:` 只有 data URI——避免通过图片请求泄露访问者 |
| 脚本能在 CDN 白名单之外加载 | `script-src` = 内联 + 7 个固定 CDN 源 + 调用方显式追加的 `scriptOrigins` |
| 尺寸上限只量片段 | pin 的预算算**包装后**字节（错误文案写明 after wrapping） |
| 两个 presenter 匹配就选第一个 | 必须**唯一匹配**，否则视为没有（宁可不投也不猜错渠道） |
| 语法校验在主线程跑 | 在 worker（`widget-script-syntax.worker.ts`）里 parse，避免不可信输入卡住 Gateway |
| `kind: "a2ui"` 会被静默忽略 | 报 `A2UI widgets were removed; use kind "html"` |
| 路径检查判 `/` 就够 | 反斜杠先归一；`..` / `:` / 控制字符一并拒 |
| canvas 文档入口可以是任意文件 | 必须是 `.html`（manifest 不可信也要校验） |
| 能力清单只是追加 canvas | 先按 `surface` 去重再置前；关闭时是**剥掉**而不是不加 |
| 截图没有上限 | 单边 16384、面积 16777216；生成前还要铺底色（透明图在深色面板上看不见） |

## 读这一册要记住的三件事
1. **默认全禁，逐项放行**：CSP 从 `default-src 'none'` 起，`connect-src` 默认 `'none'`；需要联网的 widget 必须由调用方显式声明来源，这个声明就是审核点。
2. **投递靠 presenter 契约，且要求唯一匹配**：inline / pin / channel 三条去向，错误码分 `no_eligible_node` / `presentation_error` / `node_error`。
3. **落盘与 HTTP 都按白名单**：id 字符集白名单、logicalPath 拒 `..`/`:`/控制字符、入口必须是 `.html`，并各有字节与数量上限（manifest 2 MiB、每作用域 32 个）。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Tools.md)
- [Boards](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Boards.md)
- [ProgressCards](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ProgressCards.md)
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Widgets and inline visualizations](https://docs.openclaw.ai/canvas)
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/)

## Introduction

`packages/` 共 25 个目录，前面八册（AgentCore、Protocol、GatewayClient、AiCore、PluginSDK、MemoryHostSdk、WorkerRuntime、IdProtocol）拿走了产品语义最重的那些。剩下 **15 个小包、合计约 940 KB 源码**，没有一个是「某个功能」，它们全是**公共判断**：一段文本到底多长、列表在终端里对齐到几列、模型吐出一个坏掉的工具调用该怎么救、这个 URL 该不该允许出站、这个附件算文本还是二进制。本册把它们一次收口。

| 包 | 文件 | 体积 | subpath | 一句话职责 |
| :--- | :--- | :--- | :--- | :--- |
| `normalization-core` | 34 | 104.8 KB | 29 | 文本/数字/JSON 的规范化与计量底座 |
| `markdown-core` | 34 | 223.4 KB | 8 | Markdown 解析成 IR、按渲染宽度切块 |
| `tool-call-repair` | 11 | 133.8 KB | 1 | 流式识别并修复纯文本里的工具调用 |
| `terminal-core` | 23 | 55.3 KB | 20 | 终端宽度、ANSI、表格、提示符 |
| `retry` | 1 | 13.8 KB | 1 | 退避、abort 竞速、睡眠上限 |
| `model-catalog-core` | 16 | 100.9 KB | 10 | 模型清单的归一、合并键、定价 |
| `acp-core` | 14 | 55.2 KB | 10 | ACP 会话身份与鉴权脱敏 |
| `media-core` | 12 | 35.9 KB | 11 | MIME 嗅探、附件分类、入站路径策略 |
| `media-generation-core` | 5 | 23.1 KB | 4 | 生成能力的模型引用与归一 |
| `media-understanding-common` | 9 | 16.4 KB | 9 | 理解类 provider 的公共形状 |
| `net-policy` | 7 | 29.3 KB | 6 | IP 判定与 URL 脱敏 |
| `workboard-contract` | 2 | 23.9 KB | 1 | 会话面板的数据契约 |
| `mermaid-renderer` | 4 | 23.7 KB | 1 | 图表渲染（含预打包脚本） |
| `plugin-package-contract` | 5 | 8.0 KB | 1 | 插件包的目录顺序与分类 |
| `sdk` | 14 | 93.3 KB | 1 | 对外 SDK 门面（客户端 + 事件重放） |

文件数与体积按 `src/` 下 `.ts` 计（含 `*.test-support.ts` 这类测试支撑文件——它们和源码同目录，不能当测试忽略），`session-url-contract` 已在 Protocol 册讲过，不重复。

它们有三个共同气味：版本恒 `0.0.0-private`；依赖极少（`retry`、`workboard-contract`、`plugin-package-contract`、`media-understanding-common` **零运行时依赖**）；导出方式是**大量窄 subpath**，不是一个大桶。`normalization-core` 29 个 subpath、`terminal-core` 20 个、`media-core` 11 个——这不是洁癖，而是为了让「只想用 `utf16-slice` 的包」不必把 `libphonenumber-js` 拖进依赖图。

七个容易问错的问题，对应的落点：

| 问题 | 答案落在 |
| :--- | :--- |
| 「字符串长度」在仓库里有几种口径 | 三种：UTF-16 单元、码点、字形簇，各有专门的包内工具 |
| 切块为什么不能按字符数切 | 渲染宽度才算得准，见 `render-aware-chunking` |
| 模型写了段像工具调用的文本，谁来救 | `tool-call-repair`，且有四道字符预算 |
| 终端表格为什么要自己实现 | 全角字符与 ANSI 序列让 `string-width` 单用不够 |
| 出站 URL 该拦什么 | `net-policy`：云元数据地址、IPv4-mapped、非 canonical 写法 |
| 附件是文本还是二进制凭什么定 | 先嗅探 1 MiB，再按 MIME 族分类，最后才看扩展名 |
| 对外 SDK 与 `gateway-client` 什么关系 | `sdk` 是门面：包装传输、事件重放与会话投影 |

## Mental Model

三个维度贯穿全册，任何一处结论都能挂上去：

1. **计量单位**。同一个「长度」在四种语境下含义不同：UTF-16 单元（JS 字符串原生）、码点（语言字符）、字形簇（人眼看到的字）、渲染宽度（终端列）。跨语境直接比较是本仓库里最容易写出的 bug。
2. **兼容责任在谁**。窄 subpath 把兼容责任交给**消费者**：你要 `grapheme` 就显式 import 它，破坏性改动只影响真正用它的人；大桶导出则把所有人的版本绑在一起。
3. **失败怎么表达**。纯函数优先返回 `undefined`（`asFiniteNumber`、`normalizeOptionalString`），只有「调用方一定写错了」才抛（`parseCanonicalIpAddress` 的非法输入、`TOOL_TEXT` 的预算超限）。

图 1. CoreUtils 全景：五族、三种计量、一条「先嗅探再分类」的链：读图顺序是从底层 `normalization-core` 起，凡是「长度」「相等」「序列化」的判断都在那里。

<div style="text-align: center;">

![](./img/openclaw-core-utils.svg)

</div>

## Text Layer: Three Kinds of Length

`normalization-core` 的 34 个文件里，最容易被低估的是 `utf16-slice.ts`（1.8 KB）和 `grapheme.ts`（5.4 KB）。

`sliceUtf16Safe` 解决的是「按 UTF-16 下标切片可能把代理对劈开」这件事，但真正被大量调用的是它的邻居 `avoidTrailingHighSurrogateBreak(text, start, end)`：给一个候选切点，如果 `end-1` 是高代理、`end` 是低代理，就把切点挪一位（优先往前挪，挪到 `start` 就往后挪）。这段逻辑只有十几行，却是所有「按字节/字符预算切分」的前置条件——切在代理对中间，后面任何编码都会得到替换字符。

`grapheme.ts` 再往上一层：用 `Intl.Segmenter(undefined, { granularity: "grapheme" })` 找出所有字形簇边界，并用**位图**（`Uint32Array`，每个字 32 位）记下来，`findGraphemeChunkEnd(text, start, maxEnd, preferredEnd, allowPartial)` 就能在「不超过 maxEnd」的前提下尽量靠近 `preferredEnd` 落刀。为什么要位图而不是数组：长文本的边界数量接近字符数，数组的分配与遍历成本都很实在。

`cjk-chars.ts` 是第三层，也是全仓最常被引用的那个常量：

```ts
export const CHARS_PER_TOKEN_ESTIMATE = 4;
```

它按「4 个字符 ≈ 1 个 token」估预算，但对 CJK 做了**加权**——两档区段表（`0x3000–0x319f`、`0x4e00–0x9fa5`、`0xac00–0xd7af`、`0xff01–0xff60`，以及第二档的 `0x1100–0x11ff`、`0x2e80–0x2fff` 等）内的字符按更高权重计入。还有一条 `TOKEN_PRESSURE_RUN_RE` 专门盯「16 个字符以上的 base64/类 base64 长串」以及 `[{}[\]:,]`——这些是 token 消耗的尖峰，按字符数估会严重低估。

`stable-stringify.ts`（4.4 KB）做的是「同一份对象永远序列化成同一串」，用于哈希与比较：

- 用 `WeakSet` 做循环检测（检测到就按循环处理，而不是栈溢出）；
- 接受一个 `normalizeString` 回调，让调用方决定字符串在序列化前怎么归一（例如 NFC）；
- 提供 `writeStableStringify(value, write, normalizeString)` 流式版本，避免拼出巨大中间串。

`number-coercion.ts`（11.7 KB）是一组极小的判别函数堆起来的：`asFiniteNumber`（只认有限数）、`asPositiveFiniteNumber`（还要 > 0）、`floorPositiveFiniteNumber`（再取整）、`clampNumber` / `clampInt`。这套命名的价值在于**看名字就知道会不会返回 `undefined`**，调用方不必写 `typeof x === "number" && Number.isFinite(x)`。

## markdown-core: The IR Is a First-Class Citizen

这个包 223.4 KB，`ir.ts` 一个文件 43.1 KB。它的做法不是「把 Markdown 渲染成 HTML」，而是**先解析成一棵带元数据的 IR**，再由不同的渲染者消费：

- `ir-metadata.ts` 给块挂 `MarkdownBlockSpan`、给列表项挂 marker、给原始 HTML 挂标签元数据；
- `ir-spans.ts` 维护样式与注解的区间，并提供 `mergeStyleSpans` / `mergeAnnotationSpans`；
- `ir-slice.ts` 按区间切 IR——**切的是结构，不是字符串**；
- `ir-annotations.ts` 记录 assistant 转录的角色边界与图片 alt。

有了这层，`render-aware-chunking.ts` 才成立：它先 `renderChunk(ir)` 渲染出候选块，再 `measureRendered(rendered)` 量**渲染后的宽度**，超限就回退到更小的源区间重来。这个方向和我们直觉相反——不是「按字符数切好再渲染」，而是「先渲染，量不准就切源」。

```ts
export type RenderMarkdownIRChunksWithinLimitOptions<TRendered> = {
  ir: MarkdownIR;
  limit: number;
  measureRendered: (rendered: TRendered) => number;
  renderChunk: (ir: MarkdownIR) => TRendered;
  assistantTranscriptRoleMessageBoundaries?: boolean;
};
```

第三个亮点是 `reasoning-tags` 三件套（`reasoning-tag-parser.ts` 18.6 KB、`reasoning-tag-syntax.ts` 11.2 KB、`reasoning-tags.ts` 19.2 KB）。模型会把思维链包在 ` reasoning ` 一类标签里，但**代码块里的同名标签不是思维链**——所以解析器必须同时判断「这个位置在不在代码区内」（`isInsideCode`）、「这行是不是 Markdown 容器行」（`MARKDOWN_CONTAINER_LINE_RE`：引用、列表、有序列表的缩进前缀），并用 `reduceReasoningText` 做增量归约，支持流式输入。

`tables.ts`（10 KB）与 `table-layout.ts` 处理 GFM 表格，`markdown-it-cjk-friendly` 则专门解决「中文没有空格，按空格断行会断在词中间」——这两块合起来才是「中文 Markdown 能正常显示」的完整原因。

## tool-call-repair: Catching Bad Model Output

`tool-call-repair` 只有 1 个 subpath，内部 11 个文件，其中 `stream-normalizer.ts` 42.5 KB、`payload.ts` 21.4 KB、`attempt.ts` 13.7 KB。它要解决的问题是：**模型有时不调用工具，而是把工具调用写成了普通文本**（XML 片段、JSON 片段、`Action:` 形式的 ReAct 文本），而这段文本已经流式发给用户了。

核心是「一边流一边判」而不是「等整段再判」。`stream-normalizer.ts` 依赖 `stream-normalizer-snapshot.ts` 做现场快照（发现候选、按内容顺序排、记录候选区间），依赖 `stream-normalizer-suppression.ts` 决定「这段已经发出去的要不要收回」。

`attempt.ts` 定义了四道字符预算，全部是硬上限：

| 常量 | 值 | 防的是什么 |
| :--- | :--- | :--- |
| `MAX_SCAN_CHARS` | 20,000 | 单次扫描窗口过大 |
| `MAX_JSON_CANDIDATES` | 20 | 候选爆炸 |
| `MAX_JSON_CANDIDATE_CHARS` | 8,000 | 单个 JSON 片段过大 |
| `MAX_ATTEMPT_CHARS` | 256,000 | 整体尝试规模 |

在解析前还有一层正则粗筛 `TOOL_TEXT_PREFILTER_RE`，只放行含 `tool_calls` / `function_call` / `"name"`/`"arguments"` 一类键名 / `<tool_call` / `Action:` / `[END_TOOL_REQUEST]` 的文本。这一步很关键：绝大多数普通回答在正则层面就被否掉，不必进后面的解析器。

识别的形状有四种：`json_tool_call`、`xml_tool_call`、`bracketed_tool_call`、`react_action`（`attempt.ts` 的 `kind` 联合类型）。

还有一条保护机制叫 `protection-fast-path.ts`：维护一组「保护区」（例如代码块），扫描时用 `isOffsetInProtectedRanges` 跳过——否则模型在回答里贴一段示例代码，里面的 `{"name": ...}` 就会被当成真调用。

## terminal-core: Width, Sequences, Recovery

终端这一组 20 个 subpath，核心是两件事：**可见宽度**与**逃生序列**。

`ansi-sequences.ts`（7.8 KB）提供 `iterateAnsiSegments`，把一段带色字符串拆成「控制序列 / 可见文本」两类片段；`ansi.ts` 在此之上实现 `visibleWidth`、`truncateToVisibleWidth`、`iterateGraphemes`。所有宽度计算都同时考虑字形簇与全角字符——这就是为什么不能只用 `string-width`。

`table.ts` 17.5 KB 是最大的单文件，因为它要同时做：按列测量（含 ANSI 与全角）、三种对齐（`left` / `right` / `center`）、home 目录折叠（`normalizeHomeDirValue` / `resolveEffectiveHomeDir`）、以及跨平台换行符。`table-stack.test-support.ts` 与 `table-runtime.test-support.ts` 说明表格有两种运行模式（静态栈与运行时流式）各有一套测试支撑。

`safe-text.ts` 做 `sanitizeTerminalText`——防止模型输出里的控制字符直接打到用户终端上。`restore.ts` 处理「进程异常退出后终端还停在颜色/光标状态」，`osc-progress.ts` 用 OSC 序列做进度条，`note.ts`（5.3 KB）是带样式的提示块。

## Policy Layer: Outbound, Attachments, Models, Sessions

`net-policy` 7 个文件里 `ip.ts` 10.7 KB、`redact-sensitive-url.ts` 15.7 KB。IP 判定有一套明确的分层：

- `parseCanonicalIpAddress` 只认规范写法；`parseLooseIpAddress` 允许宽松写法（`normalizeIpParseInput` 先归一）；
- `isCanonicalDottedDecimalIPv4` 与 `isLegacyIpv4Literal` 分开——`0177.0.0.1` 这类八进制/短写形式能被宽松解析，但**不能当作规范地址**；
- `normalizeIpAddress` 会把 IPv4-mapped IPv6（`::ffff:127.0.0.1`）折回 IPv4，否则「看起来是 v6 其实是本机」的绕过就成立；
- 一条硬编码的云元数据集合：`CLOUD_METADATA_IP_ADDRESSES = { "100.100.100.200", "fd00:ec2::254" }`，任何出站策略都必须先过它。

`redact-sensitive-url.ts` 负责把 URL 里的 userinfo（`user:pass@`）等敏感部分抹掉再进日志；`url-protocol.ts`、`url-userinfo.ts` 是它的两个窄口径零件。

`media-core` 的链路是「**先嗅探，再分类，最后才看扩展名**」：

| 环节 | 位置 | 关键值 |
| :--- | :--- | :--- |
| 内容嗅探 | `mime.ts` `detectMime` | `FILE_TYPE_SNIFF_MAX_BYTES = 1 MiB` |
| 分类 | `attachment-classify.ts` | 7 类：`text` / `document` / `image` / `audio` / `video` / `archive` / `binary` |
| 字符集 | 同上 | 只认三种：`utf-16le` / `utf-16be` / `windows-1252` |
| 扩展名映射 | `EXT_BY_MIME` | 反向表，用于落盘命名 |
| 入站路径 | `inbound-path-policy.ts` | 决定收到的媒体允许落在哪 |
| 有上限读 | `read-byte-stream-with-limit.ts` | 流式读到上限就停 |

`_SNIFF_MAX_BYTES = 1 MiB` 这个数值得记住：超过 1 MiB 的文件不再嗅探内容，只按扩展名/声明类型判断——这是「宁可判错也不读整个文件」的取舍。

`model-catalog-core` 是模型清单的归一中心。它的枚举都是「闭集」：`MODEL_CATALOG_INPUTS = ["text","image","video","document"]`、`MODEL_CATALOG_STATUSES = ["available","preview","deprecated","disabled"]`、`MODEL_CATALOG_MAX_CONTEXT_WINDOWS = 16`（一个模型最多声明 16 档上下文窗口）。`model-catalog-normalize.ts` 26.1 KB 负责把三路来源（manifest / provider-index / 远端 overlay）的字段洗成同一形状，`buildModelCatalogMergeKey` / `buildModelCatalogRef` 定义「两个模型条目算同一个」的判据，`model-catalog-pricing.ts` 8.7 KB 处理定价叠加，`remote-catalog-bundle.ts` 22.9 KB 是远端目录包的封装。

`acp-core` 的两个重头文件不是类型而是**纪律**：`structured-auth-redaction.ts` 12.2 KB 负责把 ACP 消息里的鉴权材料抹掉；`runtime/session-identity.ts` 7 KB 把会话身份归成两态（`pending` / `resolved`）并记录来源（`ensure` / `status` / `event`）——同一个会话可能从三条路径得知身份，来源字段就是「这条信息有多可信」的注释。

三个小契约包不值得单独成册，但都有明确归属：`workboard-contract`（`index.ts` 11.2 KB + `sessions-board.ts` 12.5 KB）是会话面板的数据形状；`plugin-package-contract` 定义插件包的目录顺序（`catalog-order`）、路由（`catalog-route`）、分类（`categories`）与推荐提示（`recommended-prompts`）；`mermaid-renderer` 把渲染器与一份**预打包的 `pele.min.ts`** 放在一起，配合 `dompurify` 做净化。

## retry: Six Things in 13.8 KB

这个包只有一个文件，但把「重试」拆成了六个互不依赖的零件：

1. **abort 竞速**。`racePromiseWithAbortSignal(operation, signal, createError)` 同时支持传 Promise 与传工厂函数；工厂函数同步抛出的错误会转成 reject（注释说明要保留原始 rejection 身份，包括非 Error 值）。信号已 abort 时，若传的是工厂则**根本不执行**。
2. **退避计算**。`computeBackoff({ initialMs, maxMs, factor, jitter }, attempt)` 是纯函数：`min(maxMs, initialMs × factor^(attempt-1))` 再叠 jitter；`computeBackoffSchedule(scheduleMs, attempt)` 走固定序列。
3. **睡眠上限**。`resolveSleepDelayMs(ms)` 与 `MAX_TIMER_TIMEOUT_MS = 2_147_000_000` 对齐 `setTimeout` 的 32 位上限——超过这个毫秒数，定时器会立刻触发，退避就变成了忙等。
4. **监管者**。`RetrySupervisor` 持有状态，`createRetryRunner(runtime)` 返回带注入时钟/睡眠能力的 runner，`retryAsync` 是默认实例。
5. **配置解析**。`resolveRetryConfig` 把调用方零散参数折成 `RetryConfig`。
6. **错误归一**。`toRetryError(value, "Non-Error thrown")` 把任意抛出值变成 Error。

## SDK: A Facade, Not a Second Implementation

`sdk` 93.3 KB，`client.ts` 22.5 KB、`run-event-replay.ts` 19.4 KB、`transport.ts` 9 KB、`event-hub.ts` 4.7 KB。它的依赖说明了定位：`@openclaw/gateway-client` + `@openclaw/gateway-protocol` + `normalization-core` + `retry`——**传输直接用现成的**，自己只做三件事：

- **会话投影**：`chat-projection.ts` 把事件流压成聊天视图；`isTerminalRunEvent` / `readChatProjection` 是它的两个判据。
- **事件重放**：`EventHub` 带一个 `replayLimit`（默认 **0**，即默认不重放），`run-event-replay.ts` 用 `computeBackoff` + `sleepWithAbort` 做带退避的重连重放，并在重放前用 `normalizeSessionKeyPreservingOpaquePeerIds` / `parseAgentSessionKey` 校验会话键。
- **收据**。`readGatewayEventReceipt` / `takeGatewayResponseReceipt` 让调用方能区分「这个事件我已经处理过」与「这是新事件」——重放的前提是幂等。

## Corrections

| 常见说法 | 实际情况 |
| :--- | :--- |
| `normalization-core` 只是一个工具函数集合 | 它是 29 个窄 subpath 的计量底座，混用单位会直接出错 |
| 字符串长度就是 `.length` | 那是 UTF-16 单元；字形簇要看 `grapheme`，终端列要看 `visibleWidth` |
| 切块按 token 估算乘 4 即可 | CJK 有加权区段，长 base64 串另有压力检测 |
| Markdown 切块是按字符切的 | 先渲染、量渲染宽度，超限再回退切源 IR |
| `reasoning-tags` 只是找标签 | 还要判断是否在代码块/容器行内，并做流式增量归约 |
| `tool-call-repair` 等整段再处理 | 全程流式，靠快照与抑制两部分配合 |
| 终端宽度用 `string-width` 就够 | 还要处理 ANSI 序列与字形簇，`ansi-sequences.ts` 与 `ansi.ts` 各管一半 |
| 附件类型看扩展名 | 先嗅探内容（上限 1 MiB），扩展名只是兜底 |
| 出站只拦 RFC1918 | 还要拦云元数据地址、IPv4-mapped、非 canonical 写法 |
| `sdk` 是另一套客户端实现 | 传输复用 `gateway-client`，自己只做投影、重放与收据 |
| `retry` 只是 `setTimeout` 包一层 | 还有 32 位定时器上限、abort 竞速与非 Error 归一 |

## 读这一册要记住的三件事
1. **先定单位，再写预算**。凡是「长度」相关的常量（`CHARS_PER_TOKEN_ESTIMATE = 4`、`FILE_TYPE_SNIFF_MAX_BYTES`、`MAX_SCAN_CHARS`）都必须先问清是字符、字节、码点还是渲染列。
2. **窄 subpath 是兼容策略，不是风格**。29 / 20 / 11 个导出点的目的是让破坏性改动只影响真正用它的人。
3. **兜底逻辑全部有预算**。`tool-call-repair` 四道字符上限、`net-policy` 的地址集合、`retry` 的定时器上限——没有上限的兜底会变成新的故障源。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [AgentCore](/docs/CS/AI/LLM/Agent/Product/OpenClaw/AgentCore.md)
- [AiCore](/docs/CS/AI/LLM/Agent/Product/OpenClaw/AiCore.md)
- [Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md)
- [ModelCatalog](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ModelCatalog.md)
- [Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md)
- [Crates](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Crates.md)
- [GatewayClient](/docs/CS/AI/LLM/Agent/Product/OpenClaw/GatewayClient.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Intl.Segmenter](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter)
- [markdown-it](https://markdown-it.github.io/)
- [ipaddr.js](https://github.com/whitequark/ipaddr.js)
- [file-type](https://github.com/sindresorhus/file-type)
- [DOMPurify](https://github.com/cure53/DOMPurify)

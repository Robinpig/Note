## Introduction

Boards 是 OpenClaw 里最容易被低估的一块：它看起来只是一个"会话里的小仪表盘"，但在实现上它是**唯一一个把会话状态、HTML 内容与第三方网络能力同时放进一个视图的地方**。于是它同时要解决三个互相冲突的诉求：

1. 布局必须是**确定性**的（多端打开同一个板，位置一致、顺序一致）；
2. 内容必须是**不可信**的（widget 里的 HTML 由模型生成，不是我们写的）；
3. 能力必须是**显式授权**的（这个 widget 能不能读 GitHub、能不能调工具，要一条条批）。

规模上它不喧哗：`src/boards` 28 个文件、`packages/workboard-contract` 3 个文件，旁边还有 `src/canvas` 18 个文件负责 HTML 内容的生成与沙箱化。但 28 个文件里有两份各 16 KB 的 SQLite store、一份 14 KB 的 codec、一份 13 KB 的 store 主体——说明**真功夫在持久化与并发**，不在画界面。

这一册讲三件事：板是什么形状、内容怎么被隔离、能力怎么被批出去。

## Mental Model

### A Board Is a View of a Session, Not Its Own Resource

Boards 的归属单位是会话：`BoardSessionTarget = { sessionKey, agentId? }`，store 的每个方法第一个参数都是它。这意味着：

- 板不跨会话共享，换会话就是另一块板；
- 板的快照随会话走，会话被清理时板也一起走；
- 没有"全局看板"，所有看板都是"某个会话的看板"。

这个选择解释了后面所有的形状：布局用 `position` 整数排序而不是绝对坐标，因为板要跟着会话窗口伸缩；能力声明挂在 widget 上而不是板级全局，因为同一个会话里不同 widget 的信任级别不同。

### Three Responsibilities: Layout, Content, Capabilities

| 层 | 由谁管 | 关键约束 |
| :--- | :--- | :--- |
| 布局 | `board-layout.ts` | tabId 正则、尺寸预设、`position` 归一化、props ≤ 8 KiB |
| 内容 | `contentKind` 三值 + canvas | HTML ≤ 10 MiB、MCP App、插件组件三类 |
| 能力 | `board-capabilities.ts` | 精确 HTTPS origin ≤ 32、工具 ≤ 64、四态授权 |

三层之间是**逐层收紧**的关系：布局层先决定"有几个格子"，内容层决定"格子里放什么"，能力层决定"这个格子里的东西能对外说什么话"。任何一层都不信任上一层给的输入——`normalizeBoardWidgetDeclared` 会把声明整个重新校验一遍，而不是"上游已经验过了就直接用"。

<div style="text-align: center;">

![](./img/openclaw-boards.svg)

</div>

<p style="text-align: center;">图 1. 一块板的四层：左上是布局与尺寸预设（位置一律归一化），左下是七种 op 与三种错误码，右上是三类内容与能力声明的四态授权，右下是内置的 report 与 GitHub Actions 绑定；底部是那张"声明必须是授权子集"的判定。</p>

## Layout

### Five Size Presets

```ts
export const BOARD_SIZE_PRESETS = {
  sm: { sizeW: 3, sizeH: 3 },
  md: { sizeW: 6, sizeH: 4 },
  lg: { sizeW: 8, sizeH: 6 },
  xl: { sizeW: 12, sizeH: 8 },
  full: { sizeW: 12, sizeH: 8 },
} as const;
```

`xl` 与 `full` 的宽高完全一样，差别在语义而不是尺寸：`full` 表示"占满当前行"，`xl` 表示"最大尺寸但可以并排"。把它俩合并成一个值，会让"我想占满"这个意图无处表达。

`sizeW` / `sizeH` 是**栅格单位**，不是像素。板自身有一个列宽，widget 只是声明自己横跨几格——这样同一块板在手机上退化成单列、在宽屏上铺开，不需要服务端重算任何东西。

### Positions Are Normalized, Not Stored

排序逻辑很短，但它决定了多端一致性：

```ts
export function normalizeOwnedBoardLayout(layout: BoardLayout): BoardLayout {
  const tabs = layout.tabs.sort(comparePosition);
  tabs.forEach((tab, position) => { tab.position = position; });
  const tabPosition = new Map(tabs.map((tab) => [tab.tabId, tab.position]));
  const widgets = layout.widgets.sort((a, b) => {
    const tabDelta =
      (tabPosition.get(a.tabId) ?? Number.MAX_SAFE_INTEGER) -
      (tabPosition.get(b.tabId) ?? Number.MAX_SAFE_INTEGER);
    return tabDelta || a.position - b.position;
  });
  const nextPosition = new Map<string, number>();
  for (const widget of widgets) {
    const position = nextPosition.get(widget.tabId) ?? 0;
    widget.position = position;
    nextPosition.set(widget.tabId, position + 1);
  }
  return { tabs, widgets };
}
```

三个细节值得注意：

- **tab 的 `position` 被写成 0..n-1**，不留空隙。前端不需要处理"位置 3 和 17 之间插一个"的浮点/小数排序问题。
- **widget 先按所属 tab 的位置排，再按自己的 position 排**。所以删掉一个 tab 时，它下面的 widget 不会散落到别处——它们的所有者已经不在，排序键退化成 `MAX_SAFE_INTEGER`，会被排到最后，随后由校验层报 `not_found`。
- **每个 tab 内的 widget position 独立从 0 开始**（`nextPosition` 按 tabId 分桶）。这是"位置"而不是"全局序"的证据。

### Naming and Limits

- `BoardTabIdSchema` 是 `^[a-z0-9-]{1,40}$`——小写、数字、连字符，最长 40。不允许空格与下划线，因为 tabId 会进 DOM id 与锚点。
- widget 用 `name` 标识（不是 id），因为 widget 的语义是"这块板上叫这个名字的东西"，重名即冲突。
- `BOARD_MAX_WIDGETS = 48`：一块板最多 48 个 widget。这是渲染预算，不是数据预算——48 个 iframe 已经接近浏览器能承受的上限。
- `BOARD_WIDGET_PROPS_MAX_BYTES = 8 * 1024`：widget 的 props JSON 上限 8 KiB。超过就不是"配置"而是"数据"，该走数据通道。

## Ops

### Seven Operations, One Error

布局变更不是"提交一个新快照"，而是一串 op：

| op | 作用 |
| :--- | :--- |
| `tab_create` / `tab_update` / `tab_delete` | 标签页增删改 |
| `tabs_reorder` | 整组重排 |
| `widget_move` / `widget_resize` / `widget_remove` | 单个 widget 的位、尺寸、移除 |

为什么用 op 而不是整快照替换？因为多人同时拖拽时，整快照会让"我移动 A、你移动 B"变成互相覆盖；op 只描述差异，冲突面小得多。写入接口 `applyOps(target, ops, options?)` 的第三个参数还带着 `assertCurrent?: () => void`——一个在写入瞬间重新确认前置条件的钩子，用来把"读到写"之间的窗口压到最小。

所有校验失败都收进一个错误类，只有三个码：

```ts
type BoardValidationErrorCode = "conflict" | "invalid_operation" | "not_found";
```

`not_found`（tab/widget 不存在）、`invalid_operation`（声明非法、超限）、`conflict`（版本或前置条件冲突）。三分别对应三种客户端行为：刷新、改参数、重试。把它们混成一个 `400`，客户端就只能一律弹"操作失败"。

### Snapshots and revision

读取侧提供三个入口：`getSnapshot`、`getSnapshotWithHtmlViewMetadata`（附带 HTML 的 revision / sha256 / viewGeneration，但不返回 HTML 本体）、`useSnapshot`（在锁内消费）。第三种的签名值得看：

```ts
useSnapshot<T>(target: BoardSessionTarget, consume: (snapshot: BoardSnapshot) => T): Promise<Awaited<T>>;
```

它把"读—判断—写"收进一次加锁访问，避免调用方自己拿快照再写回时踩到别人的修改。`useWidgetDocument` 同理，只是粒度到单个 widget。

## Content And Capability

### Three Content Types

```ts
contentKind: Type.Union([Type.Literal("html"), Type.Literal("mcp-app"), Type.Literal("plugin")])
```

- `html`：模型或工具生成的 HTML 文档，落在沙箱 iframe 里。HTML 本体上限 `WIDGET_HTML_MAX_UTF8_BYTES = 10 * 1024 * 1024`（10 MiB），预览另有一条 2 MiB 的限制。
- `mcp-app`：MCP App 描述符，交互性由 `interactive` 标记。
- `plugin`：插件注册的组件，`pluginKind` 走 `^[a-z][a-z0-9-]{0,31}$`，props 走 `BoardWidgetPluginPropsSchema`（任意记录，但受 8 KiB 上限约束）。

三类共享同一套布局与能力模型，但**隔离强度不同**：HTML 是"完全不可信"，需要 CSP 与 origin 白名单；MCP App 由宿主驱动交互；插件组件是已安装代码，信任来自安装动作本身。

### Declaration and Authorization Are Two Datasets

一个 widget 对外能做什么，由两份数据共同决定：

```ts
export const BoardWidgetDeclaredSchema = closedObject({ netOrigins, tools, queries });
// 与运行时记录：
grantState: "none" | "pending" | "granted" | "rejected";
```

`declared` 是 widget **申请**的，`grantState` 是人**批的**。判断能不能用某能力，必须两者同时成立：

```ts
export function boardWidgetHasGrantedTool(declared, grantState, tool): boolean {
  return grantState === "granted" && (declared?.tools ?? []).includes(tool);
}
```

这行代码把"批过"与"申请过"绑成与关系。只有 `granted` 而没有声明，或只有声明而没有 `granted`，都不成立。`pending` 与 `rejected` 都不是"暂时可以"——它们是明确的不可用。

### Network Origins Must Be Exact

`normalizeBoardNetOrigin` 是全册最严格的一段校验，逐条看：

```ts
if (
  parsed.protocol !== "https:" ||
  parsed.username !== "" || parsed.password !== "" ||
  parsed.pathname !== "/" || parsed.search !== "" || parsed.hash !== "" ||
  !supportedHostname || parsed.hostname.includes("*") || parsed.hostname.endsWith(".")
) {
  return invalidDeclaration(`board widget network origin must be an exact HTTPS origin: ${value}`);
}
```

要求是"精确 HTTPS 源"：只有 scheme + host + 可选端口，**不允许路径、查询、片段、凭据、通配符、结尾点**。这不是洁癖——CSP 的 `connect-src` 匹配是源级的，接受一个带路径的字符串就等于放宽到整个源，接受通配就等于放弃白名单。

数量上限 32（`MAX_DECLARED_ORIGINS`），工具上限 64（`MAX_DECLARED_TOOLS`）。声明后还要过一道交叉校验：这些 origin 必须能被沙箱宿主的 CSP 规范化函数原样接受，且**顺序与内容完全一致**，否则判 `board widget network origin is not supported by the sandbox host`。这一条防的是"白名单里写了、CSP 里丢了"的错位。

### Subset Checks

授权时的比较不是"相等"，而是"请求是授权的子集"：

```ts
export function boardDeclarationIsSubset(requested, granted): boolean {
  const grantedOrigins = new Set(granted?.netOrigins ?? []);
  const grantedTools = new Set(granted?.tools ?? []);
  return (
    (requested?.netOrigins ?? []).every((origin) => grantedOrigins.has(origin)) &&
    (requested?.tools ?? []).every((tool) => grantedTools.has(tool)) &&
    JSON.stringify(requested?.queries ?? []) === JSON.stringify(granted?.queries ?? [])
  );
}
```

前两项用集合包含，第三项 `queries` 用**序列化相等**——因为数据查询是有序、可重复的语义（哪几个字段、按什么顺序），不是集合。这个差别很容易写错：把所有字段都写成包含关系，会出现"参数顺序变了但被当成同一授权"的漏洞。

## Built-in Widgets

### session:report: A Constrained Report DSL

`session:report` 是内置的报告 widget，它的价值不在渲染，而在**把"模型想给你看的东西"限制在一个安全子集里**。约束写在 `BOARD_REPORT_GUIDANCE` 与 zod schema 里，两边必须一致：

- 整包 JSON ≤ 8 KB，最多 24 个 block；
- block 五型：`text`、`metrics`、`table`、`chart`、`links`；
- `text` 正文 ≤ 4,000 字符；`metrics` ≤ 8 项，值 ≤ 80 字符；表格 ≤ 8 列 × 40 行，单元格 ≤ 500 字符；`chart` ≤ 40 个点，`style` 只有 `bar` / `line`；`links` 每块 ≤ 20 条；
- 表格有一道跨字段校验：每行的列数必须等于 `columns` 长度；
- **不含 HTML、脚本、样式、网络读取或可执行动作**，链接只允许 HTTP(S)。

同一份约束既是给模型看的说明（guidance 字符串），也是给解析器看的 schema。这种"提示与校验双写"是刻意冗余：模型照 guidance 写，解析器照 schema 判，任何一边写错都会被另一边抓住。

### website widget and Canvas

`BOARD_WEBSITE_WIDGET_KIND` 之外，还有 `src/canvas` 提供通用 HTML 文档能力：文档路径挂在 `/__openclaw__/canvas/documents`，预览上限 2 MiB，完整 HTML 上限 10 MiB。Canvas 的 `widget-tool`（30 KB）负责生成与校验，`wrap.ts`（21 KB）负责把内容包进沙箱壳。

分工可以一句话概括：**Canvas 造内容，Boards 摆位置并管授权**。所以同一个 HTML 在 Canvas 里能预览，要放进板里还得再走一遍能力声明与授权。

### GitHub Actions Is a Per-Repository Capability

内置能力里最特殊的是 GitHub Actions：它不是"能不能读 GitHub"，而是**能不能读某个仓库的 Actions**。绑定 ID 带仓库后缀：

```ts
export const GITHUB_ACTIONS_BINDING_ID = "github.actions.runs";
export const GITHUB_ACTIONS_GRANT_PREFIX = `${GITHUB_ACTIONS_BINDING_ID}:`;
```

也就是说授权项写的是 `github.actions.runs:owner/repo`。widget 只能查自己被批的那个仓库的 runs，参数里再带别的仓库名也过不了 `normalizeGitHubActionsGrant`。查询写进 URL 时还会对 repository 逐段编码——`owner/repo` 的斜杠必须保留为路径分隔，所以是 `split("/").map(encodeURIComponent).join("/")` 而不是整串编码。

## Host Capabilities

一个板能绑定的"宿主能力"是封闭集合，来自 `board-host-capability-ids.ts`：

| 类别 | ID |
| :--- | :--- |
| 数据绑定 | `sessions.list`、`usage.status`、`usage.cost`、`cron.list`、`cron.status`、`agents.list`、`health` |
| 动作 | `cron.trigger`（触发前缀 `cron.trigger:`，作业 ID ≤ 256） |
| 第三方 | `github.actions.runs` |

集合封闭是关键：板不能"任意调 Gateway 方法"，只能调这九项。`cron.trigger` 是唯一带副作用的动作，所以它在 schema 里是一个单独的 verb 类别而不是数据绑定——动作与读取走不同的授权路径。

## Notices

板的通知通道很小，但三个数各有含义：

```ts
const BOARD_EVENT_MAX_BYTES = 8 * 1024;
const BOARD_NOTICE_MAX_CHARS = 500;
const BOARD_EVENT_DEDUPE_MS = 5_000;
```

事件 ≤ 8 KiB（推送预算）、文本 ≤ 500 字符（能塞进一条提示条）、5 秒内同 key 去重（防抖）。去重表 `recentNotices` 只保留最近一条的摘要与时间，不累积历史——通知是瞬时信号，不需要可回放。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 板是独立的全局看板 | 板挂在会话上（`sessionKey` + 可选 `agentId`），没有全局板 |
| 布局存的是坐标 | 只存整数 `position`，每次写入按 tab 顺序与 tab 内顺序重新归一化成 0..n-1 |
| `xl` 和 `full` 是一回事 | 尺寸相同、语义不同：`full` = 占满整行，`xl` = 最大尺寸可并排 |
| widget 声明了能力就能用 | 声明与 `grantState` 是与关系，`pending` / `rejected` 都不可用 |
| 网络白名单可以写域名通配 | 必须是精确 HTTPS 源：无路径、无查询、无凭据、无通配、无结尾点，≤ 32 条 |
| 授权比较是"相等" | origin 与 tools 用子集包含，`queries` 用序列化相等（有序语义） |
| `session:report` 就是让模型写 HTML | 它只有五种 block，禁 HTML / 脚本 / 样式 / 网络，整包 ≤ 8 KB |
| GitHub 授权是全局开关 | 逐仓库：`github.actions.runs:owner/repo`，查询别的仓库过不了校验 |
| 错误一律当 400 处理 | 三个码 `conflict` / `invalid_operation` / `not_found`，对应刷新 / 改参数 / 重试 |

## 读这一册要记住的三件事
1. **板不是资源，是视图**：它属于会话、只存位置、每次写入都重排。任何"全局板""自由坐标"的想象都会和实现打架。
2. **声明不等于授权**：`declared` 是 widget 的申请，`grantState` 是人的答复，能力可用性永远是两者的与。origin 必须精确到源，这不是可以放宽的细节。
3. **内置 widget 是"受约束的表达"**：`session:report` 与 Canvas 的存在意义，是把"模型想展示什么"限制在可校验的子集里，而不是给它一个 HTML 出口。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Tools.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [OpenClaw documentation](https://docs.openclaw.ai)

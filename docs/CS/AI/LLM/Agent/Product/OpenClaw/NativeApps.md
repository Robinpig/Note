## Introduction

前面二十来册讲的都是 Gateway 侧：会话怎么存、模型怎么路由、工具怎么被策略拦。但 OpenClaw 的用户真正摸到的第一层不是 Gateway，而是**装在自己手机、手表、笔记本上的那个 App**。

这一册要回答的问题很具体：这些原生客户端到底是什么？它们和 Gateway 之间那条线的两端各自持有什么？以及为什么同一个 App 在协议里会以**不同身份**出现。

先给规模，因为规模本身就说明这不是"几个壳"：

| 目录 | 文件 | 主语言 | 定位 |
| :--- | ---: | :--- | :--- |
| `apps/ios` | 1,137 | Swift 672 | 官方 iPhone 应用，App Store 发布 |
| `apps/android` | 963 | Kotlin 705 | 官方 Google Play 应用，含 Wear OS 模块 |
| `apps/macos` | 851 | Swift 794 | macOS 原生应用，同时是完整 node 与服务宿主 |
| `apps/shared/OpenClawKit` | 1,010 | Swift 796 | iOS / macOS 共用的 Swift Package（Sources 702 + Tests 301） |
| `apps/linux` | 174 | Rust 64 | Tauri v2 外壳，覆盖 Linux 与 Windows |
| `apps/swabble` | 38 | Swift 30 | macOS 26 唤醒词守护进程，纯本地 Speech.framework |
| `apps/shared/OpenClawWatchRTC` | 10 | Rust | 手表端 WebRTC 通道 |
| `apps/macos-mlx-tts` | 7 | — | macOS 本地 MLX 语音合成侧车 |

四个"端"（iOS、Android、macOS、Linux/Windows）不是四份各自为政的实现：iOS 与 macOS 共同压在 `OpenClawKit` 上，Android 与 iOS 共享同一套 Gateway 协议客户端语义，Linux 壳干脆不复刻会话逻辑、只加载 Gateway 的 Control UI。理解这一点，才能理解为什么后面所有机制都长得像"同一张协议的不同投影"。

## Mental Model

### One App, Two Protocol Identities

把"客户端"想成一个角色是常见误读。真实结构是：

1. **UI 客户端**——它用 Gateway 的会话 RPC 发消息、拉流式回复、改模型、翻历史。这部分和浏览器里的 Control UI 没有本质差别，只是渲染层换成原生控件。
2. **`role: node` 执行体**——同一个进程还以 node 身份注册到 Gateway，声明自己**能被执行什么命令**，然后被动等待 `node.invoke`。Gateway 侧看到的是一个可调用的设备，不是一个用户。

这两件事的权限模型完全不同。UI 侧受"这条连接有没有写权限"约束（Android README 明确写了 read-only 连接不能改模型与 effort）；node 侧受"这台设备有没有授予该 capability"约束。同一个 App 里，聊天能用不代表 `system.run` 能用。

### What Each of the Three Layers Owns

| 层 | 拥有 | 不拥有 |
| :--- | :--- | :--- |
| App UI | 草稿、滚动位置、本地主题与字号 | 会话历史真相、模型选择真相（native session 由运行时拥有） |
| node 执行体 | 设备能力（屏幕、位置、通知、SMS、宿主统计） | 任何会话内容 |
| Gateway | 会话、模型、策略、审批、节点注册表 | 设备本地的系统权限 |

第三列比第二列重要：**设备本地权限永远不可能被 Gateway 代替**。iOS 的平台限制会让某些 node 命令必须在前台才能执行，Android 的安装器或设备策略可以让 SMS 即便用户同意也不可用，OpenClaw 无权覆盖。这就是为什么协议里权限不是布尔值，而是一个五态枚举（见下文）。

<div style="text-align: center;">

![](./img/openclaw-native-apps.svg)

</div>

<p style="text-align: center;">图 1. 原生客户端的两重身份与配对三径：左边四个壳各自是什么技术栈，中间一条连接从载荷码走到节点注册表，右边是 node 通道上真正跑的四种消息，底部两类只能在产品上说清的红线。</p>

## Client Surfaces

### iOS and macOS: One Shared Swift Package

`apps/shared/OpenClawKit` 是这两端的公共地基：`Package.swift` 一个清单，`Sources/` 下 702 个 Swift 文件，`Tests/` 下 301 个。共享的不只是工具函数，还有连接、凭据、会话渲染的数据形状——所以修一处协议字段，两端一起动。

iOS 侧的形态边界很清楚：iPhone 主应用 + WatchApp + ActivityWidget + ShareExtension 四个 target，各自有独立 `Info.plist`。官方说明里点名了一条容易踩的构建前提——Xcode 27.1 或更新，且要装 iOS 与 watchOS 两套 SDK，还要仓库钉住的 Watch Rust 工具链，因为手表端的 WebRTC 走的是 `OpenClawWatchRTC` 这个 Rust crate。

macOS 侧比 iOS 更重，因为它在"客户端"之外还**替宿主管服务**。`scripts/restart-mac.sh` 是日常开发入口，三个开关的语义值得区分：

```bash
scripts/restart-mac.sh --no-sign            # 最快，ad-hoc 签名，TCC 权限不持久
scripts/restart-mac.sh --sign               # 强制签名，需要证书
scripts/restart-mac.sh --background-only     # 只跑服务，不开窗、不弹首次引导
```

`--background-only` 不是"静音模式"，它同时让 GUI 拥有的引导状态与 Keychain 里的 Gateway profile 保持冷态，这样签名或 ACL 变更不会在无人值守时弹 SecurityAgent 对话框。真正决定"Gateway 归谁管"的是 `--attach-only`，而它和"窗口怎么表现"是彼此独立的两个正交开关——官方 README 专门警告不要把这两者混为一谈。

多实例靠 profile 隔离，规则写得很死：名字 1–64 位，小写字母、数字、下划线或连字符，且必须以字母或数字开头；`default` 是普通实例，`gateway`、`mac`、`node` 三个名字是保留的 LaunchAgent 身份，不能拿来当 profile 名。一个命名 profile 会拿到 `~/.openclaw-<name>` 状态目录、独立 Keychain service、独立重复实例锁，以及 `ai.openclaw.<name>` 服务；如果不指定端口，每个 profile 会在 `20000...59999` 区间里**稳定派生**一个端口（同一个名字每次得到同一个端口，不是随机）。

### Android: The Official Build and the Most Capable node

Kotlin 705 个文件，主应用之外还有 `benchmark` 与 `wear` / `wear-shared` 两个 Gradle 模块。它在功能上被当作"手机 node"的参照实现：聊天、语音、审批、屏幕、设备感知自动化都能做，且**宿主资源统计是主动上报的**——连接后立刻报一次，之后每 60 秒一次；磁盘表要能显示，还需要设备提供可用存储采样、且 Gateway 支持 host stats 明细。

它也是唯一提到 SMS 的端，而这条写得很克制：SMS 只在支持电话能力的第三方构建里可用，设置页能区分"部分读/发权限"，但安装器或设备策略可以导致即便授权也不可用，OpenClaw 不能绕过。

Wear OS 伴生端有一条硬约束：会话、回复、中止、实时 Talk 都经由**已配对的手机**转发，手表上不存 Gateway 凭据。凭据只有一份，在手机上。

### Linux and Windows: Tauri Shells, Deliberately No Second Session Logic

`apps/linux` 只有 174 个文件、64 个 Rust 源，因为它把自己定位成外壳：Bonjour 发现附近 Gateway、本地安装需要时调 CLI、把本地 Gateway 服务管理**委托给** `openclaw gateway`、打开选中 Gateway 的 Control UI、常驻系统托盘。会话渲染复用 Web UI，所以它天然不会和 Gateway 的界面行为漂移。

它的平台事实比较硬：

- 同一份代码在 macOS 上产物叫 **OpenClaw-Tauri**，以便和原生 **OpenClaw** 并存，且要求 macOS 26.2 或更新；
- 已发布的 AMD64 AppImage 在 Ubuntu 22.04 上构建，要求 glibc 2.35+ 且 `libstdc++` 提供 `GLIBCXX_3.4.30`；RHEL 9 / Rocky 9 是 glibc 2.34，**跑不了**，解包也不能绕过这个 ABI 下限；
- Windows 上官方推荐的桌面应用是原生 **Windows Hub**，这个跨平台 Tauri 版本的稳定版下载**已暂停**，只剩源码构建路径。

Quick Chat 是它独有的交互面：最新回复在上、单行输入框在下，`/btw` 与 `/side` 的答案落在这个临时区域而**不进会话历史**。阅读标签页共享一个私有浏览会话，与 dashboard 的原生命令和鉴权脚本隔离；关掉所有阅读标签、切换 Gateway 或退出应用，这个私有会话就结束。

## Pairing

配对解决的是"这台设备凭什么信任那个 Gateway、并拿到一张能反复用的票"。源码里能看到**三条入径**，它们的强度与生命周期完全不同。

### Setup code: Connection Info in One String

`src/pairing/setup-code-payload.ts` 定义了载荷形状与全部校验：

```ts
export type PairingSetupPayload = {
  url: string;
  urls?: string[];
  bootstrapToken: string;
  expiresAtMs?: number;
  tlsFingerprint?: string;
};

const PAIRING_SETUP_MAX_URLS = 8;
```

编码是 `oc-pair://` 前缀加 base64url 编码的 JSON（`encodePairingSetupCode` 就是 `JSON.stringify` 再 `toString("base64url")`）。解码端不接受任何宽松输入：字符串必须匹配 `^[A-Za-z0-9_-]+$`，JSON 必须能解析成 record，`url` 与 `bootstrapToken` 必填，且 `url` 必须**已经是规范化后的形状**——`normalizePairingGatewayUrl(url, "ws") !== url` 直接判非法。这条自校验很关键：它挡住了"发出来的码和收进来的码不是同一种写法"这类中间人改写字。

URL 规范化本身有明确取舍（`normalizePairingGatewayUrl` 与 `parseNormalizedGatewayUrl`）：

- 带凭据（`parsed.username || parsed.password`）一律拒绝；
- 只接受 `ws` / `wss`，别的协议即使能解析也返回 `null`；
- `http://host:8080` 这种"有 scheme 无 authority"的写法会命中 `GATEWAY_SCHEME_WITHOUT_AUTHORITY_RE` 而被拒，避免歧义；
- `pathMode` 两值：`preserve` 保留上下文路径，`origin-only` 只留源。Control UI 挂在反代子路径下时这两者差别是"能不能连上"。

载荷里另外两个字段都是可选的，但都有硬约束：`urls` 是可选的**备用地址列表**，长度 1–8，每个都必须独立通过同样的规范化自校验；`expiresAtMs` 必须是安全整数，且默认**过期即抛** `Pairing setup code has expired.`，只有显式传 `allowExpired` 才放行——这个开关是给"先存下来、稍后再校验"这类场景留的口子，不是给人放宽的。`tlsFingerprint` 走 `normalizeTlsFingerprint`，规范化失败同样判非法，而不是静默丢弃。

### Join code: Short Path Plus Short Code

除了整包载荷，还有一条更短的入径，协议活在路径里。`src/pairing/join-code.ts` 只做两件事：

```ts
export const DEVICE_PAIRING_JOIN_CODE_BYTES = 16;

const DEVICE_PAIRING_JOIN_CODE_RE = /^[A-Za-z0-9_-]{22}$/u;
```

16 字节随机数，base64url 之后正好 22 个字符，所以正则直接钉长度而不是钉范围。路径解析接受 `/j` 与 `/j/<shortcode>` 两种形态，裸 `/j` 表示"码后续再给"。但有一个前置闸门：`parseDevicePairingJoinRequestPath` 会把 `markerIndex` 之前的整段当成 context path，**必须**通过 `isAdvertisedContextPath` 校验，否则返回 `null`。也就是说，伪造一个不存在的前缀路径并不能让 Gateway 进入配对流程。

### Channel Pairing Code: Eight Digits, De-Confused, Expiring

给 IM 渠道用的配对码是另一套机制，落在 `src/pairing/pairing-store-model.ts`：

```ts
const PAIRING_CODE_LENGTH = 8;
const PAIRING_CODE_ALPHABET = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
const PAIRING_CODE_MAX_ATTEMPTS = 500;

export const CHANNEL_PAIRING_PENDING_TTL_MS = 60 * 60 * 1000;
export const CHANNEL_PAIRING_PENDING_MAX = 3;
```

字母表只有 32 个符号，刻意剔掉了 `I`、`O`、`0`、`1`——这是"用户会照着屏幕手打"的场景，混淆字符比熵值损失更贵。待批请求 1 小时过期、最多同时挂 3 条、生成时最多重试 500 次直到撞出唯一码。500 这个数不是安全参数而是**死循环护栏**：码空间被占满时必须显式失败，不能无限转。

还有一个容易忽略的常量：`PAIRING_GATEWAY_LOOPBACK_ERROR`。Gateway 拒绝把 loopback 地址作为配对目标——远端设备拿 `127.0.0.1` 去配对，成功也连不上，早失败比事后排查便宜。

### Approvals Are Four Gateway-Side RPCs

配对请求落在 Gateway 的节点注册表上，客户端只能等。审批面在协议 schema 里就是四个参数极简的方法：`node.pair.list`（空参数）、`node.pair.approve`（`requestId`）、`node.pair.reject`（`requestId`）、`node.pair.remove`（`nodeId`），再加 `node.rename`（`nodeId` + `displayName`）与 `node.describe`（`nodeId`）。没有"自助通过"的路径，也没有批量通过——一条一条批。

## Node Protocol Surface

### invoke Is a One-Way Command With an Idempotency Key

Gateway 调用设备，走的是 `node.invoke`：

```ts
export const NodeInvokeParamsSchema = closedObject({
  nodeId: NonEmptyString,
  command: NonEmptyString,
  params: Type.Optional(Type.Unknown()),
  timeoutMs: Type.Optional(Type.Integer({ minimum: 0 })),
  idempotencyKey: NonEmptyString,
  sessionKey: Type.Optional(NonEmptyString),
  ...
});
```

两处值得停一下。第一，`idempotencyKey` 是**必填**，不是可选——网络抖动后重发同一条 `system.run` 不能执行两次，这个键就是那段去重窗口的钥匙。第二，`sessionKey` 与 `turnSourceChannel` / `turnSourceTo` / `turnSourceAccountId` / `turnSourceThreadId` 是可选的**溯源字段**：设备执行一条命令时，Gateway 知道它来自哪个会话的哪一轮、哪个渠道的哪条线程。副作用要能追回到源头，这是审计的前提。

回执形状同样收敛：

```ts
export const NodeInvokeResultParamsSchema = closedObject({
  id: NonEmptyString,
  nodeId: NonEmptyString,
  ok: Type.Boolean(),
  payload: Type.Optional(Type.Unknown()),
  payloadJSON: Type.Optional(Type.String()),
  error: Type.Optional(
    closedObject({
      code: Type.Optional(NonEmptyString),
      message: Type.Optional(NonEmptyString),
      details: Type.Optional(NodePermissionDetailsSchema),
    }),
  ),
});
```

注意 `error.details` 的类型不是自由字段，而是 `NodePermissionDetailsSchema`——`{capabilities: string[], state: enum}`。**权限失败是一等公民**，有固定的结构化表达，不是塞一句"permission denied"了事。

### Long Tasks Use progress Chunks of 16 KiB

一条命令可能跑几十秒（截屏、跑脚本、拉目录），所以有进度通道：

```ts
export const NodeInvokeProgressParamsSchema = closedObject({
  invokeId: NonEmptyString,
  nodeId: NonEmptyString,
  seq: Type.Integer({ minimum: 0 }),
  chunk: Type.String({ maxLength: 16 * 1024 }),
});
```

`seq` 单调递增，`chunk` 上限 16 KiB。反方向的输入走 `NodeInvokeInputEventSchema`，同样 16 KiB 上限，另有 `NodeInvokeCancelEventSchema` 让 Gateway 能中途叫停。三个方向（结果 / 进度 / 输入）都限长，是为了让 node 通道的背压可预测——一条卡住的 WebSocket 不该把整个 Gateway 的内存拽下去。

### pending work: Where Commands Go When the Device Is Offline

设备断连时 `node.invoke` 没有落点，于是有了一条待办队列：

```ts
export const NodePendingWorkTypeSchema = Type.String({
  enum: ["status.request", "location.request"],
});

export const NodePendingEnqueueParamsSchema = closedObject({
  nodeId: NonEmptyString,
  type: NodePendingWorkTypeSchema,
  priority: Type.Optional(NodePendingWorkPrioritySchema),
  expiresInMs: Type.Optional(Type.Integer({ minimum: 1_000, maximum: 86_400_000 })),
  wake: Type.Optional(Type.Boolean()),
});
```

类型只有两种——问状态、要位置。这不是"通用离线命令队列"，而是刻意只留了两类**幂等且低风险**的请求：错过一次，再问一次就是了。`expiresInMs` 夹在 1 秒到 24 小时之间；`priority` 两值（`normal` / `high`）；`wake` 决定入队后是否尝试唤醒设备推送。

取走时 `node.pending.drain` 一次最多 10 条（`maxItems` 1–10），返回 `revision` 与 `hasMore`，消费完再 `node.pending.ack`。`revision` 是乐观并发控制的版本号：两次 drain 之间队列被别人改过，客户端据它判断自己的视图是否已经过期。

### presence: Six Reasons to Say "I'm Alive"

在线状态不是心跳布尔值，而是一个带**原因**的事件：

```ts
export const NODE_PRESENCE_ALIVE_REASONS = {
  BACKGROUND: "background",
  SILENT_PUSH: "silent_push",
  BACKGROUND_APP_REFRESH: "bg_app_refresh",
  SIGNIFICANT_LOCATION: "significant_location",
  MANUAL: "manual",
  CONNECT: "connect",
} as const;
```

六种理由对应六条完全不同的系统路径：后台保活、静默推送唤醒、后台刷新、显著位置变化、用户手动打开、初次连接。为什么必须区分？因为它们的**可信度不同**。`significant_location` 说明设备真的动了，`connect` 只说明刚连上，`manual` 说明用户在操作。Gateway 侧判断"这台手机现在能不能立刻干活"，靠的是这个原因而不是"上次心跳在几秒前"。

活动度是另一条独立信号，且有一个诡异但必要的设计：

```ts
export const NodePresenceActivityPayloadSchema = Type.Union([
  closedObject({
    idleSeconds: Type.Integer({ minimum: 0, maximum: 2_592_000 }),
    source: Type.Optional(stringLiteralUnion(["app", "system"])),
    saturated: Type.Optional(Type.Boolean()),
  }),
  closedObject({ action: Type.Literal("clear") }),
]);
```

`idleSeconds` 上限 2,592,000 秒正好 30 天。`saturated: true` 表示"这个数已经封顶、真实空闲时间更长"——不设饱和位的话，一台放了一个月的设备会和放了 29 天的设备看起来一样，而 `0` 又和"刚唤醒"混淆。`source` 区分是 App 自己判断的还是系统给的（iOS 与 Android 的 idle 语义不同）。`{"action": "clear"}` 则是撤回：状态未知时不能假装它空闲。

### host stats: What It Reports, and One Invariant

设备资源上报的字段不是随便挑的：

```ts
export const NodeHostStatsPayloadSchema = Type.Refine(
  closedObject({
    cpuCount: Type.Integer({ minimum: 1, maximum: 4_096 }),
    loadAverage: Type.Optional(
      Type.Tuple([NodeLoadAverageSchema, NodeLoadAverageSchema, NodeLoadAverageSchema]),
    ),
    memoryTotalBytes: Type.Integer({ minimum: 0 }),
    memoryFreeBytes: Type.Integer({ minimum: 0 }),
    diskTotalBytes: Type.Optional(Type.Integer({ minimum: 0 })),
    diskAvailableBytes: Type.Optional(Type.Integer({ minimum: 0 })),
    cpuModel: Type.Optional(Type.String({ minLength: 1, maxLength: 256 })),
    uptimeMs: Type.Optional(Type.Integer({ minimum: 0 })),
    networkRxBytes: Type.Optional(Type.Integer({ minimum: 0 })),
    networkTxBytes: Type.Optional(Type.Integer({ minimum: 0 })),
  }),
  hasValidNodeHostResources,
  () => "free resources must not exceed totals and disk values must be paired",
);
```

`Type.Refine` 那一段是全册最值得记的一条：**free 不得超过 total，磁盘两个值必须成对出现**。这不是数据校验洁癖，而是防止下游把"未知"画成"0 可用"。采集侧也照着这条约束写（`sampleNodeHostStats`）：内存空闲值被 `clampFinite(readHostFreeMemoryBytes(), memoryTotalBytes)` 夹到总量以内，磁盘读不到就给 `undefined` 而不是 0，`loadAverage` 在三个值全为 0 时干脆不报（说明这个平台不提供该指标）。

### Nodes Can Host Plugin Tools and Skills Too

node 不只是被动执行 shell，它能向 Gateway 声明一组**自己的**插件工具与技能：

```ts
const NodeSkillDescriptorSchema = closedObject({
  name: NodeSkillNameSchema,
  description: Type.String({ minLength: 1, maxLength: 1024 }),
  content: Type.String({ minLength: 1, maxLength: 64 * 1024 }),
});
```

名字走小写 kebab 且禁止连续 `--`，`description` ≤ 1,024 字节、`content` ≤ 64 KiB，一次最多 64 条。插件工具描述的名字上限更松一点（`^[A-Za-z][A-Za-z0-9_-]{0,63}$`），但可以携带 `mcp: {server, tool}` 指向远端 MCP。发布走 `node.pluginTools.update` 与 `node.skills.update` 两个方法，失败按 250 ms 起、上限 5 s 的退避重试——因为这是"可选发布"，主连接不该为它阻塞。

### session companion: Another One-Shot Channel

还有一条和 node 无关、但同样属于"端上能力"的契约：

```ts
export const SESSION_COMPANION_MAX_EXCHANGE_BYTES = 48 * 1024;
export const SESSION_COMPANION_SELECTION_CONTEXT_MAX_CHARS = 16_000;

export const SESSION_COMPANION_SLOW_MS = 60_000;
export const SESSION_COMPANION_MAX_MS = 5 * 60_000;
```

一次交互整包 ≤ 48 KiB，选中的上下文 ≤ 16,000 字符；超过 60 秒算慢、5 分钟硬截止。这套数字的形状说明它是**给"选中一段文字、问一句"设计的**，不是长对话通道。

## Permissions Are Five States

协议里权限的取值不是一个布尔：

```ts
export const NODE_PERMISSION_STATES = [
  "not-determined",
  "denied",
  "restart-required",
  "stale-grant",
  "disabled-in-openclaw",
] as const;
```

五个状态各自的处置完全不同，把它们合成一个 `granted: false` 会让用户永远不知道该干什么：

| 状态 | 含义 | 用户该做什么 |
| :--- | :--- | :--- |
| `not-determined` | 从未询问过 | 触发系统授权弹窗 |
| `denied` | 用户或系统已拒 | 去系统设置里手动恢复，App 不能再弹 |
| `restart-required` | 授权已变但进程未重启 | 重启 App 或进程 |
| `stale-grant` | 曾有授权，现已失效（升级、签名变更、策略回收） | 重新授权 |
| `disabled-in-openclaw` | 系统层面有权限，但 OpenClaw 自身关掉了该能力 | 改 OpenClaw 配置，别去系统设置翻 |

最后一行是最容易误诊的：`disabled-in-openclaw` 时系统设置里明明显示"已允许"，用户在系统里怎么找都找不到问题。这条状态存在的唯一理由，就是把"不是系统的问题"明确告诉调用方。

回执里携带的是 `capabilities` 数组加 `state`，也就是一次失败可能同时报告"我需要相机和麦克风，其中相机是 `denied`"。

## Platform Red Lines

这一节收集的都是"代码里改不掉、只能在产品上说清楚"的限制。

- **iOS 前台限制**：部分 node 命令要求前台访问，因为 iOS 不允许后台进程任意采集。这不是 OpenClaw 的选择。
- **Android SMS**：只在第三方构建、且设备支持电话能力时可用；安装器或设备策略可以压过用户授权。
- **静音不等于停止采集**：Talk 里的静音按钮不结束通话、不取消已提交的工作、也不停止回复音频。实时链路上它**发送静音帧**、保持录音会话打开（所以系统麦克风指示灯可能仍然亮着）；原生 Talk 则先让已识别的话说完再暂停识别，若识别出错或 2 秒内没结束，就提交最新的部分转写。两端行为一致，措辞也一致。
- **手表不存凭据**：Wear OS 端所有操作经手机转发，手表侧没有 Gateway 凭据。
- **只读连接不能改模型**：effort 与模型选择需要 Gateway 写权限，read-only 连接下这两个控件不可用；native session 的模型由运行时拥有，端上只显示归属、不提供修改。
- **反代后面只认 Basic**：Android 的 HTTPS 反代登录走 HTTP Basic，凭据与原生命令、Gateway token 完全分离；这种登录**不建立 Gateway 用户身份**，也不隔离用户。需要互不信任的多用户，只有一条路——各自独立的 Gateway。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 原生 App 是 Gateway 的瘦客户端 | 同一进程同时是 UI 客户端与 `role: node` 执行体，两套权限模型 |
| 配对码就是一个 token | 三条入径：`oc-pair://` 载荷码（含备用 URL / 过期 / TLS 指纹）、22 字符 join code（走 URL 路径）、8 位渠道码（1 h TTL、最多 3 条） |
| 配对是一次性动作 | 审批是 Gateway 侧 `node.pair.approve` 等 RPC，逐条批；设备侧只能等 |
| 离线命令会排队重试 | 只有 `status.request` / `location.request` 两类可入队，1 s–24 h 过期，一次最多取 10 条 |
| 权限是 granted / denied | 五态枚举，其中 `disabled-in-openclaw` 与系统设置的状态**故意不一致** |
| host stats 缺失就当 0 处理 | 协议强制 free ≤ total、磁盘成对；采集侧读不到就报 `undefined`，不报 0 |
| Linux 壳会自己实现一份聊天 | Tauri 壳只做发现、托盘、委托与 Control UI 加载，会话逻辑复用 Web UI |
| macOS 上 Tauri 版可以替代原生 App | 它叫 OpenClaw-Tauri 就是为了并存；原生 App 还额外承担 Mac node 服务与 LaunchAgent 身份 |

## 读这一册要记住的三件事
1. **先分清身份再谈权限**：这条连接是 UI 客户端还是 node？前者看写权限，后者看 capability 与五态授权。
2. **配对是有形状的**：载荷码有自校验与过期，join code 有路径闸门，渠道码有 TTL 与条数上限——任何一环被放宽都会变成攻击面。
3. **设备侧永远有 Gateway 管不到的东西**：系统权限、平台前台限制、安装器策略。协议把这些表达成结构化错误，而不是让上层猜。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md)
- [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Voice](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Voice.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [OpenClaw iOS app notes](https://github.com/openclaw/openclaw/blob/v2026.12.20/apps/ios/README.md)
- [OpenClaw Android app notes](https://github.com/openclaw/openclaw/blob/v2026.12.20/apps/android/README.md)
- [OpenClaw macOS app notes](https://github.com/openclaw/openclaw/blob/v2026.12.20/apps/macos/README.md)
- [OpenClaw Linux/Windows Tauri shell](https://github.com/openclaw/openclaw/blob/v2026.12.20/apps/linux/README.md)

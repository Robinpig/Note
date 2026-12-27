## Introduction

前面各册默认"用户是单数"：一个人、一台机器、一份配置。Multiplayer 要回答的是另一个问题——**当一整个团队共用一个 Gateway 时，什么变了，什么没变**。

先给结论，因为它决定了后面所有设计的形状：

**多人不是另一个版本，是配置。** `docs/start/multiplayer.md` 开头就把这件事钉住：personal claw 与 multiplayer claw 是同一个产品，差别只在"一个 Gateway 被一个团队共用、以及每个人能做什么被角色界定"。源码侧没有任何 `multiplayer` 特性开关——`src/` 里搜不到一个叫 multiplayer 的模块，能搜到的全是 `gateway/roles`、`operator-scopes`、`session-participation`、`presence` 这些**通用权限构件**。

这也意味着：多人模式能提供什么、不能提供什么，取决于这些构件本身的表达能力。它提供**协作护栏**，不提供**对抗性隔离**。这一点必须从一开始说清楚，否则后面每一条都会读错。

## Mental Model

### One Gateway Equals One Trust Domain

官方口径是最不留余地的一句：

> A gateway is one trust domain. Everyone who can message a tool-enabled agent shares that agent's delegated tool authority, and everyone with operator access shares one control plane.

拆开看是两句话：

1. **能对 Agent 说话的人，共享这个 Agent 的工具授权。** 不是"各人一套工具权限"——工具策略是 Agent 级的，多人只是同一个 Agent 的多个输入源。
2. **能进操作面的人，共享同一个控制平面。** 会话所有权、在线状态、角色，都是这个平面**内部**的护栏。

所以真正的隔离只有一条路：**一个租户一个 Gateway**，最好还是不同操作系统用户或不同主机。这不是"推荐做法"，是模型边界——你没办法用角色把同一个进程里的两拨互不信任的人隔开。

### Three Layers of Reduction, Not of Grant

一个人从"能连上"到"能改这个会话"，要连续穿过三道闸，每一道都**只减不加**：

| 层 | 机制 | 决定什么 |
| :--- | :--- | :--- |
| 身份 | `identityScopes` / 已验证登录 | 这个人是谁、能拿到哪些 scope 上限 |
| 角色 | `gateway.roles.definitions` | 会话可见范围、可用 Agent、scope 上限、沙箱是否强制 |
| 会话参与 | 邀请与参与上限 | 这一个会话里，他能读、能建议还是能发 |

关键在"上限"二字上。角色**不授予**权限，它只是把这个人本来可能拿到的权限**切掉一部分**。官方文档有一句专门的提醒：a role sets a ceiling and does not grant scopes by itself——配了 `operator.admin` 的角色，如果这个人没有对应的 `identityScopes` 授权，依然拿不到管理员能力。反之亦然：给了 `identityScopes` 但角色上限低，实际生效的是低的那一边。

这就是为什么配置里必须同时出现两块：`gateway.auth.identityScopes`（谁能拿到什么）与 `gateway.roles.definitions`（角色允许到哪）。少一块，行为就会和直觉相反。

<div style="text-align: center;">

![](./img/openclaw-multiplayer.svg)

</div>

<p style="text-align: center;">图 1. 多人的三层削减与四值权限：从身份与 scope 上限，到角色定义里的会话范围与沙箱要求，再到单会话的邀请上限，每一层只能把最终权限压得更低；底部是权限模式取交集的规则。</p>

## Identity And Ingress

多人部署的第一步不是配角色，而是**让 Gateway 知道"这个人是谁"**。共享 token 或密码能把人放进来，但所有人都会落进同一个 owner profile——而 owner profile **不能被赋予角色**。这就是官方那句"shared-secret connections use the same owner profile"的实际代价：省了配置，也省掉了所有归因。

### The Trusted proxy Mode

身份来自可信反代转发的请求头，配置形状是：

```json5
{
  gateway: {
    bind: "loopback",
    trustedProxies: ["127.0.0.1", "::1"],
    auth: {
      mode: "trusted-proxy",
      identityScopes: { "admin@example.com": ["operator.admin"] },
      trustedProxy: {
        userHeader: "cf-access-authenticated-user-email",
        requiredHeaders: ["cf-access-jwt-assertion"],
        allowLoopback: true,
      },
    },
  },
}
```

两个字段的语义容易看错：

- `requiredHeaders` **只检查请求头在不在，不校验它的值**。JWT 的签名验证发生在 Cloudflare Access 那一侧，不在这里。所以外部认证边界 = Access + 私有源站，Gateway 只负责"信任反代已经验过了"。
- `allowLoopback` 意味着**把本机所有进程都当成和反代同等可信**。任何能直连 Gateway 端口的本地程序都可以自己伪造 `X-Forwarded-User` 与 `X-Forwarded-For`，冒充任意允许的账号（包括管理员）。本地密码并不保护这条路径。

官方给测试场景的约束很具体：只绑 loopback、`trustedProxies` 只列反代自己的地址、`allowUsers` 只列测试账号、用一个没有真实会话与凭据的独立状态目录、不要在共享主机上跑、用完就停。真实团队场景则是"另起地址 + 关掉 `allowLoopback`"。

另一条常被忽略的边界：**浏览器 cookie 不认证 CLI、TUI、node 连接**。远程 CLI 需要 `gateway.remote.edgeAuth` 和自己的登录；node 与 cloud worker 需要在每一条 join / WebSocket / transfer 请求上单独认证。`openclaw connect` 收到 302，说明请求到了 Access、而不是配对成功了——这两件事经常被混为一谈。

### deviceAutoApprove Is Convenience, Not Delegation

生产示例里常见这样一段：自动批准 UI 设备，但只给非管理员 scope。

```json5
deviceAutoApprove: {
  enabled: true,
  scopes: ["operator.read", "operator.write", "operator.approvals", "operator.questions"],
}
```

它把"每个新设备都要手动 `openclaw devices approve`"的成本省掉，代价是设备准入不再是人工闸门。文档的措辞很直白：不要把 `operator.admin` 加进自动批准列表，管理员要走选定的已验证身份。少一个 scope，这里就从"方便"变成"提权漏洞"。

## Roles

### Every Field of a Role Definition

角色 schema 是 `strictObject`，写错字段直接报错。它接受的字段不多，但每一个都在收窄某条轴：

```ts
export const GatewayOperatorRoleDefinitionSchema = z.strictObject({
  sessions: z.strictObject({
    others: z.enum(["none", "invited", "view", "suggest", "write"]),
    maxInvitedAccess: z.enum(["read", "suggest", "send"]).optional(),
    invitedPermission: z.enum(["read-only", "guarded", "workspace", "full"]).optional(),
    invitedTools: z.array(z.string().trim().min(1)).optional(),
    invitedAlsoAllow: z.array(z.string().trim().min(1)).optional(),
  }).refine(...),
  sandbox: z.enum(["inherit", "required"]).optional(),
  agents: z.union([z.literal("*"), z.array(...)]),
  projects: ...,
  workerProfiles: ...,
  modelPolicy: z.strictObject({ sourceAgent, allow, deny }).optional(),
  accessPrograms: z.strictObject({ cyber: z.array(z.enum(["daybreak_blue", "daybreak_red"])) }).optional(),
  scopes: z.array(OperatorScopeSchema),
  accessPolicyPlugin: z.string().trim().min(1).max(128).optional(),
});
```

`sessions.others` 五值是会话可见性的主轴：`none` 完全看不到别人的会话，`invited` 只能看被邀请的，`view` 能读全部共享会话，`suggest` 能在别人的会话里建议，`write` 能直接改。剩下四个 `invited*` 字段都是**给 `invited` 这一档加细节**的，见下一节。

`sandbox: "required"` 是这一层最硬的一个开关：它要求该角色**自己新建的会话**必须在沙箱里。官方特别点明它不是给 shell 命令做 OS 隔离的兜底——它约束的是 exec 与文件工具，不是整个 Gateway 主机；Code Mode、CLI 后端、配对节点命令、worker 凭据、共享 transcript、共享 GitHub 发布都在沙箱之外。

### Thirteen Scopes

角色能带的 scope 是一个封闭枚举，全部来自 `src/gateway/operator-scopes.ts`：

| Scope | 覆盖 |
| :--- | :--- |
| `operator.admin` | 管理面（唯一能改配置/角色/成员/重启的那一档） |
| `operator.read` / `operator.write` | Gateway 级读写：渠道发送、node 与 computer 控制、日志、用户目录等 |
| `operator.sessions.read` / `operator.sessions.write` | **只在会话面**：读写会话，`write` 同时含读 |
| `operator.session-share.read` / `.steer` | 跨 Gateway 共享会话的读与引导 |
| `operator.cron` | 定时任务 |
| `operator.approvals` | 审批答复 |
| `operator.questions` | 反问答复 |
| `operator.pairing` | 设备/渠道配对 |
| `operator.talk` / `operator.talk.secrets` | 语音会话 / 语音密钥 |

这张表最实用的一条是 `operator.read` / `operator.write` 与 `operator.sessions.*` 的分野。文档专门警告：给访客 `operator.read` 等于把渠道发送、node 控制、日志、用户目录一起给了——他只需要 `operator.sessions.write`。用 Gateway 级 scope 去满足会话级需求，是这套模型里最常见的越权。

### Four Built-In Presets

开启 OpenClaw ID 后会自动补上可编辑的四份定义（`src/gateway/openclaw-id/member-role-presets.ts`）：

```ts
const MEMBER_ROLE_PRESETS = {
  admin: { sessions: { others: "write" }, agents: "*", scopes: [ADMIN_SCOPE] },
  operator: {
    sessions: { others: "write" },
    agents: "*",
    scopes: [READ_SCOPE, WRITE_SCOPE, APPROVALS_SCOPE, QUESTIONS_SCOPE, TALK_SCOPE],
  },
  guest: {
    sessions: { others: "invited", maxInvitedAccess: "send" },
    agents: "*",
    scopes: [SESSION_READ_SCOPE, SESSION_WRITE_SCOPE],
    sandbox: "required",
  },
  viewer: { sessions: { others: "view" }, agents: "*", scopes: [SESSION_READ_SCOPE] },
};
```

注意 `guest` 这一档同时做了三件事：可见性收到 `invited`、scope 收到会话级两个、沙箱强制。这三者不是"建议一起配"，而是**同一个意图的三条实现**——少任何一条，访客都不再是访客。也注意这里**不设默认角色**：只补定义，`gateway.roles.default` 仍需显式配。

### Role Changes Drop the Connection

这一条容易被当成实现细节，其实是语义：改角色会立刻断开这个人的连接，并停掉他的活跃运行、排队输入与子运行。已经**被受理**的单次请求可以跑完，新的启动一律用当前权限。原因很直接——权限变了，旧连接手里那张"我能做什么"的票据就过期了。

## Invitation

### Four Refines Turn Invites Into a Matrix

`invited*` 四个字段不是自由组合，schema 里连着四道 `refine`，每道都对应一个真实的误配：

```ts
.refine((s) => s.invitedPermission === undefined || s.others === "invited" || s.maxInvitedAccess !== undefined,
  { message: 'invitedPermission requires sessions.others "invited" or sessions.maxInvitedAccess' })
.refine((s) => s.maxInvitedAccess === undefined || ["invited", "view", "suggest"].includes(s.others),
  { message: 'maxInvitedAccess requires sessions.others to be "invited", "view", or "suggest"' })
.refine((s) => s.invitedTools === undefined || s.maxInvitedAccess !== undefined,
  { message: "invitedTools requires sessions.maxInvitedAccess" })
.refine((s) => s.invitedTools === undefined || s.invitedAlsoAllow === undefined,
  { message: "sessions policy cannot set both invitedTools and invitedAlsoAllow in the same scope (...)" })
```

读完这四条的收益是能直接推出两种正交用法：

- **白名单式**（`invitedTools`）：从零开始列允许的工具，`[]` 表示一个都不给。配了它就是**替换**默认列表。
- **叠加式**（`invitedAlsoAllow`）：保留默认列表，只额外加几项。两者同时设是配置错误，因为"替换"和"叠加"没有可合并的语义。

还有一条设置上的陷阱：`maxInvitedAccess: "view"` 的写法**不是**"降低可见范围"。它的意思是"角色范围内看到全部会话，但只在被邀请的会话里有上限地参与"。文档给了对照：`{"sessions": {"others": "view", "maxInvitedAccess": "send", "invitedPermission": "read-only"}}` 的角色，在没被邀请的会话里仍然是 `view`。

### Effective Permissions Are Cap Intersect Request

真正跑起来的权限不是任何单一配置，而是两次取交：

```ts
export function intersectSessionPermissionModes(retained, current) {
  if (retained === "read-only" || current === "read-only") return "read-only";
  if (retained === "full") return current;
  if (current === "full") return retained;
  return retained === "guarded" || current === "guarded" ? "guarded" : "workspace";
}
```

四值 `read-only < guarded < workspace < full` 的偏序在这段里写得很清楚：`read-only` 一票否决；`full` 是恒等元（"没意见"）；`guarded` 与 `workspace` 相遇取更严格的 `guarded`。所以"角色的 invitedPermission 是 full、会话模式是 guarded"的实际结果是 guarded——不会因为角色写得宽松就真的放开。

官方对四种模式的定义把边界划在文件与审批上：`read-only` 只读；`guarded` / `workspace` 使用配置里的命令审批器；`full` 仍然把文件工具限制在会话根目录内。三档都不是操作系统的沙箱，恶意代码要靠沙箱隔离而不是靠权限模式。

### Approvals Go Only to the Session Owner

一条被反复强调的规则：任何人工审批只送到**会话创建者或管理员**，绝不发给参与者。理由是权限方向——参与者只能提输入，不能承接"批准这个危险命令"的责任。同一条逻辑推下去，`sessions_spawn` 派生的子会话执行审批也必须由原始创建者答复，而不是参与者或一个无关的管理员。

## Participation Ceiling In Code

### The Cap Is a Structure Recomputing Constantly, Not a Number

参与上限在源码里是一个显式类型：

```ts
export type ParticipationCeiling = {
  readonly permission?: SessionPermissionMode;
  readonly toolPolicy?: ...;
  ...
};

const NOT_GRANTABLE_PARTICIPATION_TOOLS: ReadonlySet<string> = new Set(["openclaw"]);
```

`NOT_GRANTABLE_PARTICIPATION_TOOLS` 说明即便调用方写了 `"*"`，`openclaw` 这个工具也永远不给参与者——它是能改 Gateway 配置、角色、成员、重启的那把钥匙。同一档里还明确拒绝：插件安装/卸载/启停/重载（会改配置、会批准新能力）、Gateway 配置与角色变更。

### Only the Gateway-Local Runtime Can Execute

两条错误常量把边界摊开：

```ts
export const PARTICIPATION_RUNTIME_ERROR =
  "Participating inputs require the OpenClaw runtime. Select an OpenClaw model and send again.";

const PARTICIPATION_WORKER_ERROR = ...;
```

含义是：参与上限**只能由 Gateway 本地的 OpenClaw 执行路径强制**。原生/CLI 运行时、远程 worker 都无法执行这个天花板——它们不在能读策略的那个进程里。所以"邀请一个只能读的人进来"这件事，前提是那个会话跑在能被策略约束的运行时上。

### Old Input Is Not Retroactively Authorized

最后一条设计细节最能体现这套模型的严谨：

> Each accepted input captures its resolved tool list. Queued and recovered work must satisfy both the retained and current policies as independent restrictions, so widening the role does not widen an old input.

每条被受理的输入会**快照**当时的工具清单。排队中或恢复执行的输入必须同时满足"当时快照"和"当前策略"两套限制，取交集而不是取最新。于是给某人升权时，他昨天排队的那条输入不会突然获得新工具；反过来，降权则会立刻约束住它——因为两者是"且"的关系，不是"或"。

## Presence

在线状态在多人场景下不是一个装饰性功能：它决定"我现在插话会不会踩到别人正在做的事"。

### Three Query Kinds, Two Device Kinds

```ts
export const PresenceQueryParamsSchema = closedObject({
  action: Type.Optional(Type.Enum(["list", "person", "device"])),
  person: Type.Optional(Type.String({ minLength: 1, maxLength: 320 })),
  deviceId: Type.Optional(Type.String({ minLength: 1 })),
  include: Type.Optional(Type.Array(Type.Union([
    Type.Literal("devices"), Type.Literal("network"), Type.Literal("location"),
  ]), { maxItems: 3, uniqueItems: true })),
  limit: Type.Optional(Type.Integer({ minimum: 1, maximum: 100 })),
});
```

`action` 三值分别对应"列人（默认）""看某个人""看某台设备"。`person` 接受 `me`、返回过的 profile ID、或**完全无歧义**的显示名——第三个选项注定会撞名，所以结果里带 `ambiguous` 状态而不是猜一个。

`include` 的三项是渐进式披露：`network` 给 IP，`location` 只给**基于 IP 的粗略位置**，明确写了 "without requesting GPS"。默认 `limit` 50、上限 100，超了会标 `truncated: true` 而不是静默截断。

设备区分 `kind: "node" | "client"`——这是本册最该记住的一处呼应：手机既可能是 node，也可能是纯客户端，presence 把这两件事分开表达。同一台设备还能挂多条 `connections`（每条带 clientId / platform / deviceFamily / timeZone），因为一个人可能同时开着浏览器和一个原生 App。

### Activity Accepts Only Three Sources

```ts
const PresenceActivitySchema = closedObject({
  at: Type.Integer({ minimum: 0 }),
  source: Type.Union([
    Type.Literal("openclaw-interaction"),
    Type.Literal("app-input"),
    Type.Literal("system-input"),
  ]),
  deviceId: NonEmptyString,
});
```

`openclaw-interaction`（在跟 OpenClaw 交互）、`app-input`（在 App 里操作）、`system-input`（系统级输入）三者的区别是**相关性递减**：只有第一种能说明"这个人在用它"。另外两个只能说明"这台设备有人动"。把三者混成一档，就会得出"全组都在线"的假象。

### The delta Protocol: reset and version

presence 的推送不是一个"当前状态"对象，而是一个带版本的对账协议：

```ts
export type PresenceReset = { reset: true; version: number; presence: PresenceEntry[]; keys: string[] };

export type PresenceDelta = {
  base: number;
  version: number;
  upsert: Array<{ key: string; presence: PresenceEntry } | { key: string; set: Partial<PresenceEntry>; unset: string[] }>;
  remove: string[];
  order: string[];
};
```

形状本身说明了两件事。`reset` 是**全量重建**，客户端收到它必须丢掉自己的一切；`delta` 带 `base`，客户端只有在自己版本等于 `base` 时才能应用，否则说明中间漏了帧、要等下一个 reset。`upsert` 有两种形态（整条替换 / 局部 set-unset 且显式列 `unset` 键），是因为"字段被删掉"和"字段没变"在增量里必须可区分——少了 `unset`，删除永远不会被传播。`order` 单独给出，说明顺序本身是状态（谁在最前），不靠 upsert 顺序推断。

会话级的查看者状态另有一笔预算：`SESSION_VIEWER_PRESENCE_MAX_KEYS = 32`——一个会话最多跟踪 32 个查看者键，超出的不追踪。这类常量通常对应"高频写 + 小状态"的通道，不设上限就会变成内存放大器。

## Attribution

### Three Layers of Attribution: Creator, Owner, Participant

multi-user 模式给每个会话三层归因，三者故意不合并：

| 层 | 可变性 | 回答的问题 |
| :--- | :--- | :--- |
| creator | 不可变 | 谁开的这个会话（审批与责任落点） |
| owner | 可指派 | 谁负责推进（像 GitHub issue 的 assignee） |
| participants | 追加 | 实际发过输入的人（历史） |

参与者在协议里是一个带**五类身份**的联合类型：

```ts
export const SessionParticipantIdentitySchema = Type.Union([
  closedObject({ type: Type.Literal("profile"), id: NonEmptyString }),
  closedObject({ type: Type.Literal("agent"), id: NonEmptyString }),
  closedObject({ type: Type.Literal("remote"), pluginId, domain, idKind, id }),
  closedObject({ type: Type.Literal("observation"), pluginId, accountId, senderKind, id }),
  closedObject({ type: Type.Literal("legacy"), actorType, source, id }),
]);
```

`profile` 是 Gateway 内的人，`agent` 是 Agent 自身（Agent 也会成为参与者），`remote` 是别的 Gateway 经插件带来的身份，`observation` 是从渠道消息里观察到的发送者（带 `senderKind: human | bot | unknown`），`legacy` 是旧数据的兜底。**同一个会话的参与者列表可以混着这五类**，因为它们回答的是"谁碰过这个会话"，不是一个"用户表"。

上限两条：内联参与者 `SESSION_PARTICIPANT_LIMIT = 4`，展开视图 `SESSION_EXPANDED_PARTICIPANT_LIMIT = 32`。这解释了一个常见现象——会话详情里只看到 4 个头像，但展开能看到 32 条。它不是"只支持 4 人"，而是**默认视图只列 4 个**。

### The Output of Attribution: Co-authored-by

多人协作最实在的一处落地在提交上：开 **Git co-author credit** 后，共享会话产生的提交会带上参与者的 `Co-authored-by` trailer，生成的 PR 也回链到会话，让评审能读到"这个 diff 是怎么被讨论出来的"。这需要一个前提——参与者是**已验证**的 GitHub 身份，而不是显示名。"匹配的显示名不足为凭"这条在文档里出现不止一次。

## Session Share Across Gateways

跨 Gateway 只读共享是多人模式的延伸：让团队服务器上能看到另一台（比如发布机）的对话，但不能在那边动手。

它的实现薄得惊人——源端只暴露两个命令：

```bash
openclaw connect <join-url> --service \
  --commands openclaw.sessions.list.v1,openclaw.sessions.read.v1
```

两个命令，一个列、一个读，没有第三条。接收端要看到对话需要"查看他人会话"的权限；能看到不等于能续聊，`Open original` 会跳回源 Gateway 自己的 `publicOrigin`，仍然要源端权限。

边界也写得很实：

- 只共享被显式归组的会话（示例里是 `Team` 组），子代理与隐身会话永不共享；
- 把会话移出组只能撤销**新的**读取，**撤不回**别人已经读到的文本；
- 接收端可以把远端 GitHub 账号 ID 映射成本地 profile 显示，但那是**归因**，不是角色或所有权。

## Keep Operations Recoverable

多人部署的运维原则只有一句：**一个安装只有一个生命周期所有者**。用 `openclaw update` 与原生服务命令，或者交给外部部署系统——但不要两者同时改，也不要叠一个直接重启或就地构建。协作服与发布服可以走不同更新节奏，但那必须是**显式配置**，不能靠"复制了一份配置"顺带打开自动部署。

备份的最小闭环是三条命令，注意第三句：

```bash
openclaw backup create --verify
openclaw backup restore <archive.tar.gz> --target <fresh-restore-directory>
```

`restore` 只是**暂存**恢复数据，激活是另一个离线动作——这是刻意的：不允许用一份旧快照直接覆盖线上数据库"回滚"。同理，备份要使用 SQLite 快照而不是拷活库与 WAL 文件。

还有一个只在多头负载下才会遇到的坑：rootless Podman 沙箱在 Gateway 服务用户名下，每个运行中的容器要占一个内核 session keyring。忙时 `create keyring: Disk quota exceeded` 会出现，而磁盘明明有空间——这时要看的是 `kernel.keys.maxkeys` 与 `kernel.keys.maxbytes`（官方给的量级是 2000 / 200000）。

## Corrections

| 常见读法 | 实际 |
| :--- | :--- |
| 多人模式是一个独立版本或特性开关 | 源码里没有 multiplayer 模块，它是 roles / scopes / participation / presence 的组合配置 |
| 角色会授予权限 | 角色只设**上限**；实际权限是 `identityScopes` 与角色上限的交集 |
| 共享 token 也能有角色 | 共享 token 落进同一个 owner profile，而 owner profile 不能被赋予个人角色 |
| `operator.read` 是"能读会话" | 它是 Gateway 级：渠道发送、node 控制、日志、用户目录全在里面；会话级要用 `operator.sessions.*` |
| `maxInvitedAccess: "view"` 是降低可见范围 | 它是"范围内看全部、被邀请的会话才有参与上限"；未被邀请的会话仍是 `view` |
| 参与者上限 4 人 | 内联展示 4、展开 32；两者都是展示与追踪预算，不是人数上限 |
| 升权后排队的老输入会拿到新工具 | 每条受理输入快照当时的工具清单，新旧策略取交集，升权不会追认旧输入 |
| presence 的 location 会要 GPS | 只有基于 IP 的粗略位置，显式声明 without requesting GPS |
| 把会话移出共享组等于彻底撤回 | 只能拦住新的读取，已被读走的文本撤不回 |

## 读这一册要记住的三件事
1. **先确认信任域**：这拨人是不是互相信任？不信任就只能拆 Gateway，角色再多也换不来隔离。
2. **权限是交集算出来的**：身份 scope、角色上限、会话邀请上限、当前权限模式，四者取 min。任何一层写宽，只影响"最多能到哪"，不会绕过更窄的那一层。
3. **归因与授权是两条线**：creator / owner / participants 记录"谁碰过"，scope 与角色决定"谁能做什么"。把归因当授权（或反过来）是这套模型里最容易出的错。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- [NativeApps](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NativeApps.md)
- [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Multiplayer guide](https://docs.openclaw.ai/start/multiplayer)
- [Operator scopes and named roles](https://docs.openclaw.ai/gateway/operator-scopes)
- [Trusted proxy auth](https://docs.openclaw.ai/gateway/trusted-proxy-auth)
- [Security trust model](https://docs.openclaw.ai/gateway/security/trust-model)

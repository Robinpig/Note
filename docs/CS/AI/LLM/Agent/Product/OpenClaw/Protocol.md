## Introduction

`packages/gateway-protocol` 277 个非测试源文件（含 28 KB CHANGELOG），是 Gateway 与**所有**客户端之间唯一的契约：原生五端、Control UI、CLI、node-host、worker、探针，全都按它说话。

它不实现任何行为，只回答五个问题：

| 问题 | 落点 |
| :--- | :--- |
| 一条消息长什么样 | `schema/frames.ts` 的三种帧 + `closedObject` |
| 双方版本怎么对齐 | `version.ts` 四个常量 + `ConnectParams.minProtocol/maxProtocol` |
| 服务端会做哪些「细节行为」 | `server-capabilities.ts` 65 个能力名 + `client-info.ts` 45 个客户端能力名 |
| 出错时怎么表达 | `schema/error-shape.ts` 五字段 + 两套错误码表 |
| 谁保证契约没走样 | `createProtocolValidator`、`frame-guards`、`scripts/native-codegen.ts` |

一句话概括取向：**宁可让某个对象少一个可选字段，也不允许它偷偷多带一个字段**——所有对象都由 `closedObject` 构造。

## Mental Model

### One Envelope, Three Frame Kinds

```ts
export const RequestFrameSchema = closedObject({
  type: Type.Literal("req"),
  id: NonEmptyString,
  method: NonEmptyString,
  params: Type.Optional(Type.Unknown()),
  traceparent: Type.Optional(Type.String({ maxLength: 128 })),
  expectedProfileId: Type.Optional(UserProfileIdSchema),
});

export const GatewayFrameSchema = Type.Union(
  [RequestFrameSchema, ResponseFrameSchema, EventFrameSchema],
  { discriminator: "type" },
);
```

WS 上只有三种帧：`req`（带 id 与 method，`params` 是 `Unknown` 不做内联校验）、`res`（`id` + `ok`，失败时带 `error`）、`event`（`event` 名 + 可选 `seq` / `stateVersion` / `recipientProfileId`）。判别键是 `type`，所以解析第一层只做「这是哪类帧」，方法参数的具体约束交给方法级 schema。

`params: Type.Unknown()` 是刻意的：如果把 60 多个方法的参数联合塞进帧 schema，一次校验就要走完整棵联合树，而实际只需要校验一个方法。于是校验被拆成两层——**帧级轻校验 + 方法级按名取 schema**。

### `closedObject` Treats Future Fields as Breaches

```ts
const identityKey = "~openclawClosedObjectIdentity";

export function closedObject<Properties extends TProperties>(properties: Properties) {
  const schema = Type.Object(properties, { additionalProperties: false });
  Object.defineProperty(schema, identityKey, { value: Symbol("closedObject") });
  return schema;
}
```

`additionalProperties: false` 意味着老服务端遇到新客户端多带的一个字段会**直接拒**，而不是忽略。这是有代价的选择：任何字段新增都必须同步升 `PROTOCOL_VERSION`，否则旧端会被新端打成协议错误。

那个 `Symbol` 身份键不是装饰：它让「这是不是 closed object」在运行时可判（不需要遍历 schema 结构），用于 public schema 与 codegen 的遍历。

### The Version Is Three Numbers, Not One

```ts
export const PROTOCOL_VERSION = 4 as const;
export const MIN_CLIENT_PROTOCOL_VERSION = 4 as const;
export const MIN_NODE_PROTOCOL_VERSION = 3 as const;
export const MIN_PROBE_PROTOCOL_VERSION = 3 as const;
```

客户端（Control UI / 原生 App / CLI）必须 **p=4**，node-host 与探针可以还是 **p=3**。原因是两侧演进速度不同：node-host 是随包分发的执行端，升级节奏跟着宿主；交互客户端跟着产品走。给 node 留一档旧协议，就能在不冻结客户端的前提下继续改客户端面。

握手时客户端带区间，服务端回单值：

```json
{"type":"req","id":"1","method":"connect","params":{"minProtocol":4,"maxProtocol":4,...}}
{"type":"hello-ok","protocol":4,"features":{"methods":[...],"events":[...],...},"policy":{...}}
```

`hello-ok` 里的 `features.methods` / `features.events` 是「这台上真的有哪些方法与事件」，而不是「协议支持哪些」。同一个 p=4，插件没装、能力没开，方法表就不一样。所以客户端不能凭版本号推断方法存在，**必须读 `features`**。

### Capability Names Are Version Numbers for Behavior

两套表，方向相反：

- `GATEWAY_CLIENT_CAPS`（45 个）：客户端声明「我能处理 X」。例如 `inline-widgets`（能渲染内联 widget）、`session-row-deltas`（能收增量行而不是全量）、`compact-tool-events`。
- `GATEWAY_SERVER_CAPS`（65 个）：服务端声明「我这版是这么做的」。命名多为 kebab-case 加 `-v1` 后缀，例如 `agent-session-id-create-v1`、`node-worker-workspace-result-v2`、`session-settings-cas-v1`。

为什么不用版本号表达这些？因为它们是**正交的行为开关**，不是一条时间线。`node-worker-workspace-result-v2` 与 `session-goal-start-v1` 可以任意组合出现；用 `p=5` 表达就得为每个组合造一个版本。

能力名的词表本身也是契约：`EXCLUDED_SCHEMA_EXPORTS` 里 `SessionPlacementSchema`、`WorkerAdmissionHandshakeSchema` 这些内部结构不会被派生进公开 schema 表，避免把内部表示固化。

<div style="text-align: center;">

![](./img/openclaw-protocol.svg)

</div>

<p style="text-align: center;">图 1. 契约的五个面：左是一封信封（三种帧 + closedObject）、中是握手与三个版本常量、右是两张能力表；底带是校验三步、错误两套码表与 native codegen 的一致性闸。</p>

## Frames and Handshake

### `connect` Declares Identity, Credentials and Demands at Once

`ConnectParamsSchema` 是这个包最重的 schema，字段分五组：

| 组 | 字段 | 要点 |
| :--- | :--- | :--- |
| 版本 | `minProtocol` / `maxProtocol` | 都 `minimum: 1`，故意不写上限——上限由服务端判 |
| 身份 | `client.{id,version,platform,mode,…}` | `id` 必须是 17 个 `GATEWAY_CLIENT_IDS` 之一，`mode` 必须是 8 个 `GATEWAY_CLIENT_MODES` 之一 |
| 声明 | `caps[]` / `commands[]` / `permissions{string→boolean}` | `caps` 默认 `[]`；`permissions` 是「我允许你对我做哪些设备操作」 |
| 凭证 | `auth.{token,bootstrapToken,deviceToken,password,approvalRuntimeToken,agentRuntimeIdentityToken}` | 六种并列，凭一种即可；`device` 是签名挑战（`id/publicKey/signature/signedAt/nonce`） |
| 诉求 | `role` / `scopes[]` / `modelCatalog` / `computerUse` / `pathEnv` | `modelCatalog` 是两种形状的联合（按 sessionKey 或 shortId+slugHint） |

`workerRuns` 上带着一句注释：「Accepted for the shipped v1 node-host envelope; current hosts use runner inventory.」——**已废弃但仍接受**。这类字段在契约里会长期存在，因为总有一批已分发的 node-host 还在发它。

### `hello-ok` Discloses Every Negotiated Result

```ts
export const HelloOkSchema = closedObject({
  type: Type.Literal("hello-ok"),
  protocol: Type.Integer({ minimum: 1 }),
  server: closedObject({ version: NonEmptyString, commit: Type.Optional(Type.String({ pattern: "^[0-9a-f]{7,40}$" })), connId: NonEmptyString, ... }),
  features: closedObject({ methods: Type.Array(NonEmptyString), events: Type.Array(NonEmptyString), capabilities: Type.Optional(Type.Array(NonEmptyString)) }),
  snapshot: SnapshotSchema,
  auth: closedObject({ method: ..., role: NonEmptyString, scopes: Type.Array(NonEmptyString), deviceToken: ..., sessionCap: ... }),
  policy: closedObject({ maxPayload: ..., maxBufferedBytes: ..., tickIntervalMs: ..., attachments: ..., allowedSessionVisibilities: ... }),
});
```

三件事值得单独看：

1. **`policy` 是硬限额的公告**：`maxPayload`、`maxBufferedBytes`、`tickIntervalMs`、附件三档字节上限。客户端据此决定分片与心跳，而不是自己猜。
2. **`auth.method` 七值枚举**：`none` / `token` / `password` / `tailscale` / `device-token` / `bootstrap-token` / `trusted-proxy`。连上之后**你到底是怎么被认出来的**必须写清楚，因为后续权限判断要按来源区分。
3. **`snapshot` 内联在握手响应里**：第一次连接就带着完整状态（`StateVersionSchema` 也在帧上），所以客户端不需要「连上 → 再拉一次状态」。

### The Ordering Field of Event Frames

`event` 帧可选带 `seq`（非负整数）与 `stateVersion`。`seq` 用于「终端输出这类流」的偏移续读（客户端能力 `terminal-offset-seq` 与之对应）；`stateVersion` 用于「这次事件之后快照是哪一版」。两者都不是必填——心跳、关机这类事件不需要排序语义。

## Validation: Three Layers, Each Owning a Segment

### Layer One: Frame Guard

```ts
export function isGatewayEventFrame(value: unknown): value is EventFrame {
  if (!isProtocolRecord(value) || value.type !== "event" || !isNonEmptyProtocolString(value.event)) {
    return false;
  }
  return value.seq === undefined || asNonNegativeInteger(value.seq) !== undefined;
}
```

`frame-guards` 只做「值形状」判断：是不是记录、`type` 对不对、关键字段是不是非空串、`seq` 是不是非负整数。它跑在每个 WS 帧上，成本必须低——所以不做 schema 编译，纯手写判断。

它的价值在**过早失败**：一帧畸形数据在进入路由表之前就被丢掉，而不是等某个 handler 里 `params.foo.bar` 崩掉。

### Layer Two: Method-Level schema

`DerivedProtocolSchemas` 是从 `schema-modules.ts` 那个巨大的 barrel 里**按名字派生**出来的：

```ts
const names = Object.keys(schemaSources)
  .filter((name): name is SchemaExportName => name.endsWith("Schema"))
  .toSorted();
for (const name of names) {
  if (!excluded.has(name)) {
    entries.push([name.slice(0, -"Schema".length), schemaSources[name]]);
  }
}
```

规则很简单：所有以 `Schema` 结尾的导出，去掉后缀就是方法/类型名。`SessionsPatchParamsSchema` → `SessionsPatchParams`。`EXCLUDED_SCHEMA_EXPORTS` 是一份**显式黑名单**（一百多项），把内部构造块（`BoardWidgetPluginPropsSchema`、`SessionMovePlacementSchema`、`SecretRefSchema`…）挡在公开表之外。

黑名单而不是白名单的理由是可维护性：新增 schema 默认进入公开表（少一步），要藏起来才需要显式登记。代价是每次加内部类型都得记得加一条——这个成本由 `EXCLUDED_SCHEMA_EXPORTS` 的类型约束（`satisfies readonly SchemaExportName[]`）兜住，写错名字编译期就报。

### Layer Three: Validators With Diagnostics

```ts
export function createProtocolValidator<T>(
  schema: TSchema,
  check: (data: unknown) => data is T,
  precheck?: (data: unknown) => ValidationError | undefined,
  diagnostics?: ValidationDiagnostics,
): ProtocolValidator<T> {
  let errors: ValidationError[] | null = null;
  const validate = Object.assign((data: unknown): data is T => {
    const precheckError = precheck?.(data);
    if (precheckError) { errors = [precheckError]; return false; }
    const valid = check(data);
    if (valid) { errors = null; }
    else {
      const originalErrors = Errors(schema, data)[1];
      errors = normalizeTypeBoxValidationErrors((diagnostics?.(data) ?? originalErrors).slice(0, originalErrors.length));
    }
    return valid;
  }, properties);
```

三个细节：

- **`precheck` 先于 schema**：业务级前置判断（比如「自定义字段组合互斥」）比 JSON Schema 更好写，命中就直接返回一条自定义错误。
- **`diagnostics` 可以替换错误列表，但长度被截断到原错误数**：允许把 typebox 的机器话术改成人类话术，但不允许**增加**错误条数——避免诊断层把一条错误膨胀成十条。
- **`errors` 是实例属性而不是返回值**：校验器本身是 `(data) => data is T` 的类型守卫，调用方写 `if (!validate(x)) { use(validate.errors) }`，不需要额外的结果对象。

## Errors: Three Code Tables

### Frame-Level `ErrorShape` Has Only Five Fields

```ts
export const ErrorShapeSchema = closedObject({
  code: NonEmptyString,
  message: NonEmptyString,
  details: Type.Optional(Type.Unknown()),
  retryable: Type.Optional(Type.Boolean()),
  retryAfterMs: Type.Optional(Type.Integer({ minimum: 0 })),
});
```

`code` 与 `message` 必填，`details` 不约束结构（每个错误域自己定义），`retryable` / `retryAfterMs` 是**给客户端做退避决策用**的，不是给人看的。

### Layer Two: `ErrorCodes` Keeps Only Seven

```ts
export const ErrorCodes = {
  /** @deprecated Retained for source compatibility; no current server emitter. */
  NOT_LINKED: "NOT_LINKED",
  NOT_PAIRED: "NOT_PAIRED",
  /** @deprecated Retained for source compatibility; no current server emitter. */
  AGENT_TIMEOUT: "AGENT_TIMEOUT",
  INVALID_REQUEST: "INVALID_REQUEST",
  FORBIDDEN: "FORBIDDEN",
  APPROVAL_NOT_FOUND: "APPROVAL_NOT_FOUND",
  UNAVAILABLE: "UNAVAILABLE",
} as const;
```

注意两个 `@deprecated`：**保留但不发**。删掉它们会让老客户端里 `case ErrorCodes.NOT_LINKED` 编译失败或在类型上少一个分支，而成本只是「服务端不再产生这个值」。这是契约库该有的姿态——**能做的是让值消失，不是让名字消失**。

### Layer Three: Connect-Time Detail Codes (38)

连接失败的原因远比业务失败复杂，所以单独一张表，`details` 里带 `code`：

```
AUTH_REQUIRED / AUTH_UNAUTHORIZED / AUTH_TOKEN_MISSING / AUTH_TOKEN_MISMATCH / AUTH_TOKEN_NOT_CONFIGURED
AUTH_PASSWORD_MISSING / AUTH_PASSWORD_MISMATCH / AUTH_PASSWORD_NOT_CONFIGURED
AUTH_BOOTSTRAP_TOKEN_INVALID / AUTH_DEVICE_TOKEN_MISMATCH / AUTH_DEVICE_TOKEN_STALE / AUTH_DEVICE_TOKEN_LEGACY
AUTH_SCOPE_MISMATCH / AUTH_RATE_LIMITED
AUTH_TAILSCALE_IDENTITY_MISSING / AUTH_TAILSCALE_PROXY_MISSING / AUTH_TAILSCALE_WHOIS_FAILED / AUTH_TAILSCALE_IDENTITY_MISMATCH
AUTH_IDENTITY_HEADER_REQUIRED / AUTH_VERIFIED_USER_REQUIRED / AUTHENTICATED_PROFILE_UNAVAILABLE
OPERATOR_ACCESS_DENIED / CONTROL_UI_BUILD_MISMATCH / CONTROL_UI_ORIGIN_NOT_ALLOWED / PROTOCOL_MISMATCH
DEVICE_IDENTITY_REQUIRED / DEVICE_AUTH_INVALID / DEVICE_AUTH_DEVICE_ID_MISMATCH / DEVICE_AUTH_SIGNATURE_EXPIRED
DEVICE_AUTH_NONCE_REQUIRED / DEVICE_AUTH_NONCE_MISMATCH / DEVICE_AUTH_SIGNATURE_INVALID / DEVICE_AUTH_PUBLIC_KEY_INVALID
PAIRING_REQUIRED / PAIRING_REJECTED / PAIRING_EXPIRED / CLIENT_VERSION_MISMATCH
```

粒度细到「token 没配」与「token 不匹配」分开。这不是洁癖：这两种情况的**修复动作完全不同**（前者要运维去配，后者要客户端换凭证），而客户端的自救提示正是按码表分支的：

```ts
if (code === ConnectErrorDetailCodes.PAIRING_REQUIRED || pairing) {
  return { kind: "pairing-required" as const, userMessage: ..., remediation: PAIRING_APPROVAL_REMEDIATION };
}
```

`classifyGatewayConnectFailure` 把 38 个码归成少数几类（`pairing-required` / `auth-rejected` / …），每类带 `remediation`。**码表负责精确，分类负责可操作**——两层都要。

## Consistency Gate: native codegen

服务端契约是 TypeBox，原生端契约是 Swift / Kotlin 结构体，两者必须手动或半自动同步，于是有了这道闸：

```ts
const levels = {
  GATEWAY_PROTOCOL_VERSION: PROTOCOL_VERSION,
  GATEWAY_MIN_PROTOCOL_VERSION: language === "swift" ? MIN_CLIENT_PROTOCOL_VERSION : MIN_NODE_PROTOCOL_VERSION,
  ...(language === "swift" ? { GATEWAY_MIN_NODE_PROTOCOL_VERSION: MIN_NODE_PROTOCOL_VERSION } : {}),
};
for (const [name, value] of Object.entries(levels)) {
  if (!new RegExp(`\\b${name} = ${value}\\b`).test(source)) {
    throw new Error(`${language} ${name} differs from the protocol version source`);
  }
}
```

版本常量比对只是第一道；第二道更狠：

```ts
for (const [name, schema] of Object.entries(schemas)) {
  if (IsObject(schema) && !source.includes(`public struct ${name}:`)) {
    throw new Error(`Missing Swift model for ProtocolSchemas.${name}`);
  }
  const variants = IsUnion(schema) ? schema.anyOf : undefined;
  ...
  if (start < 0 || values.some((value) => !emittedValues.has(JSON.stringify(value)))) {
    throw new Error(`Swift enum ${name} differs from its schema literals`);
  }
}
```

**每个对象 schema 都必须有同名 Swift struct，每个字面量联合的每个取值都必须在 Swift enum 里出现。** 少一个就构建失败。这把「原生端忘了跟进」从运行时的协议错误，提前成编译期的红叉。

注意它只对 Swift 做了结构级检查，Kotlin 只校验版本常量——这是当前的实测差距，不是什么设计美德。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 帧 schema 里就校验了方法参数 | `params` 是 `Type.Unknown()`，参数按 method 名另取 schema |
| 对象允许多带字段（向前兼容） | 一律 `additionalProperties: false`，多一个字段就是违约，必须升 `PROTOCOL_VERSION` |
| 只有一个协议版本号 | 四个：`PROTOCOL_VERSION` 4、`MIN_CLIENT` 4、`MIN_NODE` 3、`MIN_PROBE` 3 |
| 版本号相同就能力相同 | 能力是 45 + 65 个正交行为名，方法表以 `hello-ok.features` 为准 |
| `ErrorCodes` 是全部错误码 | 只是七个业务码（两个已 deprecated）；连接期另有 38 个 `ConnectErrorDetailCodes` |
| 废弃的错误码已删除 | `NOT_LINKED` / `AGENT_TIMEOUT` 保留在表里，只是服务端不再产生 |
| 校验失败的错误条数由诊断层决定 | 诊断可换措辞，但条数被 `slice(0, originalErrors.length)` 截断 |
| 公开 schema 是白名单登记 | 黑名单：以 `Schema` 结尾的导出默认公开，`EXCLUDED_SCHEMA_EXPORTS` 显式排除 |
| codegen 检查覆盖两种原生语言 | Swift 查结构 + 枚举取值，Kotlin 只查版本常量 |
| `hello-ok.snapshot` 要单独再拉 | 握手响应里就带完整快照，连上即一致 |

## 读这一册要记住的三件事
1. **信封三层**：`closedObject` 一律拒绝未知字段；帧级 `params` 不内联校验，方法参数按名取 schema；`frame-guards` 先挡畸形帧。
2. **版本四个数 + 两张能力表**：客户端 p=4、node/probe p=3；能力是正交行为名（45 客户端 / 65 服务端），方法存在性读 `features` 而不是版本号。
3. **错误三层码表**：`ErrorShape` 五字段（含 `retryable` / `retryAfterMs`）、`ErrorCodes` 七个（两个留名不发）、`ConnectErrorDetailCodes` 38 个并归成少数可操作类别；native codegen 是契约不漂移的闸门。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)
- [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md)
- [Worker](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Worker.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [TypeBox](https://github.com/sinclairzx81/typebox)
- [JSON Schema: additionalProperties](https://json-schema.org/understanding-json-schema/reference/object#additionalproperties)

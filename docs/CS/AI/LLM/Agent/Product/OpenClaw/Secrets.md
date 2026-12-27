## Introduction

`src/secrets/` 有 245 个文件、约 130 个非测试源文件，分四个子域：

| 子域 | 代表文件 | 回答的问题 |
| :--- | :--- | :--- |
| 引用契约 | `ref-contract.ts`、`secret-env-name.ts` | 配置里怎么写"这里是个密钥" |
| 解析 | `resolve.ts`、`resolve-errors.ts`、`runtime-degraded-state.ts` | 拿到了引用，值从哪来、拿不到怎么办 |
| 共享库 | `store/secret-store*.ts` | 值存在哪、谁能读、怎么改 |
| 出站代理 | `egress-proxy/*`、`job-egress.ts`、`model-egress.ts` | 值怎么在不被看到的前提下用出去 |

这四个子域不是并列的，它们围绕一句设计决策展开：**密钥的真值只允许出现在两个地方——解析器所在的主进程，和出站代理的出站那一刻。中间经过的一切（子进程、沙箱、模型调用的工具、日志）看到的都是密文占位符。**

这一册讲的是这个决策怎么落地，以及落地之后留下哪些必须记住的行为：真值不落加密盘（是明文库）、占位符活不过一次重启、出站目标必须逐个点名。

## Mental Model

### Real Values Never Leave the Process Until Egress

一次使用密钥的完整路径：

1. 配置里写的是**引用**（`{source, provider, id}`），不是值；
2. 解析器按引用去四个源（`env` / `file` / `exec` / `store`）取值，取到的明文**只进主进程内存**，同时登记到 redaction 注册表；
3. 要把值交给子进程时，发出的是**封好的 sentinel**（`oc-sent-v2....end`），不是明文；
4. 子进程拿着 sentinel 去请求外部服务，请求经过本地出站代理；代理在**发往上游前的最后一刻**把它换回明文；
5. 能不能换，取决于这个 sentinel 绑定的**精确主机名**是否覆盖目标 host。

这条链的设计目的很明确：即使子进程被完全攻破、即使它把所有环境变量打印出来，攻击者拿到的也是一串只在本进程内有效、且只能发往白名单主机的密文。

<div style="text-align: center;">

![](./img/openclaw-secrets.svg)

</div>

<p style="text-align: center;">图 1. 密钥的四道关：左边是引用契约（四源与各自的 id 文法），中间是解析与降级（分组并发、限额、11 条降级原因），右边是 sentinel 与出站代理（确定性 nonce、exact host 绑定、九种拒因），底部是共享库与计划文件——注意落盘是明文，保护来自权限与出站闸门。</p>

## The Ref Contract

### Exactly Three Keys

```ts
export type SecretRefSource = "env" | "file" | "exec" | "store"; // pragma: allowlist secret

export type SecretRef = {
  source: SecretRefSource;
  provider: string;
  id: string;
};

export type SecretInput = string | SecretRef;
```

`isSecretRef` 的第一条判断是键的数量：

```ts
export function isSecretRef(value: unknown): value is SecretRef {
  if (!isRecord(value)) {
    return false;
  }
  if (Object.keys(value).length !== 3) {
    return false;
  }
  ...
```

这不是洁癖，是安全约束：如果允许第四个键，下游就可能对同一个对象做出两种解释（"按引用解析"或"按字面量使用"），而这种歧义正是凭证混淆的温床。**恰好三个键**让"是不是引用"成为一个无歧义的判定。

### One id Grammar per Source

| source | id 规则 | 常量 |
| :--- | :--- | :--- |
| `env` / `store` | `^[A-Z][A-Z0-9_]{0,127}$` | `ENV_SECRET_REF_ID_RE` |
| `file` | `value` 或绝对 JSON pointer，段内不允许裸 `~` | `SINGLE_VALUE_FILE_REF_ID`、`FILE_SECRET_REF_SEGMENT_PATTERN` |
| `exec` | `^[A-Za-z0-9][A-Za-z0-9._:/#-]{0,255}$`，且任一段不得为 `.` / `..` | `EXEC_SECRET_REF_ID_PATTERN` |

`exec` 那条额外检查值得单独看：

```ts
export function isValidExecSecretRefId(value: string): boolean {
  if (!EXEC_SECRET_REF_ID_PATTERN.test(value)) {
    return false;
  }
  for (const segment of value.split("/")) {
    if (segment === "." || segment === "..") {
      return false;
    }
  }
  return true;
}
```

`exec` id 会被拼成路径/命令片段（如 `vault/openai/api-key`），允许 `..` 就等于允许跳出命名空间去取别的 secret。注意它禁的是**整段等于** `..`，允许 `a..b` 这种段内双点——因为后者在路径语义里不是上跳。

provider alias 单独一套：`^[a-z][a-z0-9_-]{0,63}$`（`SECRET_PROVIDER_ALIAS_PATTERN`）。小写开头的理由与 env 名相反：alias 是**人写的标签**，不是环境变量名，大写留给"真实变量"。

### Default provider Falls Back in Three Steps

```ts
export function resolveDefaultSecretProviderAlias(
  config: SecretRefDefaultsCarrier,
  source: SecretRefSource,
  options?: { preferFirstProviderForSource?: boolean },
): string {
  const configured = config.secrets?.defaults?.[source];
  if (configured?.trim()) {
    return configured.trim();
  }
  if (options?.preferFirstProviderForSource) {
    const providers = config.secrets?.providers;
    if (providers) {
      for (const [providerName, provider] of Object.entries(providers)) {
        if (provider?.source === source) {
          return providerName;
        }
      }
    }
  }
  return DEFAULT_SECRET_PROVIDER_ALIAS;
}
```

三步：显式 `secrets.defaults.<source>` → （仅在 `preferFirstProviderForSource` 时）同 source 的第一个已配置 provider → 字面量 `"default"`。第三档意味着 `"default"` 这个 alias 可以在 `secrets.providers` 里完全不出现——它由运行时按 source 直接构造（`isBuiltInDefaultSecretProviderRef` 就是干这个的）。

于是有一条容易踩的坑：**同一个 alias 名可以同时被当成内置默认 provider 和用户配置的 provider**。代码用一条规则化解——如果 `secrets.providers.<alias>.source` 与 ref 的 source 不一致，且这个 ref 是内置默认形态，就放行；否则报 `SECRET_PROVIDER_INVALID`（"provider has source X but ref requests Y"）。不这样区分，任何人只要定义一个同名 provider 就能改变已有 ref 的语义。

## Resolution

### Grouping, Quotas, Concurrency

解析不是逐个 ref 串行取值，而是先归一化再按 `(source, provider)` 分组：

```ts
const DEFAULT_PROVIDER_CONCURRENCY = 4;
const DEFAULT_MAX_REFS_PER_PROVIDER = 512;
const DEFAULT_MAX_BATCH_BYTES = 256 * 1024;
const DEFAULT_FILE_MAX_BYTES = 1024 * 1024;
const DEFAULT_FILE_TIMEOUT_MS = 5_000;
const DEFAULT_EXEC_TIMEOUT_MS = 5_000;
const DEFAULT_EXEC_MAX_OUTPUT_BYTES = 1024 * 1024;
```

三个限额的方向不同：

- **4** 是并发上限——同一 provider 上的请求不许打爆上游（Vault 之类的服务对突发很敏感）；
- **512** 是每 provider 的 ref 数上限——防止一次启动把几千个 ref 摊到一个 provider 上；
- **256 KiB** 是整批字节上限——这是给 **exec 源**准备的：每个 exec 源默认 5 s、1 MiB 输出，几万个并发就会变成"启动即风暴"。批上限让总工作量有界。

`env` 源还有一道 allowlist：`secrets.providers.<name>.allowlist` 存在时，不在名单里的变量名直接判 `SECRET_REF_POLICY_DENIED`。这条让"进程环境里有几千个变量"不再等于"几千个可引用密钥"。

### One Dead provider Does Not Drag the Rest

`resolveSecretRefValuesSettledByProvider` 的存在说明错误有两个粒度：**provider 级**（连不上、契约不符）与 **ref 级**（这个名字不存在、被策略拒）。前者只影响该 provider 名下的 ref，其它 provider 继续解析。没有这个切分，一个配错的 Vault 就能让整个 Gateway 起不来。

### Degradation Has Eleven Sentences, Not One "Failure"

`runtime-degraded-state.ts` 把"拿不到密钥"拆成 11 条固定 reason：

```ts
const SECRET_DEGRADATION_REASONS = [
  "auth profile migration required",
  "secret provider failed",
  "secret provider is not configured",
  "secret provider policy denied resolution",
  "secret provider response violated its contract",
  "secret reference is not allowed for this provider",
  "secret reference was not found",
  "secret reference was not materialized by the active runtime",
  "resolved secret value was invalid",
  "resolved secret value is a redaction placeholder",
  "secret resolution failed",
] as const;
```

为什么要有这张白名单：**降级原因会进日志和 API 响应**。如果直接把 provider 返回的原始错误串出去，错误里可能带着部分密钥、URL、或者内网地址。所以 `redactSecretDegradationReason` 只允许这 11 句通过，其余一律折成 `"secret resolution failed"`。

每条降级还带着两个维度：

- **owner 六类**：`account` / `capability` / `gateway` / `provider` / `route` / `unknown`。粒度到"哪个账号/哪个路由不可用"，不是笼统的"密钥有问题"。
- **disposition 两态**：`fail-closed` 或 `isolate`。前者让使用方直接失败（聊天渠道没凭证就不许发），后者把该能力隔离掉、其余照跑（某个 web 搜索 provider 挂了不影响对话）。
- **degradationState**：`cold`（一开始就没取到）与 `stale`（曾经取到过，刷新失败）。`findActiveDegradedSecretOwner` 会排除 `stale`，这是"用旧的还能用"的显式表达。

重试提示也是分级的：

```ts
export function formatSecretDegradationRetryHint(
  reason: string,
  context: SecretDegradationRetryContext = "runtime",
): string {
  return formatCliCommand(
    reason === "auth profile migration required"
      ? "openclaw doctor --fix"
      : context === "startup-failure"
        ? "openclaw secrets audit"
        : SECRET_DEGRADATION_RETRY_HINT,
  );
}
```

`auth profile migration required` 只能靠 `doctor --fix`（配置形态过时需要迁移）；启动期失败建议先 `secrets audit`（先看清单）；运行期失败建议 `secrets reload`（重新解析）。而且只有两条 reason 被判定为可重试：

```ts
export function isRetryableSecretDegradationReason(reason: string): boolean {
  return reason === "secret provider failed" || reason === "secret reference was not found";
}
```

"provider 策略拒绝"和"provider 契约不符"是不可重试的——重试只会重复撞同一堵墙，得改配置。

## The Sentinel

### Format and Cryptography

```
oc-sent-v2.<base64url(scope || nonce || tag || ciphertext)>.end
```

- 算法 `aes-256-gcm`；
- `scope` 8 字节 = `sha256(label)` 前 8 字节，作为 **AAD**；
- `nonce` 12 字节 = `HMAC-SHA256(nonceKey, scope || value)` 前 12 字节；
- `tag` 16 字节。

```ts
const secretSentinelKeys = resolveGlobalSingleton<SecretSentinelKeyState>(
  SECRET_SENTINEL_KEY_STATE,
  () => ({ keys: randomBytes(64) }),
).keys;
const secretSentinelCipherKey = secretSentinelKeys.subarray(0, 32);
const secretSentinelNonceKey = secretSentinelKeys.subarray(32);
```

三个设计决定值得单独说：

1. **nonce 是确定性的**（由 scope + value 派生），不是随机数。在 GCM 里这是危险的常规做法，但这里的密钥对每个进程只服务一种用途、且同一 (label, value) 只会产生同一个 nonce——所以不会出现"同 key 同 nonce 加密不同明文"的灾难。换来的是**幂等**：同一个密钥在同一个 label 下重复封出的 sentinel 逐字相同，日志去重、比对、缓存都不用特殊处理。
2. **AAD 绑定 label**。把 sentinel 从 A 标签挪到 B 标签下使用会解不开——即使两处密钥值相同，密文也不通用。
3. **密钥不落盘**，是 `Symbol.for("openclaw.secretSentinel.keys")` 上的单例随机 64 字节。这直接导致一条运维事实：**Gateway 重启后，旧 sentinel 全部失效**（解不开 → `unresolved-sentinel`）。这不是 bug，而是"封条只在本进程有效"的必然结果——长跑的子进程跨重启持有 sentinel 就会在出站时被拒。

### Disabling sentinel Still Leaves Redaction

```ts
export function mintSecretSentinel(value: string, meta: { label: string }): string {
  if (!secretSentinelsEnabled()) {
    registerSecretValueForRedaction(value);
    return value;
  }
  return sealSecretSentinel(value, meta);
}
```

`OPENCLAW_SECRET_SENTINELS=off|0|false` 时返回明文——但这只是放弃了"子进程看不到值"这一层隔离，**redaction 注册仍然发生**。所以日志侧的脱敏是独立的一道，不依赖 sentinel 开关。这一条经常被误读成"关掉就没有保护了"，实际是"少一层，还剩一层"。

### The Length Limit Is Derived

```ts
export const SECRET_SENTINEL_MAX_LENGTH =
  SECRET_SENTINEL_PREFIX.length +
  Math.ceil(((SECRET_SENTINEL_HEADER_BYTES + 64 * 1024) * 4) / 3) +
  SECRET_SENTINEL_SUFFIX.length;
```

按 64 KiB 明文 + 36 字节头部（8 + 12 + 16）算 base64url 膨胀。这个上限不是装饰，它是出站替换器判断"这个前缀之后是不是永远等不到 `.end`"的依据。

## Egress Substitution

### Replacement Happens in the Byte Stream

出站代理要在 **HTTP 请求体**里做替换，而请求体可能是分块到达的。`substituteSecretEgressBody` 的流式版本必须处理三件麻烦事：

```ts
function processPendingBuffer(params: {
  buffer: Buffer;
  flush: boolean;
  onSubstitution: () => void;
  resolveSentinel: (sentinel: string) => string | undefined;
  push: (chunk: Buffer) => void;
}): Buffer {
  let pending = params.buffer;
  for (;;) {
    const prefixIndex = pending.indexOf(SENTINEL_PREFIX_BYTES);
    if (prefixIndex === -1) {
      const carryBytes = params.flush
        ? 0
        : Math.min(pending.length, SENTINEL_PREFIX_BYTES.length - 1);
      const emitBytes = pending.length - carryBytes;
      ...
```

三件事：

1. **前缀跨界**：块尾可能是 `oc-sent-v` 这样半个前缀，必须留 `prefix.length - 1` 字节到下一块（`carryBytes`），否则会漏替换。
2. **后缀等不到**：如果已经看到前缀，却在 `SECRET_SENTINEL_MAX_LENGTH` 内没等到 `.end`，或者流已 flush，判 `unresolved-sentinel`——**宁可拒发，也不把半截密文发出去**（半截密文发出去本身就是个可靠的特征泄漏）。
3. **膨胀上限**：解出的明文长度不得超过 sentinel 自身的字节长度，否则也判 `unresolved-sentinel`。这条防的是"用一个小密文换出一个大载荷"的诡计。

### Nine Rejections, Each Pointing at an Action

```ts
export type SecretEgressRefusalReason =
  | "host-not-allowed"
  | "invalid-proxy-auth"
  | "missing-proxy-auth"
  | "non-https-request"
  | "destination-not-allowed"
  | "unresolved-sentinel"
  | "upstream-error"
  | "upload-capacity"
  | "request-timeout";
```

拒绝消息会直接把修复命令打出来：

```ts
super(
  details
    ? `Secret "${details.secretName}" is not allowed for host "${details.host}". Run: openclaw secrets store set ${details.secretName} --allow-host ${details.host}`
    : "Secret egress proxy refused an unresolved secret sentinel",
);
```

**"某个密钥不许发往某个 host"是本模块最常见的故障**，所以它把修复动作写进了错误本身。其余几名各有分工：`invalid-proxy-auth` / `missing-proxy-auth` 防"随便一个进程连上代理就能让代理替它换密钥"；`non-https-request` 保证明文永不出现在明文信道上；`destination-not-allowed` 是 host 之后的第二道（DNS 解析结果）；`upload-capacity` / `request-timeout` 是资源闸。

### Binding Is an exact host, Not a Suffix

```ts
export function normalizeExactAllowedHost(raw: string): string {
  const trimmed = raw.trim().toLowerCase().replace(/\.+$/u, "");
  if (trimmed.includes("*")) {
    throw new Error(`Allowed host "${raw}" cannot contain a wildcard; use one exact hostname.`);
  }
  const unbracketed =
    trimmed.startsWith("[") && trimmed.endsWith("]") ? trimmed.slice(1, -1) : trimmed;
  if (net.isIP(unbracketed)) {
    return unbracketed;
  }
  if (!unbracketed || unbracketed.includes(":") || /[\s/?#@]/u.test(unbracketed)) {
    throw new Error(
      `Allowed host "${raw}" must be a hostname without a scheme, path, wildcard, or port.`,
    );
  }
  const ascii = domainToASCII(unbracketed);
  ...
```

逐条对应一种绕法：通配直接拒（`*.openai.com` 不是"openai 的子域"，而是"任何人都能注册的域"）；带 scheme/path/query/`@`/端口拒（`https://api.x.com@evil.com` 这类混淆）；IDN 转 ASCII 后再按 label 校验（防同形字）；去尾点（`api.x.com.` 的绝对域名写法）。每个 secret 最多 128 个 host（`SECRET_STORE_ALLOWED_HOSTS_MAX`），上限逼着你把清单收窄。

### The Proxy Is a Process Singleton That Fails Closed

```ts
export function publishSecretEgressProxy(proxy: RegisteredProxy): void {
  const registry = getSecretEgressProxyRegistry();
  if (registry.activeProxy) {
    throw new Error("Secret egress proxy is already active in this process");
  }
  registry.activeProxy = proxy;
}
```

一个 Gateway 进程只有一个活动代理，重复激活直接抛（两个代理抢同一份 CA 与端口，行为不可预测）。代理目录 `0700`、启动时清理陈旧 `gateway-*` 目录，Worker 挂了走 `onFailure`：记错并停掉 handle——也就是**受保护的出站从此不可用**，而不是静默降级成直连。

`withJobSecretEgress` 把一套资源绑在一起：临时 CA 目录（用完即删）、代理 Worker、`registerProcess(bindings)` 派生的 grant、以及 abort 时自动 `revoke`。`grant.env` 里带 `HTTPS_PROXY` 与 `NODE_EXTRA_CA_CERTS`，`remoteEnv` 里只有 sentinel——**子进程能看到的就这些**。

### model-egress Is the Narrowest Class

它只支持一种形状的路由：OpenAI 兼容、API-key 鉴权、`https:` 443、无凭据、无 query、无 fragment；任何自定义 header、`authHeader: false`、`localService` 都直接拒：

```ts
if (
  hasEntries(providerConfig.headers) ||
  hasEntries(configuredModel?.headers) ||
  hasEntries(providerConfig.request) ||
  providerConfig.authHeader === false ||
  providerConfig.localService !== undefined
) {
  throw new Error(
    "Model egress does not support custom request headers, authentication, proxy, TLS, or local-service configuration",
  );
}
```

原因很直接：代理要做的是"在正确的字节位置上替换"，任何自定义 header 都可能把密钥放到它不认识的字段里，或者改变请求形状让替换失准。**要享受隔离，配置就必须是它能完全理解的形状**——这是能力的代价，不是限制的随意。

## The Store

### Table Shape and the Plaintext Fact

```ts
export type SecretStoreScope = { kind: "team" };
export type SecretStoreKind = "secret" | "env";
export type SecretStoreRow = Selectable<DB["secret_store_entries"]>;
```

`secret_store_entries` 有 `name` / `value` / `kind` / `allowed_hosts` / `scope_kind`（`team` 或 `identity`）。要明确一件事：**这个库里没有加密**。代码里没有 cipher、没有 KMS 调用，值是明文行。保护来自三处——数据库文件自身的权限、名字文法（只允许大写 env 形态）、以及出站时的 host 绑定。想清楚这一点，才不会把"存进 store"当成"加密存储"。

`allowedHosts` 只在 `kind === "secret"` 时存在；给 `env` 类写 host 会被拒（`SECRET_STORE_INVALID_ALLOWED_HOST`：`Allowed hosts apply only to secret entries.`）。区分两种 kind 的意义在于：`env` 是"当作环境变量注入的配置值"，`secret` 是"可被出站代理替换的密钥"，后者才需要目的地绑定。

### Four Checks on Write

| 校验 | 错误码 | 说明 |
| :--- | :--- | :--- |
| 名字文法 | `SECRET_STORE_INVALID_NAME` | `^[A-Z][A-Z0-9_]{0,127}$`，唯一例外 `github-setup-<32 hex>` |
| 值长度/非空 | `SECRET_STORE_VALUE_TOO_LARGE` / `_EMPTY` | ≤64 KiB；secret 不许空 |
| 占位符 | `SECRET_STORE_VALUE_REDACTED` | 拒收脱敏占位符，防"把 `***` 当值写进去" |
| 并发 | `SECRET_STORE_ENTRY_CHANGED` / `_VALUE_CHANGED` | 读-改-写用 `assertCurrent` 做 CAS |

第三条的现实意义：日志里看到的 `***` 被复制回配置文件，是很常见的运维事故。如果不拦，Gateway 会拿着一个字面量 `***` 去请求上游，然后得到一个 401，而错误现场看起来像"密钥配错了"。

### Values Never Travel Through argv

`secrets store set` 的取值只有三条合法来源：文件、stdin、交互式 prompt。

```ts
const SECRET_STORE_IMPORT_MAX_BYTES = 16 * 1024 * 1024;

export async function readSecretStoreInput(valueFile?: string): Promise<string> {
  if (valueFile && valueFile !== "-") {
    return await readBoundedFile(valueFile, SECRET_STORE_VALUE_MAX_BYTES);
  }
  if (valueFile === "-" || !process.stdin.isTTY) {
    return (await readBoundedStdin(SECRET_STORE_VALUE_MAX_BYTES)).replace(/\r?\n$/u, "");
  }
  const value = await password({ message: "Secret value", mask: "", ... });
  ...
```

没有 `--value` 这个选项，对应错误码 `SECRET_STORE_VALUE_IN_ARGV`。理由无需多言：argv 会出现在 `ps`、shell history、审计日志里。读取是**有界**的（值 64 KiB、import 16 MiB），并且按 `O_NONBLOCK` 打开再用 `readFileDescriptorBounded` 读——防止一个 FIFO 把命令挂死。

子命令全集只有五个：`store list` / `set <NAME>` / `get <NAME>` / `rm <NAME...>` / `import`。

## Configure And Apply

### Two Phases: Plan First, Then Write

`openclaw secrets configure` 生成一份 `SecretsApplyPlan`，`openclaw secrets apply` 才改配置。计划本身就是数据，可以人工审阅、手工改写（`generatedBy: "manual"`）：

```ts
export type SecretsApplyPlan = {
  version: 1;
  protocolVersion: 1;
  generatedAt: string;
  generatedBy: "openclaw secrets configure" | "manual";
  providerUpserts?: Record<string, SecretProviderConfig>;
  providerDeletes?: string[];
  targets: SecretsPlanTarget[];
  options?: {
    scrubEnv?: boolean;
    scrubAuthProfilesForProviderTargets?: boolean;
    scrubLegacyAuthJson?: boolean;
  };
};
```

两段式的价值在于**审计点**：plan 是"要把哪些明文换成引用"的完整清单，落盘前可以逐条看。`scrubEnv` 与 `scrubAuthProfilesForProviderTargets` 默认 `true`（换完之后把原明文从环境/凭证库里删掉），`scrubLegacyAuthJson` 默认 `false`（旧文件不动，留作回退）。

### plan Validation Is Registry-Driven

每个 target 的 `type` + `path` 必须和一个 `SecretTargetRegistryEntry` 的 `pathPattern` 对上。pattern 只有三种 token：

```ts
type PathPatternToken =
  | { kind: "literal"; value: string }
  | { kind: "wildcard" }
  | { kind: "array"; field: string };
```

`*` 匹配一个任意段，`field[]` 匹配"数组字段 + 索引"两段。`sibling_ref` 形态（引用写在值旁边，如 `key` / `keyRef`）还要求 `refPathPattern` 的**动态 token 数完全一致**：

```ts
if (refPathTokens && refPathDynamicTokenCount !== pathDynamicTokenCount) {
  throw new Error(`Mismatched wildcard shape for target ref path: ${entry.id}`);
}
```

这条防的是"值在 `channels[0].token`，引用写到 `channels.tokenRef`"这类错位——形状对不上就没法保证 swap 后语义不变。

`resolveValidatedPlanTarget` 还会拒 prototype 键（`isBlockedObjectKey`），并要求 `auth-profile-store` 目标必须带 `agentId`（凭证库是 per-agent 的，没有 agent 就不知道写谁）。

### Writing the Plan: Private, Atomic, Non-Overwriting

POSIX 上走 `writePrivateTextFileAtomicSync`（0600 + 原子替换）。Windows 上没有 0600，于是有一段真正的原生实现：生成的 C# 通过 `CreateFileW` 以**严格 SDDL** 建文件——owner 与 SYSTEM 两条全权规则、`SetAccessRuleProtection(true, false)` 断掉继承：

```csharp
$security.SetAccessRuleProtection($true, $false)
$security.SetOwner($current)
$expected = @($current.Value, 'S-1-5-18') | Sort-Object -Unique
```

写完不直接落最终名，而是 staging → 校验 ACL 与预期完全一致 → `MoveFileEx` 发布；已存在时报 `EEXIST`（`PRIVATE_PLAN_FILE_EXISTS`）而不是覆盖。三个动作合起来的意思是：**这份计划可能包含对凭证结构的完整描述，它既不能被别人读，也不能被别人抢先写。**

### The apply Write Discipline

`apply.ts` 里成对出现 `captureFileSnapshot` / `restoreFileSnapshot`——改多个文件（`openclaw.json`、auth store、models.json）时先快照，任一步失败就回滚。这让"改了一半"不会成为持久状态。

## Audit

`openclaw secrets audit` 扫四处：配置文件、auth store、models.json（≤5 MiB）、旧 auth 源。四种发现：

| code | 含义 |
| :--- | :--- |
| `PLAINTEXT_FOUND` | 本该是引用的位置写了明文 |
| `REF_UNRESOLVED` | 引用解析不出来 |
| `REF_SHADOWED` | 同一个目标既有明文又有引用，引用被明文遮住 |
| `LEGACY_RESIDUE` | 旧版凭证形态的残留 |

状态三值 `clean` / `findings` / `unresolved`，配 `--check` 时用退出码表达。`REF_SHADOWED` 这一类最容易被忽略：配置里两处都写了，运行时明文赢，于是你以为的"已经迁到 store"其实没生效。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| secret store 是加密存储 | 明文行落盘，无 cipher/KMS；保护来自文件权限、名字文法、出站 host 绑定 |
| sentinel 可以跨重启保存使用 | 密钥是进程级随机单例，重启即失效，旧 sentinel 解不开 → `unresolved-sentinel` |
| `OPENCLAW_SECRET_SENTINELS=off` 等于关掉脱敏 | 只是不封 sentinel 并发明文，redaction 注册照旧发生 |
| 每个源的 id 规则一样 | `env`/`store` 大写 env 形态、`file` 绝对 JSON pointer、`exec` 允许 `:`/`#` 但禁整段 `.`/`..` |
| 引用对象可以带额外字段 | `isSecretRef` 要求恰好三个键，多一个键就不是引用 |
| 出站 host 允许写通配 | `normalizeExactAllowedHost` 遇 `*` 直接抛，只收 exact hostname / IP，每 secret ≤128 |
| 密钥值可以用 `--value` 传 | 无此选项（`SECRET_STORE_VALUE_IN_ARGV`），只能 file / stdin / prompt |
| 代理挂了会降级为直连 | `onFailure` 直接让受保护出站不可用，不静默直连 |
| plan 文件可以随便写 | 私密 + 原子 + 不覆盖（Windows 段用原生 SDDL 并校验 ACL） |
| 降级原因会原样上报 | 11 条白名单，其余折成 `secret resolution failed` |

## 读这一册要记住的三件事
1. **真值只活两处**：主进程内存与出站那一刻。子进程看到的一律是 sentinel，因此"把环境变量全打印出来"不等于泄漏，但"重启后还想用旧 sentinel"也一定失败。
2. **出站要逐个点名**：每个 secret 一组 exact host（≤128），不支持通配；拒因九种，最常见的是 `host-not-allowed`，错误消息里带着修复命令。
3. **库不是保险箱**：`secret_store_entries` 明文落盘，值不许走 argv、不许是脱敏占位符、读写用 CAS；迁移走 `configure` → 审 plan → `apply`，落盘前有快照回滚。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md)
- [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md)
- [Automation](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Automation.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Secret references and providers](https://docs.openclaw.ai/gateway/secrets)
- [Secret egress proxy](https://docs.openclaw.ai/gateway/secrets/egress-proxy)

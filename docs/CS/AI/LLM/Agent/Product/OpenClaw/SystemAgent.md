## Introduction

`src/system-agent/` 158 个文件、85 个非测试源文件，是 v2026.12.20 里剩下的最大一块未成册目录。它不是"另一个 agent 运行时"，而是**住在 Gateway 里的一个内置 agent，用聊天的方式做运维**：安装、配模型、接渠道、装插件、改配置、起停 Gateway、建 agent 和团队。

正因为它的工作对象是"系统本身"，这个子系统的体积主要不是对话代码，而是**约束代码**：操作分级、批准哈希、自我扩权防护、配置脱敏、救急通道的四道门。按体量分布能直接看出来——`config-redaction.ts` 37 KB、`setup-inference-*` 共十来个数万字节的文件、`operations-execute.ts` 27 KB、`delegated-change-policy.ts` 5 KB，而"聊天"那部分（`chat-engine.ts` 27 KB、`dialogue.ts` 13 KB）只是入口。

所以这一册的主线不是"它能干什么"，而是**它凭什么被允许干**。

## Mental Model

### Operations Are Data, Approval Is a Hash, Reasoning Is a Precondition

整个子系统围绕三个抽象：

1. **操作（`SystemAgentOperation`）是可枚举的数据结构**，不是自由文本。用户的每句话要么被正则直接映射成某个 kind，要么先由模型产出一个 kind（`kind: "none"` 表示"只是聊天，不动系统"）。
2. **批准针对的是这份数据的哈希**，不是"这轮对话"。`hashSystemAgentOperation` 用 `sha256(stableStringify(operation))`，所以只要操作对象变了一个字段，哈希就变，旧批准立即失效。
3. **推理必须先被验证可用**。系统代理要用模型来判断"用户想干什么"，如果模型路由不可用，它连读操作都不允许执行——这是"先证明能做判断，再允许做改动"。

三者叠起来形成一条固定的处理链：

```
用户消息 → 解析（正则优先）→ 未命中则问模型 → 得到 operation
       → 分级（persistent?）→ 需要则出提案 + 哈希 → 人工批准（必须逐次）
       → 执行（执行前后各过一次策略检查）
```

<div style="text-align: center;">

![](./img/openclaw-system-agent.svg)

</div>

<p style="text-align: center;">图 1. 系统代理的三把锁：上排是入口（同名双身份、正则优先的解析、模型兜底），中间是分级与哈希批准（只认 allow-once，且不许给自己放权），下排是前置条件与救急通道（先验证推理、救急要 YOLO + owner + DM）。</p>

## Two Identities

```ts
export const SYSTEM_AGENT_ID = "openclaw";

export const SYSTEM_AGENT_ROSTER_ENTRIES = [
  { id: SYSTEM_AGENT_ID, kind: "system" },
  { id: "crestodian", kind: "system" },
] as const;
```

两个内置 id：`openclaw`（与产品同名）与 `crestodian`。两者都被登记为保留 id：

```ts
export function isReservedSystemAgentId(agentId: string): boolean {
  return RESERVED_SYSTEM_AGENT_IDS.has(normalizeAgentId(agentId));
}
```

`normalizeAgentId` 这一步不可省——agent id 在路由层是大小写与分隔符不敏感的，所以"保留"必须按归一化后的形态比较，否则 `OpenClaw` / `open-claw` 就能绕过检查抢占内置身份。

保留 id 的实际用途出现在分级规则里：`create-agent` 如果用了保留 id，**不算 persistent 操作**——也就是说这类请求根本不会走到"出提案 + 批准"的路径，而是在更早的地方被判非法。用"不算 persistent"表达"直接不许"，是为了让非法请求不进入审批队列（否则队列里会堆着永远不该被批准的东西）。

## The Operation DSL

### Regex First, Model as Fallback

`parseSystemAgentOperation` 是一串正则，从具体到宽泛：`config set` / `config set-ref` / `config unset` / `config get` / `config schema` / `setup` / `model setup` / `create agent` / `create team` / `gateway start|stop|restart` / `plugin search|install|uninstall` / `connect <channel>` / `open channel wizard` …

```ts
const CONFIG_SET_PREFIX_RE = /^(?:config\s+set|set\s+config)\s+/i;
const CONFIG_SET_REF_PREFIX_RE = /^(?:config\s+set-ref|set\s+secretref|set\s+secret\s+ref)\s+/i;
const CONFIG_UNSET_PREFIX_RE = /^config\s+unset(?=\s|$)/i;
```

每条正则都接受两种语序（`config set` / `set config`），因为用户不会背语法。命中就**不调模型**——这一步的价值是把"确定性可解析的指令"与"需要理解的自然语言"分开：前者零延迟、零成本、零幻觉；后者才进 `dialogue.ts` 与 `chat-engine.ts`。

`config set-ref` 单独成一条，是因为它是**把明文换成引用**的入口，语义必须与 `config set` 严格区分：前者写入 `{source, provider, id}`，后者写入字面量。

### When Parsing Fails, Say "No System Changes" Explicitly

```ts
export function parseSystemAgentOperation(input: string): SystemAgentOperation
```

未命中任何正则时返回 `{ kind: "none", message }`。这个 kind 是整条链的"安全默认值"：它不属于 persistent，不需要批准，执行体什么都不做。**默认不是"尽力猜一个操作"，而是"什么都不改"。**

## Persistent vs Read-only

`isPersistentSystemAgentOperation` 是批准的唯一判据，15 类：

```ts
export function isPersistentSystemAgentOperation(operation: SystemAgentOperation): boolean {
  return (
    operation.kind === "set-default-model" ||
    operation.kind === "config-set" ||
    operation.kind === "config-unset" ||
    operation.kind === "config-set-ref" ||
    operation.kind === "setup" ||
    operation.kind === "plugin-install" ||
    operation.kind === "plugin-activate-artifact" ||
    operation.kind === "template-install" ||
    operation.kind === "plugin-uninstall" ||
    operation.kind === "create-team" ||
    (operation.kind === "create-agent" &&
      !operation.model?.trim() &&
      !isReservedSystemAgentId(operation.agentId)) ||
    operation.kind === "gateway-start" ||
    operation.kind === "gateway-stop" ||
    operation.kind === "gateway-restart"
  );
}
```

三个值得记住的边界：

- **读操作不需要批准**：`status` / `health` / `overview` / `doctor`（不带 fix）/ `config-get` / `config-schema` / `agents` / `models` / `plugin-list` / `audit` / `channel-info` 都不在表里。
- **`create-agent` 带 `model` 时反而"不算 persistent"**——因为带 model 的建 agent 走的是另一条已验证路径（模型已经指定，不需要再"配置推理"），而这里的分级关心的是"是否改变系统级配置语义"。
- **`doctor-fix` 不在表里，但它在救急通道里被明确拒绝**（见后文）。两处分工不同：CLI 里 `doctor-fix` 是本地运维动作，消息通道里它是被禁的。

## Approval Is A Hash

### Proposals Carry Hashes, Approvals Honor Them

```ts
export function hashSystemAgentOperation(operation: SystemAgentOperation): string {
  return sha256Hex(stableStringify(operation));
}
```

`stableStringify` 保证键序不影响结果——否则同一操作在两次序列化里得到不同哈希，批准就永远对不上。

```ts
export function resolvePendingOperatorProposal(
  pending: SystemAgentOperation | null,
  proposalRef: SystemAgentProposalRef,
): SystemAgentOperatorProposal | null {
  const operation = pending ?? proposalRef.operation;
  if (!operation || !isPersistentSystemAgentOperation(operation)) {
    return null;
  }
  const hash = hashSystemAgentOperation(operation);
  if (proposalRef.current && proposalRef.current !== hash) {
    return null;
  }
  return { operation, hash };
}
```

`proposalRef.current` 是客户端拿到的"我以为在处理的那个提案"。不匹配就返回 null——也就是**当操作在等待期间被改动过，批准就作废**，而不是"按最新版本执行"。

### Only allow-once Counts

```ts
export async function resolveOperatorApprovalDecision<T>(params: {
  decision: "allow-once" | "allow-always" | "deny" | null;
  proposalHash: string;
  ...
}): Promise<T | null> {
  const proposal = params.getProposal();
  if (!proposal || proposal.hash !== params.proposalHash) {
    return null;
  }
  if (params.decision !== "allow-once") {
    params.clear();
    return params.denied();
  }
  params.clear();
  return await params.apply(proposal.operation);
}
```

这段是整册最该记住的一处：**`allow-always` 在这里等同于拒绝**。函数签名允许三种决定，但只有 `allow-once` 会执行；`allow-always` 走进 `denied()`，同时清掉提案。

这样设计的后果要讲清楚：它防止了"一次永久授权"被误用（尤其是在多人共用一个 Gateway 时），代价是重复操作要重复批准。想在系统代理上做"长期免批"，唯一正当路径是显式修改 `tools.openclaw.autoApproveChanges`——而那条路径本身又被下一节锁住。

## No Self-Elevation

系统代理可以改配置，但**改"批准策略本身"必须逐次人工批准**，这是整块代码的核心不变量。

```ts
const grant =
  path[0] === "agents"
    ? [
        "agents",
        indexedRoster ? "list" : "entries",
        path[2],
        "tools",
        "openclaw",
        "autoApproveChanges",
      ]
    : ["tools", "openclaw", "autoApproveChanges"];
const overlaps = path
  .slice(0, Math.min(path.length, grant.length))
  .every((part, index) => part === grant[index]);
if (!overlaps) {
  return undefined;
}
```

规则是**前缀重叠即命中**：只要提议的配置路径落在 `tools.openclaw.autoApproveChanges` 或其 per-agent 覆盖（`agents.list[<id>].tools.openclaw.autoApproveChanges`）之下，就必须批准——不仅是"设成 true"，还包括部分路径、数组索引路径。

唯一的例外是**收紧**：

```ts
if (
  path.length === grant.length &&
  operation.kind === "config-set" &&
  operation.value.trim() === "false"
) {
  return undefined;
}
```

精确把该项设成 `false` 不需要额外批准（它只会减少权力）。注意"精确"二字：`value` 必须是 `false` 字面量，`"0"`、`"no"`、`"False "` 都不算——这条判断不接受语义等价。

### The Wording Is Part of the Safety Design

当提议是把该项设成 `true` 时，返回给用户的说明是：

> Approving saves standing authorization for future permitted delegated changes, including changes that can enable Gateway-host code execution.

这句话必须存在：用户点"批准"时，以为自己只是打开一个开关，实际是在授予**未来一系列委托变更的常设授权**，其中包含能在 Gateway 宿主机上执行代码的那些。同理，`config-unset` 的说明会区分"会继承全局默认（可能自动生效）"与"会变成需要逐次批准"：

> This agent will inherit tools.openclaw.autoApproveChanges: true. This supplies standing authorization for future permitted delegated changes…

**approved 之后还要区别对待**：`allow-always` 在上一节是拒绝，但在这里"批准一次把策略设成 true"，其效果就是永久放开后续变更。两个"永久"含义不同，不能混：前者是"这次通信的重复批准"，后者是"系统策略状态的改变"，后者必须由人来显式选择。

## Verified Inference

### Prove the Model Works First

```ts
export async function requireSystemAgentInferenceRoute(
  binding: SystemAgentVerifiedInferenceBinding | undefined,
  stage: ConstructorParameters<typeof SystemAgentInferenceUnavailableError>[0],
  onUnavailable?: (failures: readonly unknown[]) => void,
) {
  ...
  throw new SystemAgentInferenceUnavailableError(
    stage,
    failures,
    binding ? "route-changed" : "setup",
  );
}
```

没有传入 binding 就抛（`reason: "setup"`：还没配好）；binding 在但解析不出路由也抛（`reason: "route-changed"`：配置变了）。这个错误类型带 `stage`（`conversation` / 其它），使调用方能把"在哪一步缺推理"说清楚。

binding 不是单纯的路由对象，它带着**执行指纹**：`createSystemAgentVerifiedInferenceBinding` 会记录路由身份、auth profile store、owner plugin artifacts。`hasCurrentSystemAgentOwnerPluginArtifacts` 在执行前再核对一次——插件被换掉，旧 binding 立刻失效。这防的是"验证过的是 A 插件提供的模型，执行时已经是 B 插件"。

### persistent Operations Get Re-Validated

```ts
await requireSystemAgentInferenceRoute(opts.verifiedInference, "conversation");
const approved = opts.yes === true || !isPersistentSystemAgentOperation(operation);
if (approved && isPersistentSystemAgentOperation(operation)) {
  await requireSystemAgentPersistentApplyInference({ binding: opts.verifiedInference, runtime }, ...);
}
```

为什么 persistent 要单独验：这类操作**可能改掉正在驱动这次对话的推理路由**（比如改默认模型）。如果改完才发现新路由不可用，用户就被留在一个"配错了、而且没有一个能用的 agent 来修"的状态里。所以第二次验证的语义不是"还能不能说话"，而是"改完之后还有人能说话"。

### Runs Also Take a Plugin Lock

当路由要求用插件提供的 runtime（`route.runner === "embedded"` 且 `agentHarnessRuntimeOverride === "openclaw"`）时，`runSystemAgent` 会拿 `plugin-lifecycle-lease` 的租约、读一次配置快照、再核一次 artifacts，然后才在 `withPluginRuntimeRegistryScope` 里跑。三件事都为了同一件事：**执行期间，提供推理的那个插件不会被换掉。**

## Overview Is Live Fact, Not Guesswork

`loadSystemAgentOverview` 产出的对象里有几处值得单独说，因为它们决定了模型"看到的世界"有多准：

```ts
const LOCAL_COMMAND_PROBE_OUTPUT_MAX_CHARS = 16 * 1024;
export async function probeLocalCommand(
  command: string,
  args: string[] = ["--version"],
  opts: { timeoutMs?: number } = {},
): Promise<LocalCommandProbe> {
  const timeoutMs = resolveTimerTimeoutMs(opts.timeoutMs, 1_500);
  ...
```

- **CLI 探测**：`codex` / `claude` / `gemini` 各跑一次 `--version`，1.5 s 超时，`killProcessTree: true`，输出截到 16 KiB，只取第一行。超时不算"没装"（`found: true` + `failure: "error"` + `timedOut: true`），`ENOENT` 才算 `not-found`——这个区分很重要，否则一个卡死的 `claude` 会让系统代理误判"需要重装"。
- **Gateway 探测**：`ws://` → `http://`、`wss://` → `https://`，请求 `/healthz`，**900 ms** 超时。为什么这么短：这是启动路径上的阻塞调用，超时值直接决定 `openclaw` 冷启动的手感。
- **apiKeys 只给布尔**：`{ openai: boolean, anthropic: boolean }`。给模型看的是"有没有"，不是"是什么"——这一条与 Secrets 那册的 redaction 是同一套价值观的两种实现。

## Config Redaction

`config-redaction.ts` 37 KB，全部服务于一个动作：**把配置交给模型看之前，先脱敏**。

它的做法是按 schema hint 路径走，而不是按字段名猜：

```ts
const SENSITIVE_CONFIG_CONTAINER_KEYS = new Set(["env", "headers"]);
```

`env` 与 `headers` 两个容器整体敏感（因为里面是任意键值对，没法逐键判名）；其余路径按 hint 与动态段判定（`isDynamicOwnerIdSegment`、`isKernelPassthroughSegment`、`isSchemaDynamicSegment`）。此外还要处理三类容易漏的形态：

- **argv 模板**：配置里写成命令行模板的字段（`CORE_ARGV_PATHS`），脱敏时要按 `inline` 与 `separate` 两种写法分别处理（`configArgvTemplateFlagKind`），否则 `--api-key sk-...` 与 `--api-key=sk-...` 只有一种会被盖住。
- **SecretRef 三字段**：`CONFIG_SECRET_REF_FIELDS = ["source", "provider", "id"]`——引用本身可以展示（它不是秘密，反而是"这里有个密钥"的证据），但**不完整的引用**（只有 `source` 没有 `id` 之类）要按敏感处理，因为半截引用往往出现在有人手工拼错的配置里。
- **未知动态 owner**：`redactUnknownDynamicOwners` 处理"schema 不认识的动态归属路径"，宁可多盖。

判定"这个值敏感吗"的入口是 `isSystemAgentSensitiveConfigValue(path, value)`；"展示这段路径安全吗"的入口是 `redactSystemAgentConfigPath`。两个函数分开，是因为**路径与值可能各自泄漏**：值泄漏是直接的，路径泄漏是间接的（`channels.discord.token` 这样的路径本身就知道该去哪找什么）。

## The Rescue Path

### Only in the Worst Case Does It Turn On

当 Gateway 起不来、或者配置把正常的 agent 弄坏了，用户还有一条路：在聊天里发 `/openclaw <命令>`。这条路的门比 CLI 严得多：

```ts
const sandboxMode = agent?.sandbox?.mode ?? cfg.agents?.defaults?.sandbox?.mode ?? "off";
if (sandboxMode !== "off") {
  return "OpenClaw rescue is blocked because OpenClaw sandboxing is active. ...";
}
...
if (effective.mode !== "full") {
  return "OpenClaw rescue requires YOLO host posture with sandboxing off.";
}
if (!senderIsOwner) {
  return "OpenClaw rescue only accepts commands from an OpenClaw owner.";
}
if (!isDirectMessage) {
  return "OpenClaw rescue is restricted to owner DMs by default.";
}
```

四道门：**沙箱关闭**、**exec 策略为 `full`**（YOLO 宿主姿态）、**发送者是 owner**、**必须是私聊**。

看似反直觉——为什么救急通道反而要求最宽松的执行姿态？因为它的前提是"Gateway 已经坏了"。在这种状态下，任何需要沙箱或审批基础设施才能完成的操作都不可靠；与其让一条半残的通道给出不确定结果，不如明确要求"这台机器本来就已经是完全信任的执行环境"，否则拒绝服务。**这不是放宽安全，而是承认：救急只能在已经放弃隔离的机器上工作。**

### Pending Approvals Live in Plugin State

```ts
const RESCUE_PENDING_NAMESPACE = "rescue-pending";
const RESCUE_PENDING_MAX_ENTRIES = 1_024;
const RESCUE_PENDING_TTL_MS = 15 * 60_000;
```

`overflowPolicy: "reject-new"`——队列满了拒新请求，不淘汰旧的。这条选择有明确倾向：宁可让新请求失败（用户可重试），也不能让一个旧的、用户已经忘了的提案被后来者挤掉后"意外复活"。

字段白名单是逐 kind 的：

```ts
["set-default-model", { required: ["model"], optional: ["agentId"] }],
["config-set", { required: ["path", "value"] }],
["config-set-ref", { required: ["path", "source", "id"], optional: ["provider"] }],
["setup", { optional: ["workspace", "model"] }],
["plugin-install", { required: ["spec"] }],
["create-agent", { required: ["agentId"], optional: ["name", "purpose", "workspace", "model", "role"] }],
["create-team", { optional: ["coordinatorId", "prefix", "workspaceRoot"] }],
["gateway-start", {}],
["gateway-stop", {}],
["gateway-restart", {}],
```

从存储里读回一个待批准操作时，会按这张表**重建**对象，多余的键丢弃、缺必填的丢弃（`parsePendingOperation` 里先算 `allowed` 集合）。这是"存储不可信"的正确姿势：插件状态是落盘的，可能被旧版本写坏、也可能被手工改过。

### Five Operation Kinds Are Explicitly Refused in Chat

```ts
if (operation.kind === "open-tui") { ... "cannot open the local TUI from a message channel." }
if (operation.kind === "channel-setup") { ... "cannot host the interactive channel setup from a message channel." }
if (operation.kind === "config-unset") { ... "cannot remove configuration settings." }
if (operation.kind === "doctor-fix") { ... "because they can change the inference route powering this session." }
if (operation.kind === "plugin-install") { ... "because plugin install downloads executable code." }
```

每一条都给出替代动作，而不是只说"不行"：

- `open-tui` / `channel-setup`：需要本地交互界面，消息通道给不了 TTY；
- `config-unset`：**删除**配置在远程通道里不被允许（只能设值），这符合"远程只做加法/加法可审计"的取向；
- `doctor-fix`：它会改掉正在驱动这次对话的推理路由——自己把自己说不了话；
- `plugin-install`：要下载并执行代码，默认拒（`rescue` 白名单里保留 `spec` 字段只是为了解析，不代表放行）。

例外与白名单的差异值得注意：`plugin-install` 的**字段**在白名单里，但**执行**默认被拒。字段白名单管"能不能安全地表示"，执行检查管"该不该现在做"，两个问题分开回答。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| system-agent 是另一套 agent runtime | 它是 Gateway 里的内置 agent（id `openclaw`，另有 `crestodian`），复用同一套 model/routing |
| 批准可以"永久允许" | 只执行 `allow-once`；`allow-always` 等同于拒绝并清空提案 |
| 批准针对"这轮对话" | 针对操作的 `sha256(stableStringify(op))`，操作一变哈希即变，旧批准作废 |
| 系统代理能直接打开自己的免批开关 | 任何触及 `tools.openclaw.autoApproveChanges` 的提议都必须人工逐次批准，只有精确设 `false` 例外 |
| 读操作也要批准 | 读（status/health/config-get/…）不在 persistent 表里，不需要批准 |
| 模型先理解、再决定做什么 | 正则先吃确定性命令，未命中才调模型；两者都不命中就是 `kind: "none"`（什么都不改） |
| 救急通道要求更严格的安全姿态 | 相反：要求沙箱关、exec `full`、owner、DM——因为它只在 Gateway 已坏时可用 |
| 救急通道能执行任何操作 | 五类明确拒绝（open-tui / channel-setup / config-unset / doctor-fix / plugin-install） |
| 给模型看的配置是原样的 | 37 KB 的 `config-redaction`：`env`/`headers` 整容器敏感，argv 模板分 inline/separate 处理，半截 SecretRef 也按敏感处理 |
| CLI 探测超时等于没装 | 超时是 `found: true` + `timedOut: true`，只有 `ENOENT` 才是 not-found |

## 读这一册要记住的三件事
1. **改系统之前先证明能判断**：`requireSystemAgentInferenceRoute` 是每次运行的前置条件，persistent 操作还要再验一次（因为它可能改掉驱动对话的路由），binding 带执行指纹与插件 artifacts，插件一换即失效。
2. **批准是哈希、是逐次、是不许自授权**：只认 `allow-once`，哈希不匹配即作废；任何触及 `autoApproveChanges` 的提议都要人来点头，且批准文案会讲清"这是常设授权"。
3. **救急是最坏情况的通道**：要求沙箱关 + exec full + owner + DM，pending 存在插件状态里（1024 条 / 15 min / 拒新），读回时按字段白名单重建，五类操作直接拒绝并给替代动作。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Secrets](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Secrets.md)
- [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Permission modes and delegated setup](https://docs.openclaw.ai/gateway/permission-modes#delegated-setup-and-repair)
- [System agent overview](https://docs.openclaw.ai/gateway/system-agent)

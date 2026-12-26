## Introduction

`src/hooks/` 41 个非测试源文件（共 89 个），是这套系统里唯一一处**允许外部代码在 Gateway 进程内、在固定时刻、被同步等待**的扩展点。它有两种形态，代码上并存：

| 形态 | 注册方式 | 典型代表 |
| :--- | :--- | :--- |
| **内部 hook（进程内）** | `registerInternalHook(eventKey, handler)`，事件 5 族、15 个已知 key | 核心自己注册的会话/网关钩子 |
| **文件式 hook（目录即包）** | 一个目录 + `HOOK.md`（frontmatter 声明 `events`）+ `handler.ts` | `bundled/session-memory`（把会话记忆写盘）、`bundled/command-logger` |

两种形态最终汇到同一个派发函数上，区别只在"谁把 handler 塞进注册表"。所以这一册的主线是：**一个事件、两种来源、一次串行派发，以及一组"不让它变成后门"的约束**。

## Mental Model

### Events Are `type:action`, Keys Can Be a Family or an Action

```ts
export type InternalHookEventType = "command" | "session" | "agent" | "gateway" | "message";
```

已知的 15 个 key 覆盖了系统里所有"值得被外部观察"的时刻：

```
agent:bootstrap
command:new / command:reset / command:stop
gateway:pre-restart / gateway:shutdown / gateway:startup
message:received / message:transcribed / message:preprocessed / message:sent
session:auto-reset / session:compact:before / session:compact:after / session:patch
```

注册时既可以写具体 key（`message:sent`），也可以只写族名（`message`）。派发时**先跑族级、再跑具体级**：

```ts
const specificKey = `${event.type}:${event.action}`;
const allHandlers = [
  ...(handlers.get(event.type) ?? []),
  ...listLegacyPluginInternalHooks(event.type),
  ...(handlers.get(specificKey) ?? []),
  ...listLegacyPluginInternalHooks(specificKey),
];
```

顺序是刻意的：族级 handler 看到的是"这一类事件里发生了一件"，它先跑；具体级 handler 才是"这条消息发出去了"这种精确关心。反过来写的话，族级观察者会看到已经被具体 handler 改过的上下文，观察就不再中立。

### Dispatch Is Serial, Errors Are Isolated

```ts
for (const handler of allHandlers) {
  try {
    await handler(event);
  } catch (err) {
    const message = formatErrorMessage(err);
    log.error(`Hook error [${event.type}:${event.action}]: ${message}`);
  }
}
```

两句话概括：**一个一个 await**、**谁抛错谁自己承担**。

串行的代价是延迟（一个慢 hook 拖住整条链），收益是**顺序可推理**：同一个 `messages: string[]` 上追加内容的两个 hook，谁先谁后是确定的。并行派发会让"消息顺序"取决于 Promise 落定顺序，这在 `message:sent` 这种场景里直接等于不可复现的行为。

错误隔离的边界要说清：单个 handler 抛错**不会**中断后续 handler，也**不会**让上游调用失败——它只进 `hooks` 子系统的 error 日志。这意味着 hook 写错了不会把消息发送搞挂，但也意味着**不能靠 hook 抛错来否决一个动作**。要否决，得在 hook 里去改 `event.context`，而不是 throw。

### Empty Registry Short-Circuits at Zero Cost

```ts
export function hasInternalHookListeners(type: InternalHookEventType, action: string): boolean {
  return (
    (handlers.get(type)?.length ?? 0) + listLegacyPluginInternalHooks(type).length > 0 ||
    (handlers.get(type)?.length ?? 0) > 0 || ...
```

调用点在触发之前先问一句"有人听吗"。热路径（每条消息的 received / preprocessed / sent）不装 hook 时应该**只多一次 Map 查询**，而不是构造事件对象、走一遍 await 链。

### The Registry Is a Process Singleton, but Replaceable Wholesale

```ts
const INTERNAL_HOOK_HANDLERS_KEY = Symbol.for("openclaw.internalHookHandlers");
const handlers = resolveGlobalSingleton<Map<string, InternalHookHandler[]>>(
  INTERNAL_HOOK_HANDLERS_KEY,
  () => new Map<string, InternalHookHandler[]>(),
);
```

用 `Symbol.for` 而不是模块级变量，是因为同一个进程里可能同时存在多个模块实例（不同包路径、不同加载器），它们必须共享同一张表——否则在 A 处注册的 hook 在 B 处触发时找不到。

<div style="text-align: center;">

![](./img/openclaw-hooks.svg)

</div>

<p style="text-align: center;">图 1. hooks 的两条来源与一条派发链：左为内部注册表（族级 → 具体级、串行 await、错误隔离），中为文件式 hook 的发现与加载（frontmatter 声明 events、边界校验、import 缓存破坏），右为 prepare → commit 的整代提交与热重载竞态保护。</p>

## File Hooks: A Directory Is a Package

### Discovery Rules

```ts
const hookMdPath = path.join(params.hookDir, "HOOK.md");
...
const handlerCandidates = ["handler.ts", "handler.js", "index.ts", "index.js"];
```

一个 hook 目录必须有的只有 `HOOK.md`；handler 是四个候选名里第一个**能安全打开**的。注意是"能安全打开"而不是"存在"——`withOpenedRootFileSync` 会做边界检查，候选存在但越界/是硬链接时视为没有。

一个目录既可以是**单个 hook**，也可以是**包**（多个 hook）：

```ts
const packageHooks = readHookPackagePaths(hookDir, source, warn);
if (packageHooks.length === 0) {
  if (!fs.existsSync(path.join(hookDir, "HOOK.md"))) {
    return null;
  }
  ...
```

包形态读 `package.json` 里 `openclaw.hooks`（`MANIFEST_KEY`）数组，每项是该包内的相对路径。于是同一套发现逻辑既能装"一个目录一个 hook"，也能装"一个 npm 包带十个 hook"。

### Paths Must Stay Inside the Package

```ts
function resolveContainedDir(baseDir: string, targetDir: string): string | null {
  const base = path.resolve(baseDir);
  const resolved = path.resolve(baseDir, targetDir);
  if (!isPathInsideWithRealpath(base, resolved, { requireRealpath: true })) {
    return null;
  }
  return resolved;
}
```

`requireRealpath: true` 是关键：`hooks/../../etc` 这种纯字符串检查挡不住符号链接，只有 **realpath 之后再比** 才能确认"这个 hook 真的在包里"。越界时只 warn 并跳过该条（`Ignoring out-of-package hook path`），不 fail 整个包——一个包里有十条 hook、其中一条写错了路径，不该让另外九条一起失效。

### Three Constraints on Metadata Reads

```ts
const HOOK_METADATA_MAX_BYTES = 1024 * 1024;
```

1. **1 MiB 上限**：`HOOK.md` / `package.json` 都被 `readFileDescriptorBoundedSync` 按字节上限读。超限不是截断后继续解析（那会得到一个半截 frontmatter），而是 warn 后当作"这个 hook 没有元数据"。
2. **硬链接按来源拒**：`shouldRejectHardlinkedHookFiles(source)`——同一份文件通过硬链接出现在两个位置时，"这是谁写的"就无法判定；工作区/托管来源要比 bundled 更严。
3. **安装事务目录跳过**：`entry.name.startsWith(INSTALL_TRANSACTION_DIR_PREFIX)` 的目录不进发现。这是安装器的**半成品目录**，扫进去会加载一个正在被写的 hook。

## Loading: Three Phases with Race Protection

### prepare Computes, Never Writes

```ts
export type PreparedInternalHooks = {
  loadedCount: number;
  commit: (options?: { initial?: boolean }) => boolean;
};
```

`prepareInternalHooks` 做完所有 I/O 与 import，把"要注册哪些 (event, handler)"攒在局部数组里，**碰都不碰全局注册表**。`commit()` 才做两件事：先 `resetLoadedInternalHooks()` 把上一代摘掉，再把这批注册进去。

为什么必须分两段？因为加载会失败。如果边加载边注册，中途抛错会留下"半代"——一部分 hook 已生效、一部分没有，而这个状态没有任何地方记录。两段式让失败可以**完全不改现状**。

### Race Protection on the initial Commit

```ts
commit({ initial = false } = {}) {
  if (initial && (previousGeneration !== hookOwner.generation || previousGeneration.committed)) {
    return false;
  }
```

场景：启动期两份配置（或两个调用者）几乎同时发起加载。后完成的那份如果无条件提交，就会把先完成的那份**覆盖掉**——而先完成的那份可能才是当前配置想要的。

`initial` 提交因此带两道检查：**世代还是我读到的那一代**（没被别人提交过）、**那一代还没提交过**。任一不成立就返回 `false`，让调用方知道"这次没生效"，而不是静默覆盖。

### Busting the import Cache

```ts
function buildImportUrl(handlerPath: string, source: HookSource): string {
  const base = pathToFileURL(handlerPath).href;
  if (source === "openclaw-bundled") {
    return base;
  }
  try {
    const { ctimeMs, mtimeMs, size } = fs.statSync(handlerPath);
    return `${base}?t=${mtimeMs}&c=${ctimeMs}&s=${size}`;
  } catch {
    return `${base}?t=${Date.now()}`;
  }
}
```

ESM 的 import 是按 URL 缓存的，同一个路径第二次 import 拿到的还是旧模块。改完 `handler.ts` 再重载时，如果 URL 不变，**跑的还是旧代码**。所以非 bundled 来源一律在 URL 上挂 `mtime + ctime + size` 三元组：任何一个变了 URL 就变，模块重新求值。

bundled 不加，是因为它随版本发布、不会在运行中被改，加参数只会让同一份代码被求值多次（每次多一份模块级状态）。

### Event Declaration Is Mandatory, Unknown Events Only Warn

```ts
const events = entry.metadata?.events ?? [];
if (events.length === 0) {
  throw new Error("Hook has no events defined in metadata");
}

const unknownEvents = events.filter((event) => !isKnownInternalHookEventKey(event));
if (unknownEvents.length > 0) {
  log.warn(`Hook '...' subscribes to event... not emitted by OpenClaw core — likely a typo; ...`);
}
```

两档处理反映了两种不同性质的问题：

- **没声明 events = 配置错误**，加载直接失败（这个 hook 永远不可能被触发，加载它只会浪费）。
- **声明了核心不发的 events = 可能是 typo，也可能是插件自己会发的自定义事件**。核心不能替插件判死，所以只警告并照常注册——`isKnownInternalHookEventKey` 里除了 15 个 key，也接受 5 个族名，正是给"我想听所有 message 事件"这种写法留的口子。

`export` 名来自 `metadata.export`，缺省 `default`，取出来还要过 `resolveFunctionModuleExport` 的类型校验——frontmatter 写错导出名时，报的是"`Handler 'x' is not a function`"，而不是运行到一半才炸。

### Two Failure Modes

```ts
opts?.failureMode?: "atomic" | "best-effort";
```

- 默认 `atomic`：任一 hook 加载失败就整体抛错，**这一代一个都不提交**。适合启动期——配置里写了十个 hook，一个都别半生不熟地生效。
- `best-effort`：失败只记 error 日志，其余照常。适合运行期重载——用户改了一个 hook，不该因为另一个 hook 有问题就全部停摆。

### Loading Workspace Code Leaves a Trace

```ts
if (entry.hook.source === "openclaw-workspace" || entry.hook.source === "openclaw-managed") {
  log.warn(
    `Loading ${entry.hook.source.slice("openclaw-".length)} hook code into the gateway process. Hooks are trusted local code.`,
  );
}
```

这句话是整个 hooks 子系统的**安全边界声明**：workspace / managed 来源的 hook 是**本地可信代码**，它跑在 Gateway 进程里，拥有该进程的全部权限——能读密钥库、能发起网络请求、能改配置。日志里的这句 warn 就是"这次加载把用户代码请进了进程"的审计痕迹。

## Event Context Shape and Redaction

```ts
export function createInternalHookEvent(type, action, sessionKey, context = {}): InternalHookEvent {
  return {
    type,
    action,
    sessionKey,
    context:
      "sessionEntry" in context || "previousSessionEntry" in context
        ? omitHookContextOperatorSources(context)
        : context,
    timestamp: new Date(),
    messages: [],
  };
}
```

`messages: string[]` 是**回写通道**：hook 往这里 push 的字符串，会后继进入 agent 的上下文（这是 `session-memory` 这类 hook 能"给模型留个便条"的方式）。

`omitHookContextOperatorSources` 剥掉 SessionEntry 上的 `operatorSources` 字段。这个字段记录"这次会话变更是谁发起的"，属于**操作者身份信息**；把整个 SessionEntry 交给第三方 hook 时，它不该被顺走。

上下文类型是按事件分化的，因为不同事件该给的字段完全不同：

| 事件 | 上下文要点 |
| :--- | :--- |
| `agent:bootstrap` | `workspaceDir` + `bootstrapFiles`（要注入的文件清单），另有 `sessionId` / `agentId` |
| `gateway:startup` | `cfg` / `deps` / `workspaceDir`——启动早期能拿到的东西很少，这是刻意的 |
| `message:received` | `from` / `content` / `channelId` / `accountId` / `conversationId` / `messageId` / `media` / `mediaStagingPending` |
| `message:transcribed` | 在 enriched body 之上加 `transcript`（语音转写完成） |
| `message:preprocessed` | 在 enriched body 之上加可选 `transcript` / `isGroup` / `groupId` |
| `message:sent` | `to` / `success` / `error` / `isGroup` / `groupId`（发送结果，不是发送意图） |
| `session:patch` | `sessionEntry` + `patch` + `cfg`（这是**唯一能拿到补丁本身**的时刻） |

四个 message 事件排成一条处理带：`received`（原始）→ `transcribed`（有转写）→ `preprocessed`（已整理、即将给模型）→ `sent`（已发出）。要"看原始消息"用第一个，要"看模型将要看到什么"用第三个，要"统计发送成功率"用第四个。

类型守卫用结构判断而不是靠调用方声明：

```ts
export function isAgentBootstrapEvent(event: InternalHookEvent): event is AgentBootstrapHookEvent {
  return (
    hasHookEventContext(event, "agent", "bootstrap") &&
    typeof event.context.workspaceDir === "string" &&
    Array.isArray(event.context.bootstrapFiles)
  );
}
```

族级注册（只听 `agent`）的 handler 会收到所有 agent 事件，所以它必须先收窄再取字段——**字段检查放在守卫里，handler 里就不用写一堆 typeof**。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| hook 抛错会否决动作 | 抛错只进 error 日志，后续 handler 照跑；要否决得改 `context`（如 `message:preprocessed` 里改内容） |
| 派发是并行的 | 逐个 `await`，顺序确定；代价是一个慢 hook 会拖住整条链 |
| 族级与具体级谁先都行 | 先族级（`type`）、后具体级（`type:action`） |
| hook 没声明 events 也能跑 | `events.length === 0` 直接抛错，加载失败 |
| 声明了不存在的 event 会加载失败 | 只 warn（可能是插件自定义事件），仍注册 |
| 改完 handler 重载即生效 | 依赖 `?t=&c=&s=` 破坏 ESM 缓存；bundled 不加（随版本发布） |
| 加载失败会留下"半代" | `prepare` 只算不写，`commit` 才整代替换；atomic 模式下一败全不提交 |
| 启动期并发加载先提交者赢 | `initial` 提交要检查"世代未变且未提交过"，否则返回 `false` |
| 一份 hook 目录只能装一个 hook | 有 `package.json` 的 `openclaw.hooks` 时，一个包可以带多个 hook |
| 路径检查够字符串前缀就行 | 必须 `requireRealpath` 后再比，符号链接才能挡住 |
| 硬链接总能读 | 按来源拒（`shouldRejectHardlinkedHookFiles`），工作区/托管更严 |
| hook 上下文原样给出 | SessionEntry 的 `operatorSources` 被剥掉；元数据读取有 1 MiB 上限 |

## 读这一册要记住的三件事
1. **一个事件、两种来源、一条派发链**：内部 `registerInternalHook` 与文件式作品都汇到 `handlers` Map（`Symbol.for` 单例），派发是"族级 → 具体级、逐个 await、错误隔离"。
2. **加载必须可原子失败**：`prepare` 只做 I/O 与 import，`commit` 整代替换；`initial` 提交带世代检查，防止启动期后完成者覆盖先完成者。
3. **它是进程内的可信代码，所以边界写在加载处**：realpath 之后再比路径、1 MiB 元数据上限、按来源拒硬链接、跳过安装事务目录、加载工作区代码必须 warn "trusted local code"。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- [Skills](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Skills.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Hooks: event catalog](https://docs.openclaw.ai/automation/hooks)
- [Session memory hook](https://docs.openclaw.ai/automation/hooks#session-memory)

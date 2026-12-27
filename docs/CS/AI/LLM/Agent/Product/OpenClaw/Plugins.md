## Introduction

OpenClaw 把「可选能力」一律下沉到插件。理由不是架构洁癖，而是成本：core 里每多一个 tool 定义、每多一段 prompt 片段，都会对**每一次模型请求**按调用征税。所以判断标准很实用——如果某个能力不是每个会话都要用，它就不该待在 core。

这一页覆盖四件在源码里位置不同、但用户会当成一件事的东西：

- **插件系统**（`src/plugins`，1,796 个 `.ts`，其中非测试 969）：两个平面、清单契约、两条激活路径、加载边界；
- **插件状态**（`src/plugin-state`，64 个 `.ts`，非测试 47）：插件数据的持久化底座，与「加载插件代码」相反；
- **Hooks**（`src/hooks`，83 个 `.ts`，非测试 38）：更轻的一套本地扩展点，与插件平行但不共用生命周期；
- **Templates**（旧名 Claws）：把「一个 agent 的完整 setup」打包投递，这是「插件包从哪来」的另一半。

上游是 [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) 的启动与热重载，下游是 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的工具装配——插件贡献的工具最终要经 Runtime 的装配才进模型视野。

<div style="text-align: center;">

![](./img/openclaw-plugins.svg)

</div>

<p style="text-align: center;">图 1. Plugins 全景：左侧是控制面与运行面的分离，中间是两条互不替代的激活路径，右侧是 Templates 的单向投递，底部是 Hooks 的优先级与归并规则。</p>

## Two Planes

插件系统最核心的一句话：**控制面只读元数据，运行面才 import 代码**。

| 平面 | 做什么 | 代价 |
| :--- | :--- | :--- |
| 控制面 | discovery → manifest 解析 → config 校验 → activation 规划 | 读几个 JSON，毫秒级 |
| 运行面 | `import()` 模块 → 执行 `register(api)` → 贡献进 `PluginRegistry` | 真实代码执行，可能抛错、可能卡住 |

这个分离解决了一个真实问题：装了 20 个插件、只用 2 个时，剩下 18 个如果都在启动期 import，启动时间与崩溃面都会被它们绑架。于是「装了什么」和「这次要执行什么」被彻底拆开——控制面对全部插件都跑，运行面只对**这一请求真正需要**的插件跑。

目录结构对应这个切分：`src/plugins` 下 `contracts`（64 文件，非测试 9）是类型契约，`runtime`（103 文件，非测试 58）是运行面实现，`compat`（35 文件，非测试 32）装的是向下兼容层——**这一个子目录的非测试比例最高**，因为它几乎全是运行期要做映射的实代码，而非类型。

### Manifest and Entry

清单文件名固定为 `openclaw.plugin.json`，读取上限 `MAX_PLUGIN_MANIFEST_BYTES = 256 * 1024`（`manifest.ts`），元数据扫描另有一道 `PLUGIN_MANIFEST_METADATA_MAX_BYTES = 256 * 1024`（`manifest-metadata-scan.ts`）。两条同样的限制不是重复，而是两次不同的读：先扫元数据做索引，再完整解析做激活。

校验里有两条硬规则值得记：

- **`configSchema` 必填**。缺失即 `plugin manifest requires configSchema` 失败——没有 schema 就无法在控制面判断配置合法性，也就无法参与激活规划。
- **`id` 不能占用 core 保留名**。保留集合是 `CORE_RESERVED_PLUGIN_IDS`（`manifest.ts`），撞上直接 `reserved by OpenClaw core`。这个集合只有两个，且改动它等于改动一版公共契约。

```ts
// src/plugins/manifest.ts
const CORE_RESERVED_PLUGIN_IDS = new Set(["node-mcp", "openclaw"]);
const MAX_PLUGIN_MANIFEST_BYTES = 256 * 1024;
```

两个保留名各对应一类「用户会以为自己能接管」的东西：`node-mcp` 是节点侧的 MCP 桥（跟 NodeHost 的宿主能力同一条命脉），`openclaw` 是核心自身。它们的共同点是**被其他机制按 id 直接寻址**，一旦允许插件顶名，寻址就会悄悄落到别人的实现上。

入口契约是 `definePluginEntry({ id, name, description, configSchema?, register })`，`register` 是插件唯一的 hook 入口——所有能力贡献都从这一个回调里出来。

插件通过 `@openclaw/plugin-sdk` 的**窄 subpath** 接入：包里有 **58 个 subpath**（`exports` 里没有 `"."`，没有全量入口；逐个数与壳文件字节账在 [PluginSDK](/docs/CS/AI/LLM/Agent/Product/OpenClaw/PluginSDK.md)），形如 `./plugin-entry`、`./core`、`./channel-activity-runtime`、`./provider-http`、`./provider-stream-shared`（`./provider-*` 共十余个）。窄 subpath 的意义是显式边界——插件只能拿到它声明需要的那一小块，**不得反向 import host 内部**（`src/channels`、`src/agents`、`src/plugins`）。

### The Runtime API Is a Proxy

插件拿到的 `api` 句柄不是普通对象，而是 Proxy：每次属性访问都同步复校当前 registry 代际。代际轮换（热重载、卸载、能力租约回收）之后再访问旧 api，会抛 `is no longer active`——`capability-lease.ts`、`http-registry.ts`、`hooks.ts` 里都是这句话。

这个设计把「插件持有过期句柄」从静默错误变成显式异常。好处是热重载不会留下幽灵路由；代价是插件作者必须接受「句柄不是永久有效」，长生命周期对象要在每次使用前确认自己还活着。

为什么必须做成 Proxy 而不是在卸载时回调通知插件？因为通知依赖插件配合：只要有一个插件忘了清 `setInterval`，或者把 `api` 存进了模块级变量，通知就是纸面承诺。Proxy 把校验收回到 host 侧，**插件不配合也拦得住**——代价变成每次属性访问一次查表，这笔开销在插件调用的量级上可以接受。

贡献点规模可以直接数出来：`src/plugins` 里以 `register` 开头的 API 方法 **56 个**（`OpenClawPluginApi` 共 60 个成员）（`registerTool`、`registerChannel`、`registerProvider`、`registerMemoryCapability`、`registerContextEngine`、`registerGatewayMethod`、`registerImageGenerationProvider`、`registerSessionSchedulerJob`……）。这 56 个方法是插件的全部能力面，也是「core 精简」的具体形态——core 只留调度骨架，具体能力靠这些槽位接入。

## Two Activation Paths

激活有两个独立 planner，它们**不是同一件事的两个阶段**，而是两个场景：

| Planner | 时机 | 判定依据 |
| :--- | :--- | :--- |
| `canStartGatewayStartupPlugin` | Gateway 启动 | 按固定优先级序（harness → root → worker → speech → provider → hook → tool…）决定谁随启动加载 runtime |
| `resolveManifestActivationPluginIds` | 运行期每次请求 | 按 trigger 匹配哪些插件「拥有」这个 surface |

两者不共用缓存的根本原因是**输入不同**：启动 planner 手里只有「这台机器装了哪些插件、配置允不允许」，请求 planner 手里还有「这次请求涉及哪个 channel / 哪个 provider / 哪个 tool」。把后者塞进前者，等于启动时就要知道未来所有请求的形状。

请求期 planner 的触发点是**六种**（`activation-planner.ts` 的 `PluginActivationPlannerTrigger`）：`command`、`provider`、`agentHarness`、`channel`、`route`、`capability`。

第六种 `agentHarness` 最容易漏。漏了它的后果是误判：harness 类插件看起来「从不加载」，其实是没在正确的触发点查。这一条是相对旧页的实质修正——旧页只列五种。

除了触发匹配，planner 还要过 owner base policy（`passesManifestOwnerBasePolicy`、`hasExplicitManifestOwnerTrust`、`isBundledManifestOwner`）。所以「manifest 声明了 trigger」不等于「这次会被激活」，还要看来源可信与配置允许。

## Load Boundaries and Trust

几处容易踩的边界：

- **memory 同名槽位只一个生效**：`plugins.slots.memory` 决定谁占记忆槽。这不是「优先级」而是「排他」——两个记忆插件同时生效会产生两套记忆，比不生效更糟。
- **不在 allow 白名单的插件告警**。注意是告警而非拒绝：宽松模式允许用，但每次都会提醒它在白名单外。
- **manifest 与打包物读文件时默认拒硬链**：`rejectHardlinks` 默认为 `true`（`bundle-manifest.ts`），hooks 侧对应的是 `shouldRejectHardlinkedHookFiles`——**仅 bundled 来源豁免**。硬链是逃逸插件根的经典手法：文件看着在根内，实际指向根外。
- **`setup-only` channel 导入被拦**：untrusted 本地插件不能借 setup 阶段把 channel 代码导进来。

这四条边界有个共同点：它们拦的都不是「恶意代码执行」——代码一旦 import 就已在同进程里，再拦没有意义——而是**「不该有的能力入口」**。记忆槽是全局单例、白名单是运维承诺、硬链是路径校验的前提、setup-only 是导入时机。信任模型因此不是一道门，而是**「来源分级 + 能力分级 + 时点分级」**三层，任何单一维度都不足以判定安全。

## Plugin State Persistence

`src/plugin-state/` 处理的是另一半：插件**数据**往哪落。它全部落在共享 state SQLite，写经专用 prepared SQLite worker actor 做同步事务（呼应根 `AGENTS.md` 的「写事务同步、无 await」），读走 prepared-statement 缓存。

表只有两张：

| 表 | 用途 | 关键列 |
| :--- | :--- | :--- |
| `plugin_state_entries` | 结构化键值 | `plugin_id` / `namespace` / `entry_key` / `value_json` / `created_at` / `expires_at`，STRICT |
| `plugin_blob_entries` | 二进制大对象 | 同上骨架 + `metadata_json` / `blob BLOB` |

**「journal」不是第三张表**，而是 `plugin_state_entries` 上的序列 append 约定：cursor 行 + 零填充序列键，一次事务内原子完成「读 cursor → `sequence = max + 1` → 写 cursor upsert 与数据行」。把它当表去找会找不到，把它当约定去读就一切自洽（`plugin-state-store.journal.ts` 的 `preparePluginStateJournalValue`、`registerPluginStateSequencedJournalEntryInDatabase`）。

用「序列键而不是自增 rowid」的原因是不让日志顺序依赖插入时机：自增 id 只能保证单调，重放与分片要的是**由写者决定的序**，所以序得进键。

容量与边界：

| 项 | 值 | 位置 |
| :--- | :--- | :--- |
| 单 namespace 上限 | 8 MiB | `PLUGIN_STATE_NAMESPACE_MAX_BYTES` |
| blob 单条 | 100 MiB | `MAX_PLUGIN_BLOB_BYTES_PER_ENTRY` |
| blob 单插件 | 512 MiB | `MAX_PLUGIN_BLOB_BYTES_PER_PLUGIN` |
| blob 条数 | 50,000 | `MAX_PLUGIN_BLOB_ENTRIES_PER_PLUGIN` |

```ts
// src/plugin-state/plugin-state-store.kernel.ts
export const PLUGIN_STATE_NAMESPACE_MAX_BYTES = 8 * 1024 * 1024;
// src/plugin-state/plugin-blob-store.sqlite.ts
export const MAX_PLUGIN_BLOB_BYTES_PER_ENTRY = 100 * 1024 * 1024;
```

注意 8 MiB 与 100 MiB 差一个数量级以上，这不是随手定的：`plugin_state_entries` 的读是**全量读进内存再 JSON.parse** 的（结构化键值要参与比较与合并），所以必须小；blob 是**流式**读写的（拿出来就是字节），所以可以大。判断一个存储该用哪张表，看的不是数据大小，而是**它要不要在内存里参与计算**。

core 与插件的边界压在 `core:` 前缀上：core 侧 store 的 ownerId 类型是 `core:${string}`，插件侧 store 拒绝以 `core:` 开头的 pluginId（state 与 blob 两条路径都拦）。这个前缀就是「谁能覆盖谁的数据」的分界线。

并发靠 CAS：`comparison` 形如 `1:<scope>:<image>`（scope + 存储值摘要），仅当仍匹配才应用，否则返回 `{status: "conflict", current}`。**冲突不是错误**，调用方要拿 `current` 做重算——把 conflict 当异常抛出去，会把正常的并发写变成故障。

API 演进上有一条明确的前向契约：`createPluginStateKeyedStore` 与其同步/异步变体已 `@deprecated`（阻塞主线程），替代是 `createPluginStateKeyedStoreV2` 与 `api.runtime.state.openKeyedStoreV2`。写新插件时不要再用旧接口，读旧插件时要知道它可能在阻塞主线程。

## Hooks

`src/hooks/` 是**事件驱动钩子框架**，定位是「本地可信代码扩展点」。它和插件平行但更轻：每个 hook 就是一个目录，含 `HOOK.md`（frontmatter 声明 `events` / `export` / `requires` / `os` / `install`）加一个 handler 文件；`install` 支持 `bundled` / `npm` / `git` 三种 kind。

和插件的分工可以这样记：插件贡献的是**能力**（一个新 tool、一个 provider、一个 channel），要在模型视野里出现；hook 响应的是**事件**（一条消息进来、一个 session 被 patch），只在 host 内部时序上插一脚。能力需要声明 schema、参与装配计划；事件不需要，所以它可以轻到「一个目录 + 一个函数」。

### Real Precedence and Merge Rules

`HOOK_SOURCE_PRECEDENCE` 的四个来源与数值（`policy.ts`）：

```ts
// src/hooks/policy.ts
const HOOK_SOURCE_PRECEDENCE: Record<HookSource, number> = {
  "openclaw-bundled": 10,
  "openclaw-plugin": 20,
  "openclaw-managed": 30,
  "openclaw-workspace": 40,
};
```

但「数值大 = 覆盖」这个直觉是**错的**。`resolveHookEntries` 的真实行为是：

1. 按数值升序排序，先到者占住同名槽位；
2. 遇到同名冲突时，只有两种情况会顶替：**后到者是 workspace 且与已有同源**（即 workspace 顶 workspace）；或者**后到者不是 workspace，且来源不同（或后到者是 managed）**；
3. 于是：plugin 能顶 bundled，managed 能顶 plugin 和 bundled，**workspace 永远顶不过任何非 workspace**；
4. 同源同名保留先到者（bundled 之间、plugin 之间互不覆盖）。

第 3 条是这个设计的要点，也在测试里被显式钉住（`prevents workspace hooks from overriding non-workspace hooks`）。含义是：工作区里放一个同名钩子，**不能**用来劫持系统自带的同名钩子——否则「往工作区扔个文件」就成了一条提权路径。

这里能读出数值（10/20/30/40）与规则的错位：数值只用来**定排序**，不直接决定胜负。真正的胜负判据是「后到者是否 workspace」这一个布尔。之所以还要数值，是因为排序决定了谁是「已有」那一方——先到者被顶替，才能保证同源内先到者胜。

### Enablement and Loading

- **workspace 钩子默认关闭**，必须 `enabled: true`；`openclaw-plugin` 来源直接 `enabled: true`；config 里显式 `false` 一律优先。关闭原因会带标签（`disabled in config` / `workspace hook (disabled by default)`），便于排障时区分「你没开」和「系统不让你开」。
- **边界检查**：handler 路径必须落在 hook root 内，用 `isPathInsideWithRealpath` + `requireRealpath: true` 判定——先解真身再判包含，软链绕不出去。
- **原子加载**：整代 generation 同步 reset + register，保证事件看到的是「完整一代」而非半完成状态。
- **派发容错**：按注册序执行，单个 handler 抛错只 catch + log，不阻断同批其余。
- **无硬链**：非 bundled 来源拒绝硬链 handler 文件。

事件类型覆盖 `command:new`、`session:patch`、`gateway:startup`、`agent:bootstrap`、`message:received/sent/enriched/transcribed/preprocessed` 等；未知 core 事件名会告警提示拼写——这条告警很值钱，typo 的钩子会**静默不触发**，没有告警就只能靠猜。

## Templates (Formerly Claws)

这一节是相对旧页改动最大的地方：**「Claw」在现基线里已经改名 Template，并且生命周期从「可管理的安装物」退成了「一次性投递」**。

### Package Format

- 清单文件是 **`CLAW.md`**（YAML frontmatter），文件名沿用旧名；
- `package.json` 里要声明 `openclaw.template` 为一个安全的包内相对路径，且文件名必须是 `CLAW.md`（例如 `CLAW.md` 或 `nested/CLAW.md`）；本地项目命令要求根目录有 `CLAW.md`；
- **过时的 `openclaw.claw` 选择器与 JSON 清单被拒绝**，下载的归档里同样拒；
- `CLAW.md` 与 `package.json` 必须是合法 UTF-8；编码错误会在创建 agent 之前就拒掉。

「列名改了、文件名没改」是刻意的：`CLAW.md` 是**包作者**写的东西，改名会打断所有已发布包；数据库列名是**内部实现**，改名没有外部成本。所以迁移只动了后者。

### Plan and Apply

- `templates.add.plan` 产出计划与 `planIntegrity`（plan 的摘要）；
- `templates.add.apply` 必须带同一个 `planIntegrity`，**预览与落地之间项目变了就要重新审**；
- 来源有两种：`{ kind: "local", path: "/absolute/project" }` 与 `{ kind: "upload", archiveBase64 }`。本地路径是**Gateway 主机上的目录**，不是调用方机器的路径，也不是浏览器上传；
- 依赖安装要显式确认：在线插件安装需要 `--accept-capabilities`，依赖信任告警还需要 `--acknowledge-clawhub-risk`。

Control UI 的归档导入有三道尺寸限制：**压缩 1 MiB、解压 8 MiB、4,096 个归档条目**，不安全路径、链接、畸形归档在安装前拒绝。

三道限制各守一类攻击：压缩 1 MiB 守传输，解压 8 MiB 守内存放大（zip bomb），4,096 条目守 inode 与解压耗时。只守第一道是最常见的错误——压缩包小不代表解压后小。

### Add Is One-Way

这是最需要记住的一条：

- Add **创建一个普通 agent** 并安装其依赖，不产生「已安装模板」这种可管理对象；
- 因此**没有** Template 的 status / update / remove / export 命令；想用新版本就再 Add 一次，会**再创建一个 agent**；
- 早期「installed-Template 生命周期」登记过的 agent 可以 release 成普通 agent（`docs/cli/templates.md#agents-from-the-earlier-lifecycle`）。

旧页里那套「diff 出 add/change/remove → 反向级联回滚 → 降级为部分完成交给 doctor」的描述，对应的是**旧生命周期**，现基线不再成立。

这条设计选择是「模板即脚手架」而非「模板即软件包」：脚手架生成完就该消失，剩下的东西归你，升级是你的决定而不是系统的义务。代价是没有一键升级，收益是没有「升级把 agent 改坏」这一类故障。

### Toggle and Data Plane

- Templates **默认开启**，不需要 Labs；历史开关 `gateway.controlUi.experimental.templates` 成了高级 opt-out：显式 `false` 升级后仍关闭，置 `true` 或删掉才恢复。「授权与检查本地包」不受这个开关影响。
- 数据面上，state schema **v36** 做了一次整组改名：`claw_installs → template_installs`、`claw_workspace_files → template_workspace_files`、`claw_package_refs → template_package_refs`、`claw_cron_refs → template_cron_refs`、`claw_mcp_server_refs → template_mcp_server_refs`，并把 `claw_name`/`claw_version` 列改成 `template_name`/`template_version`。这解释了为什么现在全库 grep `claw_installs` 只剩迁移代码里的旧名。

### What a Template Carries

带：启动指令原文、`scripts/`、可移植的 workspace skills（含附属文件）、已发布依赖的精确版本、活跃且可移植的定时任务完整指令、可移植 MCP 连接（端点/命令、参数、工具过滤、超时）。

不带：对话、记忆、`USER.md`、隐藏文件、普通项目文件、`HEARTBEAT.md`（导入它会另起一次检查）。**凭证只带环境变量名与 HTTP 头名，绝不带值**。

有损的地方会告警而不是静默：二进制文件被省略、无精确版本的包、远程 HTTP（非 HTTPS）连接、带 active hours / idle-only / 空 scratch 检查 / 单任务工具上限 / 自定义延迟的 routine、以及继承 profile 而无法枚举的额外工具。

「带名字不带值」这条边界值得单独强调：模板的目的是让别人在他机器上重建同样的结构，而凭证是**身份**不是**结构**。把值打进包，等于把发布者的一次性授权复制到所有人手里。

## Corrections

| 旧页断言 | 现基线（v2026.12.20） |
| :--- | :--- |
| 「Claw 是插件包生命周期：install / update / rollback / 降级给 doctor」 | 已改名 **Template**，Add **单向**：无 status/update/remove/export，再 Add 等于再建一个 agent；旧生命周期仅剩 release 通道 |
| 「激活 trigger：command / provider / channel / route / capability（5 种）」 | **6 种**，含 `agentHarness` |
| 「高优先级覆盖同名钩子（workspace 最高）」 | workspace **顶不过**任何非 workspace；四个来源的归并规则见上表 |
| 「插件状态值上限 1 MiB」 | 逐条未找到该常量；实际是单 namespace 8 MiB、blob 单条 100 MiB / 单插件 512 MiB / 5 万条 |
| 「插件 id 不能与 core 保留 id 冲突」（未列举） | 保留集合确切为 `["node-mcp", "openclaw"]` |
| 「ClawHub 整-Claw 安装尚未上线」 | Template 发布与检索已走 ClawHub（`ClawHub → Templates`），`openclaw templates add @publisher/slug` 可用 |
| 「`src/plugins` 1,585 个文件」 | 实际 **1,796 个 `.ts`**（非测试 969），旧数是更早基线的快照 |
| 「`src/hooks` 63 个文件」 | 实际 **83 个 `.ts`**（非测试 38）；`src/plugin-state` 同理是 64（非测试 47），旧页 45 |

## 读这一册要记住的三件事

1. **控制面读元数据、运行面才 import**。启动期「装了 20 个插件」不等于「要执行 20 个插件」；两条激活路径（启动 planner / 请求 planner）分工不同，请求 planner 的 trigger 有六种，别漏 `agentHarness`。
2. **钩子的数值只排序，不决定胜负**。`HOOK_SOURCE_PRECEDENCE` 是 10/20/30/40，但 workspace 永远顶不过非 workspace——工作区扔同名文件不是提权路径。
3. **Template 是脚手架，不是软件包**。`CLAW.md` 是输入格式，Add 单向生成一个普通 agent，没有 update/remove；凭证只带名字不带值。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) / [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) / [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## References

- [ClawHub 官方文档](https://docs.openclaw.ai/clawhub)
- [openclaw/clawhub 仓库](https://github.com/openclaw/clawhub)
- [Claude Agent Skills（插件式能力扩展的对照设计）](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
- [Model Context Protocol 规范（插件贡献工具与 server 的上游协议）](https://modelcontextprotocol.io/specification)
- [Node.js `vm.Module` / SyntheticModule（运行面隔离的基础设施）](https://nodejs.org/api/vm.html)
- [SQLite STRICT 表（`plugin_state_entries` 的声明方式）](https://sqlite.org/stricttables.html)
- [SQLite WAL 与并发写（state 库的写事务前提）](https://sqlite.org/wal.html)
- [JSON Schema（`configSchema` 必填所依赖的规范）](https://json-schema.org/specification)
- [CommonJS / ESM `exports` 字段（窄 subpath 的机制）](https://nodejs.org/api/packages.html#subpath-exports)

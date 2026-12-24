## Introduction

本分册专门拆解 `HarnessAgent` 的内部架构——它如何把工作区、文件系统、沙箱、记忆、技能、子 Agent、会话日志等工程能力**装配**进一个 `ReActAgent`。所有事实核对自本地 `v2.0.5` 源码树（`agentscope-harness/src/main/java/io/agentscope/harness/agent/HarnessAgent.java`，2919 行；`HarnessAgentBuilderSupport.java`，920 行；`middleware/` 下 20 个文件）。`v2.0.4` 对应文件 2971 行，本轮逐项比对过 `build()` 的 21 步、17 个 `disableXxx()` 与中间件条件，**两版机制一致**，差异只在注释与局部重构。

类注释自己列了它比内层多出的八项能力，可以当作本册目录：工作区上下文加载（`AGENTS.md` / `MEMORY.md` / `KNOWLEDGE.md`）、可插拔文件系统后端、子 Agent 编排（`task` / `task_output` 一族，同步 + 后台）、技能加载与自学习、压缩前的记忆冲刷与消息卸载、工作区 `tools.json`（MCP + allow/deny）、plan mode、上下文溢出紧急压缩。同一段注释还声明：**`HarnessAgent` 在调用之间无状态，可以当单例服务多用户多会话**；同一 `(userId, sessionId)` 的调用自动串行，不同会话并行。

本分册与 [智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md) 互补：后者讲 `Agent` 接口与 `ReActAgent` 的**调用方式**（Builder 参数、生命周期、结构化输出、`AgentRun`、中断、HITL、模型容错），本册只讲 harness 层的**装配层**——`HarnessAgent` 不是 `ReActAgent` 的子类，而是它的装饰器包装，本册不重复接口与生命周期。

先给一张全景当目录用。harness 的每个能力都要走完同一条五站链，**任何一站缺了，表现都是"配了但没生效"**——这是本册后面所有细节的归因框架：

<div style="text-align: center;">

![](./img/harness-capability-paths.svg)

</div>

<p style="text-align: center;">图 1. 三个能力从声明到生效 · 各自挂在哪一层：横向五站是 Builder 字段 → build() 装配 → 注册的工具 → 中间件钩子 → 运行期载体；三条纵向泳道取记忆 / 技能 / 沙箱三个最容易被配错的能力做样例，底部三行是三条通用装配纪律。</p>

读这张图只需记住三件事：**中间件的 append 顺序就是洋葱层序**（越外层越先看到事件）、**所有注册都发生在 `ToolFilter` 之前**（所以 allow 收窄得了"目录化"工具面、剔不掉平台编排工具）、**`disableXxx` 只关一条链**（关掉中间件不等于关掉工具，两处条件都要看）。

## Assembly

本节讲"东西是怎么被装进去的"：先看装饰器结构，再看 `build()` 的 21 步，最后是它产出的两张清单（中间件层、工具面）。

### The Delegation Shape

`HarnessAgent implements Agent, AutoCloseable`，**不继承 `ReActAgent`**，而是**装饰器 / 委托包装**：内部持有 `ReActAgent delegate`，所有 `call / stream / observe / interrupt` 都转发给它，在转发前注入 harness 运行时上下文：

```java
public class HarnessAgent implements Agent, AutoCloseable {

    private static final Logger log = LoggerFactory.getLogger(HarnessAgent.class);

    private final ReActAgent delegate;
    private final WorkspaceManager workspaceManager;
    private final BiFunction<String, String, WorkspaceManager> workspaceFactory;
    private final WorkspaceIndex ownedWorkspaceIndex;
    private final SandboxContext defaultSandboxContext;
    private final CompactionMiddleware compactionHook;
    private final SandboxLifecycleMiddleware sandboxLifecycleMw;
```

构造器继续往下收 `skillRepositories` / `planModeManager` / 自学习四件套（`skillPromoter` / `skillUsageStore` / `skillCurator` / `skillAuditLog`）/ `memoryConfig` / 子代理中间件 / `DistributedStore` / `WorkspacePathNormalizer` / 自己持有的 `Toolkit`。按职责归类：

- **执行体**：`ReActAgent delegate`
- **工作区 / 文件系统**：`WorkspaceManager`、`WorkspaceIndex`、`WorkspacePathNormalizer`、沙箱 `SandboxContext`、`BiFunction<String,String,WorkspaceManager> workspaceFactory`（baked-context 闭包）
- **技能 / 自学习**：`List<AgentSkillRepository>`、`PlanModeManager`、`SkillPromoter`、`SkillUsageStore`、`SkillCurator`、`SkillAuditLog`
- **记忆 / 协作**：`MemoryConfig`、子代理中间件 `Object subagentMiddleware`（实为 `SubagentsMiddleware` / `DynamicSubagentsMiddleware` 之一）
- **分布式 / 路由**：`DistributedStore`、`Toolkit ownedMcpToolkit`（**它持有 MCP 客户端，`close()` 时要关**）

**与 `ReActAgent` 的迁移关系**：`HarnessAgent.Builder.fromAgent(ReActAgent)` 把 vanilla agent 的可观察配置搬过来，实际搬的比「几个字段」多：

| 分组 | 继承内容 |
| :--- | :--- |
| 身份与模型 | `name` / `description` / `sysPrompt` / `model` / `maxIters` / `generateOptions` |
| 工具 | `toolkit`（**深拷贝一份**，不与源 agent 共享实例） |
| 持久化 | `stateStore`、`defaultSessionId` |
| 模型容错 | `maxRetries`、`fallbackModel`、`failoverListener` |
| 循环与执行 | `stopOnReject`、`modelExecutionConfig`、`toolExecutionConfig`、`toolExecutionContext` |
| 行为开关 | `enablePendingToolRecovery(...)`、`checkRunning(...)` |
| 权限 | `permissionContext`（**同一实例**，带着源 agent 上注册过的规则） |
| 扩展链 | `middlewares`（过滤后）、`hooks` |

两处过滤 / 告诫必须知道：

1. `filterCopyableMiddlewares` 排除**两类**中间件——`HarnessRuntimeMiddleware`（框架自有，会在新 build 里按场景重新装配）与 `GracefulShutdownMiddleware`（它绑的是**旧 agent** 的关闭生命周期，搬过来就挂错对象）。注意后者是 core 包里的类，不在 harness 的中间件目录内，光扫 `HarnessRuntimeMiddleware` 会漏掉。
2. 方法注释里写得很直白：**fromAgent 之后建出来的 `HarnessAgent` 与源 agent 行为并不等价**——harness 会额外装工作区投影、agent 追踪、默认技能 / 子代理中间件；而且 `session` 若留空，会从内存默认变成 `~/.agentscope/state/<agentId>/` 下的 `JsonFileAgentStateStore`，**落盘布局跟着变**。

### Builder Assembly Chain

`HarnessAgent.Builder` 内嵌 `private final ReActAgent.Builder inner = ReActAgent.builder()`——**委托构造**：所有 forwarder setter 同时写给 `inner` 与本地 mirror 字段（`name`、`toolkit`、`model`、`maxIters`、`middlewares` 等），harness 专属字段（`workspace`、`memoryConfig`、`skillRepositories`、`planModeEnabled`、`subagentDeclarations` …）只存在于 Builder 自身，供 `HarnessAgentBuilderSupport` 的静态 helper 读取（避免跨包访问 `ReActAgent.Builder` 内部）。

Builder 暴露 **17 个 `disableXxx()` 开关**，把能力做成可插拔裁剪：`disableFilesystemTools`、`disableShellTool`、`disableWebTools`、`disableMemoryTools`、`disableMemoryHooks`、`disableTranscript`、`disableSessionPersistence`、`disableWorkspaceContext`、`disableAtPathExpansion`、`disableSubagents`、`disableDynamicSubagents`、`disableDynamicSkills`、`disableDefaultWorkspaceSkills`、`disableToolsConfig`、`disableCompaction`、`disableToolResultEviction`，以及一个**名不副实**的：

> `disableSkills(String... skillNames)` 不是「关掉技能」的总闸，它只是 `skillFilter = SkillFilter.except(skillNames)`——**按名字拉黑若干技能**。想整体关掉技能，要么不给它任何技能仓库（`orderedSkillRepos` 为空则整块跳过），要么在 `tools.json` 里 deny 掉相应工具。

`build()` 的装配顺序（核对自源码，六段）：

```java
public HarnessAgent build() {
    // Toolkit deep-copy: each agent gets its own toolkit so harness-registered tools and
    // user-registered tools never bleed across builds.
    Toolkit agentToolkit = this.toolkit.copy();

    // ---- Validation ----
    int specCount = 0;
    if (sandboxFilesystemSpec != null) specCount++;
    if (remoteFilesystemSpec != null) specCount++;
    if (localFilesystemSpec != null) specCount++;
    if (specCount > 1) {
        throw new IllegalStateException(
                "At most one of sandboxFilesystemSpec, remoteFilesystemSpec,"
                        + " localFilesystemSpec may be configured");
    }
```

**① 前置校验与解析**

1. **Toolkit 深拷贝**：`agentToolkit = this.toolkit.copy()`——每个 agent 实例独立 toolkit，harness 注册工具与用户工具**不跨 build 泄漏**。
2. **校验**：filesystem spec 互斥（`sandboxFilesystemSpec` / `remoteFilesystemSpec` / `localFilesystemSpec` 至多一个，且 `abstractFilesystem()` 作为逃生口与它们互斥）。
3. **解析 workspace / agentId**：workspace 解析序 `agentscope.workspace` 系统属性 > `AGENTSCOPE_WORKSPACE` 环境变量 > `${user.dir}/.agentscope/workspace`；`agentId` 缺省回退 `name` → 字面量 `"ReActAgent"`。
4. **DistributedStore 自动接线**：优先级 `explicit builder > distributedStore > workspace defaults`，注入 `stateStore`、remote/sandbox filesystem 的 store、`messageBus`、`asyncToolRegistry`、sandbox snapshot / execution guard。
5. **PeriodicGate**：分布式用 `StoreBackedPeriodicGate`，本地用 `LocalPeriodicGate`（记忆冲刷 / 策展的节拍器）。
6. **默认 stateStore**：仅当 `effectiveSession == null` 时 `new JsonFileAgentStateStore(defaultStateDir(agentId))`，根 `~/.agentscope/state/<agentId>/`（**独立于 workspace**）；基目录可用 `agentscope.state.home` 系统属性整体挪走（注释说是给测试 / CI 用的）。
7. **fail-fast**：`remoteFilesystemSpec != null` 且 effective store 是本地实现（`JsonFileAgentStateStore` / `InMemoryAgentStateStore`）时抛 `IllegalStateException`，提示改用 `RedisAgentStateStore` 之类或 `.distributedStore(...)`。
8. **IsolationScope → NamespaceFactory**：filesystem 隔离范围（USER / SESSION / AGENT）转成命名空间工厂，决定 per-(user,session) 的存储与文件前缀。
9. **解析 filesystem**：`HarnessAgentBuilderSupport.resolveFilesystem(...)`；多路由时再包 `CompositeFilesystem`。

**② 工作区与默认总线**

10. **Sandbox 集成**：sandbox 模式下装 `SandboxBackedFilesystem` / `RoutedSandboxFilesystem` + `SandboxManager` + `SandboxLifecycleMiddleware`（按调用生命周期 acquire / release）。用本地 store 跑沙箱会打一条 warn：**沙箱状态过不了 JVM 重启、跨不了副本**。
11. **WorkspaceManager**：`new WorkspaceManager(resolvedWorkspace, filesystem, workspaceIndex, nsFactory)`，紧接着 `validate()`。
12. **baked-context 闭包** `workspaceFactoryFn`：为给定 `(uid, sid)` 建 `BakedContextFilesystem`（基于 `buildBakedRuntimeContext`）并包成新的 `WorkspaceManager`——子代理 / per-call 视图隔离的落点。
13. **MessageBus / AsyncToolRegistry 默认**：未显式配置时落到同一个 filesystem 上的 `WorkspaceMessageBus`（前缀 `.agentscope/bus`）/ `WorkspaceAsyncToolRegistry`（`.agentscope/bus/async-tools`）。

**③ 中间件按固定顺序 append**（清单见下节）

14. **顺序 append 17 层中间件**，条件各自独立，见中间件表。

**④ 工具注册**

15. **内置工具注册**（受各 `disableXxx` 条件控制，见工具表）。
16. **Plan mode**：`PlanModeManager` + `plan_enter` / `plan_write` / `plan_exit` 三工具 + `PlanModeMiddleware`（只读判定回调 `t.isReadOnly()`，`planExtraAllowed` 决定是否额外放行 `execute`）。
17. **tools.json**：`ToolsConfigLoader.load(wsManager)`（或 builder 覆盖）→ `McpServerRegistrar.register(...)` 把 MCP server 的工具注册进 toolkit。

**⑤ 技能组装与最终过滤**

18. **Skills**：`composeSkillRepositories` 合并仓库 → 启用 `skill_manage` 时把只读的默认 `WorkspaceSkillRepository` **替换成可写仓库**（`skill_manage` 要落盘），再挂 `SkillManageTool` / `ProposeSkillTool` + `SkillUsageMiddleware` / 可选 `SkillCuratorMiddleware`。
19. **`HarnessSkillMiddleware`**：有仓库时挂上（`disableDynamicSkills` 决定 frozen 还是动态）；挂完立刻 `inner.dynamicSkillsEnabled(false)`——**技能装载权归 harness，core 自带的动态技能路径关掉**。
20. **`ToolFilter.apply(agentToolkit, resolvedToolsConfig)`**：整条链上**唯一一次** allow/deny 过滤，排在所有注册（含 MCP、技能、子代理、团队、异步等待工具）之后。这就是「平台工具豁免」存在的理由：过滤发生在全量注册完成后，只能靠白名单把编排类工具保住。

**⑥ 落地**

21. **Build inner + 装饰器组装**：`inner.toolkit(agentToolkit)` → `ReActAgent delegate = inner.build()` → `new HarnessAgent(delegate, ...)`。

最后一步的原文很能说明「装饰器」这层关系：内层 agent 建好之后才被塞进 `HarnessAgent` 的构造器，构造器收的就是前面二十步攒下的组件：

```java
// ---- Build inner ReActAgent ----
inner.toolkit(agentToolkit);
ReActAgent delegate = inner.build();

return new HarnessAgent(
        delegate,
        wsManager,
        workspaceFactoryFn,
        workspaceIndex,
        defaultSandboxContext,
        compactionHook,
        sandboxLifecycleMw,
        orderedSkillRepos,
        planModeManager,
        pendingSkillPromoter,
        pendingSkillUsageStore,
        pendingSkillCurator,
        pendingSkillAuditLog,
        memoryConfig,
        capturedSubagentMw,
        distributedStore,
        pathNormalizer,
        agentToolkit);
```

### The Middleware Stack

harness 自带中间件统一实现标记接口 **`HarnessRuntimeMiddleware extends MiddlewareBase`**（`HarnessRuntimeMiddleware.java`，javadoc 明确「framework-owned，不应被 `fromAgent()` 复制」）。目录下 20 个文件里 **18 个是 `MiddlewareBase` 实现**（另 1 个标记接口、1 个数据类 `SubagentEntry`），下表按 `build()` 的 append 先后列出 17 行——序号 12 那格里的 `SubagentsMiddleware` / `DynamicSubagentsMiddleware` 互替占同一层，故实现数仍是 18（洋葱层序，外 → 内）：

| 顺序 | 中间件 | 触发条件（源码原文精确化） | 职责 |
| :--- | :--- | :--- | :--- |
| 1 | `SandboxLifecycleMiddleware` | sandbox 模式装配了它 | 每次 call / stream 用 `Mono.using` / `Flux.using` acquire / release 沙箱 |
| 2 | `AgentTraceMiddleware` | `agentTracingLogEnabled`（默认 true） | agent 追踪日志 |
| 3 | `WorkspaceContextMiddleware` | `!disableWorkspaceContext` | `onSystemPrompt` 注入工作区上下文（session / `AGENTS.md` / `MEMORY.md` / 知识）；构造时拿到 `name`（缺省 `"ReActAgent"`）、`environmentMemory`、`maxContextTokens`、`disableMemoryTools`、`disableMemoryHooks` |
| 4 | `AtPathExpansionMiddleware` | `!disableAtPathExpansion` | 把 `@path` 引用展开为实际文件内容 |
| 5 | `TranscriptMiddleware` | `!disableTranscript` | 持久化会话历史；store 未指定时按 filesystem 有无选 `ObjectStoreTranscriptStore` 或 `FilesystemTranscriptStore(.agentscope/transcripts)` |
| 6 | `MemoryFlushMiddleware` | `memoryModel != null && !disableMemoryHooks` | 记忆冲刷（`flushTrigger`、`isolationScope`、`periodicGate`） |
| 7 | `MemoryMaintenanceMiddleware` | 同上 | 记忆合并 / 保留（consolidator、日账与 session 保留天数、最小间隔） |
| 8 | `CompactionMiddleware` | `!disableCompaction && compactionConfig != null && 解析出的 compactionModel != null` | 上下文压缩（同时是溢出恢复的抓手，见下节） |
| 9 | `ToolResultEvictionMiddleware` | `!disableToolResultEviction && toolResultEvictionConfig != null` | 工具结果淘汰（控制上下文体积） |
| 10 | `InboxMiddleware` | `messageBus != null` | 基于消息总线的收件箱（**容量写死 100**，带 `asyncToolRegistry`） |
| 11 | `TeamsMiddleware` | `teamsModeClient != null && teamsModeContext != null` | 团队角色裁剪 `team` 工具 + 控制面 TeamEvent 绑定；有总线时 `wireMessageBus` |
| 12 | `SubagentsMiddleware` / `DynamicSubagentsMiddleware` | `!leafSubagent && !disableSubagents && model != null`；**动态分支另需** `filesystem != null && !disableDynamicSubagents` | 静态 / 动态子代理（静态来自声明与 custom factories；动态扫工作区 `subagents/*.md`；注入 `agent_spawn` / `agent_send` / `agent_list` / `agent_generate` 与 `task_output` / `task_cancel` / `task_list`） |
| 13 | `AsyncToolMiddleware` | `messageBus != null && asyncToolTimeout != null` | 异步工具执行 |
| 14 | `PlanModeMiddleware` | `planModeEnabled` | 只读设计阶段闸门 |
| 15 | `SkillUsageMiddleware` | `skillManageToolEnabled && filesystem != null` | 技能使用统计 |
| 16 | `SkillCuratorMiddleware` | 上面成立且 `skillCuratorEnabled` | 技能策展（状态机 / 伞合并），与 15 在**同一个 if 块里嵌套** |
| 17 | `HarnessSkillMiddleware` | `!orderedSkillRepos.isEmpty()` | 技能合并 / 过滤 / 物化 / 沙箱投影（详见 [技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md)） |

> 注意两点。其一，core 的 `ReActAgent` 自带 5 个 hook 中间件（onReasoning / onActing / …）；harness 这 18 个 `HarnessRuntimeMiddleware` 是**叠加在其上**的工程能力层，全部由 build() 框架装配，用户无需手动挂。其二，表中「触发条件」里的 config 判空不是啰嗦——`disableCompaction` 只是第一道门，**没给 `CompactionConfig` 时压缩层根本不会出现**，溢出恢复也就无从触发。

### The Built-in Tool Set

build() 直接 `registerTool(...)` / `registerAgentTool(...)`，或经中间件 `getTools()` 再登记。下表按领域分组，并给出**模型实际看到的工具名**——`tools.json` 的 allow / deny、平台白名单、日志检索用的都是这一列，不是类名：

| 领域 | 类 | 工具名 | 注册条件 |
| :--- | :--- | :--- | :--- |
| 记忆 | `MemorySearchTool` / `MemoryGetTool` / `MemorySaveTool` / `SessionSearchTool` | `memory_search`、`memory_get`、`memory_save`、`session_search` / `session_list` / `session_history` | `!disableMemoryTools` |
| 文件系统 | `FilesystemTool`（带 `WorkspacePathNormalizer` 围栏） | `read_file`、`write_file`、`edit_file`、`grep_files`、`glob_files`、`list_files` | `!disableFilesystemTools` |
| 交付 | `ArtifactDeliveryTool` | `deliver_artifact` | `artifactDeliveryTarget != null && !disableFilesystemTools` |
| 执行 | `ShellExecuteTool` | `execute` | `!disableShellTool && filesystem instanceof AbstractSandboxFilesystem` |
| Web | `WebTools.WebFetchTool` / `WebTools.WebSearchTool` | `web_fetch`、`web_search` | `!disableWebTools`（有注入的 http client 则复用它） |
| 计划 | `PlanModeTools.PlanEnterTool` / `PlanWriteTool` / `PlanExitTool` | `plan_enter`、`plan_write`、`plan_exit` | `planModeEnabled` |
| 技能自学习 | `SkillManageTool` / `ProposeSkillTool`（走 `registerAgentTool`） | `skill_manage`、`propose_skill` | `skillManageToolEnabled && filesystem != null` |
| 协作-子代理 | `AgentSpawnTool` + `TaskTool`（+ `AgentGenerateTool`） | `agent_spawn`、`agent_send`、`agent_list`、`agent_generate`、`task_output`、`task_cancel`、`task_list` | `!leafSubagent && !disableSubagents && model != null` |
| 协作-团队 | `TeamTool`（一个类挂一族 `@Tool` 方法） | `team`、`listTasks`、`claimTask`、`completeTask`、`sendMessage`、`spawnMember`、`submitPlan` 等 19 个 | `teamsModeClient && teamsModeContext` |
| 协作-异步 | `WaitAsyncResultsTool` | `wait_async_results` | `messageBus != null`（找到子代理中间件时顺带接上 task repository） |

`HarnessPlatformTools`（`tools/HarnessPlatformTools.java`）是**平台工具名白名单集合**而非注册点，共 37 个名字，四组：团队（`team` + 18 个动作名）、子代理（`agent_*` 4 个与 `sessions_*` 5 个别名）、后台任务（`task_output` / `task_cancel` / `task_list` / `wait_async_results`）、计划与技能（`plan_enter` / `plan_write` / `plan_exit` / `skill_manage` / `propose_skill`）。

它的语义要说准：**`allow` 列表剔不掉平台工具，但显式 `deny` 仍然能删**——注释原话是产品侧可以收窄「目录化的」工具面（文件、shell、web、记忆、会话助手），但不能把编排运行时本身关掉；而 `deny` 属于运维主动退出，照删不误。

把装配链和运行期放在一张图里看，关系就清楚了：左列是 `build()` 走过的七步，右列是每次 `call` / `stream` 走的两段（先注入 ctx，再借还沙箱）：

<div style="text-align: center;">

![](./img/harness-assembly.svg)

</div>

<p style="text-align: center;">图 2. 装配与转发：左列七步即 build() 的真实顺序，只有走到 ⑥ 之后 toolkit 形态才定；右列 ensureSessionDefaults 先写 RuntimeContext，wrappedCall 再用 Mono.using 借还沙箱。</p>

两个顺序依赖值得单独点出：其一，**只有走到第 ⑥ 段之后 toolkit 的最终形态才确定**，所以任何依赖"工具已注册完"的配置都必须排在这之后（`ToolFilter` 正是这么做的，它是全链唯一一次 allow/deny 过滤）；其二，运行期**注入在前、借还在后**，顺序反了就会出现"工具拿着还没 acquire 的沙箱"。这张图也顺手解释了 `fromAgent()` 为什么必须排除 `HarnessRuntimeMiddleware`：它们不是用户配置，而是第 ⑤ 段装配的产物。

## Runtime

装配只在 `build()` 时发生一次，其余时间都是运行期。运行期只有三件事：把组件注入 per-call 上下文、按调用生命周期借还沙箱、以及在 `close()` 时按固定顺序收尾。

### Forwarding And Context Injection

所有 `call(List<Msg>, RuntimeContext)` 与 `streamEvents(...)` 都先经 `ensureSessionDefaults(ctx)` 再进 `wrappedCall` / `wrappedStreamEvents`：

- **`ensureSessionDefaults`** 把 harness 能力组件**注入 per-call `RuntimeContext`**：默认 `sessionId`（缺省回退 `getName()`）、`SandboxContext`（缺省 `defaultSandboxContext`）、`AbstractFilesystem`（仅当调用方没带时才填，来自 `WorkspaceManager`）、`WorkspaceManager`、`WorkspacePathNormalizer`。这些组件随后被各 harness 中间件与工具从 `RuntimeContext` 取出使用——**这正是 harness 能力的运行时注入点**。它有一处快速路径：sessionId、sandbox ctx、filesystem 三项都没变时**原样返回入参 ctx**，不重建 builder。
- **`wrappedCall` / `wrappedStreamEvents`** 用 `Mono.using` / `Flux.using` 包裹：进入时 `acquireForCall(effective)`、退出时 `releaseForCall`——**沙箱按调用生命周期自动获取 / 释放**，成功、失败、取消三条路径都归还：

```java
Mono<Msg> base =
        Mono.using(
                () -> {
                    if (sandboxLifecycleMw != null) {
                        sandboxLifecycleMw.acquireForCall(effective);
                    }
                    return effective;
                },
                eff -> inner.get(),
                eff -> {
                    if (sandboxLifecycleMw != null) {
                        sandboxLifecycleMw.releaseForCall(eff);
                    }
                });
```

- **上下文溢出恢复**：`wrappedCall` 在 `base` 上挂的 `onErrorResume` **只在 `compactionHook != null` 时才会挂**：

```java
if (compactionHook != null) {
    return base.onErrorResume(
            e -> {
                if (isContextOverflowError(e)) {
                    return recoverFromOverflow(msgs, effective);
                }
                return Mono.error(e);
            });
}
```

  也就是说：**没配压缩层，溢出错误原样抛回调用方**，不会得到任何「请配置 compaction」的定制提示——`recoverFromOverflow` 里那条 `Context overflow: no compaction configured, unable to recover` 在这条路径上其实不可达（它只可能被别的入口调用）。`isContextOverflowError` 按错误消息判定溢出；命中后 `forceCompactAndRetry` 用 `CompactionConfig.builder().triggerMessages(1).build()` **强制压缩一次再重放**（跳过阈值判断），上下文为空时直接报 `Context overflow: context is empty, cannot compact`。

### Lifecycle And Close

`HarnessAgent` 是 `AutoCloseable`，`close()` 的顺序写死在 try / finally 链里，三步顺序不能换：

1. **两次 5 秒 drain**：先 `SessionTree.awaitMirrorQuiescence(5s)` 等会话 / transcript 的 fire-and-forget 镜像写完，再 `MemoryBackgroundTasks.awaitQuiescence(5s)` 等记忆冲刷 / 维护的后台写完成——注释明说这是为了**避免异步写与资源清理赛跑**（典型场景：测试里删临时工作区）。
2. **`shutdownTaskRepository()`**：停后台任务仓库（异步工具、子代理任务）。
3. **finally 链**：`ownedWorkspaceIndex.close()` → `ownedMcpToolkit.closeMcpClients()` → `delegate.close()`。外层关索引失败也不会跳过后面的 MCP 客户端与内层 agent。

实际含义：**`close()` 最多可能阻塞约 10 秒**；单例场景下应由应用统一关一次；`fromAgent` 继承来的 `stateStore` 不因此被关闭（关的是 harness 自己持有的东西）。

### Isolation And Concurrency

- **`IsolationScope`**（`USER` / `SESSION` / `AGENT`，`IsolationScope.java`）→ `NamespaceFactory`（`fsIsolationScope.toNamespaceFactory()`）决定 per-(user,session) 的存储与文件命名空间前缀。
- **baked-context 闭包**（`workspaceFactoryFn`）：为 `(uid, sid)` 构造绑定 `BakedContextFilesystem`（基于 `buildBakedRuntimeContext`）的 `WorkspaceManager`，是子代理 / per-call 视图隔离的落点；`uid` 为空或空白时命名空间收敛为空列表。
- **DistributedStore 自动接线**：分布式部署下自动把 stateStore / messageBus / asyncToolRegistry / sandbox snapshot / execution guard 接好；remote filesystem 强制要求分布式 stateStore（本地实现直接抛异常）——保证多副本可恢复。
- **默认 stateStore 独立于 workspace**：`~/.agentscope/state/<agentId>/` 位于 workspace 之外，agent 状态（沙箱状态恢复的前提）不与工作区数据纠缠；要整体换根用 `agentscope.state.home`，不要去改 workspace。

## Not Verified

以下三处只在本目录核对到调用点，未做运行时验证，落到生产前请自行确认：

1. **17 层中间件的实际最终层序**：表里的顺序来自 `build()` 中 append 语句的先后，再叠加 `order()` 排序（大者在外、同级稳定）后的结果**未逐层 dump 验证**；若有中间件自定义了非默认 `order()`，实际洋葱层序会与表序不同。
2. **`agentTracingLogEnabled` 默认 true 的影响面**：默认开意味着每轮都写追踪日志，但日志落点（文件 / 控制台 / 可插拔 appender）取决于应用侧 logging 配置，本目录未追到默认 appender。
3. **`close()` 的 10 秒是串行估算**：两次 `await*Quiescence(5s)` 各 5 秒是硬上限，但 `shutdownTaskRepository()` 与 finally 链里的 MCP 关闭是否有内部超时未逐条核对；"约 10 秒"是量级口径，不是严格上界。

## Links

- [智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)
- [工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)
- [技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md)
- [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md)
- [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)
- [记忆总览](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)：build() 里记忆中间件与工具的位置
- [服务分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Service.md)：数据面每个 turn 现搭这个对象
- [主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)

## References

- [AgentScope Java Harness 架构](https://java.agentscope.io/v2/zh/docs/harness/architecture)

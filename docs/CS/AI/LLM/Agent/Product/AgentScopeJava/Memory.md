## Introduction

AgentScope Java 的记忆子系统回答一个问题：agent 如何"记住"东西。答案不是一套存储，而是**五层各管一段生命周期**的体系：短期上下文（`AgentState.context`）、压缩主线（涨满时收敛）、长期记忆（两层 markdown 文件）、会话转录（JSONL 历史）、以及 service 层的托管记忆库。

> "为什么 agent 需要记忆、记忆方案如何从向量库演进到文件知识库"属于通用理论，见 [Agent 理论 · Memory](/docs/CS/AI/LLM/Agent/Theory/Agent.md?id=memory)

本册是这一组的**总览与边界册**：给出全景心智模型、短期上下文这个"唯一真源"的定义、命名空间与多租户规则，以及 deprecated 的 v1 `Memory` 缓冲接口。压榨细节不在本册——压缩、长期记忆、会话转录各自成册，因为三者的读法完全不同：一个是"删现态前如何保险"，一个是"跨会话如何沉淀"，一个是"历史如何按序追加"。

## Mental Model: 五层记忆 + 一条压缩主线

把「为什么 agent 需要记忆」这类需求映射到系统的真实组件，得到一张全景心智模型。请先记住这张图，后面三册的重心都在放大其中一个方块：

![记忆主线](img/memory-pipeline.svg)

图读法：整张图的因果是单向的——`AgentState.context` 是唯一真源，其他都是它的派生：抽成日账（①）、整体存档（②）、蒸馏成摘要（③）。上半部分是「涨满时同时发生三件事」，下半部分把两层长期记忆的写者分开：日账只由 `MemoryFlushManager` 追加（append-only，保留 90 天），策划版只由 `MemoryConsolidator` 覆写（去重、有界 4000 token，按水位 + CAS 并发安全）。左侧那条虚线是闭环的最后一环：下次 call 把 `MEMORY.md` 作为**参考上下文**注入，而不是塞成 system 指令——它只是材料，不是命令。


| 层级 | 组件 | 解决哪个需求 | 生命周期 |
| :--- | :--- | :--- | :--- |
| **短期记忆** | `AgentState.context` | 无状态（现态延续） | 单次会话，随会话恢复/重置 |
| **压缩主线** | Compaction（summarize + offload + reload） | 上下文有限（裁剪不丢） | 每次推理前按需触发 |
| **长期记忆（两层文件）** | `memory/YYYY-MM-DD.md` + `MEMORY.md` | 跨会话沉淀 | 跨会话累积、按月归档 |
| **会话持久化** | `agents/<id>/sessions/*.jsonl` + `.log.jsonl` | 可恢复/可审计/可搜索 | 单会话完整历史 |
| **平台托管记忆** | Managed Memory Store（service 层） | 跨 agent/租户共享知识 | 多租户共享、带版本 |

**设计动机——为什么分层而不是一套？** 把短期、长期、共享混在一个存储里会互相干扰：长期记忆不能被压缩裁剪（否则沉淀会丢），共享库必须强制多租户隔离（否则用户 A 读到用户 B 的知识），短期 context 必须随推理链即时重建（不能慢一拍）。分层的代价是多了几套写入路径与命名空间规则，但换来**各层的生命周期、隔离维度、写者身份互不污染**——这正是后面所有"协调清理""节流对齐""会话与记忆解耦"设计的出发点。

![记忆五层的差别：生命周期 × 隔离维度 × 失效方式](img/memory-five-layers.svg)

图读法：五层的真实差别不在"存在哪"，而在三条轴上的位置——能活多久（横轴）、和谁共享（隔离维度）、怎么死（右列）。压缩层横轴最短（触发即算、前后无残留），长期记忆横轴最长但要接受 90 天归档，转录是唯一"真删"的一层，托管库则是唯一跨 agent 的一层。**判某一层该不该存在、该不该合并，看这三条轴就够了**：轴一旦交叉，隔离就会破。

> 另有一条 **core v1 `Memory` API** 与 **`LongTermMemory` 扩展后端（Mem0/ReMe/Bailian）** 是历史遗产 / 可选替代，整包 `@Deprecated(forRemoval = true)`，v2 推荐的事实机制是上面的 harness 文件体系。前者留在本册末尾的「历史遗产」一节，后者移到 [长期记忆分册的可选后端一节](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md?id=optional-extension-memory-providers-longtermmemory-deprecated)，都不影响主线理解。


## Short-Term Memory: AgentState.context is the Single Source of Truth

先从最基础的一层讲起。理解了"短期记忆是唯一的真源"，后面所有记忆/压缩/持久化都以它为圆心就顺理成章了。

`AgentState.context` 是 agent 每一轮推理**实际看到的对话消息列表**（含 `USER`/`ASSISTANT`/`TOOL` 消息）。它的几个关键事实：

- **它是现态，不是副本**：agent loop 把 `context` 拼上系统提示、本轮输入，交给模型；模型产出后再把新消息追加回 `context`。推理输入如何重建，取决于上层是否每轮把 `SYSTEM` 放回 `input[0]`（[压缩分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Compaction.md) 会回看这一隐含约束）。
- **它是唯一真源**：所有"记忆"都是把 `context` 里的内容**派生**出去（抽成日账、救回归档、蒸馏成摘要），而不是反过来用记忆覆盖 `context`。持久化也以它为准——`AgentStateStore`（JsonFile/Redis/JDBC/…）负责把 `context` 落盘。

> **设计动机——为什么必须只有一个真源？** 若短期 context 与某份"记忆缓存"同时存在，二者必然在某个时刻不一致（谁覆盖谁？），agent 就会时而"记得"时而"失忆"。AgentScope 选择让 `AgentState.context` 充当唯一的现态真源，所有记忆操作都是**单向派生**：context → 记忆文件 →（后台合并）→ 更精炼的记忆文件 →（下一轮读取）→ 重新注入 context。派生方向单一，就不会出现回环覆盖。

**core 包的校准**：`io.agentscope.core.memory` 整包 `@Deprecated(forRemoval = true, since = "2.0.0")`，但 v2.0.4 里它**仍被保留作 1.x 源码兼容层**——`ReActAgent.Builder` 仍保留 `longTermMemory(...)`/`longTermMemoryMode(...)`/`longTermMemoryAsyncRecord(...)`，且 `build()` 在 `longTermMemory != null` 时调用 `configureLongTermMemory`。关键桥梁：`configureLongTermMemory` 把 `new AgentStateMemoryView(reactAgent::getAgentState)` 作为**只读视图**传给 `StaticLongTermMemoryHook`——即即使启用 deprecated LTM，它读取的也是真实的 `AgentState.context`。详见下文「历史遗产」一节。


## Namespace & Multi-Tenant Isolation

`NamespaceFactory` 是 `@FunctionalInterface`：`List<String> getNamespace(RuntimeContext)`，在**每次** store 操作时调用（而非 agent 实例上的可变共享状态），因此命名空间可随 per-call 身份（userId / sessionId）变化。它是所有存储（`memory/`、`agents/`、托管记忆库）**共用的隔离机制**——三本分册里反复出现的"物理前缀""节流维度对齐"最终都由它落地。

**两套生成器（易混淆，务必区分）**：

| 层面 | 生成器 | 产出 |
| :--- | :--- | :--- |
| 本地磁盘（`WorkspaceManager.resolveRuntimeDataPath`） | `IsolationScope.toNamespaceFactory()` | USER → `[uid]`（缺失回退 `sid`）；SESSION → `[sid]`；AGENT/GLOBAL → `[]`（workspace 本身已 per-agent） |
| 远程 store（`RemoteFilesystemSpec.storeNamespace(agentId)`） | spec 内部（结构更丰富） | SESSION → `agents/{agentId}/sessions/{sid}`；USER（默认）→ `agents/{agentId}/users/{uid}`，uid 缺失用 `anonymousUserId`（默认 `_default`）；AGENT → `agents/{agentId}/shared`；GLOBAL → `global` |

本地落盘即 `workspace.resolve(String.join("/", ns)).resolve(relativePath)`；远程则再由 `remoteForRoute` **追加 routeSegment**，最终 key 形如 `agents/{agentId}/users/{uid}/memory/2026-11-03.md`。

**共享路由表（`RemoteFilesystemSpec.toFilesystem`）** —— 每条路由是 `OverlayFilesystem`：**upper** = per-namespace `RemoteFilesystem`（BaseStore，写入即 copy-on-write），**lower** = 只读 `LocalFilesystem`（scaffold 模板基线，保证脚手架内容可见）：

| 工作区路径 | routeSegment |
| :--- | :--- |
| `AGENTS.md` / `MEMORY.md` / `tools.json`（精确文件） | `root` |
| `memory/` | `memory` |
| `skills/` | `skills` |
| `subagents/` | `subagents` |
| `knowledge/` | `knowledge` |
| `plans/` | `plans` |
| `agents/<agentId>/sessions/` | `sessions` |
| `agents/<agentId>/tasks/` | `tasks` |
| `addSharedPrefix(...)` 追加 | 由前缀推导 |

**默认与开关**：`isolationScope` 默认 `USER`；纯本地单机（未配置 filesystem spec）通常 `namespaceFactory == null` → `memory/`、`agents/` 直接落在 workspace 根下（**无 user 前缀**）。`sharedLocalWorkspace(true)` 会把**默认后端**换成无前缀、阻断遍历的 `LocalFilesystem`（`#3245`），但**共享路由仍保留 per-user store namespace**——注释明确警告该模式「Not safe for multi-tenant workspaces」（同一工作区目录下的用户会互相读写覆盖），只适用于宿主应用直接往 workspace 根写文件的单租户集成。

**tenant 是正交的第三维度**：transcript 段的寻址用 `TranscriptRef(tenant, agentId, sessionId)`，key layout `{tenant}/{agentId}/{sessionId}/events/...`，tenant 由 `TranscriptMiddleware` / `SessionTranscriptWriter` 构造参数传入（默认 `"default"`），与 workspace 层的 IsolationScope namespace 互不干扰。

> **一致性要点**：`MemoryFlushMiddleware` / `MemoryMaintenanceMiddleware` 的 `timerKeyFor`（USER→`userId`、SESSION→`sessionId`、AGENT/GLOBAL→`""`）与 `IsolationScope.toNamespaceFactory()` 是**同一套映射**，保证「节流串行化的粒度」＝「数据隔离的粒度」＝「文件命名空间前缀」三者对齐。

## How to Read The Memory Notes

主线读完上面三节（心智模型、短期真源、命名空间），接下来按目的挑一册：

| 你想搞清楚 | 读哪册 | 一句话 |
| :--- | :--- | :--- |
| context 涨满后消息去哪了、为什么不会丢 | [压缩分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Compaction.md) | 先抽记忆、先存全量、再摘要、最后整体替换；v2.0.5 补了推理期溢出恢复 |
| 跨会话的"记忆"到底写在哪、谁合并、靠什么保持一致 | [长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md) | 日账 append-only + 策划版整份覆写 + 单调水位；另含托管记忆库与 deprecated 扩展后端 |
| 会话历史文件长什么样、怎么搜、怎么跨机 | [会话日志分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/SessionLog.md) | 回合结束追加、按序可重放、与日账协调清理 |

三条贯穿性判断，先记住可以少走弯路：

- **写入方向是单向的**。context → 记忆文件 → 合并后的记忆文件 → 下一轮注入 context。任何"用记忆覆盖 context"的实现都会引入回环覆盖。
- **三套写入者身份不同**。flush 只追加日账、consolidation 只覆写策划版、transcript 只追加会话日志——三者互不越界，这是"协调清理"能成立的前提。
- **记忆不等于存储**。`AgentStateStore`（JsonFile / Redis / JDBC）存的是当前态，跟长期记忆是两件事，别混着排查。

## Historical: Core v1 Memory API (Deprecated)

`io.agentscope.core.memory` 整包 `@Deprecated(forRemoval = true, since = "2.0.0")`，但在 v2.0.4 里它仍被保留作 **1.x 源码兼容层**，并非彻底删除。包里其实是两套不同抽象：`Memory`（v1 会话消息缓冲）与 `LongTermMemory`（跨会话长期记忆，其扩展后端实现见 [长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md?id=optional-extension-memory-providers-longtermmemory-deprecated)）。本节澄清 core 包遗留的 `Memory` 接口、它的三个实现，以及它们与 `AgentState` 的真实关系——这是理解「v2 状态真源」的对照。

### Memory：v1 对话消息缓冲

`Memory` 接口（`Memory.java`）是 v1 的会话消息缓冲抽象，方法：

- `addMessage(Msg)` / `getMessages()` / `deleteMessage(int)` / `clear()` —— 消息级增删查改（越界 `deleteMessage` 是 no-op 不抛异常）；
- `saveTo(AgentStateStore, userId, sessionId)` / `loadFrom(...)` —— 把整份消息列表以 key `memory_messages` 持久化到 `AgentStateStore`（legacy v1 session）。

javadoc 明确：新代码应直接用 `AgentState#getContext()`；本接口只是「write-only mirror for source compatibility with 1.0.x」。

三个实现分工严格：

| 实现 | 角色 | 关键事实（均核对自 v2.0.4 源码） |
| :--- | :--- | :--- |
| `InMemoryMemory` | 早期独立消息缓冲 | `CopyOnWriteArrayList<Msg>`；`saveTo/loadFrom` 经 `AgentStateStore` 持久化（key `memory_messages`）；**v2 agent loop 不再使用**，仅遗留 |
| `StateBackedMemory(AgentState)` | 把 `Memory` CRUD 桥接到 `AgentState.contextMutable()` | 所有增删查改委托给 `state.contextMutable()`；`saveTo/loadFrom` 仍额外把整份 context 镜像到 `AgentStateStore` 的 `memory_messages`——是「写」方向的 bridge |
| `AgentStateMemoryView(Supplier<AgentState>)` | 只读实时视图 | `getMessages()` 在调用时才解析 `state.getContext()` 并返回不可变拷贝；所有写方法抛 `UnsupportedOperationException`；`saveTo` 是 no-op；`stateSupplier` 返回 `null` 时退化为空列表 |

### 接线现实（校准）

`ReActAgent.Builder` 仍保留 `longTermMemory(...)` / `longTermMemoryMode(...)` / `longTermMemoryAsyncRecord(...)`，且 `Builder.build()` 在 `longTermMemory != null` 时会调用 `configureLongTermMemory(...)`。因此 deprecated 的 `LongTermMemory` 在 v2.0.4 仍**可被源码兼容启用**，并不是「整包已移除」。

关键桥梁：`configureLongTermMemory` 把 `new AgentStateMemoryView(reactAgent::getAgentState)` 作为只读视图传给 `StaticLongTermMemoryHook`——也就是说，即使启用「deprecated LTM」，它读取的对话上下文也是 v2 真实的 `AgentState.context`。`HookEvent.getMemory()` 同样返回这个只读视图，便于遗留 hook/tool 在 2.0 下继续工作。

> **结论**：对话状态的唯一真源是 `AgentState.context`；`Memory` 只是兼容镜像。`io.agentscope.core.memory` 整包被 `@Deprecated(forRemoval = true)` 标记、javadoc 不建议新代码使用，但 `Memory` 接口本身与 `ReActAgent.Builder.longTermMemory(...)` 接线都还在。**v2 推荐的事实长期记忆机制是 harness 文件体系**（见 [长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md)），而非这套遗留 API。

## Links

- [主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)：子系统总览与十二条线阅读顺序
- [压缩分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Compaction.md)
- [长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md)
- [会话日志分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/SessionLog.md)
- [上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md)（概念层：两层职责、`MemoryConfig` 字段默认值、开关）
- [智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)
- [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)
- [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md)
- [执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)（State Persistence：`AgentState.context` 与 `AgentStateStore`）

## References

- [AgentScope Java 上下文管理](https://java.agentscope.io/v2/zh/docs/harness/context)
- [AgentScope Java 工作区](https://java.agentscope.io/v2/zh/docs/harness/workspace)
- [AgentScope Java 会话日志](https://java.agentscope.io/v2/zh/docs/harness/session-log)
- [AgentScope Java 托管记忆（Service Memory）](https://java.agentscope.io/v2/zh/service/memory)
- [Compaction 理论](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)

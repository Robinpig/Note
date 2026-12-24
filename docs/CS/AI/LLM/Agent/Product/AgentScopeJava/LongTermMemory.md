## Introduction

本册讲 harness 的**长期记忆文件体系**：两层文件（`memory/YYYY-MM-DD.md` 日账与 `MEMORY.md` 策划记忆）各自的写者、合并算法、检索工具、清理规则与多租户开关；随后是两条外围线——service 层的托管记忆库（Managed Memory Store）与 deprecated 的 `LongTermMemory` 扩展后端。

主线一句话：**日账 append-only 由 flush 写，策划版整份覆写由 consolidation 写，两者靠一条单调前进的水位线协调**。这条水位线是整册最关键的机制，读到 `Consolidation: Watermark + CAS` 时请停下来理解"为什么只锁水位、不锁正文"。

本册的三个附录（提交闸门、提示词、数据流图）都在回答同一个问题：**模型输出不可靠时，记忆怎么不被打脏**。

> 记忆的通用模型（分类、读写路径、隔离与生命周期）见 [Agent 理论 · Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)。

## Long-Term Memory: 两层文件模型

短期记忆与压缩解决的是"这一次会话别撑爆"，本册解决的是另一半——**把对话里值得留下的东西跨会话保存、可被任意未来会话检索**。三个写者分工：flush 追加日账、`memory_save` 显式双写、consolidation 覆写策划版。

### Why Two Layers（动机先行）

为什么长期记忆要分**两层**而不是一个文件？因为"写入"和"沉淀"的频率、保真度、膨胀风险完全不同：

- **日账（Layer 1）**是压缩/主动保存时**高频、append-only、低保真**地记流水——它可能冗余、可能含噪声，但它完整、可被重新吸收。
- **`MEMORY.md`（Layer 2）**是后台**低频、有界、高保真**地把日账合并成策划记忆——它去重、裁剪、权威，但必须限制大小否则无限膨胀。

两层之间靠"水位"衔接：后台合并只处理"上次合并以来新增"的日账，不每次全量重读。

### Configuration Reference（配置中枢）

`MemoryConfig` 是所有 LLM 驱动记忆操作（flush / consolidation）的统一配置中枢，构建 `defaults()` 等价于历史行为（无破坏）。所有旋钮与默认值均来自 `MemoryConfig.java` 源码：

| 旋钮 | 类型 | 默认值 | 含义 |
| :--- | :--- | :--- | :--- |
| `model` | `Model` | `null` | 记忆专用模型；`null` 表示复用 agent 主模型（可用更廉价的小模型） |
| `flushPrompt` | `String` | `DEFAULT_FLUSH_PROMPT` | flush 抽取 SYSTEM 提示，纯文本无占位符，`null` 复原默认 |
| `consolidationPrompt` | `String` | `DEFAULT_CONSOLIDATION_PROMPT` | 合并提示，经 `String.format` 注入两个 `%d`（max-tokens、max-chars），自定义必须恰好两个 `%d`，否则构建期抛 `IllegalArgumentException` |
| `consolidationMaxTokens` | `int` | `4000`（≥1，否则抛异常） | 合并后 `MEMORY.md` 的 token 预算；`maxChars = maxTokens × 4` |
| `consolidationMinGap` | `Duration` | `30 min` | 两次合并/维护的最小间隔；首次调用立即跑，非初始延迟，且与 flush 节流独立 |
| `dailyFileRetentionDays` | `int` | `90`（≥1） | 日账超过该天数移入 `memory/archive/`（按文件名日期解析） |
| `sessionRetentionDays` | `int` | `180`（≥1） | 会话 JSONL 日志超过该天数删除（按 `modifiedAt`） |
| `flushTrigger` | `FlushTrigger` | `always()` | 每调用 flush 的触发策略（见下方三态） |

**`FlushTrigger` 三态**（不可变值对象，工厂归一化）：`always()`（`ALWAYS`）每次都刷；`never()`（`NEVER`）只关 per-call flush（后台维护仍按计划跑）；`throttled(Duration)`（`THROTTLED`）在 `minGap` 内 CAS 抢槽至多一个胜出，且 `throttled(ZERO)` 归一为 `always()` 无需特判。三者 `equals/hashCode` 基于 `(mode, minGap)`，支持配置比较。

> 设计要点：flush 与 consolidation 使用**独立**的节流窗口；`throttled` 的「首个合格调用立即执行」语义意味着 `minGap` 只约束后续运行、不是首跑前的等待，避免冷启动延迟。

### Passive Extraction: Flush Pipeline

压缩前（见 [上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md) 的 Compaction 六步）`MemoryFlushMiddleware` 触发抽取，不阻塞 agent 流：

1. `onAgent(...).doOnEach(signal -> { if (signal.isOnComplete()) scheduleFlush(...); })` —— 拦截 `onComplete` 信号后 fire-and-forget，主链路不等待（是 `doOnEach` 而非 `doOnComplete`：前者顺带拿到 `ContextView`，排队任务执行时用它回放 Reactor 上下文）。
2. `scheduleFlush` 先 `MemoryBackgroundTasks.begin()` 占 in-flight 槽（防止 quiescence 检查误判后台空闲），再把任务放进 `FLUSH_QUEUES`。
3. `runFlush` 在 `Schedulers.boundedElastic()` 后台跑 `doFlush`。
4. `doFlush` 读**执行时**的 `AgentState.context`（不是调度时——排队任务能看到其间追加的全部消息），空则跳过；`shouldFlushNow(rc)` 按 trigger 决定。
5. `MemoryFlushManager.flushMemories(rc, messages)` 算法：
   - `serializeMessages` 只取非 `SYSTEM`、非内部上下文消息（`isInternalContextMessage`），`USER`/`ASSISTANT`/`TOOL` 渲染成简洁文本——工具调用/工具结果也渲染，让模型能从工具交互抽事实。
   - **两类消息被显式剔除**：被 `<session_context>` 包裹的框架注入消息（那是 `WorkspaceContextMiddleware` 刚拼进去的 workspace 快照，不是对话内容），以及压缩摘要消息（按 `ConversationCompactor.SUMMARY_MSG_NAME` 名字匹配）。否则每轮 flush 都会把"上一轮注入的摘要"当成新事实再抽一遍，日账会指数级自我复读。
   - **渲染有硬截断**：`tool_call` 的 input JSON 截到 **500 字符**，`tool_result` 的文本截到 **1000 字符**并在尾部标 `...(truncated)`。抽取模型看到的是"结构完整、内容裁剪"的对话骨架——因为抽取要的是"做了什么、结论是什么"，不是完整日志；这与 session transcript 的 `INPUT_TRUNCATE_CHARS` / `OUTPUT_TRUNCATE_CHARS` 共用同一组常量。
   - 把已有 `MEMORY.md` 与今日日账作为**去重上下文**喂给抽取 LLM（提示「skip anything already covered above」）。
   - `model.stream(...)` 聚合抽 **NEW** 事实；结果空白或 `"NO_REPLY"` 则不写。
   - `writeMemoryFiles` 只 `appendUtf8WorkspaceRelative` 进今日日账（带 `## Memory Flush — <timestamp>` 小节）。

### Active Save: MemorySaveTool

`MemorySaveTool.memorySave` 是 agent 写长期记忆的**唯一授权入口**（javadoc 强调：系统提示词引导 LLM 用本工具而非 `write_file`/`edit_file`，消除 LLM 乱起文件名或跳过日账的非确定性）：

- **双写**：先 `appendUtf8WorkspaceRelative(rc, MEMORY_MD, section)`，再追加带 `## Memory Save — <timestamp>` 小节的今日日账。
- 落点语义：直接 append 到 `MEMORY.md`（**不去重、不裁剪**），去重与有界裁剪交给后台 `MemoryConsolidator` 周期处理。
- 返回「Saved N memories to MEMORY.md」。

### Consolidation: Watermark + CAS

`MemoryConsolidator.consolidate(rc)` 是 Layer 1 → Layer 2 的合并算法，水位机制保证只处理「上次合并以来新增」的日账：

![水位与 CAS：为什么只锁水位、不锁正文](img/memory-watermark-cas.svg)

图读法：左边五步是主线，右边两块是这套设计刻意接受的不对称。关键在第五步「读回确认再 CAS 推进水位」——确认的对象是**正文已落盘**，不是模型说完了。于是出现两种必然的次优状态：正文已变而水位没动（下一轮重做，可能产生近似重复），或多副本同时读到同一水位（后到者 CAS 失败，重算而非上锁）。两者都指向同一个取舍：**宁可重复覆盖，不可漏掉一批日账**。

五步的源码对应：

1. `readWatermark(rc)` —— 返回上次成功合并的 `Instant`，首次为 `Instant.EPOCH`（全量）。优先读 `baseStore`（CAS 安全命名空间 `WATERMARK_NAMESPACE`/`WATERMARK_KEY`），失败回退文件 `memory/.consolidation_state`。
2. `readDailyEntries(rc, watermark)` —— `fs.glob(rc, "*.md", "memory")`；跳过 `STATE_FILE`/`archive`/非 `.md`；用 `isModifiedAfter`（文件 `modifiedAt` 严格晚于水位，mtime 未知时保守包含）过滤；按文件名排序。
3. LLM 合并：`systemPrompt` 注入 `maxMemoryTokens` 与 `maxChars = maxMemoryTokens * 4`；`userContent` = 当前 `MEMORY.md` + 新日账（带 `since <watermark>` 标注）。
4. `writeConsolidatedMemory` 覆写 `MEMORY.md`。
5. `writeWatermark(rc, runStart)` —— `baseStore != null` 时先走 `writeWatermarkToStore`（见下 CAS 循环），之后**无条件**把 `ts` 字符串写文件 `memory/.consolidation_state`。

**CAS 循环（`writeWatermarkToStore`，`MAX_CAS_RETRIES = 5`）**

```java
for (int attempt = 0; attempt < MAX_CAS_RETRIES; attempt++) {
    StoreItem item = baseStore.get(WATERMARK_NAMESPACE, WATERMARK_KEY); // 读当前版本
    long expectedVersion = item != null ? item.version() : 0L;
    if (baseStore.putIfVersion(WATERMARK_NAMESPACE, WATERMARK_KEY, value, expectedVersion))
        return; // 版本匹配才写成功
}
log.warn("Failed to advance consolidation watermark in store after {} CAS retries", MAX_CAS_RETRIES);
```
- `get` 抛异常 → `return`（放弃，不重试）；`putIfVersion` 抛异常 → `return`。两处都是"失败后只 warn"，**绝不阻塞合并主流程**。

**CAS 边界校准（关键）**
- CAS 保护的是 **watermark 元数据单调前进**，**不保护 `MEMORY.md` 内容本身**：`MEMORY.md` 由 `writeConsolidatedMemory` 用 `writeUtf8WorkspaceRelative("MEMORY.md", content)` **整体覆盖（非 CAS、last-writer-wins）**。
- 因此两个并发 `consolidate` 若基于同一 `watermark` 读 daily、各自覆盖 `MEMORY.md`，**慢者赢、互相不感知**；CAS 只保证"慢者不会把 watermark 退回更早的值"，并不能杜绝合并内容交叉覆盖。
- "合并无丢失"真正依赖的是：① flush 队列按 key 串行化（每 key 至多一个在飞写入 daily）；② `MemoryMaintenanceMiddleware` 节流，同一 agent/session 的合并不会高频并发。CAS 是 watermark 的乐观锁，不是合并的互斥锁。

**水位取 `runStart` 而不是完成时刻（at-least-once）**

第 5 步推进的是**本次合并开始那一刻**的时间戳，而不是它写完 `MEMORY.md` 的时刻。差别只在一种情形里显形：合并跑到一半（LLM 还在流式输出），另一个会话正好往今日日账追加了一段。若水位取"完成时刻"，这段新内容的时间戳早于水位，**下一轮会被判定为已消费而永久漏掉**；取 `runStart` 则它仍晚于水位，下一轮会再被读一次——代价是可能被重复吸收，由合并提示去重。

这是与 flush 队列一致的取舍方向：**宁可重复，不可丢失**。也意味着同一段日账可能进两次合并上下文，`MEMORY.md` 的去重完全依赖 LLM 按提示合并，而不是靠水位精确切分——水位保证的是"不会漏"，不是"恰好一次"。

**`memory_save` 与合并的写-写竞争（read-then-overwrite 窗口）**

`consolidate` 的读取顺序是：先 `readWatermark`，再 `Instant runStart = Instant.now()`，**紧接着读一次 `currentMemory = readMemoryMd(rc)` 快照**，然后才把"快照 + 新日账"拼成 prompt 去等 LLM。问题在于这台 LLM 可能要跑十几秒，而 `MemorySaveTool` 是**同步工具调用**，随时可能在这段时间里往 `MEMORY.md` append 一节：

- 合并最终 `writeUtf8WorkspaceRelative(MEMORY.md, content)` 整体覆盖，content 里只有**开工那一刻的快照**；
- 于是这次 `memory_save` 追加进 `MEMORY.md` 的内容会**被合并结果覆盖掉**；
- 但它**不会丢**：`memorySave` 是双写，同一节也进了今日日账，而日账的 mtime 晚于 `runStart`，**下一轮合并必然重新读到它**。

这就是"双写"除了让模型少起文件名之外的第二重作用——**日账在这里充当了 `MEMORY.md` 的 redo log**：任何绕过合并流程直接改 `MEMORY.md` 的写入，最终都会被日账重放回来。反过来说，如果只是 `write_file` 改 `MEMORY.md`（不写日账），那这段内容确实会在下一次合并时静默消失——这也解释了为什么 javadoc 反复强调"不要用 `write_file`/`edit_file` 动记忆文件"。

**store × file 双写不对称**
- `writeWatermark` 的 store 分支与文件分支**解耦**：store CAS 失败/异常时，`writeWatermarkToStore` 直接 `return`，但紧随其后的文件写入仍执行 → **store 与文件 watermark 可能瞬时 diverge**。
- 读侧 `readWatermark` 优先 store（`baseStore` 非 null 时），store 读失败才回退文件——所以正常以 store 为准；diverge 只在 store 写入异常的那一瞬间存在，下一轮合并会从 store 读到较新值后重新对齐。

> **设计动机——为什么 CAS 只锁 watermark、不锁 MEMORY.md？** 若对 `MEMORY.md` 也做 CAS 全文件乐观锁，合并本就是"读全量日账 + 大模型重写"，耗时且昂贵，频繁重试会拖垮后台维护；更糟的是它会把"记忆合并"变成互斥临界区，违背"后台 fire-and-forget 不阻塞 agent"的设计初衷。AgentScope 的取舍是：**承认 MEMORY.md 是 last-writer-wins（慢者赢），用水位乐观锁只保证"进度标记单调前进"**，而把"合并不交叉覆盖"的硬保证下放给 flush 串行化 + 维护节流——即宁可承受极罕见的合并抖动，也不让记忆维护成为系统的同步瓶颈。这是一种典型的"用最终一致换吞吐"的工程权衡。

### Scheduling & Throttling

这里要一次看清三件事的**并存关系**：它们都在 `onAgent` 的完成信号后触发，但写的是不同文件、跑在不同线程、受不同闸门约束——不是一条流水线，而是三条并行支线。

![记忆运行拓扑：一次 call 收尾后的三条后台支线，各自写不同文件并受不同闸门约束](img/memory-runtime-topology.svg)

三支线的边界（读代码时最容易混淆的三处）：

- **谁写 `MEMORY.md`**：只有 `MemoryConsolidator`（整文件覆盖）。`MemorySaveTool` 是唯一例外，它 append 一行进 `MEMORY.md`——这也是为什么 `MEMORY.md` 在两层模型里被称作"被合并重写"的文件，却仍允许工具直接追加。
- **谁写日账**：flush 与 `memory_save` 都 append，两者都带时间戳小节头（`## Memory Flush — …` / `## Memory Save — …`），因此日账里能区分来源；consolidator 只读。
- **谁写 `sessions/*.jsonl`**：只有 transcript 侧；压缩会重写 `<sid>.jsonl`，但 `.log.jsonl` 从不被压缩。

因此"记忆"在本框架里不是一个组件，而是**四个写入者 + 三类读者 + 一组闸门**的组合（读者：系统提示词注入、`memory_*`/`session_*` 工具检索、下一轮 flush 与合并的去重输入）：

| 支线 | 触发点 | 写入 | 闸门 |
| :--- | :--- | :--- | :--- |
| flush | `onAgent` 的 onComplete | 今日日账（append） | 同 key 队列串行 + `FlushTrigger` |
| maintenance | 同上，第 7 个中间件 | `archive/`、`MEMORY.md`、删 `.log.jsonl` | `PeriodicGate`（30 min） |
| transcript | turn 边界 | `<sid>.jsonl` + `<sid>.log.jsonl` | 镜像静默（`awaitMirrorQuiescence`） |
| `memory_save` 工具 | agent 主动调用 | `MEMORY.md` + 今日日账（均 append） | 无（同步工具调用） |

后文分别拆：先 flush 的排队与合并，再 `shouldFlushNow` 的三态，最后 maintenance 的三步。

**MemoryFlushMiddleware — 按 key 合并**

- `FLUSH_QUEUES` 是 `ConcurrentHashMap<String, FlushQueue>`；`FlushQueue` 持一个 `LinkedHashMap<ConversationKey, Runnable> pending` 与 `running` 标志，字段只在 `compute`（持有桶锁）内改，无需额外同步。
- `scheduleFlush`：`compositeTimerKey` 为桶键；若 `q.running` 为真，新任务**合并**进 `pending`（只保留最新 `ConversationKey`）——因为任务执行时才读 context，串行化在 `(userId, sessionId)` 上，最新任务的状态已含被替换任务要读的全部消息，**合并不丢消息**。
- `runFlush` 的 `doFinally` 调 `drainFlushQueue`：取 `pending` 下一个继续跑；桶空闲则 `compute` 返回 `null` 把键摘掉，避免 map 无限增长。

**shouldFlushNow — 三态 trigger**

`MemoryConfig.FlushTrigger` 是不可变值对象，三态工厂：

| 工厂 | 模式 | 语义 |
| :--- | :--- | :--- |
| `always()` | `ALWAYS` | 每次都刷 |
| `never()` | `NEVER` | 只关 per-call flush（后台维护仍按计划跑） |
| `throttled(Duration minGap)` | `THROTTLED` | `minGap` 内 CAS 抢 slot，至多一个胜出；**`throttled(ZERO)` 归一为 `always()`**（退化情况无需特判） |

`shouldFlushNow` 的 `THROTTLED` 分支走 `periodicGate.tryClaim(compositeTimerKey, minGap)`（`AtomicReference#compareAndSet` 抢槽）。

**compositeTimerKey / timerKeyFor — 隔离维度对齐**

- `compositeTimerKey = "memory-flush:" + isolationScope.name() + ":" + timerKeyFor(rc)`：`memory-flush` 操作前缀让 flush 与 maintenance 互不抢同一 `PeriodicGate` 的槽；`isolationScope` 前缀让不同隔离维度不共享槽。
- `timerKeyFor` 与**记忆数据命名空间对齐**：`USER`→`userId`、`SESSION`→`sessionId`、`AGENT`/`GLOBAL`→`""`（所有调用方共享一个 throttle slot，从而串行化在共享内存文件上的 flush）。

**MemoryBackgroundTasks — 进程级 in-flight 计数**

`MemoryBackgroundTasks` 是 fire-and-forget 后台任务（flush / maintenance）的**进程级**静默闸门，解决一个关键时序问题：调度中间件每次 agent 调用都会新建，因此 `HarnessAgent.close()` 无法从中间件实例本身感知还有多少异步任务在飞——它靠这个静态计数器来等待。

- `begin()` / `end()` 成对：`begin` 同步 `synchronized(MONITOR)` 自增 `inFlight`；只有 in-flight 计数在派发时**同步**加一，下游任务即便在 `boundedElastic` 异步跑，quiescence 检查也绝不会在任务被计数前看到空集合。
- `end()` 在 `doFinally` 里调用，递减到 `0` 时 `notifyAll()` 唤醒等待者。
- `awaitQuiescence(timeout, unit)`：`close()` 阻塞直到「本次调用前启动的所有后台任务」完成或超时返回 `false`。与 `SessionTree.awaitMirrorQuiescence` 同理——保证异步工作区写（日账/合并/归档）不与资源清理（如测试删临时工作区）竞速。

> 这一计数与 `FLUSH_QUEUES`/`PeriodicGate` 的节流是两套正交机制：节流管「要不要跑」，闸门管「跑着的有没有跑完」。前者防过载，后者防竞态。

### Maintenance: Cleanup

`MemoryMaintenanceMiddleware.doMaintenance` 同样挂在 `onAgent` 的 onComplete 信号上（中间件注册序在 `MemoryFlushMiddleware` 之后），也是 fire-and-forget 丢到 `boundedElastic`；`minGap` 默认 `DEFAULT_MIN_GAP = 30 min`，且 `tryClaim` 抢槽失败时立即 `Mono.empty()` 释放 in-flight 槽。`compositeTimerKey` 前缀为 `memory-maintenance:`（与 flush 的 `memory-flush:` 区分），`isolationScope` 前缀逻辑与 flush 完全相同，使不同隔离维度不共享同一 `PeriodicGate` 槽。维护三步是**反应式 then 链**，不是阻塞调用：

1. **`expireDailyFiles`** —— `fs.glob("*.md", MEMORY_DIR)`，跳过目录、以 `.` 开头的隐藏文件（含 `STATE_FILE`）与 `archive/`；对文件名能解析为 `LocalDate` 且早于 `now - dailyFileRetentionDays` 的日账，执行 `fs.move` 移入 `MEMORY_DIR/archive/`（**移动而非删除**，可回溯）；解析失败（非日期文件名）静默跳过。
2. **`consolidateMemory`** —— `consolidator == null` 直接 `Mono.empty()`；否则 `Mono.defer(() -> consolidator.consolidate(rc))`，异常 `onErrorResume` 只 `log.warn` 并继续。注意是全链 `then` 组合，**没有 `block()`**：合并仍在同一个后台链上异步推进，不会占住线程等 LLM。
3. **`pruneOldSessions`** —— `fs.glob("*.log.jsonl", AGENTS_DIR)`，按 `modifiedAt` 早于 `now - sessionRetentionDays` 的会话日志 `fs.delete` 删除（`modifiedAt` 缺失则跳过）。这一步是三条里唯一**真删**的——日账只归档，会话日志过期即弃；两类文件的布局与写者差异见 [会话日志分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/SessionLog.md)。

组合形状（三步串行、互不短路）：

```java
return Mono.fromRunnable(() -> expireDailyFiles(rc))
        .then(Mono.defer(() -> consolidateMemory(rc)))
        .then(Mono.<Void>fromRunnable(() -> pruneOldSessions(rc))
                .subscribeOn(Schedulers.boundedElastic()));
```

> 注意 `expireDailyFiles` 与 `MemoryConsolidator.readDailyEntries` 的耦合：前者归档时把文件移进 `archive/`，后者在合并时显式跳过名为 `archive` 的条目，因此被归档的日账不会再被合并进 `MEMORY.md`——归档即「已消费且冻结」。

### Reading Path: Three Tools

框架自动读 `MEMORY.md`（filesystem 优先，两层读——见 [上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md) `Context Construction`）；agent 也可主动调工具：

| 工具 | 落点 | 实现要点 |
| :--- | :--- | :--- |
| `memory_save` (`MemorySaveTool`) | 双写 `MEMORY.md` + 今日日账 | **唯一授权写入口**，系统提示词引导替代 `write_file`/`edit_file` |
| `memory_get` (`MemoryGetTool`) | 读指定 `path` + `startLine`/`endLine` 行范围 | 纯文件读取，按相对路径访问记忆文件 |
| `memory_search` (`MemorySearchTool`) | 遍历 `listMemoryFilePaths`（MEMORY.md + `memory/*.md`） | **纯关键词正则**（`Pattern.quote(query)` 大小写不敏感，逐行匹配），**不接 LLM、不 embedding**，返回 `Source: <path>#<line>: <content>` 带行号；可跨 Local/Sandbox/Store |

> 设计取舍：`memory_search` 用最朴素的子串/正则匹配而非语义检索——记忆文件本就是 LLM 可读的 Markdown，关键词命中 + 行号引用已足够 agent 定位，且零额外向量索引依赖，跨三种存储后端一致工作。

### Switches & Isolation（长期记忆开关）

- `disableMemoryHooks()` —— 关 flush + 后台维护（两套都关）。
- `disableMemoryTools()` —— 关 `memory_save`/`memory_get`/`memory_search`（以及 `session_search`）。
- `IsolationScope` 贯穿计时 key 与记忆数据命名空间：多租户/并发 session 的 flush 与合并各自串行化，互不被对方的节流槽或内存文件覆盖。

### 设计动机深析——为什么分两层而不是一层？

把"写入"和"沉淀"合到一个文件会遇到两难：要么每次保存都做去重合并（昂贵、且无法保留原始流水供重新吸收），要么不做合并（文件无限膨胀、检索噪声大）。AgentScope 用**日账 + 水位合并**解出这个两难：

- Layer 1 日账是"廉价保险"——append-only、无需 LLM 去重，保证**任何值得记的对话瞬间都被无损耗地捕获**；它还能被压缩前抽取、被归档冻结（移到 `archive/` 即不再参与合并，但保留可回溯）。
- Layer 2 `MEMORY.md` 是"精炼真相"——后台低频合并，受 `consolidationMaxTokens` 硬约束大小（默认 4000 token），保证**检索时噪点低、体积小**。

两层之间靠 `watermark`（`.consolidation_state`）衔接，合并只增量处理新日账。这种"高频低保真写 + 低频高保真沉淀"的分层，在日志系统（WAL + checkpoint）、数据库（redo log + 脏页刷盘）里是同样的经典范式——记忆子系统只是把它搬到了 LLM 语境。

## Managed Memory Store: 第三套体系（Service Layer）

除 harness 文件记忆与 deprecated core LTM 外，仓库还有第三套记忆架构——**builder 平台的托管记忆（Managed Memory Store）**。它是多租户、带版本、路径寻址的**共享知识文档库**，可挂载进 agent 工作区作为文件系统路由，由 agent 在运行时按需读取/（受限）写入。官方定位：维护产品术语、操作说明、稳定事实等「共享知识」，与 Chat 历史、Session 工作记忆、Issue 评论区分。其代码全部在 `agentscope-service`（builder 平台），与 harness 的本地 `MEMORY.md` 文件体系正交。

### Why Managed Memory Store（动机先行）

前面两套——`AgentState.context`（短期）与 harness 两层文件（长期、per-agent 工作区）——都**绑定单个 agent 的工作区**。但团队知识（产品术语表、操作手册）应当**跨 agent、跨租户复用**，且需要**版本管理与共享授权**。这正是托管记忆的定位：它不在 agent 工作区里长出来，而是作为独立多租户知识库存在，按需挂载。注意它与 harness `MEMORY.md` 的关键区别——后者是 agent 从对话里**自己沉淀**的，前者是**运营方预先维护、供多个 agent 共享读取**的。

### 数据模型（三个 JPA 实体）

| 实体 | 主键/标识 | 字段 | 含义 |
| :--- | :--- | :--- | :--- |
| `MemoryStoreEntity` | `storeId`（`mst_` + 随机） | `ownerId` / `name` / `description` / `createdAt` / `updatedAt` | 一个记忆库（知识库） |
| `MemoryEntity` | `memoryId`（`mem_` + 随机） | `storeId` / `path`(≤512) / `content` / `headVersion` / `createdAt` / `updatedAt` | 库内一篇文档，按 `path` 寻址 |
| `MemoryVersionEntity` | `memoryId` + `version` | `content` / `createdAt` | 每篇文档的**不可变版本快照** |

### CRUD 与版本化

`MemoryStoreService`（`service-common`）是 JPA 之上的 CRUD 中枢：

- `putMemory(ownerId, storeId, path, content)` —— 新建或覆盖一篇文档；`headVersion += 1`，并写一条 `MemoryVersionEntity`（版本快照）；同时刷新所属 `MemoryStoreEntity.updatedAt`。
- `getMemory` / `listMemories` / `deleteMemory`（连带删全部版本）/ `listVersions` / `deleteStore`（连带删库内全部文档与版本）。
- 命名约束：`storeId` 在 owner 内按 `name` 唯一（`existsByOwnerIdAndName` 冲突抛 409）；`path` 缺失抛 400。

### 访问控制与共享

- 资源类型键 `RESOURCE_TYPE = "memory_store"`；读/列/取需 `Tier.RUN`，写/删需 `Tier.EDIT`（`requireAccess(ownerId, storeId, tier)`）。
- 通过 `ResourceAccessService` 的 share grant 实现跨用户共享（owner/EDIT 可用 `listShares`）。

### 挂载：从库到工作区文件系统

`MemoryMountService`（`service-dataplane`）把 session 绑定的若干 `memoryStoreId` 解析成可挂载的 `MemoryStoreFilesystem`：

- 路由前缀 `memory-stores/{sanitizedStoreName}/`（`routePrefix`，`sanitize` 把非 `[a-zA-Z0-9._-]` 替换为 `_`）；系统提示里同时以概念别名 `/mnt/memory/{storeName}/` 展示。
- 挂载模式 `read_only` | `read_write`，默认 `read_write`；共享库通常按 `config.memoryAccess = {storeId: "read_write"}` 显式放开写权限。同名 Store 会抛 `IllegalArgumentException`（名称冲突）。
- `EnvironmentSpecFactory.applyMemoryStoreRoutes(builder, ownerId, filesystems)` 经 `HarnessAgent.Builder#filesystemRoute(prefix, fs)` 挂载；对 sandbox（`RoutedSandboxFilesystem`）与非 sandbox（`CompositeFilesystem`）两种模式都生效。

### 文件系统语义

`MemoryStoreFilesystem` 实现 harness 的 `AbstractFilesystem`，但有几点刻意简化：

- **扁平命名空间**：库没有真实子目录，`ls`/`grep`/`glob` 直接遍历全部 `memory` 路径，不解释层级目录语义。
- **纯文本**：不支持二进制上传/下载，记忆文档只能是文本。
- **写即直写**：每次工具调用都直接落到 `MemoryStoreService` 的 JPA，**没有本机磁盘物化**——`materialize` / `writeback` 已标 `@Deprecated` 且是 no-op（`MemoryStoreFilesystem` 每次写都 write-through），因此多并发 turn、缓存的 `HarnessAgent` 实例之间天然一致，无需显式写回。
- **写=新建、改=更新、只读拒绝**：`write(...)` 拒绝已存在路径（"Cannot write to ... because it already exists. Read and then make an edit, or write to a new path."）且 `isReadOnly()` 时返回 fail；`edit(...)` 同理拒绝只读挂载。

> **设计动机——为什么 write-through 无磁盘物化？** 托管记忆是多 agent、多 turn 共享的同一份知识库。若每个 agent 实例本地缓存一份再"写回"，就会陷入"谁先写回、缓存失效"的分布式一致性泥潭。AgentScope 选择**每次工具调用直写 JPA 真源**——代价是每次写多一次 DB 往返，收益是：**所有实例永远读同一份、无需缓存失效协议、天然一致**。对于"共享知识库"这种读多写少、且正确性优先于延迟的场景，这是划算的取舍。

### 工具：四个 `memory_store_*`

`ManagedMemoryTools`（`service-dataplane`）持一个 `Map<storeId, MemoryStoreFilesystem>`，注册为独立的 toolkit 挂进 `HarnessAgent`：

| 工具 | 作用 |
| :--- | :--- |
| `memory_store_list(storeId)` | 列出某挂载库内的文档（live JPA） |
| `memory_store_read(storeId, path[, offset, limit])` | 读单篇文档，支持分页 |
| `memory_store_write(storeId, path, content)` | 新建文档（已存在则失败；只读库失败） |
| `memory_store_edit(storeId, path, oldText, newText)` | 在文档内做字符串替换（只读库失败） |

> 与 harness 的 `memory_get`/`memory_search`（读本地 `MEMORY.md` + 日账、关键词正则、无 LLM）不同，托管记忆工具是**跨 session、跨 agent、带版本、多租户**的共享知识访问，且按 store 隔离、按 `storeId` 寻址。官方文档强调挂载的共享知识在「执行期间是只读的」——实现上对应默认 `read_only` 挂载模式，owner 可通过 `config.memoryAccess` 显式放开为 `read_write`。

### 接线位置

`HarnessAgentBuildService.applyManagedSessionBuildOptions` 是组装入口：

1. `memoryMountService.createResolvedFilesystems(client, sessionId, ownerId, resolved.memoryMounts(), access)` —— 生产路径用 `client.memoryDocuments(sessionId, storeId)` 作为 session 绑定的 `MemoryDocumentStore`（经 control-plane 路由到 data-plane）；本地/JPA 直连的 `createFilesystems(ownerId, ids)` 变体作为 fallback。
2. `environmentSpecFactory.applyMemoryStoreRoutes(b, buildOwnerId, filesystems)` —— 挂路由。
3. 非空时 `b.toolkit(new ManagedMemoryTools(filesystems))` —— 注册工具。
4. `memoryMountService.promptAppendix(mounts)` —— 在系统提示追加「Mounted Memory Stores」段，列出每个挂载的路径、`storeId` 与 `access` 模式；共享库默认只读。

```dot
digraph managed_memory {
  rankdir=TB;
  node [shape=box, style=rounded];

  SPEC [label="Session 配置\nmemoryStoreIds / defaultMemoryStoreIds", shape=note];
  BUILD [label="HarnessAgentBuildService\napplyManagedSessionBuildOptions", shape=octagon];
  MOUNT [label="MemoryMountService.createResolvedFilesystems\n→ MemoryStoreFilesystem[]\n路由 memory-stores/{name}/", shape=box];
  ROUTE [label="EnvironmentSpecFactory\n.applyMemoryStoreRoutes", shape=box];
  TOOLS [label="ManagedMemoryTools\n(list/read/write/edit)", shape=box];
  SVC [label="MemoryStoreService (JPA)\nputMemory 版本化 + 访问控制", shape=box];
  DB [label="MemoryStoreEntity\nMemoryEntity\nMemoryVersionEntity", shape=box];
  AGENT [label="HarnessAgent 运行时\n按需 memory_store_* 读写", shape=box];

  SPEC -> BUILD -> MOUNT -> ROUTE -> TOOLS -> AGENT;
  TOOLS -> SVC [dir=both, label="live JPA\nwrite-through"];
  SVC -> DB;
}
```

## Optional: Extension Memory Providers (LongTermMemory, Deprecated)

除上文 harness 文件式记忆外，仓库里还有一条**并行/前身的记忆架构线**：`io.agentscope.core.memory.LongTermMemory` 抽象及其三个远程后端实现（Mem0 / ReMe / Bailian）。整包 `@Deprecated(forRemoval = true, since = "2.0.0")`，javadoc 明确「long-term memory is removed；跨会话持久化请在应用层集成」——也就是说，harness 的 `MEMORY.md` + 日账文件体系正是它的 **v2 继任者**。但这套抽象与 `agentscope-extensions-mem/{mem0,reme,memory-bailian}` 三个模块仍存在于源码，可由 `ReActAgent.builder().longTermMemory(...).longTermMemoryMode(...)` 直接使用，故单独成章。

### 抽象与两种集成模式

`LongTermMemory` 接口只有两个 reactive 方法，全部返回 Reactor `Mono`：

- `Mono<Void> record(List<Msg> msgs)` —— 框架/agent 把消息写进长期记忆（实现自行抽取「值得记的」信息）。
- `Mono<String> retrieve(Msg msg)` —— 用消息内容作查询，返回相关记忆文本（通常注入系统提示作上下文）。

`LongTermMemoryMode` 决定集成方式：`AGENT_CONTROL`（agent 通过工具主动管）、`STATIC_CONTROL`（框架自动管）、`BOTH`（默认，二者结合）。两条路径的实现：

- **`StaticLongTermMemoryHook`**（STATIC_CONTROL / BOTH，`priority=50` 早插）：`PreCallEvent` 取**最后一条 USER 消息**作 query → `retrieve` → 命中后用 `LongTermMemoryTools.wrap()` 包成 `<long_term_memory>...</long_term_memory>` 注入一条 `name="long_term_memory"` 的 USER 消息到输入末尾；`PostCallEvent` 把 `memory.getMessages()` 全部 `record`。异步模式用专用 `Schedulers.newBoundedElastic(1, 3, "long-term-memory-record")`（1 worker、队列 3、饱和丢弃并 log），fire-and-forget 不阻塞回复。
- **`LongTermMemoryTools`**（AGENT_CONTROL / BOTH）：把核心 API 包成两个 `@Tool`——`recordToMemory(thinking, content[])` 与 `retrieveFromMemory(keywords[])`，后者把关键词拼成查询并 `wrap()` 结果；异常 `onErrorResume` 转为状态文本而非中断流。

### 三个后端实现对照

三者都实现同接口，但后端形态（语义向量 vs 工作区轨迹 vs 托管服务）与隔离维度各不相同：

| 维度 | `Mem0LongTermMemory` | `ReMeLongTermMemory` | `BailianLongTermMemory` |
| :--- | :--- | :--- | :--- |
| 后端类型 | Mem0（向量嵌入 + LLM 抽取） | ReMe（工作区轨迹 + LLM 抽取） | 阿里云百炼 DashScope（语义相似 + LLM 抽取） |
| 默认 base | 自建 `apiBaseUrl`（必填） | 自建 `apiBaseUrl`（必填） | `https://dashscope.aliyuncs.com` |
| 隔离维度 | `agentId` / `userId` / `runId` + 自定义 `metadata` 过滤 | `userId` → `workspaceId`（工作区隔离） | `userId` + `memoryLibraryId` / `projectId` / `profileSchema` |
| 写入过滤 | 仅非空文本、排除 `<compressed_history>`；角色 `USER/SYSTEM→user`、`ASSISTANT/TOOL→assistant` | 仅 `USER` 与纯 `ASSISTANT`（排除含 `ToolUseBlock`）、排除 `<compressed_history>` | 同 ReMe（仅 `USER`/纯 `ASSISTANT`，排除 `ToolUseBlock` 与 `<compressed_history>`） |
| 检索 | 语义搜索 `topK=5`，`onErrorReturn("")` | 取 `answer` 或 `memory_list`，`topK=5`，`onErrorReturn("")` | 语义 + `minScore=0.3`(默认)、`topK=10`，可选 rerank/judge/rewrite；record `onErrorComplete`、retrieve `onErrorReturn("")` |
| 资源 | — | — | `AutoCloseable`，`close()` 释放 client |
| 必填校验 | 至少 `agentName`/`userId`/`runName` 之一 | `userId` + `apiBaseUrl` | `apiKey` + `userId` |

> 关键差异：harness 文件记忆是**本地 Markdown + LLM 抽取 + 关键词检索（无 embedding）**，零外部依赖、跨 Local/Sandbox/Store 一致；而本节的三个 provider 是**远程服务 + 语义/向量检索**，record/retrieve 都是网络调用、`onErrorReturn("")` 容错。二者定位不同：前者是 v2 内建默认，后者适合需要语义检索或已接入 Mem0/百炼的团队。

### Diagram: Extension Provider Flow

```dot
digraph ExtensionMemory {
    rankdir=TB;
    node [shape=box, style=rounded];

    subgraph cluster_HOOK { label="STATIC_CONTROL / BOTH";
        pre [label="PreCall: retrieve(query)\nwrap <long_term_memory> → USER msg"];
        post [label="PostCall: record(allMessages)\n(async bounded 1w/3q)"];
    }
    subgraph cluster_AGENT { label="AGENT_CONTROL / BOTH";
        toolRec [label="recordToMemory tool"];
        toolRet [label="retrieveFromMemory tool"];
    }
    backend [label="LongTermMemory backend\n(Mem0 / ReMe / Bailian)", shape=box];
    agent [label="ReActAgent reasoning"];

    pre -> agent [dir=back, label="inject context"];
    agent -> post;
    agent -> toolRec;
    agent -> toolRet;
    toolRec -> backend;
    toolRet -> backend;
    backend -> pre [style=dashed, label="semantic search"];
}
```

## v2.0.5 Hardening: Conditional Commits

> [!NOTE]
> 本节单独锚定 tag **`v2.0.5`**（commit `5df96ea7`，2026-11-14 发布，最新 GA），片段全部取自该 tag 的 `agentscope-harness/.../agent/memory/` 与 `.../agent/middleware/`。主线各节仍是 `v2.0.4`（本地源码树：`agentscope-harness/.../agent/memory/`、`.../middleware/`、`.../tool/`、`agentscope-core/.../core/memory/`、`agentscope-service/.../builder/web/managed/`）。核对方式：逐文件比对两 tag 的 blob SHA——`MemoryConfig.java`（`557ad6f0`）与 `MemoryBackgroundTasks.java`（`4b1add9a`）两版相同；`MemoryConsolidator.java`（`e776323f` → `b48d0d74`）、`MemoryFlushManager.java`（`679eacb3` → `ba83aceb`）、`CompactionMiddleware.java`（`facd45b1` → `a8405f26`）三文件有实质变化。v2.0.5 一共补了两件事，本节只讲与长期记忆有关的那件：**给记忆写入加提交闸门**；另一件「给推理期的上下文溢出加就地恢复」属于压缩路径，见 [压缩分册的 Emergency Compaction](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Compaction.md?id=emergency-compaction-overflow-recovery-inside-a-reasoning-round)。

主线讲的是 v2.0.4 的「水位 + CAS + 先抽先存再压缩」。那套算法有个共同的隐含前提：**LLM 输出一旦拿到就提交**——摘要文本 strip 后非空就写 `MEMORY.md` 并推进水位，压缩结果一旦算出来就替换 context。v2.0.5 把这个前提拆掉了，因为它在真实模型上会出错：推理模型的输出可能是**长度截断**的（finish reason 报 limit），可能夹带非文本块，可能在写文件的中途被取消。后面所有闸门都是围绕这三种失败形态设的。

### Commit Gate: A Consolidation Result Must Earn Its Write

![合并提交闸门](img/memory-consolidation-commit-gate.svg)

图读法：旧版是「拿到输出 → strip → 非空即写 → 推进水位」两步；v2.0.5 在写之前插了一串闸门——**截断、非文本、空、超预算、已取消，任一命中就整份拒收**，`MEMORY.md` 与水位都不动；写入还要**读回确认**才推进水位。图右侧的「正文 / 水位不对称」框点出关键取舍：确认失败时正文可能已经变了，但水位留在原处，下一轮拿同一批日账重试。

流式聚合器不再是 `StringBuilder`，而是 `ConsolidationOutput`——它在聚合文本的同时记住终止信号、metadata 和「是否见过非文本块」：

```java
        return Mono.defer(
                () -> {
                    AtomicBoolean cancelled = new AtomicBoolean();
                    return model.stream(messages, null, null)
                            .reduce(
                                    new ConsolidationOutput(),
                                    (acc, chatResponse) -> {
                                        acc.accept(chatResponse);
                                        return acc;
                                    })
                            .flatMap(
                                    acc ->
                                            Mono.fromRunnable(
                                                            () ->
                                                                    commitConsolidation(
                                                                            rc, acc, maxChars,
                                                                            runStart, cancelled))
                                                    .subscribeOn(Schedulers.boundedElastic()))
                            .doOnCancel(() -> cancelled.set(true))
                            .then();
                });
```

注意提交被挪到 `boundedElastic` 上的 `Mono.fromRunnable`——提交阶段的阻塞 I/O（写文件 + 读回确认）不占事件循环线程；`doOnCancel` 翻转的 `cancelled` 是**每订阅独立**的，不是类字段。

`.accept` 里对内容块分类：`TextBlock` 才追加正文，`ThinkingBlock` 是推理模型的思考、**与 `MEMORY.md` 正文无关所以忽略**，其余任何块（tool / media / data / hint / null）都把整份结果标成不完整：

```java
        void accept(ChatResponse chunk) {
            if (chunk.getFinishReason() != null) {
                finishReason = chunk.getFinishReason();
            }
            if (chunk.getMetadata() != null && !chunk.getMetadata().isEmpty()) {
                metadata.putAll(chunk.getMetadata());
            }
            if (chunk.getContent() != null) {
                for (var block : chunk.getContent()) {
                    if (block instanceof TextBlock tb) {
                        if (tb.getText() != null) {
                            text.append(tb.getText());
                        }
                    } else if (!(block instanceof ThinkingBlock)) {
                        // Reasoning is separate from the MEMORY.md body; every other non-text
                        // block (tool, media, data, hint, or a null entry) makes the body
                        // incomplete, so the whole result must not be committed.
                        sawNonTextBlock = true;
                    }
                }
            }
        }
```

闸门本体是一段顺序 return，条件命中就「保留现有 `MEMORY.md` 与水位」：

```java
        String consolidated = acc.text().strip();
        if (FinishReasons.indicatesOutputLimit(acc.finishReason(), acc.metadata())) {
            log.warn(
                    "Consolidation output truncated (finish reason {}) —"
                            + " keeping existing MEMORY.md and watermark",
                    acc.finishReason());
            return;
        }
        if (acc.sawNonTextBlock()) {
            log.warn(
                    "Consolidation output contained non-text content blocks —"
                            + " keeping existing MEMORY.md and watermark");
            return;
        }
        if (consolidated.isBlank()) {
            log.warn("Consolidation produced empty output, skipping");
            return;
        }
        if (consolidated.length() > maxChars) {
            log.warn(
                    "Consolidation output of {} chars exceeds the {}-char body"
                            + " target — keeping existing MEMORY.md and watermark",
                    consolidated.length(),
                    maxChars);
            return;
        }
```

四道闸门之后是**两次**取消检查，夹住写文件动作：

```java
        // The scheduled subscription can interrupt shared-lock waiting. The per-subscription
        // guard also survives IO implementations that swallow scheduler interruption.
        if (cancelled.get()) {
            return;
        }
        // No cross-store transaction: an unconfirmed body may change, but ledgers remain eligible.
        if (!workspaceManager.writeMemoryFileUtf8AndConfirm(
                rc, "MEMORY.md", consolidated, cancelled::get)) {
            log.warn(
                    "MEMORY.md write could not be confirmed — keeping"
                            + " watermark so the next run retries");
            return;
        }
        // No rollback once physical body IO has begun; progress can still stop.
        if (cancelled.get() || Thread.currentThread().isInterrupted()) {
            return;
        }
        writeWatermark(rc, runStart);
```

为什么写后还要再查一次取消？源码注释给出的理由是「physical body IO 一旦开始就没有回滚」——所以能做的只是在**推进水位**这个「进度标记」上刹车：正文可能已经写进去了，但水位不动，下一轮合并会把同一批日账再读一遍重新蒸馏。这是一种刻意的**重复覆盖优于丢失**的取舍。

还有一条容易被误读的边界：`maxMemoryTokens` 是**正文目标**，写在提示词里、也用来校验提交后的正文长度（`maxChars = maxTokens × 4`），但**没有**作为模型 API 的输出上限传入。javadoc 解释了原因：推理模型的 API 上限必须同时容纳思考 token，把两者划等号要么让正文被挤没、要么把上限撑得虚高。

### The Quiet Change: Flush File API Rename

`MemoryFlushManager` 在 v2.0.5 的算法与 v2.0.4 完全相同，只换了两处文件 API：`appendUtf8WorkspaceRelative` → `appendMemoryFileUtf8`，`readManagedWorkspaceFileUtf8` → `readMemoryFileUtf8`。这不是行为变化，但会打断「按老方法名在源码里搜写入点」的习惯——主线 `Passive Extraction` 一节描述的是 v2.0.4 的方法名。

### Why This Shape

- **提交闸门保护的是「记忆污染」而不是「写入失败」**：截断的摘要、夹了工具调用的正文一旦写进 `MEMORY.md`，后面每一轮都会把它当权威上下文读回来，错误会被反复放大；所以宁可整份拒收、下一轮重做，也不写入一份「看起来差不多」的记忆。
- **水位与正文刻意不对称**：正文允许重复覆盖（可能已被写入），水位只在读回确认后前进——用「进度标记滞后」换取「不会因确认失败而永久跳过一批日账」。这与主线 CAS 只锁 watermark 不锁正文是同一个哲学的延续。
- **取消检查放在写前后两处**：因为写文件没有回滚，唯一能撤销的只有「进度」。这类 partial commit 在跨文件系统（Local / Sandbox / Store）场景下无法做成事务，只能用最终一致兜底。

### Not Verified

1. **`attempt` 槽的装配层注入**：`v2.0.5` 的 `ReActAgent.java` 在推理作用域写入了 `InterruptControl.class` 与 `ReasoningContext.class` 两个 context key，但未找到按 `CompactionMiddleware` 实例写入恢复机会的代码；五参数构造器的调用点本轮未追到 Harness builder，故恢复分支是否在默认 `HarnessAgent` 下可达，未证实（该问题属于压缩路径，详见 [压缩分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Compaction.md?id=emergency-compaction-overflow-recovery-inside-a-reasoning-round) 的未决项）。
2. **`writeMemoryFileUtf8AndConfirm` 的读回实现**：确认语义来自 javadoc 与调用点，该方法的具体实现在 `WorkspaceManager`，本轮未展开。
3. **`v2.1.0-beta2` 是否继续加固记忆写入**：beta 线未纳入基线。

## Appendix: The Flush And Consolidation Prompts

### Flush Prompt（`MemoryFlushManager.DEFAULT_FLUSH_PROMPT`）

SYSTEM 提示，纯文本无占位符。核心指令：

- 角色：memory extraction assistant，把对话里"值得记住"的事实抽成 **markdown 无序列表**，每条独立自包含（带日期/人名/具体值）。
- 空内容则回复精确字符串 **`NO_REPLY`**（`flushMemories` 据此判定不落盘）。
- 引导抽取的类别：用户偏好/个人信息、项目决策、关键技术决策 + 理由、承诺/截止日/待办、关系上下文（谁负责什么）。
- 忽略：日常寒暄、工具调用、瞬时状态更新。
- **写入目标纪律**（最易踩坑）：明确告知模型"你在写**今天的日账** `memory/YYYY-MM-DD.md`，不是 `MEMORY.md`"；`MEMORY.md` 仅作只读上下文，"don't restate facts already covered by MEMORY.md or today's earlier entries"；每条 bullet 独立以便单独检索。

### Consolidation Prompt（`MemoryConsolidator.DEFAULT_CONSOLIDATION_PROMPT`）

SYSTEM 提示，含**恰好两个 `%d`**（`maxTokens`、`maxChars = maxTokens × 4`，由 `String.format` 注入，`MemoryConfig` 构建期校验，否则 `IllegalArgumentException`）。核心指令：

- 角色：memory consolidation assistant，拥有 `MEMORY.md` 这一"跨天、跨会话的唯一事实真源"，保持稳定、权威。
- 输入二选：① 当前 `MEMORY.md`；② 上次合并以来新增的日账。
- 规则：**提升** durable & reusable 的事实，**去重**（新条目复述已有内容就跳过）、**合并**同主题成带小标题的段落、**更新/删除**被新条目取代的过期信息。
- 输出**完整的新 `MEMORY.md`**（非 diff），总长在 `%d` tokens（约 `%d` chars）内，裁剪时优先近期 + 高频引用。


## Appendix: Memory Data Flow & Scheduling

```dot
digraph MemoryFlow {
    rankdir=TB;
    node [shape=box, style=rounded];

    subgraph cluster_L1 { label="Conversation";
        conv [label="AgentState.context\n(USER/ASSISTANT/TOOL msgs)"];
    }

    subgraph cluster_WRITE { label="Write paths";
        flushMW [label="MemoryFlushMiddleware\n(onComplete signal, fire-and-forget)"];
        flushMgr [label="MemoryFlushManager.flushMemories\n(LLM extract NEW facts, dedupe vs MEMORY.md+daily)"];
        saveTool [label="MemorySaveTool.memorySave\n(double-write, only sanctioned entry)"];
        daily [label="memory/YYYY-MM-DD.md\n(Layer 1: append-only daily ledger)", shape=box];
    }

    subgraph cluster_MERGE { label="Consolidation";
        maintMW [label="MemoryMaintenanceMiddleware\n(throttled, background)"];
        consolidator [label="MemoryConsolidator.consolidate\n(watermark + LLM merge/dedupe/trim)"];
        cas [label="Watermark CAS + file fallback\n(MAX_CAS_RETRIES)"];
        memory [label="MEMORY.md\n(Layer 2: curated, bounded)", shape=box];
    }

    subgraph cluster_READ { label="Read paths";
        getTool [label="memory_get\n(path + line range)"];
        searchTool [label="memory_search\n(keyword regex, no LLM)"];
    }

    conv -> flushMW -> flushMgr -> daily;
    saveTool -> daily;
    saveTool -> memory;
    maintMW -> consolidator -> daily [dir=back];
    consolidator -> memory;
    consolidator -> cas;
    memory -> flushMgr [style=dashed, label="dedupe context"];
    daily -> searchTool;
    memory -> getTool;
    memory -> searchTool;
}
```

上面这张静态图给出全貌；下面是可交互版本（基于 v2.0.4 harness 源码构建，v2.0.5 逐场景复核一致）。切换五个场景，可高亮该场景实际流经的节点与路径，并在下方即时给出源码级关键事实。**注意两条最易踩的边界**：① `flushMemories` 把 `MEMORY.md` 与当日日账都作为**只读去重上下文**喂给抽取 LLM，但写入**只碰 daily、不碰 MEMORY.md**（`MemoryFlushManager` 的 flush 路径）；② `memorySave` 是唯一被认可的**显式双写入口**（同时追加 daily + 写 MEMORY.md），模型不应直接 `write_file` 改这两个文件。压缩主线（summarize + offload）在短期 context 内独立收敛，不写这两个文件。

<div class="mf-root">
<h2 class="mf-sr">三层记忆数据流交互图：切换场景可高亮从短期 context 到日账、长期记忆与读取工具的流经路径</h2>
<style>
.mf-root{--bg:#ffffff;--bg2:#f6f7f9;--fg:#1a1a1a;--fg2:#52525b;--bd:#e4e4e7;--bl:#185fa5;--bl50:#e6f1fb;--tl:#0f6e56;--tl50:#e1f5ee;font-family:system-ui,-apple-system,sans-serif;color:var(--fg);}
@media (prefers-color-scheme:dark){.mf-root{--bg:#1e1e1e;--bg2:#27272a;--fg:#e4e4e7;--fg2:#a1a1aa;--bd:#3f3f46;--bl:#85b7eb;--bl50:#12283f;--tl:#5dcaa5;--tl50:#0d2a22;}}
.mf-sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap;}
.mf-scenes{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px;}
.mf-btn{cursor:pointer;font-size:12px;padding:7px 11px;border-radius:8px;border:.5px solid var(--bd);background:var(--bg);color:var(--fg2);transition:border-color .12s,background .12s;}
.mf-btn:hover{border-color:var(--bl);}
.mf-btn.act{border-color:var(--bl);background:var(--bl50);color:var(--bl);}
.mf-path{background:var(--bg2);border:.5px solid var(--bd);border-radius:10px;padding:11px 13px;font-size:12.5px;line-height:1.65;margin-bottom:12px;}
.mf-path .k{color:var(--fg2);}
.mf-path .v{color:var(--fg);}
.mf-bands{display:flex;flex-direction:column;gap:8px;margin-bottom:12px;}
.mf-band{background:var(--bg2);border-radius:10px;padding:10px 12px;}
.mf-bh{font-size:11.5px;color:var(--fg2);margin-bottom:8px;display:flex;justify-content:space-between;}
.mf-row{display:flex;flex-wrap:wrap;gap:8px;}
.mf-node{border-radius:8px;padding:8px 11px;min-width:150px;border:.5px solid var(--bd);background:var(--bg);opacity:.35;transition:opacity .15s,border-color .15s,background .15s;}
.mf-node.on{opacity:1;}
.mf-node.on.proc{border-color:var(--bl);background:var(--bl50);}
.mf-node.on.store{border-color:var(--tl);background:var(--tl50);}
.mf-nt{font-size:12px;font-weight:500;}
.mf-node.on.proc .mf-nt{color:var(--bl);}
.mf-node.on.store .mf-nt{color:var(--tl);}
.mf-ns{font-size:11px;color:var(--fg2);margin-top:3px;line-height:1.4;}
.mf-note{font-size:12px;color:var(--fg2);line-height:1.65;border-left:2px solid var(--bl);padding:2px 0 2px 11px;}
.mf-note b{color:var(--fg);font-weight:500;}
</style>
<div class="mf-scenes" id="mf-scenes"></div>
<div class="mf-path"><span class="k">当前数据流 › </span><span class="v" id="mf-path"></span></div>
<div class="mf-bands" id="mf-bands"></div>
<div class="mf-note" id="mf-note"></div>
</div>
<script>
(function(){
var sc=document.currentScript,root=sc&&sc.closest?sc.closest('.mf-root'):null;
if(!root){var rs=document.querySelectorAll('.mf-root');root=rs[rs.length-1];}
if(!root)return;
var NODES={
 conv:{t:'AgentState.context',s:'USER / ASSISTANT / TOOL',store:0},
 flushMW:{t:'MemoryFlushMiddleware',s:'onComplete 信号 · fire-and-forget',store:0},
 flushMgr:{t:'flushMemories',s:'LLM 抽新事实 + 对两层去重',store:0},
 saveTool:{t:'memorySave',s:'double-write · 唯一认可入口',store:0},
 daily:{t:'memory/YYYY-MM-DD.md',s:'Layer 1 · append-only 日账',store:1},
 memory:{t:'MEMORY.md',s:'Layer 2 · curated, bounded',store:1},
 maintMW:{t:'MemoryMaintenanceMiddleware',s:'throttled · background',store:0},
 consolidator:{t:'consolidate',s:'watermark + LLM merge/dedupe/trim',store:0},
 cas:{t:'Watermark CAS',s:'MAX_CAS_RETRIES=5 · file fallback',store:0},
 getTool:{t:'memory_get',s:'path + line range',store:0},
 searchTool:{t:'memory_search',s:'keyword regex · 无 LLM',store:0}
};
var BANDS=[
 {n:'Conversation',sub:'短期 · 唯一真源',ids:['conv']},
 {n:'Write paths',sub:'两条写入路径',ids:['flushMW','flushMgr','saveTool']},
 {n:'Storage',sub:'两层文件',ids:['daily','memory']},
 {n:'Consolidation',sub:'后台合并',ids:['maintMW','consolidator','cas']},
 {n:'Read paths',sub:'取回',ids:['getTool','searchTool']}
];
var SCENES=[
 {k:'all',label:'全部',nodes:Object.keys(NODES),path:'context ⇢ 写入 ⇢ 两层文件 ⇢ 合并 ⇢ 读取（压缩主线在 context 内独立收敛）',note:'四套写入路径最终都落到 <b>daily</b> 与 <b>MEMORY.md</b> 两个文件点；压缩主线（summarize + offload）在短期 context 内独立收敛，不写这两个文件。'},
 {k:'flush',label:'对话写入 · flush',nodes:['conv','flushMW','flushMgr','daily','memory'],path:'conv → MemoryFlushMiddleware → flushMemories → daily　┄ memory ⇢ flushMgr（只读去重上下文）',note:'flushMemories 把 MEMORY.md + 当日 daily 喂给抽取 LLM 做去重，但写入<b>只碰 daily，不碰 MEMORY.md</b>。'},
 {k:'save',label:'主动保存 · saveTool',nodes:['saveTool','daily','memory'],path:'memorySave → daily　+　memorySave → MEMORY.md（double-write）',note:'memorySave 是<b>唯一被认可的显式写入口</b>，一次调用同时追加 daily ledger 并写 MEMORY.md。'},
 {k:'consolidate',label:'后台合并 · consolidation',nodes:['maintMW','consolidator','cas','daily','memory'],path:'MemoryMaintenanceMiddleware → consolidate ← daily（watermark 后）→ MEMORY.md（覆盖写）→ CAS 推进水位',note:'读 watermark 之后修改过的 daily，LLM merge/dedupe/trim 后覆盖 MEMORY.md；CAS 最多 <b>5 次重试</b> + 文件回退。'},
 {k:'read',label:'读取 · read',nodes:['daily','memory','getTool','searchTool'],path:'daily → memory_search　│　MEMORY.md → memory_get / memory_search',note:'memory_get 按路径 + 行范围读；memory_search 走关键词正则、<b>不经过 LLM</b>。模型只能经这两个工具取回长期记忆。'}
];
var cur='all';
var sBox=root.querySelector('#mf-scenes'),bBox=root.querySelector('#mf-bands'),pEl=root.querySelector('#mf-path'),nEl=root.querySelector('#mf-note');
SCENES.forEach(function(s){var b=document.createElement('button');b.className='mf-btn';b.textContent=s.label;b.onclick=function(){cur=s.k;render();};sBox.appendChild(b);});
BANDS.forEach(function(band){var bd=document.createElement('div');bd.className='mf-band';var h=document.createElement('div');h.className='mf-bh';h.innerHTML='<span>'+band.n+'</span><span>'+band.sub+'</span>';bd.appendChild(h);var row=document.createElement('div');row.className='mf-row';band.ids.forEach(function(id){var n=NODES[id];var c=document.createElement('div');c.className='mf-node '+(n.store?'store':'proc');c.setAttribute('data-id',id);c.innerHTML='<div class="mf-nt">'+n.t+'</div><div class="mf-ns">'+n.s+'</div>';row.appendChild(c);});bd.appendChild(row);bBox.appendChild(bd);});
function render(){
 var s=SCENES.filter(function(x){return x.k===cur;})[0];
 Array.prototype.forEach.call(sBox.children,function(b,i){b.className='mf-btn'+(SCENES[i].k===cur?' act':'');});
 Array.prototype.forEach.call(bBox.querySelectorAll('.mf-node'),function(c){var on=s.nodes.indexOf(c.getAttribute('data-id'))>=0;c.className='mf-node '+(c.classList.contains('store')?'store':'proc')+(on?' on':'');});
 pEl.textContent=s.path;
 nEl.innerHTML=s.note;
}
render();
})();
</script>


## Links

- [记忆总览](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)：五层模型与"单向派生"的总纲
- [压缩分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Compaction.md)：prefix 被移出 context 前如何触发本册的 flush
- [会话日志分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/SessionLog.md)：日账与会话 JSONL 的协调清理、命名空间隔离
- [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md)：`memory/` 与 `MEMORY.md` 在文件系统里的位置与权限
- [技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md)：同为"文件即能力"的另一种装配
- [服务分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Service.md)：托管记忆库所在的服务层

## References

- [AgentScope Java v2.0.5 — harness/MemoryConsolidator.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/memory/MemoryConsolidator.java)
- [AgentScope Java 工作区](https://java.agentscope.io/v2/zh/docs/harness/workspace)
- [AgentScope Java 托管记忆（Service Memory）](https://java.agentscope.io/v2/zh/service/memory)

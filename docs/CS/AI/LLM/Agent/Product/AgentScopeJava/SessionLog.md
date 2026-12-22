## Introduction

本册讲**会话历史落盘**：`agents/<id>/sessions/*.jsonl` 主日志与 `.log.jsonl` 诊断日志的结构、写入时机、检索路径，以及跨机同步的物理细节。它是"可恢复/可审计/可搜索"三个需求的兑现处，也是压缩动作的归档目的地。

与 [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md) 的分工要分清：那本讲**会话键与状态存储**（`sessionId` 怎么来、`AgentStateStore` 怎么存当前态），本册只讲**历史转录**——已经发生过的事如何按序追加、如何被搜索、如何与日账协调清理。

两句先记住的话：转录是**回合结束时追加**（不是逐条实时写），截断点与压缩点对不上；`CompactionEntry` 这个类型在库内预留但当前不写，压缩真正落在 `MessageEntry` 与 `context` 替换上。

## Session Persistence: Session JSONL

长期记忆解决"跨会话沉淀"，但还有一类数据——**单会话的完整历史**——既不该进长期记忆（太噪、太私密、随会话失效），又必须可靠保存：用于 Operate 审计、会话恢复（resumption）、以及 `session_search`/`session_history` 检索。这就是会话持久化层的职责，且它**独立于记忆开关**。

### Why Session Persistence（动机先行）

注意一个设计选择：**会话历史落盘与记忆抽取解耦**。`TranscriptMiddleware` 类注释明确：它**即使 `disableMemoryHooks` 置位也照常接线**。原因是——记忆可关，但"会话历史完整、可恢复、可审计"是不可关的底线。一个关了记忆的 agent，重启后仍应能从 session 文件恢复对话，而非一片空白。因此会话持久化走自己独立的触发路径（agent stream 尾部），与记忆的 `MemoryFlushMiddleware` 互不依赖。

![Session Log：尾部接线、双文件与两个消费者](img/session-log-io.svg)

图读法：上排是写入的三个环节——接线点在流的尾部（只认 `onComplete`）、写入靠 entry-id 幂等（所以压缩救回的前缀与回合转录可以共用一条路径）、下游有两个精度不同的消费者；下排是落盘形态，两个 `.jsonl` 一个跟着压缩结果、一个永不压缩，加一份只给列表页用的索引。右下角两块是两处最容易误读的校准：`CompactionEntry` 与 `SessionFreshnessEvaluator` 都是"库里预留、实际未接线"。据此可以回答一个常见疑问——**压缩之后还能查到原文吗？能，查的是 `.log.jsonl`**。

### Session JSONL & Memory Daily Ledger: Coordinated Cleanup & Namespace Isolation

harness 的「跨调用/长期状态」实际分布在**两棵独立文件树**：`memory/`（长期记忆，跨 session 累积）与 `agents/<agentId>/sessions/`（单会话完整历史）。二者清理策略与物理布局都不同，但都由 `MemoryMaintenanceMiddleware` 的同一轮维护按序处理。

**双文件会话模式（`SessionTree`，借鉴 pi-mono mom）**：

```
agents/<agentId>/sessions/<sessionId>.jsonl      — LLM context（compacted，模型实际看到的版本）
agents/<agentId>/sessions/<sessionId>.log.jsonl   — full history（append-only，never compacted）
agents/<agentId>/sessions/sessions.json           — 会话索引（sessionId → summary + updatedAt）
```

`SessionTree` 同时维护两者：`logFile = contextFile.resolveSibling(baseName + ".log.jsonl")`，`flush()` 落 `contextFile` 并同步落 `logFile`（dual-file pattern for grep-ability）。写入由 `SessionTranscriptWriter.appendMessages` 触发（幂等：按 stable entry id 去重，更新 `sessions.json`），调用方是 **Compaction offload** 与 **`TranscriptMiddleware`（turn boundary）**——后者独立于更早的 `MemoryFlushManager`，类注释明确「transcript completeness must not depend on memory-flush triggers」。

**协同清理（`MemoryMaintenanceMiddleware.doMaintenance`，同样挂 onComplete 信号，throttle `minGap=30min`）三步按序**：

1. `expireDailyFiles` —— `fs.glob("*.md", MEMORY_DIR)`，按 `LocalDate.now() - dailyFileRetentionDays(90)` 把超期日账 **移动** 到 `MEMORY_DIR/archive/`（移动非删除；`archive/` 被 consolidate 的 `readDailyEntries` 显式跳过 → 归档即冻结）。
2. `consolidateMemory` —— `Mono.defer(() -> MemoryConsolidator.consolidate(rc))`（LLM 合并日账 → `MEMORY.md`），`consolidator == null` 则跳过；**不是 `.block()`**，合并仍在后台链上异步完成。
3. `pruneOldSessions` —— `fs.glob("*.log.jsonl", AGENTS_DIR)`，按 `Instant.now() - sessionRetentionDays(180)` 删超期 `.log.jsonl`（按 `fi.modifiedAt()`）。

> **关键区别**：`pruneOldSessions` 的 glob 只匹配 `*.log.jsonl`（完整历史），**不删** `.jsonl`（compacted context）。也就是说维护清理只针对「永不压缩的全量日志」，session 的 compacted context 不在 prune 范围——它随 session 整体或他路清理，且需保留给后续 compaction 引用。记忆日账是「移动归档（保留）」，会话全量日志是「删除（丢弃）」，二者策略相反，但因位于 `memory/` 与 `agents/` 两棵独立树、glob 范围不重叠而互不干扰。

**命名空间隔离（两层正交）**：

- **物理前缀（可选）**：`WorkspaceManager.resolveRuntimeDataPath(rc, rel)` 经 `namespaceFactory.getNamespace(rc)` 在相对路径前加命名空间前缀（如 `userId`/`tenant`）。默认 `namespaceFactory == null` → 不加前缀（单机）。所以隔离是**可选的物理隔离**，一旦配置，`memory/` 与 `agents/` 都落在该前缀下。
- **逻辑隔离（memory 专用）**：`memory/` 下由 `IsolationScope`（USER / SESSION / AGENT / GLOBAL）决定文件命名，配合上面的物理前缀；`agents/<agentId>/sessions/` 则由 `agentId + sessionId` 隔离（配合物理前缀）。
- **节流维度对齐**：`MemoryMaintenanceMiddleware` 与 `MemoryFlushMiddleware` 的 `timerKeyFor` / `compositeTimerKey` 用**完全相同**的映射（USER→`userId` / SESSION→`sessionId` / AGENT,GLOBAL→`""`），使节流窗口与「记忆数据命名空间」对齐——隔离维度相同的调用共享一个 throttle slot，从而串行化在共享记忆文件上的写；同时维护前缀 `memory-maintenance:` 与 flush 前缀 `memory-flush:` 区分，即使共用 `PeriodicGate` 也互不抢占。

> **关系澄清**：`memory/`（日账 + `MEMORY.md`）是**跨 session 累积的长期记忆**；`agents/<agentId>/sessions/` 是**单会话完整历史**。两者都受 `namespaceFactory` 物理隔离影响（若配置），但清理语义相反（归档 vs 删除），且 `session_search` / `session_history` 工具读的是 `.log.jsonl` 全量日志——即使上下文已被压缩成摘要，agent 仍能查到原始消息。

```dot
digraph session_mem {
  rankdir=TB;
  node [shape=box, style=rounded];

  NS [label="namespaceFactory (可选物理前缀: userId/tenant)", shape=note];
  MEMTREE [label="memory/ — 跨session长期记忆\n• YYYY-MM-DD.md (日账, 只追加)\n• MEMORY.md (策划记忆, 唯一写者)\n• archive/ (归档冻结)", shape=box];
  SESSIONTREE [label="agents/<agentId>/sessions/ — 单会话完整历史\n• <sessionId>.jsonl (compacted context)\n• <sessionId>.log.jsonl (full history, append-only)\n• sessions.json (索引)", shape=box];

  MAINT [label="MemoryMaintenanceMiddleware\nonComplete signal + throttle(30min)", shape=octagon];
  MAINT -> MEMTREE [label="1.expireDailyFiles: 日账移动→archive/\n2.consolidate: 日账→MEMORY.md"];
  MAINT -> SESSIONTREE [label="3.pruneOldSessions: 删超期 .log.jsonl (不删 .jsonl)", style=dashed];

  NS -> MEMTREE [style=dotted, label="物理隔离前缀"];
  NS -> SESSIONTREE [style=dotted, label="物理隔离前缀"];
}
```

### TranscriptMiddleware: Tail-Of-Stream Wiring & boundedElastic

上一节讲了 `SessionTree.flush()` 底层双文件 append；本节讲透**谁、在何时**触发 `appendMessages`——即 `TranscriptMiddleware.onAgent` 如何把 transcript 写入挂到 agent 事件流的尾部。

**接线骨架（`onAgent`）**

```java
return next.apply(input)                       // agent 正常执行，产出全部 AgentEvent
    .concatWith(                               // ← 追加到事件流【末尾】，不阻塞响应
        Mono.defer(() -> appendTranscript(agent, rc))
            .subscribeOn(Schedulers.boundedElastic())  // 阻塞 I/O 在弹性池，不占事件循环
            .onErrorResume(e -> { log.warn("Transcript append failed: {}", e.getMessage());
                                 return Mono.empty(); })
            .then(Mono.<AgentEvent>empty()));  // 把 Mono<Void> 转空事件流，不向流注入事件
```

- **`concatWith` 是关键时序**：transcript 追加发生在 agent 已吐出最终响应**之后**，所以落盘**不阻塞流式响应返回**——用户先拿到答案，会话历史随后异步落盘。
- **`Mono.defer`** 把实际 `appendTranscript` 延迟到 `concatWith` 订阅时才执行（即 agent 流结束后），避免在前置阶段提前触发。
- **`Schedulers.boundedElastic()`**：`appendTranscript` 内部 `SessionTranscriptWriter.appendMessages` 是**同步阻塞文件 I/O**，用弹性线程池承载，避免阻塞 reactor 事件循环线程。
- **`.then(Mono.<AgentEvent>empty())`**：把 `Mono<Void>` 收口为"无额外事件"，确保 transcript 写入不会向 `Flux<AgentEvent>` 注入多余事件（否则下游可能误判多了一个事件）。

**`appendTranscript` 取数**

```java
AgentState state = RuntimeContext.resolveAgentState(rc, agent);
List<Msg> messages = state.getContext();        // 整个 context（= 压缩后的 context：summary + tail）
String agentId = (agent instanceof HarnessAgent h && h.getAgentId() != null) ? h.getAgentId() : agent.getName();
String sessionId = rc.getSessionId() != null ? rc.getSessionId() : "default";
new SessionTranscriptWriter(...).appendMessages(rc, messages, agentId, sessionId);
```

- 落盘的是 `state.getContext()`——即**压缩后的 context**（summary + tail）。这解释了为什么 `session_search` 能枚举到原始消息（被裁掉的前缀已由 `offloadMessages` 救回 `.jsonl`，而 transcript 这里只写压缩态）。
- `agentId` 优先 `HarnessAgent.getAgentId()`（stable id），否则回退 `agent.getName()`；`sessionId` 缺失降级 `"default"`。

**与 memory flush 解耦（独立性）**

类注释明确：TranscriptMiddleware **即使 `disableMemoryHooks` 置位也照常接线**。会话历史落盘独立于记忆抽取/合并，保证 Operate / `SessionSearchTool` / 会话恢复始终有完整历史——记忆的开关不影响会话审计与可恢复性。

### Transcript Write & Search Path

**写入链（独立于 memory flush）**：`TranscriptMiddleware.onAgent` 用 `concatWith`（而非 `doOnComplete`）把 `appendTranscript` 串接在 agent stream 尾部、`subscribeOn(boundedElastic)`；`agentId` 优先取 `HarnessAgent.getAgentId()`（stable id），否则 `agent.getName()`；`sessionId` 取 `rc.getSessionId()` 否则 `"default"` → `SessionTranscriptWriter.appendMessages(rc, state.getContext(), agentId, sessionId)`。

`appendMessages` 内部：`resolveSessionContextFile(.jsonl)` → `SessionTree(contextFile, ws, fs, index, contextRelPath).setRuntimeContext(rc).setTranscriptStore(store, TranscriptRef(tenant, agentId, sessionId))` → `load()`（本地读 context；本地缺失则先从远程镜像 restore）→ `syncFromRemote()` → 按 stable entry id 去重（`deriveEntries` 生成 `MessageEntry`/`ToolUseEntry`/`ToolResultEntry`，输入 > 500 字符、输出 > 1000 字符截断并带 `truncated` + `originalSize`）→ `tree.append()` → `flush()` → `updateSessionIndex`。Compaction 的 offload 走的正是**同一条** `appendMessages` 路径。

**检索三工具（`SessionSearchTool`，纯本地、零网络）**：

| 工具 | 读哪个文件 | 关键行为 |
| :--- | :--- | :--- |
| `session_search(query, agentId?, maxResults=10)` | 枚举 `*.log.jsonl`，但**内容读 `.jsonl`** | `listLogFiles` 按 `SESSION_LOG_EXT` 枚举（指定 agentId 只扫该 agent 的 `sessions/`，否则扫所有 agent 目录）；每个 logFile 用 `resolveSibling` 把 `.log.jsonl` 换成 `.jsonl` 构造 `SessionTree(contextFile, ws, null)` + `load()`，遍历 `getAllEntries()` 做 `toLowerCase().contains(query)` 匹配；结果前缀用 **logFile** 的 workspace-相对路径 + entry id + 角色标签，预览 200 字符 |
| `session_list(agentId)` | 优先 `sessions.json`，fallback 本地 `.jsonl` | 先 `readManagedWorkspaceFileUtf8`（两层：remote → local）读会话索引；为空则列举本地 `.jsonl`（`SESSION_CONTEXT_EXT`） |
| `session_history(agentId, sessionId, lastN=20)` | `.jsonl`（legacy fallback `.json`） | `resolveSessionContextFile` → `load()` → `getMessageEntries()` 取最后 `lastN` 条，每条截断 500 字符；`.jsonl` 不存在时 fallback 到已废弃的 `.json` |

**`.log.jsonl` vs `.jsonl` 的真实分工（关键订正）**：`SessionTree.flush()` 对两者 **append 同一批 entries**，所以正常情况下内容相同；真正的差异只出现在三处——① session compaction：写入 `CompactionEntry`（`firstKeptEntryId` / `summaryEntryId`），`buildContext()` 据此返回 `[summary] + firstKept 起的 MessageEntry` 压缩视图；② 远程合并 `mergeRemoteEntries`：`overwriteFile(contextFile, merged)` **重写 context**，而 `appendToFile(logFile, remoteNewEntries)` 只追加增量；③ `syncFromLog()` 把 log 里有、context 里没有的（离线期间追加的）entries 回填进内存。

因此 `.log.jsonl` 的价值是**「grep-ability」**（类注释原话，dual-file pattern from pi-mono mom）+ 离线回填 + 作为 `session_search` 的**枚举源**；而 `.jsonl` 是 LLM-facing 的 canonical context，检索时**实际被读取的是它**。这也解释了清理与检索的张力：`pruneOldSessions` 删 `.log.jsonl` 会让该 session **不再被 `session_search` 枚举到**（但 `session_history` 仍可读 `.jsonl`），而 `.jsonl` 不在 prune 范围内。

**远程分段持久化（`TranscriptStore`）**：与 `BaseStore`（文档 KV）正交，写**不可变分段**以避免并发覆盖：`appendSegment(ref, seqStart, seqEnd, writerId, jsonl)`，key layout `{tenant}/{agentId}/{sessionId}/events/{seqStart}-{seqEnd}-{writerId}.jsonl`；`listSegments` 按 `seqStart` 升序，`syncFromTranscriptStore` 按段合并并按 entry id 去重。`withRuntimeContext(rc)` 让 namespace-scoped 后端把段路由到 caller 的 namespace。实现为 `FilesystemTranscriptStore` / `ObjectStoreTranscriptStore`；镜像是 fire-and-forget，跑在 daemon 单线程 `MIRROR_EXECUTOR`（`awaitMirrorQuiescence` 配合 `close()` 静默等，避免与资源清理竞速）。

```dot
digraph transcript_flow {
  rankdir=TB;
  node [shape=box, style=rounded];

  CALL [label="agent call 结束", shape=ellipse];
  TM [label="TranscriptMiddleware.onAgent\nconcatWith + boundedElastic\n(即使 disableMemoryHooks 也接线)", shape=box];
  CW [label="ConversationCompactor\noffloadMessages (压缩时)", shape=box];
  STW [label="SessionTranscriptWriter.appendMessages\n• 按 stable entry id 去重\n• 输入>500 / 输出>1000 截断", shape=box];
  TREE [label="SessionTree.flush()\n同时 append 两文件", shape=box];
  CTX [label="<sessionId>.jsonl\nLLM context (compacted)\n检索实际读取的文件", shape=box];
  LOG [label="<sessionId>.log.jsonl\nfull history (append-only)\ngrep-ability + 枚举源 + 离线回填", shape=box];
  IDX [label="sessions.json (索引)", shape=box];

  CALL -> TM;
  CW -> STW;
  TM -> STW;
  STW -> TREE;
  TREE -> CTX;
  TREE -> LOG;
  TREE -> IDX;

  S1 [label="session_search\n枚举 .log.jsonl → 换名读 .jsonl", shape=box, style="rounded,dashed"];
  S2 [label="session_list\n优先 sessions.json", shape=box, style="rounded,dashed"];
  S3 [label="session_history\n读 .jsonl, lastN=20", shape=box, style="rounded,dashed"];

  LOG -> S1 [style=dashed, label="枚举"];
  CTX -> S1 [style=dashed, label="内容"];
  CTX -> S3 [style=dashed];
  IDX -> S2 [style=dashed];

  SEG [label="TranscriptStore 不可变分段\ntenant/agentId/sessionId/events/seqStart-seqEnd-writerId.jsonl", shape=note];
  TREE -> SEG [style=dotted, label="fire-and-forget 镜像"];
}
```

### Session JSONL Physical Write & Cross-Machine Sync

上一节讲了 `SessionTranscriptWriter.appendMessages`（entry-id 幂等去重）。本节讲透 `SessionTree.flush()` 内部如何**双文件 append** 与**两套远程镜像并存**，以及重启/跨机时的读侧恢复。

**`flush()`：双文件 append（本地主保证）**

```java
public void flush() {
    if (pendingWrites.isEmpty()) return;          // 无数据不写
    flushed = true;
    List<SessionEntry> toWrite = new ArrayList<>(pendingWrites);
    pendingWrites.clear();
    long seqEnd   = appendOrder.size() - 1L;
    long seqStart = seqEnd - toWrite.size() + 1L; // 增量段范围
    appendToFile(contextFile, toWrite);           // .jsonl      (LLM context)
    appendToFile(logFile,      toWrite);           // .log.jsonl  (full history)
    if (transcriptStore != null) scheduleSegmentMirror(toWrite, seqStart, seqEnd);
    scheduleMirror();                              // 全文件镜像
}
```

- `appendToFile` 用 `StandardOpenOption.APPEND`（**纯追加、绝不 truncate**），context 与 log 两份文件写**完全相同**的 `toWrite` 增量——这就是既有 `.jsonl`/`.log.jsonl` "正常情况下内容相同" 的实现根因。
- `seqStart/seqEnd` 来自 `appendOrder` 全局序号，是后续不可变分段的段偏移。

**两套远程镜像并存（关键校准）**

同一个 `flush()` 同时驱动两条互不重叠的远程通道：

| 通道 | 触发 | 写的内容 | 实现 | 并发安全 |
| :--- | :--- | :--- | :--- |
| Legacy 全文件镜像 | `scheduleMirror()` | **整个** `.jsonl`/`.log.jsonl`（重传全量） | `mirrorToFilesystem` → `Files.readAllBytes` + `fs.uploadFiles` | 单线程串行（见下） |
| 不可变分段 | `scheduleSegmentMirror()` | **增量** entries 序列化为一个段 | `TranscriptStore.appendSegment(ref, seqStart, seqEnd, writerId, payload)` | `CREATE_NEW` + `writerId` 防覆盖/碰撞 |

- 不可变分段的 key layout：`{tenant}/{agentId}/{sessionId}/events/{seqStart}-{seqEnd}-{writerId}.jsonl`。`FilesystemTranscriptStore.appendSegment` 用 `Files.write(file, jsonl, CREATE_NEW, WRITE)`——**`CREATE_NEW` 保证绝不覆盖其他 writer 的段**；`ObjectStoreTranscriptStore` 则每个段是独立对象。`writerId` 是该 `SessionTree` 构造时的 8 位随机串，**区分多副本/多 writer 避免 key 碰撞**。`listSegments` 按 `seqStart` 升序（再 key）重建顺序；`compact` 可选地合并小段为一个 `compacted` 段。
- 两条通道物理隔离：legacy 镜像与 `load()`/`restoreFromMirror` 配对（整文件冷启动兜底），分段与 `syncFromTranscriptStore` 配对（增量 union-merge）。**同一份数据既以整文件形式镜像、又以分段形式持久化**。

**`MIRROR_EXECUTOR`：单线程 daemon，串行上传**

```java
private static final ExecutorService MIRROR_EXECUTOR =
    Executors.newSingleThreadExecutor(r -> {
        Thread t = new Thread(r, "session-tree-mirror");
        t.setDaemon(true);                          // daemon：JVM 退出不阻塞
        return t;
    });
```

单线程串行化同一 session 的上传，**避免并发覆盖**；远程 I/O 失败仅 `log.warn`，**永不阻塞 `flush()` 返回**（本地写才是主保证）。

**sandbox pin：异步上传跨越 agent call 生命周期**

`pinIfSandbox(filesystem)` 检测 fs 是否为 `SandboxAware` 且有活动 sandbox，是则包装为 `PinnedSandboxFilesystem` 供异步上传——否则 agent call 结束后 sandbox 解绑，镜像线程会报 "No active sandbox"。`scheduleSegmentMirror` 与 `scheduleMirror` 都先 `pinIfSandbox` 再提交任务。

**`awaitMirrorQuiescence`：关闭时静默等待排空**

```java
public static boolean awaitMirrorQuiescence(long timeout, TimeUnit unit) {
    MIRROR_EXECUTOR.submit(() -> {}).get(timeout, unit);  // sentinel
    return true;
}
```

单线程 + sentinel task 等待，保证此前所有镜像上传完成。`HarnessAgent.close()` 用它配合关闭，**避免异步镜像与"删除临时 workspace"等资源清理竞速**。

**读侧：冷启动恢复 + union-merge**

- `load()`：local-only 零网络；**本地 `contextFile` 缺失则 `restoreFromMirror`**（从 legacy 全文件镜像拉回 TRUNCATE+WRITE 本地）。
- `syncFromRemote()`：若 `transcriptStore` 绑定 → `syncFromTranscriptStore()`（读段、按 entry id 去重合并）；否则 legacy 全文件 `pullRemoteEntries` + `mergeRemoteEntries`。
- `mergeRemoteEntries` 的关键不对称：`overwriteFile(contextFile, merged)`（**全文件 TRUNCATE+WRITE**）重排 context，但 `appendToFile(logFile, remoteNewEntries)`（**仅追加增量**）——所以远程合并只重写 context、log 仍 append-only，与既有 `.jsonl` vs `.log.jsonl` 分工一致。

> **跨机一致性直觉**：本地 append 是强保证；远程镜像/分段是 best-effort。重启后先本地、缺失再冷启动拉镜像、再 union-merge 远程增量。镜像失败不会丢本地数据，只可能短暂落后于远程——这是"at-least-once、最终一致"的设计，而非强一致事务。

> **设计动机——为什么是双文件 + 两套镜像？** `.jsonl`（compacted context）与 `.log.jsonl`（full history）并存，是为了同时满足"LLM 只看压缩后上下文"与"审计/检索要完整历史"两个不同消费者——类注释称之为 grep-ability。两套远程镜像（全文件 + 不可变分段）则是为了兼顾"冷启动整文件兜底"与"增量高效同步、避免并发覆盖"。代价是写放大（一次 flush 写两份本地 + 两份远程），但本地 append 是 O(增量)、远程是 fire-and-forget 不阻塞——把"可靠恢复"的成本压在了后台。

### CompactionEntry: Reserved But Unwritten — Where Session Compaction Actually Lives（校准）

> **核心订正（反直觉）**：`SessionEntry.CompactionEntry`（及 `SummaryEntry`）是 `SessionEntry` 多态体系里**预留的持久化压缩标记**类型，但在 v2.0.4 **主代码路径中是"写入孤儿"**——类定义了、反序列化消费逻辑（`buildContext` 据此裁剪、`load`/`syncFromLog`/`mergeRemoteEntries`/`append` 的状态恢复）都写好了，**全仓（含 examples）却没有任何一处 `new` 它**。真实的 session 级压缩是**隐式**实现的，根本不走这个类型。

**证据链（全部经 grep + 读方法体交叉验证）**：

1. 全仓构造调用搜索 `new SessionEntry.CompactionEntry` / `new SessionEntry.SummaryEntry` / `CompactionEntry(` / `SummaryEntry(` → 仅命中 `SessionEntry.java` **自身**的构造函数定义，**零调用方**。
2. `compaction` 包（`ConversationCompactor` / `CompactionMiddleware`）完全不调用 `SessionTree.append` / `buildContext` / `applyToContext`——它们改的是**运行时内存态** `AgentState.contextMutable`。
3. `SessionTree` 4 处 `instanceof SessionEntry.CompactionEntry` 全部是**反序列化恢复**分支，四者都只读取 `getFirstKeptEntryId()` / `getSummaryEntryId()` 写入 `lastCompactionFirstKeptId` / `lastSummaryEntryId`，**从不构造**。

**`buildContext()`（366-395）的真实行为**：

```java
public List<SessionEntry> buildContext() {
    if (appendOrder.isEmpty()) return Collections.emptyList();
    if (lastCompactionFirstKeptId == null)   // ← 实战恒真：无人写 CompactionEntry
        return new ArrayList<>(appendOrder);  // 371：短路返回【全部】条目 = 未压缩视图
    // 裁剪分支：先加 summary entry，再从 firstKeptEntryId 起加 MessageEntry
    ...
}
```

因为 `lastCompactionFirstKeptId` 只能在反序列化遇到 `CompactionEntry` 时被赋值，而该类型**实战无人写入** → 字段**恒为 `null`** → 371 行短路，裁剪分支（377-394）**是空操作**。同理 `SummaryEntry` 的恢复（`lastSummaryEntryId`）也依赖同一个孤儿类型。

**真实的 session 级压缩怎么做（闭环）**：

- `ConversationCompactor.applyToContext` 把压缩做在**内存态**：注入 `__compaction_summary__`（`SUMMARY_MSG_NAME`，普通 message 带特殊 `name`）+ 删除被压缩前缀的 entries，改写 `AgentState.contextMutable`。
- `TranscriptMiddleware` / `SessionTranscriptWriter.appendMessages` 只把**压缩后剩余**的 context **delta** 作为普通 `MessageEntry` 落盘（`.jsonl` + `.log.jsonl`）。
- 被压缩掉的消息**只在 offload 那次以普通 `MessageEntry` 落盘一次**（`compactIfNeeded` 在 `applyToContext` **之前**把 prefix 整体追加进 `.jsonl`/`.log.jsonl`），之后 `TranscriptMiddleware` 写的是压缩后的 `context`（已不含 prefix）所以**不再重复落盘** → 因此 session 文件里**物理上永远没有 `CompactionEntry`**，压缩是"差量落盘"隐式实现的（详见 `Compaction Persistence` 节）。
- summary 同样以"带特殊 `name` 的普通 message"存在 `contextMutable`，**不走 `SummaryEntry` 类型**。

**为什么保留孤儿类型（设计意图推断，标注为软告警/残留不确定性）**：`SessionTree.load()` 注释提到 *"before a write that may follow a cross-machine handoff"*——跨机交接时，若压缩态只存内存会丢失（`AgentState` 不跨进程），导致恢复后重复压缩或摘要错乱。`CompactionEntry` + `SummaryEntry` 是为此预留的**持久化压缩契约**，让压缩边界与摘要可随 session 文件跨机传递；当前版本尚未接线（或被更轻量的"offload delta + 内存态"方案取代）。

> ⚠️ 张力点：一旦将来 `CompactionEntry` 被接线，`pruneOldSessions` 删 `.log.jsonl` 会让跨机恢复丢失压缩标记——但当前版本该路径无写入方，不影响。

### SessionFreshnessEvaluator: 库内预留、未接线（校准）

`io.agentscope.harness.agent.memory.session.SessionFreshnessEvaluator` 实现了两套会话过期策略——**每日重置**（默认 `dailyResetHour = 4` 点，跨过当天 4:00 即视为 stale）与**空闲超时**（默认 `idleTimeout = 2h`，距上次活动超过即 stale），javadoc 注明"inspired by agentscope-claw"。

**但全仓核实：这个类在 harness 库内没有任何调用方**——既未被 `HarnessAgent` 构建链引用，也无任何实例化点。真正使用同款过期逻辑的，是 `agentscope-examples` 下 dataagent / codingagent / paw 各自**独立复制**的 `SessionFreshnessEvaluator`（final 类、静态 `evaluate(entry.lastActivityMs(), now, policy)`），由各自的 `HarnessGateway` 在加载会话列表时调用，stale 则重置该会话的 `AgentStateStore`（即清空对话上下文与运行时状态）。

> 结论：harness 库里的这一份是**写入孤儿**（与 `SessionEntry.CompactionEntry` 同理），当前版本"会话何时过期、记忆何时随状态重置"由上层 example gateway 实现，不在 `io.agentscope.harness` 默认链路内。分析会话重置/记忆清空时机时，应以具体 example 的 gateway 接线为准，而非该类。

## Links

- [记忆总览](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)：五层模型里"会话持久化"一层的位置
- [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)：会话键、`AgentStateStore` 与当前态
- [压缩分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Compaction.md)：prefix 救回归档的写入时序
- [长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md)：日账与会话日志的协调清理
- [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md)：`sessions/` 的目录布局

## References

- [AgentScope Java 会话日志](https://java.agentscope.io/v2/zh/docs/harness/session-log)
- [AgentScope Java 工作区](https://java.agentscope.io/v2/zh/docs/harness/workspace)

# Session & Compaction

## Introduction

Spring AI 2.1 用一套新的 `SessionService` + 两个 advisor 取代了 1.x 的 `ChatMemory`：会话是**追加写的事件日志**，读取时按过滤器投影成模型可见的消息视图；压缩不改写历史，而是在日志上追加一条 boundary 与摘要事件。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）。模块：`spring-ai-session`、`advisors/spring-ai-session-advisor`、`auto-configurations/models/session/spring-ai-autoconfigure-model-session`。

三个关键点：

- `ChatMemory` 与 `MessageChatMemoryAdvisor` 自 2.1.0 起 `@Deprecated(since = "2.1.0", forRemoval = true)`，3.0 移除；新代码用 `SessionAdvisors`。
- 两个 advisor 分工明确：`SessionTurnAdvisor`（order +200）管**一轮**与压缩，在工具循环**外**；`SessionMemoryAdvisor`（order +1000）管**每一轮**的消息读写，在工具循环**内**。
- system message 默认**禁止入库**——它是配置而非会话数据；要存必须显式 `allowSystemMessages(true)`。

## Event Log Model

`Session` 有 id、createdAt、expiresAt、metadata；消息以 `SessionEvent` 追加。`DefaultSessionService.create()` 用 `saveIfAbsent` 而不是 upsert，避免并发创建同 id 时把别人的 owner 和 TTL 覆盖掉：

```java
Instant now = Instant.now();
Instant expiresAt = (request.timeToLive() != null) ? now.plus(request.timeToLive())
        : now.plus(this.defaultTimeToLive);

String sessionId = (request.id() != null && !request.id().isBlank()) ? request.id()
        : UUID.randomUUID().toString();

Session session = Session.builder()
    .id(sessionId)
    .createdAt(now)
    .expiresAt(expiresAt)
    .metadata(request.metadata())
    .build();

// Insert-only and atomic: never silently overwrite an existing session (an upsert
// would reassign its owner and TTL while keeping its event log), even when two
// callers create the same id concurrently.
if (!this.sessionRepository.saveIfAbsent(session)) {
    throw new SessionAlreadyExistsException(sessionId);
}
```

system message 的默认拒绝逻辑：

```java
private void checkSystemMessage(SessionEvent event) {
    Assert.notNull(event, "event must not be null");
    if (!this.allowSystemMessages && event.hasMessage() && event.getMessageType() == MessageType.SYSTEM) {
        throw new IllegalArgumentException("Storing a SystemMessage in session '" + event.getSessionId()
                + "' is disabled. System prompts are configuration: supply them on every request "
                + "(e.g. ChatClient defaultSystem/.system, or your own prompt builder) and keep per-session "
                + "settings in Session.metadata. To store system messages anyway, use "
                + "DefaultSessionService.builder().allowSystemMessages(true) or set "
                + "spring.ai.session.allow-system-messages=true. See the \"System Messages\" reference page.");
    }
}
```

读取用 `EventFilter` 投影（lastN / messageTypes / active view / synthetic）；`appendEvents(sessionId, events, expectedVersion)` 提供乐观并发控制，这是压缩能与并发写入共存的基础。

## Two Advisors, One Turn

`SessionAdvisors.builder(sessionService).build()` 一次性构造两个 advisor，顺序固定为 turn 然后 memory：

```java
List<Advisor> advisors = new ArrayList<>();
advisors.add(turn.build());
advisors.add(memory.build());
return List.copyOf(advisors);
```

`SessionTurnAdvisor` 的职责（源码 javadoc 概括得很准确）：

源码 javadoc 把它定义为「一次 ChatClient 调用 = session 的一轮」：一轮从用户消息开始，包含其后所有工具轮次与最终回复。它位于工具循环**外**（order `DEFAULT_ORDER`），因此看到的是第一轮之前的请求与最后一轮之后的完整响应；每轮发生的事交给循环内的 `SessionMemoryAdvisor`。

```java
public static final int DEFAULT_ORDER = Ordered.HIGHEST_PRECEDENCE + 200;
```

它还在边界情况下补洞：工具调用因确认未决或循环失败而没有结果时，下一轮开始时写入 `UNANSWERED_TOOL_RESULT`；`returnDirect` 或超限导致模型轮次没记录的结果，也由它补写。

`SessionMemoryAdvisor` 则每轮读写消息：

```java
public static final int DEFAULT_ORDER = Ordered.HIGHEST_PRECEDENCE + 1000;
```

```java
@Override
public ChatClientRequest before(ChatClientRequest request, AdvisorChain advisorChain) {

    // 1. Resolve the session id (it must be in the context) and find or create the
    // session. Whether the caller may use it is not decided here: an authorizing
    // SessionService (see the security module) checks every read and append.
    String sessionId = SessionContexts.sessionId(request.context());
    this.sessionService.findOrCreate(SessionContexts.createRequest(sessionId, request.context()));

    // 2. Read the history: always the active view, whatever the configured or
    // per-request filter says; the events a compaction covered live on for search
    // only
    EventFilter eventFilter = resolveEventFilter(request.context()).merge(EventFilter.active());
    List<SessionEvent> events = this.sessionService.getEvents(sessionId, eventFilter);

    // 3. The prompt: the history the request does not carry yet, valid for the model
    List<Message> prompt = PromptHistory.of(events, (systemPrompt != null) ? systemPrompt.getMessage() : null)
        .prompt(request.prompt().getInstructions(), sessionId);

    // 4. Store the request's trailing user message, subject to the message filter, or
    // tool results, always.
    Message userMessage = PromptHistory.lastUserOrToolResponse(request.prompt().getInstructions());
    ...
}
```

`PromptHistory.prompt(...)` 的关键作用是**去重**：从第二轮起，工具循环自己的 prompt 已经带着本轮历史，advisor 只补上尚未包含的部分，避免重复拼 history。工具调用与工具结果**永远入库**（任一半缺着模型都会拒绝），普通消息由 `MessageFilter` 决定。

> [!WARNING]
> `SESSION_ID_CONTEXT_KEY`（= `MemoryAdvisor.CONVERSATION_ID`）必须由调用方每次通过 `.advisors(SessionAdvisors.session(sessionId))` 传入；缺失会抛 `IllegalStateException`，框架不会「猜」一个会话，避免会话串台。

## Compaction Is Append-Only

压缩由 `CompactionTrigger` + `CompactionStrategy` 成对配置（`SessionAdvisors.builder(...).compaction(trigger, strategy)`），可以使用 `TurnCountTrigger` / `TokenCountTrigger` / `CompositeCompactionTrigger` 与 `WindowCompactionStrategy`。

`DefaultSessionService.compact()` 先读 version 与 boundary，再只读 active view；写回时用版本校验的 `appendEvents`，失败则 rebase 重做，最多 `MAX_REBASES = 2` 次：

```java
// The version is read before the boundary and the view, so the version passed to
// the version-checked write is at most the one the view was read at, and the
// boundary read says which view that was: a write that fails on the version
// then tells an append apart from another compaction.
long version = this.sessionRepository.getEventVersion(session.id());
String boundary = newestBoundaryId(session.id());

// The active view only: the events an earlier compaction covered are kept for
// recall and are not summarized again.
List<SessionEvent> view = this.sessionRepository.findEvents(session.id(), EventFilter.active());

CompactionRequest request = CompactionRequest.of(session, view);

if (!trigger.shouldCompact(request)) {
    return CompactionResult.unchanged();
}

CompactionResult result = strategy.compact(request);
if (result.isUnchanged()) {
    return result;
}

// Record the decision as an appended boundary followed by its summary events. The
// log is never changed: the boundary names, by id, what the view is from now on.
```

`WindowCompactionStrategy.compact()` 的切点必须落在 turn 边界上，并且**永不切掉最新一轮**；system prompt、preamble 与旧摘要属于 pinned 事件，不占窗口额度：

```java
// 4. The cut, on a turn start, keeping the newest turn
int rawCut = rawCut(turns, pinned, tokens);
if (rawCut <= 0) {
    return CompactionResult.unchanged();
}
int cut = snapToTurnStart(turns, rawCut);
if (cut == turns.size()) {
    cut = lastTurnStart(turns);
}
if (cut == 0) {
    return CompactionResult.unchanged();
}
List<SessionEvent> covered = turns.subList(0, cut);
List<SessionEvent> preserved = turns.subList(cut, turns.size());
```

压缩是 best-effort：失败只记日志并照常返回回复，下一轮再试；两个并发压缩只有第一个能落地（CAS 边界）。`asyncCompaction(true)` 把压缩放到 scheduler 上，不阻塞响应。

## Usage

```java
SessionService sessionService = DefaultSessionService.builder()
    .repository(new InMemorySessionRepository())
    .build();

ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(SessionAdvisors.builder(sessionService)
        .compaction(new TurnCountTrigger(20),
                    WindowCompactionStrategy.builder().lastTurns(10).build())
        .build())
    .build();

String reply = chatClient.prompt()
    .user("继续上一轮")
    .advisors(SessionAdvisors.session("session-123"))
    .call()
    .content();
```

会话所在的工具调用**同一时刻只能有一个**：advisor 无法区分「被遗弃的确认调用」与「同一会话里另一个请求正在执行的调用」。

## Links

- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)
- [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)
- [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)
- [Agent Memory Theory](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)

## References

- <https://github.com/spring-projects/spring-ai/tree/v2.1.0/spring-ai-session>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/advisors/spring-ai-session-advisor/src/main/java/org/springframework/ai/session/advisor/SessionAdvisors.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/advisors/spring-ai-session-advisor/src/main/java/org/springframework/ai/session/advisor/SessionMemoryAdvisor.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/advisors/spring-ai-session-advisor/src/main/java/org/springframework/ai/session/advisor/SessionTurnAdvisor.java>
- <https://docs.spring.io/spring-ai/reference/api/chatclient.html#_chat_memory>

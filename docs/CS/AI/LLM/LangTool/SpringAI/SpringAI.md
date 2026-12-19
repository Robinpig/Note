# Spring AI

## Introduction

Spring AI 是 Spring 生态的 **LLM 应用框架**：把模型调用、提示词、工具、记忆、检索与可观测性做成可替换的抽象，让 Java 应用像接 JDBC 一样接大模型。它不是 LangChain 的 Java 移植，而是按 Spring 的 POJO + 依赖注入 + 自动配置习惯重新设计。

> 版本基线：Spring AI **2.1.0 GA**（tag `v2.1.0`，commit `53489c3`，2026-11 发布），配套 Spring Boot 4 / Framework 7。本目录所有结论均从该 tag 的源码核验；1.1.x 是给 Boot 3.5 用的维护线，两者 API 差异见 [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)。

先记住三个反直觉点，否则读 2.x 代码会一直用 1.x 的心智模型：

- **工具调用循环不在 `ChatModel` 里，而在 `ChatClient` 的 advisor 链里。** 直接 `chatModel.call(prompt)` 只会把工具定义发给模型并返回带 tool call 的响应，**不会**执行工具。
- **`call()` / `stream()` 并不调用模型。** 它们只决定用同步还是流式执行并组装 advisor 链，真正发起调用发生在 `content()` / `chatResponse()` / `entity()` 这些终端方法。
- **`ToolCallingAdvisor` 默认每次都注册，即使这次请求没有任何工具。** 目的是接住其他 advisor 在运行时动态注入的工具；是否自动注册由 advisor 参数控制，而不是「有没有工具」。

与 [LangChain4j](/docs/CS/AI/LLM/LangTool/LangChain4j.md) 的分工：两者都在解决「给 Java 后端加 AI 能力」，LangChain4j 用 `AiServices` 动态代理把接口变成 Agent，Spring AI 则把一条请求拆成 **可组合的 advisor 链**，更贴近 Spring AOP / WebFilter 的拦截器心智。

## Architecture

Spring AI 2.1 的骨架可以压缩成一条主链加四条旁路：应用只碰 `ChatClient`；`ChatClient` 把请求封装成 `ChatClientRequest` 后交给 advisor 链；链尾由 `ChatModelCallAdvisor` / `ChatModelStreamAdvisor` 真正调用模型；工具循环、记忆、RAG、可观测性全部以 advisor 的形式挂在链上。

```dot
digraph SpringAIArch {
  rankdir=TB;
  node [shape=box, style=rounded];

  subgraph cluster_app {
    label="应用层 / Application";
    app [label="Controller / Service\nChatClient.prompt()...call()"];
  }

  subgraph cluster_client {
    label="客户端层 / spring-ai-client-chat";
    spec [label="DefaultChatClientRequestSpec\n组装 Prompt + ToolCallback + context"];
    chain [label="DefaultAroundAdvisorChain\nDeque.pop() + copy(after)"];
    tool [label="ToolCallingAdvisor (order +300)\n递归执行工具"];
    mem [label="SessionMemoryAdvisor (+1000)\nSessionTurnAdvisor (+200)"];
    rag [label="RetrievalAugmentationAdvisor\nQuestionAnswerAdvisor"];
    tail [label="ChatModelCallAdvisor (LOWEST_PRECEDENCE)"];
  }

  subgraph cluster_model {
    label="模型层 / spring-ai-model + models/*";
    model [label="ChatModel\nOpenAI / Ollama / Anthropic ..."];
    tm [label="ToolCallingManager\n执行 ToolCallback"];
  }

  subgraph cluster_infra {
    label="基础设施 / Infrastructure";
    session [label="SessionService / SessionRepository"];
    vs [label="VectorStore / SearchRequest"];
    obs [label="Micrometer ObservationRegistry"];
    boot [label="AutoConfiguration + starters"];
  }

  app -> spec;
  spec -> chain;
  chain -> tool -> mem -> rag -> tail;
  tail -> model;
  tool -> tm;
  mem -> session;
  rag -> vs;
  chain -> obs;
  boot -> spec;
}
```

### The Request Pipeline

一次 `.prompt().user(...).call().content()` 的真实路径是：

1. `DefaultChatClient.prompt()` 用默认配置克隆出一个 `DefaultChatClientRequestSpec`（`prompt()` 不是复用同一个可变对象，每次都是新 spec）。
2. 调用 `call()` 时才 `buildAdvisorChain()`：先自动注册工具 advisor、校验只有一个 `ToolAdvisor`，再把两个模型 advisor 放在栈底。
3. `DefaultChatClientUtils.toChatClientRequest()` 把 system / messages / user 三段文本（模板变量渲染）与 options、工具列表、`ConcurrentHashMap` 类型的 advisor context 封成 `ChatClientRequest`。
4. `nextCall()` 从 deque 头部 `pop()` 出 advisor 依次环绕执行；最后一个 `ChatModelCallAdvisor` 才真正 `chatModel.call(prompt)`。
5. `content()` 等终端方法从 `ChatClientResponse` 取文本，`entity()` 再走结构化输出转换。

### The Chain Is a Stack, Not a List

`DefaultAroundAdvisorChain.Builder.pushAll()` 先按 `instanceof` 把 advisor 分到 `CallAdvisor` / `StreamAdvisor` 两个 deque，再 `OrderComparator.sort()` 后 `addLast()`。执行时 `nextCall()` 对 deque 做 `pop()`，因此 **order 小的 advisor 先处理请求、后处理响应**——这就是文档说的 stack-like 行为。

真正让 2.x 工具循环成立的是 `copy(after)`：它复制**指定 advisor 之后**的剩余 advisor 组成新链，让 `ToolCallingAdvisor` 在每一轮工具调用时只重跑下游 advisor，而不把自己和外层 advisor 再套一遍。

```java
@Override
public ChatClientResponse nextCall(ChatClientRequest chatClientRequest) {
    Assert.notNull(chatClientRequest, "the chatClientRequest cannot be null");

    if (this.callAdvisors.isEmpty()) {
        throw new IllegalStateException("No CallAdvisors available to execute");
    }

    var advisor = this.callAdvisors.pop();

    var observationContext = AdvisorObservationContext.builder()
        .advisorName(advisor.getName())
        .chatClientRequest(chatClientRequest)
        .order(advisor.getOrder())
        .build();

    return AdvisorObservationDocumentation.AI_ADVISOR
        .observation(this.observationConvention, DEFAULT_OBSERVATION_CONVENTION, () -> observationContext,
                this.observationRegistry)
        .observe(() -> {
            var chatClientResponse = advisor.adviseCall(chatClientRequest, this);
            observationContext.setChatClientResponse(chatClientResponse);
            return chatClientResponse;
        });
}
```

链是在 `call()` / `stream()` 调用点构建的，而非 `ChatClient` 构建时：

```java
@Override
public CallResponseSpec call() {
    BaseAdvisorChain advisorChain = buildAdvisorChain();
    return new DefaultCallResponseSpec(DefaultChatClientUtils.toChatClientRequest(this), advisorChain,
            this.observationRegistry, this.chatClientObservationConvention);
}

private BaseAdvisorChain buildAdvisorChain() {
    autoRegisterToolCallingAdvisor();
    validateSingleToolAdvisor();

    // At the stack bottom add the model call advisors.
    // They play the role of the last advisors in the advisor chain.
    List<Advisor> chain = new ArrayList<>(this.advisors);
    chain.add(ChatModelCallAdvisor.builder().chatModel(this.chatModel).build());
    chain.add(ChatModelStreamAdvisor.builder().chatModel(this.chatModel).build());

    return DefaultAroundAdvisorChain.builder(this.observationRegistry)
        .observationConvention(this.advisorObservationConvention)
        .pushAll(chain)
        .build();
}
```

### Module Map (baseline 2.1.0)

源码仓库根目录的模块分组与 Maven artifact 名并不一一对应，读源码前先认路径：

| 目录 | 关键模块 | 作用 |
| :-- | :-- | :-- |
| `spring-ai-model` | `spring-ai-model` | `ChatModel` / `Message` / `Prompt` / `ToolCallingManager` / converter |
| `spring-ai-client-chat` | `spring-ai-client-chat` | `ChatClient`、advisor API 与内置 advisor |
| `spring-ai-rag` / `advisors/` | `spring-ai-rag`、`spring-ai-vector-store-advisor`、`spring-ai-session-advisor` | 模块化 RAG、向量库 advisor、会话 advisor |
| `spring-ai-vector-store` / `vector-stores/` | `VectorStore` 抽象与各厂商实现 | 相似度检索、元数据过滤表达式 |
| `spring-ai-session` / `session-repositories/` | `SessionService`、JDBC 实现 | 事件日志式会话与压缩 |
| `models/` | `spring-ai-openai` 等 | 各厂商模型客户端 |
| `mcp/` / `auto-configurations/` / `starters/` | MCP client/server、自动配置、starter | 协议接入与 Spring Boot 装配 |

### Why This Shape

- **把横切关注点统一成 advisor。** 记忆、RAG、日志、工具循环都需要「改请求 + 改响应」，这正是拦截器模型；比起给 `ChatModel` 套装饰器，advisor 链能让顺序成为一等配置。
- **循环是一等公民。** 1.x 把工具循环埋在 `ChatModel` 内部，导致 memory / observability 看不见中间轮次；2.x 让 `ToolCallingAdvisor` 用 `chain.copy(this)` 把循环暴露给链上其他 advisor。
- **顺序即语义。** `HIGHEST_PRECEDENCE + 200`（会话轮次）/ `+300`（工具循环）/ `+1000`（会话记忆）三个常量，决定了谁包住谁、谁每轮执行一次。这是理解 [Session](/docs/CS/AI/LLM/LangTool/SpringAI/Session.md) 与 [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md) 的关键。
- **自动配置沿用 Boot 惯例。** `ChatClient.Builder` 是 prototype bean，多模型场景需用 `ChatClientBuilderConfigurer` 保留 customizer 与可观测性，细节见 [AutoConfiguration](/docs/CS/AI/LLM/LangTool/SpringAI/AutoConfiguration.md)。

### Output, Protocol and Instrumentation

主链之外还有三件常被一起问到的事：`.call().entity()` 如何在提示词 schema 与 provider 原生 schema 之间选路，见 [Structured Output](/docs/CS/AI/LLM/LangTool/SpringAI/StructuredOutput.md)；外部 [MCP](/docs/CS/AI/LLM/LangTool/SpringAI/MCP.md) 工具如何通过 `ToolCallbackProvider` 混进本地工具列表；以及每一次调用、每个 advisor、每个工具执行怎样变成 Micrometer span 与 metric，见 [Observability](/docs/CS/AI/LLM/LangTool/SpringAI/Observability.md)。这三者都复用同一条 advisor 链，不需要另起一套运行时。

## Getting Started

2.x 的属性名去掉了 1.x 的 `.options` 段，配置示例：

```properties
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.model=llama3.2
spring.ai.ollama.chat.temperature=0.4
```

```java
@RestController
class AskController {
    private final ChatClient chatClient;

    AskController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/ask")
    String ask(@RequestParam String question) {
        return chatClient.prompt().user(question).call().content();
    }
}
```

## Links

- [ChatClient](/docs/CS/AI/LLM/LangTool/SpringAI/ChatClient.md)
- [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)
- [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)
- [Session & Compaction](/docs/CS/AI/LLM/LangTool/SpringAI/Session.md)
- [RAG](/docs/CS/AI/LLM/LangTool/SpringAI/RAG.md)
- [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)

## References

- <https://github.com/spring-projects/spring-ai/tree/v2.1.0>
- <https://docs.spring.io/spring-ai/reference/>
- <https://docs.spring.io/spring-ai/reference/api/chatclient.html>
- <https://docs.spring.io/spring-ai/reference/api/advisors.html>
- <https://docs.spring.io/spring-ai/reference/api/tools.html>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/DefaultChatClient.java>

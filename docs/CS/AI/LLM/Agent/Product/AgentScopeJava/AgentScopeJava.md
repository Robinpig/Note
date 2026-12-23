## Introduction

AgentScope Java 是 AgentScope 的 **Java 实现**，仓库 `agentscope-ai/agentscope-java`，自我定位一句话：**Build distributed, production-grade, long-running agents**（构建分布式的、生产级的、长运行的智能体）。这三个定语就是它与本库已收录的 Python 版 [AgentScope](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md) 的定位差异——Python 版的关键词是 flexible yet robust multi-agent platform，Java 版的关键词是**分布式与长运行**。

必须先说清一个容易混淆的前提：**agentscope-java 与 agentscope 是同一家族下用不同编程语言开发的两个独立框架**，不是同一个项目的语言绑定，也不是 Python 版的移植层。两者共享 AgentScope 品牌、模型无关（model-agnostic）的思路与 ReAct 主循环这些核心思想，但代码库、API 形态、工程约定完全独立：Python 版是 `async` / `AsyncGenerator` 世界，Java 版是 Reactor 的 `Mono` / `Flux` 世界；Python 版把一切能力塞进单一 `Agent` 类，Java 版拆成 `ReActAgent`（基础循环）与 `HarnessAgent`（工程能力装配）两层。读 Python 版笔记建立的直觉在这里只能复用一半，**差异部分正是本笔记要记录的主体**。

> 版本事实： **v2.0.5**（commit `5df96ea7`，2026-11-14 发布）

## Modules And Versions

AgentScope Java 按「核心 / Harness / 扩展」分层发包，Maven groupId 统一为 `io.agentscope`，Central 上已发布上百个构件（2026-10-15 实测）。版本由 `agentscope-dependencies-bom` / `agentscope-bom` 统一管。

| 层 | 构件 | 内容 |
| :--- | :--- | :--- |
| 核心 | `agentscope-core` | `ReActAgent`、`Toolkit`、消息与事件、权限、状态存储、`ModelRegistry` SPI |
| Harness | `agentscope-harness` | `HarnessAgent`、工作区、文件系统、沙箱、记忆、会话日志、多 agent 团队协作（看板 + 邮箱）；依赖 core，一个坐标即可拉起 |
| 服务 | `agentscope-service` | 托管运行时四个平面：`service-gateway`（1 个类 + 路由表）、`service-common`（109）、`service-dataplane`（46）、`service-scheduler`（16）；控制面 `aistio/` 是 Go（505 个文件），**不是 Java 构件** |
| 模型扩展 | `agentscope-extensions-model-{openai,openai-official,dashscope,gemini,anthropic,ollama}` | 各厂商 Chat Model + Credential + Formatter；`openai` 模块内另有 `compat/{deepseek,glm,kimi,minimax}` 四个 provider 复用同一条 wire，各自只换一个 Formatter |
| 存储扩展 | `agentscope-extensions-{redis,jdbc,mongodb}` | 分布式 `AgentStateStore` / `BaseStore` / 快照 |
| 沙箱扩展 | `agentscope-extensions-sandbox-{docker,kubernetes,daytona,e2b,agentrun}` | 五类沙箱后端（Docker / K8s / Daytona / E2B / 阿里云 AgentRun） |
| 检索扩展 | `agentscope-extensions-rag-{simple,bailian,dify,haystack,ragflow}` | `Knowledge` / `Reader` / `VDBStoreBase` / `EmbeddingModel` 的实现；**契约在 core 且已标 `@Deprecated`，实现仍完整发货（133 个类），无 starter** |
| 频道扩展 | `agentscope-extensions-channel-{common,feishu,dingtalk,wecom,weixin,github,gitlab}` | 六个消息平台适配器 + 公共三件套（去重 / 防环 / token 缓存）；SPI 在 harness 的 `gateway` 包，文档只写了其中五个平台 |
| 技能扩展 | `agentscope-extensions-skill-{git,mysql}-repository`、`agentscope-extensions-nacos-skill` | 技能市场后端 |
| 协议扩展 | `agentscope-extensions-{a2a-client,a2a-server,agui,chat-completions-web,agent-protocol}` | 四个对外协议面（主源 133 类）：A2A 双向、AG-UI 事件流、OpenAI Chat Completions、自家 `/tasks` 任务面；**只转换不监听端口**，唯一例外是 Agent Protocol 自带 controller |
| 框架集成 | `agentscope-*-spring-boot-starter`（12 个） | Spring Boot 自动装配：模型 5 家、协议 3 个（A2A / AGUI / chat-completions）、平台 3 个（nacos / admin / jev）加一个 core。**后缀式命名**，且 harness、存储、沙箱、RAG、Channel 全无 starter；另有 Micronaut / [Quarkus](/docs/CS/Java/Quarkus.md) 扩展 |
| 训练回流 | `agentscope-extensions-training` | 影子流量训练：`TrainingRunner` + `TrainingRouter` + Trinity 后端适配器（20 个类）。**包名是 `io.agentscope.core.training`，物理位置却在 extensions**——命名像核心，发布是扩展，得显式引依赖 |

<div style="text-align: center;">

![一个坐标拉起什么](./img/agentscope-modules-deps.svg)

</div>

<p style="text-align: center;">
图 1. 一个坐标拉起什么：三层从上到下是「依赖方向 → 契约与实现的分界 → 装配层」，service 依赖 harness、harness 依赖 core，箭头反向指回来说明依赖只朝一个方向；core 里只有 SPI 契约，具体实现全在 extensions（虚线是 SPI / Spec 发现，不是调用），而 12 个 starter 只写触发条件与 bean 注册，不提供能力。
</p>

两个值得记住的设计事实：

1. **模型实现不在 core 里**。core 只保留 `Model` / `ChatModelBase` / `Formatter` / `ModelRegistry` 通用契约，OpenAI、DashScope、Gemini、Anthropic、Ollama 的具体实现全部在独立扩展模块，通过 Java SPI（`META-INF/services/io.agentscope.core.model.spi.ModelProvider`）被 `ModelRegistry` 自动发现。加一家厂商 = 加一个模块，core 不动。
2. **示例仓库即文档**。可运行示例集中在 `agentscope-examples/documentation/`（按主题分 `context/`、`tool/`、`hitl/`、`streaming/`、`model/` 等子目录），官方文档页几乎每个主题都指向对应示例类。

## Quickstart

### Installation

`HarnessAgent` 是推荐入口：它把工作区、长期记忆、会话持久化、子 Agent、沙箱打包进一个 builder，依赖 `agentscope-harness` 会自动把 `agentscope-core` 拉进来。quickstart 用 `.model("dashscope:qwen-plus")` 走 DashScope，因此还要引对应模型扩展：

```xml
<dependency>
    <groupId>io.agentscope</groupId>
    <artifactId>agentscope-harness</artifactId>
    <version>${agentscope.version}</version>
</dependency>
<dependency>
    <groupId>io.agentscope</groupId>
    <artifactId>agentscope-extensions-model-dashscope</artifactId>
    <version>${agentscope.version}</version>
</dependency>
```

只需要 ReActAgent 的推理、工具与上下文 API 时，`agentscope-core` 单独也够。MCP 集成需要官方 MCP SDK。

### Spring Boot Auto-Configuration

不想手写 Builder 时，官方给了 12 个 starter、106 个主源类（2.0.5）。命名是**后缀式** `agentscope-<能力>-spring-boot-starter`（文档里写成前缀式 `agentscope-spring-boot-starter-*`，方向是反的），groupId 统一 `io.agentscope`。

| 构件 | 触发条件 | 注册的 bean | 主源 |
| :--- | :--- | :--- | :--- |
| `agentscope-spring-boot-starter` | `agentscope.agent.enabled`（默认 true）且已有 `Model` bean | `Memory`、`Toolkit`（均原型作用域）、`ReActAgent`（单例） | 4 |
| `agentscope-openai-spring-boot-starter` | `agentscope.model.provider=openai` | `OpenAIChatModel` | 3 |
| `agentscope-gemini-spring-boot-starter` | `agentscope.model.provider=gemini` | `GeminiChatModel` | 3 |
| `agentscope-anthropic-spring-boot-starter` | `agentscope.model.provider=anthropic` | `AnthropicChatModel` | 3 |
| `agentscope-ollama-spring-boot-starter` | `agentscope.model.provider=ollama` | `OllamaChatModel` | 3 |
| `agentscope-dashscope-spring-boot-starter` | provider 留空或 `dashscope` | `DashScopeChatModel`，并强制校验 `api-key` 与 `model-name` | 5 |
| `agentscope-a2a-spring-boot-starter` | `agentscope.a2a.server.enabled`（默认 true）+ 必须 web 应用 | `AgentRunner`、`AgentScopeA2aServer`、`AgentCardController`、`A2aJsonRpcController`、`ServerReadyListener` | 9 |
| `agentscope-agui-spring-boot-starter` | 类路径上有 `AguiAgentRegistry` | registry + `AguiAgentAutoRegistration`，再按 MVC 或 WebFlux 二选一注册 controller | 12 |
| `agentscope-chat-completions-web-starter` | `agentscope.chat-completions.enabled`（默认 true） | 消息/工具转换器、流式适配器与 service、`ChatCompletionsController`（默认路径 `/v1/chat/completions`） | 4 |
| `agentscope-nacos-spring-boot-starter` | `agentscope.nacos.prompt.enabled`（**默认 false**） | Nacos prompt 组件 + **原型作用域**的 `ReActAgent` | 10 |
| `agentscope-jev-spring-boot-starter` | 类路径上有 Jev 客户端 | Jev 客户端 + customizer | 3 |
| `agentscope-admin-spring-boot-starter` | `agentscope.admin.enabled`（**默认 false**） | 11 个 Actuator endpoint + 两个 web controller + 命令注册表 + 指标 Hook + 快照仓库 | 47 |

覆盖面比文档暗示的窄得多：**没有** harness、存储（`redis`/`jdbc`/`mongodb`）、沙箱、RAG、Channel、技能市场的 starter。也就是说「引一个坐标就自动装配」只对模型、协议（A2A / AGUI / chat-completions）和运维（admin / nacos / jev）成立，`HarnessAgent` 这条推荐入口始终是纯手写 Builder。

四个值得记住的装配约定：

1. **三件套**。每个模块都是 `XxxAutoConfiguration` + `XxxProperties` + 可选的 Builder customizer。模型 starter 不把几十个 setter 摊在配置类上，而是走 `ObjectProvider<XxxChatModelBuilderCustomizer>.orderedStream()` 依次改写 Builder——要加超时、重试、自定义 `baseUrl`，注册一个 customizer bean 就行，不必替换整个 `Model` bean。这是整套 starter 唯一的官方扩展点。
2. **顺序靠 `@AutoConfiguration(before/after)`**。模型 starter 一律 `before = AgentscopeAutoConfiguration.class`，因为 core 的 `ReActAgent` 是 `@ConditionalOnBean(Model.class)`，晚于它就没有 `Model` 可用；Nacos 的 ReActAgent 也 `@AutoConfigureBefore`，让它的原型 bean 抢在 core 单例之前占住 `@ConditionalOnMissingBean(ReActAgent.class)`；A2A 反而是 `after`，它要消费已经建好的 agent 再包一层 server。
3. **provider 是单键单选，且 DashScope 是隐式默认**。`DashScopeProviderCondition` 的判定是 `provider == null || blank || "dashscope"`，其他四家要求精确相等。所以同时引 dashscope 与 openai 两个 starter、又不写 `agentscope.model.provider`，拿到的一定是 DashScope；core 再靠 `@ConditionalOnMissingBean(Model.class)` 保证容器里只有一个 `Model`。
4. **默认值分两派**。`agent` / 模型 / `a2a` / `agui` / `chat-completions` 都是 `matchIfMissing = true`（引了就开），而 `nacos.prompt` 与 `admin` 明确 `false`（引了也不开）。admin 的类注释把理由写在明面上：不能因为类路径上多了一个依赖就顺手把管理端点暴露出去。

两处源码级事实，读代码时容易被注释带偏：

```java
@Bean
@ConditionalOnMissingBean
@ConditionalOnBean(Model.class)
public ReActAgent agentscopeReActAgent(Model model, Memory memory, Toolkit toolkit, AgentscopeProperties properties) {
    AgentProperties config = properties.getAgent();
    return ReActAgent.builder()
            .name(config.getName())
            .sysPrompt(config.getSysPrompt())
            .model(model)
            .toolkit(toolkit)
            .maxIters(config.getMaxIters())
            .build();   // memory 被注入却从未进入 builder
}
```

`ReActAgent.Builder` 在 2.0.5 里**没有** `memory(...)` 方法——Builder 的字段只有 `name` / `description` / `sysPrompt` / `model` / `toolkit` / `maxIters` / `hooks` / `middlewares` 等，没有 `Memory`。所以 `agentscopeMemory()` 这个 `InMemoryMemory` bean 是纯摆设：它被注入、被声明为原型作用域、写了详细的线程安全注释，然后被丢掉。默认 agent 的对话历史走 agent 自己的状态存储与 session 机制，要让「记忆」真正生效得从 `HarnessAgent` 的 workspace / 长期记忆那一层进，别指望这两个 bean。

第二处是 `ChatCompletionsController` 用 `agentProvider.getObject()` 取 agent，类注释称「每次请求新建一个 prototype 作用域的 agent」。但 core 那个 `ReActAgent` bean 没有 `@Scope`，是单例（注释理由是「2.0 的 ReActAgent 线程安全，所以用单例」），只有 Nacos 那条路径才是原型。默认装配下 chat-completions 的「无状态」靠的是客户端每次把完整 `messages` 传进来，而不是每次新建 agent；真要每请求隔离，得自己定义原型作用域的 `ReActAgent` bean（core 的 `@ConditionalOnMissingBean` 会让位）。

其余可调项集中在三处：admin 的 `basePath=/v1/admin` 与 `writeEnabled`/`writeToken`（写操作默认关闭，走 `WriteGuard` 校验 token）、AGUI 的 `pathPrefix=/agui` 与 `agentIdHeader=X-Agent-Id`（`@AguiAgentId` 注解可覆盖 bean name 作为 agent id）、A2A 的 `agentscope.a2a.server.card.*`（`AgentCard` 全字段）与 `transports.*`（自定义 transport，逐个 `withTransport`）。

### First Agent

核心模式：**应用启动时定义共享 Builder，每次请求 `builder.build()` 创建新实例，执行完关闭**；请求身份放进独立的 `RuntimeContext`：

```java
import io.agentscope.core.agent.RuntimeContext;
import io.agentscope.core.message.Msg;
import io.agentscope.core.message.UserMessage;
import io.agentscope.harness.agent.HarnessAgent;
import java.nio.file.Path;

public class FirstAgent {
    private static final HarnessAgent.Builder AGENT_BUILDER = HarnessAgent.builder()
            .name("note-taker")
            .agentId("note-taker")
            .sysPrompt("你是一个帮助用户做笔记的助手。")
            .model("dashscope:qwen-plus")
            .workspace(Path.of(".agentscope/workspace"));

    public static void main(String[] args) {
        try (HarnessAgent agent = AGENT_BUILDER.build()) {
            RuntimeContext ctx = RuntimeContext.builder()
                    .userId("alice").sessionId("demo-session").build();
            agent.call(new UserMessage("我叫天宇，今天准备一个技术分享。"), ctx).block();
        }
        // 下一次请求用新实例；相同会话身份从持久日志恢复上下文
        try (HarnessAgent agent = AGENT_BUILDER.build()) {
            RuntimeContext ctx = RuntimeContext.builder()
                    .userId("alice").sessionId("demo-session").build();
            Msg reply = agent.call(new UserMessage("我叫什么？今天要干什么？"), ctx).block();
            System.out.println(reply.getTextContent());
        }
    }
}
```

三个要点：`call` 返回 `Mono<Msg>`，`.block()` 只是命令行示例的等待方式；一次 call 内部可以多次推理 + 多次工具执行；相同 `(userId, sessionId)` 的下一次调用会自动接着上次的上下文——状态由 `AgentStateStore` 保存，`HarnessAgent` 默认是 `JsonFileAgentStateStore`，根在 `~/.agentscope/state/<agentId>/`（**故意留在 workspace 之外**），**不需要任何会话对象**。

### Streaming And Web

边生成边显示用 `streamEvents`（返回 `Flux<AgentEvent>`，订阅后才启动执行）：

```java
agent.streamEvents(new UserMessage("帮我把分享的准备工作列成三条。"), ctx)
        .doOnNext(event -> {
            if (event.getType() == AgentEventType.TEXT_BLOCK_DELTA) {
                System.out.print(((TextBlockDeltaEvent) event).getDelta());
            } else if (event.getType() == AgentEventType.TOOL_CALL_START) {
                System.out.println("\n[tool] " + ((ToolCallStartEvent) event).getToolCallName());
            }
        })
        .blockLast();
```

WebFlux 里用 `Mono.using` 管理实例生命周期——订阅时构建、完成/报错/取消时关闭，**不要在 try 块里返回尚未订阅的 `Mono`**：

```java
return Mono.using(
        AGENT_BUILDER::build,
        agent -> agent.call(new UserMessage(userInput), ctx),
        HarnessAgent::close);
```

`userId` 应来自已认证身份，`sessionId` 应经过访问权限检查；共享的模型、工具与中间件必须支持并发使用。不同会话可并行，**同一会话跨实例的请求要由应用按顺序调度**——日志写入隔离不等于自动排队。

### When To Use Managed Sessions

日常问答、工作流节点、随请求完成的流式界面继续用 `call` / `streamEvents`。当产品需要「关闭页面后继续运行」「忙时接收并保存下一项任务」「多个待答确认」「跨副本只让一个 turn 跑」时，要的是**托管服务层**（`agentscope-service`）：会话是一行记录 + 一条 append-only 事件流，客户端通过 `POST /api/sessions/{id}/events` 提交 `user.message`，用 `GET .../events/stream` 观察。

文档站写的 `agent.session(ctx)` / `AgentSession` 在 v2.0.4 **不存在**，逐项对应关系（`submit` / `await` / `pending` / `respond` / `interrupt` 各自落到哪个接口）见 [会话分册 Session API 段](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md?id=session-api)。

## Architecture Overview

<div style="text-align: center;">

![分层与三种时间尺度](./img/agentscope-java-layers-sketch.svg)

</div>

<p style="text-align: center;">
图 2. 分层与三种时间尺度：左列自上而下是「入口 → 执行核 → 装配层 → 扩展构件 → 底座」，实线是调用方向而不是依赖倒置——HarnessAgent 调 ReActAgent，两者都不认识具体 model / store / sandbox 实现；右列不是另一套模块，而是同一批对象在三种时间尺度上的形态（RuntimeContext 每次 call 新建、AgentState 按 (userId, sessionId) 持久、长期记忆跨会话累积），最下面那本 Session Log 是 append-only 流水账、只写不改；虚线标的是「谁读写谁」——执行核读 per-call 上下文并把结果写回 AgentState，装配层在每次 call 前把 filesystem / sandbox / workspace 塞进 RuntimeContext。
</p>

后面每一节都是在放大其中一个方块。

### Two Agent Classes, One Loop

Java 版把 Python 版的「单一 `Agent` 类」拆成两层，这是两版架构最直观的差异：

| 层 | 类 | 提供什么 |
| :--- | :--- | :--- |
| 基础循环 | `ReActAgent` | 「模型推理 → 执行工具 → 结果交回模型」的循环，加权限、HITL、上下文与状态管理、中间件、事件流 |
| 工程装配 | `HarnessAgent` | 内部封装 `ReActAgent`（薄包装，builder 接口大体一致），额外内置工作区、长期记忆、上下文压缩、技能、子 Agent、沙箱、会话日志与恢复 |

ReAct 循环本身两版一致；Harness 的内置能力在循环的相应阶段参与工作，推理-执行循环本质上没有变化。

### One Execution, End To End

一次执行粗看是四步：**读取当前会话状态 → 构建模型输入 → 按需调用工具 → 保存结果**；细到执行内核是七段，而且第 6 段不往后走、直接回到第 3 段——所以这套流程是循环不是流水线。工作区、记忆、压缩都在这些步骤里生效。身份与状态的分界是这套架构的骨架：

- **`RuntimeContext`**（per-call）：`userId` / `sessionId`、字符串属性、类型化属性、`runId`。瞬态，不持久化，决定这次调用读写哪个状态槽位。
- **`AgentState`**（持久化）：对话上下文、压缩摘要、权限规则、Plan Mode 状态、任务与工具状态。由 `AgentStateStore` 保存，默认是 `JsonFileAgentStateStore`（根 `~/.agentscope/state/<agentId>/`）。
- **长期记忆**（跨 session）：`memory/YYYY-MM-DD.md` 只追加，后台节流任务合并进 `MEMORY.md`，每次 call 加载为**参考上下文**而非 System 指令。

状态分三层流转（调用内 / 跨调用 / 长期），框架自动在层之间搬数据；压缩、记忆提炼、后台维护都受节流闸门管着，不会每轮都跑。

<div style="text-align: center;">

![一次调用落在哪一段](./img/agentscope-call-timeline.svg)

</div>

<p style="text-align: center;">
图 3. 一次调用落在哪一段：左列是时间顺序（1 入参 → 2 洋葱 → 3 拼输入 → 4 调模型 → 5 跑工具 → 6 回第 3 段 → 7 收尾落库），右列是这一段归哪个分册；第 6 段那条虚线箭头说明循环是怎么闭合的（最多 10 轮，超限发 ExceedMaxIters 收尾），底排三条旁挂只消费或复制这条循环、不参与主链。
</p>

### The Extension Surface

围绕 ReAct 循环，Java 版的扩展面比 Python 版更「工程化」也更分散：

- **工具**：`Toolkit` 统一注册 Java 工具（`@Tool` 注解反射或继承 `ToolBase`）、MCP 客户端、技能；工具组可运行时切换。
- **权限**：五模式（DEFAULT / ACCEPT_EDITS / EXPLORE / BYPASS / DONT_ASK）+ 规则 DSL + 工具自带 `checkPermissions`（不可绕过）+ 危险路径保护。
- **中间件**：**5 个 hook**（`MiddlewareBase` 接口）——4 个洋葱型（`onAgent` / `onReasoning` / `onActing` / `onModelCall`，before/after 包裹）+ 1 个管道型（`onSystemPrompt`，顺序变换字符串）；`order()` 默认 1，数值越大越靠外层，同级保持注册顺序。源码级机制见 [Middleware 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Middleware.md)。
- **工作区**：`AGENTS.md` / `MEMORY.md` / `tools.json` / `skills/` / `subagents/` / `plans/` / `knowledge/` 一套逻辑目录，同一布局可落本机磁盘、共享 KV 或沙箱容器。
- **会话**：`AgentState` 持久化（core 的 `JsonFile` / `InMemory`，扩展的 Redis / JDBC / MySQL / PG / Mongo / COS / OSS，Service 的 JPA——只有部分后端支持版本 CAS）与 harness 的 `TranscriptStore`（不可变 JSONL 段）两套独立基础设施；harness 层**没有**会话对象，需要持久队列 / 后台调度 / 待答确认时上托管服务层的会话事件流（`SessionEventLog` + `DataSessionApiController`）。⚠️ 官方文档站描述的 `commits` / `blobs` / `exports` / `inbox` 四目录与 `checkpoint` 在 v2.0.4 源码未落地，源码级事实见 [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)。
- **服务化**：重新设计的 AgentScope Service（Session / Turn 模型 + 公共 SSE + 快照）+ Channel / Gateway（会话管理、per-session 并发、多 agent 路由），源码级的四平面划分、租约与票据机制见 [服务分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Service.md)。

### Why This Shape

这一节回答「这套架子为什么长成这样，各付出了什么代价」。四条取舍对应前面四个小节，最后一条是固定成本：

- **同一执行核、两种入口**：收益是 `call` 与 `streamEvents` 永远不会漂移——`call` 的最终 `Msg` 就是从 `AgentResultEvent` 取的，不存在「两套真相」；代价是任何事件语义调整会同时影响两条路径，下游必须用 `AgentEventType.fromValue` 而不是字符串硬匹配。
- **装配层用装饰而非继承**：收益是能力可裁剪（一串 `disableXxx()`）、可从 vanilla `ReActAgent` 迁移（`fromAgent()`）；代价是构造一个实例要装 19 个组件，排障时得同时看 `HarnessAgent` 与内层 `ReActAgent` 两层。
- **状态分三层、每层单一写者**：收益是短期 / 长期 / 日志三者的生命周期与隔离维度互不污染；代价是多套存储与命名空间规则并存，跨层一致性只靠 `saveStateToSession` 的时点保证。
- **能力一律走 SPI / Spec**：收益是换模型、换存储、换沙箱、换技能市场都不改 agent 代码；代价是默认值分散在多个 Spec 里（工具 5min 超时不重试，模型 5min 超时重试三次），且个别后端会静默退化——`AgentStateStore` 不支持乐观并发时，`saveIfVersion` 直接退化为无条件 `save`。
- **事件流是唯一出口**：收益是观测与执行共用同一份数据，工具、子 Agent、legacy hook 都往同一个 sink 发；代价是 `FluxSink` 用 `BUFFER` 无界缓冲——慢消费者不再对生产端形成背压。

固定成本还有两项：legacy `hook` 体系与新 `MiddlewareBase` 并存，读源码时要先分清事件来自哪个包；官方文档站描述的 Session Log 对象模型（`commits` / `blobs` / `exports` / `inbox`）在 v2.0.4 源码未落地，升级复核时必须回源码确认而不是照文档改配置。

## Execution Core (Source-level)

若想看「上面这些扩展面在源码里到底怎么串起来」，而不是只用 API，读 [执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)。它逐行核对 `v2.0.4` 源码（`ReActAgent` / `AgentBase` / `CallExecution` / `ToolExecutor` / `PermissionEngine` / `MiddlewareChain` / `ModelRegistry` / `HarnessAgent` / `AgentStateStore`），把七个分册没展开的底层机制一次讲清：

- **执行核是同一个**——`call()` 与 `streamEvents()` 共用 `buildAgentStream`，`observe()` 不是执行核；整条链路订阅惰性（`Flux.create` + `Mono.deferContextual`）。
- **「完全无状态」靠 `CallExecution` 实例 + Reactor Context**：per-call 可变状态放在 per-call 作用域，Reactor Context 只存 scope 引用；同 `(userId, sessionId)` slot 串行、异 slot 并发。`maxIters` 默认 **10**（不是 `ReactConfig` 的 20）。
- **事件流源头是 `FluxSink`**（BUFFER 无界缓冲、每次订阅独立 sink），消息聚合分两层（增量块 → `ReasoningContext` 三个累加器；`call` 的最终 `Msg` 从 `AgentResultEvent` 取）。
- **工具默认并行**：`Flux.mergeSequential` 并发且保序，不安全工具单独串行槽；单工具异常不中断整批。
- **权限 6 步决策链**：deny → ask → 工具自检（bypass-immune）→ allow → BYPASS 兜底 → 默认 ASK；工具自带检查先于 BYPASS，BYPASS 绕不过返回 DENY/ASK 的工具。
- **中间件 6 方法**（5 拦截 + `order()`）：`build()` 里按 `order` 降序稳定排序，从后向前递归组合，第一个成最外层。
- **结构化输出双路径**：native（`response_format`）解析失败只告警不重试；fallback 注入 `generate_response` 合成工具，失败作为错误 tool result 回灌由循环再试。
- **模型容错**：retry 用 Reactor `Retry.backoff`；fallback 是 `modelForCall()` 匿名 `Model` 包装，`switchOnFirst` 首个错误信号切备用；`model("dashscope:qwen-plus")` 整串交 Provider 正则匹配，Registry 不按冒号 split。
- **Harness 组合（非继承）** `ReActAgent`：`build()` 按阶段注入 stateStore / sandbox / workspace / messageBus / middlewares / toolkit / skills / plan。
- **状态持久化无 `checkpoint` 类**：每次 call 后 `saveStateToSession`，`ConflictPolicy` 三值处理跨副本冲突；v2.0.4 真实落地是 `AgentStateStore` + harness `TranscriptStore`，**不是**文档站的 `commits`/`blobs`/`exports`。

这一册不复述 API 与默认值，只回答「源码里到底怎么实现」；功能语义仍以各分册为准，两者冲突时以源码事实为准并在文中标注。

## How to Read the Subsystem Notes

各分册按「**装配 → 模型 → 边界 → 状态 → 持久 → 隔离 → 能力 → 协作 → 回流 → 可观测 → 服务 → 检索 → 接入 → 协议**」十四条线组织，大致对应上面 `The Extension Surface` 一节枚举的那些扩展维度。只想把框架用起来的读者读完 Quickstart 与 Architecture Overview 即可；要改框架行为、或判断某个能力该不该自己补，按下面几条线找对应分册。[Middleware 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Middleware.md) 是唯一的横切扩展面归属页——四个洋葱钩子加一个转换钩子承载了压缩、追踪、记忆、技能、沙箱借还等几乎所有工程能力，要自己写中间件或判断某个横切能力该挂在哪一层，从它入手。

<div style="text-align: center;">

![十四条线归成四堆](./img/agentscope-reading-map.svg)

</div>

<p style="text-align: center;">
图 4. 十四条线归成四堆：四列从左到右是「一次调用内部 → 数据与状态 → 复用与协作 → 对外与运维」，它不是模块划分而是「带着什么问题该翻哪几册」；横切的 Middleware 不在四列里，底排第二条说明各册之间只互相链接、不互相复述。
</p>

**装配线：一次调用长什么样。**[智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md) 讲智能体接口与调用方式——`Agent` 三段式接口组合、`ReActAgent.Builder` 完整参数、实例生命周期、结构化输出、单次执行控制句柄 `AgentRun`、中断与 HITL、模型容错。串起「一次 call 内部发生了什么」的另一半在 [消息分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Message.md)：`Msg` + `AgentEvent` 双视图，`call` 消费全部事件还你一条 `Msg`、`streamEvents` 逐事件交给你，以及和 harness 远程线格式、Service 持久事件的边界。该册还补齐了类型层——`Msg` 的四个角色子类与**构造期角色-内容校验矩阵**（`USER` 不能带 thinking、`SYSTEM` 只能带 text、`TOOL` 为兼容不校验）、`ContentBlock` 九种块的关键字段与 `Source` 两种形态、`with*` 丢子类型等三个副本陷阱，以及 `Formatter` 如何把同一条 `Msg` 压成三家不同的 wire 报文（`format` / `parseResponse` 双程，`applyTools` 带 endpoint 探测重载）。HarnessAgent 作为该装配层的内部架构——委托装饰器模式、`build()` 的 18 个中间件固定装配链、按领域分组的内置工具、运行时转发与 `RuntimeContext` 注入、隔离并发——见 [HarnessAgent 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/HarnessAgent.md)。

**模型线：一个 `modelId` 怎么变成一条流。**[模型分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Model.md) 是上面「模型实现不在 core 里」那条事实的展开——`Model` 只有两个必实现成员加四个能力位、`ChatModelBase.stream()` 是 `final` 所以追踪无法绕过、`ModelRegistry` 的四层解析（named → 缓存 → 用户 factory → SPI）与三态缓存身份规则、十个 provider 的匹配 pattern 与环境变量、`deepseek`/`glm`/`kimi`/`minimax` 如何用同一份 `OpenAIChatModel` 只换 Formatter、四个能力位如何决定结构化输出走原生 `response_format` 还是合成 `generate_response` 工具、`ModelContextWindows` 查表与压缩阈值（未命中就落 160k 兜底）的联动，以及 `HttpTransport` 的五个超时默认值与「吐出可见内容后不再重试」的重试闸门。它同时校准了文档站两处与源码不符的说法（`CredentialBase → ChatModelBase` 继承树、`listModels()` 可用性）。模型降级与失败转移仍在 [执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)，两册不重复。

**边界线：工具与工具调用这条路。**[工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md) 把工具体系、权限（五模式 + 规则 DSL + 工具自带 `checkPermissions`）、中间件（5 个 hook）、Plan Mode 合在一册，并新增 **Internal Architecture**（Toolkit/ToolRegistry/ToolExecutor/ToolBase/ReflectiveFunctionTool/ToolMethodInvoker/ToolSchemaGenerator/ToolRequestConfig 等组件职责与协作）与 **Execution Chain**（从 `acting` → `evaluatePermissions` 前瞻闸门 → `runToolBatch` → `ToolExecutor.executeAll` 并发分区 → `executeCore` → 反射调用 → 结果转换的完整链路图），权限章还深挖了 **Two Safety Layers**（前瞻引擎闸门 vs 工具自带安全自检）并订正了「危险路径非框架强制」的误读，以及 **Permission Management**（配置注入与不可变快照、运行时模式切换、子 Agent 层级权限继承、HITL 决策闭环固化、Spring Boot Admin 只读可观测端点）。它们都挂在「一次工具调用怎么被放行、执行、拦截」这条链上。与 Python 版 7-hook 反射自动检测不同，Java 版是 5 个 hook + 显式 `order()` 排序。

**状态线：上下文与记忆。**[上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md) 讲 `AgentState` 与它的存储实现、`RuntimeContext` 的 per-call 语义、上下文压缩与工具结果卸载的取舍、两层长期记忆（概念层）。记忆实现部分按生命周期拆成三册：[记忆总览](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md) 给五层心智模型、短期真源、命名空间隔离与 deprecated 的 v1 `Memory`；[压缩分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Compaction.md) 讲动态窗口、两道非 LLM 裁剪与 cutoff 二分、摘要的四道闸门、offload 与整体替换的时序、`SYSTEM` 的旁路拼回，以及 v2.0.5 的推理期溢出恢复，末尾附失败矩阵与调参速查；[长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md) 讲日账 + 策划版两层文件、水位 + CAS 合并、节流与清理、托管记忆库与 deprecated 扩展后端；[会话日志分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/SessionLog.md) 讲 `sessions/*.jsonl` 的转录、检索与跨机同步。最值得记的一条订正：core 的 `memory` 包在 2.0.0 已整体废弃，v2 记忆能力全部迁到 harness 层。

**持久线：会话恢复与服务化。**[会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md) 把持久化拆成两层讲——`AgentStateStore` 的覆盖写与版本 CAS（`saveIfVersion` 三态、`ConflictPolicy` 三档、每个 slot 一本版本账、关机保存路径、9 种后端谁支持版本），以及 `TranscriptStore` / 工作区 JSONL 组成的不可变段历史；文档站那套 Session Log 对象模型（`commits`/`blobs`/`exports`/`inbox`）降为附录对照；会话编排不在 harness——`AgentSession` 本版不存在，真正落地的是服务层「会话记录 + append-only 事件流」（`SessionEventLog` / `DataSessionApiController`），文档站 API 与它的逐项对应见该分册 [Session API 段](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md?id=session-api)；[工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md) 解决 Agent 与文件世界的关系，拆成工作区目录 / 文件系统访问模式 / 沙箱后端三个正交关注点，再加一层 `BaseStore` 的并发语义（`putIfVersion` 契约、哪些实现根本没覆写、COS / OSS 只是读-比对-写而非原子 CAS），是 HarnessAgent 定义与进化的 source of truth。

**隔离线：沙箱执行环境。**[沙箱分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Sandbox.md) 把「agent 的命令与文件读写放进隔离环境」这件事从机制层面讲清——`Sandbox` / `SandboxClient` SPI、acquire 优先级链、`SandboxLifecycleMiddleware` 的 per-call 借还、IsolationScope 的顺序复用语义、工作区投影与快照的协作顺序、文件系统桥如何把读写转发进容器、五种后端对照、以及 USER / AGENT / GLOBAL 多并发串行化的执行护栏。它与 [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md) 互补：Workspace 讲文件世界的关系（目录 / 身份 / 三种 filesystem 模式），Sandbox 讲隔离环境本身。

**能力线：可复用能力与委派。**[技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md) 覆盖 Skill 与子 Agent——Skill 是「能力包」（`SKILL.md` + 参考文档，解决上下文预算问题），子 Agent 是「能力的执行体」，两者共用工作区声明与沙箱投影机制，合册最能看清「委派」这条链路。Skill 分册深挖了**双轨加载架构**（core 的 `SkillBox`+`DynamicSkillMiddleware` 按 signature 缓存 temp 目录 vs harness 的 `SkillRuntime`+`SkillCatalog` 按 scope key 隔离，都把授权视图存进 `RuntimeContext`）与**自管理源码机制**（`SkillManageTool` 六 action、`SkillPromoter` 晋升五步、`SkillUsageRecord` 状态机 DRAFT→ACTIVE→STALE→ARCHIVED、`SkillSecurityScanner` 危险正则库、`SkillAuditLog` 审计）。

**协作线：多个 agent 怎么一起干一件事。**[团队分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Team.md) 讲与子 Agent 平行的那条路——子 Agent 是单向下派、结果回父，团队是**一块共享看板加一个邮箱**：`teams/{ns}/{team}` 下四个命名空间（`meta` / `tasks` / `members` / `messages`），`TeamClient` 一个接口两种实现（本地 `BaseStore` CAS 对齐 Claude 的文件锁，控制面走 HTTP），任务四状态（pending → in_progress → completed / failed）配 `claimTask` 的五道前置判断（幂等 → 版本 → 归属 → blockedBy → CAS），`sendMessage` 拒绝自发自收、写完再 `TeamWakeups` 把成员名翻译成 session id 唤醒对方。三个容易踩的点：本地实现**拒绝** `spawnMember` / `shutdownMember` / 三个 plan 操作（必须控制面），`deliverNotification` 用同步 `block()` 落盘是因为「fire-and-forget 会和紧接着读收件箱的调用者赛跑」，以及 worker 的系统提示里那句硬约束——**这一轮就是它的全部执行，会话里没有人**。

**回流线：线上轨迹怎么反哺模型。**[训练分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Training.md) 讲影子流量：100% 请求照旧走生产模型，被选中的那次在 `PostCallEvent` 之后异步复制一份、换到 Trinity 模型上重跑，攒 `response.getId()` 当 msg_ids、算 reward、提交 feedback，再由独立定时器 commit 触发训练。四个概念要分清——Task（`task-{uuid}`）、Run（同 Task 的第 N 次执行）、msg_id（训练侧编号，不是 core 的 `Msg` id）、reward（你唯一必须实现的部分）。它挂在 **legacy hook** 面（`AgentBase.addSystemHook`，`priority()=500` 业务之后跑）而不是 middleware 面；`TrinityModelAdapter` 是组合 `OpenAIChatModel`（Trinity Chat 兼容 OpenAI 格式）并**强制 `stream(false)`**；`AgentCloner` 只支持 `ReActAgent` 且靠反射取私有字段。源码里两处并发隐患该记着：`callInputs` 以 agentId 为键（同一 agent 并发调用会互相覆盖输入）、影子执行是 `block()` 在 boundedElastic 上。

**可观测性线：追踪、事件与导出。**[可观测性分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md) 把「一次调用内部每一步如何被记录、追踪、导出」讲清——现代 `AgentEvent` 31 事件流（与 Message 分册的双视图同源）、挂在 middleware 链上的 `OtelTracingMiddleware`（产出符合 GenAI semantic conventions 的 OpenTelemetry span）、已废弃的 legacy `hook` 体系（`JsonlTraceExporter` 反射注入 `trace_id`/`span_id` 的 JSONL 本地 trace），以及 studio extension 更完整的遥测桥；还补上两套事件的翻译关系——执行期 `AgentEvent` 如何经 `SessionEventMapper` 变成落库的 `SessionEventTypes`（持久 / 仅预览 / 丢弃三类规则、64 KB 载荷截断），这是「流式看得到、库里的却少一截」这类困惑的根。它同时订正了「core 无 metrics registry、指标是 admin starter 领域」这一常见误读。

**服务线：一次 turn 怎么跨平面跑完。**[服务分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Service.md) 处理的是「产品化」这一层，与前面十条线的关系是包含而非并列——它把上面的执行核、工具、沙箱、记忆、会话事件全部搬进一个多副本托管运行时。要点：`agentscope-service` 里 Java 只有 172 个主源类（gateway 1 / common 109 / dataplane 46 / scheduler 16），**控制面 `aistio` 是 Go 的 505 个文件**，所以 Issue / Team / Workflow / Attempt / Endpoint 在 Java 侧没有实体，只以 `HitlDecisionFence`、`ManagedTurnContext` 里的 fence 字段出现；网关是纯路径路由（`/api/internal/**` 在边缘直接 404、剥离伪造内部头、SSE 超时 1h），同一个 `/api/sessions/**` 前缀被按 order 分给数据面与控制面；会话状态由两个平面分段写（生命周期归控制面、运行态归数据面）；turn 用**逐 turn 独立的 lease owner**（`instanceId + "/" + UUID`）互斥，中断票据靠心跳跨副本消费，所以不需要粘性路由；HITL 里**持久票据才是决策权威**、本地 future 只是续体；`self_hosted` 环境下 Brain 关掉文件系统与 shell 工具、只注册 schema，由 worker 认领工单执行后以 `user.tool_result` 唤醒。该册还给出文档站 50 页 Service 文档与代码的逐项校准表。

**检索线：知识怎么进上下文。**[RAG 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/RAG.md) 处理一个「被标废弃却完整发货」的子系统：core 的 7 个 `rag` 类全部 `@Deprecated(forRemoval = true, since = "2.0.0")`，扩展侧却有 133 个类、5 个向量库、4 个 reader、3 家 embedding 与 4 个平台对接。真正需要记住的机制只有几条——`RAGMode` 三值决定走 `GenericRAGHook`（只听 `PreCallEvent`、一次 call 查一次、末尾追加一条 `<retrieved_knowledge>` 用户消息、失败只 warn）还是走 `retrieve_knowledge` 工具（结果进历史、可被引用）；文档 id 是 `UUID v3(docId + chunkId + content)`，所以重复入库是覆盖、改字就是新文档；阈值**不交给向量库**，由 `SimpleKnowledge` 在 `limit` 截断后再过滤；`SEMANTIC` 切块实际退化为按段落切；Milvus 的 L2 距离被 `1/(1+d)` 映射成伪相似度，默认阈值 0.5 几乎不过滤。文档站把 `ragMode` 选项写成「AGENTIC / STATIC / NONE」，源码里没有 `STATIC`。

**接入线：平台消息怎么变成一次 turn。**[Channel 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Channel.md) 讲 SPI 在 harness（`Gateway` / `ChannelManager` / `ChannelRouter` / `MsgContext` / `SessionTurnGate` / `WakeupDispatcher`）、实现在 extensions（6 个平台 + 公共三件套）。三条最该记的事实：**九级路由**（explicit → peer → peer.parent → guild+roles → guild → team → account → channel → default，层内按 `bindings` 顺序）；**`DmScope` 默认 `MAIN`**，多用户忘配会让所有私聊挤进同一 session；**网关是「忙则丢弃」而不是排队**——`TurnBusyException` 被映射成空 `Mono`，不丢消息靠平台重投加 `InboundEventDeduplicator.firstSeen`，而跨会话的唤醒由 `WakeupDispatcher` 从持久队列补，所以「入站可丢、唤醒不可丢」。此外 `BotLoopGuard` 默认 20 条/60s、冷却 60s（对标 OpenClaw），GitHub/GitLab 还会用 `GET /user` 认出自己以免回复自己，微信则靠 `claimId` + 代际租约防止同一消息被回复两次。

**协议线：Agent 怎么对外说话。**[协议分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Protocol.md) 把 `agentscope-extensions-protocol` 下的四个面一次讲完（主源 133 类）：A2A 是**双向**的——`A2aAgent` 继承 `AgentBase`，远端 agent 包装后与本地无异，但它每次调用都重拉 AgentCard、把整包 memory 转成一条 `Message` 发出且不设 `contextId`/`taskId`，所以是「把远端当模型」而非「把远端当会话」；AG-UI 把事件流翻成 SSE，`threadId` 直接当 sessionId，一个 thread 只允许一个活跃 run（冲突返回 `AGUI_INTERRUPT_CONTRACT_ERROR`），HITL 靠「`interrupt` 带 `tool_call` / `input_required` → 前端处理 → 下一轮带 `resume[]`」回环；Chat Completions 最薄，12 个类几乎全是 DTO，流式必须处理「增量 + 末帧累计」的重复文本，`finish_reason` 只有 `tool_calls` 与 `stop`；Agent Protocol 是自家的 `/tasks` 任务面，有落盘任务记录与 SSE 重放位点，也是四者中唯一自带 `@RestController` 的（端点无 base path，直接落在应用根上）。四个面的共同点更重要：**协议模块只做转换与组装，不监听端口**，唯一的缝是 `RuntimeContext`。

## Comparison With Python AgentScope

同族两个框架的逐项对照（Python 侧事实见 [AgentScope 主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md)及其分册，Java 侧为 v2 文档事实）：

| 维度 | AgentScope（Python） | AgentScope Java |
| :--- | :--- | :--- |
| 语言 / 并发模型 | Python 3，asyncio + `AsyncGenerator` | Java 17+，Reactor `Mono` / `Flux` |
| Agent 抽象 | 单一 `Agent` 类，能力全内置 | `ReActAgent` 基础循环 + `HarnessAgent` 薄包装装配 |
| 入口方法 | `reply()` / `reply_stream()` | `call()` → `Mono<Msg>` / `streamEvents()` → `Flux<AgentEvent>` / `observe()` |
| 中间件 | 7 hook（6 onion + 1 transformer），反射自动检测 | **5 个 hook**（4 onion + 1 transformer），`order()` 显式排序 |
| 权限 | 5 模式 + 三级规则 + `bypass_immune` 安全 ASK | 5 模式 + 规则 DSL + `ToolBase.checkPermissions` 恒生效（bypass-immune）+ 危险路径强制 ASK |
| 上下文压缩 | `ContextConfig` 三 ratio + `SummarySchema` 五维摘要 | `CompactionConfig`（token / 消息条数双触发，动态阈值）+ `ToolResultEvictionConfig`（宽度卸载，与压缩正交） |
| 记忆 | 三类长期记忆中间件 | 两层记忆（`memory/YYYY-MM-DD.md` 日流水账 + `MEMORY.md` 策划版）+ `memory_search` / `memory_get` / `memory_save` / `session_search` 四个工具 |
| 工作区 | `BackendBase` 三原语 + 6 种 workspace 后端 | 逻辑目录布局 + 3 种 filesystem 模式 + 5 种沙箱后端 + `IsolationScope` |
| 会话持久化 | `AgentState` Pydantic 模型 + SQL / Redis storage | `AgentState` + `AgentStateStore`（**主存储**，默认 `JsonFileAgentStateStore`，多后端里只有部分支持版本 CAS）+ harness `TranscriptStore`（不可变 JSONL 段） |
| 服务化 | FastAPI app + Web UI + `MessageBus` 六原语 | AgentScope Service（Session / Turn + 公共 SSE）+ Channel / Gateway + Spring starters |
| 技能 | `skill/` 包 + Jinja2 渲染 | 四层合成（projectGlobal → 市场 → workspace/skills → <userId>/skills）+ 市场后端（Git / Nacos / MySQL / classpath）+ 自学习闭环 |
| 子 Agent | `A2AAgent` 适配器 + Pipeline 编排 | `subagents/*.md` 声明 + `agent_spawn` + 远程 Agent Protocol（HTTP SSE） |
| 实时语音 | `RealtimeAgent` 专篇 | v2 文档未见对应章节 |

一句话总结差异：**Python 版把 Harness 层能力压进 Framework 核心，Java 版则把工程能力做成了可替换的装配层**（filesystem / store / sandbox / skill repository 全是 SPI），换存储、换沙箱、换技能市场都不改 agent 代码——这是它「distributed, production-grade」定位的直接体现。

## Links

- [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)
- [LangChain4j](/docs/CS/AI/LLM/LangTool/LangChain4j.md) / [LLM 应用开发框架](/docs/CS/AI/LangTools.md)
- [DSH](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md) / [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) / [OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md) / [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Agent Theory](/docs/CS/AI/LLM/Agent/Theory/Agent.md) / [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) / [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) / [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)

## References

- [AgentScope Java 快速开始](https://java.agentscope.io/v2/zh/docs/quickstart)
- [AgentScope Java 模型层](https://java.agentscope.io/v2/zh/docs/building-blocks/model)
- [AgentScope Java Harness 架构](https://java.agentscope.io/v2/zh/docs/harness/architecture)
- [AgentScope Java 工作区](https://java.agentscope.io/v2/zh/docs/harness/workspace)
- [AgentScope Java 文件系统](https://java.agentscope.io/v2/zh/docs/harness/filesystem)
- [AgentScope Java 会话日志](https://java.agentscope.io/v2/zh/docs/harness/session-log)
- [AgentScope Java 技能](https://java.agentscope.io/v2/zh/docs/harness/skill)
- [AgentScope Java 子 Agent](https://java.agentscope.io/v2/zh/docs/harness/subagent)
- [AgentScope Java Channel](https://java.agentscope.io/v2/zh/docs/harness/channel)
- [AgentScope Java RAG 概览](https://java.agentscope.io/v2/zh/integration/rag/overview)
- [AgentScope Java RAG Simple](https://java.agentscope.io/v2/zh/integration/rag/simple)
- [AgentScope Java Channel 适配器](https://java.agentscope.io/v2/zh/integration/channel/index)
- [AgentScope Java 协议概览](https://java.agentscope.io/v2/zh/integration/protocol/overview)
- [AgentScope Java A2A](https://java.agentscope.io/v2/zh/integration/protocol/a2a)
- [AgentScope Java AG-UI](https://java.agentscope.io/v2/zh/integration/protocol/agui)
- [AgentScope Java Agent Protocol](https://java.agentscope.io/v2/zh/integration/protocol/agent-protocol)
- [AgentScope Java 托管服务](https://java.agentscope.io/v2/zh/service/index)
- [AgentScope Java Service API 参考](https://java.agentscope.io/v2/zh/service/api-reference)
- [AgentScope Java Release Notes](https://java.agentscope.io/v2/zh/docs/others/release-notes)
- [AgentScope Java 上生产指南](https://java.agentscope.io/v2/zh/docs/others/going-to-production)
- [agentscope-java GitHub](https://github.com/agentscope-ai/agentscope-java)

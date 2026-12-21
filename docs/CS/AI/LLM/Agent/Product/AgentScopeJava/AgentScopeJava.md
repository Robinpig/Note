## Introduction

AgentScope Java 是 AgentScope 的 **Java 实现**，仓库 `agentscope-ai/agentscope-java`，自我定位一句话：**Build distributed, production-grade, long-running agents**（构建分布式的、生产级的、长运行的智能体）。这三个定语就是它与本库已收录的 Python 版 [AgentScope](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md) 的定位差异——Python 版的关键词是 flexible yet robust multi-agent platform，Java 版的关键词是**分布式与长运行**。

必须先说清一个容易混淆的前提：**agentscope-java 与 agentscope 是同一家族下用不同编程语言开发的两个独立框架**，不是同一个项目的语言绑定，也不是 Python 版的移植层。两者共享 AgentScope 品牌、模型无关（model-agnostic）的思路与 ReAct 主循环这些核心思想，但代码库、API 形态、工程约定完全独立：Python 版是 `async` / `AsyncGenerator` 世界，Java 版是 Reactor 的 `Mono` / `Flux` 世界；Python 版把一切能力塞进单一 `Agent` 类，Java 版拆成 `ReActAgent`（基础循环）与 `HarnessAgent`（工程能力装配）两层。读 Python 版笔记建立的直觉在这里只能复用一半，**差异部分正是本笔记要记录的主体**。

本笔记以官方文档 **v2 线**为基准，版本事实：JDK 17+（`pom.xml` `<java.version>17`）、Maven 3.9+；GA 线最新 **v2.0.5**（commit `5df96ea7`，2026-11-14 发布，订正了此前「v2.0.4 为最新」的记载；仓库另有 `v2.1.0-beta2` 的 beta 标签，不计入 GA）。本枢纽及其余分册的事实来源仍是**本地 `v2.0.4` 源码树逐包核对**（`/Users/robin/Projects/agentscope-java`，git tag `v2.0.4`）+ 官方文档站（v2 中文文档全量抓取）+ GitHub 仓库元数据 + Maven Central 坐标；新增的 [Middleware 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Middleware.md) 单独锚定 `v2.0.5`，因 `middleware` 包的四个文件在两版间 blob SHA 完全一致，两处结论可互认。凡涉及类名、方法签名、默认值、枚举值的地方，一律以源码为准，文档与源码冲突时以源码为准并在文中标注。

本笔记采用「枢纽 + 分册」结构，与 Python 版 AgentScope 家族的分册惯例对齐（主笔记 + 分册同目录，分册不带文件名前缀）。各专题已拆为独立分册（均基于本地 `v2.0.4` 源码逐包核对，统一放在 `AgentScopeJava/` 子目录）。各分册由哪里接手、按什么顺序读，见下文 [How to Read the Subsystem Notes](#how-to-read-the-subsystem-notes)。

## Modules And Versions

AgentScope Java 按「核心 / Harness / 扩展」分层发包，Maven groupId 统一为 `io.agentscope`，Central 上已发布上百个构件（2026-10-15 实测）。版本由 `agentscope-dependencies-bom` / `agentscope-bom` 统一管。

| 层 | 构件 | 内容 |
| :--- | :--- | :--- |
| 核心 | `agentscope-core` | `ReActAgent`、`Toolkit`、消息与事件、权限、状态存储、`ModelRegistry` SPI |
| Harness | `agentscope-harness` | `HarnessAgent`、工作区、文件系统、沙箱、记忆、会话日志；依赖 core，一个坐标即可拉起 |
| 模型扩展 | `agentscope-extensions-model-{openai,openai-official,dashscope,gemini,anthropic,ollama}` | 各厂商 Chat Model + Credential + Formatter |
| 存储扩展 | `agentscope-extensions-{redis,jdbc,mongodb}` | 分布式 `AgentStateStore` / `BaseStore` / 快照 |
| 沙箱扩展 | `agentscope-extensions-sandbox-{docker,kubernetes,daytona,e2b,agentrun}` | 五类沙箱后端（Docker / K8s / Daytona / E2B / 阿里云 AgentRun） |
| 频道扩展 | `agentscope-extensions-channel-{feishu,dingtalk,wecom,weixin,github,gitlab}` | 消息平台接入 |
| 技能扩展 | `agentscope-extensions-skill-{git,mysql}-repository`、`agentscope-extensions-nacos-skill` | 技能市场后端 |
| 框架集成 | `agentscope-{openai,dashscope,...}-spring-boot-starter`、`agentscope-admin-spring-boot-starter` | Spring Boot 自动装配；另有 Micronaut / [Quarkus](/docs/CS/Java/Quarkus.md) 扩展 |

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

![AgentScope Java 分层](img/agentscope-java-layers.svg)

图读法：左列自上而下是「入口 → 执行核 → 装配层 → 扩展构件 → 底座」，实线表示调用方向而不是依赖倒置——`HarnessAgent` 调 `ReActAgent`，两者都不认识具体 model / store / sandbox 实现。右列不是另一套模块，而是同一批对象在三种时间尺度上的存在形式：`RuntimeContext` 每次 call 新建、`AgentState` 按 `(userId, sessionId)` 持久、长期记忆跨会话累积，Session Log 则把发生过的都记成 append-only 事件。虚线标出「谁读写谁」：执行核读 per-call 上下文并把结果写回 `AgentState`；装配层在每次 call 前把 filesystem / sandbox / workspace 塞进 `RuntimeContext`。把这张图记住，后面每一节都是在放大其中一个方块。

### Two Agent Classes, One Loop

Java 版把 Python 版的「单一 `Agent` 类」拆成两层，这是两版架构最直观的差异：

| 层 | 类 | 提供什么 |
| :--- | :--- | :--- |
| 基础循环 | `ReActAgent` | 「模型推理 → 执行工具 → 结果交回模型」的循环，加权限、HITL、上下文与状态管理、中间件、事件流 |
| 工程装配 | `HarnessAgent` | 内部封装 `ReActAgent`（薄包装，builder 接口大体一致），额外内置工作区、长期记忆、上下文压缩、技能、子 Agent、沙箱、会话日志与恢复 |

ReAct 循环本身两版一致；Harness 的内置能力在循环的相应阶段参与工作，推理-执行循环本质上没有变化。

### One Execution, End To End

一次执行读起来是四步：**读取当前会话状态 → 构建模型输入 → 按需调用工具 → 保存结果**。工作区、记忆、压缩都在这些步骤里生效。身份与状态的分界是这套架构的骨架：

- **`RuntimeContext`**（per-call）：`userId` / `sessionId`、字符串属性、类型化属性、`runId`。瞬态，不持久化，决定这次调用读写哪个状态槽位。
- **`AgentState`**（持久化）：对话上下文、压缩摘要、权限规则、Plan Mode 状态、任务与工具状态。由 `AgentStateStore` 保存，默认是 `JsonFileAgentStateStore`（根 `~/.agentscope/state/<agentId>/`）。
- **长期记忆**（跨 session）：`memory/YYYY-MM-DD.md` 只追加，后台节流任务合并进 `MEMORY.md`，每次 call 加载为**参考上下文**而非 System 指令。

状态分三层流转（调用内 / 跨调用 / 长期），框架自动在层之间搬数据；压缩、记忆提炼、后台维护都受节流闸门管着，不会每轮都跑。

### The Extension Surface

围绕 ReAct 循环，Java 版的扩展面比 Python 版更「工程化」也更分散：

- **工具**：`Toolkit` 统一注册 Java 工具（`@Tool` 注解反射或继承 `ToolBase`）、MCP 客户端、技能；工具组可运行时切换。
- **权限**：五模式（DEFAULT / ACCEPT_EDITS / EXPLORE / BYPASS / DONT_ASK）+ 规则 DSL + 工具自带 `checkPermissions`（不可绕过）+ 危险路径保护。
- **中间件**：**5 个 hook**（`MiddlewareBase` 接口）——4 个洋葱型（`onAgent` / `onReasoning` / `onActing` / `onModelCall`，before/after 包裹）+ 1 个管道型（`onSystemPrompt`，顺序变换字符串）；`order()` 默认 1，数值越大越靠外层，同级保持注册顺序。源码级机制见 [Middleware 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Middleware.md)。
- **工作区**：`AGENTS.md` / `MEMORY.md` / `tools.json` / `skills/` / `subagents/` / `plans/` / `knowledge/` 一套逻辑目录，同一布局可落本机磁盘、共享 KV 或沙箱容器。
- **会话**：`AgentState` 持久化（core 的 `JsonFile` / `InMemory`，扩展的 Redis / JDBC / MySQL / PG / Mongo / COS / OSS，Service 的 JPA——只有部分后端支持版本 CAS）与 harness 的 `TranscriptStore`（不可变 JSONL 段）两套独立基础设施；harness 层**没有**会话对象，需要持久队列 / 后台调度 / 待答确认时上托管服务层的会话事件流（`SessionEventLog` + `DataSessionApiController`）。⚠️ 官方文档站描述的 `commits` / `blobs` / `exports` / `inbox` 四目录与 `checkpoint` 在 v2.0.4 源码未落地，源码级事实见 [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)。
- **服务化**：重新设计的 AgentScope Service（Session / Turn 模型 + 公共 SSE + 快照）+ Channel / Gateway（会话管理、per-session 并发、多 agent 路由）。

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

各分册按「**装配 → 边界 → 状态 → 持久 → 隔离 → 能力 → 可观测**」七条线组织，大致对应上面 `The Extension Surface` 一节枚举的那些扩展维度。只想把框架用起来的读者读完 Quickstart 与 Architecture Overview 即可；要改框架行为、或判断某个能力该不该自己补，按下面几条线找对应分册。[Middleware 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Middleware.md) 是唯一的横切扩展面归属页——四个洋葱钩子加一个转换钩子承载了压缩、追踪、记忆、技能、沙箱借还等几乎所有工程能力，要自己写中间件或判断某个横切能力该挂在哪一层，从它入手。

**装配线：一次调用长什么样。**[智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md) 讲智能体接口与调用方式——`Agent` 三段式接口组合、`ReActAgent.Builder` 完整参数、实例生命周期、结构化输出、单次执行控制句柄 `AgentRun`、中断与 HITL、模型容错。串起「一次 call 内部发生了什么」的另一半在 [消息分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Message.md)：`Msg` + `AgentEvent` 双视图，`call` 消费全部事件还你一条 `Msg`、`streamEvents` 逐事件交给你，以及和 harness 远程线格式、Service 持久事件的边界。HarnessAgent 作为该装配层的内部架构——委托装饰器模式、`build()` 的 18 个中间件固定装配链、按领域分组的内置工具、运行时转发与 `RuntimeContext` 注入、隔离并发——见 [HarnessAgent 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/HarnessAgent.md)。

**边界线：工具与工具调用这条路。**[工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md) 把工具体系、权限（五模式 + 规则 DSL + 工具自带 `checkPermissions`）、中间件（5 个 hook）、Plan Mode 合在一册，并新增 **Internal Architecture**（Toolkit/ToolRegistry/ToolExecutor/ToolBase/ReflectiveFunctionTool/ToolMethodInvoker/ToolSchemaGenerator/ToolRequestConfig 等组件职责与协作）与 **Execution Chain**（从 `acting` → `evaluatePermissions` 前瞻闸门 → `runToolBatch` → `ToolExecutor.executeAll` 并发分区 → `executeCore` → 反射调用 → 结果转换的完整链路图），权限章还深挖了 **Two Safety Layers**（前瞻引擎闸门 vs 工具自带安全自检）并订正了「危险路径非框架强制」的误读，以及 **Permission Management**（配置注入与不可变快照、运行时模式切换、子 Agent 层级权限继承、HITL 决策闭环固化、Spring Boot Admin 只读可观测端点）。它们都挂在「一次工具调用怎么被放行、执行、拦截」这条链上。与 Python 版 7-hook 反射自动检测不同，Java 版是 5 个 hook + 显式 `order()` 排序。

**状态线：上下文与记忆。**[上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md) 讲 `AgentState` 与它的存储实现、`RuntimeContext` 的 per-call 语义、上下文压缩与工具结果卸载的取舍、两层长期记忆（概念层）。记忆子系统的设计实现——四件套算法（`MemoryConfig`/`MemoryFlushManager`/`MemoryConsolidator`/两中间件）、flush 与 consolidate 的写入合并链路、`MemoryConsolidator` 水位 + CAS 并发安全、中间件调度节流（`FLUSH_QUEUES` 按 key 合并、`shouldFlushNow` 三态 trigger、`IsolationScope` 对齐命名空间）、三个工具落点（`MemorySaveTool` 双写唯一授权入口、`MemorySearchTool` 纯关键词不接 LLM）——见 [记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)。最值得记的一条订正：core 的 `memory` 包在 2.0.0 已整体废弃，v2 记忆能力全部迁到 harness 层。

**持久线：会话恢复与服务化。**[会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md) 把持久化拆成两层讲——`AgentStateStore` 的覆盖写与版本 CAS（`saveIfVersion` 三态、`ConflictPolicy` 三档、每个 slot 一本版本账、关机保存路径、9 种后端谁支持版本），以及 `TranscriptStore` / 工作区 JSONL 组成的不可变段历史；文档站那套 Session Log 对象模型（`commits`/`blobs`/`exports`/`inbox`）降为附录对照；会话编排不在 harness——`AgentSession` 本版不存在，真正落地的是服务层「会话记录 + append-only 事件流」（`SessionEventLog` / `DataSessionApiController`），文档站 API 与它的逐项对应见该分册 [Session API 段](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md?id=session-api)；[工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md) 解决 Agent 与文件世界的关系，拆成工作区目录 / 文件系统访问模式 / 沙箱后端三个正交关注点，再加一层 `BaseStore` 的并发语义（`putIfVersion` 契约、哪些实现根本没覆写、COS / OSS 只是读-比对-写而非原子 CAS），是 HarnessAgent 定义与进化的 source of truth。

**隔离线：沙箱执行环境。**[沙箱分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Sandbox.md) 把「agent 的命令与文件读写放进隔离环境」这件事从机制层面讲清——`Sandbox` / `SandboxClient` SPI、acquire 优先级链、`SandboxLifecycleMiddleware` 的 per-call 借还、IsolationScope 的顺序复用语义、工作区投影与快照的协作顺序、文件系统桥如何把读写转发进容器、五种后端对照、以及 USER / AGENT / GLOBAL 多并发串行化的执行护栏。它与 [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md) 互补：Workspace 讲文件世界的关系（目录 / 身份 / 三种 filesystem 模式），Sandbox 讲隔离环境本身。

**能力线：可复用能力与委派。**[技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md) 覆盖 Skill 与子 Agent——Skill 是「能力包」（`SKILL.md` + 参考文档，解决上下文预算问题），子 Agent 是「能力的执行体」，两者共用工作区声明与沙箱投影机制，合册最能看清「委派」这条链路。Skill 分册深挖了**双轨加载架构**（core 的 `SkillBox`+`DynamicSkillMiddleware` 按 signature 缓存 temp 目录 vs harness 的 `SkillRuntime`+`SkillCatalog` 按 scope key 隔离，都把授权视图存进 `RuntimeContext`）与**自管理源码机制**（`SkillManageTool` 六 action、`SkillPromoter` 晋升五步、`SkillUsageRecord` 状态机 DRAFT→ACTIVE→STALE→ARCHIVED、`SkillSecurityScanner` 危险正则库、`SkillAuditLog` 审计）。

**可观测性线：追踪、事件与导出。** [可观测性分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md) 把「一次调用内部每一步如何被记录、追踪、导出」讲清——现代 `AgentEvent` 31 事件流（与 Message 分册的双视图同源）、挂在 middleware 链上的 `OtelTracingMiddleware`（产出符合 GenAI semantic conventions 的 OpenTelemetry span）、已废弃的 legacy `hook` 体系（`JsonlTraceExporter` 反射注入 `trace_id`/`span_id` 的 JSONL 本地 trace），以及 studio extension 更完整的遥测桥；还补上两套事件的翻译关系——执行期 `AgentEvent` 如何经 `SessionEventMapper` 变成落库的 `SessionEventTypes`（持久 / 仅预览 / 丢弃三类规则、64 KB 载荷截断），这是「流式看得到、库里的却少一截」这类困惑的根。它同时订正了「core 无 metrics registry、指标是 admin starter 领域」这一常见误读。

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
- [AgentScope Java Harness 架构](https://java.agentscope.io/v2/zh/docs/harness/architecture)
- [AgentScope Java 工作区](https://java.agentscope.io/v2/zh/docs/harness/workspace)
- [AgentScope Java 文件系统](https://java.agentscope.io/v2/zh/docs/harness/filesystem)
- [AgentScope Java 会话日志](https://java.agentscope.io/v2/zh/docs/harness/session-log)
- [AgentScope Java 技能](https://java.agentscope.io/v2/zh/docs/harness/skill)
- [AgentScope Java 子 Agent](https://java.agentscope.io/v2/zh/docs/harness/subagent)
- [AgentScope Java Channel](https://java.agentscope.io/v2/zh/docs/harness/channel)
- [AgentScope Java Release Notes](https://java.agentscope.io/v2/zh/docs/others/release-notes)
- [AgentScope Java 上生产指南](https://java.agentscope.io/v2/zh/docs/others/going-to-production)
- [agentscope-java GitHub](https://github.com/agentscope-ai/agentscope-java)

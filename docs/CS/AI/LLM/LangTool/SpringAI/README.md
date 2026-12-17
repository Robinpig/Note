# Spring AI Index

## Introduction

本目录按 nacos 子树的写法对 **Spring AI 2.1.0 GA**（tag `v2.1.0`，commit `53489c3`）做源码级深挖：枢纽页讲架构与主链，分册各自贴真实源码片段并标注版本纠偏。阅读顺序建议：**先看 [Spring AI 枢纽](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md) 的 Architecture 与 Request Pipeline，再读 [ChatClient](/docs/CS/AI/LLM/LangTool/SpringAI/ChatClient.md) 与 [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md) 理解执行骨架；随后按兴趣进入工具、会话、RAG 三条旁路。**

> 版本提示：1.x 时代的教程与旧笔记不能直接照搬，破坏性变化集中在 [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)。

```dot
digraph SpringAIIndex {
  rankdir=LR;
  node [shape=box, style=rounded];

  Core [label="执行骨架\nChatClient / Advisors"];
  Loop [label="工具循环\nToolCallingAdvisor"];
  Memory [label="会话与压缩\nSessionTurn / SessionMemory"];
  Rag [label="检索增强\nRetrievalAugmentationAdvisor"];
  Platform [label="平台接入\nAutoConfiguration / MCP / Observability"];

  Core -> Loop;
  Core -> Memory;
  Core -> Rag;
  Loop -> Memory;
  Core -> Platform;
}
```

## Execution Core

- [Spring AI](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)：枢纽页。分层 dot 图、`DefaultAroundAdvisorChain` 的 deque + `pop()` + `copy(after)` 机制、`buildAdvisorChain()` 的自动注册逻辑、2.1 模块地图。
- [ChatClient](/docs/CS/AI/LLM/LangTool/SpringAI/ChatClient.md)：四段 fluent API、消息顺序与模板渲染、options 合并、`call()` 与终端方法的分工、`mutate()` 派生。
- [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)：`Advisor` / `CallAdvisor` / `StreamAdvisor` / `BaseAdvisor` 接口层次、order 与栈式执行、context 传状态、内置 advisor 清单。

## Tool Loop and Session

- [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)：工具调用循环、`fullTurnHistory` 与转发 prompt 的区别、`ToolCallingManager` 的限额与确认、HITL 暂停/恢复、`returnDirect` 的与语义。
- [Session & Compaction](/docs/CS/AI/LLM/LangTool/SpringAI/Session.md)：事件日志式 `SessionService`、turn/memory 两个 advisor 的 order 分工、append-only 压缩与 CAS rebase。
- [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)：1.x → 2.x 纠偏对照表与迁移清单。

## Retrieval and Structured Output

- [RAG](/docs/CS/AI/LLM/LangTool/SpringAI/RAG.md)：模块化 RAG 七阶段、`QuestionAnswerAdvisor` 简化路径、`VectorStore` 抽象与过滤表达式、`upsert` 的 replace-by-id 语义。
- [Structured Output](/docs/CS/AI/LLM/LangTool/SpringAI/StructuredOutput.md)：提示词 schema 与 provider 原生 schema 两条路、`BeanOutputConverter` 的 Jackson 3 与文本清理、schema 校验 advisor、refusal 处理。

## Platform Integration

- [AutoConfiguration](/docs/CS/AI/LLM/LangTool/SpringAI/AutoConfiguration.md)：prototype `ChatClient.Builder`、`@AutoConfiguration(after = ...)`、customizer 链、属性前缀与 starter 改名。
- [MCP](/docs/CS/AI/LLM/LangTool/SpringAI/MCP.md)：client/server 双向接入、`ToolCallbackProvider` 缓存与变更事件、工具名前缀、现代与传统两套客户端 API。
- [Observability](/docs/CS/AI/LLM/LangTool/SpringAI/Observability.md)：三层 observation、流式父子 span、低/高基数 key、内容日志开关与已知限制。

## Links

- [LLM 应用开发框架](/docs/CS/AI/LangTools.md)
- [Spring AI 概览（1.x 基线）](/docs/CS/Framework/Spring/AI.md)
- [LangChain4j](/docs/CS/AI/LLM/LangTool/LangChain4j.md)
- [MCP 协议](/docs/CS/AI/LLM/Protocol/MCP.md)

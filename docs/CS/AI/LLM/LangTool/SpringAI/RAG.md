# RAG

## Introduction

Spring AI 的 RAG 分两层：**离线入库**走 ETL（Reader → Transformer → Writer），**在线增强**由 advisor 在一次 ChatClient 调用里完成。2.x 把后者又拆成模块化 RAG 的 7 个阶段，替换掉旧资料里「QuestionAnswerAdvisor 就是 RAG 全部」的说法。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）。实现位于 `spring-ai-rag` 与 `advisors/spring-ai-vector-store-advisor`。

三个要点：

- `RetrievalAugmentationAdvisor` 是模块化实现：`QueryTransformer → QueryExpander → DocumentRetriever → DocumentJoiner → DocumentPostProcessor → QueryAugmenter`，共 7 步（含建 Query）。
- `QuestionAnswerAdvisor` 仍在，但只是「向量检索 + 固定模板拼进 user message」的简化版，默认 order 为 0。
- `VectorStore` 的统一抽象包含可移植的 SQL-like **元数据过滤表达式**，由各厂商 converter 翻译成后端查询；2.1 新增 `upsert(EmbeddedDocument)`，语义是 replace-by-id，默认抛 `UnsupportedOperationException`。

## Modular RAG Pipeline

`RetrievalAugmentationAdvisor.before()` 就是整条流水线的顺序，检索用 `CompletableFuture` 并行执行并汇总：

```java
// 0. Create a query from the user text, parameters, and conversation history.
String text = chatClientRequest.prompt().getUserMessage().getText();
Query originalQuery = Query.builder()
    .text(Objects.requireNonNullElse(text, ""))
    .history(chatClientRequest.prompt().getInstructions())
    .context(context)
    .build();

// 1. Transform original user query based on a chain of query transformers.
Query transformedQuery = originalQuery;
for (var queryTransformer : this.queryTransformers) {
    transformedQuery = queryTransformer.apply(transformedQuery);
}

// 2. Expand query into one or multiple queries.
List<Query> expandedQueries = this.queryExpander != null ? this.queryExpander.expand(transformedQuery)
        : List.of(transformedQuery);

// 3. Get similar documents for each query.
Map<Query, List<List<Document>>> documentsForQuery = expandedQueries.stream()
    .map(query -> CompletableFuture.supplyAsync(() -> getDocumentsForQuery(query), this.taskExecutor))
    .toList()
    .stream()
    .map(CompletableFuture::join)
    .collect(Collectors.toMap(Map.Entry::getKey, entry -> List.of(entry.getValue())));

// 4. Combine documents retrieved based on multiple queries and from multiple data
// sources.
List<Document> documents = this.documentJoiner.join(documentsForQuery);

// 5. Post-process the documents.
for (var documentPostProcessor : this.documentPostProcessors) {
    documents = documentPostProcessor.process(originalQuery, documents);
}
context.put(DOCUMENT_CONTEXT, documents);

// 6. Augment user query with the document contextual data.
Query augmentedQuery = this.queryAugmenter.augment(originalQuery, documents);

// 7. Update ChatClientRequest with augmented prompt.
return chatClientRequest.mutate()
    .prompt(chatClientRequest.prompt().augmentUserMessage(augmentedQuery.text()))
    .context(context)
    .build();
```

默认实现：joiner 是 `ConcatenationDocumentJoiner`，augmenter 是 `ContextualQueryAugmenter.builder().build()`，默认线程池 core 4 / max 16、线程名前缀 `ai-advisor-` 且带 `ContextPropagatingTaskDecorator`。

`after()` 把检索到的文档从 advisor context 搬到 `ChatResponse.metadata(DOCUMENT_CONTEXT)`，因此调用方可以用 `chatClientResponse()` 拿到出处，而 `.content()` 拿不到。

## QuestionAnswerAdvisor: The Simple Path

旧 advisor 的逻辑是四步：构造 `SearchRequest` → `similaritySearch` → 拼文档文本 → 用模板改写 user message。过滤器既可以是 builder 上的默认，也可以每次调用用 context 参数覆盖：

```java
var searchRequestBuilder = SearchRequest.from(this.searchRequest)
    .query(Objects.requireNonNullElse(chatClientRequest.prompt().getUserMessage().getText(), ""));

var filterExpr = doGetFilterExpression(chatClientRequest.context());
if (filterExpr != null) {
    searchRequestBuilder.filterExpression(filterExpr);
}

var searchRequestToUse = searchRequestBuilder.build();

List<Document> documents = this.vectorStore.similaritySearch(searchRequestToUse);
```

```java
protected Filter.@Nullable Expression doGetFilterExpression(Map<String, @Nullable Object> context) {
    Object ctxFilterExpr = context.get(FILTER_EXPRESSION);
    if (ctxFilterExpr == null || !StringUtils.hasText(ctxFilterExpr.toString())) {
        return this.searchRequest.getFilterExpression();
    }
    return new FilterExpressionTextParser().parse(ctxFilterExpr.toString());
}
```

默认模板明确要求「答案不在上下文里就说不知道」，这是抑制幻觉的第一道提示词防线：

```java
private static final PromptTemplate DEFAULT_PROMPT_TEMPLATE = new PromptTemplate("""
        {query}

        Context information is below, surrounded by ---------------------

        ---------------------
        {question_answer_context}
        ---------------------

        Given the context and provided history information and not prior knowledge,
        reply to the user comment. If the answer is not in the context, inform
        the user that you can't answer the question.
        """);
```

## VectorStore Abstraction

`VectorStore extends DocumentWriter, VectorStoreRetriever`，写入与检索分别落在两个父接口上。2.1 新增的 `upsert` 用 `EmbeddedDocument` 直接写入调用方算好的向量：

```java
/**
 * Upserts a list of EmbeddedDocuments into the vector store using
 * caller-supplied embeddings, bypassing the store's own embedding model.
 * <p>
 * Write semantics are replace-by-id: if an entry's document id already exists, the
 * existing row is replaced; otherwise a new row is inserted. As a result, an
 * ingestion job that uses stable ids is safe to re-run — the same input yields the
 * same rows with no duplicates.
 * ...
 * @since 2.1.0
 */
default void upsert(List<EmbeddedDocument> entries) {
    throw new UnsupportedOperationException(getName() + " does not support upsert");
}
```

检索参数 `SearchRequest` 的默认值：`topK = 4`，`similarityThreshold = 0.0`（接受全部分数），query 默认空串。

```java
public static final double SIMILARITY_THRESHOLD_ACCEPT_ALL = 0.0;

public static final int DEFAULT_TOP_K = 4;
```

## Ingestion (ETL)

离线入库是 Reader → Transformer → Writer 三段：`DocumentReader`（PDF / Tika / HTML 等，位于 `document-readers/`）产出 `Document`，`DocumentTransformer`（如 `TokenTextSplitter`）切块，`DocumentWriter` 接口由 `VectorStore` 实现——`accept(List<Document>)` 默认委托给 `add()`：

```java
@Override
default void accept(List<Document> documents) {
    add(documents);
}
```

> [!NOTE]
> 检索增强本身不负责切块质量与召回评估；这一步的工程实践见 [RAG 总览](/docs/CS/AI/RAG.md) 与 [Embedding](/docs/CS/AI/NLP/Representation.md)。

## Order Interaction

`RetrievalAugmentationAdvisor` 与 `QuestionAnswerAdvisor` 都实现 `BaseAdvisor`，默认 order 分别是 `0` 和 `0`。`SessionMemoryAdvisor` 在 `+1000`，`ToolCallingAdvisor` 在 `+300`——按 order 升序，RAG advisor 位于两者**之前**（更外层），因此一次用户请求只检索一次，工具循环内的每一轮不会重复查向量库。

## Links

- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)
- [ChatClient](/docs/CS/AI/LLM/LangTool/SpringAI/ChatClient.md)
- [RAG Overview](/docs/CS/AI/RAG.md)
- [MCP](/docs/CS/AI/LLM/LangTool/SpringAI/MCP.md)

## References

- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-rag/src/main/java/org/springframework/ai/rag/advisor/RetrievalAugmentationAdvisor.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/advisors/spring-ai-vector-store-advisor/src/main/java/org/springframework/ai/chat/client/advisor/vectorstore/QuestionAnswerAdvisor.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-vector-store/src/main/java/org/springframework/ai/vectorstore/VectorStore.java>
- <https://docs.spring.io/spring-ai/reference/api/rag.html>

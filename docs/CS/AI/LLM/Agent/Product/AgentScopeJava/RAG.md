## Introduction

RAG 在这套仓库里是一个**被标注死亡、但仍然带着完整实现发货**的子系统：核心包里 `Knowledge` 接口写着 `@Deprecated(forRemoval = true, since = "2.0.0")`，注释是「The rag package is removed; integrate retrieval at the application layer」；同时 `agentscope-extensions-rag` 下躺着 133 个类、五套向量库、四种文件读取器、三家 embedding 供应商、四个第三方 RAG 平台对接，文档站还为它开了 7 页。

这个矛盾不是笔误，而是一个明确的产品选择：**契约留在 core，实现移到 extensions，官方建议你在应用层自己接检索**。读这套代码的正确方式因此不是「怎么用 RAG」，而是「如果我要用，它实际做了什么、哪些地方会悄悄骗我」。

本篇只讲 `v2.0.5` 源码里真实存在的两条链路——**入库**（文档 → 切块 → 向量 → 库）与**检索**（查询 → 向量 → 库 → 注入或工具），以及四个外部 RAG 平台适配器的边界。它不重复 [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md) 的 `knowledge/` 目录约定——那是「把文件放进上下文」，这是「把向量放进库」，两件事。

> [!NOTE]
> 版本基线：`v2.0.5`。`agentscope-core` 的 `io.agentscope.core.rag` 共 **7 个类**（`Knowledge` / `RAGMode` / `GenericRAGHook` / `KnowledgeRetrievalTools` / `model/{Document, DocumentMetadata, RetrieveConfig}`），全部带 `@Deprecated(forRemoval = true, since = "2.0.0")`。`agentscope-extensions-rag` 共 **133 个类**（含测试）：`rag-simple` 31 个主源（embedding 6 / reader 11 / store 7 / knowledge 1 / exception 2 及 dto）、`bailian` 7、`dify` 12、`haystack` 11、`ragflow` 9。**没有 RAG 的 Spring Boot starter**——全部手工装配。

![RAG 入库与检索两条链](img/rag-retrieval-path.svg)

图读法：上半是入库，五个 reader 把各种文件统一成 `Document` 列表，切块后逐条过 embedding，再整批写进向量库；下半是检索，同一个 `Knowledge` 对象被两种方式接进 agent——左边 `GenericRAGHook` 在每次 call 之前自动查一次并**追加一条 user 消息**，右边 `KnowledgeRetrievalTools` 只注册一个工具，由模型自己决定查不查。右列是三个最容易踩的默认值：阈值在 Knowledge 层过滤而不是库层、文档 id 是内容哈希、`SEMANTIC` 切块实际退化成按段落。

## Where RAG Lives

| 层 | 位置 | 内容 |
| :--- | :--- | :--- |
| 契约 | `agentscope-core` 的 `io.agentscope.core.rag` | `Knowledge`、`RAGMode`、`GenericRAGHook`、`KnowledgeRetrievalTools`、`Document`、`DocumentMetadata`、`RetrieveConfig` |
| 自建实现 | `agentscope-extensions-rag-simple` | 5 个 `VDBStoreBase`、4 个 `Reader`、`TextChunker`、3 家 `EmbeddingModel`、`SimpleKnowledge` |
| 平台对接 | `rag-{bailian,dify,haystack,ragflow}` | 各一个 `*Knowledge` + HTTP 客户端 + 配置 + 异常层 |
| 装配面 | `ReActAgent.Builder` | `knowledge(...)` / `ragMode(...)` / `retrieveConfig(...)`，全部带 `@Deprecated` |

一个容易误解的包名细节：这些实现的 Java 包是 `io.agentscope.core.rag.*` 与 `io.agentscope.core.embedding.*`，**看起来像 core 的代码，其实编译在 extensions 的 jar 里**。读源码时按包名找文件会跑到 core 目录扑空。

## The Deprecated Contract

```java
/**
 * Interface for knowledge bases.
 *
 * @deprecated since 2.0.0. The rag package is removed; integrate retrieval at the application
 *     layer.
 */
@Deprecated(forRemoval = true, since = "2.0.0")
public interface Knowledge {

    Mono<Void> addDocuments(List<Document> documents);

    Mono<List<Document>> retrieve(String query, RetrieveConfig config);
}
```

两个方法，一个写入一个检索，**没有删除、没有更新、没有分页**。`addDocuments` 的 javadoc 说文档会被 embed 后存进向量库，`retrieve` 说查询会被 embed 后按阈值和条数过滤——这正好是 `SimpleKnowledge` 的全部职责，容器的边界也在这里：**`Knowledge` 不知道文件从哪来，也不知道结果怎么进 prompt**。

`Document` 的身份是内容派生的，不是自增的：

```java
private static String generateDocumentId(DocumentMetadata metadata) {
    Map<String, Object> keyMap = new LinkedHashMap<>();
    keyMap.put("doc_id", metadata.getDocId());
    keyMap.put("chunk_id", metadata.getChunkId());
    keyMap.put("content", metadata.getContent());

    String jsonKey = JsonUtils.getJsonCodec().toJson(keyMap);
    return UUID.nameUUIDFromBytes(jsonKey.getBytes(StandardCharsets.UTF_8)).toString();
}
```

`UUID.nameUUIDFromBytes` 就是 UUID v3（MD5）。三个后果值得记住：**同样的 docId + chunkId + 内容一定落在同一个 id 上**，重复入库是覆盖而不是堆积；**改一个字就是新文档**，旧块不会被自动删除（`VDBStoreBase.delete` 得你自己调）；**block 的序列化结果参与哈希**，所以换个 `TextBlock` 的构造方式可能算出不同 id。

`RetrieveConfig` 的默认值藏在 builder 字段上：

```java
private int limit = 5;
private double scoreThreshold = 0.5;
private String vectorName;
private List<Msg> conversationHistory;
```

`limit = 5`、`scoreThreshold = 0.5` 是全部默认；`vectorName` 用于多向量列（Qdrant / Milvus 的命名向量）；`conversationHistory` 只有部分平台实现会读（百炼的 query rewrite / Dify 的上下文检索），`SimpleKnowledge` 完全忽略它。

`DocumentMetadata` 五个字段：`content`（`ContentBlock`，所以文本和图片都能装）、`docId`、`chunkId`、`payload`（任意键值，用于元数据过滤与溯源）。**注意 `content` 是 block 不是字符串**——这是后面多模态 embedding 能接上的前提。

## Two Injection Paths

`RAGMode` 三值决定「知识怎么进 agent」：

```java
public enum RAGMode {
    GENERIC,   // 每次调用前自动检索并注入
    AGENTIC,   // 只注册工具，由模型决定何时检索
    NONE       // 关闭
}
```

装配发生在 `ReActAgent.Builder.build()` 里，代码短到可以直接背：

```java
private void configureRAG(Toolkit agentToolkit) {
    Knowledge aggregatedKnowledge =
            knowledgeBases.size() == 1
                    ? knowledgeBases.iterator().next()
                    : buildAggregatedKnowledge();

    switch (ragMode) {
        case GENERIC -> hooks.add(new GenericRAGHook(aggregatedKnowledge, retrieveConfig));
        case AGENTIC ->
                agentToolkit.registerTool(
                        new KnowledgeRetrievalTools(aggregatedKnowledge, retrieveConfig));
        case NONE -> {
            // intentionally no-op
        }
    }
}
```

**GENERIC 走 hook，AGENTIC 走工具，两个开关共用同一份 `Knowledge` 与同一份 `RetrieveConfig`。** 多个 knowledge 会被聚合成一个匿名实现：按 `Document.getId()` 去重（同 id 取分数高的），按分数倒序，最后 `limit` 截断——所以多库合并的排序语义是「全局 top-k」而不是「每库各 k 条」。

### GENERIC：每次 call 追加一条用户消息

```java
public <T extends HookEvent> Mono<T> onEvent(T event) {
    if (event instanceof PreCallEvent preCallEvent) {
        Mono<T> result = (Mono<T>) handlePreCall(preCallEvent);
        return result;
    }
    return Mono.just(event);
}
```

三个细节和文档说法不一致，排障时要用：

- **只处理 `PreCallEvent`**，而类注释写的是「intercepts `PreReasoningEvent`」。实际是**一次 call 查一次**，不是每个 ReAct 轮次查一次——多轮工具调用过程中不会重新检索。
- **查询取自最后一条 user 消息**（注释专门说明「不是最后一条消息，因为 ReAct 循环里最后一条可能是 TOOL」）。
- **注入方式是在输入消息末尾追加一条 `role=USER` 的消息**，不是改 system prompt：

```java
content.add(TextBlock.builder()
        .text("<retrieved_knowledge>Use the following content from the knowledge"
                + " base(s) if it is helpful:\n\n")
        .build());
for (Document doc : retrievedDocs) {
    content.add(TextBlock.builder()
            .text("- Score: " + String.format("%.3f", doc.getScore() != null ? doc.getScore() : 0.0)
                    + ", Content: ")
            .build());
    content.add(doc.getMetadata().getContent());
}
```

`doc.getMetadata().getContent()` 是 `ContentBlock` 原样塞进去的，所以多模态文档的图片不会被降级成文字。`priority()` 返回 **50**（注释：尽早执行），检索失败只 `log.warn` 然后放行——**RAG 挂了不会让整次调用失败**，这是设计选择，但在「为什么模型答得跟没知识库一样」的现场里，要先翻这条 warn。

### AGENTIC：一个工具，名字固定

```java
@Tool(
        name = "retrieve_knowledge",
        description = ...)
public String retrieveKnowledge(
        @ToolParam(name = "query", ...) String query,
        @ToolParam(name = "limit", description = "Maximum number of documents to retrieve (default: 5)")
        ...)
```

工具名 `retrieve_knowledge`、参数 `query` 与 `limit`。工具返回的是拼好的字符串（含分数与内容），因此**走 AGENTIC 时检索结果会进对话历史**，模型下一轮还能看到；GENERIC 的注入消息则在当轮结束就散了。这也是两者最实质的差别：**要不要把检索结果留成可引用的历史**。

## Ingestion Pipeline

### Readers

`Reader` 只有一个方法加一个自描述：

```java
public interface Reader {
    Mono<List<Document>> read(ReaderInput input);
    List<String> getSupportedFormats();
}
```

| Reader | 支持格式 | 特点 |
| :--- | :--- | :--- |
| `TextReader` | `txt` / `md` / `rst` | 纯文本直切 |
| `PDFReader` | `pdf` | `extractImages` 可抽出图片块（PDFBox） |
| `WordReader` | `doc` / `docx` | `includeImage` / `separateTable` / `tableFormat`（POI） |
| `ImageReader` | `jpg` / `jpeg` / `png` / `gif` / `bmp` / `tiff` / `webp` | `enableOCR`，产出单条图片文档 |
| `TikaReader` | 交给 Tika 判定 | 兜底格式，`perReadHandler(...)` 可换 handler |
| `ExternalApiReader` | 自定义 | 把文件 POST 给外部解析服务，`maxRetries` + `retryDelay` |

除 `ImageReader` 外，`AbstractChunkingReader` 统一提供「解析 → 切块 → 组装 `DocumentMetadata`」。切块参数就是三件套：`chunkSize`、`SplitStrategy`、`overlapSize`。

### Chunking

```java
public static List<String> chunkText(
        String text, int chunkSize, SplitStrategy strategy, int overlapSize) {
    if (chunkSize <= 0) { ... }
    if (overlapSize < 0) { throw new IllegalArgumentException("Overlap size cannot be negative"); }
    if (overlapSize >= chunkSize) {
        throw new IllegalArgumentException("Overlap size must be less than chunk size");
    }
    ...
}
```

四种策略的实际状态：

| 策略 | 实现 |
| :--- | :--- |
| `CHARACTER` | 按字符数切，可能切断词 |
| `PARAGRAPH` | 按空行切（段落边界），超长段再按字符切 |
| `TOKEN` | 按近似 token 数切 |
| `SEMANTIC` | **退化为按段落切** |

最后一条源码里写得很坦白：

```java
private static List<String> chunkBySemantic(String text, int chunkSize, int overlapSize) {
    // For now, fall back to paragraph-based chunking
    // A full implementation would use sentence segmentation
    return chunkByParagraph(text, chunkSize, overlapSize);
}
```

另外注意 `overlapSize >= chunkSize` **直接抛异常**，不是自动降级——批量建索引时最容易在这里炸。

### Embedding

`EmbeddingModel` 的输入是 `ContentBlock` 而不是 `String`，这就是多模态的接口位：

```java
public interface EmbeddingModel {
    Mono<double[]> embed(ContentBlock block);
    String getModelName();
    int getDimensions();
}
```

| 实现 | 默认模型（注释示例） | 说明 |
| :--- | :--- | :--- |
| `DashScopeTextEmbedding` | `text-embedding-v3` | 文本；`dimensions` 可配 |
| `DashScopeMultiModalEmbedding` | `multimodal-embedding-v1` | 文本 + 图片，图片走 `ImageBlock` → URL |
| `OpenAITextEmbedding` | `text-embedding-3-small` | builder 默认 `dimensions = 1536` |
| `OllamaTextEmbedding` | `nomic-embed-text` / `all-minilm` | 默认 `http://localhost:11434` |

三家共用 `ExecutionConfig` + `HttpTransport`（和模型层同一套超时/重试基建），`EmbeddingUtils` 只是包一层：不配 `timeout` 就一直等、`maxAttempts > 1` 才重试，退避默认 1s → 10s。**注意维度必须与向量库一致**——`InMemoryStore.builder().dimensions(1024)` 和 embedding 的 `dimensions(1024)` 是两处独立配置，对不上时不会在装配期报错。

### Knowledge 的写路径

```java
return Flux.fromIterable(documents)
        .flatMap(doc -> {
            ContentBlock contentBlock = extractContentBlock(doc.getMetadata());
            if (contentBlock == null) {
                log.warn("Cannot extract ContentBlock from document: {}", doc.getId());
                return Mono.empty();
            }
            return embeddingModel.embed(contentBlock)
                    .doOnNext(embedding -> doc.setEmbedding(embedding))
                    .thenReturn(doc);
        })
        .collectList()
        .flatMap(docsWithEmbeddings -> embeddingStore.add(docsWithEmbeddings));
```

**逐条 embed、整批写入**，并发度由 `flatMap` 默认（`Queues.SMALL_BUFFER_SIZE = 256`）决定——大文档批量入库时这里会同时打出几百个 embedding 请求；要限流就得在调用侧分批，`SimpleKnowledge` 本身没有 `batchSize` 参数。取不到 `ContentBlock` 的文档**只是 warn 后跳过**，不会中断整批。

## Retrieval Path

```java
TextBlock queryBlock = TextBlock.builder().text(query).build();
return embeddingModel.embed(queryBlock)
        .flatMap(queryEmbedding -> embeddingStore.search(
                SearchDocumentDto.builder()
                        .vectorName(config.getVectorName())
                        .queryEmbedding(queryEmbedding)
                        .limit(config.getLimit())
                        .scoreThreshold(null)
                        .build()))
        .flatMap(results -> Flux.fromIterable(results)
                .filter(doc -> doc != null && doc.getScore() != null
                        && doc.getScore() >= config.getScoreThreshold())
                .sort(Comparator.comparing(Document::getScore, Comparator.reverseOrder()))
                .collectList());
```

**`scoreThreshold(null)` 是全文最容易被忽略的一行**：阈值不交给向量库，统一在 `Knowledge` 层用 `>=` 过滤再排序。这么写的好处是各库语义统一；代价是**库里先按 `limit` 截断、再过滤**——如果你要「阈值优先、最多 5 条」，实际语义是「取前 5 条相似度里高于阈值的」，不是「所有高于阈值的里取前 5」。想改就得自己实现 `Knowledge`。

各库的分数语义也不同，跨库迁移会静默改变阈值含义：

| Store | 距离/相似度 | 分数口径 |
| :--- | :--- | :--- |
| `InMemoryStore` | 余弦相似度 | `[-1, 1]`，越大越像，`scoreThreshold` 直接比 |
| `QdrantStore` | `Distance.Cosine` | 余弦，越大越像 |
| `ElasticsearchStore` | `DenseVectorSimilarity.Cosine` | 余弦，取 `hit.score()` |
| `PgVectorStore` | `DistanceType.{L2, COSINE}` 可选 | 取决于列定义（`<->` / `<=>`） |
| `MilvusStore` | `L2` 或 `COSINE`（建集合时定） | **L2 会被 `1.0 / (1.0 + distance)` 映射成「越大越像」** |

Milvus 那行是个坑：

```java
private double normalizeScore(double rawScore) {
    if (metricType == IndexParam.MetricType.L2) {
        return 1.0 / (1.0 + rawScore);
    }
    return rawScore;
}
```

它把距离**单调映射**成一个伪相似度，保证「越大越好」的统一约定；但这个值不再是余弦意义上的 0.5。用 L2 索引又沿用默认 `scoreThreshold=0.5`，等于「距离 ≤ 1.0」，几乎不过滤——阈值必须按库重算。

`delete` 是可选能力：`VDBStoreBase` 的默认实现抛 `UnsupportedOperationException`，五个内置实现都覆写了；自己接库时别假设一定有。

## Remote Knowledge Adapters

四个平台适配器形态一致——**一个 `XxxKnowledge implements Knowledge` + 一个 HTTP 客户端 + 配置 + 文档转换器 + 异常层**，而且都只做检索：

| 模块 | 类 | 检索特性 |
| :--- | :--- | :--- |
| `rag-bailian` | 7 | 百炼知识库：`RerankConfig`、`RewriteConfig`、`QueryHistoryEntry` |
| `rag-dify` | 12 | Dify 数据集：`RetrievalMode`（keyword / semantic / hybrid / fulltext）、`MetadataFilter`、rerank、`DifyQueryDeserializer` |
| `rag-haystack` | 11 | 自托管 HayStack：`FilterPolicy`、稀疏向量 `SparseEmbedding`、`ByteStream` |
| `ragflow` | 9 | RAGFlow：chunk 级结果、`ResponseDataDeserializer`、rerank 按名字而非 id |

「只检索」不是偷懒，是文档和代码都写明的边界：

```java
 * <p><b>Functional Scope:</b> This plugin focuses on retrieval capabilities only,
 * similar to Bailian RAG plugin. Document management (upload/delete/update) should
 * be performed via Dify console.
```

因此四个适配器的 `addDocuments` 要么不支持、要么只做形式上的转换。**换平台时能在 `Knowledge` 这一层无缝替换的，只有「查」这一半。**

## Doc-Site Calibration

| 文档说法 | 源码事实 |
| :--- | :--- |
| `.ragMode(RAGMode.AGENTIC) // 或 STATIC、NONE` | 枚举只有 `GENERIC` / `AGENTIC` / `NONE`，**没有 `STATIC`**（概览页的笔误） |
| 「Generic 模式在**每个推理步骤前**自动检索」 | 实现只处理 `PreCallEvent`，**一次 call 查一次**；类注释里的 `PreReasoningEvent` 也是旧描述 |
| 「Simple 提供 5 个开箱即用的向量库适配器」 | 与源码一致：InMemory / Qdrant / Milvus / PgVector / Elasticsearch |
| 「除 Simple 外都只负责检索」 | 与源码一致，且四个适配器的 javadoc 都显式声明 |
| 文档未提 RAG 已废弃 | core 的 7 个类全部 `@Deprecated(forRemoval = true, since = "2.0.0")`，`ReActAgent` 的四个 builder 方法同样标注 |
| 文档未提「无 starter」 | `agentscope-spring-boot-starters` 下 12 个 starter，**没有一个与 RAG 相关** |

「已废弃」和「文档照常维护」并存，读的时候按这个顺序判断：**要新做检索，官方口径是应用层自己接；要继续用现成的，这些实现仍然能跑，但不要指望 2.x 后续版本还保留包名。**

## When To Use It

三个条件任选其一，才值得引入这层：

1. **语料是文件而不是对话**——PDF、Word、扫描件；此时 `Reader` + `TextChunker` 省下的工作量最大。
2. **需要多模态检索**——`DashScopeMultiModalEmbedding` + `ImageReader` 能让「以图搜图/以文搜图」进同一条链路。
3. **已经在某个 RAG 平台上维护的知识库**——Bailian / Dify / HayStack / RAGFlow 适配器让你不必迁数据。

如果只是「让 agent 能查几个文件」，`knowledge/` 目录（workspace 约定）+ 一个自定义工具往往更省事：不用管 embedding 维度、不用管阈值语义、不用跟废弃包赛跑。这也是 core 把 RAG 标成 deprecated 的真实理由。

## Links

- [`Agent.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)：`ReActAgent.Builder` 与 `knowledge(...)` / `ragMode(...)` 的装配位置
- [`Tool.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)：`retrieve_knowledge` 这类 `@Tool` 方法如何被注册与调用
- [`Message.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Message.md)：`ContentBlock` / `Msg` 双视图，理解「注入一条 user 消息」的前提
- [`Model.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Model.md)：embedding 复用的 `ExecutionConfig` 与 `HttpTransport` 超时/重试语义
- [`Workspace.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md)：`knowledge/` 目录——绕开向量库的另一条路
- [`Channel.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Channel.md)：同属 extensions 的另一组适配器，形态可对照
- [`AgentScopeJava.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)：子系统总览

## References

- AgentScope Java v2.0.5 源码：`agentscope-core/src/main/java/io/agentscope/core/rag/`（`Knowledge`、`RAGMode`、`GenericRAGHook`、`KnowledgeRetrievalTools`、`model/`）
- AgentScope Java v2.0.5 源码：`agentscope-extensions/agentscope-extensions-rag/agentscope-extensions-rag-simple/`（`reader/`、`store/`、`knowledge/SimpleKnowledge`、`embedding/`）
- AgentScope Java v2.0.5 源码：`agentscope-extensions/agentscope-extensions-rag/agentscope-extensions-rag-{bailian,dify,haystack,ragflow}/`
- AgentScope RAG 概览：<https://java.agentscope.io/v2/zh/integration/rag/overview>
- AgentScope RAG Simple：<https://java.agentscope.io/v2/zh/integration/rag/simple>

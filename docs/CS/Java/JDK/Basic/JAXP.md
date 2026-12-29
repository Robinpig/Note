## Introduction

**JAXP（Java API for XML Processing，`java.xml` 模块）** 是 JDK 内置的 XML 处理 API 集合：它不自己实现语法，而是定义**工厂 + 标准接口**，底层由 JDK 自带的 Xerces（解析/校验）与 Xalan（XSLT/XPath）实现。它覆盖四种使用方式——**SAX（推事件）、DOM（树）、StAX（拉事件）、XSLT（转换）**——再加 **XPath** 与 **Schema 校验**，统一从 `javax.xml.*` 进入，不需要任何第三方依赖。

JAXP 最大的工程风险不在 API 难用，而在**外部实体与解析器默认配置**：一个未加固的 `DocumentBuilderFactory` 解析不可信 XML 就可能被 XXE 读文件/打内网（SSRF），或被实体展开打爆内存（billion laughs）。现代 JDK 已提供默认实体上限，但 `FEATURE_SECURE_PROCESSING` 默认仍是关闭的，外部访问策略默认仍是 `all`；解析不可信输入时必须**逐个工厂显式加固**，而不是假定默认安全。

<div style="text-align: center;">

![JAXP API 地图：SAX / DOM / StAX / XSLT / XPath / Schema 六个入口共用工厂发现与安全配置](./img/jaxp-api-map-sketch.svg)

</div>

<p style="text-align: center;">图 1. JAXP API 地图：SAX / DOM / StAX / XSLT / XPath / Schema 六个入口共用工厂发现与安全配置：上方是四类处理模型，下方是工厂 API、线程模型与安全属性。</p>

## API Family

| 包 / 入口 | 模型 | 核心类型 | 适合场景 |
| :-- | :-- | :-- | :-- |
| `javax.xml.parsers`（SAX） | 推事件（push） | `SAXParserFactory` → `SAXParser` → `DefaultHandler` | 大文件流式解析、只关心部分元素、低内存 |
| `javax.xml.parsers`（DOM） | 内存树 | `DocumentBuilderFactory` → `DocumentBuilder` → `Document` / `Element` | 需要随机访问、修改、XPath 查询的小中型文档 |
| `javax.xml.stream`（StAX） | 拉事件（pull） | `XMLInputFactory` → `XMLStreamReader` / `XMLEventReader` | 流式处理且希望由调用方控制读取节奏 |
| `javax.xml.transform` | 树/流转换 | `TransformerFactory` → `Transformer` / `Templates`；`Source` / `Result` | XSLT 转换、XML ↔ 文本/SAX/DOM 输出 |
| `javax.xml.xpath` | 查询 | `XPathFactory` → `XPath` / `XPathExpression`；`XPathConstants` | 从 DOM/节点里按表达式取节点、字符串、数字 |
| `javax.xml.validation` | 校验 | `SchemaFactory` → `Schema` → `Validator` / `ValidatorHandler` | XSD 校验（整棵 DOM 或 SAX 流式） |
| `javax.xml.catalog` | 解析重定向 | `CatalogManager`、`CatalogFeatures`、`CatalogResolver` | 离线/本地 DTD、XSD、实体解析，避免访问外网 |

`Source`/`Result` 是 XSLT 的通用输入输出抽象：`StreamSource`（流/Reader）、`DOMSource`（DOM 节点）、`SAXSource`（XMLReader + InputSource）、`StAXSource`（StAX 事件流）之间可以互转；`StreamResult`、`DOMResult`、`SAXResult` 对应输出。JDK 也提供 `javax.xml.datatype`（`Duration` / `XMLGregorianCalendar`）、`javax.xml.namespace`（`QName`）与 `javax.xml.crypto`（XML 签名/加密，另一模块）。

## Factory Discovery and Thread Safety

所有 JAXP 入口都通过 `newInstance()` / `newFactory()` 走同一套发现链：

1. 系统属性，例如 `javax.xml.parsers.DocumentBuilderFactory`、`javax.xml.transform.TransformerFactory`；
2. 类路径/META-INF 的 `ServiceLoader`（`META-INF/services/javax.xml.parsers.DocumentBuilderFactory`）；
3. JDK 默认实现（Xerces / Xalan 在 `java.xml` 模块内）。

**线程安全边界**：

- `DocumentBuilderFactory`、`SAXParserFactory`、`XMLInputFactory`、`TransformerFactory`、`XPathFactory`、`SchemaFactory` 以及它们创建的 `DocumentBuilder` / `SAXParser` / `XMLStreamReader` / `Transformer` / `Validator` / `XPath` **都不是线程安全的**；工厂配置也会被共享，不要在多线程里改同一个工厂。
- `Templates`（编译后的 XSLT）是线程安全的，可共享，`templates.newTransformer()` 为每个线程创建独立的 `Transformer`。
- `Schema` 本身可共享（`SchemaFactory.newSchema` 的结果线程安全），但 `Schema.newValidator()` 创建的 `Validator` 每个线程一个，不要跨线程复用。
- 常见做法：工厂/解析器放局部变量，或 `ThreadLocal<DocumentBuilderFactory>`；不要用 `static final` 的单例 parser。

## Parsing Models

### DOM: Tree Model

```java
DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
dbf.setNamespaceAware(true);
DocumentBuilder builder = dbf.newDocumentBuilder();
Document doc = builder.parse(new File("order.xml"));          // 或 InputStream / InputSource

NodeList nodes = doc.getElementsByTagNameNS("urn:orders", "item");
```

DOM 会把整份文档建成 `Node` 树，内存约为 XML 大小的数倍到十几倍；能随机访问 `getParentNode` / `getElementsByTagNameNS`、修改后序列化，适合小文档与需要多次遍历的场景。大文件（几十 MB 以上）应改用 SAX/StAX，或流式拉出业务对象后释放 DOM。

### SAX: Push Events

```java
SAXParserFactory spf = SAXParserFactory.newInstance();
spf.setNamespaceAware(true);
SAXParser parser = spf.newSAXParser();

DefaultHandler handler = new DefaultHandler() {
    @Override public void startElement(String uri, String localName, String qName, Attributes attrs) {
        // 进入元素
    }
    @Override public void characters(char[] ch, int start, int length) {
        // 注意：文本可能被分成多次回调，需累积到 StringBuilder
    }
    @Override public void endElement(String uri, String localName, String qName) {
        // 离开元素
    }
};
parser.parse(new File("order.xml"), handler);
```

SAX 是单向事件流，内存与文档大小无关，但调用方只能被动响应；`characters` 不保证一次给完整文本，必须自己按元素缓冲。`DefaultHandler` 同时是 `ErrorHandler` 与 `EntityResolver`，不重写时错误只打日志/忽略，生产应覆盖 `error` / `fatalError` 并用 `SAXException` 中止。

### StAX: Pull Events

```java
XMLInputFactory f = XMLInputFactory.newInstance();
// 必须加固，见 XXE 章节
try (InputStream in = Files.newInputStream(Path.of("order.xml"))) {
    XMLStreamReader r = f.createXMLStreamReader(in);
    while (r.hasNext()) {
        int event = r.next();
        if (event == XMLStreamConstants.START_ELEMENT && "item".equals(r.getLocalName())) {
            String id = r.getAttributeValue(null, "id");
            // 读取当前元素文本可用 getElementText()，但要确认子元素结构
        }
    }
}
```

StAX 由调用方 `next()` 决定何时推进，适合把 XML 映射到领域对象、在解析中途校验/过滤；`XMLEventReader` 是 StAX 的事件对象版本，可做 peek/过滤（`StreamFilter`）。StAX 也有 `XMLOutputFactory` / `XMLStreamWriter` 做流式输出，避免拼字符串造成转义错误。

## XXE and XML Security

### Attack Surface

- **XXE（XML External Entity）**：`<!ENTITY xxe SYSTEM "file:///etc/passwd">` 让解析器读本地文件；`http://` 或 `ftp://` 外部实体可做 SSRF、延迟探测；参数实体可把数据拼进错误信息/响应。
- **Billion Laughs / XML Bomb**：递归实体展开指数级放大；JDK 的实体限制默认能挡住大部分，但不应因此关闭全部加固。
- **XInclude / XSLT 外部文档**：`document()` 函数、`xsl:include` / `xsl:import`、外部 DTD 都可能读文件或发起网络请求。
- **XPath 注入**：把不可信输入拼进 XPath 表达式（如 `//user[@name='" + name + "']`）可越权查询；用变量绑定而不是字符串拼接。

### Hardening DocumentBuilderFactory

```java
DocumentBuilderFactory f = DocumentBuilderFactory.newInstance();
f.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true);
f.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
f.setFeature("http://xml.org/sax/features/external-general-entities", false);
f.setFeature("http://xml.org/sax/features/external-parameter-entities", false);
f.setFeature("http://apache.org/xml/features/nonvalidating/load-external-dtd", false);
f.setXIncludeAware(false);
f.setExpandEntityReferences(false);
f.setAttribute(XMLConstants.ACCESS_EXTERNAL_DTD, "");
f.setAttribute(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "");
```

其中 `disallow-doctype-decl=true` 直接拒绝任何 `DOCTYPE`，是处理不可信 XML 最彻底的一刀；若业务确实需要 DTD（例如固定内部 DTD），就别开 `disallow-doctype-decl`，但要关外部实体 + 设 `ACCESS_EXTERNAL_DTD` 白名单协议（只允许 `file` 或空）并用 `EntityResolver` 指向本地 catalog。

### Other Entry Points

| 入口 | 加固要点 |
| :-- | :-- |
| `SAXParserFactory` / `SAXParser` | 对 factory 设相同的 `disallow-doctype-decl`、`external-general-entities=false`、`external-parameter-entities=false`、`load-external-dtd=false`；对 `SAXParser.setProperty(XMLConstants.ACCESS_EXTERNAL_DTD, "")` 限制外部 DTD |
| `XMLInputFactory`（StAX） | `setProperty(XMLInputFactory.SUPPORT_DTD, false)`；`setProperty(XMLInputFactory.IS_SUPPORTING_EXTERNAL_ENTITIES, false)`；必要时 `XMLInputFactory.IS_REPLACING_ENTITY_REFERENCES=false` |
| `TransformerFactory` | `setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true)`；`setAttribute(XMLConstants.ACCESS_EXTERNAL_DTD, "")`；`setAttribute(XMLConstants.ACCESS_EXTERNAL_STYLESHEET, "")` |
| `SchemaFactory` | `setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true)`；`setProperty(XMLConstants.ACCESS_EXTERNAL_DTD, "")`；`setProperty(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "")` |
| `Validator` | 从 `Schema` 创建后设 `ACCESS_EXTERNAL_DTD` / `ACCESS_EXTERNAL_SCHEMA`（如果校验输入允许外部引用） |
| `XPathFactory` | `setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true)`；不要拼接表达式，用 `XPath.setXPathVariableResolver` 绑定变量 |
| `DocumentBuilderFactory` / XSLT | 禁用 `XIncludeAware`、扩展函数（JDK 25 默认 `jdk.xml.enableExtensionFunctions=false`） |

JDK 的默认限制（来自 `conf/jaxp.properties` 与 `XMLSecurityManager`，即使不设 FSP 也会生效，设为 `0` 或负值可关闭——生产不要关）：

| 属性 | 默认值 | 限制什么 |
| :-- | :-- | :-- |
| `jdk.xml.entityExpansionLimit` | 2500 | 实体展开次数 |
| `jdk.xml.totalEntitySizeLimit` | 100000 | 所有实体展开后的总大小 |
| `jdk.xml.maxGeneralEntitySizeLimit` | 100000 | 单个通用实体大小 |
| `jdk.xml.maxParameterEntitySizeLimit` | 15000 | 单个参数实体大小 |
| `jdk.xml.entityReplacementLimit` | 100000 | 所有实体引用展开的节点总数 |
| `jdk.xml.elementAttributeLimit` | 200 | 单元素属性个数 |
| `jdk.xml.maxElementDepth` | 100 | 最大元素深度 |
| `jdk.xml.maxXMLNameLimit` | 1000 | XML 名称长度 |
| `jdk.xml.maxOccurLimit` | 5000 | XSD `maxOccurs` 展开的模型节点数 |
| `jdk.xml.xpathExprGrpLimit` / `xpathExprOpLimit` / `xpathTotalOpLimit` | 10 / 100 / 10000 | XPath 表达式分组/操作符/样式表累计操作数 |

这些都是 `java.xml` 模块的系统属性，也可在 `$JAVA_HOME/conf/jaxp.properties` 或工厂属性中配置；它们挡的是资源耗尽，不替代 `ACCESS_EXTERNAL_*` 与 `disallow-doctype-decl` 对外部访问的限制。

### Catalogs

`javax.xml.catalog` 提供了 OASIS XML Catalogs 标准的解析重定向：`CatalogManager.catalogResolver(CatalogFeatures.defaults(), uri)` 得到 `CatalogResolver`，可以传给 `DocumentBuilderFactory`（经 `DocumentBuilder.setEntityResolver`）、`SAXParser`（`XMLReader.setEntityResolver`）、`SchemaFactory`（`setResourceResolver`）与 `TransformerFactory`（`URIResolver`）。用它把公共 DTD/XSD URI 映射到 classpath 或本地文件，是**既能解析合法外部引用、又不访问外网**的标准做法。

```java
CatalogFeatures features = CatalogFeatures.builder()
        .with(CatalogFeatures.Feature.RESOLVE, "strict")
        .build();
CatalogResolver resolver = CatalogManager.catalogResolver(features, URI.create("catalog.xml"));
DocumentBuilder builder = dbf.newDocumentBuilder();
builder.setEntityResolver(resolver);
```

## XSLT and XPath

- **XSLT 版本**：JDK 的 Xalan 实现支持 **XSLT 1.0**（XPath 1.0）与 `TransformerFactory` 的 XSLTC 编译路径；需要 XSLT 2.0/3.0 或 XPath 2.0 要引入 Saxon 等第三方处理器，不能在 JDK 标准库内完成。
- **编译复用**：`TransformerFactory.newTemplates(Source)` 编译一次，`Templates.newTransformer()` 每次得到独立 `Transformer`；`Transformer` 本身非线程安全，不要缓存共享实例。
- **扩展函数**：Java 扩展函数（在 XSLT 里直接调 Java 类方法）历史上是 RCE 通道；JDK 25 的 `conf/jaxp.properties` 默认 `jdk.xml.enableExtensionFunctions=false`，除非确实需要且样式表可信，不要打开。
- **XPath 变量绑定**：查询条件来自用户输入时用 `XPathExpression` + `XPathVariableResolver` 绑定变量，避免把用户输入拼进表达式；对反复执行的表达式先 `compile` 复用 `XPathExpression`。
- **XPath 查询 DOM**：`XPathFactory.newInstance().newXPath().evaluate("//item/@id", doc, XPathConstants.NODESET)`；DOM 的 `Document` 必须可被 XPath 识别（`DocumentBuilderFactory.setNamespaceAware(true)` 并处理命名空间前缀）。

## Common Pitfalls

- **只加了 `FEATURE_SECURE_PROCESSING` 就以为安全**：FSP 会把外部访问默认值降为 `""` 并启用限额，但不同工厂的 feature/property 名称与默认行为不完全一致；对不可信 XML 仍建议显式设置 `disallow-doctype-decl` / `ACCESS_EXTERNAL_*` / StAX 的 `SUPPORT_DTD`。
- **忘了某个入口的加固**：同一份 XML 可能同时经过 DOM、SAX、StAX 或 XSLT；加固要覆盖所有实际使用的工厂，而不是只改 `DocumentBuilderFactory`。
- **共享工厂/解析器**：`DocumentBuilder`、`Transformer`、`XPath`、`XMLEventReader` 都是非线程安全的，`static` 共享会在并发下抛异常或串数据；共享 `Templates` / `Schema` 才是安全的。
- **DOM 放大内存**：DOM 树内存是原 XML 的数倍；大文件用 SAX/StAX，或限制请求体大小后再解析。
- **`characters()` 不完整**：SAX 的文本回调会被分片，累加时注意缓冲区跨事件；使用 `getElementText()`（StAX）时要求当前元素只含文本，遇到子元素会抛 `XMLStreamException`，混合内容要自己逐事件累积。
- **XSLT 扩展函数/外部文档**：`document()`、`xsl:include` 与 Java 扩展函数都可能读文件或 RCE；`ACCESS_EXTERNAL_DTD` / `ACCESS_EXTERNAL_STYLESHEET` 设为 `""`，扩展函数保持默认关闭。
- **XPath 字符串拼接**：用户输入直接拼进 XPath 等于 SQL 注入；用变量解析器/参数化查询，并对表达式长度与复杂度设限。
- **把 `jaxp.properties` 当唯一安全开关**：它是 JDK 级全局配置，库代码不能假设外部部署一定设置了；SDK/框架应在自身工厂上显式配置并测试。

## Version Baseline

| 版本 | 变化 |
| :-- | :-- |
| JDK 8 | Secure Processing、`ACCESS_EXTERNAL_*` 属性与实体限制已可用；JAXP 随 JDK 提供 |
| JDK 9 | `java.xml` 模块化；`javax.xml.catalog` 随 JAXP 1.5 进入 JDK；`jaxp.properties` 移到 `conf/`；XML 解析默认限制启用 |
| JDK 11 | 移除 Java EE / CORBA 模块（JEP 320），JAXP 本身保留在 `java.xml` |
| JDK 17 | 强封装默认，反射访问 `java.xml` 内部实现要逐包 `--add-opens` |
| JDK 25 | `java.xml` 与 `jdk.xml.dom` 仍随 JDK；默认实体/深度/属性/XPath 限额见上表；`jdk.xml.enableExtensionFunctions=false` 默认关闭 Java 扩展函数；各工厂线程安全约定不变 |

## Links

- [Security](/docs/CS/Java/JDK/Basic/Security.md) — XXE、反序列化与外部输入的通用安全边界
- [Regex](/docs/CS/Java/JDK/Basic/Regex.md) — 文本匹配/校验与 ReDoS 对照
- [CharsetI18n](/docs/CS/Java/JDK/Basic/CharsetI18n.md) — XML 声明、BOM 与字符编码处理
- [HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md) — 拉取远程 XML/Schema 时的 SSRF 与超时
- [Basic](/docs/CS/Java/JDK/Basic/Basic.md) — 标准库导航
- [JDK](/docs/CS/Java/JDK/JDK.md) — 模块总览与版本基线

## References

1. [Java SE 25 API: java.xml](https://docs.oracle.com/en/java/javase/25/docs/api/java.xml/module-summary.html)
2. [Java SE 25 API: javax.xml.parsers](https://docs.oracle.com/en/java/javase/25/docs/api/java.xml/javax/xml/parsers/package-summary.html)
3. [Java SE 25 API: javax.xml.stream](https://docs.oracle.com/en/java/javase/25/docs/api/java.xml/javax/xml/stream/package-summary.html)
4. [Java SE 25 API: javax.xml.validation](https://docs.oracle.com/en/java/javase/25/docs/api/java.xml/javax/xml/validation/package-summary.html)
5. [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html)
6. [OpenJDK jdk25u: java.xml](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.xml/share/classes)
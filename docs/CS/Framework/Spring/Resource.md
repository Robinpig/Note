## Introduction

Java 标准的 `java.net.URL` 不足以统一访问各类底层资源：类路径、Servlet 上下文、JPMS 模块、内存字节数组都没有统一的句柄；注册新的 URL 协议又需要改动全局 `URLStreamHandlerFactory`，且 `URL` 缺少 `exists()`、可写通道、一次性读取等常用能力。

Spring 的 `Resource` 接口抽象的是“对一份底层资源的访问”，不替代底层能力，而是包在 `URL`、`File`、`Path`、`InputStream` 或类加载器之上。它在框架内部贯穿配置加载、SQL 脚本、`spring.factories` 与 `.imports` 清单、静态资源服务、模板加载等路径，也可以脱离容器当作通用 I/O 工具使用。

理解 `Resource` 要抓住两条线：

1. **位置字符串如何变成句柄**：`ResourceLoader#getResource` 按固定顺序判定 `ProtocolResolver`、`classpath:`、`classpath*:`、URL，再回退到上下文相关的 `getResourceByPath`。
2. **句柄如何暴露内容**：单流、一次性字节数组、NIO 通道、7.1 新增的多内容回调，以及可写、上下文相对路径等子接口。最容易踩的版本变化是 **7.1 起 `getResource("classpath*:...")` 可以直接返回多内容句柄**，不再只有 `ResourcePatternResolver#getResources` 能处理 `classpath*:`。

> 源码基线：`spring-core`、`spring-web`、`spring-webmvc` **7.1.1** 官方源码。正文片段均取自该版本，不引用源码行号，便于按方法名复核；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![Resource 位置解析与 7.1 classpath* 语义](img/resource-loading-flow.svg)

</div>

<p style="text-align: center;">图 1. Resource 位置解析与 7.1 classpath* 语义：左上是 DefaultResourceLoader 的判定顺序，右上是前缀与实现类的对应关系；下方对比单个多内容句柄与 ResourcePatternResolver 数组两种访问方式。</p>

## Resource Interface

`Resource` 继承自 `InputStreamSource`，位于 `org.springframework.core.io`。接口方法可以按“判定、转换、读取、相对定位”四组记忆：

| 分组 | 方法 | 语义 | 版本 |
|---|---|---|---|
| 存在性与可读性 | `exists()` | 是否以物理形式存在；这是明确的物理检查，句柄本身不代表资源存在 | 1.0 |
| | `isReadable()` | 是否能读到非空内容；默认委托给 `exists()` | 5.1 |
| | `isOpen()` | 是否持有已打开的流；为 `true` 时只能读一次，读完必须关闭 | 1.0 |
| 句柄转换 | `isFile()` | 是否表示文件系统中的文件；为 `true` 只是“有较大概率 `getFile()` 成功” | 5.0 |
| | `getURL()` / `getURI()` | 转成 `URL` / `URI` 句柄 | 1.0 / 2.5 |
| | `getFile()` | 转成 `File`，只适用于默认文件系统 | 1.0 |
| | `getFilePath()` | 转成 NIO `Path`，可支持非默认文件系统 | **7.0** |
| 内容读取 | `getInputStream()` | 每次调用返回新流；调用方负责关闭 | 1.0 |
| | `readableChannel()` | 每次调用创建新的 `ReadableByteChannel` | 5.0 |
| | `getContentAsByteArray()` / `getContentAsString(Charset)` | 一次性读完；内部负责关流 | 6.0.5 |
| | `consumeContent(IOConsumer<InputStream>)` | 按内容逐个回调；默认实现只回调一次，多内容资源可回调多次 | **7.1** |
| 元数据与定位 | `contentLength()` / `lastModified()` | 内容长度 / 最后修改时间；未知返回 `-1` 或 `0` | 1.0 |
| | `createRelative(String)` | 基于当前资源创建相对资源 | 1.0 |
| | `getFilename()` / `getDescription()` | 文件名与描述；后者常用于错误信息与 `toString()` | 1.0 |

### Default Methods in 7.1.1

`Resource` 上的许多能力是接口默认方法，读源码时可以直接看清它们的默认语义与边界。以下片段取自 `spring-core` 的 `Resource.java`：

```java
public interface Resource extends InputStreamSource {

	boolean exists();

	default boolean isReadable() {
		return exists();
	}

	default boolean isOpen() {
		return false;
	}

	default boolean isFile() {
		return false;
	}

	URL getURL() throws IOException;

	URI getURI() throws IOException;

	File getFile() throws IOException;

	default Path getFilePath() throws IOException {
		return getFile().toPath();
	}

	default ReadableByteChannel readableChannel() throws IOException {
		return Channels.newChannel(getInputStream());
	}

	default void consumeContent(IOConsumer<InputStream> consumer) throws IOException {
		try (InputStream inputStream = getInputStream()) {
			consumer.accept(inputStream);
		}
	}

	default byte[] getContentAsByteArray() throws IOException {
		return FileCopyUtils.copyToByteArray(getInputStream());
	}

	default String getContentAsString(Charset charset) throws IOException {
		return FileCopyUtils.copyToString(new InputStreamReader(getInputStream(), charset));
	}
```

几个容易忽略的点：

- **`isOpen()` 默认是 `false`**：大多数资源只是描述符，可以反复打开流；只有 `InputStreamResource` 这类“包装一个已打开流”的实现才返回 `true`，且不可重复读取。
- **`getFilePath()` 的默认实现仍走 `getFile()`**：只适用于默认文件系统；`FileSystemResource(Path)` 重写了 `getFilePath()` 直接返回持有的 `Path`，因此可以把非默认文件系统的 `Path` 包进去并通过 `getFilePath()` 取回；此时调用 `getFile()` 仍会因 `filePath.toFile()` 失败。不能假设 `isFile() == true` 就一定能在非默认文件系统上取到 `File`。
- **`readableChannel()` 每次调用都新建通道**：源码直接以本次 `getInputStream()` 构造 `Channels.newChannel(...)`，所以重复调用会得到各自独立的流位置，不要把通道长期缓存复用。
- **`consumeContent()` 的默认实现只回调一次**：`try-with-resources` 打开流、交给回调、自动关闭。它之所以存在，是为了让多内容资源（如 7.1 的 `ClassPathAllResource`）可以覆写为“每份内容回调一次”，而调用方不必关心底层有多少个物理资源。

### Sub-Interfaces

- `WritableResource`：增加 `getOutputStream()`、`isWritable()`、`getWritableChannel()`；`FileSystemResource`、`FileUrlResource`、`PathResource` 等实现它。
- `ContextResource`：表示从某个上下文根目录加载的资源，增加 `getPathWithinContext()`；`ServletContextResource`、`ClassPathContextResource` 等实现它。
- `HttpResource`（位于 `spring-webmvc` 的 `org.springframework.web.servlet.resource`）：供 MVC 静态资源处理使用，增加 `getResponseHeaders()` 暴露底层 HTTP 资源的响应头。

### Changes in 7.x

> [!WARNING]
> **两个版本点**：
>
> - `PathResource` 自 **7.0 起 `@Deprecated(since = "7.0", forRemoval = true)`**，统一迁移到 `FileSystemResource`——后者同时接受 `File` 与 `Path`，且覆盖前者的全部能力。
> - `ResourceLoader` 在 **7.1 新增 `CLASSPATH_ALL_URL_PREFIX` 常量**，并明确 `getResource("classpath*:...")` 可以返回一个“多内容 Resource 句柄”。在此之前 `classpath*:` 主要出现在 `ResourcePatternResolver#getResources` 中。新句柄的 `getInputStream()` 是合并流，`consumeContent()` 才是逐内容回调；如果代码原来把 `classpath*:` 当单文件解析，需要显式确认合并语义。

## Built-in Implementations

| 实现 | 资源来源 | 关键行为 |
|---|---|---|
| `UrlResource` | `java.net.URL` | 支持 `file:`、`http:`、`https:`、`ftp:` 等标准 URL；`getInputStream()` 打开 URL 连接 |
| `FileUrlResource` | `file:` URL | `UrlResource` 子类，同时实现 `WritableResource` |
| `FileSystemResource` | `File` / `Path` | **7.x 首选文件系统实现**；可写，重写 `getFilePath()` 支持 `Path` |
| `PathResource` | `Path` | **7.0 起弃用并计划移除**，迁移到 `FileSystemResource` |
| `ClassPathResource` | 类路径 | 使用指定 `ClassLoader`、线程上下文类加载器或给定 `Class` 解析；只取第一个匹配 |
| `ClassPathAllResource` | 类路径多匹配 | `DefaultResourceLoader` 的 `protected static` 内部类（7.1）；`classpath*:` 返回的句柄 |
| `ModuleResource` | JPMS 模块 | 通过 `Module.getResourceAsStream()` 访问模块内资源 |
| `ServletContextResource` | Web 应用根目录相对路径 | 实现 `ContextResource`；仅在 webapp 解包且资源位于文件系统时支持 `getFile()` |
| `InputStreamResource` | 给定 `InputStream` | 已打开资源的描述符，`isOpen()` 为 `true`；只在找不到更合适实现时使用 |
| `ByteArrayResource` | 字节数组 | 每次 `getInputStream()` 新建 `ByteArrayInputStream`，可重复读；优于直接包装输入流的 `InputStreamResource` |
| `DescriptiveResource` | 无 | 只有描述、不可读，用于异常消息中占位 |
| `VfsResource` | JBoss VFS | 应用服务器内部使用，业务代码一般不需要接触 |

### Ways to Read Content

```java
// 1) 经典流：调用方负责关闭，每次返回新流
try (InputStream in = resource.getInputStream()) {
    ...
}

// 2) 一次性读成字符串或字节数组（6.0.5+，内部负责关流）
String yaml = resource.getContentAsString(StandardCharsets.UTF_8);
byte[] bytes = resource.getContentAsByteArray();

// 3) NIO 通道（5.0+）：大文件复制、零拷贝场景
try (ReadableByteChannel ch = resource.readableChannel()) {
    ...
}

// 4) 7.1+ 多内容回调：classpath*: 命中几个文件就回调几次
resource.consumeContent(in -> parse(in));
```

选择依据：小配置或模板用 `getContentAsString()`；大文件用流或通道；跨 jar 的批量扫描用 `consumeContent()` 或 `ResourcePatternResolver#getResources()`。注意 `getContentAsString()` 会先把整份内容读进内存，不适合未知大小的大文件。

## ResourceLoader

`ResourceLoader` 用来把位置字符串解析成 `Resource`，**所有 `ApplicationContext` 都实现了它**（`AbstractApplicationContext` 直接继承 `DefaultResourceLoader`）：

```java
public interface ResourceLoader {

	String CLASSPATH_URL_PREFIX = ResourceUtils.CLASSPATH_URL_PREFIX;

	String CLASSPATH_ALL_URL_PREFIX = "classpath*:";

	Resource getResource(String location);

	@Nullable ClassLoader getClassLoader();

}
```

`getResource()` 的返回只保证“是一个可复用的资源句柄”，**不保证资源存在**——要判断存在必须显式调用 `resource.exists()`。7.1.1 的 Javadoc 明确了 `classpath*:` 的约定：

- 如果 `ResourceLoader` 支持 `classpath*:`，返回的 `Resource` 需要通过 `consumeContent()` 暴露类路径上所有同名资源的完整内容；
- 如果只想逐个访问每个匹配资源，使用 `ResourcePatternResolver#getResources()`。

### Lookup Order in DefaultResourceLoader

`DefaultResourceLoader.getResource()` 的顺序是整条资源加载链的核心。以下片段取自 `spring-core` 的 `DefaultResourceLoader.java`：

```java
public Resource getResource(String location) {
	Assert.notNull(location, "Location must not be null");

	for (ProtocolResolver protocolResolver : getProtocolResolvers()) {
		Resource resource = protocolResolver.resolve(location, this);
		if (resource != null) {
			return resource;
		}
	}

	if (location.startsWith("/")) {
		return getResourceByPath(location);
	}
	else if (location.startsWith(CLASSPATH_URL_PREFIX)) {
		return new ClassPathResource(location.substring(CLASSPATH_URL_PREFIX.length()), getClassLoader());
	}
	else if (location.startsWith(CLASSPATH_ALL_URL_PREFIX)) {
		return new ClassPathAllResource(location.substring(CLASSPATH_ALL_URL_PREFIX.length()), getClassLoader());
	}
	else {
		try {
			// Try to parse the location as a URL...
			URL url = ResourceUtils.toURL(location);
			return (ResourceUtils.isFileURL(url) ? new FileUrlResource(url) : new UrlResource(url));
		}
		catch (MalformedURLException ex) {
			// No URL -> resolve as resource path.
			return getResourceByPath(location);
		}
	}
}
```

按这个顺序，常见前缀的落点是：

| 位置写法 | 返回类型 | 说明 |
|---|---|---|
| `classpath:com/myapp/config.xml` | `ClassPathResource` | 只取类路径上“最近”的一个匹配，按 `ClassLoader#getResource` 语义 |
| `classpath*:META-INF/spring/*.xml` | `ClassPathAllResource`（7.1） | 直接通过 `getResource` 得到多内容句柄；`getInputStream()` 是合并流 |
| `file:///data/config.xml` | `FileUrlResource` | 同时是可写资源 |
| `http://` / `https://` | `UrlResource` | 远程 URL；支持缓存开关等 `UrlResource` 选项 |
| `/data/config.xml` | `getResourceByPath(...)` | 默认是 `ClassPathContextResource`；具体 Context 可覆写 |
| 无前缀相对路径 | `getResourceByPath(...)` | 由具体 Context 决定：文件系统、Servlet 上下文或类路径 |

**不带前缀时，返回的 `Resource` 类型取决于具体的 `ResourceLoader` 实现**：

```java
// ClassPathXmlApplicationContext -> ClassPathResource
// FileSystemXmlApplicationContext -> FileSystemResource
// WebApplicationContext -> ServletContextResource
Resource template = ctx.getResource("some/resource/path/myTemplate.txt");
```

两个常用变体通过覆写 `getResourceByPath()` 改变“无前缀路径”的语义：

- `FileSystemResourceLoader`：把无前缀路径解析为文件系统资源（`FileSystemContextResource`）。
- `ClassRelativeResourceLoader`：使用一个 `Class<?>` 作为基准，把无前缀路径解析到该类所在包下。

`ProtocolResolver` 则是自定义协议的扩展点（`DefaultResourceLoader#addProtocolResolver`）：`resolve(location, loader)` 返回非 `null` 即拦截成功，不需要修改 `ApplicationContext` 子类。适合接入自有存储前缀（如 `s3:`、`nas:`）或特殊路径语法。

## ResourcePatternResolver and Wildcards

`ResourcePatternResolver` 扩展 `ResourceLoader`，支持一次返回多个资源：

```java
public interface ResourcePatternResolver extends ResourceLoader {

	String CLASSPATH_ALL_URL_PREFIX = "classpath*:";

	Resource[] getResources(String locationPattern) throws IOException;

}
```

最常用的实现是 `PathMatchingResourcePatternResolver`。在 7.1.1 中：

- 对 `classpath*:` 模式，先查 module path，再查 class path；
- 路径部分含通配符时用 `AntPathMatcher` 递归匹配；不含通配符时直接收集所有同名 classpath 资源；
- `rootDirCache`、`jarEntriesCache` 等缓存 classpath/jar 结构，`clearCache()` 可以清空（6.2 起）。

```java
Resource[] xmls = resolver.getResources("classpath*:META-INF/spring/*.xml");
```

### classpath: vs classpath*:

| 维度 | `classpath:` | `classpath*:` |
|---|---|---|
| 返回内容 | 只取类路径上第一个匹配 | 收集所有 classpath 条目（目录 + jar）中的全部匹配 |
| `ResourceLoader#getResource` 返回 | `ClassPathResource` | `ClassPathAllResource` 多内容句柄（7.1） |
| `getInputStream()` | 单个资源流 | 所有匹配 URL 的流按顺序拼成 `SequenceInputStream`；没有命中返回空流 |
| 逐项处理 | 不需要 | 用 `consumeContent()` 或 `ResourcePatternResolver#getResources()` |
| 典型用途 | 加载单个配置、模板 | 多 jar 同名文件：`spring.factories`、`.imports`、Mapper XML |

### 7.1 ClassPathAllResource Internals

`ClassPathAllResource` 是 `DefaultResourceLoader` 的 `protected static` 内部类，继承 `ClassPathResource`，因此只能被 `DefaultResourceLoader` 或其子类（包括所有 ApplicationContext）创建。它覆写了 `getInputStream()` 与 `consumeContent()`：

```java
		@Override
		public InputStream getInputStream() throws IOException {
			List<InputStream> streams = new ArrayList<>();
			ClassLoader cl = getClassLoader();
			Enumeration<URL> urls = (cl != null ? cl.getResources(getPath()) : ClassLoader.getSystemResources(getPath()));
			while (urls.hasMoreElements()) {
				try {
					streams.add(urls.nextElement().openStream());
				}
				catch (IOException ex) {
					streams.forEach(stream -> {
						try {
							stream.close();
						}
						catch (IOException ex2) {
							ex.addSuppressed(ex2);
						}
					});
					throw ex;
				}
			}
			return switch (streams.size()) {
				case 0 -> InputStream.nullInputStream();
				case 1 -> streams.get(0);
				default -> new SequenceInputStream(Collections.enumeration(streams));
			};
		}

		@Override
		public void consumeContent(IOConsumer<InputStream> consumer) throws IOException {
			ClassLoader cl = getClassLoader();
			Enumeration<URL> urls = (cl != null ? cl.getResources(getPath()) : ClassLoader.getSystemResources(getPath()));
			while (urls.hasMoreElements()) {
				try (InputStream inputStream = urls.nextElement().openStream()) {
					consumer.accept(inputStream);
				}
			}
		}
```

由此可以推出几个行为边界：

- `isFile()` 恒为 `false`；
- `getURL()` 直接抛 `FileNotFoundException`，并提示改用 `classpath:`，因为它无法对应到单个 URL；
- `contentLength()` 会把每个 URL 的 `contentLengthLong()` 累加；只要任意一项返回负数（未知），整体返回 `-1`；
- `createRelative()` 返回新的 `ClassPathAllResource`，保留多内容语义；
- `consumeContent()` 每打开一个 URL 的流就回调一次，回调内读完后流即关闭，不能把流保存到回调外使用。

> [!WARNING]
> **通配符的两个限制**：
>
> 1. `classpath*:` 与 Ant 通配符连用时，模式前必须至少有一段根目录。`classpath*:*.xml` 这类“根下直接通配”在部分 classpath 条目上不可靠；写成 `classpath*:conf/*.xml` 或 `classpath*:META-INF/**/*.xml` 才稳妥。
> 2. `classpath*:**/*.class` 会遍历所有 jar 的全部条目，启动期尚可，请求路径上绝不能这么做。Spring 组件扫描默认走 `ClassPathScanningCandidateComponentProvider` 的候选机制，不是每次请求现扫。

## Inject Resources

大多数场景不需要手动调用 `ResourceLoader`。把 `Resource` 声明为字段或参数即可，字符串到资源的转换由 `ResourceEditor`（或 Boot 的配置绑定转换）完成：

```java
@Component
public class ReportRenderer {

    @Value("classpath:templates/report.ftl")    // 字符串 -> ClassPathResource
    private Resource template;

    @Value("classpath*:META-INF/rules/*.yaml")  // 支持数组，按路径模式逐个匹配
    private Resource[] rules;
}
```

也可以实现 `ResourceLoaderAware`，让容器把自身（`ApplicationContext` 本身就是 `ResourceLoader`）注入进来：

```java
public interface ResourceLoaderAware {

	void setResourceLoader(ResourceLoader resourceLoader);

}
```

但通常更推荐直接注入 `ResourceLoader`，只耦合资源加载接口，而不是整个 `ApplicationContext`。路径写死在配置里时用 `@Value`；路径运行时才确定（按租户、角色、版本选择模板或脚本）时注入 `ResourceLoader` 动态加载。

## Write Resources and Web Scenarios

写入需要 `WritableResource`，常用实现是 `FileSystemResource` 与 `FileUrlResource`：

```java
FileSystemResource out = new FileSystemResource(Path.of("/var/tmp/report.csv"));
try (OutputStream os = out.getOutputStream()) {
    os.write(bytes);
}
```

Web 侧有两个高频落点：

- **静态资源服务**：Spring MVC 的 `ResourceHttpRequestHandler` 把 `Resource` 映射为 HTTP 响应，支持缓存头、内容协商与 `ResourceResolver` 链；配置入口是 `spring.web.resources.*`，调度链见 [Spring MVC](/docs/CS/Framework/Spring/MVC.md)。
- **断点续传 / 视频分片**：把 `HttpRange` 解析为 `ResourceRegion` 列表并返回，同一套代码对 classpath、文件系统、远程 URL 都成立；底层仍是 `Resource` 的输入流或 `ResourceRegionHttpMessageConverter`。

## Common Pitfalls

| 陷阱 | 现象 | 处理 |
|---|---|---|
| **fat jar 里 `getFile()` 失败** | 本地 IDE 正常，打成 Boot 可执行 jar 后抛 `FileNotFoundException` | 嵌套 jar 条目不是文件系统文件；改用 `getInputStream()` / `getContentAsString()`，或先解压到临时目录 |
| **误用 `PathResource`** | 7.0 起编译告警，7.x 迁移期计划移除 | 换成 `FileSystemResource` |
| **非默认文件系统调用 `getFile()`** | `UnsupportedOperationException` 或路径无法转换 | 使用 `getFilePath()`（7.0+），或直接用 `Path` 读写 |
| **把 `classpath*:` 当单文件解析** | 7.1 起 `getInputStream()` 把多个文件拼在一起，JSON/XML 解析失败 | 需要单文件语义时显式用 `classpath:`；需要多文件时用 `consumeContent()` 或 `ResourcePatternResolver#getResources()` |
| **误用 `consumeContent()` 的流** | 回调返回后流已关闭 | 回调内完成读取；不要缓存 `InputStream` 引用 |
| **相对路径漂移** | `FileSystemResource("conf/app.xml")` 随工作目录变化 | 显式写 `classpath:` 或绝对 `file:`；或使用 `FileSystemResourceLoader` 并配合绝对路径 |
| **`InputStreamResource` 重复读** | 第二次读为空或抛异常；`isOpen()` 为 `true` | 需要重复读就改成 `ByteArrayResource` 或重新打开资源 |
| **`classpath*:*.xml` 扫不到 jar 根** | 本地目录能扫到，打 jar 后漏文件 | 模式前补一段根目录，如 `classpath*:conf/*.xml` |
| **native image 下资源缺失** | 运行时 `exists()` 为 false | GraalVM 原生镜像只包含构建期登记的资源，需通过 Runtime Hints 登记，见 [AOT](/docs/CS/Framework/Spring/AOT.md) |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [IoC Container](/docs/CS/Framework/Spring/IoC.md)
- [Spring Boot 自动配置 SPI](/docs/CS/Framework/Spring/SPI.md)
- [Spring MVC](/docs/CS/Framework/Spring/MVC.md)

## References

1. [Spring Framework Reference - Resources](https://docs.spring.io/spring-framework/reference/core/resources.html)
2. [Spring Framework 7.1 Javadoc - org.springframework.core.io](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/core/io/package-summary.html)
3. [Spring Framework 7.0 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)
4. [Spring Framework 7.1 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes)

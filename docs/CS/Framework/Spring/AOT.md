## Introduction

AOT（Ahead-Of-Time，提前处理/预编译）是相对于传统 Spring 应用在**运行时**靠反射、动态代理、classpath 扫描来装配 Bean 的方式而言的。Spring Framework 6.0 / Spring Boot 3.0 首次引入一等公民的 AOT 支持：在构建期分析应用的 `BeanFactory`，生成一份等价的、**直接使用代码而非反射**的 Bean 注册与初始化逻辑，从而降低运行时内存占用、缩短启动时间，并为 GraalVM Native Image 铺路。

到 Framework 7 / Boot 4 这一代，AOT 已经成为原生镜像部署的标准路径。GraalVM 的元数据统一为单文件 **`reachability-metadata.json`**（Spring 7.0 起按此格式写出），不再把反射、资源、代理、序列化拆成多个散落的 JSON 文件；Boot 4 的自动配置模块化则让 native image 只处理应用真正引用的模块，二进制体积与构建时间都明显下降。

引入 AOT 的核心动机来自 GraalVM Native Image：它在构建阶段做**封闭世界假设（closed-world assumption）**静态分析，要求所有反射、动态代理、资源加载、JNI 访问都必须提前显式声明，否则运行期会因为“看不到”这些元数据而失败。传统 Spring 大量依赖运行时反射，无法直接通过这种静态分析，因此需要一个 AOT 阶段把运行时才确定的东西“烘焙（bake）”成构建期产物。

> 源码基线：`spring-core`、`spring-beans`、`spring-context` **7.1.1** 官方源码。正文片段均取自该版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![Spring AOT 构建管线与 RuntimeHints](img/aot-build-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring AOT 构建管线与 RuntimeHints：上方是 AOT processor 生成 Java 初始化代码与 reachability metadata 的路径；中部是五类 RuntimeHints 与贡献入口；下方是使用约束、排障手段与自定义 contributor 扩展点。</p>

## AOT Processing

Spring AOT 处理发生在构建插件（Maven / Gradle）触发的一个特殊阶段，输入是应用启动后构建好的 `GenericApplicationContext` / `BeanFactory`，输出是 Java 源代码 + 资源文件 + 运行时提示（`RuntimeHints`）。

典型步骤：

1. 应用以 AOT 模式被触发（如 `spring-boot:process-aot` / `bootProcessAot`），以 AOT 处理模式创建 `GenericApplicationContext`，加载 BeanDefinition 并执行条件评估；这一阶段不会真正启动 Web 服务器或连接池。
2. `BeanRegistrationAotProcessor` 为单个 Bean 注册贡献 AOT 代码，`BeanFactoryInitializationAotProcessor` 在 BeanFactory 整体初始化阶段贡献逻辑；它们产出的 `BeanRegistrationAotContribution` / `BeanFactoryInitializationAotContribution` 由 `ApplicationContextAotGenerator` 汇总。
3. 为切面、配置类（`@Configuration` 的 CGLIB 代理）、`@Bean` 方法等生成显式代理类与直接调用代码，替代运行时的反射扫描与 CGLIB 生成。
4. 收集反射 / 资源 / 代理 / 序列化 / JNI 的 `RuntimeHints`，写出 `reachability-metadata.json` 与 `native-image.properties`。

构建产物默认输出到 `target/spring-aot/main/`（sources、classes、resources 等目录）；测试的 AOT 产物在 `target/spring-aot-test/`。

### Generated Metadata Location

7.1.1 的 `FileNativeConfigurationWriter` 决定元数据写到哪里：

```java
	private File createIfNecessary(String filename) throws IOException {
		Path outputDirectory = this.basePath.resolve("META-INF").resolve("native-image");
		if (this.groupId != null && this.artifactId != null) {
			outputDirectory = outputDirectory.resolve(this.groupId).resolve(this.artifactId);
		}
		outputDirectory.toFile().mkdirs();
		File file = outputDirectory.resolve(filename).toFile();
		file.createNewFile();
		return file;
	}
```

因此最终产物位于 `META-INF/native-image/<groupId>/<artifactId>/reachability-metadata.json`；同目录下还可能生成 `native-image.properties`（用于把 Spring AOT 生成的 Feature 注册进 native-image 构建参数）。`RuntimeHintsWriter` 负责把 `RuntimeHints` 序列化为该 JSON。

### JIT vs AOT vs Native

| 维度 | JIT（传统 Spring） | Spring AOT（仍跑在 JVM） | GraalVM Native Image |
| :--- | :--- | :--- | :--- |
| Bean 装配时机 | 运行时反射扫描 | 构建期生成代码，运行时直接执行 | 同 AOT，且整体编译为本地可执行文件 |
| 启动速度 | 基线 | 略快（少了反射与扫描） | 毫秒级，显著最快 |
| 运行时内存 | 基线 | 更低 | 最低（无需保留 JIT / 类加载热路径） |
| 峰值吞吐 | 高（JIT 持续优化） | 高 | 需 PGO 才能逼近 JIT |
| 反射 / 动态能力 | 完全开放 | 受限，需显式 hint | 严格封闭世界，动态加载几乎不可用 |
| 可移植性 | jar 跨平台 | jar 跨平台 | 平台相关二进制，需按 OS / arch 分别构建 |

AOT 是 Native Image 的**必要前置**，但 AOT 本身也可以只用于普通 JVM 部署来换取启动与内存收益，不必一定编译成 native。JVM 上启用 `spring.aot.enabled=true` 时执行生成的初始化代码，仍保留完整反射能力；native image 则把封闭世界约束落到极致。

## RuntimeHints

封闭世界分析无法自动推断的东西，需要通过 `RuntimeHints` 显式声明。7.1.1 的 `RuntimeHints` 提供五类注册入口：

| 入口 | 用途 |
| :--- | :--- |
| `hints.reflection()` | 哪些类 / 构造器 / 方法 / 字段需要反射可见（`ReflectionHints.registerType` 等） |
| `hints.resources()` | 哪些 classpath 资源（配置文件、模板、`META-INF` 下文件）要打进二进制 |
| `hints.serialization()` | Java 序列化涉及的类 |
| `hints.proxies()` | JDK 动态代理接口 / 代理定义 |
| `hints.jni()` | JNI 访问到的类型与方法 |

Spring 在自动配置、MVC 参数与返回值、Jackson 数据绑定、JPA 实体、Security、WebSocket 等处会自动贡献大量 hint；第三方库或自定义反射则需要自己补。

### RuntimeHintsRegistrar

当默认推断覆盖不到自定义反射时，实现 `RuntimeHintsRegistrar` 并通过 `@ImportRuntimeHints` 注册：

```java
public class MyHints implements RuntimeHintsRegistrar {

    @Override
    public void registerHints(RuntimeHints hints, ClassLoader classLoader) {
        // 声明某个 DTO 需要被反射实例化 / 读取方法（典型：被 Jackson、BeanUtils 反射使用）
        hints.reflection().registerType(
                TypeReference.of(com.example.MyDto.class),
                MemberCategory.INVOKE_DECLARED_CONSTRUCTORS,
                MemberCategory.INVOKE_PUBLIC_METHODS);

        // 声明需要打包进 native image 的资源
        hints.resources().registerPattern("my/config/*.json");

        // 声明 JDK 动态代理
        hints.proxies().registerJdkProxy(MyInterface.class);
    }
}
```

```java
@Configuration
@ImportRuntimeHints(MyHints.class)
class MyConfiguration {
}
```

### RegisterReflectionForBinding

只是为了 Jackson / 数据绑定而需要反射的 DTO，可以用更短的注解形式：

```java
@Configuration
@RegisterReflectionForBinding({OrderDto.class, UserDto.class})
class BindingConfiguration {
}
```

`@RegisterReflectionForBinding` 位于 `org.springframework.aot.hint.annotation`，为指定类型及其属性、record 组件传递注册反射 hint；它适用于配置类、`@Component` 或方法上。注意它只负责反射 hint，资源与代理仍需 `RuntimeHintsRegistrar`。

### BindingReflectionHintsRegistrar

Spring 内部还有 `BindingReflectionHintsRegistrar`，用于从 `@Controller` 方法签名、`@ConfigurationProperties`、`@JsonMixin` 等位置推断绑定用到的类型并批量注册反射 hint。这也是为什么“普通 Controller + DTO”在 native image 下往往不需要手写 hint，而通过泛型、动态类名、反射拼装出来的类型仍需显式声明。

## Constraints

使用 AOT / Native 时需要接受的主要约束：

- **条件装配在构建期求值**：`@Conditional`、`@ConditionalOnClass`、`@ConditionalOnBean` 等以 AOT 处理时的 classpath 与上下文为准固化；构建时依赖缺失的分支不会在运行期“复活”。
- **Profile**：构建时未激活的 profile 不会在运行期动态增加 Bean / 自动配置；需要按环境切换部署形态时，应对目标 profile 分别执行 AOT 构建，或拆成独立部署产物。
- **去掉运行时动态性**：运行时动态注册 Bean、动态生成新字节码（运行期 CGLIB / ASM）、动态脚本、依赖动态类名的反射等可能不兼容；需要显式提供 hint 或改用静态注册。
- **反射失败更早暴露**：native image 在构建期做可达性分析，`ClassNotFoundException`、缺少构造器等通常直接表现为构建失败；这比运行期才报错更“左移”，但需要补齐 hint 才能通过。
- **JVM 与 native 行为差异**：通过 `RuntimeHints` / `@RegisterReflectionForBinding` 补齐后，应同时在 JVM 与 native 环境跑集成测试；只在 JVM 上验证 AOT 通过不代表 native image 可用。

## Testing and AOT

- `@SpringBootTest` 在 native 镜像下也能跑（`nativeTest` 任务），但测试本身也被编译进镜像，启动极快，适合做“上下文能否成功加载”的 smoke test（经典的 `ContextLoads` 测试）。测试里的动态 Bean / 反射同样需要 hint，否则上下文起不来。
- Boot 构建插件的 `process-aot` 阶段也会为**测试**生成 AOT 产物（输出到 `target/spring-aot-test/`），让 `@SpringBootTest` 在普通 JVM 下也走 AOT 初始化路径，缩短测试启动。
- 排查“JVM 正常、native 失败”时，先确认失败类型：缺失反射 / 资源 / 代理元数据，还是使用了 native 不支持的动态特性（如运行期生成字节码的库）。

## Custom AOT Contributor

除了 `RuntimeHintsRegistrar`，还可以深入 Bean 定义层贡献代码：

- `BeanFactoryInitializationAotProcessor`：在 BeanFactory 整体初始化阶段贡献逻辑（注册额外 BeanDefinition、生成初始化代码）；
- `BeanRegistrationAotProcessor`：针对**单个 Bean 注册**贡献 AOT 代码，最常用——例如为某个 Bean 生成直接 `new` 的工厂方法，替代运行期的反射构造；
- 对应贡献结果是 `BeanFactoryInitializationAotContribution` 与 `BeanRegistrationAotContribution`，由 `ApplicationContextAotGenerator` 汇总生成源码。

这些扩展点通过 `META-INF/spring/aot.factories` 注册（由 `spring-beans` 的 `AotServices` 读取，见 [SPI](/docs/CS/Framework/Spring/SPI.md)），也可以配合 `@Import` 使用；它们是框架内部自动配置（JPA、WebSocket、各 starter）贡献 AOT 代码的主要入口。

## Hint Debugging and Generation

native 构建失败最常见的两类报错：

- `Unsupported feature: ...`：用了不支持的动态特性（如 `Proxy.newProxyInstance` 未声明、反射类未 hint）；
- 运行期 `ClassNotFoundException` / `NoSuchMethodException` / JSON 绑定失败：构建期没收集到对应 hint，封闭世界“看不到”它们。

排查与补齐手段：

- 在 `native-image.properties` 加 `-H:+ReportExceptionStackTraces` 拿到更完整的失败栈；
- 用 **GraalVM Tracing Agent** 在 JVM 运行期记录真实用到的反射 / 资源 / 代理 / 序列化，生成 `reachability-metadata.json` 再并入构建。这是补齐 hint 最快的方式，但记录的是“跑到的路径”，覆盖率取决于测试充分性；
- Boot 4 用 `native-build-tools`（`org.graalvm.buildtools`）驱动构建，并把自动配置贡献的 hint 与用户 `RuntimeHintsRegistrar` 合并；第三方库应尽量提供自己的 reachability metadata（GraalVM 社区仓库 `graalvm-reachability-metadata`），而非让用户手写；
- 反复出现“差一个 hint”时，优先看官方是否已发布该库 metadata 版本，其次用 Tracing Agent 生成，最后才手写 `RuntimeHintsRegistrar`。

## Build

Spring Boot 构建插件一键触发 AOT 与 native 构建：

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
</plugin>
```

```shell
# 仅执行 AOT 处理（产物在 target/spring-aot），仍以普通 JVM 运行
mvn -Pnative process-aot

# 借助 GraalVM native-maven-plugin 生成本地可执行文件
mvn -Pnative native:compile

# 或构建原生容器镜像（内部完成 AOT + native-image）
mvn -Pnative spring-boot:build-image
```

Gradle 对应 `bootProcessAot` / `nativeCompile` 任务；测试 AOT 对应 `bootProcessTestAot`（或由 `process-aot` 一并处理）。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [IoC Container](/docs/CS/Framework/Spring/IoC.md)
- [SpEL](/docs/CS/Framework/Spring/SpEL.md)
- [SPI](/docs/CS/Framework/Spring/SPI.md)
- [Spring Test](/docs/CS/Framework/Spring/Test.md)

## References

1. [Spring Framework Reference - Ahead of Time Optimizations](https://docs.spring.io/spring-framework/reference/core/aot.html)
2. [Spring Boot Reference - Native Image](https://docs.spring.io/spring-boot/reference/native-image/index.html)
3. [Spring Framework 7.1 Javadoc - RuntimeHints](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/aot/hint/RuntimeHints.html)
4. [GraalVM Native Image Reachability Metadata](https://www.graalvm.org/latest/reference-manual/native-image/metadata/)

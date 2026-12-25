## Introduction

AOT（Ahead-Of-Time，提前处理/预编译）是相对于传统 Spring 应用在**运行时**靠反射、动态代理、classpath 扫描来装配 Bean 的方式而言的。Spring Framework 6.0 / Spring Boot 3.0 首次引入一等公民的 AOT 支持：在构建期分析应用的 `BeanFactory`，生成一份等价的、**直接使用代码而非反射**的 Bean 注册与初始化逻辑，从而降低运行时内存占用、缩短启动时间，并为 GraalVM Native Image 铺路。

到 Framework 7 / Boot 4 这一代，AOT 已经成为原生镜像部署的标准路径。GraalVM 的元数据统一为单文件 **`reachability-metadata.json`**（Spring 7.0 起按此格式写出），不再把反射、资源、代理、序列化拆成多个散落的 JSON 文件；Boot 4 的自动配置模块化则让 native image 只处理应用真正引用的模块，二进制体积与构建时间都明显下降。

引入 AOT 的核心动机来自 GraalVM Native Image：它在构建阶段做**封闭世界假设（closed-world assumption）**静态分析，要求所有反射、动态代理、资源加载、JNI 访问都必须提前显式声明，否则运行期会因为“看不到”这些元数据而失败。传统 Spring 大量依赖运行时反射，无法直接通过这种静态分析，因此需要一个 AOT 阶段把运行时才确定的东西“烘焙（bake）”成构建期产物。

> 源码基线：`spring-core`、`spring-beans`、`spring-context` **7.1.1** 与 `spring-boot` **4.2.1** 官方源码。正文片段均取自该版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样（2026-12-25 复核 `ApplicationContextAotGenerator`、`GenericApplicationContext#refreshForAotProcessing`、`RuntimeHintsWriter`、`SpringApplicationAotProcessor` 与 `SpringApplication` 的 AOT 加载分支）。

<div style="text-align: center;">

![Spring AOT 构建管线与 RuntimeHints](img/aot-build-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring AOT 构建管线与 RuntimeHints：上方是 AOT processor 生成 Java 初始化代码与 reachability metadata 的路径；中部是五类 RuntimeHints 入口及其写盘归并（reflection / resources / jni）；下方是使用约束、排障手段与自定义 contributor 扩展点。</p>

## AOT Processing

Spring AOT 处理发生在构建插件（Maven / Gradle）触发的一个特殊阶段，输入是一份已经加载完 BeanDefinition、但**尚未 `refresh()`** 的 `GenericApplicationContext`，输出是 Java 源代码 + 资源文件 + 运行时提示（`RuntimeHints`）。整条链路分两段：构建期把上下文状态“抄”成源码，运行期再按需用源码恢复上下文。

### Boot Entry Point: SpringApplicationAotProcessor

Boot 4.2.1 的入口是 `SpringApplicationAotProcessor`（继承 `ContextAotProcessor`）。它不自己去 new 容器，而是**照常调用应用 `main()`**，同时通过 `SpringApplicationHook` 挂上一个 `AotProcessorHook`：当 `SpringApplication` 加载完 BeanDefinition、触发 `contextLoaded` 回调时，hook 立刻抛出 `AbandonedRunException` 把上下文带出来，提前结束这次“假启动”。

```java
// SpringApplicationAotProcessor#prepareApplicationContext（4.2.1 摘录）
return new AotProcessorHook(application).run(() -> {
    Method mainMethod = getMainMethod(application);
    mainMethod.setAccessible(true);
    ...
    ReflectionUtils.invokeMethod(mainMethod, null, ...);
    return Void.class;
});

// AotProcessorHook 内部：contextLoaded 时抛异常中止，run() 捕获后取回 context
@Override
public void contextLoaded(ConfigurableApplicationContext context) {
    throw new AbandonedRunException(context);
}
```

拿到上下文后还会断言它必须是 `GenericApplicationContext`，否则 AOT 处理无法继续。之后 `ContextAotProcessor.performAotProcessing` 创建 `DefaultGenerationContext`，调用 `ApplicationContextAotGenerator.processAheadOfTime`，再依次做三件事：

1. `registerEntryPointHint(...)`：把应用主类和生成的 `__ApplicationContextInitializer` 注册为反射可达入口；
2. `generationContext.writeGeneratedContent()`：把生成的源码与资源写到文件系统；
3. `writeHints(...)` 与 `writeNativeImageProperties(...)`：写出 `reachability-metadata.json` 和 `native-image.properties`。

整个过程不会启动 Web 服务器、连接池或任何真实外部资源；`main()` 在 `contextLoaded` 就被截断，因此也不会进入 `refresh()`。

### refreshForAotProcessing vs refresh

`refreshForAotProcessing(RuntimeHints)` 是 `GenericApplicationContext` 专为 AOT 准备的“半程刷新”，和常规 `refresh()` 的关键差异是**不实例化非懒加载单例**：

| 阶段 | 常规 `refresh()` | `refreshForAotProcessing()` |
| :--- | :--- | :--- |
| BeanFactory 准备、`BeanFactoryPostProcessor` / 条件评估 | 执行 | 执行（`prepareRefresh` → `invokeBeanFactoryPostProcessors`） |
| `BeanPostProcessor` 注册与初始化 | 全量注册并执行 `MergedBeanDefinitionPostProcessor` | 只调用 `BeanDefinitionRegistryPostProcessor` 与 `MergedBeanDefinitionPostProcessor` |
| 单例预实例化 | `finishBeanFactoryInitialization` 创建所有非懒加载单例 | **不调用**，不创建业务单例 |
| Bean 类型与代理预判 | 在实例化过程中决定 | `preDetermineBeanTypes` 调 `getType` / `determineBeanType`，提前触发代理类生成并登记 hint |
| 配置冻结 | 在初始化后冻结 | 提前 `freezeConfiguration()`，后面只做读取与贡献 |

`preDetermineBeanTypes` 按“预注册单例 → 非懒加载单例（定义顺序）→ 懒加载/作用域 Bean”三轮遍历，并通过 `ClassHintUtils.registerProxyIfNecessary` 给 `SmartInstantiationAwareBeanPostProcessor` 产生的代理类型登记反射 hint。这样运行期拿到的类与构建期分析到的代理类保持一致。

### Contribution Layers

`ApplicationContextAotGenerator.processAheadOfTime` 是总装线：先用 `CglibClassHandler` 接管 CGLIB 生成出来的类（把字节码写入 class 输出并补反射 hint），再调用 `refreshForAotProcessing(runtimeHints)`，然后创建 `ApplicationContextInitializationCodeGenerator`，由 `BeanFactoryInitializationAotContributions` 收集并应用所有贡献：

```java
// ApplicationContextAotGenerator#processAheadOfTime（7.1.1）
return withCglibClassHandler(new CglibClassHandler(generationContext), () -> {
    applicationContext.refreshForAotProcessing(generationContext.getRuntimeHints());
    ApplicationContextInitializationCodeGenerator codeGenerator =
            new ApplicationContextInitializationCodeGenerator(applicationContext, generationContext);
    DefaultListableBeanFactory beanFactory = applicationContext.getDefaultListableBeanFactory();
    new BeanFactoryInitializationAotContributions(beanFactory).applyTo(generationContext, codeGenerator);
    return codeGenerator.getClassName();
});
```

贡献点由 `AotServices` 统一发现：先读 classpath 下 `META-INF/spring/aot.factories`，再合并 `BeanFactory` 中已注册的同类型 Bean，按 `AnnotationAwareOrderComparator` 排序。两类 SPIs 各管一层：

- `BeanFactoryInitializationAotProcessor`：面向整个 `BeanFactory` 贡献。内置实现包括 `BeanRegistrationsAotProcessor`（生成 Bean 注册类）、`RuntimeHintsBeanFactoryInitializationAotProcessor`（收集 `RuntimeHintsRegistrar`）、`ConfigurationClassPostProcessor`（ImportAware、PropertySource、`BeanRegistrar`）、`ReflectiveProcessorBeanFactoryInitializationAotProcessor`（扫描 `@Reflective`）。
- `BeanRegistrationAotProcessor`：面向**单个 `RegisteredBean`**，由 `BeanDefinitionMethodGeneratorFactory` 在生成每个 Bean 定义方法时调用；`ConfigurationClassPostProcessor` 用它在全注解 `@Configuration` 场景替换 CGLIB 代理注册逻辑，`HttpServiceProxyBeanRegistrationAotProcessor` 等用它改写特定 Bean 的定义代码。`BeanRegistrationExcludeFilter` 可以把不需要 AOT 处理的 Bean 排除。

`BeanRegistrationsAotContribution`（由内置的 `BeanRegistrationsAotProcessor` 产出）最终生成 `BeanFactoryRegistrations` 类，向初始化器加入两个方法引用：`registerBeanDefinitions` 与 `registerAliases`。它还对注册数量做了切片限制：

- 每 5000 个 Bean 注册拆到单独一个生成类（`MAX_REGISTRATIONS_PER_FILE`）；
- 每个生成文件内，每 1000 个注册拆到一个切片方法（`MAX_REGISTRATIONS_PER_METHOD`），避免单个方法或类的字节码超限。

### Generated Code Layout

以主类 `com.example.Demo` 为例，生成的类名采用 `主类__特性名` 约定（`NameGenerator` 用 `__` 作为分隔符）；按 Bean 类聚合的生成类落在各目标类同一包下：

| 生成类 | 作用 |
| :--- | :--- |
| `Demo__ApplicationContextInitializer` | 实现 `ApplicationContextInitializer<GenericApplicationContext>`，是 AOT 恢复上下文的入口（以主类为命名目标） |
| `Demo__BeanFactoryRegistrations` | 提供 `registerBeanDefinitions` / `registerAliases`，批量恢复 Bean 定义与别名（以主类为命名目标） |
| `OrderService__BeanDefinitions` | 按顶层 Bean 类聚合生成的 Bean 定义方法（`@Bean` 工厂方法、构造器调用、属性值赋值）；示例中该 Bean 类为 `OrderService` |
| `MyService__Autowiring` / `MyService__ResourceAutowiring` | 可选：`@Autowired` / `@Resource` 注入点在 AOT 下的解析逻辑，以目标 Bean 类为命名目标 |

`ApplicationContextInitializationCodeGenerator` 生成的 `initialize` 方法骨架如下（结构示意，实际类名与方法顺序依应用 Bean 而定）：

```java
public class Demo__ApplicationContextInitializer
        implements ApplicationContextInitializer<GenericApplicationContext> {

    @Override
    public void initialize(GenericApplicationContext applicationContext) {
        DefaultListableBeanFactory beanFactory = applicationContext.getDefaultListableBeanFactory();
        beanFactory.setAutowireCandidateResolver(new ContextAnnotationAutowireCandidateResolver());
        beanFactory.setDependencyComparator(AnnotationAwareOrderComparator.INSTANCE);
        // 构建期激活过非默认 profile 时，逐个 addActiveProfile(...)
        applicationContext.getEnvironment().addActiveProfile("prod");
        // 后续调用各 contribution 注册的初始化方法：
        // registerBeanDefinitions(beanFactory)、registerAliases(beanFactory)、
        // beanFactoryInitialization.initialize(beanFactory) 等
    }
}
```

注意它并没有把整个应用“编译死”：生成类只是把 BeanDefinition 的注册、别名、代理类和初始化顺序固化成显式 Java 调用，Bean 实例本身仍由 `DefaultListableBeanFactory` 在运行期创建和管理。

<div style="text-align: center;">

![AOT 生成物、初始化器与 Boot 运行期加载路径](img/aot-generated-artifacts-runtime.svg)

</div>

<p style="text-align: center;">图 2. AOT 生成物、初始化器与 Boot 运行期加载路径：上半部是 Boot 如何通过 main 加 hook 拿到 GenericApplicationContext，中部是贡献层与生成类/资源的对应关系，下半部是 AotDetector 命中后生成初始化器的装配与启动分支。</p>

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

因此元数据最终写到 `META-INF/native-image/<groupId>/<artifactId>/reachability-metadata.json`。同目录下的 `native-image.properties` 不是由 writer 写的，而是 `ContextAotProcessor.writeNativeImageProperties` 单独生成，默认内容是主类与禁止回退：

```properties
Args = -H:Class=com.example.Demo \
--no-fallback
```

7.1.1 的 `RuntimeHintsWriter` 把五类 `RuntimeHints` **归并**为 JSON 的三组顶层字段：

| JSON 字段 | 来自 `RuntimeHints` | 说明 |
| :--- | :--- | :--- |
| `reflection` | `reflection()`、`proxies()`、`serialization()` | `TypeHint`、`LambdaHint`、JDK 代理提示都归入这里；JDK 代理写成 `"type": { "proxy": [...] }` |
| `jni` | `jni()` | JNI 访问到的类型与方法 |
| `resources` | `resources()` | 资源 glob 与 resource bundle（`"glob"` / `"bundle"`） |

`SerializationHints` 自 7.0.6 起标为废弃（`forRemoval = true`），优先用 `ReflectionHints.registerJavaSerialization(Class)` 在类型 hint 上标 `serializable`；旧的 `hints.serialization()` 仍会被归并进 `reflection`。空分组不会写出；带 `onReachableType` 的条件 hint 会多出 `"condition": { "typeReached": "..." }`。一个最小产物示意：

```json
{
  "comment": "Spring Framework 7.1.1",
  "reflection": [
    { "type": "com.example.OrderDto", "allDeclaredConstructors": true, "allPublicMethods": true },
    { "type": { "proxy": [ "com.example.OrderService" ] } }
  ],
  "resources": [
    { "glob": "my/config/*.json" }
  ]
}
```

### Runtime Startup Path

AOT 构建完成后，运行期的切换点是 `AotDetector.useGeneratedArtifacts()`：在 native image 中 `NativeDetector.inNativeImage(...)` 直接为 true；在普通 JVM 上则读取 Spring 属性 `spring.aot.enabled`（系统属性或 `SpringProperties` 均可）。Boot 4.2.1 的 `SpringApplication.prepareContext` 在应用初始化器之前插入生成初始化器：

```java
// SpringApplication#addAotGeneratedInitializerIfNecessary（4.2.1 摘录）
if (AotDetector.useGeneratedArtifacts()) {
    // 生成初始化器类名固定为：主类全限定名 + "__ApplicationContextInitializer"
    String initializerClassName = this.mainApplicationClass.getName() + "__ApplicationContextInitializer";
    if (!ClassUtils.isPresent(initializerClassName, getClassLoader())) {
        throw new AotInitializerNotFoundException(this.mainApplicationClass, initializerClassName);
    }
    aotInitializers.add(AotApplicationContextInitializer.forInitializerClasses(initializerClassName));
}
```

同一个 `prepareContext` 里后续还有关键一行：当 `AotDetector.useGeneratedArtifacts()` 为 true 时，**跳过 `load(context, sources)`**，不再扫描 `@SpringBootApplication` 主类及其配置；随后 `applyInitializers(context)` 执行 `Demo__ApplicationContextInitializer.initialize(...)`，把 BeanDefinition、别名与 active profile 一次性恢复进 `BeanFactory`，`refresh()` 时直接进入单例初始化。若生成初始化器缺失，启动会立刻抛 `AotInitializerNotFoundException`，而不是悄悄退回普通扫描路径。

> [!NOTE]
> 同一份 jar 想在 JVM 上切到 AOT 路径，需要显式传 `-Dspring.aot.enabled=true`（或通过 `SpringProperties` 设置）；没有设置时 Boot 仍走常规 `refresh()` 的扫描装配，生成类不会被加载。若开了 `spring.aot.enabled` 却没有生成产物，则启动失败——这正是“不要静默回退”的设计意图。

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

| 入口 | 用途 | 写盘去向 |
| :--- | :--- | :--- |
| `hints.reflection()` | 哪些类 / 构造器 / 方法 / 字段 / lambda 需要反射可见（`ReflectionHints.registerType` 等） | `reflection` |
| `hints.resources()` | 哪些 classpath 资源（配置文件、模板、`META-INF` 下文件）与 resource bundle 要打进二进制 | `resources` |
| `hints.proxies()` | JDK 动态代理接口（`registerJdkProxy`） | `reflection`（以 `"type": {"proxy": [...]}` 表示） |
| `hints.jni()` | JNI 访问到的类型与方法 | `jni` |
| `hints.serialization()` | Java 序列化涉及的类；**7.0.6 起已废弃**，改用 `hints.reflection().registerJavaSerialization(Class)` | `reflection`（标 `serializable`） |

Spring 在自动配置、MVC 参数与返回值、Jackson 数据绑定、JPA 实体、Security、WebSocket 等处会自动贡献大量 hint；第三方库或自定义反射则需要自己补。`RuntimeHints` 本身只描述“需要什么”，具体写盘由 `RuntimeHintsWriter` 按上表归并，因此排查 `reachability-metadata.json` 时不要找单独的 `proxies` / `serialization` 顶层数组。

### RuntimeHintsRegistrar

当默认推断覆盖不到自定义反射时，实现 `RuntimeHintsRegistrar`。注册方式有两种：应用内用 `@ImportRuntimeHints` 标注配置类或 `@Bean` 方法；依赖库则把实现类写到 `META-INF/spring/aot.factories` 的 `org.springframework.aot.hint.RuntimeHintsRegistrar` 键下，`RuntimeHintsBeanFactoryInitializationAotProcessor` 会在 AOT 阶段通过 `AotServices` 一并加载：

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

`@RegisterReflectionForBinding` 位于 `org.springframework.aot.hint.annotation`，为指定类型及其构造器、字段、属性、record 组件注册反射 hint，并**递归处理属性与 record 组件上传递用到的类型**；标注在类型上且不写目标类型时，默认注册该类型自身（`@Component @RegisterReflectionForBinding class MyBean`），标注在方法上则至少要给一个目标类。它只负责反射 hint，资源与代理仍需 `RuntimeHintsRegistrar` 或 `@RegisterReflection`。

### RegisterReflection and Reflective

需要精确控制成员类别，或有多个目标类时，用 `@RegisterReflection`（6.2 起提供）：

```java
@Configuration
@RegisterReflection(classes = CustomerEntry.class, memberCategories = MemberCategory.PUBLIC_FIELDS)
class MyConfig {
}

@Component
@RegisterReflection(memberCategories = MemberCategory.INVOKE_PUBLIC_METHODS)
class MyComponent {
}
```

`classes` / `classNames` 指定目标类型（两者可合并），`memberCategories` 控制开放哪些成员。`@RegisterReflection` 本身用 `@Reflective(RegisterReflectionReflectiveProcessor.class)` 元注解实现，而 `@Reflective` 是更底层的扩展点：标注在类、构造器、字段或方法上时，默认的 `SimpleReflectiveProcessor` 按元素类型注册基础 hint（类用 `registerType`，构造器/方法用 `ExecutableMode.INVOKE`），也可以传自定义 `ReflectiveProcessor`：

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
@Reflective(MyReflectiveProcessor.class)
public @interface MyCustomReflective {
}
```

`ReflectiveProcessorBeanFactoryInitializationAotProcessor` 会扫描所有已注册 Bean 类上的 `@Reflective`（含元注解与接口层次）；如果目标类不是 Bean，需要在一个配置类上加 `@ReflectiveScan("com.example.model")` 扩大扫描包。注意这里的“扫描”只发生在构建期 AOT 阶段，不会把扫描本身带进运行期。

### BindingReflectionHintsRegistrar

Spring 内部还有 `BindingReflectionHintsRegistrar`，用于从 `@Controller` 方法签名、`@ConfigurationProperties`、`@JsonMixin` 等位置推断绑定用到的类型并批量注册反射 hint。这也是为什么“普通 Controller + DTO”在 native image 下往往不需要手写 hint，而通过泛型、动态类名、反射拼装出来的类型仍需显式声明。

### Testing Hints with RuntimeHintsPredicates

补了 hint 不等于写对了，Spring 提供 `RuntimeHintsPredicates` 在普通 JUnit 测试里断言（不依赖 GraalVM）：

```java
RuntimeHints hints = new RuntimeHints();
new MyHints().registerHints(hints, getClass().getClassLoader());

assertThat(RuntimeHintsPredicates.reflection()
        .onType(MyDto.class)
        .withMemberCategory(MemberCategory.INVOKE_DECLARED_CONSTRUCTORS))
    .accepts(hints);
```

`RuntimeHintsPredicates` 覆盖 `reflection()`、`resource()`、`proxies()` 与已废弃的 `serialization()`。这类测试跑得快，适合把第三方库的 hint 贡献纳入持续集成；真正验证 native 行为仍需 nativeTest / native 镜像测试。

## Constraints

使用 AOT / Native 时需要接受的主要约束：

- **条件装配在构建期求值**：`@Conditional`、`@ConditionalOnClass`、`@ConditionalOnBean` 等以 AOT 处理时的 classpath 与上下文为准固化；构建时依赖缺失的分支不会在运行期“复活”。
- **Profile**：构建时未激活的 profile 不会在运行期动态增加 Bean / 自动配置；需要按环境切换部署形态时，应对目标 profile 分别执行 AOT 构建，或拆成独立部署产物。
- **去掉运行时动态性**：运行时动态注册 Bean、动态生成新字节码（运行期 CGLIB / ASM）、动态脚本、依赖动态类名的反射等可能不兼容；需要显式提供 hint 或改用静态注册。
- **反射失败更早暴露**：native image 在构建期做可达性分析，`ClassNotFoundException`、缺少构造器等通常直接表现为构建失败；这比运行期才报错更“左移”，但需要补齐 hint 才能通过。
- **JVM 与 native 行为差异**：通过 `RuntimeHints` / `@RegisterReflectionForBinding` 补齐后，应同时在 JVM 与 native 环境跑集成测试；只在 JVM 上验证 AOT 通过不代表 native image 可用。

## Testing and AOT

- `@SpringBootTest` 在 native 镜像下也能跑（`nativeTest` 任务），但测试本身也被编译进镜像，启动极快，适合做“上下文能否成功加载”的 smoke test（经典的 `ContextLoads` 测试）。测试里的动态 Bean / 反射同样需要 hint，否则上下文起不来。
- Boot 构建插件为**测试**单独提供 `process-test-aot` 目标（Gradle 为 `bootProcessTestAot`），产物输出到 `target/spring-aot-test/`，与主代码的 `process-aot` 分开；它用于提前验证测试上下文在 AOT 模式下能否装配成功，不能指望 `process-aot` 顺带完成测试处理。
- 排查“JVM 正常、native 失败”时，先确认失败类型：缺失反射 / 资源 / 代理元数据，还是使用了 native 不支持的动态特性（如运行期生成字节码的库）。

## Custom AOT Contributor

除了 `RuntimeHintsRegistrar`，还可以深入 Bean 定义层贡献代码：

- `BeanFactoryInitializationAotProcessor`：在 BeanFactory 整体初始化阶段贡献逻辑（注册额外 BeanDefinition、生成初始化代码）；内置的 `BeanRegistrationsAotProcessor` 就是用它生成整批 Bean 注册类；
- `BeanRegistrationAotProcessor`：针对**单个 `RegisteredBean`** 贡献 AOT 代码，由 `BeanDefinitionMethodGeneratorFactory` 在生成每个 Bean 定义方法时调用；例如 `ConfigurationClassPostProcessor` 用它为全注解 `@Configuration` 定制代理注册，HTTP Interface 用它生成代理实现。它并不直接“替代 new Bean”，而是通过 `BeanRegistrationAotContribution` 定制 `BeanRegistrationCodeFragments`；
- 对应贡献结果是 `BeanFactoryInitializationAotContribution` 与 `BeanRegistrationAotContribution`，由 `ApplicationContextAotGenerator` 汇总生成源码；`BeanRegistrationExcludeFilter` 可跳过不需要处理的 Bean。

这些扩展点通过 `META-INF/spring/aot.factories` 注册，由 `AotServices.factoriesAndBeans(beanFactory)` 同时从 `aot.factories` 和容器内已注册的 Bean 中读取（见 [SPI](/docs/CS/Framework/Spring/SPI.md)）；框架内部自动配置（JPA、WebSocket、HTTP Interface、各 starter）就是这样在构建期贡献代码与 hint 的。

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
# 仅执行主代码 AOT 处理（产物在 target/spring-aot），仍以普通 JVM 运行
mvn -Pnative spring-boot:process-aot

# 处理测试上下文（产物在 target/spring-aot-test）
mvn -Pnative spring-boot:process-test-aot

# 借助 GraalVM native-maven-plugin 生成本地可执行文件
mvn -Pnative native:compile

# 或构建原生容器镜像（内部完成 AOT + native-image）
mvn -Pnative spring-boot:build-image
```

Gradle 对应 `bootProcessAot` / `bootProcessTestAot` / `nativeCompile` 任务。主代码与测试的 AOT 产物分别落在 `target/spring-aot/main/` 与 `target/spring-aot-test/`，排查生成内容时不要看错目录。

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

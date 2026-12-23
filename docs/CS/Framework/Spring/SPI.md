## Introduction

“Spring SPI”在代码里通常指三套相似但用途不同的机制，混在一起讲最容易出错：

| 机制 | 清单位置 | 读取者 | 主要用途 |
| :-- | :-- | :-- | :-- |
| JDK SPI | `META-INF/services/<接口全限定名>` | `java.util.ServiceLoader` | JDK 标准服务发现，按迭代懒加载，无 Spring 条件与排序 |
| Spring Framework 工厂加载 | `META-INF/spring.factories`（Properties 格式） | `SpringFactoriesLoader` | Framework / Boot 的通用扩展点：`ApplicationContextInitializer`、`ApplicationListener`、`EnvironmentPostProcessor`、`FailureAnalyzer`、`PropertySourceLoader` 等 |
| Boot 自动配置导入 | `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（一行一个类） | `ImportCandidates` + `AutoConfigurationImportSelector` | 只承载自动配置类；条件过滤、排除、前后排序后导入容器 |

关键边界：**Boot 3.0 起，自动配置不再从 `spring.factories` 读取**。`spring.factories` 并没有消失，它仍用于注册扩展点；只是自动配置的登记职责迁移到了 `.imports`。Boot 4 又把单体 `spring-boot-autoconfigure` 按技术拆成多个模块，每个模块各自携带 `.imports`，由 starter 聚合。

> 源码基线：`spring-core` **7.1.1** 与 `spring-boot-autoconfigure` / `spring-boot` **4.0.6** 官方源码；Boot 当前基线为 4.2.1；本页 Boot 源码片段与实现细节以本机可核对的 4.0.6 源码为例，包名迁移按 Boot 4 口径说明。为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![Spring SPI 的两条加载通道](img/spi-loading-pipeline.svg)

</div>

<p style="text-align: center;">图 1. Spring SPI 的两条加载通道：左列 SpringFactoriesLoader 读取 spring.factories 并实例化扩展点；右列 ImportCandidates 与 AutoConfigurationImportSelector 读取 .imports、去重、排除、条件过滤和拓扑排序后导入自动配置。</p>

## SpringFactoriesLoader

`SpringFactoriesLoader` 位于 `org.springframework.core.io.support`，是 Framework 内部通用工厂加载器（`@since 3.2`）。它解决的问题是：**给定一个接口/抽象类类型，从类路径上所有 jar 的 `META-INF/spring.factories` 中收集实现类名，实例化并按顺序排序**。

### File Format

```properties
example.MyService=example.MyServiceImpl1,example.MyServiceImpl2
org.springframework.context.ApplicationListener=com.example.project.MyListener
```

- 文件为 `java.util.Properties` 格式，key 是接口/抽象类全限定名，value 是逗号分隔的实现类全限定名；
- 一个类路径上可以有多个同名 `spring.factories`，读取时按 `ClassLoader#getResources` 顺序遍历并合并；
- 同一个工厂类型下重复出现的实现类名会被去重。

### Loading Pipeline

7.1.1 的资源读取与合并逻辑如下（`SpringFactoriesLoader.java`）：

```java
	protected static Map<String, List<String>> loadFactoriesResource(ClassLoader classLoader, String resourceLocation) {
		Map<String, List<String>> result = new LinkedHashMap<>();
		try {
			Enumeration<URL> urls = classLoader.getResources(resourceLocation);
			while (urls.hasMoreElements()) {
				UrlResource resource = new UrlResource(urls.nextElement());
				Properties properties = PropertiesLoaderUtils.loadProperties(resource);
				properties.forEach((name, value) -> {
					String[] factoryImplementationNames = StringUtils.commaDelimitedListToStringArray((String) value);
					List<String> implementations = result.computeIfAbsent(((String) name).trim(),
							key -> new ArrayList<>(factoryImplementationNames.length));
					Arrays.stream(factoryImplementationNames).map(String::trim).forEach(implementations::add);
				});
			}
			result.replaceAll(SpringFactoriesLoader::toDistinctUnmodifiableList);
		}
		catch (IOException ex) {
			throw new IllegalArgumentException("Unable to load factories from location [" + resourceLocation + "]", ex);
		}
		return Collections.unmodifiableMap(result);
	}
```

加载结果按 `ClassLoader` + `resourceLocation` 缓存在静态 `cache` 中（`ConcurrentReferenceHashMap`），后续调用直接复用合并后的映射。`load(...)` 的核心循环是实例化、失败处理与排序（`SpringFactoriesLoader.java`）：

```java
	public <T> List<T> load(Class<T> factoryType, @Nullable ArgumentResolver argumentResolver,
			@Nullable FailureHandler failureHandler) {

		Assert.notNull(factoryType, "'factoryType' must not be null");
		List<String> implementationNames = loadFactoryNames(factoryType);
		logger.trace(LogMessage.format("Loaded [%s] names: %s", factoryType.getName(), implementationNames));
		List<T> result = new ArrayList<>(implementationNames.size());
		FailureHandler failureHandlerToUse = (failureHandler != null) ? failureHandler : THROWING_FAILURE_HANDLER;
		for (String implementationName : implementationNames) {
			T factory = instantiateFactory(implementationName, factoryType, argumentResolver, failureHandlerToUse);
			if (factory != null) {
				result.add(factory);
			}
		}
		AnnotationAwareOrderComparator.sort(result);
		return result;
	}
```

由此可以看清几个容易忽略的事实：

- **构造器要求**：实现类必须有一个可解析的构造器——Kotlin 主构造器、唯一的 public 构造器、唯一的声明构造器，或默认无参构造器。带参数的构造器需要提供 `ArgumentResolver` 按参数类型解析实参。
- **失败处理可定制**：默认 `FailureHandler.throwing()` 直接抛 `IllegalArgumentException`；也可以传自定义 `FailureHandler` 跳过不可用实现（Boot 会按需使用类似策略容忍可选依赖缺失）。
- **排序**：结果按 `AnnotationAwareOrderComparator` 排序，因此实现类可以实现 `Ordered` 或标注 `@Order`；没有顺序声明的实现保持发现顺序。
- **重复类只实例化一次**：合并阶段已 `distinct()`；同一实现类名在多个 jar 中重复出现不会产生多个实例。

### Public API and Custom Locations

7.1.1 的推荐用法是实例 API：

```java
// 默认 META-INF/spring.factories
List<MyExtension> extensions = SpringFactoriesLoader
        .forDefaultResourceLocation(classLoader)
        .load(MyExtension.class);

// 自定义清单位置，例如 AOT 的 META-INF/spring/aot.factories
List<MyAotService> services = SpringFactoriesLoader
        .forResourceLocation("META-INF/spring/aot.factories", classLoader)
        .load(MyAotService.class);
```

- `loadFactories(Class<T>, ClassLoader)` 是旧静态入口，内部转调 `forDefaultResourceLocation(classLoader).load(factoryType)`；
- `loadFactoryNames(Class<?>, ClassLoader)` 自 6.0 起 `@Deprecated`，新代码用实例 `load(...)` 完成发现与实例化；如果确实只需要类名，可直接读取清单文件或使用 `forResourceLocation(...)` 后自行处理；
- `forResourceLocation` 让框架可以在其他清单文件上复用同一套加载、缓存与排序逻辑；例如 `spring-beans` 的 `AotServices` 就通过 `SpringFactoriesLoader.forResourceLocation("META-INF/spring/aot.factories", classLoader)` 读取 AOT 服务清单，供 native image 构建期使用。

## Which Extension Points Use spring.factories

在 Framework 与 Boot 中，`spring.factories` 仍登记以下类型的扩展点（按接口全限定名作为 key）：

| 扩展点接口 | 作用 |
| :-- | :-- |
| `org.springframework.context.ApplicationContextInitializer` | 刷新前定制 `ConfigurableApplicationContext`（Boot 启动早期回调） |
| `org.springframework.context.ApplicationListener` | 监听 Boot 生命周期事件；适合在容器创建前就生效的监听器 |
| `org.springframework.boot.env.EnvironmentPostProcessor` | 在 Environment 准备阶段追加/修改 PropertySource |
| `org.springframework.boot.diagnostics.FailureAnalyzer` | 启动失败时把异常转换为更友好的诊断信息 |
| `org.springframework.boot.env.PropertySourceLoader` | 扩展配置格式（如 YAML、properties 之外的自定义格式） |
| `org.springframework.core.io.support.SpringFactoriesLoader` 对应的各类 Framework 内部 SPI | 例如 `org.springframework.context.annotation.ImportSelector` 等框架扩展点 |

> [!NOTE]
> `ApplicationListener` 放在 `spring.factories` 里是正确用法：它用于在 ApplicationContext 创建前就注册监听器。重复提醒：自动配置不放这里。

## Boot Auto-Configuration Imports

### Manifest File

路径为：

```
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

内容一行一个自动配置类全限定名，支持 `#` 注释与空行，UTF-8 读取：

```
# libx starter auto-configurations
com.mycorp.libx.autoconfigure.LibXAutoConfiguration
com.mycorp.libx.autoconfigure.LibXWebAutoConfiguration
```

`ImportCandidates.load(annotation, classLoader)` 的实现会拼接 `META-INF/spring/<注解全限定名>.imports`，遍历所有 URL、逐行读取、去注释与去空白，按发现顺序汇总成不可变列表：

```java
	public static ImportCandidates load(Class<?> annotation, @Nullable ClassLoader classLoader) {
		Assert.notNull(annotation, "'annotation' must not be null");
		ClassLoader classLoaderToUse = decideClassloader(classLoader);
		String location = String.format(LOCATION, annotation.getName());
		Enumeration<URL> urls = findUrlsInClasspath(classLoaderToUse, location);
		List<String> importCandidates = new ArrayList<>();
		while (urls.hasMoreElements()) {
			URL url = urls.nextElement();
			importCandidates.addAll(readCandidateConfigurations(url));
		}
		return new ImportCandidates(importCandidates);
	}
```

两条容易忽略的规则：

- 内部类用 `$` 分隔（`com.example.Outer$NestedAutoConfiguration`）；
- 自动配置类**只能**通过 `.imports` 被加载，必须放在独立包空间，**不要**成为组件扫描的目标。Boot 的 `AutoConfigurationExcludeFilter` 会把自动配置类从 `@SpringBootApplication` 的扫描结果中剔除——它同时检查 `@AutoConfiguration` 注解与 `ImportCandidates` 读到的名单。

### Replacement Mapping After Renaming

自动配置类改包名或类名后，旧类名可能仍出现在使用方的 `exclude`、`@AutoConfigureBefore` / `@AutoConfigureAfter` 中，甚至旧配置本身。为此 Boot 4 支持替换映射文件：

```
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.replacements
com.mycorp.libx.autoconfigure.LibXAutoConfiguration=com.mycorp.libx.autoconfigure.core.LibXAutoConfiguration
```

`AutoConfigurationReplacements` 的约定：

- 位置为 `META-INF/spring/<注解全限定名>.replacements`；
- Properties 格式，key 是旧自动配置类名，value 是新类名；
- 通过 `classLoader.getResources(location)` 加载所有 jar 中的映射并合并；
- 在 `AutoConfigurationImportSelector.getExclusions` 中对排除名单做 `replaceAll`，并在 before/after 的类名解析中使用；
- `.imports` 文件本身只列新类，不要把新旧类都写进去。

### Loading Pipeline

`@SpringBootApplication` 上的 `@EnableAutoConfiguration` 通过 `@Import` 引入 `AutoConfigurationImportSelector`。它实现 `DeferredImportSelector`，导入时机推迟到用户自定义 `@Configuration` 全部处理完之后，因此“用户显式声明的 Bean 优先于自动配置”——自动配置类里的 `@ConditionalOnMissingBean` 此时能看到用户 Bean 并退让。

Boot 4.0.6 的候选收集与过滤流程（`AutoConfigurationImportSelector.java`）：

```java
	@Override
	public String[] selectImports(AnnotationMetadata annotationMetadata) {
		if (!isEnabled(annotationMetadata)) {
			return NO_IMPORTS;
		}
		AutoConfigurationEntry autoConfigurationEntry = getAutoConfigurationEntry(annotationMetadata);
		return StringUtils.toStringArray(autoConfigurationEntry.getConfigurations());
	}

	protected AutoConfigurationEntry getAutoConfigurationEntry(AnnotationMetadata annotationMetadata) {
		if (!isEnabled(annotationMetadata)) {
			return EMPTY_ENTRY;
		}
		AnnotationAttributes attributes = getAttributes(annotationMetadata);
		List<String> configurations = getCandidateConfigurations(annotationMetadata, attributes);
		configurations = removeDuplicates(configurations);
		Set<String> exclusions = getExclusions(annotationMetadata, attributes);
		checkExcludedClasses(configurations, exclusions);
		configurations.removeAll(exclusions);
		configurations = getConfigurationClassFilter().filter(configurations);
		fireAutoConfigurationImportEvents(configurations, exclusions);
		return new AutoConfigurationEntry(configurations, exclusions);
	}

	protected List<String> getCandidateConfigurations(AnnotationMetadata metadata,
			@Nullable AnnotationAttributes attributes) {
		ImportCandidates importCandidates = ImportCandidates.load(this.autoConfigurationAnnotation,
				getBeanClassLoader());
		List<String> configurations = importCandidates.getCandidates();
		Assert.state(!CollectionUtils.isEmpty(configurations),
				"No auto configuration classes found in " + "META-INF/spring/"
						+ this.autoConfigurationAnnotation.getName() + ".imports. If you "
						+ "are using a custom packaging, make sure that file is correct.");
		return configurations;
	}
```

管线上的每一步：

1. **候选收集**：`ImportCandidates.load(...)` 通过 `classLoader.getResources` 汇总类路径（含所有模块 jar）上的 `.imports` 文件；底层资源查找语义与 `classpath*:` 一致，见 [Resource](/docs/CS/Framework/Spring/Resource.md)。
2. **去重**：`removeDuplicates(configurations)` 去掉重复类名，保持首次出现顺序。
3. **排除**：`getExclusions()` 读取注解的 `exclude` / `excludeName` 与 `spring.autoconfigure.exclude` 属性，先做 `AutoConfigurationReplacements` 替换；随后 `checkExcludedClasses` 校验被排除类确实在候选里且类存在，否则启动报错，避免“排了个寂寞”。
4. **前置过滤**：`getConfigurationClassFilter().filter(configurations)` 先由 `AutoConfigurationImportFilter` 基于 `AutoConfigurationMetadata` 做批量廉价过滤（例如 `@ConditionalOnClass` 的快速匹配），不通过的直接剔除。
5. **完整条件评估**：剩余的自动配置类由配置类解析器读取字节码并评估 `@ConditionalOnClass`、`@ConditionalOnMissingBean`、`@ConditionalOnProperty`、`@ConditionalOnWebApplication` 等条件。
6. **排序与导入**：按类名排序保证确定性，再应用 `@AutoConfigureOrder` / `@AutoConfiguration(before=..., after=...)` 的拓扑顺序；存在环时启动报错。最终候选作为 `@Import` 的类进入容器。

AutoConfigurationImportSelector 是 `DeferredImportSelector`，所以整个自动配置组在用户配置之后处理；它自身还实现了 `getExclusionFilter`，让配置类解析阶段可以跳过已被条件过滤掉的候选。

## Write an Auto-Configuration

```java
@AutoConfiguration(after = RedisAutoConfiguration.class)          // 顺序
@ConditionalOnClass(RedisConnectionFactory.class)                 // 依赖库存在
@ConditionalOnProperty(prefix = "libx", name = "enabled", matchIfMissing = true)
@EnableConfigurationProperties(LibXProperties.class)              // 绑定配置
public class LibXAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    LibXTemplate libXTemplate(RedisConnectionFactory factory, LibXProperties props) {
        return new LibXTemplate(factory, props.getTimeout());
    }
}
```

`@AutoConfiguration` 本身被 `@Configuration(proxyBeanMethods = false)` 元注解标记（并组合 `@AutoConfigureBefore` / `@AutoConfigureAfter`），语义上等价于 `@Configuration(proxyBeanMethods = false)`，但额外表达了“这是自动配置、只能从 `.imports` 加载”。

### Conditional Annotations

| 类别 | 注解 | 判定依据 |
| :-- | :-- | :-- |
| 类条件 | `@ConditionalOnClass` / `@ConditionalOnMissingClass` | 类路径上是否存在某个类；用 ASM 读注解元数据，不真正加载该类，因此可以安全引用“可能不存在”的类 |
| Bean 条件 | `@ConditionalOnBean` / `@ConditionalOnMissingBean` / `@ConditionalOnSingleCandidate` | 容器中是否已有某类型 Bean |
| 属性条件 | `@ConditionalOnProperty` | 配置属性是否匹配；`matchIfMissing` 决定未配置时是否匹配 |
| 资源条件 | `@ConditionalOnResource` | 指定资源是否存在 |
| Web 条件 | `@ConditionalOnWebApplication` / `@ConditionalOnNotWebApplication` | 是否 Web 应用及其类型 |
| 表达式 | `@ConditionalOnExpression` | SpEL 求值，见 [SpEL](/docs/CS/Framework/Spring/SpEL.md) |
| 环境 | `@ConditionalOnJava` / `@ConditionalOnCloudPlatform` / `@ConditionalOnWarDeployment` | JDK 版本 / 云平台 / 部署形态 |
| 组合 | `AnyNestedCondition` / `AllNestedConditions` / `NoneNestedConditions` | 组合“任一 / 全部 / 都不” |

> [!WARNING]
> `@ConditionalOnClass` 用在 **`@Bean` 方法**上不可靠：条件生效前 JVM 已经加载了方法返回类型，类不存在会直接抛 `NoClassDefFoundError` 而不是“跳过”。需要隔离时，把该 Bean 拆到独立 `@Configuration` 类里，用类级条件保护它。另一个常见约定：自动配置类**不应开启组件扫描**，需要额外组件就用显式 `@Import`。

## Troubleshooting: Conditional Evaluation Report

自动配置没生效时，不要靠猜，先看报告：

```bash
java -jar app.jar --debug        # 或 application.properties 里 debug=true
```

启动时打印的 `CONDITIONS EVALUATION REPORT` 分四段：**Positive matches**（已生效）、**Negative matches**（未生效并写明失败条件）、**Exclusions**（被排除）、**Unconditional classes**（无条件自动配置）。

运行中的实例可通过 Actuator 的 `conditions` 端点读同一份报告（默认不暴露，见 [Actuator](/docs/CS/Framework/Spring_Boot/actuator.md)）。典型失败原因：

- starter 或依赖缺失，或被限定为 `test` / `provided` 作用域；
- 版本冲突导致类不在类路径；
- 用户自定义 Bean 让 `@ConditionalOnMissingBean` 主动退让（预期行为）；
- 被 `spring.autoconfigure.exclude` 排除；
- `spring.autoconfigure.exclude` 里写了 Boot 4 迁移前的旧包名，类名静默失效——用编译报错或 `/actuator/conditions` 核对。

## Test Auto-Configuration

用 `ApplicationContextRunner`（Web 场景用 `WebApplicationContextRunner` / `ReactiveWebApplicationContextRunner`）构造受控上下文：

```java
class LibXAutoConfigurationTests {

    private final ApplicationContextRunner runner = new ApplicationContextRunner()
            .withConfiguration(AutoConfigurations.of(LibXAutoConfiguration.class));

    @Test
    void backsOffWhenUserBeanPresent() {
        runner.withUserConfiguration(UserConfig.class)
              .run(context -> assertThat(context).hasSingleBean(LibXTemplate.class));
    }

    @Test
    void disabledByProperty() {
        runner.withPropertyValues("libx.enabled=false")
              .run(context -> assertThat(context).doesNotHaveBean(LibXTemplate.class));
    }

    @Test
    void skippedWhenLibraryMissing() {
        runner.withClassLoader(new FilteredClassLoader(RedisConnectionFactory.class))
              .run(context -> assertThat(context).doesNotHaveBean(LibXTemplate.class));
    }

    @Configuration(proxyBeanMethods = false)
    static class UserConfig {
        @Bean LibXTemplate myTemplate() { return new LibXTemplate(null, 0); }
    }
}
```

`AutoConfigurations.of(...)` 会按 Boot 真实的排序规则注册这些类，而不是绕过排序。还需要两个补充测试：

```java
@Test
void registeredInImportsFile() {
    assertThat(ImportCandidates.load(AutoConfiguration.class, getClass().getClassLoader())
            .getCandidates()).contains(LibXAutoConfiguration.class.getName());
}
```

> [!WARNING]
> **Runner 通过 ≠ 自动配置能被发现**。Runner 是“指名道姓告诉它测哪个类”，无法证明 Boot 会找到这个类。最常见的漏网之鱼是：类写好了、注解齐全、Runner 测试全绿，但**忘了写进 `.imports` 文件**——消费方应用里完全不生效，而作者自己的应用因为组件扫描反而可能“看起来能用”。上面的清单断言测试就是用来堵这个漏洞的。需要输出条件报告时，加一个 `ConditionEvaluationReportLoggingListener.forLogLevel(LogLevel.INFO)` 初始化器。

## AOT and Auto-Configuration

AOT（预编译）模式下，自动配置的条件评估被提前到**构建期**完成，能静态判定的分支直接固化，运行时不再扫描 `.imports`、不再做类路径探测；`spring-beans` 的 `AotServices` 通过 `META-INF/spring/aot.factories` 登记 AOT 可用的服务实现。收益是启动时间与原生镜像体积，代价是“运行时才出现的类路径变化”不再被感知。详见 [AOT](/docs/CS/Framework/Spring/AOT.md)。

## Differences from JDK SPI

| 维度 | JDK SPI（`ServiceLoader`） | SpringFactoriesLoader | Boot 自动配置 |
| :-- | :-- | :-- | :-- |
| 清单位置 | `META-INF/services/<接口全限定名>` | `META-INF/spring.factories` | `META-INF/spring/...AutoConfiguration.imports`（旧版 `spring.factories`） |
| 格式 | 一行一个实现类 | Properties K/V | 一行一个自动配置类 |
| 筛选能力 | 无 | 无（全部实例化） | 条件注解按需装配 |
| 排序能力 | 无 | `AnnotationAwareOrderComparator` | `Ordered` / `@AutoConfigureOrder` / before-after 拓扑 |
| 失败行为 | 单个实现报错影响整体 | 默认抛异常，可传 `FailureHandler` | 可随条件跳过，缺失依赖不报错 |
| 可见性 | 全类路径遍历 | 全类路径遍历 + 缓存 | 由 starter 决定引入哪些模块 |

JDK SPI 的用法见 [JDK SPI](/docs/CS/Java/JDK/Basic/SPI.md)。

## Common Pitfalls

| 陷阱 | 现象 | 处理 |
| :-- | :-- | :-- |
| 照抄旧教程写 `spring.factories` | Boot 3+ 自动配置完全不生效，且无任何报错 | 改用 `.imports` 文件 |
| 类没写进 `.imports` | 自己跑得通、别人跑不通；Runner 测试却全绿 | 加一个断言清单文件内容的测试 |
| 自动配置类被组件扫描到 | 行为不可控、条件失效 | 放独立包，用 `@AutoConfiguration` 而非普通 `@Configuration` |
| `@ConditionalOnClass` 标在 `@Bean` 方法上 | 类缺失时报 `NoClassDefFoundError` 而非跳过 | 拆到独立配置类做类级条件 |
| 忘记 `matchIfMissing` | 默认关闭导致“什么都不配就不生效” | 显式声明 `matchIfMissing = true` 表示默认开启 |
| before/after 声明成环 | 启动报循环依赖错误 | 用 `@AutoConfigureOrder` 解耦，而非互相声明 |
| Boot 4 改包名后仍写旧类名 | `exclude` / before / after 静默失效 | 更新包名；必要时补 `.replacements` 映射 |
| 在 `spring.factories` 里找不到 `SpringFactoriesLoader` 的新 API | 用了 6.0 起弃用的 `loadFactoryNames` | 改用 `forDefaultResourceLocation().load(...)` |

## Links

- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Boot 启动流程](/docs/CS/Framework/Spring_Boot/Start.md)
- [Spring Boot 测试](/docs/CS/Framework/Spring_Boot/Test.md)
- [IoC Container](/docs/CS/Framework/Spring/IoC.md)
- [Resource](/docs/CS/Framework/Spring/Resource.md)
- [AOT](/docs/CS/Framework/Spring/AOT.md)

## References

1. [Spring Boot Reference - Creating Your Own Auto-configuration](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)
2. [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
3. [Spring Framework 7.1 Javadoc - SpringFactoriesLoader](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/core/io/support/SpringFactoriesLoader.html)
4. [Modularizing Spring Boot](https://spring.io/blog/2025/10/28/modularizing-spring-boot)

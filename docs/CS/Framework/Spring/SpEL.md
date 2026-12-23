## Introduction

SpEL（Spring Expression Language）是 Spring Framework 的表达式语言，位于独立的 `spring-expression` 模块（核心 API 包 `org.springframework.expression`）。它**不依赖 Spring 容器，可以单独使用**；在框架内的价值，是让配置、注解和 Bean 定义具备运行时计算能力：`@Value("#{...}")`、`@Cacheable(key = "#user.id")`、`@PreAuthorize("hasRole('ADMIN')")`、`@EventListener(condition = "...")` 都由它求值。

SpEL 属于“运算层”，不是“配置层”。读源码前要先分清它和属性占位符是两套机制：

| 维度 | `#{ ... }` | `${ ... }` |
| :-- | :-- | :-- |
| 机制 | SpEL 表达式求值 | 属性占位符替换 |
| 处理者 | `SpelExpressionParser` + `EvaluationContext`；容器中由 `StandardBeanExpressionResolver` 驱动 | `PropertySourcesPlaceholderConfigurer` / `PropertyResolver` |
| 能力 | 运算、属性/方法调用、类型引用 `T()`、Bean 引用 `@bean` | 只能按键取值，可给默认值 |
| 生效时机 | Bean 定义解析 / Bean 创建阶段，由 `BeanExpressionResolver` 求值 | 更早，BeanDefinition 后处理阶段替换文本 |
| 典型位置 | `@Value("#{systemProperties['user.timezone']}")` | `@Value("${app.name}")` |

两者可以嵌套：`#{'${app.name}'}` 表示“先把 `${app.name}` 替换成字符串，再作为 SpEL 字面量”；反过来 `${#{...}}` 不成立，因为占位符解析发生得更早，看不到 SpEL 的求值结果。

> 源码基线：`spring-expression`、`spring-context`、`spring-beans` **7.1.1** 官方源码。正文片段均取自该版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![SpEL 解析、求值与编译管线](img/spel-evaluation-pipeline.svg)

</div>

<p style="text-align: center;">图 1. SpEL 解析、求值与编译管线：解析每次新建 SpelExpression；StandardEvaluationContext 与 SimpleEvaluationContext 决定能力边界；SpelExpression 按解释计数决定是否升级为字节码，配置对象再提供长度、操作数和嵌套深度护栏。</p>

## Core API

```java
ExpressionParser parser = new SpelExpressionParser();

Expression exp = parser.parseExpression("'Hello'.concat(' SpEL')");
String value = exp.getValue(String.class);          // Hello SpEL

// 带上下文：注册变量、Bean 解析器、方法解析器
StandardEvaluationContext context = new StandardEvaluationContext();
context.setVariable("user", new User(1L, "vito"));

Expression len = parser.parseExpression("#user.name.length()");
Integer nameLength = len.getValue(context, Integer.class);
```

核心抽象的分工：

| 类型 | 职责 |
|---|---|
| `ExpressionParser` / `SpelExpressionParser` | 解析入口；把字符串解析为 `Expression`（AST） |
| `Expression` / `SpelExpression` | 解析结果；提供 `getValue`、`getValueType`、`setValue`、`getValue(context, Class)`、`compileExpression()` |
| `EvaluationContext` | 求值环境；决定类型引用、Bean 引用、属性/方法分派、变量和类型转换 |
| `StandardEvaluationContext` | 完整实现，支持 `T()` 类型引用、构造器和 `@bean` 引用 |
| `SimpleEvaluationContext` | 受限实现，按需开启属性访问/方法调用，**不支持类型引用、构造器与 Bean 引用** |
| `SpelParserConfiguration` | 编译模式、自动扩容与各项安全上限；7.1 起推荐 builder 构造 |
| `SpelExpressionParser` 的外部缓存 | `StandardBeanExpressionResolver`、`CachedExpressionEvaluator` 等调用方自己缓存 `Expression` |

### Parser Does Not Cache Expressions

一个常见误解是“`SpelExpressionParser` 内部缓存已解析的 `Expression`”。7.1.1 的 `SpelExpressionParser.doParseExpression` 只有一行：每次都新建内部解析器和 `SpelExpression`：

```java
	protected SpelExpression doParseExpression(String expressionString, @Nullable ParserContext context) throws ParseException {
		return new InternalSpelExpressionParser(this.configuration).doParseExpression(expressionString, context);
	}
```

真正的缓存在调用方。以 Bean 表达式为例，`StandardBeanExpressionResolver` 维护 `expressionCache`（`ConcurrentHashMap<>(256)`），用 `computeIfAbsent` 复用解析结果；同时缓存 `BeanExpressionContext` 对应的 `StandardEvaluationContext`：

```java
	@Override
	public @Nullable Object evaluate(@Nullable String value, BeanExpressionContext beanExpressionContext) throws BeansException {
		if (!StringUtils.hasLength(value)) {
			return value;
		}
		try {
			Expression expr = this.expressionCache.computeIfAbsent(value, expression ->
					this.expressionParser.parseExpression(expression, this.beanExpressionParserContext));
			EvaluationContext evalContext = this.evaluationCache.computeIfAbsent(beanExpressionContext, bec -> {
					ConfigurableBeanFactory beanFactory = bec.getBeanFactory();
					StandardEvaluationContext sec = new StandardEvaluationContext(bec);
					sec.addPropertyAccessor(new BeanExpressionContextAccessor());
					sec.addPropertyAccessor(new BeanFactoryAccessor());
					sec.addPropertyAccessor(new org.springframework.expression.spel.support.MapAccessor());
					sec.addPropertyAccessor(new EnvironmentAccessor());
					sec.setBeanResolver(new BeanFactoryResolver(beanFactory));
					sec.setTypeLocator(new StandardTypeLocator(beanFactory.getBeanClassLoader()));
					sec.setTypeConverter(new StandardTypeConverter(() -> {
						ConversionService cs = beanFactory.getConversionService();
						return (cs != null ? cs : DefaultConversionService.getSharedInstance());
					}));
					customizeEvaluationContext(sec);
					return sec;
				});
			return expr.getValue(evalContext);
		}
		catch (Throwable ex) {
			throw new BeanExpressionException("Expression parsing failed", ex);
		}
	}
```

这段源码还解释了容器内 SpEL 为什么能写 `@bean`、`T(...)` 和 `systemProperties[...]`：前者来自 `BeanFactoryResolver` 与 `TypeLocator`，后者来自 `BeanExpressionContextAccessor` 对容器 Bean（如 `systemProperties`、`environment`）的解析。

## Expression Syntax

| 类别 | 示例 |
| :-- | :-- |
| 字面量与运算 | `'text'`、`100`、`true`、`1 + 2 * 3`、`'a' == 'b'`、`&&`、`!` |
| 属性与方法 | `user.name`、`user.getName()`、`list[0]`、`map['key']` |
| 三元与 Elvis | `age > 18 ? 'adult' : 'minor'`、`name ?: '匿名'`（左侧为空则取右侧） |
| 安全导航 | `user?.address?.city`（任一层为 `null` 即返回 `null`） |
| 类型引用 | `T(java.lang.Math).PI`、`T(java.time.LocalDate).now()` |
| Bean 引用 | `@orderService.count()`（按 Bean 名取容器内对象） |
| 构造对象 | `new java.util.Date()` |
| 集合操作 | `list.?[age > 18]`（选择）、`list.![name]`（投影）、`list.size()` |
| 正则匹配 | `email matches '[a-z]+@[a-z]+\\.com'` |
| 变量与根对象 | `#user`、`#root`、`#this` |

选择（`?[]`）与投影（`![]`）是 SpEL 对集合的声明式处理，等价于流式过滤与映射：

```java
Integer adultCount = parser.parseExpression("users.?[age > 18].size()")
        .getValue(context, Integer.class);
List<String> names = parser.parseExpression("users.?[age > 18].![name]")
        .getValue(context, List.class);
```

模板解析用于“文本中嵌表达式”的场景，需要显式指定 `TemplateParserContext`（普通 `parseExpression` 默认只接受纯表达式，不识别 `#{}` 包裹）：

```java
String template = "随机号码：#{T(java.util.UUID).randomUUID()}";
String result = parser.parseExpression(template, new TemplateParserContext())
        .getValue(String.class);
```

## EvaluationContext

`EvaluationContext` 决定表达式“能看见什么、能调用什么”。`StandardEvaluationContext` 与 `SimpleEvaluationContext` 的差别不是性能，而是**能力集**。

### Standard vs Simple

| 能力 | `StandardEvaluationContext` | `SimpleEvaluationContext` |
|---|---|---|
| 属性读写 | 反射访问任意对象属性 | 仅 `DataBindingPropertyAccessor` 或自定义 `PropertyAccessor` |
| 方法调用 | 反射调用任意方法 | 默认禁用；需 `withMethodResolvers(...)` / `withInstanceMethods()` 显式开启 |
| `T()` 类型引用 | 支持（默认已导入 `java.lang.*`） | 不支持 |
| 构造器 `new` | 支持 | 不支持 |
| `@bean` 引用 | 由 `BeanResolver` 决定；容器内默认已装配 | 不支持 |
| 类型转换 | 完整 `ConversionService` | 受限转换器，不通过反射调用 `valueOf` 或构造器 |
| 适用输入 | 受信任的框架配置、注解表达式 | 用户提交的规则、低代码公式、数据绑定表达式 |

处理不可信输入的正确做法：

```java
EvaluationContext safe = SimpleEvaluationContext
        .forReadOnlyDataBinding()        // 只读数据绑定，不能写属性
        .build();

// 需要方法调用时按需开启；不要图省事直接换成 StandardEvaluationContext
EvaluationContext safeWithMethods = SimpleEvaluationContext
        .forPropertyAccessors(DataBindingPropertyAccessor.forReadOnlyAccess())
        .withInstanceMethods()
        .build();

// 根对象可以在 Context 上固定，也可以在 getValue 时传入
EvaluationContext withRoot = SimpleEvaluationContext
        .forReadOnlyDataBinding()
        .withRootObject(user)
        .build();
```

`SimpleEvaluationContext#forPropertyAccessors(PropertyAccessor...)` 允许完全换成非反射的属性访问器；`withAssignmentDisabled()` 可关闭写属性，`withCompilationSupported()` 才是对受限上下文启用编译的开关。如果不显式调用后者，`isCompilationSupported()` 为 `false`，即使全局编译模式为 `MIXED` 也不会编译。

### Internal Resolution Chain

`StandardEvaluationContext` 在求值时依赖一组可替换组件，理解它们有助于排查“为什么取不到 / 调不了”：

- `TypeLocator`：解析 `T()` 类型引用；默认 `StandardTypeLocator` 已自动导入 `java.lang.*`，引用其他包须写全限定名或通过 `registerImport` 注册包前缀。
- `TypeConverter`：类型转换；默认 `StandardTypeConverter` 包装 `ConversionService`，决定 `'123'` 能否赋给 `Integer` 参数。
- `BeanResolver`：解析 `@beanName`；`StandardEvaluationContext` 默认没有注册，容器通过 `StandardBeanExpressionResolver` 设置 `BeanFactoryResolver`。
- `PropertyAccessor`：属性读写分派；默认含 `ReflectivePropertyAccessor`，上下文还可追加自己的访问器。
- `MethodResolver` / `MethodFilter`：方法调用解析与过滤；`SimpleEvaluationContext` 默认不注册可调用任意方法的方法解析器。
- `OperatorOverloader`：自定义运算符重载；默认没有。

## Compilation and Performance

### SpelCompilerMode

默认 `SpelExpression` 解释执行。热点表达式可以开启编译模式，生成字节码降低长期开销。`SpelExpression.checkCompile` 的门槛如下：

```java
	private void checkCompile(ExpressionState expressionState) {
		this.interpretedCount.incrementAndGet();
		if (!expressionState.getEvaluationContext().isCompilationSupported()) {
			return;
		}
		SpelCompilerMode compilerMode = expressionState.getConfiguration().getCompilerMode();
		if (compilerMode != SpelCompilerMode.OFF) {
			if (compilerMode == SpelCompilerMode.IMMEDIATE) {
				if (this.interpretedCount.get() > 1) {
					compileExpression();
				}
			}
			else {
				// compilerMode = SpelCompilerMode.MIXED
				if (this.interpretedCount.get() > INTERPRETED_COUNT_THRESHOLD) {
					compileExpression();
				}
			}
		}
	}
```

| 模式 | 触发条件 | 失败行为 |
|---|---|---|
| `OFF`（默认） | 不编译，始终解释执行 | 无 |
| `MIXED` | `interpretedCount > 100`（`INTERPRETED_COUNT_THRESHOLD`）后尝试编译 | 编译失败回落解释态并把计数清零；`failedAttempts > 100`（`FAILED_ATTEMPTS_THRESHOLD`）后不再重试 |
| `IMMEDIATE` | `interpretedCount > 1` 才编译（**不是首次求值**） | 编译异常直接抛 `SpelEvaluationException`，不静默回落 |

默认模式由 `SpelParserConfiguration` 的静态初始化块决定：读取 Spring 属性 `spring.expression.compiler.mode`，未设置时为 `OFF`。配置对象的 Javadoc 明确警告：**对不可信来源的表达式开启编译，会绕过解释模式的安全护栏**（例如 `maximumOperations` 这类解释期限额），因此只能对受信任表达式开启。

### SpelParserConfiguration and Guardrails

7.1.1 的默认上限（`SpelParserConfiguration.DEFAULT_*`）：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `DEFAULT_MAX_EXPRESSION_LENGTH` | `10_000` | 表达式字符串最大长度 |
| `DEFAULT_MAX_OPERATIONS` | `10_000` | 一次求值允许的操作数（运算、属性访问、方法调用、选择/投影的每个元素都计） |
| `DEFAULT_MAX_EXPRESSION_NESTING_DEPTH` | `200` | 表达式嵌套深度（7.1 新增） |
| `DEFAULT_MAX_AUTO_GROW_SIZE` | `256` | 自动扩容集合/数组的最大大小（7.1 新增） |
| `DEFAULT_MAX_BIG_POWER_BITS` | `1_000_000` | `BigDecimal` / `BigInteger` 幂运算结果的位数上限（7.0.9 新增） |

系统属性或 Spring 属性可覆盖其中一部分：`spring.expression.compiler.mode`、`spring.expression.maxOperations`、`spring.expression.maxBigPowerBits`、`spring.context.expression.maxLength`（由 `StandardBeanExpressionResolver` 读取）。

7.1 起 `SpelParserConfiguration` 的构造器全部标记 `@Deprecated`，推荐使用 builder：

```java
SpelParserConfiguration config = SpelParserConfiguration.builder()
        .compilerMode(SpelCompilerMode.MIXED)
        .compilerClassLoader(getClass().getClassLoader())
        .maximumOperations(20_000)
        .maximumExpressionLength(20_000)
        .maximumNestingDepth(300)
        .build();

// 只要默认值且应用系统属性时：
SpelParserConfiguration defaults = SpelParserConfiguration.withDefaults();

ExpressionParser parser = new SpelExpressionParser(config);
```

### Reuse Instead of Repeated Creation

- **解析（parse）比求值（evaluate）贵得多**。不要每次调用都 `new SpelExpressionParser().parseExpression(...)`；复用 `ExpressionParser`，并像 `StandardBeanExpressionResolver` 一样按表达式字符串缓存 `Expression`。
- **`StandardEvaluationContext` 构建较重**（初始化访问器、类型定位器、转换器、缓存的类型信息）。不要在热路径反复 `new`，可以按 Bean 或执行环境缓存；`SimpleEvaluationContext` 更轻，但仍建议创建一次后重复 `getValue(context, root)`。
- **动态拼接表达式是安全与 AOT 的双重风险**：`parser.parseExpression("list.?[name=='" + userInput + "']")` 既可能注入表达式语法，也无法在 GraalVM native image 构建期确定反射元数据。应改成静态表达式 + 变量绑定：`parser.parseExpression("list.?[name==#input]")`，再通过 `context.setVariable("input", userInput)` 传值；native 场景同时登记所需反射/Runtime Hints，见 [AOT](/docs/CS/Framework/Spring/AOT.md)。

## Integration Points Across Spring

| 位置 | 典型写法 | 可见变量 / 根对象 |
| :-- | :-- | :-- |
| `@Value` | `@Value("#{systemProperties['user.timezone']}")`、`@Value("#{@orderService.count()}")` | 根对象为 `BeanExpressionContext`；可访问容器 Bean（`environment`、`systemProperties`）、`T()` 与 `@bean` |
| 缓存 [Cache](/docs/CS/Framework/Spring/Cache.md) | `@Cacheable(key = "#user.id")`、`unless = "#result == null"` | 方法参数名、`#p0`/`#a0`、`#result`（`unless` 专属） |
| 缓存条件 | `@Cacheable(condition = "#id > 0")` | 方法参数；依赖参数名时需编译保留 `-parameters` |
| [Spring Security](/docs/CS/Framework/Spring/Security.md) | `@PreAuthorize("hasRole('ADMIN') or #userId == authentication.name")` | `authentication`、`principal`、方法参数、`@bean` |
| 事件监听 | `@EventListener(condition = "#event.type == 'PAY'")` | 事件对象 `#event`（或 `#root.event`）、方法参数 |
| 条件装配 | `@ConditionalOnExpression("#{...}")` | 配置属性、容器环境（取决于注册的 EvaluationContext） |
| Spring Data JPA | `@Query("select u from #{#entityName} u")` | `#entityName` 等查询专用变量 |
| 方法参数引用 | `#p0` / `#a0` 与 `#参数名` | 位置索引无需参数名；命名参数需要 `-parameters`（Boot Maven/Gradle 插件默认开启） |

AOP 织入表达式（`@Cacheable`、`@PreAuthorize` 等）通常走 `CachedExpressionEvaluator` 的子类：它们同样按表达式字符串缓存 `Expression`，并在每次调用前构造方法级 `EvaluationContext`。AOP 场景的参数引用细节见 [AOP](/docs/CS/Framework/Spring/AOP.md)。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [AOP](/docs/CS/Framework/Spring/AOP.md)
- [Spring Cache](/docs/CS/Framework/Spring/Cache.md)
- [Spring Security](/docs/CS/Framework/Spring/Security.md)
- [Spring Event](/docs/CS/Framework/Spring/Event.md)
- [AOT](/docs/CS/Framework/Spring/AOT.md)

## References

1. [Spring Framework Reference - Spring Expression Language (SpEL)](https://docs.spring.io/spring-framework/reference/core/expressions.html)
2. [Spring Framework 7.1 Javadoc - org.springframework.expression](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/expression/package-summary.html)
3. [Spring Framework 7.1 Javadoc - SpelParserConfiguration](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/expression/spel/SpelParserConfiguration.html)
4. [Spring Framework 7.1 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes)

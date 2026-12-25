## Introduction

Spring Cloud Function 要解决的是「把业务逻辑写成函数，而不绑定某一种传输协议」：同一个 `java.util.function.Function` / `Supplier` / `Consumer` Bean，可以挂到 HTTP 路由（`spring-cloud-function-web`）、消息 Binder（Spring Cloud Stream）、RSocket、AWS Lambda / Azure Functions 等适配器上，业务代码不用 import 任何传输层 API。

它的中心不是某个注解，而是 **`FunctionCatalog`**：启动时把容器里的函数 Bean 与 `FunctionRegistration` 收集起来，运行期按「函数定义（definition）」查找、组合、做类型适配，再把调用交给具体适配器。

> [!NOTE]
> **版本基线（2026-12-25 按 Maven Central 与源码核对）：Spring Cloud Function 5.1.1**（随 Spring Cloud 2026.0.1 / Paddington 列车），对应 Spring Boot 4.2.1、Spring Framework 7.1.1。本页的类名、属性前缀、默认值取自 `spring-cloud-function-core` / `spring-cloud-function-context` 5.1.1 源码。

<div style="text-align: center;">

![Spring Cloud Function 5.1.1 FunctionCatalog 与调用链](img/cloud-function-catalog.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud Function 的调用链：左侧是函数 Bean 如何进入 Catalog，中间是名字解析、组合与动态路由，右侧是 Web / Stream / RSocket 等传输适配层。</p>

## Function as a Bean

用 Spring Cloud Function 时，业务侧最常见的写法就是声明标准函数式 Bean：

```java
@Configuration
public class FunctionsConfiguration {

    @Bean
    public Function<String, String> uppercase() {
        return value -> value.toUpperCase();
    }

    @Bean
    public Supplier<Instant> now() {
        return Instant::now;
    }

    @Bean
    public Consumer<OrderEvent> audit() {
        return event -> log.info("audit {}", event.id());
    }
}
```

除了 `Function` / `Supplier` / `Consumer`，5.1.1 的注册表还会扫描 `BiFunction` / `BiConsumer`（按消息处理场景包装成函数），以及只带一个功能方法、不带这些接口的 **POJO 函数**（通过 `FunctionTypeUtils.discoverFunctionalMethod` 识别）。一个容器里只有一个可用函数时，`FunctionCatalog` 默认开启 single-function fallback：未显式给出组合定义时，查找未命中的功能函数名会回退到这个唯一函数（传非函数 Bean 名仍会返回空）；如果存在多个函数又没有显式 `definition`，则会打印 warning，而不会随意挑一个。

### FunctionRegistration

如果默认按 Bean 名注册不够用（一个 Bean 需要多个名字、需要显式指定泛型类型、需要挂属性），可以用 `FunctionRegistration` 注册：

- `FunctionRegistration` 持有 target、names、type 与 properties；
- 特殊命名约定是 `<functionName>_registration`：`BeanFactoryAwareFunctionRegistry` 在查找 `foo` 时会检查容器里是否存在 `foo_registration` 类型的 `FunctionRegistration` Bean；
- `FunctionRegistration` 的 `type` 可以覆盖运行时从泛型擦除后推断不出来的输入 / 输出类型；
- `FunctionRegistration#setUserFunction` 用于把原始用户函数与包装后的函数区分开（例如 `BiFunction` / `BiConsumer` 包装场景）。

## FunctionCatalog

`FunctionCatalog` 是面向调用方的统一入口：按定义（函数名或组合表达式）查到一个可调用的函数对象，它本身不感知 HTTP 或消息中间件。

```java
public interface FunctionCatalog {

	/**
	 * Will look up the instance of the functional interface by name only.
	 *
	 * @param functionDefinition the definition of the functional interface. Must
	 *                           not be null;
	 * @return instance of the functional interface registered with this catalog
	 */
	default <T> T lookup(String functionDefinition) {
		return this.lookup(null, functionDefinition, (String[]) null);
	}

	/**
	 * Will look up the instance of the functional interface by name and type which
	 * can only be Supplier, Consumer or Function. If type is not provided, the
	 * lookup will be made based on name only.
	 *
	 * @param                    <T> instance type
	 * @param type               the type of functional interface. Can be null
	 * @param functionDefinition the definition of the functional interface. Must
	 *                           not be null;
	 * @return instance of the functional interface registered with this catalog
	 */
	default <T> T lookup(Class<?> type, String functionDefinition) {
		return this.lookup(type, functionDefinition, (String[]) null);
	}
```

完整接口里还有带 `expectedOutputMimeTypes` 的重载（消息适配器用它把输出转换回 `Message<byte[]>`），以及 `getNames(Class<?>)`、`size()` 等方法；这里的 `type` 可以是 `Function`、`Supplier`、`Consumer`，也可以传 `null` 让 Catalog 按名字找一个兼容的函数。

### BeanFactoryAwareFunctionRegistry

5.1.1 的默认实现是 `BeanFactoryAwareFunctionRegistry`，它继承 `SimpleFunctionRegistry`，并接入 `ApplicationContext`：

- `getNames(type)` 会把容器里 `Function` / `Supplier` / `Consumer` / `BiFunction` / `BiConsumer` / `FunctionRegistration` 的 Bean 名全部纳入候选，再按 eligibility 过滤；
- `lookup` 时如果注册表里没有，会到 BeanFactory 里按名字懒发现函数 Bean，并把它包装成 `FunctionRegistration` 注册进来；
- 已解析的函数包装对象放进 `wrappedFunctionDefinitions` LRU 缓存，容量由 `spring.cloud.function.registry.cache-size` 控制（默认 `1000`）；
- 如果 `spring.cloud.function.definition` 没配，lookup 会读取该属性作为默认定义。

发现的候选里有几类需要过滤或特殊处理：

1. **不可作为函数的 Bean**：`FunctionProperties` 构造器内置了一份 ineligible 名单（如 `org.springframework.boot`、若干 metrics Bean、`kotlinToFunctionTransformer`），避免把 Boot 内部 Bean 当业务函数；
2. **`FunctionRegistration` 显式注册**：Bean 名带 `_registration` 后缀时，可通过 `foo_registration` 找到 `FunctionRegistration`；
3. **POJO 函数**：通过功能方法识别后打上 `isPojoFunction` 属性，运行时走特殊的 `Message` 包装逻辑；
4. **Kotlin lambda**：由 `KotlinLambdaToFunctionAutoConfiguration` 包装成 `FunctionRegistration`。

## Definition, Composition and Routing

### Definition Normalization

`FunctionCatalog` 的 `functionDefinition` 解析规则集中在 `SimpleFunctionRegistry.normalizeFunctionDefinition`：

- 定义里的逗号与竖线等价：`a,b` 与 `a|b` 都会按顺序组合；
- 定义为空时读取 `spring.cloud.function.definition`；
- 如果启用了 single-function fallback，且 `definition` 不是已注册的显式组合、Catalog 里又恰好只有一个可用函数（排除 `functionRouter` 与 `defaultMessageRoutingHandler`），则回退到那个唯一函数；
- 如果定义包含 `|`，不会触发 single-function fallback。

### Composition

`SimpleFunctionRegistry.compose` 把 `a|b|c` 按顺序用 `FunctionInvocationWrapper.andThen` 串起来：

- 每个函数都先从 `FunctionRegistration` 里查找；找不到时再由 `BeanFactoryAwareFunctionRegistry` 去 BeanFactory 懒发现；
- 组合过程中的输入 / 输出会按 `FunctionProperties.configuration.<functionName>.*` 配置做 header 映射（`inputHeaderMappingExpression` / `outputHeaderMappingExpression`）；
- **只有 singleton 组合才会写入 `wrappedFunctionDefinitions` 缓存**；非 singleton 的定义每次 lookup 重新组合；
- 缓存命中后如果调用方传入不同的 `expectedOutputMimeTypes`，会基于共享包装对象创建一个独立视图，避免串改其他调用方的期望类型。

### RoutingFunction

动态路由由名为 `functionRouter` 的 `RoutingFunction` 完成。它按下面的顺序决定目标函数：

1. 如果配置了 `MessageRoutingCallback`，先调用它的 `routingResult(message)`；
2. 否则在消息头里找 `spring.cloud.function.definition`；
3. 再找消息头里的 `spring.cloud.function.routing-expression`（SpEL 表达式，根对象是输入消息或对象）；
4. 再找应用属性 `spring.cloud.function.routing-expression`；
5. 最后找应用属性 `spring.cloud.function.definition`。

消息头参与路由由 `spring.cloud.function.header-routing-enabled` 控制（默认 `true`）；头里传入的 SpEL 表达式会走受限的 `SimpleEvaluationContext`，避免任意类型访问。找不到目标会抛 `IllegalStateException`，路由结果指向 `functionRouter` 自身则直接判环抛异常。对于无法路由的消息，默认的 `defaultMessageRoutingHandler` 会记录 warning 并**丢弃**消息，而不是无限重投。

```yaml
spring:
  cloud:
    function:
      definition: orderEvents|enrichOrder
      routing-expression: "headers['tenant'] == 'vip' ? 'vipHandler' : 'defaultHandler'"
```

> [!WARNING]
> `routing-expression` 可以被消息头覆盖（默认开启 header routing），如果上游消息不可信，应在入口剥离 `spring.cloud.function.*` 头，或关闭 `header-routing-enabled`，避免调用方指定任意函数。

## Transports and Adapters

函数本体与传输层的边界是 `FunctionCatalog`；不同 starter 只是把请求 / 消息转换为 Catalog 的 lookup 与调用：

| 适配器 | starter / 模块 | 怎么找到函数 |
| :-- | :-- | :-- |
| Web MVC / WebFlux | `spring-cloud-starter-function-web` / `spring-cloud-starter-function-webflux` | 通过 `spring.cloud.function.definition` 或请求路径、头信息选择函数，把 HTTP body 作为输入 |
| Spring Cloud Stream | 由 Stream 的 Binder 与 `spring-cloud-function-context` 协作 | `definition` 中的 `Supplier` / `Function` / `Consumer` 分别成为 binding 的输入 / 输出端点 |
| RSocket | `spring-cloud-function-rsocket` | 按路由与消息编解码调用 Catalog |
| Spring Integration | `spring-cloud-function-integration` | 把函数包装成 Integration 的消息处理器 |
| Serverless | `spring-cloud-function-adapter-aws` / `-azure` / `-gcp` | 把平台事件转成函数输入，函数仍由 Boot 容器装配 |

JSON 转换由 `JsonMapper` 负责：5.1.1 的 `ContextFunctionCatalogAutoConfiguration` 默认优先使用 Jackson 3（`tools.jackson`），classpath 没有 Jackson 时回退 Gson，也可以用 `spring.cloud.function.preferred-json-mapper=jackson|gson` 显式选择。默认 JSON 数组反序列化集合上限由 `spring.cloud.function.json.max-collection-size` 控制（默认 `1000`，小于等于 0 表示不限制）。

## Startup and Invocation

- **启动期**：`ContextFunctionCatalogAutoConfiguration` 创建 `FunctionRegistry` / `FunctionCatalog`、`JsonMapper`、`RoutingFunction` 等 Bean；此时不一定实例化所有函数，`BeanFactoryAwareFunctionRegistry` 可以等到第一次 lookup 才去 BeanFactory 发现。
- **第一次 lookup**：按 `definition` 归一化 → 缓存未命中 → 在 `FunctionRegistration` / BeanFactory 中查找 → 包装 `FunctionInvocationWrapper` → 必要时组合并缓存。
- **调用期**：适配器把输入转成函数可接受的类型（POJO、`Message<?>`、`Flux` 等），调用 `FunctionInvocationWrapper.apply` / `accept` / `get`；输入输出类型不匹配时由转换器或调用方暴露 `ClassCastException` / 转换异常。
- **观测与追踪**：适配器与函数调用链会把 `Observation` 作为上下文传递；在 Stream / Web 场景下，trace 上下文通过消息头或 HTTP 头传播，函数内部不需要自己创建 span。

## Common Pitfalls

1. **多个函数但没有 `spring.cloud.function.definition`**：Catalog 会告警，具体绑定到哪个函数取决于适配器；显式配置 definition 是消除歧义的第一步。
2. **把 `routing-expression` 暴露给不可信消息头**：默认 `header-routing-enabled=true`，调用方可能通过消息头指定任意函数名；入口剥离 `spring.cloud.function.*` 头或关闭 header routing。
3. **函数返回 `null`**：`Supplier` 返回 `null` 在 Stream 中不会产生消息；`Function` 返回 `null` 可能导致下游空消息或解码失败，需要按协议显式表达「无输出」。
4. **在函数里直接依赖 HTTP / Kafka 类型**：函数一旦绑定 `HttpServletRequest` 或 `ConsumerRecord`，就失去了跨传输适配能力；这些细节应该留在适配器或单独的 Converter。
5. **用 `|` 组合有副作用的函数**：组合的每个环节都可能被重试或重复调用；非幂等的函数不要放进 `Supplier|Function` 这种自动轮询链路。
6. **以为 `spring.cloud.function.definition` 一定是 Bean 名**：它可以是组合表达式（`a|b`），也可以是 `functionRouter`；函数本身的名字还可能来自 `FunctionRegistration` 的 `names`，不只由 `@Bean` 方法名决定。
7. **忽略 `FunctionRegistration` 的类型信息**：泛型擦除后无法推断输入 / 输出类型时，函数在适配器里可能被当成 `Object`，导致 MIME 转换失败；需要显式 `FunctionRegistration.type(...)`。

## Links

- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Spring Cloud Stream](/docs/CS/Framework/Spring_Cloud/Stream.md)
- [Spring Cloud Commons](/docs/CS/Framework/Spring_Cloud/Commons.md)
- [Spring Integration](/docs/CS/Framework/Spring/Integration.md)
- [Spring Cloud 目录索引](/docs/CS/Framework/Spring_Cloud/README.md)

## References

1. [Spring Cloud Function Reference](https://docs.spring.io/spring-cloud-function/reference/)
2. [Spring Cloud Function Source (5.1.1)](https://github.com/spring-cloud/spring-cloud-function/tree/v5.1.1)
3. [Spring Cloud Stream Reference](https://docs.spring.io/spring-cloud-stream/reference/)
4. [Spring Cloud Function (GitHub)](https://github.com/spring-cloud/spring-cloud-function)
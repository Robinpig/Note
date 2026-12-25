## Introduction

`Environment` 是 Spring 对「运行环境」的统一抽象：**一组激活的 Profile + 一条有序的 `PropertySource` 链 + 一个 `PropertyResolver`**。它位于 `spring-core` 的 `org.springframework.core.env` 包，`spring-context` 里的 `ApplicationContext` 直接继承 `EnvironmentCapable`，所以业务代码通常通过 `ApplicationContext#getEnvironment()` 或 `@Value` 间接使用它。

> [!NOTE]
> **版本基线：Spring Framework 7.1.1 / Boot 4.2.1**（2026-12-24 核对）。本页按 7.x 现行 API 与默认值整理。


同一套设施支撑了几件看起来不相关的事：`@Profile` 条件注册、配置占位符 `${...}`、`@Value` 注入、Boot 的 `@ConfigurationProperties` 宽松绑定、`MessageSource` 的国际化消息，以及 Spring Cloud 配置中心把远程配置塞进本地 `PropertySource` 链。本篇讲清 `Environment` 与类型转换这一层；`Resource` 单独见 [Resource](/docs/CS/Framework/Spring/Resource.md)，Boot 的外部化配置顺序见 [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)。

<div style="text-align: center;">

![Environment 属性源、占位符与绑定链路](img/environment-binding-flow.svg)

</div>

<p style="text-align: center;">图 1. Environment 的属性源、占位符、配置绑定与类型转换：左侧 PropertySource 由前到后命中；右侧 @Value 与 @ConfigurationProperties 两条路径都落到 ConversionService，下方是 DataBinder 与 MessageSource。</p>

## Core Interfaces and Property Sources

| 类型 | 所在模块 | 职责 |
| :-- | :-- | :-- |
| `PropertyResolver` | `spring-core` | 按 key 取值的统一接口：`getProperty`、`getRequiredProperty`、`containsProperty`、`resolvePlaceholders`、`resolveRequiredPlaceholders` |
| `Environment` | `spring-core` | 继承 `PropertyResolver`，增加 `getActiveProfiles()` / `getDefaultProfiles()` / `acceptsProfiles(...)` |
| `ConfigurableEnvironment` | `spring-core` | 增加 `setActiveProfiles`、`setDefaultProfiles`、`getPropertySources()`、`merge(...)`；容器实际持有的类型 |
| `PropertySource<T>` | `spring-core` | 一个具名属性源（`name` + 底层 `T`，如 `Map`、`Properties`、系统属性） |
| `MutablePropertySources` | `spring-core` | 有序的 `PropertySource` 容器，`addFirst` / `addLast` / `replace` 即调整优先级 |
| `PropertySourcesPropertyResolver` | `spring-core` | `AbstractEnvironment` 默认使用的解析器：**按 `MutablePropertySources` 顺序逐个查，第一个命中即返回** |

### PropertySource and MutablePropertySources

`StandardEnvironment` 在创建时默认放入两个属性源（顺序即优先级，前者先查）：

1. `systemProperties`：`System.getProperties()`，即 `-Dkey=value`。
2. `systemEnvironment`：`System.getenv()`，即操作系统环境变量。

`StandardServletEnvironment`（Web 容器创建 `ApplicationContext` 时使用）会在它们**前面**再加 `servletConfigInitParams`、`servletContextInitParams`，以及 JNDI 可用时的 `jndiProperties`。这就是「Servlet 参数能覆盖系统属性」的原因。

可以编程式追加属性源：

```java
ConfigurableEnvironment env = ctx.getEnvironment();
Map<String, Object> overrides = Map.of("app.region", "cn-hangzhou");
env.getPropertySources().addFirst(new MapPropertySource("runtimeOverrides", overrides));
env.getPropertySources().addLast(new MapPropertySource("fallbackDefaults", overrides));
```

两个细节：

- `addFirst` 是**最高优先级**，`addLast` 是最低优先级；`@PropertySource` 默认通过 `addLast` 加入（具体位置取决于解析它的 `PropertySourceFactory` 与已有同名源的处理），所以已有同名 key 时不会覆盖更高优先级来源。
- `SystemEnvironmentPropertySource` 会把带点号的名字做回退匹配：`getProperty("my.prop")` 也会尝试 `MY_PROP`（大写、点号转下划线）。**驼峰、连字符等更完整的宽松规则是 Boot `Binder` 的能力**，不要指望 `PropertyResolver` 全部处理。

### Resolution Order and Placeholders

```java
environment.getProperty("app.timeout", Integer.class, 3000);   // 可带默认值并目标类型转换
environment.getRequiredProperty("app.name");                    // 缺失抛 IllegalStateException
environment.resolvePlaceholders("${app.name:demo}");            // 只替换占位符，不访问 Bean
```

占位符规则（`PropertyPlaceholderHelper`）：

| 写法 | 含义 |
| :-- | :-- |
| `${key}` | 取属性值；取不到则保留原样还是报错取决于调用入口（`@Value` 最终会报错，`resolvePlaceholders` 默认保留） |
| `${key:default}` | 冒号后是默认值；默认值中可以继续写占位符，如 `${a:${b:fallback}}` |
| `${key:}` | 显式空字符串默认值 |
| `#{...}` | **SpEL 表达式**，由 `StandardBeanExpressionResolver` 处理，不是属性占位符；`#{'${host}'}` 才能把占位符嵌进 SpEL |

`@Value` 的解析分两段：先由 `PropertySourcesPlaceholderConfigurer` 替换 `${...}`，再由 Bean 表达式解析器求值 `#{...}`。`PropertySourcesPlaceholderConfigurer` 本身是一个 `BeanFactoryPostProcessor`，在第 5 步 `invokeBeanFactoryPostProcessors` 作用于 BeanDefinition；**裸 Spring 工程里只写 `@PropertySource` 并不会自动注册它**，需要显式声明（Boot 会自动配置）：

```java
@Configuration
@PropertySource("classpath:app.properties")
public class AppConfig {

    @Bean
    static PropertySourcesPlaceholderConfigurer propertyPlaceholderConfigurer() {
        return new PropertySourcesPlaceholderConfigurer();
    }
}
```

## Profiles

Profile 决定「哪些 BeanDefinition 参与注册」，而不是运行期开关。

```text
spring.profiles.active=prod,metrics
spring.profiles.default=dev
spring.profiles.group.prod=prod-db,prod-mq   # Boot：激活 prod 时连带激活组内 profile
```

- **激活入口**：命令行参数 / 环境变量 / 系统属性 / `application.properties` 中的 `spring.profiles.active`，或编程式 `environment.setActiveProfiles("prod")`。没有激活任何 profile 时使用 `default`（默认名为 `default`，可被 `spring.profiles.default` 或 `setDefaultProfiles` 改写）。
- **表达式**：`Environment#acceptsProfiles(Profiles.of("prod & !debug"))`；Spring 5.1+ 支持 `&`、`|`、`!` 组合，`@Profile` 的 `value` 也接受表达式。`@Profile` 本质是 `@Conditional(ProfileCondition.class)`。
- **生效时机不可逆**：`@Profile` 在配置类解析、BeanDefinition 注册阶段求值，必须在 `refresh()` 之前完成 profile 设置。启动完成后再改 `Environment`，已经注册的 Bean 不会消失，没注册的也不会补上；需要运行期切换请走 Spring Cloud 的 `@RefreshScope` 或自定义重建逻辑。
- **Boot 配置文档的 profile**：`application-{profile}.yml` 只在对应 profile 激活时加载；Boot 2.4+ 还提供 `spring.config.activate.on-profile` 让单个文档按 profile 条件生效，配置导入用 `spring.config.import`。这一层的加载顺序与优先级见 [Boot 的外部化配置](/docs/CS/Framework/Spring_Boot/Spring_Boot.md?id=externalized-configuration)。

## @Value vs @ConfigurationProperties

两者都从 `Environment` 取值，但走的是两条路径：

| 维度 | `@Value` | Boot `@ConfigurationProperties` |
| :-- | :-- | :-- |
| 解析者 | `PropertySourcesPlaceholderConfigurer` + SpEL | Boot `Binder`（`ConfigurationPropertySources` 适配 `PropertySource`） |
| 绑定单位 | 单个字段 / 参数 | 整组前缀下的属性，支持嵌套对象、List / Map |
| 宽松绑定 | 不做；`${my.prop}` 只按占位符精确查找 | 支持 `my-prop` / `myProp` / `MY_PROP` 等规范形式 |
| SpEL | 支持 `#{...}` 与默认值 | 不支持 SpEL，值来自配置源 |
| 校验与元数据 | 无 | 可配 `@Validated` + Bean Validation，可生成配置元数据 |
| 典型场景 | 一两个零散开关、`#{...}` 计算 | 一组有共同前缀的业务配置 |

```java
@Component
public class OrderProperties {

    @Value("${order.timeout:3000}")
    private int timeout;
}

@ConfigurationProperties(prefix = "order")
@Validated
public record OrderConfig(
        @NotNull Duration timeout,
        @DefaultValue("10") int retries,
        List<String> allowedRegions) {
}
```

> [!TIP]
> `@ConfigurationProperties` 只有在被注册成 Bean 时才会绑定：加 `@Component`、`@EnableConfigurationProperties(OrderConfig.class)`、`@ConfigurationPropertiesScan` 三选一。只在类上写注解就注入，启动时会表现为找不到 Bean。

## Type Conversion

`Environment#getProperty(key, Class<T>)`、`@Value` 目标类型、Bean 属性填充、MVC 参数绑定最终都汇入 `ConversionService`。

### Core Abstractions

| 抽象 | 作用 |
| :-- | :-- |
| `ConversionService` | 运行期转换入口：`canConvert`、`convert` |
| `GenericConversionService` | 通用实现，维护源类型到目标类型的转换器注册表 |
| `DefaultConversionService` | 构造时注册常用转换器（数字、集合、数组、枚举、`String` 等），并持有默认 `ConversionService` |
| `FormattingConversionService` | 在 `DefaultConversionService` 基础上叠加 `Formatter` 注册表，支持 `Locale` 与注解驱动格式化 |
| `ApplicationConversionService` | `ApplicationContext` 默认安装的 `FormattingConversionService` 变体，Boot 环境常用 |
| `Converter<S, T>` | 一对一转换；`ConverterFactory<S, R>` 按目标类型参数化；`GenericConverter` 直接拿到 `TypeDescriptor` 源/目标信息 |
| `ConditionalConverter` / `ConditionalGenericConverter` | 转换器可声明「只处理某类源/目标类型」的条件 |
| `Formatter<T>` | `Printer` + `Parser`，面向「字符串 ↔ 对象」，带 `Locale` 感知 |
| `PropertyEditor` | JavaBeans 遗留机制；Spring 仍为少量场景保留适配，但新代码优先用 `Converter` / `Formatter` |

容器启动到 `finishBeanFactoryInitialization` 时，如果 Bean 工厂中存在名为 `conversionService` 的 Bean，就用它作为容器的转换服务；否则安装默认实现。因此自定义转换器有两种接入方式：

```java
@Configuration
public class ConversionConfig implements WebMvcConfigurer {

    @Override
    public void addFormatters(FormatterRegistry registry) {
        registry.addConverter(new Converter<String, Region>() {
            @Override
            public Region convert(String source) {
                return Region.of(source.trim().toUpperCase(Locale.ROOT));
            }
        });
    }
}
```

- `WebMvcConfigurer#addFormatters` 作用于 MVC 的 `WebConversionService`（请求参数、`@PathVariable`、`@RequestParam` 等）；非 Web 的 `Environment` / `@Value` 注入想复用，需要把转换器注册进容器里的 `conversionService` Bean（或直接提供 `FormattingConversionService` Bean）。
- `PropertyEditor` 的兼容路径通过 `CustomEditorConfigurer` 注册，`ResourceEditor` 就是把 `classpath:` 字符串转成 `Resource` 的实现（见 [Resource](/docs/CS/Framework/Spring/Resource.md)）。
- 7.x 的 JSpecify 空安全注解对所有 `getProperty` 返回值的可空性作了标注，IDE 与静态分析会把「未判空直接使用」标出来；这属于编译期提示，不会改变运行期「找不到返回 `null`」的语义。

## DataBinder and Web Binding

`DataBinder` 是「把一串名值对（HTTP 参数、`Map`、`PropertyValues`）绑到对象上，同时收集校验错误」的工具，位于 `spring-context` 的 `org.springframework.validation`。

```java
// 控制器里的典型用法：对象参数由 WebDataBinder 自动绑定，BindingResult 紧跟其后
@PostMapping("/orders")
public String create(@Valid OrderForm form, BindingResult bindingResult) {
    if (bindingResult.hasErrors()) {
        return "order-form";
    }
    // ...
}
```

| 能力 | 说明 |
| :-- | :-- |
| 路径绑定 | `user.name`、`items[0].price`、`map[key]`；默认开启嵌套路径自动生长（`setAutoGrowNestedPaths(true)`），集合按下标自动扩容 |
| 校验 | `@Valid`（JSR-303 级联）或 `@Validated`（Spring `Validator` / 分组校验）；错误写入 `BindingResult` / `Errors` |
| 自定义规则 | `@InitBinder` 注册 `PropertyEditor`、自定义 `Validator`、`setAllowedFields` / `setDisallowedFields`、`setRequiredFields` |
| 安全边界 | 只绑白名单字段，别把 JPA 实体直接当 `@ModelAttribute` 接收请求；Spring4Shell 正是通过 `class.module.classLoader` 路径批量赋值打到 Tomcat 的。非白名单场景优先 DTO + `setAllowedFields` |

`@InitBinder` 只作用于当前 Controller：

```java
@InitBinder("orderForm")
void initOrderBinder(WebDataBinder binder) {
    binder.setAllowedFields("items[*].sku", "items[*].quantity", "remark");
    binder.setValidator(new OrderFormValidator());
}
```

`DataBinder` 与 `ConversionService` 的关系：绑定时每个属性值的「字符串 → 属性类型」转换走 `ConversionService`；`PropertyEditor` 是后备兼容通道。校验失败不一定抛异常：`DataBinder` 把错误累积到 `BindingResult`，只有调用 `bind` 后显式 `validate` 并检查 `hasErrors()` 才决定后续流程。MVC 的参数解析器 `ModelAttributeMethodProcessor` 就是这套流程的封装。

## MessageSource and Internationalization

`ApplicationContext` 继承 `MessageSource`，所以 `ctx.getMessage("order.not.found", args, locale)` 是容器自带能力；实际委派给名为 `messageSource` 的 Bean。

| 实现 | 特点 |
| :-- | :-- |
| `ResourceBundleMessageSource` | 基于 `java.util.ResourceBundle`，从 classpath 加载 `messages_zh_CN.properties` 等资源包；一次加载后缓存，适合生产 |
| `ReloadableResourceBundleMessageSource` | 支持 `classpath:` / `file:` / URL 路径与定时刷新缓存，开发期可热加载 |
| `StaticMessageSource` | 编程式注册消息，主要用于测试 |
| `MessageSourceSupport` | 基类，提供消息格式化、默认消息、参数占位 `{0}` 等支持 |

- 资源包命名：`<basename>_<language>_<country>.properties`，如 `messages_zh_CN.properties`；没有区域匹配时回退到 `messages.properties`。不在 classpath 根目录时用 `setBasename("i18n/messages")`。
- Boot 的 `MessageSourceAutoConfiguration` 在容器没有自定义 `MessageSource` Bean 且存在默认资源包时自动配置，常用属性为 `spring.messages.basename`、`spring.messages.encoding`、`spring.messages.cache-duration`、`spring.messages.fallback-to-system-locale`。
- Web 端的 Locale 由 `LocaleResolver` 决定：`AcceptHeaderLocaleResolver`（默认，读 `Accept-Language`）、`CookieLocaleResolver`、`SessionLocaleResolver`；切换语言通常配 `LocaleChangeInterceptor`。校验消息的国际化通过 `MessageInterpolator` 接入，见 [Validation](/docs/CS/Framework/Spring/Validation.md)。

## Extension Points

| 扩展点 | 时机 / 用途 |
| :-- | :-- |
| `EnvironmentAware` | Bean 初始化前拿到 `Environment`；也可直接 `@Autowired Environment` |
| `@PropertySource` / `PropertySourceFactory` | 把自定义配置格式（如加密 properties）加载成 `PropertySource` |
| `EnvironmentPostProcessor` | **Boot 专属**：在 `ApplicationEnvironmentPreparedEvent` 之后、容器刷新之前修改 `Environment`，适合从外部系统拉取早期配置；在 `META-INF/spring.factories` 注册 |
| `ApplicationContextInitializer` | 编程式定制容器时（如测试、启动器）在 `refresh()` 前调整 `Environment`、注册 `PropertySource` |
| `PropertySourcesPlaceholderConfigurer` | 控制占位符解析、`ignoreUnresolvablePlaceholders`、`localOverride` 等行为 |
| Cloud 配置中心 | 本质是在 `refresh()` 前把远程配置包装成 `PropertySource` 插入 `MutablePropertySources`，并把配置变更发布为 `EnvironmentChangeEvent` / `RefreshScope` 刷新；顺序仍遵循「靠前优先」 |

> [!NOTE]
> `@PropertySource` 只能加载 Spring `PropertySource` 支持的格式（默认 properties，需显式指定 `factory` 才能读 YAML 等），且不参与 Boot 的 `spring.config.import`、profile 文档与配置元数据机制。Boot 工程优先使用 `application.yml` + `@ConfigurationProperties`；需要额外来源时再评估 `@PropertySource` 或自定义 `EnvironmentPostProcessor`。

## Common Pitfalls

| 陷阱 | 现象 | 处理 |
| :-- | :-- | :-- |
| **只加 `@PropertySource` 不注册占位符配置器** | 裸 Spring 工程里 `@Value("${app.name}")` 原样报 `Could not resolve placeholder` | 显式声明 `static PropertySourcesPlaceholderConfigurer` Bean；Boot 工程由自动配置兜底 |
| **`@Value` 当 `@ConfigurationProperties` 用** | 一堆 `@Value` 无法绑定嵌套对象/集合，也没有宽松绑定与校验 | 一组前缀配置改用 `@ConfigurationProperties`，并确保它被注册成 Bean |
| **环境变量驼峰命名不匹配** | `@Value("${myProp}")` 读不到 `MY_PROP` | 占位符与属性名使用 `my.prop` / `my-prop` 这类规范形式；或交给 Boot `Binder` |
| **`@PropertySource` 文件里的 profile** | 以为 `app-prod.properties` 会自动按 profile 激活 | `@PropertySource` 不参与 profile 文档规则；在 Boot 中用 `application-{profile}.yml` 或 `spring.config.activate.on-profile` |
| **启动后改 profile** | 修改 `Environment` 后新 Bean 没注册、旧 Bean 没移除 | `@Profile` 在注册期求值，运行期切换走 `@RefreshScope` 或重建上下文 |
| **普通 `@Bean` 方法声明占位符配置器** | 配置器实例化过晚，其他 BeanDefinition 已处理完 | 声明为 `static @Bean`（`BeanFactoryPostProcessor` 需要尽早创建） |
| **自定义 `ConversionService` 放错位置** | MVC 参数转换生效但 `@Value` 不生效，或反之 | Web 层通过 `WebMvcConfigurer#addFormatters`；容器级通过名为 `conversionService` 的 Bean 或 `FormatterRegistry` 注册 |
| **把请求直接绑到实体** | 攻击者通过嵌套路径改写未暴露字段 | DTO + `setAllowedFields` 白名单；敏感字段不进入绑定对象 |
| **`MessageSource` 资源文件编码** | 中文在非 UTF-8 默认环境下乱码 | 显式设置 `defaultEncoding = "UTF-8"`（Boot 配 `spring.messages.encoding`），文件名与 `basename` 对齐 |
| **`DataBinder` 自动生长嵌套对象** | 传入 `a.b.c` 意外创建整条对象链，甚至触发意料之外的 setter | 不需要时 `setAutoGrowNestedPaths(false)`，并限制允许字段 |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Resource](/docs/CS/Framework/Spring/Resource.md)
- [SpEL](/docs/CS/Framework/Spring/SpEL.md)
- [Validation](/docs/CS/Framework/Spring/Validation.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)

## References

- [Spring Framework Reference - Environment Abstraction](https://docs.spring.io/spring-framework/reference/7.0/core/beans/environment.html)
- [Spring Framework Reference - Bean Validation and Conversion](https://docs.spring.io/spring-framework/reference/7.0/core/validation.html)
- [Spring Framework Reference - Using @Value](https://docs.spring.io/spring-framework/reference/7.0/core/beans/annotation-config/value-annotations.html)
- [Spring Framework 7.0 Javadoc - org.springframework.core.env](https://docs.spring.io/spring-framework/docs/7.0.x/javadoc-api/org/springframework/core/env/package-summary.html)
- [Spring Boot Reference - Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)

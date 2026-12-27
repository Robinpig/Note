## Introduction

[Spring Framework](https://spring.io/projects/spring-framework) 是围绕一个 IoC 容器长出来的企业应用编程模型：**业务对象只声明依赖，容器负责创建、装配、代理与销毁；数据源、事务、缓存、消息、远程调用这些基础设施以「容器里的 Bean + 运行期代理」的方式插进来**。它的形状由这个约束推出来：业务类不应该知道基础设施细节，而每一项基础设施能力又必须能独立替换或自由组合。

| 设计 | 带来的直接后果 |
| :-- | :-- |
| `BeanDefinition` 是唯一的元数据底盘 | XML、注解、Java Config 只是它的三种来源；`refresh()` 只认这一张表 |
| `ApplicationContext.refresh()` 是唯一的启动主线 | 容器设施、配置解析、后置处理器、单例实例化都在一条时序里完成；Spring Boot 与 Spring Cloud 的启动都嵌在这条线上 |
| 运行期 AOP 代理（JDK 动态代理 / CGLIB） | 事务、缓存、安全、异步、方法校验共用同一种拦截机制，业务类不改；代价是「自调用不走代理」 |
| `Environment` / `PropertySource` | 配置来源可叠加、可覆盖；Boot 的外部化配置与 Cloud 的配置中心都只是往这个链表里加节点 |
| 模板 + 策略接口（`JdbcTemplate`、`PlatformTransactionManager`、`HandlerMapping` 等） | 换持久层、事务实现或视图技术只换策略 Bean，调用方代码保持不动 |
| SPI 扩展点（`BeanPostProcessor`、`spring.factories`、`AutoConfiguration.imports`） | 框架自身也是用这些扩展点拼起来的，用户与 Spring Boot 用的是同一套接口 |

> [!NOTE]
> **基线（2026-12-23 按 Maven Central 元数据与 BOM 核对）：Framework 7.1.1、Boot 4.2.1、Spring Cloud 2026.0.1（Paddington）。** 各专题页中写于 7.0.x 一代的源码引证不逐条改写，7.1 的增量与口径差异记在 [Version Changes](#version-changes)；Boot 4.1.x 仍锁在 Framework 7.0.x（7.0.12），Boot 4.0.x 最高 4.0.11。

| 组件 | 当前版本 | 关键点 |
| :-- | :-- | :-- |
| Spring Framework | **7.1.1**（7.0.x 维护线 7.0.12） | Java 17 基线；7.1 正式弃用 `RestTemplate`（8.0 移除） |
| Spring Boot | **4.2.1**（4.1.x 最高 4.1.4、4.0.x 最高 4.0.11） | 自动配置按技术拆分；4.2 基于 Framework 7.1 |
| Spring Cloud | **2026.0.1 / Paddington**（子项目 5.1.1） | 基于 Boot 4.2.1；上一代 2025.1 Oakwood（2025.1.6）基于 Boot 4.0.11 |
| Spring Security | **7.2.1** | 7.0 移除全部弃用 API；7.x 对齐 Jakarta EE 11 |
| Spring Data | **2026.1.1** | 日历版本号；部分 Repository 派生查询在构建期生成实现 |
| Spring Batch | **6.1.1** | 基于 Framework 7.1；JDBC DAO 改为注入 `JdbcClient` |
| Spring Integration | **7.2.1** | 基于 Framework 7.1 |
| Spring AMQP / Spring Kafka | **4.2.1 / 4.2.1** | Kafka 4.x 起支持 Share Consumer（Kafka Queues） |
| Spring Session | **4.2.0** | Redis / JDBC 会话存储 |
| Hibernate ORM | **7.4.18.Final** | Jakarta Persistence 3.2；可选支持 Hibernate 8.0 / JPA 4.0 |
| Jackson | **3.1.9**（Jackson 3） | 包名 `tools.jackson`，`ObjectMapper` 由 `JsonMapper` 取代 |
| JUnit / Kotlin | **6.1.3** / **2.4.21** | JUnit 4 支持已弃用；Boot 4.2 的托管版本 |
| Jakarta EE / JDK | **11**（Servlet 6.1） / **17 最低** | 21 / 25 为推荐运行时；Boot 4.2 支持到 Java 27 |

> [!TIP]
> 上表是「各项目最新 release」而不是构建文件里该写的版本：项目里子项目的确切版本由所用 Boot 的 `spring-boot-dependencies` BOM 决定。例如 Boot 4.2.1 锁 Framework 7.1.1，Boot 4.1.4 仍锁 7.0.12。

读之前先校准几处直觉，每条都在下文或专题页里有出处：

- **`BeanFactoryPostProcessor` 改图纸，`BeanPostProcessor` 改实物**——前者在实例化前改 `BeanDefinition`，后者只光顾已经 new 出来的对象；`@Configuration` 的解析本身就是一个 `BeanFactoryPostProcessor`
- **`@Transactional` / `@Cacheable` / `@Async` 失效的第一嫌疑是自调用**：同一个类里 `this.sayHello()` 不经过代理对象，拦截链根本没进去
- `@Configuration` 里互相调用的 `@Bean` 方法仍返回同一个单例，靠的是配置类被 CGLIB 增强，不是每次重新 `new`（`proxyBeanMethods=false` 的 lite 模式不保证）
- Spring AOP 只支持**方法执行**连接点，不支持字段访问和构造器；Spring Security 的请求级鉴权走 Servlet 过滤器链，方法级鉴权才走 AOP 代理
- `ApplicationEvent` 默认**同步、在发布线程里**逐个调用监听器；监听器抛出的异常会传回发布方
- `@Transactional` 默认只对 `RuntimeException` 与 `Error` 回滚，受检异常需要显式 `rollbackFor`
- Spring 7.1 的 `RestTemplate` 已标记弃用、计划 8.0 移除；新代码用 `RestClient`（阻塞栈）或 `WebClient`（响应式栈）
- `@ConfigurationProperties` 是宽松绑定（kebab-case / camelCase / 环境变量都能绑），`@Value` 占位符不支持宽松绑定，必须写精确 key

全文按「先建模、再跑起来、再看能力」的叙述顺序展开：**对象模型（Core Model）→ 配置环境、资源与类型转换 → 启动（refresh 十二步）→ Bean 生命周期 → 扩展点 → AOP 与代理 → Web 请求 → 数据访问与事务 → 横切能力 → 启动失败排查 → Boot / Cloud 如何搭在 Framework 上 → 集成、测试与版本变化**。如果只关心某条线，可直接跳到 [How to read this subtree](#how-to-read-this-subtree) 按目的选读。

## Source Baseline

本页不做逐条源码行级引证，取证口径先说明白，以免把不同版本的结论混在一起：

- 版本基线：**Spring Framework 7.1.1 / Spring Boot 4.2.1 / Spring Security 7.2.1 / Spring Data 2026.1.1 / Spring Cloud 2026.0.1**（2026-12-25 按 Maven Central 的 `maven-metadata.xml` 与 `spring-boot-dependencies`、`spring-cloud-dependencies` POM 核对）。
- Security / OAuth 子树按本地 Spring Security 7.2.1 源码（`spring-security-config`、`spring-security-web`、`spring-security-oauth2-*` 等模块的 sources jar）与 Boot 4.2.1 的 `spring-boot-security` 源码核对；其余专题页的源码片段保留各自的版本口径，正文不写行号，需要复核时按页内标注的版本回对应 tag。
- 模块名、扩展点名称是对 7.x 源码结构的概括；具体类名、包名与默认值以各专题页为准。

## Quick Start

不借助 Boot，一个能跑的容器只需要一个配置类和一个 `AnnotationConfigApplicationContext`：

```java
@Configuration
class AppConfig {

    @Bean
    OrderRepository orderRepository(DataSource dataSource) {
        return new JdbcOrderRepository(dataSource);
    }

    @Bean
    OrderService orderService(OrderRepository orderRepository) {
        return new OrderService(orderRepository);
    }
}

try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
    ctx.getBean(OrderService.class).place(order);
}
```

三件事值得先记住：

1. `new AnnotationConfigApplicationContext(AppConfig.class)` 在构造器里就调用了 `refresh()`——注册配置类、解析 `@Bean` 方法、实例化单例全在这一步完成，返回时容器已经就绪。
2. 没有 Boot 时，`DataSource`、`PlatformTransactionManager`、`@EnableTransactionManagement` 都要自己声明；Boot 的「自动配置」只是按 classpath 替你生成了这些 `BeanDefinition`。
3. `ctx.getBean(...)` 默认返回的是完成初始化（含 AOP 代理）之后的单例；原型 Bean 每次调用都走一遍创建流程，但不会进单例池。

容器如何从零建立起来见 [IoC](/docs/CS/Framework/Spring/IoC.md)；需要 Boot 的零配置起法见 [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)。

## Architecture

从 Maven 模块看，Framework 只有「一个内核 + 四片外延」：内核是 `spring-core` / `spring-beans` / `spring-context` / `spring-aop` / `spring-expression` / `spring-tx`；外延按使用场景分成 Web、数据访问、集成与批处理、安全与横切。

<div style="text-align: center;">

![Spring Framework 的模块地图](img/spring-module-map.svg)

</div>

<p style="text-align: center;">图 1. Spring Framework 的模块地图：顶层四格按「你用哪类 API」划分，中间六格是 Maven 模块名；自上而下是依赖方向，Boot 与 Cloud 负责装配与外延。</p>

| 模块 | 一句话职责 | 归属专题 |
| :-- | :-- | :-- |
| `spring-core` | 底层工具、`Resource`、`Environment`、类型转换、内建 Retry | [Environment](/docs/CS/Framework/Spring/Environment.md)、[Resource](/docs/CS/Framework/Spring/Resource.md)、[Retry](/docs/CS/Framework/Spring/Retry.md) |
| `spring-beans` | `BeanDefinition`、`BeanFactory`、依赖注入、`BeanPostProcessor` | [IoC](/docs/CS/Framework/Spring/IoC.md)、[Event](/docs/CS/Framework/Spring/Event.md) |
| `spring-context` | `ApplicationContext`、`refresh()`、事件、国际化、SPI 加载、`@Retryable` / `@ConcurrencyLimit` | [IoC](/docs/CS/Framework/Spring/IoC.md)、[Environment](/docs/CS/Framework/Spring/Environment.md)、[Retry](/docs/CS/Framework/Spring/Retry.md)、[SPI](/docs/CS/Framework/Spring/SPI.md) |
| `spring-aop` | 运行期代理、切面、Advisor、拦截器链 | [AOP](/docs/CS/Framework/Spring/AOP.md) |
| `spring-expression` | SpEL 解析与求值 | [SpEL](/docs/CS/Framework/Spring/SpEL.md) |
| `spring-tx` | 事务抽象与声明式事务的拦截逻辑 | [Transaction](/docs/CS/Framework/Spring/Transaction.md) |
| `spring-web` / `spring-webmvc` / `spring-webflux` | HTTP 抽象、Servlet MVC 与响应式 Web 栈、WebClient | [MVC](/docs/CS/Framework/Spring/MVC.md)、[webflux](/docs/CS/Framework/Spring/webflux.md)、[WebClient](/docs/CS/Framework/Spring/WebClient.md) |
| `spring-jdbc` / `spring-orm` / `spring-jpa`（Data JPA） | JDBC 模板、连接与事务绑定、异常转换，JPA / Hibernate 集成 | [JDBC](/docs/CS/Framework/Spring/JDBC.md)、[Data](/docs/CS/Framework/Spring/Data.md)、[JPA](/docs/CS/Framework/Spring/JPA.md) |
| `spring-jms` | JMS 模板、`@JmsListener` 监听容器、JMS 本地事务 | [JMS](/docs/CS/Framework/Spring/JMS.md) |
| `spring-aspects` / `spring-context-support` / `spring-messaging` | AspectJ 切面、调度与缓存支持、消息抽象 | [AOP](/docs/CS/Framework/Spring/AOP.md)、[Task](/docs/CS/Framework/Spring/Task.md)、[Cache](/docs/CS/Framework/Spring/Cache.md) |

> [!TIP]
> 模块之间有清晰的下行依赖：`spring-webmvc` 依赖 `spring-context` 与 `spring-web`，但 `spring-context` 不知道 HTTP 的存在。凡是「容器里怎么会有这个东西」的疑问，先看它注册在哪个模块的自动配置或 `@Import` 里，而不是去读调度代码。

## Core Model: BeanDefinition, BeanFactory, ApplicationContext

容器里只有三样东西需要先分清：**图纸 `BeanDefinition`、按图纸造并管理 Bean 的 `BeanFactory`、以及把整套企业级设施装上来的 `ApplicationContext`**。专题细节见 [IoC 的 Container Overview](/docs/CS/Framework/Spring/IoC.md?id=container-overview)。

### From Annotations to BeanDefinition

日常代码写的是注解，容器真正消费的是 `BeanDefinition`。五条注册路径最终都汇进 `BeanDefinitionRegistry`（`DefaultListableBeanFactory` 就是它的实现），时机集中在 `refresh()` 第 5 步的 `invokeBeanFactoryPostProcessors`：

<div style="text-align: center;">

![BeanDefinition 的注册来路](img/spring-bean-registration.svg)

</div>

<p style="text-align: center;">图 2. BeanDefinition 的注册来路：五条来源各自经对应解析者变成 BeanDefinition，再统一注册进 BeanDefinitionRegistry；底排是时机、条件与同名覆盖三条注册期裁决。</p>

| 来源 | 谁在解析 | 生成的 BeanDefinition | 备注 |
| :-- | :-- | :-- | :-- |
| XML `<bean>` | `XmlBeanDefinitionReader` | `GenericBeanDefinition` | `obtainFreshBeanFactory` 先装载，第 5 步补后处理与占位符 |
| `@Component` / `@Service` / `@Repository` / `@Controller` / `@Configuration` 组件扫描 | `ClassPathBeanDefinitionScanner`（`@ComponentScan` 的 include / exclude 过滤器） | `ScannedGenericBeanDefinition` | 由 `ConfigurationClassPostProcessor` 解析配置类时触发；`@Configuration` 类另外记为配置类 |
| `@Bean` 方法 | `ConfigurationClassBeanDefinitionReader` | `ConfigurationClassBeanDefinition` | 工厂方法记在 `factoryBeanName` + `factoryMethodName` 上，真正调用时走配置类实例（默认 CGLIB 子类） |
| `@Import` | `ImportSelector`（含 `DeferredImportSelector`）、`ImportBeanDefinitionRegistrar`、`BeanRegistrar`（7.0） | 任意 BeanDefinition / 一批注册逻辑 | `@EnableXxx` 类注解的通用实现；`DeferredImportSelector` 推迟到用户配置处理完之后，Boot 自动配置走此路径 |
| 编程式注册 / 自动配置 | `BeanDefinitionRegistry.registerBeanDefinition`、`BeanDefinitionRegistryPostProcessor`、`AutoConfiguration.imports`（`ImportCandidates` 读取） | `RootBeanDefinition` 等 | 也可在运行期手动注册，但不会重跑 `refresh()` 的前置阶段 |

两个与注册顺序相关的硬约束：

- **同名覆盖**：原生 `DefaultListableBeanFactory` 允许后注册的 `BeanDefinition` 覆盖同名项；Spring Boot 把 `spring.main.allow-bean-definition-overriding` 默认设为 `false`，覆盖即抛 `BeanDefinitionOverrideException`，确需覆盖时显式打开。
- **条件在注册时求值**：`@Conditional`、`@Profile` 都是 `Condition` 实现，在配置类解析阶段就决定「注册不注册」，而不是 `getBean` 时才判断；所以变更激活的 profile 必须发生在 `refresh()` 之前。

常见元注解速查：

| 注解 | 作用点 | 要点 |
| :-- | :-- | :-- |
| `@Configuration(proxyBeanMethods = …)` | 类 | 默认 `true`：配置类被 CGLIB 子类增强，`@Bean` 互调仍取容器里的单例；`false` 为 lite 模式，互调就是普通方法调用 |
| `@ComponentScan` | 类 | 只扫当前包及子包；`basePackages` / `includeFilters` / `excludeFilters` / `useDefaultFilters` 控制范围，被扫类本身要有 `@Component` 派生注解 |
| `@Import` | 类 | 直接导入配置类、`ImportSelector` 或 `ImportBeanDefinitionRegistrar`；与 `@ComponentScan` 是「主动注册」与「被动扫描」的互补 |
| `@Bean` | 方法 | 默认以方法名为 Bean 名，可写 `name`、`initMethod`、`destroyMethod`；类型按声明的返回类型推断 |
| `@Profile` | 类 / 方法 | 本质是 `@Conditional(ProfileCondition.class)`；没有激活的 profile 匹配就不注册 |
| `@Primary` / `@Qualifier` | Bean / 注入点 | 多候选时先看 `@Primary` 指定的默认候选，再按 `@Qualifier` 的限定符精确挑；都没有才退回参数名 |
| `@Lazy` / `@DependsOn` / `@Scope` | Bean / 注入点 | `@Lazy` 延迟初始化或注入代理；`@DependsOn` 只保证初始化先后（不保证注入）；`@Scope` 可配 `proxyMode` 给非单例 Bean 生成代理 |

### BeanDefinition Is the Blueprint

`BeanDefinition` 描述「一个 Bean 长什么样、怎么造、活多久、给谁用」；注解、XML、`@Bean` 方法最终都被翻译成它。

| 字段（分组） | 管什么 | 备注 |
| :-- | :-- | :-- |
| `beanClass` / `factoryBeanName` + `factoryMethodName` | 用构造器、`@Bean` 工厂方法还是 `FactoryBean` 造 | `@Bean` 方法会被翻译成「配置类 Bean 上的工厂方法」 |
| `scope` / `lazyInit` / `primary` / `autowireCandidate` | 作用域、是否延迟、多个候选时选谁、能否参与自动装配 | 合并后的 `RootBeanDefinition` 才参与创建 |
| `dependsOn` / `propertyValues` / `constructorArgumentValues` | 初始化顺序、属性与构造器参数 | 循环依赖要靠这里的注入方式判断能否解决 |
| `initMethodName` / `destroyMethodName` | 初始化与销毁回调 | `@Bean` 的 `destroyMethod` 在 7.x 默认推断 `close` / `shutdown` |
| `role` / `qualifiers` / `source` | 角色（应用 / 基础设施）、装配限定符、来源（注解 / XML） | `ROLE_INFRASTRUCTURE` 用于把框架基础设施 Bean 与业务 Bean 区分开，便于诊断与过滤 |

几个容易忽略的点：

- **图纸有三份，最终只有一份**：XML 解析出的 `GenericBeanDefinition`、注解扫描出的 `ScannedGenericBeanDefinition`、`@Bean` 方法生成的 `ConfigurationClassBeanDefinition`，在 `getMergedBeanDefinition` 之后都变成只读的合并视图。
- **`@Configuration` 的增强**：`proxyBeanMethods=true`（默认）时配置类被 CGLIB 增强，`@Bean` 方法互调仍返回容器里的单例；`proxyBeanMethods=false` 的 lite 模式下每个 `@Bean` 方法都是普通方法，互调就是重新 new。
- **`FactoryBean` 与 `BeanFactory` 不是一回事**：`FactoryBean` 是容器里的一个 Bean，`getBean("name")` 返回它的 `getObject()` 产物，`getBean("&name")` 才拿到工厂本身；复杂基础设施 Bean（`MapperFactoryBean`、`ProxyFactoryBean`）用它隐藏构造过程。

### Container Family and Contracts

<div style="text-align: center;">

![Spring 容器家族与能力分层](img/spring-container-family.svg)

</div>

<p style="text-align: center;">图 3. 容器家族：上半是 BeanFactory 子接口的能力叠加，下半是 ApplicationContext 补齐的企业级能力与典型实现。</p>

`BeanFactory` 与 `ApplicationContext` 的分工常被一句话概括为「一个懒加载、一个预加载」，但差别远不止这些：

| 维度 | `BeanFactory`（以 `DefaultListableBeanFactory` 为准） | `ApplicationContext` |
| :-- | :-- | :-- |
| 单例创建时机 | 默认懒加载：`getBean` 才实例化 | `refresh()` 末尾 `finishBeanFactoryInitialization` 批量实例化非懒加载单例 |
| 后置处理器 | 需要手动调用 `addBeanPostProcessor` | 自动注册 `AutowiredAnnotationBeanPostProcessor`、`CommonAnnotationBeanPostProcessor`、`AnnotationAwareAspectJAutoProxyCreator` 等 |
| 事件 | 无 | `ApplicationEventPublisher` + `ApplicationEventMulticaster`；`close()` 发 `ContextClosedEvent` |
| 资源 / 环境 / 国际化 | 需自己拼装 | `ResourceLoader`、`Environment`、`MessageSource` 开箱即用 |
| 生命周期 | 无 | `Lifecycle` / `SmartLifecycle` 随容器 `refresh` 启动、`close` 停止 |
| 典型使用 | 底层框架内部、资源受限场景 | 业务应用的默认入口：`AnnotationConfigApplicationContext`、`ClassPathXmlApplicationContext`、`WebApplicationContext` 子类 |

`ApplicationContext` 并不是「另一种 BeanFactory 实现」：它继承 `BeanFactory` 接口，但内部组合一个 `DefaultListableBeanFactory`，`getBean` 最终委托给它。真正保管图纸、单例池与后置处理器列表的是 `DefaultListableBeanFactory`（`beanDefinitionMap`、`singletonObjects`、`beanPostProcessors` 都在这里）。各实现类的继承关系与源码入口见 [IoC 的实现家族](/docs/CS/Framework/Spring/IoC.md?id=applicationcontext)。

### Dependency Injection and Scopes

- **注入方式**：构造器注入（推荐：字段 `final`、依赖缺失在启动期暴露、方便单测）→ setter 注入（可选依赖）→ 字段注入（写法短，但脱离容器难测，且容易做字段循环依赖）。`@Autowired` 默认 `required = true`，找候选的顺序是类型 → `@Primary` → `@Priority` → `@Qualifier` → 名称兜底。
- **集合与可选依赖**：注入 `List<T>` / `Map<String, T>` 拿到全部候选；`ObjectProvider<T>` 延迟解析且能容忍 0 个候选；`@Lazy` 注入一个代理，打破循环依赖或推迟初始化。
- **常见作用域**：

| 作用域 | 何时生效 | 坑 |
| :-- | :-- | :-- |
| `singleton`（默认） | 每个容器一个实例，随 `refresh()` 创建 | 单例里注入 `prototype` 只会注入一次，之后一直是同一个对象 |
| `prototype` | 每次 `getBean` 创建新实例 | 容器不管理销毁回调；循环依赖直接抛 `BeanCurrentlyInCreationException` |
| `request` / `session` / `application` / `websocket` | Servlet / Web 环境下的每个请求 / 会话 / 应用 / WebSocket | 非 Web 线程里访问要 `RequestContextHolder`；注入单例时必须用 `proxyMode` 作用域代理 |
| 自定义（`Scope` 接口） | 如线程作用域 `SimpleThreadScope`，需要手动注册 | `thread` 作用域不会自动注册；不注册会抛 `IllegalStateException` |

让单例拿到「每次新」的 prototype，有三种正路：`@Lookup` 方法、注入 `ObjectProvider<T>` 每次调用 `getObject()`、或给 prototype 加 `@Scope(scopeName = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)`。细节见 [IoC 的 Dependency Injection](/docs/CS/Framework/Spring/IoC.md?id=dependency-injection)。

## Environment, Resources and Type Conversion

容器负责造对象，而「同一个应用怎样在 dev / test / prod 之间切换、外部值怎样注入 Bean、字符串怎样变成对象」由 `Environment`、`Resource` 与类型转换设施承担。Spring Boot 的外部化配置、Spring Cloud 的配置中心，都是往这一层加节点。`PropertySource` 顺序、Profile 表达式、`ConversionService`、`DataBinder` 与 `MessageSource` 的完整细节见 [Environment](/docs/CS/Framework/Spring/Environment.md)。

<div style="text-align: center;">

![配置解析与两条注入路径](img/spring-property-resolution.svg)

</div>

<p style="text-align: center;">图 4. 配置解析与两条注入路径：左侧 PropertySource 越靠前越优先，右侧 @Value 占位符与 @ConfigurationProperties 批量绑定最终都经过类型转换落到 Bean 属性。</p>

### Environment and PropertySource

- **`Environment` = profile 集合 + 有序的 `PropertySource` 列表**：`getProperty` 从前往后查，第一个命中的生效。`StandardEnvironment` 默认带 `systemProperties`（JVM 系统属性，靠前）与 `systemEnvironment`（操作系统环境变量）；`StandardServletEnvironment` 再在前面加 `servletConfigInitParams`、`servletContextInitParams` 与 JNDI（可用时）。
- **来源怎么插进来**：`@PropertySource("classpath:app.properties")` 由配置类解析器在 refresh 第 5 步加入 `Environment`；XML 的 `<context:property-placeholder>`、编程式 `propertySources.addFirst / addLast`、Boot 的 `application.yml` 与 Cloud 的配置中心，最终都在 `MutablePropertySources` 上增删。**顺序即优先级**，这正是 Boot 能定义「命令行 > 环境变量 > 配置文件」的底层原因。
- **占位符解析**：`PropertySourcesPlaceholderConfigurer`（一个 `BeanFactoryPostProcessor`）在第 5 步把 BeanDefinition 里的 `${key:default}` 替换成真实值，`@Value("${...}")` 也走同一个 `StringValueResolver`。`${...}` 与 `#{...}` 是两套机制：前者是属性占位符（`PropertyResolver`），后者是 SpEL（`StandardBeanExpressionResolver`），只有 `#{'${host}'}` 这种写法能把两者嵌套。
- **profile 在注册期生效**：`@Profile` 是 `@Conditional(ProfileCondition.class)`，在配置类解析时按 `Environment.acceptsProfiles(...)` 决定要不要注册 BeanDefinition。`spring.profiles.active` / `setActiveProfiles` 必须赶在 `refresh()` 之前；容器启动后再改，已注册的 Bean 不会补上，也不会删掉。

### Type Conversion and Binding

从 HTTP 参数、配置值到 Bean 属性，所有「字符串 → 对象」的转换都汇集到这套设施：

| 场景 | 组件 | 要点 |
| :-- | :-- | :-- |
| 通用类型转换 | `ConversionService` / `DefaultConversionService` | `Converter<S,T>`、`GenericConverter`、`ConverterFactory`；`ApplicationContext` 在 `finishBeanFactoryInitialization` 里找不到名为 `conversionService` 的 Bean 时注册默认实现 |
| 格式化与本地化 | `Formatter<T>` / `FormattingConversionService` | 解析与打印成对出现，支持 Locale；`@DateTimeFormat`、`@NumberFormat` 由 MVC 参数绑定时触发 |
| Web 参数绑定 | `DataBinder` + `Validator` | `@InitBinder` 注册自定义 `PropertyEditor` / `Validator`；校验失败进 `BindingResult` |
| 配置批量绑定 | Boot 的 `Binder` | `@ConfigurationProperties` 的宽松绑定、嵌套对象、集合与 `@Validated` 校验都在这里完成，和 `@Value` 的精确占位符是两条路径 |

> [!TIP]
> `@Value` 走占位符 + SpEL，适合零散单值与 `#{...}` 计算；`@ConfigurationProperties` 走 Boot 的 `Binder`，适合一组有前缀的配置。把整组配置拆成十几个 `@Value`，既丢掉宽松绑定，也丢掉校验与元数据。

### Resources

`Resource` 抽象「从哪读字节」，不关心背后是 classpath、文件、URL 还是 `ServletContext`；`ApplicationContext` 自身就是一个 `ResourceLoader`。

- **加载前缀**：`classpath:`（`ClassPathResource`）、`file:`（`FileSystemResource`）、`http(s):`（`UrlResource`）、`ServletContext` 路径（`ServletContextResource`）；`ResourcePatternResolver` 额外支持 `classpath*:` 通配。
- **7.x 两个易踩的变化**：`PathResource` 自 7.0 弃用，统一用同时接受 `File` 与 `Path` 的 `FileSystemResource`；`consumeContent(...)` 是 7.1 新增，`classpath*:` 命中多份文件时 `getInputStream()` 返回合并拼接流，而 `consumeContent` 逐个文件回调。
- `Resource` 可直接注入（`@Value("classpath:sql/init.sql") Resource` 或注入 `ResourceLoader`），细节见 [Resource](/docs/CS/Framework/Spring/Resource.md)。

### Spring Expression Language (SpEL)

SpEL 是框架内部到处在用的表达式求值器：`@Value("#{...}")`、`@Cacheable` 的 `key` / `condition`、`@PreAuthorize`、`@ConditionalOnExpression` 都由它计算。核心是 `ExpressionParser` 生成 `Expression`，再在 `EvaluationContext` 上求值（可引用根对象、属性、方法、类型与 Bean）；表达式应尽量**解析一次、复用**，重复解析是常见性能坑。7.1 把默认最大嵌套深度降到 200，防止深嵌套表达式耗尽解析。语法、API 与安全边界见 [SpEL](/docs/CS/Framework/Spring/SpEL.md)。

### MessageSource and Internationalization

`refresh()` 第 7 步的 `initMessageSource()` 为 `ApplicationContext` 装配 `MessageSource`：容器里有名为 `messageSource` 的 Bean 就用它，否则创建一个委托父上下文的 `DelegatingMessageSource`；`getMessage(code, args, locale)` 据此查国际化文案，Bean 实现 `MessageSourceAware` 也能拿到它。校验消息、`ProblemDetail` 的 `title` / `detail`、视图渲染文案都从这里取；多租户场景通常把它接到数据库或配置中心。

## Container Startup: refresh()

`AbstractApplicationContext.refresh()` 是整棵树的主干。它按固定顺序做四件事：准备环境与 BeanFactory → 让后置处理器改元数据、装代理 → 初始化事件与消息基础设施 → 批量实例化单例并发布 `ContextRefreshedEvent`。Web 容器与内嵌服务器就是在这个过程中被拉起来的。

<div style="text-align: center;">

![refresh() 的十二步](img/spring-refresh-steps.svg)

</div>

<p style="text-align: center;">图 5. refresh() 的十二步：左列 1–6 步之后接右列 7–12 步；琥珀是准备，紫是改 BeanDefinition，绿是注册 BeanPostProcessor，蓝是收尾与对外发布。</p>

把十二步按「谁在干活、留下什么」再看一遍：

| 阶段 | 主要参与者 | 典型副作用 |
| :-- | :-- | :-- |
| 1–3 准备 | `prepareRefresh` / `obtainFreshBeanFactory` / `prepareBeanFactory` | 置 `active`、校验必需属性、注册 `ApplicationContextAwareProcessor`、`ApplicationListenerDetector` 等默认后置处理器 |
| 4 子类钩子 | `postProcessBeanFactory` | Web 容器注册 Web 作用域、添加 Servlet 相关解析器 |
| 5 改图纸 | `invokeBeanFactoryPostProcessors`：`ConfigurationClassPostProcessor`、`PropertySourcesPlaceholderConfigurer`、Boot 的自动配置解析 | 解析 `@Configuration` / `@ComponentScan` / `@Import` / `@Bean`，注册全部用户与自动配置的 `BeanDefinition`，替换 `${...}` 占位符 |
| 6 装后置处理器 | `registerBeanPostProcessors` | `AutowiredAnnotationBeanPostProcessor`、`CommonAnnotationBeanPostProcessor`、`AnnotationAwareAspectJAutoProxyCreator`、事务 / 缓存 / 异步相关基础设施 |
| 7–8 基础设施 | `initMessageSource` / `initApplicationEventMulticaster` | 初始化国际化消息源与事件广播器 |
| 9 子类钩子 | `onRefresh` | Boot 的 `ServletWebServerApplicationContext` 创建并启动内嵌 Tomcat，`ReactiveWebServerApplicationContext` 创建 Netty |
| 10 注册监听器 | `registerListeners` | 把 `ApplicationListener` 挂到广播器，并补发早于广播器创建的早期事件 |
| 11 实例化 | `finishBeanFactoryInitialization` → `preInstantiateSingletons` | 实例化全部非懒加载单例；`BeanPostProcessor` 在这里织入 AOP 代理；完成 `SmartInitializingSingleton` 回调 |
| 12 收尾发布 | `finishRefresh` | 启动 `LifecycleProcessor`（`SmartLifecycle.start`）、清缓存、发布 `ContextRefreshedEvent` |

三个最值得记住的时点：

- **第 5 步 `invokeBeanFactoryPostProcessors`**：`ConfigurationClassPostProcessor` 在这一步解析 `@Configuration`、`@ComponentScan`、`@Import`、`@Bean`，把所有 `BeanDefinition` 注册进来。没有这一步，后面的容器里没有任何用户 Bean。
- **第 6 步 `registerBeanPostProcessors`**：事务、缓存、安全、异步、校验这些「看起来像框架魔法」的能力，全是在这里把对应的 `BeanPostProcessor` / `Advisor` 装进容器，等第 11 步实例化时织入代理。
- **第 9 步 `onRefresh`**：一个空钩子。`ServletWebServerApplicationContext` 在它的实现里创建并启动内嵌 Tomcat，`ReactiveWebServerApplicationContext` 对应创建 Netty —— 这就是 Boot 应用「容器 refresh 完端口已经在听」的原因。

两条收尾语义也值得记住：**`refresh()` 中途任何一步抛异常，`AbstractApplicationContext` 都会 `destroyBeans()` + `cancelRefresh()`**，销毁已创建的单例并释放锁，不会留下半成品容器；**`close()` 走 `doClose()`**，依次发布 `ContextClosedEvent`、停止 `Lifecycle`、销毁单例、关闭 `BeanFactory`。

方法签名与每个子步骤的源码见 [IoC 的 refresh 一节](/docs/CS/Framework/Spring/IoC.md?id=refresh)。

## Bean Lifecycle and Scopes

一个单例的一生可以分成两段：**先把图纸（`BeanDefinition`）定稿，再按图纸造实物**。所有扩展点都挂在这两段上，且两段的参与者互不重叠。

<div style="text-align: center;">

![一个 Bean 的两段人生](img/spring-bean-lifecycle.svg)

</div>

<p style="text-align: center;">图 6. 一个 Bean 的两段人生：上排改 BeanDefinition（图纸），下排造 Bean 实例（实物）；每一格右侧的小字是能插手这一步的扩展点。</p>

- **实例化与属性填充**：构造器注入、setter 注入、字段注入都在 `populateBean` 里完成。单例的循环引用靠三级缓存提前暴露引用解决；原型 Bean 的循环依赖直接抛 `BeanCurrentlyInCreationException`。
- **三级缓存各放什么**：`singletonObjects`（成品单例）→ `earlySingletonObjects`（已暴露的早期引用）→ `singletonFactories`（`ObjectFactory`，循环依赖时按需生成早期引用甚至早期代理）。构造器循环依赖无解，因为对象还没造出来就无法提前暴露。
- **初始化前 / 初始化后**：`BeanPostProcessor.postProcessBeforeInitialization` → `@PostConstruct` / `InitializingBean.afterPropertiesSet` / 自定义 `init-method` → `postProcessAfterInitialization`。AOP 代理就诞生在最后一个回调里——所以注入到别处的往往是代理对象。
- **`@PostConstruct` 谁在调**：`CommonAnnotationBeanPostProcessor`（它本身是一个 `BeanPostProcessor`）在 `postProcessBeforeInitialization` 里触发 `@PostConstruct`；7.x 里注解包已换成 `jakarta.annotation`。
- **销毁**：容器关停时按依赖逆序执行 `@PreDestroy` / `DisposableBean` / 自定义 `destroy-method`；原型 Bean 与外置对象容器不会替你回调。`@Bean` 的 `destroyMethod` 在 7.x 默认推断 `close` / `shutdown` 或 `AutoCloseable` 的无参方法。

完整的回调顺序（含 Aware 回调、BPP before / after、销毁三段）见 [IoC 的 Bean Lifecycle](/docs/CS/Framework/Spring/IoC.md?id=bean-lifecycle)，可创建的入口在 [getBean](/docs/CS/Framework/Spring/IoC.md?id=getbean) 与 [createBean](/docs/CS/Framework/Spring/IoC.md?id=createbean)。

## Extension Points

Spring 的「可扩展」不是一句口号：每个扩展点都对应容器生命周期里的一个确切位置。「动图纸 / 动实例 / 听事件 / 管生命周期 / 改构建产物」分好类，就不会在错误的地方写 `getBean`。

<div style="text-align: center;">

![Spring 扩展点地图](img/spring-extension-points.svg)

</div>

<p style="text-align: center;">图 7. 扩展点地图：左列是容器启动到构建期的时间线，右侧卡片第一行是接口名，第二行是它的典型用途。</p>

| 扩展点 | 介入时机 | 能改什么 | 典型例子 |
| :-- | :-- | :-- | :-- |
| `BeanFactoryPostProcessor` | `refresh()` 第 5 步 | 读改 `BeanDefinition`（不能实例化 Bean） | `PropertySourcesPlaceholderConfigurer`、自定义占位符替换 |
| `BeanDefinitionRegistryPostProcessor` | 第 5 步，且先于普通 BFPP 执行 | 向注册表注册 / 移除 `BeanDefinition` | `ConfigurationClassPostProcessor`、Mapper 扫描器 |
| `BeanPostProcessor` | 第 6 步注册；之后每次创建 Bean 都会回调 | 包装 Bean 实例（可返回代理） | `AutowiredAnnotationBeanPostProcessor`、`CommonAnnotationBeanPostProcessor`、`AnnotationAwareAspectJAutoProxyCreator` |
| `*Aware`（`BeanFactoryAware`、`EnvironmentAware`、`ApplicationContextAware` 等） | 实例化后、初始化前 | 拿到容器 / 环境 / 资源加载器 | 自定义组件获取容器能力 |
| `EnvironmentPostProcessor` | Boot 启动早期，容器刷新之前 | 向 `Environment` 加或改 `PropertySource` | 配置中心接入、随机值、解密配置 |
| `ApplicationContextInitializer` | `refresh()` 之前（Boot 在 `prepareContext` 调用） | 改 `ConfigurableApplicationContext` | 注册自定义作用域、加 `PropertySource` |
| `ImportSelector` / `ImportBeanDefinitionRegistrar` / `BeanRegistrar`（7.0） | `@Import` 解析时 | 批量注册 BeanDefinition | `@EnableXxx` 类注解、自动配置 |
| `ApplicationListener` / `@EventListener` | 事件发布时 | 响应容器与业务事件 | `ContextRefreshedEvent`、`ApplicationReadyEvent` |
| `SmartInitializingSingleton` | `refresh()` 第 11 步，全部非懒加载单例创建完之后 | 做「所有单例都已就绪」后的收尾初始化 | `preInstantiateSingletons` 末尾回调，适合替代在 BPP 里急切拿业务 Bean |
| `SmartLifecycle` | `finishRefresh` 启动、`close` 停止 | 随容器启停的资源 | 内嵌 Web 容器、消息监听容器 |
| `FactoryBean` / `SmartFactoryBean` | `getBean` 时（或类型判断时） | 产出复杂对象；`&name` 拿工厂本身 | `MapperFactoryBean`、`ProxyFactoryBean` |
| `FailureAnalyzer` | 启动失败时 | 把异常翻译成可读诊断 | 端口占用、Bean 冲突提示 |
| `RuntimeHints` / `AOT` 处理器 | 构建期 | 反射 / 资源 / 代理 / 序列化提示 | `@RegisterReflectionForBinding`、`BeanFactoryInitializationAotProcessor` |

四条实战纪律：

1. **BFPP 里不要 `getBean` 业务 Bean**：`BeanFactoryPostProcessor` 执行时 `BeanPostProcessor` 还没注册完，此时实例化的 Bean 不会经过自动装配、代理等后置处理，等于造出一个「半成品」。
2. **BPP 同理，别在 BPP 里急切依赖业务 Bean**：要拿其它 Bean 用 `ObjectProvider` / `@Lazy`，或者放到 `SmartInitializingSingleton` / `ApplicationRunner` 里做。
3. **后置处理器的顺序**：`ApplicationContext` 自动探测到的 `BeanPostProcessor` 按 `PriorityOrdered` → `Ordered` 排序，**`@Order` 注解对 BPP Bean 不生效**（要排序必须实现这两个接口）；编程式 `addBeanPostProcessor` 只看注册顺序。`BeanDefinitionRegistryPostProcessor` 先于普通 `BeanFactoryPostProcessor` 执行。多个切面 / Advisor 之间则用 `@Order` / `Ordered` 排序，值越小越在外层。
4. **`spring.factories` 与 `AutoConfiguration.imports` 各管一摊**：前者管 `ApplicationContextInitializer`、`EnvironmentPostProcessor`、`FailureAnalyzer` 等启动期 SPI；自动配置类从 Boot 3.0 起走 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，不要混用。

更早的注入点与 SPI 加载机制见 [SPI](/docs/CS/Framework/Spring/SPI.md)；AOT 的扩展点见 [AOT](/docs/CS/Framework/Spring/AOT.md)。

## AOP and Proxies

代理是容器在初始化后回调里加的一层包装。**声明式事务、缓存、异步、方法安全、方法校验，全部是同一个机制的不同 Advisor**；理解了代理对象怎么生成、拦截链怎么排，这些能力就只剩「注解解析成什么 Advisor」的区别。

<div style="text-align: center;">

![AOP 拦截链与自调用失效示意](img/spring-proxy-chain.svg)

</div>

<p style="text-align: center;">图 8. AOP 拦截链：左图是经过代理对象的正常调用，Advisor 按 order 从外到内包裹目标方法；右图是同类 this 自调用直接绕过代理。</p>

- **代理在什么时候生成**：`@EnableAspectJAutoProxy`（Boot 默认开启，除非 `spring.aop.auto=false`）注册 `AnnotationAwareAspectJAutoProxyCreator`，它继承自 `AbstractAutoProxyCreator`（一个 `BeanPostProcessor`）。`postProcessAfterInitialization` 里的 `wrapIfNecessary` 决定这个 Bean 要不要被代理；发生循环依赖时，`getEarlyBeanReference` 会提前把代理暴露出去，保证借给别人的是同一个代理对象。
- **JDK 代理还是 CGLIB**：目标类实现了接口且 `proxyTargetClass=false` → JDK 动态代理（只代理接口方法）；没有接口或 `proxyTargetClass=true` → CGLIB 生成子类。**Boot 自 2.x 起 `spring.aop.proxy-target-class` 默认 `true`**，统一走 CGLIB，避免「按接口注入 vs 按类注入」的混乱；代价是 `final` 类无法代理、`final` / `private` / `static` 方法拦不到。
- **`@Aspect` → Advisor → Interceptor**：切面类由 `AnnotationAwareAspectJAutoProxyCreator` 解析成 `Advisor` 列表；`AdvisorAdapter` 把每条 `Advice` 适配成 `MethodInterceptor`；多个 Advisor 按 `@Order` / `Ordered` 排序，**order 值越小越在外层**，形成 `TransactionInterceptor → CacheInterceptor → 自定义切面` 这样的嵌套结构。
- **切点表达式**：常用写法是 `execution(* com.example..service..*(..))`、`@annotation(org.springframework.transaction.annotation.Transactional)`、`within(...)`、`bean(*Service)`；虽然表达式是 AspectJ 语法，但 Spring AOP 的织入点在运行期，只有方法执行连接点。
- **Spring AOP 与 AspectJ 的边界**：Spring AOP 是「运行期代理」，只拦截容器管理的 Bean，只支持方法执行；AspectJ 的编译期 / 加载期织入能拦字段访问与构造器，也能织入非 Spring 对象。Spring 只复用 AspectJ 的切点表达式语法与 `@Aspect` 注解，默认不启用 `aspectjweaver` 织入；需要字段 / 构造器增强时，才考虑 `@EnableLoadTimeWeaving` 或原生 AspectJ。
- **自调用怎么解**：把逻辑拆到另一个 Bean 走代理调用；注入自身（`@Autowired` 自己，或 `ObjectProvider` 拿自身）；`@EnableAspectJAutoProxy(exposeProxy = true)` 后用 `AopContext.currentProxy()`；或者在框架侧用 `@Async`/`@Transactional` 的 `self` 注入模式。`@Aspect` 类本身不是 Advisor，切面 Bean 自身也不会被自动代理。
- **AOT / Native**：运行期代理需要生成字节码，GraalVM native image 下要在构建期（AOT）确定代理类，见 [AOT](/docs/CS/Framework/Spring/AOT.md) 与 [AOP](/docs/CS/Framework/Spring/AOP.md) 的 AOT 说明。

类型地图、Advisor 体系、ProxyFactory 与创建代理的源码细节见 [AOP](/docs/CS/Framework/Spring/AOP.md)。

## Web Request Path

Servlet 栈的入口是 `DispatcherServlet`：它自己不写业务，只把请求依次交给一组可替换的策略组件。理解这条主线，比记「九大组件」的名字有用得多。

<div style="text-align: center;">

![一次 Spring MVC 请求](img/spring-mvc-dispatch.svg)

</div>

<p style="text-align: center;">图 9. 一次 Spring MVC 请求：左列是 doDispatch 的顺序阶段，右列虚线框是该阶段委托的策略组件；拦截器在 4 前 / 5 后 / 6 收尾介入。</p>

- **上下文分层**：`WebApplicationContext` 以 ServletContext 为锚；传统 war 部署可以是「根上下文（Service / Repository）+ 子上下文（Controller）」两层，Boot 默认只有一层。`DispatcherServlet` 在自己的子上下文里找不到 Bean 时会沿 `parent` 链向上委托。
- **配置入口**：`WebMvcConfigurer` 是 MVC 的定制接口（拦截器、参数解析器、消息转换器、格式化器、CORS、静态资源处理都由它注册）；Boot 应用不要加 `@EnableWebMvc`，否则会关闭 `WebMvcAutoConfiguration` 的默认值，改由手写配置全盘接管。
- **路径匹配**：`PathPattern` 取代 `AntPathMatcher` 成为 HTTP 映射的默认解析器（后者在 7.x 已弃用）；路由条件还包括 method、params、headers、consumes / produces 以及 7.0 引入的 API 版本。
- **拦截器三段**：`HandlerInterceptor.preHandle` 正序进入（返回 `false` 直接短路）→ 调用 Controller → `postHandle` 逆序返回 → `afterCompletion` 逆序总执行（含异常路径）。拦截器由 `HandlerMapping` 放进 `HandlerExecutionChain`，与 Servlet 容器层的 `Filter` 不是同一层。
- **异步请求**：Controller 返回 `Callable` / `DeferredResult` / `WebAsyncTask` 时先释放容器线程，完成后再进入 `DispatcherServlet` 走一次 async dispatch；不是另起一条互不相干的路径。
- **异常与错误响应**：`@ControllerAdvice` 的 `HandlerExceptionResolver` 只接得到进入 `DispatcherServlet` 的异常；6.0 起支持 RFC 9457 的 `ProblemDetail`，容器级 404 由 Boot 的 `/error` 端点兜底。
- **响应式栈**：WebFlux 以 `DispatcherHandler` + `HandlerFunction` / `@Controller` 重写了同一条流水线，过滤器变为 `WebFilter`，阻塞式 `Servlet` 容器模型换成了 Reactor + 事件循环（见 [Reactive](/docs/CS/Framework/Spring/Reactive.md)）。

两条 Web 栈的边界放在一张表里：

| 维度 | Spring MVC（Servlet） | Spring WebFlux（Reactive） |
| :-- | :-- | :-- |
| 前端控制器 | `DispatcherServlet`（`Servlet.service`） | `DispatcherHandler`（`WebHandler.handle`） |
| 拦截 Filter / 请求上下文 | `jakarta.servlet.Filter`；`HttpServletRequest` + `ThreadLocal` | `WebFilter`；`ServerWebExchange` + Reactor `Context` |
| 线程模型 | 一请求一线程（可用 `spring.threads.virtual.enabled=true` 切虚拟线程） | 事件循环 + Reactor 调度器，少量线程撑并发 |
| 阻塞依赖 | JDBC / JPA / 阻塞 HTTP 客户端均可 | 需要 R2DBC / 响应式 Redis / `WebClient`，混用阻塞调用会卡事件循环 |

各环节细节见 [MVC](/docs/CS/Framework/Spring/MVC.md)、[webflux](/docs/CS/Framework/Spring/webflux.md)、[统一异常处理](/docs/CS/Framework/Spring/Exception.md)、[Validation](/docs/CS/Framework/Spring/Validation.md)；客户端调用见 [RestClient](/docs/CS/Framework/Spring/RestClient.md) 与 [WebClient](/docs/CS/Framework/Spring/WebClient.md)，契约文档见 [OpenAPI](/docs/CS/Framework/Spring/OpenAPI.md)，双向推送见 [WebSocket](/docs/CS/Framework/Spring/WebSocket.md)。

### Three Interception Layers

同一个 HTTP 请求在 Spring 应用里会经过三层拦截，找错层就会写出「看起来生效、其实没进来」的代码：

<div style="text-align: center;">

![三层拦截的分工](img/spring-interception-layers.svg)

</div>

<p style="text-align: center;">图 10. 三层拦截的分工：一个请求依次穿过 Servlet Filter、DispatcherServlet 的 HandlerInterceptor 与 Service Bean 的 AOP 代理，下排三栏是各自的作用范围、能拿到什么、拦不到什么与典型用途。</p>

| 层 | 谁注册 | 作用对象 | 能拿到什么 | 典型用途 |
| :-- | :-- | :-- | :-- | :-- |
| Servlet `Filter` | Servlet 容器 / Boot 的 `FilterRegistrationBean` | 所有进入容器的请求（含静态资源与不存在的路径） | `ServletRequest` / `ServletResponse` | 编码、CORS、安全过滤链、请求体缓存与包装、访问日志 |
| `HandlerInterceptor` | `WebMvcConfigurer.addInterceptors` | 命中了某个 Handler 的请求 | `HandlerMethod`、`ModelAndView`（`postHandle`） | 登录态校验、埋点、给 `Model` 补公共数据；`preHandle` 返回 `false` 立即短路 |
| AOP 拦截器（`Advisor`） | `@Aspect` / `@Transactional` / `@Cacheable` / `@PreAuthorize` 等 | 容器 Bean 的方法调用 | 方法参数、返回值、异常 | 事务、缓存、方法级安全、方法校验 |

记法：**Filter 在 `DispatcherServlet` 之前，Interceptor 在 `DispatcherServlet` 之内，AOP 在 Controller 调用的 Service Bean 上**。`@ControllerAdvice` 的 `@ExceptionHandler` 接住的是进入 `DispatcherServlet` 之后抛出的异常，Filter 里的异常与容器级 404 接不到（见 [Exception](/docs/CS/Framework/Spring/Exception.md)）。

### HTTP Clients and API Contract

服务端之外，Spring 也给了完整的 HTTP 客户端栈；7.x 的选型口径是「同步用 `RestClient`、响应式用 `WebClient`、声明式用 HTTP Interface」：

| 客户端 | 栈 | 状态与定位 |
| :-- | :-- | :-- |
| `RestTemplate` | 阻塞（Servlet 侧） | 老一代同步模板；**7.1 正式弃用，计划 8.0 移除**，存量代码迁移到 `RestClient` |
| `RestClient` | 阻塞 | 6.1 引入的同步 fluent 客户端；`retrieve()` 自动把 4xx / 5xx 转成 `RestClientResponseException`，`exchange()` 则把请求响应全交给回调 |
| `WebClient` | Reactive / 非阻塞 | 5.0 引入的响应式客户端，支持背压、`Mono` / `Flux` 与流式收发；订阅时执行过滤器链与连接器，超时、重试、过滤器在 Builder 上统一配置 |
| HTTP Interface | 两者皆可 | `@HttpExchange` / `@GetExchange` 标注接口，由 `HttpServiceProxyFactory` 生成代理；7.0 的 `@ImportHttpServices` 支持按组批量注册为 Bean |

`RestClient` 与 `WebClient` 的机制分别在 [RestClient](/docs/CS/Framework/Spring/RestClient.md) 和 [WebClient](/docs/CS/Framework/Spring/WebClient.md) 展开。搭配关系：服务端与客户端共用同一套 HTTP 消息转换（`HttpMessageConverter`）；API 契约与文档用 [OpenAPI](/docs/CS/Framework/Spring/OpenAPI.md)（springdoc-openapi 3.x）；实时双向通信见 [WebSocket](/docs/CS/Framework/Spring/WebSocket.md)（原生 WebSocket / STOMP）；调用链上的负载均衡、重试、熔断属于 Spring Cloud 层，见 [RestClient](/docs/CS/Framework/Spring/RestClient.md) 与 [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)。

## Data Access and Transactions

数据访问与事务是「代理 + 线程绑定资源」最典型的应用，也是 `@Transactional` 各种「看起来没生效」的根源。

- **数据访问的公共骨架**：`DataSource` 出连接，`JdbcTemplate` / `JdbcClient` 负责连接获取、参数绑定、异常翻译（`SQLExceptionTranslator` → `DataAccessException`）；`spring-orm` 把 JPA / Hibernate 的 `EntityManager` 纳入同一套事务资源管理。JDBC 执行管线、连接代理与 `JdbcTransactionManager` 见 [JDBC](/docs/CS/Framework/Spring/JDBC.md)，Repository 抽象、派生查询与投影见 [Data](/docs/CS/Framework/Spring/Data.md)，实体生命周期、懒加载与 N+1 见 [JPA](/docs/CS/Framework/Spring/JPA.md)。
- **声明式事务的三件套**：`@EnableTransactionManagement` 注册 `BeanFactoryTransactionAttributeSourceAdvisor`；它按方法上的 `@Transactional` 匹配并织入 `TransactionInterceptor`；拦截器委托 `PlatformTransactionManager`（`DataSourceTransactionManager` / `JpaTransactionManager` / `JtaTransactionManager`）完成 `getTransaction` → `proceed` → `commit` / `rollback`。
- **资源怎么绑到线程**：`TransactionSynchronizationManager` 把连接 / `EntityManager` 绑在当前线程的 `ThreadLocal` 上，同一线程里的 `JdbcTemplate` / `EntityManager` 直接复用；事务同步回调（`beforeCommit` → `beforeCompletion` → `afterCommit` / `afterCompletion`）也挂在这里，`@TransactionalEventListener` 的四个阶段就建立在它之上。
- **编程式事务与属性旋钮**：`TransactionTemplate.execute(status -> ...)`（或 `TransactionCallbackWithoutResult`）封装了 `getTransaction` → 回调 → `commit` / `rollback`，不需要代理，适合批处理循环与需要在事务内显式 `setRollbackOnly()` 的场景；`PlatformTransactionManager` 也可直接操作 `TransactionStatus`。`TransactionDefinition` 的四个旋钮：传播（propagation）、隔离级别（isolation，默认 `DEFAULT` 跟随数据库）、超时（timeout，默认 -1 不限）、只读提示（readOnly，默认 false）。`@Transactional` 的默认值正是 `REQUIRED` + `DEFAULT` + `timeout=-1` + `readOnly=false`，回滚只认 `RuntimeException` / `Error`。
- **响应式事务**：WebFlux / R2DBC 没有「当前线程」承载事务，状态放在 Reactor `Context` 里，由 `ReactiveTransactionManager` 与 `TransactionalOperator` 负责；`@Transactional` 方法返回 `Mono` / `Flux` 时，所有数据访问必须在同一条响应式流水线里，切线程或另起 `Context` 会丢事务，`@TransactionalEventListener` 也不与响应式事务配合。
- **连接与长事务**：Boot 默认连接池是 HikariCP（`spring.datasource.hikari.*`）；事务从 `getTransaction` 起就占住一条连接直到提交 / 回滚，把远程调用、MQ 发送、大批量循环放进事务，等于让连接空转甚至耗尽连接池——最常见的生产雪崩源头之一。

传播行为决定「复用还是新建」，直接决定了回滚边界：

<div style="text-align: center;">

![事务传播行为：REQUIRED / REQUIRES_NEW / NESTED 及另外四种](img/spring-tx-propagation.svg)

</div>

<p style="text-align: center;">图 11. 事务传播行为：左三列是 REQUIRED、REQUIRES_NEW、NESTED 的回滚边界，底排是 SUPPORTS、NOT_SUPPORTED、MANDATORY、NEVER 四种「不新建也不加入」的选择。</p>

| 传播行为 | 语义 | 典型场景与坑 |
| :-- | :-- | :-- |
| `REQUIRED`（默认） | 已有事务就加入，没有就新建 | 内层抛异常把事务标成 rollback-only；外层即使 catch 住，提交时仍抛 `UnexpectedRollbackException` |
| `REQUIRES_NEW` | 挂起当前事务，新建一个独立事务 | 日志 / 通知失败不回滚主流程；内外层同时占两条连接，连接池小的时候容易耗尽 |
| `NESTED` | 在当前事务内建保存点，回滚到保存点 | 同一连接、不是新事务；依赖保存点支持（JDBC `DataSourceTransactionManager` 支持，JTA 不支持） |
| `SUPPORTS` | 有事务就加入，没有就以非事务执行 | 查询辅助方法 |
| `NOT_SUPPORTED` | 挂起当前事务，以非事务执行 | 大报表查询，避免长事务占着连接 |
| `MANDATORY` | 必须在已有事务中，否则抛 `IllegalTransactionStateException` | 强制「只能被事务方法调用」的内部方法 |
| `NEVER` | 必须没有事务，已有事务就抛异常 | 防止被误从事务方法里调用 |

- **代理边界**：自调用、`private` / `final` 方法、异常被 catch 后没有重新抛出、线程池里的新线程——都会绕过或脱离事务上下文。类上 `@Transactional(readOnly=true)` 只是给驱动与 Hibernate 的提示，不是强制只读。
- **事务事件**：`@TransactionalEventListener` 把监听器绑定到事务同步回调上，阶段依次是 `BEFORE_COMMIT` → `AFTER_COMMIT`（默认）→ `AFTER_ROLLBACK` / `AFTER_COMPLETION`；`fallbackExecution` 默认 `false`（事件发布处没有事务时监听器直接不执行，且不报错）。`AFTER_COMMIT` 阶段原事务已结束，此时直接写库不会提交，需要新事务要显式 `REQUIRES_NEW`（见 [Event](/docs/CS/Framework/Spring/Event.md)）。
- **多数据源**：Spring 不替你做跨库协调。读写分离 / 分库路由用 `AbstractRoutingDataSource` 在单个 `DataSource` 内按 key 切换真实数据源（事务仍在同一库内）；多库要么分事务管理器配合 `@Transactional("txManagerName")`，要么上 JTA / 本地消息表 + 最终一致，见 [Transaction 的多数据源一节](/docs/CS/Framework/Spring/Transaction.md?id=multi-datasource)。

JDBC 连接获取、资源关闭、异常翻译与 Boot 自动配置见 [JDBC](/docs/CS/Framework/Spring/JDBC.md)；事务抽象、传播与失效场景见 [Transaction](/docs/CS/Framework/Spring/Transaction.md)；缓存与事务叠加时的失效顺序见 [Cache](/docs/CS/Framework/Spring/Cache.md)；数据库 schema 演进见 [Migration](/docs/CS/Framework/Spring/Migration.md)。

## Cross-Cutting Capabilities

这些能力要么在初始化后回调里给 Bean 套一层代理（AOP），要么以 Filter / 事件监听器的形式接入容器——共同约束是：**只有经过代理 / 过滤器 / 事件的路径才会被拦截**（代理机制本身见 [AOP and Proxies](#aop-and-proxies)）。

### Security

Spring Security 的请求级安全是一条独立的 Servlet 过滤器链，方法级安全则回到 AOP 代理：

- **请求链**：Boot 注册的 `DelegatingFilterProxy` 把容器里的 `springSecurityFilterChain` 桥接到 Servlet 容器；`FilterChainProxy` 按 `securityMatcher` 顺序匹配第一条命中的 `SecurityFilterChain`，链上依次是 `SecurityContextHolderFilter`（用 `SecurityContextRepository` 延迟载入 `SecurityContext`；7.x 默认 `requireExplicitSave=true`，过滤器本身不自动保存，保存由认证成功处理器显式调用 `saveContext`）→ 认证过滤器（表单登录、HTTP Basic、Bearer Token、OAuth2 登录）→ `ExceptionTranslationFilter`（把认证 / 授权异常翻译成 401 / 403 或登录跳转）→ `AuthorizationFilter`（基于 `AuthorizationManager` 做 URL 授权）。
- **配置范式**：Security 7 移除了 `WebSecurityConfigurerAdapter`、`authorizeRequests`、`AntPathRequestMatcher`、`and()`，统一入口是 `SecurityFilterChain` Bean + lambda DSL，请求匹配用 `PathPatternRequestMatcher`。CSRF 默认开启；无 Cookie 的 Bearer API 通常显式关闭 CSRF 并设 `SessionCreationPolicy.STATELESS`，避免认证上下文或 `OAuth2AuthorizedClient` 写入 `HttpSession`。
- **方法级安全**：`@EnableMethodSecurity` 注册一组 AOP Advisor（`AuthorizationManagerBeforeMethodInterceptor` 等），支持 `@PreAuthorize` / `@PostAuthorize` / `@PreFilter` / `@PostFilter`；和 `@Transactional` 一样受「自调用不走代理」约束。
- **认证上下文**：`SecurityContextHolder` 默认用 `ThreadLocal` 保存认证信息；异步 / 响应式场景需要 Reactor `Context` 或 `DelegatingSecurityContext*` 包装，`@Async` 线程不会自动继承。
- OAuth2 Client / Resource Server / Authorization Server / OIDC（Authorization Server 自 7.0 起并入 Spring Security 主线）见 [OAuth](/docs/CS/Framework/Spring/OAuth.md) 及其子册 [Client](/docs/CS/Framework/Spring/OAuth/Client.md)、[Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)、[Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md)、[OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)；集群会话见 [Session](/docs/CS/Framework/Spring/Session.md)，过滤链与认证授权模型见 [Security](/docs/CS/Framework/Spring/Security.md) 及子册 [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md)、[Authentication](/docs/CS/Framework/Spring/Security/Authentication.md)、[Authorization](/docs/CS/Framework/Spring/Security/Authorization.md)、[WebSecurity](/docs/CS/Framework/Spring/Security/WebSecurity.md)、[Reactive](/docs/CS/Framework/Spring/Security/Reactive.md)、[Testing](/docs/CS/Framework/Spring/Security/Testing.md)。

### Events, Caching and Scheduling

- **事件模型**：`ApplicationEventPublisher.publishEvent` → `ApplicationEventMulticaster`（默认 `SimpleApplicationEventMulticaster`，同步、在发布线程内逐个调用）→ `ApplicationListener` / `@EventListener`。`@EventListener` 按方法参数类型匹配事件，支持 `condition` SpEL 与 `@Order`（值小的先执行），返回非空对象时还会被当作新事件继续发布；自 Spring 4.2 起事件可以是不继承 `ApplicationEvent` 的任意对象。
- **事务事件**：`@TransactionalEventListener` 把监听器挂到事务阶段上：`BEFORE_COMMIT`（仍在事务内，异常可阻断提交）→ `AFTER_COMMIT`（默认，发通知 / 清缓存 / 发 MQ）→ `AFTER_ROLLBACK` / `AFTER_COMPLETION`；`fallbackExecution` 默认 `false`，没有事务时监听器静默不执行。`AFTER_COMMIT` 已不在原事务内，写库要显式 `REQUIRES_NEW`，且不支持响应式事务（见 [Event](/docs/CS/Framework/Spring/Event.md)）。
- **异步与早期事件**：监听器方法加 `@Async` 并开启异步支持即可异步执行，但异常不再回传发布者，线程绑定的事务 / `SecurityContext` / MDC 也不会自动传递；`@EventListener` 要等监听器 Bean 创建后才注册，收不到 `ApplicationStartingEvent` 这类早期事件——早期事件要放进 `spring.factories` 或 `SpringApplication.addListeners()`（Boot 的完整事件表见 [Boot 的启动生命周期](/docs/CS/Framework/Spring_Boot/Spring_Boot.md?id=startup-lifecycle)）。
- **缓存**：`@EnableCaching` 注册 `BeanFactoryCacheOperationSourceAdvisor`，由 `CacheInterceptor` 织入；`@Cacheable` / `@CachePut` / `@CacheEvict` / `@Caching` 的 `key` / `condition` / `unless` 用 SpEL 求值，`CacheManager` 由 Boot 按 `spring.cache.type` 与 classpath 自动选（ConcurrentMap、Caffeine、Redis、JCache 等）。**缓存与事务的先后取决于两者 Advisor 的 order**：事务未提交就清缓存，并发读会把旧值重新写回；写库后清缓存应放到提交之后（`@TransactionalEventListener(AFTER_COMMIT)` 等），细节见 [Cache](/docs/CS/Framework/Spring/Cache.md)。
- **异步与调度**：`@Async` 默认 advice 模式是 `proxy`，只有经过代理的调用才异步；容器里有唯一的 `TaskExecutor` 时直接复用，否则 Boot 自动装配的 `ThreadPoolTaskExecutor` 默认核心 8 线程、队列容量 `Integer.MAX_VALUE`——任务堆积会延迟暴露。`@Scheduled` 默认的 `ThreadPoolTaskScheduler` 只有 1 个线程，多个定时任务会串行执行；需要并行要配 `spring.task.scheduling.pool.size` 或自定义 `TaskScheduler`。`spring.threads.virtual.enabled=true` 可让 Web、`@Async` 与调度全部跑在虚拟线程上；Quartz 集成见 [Task](/docs/CS/Framework/Spring/Task.md)。

### Validation and AOT

- **Validation**：Spring 自带 `Validator`（`validate(Object, Errors)`，适合业务规则）与 Jakarta Validation（`jakarta.validation` 约束注解 + Hibernate Validator 实现，适合声明式约束）两套。MVC 的参数校验走 `DataBinder` + `Validator`：`@Valid` / `@Validated` 触发级联校验，失败抛 `MethodArgumentNotValidException` / `HandlerMethodValidationException`；分组（`@Validated(Group.class)`）、自定义约束（`ConstraintValidator`）、消息国际化与统一错误响应见 [Validation](/docs/CS/Framework/Spring/Validation.md) 与 [Exception](/docs/CS/Framework/Spring/Exception.md)。方法级校验由 `MethodValidationPostProcessor` 经 AOP 代理实现，同样怕自调用。
- **AOT**：构建期（Boot 的 `process-aot`）先按正常流程跑一遍 `BeanFactory`（不真正启动 Web 容器），再由 `BeanFactoryInitializationAotContribution` / `BeanRegistrationAotContribution` 遍历 BeanDefinition，生成直接 `new`、直接调用工厂方法、显式注册代理的 Java 源码，输出到 `target/spring-aot/main/`，同时收集反射、资源、序列化、JDK 动态代理所需的可达性元数据。封闭世界假设带来几条硬约束：条件装配在构建期求值，运行时动态注册 Bean / 动态生成字节码 / 配置热刷新不兼容，反射与资源必须用 `RuntimeHintsRegistrar`（`@ImportRuntimeHints`）或 `@RegisterReflectionForBinding` 声明。AOT 也可只用于普通 JVM 部署来缩短启动，不一定要编成 native，细节见 [AOT](/docs/CS/Framework/Spring/AOT.md)。

## Startup Failure Triage

启动失败时先分清「哪一步炸的」：`refresh()` 第 5 步（配置解析）、第 6 步（后置处理器注册）、第 11 步（单例实例化），还是 Boot 的 `prepareContext` / `refreshContext` 之前。常见报错与第一反应：

| 现象 / 异常关键词 | 多半因为 | 先看哪里 |
| :-- | :-- | :-- |
| `NoSuchBeanDefinitionException` / `UnsatisfiedDependencyException` | 候选没注册：包没扫到、`@Profile` 未激活、`@Conditional` 不满足、漏了 `@Import`，或自动配置被排除 | Boot 的 `--debug` 看 `ConditionEvaluationReport`（`Positive / Negative matches`）或 `/actuator/conditions`；核对 `@ComponentScan` 范围与 `spring.autoconfigure.exclude` 里的新包名 |
| `NoUniqueBeanDefinitionException` | 同类型有多个候选，既没有 `@Primary` 也没用 `@Qualifier` / 参数名消歧 | 列出该类型的 Bean 名；给默认候选加 `@Primary`，或在注入点加 `@Qualifier` |
| `BeanCurrentlyInCreationException` | 循环依赖：构造器注入、`prototype` 循环，或 AOP 代理提前暴露冲突 | 改成 setter / 字段注入、`@Lazy` 注入代理，或拆环；见 [IoC 的三级缓存与循环依赖](/docs/CS/Framework/Spring/IoC.md) |
| `BeanDefinitionOverrideException` | 同名 BeanDefinition 重复注册；Boot 默认 `spring.main.allow-bean-definition-overriding=false` | 给 `@Bean` / `@Component` 改名，或显式打开覆盖（谨慎） |
| `BeanCreationException` 的 cause 指向 `@PostConstruct` / `init-method` | 初始化回调里抛异常（远程调用、缺配置、数据校验失败） | 沿 `InvocationTargetException` 往下找根因；把外部依赖检查前移，或改为懒加载 / 启动后执行 |
| `Could not resolve placeholder '...'` | 占位符 key 找不到，或 `@Value` 拼错 key（不做宽松绑定） | 对照 `Environment` 的来源顺序与 profile；检查 `@PropertySource`、配置中心是否在 refresh 前就绪 |
| `UnexpectedRollbackException` | 内层 `REQUIRED` 把共享事务标成 rollback-only，外层又试图提交 | 让异常继续外抛，或把内层改成 `REQUIRES_NEW`（见上方传播表） |
| 注解「不生效」（无报错） | 自调用绕过代理、方法 `private` / `final`、对象不是容器里的 Bean、`@Profile` 未激活 | 确认调用方手里是不是代理对象（`AopUtils.isAopProxy(...)` / `Advised`）；见 [AOP 与自调用](#aop-and-proxies) |
| 事务不回滚 / 异步不生效 | 异常被 catch 后没外抛、受检异常未配 `rollbackFor`、在 `@PostConstruct` 里调用、线程切换 | 见 [Transaction 的失效清单](/docs/CS/Framework/Spring/Transaction.md) 与 [Task 的 Async Invalidity](/docs/CS/Framework/Spring/Task.md)；在代理边界处断点 |
| 配置没生效 / 自动配置没装配 | 条件不满足、配置项不在 `@ConfigurationProperties` 上、profile 不对 | `--debug` / `/actuator/conditions`；Boot 4 注意 starter 与包名已改（见 [Spring Boot 的 Version Changes](/docs/CS/Framework/Spring_Boot/Spring_Boot.md?id=version-changes)） |

> [!TIP]
> Boot 应用启动失败时，`FailureAnalyzer` 会把常见异常翻译成带 action 的 `FailureAnalysis`（端口占用、Bean 冲突、配置缺失等）；排查自动配置优先用 `--debug` / `/actuator/conditions`，不要靠读启动日志猜。各扩展点的执行顺序见 [Extension Points](#extension-points)。

## How Boot and Cloud Build on Framework

Framework 提供机制，Boot 给默认值与装配，Cloud 把同一套机制延伸到分布式。三张枢纽页的对应关系可以这样记：

| 机制（Framework） | Boot 的装配（Spring Boot） | Cloud 的延伸（Spring Cloud） |
| :-- | :-- | :-- |
| `Environment` + `PropertySource` | `application.yml` / profile / 环境变量 / 配置绑定 `@ConfigurationProperties` | Config Server、Nacos / Consul 配置中心，往 `Environment` 里追加远程 PropertySource |
| `refresh()` + `onRefresh` | `SpringApplication.run` 驱动 `ServletWebServerApplicationContext` / `ReactiveWebServerApplicationContext`，内嵌 Tomcat / Netty | 网关、配置刷新、`@RefreshScope` 重新创建部分 Bean |
| `BeanDefinition` + 自动配置 SPI | `AutoConfiguration.imports` 按 classpath 条件装配；`@ConditionalOnClass` 等 | `DiscoveryClient`、`LoadBalancerClient` 等基础设施由自动配置注入 |
| `RestClient` / `HttpServiceProxyFactory`（7.0 的 `@ImportHttpServices`） | `RestClientAutoConfiguration`、`RestClient.Builder` | OpenFeign、LoadBalanced `RestClient` / `WebClient` |
| `RetryTemplate`（7.0 进 `spring-core`） | 通过 Boot 的属性暴露重试配置 | Resilience4j / Spring Cloud CircuitBreaker 抽象（`CircuitBreakerFactory`） |
| `BeanPostProcessor` + AOP 代理 | 事务、缓存、异步自动配置的 Advisor | 分布式追踪、灰度、限流等以 Filter / Interceptor / AOP 形式接入 |

> [!TIP]
> 排查「这个 Bean / 这个能力是谁装进来的」时：先看 Boot 的 `AutoConfiguration.imports` 与条件注解，再看 Cloud 子项目的自动配置，最后才回到 Framework 的 `ConfigurationClassPostProcessor`。三层定位清楚，基本不用读启动日志猜。

具体装配与分布式组件细节分别见 [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md) 与 [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)。

## Integration and Messaging

这些模块解决的是「同一个容器里的 Bean，如何与外部系统异步或批量地交换数据」，共用的抽象是 `Message` 与通道。

- [Spring AMQP](/docs/CS/Framework/Spring/AMQP.md)：`RabbitTemplate` 发送、`@RabbitListener` 接收、`RabbitAdmin` 声明队列与交换机；确认模式与重试决定消息是否丢。
- [Spring JMS](/docs/CS/Framework/Spring/JMS.md)：`JmsTemplate` / 7.0 新增的 `JmsClient` 发送，`@JmsListener` 与 `DefaultMessageListenerContainer` 异步消费；`sessionTransacted` 本地事务、XA 与确认模式决定是否丢消息 / 重复消费。
- [Spring for Apache Kafka](/docs/CS/Framework/Spring/Kafka.md)：`KafkaTemplate` 发送、`@KafkaListener` 消费；容器负责位点提交（默认 `AckMode.BATCH` 是 at-least-once）、重试与死信（`DefaultErrorHandler` / `@RetryableTopic`）；4.0 起支持 Share Consumer 的队列语义。
- [Spring Integration](/docs/CS/Framework/Spring/Integration.md)：企业集成模式（EIP）实现，用 Message / Channel / Endpoint 把过滤、转换、路由、拆分、聚合串成流水线，两端用适配器接外部系统。
- [Spring Batch](/docs/CS/Framework/Spring/Batch.md)：Job / Step / Chunk 批处理模型；Batch 6 默认改为内存 `JobRepository`，需要断点续跑必须显式引入 JDBC 元数据存储。
- [Spring Modulith](/docs/CS/Framework/Spring/Modulith.md)：用包结构表达单体内部模块边界，以 `@NamedInterface` 与 `allowedDependencies` 约束可见性，用 `verify()` 拦截越权与循环依赖；模块间以 `@ApplicationModuleListener` 发 `AFTER_COMMIT` 事件，由 Event Publication Registry 在同一业务事务内落库，并按 `PUBLISHED → PROCESSING → COMPLETED / FAILED → RESUBMITTED / ABANDONED` 状态机完成投递、重投与放弃；`@Externalized` 负责对外发布，`Documenter` 从同一份模块模型生成架构文档。

## Testing, AI and Extensibility

### Testing

`spring-test` 的核心是 **TestContext Framework**：`TestContextManager` + 一组有序的 `TestExecutionListener` 负责加载 `ApplicationContext`、依赖注入、测试事务、`@Sql` 脚本与安全上下文；对 JUnit Jupiter 而言入口是 `@ExtendWith(SpringExtension.class)`（Boot 的 `@SpringBootTest` 已隐含）。默认 JUnit 6。

| 关注点 | 机制 | 要点 |
| :-- | :-- | :-- |
| 上下文缓存 | `MergedContextConfiguration` 作为 key 缓存上下文（`spring.test.context.cache.maxSize`，默认 32，LRU 淘汰） | 配置类、profile、`@TestPropertySource`、`@MockitoBean` 等任何一项不同都会新建上下文；`@DirtiesContext` 的关闭与重建代价高，不要滥用 |
| 测试事务 | `TransactionalTestExecutionListener` | 测试方法上的 `@Transactional` 默认回滚；`@Commit` / `@Rollback(false)` 改为真实提交，`TestTransaction.start / commit / rollback` 手动控制；`@Sql` 用于准备数据。**`webEnvironment=RANDOM_PORT` 下不回滚**，请求线程里的事务自己提交 |
| Mock Bean | `@MockitoBean` / `@MockitoSpyBean`（Framework 6.2 引入） | 取代 Boot 的 `@MockBean` / `@SpyBean`（3.4 弃用、4.0 移除）；它们在上下文缓存里作为 overrides 参与 key |
| MVC 切片 | `MockMvc`（不起真实 Servlet 容器） | 断言状态码、视图、JSON、Flash；注意 `@WebMvcTest` 默认不扫描 `@Configuration`，自定义 `SecurityFilterChain` 等配置要用 `@Import` 带入 |
| 端到端 | `WebTestClient`（WebFlux）/ `RestTestClient`（Servlet，Boot 4 测试新默认） | 起真实端口时使用；`TestRestTemplate` 随 `RestTemplate` 一代迁移，细节见 [Test](/docs/CS/Framework/Spring/Test.md) 与 [Spring Boot 测试](/docs/CS/Framework/Spring_Boot/Test.md) |

切片测试的 starter 在 Boot 4 里按技术拆分（如 `spring-boot-starter-webmvc-test`、`spring-boot-starter-webflux-test`）；自定义 `TestExecutionListener` 用 `@TestExecutionListeners(mergeMode = MergeMode.MERGE_WITH_DEFAULTS)` 叠加到默认监听器上，而不是整组替换。

### Spring AI

[Spring AI](/docs/CS/Framework/Spring/AI.md) 把 Spring 的可移植性与依赖注入带入 AI 应用开发：`ChatClient` 统一模型调用，Advisors 复用 AOP 式的拦截链做记忆、RAG、日志与守卫，Tool Calling / MCP 把 Java 方法或外部工具暴露给模型；当前稳定线为 2.1 GA（1.x 时代的概览见本页子树，2.x 的 advisor 链与事件日志式会话模型见 [Spring AI 深挖](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)）。

### SPI and Auto-configuration Registration

[SPI](/docs/CS/Framework/Spring/SPI.md) 把「框架怎么发现扩展」讲全：`spring.factories` 仍是 `ApplicationContextInitializer`、`ApplicationListener`、`EnvironmentPostProcessor`、`FailureAnalyzer` 等启动期扩展的注册清单；**自动配置自 Boot 3.0 起改由 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 注册**（`ImportCandidates` 读取），两套清单不要混用。`AutoConfigurationImportSelector` 是 `DeferredImportSelector`，保证用户配置先于自动配置注册；条件不满足时自动配置安静退让，`--debug` 的 `ConditionEvaluationReport` 能看到每条判定。

## Version Changes

相对 6.x，7.x 一代会被代码直接感知的变化：

| 变更 | 生效版本 | 应对 |
| :-- | :-- | :-- |
| `javax.annotation` / `javax.inject` 注解不再支持 | 7.0 | 改用 `jakarta.annotation` / `jakarta.inject` |
| 空安全注解迁移到 JSpecify | 7.0 | 去掉 `org.springframework.lang` 的 JSR-305 注解 |
| API 版本化（MVC / WebFlux + 客户端） | 7.0 | `@GetMapping(..., version="1.1")`、`ApiVersionStrategy`、`ApiVersionInserter` |
| `spring-core` 内建重试 `org.springframework.core.retry` | 7.0 | `RetryTemplate`、`RetryPolicy`、`@Retryable`、`@ConcurrencyLimit`，不再强依赖 Spring Retry；细节见 [Retry](/docs/CS/Framework/Spring/Retry.md) |
| `spring-jms` 新增 `JmsClient`；`JmsGatewaySupport` / `MappingJackson2MessageConverter` 弃用 | 7.0 | 新代码用 `JmsClient` / `JmsTemplate` 注入与 `JacksonJsonMessageConverter`，见 [JMS](/docs/CS/Framework/Spring/JMS.md) |
| `HttpMessageConverters` 新 API；`@ImportHttpServices`；`BeanRegistrar` | 7.0 | 自定义消息转换器与 HTTP 接口分组注册有了官方入口 |
| JUnit 4 支持弃用 | 7.0 | 测试迁到 JUnit Jupiter / JUnit 6 |
| `AntPathMatcher` 在请求映射场景弃用 | 7.0 | 用 `PathPatternParser` / `PathPattern` |
| `RestTemplate`、`RestOperations`、`RestGatewaySupport` 等弃用 | **7.1** | 新代码用 `RestClient`；移除计划在 8.0 |
| HTTP `QUERY` 方法支持；可选支持 JPA 4.0 / Hibernate 8.0 | 7.1 | 按需启用；最低依赖提升到 Jackson 3.1、Hibernate ORM 7.4 |
| SpEL 表达式默认最大嵌套深度降到 200 | 7.1 | 超深表达式会被拒绝，避免解析耗尽 |

更远处的代际差异：Jakarta EE 11（Servlet 6.1 / Validation 3.1 / Persistence 3.2）、Jackson 3（`tools.jackson` 包名，`ObjectMapper` 由 `JsonMapper` 取代）、Boot 4 的自动配置模块拆分与 starter 改名，都在 [Boot 的 Version Changes](/docs/CS/Framework/Spring_Boot/Spring_Boot.md?id=version-changes) 中汇总。

## Common Pitfalls

1. **自调用绕过代理**：`@Transactional`、`@Cacheable`、`@Async`、`@PreAuthorize` 都依赖代理对象；同类内 `this.method()` 直接走原对象，注解不生效。
2. **异常被吞导致事务不回滚**：`@Transactional` 只在异常穿透代理边界时回滚；catch 后不重新抛出，事务照样提交。
3. **默认只对运行时异常回滚**：受检异常想触发回滚必须写 `rollbackFor = Exception.class`。
4. **`@Transactional` 加在 private / final 方法上**：代理拦不到；CGLIB 也拦不住 `private`。
5. **内层 `REQUIRED` 抛异常、外层 catch**：内层已把共享事务标成 rollback-only，外层提交时抛 `UnexpectedRollbackException`；要么让异常继续外抛，要么把内层改成 `REQUIRES_NEW`。
6. **`@Configuration(proxyBeanMethods=false)` 里互相调 `@Bean` 方法**：lite 模式下每次都是普通方法调用，会创建新对象，不再保证单例。
7. **事件监听器收不到早期事件**：`@EventListener` 注册在容器刷新之后；需要监听 `ApplicationStartingEvent` 这类早期事件，要放进 `spring.factories` 或 `SpringApplication.addListeners()`。
8. **`@TransactionalEventListener` 没有事务时不触发**：默认 `fallbackExecution=false`，发事件的方法没有事务，监听器就不会执行。
9. **把 `@Value` 当 `@ConfigurationProperties` 用**：`@Value` 只有精确占位符与 SpEL，不支持宽松绑定、嵌套对象 / 集合绑定与校验（`my-prop` 不会自动映射到驼峰字段 `myProp`）；一组前缀配置应改用 `@ConfigurationProperties`。
10. **`ApplicationEvent` 默认同步**：监听器慢会拖慢发布方；需要异步要显式配置 `ApplicationEventMulticaster` 与线程池。
11. **在 `@PostConstruct` 里调用代理方法**：此时代理可能尚未完全装配；需要初始化的代理调用放到 `ApplicationRunner` 或 `ContextRefreshedEvent` 之后。
12. **`@Async` 的线程池是隐式的**：容器里只有一个第三方 `TaskExecutor` 时它会接管所有 `@Async`；多个候选时必须用 `@Async("beanName")` 指定。
13. **把 `@ControllerAdvice` 当全局异常兜底**：它只接得住进入 `DispatcherServlet` 的异常，Filter 里抛出的异常与 404 走不到它。
14. **在 `BeanFactoryPostProcessor` / `BeanPostProcessor` 里 `getBean` 业务 Bean**：业务 Bean 会提前实例化，跳过后续后置处理器，甚至拿到未代理的原对象。
15. **单例里注入 prototype 只注入一次**：每次拿到的都是同一个实例；需要 `ObjectProvider`、`@Lookup` 或作用域代理。
16. **WebFlux 里用 ThreadLocal**：`SecurityContextHolder`、普通事务同步器都依赖线程本地，Reactor 线程切换后会丢；用 Reactor `Context` 与 `Delegating*` 包装。
17. **`@Scheduled` 默认单线程**：Boot 自动配置的 `ThreadPoolTaskScheduler` 默认池大小是 1，多个定时任务串行执行，一个慢任务拖住全部；需要并行配 `spring.task.scheduling.pool.size` 或自定义 `TaskScheduler`。
18. **`@ConfigurationProperties` 类没有注册**：只有注解、既没 `@Component` 也没 `@EnableConfigurationProperties(MyProps.class)` / `@ConfigurationPropertiesScan` 时，它不会成为 Bean，绑定也不生效；注入时表现为找不到 Bean。
19. **启动后再改 profile / `Environment`**：`@Profile`、`@Conditional` 在 BeanDefinition 注册期就求值，`refresh()` 之后修改激活 profile 既不会补注册 Bean，也不会删掉已有 Bean；动态刷新走 Cloud 的 `@RefreshScope` 或显式重建。
20. **`classpath*:` 一次命中多份文件**：7.1 起 `Resource.getInputStream()` 对多份资源返回合并拼接流，直接按单个 XML / JSON 解析会失败；改用 `consumeContent(...)` 逐个文件回调。

## How to read this subtree

主线只有两条半：**容器（refresh + Bean 生命周期）**、**代理（AOP + 事务/缓存/安全/异步）**，以及沿容器能力展开的 **Web 请求线**。按目的选顺序：

| 目的 | 阅读顺序 |
| :-- | :-- |
| 打牢地基 | [IoC](/docs/CS/Framework/Spring/IoC.md) → [Environment](/docs/CS/Framework/Spring/Environment.md) → [Resource](/docs/CS/Framework/Spring/Resource.md) → [SpEL](/docs/CS/Framework/Spring/SpEL.md) → [AOP](/docs/CS/Framework/Spring/AOP.md) → [Transaction](/docs/CS/Framework/Spring/Transaction.md) → [Retry](/docs/CS/Framework/Spring/Retry.md) |
| 写好后端接口 | [MVC](/docs/CS/Framework/Spring/MVC.md) → [Exception](/docs/CS/Framework/Spring/Exception.md) → [Validation](/docs/CS/Framework/Spring/Validation.md) → [RestClient](/docs/CS/Framework/Spring/RestClient.md) → [WebClient](/docs/CS/Framework/Spring/WebClient.md) → [OpenAPI](/docs/CS/Framework/Spring/OpenAPI.md) |
| 数据层选型与调优 | [JDBC](/docs/CS/Framework/Spring/JDBC.md) → [Data](/docs/CS/Framework/Spring/Data.md) → [JPA](/docs/CS/Framework/Spring/JPA.md) → [Transaction](/docs/CS/Framework/Spring/Transaction.md) → [Cache](/docs/CS/Framework/Spring/Cache.md) → [Migration](/docs/CS/Framework/Spring/Migration.md) |
| 响应式与并发 | [Reactive](/docs/CS/Framework/Spring/Reactive.md) → [webflux](/docs/CS/Framework/Spring/webflux.md) → [Task](/docs/CS/Framework/Spring/Task.md) |
| 接入外部系统 | [AMQP](/docs/CS/Framework/Spring/AMQP.md) / [JMS](/docs/CS/Framework/Spring/JMS.md) / [Kafka](/docs/CS/Framework/Spring/Kafka.md) / [Integration](/docs/CS/Framework/Spring/Integration.md) / [Batch](/docs/CS/Framework/Spring/Batch.md) / [Modulith](/docs/CS/Framework/Spring/Modulith.md) |
| 安全与认证 | [Security](/docs/CS/Framework/Spring/Security.md) → [OAuth](/docs/CS/Framework/Spring/OAuth.md) → [Session](/docs/CS/Framework/Spring/Session.md) |
| 平台与工程化 | [Test](/docs/CS/Framework/Spring/Test.md) → [AOT](/docs/CS/Framework/Spring/AOT.md) → [SPI](/docs/CS/Framework/Spring/SPI.md) → [Event](/docs/CS/Framework/Spring/Event.md) → [AI](/docs/CS/Framework/Spring/AI.md) |

### Topic Coverage Map

本子树的各专题页与两个兄弟枢纽，全部可以按六条线归位（每条线内按推荐顺序排列；按层导航的完整目录见 [Spring 目录索引](/docs/CS/Framework/Spring/README.md)）：

| 主题线 | 专题页 | 覆盖内容 |
| :-- | :-- | :-- |
| 容器内核 | [IoC](/docs/CS/Framework/Spring/IoC.md)、[AOP](/docs/CS/Framework/Spring/AOP.md)、[Environment](/docs/CS/Framework/Spring/Environment.md)、[Resource](/docs/CS/Framework/Spring/Resource.md)、[SpEL](/docs/CS/Framework/Spring/SpEL.md)、[Event](/docs/CS/Framework/Spring/Event.md)、[Exception](/docs/CS/Framework/Spring/Exception.md)、[SPI](/docs/CS/Framework/Spring/SPI.md)、[Retry](/docs/CS/Framework/Spring/Retry.md) | BeanDefinition / BeanFactory / ApplicationContext、refresh 与生命周期、代理与切面、配置与环境、类型转换与绑定、资源与表达式、事件与统一异常、扩展点加载、进程内重试与并发限制 |
| Web 与客户端 | [MVC](/docs/CS/Framework/Spring/MVC.md)、[webflux](/docs/CS/Framework/Spring/webflux.md)、[Reactive](/docs/CS/Framework/Spring/Reactive.md)、[RestClient](/docs/CS/Framework/Spring/RestClient.md)、[WebClient](/docs/CS/Framework/Spring/WebClient.md)、[WebSocket](/docs/CS/Framework/Spring/WebSocket.md)、[OpenAPI](/docs/CS/Framework/Spring/OpenAPI.md)、[Validation](/docs/CS/Framework/Spring/Validation.md) | DispatcherServlet / doDispatch、WebFlux 与 Reactor Context、同步 / 响应式 HTTP 客户端与 HTTP Interface、STOMP / WebSocket、契约文档、参数与方法校验 |
| 数据与事务 | [JDBC](/docs/CS/Framework/Spring/JDBC.md)、[Data](/docs/CS/Framework/Spring/Data.md)、[JPA](/docs/CS/Framework/Spring/JPA.md)、[Transaction](/docs/CS/Framework/Spring/Transaction.md)、[Cache](/docs/CS/Framework/Spring/Cache.md)、[Migration](/docs/CS/Framework/Spring/Migration.md) | JDBC 执行管线 / 异常翻译 / 连接代理、Spring Data Repository 与 R2DBC、JPA / Hibernate 会话与 N+1、声明式 / 编程式事务与传播、缓存抽象、Flyway / Liquibase schema 迁移 |
| 安全与会话 | [Security](/docs/CS/Framework/Spring/Security.md)、[OAuth](/docs/CS/Framework/Spring/OAuth.md)、[Session](/docs/CS/Framework/Spring/Session.md) | Security 7 过滤链与 lambda DSL、方法安全、OAuth2 Client / Resource Server / Authorization Server、Redis / JDBC 集群会话 |
| 集成与批处理 | [AMQP](/docs/CS/Framework/Spring/AMQP.md)、[JMS](/docs/CS/Framework/Spring/JMS.md)、[Kafka](/docs/CS/Framework/Spring/Kafka.md)、[Integration](/docs/CS/Framework/Spring/Integration.md)、[Batch](/docs/CS/Framework/Spring/Batch.md)、[Task](/docs/CS/Framework/Spring/Task.md)、[Modulith](/docs/CS/Framework/Spring/Modulith.md) | RabbitMQ 模板与监听、JMS 模板与监听容器 / 确认与事务、Kafka 容器与位点语义、EIP 流水线、Chunk 批处理、@Async / @Scheduled / Quartz、模块化单体边界、事件发布注册表（完成 / 重投 / 放弃）与事件外发 |
| 工程化与进阶 | [Test](/docs/CS/Framework/Spring/Test.md)、[AOT](/docs/CS/Framework/Spring/AOT.md)、[AI](/docs/CS/Framework/Spring/AI.md)、[Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)、[Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md) | TestContext 与切片测试、AOT / GraalVM native、Spring AI 抽象、Boot 的自动配置与运维、Cloud 的分布式原语与配置中心 |

## Links

- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Spring 目录索引](/docs/CS/Framework/Spring/README.md)
- [IoC](/docs/CS/Framework/Spring/IoC.md)
- [AOP](/docs/CS/Framework/Spring/AOP.md)
- [Environment](/docs/CS/Framework/Spring/Environment.md)
- [Retry](/docs/CS/Framework/Spring/Retry.md)
- [JMS](/docs/CS/Framework/Spring/JMS.md)
- [JDBC](/docs/CS/Framework/Spring/JDBC.md)
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)

## References

1. [Spring Framework Reference](https://docs.spring.io/spring-framework/reference/)
2. [Spring Framework 7.1 Javadoc](https://docs.spring.io/spring-framework/docs/current/javadoc-api/)
3. [Spring Framework (GitHub)](https://github.com/spring-projects/spring-framework)
4. [The state of HTTP clients in Spring](https://spring.io/blog/2025/09/30/the-state-of-http-clients-in-spring/)
5. [Spring 中文文档](https://springdoc.cn/)

## Introduction

IoC（Inversion of Control，控制反转）把对象的创建、依赖装配和生命周期管理从业务代码反转给容器。Spring 的 IoC 容器不是单一类，而是一条清晰的分工链：`BeanDefinition` 保存“怎么造一个 Bean”的元数据，`BeanFactory` 负责按名称、类型和生命周期创建与查找 Bean，`ApplicationContext` 在其上叠加环境、事件、资源、国际化与自动后处理设施，刷新阶段再把两者串成可运行的上下文。

阅读本篇可以抓住三条主线：

1. **定义从哪里来**：注解配置、组件扫描、XML、编程式注册如何变成 `BeanDefinition`，以及 `ConfigurationClassPostProcessor` 如何展开 `@Configuration`、`@Import` 和 `@Bean`。
2. **容器如何启动**：`refresh()` 的各阶段做了什么，哪些扩展点运行在 BeanDefinition 阶段，哪些运行在实例化阶段。
3. **Bean 如何被创建**：`getBean()` → 三级缓存 → `createBean()` → `doCreateBean()` → `populateBean()` → `initializeBean()`，以及依赖注入、循环引用和销毁回调的边界条件。

> 源码基线：`spring-beans`、`spring-context`、`spring-core`、`spring-expression`、`spring-aop` **7.1.1** 官方源码。正文中的源码片段均取自该版本，并在片段前后用中文解释其作用；不引用源码行号，便于升级时按方法名复核。

## Bean Overview

Spring 容器管理的对象在运行期叫 Bean；在创建 Bean 之前，容器先持有它的元数据描述。Bean 的三类基本信息——定义、作用域和名称——决定了容器怎样注册、何时创建以及如何找到它。

### Bean Definition

`BeanDefinition` 是 Bean 的元数据接口，不是 Bean 实例。它描述一个对象如何被创建、如何注入依赖、是否单例、是否懒加载、是否参与自动装配以及销毁时调用哪个方法。常见实现如下：

| 实现 | 典型来源 | 说明 |
| :-- | :-- | :-- |
| `GenericBeanDefinition` | 编程式注册、部分 XML 解析 | 通用的一站式定义，支持父定义与普通属性 |
| `RootBeanDefinition` | 合并后的运行期定义、`@Bean` 方法解析 | 容器在创建 Bean 前把定义合并成 Root 定义并缓存 |
| `AnnotatedGenericBeanDefinition` | `register(Class...)`、`registerBean(...)` | 带注解元数据的定义 |
| `ScannedGenericBeanDefinition` | `@ComponentScan` 或 `ClassPathBeanDefinitionScanner` | 扫描类路径得到的注解定义 |
| `ConfigurationClassBeanDefinition` | `@Bean` 方法、被导入的配置类 | `ConfigurationClassBeanDefinitionReader` 内部使用的 Root 定义子类 |

`BeanDefinition` 的主要元数据可以按用途记忆：

| 分类 | 关键属性或方法 | 作用 |
| :-- | :-- | :-- |
| 标识与继承 | `getBeanClassName()`、`getParentName()`、`isAbstract()` | 指定 Bean 类、父定义或抽象标记；抽象定义不能实例化 |
| 创建方式 | `getFactoryBeanName()`、`getFactoryMethodName()`、`getInstanceSupplier()` | 普通构造器、`@Bean` 工厂方法、静态工厂方法或 `Supplier` |
| 作用域与生命周期 | `getScope()`、`isLazyInit()`、`isSingleton()`、`isPrototype()`、`getDependsOn()`、`getInitMethodName()`、`getDestroyMethodName()` | 决定缓存策略、初始化时机和销毁行为 |
| 装配策略 | `isAutowireCandidate()`、`isPrimary()`、`isFallback()` | 控制按类型注入时的候选资格与优先级 |
| 构造参数与属性 | `getConstructorArgumentValues()`、`getPropertyValues()` | 构造器参数值与 setter 属性值，值对象可能是 Bean 引用、集合或表达式 |
| 角色与来源 | `getRole()`、`getResourceDescription()`、`getDescription()` | 区分应用 Bean 与基础设施 Bean，便于诊断 |
| 属性扩展 | `AttributeAccessor` | 存放框架内部标记，例如配置类候选、作用域代理、AOP 相关标记 |

`AbstractBeanDefinition` 提供默认值：作用域为空串时，合并定义阶段会补成 `singleton`；`lazyInit` 未显式设置时由容器按单例默认策略决定；`autowireCandidate` 默认为 `true`，`primary`、`fallback` 默认为 `false`，`role` 默认为 `ROLE_APPLICATION`。`RootBeanDefinition` 在合并父定义、覆盖属性后缓存，`AbstractBeanFactory` 会负责把 `GenericBeanDefinition` 或子定义变成可执行的 Root 定义。

### Bean Scope

作用域决定容器如何保存与复用实例：

| 作用域 | 实例数量 | 容器是否管理销毁 | 典型场景 |
| :-- | :-- | :-- | :-- |
| `singleton` | 每个容器（可含父容器）一个 | 是 | 无状态服务、配置、DAO、连接池封装 |
| `prototype` | 每次请求创建一个 | 否 | 有状态临时对象；销毁回调需业务自行处理 |
| `request` | 每个 HTTP 请求一个 | Web 容器生命周期 | Web 请求级上下文 |
| `session` | 每个 HTTP Session 一个 | Web 容器生命周期 | 用户会话状态 |
| `application` | 每个 `ServletContext` 一个 | Web 容器生命周期 | 应用级共享状态 |
| `websocket` | 每个 WebSocket 会话一个 | Web 容器生命周期 | WebSocket 会话对象 |

`request`、`session`、`application`、`websocket` 属于 Spring Web 模块提供的 Web 作用域，需要运行在 Web `ApplicationContext` 中；核心容器只认 `singleton` 与 `prototype`，其他名称必须对应已注册的 `Scope` 实现。

`prototype` 的一个常见误区是把它注入单例后以为每次调用都会换新对象。普通 `@Autowired` 只在单例创建时注入一次，之后拿到的是同一个 prototype 实例；需要按次获取时，应依赖 `ObjectProvider<T>`、使用 `@Lookup` 方法注入，或配置 `@Scope(value = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)` 生成作用域代理。`@Scope` 的作用域代理本质上是给注入点一个代理对象，每次方法调用时再从目标作用域 `get()` 真实实例。

容器通过 `Scope` 接口管理非单例作用域，核心方法是 `get(String name, ObjectFactory<?> objectFactory)`、`remove(String name)`、`registerDestructionCallback(String name, Runnable callback)` 和 `getConversationId()`。`CustomScopeConfigurer` 可以把自定义 `Scope` 注册进 BeanFactory；自定义作用域如果不注册销毁回调，容器就无法感知其中对象的生命周期。

### Bean Name

Bean 名称是容器内查找、依赖注入和覆盖判断的键。名称来源有明确优先级：

1. `@Component`、`@Service`、`@Repository`、`@Controller` 等构造型注解的 `value`，或 `@Bean(name = ...)` / `@Bean("...")` 显式指定的名称；
2. `@Bean` 方法未指定名称时，默认使用**方法名**；
3. 注解类未指定名称时，由 `AnnotationBeanNameGenerator` 按短类名首字母小写生成；XML 或通用 `BeanDefinition` 未指定名称时，由 `BeanDefinitionReaderUtils.generateBeanName` 生成类名并按需要追加 `#n` 保证唯一；
4. 一个 Bean 还可以通过 `BeanDefinitionHolder` 或 `registerAlias` 拥有多个别名。

`AnnotationBeanNameGenerator` 的默认命名逻辑在 7.1.1 中仍是短类名加首字母小写：

```java
protected String buildDefaultBeanName(BeanDefinition definition) {
    String beanClassName = definition.getBeanClassName();
    Assert.state(beanClassName != null, "No bean class name set");
    String shortClassName = ClassUtils.getShortName(beanClassName);
    return StringUtils.uncapitalizeAsProperty(shortClassName);
}
```

内部类会得到 `outerClassName.InnerClassName` 形式的名称，名称中的句点在某些按名称自动装配的场景下容易产生歧义；生产代码更推荐显式命名。`@Qualifier` 可以按限定符而非名称选择 Bean，`@Primary` 和 `jakarta.annotation.Priority` 则在多候选时参与优先级判断。

### Destroy Method

单例 Bean 的销毁由容器在上下文关闭或单例销毁时触发。调用顺序为：`DestructionAwareBeanPostProcessor.postProcessBeforeDestruction` → `DisposableBean.destroy()` → 自定义销毁方法。`@PreDestroy` 由 `CommonAnnotationBeanPostProcessor`（`DestructionAwareBeanPostProcessor` 的实现）处理；`@Bean(destroyMethod = "...")`、`InitializingBean`/`DisposableBean` 与 XML `destroy-method` 则是核心生命周期接口。

Spring 7.1.1 中 `@Bean` 的默认销毁推断位于 `DisposableBeanAdapter.inferDestroyMethodsIfNecessary`：

```java
static String @Nullable [] inferDestroyMethodsIfNecessary(Class<?> target, RootBeanDefinition beanDefinition) {
    String[] destroyMethodNames = beanDefinition.getDestroyMethodNames();
    if (destroyMethodNames != null && destroyMethodNames.length > 1) {
        return destroyMethodNames;
    }

    String destroyMethodName = beanDefinition.resolvedDestroyMethodName;
    if (destroyMethodName == null) {
        destroyMethodName = beanDefinition.getDestroyMethodName();
        boolean autoCloseable = AutoCloseable.class.isAssignableFrom(target);
        boolean executorService = ExecutorService.class.isAssignableFrom(target);
        if (AbstractBeanDefinition.INFER_METHOD.equals(destroyMethodName) ||
                (destroyMethodName == null && (autoCloseable || executorService))) {
            // Only perform destroy method inference in case of the bean
            // not explicitly implementing the DisposableBean interface
            destroyMethodName = null;
            if (!(DisposableBean.class.isAssignableFrom(target))) {
                if (executorService) {
                    destroyMethodName = SHUTDOWN_METHOD_NAME;
                    try {
                        // On JDK 19+, avoid the ExecutorService-level AutoCloseable default implementation
                        // which awaits task termination for 1 day, even for delayed tasks such as cron jobs.
                        // Custom close() implementations in ExecutorService subclasses are still accepted.
                        if (target.getMethod(CLOSE_METHOD_NAME).getDeclaringClass() != ExecutorService.class) {
                            destroyMethodName = CLOSE_METHOD_NAME;
                        }
                    }
                    catch (NoSuchMethodException ex) {
                        // Ignore - stick with shutdown()
                    }
                }
                else if (autoCloseable) {
                    destroyMethodName = CLOSE_METHOD_NAME;
                }
                else {
                    try {
                        destroyMethodName = target.getMethod(CLOSE_METHOD_NAME).getName();
                    }
                    catch (NoSuchMethodException ex) {
                        try {
                            destroyMethodName = target.getMethod(SHUTDOWN_METHOD_NAME).getName();
                        }
                        catch (NoSuchMethodException ex2) {
                            // no candidate destroy method found
                        }
                    }
                }
            }
        }
        beanDefinition.resolvedDestroyMethodName = (destroyMethodName != null ? destroyMethodName : "");
    }
    return (StringUtils.hasLength(destroyMethodName) ? new String[] {destroyMethodName} : null);
}
```

这段代码补上了旧笔记里容易被忽略的边界：

- 方法开头先检查 `beanDefinition.getDestroyMethodNames()`：如果已经显式配置多个销毁方法，直接返回数组，不再做推断；推断结果会缓存在 `beanDefinition.resolvedDestroyMethodName`，避免重复反射。
- 推断范围不只是 `AutoCloseable`：`ExecutorService` 有自己的分支。JDK 19+ 的 `ExecutorService` 继承 `AutoCloseable`，但其接口默认 `close()` 可能等待任务终止很久，因此 7.1.1 默认优先 `shutdown()`，除非子类自己覆盖了 `close()`。
- 实现了 `DisposableBean` 的 Bean 不再参与推断，避免与 `destroy()` 重复；显式指定的 `destroyMethod` 仍然按显式名称调用。
- `destroyMethod = ""` 可以关闭默认推断；需要精确控制销毁时，明确写方法名或空字符串。最终如果 `destroyMethodName` 没有长度，方法返回 `null`，不登记自定义销毁方法。
- `RootBeanDefinition` 在 7.1 中支持多个销毁方法名（`getDestroyMethodNames()` 返回数组），但 `@Bean` 注解的 `destroyMethod` 属性仍是单个字符串，多方法通常来自编程式定义。
- 自定义销毁方法的返回值若是 `Future`，`DisposableBeanAdapter` 会等待其完成；异常通常记录告警而不是继续向外抛出，避免一个 Bean 的销毁失败阻断后续清理。`prototype` 的销毁不由容器管理，即使实现了 `DisposableBean`，容器也不会在 `close()` 时统一调用。

## Container Overview

Spring 的 IoC 容器由两个核心接口体现：`BeanFactory` 提供 Bean 配置、创建和查找的基础能力；`ApplicationContext` 是 `BeanFactory` 的子接口，在其上增加环境、国际化、事件、资源加载、生命周期处理器和上下文刷新机制。理解两者的差别，关键不是“谁能 getBean”，而是“谁负责把一整套企业级基础设施装配起来”。

### BeanFactory

`BeanFactory` 是访问容器的根接口。它本身不负责自动发现 XML、注解或配置类，也不自动注册 `BeanPostProcessor`；这些是 `ApplicationContext` 及其实现类在刷新过程中完成的。直接使用 `DefaultListableBeanFactory` 时，需要自行注册 `BeanDefinition`、添加后处理器并调用 `preInstantiateSingletons()`，否则单例只会在第一次 `getBean()` 时按需创建。

<div style="text-align: center;">

![BeanFactory 接口家族](img/ioc-beanfactory-hierarchy.svg)

</div>

<p style="text-align: center;">图 1. BeanFactory 接口家族：从根接口 BeanFactory 到可列举、可配置、可自动装配的扩展接口，右端是 DefaultListableBeanFactory 这个注册与解析中心。</p>

7.1.1 的 `BeanFactory` 除了经典的 `getBean(String)`、`getBean(Class<T>)`、`containsBean`、`isSingleton`、`isPrototype`、`isTypeMatch`、`getType` 之外，还提供带 `ParameterizedTypeReference<T>` 的类型安全查询，以及 `getBeanProvider` 系列方法。常用的能力分级如下：

- `BeanFactory`：按名称或类型获取 Bean、判断作用域和类型、`getAliases`；
- `ListableBeanFactory`：枚举 Bean 名称、按类型找多个 Bean、获取类型到名称的映射；
- `HierarchicalBeanFactory`：访问父容器；
- `ConfigurableBeanFactory`：注册单例、后处理器、作用域、类型转换器、嵌入值解析器；
- `ConfigurableListableBeanFactory`：配置冻结、预实例化单例、元数据缓存等容器级操作；
- `DefaultListableBeanFactory`：同时实现注册表与解析中心，是绝大多数 `ApplicationContext` 内部真正持久的 BeanFactory。

### ApplicationContext

`ApplicationContext` 继承了 `BeanFactory` 的 Bean 管理能力，并额外提供：

- `EnvironmentCapable`：统一的 `Environment`、Profile 与属性源；
- `MessageSource`：国际化消息解析；
- `ApplicationEventPublisher`：容器事件发布；
- `ResourcePatternResolver`：资源路径解析；
- `Lifecycle` 与 `LifecycleProcessor`：运行时启停；
- `ApplicationListener` 自动注册、国际化、事件多播器、资源编辑器等基础设施。

<div style="text-align: center;">

![ApplicationContext 实现家族](img/ioc-applicationcontext-hierarchy.svg)

</div>

<p style="text-align: center;">图 2. ApplicationContext 实现家族：上半部分是通用与 Web 上下文抽象，下半部分是面向独立应用、注解配置和 Web 部署的具体实现，右侧连着 refresh 驱动的容器生命周期。</p>

常见实现要按“是否支持重复刷新”区分：

- `AnnotationConfigApplicationContext`、`GenericApplicationContext` 面向注解或编程式注册；`refresh()` 之后不能再次刷新，重复调用会抛出 `IllegalStateException`（`refreshBeanFactory()` 内部检查）。
- `ClassPathXmlApplicationContext`、`FileSystemXmlApplicationContext`、`XmlWebApplicationContext` 等可刷新上下文继承 `AbstractRefreshableApplicationContext`；再次刷新会先销毁旧的内部 BeanFactory，再基于配置重新创建。
- Web 场景：Spring Framework 提供 `AnnotationConfigWebApplicationContext`、`GenericWebApplicationContext` 等；Spring Boot 通常使用 `AnnotationConfigServletWebServerApplicationContext` 或 `ServletWebServerApplicationContext`，并在 `onRefresh()` 阶段创建和启动嵌入式 Web 服务器。

需要纠正一个常见说法：`refresh()` 不是“销毁整个 ApplicationContext 并新建一个上下文对象”。它刷新的是当前上下文内部的 BeanFactory 与单例状态；刷新失败时会调用 `destroyBeans()` 清理已经创建的单例，但上下文对象本身仍然存在。能否再次调用 `refresh()`，取决于具体上下文实现，而不是 `refresh()` 方法本身。

### FactoryBean

`FactoryBean<T>` 是“生产 Bean 的 Bean”。容器中注册的是工厂对象本身，但按名称普通 `getBean("name")` 拿到的是 `getObject()` 返回的产品；只有加前缀 `&` 查询，或者直接注入 `FactoryBean` 类型，才拿到工厂对象本身。

`FactoryBean<T>` 接口的方法可以按用途记成三项：

| 方法 | 默认行为 | 说明 |
| :-- | :-- | :-- |
| `getObject()` | 无默认实现 | 返回产品实例，允许返回 `null` |
| `getObjectType()` | 无默认实现 | 返回产品类型，允许返回 `null` |
| `isSingleton()` | 返回 `true` | 产品是否为单例；容器据此决定是否缓存 |

接口还定义了常量 `OBJECT_TYPE_ATTRIBUTE = "factoryBeanObjectType"`，供容器在无法直接实例化工厂时记录产品类型线索。

关键行为：

- `getObject()` 可以返回 `null`；容器会把它包装为 `NullBean` 占位对象，不要在业务代码里把 `NullBean` 当作真实实例使用。若工厂尚在创建过程中就返回 `null`，会抛出 `BeanCurrentlyInCreationException`。
- `getObjectType()` 应尽量在不创建产品的情况下返回类型，供按类型注入和 `getBeansOfType` 使用；返回 `null` 时，自动装配可能忽略这个 FactoryBean。
- 默认 `isSingleton()` 为 `true`，产品由 `FactoryBeanRegistrySupport` 缓存在 `factoryBeanObjectCache`；`isSingleton()` 为 `false` 时每次 `getObject()` 都返回新产品。`SmartFactoryBean` 的产品不会被缓存，且 7.0 起增加了 `getObject(Class<T> type)` 与 `supportsType(Class<?>)` 以支持按请求类型返回产品。
- 普通 `FactoryBean` 的 `getObject()` 会被容器同步保护；`SmartFactoryBean` 则要求实现自身线程安全，这是 7.1.1 源码中明确区分的两条路径。
- `FactoryBean` 对象的生命周期（Aware、初始化、销毁）由容器按普通 Bean 管理；产品的生命周期取决于 `isSingleton()` 与容器处理，容器并不把产品当作普通单例注册到 `singletonObjects`。

`FactoryBean` 的具体取用细节见后文 `getObjectForBeanInstance` 小节；`&name` 只解引用一层，不要对普通 Bean 使用 `&` 前缀，否则抛 `BeanIsNotAFactoryException`。

## Dependency Injection

Spring 支持构造器注入、setter 注入、字段注入以及方法注入。推荐优先使用构造器注入：依赖不可变、便于单元测试、能在启动阶段暴露缺失依赖；但构造器注入要求依赖在实例化前就存在，因此也不能在无代理的情况下解开构造器循环依赖。

### Injection Modes

| 方式 | 触发方式 | 优点 | 注意点 |
| :-- | :-- | :-- | :-- |
| 构造器注入 | 单个有参构造器自动成为候选；多个构造器需用 `@Autowired` 指定 | 强不变量、依赖可见、便于测试 | 构造器循环依赖无法靠三级缓存解决；抽象类本身不会实例化，依赖只能由具体子类构造器传递 |
| setter 注入 | `@Autowired` 标注 setter 或方法 | 可处理可选依赖与循环依赖 | 依赖可能在对象创建后被替换，状态不再不可变 |
| 字段注入 | `@Autowired` 标注字段 | 写法短 | 难以在容器外构造；字段可绕过构造器不变量 |
| 方法注入（`@Lookup`） | 容器动态覆盖方法 | 适合从单例获取新的 prototype 实例 | 依赖 CGLIB 子类；被注入方法不能是 `private`、`final`、`static` |
| `@Resource` | `jakarta.annotation.Resource`，由 `CommonAnnotationBeanPostProcessor` 处理 | 可按名称注入 | 名称解析失败时才回退按类型，语义与 `@Autowired` 不同 |

`@Autowired` 的默认 `required = true`；显式设置 `required = false` 可以让无法满足的注入点保持 `null`（字段/setter）或跳过（参数）。对集合、数组、`Map` 类型，默认仍要求至少有一个候选元素，不能把“空集合”当作默认行为；需要可选集合时，使用 `ObjectProvider<T>` 或把注入点标为非必需。

### Candidate Resolution

依赖解析的核心入口在 `DefaultListableBeanFactory.resolveDependency(...)`：

```java
@Override
public @Nullable Object resolveDependency(DependencyDescriptor descriptor, @Nullable String requestingBeanName,
        @Nullable Set<String> autowiredBeanNames, @Nullable TypeConverter typeConverter) throws BeansException {

    descriptor.initParameterNameDiscovery(getParameterNameDiscoverer());
    if (Optional.class == descriptor.getDependencyType()) {
        return createOptionalDependency(descriptor, requestingBeanName, autowiredBeanNames, null);
    }
    else if (ObjectFactory.class == descriptor.getDependencyType() ||
            ObjectProvider.class == descriptor.getDependencyType()) {
        return new DependencyObjectProvider(descriptor, requestingBeanName);
    }
    else if (jakartaInjectProviderClass == descriptor.getDependencyType()) {
        return new Jsr330Factory().createDependencyProvider(descriptor, requestingBeanName);
    }
    else if (descriptor.supportsLazyResolution()) {
        Object result = getAutowireCandidateResolver().getLazyResolutionProxyIfNecessary(
                descriptor, requestingBeanName);
        if (result != null) {
            return result;
        }
    }
    return doResolveDependency(descriptor, requestingBeanName, autowiredBeanNames, typeConverter);
}
```

这段代码先处理五种特殊形态：`Optional<T>`、`ObjectFactory<T>`、`ObjectProvider<T>`、JSR-330 `Provider<T>` 以及带 `@Lazy` 的注入点；它们都不直接进入普通单候选解析。其余情况交给 `doResolveDependency`，其主干按以下顺序执行：

1. `descriptor.resolveShortcut(this)`：如果注入描述本身已携带预解析结果（例如自定义 `DependencyDescriptor`），直接返回；
2. `getSuggestedValue(descriptor)`：处理 `@Value`，先解析占位符，再使用 SpEL 求值，最后通过 `TypeConverter` 转成目标类型；`@Value` 既能注入 `${...}`，也能注入 `#{...}` 表达式；
3. 名称短路径：如果依赖的声明名或限定符建议名在容器中存在、类型匹配、不是 fallback、不与 primary 冲突且不是自引用，直接解析该 Bean；
4. 多值解析：`Stream`、数组、`Collection`/`List`/`Set`、`Map<String, T>` 先进入 `resolveMultipleBeans`；如果不对应多值，则按类型找单个候选；
5. `findAutowireCandidates`：按类型（包括父容器）收集候选，叠加 `resolvableDependencies`，过滤自引用与 `isAutowireCandidate`（其中包含泛型匹配、`@Qualifier`、`autowire-candidate=false` 等）；第一轮为空时允许再走 fallback 候选，单值依赖还允许最后一轮自引用候补；
6. 一个候选直接使用；多个候选进入 `determineAutowireCandidate`；仍无明确结果时，必需依赖抛 `NoSuchBeanDefinitionException` 或 `NoUniqueBeanDefinitionException`。

多候选的决胜顺序在 7.1.1 的 `determineAutowireCandidate` 中非常明确：

```java
protected @Nullable String determineAutowireCandidate(Map<String, Object> candidates, DependencyDescriptor descriptor) {
    Class<?> requiredType = descriptor.getDependencyType();
    // Step 1: check primary candidate
    String primaryCandidate = determinePrimaryCandidate(candidates, requiredType);
    if (primaryCandidate != null) {
        return primaryCandidate;
    }
    // Step 2a: match bean name against declared dependency name
    String dependencyName = descriptor.getDependencyName();
    if (dependencyName != null) {
        for (String beanName : candidates.keySet()) {
            if (matchesBeanName(beanName, dependencyName)) {
                return beanName;
            }
        }
    }
    // Step 2b: match bean name against qualifier-suggested name
    String suggestedName = getAutowireCandidateResolver().getSuggestedName(descriptor);
    if (suggestedName != null) {
        for (String beanName : candidates.keySet()) {
            if (matchesBeanName(beanName, suggestedName)) {
                return beanName;
            }
        }
    }
    // Step 3: check highest priority candidate
    String priorityCandidate = determineHighestPriorityCandidate(candidates, requiredType);
    if (priorityCandidate != null) {
        return priorityCandidate;
    }
    // Step 4: pick unique default-candidate
    String defaultCandidate = determineDefaultCandidate(candidates);
    if (defaultCandidate != null) {
        return defaultCandidate;
    }
    // Step 5: pick directly registered dependency
    for (Map.Entry<String, Object> entry : candidates.entrySet()) {
        String candidateName = entry.getKey();
        Object beanInstance = entry.getValue();
        if (beanInstance != null && this.resolvableDependencies.containsValue(beanInstance)) {
            return candidateName;
        }
    }
    return null;
}
```

要特别注意两点：

- **`@Qualifier` 的过滤发生在更早的候选阶段**。`findAutowireCandidates` 调用 `isAutowireCandidate`，后者委托 `AutowireCandidateResolver`；默认解析器会检查限定符注解、限定符属性以及元注解。`determineAutowireCandidate` 里的名称/建议名匹配是后续决胜，不是限定符的唯一入口。
- **`@Primary` 与 `@Priority` 的冲突规则不同**。`determinePrimaryCandidate` 先找唯一 primary；若同时有多个 primary，会比较本地定义与父容器定义的归属，仍无法区分就抛 `NoUniqueBeanDefinitionException`。`determineHighestPriorityCandidate` 读取 `jakarta.annotation.Priority`（值越小优先级越高），出现相同最高优先级时同样抛异常。`@Order`/`Ordered` 主要影响集合排序与后处理器排序，不等同于 `@Priority` 的候选优先级。

<div style="text-align: center;">

![@Autowired 与 @Value 的候选解析流程](img/ioc-dependency-resolution-flow.svg)

</div>

<p style="text-align: center;">图 3. 依赖解析流程：注入点经 DependencyDescriptor 进入 resolveDependency，特殊形态提前分流；普通依赖按类型过滤候选，再用 @Primary、名称、@Priority 和默认候选决胜。</p>

### @Value and Lazy Injection

`@Value` 的解析不是独立的 BeanPostProcessor。`AutowiredAnnotationBeanPostProcessor` 在字段或方法注入时构造 `DependencyDescriptor`，`DefaultListableBeanFactory.doResolveDependency` 的第二步调用 `getAutowireCandidateResolver().getSuggestedValue(descriptor)`；`ContextAnnotationAutowireCandidateResolver` 继承 `QualifierAnnotationAutowireCandidateResolver`，从注入点注解中找出 `@Value` 的值。随后：

1. `resolveEmbeddedValue` 解析 `${...}` 占位符；
2. `evaluateBeanDefinitionString` 解析 `#{...}` SpEL 表达式；
3. `TypeConverter` 或 `ConversionService` 转为目标类型，转换失败会抛出 `TypeMismatchException` 或包装成 `BeanCreationException`。

因此，`@Value("${my.key:default}")` 与 `@Value("#{@someBean.method()}")` 走的是同一条注入入口，但占位符与 SpEL 是两套不同语法；前者由 `Environment` / `PropertySourcesPlaceholderConfigurer` 支撑，后者由 SpEL 解析器求值。更完整的属性源顺序、类型转换和配置绑定细节，见同层的 `Environment.md`。

`@Lazy` 分两种场景：在注入点（字段、构造器参数、setter 参数）上使用 `@Lazy`，`resolveDependency` 会调用 `ContextAnnotationAutowireCandidateResolver.getLazyResolutionProxyIfNecessary`，为目标依赖创建延迟解析代理，首次真正调用方法时才执行 `doResolveDependency`；把它放在 Bean 类上，则 `BeanDefinition` 的 `lazyInit` 被置为 `true`，该单例不在启动阶段预实例化。注入点上的 `@Lazy` 代理也可用于打断循环依赖，但应优先通过重构依赖消除循环，而不是把代理当作常规设计。

### Collections and ObjectProvider

多 Bean 注入的规则很容易被“注入 `List` 自动变空集合”的错误印象带偏。按 7.1.1 源码与官方文档：

- `@Autowired` 字段或参数声明为数组、`List`/`Set`/`Collection` 时，容器收集所有匹配元素；`Map<String, T>` 的 key 必须是 `String`，value 类型为 `T`，key 对应 beanName；
- 数组与 `List` 会按 `@Order`、`Ordered` 接口或 `@Priority` 排序；未指定顺序时，按 BeanDefinition 的注册顺序排列；`Set` 不保证顺序；`Map` 默认按注册顺序（底层转换方式可能改变视图顺序）；
- 与单值注入一样，多值注入默认也要求至少一个匹配元素；需要处理“可能为空”的场景时，使用 `ObjectProvider<T>` 的 `orderedStream()` / `stream()` / `getIfAvailable()`，或 `@Autowired(required = false)`；
- `ObjectProvider<T>` 是延迟查找入口，还提供 `getObject(Object... args)`（传递构造器参数）、`getIfUnique()`、`forEach()` 和迭代能力；它不会在注入点解析阶段提前实例化候选 Bean，适合可选依赖、列表装配和循环依赖解耦；
- JSR-330 的 `Provider<T>` 也会被适配成延迟查找，`Optional<T>` 则在 `.get()` 前保持惰性；
- `@Qualifier` 可以标注在字段、参数、方法或自定义注解上，并通过元注解复用；使用自定义限定符时，可以避免字符串名称带来的拼写与重构风险。

## Bean Definition Registration

BeanDefinition 的注册是“把配置描述放进 BeanFactory”的阶段，而非“把对象 new 出来”的阶段。这个过程有两个关键点：一是不同配置源如何生成 `BeanDefinition`；二是刷新阶段的 `ConfigurationClassPostProcessor` 如何把配置类展开成更多的定义。下图给出从注册入口到运行期定义的完整路径。

<div style="text-align: center;">

![BeanDefinition 的注册与配置类展开路径](img/ioc-bean-registration-flow.svg)

</div>

<p style="text-align: center;">图 4. BeanDefinition 注册与展开：上方是注解配置、组件扫描、XML 和编程式注册四类入口；中间是 DefaultListableBeanFactory 的注册表；下方是 ConfigurationClassPostProcessor 在刷新期解析配置类、注册 @Bean 并增强 FULL 模式配置类的过程。</p>

### register

`AnnotationConfigApplicationContext.register(Class<?>... componentClasses)` 只是把类交给 `AnnotatedBeanDefinitionReader`；它不在注册时实例化 Bean，真正的整理发生在 `doRegisterBean`：

```java
private <T> void doRegisterBean(Class<T> beanClass, @Nullable String name,
        Class<? extends Annotation> @Nullable [] qualifiers, @Nullable Supplier<T> supplier,
        BeanDefinitionCustomizer @Nullable [] customizers) {

    AnnotatedGenericBeanDefinition abd = new AnnotatedGenericBeanDefinition(beanClass);
    if (this.conditionEvaluator.shouldSkip(abd.getMetadata())) {
        return;
    }

    abd.setAttribute(ConfigurationClassUtils.CANDIDATE_ATTRIBUTE, Boolean.TRUE);
    abd.setInstanceSupplier(supplier);
    ScopeMetadata scopeMetadata = this.scopeMetadataResolver.resolveScopeMetadata(abd);
    abd.setScope(scopeMetadata.getScopeName());
    String beanName = (name != null ? name : this.beanNameGenerator.generateBeanName(abd, this.registry));

    AnnotationConfigUtils.processCommonDefinitionAnnotations(abd);
    if (qualifiers != null) {
        for (Class<? extends Annotation> qualifier : qualifiers) {
            if (Primary.class == qualifier) {
                abd.setPrimary(true);
            }
            else if (Fallback.class == qualifier) {
                abd.setFallback(true);
            }
            else if (Lazy.class == qualifier) {
                abd.setLazyInit(true);
            }
            else {
                abd.addQualifier(new AutowireCandidateQualifier(qualifier));
            }
        }
    }
    if (customizers != null) {
        for (BeanDefinitionCustomizer customizer : customizers) {
            customizer.customize(abd);
        }
    }

    BeanDefinitionHolder definitionHolder = new BeanDefinitionHolder(abd, beanName);
    definitionHolder = AnnotationConfigUtils.applyScopedProxyMode(scopeMetadata, definitionHolder, this.registry);
    BeanDefinitionReaderUtils.registerBeanDefinition(definitionHolder, this.registry);
}
```

逐步读这段代码：

- `ConditionEvaluator.shouldSkip` 在注册前就处理 `@Conditional` 与 `@Profile` 等条件；被跳过的类不会留下 `BeanDefinition`，所以条件求值不是在实例化时才发生。
- `CANDIDATE_ATTRIBUTE` 标记使 `ConfigurationClassPostProcessor` 后续能识别配置类候选；这是 Spring 内部属性，不应在业务代码中依赖。
- `instanceSupplier` 允许以 lambda 或方法引用提供实例工厂；`ScopeMetadata` 决定作用域名与 scoped proxy 模式。
- `scopeMetadataResolver` 解析 `@Scope`；`beanNameGenerator` 解析 `@Component` 名称或生成默认短类名。
- `AnnotationConfigUtils.processCommonDefinitionAnnotations` 处理 `@Lazy`、`@Primary`、`@DependsOn`、`@Role`、`@Description` 等通用注解属性；`qualifiers` 参数用于编程式注册时显式附加的限定符。
- `AnnotationConfigUtils.applyScopedProxyMode` 在需要时把原始定义替换成 scoped proxy 定义并保留目标定义；最后 `BeanDefinitionReaderUtils.registerBeanDefinition` 把主名称和别名一起写入 `BeanDefinitionRegistry`。

`AnnotationConfigApplicationContext` 的 `scan(...)` 走的是 `ClassPathBeanDefinitionScanner`，同样调用 `BeanDefinitionReaderUtils.registerBeanDefinition`；`GenericApplicationContext.registerBean(...)` 则把 `BeanDefinitionCustomizer` 直接作用到定义后再注册。三者最终都落到 `DefaultListableBeanFactory.registerBeanDefinition`，只是元数据来源和默认命名策略不同。

### Configuration Class Processing

应用启动时最先运行的后处理器之一是 `ConfigurationClassPostProcessor`。它实现 `BeanDefinitionRegistryPostProcessor`（以及 AOT 阶段相关扩展），并实现 `PriorityOrdered` 与 `Ordered`，`getOrder()` 返回 `Ordered.LOWEST_PRECEDENCE`（源码注释标明是在 `PriorityOrdered` 组内取最低优先级），因此它在 `PriorityOrdered` 组内靠后执行，但仍早于 `Ordered` 组与普通 `BeanDefinitionRegistryPostProcessor` 组。它分成两个阶段：

1. `postProcessBeanDefinitionRegistry`：调用 `processConfigBeanDefinitions`，解析配置类模型，注册普通组件、`@Bean` 方法、导入的配置类和资源；
2. `postProcessBeanFactory`：调用 `enhanceConfigurationClasses`，对 FULL 模式的 `@Configuration` 类生成 CGLIB 增强子类，并添加处理 `ImportAware` 的内部后处理器。

`processConfigBeanDefinitions` 的核心循环如下：

```java
// Parse each @Configuration class
ConfigurationClassParser parser = new ConfigurationClassParser(
        this.metadataReaderFactory, this.problemReporter, this.environment,
        this.resourceLoader, this.componentScanBeanNameGenerator, registry);

Set<BeanDefinitionHolder> candidates = new LinkedHashSet<>(configCandidates);
Set<ConfigurationClass> alreadyParsed = CollectionUtils.newHashSet(configCandidates.size());
do {
    StartupStep processConfig = this.applicationStartup.start("spring.context.config-classes.parse");
    parser.parse(candidates);
    parser.validate();

    Set<ConfigurationClass> configClasses = new LinkedHashSet<>(parser.getConfigurationClasses());
    configClasses.removeAll(alreadyParsed);

    // Read the model and create bean definitions based on its content
    if (this.reader == null) {
        this.reader = new ConfigurationClassBeanDefinitionReader(
                registry, this.sourceExtractor, this.resourceLoader, this.environment,
                this.importBeanNameGenerator, parser.getImportRegistry());
    }
    this.reader.loadBeanDefinitions(configClasses);
    for (ConfigurationClass configClass : configClasses) {
        this.beanRegistrars.addAll(configClass.getBeanRegistrars());
    }
    alreadyParsed.addAll(configClasses);
    processConfig.tag("classCount", () -> String.valueOf(configClasses.size())).end();

    candidates.clear();
    if (registry.getBeanDefinitionCount() > candidateNames.length) {
        String[] newCandidateNames = registry.getBeanDefinitionNames();
        Set<String> oldCandidateNames = Set.of(candidateNames);
        Set<String> alreadyParsedClasses = CollectionUtils.newHashSet(alreadyParsed.size());
        for (ConfigurationClass configurationClass : alreadyParsed) {
            alreadyParsedClasses.add(configurationClass.getMetadata().getClassName());
        }
        for (String candidateName : newCandidateNames) {
            if (!oldCandidateNames.contains(candidateName)) {
                BeanDefinition bd = registry.getBeanDefinition(candidateName);
                if (ConfigurationClassUtils.checkConfigurationClassCandidate(bd, this.metadataReaderFactory) &&
                        !alreadyParsedClasses.contains(bd.getBeanClassName())) {
                    candidates.add(new BeanDefinitionHolder(bd, candidateName));
                }
            }
        }
        candidateNames = newCandidateNames;
    }
}
while (!candidates.isEmpty());
```

这段代码揭示了几个容易被文档省略的事实：

- 配置类候选不仅来自初始 `register` 参数，还会包含扫描、导入、`@Bean` 方法或注册器在循环中新增的配置类；`do-while` 会不断把新增候选纳入 parser，直到没有新的配置类。
- `ConfigurationClassParser` 负责解析 `@ComponentScan`、`@Import`、`@ImportResource`、`@PropertySource`、`@Bean` 方法、嵌套配置类和接口默认方法上的 `@Bean`；`@Import` 支持普通配置类、`ImportSelector`、延迟导入的 `DeferredImportSelector` 以及 `ImportBeanDefinitionRegistrar`。
- `@Import(MyBeanRegistrar.class)` 是 Spring 7.0 引入的编程式注册入口：`BeanRegistrar` 通过 `BeanRegistry` 注册 Bean，`ConfigurationClassBeanDefinitionReader` 负责调用它。源码中的调用点如下：

```java
private void loadBeanDefinitionsFromBeanRegistrars(MultiValueMap<String, BeanRegistrar> registrars) {
    registrars.values().forEach(registrarList -> registrarList.forEach(registrar -> {
        if (!(this.registry instanceof ListableBeanFactory beanFactory)) {
            throw new IllegalStateException("Cannot support bean registrars since " +
                    this.registry.getClass().getName() + " does not implement ListableBeanFactory");
        }
        registrar.register(new BeanRegistryAdapter(
                this.registry, beanFactory, this.environment, registrar.getClass()), this.environment);
    }));
}
```

`BeanRegistrar` 的接口形态是 `void register(BeanRegistry registry, Environment environment)`；`BeanRegistry` 支持注册带条件、作用域、构造器参数、BeanPostProcessor 判定等能力的 Bean。它适合把复杂的条件注册逻辑写成类型安全的 Java 代码，而不是在 `@Configuration` 中堆砌大量 `@Bean` 方法。`GenericApplicationContext.register(BeanRegistrar...)` 则直接走 `GenericApplicationContext` 的注册路径，不依赖 `@Import`。

`@Bean` 方法由 `ConfigurationClassBeanDefinitionReader` 转成 `ConfigurationClassBeanDefinition`，工厂方法名、返回类型和参数元数据都会保留。FULL 模式（`@Configuration(proxyBeanMethods = true)`，默认值）会被 CGLIB 增强，使配置类内部直接调用另一个 `@Bean` 方法时仍返回容器单例；`proxyBeanMethods = false` 或普通组件类属于 LITE 模式，不生成代理，直接调用就是普通 Java 方法调用。另一个常见警告是：声明返回 `BeanDefinitionRegistryPostProcessor` 的**非静态** `@Bean` 方法可能迫使配置类过早实例化，导致无法增强；应把这类方法声明为 `static`，或把配置类设为 `proxyBeanMethods = false`。

### XML Registration

XML 配置由 `XmlBeanDefinitionReader` 读取，委托 `DefaultBeanDefinitionDocumentReader` 按 `beans` 默认命名空间解析。`<bean id="..." class="...">` 经 `BeanDefinitionParserDelegate` 转成 `GenericBeanDefinition`；`<context:component-scan>`、`<context:annotation-config>`、`<context:property-placeholder>` 等命名空间处理器会分别触发扫描、注解后处理器注册和属性占位符配置器注册。XML 特有但容易混淆的语义包括：

- `<bean name="a,b">` 的 `name` 属性可以声明多个别名；`id` 是唯一主名，重复的 `id` 受 `allowBeanDefinitionOverriding` 约束；
- `<bean parent="...">` 建立 BeanDefinition 继承关系，合并发生在 `getMergedLocalBeanDefinition`，不是 Java 类继承；
- `abstract="true"` 的定义不能单独实例化，只能作为模板被继承；
- `default-lazy-init`、`default-autowire`、`default-init-method`、`default-destroy-method` 属于 `beans` 根元素的默认值，会被子定义继承；
- XML 的 `autowire="byName"` / `byType` 是定义级的旧式自动装配，和注解注入的候选解析不同：`populateBean` 会先按配置值填充，再经 `autowireByName`/`autowireByType` 补充，最后仍会经过 `BeanPostProcessor.postProcessProperties`。

### BeanDefinitionRegistry

`BeanDefinitionRegistry` 是 BeanDefinition 的注册表接口，`DefaultListableBeanFactory` 实现它。它的内部结构可以概括为：`beanDefinitionMap`（名称到定义）、`beanDefinitionNames`（有序名称列表）、`aliasMap`（别名到规范名）以及 `manualSingletons`（手动注册的单例名称）。7.1.1 的 `registerBeanDefinition` 完整实现如下：

```java
public void registerBeanDefinition(String beanName, BeanDefinition beanDefinition)
        throws BeanDefinitionStoreException {

    Assert.hasText(beanName, "Bean name must not be empty");
    Assert.notNull(beanDefinition, "BeanDefinition must not be null");

    if (beanDefinition instanceof AbstractBeanDefinition abd) {
        try {
            abd.validate();
        }
        catch (BeanDefinitionValidationException ex) {
            throw new BeanDefinitionStoreException(beanDefinition.getResourceDescription(), beanName,
                    "Validation of bean definition failed", ex);
        }
    }

    BeanDefinition existingDefinition = this.beanDefinitionMap.get(beanName);
    if (existingDefinition != null) {
        if (!isBeanDefinitionOverridable(beanName)) {
            throw new BeanDefinitionOverrideException(beanName, beanDefinition, existingDefinition);
        }
        else {
            logBeanDefinitionOverriding(beanName, beanDefinition, existingDefinition);
        }
        this.beanDefinitionMap.put(beanName, beanDefinition);
    }
    else {
        if (isAlias(beanName)) {
            String aliasedName = canonicalName(beanName);
            if (!isBeanDefinitionOverridable(aliasedName)) {
                if (containsBeanDefinition(aliasedName)) {  // alias for existing bean definition
                    throw new BeanDefinitionOverrideException(
                            beanName, beanDefinition, getBeanDefinition(aliasedName));
                }
                else {  // alias pointing to non-existing bean definition
                    throw new BeanDefinitionStoreException(beanDefinition.getResourceDescription(), beanName,
                            "Cannot register bean definition for bean '" + beanName +
                            "' since there is already an alias for bean '" + aliasedName + "' bound.");
                }
            }
            else {
                if (logger.isInfoEnabled()) {
                    logger.info("Removing alias '" + beanName + "' for bean '" + aliasedName +
                            "' due to registration of bean definition for bean '" + beanName + "': [" +
                            beanDefinition + "]");
                }
                removeAlias(beanName);
            }
        }
        if (hasBeanCreationStarted()) {
            // Cannot modify startup-time collection elements anymore (for stable iteration)
            synchronized (this.beanDefinitionMap) {
                this.beanDefinitionMap.put(beanName, beanDefinition);
                List<String> updatedDefinitions = new ArrayList<>(this.beanDefinitionNames.size() + 1);
                updatedDefinitions.addAll(this.beanDefinitionNames);
                updatedDefinitions.add(beanName);
                this.beanDefinitionNames = updatedDefinitions;
                removeManualSingletonName(beanName);
            }
        }
        else {
            // Still in startup registration phase
            this.beanDefinitionMap.put(beanName, beanDefinition);
            this.beanDefinitionNames.add(beanName);
            removeManualSingletonName(beanName);
        }
        this.frozenBeanDefinitionNames = null;
    }

    if (existingDefinition != null || containsSingleton(beanName)) {
        resetBeanDefinition(beanName);
    }
    else if (isConfigurationFrozen()) {
        clearByTypeCache();
    }

    // Cache a primary marker for the given bean.
    if (beanDefinition.isPrimary()) {
        this.primaryBeanNamesWithType.put(beanName, Void.class);
    }
}
```

关键点：

- `AbstractBeanDefinition.validate()` 会校验方法覆盖等定义约束；在这里就能暴露无效定义，而不是等到实例化。
- Spring Framework 的 `allowBeanDefinitionOverriding` 默认是 `true`；Spring Boot 为了阻止无意覆盖，默认关闭该能力（`spring.main.allow-bean-definition-overriding=false`）。需要覆盖测试 Bean 时，应显式开启配置，或使用 `@Primary`、`BeanDefinitionRegistryPostProcessor` 替换，而不是依赖“后注册的碰巧覆盖”。
- Bean 创建已经开始后，`beanDefinitionNames` 会从启动期的可变列表切换为**写时复制**：修改时新建列表再整体替换，避免迭代器并发修改异常；这是“启动期可以注册，运行期修改成本较高”的源码依据。
- 覆盖已有名称会调用 `resetBeanDefinition`：清理合并定义缓存、销毁已有单例、移除 primary 标记，并通知 `MergedBeanDefinitionPostProcessor` 重置状态；手动注册单例后不要以为改定义就能无副作用地“热更新”。
- 若名称已经是别名，替换定义会先移除旧别名或抛出异常，避免别名与 BeanDefinition 同时占用一个键造成解析歧义。

## Container Refresh

`AbstractApplicationContext.refresh()` 是容器启动的总编排。它按固定顺序准备环境、获取或创建 BeanFactory、注册并调用后处理器、初始化消息源与事件多播器、预实例化单例，最后发布 `ContextRefreshedEvent`。7.1.1 使用可重入锁 `startupShutdownLock` 串行化 refresh 与 close，并用 `StartupStep` 记录启动阶段；如果刷新失败，会先停止已经启动的 `Lifecycle` Bean、销毁已创建的单例并取消刷新，再把异常抛给调用方。

### refresh

7.1.1 的 `refresh()` 完整方法如下：

```java
@Override
public void refresh() throws BeansException, IllegalStateException {
    this.startupShutdownLock.lock();
    try {
        this.startupShutdownThread = Thread.currentThread();

        StartupStep contextRefresh = this.applicationStartup.start("spring.context.refresh");

        // Prepare this context for refreshing.
        prepareRefresh();

        // Tell the subclass to refresh the internal bean factory.
        ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();

        // Prepare the bean factory for use in this context.
        prepareBeanFactory(beanFactory);

        try {
            // Allows post-processing of the bean factory in context subclasses.
            postProcessBeanFactory(beanFactory);

            StartupStep beanPostProcess = this.applicationStartup.start("spring.context.beans.post-process");
            // Invoke factory processors registered as beans in the context.
            invokeBeanFactoryPostProcessors(beanFactory);
            // Register bean processors that intercept bean creation.
            registerBeanPostProcessors(beanFactory);
            beanPostProcess.end();

            // Initialize message source for this context.
            initMessageSource();

            // Initialize event multicaster for this context.
            initApplicationEventMulticaster();

            // Initialize other special beans in specific context subclasses.
            onRefresh();

            // Check for listener beans and register them.
            registerListeners();

            // Instantiate all remaining (non-lazy-init) singletons.
            finishBeanFactoryInitialization(beanFactory);

            // Last step: publish corresponding event.
            finishRefresh();
        }

        catch (RuntimeException | Error ex) {
            if (logger.isWarnEnabled()) {
                logger.warn("Exception encountered during context initialization - " +
                        "cancelling refresh attempt: " + ex);
            }

            // Stop already started Lifecycle beans to avoid dangling resources.
            if (this.lifecycleProcessor != null && this.lifecycleProcessor.isRunning()) {
                try {
                    this.lifecycleProcessor.stop();
                }
                catch (Throwable ex2) {
                    logger.warn("Exception thrown from LifecycleProcessor on cancelled refresh", ex2);
                }
            }

            // Destroy already created singletons to avoid dangling resources.
            destroyBeans();

            // Reset 'active' flag.
            cancelRefresh(ex);

            // Propagate exception to caller.
            throw ex;
        }

        finally {
            contextRefresh.end();
        }
    }
    finally {
        this.startupShutdownThread = null;
        this.startupShutdownLock.unlock();
    }
}
```

按扩展点归属，可以把刷新阶段分成三层：

| 阶段 | 调用 | 主要职责 | 常用扩展 |
| :-- | :-- | :-- | :-- |
| 准备 | `prepareRefresh` | 记录启动时间、设置 active、校验必需属性、准备早期监听器与早期事件 | `initPropertySources`、自定义 `ApplicationContext` |
| 取得容器 | `obtainFreshBeanFactory` | 调用 `refreshBeanFactory` 获取或新建内部 BeanFactory、加载 BeanDefinition | `AbstractRefreshableApplicationContext` |
| 配置上下文感知 | `prepareBeanFactory` | 注册上下文相关 Aware 处理器、可解析依赖、默认环境 Bean | `ApplicationContextAwareProcessor`、`ApplicationListenerDetector` |
| BeanFactory 后处理 | `postProcessBeanFactory`、`invokeBeanFactoryPostProcessors` | 子类定制 BeanFactory；调用 `BeanDefinitionRegistryPostProcessor` 与 `BeanFactoryPostProcessor` | `ConfigurationClassPostProcessor`、占位符配置器 |
| Bean 后处理注册 | `registerBeanPostProcessors` | 按 `PriorityOrdered`、`Ordered`、普通顺序注册 `BeanPostProcessor` | AOP、事务、注解注入后处理器 |
| 基础设施 | `initMessageSource`、`initApplicationEventMulticaster`、`onRefresh`、`registerListeners` | 初始化国际化、多播器、Web 服务器或子类特性、注册监听器 | `MessageSource`、`ApplicationEventMulticaster`、Boot Web 上下文 |
| 实例化 | `finishBeanFactoryInitialization` | 配置转换服务、初始化 `BeanFactoryInitializer`、冻结配置并预实例化非懒加载单例 | `BeanFactoryInitializer`、`SmartInitializingSingleton` |
| 收尾 | `finishRefresh` | 初始化生命周期处理器、启动 `SmartLifecycle`、发布 `ContextRefreshedEvent` | `LifecycleProcessor`、监听器 |

`postProcessBeanFactory` 容易与后面的 `registerBeanPostProcessors` 混淆：它让 `AbstractApplicationContext` 子类在 BeanFactory 后处理器执行之前改造 BeanFactory。例如 Web 上下文会在这里注册 `ServletContextAwareProcessor`；Boot 的 Web 上下文会在这里继续准备 Web 相关基础设施。

### prepareRefresh

`prepareRefresh()` 的职责是“把上下文从可配置状态切换为正在启动状态”，同时给子类一个初始化属性源的钩子：

- 记录 `startupDate`，把 `active` 置为 `true`、`closed` 置为 `false`；
- 调用 `initPropertySources()`，让子类或测试上下文插入自定义 `PropertySource`；
- 调用 `getEnvironment().validateRequiredProperties()` 校验没有默认值的必需属性；
- 把已有的监听器复制到 `earlyApplicationListeners`，并初始化 `earlyApplicationEvents` 集合；这样在事件多播器尚未创建前发布的事件不会丢失，会等到 `registerListeners()` 时补发；
- 清理上下文可能持有的旧监听器快照，确保重复刷新或关闭后重新开始的状态一致。

### obtainFreshBeanFactory

`obtainFreshBeanFactory()` 调用模板方法 `refreshBeanFactory()`，再返回 `getBeanFactory()`。这一步决定了上下文“是新建 BeanFactory 还是重置已有 BeanFactory”：

- `GenericApplicationContext` 的 `refreshBeanFactory()` 检查 `refreshed` 原子标记，只允许刷新一次；内部持有一个 `DefaultListableBeanFactory`。
- `AbstractRefreshableApplicationContext` 在每次刷新时如果已有 BeanFactory，会先 `destroyBeans()`、`closeBeanFactory()`，再创建新的 `DefaultListableBeanFactory`；因此它可以被重复刷新，但旧单例已经销毁。
- `AbstractXmlApplicationContext` 在这个阶段创建 `XmlBeanDefinitionReader` 并加载 XML 配置；`AnnotationConfigApplicationContext` 的 BeanDefinition 通常已在 `register`/`scan` 时注册，因此这里不再额外加载。

刷新期间 BeanFactory 是否处于活动状态、Bean 定义是否已冻结等状态，也在这一步进入后续阶段；这解释了为什么 `refresh()` 中获取 BeanFactory 之后的失败处理只需要销毁已创建的单例，而不是重新构造上下文对象。

### prepareBeanFactory

`prepareBeanFactory(beanFactory)` 把普通 `DefaultListableBeanFactory` 改造成“属于当前上下文”的 BeanFactory。7.1.1 中它完成的关键配置包括：

1. 设置 BeanClassLoader、BeanExpressionResolver（StandardBeanExpressionResolver）与 `ApplicationContextAwareProcessor`；
2. 注册 `ApplicationContextAwareProcessor`，负责回调 `EnvironmentAware`、`EmbeddedValueResolverAware`、`ResourceLoaderAware`、`ApplicationEventPublisherAware`、`MessageSourceAware`、`ApplicationStartupAware`、`ApplicationContextAware`；
3. 通过 `beanFactory.ignoreDependencyInterface(...)` 忽略这些 Aware 接口以及 `ApplicationStartupAware`，避免按类型注入时把它们当作普通依赖；
4. 通过 `beanFactory.registerResolvableDependency(...)` 注册内置可解析依赖：`BeanFactory`、`ResourceLoader`、`ApplicationEventPublisher`、`ApplicationContext`；
5. 注册 `ApplicationListenerDetector`，用于在 Bean 初始化后识别 `ApplicationListener` 并加入监听器集合；
6. 如果存在 `LoadTimeWeaverAware` 类，先注册 `LoadTimeWeaverAwareProcessor`，并注册 `applicationLoadTimeWeaver` 单例（仅在类路径具备相应类型时）；
7. 在 `environment` 尚未作为 Bean 定义存在时，注册默认单例：`environment`、`systemProperties`、`systemEnvironment`、`applicationStartup`。

注意 `ApplicationContextAwareProcessor` 的 Aware 回调不属于 `BeanPostProcessor.postProcessBeforeInitialization` 中的普通自定义后处理器顺序：它作为容器内建的后处理器被最先加入，执行时机相当于 `postProcessBeforeInitialization` 链的最前端。因此 `Environment`、`ResourceLoader` 等依赖在 `@PostConstruct` 之前已经可用。

### onRefresh

`onRefresh()` 是一个空模板方法，专门留给具体上下文做“刷新过程中、单例实例化之前”的特殊初始化。典型实现是 Spring Boot 的 `ServletWebServerApplicationContext`：它在 `onRefresh()` 中创建并启动嵌入式 Servlet 容器；而普通的 `AnnotationConfigApplicationContext` 不做额外事情。不要把 `onRefresh()` 和 `finishRefresh()` 混为一谈：前者发生在普通单例预实例化之前，后者发生在全部单例创建完成之后，并负责启动 `SmartLifecycle`、发布刷新完成事件。

### finishBeanFactoryInitialization

`finishBeanFactoryInitialization(ConfigurableListableBeanFactory beanFactory)` 负责“把定义变成可用的单例”。7.1.1 的主要动作如下：

- 调用 `beanFactory.prepareSingletonBootstrap()`；该方法从 `DefaultListableBeanFactory` 6.2 引入的后台初始化机制读取 `backgroundInit` 标记；
- 如果容器中定义了名为 `bootstrapExecutor` 的 `Executor` Bean，设置到 `beanFactory.setBootstrapExecutor(...)`，供标记为 background-init 的单例使用；
- 如果容器中存在 `conversionService` Bean 且尚未配置转换服务，设置到 BeanFactory；
- 如果 `embeddedValueResolver` 尚未设置，补一个 `strVal -> getEnvironment().resolvePlaceholders(strVal)` 的解析器，主要用于注解属性值中的占位符解析；如果前面的 `BeanFactoryPostProcessor` 已经设置过解析器（例如 `PropertySourcesPlaceholderConfigurer`），则保留现有解析器；
- 调用所有 `BeanFactoryInitializer` 类型的 Bean 的 `initialize(beanFactory)`，允许在普通单例预实例化之前完成定制初始化；
- 触发所有 `LoadTimeWeaverAware` Bean，确保加载期织入器在其他 Bean 之前准备好；
- 清理临时的类型检查缓存与类加载器缓存，调用 `beanFactory.freezeConfiguration()` 冻结配置，然后调用 `beanFactory.preInstantiateSingletons()` 创建所有非懒加载单例。

`preInstantiateSingletons()` 的实际行为（`DefaultListableBeanFactory`）：

- 遍历 `beanDefinitionNames` 的副本，忽略抽象定义、非单例定义与 `lazyInit` 定义；
- 对普通 Bean，关键路径是 `getBean(beanName)`；如果开启了 background-init 且容器提供了 `bootstrapExecutor`，会走异步初始化分支，同时对后续依赖该 Bean 的线程做可见性检查；
- 普通单例先完成所有依赖，再处理 `FactoryBean` 产品；但如果有 `SmartFactoryBean` 声明 `isEagerInit()` 为 `true`，会提前触发 `getObject()`；
- 所有非懒加载单例创建完成后，遍历容器内 `SmartInitializingSingleton`，调用 `afterSingletonsInstantiated()`；这是“全部单例可用后”的扩展点，适合缓存预热或跨 Bean 校验。

如果业务 Bean 需要“先初始化的一部分基础 Bean 再冻结配置”，可通过 `BeanFactoryInitializer`（6.2 起提供）或 `backgroundInit` 机制介入；普通业务代码不应直接依赖 `prepareSingletonBootstrap()` 这类内部 API。

### finishRefresh

`finishRefresh()` 是刷新流程的最后一步：

1. `resetCommonCaches()` 清理反射、注解、AOP 元数据等通用缓存，降低类引用泄漏风险；
2. `clearResourceCaches()` 清理资源缓存；
3. 若尚未设置 `lifecycleProcessor`，创建 `DefaultLifecycleProcessor` 并设置到 BeanFactory；
4. 调用 `lifecycleProcessor.onRefresh()`：启动声明了 `SmartLifecycle` 且 `isAutoStartup()` 为 `true` 的 Bean；
5. 调用 `publishEvent(new ContextRefreshedEvent(this))`，通知监听器容器刷新完成。

`ContextRefreshedEvent` 监听器在事件监听阶段可能已存在，也可能是刚被注册的普通 Bean；`registerListeners()` 负责把 `earlyApplicationEvents` 补发，并把监听器 Bean 注册到多播器。由于 `refresh()` 理论上可被可刷新上下文调用多次，监听器必须考虑 `ContextRefreshedEvent` 多次到达的情况，避免重复初始化。

### publishEvent

`publishEvent` 的细节在事件专题展开；从 IoC 生命周期看，关键是：

- 事件发布会穿透父容器：当前上下文没有匹配监听器时，`ApplicationEventMulticaster` 会把事件继续发给父上下文的监听器，直到根上下文；
- 刷新前 `earlyApplicationEvents` 暂存的事件会在多播器初始化后转发；如果没有声明自定义 `applicationEventMulticaster` Bean，则使用 `SimpleApplicationEventMulticaster`；
- 普通对象可以作为 `payload` 包装成 `PayloadApplicationEvent` 发布；内置上下文事件如 `ContextRefreshedEvent`、`ContextClosedEvent`、`ContextStoppedEvent` 继承 `ApplicationContextEvent`；
- `SimpleApplicationEventMulticaster` 支持同步监听器和 `@Async` 监听器执行器，也支持通过 `setErrorHandler` 处理监听器异常；同步异常默认会抛给发布者，异步监听器的异常交给 `AsyncUncaughtExceptionHandler`。

## Close

`close()` 与 `refresh()` 共用 `startupShutdownLock`。关闭时先判断是否 active，再通过 `closed.compareAndSet(false, true)` 保证只关闭一次；`registerShutdownHook()` 注册的 JVM 钩子也走同一条 `doClose()` 路径。7.1.1 的 `doClose()` 逻辑如下：

```java
protected void doClose() {
    // Check whether an actual close attempt is necessary...
    if (this.active.get() && this.closed.compareAndSet(false, true)) {
        if (logger.isDebugEnabled()) {
            logger.debug("Closing " + this);
        }

        try {
            // Publish shutdown event.
            publishEvent(new ContextClosedEvent(this));
        }
        catch (Throwable ex) {
            logger.warn("Exception thrown from ApplicationListener handling ContextClosedEvent", ex);
        }

        // Stop all Lifecycle beans, to avoid delays during individual destruction.
        if (this.lifecycleProcessor != null) {
            try {
                this.lifecycleProcessor.onClose();
            }
            catch (Throwable ex) {
                logger.warn("Exception thrown from LifecycleProcessor on context close", ex);
            }
        }

        // Destroy all cached singletons in the context's BeanFactory.
        destroyBeans();

        // Close the state of this context itself.
        closeBeanFactory();

        // Let subclasses do some final clean-up if they wish...
        onClose();

        // Reset common introspection caches to avoid class reference leaks.
        resetCommonCaches();

        // Reset local application listeners to pre-refresh state.
        if (this.earlyApplicationListeners != null) {
            this.applicationListeners.clear();
            this.applicationListeners.addAll(this.earlyApplicationListeners);
        }

        // Reset internal delegates.
        this.applicationEventMulticaster = null;
        this.messageSource = null;
        this.lifecycleProcessor = null;

        // Switch to inactive.
        this.active.set(false);
    }
}
```

需要掌握的关闭顺序与边界：

1. `ContextClosedEvent` 在销毁 Bean 之前发布，监听器此时仍能使用容器中的 Bean；不要让监听器依赖即将被销毁的资源做长时间工作。
2. `lifecycleProcessor.onClose()` 会停止 `Lifecycle` Bean，`SmartLifecycle` 按 phase 降序停止；`DefaultLifecycleProcessor` 默认每个 shutdown phase 超时 10 秒，避免某个 Bean 卡住整个关闭过程。
3. `destroyBeans()` 调用 `beanFactory.destroySingletons()`：先销毁依赖方，再销毁被依赖方，同一批里按注册顺序的逆序执行；所以销毁日志中通常会看到后注册的 Bean 先销毁。`protected` 单例的销毁回调不执行，只有单例才会被 `registerDisposableBeanIfNecessary` 登记。
4. `closeBeanFactory()` 与 `onClose()` 让子类释放上下文自身资源（例如 Web 容器、资源加载器）；随后清空事件多播器、消息源、生命周期处理器引用，避免关闭后的上下文继续持有对象图。
5. 关闭期间 `getSingleton` 若发现 `singletonsCurrentlyInDestruction` 为 `true`，会抛 `BeanCreationNotAllowedException`：不要在 `DisposableBean.destroy()` 或 `@PreDestroy` 里通过容器 `getBean` 创建新 Bean，需要依赖则提前注入或使用已经存在的引用。
6. `resetCommonCaches()` 清理反射和 AOP 缓存，这是长生命周期类加载器环境下避免泄漏的重要步骤；但清理后旧实例不应再持有过期的 `Class` 元数据引用。

## Extension Points

Spring 可扩展性主要落在两类后处理器上：`BeanFactoryPostProcessor` 在 Bean 定义阶段修改 BeanDefinition，`BeanPostProcessor` 在 Bean 实例化与初始化阶段修改 Bean 实例或返回代理。理解它们何时被调用、以什么顺序调用，比记住具体实现类更重要。

### BeanFactoryPostProcessor

`BeanFactoryPostProcessor` 在标准容器刷新中只被调用一次，用于读取和修改 BeanDefinition（不能修改已经实例化的 Bean 实例）。其子接口 `BeanDefinitionRegistryPostProcessor` 额外提供 `postProcessBeanDefinitionRegistry(BeanDefinitionRegistry registry)`，可以在普通 `BeanFactoryPostProcessor` 之前注册新的 BeanDefinition；`ConfigurationClassPostProcessor` 正是通过这个子接口展开配置类。

7.1.1 的调用顺序（`PostProcessorRegistrationDelegate.invokeBeanFactoryPostProcessors`）把注册表后处理器分成三轮：

```java
// First, invoke the BeanDefinitionRegistryPostProcessors that implement PriorityOrdered.
String[] postProcessorNames =
        beanFactory.getBeanNamesForType(BeanDefinitionRegistryPostProcessor.class, true, false);
for (String ppName : postProcessorNames) {
    if (beanFactory.isTypeMatch(ppName, PriorityOrdered.class)) {
        currentRegistryProcessors.add(beanFactory.getBean(ppName, BeanDefinitionRegistryPostProcessor.class));
        processedBeans.add(ppName);
    }
}
sortPostProcessors(currentRegistryProcessors, beanFactory);
registryProcessors.addAll(currentRegistryProcessors);
invokeBeanDefinitionRegistryPostProcessors(currentRegistryProcessors, registry, beanFactory.getApplicationStartup());
currentRegistryProcessors.clear();

// Next, invoke the BeanDefinitionRegistryPostProcessors that implement Ordered.
postProcessorNames = beanFactory.getBeanNamesForType(BeanDefinitionRegistryPostProcessor.class, true, false);
for (String ppName : postProcessorNames) {
    if (!processedBeans.contains(ppName) && beanFactory.isTypeMatch(ppName, Ordered.class)) {
        currentRegistryProcessors.add(beanFactory.getBean(ppName, BeanDefinitionRegistryPostProcessor.class));
        processedBeans.add(ppName);
    }
}
sortPostProcessors(currentRegistryProcessors, beanFactory);
registryProcessors.addAll(currentRegistryProcessors);
invokeBeanDefinitionRegistryPostProcessors(currentRegistryProcessors, registry, beanFactory.getApplicationStartup());
currentRegistryProcessors.clear();

// Finally, invoke all other BeanDefinitionRegistryPostProcessors until no further ones appear.
boolean reiterate = true;
while (reiterate) {
    reiterate = false;
    postProcessorNames = beanFactory.getBeanNamesForType(BeanDefinitionRegistryPostProcessor.class, true, false);
    for (String ppName : postProcessorNames) {
        if (!processedBeans.contains(ppName)) {
            currentRegistryProcessors.add(beanFactory.getBean(ppName, BeanDefinitionRegistryPostProcessor.class));
            processedBeans.add(ppName);
            reiterate = true;
        }
    }
    sortPostProcessors(currentRegistryProcessors, beanFactory);
    registryProcessors.addAll(currentRegistryProcessors);
    invokeBeanDefinitionRegistryPostProcessors(currentRegistryProcessors, registry, beanFactory.getApplicationStartup());
    currentRegistryProcessors.clear();
}

// Now, invoke the postProcessBeanFactory callback of all processors handled so far.
invokeBeanFactoryPostProcessors(registryProcessors, beanFactory);
invokeBeanFactoryPostProcessors(regularPostProcessors, beanFactory);
```

完整方法后半段还会：

- 处理通过 `context.addBeanFactoryPostProcessor(...)` 编程式加入的 `regularPostProcessors`（它们在注册表后处理器之后调用一次）；
- 继续查找普通 `BeanFactoryPostProcessor`，同样按 `PriorityOrdered`、`Ordered`、其余三类调用，并用 `processedBeans` 避免重复调用；
- 最后调用 `beanFactory.clearMetadataCache()`，因为 BeanDefinition 可能已被修改，旧的合并定义元数据缓存必须失效。

常见实现与注意点：

| 实现 | 作用 | 注意 |
| :-- | :-- | :-- |
| `ConfigurationClassPostProcessor` | 解析配置类、注册 `@Bean`、增强 FULL `@Configuration` | 实现 `PriorityOrdered`，`getOrder()` 为 `Ordered.LOWEST_PRECEDENCE`，在 `PriorityOrdered` 组内靠后但早于 `Ordered` 与普通 BDRPP |
| `PropertySourcesPlaceholderConfigurer` | 解析 `${...}` 占位符并写入 BeanDefinition 属性 | 建议用 `static @Bean` 声明，避免让配置类自身过早实例化 |
| `PropertyOverrideConfigurer` | 用属性文件覆盖 Bean 属性值 | 只对已存在的属性生效；需要明确覆盖策略 |
| `CustomEditorConfigurer` | 注册自定义 `PropertyEditor` | 面向 XML/PropertyValues 的字符串到对象转换 |
| `CustomScopeConfigurer` | 注册自定义作用域 | 必须在有 Bean 依赖该作用域之前执行 |
| 用户自定义 BDRPP | 动态增删 BeanDefinition、按环境注册不同实现 | 注册新 Bean 后要留意是否会触发新一轮后处理器/配置类解析 |

如果 `@Bean` 方法返回 `BeanFactoryPostProcessor` 或 `BeanDefinitionRegistryPostProcessor`，推荐声明为 `static`：后处理器本身需要在普通 Bean 创建前实例化，非静态方法会迫使宿主配置类提前实例化，可能导致 FULL 模式代理无法增强或触发过早初始化警告。

### BeanPostProcessor

`BeanPostProcessor` 是 Bean 实例级扩展的核心接口，定义两个默认方法：`default @Nullable Object postProcessBeforeInitialization(Object bean, String beanName)` 与 `default @Nullable Object postProcessAfterInitialization(Object bean, String beanName)`；两个默认实现都原样返回传入的 `bean`，只实现关心的回调即可。

两个方法的调用点位于 `AbstractAutowireCapableBeanFactory.initializeBean`：`postProcessBeforeInitialization` 在 `InitializingBean.afterPropertiesSet()` 与自定义 init 方法之前执行，`postProcessAfterInitialization` 在所有初始化回调之后执行。常见回调顺序是：基础 Aware → `ApplicationContextAwareProcessor` 的上下文 Aware → `BeanPostProcessor.postProcessBeforeInitialization`（包括 `CommonAnnotationBeanPostProcessor` 处理 `@PostConstruct`）→ `InitializingBean.afterPropertiesSet` → 自定义 init 方法 → `BeanPostProcessor.postProcessAfterInitialization`（包括 AOP 代理创建）→ 返回最终对象。

7.1.1 的核心 `initializeBean` 与 `invokeInitMethods` 如下：

```java
protected Object initializeBean(String beanName, Object bean, @Nullable RootBeanDefinition mbd) {
    // Skip initialization of a NullBean
    if (bean.getClass() == NullBean.class) {
        return bean;
    }

    invokeAwareMethods(beanName, bean);

    Object wrappedBean = bean;
    if (mbd == null || !mbd.isSynthetic()) {
        wrappedBean = applyBeanPostProcessorsBeforeInitialization(wrappedBean, beanName);
    }

    try {
        invokeInitMethods(beanName, wrappedBean, mbd);
    }
    catch (Throwable ex) {
        throw new BeanCreationException(
                (mbd != null ? mbd.getResourceDescription() : null), beanName, ex.getMessage(), ex);
    }
    if (mbd == null || !mbd.isSynthetic()) {
        wrappedBean = applyBeanPostProcessorsAfterInitialization(wrappedBean, beanName);
    }

    return wrappedBean;
}
```

```java
protected void invokeInitMethods(String beanName, Object bean, @Nullable RootBeanDefinition mbd)
        throws Throwable {

    boolean isInitializingBean = (bean instanceof InitializingBean);
    if (isInitializingBean && (mbd == null || !mbd.hasAnyExternallyManagedInitMethod("afterPropertiesSet"))) {
        if (logger.isTraceEnabled()) {
            logger.trace("Invoking afterPropertiesSet() on bean with name '" + beanName + "'");
        }
        ((InitializingBean) bean).afterPropertiesSet();
    }

    if (mbd != null && bean.getClass() != NullBean.class) {
        String[] initMethodNames = mbd.getInitMethodNames();
        if (initMethodNames != null) {
            for (String initMethodName : initMethodNames) {
                if (StringUtils.hasLength(initMethodName) &&
                        !(isInitializingBean && "afterPropertiesSet".equals(initMethodName)) &&
                        !mbd.hasAnyExternallyManagedInitMethod(initMethodName)) {
                    invokeCustomInitMethod(beanName, bean, mbd, initMethodName);
                }
            }
        }
    }
}
```

7.1.1 的语义细节：

- `NullBean` 会跳过初始化；合成的 Bean（`mbd.isSynthetic()`）不执行普通 BPP 的前后置回调；
- `invokeInitMethods` 用 `hasAnyExternallyManagedInitMethod` 避免同一个 init 方法被外部管理器和 `InitializingBean`/`initMethod` 重复调用；同名 `afterPropertiesSet` 不会执行两次；
- `getInitMethodNames()` 返回数组：`@Bean(initMethod=...)` 目前仍只能写一个名称，但 `RootBeanDefinition` 可以容纳多个自定义初始化方法；
- BPP 返回 `null` 时有明确语义：`postProcessBeforeInitialization` 返回 `null` 时后续 BPP 不再被调用；`postProcessAfterInitialization` 返回非空对象时，该对象成为后续处理与最终 `exposedObject`，返回 `null` 时保留之前的结果。

细分接口决定了 BPP 能介入的阶段：

| 接口 | 关键方法 | 时机与典型实现 |
| :-- | :-- | :-- |
| `InstantiationAwareBeanPostProcessor` | `postProcessBeforeInstantiation`、`postProcessAfterInstantiation`、`postProcessProperties` | 实例化前可返回代理直接短路；实例化后、属性填充前可跳过填充；属性阶段可修改 `PropertyValues` |
| `SmartInstantiationAwareBeanPostProcessor` | `predictBeanType`、`determineCandidateConstructors`、`getEarlyBeanReference` | 构造器选择、类型预测、循环依赖中的早期引用包装（AOP 常用） |
| `MergedBeanDefinitionPostProcessor` | `postProcessMergedBeanDefinition` | 在实例化后、属性填充前扫描注解元数据并缓存，例如 `@Autowired`、`@Resource` 元数据 |
| `DestructionAwareBeanPostProcessor` | `postProcessBeforeDestruction` | 销毁前回调，如 `@PreDestroy`、Bean Validation 清理资源 |

这里要纠正旧版本资料里的一处常见混淆：7.1.1 的 `InstantiationAwareBeanPostProcessor.postProcessProperties` 默认实现是**原样返回传入的 `PropertyValues`**，不是返回 `null`；返回 `null` 才会中止属性填充。旧版 `postProcessPropertyValues` 已在 7.x 移除，不要再基于旧签名实现。

另一个重要区别是“短路实例化”：

- 如果 BPP 的 `postProcessBeforeInstantiation` 返回非空对象，容器会调用 `postProcessAfterInitialization` 包装该对象，然后直接返回，不再走 `doCreateBean` 的实例化、`populateBean` 与 init 回调；AOP 的 `AbstractAutoProxyCreator` 正是利用这个钩子为带有自定义 `TargetSource` 的 Bean 提前返回代理。
- 普通 AOP 代理通常发生在 `postProcessAfterInitialization`，所以依赖 AOP 的 Bean 在循环依赖中比较敏感：早期引用可能暴露原始对象，而最终对象是代理。后续 `doCreateBean` 的 `allowRawInjectionDespiteWrapping` 校验就是为此准备的。

常见的内建/框架 BPP 可以按职责记忆：

| 后处理器 | 职责 |
| :-- | :-- |
| `ApplicationContextAwareProcessor` | 调用上下文相关 Aware 接口 |
| `ApplicationListenerDetector` | 识别监听器 Bean，初始化后注册到事件监听器集合，销毁前移除 |
| `AutowiredAnnotationBeanPostProcessor` | 解析 `@Autowired`、`@Value`、构造器候选 |
| `CommonAnnotationBeanPostProcessor` | 解析 `@Resource`、`@PostConstruct`、`@PreDestroy` |
| `AbstractAutoProxyCreator` 及其子类 | 根据切面/事务/异步/缓存等生成代理 |
| `PersistenceExceptionTranslationPostProcessor` | 持久化异常转译代理 |
| `AsyncAnnotationBeanPostProcessor` | `@Async` 方法异步代理 |
| `ConfigurationPropertiesBindingPostProcessor`（Boot） | `@ConfigurationProperties` 属性绑定 |

### BeanPostProcessor Registration

BPP 本身也是 Bean，但在 Bean 创建之前就要准备好，因此 `registerBeanPostProcessors(beanFactory)` 采用特殊的注册策略。7.1.1 在主流程中按以下顺序排序和注册：

```java
// First, register the BeanPostProcessors that implement PriorityOrdered.
sortPostProcessors(priorityOrderedPostProcessors, beanFactory);
registerBeanPostProcessors(beanFactory, priorityOrderedPostProcessors);

// Next, register the BeanPostProcessors that implement Ordered.
List<BeanPostProcessor> orderedPostProcessors = new ArrayList<>(orderedPostProcessorNames.size());
for (String ppName : orderedPostProcessorNames) {
    BeanPostProcessor pp = beanFactory.getBean(ppName, BeanPostProcessor.class);
    orderedPostProcessors.add(pp);
    if (pp instanceof MergedBeanDefinitionPostProcessor) {
        internalPostProcessors.add(pp);
    }
}
sortPostProcessors(orderedPostProcessors, beanFactory);
registerBeanPostProcessors(beanFactory, orderedPostProcessors);

// Now, register all regular BeanPostProcessors.
List<BeanPostProcessor> nonOrderedPostProcessors = new ArrayList<>(nonOrderedPostProcessorNames.size());
for (String ppName : nonOrderedPostProcessorNames) {
    BeanPostProcessor pp = beanFactory.getBean(ppName, BeanPostProcessor.class);
    nonOrderedPostProcessors.add(pp);
    if (pp instanceof MergedBeanDefinitionPostProcessor) {
        internalPostProcessors.add(pp);
    }
}
registerBeanPostProcessors(beanFactory, nonOrderedPostProcessors);

// Finally, re-register all internal BeanPostProcessors.
sortPostProcessors(internalPostProcessors, beanFactory);
registerBeanPostProcessors(beanFactory, internalPostProcessors);

// Re-register post-processor for detecting inner beans as ApplicationListeners,
// moving it to the end of the processor chain (for picking up proxies etc).
beanFactory.addBeanPostProcessor(new ApplicationListenerDetector(applicationContext));
```

规则小结：

- 排序优先级是 `PriorityOrdered` 先于 `Ordered`；未实现排序接口的普通 BPP 按 BeanDefinition 注册顺序处理；同一优先级内使用 `OrderComparator` 排序。
- 所有 `MergedBeanDefinitionPostProcessor`（包括 `AutowiredAnnotationBeanPostProcessor`、`CommonAnnotationBeanPostProcessor` 等）会额外收集并重新注册到链尾，确保它们处理的是初始化后、代理前的最新合并定义。
- `ApplicationListenerDetector` 在最后被重新注册，保证监听器 Bean 如果经过 AOP 代理，最终注册到多播器的是代理对象而不是原始对象。
- 如果自定义 BPP 声明为 `@Bean` 方法，尽量使用 `static @Bean` 或独立的配置类，避免在 BPP 实例化时触发宿主配置类及其依赖提前创建；`BeanPostProcessorChecker` 会在“普通 Bean 在 BPP 尚未完全注册期间被创建”时记录告警。
- BPP 之间互相依赖会放大启动顺序问题：BPP 的构造器依赖可能触发其他 Bean 提前实例化，应保持 BPP 尽量薄、只依赖基础设施 Bean。

### BeanFactoryInitializer and Background Bootstrap

`BeanFactoryInitializer`（`org.springframework.beans.factory` 包，`@since 6.2`）的接口声明为 `public interface BeanFactoryInitializer<F extends ListableBeanFactory>`，唯一方法是 `void initialize(F beanFactory)`；它在 `finishBeanFactoryInitialization` 中、普通单例预实例化之前被调用。

它适合需要在所有普通 Bean 初始化前调整 BeanFactory 的场景，例如注册自定义转换服务、按条件设置依赖解析器。与 `BeanFactoryPostProcessor` 不同，`BeanFactoryInitializer` 运行在 BeanDefinition 后处理完成之后、单例实例化之前，拿到的是 `ListableBeanFactory` 泛型对应的 BeanFactory 实例；与 `SmartInitializingSingleton` 相比，它又早得多。

`backgroundInit` 与 `bootstrapExecutor` 是 6.2 起的并发引导机制：

- 通过 `AbstractBeanDefinition.setBackgroundInit(true)` 标记的 Bean，可以在 `bootstrapExecutor` 指定的线程池上初始化；
- `finishBeanFactoryInitialization` 会把容器中名为 `bootstrapExecutor` 的 `Executor` Bean 设置到 BeanFactory；`preInstantiateSingletons` 先启动背景初始化，再在主线程处理普通单例；
- 主线程 Bean 直接依赖尚未完成的 background-init Bean 时，源码会在 `checkMergedBeanDefinition` 中检查并报错，提示改为依赖 `ObjectProvider`、延迟获取，或显式声明 `depends-on` 调整顺序；反向依赖（背景 Bean 依赖已就绪 Bean）以及循环依赖的处理也有专门约束；
- `DefaultSingletonBeanRegistry` 在 7.1.1 中使用 `singletonLock`、`lenientCreationLock` 与线程归属判断来避免“在非创建线程中推断早期引用”。`getSingleton(beanName, allowEarlyReference)` 先在无锁路径查 `singletonObjects`，需要提前引用时再 `tryLock` 并 double-check；这比早期版本简单 `synchronized(singletonObjects)` 的行为更复杂，阅读源码时不要按旧印象推断锁范围。

## getBean

`getBean` 是容器运行期的入口，但真正的工作由 `AbstractBeanFactory.doGetBean` 和 `AbstractAutowireCapableBeanFactory` 分层完成：前者负责名称转换、缓存查询、父容器委派、`depends-on`、作用域选择与 `FactoryBean` 解引用；后者负责实例化、属性填充、初始化和销毁登记。

<div style="text-align: center;">

![getBean 到单例的创建流水线](img/ioc-getbean-creation-pipeline.svg)

</div>

<p style="text-align: center;">图 5. 从 getBean 到单例的主流水线：先查三级缓存与父容器，再进入 createBean；doCreateBean 完成实例化、提前暴露、populateBean、initializeBean，最后登记销毁回调并返回最终对象。</p>

### doGetBean

`doGetBean` 的完整主干（7.1.1）如下：

```java
@SuppressWarnings("unchecked")
protected <T> T doGetBean(
        String name, @Nullable Class<T> requiredType, @Nullable Object @Nullable [] args, boolean typeCheckOnly)
        throws BeansException {

    String beanName = transformedBeanName(name);
    Object beanInstance;

    // Eagerly check singleton cache for manually registered singletons.
    Object sharedInstance = getSingleton(beanName);
    if (sharedInstance != null && args == null) {
        if (logger.isTraceEnabled()) {
            if (isSingletonCurrentlyInCreation(beanName)) {
                logger.trace("Returning eagerly cached instance of singleton bean '" + beanName +
                        "' that is not fully initialized yet - a consequence of a circular reference");
            }
            else {
                logger.trace("Returning cached instance of singleton bean '" + beanName + "'");
            }
        }
        beanInstance = getObjectForBeanInstance(sharedInstance, requiredType, name, beanName, null);
    }

    else {
        // Fail if we're already creating this bean instance:
        // We're assumably within a circular reference.
        if (isPrototypeCurrentlyInCreation(beanName)) {
            throw new BeanCurrentlyInCreationException(beanName);
        }

        // Check if bean definition exists in this factory.
        BeanFactory parentBeanFactory = getParentBeanFactory();
        if (parentBeanFactory != null && !containsBeanDefinition(beanName)) {
            // Not found -> check parent.
            String nameToLookup = originalBeanName(name);
            if (parentBeanFactory instanceof AbstractBeanFactory abf) {
                return abf.doGetBean(nameToLookup, requiredType, args, typeCheckOnly);
            }
            else if (args != null) {
                // Delegation to parent with explicit args.
                return (T) parentBeanFactory.getBean(nameToLookup, args);
            }
            else if (requiredType != null) {
                // No args -> delegate to standard getBean method.
                return parentBeanFactory.getBean(nameToLookup, requiredType);
            }
            else {
                return (T) parentBeanFactory.getBean(nameToLookup);
            }
        }

        if (!typeCheckOnly) {
            markBeanAsCreated(beanName);
        }

        StartupStep beanCreation = this.applicationStartup.start("spring.beans.instantiate")
                .tag("beanName", name);
        try {
            if (requiredType != null) {
                beanCreation.tag("beanType", requiredType::toString);
            }
            RootBeanDefinition mbd = getMergedLocalBeanDefinition(beanName);
            checkMergedBeanDefinition(mbd, beanName, args);

            // Guarantee initialization of beans that the current bean depends on.
            String[] dependsOn = mbd.getDependsOn();
            if (dependsOn != null) {
                for (String dep : dependsOn) {
                    if (isDependent(beanName, dep)) {
                        throw new BeanCreationException(mbd.getResourceDescription(), beanName,
                                "Circular depends-on relationship between '" + beanName + "' and '" + dep + "'");
                    }
                    registerDependentBean(dep, beanName);
                    try {
                        getBean(dep);
                    }
                    catch (NoSuchBeanDefinitionException ex) {
                        throw new BeanCreationException(mbd.getResourceDescription(), beanName,
                                "'" + beanName + "' depends on missing bean '" + dep + "'", ex);
                    }
                    catch (BeanCreationException ex) {
                        if (requiredType != null) {
                            // Wrap exception with current bean metadata but only if specifically
                            // requested (indicated by required type), not for depends-on cascades.
                            throw new BeanCreationException(mbd.getResourceDescription(), beanName,
                                    "Failed to initialize dependency '" + ex.getBeanName() + "' of " +
                                            requiredType.getSimpleName() + " bean '" + beanName + "': " +
                                            ex.getMessage(), ex);
                        }
                        throw ex;
                    }
                }
            }

            // Create bean instance.
            if (mbd.isSingleton()) {
                sharedInstance = getSingleton(beanName, () -> {
                    try {
                        return createBean(beanName, mbd, args);
                    }
                    catch (BeansException ex) {
                        // Explicitly remove instance from singleton cache: It might have been put there
                        // eagerly by the creation process, to allow for circular reference resolution.
                        // Also remove any beans that received a temporary reference to the bean.
                        destroySingleton(beanName);
                        throw ex;
                    }
                });
                beanInstance = getObjectForBeanInstance(sharedInstance, requiredType, name, beanName, mbd);
            }

            else if (mbd.isPrototype()) {
                // It's a prototype -> create a new instance.
                Object prototypeInstance = null;
                try {
                    beforePrototypeCreation(beanName);
                    prototypeInstance = createBean(beanName, mbd, args);
                }
                finally {
                    afterPrototypeCreation(beanName);
                }
                beanInstance = getObjectForBeanInstance(prototypeInstance, requiredType, name, beanName, mbd);
            }

            else {
                String scopeName = mbd.getScope();
                if (!StringUtils.hasLength(scopeName)) {
                    throw new IllegalStateException("No scope name defined for bean '" + beanName + "'");
                }
                Scope scope = this.scopes.get(scopeName);
                if (scope == null) {
                    throw new IllegalStateException("No Scope registered for scope name '" + scopeName + "'");
                }
                try {
                    Object scopedInstance = scope.get(beanName, () -> {
                        beforePrototypeCreation(beanName);
                        try {
                            return createBean(beanName, mbd, args);
                        }
                        finally {
                            afterPrototypeCreation(beanName);
                        }
                    });
                    beanInstance = getObjectForBeanInstance(scopedInstance, requiredType, name, beanName, mbd);
                }
                catch (IllegalStateException ex) {
                    throw new ScopeNotActiveException(beanName, scopeName, ex);
                }
            }
        }
        catch (BeansException ex) {
            beanCreation.tag("exception", ex.getClass().toString());
            beanCreation.tag("message", String.valueOf(ex.getMessage()));
            cleanupAfterBeanCreationFailure(beanName);
            throw ex;
        }
        finally {
            beanCreation.end();
            if (!isCacheBeanMetadata()) {
                clearMergedBeanDefinition(beanName);
            }
        }
    }

    return adaptBeanInstance(name, beanInstance, requiredType);
}
```

读这段源码时抓住几个行为分叉：

- `transformedBeanName(name)` 去掉 `&` 前缀并解析别名；因此 `getBean("&factory")` 返回工厂本身，`getBean("factory")` 返回产品。
- 单例缓存检查在最前面，且要求 `args == null`；带显式构造参数的 `getBean(name, args)` 只在首次创建单例或创建 prototype 时使用这些参数，如果单例已经存在，仍返回已缓存实例，`args` 不会重新应用（方法 Javadoc 也明确说明 args 仅用于创建新实例）。
- prototype 正在创建时再次请求同一个名称会直接抛 `BeanCurrentlyInCreationException`，避免无限递归。
- 父容器只在当前 BeanFactory 没有该 BeanDefinition 时参与查找；父容器找到后按 `originalBeanName` 委派，因此别名不会在跨越父子容器时错误地改写。
- `depends-on` 指向的 Bean 会先 `getBean(dep)`，并记录依赖关系；检测到循环的 depends-on 会抛 `BeanCreationException`，这与字段/setter 循环依赖是不同的问题。
- 单例创建异常时会 `destroySingleton` 清理可能已经放入缓存的早期引用；最终 `adaptBeanInstance` 检查类型匹配，必要时通过 `TypeConverter` 转换或抛 `BeanNotOfRequiredTypeException`。
- 非缓存元数据的 BeanFactory（例如可缓存元数据的 BeanFactory 默认开启缓存；`ConfigurableBeanFactory.setCacheBeanMetadata(false)` 可关闭）在每次 `doGetBean` 后清理合并后的 BeanDefinition，避免动态刷新场景占用内存。

### getSingleton

`DefaultSingletonBeanRegistry` 维护单例的三级缓存。7.1.1 的 `getSingleton(beanName, allowEarlyReference)` 如下：

```java
protected @Nullable Object getSingleton(String beanName, boolean allowEarlyReference) {
    // Quick check for existing instance without full singleton lock.
    Object singletonObject = this.singletonObjects.get(beanName);
    if (singletonObject == null && isSingletonCurrentlyInCreation(beanName)) {
        singletonObject = this.earlySingletonObjects.get(beanName);
        if (singletonObject == null && allowEarlyReference) {
            if (!this.singletonLock.tryLock()) {
                // Avoid early singleton inference outside of original creation thread.
                return null;
            }
            try {
                // Consistent creation of early reference within full singleton lock.
                singletonObject = this.singletonObjects.get(beanName);
                if (singletonObject == null) {
                    singletonObject = this.earlySingletonObjects.get(beanName);
                    if (singletonObject == null) {
                        ObjectFactory<?> singletonFactory = this.singletonFactories.get(beanName);
                        if (singletonFactory != null) {
                            singletonObject = singletonFactory.getObject();
                            // Singleton could have been added or removed in the meantime.
                            if (this.singletonFactories.remove(beanName) != null) {
                                this.earlySingletonObjects.put(beanName, singletonObject);
                            }
                            else {
                                singletonObject = this.singletonObjects.get(beanName);
                            }
                        }
                    }
                }
            }
            finally {
                this.singletonLock.unlock();
            }
        }
    }
    return singletonObject;
}
```

三级缓存的职责：

| 缓存 | 内容 | 写入时机 | 读取目的 |
| :-- | :-- | :-- | :-- |
| `singletonObjects` | 完整可用的单例对象 | 单例全部创建完成后 | 最快路径直接返回 |
| `earlySingletonObjects` | 提前解析出的早期引用（可能经过 BPP 包装） | 执行 `singletonFactories` 中的工厂后 | 避免同一早期引用反复求值 |
| `singletonFactories` | `ObjectFactory<?>` | 实例化后、属性填充前 | 延迟决定是否提前生成代理引用 |

`getSingleton(String, ObjectFactory<?>)` 负责“缓存未命中时创建”：先检查 `singletonsCurrentlyInDestruction`，再标记 `beforeSingletonCreation`，调用 `singletonFactory.getObject()`，成功后 `addSingleton`、清理创建标记，并触发 `afterSingletonCreation`。7.1.1 对异常采用 `addSuppressed` 保留创建期间的原始异常；如果工厂返回 `null`，不会当作正常单例缓存（由上层处理 `NullBean` 或异常）。`getSingleton(beanName)` 是快捷重载，默认允许提前引用（委托 `getSingleton(beanName, true)`）；`getSingleton(beanName, false)` 只用于创建完成后的一致性校验等场景，不会从 `singletonFactories` 解析早期引用。

`singletonLock` 的使用要结合并发设计理解：7.1.1 在无锁时先读并发 Map，只有需要从 `singletonFactories` 解析早期引用时才 `tryLock`；拿不到锁说明当前不在原始创建线程或锁被占用，直接返回 `null`，避免在非创建线程中“凭空推断”早期引用。单例创建锁本身还区分完整锁与 `lenientCreationLock`，用于处理 `backgroundInit` 场景的等待与重入检查。

#### Circular References

循环依赖是理解和排查 Spring Bean 创建失败的经典问题。先明确默认值，避免被旧资料误导：

- **Spring Framework**：`DefaultListableBeanFactory.allowCircularReferences` 默认是 `true`，允许通过三级缓存解决字段/setter 注入的循环引用；
- **Spring Boot**：从 2.6 起默认设置 `spring.main.allow-circular-references=false`，Boot 应用若要依赖循环引用必须显式打开；这与 Framework 的默认值不同，读源码时不要混用；
- **构造器注入**：即使 `allowCircularReferences=true` 也无法解决，因为创建 A 时需要先构造 B，而创建 B 又需要 A，A 还没有对象可以提前暴露；
- **prototype**：每次创建新对象且不进入单例缓存，无法提前暴露，同样无法解决。

三级缓存解决 setter/field 循环的流程见下图：

<div style="text-align: center;">

![三级缓存解开 A 与 B 的循环依赖](img/ioc-circular-reference-flow.svg)

</div>

<p style="text-align: center;">图 6. 三级缓存解开循环依赖：A 实例化后把 ObjectFactory 放入三级缓存；B 注入 A 时从工厂取出早期引用，完成 B 后 A 再注入成品 B；AOP 代理会导致早期引用与最终对象不一致，需要额外校验。</p>

在 `doCreateBean` 中，决定是否暴露早期引用的代码是：

```java
// Eagerly cache singletons to be able to resolve circular references
// even when triggered by lifecycle interfaces like BeanFactoryAware.
boolean earlySingletonExposure = (mbd.isSingleton() && this.allowCircularReferences &&
        isSingletonCurrentlyInCreation(beanName));
if (earlySingletonExposure) {
    if (logger.isTraceEnabled()) {
        logger.trace("Eagerly caching bean '" + beanName +
                "' to allow for resolving potential circular references");
    }
    addSingletonFactory(beanName, () -> getEarlyBeanReference(beanName, mbd, bean));
}
```

随后 `doCreateBean` 在 `populateBean` 与 `initializeBean` 之后检查最终对象与早期引用是否一致：

- 如果 `exposedObject == bean`，说明初始化没有把 Bean 包装成新对象，直接用早期引用与当前对象对齐；
- 如果 `exposedObject != bean`（典型是 `postProcessAfterInitialization` 返回了 AOP 代理），且已经有其他 Bean 注入了原始 `bean`，则在 `allowRawInjectionDespiteWrapping=false`（默认）下抛 `BeanCurrentlyInCreationException`，提示“raw version injected but eventually wrapped”；
- `@Async`、`@Transactional`、自定义 AOP 代理都有可能在初始化后生成代理；如果早期引用返回的是原始对象，而最终对象是代理，循环依赖就可能暴露原始对象。`@EnableAspectJAutoProxy(exposeProxy = true)` 或 `allowRawInjectionDespiteWrapping=true` 都不是推荐修复；应重构循环、改用 `@Lazy`/`ObjectProvider`，或把代理相关依赖移出循环。

实践中的修复优先级：

1. 重新划分职责，消除 A 与 B 的双向依赖（最常见也最可靠）；
2. 构造器注入场景改为把依赖下沉到方法参数，或用 `@Lazy` 注入代理打破构造期依赖；
3. 使用 `ObjectProvider<B>` 在需要时延迟获取，避免 A 的属性填充阶段强迫创建 B；
4. 只有遗留代码无法重构时，才考虑在 Boot 中显式开启 `allow-circular-references`，并同步检查 `@Async`/事务代理的影响。

### getObjectForBeanInstance

`getObjectForBeanInstance` 负责把 `getBean` 查到的“容器实例”转成“调用者需要的对象”。它的 7.1.1 实现如下：

```java
protected Object getObjectForBeanInstance(Object beanInstance, @Nullable Class<?> requiredType,
        String name, String beanName, @Nullable RootBeanDefinition mbd) {

    // Don't let calling code try to dereference the factory if the bean isn't a factory.
    if (BeanFactoryUtils.isFactoryDereference(name)) {
        if (beanInstance instanceof NullBean) {
            return beanInstance;
        }
        if (!(beanInstance instanceof FactoryBean)) {
            throw new BeanIsNotAFactoryException(beanName, beanInstance.getClass());
        }
        if (mbd != null) {
            mbd.isFactoryBean = true;
        }
        return beanInstance;
    }

    // Now we have the bean instance, which may be a normal bean or a FactoryBean.
    // If it's a FactoryBean, we use it to create a bean instance, unless the
    // caller actually wants a reference to the factory.
    if (!(beanInstance instanceof FactoryBean<?> factoryBean)) {
        return beanInstance;
    }

    Object object = null;
    if (mbd != null) {
        mbd.isFactoryBean = true;
    }
    else {
        object = getCachedObjectForFactoryBean(beanName);
    }
    if (object == null) {
        // Return bean instance from factory.
        // Caches object obtained from FactoryBean if it is a singleton.
        if (mbd == null && containsBeanDefinition(beanName)) {
            mbd = getMergedLocalBeanDefinition(beanName);
        }
        boolean synthetic = (mbd != null && mbd.isSynthetic());
        object = getObjectFromFactoryBean(factoryBean, requiredType, beanName, !synthetic);
    }
    return object;
}
```

这段代码解释了几个常见现象：

- 普通 Bean 直接返回；`FactoryBean` 在名称没有 `&` 前缀时调用 `getObjectFromFactoryBean` 取得产品，带 `&` 前缀则返回工厂对象本身；对非 `FactoryBean` 使用 `&` 会抛 `BeanIsNotAFactoryException`。
- `mbd.isFactoryBean = true` 是合并定义上的标记，用于后续类型检查区分“工厂类型”和“产品类型”；不要在业务代码依赖这个内部字段。
- 合成 Bean（`synthetic`）不会把产品缓存到 `factoryBeanObjectCache`，这与 `SmartFactoryBean` 的缓存差异是两套独立逻辑。
- 7.1.1 的 `getObjectForBeanInstance` 签名额外携带 `requiredType` 参数，并透传给 `getObjectFromFactoryBean` / `SmartFactoryBean.getObject(requiredType)`，以支持按请求类型获取工厂产品或校验兼容性；这是旧版 6.x 签名之外的重要变化。
- `getObjectFromFactoryBean` 对普通单例工厂会同步执行 `getObject()` 并缓存产品；如果 `getObject()` 返回 `null`，当前正在创建时会抛 `BeanCurrentlyInCreationException`，否则生成 `NullBean`；非单例工厂则每次直接调用 `getObject()`。

### createBean

`doGetBean` 在确定需要创建实例后，会走 `createBean(beanName, mbd, args)`：

```java
protected Object createBean(String beanName, RootBeanDefinition mbd, @Nullable Object @Nullable [] args)
        throws BeanCreationException {

    if (logger.isTraceEnabled()) {
        logger.trace("Creating instance of bean '" + beanName + "'");
    }
    RootBeanDefinition mbdToUse = mbd;

    // Make sure bean class is actually resolved at this point, and
    // clone the bean definition in case of a dynamically resolved Class
    // which cannot be stored in the shared merged bean definition.
    Class<?> resolvedClass = resolveBeanClass(mbd, beanName);
    if (resolvedClass != null && !mbd.hasBeanClass() && mbd.getBeanClassName() != null) {
        mbdToUse = new RootBeanDefinition(mbd);
        mbdToUse.setBeanClass(resolvedClass);
        try {
            mbdToUse.prepareMethodOverrides();
        }
        catch (BeanDefinitionValidationException ex) {
            throw new BeanDefinitionStoreException(mbdToUse.getResourceDescription(),
                    beanName, "Validation of method overrides failed", ex);
        }
    }

    try {
        // Give BeanPostProcessors a chance to return a proxy instead of the target bean instance.
        Object bean = resolveBeforeInstantiation(beanName, mbdToUse);
        if (bean != null) {
            return bean;
        }
    }
    catch (Throwable ex) {
        throw new BeanCreationException(mbdToUse.getResourceDescription(), beanName,
                "BeanPostProcessor before instantiation of bean failed", ex);
    }

    try {
        Object beanInstance = doCreateBean(beanName, mbdToUse, args);
        if (logger.isTraceEnabled()) {
            logger.trace("Finished creating instance of bean '" + beanName + "'");
        }
        return beanInstance;
    }
    catch (BeanCreationException | ImplicitlyAppearedSingletonException ex) {
        // A previously detected exception with proper bean creation context already,
        // or illegal singleton state to be communicated up to DefaultSingletonBeanRegistry.
        throw ex;
    }
    catch (Throwable ex) {
        throw new BeanCreationException(
                mbdToUse.getResourceDescription(), beanName, "Unexpected exception during bean creation", ex);
    }
}
```

其关键阶段：

1. **解析 Bean 类**：`resolveBeanClass(mbd, beanName)` 可能根据 `beanClassName`、`factoryMethodName` 或父定义解析出 `Class`；如果原定义只有类名字符串，方法会动态解析并复制一份 `RootBeanDefinition`，避免改动共享的合并定义；
2. **准备方法覆盖**：解析出类后对副本调用 `prepareMethodOverrides()`，校验 `@Lookup`、`replace-method` 等方法覆盖是否合法；相关验证异常包装成 `BeanDefinitionStoreException`；
3. **实例化前短路**：`resolveBeforeInstantiation` 调用 `InstantiationAwareBeanPostProcessor.postProcessBeforeInstantiation`；一旦返回非空对象，调用 `postProcessAfterInitialization` 后直接返回，不再执行 `doCreateBean`；
4. **正常创建**：调用 `doCreateBean`；对已经带有 BeanCreationException 上下文或 `ImplicitlyAppearedSingletonException` 直接重抛，其他 Throwable 统一包装为 `BeanCreationException`。

### resolveBeforeInstantiation

`resolveBeforeInstantiation` 先给所有 `InstantiationAwareBeanPostProcessor` 的 `postProcessBeforeInstantiation` 机会。若某个后处理器返回非空对象，就不再走 `doCreateBean`，而是对这个对象调用 `postProcessAfterInitialization`，并返回最终代理/包装对象。短路路径意味着 `populateBean`、`@Autowired` 字段注入、`@PostConstruct`、`InitializingBean` 等普通创建阶段都不会执行，因此自定义 BPP 在这个阶段返回对象时要自行完成必要的初始化，或清楚它已经是一个完全构造好的对象。该机制常见于 `AbstractAutoProxyCreator` 对带自定义 `TargetSource` 的 Bean 提前生成代理，以及 Mockito 等测试框架的 `@MockBean` 支持。

### doCreateBean

`doCreateBean` 是实例创建的核心流程：

```java
protected Object doCreateBean(String beanName, RootBeanDefinition mbd, @Nullable Object @Nullable [] args)
        throws BeanCreationException {

    // Instantiate the bean.
    BeanWrapper instanceWrapper = null;
    if (mbd.isSingleton()) {
        instanceWrapper = this.factoryBeanInstanceCache.remove(beanName);
    }
    if (instanceWrapper == null) {
        instanceWrapper = createBeanInstance(beanName, mbd, args);
    }
    Object bean = instanceWrapper.getWrappedInstance();
    Class<?> beanType = instanceWrapper.getWrappedClass();
    if (beanType != NullBean.class) {
        mbd.resolvedTargetType = beanType;
    }

    // Allow post-processors to modify the merged bean definition.
    synchronized (mbd.postProcessingLock) {
        if (!mbd.postProcessed) {
            try {
                applyMergedBeanDefinitionPostProcessors(mbd, beanType, beanName);
            }
            catch (Throwable ex) {
                throw new BeanCreationException(mbd.getResourceDescription(), beanName,
                        "Post-processing of merged bean definition failed", ex);
            }
            mbd.markAsPostProcessed();
        }
    }

    // Eagerly cache singletons to be able to resolve circular references
    // even when triggered by lifecycle interfaces like BeanFactoryAware.
    boolean earlySingletonExposure = (mbd.isSingleton() && this.allowCircularReferences &&
            isSingletonCurrentlyInCreation(beanName));
    if (earlySingletonExposure) {
        if (logger.isTraceEnabled()) {
            logger.trace("Eagerly caching bean '" + beanName +
                    "' to allow for resolving potential circular references");
        }
        addSingletonFactory(beanName, () -> getEarlyBeanReference(beanName, mbd, bean));
    }

    // Initialize the bean instance.
    Object exposedObject = bean;
    try {
        populateBean(beanName, mbd, instanceWrapper);
        exposedObject = initializeBean(beanName, exposedObject, mbd);
    }
    catch (Throwable ex) {
        if (ex instanceof BeanCreationException bce && beanName.equals(bce.getBeanName())) {
            throw bce;
        }
        throw new BeanCreationException(mbd.getResourceDescription(), beanName, ex.getMessage(), ex);
    }

    if (earlySingletonExposure) {
        Object earlySingletonReference = getSingleton(beanName, false);
        if (earlySingletonReference != null) {
            if (exposedObject == bean) {
                exposedObject = earlySingletonReference;
            }
            else if (!this.allowRawInjectionDespiteWrapping && hasDependentBean(beanName)) {
                String[] dependentBeans = getDependentBeans(beanName);
                Set<String> actualDependentBeans = CollectionUtils.newLinkedHashSet(dependentBeans.length);
                for (String dependentBean : dependentBeans) {
                    if (!removeSingletonIfCreatedForTypeCheckOnly(dependentBean)) {
                        actualDependentBeans.add(dependentBean);
                    }
                }
                if (!actualDependentBeans.isEmpty()) {
                    throw new BeanCurrentlyInCreationException(beanName,
                            "Bean with name '" + beanName + "' has been injected into other beans [" +
                            StringUtils.collectionToCommaDelimitedString(actualDependentBeans) +
                            "] in its raw version as part of a circular reference, but has eventually been " +
                            "wrapped. This means that said other beans do not use the final version of the " +
                            "bean. This is often the result of over-eager type matching - consider using " +
                            "'getBeanNamesForType' with the 'allowEagerInit' flag turned off, for example.");
                }
            }
        }
    }

    // Register bean as disposable.
    try {
        registerDisposableBeanIfNecessary(beanName, bean, mbd);
    }
    catch (BeanDefinitionValidationException ex) {
        throw new BeanCreationException(
                mbd.getResourceDescription(), beanName, "Invalid destruction signature", ex);
    }

    return exposedObject;
}
```

分步解释：

- **实例化**：单例先从 `factoryBeanInstanceCache` 取可能缓存好的 `BeanWrapper`，否则调用 `createBeanInstance`。`createBeanInstance` 会按候选构造器、`instanceSupplier`、`@Bean` 工厂方法或默认无参构造器创建对象；`AutowiredAnnotationBeanPostProcessor.determineCandidateConstructors` 在构造器注入中参与候选筛选。
- **合并定义后处理**：对 `mbd.postProcessingLock` 同步，调用 `MergedBeanDefinitionPostProcessor`（如 `@Autowired`、`@Resource` 的元数据扫描）一次，之后标记已处理，避免重复扫描。
- **提前暴露**：满足单例、允许循环引用、正在创建三个条件时，把 `ObjectFactory` 注册到三级缓存；`getEarlyBeanReference` 允许 `SmartInstantiationAwareBeanPostProcessor` 返回早期代理，这是 AOP 与循环依赖交互的关键点。
- **填充与初始化**：`populateBean` 负责属性值写入与依赖注入，`initializeBean` 负责 Aware、BPP 前后置、初始化回调与返回最终对象；任何 Throwable 如果已经是当前 Bean 的 `BeanCreationException` 就直接抛，否则补充定义信息重新包装。
- **循环一致性校验**：已经暴露早期引用时，若最终 `exposedObject` 与原始 `bean` 不一致且存在依赖 Bean 使用原始对象，默认拒绝“raw injection despite wrapping”；这是比“循环依赖能否解开”更隐蔽的一类失败。
- **销毁登记**：`registerDisposableBeanIfNecessary` 只对单例登记销毁适配器；prototype、部分作用域 Bean 由作用域自行处理。

### populateBean

`populateBean` 在实例化后给对象填充属性与依赖：

```java
protected void populateBean(String beanName, RootBeanDefinition mbd, @Nullable BeanWrapper bw) {
    if (bw == null) {
        if (mbd.hasPropertyValues()) {
            throw new BeanCreationException(
                    mbd.getResourceDescription(), beanName, "Cannot apply property values to null instance");
        }
        else {
            // Skip property population phase for null instance.
            return;
        }
    }

    if (bw.getWrappedClass().isRecord()) {
        if (mbd.hasPropertyValues()) {
            throw new BeanCreationException(
                    mbd.getResourceDescription(), beanName, "Cannot apply property values to a record");
        }
        else {
            // Skip property population phase for records since they are immutable.
            return;
        }
    }

    // Give any InstantiationAwareBeanPostProcessors the opportunity to modify the
    // state of the bean before properties are set. This can be used, for example,
    // to support styles of field injection.
    if (!mbd.isSynthetic() && hasInstantiationAwareBeanPostProcessors()) {
        for (InstantiationAwareBeanPostProcessor bp : getBeanPostProcessorCache().instantiationAware) {
            if (!bp.postProcessAfterInstantiation(bw.getWrappedInstance(), beanName)) {
                return;
            }
        }
    }

    PropertyValues pvs = (mbd.hasPropertyValues() ? mbd.getPropertyValues() : null);

    int resolvedAutowireMode = mbd.getResolvedAutowireMode();
    if (resolvedAutowireMode == AUTOWIRE_BY_NAME || resolvedAutowireMode == AUTOWIRE_BY_TYPE) {
        MutablePropertyValues newPvs = new MutablePropertyValues(pvs);
        // Add property values based on autowire by name if applicable.
        if (resolvedAutowireMode == AUTOWIRE_BY_NAME) {
            autowireByName(beanName, mbd, bw, newPvs);
        }
        // Add property values based on autowire by type if applicable.
        if (resolvedAutowireMode == AUTOWIRE_BY_TYPE) {
            autowireByType(beanName, mbd, bw, newPvs);
        }
        pvs = newPvs;
    }
    if (hasInstantiationAwareBeanPostProcessors()) {
        if (pvs == null) {
            pvs = mbd.getPropertyValues();
        }
        for (InstantiationAwareBeanPostProcessor bp : getBeanPostProcessorCache().instantiationAware) {
            PropertyValues pvsToUse = bp.postProcessProperties(pvs, bw.getWrappedInstance(), beanName);
            if (pvsToUse == null) {
                return;
            }
            pvs = pvsToUse;
        }
    }

    boolean needsDepCheck = (mbd.getDependencyCheck() != AbstractBeanDefinition.DEPENDENCY_CHECK_NONE);
    if (needsDepCheck) {
        PropertyDescriptor[] filteredPds = filterPropertyDescriptorsForDependencyCheck(bw, mbd.allowCaching);
        checkDependencies(beanName, mbd, filteredPds, pvs);
    }

    if (pvs != null) {
        applyPropertyValues(beanName, mbd, bw, pvs);
    }
}
```

要点：

- `BeanWrapper` 为 `null` 时，如果定义带 `PropertyValues` 会抛异常，否则直接跳过；`NullBean` 走这条路径。
- `record` 是不可变类型，若带属性值会抛异常，否则跳过属性填充；构造器注入仍然是给 record 传值的正确方式。
- `postProcessAfterInstantiation` 在属性设置前调用，任意一个 `InstantiationAwareBeanPostProcessor` 返回 `false` 就跳过后续 `autowire`、`postProcessProperties` 与 `applyPropertyValues`；合成 Bean 不执行此回调。
- `autowireByName`/`autowireByType` 只处理 XML/BeanDefinition 的 `autowire` 模式；注解注入 `@Autowired`、`@Value`、`@Resource` 走的是后面的 `postProcessProperties`，由各自 BPP 修改 `PropertyValues`。
- `postProcessProperties` 返回 `null` 时立即返回，不再继续后续 BPP，也不执行 `applyPropertyValues`；默认实现原样返回传入的 `pvs`，因此普通自定义 BPP 没有显式返回时不会意外截断注入。
- `applyPropertyValues` 最终经 `BeanWrapper` 的类型转换写入属性；批量属性转换失败会汇总为 `BeanCreationException`，其中包含出错属性名和嵌套原因。

### initializeBean

`initializeBean` 与 `invokeInitMethods` 的源码已在前文 `BeanPostProcessor` 小节引用，这里补充它与 `populateBean` 的衔接关系及顺序细节：

1. `NullBean` 直接返回，不触发任何 Aware 与初始化回调；
2. `invokeAwareMethods` 依次回调 `BeanNameAware`、`BeanClassLoaderAware`、`BeanFactoryAware`；这三个接口不需要额外的 `BeanPostProcessor`，由 `AbstractAutowireCapableBeanFactory` 直接完成；
3. `ApplicationContextAwareProcessor` 处理的 `EnvironmentAware`、`EmbeddedValueResolverAware`、`ResourceLoaderAware`、`ApplicationEventPublisherAware`、`MessageSourceAware`、`ApplicationStartupAware`、`ApplicationContextAware` 位于后续的 `applyBeanPostProcessorsBeforeInitialization` 中，所以连接口回调顺序要先看它是否由上下文处理器提供；
4. `CommonAnnotationBeanPostProcessor` 在 before 阶段处理 `@PostConstruct`；随后才是 `InitializingBean.afterPropertiesSet()` 与自定义 init 方法；
5. `applyBeanPostProcessorsAfterInitialization` 返回的 `wrappedBean` 是最终对外暴露的对象；如果它和原始 `bean` 不同，`doCreateBean` 会做早期引用的 raw-injection 校验；AOP 代理通常就在这一步生成；
6. `invokeInitMethods` 中的 `mbd.getInitMethodNames()` 支持多个自定义初始化方法，且通过 `hasAnyExternallyManagedInitMethod` 避免与 `InitializingBean` 的同名方法重复调用；初始化方法中的异常会被包装为 `BeanCreationException`。

## Bean Lifecycle

把前面各节串起来，一个普通单例 Bean 的生命周期可以分为“定义期、实例化期、初始化期、运行期、销毁期”。下图按时间顺序汇总了关键回调与容器介入点：

<div style="text-align: center;">

![单例 Bean 从定义到销毁的完整生命周期](img/ioc-bean-lifecycle-detail.svg)

</div>

<p style="text-align: center;">图 7. Bean 生命周期全景：从 BeanDefinition 解析与后处理开始，经实例化、属性填充、Aware 与初始化回调、BPP 包装进入可用状态，最后在上下文关闭时按依赖逆序销毁。</p>

### Instantiation and Initialization

单例 Bean 从进入创建流程到对外可用，经历下列顺序：

1. **BeanDefinition 后处理**：`BeanFactoryPostProcessor` 与 `BeanDefinitionRegistryPostProcessor` 修改定义；
2. **实例化前拦截**：`InstantiationAwareBeanPostProcessor.postProcessBeforeInstantiation`，返回非空对象时短路创建，只再执行 `postProcessAfterInitialization`；
3. **实例化**：调用构造器、`@Bean` 工厂方法、静态工厂方法或 `Supplier`；构造器注入在这一步解决依赖；
4. **合并定义后处理**：`MergedBeanDefinitionPostProcessor.postProcessMergedBeanDefinition` 扫描 `@Autowired`、`@Resource` 等元数据；
5. **提前暴露（仅单例且允许循环引用）**：把 `ObjectFactory` 放入 `singletonFactories`，供循环依赖中的其他 Bean 获取早期引用；
6. **属性填充前拦截**：`InstantiationAwareBeanPostProcessor.postProcessAfterInstantiation`，返回 `false` 则跳过后续属性填充；
7. **属性填充与依赖注入**：XML 自动装配（若配置）、`InstantiationAwareBeanPostProcessor.postProcessProperties`（`@Autowired`、`@Value`、`@Resource`）、`applyPropertyValues`；
8. **基础 Aware 回调**：`BeanNameAware` → `BeanClassLoaderAware` → `BeanFactoryAware`；
9. **上下文 Aware 回调**：`ApplicationContextAwareProcessor` 依次回调 `EnvironmentAware`、`EmbeddedValueResolverAware`、`ResourceLoaderAware`、`ApplicationEventPublisherAware`、`MessageSourceAware`、`ApplicationStartupAware`、`ApplicationContextAware`；Web 上下文还会通过 `ServletContextAwareProcessor` 回调 Servlet 相关 Aware；
10. **初始化前置处理**：`BeanPostProcessor.postProcessBeforeInitialization`，其中包括 `CommonAnnotationBeanPostProcessor` 对 `@PostConstruct` 的调用；
11. **初始化接口与自定义方法**：`InitializingBean.afterPropertiesSet()` → 自定义 init 方法（`@Bean(initMethod=...)`、XML `init-method`、`RootBeanDefinition.getInitMethodNames()` 中的多个方法）；
12. **初始化后置处理**：`BeanPostProcessor.postProcessAfterInitialization`，AOP 代理、异步代理、事务代理通常在这里生成；返回对象成为最终对外暴露的对象；
13. **单例入库**：完整对象放入 `singletonObjects`，被依赖方可以继续完成初始化；
14. **全部单例完成后的回调**：`SmartInitializingSingleton.afterSingletonsInstantiated()`，在所有非懒加载单例完成后执行，适合跨 Bean 校验与缓存预热；
15. **容器启动生命周期**：`finishRefresh` 中的 `LifecycleProcessor.onRefresh()` 启动 `SmartLifecycle`；普通 `Lifecycle` Bean 不会仅因为声明接口就自动启动，需要外部或 `SmartLifecycle` 机制驱动。

下面是一个展示构造器注入、`@PostConstruct` 与 `InitializingBean` 顺序的示例，便于在实际日志中辨认：

```java
@Component
public class OrderService implements InitializingBean {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
        // 构造阶段：此时尚未进行 @Autowired 字段/属性填充与初始化回调
    }

    @PostConstruct
    void init() {
        // 由 CommonAnnotationBeanPostProcessor 在 postProcessBeforeInitialization 阶段调用
    }

    @Override
    public void afterPropertiesSet() {
        // 在 @PostConstruct 之后、自定义 initMethod 之前调用
    }
}
```

### Aware Callbacks

Aware 接口让 Bean 感知容器基础设施，但它们并不属于“业务生命周期接口”，而是一组依赖注入的补充通道。按回调顺序：

| 顺序 | 接口 | 回调方 | 使用注意 |
| :-- | :-- | :-- | :-- |
| 1 | `BeanNameAware` | `invokeAwareMethods` | 只关心 Bean 名称时使用；不要在多个上下文中依赖名称唯一性 |
| 2 | `BeanClassLoaderAware` | `invokeAwareMethods` | 获取加载该 Bean 的类加载器 |
| 3 | `BeanFactoryAware` | `invokeAwareMethods` | 直接持有 `BeanFactory` 并可能 `getBean`，容易触发提前初始化或循环依赖，需谨慎 |
| 4 | `EnvironmentAware` | `ApplicationContextAwareProcessor` | 获取 Profile 与属性源；更推荐 `@Value`、`@ConfigurationProperties` 注入所需属性 |
| 5 | `EmbeddedValueResolverAware` | `ApplicationContextAwareProcessor` | 获取 `${...}`/`#{...}` 解析器 |
| 6 | `ResourceLoaderAware` | `ApplicationContextAwareProcessor` | 获取资源加载器 |
| 7 | `ApplicationEventPublisherAware` | `ApplicationContextAwareProcessor` | 发布应用事件 |
| 8 | `MessageSourceAware` | `ApplicationContextAwareProcessor` | 获取国际化消息源；早期创建的后处理器若提前回调，此时消息源可能尚未初始化 |
| 9 | `ApplicationStartupAware` | `ApplicationContextAwareProcessor` | 获取 `ApplicationStartup` 记录启动指标 |
| 10 | `ApplicationContextAware` | `ApplicationContextAwareProcessor` | 获取完整上下文；会耦合到 Spring 容器，只在确实需要上下文能力时使用 |

`ApplicationContextAwareProcessor` 在 `prepareBeanFactory` 中被注册，它把上下文相关 Aware 接口作为 `postProcessBeforeInitialization` 的一部分回调；`BeanNameAware`、`BeanClassLoaderAware`、`BeanFactoryAware` 则由 `invokeAwareMethods` 更早调用。不要把 `ApplicationContextAware` 当成普通依赖注入的替代品：只需要某个 Bean 时直接注入，不要先拿到上下文再 `getBean`，那样会把依赖关系隐藏起来并增加启动顺序问题。

### Lifecycle and SmartLifecycle

`Lifecycle` 与 `SmartLifecycle` 管理的是 Bean 的“运行中启停”，区别于 Bean 的创建/销毁。核心方法如下：

| 接口 | 方法 | 7.1.1 默认行为 |
| :-- | :-- | :-- |
| `Lifecycle` | `start()`、`stop()`、`isRunning()` | 无默认实现，由 Bean 自行维护运行状态 |
| `SmartLifecycle` | `isAutoStartup()` | 默认 `true`，刷新完成时自动启动 |
| `SmartLifecycle` | `stop(Runnable callback)` | 默认调用无参 `stop()`，随后立即执行 `callback.run()` |
| `SmartLifecycle` | `getPhase()` | 默认返回 `DEFAULT_PHASE`，即 `Integer.MAX_VALUE` |

关键规则：

- `SmartLifecycle` 的 `getPhase()` 决定启动/停止顺序：启动按 phase 升序，停止按 phase 降序；普通 `Lifecycle` Bean 视为 phase 0。依赖关系（`depends-on`）优先于 phase：被依赖者先启动、后停止。
- `DEFAULT_PHASE` 为 `Integer.MAX_VALUE`，意味着默认的 `SmartLifecycle` 最后启动、最先停止；需要尽早启动的基础设施应返回更小的 phase，例如 `Integer.MIN_VALUE` 或明确的负数/小值。
- `finishRefresh()` 调用 `lifecycleProcessor.onRefresh()`，启动 `isAutoStartup()` 为 `true` 的 `SmartLifecycle`；`isAutoStartup()` 为 `false` 的需要应用代码通过 `context.getBean(Lifecycle.class)` 或注入 `LifecycleProcessor` 手动启动。
- `doClose()` 的 `lifecycleProcessor.onClose()` 会停止运行中的生命周期 Bean；`DefaultLifecycleProcessor` 的 `timeoutPerShutdownPhase` 默认 10000 毫秒，即每个 shutdown phase 最多等待 10 秒。异步 `stop(Runnable callback)` 实现需要在完成停止后调用 `callback.run()`，否则会等到超时。
- `SmartLifecycle` 适合消息监听容器、调度器、Web 服务器等需要“晚启动、早停止”的组件；简单的初始化逻辑用 `@PostConstruct`、`InitializingBean` 或 `SmartInitializingSingleton`，不要在 `SmartLifecycle.start()` 里重复做一次性构造工作。
- `SmartInitializingSingleton.afterSingletonsInstantiated()` 在所有普通单例创建完成后调用，早于 `finishRefresh` 中的 `Lifecycle` 启动；它不负责停止回调，停止请交给 `DisposableBean`/`@PreDestroy` 或 `Lifecycle`。

### Destruction

销毁顺序与启动相反：

1. 上下文关闭时发布 `ContextClosedEvent`；
2. `LifecycleProcessor.onClose()` 停止生命周期 Bean（`SmartLifecycle` 按 phase 降序）；
3. `destroySingletons()` 销毁单例：先销毁依赖方（`depends-on` 关系中的后置 Bean），同一批次按注册顺序逆序；
4. 每个单例依次执行：`DestructionAwareBeanPostProcessor.postProcessBeforeDestruction`（例如 `@PreDestroy`）→ `DisposableBean.destroy()` → 自定义销毁方法（显式指定或 `DisposableBeanAdapter` 推断）；
5. 清理 BeanFactory 与上下文状态。

原型 Bean 不会在容器关闭时销毁；即使实现了 `DisposableBean` 或带 `@PreDestroy`，容器也不会自动调用。自定义作用域若需要销毁回调，必须通过 `Scope.registerDestructionCallback` 注册并由作用域实现负责执行。`@Bean(destroyMethod = "")` 可以禁用推断销毁；对于 `ExecutorService`，7.1.1 默认推断 `shutdown()`，除非子类自己覆盖了 `close()`，因为 JDK 19+ 的 `ExecutorService.close()` 默认实现可能等待任务结束很久。

## Message Resolution

国际化消息解析是 `ApplicationContext` 相对普通 `BeanFactory` 增加的能力之一。`MessageSource` 负责把消息代码、参数和 `Locale` 解析为本地化文本；它既可以作为普通 Bean 使用，也通过 `ApplicationContext.getMessage(...)` 暴露给整个上下文。

### MessageSource Interface

`MessageSource` 的三个重载语义：

| 重载 | 找不到消息时的行为 |
| :-- | :-- |
| `getMessage(String code, Object[] args, String defaultMessage, Locale locale)` | 返回 `defaultMessage` |
| `getMessage(String code, Object[] args, Locale locale)` | 抛出 `NoSuchMessageException` |
| `getMessage(MessageSourceResolvable resolvable, Locale locale)` | 抛出 `NoSuchMessageException` |

- 带 `defaultMessage` 的重载找不到消息时返回默认值；不带默认值的重载找不到消息时抛 `NoSuchMessageException`。
- `args` 会作为 `MessageFormat` 参数传入消息模板，例如 `Item {0} not found`；参数本身也可以是 `MessageSourceResolvable`，会递归解析。
- `MessageSourceResolvable` 通常由校验错误、数据绑定错误实现；它携带 code、args 与 default message，交给 `MessageSource` 统一解析。
- `HierarchicalMessageSource` 增加 `setParentMessageSource`、`getParentMessageSource`，用于在父子上下文或多层资源之间回退。
- 核心实现包括：`ResourceBundleMessageSource`（基于 JDK `ResourceBundle` 的 classpath 资源）、`ReloadableResourceBundleMessageSource`（基于 `ResourceLoader` 路径，可配置缓存时间与重新加载）、`StaticMessageSource`（编程式注册消息）、`DelegatingMessageSource`（默认空实现，委托父消息源）。

### MessageSource Initialization

`AbstractApplicationContext.initMessageSource()` 在 `refresh()` 的刷新链路中执行，位于 `registerBeanPostProcessors` 之后、`finishBeanFactoryInitialization` 之前：

```java
protected void initMessageSource() {
    ConfigurableListableBeanFactory beanFactory = getBeanFactory();
    if (beanFactory.containsLocalBean(MESSAGE_SOURCE_BEAN_NAME)) {
        this.messageSource = beanFactory.getBean(MESSAGE_SOURCE_BEAN_NAME, MessageSource.class);
        // Make MessageSource aware of parent MessageSource.
        if (this.parent != null && this.messageSource instanceof HierarchicalMessageSource hms &&
                hms.getParentMessageSource() == null) {
            // Only set parent context as parent MessageSource if no parent MessageSource
            // registered already.
            hms.setParentMessageSource(getInternalParentMessageSource());
        }
        if (logger.isTraceEnabled()) {
            logger.trace("Using MessageSource [" + this.messageSource + "]");
        }
    }
    else {
        // Use empty MessageSource to be able to accept getMessage calls.
        DelegatingMessageSource dms = new DelegatingMessageSource();
        dms.setParentMessageSource(getInternalParentMessageSource());
        this.messageSource = dms;
        beanFactory.registerSingleton(MESSAGE_SOURCE_BEAN_NAME, this.messageSource);
        if (logger.isTraceEnabled()) {
            logger.trace("No '" + MESSAGE_SOURCE_BEAN_NAME + "' bean, using [" + this.messageSource + "]");
        }
    }
}
```

这段源码纠正了几个常见误解：

- 容器先在**当前上下文的本地 Bean** 中查找名为 `messageSource` 的 Bean（`containsLocalBean`，不查父容器）；只有本上下文需要注册 `MessageSource` 时才使用本地定义。若本上下文没有，则创建一个委托父消息源的 `DelegatingMessageSource` 并登记为单例。
- 并不是“先 `getBean` 从父容器拿 `messageSource` 再兜底”。父容器的消息源通过 `getInternalParentMessageSource()` 委托传递：子上下文的 `DelegatingMessageSource` 或未显式设置父消息源的 `HierarchicalMessageSource` 把请求转给父上下文。
- 如果本地 `MessageSource` 实现了 `HierarchicalMessageSource` 且尚未设置父消息源，容器会把父上下文消息源设为它的 parent；如果本地实现已显式设置 parent，则保留原设置，不会被覆盖。
- `initMessageSource()` 发生在普通单例预实例化之前、事件多播器初始化之前；普通的 `MessageSourceAware` 单例在后续创建时会拿到已装配的消息源。但若某个 `BeanPostProcessor`/`BeanFactoryPostProcessor` 在更早阶段被创建并实现了 `MessageSourceAware`，此时消息源可能还没准备好，因此基础设施 Bean 不应依赖国际化消息。

`AbstractApplicationContext.getMessage(...)` 的实现只是委托给 `getMessageSource().getMessage(...)`，并在没有消息源 Bean 时也保证有一个 `DelegatingMessageSource` 可调用，避免上下文初始化阶段因消息源缺失而抛空指针。

### Locale and Resource Bundles

`MessageSource` 的 `Locale` 选择取决于调用方：

- Web 应用通常由 `LocaleResolver` 从请求解析 Locale，并绑定到 `LocaleContextHolder`；`DispatchServlet` 与 `RequestContext` 会在请求处理期间提供当前 Locale。较新的 `LocaleResolver` 实现和配置方式与具体 Web 技术栈有关，详见 Web 层与 `Environment.md` 中的国际化配置；
- 非 Web 应用必须显式传入 `Locale`，或通过 `LocaleContextHolder` 在调用线程设置；否则 `MessageSource` 无法猜测业务期望的语言；
- `ResourceBundleMessageSource` 的资源名是 `basename` + 语言/国家变体，例如 `messages.properties`、`messages_zh_CN.properties`；默认找不到具体语言时会回退到基础文件，仍找不到则遵循 `ResourceBundle` 的 locale 回退规则；
- `ReloadableResourceBundleMessageSource` 支持 `cacheSeconds`，开发期可设较短缓存时间，生产期应评估文件 I/O 与缓存一致性成本；两种实现都建议显式确认文件编码，避免跨平台乱码。

Spring Boot 的 `MessageSourceAutoConfiguration` 有一项容易踩坑的前置条件：**只有配置的 basename 对应的默认 properties 文件存在时才会自动配置 `MessageSource`**，默认文件是 `messages.properties`。如果项目只有 `messages_zh_CN.properties` 而没有默认的 `messages.properties`，自动配置不会生效，容器不会提供预期消息源。这个问题在 Spring Boot 官方国际化文档中有明确说明。常用属性包括 `spring.messages.basename`、`spring.messages.encoding`、`spring.messages.cache-duration` 与 `spring.messages.fallback-to-system-locale`；修改后应验证默认文件与目标语言文件同时存在。

一个最小使用示例：

```java
@Service
public class UserService {

    private final MessageSource messageSource;

    public UserService(MessageSource messageSource) {
        this.messageSource = messageSource;
    }

    public String welcome(String username, Locale locale) {
        return messageSource.getMessage("user.welcome", new Object[] {username}, locale);
    }
}
```

对应 `src/main/resources/messages.properties`：

```properties
user.welcome=Welcome, {0}
```

`messages_zh_CN.properties`：

```properties
user.welcome=\u6b22\u8fce\uff0c{0}
```

如果 `MessageSource` 注入失败，先检查是否缺少默认 `messages.properties`（Boot 场景），再检查是否在非 Web 环境里误用依赖请求 Locale 的重载。国际化消息的占位符参数与 `Environment` 的属性占位符是两套机制：前者是 `MessageFormat` 的 `{0}`，后者是 `${...}`，不要混用。

## BeanFactory vs ApplicationContext

| 维度 | `BeanFactory`（典型为 `DefaultListableBeanFactory`） | `ApplicationContext` |
| :-- | :-- | :-- |
| 定位 | 基础 Bean 容器，负责定义、创建、注入 | 面向应用的企业级容器，组合 Bean 容器与上下文基础设施 |
| 配置加载 | 需手动注册 BeanDefinition 或使用 Reader | 注解、扫描、XML、配置类自动加载 |
| 后处理器 | 需手动添加 BPP/BFPP 并调用 | 刷新时自动发现并注册 |
| 单例初始化 | 只在 `getBean` 或显式 `preInstantiateSingletons` 时创建 | 刷新默认预实例化所有非懒加载单例 |
| 国际化 | 不直接提供 | 实现 `MessageSource` |
| 事件 | 不直接提供 | 实现 `ApplicationEventPublisher`，支持父子传播 |
| 资源加载 | 不直接提供 | 实现 `ResourcePatternResolver`，支持 Ant 风格路径与 `classpath*:` |
| 环境与 Profile | 无内置抽象 | 实现 `EnvironmentCapable`，提供 `Environment`、Profile、属性源 |
| 生命周期处理器 | 需手工管理 | `LifecycleProcessor` 管理 `SmartLifecycle` 启停 |
| 父子层级 | 可设置 `parentBeanFactory` | 支持父子 `ApplicationContext`，子上下文可访问父上下文 Bean，但父不能反向访问子 |
| 启动/关闭 | 手动管理 | `refresh()` / `close()` 统一编排，支持 JVM 关闭钩子 |

补充几个易混点：

- `ApplicationContext` 接口并没有直接继承 `AutowireCapableBeanFactory`；需要“创建不受容器管理的 Bean 并注入依赖”时，通过 `ConfigurableApplicationContext.getAutowireCapableBeanFactory()` 或注入 `AutowireCapableBeanFactory` 获取能力。
- `BeanFactory` 的“延迟加载”说法只适用于默认的按需 `getBean`；在 `ApplicationContext` 中，默认的 `finishBeanFactoryInitialization` 会预实例化所有非 `lazyInit` 单例。两者都能通过 `setLazyInit(true)` 或 `@Lazy` 延迟单例。
- `ApplicationContext` 会通过 `ApplicationContextAwareProcessor` 为 Bean 注入环境、资源加载器、消息源、事件发布者等；直接使用 `DefaultListableBeanFactory` 时，这些能力不存在，Bean 也不会自动得到 `EnvironmentAware` 等回调。
- 子上下文可以访问父上下文的 Bean，但父上下文看不到子上下文；`getBean` 在本地没有定义时才会委派给父容器，父子容器中的同名 Bean 不会自动合并为一个单例。
- `ApplicationContext` 的事件发布、消息源和资源解析都围绕其 `BeanFactory` 构建，但它们是上下文层能力，不是 `BeanFactory` 接口的一部分。

## Usage Example

下面的例子用于把 IoC 的常见用法放在同一个工程语境内理解；示例使用 `jakarta.annotation` 包名，适用于 Spring Framework 7.x 的 Jakarta EE 基线。

### Constructor Injection

```java
@Configuration(proxyBeanMethods = false)
public class OrderConfig {

    @Bean
    OrderService orderService(OrderRepository repository, ObjectProvider<MetricsPublisher> publisher) {
        // 必需依赖用构造器/参数注入；可选依赖用 ObjectProvider，避免发现失败
        return new OrderService(repository, publisher);
    }
}
```

构造器注入适合必需依赖。如果存在多个同类型 Bean，优先用 `@Qualifier` 指定限定符；确实只有一个默认实现时再用 `@Primary`。不要依赖字段名或 beanName 来“碰巧匹配”，因为重构改名会让注入悄悄失效。

### Prototype Injection

```java
@Service
public class ReportJob {

    private final ObjectProvider<ReportBuffer> buffers;

    public ReportJob(ObjectProvider<ReportBuffer> buffers) {
        this.buffers = buffers;
    }

    public ReportBuffer newBuffer() {
        return buffers.getObject();
    }
}
```

`ReportBuffer` 声明为 `@Scope("prototype")` 时，每次 `getObject()` 都会创建一个新实例。若希望直接注入就能每次获取新对象，可使用 `@Lookup`：

```java
@Service
public abstract class ReportJobWithLookup {

    @Lookup
    protected abstract ReportBuffer createBuffer();

    public void execute() {
        ReportBuffer buffer = createBuffer();
        // 每次调用都会从容器解析新的 prototype 实例
    }
}
```

### Lifecycle

```java
@Component
public class CacheWarmer implements SmartInitializingSingleton {

    private final ProductRepository repository;

    public CacheWarmer(ProductRepository repository) {
        this.repository = repository;
    }

    @Override
    public void afterSingletonsInstantiated() {
        // 所有非懒加载单例创建完成后调用，适合缓存预热
    }
}
```

若组件需要“容器启动后开始消费、关闭前停止消费”，优先实现 `SmartLifecycle` 并在 `stop()` 中释放线程/连接；如果只是普通单例构造完成后的准备，使用 `@PostConstruct` 或 `InitializingBean`；如果依赖其他所有单例，使用 `SmartInitializingSingleton`。

### PropertySource

```java
@Configuration(proxyBeanMethods = false)
@PropertySource("classpath:app.properties")
public class AppConfig {

    @Bean
    static PropertySourcesPlaceholderConfigurer propertyPlaceholderConfigurer() {
        return new PropertySourcesPlaceholderConfigurer();
    }
}
```

`@PropertySource` 把属性文件加入 `Environment`；`PropertySourcesPlaceholderConfigurer` 负责解析 `${...}` 占位符并应用到 `@Value`/XML 属性。注意它声明为 `static @Bean`：`PropertySourcesPlaceholderConfigurer` 是 `BeanFactoryPostProcessor`，非静态声明会导致配置类过早实例化。属性源顺序、Profile、配置绑定以及优先级细节，见同层 `Environment.md`。

### FactoryBean

```java
public class ConnectionFactoryBean implements FactoryBean<Connection> {

    private final String url;

    public ConnectionFactoryBean(String url) {
        this.url = url;
    }

    @Override
    public Connection getObject() throws Exception {
        return openConnection(url);
    }

    @Override
    public Class<?> getObjectType() {
        return Connection.class;
    }

    @Override
    public boolean isSingleton() {
        return true;
    }
}
```

注册后：

```java
Connection connection = context.getBean(Connection.class);          // 产品
ConnectionFactoryBean factory = context.getBean("&connectionFactory", ConnectionFactoryBean.class); // 工厂本身
```

按类型注入 `Connection` 时，容器需要根据 `getObjectType()` 判断匹配；如果 `getObjectType()` 返回 `null`，按类型自动装配可能无法发现该产品。生产代码中如果需要按调用方类型返回不同产品，可实现 `SmartFactoryBean` 的 `supportsType`/`getObject(Class)`，并自行保证线程安全。

## Common Pitfalls

| 现象 | 根因 | 处理方式 |
| :-- | :-- | :-- |
| `@Autowired` 字段为 `null` | Bean 由 `new` 创建而非容器管理；或依赖被覆盖、字段在容器外被反射重置 | 交给容器管理；优先构造器注入；在容器内注入后再暴露给外部 |
| `NoUniqueBeanDefinitionException` | 同类型候选多于一个且没有明确优先级 | 使用 `@Qualifier` 限定符，或 `@Primary` 指定默认；检查 `@Priority` 冲突 |
| `NoSuchBeanDefinitionException` | 候选 Bean 未注册、条件不满足、被排除在扫描外，或需要的是 `FactoryBean` 产品却按工厂类型查找 | 检查组件扫描与 `@Conditional`；确认 `getBean("&name")` 与普通名称的差异；检查类型是否包括父容器 |
| `BeanCurrentlyInCreationException` | 构造器循环依赖、prototype 循环依赖、循环 `depends-on`，或 AOP 包装导致原始对象注入校验失败 | 重构依赖；使用 `@Lazy`/`ObjectProvider`；Boot 默认禁止循环引用，确认是否显式开启并评估风险 |
| 配置类里调用另一个 `@Bean` 方法返回了新对象 | 配置类是 LITE 模式（`proxyBeanMethods = false` 或不是 `@Configuration`） | 改为 FULL 模式 `@Configuration`，或改为注入 Bean 而不是直接调用方法 |
| `@Bean` 声明的后处理器导致配置类提前创建或代理失效 | 返回 `BeanFactoryPostProcessor`/`BeanPostProcessor` 的 `@Bean` 方法不是 `static` | 将后处理器方法声明为 `static`，或把后处理器放到独立配置类 |
| `@Transactional`/`@Async` 同类内部方法调用不生效 | 代理只拦截外部调用，内部自调用绕过代理 | 把被调用方法移到另一个 Bean，或通过注入代理/`AopContext.currentProxy()`（需谨慎使用） |
| `@PostConstruct` 中依赖为 `null` | 构造器刚完成，属性填充/字段注入尚未发生 | 必需依赖用构造器注入；`@PostConstruct` 只用于依赖已注入后的收尾 |
| prototype 的销毁方法不执行 | 容器只管理单例销毁；prototype 不登记 `DisposableBean` | 由使用方负责释放，或改为 `AutoCloseable`/自定义作用域并注册销毁回调 |
| `Netty`/线程池/`ExecutorService` 未优雅关闭 | 销毁方法被 `destroyMethod = ""` 关闭，或未实现推断规则；JDK 19+ `close()` 等待过久 | 明确指定 `shutdown`/`close` 或实现 `DisposableBean`；理解 7.1.1 对 `ExecutorService` 的推断优先级 |
| `@Value("${...}")` 占位符原样保留 | 没有 `PropertySourcesPlaceholderConfigurer`，或属性源中没有该键且没有默认值 | 注册占位符配置器；使用 `${key:default}`；检查 Profile 与属性源顺序 |
| 覆盖 Bean 时抛 `BeanDefinitionOverrideException` | Spring Boot 默认关闭 Bean 定义覆盖 | 删除重复定义或使用 `@Primary`；确需覆盖时显式开启 `allow-bean-definition-overriding` 并限制范围 |
| 关闭时 `DisposableBean.destroy()` 里调用 `getBean` 失败 | 销毁期间 `singletonsCurrentlyInDestruction` 为 `true`，容器禁止创建新单例 | 提前注入所需依赖，不要在销毁回调中从容器查找新 Bean |
| Boot 国际化不生效 | 只有 `messages_zh_CN.properties`，缺少默认 `messages.properties`，自动配置未触发 | 增加默认 `messages.properties`；核对 `spring.messages.basename` |

## Version Changes

下表只列出本篇源码核对时确认、且容易影响阅读或升级判断的变化点；更完整的迁移清单见同层的 `Migration.md`。

| 变化点 | 7.1.1 行为 | 读源码时的注意点 |
| :-- | :-- | :-- |
| 上下文启动/关闭同步 | `AbstractApplicationContext` 使用 `ReentrantLock startupShutdownLock` 与 `startupShutdownThread`，替换旧式监视器同步；刷新失败失败路径会先停止已运行的生命周期处理器，再销毁单例、取消刷新 | 不要按旧版 `synchronized (startupShutdownMonitor)` 记忆锁结构；`close()` 与 `refresh()` 串行执行 |
| `BeanFactory` 新增类型引用重载 | `getBean(String, ParameterizedTypeReference<T>)` 标注 `@since 7.1`；`FACTORY_BEAN_PREFIX_CHAR` 自 6.2.6 提供 | 泛型解析优先使用新重载，但注意它仍是按名称查找 |
| `InstantiationAwareBeanPostProcessor` | `postProcessProperties` 默认实现原样返回传入的 `PropertyValues`；返回 `null` 才中止属性填充；旧 `postProcessPropertyValues` 在 7.x 源码中已不存在 | 自定义 BPP 覆盖该方法时，不要无条件返回 `null` |
| `FactoryBean` 取用与类型支持 | `getObjectForBeanInstance` 带 `requiredType` 参数；`SmartFactoryBean` 自 7.0 起提供 `getObject(Class<S>)` 与 `supportsType(Class<?>)` | 按类型取 `FactoryBean` 产品时，容器可能调用 `supportsType` 或带类型参数的 `getObject` |
| `BeanRegistrar` | 自 7.0 起提供编程式注册接口 `BeanRegistrar` / `BeanRegistry`，可通过 `@Import(BeanRegistrar.class)` 或 `GenericApplicationContext.register(BeanRegistrar...)` 使用 | 它替代不了所有 BDRPP 场景，但适合类型安全的条件注册逻辑；`@Import` 的 registrar 由 `ConfigurationClassBeanDefinitionReader` 调用 |
| 后台初始化与初始化器 | `BeanFactoryInitializer<F>` 自 6.2 起在单例预实例化前回调；`AbstractBeanDefinition.setBackgroundInit(true)` 配合名为 `bootstrapExecutor` 的 `Executor` Bean 支持后台初始化 | 如果背景初始化 Bean 尚未完成就被主线程直接依赖，会触发启动顺序检查；使用 `ObjectProvider`/`@Lazy` 或 `depends-on` 明确关系 |
| 多初始化/销毁方法 | 7.1.1 的 `RootBeanDefinition` 使用 `getInitMethodNames()` / `getDestroyMethodNames()` 数组；`invokeInitMethods` 遍历多个初始化方法并避免与 `afterPropertiesSet` 重复调用 | `@Bean` 注解的 `initMethod`/`destroyMethod` 属性仍是单个字符串；多个方法主要来自编程式定义 |
| `@Configuration` 增强与 BeanRegistrar 导入 | `ConfigurationClassPostProcessor` 只增强 FULL 模式 `@Configuration`（CGLIB 子类）；LITE 模式不生成代理；`BeanRegistrar` 的处理集成在配置类解析与 `ConfigurationClassBeanDefinitionReader` 中 | 不要假设 `@Configuration(proxyBeanMethods=false)` 内部方法调用仍走容器单例 |
| Boot 循环引用默认值 | Spring Boot 2.6 起默认 `spring.main.allow-circular-references=false`；Framework 的 `DefaultListableBeanFactory.allowCircularReferences` 默认 `true` | 阅读 Core 源码与 Boot 行为时必须区分默认值；Boot 项目中的循环依赖报错不是 Framework 容器本身禁止 |
| `ExecutorService` 销毁推断 | `DisposableBeanAdapter` 在 `destroyMethod` 为推断模式时，优先 `shutdown()`；若子类自定义覆盖了 `close()` 则用 `close()`；实现了 `DisposableBean` 时跳过推断 | 不要统一按 `AutoCloseable.close()` 推断所有线程池的销毁方法 |

## Links

- [Spring 枢纽页](/docs/CS/Framework/Spring/Spring.md)：Spring 家族文档入口与各子册导航。
- [AOP.md](/docs/CS/Framework/Spring/AOP.md)：AOP 代理、通知类型以及 `BeanPostProcessor` 在代理创建中的角色。
- [Environment.md](/docs/CS/Framework/Spring/Environment.md)：属性源、Profile、配置绑定与国际化配置的完整说明。
- [Event.md](/docs/CS/Framework/Spring/Event.md)：应用事件、监听器注册与异步事件处理。
- [SpEL.md](/docs/CS/Framework/Spring/SpEL.md)：`@Value` 中 `#{...}` 表达式的语法与求值上下文。
- [Test.md](/docs/CS/Framework/Spring/Test.md)：测试上下文的刷新、Mock Bean 注册与容器隔离。

## References

- [Spring Framework Reference — Core IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Framework Reference — Autowired Dependencies](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html)
- [Spring Framework Reference — Dependencies and Factory Collaborators](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html)
- [Spring Framework Javadoc — BeanFactory](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/beans/factory/BeanFactory.html)
- [Spring Framework Javadoc — AbstractApplicationContext](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/support/AbstractApplicationContext.html)
- [Spring Boot Reference — Internationalization](https://docs.spring.io/spring-boot/reference/features/internationalization.html)

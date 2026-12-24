# Dubbo SpringBoot: Annotations, Properties and Container Lifecycle

## Introduction

这份笔记回答一个很具体的问题：在 Spring 应用里写下 `@DubboService` 和 `@DubboReference` 之后，从类变成可调用的代理，中间到底发生了什么。

结论一句话：**Spring 只做三件事——把配置对象建出来、把注解翻译成 `ServiceBean` / `ReferenceBean` 的 Bean 定义、在容器刷新后调一次 `deployer` 的方法；真正的暴露与引用，发生在 Dubbo 自己的 deployer 里。**

围绕这一句话，本文纠正四个流传很广的说法，它们都能在 3.3.6 的源码里被直接推翻：

| 流行说法 | 源码事实 | 依据 |
|---|---|---|
| `ServiceBean` 在容器刷新时调 `export()` | `ServiceBean.afterPropertiesSet()` 只做 `configManager.addService(this)` + `deployer.setPending()`；`destroy()` 是空方法 | `ServiceBean` |
| `ReferenceBean.getObject()` 返回真实代理 | 返回的是懒代理，首次调用才 `getCallProxy()` 触发 `ReferenceConfig.init` | `ReferenceBean` |
| `dubbo.*` 由 `DubboConfigApplicationListener` 在 `ApplicationEnvironmentPreparedEvent` 时绑定 | 该监听器只处理 `DubboConfigInitEvent`；属性在 `DubboContextPostProcessor` 里被抽进 `ModelEnvironment`，随后由 `ConfigManager.loadConfigs*` 转成配置对象 | `DubboConfigApplicationListener`、`DubboContextPostProcessor` |
| `dubbo.*` 靠 `@EnableConfigurationBeanBinding` 那套 Bean 定义绑定 | 那套 `ConfigurationBeanBindingRegistrar` / `DubboConfigConfiguration.Single` / `Multiple` 在 3.3.6 生产路径上**只剩测试引用**，属性绑定走 `ConfigManager` | `DubboConfigConfiguration`（仅在测试中被 register） |

本文与 [Start.md](/docs/CS/Framework/Dubbo/Start.md) 的分工：`DubboBootstrap` / `ApplicationDeployer` / `ModuleDeployer` 的状态机归属启动页，这里只写 **Spring 侧怎么把请求送到那个状态机上**。容器销毁链的等待逻辑同理，见启动页的 Shutdown 一节。

## Source Baseline

| 模块 | 角色 | 关键类 |
|---|---|---|
| `dubbo-config-spring` | 容器适配核心，兼容 Spring 3.x–6.x | `DubboSpringInitializer`、`ServiceAnnotationPostProcessor`、`ReferenceAnnotationBeanPostProcessor`、`ServiceBean`、`ReferenceBean` |
| `dubbo-config-spring6` | Spring 6 / AOT 增强 | `ServiceAnnotationWithAotPostProcessor`、`ReferenceAnnotationWithAotBeanPostProcessor`、`AotUtils` |
| `dubbo-spring-boot` | Boot 环境钩子，**不含自动装配** | `DubboDefaultPropertiesEnvironmentPostProcessor`、`AwaitingNonWebApplicationListener`、`WelcomeLogoApplicationListener` |
| `dubbo-spring-boot-autoconfigure` | Boot 2.x 自动装配（javax） | `DubboAutoConfiguration`、`DubboRelaxedBinding2AutoConfiguration`、`DubboTripleAutoConfiguration` |
| `dubbo-spring-boot-compatible` | Boot 1.5 relaxed binding 兼容层 | `DubboRelaxedBindingAutoConfiguration` |
| `dubbo-spring-boot-3-autoconfigure` | Boot 3 自动装配（jakarta） | `DubboTriple3AutoConfiguration`、`SpringBoot3Condition` |
| `dubbo-spring-boot-actuator` / `-actuator-autoconfigure` | 健康检查与端点 | `DubboHealthIndicator`、`DubboQosEndpoints`、`DubboShutdownEndpoint` |
| `dubbo-spring-boot-starters` | starter 聚合 | `dubbo-spring-boot-starter`、`dubbo-nacos-spring-boot-starter`、`dubbo-zookeeper-curator5-spring-boot-starter` |

> [!WARNING]
> `dubbo-spring-boot-starter` 只依赖 `spring-boot-starter`（optional）与 `dubbo-spring-boot-autoconfigure`，**不含 `dubbo-spring-boot-3-autoconfigure`**。Boot 3 + Servlet 共用端口这项能力要自己加依赖，仓库里的 `dubbo-demo-spring-boot-servlet` 就是显式引入它的。

## Four Entry Points

Spring 侧的入口只有四条，它们最终都收敛到同一组对象上：

1. **注解**：`@EnableDubbo`（= `@EnableDubboConfig` + `@DubboComponentScan`）或 Boot 的 `dubbo.scan.base-packages`。
2. **XML**：`<dubbo:application>` / `<dubbo:service>` / `<dubbo:reference>`，由 `DubboBeanDefinitionParser` 解析成同样的 `ServiceBean` / `ReferenceBean`。
3. **属性**：`dubbo.application.name`、`dubbo.registry.address` 这类前缀属性，进入 `ModelEnvironment` 后被 `ConfigManager` 消费。
4. **纯 API**：直接 `new ServiceConfig<>()` 加 `DubboBootstrap`，完全绕开 Spring；这条路径见启动页。

前三条的共同终点是 `ModuleModel` 上的 `ConfigManager`：谁把配置对象塞进去，谁就能被 deployer 导出或引用。

<div style="text-align: center;">

![Spring 装配面：四条入口汇到一个 ModuleModel](./img/dubbo-spring-assembly.svg)

</div>

<p style="text-align: center;">图 1. Spring 装配面：注解、XML、属性、纯 API 四条入口最终都落到同一个 ModuleModel 的 ConfigManager 上；Spring 只在最左侧负责“翻译”，不负责“导出”。</p>

## Container Binding

### 一个 Registry 对应一个 ModuleModel

`DubboSpringInitializer` 是 Spring 与 Dubbo 模型之间的绑定点。它用一张 `ConcurrentMap<BeanDefinitionRegistry, DubboSpringInitContext>` 记住“哪个容器绑了哪个模块”，并在首次绑定时挑模型：

```java
if (moduleModel == null) {
    ApplicationModel applicationModel;
    if (findContextForApplication(ApplicationModel.defaultModel()) == null) {
        // first spring context use default application instance
        applicationModel = ApplicationModel.defaultModel();
        logger.info("Use default application: " + applicationModel.getDesc());
    } else {
        // create a new application instance for later spring context
        applicationModel = FrameworkModel.defaultModel().newApplication();
        logger.info("Create new application: " + applicationModel.getDesc());
    }

    // init ModuleModel
    moduleModel = applicationModel.getDefaultModule();
    context.setModuleModel(moduleModel);
    logger.info("Use default module model of target application: " + moduleModel.getDesc());
} else {
    logger.info("Use module model from customizer: " + moduleModel.getDesc());
}
```

两个分支的差别不是性能，而是**隔离级别**。第一个容器复用 `ApplicationModel.defaultModel()`，所以它能和其他没走 Spring 的代码（比如同进程内的 API 调用）共享注册中心连接、共享 `ConfigManager`；第二个及以后的容器会 `newApplication()`，得到一个独立的 `ApplicationModel`，注册中心、元数据中心、指标都是另一套。父子容器（比如 Spring MVC 的 root context 与 DispatcherServlet 子上下文）因此不会互相污染配置。

绑定完成后有两行关键代码：

```java
    context.markAsBound();
    moduleModel.setLifeCycleManagedExternally(true);

    if (!AotWithSpringDetector.useGeneratedArtifacts()) {
        // register common beans
        DubboBeanUtils.registerCommonBeans(registry);
    }
}
```

`setLifeCycleManagedExternally(true)` 是后面所有行为的开关，它改的不是“谁来 start”，而是两处判断：

- `ServiceConfig.export()` / `ReferenceConfig` 初始化时，不再自己调 `deployer.start()`，只调 `deployer.prepare()`——服务能不能真的导出，等 Spring 的 `ContextRefreshedEvent` 发号。
- `DubboShutdownHook` 发现应用下有外部托管的模块，会先等 Spring 把它销毁（每 10ms 轮询一次），上限是 `ConfigurationUtils.getServerShutdownTimeout()`：默认 `10000` 毫秒，可用 `dubbo.service.shutdown.wait`（毫秒）或 `dubbo.service.shutdown.wait.seconds` 改，避免 Dubbo 与 Spring 抢同一批资源。

这两处的源码前后关系见启动页对 deployer 状态机的拆解。AOT 模式下跳过 `registerCommonBeans`，因为那些基础设施 Bean 已经在构建期被写进生成代码。

### 上下文后处理器：四件一次性的事

`DubboContextPostProcessor` 是一个 `BeanDefinitionRegistryPostProcessor`，它在 Bean 定义阶段结束、单例创建之前执行：

```java
ApplicationModel applicationModel = DubboBeanUtils.getApplicationModel(beanFactory);
ModuleModel moduleModel = DubboBeanUtils.getModuleModel(beanFactory);

// Initialize SpringExtensionInjector
SpringExtensionInjector.get(applicationModel).init(applicationContext);
SpringExtensionInjector.get(moduleModel).init(applicationContext);
DubboBeanUtils.getInitializationContext(beanFactory).setApplicationContext(applicationContext);

// Initialize dubbo Environment before ConfigManager
// Extract dubbo props from Spring env and put them to app config
SortedMap<String, String> dubboProperties = EnvironmentUtils.filterDubboProperties(environment);
applicationModel.getModelEnvironment().getAppConfigMap().putAll(dubboProperties);

// register ConfigManager singleton
beanFactory.registerSingleton(ConfigManager.BEAN_NAME, applicationModel.getApplicationConfigManager());
```

四件事各自解决一个具体问题：

- `SpringExtensionInjector.get(applicationModel/moduleModel).init(...)`：让 Dubbo 的 SPI 扩展在实例化时能拿到 Spring Bean（注意它只注入**非 `@SPI` 接口**的 Bean，同名多实例会直接抛歧义异常）。
- `initializationContext.setApplicationContext(...)`：把容器挂到 `DubboSpringInitContext` 上，后续 `SpringExtensionInjector` 与监听器都从这里取。
- `EnvironmentUtils.filterDubboProperties(environment)`：把 Spring Environment 里 `dubbo.` 开头的属性整包抽出来，放进 `ModelEnvironment.getAppConfigMap()`。**这就是“属性入口”的落点**，和 `ConfigManager` 的优先级合并是两件事，前者只是把值搬进 Dubbo 的 env。
- `beanFactory.registerSingleton(ConfigManager.BEAN_NAME, applicationModel.getApplicationConfigManager())`：把 application 级的 `ConfigManager` 注册成单例，方便按名字取；模块级还有一个 `moduleModel.getConfigManager()`，两者不是同一个对象。

## Configuration Binding

### 前缀即坐标，复数前缀是推导出来的

配置对象的坐标由“单数前缀 + 可选 id”组成。单数前缀在注解里有一份手写清单（`dubbo.application`、`dubbo.module`、`dubbo.registry`、`dubbo.protocol`、`dubbo.monitor`、`dubbo.provider`、`dubbo.consumer`、`dubbo.config-center`、`dubbo.metadata-report`、`dubbo.metrics`、`dubbo.tracing`、`dubbo.ssl`），复数前缀则**不是**手写的，而是由 `AbstractConfig.getPluralTagName()` 现场推导：`registry` → `registries`，`metrics` → `metricses`。

这条推导规则解释了一个常年被当成笔误的现象：`dubbo.metricses` 是合法前缀，因为它按“以 s 结尾就加 es”生成。

> [!NOTE]
> `DubboConfigConfiguration.Single` / `Multiple` 这两份前缀清单在 3.3.6 只被测试类 `register(...)` 引用，生产路径不加载它们。真正决定“读哪些前缀”的是 `ConfigManager` 的加载逻辑，所以不要拿注解清单当契约：`Multiple` 清单里没有 `dubbo.ssls`，但复数前缀在运行时照样能推导出来。

### 属性怎么变成配置对象

加载在 `AbstractConfigManager.loadConfigsOfTypeFromProps` 里，顺序是“先按 id 建多个，再回落单例”：

```java
configIds.forEach(id -> {
    if (!this.getConfig(cls, id).isPresent()) {
        T config;
        try {
            config = createConfig(cls, scopeModel);
            config.setId(id);
        } catch (Exception e) {
            throw new IllegalStateException(
                    "create config instance failed, id: " + id + ", type:" + cls.getSimpleName());
        }

        String key = null;
        boolean addDefaultNameConfig = false;
        try {
            // add default name config (same as id), e.g. dubbo.protocols.rest.port=1234
            key = DUBBO + "." + AbstractConfig.getPluralTagName(cls) + "." + id + ".name";
            if (properties.getProperty(key) == null) {
                properties.setProperty(key, id);
                addDefaultNameConfig = true;
            }

            config.refresh();
            this.addConfig(config);
            tmpConfigs.add(config);
        } catch (Exception e) {
            logger.error(
                    COMMON_PROPERTY_TYPE_MISMATCH,
                    "",
                    "",
                    "load config failed, id: " + id + ", type:" + cls.getSimpleName(),
                    e);
            throw new IllegalStateException("load config failed, id: " + id + ", type:" + cls.getSimpleName());
        } finally {
            if (addDefaultNameConfig && key != null) {
                properties.remove(key);
            }
        }
    }
});
```

三个细节值得记住：

1. **id 来自属性名的第一段**，所以 `dubbo.protocols.rest.port=50051` 会造出一个 `id=rest` 的 `ProtocolConfig`；`getConfigIdsFromProps` 只扫前缀下的第一层。
2. **缺 `name` 就补 `id`**：`dubbo.protocols.rest.name` 不存在时临时写入 `rest`，`refresh()` 之后立刻删掉，避免污染环境。
3. **没有“单实例 / 多实例”的总开关**。复数前缀的加载不看任何开关：`getConfigIdsFromProps` 直接按 `dubbo.<复数前缀>.` 扫第一层 id，扫到几个就建几个。`dubbo.config.multiple`（即 `@EnableDubboConfig#multiple()`，默认 `true`）在 3.3.6 里只被 `DubboDefaultPropertiesEnvironmentPostProcessor` 写进默认属性，全仓没有任何读取点；`DubboConfigConfiguration.Single` / `Multiple` 也只在测试里被引用。想“回到单实例”只能自己别写复数前缀。

`dubbo.config.override` 同理：它只出现在 `additional-spring-configuration-metadata.json` 里，3.3.6 没有代码读取，容器里已有同名 Config 时属性能否覆盖由后处理器的执行顺序决定，不是这个键决定的。

### 默认值补全与别名

配置 Bean 初始化前后有两个后处理器在补默认值：

- `DubboConfigDefaultPropertyValueBeanPostProcessor`：Bean 名不含 `#`（即不是自动生成的匿名名）且 `id` 为空时，把 Bean 名写进 `id`。这样 `@Bean public ApplicationConfig appConfig()` 会自动得到 `id=appConfig`。
- `DubboConfigAliasPostProcessor`：`id` 与 Bean 名不同时注册别名，于是 `@Autowired ApplicationConfig appConfig` 与按 `id` 查找都能命中同一个对象。

这两个后处理器解释了为什么“`id` 明明没写，日志里却有 id”，也解释了为什么改 Bean 方法名会悄悄改变配置对象的名字。

### Spring 侧的默认属性注入

Boot 模块的 `DubboDefaultPropertiesEnvironmentPostProcessor` 以最低优先级往 `defaultProperties` 里塞三条默认值：

```java
private void setDubboVirtualThreadsProperty(Environment environment, Map<String, Object> defaultProperties) {
    String virtualEnabled = environment.getProperty(SPRING_THREAD_POOL_PROPERTY);
    if (ENABLED_VALUE.equals(virtualEnabled)) {
        defaultProperties.put(DUBBO_THREAD_POOL_PROPERTY, VIRTUAL_THREAD);
    }
}
```

三条默认值合起来是一张“Spring 优先”的映射表：

| 默认属性 | 来源 | 含义 |
|---|---|---|
| `dubbo.application.name` | `spring.application.name` | 只在 `dubbo.application.name` 未显式配置时补，避免两套名字不一致 |
| `dubbo.config.multiple` | 固定 `true` | 写进默认属性但无人读取（见上文“没有单实例/多实例总开关”），保留只为兼容旧配置 |
| `dubbo.protocol.threadpool=virtual` | `spring.threads.virtual.enabled=true` | 开了 Spring 虚拟线程就顺手把 Dubbo 协议线程池切到 `virtual`，细节见 [ThreadPool.md](/docs/CS/Framework/Dubbo/ThreadPool.md) |

因为放在 `defaultProperties`（优先级最低）里，任何显式配置都能覆盖它；同一份映射在纯 XML 应用里不会生效，那里没有 Boot 的 `EnvironmentPostProcessor`。

## Annotation Scanning

### `@DubboService` 变成一个 Bean 定义

扫描由 `ServiceAnnotationPostProcessor` 完成，它同时是 `BeanDefinitionRegistryPostProcessor`，Bean 名固定为 `dubboServiceAnnotationPostProcessor`。对每个被注解的类，它构造一个 `ServiceBean` 定义：

```java
BeanDefinitionBuilder builder = rootBeanDefinition(ServiceBean.class);

AbstractBeanDefinition beanDefinition = builder.getBeanDefinition();
beanDefinition.setAutowireMode(AbstractBeanDefinition.AUTOWIRE_CONSTRUCTOR);

MutablePropertyValues propertyValues = beanDefinition.getPropertyValues();

String[] ignoreAttributeNames = ObjectUtils.of(
        "provider",
        "monitor",
        "application",
        "module",
        "registry",
        "protocol",
        "methods",
        "interfaceName",
        "parameters",
        "executor");
```

被忽略的十个属性（`provider`、`monitor`、`application`、`module`、`registry`、`protocol`、`methods`、`interfaceName`、`parameters`、`executor`）都是“对象引用型”属性。注解里写的是 id 字符串（`provider="p1"`），不能直接注入对象，所以先忽略、再由后面几行转成 `providerIds` / `registryIds` 这类字符串集合。这一步的动机很实际：provider 与 registry 可以来自另一个 `ApplicationModel`，直接按类型注入会取到错误的实例。

```java
// References "ref" property to annotated-@Service Bean
addPropertyReference(builder, "ref", refServiceBeanName);
// Set interface
builder.addPropertyValue("interface", serviceInterface);
// Convert parameters into map
builder.addPropertyValue("parameters", DubboAnnotationUtils.convertParameters((String[])
        serviceAnnotationAttributes.get("parameters")));
```

`ref` 指向的是**被注解的那个 Bean**，`interface` 是接口全名。定义还设了 `AUTOWIRE_CONSTRUCTOR` 与 `lazyInit(false)`——前者保证构造器注入可用，后者保证 `ServiceBean` 在容器刷新前就被创建并登记。

Bean 名由 `ServiceBeanNameBuilder` 生成，顺序是 `ServiceBean:接口全名:version:group`，末尾冒号会被去掉，并做占位符解析。这个格式决定了：**同一个接口的不同 version / group 是不同 Bean**，不会互相覆盖。

一个容易踩的点是 AOP。被 `@Transactional` 包了一层的服务类，`getClass()` 拿到的是代理类而不是原类，`ServiceAnnotationPostProcessor` 用 `AopUtils.getTargetClass` 取原类再读接口，所以“加了事务就扫不到接口”的情况不会发生。

AOT 分支则是把 `methods` 换成 `methodsJson`：构建期不能把 `MethodConfig` 对象写进生成代码，只能写 JSON 字符串，运行期再解析。

### `ServiceBean` 不导出

这是本文开头那张表里的第一条，源码只有四行有效逻辑：

```java
public void afterPropertiesSet() throws Exception {
    if (StringUtils.isEmpty(getPath())) {
        if (StringUtils.isNotEmpty(getInterface())) {
            setPath(getInterface());
        }
    }
    // register service bean
    ModuleModel moduleModel = DubboBeanUtils.getModuleModel(applicationContext);
    moduleModel.getConfigManager().addService(this);
    moduleModel.getDeployer().setPending();
}
```

`addService(this)` 把 `ServiceConfig` 登记进模块级 `ConfigManager`，`setPending()` 只把 deployer 标成“有待处理项”。导出动作在 `DefaultModuleDeployer.exportServices()` 里发生，而它遍历的是 `configManager.getServices()`，不是 Spring 容器里的 `ServiceBean`。`destroy()` 是空实现，原因相同：注销由 deployer 统一做。

### XML 路径：十五个标签与一个解析器

三条入口里的 XML 之所以能生成同样的 `ServiceBean` / `ReferenceBean` 定义，靠的是 Spring 的 namespace 机制。`META-INF/spring.handlers` 把两个 namespace 都指向同一个 handler（老域名用于兼容 alibaba 时期的写法），`spring.schemas` 再把 xsd 指到本地文件：

```text
http\://dubbo.apache.org/schema/dubbo=org.apache.dubbo.config.spring.schema.DubboNamespaceHandler
http\://code.alibabatech.com/schema/dubbo=org.apache.dubbo.config.spring.schema.DubboNamespaceHandler
http\://dubbo.apache.org/schema/dubbo/dubbo.xsd=META-INF/dubbo.xsd
http\://code.alibabatech.com/schema/dubbo/dubbo.xsd=META-INF/compat/dubbo.xsd
```

handler 里注册了 15 个 parser，14 个是“标签名 → Config 类”的一对一映射，最后一个是注解开关：

```java
public void init() {
    registerBeanDefinitionParser("application", new DubboBeanDefinitionParser(ApplicationConfig.class));
    registerBeanDefinitionParser("module", new DubboBeanDefinitionParser(ModuleConfig.class));
    registerBeanDefinitionParser("registry", new DubboBeanDefinitionParser(RegistryConfig.class));
    registerBeanDefinitionParser("config-center", new DubboBeanDefinitionParser(ConfigCenterBean.class));
    registerBeanDefinitionParser("metadata-report", new DubboBeanDefinitionParser(MetadataReportConfig.class));
    registerBeanDefinitionParser("monitor", new DubboBeanDefinitionParser(MonitorConfig.class));
    registerBeanDefinitionParser("metrics", new DubboBeanDefinitionParser(MetricsConfig.class));
    registerBeanDefinitionParser("tracing", new DubboBeanDefinitionParser(TracingConfig.class));
    registerBeanDefinitionParser("ssl", new DubboBeanDefinitionParser(SslConfig.class));
    registerBeanDefinitionParser("provider", new DubboBeanDefinitionParser(ProviderConfig.class));
    registerBeanDefinitionParser("consumer", new DubboBeanDefinitionParser(ConsumerConfig.class));
    registerBeanDefinitionParser("protocol", new DubboBeanDefinitionParser(ProtocolConfig.class));
    registerBeanDefinitionParser("service", new DubboBeanDefinitionParser(ServiceBean.class));
    registerBeanDefinitionParser("reference", new DubboBeanDefinitionParser(ReferenceBean.class));
    registerBeanDefinitionParser("annotation", new AnnotationBeanDefinitionParser());
}
```

真正容易被忽略的是 handler 覆写的 `parse`：它在解析标签**之前**先做了两件事，一是补注册注解驱动所需的后处理器，二是初始化 Dubbo 与容器的绑定。也就是说，只要 XML 里出现一个 `<dubbo:...>`，绑定就已经发生了：

```java
public BeanDefinition parse(Element element, ParserContext parserContext) {
    BeanDefinitionRegistry registry = parserContext.getRegistry();
    registerAnnotationConfigProcessors(registry);

    // initialize dubbo beans
    DubboSpringInitializer.initialize(parserContext.getRegistry());

    BeanDefinition beanDefinition = super.parse(element, parserContext);
    setSource(beanDefinition);
    return beanDefinition;
}
```

`registerAnnotationConfigProcessors` 里有一道 AOT 门禁：`AotWithSpringDetector.useGeneratedArtifacts()` 为 true 时跳过 `AnnotationConfigUtils.registerAnnotationConfigProcessors(registry)`，因为生成代码里已经包含这些处理器。

`<dubbo:annotation package="...">` 是唯一不映射 Config 类的标签：它的 `getBeanClass` 返回 `SpringCompatUtils.serviceAnnotationPostProcessor()`，`package` 属性按逗号切分后作为构造参数传进去。这解释了两件事——XML 也能开注解扫描；Spring 6 环境下这个标签生成的是 AOT 版扫描器，与注解入口完全一致。

## Reference Injection

### `@DubboReference` 注入的是懒代理

`ReferenceBean` 实现了 `FactoryBean`，`getObject()` 的逻辑很短：

```java
public T getObject() {
    if (lazyProxy == null) {
        createLazyProxy();
    }
    return (T) lazyProxy;
}
```

`lazyProxy` 是纯 JDK 或 javassist 代理（native image 下强制走 JDK 路径），它的 `InvocationHandler` 只做一件事：首次调用时取出真正的调用代理。这就是“注入完成 ≠ 引用可用”的根源——容器里拿到的是壳，壳里第一次 `invoke` 才去建连接、订阅、路由。

初始化只做解析与登记，不做引用：

```java
if (referenceProps != null) {
    this.proxy = (String) referenceProps.get(ReferenceAttributes.PROXY);
}
Assert.notNull(this.interfaceName, "The interface name of ReferenceBean is not initialized");

this.referenceBeanManager = beanFactory.getBean(ReferenceBeanManager.BEAN_NAME, ReferenceBeanManager.class);
referenceBeanManager.addReference(this);
```

`afterPropertiesSet` 里前面那一大段都在解决“属性从哪来”：注解场景读 `REFERENCE_PROPS` 属性，`@Bean` 方法场景读 `AnnotatedBeanDefinition` 的注解，XML 场景读 `propertyValues`。AOT 场景换了个来源——`beanDefinition.getPropertyValues()` 而不是 `getAttribute()`，因为生成代码里属性是值不是元数据。

### 同 key 复用与统一初始化

`ReferenceBeanManager` 用 `interface + group + version` 组出的 key 去重：多个注入点指向同一个服务时共用一个 `ReferenceConfig`（`singleton` 为 false 时才允许各建各的，并且会告警内存泄漏风险）。

统一初始化发生在配置 Bean 加载之后：

```java
loadConfigBeansOfType(ApplicationConfig.class, configManager);
loadConfigBeansOfType(RegistryConfig.class, configManager);
loadConfigBeansOfType(ProtocolConfig.class, configManager);
loadConfigBeansOfType(MonitorConfig.class, configManager);
loadConfigBeansOfType(ConfigCenterBean.class, configManager);
loadConfigBeansOfType(MetadataReportConfig.class, configManager);
loadConfigBeansOfType(MetricsConfig.class, configManager);
loadConfigBeansOfType(TracingConfig.class, configManager);
loadConfigBeansOfType(SslConfig.class, configManager);

// load module config beans
loadConfigBeansOfType(ModuleConfig.class, moduleModel.getConfigManager());
loadConfigBeansOfType(ProviderConfig.class, moduleModel.getConfigManager());
loadConfigBeansOfType(ConsumerConfig.class, moduleModel.getConfigManager());
```

九类 application 级配置（application / registry / protocol / monitor / config-center / metadata-report / metrics / tracing / ssl）先建，再三类 module 级（module / provider / consumer），最后 `referenceBeanManager.prepareReferenceBeans()` 把所有 `ReferenceBean` 一次性 `init`。顺序很重要：引用初始化会读取 protocol、registry、consumer 的配置，反过来就会读到默认值而不是用户配的值。

`ConfigCenterBean` 在这里多了一步“从属性补建”：`loadConfigsOfTypeFromProps` 造出来的对象没有走 Spring 的 Bean 生命周期，所以显式 `beanFactory.initializeBean(...)` 一次，让它拿到 `ApplicationContext` 等回调。

### 注入落点：只有字段与 setter 方法

`@DubboReference` 能标在哪里，答案在 `buildAnnotatedMetadata` 里——只扫字段和方法，构造器不在其中：

```java
private AbstractAnnotationBeanPostProcessor.AnnotatedInjectionMetadata buildAnnotatedMetadata(
        final Class<?> beanClass) {
    Collection<AbstractAnnotationBeanPostProcessor.AnnotatedFieldElement> fieldElements =
            findFieldAnnotationMetadata(beanClass);
    Collection<AbstractAnnotationBeanPostProcessor.AnnotatedMethodElement> methodElements =
            findAnnotatedMethodMetadata(beanClass);
    return new AnnotatedInjectionMetadata(beanClass, fieldElements, methodElements);
}
```

方法注入还有三条硬约束：不能是 `static`（源码直接抛 `it is not supported on static methods`）、必须**恰好一个参数**（否则抛 `the method must have only one parameter`）、并用 `BeanUtils.findPropertyForMethod` 反查属性名。所以它是“setter 语义”的注入，标在构造器参数上不会生效——`AbstractAnnotationBeanPostProcessor` 从头到尾没有构造器元素，Spring 的 `InjectionMetadata` 本身也只区分 field 与 method。

### 注入分两步：先登记名字，再按名字取 Bean

第一步发生在 Bean 定义阶段，`prepareInjection` 为每个注入点建（或复用）一个 `ReferenceBean` 定义，并**只把 Bean 名记进元素**：

```java
// find and register bean definition for @DubboReference/@Reference
for (AnnotatedFieldElement fieldElement : metadata.getFieldElements()) {
    if (fieldElement.injectedObject != null) {
        continue;
    }
    Class<?> injectedType = fieldElement.field.getType();
    AnnotationAttributes attributes = fieldElement.attributes;
    String referenceBeanName = registerReferenceBean(
            fieldElement.getPropertyName(), injectedType, attributes, fieldElement.field);

    // associate fieldElement and reference bean
    fieldElement.injectedObject = referenceBeanName;
    injectedFieldReferenceBeanCache.put(fieldElement, referenceBeanName);
}

for (AnnotatedMethodElement methodElement : metadata.getMethodElements()) {
    if (methodElement.injectedObject != null) {
        continue;
    }
    Class<?> injectedType = methodElement.getInjectedType();
    AnnotationAttributes attributes = methodElement.attributes;
    String referenceBeanName = registerReferenceBean(
            methodElement.getPropertyName(), injectedType, attributes, methodElement.method);

    // associate methodElement and reference bean
    methodElement.injectedObject = referenceBeanName;
    injectedMethodReferenceBeanCache.put(methodElement, referenceBeanName);
}
```

`injectedObject` 的类型是 `volatile Object`，这里存的却是 `String`——这是最容易被误读的一点：元素记的是**引用 Bean 的名字**，不是代理对象。

第二步才真正写字段，就是标准 `InjectionMetadata.InjectedElement` 的反射赋值：

```java
protected void inject(Object bean, String beanName, PropertyValues pvs) throws Throwable {

    Object injectedObject = getInjectedObject(attributes, bean, beanName, getInjectedType(), this);

    if (member instanceof Field) {
        Field field = (Field) member;
        ReflectionUtils.makeAccessible(field);
        field.set(bean, injectedObject);
    } else if (member instanceof Method) {
        Method method = (Method) member;
        ReflectionUtils.makeAccessible(method);
        method.invoke(bean, injectedObject);
    }
}
```

而 `getInjectedObject` 落到子类时，做的事只是按名字取 Bean：

```java
protected Object doGetInjectedBean(
        AnnotationAttributes attributes,
        Object bean,
        String beanName,
        Class<?> injectedType,
        AnnotatedInjectElement injectedElement)
        throws Exception {

    if (injectedElement.injectedObject == null) {
        throw new IllegalStateException(
                "The AnnotatedInjectElement of @DubboReference should be inited before injection");
    }

    return getBeanFactory().getBean((String) injectedElement.injectedObject);
}
```

`getBean(...)` 拿到的是 `ReferenceBean` 这个 `FactoryBean` 的产物，也就是上一节的懒代理。整条链合起来：**Bean 定义阶段存名字 → 属性填充阶段 `getBean` 取懒代理 → 首次调用才触发引用初始化**。注入这一步既没有建连接，也没有订阅。

### 名字从哪来：id 与 propertyName

注入 Bean 的名字只有两个来源，且决定了“能不能改名”：

```java
// referenceBeanName
String referenceBeanName = AnnotationUtils.getAttribute(attributes, ReferenceAttributes.ID);
if (hasText(referenceBeanName)) {
    renameable = false;
} else {
    referenceBeanName = propertyName;
}
```

写了 `@DubboReference(id = "orderService")`，就用这个 id，且后续冲突时**不允许被改名**（直接抛 `BeanCreationException` 让你改配置）；没写 id，则退回 `propertyName`——字段名或方法名（`getPropertyName` 取 `Field.getName()` / `pd.getName()` / `Method.getName()`）。这解释了为什么同名字段在两个类里注入同一个服务不会打架：它们的 key 相同，会走复用分支。

去重键由 `generateReferenceKey` 生成，格式是 `ReferenceBean:group/interface:version(排序后的属性)`：

```java
StringBuilder beanNameBuilder = new StringBuilder("ReferenceBean:");
if (StringUtils.isNotEmpty(group)) {
    beanNameBuilder.append(group).append('/');
}
beanNameBuilder.append(interfaceClass);
if (StringUtils.isNotEmpty(version)) {
    beanNameBuilder.append(':').append(version);
}

// append attributes
beanNameBuilder.append('(');
// sort attributes keys
List<String> sortedAttrKeys = new ArrayList<>(attributes.keySet());
Collections.sort(sortedAttrKeys);
```

属性按字典序拼接（`id`、`group`、`version`、`interface`、`interfaceName`、`interfaceClass` 六个被忽略），并且末尾还会过一遍 `resolvePlaceholders` 与 `resolveEmbeddedValue`——所以 `${...}` 占位符在键里就已经展开，两个写法不同但取值相同的引用会被认成同一个。命中已有键时只注册别名，不再建定义：

```java
// If registered matched reference before, just register alias
if (registeredReferenceBeanNames.size() > 0) {
    beanDefinitionRegistry.registerAlias(registeredReferenceBeanNames.get(0), referenceBeanName);
    referenceBeanManager.registerReferenceKeyAndBeanName(referenceKey, referenceBeanName);
    return referenceBeanName;
}
```

同名但 key 不同（比如同名字段注入了不同 `version`），会走改名分支：`referenceBeanName + "#" + index`（`#2`、`#3`…）并打 `Already exists another bean definition with the same bean name [...] rename dubbo reference bean to [...]` 的 WARNING。看到这条日志不是错误，是自动避让；但若你写了 `id`，避让被禁止，启动直接失败。

### 壳的实现细节

懒代理的 `InvocationHandler` 是 `LazyTargetInvocationHandler`，它先挡掉三个 `Object` 方法，再懒加载真身：

```java
if (target == null) {
    target = lazyTargetSource.getTarget();
}
if (method.getDeclaringClass().isInstance(target)) {
    try {
        return method.invoke(target, args);
    } catch (InvocationTargetException exception) {
        Throwable targetException = exception.getTargetException();
        if (targetException != null) {
            throw targetException;
        }
    }
}
```

`toString` / `hashCode` / `equals` 在 `target` 还没建之前走自身实现，所以日志里打印一个未初始化的引用不会触发建连。真身的来源只有一行：

```java
private class DubboReferenceLazyInitTargetSource implements LazyTargetSource {
    @Override
    public Object getTarget() throws Exception {
        return getCallProxy();
    }
}
```

`method.getDeclaringClass().isInstance(target)` 这个判断是给“接口里声明了方法、但实现类没有”的场景兜底的：不匹配就抛 `The proxied interface [...] contains a method [...] that is not implemented by the proxy class`，而不是让 `IllegalAccessException` 冒出来。

### 提前调用会自愈一次

正常路径是“`prepare` 之后统一 init”，但如果在 `@PostConstruct` 里就调了引用，`getCallProxy` 会现场补一次初始化并告警：

```java
if (referenceConfig == null) {
    synchronized (LockUtils.getSingletonMutex(applicationContext)) {
        if (referenceConfig == null) {
            referenceBeanManager.initReferenceBean(this);
            applicationContext
                    .getBean(
                            DubboConfigApplicationListener.class.getName(),
                            DubboConfigApplicationListener.class)
                    .init();
            logger.warn(
                    CONFIG_DUBBO_BEAN_INITIALIZER,
                    "",
                    "",
                    "ReferenceBean is not ready yet, please make sure to "
                            + "call reference interface method after dubbo is started.");
        }
    }
}
```

<div style="text-align: center;">

![Spring 注入链路](./img/dubbo-spring-injection.svg)

</div>
<p style="text-align: center;">图 2. 注入链路：prepare 阶段只把“名字”登记进注入元素，inject 阶段一次 getBean 写进字段或 setter，拿到的是懒代理；第一次调用时才现场补齐 ReferenceConfig 并建 invoker。</p>

注意它补的是 `initReferenceBean` 加 `DubboConfigApplicationListener.init()`——后者会连带把配置 Bean 与其它引用一起初始化。所以“提前调用”在功能上能用，但代价是打乱既定顺序：配置 Bean 可能还没补齐，日志里那条 WARNING 就是让你把调用挪到 `ApplicationReadyEvent` 之后。

## Lifecycle in Spring

Spring 侧的生命周期由四个事件节点决定，容器刷新是唯一的分界点：

<div style="text-align: center;">

![Spring 侧四个阶段](./img/dubbo-spring-phases.svg)

</div>

<p style="text-align: center;">图 3. Spring 侧四个阶段：属性搬进 ModelEnvironment → 配置 Bean 与引用登记 → 容器刷新触发 deployer.start() → 容器关闭触发 destroy 或保留；①②发生在 refresh 之前，③④之后。</p>

### prepare 与 start 的分工

`DubboConfigInitEvent` 由 `ReferenceAnnotationBeanPostProcessor.postProcessBeanFactory` 在末尾发出（这是 Spring 的“早期事件”，在 `registerListeners` 阶段就能送达），`DubboConfigApplicationListener` 收到后依次做两件事：加载 `DubboConfigBeanInitializer`（也就是上面那串配置 Bean 与引用初始化），然后 `moduleModel.getDeployer().prepare()`。`prepare` 只做模型初始化，不建连接。

真正启动在 `ContextRefreshedEvent`：

```java
private void onContextRefreshedEvent(ContextRefreshedEvent event) {
    ModuleDeployer deployer = moduleModel.getDeployer();
    Assert.notNull(deployer, "Module deployer is null");
    Object singletonMutex = LockUtils.getSingletonMutex(applicationContext);
    // start module
    Future future = null;
    synchronized (singletonMutex) {
        future = deployer.start();
    }

    // if the module does not start in background, await finish
    if (!deployer.isBackground()) {
        try {
            future.get();
        } catch (InterruptedException e) {
            logger.warn(
                    CONFIG_FAILED_START_MODEL,
                    "",
                    "",
                    "Interrupted while waiting for dubbo module start: " + e.getMessage());
        } catch (Exception e) {
            logger.warn(
                    CONFIG_FAILED_START_MODEL,
                    "",
                    "",
                    "An error occurred while waiting for dubbo module start: " + e.getMessage(),
                    e);
        }
    }
}
```

`synchronized (singletonMutex)` 用的是 Spring 的单例创建锁，目的是避免 Dubbo 启动期间容器还在建单例、两边同时初始化同一批资源。`isBackground()` 为 false 时 `future.get()` 阻塞等待，保证 `ApplicationReadyEvent` 发出时服务已经可调；开了后台启动就直接返回，失败要靠日志或健康检查兜。

### 关闭：destroy 还是保留

```java
private void onContextClosedEvent(ContextClosedEvent event) {
    try {
        Object value = moduleModel.getAttribute(ModelConstants.KEEP_RUNNING_ON_SPRING_CLOSED);
        if (value == null) {
            value = ConfigurationUtils.getProperty(moduleModel, ModelConstants.KEEP_RUNNING_ON_SPRING_CLOSED_KEY);
        }
        boolean keepRunningOnClosed = Boolean.parseBoolean(String.valueOf(value));
        if (!keepRunningOnClosed && !moduleModel.isDestroyed()) {
            moduleModel.destroy();
        }
    } catch (Exception e) {
        logger.error(
                CONFIG_STOP_DUBBO_ERROR,
                "",
                "",
                "Unexpected error occurred when stop dubbo module: " + e.getMessage(),
                e);
    }
    // remove context bind cache
    DubboSpringInitializer.remove(event.getApplicationContext());
}
```

`KEEP_RUNNING_ON_SPRING_CLOSED` 有两个来源：先查模块属性，再查配置项 `dubbo.application.keep-running-on-spring-closed`。为 true 时容器关闭**不销毁模块**，常用于“一个 JVM 里多个 Spring 上下文，只让其中一个负责 Dubbo 停机”的部署形态。最后一行 `remove(registry)` 清掉绑定缓存，避免上下文反复创建时泄漏 `ModuleModel` 引用。

### 非 Web 应用为什么不退出

一个只有 `@DubboService`、没有 Web 容器的 Boot 应用，`main` 方法返回后进程不会退出，原因是 `AwaitingNonWebApplicationListener`：

```java
protected void onApplicationReadyEvent(ApplicationReadyEvent event) {

    final ConfigurableApplicationContext applicationContext = event.getApplicationContext();

    if (!isRootApplicationContext(applicationContext) || isWebApplication(applicationContext)) {
        return;
    }

    if (applicationContextId.compareAndSet(UNDEFINED_ID, applicationContext.hashCode())) {
        awaitAndRelease(event.getApplicationContext());
    }
```

它只在“root 上下文 + 非 Web 上下文”时生效：起一个单线程在 `condition.await()` 上阻塞，同时把释放动作注册进 `ShutdownHookCallbacks`，进程收到停机信号时才 `signalAll`。所以看到 “`Current Spring Boot Application is await...`” 这行日志不是卡死，而是设计如此；要退出得靠 `SpringApplication.exit()` 或信号。

## Auto-Configuration

### 两套注册文件

Boot 的自动装配同时写在两处，内容一一对应：

`META-INF/spring.factories`（Boot 2.x 读）：

```text
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.apache.dubbo.spring.boot.autoconfigure.DubboAutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.DubboListenerAutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.DubboRelaxedBinding2AutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.DubboTripleAutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.observability.otel.OpenTelemetryAutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.observability.DubboMicrometerTracingAutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.observability.DubboObservationAutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.observability.brave.BraveAutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.observability.zipkin.ZipkinAutoConfiguration,\
org.apache.dubbo.spring.boot.autoconfigure.observability.otlp.OtlpAutoConfiguration
```

`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（Boot 2.7+ 优先读）列同样十个类，每行一个——前四个是主线装配，后六个全是观测类（`otel` / `micrometer-tracing` / `observation` / `brave` / `zipkin` / `otlp`），条件与用途见下文「观测自动装配」。另外 `dubbo-spring-boot` 模块自己还有一份 `spring.factories`，只注册两个 `ApplicationListener`（`WelcomeLogoApplicationListener`、`DubboNetInterfaceConfigApplicationListener`）、一个 `EnvironmentPostProcessor`（就是上面注入默认值的那个）和一个 `ApplicationContextInitializer`。

### 条件与顺序

```java
@ConditionalOnProperty(prefix = DUBBO_PREFIX, name = "enabled", matchIfMissing = true)
@Configuration
@AutoConfigureAfter(DubboRelaxedBindingAutoConfiguration.class)
@EnableDubboConfig
public class DubboAutoConfiguration {
```

`@AutoConfigureAfter(DubboRelaxedBindingAutoConfiguration.class)` 指的那个类在 **`dubbo-spring-boot-compatible`** 模块里，是 Boot 1.5 时代的无 Binder 版本；`dubbo-spring-boot-autoconfigure` 的 pom 直接依赖了 compatible 模块，所以这个引用能解析。Boot 2 起的真正实现是 `DubboRelaxedBinding2AutoConfiguration`，它做两件事：把 `dubbo.scan.base-packages` 解析成 `Set<String>` Bean，以及提供一个 prototype 作用域的 `ConfigurationBeanBinder`（`BinderDubboConfigBinder`，用 Boot 的 `Binder` 做宽松绑定）。后者只在“手工写 `@EnableConfigurationBeanBinding`”的场景里才会被用到。

扫描器本身是条件装配：

```java
public static ServiceAnnotationPostProcessor serviceAnnotationBeanProcessor(
        @Qualifier(BASE_PACKAGES_BEAN_NAME) Set<String> packagesToScan) {
    ServiceAnnotationPostProcessor serviceAnnotationPostProcessor;
    try {
        serviceAnnotationPostProcessor =
                (ServiceAnnotationPostProcessor) SpringCompatUtils.serviceAnnotationPostProcessor()
                        .getDeclaredConstructor(Collection.class)
                        .newInstance(packagesToScan);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
    return serviceAnnotationPostProcessor;
}
```

两道条件缺一不可：`dubbo.scan.base-packages` 有值，且同名 `Set<String>` Bean 存在（由 `DubboRelaxedBinding2AutoConfiguration` 提供）。这也意味着两种常见组合：只写 `@DubboService` 却没配扫描包 → 一个服务都不会导出；用 `@EnableDubbo(scanBasePackages=...)` → 走 `DubboComponentScanRegistrar`，与自动装配无关。方法声明成 `static` 是为了让它更早实例化，赶在 `BeanDefinitionRegistryPostProcessor` 阶段就能扫到注解。

两个版本条件用字符比较实现：

```java
public static boolean IS_SPRING_BOOT_3 = SpringBootVersion.getVersion().charAt(0) >= '3';
```

`SpringBootVersion.getVersion().charAt(0) >= '3'` 只看版本号第一位，3.x 内恒为真；将来出现两位数主版本会误判，但这属于实现层的脆弱点，不是配置问题。

### 冲突消解

`DubboConfigBeanDefinitionConflictApplicationListener` 在容器刷新时（最低优先级）检查 `ApplicationConfig` 实例数：大于等于两个时，先删掉“由属性生成”的那些（Bean 名是生成名，或等于 `dubbo.application.id`），删完仍多于一个就抛 `IllegalStateException`。它解决的就是“XML 里写了一份 `<dubbo:application>`，properties 里又写了一份 `dubbo.application.*`”的经典冲突。

### 观测自动装配：六个类、一个总开关

`AutoConfiguration.imports` 的后六项全是观测类，它们共用一个条件注解 `@ConditionalOnDubboTracingEnable`，即 `dubbo.tracing.enabled` 不为 false：

| 类 | 什么时候生效 | 干什么 |
|---|---|---|
| `OpenTelemetryAutoConfiguration` | Boot < 3.0，或没引 `spring-boot-starter-actuator`；类路径上有 `OtelTracer` / `SdkTracerProvider` / `OpenTelemetry` / `SpanCustomizer` | 自建 `OpenTelemetry` / `SdkTracerProvider` / `Sampler` / `BatchSpanProcessor`，把 `dubbo.tracing.sampling.probability` 转成 `traceIdRatioBased` |
| `DubboMicrometerTracingAutoConfiguration` | Boot 3.0+；类路径上有 `Observation` / `Tracer` / `Propagator` | 注册 `PropagatingReceiverTracingObservationHandler`（`@Order(1000)`）与 `PropagatingSenderTracingObservationHandler`（`@Order(2000)`） |
| `DubboObservationAutoConfiguration` | 同上，`Observation` 相关类齐备 | 把 Dubbo 的调用事件接到 Micrometer 的 `ObservationRegistry` |
| `BraveAutoConfiguration` | 类路径上有 Brave | 用 Brave 的 `Tracer` 做链路追踪 |
| `ZipkinAutoConfiguration` | 类路径上有 Zipkin reporter | 按 `dubbo.tracing.tracing-exporter.zipkin-config.*` 定制 sender |
| `OtlpAutoConfiguration` | 类路径上有 OTLP exporter | 按 `dubbo.tracing.tracing-exporter.otlp-config.*` 定制导出的 endpoint |

顺序是被显式钉死的：OTel 装配 `@AutoConfiguration(before = DubboMicrometerTracingAutoConfiguration.class, afterName = "…actuate.autoconfigure.tracing.OpenTelemetryAutoConfiguration")`——先让 Boot 自己的 OTel 装配跑，Dubbo 再补；Micrometer 装配则 `@AutoConfigureAfter` Boot 的 `MicrometerTracingAutoConfiguration` 与 `DubboAutoConfiguration`。

`ObservabilityUtils` 里的常量解释了配置写在哪：`dubbo.tracing.propagation.type`（`W3C` 缺省 / `B3`）、`dubbo.tracing.baggage.enabled`、`dubbo.tracing.baggage.correlation.enabled`、`dubbo.tracing.baggage.remote-fields`。OTel 那条 `BaggageConfiguration` / `NoBaggageConfiguration` 就是按 `baggage.enabled` 二选一建 `TextMapPropagator`：开了 baggage 用 `BaggageTextMapPropagator` 组合 W3C/B3，关了只装裸的 `W3CTraceContextPropagator` 或 `B3Propagator`。指标与 span 的命名口径见 [Metrics.md](/docs/CS/Framework/Dubbo/Metrics.md)。

真正打通两套容器的是 `DubboObservationAutoConfiguration`——它不只是几个 `@Bean`，自己还实现 `ApplicationListener<DubboConfigInitEvent>`。Dubbo 初始化到那一步时，它把 Spring 容器里的观测组件注册进 Dubbo 自己的框架 Bean 工厂，这是观测能力从 Spring 侧进入 SPI 层的唯一通道：

```java
@Override
public void onApplicationEvent(DubboConfigInitEvent event) {
    try {
        applicationModel
                .getBeanFactory()
                .registerBean(beanFactory.getBean(io.micrometer.observation.ObservationRegistry.class));
        applicationModel.getBeanFactory().registerBean(beanFactory.getBean(io.micrometer.tracing.Tracer.class));
        applicationModel
                .getBeanFactory()
                .registerBean(beanFactory.getBean(io.micrometer.tracing.propagation.Propagator.class));
    } catch (NoSuchBeanDefinitionException e) {
        logger.info("Please use a version of micrometer higher than 1.10.0: " + e.getMessage());
    }
}
```

`getOrder()` 返回 `HIGHEST_PRECEDENCE`，保证它比其它 `DubboConfigInitEvent` 监听器先跑；捕获 `NoSuchBeanDefinitionException` 是因为 micrometer 1.10 之前的版本没有 `Propagator`，此时只提示不失败。

处理器分组也在同一个类里，按类路径三选一：只有 `MeterRegistry` 时用 `ObservationHandlerGrouping(MeterObservationHandler.class)`；只有 `Tracer` 时用 `TracingObservationHandler.class`；两者都有则传 `Arrays.asList(TracingObservationHandler.class, MeterObservationHandler.class)`——顺序即执行顺序，先建 span 再记指标。Boot < 3.0 或没引 `spring-boot-starter-actuator` 时，`observationRegistry()` 这个 `@Bean` 直接 `ObservationRegistry.create()` 兜底，避免 Dubbo 侧拿不到注册表。

## Triple on the Servlet Port

Boot 应用通常只有一个 HTTP 端口。Triple 可以通过 Servlet Filter 搭在这个端口上，让 gRPC 与 REST 共用 8080：

```java
public FilterRegistrationBean<TripleFilter> tripleProtocolFilter(
        @Value("${" + SERVLET_PREFIX + ".filter-url-patterns:/*}") String[] urlPatterns,
        @Value("${" + SERVLET_PREFIX + ".filter-order:-1000000}") int order,
        @Value("${server.port:8080}") int serverPort) {
    ServletExchanger.bindServerPort(serverPort);
    FilterRegistrationBean<TripleFilter> registrationBean = new FilterRegistrationBean<>();
    registrationBean.setFilter(new TripleFilter());
    registrationBean.addUrlPatterns(urlPatterns);
    registrationBean.setOrder(order);
    return registrationBean;
}
```

四件事一次性说明白：

- 条件：`@ConditionalOnWebApplication(type = SERVLET)` 且 `dubbo.protocol.triple.servlet.enabled=true`（前缀常量 `dubbo.protocol.triple.servlet`）。
- `filter-order` 默认 `-1000000`，远早于业务 Filter，保证 HTTP/2 升级与 gRPC 帧在鉴权、日志之前被接管。
- `ServletExchanger.bindServerPort(serverPort)` 把 `server.port`（默认 8080）交给 Triple，服务端才知道对外暴露的是哪个端口——这也是为什么改 `server.port` 后必须让它重跑一遍装配。
- `max-concurrent-streams` 有值时额外定制 Tomcat 的 HTTP/2 参数；没有就沿用容器默认。

整个 `DubboTripleAutoConfiguration` 外层还挂了一个 `@Conditional(SpringBoot12Condition.class)`（Boot 1.2 起才生效），里面并排两个内部类：上面这个 `TripleServletConfiguration` 与 `TripleWebSocketConfiguration`（开关 `dubbo.protocol.triple.websocket.enabled`，同样要 `bindServerPort`）。Boot 3 的等价实现是 `DubboTriple3AutoConfiguration`，换成了 `jakarta.servlet.Filter` 与 `jakarta.websocket`，条件由 `SpringBoot3Condition` 兜住。协议侧的端口合并细节见 [Triple.md](/docs/CS/Framework/Dubbo/Triple.md) 与 [Transporter.md](/docs/CS/Framework/Dubbo/Transporter.md)。

### Tag 从 HTTP 带进 RPC

`dubbo-spring-boot` 模块里有两个现成的 `HandlerInterceptor`——`DubboTagHeaderOrParameterInterceptor` 与 `DubboTagCookieInterceptor`，前者把 HTTP 请求上的 tag 写进 `RpcContext` 的客户端 attachment：

```java
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
        throws Exception {
    String tag = request.getHeader(CommonConstants.DUBBO_TAG_HEADER);
    if (tag == null) {
        tag = request.getParameter(CommonConstants.TAG_KEY);
    }
    if (tag != null) {
        RpcContext.getClientAttachment().setAttachment(CommonConstants.TAG_KEY, tag);
    }
    return true;
}
```

取值优先级是 header 优先、query 参数兜底；`afterCompletion` 里立刻 `removeAttachment`，避免线程复用把上一个请求的 tag 带到下一个请求。`DubboTagCookieInterceptor` 走的是 Cookie，按 `CommonConstants.TAG_KEY`（即 `dubbo.tag`）这个 Cookie 名取值，适合灰度批次写在 Cookie 里的场景；注意它不判断空值，取不到也会照写一条 `setAttachment`，所以更适合“确认每次请求都带 Cookie”的场景。

但要注意：这两个类在 3.3.6 里**没有任何自动装配注册**——全仓除了类定义本身没有引用点，`AutoConfiguration.imports` 里也没有它们。想用必须自己写一个 `WebMvcConfigurer` 把它们 `addInterceptors` 进去。tag 在治理侧的用途（按 tag 做灰度路由与流量隔离）见 [Governance.md](/docs/CS/Framework/Dubbo/Governance.md)。

## Actuator

### 健康检查

`DubboHealthIndicator` 把 Dubbo 自己的 `StatusChecker` 扩展翻译成 Boot 的健康状态：

```java
if (!hasError && level.equals(org.apache.dubbo.common.status.Status.Level.ERROR)) {
    hasError = true;
    builder.down();
}

if (!hasError && !hasUnknown && level.equals(org.apache.dubbo.common.status.Status.Level.UNKNOWN)) {
    hasUnknown = true;
    builder.unknown();
}
```

规则是“UP 优先、ERROR 一票否决、UNKNOWN 次之”：先 `builder.up()`，遇到任意 `ERROR` 立刻 `down()`，遇到 `UNKNOWN` 变 `unknown()` 但后续 ERROR 仍可覆盖。

检查项来自三处，后两处会覆盖前一处里的同名项：`management.health.dubbo.status.defaults`（默认 `memory`、`load`）与 `status.extras`，其次是 `ProtocolConfig` 的 `status` 属性，最后是 `ProviderConfig` 的 `status` 属性。可用名来自 Dubbo 自带的 `StatusChecker` 扩展：`memory`、`load`、`server`、`threadpool`、`registry`、`spring`、`datasource`。`DubboHealthIndicatorProperties` 上声明了 `ignoreUnknownFields = false`，写错一个检查器名会在绑定阶段直接失败，而不是静默忽略成“没有检查项”。

开关是 `management.health.dubbo.enabled` 与 `dubbo.enabled`，两者都 `matchIfMissing=true`。

### 端点

六个端点，默认路径由 `META-INF/dubbo-endpoints-default.properties` 以最低优先级注入（可被更高优先级的 PropertySource 覆盖），所以 `dubboservices` 的真实路径是 `/actuator/dubbo/services` 而不是 `/actuator/dubboservices`：

```properties
management.endpoints.web.path-mapping.dubboshutdown = dubbo/shutdown
management.endpoints.web.path-mapping.dubboconfigs = dubbo/configs
management.endpoints.web.path-mapping.dubboservices = dubbo/services
management.endpoints.web.path-mapping.dubboreferences = dubbo/references
management.endpoints.web.path-mapping.dubboproperties = dubbo/properties

management.endpoint.dubbo.enabled = true
management.endpoint.dubbo.ready.enabled = true
management.endpoint.dubbo.startup.enabled = true
management.endpoint.dubbo.live.enabled = true
```

| 端点 id | 默认路径 | 操作 | 返回 |
|---|---|---|---|
| `dubboservices` | `/actuator/dubbo/services` | 读 | 已暴露服务的元数据 |
| `dubboreferences` | `/actuator/dubbo/references` | 读 | 已引用服务的元数据 |
| `dubboconfigs` | `/actuator/dubbo/configs` | 读 | 当前生效的配置对象 |
| `dubboproperties` | `/actuator/dubbo/properties` | 读 | `ModelEnvironment` 里的属性快照 |
| `dubboshutdown` | `/actuator/dubbo/shutdown` | 写 | 销毁服务与引用的计数 |
| `dubbo` | `/actuator/dubbo/{command}` | 读 | QoS 命令输出 |

`dubbo` 这个端点最有意思：它把 QoS 的命令行能力搬到 HTTP 上，但**默认只放行三条探针命令**：

```java
public String handleCommand(@Selector String command, @Nullable String[] args) {
    if (dubboActuatorProperties.isEnabled(command.toLowerCase())) {
        ActuatorExecutor actuatorExecutor =
                applicationModel.getBeanFactory().getBean(ActuatorExecutor.class);
        return actuatorExecutor.execute(command, args);
    } else {
        return ("Invalid command or not enabled");
    }
}
```

`DubboActuatorProperties` 维护 `management.endpoint.dubbo.<command>.enabled` 这张白名单表，`ready` / `startup` / `live` 在这次源码里被显式打开，其余命令（`ls`、`metrics_default`、`count` 等）需要自己开。底层 `ActuatorExecutor` 与 telnet 22222 用的是同一套命令实现，所以输出格式一致；命令清单见 [Qos.md](/docs/CS/Framework/Dubbo/Qos.md)。

`dubboshutdown` 是唯一的写操作，但它的“销毁”比名字听上去弱得多：循环里调的 `ServiceBean.destroy()` 是空实现（源码只有两行注释，说明“不需要在这里 unexport”），真正被销毁的是引用——`ReferenceConfig.destroy()` 会移除配置并 `invoker.destroy()`。它也不碰注册中心与协议对象，所以既不等同于 `/actuator/shutdown` 停应用，也不等于把服务下线；要停一个模块仍然走容器关闭或 `ModuleModel.destroy()`。

<div style="text-align: center;">

![两条观测面：Actuator 与 QoS](./img/dubbo-spring-actuator.svg)

</div>

<p style="text-align: center;">图 4. 两条观测面：左侧走 HTTP 与白名单，右侧走 telnet 与 QosCheck，两者共享同一套命令实现；默认只有 ready / startup / live 三条探针在 HTTP 侧打开。</p>

### 四个只读端点真正取数的地方

端点类本身几乎不干活：`@Endpoint(id = "dubboservices")` 加一个 `@ReadOperation` 转发给 `@Component` 的 metadata 组件。四对“端点 + 取数”分别是 `DubboServicesMetadataEndpoint` / `DubboServicesMetadata`、`DubboReferencesMetadataEndpoint` / `DubboReferencesMetadata`、`DubboConfigsMetadataEndpoint` / `DubboConfigsMetadata`、`DubboPropertiesMetadataEndpoint` / `DubboPropertiesMetadata`；取数的四个类都在 `endpoint.metadata` 包里，且都继承 `AbstractDubboMetadata`，共用下面这套反射取数逻辑：

```java
private static boolean isSimpleType(Class<?> type) {
    return isPrimitiveOrWrapper(type)
            || type == String.class
            || type == BigDecimal.class
            || type == BigInteger.class
            || type == Date.class
            || type == URL.class
            || type == Class.class;
}
```

`resolveBeanMetadata` 则用 `Introspector` 遍历属性描述符，只保留“有 getter 且类型是上面这些简单类型”的属性，值为 `null` 的直接丢弃：

```java
BeanInfo beanInfo = Introspector.getBeanInfo(bean.getClass());
PropertyDescriptor[] propertyDescriptors = beanInfo.getPropertyDescriptors();

for (PropertyDescriptor propertyDescriptor : propertyDescriptors) {

    Method readMethod = propertyDescriptor.getReadMethod();

    if (readMethod != null && isSimpleType(propertyDescriptor.getPropertyType())) {

        String name = Introspector.decapitalize(propertyDescriptor.getName());
        Object value = readMethod.invoke(bean);
        if (value != null) {
            beanMetadata.put(name, value);
        }
    }
}
```

这条规则决定了四个端点的输出形状：

| 端点 | 数据来源 | 输出形状 | 读不到的 |
|---|---|---|---|
| `dubboservices` | `beansOfTypeIncludingAncestors(applicationContext, ServiceBean.class)` | `{beanName: {属性…, serviceClass}}` | 只在 `ConfigManager` 里、不在容器里的服务 |
| `dubboreferences` | `ReferenceAnnotationBeanPostProcessor` 的字段/方法两张注入表 | `{member: {属性…}}` | XML 或手写 `ReferenceBean` 的引用（它们不进注入表） |
| `dubboconfigs` | 固定 10 个 Config 类型逐个 `beansOfTypeIncludingAncestors` | `{SimpleName: {beanName: {属性…}}}` | 非 Bean 的配置对象（如 `loadConfigsOfTypeFromProps` 临时造的那些） |
| `dubboproperties` | `filterDubboProperties(environment)` | 排序后的 `dubbo.*` 键值 | `ConfigManager` 合并后的最终值、配置中心下发的值 |

`dubboservices` 还多一步“实现类反查”：只有 Bean 名里带 `#` 时才去容器里按接口取实现 Bean，取到就把实现类名塞进 `serviceClass`：

```java
int index = serviceBeanName.indexOf("#");

if (index > -1) {

    Class<?> interfaceClass = serviceBean.getInterfaceClass();

    String serviceName = serviceBeanName.substring(index + 1);

    if (applicationContext.containsBean(serviceName)) {
        return applicationContext.getBean(serviceName, interfaceClass);
    }
}

return null;
```

`dubboreferences` 的键是 `injectedElement.getMember()`，也就是 `field: com.example.Foo.orderService` 这样的字符串；引用没初始化时它返回空 Map（源码注释写着 `referenceBean is not initialized`），所以启动早期查这个端点会看到大量空对象而不是报错。

`dubboproperties` 最容易被误用：它读的是 **Spring 的 `Environment`**，不是 Dubbo 的 `ModelEnvironment`，更不是 `ConfigManager` 合并后的结果。所以“端点里没有这个键”与“运行时没生效”是两件事：配置中心下发的键在这里不会出现，但仍会生效。

### 五个自动装配类

Actuator 侧的装配拆得比主自动装配更细，`AutoConfiguration.imports` 里列了 5 个：

```text
org.apache.dubbo.spring.boot.actuate.autoconfigure.DubboHealthIndicatorAutoConfiguration
org.apache.dubbo.spring.boot.actuate.autoconfigure.DubboEndpointMetadataAutoConfiguration
org.apache.dubbo.spring.boot.actuate.autoconfigure.DubboExtensionEndpointAutoConfiguration
org.apache.dubbo.spring.boot.actuate.autoconfigure.DubboEndpointAnnotationAutoConfiguration
org.apache.dubbo.spring.boot.actuate.autoconfigure.DubboMetricsAutoConfiguration
```

同一模块的 `spring.factories` 只列了 4 项——**少了 `DubboExtensionEndpointAutoConfiguration`**，这是两个注册文件的真实差异，不是笔误。

| 类 | 干什么 | 关键条件 |
|---|---|---|
| `DubboEndpointAnnotationAutoConfiguration` | 注册 6 个端点 Bean，并用 `@PropertySource` 把默认路径文件加载进来 | `dubbo.enabled`（缺省 true）、每个 Bean 上 `@ConditionalOnAvailableEndpoint` + `@CompatibleConditionalOnEnabledEndpoint` |
| `DubboEndpointMetadataAutoConfiguration` | `@ComponentScan(basePackageClasses = AbstractDubboMetadata.class)` 把四个 metadata 组件扫进来 | `dubbo.enabled`、`@ConditionalOnClass(name = "…actuate.health.Health")`、`@AutoConfigureAfter` 主自动装配 |
| `DubboExtensionEndpointAutoConfiguration` | `@ComponentScan(basePackageClasses = DubboActuatorProperties.class)`，装命令白名单的 `@ConfigurationProperties` | 同上，且排在 metadata 装配之后 |
| `DubboHealthIndicatorAutoConfiguration` | 注册 `DubboHealthIndicator` | `management.health.dubbo.enabled` 与 `dubbo.enabled` |
| `DubboMetricsAutoConfiguration` | 有 `MeterRegistry` 时建 `DubboMetricsBinder` | `@ConditionalOnWebApplication` + `@ConditionalOnBean(MeterRegistry.class)` |

`@CompatibleConditionalOnEnabledEndpoint` 是给 Boot 版本差异兜底的：条件实现 `CompatibleOnEnabledEndpointCondition` 先探测 Boot 2.0~2.2 的 `OnEnabledEndpointCondition`（探到就反射实例化并委托它），再探测 2.2+ 的 `OnAvailableEndpointCondition`（探到直接放行），两个都探不到就打 `No condition class found` 警告并返回 false——即端点不暴露。这种“按类名探测 + 拿不到就退化”的写法，与 `SpringCompatUtils` 处理 Spring 5/6 是同一思路。

`DubboMetricsBinder` 只做一件事，把 Spring 的 `MeterRegistry` 接进 Dubbo 的全局注册表：

```java
public void onApplicationEvent(ApplicationStartedEvent applicationStartedEvent) {
    if (meterRegistry instanceof CompositeMeterRegistry) {
        MetricsGlobalRegistry.setCompositeRegistry((CompositeMeterRegistry) meterRegistry);
    } else {
        MetricsGlobalRegistry.getCompositeRegistry().add(meterRegistry);
    }
}
```

时机是 `ApplicationStartedEvent`（容器刷新完成之后），而不是装配期——因为 `MeterRegistry` 自身可能还在被其它自动装配包装。指标名的生成规则见 [Metrics.md](/docs/CS/Framework/Dubbo/Metrics.md)。

### `dubboshutdown` 的计数与清理

真正执行清理的是 `DubboShutdownMetadata.shutdown()`，顺序固定为“先数、再销毁引用”：

```java
// registries
RegistryManager registryManager = applicationModel.getBeanFactory().getBean(RegistryManager.class);

int registriesCount = registryManager.getRegistries().size();

// protocols
int protocolsCount = getProtocolConfigsBeanMap().size();

shutdownCountData.put("registries", registriesCount);
shutdownCountData.put("protocols", protocolsCount);

// Service Beans
Map<String, ServiceBean> serviceBeansMap = getServiceBeansMap();
if (!serviceBeansMap.isEmpty()) {
    for (ServiceBean serviceBean : serviceBeansMap.values()) {
        serviceBean.destroy();
    }
}
shutdownCountData.put("services", serviceBeansMap.size());

// Reference Beans
Collection<ReferenceConfigBase<?>> references =
        applicationModel.getDefaultModule().getConfigManager().getReferences();
for (ReferenceConfigBase<?> reference : references) {
    reference.destroy();
}
shutdownCountData.put("references", references.size());
```

返回值被包成 `{"shutdown.count": {registries, protocols, services, references}}`。四个数字的语义要分清：

- `registries` / `protocols` 只是**计数**，对应的 `RegistryManager` 与 `ProtocolConfig` 对象没有被销毁，注册中心的连接与协议端口仍在。
- `services` 计数会正常返回，但循环体是 `ServiceBean.destroy()`——空实现，服务导出没有被撤销。
- `references` 是真销毁：`ReferenceConfig.destroy()` 移除配置并销毁 `invoker`，消费端不再持有连接。

所以这个端点的实际效果是“清掉消费端引用 + 给你一份规模快照”，把它当成 Dubbo 的“优雅停机”会踩空。

## Spring 6 and AOT

Spring 6 支持是“运行期探测 + 无编译期耦合”的组合。三个后处理器按类名探测，探测不到就回落旧实现：

```java
public static Class<?> serviceAnnotationPostProcessor() {
    try {
        return Class.forName(
                "org.apache.dubbo.config.spring6.beans.factory.annotation.ServiceAnnotationWithAotPostProcessor");
    } catch (ClassNotFoundException e) {
        return ServiceAnnotationPostProcessor.class;
    }
}
```

这样 `dubbo-config-spring` 不需要把 Spring 6 设成硬依赖：Boot 3 应用引了 `dubbo-config-spring6`，`Class.forName` 成功，于是 `ServiceAnnotationWithAotPostProcessor` / `ReferenceAnnotationWithAotBeanPostProcessor` / Spring 6 版 `DubboInfraBeanRegisterPostProcessor` 生效；否则走 Spring 5 的实现。

AOT 判定有两个入口，`AotWithSpringDetector` 把它们合成一个布尔：

- `NativeDetector.inNativeImage()`：GraalVM native image 环境。
- `SpringProperties.getFlag("spring.aot.enabled")`：JVM 上跑生成代码。

进入 AOT 路径后有三处行为变化：`ServiceBean` 定义写 `methodsJson` 而不是 `methods`；`ReferenceBean` 从 `propertyValues` 而不是 `attribute` 取接口；`AotUtils.registerSerializationForService` 按服务类型注册反射与序列化 hints。镜像构建侧的细节见 [Native.md](/docs/CS/Framework/Dubbo/Native.md)。

### 生成器侧：注入被写成普通方法

AOT 模式下没有 BeanPostProcessor 的运行机会，`@DubboReference` 的注入必须变成编译期生成的代码。入口是 `processAheadOfTime`：只对“确实有注入点”的 Bean 产贡献：

```java
public BeanRegistrationAotContribution processAheadOfTime(RegisteredBean registeredBean) {
    Class<?> beanClass = registeredBean.getBeanClass();
    String beanName = registeredBean.getBeanName();
    RootBeanDefinition beanDefinition = registeredBean.getMergedBeanDefinition();
    AnnotatedInjectionMetadata metadata = findInjectionMetadata(beanDefinition, beanClass, beanName);
    if (!CollectionUtils.isEmpty(metadata.getFieldElements())
            || !CollectionUtils.isEmpty(metadata.getMethodElements())) {
        return new AotContribution(beanClass, metadata, getAutowireCandidateResolver());
    }
    return null;
}
```

贡献物里做三件事：给目标类新建一个 `DubboReference_<类名>` 生成类；在里面写一个 `public static apply(RegisteredBean, instance)` 方法；用 `beanRegistrationCode.addInstancePostProcessor(...)` 把它挂到该 Bean 的实例化后处理点上。所以 native 镜像里“注入”就是一次普通的静态方法调用。

字段注入的生成语句长这样——注意它用的是上一节的同一套语义，只是把反射换成了 `shortcut`：

```java
hints.reflection().registerField(field);
CodeBlock resolver =
        CodeBlock.of("$T.$L($S)", ReferencedFieldValueResolver.class, "forRequiredField", field.getName());
CodeBlock shortcutResolver = CodeBlock.of("$L.withShortcut($S)", resolver, injectedObject);
AccessControl accessControl = AccessControl.forMember(field);

if (!accessControl.isAccessibleFrom(targetClassName)) {
    return CodeBlock.of(
            "$L.resolveAndSet($L, $L)", shortcutResolver, REGISTERED_BEAN_PARAMETER, INSTANCE_PARAMETER);
}
return CodeBlock.of(
        "$L.$L = $L.resolve($L)",
        INSTANCE_PARAMETER,
        field.getName(),
        shortcutResolver,
        REGISTERED_BEAN_PARAMETER);
```

`injectedObject` 是从 `AnnotatedInjectElement` 里取出来的那个 **Bean 名**，正好变成 `withShortcut("...")` 的参数——`ReferencedFieldValueResolver.resolveValue` 里先 `beanFactory.getBean(shortcut)` 拿到注入对象，再做一次 `resolveDependency` 只为登记依赖关系。私有字段走 `resolveAndSet`（用反射写），包内可见字段直接赋值，省掉一次反射调用。

方法注入生成的是另一条语句：`ReferencedMethodArgumentsResolver.forRequiredMethod("setX", new Class[]{...})`，参数类型与参数名都在构建期写死，`.withShortcut(...)` 同样带 Bean 名。

hints 也要提前写进生成代码，否则 native 镜像里读不到注解、也建不出代理：

```java
AotUtils.registerSerializationForService(c, hints);
hints.reflection().registerType(TypeReference.of(c), MemberCategory.INVOKE_PUBLIC_METHODS);
// need to enumerate all interfaces by the proxy
hints.proxies().registerJdkProxy(c, EchoService.class, Destroyable.class);
hints.proxies().registerJdkProxy(c, EchoService.class, Destroyable.class, GenericService.class);
hints.proxies()
        .registerJdkProxy(
                c,
                EchoService.class,
                Destroyable.class,
                SpringProxy.class,
                Advised.class,
                DecoratingProxy.class);
hints.proxies()
        .registerJdkProxy(
                c,
                EchoService.class,
                GenericService.class,
                Destroyable.class,
                SpringProxy.class,
                Advised.class,
                DecoratingProxy.class);
```

四组 `registerJdkProxy` 对应四种接口组合：普通引用、泛化引用、被 AOP 代理包了一层的引用、既是泛化又被 AOP 代理的引用。少注册一组，运行时就会出现 `Proxy class not registered`（native image 下 JDK 动态代理必须预先声明）。

服务侧对应的是 `ServiceAnnotationWithAotPostProcessor`，它继承 Spring 5 的实现再叠加 `BeanRegistrationAotProcessor`，对两类 Bean 产贡献：

```java
public BeanRegistrationAotContribution processAheadOfTime(RegisteredBean registeredBean) {
    Class<?> beanClass = registeredBean.getBeanClass();
    if (beanClass.equals(ServiceBean.class)) {
        RootBeanDefinition beanDefinition = registeredBean.getMergedBeanDefinition();
        String interfaceName = (String) beanDefinition.getPropertyValues().get("interface");
        try {
            Class<?> c = Class.forName(interfaceName);
            return new DubboServiceBeanRegistrationAotContribution(c);
        } catch (ClassNotFoundException e) {
            throw new RuntimeException(e);
        }
    } else if (servicePackagesHolder.isClassScanned(beanClass.getName())) {
        return new DubboServiceBeanRegistrationAotContribution(beanClass);
    }

    return null;
}
```

`ServiceBean` 定义要读 `getPropertyValues().get("interface")` 再 `Class.forName` 反查类（定义里存的是字符串）；被扫描到的服务类则直接拿类本身。两者的贡献都只有两行——`INVOKE_PUBLIC_METHODS` 反射注册加递归的序列化注册。

`AotUtils.registerSerializationForService` 的递归范围比名字大：它遍历服务接口的每个方法，把参数类型与返回值类型都登记，且对 `Serializable` 类型继续下钻到字段与父类，基本类型则换成装箱类型：

```java
public static void registerSerializationForService(Class<?> serviceType, RuntimeHints hints) {
    Set<Class<?>> serializationTypeCache = new LinkedHashSet<>();
    Arrays.stream(serviceType.getMethods()).forEach((method) -> {
        Arrays.stream(method.getParameterTypes())
                .forEach(
                        (parameterType) -> registerSerializationType(parameterType, hints, serializationTypeCache));

        registerSerializationType(method.getReturnType(), hints, serializationTypeCache);
    });
}
```

最后说一个容易被误读的点：`SpringCompatUtils` 探测的那个 spring6 版 `DubboInfraBeanRegisterPostProcessor` 是**空壳**——两个方法都是空实现。Spring 5 的同名类才是真干活的：它把 `ReferenceAnnotationBeanPostProcessor` 提前 `addBeanPostProcessor`、注册 `PropertySourcesPlaceholderConfigurer`、再把自身定义从 registry 里删掉（避免被重复注册成 BeanPostProcessor）。所以“探测到 spring6 类”只说明模块在类路径上，AOT 下这些基础设施由生成代码接管，不再需要这个后处理器。

## Pitfall List

| # | 症状 / 错误认知 | 真相 | 处置 |
|---|---|---|---|
| 1 | 以为容器刷新会调 `ServiceBean.export()` | `ServiceBean` 只登记，导出在 `DefaultModuleDeployer.exportServices()` | 排查导出问题看 deployer 日志与 `configManager.getServices()` |
| 2 | 注入完成就断言引用可用 | `getObject()` 返回懒代理，首次调用才初始化 | 需要启动即校验时显式 `referenceConfig.get()` 或配 `check=true` |
| 3 | 认为 `dubbo.*` 在 `ApplicationEnvironmentPreparedEvent` 绑定 | 属性由 `DubboContextPostProcessor` 搬进 `ModelEnvironment`，再由 `ConfigManager` 消费 | 绑定失败先看 `dubbo.properties` 快照端点 |
| 4 | 认为属性绑定走 `@EnableConfigurationBeanBinding` | 那套 Bean 定义在 3.3.6 只剩测试在用 | 不要指望 `dubbo.*` 生成同名 Bean |
| 5 | 只写 `@DubboService` 就期待服务导出 | 自动装配的扫描器需要 `dubbo.scan.base-packages`，或用 `@EnableDubbo` | 补扫描包或改用注解入口 |
| 6 | Boot 3 上 Triple 没搭上 8080 | `dubbo-spring-boot-3-autoconfigure` 不在 starter 里 | 显式加依赖并设 `dubbo.protocol.triple.servlet.enabled=true` |
| 7 | 以为 `/actuator/dubbo/{cmd}` 能跑任何 QoS 命令 | 只放行白名单里的命令，默认三条探针 | 按需打开 `management.endpoint.dubbo.<cmd>.enabled` |
| 8 | 多上下文应用里配置互相串 | 第二个容器会 `newApplication()`，但第一个容器共享 `defaultModel` | 需要隔离就显式 `DubboSpringInitCustomizer` 指定模型 |
| 9 | 非 Web 应用“启动完就卡住” | `AwaitingNonWebApplicationListener` 有意阻塞 | 用 `SpringApplication.exit()` 或信号退出 |
| 10 | 加了 `@Transactional` 后扫描报找不到接口 | 扫描器用 `AopUtils.getTargetClass` 取原类 | 若自定义了扫描逻辑，需同样处理代理 |

## Troubleshooting

| 现象 | 先查什么 | 常见根因 |
|---|---|---|
| 服务注册了但调用报 `No provider available` | `/actuator/dubbo/services` 是否有该服务；注册中心列表 | 扫描包没配、`group`/`version` 不一致、注册中心地址错 |
| 启动日志停在 `Current Spring Boot Application is await...` | 是否 Web 应用 | 非 Web 应用正常行为，不是死锁 |
| `ReferenceBean is not ready yet` 告警 | 引用初始化是否在容器刷新前被调用 | 在 `@PostConstruct` 里调用了尚未初始化的引用 |
| `dubbo.*` 属性不生效 | `dubboproperties` 端点里有没有这个键 | 属性没进 `ModelEnvironment`（拼写、`dubbo.config-center.include-spring-env` 关掉），或被更高优先级的配置中心 / 系统属性覆盖 |
| 出现两个 `ApplicationConfig` 并抛异常 | XML 与 properties 是否都配了 application | 冲突监听器只能消解“属性生成的那一个” |
| `/actuator/dubbo/ls` 返回 `Invalid command or not enabled` | 白名单属性 | 该命令默认关闭 |
| 健康检查一直 DOWN | `management.health.dubbo.status.defaults` | 检查器名拼错，或 `load` 阈值过低 |

## Links

- [Start.md](/docs/CS/Framework/Dubbo/Start.md)：`DubboBootstrap` 与 deployer 状态机，本文所有 `start()` / `destroy()` 的落点。
- [config.md](/docs/CS/Framework/Dubbo/config.md)：配置对象的七档优先级与 `ConfigManager` 结构。
- [ThreadPool.md](/docs/CS/Framework/Dubbo/ThreadPool.md)：`dubbo.protocol.threadpool=virtual` 背后的线程池选择。
- [Triple.md](/docs/CS/Framework/Dubbo/Triple.md)：Triple 的端口合并与 `ServletExchanger`。
- [Qos.md](/docs/CS/Framework/Dubbo/Qos.md)：`/actuator/dubbo/{command}` 背后的命令实现与权限。
- [Metrics.md](/docs/CS/Framework/Dubbo/Metrics.md)：自动装配里那五个观测类。

## References

- [DubboSpringInitializer.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/context/DubboSpringInitializer.java)
- [ServiceAnnotationPostProcessor.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java)
- [ReferenceBean.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/ReferenceBean.java)
- [DubboDeployApplicationListener.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/context/DubboDeployApplicationListener.java)
- [DubboAutoConfiguration.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-spring-boot-project/dubbo-spring-boot-autoconfigure/src/main/java/org/apache/dubbo/spring/boot/autoconfigure/DubboAutoConfiguration.java)
- [DubboTripleAutoConfiguration.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-spring-boot-project/dubbo-spring-boot-autoconfigure/src/main/java/org/apache/dubbo/spring/boot/autoconfigure/DubboTripleAutoConfiguration.java)
- [DubboQosEndpoints.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-spring-boot-project/dubbo-spring-boot-actuator/src/main/java/org/apache/dubbo/spring/boot/actuate/endpoint/DubboQosEndpoints.java)
- [DubboHealthIndicator.java](https://github.com/apache/dubbo/blob/dubbo-3.3.6/dubbo-spring-boot-project/dubbo-spring-boot-actuator/src/main/java/org/apache/dubbo/spring/boot/actuate/health/DubboHealthIndicator.java)

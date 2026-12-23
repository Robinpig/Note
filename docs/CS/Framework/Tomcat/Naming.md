## Introduction

JNDI 这一层在 Tomcat 里被叫做 Naming：应用用 `java:comp/env/...` 取数据源、取配置项、取全局资源，容器负责在合适的时机把这些名字绑进一个命名上下文，并在应用停掉时解绑。它不参与请求处理，却几乎参与了所有「应用起不来」的现场——名字少一个字符、绑定的时机早一步晚一步、`@Resource` 注入的上下文是空的，表现都只有一句 `NameNotFoundException` 或一个空的 `null`。

这一页讲四件事，顺序就是排障顺序：名字空间长什么样（`java:comp/env` 下面到底有什么）、它什么时候被建出来（`NamingContextListener` 的两个生命周期事件）、一个 `<Resource>` 从配置到对象经过哪几道（`ResourceRef` 工厂、`singleton`、`closeMethod`）、以及 `@Resource` 注入为什么有时候「配了不注入」（`DefaultInstanceManager` 的注入表来自哪里）。

<div style="text-align: center;">

![JNDI 名字空间与绑定时机](./img/naming-tree.svg)

</div>

<p style="text-align: center;">图 1. 左边是每个 webapp 各自的 `java:comp/env` 子树（`module` 是 `comp` 的别名），右边是两条使用路径，下边是绑定与解绑卡在哪两个生命周期事件上。</p>

## The Namespace

### What Is Under comp

每个 webapp 启动时都会拿到一棵**自己的**命名树，根是 `java:comp`：
`java:comp/env` 是应用环境入口，`<Resource>` / `<ResourceLink>` / `<Environment>` / `<ResourceEnvRef>` 都绑在这下面；`java:comp/UserTransaction` 是唯一绑在 `comp` 而不是 `env` 的标准名。

建树的过程写在 `createNamingContext()` 里，顺序也值得记住——**先 link、再 resource、再 env-ref**：

```java
// java/org/apache/catalina/core/NamingContextListener.java
compCtx = namingContext.createSubcontext("comp");
envCtx = compCtx.createSubcontext("env");
namingContext.bind("module", compCtx);
```

`module` 与 `comp` 指向同一个子上下文，这是 Jakarta 平台规范 5.2.2 要求的「web 模块里 `java:module` 与 `java:comp` 等价」，源码注释里写明了出处。所以 `java:module/env/x` 与 `java:comp/env/x` 是同一个东西，两条写法都能 lookup 到。

### Global Resources Are Not in the Tree

`<GlobalNamingResources>` 定义在 `Server` 级（`conf/server.xml`），它有自己的命名上下文，**不在任何应用的那棵树里**。应用要用的方式是 `<ResourceLink>`：把自己的 `env` 下的一个名字，指向全局上下文里的名字。

这条边由 `ResourceLinkFactory` 维护：Server 启动时 `ResourceLinkFactory.setGlobalContext(namingContext)`，应用里每个 link 再 `registerGlobalResourceAccess(globalContext, localName, globalName)`。所以一个常见的误解要纠正：**把 `<Resource>` 写在 `server.xml` 的 `GlobalNamingResources` 里，应用直接 `lookup("java:comp/env/jdbc/x")` 是拿不到的**，必须在应用侧补一条同名 `<ResourceLink>`。

## Where the Context Gets Built

### Configure Start, Not Start

绑定发生在 `CONFIGURE_START_EVENT`，不是 `START_EVENT`：

```java
// java/org/apache/catalina/core/NamingContextListener.java
if (Lifecycle.CONFIGURE_START_EVENT.equals(event.getType())) {
    if (initialized) {
        return;
    }
    namingContext = new NamingContext(contextEnv, getName());
    ContextAccessController.setSecurityToken(getName(), token);
    ContextAccessController.setSecurityToken(container, token);
    ContextBindings.bindContext(container, namingContext, token);
    ...
    createNamingContext();
```

这个「早一步」是有意义的：`CONFIGURE_START` 在 `startInternal()` 之前触发，所以等到 Context 真正启动、开始初始化 servlet 与 filter 时，命名上下文已经可用，`@Resource` 注入才有东西可查。反过来说，**在 `ServletContextListener.contextInitialized` 之前的任何自定义初始化里 lookup，都可能撞上还没绑完的树**。

解绑在 `CONFIGURE_STOP` 对应位置：`unbindContext`、`unbindClassLoader`、注销 MBean、`ResourceLinkFactory.deregisterGlobalResourceAccess`——顺序与绑定时正好相反。这是热部署时「连接池没关、线程没停」类问题的现场：资源对象的关闭不归 naming 管，它只负责把名字摘掉。

### The Token and Read-Only Mode

`ContextAccessController` + `token`（`Context.getNamingToken()`）构成一层很轻的保护：

- 建树期间 `setWritable(getName(), token)`，绑完立刻 `setReadOnly(getName())`；
- 之后应用代码只能读，想写必须持有 token，而 token 只在容器内部流转。

结果是：**应用代码 `ctx.createSubcontext()` / `bind()` 会失败**，运行时改名字空间这条路是堵死的。`NamingContext` 还有一个 `exceptionOnFailedWrite` 开关（对应 `NamingContextListener` 上的同名属性），默认行为是「失败只记日志、不抛异常」——所以「绑定时写失败但应用照常启动」是可能的，日志里找 `naming.*` 才是唯一线索。

### Class Loader and Thread Binding

名字空间能按应用隔离，靠的是把上下文绑到类加载器和线程上：

```java
// java/org/apache/catalina/core/NamingContextListener.java
ContextBindings.bindClassLoader(container, token,
        ((Context) container).getLoader().getClassLoader());
```

- **类加载器维度**：同一个 `InitialContext` 在不同 webapp 的线程里 `lookup("java:comp/env/...")`，解析到的是各自应用的树。
- **线程维度**：请求线程在进入应用时由 `StandardContext` 调 `ContextBind.bindThread(...)` 完成绑定，所以 servlet 里直接 `new InitialContext().lookup(...)` 能拿到东西；**自己 `new Thread()` 起的线程没有这层绑定**，lookup 会抛 `NameNotFoundException`，要么把资源在启动时取好传进去，要么在新线程里显式绑一次（机制见 [memory](/docs/CS/Framework/Tomcat/memory.md) 的 bind/unbind 一节）。

## Declaring a Resource

### Resource Attributes

一个 `<Resource>` 的常用属性（`ContextResource` 与 `ResourceBase` 的字段）：

| 属性 | 默认 | 作用 |
| :-- | :-- | :-- |
| `name` | 必填 | 相对 `java:comp/env` 的名字，可带 `/` 分层 |
| `type` | 必填 | 期望拿到的类型，决定工厂与注入类型检查 |
| `auth` | `null` | `Container` 表示容器负责登录，`Application` 表示应用自己登录 |
| `scope` | `Shareable` | 资源能否在组件间共享 |
| `singleton` | `true` | 是否全应用复用同一个对象 |
| `closeMethod` | `null` | 容器在应用停止时调用的关闭方法名 |
| `factory` | 默认 | 覆盖默认的 JNDI 工厂类 |

`name` 里可以带 `/`，`createSubcontexts()` 会按段把中间层子上下文补齐——所以 `name="jdbc/app"` 会自动建出 `env/jdbc`。

### What Actually Gets Bound

这是整页最容易误解的一点：**绑进去的不是资源对象本身，而是一个 `Reference`**。

```java
// java/org/apache/catalina/core/NamingContextListener.java
Reference ref = lookForLookupRef(resource);
if (ref == null) {
    ref = new ResourceRef(resource.getType(), resource.getDescription(), resource.getScope(),
            resource.getAuth(), resource.getSingleton());
    Iterator<String> params = resource.listProperties();
    while (params.hasNext()) {
        String paramName = params.next();
        String paramValue = (String) resource.getProperty(paramName);
        ref.add(new StringRefAddr(paramName, paramValue));
    }
}
createSubcontexts(envCtx, resource.getName());
envCtx.bind(resource.getName(), ref);
```

`<Resource>` 上的自定义属性（`url`、`driverClassName`、`maxTotal` 之类）全被塞进 `Reference` 的 `StringRefAddr`，真正建对象发生在 **lookup 的那一刻**，由 `ResourceRef` 上的工厂（默认是 `org.apache.naming.factory.BeanFactory`，数据源走 DBCP 的工厂）反射 `type` 并调 setter 完成装配。三个直接后果：

- **配置写错在启动时不一定报**。`<Resource>` 的非法属性名可能到第一次 lookup 才炸，`BeanFactory` 抛 `NamingException` 才暴露。
- **`singleton=true` 才复用**。默认值就是 `true`，容器缓存住 lookup 出来的实例；设成 `false`，每次 lookup 都是新对象——数据源配成 `false` 的典型症状是「连接数越跑越多」。
- **`type` 与实际对象必须兼容**。工厂按 `type` 反射创建，`type` 写成接口而工厂造不出来时，报的是 `Cannot create resource instance` 之类的工厂异常，不是类型转换异常。

对 `javax.sql.DataSource` / `javax.sql.XADataSource` 且 `singleton=true` 的资源，`addResource` 还多做两件事：注册成 JMX MBean（名字由 `createObjectName()` 生成），以及**若对象实现了 `AutoCloseable` 且没配 `closeMethod`，自动补 `close`**——源码注释把这个改动标成了 Bug 63210 的修复，目的是让 DBCP2 的数据源在应用停止时被关掉。

### Lifecycle Hooks

绑进去的只是引用，但资源对象的生命周期仍被容器接管：

- 应用停止时，容器按 `closeMethod` 反射关掉单例资源（数据源靠上面那条自动补全）；
- `NamingResourcesImpl` 实现了 `PropertyChangeListener` 的通知源，运行期 `addResource` / `removeResource` 会触发 listener 的 `propertyChange`，把改动实时反映到命名树上（`@Resource` 在运行期新增资源不生效，但 lookup 能立刻看到）；
- 名字空间在 `CONFIGURE_STOP` 摘除，**早于** 连接池真正关闭——所以「停止过程中还有请求 lookup 数据源」这种时序问题，看到的是 `NameNotFoundException` 而不是「连接池已关」。

## ResourceLink

`<ResourceLink>` 是给全局资源开的一扇门，参数只有四个关键：`name`（应用侧名字）、`global`（全局名字）、`type`（类型，用于注入检查）、`factory`。

```java
// java/org/apache/catalina/core/NamingContextListener.java
Reference ref = new ResourceLinkRef(resourceLink.getType(), resourceLink.getGlobal(),
        resourceLink.getFactory(), null);
javax.naming.Context ctx = "UserTransaction".equals(resourceLink.getName()) ? compCtx : envCtx;
ctx.bind(resourceLink.getName(), ref);
ResourceLinkFactory.registerGlobalResourceAccess(getGlobalNamingContext(), resourceLink.getName(),
        resourceLink.getGlobal());
```

两个细节：

- **`UserTransaction` 是特例**，名字为它时绑到 `comp` 下，其余都进 `env`——这就是为什么 `java:comp/UserTransaction` 能查到而 `java:comp/env/UserTransaction` 查不到。
- **`type` 必须与全局资源的实际类型兼容**，否则 lookup 出来转型失败；`global` 名对不上时，报错发生在 lookup（`ResourceLinkFactory` 在全局上下文里找），而不是启动。

最典型的用法是 `conf/server.xml` 里的 `UserDatabase`（`GlobalNamingResources` 下的一个 `org.apache.catalina.UserDatabase` 资源），manager / host-manager 应用用自己的 `META-INF/context.xml` 里一条 `<ResourceLink global="UserDatabase" name="UserDatabase" type="org.apache.catalina.UserDatabase"/>` 接上。

## Environment Entries

`<Environment>` 是「配置常量」通道，和 `<Resource>` 的机制完全不同：它**绑的是真实对象**，不是 `Reference`。

```java
// java/org/apache/catalina/core/NamingContextListener.java
switch (type) {
    case "java.lang.String":
        value = env.getValue();
        break;
    case "java.lang.Byte":
        ...
```

支持的 `type` 覆盖 `String` / `Byte` / `Short` / `Integer` / `Long` / `Float` / `Double` / `Boolean` / `Character`；其他类型走 `constructEnvEntry()`，用 `Class.forName(type)` 再找 `(String)` 构造器（或单字符的 `(char)` 构造器）转换。转换失败只记 `naming.invalidEnvEntryValue`，**名字仍然绑着，但值是 `null`**——这类「配了却拿到 null」的现场，日志里一定有这一条。

`override` 属性控制 `web.xml` 能不能覆盖 `context.xml` 里的同名项，默认 `true`（允许覆盖）。部署描述符里的 `<env-entry>` 最终也汇到同一张 `NamingResources.envs` 表里，所以两处同名时，谁生效取决于 `override` 与描述符合并顺序，见 [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)。

## Injection

### How @Resource Resolves

`@Resource` 的注入由 `DefaultInstanceManager` 完成，注入用的上下文就是命名监听器持有的 `envCtx`：

```java
// java/org/apache/catalina/core/StandardContext.java
public InstanceManager createInstanceManager() {
    javax.naming.Context context = null;
    if (isUseNaming() && getNamingContextListener() != null) {
        context = getNamingContextListener().getEnvContext();
    }
    Map<String,Map<String,String>> injectionMap =
            buildInjectionMap(getIgnoreAnnotations() ? new NamingResourcesImpl() : getNamingResources());
    return new DefaultInstanceManager(context, injectionMap, this, this.getClass().getClassLoader());
}
```

注入的解析规则很简单，但两条分支必须记清：

```java
// java/org/apache/catalina/core/DefaultInstanceManager.java
String normalizedName = normalize(name);
if ((normalizedName != null) && (!normalizedName.isEmpty())) {
    lookedupResource = context.lookup(normalizedName);
} else {
    lookedupResource = context.lookup(clazz.getName() + "/" + field.getName());
}
```

```java
// java/org/apache/catalina/core/DefaultInstanceManager.java
private static String normalize(String jndiName) {
    if (jndiName != null && jndiName.startsWith("java:comp/env/")) {
        return jndiName.substring(14);
    }
    return jndiName;
}
```

- `@Resource(name = "java:comp/env/jdbc/app")` 与 `@Resource(name = "jdbc/app")` 等价，前缀会被裁掉——因为 lookup 的起点已经是 `env`。
- **不写 `name` 时，默认名是 `类的全限定名/字段名`**，几乎必然查不到。这是「注解写了但注入 null」最常见的原因，尤其是从 Spring 迁过来的代码（Spring 按类型注入，Tomcat 按名字查）。
- setter 注入要求方法符合 JavaBean setter 形状（`Introspection.isValidSetter`），否则直接 `IllegalArgumentException`。

注入发生在实例创建之后（`newInstance` 内部的 `processAnnotations`），也就是 servlet 的 `loadServlet()` 阶段；`@PostConstruct` 在这之后执行，所以 `@PostConstruct` 里可以安全使用注入进来的资源。时机细节见 [Servlet](/docs/CS/Framework/Tomcat/Servlet.md)。

### What Disables It

三个开关会让注入整体失效，症状都是「字段是 null、没有异常」：

| 开关 | 位置 | 后果 |
| :-- | :-- | :-- |
| `useNaming="false"` | `<Context>` | 不建命名上下文，`context` 为 null，`processAnnotations` 直接 return |
| `ignoreAnnotations="true"` | `<Context>` | 注入表用的是空的 `NamingResourcesImpl`，注解全部忽略 |
| 缺失 `<Resource>` 声明 | `web.xml` / `context.xml` | 注入表里没有这个名字，但 `lookup` 仍会执行并抛 `NamingException`——启动失败而不是 null |

第二行还有一个容易踩的细节：`ignoreAnnotations` 影响的不只是 `@Resource`，`@PostConstruct` / `@PreDestroy` 也会一起失效，因为它走的是同一套注解缓存。

## Common Pitfalls

1. `lookup("java:comp/env/jdbc/x")` 里的 `java:comp/env/` 在 `@Resource(name=...)` 中可省略，但在 `InitialContext` 里**不能省**；两种写法混用是最常见的 `NameNotFoundException`。
2. 把 `<Resource>` 配在 `server.xml` 的 `GlobalNamingResources` 里，应用没加 `<ResourceLink>`，直接 lookup 必然失败——全局资源不在应用树里。
3. `<ResourceLink>` 的 `global` 名字拼错，启动不报错，第一次 lookup 才炸。
4. `@Resource` 不写 `name`，默认名是 `类的全限定名/字段名`，永远查不到。
5. `type` 写成接口而工厂造不出来，报的是工厂异常（`Cannot create resource instance`），不是 `ClassCastException`。
6. `singleton="false"` 配在数据源上，每次 lookup 新建一个池，表现为连接数持续增长、数据库连接打满。
7. `closeMethod` 没配、资源又没实现 `AutoCloseable`，应用停止时资源不释放；DBCP2 之外的数据源实现要显式配。
8. 自己起的线程里 lookup 抛 `NameNotFoundException`：线程没有绑定命名上下文，请求线程才有。
9. 在 `ServletContextListener` 之外的早期初始化里 lookup，撞上 `CONFIGURE_START` 还没跑完的窗口。
10. `useNaming="false"` 或 `ignoreAnnotations="true"` 之后 `@Resource` 静默变 null，日志里没有线索。
11. `<Environment>` 的 `type` 写了个没有 `(String)` 构造器的类，值被绑成 `null`，只有 `naming.invalidEnvEntryValue` 一条 error。
12. `override="false"` 时 `web.xml` 的 `<env-entry>` 覆盖不了 `context.xml`，最终值取决于合并顺序而不是「后写的赢」。
13. 期望 `java:comp/UserTransaction` 与 `java:comp/env/UserTransaction` 等价——只有前者存在，这是 `addResourceLink` 里的硬编码特例。
14. 资源名大小写敏感，`jdbc/App` 与 `jdbc/app` 是两个名字；Windows 上的文件不敏感，JNDI 名字敏感，这点常被忽略。
15. 热部署后旧连接池没关：命名空间摘除不等于资源关闭，`closeMethod`/`AutoCloseable` 那条路径才是真正关的地方。

## Links

- [Servlet](/docs/CS/Framework/Tomcat/Servlet.md)：`@Resource` 注入发生在 `loadServlet()`，`@PostConstruct` 在注入之后
- [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)：`web.xml` / `context.xml` 的合并顺序与 `override` 语义
- [Container](/docs/CS/Framework/Tomcat/Container.md)：Context 的生命周期状态与 `CONFIGURE_START` 的位置
- [ClassLoader](/docs/CS/Framework/Tomcat/ClassLoader.md)：命名上下文为什么按类加载器隔离
- [memory](/docs/CS/Framework/Tomcat/memory.md)：`bind` / `unbind` 与线程、类加载器的绑定
- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)：子树枢纽与阅读路线

## References

- Tomcat 11 官方文档：JNDI Resources HOW-TO（`webapps/docs/jndi-resources-howto.xml`）
- Tomcat 11 官方文档：The Context Container（`<Resource>` / `<ResourceLink>` / `<Environment>` 属性表）
- Jakarta Platform, Enterprise Edition 规范 5.2.2：Application Component Environment Namespaces
- Jakarta Annotations 规范：`@Resource` 的默认名规则
- JNDI 规范：`Reference` / `Referenceable` 与 `ObjectFactory` 的解析过程

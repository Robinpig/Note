## Introduction

容器树里每个组件（`Server`、`Service`、`Engine`、`Host`、`Context`、`Wrapper`、`Pipeline`、`MapperListener`、`Realm`…）都实现同一个接口 `Lifecycle`，启停只有 `init` / `start` / `stop` / `destroy` 四个动作。这四个动作的骨架写在 `LifecycleBase` 里，子类只填 `initInternal` / `startInternal` / `stopInternal` / `destroyInternal`。

本篇讲的是**规则**：哪些状态迁移合法、失败之后状态怎么落、事件什么时候发、谁注册成谁的监听器。启动这条路径上「谁先谁后」——Bootstrap 反射、Digester 解析 server.xml、Catalina 调 `Server.start()`——在 [Start](/docs/CS/Framework/Tomcat/Start.md?id=lifecycle) 里，状态迁移图也在那里，这里不重复画。

一句话概括这层的价值：**读懂了它，任何组件的启动代码都只剩「先起谁、后起谁」这一个问题**。

## Twelve states, three available ones

`LifecycleState` 有 12 个枚举值，每个值携带一个事件名（`NEW` 与 `FAILED` 是 `null`，因此不发事件）：

| 状态 | 携带事件 | `isAvailable()` | 谁推进到它 |
| :-- | :-- | :-- | :-- |
| `NEW` | 无 | false | 构造时 |
| `INITIALIZING` | `before_init` | false | 模板 `init()` |
| `INITIALIZED` | `after_init` | false | 模板 `init()` |
| `STARTING_PREP` | `before_start` | false | 模板 `start()` |
| `STARTING` | `start` | **true** | 子类 `startInternal()` |
| `STARTED` | `after_start` | **true** | 模板 `start()` |
| `STOPPING_PREP` | `before_stop` | **true** | 模板 `stop()` |
| `STOPPING` | `stop` | false | 子类 `stopInternal()` |
| `STOPPED` | `after_stop` | false | 模板 `stop()` |
| `DESTROYING` | `before_destroy` | false | 模板 `destroy()` |
| `DESTROYED` | `after_destroy` | false | 模板 `destroy()` |
| `FAILED` | 无 | false | 任意一步失败 |

`isAvailable()` 只有三个状态为真，且 `STOPPING_PREP` 也在其中——这不是笔误，而是为了让「已经开始停、但还没停完」的组件仍然能把手上正在处理的请求走完。

它被真正用来做判断的地方不多，但都很关键：

- `ContainerBase` 换 `Cluster` / `Realm` 时，先用 `getState().isAvailable()` 判断要不要先把旧的停掉、把新的起来；
- `AsyncContextImpl` 用它判断容器是否还活着，容器已停时 `dispatch()` 的行为随之改变；
- `SingleSignOn` 在跨应用传递会话前，检查对方 `Manager` 的 `Context` 是否还可用。

<div style="text-align: center;">

![12 个状态与四条合法边](./img/lifecycle-legal-edges.svg)

</div>

<p style="text-align: center;">图 1. 12 个状态与四条合法边：左侧是模板自己推进的主链与绿色的「可用」三态，右侧三块分别是子类可用的迁移白名单、FAILED 的两条来路、以及模板与子类的分工。</p>

## Legal edges for subclasses

模板自己改状态时不校验（`setStateInternal(..., false)`），子类通过 `setState(...)` 改状态时要过白名单。这段判断是整层最硬的规则：

```java
// java/org/apache/catalina/util/LifecycleBase.java
if (!(state == LifecycleState.FAILED ||
        (this.state == LifecycleState.STARTING_PREP && state == LifecycleState.STARTING) ||
        (this.state == LifecycleState.STOPPING_PREP && state == LifecycleState.STOPPING) ||
        (this.state == LifecycleState.FAILED && state == LifecycleState.STOPPING))) {
    // No other transition permitted
    invalidTransition(state.name());
}
```

也就是说子类只能做四件事：上报失败、把 `STARTING_PREP` 推进到 `STARTING`、把 `STOPPING_PREP` 推进到 `STOPPING`、从 `FAILED` 走到 `STOPPING`。任何别的迁移都抛 `LifecycleException`（`lifecycleBase.invalidTransition`），消息里带事件名、组件描述和当前状态。

这条规则解释了初学 Tomcat 源码时最常见的困惑：**为什么 `startInternal()` 第一行总要 `setState(LifecycleState.STARTING)`**。不写，模板在 `startInternal()` 返回后会检查状态不是 `STARTING`，直接判 `invalidTransition`——组件的启动逻辑明明跑完了，却因为漏了这一行被当成 bug。

`CONFIGURE_START_EVENT` / `CONFIGURE_STOP_EVENT` 不在这张表里，因为它们不是状态，只是**挂载点**：`StandardContext.startInternal()` 中途用 `fireLifecycleEvent(CONFIGURE_START_EVENT, null)` 广播一次，状态仍是 `STARTING`。

## The four templates

### init

`init()` 只允许从 `NEW` 进入，失败即 `FAILED`：

```java
// java/org/apache/catalina/util/LifecycleBase.java
@Override
public final synchronized void init() throws LifecycleException {
    if (!state.equals(LifecycleState.NEW)) {
        invalidTransition(BEFORE_INIT_EVENT);
    }

    try {
        setStateInternal(LifecycleState.INITIALIZING, null, false);
        initInternal();
        setStateInternal(LifecycleState.INITIALIZED, null, false);
    } catch (Throwable t) {
        handleSubClassException(t, "lifecycleBase.initFail", toString());
    }
}
```

### start

`start()` 前面有三道守卫，后面有两套失败处理：

| 进入时的状态 | 守卫动作 |
| :-- | :-- |
| `STARTING_PREP` / `STARTING` / `STARTED` | 记一条日志就返回，不重复启动 |
| `NEW` | 先自动 `init()` |
| `FAILED` | 先 `stop()` 把上一轮的残局清掉，再继续启动 |
| `INITIALIZED` / `STOPPED` | 正常进入 |
| 其它 | `invalidTransition(BEFORE_START_EVENT)` |

`startInternal()` 返回之后，模板检查状态：

```java
// java/org/apache/catalina/util/LifecycleBase.java
if (state.equals(LifecycleState.FAILED)) {
    // This is a 'controlled' failure. The component put itself into the
    // FAILED state so call stop() to complete the clean-up.
    stop();
} else if (!state.equals(LifecycleState.STARTING)) {
    invalidTransition(AFTER_START_EVENT);
} else {
    setStateInternal(LifecycleState.STARTED, null, false);
}
```

### stop

`stop()` 的守卫里有两处特判，读代码时很容易漏：

```java
// java/org/apache/catalina/util/LifecycleBase.java
if (state.equals(LifecycleState.INITIALIZED)) {
    return;
}

if (state.equals(LifecycleState.NEW)) {
    state = LifecycleState.STOPPED;
    return;
}
```

- `INITIALIZED` 直接返回：没启动过的东西没什么可停，也**不会**退回到 `NEW`；
- `NEW` 直接把状态写成 `STOPPED`：**不发任何事件、不调 `stopInternal()`**，这是给「启动失败、子组件还没起全」的场景准备的——父容器挨个叫 `stop()` 时，没起过的子组件必须能安全应答。

`FAILED` 的收场也单独处理过：

```java
// java/org/apache/catalina/util/LifecycleBase.java
if (state.equals(LifecycleState.FAILED)) {
    // Don't transition to STOPPING_PREP as that would briefly mark the
    // component as available but do ensure the BEFORE_STOP_EVENT is
    // fired
    fireLifecycleEvent(BEFORE_STOP_EVENT, null);
} else {
    setStateInternal(LifecycleState.STOPPING_PREP, null, false);
}
```

注释说得很直白：如果先转到 `STOPPING_PREP`，组件会在那一瞬间「变成可用」，而它其实是坏的。所以这里绕过状态、只补发事件。

### destroy

`destroy()` 允许从 `STOPPED` / `FAILED` / `NEW` / `INITIALIZED` 进入；如果进来时是 `FAILED`，会先尝试 `stop()`（失败只记日志，仍然继续销毁）。`stop()` 的 `finally` 块里还有一条针对 `Lifecycle.SingleUse` 的收尾：先把状态写成 `STOPPED`，再调 `destroy()`，让一次性组件在一次 `stop()` 里走完整个生命周期。

顺带纠正一个流传的说法：`Lifecycle.SingleUse` 在 11 的源码树里**没有任何实现类**，只有 `LifecycleBase` 里那两处 `instanceof` 判断。它是个还在、但已无人使用的历史钩子。

## Two kinds of failure

`FAILED` 有两条完全不同的来路，区分它们才能判断「为什么服务还活着」。

**uncontrolled**：子类抛异常，模板兜住：

```java
// java/org/apache/catalina/util/LifecycleBase.java
private void handleSubClassException(Throwable t, String key, Object... args) throws LifecycleException {
    setStateInternal(LifecycleState.FAILED, null, false);
    ExceptionUtils.handleThrowable(t);
    if (getThrowOnFailure()) {
        if (!(t instanceof LifecycleException)) {
            t = new LifecycleException(sm.getString(key, args), t);
        }
        throw (LifecycleException) t;
    } else {
        log.error(sm.getString(key, args), t);
    }
}
```

`throwOnFailure` 默认 `true`，但 `Connector` 在构造时按系统属性改写了它：

```java
// java/org/apache/catalina/connector/Connector.java
// Default for Connector depends on this system property
setThrowOnFailure(Boolean.getBoolean("org.apache.catalina.startup.EXIT_ON_INIT_FAILURE"));
```

属性默认 `false`，于是 **connector 初始化失败不会让整个 Server 挂掉**：状态落 `FAILED`、日志里一条 error，而 `StandardService.startInternal()` 里有明确的跳过逻辑（源码注释就写着 `If it has already failed, don't try and start it`）。这就是「8080 被占用，Tomcat 却报告启动成功、只是没监听」的完整链路。想让它直接退出，加 `-Dorg.apache.catalina.startup.EXIT_ON_INIT_FAILURE=true`。

**controlled**：子类自己 `setState(LifecycleState.FAILED)`。此时没有异常，模板在 `startInternal()` 返回后发现状态是 `FAILED`，主动调 `stop()` 清理，**父容器继续启动其它兄弟**。`StandardHost` 部署单个应用失败却不影响其它应用，用的就是这条路。

> [!TIP]
> 判断一个组件「到底起没起」，看状态而不是看日志：`FAILED` 的组件对 Mapper 来说不存在，于是表现为 404；只有异常冒到 `Server.start()` 才会整体退出。

## Events and listeners

`fireLifecycleEvent()` 只是同步遍历自己身上的监听器列表：

```java
// java/org/apache/catalina/util/LifecycleBase.java
protected void fireLifecycleEvent(String type, Object data) {
    LifecycleEvent event = new LifecycleEvent(this, type, data);
    for (LifecycleListener listener : lifecycleListeners) {
        listener.lifecycleEvent(event);
    }
}
```

监听器容器是 `CopyOnWriteArrayList`——注册发生在启动期、遍历发生在启停期，这个组合刚好避开并发修改。**事件不会向父容器冒泡**：谁关心子组件，谁就得自己 `addLifecycleListener` 上去。

<div style="text-align: center;">

![事件不冒泡与 Context 启停的事件序](./img/lifecycle-listeners.svg)

</div>

<p style="text-align: center;">图 2. 事件不冒泡与 Context 启停的事件序：左侧三组是源码里真实的注册关系，右侧时间轴标出每个事件对应的状态迁移与干活的人，两个 configure 事件不改状态。</p>

真实的三组接线：

1. `StandardEngine.startInternal()` 里对 `host` 与 `context` 分别 `addLifecycleListener(this)`——Engine 关心的不是自己的状态，而是子容器什么时候起停；
2. `HostConfig` 在部署每个应用时 `context.addLifecycleListener(contextConfig)`——这就是「解析 web.xml」发生在 `startInternal()` 中间的原因；
3. `StandardServer` 把 `NamingContextListener` 挂在自己身上，JNDI 上下文的建与拆跟着 Server 的启停走。

`ContextConfig` 只认四个事件，这是一个很实用的定位表：

| 事件 | `ContextConfig` 的动作 |
| :-- | :-- |
| `BEFORE_START_EVENT` | `beforeStart()`：固化 docBase、准备 work 目录 |
| `CONFIGURE_START_EVENT` | `configureStart()`：解析 web.xml 与 fragment、建 Wrapper、装配 filter 与 Valve |
| `AFTER_START_EVENT` | 收尾（日志、`WebappServiceLoader` 相关的检查） |
| `CONFIGURE_STOP_EVENT` | `configureStop()`：反向清理 |

## Writing your own component

给自定义组件写启停，只需四步，任何一步写错都会以 `LifecycleException` 的形式暴露：

```java
public class DemoComponent extends LifecycleMBeanBase {

    @Override
    protected void initInternal() throws LifecycleException {
        super.initInternal();
        // 申请资源，但不要在这里启动线程
    }

    @Override
    protected void startInternal() throws LifecycleException {
        setState(LifecycleState.STARTING);
        // 启动线程、注册监听
    }

    @Override
    protected void stopInternal() throws LifecycleException {
        setState(LifecycleState.STOPPING);
        // 停线程、解注册
    }

    @Override
    protected void destroyInternal() throws LifecycleException {
        // 释放 initInternal 申请的资源
        super.destroyInternal();
    }
}
```

三条硬约束：

- `startInternal()` / `stopInternal()` 的第一行必须是 `setState(STARTING)` / `setState(STOPPING)`，否则模板判非法迁移；
- 想让「自己失败、兄弟继续」，就 `setState(FAILED)` 后正常返回；想让「整棵树都别起」，就抛异常；
- 不要重写 `init` / `start` / `stop` / `destroy`——它们是 `final`，想插逻辑只能挂 `LifecycleListener`。

## Common Pitfalls

| 现象 | 根因 | 定位 |
| :-- | :-- | :-- |
| 自定义组件启动时报 `invalidTransition` | `startInternal()` 里漏了 `setState(STARTING)` | `java/org/apache/catalina/util/LifecycleBase.java` |
| 端口被占但 Tomcat 报启动成功 | `Connector` 的 `throwOnFailure` 默认 false，失败只落 FAILED 并记日志 | `java/org/apache/catalina/connector/Connector.java` |
| 重复调 `start()` 没有任何日志 | 处于 `STARTING_PREP`/`STARTING`/`STARTED` 时静默返回（debug 级别才有输出） | `LifecycleBase.start()` |
| 应用启动失败但其它应用正常 | controlled failure：`startInternal` 里自己置 FAILED，模板调 `stop()` 清理 | `LifecycleBase.start()` |
| 监听器收不到 `NEW` 与 `FAILED` | 两个状态没有对应事件 | `LifecycleState` |
| 给子组件加了监听器却收不到事件 | 事件不冒泡，父容器必须自己注册到子组件 | `LifecycleBase.fireLifecycleEvent()` |
| 在 `initInternal()` 里起了线程 | `init` 只保证 `NEW → INITIALIZED`，此时组件尚不可用 | `LifecycleState.isAvailable()` |
| `stop()` 之后立刻 `start()` 失序 | `STOPPED` 可以再 `start()`，但 `INITIALIZED` 的 `stop()` 直接返回、不会变成 `STOPPED` | `LifecycleBase.stop()` |

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Start](/docs/CS/Framework/Tomcat/Start.md)
- [Container](/docs/CS/Framework/Tomcat/Container.md)
- [Valve](/docs/CS/Framework/Tomcat/Valve.md)
- [Deployment](/docs/CS/Framework/Tomcat/Deployment.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)

## References

1. [Tomcat 11.0 API: Lifecycle](https://tomcat.apache.org/tomcat-11.0-doc/api/org/apache/catalina/Lifecycle.html)
2. [Tomcat 11.0 API: LifecycleBase](https://tomcat.apache.org/tomcat-11.0-doc/api/org/apache/catalina/util/LifecycleBase.html)
3. [Tomcat 11.0 API: LifecycleState](https://tomcat.apache.org/tomcat-11.0-doc/api/org/apache/catalina/LifecycleState.html)

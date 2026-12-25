# Feign Proxy: ReflectiveFeign and Dynamic Proxy

## Introduction

代理生成是把「接口 + MethodMetadata」变成一个对象的地方：调用它的任意方法，实际都会走进 `InvocationHandler`，再按 `Method → MethodHandler` 映射分派。核心是 `ReflectiveFeign<C>.newInstance`——13.x 相比旧版多了请求上下文泛型 `C`、桥接方法解析、默认方法绑定和 `TargetSpecificationVerifier` 校验。

> 版本基线：feign 13.17。片段取自 `core/src/main/java/feign/ReflectiveFeign.java`、`InvocationHandlerFactory.java`。

三个易错点：

- **`newInstance` 有两个重载**：无上下文版本只是 `newInstance(target, defaultContextSupplier.newContext())` 的包装；同步 `Feign.Builder` 传的 supplier 是 `() -> null`，异步 `AsyncFeign` 才构造真实上下文。
- **equals / hashCode / toString 不走远程调用**：13.x 在 `FeignInvocationHandler.invoke` 里显式按方法名拦截，而不是像旧笔记那样笼统判断「dispatch 里没有就抛异常」。
- **桥接方法被单独解析**：泛型接口编译产生的 bridge method 会在 `ParseHandlersByName.apply` 里通过签名匹配找到它桥接的真实方法，复用同一个 Handler——这是旧版没有的能力。

<div style="text-align: center;">

![OpenFeign 13.17 ReflectiveFeign 动态代理生成](img/feign-proxy-generation.svg)

</div>

<p style="text-align: center;">图 1. ReflectiveFeign 生成代理的四步：校验 Target → 解析 MethodHandler → 处理特殊方法 → 安装 FeignInvocationHandler。</p>

## newInstance: Assemble the Proxy

```java
public <T> T newInstance(Target<T> target) {
  return newInstance(target, defaultContextSupplier.newContext());
}

@SuppressWarnings("unchecked")
public <T> T newInstance(Target<T> target, C requestContext) {
  TargetSpecificationVerifier.verify(target);

  Map<Method, MethodHandler> methodToHandler =
      targetToHandlersByName.apply(target, requestContext);
  InvocationHandler handler = factory.create(target, methodToHandler);
  T proxy =
      (T)
          Proxy.newProxyInstance(
              target.type().getClassLoader(), new Class<?>[] {target.type()}, handler);

  for (MethodHandler methodHandler : methodToHandler.values()) {
    if (methodHandler instanceof DefaultMethodHandler) {
      ((DefaultMethodHandler) methodHandler).bindTo(proxy);
    }
  }

  return proxy;
}
```

关键三步：

1. `TargetSpecificationVerifier.verify` 校验目标必须是接口，且 `CompletableFuture` 返回类型要满足约束（裸 `CompletableFuture`、泛型参数不能是通配符）。
2. `ParseHandlersByName.apply` 用 Contract 解析出的 `MethodMetadata` 构造 `Method → MethodHandler` 映射。
3. `Proxy.newProxyInstance` 生成 JDK 动态代理，`InvocationHandlerFactory.create` 默认产出 `FeignInvocationHandler`。

`TargetSpecificationVerifier` 的异步约束片段：

```java
public static <T> void verify(Target<T> target) {
  Class<T> type = target.type();
  if (!type.isInterface()) {
    throw new IllegalArgumentException("Type must be an interface: " + type);
  }
  for (final Method m : type.getMethods()) {
    final Class<?> retType = m.getReturnType();
    if (!CompletableFuture.class.isAssignableFrom(retType)) {
      continue; // synchronous case
    }
    if (retType != CompletableFuture.class) {
      throw new IllegalArgumentException(
          "Method return type is not CompleteableFuture: " + getFullMethodName(type, retType, m));
    }
    // ... 泛型参数必须是 ParameterizedType 且不能是 WildcardType
  }
}
```

## ParseHandlersByName: Method to Handler Mapping

`ParseHandlersByName.apply` 做三件事：把 Contract 的元数据转成 Handler、补默认方法、补桥接方法：

```java
public Map<Method, MethodHandler> apply(Target target, C requestContext) {
  final Map<Method, MethodHandler> result = new LinkedHashMap<>();

  final List<MethodMetadata> metadataList = contract.parseAndValidateMetadata(target.type());
  for (MethodMetadata md : metadataList) {
    final Method method = md.method();
    if (method.getDeclaringClass() == Object.class) {
      continue;
    }
    final MethodHandler handler = createMethodHandler(target, md, requestContext);
    result.put(method, handler);
  }

  for (Method method : target.type().getMethods()) {
    if (Util.isDefault(method)) {
      final MethodHandler handler = new DefaultMethodHandler(method);
      result.put(method, handler);
    }
  }

  for (Method method : target.type().getMethods()) {
    if (!method.isBridge()) {
      continue;
    }
    Method bridged = resolveBridgedMethod(method);
    MethodHandler handler = result.get(bridged);
    if (handler != null) {
      result.put(method, handler);
    }
  }
  return result;
}

private MethodHandler createMethodHandler(
    final Target<?> target, final MethodMetadata md, final C requestContext) {
  if (md.isIgnored()) {
    return args -> {
      throw new IllegalStateException(md.configKey() + " is not a method handled by feign");
    };
  }
  return factory.create(target, md, requestContext);
}
```

注意 13.x 与旧版的一个结构差异：旧版 `ReflectiveFeign.apply` 自己在循环里判断 form/body 选哪种 `BuildTemplate`；13.x 把这件事移到了 `RequestTemplateFactoryResolver.resolve`（见 [Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)），Handler 工厂只管调 `factory.create(target, md, requestContext)`，默认即 `SynchronousMethodHandler.Factory`。

`resolveBridgedMethod` 通过「方法名相同、参数逐个可赋值、返回类型兼容」在 `getDeclaredMethods()` 里找桥接目标：

```java
static Method resolveBridgedMethod(Method bridgeMethod) {
  Method matched = null;
  Class<?>[] bridgeParams = bridgeMethod.getParameterTypes();
  for (Method candidate : bridgeMethod.getDeclaringClass().getDeclaredMethods()) {
    if (candidate.isBridge()
        || candidate.isSynthetic()
        || !candidate.getName().equals(bridgeMethod.getName())
        || candidate.getParameterCount() != bridgeParams.length) {
      continue;
    }
    Class<?>[] candidateParams = candidate.getParameterTypes();
    boolean paramsMatch = true;
    for (int i = 0; i < bridgeParams.length; i++) {
      if (!bridgeParams[i].isAssignableFrom(candidateParams[i])) {
        paramsMatch = false;
        break;
      }
    }
    if (!paramsMatch) {
      continue;
    }
    // ... 返回类型兼容 + isMoreSpecific 取最 Specific 的候选
  }
  return matched != null ? matched : bridgeMethod;
}
```

## FeignInvocationHandler: the Dispatcher

`InvocationHandlerFactory` 默认实现产出 `FeignInvocationHandler`。它持有一张 `Map<Method, MethodHandler> dispatch`，`invoke` 时按方法分派：

```java
@Override
public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
  if ("equals".equals(method.getName())) {
    try {
      Object otherHandler =
          args.length > 0 && args[0] != null ? Proxy.getInvocationHandler(args[0]) : null;
      return equals(otherHandler);
    } catch (IllegalArgumentException e) {
      return false;
    }
  } else if ("hashCode".equals(method.getName())) {
    return hashCode();
  } else if ("toString".equals(method.getName())) {
    return toString();
  } else if (!dispatch.containsKey(method)) {
    throw new UnsupportedOperationException(
        String.format("Method \"%s\" should not be called", method.getName()));
  }
  return dispatch.get(method).invoke(args);
}
```

`equals` 比较的是两个代理的 `target` 是否相等（`target.equals(other.target)`），`hashCode` / `toString` 直接委托给 `target`——所以这些方法**不会发 HTTP 请求**。`InvocationHandlerFactory.Default` 已被 `@Deprecated`，改为独立的 `DefaultInvocationHandlerFactory`：

```java
public interface InvocationHandlerFactory {

  InvocationHandler create(Target target, Map<Method, MethodHandler> dispatch);

  interface MethodHandler {
    Object invoke(Object[] argv) throws Throwable;
    interface Factory<C> {
      MethodHandler create(Target<?> target, MethodMetadata md, C requestContext);
    }
  }

  /** @deprecated use {@link DefaultInvocationHandlerFactory} instead. */
  @Deprecated
  static final class Default extends DefaultInvocationHandlerFactory {}
}
```

## Target

`Target` 代表「接口绑定到哪个 URL」。最常用的是 `HardCodedTarget<T>`（type + name + url），`target.apply(template)` 把可变模板固化成不可变 `Request`。Spring Cloud 侧还有 `PropertyBasedTarget` / `RefreshableHardCodedTarget`（见 [SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)）。

## Links

- [Feign (枢纽)](/docs/CS/Framework/Spring_Cloud/Feign.md)
- [Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md)
- [Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)
- [SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)
- [Proxy Pattern](/docs/CS/DesignPatterns/ProxyPattern.md)

## References

- [ReflectiveFeign.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/ReflectiveFeign.java)
- [InvocationHandlerFactory.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/InvocationHandlerFactory.java)
- [Feign.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/Feign.java)

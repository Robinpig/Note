# Feign Contract: Annotations to MethodMetadata

## Introduction

Contract 是 Feign 的**注解方言层**：它决定「接口上哪些注解合法、每个注解怎样改写请求模板」。核心库只认 Feign 原生注解（`DefaultContract`），Spring Cloud 通过 `SpringMvcContract` 换成 Spring MVC 语义（`@RequestMapping` / `@RequestParam` / `@PathVariable` …）。这一层不发出任何请求，只把接口方法**解析**成 `MethodMetadata`，供后续代理生成使用。

> 版本基线：feign 13.17 + spring-cloud-openfeign 5.1.1。片段取自 `core/src/main/java/feign/Contract.java`、`DeclarativeContract.java` 与 `spring-cloud-openfeign-core/.../support/SpringMvcContract.java`。

两个易错点：

- **`BaseContract` 没有被删，而是变成了 `Contract` 的内部类**：13.x 里它是 `Contract.BaseContract`，`SpringMvcContract extends Contract.BaseContract`（不是旧笔记里的顶层 `feign.BaseContract`）。
- **`DeclarativeContract` 是另一条支线**：它继承 `BaseContract`，用「注解处理器注册表」模式实现解析，是给新方言用的；Spring MVC 方言 `SpringMvcContract` 反而没走它，而是自己用 `annotatedArgumentProcessors` map。

<div style="text-align: center;">

![OpenFeign 13.17 Contract 注解到 MethodMetadata](img/feign-contract-pipeline.svg)

</div>

<p style="text-align: center;">图 1. Contract 解析管线：三套方言把接口注解翻译成 MethodMetadata 的各个槽位，供后续 Proxy 与 Invocation 消费。</p>

## BaseContract: the Skeleton

`Contract` 接口只有一个方法——把目标接口解析成元数据列表：

```java
public interface Contract {
  List<MethodMetadata> parseAndValidateMetadata(Class<?> targetType);
}
```

`BaseContract.parseAndValidateMetadata(Class<?>)` 先做合法性断言，再遍历所有方法，按 `configKey` 去重（子类覆盖父类时按返回类型选更Specific 的那个）：

```java
public List<MethodMetadata> parseAndValidateMetadata(Class<?> targetType) {
  checkState(
      targetType.getTypeParameters().length == 0,
      "Parameterized types unsupported: %s", targetType.getSimpleName());
  checkState(
      targetType.getInterfaces().length <= 1,
      "Only single inheritance supported: %s", targetType.getSimpleName());
  final Map<String, MethodMetadata> result = new LinkedHashMap<String, MethodMetadata>();
  for (final Method method : targetType.getMethods()) {
    if (method.getDeclaringClass() == Object.class
        || (method.getModifiers() & Modifier.STATIC) != 0
        || Util.isDefault(method)
        || method.isAnnotationPresent(FeignIgnore.class)
        || method.isSynthetic()
        || method.isBridge()) {
      continue;
    }
    final MethodMetadata metadata = parseAndValidateMetadata(targetType, method);
    if (result.containsKey(metadata.configKey())) {
      MethodMetadata existingMetadata = result.get(metadata.configKey());
      Type existingReturnType = existingMetadata.returnType();
      Type overridingReturnType = metadata.returnType();
      Type resolvedType = Types.resolveReturnType(existingReturnType, overridingReturnType);
      if (resolvedType.equals(overridingReturnType)) {
        result.put(metadata.configKey(), metadata);
      }
      continue;
    }
    result.put(metadata.configKey(), metadata);
  }
  return new ArrayList<>(result.values());
}
```

真正的单方法解析 `parseAndValidateMetadata(Class, Method)` 负责收集返回类型、`configKey`、类/方法注解，以及区分 **HTTP 注解参数 / URI 参数 / Body 参数**：

```java
protected MethodMetadata parseAndValidateMetadata(Class<?> targetType, Method method) {
  final MethodMetadata data = new MethodMetadata();
  data.targetType(targetType);
  data.method(method);
  data.returnType(Types.resolve(targetType, targetType, method.getGenericReturnType()));
  data.configKey(Feign.configKey(targetType, method));
  if (AlwaysEncodeBodyContract.class.isAssignableFrom(this.getClass())) {
    data.alwaysEncodeBody(true);
  }

  if (targetType.getInterfaces().length == 1) {
    processAnnotationOnClass(data, targetType.getInterfaces()[0]);
  }
  processAnnotationOnClass(data, targetType);

  for (final Annotation methodAnnotation : method.getAnnotations()) {
    processAnnotationOnMethod(data, methodAnnotation, method);
  }
  if (data.isIgnored()) {
    return data;
  }
  checkState(
      data.template().method() != null,
      "Method %s not annotated with HTTP method type (ex. GET, POST)%s",
      data.configKey(), data.warnings());
  // ... 参数循环：isHttpAnnotation → ignoreParameter；URI → urlIndex；
  //     其余非 Request.Options 参数 → bodyIndex + bodyType
}
```

参数循环的核心判定：被 HTTP 注解消费的参数调用 `data.ignoreParamater(i)`（注意 Feign 源码里这个单词拼错了，是 `ignoreParamater`）；类型为 `URI` 的设为 `urlIndex`；既没被注解、又不是 `Request.Options` 的，才被当作 Body（`bodyIndex`）。13.x 还额外忽略了 Kotlin 协程的 `Continuation` 参数。

## DeclarativeContract: Annotation-Processor Registry

`DeclarativeContract` 把三个 `processAnnotationOn*` 钩子做成**注册表**：子类在构造时 `registerClassAnnotation` / `registerMethodAnnotation` / `registerParameterAnnotation`，解析时按注解类型找处理器。它会对未被消费的注解累加 warning，而不是静默忽略：

```java
public abstract class DeclarativeContract extends BaseContract {

  private final List<GuardedAnnotationProcessor> classAnnotationProcessors = new ArrayList<>();
  private final List<GuardedAnnotationProcessor> methodAnnotationProcessors = new ArrayList<>();
  private final Map<Class<Annotation>, ParameterAnnotationProcessor<Annotation>>
      parameterAnnotationProcessors = new HashMap<>();

  @Override
  protected final void processAnnotationOnMethod(
      MethodMetadata data, Annotation annotation, Method method) {
    List<GuardedAnnotationProcessor> processors =
        methodAnnotationProcessors.stream()
            .filter(processor -> processor.test(annotation))
            .collect(Collectors.toList());
    if (!processors.isEmpty()) {
      processors.forEach(processor -> processor.process(annotation, data));
    } else {
      data.addWarning(
          String.format(
              "Method %s has an annotation %s that is not used by contract %s",
              method.getName(), annotation.annotationType().getSimpleName(),
              getClass().getSimpleName()));
    }
  }
}
```

## SpringMvcContract: the Spring Dialect

`SpringMvcContract` 是 Spring Cloud 提供的默认方言。它不走 `DeclarativeContract` 注册表，而是自己持有一个 `annotatedArgumentProcessors` map（由 `getDefaultAnnotatedArgumentsProcessors()` 加自定义 processor 组成）——`@RequestParam` / `@PathVariable` / `@RequestHeader` 各对应一个 `AnnotatedParameterProcessor`。

方法级解析把 `@RequestMapping` 翻译成 `RequestTemplate` 的 method / path / produces / consumes / headers / params：

```java
@Override
protected void processAnnotationOnMethod(
    MethodMetadata data, Annotation methodAnnotation, Method method) {
  if (!(methodAnnotation instanceof RequestMapping)
      && !methodAnnotation.annotationType().isAnnotationPresent(RequestMapping.class)) {
    return;
  }
  RequestMapping methodMapping = findMergedAnnotation(method, RequestMapping.class);
  RequestMethod[] methods = methodMapping.method();
  if (methods.length == 0) {
    methods = new RequestMethod[] { RequestMethod.GET };
  }
  checkOne(method, methods, "method");
  data.template().method(Request.HttpMethod.valueOf(methods[0].name()));

  checkAtMostOne(method, methodMapping.value(), "value");
  if (methodMapping.value().length > 0) {
    String pathValue = emptyToNull(methodMapping.value()[0]);
    if (pathValue != null) {
      pathValue = resolve(pathValue);
      // ...
      data.template().uri(pathValue, true);
    }
  }
  parseProduces(data, methodMapping);
  parseConsumes(data, methodMapping);
  parseHeaders(data, methodMapping);
  parseParams(data, methodMapping);
  data.indexToExpander(new LinkedHashMap<>());
}
```

参数级解析里值得注意的是 `Pageable` 特判——未显式声明 `@QueryMap` 时，`Pageable` 参数会被自动当成 QueryMap；随后按注解类型找 processor，并对 `@AliasFor` 做合成、对缺失的 `value()` 回退到参数名：

```java
@Override
protected boolean processAnnotationsOnParameter(
    MethodMetadata data, Annotation[] annotations, int paramIndex) {
  boolean isHttpAnnotation = false;

  if (isPageable(data.method().getParameterTypes()[paramIndex])) {
    if (!queryMapParamPresent(data)) {
      data.queryMapIndex(paramIndex);
      return false;
    }
  }

  AnnotatedParameterProcessor.AnnotatedParameterContext context =
      new SimpleAnnotatedParameterContext(data, paramIndex);
  Method method = processedMethods.get(data.configKey());
  for (Annotation parameterAnnotation : annotations) {
    AnnotatedParameterProcessor processor =
        annotatedArgumentProcessors.get(parameterAnnotation.annotationType());
    if (processor != null) {
      processParameterAnnotation =
          synthesizeWithMethodParameterNameAsFallbackValue(
              parameterAnnotation, method, paramIndex);
      isHttpAnnotation |= processor.processArgument(context, processParameterAnnotation, method);
    }
  }
  // ... HTTP 注解参数补 ConvertingExpander（基于 ConversionService）
  return isHttpAnnotation;
}
```

5.1.1 还新增了一条告警：`parseAndValidateMetadata` 里若发现 GET 方法带参数却完全没标注解，会打 warning 提示「运行时可能回退成 POST」——这是由 `BaseContract` 的 Body 参数逻辑导致的经典坑。

## MethodMetadata: the Parsed Product

`MethodMetadata` 是这一层的产物，关键槽位：

- `template`（`RequestTemplate`）：HTTP method / path / headers / query / body 模板
- `configKey`：方法身份
- `indexToName` / `indexToExpander` / `indexToExpanderClass`：参数下标到名称、展开器的映射
- `urlIndex` / `bodyIndex` / `bodyType` / `queryMapIndex` / `headerMapIndex` / `formParams`：参数分类
- `returnType` / `warnings`

后续 [Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md) 拿它生成 Method→Handler 映射，[Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md) 拿它按 `indexToName` 展开实参数、按 `returnType` 解码响应。

## Links

- [Feign (枢纽)](/docs/CS/Framework/Spring_Cloud/Feign.md)
- [Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md)
- [Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)
- [SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)
- [Spring MVC](/docs/CS/Framework/Spring/MVC.md)

## References

- [Contract.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/Contract.java)
- [DeclarativeContract.java @ 13.17](https://github.com/OpenFeign/feign/blob/13.17/core/src/main/java/feign/DeclarativeContract.java)
- [SpringMvcContract.java @ v5.1.1](https://github.com/spring-cloud/spring-cloud-openfeign/blob/v5.1.1/spring-cloud-openfeign-core/src/main/java/org/springframework/cloud/openfeign/support/SpringMvcContract.java)

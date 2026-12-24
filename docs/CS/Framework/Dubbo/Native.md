# Dubbo Native: GraalVM AOT Support

## Introduction

Dubbo 的 native 支持不是一个「开关」，而是一条**构建期流水线**：把一个构建期 Java 程序（`AotProcessor`）跑在你的工程里，提前把运行期需要动态生成的东西全部落成文件，再让 `native-image` 把它们编译进镜像。
运行期只剩一件事：识别自己是否在镜像里（`NativeDetector`），然后走不同的分支。

<div style="text-align: center;">

![GraalVM Native 的两段](./img/dubbo-native-pipeline.svg)

</div>

<p style="text-align: center;">图 1. 构建期造出源码与三份 json，运行期靠 NativeDetector 切分支。</p>

## Source Baseline

| 位置 | 内容 |
| :--- | :--- |
| `dubbo-plugin/dubbo-native` 的 `aot.api` | 13 个描述符与注册器接口：`TypeDescriber`、`JdkProxyDescriber`、`ResourcePatternDescriber`、三个 `*Registrar` |
| `dubbo-plugin/dubbo-native` 的 `aot.generate` | 13 个实现：扫描器、两个 writer、三个 metadata repository 与对应的 JSON writer |
| `dubbo-common` 的 `aot` 包 | 运行期唯一依赖：`NativeDetector` |
| 各模块里的 `if (NativeDetector.inNativeImage())` | 运行期分支点，散落在 `ExtensionLoader`、配置类、序列化检查器里 |

整个模块 `src/main` 下 26 个 Java 类，除 `NativeDetector` 之外没有一行运行期逻辑——`AotProcessor` 只有一个 `main`。

## Detection: One System Property

运行期判定只有一处，读的是 GraalVM 自己写的系统属性：

```java
public abstract class NativeDetector {

    /**
     * See https://github.com/oracle/graal/blob/master/sdk/src/org.graalvm.nativeimage/src/org/graalvm/nativeimage/ImageInfo.java
     */
    private static final boolean IMAGE_CODE =
            (SystemPropertyConfigUtils.getSystemProperty(GRAALVM_NATIVEIMAGE_IMAGECODE) != null);

    /**
     * Returns {@code true} if invoked in the context of image building or during image runtime, else {@code false}.
     */
    public static boolean inNativeImage() {
        return IMAGE_CODE;
    }
}
```

`IMAGE_CODE` 是 `static final`，在类初始化时算一次。这意味着镜像内没有任何办法「假装自己不是镜像」，也没有运行期开关可以覆盖它。

<div style="text-align: center;">

![四个动态点的替代方案](./img/dubbo-native-switches.svg)

</div>

<p style="text-align: center;">图 2. 四个动态点：JVM 靠运行期生成，native image 换成编译期产物。</p>

## Adaptive Extensions: Pre-generated $Adaptive Classes

JVM 上，`ExtensionLoader` 用 Javassist 现场生成 `Xxx$Adaptive` 字节码。native image 不允许运行期生成类，所以改成「先找同名类，找不到再退回生成」：

```java
private Class<?> createAdaptiveExtensionClass() {
    // Adaptive Classes' ClassLoader should be the same with Real SPI interface classes' ClassLoader
    ClassLoader classLoader = type.getClassLoader();
    try {
        if (NativeDetector.inNativeImage()) {
            return classLoader.loadClass(type.getName() + "$Adaptive");
        }
    } catch (Throwable ignore) {

    }
    String code = new AdaptiveClassCodeGenerator(type, cachedDefaultName).generate();
    org.apache.dubbo.common.compiler.Compiler compiler = extensionDirector
            .getExtensionLoader(org.apache.dubbo.common.compiler.Compiler.class)
            .getAdaptiveExtension();
    return compiler.compile(type, code, classLoader);
}
```

顺序值得注意：**先 `loadClass`，失败才生成**。所以在 JVM 上行为完全不变（找不到 `$Adaptive` 类），而在镜像里因为源码已经编译进 jar，`loadClass` 直接命中。

生成这批源码的是 `NativeClassSourceWriter`：

```java
public void writeTo(List<Class<?>> classes, String generatedSources) {
    classes.forEach(it -> {
        SPI spi = it.getAnnotation(SPI.class);
        String value = spi.value();
        if (StringUtils.isEmpty(value)) {
            value = "adaptive";
        }
        AdaptiveClassCodeGenerator codeGenerator = new AdaptiveClassCodeGenerator(it, value);
        String code = codeGenerator.generate(true);
        try {
            String file = generatedSources
                    + File.separator
                    + it.getName().replaceAll("\\.", Matcher.quoteReplacement(File.separator));
            String dir = Paths.get(file).getParent().toString();
            FileUtils.forceMkdir(new File(dir));
            code = LICENSED_STR + code + "\n";
            String fileName = file + "$Adaptive.java";
            FileUtils.write(new File(fileName), code, Charset.defaultCharset());
        } catch (IOException e) {
            throw new IllegalStateException("Failed to generated adaptive class sources", e);
        }
    });
}
```

它复用主仓的 `AdaptiveClassCodeGenerator`，把 `@Adaptive` 方法拼成普通 Java 源码，写到 `generatedSources/<包路径>/<接口名>$Adaptive.java`。`generate(true)` 里的 `true` 是「按方法名排序」，作用是让产物可重复——同一份源码两次构建得到的文件逐字节一致。

## Reflection, Resource and Proxy Configs

三份配置由 `NativeConfigurationWriter` 统一出口，输出路径由 Maven 坐标决定：

```java
private File createIfNecessary(String filename) throws IOException {
    Path outputDirectory = this.basePath.resolve("META-INF").resolve("native-image");
    if (this.groupId != null && this.artifactId != null) {
        outputDirectory = outputDirectory
                .resolve(this.groupId)
                .resolve(this.artifactId)
                .resolve("dubbo");
    }
    outputDirectory.toFile().mkdirs();
    File file = outputDirectory.resolve(filename).toFile();
    file.createNewFile();
    return file;
}
```

- **`reflect-config.json`**：登记 SPI 扩展类、`$Adaptive` 类、`ScopeModelInitializer`、配置类，以及各家 `ReflectionTypeDescriberRegistrar` 补充的类型。
- **`resource-config.json`**：登记所有 SPI 资源文件（`META-INF/dubbo/**`）与安全相关资源，外加 `ResourcePatternDescriber` 补充的路径模式。
- **`proxy-config.json`**：登记需要 JDK 动态代理的接口，来自 `JdkProxyDescriber`。

为什么资源清单不能省：`ExtensionLoader` 运行期要读 `META-INF/dubbo/internal/...` 这些文本文件，而 native image 默认不打包未声明的资源。

`AotProcessor` 的 `main` 就是这三步的编排：

```java
public static void main(String[] args) {
    String generatedSources = args[1];

    List<Class<?>> classes = ClassSourceScanner.INSTANCE.spiClassesWithAdaptive();
    NativeClassSourceWriter.INSTANCE.writeTo(classes, generatedSources);

    NativeConfigurationWriter writer = new NativeConfigurationWriter(Paths.get(args[2]), args[4], args[5]);

    ResourceConfigMetadataRepository resourceRepository = new ResourceConfigMetadataRepository();
    resourceRepository.registerIncludesPatterns(
            ResourceScanner.INSTANCE.distinctSpiResource().toArray(new String[] {}));
    resourceRepository.registerIncludesPatterns(
            ResourceScanner.INSTANCE.distinctSecurityResource().toArray(new String[] {}));
    for (ResourcePatternDescriber resourcePatternDescriber : getResourcePatternDescribers()) {
        resourceRepository.registerIncludesPattern(resourcePatternDescriber);
    }
    for (ResourceBundleDescriber resourceBundleDescriber : getResourceBundleDescribers()) {
        resourceRepository.registerBundles(resourceBundleDescriber);
    }
    writer.writeResourceConfig(resourceRepository);

    ReflectConfigMetadataRepository reflectRepository = new ReflectConfigMetadataRepository();
    reflectRepository
            .registerSpiExtensionType(new ArrayList<>(ClassSourceScanner.INSTANCE
                    .distinctSpiExtensionClasses(ResourceScanner.INSTANCE.distinctSpiResource())
                    .values()))
            .registerAdaptiveType(new ArrayList<>(
                    ClassSourceScanner.INSTANCE.adaptiveClasses().values()))
            .registerBeanType(ClassSourceScanner.INSTANCE.scopeModelInitializer())
            .registerConfigType(ClassSourceScanner.INSTANCE.configClasses())
            .registerFieldType(getCustomClasses())
            .registerTypeDescriber(getTypes());
    writer.writeReflectionConfig(reflectRepository);

    ProxyConfigMetadataRepository proxyRepository = new ProxyConfigMetadataRepository();
    proxyRepository.registerProxyDescribers(getProxyDescribers());
    writer.writeProxyConfig(proxyRepository);
}
```

参数位置值得记一下：`args[1]` 是生成源码目录，`args[2]` 是配置输出根目录，`args[4]` / `args[5]` 是 groupId / artifactId（决定 `META-INF/native-image/<groupId>/<artifactId>/dubbo/` 这一层）。`args[0]` 与 `args[3]` 在当前实现里没有被读取。

## Proxy: nativestub Instead of Javassist

代理是第二个不能在镜像里现场生成的东西。Dubbo 为 native 场景准备了单独的 `ProxyFactory` 实现 `nativestub`（`StubProxyFactory`）：它不生成字节码，而是要求接口本身是编译期生成的 stub（`DubboStub`）。

自动切换发生在 `ReferenceConfig` 的引用流程里：

```java
String proxyType = getProxy();
if (StringUtils.isBlank(proxyType) && DubboStub.class.isAssignableFrom(interfaceClass)) {
    setProxy(CommonConstants.NATIVE_STUB);
```

接着服务描述符的来源也跟着换：

```java
if (CommonConstants.NATIVE_STUB.equals(getProxy())) {
    serviceDescriptor = StubSuppliers.getServiceDescriptor(interfaceName);
    repository.registerService(serviceDescriptor);
    setInterface(serviceDescriptor.getInterfaceName());
} else {
    serviceDescriptor = repository.registerService(interfaceClass);
}
```

两点后果：

1. **只有 stub 接口才能走 native 代理**。普通接口在镜像里仍会落到 `JavassistProxyFactory`，那是运行期生成字节码的路径，会在镜像里失败。
2. **`registerService` 的对象不同**。`nativestub` 分支注册的是 `StubSuppliers.getServiceDescriptor(interfaceName)` 拿到的描述符，而不是反射得到的 `interfaceClass`——元数据在编译期就已确定。

## Serialization Whitelist

`DefaultSerializeClassChecker` 与 `SerializeSecurityConfigurator` 在镜像里都改用一个 `ClassHolder` Bean（由 `ScopeModelInitializer` 在编译期收集类清单），而不是运行期扫类。这条与 [Serialization](/docs/CS/Framework/Dubbo/Serialization.md) 里讲的白名单机制是同一套语义，只是数据来源换成了编译期快照。

## Build Recipe

模块自带一份 `Dockerfile`（`dubbo-plugin/dubbo-native/src/main/resources/Dockerfile`）：基于 `maven:3-jdk-11-slim`，装 gcc / zlib / libstdc++，下载 `graalvm-ce-java11`，再用 `gu install native-image` 装工具链。它只是「造一个能编镜像的环境」，不是 Dubbo 的运行镜像。

实际使用时的顺序是：

1. 工程里加 `dubbo-native` 依赖（只用于构建，不参与运行）。
2. 用 `exec-maven-plugin` 或等价方式在 `generate-sources` 阶段跑 `AotProcessor`，把生成的源码目录加进 source root。
3. 用 `native-maven-plugin` 执行 `native-image`，把生成的 `META-INF/native-image/**` 一起带上。

主仓的 `pom.xml` 里既没有 `native-maven-plugin`，也没有 native profile——这条流水线是留给业务工程的，不是 Dubbo 自身的构建步骤。

## Where Native Stops

- **不做「无 stub 的 native」**：普通接口配 `javassist` 代理在镜像里不可用，这是设计边界而不是 bug。
- **不接管注册中心**：ZooKeeper / Nacos 客户端各自的 native 支持要单独处理，Dubbo 的 AOT 只覆盖 Dubbo 自身的反射点。
- **不影响 JVM 行为**：`NativeDetector` 在 JVM 上返回 `false`，所有分支都走原来的路。

## Pitfall List

| 常见说法 | 3.3.6 的真实情况 | 后果 |
| :--- | :--- | :--- |
| 「加 `dubbo-native` 依赖就支持 native」 | 它只是构建期处理器，必须显式跑 `AotProcessor` | 镜像里缺 `$Adaptive` 类，启动期崩 |
| 「`$Adaptive` 是运行期生成的」 | 镜像里由 `loadClass` 命中预生成源码；JVM 上才现场生成 | 误以为要在镜像里开 Javassist |
| 「`reflect-config.json` 手写就行」 | 由 `NativeConfigurationWriter` 按扫描结果生成，手写必漏 SPI 扩展 | 扩展点静默不生效 |
| 「代理还是 javassist」 | `DubboStub` 接口会自动切 `nativestub` | 镜像里生成字节码失败 |
| 「native 与注册中心无关」 | Dubbo 的 AOT 不覆盖第三方客户端 | ZK / Nacos 侧要各自处理 |
| 「`NativeDetector` 可以配置覆盖」 | `static final`，类初始化时定值 | 想用配置改判定，改不了 |

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [SPI](/docs/CS/Framework/Dubbo/SPI.md)
- [ScopeModel](/docs/CS/Framework/Dubbo/ScopeModel.md)
- [Serialization](/docs/CS/Framework/Dubbo/Serialization.md)
- [Provider](/docs/CS/Framework/Dubbo/Provider.md)
- [Qos](/docs/CS/Framework/Dubbo/Qos.md)

## References

1. [Apache Dubbo 3 官方文档](https://cn.dubbo.apache.org/zh-cn/overview/what/)
2. [GraalVM Native Image Build Configuration](https://www.graalvm.org/latest/reference-manual/native-image/overview/BuildConfiguration/)
3. [dubbo-native 源码](https://github.com/apache/dubbo/tree/3.3/dubbo-plugin/dubbo-native)

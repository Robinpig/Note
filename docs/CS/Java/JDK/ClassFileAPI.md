## Introduction

**Class-File API（`java.lang.classfile`）** 是 JDK 24 正式进入 `java.base` 的标准字节码读写与转换 API（[JEP 484](https://openjdk.org/jeps/484)，JDK 22 / 23 分别以 JEP 457 / 466 预览）。它在不加载类的前提下解析、生成、修改、校验 class 文件，定位是**替代第三方 ASM 在 JDK 内部与 Agent 场景中的角色**：不引外部依赖、随 JDK 版本同步支持新 class 文件特性（如 `Record`、`PermittedSubclasses`、`StringTemplate` 等新属性/指令），并且不用手写常量池与 `StackMapTable`。

它与 [ASM](/docs/CS/Java/JDK/ASM.md) 是同一问题域的两套 API：

- ASM 是 **事件流（Core）+ 对象树（Tree）+ 分析** 三套模型，生态成熟、API 稳定，几乎支撑了 Java 字节码增强的全部第三方库；但它是外部库，新 class 版本需要等 ASM 发版（遇到过旧的 `Unsupported class file major version`）。
- Class-File API 用 **不可变模型（Model）+ 元素（Element）+ 构建器（Builder）+ 变换（Transform）** 统一读、写、改；模型与构建器一一对应，且 `ClassFile` 自带 `verify` 和栈帧/短跳转修复，适合 Agent、编译器、`jdeps`/`javap` 类工具与离线变换。

<div style="text-align: center;">

![Class-File API 管线：parse 得到惰性 ClassModel，transform 逐层 flatMap 元素，build 回写字节并生成栈帧](./img/classfileapi-pipeline-sketch.svg)

</div>

<p style="text-align: center;">图 1. Class-File API 管线：parse 得到惰性 ClassModel，transform 逐层 flatMap 元素，build 回写字节并生成栈帧：Model / Element / Builder / Transform 四层与编译期常量池、栈帧生成的位置。</p>

## Models, Elements and Builders

Class-File API 把 class 文件结构拆成三个互相对应的层次：

- **Model**：复杂结构的只读视图，如 `ClassModel`、`MethodModel`、`FieldModel`、`CodeModel`、`RecordComponentModel`；`ClassModel` 是根，可随机访问 `thisClass()`、`flags()`、`methods()`、`fields()`、`attributes()`，也可按顺序迭代 `ClassElement`。
- **Element**：结构里的一个条目，如 `MethodModel` 同时是 `ClassElement`，`CodeModel` 同时是 `MethodElement`。元素可以用模式匹配 `switch` 分类。
- **Builder**：与 Model 一一对应的可写视图，`ClassBuilder` / `MethodBuilder` / `FieldBuilder` / `CodeBuilder`；通过 `withXxx(...)` 追加元素，`build()` 时交给 `ClassFile` 序列化。

模型是**惰性解析**的：`ClassFile.of().parse(bytes)` 拿到 `ClassModel` 时不会立刻解析所有方法体与属性，访问到才展开。因此模型本身**不可变但不保证线程安全**（并发首次访问可能触发惰性字段初始化），也不要跨线程共享同一个 `ClassModel` 实例；需要并发处理就对每个线程单独 `parse`。

所有类型都使用 `java.lang.constant` 的名义描述符：`ClassDesc.of("com.example.Foo")`、`MethodTypeDesc.of(...)`、`ConstantDescs`，比裸字符串更不容易写错；解析时用 `ClassEntry.asSymbol()` / `MethodNameAndTypeEntry` 转回符号。

## Reading Class Files

```java
byte[] bytes = Files.readAllBytes(Path.of("target/classes/com/example/Foo.class"));
ClassModel cm = ClassFile.of().parse(bytes);

System.out.println(cm.thisClass().asInternalName());   // com/example/Foo
System.out.println(cm.flags().flags());                // 访问标志集合

for (FieldModel fm : cm.fields()) {
    System.out.println(fm.fieldName().stringValue() + " " + fm.fieldType().stringValue());
}
for (MethodModel mm : cm.methods()) {
    CodeModel code = mm.code().orElse(null);
    if (code != null) {
        for (CodeElement ce : code) {
            switch (ce) {
                case InvokeInstruction inv -> System.out.println("invoke " + inv.owner().asSymbol()
                        + "." + inv.name().stringValue());
                case FieldInstruction fi -> System.out.println("field " + fi.owner().asSymbol()
                        + "." + fi.name().stringValue());
                default -> { }
            }
        }
    }
}
```

常用入口：

- `parse(byte[])` / `parse(Path)`：解析为 `ClassModel`；解析损坏的字节通常抛 `IllegalArgumentException`（没有 `InputStream` 重载，先读成 `byte[]` 或传 `Path`）。
- `parse(bytes, Option...)`：传 `ClassFile.ClassHierarchyResolverOption`、`ConstantPoolSharingOption`、`DebugElementsOption` 等选项；选项决定解析时保留哪些属性、是否共享常量池。
- `elementStream()`：把模型元素转成 `Stream<ClassElement>` / `Stream<MethodElement>` / `Stream<CodeElement>`，适合依赖扫描、统计与批量过滤。
- 常量池通过 `cm.constantPool()` 只读访问，条目类型是 `ClassEntry` / `Utf8Entry` / `MethodRefEntry` 等；遍历指令时拿到的 `owner()` / `name()` 就是这些池条目。

## Building and Transforming

### Generating a New Class

下面生成一个带 `main` 方法的 `Hello`（逻辑与 JDK 的 `PackageSnippets` 示例一致）：

```java
private static final ClassDesc CD_Hello = ClassDesc.of("Hello");
private static final ClassDesc CD_System = ClassDesc.of("java.lang.System");
private static final ClassDesc CD_PrintStream = ClassDesc.of("java.io.PrintStream");
private static final MethodTypeDesc MTD_void_StringArray =
        MethodTypeDesc.of(ConstantDescs.CD_void, ConstantDescs.CD_String.arrayType());
private static final MethodTypeDesc MTD_void_String =
        MethodTypeDesc.of(ConstantDescs.CD_void, ConstantDescs.CD_String);

byte[] bytes = ClassFile.of().build(CD_Hello, clb -> clb
        .withFlags(ClassFile.ACC_PUBLIC)
        .withMethodBody(ConstantDescs.INIT_NAME, ConstantDescs.MTD_void, ClassFile.ACC_PUBLIC,
                cob -> cob.aload(0)
                          .invokespecial(ConstantDescs.CD_Object, ConstantDescs.INIT_NAME, ConstantDescs.MTD_void)
                          .return_())
        .withMethodBody("main", MTD_void_StringArray, ClassFile.ACC_PUBLIC | ClassFile.ACC_STATIC,
                cob -> cob.getstatic(CD_System, "out", CD_PrintStream)
                          .ldc("Hello World")
                          .invokevirtual(CD_PrintStream, "println", MTD_void_String)
                          .return_()));
```

`withMethod(...)` 是「建方法 + 自定义方法体 lambda」的通用形式；`withMethodBody(...)` 是直接写 `CodeBuilder` 的便利方法。指令可以用 `aload`/`invokevirtual` 等便利方法，也可用 `with(Instruction)` 追加现成的 `Instruction` 对象。

### Transforming an Existing Class

转换的核心是 `ClassFile.of().transformClass(model, transform)` 与各层 `XxxTransform`。每个 `XxxTransform` 都是「往 builder 里 flatMap 元素」的函数式接口：可以原样透传、丢弃、替换或展开一个元素。

```java
// 删除所有以 debug 开头的方法
ClassTransform dropDebugMethods = ClassTransform.dropping(
        ce -> ce instanceof MethodModel mm && mm.methodName().stringValue().startsWith("debug"));

ClassFile cf = ClassFile.of();
ClassModel model = cf.parse(originalBytes);
byte[] transformed = cf.transformClass(model, dropDebugMethods);
```

更复杂的变换可以「提升」：先写 `CodeTransform`（改指令），用 `MethodTransform.transformingCode(codeTransform)` 提升为方法级，再用 `ClassTransform.transformingMethods(methodTransform)` 提升为类级；或一步 `ClassTransform.transformingMethodBodies(codeTransform)`。同层多个 transform 用 `andThen` 组合。这个模型比 ASM 的 `MethodVisitor` 继承链更接近数据流变换，且**不会因为漏调 `super.visitXxx` 而丢元素**（透传由 `ClassTransform` 的默认实现处理）。

### Auto-Repair and Options

- **栈帧（StackMapTable）**：默认 `StackMapsOption.STACK_MAPS_WHEN_REQUIRED`，在生成/变换需要栈帧的 class 版本时自动生成；生成涉及共同父类判断时必须提供正确的 `ClassHierarchyResolver`。默认 resolver 用系统类加载器反射加载类，离线工具/Agent 里目标类不一定可见，要用 `ClassHierarchyResolver.ofResourceParsing(...)` 或 `ClassHierarchyResolver.ofClassLoading(loader/lookup)` 基于资源或指定加载器做解析，否则会生成错误父类型导致 `VerifyError`。
- **短跳转**：`ShortJumpsOption.FIX_SHORT_JUMPS` 默认开启，代码变长超出 `short` 偏移时自动改写为长跳转。
- **死代码 / 死标签**：`DeadCodeOption.PATCH_DEAD_CODE` 默认开启；`DeadLabelsOption.FAIL_ON_DEAD_LABELS` 默认在存在未解析标签时失败，避免生成不可验证的 class。
- **属性保留**：`AttributesProcessingOption.PASS_ALL_ATTRIBUTES` 默认保留未知属性；若变换会改动属性索引依赖的结构（如 `Interfaces` 导致类型注解索引变化），需要改用 `DROP_UNKNOWN_ATTRIBUTES` 或配合 `AttributeMapper` 正确处理，否则可能留下错误索引。
- **调试信息**：`PASS_DEBUG` / `PASS_LINE_NUMBERS` 默认保留；只做统计或追求性能时可显式丢弃。

## Verification

Class-File API 在构建/变换时只做空值检查和基础一致性检查，**不会自动做完整 JVM 验证**。`ClassFile.verify(...)` 会按 JVM 规范检查 class（版本、常量池、字节码、栈图、异常表等），返回 `List<VerifyError>`，空列表表示通过：

```java
List<VerifyError> errors = ClassFile.of().verify(transformed);
if (!errors.isEmpty()) {
    throw new IllegalStateException("generated class failed verification: " + errors);
}
```

它适合在测试、Agent 自检或离线编译器里作为最后一道闸；默认生成 class 时会按 `ClassFileVersion` 校验版本，`ClassFile.latestMajorVersion()` 在 JDK 25 是 69（Java 25）。构建/验证不通过时常见异常是 `IllegalArgumentException`（非法指令序列、未解析标签等）；`verify` 则把所有验证问题收集起来而不是遇错即停。

## Relationship with Agents and ASM

- **Agent 增强链路**：`ClassFileTransformer` 拿到的原始字节可以直接用 Class-File API 做 `parse → transform → verify → return bytes`，替代引入 ASM 依赖；配合 [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md) 的 `retransformClasses` 做运行时增强。Agent 里尤其要提供自己的 `ClassHierarchyResolver`，不要依赖系统类加载器。
- **与 ASM 共存**：Byte Buddy / CGLIB / Spring / SkyWalking 等大量库仍以 ASM 为底座，业务项目用 ASM 完全没问题；Class-File API 的优势是**标准库内置、与 JDK class 版本同步、无第三方版本冲突**。如果只是读 class 元数据（类名、注解、依赖），`Class-File API` 的 `ClassModel` 比 ASM `ClassReader` 的 visitor 更容易写对。
- **与 `javap` / JVM `ClassFile` 页的分工**：[ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md) 讲 class 文件格式本身（常量池 tag、属性表、验证器）；本页讲操作这份格式的 Java API。两者对照看，能理解 `ClassEntry`/`Utf8Entry` 对应常量池 tag，`CodeModel` 对应 `Code` 属性。

## Common Pitfalls

- **模型跨线程共享**：`ClassModel` 惰性解析且不保证线程安全；并发场景每个线程单独 `parse` 或先物化所需字段。
- **栈帧父类解析失败**：生成/变换引用系统类加载器看不到的类时，不设置 `ClassHierarchyResolver` 会生成错误的栈图；Agent 与离线工具必须自定义 resolver。
- **忘记 `verify`**：构建器不做完整验证，坏的指令序列/属性索引可能在类加载时才以 `VerifyError` 或 `ClassFormatError` 暴露；离线生成后先 `ClassFile.of().verify(bytes)`。
- **变换后索引失效**：手改 `interfaces` / 常量池而保留类型注解等属性，会导致属性内索引指向错误条目；用 `AttributeMapper` 或按 JDK 文档处理属性稳定性，不要盲改底层索引。
- **把 `ClassModel` 当可变对象**：修改要用 `ClassBuilder` / `ClassTransform` 产出新字节，`ClassModel` 上的集合是只读视图。
- **依赖 `ClassFile.latestMajorVersion()` 跨版本**：它随 JDK 变化（JDK 25 是 69），生成库若被低版本 JDK 加载需要显式选目标版本；`parse` 拒绝高于当前 `latestMajorVersion()` 的 class（除非用预览选项）。
- **在 Agent 热路径重复解析同一 class**：`parse → transform` 有 CPU 与分配开销；同一 class 多次查询可缓存模型或元数据，但注意缓存生命周期与类加载器泄漏。

## Version Baseline

| 版本 | 状态 |
| :-- | :-- |
| JDK 22 | 第一轮预览（JEP 457），包名 `java.lang.classfile` 进入 `java.base` 预览 |
| JDK 23 | 第二轮预览（JEP 466），API 调整（模型/构建器/变换进一步收敛） |
| JDK 24 | **终版**（JEP 484）；`ClassFile`、`ClassModel`、`ClassTransform`、`verify` 等稳定 |
| JDK 25 | `ClassFile.latestMajorVersion()` = 69（Java 25），支持 JDK 25 的 class 文件特性；API 无破坏性变化 |

## Links

- [ASM](/docs/CS/Java/JDK/ASM.md) — 第三方字节码框架与事件流模型对照
- [Agent](/docs/CS/Java/JDK/Agent.md) — `ClassFileTransformer` 的加载与生命周期
- [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md) —运行时 `redefine` / `retransform` API
- [ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md) — class 文件格式、常量池与验证器
- [New](/docs/CS/Java/JDK/New.md) — JDK 22 / 24 的 JEP 条目
- [JDK](/docs/CS/Java/JDK/JDK.md) — 模块总览与版本基线

## References

1. [JEP 484: Class-File API](https://openjdk.org/jeps/484)
2. [JEP 457: Class-File API (Preview)](https://openjdk.org/jeps/457)
3. [JEP 466: Class-File API (Second Preview)](https://openjdk.org/jeps/466)
4. [Java SE 25 API: java.lang.classfile](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/classfile/package-summary.html)
5. [OpenJDK jdk25u: java/lang/classfile](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/classfile)
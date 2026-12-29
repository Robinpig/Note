## Introduction

`java.lang.invoke`（JSR 292 的产物，JDK 7 引入，[JEP 193](https://openjdk.org/jeps/193) 等后续扩展）是 JVM 上「**动态调用**」与「**动态常量**」的基础设施。它给 Java 程序三样 `invokedynamic` 指令背后的东西：

- **`MethodHandle`**：一个有类型、可直接执行的「方法指针」，比反射更轻（权限在创建时检查、调用点由 JIT 内联），比直接调用更灵活（可以 `asType` 适配、`bindTo` 绑定、`asSpreader` 展开）。
- **`CallSite`**：`invokedynamic` 链接的产物，持有一个 `MethodHandle` 作为目标；JVM 的每次动态调用最终都转发到这个目标上。
- **引导方法（bootstrap method，BSM）与 `MethodHandleNatives`**：第一次执行 `invokedynamic` 时，JVM 回调一个 Java 方法（如 `LambdaMetafactory.metafactory`），由它返回 `CallSite`。之后调用点永久记住结果。

JDK 内部的大量语法糖都建立在这层之上：**lambda 与方法引用**（`LambdaMetafactory`）、**字符串拼接**（`StringConcatFactory`，Java 9 起 `+` 不再是 `StringBuilder` 而是 `invokedynamic`）、**record 的 `equals`/`hashCode`/`toString`**（`ObjectMethods`）、**模式匹配的 `switch`**（`SwitchBootstraps`，JDK 21）、**FFM 的 downcall / upcall**（`Linker` 生成的方法句柄）、**`VarHandle`**（一种专门访问字段/数组元素的方法句柄族）。`Basic/Lambda.md` 讨论语言侧写法，本页从头讲这条链路的**源码实现**：Java 层的 `MethodHandle` / `Lookup` / `CallSite`，`invokedynamic` 在 HotSpot 里的链接过程，以及 JDK 自带的几个关键 BSM。

## Core Abstractions

| 类型 | 职责 | 关键成员 |
| :-- | :-- | :-- |
| `MethodHandle` | 有类型的方法句柄；sealed 类，按实现分 `DirectMethodHandle` / `BoundMethodHandle` / `DelegatingMethodHandle` / `NativeMethodHandle` | `type()`、`form`、`invokeExact`、`invoke`、`invokeBasic`、`asType`、`bindTo`、`asSpreader`、`asCollector`、`asVarargsCollector` |
| `MethodType` | 方法签名（返回类型 + 参数类型列表），不可变、可驻留 | `methodType(...)`、`fromMethodDescriptorString`、`changeReturnType`、`insertParameterTypes`、`appendParameterTypes` |
| `MethodHandles.Lookup` | 访问控制上下文；所有 `findXxx` 的入口 | `lookup()`、`publicLookup()`、`privateLookupIn(...)`、`findStatic/findVirtual/findSpecial/findConstructor/findGetter/findSetter/findVarHandle`、`unreflect`、`lookupModes()` |
| `CallSite` | `invokedynamic` 的目标容器；sealed，允许 `ConstantCallSite` / `MutableCallSite` / `VolatileCallSite` | `getTarget`、`setTarget`、`dynamicInvoker` |
| `LambdaForm` | `MethodHandle` 的「符号化调用语义」：一串 `Name` 组成的函数式表达式，解释执行或被编译为隐藏类 | `arity`、`names`、`kind`、`vmentry` |
| `MethodHandleNatives` | JVM 与 `java.lang.invoke` 的接口层（native 声明 + 上行调用 `linkCallSite` / `linkDynamicConstant`） | `linkCallSite`、`linkDynamicConstant`、`linkMethodHandleConstant`、`resolve` |
| `BootstrapMethodInvoker` | 把 BSM 的调用约定标准化（参数重排、类型转换、异常包装） | `invoke(Class<T> resultType, MethodHandle bsm, String name, Object type, Object info, Class<?> caller)` |

与反射的对比可以概括为：`java.lang.reflect.Method.invoke` 每次调用都要做访问检查、装箱和参数数组拷贝；`MethodHandle` 把这些开销前移到 `Lookup.findXxx` 或 `asType` 时，调用点只认 `MethodType`，JIT 可以把 `invokeExact` 直接内联成一次 `invokevirtual` / `invokestatic`。但代价是**类型必须由调用方在编译期精确给出**（签名多态），`invokeExact` 的签名与句柄类型不一致直接抛 `WrongMethodTypeException`。

## MethodType and LambdaForm

`MethodHandle` 本身只有两个核心不可变字段：

```java
public abstract sealed class MethodHandle implements Constable
    permits NativeMethodHandle, DirectMethodHandle,
            DelegatingMethodHandle, BoundMethodHandle {

    @java.lang.annotation.Target({java.lang.annotation.ElementType.METHOD})
    @java.lang.annotation.Retention(java.lang.annotation.RetentionPolicy.RUNTIME)
    @interface PolymorphicSignature { }

    private final MethodType type;
    /*private*/ final LambdaForm form; // form is not private so that invokers can easily fetch it
    private MethodHandle asTypeCache;
    private SoftReference<MethodHandle> asTypeSoftCache;

    private byte customizationCount;
```

- `type` 是外部可见的签名：调用方用 `invokeExact` 时 JVM 比对的正是它。
- `form` 是内部的 `LambdaForm`，描述「这次调用实际做什么」：接收几个参数（`a0...aN`）、调用哪些函数（`Name` 链）、返回哪个临时值。`LambdaForm` 类注释里的表达式样例很适合说明它的抽象层级：

```java
class LambdaForm {
    final int arity;
    final int result;
    final boolean forceInline;
    final MethodHandle customized;
    @Stable final Name[] names;
    final Kind kind;
    MemberName vmentry;   // low-level behavior, or null if not yet prepared
    private boolean isCompiled;
```

`LambdaForm` 的 `names` 是一段以 `Name` 为节点的数据流图：参数是前 `arity` 个 `Name`，其余是临时值，每个临时值表示「把某个函数（一个 `MethodHandle` 或内部 intrinsic）应用到若干参数上」。执行前，`LambdaForm` 会被 `InvokerBytecodeGenerator` 编译成隐藏类的字节码，`vmentry` 指向那个 `MemberName`；JIT 之后可把它当作普通 Java 方法内联。修改 `LambdaForm`（如 `bindTo`、`asType` 的部分适配）通过 `LambdaFormEditor` / `BoundMethodHandle.SpeciesData` 做**共享后缀的持久化改写**，不重新解析原方法。

`DirectMethodHandle` 指向一个真实成员（字段、方法、构造器）；`BoundMethodHandle` 是「目标句柄 + 若干已绑定参数」的幂等特化，按绑定参数类型分为 `Species_L` / `Species_I` / `Species_LL` 等物种；`DelegatingMethodHandle` 把一次调用转给 `getTarget()`（适配器、`VarHandle` 包装大多是它）；`NativeMethodHandle` 承载 FFM 的 native 入口。

## Signature Polymorphism and Adaptation

### invokeExact / invoke / invokeBasic

`MethodHandle` 上最反直觉的声明是 `invokeExact` 和 `invoke`：它们被声明为接收 `Object... args`、返回 `Object`，但源码里标注了 `@PolymorphicSignature` 与 `@IntrinsicCandidate`——**编译器看到签名多态的调用点时，不会按 `Object[]` 处理参数，而是按调用处实参的静态类型生成方法描述符**，JVM 再在链接时做类型匹配。

```java
@IntrinsicCandidate
public final native @PolymorphicSignature Object invokeExact(Object... args) throws Throwable;

@IntrinsicCandidate
public final native @PolymorphicSignature Object invoke(Object... args) throws Throwable;
```

两者的区别在 JVM 侧：

- `invokeExact`：调用点的方法描述符必须与 `mh.type()` **完全相等**，否则 `WrongMethodTypeException`。其检查逻辑在 `Invokers.checkExactType`（`MethodHandle.invokeExact` 的链接时展开为对它的调用）：

```java
@ForceInline
/*non-public*/
static void checkExactType(MethodHandle mh, MethodType expected) {
    MethodType targetType = mh.type();
    if (targetType != expected)
        throw newWrongMethodTypeException(targetType, expected);
}
```

- `invoke`：允许调用点描述符与 `mh.type()` 不同，先按 `asType` 语义做适配（装箱/拆箱、宽化、引用强转、可变实参收集），再调用。热路径上这一步会被 `Invokers.checkGenericType` 变成内联的 `asType` 或直接适配：

```java
@ForceInline
/*non-public*/
static MethodHandle checkGenericType(MethodHandle mh,  MethodType expected) {
    return mh.asType(expected);
}
```

`invokeBasic` 与 `linkToStatic` / `linkToVirtual` / `linkToSpecial` / `linkToInterface` 是给 JDK 内部（`LambdaForm`、`Invokers`、`BoundMethodHandle`）用的「可信调用」：同样签名多态，但只接受 basic type（`Object`/`int`/`long`/`float`/`double`/`void`），**不做类型检查**，调用方自己保证类型安全，否则可能崩 JVM。

```java
@IntrinsicCandidate
/*non-public*/
final native @PolymorphicSignature Object invokeBasic(Object... args) throws Throwable;

@IntrinsicCandidate
/*non-public*/
static native @PolymorphicSignature Object linkToStatic(Object... args) throws Throwable;
```

`LambdaForm` 里 `MethodHandle.invokeBasic(...)` 的调用会被 JVM 识别为「走这个句柄的 `form.vmentry`」，因此 Sink 链、`reduce` 累加器这类热路径最终都能落成直接调用。

### asType and Adapters

`asType` 是「生成一个按新签名调用原句柄」的适配器句柄。实现优先走缓存（`type` 相同直接返回 `this`，`asTypeCache` / `asTypeSoftCache` 命中复用），只有未命中才走 `asTypeUncached`，构造 `MethodHandleImpl.makePairwiseConvert`：

```java
@ForceInline
public final MethodHandle asType(MethodType newType) {
    if (newType == type) {
        return this;
    }
    MethodHandle at = asTypeCached(newType);
    if (at != null) {
        return at;
    }
    return setAsTypeCache(newType);
}
```

缓存策略里有一处与类卸载相关的细节：`setAsTypeCache` 只在 `newType` 引用的类不超出原句柄已有类加载器范围时才写强引用，否则放进 `SoftReference`，避免句柄缓存导致类加载器（甚至整个应用）无法被 GC。

其它常用适配器：

| 方法 | 作用 |
| :-- | :-- |
| `asFixedArity()` | 取消可变实参（varargs collector）语义，变回固定 arity |
| `asVarargsCollector(Class<?> arrayType)` | 把尾部数组类型变成「按需收集实参」的可变 arity 句柄，末尾 `invoke` 会自动打包 |
| `asSpreader(Class<?> arrayType, int arrayLength)` | 把一个数组参数**展开**成 `arrayLength` 个位置参数 |
| `asCollector(Class<?> arrayType, int arrayLength)` | 把尾部 `arrayLength` 个参数**收集**成一个数组参数 |
| `bindTo(Object x)` | 绑定第一个参数（典型是接收者），返回参数少一个的句柄 |
| `invokeWithArguments(Object...)` | 把句柄当普通反射式可变参调用：先用 `asType` 对齐到 `Object...`，不是签名多态入口 |

`Lookup.unreflect(Method)` 把反射的 `Method` 变成 `MethodHandle`（比 `Method.invoke` 快，但要求 `Method` 是 direct 句柄的来源，否则抛 `IllegalAccessException`）；`unreflectSpecial` 用于父类/接口默认方法调用。

## Lookup and Access Control

`MethodHandle` 的访问检查发生在**创建句柄的瞬间**，由创建它的 `Lookup` 决定，而不是调用时或调用者的类决定。`Lookup` 把权限编码成 `lookupModes()` 的位：

```java
public static final int PUBLIC = Modifier.PUBLIC;          // 0x01
public static final int PRIVATE = Modifier.PRIVATE;        // 0x02
public static final int PROTECTED = Modifier.PROTECTED;    // 0x04
public static final int PACKAGE = Modifier.STATIC;         // 0x08
public static final int MODULE = PACKAGE << 1;             // 0x10
public static final int UNCONDITIONAL = PACKAGE << 2;      // 0x20
public static final int ORIGINAL = PACKAGE << 3;           // 0x40
private static final int ALL_MODES = (PUBLIC | PRIVATE | PROTECTED | PACKAGE | MODULE | UNCONDITIONAL | ORIGINAL);
private static final int FULL_POWER_MODES = (ALL_MODES & ~UNCONDITIONAL);   // with original access
```

三个获取入口：

- `MethodHandles.lookup()`：`@CallerSensitive`，用 `Reflection.getCallerClass()` 取直接调用它的类，得到 `ORIGINAL + FULL_POWER_MODES`（private、package、module 全有）；若调用栈里没有 Java caller frame（如 JNI attach 线程）则抛 `IllegalCallerException`。
- `MethodHandles.publicLookup()`：只读 `PUBLIC|MODULE|UNCONDITIONAL`，看不到任何 private/package 成员，常用于跨模块 SPI。
- `MethodHandles.privateLookupIn(targetClass, caller)`：JDK 9 起「深反射」的入口。要求 `caller` 同时有 `PRIVATE|MODULE`（full privilege），并校验双方模块的 read / opens 关系；它保留 `FULL_POWER_MODES` 但清掉 `ORIGINAL`，防止新句柄冒充原始查找类。

```java
@CallerSensitive
@ForceInline // to ensure Reflection.getCallerClass optimization
public static Lookup lookup() {
    final Class<?> c = Reflection.getCallerClass();
    if (c == null) {
        throw new IllegalCallerException("no caller frame");
    }
    return new Lookup(c);
}
```

`Lookup.findStatic` 的骨架只是「解析成员名 → 做访问检查 → 生成 `DirectMethodHandle`」，访问检查在 `resolveOrFail` / `getDirectMethod` 内部完成：

```java
public MethodHandle findStatic(Class<?> refc, String name, MethodType type) throws NoSuchMethodException, IllegalAccessException {
    MemberName method = resolveOrFail(REF_invokeStatic, refc, name, type);
    return getDirectMethod(REF_invokeStatic, refc, method, findBoundCallerLookup(method));
}
```

`resolveOrFail` 返回 `MemberName`（成员标识：类、名字、签名、`refKind`），所有 `findVirtual` / `findSpecial` / `findConstructor` / `findGetter` / `findVarHandle` 都走这同一套解析与检查。一个容易踩的坑：`Lookup` 的 `lookupClass()` 决定权限，`Lookup.in(otherClass)` 会**降级**权限（丢失 private 等），但不会自动升级；跨包/跨模块查找通常要 `privateLookupIn` 或由 BSM 传入的 `Lookup`（`BootstrapMethodInvoker` 用 `IMPL_LOOKUP.in(callerClass)` 构造）。

## CallSite and invokedynamic

### CallSite: Target Mutability

`CallSite` 是 `invokedynamic` 指令解析后的「结果对象」，内部只有一个 `target` 字段，注释强调它对 JVM 可见（JVM 直接读取或通过 `MethodHandleNatives` 原子更新）：

```java
abstract sealed class CallSite permits ConstantCallSite, MutableCallSite, VolatileCallSite {
    /*package-private*/
    final MethodHandle target;  // Note: This field is known to the JVM.
```

三种实现的区别在于 `setTarget`：

- `ConstantCallSite`：目标冻结，`setTarget` 抛 `IllegalStateException`；最常见（lambda、字符串拼接都返回它）。
- `MutableCallSite`：可以 `setTarget`，但不能保证其它线程立刻看到（用于可重链接的调用点，例如动态语言运行时）。
- `VolatileCallSite`：目标带 volatile 语义，更新后其它线程马上可见。

`CallSite.dynamicInvoker()` 返回一个「每次调用都取当前 target 再调用」的 `MethodHandle`，其构造方式是 `foldArguments(exactInvoker(type), getTarget)`：先 `getTarget()`，把结果作为目标句柄喂给精确调用器。这让「可变调用点」可以被当作普通 `MethodHandle` 传递和组合。

### Linkage: From Bytecode to CallSite

`invokedynamic` 的常量池项引用一个 `BootstrapMethods` 属性条目：引导方法句柄 + 静态参数，以及 `NameAndType`（方法名 + 调用点签名）。第一次执行该指令时，HotSpot 的 `LinkResolver::resolve_invokedynamic` 负责整条链接路径：

```cpp
void LinkResolver::resolve_invokedynamic(CallInfo& result, const constantPoolHandle& pool, int indy_index, TRAPS) {
  PerfTraceTimedEvent timer(ClassLoader::perf_resolve_invokedynamic_time(),
                            ClassLoader::perf_resolve_invokedynamic_count());

  int pool_index = pool->resolved_indy_entry_at(indy_index)->constant_pool_index();

  // Resolve the bootstrap specifier (BSM + optional arguments).
  BootstrapInfo bootstrap_specifier(pool, pool_index, indy_index);

  // Check if CallSite has been bound already or failed already, and short circuit:
  {
    bool is_done = bootstrap_specifier.resolve_previously_linked_invokedynamic(result, CHECK);
    if (is_done) return;
  }

  resolve_dynamic_call(result, bootstrap_specifier, CHECK);
  // ...
  ArchiveUtils::log_to_classlist(&bootstrap_specifier, CHECK);
}
```

这里有三个关键点：

1. **每条 `invokedynamic` 指令在常量池缓存里有一个 `ResolvedIndyEntry`**，`resolve_invokedynamic` 开头先 `resolve_previously_linked_invokedynamic` 检查是否已经链好或已确定失败，是则直接短路。后续的并发链接由调用方通过 `CPC::set_dynamic_call` 在 `ObjectLocker` 下做一次「序列化检查」——链接结果在写入 `ResolvedIndyEntry` 之前只是「临时」的，保证多线程下同一个调用点只成功链接一次。
2. 解析出 BSM 句柄与静态参数（`BootstrapInfo`）后，`resolve_dynamic_call` 调用 `SystemDictionary::invoke_bootstrap_method` 真正去调 Java 层的 BSM。
3. 若 BSM 抛出 `LinkageError`，按 JVMS 5.4.3 的规则把这次失败**永久记住**（`save_and_throw_indy_exc`），之后任何线程再解析同一条指令都会拿到同一个错误；其它异常（如 `OutOfMemoryError`）则原样冒出，不记录。

```cpp
void LinkResolver::resolve_dynamic_call(CallInfo& result,
                                        BootstrapInfo& bootstrap_specifier,
                                        TRAPS) {
  SystemDictionary::invoke_bootstrap_method(bootstrap_specifier, THREAD);
  Exceptions::wrap_dynamic_exception(/* is_indy */ true, THREAD);

  if (HAS_PENDING_EXCEPTION) {
    if (!PENDING_EXCEPTION->is_a(vmClasses::LinkageError_klass())) {
      return;
    }
    // JVMS 5.4.3 says: If an attempt by the Java Virtual Machine to resolve
    // a symbolic reference fails because an error is thrown that is
    // an instance of LinkageError (or a subclass), then subsequent attempts to
    // resolve the reference always fail with the same error that was thrown
    bool recorded_res_status = bootstrap_specifier.save_and_throw_indy_exc(CHECK);
    ...
  }

  bootstrap_specifier.resolve_newly_linked_invokedynamic(result, CHECK);
  JFR_ONLY(Jfr::on_resolution(result, CHECK);)
}
```

`SystemDictionary::invoke_bootstrap_method` 是 HotSpot 到 Java 的桥。它为 `invokedynamic` 准备一个长度为 1 的 `appendix_box`（给 BSM 返回附加参数用），然后通过 `JavaCalls::call_static` 调用 `java.lang.invoke.MethodHandleNatives.linkCallSite`（动态常量则调 `linkDynamicConstant`），拿到返回值后 `unpack_method_and_appendix` 拆出「真正要执行的 `MemberName`」和 `appendix`（即 `CallSite` 或 `ConstantCallSite.dynamicInvoker()`）：

```cpp
void SystemDictionary::invoke_bootstrap_method(BootstrapInfo& bootstrap_specifier, TRAPS) {
  bootstrap_specifier.resolve_bsm(CHECK);

  bool is_indy = bootstrap_specifier.is_method_call();
  objArrayHandle appendix_box;
  if (is_indy) {
    appendix_box = oopFactory::new_objArray_handle(vmClasses::Object_klass(), 1, CHECK);
    assert(appendix_box->obj_at(0) == nullptr, "");
  }

  // call condy: java.lang.invoke.MethodHandleNatives::linkDynamicConstant(caller, bsm, type, info)
  //       indy: java.lang.invoke.MethodHandleNatives::linkCallSite(caller, bsm, name, mtype, info, &appendix)
  JavaCallArguments args;
  args.push_oop(Handle(THREAD, bootstrap_specifier.caller_mirror()));
  args.push_oop(bootstrap_specifier.bsm());
  args.push_oop(bootstrap_specifier.name_arg());
  args.push_oop(bootstrap_specifier.type_arg());
  args.push_oop(bootstrap_specifier.arg_values());
  if (is_indy) {
    args.push_oop(appendix_box);
  }
  JavaValue result(T_OBJECT);
  JavaCalls::call_static(&result,
                         vmClasses::MethodHandleNatives_klass(),
                         is_indy ? vmSymbols::linkCallSite_name() : vmSymbols::linkDynamicConstant_name(),
                         is_indy ? vmSymbols::linkCallSite_signature() : vmSymbols::linkDynamicConstant_signature(),
                         &args, CHECK);

  Handle value(THREAD, result.get_oop());
  if (is_indy) {
    Handle appendix;
    Method* method = unpack_method_and_appendix(value,
                                                bootstrap_specifier.caller(),
                                                appendix_box,
                                                &appendix, CHECK);
    methodHandle mh(THREAD, method);
    bootstrap_specifier.set_resolved_method(mh, appendix);
  } else {
    bootstrap_specifier.set_resolved_value(value);
  }
}
```

Java 侧的 `MethodHandleNatives.linkCallSite` 把三件事串起来：`CallSite.makeSite` → `BootstrapMethodInvoker.invoke` → 调用 BSM；然后根据 `CallSite` 的具体类型决定 appendix 与返回的 `MemberName`：

```java
static MemberName linkCallSiteImpl(Class<?> caller,
                                   MethodHandle bootstrapMethod,
                                   String name, MethodType type,
                                   Object staticArguments,
                                   Object[] appendixResult) {
    CallSite callSite = CallSite.makeSite(bootstrapMethod,
                                          name,
                                          type,
                                          staticArguments,
                                          caller);
    if (callSite instanceof ConstantCallSite) {
        appendixResult[0] = callSite.dynamicInvoker();
        return Invokers.linkToTargetMethod(type);
    } else {
        appendixResult[0] = callSite;
        return Invokers.linkToCallSiteMethod(type);
    }
}
```

如果是 `ConstantCallSite`，appendix 是 `callSite.dynamicInvoker()`，JVM 将调用点直接链到目标方法句柄上（`invokedynamic` 的末尾参数是那个 `MethodHandle`，`LambdaMetafactory` 返回的调用点即走这条快路径）；否则 appendix 是 `CallSite` 本身，调用点调用 `Invokers.linkToCallSiteMethod` 生成的形状（把 `CallSite` 传进去、由它取 target 再调用）。

<div style="text-align: center;">

![invokedynamic 链接链：常量池 → LinkResolver → SystemDictionary → MethodHandleNatives.linkCallSite → BSM → CallSite](./img/methodhandle-invokedynamic-sketch.svg)

</div>

<p style="text-align: center;">图 1. invokedynamic 链接链：常量池 → LinkResolver → SystemDictionary → MethodHandleNatives.linkCallSite → BSM → CallSite：左侧是 HotSpot 侧解析与加锁，右侧是 Java 侧 BSM 调用与 appendix 的返回。</p>


### BootstrapMethodInvoker: BSM Calling Convention

BSM 的声明签名是固定的三类元参数：`(MethodHandles.Lookup caller, String name, MethodType type, 额外静态参数...)`，其中 `MethodType` 在动态常量场景换成 `Class<?> type`。`BootstrapMethodInvoker.invoke` 负责把 VM 传来的 `info`（可能为 `null`、单个对象、`Object[]` 或内部 `int[]` 句柄）整理成 BSM 期望的实参形式，并对已知热点 BSM 做**精确类型直调**，避免通用的 `invoke` 适配：

```java
MethodHandles.Lookup caller = IMPL_LOOKUP.in(callerClass);
Object result;
...
if (info == null) {
    if (type instanceof Class<?> c) {
        result = bootstrapMethod.invoke(caller, name, c);
    } else {
        result = bootstrapMethod.invoke(caller, name, (MethodType)type);
    }
}
...
else {
    Object[] argv = (Object[]) info;

    MethodType bsmType = bootstrapMethod.type();
    if (isLambdaMetafactoryIndyBSM(bsmType) && argv.length == 3) {
        result = (CallSite)bootstrapMethod
                .invokeBasic(caller, name, (MethodType)type, (MethodType)argv[0],
                        (MethodHandle)argv[1], (MethodType)argv[2]);
    } else if (isStringConcatFactoryBSM(bsmType) && argv.length >= 1) {
        String recipe = (String)argv[0];
        Object[] shiftedArgs = Arrays.copyOfRange(argv, 1, argv.length);
        maybeReBoxElements(shiftedArgs);
        result = (CallSite)bootstrapMethod.invokeBasic(caller, name, (MethodType)type, recipe, shiftedArgs);
    } ...
```

注意 `caller` 是 `IMPL_LOOKUP.in(callerClass)`：BSM 拿到的 `Lookup` 拥有调用类（包含 `invokedynamic` 指令的那个类）的完整私有访问权限，因此 `LambdaMetafactory` 能访问调用类的 private 方法来实现 `this::privateMethod`。同时这里用 `invokeBasic` 直接以 BSM 的 exact type 调用，省掉 `invoke` 的适配开销（`BootstrapMethodInvoker` 在调用前已保证实参类型与 BSM 签名匹配）。

`BootstrapMethodInvoker` 也支持「拉模式」（BSM 只声明 `(Lookup, BootstrapCallInfo)` 两个参数，由 BSM 主动向 VM 要静态参数，见 `BootstrapCallInfo` / `VM_BSCI`）；目前 `isPullModeBSM` 返回 `false`，该能力只在内部保留。异常约定：BSM 抛出的 `Error` 或 `Throwable` 由 `CallSite.makeSite` 包装成 `BootstrapMethodError`（JVMS 6.5 规定），并带上原始异常作为 cause。

## Common Bootstrap Methods in the JDK

### LambdaMetafactory: Runtime Implementation of Lambdas and Method References

javac 对 lambda 表达式与方法引用的编译产物是：一个 `invokedynamic` 指令 +（如需捕获）一个生成实例的合成方法；BSM 是 `LambdaMetafactory.metafactory`（或带额外标志的 `altMetafactory`）。它的入参除了三个标准参数外，还有三个静态参数：`interfaceMethodType`（函数式接口方法的签名）、`implementation`（指向 lambda 体的 `MethodHandle`）、`dynamicMethodType`（擦除后的 SAM 实例化签名）。

```java
public static CallSite metafactory(MethodHandles.Lookup caller,
                                   String interfaceMethodName,
                                   MethodType factoryType,
                                   MethodType interfaceMethodType,
                                   MethodHandle implementation,
                                   MethodType dynamicMethodType)
        throws LambdaConversionException {
    AbstractValidatingLambdaMetafactory mf;
    mf = new InnerClassLambdaMetafactory(Objects.requireNonNull(caller),
                                         Objects.requireNonNull(factoryType),
                                         Objects.requireNonNull(interfaceMethodName),
                                         Objects.requireNonNull(interfaceMethodType),
                                         Objects.requireNonNull(implementation),
                                         Objects.requireNonNull(dynamicMethodType),
                                         false,
                                         EMPTY_CLASS_ARRAY,
                                         EMPTY_MT_ARRAY);
    mf.validateMetafactoryArgs();
    return mf.buildCallSite();
}
```

`altMetafactory` 是通用版，把后三个参数打包在 `Object... args` 里，并在尾部追加 flags（`FLAG_SERIALIZABLE`、`FLAG_MARKERS`、`FLAG_BRIDGES`）以及可选接口/桥方法列表——**可序列化 lambda** 必须走它：

```java
public static final int FLAG_SERIALIZABLE = 1 << 0;
public static final int FLAG_MARKERS = 1 << 1;
public static final int FLAG_BRIDGES = 1 << 2;
```

`InnerClassLambdaMetafactory` 是真正的生成器。它先校验 SAM（`validateMetafactoryArgs`），再用 `ClassFile` API 拼出一个**隐藏类**（命名形如 `Outer$$Lambda`）：

- 隐藏类实现函数式接口；SAM 方法体把参数转发给 `implementation` 句柄（直接 `invoke` 或 `invokeExact`）；
- 若 `factoryType` 无参数，生成静态单例字段（`LAMBDA_INSTANCE_FIELD`），非捕获 lambda 每次调用返回同一个实例；
- 若需要序列化（`altMetafactory` 的 `FLAG_SERIALIZABLE`），额外生成 `writeReplace` 返回 `SerializedLambda`；
- 安全地发布并定义：用 `caller.makeHiddenClassDefiner(...).defineClass(..., classdata)` 定义隐藏类（nestmate、强加载器关联），**不进入普通类加载器命名空间**，随宿主类卸载。

```java
try {
    // this class is linked at the indy callsite; so define a hidden nestmate
    var classdata = useImplMethodHandle? implementation : null;
    return caller.makeHiddenClassDefiner(lambdaClassName, classBytes, lambdaProxyClassFileDumper, NESTMATE_CLASS | STRONG_LOADER_LINK)
                 .defineClass(!disableEagerInitialization, classdata);
} catch (Throwable t) {
    throw new InternalError(t);
}
```

`buildCallSite` 根据是否捕获分别返回：非捕获 lambda 用 `caller.findStaticGetter(innerClass, LAMBDA_INSTANCE_FIELD, ...)` 取单例并包成 `ConstantCallSite`；捕获 lambda 用构造器句柄 `asType(factoryType)` 包成 `ConstantCallSite`（每次调用构造一个新对象）。CDS 启用时，`spinInnerClass` 会先到 `LambdaProxyClassArchive` 里找已归档的 lambda 代理类，跳过运行时生成。

### StringConcatFactory: String Concatenation via invokedynamic

Java 9 起 `"a" + x + 1` 由 javac 编译为 `invokedynamic` + `StringConcatFactory.makeConcatWithConstants`。`recipe` 是一串模板：`\u0001` 表示「从动态参数按顺序取下一个」，`\u0002` 表示「取下一个静态常量」，其余字符原样出现在结果里。`makeConcat` 只是 `makeConcatWithConstants` 的简写（把 recipe 设为 `\u0001` 重复参数个数次）。

```java
public static CallSite makeConcat(MethodHandles.Lookup lookup,
                                  String name,
                                  MethodType concatType) throws StringConcatException {
    String recipe = "\u0001".repeat(concatType.parameterCount());
    return makeConcatWithConstants(lookup, name, concatType, recipe);
}

public static CallSite makeConcatWithConstants(MethodHandles.Lookup lookup,
                                               String name,
                                               MethodType concatType,
                                               String recipe,
                                               Object... constants)
    throws StringConcatException
```

`makeConcatWithConstants` 的源码流程：

1. 校验 `Lookup` 有 `PRIVATE` 权限（要访问 `String` 的私有构造器与 `StringConcatHelper` 内部方法）；
2. `parseRecipe` 把 recipe 拆成 `constantStrings`（参数之间与末尾的常量串）；
3. 参数槽位超过 `MAX_INDY_CONCAT_ARG_SLOTS`（200）直接抛异常（JVM 对静态参数个数有限制）；
4. 生成策略：先试 `makeSimpleConcat`（参数少时直接判空/单参数捷径），`HIGH_ARITY_THRESHOLD` 以内用 `generateMHInlineCopy` 在 Java 层拼一条 `MethodHandle` 组合树；参数量过大时退到 `InlineHiddenClassStrategy.generate` 生成隐藏类。最终结果统一包成 `ConstantCallSite`。

```java
MethodHandle mh = makeSimpleConcat(concatType, constantStrings);
if (mh == null && concatType.parameterCount() <= HIGH_ARITY_THRESHOLD) {
    mh = generateMHInlineCopy(concatType, constantStrings);
}
if (mh == null) {
    mh = InlineHiddenClassStrategy.generate(lookup, concatType, constantStrings);
}
mh = mh.viewAsType(concatType, true);
return new ConstantCallSite(mh);
```

`generateMHInlineCopy` 的核心思想与 `StringBuilder` 类似——先算出总长度与 coder，再逐段把参数写入一个 `byte[]`，最后用私有 `String(byte[], ...)` 构造器「零拷贝接管」该数组；区别是它全部用 `MethodHandles.filterArguments` / `filterArgumentsWithCombiner` 组出句柄树，JIT 内联后等价于手写拼接代码，省掉了 `StringBuilder` 的中间缓冲区和多次扩容。

### ConstantBootstraps and Dynamic Constants (condy)

`CONSTANT_Dynamic_info`（动态常量，JEP 309 / JDK 11）与 `invokedynamic` 共用引导方法机制，但 BSM 返回的是一个常量值（`null`、`int`、`String`、`Class` 等），由 JVM 进入常量池缓存。它的调用入口是 `MethodHandleNatives.linkDynamicConstant` → `ConstantBootstraps.makeConstant`：

```java
static Object makeConstant(MethodHandle bootstrapMethod,
                           // Callee information:
                           String name, Class<?> type,
                           // Extra arguments for BSM, if any:
                           Object info,
                           // Caller information:
                           Class<?> callerClass) {
    MethodType mt = bootstrapMethod.type();
    if (mt.parameterCount() < 2 ||
        !MethodHandles.Lookup.class.isAssignableFrom(mt.parameterType(0))) {
        throw new BootstrapMethodError(
                "Invalid bootstrap method declared for resolving a dynamic constant: " + bootstrapMethod);
    }

    return BootstrapMethodInvoker.invoke(
            type, bootstrapMethod, name, type, info, callerClass);
}
```

`ConstantBootstraps` 是 JDK 自带的一组通用 condy BSM：

| 方法 | 作用 |
| :-- | :-- |
| `nullConstant` | 返回 `null`（只接受引用类型） |
| `enumConstant` | 按 `name` 取枚举常量，用于 `switch` over enum 的 condy 形式 |
| `getStaticFinal` | 取某个类的 `static final` 字段值（可带 `declaringClass`，默认是 `type`），实现「常量折叠/别名」 |
| `invoke` | 调用给定 `MethodHandle`（可带静态参数）得到常量（JDK 15 起） |
| `explicitCast` | 对 `value` 做与 `MethodHandles.explicitCastArguments` 一致的显式转换（JDK 15 起） |
| `fieldVarHandle` / `staticFieldVarHandle` / `arrayVarHandle` | 以 condy 方式产生 `VarHandle` 常量 |

JDK 25 的 `javac` 自身已经用 condy 表达一些常量：例如 `switch` 对枚举的映射、`@Stable static final` 常量的间接引用等。与 `invokedynamic` 的差别是 condy **只解析一次并缓存值**，不会像调用点那样承载可变目标；它适合把「需要引导期计算一次、之后当普通常量加载」的东西塞进常量池。

### Other JDK BSMs: Records and Pattern-Matching switch

- **`java.lang.runtime.ObjectMethods.bootstrap`**：javac 为 `record` 生成的 `equals` / `hashCode` / `toString` 不是手写方法，而是 `invokedynamic`；BSM 接收 `recordClass`、用 `;` 连接的组件名 `names`、以及各组件 getter 的 `MethodHandle...`，在引导期生成对应句柄（`equals` 做字段逐一比较、`hashCode` 用 `Objects.hash` 组合、`toString` 用模板拼接）。同一个 BSM 还可通过 condy（`type` 为 `MethodHandle.class`）返回 `MethodHandle`。
- **`java.lang.runtime.SwitchBootstraps`**（JDK 21，JEP 441 模式匹配 switch）：`typeSwitch(lookup, invocationName, invocationType, Object... labels)` 链接「按类型/常量匹配并返回 case 序号」的调用点；`enumSwitch` 用于枚举 switch。它们的内联缓存和类型校验都在 `SwitchBootstraps` 中用 `MethodHandle` 组合实现，不依赖 `tableswitch` / `lookupswitch` 指令。

## VarHandle Relationship

`VarHandle` 是 `java.lang.invoke` 家族里专门做**字段/数组元素原子访问**的句柄：它不是 `MethodHandle` 的子类（`VarHandle` 单独一个抽象类），但每个访问模式（`get` / `set` / `compareAndSet` / `getAndAdd` / `compareAndExchange` …）都对应一个签名多态方法，`VarHandleGuards` / `MethodHandles.varHandleInvoker` 把调用转成内部的 `MethodHandle`。源码上的对应关系是：`VarHandle` 的访问模式方法同样标注 `@PolymorphicSignature`、由 `MethodHandles.Lookup.findVarHandle` 创建、由 `Invokers` 的 `VH_INV_EXACT` / `VH_INV_GENERIC` 调用器处理。具体语义（内存序、`acquire/release/opaque` 模式、字段对齐）见 [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)。

## Common Pitfalls

- **`invokeExact` 不能靠自动装箱对齐签名**：`mh.invokeExact(1)` 如果句柄类型是 `(long)void`，调用点描述符是 `(I)V`，直接抛 `WrongMethodTypeException`，必须显式写成 `(long) 1` 或用 `invoke`。
- **返回值必须显式转换**：`int n = (int) mh.invokeExact(...)`；漏掉强转且写 `Object o = mh.invokeExact(...)` 时，调用点返回类型就变了，同样 `WrongMethodTypeException`。
- **`invoke()` 不是「慢但万能」**：它允许的转换受 `MethodType.isConvertibleTo` 约束（例如不允许 `long` → `int` 的窄化、不允许无故增删参数个数），且会额外生成适配句柄；热路径仍应使用精确类型 + `invokeExact`。
- **`Lookup` 权限不会随句柄传播**：一个句柄一旦由有权限的 `Lookup` 创建，谁拿到都能调用，所以不要把包含 private 访问的句柄暴露给不可信代码（模块边界下尤其如此）。
- **可变 `CallSite` 的可见性**：`MutableCallSite.setTarget` 不保证其他线程立即看到，需要跨线程同步时用 `VolatileCallSite` 或自己 `syncAll`；`ConstantCallSite` 调用 `setTarget` 直接抛 `IllegalStateException`。
- **句柄可能导致类加载器无法卸载**：除 `asType` 的 `SoftReference` 缓存外，长期持有指向应用类的 `MethodHandle`（例如静态 `Map<Class<?>, MethodHandle>`）也会阻止卸载；需要时用 `WeakHashMap` 或 `ClassValue`。
- **不要把 `MethodHandle` 当真反射替代**：需要动态发现方法名、动态改签名时反射或 `MethodHandles.Lookup` + `MethodType` 组合仍要写不少代码；`MethodHandle` 的强项是「签名固定、调用点热」的场景（框架分发、生成代码、适配层）。
- **`MethodHandles.privateLookupIn` 失败先查 opens/read**：模块系统下要求目标包对调用方模块 `opens`（不是 `exports`），且被调用方法不能是 primitive/array 类。

## Version Changes

| 版本 | 变化 | 说明 |
| :-- | :-- | :-- |
| JDK 7 | JSR 292：`invokedynamic`、`MethodHandle`、`MethodType`、`CallSite`、`MethodHandles.Lookup` | 初始 API；`LambdaMetafactory` 随后以内部 API 形式引入 |
| JDK 8 | `LambdaMetafactory` 正式支持 lambda / 方法引用；`MethodHandle.asType` 缓存 | lambda 编译产物从匿名类转为 `invokedynamic` |
| JDK 9 | `StringConcatFactory` 替换 `StringBuilder` 拼接；`MethodHandles.privateLookupIn`；`VarHandle` 随 JEP 193 进入 | `Lookup` 引入 `MODULE` / `UNCONDITIONAL` 位；`String` 拼接改为 indy |
| JDK 11 | `ConstantBootstraps` 与 `CONSTANT_Dynamic`（JEP 309） | condy 成为 JVM 标准常量形式 |
| JDK 15 | 隐藏类（JEP 371）取代 VM anonymous class；`ConstantBootstraps.invoke` / `explicitCast` | lambda 代理类改为隐藏类实现（源码中 `makeHiddenClassDefiner`） |
| JDK 16 | `record` 的 `ObjectMethods` 引导；`Lookup.ORIGINAL` | record 的 `equals`/`hashCode`/`toString` 用 indy 实现 |
| JDK 21 | `SwitchBootstraps.typeSwitch` / `enumSwitch`（JEP 441 模式匹配 switch） | switch 类型分发改由 BSM 实现 |
| JDK 22 | FFM 终版（JEP 454）：`Linker.downcallHandle` / `upcallStub` 返回 `MethodHandle`；`NativeMethodHandle` | 方法句柄成为 Java 调 native 的正式入口 |
| JDK 25 | 无破坏性变更；`MethodHandle` 仍为 sealed，允许的实现类同上 | 基线 `jdk-25.0.5-ga` |

## Links

- [Basic](/docs/CS/Java/JDK/Basic/Basic.md)
- [Lambda](/docs/CS/Java/JDK/Basic/Lambda.md)
- [Reflection](/docs/CS/Java/JDK/Basic/Reflection.md)
- [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)
- [JVM Method](/docs/CS/Java/JDK/JVM/Method.md)
- [FFM](/docs/CS/Java/JDK/Basic/FFM.md)

## References

1. [java.lang.invoke package (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/package-summary.html)
2. [MethodHandle (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/MethodHandle.html)
3. [The Java Virtual Machine Specification, SE 25: 6.5 invokedynamic](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html#jvms-6.5.invokedynamic)
4. [JEP 193: Variable Handles](https://openjdk.org/jeps/193)
5. [JEP 309: Dynamic Class-File Constants](https://openjdk.org/jeps/309)
6. [JEP 371: Hidden Classes](https://openjdk.org/jeps/371)
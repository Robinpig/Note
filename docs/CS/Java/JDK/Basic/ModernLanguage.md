## Introduction

Java 14–25 把一批「语法糖」做成了语言正式特性：**Switch 表达式、文本块、Records、Sealed Classes、模式匹配（`instanceof` / `switch` / Record Patterns）、未命名变量、模块导入与紧凑源文件**。它们的共同点是：**源码写法更短，但 JVM 只认识 class 文件里的类、字段、方法、属性与 `invokedynamic`**——`record` 是继承了 `java.lang.Record` 的 `final` 类，`sealed` 落成 `PermittedSubclasses` 属性，模式匹配 `switch` 落成 `invokedynamic` 引导方法，文本块在编译期就是普通 `String` 常量。

本页按「语法 → 编译器生成什么 → 运行时如何校验」讲清楚这条转换链，版本口径为 JDK 25 LTS；逐版本的发布编年史见 [New](/docs/CS/Java/JDK/New.md)，class 文件属性本身见 [ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md)。

## Records

### Declaration and Semantics

`record` 声明一个**透明、不可变的数据载体**：编译器把它展开成 `final` 类，隐式继承 `java.lang.Record`，为每个组件生成 `private final` 字段、同名访问器（不是 `getXxx()`）、规范构造器，以及 `equals` / `hashCode` / `toString`。

```java
public record Point(int x, int y) { }
```

展开后的关键约束：

- 类**隐式 `final`**，不能 `extends` 其它类（`Record` 已是父类），可以实现接口；
- 组件列表就是状态的全部——**不能再声明实例字段**（静态字段可以）；
- 访问器就是组件名 `x()` / `y()`，没有 `getX()`；
- 可以声明额外方法、静态工厂、构造器；嵌套 record 隐式 `static`；
- 反射侧由 `Class.isRecord()` / `Class.getRecordComponents()` 与 `java.lang.Record` 暴露，注解处理器和序列化框架据此识别「组件模型」。

`java.lang.Record` 本身只有组件无关的构造器与抽象方法契约：

```java
public abstract class Record {
    protected Record() {}
    // equals / hashCode / toString 的规范由 JLS 8.10.3 给出
}
```

### Compact Constructors

要校验或规范化参数，写在**紧凑构造器**里：参数列表隐式来自组件，赋给字段由编译器在构造器末尾自动补齐。

```java
public record Range(int lo, int hi) {
    public Range {
        if (lo > hi) {
            throw new IllegalArgumentException("lo > hi");
        }
    }
}
```

与普通构造器相比，紧凑构造器不能给字段赋值（字段赋值由编译器生成），但可以改写形参；若需要做字段级归一化，用规范构造器显式重写全部组件。反序列化 record 时会调用规范构造器，因此这里的不变量校验在反序列化路径同样生效——这是 record 相比普通 `Serializable` 类更安全的一点，也是 record **不能**用 `writeObject` / `readObject` 定制序列化的原因（序列化按组件进行，细节见 [serialize](/docs/CS/Java/JDK/Basic/serialize.md)）。

### Generated Methods and ObjectMethods

`equals` / `hashCode` / `toString` 不是直接写死在每个 record 的字节码里，而是 `javac` 生成一个 `invokedynamic` 调用，指向 `java.lang.runtime.ObjectMethods.bootstrap`：

```java
public static Object bootstrap(MethodHandles.Lookup lookup, String methodName, TypeDescriptor type,
                               Class<?> recordClass, String names, MethodHandle... getters) throws Throwable
```

引导参数包含 record 类、组件名列表与各组件访问器句柄，引导方法按 `methodName`（`"equals"` / `"hashCode"` / `"toString"`）生成对应实现。这样做有三点后果：

1. **运行期生成逻辑**：`equals` / `hashCode` / `toString` 由运行期按组件动态合成，而不是每类复制一份字节码；
2. **数组组件按引用比较**：生成的 `equals` 对引用类型组件调用 `Objects.equals`，对数组来说仍是引用比较——record 里有数组组件时，值相等的直觉不成立；
3. **toString 可读**：输出形如 `Point[x=1, y=2]`（组件名来自引导参数）。

### Serialization

record 的序列化是**组件级**的特殊路径：`ObjectOutputStream` 写组件值，反序列化找规范构造器并用组件值重建对象。因此：

- 组件校验（上面 `Range` 的构造器）在反序列化时仍会执行；
- 自定义 `writeObject` / `readObject` / `readObjectNoData` 会被忽略，不能靠它们加钩子；
- 想限制不可信流，用流级 `ObjectInputFilter`（详见 [serialize](/docs/CS/Java/JDK/Basic/serialize.md)），不要依赖单个 record 的方法。

## Sealed Classes

### Sealed Hierarchy

`sealed` 把「谁能继承我」写进类型声明：`permits` 列出允许的直接子类，子类必须声明为 `final`、`sealed` 或 `non-sealed` 三者之一。

```java
public sealed interface Shape permits Circle, Rect, Polygon { }

public record Circle(double radius) implements Shape { }
public record Rect(double w, double h) implements Shape { }
public non-sealed class Polygon implements Shape { }
```

规则要点：

- 所有 permitted 子类必须**在编译期可见**：命名模块内同一模块即可，未命名模块必须在同一包；
- 子类必须紧邻声明为 `final` / `sealed` / `non-sealed`：`non-sealed` 表示「在这里重新打开继承」；
- `permits` 在子类与父类同文件时可省略，由编译器推断；
- sealed 只限制**直接子类型**的声明，不阻止运行时类层次因独立编译而漂移——这类漂移由模式匹配的 `MatchException` 兜底（见下文）。

### Runtime Enforcement

class 文件里对应的属性是 `PermittedSubclasses`（JEP 409 引入，class major 61 起支持）。JVM 在类加载的访问检查阶段验证继承合法性；HotSpot 的 `ClassFileParser::check_super_class_access` 在父类是 sealed 时调用 `has_as_permitted_subclass`，不在允许列表内直接抛出 `IncompatibleClassChangeError`：

```cpp
if (super_ik->is_sealed()) {
  stringStream ss;
  ResourceMark rm(THREAD);
  if (!super_ik->has_as_permitted_subclass(this_klass, ss)) {
    classfile_icce_error(ss.as_string(), THREAD);
    return;
  }
}
```

接口继承路径在 `check_super_interface_access` 做同样检查。反射侧对应 `Class.isSealed()` 与 `Class.getPermittedSubclasses()`（返回 `null` 表示非 sealed）。字节码增强工具改写类层次时，若新增了一个未获批的直接子类，就会在这里被 JVM 拒绝。

### Exhaustiveness

sealed 最大的收益是**编译期穷尽性检查**：`switch` 覆盖了全部 permitted 子类型（且子类型本身是 final 或无进一步需要覆盖的层次）时，可以不写 `default`。编译器据此保证「没有遗漏分支」；但这种保证依赖编译期看到的类型层次，**运行时层次若变化**（独立编译、类路径上替换了子类）可能走到 `MatchException`，JDK 21 起该异常专门用于「声明穷尽但运行时未匹配」的情况：

```java
public final class MatchException extends RuntimeException { ... }
```

其 javadoc 列出几种来源：独立编译导致的类层次 / 枚举常量集合在运行期与编译期不一致；嵌套 sealed 模式或嵌套 record 模式遇到 `null`；以及模式匹配隐式调用访问器时访问器抛出异常（原异常作为 cause 包装进 `MatchException`）。排查这类异常先检查**二进制兼容性**（是否把 `sealed` 的 permits 改了却未重编译调用方），而不是怀疑 switch 写错。

## Pattern Matching

### Pattern Matching for instanceof

`instanceof` 支持类型模式，匹配成功时把值绑定到模式变量，作用域按**流式作用域**（flow scoping）规则在「确定匹配」的位置生效：

```java
if (obj instanceof String s && !s.isEmpty()) {
    System.out.println(s.length());          // s 在这里确定匹配
}
if (!(obj instanceof String s)) {
    return;
}
System.out.println(s.length());              // 取反返回之后，s 同样确定匹配
```

模式变量不引入新的对象，只是一次带类型检查的绑定；它让「检查 + 强转」合并成一次，也顺带消除了 `ClassCastException` 的经典来源。JDK 16 终版（JEP 394）。

### Pattern Matching for switch

`switch` 的 `case` 支持类型模式、`null` 标签与守卫（`when` 子句）：

```java
static String describe(Shape s) {
    return switch (s) {
        case Circle c when c.radius() > 10 -> "big circle";
        case Circle c -> "circle";
        case Rect r -> "rect";
        case null -> "null";
        // 若 Shape 是 sealed 的，剩余子类型已穷尽时可不写 default
    };
}
```

语义要点：

- **选择器类型**：引用类型；`null` 默认抛 `NullPointerException`，要显式处理就写 `case null`（或 `case null, default -> ...`）；
- **支配性（dominance）**：更具体的模式必须写在更宽的模式之前，`case Object o` 放在具体类型之后会被编译器拒绝；
- **守卫不参与穷尽性**：`case Circle c when ...` 仍需要另一条无条件 `case Circle c`（或后续能覆盖它的分支），否则编译器认为 Circle 未覆盖；
- **穷尽性**：无 `default` 时，需选择器是 sealed / enum 等可枚举类型，且所有允许分支都覆盖；模式 `switch` 表达式必须穷尽；
- **基本类型模式**（JEP 455 / 507 系列）在 JDK 25 仍是预览特性，需 `--enable-preview`，生产口径按引用类型模式理解即可。

### Record Patterns

Record Patterns 把 record 的组件**解构**成模式变量，可以嵌套：

```java
record Line(Point a, Point b) { }

static int manhattan(Object o) {
    return switch (o) {
        case Line(Point(var x1, var y1), Point(var x2, var y2))
                -> Math.abs(x1 - x2) + Math.abs(y1 - y2);
        default -> -1;
    };
}
```

要点：

- record 模式按组件位置匹配，嵌套模式中的 `var` 由声明类型推断；
- 任何一层组件为 `null`（包括顶层为 `null`）时，record 模式**不匹配**，落入后续分支；若因此走到 header 声称的「穷尽」之外，抛 `MatchException`；
- 提取组件会隐式调用访问器，访问器抛出的异常被包装成 `MatchException`（cause 是原异常）；
- 泛型 record 的模式要写清类型实参，如 `Box<String>(var s)`；组件类型由类型实参确定，避免擦除后只能按 `Object` 匹配；与 sealed 结合时可用于「代数数据类型」式的穷尽分支。

### Compilation: SwitchBootstraps

模式 `switch` 不像枚举/整数 switch 那样直接编译成 `tableswitch`：`javac` 生成 `invokedynamic`，由 `java.lang.runtime.SwitchBootstraps.typeSwitch` 引导，把标签列表（`Class`、`String`、枚举描述符等）与选择器匹配，返回第一个命中标签的下标：

```java
public static CallSite typeSwitch(MethodHandles.Lookup lookup,
                                  String invocationName,
                                  MethodType invocationType,
                                  Object... labels)
```

返回的 `CallSite` 目标方法形如 `(selector, restartIndex) -> int`，`restartIndex` 让嵌套模式或守卫失败后从下一个标签继续匹配。纯枚举 switch 与模式混合时用 `SwitchBootstraps.enumSwitch`。这一层位于 `src/java.base/share/classes/java/lang/runtime/SwitchBootstraps.java`，读模式匹配性能与调用点缓存时从它入手。

## Switch Expressions

Switch 表达式（JEP 361，JDK 14 终版）把 `switch` 从语句提升为表达式，并引入 `->` 箭头分支：

```java
int days = switch (month) {
    case FEBRUARY -> 28;
    case APRIL, JUNE, SEPTEMBER, NOVEMBER -> 30;
    case JANUARY, MARCH, MAY, JULY, AUGUST, OCTOBER, DECEMBER -> 31;
    default -> throw new IllegalArgumentException("bad month");
};
```

- 箭头分支**不贯穿**（不需要 `break`），多个标签用逗号分隔；
- 分支可以是表达式，或块 + `yield` 产出值：
  ```java
  case JANUARY -> {
      int base = 31;
      yield base;
  }
  ```
- switch 表达式必须穷尽：enum 覆盖全部常量、sealed 覆盖全部允许子类型，或用 `default` 兜底；
- 传统冒号语法仍可用于语句，但在 switch 表达式中给值仍用 `yield`；箭头分支既不贯穿，也不能靠多条语句「落穿」到下一个标签——块分支要在末尾显式 `yield`。

## Text Blocks

文本块（JLS 3.10.6，JEP 378，JDK 15 终版）用 `"""` 包多行字符串，编译器在**编译期**把它按缩进规则处理成普通 `String` 常量：

```java
String json = """
        {
          "name": "rob",
          "lang": "Java 25"
        }
        """;
```

语义要点：

- **起始 `"""` 后必须换行**，换行前的空白不进入内容；闭合 `"""` 的位置参与缩进计算；
- **附带空白（incidental whitespace）**被去掉：所有非空行与闭合定界符的公共前导缩进被剥离，行尾空格被剥掉；
- `\s` 表示一个不被剥离的空格，`\` 接换行可续行，`\"` 可避免三引号提前结束；
- 它只是 `String` 字面量的另一种写法，产出的常量进入常量池，不引入运行时对象或新类型；格式化仍在运行期用 `String.formatted` / `DateTimeFormatter` / 模板引擎完成。

## var and Local Type Inference

`var`（JEP 286，JDK 10）让**局部变量**的类型由初始化表达式在编译期推断，字节码里仍写具体类型，不是动态类型：

```java
var list = new ArrayList<String>();   // 推断为 ArrayList<String>
for (var entry : map.entrySet()) { ... }
```

限制：只能用于局部变量、try-with-resources 资源、for 循环变量；不能用于字段、方法参数/返回类型；没有初值、初值为 `null`、初值为数组初始化器都不能推；`var` 是受限制类型名，不是关键字，仍可作变量名/方法名。

## Unnamed Variables and JDK 25 Syntax

近几个版本的语法补充，生产上常遇到但容易只记得「写法」忘了语义：

- **未命名变量 `_`**（JEP 456，JDK 22 终版）：用于局部变量、`for` 循环变量、`try` 资源、`catch` 参数、Lambda 参数和模式变量，表示「这里占位但不使用」；同一个作用域可以重复写 `_`，但**不能读取 `_` 的值**，它只是比 `ignored` 更能表达意图。
- **模块导入声明**（JEP 511，JDK 25 终版）：`import module java.base;` 会导入该模块导出的所有公共顶层类型，省去逐个写出模块内多个包的 `import`；若两个模块导出同名简单类，编译器要求显式确认；它只影响编译期的名字可见性，不改写模块依赖图（`module-info.class` 不因此多出 `requires`）。
- **紧凑源文件与实例 `main`**（JEP 512，JDK 25 终版）：单文件程序可以省略类声明和 `public static void main(String[])`，直接写顶层方法与字段，用 `java Hello.java` 运行；编译器补出隐式类并自动导入 `java.base`，适合教学与脚本，不改变已有类声明的编译模型。
- **灵活构造器体**（JEP 513，JDK 25 终版）：允许在显式构造器调用 `super(...)` / `this(...)` 之前写校验与预处理语句；这段「早期构造上下文」不能用 `this` 访问正在构造的实例或调用其方法，但可以给同类中没有初始化器的字段赋值，也可以访问外部类实例，常用来在把参数交给父类构造器前先做校验。

## Version Baseline

本页默认值以 **JDK 25 LTS** 为准，特性按引入版本标注：

| 特性 | 终版 / 状态 | JDK | JEP |
| :-- | :-- | :-- | :-- |
| Switch 表达式 | 终版 | 14 | [JEP 361](https://openjdk.org/jeps/361) |
| 文本块 | 终版 | 15 | [JEP 378](https://openjdk.org/jeps/378) |
| Records / `instanceof` 模式 | 终版 | 16 | [JEP 395](https://openjdk.org/jeps/395) / [JEP 394](https://openjdk.org/jeps/394) |
| Sealed Classes | 终版 | 17 | [JEP 409](https://openjdk.org/jeps/409) |
| Record Patterns / `switch` 模式匹配 | 终版 | 21 | [JEP 440](https://openjdk.org/jeps/440) / [JEP 441](https://openjdk.org/jeps/441) |
| 未命名变量与模式（`_`） | 终版 | 22 | [JEP 456](https://openjdk.org/jeps/456) |
| 模块导入声明 | 终版 | 25 | [JEP 511](https://openjdk.org/jeps/511) |
| 紧凑源文件与实例 `main` | 终版 | 25 | [JEP 512](https://openjdk.org/jeps/512) |
| 灵活构造器体 | 终版 | 25 | [JEP 513](https://openjdk.org/jeps/513) |
| 基本类型模式 | 预览 | 25 | JEP 507 系列 |

升级提示：record / sealed / 模式匹配的 class 文件版本分别对应 major 60 / 61 / 65；旧版 ASM、Javassist 或注解处理器可能无法解析 `Record`、`PermittedSubclasses` 属性，升级 JDK 时同步升级字节码库（见 [ASM](/docs/CS/Java/JDK/ASM.md)）。

## Common Pitfalls

- **record 组件是数组**：生成的 `equals` / `hashCode` 仍按引用比较数组，两个内容相同的 `int[]` 不等于；需要值语义时改写 `equals` / `hashCode` 或避开数组组件。
- **把 record 当可继承的基类**：record 隐式 `final`，要扩展行为用接口默认方法或组合；要可变状态就别用 record。
- **以为 sealed 阻止一切继承**：`non-sealed` 子类可以继续被任意继承；sealed 只约束直接子类的声明，不阻止运行期类层次漂移。
- **模式 switch 漏掉 `null`**：选择器为 `null` 时默认 NPE；需要把 `null` 当合法分支时显式写 `case null`。
- **穷尽性不等于运行时安全**：只改 sealed 的 permits 而不重编译调用方、或嵌套 record 组件为 `null`，都会落到 `MatchException`；把它当成 `NoSuchElementException` 式的兜底异常处理，而不是「不可能发生」。
- **在 `instanceof` 之后重复强转**：模式变量已经在作用域内，强转是多余且制造 `ClassCastException` 风险的操作。
- **文本块缩进算错**：闭合 `"""` 与内容的相对缩进决定剥离量，粘贴代码时用 `\s` 保留需要的尾空格，用 `\` 续行。
- **`var` 用于公共 API 或字段**：`var` 仅限局部变量；公共方法签名里写具体类型，避免阅读者看不到类型。

## Links

- [JDK basics](/docs/CS/Java/JDK/Basic/Basic.md)
- [Object](/docs/CS/Java/JDK/Basic/Object.md) — 对象模型与 `equals` / `hashCode` 契约
- [ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md) — `Record` / `PermittedSubclasses` 属性与 class 文件结构
- [enum](/docs/CS/Java/JDK/Basic/enum.md) — 枚举与模式 `switch` 的配合
- [Lambda](/docs/CS/Java/JDK/Basic/Lambda.md) — `invokedynamic` 与函数式接口
- [New](/docs/CS/Java/JDK/New.md) — 逐版本 JEP 编年史

## References

1. [The Java Language Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jls/se25/html/) — §8.10 Record Classes, §8.11 Sealed Classes, §14.30 Patterns
2. [JEP 395: Records](https://openjdk.org/jeps/395)
3. [JEP 409: Sealed Classes](https://openjdk.org/jeps/409)
4. [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441)
5. [JEP 440: Record Patterns](https://openjdk.org/jeps/440)
6. [JEP 378: Text Blocks](https://openjdk.org/jeps/378)
7. [JEP 361: Switch Expressions](https://openjdk.org/jeps/361)
8. [JEP 394: Pattern Matching for instanceof](https://openjdk.org/jeps/394)
9. [Java SE 25 API: java.lang.Record](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html)
10. [Java SE 25 API: java.lang.runtime.SwitchBootstraps](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/runtime/SwitchBootstraps.html)
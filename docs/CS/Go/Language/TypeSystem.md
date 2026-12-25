## Introduction

Go 的类型系统不靠继承、重载或显式 `implements` 搭建，而是由「定义类型 vs 别名、方法集、嵌入、隐式接口、可比较性、内存布局、初始化顺序」这几组规则组合而成。这些规则决定了 API 的形态、接口何时被满足、值何时被复制、对象在内存里如何排列；不理解它们，后面并发、运行时与反射里的很多现象都会被误判成"编译器 bug"。

本文是语言与类型册群（L1）的骨架页，讲清类型系统本身的规则与边界；具体运行时实现分别见 [struct](/docs/CS/Go/Language/struct/struct.md)、[interface](/docs/CS/Go/Language/struct/interface.md)、[array](/docs/CS/Go/Language/struct/array.md)、[map](/docs/CS/Go/Language/struct/map.md) 与 [Pointer](/docs/CS/Go/Language/Pointer.md)，泛型与迭代器见 [Generics](/docs/CS/Go/Language/Generics.md)。

## Defined Types and Aliases

Go 的 `type` 声明有两种语义，差别是整棵类型系统的地基：

```go
type MyInt int        // 定义类型：新类型，与 int 不兼容，不继承 int 的方法
type AliasInt = int   // 别名：与 int 完全同一，只多了一个名字
```

- **定义类型**（defined type）：拥有新的类型标识；底层类型（underlying type）决定它支持的运算符与表示，但方法集从零开始，不会继承底层类型已有的方法。`type MyInt int` 上可以定义自己的 `String()` 方法，而 `int` 不会有。
- **别名**（alias）：`AliasInt` 与 `int` 是同一个类型，方法集、可赋值性、类型断言完全等价；别名常用来做渐进重构与跨包导出。Go 1.24 起允许带类型参数的别名，例如 `type Set[T comparable] = map[T]struct{}`，它本身不创建新类型，只是给实例化后的类型起名字。
- 类型转换 `T(v)` 的合法性与底层类型有关：底层类型相同且至少一方不是定义类型时可转；指针、chan、func 等还要满足各自的可转换规则。接口转换在运行时检查动态类型。

方法只能定义在**本包内的定义类型**上，不能给 `int`、`[]byte` 或其它包的类型直接加方法；需要扩展时用定义类型包装（`type MyInt int`）或嵌入。

## Method Sets and Receivers

方法集决定一个类型是否满足接口，也决定值/指针能否调用某个方法：

| 接收者形式 | 方法属于 `T` 的方法集 | 方法属于 `*T` 的方法集 |
| :--- | :--- | :--- |
| `func (t T) M()` | 是 | 是 |
| `func (t *T) M()` | 否 | 是 |

由此推出几条日常规则：

- 值 `t` 可寻址时，编译器会自动取地址调用 `(*T).M()`；但把 `T` 值装进接口时，接口的方法集只包含值接收者方法，因此**只有 `*T` 实现的方法时，`T` 值不满足该接口**。
- `*T` 能调用 `T` 的值接收者方法，但方法内部拿到的是 `*T` 解引用后的副本（除非方法自己取址），修改不会回写。
- 同一类型的方法接收者风格应统一：混合值/指针接收者会导致"有时满足接口、有时不满足"以及复制锁的问题。
- 嵌入字段的方法会被提升到外层类型的方法集中；外层可以覆盖（shadow）提升方法。接口实现看的是完整方法集，嵌入一个实现了接口的类型会让外层也满足该接口，这一点常被无意中触发。

## Embedding and Composition

Go 用组合而不是继承复用行为：

```go
type Logger struct{ prefix string }

func (l Logger) Log(s string) {}

type Service struct {
    Logger          // 嵌入具体类型：字段名是 Logger，提升 Log 方法
    *http.Client    // 嵌入指针类型：提升 *http.Client 的方法
    io.Writer       // 嵌入接口：提升接口方法，但调用前必须赋值，否则 nil panic
}
```

- 嵌入字段在类型内部有一个以类型名命名的字段（`Service.Logger`）；外层可以直接访问提升的字段与方法。
- 选择器解析按"深度优先、浅层遮蔽深层"：同名字段/方法在最近深度出现即生效；同一深度出现两个同名成员则编译期歧义错误，必须显式写 `s.Logger.Log`。
- 嵌入接口不会自动带来实现：`Service` 满足 `io.Writer` 只是因为嵌入的 `io.Writer` 提供了 `Write` 方法，运行时如果该字段为 nil 调用会 panic。
- 嵌入不是 `is-a`：`Service` 不能赋给 `Logger` 类型变量；需要接口抽象时显式定义接口。嵌入适合复用实现细节，不适合表达继承层级。

## Interfaces and Implicit Satisfaction

Go 的接口是**结构化、隐式实现**的：只要类型的方法集包含接口声明的全部方法，就自动满足接口，无需声明。接口的定义位置也有惯例：

- 接口应由**使用方**定义，描述"我需要什么"；实现方返回具体类型，让调用方按需抽象。接口越大越难被复用，Go 标准库的接口通常只有 1~3 个方法（`io.Reader`、`error`、`fmt.Stringer`）。
- 接口零值 `nil`；接口值由动态类型（`itab`/`_type`）和动态值指针组成。**值为 nil 的指针装进接口后，接口本身不为 nil**，这是 `err != nil` 却打印成 `<nil>` 的根源，详见 [interface](/docs/CS/Go/Language/struct/interface.md)。
- 接口方法不能带类型参数；1.27 的泛型方法不能用于实现接口方法。接口可以作为类型约束（constraint）使用，此时它的类型集（type set）而不是方法集参与泛型检查，见 [Generics](/docs/CS/Go/Language/Generics.md)。
- 空接口 `any`（`interface{}` 的别名，1.18 起）不声明方法，所有类型都满足；但 `any` 不传递任何静态信息，能用具体类型或受限接口表达时不要退回 `any`。

## Comparability and `comparable`

`==` 与 `!=` 的规则按类型分：

- 基本类型（除 `func`、`map`、`slice` 外）可比较；`struct` 按字段逐个比较，`array` 按索引逐个比较（任一元素不可比较则整个类型不可比较）。
- 接口值可比较，但比较时先比较动态类型；若动态类型不可比较（例如底层是 slice），运行期会 panic，而不是编译错误。
- 指针比较的是地址；`chan`、`func` 只能与 `nil` 比较（func 只能与 nil 比，不能两个 func 比）。
- map 的键类型必须可比较；放进 map 的键不能是 slice/map/func，也不能是含这些字段的 struct。

`comparable` 是 Go 1.18 引入的预声明约束，表示可比较的类型；Go 1.20 起普通接口类型（如 `any`）也可以满足 `comparable`（语言规范放宽了"严格可比较"限制）。但要注意：`comparable` 约束只保证**语言层面允许比较**，把 `any` 作为类型实参实例化后，运行期仍可能因为动态类型是 slice 而在 `==` 上 panic；需要泛型 map key 时优先用具体约束（如 `~int | ~string`）避免这个坑。

## Zero Values, Conversions, and Copies

- 零值：`bool=false`、数值 `0`、`string=""`、指针/接口/slice/map/chan/func 为 `nil`、struct 为各字段零值、array 为各元素零值。Go 没有未初始化变量，`make` 用于 slice/map/chan 的初始化并指定容量/缓冲区。
- 转换 `T(x)` 与赋值：定义类型之间需显式转换；接口到具体类型需类型断言 `x.(T)`（逗号 ok 形式避免 panic）；类型 switch 按动态类型分支。
- 赋值、传参、返回、赋值给接口、放进 slice/map 都会复制值（接口里复制的是值本身或指针）；slice/map/chan/func/interface 的"复制"复制的是头/引用，底层数据仍共享——这就是值语义与引用头并存的根源，详见 [array](/docs/CS/Go/Language/struct/array.md) 与 [struct](/docs/CS/Go/Language/struct/struct.md)。
- 常量：无类型常量有更高精度，按上下文取类型；`iota` 在每个 `const` 块内从 0 开始，每个 ConstSpec 递增一次；常量表达式在编译期求值，溢出是编译错误。

## Package Initialization Order

包级变量初始化与 `init()` 的顺序在 Go 1.21 之后有明确规范：

1. 按依赖关系排序：被导入的包先于导入者初始化；同一包内变量按**依赖顺序**初始化，不单纯按源码出现顺序；
2. 变量初始化完成后执行该包的 `init()` 函数（可以多个）；
3. 同一个程序里多个包之间，初始化顺序按导入路径字典序（1.21 起规范明确），但不要写依赖这个顺序的业务逻辑；
4. `main` 包的 `init()` 之后才进入 `main.main`。

工程建议：`init()` 只做无副作用、无网络/文件依赖的注册；需要错误处理或可测试的初始化用显式构造函数，并在 `main` 里按依赖顺序调用。

## Layout and Representation

类型系统决定了值语义，布局则由编译器按对齐规则计算：

- 每个字段按其类型对齐要求对齐，编译器在字段之间插入 padding；结构体大小是最大对齐的整数倍。调整字段顺序可减少 padding，但不要为省几个字节破坏可读性。
- 空结构体 `struct{}` 大小为 0，常用作集合值或信号；但它作为字段/数组元素时的地址可能与其它零大小对象相同，依赖唯一地址时要小心。
- 1.19 起 `sync/atomic` 的 `Int64`/`Uint64` 等类型在 32 位平台也会自动保证 64 位对齐；自己用 `unsafe` 做原子操作时要确保对齐。
- `unsafe.Sizeof`/`Alignof`/`Offsetof` 可测真实布局，但依赖布局的代码必须配跨平台测试，并在 Go 版本升级时复核（1.22 起 GC 元数据布局调整也提示了内部布局会变）。

## Version Notes

| 版本 | 类型系统相关变化 |
| :--- | :--- |
| Go 1.18 | 引入类型参数与 `any`；`comparable` 作为预声明约束 |
| Go 1.20 | 普通接口类型可满足 `comparable`；切片转数组、`unsafe.String`/`SliceData` |
| Go 1.21 | 包初始化顺序按导入路径明确；`min`/`max`/`clear` 内建 |
| Go 1.24 | 支持带类型参数的泛型别名 |
| Go 1.27 | 泛型方法（方法可声明自己的类型参数）；`encoding/json/v2` 等标准库行为变化不影响类型规则 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [struct](/docs/CS/Go/Language/struct/struct.md)
- [interface](/docs/CS/Go/Language/struct/interface.md)
- [array](/docs/CS/Go/Language/struct/array.md)
- [Generics](/docs/CS/Go/Language/Generics.md)

## References

1. [The Go Programming Language Specification](https://go.dev/ref/spec)
2. [Effective Go](https://go.dev/doc/effective_go)
3. [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
4. [Go 1.21 Release Notes](https://go.dev/doc/go1.21)
5. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
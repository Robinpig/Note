## Introduction

Go 1.18 引入类型参数（type parameters）与约束（constraints），把"同一套算法适配多种类型"从 `interface{}` + 断言的运行时做法提升到编译期检查。Go 的泛型不是 C++ 模板式的全量单态化，也不是 Java 擦除式的装箱实现：编译器按 **GC shape** 做 stenciling，必要时通过 **字典（dictionary）** 传递类型元数据，在代码体积、编译速度与运行性能之间取折中。

本文覆盖泛型声明与约束、类型推断、实现模型、1.24 泛型别名与 1.27 泛型方法，以及 1.23 引入的迭代器协议（range-over-func / `iter`）。类型系统基础规则见 [TypeSystem](/docs/CS/Go/Language/TypeSystem.md)，接口运行时表示见 [interface](/docs/CS/Go/Language/struct/interface.md)。

## Type Parameters and Constraints

泛型声明在函数名或类型名后用方括号声明类型参数，每个类型参数带一个约束：

```go
func Map[T, U any](s []T, f func(T) U) []U {
	out := make([]U, 0, len(s))
	for _, v := range s {
		out = append(out, f(v))
	}
	return out
}

type Number interface {
	~int | ~int64 | ~float64
}

func Sum[T Number](xs []T) T {
	var total T
	for _, x := range xs {
		total += x
	}
	return total
}
```

约束本质上是一个**接口类型**，但它约束的是类型集（type set）而不是方法集：

- `any`：所有类型都满足；
- `comparable`：所有可比较类型（注意 1.20 起普通接口也可满足它，但运行期仍可能 panic，见 [TypeSystem](/docs/CS/Go/Language/TypeSystem.md)）；
- 方法约束：`interface{ String() string }` 要求类型有该方法；
- 类型集：`interface{ ~int | ~string }` 表示底层类型为 int 或 string 的所有类型；`~T` 表示"底层类型为 T"的定义类型也纳入，而不只精确类型 T；
- 联合中不能包含带方法或 `comparable` 的接口（类型集交集/并集有规范限制），约束接口也不能作为普通值类型使用（不能声明 `var x Number`，除非它不含类型集、只是普通方法接口）。

使用规则要点：

- 类型参数可作变量类型、map/slice/chan 元素、函数参数与返回值；不能用于方法接收者之外的结构体字段单独存在（如 `struct { T }` 不合法，需 `struct { v T }`）。
- 类型参数不能用于 `type T[P any] ...` 的递归实例化（不能无限嵌套）；可以引用自身，如 `type Tree[T any] struct { left, right *Tree[T]; val T }`。
- 泛型函数/类型在调用处实例化；编译器检查约束后生成代码。

## Type Inference

调用泛型函数时，类型实参可以从参数推断：

```go
func Zero[T any]() T { var z T; return z }

x := Map([]int{1, 2}, func(i int) string { return strconv.Itoa(i) })
// T 从 []int 推断为 int，U 从 f 的返回类型推断为 string
```

推断规则（简化）：

- 从函数实参类型与形参类型匹配中提取类型参数约束，支持多个参数联合推断；
- 可以推断元组的元素对应关系，但不支持高阶函数中"从返回值反推回调参数"的复杂推断；
- 推断失败时必须显式写出类型实参，如 `Map[int, string]` 或 `Zero[int]`；
- 类型推断不依赖约束的底层类型去猜测未出现的类型参数；少于 1.21 的旧版本推断能力更弱，团队升级时注意 `go.mod` 的 `go` 版本会影响语言行为。

## Implementation Model: GC Shape Stenciling and Dictionaries

Go 编译器的泛型实现通常被概括为 **GC shape stenciling + dictionary**：

- **stenciling（按形状生成实例）**：编译器不是为每个具体类型参数都复制一份机器码，而是按"GC shape"归类——指针形状相同的类型（如 `*int`、`*string`、`*T`）共享一份实例化代码；指针与值、不同大小/含指针布局的类型则属于不同 shape，需要分别生成。这样避免了 C++ 式代码膨胀。
- **dictionary（字典）**：同一 shape 内不同类型元数据（具体类型大小、对齐、方法表、GC 指针图、类型断言信息等）无法共用，编译期通过额外参数传入一个只读的 dictionary（静态数据对象），泛型代码在需要运行时操作（方法调用、`make`/分配、类型转换、map 访问等）时从字典取信息。
- **性能特征**：对简单类型参数操作（算术、切片遍历）生成的代码接近手写版本；通过约束接口调用方法、`map[T]V` 与反射型操作会多一次字典间接访问，通常仍优于 `interface{}` 装箱，但不必期待完全零开销。若热路径对性能敏感，用 benchmark 对比具体类型实现与泛型实现。
- **反射与调试**：实例化后的类型在运行时的 `_type` 名字形如 `pkg.Func[go.shape.int]`；`reflect.TypeOf` 看到的是实例化后的类型。`//go:linkname`/unsafe 依赖具体符号名时要注意 shape 命名不稳定，不应依赖。

在编译器源码中，`cmd/compile/internal/devirtualize.go` 的注释直接提到 `dictionary` 参数与 `go.shape` 类型，说明去虚化（devirtualization）与泛型字典的边界：对接口方法调用，如果类型是泛型 shape 且需要字典，去虚化要特别处理。这里只给出结论，细节以 `cmd/compile/internal` 下的 `dictionary`/`shape` 相关实现为准。

## Generic Types and Methods

泛型类型可带方法；在 Go 1.27 之前，方法只能使用所属类型声明的类型参数，不能有自己的类型参数：

```go
type Set[T comparable] map[T]struct{}

func (s Set[T]) Add(v T) { s[v] = struct{}{} }

// Go 1.27：方法可以声明自己的类型参数
func (s Set[T]) Map[U any](f func(T) U) []U {
	out := make([]U, 0, len(s))
	for v := range s {
		out = append(out, f(v))
	}
	return out
}
```

边界：

- 泛型方法的类型参数在方法名后的方括号中声明，调用时推断或显式写出，如 `s.Map[int]` 后跟参数 `f`；
- **接口方法不能声明类型参数**；泛型方法也不能用来实现接口方法（接口要求的方法没有类型参数，泛型方法的签名与接口不匹配）；
- 泛型方法的类型参数不能与接收者类型参数同名；方法内部不能引用接收者之外未声明类型参数；
- 1.27 泛型方法是语言特性，旧 `go.mod` 的 `go` 版本低于 1.27 时会报错，升级时需同步 `go` 行。

## Generic Type Aliases (Go 1.24)

1.24 起支持带类型参数的别名：

```go
type Set[T comparable] = map[T]struct{}
```

别名不创建新类型，只是给实例化类型一个更短的名字；它可以带类型参数、也可以引用其它泛型类型。用途主要是：

- 为复杂泛型组合提供可读别名，避免 API 签名里出现长串嵌套；
- 在重构时把旧类型名迁移到泛型类型而不破坏类型恒等性（别名两端是同一类型，方法集与可赋值性一致）；
- 注意别名不能定义新方法（方法只能定义在定义类型上），并且别名声明所在包不能给别名指向的其它包类型加方法。

## Iterators and Range-over-Func

Go 1.23 引入 range-over-func：`for ... range` 可以遍历"迭代器函数"，标准库 `iter` 把它固化为两个类型：

```go
type Seq[V any] func(yield func(V) bool)

type Seq2[K, V any] func(yield func(K, V) bool)
```

规则与用法：

- 迭代器函数接收一个 `yield` 回调；调用 `yield(v)` 推送一个元素，`yield` 返回 `false` 表示调用方提前 break/return，迭代器应停止；
- `for v := range seq` 等价于把循环体包装成 `yield` 传给 `seq`；`iter.Pull` 把推送式迭代器转成拉取式（`next, stop`），用于需要手动逐项读取或跨协程消费的场景；
- 标准库配合：`slices.All`/`slices.Values`/`slices.Backward`、`maps.Keys`/`maps.Values`/`maps.All`、`slices.Collect`、`maps.Collect`、`slices.Sorted`；`iter` 还定义了 `iter.Seq`/`iter.Seq2` 的常见组合；
- 副作用边界：迭代器不应重复 yield 同一个元素或调用已经退出的 `yield`；在 `yield` 返回 false 后继续执行用户代码可能违反迭代器契约。迭代器内的 goroutine 泄漏、锁持有与 panic 传播由实现者负责，`iter.Pull` 的 `stop` 必须被调用以释放资源；
- 性能：range-over-func 可能内联，但通过接口/函数值间接调用 `yield` 时会有开销；热路径可测量对比手写循环。

## Standard Library Collections

Go 1.21 起 `slices`、`maps`、`cmp` 进入标准库，与泛型、迭代器组成现代集合工具箱：

| 包 | 常用能力 | 注意 |
| :--- | :--- | :--- |
| `slices` | `Clone`、`Equal`、`Sort`/`SortFunc`、`Contains`、`Index`、`Delete`、`Compact`、`BinarySearch` | `Delete`/`Compact` 会置零被删元素（避免引用泄漏）；排序使用 `cmp.Ordered` 或自定义比较函数 |
| `maps` | `Clone`、`Equal`、`Keys`/`Values`（返回迭代器）、`Collect`、`Copy` | 遍历顺序仍随机；`maps.Keys` 返回的是迭代器而不是切片，需要切片用 `slices.Collect(maps.Keys(m))` |
| `cmp` | `Ordered` 约束、`Compare`、`Less`、`Or` | 与 `slices.Sort` 配合，不要自己重造比较器 |

旧代码里的 `sort.Slice`、手写 `contains`、手写 map 键收集可逐步替换，但注意 `slices.SortFunc` 的比较函数必须满足严格弱序，否则排序结果未定义。

## Limitations and Pitfalls

1. **不能给 `any` 做运算符**：类型参数约束为 `any` 时，函数体里对类型参数做 `+` 会编译失败，必须约束到 `~int | ~float64` 或接口方法。
2. **类型集里 `~T` 与 `T` 的区别**：`interface{ int }` 只接受 `int` 本身，`interface{ ~int }` 还接受 `type MyInt int`。
3. **`comparable` 不等于安全比较**：用 `any` 实例化的泛型 map 或 `==` 仍可能在运行期 panic。
4. **泛型方法不能实现接口**：需要多态行为时，接口方法只能使用接收者类型的类型参数，不能带方法级类型参数。
5. **不要把泛型当万能抽象**：只有存在多种类型共用同一算法、且接口/`any` 会造成装箱或重复代码时才引入泛型；单次使用的类型参数增加阅读成本。
6. **反射与 `unsafe` 看不到约束**：运行时只有实例化后的 shape 类型，没有类型参数的约束信息；依赖类型名的日志/序列化可能显示 `go.shape.*`。
7. **迭代器不是 channel**：`iter.Seq` 是同步回调，不会自动并发；需要并发消费时显式起 goroutine + channel，并处理取消与泄漏。

## Version Notes

| 版本 | 泛型/迭代器相关变化 |
| :--- | :--- |
| Go 1.18 | 类型参数、约束、`any`、`comparable`；泛型实现采用 GC shape stenciling + 字典 |
| Go 1.20 | 普通接口类型可满足 `comparable` |
| Go 1.21 | `slices`、`maps`、`cmp` 进入标准库；`min`/`max`/`clear` 内建 |
| Go 1.22 | `for i := range n`；循环变量每轮新建 |
| Go 1.23 | range-over-func 与 `iter` 包；`slices`/`maps` 增加迭代器函数 |
| Go 1.24 | 带类型参数的泛型别名 |
| Go 1.26 | 支持自引用泛型约束（`new(expr)` 等语言增强） |
| Go 1.27 | 新增泛型方法（方法可声明独立类型参数） |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [TypeSystem](/docs/CS/Go/Language/TypeSystem.md)
- [interface](/docs/CS/Go/Language/struct/interface.md)
- [Function](/docs/CS/Go/Language/Function.md)
- [Testing](/docs/CS/Go/Engineering/Testing.md)

## References

1. [The Go Programming Language Specification: Type parameters](https://go.dev/ref/spec#Type_parameter_declarations)
2. [Go Generics tutorial](https://go.dev/doc/tutorial/generics)
3. [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
4. [Go 1.23 Release Notes: range-over-func](https://go.dev/doc/go1.23)
5. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
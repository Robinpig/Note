## Introduction

Rust 的 trait 有两种：一种编译器替你检查（类型对不对、方法在不在），另一种只靠文档——**签名能约束形状，约束不了语义**。`Eq` 只要求你写一个 `fn eq`，它无法确认你写的真是等价关系；`Hash` 只要求一个 `u64`，它无法确认同一个值每次都给同一个数。这类 trait 的完整契约写在 std 文档里，违反了不会产生 `unsafe` 意义上的 UB，但会让标准库容器与算法给出**错误结果**——而且往往不报错。

本篇按"违反后最贵"的顺序排：先是 `Eq` + `Hash`（`HashMap` 直接查不到）、`Ord`（排序静默出错）、`Borrow`（借用查询失效），再是 `Copy`/`Clone`/`Drop` 三者的不变式与 `Default` 的语义责任，最后落到 `Deref`、`size_hint` 这类"违反会升级成 UB"的有牙齿契约。

`Eq`/`Hash`/`Ord` 的一致性问题的根源在类型设计，不在容器实现；容器只是把设计缺陷放大成线上事故。相关的浮点特例（`f64` 为什么没有 `Eq`）见 [Numeric_Semantics](/docs/CS/Rust/Numeric_Semantics.md)，`Borrow` 与 `AsRef` 的分工见 [Type_Conversion](/docs/CS/Rust/Type_Conversion.md)。

> [!NOTE]
> 本篇输出均实测于 `rustc 1.98.1`，宿主 `aarch64-apple-darwin`。

<div style="text-align: center;">

![图 1. trait 契约的四个层次](./img/trait-four-layers.svg)

</div>

<p style="text-align: center;">图 1. trait 契约的四个层次：读法——上面四格按「检查强度递减」排契约层次，中间两块是违约后果与写法建议，底部是 review 与设计时的两种用法。</p>

## Contracts the Compiler Cannot Check

先看全景。下表左列是 trait，中间是文档里的契约，右列是违反后的真实代价：

| trait | 契约（文档写明，编译器不查） | 违反后的现象 |
| :--- | :--- | :--- |
| `Eq` | `==` 是等价关系：自反、对称、传递 | 判重、集合、去重逻辑全面失真；`f64` 因此不实现它 |
| `Hash` | `a == b` ⟹ `hash(a) == hash(b)` | `HashMap` 查不到、插入不覆盖（实测） |
| `Ord` | 全序：`a.cmp(a) == Equal`、反对称、传递 | 排序结果错、二分查找错，且**不 panic**（实测） |
| `Borrow<Q>` | `borrow()` 的 `Hash`/`Eq`/`Ord` 与原值一致 | `map.get(&q)` 返回 `None`（实测） |
| `Clone` | `x.clone()` 与 `x` 语义相等 | 集合里出现"两个相等的元素"，或键值对不上 |
| `Copy` | 按位复制即得到等价的值，且类型无析构 | 与 `Drop` 同时存在 → `E0184`（实测） |
| `Default` | 返回业务上合理的"空值"，与 `new()` 一致 | 默认配置本身是危险配置（如 `retries: 0`） |
| `Deref` | 返回指向**同一对象**的引用，幂等 | 方法解析错乱；内部方法集泄漏 |
| `Iterator::size_hint` | 下界 ≤ 实际长度 ≤ 上界 | `collect` 预分配失准：浪费或 OOM |
| `ExactSizeIterator::len` | 长度必须精确 | 上游据此实现的 `TrustedLen` 假设被打破 → **UB** |
| `Send` / `Sync` | 手写 `unsafe impl` 等于担保无数据竞争 | 数据竞争（UB），编译器不再兜底 |

最后两行是分水岭：**同一个"契约"概念，在 safe trait 上是"结果错"，在 unsafe trait 上是"未定义行为"**。区分标准是"有没有 `unsafe` 代码能据此做优化假设"。`size_hint` 本身安全，但 `TrustedLen`（内部 trait）会拿它做 `set_len`，于是错误的上界变成越界写。

## Eq and Hash: The Bucket That Never Matches

`HashMap` 的查找是两步：先按 `hash` 定位桶，再在桶内用 `==` 比较。于是 `Hash` 与 `Eq` 必须同源——否则第一步就把你送到了错误的桶，第二步永远没机会执行。

一个真实形状的错误：结构体有两个字段，`PartialEq` 只看 `id`（业务身份），`Hash` 却 derive 了全部字段。

```rust
#[derive(Hash, Clone)]
struct Key { id: u32, tag: &'static str }

impl PartialEq for Key { fn eq(&self, o: &Self) -> bool { self.id == o.id } }
impl Eq for Key {}

let mut m: HashMap<Key, &str> = HashMap::new();
m.insert(Key { id: 1, tag: "a" }, "first");
let probe = Key { id: 1, tag: "b" };
```

实测：

```text
eq = true
get = None
len = 1
```

`eq = true` 与 `get = None` 同时成立——这正是最难查的那类 bug：单元测试里"相等"断言全绿，查表却失败。`len = 1` 还揭示了第二层伤害：插入一个"相等的"新键不会覆盖旧值，而是新增一条，于是同一个 `id` 在表里出现两份，后续每次 `get` 都在两个桶之间随机落空。

修复只有一条路：**让 `eq` 与 `hash` 用同一组字段**。要么都 derive，要么都手写：

```rust
impl Hash for Key {
    fn hash<H: Hasher>(&self, state: &mut H) { self.id.hash(state); }
}
impl PartialEq for Key { fn eq(&self, o: &Self) -> bool { self.id == o.id } }
impl Eq for Key {}
```

这条规则的另一半是"反向不要求"：`a != b` 完全允许 `hash(a) == hash(b)`（哈希碰撞是设计的一部分）。只允许单向推导——相等必同哈希，同哈希未必相等。

`BTreeMap` / `BTreeSet` 的对应约束落在 `Ord` 上，与 `Eq` 必须一致（`a.cmp(b) == Equal` ⟺ `a == b`），否则同一个集合在"按序查找"和"按值判重"两条路径上给出不同答案。

## Ord: Wrong Order, No Panic

排序算法只需要一个前提：比较函数是全序。违反它不会让算法崩溃，只会让它输出一个错序的结果。

```rust
let mut v = vec![3, 1, 2, 5, 4];
v.sort_by(|a, b| if (*a, *b) == (1, 3) { Ordering::Greater } else { a.cmp(b) });
```

实测：

```text
sort_by done: [3, 1, 2, 4, 5]
```

`1` 与 `3` 的相对顺序被反着声明，结果是 `3` 留在 `1` 前面，而**没有任何错误、没有 panic**。`sort_unstable_by` 用同一批数据实测也是同一结果。

必须纠正一个流行说法："1.81 之后 std 会检测非全序比较器并 panic"。准确表述是：`sort_unstable` 系列会在**某些能被检测到的**违序模式上 panic（消息形如 `user-provided comparison function does not correctly implement a total order`），但检测是局部的、不保证触发——上面这份 5 元素用例实测就没触发。**std 不做全序校验，别指望它替你兜底。**

二分查找的失效能更彻底：

```rust
let v = vec![1, 2, 3, 4, 5];
let r = v.binary_search_by(|p| if *p < 3 { Ordering::Greater } else { Ordering::Less });
```

实测 `broken binary_search -> Err(5)`，而正确版本 `v.binary_search(&3)` 得 `Ok(2)`。查找一个确实存在的元素，得到一个"不存在"的结论，还附带一个看起来合理的插入位置——`Err(5)` 之后代码会把它插到末尾，数据静默损坏。

工程上的防线是**断言**：排序后 `debug_assert!(v.is_sorted())`（`is_sorted` 于 1.82 稳定，据 release notes），或者给小规模关键数据写一条"排序前后元素多重集相同"的测试。违反全序的另一个常见来源是 `Ord` 依赖了会变的字段（比如把 `updated_at` 放进比较），于是"键在集合里"这件事在值被改动的瞬间失效。

## Borrow: Equality Must Survive the Borrow

`HashMap::get` 的签名允许"用另一种类型查"：

```rust
fn get<Q>(&self, k: &Q) -> Option<&V>
where K: Borrow<Q>, Q: Hash + Eq + ?Sized
```

这段签名藏着一条契约：`K::borrow()` 得到的 `&Q` 必须与 `K` 本身在 `Hash`、`Eq` 上等价。标准库靠它实现 `HashMap<String, V>::get(&str)`——`String: Borrow<str>`，且两者的哈希与相等逐字节一致。

自己实现 `Borrow` 时最容易只做"字段投影"，忘了哈希也得跟着投影：

```rust
#[derive(Hash, PartialEq, Eq)]
struct User { id: u32, name: &'static str }
impl Borrow<u32> for User { fn borrow(&self) -> &u32 { &self.id } }

let mut m: HashMap<User, &str> = HashMap::new();
m.insert(User { id: 42, name: "robin" }, "admin");
```

实测：

```text
by key   = Some("admin")
by borrow= None
```

`get(&User{..})` 命中，`get(&42u32)` 落空。原因和上一节同源：derive 出的 `Hash` 把 `name` 也算进去了，而 `u32` 的哈希只覆盖自己。`Borrow` 的契约要求两者一致，代码违反了，编译器无从发现。

正确做法是让"身份"只有一个来源：手写 `Hash` 只喂 `id`，或干脆不实现 `Borrow`（调用方自己构造 `User`）。`BTreeMap` 的 `Borrow<Q>` 同理，只是把 `Hash` 换成 `Ord`。

## Copy, Clone, and Drop: Three Traits One Invariant

三者的关系是包含与互斥：

- `Copy: Clone`——`Copy` 是 `Clone` 的子 trait，所以 `#[derive(Copy)]` 必须同时 `#[derive(Clone)]`。
- `Copy` 的语义是"按位复制即得到语义等价的新值"，所以复制后两个都可用。
- 有析构就不能 `Copy`，因为按位复制会让同一份资源被析构两次。实测：

```text
error[E0184]: the trait `Copy` cannot be implemented for this type; the type has a destructor
 --> t6.rs:2:8
  |
1 | #[derive(Copy, Clone)]
  |          ---- in this derive macro expansion
2 | struct S(u8);
  |        ^ `Copy` not allowed on types with destructors
```

`Clone` 的契约没有编译器帮忙：`x.clone()` 应当产出一个与 `x` 相等的值。手写 `Clone` 时最容易出的错是"深拷贝了但没有同步 `Eq` 的语义"——比如一个带 `Arc` 缓存的结构，`Eq` 比较缓存指针、`Clone` 却共享同一个 `Arc`，于是克隆体与本体"相等"，但修改一个会污染另一个。这类 bug 在 `HashMap` 的键、`HashSet` 的元素上会立刻放大成"同一个键查出两个值"。

`Clone` 里 panic 是安全的但不保证内容：`Vec<T>::clone` 逐元素复制，某个元素的 `Clone` panic 时已复制的部分被正确释放，原 `Vec` 不受影响。要"要么全成要么全不动"的语义，只能自己先构造再替换。

## Default: The Zero-Config Constructor

`#[derive(Default)]` 对结构体的规则很直白：所有字段都实现 `Default`。对枚举则要求显式标注哪个变体是默认值：

```rust
#[derive(Default, Debug)]
enum Mode { #[default] Fast, Slow }

#[derive(Default, Debug)]
struct Cfg { mode: Mode, retries: u8, flag: Option<bool> }
```

实测 `Cfg::default()` 输出：

```text
Cfg { mode: Fast, retries: 0, flag: None }
```

`#[default]` 属性（1.62 起，据 release notes）解决的是"枚举没有天然的零值"这个问题。没有它，derive 会报 `no default declared`。

真正值得警惕的不是语法而是**语义责任**：derive 出来的默认值总是"类型的零值"，而业务的"合理空值"未必是零。上例里 `retries: 0` 在重试策略里意味着"一次都不重试"，`Duration::ZERO` 在超时配置里意味着"立刻超时"。这类默认值一旦被 `..Default::default()` 的写法散播出去，故障表现是"某条配置路径上功能不生效"，极难定位。

纪律有两条：

1. **危险的默认值不要 derive**，手写 `impl Default` 给出安全值（例如 `retries: 3`、`timeout: 30s`），并在文档里写明为什么。
2. **同时提供 `new()` 时，两者语义必须一致**。`Default` 是 `new()` 的通用形态（`T::default()` 能在泛型里用，`T::new()` 不能），`clippy` 的 `new_without_default` 正是在提醒这一点。

## Contracts With Teeth

前面几节的违反都还停留在"结果错"。有些契约一旦被打破，会顺着内部 `unsafe` 代码升级成 UB：

- **`Deref`**：必须返回指向同一对象的引用且幂等。返回临时值的写法通常编不过（引用活得不够久），但"每次调用返回不同地址"是能编过的——一旦有代码把 `deref()` 的结果与自身比较、或据此推断别名关系，就踩到 [Unsafe](/docs/CS/Rust/Unsafe.md) 的别名模型。
- **`Iterator::size_hint`**：上下界必须包含真实长度。`Vec::from_iter` 按 `lower_bound` 预分配，`collect` 也会参考上下界决定预留量；上报一个比实际大的上界 → 巨量浪费，上报一个假的精确值 → 上游 `TrustedLen` 路径可能越界写。
- **`ExactSizeIterator::len`**：必须与真实剩余元素数相等。它被 `TrustedLen` 用来做容量决策，而 `TrustedLen` 的实现里带 `unsafe`。
- **`Send` / `Sync`**：`unsafe impl` 的含义就是"我担保无数据竞争"。auto trait 由编译器推导，手写等于把整个类型的线程安全论证接到自己肩上，见 [Concurrency](/docs/CS/Rust/Concurrency.md)。

判断某个 trait 契约"违反后会怎样"，有个简单办法：看它是否被 `unsafe` 代码消费。`Eq`/`Ord`/`Borrow` 只影响 safe 算法，最坏是结果错；`size_hint` 与 `Send` 这类被 `unsafe` 消费的，最坏是 UB。

契约既然编译器查不了，就得自己造证据。三种手段的成本与覆盖面差别很大：

| 手段 | 能抓到什么 | 抓不到什么 | 代价 |
| :--- | :--- | :--- | :--- |
| `assert_eq!` 定点断言 | 具体输入上的违约（如"这两个 id 相同的键必须同哈希"） | 没写到的输入组合 | 最低，但覆盖率靠人想 |
| 属性测试（`proptest` / `quickcheck`） | 生成出的输入空间里的反例，且会缩到最小反例 | 稀有结构（如"等价但字段顺序不同的两条记录"） | 要写策略；跑得慢 |
| 类型层强制 | 根本写不出违约实现（newtype 隔离身份字段、`Copy` 与 `Drop` 互斥的 `E0184`） | 语义层面的错（如 `Ord` 不传递） | 前期设计成本 |

读法：**能上移到第三行的，不要留在前两行**。`E0184` 那种"编译器直接拒绝"的契约最划算；newtype 让"按 id 判等"变成唯一的写法，等于把第一行的断言变成了不需要写的断言。剩下的语义一致性（`Ord` 的传递性、`Hash` 与 `Eq` 的耦合）才需要属性测试兜底，而定点断言只应该出现在"已知踩过一次"的位置。

## Designing Types That Keep Their Contracts

把上面所有坑收成四条设计规则：

1. **身份字段只写一次**：`eq`、`hash`、`cmp`、`borrow` 必须基于同一组字段。实践上把它们写在相邻的 `impl` 块里，并加一行注释说明"身份字段是 `id`"。字段一多就 derive 全字段、再手写一个只看 `id` 的 `PartialEq`，是这类 bug 的标准配方。
2. **优先 newtype 而不是自定义 `Eq`**：如果业务需要"按 `id` 判等"，就造 `struct UserId(u32)` 并让 `User` 持有它。用类型把身份隔离出来，`derive` 才能安全地全字段生效。
3. **别给非智能指针实现 `Deref`**：它会让新类型"继承"内部类型的全部方法，封装直接漏光（详见 [Type_Conversion](/docs/CS/Rust/Type_Conversion.md) 与 [Smart_Pointers](/docs/CS/Rust/Smart_Pointers.md)）。
4. **用测试固化契约**：`assert_eq!` 只能证明"某两个值相等"，证明不了"相等就同哈希"。有效的写法是属性测试（`proptest` 里断言 `a == b ⟹ hash(a) == hash(b)`），或者对小集合手工枚举；排序类逻辑加 `assert!(v.is_sorted())`，去重类逻辑加"长度不变"断言。

一个具体的反例模式值得记住：`#[derive(PartialEq, Eq, Hash)]` 加一个 `id: u64` 加一个 `cached: String`。缓存字段进了哈希，于是"同一个实体在缓存刷新前后是两个不同的键"——`HashMap` 里会出现两条记录，`HashSet` 去不掉重。缓存字段必须 `#[doc(hidden)]` 之外再加手动 `Hash`/`Eq` 的排除，或者干脆把它挪出键类型。

## Common Pitfalls

1. **`PartialEq` 只看业务 `id`，`Hash` 却 derive 全字段**：实测 `eq = true` 而 `get = None`，且插入不覆盖（`len` 变 2）。
2. **以为排序会校验比较器**：违序比较器实测不 panic，只是输出错序；`sort_unstable` 的检测不保证触发。
3. **`binary_search_by` 的比较方向和容器顺序不一致**：实测 `Err(n)` 静默返回，元素插入错位置。
4. **实现 `Borrow<Q>` 但 `Hash` 没投影到同一字段**：实测 `map.get(&q)` 返回 `None`。
5. **给带 `Drop` 的类型加 `Copy`**：`E0184`，且错误信息指向 derive 宏展开，容易看错行。
6. **手写 `Clone` 后 `Eq` 语义没跟上**：克隆体与本体"相等"但共享可变状态；`HashSet`/`HashMap` 再次放大。
7. **枚举 derive `Default` 忘记 `#[default]`**：编译报 `no default declared`；加上属性后还要确认选中的变体真是安全默认。
8. **`Default` 给出危险零值**：`retries: 0`、`Duration::ZERO`、`max_connections: 0` 这类默认值会通过 `..Default::default()` 静默传播。
9. **`size_hint` 上报乐观上界**：`collect` 预分配按它来，轻则内存浪费，重则 OOM；`ExactSizeIterator::len` 报错则可能触发 `TrustedLen` 的 UB 路径。
10. **手写 `unsafe impl Send`**：等于自证线程安全；先证明所有字段的并发访问都受同步保护，再考虑这条。

## Links

- [所有权](/docs/CS/Rust/Ownership.md)
- [泛型](/docs/CS/Rust/Generics.md)
- [迭代器](/docs/CS/Rust/Iterator.md)
- [模式匹配](/docs/CS/Rust/Pattern_Matching.md)

## References

1. [`std::cmp::Eq`](https://doc.rust-lang.org/std/cmp/trait.Eq.html)
2. [`std::hash::Hash`](https://doc.rust-lang.org/std/hash/trait.Hash.html)
3. [`std::cmp::Ord`](https://doc.rust-lang.org/std/cmp/trait.Ord.html)
4. [`std::borrow::Borrow`](https://doc.rust-lang.org/std/borrow/trait.Borrow.html)
5. [`std::default::Default`](https://doc.rust-lang.org/std/default/trait.Default.html)
6. [`std::iter::Iterator::size_hint`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.size_hint)

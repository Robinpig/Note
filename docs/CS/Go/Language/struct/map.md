## Introduction

Go 1.24 起内置 map 的底层实现从旧的 `hmap` + bucket 溢出链换成了 **Swiss Table**（`internal/runtime/maps`，基于 Abseil 的 Swiss Table 设计并针对 Go 语义改造）。旧资料里的 "每个 bucket 8 个 key/elem + overflow bucket 链表 + 低 8 位选 bucket" 已经过时；当前实现是**开放寻址 + 8 槽 group + 控制字并行匹配 + extendible hashing 多表增量扩容**。

本文以 go1.27.5 源码 `internal/runtime/maps/map.go`、`table.go`、`group.go` 与 `runtime/map.go` 为基线，并与旧实现做对照。并发安全、`sync.Map` 见 [Concurrency](/docs/CS/Go/Concurrency/Concurrency.md) 与 [Sync](/docs/CS/Go/Concurrency/Sync.md)。

## Mental Model

`internal/runtime/maps/map.go` 顶部注释定义术语与核心结构：

```go
// Terminology:
// - Slot: A storage location of a single key/element pair.
// - Group: A group of abi.MapGroupSlots (8) slots, plus a control word.
// - Control word: An 8-byte word which denotes whether each slot is empty,
//   deleted, or used. If a slot is used, its control byte also contains the
//   lower 7 bits of the hash (H2).
// - H1: Upper 57 bits of a hash.
// - H2: Lower 7 bits of a hash.
// - Table: A complete "Swiss Table" hash table. A table consists of one or
//   more groups for storage plus metadata to handle operation and determining
//   when to grow.
// - Map: The top-level Map type consists of zero or more tables for storage.
//   The upper bits of the hash select which table a key belongs to.
// - Directory: Array of the tables used by the map.
```

一句话：**一个 group 有 8 个槽，每个槽配 1 字节控制字**；控制字用 `0b10000000` 表示空、`0b11111110` 表示 tombstone（已删除），有效槽则在控制字节里放 7 位哈希 H2。查找时用 `matchH2` 一次比较一个 group 的全部 8 个槽的 H2（AMD64 上由 intrinsic 实现），命中后再做真实 key 比较；false positive 概率 1/128，所以必须二次校验 key。

```go
const (
	maxAvgGroupLoad = 7
	ctrlEmpty   ctrl = 0b10000000
	ctrlDeleted ctrl = 0b11111110
)
```

负载上限 7/8：一个 group 8 槽最多用 7 个，始终保留至少一个空槽作为探测终止条件。`maxAvgGroupLoad` 同时用于 `make(map, hint)` 的容量推算：`targetCapacity = hint * 8 / 7`。

## Small Map Optimization

`Map` 结构体（`map.go`）：

```go
type Map struct {
	used uint64 // 必须第一个字段，编译器 len() 直接读
	seed uintptr
	dirPtr unsafe.Pointer
	dirLen int
	globalDepth uint8
	globalShift uint8
	writing uint8
	tombstonePossible bool
	clearSeq uint64
}
```

- **元素数 ≤ 8（`abi.MapGroupSlots`）**：map 不需要完整的 table/directory，`dirPtr` 直接指向栈上或堆上的**单个 group**，`dirLen == 0`；此时 `Get`/`PutSlot`/`Delete` 走 `getWithKeySmall`/`putSlotSmall`/`deleteSmall` 快速路径。编译器可在 map 确定不逃逸时把 group 放在栈上，进一步减少分配。
- 小 map 的 8 个槽可以全部填满（无探测序列需要空槽终止），但为了代码统一，实际 `maxGrowthLeft` 仍按 `capacity-1` 算（单 group 时留一个空槽）；一旦插入会超过容量限制，`putSlotSmall` 返回 nil，触发 `growToTable` 升级到完整 table。
- `seed` 每个 map 创建时随机生成（`rand()`），用于哈希防碰撞攻击；同一程序不同 map、同一 map 每次运行都可能不同，因此**遍历顺序不可预测**。
- `used` 是存活元素数（不含 tombstone），`len(m)` 读它；`clearSeq` 每次 `clear(m)` 递增，供遍历检测"遍历中途被清空"。

## Tables, Directory, and Extendible Hashing

超过单 group 后进入 table/directory 模式。`table` 结构（`table.go`）：

```go
const maxTableCapacity = 1024

type table struct {
	used uint16
	capacity uint16
	growthLeft uint16
	localDepth uint8
	index int
	groups groupsReference
}
```

- 一张 table 是一个完整的 Swiss table，`capacity` 是 2 的幂，由若干连续 group 组成（`groupCount = capacity / 8`）；`growthLeft` 在 `used + tombstones > loadFactor*capacity` 时降到 0，触发 rehash。单个 table 最大容量 `maxTableCapacity = 1024`，超过后不再整表翻倍，而是 **split**。
- **多表 + extendible hashing**：`Map.dirPtr` 指向 directory 数组（长度为 `1 << globalDepth`），每个目录项指向一张 table；哈希的高 `globalDepth` 位作为目录下标。每张 table 有 `localDepth`，记录它实际使用的选择位数；当目录已扩张但某张表未 split 时，多个目录项可以指向同一张 table。示例（`globalDepth=2`）：

```text
directory (globalDepth=2)
+----+
| 00 | --\
+----+    +--> table (localDepth=1)
| 01 | --/
+----+
| 10 | ------> table (localDepth=2)
+----+
| 11 | ------> table (localDepth=2)
+----+
```

- **扩容流程**（`table.rehash`）：`newCapacity = 2 * capacity`；若 `newCapacity <= 1024`，调用 `grow` 分配更大 table 并把旧表所有有效槽 rehash 进去；超过 1024 则 `split` 成 `left`/`right` 两张满容量新表，按 `localDepth` 新位分流，再 `installTableSplit` 更新 directory（目录满时把 `globalDepth` 加 1、目录翻倍并复制指针）。因此扩容每次只搬一张表（最多 1024 槽），而不是整个 map，避免大 map 一次扩容的长时间抖动。
- 增长策略的代价：directory 项可能指向同一 table（共享），`installTableSplit` 需要正确更新所有共享项；split 后旧表 `index = -1` 标记 stale。不实现 Abseil 式原地 rehash，是因为 Go 遍历要求"遍历中槽位不重排"，rehash 通过替换整张表并让遍历兼容旧表引用实现。

## Probing, Lookup, Insert, Delete

- **探测序列**：使用哈希高位 H1 选起始 group，之后按二次探测走 group：

```go
type probeSeq struct {
	mask   uint64
	offset uint64
	index  uint64
}

func makeProbeSeq(hash uintptr, mask uint64) probeSeq {
	return probeSeq{
		mask:   mask,
		offset: uint64(hash) & mask,
		index:  0,
	}
}

func (s probeSeq) next() probeSeq {
	s.index++
	s.offset = (s.offset + s.index) & s.mask
	return s
}
```

`offset += index` 即 0, +1, +2, ... 的三角数序列，配合 group 数为 2 的幂可遍历所有 group；table 永远不会 100% 满，探测必然遇到含空槽的 group 终止。

- **Lookup**：先按 directory 选中 table，再 `makeProbeSeq` 逐个 group 探测；每个 group 用 `matchH2(H2)` 得到候选槽位 bitset，逐个比较 key（`typ.Key.Equal`，字符串/大 key 可能 indirect 存储，需要解引用），命中则返回 elem 指针，未命中则继续下一 group，直到 `matchEmpty` 非空就停止并返回零值/不存在。
- **Insert**：同样先探测，若 key 已存在则返回该槽的 elem 指针供赋值（`NeedKeyUpdate` 时还会更新 key，例如 key 是不可比较的 interface 持有可变值？实际是 key 的相等但需写回最新值）；否则优先复用 tombstone 槽，没有 tombstone 再填空槽。写入前若 `growthLeft == 0` 则先 grow/split 再重试；成功后 `used++`、`growthLeft--`。
- **Delete**：找到槽后 `used--`；若该 group **已满（没有空槽）**，不能把槽标记为空，否则探测会提前终止而漏掉后续 key，因此写入 `ctrlDeleted`（tombstone）；若 group 本身有空槽，则直接置 `ctrlEmpty`。`tombstonePossible` 标记存在 tombstone，后续 delete 需检查 `used + tombstones` 是否超过负载阈值触发 rehash；tombstone 只在 grow/split 时被彻底清除。
- **Clear**：`clear(m)` 清空内容并递增 `clearSeq`，容量保留；遍历中执行 clear 会让旧 iterator 检测到并终止，避免返回已被清除的条目。

## Iteration and Semantics

Go 语言规范给 map 遍历的宽松保证（`map.go` 注释原文转述）：

```go
// 1. Adding and/or deleting entries during iteration MUST NOT cause iteration
//    to return the same entry more than once.
// 2. Entries added during iteration MAY be returned by iteration.
// 3. Entries modified during iteration MUST return their latest value.
// 4. Entries deleted during iteration MUST NOT be returned by iteration.
// 5. Iteration order is unspecified. In the implementation, it is explicitly
//    randomized.
```

实现要点：

- 每次 `range` 从随机 group 偏移开始，在 directory 的 tables、groups、slots 上顺序扫描；空槽/tombstone 跳过。由于起点随机，同一 map 两次遍历顺序通常不同，测试不要依赖顺序。
- **遍历中扩容**：如果当前正在遍历的 table 被 grow（替换成更大的 table）或 split（拆成左右两张），iterator 记录旧表引用并跟踪新表，通过 rehash 的条目"位置变化"维护已访问集合，保证不会重复返回已访问的 key；split 发生在其它 table 互不影响，但 directory 扩张时需按 globalDepth 重新映射。
- **遍历中删除**：已删除条目不会再返回；删除当前/未来槽位可能把槽变为 tombstone 或空，iterator 对两种控制字都跳过。
- **遍历中新增**：规范允许返回也可能不返回，实现上取决于新槽是否落在尚未扫描的区域；不要写依赖新增项可见性的逻辑。
- **并发写**：`Map.writing` 是一个不带锁的写标志，每次写 XOR 1；`runtime.mapassign`/`mapaccess` 在写时会检查并发写并触发 `fatal("concurrent map writes")`（或 race detector 报错）。和旧实现一样，**map 不是并发安全的**，并发读写会 fatal，不能 recover；读多写少需要共享时用 `sync.RWMutex + map` 或 `sync.Map`。
- **`nil` map**：读返回零值、`len=0`、`range` 不迭代；写会 panic（`assignment to entry in nil map`）。`make` 只分配 map 头，不立即分配 group/table，首次写入才真正分配。

## Memory and Performance

- **单 group 小 map**：≤8 项时无 directory 开销，仅一个 8 槽 group（8 个控制字节 + 8 份 key/elem + 可能的 padding）；编译期能证明不逃逸时 group 可放栈上。
- **table 内存**：group 数 = `capacity/8`，每个 group 包含 8 字节控制字 + 交错存放的 key/elem 槽（`groupsReference` 布局；key 和 elem 交错以提升局部性，但大 elem/小 key 会浪费空间）；当 key 或 elem 过大时 `abi.MapType.IndirectKey/IndirectElem` 为 true，槽里只存指针，实际对象单独堆分配，这也是大结构体做 value 时 map 额外分配的原因。
- **扩容时机**：`used + tombstones > 7/8 * capacity` 触发；`make(map, n)` 按 `n * 8 / 7` 预留，避免冷启动连续 grow。tombstone 也会占 growthLeft，频繁增删的 map 可能因 tombstone 触发 rehash（且无法原地清理），有界缓存/长期存活 map 可定期重建或控制删除量。
- **与旧实现对比**：

| 维度 | 旧实现（≤1.23） | 新实现（1.24+，Swiss table） |
| :--- | :--- | :--- |
| 结构 | `hmap` + bucket 数组 + overflow 链表 | `Map` + directory + 多张 table + group |
| 桶/组 | bucket 8 槽，低 8 位选桶，tophash 8 位 | group 8 槽，H1 选 group，控制字存 H2 7 位，二次探测 |
| 扩容 | 2 倍 bucket，渐进式 evacuate | ≤1024 整表翻倍，>1024 split 成两表，extendible hashing 按表增量 |
| 删除 | 清空槽并依赖 overflow/evacuate | 满 group 用 tombstone，grow 时清除 |
| 小 map | 仍分配 hmap + 1 bucket | ≤8 项内联单 group，可栈分配 |
| 遍历 | 随机 bucket 起始 | 随机 group 偏移，跟踪 grow/split 与 clearSeq |

## Failure Modes and Pitfalls

- **并发读写 fatal**：`concurrent map read and map write` / `concurrent map writes` 属于 runtime fatal，不是 panic；用锁、`sync.Map` 或分片 map，不要试图 recover。
- **map 元素不可寻址**：`m[k].Field = x` 编译失败，因为 map 扩容会移动元素、group 槽地址不稳定；需整体取出-修改-写回，或 value 存指针。
- **用不可比较类型做 key**：slice/map/func 及含它们的 struct 不能做 key；interface key 的动态类型若是不可比较类型，运行时会 panic（编译期只检查接口类型本身可比较）。
- **依赖遍历顺序**：测试或输出若按 map 遍历顺序，会随机失败；需要稳定顺序先取出 key 切片再用 `slices.Sort`。
- **遍历中修改语义**：删除安全且不会重复，但新增可能看不到；不要在遍历中依赖"新增一定被访问/一定不被访问"。
- **大 map 删除不释放内存**：`delete`/`clear` 不缩小 table/directory，大量删除后 table 仍占内存（tombstone 还可能拖慢操作）；需要释放时重建 map 或置 nil 让 GC 回收。
- **`nil` map 写入 panic**：函数参数/结构体字段 map 未初始化直接赋值会 panic；提供构造函数或写前判断。
- **大 key/value 间接存储**：大 struct 作为 key/value 会被装箱到单独堆对象，map 槽只存指针，带来额外分配与指针追逐；热路径用小 key（整数/短字符串）或指针。
- **内存占用估算**：elements 数 / 7/8 得到所需槽数，向上取到 8 的倍数再翻倍到 2 的幂；超过 1024 槽后按 table 拆分会多出 directory 与 table 头开销，不要按旧 bucket 公式估算。

## Version Notes

| 版本 | map 相关变化 |
| :--- | :--- |
| Go 1.18 | 泛型使 `maps` 风格 API 可行；`any` 可作 key |
| Go 1.21 | `maps`/`slices`/`cmp` 进入标准库；`clear` 内建可清空 map |
| Go 1.22 | 循环变量每轮新建，`for k, v := range m` 的闭包捕获行为修正 |
| Go 1.23 | range-over-func 迭代器协议；`maps.Keys`/`Values` 返回迭代器 |
| Go 1.24 | 内置 map 换 Swiss Table（`internal/runtime/maps`）；`sync.Map` 换 hash-trie；`weak` 包可用于弱引用缓存 |
| Go 1.25 | 容器感知 `GOMAXPROCS` 改变并发读取的 P 数（不改变 map 并发限制） |
| Go 1.26 | Green Tea GC 默认，map 分片元数据扫描行为随运行时更新 |
| Go 1.27 | 泛型方法可写出更通用的 map 工具；`encoding/json/v2` 严格模式可能拒绝重复键，影响 map 反序列化输入 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [interface](/docs/CS/Go/Language/struct/interface.md)
- [struct](/docs/CS/Go/Language/struct/struct.md)
- [Sync](/docs/CS/Go/Concurrency/Sync.md)
- [RaceDetector](/docs/CS/Go/Concurrency/RaceDetector.md)
- [Generics](/docs/CS/Go/Language/Generics.md)

## References

1. [Go 1.27.5 源码：internal/runtime/maps/map.go](https://github.com/golang/go/blob/go1.27.5/src/internal/runtime/maps/map.go)
2. [Go 1.27.5 源码：internal/runtime/maps/table.go](https://github.com/golang/go/blob/go1.27.5/src/internal/runtime/maps/table.go)
3. [Go 1.27.5 源码：internal/runtime/maps/group.go](https://github.com/golang/go/blob/go1.27.5/src/internal/runtime/maps/group.go)
4. [Go 1.27.5 源码：runtime/map.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/map.go)
5. [Go 1.24 Release Notes: Swiss table map](https://go.dev/doc/go1.24)
6. [Abseil Swiss Tables design notes](https://abseil.io/about/design/swisstables)
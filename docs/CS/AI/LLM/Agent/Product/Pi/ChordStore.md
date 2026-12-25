> 版本基线：v1.10.0（commit `23b38e60`，2026-12-11 发布）。事实以 `packages/chord/src/{store,sqlite,documents,delta}` 与 `docs/design.md` §9–§11、`docs/store/book.md` 为准。

## Introduction

Chord 的持久化只有一个入口：**每个会话一个事务型 store**。没有 `DocumentStorage` 接口，没有 Chord 自己的 SQLite 适配器，也没有第四种落盘方式——[Durable](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md) 的 `StoreStorage` 与 Chord 共用同一个 documents engine。

先记住三条，后面都是它们的展开：

- **文档按「对象类型 + 定义 + key」寻址，不按 host 实例寻址**。宿主换了、进程重启了，同一份文档仍是同一份。
- **一次提交大约三条 SQL**：版本号、条件 `UPDATE`、`lastSeq`；只有跨表写入才多一条。这不是优化细节，而是「事务粒度 = 一次文档变更」的直接结果。
- **迁移在访问时做**，不是启动时全库扫。`json(...)` 列带自己的版本，读到旧版本就地升。

## Backends

SQLite 是唯一后端，但承载方式有三种：Node 的 `openNodeSqliteDatabase`、Durable Objects、浏览器里的 sqlite-wasm。测试用 `:memory:`——设计文档明确写了**不写手写的 memory backend**（决策 W/P 系列，2026-10-27）。

```ts
const store = await openStore(sqliteBackend(await openNodeSqliteDatabase(join(dir, "session.sqlite"))), ctx);
const worker = createHost<P>({ address: Session({ id }), principal, store, onError });

await worker.close(ctx);
await store.close(ctx);   // store 归应用所有；Durable 的 Session 与它共享
```

`openStore` 做四件事：跑 store 自己的迁移、校验文件是 UTF-8、读出 `lastSeq`、一次性读进定义与 id 计数器。`sqliteBackend(db)` 接任何 `SqliteDatabase`，所以换平台只是换 backend，不是换引擎。`importStore(backend, archive, ctx)` 走同一个入口导入归档。

## What a Document Is

四个概念必须分清，它们是这一册最容易混的部分：

| 概念 | 是什么 | 谁拥有 | 落盘吗 |
| :--- | :--- | :--- | :--- |
| 文档（document） | 对象拥有的具名 JSON 值 | 对象 | 是（持久化文档） |
| Delta tracker | 一份文档的变更跟踪器 | 持有它的对象 | 否，内存结构 |
| 提交（commit） | 一次 `put/update/delete` 的集合 | store 的提交队列 | 是 |
| store | 一个 SQLite 文件 + 一份提交队列 | 应用 | — |

持久化文档落在 store 的 documents engine 里，地址是 `(namespace: "chord", owner: "<对象类型>", kind: <定义>, key)`——key 为 `""` 表示单例。**它不是按 host 实例存的**，所以同一类型在多个 host 上的对象读的是同一组行；这是「对象可迁移」的前提。

内存文档（`InMemory` 形态）是纯实例状态，没有存储，进程结束即消失。判断一份文档是否会持久化，看它有没有声明 `checkpointWhen`——持久化文档必须声明，这是 R14 的硬约束。

## Transactions

事务接口只在一处：`self.tx(...)`。读是异步的，写是同步的（进草稿缓冲，提交时才落 I/O）：

```ts
self.tx(async (tx) => {
  const old = await tx.get(edits, { id });                        // 覆盖自己本事务内的 put/update/delete
  const { items, next } = await tx.page(edits, q, 50, { after }); // 已提交行，事务内稳定
  tx.put(edits, row);
  tx.update(edits, { id }, { at: now });
  tx.delete(edits, { id });
  tx.updateWhere(edits, (e) => prefix(e.path, from), (e) => ({ path: replacePrefix(e.path, from, to) }));
  tx.deleteWhere(edits, (e) => lt(e.at, cutoff));
}, ctx);
```

三条使用纪律：

1. **key 是带 brand 的对象**，`host(...)` 列是地址类型。传裸值（看起来一样）在 `tx.get`/`update`/`delete` 上是**类型错误**，不是运行时才炸。
2. **handle 上没有写快捷方法**，写只能进 `tx`。所以「读改写」天然是一次事务，不会出现跨 await 的裸写。
3. **`tx.page` 看到的是已提交行**，不受本事务草稿影响；`tx.get` 则叠加草稿。这两个语义差是分页代码出错的主要来源。

提交时，写表的那个事务会**多落一步**：把「哪些读读了哪些表」的索引取出来，先做 skip test（这次写不可能影响到的读直接跳过），其余在提交后端的同一事务上重跑一次 `SELECT`，结果随文档一起 adopt。一个跳过测试的收益是可量的：一个会话的一行写入、另有 10,000 个其他会话的读开着时，只测 1 个读。

## Migrations and Failure

- **按需迁移**：`json(...)` 列带版本；读到旧版本在访问时升，`migrate` 的结果只校验一次（R8）。
- **指纹校验**：加载持久化单例时做「找 → 装载（base + deltas）→ 指纹校验 → migrate」，任一环失败对象进 `broken`；存储层错误是 `storage_failed`，两者要分开报，因为前者是代码/定义问题，后者是环境问题。
- **一次性装载**：单例在工厂之后、引用绑定之前，顺序装载，每个对象一次。装载期不需要读事务——对象持有自己的行。

## What Chord Does Not Do

- **不压缩 outbox**：设计上先不实现（"no compaction at first"），有序操作在同一事务里出门。
- **不做 eager 全库迁移**：只有标了 eager 的步骤才扫表，靠行上的 `v` 推进。
- **不提供跨 store 事务**：store 就是事务边界；跨会话的原子性要靠对象设计与作业重试，而不是两阶段提交。

<div style="text-align: center;">

![](./img/pi-chord-store.svg)

</div>

<p style="text-align: center;">图 1. 从对象到磁盘：文档挂在对象上、变更进 delta tracker、一次 tx 合成一次提交、提交里还带一次读校验。</p>

## Not Verified

- 「一次 delta 提交约三条语句」来自 design.md §10 的陈述，未在本地跑 SQL 日志核对。
- 浏览器 sqlite-wasm 后端未实跑，只确认 backend 接口抽象存在。
- outbox 的实际保留策略（何时裁掉已确认的操作）在源码里未见 compaction 实现，与设计文档「先不做」一致，但未验证长期运行后的体积增长。

## Links

- [Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) — 概念册
- [Chord Runtime](/docs/CS/AI/LLM/Agent/Product/Pi/ChordRuntime.md) — host 与角色
- [Chord Remote](/docs/CS/AI/LLM/Agent/Product/Pi/ChordRemote.md) — 跨进程与 jobs
- [Durable](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md) — `StoreStorage` 与 storage 抽象

## References

- `packages/chord/docs/design.md` §9（Documents）、§10（Store and storage）、§11（Kinds of state）、§12（Derives）
- `packages/chord/docs/store/book.md`（S1–S17、W1–W14 决策）
- `packages/chord/src/{store,sqlite,documents,delta}`

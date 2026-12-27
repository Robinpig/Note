## Introduction

BuildKit 是 Docker 的构建引擎：它把"构建"抽象成对一张 **LLB（Low-Level Build）图**的求解——图的顶点是操作（拉源码、执行命令、复制文件、合并），边是输入依赖；solver 负责按依赖并行、用内容摘要做缓存、把重复顶点去重，最后交给 worker 与 snapshotter 落成快照，再由 exporter 导出为镜像或本地目录。Dockerfile 只是这张图的一种前端语法。

> [!NOTE]
> 版本基线：BuildKit **v0.35.2**（2026-12-10，随 Docker Engine 29.10.2）；Engine 29.10.2 对应的 API/SDK 线为 v0.35.x。源码取自 buildkit `v0.35.2` tag（Gitee 镜像克隆）。BuildKit 在上游独立发版，Engine 的 patch 版本会带入不同的 BuildKit 小版本。

## Architecture: LLB, Solver, Worker

![BuildKit：LLB DAG 到快照的求解过程](img/buildkit-arch.svg)

<p style="text-align: center;">图 1. 从左到右：frontend 把输入翻译成 LLB → solver 对 DAG 求值并查缓存 → worker/executor 落到 runc 与 snapshotter → exporter 产出镜像或本地目录。</p>

| 层 | 职责 | 代码位置（buildkit 仓库） |
| :-- | :-- | :-- |
| **frontend** | 接收用户输入（Dockerfile、gateway 等），产出 LLB 与元数据 | `frontend/dockerfile`、`frontend/gateway` |
| **LLB client** | 构造与序列化图：`llb.State`、`ExecOp`、`FileOp`、`SourceOp` | `client/llb` |
| **solver** | 顶点求值、缓存、并发、去重；`llbsolver.Solve` | `solver/llbsolver` |
| **worker** | 实际执行：调用 executor（runc 或 containerd）与 snapshotter | `worker`、`executor` |
| **exporter** | 把结果导出成 image / local / tar / cache | `exporter` |

## LLB: The Graph Is the Build

LLB 是 protobuf 定义的中间表示，`llb.State` 是"一个快照"的不变引用。每个 `RUN` 对应一个 `ExecOp`，它至少有一个根挂载（root mount）指向输入状态，执行结果是一个新的输出状态；额外挂载（cache、secret、bind）只是这张图的额外输入边。`NewExecOp` 的职责就是把根挂载建出来，并决定输出顶点是谁：

```go
// buildkit v0.35.2 client/llb/exec.go
func NewExecOp(base State, proxyEnv *ProxyEnv, readOnly bool, c Constraints) *ExecOp {
	e := &ExecOp{base: base, constraints: c, proxyEnv: proxyEnv}
	root := base.Output()
	rootMount := &mount{
		target:   pb.RootMount,
		source:   root,
		readonly: readOnly,
	}
	e.mounts = append(e.mounts, rootMount)
	if readOnly {
		e.root = root
	} else {
		o := &output{vertex: e, getIndex: e.getMountIndexFn(rootMount)}
		if p := c.Platform; p != nil {
			o.platform = p
		}
		e.root = o
	}
	rootMount.output = e.root
	return e
}
```

这段代码里两个设计值得记：**`readOnly` 时输出直接复用输入**（不产生新快照，省一层），**非只读时输出是一个新的 `output`，指向该顶点的根挂载索引**。缓存键就是由这个结构递归算出来的摘要，所以"图相同 → 缓存可复用"。

## Cache Model

- **Local content store + metadata**：快照的元数据与内容分开存，缓存命中判断在 metadata 层完成，不重新算层哈希。
- **Cache mounts**：`RUN --mount=type=cache` 建的是持久缓存目录，不进入输出快照；其 ID 由 `target` 与可选 `sharing` 决定（`shared` / `private` / `locked`）。
- **Registry cache**：`--cache-to type=registry` 把缓存导出到 registry，`--cache-from` 在别的机器复用；适合 CI 多节点。
- **Inline cache**：把缓存元数据塞进镜像（`--cache-to type=inline`），拉镜像即可复用缓存，但会让镜像变大。
- **Entitlements**：`security.insecure`（允许不安全的构建步骤）、`network.host`、`device` 等需要显式放行（`--allow`），防止 Dockerfile 偷偷突破隔离。

上面是缓存种类与开关；缓存键如何由 LLB 顶点、op 定义摘要与输入结果拼出来、为什么分"定义键 / 结果键"两阶段匹配，见下一节 `Inside the Solver`。

## Inside the Solver: Edges, Passes and Cache Keys

前面两节回答了"LLB 是什么、缓存分几类"；这一节进入 solver 内部，回答三个具体问题：**一张图怎样被规范化**（缓存键算在什么图上）、**一个缓存键由哪几段拼成**（为什么改了 `ARG` 之后所有后续层都 miss，而改了 secret 内容却不会）、**solver 为什么能并行又不会重复干活**。

### Loading and Normalizing the Graph

客户端（buildx 或 Dockerfile 前端）传进来的是 `pb.Definition`：一串已序列化的 op 字节、按 digest 索引的 `OpMetadata`、以及 source 映射。`llbsolver.Load` 把它们读成顶点，但**不是直接拿原始字节当缓存标识**：source policy 可能改写 source op，platform/proxy 处理也会改 op，所以要把整张图自底向上重新算一遍摘要：

```go
// buildkit v0.35.2 solver/llbsolver/vertex.go
func recomputeDigests(ctx context.Context, all map[digest.Digest]*op, visited map[digest.Digest]digest.Digest, dgst digest.Digest) (digest.Digest, error) {
	if dgst, ok := visited[dgst]; ok {
		return dgst, nil
	}
	op, ok := all[dgst]
	if !ok {
		return "", errors.Errorf("invalid missing input digest %s", dgst)
	}

	for _, input := range op.Inputs {
		select {
		case <-ctx.Done():
			return "", context.Cause(ctx)
		default:
		}

		iDgst, err := recomputeDigests(ctx, all, visited, digest.Digest(input.Digest))
		if err != nil {
			return "", err
		}
		input.Digest = string(iDgst)
	}

	dt, err := op.Marshal()
	if err != nil {
		return "", err
	}
	if op.ProxyNetwork {
		dt = append(dt, []byte("\x00buildkit.proxy-network.v0")...)
	}

	newDgst := digest.FromBytes(dt)
	if newDgst != dgst {
		all[newDgst] = op
		delete(all, dgst)
	}
	visited[dgst] = newDgst
	return newDgst, nil
}
```

- 每个 op 先按原始字节算出 `dgst` 放进 `allOps`，`Metadata` 用原始 digest 索引；随后 `recomputeDigests` 递归处理输入：输入的 digest 变了就改写成新的，再把当前 op 重新 `Marshal` 求哈希，同时把新 digest 登记回 `allOps` / `visited`。
- 注意 `if op.ProxyNetwork { dt = append(dt, []byte("\x00buildkit.proxy-network.v0")...) }`：同一个 op 开没开 proxy network 是两个不同的缓存键，但改动只影响摘要计算，不改变 op 本身的语义——这是"标识里可以拼额外维度"的典型手法。
- `OpMetadata`（`IgnoreCache`、`ExportCache`、`Description`、`ProgressGroup`）**不参与 digest**：它们只影响调度与导出（后面 `vertexOptions` 会看到），所以加个 `--no-cache-filter` 不会改变其它层的缓存键。
- `Definition` 最后一个 op 是个只负责汇总输出的"哑顶点"，`loadLLB` 删掉它并取它的第一个输入作为根；每个顶点还要过 `opsutils.Validate`，再构造成 `vertex`（`Digest()` 是图里的 LLB digest，`Sys()` 是 `*pb.Op`，`Inputs()` 是带 `Index` 的输入边），交给 solver 去解。

### Edges, Scheduler and Deduplication

solver 不会把"顶点"直接丢给 goroutine 去递归执行。它把每个要解的顶点包装成 **`edge`**，由一个单线程的 `scheduler.loop` 事件循环统一驱动：

- **状态机**：edge 状态从 `edgeStatusInitial` 出发，按需升到 `edgeStatusCacheFast`（只凭定义键判缓存）、`edgeStatusCacheSlow`（等输入结果出来、算出内容摘要再判）、`edgeStatusComplete`（输入齐了、可导出结果）。请求方要什么状态就升到哪一级，不会为一个只要键的依赖去物化快照。
- **非阻塞**：edge 需要等输入时，把请求挂到 `pipe` 上返回，循环继续 dispatch 其它 edge；输入变化通过 update 通道回调 `unpark` 重新评估，这就是同一张 DAG 里互不依赖的 `RUN` 能并行、而共享输入的分支能同步等待的实现方式。
- **去重**：`edgeIndex.LoadOrStore` 按 CacheKey 找"正在执行的相同 edge"，相同顶点直接复用同一个 edge/结果，而不是跑两遍；`IgnoreCache` 的顶点在 `probeCache` 里直接跳过匹配，强制重算。
- 每个 edge 的缓存映射来自它对应的 op：op 实现 `CacheMap()` 返回 `Digest`（op 定义摘要）和每个输入的 `Selector` / `ComputeDigestFunc` / `PreprocessFunc`。不同 op 的 `CacheMap` 不同，所以同一条 LLB 图里 `RUN`、`COPY`、拉源码各有各的缓存语义。

### What a Cache Key Is Made Of

先看数据结构：`CacheKey` 的 `ID` 不是整条 key 的全部，而是"op 定义摘要 + 输出索引"的根键；完整匹配还要带上 `deps`：

```go
// buildkit v0.35.2 solver/cachekey.go
// NewCacheKey creates a new cache key for a specific output index
func NewCacheKey(dgst, vtx digest.Digest, output Index) *CacheKey {
	return &CacheKey{
		ID:     rootKey(dgst, output).String(),
		digest: dgst,
		vtx:    vtx,
		output: output,
		ids:    map[*cacheManager]string{},
	}
}

// CacheKeyWithSelector combines a cache key with an optional selector digest.
// Used to limit the matches for dependency cache key.
type CacheKeyWithSelector struct {
	Selector digest.Digest
	CacheKey ExportableCacheKey
}

func (ck CacheKeyWithSelector) TraceFields() map[string]any {
	fields := ck.CacheKey.TraceFields()
	fields["selector"] = ck.Selector.String()
	return fields
}

type CacheKey struct {
	mu sync.RWMutex

	ID   string
	deps [][]CacheKeyWithSelector
	// digest is the digest returned by the CacheMap implementation of this op
	digest digest.Digest
	// vtx is the LLB digest that this op was created for
	vtx    digest.Digest
	output Index
	ids    map[*cacheManager]string

	indexIDs []string
}
```

```go
// buildkit v0.35.2 solver/cachemanager.go
func rootKey(dgst digest.Digest, output Index) digest.Digest {
	out, _ := cachedigest.FromBytes(fmt.Appendf(nil, "%s@%d", dgst, output), cachedigest.TypeString)
	if strings.HasPrefix(dgst.String(), "random:") {
		return digest.Digest("random:" + dgst.Encoded())
	}
	return out
}
```

- `NewCacheKey(dgst, vtx, output)` 的三个参数各司其职：`dgst` 来自 op 的 `CacheMap.Digest`（操作定义），`vtx` 是 LLB 图里的顶点 digest（用于 tracing/导出，不决定 ID），`output` 是多输出 op 的输出序号；`ID = rootKey(dgst, output)`，即对 `"<digest>@<index>"` 字符串做 `cachedigest.TypeString` 类型的哈希（给哈希加类型前缀，避免 JSON 与字符串摘要撞车）。
- 以 `random:` 开头的 digest 会被原样保留成 `random:<encoded>`（`rootKey` 的特判）：它表示没有稳定定义摘要的源，每次构建都想 miss，不能当普通缓存键合并。
- 完整的键由 `currentIndexKey` 组装：第 i 个输入的候选键来自 `d.keys`（依赖的定义键）或 `d.result.CacheKeys()`（依赖已产出结果时带回的键），再附上 `CacheMap.Deps[i].Selector` 作为选择器；如果输入有基于结果的慢缓存键，也会作为额外候选追加：

```go
// buildkit v0.35.2 solver/edge.go
func (e *edge) currentIndexKey() *CacheKey {
	if e.cacheMap == nil {
		return nil
	}

	keys := make([][]CacheKeyWithSelector, len(e.deps))
	for i, d := range e.deps {
		if len(d.keys) == 0 && d.result == nil {
			return nil
		}
		for _, k := range d.keys {
			keys[i] = append(keys[i], CacheKeyWithSelector{Selector: e.cacheMap.Deps[i].Selector, CacheKey: k})
		}
		if d.result != nil {
			for _, rk := range d.result.CacheKeys() {
				keys[i] = append(keys[i], CacheKeyWithSelector{Selector: e.cacheMap.Deps[i].Selector, CacheKey: rk})
			}
			if d.slowCacheKey != nil {
				keys[i] = append(keys[i], CacheKeyWithSelector{CacheKey: ExportableCacheKey{CacheKey: d.slowCacheKey.CacheKey, Exporter: &exporter{k: d.slowCacheKey.CacheKey}}})
			}
		}
	}

	k := NewCacheKey(e.cacheMap.Digest, e.edge.Vertex.Digest(), e.edge.Index)
	k.deps = keys

	return k
}
```

- 一个组输入的 **Selector** 用来区分"同一个输入的哪一部分"：`COPY --from=stage /src /dst` 只关心 `/src`，cache mount 只关心某个子路径，selector 是路径列表 join 后再哈希的结果；同一输入可能同时挂多个候选键（多平台镜像索引、多个 cache backend），所以 `deps` 是 `[][]CacheKeyWithSelector`（二维）。

### Definition Cache versus Result Cache

一个 edge 判缓存分两个阶段，对应 `edge.go` 的状态名：

- **阶段一（定义键）**：依赖还没执行时，每个依赖只能给出定义键候选；solver 用 `probeCache` 拿候选键批量问 cache backend（`Query(depKeys, inputIndex, digest, outputIndex)`），命中哪些键就放进 `dep.keyMap`：

```go
// buildkit v0.35.2 solver/edge.go
// probeCache is called with unprocessed cache keys for dependency
// if the key could match the edge, the cacheRecords for dependency are filled
func (e *edge) probeCache(d *dep, depKeys []CacheKeyWithSelector) bool {
	if len(depKeys) == 0 {
		return false
	}
	if e.op.IgnoreCache() {
		return false
	}
	keys, err := e.op.Cache().Query(depKeys, d.index, e.cacheMap.Digest, e.edge.Index)
	if err != nil {
		e.err = errors.Wrap(err, "error on cache query")
	}
	found := false
	for _, k := range keys {
		k.vtx = e.edge.Vertex.Digest()
		if _, ok := d.keyMap[k.ID]; !ok {
			d.keyMap[k.ID] = k
			found = true
		}
	}
	return found
}
```

- **阶段二（结果键 / 慢缓存）**：内容敏感的输入只有等依赖结果（快照）可用后才能算摘要，这时调用 `CacheMap.Deps[i].ComputeDigestFunc`（`ResultBasedCacheFunc`）——例如对指定路径做内容哈希——算出的摘要作为 `slowCacheKey` 再参与匹配。`skipPhase2SlowCache` / `skipPhase2FastCache` 根据每个依赖是"已有定义键命中"还是"必须等结果"决定先做哪一相，避免不必要的解包与计算。
- 两个阶段的分工解释了两个常见现象：改一个不影响输出的 `ARG` 会改变定义键，后面层在阶段一就全部 miss；而 `RUN --mount=type=bind,src=/app` 只选了 `app` 目录时，其它目录新增文件能否命中，取决于该挂载是否启用了内容摘要（下一节）。

### Inside ExecOp.CacheMap

`RUN` 是最常用的 op，它的 `CacheMap` 把 `pb.ExecOp` 净化后序列化成定义摘要：先清掉与结果无关或另有承载的字段，再把"真正决定输出的字段 + 平台信息"编码成 JSON 求摘要：

```go
// buildkit v0.35.2 solver/llbsolver/ops/exec.go
func (e *ExecOp) CacheMap(ctx context.Context, jobCtx solver.JobContext, index int) (*solver.CacheMap, bool, error) {
	op := cloneExecOp(e.op)

	for i := range op.Meta.ExtraHosts {
		h := op.Meta.ExtraHosts[i]
		h.IP = ""
		op.Meta.ExtraHosts[i] = h
	}

	for i := range op.Mounts {
		m := op.Mounts[i]
		m.Selector = ""

		if checkShouldClearCacheOpts(m) {
			m.CacheOpt.ID = ""
			m.CacheOpt.Sharing = 0
		}
	}
	op.Meta.ProxyEnv = nil
```

```go
// buildkit v0.35.2 solver/llbsolver/ops/exec.go
	dt, err := json.Marshal(struct {
		Type       string
		Exec       *pb.ExecOp
		OS         string
		Arch       string
		Variant    string   `json:",omitempty"`
		OSVersion  string   `json:",omitempty"`
		OSFeatures []string `json:",omitempty"`
	}{
		Type:       execCacheType,
		Exec:       op,
		OS:         p.OS,
		Arch:       p.Architecture,
		Variant:    p.Variant,
		OSVersion:  p.OSVersion,
		OSFeatures: p.OSFeatures,
	})
	if err != nil {
		return nil, false, err
	}

	dgst, err := cachedigest.FromBytes(dt, cachedigest.TypeJSON)
	if err != nil {
		return nil, false, err
	}
	cm := &solver.CacheMap{
		Digest: dgst,
		Deps: make([]struct {
			Selector          digest.Digest
			ComputeDigestFunc solver.ResultBasedCacheFunc
			PreprocessFunc    solver.PreprocessFunc
		}, e.numInputs),
	}
```

- **清掉什么**：`ExtraHosts` 的 IP（由构建时 DNS 解析，不影响命令语义）、挂载的 `Selector`（选择器不在这里，挪到 `deps[i].Selector`）、`ProxyEnv`（代理通过环境注入，不改变命令缓存身份）；cache mount 的 `CacheOpt` 只在不是 Dockerfile 默认形态（`ID == Dest` 或 `<namespace>/<Dest>` 且 `Sharing == 0`）时才清掉，避免正常 cache mount 写法无端 miss。
- **加进 JSON 什么**：`Type: execCacheType`、净化后的 `*pb.ExecOp`（`Meta` 里包含 `Args`、`Env`、`Cwd`、`User` 等），以及平台四元组 `OS/Arch/Variant/OSVersion/OSFeatures`——所以 `--platform linux/arm64` 与 `linux/amd64` 的同一个 `RUN` 不可能互相命中。
- **兼容特例**：只有单个根挂载的普通 `RUN`（`RUN cmd` 在 Dockerfile 里的默认形态）不把 `Mounts` 编进 JSON。这段注释说明了原因——历史版本错误地排除了根挂载，为了不让旧缓存整体失效，默认情况保持省略；只有显式 `--mount` 或非默认挂载才进入定义摘要。
- **每输入的摘要函数**：`getMountDeps` 对 `SECRET` / `SSH` / `TMPFS` 挂载直接跳过（不进入缓存键），其余挂载把 `Selector` 归一到以 `/` 开头并做父子路径去重；然后判断能否启用内容摘要：只有挂载是只读（`Readonly`）、属于 *skip 输出* 的 cache mount、或选择器是根 `/` 时才安全开启，因为"只选部分路径却把整个输入当作依赖"会造成前面的 sneaky file 场景那种错误命中；LLB 的 `ContentCache` 字段（`off`/`on`/`default`）可以进一步收紧或强制开启。启用时 `ComputeDigestFunc = opsutils.NewContentHashFunc(...)`，这就是慢缓存的来源。
- 其余字段（`SecretOpt`、`SSHOpt` 的 id 等）留在 exec proto 里参与定义摘要，但 secret 的**内容**通过 session 按需读、从不进缓存键，所以换 secret 值不会让构建缓存失效。

### Worker Resolution and Remote Cache

- **选 worker**：`llbSolver` 的 `resolver()` 为顶点选出 worker（`resolveWorker()`，按平台与约束过滤：`Worker.Platforms`、builder 的 `--driver-opt`、多 worker/多节点配置），再调用 `w.ResolveOp(v, br, ...)` 把 `*pb.Op` 翻成对应 `ops` 对象（`ExecOp`、`SourceOp`、`FileOp` 等）；worker 持有 snapshotter、content store 与 executor（runc 或 containerd）。同一台 buildkitd 可以按平台路由不同 worker，所以跨平台构建不一定需要 QEMU，只要有对应平台的 worker。
- **执行与回写**：op 的 `Exec` 拿到输入 `Result`（快照）后执行命令/文件操作，产出新快照；成功时缓存管理器用该 edge 的 `CacheKey` 记录元数据与快照引用——下次相同键直接 `Query` 命中并跳过执行。失败的执行不会写缓存；executor 被取消时同样丢弃该次结果。
- **远程缓存**：`--cache-from` 的每一项会被包装成额外的 `CacheManager`（`combinedCacheManager` 按顺序问本地与各远程后端），所以命中与否不影响执行逻辑，只影响"这个键在哪些后端里查"；`--cache-to` 导出的是带 `ExportCache` 标记的顶点（`mode=max` 含中间层，`mode=min` 只导最终结果的层）。这些标记来自 LLB 的 `OpMetadata`：

```go
// buildkit v0.35.2 solver/llbsolver/vertex.go
func vertexOptions(opMeta *pb.OpMetadata) solver.VertexOptions {
	opt := solver.VertexOptions{}
	if opMeta != nil {
		opt.IgnoreCache = opMeta.IgnoreCache
		opt.Description = opMeta.Description
		if opMeta.ExportCache != nil {
			opt.ExportCache = &opMeta.ExportCache.Value
		}
		opt.ProgressGroup = opMeta.ProgressGroup
	}
	return opt
}
```

- 这也解释了 `--no-cache-filter`：它把目标顶点的 `IgnoreCache` 置位，`edge.probeCache` 一看到就返回 false；该顶点不会用缓存，重建后它的输出键变化，下游自然跟着 miss——不用逐层手动清缓存。

### Why Cache Misses Happen

| 变更 | 影响的键 | 结果 |
| :-- | :-- | :-- |
| 改 `ARG` / `ENV` / `CMD` 里的参数 | `ExecOp` 的 `Meta` 进 JSON 定义摘要 | 该层及其下游全 miss（定义键变） |
| `COPY . .` 多带入一个无关文件 | 输入结果的内容/快照键 | 该层下游 miss；用 `.dockerignore` 或 `COPY` 精确路径 |
| 基础镜像 tag 指向新 manifest | `SourceOp` 的定义摘要取解析后的 manifest digest | 后续层按新 digest 重算 |
| `--platform` 改变 | `ExecOp.CacheMap` 的平台四元组 | 各平台各自 key，不互命中 |
| 换 secret / ssh 内容 | 不进入任何键 | 缓存可复用（设计如此，secret 不落快照） |
| cache mount 内容变化 | 默认不进定义键；若挂载是 cache mount（skip 输出）可启用内容摘要 | 一般不影响命中；启用内容摘要后按选中路径判 |
| 升级 BuildKit / 改前端版本 | `execCacheType`、JSON 字段或前端生成的 op 结构可能变 | 全部或部分 miss 属正常，别把它当 Dockerfile 退化 |
| `--no-cache-filter` 目标 | 顶点 metadata `IgnoreCache` | 该顶点强制重算，下游键随之变化 |

> 排障备忘：`buildctl debug` / `buildx history` 能看到顶点与缓存键；线上缓存命中率突降，先查 `--cache-from` 的镜像能否拉到、cache manifest 的 `mode` 是否导出中间层，再查是不是改了 `ARG`、平台或 BuildKit 版本。

## Security: Session and Entitlements

- **Session**：客户端（buildx/CLI）与 buildkitd 之间建立会话，`secret` 与 `ssh` mount 的文件内容通过会话按需传输，**不落到构建上下文或层里**。
- **Frontend 可替换**：`# syntax=...` 指向的前端镜像会被拉取执行，等于让构建信任一个外部镜像；固定 digest 或使用内置 dockerfile 前端更安全。
- **构建不是沙箱边界**：`RUN` 仍以较高权限在 worker 上执行；跑不可信 Dockerfile 时给 buildkitd 独立主机/容器与 rootless 模式。

## buildkitd Configuration

```toml
# /etc/buildkit/buildkitd.toml 常用项
[worker.oci]
  enabled = true
  gc = true
  reservedSpace = "10GB"
  maxUsedSpace = "100GB"
debug = false

[registry."registry.example.com"]
  insecure = false
```

- **worker 后端**：`oci` 直接用 snapshotter（overlayfs/native），`containerd` 把镜像交给 containerd 管理；前者更独立，后者与主机镜像存储共享。
- **GC**：缓存默认会被回收，`buildkitd` 里配 `reservedSpace`/`maxUsedSpace`/`minFreeSpace` 控制；`docker builder prune` 是手动触发。

默认 GC 策略（未显式配置时）：最易重建的 `source.local`/`exec.cachemount`/`source.git.checkout` 超过 512MB 且 2 天未用即删；任何数据 60 天未用即删；再按磁盘配额删到上限以内：

```go
// buildkit v0.35.2 cmd/buildkitd/config/gcpolicy.go
func DefaultGCPolicy(cfg GCConfig, dstat disk.DiskStat) []GCPolicy {
	if cfg.IsUnset() {
		cfg.GCReservedSpace = cfg.GCKeepStorage
	}
	if cfg.IsUnset() {
		cfg = DetectDefaultGCCap(dstat)
	}
	return []GCPolicy{
		// if build cache uses more than 512MB delete the most easily reproducible data after it has not been used for 2 days
		{
			Filters:      []string{"type==source.local", "type==exec.cachemount", "type==source.git.checkout"},
			KeepDuration: Duration{Duration: time.Duration(48) * time.Hour}, // 48h
			MaxUsedSpace: DiskSpace{Bytes: 512 * 1e6},                       // 512MB
		},
		// remove any data not used for 60 days
		{
			KeepDuration:  Duration{Duration: time.Duration(60) * 24 * time.Hour}, // 60d
			MinFreeSpace:  cfg.GCMinFreeSpace,
			ReservedSpace: cfg.GCReservedSpace,
			MaxUsedSpace:  cfg.GCMaxUsedSpace,
		},
		// keep the unshared build cache under cap
		{
			MinFreeSpace:  cfg.GCMinFreeSpace,
			ReservedSpace: cfg.GCReservedSpace,
			MaxUsedSpace:  cfg.GCMaxUsedSpace,
		},
		// if previous policies were insufficient start deleting internal data to keep build cache under cap
		{
			All:           true,
			MinFreeSpace:  cfg.GCMinFreeSpace,
			ReservedSpace: cfg.GCReservedSpace,
			MaxUsedSpace:  cfg.GCMaxUsedSpace,
		},
	}
}
```

按顺序匹配：先删容易重建的中间产物，再删长期未用的，最后才 `All: true` 删一切内部数据；`MinFreeSpace` 是给磁盘留的余量，`ReservedSpace` 是预留给构建的空间。
- **可观测**：`--debug` 输出 solver 日志；OTel 指标可接 Prometheus（`buildkit_builds_total`、`buildkit_cache_hits_total` 等）；`buildx history` 可看构建记录与依赖图（需开启 history）。

## Relation to buildx, Engine, containerd

- **Engine 内嵌的 BuildKit**：`docker build` 调用 `dockerd` 内部的 BuildKit（`docker` driver），共享 daemon 的存储。
- **buildx 的 `docker-container` driver**：起一个独立的 `moby/buildkit` 容器，拥有自己的缓存、并发与配置；多平台与缓存导出需要它。
- **Kubernetes 场景**：`buildkitd` 以 Pod/Deployment 运行，或使用 `buildx` 的 `kubernetes` driver；也可由 Tekton/Argo 类流水线直接调用。
- **与经典构建器的差别**：经典构建器按行顺序执行、缓存机制粗糙，在 Engine 29 线已不推荐使用并计划移除；不要再把旧行为当作排障依据。

## Production Practices

**部署形态**：

| 形态 | 适用 | 要点 |
| :-- | :-- | :-- |
| Engine 内嵌（`docker` driver） | 单机开发、与 daemon 共享镜像存储 | 改 `daemon.json` 的 `builder.gc` 控制缓存；不是独立进程，随 Engine 升级 |
| `buildx` + `docker-container` driver | 团队共享构建器、多平台、导出缓存 | 独立容器运行 `moby/buildkit`，`--driver-opt` 配 CPU/内存与 `--buildkitd-flags`；挂载 buildkitd.toml |
| 独立 `buildkitd`（systemd / 主机进程） | CI 专用构建机、无 daemon 环境 | rootless 模式 + 独立 worker；暴露 `unix:///run/buildkit/buildkitd.sock` |
| Kubernetes 中运行 | 云原生流水线 | `buildx` 的 `kubernetes` driver 或 DaemonSet buildkitd；注意节点特权与存储卷 |

- **构建机隔离**：构建会在 worker 上以较高权限执行任意 Dockerfile，`RUN` 不是沙箱。给 CI 构建机单独节点/VM，开启 rootless buildkitd（`buildkitd-rootless.sh`）；不要与业务容器同机。
- **并发与资源**：`[worker.oci] max-parallelism` 限制同时执行的顶点数；构建机内存按并发构建数 × 单个构建峰值预留，避免 OOM 杀掉 executor。
- **缓存容量**：按磁盘容量显式设 `reservedSpace` / `maxUsedSpace` / `minFreeSpace`（如 10GB / 100GB / 20%）；缓存不是越大越好，命中率与淘汰成本要平衡。
- **Registry 配置**：

```toml
[registry."registry.example.com"]
  mirrors = ["mirror.example.com"]
  http = false
  insecure = false
```

私有 CA 证书放 `/etc/buildkit/certs/<host>/ca.pem`，buildkitd 启动时读入；`insecure = true` 只在不支持 TLS 的测试环境用。

**CI 实践**：

- 缓存分层：流水线内 `--cache-from type=registry` + `--cache-to type=registry,mode=max`，或使用本地共享卷（同机 runner）；`--cache-from` 需要先能拉到对应 cache manifest。
- 证明与 SBOM 默认开启：`--provenance=mode=max --sbom=true`；配合 `cosign attest` 与准入验签，见 [供应链安全](/docs/CS/Container/SupplyChain.md)。
- 构建记录：`buildx history`（需在 buildkitd 开启 history）留痕每次构建的输入、前端与依赖图，排障与审计用。
- 前端版本固定：`# syntax=docker/dockerfile:1.x` + 允许的 registry 白名单；不要让构建拉取任意 `# syntax=...` 镜像。
- 监控指标：OTel/Prometheus 暴露 `buildkit_builds_total`、`buildkit_cache_hits_total`、`buildkit_worker_execution_seconds`，看缓存命中率与执行耗时；构建时长 P95 作为流水线 SLO。

**安全清单**：

- 不用 `--allow security.insecure`（除非明确的特权构建任务）；
- secret 通过 `RUN --mount=type=secret`，构建结束不残留；禁用 `--build-arg` 传密钥；
- 上传的上下文最小化；构建机不与生产同网络；buildkitd 的 socket 权限只给 CI 用户组；
- 定期清理 `/var/lib/buildkit` 与旧缓存，避免构建机磁盘写满导致流水线全挂。

## Pitfalls

- **缓存"命中错"**：`COPY . .` 引入无关文件、`ARG` 参与哈希、时钟/时间戳导致层变化；用 `--no-cache-filter` 单独隔离。
- **`--mount=type=cache` 在 CI 上不持久**：每次构建都是新 worker，要配合 `cache-to/from` 导出。
- **并行与资源**：solver 会并行多个顶点，内存/CPU 紧张时限制 `--opt` 的并发或给 buildkitd 设资源上限。
- **镜像内残留**：`type=secret` 的默认挂载目标是 `/run/secrets/<id>`，若 RUN 把它复制到镜像里就失去意义；检查 Dockerfile 而不是只信 mount。
- **版本漂移**：BuildKit 独立发版，行为（如 frontend 版本、默认 exporter 与 provenance 级别）会随 Engine patch 变化；引用结论时写清 BuildKit 版本。

## Reading Order

- Dockerfile 语法侧：读 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)。
- CLI 与多平台：读 [buildx](/docs/CS/Container/Docker/buildx.md)。
- 产物与签名：读 [Docker 镜像](/docs/CS/Container/Docker/image.md) 与 [供应链安全](/docs/CS/Container/SupplyChain.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)
- [buildx](/docs/CS/Container/Docker/buildx.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)

## References

1. [BuildKit — GitHub](https://github.com/moby/buildkit)
2. [BuildKit Documentation](https://docs.docker.com/build/buildkit/)
3. [LLB definition — buildkit](https://github.com/moby/buildkit/blob/master/solver/pb/ops.proto)
4. [buildkitd configuration — buildkit](https://github.com/moby/buildkit/blob/master/docs/buildkitd.toml.md)
5. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)
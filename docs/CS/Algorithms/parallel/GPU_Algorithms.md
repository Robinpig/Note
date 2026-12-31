## Introduction

GPU 是面向吞吐的**数据并行**处理器：数十到上百个 SM（Streaming Multiprocessor）各自调度大量线程，以 SIMT（Single Instruction, Multiple Threads）方式执行，靠大量驻留线程隐藏访存延迟。GPU 算法设计的核心不是降低总指令数，而是提高**并行度**、**访存合并**与**负载均衡**，并把计算映射到合适的存储层次。

与 [Parallel_Algorithms](/docs/CS/Algorithms/parallel/Parallel_Algorithms.md) 中的 PRAM / work-span 模型相比，GPU 模型额外强调：warp 内锁步执行、全局内存合并访问、共享内存与寄存器容量、occupancy（占用率）与分支发散。

## Execution and Memory Model

- **线程层次**：grid → block → thread；一个 block 内的线程可合作使用 shared memory 与 `__syncthreads()` 同步；不同 block 之间通常不保证调度顺序，需要多 kernel 或协作组（cooperative groups）才能全局同步。
- **Warp / Wavefront**：NVIDIA 以 32 线程为一个 warp（AMD 为 wavefront，通常 64），同一 warp 执行同一条指令；条件分支若 lane 走向不同会**发散（divergence）**，串行执行各分支路径后再汇合，降低有效吞吐。
- **存储层次**：
  - 全局内存（HBM / GDDR）：容量大、延迟高，需通过大量线程与预取隐藏延迟；
  - L2 cache：全芯片共享；
  - shared memory / L1：block 内共享、软件管理，需避免 bank conflict；
  - 寄存器：最快但数量有限，决定 occupancy。
- **Occupancy**：每个 SM 上驻留的 warp 数 / 最大支持数；受寄存器、shared memory、block 大小限制。occupancy 高有利于隐藏延迟，但不是越高越好（寄存器溢出到 local memory 反而变慢）。
- **Coalescing**：warp 内相邻线程访问连续地址时合并成少量内存事务；跨步访问（stride）会放大事务数。结构体数组（AoS）常应改为数组结构体（SoA）以利合并。

## Parallel Primitives

GPU 算法通常由几个可复用的**原语**搭建：

- **Reduce（归约）**：树形归约求 sum / max / min；block 内用 shared memory 树形归约，grid 级用原子操作或多阶段 kernel。注意浮点加法不满足结合律，并行归约结果可能与串行不同，需要确定性时固定归约树。
- **Scan（前缀和）**：Blelloch 树形 scan（up-sweep 归约 + down-sweep 分发）work-efficient，$O(n)$ 功、$O(\log n)$ 深度；工程上常用 block 内 scan + block 间 scan 的两级（decoupled look-back）实现。
- **Gather / Scatter / Stream Compaction**：用 scan 计算输出位置；stream compaction 把满足条件的元素压缩到连续数组，是稀疏计算、碰撞检测的基础。
- **Histogram**：原子加或私有直方图 + 合并；高冲突时用 replicated histogram 或 warp-aggregated atomics。
- **Sort**：bitonic sort 适合小规模与规整并行；radix sort 按位分桶，配合 scan 稳定分区，是 GPU 上大规模排序的主流；merge sort 可做多路归并。
- **Segmented scan / reduce**：在每个分段内独立做 scan，用于稀疏矩阵、图遍历、字符串处理。

## Dense Linear Algebra

- **矩阵乘法（GEMM）**：朴素三重循环并行度足够但访存差；经典优化是**分块（tiling）**：把 A、B 的子块搬入 shared memory，每个线程计算多个输出元素（register tiling），提高算术强度（FLOP/byte）；再结合双缓冲、向量化加载（float4）、bank conflict 规避。
- **cuBLAS / CUTLASS** 等库使用 warp tile、异步拷贝（`cp.async`）、Tensor Core（专门做小矩阵乘加的硬件单元，如 $16\times16\times16$ MMA）达到接近峰值。
- **Roofline 模型**：性能受限于计算峰值或内存带宽中的较小者；算术强度低的操作（如稀疏 SpMV、逐元素运算）是 bandwidth-bound，优先优化访存而不是指令。
- **其他**：Cholesky / LU 分解、共轭梯度、FFT（Stockham / Cooley–Tukey 的并行变体）、Stencil（模板计算，时间分块 + shared memory）。

## Graph and Sparse Algorithms

- **稀疏矩阵向量乘（SpMV）**：CSR 格式按行划分给 warp / block，负载不均（行长度差异大）需按非零元均衡划分（merge-based / balanced CSR）；不规则访问导致带宽利用率低。
- **BFS / 最短路**：按层（frontier）推进；每个 frontier 顶点扩展邻居，用 scan / atomic 去重；大规模图常用方向优化（direction-optimizing BFS，按 frontier 大小切换 push / pull）。
- **PageRank / 迭代图算法**：稀疏矩阵乘 + 归约；可用 pull 方式避免原子写冲突。
- **连通分量 / 最小生成树 / Triangle Counting**：并查集并行化、按边过滤、邻接表交集；三角形计数常用 warp 协作与位图 / 排序邻接表优化。
- **MapReduce / 图框架**：GPU 上的 graph processing 框架（如 Gunrock）把前沿扩展抽象为可配置算子；分布式图计算与 [MapReduce](/docs/CS/Distributed/MapReduce.md) 互补。

## Engineering Practice

- **先 profile 再优化**：用 Nsight Compute / Nsight Systems 看占用率、内存事务、stall 原因（memory dependency / barrier / branching）；不要凭直觉改。
- **合并访问与对齐**：保证 warp 访问 128 字节对齐的连续区间；必要时做 padding（如矩阵列数补到 32 的倍数）避免 bank conflict。
- **减少分支发散**：把条件改为算术 / 掩码或无分支写法；不同 warp 走不同路径可接受，warp 内发散代价高。
- **避免全局同步与原子热点**：原子操作在热点地址串行化；用 block 内归约再原子合并、warp-aggregated atomics。
- **精度与确定性**：`float` 与 `double` 吞吐差异大（消费卡 FP64 常被削减）；`--use_fast_math` 会改变精度与特殊值行为；原子浮点加导致非确定性，需要固定顺序或 Kahan / 双精度补偿。
- **跨平台**：CUDA（NVIDIA）、HIP / ROCm（AMD）、SYCL / oneAPI、OpenCL、Metal（Apple）、WebGPU；算法思路相通，API 与硬件特性（warp 大小、shared memory 容量、Tensor Core 类型）不同。

## Links

- [Parallel_Algorithms](/docs/CS/Algorithms/parallel/Parallel_Algorithms.md)
- [MapReduce](/docs/CS/Distributed/MapReduce.md)
- [Algorithms](/docs/CS/Algorithms/Algorithms.md)

## References

1. Kirk, D. B. & Hwu, W. W. *Programming Massively Parallel Processors*.
2. Harris, M. *Optimizing Parallel Reduction in CUDA*, NVIDIA Developer Technology, 2007.
3. Merrill, D. & Garland, M. *Single-pass Parallel Prefix Scan with Decoupled Look-back*, 2016.
4. Williams, S., Waterman, A. & Patterson, D. *Roofline: An Insightful Visual Performance Model for Multicore Architectures*, 2009.
5. [CUTLASS - NVIDIA](https://github.com/NVIDIA/cutlass)
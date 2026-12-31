## Introduction

**零知识证明**（Zero-Knowledge Proof，ZKP）是一种密码学协议：证明者（Prover）向验证者（Verifier）证明「某个命题为真」，但不泄露除命题为真之外的任何信息。形式化地，一个交互式证明系统需满足：

- **完备性（Completeness）**：命题为真时，诚实验证者以高概率接受；
- **可靠性（Soundness）**：命题为假时，任何作弊证明者让验证者接受的概率很小（或计算上可忽略）；
- **零知识性（Zero-Knowledge）**：存在多项式时间模拟器，在没有证明者私密信息的情况下也能生成与真实交互不可区分的 transcript（通常用「模拟器存在」定义，分完美 / 统计 / 计算零知识）。

零知识证明是现代隐私协议、区块链扩容（zk-Rollup）、隐私货币、可验证计算与身份认证的核心工具。它与 [RSA](/docs/CS/Algorithms/crypto/RSA.md)、[ECC](/docs/CS/Algorithms/crypto/ECC.md) 共用群 / 椭圆曲线 / 哈希等基础组件。

## Interactive Proofs and Schnorr Protocol

以**离散对数知识证明**为例（Schnorr 协议）：证明者知道私钥 $x$，公开 $X = xG$，要证明「知道 $x$」而不暴露 $x$。

1. **承诺（Commit）**：证明者随机选 $r$，发送 $R = rG$；
2. **挑战（Challenge）**：验证者随机发送挑战 $c$；
3. **响应（Response）**：证明者计算 $z = r + c x \pmod n$ 并发送；
4. **验证**：验证者检查 $zG \stackrel{?}{=} R + cX$。

正确性：$zG = (r+cx)G = R + cX$。安全性：

- **可靠性（特殊可靠性）**：若证明者能用两个不同挑战 $c_1 \ne c_2$ 都给出有效响应 $z_1, z_2$，则两式相减得 $(z_1-z_2)G = (c_1-c_2)X$，可提取出 $x = (z_1-z_2)/(c_1-c_2)$，因此作弊者无法同时应对随机挑战；
- **零知识性（HVZK）**：模拟器可先随机选 $z$ 和 $c$，令 $R = zG - cX$，生成的 $(R,c,z)$ 与真实交互同分布（在随机预言机 / 诚实验证者模型下）；真实协议中验证者的挑战若可预知会影响模拟，需要额外技术或 Fiat–Shamir 转换。

**Fiat–Shamir 变换**：用哈希函数模拟随机挑战，把交互式协议转成非交互式证明（NIZK）：令 $c = H(R \| X \| \text{message})$，证明者一次性发送 $(R,z)$，验证者重算 $c$ 并验证。安全性在**随机预言机模型**（ROM）下成立；实现中必须把协议所有上下文与公共参数纳入哈希，避免弱 Fiat–Shamir 攻击（如 Frozen Heart 漏洞）。

## From Proofs to Succinct Arguments

实际零知识应用需要证明**大规模计算**（如「我知道满足某段程序的输入」「这批交易合法」）且证明尽量小、验证快。**zk-SNARK**（Succinct Non-interactive ARgument of Knowledge）将计算编码成算术电路 / 约束系统，并用密码学承诺压缩证明：

- **算术电路 → R1CS / QAP**：把程序编译成加法 / 乘法门或多项式约束；
- **多项式承诺**：证明者对满足约束的多项式做承诺，验证者用少量查询检查恒等式；
- **可靠性来自密码学假设 / 交互**：SNARK 的「argument」表示只对计算能力有限的作弊者可靠；STARK 则常追求**透明（无 trusted setup）**与**抗量子**（纯哈希 + 信息论编码）。

### Common Systems

| 方案 | 证明大小 | 验证 | 可信设置 | 后量子安全 | 特点 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Groth16 | 极小（常数个群元素） | 极快 | 需要（电路相关） | 否（依赖配对） | 成熟、证明小；每个电路需单独 setup |
| PLONK / Halo2 | 较小（对数 / 常数） | 快 | PLONK 需 universal setup；Halo2 透明递归友好 | 否 / 部分 | 通用可信设置、支持自定义门与递归 |
| Bulletproofs | $O(\log n)$ | $O(n)$ 或批量 | 不需要 | 否（离散对数） | 范围证明、无 trusted setup；验证随规模增长 |
| STARK | $O(n\log^2 n)$ 左右（较大） | 较快 | 不需要 | 是（哈希） | 透明、抗量子；证明体积较大 |
| SNARK + 递归（IVC） | 递归压缩后很小 | 快 | 视底层 | 视底层 | 适合无限计算 / zkVM / 区块链 |

> 表中「后量子安全」指底层假设是否被 Shor 算法攻破；基于椭圆曲线配对的 Groth16 / PLONK 在量子计算机下不安全，STARK / 哈希承诺方案更抗量子。

## Polynomial Commitments

多项式承诺（Polynomial Commitment Scheme，PCS）允许对多项式 $f$ 承诺得到简短承诺 $C$，之后证明某点的值 $f(z)=y$ 而不暴露整个多项式。它是 zk-SNARK 的核心：

- **KZG 承诺**：基于配对（BLS12-381 等）与可信设置（需要秘密 $\tau$ 的 powers of $\tau$），承诺为 $C = f(\tau)G$，打开证明为一个群元素；验证常数时间，证明极短；缺点是需要可信设置、量子不安全。
- **IPA（Inner Product Argument）**：基于离散对数，无 trusted setup，证明 $O(\log n)$，验证 $O(n)$ 或批量优化；Bulletproofs 使用。
- **FRI（Fast Reed-Solomon Interactive Oracle Proof）**：基于哈希与 Reed–Solomon 编码，透明、后量子；证明较大但可递归压缩，STARK 使用。
- **Merkle 树承诺**：对向量 / 表格做默克尔承诺，打开某元素需 $O(\log n)$ 路径；简单但证明不「简洁」到常数。

## Applications and Practical Notes

- **区块链**：zk-Rollup 把大量交易在链下执行并生成一个有效性证明，主链只需验证证明；隐私交易证明「输入输出守恒且未双花」而不暴露金额 / 地址。
- **隐私身份与凭证**：证明「满足某条件」（如年龄 ≥ 18、属于某组织）而不泄露具体属性；匿名凭证（Anonymous Credentials）。
- **可验证计算 / 外包计算**：把计算外包给不可信服务器，用证明验证结果；zkVM 让通用程序生成执行证明。
- **隐私集合求交 / 机器学习**：零知识证明与多方安全计算（MPC）、同态加密组合，用于隐私数据分析。
- **实现风险**：电路约束写错（under-constrained）会导致假证明；可信设置仪式若被污染则安全性崩溃；随机数复用、弱 Fiat–Shamir、侧信道都会破坏可靠性；验证者需使用标准库与审计过的电路。

## Links

- [ECC](/docs/CS/Algorithms/crypto/ECC.md)
- [RSA](/docs/CS/Algorithms/crypto/RSA.md)
- [Post_Quantum](/docs/CS/Algorithms/crypto/Post_Quantum.md)
- [Number_Theory](/docs/CS/Algorithms/Number_Theory.md)
- [Security](/docs/CS/Security/Security.md)

## References

1. Goldwasser, S., Micali, S. & Rackoff, C. *The Knowledge Complexity of Interactive Proof Systems*, 1985.
2. Schnorr, C. P. *Efficient Identification and Signatures for Smart Cards*, 1989.
3. Groth, J. *On the Size of Pairing-Based Non-interactive Arguments*, EUROCRYPT 2016.
4. Ben-Sasson, E. et al. *Scalable Zero Knowledge via Cycles of Elliptic Curves*, 2014.
5. [Zero-Knowledge Proofs - Ethereum docs](https://ethereum.org/en/zero-knowledge-proofs/)
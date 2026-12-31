## Introduction

**后量子密码**（Post-Quantum Cryptography，PQC）指能在经典计算机与量子计算机上同时保持安全性的公钥密码体系。量子计算机上的 **Shor 算法**可以在多项式时间内分解大整数、求解有限域 / 椭圆曲线离散对数，因此 [RSA](/docs/CS/Algorithms/crypto/RSA.md) 与 [ECC](/docs/CS/Algorithms/crypto/ECC.md) 在足够大的量子计算机面前会被攻破；**Grover 算法**则把对称密钥搜索从 $O(2^k)$ 降到 $O(2^{k/2})$，因此对称加密需要把安全位数翻倍（AES-256 提供 128 位后量子安全）。

NIST 于 2022–2024 年陆续标准化了一批后量子算法，核心是**格密码**（ML-KEM / ML-DSA / FN-DSA）、**哈希签名**（SLH-DSA）与**编码 / 多变量**候选。迁移策略通常是**混合模式**（经典 + 后量子）与**密码敏捷性**（crypto agility）：协议同时协商两套算法，任一被攻破仍保持安全。

## Quantum Threats

- **Shor 算法**：多项式时间求解整数分解与离散对数，直接破解 RSA、DH、ECDH、ECDSA、DSA；也影响依赖配对 / 离散对数的协议。
- **Grover 算法**：对无结构搜索给出平方加速，将 $k$ 位对称密钥的安全强度降到约 $k/2$ 位；AES-128 约 64 位量子安全，AES-256 约 128 位，因此长期数据应优先 AES-256 / SHA-384 / SHA-512。
- **存储后解密（harvest now, decrypt later）**：攻击者现在截获密文，等未来量子计算机可用再解密；因此长期保密数据（医疗、政务、长期密钥）的迁移应早于签名迁移。
- **量子安全 ≠ 只需要更大密钥**：RSA/ECC 加大密钥只能提高经典难度，Shor 算法仍是多项式；必须更换数学难题。

## Lattice-Based Cryptography

格（lattice）是 $\mathbb{R}^n$ 中由一组线性无关向量整数组合生成的离散点集。格密码基于以下困难问题：

- **SVP（最短向量问题）** / **CVP（最近向量问题）**：在格中找最短非零向量 / 给定目标找最近格点；高维下最坏情况是 NP-hard，且目前没有高效量子算法；
- **LWE（Learning With Errors）**：给定随机矩阵 $A$ 与带小噪声的线性样本 $b = As + e \pmod q$，求 $s$；噪声 $e$ 使问题困难，且可归约到最坏情况格问题；
- **RLWE / MLWE**：在多项式环 / 模数环上定义 LWE 变体，兼顾安全性与计算效率，是 ML-KEM / ML-DSA 的基础。

**格密码的优势**：密钥与密文较小、运算快（可用 NTT 加速多项式乘法）、有较成熟的最坏情况安全性归约；**代价**：参数选择复杂、解密 / 签名容易受侧信道与容错 / 故障注入攻击，需要常数时间与重加密等防护。

## NIST Standards

### ML-KEM (FIPS 203, Kyber)

**密钥封装机制（KEM）**，用于替代 RSA-OAEP / ECDH 做密钥交换：

- 基于 **Module-LWE**，模数 $q=3329$，使用 SHA-3 / SHAKE 作为哈希与 PRF；
- 参数集：ML-KEM-512 / 768 / 1024，对应不同安全级别（约 NIST Level 1 / 3 / 5）；
- 流程：`KeyGen → (pk, sk)`；`Encaps(pk) → (c, K)`；`Decaps(sk, c) → K`；还有隐式拒绝（implicit rejection）抵抗选择密文攻击；
- 密文约 768~1568 字节，公钥约 800~1568 字节，比 ECC 大但远小于经典安全所需的 RSA 密钥；适合 TLS 密钥交换、VPN、SSH 混合握手。

### ML-DSA (FIPS 204, Dilithium)

**数字签名**，基于 **Module-LWE + Module-SIS**，使用「Fiat–Shamir with aborts」拒绝采样：

- 参数 ML-DSA-44 / 65 / 87（Level 2 / 3 / 5）；
- 签名约 2.4~4.6 KB，公钥约 1.3~2.6 KB；比 ECDSA 大，但验证与签名速度较快；
- 签名包含承诺、挑战响应等，需注意非重复随机数 / 侧信道与故障攻击；标准定义了确定性 / 随机化模式。

### SLH-DSA (FIPS 205, SPHINCS+)

**无状态哈希签名**，只依赖哈希函数的安全性（不使用格 / 数论假设）：

- 基于 Merkle 树与 few-time / many-time 签名组合（WOTS+ / FORS），通过 hypertree 支持大量签名；
- 签名很大（约 8~50 KB）且速度和密钥生成较慢，但安全假设最简洁、抗量子攻击面小；
- 适合固件签名、根密钥 / 长期信任根等对签名大小不敏感、追求保守安全基础的场景。

### FN-DSA (Falcon) and Others

- **FN-DSA（Falcon）**：基于 NTRU 格与快速傅里叶采样，签名较小、验证快，但密钥生成与浮点采样实现复杂，侧信道防护要求高；NIST 已选定为额外标准（FIPS 206 草案）。
- **Classic McEliece**：基于编码理论（ Niederreiter 密码），公钥极大（数百 KB~MB），但安全历史长，适合代码签名 / 固件等静态场景。
- **多变量密码（MQ）**：基于多变量二次方程组求解困难，早期候选（如 Rainbow）已被攻破，新方案仍在评估。
- **基于同构（Isogeny）**：SIKE 曾进入 NIST 决赛候选，但 2022 年被 Castryck–Decru 等攻破，说明 PQC 参数与假设仍需审慎评估；不应再使用 SIKE。
- **对称与哈希**：AES-256、SHA-384/512、SHA-3、ChaCha20 等视为量子下仍可用（Grover 下安全位数减半，需选大参数）。

## Migration in Practice

1. **盘点与分类**：列出所有使用 RSA/ECC/DH 的位置（TLS、证书、SSH、代码签名、固件、加密存储），区分「现在需要长期保密」与「只防伪造」的数据。
2. **混合密钥交换**：TLS / QUIC / VPN 中采用 `X25519MLKEM768` 等混合 KEM（经典 ECDH + ML-KEM），即使某一方被攻破仍安全；Cloudflare、Chrome、OpenSSL 等已推进。
3. **混合签名与证书**：证书 / 代码签名逐步引入 ML-DSA 或 SLH-DSA，采用双签名（经典 + PQC）过渡；注意签名与公钥体积对握手 / 存储的影响。
4. **密码敏捷性**：协议与密钥格式应支持算法协商与平滑替换，避免硬编码单一算法；密钥生命周期管理需支持更长密钥与更大签名。
5. **固件 / 长期根密钥**：优先迁移到 SLH-DSA 或保守参数，确保设备十年以上寿命内可验证。
6. **性能与实现安全**：PQC 算法多涉及复杂采样 / NTT，需常量时间实现、防故障注入与侧信道；在资源受限设备上评估 RAM / Flash / 延迟开销。

## Links

- [RSA](/docs/CS/Algorithms/crypto/RSA.md)
- [ECC](/docs/CS/Algorithms/crypto/ECC.md)
- [Miller-Rabin](/docs/CS/Algorithms/crypto/Miller-Rabin.md)
- [Number_Theory](/docs/CS/Algorithms/Number_Theory.md)
- [Security](/docs/CS/Security/Security.md)

## References

1. NIST FIPS 203: *Module-Lattice-Based Key-Encapsulation Mechanism Standard* (ML-KEM), 2024.
2. NIST FIPS 204: *Module-Lattice-Based Digital Signature Standard* (ML-DSA), 2024.
3. NIST FIPS 205: *Stateless Hash-Based Digital Signature Standard* (SLH-DSA), 2024.
4. Regev, O. *On Lattices, Learning with Errors, Random Linear Codes, and Cryptography*, 2005.
5. [Post-Quantum Cryptography - NIST](https://csrc.nist.gov/projects/post-quantum-cryptography)
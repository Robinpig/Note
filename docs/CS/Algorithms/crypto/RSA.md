## Introduction

RSA（Rivest–Shamir–Adleman，1977）是最早的实用公钥加密体制之一，也是数字签名、密钥交换与 PKI 证书体系的历史基石。它的安全性基于**大整数分解困难性**：公开模数 $n=pq$ 很容易计算，但由 $n$ 分解出 $p,q$ 在经典计算模型下没有已知多项式算法；知道 $p,q$ 就能求得私钥指数 $d$。

RSA 的数学核心是欧拉定理（见 [Number_Theory](/docs/CS/Algorithms/Number_Theory.md)）与模幂运算（快速幂）。现代工程中直接使用「教科书 RSA」是不安全的，必须使用带 OAEP 填充的加密或 PSS 填充的签名，并配合足够大的密钥长度。

## Key Generation

1. 随机选择两个大素数 $p \ne q$（各自约 $b/2$ 位），用 [Miller-Rabin](/docs/CS/Algorithms/crypto/Miller-Rabin.md) 检验；
2. 计算 $n = pq$，$\varphi(n) = (p-1)(q-1)$（也可用 Carmichael 函数 $\lambda(n)=\operatorname{lcm}(p-1,q-1)$ 减小私钥指数）；
3. 选择公钥指数 $e$，满足 $1 < e < \varphi(n)$ 且 $\gcd(e,\varphi(n))=1$，常用 $e=65537$（二进制中只有两个 1，加密快且避免小指数攻击）；
4. 计算私钥 $d \equiv e^{-1} \pmod{\varphi(n)}$，用扩展欧几里得求解；
5. 公钥为 $(n,e)$，私钥为 $(n,d)$（实际还保存 $p,q,d_p,d_q,q^{-1}$ 用于 CRT 加速）。

## Encryption and Decryption

- **加密**：$c = m^e \bmod n$；
- **解密**：$m = c^d \bmod n$。

**正确性**：由于 $ed \equiv 1 \pmod{\varphi(n)}$，存在整数 $k$ 使 $ed = 1 + k\varphi(n)$。当 $\gcd(m,n)=1$ 时，由欧拉定理

$$
c^d \equiv m^{ed} \equiv m \cdot (m^{\varphi(n)})^k \equiv m \pmod n.
$$

当 $\gcd(m,n)\ne 1$ 时（极少数情况，$m$ 是 $p$ 或 $q$ 的倍数），可分别模 $p$、模 $q$ 用费马小定理证明 $m^{ed}\equiv m$，再由中国剩余定理合并，结论同样成立。

**CRT 加速**：已知 $p,q$ 时，解密可分别在模 $p$、$q$ 下计算再合并：

$$
m_p = c^{d_p} \bmod p,\quad m_q = c^{d_q} \bmod q,\quad
m = m_q + q\cdot\big((m_p - m_q)\cdot q^{-1} \bmod p\big),
$$

其中 $d_p = d \bmod (p-1)$、$d_q = d \bmod (q-1)$。由于模数减半，计算速度约提升 4 倍（使用时需防侧信道攻击，如计时 / 故障攻击）。

## Security and Padding

RSA 的安全性依赖：

$$
\text{分解 } n \Rightarrow \text{求 } d \quad\text{且}\quad \text{求 } d \Rightarrow \text{分解 } n,
$$

因此「破解 RSA」与「分解大整数」等价（在标准定义下）。当前推荐密钥长度至少 2048 位（2030 年后逐步迁移），4096 位提供更高余量；量子计算机上的 Shor 算法可在多项式时间分解整数，因此后量子密码（如 ML-KEM / Kyber）是长期替代方向。

**为什么必须填充**：

- **确定性加密**：同一明文每次加密结果相同，可被猜测攻击（如小消息空间枚举）；
- **乘法同态**：$E(m_1)\cdot E(m_2) = E(m_1m_2)$，攻击者可构造密文；
- **小指数 / 小消息**：若 $m^e < n$，直接开 $e$ 次方即可恢复；
- **短填充 / 选择密文攻击**：PKCS#1 v1.5 填充易受 Bleichenbacher 自适应选择密文攻击。

工程标准：

- **加密**：RSA-OAEP（Optimal Asymmetric Encryption Padding），基于随机预言机模型，带随机盐，语义安全；
- **签名**：先对消息哈希（SHA-256 / SHA-3），再用 RSA-PSS（带随机盐）或 RSASSA-PKCS1-v1_5 签名；签名的私钥运算 $s = H(m)^d \bmod n$，验证 $s^e \bmod n = H(m)$；
- **密钥封装 / 混合加密**：实际协议（TLS）通常用 RSA-OAEP 加密对称密钥，再以 AES-GCM 等加密数据，而非直接加密长消息。

## Common Pitfalls

- **不要使用教科书 RSA**（无填充）与自研填充；
- **不要复用模数 $n$ 给不同用户或同时用于加密 / 签名**；
- **相同消息用小 $e$ 加密给多个接收者** 可用中国剩余定理恢复明文；
- **Wiener 攻击**：$d$ 过小（$d < n^{1/4}/3$）时可由 $e/n$ 的连分数逼近求出 $d$；
- **共模攻击 / 相关消息攻击**：攻击者获知同一 $n$ 下两条相关消息的密文可恢复明文；
- **侧信道**：计时、缓存、故障注入可泄露 $p,q$ 或 $d$，实现需常量时间与盲化；
- **参数生成**：$p,q$ 应独立随机生成且足够接近（但差不能太小），避免弱素数 / 共享素数（批量 GCD 检查）。

## Complexity

- 密钥生成：随机搜索两个大素数（Miller–Rabin 测试）+ 扩展欧几里得求逆，约 $O(b^2)$ 位运算量级；
- 加密 / 签名私钥运算：$O(\log d)$ 次模乘，约 $O(b^3)$ 位运算（朴素乘法）；用 CRT 与 Montgomery 乘法可大幅加速；
- 公钥运算（$e=65537$）：仅约 17 次模乘，非常快；因此 RSA 加密 / 验签快于解密 / 签名。

## Links

- [Number_Theory](/docs/CS/Algorithms/Number_Theory.md)
- [Miller-Rabin](/docs/CS/Algorithms/crypto/Miller-Rabin.md)
- [ECC](/docs/CS/Algorithms/crypto/ECC.md)
- [Security](/docs/CS/Security/Security.md)

## References

1. Rivest, R. L., Shamir, A. & Adleman, L. *A Method for Obtaining Digital Signatures and Public-Key Cryptosystems*, CACM 1978.
2. [RFC 8017: PKCS #1 RSA Cryptography Specifications](https://datatracker.ietf.org/doc/html/rfc8017)
3. Boneh, D. *Twenty Years of Attacks on the RSA Cryptosystem*, 1999.
4. [RSA - Wikipedia](https://en.wikipedia.org/wiki/RSA_(cryptosystem))
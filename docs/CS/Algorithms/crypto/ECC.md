## Introduction

椭圆曲线密码学（Elliptic Curve Cryptography，ECC）基于**椭圆曲线离散对数问题**（ECDLP）的困难性：在有限域上定义的椭圆曲线群中，已知点 $P$ 与 $kP$，求标量 $k$ 在经典计算下没有已知亚指数算法（一般曲线）。因此 ECC 用比 RSA 短得多的密钥即可达到同等安全强度（例如 256 位 ECC 约等于 3072 位 RSA），在移动端、TLS、区块链、硬件安全模块中广泛使用。

ECC 不是「加密算法」本身，而是一族基于椭圆曲线群的公钥密码原语：可用于密钥交换（ECDH）、数字签名（ECDSA / EdDSA）与公钥加密（ECIES）。实现时必须严格遵循标准曲线与点验证规则。

## Elliptic Curve Group

在素域 $\mathbb{F}_p$（$p > 3$ 素数）上，取短 Weierstrass 方程（$a,b \in \mathbb{F}_p$，$4a^3+27b^2 \not\equiv 0$）：

$$
E: y^2 \equiv x^3 + ax + b \pmod p.
$$

曲线上的点加上一个**无穷远点** $\mathcal{O}$ 构成交换群，单位元为 $\mathcal{O}$，点运算规则：

- **加法** $P=(x_1,y_1)$，$Q=(x_2,y_2)$，$P \ne \pm Q$：
  $$\lambda = \frac{y_2-y_1}{x_2-x_1} \bmod p,\quad x_3 = \lambda^2 - x_1 - x_2,\quad y_3 = \lambda(x_1-x_3)-y_1;$$
- **倍点** $P=Q$（$y_1 \ne 0$）：
  $$\lambda = \frac{3x_1^2+a}{2y_1} \bmod p,\quad x_3 = \lambda^2 - 2x_1,\quad y_3 = \lambda(x_1-x_3)-y_1;$$
- **逆元** $-P = (x_1, -y_1 \bmod p)$；$P + (-P) = \mathcal{O}$；$P + \mathcal{O} = P$。

**实数几何直觉**：两点的连线与曲线交于第三点，取它关于 $x$ 轴的对称点即 $P+Q$；倍点是切线交点再取对称。有限域上「直线」变为模 $p$ 方程，公式相同，只是除法变成模逆元。

**标量乘法** $kP = P + P + \dots + P$ 用**倍加（double-and-add）**：把 $k$ 写成二进制，从高位到低位迭代 `R = 2R`，若当前位为 1 再 `R = R + P`，时间 $O(\log k)$ 次群运算。

```java
Point scalarMul(Point p, BigInteger k, Params params) {
    Point r = Point.INFINITY;
    for (int i = k.bitLength() - 1; i >= 0; i--) {
        r = r.doublePoint(params);
        if (k.testBit(i)) r = r.add(p, params);
    }
    return r;
}
```

## ECDLP and Security

给定曲线 $E$、基点 $G$（阶为素数 $n$）与公钥 $Q = dG$，求私钥 $d \in [1,n-1]$ 即 ECDLP。经典攻击：

- **朴素 / Pollard's Rho**：$O(\sqrt n)$ 时间，$n$ 为 256 位时约 $2^{128}$ 操作，不可行；
- **Pohlig–Hellman**：若阶 $n$ 的因子光滑，可分解为小阶子问题；因此曲线阶必须有大素因子（标准曲线直接用素数阶）；
- **MOV / Frey–Rüning 攻击**：若曲线嵌入度小，可把 ECDLP 归约到有限域离散对数；安全曲线需选择嵌入度大的曲线；
- **无效曲线 / 小子群攻击**：若实现不验证对端公钥是否在正确曲线上、且阶是否满足要求，攻击者用低阶点可逐位泄露私钥。

当前主流安全强度：

| ECC 密钥长度 | 约等效 RSA 长度 | 安全强度 |
| :-- | :-- | :-- |
| 224 | 2048 | 112 bit |
| 256 | 3072 | 128 bit |
| 384 | 7680 | 192 bit |
| 521 | 15360 | 256 bit |

**推荐曲线**：NIST P-256 / P-384、Curve25519 / Ed25519（高效、恒定时间友好、抗扭曲）、secp256k1（比特币 / 以太坊）。自选曲线易被植入后门或参数不安全，生产应使用标准曲线并做点验证（检查点满足曲线方程、非无穷远、阶正确或检查因子）。

## ECDH Key Exchange

1. Alice 选择随机私钥 $a$，计算公钥 $A = aG$；
2. Bob 选择随机私钥 $b$，计算公钥 $B = bG$；
3. 双方交换公钥（需认证以防中间人）；
4. 共享秘密 $S = aB = bA = abG$。

实际协议用**临时密钥 ECDHE** 实现前向保密（每次会话新密钥对，长期私钥只用于签名认证）；共享秘密通常再经 HKDF 派生对称密钥。Curve25519 的 X25519 是 ECDH 的常用实现。

## ECDSA and EdDSA

**ECDSA 签名**（曲线阶为素数 $n$，基点 $G$，私钥 $d$，公钥 $Q=dG$，消息哈希 $z$）：

1. 随机选 $k \in [1,n-1]$（必须每次签名唯一且不可预测）；
2. 计算 $R = kG$，取 $r = R_x \bmod n$（若 $r=0$ 重选）；
3. 计算 $s = k^{-1}(z + r d) \bmod n$（若 $s=0$ 重选）；
4. 签名为 $(r,s)$。

**验证**：检查 $1 \le r,s < n$；计算 $w=s^{-1} \bmod n$、$u_1 = z w \bmod n$、$u_2 = r w \bmod n$、$P = u_1 G + u_2 Q$；若 $P \ne \mathcal{O}$ 且 $P_x \bmod n = r$，则通过。

**关键风险**：

- **nonce 复用**：若两次签名用同一 $k$，由两条 $(r,s)$ 方程可解出 $d$；历史上 Sony PS3、部分比特币钱包漏洞均源于此。应使用 RFC 6979 确定性生成 $k$（基于私钥与消息哈希）或随机数发生器并做故障检查。
- **nonce 可预测 / 偏差**：格攻击可从有偏 $k$ 恢复私钥；
- **延展性**：$(r,s)$ 可改为 $(r,n-s)$ 仍通过验证，部分协议需规范化避免交易哈希变化。

**EdDSA**（如 Ed25519）：在扭曲 Edwards 曲线上使用确定性 nonce（由私钥 + 消息哈希得到），签名验证更简单且天然避免 nonce 复用问题，性能与安全性优于 ECDSA；签名 $(R,s)$ 验证 $sG = R + H(R\|A\|M)A$。

## Implementation Notes

- **恒定时间**：点运算、标量乘法应尽量恒定时间，避免分支与内存访问模式泄露私钥比特；Curve25519 设计上便于恒定时间实现；
- **模逆元**：用 Fermat 小定理 $a^{p-2} \bmod p$ 或扩展欧几里得，注意 $a=0$ 的边界；
- **压缩点**：只存 $x$ 与 $y$ 的奇偶位，约节省一半空间（如比特币公钥压缩）；
- **代数结构扩展**：配对（pairing）与双线性映射用于 BLS 签名、零知识证明与基于身份的加密；椭圆曲线分解法（Lenstra ECM）则用于分解整数。

## Links

- [Number_Theory](/docs/CS/Algorithms/Number_Theory.md)
- [RSA](/docs/CS/Algorithms/crypto/RSA.md)
- [Miller-Rabin](/docs/CS/Algorithms/crypto/Miller-Rabin.md)
- [Security](/docs/CS/Security/Security.md)

## References

1. Koblitz, N. *Elliptic Curve Cryptosystems*, 1987.
2. Miller, V. S. *Use of Elliptic Curves in Cryptography*, 1985.
3. [SEC 1: Elliptic Curve Cryptography](https://www.secg.org/sec1-v2.pdf)
4. Bernstein, D. J. & Lange, T. *SafeCurves: Choosing Safe Curves for Elliptic-Curve Cryptography*.
5. [RFC 6979: Deterministic Usage of DSA and ECDSA](https://datatracker.ietf.org/doc/html/rfc6979)
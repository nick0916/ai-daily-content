---
id: inbox_1004faf7
date: 2026-12-16
source_ref: "[[00-inbox/2026-12-16/1320-lobsters-ai-subexponential-l-1-2-sqrt-12-elliptic-cu-b626]]"
title: "Subexponential L[1/2, sqrt(12)] Elliptic Curve Discrete Logarithms"
url: https://hexagonmath.org/pdf/2612.02490v1
source: lobsters-ai
published_at: 2026-12-16T06:11:31-06:00
fetched_at: 2026-12-29T14:07:14.758091+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "一篇預印本提出橢圓曲線離散對數的次指數演算法，理論複雜度優於先前結果。 **Why** 橢圓曲線離散對數（ECDLP）是 ECC 安全性的基礎，其複雜度會影響密碼參數的選擇。 **How** 作者提出一個確定性演算法，複雜度為 L[1/2, √12]，並指出 secp256k1 因有額外自同態，可降至 L[1/2, √6]。 **What** 原文稱這是真正的 L[1/2] 次指數演算法，先前結果僅勉強次指數；但常數仍屬 galactic 等級，實用性待評估。secp256k1 比 P-256 與 Ed25519（原文作 Ec25519）更容易受此攻擊。"
key_points:
  - "新演算法複雜度為 L[1/2, √12]，原文稱先前的「次指數」ECDL 結果只是勉強次指數"
  - "演算法為確定性，但仍含 galactic 常數；原文認為透過隨機化或啟發式可能加速"
  - "secp256k1 因額外自同態，複雜度為 L[1/2, √6]，弱於 P-256 與 Ed25519 的 L[1/2, √12]"
tags: [elliptic-curve, discrete-logarithm, secp256k1, cryptanalysis, preprint]
topics: [security]
importance: 3
novelty: 4
insight_quality: 3
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## Subexponential L[1/2, sqrt(12)] Elliptic Curve Discrete Logarithms

一篇預印本提出橢圓曲線離散對數的次指數演算法，理論複雜度優於先前結果。

**Why** 橢圓曲線離散對數（ECDLP）是 ECC 安全性的基礎，其複雜度會影響密碼參數的選擇。

**How** 作者提出一個確定性演算法，複雜度為 L[1/2, √12]，並指出 secp256k1 因有額外自同態，可降至 L[1/2, √6]。

**What** 原文稱這是真正的 L[1/2] 次指數演算法，先前結果僅勉強次指數；但常數仍屬 galactic 等級，實用性待評估。secp256k1 比 P-256 與 Ed25519（原文作 Ec25519）更容易受此攻擊。

### 重點
- 新演算法複雜度為 L[1/2, √12]，原文稱先前的「次指數」ECDL 結果只是勉強次指數
- 演算法為確定性，但仍含 galactic 常數；原文認為透過隨機化或啟發式可能加速
- secp256k1 因額外自同態，複雜度為 L[1/2, √6]，弱於 P-256 與 Ed25519 的 L[1/2, √12]

**原文：** [lobsters-ai](https://hexagonmath.org/pdf/2612.02490v1)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

The algorithm still has galactic constants, but unlike the previous "subexponential" ECDL which was ever so barely sub-exponential, this finding is an actual L[1/2] subexponential algorithm. However the algorithm is claimed to be deterministic, so speedups could be possible with smart randomisation / heuristics. 
 Notably, secp256k1 is weaker to this attack (L[1/2,√6], due to having additional endomorphisms) than P-256 and Ec25519. 
 Comments

</details>
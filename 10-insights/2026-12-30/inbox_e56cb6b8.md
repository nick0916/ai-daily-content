---
id: inbox_e56cb6b8
date: 2026-12-30
source_ref: "[[00-inbox/.../inbox_e56cb6b8]]"
title: "The NSA just dropped more info on cryptography breakthroughs and urging everyone to migrate to PQC"
url: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/
source: lobsters-ai
published_at: 2026-12-30T22:46:17+00:00
fetched_at: 2026-12-31T00:35:55.860287+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "NSA 發布後量子密碼（PQC）遷移的聯合聲明，列出多種現有演算法受影響。 **What** 受影響的包括 DSA、IKE group 22/23/24 等已棄用的 Diffie-Hellman 群組、配對式橢圓曲線密碼，以及 P-384 與 P-521 以外的質數域橢圓曲線（如 P-256、Ed25519）；並敦促各方遷移至 PQC。"
key_points:
  - "受影響演算法包括 DSA、IKE group 22/23/24 的已棄用 DH 群組、配對式橢圓曲線密碼"
  - "除 P-384 與 P-521 外的質數域橢圓曲線（如 P-256、Ed25519）同列受影響"
  - "美國政府呼籲各方遷移至後量子密碼（PQC）"
tags: [post-quantum-crypto, nsa, cryptography-migration, security-policy]
topics: [security]
importance: 2
novelty: 3
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## The NSA just dropped more info on cryptography breakthroughs and urging everyone to migrate to PQC

NSA 發布後量子密碼（PQC）遷移的聯合聲明，列出多種現有演算法受影響。

**What** 受影響的包括 DSA、IKE group 22/23/24 等已棄用的 Diffie-Hellman 群組、配對式橢圓曲線密碼，以及 P-384 與 P-521 以外的質數域橢圓曲線（如 P-256、Ed25519）；並敦促各方遷移至 PQC。

### 重點
- 受影響演算法包括 DSA、IKE group 22/23/24 的已棄用 DH 群組、配對式橢圓曲線密碼
- 除 P-384 與 P-521 外的質數域橢圓曲線（如 P-256、Ed25519）同列受影響
- 美國政府呼籲各方遷移至後量子密碼（PQC）

**原文：** [lobsters-ai](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# The NSA just dropped more info on cryptography breakthroughs and urging everyone to migrate to PQC

The following cryptographic algorithms are affected: 
 DSA (Digital Signature Algorithm)
Deprecated Diffie-Hellman groups (such as IKE groups 22, 23 and 24)
Elliptic Curve Pairing-based cryptography
Cryptography based on Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519) 
 Annoyingly we still dont know how many bits of security we should expect to lose in elliptic curves as they are actually deployed 
 Comments

</details>
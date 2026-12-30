---
id: inbox_1fe5fbf0
date: 2026-12-23
source_ref: "[[00-inbox/2026-12-23/1319-infoq-architecture-presentation-from-chaos-to-clarity-moder-a367]]"
title: "Presentation: From Chaos to Clarity: Modern SBOM Practices That Actually Work"
url: https://www.infoq.com/presentations/operationalizing-sboms-eu-cra-compliance/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=Architecture+%26+Design
source: infoq-architecture
published_at: 2026-12-23T11:00:00+00:00
fetched_at: 2026-12-29T13:46:24.084201+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "在 CI 流程中自動產生並簽署軟體物料清單（SBOM），以因應歐盟法規。 **Why** 歐盟 Cyber Resilience Act 的期限將至，團隊需要讓 SBOM 能實際運作。 **How** 在 CI pipeline 中依序建立、補強、充實 SBOM 並用 Cosign 簽署；避免單體式容器，管理多元件生命週期，並以 Transparency Exchange API 擴大分發。 **What** Viktor Petersson 的 InfoQ 演講，分享可落地的現代 SBOM 實務。"
key_points:
  - "CI 中的 SBOM 流程：creation、augmentation、enrichment、Cosign attestation"
  - "避免 monolithic container 陷阱，管理多元件生命週期"
  - "以 Transparency Exchange API 擴大 SBOM 分發，對應歐盟 CRA 期限"
tags: [sbom, supply-chain-security, eu-cra, cosign, ci-pipeline]
topics: [security, engineering.architecture]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Presentation: From Chaos to Clarity: Modern SBOM Practices That Actually Work

在 CI 流程中自動產生並簽署軟體物料清單（SBOM），以因應歐盟法規。

**Why** 歐盟 Cyber Resilience Act 的期限將至，團隊需要讓 SBOM 能實際運作。

**How** 在 CI pipeline 中依序建立、補強、充實 SBOM 並用 Cosign 簽署；避免單體式容器，管理多元件生命週期，並以 Transparency Exchange API 擴大分發。

**What** Viktor Petersson 的 InfoQ 演講，分享可落地的現代 SBOM 實務。

### 重點
- CI 中的 SBOM 流程：creation、augmentation、enrichment、Cosign attestation
- 避免 monolithic container 陷阱，管理多元件生命週期
- 以 Transparency Exchange API 擴大 SBOM 分發，對應歐盟 CRA 期限

**原文：** [infoq-architecture](https://www.infoq.com/presentations/operationalizing-sboms-eu-cra-compliance/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=Architecture+%26+Design)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Viktor Petersson shares strategies for operationalizing Software Bills of Materials (SBOMs) ahead of EU Cyber Resilience Act deadlines. He covers building high-quality SBOMs in CI pipelines through creation, augmentation, enrichment, and Cosign attestation, avoiding monolithic container pitfalls, managing multi-component lifecycles, and scaling distribution using the Transparency Exchange API. By Viktor Petersson

</details>
---
id: inbox_ffc3486a
date: 2026-12-22
source_ref: "[[00-inbox/2026-12-22/1319-infoq-ai-ml-strands-evals-harness-optimization-impro-1391]]"
title: "Strands Evals Harness Optimization Improves Agent Success Rates While Reducing Token Usage"
url: https://www.infoq.com/news/2026/12/strands-harness-optimizer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering
source: infoq-ai-ml
published_at: 2026-12-22T13:00:00+00:00
fetched_at: 2026-12-29T13:46:06.215857+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓系統自動調整 agent 的設定與提示詞，在限制條件下把目標指標拉到最高。 **Why** agent 的 harness 設定與 prompt 靠人工調整耗時，且難以同時兼顧成功率與 token 用量。 **How** 對基準 agent 套用 optimizer，在給定限制下自動調校 harness 設定與 prompts，以最大化指定目標。 **What** AWS 為 Strands Evals 推出 harness optimization；在 τ2-bench telecom 等 benchmark 上，AWS 展示通過率提升且 token 用量下降。"
key_points:
  - "AWS 為 Strands Evals 新增 harness optimization，自動調校 agent harness 設定與 prompts"
  - "可在限制條件下最大化指定目標"
  - "在 τ2-bench telecom 等 benchmark 上通過率提升、token 用量降低"
tags: [strands-evals, aws, harness-optimization, agent-evals, tau2-bench]
topics: [engineering.evals, agents.frameworks]
importance: 3
novelty: 3
insight_quality: 3
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## Strands Evals Harness Optimization Improves Agent Success Rates While Reducing Token Usage

讓系統自動調整 agent 的設定與提示詞，在限制條件下把目標指標拉到最高。

**Why** agent 的 harness 設定與 prompt 靠人工調整耗時，且難以同時兼顧成功率與 token 用量。

**How** 對基準 agent 套用 optimizer，在給定限制下自動調校 harness 設定與 prompts，以最大化指定目標。

**What** AWS 為 Strands Evals 推出 harness optimization；在 τ2-bench telecom 等 benchmark 上，AWS 展示通過率提升且 token 用量下降。

### 重點
- AWS 為 Strands Evals 新增 harness optimization，自動調校 agent harness 設定與 prompts
- 可在限制條件下最大化指定目標
- 在 τ2-bench telecom 等 benchmark 上通過率提升、token 用量降低

**原文：** [infoq-ai-ml](https://www.infoq.com/news/2026/12/strands-harness-optimizer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

AWS released harness optimization for Strands Evals, a feature that automatically tunes agent harness settings and prompts to maximize a target objective subject to constraints. By applying the optimizer on a baseline agent, AWS showed it improved pass rate and token usage on τ2-bench telecom and other benchmarks. By Anthony Alford

</details>
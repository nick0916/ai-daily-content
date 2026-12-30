---
id: inbox_e553af69
date: 2026-12-18
source_ref: "[[00-inbox/2026-12-18/1318-openai-blog-from-better-models-to-faster-inference-w-aa97]]"
title: "From better models to faster inference with Etched"
url: https://openai.com/index/faster-inference-with-etched
source: openai-blog
published_at: 2026-12-18T00:00:00+00:00
fetched_at: 2026-12-29T13:28:56.823100+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用 AI 模型自己寫並調校晶片上的運算程式，28 小時就逼近硬體效能上限。 **What** OpenAI 與 Etched 合作，OpenAI 模型加速了 Etched 晶片上的推論；在 28 小時內建出並優化 Kimi-K3 kernel，達到估計效能上限的 97%。原文僅有簡短摘要，未說明具體方法或絕對效能數字。"
key_points:
  - "在 Etched 晶片上為 Kimi-K3 建立並優化 kernel，耗時 28 小時"
  - "達到估計效能上限的 97%"
  - "由 OpenAI 模型協助完成 kernel 開發與優化"
tags: [inference, kernel, etched, kimi-k3, ai-hardware]
topics: [engineering.inference, foundation_models.gpt]
importance: 3
novelty: 4
insight_quality: 3
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## From better models to faster inference with Etched

用 AI 模型自己寫並調校晶片上的運算程式，28 小時就逼近硬體效能上限。

**What** OpenAI 與 Etched 合作，OpenAI 模型加速了 Etched 晶片上的推論；在 28 小時內建出並優化 Kimi-K3 kernel，達到估計效能上限的 97%。原文僅有簡短摘要，未說明具體方法或絕對效能數字。

### 重點
- 在 Etched 晶片上為 Kimi-K3 建立並優化 kernel，耗時 28 小時
- 達到估計效能上限的 97%
- 由 OpenAI 模型協助完成 kernel 開發與優化

**原文：** [openai-blog](https://openai.com/index/faster-inference-with-etched)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

OpenAI models sped up inference on Etched chips. In 28 hours, they built and optimized a Kimi-K3 kernel to reach 97% of its estimated performance ceiling.

</details>
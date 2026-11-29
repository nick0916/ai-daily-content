---
id: inbox_35f844c8
date: 2026-11-28
source_ref: "[[00-inbox/2026-11-28/0258-infoq-main-google-enhances-its-open-source-maxtext-4e37]]"
title: "Google Enhances its Open-Source MaxText Training Framework for Long-Context Training"
url: https://www.infoq.com/news/2026/11/google-long-context-training/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-11-28T16:00:00+00:00
fetched_at: 2026-11-29T03:11:52.480488+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Google 在開源訓練框架 MaxText 加入多種平行化策略，讓模型能用超長上下文訓練。 **Why** 長上下文訓練會遇到運算、記憶體與通訊三方面的瓶頸。 **How** 在 MaxText 整合四種 context-parallelism 策略。 **What** MaxText 是 Google 以 JAX 打造的開源訓練框架，更新後可在 Cloud TPU 上以最長 1,400 萬 token 的上下文長度訓練 LLM。原文僅有摘要，未提供四種策略的名稱與效能數字。"
key_points:
  - "MaxText 整合四種 context-parallelism 策略"
  - "支援在 Cloud TPU 上訓練最長 1,400 萬 token 的上下文"
  - "目標是緩解長上下文訓練的運算、記憶體與通訊瓶頸"
tags: [maxtext, jax, long-context, tpu, context-parallelism]
topics: [research.training]
importance: 3
novelty: 3
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## Google Enhances its Open-Source MaxText Training Framework for Long-Context Training

Google 在開源訓練框架 MaxText 加入多種平行化策略，讓模型能用超長上下文訓練。

**Why** 長上下文訓練會遇到運算、記憶體與通訊三方面的瓶頸。

**How** 在 MaxText 整合四種 context-parallelism 策略。

**What** MaxText 是 Google 以 JAX 打造的開源訓練框架，更新後可在 Cloud TPU 上以最長 1,400 萬 token 的上下文長度訓練 LLM。原文僅有摘要，未提供四種策略的名稱與效能數字。

### 重點
- MaxText 整合四種 context-parallelism 策略
- 支援在 Cloud TPU 上訓練最長 1,400 萬 token 的上下文
- 目標是緩解長上下文訓練的運算、記憶體與通訊瓶頸

**原文：** [infoq-main](https://www.infoq.com/news/2026/11/google-long-context-training/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

To address the computational, memory, and communication bottlenecks of long-context training, Google has integrated four context-parallelism strategies into MaxText, its open-source JAX training framework, enabling LLM training with context lengths up to 14 million tokens on Cloud TPUs. By Sergio De Simone

</details>
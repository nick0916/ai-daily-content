---
id: inbox_13a0f0fc
date: 2026-12-11
source_ref: "[[00-inbox/2026-12-11/0341-tomasz-tunguz-an-a-for-effort-f398]]"
title: "An A for Effort"
url: https://tomtunguz.com/state-of-the-art-on-your-laptop/
source: tomasz-tunguz
published_at: 2026-12-11T00:00:00+00:00
fetched_at: 2026-12-30T03:45:55.922514+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "要 AI 更聰明，選更大的模型比把小模型的思考強度開到最高更划算。 **Why** 本地模型已追上免費版 ChatGPT 的水準，此時「思考強度」成為新的調整參數，需要知道它值不值得花錢。 **How** 作者用 Artificial Analysis Intelligence Index 與 BenchLeader 的 17 個模型數據比較不同 effort 設定下的分數、成本與 token 用量；laptop 模型每個 token 只啟動約 3b 參數，低於約 7b 的門檻，拉高推理也沒用。 **What** 基礎設定下 Gemini 4 Hydrogen、GPT-6 Luna、Qwen4 35B 智力相近，拉高 effort 後 Hydrogen 分數翻倍、Luna 近三倍、Qwen 持平。effort 從最低到最高讓每任務成本乘以 1.4 倍（Qwen）到近 20 倍（Claude Sonnet 5.5）；Gemini 4 Neon 中等 effort（$1.90）勝過 Hydrogen xhigh（$3.16）且 token 用量只有三分之一。"
key_points:
  - "effort 每升一級成本約 ×1.7；每級加分：Google 約 5、Anthropic 約 2.5、OpenAI 約 1.3"
  - "智力翻倍所需 token：Gemini 4 Hydrogen 約 11 倍、Claude Sonnet 5.5 約 14 倍；GPT-6 Luna 約 25 倍才近三倍"
  - "Gemini 4 Neon 中等 effort ($1.90) 勝過 Hydrogen xhigh ($3.16)；Claude Fable 5.2 中等 ($3.80) 勝過 Sonnet 與 Opus 最高 ($10)；本地則載入 RAM 放得下的最大模型、用低 effort"
tags: [reasoning-effort, model-size, cost-efficiency, local-models, artificial-analysis]
topics: [engineering.inference, engineering.evals, foundation_models.open_weights]
importance: 3
novelty: 4
insight_quality: 5
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## An A for Effort

要 AI 更聰明，選更大的模型比把小模型的思考強度開到最高更划算。

**Why** 本地模型已追上免費版 ChatGPT 的水準，此時「思考強度」成為新的調整參數，需要知道它值不值得花錢。

**How** 作者用 Artificial Analysis Intelligence Index 與 BenchLeader 的 17 個模型數據比較不同 effort 設定下的分數、成本與 token 用量；laptop 模型每個 token 只啟動約 3b 參數，低於約 7b 的門檻，拉高推理也沒用。

**What** 基礎設定下 Gemini 4 Hydrogen、GPT-6 Luna、Qwen4 35B 智力相近，拉高 effort 後 Hydrogen 分數翻倍、Luna 近三倍、Qwen 持平。effort 從最低到最高讓每任務成本乘以 1.4 倍（Qwen）到近 20 倍（Claude Sonnet 5.5）；Gemini 4 Neon 中等 effort（$1.90）勝過 Hydrogen xhigh（$3.16）且 token 用量只有三分之一。

### 重點
- effort 每升一級成本約 ×1.7；每級加分：Google 約 5、Anthropic 約 2.5、OpenAI 約 1.3
- 智力翻倍所需 token：Gemini 4 Hydrogen 約 11 倍、Claude Sonnet 5.5 約 14 倍；GPT-6 Luna 約 25 倍才近三倍
- Gemini 4 Neon 中等 effort ($1.90) 勝過 Hydrogen xhigh ($3.16)；Claude Fable 5.2 中等 ($3.80) 勝過 Sonnet 與 Opus 最高 ($10)；本地則載入 RAM 放得下的最大模型、用低 effort

**原文：** [tomasz-tunguz](https://tomtunguz.com/state-of-the-art-on-your-laptop/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Read on tomtunguz.com → You can run a model on your laptop today that is as smart as the free version of ChatGPT. Once local capability catches up to the cloud, another parameter starts to matter far more : effort. 
 Just like a person, you can ask an AI model to think harder about a problem. Yet the data across 17 models reveals a counterintuitive rule : model size beats thinking effort, both in the cloud & on your laptop. 
 

 At their base settings, Google’s Hydrogen, OpenAI’s Luna, & Qwen 4 35b sit at roughly the same level of intelligence, even though the first two live in the cloud & the third runs on a laptop. 1 , 2 , 3 Turn up the effort, however, & their paths split apart. Hydrogen doubles its score & Luna nearly triples from its lowest setting, while Qwen stays flat. 4 
 The gap comes down to model architecture. Because the laptop model activates only about 3b of its 35b parameters on each token, it sits below the roughly 7b threshold where longer reasoning starts to pay off. 5 Looking across the broader market shows why extra effort is such an uneven lever. 
 Turning effort from its lowest setting to its highest multiplies the cost per task anywhere from 1.4x on Qwen to nearly 20x on Claude Sonnet 5.5, with each step up adding roughly 1.7x to the bill. 6 
 

 Even when you pay that multiple, vendors convert extra thinking into intelligence at very different rates. On the tracker’s scale, each step up adds about 5 points for Google’s models & 2.5 for Anthropic’s, compared with just 1.3 for OpenAI’s. 6 
 

 Even where effort works, it demands a steep rise in token volume. Doubling intelligence took 11 times as many tokens for Gemini 4 Hydrogen & about 14 times for Claude Sonnet 5.5, while GPT-6 Luna burned through roughly 25 times as many to nearly triple its score. 6 
 That is why running a bigger model at low or medium effort beats pushing a smaller model to its maximum. At medium effort, Gemini 4 Neon ($1.90) outscores Hydrogen at xhigh ($3.16) while using a third of the tokens, just as Claude Fable 5.2 at medium ($3.80) beats both Sonnet & Opus at max ($10). 6 The same rule holds on a laptop, where tokens are free & your real budget is time & memory : load the largest model that fits in RAM at low effort instead of asking a smaller one to grind. 
 High effort is sold as if it were a fixed amount of thought. It is not. Just like students, there are those who grind & those who know. Both can earn the A, though one pays far more for the grade. 
 
 
 
 
 Artificial Analysis Intelligence Index v5.0.2, Gemini 4 Hydrogen, captured 2026-12-11 : https://artificialanalysis.ai/models/gemini-4-hydrogen ↩︎ 
 
 
 Artificial Analysis Intelligence Index v5.0.2, GPT-6 Luna, captured 2026-12-11 : https://artificialanalysis.ai/models/gpt-6-luna ↩︎ 
 
 
 Artificial Analysis Intelligence Index v5.0.2, Qwen4 35B A3B, captured 2026-12-11 : https://artificialanalysis.ai/models/qwen4-35b-a3b ↩︎ 
 
 
 Artificial Analysis publishes no medium level for Qwen4 35B A3B. ↩︎ 
 
 
 Scale or Reason? A Compute-Equivalent Analysis of Reasoning Distillation, EMNLP 2026 : https://arxiv.org/html/2509.22193v3 ↩︎ 
 
 
 BenchLeader table of Artificial Analysis Intelligence Index runs by effort setting, 2026-12-11 : https://www.benchleader.com/effort ; averages across 16 models, two of them Google’s ; cost per benchmark task at hosted prices ↩︎ ↩︎ ↩︎ ↩︎

</details>
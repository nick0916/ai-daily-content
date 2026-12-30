---
id: inbox_ab0241b3
date: 2026-12-03
source_ref: "[[00-inbox/2026-12-03/1318-openai-blog-how-we-measure-alignment-a9a9]]"
title: "How we measure alignment"
url: https://openai.com/index/how-we-measure-alignment
source: openai-blog
published_at: 2026-12-03T12:00:00+00:00
fetched_at: 2026-12-29T13:30:32.256440+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "OpenAI 說明如何用多層方法衡量模型是否「對齊」，並坦承各方法的侷限。 **How** 結合靜態 evals、訓練與部署期間的監控，以及對抗式稽核三種方式。 **What** 文章逐一說明每種方法能揭露什麼、哪裡不足。原文摘要未提供具體指標或數字。"
key_points:
  - "三種方法：靜態 evals、訓練與部署期間監控、對抗式稽核"
  - "每種方法各自能揭露的內容不同"
  - "文章同時說明各方法的不足之處"
tags: [alignment, evals, adversarial-auditing, monitoring, openai]
topics: [engineering.evals, research.training]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## How we measure alignment

OpenAI 說明如何用多層方法衡量模型是否「對齊」，並坦承各方法的侷限。

**How** 結合靜態 evals、訓練與部署期間的監控，以及對抗式稽核三種方式。

**What** 文章逐一說明每種方法能揭露什麼、哪裡不足。原文摘要未提供具體指標或數字。

### 重點
- 三種方法：靜態 evals、訓練與部署期間監控、對抗式稽核
- 每種方法各自能揭露的內容不同
- 文章同時說明各方法的不足之處

**原文：** [openai-blog](https://openai.com/index/how-we-measure-alignment)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

We measure alignment through static evals, monitoring during training and deployment, and adversarial auditing. We explain what each approach can reveal and where it falls short.

</details>
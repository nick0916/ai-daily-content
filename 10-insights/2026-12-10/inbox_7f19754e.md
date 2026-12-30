---
id: inbox_7f19754e
date: 2026-12-10
source_ref: "[[00-inbox/2026-12-10/1318-openai-blog-reconstructing-molecular-structures-with-d5d4]]"
title: "Reconstructing molecular structures with AI"
url: https://openai.com/index/reconstructing-molecular-structures-with-ai
source: openai-blog
published_at: 2026-12-10T08:00:00+00:00
fetched_at: 2026-12-29T13:29:55.024221+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "OpenAI 與 Ligo Biosciences 建了一套測試，檢驗 AI 能否重建分子結構；較簡單的結構已能追平專家。 **Why** 冷凍電鏡（cryo-EM）分析需要專業判斷，需要基準來衡量 AI 的實際能力。 **How** 兩者共同建立 CryoAnalysisBench，以 100 個 cryo-EM 任務評測模型。 **What** GPT-6.2 Astra 在部分較簡單的分子結構上達到專家水準；原文未提供其他分數或較複雜結構的結果。"
key_points:
  - "CryoAnalysisBench：OpenAI 與 Ligo Biosciences 合作，包含 100 個 cryo-EM 任務"
  - "GPT-6.2 Astra 在部分較簡單的分子結構上與專家結果相當"
  - "原文未揭露完整分數與較難任務的表現"
tags: [cryoanalysisbench, cryo-em, gpt-6-2-astra, scientific-benchmark, ligo-biosciences]
topics: [engineering.evals, foundation_models.gpt]
importance: 3
novelty: 3
insight_quality: 3
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## Reconstructing molecular structures with AI

OpenAI 與 Ligo Biosciences 建了一套測試，檢驗 AI 能否重建分子結構；較簡單的結構已能追平專家。

**Why** 冷凍電鏡（cryo-EM）分析需要專業判斷，需要基準來衡量 AI 的實際能力。

**How** 兩者共同建立 CryoAnalysisBench，以 100 個 cryo-EM 任務評測模型。

**What** GPT-6.2 Astra 在部分較簡單的分子結構上達到專家水準；原文未提供其他分數或較複雜結構的結果。

### 重點
- CryoAnalysisBench：OpenAI 與 Ligo Biosciences 合作，包含 100 個 cryo-EM 任務
- GPT-6.2 Astra 在部分較簡單的分子結構上與專家結果相當
- 原文未揭露完整分數與較難任務的表現

**原文：** [openai-blog](https://openai.com/index/reconstructing-molecular-structures-with-ai)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

OpenAI and Ligo Biosciences built CryoAnalysisBench to test AI on 100 cryo-EM tasks. GPT-6.2 Astra matched expert results on some simpler molecular structures.

</details>
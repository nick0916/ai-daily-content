---
id: inbox_b81b18c1
date: 2026-11-30
source_ref: "[[00-inbox/2026-11-30/1318-interconnects-my-recent-talks-on-the-state-of-post-tra-9bcd]]"
title: "My recent talks on the state of post-training & open models"
url: https://www.interconnects.ai/p/my-recent-talks-on-the-state-of-post
source: interconnects
published_at: 2026-11-30T14:15:28+00:00
fetched_at: 2026-12-29T13:36:32.748864+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Nathan Lambert 整理近期三場關於後訓練與開源模型的演講，附投影片與影片。 **Why** 他認為後訓練與開源模型日益交織，開源模型經濟要如何持續資助下一代模型仍不明確。 **How** 三場演講分別從自身研究回顧、開源模型現況全覽、開源模型的經濟模式切入。 **What** 內容包含：(1) Cornell AI Seminar「Pushing Frontiers in Open Language Model Post-Training」，列出 harness 設計、character training、開源 RL 環境、RL 推理效率、RL scaling laws、multi-agent scaling laws 等研究缺口；(2) 「The State of Open Models」，涵蓋授權、競爭力、蒸餾影響與開放的風險效益；(3) 「How Open Models Win (Economically)」，於 Fireworks Forge 發表。投影片以其開源 Markdown 工具 Colloquium 製作。"
key_points:
  - "後訓練在 18 個月內從輕量流程變成前沿模型進展的核心槓桿"
  - "列出 6 個文獻中被低估的研究問題：harness 設計、character training、開源 RL 環境、RL 推理效率、RL scaling laws、multi-agent scaling laws"
  - "開源模型經濟：多家公司收斂到「開源模型後訓練與推論」產品，但經濟面碎片化，下一代開源模型的資金來源不明"
tags: [post-training, open-models, rlvr, open-model-economy, talks]
topics: [research.training, foundation_models.open_weights]
importance: 2
novelty: 2
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## My recent talks on the state of post-training & open models

Nathan Lambert 整理近期三場關於後訓練與開源模型的演講，附投影片與影片。

**Why** 他認為後訓練與開源模型日益交織，開源模型經濟要如何持續資助下一代模型仍不明確。

**How** 三場演講分別從自身研究回顧、開源模型現況全覽、開源模型的經濟模式切入。

**What** 內容包含：(1) Cornell AI Seminar「Pushing Frontiers in Open Language Model Post-Training」，列出 harness 設計、character training、開源 RL 環境、RL 推理效率、RL scaling laws、multi-agent scaling laws 等研究缺口；(2) 「The State of Open Models」，涵蓋授權、競爭力、蒸餾影響與開放的風險效益；(3) 「How Open Models Win (Economically)」，於 Fireworks Forge 發表。投影片以其開源 Markdown 工具 Colloquium 製作。

### 重點
- 後訓練在 18 個月內從輕量流程變成前沿模型進展的核心槓桿
- 列出 6 個文獻中被低估的研究問題：harness 設計、character training、開源 RL 環境、RL 推理效率、RL scaling laws、multi-agent scaling laws
- 開源模型經濟：多家公司收斂到「開源模型後訓練與推論」產品，但經濟面碎片化，下一代開源模型的資金來源不明

**原文：** [interconnects](https://www.interconnects.ai/p/my-recent-talks-on-the-state-of-post)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

I haven’t had as much time to write in the last month because I’ve been giving a flurry of talks and lectures on our research here at Interconnects and for my new post-training non-profit, Trillium Labs . The recordings and slides are all available and likely of interest to many of my subscribers. Overall, post-training and open models are becoming more intertwined, as the ownership of intelligence and post-training more efficient models in specialized domains are becoming core offerings of the open model economy. Share 1. Pushing Frontiers in Open Language Model Post-Training This talk is a reflection on my core research work over the last few years, where the title is an homage to the Tülu 3 paper which coined RLVR. I cover how post-training has changed so quickly. In just 18 months, post-training went from a fairly lightweight process to the core lever of frontier model progress. The core of this talk is reflecting on what this means for the new most important research questions of the field. I make a list of the research questions that are currently vastly underexplored in the literature: Harness specialization and design – How do we design environments for context management that enable new paradigms of using LLMs? Character training – How do we create the personality of models and how does this impact safety, trust, and diffusion of LLMs? Open-source RL environments – How do we create scalable, open data methods? Reasoning efficiency in RL – How do we control and manipulate the reasoning efficiency of LLMs? Scaling laws for RL – How do we design a principled experimentation methodology for large-scale post-training? Multi-agent scaling law s – What are the main axes of inquiry into multi-LLM systems and collaborations? The talk concludes with some more reflections on RSI from me. I discuss how academics should react to it, which projects of mine would be near automatable, what pieces of science are lasting, and how my job has changed this year. Slides — YouTube — originally given at the Cornell University CS Department AI Seminar 2. The State of Open Models This is a talk I’ve wanted to give for a while (and will continue to update over the years)! It’s a complete deck on the state of open models: What they are, how licenses work and are changing (e.g. revenue share), how competitive open models are, signs people are using them, distillation’s impact, and how we balance the risks and benefits of openness! It was nice to get to talk through all the issues of this complex web in one place, and with more nuance than you often can in the written word. The next time I give this talk will include an update on the impact of the chip controls added in recent months . Slides — YouTube 3. How Open Models Win (Economically) One of the recurring pieces I have on Interconnects is covering the shape of the open model economy. I’ve long stated that open models need to optimize for something a bit different than the closed labs, and that it’ll take longer to grow as an economically viable ecosystem . This talk focuses on how numerous companies are converging on the “open model post-training and inference” style product, but how the economics are fragmented and it’s not clear how we’re going to continue funding the building of the next open model generations. This talk covers what the ecosystem should do to accelerate this process and get to a competitive economic engine sooner. Slides — YouTube — related article, " How big is the open model economy today? ” — originally presented at Fireworks Forge The core summary of the state of the industry is captured on Slide 18: Now that these have settled down, I’ll be translating many of these lessons back to my writing. I will continue to share some of my more educational content only on YouTube (e.g. more RL lectures coming soon), so subscribe there if it suits you. All slides are built with my open-source Markdown slide tool, Colloquium . I opted to not release these in the podcast feed due to their visual nature. Feel free to let me know if you think I should’ve included these. P.S. We now sell great quality Interconnects merch ! I’ve wanted to do this for a few years, and we finally made time to get it done right. Paid subscribers get a discount here . Happy holidays!

</details>
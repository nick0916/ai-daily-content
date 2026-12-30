---
id: inbox_63d2fb3c
date: 2026-12-21
source_ref: "[[00-inbox/2026-12-21/1319-substack-tanay-specialist-models-in-the-age-of-generali-3ed5]]"
title: "Specialist Models in the Age of Generalists"
url: https://www.tanayj.com/p/specialist-models-in-the-age-of-generalists
source: substack-tanay
published_at: 2026-12-21T23:15:30+00:00
fetched_at: 2026-12-29T13:47:30.094200+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "通用大模型越來越能自己做事，但專用小模型仍會因速度、成本與輸出品質而保有位置。 **Why** 隨著 LLM 在寫程式、電腦操作與長時任務上變強，甚至能做動畫和控制機器人，外界會問專用模型還需不需要存在。 **How** 作者提出專用模型的三個立足理由：速度（機器人控制迴圈 100–200Hz、語音 turn detection）、成本（部署到生產環境的 ROI）、輸出缺口（照片級擬真影像、表格時間序列預測）；並主張專用模型應被設計成給 LLM 當工具呼叫，能接受更詳細精確的輸入與局部編輯，且具備 zero-shot 能力。 **What** 文中以 TypeSafe 的 Jev 為例，這類 decision model 以結構化機率輸出做零樣本分類，效能與 LLM 相當但速度快 10 倍以上、成本大幅降低，現已成為獨立類別，連 OpenAI 也推出自家版本。作者將專用模型版圖分為認知基元、感知、生成、預測、實體控制五類，並認為效能與延遲的優勢比服務成本優勢更耐久。"
key_points:
  - "專用模型的三個存在理由：速度（如機器人 100–200Hz 控制迴圈）、成本/ROI、LLM 做不到或需借助的輸出（如照片級影像、表格預測）"
  - "Decision model（如 TypeSafe Jev）效能與 LLM 相當、速度 10 倍以上，且零樣本可跨領域使用；OpenAI 也已推出自家版本"
  - "設計原則：以「被 LLM 呼叫」為前提打造專用模型，接受詳細輸入與局部編輯；例如 Figure 把兩個機器人模型端到端一起訓練以便互相求助"
tags: [specialist-models, decision-models, llm-as-orchestrator, zero-shot, robotics]
topics: [engineering.architecture, foundation_models.gpt]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## Specialist Models in the Age of Generalists

通用大模型越來越能自己做事，但專用小模型仍會因速度、成本與輸出品質而保有位置。

**Why** 隨著 LLM 在寫程式、電腦操作與長時任務上變強，甚至能做動畫和控制機器人，外界會問專用模型還需不需要存在。

**How** 作者提出專用模型的三個立足理由：速度（機器人控制迴圈 100–200Hz、語音 turn detection）、成本（部署到生產環境的 ROI）、輸出缺口（照片級擬真影像、表格時間序列預測）；並主張專用模型應被設計成給 LLM 當工具呼叫，能接受更詳細精確的輸入與局部編輯，且具備 zero-shot 能力。

**What** 文中以 TypeSafe 的 Jev 為例，這類 decision model 以結構化機率輸出做零樣本分類，效能與 LLM 相當但速度快 10 倍以上、成本大幅降低，現已成為獨立類別，連 OpenAI 也推出自家版本。作者將專用模型版圖分為認知基元、感知、生成、預測、實體控制五類，並認為效能與延遲的優勢比服務成本優勢更耐久。

### 重點
- 專用模型的三個存在理由：速度（如機器人 100–200Hz 控制迴圈）、成本/ROI、LLM 做不到或需借助的輸出（如照片級影像、表格預測）
- Decision model（如 TypeSafe Jev）效能與 LLM 相當、速度 10 倍以上，且零樣本可跨領域使用；OpenAI 也已推出自家版本
- 設計原則：以「被 LLM 呼叫」為前提打造專用模型，接受詳細輸入與局部編輯；例如 Figure 把兩個機器人模型端到端一起訓練以便互相求助

**原文：** [substack-tanay](https://www.tanayj.com/p/specialist-models-in-the-age-of-generalists)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

I’m Tanay Jaipuria, a partner at Wing and this is a weekly newsletter about the business of the technology industry. To receive Tanay’s Newsletter in your inbox, subscribe here for free: Subscribe now Hi friends, Over the last few months, with improvements in particular OpenAI’s Astra models, it seems that LLMs may be make videos and control robots, which at least a few months ago were not really considered in the realm of LLMs. While those point to a world where LLMs may rule everything, we’re also seeing the rise of decision models which began with the launch of TypeSafe’s Jev and has now become a model category of its own. Today I’ll discuss what these together indicate about specialist models and where they may end up. In this piece, I’ll cover: LLMs and how far they have come The rise of Jev and Decision Models The Case for Specialist Models The Specialist Model Landscape I. The Reach of the Generalist LLM Initially, specialist models have existed and taken off in areas where LLMs couldn’t do the task at all. Examples included image generation models with Midjourney and others, video generation models with Seedance and others. Now, as LLMs have gotten better at coding, computer use, visual reasoning and long-horizon work, the sets of things that they are able to do has evolved. Astra is able to make animated videos and 3d videos using blender or writing its own animation engines from scratch. It can even do fluid dynamics if needed in code. We’re seeing something similar with Robotics, where LLMs are making amazing progress on controlling unseen robots either directly or through approaches such as code-as-policy, and top many benchmarks. All this may point to a world where no other models are needed, and all we have are various distilled LLMs at various prices. II. Jev and Decision Models But Jev, which has also taken off in the last few months, points to the opposite case of this. When TypeSafe launched Jev in September, it took the world by storm. Its decision model essentially takes in various inputs and returns structured outputs in the form of probabilities for a set of questions. In many ways, Jev was a zero-shot classification model, taking a workload (classification) which LLMs could do, but maybe were a bit of an overkill for, and building a specialized model for that workload that can still work out of the box across many domains and verticals for that use case (and so still ~zero shot). Now decision models have become its own category, with even OpenAI among others launching its own decision model. And while LLMs can be used for these, decision models give performance on par with LLMs at 10x+ speeds and massive cost benefits, changing the nature of what’s possible in applications given the speed and cost benefits. III. The Case for Specialists I do think that an LLM, a capable enough LLM with the right code and tools, will be able to reach basically any output a few years from now. And so the question becomes, where do specialists earn that place? And what needs to be true to want to use a specialist? I see a few main reasons: Speed : If the workload volume is somewhat real-time or the experience is heavily degraded at slower speeds, there will be an opportunity for specialized models that can meet those speed requirements. Examples include control loops in robots that may need 100-200Hz, or a voice agent that needs turn detection. Cost: Ultimately, as we think about diffusion of AI into production and solving this adoption and diffusion gap, cost/ROI plays a real role. While it is amazing that the most frontier LLM can create the same output as say a video model or a much smaller robotics model, the cost of the model in production will play an important role. Specialized models such as Jev that can offer a better much performance to cost trade-off can earn their place on that basis. Output gaps: Lastly, the other is things where an LLM just can’t do as good a job as specialized models or needs them to create the final output. One example is Astra can create great 3d renders using Blender, but needs an image model for very photorealistic images. Similarly, it could do linear regression to help forecast numbers from a table from scratch each time, but maybe a foundation model trained on those numbers will outperform that. On this last piece, I think that’s where zero-shot models play a big role. In an ideal world, many of these specialized models are used as tools by a core LLM. If these tools are narrow in the set of tasks they do but quite general across domains, then they can be used directly by the core model, let’s say instead of the core LLM trying to train from scratch a very small model for X purpose. They should ideally also have fine-tuning APIs to improve in their domain, but zero shot performance is important since it allows harnesses/LLMs to prefer to use them rather than try to get to their level from scratch each time. IV. Specialist Model Landscape Below is my attempt at laying out some of the examples of these specialist models and what the landscape looks like. Broadly, these span five different areas. Cognitive primitives such as classification, routing, etc. LLMs are generally well suited for these but specialized models can offer significant cost/latency improvements. Perception where models extract information from various modalities. Throghput and accurary are important here and specialized models can shine despite LLMs being increasingly capable. Generation across modalities . Here, specialized models can outperform on realism/fidelity as well as speed/latency, thoug increasingly may be controlled by LLMs. Predictions : In areas where data distribution/formats are quite different from what LLMs are primarily trained on such as time series/tabular data, specialized models can offer better performance. Physical Control : LLMs will play an increasing role in robotics planning and reasoning but smaller specialized models may have a role in dexterous manipulation, faster and more economic control, etc. Closing Thoughts As LLMs continue to improve, it will be interesting to see what kinds of specialist models can hold up and keep their place for various workloads. I do think that performance and latency will generally hold up better than just serving cost advantages over time. The other thing I see as already happening and will be even more true over time is that in the future many of these specialist models will be prompted directly by LLMs. For example, while in the past image and video models were prompted by humans, now many of these are given as a tool to an agentic harness, and the LLM will drive the model with much more detailed prompts than what humans were giving it. I think this in particular can continue to be a good opportunity for specialist models, which is to build for a world assuming that it’s being called by an LLM, and so can take in much more detailed and precise inputs, accept partial edits, etc. As one example, in Robotics, Figure trains its two models as a system end to end so they can communicate with each other and know when to go to the other / ask the other for help.

</details>